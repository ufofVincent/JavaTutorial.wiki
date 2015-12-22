## 2.11  转义字符

### 2.11.1  转义字符概述

转义字符是特殊的字符。是通过反斜线“\”来转变其后面字符的意义。对于大部分的字符来讲，转义没有多少意义。不过对特定的一些字符，转义会有特殊的意义。

### 2.11.2  有特殊意义的可被转义的字

![](http://i4.tietuku.com/7f872dd862133f8b.png)

    class EscapeCharacterDemo{
        public static void main(String[] args){
            char myChar = '\n';
            System.out.println("hello"+myChar+"world");
        }
    }

结果：

![](http://i4.tietuku.com/949e947f35e6ee41.png)

在这个例子当中，我声明了一个叫做myChar的字符类型，把\n赋给了他它。在打印输出语句中\n的回车作用使打印hello之后换行，然后再打印world。

其等价于：

    System.out.println("hello\nworld");

两者的结果是相同的。

我们要来演示一下\t，按下tab。

    class EscapeCharacterDemo{
        public static void main(String[] args){
            System.out.println("hello\tworld");
        }
    }

结果：

![](http://i4.tietuku.com/ae81449ae67ebdc3.png)

结果是相当于在hello后面使用了tab键，所以数个空格出现在两个词当中。

如果我想要输出"Hello, world"（注意，双引号也要输出）或者\hello, world\怎么办呢？

这样做是不行的：

    System.out.println(""Hello, world"");//非法
    System.out.println("\Hello, world\");//非法

在第一个输出语句当中，第二个双引号把第一个双引号结束了，后面也是，所以Hello, world并没有在字符串当中。可以把双引号转义，它就不会起到开始/关闭字符串的作用了。

第二条输出语句中，第二个反斜杠把双引号给转义了，所以第二个双引号就不会关闭这个字符串。如果我们可以把一个反斜线给转义，其就不会起到转义的作用了。

    System.out.println("\"Hello, world\"");//合法
    System.out.println("\\Hello, world\\");//合法

### 本章小结

* 转义字符是指通过反斜杠\转变其下一个字符的意义
* 有一些字符被转义有特殊的意义，大部分没有