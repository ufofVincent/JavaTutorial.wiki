## 4.3 方法的参数以及返回值

### 4.3.1 参数以及返回值概述

如果方法中要使用到的量是未知的，是要被上一级调用者定义的，可以使用参数。例如，我写一个方法，这个方法可以计算加法。加哪两个数我这个方法知道吗？这个时候，可以在方法上定义两个参数。当上一级调用者调用我这个方法的时候，必须给我传进来两个数。这样就可以由上一级调用者指定未知的量。

返回值相当于整个方法的结果。再用一下刚才加法的例子，两个数是参数，那么两个数的和即是这个方法的返回值。有返回值的方法可以被上一级调用者用作一个量，这个量就是方法的返回值。

### 4.3.2 如何定义有参数的方法

参数是在定义方法时定义的。例如：

    class MethodDemo{
        public static void main(String[] args){
       
        }
       
        static void printNumber(int num){
            System.out.println("我的上级调用者输入的数字是："+num);
        }
    }

这个方法需求的参数是一个int类型。在方法体当中会使用到这个int。

我们在调用这个方法时也得要传入一个int：

    class MethodDemo{
        public static void main(String[] args){
            printNumber(5271);        //给printNumber()方法传入int类型：5271
        }
       
        static void printNumber(int num){
            System.out.println("我的上级调用者输入的数字是："+num);
        }
    }

结果：

![](http://i12.tietuku.com/d30f6303fb13e14e.png)

一个方法也可以要求多个参数。通过逗号隔开。例如：

    class MethodDemo{
        public static void main(String[] args){
            printNumber(5271,3.14);        //给printNumber()方法传入int类型：5271，double类型3.14
        }
       
        static void printNumber(int num, double num2){
            System.out.println("我的上级调用者输入的第一个数字是："+num);
            System.out.println("我的上级调用者输入的第二个数字是："+num2);
        }
    }

结果：

![](http://i12.tietuku.com/dd3e62f54eb0027f.png)

在方法上定义的参数叫做“形式参数”，简称为形参；实际传入的数叫做“实际参数”，简称为“实参”。在上一个程序当中，printNumber()方法的num和num2就是形参；main()传入的5271和3.14叫做实参。

现在，我们学习了参数的使用之后，来写这样的一个方法。这个方法可以接收两个数字，并打印出这两个数字的和。

    class MethodDemo {
        public static void main(String[] agrs) {
            add(10,4);                                   //调用add()方法。传入10和4作为实参
        }
        static void add(int num, int num2) {   //add()方法，需求两个int
             System.out.println(num+num2);   //将两个数字的和打印   
        }
    }

结果：

![](http://i4.tietuku.com/87e267379f49bc17.png)

### 4.3.3 定义有返回值的方法

返回值是一个方法的最终值。当方法返回一个值时，该方法结束。上一级调用者可以使用有返回值的方法作为一个值来使用。如果一个方法不需要返回值，将返回值定义为void。

如果方法要返回一个值，语法如下：

    return 值;

当然，如果是void的方法，可以通过return结束方法。但是没有任何值被返回。

    return;

例如，我们有一个方法，这个方法可以给你返回一个0。

    class MethodDemo {
        public static void main(String[] agrs) {
            System.out.println(myMethod());    //由于myMethod()有返回值，可以把它作为一个值来使用。
        }
       
        static int myMethod() {                //返回一个int类型的方法
            return 0;                        //返回0
        }
    }

结果：

![](http://i4.tietuku.com/aac7b98c89f144f0.png)

在这个程序当中，myMethod()方法被定义为返回int类型的方法。方法体中将0返回。因此，main()中可以将myMethod()作为一个值来使用，就可以直接将其打印输出。

定义方法，参数是两个int，返回他们的和：

    class MethodDemo{
        static int add(int num, int num2){
            return num+num2;
        }
        public static void main(String[] args){
            int sum = add(5,1);
            System.out.println(sum);
        }
    }

结果：

![](http://i12.tietuku.com/a8f2568353b93627.png)

在这个方法当中，返回值类型为int。return是表示返回的关键字，后面紧跟的就是要返回的值。
有返回值的方法可以被上一级调用者用作一个值。在主方法当中，add(5,1)返回的值赋值给了sum这个变量，然后打印输出。

一个方法可以有多个返回值，但是一般使用判断语句区分开，例如定义减法方法：

    class MethodDemo{
        static int subtract(int num, int num2){
            if(num>num2){                //如果num>num2
                return num-num2;        //返回num-num2
            }
            else{
                return num2-num;        //不然，返回num2-num
            }
        }
        public static void main(String[] args){
            System.out.println(subtract(4,7));
        }
    }

结果：

![](http://i12.tietuku.com/867c04a29ef6fd67.png)

### 4.3.4 参数可变方法

参数可变方法是Java 1.5中新加入的一个功能之一。如果一个方法的某个参数的数量不确定，可以使用参数可变方法。

语法如下：

    若干个修饰符 返回值类型 方法名(参数类型... 参数名){
        //代码
    }

可见，如果一个参数的数量不确定，在参数列表中的参数类型后面加上“...”即可。如果一个参数类型是这样的，其会变成一个数组类型。由于数组类型我们没有学到，请参数第六章。

### 本章小结：

* 被上一级调用者指定的量叫做参数
* 方法的最终值叫做返回值，可以被上一级调用者用作一个量
* 方法的参数和返回值在整个方法定义时被定义
* 如果没有返回值声明为void
* return用于返回其后面的值
* 当方法返回了一个值之后，方法结束
* Java 1.5新功能之一是可变数量参数，在参数类型后面加上“...”即可
* 当一个参数类型是可变的，其变成一个数组类型