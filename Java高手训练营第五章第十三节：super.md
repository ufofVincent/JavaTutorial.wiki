## 5.13 super

### 5.13.1 super的使用

我们在上一章中学到了子类对父类的字段/方法复写。复写之后如果我想要调用父类的未被复写的方法/字段是没有办法的。Java为此给我们提供一个叫做super的关键字。

super用于调用父类的方法、字段和构造方法。
语法如下：

    super.字段
    super.方法
    super(父类构造方法参数)  //调用父类的构造方法

注：super()必须是构造方法中的第一个语句。

实例如下：

    class SuperDemo{
        public static void main(String[] args){
            new SubClass().show();
        }
    }

    class SuperClass{
        int num = 10;
    }

    class SubClass extends SuperClass{
        int num = 5;
       
        void show(){
            System.out.println(super.num);
        }
    }

结果：

    10

可以看出来，super.num调用的不是SubClass中的字段num，而是SuperClass中的字段num。

super一样可以调用方法：

    class SuperDemo{
        public static void main(String[] args){
            new SubClass().print();
        }
    }

    class SuperClass{
        int num = 10;
        void show(){
            System.out.println("我是父类");
        }
    }

    class SubClass extends SuperClass{
        int num = 5;
       
        void show(){
            System.out.println("我是子类");
        }
        void print(){
            super.show();
        }
    }

结果：

    我是父类

虽然子类复写了show()方法，但是print方法中通过super调用了父类的show()方法。所以打印出来的是“我是父类”。

    class SuperDemo{
        public static void main(String[] args){
            new SubClass();
        }
    }

    class SuperClass{
        SuperClass(){
            System.out.println("父类构造方法");
        }
    }

    class SubClass extends SuperClass{
        SubClass(){
            super();
            System.out.println("子类构造方法");
        }
    }

结果：

    父类构造方法
    子类构造方法

我们已经讲过了，子类中的构造方法是先调用父类的构造方法的。所以说其实在SubClass类的构造方法中的第一句加入了一个super()。如果你不写这个super()，依旧会给你写上一个。

### 本章小结

* super用于调用父类的字段、方法、构造方法
* 格式如下：super.字段、super.方法、super()