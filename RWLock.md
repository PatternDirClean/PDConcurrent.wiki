内部使用可重入读写锁 `ReentrantReadWriteLock` 实现的锁，使用 `new` 构造时可以传入是否作为公平锁进行

相当于
```java
var lock = new ReentrantReadWriteLock();

lock.readLock().lock();
try {
    // 读取部分的代码
} finally {
    lock.readLock().unlock();
}

lock.writeLock().lock();
try {
    // 写入部分的代码
} finally {
    lock.writeLock().unlock();
}
```

该锁读写区分，读使用 `ReentrantReadWriteLock.ReadLock`，写使用 `ReentrantReadWriteLock.WriteLock`

可通过 `LOCK()`，`Read_LOCK()`，`Write_LOCK` 方法获取内部的锁。

可通过 `newReadCondition()`，`newWriteCondition()` 方法生成一个对应锁的 `Condition` 对象