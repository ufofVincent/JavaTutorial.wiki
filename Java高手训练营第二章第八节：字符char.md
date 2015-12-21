## 2.8  字符类型

### 2.8.1 字符类型概述

基本数据类型我们已经讲完数值型和布尔型了，现在来讲最后一个——字符型。
字符型可以用来存储一个unicode的字符，而unicode包含所有国家的语言，所以说字符类型也可以用来存储中文的字符。
字符类型的关键字是char。声明方法和前几个介绍过的类型完全相同。

### 2.8.2 使用字符类型

字符类型的声明方法也依旧是“数据类型 变量名”，数据类型是char。那么赋值的时候赋的是什么呢？

* 用单引号'括起来的unicode字符，例如'g'、'4'、'哦'等
* Unicode值，格式为\uXXXX（XXXX为unicode的值），不过也要被单引号括起来
* 转义字符（第十一节讲到）

    class CharDemo{
        public static void main(String[] args){
            char myChar = '你';
            char myChar2 = '\u0043';
            
            System.out.println("myChar的值为："+myChar);
            System.out.println("myChar2的值为："+myChar2);
        }
    }

结果：

![](http://i13.tietuku.com/18f07fc25e5ad798.png)

在该代码中，myChar存储的值是“你”，打印输出也就是“你”。\u0043是unicode中的“C”，所以打印的便是“C”。

>     学生提问：那么我想要储存一个句子，而非一个字符，如何做到？

>     答：要储存一个句子，也就是“一堆字符”，需要用到字符串String。String是一个类，我们在讲面向对象之后会学习到。


本章小结

* 字符类型用于存储unicode中存在的字符
* 下列形式可以赋值给char：用单引号括起来的字符、unicode值（格式\uXXXX）和转义字符