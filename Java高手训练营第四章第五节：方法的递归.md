## 4.5 方法的递归

### 4.5.1 递归概述

递归是一种算法。指在方法中调用自己。这样的算法可以逐步逼近结果。但是要保证两点：

* 的确是可以趋近结果
* 必须是要有条件的递归，不然是死循环


递归的缺点在于如果递归次数过多，有栈内存溢出的风险。

### 4.5.2 阶乘例子

先简单介绍一下阶乘：

n!=n*(n-1)*(n-2)*(n-3).....*3*2*1

例如7!=7*6*5*4*3*2*1=5040

我们现在通过Java实现：

    static long getFactorial(long num){
        long sum = 0;
        if(num==0){
            return 1;
        }
        else{
            sum = num*getFactorial(num-1);
            return sum;
        }
    }


定义getFactorial方法，返回值和参数都是long类型。
在第七行中完成了递归。getFactorial(num-1)相当于重新调用了方法本身，传进去的参数是num-1。一直重复调用本身直到num==0为止。这个算法就实现了：

    class RecursionDemo{
        public static void main(String[] args){
            System.out.println(getFactorial(5));
        }
       
        static long getFactorial(long num){
            long sum = 0;
            if(num==0){
                return 1;
            }
            else{
                sum = num*getFactorial(num-1);
                return sum;
            }
        }
    }

结果：

![](http://i12.tietuku.com/3eb5f2839b2d33f8.png)

## 本章小结：

* 递归是指方法调用本身
* 递归必须要有一个条件控制，不然会是死循环
* 递归的缺点是如果递归次数过多有栈内存溢出风险