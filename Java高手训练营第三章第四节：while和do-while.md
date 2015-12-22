## 3.4 while和do while

### 3.4.1 循环结构概述

我们已经学习了顺序结构和分支结构。现在我们再来学最后一种结构：循环结构。
顾名思义，循环结构就是不断重复某一个动作，直到某一个条件被满足。Java为我们提供了while、for这两个循环语句。我们就先来学习while吧。

### 3.4.2 语法

while的语法如下：

    while(逻辑表达式){
        //循环的语句
    }


do while的语句如下：

    do{
        //循环的语句
    }
    while(逻辑表达式);

while的流程图如下：

![](http://i3.tietuku.com/968031a06a3a64de.jpg)

简单来说，就是先判断是否满足逻辑表达式，然后执行语句。执行完之后再次来判断，直到不满足为止。

do while的流程图：

![](http://i3.tietuku.com/d7423719677f9d88.jpg)

while和do while最大的区别就在于先判断还是先执行。while是先判断；而do while是先执行。

### 3.4.3 应用

编写一个程序，要求对这个数字自增十次，每自增一次打印一次自己的值。

    class WhileDemo{
        public static void main(String[] agrs){
            int count = 0;
            while(count<10){
                count++;
                System.out.println("count="+count);
            }
        }
    }

结果：

![](http://i13.tietuku.com/6ce2966a7a06a0ce.png)

在这个小程序中，首先定义了一个叫做count的int，赋值0。在其小于10的情况下，一直自增并打印，所以就有了现在的结果。

不过大家一定要注意，一定要使循环可以结束，也就是说一定要对while后面的逻辑表达式中涉及到的变量进行改动。如果永远都能满足外面的表达式，那么就是一个死循环。

### 本章小结：

* while和do while是一个循环语句
* while先判断、do while先执行
* 一定要让循环可以跳出