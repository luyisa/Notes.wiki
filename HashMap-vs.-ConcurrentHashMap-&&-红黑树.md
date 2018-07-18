
***

## HashMap
***
* Default size = 16, 每次自动扩展或手动初始化 长度必须都是2的幂（服务于从key映射到index的hash算法，符合hash算法均匀分布的原则）<br/>
    > index = **Hash**（“apple”）<br/>
    > index = **HashCode**（Key） & （Length - 1） --- 取二进制进行位运算<br/>
* HashMap -- PUT/GET<br/>
    * hashMap.put("apple", 0) <br/>
        > -> index=Hash(apple) 使用Hash算法计算index位置<br/>
        > -> index冲突问题使用链表解决，**头插法**<br/>
    * Get<br/>
        > -> 输入的Key做一次Hash映射，得到对应的index<br/>
        > -> 后插入的Entry被查找的可能性更大<br/>
* HashMap 到某临界条件时会resize<br/>
    * Capacity - HashMap 当前长度<br/>
    * LoadFactor - 默认值0.75f<br/>
    * HashMap.Size >= Capacity * LoadFactor （resize的条件）<br/>
* Resize的操作方法<br/>
    * 扩容： 生成新的Entry空数组，长度为原长度的2倍  <br/>
    * **ReHash**：遍历原Entry数组，把所有原Entry重新Hash到新的数组中，重新生成index<br/>
* HashMap非线程安全，Rehash在并发情况下可能会导致链表产生环<br/>
* HashMap中有部分标有**transient**关键字，表明该数据不参与序列化<br/>
* 因为使用头插法在多线程的情况下可能会出现死循环，专栏的下一篇文章里面有说到。JDK8使用尾插法，并且改进了扩容算法，解决了死循环的问题<br/>

***
## ConcurrentHashMap
***
* 高并发情景下，一般使用ConcurrentHashMap<br/>
* 针对HashMap线程安全问题，可以考虑HashTable | Collections.synchronizedMap，但读写操作会对整个集合加锁，阻塞其他邢伟，对性能造成较大影响<br/>
* Segment(HashMap对象） - HashEntry数组，ConcurrentHashMap= 2^n * Segment(二级哈希表）<br/>
* 每个segment都有独立的锁 （在保证线程安全的同时降低锁的粒度）<br/>
* JDK1.8的concurrentHashMap使用的是红黑树+散列表

***
## 红黑树
***

* 链表长度超过8的时候转换成 -- **红黑树**（java8中增加了红黑树）<br/