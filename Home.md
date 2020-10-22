<p align="center">
<img src="https://images.gitee.com/uploads/images/2020/1022/231243_f2ae30da_2071767.png" width="229" height="210" alt="Icon"/>

# PDConcurrent

![JDK 14](https://img.shields.io/badge/JDK-14-green.svg "SDK")
![Apache 2](https://img.shields.io/badge/license-Apache%202-blue.svg "License")

-------------------------------------------------------------------------------

## 简介

轻量级，高可靠，基于接口代码插入和 java 原生并发管理实现的 java 并发管理工具，可让开发人员省去处理并发的一些细节。

接口统一采用读写锁规范，可使用接口中不同的工厂方法，构造内部使用不同并发实现的管理工具。

使用接口将运行的代码传入并发域中，可通过接口抛出异常与返回数据，亦可将 try 块中的代码通过接口的方式插入并发域中的 try 块中。

## 使用

请导入其 `jar` 文件,文件在 **发行版** 或项目的 **jar** 文件夹下可以找到。

**发行版中可以看到全部版本<br/>项目下的 jar 文件夹是当前最新的每夜版**

接着根据自己的环境进行导入
> 具体导入方法请 百度 或者 Google

### 示例
对应传统锁的用法
```java
public class Main {
     // 锁对象
     private final SyLock LOCK = new ObjLock();

     public static void main(String[] args) {

         // 使用
         LOCK.read(() -> System.out.println("asd"));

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
        }, Throwable::printStackTrace, () -> {});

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

### 说明

带 `try` 前缀的为可以在接口中拋异常的方法，但是第一个参数要传入抛出的异常的 `Class`。

所有接口均可有返回数据以及无返回，接口名称相同。根据接口代码是否有返回进行隐式转化。

以下方法仅在使用读写锁的时候会有读写域区别，其他管理方法均无区别。
但还是建议区分好。

`read()` & `tryread()` 申请读取锁

`write()` & `trywrite()` 申请写入锁

**不同的锁类型还会有内部的专有方法**

### 锁
目前一共就三个锁

- [ObjLock](ObjLock?sort_id=2054753)
- [ReLock](ReLock?sort_id=2054757)
- [RWLock](RWLock?sort_id=2054758)

均可通过 `SyLock.new[ 对应的锁类名 ]()` 获取实例，也可以直接 `new`

例如

`SyLock sy = SyLock.newObjLock()`

`SyLock sy = new ObjLock()`