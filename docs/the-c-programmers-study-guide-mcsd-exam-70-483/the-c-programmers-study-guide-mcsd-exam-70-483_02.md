# 目录

## 第 1 章：C# 基础

- 程序结构与语言基础
- 第一个 C# 程序
- 变量与数据类型
- C# 中的运算符
- C# 中的表达式
- 类型转换
- `var` 关键字
- C# 中的数组
- 实现程序流程
- 决策结构
- 决策运算符
- C# 中的循环
- C# 中的跳转语句
- C# 中的方法
- 命名参数
- 可选参数
- 使用 `ref` 关键字按引用传递
- 使用 `out` 关键字按引用传递
- 使用 `Params` 数组传递不限数量的方法参数
- 本章小结
- 代码挑战
- 模拟试题

## 第 2 章：C# 中的类型

- 理解类型
- 创建类型
- 枚举
- 结构体
- 类
- 类型与内存管理
- 值类型
- 引用类型
- 堆
- 栈
- 寄存器
- C# 中的特殊类型
- `System.Object` 类型
- 匿名类型
- 动态类型
- 可空类型
- 静态类型
- 类型转换
- 隐式类型转换
- 显式类型转换
- 用户定义的类型转换
- 本章小结
- 代码挑战
- 模拟试题

## 第 3 章：面向对象编程入门

- 面向对象编程简介
- 面向对象编程的四大特性
- 封装
- 访问修饰符
- 数据保护
- 继承
- 多层继承
- 抽象类
- 接口
- 隐式实现接口
- 显式实现接口
- 多态
- 静态多态
- 动态多态
- 本章小结
- 代码挑战
- 模拟试题

## 第 4 章：C# 高级特性

- 装箱与拆箱
- 装箱
- 拆箱
- 装箱与拆箱的性能
- 泛型
- 泛型类型参数的约束
- 泛型方法
- 集合
- `System.Collections`
- `System.Collections.Generics`
- `System.Collections.Concurrent`
- 实现框架接口
- `IEnumerable` 与 `IEnumerable<T>`
- `IEnumerator` 与 `IEnumerator<T>`
- `ICollection` 与 `ICollection<T>`
- `IList` 与 `IList<T>`
- `IComparable` 与 `IComparable<T>`
- `IComparer` 与 `IComparer<T>`
- `IEquatable<T>`
- 字符串处理
- `StringBuilder`
- `StringReader`
- `StringWriter`
- 枚举字符串方法
- `String.Format` 方法
- 本章小结
- 代码挑战
- 模拟试题

## 第 5 章：实现委托与事件

- 委托
- 多播委托
- 常用内置委托
- 委托中的变体
- 委托的问题
- 匿名方法
- Lambda 表达式
- 事件
- 使用内置委托实现事件
- 事件的优点
- 本章小结
- 代码挑战
- 模拟试题

## 第 6 章：深入 LINQ

- LINQ 简介
- 为什么使用 LINQ
- LINQ 的类型
- 理解 LINQ 运算符
- 筛选运算符
- 投影运算符
- 连接运算符
- 分组运算符
- 分区运算符
- 聚合
- 理解 LINQ 语法
- 方法语法
- 查询语法
- 使用 LINQ 查询
- 支持 LINQ 的 C# 特性
- 查询操作的组成部分
- 用于查询数据的 LINQ 运算符
- LINQ to XML
- 创建 XML 数据
- 更新 XML 数据
- 读取 XML 数据
- 本章小结
- 代码挑战
- 模拟试题

## 第 7 章：管理对象生命周期

- 对象生命周期基础
- 对象的创建
- 对象的销毁
- .NET 垃圾回收基础
- 垃圾回收何时运行
- 垃圾回收器与托管堆
- 代
- 垃圾回收的步骤
- 管理非托管资源
- 实现 `IDisposable` 以释放非托管资源
- 在 `try`/`finally` 块中调用 `Dispose`
- 在 using 语句中调用 `Dispose`
- 可释放模式
- 内存泄漏
- 管理内存泄漏
- 本章小结
- 代码挑战
- 模拟试题

## 第 8 章：多线程、异步与并行编程

- 线程的使用
- 创建并启动线程
- `Thread.Join()`
- 前台线程与后台线程
- 向线程传递参数化方法
- `Thread.Sleep(milliseconds)`
- `ThreadPriority`
- `ThreadStatic`
- 线程池
- 任务的使用
- 创建并运行任务
- 创建并运行任务`<Result>`
- 等待一个或多个任务
- 使用延续操作链接多个任务
- 嵌套任务
- 多线程中变量的同步
- 死锁
- `CancellationToken`
- 使 UI 响应
- 如何使用 Async 和 Await 使 UI 响应
- 防止应用程序出现跨线程问题
- 并行编程
- 并发集合
- `Parallel.For` 与 `Parallel.Foreach`
- PLINQ
- 本章小结
- 代码挑战
- 模拟试题

## 第 9 章：异常处理与验证应用程序输入

- 异常简介
- 处理异常
- `try-catch`
- `try-catch (ExceptionType ex)`
- `try-catch (ExceptionType)`
- `try-catch-finally`
- `try-finally`
- 使用多个 Catch 块处理多个异常
- 抛出异常
- 重新抛出异常
- 抛出包含内部异常的异常
- 创建自定义异常
- 验证应用程序输入
- 正则表达式
- 本章小结
- 代码挑战
- 模拟试题

## 第 10 章：文件 I/O 操作

- 驱动器操作
- 目录操作
- `Directory` 与 `DirectoryInfo`
- 文件操作
- `File` 与 `FileInfo`
- 流操作
- `FileStream`
- `MemoryStream`
- `BufferedStream`
- 文件读写器操作
- `StringReader` 与 `StringWriter`
- `BinaryReader` 与 `BinaryWriter`
- `StreamReader` 与 `StreamWriter`
- 网络通信
- 异步文件 I/O 操作
- 文件 I/O 中的 Async 和 Await
- 本章小结
- 代码挑战
- 模拟试题

## 第 11 章：序列化与反序列化

- 序列化与反序列化
- 序列化
- 反序列化
- 图示表示
- 解释
- 二进制序列化
- 使用二进制序列化器
- XML 序列化
- 使用 XML 序列化器
- 使用 DataContract 序列化器
- JSON 序列化
- 使用 `DataContractJsonSerializer`
- 使用 `JavaScriptSerializer`
- 自定义序列化
- 使用 `ISerializable`
- 序列化性能比较
- 本章小结
- 代码挑战
- 模拟试题

## 第 12 章：消费数据

- 数据库操作
- ADO.NET
- 数据提供程序
- 连接
- 命令
- ADO.NET 的概念组成部分
- 连接层
- 断开连接层
- 实体框架
- 消费 XML 和 JSON 数据
- XML 数据
- JSON 数据
- Web 服务操作
- ASMX Web 服务
- WCF Web 服务
- WCF Web 服务与 ASMX Web 服务对比
- 本章小结
- 代码挑战
- 模拟试题

## 第 13 章：加密技术

- 加密技术
- 加密
- 密码分析
- 图示表示
- 加密类型
- 对称加密
- 非对称加密
- 实现密钥管理
- 对称密钥
- 非对称密钥
- 加密流
- 使用 `ProtectedData` 类
- `Protect()`
- `Unprotect`
- 管理与创建数字证书
- 创建并安装证书
- 使用 `System.Security` 命名空间
- 代码访问安全性 (CAS)
- 声明式
- 命令式
- 哈希
- 加盐哈希
- 选择合适的算法
- 使用 `SecureString` 类
- 本章小结
- 代码挑战
- 模拟试题

## 第 14 章：程序集与反射

- 程序集简介
- 代码编译时
- 程序集的类型
- 程序集的用途
- 创建和使用自定义程序集
- 动态链接库 (.DLL)
- 可执行文件 (.EXE)
- WinMD 程序集
- 创建 WinMD 程序集
- 全局程序集缓存 (GAC)
- 在 GAC 中安装程序集
- `AssemblyInfo.cs`
- C# 中的反射
- 反射的使用
- C# 中的特性
- 创建自定义特性
- 使用 `ILdasm.exe` 查看程序集内容
- 本章小结
- 代码挑战
- 模拟试题

## 第 15 章：调试与诊断

- 调试
- 选择合适的生成类型
- 创建和管理编译器指令
- 理解 PDB 和符号
- 诊断
- 检测应用程序
- 日志记录与跟踪
- 分析应用程序性能
- 本章小结
- 代码挑战
- 模拟试题

## 第 16 章：模拟试题

- 目标 1：管理程序流程
- 目标 2：创建和使用类型
- 目标 3：调试应用程序并实现安全性
- 目标 4：实现数据访问

