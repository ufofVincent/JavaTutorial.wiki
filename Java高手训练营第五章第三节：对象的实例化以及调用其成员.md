## 5.3 对象的实例化以及调用其成员

### 5.3.1 实例化方法

图纸已经画完了，如何通过这个图纸生产出一个实实在在的对象呢？这个过程叫做实例化。

实例化语法：

    类名 实例名;
    实例名 = new 类名();

可简写为：

    类名 实例名 = new 类名();

实例名一般用小驼峰命名法。
这里我们实例化狗类。

    class Dog{
        String name;  //名称
        int age;         //年龄
        int height;      //身高

        void lookAfterHouse(){ //看家方法
            System.out.println("看家");
        }
        void eatBone(){   //吃骨头
            System.out.println("吃骨头");
        }
        void bark(){    //狗吠
            System.out.println("汪");
        }
    }

    class InstantiationDemo{
        public static void main(String[] args){
            Dog myDog = new Dog();  //实例化Dog类
        }
    }

注：对，一个.java文件可以放多个类。但是编译之后会有多个.class文件。

在这个程序中，myDog叫做对象的实例。
这个在内存中具体是什么样的请看下一章。

好的，现在我们已经有一个实例了，如何调用其的字段以及方法？

### 5.3.2  调用实例的字段以及方法

调用字段的语法：

    实例.字段名;

调用方法的语法：

    实例.方法名(方法要求的参数);

在这个例子当中：

    class Dog{
        String name;  //名称
        int age;         //年龄
        int height;      //身高

        void lookAfterHouse(){ //看家方法
            System.out.println("看家");
        }
        void eatBone(){   //吃骨头
            System.out.println("吃骨头");
        }
        void bark(){    //狗吠
            System.out.println("汪");
        }
    }

    class InstantiationDemo{
        public static void main(String[] args){
            Dog myDog = new Dog();     //实例化
            myDog.name = "小狗狗";      //把myDog的字段name赋值为"狗狗"
            System.out.println("我家的狗的名字是"+myDog.name);   //打印myDog.name
            myDog.bark();   //让myDog叫一下
        }
    }

结果：

![](http://i13.tietuku.com/5d7d3df3e864a6e0.png)

好的，这就是如何调用实例的成员了。
实例也称引用。两者完全相同。

### 5.3.3 引用数据类型

在第二章中，我们已经学习过了基本数据类型。我们今天学的实例化所得到的实例是引用数据类型的一种。这种通过实例化类的方式得到的实例叫做“类类型”。

引用数据类型还有两种，分别是数组和接口，我们以后会接触到。

![](http://i12.tietuku.com/4486f3d391d8809c.png)

### 5.3.4 null

null是一个关键字，也是一个字面量。
null可以赋给任意一种引用数据类型。当一个实例被赋为null时，其将不会指向堆内存中的任何对象。详见下一章。

    Dog d = null;

当一个实例被置为null时，不能调用其的字段/方法，不然会抛出NullPointerException异常。


### 本章小结

* 实例化的方法为“类名 实例名 = new 类名()”
* 可以通过“实例.字段”调用其的字段
* 可以通过“实例.方法()”调用其的方法
* 被null赋值的实例不指向任何对象