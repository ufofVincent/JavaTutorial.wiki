## 4.4 方法的重载

### 4.4.1  重载概述

Java允许出现多个方法方法名一样但是参数不同的情况，这种情况被称为方法重载。这样大大方便了程序的编写。比如说定义一个加法方法，两个int可以相加、两个double可以相加、两个long也可以相加.....因为重载的存在，我们不需要定义不同名称的方法了。

虚拟机负责判断使用哪个方法。

满足下列情况之一，构成重载

* 参数数量不同
* 参数顺序不同（不同类型）
* 参数类型不同

## 4.4.2 实例

一、参数数量不同：

    static int add(int x, int y){
        return x+y;
    }
    static int add(int x, int y, int z){
        return x+y+z;
    }


二、参数顺序不同：

    static double add(int x, double y){
        return x+y;
    }
    static double add(double y, int x){
        return x+y;
    }

注意：两者类型也得要不同。不然无法构成重载

三、参数类型不同

    static int add(int x, int y){
        return x+y;
    }
    static double add(double x, double y){
        return x+y;
    }


### 本章小结

* 方法重载是指多个同名称的方法拥有不同的参数的情况
* 由虚拟机判断选用哪个方法
* 方法重载在三个情况下发生：数量、顺序、类型