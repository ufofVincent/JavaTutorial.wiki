## 2.5 数值比较、逻辑运算以及位运算

### 2.5.1 数值比较

上一次我们学习了如何进行四则运算和取余数。现在我们来学习对数值类进行比较。比较的结果返回的是一个布尔类型。
比较运算符：
大于：>
小于：<
等于：==（请勿和赋值运算符“=”混淆）
大于等于：>=
小于等于<=
不等于：!=

    class Comparison{
        public static void main(String[] agrs){
            int a = 3;
            int b = 5;
            //开始比较
            boolean isGreater = a>b;
            boolean isLesser = a<b;
            boolean isEqual = a==b;
            boolean isGreaterOrEqual = a>=b;
            boolean isLesserOrEqual = a<=b;
            boolean isNotEqual = a!=b;
            
            System.out.println("a>b吗？"+isGreater);
            System.out.println("a<b吗？"+isLesser);
            System.out.println("a=b吗？"+isEqual);
            System.out.println("a>=b吗？"+isGreaterOrEqual);
            System.out.println("a<=b吗？"+isLesserOrEqual);
            System.out.println("a!=b吗？"+isNotEqual);
        }
    }

结果：

![](http://i13.tietuku.com/53e6ab377cce081b.png)

在这里面，我用上了所有的比较运算符，分别把结果赋给了几个布尔类型。然后在对布尔进行输出。

### 2.5.2 逻辑运算

Java为我们提供了四种逻辑运算的运算符，这四个运算符相对应的运算为：与、或、非、异或。其他的扩展的逻辑门可以通过上述的逻辑门进行组合运算来达到。

我先来简单的介绍一下这四种逻辑门：

与的真值表：

![](http://i12.tietuku.com/ceda40ff7dacd4a4.png)

换句话说，只有所有输入都为真，输出才为真。

或的真值表：

![](http://i4.tietuku.com/246d40872989ec72.png)

只要有一个输入为真，输出则为真。

非的真值表：

![](http://i4.tietuku.com/b0d7ef3f2110cdf0.png)

可以理解为是对输入的“取反”。若为真，输出假；若为假，输出真。

异或的真值表：

![](http://i12.tietuku.com/db1e9f5dc582c80f.png)

若两个输入不同，则输出真；反之亦然。

好的，对这四个逻辑门有了了解之后，我们再来看看Java中为我们提供的运算符：

与：&或&&
或：|或||
非：!（请勿与比较运算符!=混淆）
异或：^

    class BitwiseDemo{
        public static void main(String[] args){
            boolean a = true;
            boolean b = false;
            
            boolean and = a&&b;
            boolean or = a||b;
            boolean notA = !a;
            boolean notB = !b;
            boolean xor = a^b;
            
            System.out.println("a&&b="+and);
            System.out.println("a||b="+or);
            System.out.println("!a="+notA);
            System.out.println("!b="+notB);
            System.out.println("a^b="+xor);
        }
    }

结果：

![](http://i13.tietuku.com/70a13b8647697449.png)

我们来分析一下：
在这个例子当中，由于a和b并非都为真，所以a&&b为假；a和b之间有一个真，所以a||b为真；a为真，所以!a为假；b为假，所以!b为真；a和b一个是真一个是假，两者不同，所以a^b为真。

>     学生提问：那么“&”和“&&”，“|”和“||”真的没有什么区别吗？

>     回答：其实有区别，主要有两点。第一点：与和非中有两个布尔参与运算。先说与运算。如果第一个布尔为假，那么结果肯定为假，两者的区别是&&一旦看到第一个布尔为假，就不会管第二个了，直接返回假；若使用&，就算第一个为假，他也会计算后面的布尔。或运算一样，如果第一个为真，结果肯定为真。若使用||，第一个为真，就不会去管第二个了，直接返回真；若使用|，就算第一个布尔是真，他也会去计算第二个布尔。这是第一点。第二点：&&和||双方只能用布尔类型来运算。但是&和|双方也可以是数值类。这点我们马上会讲。


## 2.5.3 数值类的逻辑运算

首先，数值类要进行逻辑运算的话需要用&或|，而非&&或||。
我们先看一段代码和结果，然后再来分析究竟结果的原理。

    class BitwiseDemo2{
        public static void main(String[] agrs){
            int num1 = 42;
            int num2 = 18;
            
            int and = num1&num2;
            int or = num1|num2;
            
            System.out.println(num1+"&"+num2+"="+and);
            System.out.println(num1+"|"+num2+"="+or);
        }
    }

结果：

![](http://i13.tietuku.com/ec1239cba45a40b4.png)

好的，现在我们来分析一下究竟为什么是这个得数。

首先我们要把42和18转换成原码二进制：

42转换为二进制为0101010
18转换为二进制为010010

我们要干的事情首先是像我们学数学的时候列一个竖式：

![](http://i3.tietuku.com/ea35baf2f9dd2e53.jpg)

把相对应的位的两个数字进行与/或运算（1为true，0为false）：

![](http://i3.tietuku.com/40c74624ec2ba9c0.jpg)

拿与运算举例：第一位是两个0，那就相当于false&&false，结果还是false，所以是0.
第二位是1和1，那就是1。
接下来，把得到的数转换回十进制：

![](http://i3.tietuku.com/18fe0ca63fc48d6c.jpg)

那就是我们所得到的结果。

### 2.5.4 位运算

位运算是对二进制进行左移、右移、无符号右移运算的统称。

左移运算符：<<
右移运算符：>>
无符号右移：>>>

先演示左移：

    class BitwiseDemo3 {
        public static void main(String[] args) {
            int num = 15;
            
            System.out.println(num << 2);
        }
    }

结果：

![](http://i13.tietuku.com/5246174615d4f195.png)

我们来分析一下为什么结果是这样的。

首先我们把15转换成二进制的形式。15的二进制是1111，为了便于理解，我在1111之前加上四个0：

![](http://i1.tietuku.com/71618ab8b64b24df.jpg)

现在呢，我们要把“1111”向左移两位，这样的话，最前面的两个0就被抛弃了，变成001111：

![](http://i1.tietuku.com/577e47e201af9a1e.jpg)

之后，我们得要在001111后面补上两个0，就变成了00111100。然后我们把这个数转换成十进制，那就是60。

总结一下：左移就是高位舍弃，低位补零。

右移和无符号右移

    class Bitwise4Demo {
        public static void main(String[] args) {
            int num = 19;
            
            System.out.println(num >> 2);
            System.out.println(num >>> 2);
        }
    }

结果：

![](http://i13.tietuku.com/da893cf9519b62d6.png)

也一样，我们先把19转换成二进制，那就是10011：

![](http://i3.tietuku.com/ef17babd7d68481d.jpg)

100在转换成十进制就是4。

那么右移和无符号右移有什么区别呢？

右移在补数字方面有所讲究：如果原来的数字是正数，那就在高位补若干个0；如果是负数，补若干个1。在刚才的例子当中，19是正数，所以在移位之后，补的是0。

无符号右移就是无论如何都是补0，就算原本的数字是负数。

我们把这三种运算写成代数的形式：

![](http://i3.tietuku.com/c199a9614ed7a8fa.jpg)

（无符号右移没有找到公式，抱歉）

### 本章小结：

* Java提供比较运算符、逻辑运算符，以及位运算符
* 比较运算符返回的是一个布尔；逻辑运算符返回什么取决于输入；位运算符返回数值