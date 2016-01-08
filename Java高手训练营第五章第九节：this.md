## 5.9 this

### 5.9.1 this概述

this是一个关键字。this也是一个量，每一个非static的方法都会被分配一个这样的变量。
this这个变量的值是调用其所在的方法的实例。

    class MyClass{
        void method(){}
    }

    class ThisDemo{
        public static void main(String[] args){
            MyClass mc1 = new MyClass();
            mc1.method();
            
            MyClass mc2 = new MyClass();
            mc2.method();
            
            MyClass mc3 = new MyClass();
            mc3.method();
        }
    }

在这个程序当中，MyClass类中的method的this是会变化的。mc1调用method()时，this的值会变成mc1；mc2调用method()时，this的值会变成mc2......  以此类推。换句话说，this相当于是一个万能语句，谁调用该方法，它的值就会变成这调用这个方法的实例。

我们都知道，直接打印一个实例，结果会是一个实例的“类名+@+地址值”。this由于指向的是实例，直接打印this也会是这样。为了更方便与演示，我把刚才的程序改变一下。

    class MyClass{
        void method(){
            System.out.println(this);                    //将this打印输出
        }
    }

    class ThisDemo{
        public static void main(String[] args){
            MyClass mc1 = new MyClass();
            mc1.method();
            
            MyClass mc2 = new MyClass();
            mc2.method();
            
            MyClass mc3 = new MyClass();
            mc3.method();
        }
    }

结果：

    MyClass@15db9742
    MyClass@6d06d69c
    MyClass@7852e922

根据这个结果，我们可以看出this的值是变化的。第一行是打印mc1的结果；第二行是打印mc2的结果；第三行是打印mc3的结果。现在大家应该对this的意义有比较深刻的了解了。但是，this究竟有什么用呢？

### 5.9.2 调用this的成员

我们在讲实例化的时候，曾说过可以通过实例访问类的成员。既然this的值是实例，我们是否可以通过this来访问其对应的实例的成员呢？

this访问字段的语法如下（很容易！）：

    this.字段名;

访问方法的语法也不言而喻：

    this.方法(要求的参数);

我们写一个程序验证：

    class MyClass{
        int num;                                    //num字段
       
        void method(){
            System.out.println(this.num);        //打印输出this的num字段
        }
    }

    class ThisDemo{
        public static void main(String[] args){
            MyClass mc1 = new MyClass();
            mc1.num = 1;        //将mc1实例的num字段设置为1
            mc1.method();
            
            MyClass mc2 = new MyClass();
            mc2.num = 2;        //将mc2实例的num字段设置为2
            mc2.method();
            
            MyClass mc3 = new MyClass();
            mc3.num = 3;        //将mc3实例的num字段设置为3
            mc3.method();
        }
    }

结果：

    1
    2
    3

可以发现，主方法中的三个实例的num都是不同的，分别为1、2、3。打印this.num就相当于是打印了mc1、mc2、mc3的num值。
一般来讲，开发中this最常用的用途是区分成员变量和局部变量。我们在上一节讲封装的时候，setXXX的参数名和其设置的字段不一样。

    public void setAge(int a){
        age = a;
    }

这样做可读性很差：我怎么知道你设置的字段是age而不是a！

不过，如果参数的名字是age，就会和字段age冲突。系统会认为你在把age赋给自己（age=age）。现在，我们可以用this.age指向调用setAge方法的实例的age字段，来解决这个问题。

    public void setAge(int age){
        this.age = age;
    }

这样做可读性可以提升，我们知道你设置的字段是age了，而且也不会冲突。这个问题就完美解决了。

大家要注意一点：this不能在静态方法中使用。我们已经重复很多遍了：this的值是调用其所在的方法的实例。静态方法是通过类调用的，而非实例，那么this在静态方法中有值吗？显而易见。

### 本章小结

* this永远指向调用其所在的方法的实例
* 可以使用this调用实例的字段：this.字段名/this.方法(要求的参数)
* this不能在静态方法中使用