# `.maxstack` 指令

在 CIL 中声明局部变量

在 CIL 中将参数映射到局部变量

隐藏的 `this` 引用

在 CIL 中表示迭代结构

使用 CIL 构建 .NET 程序集

构建 `CILCars.dll`

构建 `CILCarClient.exe`

理解动态程序集

探索 `System.Reflection.Emit` 命名空间

`System.Reflection.Emit.ILGenerator` 的作用

发出动态程序集

发出程序集和模块集

`ModuleBuilder` 类型的作用

发出 `HelloClass` 类型和 `String` 成员变量

发出构造函数

发出 `SayHello()` 方法

使用动态生成的程序集

总结

![image](img/image01660.jpeg) 第六部分：介绍 .NET 基类库

![image](img/image01660.jpeg) 第 19 章：多线程、并行和异步编程

## 进程/应用程序域/上下文/线程的关系

## 并发问题

## 线程同步的作用

## .NET 委托简述

## 委托的异步特性

`BeginInvoke()` 和 `EndInvoke()` 方法

`System.IAsyncResult` 接口

异步调用方法

同步调用线程

`AsyncCallback` 委托的作用

`AsyncResult` 类的作用

传递和接收自定义状态数据

## `System.Threading` 命名空间

### `System.Threading.Thread` 类

获取当前执行线程的统计信息

`Name` 属性

`Priority` 属性

### 手动创建辅助线程

使用 `ThreadStart` 委托

使用 `ParameterizedThreadStart` 委托

### `AutoResetEvent` 类

### 前台线程和后台线程

## 并发问题

### 使用 C# `lock` 关键字进行同步

### 使用 `System.Threading.Monitor` 类型进行同步

### 使用 `System.Threading.Interlocked` 类型进行同步

### 使用 `[Synchronization]` 特性进行同步

### 使用定时器回调进行编程

## 理解 CLR 线程池

## 使用任务并行库进行并行编程

### `System.Threading.Tasks` 命名空间

### `Parallel` 类的作用

### 使用 `Parallel` 类进行数据并行

### 在辅助线程上访问 UI 元素

### `Task` 类

### 处理取消请求

### 使用 `Parallel` 类进行任务并行

### 并行 LINQ 查询 (PLINQ)

### 选择加入 PLINQ 查询

### 取消 PLINQ 查询

## 使用 `async` 关键字进行异步调用

### 初探 C# `async` 和 `await` 关键字

### 异步方法的命名约定

### 返回 `void` 的异步方法

### 包含多个 `await` 的异步方法

### 使用 Async/Await 改造 AddWithThreads 示例

## 小结

![image](img/image01660.jpeg) 第 20 章：文件 I/O 与对象序列化

## 探索 System.IO 命名空间

### Directory(Info) 与 File(Info) 类型

### 抽象基类 FileSystemInfo

### 使用 DirectoryInfo 类型

### 使用 DirectoryInfo 类型枚举文件

### 使用 DirectoryInfo 类型创建子目录

### 使用 Directory 类型

### 使用 DriveInfo 类类型

### 使用 FileInfo 类

### FileInfo.Create() 方法

### FileInfo.Open() 方法

### FileInfo.OpenRead() 与 FileInfo.OpenWrite() 方法

### FileInfo.OpenText() 方法

### FileInfo.CreateText() 与 FileInfo.AppendText() 方法

### 使用 File 类型

### 其他文件相关成员

### 抽象 Stream 类

### 使用 FileStream

### 使用 StreamWriter 与 StreamReader

### 写入文本文件

### 从文本文件读取

### 直接创建 StreamWriter/StreamReader 类型

### 使用 StringWriter 与 StringReader

### 使用 BinaryWriter 与 BinaryReader

### 以编程方式监视文件

## 理解对象序列化

### 对象图的作用

### 为序列化配置对象

### 定义可序列化的类型

### 公共字段、私有字段与公共属性

### 选择序列化格式化器

### IFormatter 与 IRemotingFormatter 接口

### 格式化器之间的类型保真度

### 使用 BinaryFormatter 序列化对象

### 使用 BinaryFormatter 反序列化对象

### 使用 SoapFormatter 序列化对象

### 使用 XmlSerializer 序列化对象

### 控制生成的 XML 数据

### 序列化对象集合

### 自定义 Soap/Binary 序列化过程

### 深入理解对象序列化

### 使用 ISerializable 自定义序列化

### 使用特性自定义序列化

## 小结

![image](img/image01660.jpeg) 第 21 章：ADO.NET 第一部分：连接层

## ADO.NET 的高级定义

## ADO.NET 的三种面貌

## 理解 ADO.NET 数据提供程序

### 微软提供的 ADO.NET 数据提供程序

### 关于 System.Data.OracleClient.dll 的说明

### 获取第三方 ADO.NET 数据提供程序

### 其他 ADO.NET 命名空间

## System.Data 命名空间的类型

### IDbConnection 接口的作用

### IDbTransaction 接口的作用

### IDbCommand 接口的作用

### IDbDataParameter 与 IDataParameter 接口的作用

### IDbDataAdapter 与 IDataAdapter 接口的作用