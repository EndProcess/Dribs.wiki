为了理解GC日志，首先需要生成一份。使用下面启动参数让JVM打印出详细的GC日志：

```xml
-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:<file-path>
```

​		文件路径：垃圾收集日志文件路径。

```xml
-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:/usr/log/gc.log
```

**-XX:+PrintGCDetails**   输出GC的详细日志

**-XX:+PrintGCDateStamps**   输出GC的时间戳（以日期的形式，如 2017-11-14T20:37:15.944+0800）

配置之后发生GC是输出日志格式大致如下：

```java
2015-05-26T14:45:37.987-0200: 151.126: 
  [GC (Allocation Failure) 151.126:
    [DefNew: 629119K->69888K(629120K), 0.0584157 secs]
    1619346K->1273247K(2027264K), 0.0585007 secs] 
  [Times: user=0.06 sys=0.00, real=0.06 secs]

2015-05-26T14:45:59.690-0200: 172.829: 
  [GC (Allocation Failure) 172.829: 
    [DefNew: 629120K->629120K(629120K), 0.0000372 secs]
    172.829: [Tenured: 1203359K->755802K(1398144K), 0.1855567 secs]
    1832479K->755802K(2027264K),
    [Metaspace: 6741K->6741K(1056768K)], 0.1856954 secs]
  [Times: user=0.18 sys=0.00, real=0.18 secs]
```

上面GC日志暴露出JVM中的一些信息，这个日志片段中发生了**2**次垃圾回收事件`(Garbage Collection events)`。其中一次回收的是年轻代`(Young generation)`，而第二次回收处理的是整个堆内存。下面解读第一次GC事件，发生在年轻代的垃圾回收GC`(Minor GC)`:

`2015-05-26T14:45:37.987-0200`[^ **1**]:`151.126`[^ **2**]:[`GC`[^ **3**]

(`Allocation Failure`[^ **4**])
151.126: [`DefNew`[^ **5**]:`629119K->69888K`[^ **6**]`(629120K)`[^ **7**]
, 0.0584157 secs]    `1619346K->1273247K`[^ **8**]`(2027264K)`[^ **9**],`0.0585007 secs`[^ **10**]]`[Times: user=0.06 sys=0.00, real=0.06 secs]`[^ **11**]

1. `2015-05-26T14:45:37.987-0200` – GC事件(GC event)开始的时间点

2. `151.126` – GC时间的开始时间,相对于JVM的启动时间,单位是秒(Measured in seconds).

3. `GC` – 用来区分(distinguish)是 Minor GC 还是 Full GC 的标志(Flag). 这里的 `GC` 表明本次发生的是 Minor GC


1. `Allocation Failure` – 引起垃圾回收的原因. 本次GC是因为年轻代中没有任何合适的区域能够存放需要分配的数据结构而触发的


1. `DefNew` – 使用的垃圾收集器的名字. `DefNew` 这个名字代表的是: 单线程(single-threaded), 采用标记复制(mark-copy)算法的, 使整个JVM暂停运行(stop-the-world)的年轻代(Young generation) 垃圾收集器(garbage collector)


1. `629119K->69888K` – 在本次垃圾收集之前和之后的年轻代内存使用情况(Usage)


1. `(629120K)` – 年轻代的总的大小(Total size)

2. `1619346K->1273247K` – 在本次垃圾收集之前和之后整个堆内存的使用情况(Total used heap)


1. `(2027264K)` – 总可用堆内存(Total available heap)


10. `0.0585007 secs` – GC事件的持续时间(Duration),单位是秒


1. `[Times: user=0.06 sys=0.00, real=0.06 secs]` – GC事件的持续时间,通过多种分类来进行衡量: 
    **user** – 此次垃圾回收, 垃圾收集线程消耗的所有CPU时间(Total CPU time)

    **sys** – 操作系统调用(OS call) 以及等待系统事件的时间(waiting for system event)

    **real** – 应用程序暂停的时间(Clock time). 由于串行垃圾收集器(Serial Garbage Collector)只会使用单个线程, 所以 real time 等于 user 以及 system time 的总和

      ![img](https://community.jaspersoft.com/sites/default/files/images/anatomy-gc-log-3.png)
