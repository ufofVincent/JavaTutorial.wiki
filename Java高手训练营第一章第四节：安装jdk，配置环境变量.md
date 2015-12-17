## 1.4 安装jdk，配置环境变量


### 1.4.1 JRE、JDK和JVM

JRE全称Java Runtime Environment，中文Java运行环境。如果要运行Java应用程序，必须安装JRE。
JRE下面包含JVM。JVM全称Java Virtual Machine，中文Java虚拟机。简单的来说，JVM是用来阅读你的.class字节码文件的虚拟的、抽象的机器。

>     学生提问：那么JRE就只包含JVM吗？运行Java程序还需要别的东西吗？

>     答：JRE不仅仅只包括JVM。要运行Java程序除了需要虚拟机之外，还需要其他的基础类库、效验器等其他组件。


JDK全称Java Development Kit，中文Java开发工具包。JDK包含编译器javac、jar、javadoc等组件。

简单来说：光要运行Java，装JRE就好了。如果要开发，两者都得安装。

1.4.2 安装JDK

1. 访问[http://www.oracle.com/index.html](Oracle官网)
2. 让鼠标悬浮在Downloads目录下，然后点击左侧的Java for Developers。
![](http://i1.tietuku.com/8f5f379db26b3da6.jpg)
3. 点击Java Platform (JDK) 8u60
![](http://i1.tietuku.com/8c6eada8bcfa09d4.jpg)

4. 稍微向下拉，点击Accept License Agreement，然后下载对应你的平台的JDK。
![](http://i1.tietuku.com/96ccbbd7f8c6014d.jpg)

5. 开始下载

6. 根据提示，安装JDK。

### 1.4.3  配置环境变量（Windows 8系统）

1. 在“我的电脑”下右键“计算机”，点击“属性”菜单

![](http://i3.tietuku.com/d35a6ce8dc404724.png)

2. 在弹出的窗口的左侧，有一个“高级系统设置”，单击它

![](http://i3.tietuku.com/919c773a38f54722.jpg)

3. 点击后会弹出“系统属性”窗口。单击“环境变量”

![](http://i3.tietuku.com/09f22be3a39c8d18.jpg)

4. 弹出“环境变量”窗口之后，点击新建。

![](http://i3.tietuku.com/64c36f9d4776154f.jpg)

5. 输入变量名和变量值，然后单击OK。

`    变量名：JAVA_HOME`

`变量值：C:\Program Files (x86)\Java\jdk1.8.0_11（你的jdk安装路径，因人而异）`

6. 找到已存在的Path路径，单击后点击“编辑”。注意：要选择在系统变量中的Path，而非上边用户变量的PATH。

![](http://i3.tietuku.com/194dc658e5e85095.jpg)

7. 在整个变量值最前端加入一下代码，然后点击OK。

`.;%JAVA_HOME%\bin;`

打开命令提示符，输入javac。如果出现了以下提示，恭喜您配置成功。

![](http://i1.tietuku.com/6fdf7b91fca0e71e.jpg)


### 本章小结：

*     JRE用于运行、JDK用于开发
*     安装JDK
*     在编程之前要配置环境变量
*     通过输入javac命令检测是否配置成功