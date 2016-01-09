### 5.11 面向对象三特点：继承

## 5.11.1  生活中的继承

我们将生活中的任意两个事物放在一起，总能找到一些共性。例如苹果和桃子都有种子、铅笔和圆珠笔都可以用来写字、小说和散文都有文字......如果我们向上抽取，让苹果和桃子都在水果类下，“有种子”属性可以定义在水果类中，这样的话苹果和桃子自然而然也有了种子，而不需要在独立的定义一次。

在思考关于继承的问题时，应当明确哪些行为是继承行为，哪些是特有行为。例如动物类中有吃饭和睡觉行为，狗类自然而然也有这两个行为。这种行为叫做继承行为。狗可以看家、啃骨头，这两个行为是动物类没有的，这种行为叫做特有行为。

![](http://i1.tietuku.com/a654086b7daa8c75.jpg)

在编程当中，善用继承特性可以提高代码的复用性以及弹性。减少多余的代码。

### 5.11.2 Java中应用继承

    class Dog{
        //继承行为
        public void sleep(){
            System.out.println("睡觉");
        }
        public void eat(){
            System.out.println("吃");
        }
        //特有行为
        public void lookAfterHouse(){
            System.out.println("看家");
        }
        public void bark(){
            System.out.println("汪");
        }
       
    }

    class Cat{
        //继承行为
        public void sleep(){
            System.out.println("睡觉");
        }
        public void eat(){
            System.out.println("吃");
        }
        //特有行为
        public void catchMouse(){
            System.out.println("抓老鼠");
        }
    }

可以发现，sleep()和eat()方法显得重复。我们可以定义一个Animal父类，在其中定义sleep()和eat()，让Dog类和Cat类继承Animal类，这两个子类就自动拥有了Animal类中的方法。
在Java中，通过关键字extends来实现继承，格式为：

    class 子类名 extends 父类{
    //一些代码
    }

我们刚才的例子可以写成：

    class Animal{
        public void sleep(){
            System.out.println("睡觉");
        }
        public void eat(){
            System.out.println("吃");
        }
    }

    class Dog extends Animal{
        //特有行为
        public void lookAfterHouse(){
            System.out.println("看家");
        }
        public void bark(){
            System.out.println("汪");
        }
       
    }

    class Cat extends Animal{
        //特有行为
        public void catchMouse(){
            System.out.println("抓老鼠");
        }
    }

这样一做，只需要在类中定义特有行为就行了，继承行为自动就会有了。
我们在主方法中创建Dog和Cat的匿名对象，调用继承行为：

    class InheritanceDemo{
        public static void main(String[] args){
            new Dog().sleep();
            new Cat().eat();
        }
    }
    class Animal{
        public void sleep(){
            System.out.println("睡觉");
        }
        public void eat(){
            System.out.println("吃");
        }
    }

    class Dog extends Animal{
        //特有行为
        public void lookAfterHouse(){
            System.out.println("看家");
        }
        public void bark(){
            System.out.println("汪");
        }
       
    }

    class Cat extends Animal{
        //特有行为
        public void catchMouse(){
            System.out.println("抓老鼠");
        }
    }

结果：

    睡觉
    吃

虽然说Cat和Dog类没有定义这两个方法，但是因为其继承了Animal方法，自动拥有了sleep()和eat()类，所以调用完全不成问题。
字段也一样会被继承过来：

    class InheritanceDemo{
        public static void main(String[] args){
            System.out.println(new Dog().x);
            new Cat().eat();
        }
    }
    class Animal{
        int x = 5;
        public void sleep(){
            System.out.println("睡觉");
        }
        public void eat(){
            System.out.println("吃");
        }
    }

    class Dog extends Animal{
        //特有行为
        public void lookAfterHouse(){
            System.out.println("看家");
        }
        public void bark(){
            System.out.println("汪");
        }
       
    }

    class Cat extends Animal{
        //特有行为
        public void catchMouse(){
            System.out.println("抓老鼠");
        }
    }

结果：

    5
    吃

Dog类中并没有定义字段x，而是从Animal类中继承过来的。因此可以通过Dog实例访问这个字段。

### 本章小结

* 两个或多个有相似行为的类可以被提取成一个父类，令其子类继承父类及自动拥有父类有的方法和字段
* 通过extends关键字实现继承
    继承可以提高代码的复用性和弹性