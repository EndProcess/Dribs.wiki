* ci 是 case insensitive, 即 “大小写不敏感”, a 和 A 会在字符判断中会被当做一样的。 

* cs 是 case sensitive, 即 “大小写敏感”, a 和 A 会在字符判断中会被当做不同的字符的。 

* bin 是二进制, a 和 A 会别区别对待。

例如你运行:

    SELECT * FROM tablenamee WHERE name = 'a';

那么在 utf8_bin 和 utf8_xx_cs 中你就找不到 name = ‘A’ 的那一行, 而 utf8_xx_ci 则可以。

# 一、基础信息

* utf8_general_ci：不区分大小写，这个你在注册用户名和邮箱的时候就要使用。 

* utf8_general_cs：区分大小写，如果用户名和邮箱用这个就会照成不良后果。 

* utf8_bin：字符串每个字符串用二进制数据编译存储。 区分大小写，而且可以存二进制的内容。

# 二、特点总结

* utf8_unicode_ci 和 utf8_general_ci 对中、英文来说没有实质的差别。 

* utf8_general_ci：校对速度快，但准确度稍差。 

* utf8_unicode_ci：准确度高，但校对速度稍慢。 

如果应用有德语、法语或者俄语，请一定使用 utf8_unicode_ci。一般业务场景下，使用 utf8_general_ci 就够了，到现在也没发现问题。

# 三、详细总结

1、对于一种语言仅当使用 utf8_unicode_ci 排序做的不好时，才执行与具体语言相关的 utf8 字符集校对规则。例如，对于德语和法语，utf8_unicode_ci 工作的很好，因此不再需要为这两种语言创建特殊的 utf8 校对规则。 

2、utf8_general_ci 也适用与德语和法语，除了‘?’等于‘s’，而不是‘ss’之外。如果应用能够接受这些，那么应该使用 utf8_general_ci ，因为它速度快。否则，使用 utf8_unicode_ci ，因为它比较准确。 

用一句话概况上面这段话：utf8_unicode_ci 比较准确，utf8_general_ci 速度比较快。通常情况下 utf8_general_ci 的准确性就够我们用的了，所以新建数据库、表时一般选用 utf8_general_ci 就可以了。