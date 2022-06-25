<p align="center">
<img src="https://images.gitee.com/uploads/images/2020/1022/231243_f2ae30da_2071767.png" width="229" height="210" alt="Icon"/>

## 使用

请导入其 `jar` 文件,文件在 **发行版** 或项目的 **jar** 文件夹下可以找到。

其中 ` PDConcurrent_all.jar` 是包含了源码的包

**发行版中可以看到全部版本<br/>项目下的 jar 文件夹是当前最新的每夜版**

接着根据自己的环境进行导入
> 具体导入方法请 百度 或者 Google

### 快速使用示例

```java
// 尝试申请读锁
SyLock.newObjLock().read(() -> {
    // 并发域代码内容
    [return null;]? // 可选择是否返回
});

// 尝试申请写锁
SyLock.newObjLock().write(() -> {
    [return null;]?
});
```

以上即为核心用法，将需要并发处理的代码通过一个 `Runnable` 接口包起来。启用并发管理以及停止并发管理部分的的代码由本工具封装，直接通过上述代码的方式传入需要运行的内容即可

### 锁
目前一共就三个锁

- [ObjLock](ObjLock?sort_id=2054753)
- [ReLock](ReLock?sort_id=2054757)
- [RWLock](RWLock?sort_id=2054758)

均可通过 `SyLock.new[ 对应的锁类名 ]()` 获取实例，也可以直接 `new`

例如

`SyLock sy = SyLock.newObjLock()`

`SyLock sy = new ObjLock()`

### 说明

带 `try` 前缀的为可以在接口中拋异常的方法，但是第一个参数要传入抛出的异常的 `Class`。

所有接口均可有返回数据以及无返回，接口名称相同。根据接口代码是否有返回进行隐式转化。

以下方法仅在使用读写锁的时候会有读写域区别，其他管理方法均无区别。
但还是建议区分好。

`read()` & `tryread()` 申请读取锁

`write()` & `trywrite()` 申请写入锁

**不同的锁类型还会有内部的专有方法**

### 对比示例
对应传统锁的用法
```java
public class Main {
     // 锁对象
     private final SyLock LOCK = new ObjLock();

     public static void main(String[] args) {

         // 使用
         LOCK.read(() -> {
             System.out.println("asd");
         });

         //  不使用
         synchronized ( LOCK ){
             System.out.println("asd");
         }

     }
}
```
try** 类型用法，如传入后面的两个参数 [catch 块代码和 finally 块代码] 将不会抛出异常
```java
public class Main {
    // 锁对象
    private final SyLock LOCK = new ObjLock();

    public static
    void main(String[] args) {

        // 使用
        LOCK.tryread(IOException.class, () -> {
            System.out.println("asd");
            throw new IOException();
        },  e -> {
            e.printStackTrace();
        }, () -> {});

        //  不使用
        try {
            synchronized ( LOCK ){
                System.out.println("asd");
                throw new IOException();
            }
        } catch ( IOException e ) {
            e.printStackTrace();
        } finally {
        }

    }
}
```