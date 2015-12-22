## 2.9 通过final修饰常量

### 2.9.1 final概述

我们之前定义一个变量之后呢，这个变量是可以随时随地被重新赋值的。这样有一定的安全隐患，如果你想要定义一个常数，不希望被改变，那该怎么办呢？Java为我们提供一个关键字，叫做final。被声明为final的变量称为常量，常量这可以赋值一次。

例如，我定义了一个叫做pi的变量，因为圆周率是一个数学常数，我不希望其被改变，这个时候就可以用到final关键字了。

### 2.9.2 final的应用

final是一个修饰符，其出现在数据类型前面，例如：

    class FinalDemo{
        public static void main(String[] args){
            final double PI = 3.1415926535;
            System.out.println("PI的值为"+PI);
        }
    }

结果：

![](http://i12.tietuku.com/5295b6ff9b19ad55.png)

在这个程序当中，PI被修饰为final，其成为一个常量。

    class FinalDemo2{
        public static void main(String[] args){
            final double PI = 3.1415926535;
            
            PI = 5; //非法
            System.out.println("PI的值为"+PI);
        }
    }

结果：

![](http://i12.tietuku.com/47f98649d2231935.png)

在这个程序当中，PI已经被赋值且声明为final了，所以说在第五行如果把字面量5赋给PI的话，会报错。

简单翻译一下报错信息：

> FinalDemo.java:5:错误：不可以把一个值赋值给常量PI


总而言之，被声明为final的常量终身为其所被赋的值。

>     学生提问：如果被声明为final的常量刚开始没有被赋值会怎么样？例如：

>         class FinalDemo3{
>             public static void main(String[] args){
>                 final double PI;    //仅声明，没有赋值
>                 
>                 PI = 3.1415926535;
>                 System.out.println("PI的值为"+PI);
>             }
>         }


>     答：可以通过。常量的定义是只能赋值一次。在这个例子当中刚开始都没有赋值过，所以后来的赋值没有关系。


顺带一提：根据Java语言的编程规范，一般常量的名称是全部大写，词与词之间通过下划线“_”连接。就比如说刚才我用的是PI而非pi。再来举一些例子：MY_FINAL_VALUE、CONSTANT_NUMBER等。

### 本章小结：

* 被声明为final的变量会成为常量
* 常量不能被再次赋值，否则报错
* 常量的命名方法一般是全部大写，下划线连接