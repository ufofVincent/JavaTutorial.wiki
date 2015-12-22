## 3.1 if和else

### 3.1.1 分支语句概述

一般来说，再编程当中，有三种基本结构：分别为顺序结构、分支结构，以及循环结构。顺序结构最容易理解的：先执行第一句话，然后执行下一句话。

![](http://i3.tietuku.com/47a49d31a113aaba.jpg)

这一章，我们会介绍分支结构和循环结构。分支结构最基本的控制方法就是if和else语句。

### 3.1.2 语法

单个if的用法如下所示：

    if(布尔类型){
         //需要执行的语句
    }

流程图如下：

![](http://i1.tietuku.com/955cb1fbe726e7ea.jpg)

if和else共同使用的用法如下所示：

    if(布尔类型){
        //需要执行的语句
    }
    else{
        //不然执行的语句
    }

流程图如下：

![](http://i3.tietuku.com/d03037dabbd7ac45.jpg)

if、else if的用法如下所示：

    if(布尔类型){
        //需要执行的语句
    }
    else if(布尔类型){
        //需要执行的语句
    }
    else if(布尔类型){
        //需要执行的语句
    }
    ....若干个else if
    else{
        //如果上面的布尔都不满足，执行这里面的语句
    }

最后的else可有可不有。

流程图：

![](http://i3.tietuku.com/ac1f8b76a571a351.jpg)

### 3.1.3 实例

写一个程序，需求判断一个数字是否为正数：

    class IfDemo{
        public static void main(String[] args){
            int num = 10;
            if(num>0){
                System.out.println("该数字为正数");
            }
            else{
                System.out.println("该数字为负数或0");
            }
        }
    }

结果：

![](http://i13.tietuku.com/fe457f5cb012138b.png)

在这个小程序中，使用了if和else判断语句，对int类型变量num判断num是否>10。由于比较运算符返回的是一个布尔，所以其可以直接放在if后面的括号中。

再写一个程序，要求判断成绩的等级：

    class IfDemo{
        public static void main(String[] agrs){
            int score = 85;
            if(score==100){
                System.out.println("A+");
            }
            else if(score>90){
                System.out.println("A");
            }
            else if(score>80){
                System.out.println("B");
            }
            else if(score>70){
                System.out.println("C");
            }
            else if(score>60){
                System.out.println("D");
            }
            else{
                System.out.println("不及格");
            }
        }
    }

结果：

![](http://i13.tietuku.com/b2fecf9a9f1df810.png)

这个程序使用了大量的else if语句。这个程序显得有一些臃肿和笨重。因此Java为我们提供了一种更好的分支结构语句，switch。我们下一章会讲到。

### 本章小结

* 编程一共有三个结构：顺序结构、分支结构和循环结构
* if可以单独使用，可以和else配合，也可以和else if配合使用