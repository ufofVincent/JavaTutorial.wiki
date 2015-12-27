## 4.2  方法的定义和调用方法

### 4.2.1  方法的定义

方法的定义语法如下：

    若干个修饰符 返回值类型 方法名(参数类型1 参数名称1,参数类型n 参数名称n){
        //方法中的代码
    }

注1：修饰符是可选的
注2：参数数量完全可变，也可以没有
注3：方法名建议使用小驼峰命名法

就拿我们之间接触过的主方法来讲：

    public static void main(String[] args){}

* public是权限修饰符
* static是静态修饰符
* void是返回值类型，表示没有返回值
* main是方法名
* String[]是字符串数组，是主方法的参数


然而，我们这节当中先固定的把方法声明为“static void”。static具体会在面向对象（上）去讲；void讲返回值（也就是下一节）的时候会说明。static void前面还可以加上一个public，不过加不加都可以。
那么，我们先来定义一下我们自己的方法吧！

    class MethodDemo{
        public static void main(String[] args){
            
        }
       
        static void printString(){                            //定义方法
            System.out.println("hello, method");
        }
    }

大家先不用管主方法。我们就先看printString()方法。
这个方法很简单，就是一个无返回值无参数的小方法。但是现在如果我们运行这个程序的话，什么都不会发生。因为主方法里什么都没有。我们想要让主方法调用printString方法，怎么做呢？请看下一小节：


## 4.2.2 方法的调用

方法的调用语法如下：

    方法名(方法要求的参数);

注：即使方法没有参数要求，括号也得要写。
注2：如果被调用的方法和调用者在不同的类当中，需要实例化对象，这个我们先不管。

接着用我们上面的例子：

    class MethodDemo{
        public static void main(String[] args){
            printString(); //调用方法
        }
       
        static void printString(){
            System.out.println("hello, method");
        }
    }

结果：

![](http://i12.tietuku.com/40b6a66a611d5227.png)

在这个程序的第三行，主方法调用了printString()方法。现在再编译和运行一次，hello, method字符串将会被打印。

### 本章小结：

* 方法的定义语法是“修饰符 返回值 方法名(参数列表) {  }”
* 方法先暂时声明为static void
* 方法的调用语法是“方法名(需求的参数)”