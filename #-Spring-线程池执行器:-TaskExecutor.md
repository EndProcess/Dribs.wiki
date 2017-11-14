_当要为一个web应用程序开发长期运行的任务时，不要忘记使用Spring的`TaskExecutor`来帮助管理组件。_

​	在Web应用程序中使用线程并不少见，特别是在开发长时间任务时。

​	考虑到Spring，我们必须额外关注并使用它已经提供的工具，而不是自己去生成线程。

​	我们希望线程能够被Spring管理，从而能够使用应用程序的其他组件而不会因此产生任何影响。我们还希望优雅地关闭应用程序，保证没有任何线程处于工作中。

​	Spring提供了`TaskExecutor`任务执行器作为`executors`处理执行器的抽象。

​	Spring的`TaskExecutor`接口等同于与`java.util.concurrent.Executor`接口。在Spring发行版中有许多预先构建的`TaskExecutor`实现，您可以从[官方文档](https://docs.spring.io/spring/docs/3.0.x/reference/scheduling.html)找到更多关于它们的内容。

​	通过Spring环境提供的`TaskExecutor`实现，可以将`TaskExecutor `注入到bean中调用executor任务执行器，并实现访问托管线程。

```java
package com.edu.learning.executors.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.ApplicationContext;
import org.springframework.core.task.TaskExecutor;
import org.springframework.stereotype.Service;

/**
 * @author ll
 * @Date 2017/11/14 15:05
 */
@Service
public class AsynchronousService {
    @Autowired
    private ApplicationContext applicationContext;

    @Autowired
    private TaskExecutor taskExecutor;

    public void executorAsynchronously() {
        taskExecutor.execute(new Runnable() {
            @Override
            public void run() {
                //TODO add long running task
            }
        });
    }
}
```

​	第一步是将TaskExecutor配置添加到Spring应用程序。

```java
package com.edu.learning.executors.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.task.TaskExecutor;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

/**
 * @author ll
 * @Date 2017/11/14 15:08
 */
@Configuration
public class ThreadConfig {
    @Bean
    public TaskExecutor threadPoolTaskExecutor() {

        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(8);
        executor.setThreadNamePrefix("default_task_executor_thread");
        executor.initialize();
        
        return executor;
    }
}

```

​	一旦我们建立了executor处理执行器，这个过程就简单了。将executor注入Spring组件，然后我们提交包含要执行任务的Runnable类。

​	由于我们的异步代码可能需要与我们的应用程序的其他组件交互，并将它们注入，所以一个不错的方法是创建prototype作用域的可运行实例。

```java
package com.edu.learning.executors;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

/**
 * @author ll
 * @Date 2017/11/14 15:18
 */
@Component
@Scope("prototype")
public class ThreadDemo implements Runnable {
    private static final Logger LOGGER = LoggerFactory.getLogger(ThreadDemo.class);
    
    @Override
    public void run() {
        LOGGER.info("Called from thread");
    }
}

```

​	最后，我们将executor注入我们的服务并使用它来执行可运行的实例即可。

```java
package com.edu.learning.executors.service;

import com.edu.learning.executors.ThreadDemo;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.ApplicationContext;
import org.springframework.core.task.TaskExecutor;
import org.springframework.stereotype.Service;

/**
 * @author ll
 * @Date 2017/11/14 15:05
 */
@Service
public class AsynchronousService {
    @Autowired
    private ApplicationContext applicationContext;

    @Autowired
    private TaskExecutor taskExecutor;

    public void executorAsynchronously() {
        ThreadDemo threadDemo = applicationContext.getBean(ThreadDemo.class);
        taskExecutor.execute(threadDemo);
    }
}
```
