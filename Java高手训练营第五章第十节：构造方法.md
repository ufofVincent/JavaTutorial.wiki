## 5.10 构造方法

### 5.10.1 构造方法概述

构造方法是指在对象被创建的时候（即new出来的时候）直接调用的方法。这种方法一般用于在创建对象时直接对字段进行设置。
我们再来看一下之前讲过的实例化语法：

    类名 实例名 = new 类名();

我相信大家早就很好奇括号是干什么用的了。括号中填的是构造方法的参数。
构造方法的定义：

    权限修饰符 类名(参数){
       
    }

构造方法没有名字，在定义的时候类名是什么就写什么。
如果一个类没有构造方法，其会自动有一个无参数无代码的构造方法。

### 5.10.2 构造方法实例

我们为Dog类写一个构造方法。要求的参数是所有字段：

    class Dog{
        private String name;
        private int age;
        private int height;

        //省略其他方法
        public Dog(String name, int age, int height){    //定义构造方法
            this.name = name;
            this.age = age;
            this.height = height;
        }
    }

    class ConstructorDemo{
        public static void main(String[] args){
            Dog d = new Dog("狗狗",2,1);
            System.out.println(d.getName());
            System.out.println(d.getAge());
            System.out.println(d.getHeight());
        }
    }

结果：

    狗狗
    2
    1

>     学生提问：this关键字不是指向其所在的方法的实例吗？在构造方法中使用都还没有实例吧，怎么用this呢？

>     答：构造方法中的this是由特殊含义的。在构造方法中的this指向的是即将要被创建的对象。


在Dog类中定义了一个构造方法，参数类型是String、int和int。在主方法中实例化对象的时候括号中必须要填写其所要求的参数。因为字段已经被赋值了，直接打印也是有结果的。

构造方法照样可以重载。

    class Dog{
        private String name;
        private int age;
        private int height;

        //省略其他方法
        public Dog(){
            
        }
        public Dog(String name, int age, int height){
            this.name = name;
            this.age = age;
            this.height = height;
        }
    }

    class ConstructorDemo{
        public static void main(String[] args){
            Dog d = new Dog();
            Dog d1 = new Dog("狗狗",2,1);
        }
    }

在Dog类中，有两个构造方法。一个是没有参数的，一个是有三个参数的。所以在实例化对象的时候，要么不写参数，要么写三个。

### 本章小结

* 构造方法是在对象被创建时自动调用的方法
* 一般用于提前设置字段
* 构造方法中的this指向的是即将被创建的对象
* 构造方法也可以重载