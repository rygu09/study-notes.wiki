### LRU算法

[LRU缓存算法](https://www.jianshu.com/p/b1ab4a170c3c)

访问一条记录 -> 把链表head 指向当前记录 -> 当前记录中的next指向head之前指向的记录 -> 返回当前数据

每访问一次数据，都把最新的访问的数据放到了链表头部，那链表尾部的数据就是最近没有访问过的数据！！ 当链表满了，从链表尾部开始往前删除指定数目的数据，就能在常数级时间内腾出空间！

先是记录entry，链表里面的node
```
public class Entry{
		public Entry prev; 
		public Entry next; 
		public int value;  
		public int key;
		
		public Entry(int value, int key, Entry prev, Entry next){
			this.value  = value;
			this.key 	= key;
			this.prev   = prev;
			this.next   = next;
		}
	}
```
淘汰算法：
```
// invalid the least used entity
    public void lru(){
    	// here is a way to improve performance, 
    	// if we remove last 10% entries, then this function may called less.
    	
    	// remove the last one
    	Entry entry = this.tail.prev;
    	
    	this.tail.prev = entry.prev;
    	entry.prev.next = this.tail;
    	map.remove(entry.key);
    	this.length--;
    }
```



### LRU算法的应用

- #### Lrucache 内存缓存
- #### DiskLrucache 磁盘缓存

### LruCache的实现原理

```
public class LRUCache {
    private int capacity;
    private Map<Integer, Integer> cache;
    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.cache = new java.util.LinkedHashMap<Integer, Integer> (capacity, 0.75f, true) {
            // 定义put后的移除规则，大于容量就删除eldest
            protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
                return size() > capacity;
            }
        };
    }
    public int get(int key) {
        if (cache.containsKey(key)) {
            return cache.get(key);
        } else
            return -1;
    }
    public void set(int key, int value) {
        cache.put(key, value);
    }
}
```

LruCache中维护了一个集合LinkedHashMap，该LinkedHashMap是以访问顺序排序的。当调用put()方法时，就会在结合中添加元素，并调用trimToSize()判断缓存是否已满，如果满了就用LinkedHashMap的迭代器删除队尾元素，即近期最少访问的元素。当调用get()方法访问缓存对象时，就会调用LinkedHashMap的get()方法获得对应集合元素，同时会更新该元素到队头


通过LinkedHashMap来维护缓存对象列表

LinkedHashMap是由数组+双向链表的数据结构来实现的

一直没访问的对象，将放在队尾，即将被淘汰。而最近访问的对象将放在队头，最后被淘汰

**核心方法**

**trimToSize()**
方法

来判断缓存是否已满，如果满了就不断地删除LinkedHashMap中队尾的元素，即近期最少访问的，直到缓存大小小于最大值
 
 
```
public void trimToSize(int maxSize) {
        //死循环
        while (true) {
            K key;
            V value;
            synchronized (this) {
                //如果map为空并且缓存size不等于0或者缓存size小于0，抛出异常
                if (size < 0 || (map.isEmpty() && size != 0)) {
                    throw new IllegalStateException(getClass().getName()
                            + ".sizeOf() is reporting inconsistent results!");
                }
                //如果缓存大小size小于最大缓存，或者map为空，不需要再删除缓存对象，跳出循环
                if (size <= maxSize || map.isEmpty()) {
                    break;
                }
                //迭代器获取第一个对象，即队尾的元素，近期最少访问的元素
                Map.Entry<K, V> toEvict = map.entrySet().iterator().next();
                key = toEvict.getKey();
                value = toEvict.getValue();
                //删除该对象，并更新缓存大小
                map.remove(key);
                size -= safeSizeOf(key, value);
                evictionCount++;
            }
            entryRemoved(true, key, value, null);
        }
    }
```

