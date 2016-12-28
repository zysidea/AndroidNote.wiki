### ArrayList解读
> 源码来自Android SDK中的ArrayList，与JDK中的不一样

### 主要变量
* 扩容增量 **MIN_CAPACITY_INCREMENT**=12
* 数据的大小 **size**
* 内部数组 **Object[] array**

###  初始化
1. 指定容量
```java
public ArrayList(int capacity) {
    if (capacity < 0) {
        throw new IllegalArgumentException("capacity < 0: " + capacity);
    }
    array = (capacity == 0 ? EmptyArray.OBJECT : new Object[capacity]);
}
```
2. 空构造函数
```java
public ArrayList() {
    array = EmptyArray.OBJECT;
}
```
### 扩容机制
Android中的ArrayList扩容机制不一样

#### Android


