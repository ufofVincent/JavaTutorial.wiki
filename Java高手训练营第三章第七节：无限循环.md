## 3.7  无限循环

### 3.7.1  无限循环概述

Java并没有为我们提供专门的无限循环的循环结构。但是我们可以通过对之前的while和for进行一些小小的改动来实现无限循环。

无限循环照样可以被break和continue。

### 3.7.2 通过while实现

while是否接着循环取决于是否满足他的逻辑表达式。如果我们就给他写一个字面量true，每一次循环都可以满足这个条件，自然就是无限循环。

    class InfiniteLoopDemo{
        public static void main(String[] args){
            while(true){
                //一些语句
            }
        }
    }

每一次循环来判断是否满足条件，都是true，自然就是无限循环的。

### 3.7.3 通过for来实现

for中的第二个表达式就是是否接着循环的判据。可以像上面一样，也写一个字面量true，也可以实现无限循环。
还有另一种方法，第二个表达式可以什么都不写（但是分号得要有）：

    class InfiniteLoopDemo{
        public static void main(String[] args){
            for(int x=0;;x++){
                //一些语句
            }
        }
    }

甚至另外两个表达式也可以什么都不写：

    class InfiniteLoopDemo{
        public static void main(String[] args){
            for(;;){
                //一些语句
            }
        }
    }

都可以实现无限循环。

### 本章小结

* Java没有为我们提供专门的无限循环循环结构，但是可以通过对while和for的小小的变动来实现
* 无限循环照样可以被break和continue
* while后面的表达式若为字面量true，无限循环
* for第二个表达式若为true，或什么都没有，无限循环
