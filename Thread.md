# 线程相关
1. [概念](#概念)
2. [锁](#锁)
3. [ThreadLocal](#ThreadLocal)
4. [CAS](#CAS)
5. [事务](#事务)

### 概念
方法级的同步是隐式的有一个ACC_SYNCHRONIZED标志。线程执行同步方法前进入一个监视器，执行后退出该监视器<br>
同步代码块使用monitorenter和monitorexit两个指令实现。 每个对象维护着一个记录着被锁次数的计数器，执行monitorenter计数加1执行monitorexit计数减1<br>
对象头中包含锁状态标志、线程持有的锁等标志<br>
每个对象都与一个monitor相关联，线程可以占有或者释放monitor，同步方法和同步代码块底层都是通过monitor来实现同步的<br>
管程也称为监视器是由ObjectMonitor实现的<br>
多线程场景下，由于时间片在线程间轮换，就会发生原子性问题<br>
一个线程对共享变量的修改，另外一个线程能够立刻看到，我们称为可见性。缓存不能及时刷新到主内存就会导致可见性（一致性）问题<br>
指令重排序：编译器优化的重排序，指令级并行的重排序，内存系统的重排序<br>
final属性不需要使用同步就可以实现线程安全的不可变对象<br>
wait 方法返回后需要重新获取监视器锁才可以继续往下执行<br>
设置 u 的中断状态 => u 线程恢复 => u 获取到监视器锁后抛出InterruptedException异常<br>
volatile通过在volatile变量的操作前后插入内存屏障的方式来禁止指令重排，直接读写主内存保证可见性<br>
volatile不加锁不能解决原子性问题，因此当一个变量依赖旧值时就不能使用volatile<br>
写内存屏障（Store Memory Barrier）可以促使处理器将当前store buffer（存储缓存）的值写回主存<br>
读内存屏障（Load Memory Barrier）可以促使处理器处理invalidate queue（失效队列）避免由于Store Buffer和Invalidate Queue的非实时性带来的问题<br>

### 锁
线程竞争不激烈，并且保持锁的时间短，适合使用自旋锁<br>
如果JIT经过逃逸分析之后发现并无线程安全问题的话，就会做锁消除<br>
当JIT发现一系列连续的操作都对同一个对象反复加锁和解锁，甚至加锁操作出现在循环体中的时候，会将加锁同步的范围扩散（粗化）到整个操作序列的外部<br>
避免死锁：保证加锁顺序是一样的，用超时放弃机制tryLock，死锁检测<br>
```java
Lock lock = new XxxLock();
// ...
boolean isLocked = lock.tryLock(); // 一锁
if (isLocked) { // 二判
  try {
    doSomething(); // 三更新
  } finally {
    lock.unlock(); // 四释放
  }
}
```

### ThreadLocal
ThreadLocalMap是ThreadLocal的静态内部类<br>
Thread定义的成员变量ThreadLocal.ThreadLocalMap threadLocals;<br>
ThreadLocal 对象使用 static final 修饰，在同一个线程内的所有本类的对象都可以操控这个变量<br>
ThreadLocal使用场景：<br>
1. 每个线程需要一个独享的对象，通常是工具类，比如典型的SimpleDateFormat和Random等。通常多线程之间需要拥有同一个对象的副本，那么通常就采用initialValue()方法进行初始化<br>
2. 每个线程内需要保存线程内的全局变量，这样线程在执行多个方法的时候，可以在多个方法中获取这个线程内的全局变量，避免了过度参数传递的问题。如果多个线程中存储不同的信息适合使用set()方法<br>
3. 使用完后加上remove释放内存，因为只把key(即threadLocal对象)设置成了弱引用但value值没有<br>
![threadlocal](https://github.com/james151599/hl-tech/assets/46298170/2963f8c9-b134-409b-95d1-ded58ec79f49)<br>

### CAS
缓存锁定是指CPU对缓存行进行锁定，基于缓存一致性机制来实现的，保证了CAS的原子性<br>
CAS算法会有ABA问题，部分乐观锁通过版本号解决ABA问题(每次访问冲突概率小于 20% 推荐使用乐观锁，重试次数至少3次)<br>
do {<br>
       备份旧数据；<br>
       基于旧数据构造新数据；<br>
} while (!CAS( 内存地址，备份的旧数据，新数据 ))<br>
金融敏感信息使用悲观锁策略<br>