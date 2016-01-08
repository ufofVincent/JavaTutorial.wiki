## 5.8 面向对象三特点：封装

### 5.8.1 封装概述

封装是面向对象三个特点之一，在编程中十分重要，必须要掌握。
举一个例子：我们在用电脑的时候，只有显示器是可视化的。电脑中的硬件我们是不能访问的，而且我们也不知道。虽说不知道，不影响我们对电脑的使用。如果让用电脑的人自由去拆开电脑去鼓捣硬件的话，最大的问题是安全性。由于客户不了解硬件，电脑很可能会坏。
编程的时候，客户也不能直接访问类中的成员。隐藏对象的属性以及细节的过程，叫做封装。

我们通过一个实际例子来了解为什么一些细节不能被用户直接访问：

    class EncapsulationDemo{
        public static void main(String[] args){
            Dog d = new Dog();
            d.age = -1;        //将-1赋给年龄
        }
    }

    class Dog{
        String name;
        int age;
        int height;

        void lookAfterHouse(){
            System.out.println("看家");
        }
        void eatBone(){
            System.out.println("吃骨头");
        }
        void bark(){
            System.out.println("汪");
        }
    }

在这个例子当中，用户实例化了Dog类之后将年龄设置成了-1。这样做不会引起任何错误，因为-1在int范围当中。可是从逻辑层面来讲，-1岁是不可能的。这样的漏洞是由于对字段的访问“太过自由”导致的。

### 5.8.2 实现封装

引用刚才的例子。解决这个漏洞最好的方法是不让用户通过实例来访问字段，而是通过一个方法来设置/获取字段。
首先，不让用户通过实例来访问字段的实现方法是将字段声明为private：

    class EncapsulationDemo{
        public static void main(String[] args){
            Dog d = new Dog();
            d.age = -1;        //将-1赋给年龄
        }
    }

    class Dog{
        private String name;
        private int age;
        private int height;

        void lookAfterHouse(){
            System.out.println("看家");
        }
        void eatBone(){
            System.out.println("吃骨头");
        }
        void bark(){
            System.out.println("汪");
        }
    }

用private修饰完之后，现在这个字段已经完全不对外暴露了。用户永远无法访问它。现在我们要通过方法来获取/改变这三个字段。
一般来讲，用于获取/设置private字段的方法的名称一般为setXXX()或getXXX()。一般用public修饰，因为这毕竟是完全安全的。

对于setXXX()方法，一般会接收一个和XXX字段类型相同的参数。方法中把参数赋给字段即可。
对于getXXX()方法，直接把XXX字段return即可。

在Dog类后面加入这几个方法。

    public void setName(String str){   //接收String类型
        name = str;                    //将参数str赋给name字段
    }
    public String getName(){
        return name;                   //返回name字段
    }
       
    public void setAge(int a){         //接收int类型
        age = a;                       //将参数a赋给age字段
    }

    public int getAge(){
        return age;                    //返回age字段
    }
    //下面的方法都是同理
    public void setHeight(int h){
        height = h;
    }
    public int getHeight(){
        return height;
    }

在setXXX()方法中，是将方法的参数赋值个其所对应的字段。由于这些方法在本类当中，就算被声明为private，其也可以被访问。
在getXXX()方法中，是将字段返回。

不过问题还是没有解决。我这样做照样通过setAge()方法可以把年龄设置为-1。但是前面做的只是铺垫。我们可以在方法中对传进来的参数进行判断是否大于0，然后赋值：

        public void setAge(int a){
            if(a>0){        //比较是否大于0
                age = a;    //如果满足就赋值
            }
            else
            {
                System.out.println("非法非法！必须大于0！赋值失败");
            }
        }

好的！现在如果我们还将其赋值为-1：

    class EncapsulationDemo{
        public static void main(String[] args){
            Dog d = new Dog();
            d.setAge(-1);    //调用setAge方法
        }
    }

    //省略Dog类

结果：

    非法非法！必须大于0！赋值失败

现在，这几个字段被我们封装完毕了！我们之后学了异常，还可以在年龄为负数的时候抛出异常呢！

### 本章小结

* 封装是指隐藏对象的属性和实现细节
* 一般对于类的字段不用实例来调用，而是通过方法来设置/获取
* 一定要把字段声明为private！