内部使用传统机制 `synchronized` 的锁，使用 `new` 构造时可以传入需要作为锁的对象

相当于
```java
synchronized ( new Object() ){
    // 代码
}
```

该锁读写一致，可通过 `LOCK()` 方法获取内部的锁对象