内部使用可重入锁 `ReentrantLock` 实现的锁，使用 `new` 构造时可以传入是否作为公平锁进行

相当于
```java
var lock = new ReentrantLock();

lock.lock();
try {
    // 代码
} finally {
    lock.unlock();
}
```

该锁读写一致，可通过 `LOCK()` 方法获取内部的锁，可通过 `newCondition()` 方法生成一个锁的 `Condition` 对象