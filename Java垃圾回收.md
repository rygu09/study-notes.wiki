## java垃圾回收
JVM虚拟机对内存中没有引用的对象占据的内存空间进行回收

主要发生在堆中（new出来的对象）

### 0、堆内存分配区域

**新生代**

Eden和Survivor区，Survivor区由FromSpace（Survivor0）和ToSpace（Survivor1）

Eden满了触发**Minor GC**

新生代大小可以由-Xmn来控制，也可以用-XX:SurvivorRatio来控制Eden和Survivor的比例

**老年代**

在年轻代中经历了N次垃圾回收后仍然存活的对象，就会被放到年老代中。因此，可以认为年老代中存放的都是一些生命周期较长的对象

老年代满了就会触发一次**Full GC**，也就是新生代、老年代都进行回收

**持久代**

用于存放静态文件（class类、方法）和常量等

JVM用持久代(PermanetGeneration)来存放方法区，可通过-XX:PermSize和-XX:MaxPermSize来指定最小值和最大值

对永久代的回收主要回收两部分内容：废弃常量和无用的类

### 1、判定、标记可回收的对象
- 引用计数法
  
    给每个对象一个引用计数器，有引用+1，失去引用-1，当引用计数器为0时即可回收
- 可达性分析算法

    从GC Root开始向下搜索，搜索走过的路径称为引用链，当一个对象到GC Root没有引用链时被判定为可回收对象
    
### 2、回收算法

- 标记—清除算法

    ![image](http://static.zybuluo.com/Rico123/mkqv5cf4vg8v72wvxtz0abwz/%E6%A0%87%E8%AE%B0-%E6%B8%85%E9%99%A4%E7%AE%97%E6%B3%95)
    #### 缺点：
    - 效率不高  
    - 产生大量内存碎片，在需要分配较大对象时，无法找到足够的连续空间而不得不提前触发另一次垃圾收集动作
    

- 复制算法

    将内存分为两块，一块满了时，将存活对象复制到另一块内存，把当前内存一次清理掉  
    
    #### 用于新生代，有大量对象被回收，只有少量存活
    
    ![image](http://images.cnblogs.com/cnblogs_com/aigongsi/201204/201204131741429242.jpg)
    
- 标记—整理算法
    所有存活对象向一端移动，清理掉边界以外的内存
    #### 用于老年代

    ![image](http://static.zybuluo.com/Rico123/0gzyeoiz3mf7n20jitv2g2aw/%E5%A4%8D%E5%88%B6%E7%AE%97%E6%B3%95)  
