## 3.6 break和continue

### 3.6.1 break、continue概述

假如说吃饭是一个循环结构，循环体是往嘴里放东西，判断条件是还有没有饭。不过现在我们遇到一个问题，我在饭吃完之前就已经饱了，如果再继续吃的话会吐。这里就涉及到在循环结束之前终止循环的问题。Java为我们提供break来强制跳出循环。

break是跳出整个循环。continue用于跳过本次循环，直接进入下一次循环。相信这不难理解。

### 3.6.2 具体实现方法

break和continue十分容易用。就是直接“break;”或者“continue;”。要注意这两个关键字一定要在循环体中使用。

    class BreakDemo{
        public static void main(String[] args){
            for(int num = 0;num<10;num++){           //循环
                System.out.println("num="+num);
                if(num==7){                          //如果num等于7
                    break;                           //跳出整个循环
                }
            }
        }
    }

结果：

![](http://i13.tietuku.com/de776b901c2c1439.png)

在这个for循环当中，我嵌套了一个判断语句。如果num==7的话，跳出循环。从结果可以看出来，的确num为7时循环已经结束。

>     学生提问：我在循环体中嵌套了另一个循环体。在内部的循环体中break，会跳出两个循环体还是内部的循环体？

>     答：仅跳出内部循环体。

>     学生提问：那么我想要跳过特定的循环体怎么办？

>     答：可以对外部的循环体取一个标签，标签必须是一个标识符。break后面要紧跟着标签名。

>         class LoopLabelDemo{
>             public static void main(String[] agrs){
>                 outer: //定义标签
>                 for(int x = 0;x<10;x++){
>                     for(int y = 0;y<10;y++){
>                         if(y==5){
>                             break outer; //在break之后紧跟着标签名
>                         }
>                         System.out.println("Inner.."+y);
>                     }
>                 }
>             }
>         }

>     结果：

>         Inner..0
>         Inner..1
>         Inner..2
>         Inner..3
>         Inner..4

>     在这个程序中，仅打印了5次便终止了。这是因为在内部循环体循环5次之前，还没有满足y==5,。满足了之后，把外部的循环给终止了，所以仅仅打印了5次。


再来演示一下continue：

    class ContinueDemo{
        public static void main(String[] agrs){
            for(int num = 0;num<10;num++){
                if(num%2==0){
                    continue;
                }
                System.out.println("num="+num);
            }
        }
    }

结果：

![](http://i13.tietuku.com/dc06cce526417031.png)

可以发现，打印的数字都是奇数。这是因为我在循环体中加入了一个判断语句，如果num取2的余数为0，也就是如果num为偶数，continue跳过本次循环。所以打印出来的数都是奇数。

### 本章小结：

* break用于跳出整个循环；continue用于跳出本次循环
* 可以对循环体加上标签，通过break (标签名);跳出对应标签的循环