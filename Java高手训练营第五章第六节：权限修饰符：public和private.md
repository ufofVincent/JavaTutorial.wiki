## 5.6 权限修饰符：public和private

### 5.6.1 权限修饰符概述

我们人有许多的信息，这些信息有些是可以对外暴露的，有些是保密的。对外暴露的有姓名、性别等；保密的有年龄（对于女孩来讲）、工资等。

在Java中，也有对类成员进行权限设置的修饰符。权限修饰符一共有四种：private、default、protected、public。由于default和protected涉及到包以及子父类的概念，这里先不讲解。

### 5.6.2 权限修饰符应用

权限修饰符可以修饰类中的字段、方法、构造方法。
被声明为private的成员只能在本类中使用，称之为私有；
被声明为public的成员拥有最高的访问权限，称之为公有。
没有声明的话即是default。

    class PermissionDemo{
        public static void main(String[] args){
            Human h = new Human();
            h.name = "Adam";
            h.gender = "Man";
            h.age = 28;            //非法
            h.salary = 7000;       //非法
        }
    }

    class Human{
        public String name;        //公有字段name
        public String gender;      //公有字段gender
        private int age;           //私有字段age
        private int salary;        //私有字段salary
    }

结果：

    Exception in thread "main" java.lang.Error: Unresolved compilation problems:
         The field Human.age is not visible
         The field Human.salary is not visible
         at PermissionDemo.main(MyClass.java:6)

由于被声明为private的字段只能在本类中使用，PermissionDemo主类不能访问被private修饰的age和salary字段，所以报错。

但是本类中就可以调用这两个私有字段：

    class Human{
        public String name;     //公有字段name
        public String gender;   //公有字段gender
        private int age;        //私有字段age
        private int salary;     //私有字段salary
       
        void introduce(){
            System.out.println("我的名字是"+name);
            System.out.println("我"+age+"岁了");         //合法
            System.out.println("我的工资是"+salary);     //合法
        }
    }

由于introduce()方法和两个private的字段都是在同一个类中，所以说是合法的。
权限修饰符照样可以修饰方法，毕竟方法也是成员之一：

    class Human{
        public String name;
        private int salary;
        private void showSalary(){
            salary = 7000;
            System.out.println(salary);
        }
        public void showName(){
            name = "Adam";
            System.out.println(name);
        }
    }

    class PermissionDemo{
        public static void main(String[] args){
            Human h = new Human();
            h.showName();    //合法
            h.showSalary();//非法
        }
    }

结果：

`   Exception in thread "main" java.lang.Error: Unresolved compilation problem: `
	`The method showSalary() from the type Human is not visible`

	`at PermissionDemo.main(MyClass.java:18)`

### 本章小结

* 权限修饰符用于修饰类成员。可以对其的访问权限进行设置
* 权限从小到达依次为“private、default、protected、public”
* 被声明为private的成员仅能在本类中使用；public是最高权限，即使不同包的类也可以使用