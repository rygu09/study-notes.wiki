### Arraylist 动态扩容

当我们在ArrayList中增加元素的时候，会使用add函数。他会将元素放到末尾。具体实现如下：

```
public boolean add(E e) {
    ensureCapacityInternal(size + 1);  // Increments modCount!!
    elementData[size++] = e;
    return true;
}
```

ensureCapacityInternal函数是自动扩容机制的核心：

```
private void ensureCapacityInternal(int minCapacity) {
    if (elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
        minCapacity = Math.max(DEFAULT_CAPACITY, minCapacity);
    }
    ensureExplicitCapacity(minCapacity);
}
private void ensureExplicitCapacity(int minCapacity) {
    modCount++;
    // overflow-conscious code
    if (minCapacity - elementData.length > 0)
        grow(minCapacity);
}
private void grow(int minCapacity) {
    // overflow-conscious code
    int oldCapacity = elementData.length;
    // 扩展为原来的1.5倍
    int newCapacity = oldCapacity + (oldCapacity >> 1);
    // 如果扩为1.5倍还不满足需求，直接扩为需求值
    if (newCapacity - minCapacity < 0)
        newCapacity = minCapacity;
    if (newCapacity - MAX_ARRAY_SIZE > 0)
        newCapacity = hugeCapacity(minCapacity);
    // minCapacity is usually close to size, so this is a win:
    elementData = Arrays.copyOf(elementData, newCapacity);
}
```

当增加数据的时候，如果ArrayList的大小已经不满足需求时，那么就将数组变为原长度的1.5倍，之后的操作就是把老的数组拷到新的数组里面。例如，默认的数组大小是10，也就是说当我们add10个元素之后，再进行一次add时，就会发生自动扩容，数组长度由10变为了15

### Arraylist和vector

Arraylist非线程安全，动态扩容50%，扩容量小于vector，性能上高一些。

vector线程安全，动态扩容100%

### Hashmap

- 特点：可以接收null的键值，无序，非同步，底层存储着Entry（hash，key，value，next）对象

- 工作原理：

    通过Hash算法计算对应key的hash值存储对象
    
    将K/Y传给put（）方法时，调用hashcode计算hash值，得到在table中的位置
    
    如果存储的key的hash1值对应的table位置存在元素，HashMap通过链表将产生冲突的元素组织起来
    
    当冲突元素超过某个限制（默认是8），则使用红黑树来替换链表，从而提高速度