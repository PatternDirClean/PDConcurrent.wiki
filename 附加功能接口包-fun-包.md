### 拓展自
该包下的接口在 `java.util.function` 包下均有对应的接口

该包下的接口对 `java.util.function` 做了拓展，使接口可以抛出异常。

### 使用
建议可以通过传入异常 `Class` 的方式指定异常的类型

在该包下在对应的接口只需要在接口名称前面加一个 `try` 即可

例如 `Supplier` 对应 `trySupplier`