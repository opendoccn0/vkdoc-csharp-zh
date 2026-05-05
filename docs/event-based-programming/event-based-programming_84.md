# 635

### CommonTypes

### PricedItem

### WorkOrder

**图 13-21.** *CommonTypes 中的常见用户定义类型* **订单处理器**

### 零件调度

`vT`

`vT`

### CommonTypes

`vT`

`vT`

### 开票

### 车辆装配

**图 13-22.** *系统的类型耦合图* 星形模式表明该系统具有理想的耦合性。所有外部组件之间均未相互耦合。非常重要的一点是，`CommonTypes` 组件未与系统中的任何其他组件耦合。由于系统中的许多组件都与包含共享 UDT 的组件耦合，因此如果向 `CommonTypes` 添加一个将 `CommonTypes` 与其他组件进行类型耦合的类型，则可能会发生循环耦合。

[www.it-ebooks.info](http://www.it-ebooks.info/)

