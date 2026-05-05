# 目录

![图片](img/csquare.jpg) 关于作者
![图片](img/csquare.jpg) 关于技术审校
![图片](img/csquare.jpg) 致谢
![图片](img/csquare.jpg) 第 1 章：重新认识 C#——深入剖析我们熟知的语言
使用 C# 计算平方数
C# 程序的编译
C# 程序的即时编译（JIT）
理解 C# 语言
标识符
关键字
字面量
注释
类型
数组
变量
变量存储
变量类型
参数
运算符种类
语句
命名空间
类
类的类型
构造函数
字段
方法
属性
索引器
自动实现的属性
结构体
事件
接口
枚举
委托
异常
小结
![图片](img/csquare.jpg) 第 2 章：C# 对象在内存中
.NET 应用程序中的内存
栈
堆
值类型与引用类型
实例化对象
装箱与拆箱
装箱与拆箱操作的性能
垃圾回收
第 0 代
第 1 代
第 2 代
小结
![图片](img/csquare.jpg) 第 3 章：参数
参数
方法状态描述表
指令指针
计算栈
局部变量数组
参数数组
方法信息句柄
局部内存池
返回状态句柄
安全描述符
值类型
按值传递参数
按 `ref` 传递参数
引用类型
按值传递参数
按 `ref` 传递参数
默认参数值
小结
![图片](img/csquare.jpg) 第 4 章：方法
实例方法与静态方法中的 `this` 关键字
运行实例方法时的内存信息
运行静态方法时的内存信息
匿名方法
编译时
扩展方法
扩展方法的内部工作机制
扩展方法与解析
扩展方法与自定义类
小结
![图片](img/csquare.jpg) 第 5 章：自动属性声明
自动属性


隐式类型的局部变量

运行时的 var

设计时的 var

匿名类型

小结

![图片](img/csquare.jpg) 第 6 章：枚举

枚举与 .NET

如何从枚举中获取名称和值

确定项是否已定义

解析

小结

![图片](img/csquare.jpg) 第 7 章：委托

理解委托

使用委托封装内存处理

.NET 中的委托

字段

委托的内部工作

Func 与 Action

Func

Action

小结

![图片](img/csquare.jpg) 第 8 章：事件

理解事件

设计带有事件的类型

EventHandler 声明

事件参数

事件处理程序

订阅者

执行已定义的事件

幕后原理

编译时

运行时

小结

![图片](img/csquare.jpg) 第 9 章：Foreach 与迭代器

状态机

Foreach 语句

声明

Foreach 内部机制

迭代器

迭代器内部

探索状态机 <Power>d__0

检查状态机的内存

小结

![图片](img/csquare.jpg) 第 10 章：字符串数据类型

.NET 中的字符串

字符串对象的实例化

CLR 如何处理字符串实例化

CLR 将字符串加载到堆时检查内存

使用字符数组实例化字符串

CLR 如何处理来自字符数组的字符串实例化

字符串与链式调用

字符串是不可变的

字符串拼接

+ 运算符

连接 IEnumerable\<T\>

连接对象数组

连接对象

连接字符串

StringBuilder

StringBuilder 内部机制

小结

![图片](img/csquare.jpg) 第 11 章：集合详解

.NET 中的集合

Array 类

.NET 中的 Array 类

Array 类成员

List

List\<T\> 的容量和大小

List 声明

List\<T\> 的实例化

List\<T\> 中的添加操作

List\<T\> 中的插入操作

List\<T\> 中的删除操作

List\<T\> 类成员

ArrayList

.NET 中 ArrayList 的容量和大小

ArrayList 声明

ArrayList 的实例化

`ArrayList` 类中的添加和插入操作

在 `ArrayList` 中插入一系列项

`ArrayList` 中的删除操作

`ArrayList` 类的成员

`Array` 与 `ArrayList` 的对比

`Stack`

.NET 中的 `Stack`

`Stack` 的声明

`Stack` 的实例化

`Stack` 中的 `Push` 操作

`Stack` 中的 `Peek` 和 `Pop` 操作

`Stack` 中的 `Clear` 操作

`Stack` 类的成员

`Queue`

.NET 中 `Queue` 的大小

`Queue` 的声明

`Queue` 的实例化

`Queue` 中的 `Enqueue` 和 `Dequeue` 操作

`Queue` 中的 `Clear` 操作

`Queue` 类的成员

`Hashtable`

.NET 中 `Hashtable` 的大小

`Hashtable` 的声明

`Hashtable` 的实例化

`Hashtable` 中的添加操作

`Hashtable` 中的删除操作

`Hashtable` 类的成员

`Dictionary`

.NET 中 `Dictionary` 的大小

`Dictionary` 的声明

`Dictionary` 的实例化

`Dictionary` 中的添加操作

`Dictionary` 的查找

`Dictionary` 类的成员

小结

![images](img/csquare.jpg) 第 12 章：C# 中的 LINQ

.NET 中 LINQ 初探

扩展方法

LINQ 中的 Lambda 表达式和表达式树

LINQ 中的延迟执行

LINQ 中的查询方法

基于筛选和投影的方法

基于分区的方法

连接方法

排序方法

基于分组和连接的方法

基于集合的方法

基于聚合的方法

基于量词的方法

基于元素的方法

基于生成的方法

基于转换的方法

其他方法

小结

![images](img/csquare.jpg) 第 13 章：异常管理

什么是异常？

异常与 .NET Framework

`Exception` 接口

C# 编译器在编译时如何处理异常

运行时探查异常详情

.NET 中的异常处理

异常处理与向上传递

受保护的块

引发与重新引发

堆栈覆盖

CLR 如何在运行时匹配异常

未处理的异常

`using` 语句

小结

![images](img/csquare.jpg) 第 14 章：异步

同步与异步编程

使用 `Task` 进行异步编程

.NET 中的 `Task` 类

`Task` 的创建与等待

`Task` 创建选项的详情

`Task` 状态的详情

`Task` 的延续

使用 `TaskScheduler` 调度 `Task`

用 `ExecutionContext` 捕获上下文

`Task` 的异常

使用 `Async` 和 `Await` 进行异步编程

`Async` 修饰符

`Await`

基于 `Async` 和 `Await` 的异步程序分析

`Async` 的幕后

编译时的 `Async`

运行时的 `Async`

测试用例

当没有返回类型时

当异步方法中有多个 `Await` 语句时

当 `Async` 出现在用户界面中时

基于任务的异步模式

使用取消功能取消正在运行的任务

使用 `IProgress<T>` 和 `Progress` 显示正在运行的任务进度

组合器

小结

![images](img/csquare.jpg) 第 15 章：.NET 中的诊断工具

Windbg 和 Son of Strike 调试扩展 DLL

下载与安装

在 Windbg 中加载 SOS 调试扩展 DLL

SOS 调试扩展 DLL 在 Windbg 中的使用

中间语言反汇编程序

下载与安装

如何使用 ILDasm

.NET Reflector：源代码浏览器

下载与安装

.NET Reflector、ILasm 和 ILDasm

CLR Profiler：内存分析器

下载与安装

内存分析

小结

![images](img/csquare.jpg) 索引

