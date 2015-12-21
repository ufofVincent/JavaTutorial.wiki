## 2.6 自增自减

### 2.6.1 自增自减概述

以后我们在编程时会常常对数值类的变量进行“增加1”和“减小1”等操作。根据我们之前学过的四则运算方法，这可以通过以下代码实现：

    class AddAndSubtractDemo{
        public static void main(String[] args){
            int num =5;
            num = num+1; //对自己+1然后赋给自己
            System.out.println("num="+num);
        }
    }

结果：

![](http://i13.tietuku.com/6d1cdb68f3bc2a4d.png)

这样运算着实有些麻烦，Java给我们提供自增自减运算符，++和--。用法如下：

数值类变量名++；
++数值类变量名;
数值类变量名--；
--数值类变量名;

我们来用一下：

    class AddAndSubtractDemo2{
        public static void main(String[] args){
            int num = 5;
            num++;   //使用自增运算符
            System.out.println("num="+num);
            
            int num2 = 10;
            num2--;    //使用自减运算符
            System.out.println("num2="+num2);
        }
    }

结果：

![](http://i13.tietuku.com/6a1edf0eda21f345.png)

那么，自增自减运算符我们基本上会用了，可是"变量++"和"++变量"有什么区别呢？

### 2.6.2 x++、x--和++x、--x的区别

运算符在变量前面和后面的区别在于“先运算还是先赋值”。

    class AddAndSubtractDemo3{
        public static void main(String[] args){
            int num = 5;
            int x = num++;
            
            System.out.println("num="+num);
            System.out.println("x="+x);
        }
    }

结果：

![](http://i13.tietuku.com/d2a85cf90717b97f.png)

我们稍微改一下，把num++改成++num：

    class AddAndSubtractDemo3{
        public static void main(String[] args){
            int num = 5;
            int x = ++num;
            
            System.out.println("num="+num);
            System.out.println("x="+x);
        }
    }

结果：

![](http://i13.tietuku.com/24a9f61817785c6b.png)

两者结果不一样。如果使用num++，x的值为5，如果使用++num，x的值为6。

原因是如果变量在运算符前面，先赋值，然后自增/自减；如果变量在运算符后面，先自增/自减，然后赋值。

### 本章小结

* 自增自减对变量本身+1或-1
* 先写变量还是先写运算符的区别在于先赋值还是先运算