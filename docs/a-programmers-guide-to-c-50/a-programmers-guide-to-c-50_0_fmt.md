# C# 5.0 程序员指南

![image](img/cover.jpg)

埃里克·冈纳森
尼克·温霍尔特

![image](img/FM-01.jpg)

`C# 5.0 程序员指南`

版权所有 © 2012 埃里克·冈纳森与尼克·温霍尔特

本作品受版权保护。出版商保留所有权利，无论涉及全部或部分材料，具体包括翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理形式的复制权，以及信息存储与检索的传输权、电子改编权、计算机软件权，或目前已知或未来开发的任何类似或不同方法的权利。法律保留的例外情况包括：与评论或学术分析相关的简短摘录，或专门为输入计算机系统并执行而提供的材料，仅供购买者独家使用。仅允许在出版商所在地现行版权法的规定下复制本出版物或其部分内容，且必须始终获得斯普林格的许可。使用许可可通过版权清算中心的 RightsLink 获取。违反者将根据相应版权法被起诉。

ISBN-13（平装）：`978-1-4302-4593-3`

ISBN-13（电子版）：`978-1-4302-4594-0`

本书中可能出现商标名称、标识和图像。我们不会在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标权。

本出版物中使用的商品名称、商标、服务标记及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的立场表达。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。

## 出版团队

总裁与出版商：保罗·曼宁
首席编辑：格温南·斯皮林
技术审校：乔纳森·艾伦
编辑委员会：史蒂夫·安格林、尤恩·巴克利、加里·康奈尔、路易丝·科里根、摩根·埃特尔、乔纳森·格尼克、乔纳森·哈塞尔、罗伯特·哈钦森、米歇尔·洛曼、詹姆斯·马卡姆、马修·穆迪、杰夫·奥尔森、杰弗里·佩珀、道格拉斯·庞迪克、本·雷诺-克拉克、多米尼克·谢克沙夫特、格温南·斯皮林、马特·韦德、汤姆·韦尔什
协调编辑：凯文·谢
文字编辑：金·温普塞特
排版：SPi Global
索引编制：SPi Global
美术设计：SPi Global
封面设计：安娜·伊什琴科

## 购书与联系

全球图书贸易发行由斯普林格科学与商业媒体纽约公司负责，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：`(201) 348-4505`，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。

如需翻译相关信息，请发送电子邮件至 `rights@apress.com`，或访问 `www.apress.com`。

Apress 及 friends of ED 的书籍可批量购买用于学术、企业或促销用途。大多数图书也提供电子版和许可证。更多信息请参考我们的特殊批量销售–电子书许可网页：`www.apress.com/bulk-sales`。

作者在本书中引用的任何源代码或其他补充材料，读者可在 `www.apress.com` 获取。有关如何找到本书源代码的详细信息，请访问 `www.apress.com/source-code`。

## 献词

*献给托尼·容让，他超越时代，引领我进入编程世界。*

——埃里克·冈纳森

# 内容概览

前言
关于作者
关于技术审校者
致谢
引言

![image](img/sq1.jpg) 第 1 章：C# 与 .NET 运行时及库
![image](img/sq1.jpg) 第 2 章：C# 快速入门与 C# 开发
![image](img/sq1.jpg) 第 3 章：类入门
![image](img/sq1.jpg) 第 4 章：基类与继承
![image](img/sq1.jpg) 第 5 章：异常处理
![image](img/sq1.jpg) 第 6 章：成员可访问性与重载
![image](img/sq1.jpg) 第 7 章：类的其他细节
![image](img/sq1.jpg) 第 8 章：结构体（值类型）
![image](img/sq1.jpg) 第 9 章：接口
![image](img/sq1.jpg) 第 10 章：版本控制与别名
![image](img/sq1.jpg) 第 11 章：语句与执行流程
![image](img/sq1.jpg) 第 12 章：变量作用域与明确赋值
![image](img/sq1.jpg) 第 13 章：运算符与表达式
![image](img/sq1.jpg) 第 14 章：类型转换
![image](img/sq1.jpg) 第 15 章：数组
![image](img/sq1.jpg) 第 16 章：属性
![image](img/sq1.jpg) 第 17 章：泛型类型
![image](img/sq1.jpg) 第 18 章：索引器、枚举器与迭代器
![image](img/sq1.jpg) 第 19 章：字符串
![image](img/sq1.jpg) 第 20 章：枚举
![image](img/sq1.jpg) 第 21 章：特性
![image](img/sq1.jpg) 第 22 章：委托、匿名方法与 Lambda 表达式
![image](img/sq1.jpg) 第 23 章：事件
![image](img/sq1.jpg) 第 24 章：动态类型
![image](img/sq1.jpg) 第 25 章：用户自定义类型转换
![image](img/sq1.jpg) 第 26 章：运算符重载
![image](img/sq1.jpg) 第 27 章：可空类型
![image](img/sq1.jpg) 第 28 章：LINQ to Objects
![image](img/sq1.jpg) 第 29 章：LINQ to XML
![image](img/sq1.jpg) 第 30 章：LINQ to SQL
![image](img/sq1.jpg) 第 31 章：其他语言细节
![image](img/sq1.jpg) 第 32 章：与 .NET Framework 交朋友
![image](img/sq1.jpg) 第 33 章：`System.Array` 与集合类
![image](img/sq1.jpg) 第 34 章：多线程
![image](img/sq1.jpg) 第 35 章：异步与并行编程
![image](img/sq1.jpg) 第 36 章：运行时代码生成
![image](img/sq1.jpg) 第 37 章：互操作
![image](img/sq1.jpg) 第 38 章：.NET 基类库概述
![image](img/sq1.jpg) 第 39 章：深入 C#
![image](img/sq1.jpg) 第 40 章：日志记录与调试技术
![image](img/sq1.jpg) 第 41 章：集成开发环境与实用工具
索引

# 目录

## 前言

## 关于作者

## 关于技术审校者

## 致谢

## 引言

### 第 1 章：C# 与 .NET 运行时及库

### 第 2 章：C# 快速入门与 C# 开发
你好，宇宙
命名空间与 `using` 语句
命名空间与程序集
基本数据类型
类、结构体与接口
语句
枚举
委托与事件
属性与索引器
特性
在 C# 中进行开发
值得关注的工具

### 第 3 章：类入门
一个简单的类
成员函数
`ref` 与 `out` 参数
重载

### 第 4 章：基类与继承
工程师类
简单继承
工程师数组
虚函数
抽象类
密封类与方法

### 第 5 章：异常处理
返回码有什么问题？
尝试与捕获
选择合适的 `catch` 块
将异常传递给调用者
调用者需谨慎
调用者易混淆
调用者需知情
用户定义的异常类
`Finally` 块
顶级异常处理器
效率与开销
设计指南
异常是特殊情况
选择合适的异常进行包装
异常应尽可能具体
重试逻辑
重新抛出
仅在能执行有用操作时才捕获

### 第 6 章：成员可访问性与重载
类的可访问性
在成员上使用 `internal`
扩展 `internal` 的可访问性
`Protected`
`Internal Protected`
类与成员可访问性的交互
可访问性总结
方法重载
方法隐藏
更好的转换
可变长度参数列表
默认参数
命名参数

### 第 7 章：其他类细节
嵌套类
其他嵌套
匿名类型
创建、初始化、销毁
构造函数
初始化
析构函数
管理非内存资源

# IDisposable 与 using 语句

## IDisposable 与长生命周期对象

## 静态字段

## 静态成员函数

## 静态构造函数

## 常量

## 只读字段

## 扩展方法

## 使用指南

## 对象初始化器

## 静态类

## 分部类与分部方法

# 第 8 章：结构体（值类型）

![images](img/sq1.jpg)

## Point 结构体

## 装箱与拆箱

## 结构体与构造函数

## 可变结构体

## 设计指南

### 不可变类

# 第 9 章：接口

![images](img/sq1.jpg)

## 一个简单示例

## 使用接口

## `as` 运算符

## 接口与继承

## 设计指南

### 多重实现

### 显式接口实现

### 实现隐藏

### 基于接口的接口

### 接口与结构体

# 第 10 章：版本控制与别名

![images](img/sq1.jpg)

## 版本控制示例

## 为版本控制编写代码

## 类型别名

## 外部程序集别名

# 第 11 章：语句与执行流

![images](img/sq1.jpg)

## 选择语句

### If

### Switch

## 迭代语句

### While

### Do

### For

### Foreach

## 跳转语句

### Break

### Continue

### Goto

### Return

## 其他语句

### lock

### using

### try、catch 和 finally

### checked 和 unchecked

### yield

# 第 12 章：变量作用域与明确赋值

![images](img/sq1.jpg)

## 明确赋值

### 明确赋值与类成员

### 明确赋值与数组

# 第 13 章：运算符与表达式

![images](img/sq1.jpg)

## 运算符优先级

## 内置运算符

## 用户自定义运算符

## 数值提升

## 算术运算符

### 一元加 (`+`)

### 一元减 (`-`)

### 按位取反 (`~`)

### 加法 (`+`)

### 减法 (`-`)

### 乘法 (`*`)

### 除法 (`/`)

### 取余 (`%`)

### 移位 (`<<` 和 `>>`)

### 自增与自减 (`++` 和 `--`)

## 关系运算符与逻辑运算符

### 逻辑非 (`!`)

### 关系运算符

### 逻辑运算符

### 条件运算符 (`?:`)

### 空合并运算符 (`??`)

## 赋值运算符

### 简单赋值

### 复合赋值

## 类型运算符

### `typeof`

### `is`

### `as`

## 已检查和未检查表达式

## 类型推断 (`var`)

## 最佳实践

# 第 14 章：转换

![images](img/sq1.jpg)

## 数值类型

### 转换与成员查找

### 显式数值转换

### 已检查的转换

## 类（引用类型）的转换

### 从对象到对象的基类

### 从对象到对象实现的接口

### 从对象到对象可能实现的接口

### 从一种接口类型到另一种

## 结构体（值类型）的转换

# 第 15 章：数组

![images](img/sq1.jpg)

## 数组初始化

## 多维数组与交错数组

### 多维数组

### 交错数组

### 引用类型的数组

## 数组转换

## `System.Array` 类型

### 排序与搜索

### 反转

# 第 16 章：属性

![images](img/sq1.jpg)

## 访问器

## 属性与继承

## 使用属性

### 设置值时的副作用

### 静态属性

### 属性效率

### 属性可访问性

### 虚属性

### 自动实现的属性

### 属性与字段

# 第 17 章：泛型类型

![images](img/sq1.jpg)

## 整数列表

## 约束

### 接口约束

### 基类约束

### 类和结构体约束

### 多重约束

## 类型的默认值

## 泛型接口与继承

## 泛型方法

## 泛型委托

## 协变与逆变

### 逆变

## 泛型与效率

## 泛型命名指南

# 第 18 章：索引器、枚举器和迭代器

![images](img/sq1.jpg)

## 使用整数索引进行索引

## 使用字符串索引进行索引

## 使用多个参数进行索引

## 索引器的设计指南

## 对象枚举

### 枚举器和 Foreach

### 启用枚举

## 迭代器

### 命名迭代器

### 迭代器与泛型类型

### 迭代器与资源管理

# 第 19 章：字符串

![images](img/sq1.jpg)

## 操作

### 字符串字面量

### 字符串编码与转换

### 将对象转换为字符串

### 示例

### `StringBuilder`

## 正则表达式

### 正则表达式选项

### 更复杂的解析

# 第 20 章：枚举

![images](img/sq1.jpg)

## 线条样式枚举

## 枚举基类型

## 初始化

## 位标志枚举

## 转换

## `System.Enum` 类型

# 第 21 章：特性

![images](img/sq1.jpg)

## 使用特性

## 更多细节

### 自定义特性

### 特性用法

### 特性参数

### 获取特性值

# 第 22 章：委托、匿名方法和 Lambda 表达式

![images](img/sq1.jpg)

## 使用委托

### 委托到实例成员

### 多播

### 委托作为静态成员

## 匿名方法

## Lambda 表达式

### 实现

### 变量捕获

## 指南

### 参数命名

### 方法、匿名委托还是 Lambda？

# 第 23 章：事件

![images](img/sq1.jpg)

## 使用委托的简单示例

## 添加和移除函数

## 安全的事件调用

## `EventHandler <T>`

## 自定义添加和移除

# 第 24 章：动态类型

![images](img/sq1.jpg)

## `dynamic` 关键字

## 动态失败

## 使用 `dynamic` 的泛型算术

## 使用指南

# 第 25 章：用户自定义转换

![images](img/sq1.jpg)

## 简单示例

### 转换前与转换后

### 结构体之间的转换

### 类与转换前及转换后

## 设计指南

### 隐式转换是安全转换

### 在更复杂的类型中定义转换

### 层次结构的转换与反向转换

### 仅在需要时添加转换

### 其他语言中的转换操作

### 工作原理

### 转换查找

# 第 26 章：运算符重载

![images](img/sq1.jpg)

## 一元运算符

## 二元运算符

## 示例

## 限制条件

## 指导原则

### 复数类

# 第 27 章：可空类型

![images](img/sq1.jpg)

## 简单示例

## 使用可空类型

### 空值合并

### 可空类型与相等性

# 第 28 章：LINQ to Objects

![images](img/sq1.jpg)

## LINQ to Objects 入门

### 数据筛选

### 数据转换

### 序列串联

### 幕后原理

### 查询表达式

### 自定义序列方法

### 序列方法参考

### 聚合方法

### 转换方法

### 提取方法

### 子集方法

### 排序方法

### 全序列方法

### 条件方法

### 生成器方法

### `Join()`

### `GroupBy()`

# 第 29 章：LINQ to XML

![images](img/sq1.jpg)

## “老派”玩法

## LINQ to XML

### 创建 XML

### 命名空间

### 解析 XML

# 第 30 章：LINQ to SQL

![images](img/sq1.jpg)

## 手动连接

## 查询与类生成

## LINQ to SQL

### 表连接

### 工作原理

### 修改数据

### 存储过程

## LINQ to Entities

# 第 31 章：其他语言细节

![images](img/sq1.jpg)

## 主函数

### 返回整型状态

### 命令行参数

### 多个主函数

## 预处理

### 预处理指令

### 其他预处理器函数

## 词法细节

### 标识符

### 关键字

### 字面量

### 布尔值

### 整型

### 实数

### 字符

### 字符串

### 注释

### 扩展内部可访问性

# 第 32 章：与 .NET Framework 交朋友

![images](img/sq1.jpg)

## `ToString( )`

### 对象相等性

### 哈希与 `GetHashCode()` 方法

### 设计指南

#### 值类型指南

#### 引用类型指南

# 第 33 章：`System.Array` 与集合类

![images](img/sq1.jpg)

## 排序与搜索

### 指定排序顺序

### 多重排序顺序

### 临时排序顺序

### 重载关系运算符

## 哈希码的高级用法

## 同步集合

## 不区分大小写的集合

## 集合类

### 设计指南

# 第 34 章：线程

![images](img/sq1.jpg)

## 数据保护与同步

### 一个略有缺陷的示例

### 保护技术

### 互斥体

### 访问重排序与 Volatile

## 单例模式

## 线程

### 线程连接

### 使用 WaitHandle 等待

# 第 35 章：异步与并行编程

![images](img/sq1.jpg)

## 发展历程

### 线程池

### 任务介绍

### 带返回值的任务

## `async` 和 `await` 关键字

### 任务与完成端口

### 任务与并行操作

### 数据并行

### PLinq

### 设计指南

# 第 36 章：运行时代码生成

![images](img/sq1.jpg)

## 加载程序集

### 使其动态化

## 运行时代码生成

### 用代码表达算法

### 翻译与加载代码

### 调用代码

### 设计指南

### 作为服务的 C# 编译器

# 第 37 章：互操作

![images](img/sq1.jpg)

## COM 对象

## 调用原生 DLL 函数

## 指针与声明式固定

### 结构布局

### 调用带结构参数的函数

### 固定大小缓冲区

### 挂接 Windows 回调

## `Marshal` 类

### 设计指南

# 第 38 章：.NET 基类库概述

![images](img/sq1.jpg)

## 数字格式化

### 标准格式字符串

### 自定义格式字符串

## 日期与时间格式化

## 自定义对象格式化

## 数字解析

### 使用 `TryParse` 避免异常

## 输入与输出

### 二进制

### 文本

### XML

### 写入文件

### 读取文件

### 遍历目录

### 启动进程

## 序列化

### 自定义序列化

### XML 序列化

### `XmlSerializer` 还是 `XElement`？

### 读取网页

### 访问环境设置

# 第 39 章：深入 C#

![images](img/sq1.jpg)

## C# 风格

### 命名

## 库作者指南

### 类命名

## 不安全上下文

## XML 文档

### 编译器支持标签

### 生成真实文档

### XML 文档标签

### XML 包含文件

.NET 运行时中的垃圾回收

分配

标记与压缩

代

终结

控制 GC 行为

深入反射

列出程序集中的所有类型

查找成员

调用函数

处理泛型

优化

## 第 40 章：日志记录与调试技术

![images](img/sq1.jpg)

条件方法

断言

更改断言行为

向调试或跟踪输出添加其他消息

使用开关控制调试和跟踪

`BooleanSwitch`

`TraceSwitch`

用户定义的开关

捕获进程元数据

改善调试器体验

`DebuggerDisplay` 特性

更改现有类型的显示

更改类型的详细信息显示

详细信息显示的完全自定义

调试器可视化工具

调试 .NET Framework

## 第 41 章：IDE 与实用工具

![images](img/sq1.jpg)

IDE

单元测试与 TDD

测试工具/运行器

反汇编器与反编译器

混淆器

通用生产力工具

正则表达式

性能分析器

解答你的疑问

索引

## 前言

那是 1999 年 1 月 4 日，Visual C++ 团队刚刚结束假期回到工作岗位，准备为 Visual C++ 的新版本做最后的润色。¹ 我们召开了一次意外的团队会议，发现整个开发部门都在转换方向；我们的版本被取消了，我们将转而开发一个新事物，它后来成为了 .NET 托管环境、库和编译器。

我从 C++ 编译器解析器的测试主管，转为我们正在构建的一种新语言的测试主管——这种语言将天然契合这个新环境。当时，语言规范还处于萌芽阶段，为了理解这种语言应该如何工作，我加入了设计团队。这带来了一段非常愉快的时光，与一小群非常聪明的人一起工作。几年后，我们向世界发布了 C# 和 .NET 的第一个版本，从反响来看，很明显，为微软平台开发将从此不同。

从我第一次拿起语言规范那天起，已经过去了 12 年多。C# 在首次发布时就是我梦寐以求的那种语言，而像 Linq 这样的创新更是让它变得更好。我相信，最近新增的功能，如异步支持以及将编译器视为服务，将继续这一传统。

希望你喜欢这次对语言背后的探索。

——埃里克·冈纳森

¹ 如果我没记错的话，那应该是 Visual C++ V6.5。

## 关于作者

![image](img/9781430245933_unFigFM-01.jpg)

在侥幸逃脱打孔卡时代之后，`埃里克·冈纳森`在多家公司工作过，之后加入微软，参与了 Visual C++、Visual C#、Windows DVD Maker、Microsoft HealthVault 以及最近在工程卓越团队中的内部工具开发。

他是 C# 语言设计团队的成员，参与了该语言早期版本的开发，并在那段时间撰写了一个访问量很高的博客。

业余时间，他喜欢滑雪和滑雪教学、带领自行车骑行、做家居装修、从事微控制器项目，以及用第三人称写自己。

![image](img/9781430245933_unFigFM-03.jpg)

`尼克·维恩霍尔特`是一位长期居住在悉尼的 .NET 开发者。拥有 15 年经验和三项 MVP 奖项，尼克多年来在 .NET 社区中扮演了积极角色，包括共同创立了定期成功举办多年的悉尼深度 .NET 用户组，以及为 Apress 撰写了 2003 年出版的《最大化 .NET 性能》。尼克作为本书第三版的作者，在本书的开发中发挥了关键作用。

## 关于技术审校

![image](img/9781430245933_unFigFM-02.jpg)

`乔纳森·艾伦`是新闻网站 InfoQ 的首席编辑，也是咨询公司 Cynergy 的软件开发人员。他在 20 世纪 90 年代末开始为一家健康诊所从事 MIS 项目，逐步将其从 Access 和 Excel 提升为企业级解决方案。在花五年时间为金融领域编写自动化交易系统后，他决定转向高端用户界面开发。业余时间，他喜欢研究和撰写关于 15 至 17 世纪西方武术的文章。

## 致谢

感谢多年来所有帮助我完成这个项目的人，包括回答问题的团队成员、Apress 的团队，以及在我犯错时发来礼貌指正的读者们。

特别感谢我的配偶和子女，他们再次为这个项目的最新版本牺牲了家庭时间。

——埃里克·冈纳森

## 引言

当我开始撰写本书的第一版时，我得到了一些非常睿智的建议：“写一本你希望存在的书。”

这不是一本教你如何编写代码的书，也不是一份详细的语言规范。它旨在解释 C# 如何工作以及为何如此工作——这是一本专业 C# 开发者会想要阅读的书。

### 本书读者对象

本书面向希望理解 C# 为何如此设计以及如何有效使用它的软件开发人员。内容假设读者熟悉面向对象编程概念。

### 本书结构

在几章入门内容之后，本书将从较简单的 C# 特性逐步深入到更复杂的特性。你可以按顺序阅读各章，循序渐进地掌握整个语言。也可以选择某一章来了解特定功能的细节。

如果你是 C# 新手，我建议你从属性、泛型、委托和事件以及 Linq 相关章节开始阅读。这些是 C# 与其他语言差异最大的领域。

如果你对语言语法的细节更感兴趣，可能会发现从 MSDN 下载 C# 语言参考文档会很有帮助。

### 下载代码

本书示例的代码可在 Apress 网站 `www.apress.com` 上获取。你可以在本书的信息页面上找到链接。向下滚动并点击“源代码/下载”选项卡。

### 联系作者

作为作者，令人谦卑的一点是，尽管技术审阅者和文字编辑付出了最大努力，任何书籍中都难免会出现错误和解释不清之处。如果你发现了此类错误或有任何意见，可以通过 `csharpguide@outlook.com` 与我联系。

## 第 1 章

![image](img/frontdot.jpg)

C# 与 .NET 运行时和库

如果你正在阅读本章，我猜你对深入学习 C# 感兴趣。欢迎你。

本书主要介绍 C# 语言，但在深入细节之前，了解编写 C# 代码的环境基础非常重要。

C# 编译器会将 C# 程序转换为一种中间语言，这种语言只能由 .NET 公共语言运行时 (CLR) 执行。针对运行时设计的语言有时被称为*托管语言*¹，与不需要运行时² 因此直接在硬件上运行³ 的非托管语言（如 C++）形成对比。

.NET 运行时管理内存分配、安全性、类型安全、异常处理以及许多其他底层问题。.NET 运行时存在多种不同的变体，运行环境涵盖从多处理器服务器到智能手机再到微控制器。

要执行有用的任务，你的 C# 代码将使用 .NET 基类库 (BCL) 中的代码。BCL 包含许多程序可能用到的类，并支持以下功能：

*   执行网络操作

*   执行 I/O 操作

*   管理安全性

*   全球化程序⁴

*   文本处理

*   访问数据库

*   操作 XML

*   与事件日志记录、跟踪和其他诊断操作交互

*   使用非托管代码

*   动态创建和调用代码

BCL 非常庞大，容易让人感到困惑；其各种功能被组织成*命名空间*。例如，`System.Globalization` 命名空间用于支持全球化，`System.XML` 命名空间用于操作 XML，等等。

在 BCL 之上，是专门用于创建特定类型应用程序或服务的专用库，包括：

*   控制台应用程序

*   使用 Windows 窗体或 Windows 演示基础 (WPF) 的 Windows GUI 应用程序

*   ASP.NET（Web）应用程序

*   Windows 服务

*   使用 Windows 通信基础 (WCF) 的面向服务的应用程序

*   启用工作流的应用程序，Windows 工作流基础 (WF)

*   Windows 8 应用程序

*   Windows Phone 应用程序

基类库和所有其他库统称为 .NET Framework。

### 托管代码与非托管代码

如果你习惯于编写非托管代码，编写 C# 代码可能会让你感到有些不安。运行时管理了一些你以前自己控制的事情，这确实降低了你的灵活性。在探索了 .NET Framework 的功能之后，我相信你会发现，在绝大多数情况下，使用 C# 可以更快、更高质量地编写代码。

¹ Java 是另一种托管语言；它使用 Java 虚拟机 (JVM) 运行，而 Visual Basic 当然也是运行在 CLR 上的另一种语言。

² 令人困惑的是，C 和 C++ 使用 C 运行时，这是一个库的集合，而不是像 .NET 运行时那样的运行时。

³ Microsoft Visual C++ 既可以用作托管语言，也可以用作非托管语言（或两者兼用）。

⁴ 全球化帮助开发人员编写可在世界不同地区使用的应用程序。它帮助应用程序支持多种语言、不同的日期和数字格式等。

## 第 2 章

![image](img/frontdot.jpg)

C# 快速入门与 C# 开发

本章对 C# 语言进行快速概述。它假定读者具备一定的编程知识，因此不会提供非常详细的介绍。如果这里的解释让你感到困惑，请查阅本书后面关于特定主题的更详细解释。

本章的第二部分讨论如何获取 C# 编译器以及使用 Visual Studio 开发 C# 应用程序的优势。

### 你好，宇宙

作为 SETI¹ 的支持者，我认为编写一个“你好，宇宙”程序比传统的“你好，世界”程序更为合适。

## 命名空间和 Using 语句

如前所述，.NET 运行时为所有程序信息（或元数据）提供了一个统一的命名空间。`using System` 子句是一种引用 `System` 命名空间中类的方式，这样在使用这些类时就不必在类型名称前加上 `System`。`System` 命名空间包含许多有用的类，其中之一是 `Console` 类，它用于与控制台（或 DOS 窗口，或命令行，对于那些从未见过控制台的人来说）进行通信。

由于 C# 中没有全局函数，该示例声明了一个名为 `Hello` 的类，其中包含作为执行入口点的静态 `Main()` 函数。`Main()` 可以声明为无参数或带有一个字符串数组。由于它是起始函数，因此必须是一个静态函数，这意味着它不与对象的实例相关联。

函数的第一行调用了 `Console` 类的 `WriteLine()` 函数，该函数会将“Hello, Universe”写入控制台。`for` 循环遍历传入的参数，然后为命令行上的每个参数输出一行。

```csharp
using System;
class Hello
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Hello, Universe");
        // 遍历命令行参数，
        // 并打印它们
        for (int arg = 0; arg < args.Length; arg++)
        {
            Console.WriteLine("Arg {0}: {1}", arg, args[arg]);
        }
    }
}
```

.NET 运行时中的命名空间用于将类和其他类型组织成一个单一的层次结构。正确使用命名空间将使类易于使用，并防止与其他作者编写的类发生冲突。

命名空间也可以被视为一种为类和其他类型指定长而有用的名称的方法，而无需每次都输入完整的名称。

命名空间使用 `namespace` 语句定义。对于多级组织，命名空间可以嵌套：

```csharp
namespace Outer
{
    namespace Inner
    {
        class MyClass
        {
            public static void Function() {}
        }
    }
}
```

这需要大量的输入和缩进，因此可以通过使用以下方式简化：

```csharp
namespace Outer.Inner
{
    class MyClass
    {
        public static void Function() {}
    }
}
```

一个源文件可以定义多个命名空间，但在大多数情况下，一个文件中的所有代码都位于单个命名空间中。

类的完全限定名（命名空间名称后跟类名）可能会变得相当长。以下是此类的一个示例：

```csharp
System.Xml.Serialization.Advanced.SchemaImporterExtension
```

每次使用这个类时都要写出完整的类名会非常繁琐，因此我们可以添加一个 `using` 语句：

```csharp
using System.Xml.Serialization.Advanced;
```

这条语句的意思是：“将此命名空间内定义的所有类型视为它们前面没有命名空间”，这允许我们使用

```csharp
SchemaImporterExtension
```

来代替完整名称。`using` 语句仅对直接位于该命名空间内的类型有效；如果我们有以下 `using` 语句：

```csharp
using System.Xml.Serialization;
```

我们将无法使用以下名称：

```csharp
Advanced.SchemaImporterExtension
```

由于世界上的名称数量有限，有时会出现两个不同命名空间中使用相同名称的情况。名称相同的类型或命名空间之间的冲突始终可以通过使用类型的完全限定名来解决。如果类嵌套很深，这可能会是一个非常长的名称，因此 `using` 子句有一种变体，允许为类定义别名：

```csharp
using ThatConsoleClass = System.Console;
class Hello
{
    public static void Main()
    {
        ThatConsoleClass.WriteLine("Hello");
    }
}
```

为了使代码更具可读性，本书中的示例很少使用命名空间，但在大多数实际代码中应该使用它们。

## 命名空间和程序集

只有当 C# 编译器能够定位到某个对象时，才能在 C# 源文件中使用该对象。默认情况下，编译器只会打开名为 `mscorlib.dll` 的单个程序集，该程序集包含公共语言运行时的核心功能。

要引用位于其他程序集中的对象，必须将程序集文件的名称传递给编译器。这可以通过在命令行中使用 `/r:<assembly>` 选项来完成，或者通过 Visual Studio IDE 中向 C# 项目添加引用来完成。

通常，对象所在的命名空间与其所在的程序集名称之间存在关联。例如，`System.Net` 命名空间及其子命名空间中的类型位于 `System.Net.dll` 程序集中。这可能会根据该程序集中对象的使用模式进行修订；命名空间中一个大型或很少使用的类型可能位于一个单独的程序集中。

对象所在程序集的确切名称可以在该对象的在线 MSDN 文档中找到。

## 基本数据类型

C# 支持常见的数据类型集。对于 C# 支持的每种数据类型，都有一个对应的底层 .NET 公共语言运行时类型。例如，C# 中的 `int` 类型映射到运行时中的 `System.Int32` 类型。`System.Int32` 可以在大多数使用 `int` 的地方使用，但不推荐这样做，因为它会使代码更难阅读。

基本数据类型在表 2-1 中描述。所有运行时类型都可以在 .NET 公共语言运行时的 `System` 命名空间中找到。

表 2-1. C# 中的基本数据类型

![image](img/Table02-01.jpg)

基本（或内置）类型与用户定义类型之间的区别在很大程度上是人为的，因为用户定义类型可以像内置类型一样运行。实际上，内置数据类型和用户定义数据类型之间唯一的真正区别在于，可以为内置类型编写字面量值。

数据类型分为值类型和引用类型。*值类型*要么在栈上分配，要么在结构体中内联分配。*引用类型*在堆上分配。

引用类型和值类型都派生自最终的基类 `object`。在值类型需要像 `object` 一样行为的情况下，会在堆上分配一个使值类型看起来像引用对象的包装器，并将值类型的值复制到其中。此过程称为*装箱*，逆过程称为*拆箱*。装箱和拆箱允许您将*任何*类型视为 `object`。这使得可以编写以下代码：

```csharp
using System;
class Hello
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Value is: {0}", 3);
    }
}
```

在这种情况下，整数 `3` 被装箱，并在装箱后的值上调用 `Int32.ToString()` 函数。

C# 数组可以声明为多维形式或交错形式。更高级的数据结构，例如栈和哈希表，可以在 `System.Collections` 和 `System.Collections.Generic` 命名空间中找到。

## 类、结构和接口

在 C# 中，`class` 关键字用于声明引用类型（堆分配），`struct` 关键字用于声明值类型。结构用于需要像内置类型一样行为的轻量级对象，而类用于所有其他情况。例如，`int` 类型是值类型，`string` 类型是引用类型。图 2-1 详细说明了它们的工作原理。

![9781430245933_Fig02-01.jpg](img/9781430245933_Fig02-01.jpg)

图 2-1 . 值类型和引用类型的分配

C# 和 .NET 运行时不支持类的多重继承，但支持接口的多重实现。

## 语句

C# 中的语句类似于 C++ 语句，但进行了一些修改以减少出错的可能性，² 并增加了一些新语句。`foreach` 语句用于遍历数组和集合，`lock` 语句用于线程场景中的互斥，`checked` 和 `unchecked` 语句用于控制算术运算和转换中的溢出检查。

## 枚举

枚举用于以清晰且类型安全的方式声明一组相关的常量——例如控件可以使用的颜色。例如：

```csharp
enum Colors
{
    red,
    green,
    blue
}
```

枚举在第 20 章中有更详细的介绍。

## 委托和事件

委托是函数指针的类型安全、面向对象的实现，并用于许多组件需要回调使用它的组件的情况。它们被用作事件的基础，这使得委托可以轻松地为事件注册。它们在第 22 章中讨论。

## 属性和索引器

# C# 属性和索引器

C# 支持属性和索引器，这对于将对象的接口与对象的实现分离非常有用。属性或索引器不是允许用户直接访问字段或数组，而是允许指定一个代码块来执行访问，同时仍然允许像使用字段或数组一样使用。这是一个简单的示例：

```csharp
using System;
class Circle
{
    public int Radius
    {
       get
       {
            return(m_radius);
       }
       set
       {
            m_radius = value;
            Draw();
       }
    }
    public void Draw()
    {
       Console.WriteLine("Drawing circle of radius: {0}", radius);
    }
    int m_radius;
}
class Test
{
    public static void Main()
    {
       Circle c = new Circle();
       c.Radius = 35;
    }
}
```

当 `Radius` 属性的值被 `get` 或 `set` 时，会调用 `get` 或 `set` 块（称为访问器）中的代码。

## 特性

特性（Attributes）在 C# 和 .NET 框架中用于将声明性信息从代码编写者传递给其他对此信息感兴趣的代码。它们可用于指定对象的哪些字段应被序列化、运行对象时应使用什么事务上下文、如何将字段封送到本机函数，或如何在类浏览器中显示类。

特性在方括号内指定。一个典型的特性用法可能如下所示：

```csharp
[CodeReview("12/31/1999", Comment = "Well done")]
```

特性信息在运行时通过称为*反射*的过程进行检索。可以轻松编写新特性，将其应用于代码元素（如类、成员或参数），并通过反射进行检索。

## 使用 C# 进行开发

要使用 C# 编程，你需要一种构建 C# 程序的方法。你可以通过命令行编译器、Visual Studio 或编程编辑器的 C# 包来实现这一点。

Visual Studio 为开发 C# 程序提供了极佳的环境。如果成本是个问题，Visual Studio Express 产品涵盖了大多数开发场景，此外还有 SharpDevelop IDE 可用。两者均可免费获取。

如果你的目标平台是非 Microsoft 平台，Mono 项目提供了一个可针对 Linux、iOS 和 Android 的 C# 环境。

## 值得关注的工具

在 C# 开发过程中，你可能会发现一些有用的工具。以下各节将讨论这些工具。

### ILDASM

`ILDASM`（中间语言反汇编器）是软件开发工具包（SDK）中最有用的工具。它可以打开一个程序集，显示该程序集中的所有类型、为这些类型定义了哪些方法，以及为该方法生成的 IL。

这在很多方面都很有用。与对象浏览器类似，它可用于查找程序集中存在哪些内容，但它也可用于查找特定方法是如何实现的。此功能可用于回答一些关于 C# 的问题。

例如，如果你想了解 C# 是否会在编译时连接常量字符串，测试起来很容易。首先，创建一个简短的程序：

```csharp
using System;
class Test
{
    public static void Main()
    {
       Console.WriteLine("Hello " + "World");
    }
}
```

程序编译后，可以使用 `ILDASM` 查看 `Main()` 的 IL：

```il
.method public hidebysig static void Main() cil managed
{
  .entrypoint
  // Code size       11 (0xb)
  .maxstack 8
  IL_0000: ldstr      "Hello World"
  IL_0005: call       void [mscorlib]System.Console::WriteLine(string)
  IL_000a: ret
} // end of method Test::Main
```

即使不了解 IL 语言的细节，也很明显这两个字符串被连接成了一个字符串。

### 反编译器

.NET 程序集中元数据的存在使得将程序集反编译回 C# 代码成为可能。³ 有几种可用的反编译器；我最近一直在使用 JetBrains 的 `DotPeek`。

### 混淆器

如果你担心代码中的知识产权，你可以对代码使用混淆器，使其在反编译后更难理解。Visual Studio 附带了一个功能受限的 `Dotfuscator` 版本。

在决定使用特定的混淆器来混淆代码之前，花些时间了解它能为你提供什么。

### NGEN

`NGEN`（本机映像生成器）是一种在程序执行之前将 IL 转换为本机处理器代码的工具，而不是按需执行。

乍一看，这似乎是一种规避即时编译（JIT）方法许多缺点的方法；只需预编译代码，性能就会更好，并且没有人能够解码 IL。

不幸的是，事情并非如此。预编译只是存储编译结果的一种方式，但执行类布局和支持反射仍然需要元数据。此外，生成的本机代码仅对特定环境有效，如果配置设置（如计算机安全策略）发生更改，运行时将切换回正常的 JIT。

尽管预编译确实消除了 JIT 过程的开销，但它生成的代码运行速度会稍慢，因为它需要一定程度的间接寻址，而正常的 JIT 则不需要。

因此，预编译的真正好处是减少客户端应用程序的 JIT 开销（从而缩短启动时间），在其他地方并没有太大用处。

¹ 搜索地外文明。更多信息请参见 `http://www.teamseti.org`。

² 在 C# 中，`switch` 语句不允许贯穿，并且不可能意外地写出 `"if (x = 3)"` 而不是 `"if (x == 3)"`。

³ 或者，至少是足够理解的东西。

## 第 3 章

![image](img/frontdot.jpg)

## 类入门

类是面向对象语言中任何应用程序的核心。本章分为几个部分。第一部分描述了 C# 中经常使用的部分，后面的部分则根据所编写的代码类型，描述了不常使用的部分。

### 一个简单的类

一个 C# 类可以非常简单：

```csharp
class VerySimple
{
    int m_simpleValue = 0;
}
class Test
{
    public static void Main()
    {
       VerySimple vs = new VerySimple();
    }
}
```

这个类是一个包含单个整数的容器。由于该整数在声明时没有指定其可访问性，因此它对 `VerySimple` 类是私有的，不能在类外部引用。可以指定 `private` 修饰符来明确说明这一点。

整数 `m_simpleValue` 是类的一个成员；成员可以有很多不同的类型，类中的简单变量被称为*字段*。

在 `Main()` 函数中，系统创建了该类的一个实例，并返回对该实例的引用。引用只是一种引用实例的方式。¹

无需指定何时不再需要某个实例。在前面的示例中，一旦 `Main()` 函数完成，对该实例的引用将不再存在。如果该引用没有存储在其他地方，则该实例将可供垃圾回收器回收。垃圾回收器将在必要时回收已分配的内存。²

### C# 字段命名约定

C# 类中字段的命名有几种常见的选择：

*   裸名称：`"salary"`

*   以下划线开头的名称：`"_salary"`

*   以 `"m_"` 开头的名称：`"m_salary"`

*   以 `"m_"` 开头的大写名称：`"m_Salary"`

在 .NET 和 C# 的早期，人们有意识地决定远离 C/C++ 代码中常见的匈牙利命名法，即那种给我们带来诸如 `lpszName` 之类名称的约定。我早期编写的大部分代码³都使用了裸名称语法，但自那以后，我所在的团队也使用了其他语法，并且我在这三种语法中都编写了相当多的代码。

虽然现代 IDE 确实使得理解变量类型变得非常容易，但我仍然觉得知道哪些变量是实例变量、哪些是局部变量或参数非常有用。我也不喜欢在构造函数中使用 `"this."` 来消除歧义。

我曾一度更喜欢第二种语法，但后来转而使用第三种语法，巧合的是（或者考虑到我在 VC++ 团队工作的时间，也许并非巧合），这与 Microsoft 基础类库使用的语法相同。

这都很好，但这个类并没有什么实际用处，因为整数是不可访问的。下面是一个更有用的例子：⁴

# C# 类与成员函数

在这个例子中，有一个名为 `Point` 的类，其中包含两个整数，分别名为 `m_x` 和 `m_y`。这些成员是公有的，这意味着任何使用该类的代码都可以访问它们的值。

除了数据成员之外，该类还有一个构造函数，这是一个特殊的函数，用于帮助创建类的实例。该构造函数接受两个整数参数。它在 `Main()` 方法中被调用。

```csharp
using System;
class Point
{
     // constructor
    public Point(int x, int y)
    {
       m_x = x;
       m_y = y;
    }
     // member fields
    public int m_x;
    public int m_y;
}
class Test
{
    public static void Main()
    {
       Point myPoint = new Point(10, 15);
       Console.WriteLine("myPoint.x {0}", myPoint.m_x);
       Console.WriteLine("myPoint.y {0}", myPoint.m_y);
    }
}
```

除了 `Point` 类之外，还有一个 `Test` 类，其中包含一个用于启动程序的 `Main` 函数。`Main` 函数创建了一个 `Point` 类的实例，这将为对象分配内存，然后调用该类的构造函数。构造函数将设置 `m_x` 和 `m_y` 的值。`Main()` 的其余行将打印出 `m_x` 和 `m_y` 的值。

在这个例子中，数据字段是直接访问的。这通常不是一个好主意，因为它意味着类的使用者依赖于字段的名称，这会限制后续可能进行的修改。

在 C# 中，与其编写一个成员函数来访问私有值，不如使用属性，它既能提供成员函数的好处，又能保留字段的用户模型。第 16 章 将更详细地讨论属性。

## 成员函数

上一个例子中的构造函数是成员函数的一个例子；它是一段在对象实例上调用的代码。构造函数只能在通过 `new` 创建对象实例时自动调用。

其他成员函数可以按如下方式声明：

```csharp
using System;
class Point
{
    public Point(int x, int y)
    {
       m_x = x;
       m_y = y;
    }
     // accessor functions
    public int GetX() {return m_x;}
    public int GetY() {return m_y;}

// variables now private
    int m_x;
    int m_y;
}
class Test
{
    public static void Main()
    {
       Point myPoint = new Point(10, 15);
       Console.WriteLine("myPoint.X {0}", myPoint.GetX());
       Console.WriteLine("myPoint.Y {0}", myPoint.GetY());
    }
}
```

## ref 和 out 参数

调用两个成员函数来获取值可能并不总是很方便，因此能够通过一次函数调用获取两个值会更好。然而，只有一个返回值。

一种解决方案是使用引用（或 `ref`）参数，这样传递给成员函数的参数值就可以被修改：

```csharp
using System;
class Point
{
    public Point(int x, int y)
    {
       m_x = x;
       m_y = y;
    }
     // get both values in one function call
    public void GetPoint(ref int x, ref int y)
    {
       x = m_x;
       y = m_y;
    }
    int m_x;
    int m_y;
}
class Test
{
    public static void Main()
    {
       Point myPoint = new Point(10, 15);
       int x;
       int y;

// illegal
       myPoint.GetPoint(ref x, ref y);
       Console.WriteLine("myPoint({0}, {1})", x, y);
    }
}
```

在这段代码中，参数和函数调用都使用了 `ref` 关键字进行声明。

这段代码看起来是正确的，但在编译时，会生成一条错误消息，指出 `ref` 参数 `x` 和 `y` 使用了未初始化的值。这意味着变量在设置其值之前就被传递给了函数，而编译器不允许暴露未初始化变量的值。

有两种方法可以解决这个问题。第一种是在声明变量时对其进行初始化：

```csharp
using System;
class Point
{
    public Point(int x, int y)
    {
       m_x = x;
       m_y = y;
    }
    public void GetPoint(ref int x, ref int y)
    {
       x = m_x;
       y = m_y;
    }
    int m_x;
    int m_y;
}
class Test
{
    public static void Main()
    {
       Point myPoint = new Point(10, 15);
       int x = 0;
       int y = 0;

myPoint.GetPoint(ref x, ref y);
       Console.WriteLine("myPoint({0}, {1})", x, y);
    }
}
```

现在代码可以编译了，但变量被初始化为零，只是为了在调用 `GetPoint()` 时被覆盖。对于 C#，另一种选择是修改函数 `GetPoint()` 的定义，使用 `out` 参数而不是 `ref` 参数：

```csharp
using System;
class Point
{
    public Point(int x, int y)
    {
       m_x = x;
       m_y = y;
    }
    public void GetPoint(out int x, out int y)
    {
       x = m_x;
       y = m_y;
    }
    int m_x;
    int m_y;
}
class Test
{
    public static void Main()
    {
       Point myPoint = new Point(10, 15);
       int x;
       int y;

myPoint.GetPoint(out x, out y);
       Console.WriteLine("myPoint({0}, {1})", x, y);
    }
}
```

`out` 参数与 `ref` 参数非常相似，不同之处在于可以向它们传递未初始化的变量，并且调用时使用 `out` 而不是 `ref`。

![image](img/sq.jpg) **注意** 在 C# 中使用 `ref` 或 `out` 参数并不常见。如果你发现自己想要使用它们，我建议你退一步，看看是否有更好的解决方案。

## 重载

有时，拥有两个功能相同但参数不同的函数可能会很有用。这在构造函数中尤其常见，因为可能有多种方法来创建新实例。

```csharp
class Point
{
     // create a new point from x and y values
    public Point(int x, int y)
    {
       m_x = x;
       m_y = y;
    }
     // create a point from an existing point
    public Point(Point p)
    {
       m_x = p.m_x;
       m_y = p.m_y;
    }
    int m_x;
    int m_y;
}
class Test
{
    public static void Main()
    {
       Point myPoint = new Point(10, 15);
       Point mySecondPoint = new Point(myPoint);
    }
}
```

# 第4章

## 基类与继承

类继承是面向对象语言中常用的构造¹，C# 提供了完整的实现。

### 工程师类

以下类实现了一个 `Engineer` 类以及处理该 `Engineer` 计费的方法。

```csharp
using System;
class Engineer
{
       // 构造函数
    public Engineer(string name, float billingRate)
    {
       m_name = name;
       m_billingRate = billingRate;
    }
       // 根据工程师费率计算费用
    public float CalculateCharge(float hours)
{
       return(hours * m_billingRate);
    }
       // 返回此类型的名称
    public string TypeName()
    {
       return("Engineer");
    }
    private string m_name;
    private float m_billingRate;
}
class Test
{
    public static void Main()
    {
       Engineer engineer = new Engineer("Hank", 21.20F);
       Console.WriteLine("Name is: {0}", engineer.TypeName());
    }
}
```

`Engineer` 将作为此场景的基类。它包含用于存储工程师姓名和工程师计费费率的私有字段，以及一个可用于根据工作小时数计算费用的成员函数。

### 简单继承

`CivilEngineer` 是一种工程师类型，因此可以从 `Engineer` 类派生：

```csharp
using System;
class Engineer
{
    public Engineer(string name, float billingRate)
    {
       m_name = name;
       m_billingRate = billingRate;
    }
    public float CalculateCharge(float hours)
    {
       return(hours * m_billingRate);
    }
    public string TypeName()
    {
       return("Engineer");
    }
    private string m_name;
    protected float m_billingRate;
}
class CivilEngineer: Engineer
{
    public CivilEngineer(string name, float billingRate) :
       base(name, billingRate)
    {
    }
       // 新函数，因为与基版本不同
    public new float CalculateCharge(float hours)
    {
       if (hours < 1.0F)
       {
            hours = 1.0F;       // 最低收费。
       }
       return(hours * m_billingRate);
    }
       // 新函数，因为与基版本不同
    public new string TypeName()
    {
       return("Civil Engineer");
    }
}
class Test
{
    public static void Main()
    {
       Engineer e = new Engineer("George", 15.50F);
       CivilEngineer c = new CivilEngineer("Sir John", 40F);
       Console.WriteLine("{0} charge = {1}",
                   e.TypeName(),
                   e.CalculateCharge(2F));
       Console.WriteLine("{0} charge = {1}",
                   c.TypeName(),
                   c.CalculateCharge(0.75F));
    }
}
```

由于 `CivilEngineer` 类派生自 `Engineer`，它继承了该类的所有数据成员，并且还继承了 `CalculateCharge()` 成员函数。

构造函数不能被继承，因此为 `CivilEngineer` 编写了一个单独的构造函数。该构造函数没有特殊操作，因此它使用 `base` 语法调用 `Engineer` 的构造函数。如果省略了对基类构造函数的调用，编译器将调用无参数的基类构造函数。

`CivilEngineer` 有不同的计费方式；最低收费为一小时，因此有了 `CalculateCharge()` 的新版本。这暴露了一个问题；这个新方法需要访问在 `Engineer` 类中定义的计费费率，但该计费费率被定义为 `private`，因此无法访问。为了解决这个问题，计费费率现在被声明为 `protected`。此更改允许所有派生类访问计费费率。

该示例运行时，会产生以下输出：

```
Engineer Charge = 31
Civil Engineer Charge = 40
```

![image](img/sq.jpg) **注意** 在此类讨论中，术语 `继承` 和 `派生` 在很大程度上可以互换使用。我倾向于说类 `CivilEngineer` 派生自类 `Engineer`，因此，它继承了某些东西。

### 工程师数组

上述代码在公司早期员工较少时运行良好。随着公司发展，处理工程师数组会更方便。

由于 `CivilEngineer` 派生自 `Engineer`，因此 `Engineer` 类型的数组可以容纳这两种类型。以下示例有一个不同的 `Main()` 函数，将工程师放入数组中：

# C# 多态问题与解决方案

此版本产生以下输出：

```
Engineer Charge = 31
Engineer Charge = 30
```

这不对。

因为 `CivilEngineer` 派生自 `Engineer`，所以任何需要 `Engineer` 实例的地方都可以使用 `CivilEngineer` 的实例。

当工程师被放入数组时，第二个工程师实际上是 `CivilEngineer` 而非 `Engineer` 这一事实丢失了。由于数组是 `Engineer` 数组，当调用 `CalculateCharge()` 时，会调用 `Engineer` 中的版本。

我们需要一种方法来正确识别工程师的类型。这可以通过在 `Engineer` 类中添加一个表示其类型的字段来实现。在以下（人为设计的）示例中，类被重写，添加了一个 `enum` 字段来表示工程师的类型：

```csharp
using System;
enum EngineerTypeEnum
{
    Engineer,
    CivilEngineer
}
class Engineer
{
    public Engineer(string name, float billingRate)
    {
       m_name = name;
       m_billingRate = billingRate;
       m_type = EngineerTypeEnum.Engineer;
    }
    public float CalculateCharge(float hours)
    {
       if (m_type == EngineerTypeEnum.CivilEngineer)
       {
            CivilEngineer c = (CivilEngineer) this;
            return(c.CalculateCharge(hours));
       }
       else if (m_type == EngineerTypeEnum.Engineer)
       {
            return(hours * m_billingRate);
       }
       return(0F);
    }
    public string TypeName()
    {
       if (m_type == EngineerTypeEnum.CivilEngineer)
       {
            CivilEngineer c = (CivilEngineer) this;
            return(c.TypeName());
       }
       else if (m_type == EngineerTypeEnum.Engineer)
       {
            return("Engineer");
       }
       return("No Type Matched");
    }
    private string m_name;
    protected float m_billingRate;
    protected EngineerTypeEnum m_type;
}
class CivilEngineer: Engineer
{
    public CivilEngineer(string name, float billingRate) :
       base(name, billingRate)
    {
       m_type = EngineerTypeEnum.CivilEngineer;
    }
    public new float CalculateCharge(float hours)
    {
       if (hours < 1.0F)
       {
            hours = 1.0F;       // 最低收费。
       }
       return(hours * m_billingRate);
    }
    public new string TypeName()
    {
       return("Civil Engineer");
    }
}
class Test
{
    public static void Main()
    {
       Engineer[] engineers = new Engineer[2];
       engineers[0] = new Engineer("George", 15.50F);
       engineers[1] = new CivilEngineer("Sir John", 40F);

       Console.WriteLine("{0} charge = {1}",
                   engineers[0].TypeName(),
                   engineers[0].CalculateCharge(2F));
       Console.WriteLine("{0} charge = {1}",
                   engineers[1].TypeName(),
                   engineers[1].CalculateCharge(0.75F));
    }
}
```

通过查看 `m_type` 字段，`Engineer` 中的函数可以确定对象的真实类型，并调用相应的函数。

代码的输出符合预期：

```
Engineer Charge = 31
Civil Engineer Charge = 40
```

不幸的是，基类现在变得复杂得多；对于每个关心类类型的函数，都需要编写代码来检查所有可能的类型并调用正确的函数。这增加了大量额外代码，如果有 50 种工程师，这种做法将无法维持。

更糟糕的是，基类需要知道所有派生类的名称才能正常工作。如果代码的拥有者需要添加对新工程师的支持，就必须修改基类。如果某个无权访问基类的用户需要添加一种新的工程师类型，则根本无法实现。

## 虚函数

为了干净地解决这个问题，面向对象语言允许将函数指定为虚函数。`虚函数`意味着当调用成员函数时，编译器应查看对象的真实类型（而不仅仅是引用的类型），并根据该类型调用相应的函数。

基于此，可以对示例进行如下修改：

```csharp
using System;
class Engineer
{
    public Engineer(string name, float billingRate)
    {
       m_name = name;
       m_billingRate = billingRate;
    }
       // 函数现在为虚函数
    virtual public float CalculateCharge(float hours)
    {
       return(hours * m_billingRate);
    }
       // 函数现在为虚函数
    virtual public string TypeName()
    {
       return("Engineer");
    }
    private string m_name;
    protected float m_billingRate;
}
class CivilEngineer: Engineer
{
    public CivilEngineer(string name, float billingRate) :
       base(name, billingRate)
    {
    }
       // 覆盖 Engineer 中的函数
    override public float CalculateCharge(float hours)
    {
       if (hours < 1.0F)
       {
            hours = 1.0F;       // 最低收费。
       }
       return(hours * m_billingRate);
    }
       // 覆盖 Engineer 中的函数
    override public string TypeName()
    {
       return("Civil Engineer");
    }
}
class Test
{
    public static void Main()
    {
       Engineer[] engineers = new Engineer[2];
       engineers[0] = new Engineer("George", 15.50F);
       engineers[1] = new CivilEngineer("Sir John", 40F);

Console.WriteLine("{0} charge = {1}",
                   engineers[0].TypeName(),
                   engineers[0].CalculateCharge(2F));
       Console.WriteLine("{0} charge = {1}",
                   engineers[1].TypeName(),
                   engineers[1].CalculateCharge(0.75F));
    }
}
```

`CalculateCharge()` 和 `TypeName()` 函数现在在基类中使用 `virtual` 关键字声明，这就是基类需要了解的全部内容。它无需了解派生类型，只需知道每个派生类可以根据需要覆盖 `CalculateCharge()` 和 `TypeName()` 即可。在派生类中，函数使用 `override` 关键字声明，这意味着它们与基类中声明的函数是同一个函数。如果缺少 `override` 关键字，编译器将假定该函数与基类的函数无关，并且虚分派将无法正常工作。²

运行此示例将得到预期的输出：

```
Engineer Charge = 31
Civil Engineer Charge = 40
```

当编译器遇到对 `TypeName()` 或 `CalculateCharge()` 的调用时，它会查看函数的定义并注意到它是一个虚函数。编译器不会生成直接调用该函数的代码，而是编写一小段分派代码，该代码在运行时将查看对象的真实类型，并调用与该真实类型关联的函数，而不仅仅是引用类型。这使得即使在调用者编译时该类尚未实现，也能调用正确的函数。

例如，如果存在一个存储 `Engineer` 数组的工资处理代码，则可以将从 `Engineer` 派生的新类添加到系统中，而无需修改或重新编译工资处理代码。

## 默认是否为虚函数？

在某些语言中，需要使用 `virtual` 关键字才能使方法成为虚方法，而在其他语言中，所有方法默认都是虚方法。VB、C++ 和 C# 属于“需要”阵营，而 Java、Python 和 Ruby 属于“默认”阵营。

哪种行为更可取引发了大量冗长的讨论。“默认”阵营认为：“我们不知道用户会如何使用我们的类，如果我们限制他们，只会毫无理由地让事情变得更困难。”“需要”阵营则认为：“如果我们不知道用户会如何使用我们的类，我们如何让它们变得可预测？如果所有方法都是虚方法，我们又该如何引导用户覆盖我们希望他们使用的虚方法？”

我的观点倾向于那些强制要求这样做的人，原因很简单：如果代码可以通过多种方式扩展，用户就会以多种方式扩展它，而我不喜欢由此产生的混乱和困惑。然而，如果你在编写单元测试，仅仅为了编写测试而不得不为现有类编写包装类会非常不便，³ 所以我不像过去那样坚定地站在强制派一边了。

## 抽象类

目前采用的方法存在一个小问题。新类不必实现 `TypeName()` 函数，因为它可以从 `Engineer` 继承该实现。这使得新工程师类很容易关联错误的名称。

例如，如果添加了 `ChemicalEngineer` 类：

```csharp
using System;
class Engineer
{
    public Engineer(string name, float billingRate)
    {
       m_name = name;
       m_billingRate = billingRate;
    }
    virtual public float CalculateCharge(float hours)
    {
       return(hours * m_billingRate);
    }
    virtual public string TypeName()
    {
       return("Engineer");
    }
    private string m_name;
    protected float m_billingRate;
}
class ChemicalEngineer: Engineer
{
    public ChemicalEngineer(string name, float billingRate) :
       base(name, billingRate)
    {
    }

// 重写被错误地省略了
}
class Test
{
    public static void Main()
    {
       Engineer[] engineers = new Engineer[2];
       engineers[0] = new Engineer("George", 15.50F);
       engineers[1] = new ChemicalEngineer("Dr. Curie", 45.50F);

Console.WriteLine("{0} charge = {1}",
                   engineers[0].TypeName(),
                   engineers[0].CalculateCharge(2F));
       Console.WriteLine("{0} charge = {1}",
                   engineers[1].TypeName(),
                   engineers[1].CalculateCharge(0.75F));
    }
}
```

`ChemicalEngineer` 类将从 `Engineer` 继承 `CalculateCharge()` 函数，这可能是正确的，但它也会继承 `TypeName()`，这绝对是错误的。我们需要一种方法来强制 `ChemicalEngineer` 实现 `TypeName()`。

这可以通过将 `Engineer` 从普通类改为抽象类来实现。在这个抽象类中，`TypeName()` 成员函数被标记为抽象函数，这意味着所有从 `Engineer` 派生的类都必须实现 `TypeName()` 函数。

抽象类定义了一个派生类应遵循的契约。⁴ 由于抽象类缺少“必需”的功能，因此无法实例化，这意味着在示例中无法创建 `Engineer` 类的实例。为了仍然有两种不同的工程师类型，添加了 `ChemicalEngineer` 类。

抽象类的行为与普通类类似，只是有一个或多个成员函数被标记为抽象：

```
using System;
abstract class Engineer
{
    public Engineer(string name, float billingRate)
    {
       m_name = name;
       m_billingRate = billingRate;
    }
    virtual public float CalculateCharge(float hours)
    {
       return(hours * m_billingRate);
    }
    abstract public string TypeName();

private string m_name;
    protected float m_billingRate;
}
class CivilEngineer: Engineer
{
    public CivilEngineer(string name, float billingRate) :
       base(name, billingRate)
    {
    }
    override public float CalculateCharge(float hours)
    {
       if (hours < 1.0F)
       {
            hours = 1.0F;       // 最低收费。
       }
       return(hours * m_billingRate);
    }
       // 此重写是必需的，否则会生成错误。
    override public string TypeName()
    {
       return("Civil Engineer");
    }
}
class ChemicalEngineer: Engineer
{
    public ChemicalEngineer(string name, float billingRate) :
       base(name, billingRate)
    {
    }
    override public string TypeName()
    {
       return("Chemical Engineer");
    }
}
class Test
{
    public static void Main()
    {
       Engineer[] engineers = new Engineer[2];
       engineers[0] = new CivilEngineer("Sir John", 40.0F);
       engineers[1] = new ChemicalEngineer("Dr. Curie", 45.0F);

Console.WriteLine("{0} charge = {1}",
                   engineers[0].TypeName(),
                   engineers[0].CalculateCharge(2F));
       Console.WriteLine("{0} charge = {1}",
                   engineers[1].TypeName(),
                   engineers[1].CalculateCharge(0.75F));
    }
}
```

`Engineer` 类发生了变化：在类前添加了 `abstract`，表明该类是抽象的（即有一个或多个抽象函数），并且在 `TypeName()` 虚函数前添加了 `abstract`。在虚函数上使用 `abstract` 是关键；类名前的 `abstract` 只是明确表明该类是抽象的，因为抽象函数可能很容易被其他函数淹没。

`CivilEngineer` 的实现是相同的，只是现在编译器会检查 `CivilEngineer` 和 `ChemicalEngineer` 是否都实现了 `TypeName()`。

通过将类设为抽象，我们还确保了无法创建 `Engineer` 类的实例。

## 密封类和方法

密封类用于防止一个类被用作基类。它主要用于防止意外的派生：

```
// 错误
sealed class MyClass
{
    MyClass() {}
}
class MyNewClass : MyClass
{
}
```

这会失败，因为 `MyNewClass` 不能将 `MyClass` 用作基类，因为 `MyClass` 是密封的。

密封类在以下情况下很有用：类在设计时未考虑派生，或者派生可能导致类损坏。`System.String` 类是密封的，因为对其内部结构的操作有严格的要求，派生类很容易破坏这些规则。

密封方法允许一个类重写虚函数，并防止派生类重写同一个函数。换句话说，在虚方法上放置 `sealed` 会停止虚分发。这很少有用，因此密封方法很少见。

¹ 在我看来，这太常用了，但讨论这个问题需要另一本书的篇幅。

² 关于为何如此工作的讨论，请参见第 10 章。

³ 是的，我知道有一些模拟技术可以绕过这个限制。但我不确定你是否应该这样做；很多时候编写包装类会提供一些有用的封装。

⁴ 使用接口可以实现类似的效果。两种技术的比较请参见第 9 章。

# 第5章 异常处理

![image](img/frontdot.jpg)

在许多编程书籍中，异常处理通常被放在较晚的章节。然而，在这本书中，它被放在了靠前的位置，原因有几个。

第一个原因是，异常处理深深植根于 .NET 运行时，因此在 C# 代码中非常常见。C++ 代码可以不使用异常处理来编写，但在 C# 中这并非可选。

第二个原因是，它能让代码示例变得更好。如果异常处理在书中较晚才介绍，那么早期的代码示例就无法使用它，这意味着这些示例无法采用良好的编程实践来编写。

## 返回码有什么问题？

大多数程序员可能都写过类似这样的代码：

```
bool success = CallFunction();
if (!success)
{
    // 处理错误
}
```

这样写没问题，但每个返回值都必须检查是否有错误。如果上述代码写成：

```
CallFunction();
```

那么任何错误返回值都会被忽略。这就是 bug 的来源。

有多种不同的模型用于传递状态；有些函数可能返回 `HRESULT`，有些可能返回布尔值，而另一些则可能使用其他机制。

在 .NET 运行时世界中，异常是处理错误情况的基本方法。异常比返回码更好，因为它们不能被静默忽略。或者换句话说，.NET 世界中的错误处理默认是正确的；所有异常都是可见的。

![image](img/sq.jpg) **注意** 实际上，这意味着你编写的任何异常代码都只是给了你一个机会去破坏这种“默认正确”的行为。因此，在编写异常处理代码时应格外小心，更重要的是，要尽量少写这类代码。

## 尝试与捕获

为了处理异常，代码需要以稍微不同的方式组织。可能抛出异常的代码段放在 `try` 块中，而处理 `try` 块中异常的代码则放在 `catch` 块中。示例如下：

```
using System;
class Test
{
    static int Zero = 0;
    public static void Main()
    {
            // 在此处监视异常
       try
       {
            int j = 22 / Zero;
       }
            // try 中发生的异常被转移到这里
       catch (Exception e)
       {
            Console.WriteLine("Exception " + e.Message);
       }
       Console.WriteLine("After catch");
    }
}
```

`try` 块包含一个会生成异常的表达式。在本例中，它将生成一个名为 `DivideByZeroException` 的异常。当除法运算发生时，.NET 运行时停止执行代码，并搜索包围异常发生代码的 `try` 块。然后它会查找 `catch` 块并输出异常消息。

# C# 异常处理

所有 C# 异常都继承自一个名为 `Exception` 的类。例如，`ArgumentException` 类继承自 `SystemException` 类，而 `SystemException` 类又继承自 `Exception`。

## 选择 Catch 块

当异常发生时，使用以下方法确定匹配的 `catch` 块：

1.  运行时搜索包含导致异常代码的 `try` 块。如果在当前方法中未找到 `try` 块，则搜索该方法的调用者。
2.  找到 `try` 块后，它会按顺序检查 `catch` 块，看所抛出异常的类型是否可以转换为 `catch` 语句中列出的异常类型。如果可以转换，则该 `catch` 块即为匹配项。
3.  如果找到匹配的 `catch` 块，则执行该块中的代码。
4.  如果没有 `catch` 块匹配，则从步骤 1 继续搜索。

### 回到示例

```csharp
using System;
class Test
{
    static int Zero = 0;
    public static void Main()
    {
        try
        {
            int j = 22 / Zero;
        }
        // 捕获特定异常
        catch (DivideByZeroException e)
        {
            Console.WriteLine("DivideByZero {0}", e);
        }
        // 捕获其余所有异常
        catch (Exception e)
        {
            Console.WriteLine("Exception {0}", e);
        }
    }
}
```

捕获 `DivideByZeroException` 的 `catch` 块是第一个匹配项，因此它会被执行。`Catch` 块必须始终按从最具体到最不具体的顺序列出，因此在本例中，这两个块的顺序不能颠倒。¹

### 另一个例子

```csharp
using System;
class Test
{
    static int Zero = 0;
    static void AFunction()
    {
        int j = 22 / Zero;
        // 以下这行代码永远不会执行。
        Console.WriteLine("In AFunction()");
    }
    public static void Main()
    {
        try
        {
            AFunction();
        }
        catch (DivideByZeroException e)
        {
            Console.WriteLine("DivideByZero {0}", e);
        }
    }
}
```

当除法运算执行时，会生成一个异常。运行时开始在 `AFunction()` 中搜索 `try` 块，但没有找到，因此它跳出 `AFunction()` 并在 `Main()` 中检查 `try` 块。它找到了一个，然后查找匹配的 `catch` 块。接着 `catch` 块执行。

### 没有匹配的 `catch` 子句

有时，可能没有任何匹配的 `catch` 子句。

```csharp
using System;
class Test
{
    static int Zero = 0;
    static void AFunction()
    {
        try
        {
            int j = 22 / Zero;
        }
        // 此异常不匹配
        catch (ArgumentOutOfRangeException e)
        {
            Console.WriteLine("OutOfRangeException: {0}", e);
        }
        Console.WriteLine("In AFunction()");
    }
    public static void Main()
    {
        try
        {
            AFunction();
        }
        // 此异常不匹配
        catch (ArgumentException e)
        {
            Console.WriteLine("ArgumentException {0}", e);
        }
    }
}
```

`AFunction()` 中的 `catch` 块和 `Main()` 中的 `catch` 块都不匹配所抛出的异常。发生这种情况时，异常会被“最后机会”异常处理程序捕获。该处理程序采取的操作取决于运行时的配置，但它可能会在程序退出前输出异常信息。²

## 将异常传递给调用者

有时，当方法中发生异常时，能做的事情并不多；它实际上必须由调用函数来处理。处理这种情况有三种基本方法，根据它们在调用者中产生的结果来命名：调用者当心、调用者困惑和调用者知情。

### 调用者当心

第一种方法是仅仅不捕获异常。这通常是正确的设计决策，但它可能会使对象处于不正确的状态，如果调用者稍后尝试使用它，就会导致问题。它也可能无法向调用者提供足够的信息来准确了解发生了什么。

### 调用者困惑

第二种方法是捕获异常，进行一些清理，然后重新抛出异常：

```csharp
using System;
public class Summer
{
    int m_sum = 0;
    int m_count = 0;
    float m_average;
    public void DoAverage()
    {
        try
        {
            m_average = m_sum / m_count;
        }
        catch (DivideByZeroException e)
        {
            // 在此处进行一些清理
            throw; //重新抛出异常
        }
    }
}
class Test
{
    public static void Main()
    {
        Summer summer = new Summer();
        try
        {
            summer.DoAverage();
        }
        catch (Exception e)
        {
            Console.WriteLine("Exception {0}", e);
        }
    }
}
```

这通常是处理异常的最低标准；对象在发生异常后应始终保持有效状态。这被称为“调用者困惑”，因为虽然异常发生后对象处于有效状态，但调用者往往缺乏足够的信息来继续处理。在这种情况下，异常信息仅说明被调用函数中某处发生了 `DivideByZeroException`，却没有提供任何关于异常细节或如何修复的线索。

如果异常中包含的信息足以让调用者理解发生了什么，那么这就是首选行为。

### 调用者知情

在“调用者知情”模式中，会向用户返回额外的信息。捕获到的异常会被包装在一个包含附加信息的异常中。

## 异常处理

```csharp
using System;
public class Summer
{
    int m_sum = 0;
    int m_count = 0;
    float m_average;
    public void DoAverage()
    {
       try
       {
            m_average = m_sum / m_count;
       }
       catch (DivideByZeroException e)
       {
                // 将异常包装到另一个异常中，
                // 并添加额外的上下文信息。
                throw (new DivideByZeroException(
                   "Count is zero in DoAverage()", e));
       }
    }
}
public class Test
{
    public static void Main()
    {
       Summer summer = new Summer();
       try
       {
            summer.DoAverage();
       }
       catch (Exception e)
       {
            Console.WriteLine("Exception: {0}", e);
       }
    }
}
```

当 `DivideByZeroException` 在 `DoAverage()` 函数中被捕获时，它会被包装到一个新的异常中，该异常向用户提供关于异常原因的额外信息。通常，包装异常的类型与被捕获的异常类型相同，但这可能会根据呈现给调用者的模型而改变。

该程序生成以下输出：

```
Exception: System.DivideByZeroException: Count is zero in DoAverage()
  ---> System.DivideByZeroException
   at Summer.DoAverage()
   at Test.Main()
```

如果包装异常能够向用户提供有用的信息，那么这通常是一个好主意。然而，包装是一把双刃剑；如果使用不当，可能会使情况变得更糟。有关如何有效进行包装的更多信息，请参阅本章后面的“设计指南”部分。

## 用户定义的异常类

上一个示例的一个缺点是，调用者无法通过查看异常的类型来判断调用 `DoAverage()` 时发生了什么异常。要知道异常是由于计数为零引起的，就必须使用字符串 `Count is zero` 来搜索表达式消息。

这将会非常糟糕，因为用户无法相信该文本在类的后续版本中保持不变，而类的编写者也无法更改该文本。在这种情况下，可以创建一个新的异常类：

```csharp
using System;
public class CountIsZeroException: Exception
{
    public CountIsZeroException()
    {
    }
    public CountIsZeroException(string message)
    : base(message)
    {
    }
    public CountIsZeroException(string message, Exception inner)
    : base(message, inner)
    {
    }
}
public class Summer
{
    int m_sum = 0;
    int m_count = 0;
    float m_average;
    public void DoAverage()
    {
       if (m_count == 0)
       {
            throw(new CountIsZeroException("Zero count in DoAverage()"));
       }
       else
       {
            m_average = m_sum / m_count;
       }
    }
}
class Test
{
    public static void Main()
    {
       Summer summer = new Summer();
       try
       {
            summer.DoAverage();
       }
       catch (CountIsZeroException e)
       {
            Console.WriteLine("CountIsZeroException: {0}", e);
       }
    }
}
```

现在，`DoAverage()` 会先判断是否会发生异常（即 `count` 是否为零），如果是，则创建一个 `CountIsZeroException` 并抛出它。

在这个示例中，`CountIsZeroException` 类有三个构造函数，这是推荐的设计模式。遵循此设计模式非常重要，因为如果缺少接受内部异常的构造函数，就无法用相同的异常类型来包装该异常；它只能被包装在更通用的类型中。在上面的例子中，如果我们的调用者没有那个构造函数，那么捕获到的 `CountIsZeroException` 就无法被包装成相同类型的异常，调用者将不得不在不捕获异常和将其包装在不太具体的类型之间做出选择。

在 .NET 的早期版本中，建议所有用户定义的异常都派生自 `ApplicationException` 类，但现在建议直接使用 `Exception` 作为基类。³

## Finally

有时，在编写函数时，需要在函数完成之前进行一些清理工作，例如关闭文件。如果发生异常，清理工作可能会被跳过。以下代码处理一个文件：

```csharp
using System;
using System.IO;
class Processor
{
    int m_count;
    int m_sum;
    public int m_average;
    void CalculateAverage(int countAdd, int sumAdd)
    {
       m_count += countAdd;
       m_sum += sumAdd;
       m_average = m_sum / m_count;
    }
    public void ProcessFile()
    {
       FileStream f = new FileStream("data.txt", FileMode.Open);
       try
       {
            StreamReader t = new StreamReader(f);
            string line;
            while ((line = t.ReadLine()) ! = null)
            {
                int count;
                int sum;
                count = Convert.ToInt32(line);
                line = t.ReadLine();
                sum = Convert.ToInt32(line);
                CalculateAverage(count, sum);
            }
       }
            // 在函数退出前始终执行，即使 try 块中抛出了异常。
       finally
       {
            f.Close();
       }
    }
}
class Test
{
    public static void Main()
    {
       Processor processor = new Processor();
       try
       {
            processor.ProcessFile();
       }
       catch (Exception e)
       {
            Console.WriteLine("Exception: {0}", e);
       }
    }
}
```

这个示例遍历一个文件，从文件中读取 `count` 和 `sum`，并累加计算平均值。然而，如果从文件中读取的第一个 `count` 是零，会发生什么？

如果发生这种情况，`CalculateAverage()` 中的除法将抛出一个 `DivideByZeroException`，从而中断文件读取循环。如果程序员在编写函数时没有考虑异常，那么对 `f.Close()` 的调用将被跳过，文件将保持打开状态。

无论是否存在异常，`finally` 块中的代码都保证在函数退出之前执行。通过将 `file.Close()` 调用放在 `finally` 块中，文件将始终被关闭。

上一个示例中的代码有点笨拙。第 7 章 介绍了 `using` 语句，它通常用于简化资源清理的处理。

## 顶级异常处理程序

如果我们的程序遇到异常，并且没有代码来捕获该异常，那么异常会从我们的代码中传出，我们依赖于代码调用者的行为。对于控制台应用程序，.NET 运行时会将异常的详细信息写入控制台窗口，但对于其他应用程序类型（ASP.NET、WPF 或 Windows Forms），我们的程序将直接停止执行。用户将丢失任何未保存的工作，并且很难追踪异常的原因。

可以添加一个顶级异常处理程序来捕获异常，或许允许用户保存其工作，⁴ 并提供异常详细信息以进行故障排除。

最简单的顶级处理器是应用程序 `Main()` 方法中的 `try`-`catch` 块：

```csharp
static void Main(string[] args)
{
    try
    {
       Run();
    }
    catch (Exception e)
    {
       // 记录异常，向用户显示消息等
    }
}
```

对于单线程程序来说，这没问题，但许多程序执行的操作并不在主线程上发生。可以为每个例程编写异常处理程序，但很容易出错，而且其他线程可能希望将异常传回主程序。

为了简化这一过程，.NET 运行时提供了一个中心位置，当发生未处理的异常时，所有线程都会在此终止。我们可以编写一次顶级异常处理代码，并将其应用于所有地方：

```csharp
static void Main(string[] args)
{
    AppDomain.CurrentDomain.UnhandledException += UnhandledExceptionHandler;
    int i = 1;
    i--;

    int j = 12 / i;
}

static void UnhandledExceptionHandler (object sender, UnhandledExceptionEventArgs e)
{
    Exception exception = (Exception) e.ExceptionObject;

    Console.WriteLine(exception);
    System.Diagnostics.Debugger.Break();
}
```

`Main()` 方法的第一行将事件处理程序 `UnhandledExceptionHandler` 连接到当前应用程序域上的 `UnhandledException` 事件。⁵ 每当出现未捕获的异常时，就会调用该处理程序。

该处理程序将消息输出到控制台窗口（在实际代码中，尤其是没有控制台窗口的代码中，这可能不是最佳做法），然后，如果附加了调试器，则会在调试器中执行断点。

### 效率与开销

在没有垃圾回收的语言中，添加异常处理代价高昂，因为必须跟踪函数内的所有对象，以确保在可能抛出异常的任何时刻都能正确销毁它们。所需的跟踪代码会增加函数的执行时间和代码大小。

然而，在 C# 中，对象由垃圾回收器而非编译器跟踪，因此实现异常处理的成本非常低，并且在未发生异常情况时，对程序的运行时开销很小。但是，当抛出异常时，成本并不低。

### 设计指南

以下是异常使用的设计指南。

#### 异常应表示异常情况

异常应用于传达异常情况。不要用它们来传达预期的事件，例如到达文件末尾。在类的正常操作中，不应抛出任何异常。

![image](img/sq.jpg) **提示**  如果你使用 Visual Studio 编写 C# 代码，调试器异常窗口允许你设置调试器，使其在抛出异常时中断。启用此选项是跟踪程序是否生成任何意外异常的好方法。

相反，不要使用返回值来传达更适合包含在异常中的信息。

#### 为包装选择正确的异常

在包装异常时做出正确的选择非常重要。考虑以下代码：

```csharp
try
{
    libraryDataValue.Process();
}
catch (Exception e)
{
    if (e.InnerException is FileNotFoundException)
    {
       Recover(); // 执行适当的恢复操作
    }
}
```

仔细查看这段代码，看看是否能发现错误。问题不在于已编写的代码，而在于缺失的代码。正确的代码应该如下所示：

```csharp
try
{
    libraryDataValue.Process();
}
catch (Exception e)
{
    if (e.InnerException is FileNotFoundException)
    {
       Recover(); // 执行适当的恢复操作
    }
    else
    {
       throw;
    }
}
```

缺少 `else` 子句意味着任何抛出的、内部异常不是 `FileNotFoundException` 类型的异常都将被吞没，从而使程序处于意外状态。在这种情况下，我们编写了一些代码，却破坏了“默认正确”的行为。

然而，这实际上不是我们的错。错误在于 `Process()` 方法的作者，他将一个非常有用且具体的异常——`FileNotFoundException`——包装在了非常通用的 `Exception` 类型中，迫使我们深入内部代码以找出真正发生了什么。这尤其令人烦恼，因为 `FileNotFoundException` 本身就是一个非常好的异常，不需要包装在另一种类型中。

在考虑包装异常时，请考虑以下指南：

*   *评估附加信息的有用程度*。如果不包装异常，开发人员会获得什么信息？这些信息是否足够？代码将由团队中能访问源代码的其他开发人员使用（因此他们可以直接调试进去），还是由其他人使用的 API，在后一种情况下包装可能更有用？

*   *确定此异常可能在何时抛出*。如果属于“开发人员犯了错误”的类别，包装可能不太有用。如果是运行时错误，则可能更有用。

*   *在抛出异常的相同粒度级别上包装异常*。内部异常中的信息用于帮助调试，任何人都不应该编写依赖于它的代码。

*   *将异常包装在相同类型中，但在消息中包含更多信息通常是一个不错的选择*。

#### 异常应尽可能具体

如果你的代码需要抛出异常，那么抛出的异常类型应尽可能具体。定义一个 `SupportLibraryException` 类并在多个地方使用它非常诱人，但这会使调用者更有可能需要查看该类内部，甚至可能使用异常消息文本的字符串匹配来获得所需的行为。多花点时间，为每个不同的情况提供不同的异常。但是，如果你希望所有特定的异常都派生自 `SupportLibraryException`，那么如果调用者愿意，他们可以轻松地编写通用代码。

#### 重试逻辑

不久前，我遇到一个在底层实现了重试逻辑的系统；如果遇到问题，它会重试十次，每次重试之间等待几秒钟。如果重试逻辑失败，它会放弃并抛出异常。然后，同样实现了重试逻辑的调用者也会遵循相同的方法，调用者的调用者也是如此。

当系统遇到一个缺失的文件时，它会不断尝试，直到大约 15 分钟后才最终向调用者返回一个异常。

重试逻辑有时是必要的恶，但在编写它之前，花点时间思考是否有更好的方式来构建你的程序。如果你确实编写了它，也给自己写个便条，以便将来重新审视代码，确保重试逻辑仍然有用并且按预期运行。

#### 重新抛出

重新抛出已捕获异常的代码通常表明有问题，正如包装异常指南中所述。如果你确实需要重新抛出，请确保这样做：

```csharp
throw;
```

而不是这样：

```csharp
throw e;
```

第二种选择会丢弃最初随异常生成的堆栈跟踪，因此异常看起来像是在重新抛出时产生的。

#### 仅在你有有用的事情要做时才捕获

正如本章开头所述，编写异常处理代码是一个机会，可以将一个运行良好的系统变成一个无法正常工作的系统。我遇到过三种有用的定义⁶：

*   *你正在调用一个方法，该方法有一个众所周知的异常情况，而且最重要的是，你可以采取一些措施来从该情况中恢复*。典型的例子是，你从用户那里获取了一个文件名，但由于某种原因它不合适（不存在、格式错误、无法打开等）。在这种情况下，重试就是要求用户提供另一个文件名。在这里，“一些措施”指的是“不同的措施”。重试几乎从来都不是正确的做法。⁷

*   *如果不捕获异常，程序就会崩溃，而且你之上没有其他人*。此时，你除了将异常信息捕获到文件或事件日志中，或许再告诉用户程序需要退出之外，别无他法，但这些是必须要做的事情。

*   *你正处于捕获并包装异常能为调用者带来真正好处的时刻*。在这种情况下，你将捕获异常，将其包装，然后抛出包装后的异常。

---

¹ 更具体地说，捕获派生异常的子句不能列在捕获基类异常的子句之后。
² 此行为可由应用程序更改。
³ 如果你正在创建一个库，最好定义一个 `UnicornLibraryException` 类，然后从中派生出所有特定的类。
⁴ 保存他们的工作可能会有问题，因为异常可能使他们的工作处于无效状态。如果是这样，保存它可能是一件坏事。如果你决定保存他们的工作，我建议将其保存为副本。

# 第 6 章

![image](img/frontdot.jpg)

## 成员可访问性与重载

设计对象时要做的重要决定之一是如何设置成员的可访问性。在 C# 中，可以通过多种方式控制可访问性。

### 类可访问性

可访问性（也称为可见性）可以在最粗粒度上通过类来控制。在大多数情况下，类上唯一有效的修饰符是 `public`（意味着所有人都能看到该类）和 `internal`。例外情况是将类嵌套在其他类中，这会更复杂一些，将在第 7 章中介绍。

`Internal` 是一种在不向所有人授予访问权限的情况下，向更广泛的类集授予访问权限的方式，最常用于编写应对类的最终用户隐藏的辅助类。在 .NET 运行时世界中，`internal` 等同于允许访问与该类位于同一程序集中的所有类。

![image](img/sq.jpg) **注意** 在 C++ 世界中，这种可访问性通常通过使用友元来实现，它提供对特定类的访问。使用友元在指定谁可以访问类方面提供了更细的粒度，但在实践中，`internal` 提供的访问权限就足够了。通常，所有类都应该是 `internal` 的，除非其他程序集需要能够访问它们。

### 在成员上使用 Internal

`internal` 修饰符也可以用于成员，这样该成员就可以从与其自身位于同一程序集中的类访问，但不能从程序集外部的类访问。

当多个公共类需要协作，但某些共享成员不应暴露给普通公众时，这尤其有用。考虑以下示例：

```
public class DrawingObjectGroup
{
    public DrawingObjectGroup()
    {
       m_objects = new DrawingObject[10];
       m_objectCount = 0;
    }
    public void AddObject(DrawingObject obj)
    {
       if (m_objectCount < 10)
       {
            m_objects[m_objectCount] = obj;
            m_objectCount++;
       }
    }
    public void Render()
    {
       for (int i = 0; i < m_objectCount; i++)
       {
            m_objects[i].Render();
       }
    }
    DrawingObject[] m_objects;
    int m_objectCount;
}
public class DrawingObject
{
    internal void Render() {}
}
class Test
{
    public static void Main()
    {
       DrawingObjectGroup group = new DrawingObjectGroup();
       group.AddObject(new DrawingObject());
    }
}
```

这里，`DrawingObjectGroup` 对象最多容纳十个绘图对象。用户拥有对 `DrawingObject` 的引用是有效的，但用户调用该对象的 `Render()` 方法是无效的，因此通过将 `Render()` 函数设为 `internal` 来防止这种情况。

![image](img/sq.jpg) **提示** 这段代码在实际程序中是没有意义的。.NET 公共语言运行时有许多集合类，可以使这类代码更直接且不易出错。更多信息请参见第 33 章。

### 扩展 Internal 可访问性

在某些场景下，为不在同一程序集中的类提供内部级别的访问权限是很有用的。更多信息请参见第 31 章中的“扩展 Internal 可访问性”部分。

### Protected

正如继承章节中所述，`protected` 表示该成员也可以由从定义该成员的类派生的类访问。

### Internal Protected

为了在定义类时提供一些额外的灵活性，可以使用 `internal protected` 修饰符来指示成员可以通过 `internal` 访问路径访问它的类访问，或者可以通过 `protected` 访问路径访问它的类访问。换句话说，`internal protected` 允许 `internal` 或 `protected` 访问。

请注意，无法指定成员只能由位于同一程序集中的派生类访问（即所谓的 `internal` **且** `protected` 可访问性），尽管一个 `internal` 类包含一个 `protected` 成员将提供该级别的访问权限。¹

### 类可访问性与成员可访问性的交互

要使成员可访问，必须同时满足类和成员的可访问性修饰符。成员的可访问性受类的限制，因此它不能超过类的可访问性。

考虑以下情况：

```
internal class MyHelperClass
{
    public void PublicFunction() {}
    internal void InternalFunction() {}
    protected void ProtectedFunction() {}
}
```

如果这个类被声明为公共类，成员的可访问性将与声明的可访问性相同；例如，`PublicFunction()` 将是 `public`，`InternalFunction()` 将是 `internal`，`ProtectedFunction()` 将是 `protected`。

然而，由于该类是 `internal` 的，`PublicFunction()` 上的 `public` 被降级为 `internal`。

### 可访问性总结

C# 中可用的可访问性级别总结在表 6-1 中。

表 6-1. C# 中的可访问性

| 访问修饰符 | 描述 |
| --- | --- |
| `public` | 访问不受限制。 |
| `protected` | 可在声明类或派生类中访问。 |
| `internal` | 可由声明类所在程序集中的所有类型访问，也可由使用 `InternalsVisibleTo` 特性显式指定的其他程序集中的类型访问。 |
| `protected internal` | 由 `protected` 或 `internal` 授予的任何访问权限。 |
| `private` | 仅可由声明类访问。 |

### 方法重载

当单个命名函数存在多个重载方法时，C# 编译器会使用方法重载规则来确定调用哪个函数。

通常，这些规则相当直接，但细节可能有些复杂。以下是一个简单示例：

```
Console.WriteLine("Ummagumma");
```

为了解决这个问题，编译器会查看 `Console` 类，并找到所有接受单个参数的方法。然后，它会将参数的类型（本例中为 `string`）与每个方法的参数类型进行比较，如果找到唯一匹配项，则调用该函数。如果未找到匹配项，则会产生编译时错误。如果找到多个匹配项，情况会稍微复杂一些（请参阅下面的“更佳转换”部分）。

要使参数与参数匹配，必须满足以下情况之一：

* 参数类型与参数类型相同。
* 存在从参数类型到参数类型的隐式转换，*并且*参数未使用 `ref` 或 `out` 传递。

请注意，在前面的描述中，没有提及函数的返回类型。这是因为对于 C#（以及一般的 .NET 公共语言运行时），不允许基于返回类型进行重载。² 此外，由于 `out` 是 C# 独有的构造（在其他语言中看起来像 `ref`），因此不能存在仅因 `ref` 和 `out` 不同而区分的 `ref` 重载和 `out` 重载。但是，可以存在一个 `ref` 或 `out` 重载以及一个使用相同类型的按值传递重载，尽管不推荐这样做。

### 方法隐藏

在确定要考虑的方法集时，编译器会沿着继承树向上查找，直到找到适用的方法，然后仅在继承层次结构的该级别执行重载解析；它不会考虑在层次结构不同级别声明的函数。³ 请考虑以下示例：


```
using System;
public class Base
{
    public void Process(short value)
    {
       Console.WriteLine("Base.Process(short): {0}", value);
    }
}
public class Derived: Base
{
    public void Process(int value)
    {
       Console.WriteLine("Derived.Process(int): {0}", value);
    }
    public void Process(string value)
    {
       Console.WriteLine("Derived.Process(string): {0}", value);
    }
}
class Test
{
    public static void Main()
    {
       Derived d = new Derived();
       short i = 12;
       d.Process(i);
       ((Base) d).Process(i);
    }
}
```

此示例生成以下输出：

```
Derived.Process(int): 12
Base.Process(short): 12
```

快速浏览这段代码可能会让人怀疑 `d.Process(i)` 调用会调用基类函数，因为该版本接受一个 `short` 参数，完全匹配。但根据规则，一旦编译器确定 `Derived.Process(int)` 是匹配项，它就不会再向上查找层次结构；因此，`Derived.Process(int)` 是被调用的函数。⁴

要调用基类函数，需要显式转换为基类，因为派生函数隐藏了基类版本。

## 更佳转换

在某些情况下，基于前面提到的简单规则会有多个匹配项。发生这种情况时，一些规则会确定哪种情况被视为更佳，如果存在一个优于所有其他情况的匹配项，则调用该匹配项。⁵

这三条规则如下：

1.  精确的类型匹配优先于需要转换的匹配。

2.  如果存在从一种类型到另一种类型的隐式转换，并且不存在反向的隐式转换，则优先选择具有隐式转换的类型。

3.  如果参数是有符号整数类型，则转换为另一个有符号整数类型优先于转换为无符号整数类型。

规则 1 和 3 不需要太多解释。然而，规则 2 似乎稍微复杂一些。一个例子应该能使其更清晰：

```
using System;
public class MyClass
{
    public void Process(long value)
    {
       Console.WriteLine("Process(long): {0}", value);
    }
    public void Process(short value)
    {
       Console.WriteLine("Process(short): {0}", value);
    }
}
class Test
{
    public static void Main()
    {
       MyClass myClass = new MyClass();
       int i = 12;
       myClass.Process(i);

sbyte s = 12;
       myClass.Process(s);
    }
}
```

此示例生成以下输出：

```
Process(long): 12
Process(short): 12
```

在第一次调用 `Process()` 时，传递了一个 `int` 作为参数。这与函数的 `long` 版本匹配，因为存在从 `int` 到 `long` 的隐式转换，并且不存在从 `int` 到 `short` 的隐式转换。

然而，在第二次调用中，存在从 `sbyte` 到 `short` 或 `long` 的隐式转换。在这种情况下，适用第二条规则。存在从 `short` 到 `long` 的隐式转换，但不存在从 `long` 到 `short` 的隐式转换；因此，优先选择接受 `short` 参数的版本。

## 可变长度参数列表

有时定义接受可变数量参数的参数很有用（`Console.WriteLine()` 是一个很好的例子）。C# 允许轻松添加此类支持：

```
using System;
class Port
{
       // 带有单个对象参数的版本
    public void Write(string label, object arg)
    {
       WriteString(label);
       WriteString(arg.ToString());
    }
       // 带有对象参数数组的版本
    public void Write(string label, params object[] args)
    {
       WriteString(label);
       foreach (object o in args)
       {
            WriteString(o.ToString());
       }
    }
    void WriteString(string str)
    {
            // 在此处将字符串写入端口
       Console.WriteLine("Port debug: {0}", str);
    }
}
class Test
{
    public static void Main()
    {
       Port port = new Port();
       port.Write("Single Test", "Port ok");
       port.Write("Port Test: ", "a", "b", 12, 14.2);
       object[] arr = new object[4];
       arr[0] = "The";
       arr[1] = "answer";
       arr[2] = "is";
       arr[3] = 42;
       port.Write("What is the answer?", arr);
    }
}
```

最后一个参数上的 `params` 关键字改变了编译器查找函数的方式。当遇到对该函数的调用时，它首先检查是否存在该函数的精确匹配。第一个函数调用匹配：

```
public void Write(string, object arg)
```

类似地，第三个函数传递了一个对象数组，它匹配：

```
public void Write(string label, params object[] args)
```

第二个调用变得有趣。带有对象参数的版本不匹配，但带有对象数组的版本也不匹配。

当这两个匹配都失败时，编译器注意到指定了 `params` 关键字，然后它尝试通过移除 `params` 参数的数组部分并复制该参数直到参数数量相同来匹配参数列表。

如果这导致一个匹配的函数，那么它会编写代码来创建对象数组。换句话说，这一行

```
port.Write("Port Test: ", "a", "b", 12, 14.2);
```

被重写为：

```
object[] temp = new object[4];
temp[0] = "a";
temp[1] = "b";
temp[2] = 12;
temp[3] = 14.2;
port.Write("Port Test: ", temp);
```

在此示例中，`params` 参数是一个 `object` 数组，但它可以是任何类型的数组。

除了接受数组的版本外，通常还应该提供一个或多个特定版本的函数。这样做既有利于效率（避免创建对象数组），也便于不支持 `params` 语法的语言无需为所有调用都使用对象数组。一个良好的经验法则是：重载函数时，提供接受一个、两个和三个参数的版本，再加上一个接受数组的版本。

## 默认参数

如果一个方法有多个参数，其中一些参数可能是可选的。考虑以下类：

```
public class Logger
{
    public void LogMessage(string message, string component)
    {
       Console.WriteLine("{0} {1}", component, message);
    }
}
```

要使用它，我们可以编写以下代码：

```
logger.LogMessage("Started", "Main");
```

查看 `LogMessage()` 方法的使用情况，我们发现许多调用都将 `"Main"` 作为组件参数传递。如果不需要时能跳过传递它，那会更简单，因此我们添加一个重载：


## 方法重载 vs 默认参数

在大多数情况下，方法重载和默认参数会得到相同的结果，因此主要取决于选择哪种方式更方便。然而，它们在实现上有所不同。

在重载的情况下，默认值包含在包含该方法的类的程序集中。而在默认参数的情况下，默认值存储在方法被调用的位置。

在许多情况下，这并不重要。但是，如果该类作为可能需要版本更新的程序集的一部分发布（例如安全更新），那么方法重载中的默认值可以通过发布新版本的程序集来更新，而默认参数的情况则只能通过重新编译调用方来更新默认值。

如果你从事库的发布工作，这种差异可能很重要。否则，它可能并不重要。

## 命名参数

命名参数允许我们通过名称而不是位置来指定参数。例如，我们可以用它来指定组件参数的名称：

```  
logger.LogMessage("Started", component: "Main");  
```  

命名参数还可以用于提高代码的可读性。考虑以下日志类：

```  
public class Logger  
{  
    public static void LogMessage(string message, bool includeDateAndTime)  
    {  
       if (includeDateAndTime)  
       {  
            Console.WriteLine(DateTime.Now);  
       }  
       Console.WriteLine(message);  
    }  
}  
```  

该类使用方式如下：

```  
Logger.LogMessage("Warp initiated", true);  
```  

如果我对 `Logger` 类一无所知，我可能能猜到第一个参数是消息，但第二个参数的含义并不明确。不过，我可以使用命名参数来编写：

```  
Logger.LogMessage("Warp initiated", includeDateAndTime: true);  
```  

这样清晰多了。⁷

![image](img/sq.jpg) **提示** 命名参数也可以用于方法的其他参数，但根据我的经验，如果你使用命名良好的变量，通常不会出现问题。

¹ 在 C# 设计期间，曾讨论过是否提供一种表示“内部且受保护”的选项。我们选择不提供，部分原因是缺乏明确的需求，部分原因是没有一种明显且不令人困惑的语法表达方式。

² 换句话说，C++ 的协变返回类型不受支持。

³ 有关此行为的更多讨论，请参见第 10 章。

⁴ 这种行为的原因相当微妙。如果编译器继续向上遍历树以找到最佳匹配，那么在库基类中添加一个新方法可能会导致调用该方法而不是用户派生类中的方法，这会产生不良后果。

⁵ 相关规则详见 C# 语言参考的第 7.4.2.3 节，该文档可从 MSDN 下载。

⁶ 等等，这个特性不是关于默认参数的吗？为什么你用的是“参数”这个词？其实很简单。形参是在方法声明中定义的内容，因此在这个例子中 `component` 是一个形参。实参是你传递给形参的值，这里就是 `"Main"`。

⁷ 另一种选择是定义一个枚举。枚举的优点是需要调用方指定名称，但设置起来要麻烦得多。

# 第 7 章

![image](img/frontdot.jpg)

## 类的其他细节

本章讨论类的一些杂项问题，包括构造函数、嵌套和重载规则。

### 嵌套类

有时，将类嵌套在其他类中会很方便，例如当某个辅助类仅被另一个类使用时。嵌套类的可访问性遵循与类和成员修饰符交互类似的规则。与成员一样，嵌套类上的可访问性修饰符定义了嵌套类在外部可见的程度。正如私有字段仅在类内部可见一样，私有嵌套类仅在其包含类内部可见。

在以下示例中，`Parser` 类有一个内部使用的 `Token` 类。如果不使用嵌套类，代码可能如下所示：

```  
public class Parser  
{  
    Token[] tokens;  
}  
public class Token  
{  
    string name;  
}  
```  

在此示例中，`Parser` 和 `Token` 类都是公开可访问的，这并不理想。`Token` 类不仅占用了设计器中列出类的空间，而且它本身也不是为通用目的而设计的。因此，将 `Token` 设为嵌套类会很有帮助，这样它可以声明为 `private` 访问级别，从而对所有除 `Parser` 之外的类隐藏。

以下是修改后的代码：

```  
public class Parser  
{  
    Token[] tokens;  
    private class Token  
    {  
       string name;  
    }  
}  
```  

现在，其他任何类都无法看到 `Token`。另一种选择是将 `Token` 设为 `Internal` 类，这样它在程序集外部不可见，但采用这种方案，它在程序集内部仍然可见。

将 `Token` 设为内部类也会失去使用嵌套类的一个重要好处。嵌套类能让阅读源代码的人非常清楚地知道，除非 `Parser` 的内部实现很重要，否则可以安全地忽略 `Token` 类。如果这种组织方式应用于整个程序集，将有助于大幅简化代码。

嵌套也可以作为一种组织特性来使用。如果 `Parser` 类位于名为 `Language` 的命名空间中，你可能需要一个名为 `Parser` 的独立命名空间来妥善组织 `Parser` 的各个类。`Parser` 命名空间将包含 `Token` 类和一个重命名的 `Parser` 类。通过使用嵌套类，`Parser` 类可以保留在 `Language` 命名空间中，并包含 `Token` 类。

### 其他嵌套类型

并非只有类才能嵌套；接口、结构体、委托和枚举也可以嵌套在类中。

### 匿名类型

匿名类型是一种没有用户可见名称的类。示例如下：

```  
var temporary = new { Name = "George", Charactistic = "Curious" };  
```  

这种类型可用于在单个方法的作用域内保存临时结果。由于该类型没有名称，因此不能用作方法的参数类型或返回值。¹

匿名类型很少直接使用，但它是 `Select()` Linq 方法的结果。更多信息请参见第 28 章。

### 创建、初始化、销毁

在任何面向对象的系统中，处理对象的创建、初始化和销毁都非常重要。在 .NET 运行时中，程序员无法控制对象的销毁，但了解其他可以控制的方面会很有帮助。

#### 构造函数

如果没有构造函数，C# 编译器将创建一个公共的无参构造函数。

构造函数可以使用 `base` 语法调用基类型的构造函数，如下所示：

```  
using System;

public class BaseClass  
{  
    public BaseClass(int x)  
    {  
       this.x = x;  
    }  
    public int X  
    {  
       get  
       {  
            return(x);  
       }  
    }  
    int x;  
}  
public class Derived: BaseClass  
{  
    public Derived(int x): base(x)  
    {  
    }  
}  
class Test  
{  
    public static void Main()  
    {  
       Derived d = new Derived(15);  
       Console.WriteLine("X = {0}", d.X);  
    }  
}  
```

在此示例中，`Derived` 类的构造函数仅将对象的构造任务转发给 `BaseClass` 构造函数。

有时，构造函数转发到同一对象中的另一个构造函数也很有用，如下例所示：

```csharp
using System;

class MyObject
{
    public MyObject(int x)
    {
       this.x = x;
    }

    public MyObject(int x, int y): this(x)
    {
       this.y = y;
    }

    public int X
    {
       get
       {
            return(x);
       }
    }

    public int Y
    {
       get
       {
            return(y);
       }
    }

    int x;
    int y;
}

class Test
{
    public static void Main()
    {
       MyObject my = new MyObject(10, 20);
       Console.WriteLine("x = {0}, y = {1}", my.X, my.Y);
    }
}
```

### 私有构造函数

私有构造函数——毫不意外——只能从声明它的类内部使用。如果类上唯一的构造函数是私有的，这将阻止任何用户实例化该类的实例，这对于那些仅作为静态函数容器（例如 `System.Math`）的类非常有用。

当程序中只应存在类的单个实例时，私有构造函数也用于实现单例模式。通常按如下方式实现：

```csharp
public class SystemInfo
{
    static SystemInfo cache = null;
    static object cacheLock = new object();

    private SystemInfo()
    {
       // 此处放置有用的代码...
    }

    public static SystemInfo GetSystemInfo()
    {
       lock(cacheLock)
       {
            if (cache == null)
            {
                cache = new SystemInfo();
            }
            return(cache);
       }
    }
}
```

此示例使用锁定来确保代码在多线程环境中正确运行。有关锁定的更多信息，请参见第 31 章。

### 初始化

如果字段的默认值不是期望的值，可以在构造函数中设置它。如果对象有多个构造函数，通过初始化器设置值可能比在每个构造函数中都设置更便捷，也更不容易出错。

以下是初始化工作原理的示例：

```csharp
public class Parser       // 支持类
{
    public Parser(int number)
    {
       this.number = number;
    }

    int number;
}

class MyClass
{
    public int counter = 100;
    public string heading = "Top";
    private Parser parser = new Parser(100);
}
```

这非常方便；可以在声明成员时设置初始值。这也使得类的维护更容易，因为成员的初始值更加清晰。

为了实现这一点，编译器会在每个构造函数的开头添加代码来初始化这些函数。

![image](img/sq.jpg) **提示**  作为一般规则，如果成员的值因使用的构造函数而异，则应在构造函数中设置字段值。如果在初始化器中设置值，可能无法清楚地表明该成员在构造函数调用后可能具有不同的值。

### 析构函数

严格来说，C# 没有析构函数，至少不是大多数开发者所理解的那种在对象被删除时调用的析构函数。

在 C# 中被称为*析构函数*的东西，在其他一些语言中被称为*终结器*，由垃圾回收器在回收对象时调用。程序员无法直接控制析构函数的调用时机，因此它不如在 C++ 等语言中那么有用。如果在析构函数中执行清理工作，还应该提供另一个执行相同操作的方法，以便用户可以直接控制该过程。

在 C# 中编写析构函数时，编译器会自动添加对基类终结器（如果存在）的调用。

有关此内容的更多信息，请参见第 38 章中关于垃圾回收的部分。如果你对垃圾回收还不熟悉，在深入阅读下一节之前，你可能需要先阅读那一章。

### 管理非内存资源

垃圾回收器在管理内存资源方面做得很好，但它对数据库句柄、图形句柄等其他资源一无所知。因此，持有此类资源的类必须自行管理。

在许多情况下，这并非真正的问题；只需为类编写一个清理资源的析构函数即可。

```csharp
using System;
using System.Runtime.InteropServices;

class ResourceWrapper
{
    int handle = 0;

    public ResourceWrapper()
    {
       handle = GetWindowsResource();
    }

    ~ResourceWrapper()
    {
       FreeWindowsResource(handle);
       handle = 0;
    }

    [DllImport("dll.dll")]
    static extern int GetWindowsResource();

    [DllImport("dll.dll")]
    static extern void FreeWindowsResource(int handle);
}
```

然而，有些资源是稀缺的，需要比下一次垃圾回收更及时地进行清理。由于无法在不再需要对象时自动调用终结器，因此需要手动完成。

在 .NET Framework 中，对象可以通过实现 `IDisposable` 接口来表明它们持有此类资源，该接口只有一个名为 `Dispose()` 的成员。该成员执行与终结器相同的清理工作，但还需要执行一些额外的操作。如果其基类或其持有的任何其他资源实现了 `IDisposable`，则需要调用它们的 `Dispose()` 方法，以便它们也能在此刻得到清理。完成此操作后，它会调用 `GC.SuppressFinalize()`，这样垃圾回收器就不会再对该对象进行终结。以下是修改后的代码：

```csharp
using System;
using System.Runtime.InteropServices;

class ResourceWrapper: IDisposable
{
    int handle = 0;
    bool disposed;

    public ResourceWrapper()
    {
       handle = GetWindowsResource();
    }

    // 仅对此对象执行清理
    protected virtual void Dispose(bool disposing)
    {
       if (!disposed)
       {
            if (disposing)
            {
                // 为任何托管资源调用 Dispose()
            }

            // 释放非托管资源
            FreeWindowsResource(handle);
            handle = 0;
            disposed = true;
       }

       // 如果有基类，应使用下面这行代码
       //base.Dispose(disposing);
    }

    ~ResourceWrapper()
    {
       Dispose(false);
    }

       // dispose 清理其自身对象，以及其持有的、
       // 也实现了 IDisposable 的任何对象。
    public void Dispose()
    {
       Dispose(true);
       GC.SuppressFinalize(this);
    }

    [DllImport("dll.dll")]
    static extern int GetWindowsResource();
}
```

```markdown
# IDisposable 模式与静态成员

## IDisposable 与 Using 语句

当使用实现了 `IDisposable` 的类时，确保在适当的时间调用 `Dispose()` 非常重要。当类在本地使用时，可以通过将用法包装在 `try`-`finally` 块中轻松实现，如下例所示：

```csharp
ResourceWrapper rw = new ResourceWrapper();
try
{
    // 在此处使用 rw
}
finally
{
    if (rw != null)
    {
        ((IDisposable) rw).Dispose();
    }
}
```

需要将 `rw` 强制转换为 `IDisposable`，因为 `ResourceWrapper` 可能通过显式接口实现实现了 `Dispose()`。`try-finally` *确实*有点丑陋，难以编写和记忆，因此 C# 提供了 `using` 语句来简化代码，如下所示：

```csharp
using (ResourceWrapper rw = new ResourceWrapper())
{
    // 在此处使用 rw
}
```

`using` 变体等同于前面使用 `try-finally` 的示例。如果使用单个类的两个或多个实例，`using` 语句可以编写如下：

```csharp
using (ResourceWrapper rw = new ResourceWrapper(), rw2 = new ResourceWrapper())
```

对于不同的类，可以将两个 `using` 语句放在一起：

```csharp
using (ResourceWrapper rw = new ResourceWrapper())
using (FileWrapper fw = new FileWrapper())
```

无论哪种情况，编译器都会生成适当的嵌套 `try`-`finally` 块。

### 命名与实现

如果你的对象具有语义，使得使用比 `Dispose()` 更合适的名称（例如，文件对象可能使用 `Close()`），那么你应该使用显式接口实现来实现 `IDisposable`。然后，让这个命名更合适的函数转发到 `Dispose()`。

这种模式很复杂，容易出错。如果你正在处理句柄类，则应改用 `Microsoft.Win32.SafeHandles` 命名空间中定义的句柄类之一，或派生自 `System.Runtime.InteropServices.SafeHandle` 的类型之一。

## IDisposable 与生命周期较长的对象

`using` 语句为处理仅存在于单个函数中的对象提供了一种很好的方式。然而，对于生命周期较长的对象，没有自动的方法来确保调用 `Dispose()`。

不过，通过终结器来跟踪这一点相当容易。如果确保始终调用 `Dispose()` 很重要，则可以向终结器添加一些错误检查来跟踪任何此类情况。这可以通过对 `ResourceWrapper` 类进行一些修改来实现。

```csharp
static int finalizeCount = 0;
~ResourceWrapper()
{
    finalizeCount++;
    Dispose(false);
}
[Conditional("DEBUG")]
static void CheckDisposeUsage(string location)
{
    GC.Collect();
    GC.WaitForPendingFinalizers();
    if (finalizeCount != 0)
    {
        finalizeCount = 0;
        throw new Exception("ResourceWrapper(" + location +
        ": Dispose() = " + finalizeCount);
    }
}
```

每当调用终结器时，它都会递增一个计数器，而 `CheckDisposeUsage()` 例程首先确保所有对象都被终结，然后检查自上次检查以来是否有任何终结发生。如果有，则抛出异常。

## 静态成员

有时，定义不与类的特定实例关联，而是与整个类关联的对象成员是很有用的。此类成员称为*静态*成员。

### 静态字段

静态字段是最简单的静态成员类型；要声明静态字段，只需在变量声明前放置 `static` 修饰符即可。例如，以下代码可用于跟踪创建的类实例的数量：

```csharp
using System;

class MyClass
{
    public MyClass()
    {
        instanceCount++;
    }
    public static int instanceCount = 0;
}

class Test
{
    public static void Main()
    {
        MyClass my = new MyClass();
        Console.WriteLine(MyClass.instanceCount);
        MyClass my2 = new MyClass();
        Console.WriteLine(MyClass.instanceCount);
    }
}
```

对象的构造函数会递增实例计数，并且可以引用实例计数来确定已创建了多少个对象实例。静态字段通过类名而不是类的实例来访问；这对于所有静态成员都是如此。

> `![]`(`img/sq.jpg`)**注意** 这与 VB/C++ 的行为不同，在 VB/C++ 中，静态成员可以通过类名或实例名访问。在 VB 和 C++ 中，这会导致一些可读性问题，因为有时从代码中不清楚访问是静态的还是通过实例进行的。

### 静态成员函数

前面的示例暴露了一个内部字段，这通常是应该避免的。可以将其重构为使用静态成员函数而不是静态字段，如下例所示：

```csharp
using System;

class MyClass
{
    public MyClass()
    {
        instanceCount++;
    }
    public static int GetInstanceCount()
    {
        return instanceCount;
    }
    static int instanceCount = 0;
}

class Test
{
    public static void Main()
    {
        MyClass my = new MyClass();
        Console.WriteLine(MyClass.GetInstanceCount());
    }
}
```

现在，这使用了静态成员函数，不再向类的使用者暴露该字段，从而提高了未来的灵活性。因为它是一个静态成员函数，所以使用类名而不是类的实例名来调用它。

在现实世界中，这个示例可能最好使用静态属性来编写，这将在第 19 章中讨论。

### 静态构造函数

就像可以有其他静态成员一样，也可以有静态构造函数。静态构造函数将在创建对象的第一个实例之前被调用。它对于执行只需要完成一次的设置工作非常有用。

声明静态构造函数只需在构造函数定义前添加 `static` 修饰符。静态构造函数不能包含任何参数。

```csharp
using System;

class MyClass
{
    static MyClass()
    {
        Console.WriteLine("MyClass is initializing");
    }
}
```

析构函数没有对应的静态版本。

> `![]`(`img/sq.jpg`)**注意** 与 .NET 运行时世界中的许多其他事物一样，用户无法控制静态构造函数的调用时机；运行时仅保证它会在程序启动后、创建第一个对象实例之前的某个时刻被调用。因此，在静态构造函数中无法确定即将创建某个实例。

## 常量

C# 允许将值定义为常量。一个值要成为常量，其值必须能够以常量形式编写。这限制了常量的类型，仅限于那些可以写成字面值的内置类型。

毫不意外，在变量前加上 `const` 意味着其值无法更改。以下是一些常量的示例：

```csharp
using System;

enum MyEnum
{
    Jet
}

class LotsOLiterals
{
    // const 项无法更改。
    // const 隐含 static。
    public const int value1 = 33;
    public const string value2 = "Hello";
}
```
```

## 只读字段

由于常量类型必须在编译时可知这一限制，`const` 在许多情况下无法使用。

在 `Color` 类中，将常见颜色作为类的常量会很有用。如果对 `const` 没有限制，以下代码本应可行：

```csharp
// 错误
class Color
{
    public Color(int red, int green, int blue)
    {
       m_red = red;
       m_green = green;
       m_blue = blue;
    }
    int m_red;
    int m_green;
    int m_blue;
       // 对 new 的调用不能与 static 一起使用
    public const Color Red = new Color(255, 0, 0);
    public const Color Green = new Color(0, 255, 0);
    public const Color Blue = new Color(0, 0, 255);
}
class Test
{
    static void Main()
    {
       Color background = Color.Red;
    }
}
```

这显然行不通，因为静态成员 `Red`、`Green` 和 `Blue` 无法在编译时计算。但将它们设为普通的公共成员也不行；任何人都可能将红色值改为橄榄褐或深紫红。

`readonly` 修饰符正是为这种情况设计的。通过应用 `readonly`，可以在构造函数或初始化器中设置值，但之后无法修改。

由于颜色值属于类本身，而非类的特定实例，它们将在静态构造函数中初始化，如下所示：

```csharp
class Color
{
    public Color(int red, int green, int blue)
    {
       m_red = red;
       m_green = green;
       m_blue = blue;
    }
    int m_red;
    int m_green;
    int m_blue;

    public static readonly Color Red;
    public static readonly Color Green;
    public static readonly Color Blue;

    // 静态构造函数
    static Color()
    {
       Red = new Color(255, 0, 0);
       Green = new Color(0, 255, 0);
       Blue = new Color(0, 0, 255);
    }
}
class Test
{
    static void Main()
    {
       Color background = Color.Red;
    }
}
```

这提供了正确的行为。

如果静态成员数量很多，或者创建这些成员的成本很高（无论是时间还是内存），将它们声明为 `readonly` 属性可能更有意义，这样成员可以根据需要即时构造。

另一方面，定义一个包含不同颜色名称的枚举，并根据需要返回值的实例，可能会更简单。

```csharp
class Color
{
    public Color(int red, int green, int blue)
    {
       m_red = red;
       m_green = green;
       m_blue = blue;
    }

    public enum PredefinedEnum
    {
       Red,
       Blue,
       Green
    }

    public static Color GetPredefinedColor(
    PredefinedEnum pre)
    {
       switch (pre)
       {
            case PredefinedEnum.Red:
                return new Color(255, 0, 0);
            case PredefinedEnum.Green:
                return new Color(0, 255, 0);
            case PredefinedEnum.Blue:
                return new Color(0, 0, 255);
            default:
                return new Color(0, 0, 0);
       }
    }

    int m_red;
    int m_blue;
    int m_green;
}
class Test
{
    static void Main()
    {
       Color background =
            Color.GetPredefinedColor(Color.PredefinedEnum.Blue);
    }
}
```

这需要多打一些字，但没有启动开销，也不会占用大量空间。它还保持了类接口的简洁性；如果预定义颜色有 30 个成员，类将变得难以理解。⁶

![image](img/sq.jpg) `注意`  经验丰富的 C++ 程序员可能会对前面的代码示例感到不适。它体现了 C++ 处理内存管理时的经典问题之一。传回一个已分配的对象意味着调用者必须释放它。类的使用者很容易忘记释放对象或丢失指向对象的指针，从而导致内存泄漏。然而，在 C# 中，这不是问题，因为运行时负责内存分配。在前面的示例中，`Color.GetPredefinedColor()` 函数中创建的对象会立即复制到 `background` 变量中，然后在 `background` 超出作用域时即可被回收。

## 扩展方法

考虑以下场景。你的公司有一些文件需要处理，其中包含一些格式奇怪的标头。

```
#Name#,#Date#,#Age#,#Salary#
```

你需要提取标头列表，因此向类中添加一个方法。

```csharp
static List<string> ExtractFields(string fieldString)
{
    string[] fieldArray = fieldString.Split(',');
    List<string> fields = new List<string>();
    foreach (string field in fieldArray)
    {
       fields.Add(field.Replace("#", ""));
    }
    return fields;
}
```

这样你就可以编写以下代码：

```csharp
string test = "#Name#,#Date#,#Age#,#Salary#";
List<string> fields = ExtractFields(test);
foreach (string field in fields)
{
    Console.WriteLine(field);
}
```

结果发现，你需要在代码的其他地方执行此操作，因此你将其移到一个工具类中，并编写以下代码来使用它：

```csharp
List<string> fields = StringHelper.ExtractFields(test);
```

这虽然可行，但有点笨拙。你真正想要的是让 `ExtractFields()` 看起来像是定义在 `String` 类上的方法，而这正是扩展方法允许你做到的。

```csharp
public static List<string> ExtractFields(this string fieldString) {}
```

在静态类中静态方法的第一个参数前加上 `this`，即可将该方法转换为扩展方法，从而允许使用与类上定义的方法相同的语法来调用这些方法。

```markdown
# List < string > fields = test.ExtractFields();

这带来了很好的简化效果。

## 使用指南

扩展方法是一个非常强大的功能，也是 `Linq`⁷ 等高级功能所必需的，但它也可能使代码变得不够清晰。在使用扩展方法之前，应思考以下问题：

*   此方法是否是针对该类的通用操作？
*   它是否会被足够频繁地使用，以至于开发者能记住它的存在？
*   它的命名是否能清晰表达其功能，并且该名称是否与类上已有的方法相协调？

答案取决于上下文；在一种场景中通用的方法，在另一种场景中可能并不通用。

我的建议是不要立即实现扩展方法；先将其编写为辅助方法，使用一段时间后，它们是否适合作为扩展方法就会变得显而易见。

## 对象初始化器

对象初始化器可以替代构造函数参数。考虑以下类：

```csharp
public class Employee
{
    public string Name;
    public int Age;
    public decimal Salary;
}
```

使用这个类非常简单。

```csharp
Employee employee = new Employee();
employee.Name = "Fred";
employee.Age = 35;
employee.Salary = 13233m;
```

但设置这些属性需要编写大量代码。传统的处理方式是编写一个构造函数。

```csharp
public Employee(string name, int age, decimal salary)
{
    Name = name;
    Age = age;
    Salary = salary;
}
```

这样创建对象就变成了以下形式：

```csharp
Employee emp = new Employee("Fred", 35, 13233m);
```

C# 支持另一种语法，可以省去构造函数，并允许通过名称直接指定属性。

```csharp
Employee employee = new Employee() { Name = "Fred", Age = 35, Salary = 13233m };
```

这看起来是一个不错的快捷方式；无需创建构造函数，只需让用户设置他们想要设置的属性，大家皆大欢喜。不幸的是，这种构造也允许编写如下代码：

```csharp
Employee employee = new Employee() { Age = 35};
```

这段代码设置了 `Age`，而 `Name` 和 `Salary` 则保留默认值，这显然是一种无意义的状态。

基本上，你失去了对 `Employee` 对象可能状态的掌控；原本只有一种状态（`name`、`age` 和 `salary` 都已设置），现在却有了八种不同的状态，由每个属性是否被设置的所有可能组合定义。⁸

这使你脱离了良好的面向对象设计范畴。⁹ 更好的做法是使用构造函数来强制执行关于对象创建的特定契约，将属性改为只读，最终得到一个更易于理解的不可变对象。

### 为什么 C# 允许对象初始化器？

如果对象初始化器允许开发者编写比构造函数替代方案更差的代码，为什么语言中还要允许它们存在？

C# 的一大特性是 `Linq` 语法（参见第 29 章），而 `Linq` 语法需要一种自动创建临时类型（称为*匿名类型*）的方法。创建匿名类型的实例需要一种既能定义匿名类型的字段，又能设置每个字段值的方法，这就是对象初始化器语法的由来。

当时面临一个选择。C# 要么允许对象初始化器用于其他类，要么施加一个任意限制¹⁰，即对象初始化器只允许用于匿名类，而不允许用于其他类，这会使语言变得稍微复杂一些。

## 静态类

有些类——`System.Environment` 就是一个很好的例子——只是静态方法和属性的容器。创建此类类的实例毫无用处，通过将类的构造函数设为私有即可轻松实现这一点。

然而，这并不能让人轻易理解为什么没有可见的构造函数；其他类的实例只能通过工厂方法创建。用户可能会尝试寻找这样的工厂方法，而此类类的维护者可能没有意识到它们无法被实例化，从而意外地向类中添加实例方法，或者他们可能打算将类设为静态却忘记了。

静态类可以防止这种情况发生。当 `static` 关键字被添加到类时：

```csharp
static class Utilities
{
    static void LogMessage(string message) {}
}
```

类的使用者可以轻松看出它是静态的，并且如果添加了实例方法，编译器会生成错误。

## 分部类与分部方法

代码生成器（即生成代码的程序，通常来自 UI 设计程序）存在一个问题。

它们需要为用户提供一个位置，让用户编写代码来扩展生成的代码，以实现某些有用的功能。传统上有两种做法。第一种是将生成的代码划分为多个区域；一个区域写着“在此处放置你的代码”，另一个区域写着“生成的代码，请勿修改”。¹¹ 这种解决方案并不令人满意；实现细节直接暴露在用户面前，文件体积也远超必要大小，更不用说用户还可能意外修改那些代码。

第二种解决方案基于继承；用户类要么是生成类的基类，要么是其派生类。这解决了“丑陋代码摆在眼前”的问题，但代价是增加了基方法、派生方法、仅因这种架构而存在的虚方法，以及各部分如何协同工作的复杂性。

C# 提供了第三种解决方案：分部类和分部方法。分部类简单来说就是由两个（或更多）独立部分编写的类。请看以下示例：

```csharp
partial class Saluter
{
    int m_saluteCount;

    public Saluter(int saluteCount)
    {
       m_saluteCount = saluteCount;
    }

    public void Ready()
    {
       Console.WriteLine("Ready");
    }
}

partial class Saluter
{
    public void Aim()
    {
       Console.WriteLine("Aim");
    }
}

partial class Saluter
{
    public void Fire(int count)
    {
       for (int i = 0; i < m_saluteCount; i++)
       {
            Console.WriteLine("Fire");
       }
    }
}
```

这里有三个 `Saluter` 类的不同分部类（在实际的分部类场景中，它们会位于三个不同的文件中）。在编译时，编译器会将所有分部类合并在一起，生成一个完整的 `Saluter` 类，然后就可以按预期使用它。

```csharp
Saluter saluter = new Saluter(21);
saluter.Ready();
saluter.Aim();
saluter.Fire();
```

![image](img/sq.jpg) **注意**  由于分部类是编译器特性，一个类的所有分部部分必须在同一时间编译。

分部类解决了代码生成中的大部分问题；你可以将生成的代码隔离到单独的文件中¹²，这样既不会造成干扰，又能保持代码的简洁清晰。然而，还有一个问题。请看以下示例：

```csharp
// EmployeeForm.Designer.cs
partial class EmployeeForm
{
    public void Initialize()
    {
       StartInitialization();
       FormSpecificInitialization();
       FinishInitialization();
    }

    void StartInitialization() { }
    void FinishInitialization() { }
}

// EmployeeForm.cs
partial class EmployeeForm
{
    void FormSpecificInitialization()
    {
       // 在此处添加特定于窗体的初始化代码。
    }
}
```

在这种情况下，窗体需要在完全初始化之前给用户一个执行操作的机会，因此它调用了 `FormSpecificInitialization()`。不幸的是，如果用户不需要执行任何操作，这个空方法仍然会出现在用户的代码中。我们需要一种方法，仅在用户需要时才进行这个调用。实现这一目标的方式是通过分部方法，即在生成的类中添加一个分部方法。

```csharp
partial void FormSpecificInitialization();
```

# 结构体（值类型）

类用于实现大多数对象。然而，有时可能需要创建一个行为类似于内置类型（如`int`、`float`或`bool`）的对象——这种对象分配成本低、速度快，且没有引用的开销。在这种情况下，你可以使用值类型，在C#中通过声明结构体来实现。

结构体的行为与类相似，但有一些额外的限制。它们不能继承自任何其他类型（尽管它们隐式继承自`object`），其他类也不能继承于它们。¹

## 部分类与大文件

有人认为部分类有助于将大型类拆分为更小、更易于管理的模块。虽然这是部分类的一种可能用途，但它实际上是用一种复杂性（文件行数过多）换取了另一种复杂性（类实现分散在多个文件中）。在绝大多数情况下，更好的做法是将过大的类重构为多个职责更少的小型类。¹⁴

分部方法使用与条件方法相同的基础设施，这将在第41章中讨论。¹³

## Point结构体

在图形系统中，可以使用值类来封装一个点。以下是声明方式：

```csharp
using System;

struct Point
{
    public Point(int x, int y)
    {
        m_x = x;
        m_y = y;
    }
    public override string ToString()
    {
        return String.Format("({0}, {1})", m_x, m_y);
    }
    public int m_x;
    public int m_y;
}

class Test
{
    public static void Main()
    {
        Point start = new Point(5, 5);
        Console.WriteLine("Start: {0}", start);
    }
}
```

可以访问`Point`的`m_x`和`m_y`组件。在`Main()`函数中，使用`new`关键字创建了一个`Point`。对于值类型，`new`会在栈上创建一个对象，然后调用相应的构造函数。

调用`Console.WriteLine()`有点神秘。如果`Point`分配在栈上，这个调用是如何工作的呢？

## 装箱与拆箱

在C#和.NET运行时环境中，为了让值类型看起来像引用类型，会施展一点小小的魔法，这个魔法被称为*装箱*。就魔法而言，它相当简单。在调用`Console.WriteLine()`时，编译器会寻找一种将`start`转换为`object`的方法，因为`WriteLine()`第二个参数的类型是`object`。对于引用类型（换句话说，即类），这很容易，因为`object`是所有类的基类。编译器只需传递一个指向该类实例的`object`引用即可。

然而，值类型没有基于引用的实例，因此C#编译器会为`Point`分配一个引用类型的“箱子”，标记该箱子包含一个`Point`，并将`Point`的值复制到箱子中。现在它变成了一个引用类型，你可以像对待`object`一样对待它。

然后，这个引用被传递给`WriteLine()`函数，该函数在已装箱的`Point`上调用`ToString()`，这会分派到`ToString()`函数，代码会输出以下内容：

```
Start: (5, 5)
```

每当值类型被用于需要（或可能使用）`object`的位置时，装箱就会自动发生。

通过拆箱，可以将已装箱的值检索回值类型。

```csharp
int v = 123;
object o = v;          // 将 int 123 装箱
int v2 = (int) o;    // 将其拆箱回整数
```

将对象`o`赋值为`123`会对整数进行装箱，然后在下一行将其提取回来。这里需要强制转换为`int`，因为对象`o`可以是任何类型的对象，并且强制转换可能会失败。

这段代码可以用图8-1来表示。将`int`赋值给`object`变量会导致在堆上分配一个箱子，并将值复制到箱子中。然后，箱子会被标记上它所包含的类型，以便运行时知道已装箱对象的类型。

![图 8-1 . 值类型的装箱与拆箱](img/9781430245933_Fig08-01.jpg)

在拆箱转换过程中，类型必须完全匹配；已装箱的值类型不能拆箱为兼容类型。

```csharp
object o = 15;
short s = (short) o;       // 失败，o 不包含 short
short t = (short)(int) o;  // 这可以工作
```

显式编写装箱代码的情况相当少见。更常见的是，由于值类型被传递给期望`object`类型参数的函数而导致装箱发生，如下代码所示：

```csharp
int value = 15;
DateTime date = new DateTime();
Console.WriteLine("Value, Date: {0} {1}", value, date);
```

在这种情况下，当调用`WriteLine()`时，`value`和`date`都会被装箱。

## 结构体与构造函数

结构体和构造函数的行为与类略有不同。在类中，必须通过调用`new`来创建实例，然后才能使用该对象；如果没有调用`new`，则不会创建实例，并且引用将为`null`。

然而，结构体没有关联的引用。如果没有在结构体上调用`new`，则会创建一个所有字段都为零的实例。在某些情况下，用户无需进一步初始化即可使用该实例。示例如下：

```csharp
using System;

struct Point
{
    int m_x;
    int m_y;
    Point(int x, int y)
    {
        m_x = x;
        m_y = y;
    }
    public override string ToString()
    {
        return String.Format("({0}, {1})", m_x, m_y);
    }
}

class Test
{
    public static void Main()
    {
        Point[] points = new Point[5];
        Console.WriteLine("[2] = {0}", points[2]);
    }
}
```

尽管这个结构体没有默认构造函数，但仍然很容易获得一个并非通过正确构造函数创建的实例。

因此，确保全零状态是所有值类型的有效初始状态非常重要。

结构体的默认（无参数）构造函数可能会设置与全零状态不同的值，这将导致意外行为。因此，.NET运行时禁止结构体使用默认构造函数。

## 可变结构体

`Point`类是一个不可变结构体的示例，即创建后值无法更改。请考虑此`Point`结构体的可变版本以及使用它的`PointHolder`类：

```csharp
struct Point
{
    public int m_x;
    public int m_y;
    public Point(int x, int y)
    {
        m_x = x;
        m_y = y;
    }
    public override string ToString()
    {
```

---
### 脚注

¹ 你可以将其传递给接受`type`对象的方法，不过此时若不使用反射，就无法直接访问这些值。

³ 这与终结器不同。终结器仅负责自身资源，而`Dispose()`还处理引用的资源。

⁴ 参见第10章。

⁵ 根据应用程序的不同，将其记录到文件中可能更有意义。

⁶ 关于为何`default`分支很重要，请参见第20章。

⁷ 以一个包含三个子句的LINQ表达式为例，尝试在不使用扩展方法的情况下编写它，你就会明白我的意思。语法会变得非常混乱，而且操作必须按相反顺序编写。

⁸ 每个属性都可以设置或取消设置，2的立方等于8。

⁹ 我曾想用“荒谬”一词来形容这种方法。

¹⁰ 这需要设计、编码、测试、文档化等步骤。

¹¹ 或者用不那么形象但非常有趣的表述：“此处有龙！”

¹² 这些文件通常命名为类似`file.designer.cs`的形式。

¹³ 分部方法使用与条件方法相同的基础设施，这将在第41章中讨论。

¹⁴ 如果你正在构建一个库，并且已经测量了多个类的性能成本，且无法承受，那么我允许你使用部分类来让工作稍微轻松一些。

关于为何无法实现这一点的讨论冗长且复杂。简而言之，许多非常聪明的人曾尝试使其可行，但均未成功。²

# 第九章

## 接口

如果多个类需要共享行为，它们都可以使用同一个基类，并且该基类可以是抽象的。但在 C# 中只能有一个基类，并且通常更倾向于在不使用基类的情况下共享行为。

这可以通过定义接口来实现，接口类似于所有方法都是抽象的抽象类。

### 一个简单示例

以下代码定义了接口 `IScalable` 和实现该接口的类 `TextObject`，这意味着它包含了接口中定义的所有方法的实现。

```csharp
public class DiagramObject
{
    public DiagramObject() {}
}

interface IScalable
{
    void ScaleX(float factor);
    void ScaleY(float factor);
}

    // 一个也实现了 IScalable 的图表对象
public class TextObject: DiagramObject, IScalable
{
    public TextObject(string text)
    {
       m_text = text;
    }

       // 实现 IScalable.ScaleX()
    public void ScaleX(float factor)
    {
       // 在此处缩放对象。
    }

    // 实现 IScalable.ScaleY()
    public void ScaleY(float factor)
    {
       // 在此处缩放对象。
    }

    private string m_text;
}

class Test
{
    public static void Main()
    {
       TextObject text = new TextObject("Hello");
       IScalable scalable = (IScalable) text;
       scalable.ScaleX(0.5F);
       scalable.ScaleY(0.5F);
    }
}
```

此代码实现了一个用于绘制图表的系统。所有对象都派生自 `DiagramObject`，以便它们可以实现通用的虚函数（此示例中未显示）。某些对象也可以缩放，这通过存在 `IScalable` 接口的实现来表达。

在 `TextObject` 的基类名称旁边列出接口名称，表明 `TextObject` 实现了该接口。这意味着 `TextObject` 必须具有与接口中每个方法匹配的方法。接口成员没有访问修饰符，实现接口成员的类成员必须是公开可访问的。

当对象实现接口时，可以通过强制转换为接口来获取对接口的引用。然后可以使用该引用来调用接口上的函数。

此示例也可以通过将 `ScaleX()` 和 `ScaleY()` 方法移到 `DiagramObject` 并使其成为虚方法，从而使用抽象方法来实现。本章后面的“设计指南”部分将讨论何时使用抽象方法以及何时使用接口。

### 使用接口

通常情况下，代码无法预知某个对象是否支持某个接口，因此在进行强制转换前，需要先检查该对象是否实现了该接口。

```csharp
using System;

interface IScalable
{
    void ScaleX(float factor);
    void ScaleY(float factor);
}

public class DiagramObject
{
    public DiagramObject() {}
}

public class TextObject: DiagramObject, IScalable
{
    public TextObject(string text)
    {
       m_text = text;
    }

       // 实现 ISclalable.ScaleX()
    public void ScaleX(float factor)
    {
       Console.WriteLine("ScaleX: {0} {1}", m_text, factor);
       // 在此处缩放对象。
    }

       // 实现 IScalable.ScaleY()
    public void ScaleY(float factor)
    {
       Console.WriteLine("ScaleY: {0} {1}", m_text, factor);
       // 在此处缩放对象。
    }

    private string m_text;
}

class Test
{
    public static void Main()
    {
       DiagramObject obj = new TextObject("Hello");

       // 检查 obj 是否实现了 IScalable 接口
       if (obj is IScalable scalable)
       {
           scalable.ScaleX(0.5F);
           scalable.ScaleY(0.5F);
       }
    }
}
```

## 设计指南

### 结构体

可能你们中有一些人现在正搓着手说：“终于，终于我可以从 C# 中获得我想要的速度了。”² 但事情并没有那么简单。

结构体应仅用于那些实际上只是一块数据的类型——换句话说，用于那些可以像内置类型一样使用的类型。一个例子是内置类型 `decimal`，它被实现为值类型。

即使更复杂的类型可以实现为值类型，它们可能也不应该这样做，因为用户可能不会期望值类型语义。用户会期望该类型的变量可以为 `null`，而值类型无法做到这一点。

使用结构体与使用类的性能优势并不总是明确的；它们取决于以下因素：

*   结构体的大小，这会影响将结构体实例作为参数传递的成本（对于结构体，你将整个结构体传递给方法，而对于类，你只传递对结构体的引用）
*   代码是在 32 位还是 64 位操作系统上运行³
*   实例创建的频率
*   实例作为参数传递的频率

我的建议是：理解对你重要的场景，同时构建结构体和类版本，并测量性能。

![image](img/sq.jpg) **注意** 框架设计指南规定结构体不应大于 16 字节。其他一些资料说是 64 字节。这两个数字都有各种理由支持，但两者都不是特别严格。在你的场景中测量性能，然后根据性能差异决定使用结构体是好是坏。

### 不可变类

值类型能很好地产生值语义，这对于“感觉像数据”的类型非常棒。但如果一个类型由于实现原因需要是类类型，但仍然是数据类型，例如 `string` 类型，该怎么办？

为了让一个类表现得像值类型，该类需要被编写为不可变类型。基本上，不可变类型是这样设计的：无法判断它具有引用的赋值语义。

考虑以下示例，其中 `string` 被编写为普通类：

```csharp
string s = "Hello There";
string s2 = s;
s.Replace("Hello", "Goodbye");
```

因为 `string` 是引用类型，`s` 和 `s2` 最终都会引用同一个字符串实例。当该实例通过 `s` 被修改时，通过两个变量看到的视图都会改变。

解决此问题的方法就是禁止任何更改类实例值的成员函数。对于 `string`，看起来会更改字符串值的成员函数会返回一个包含修改后值的新字符串。

一个没有成员函数可以更改（或突变）实例值的类被称为 *不可变类*。修改后的示例如下：

```csharp
string s = "Hello There";
string s2 = s;
s = s.Replace("Hello", "Goodbye");
```

执行第三行后，`s2` 仍然指向字符串的原始实例，而 `s` 现在指向一个包含修改后值的新实例。

### 值传递与引用传递

下面的代码演示了结构体和类之间的行为差异。

```csharp
struct Point
{
    public Point(int x, int y)
    {
        m_x = x;
        m_y = y;
    }

    public int m_x;
    public int m_y;

    public override string ToString()
    {
        return String.Format("({0}, {1})", m_x, m_y);
    }
}

class PointHolder
{
    public PointHolder(Point point)
    {
        Current = point;
    }

    public Point Current;
}
```

然后，主程序使用 `PointHolder` 类。

```csharp
static void Example()
{
    Point point = new Point(10, 15);
    PointHolder pointHolder = new PointHolder(point);

    Console.WriteLine(pointHolder.Current);

    Point current = pointHolder.Current;
    current.m_x = 500;

    Console.WriteLine(pointHolder.Current);
}
```

研究此代码，并确定它将打印什么。答案如下：

```
(10, 15)
(10, 15)
```

因为 `Point` 被定义为结构体，当它被赋值给 `Current` 变量时，整个值会被复制，对 `Current` 的任何更改都不会改变 `pointHolder.Current`。如果 `Point` 是一个类，更改 `Current` 值则会改变 `pointHolder.Current`。

由于此行为，建议将所有结构体设为不可变。

---
¹ 从技术上讲，结构体派生自 `System.ValueType`，但这只是一个实现细节。从语言角度来看，它们的行为就像派生自 `System.Object`。
² 我写这句话时想到了 C. Montgomery Burns。
³ 引用在 32 位系统上是 4 字节，在 64 位系统上是 8 字节。

# C# 类型转换与接口

## is 运算符

在进行强制转换之前，会进行检查以确保转换能够成功。如果转换成功，则将对象转换为接口，并调用缩放函数。

这种结构不幸地对对象的类型进行了两次检查——一次作为 `is` 运算符的一部分，另一次作为强制转换的一部分。这是浪费的，因为强制转换永远不会失败。

解决这个问题的一种方法是使用异常处理来重构代码，但这并不是一个好主意，因为它会使代码更复杂，而且异常处理通常应保留给异常情况。此外，也不清楚这样做是否会更快，因为异常处理本身也有一定的开销。

## as 运算符

C# 为此提供了一种特殊的运算符，即 `as` 运算符。使用 `as` 运算符，可以将循环重写如下：

```csharp
class Test
{
    public static void Main()
    {
       DiagramObject[] diagrams = new DiagramObject[100];
       diagrams[0] = new DiagramObject();
       diagrams[1] = new TextObject("Text Dude");
       diagrams[2] = new TextObject("Text Backup");
       // 此处初始化数组，包含从 DiagramObject 派生的类。
       // 其中一些类实现了 IScalable。
       foreach (DiagramObject diagram in diagrams)
       {
            IScalable scalable = diagram as IScalable;
            if (scalable != null)
            {
                scalable.ScaleX(0.1F);
                scalable.ScaleY(10.0F);
            }
       }
    }
}
```

`as` 运算符检查左操作数的类型，如果可以显式转换为右操作数，则运算符的结果是转换为右操作数的对象。如果转换失败，则运算符返回 `null`。

`is` 和 `as` 运算符也可以用于类。

## 接口与继承

当从对象转换为接口时，会搜索继承层次结构，直到找到在其基类列表中列出该接口的类。仅拥有正确的函数是不够的。

```csharp
using System;

interface IHelper
{
    void HelpMeNow();
}

public class Base: IHelper
{
    public void HelpMeNow()
    {
       Console.WriteLine("Base.HelpMeNow()");
    }
}

    // 没有实现 IHelper，尽管它具有正确的形式。
public class Derived: Base
{
    public new void HelpMeNow()
    {
       Console.WriteLine("Derived.HelpMeNow()");
    }
}

class Test
{
    public static void Main()
    {
       Derived der = new Derived();
       der.HelpMeNow();
       IHelper helper = (IHelper) der;
       helper.HelpMeNow();
    }
}
```

此代码输出如下：

```
Derived.HelpMeNow()
Base.HelpMeNow()
```

当通过接口调用时，它不会调用 `Derived` 版本的 `HelpMeNow()`，即使 `Derived` 确实有一个形式正确的函数，因为 `Derived` 没有实现该接口。

## 设计指南

接口和抽象类具有相似的行为，可以在相似的情况下使用。然而，由于它们的工作方式不同，接口在某些情况下更有意义，而抽象类在另一些情况下更有意义。以下是一些指南，用于确定某个功能应表示为接口还是抽象类。

首先要检查的是，是否可以使用“is-a”关系来正确表达该对象。换句话说，该功能是什么类型的对象，派生类是否是该对象的实例？

另一种看待这个问题的方法是列出哪些类型的对象会想要使用此功能。如果该功能在一系列彼此不相关的不同对象中都有用，那么接口是合适的选择。

![image](img/sq.jpg)

> **注意**
> 由于在 .NET 运行时世界中只能有一个基类，因此这个决定非常重要。如果需要基类，而用户已经有一个基类却无法使用该功能，他们会非常失望。

使用接口时，请记住接口不支持版本控制。如果在用户已经开始使用接口后向接口添加函数，他们的代码将在运行时中断，并且他们的类在做出适当的修改之前将无法正确实现该接口。

## 多重实现

与对象继承不同，一个类可以实现多个接口。

```csharp
interface IFoo
{
    void ExecuteFoo();
}

interface IBar
{
    void ExecuteBar();
}

class Tester: IFoo, IBar
{
    public void ExecuteFoo() {}
    public void ExecuteBar() {}
}
```

如果接口中的函数之间没有名称冲突，这可以正常工作。但如果示例稍有不同，就可能出现问题。

```csharp
// 错误
interface IFoo
{
    void Execute();
}

interface IBar
{
    void Execute();
}

class Tester: IFoo, IBar
{
       // 实现 IFoo 还是 IBar？
    public void Execute() {}
}
```

`Tester.Execute()` 实现的是 `IFoo.Execute()` 还是 `IBar.Execute()`？

在此示例中，`IFoo.Execute()` 和 `IBar.Execute()` 由同一个函数实现。如果它们应该是分开的，可以更改其中一个成员名称，但在大多数情况下这不是一个很好的解决方案。

更严重的是，如果 `IFoo` 和 `IBar` 来自不同的公司，则无法更改它们。

.NET 运行时和 C# 支持一种称为*显式接口实现*的技术，该技术允许函数指定它正在实现哪个接口成员。

## 显式接口实现

为了指定成员函数正在实现哪个接口，需要在成员函数名称前加上接口名称来限定它。

以下是前面的示例，修改为使用显式接口实现：

```csharp
using System;

interface IFoo
{
    void Execute();
}

interface IBar
{
    void Execute();
}

class Tester: IFoo, IBar
{
    void IFoo.Execute()
    {
       // ...
    }
}
```

# C# 接口实现与高级用法

## 显式接口实现与方法调用

考虑以下代码片段，它展示了如何调用显式实现的接口方法：

```csharp
Console.WriteLine("IFoo.Execute implementation");

}

void IBar.Execute()

{

   Console.WriteLine("IBar.Execute implementation");

}

}

class Test

{

    public static void Main()

    {

       Tester tester = new Tester();

       IFoo iFoo = (IFoo) tester;

       iFoo.Execute();

       IBar iBar = (IBar) tester;

       iBar.Execute();

    }

}
```

这将输出以下内容：

```
IFoo.Execute implementation

IBar.Execute implementation
```

这是预期的结果。但下面的测试类会做什么呢？

```csharp
// error

using System;

interface IFoo

{

    void Execute();

}

interface IBar

{

    void Execute();

}

class Tester: IFoo, IBar

{

    void IFoo.Execute()

    {

       Console.WriteLine("IFoo.Execute implementation");

    }

    void IBar.Execute()

    {

       Console.WriteLine("IBar.Execute implementation");

    }

}

class Test

{

    public static void Main()

    {

       Tester tester = new Tester();

       tester.Execute();

    }

}
```

是调用了 `IFoo.Execute()`，还是调用了 `IBar.Execute()`？

答案是两者都没有被调用。在 `Tester` 类中，`IFoo.Execute()` 和 `IBar.Execute()` 的实现没有访问修饰符，因此这些函数是私有的，无法被调用。

在这种情况下，这种行为并非因为函数未使用 `public` 修饰符；而是因为显式接口实现禁止使用访问修饰符，这样访问接口的唯一方式就是将对象强制转换为相应的接口。

若要公开其中一个函数，需要向 `Tester` 添加一个转发函数。

```csharp
using System;

interface IFoo

{

    void Execute();

}

interface IBar

{

    void Execute();

}

class Tester: IFoo, IBar

{

    void IFoo.Execute()

    {

       Console.WriteLine("IFoo.Execute implementation");

    }

    void IBar.Execute()

    {

       Console.WriteLine("IBar.Execute implementation");

    }

    public void Execute()

    {

       ((IFoo) this).Execute();

    }

}

class Test

{

    public static void Main()

    {

       Tester tester = new Tester();

       tester.Execute();

    }

}
```

现在，在 `Tester` 实例上调用 `Execute()` 函数将转发到 `Tester.IFoo.Execute()`。这种隐藏机制还可用于其他目的，详见下一节。

## 实现隐藏

在某些情况下，向类的用户隐藏接口的实现是合理的，要么是因为它通常没有用处，要么只是为了减少成员杂乱。这样做可以使对象更易于使用。以下是一个示例：

```csharp
using System;

class DrawingSurface

{

}

interface IRenderIcon

{

    void DrawIcon(DrawingSurface surface, int x, int y);

    void DragIcon(DrawingSurface surface, int x, int y, int x2, int y2);

    void ResizeIcon(DrawingSurface surface, int xsize, int ysize);

}

class Employee: IRenderIcon

{

    public Employee(int id, string name)

    {

       m_id = id;

       m_name = name;

    }

    void IRenderIcon.DrawIcon(DrawingSurface surface, int x, int y)

    {

    }

    void IRenderIcon.DragIcon(DrawingSurface surface, int x, int y,

                                                  int x2, int y2)

    {

    }

    void IRenderIcon.ResizeIcon(DrawingSurface surface, int xsize, int ysize)

    {

    }

    int m_id;

    string m_name;

}
```

如果接口是正常实现的，那么 `DrawIcon()`、`DragIcon()` 和 `ResizeIcon()` 成员函数将作为 `Employee` 类公共接口的一部分可见，这可能会分散该类用户的注意力。通过显式实现，它们仅通过 `IRenderIcon` 接口可见，从而使 `Employee` 类更加简洁。

![image](img/sq.jpg) **提示** 问问自己，接口的实现是否是该类存在的主要原因。如果不是主要原因，请显式实现接口。

## 基于接口的接口

接口也可以组合起来形成新的接口。可以将 `ISortable` 和 `ISerializable` 接口组合起来，并添加新的接口成员。

```csharp
using System.Runtime.Serialization;

using System;

interface IComparableSerializable : IComparable, ISerializable

{

    string GetStatusString();

}
```

一个实现 `IComparableSerializable` 的类需要实现 `IComparable` 中的所有成员、`ISerializable` 中的所有成员，以及 `IComparableSerializable` 中引入的 `GetStatusString()` 函数。

## 接口与结构体

与类一样，结构体也可以实现接口。以下是一个简短示例：

```csharp
using System;

struct Number: IComparable

{

    int m_value;

    public Number(int value)

    {

       m_value = value;

    }

    public int CompareTo(object object2)

    {

       Number number2 = (Number) object2;

       if (m_value < number2.m_value)

       {

            return(−1);

       }

       else if (m_value > number2.m_value)

       {

            return(1);

       }

       else

       {

            return(0);

       }

    }

}

class Test

{

    public static void Main()

    {

       Number x = new Number(33);

       Number y = new Number(34);

       IComparable Ic = (IComparable) x;
```

# 第 10 章

![image](img/frontdot.jpg)

## 版本控制与别名

软件项目很少以永不修订的单一版本代码存在，除非该软件从未面世。在大多数情况下，软件库的作者会想要更改一些内容，而客户端需要适应这些更改。

处理此类问题被称为版本控制，这是软件开发中较难处理的事情之一。它之所以困难，原因之一是需要一定的规划和远见；必须确定可能发生变化的领域，并且必须修改设计以允许变更。

版本控制困难的另一个原因是，大多数执行环境无法为程序员提供太多帮助。例如，在 C++ 中，编译后的代码内部嵌入了所有类的大小和布局信息。即使小心谨慎，也只能对类进行某些修订而无需强制所有用户重新编译，但限制相当严格。当兼容性被破坏时，所有用户都需要重新编译才能使用新版本。这可能还不算太糟，但安装新版本的库可能会导致使用旧版本库的其他应用程序停止运行。

虽然仍然可能编写出存在版本控制问题的代码，但 .NET 通过将类和成员在内存中的物理布局推迟到 JIT 编译时，使版本控制变得更加容易。.NET 不提供物理布局数据，而是提供元数据，允许以适合特定进程架构的方式布局和访问类型。

![image](img/sq.jpg) **注意**  当程序集被替换而无需重新编译使用它们的源代码时（例如，供应商发布安全更新时），版本控制最为重要。

### 版本控制示例

以下代码展示了一个简单的版本控制场景，并解释了为什么 C# 有 `new` 和 `override` 关键字。该程序使用了一个名为 `Control` 的类，该类由另一家公司提供。

```
public class Control
{
}

public class MyControl: Control
{
}
```

在实现 `MyControl` 的过程中，新增了虚函数 `Foo()`。

```
public class Control
{
}

public class MyControl: Control
{
    public virtual void Foo() {}
}
```

这原本运行良好，直到从 `Control` 对象的供应商那里收到了升级通知。新库在 `Control` 对象上包含了一个虚函数 `Foo()`。

```
public class Control
{
    // 新添加的虚函数
    public virtual void Foo() {}
}

public class MyControl: Control
{
    public virtual void Foo() {}
}
```

`Control` 使用 `Foo()` 作为函数名纯属巧合。在 C++ 世界中，编译器会假定 `MyControl` 中的 `Foo()` 版本执行了 `Control` 中 `Foo()` 的虚重写应有的行为，并会盲目地调用 `MyControl` 中的版本。这很糟糕。

在 Java 世界中，这种情况也会发生，但情况可能更糟；如果虚函数没有相同的返回类型，类加载器会将 `MyControl` 中的 `Foo()` 视为对 `Control` 中 `Foo()` 的无效重写，并且该类将在运行时加载失败。

在 C# 和 .NET 运行时中，使用 `virtual` 定义的函数始终被视为虚分发的根。如果一个函数被引入基类，且该函数可能被视为现有函数的基类虚函数，则运行时行为保持不变。然而，当下次编译该类时，编译器会生成一个警告，要求程序员指定其版本控制意图。回到示例，为了保持不将该函数视为重写的默认行为，需要在函数前添加 `new` 修饰符。

```
class Control
{
    public virtual void Foo() {}
}

class MyControl: Control
{
       // 不是重写
    public new virtual void Foo() {}
}
```

`new` 的存在会抑制该警告。

另一方面，如果派生版本是对基类中函数的重写，则使用 `override` 修饰符。

```
class Control
{
    public virtual void Foo() {}
}

class MyControl: Control
{
       // 对 Control.Foo() 的重写
    public override void Foo() {}
}
```

这告诉编译器该函数确实是重写。

![image](img/sq.jpg) **注意**  此时，你可能会想：“我只需在所有虚函数上加上 `new`，就再也不用处理这种情况了。”然而，这样做会降低 `new` 注解对阅读代码的人的价值。如果仅在必要时使用 `new`，读者可以找到基类并理解哪些函数没有被重写。如果不加区分地使用 `new`，用户每次都必须查阅基类才能判断 `new` 是否有意义。

### 版本控制编码

C# 语言在编写易于版本控制的代码方面提供了一些帮助。以下是两个示例：

*   方法默认不是虚的。这有助于将版本控制约束在类设计者意图的范围内，并防止“杂散虚函数”限制类未来的更改。
*   C# 的查找规则旨在辅助版本控制。向基类添加一个具有更具体重载（即与参数匹配更好的重载）的新函数，不会阻止派生类中较不具体的函数被调用，¹ 因此对基类的更改不会破坏现有行为。

语言能做的只有这么多。这就是为什么在进行类设计时要牢记版本控制。一个需要权衡版本控制的特定领域是类和接口之间的选择。

类与接口的选择应该相当直接。类仅适用于“is-a”关系（其中派生类确实是基类的一个实例），而接口适用于所有其他情况。然而，如果选择了接口，良好的设计就变得更加重要，因为接口根本不能进行版本控制；当一个类实现一个接口时，它需要精确地实现该接口，而稍后添加另一个方法将意味着那些认为自己实现了该接口的类将不再实现它。

### 类型别名

有时你最终会在同一个程序中使用两个同名的类。考虑以下两个类：

```
namespace MyCompany.HumanResources.Application.DataModel
{
    class Employee
    {
       public string Name { get; set; }
    }
}

namespace MyCompany.Computer.Network.Model.Classes
{
    class Employee
    {
       public string Name { get; set; }
    }
}
```

我需要编写一个方法，将第一个类类型的 `Employee` 实例转换为第二个类类型的 `Employee` 实例。以下是第一次尝试：

```
public MyCompany.Computer.Network.Model.Classes.Employee
    CopyEmployeeData(
       MyCompany.HumanResources.Application.DataModel.Employee hrEmployee)
{
    MyCompany.Computer.Network.Model.Classes.Employee networkEmployee =
         new MyCompany.Computer.Network.Model.Classes.Employee();
    networkEmployee.Name = hrEmployee.Name;
    return networkEmployee;
}
```

这真的很糟糕。我需要一种方法来赋予不同的名称，以便编译器能在特定情况下区分我指的是哪个 `Employee`。

```
using NetworkEmployee = MyCompany.Computer.Network.Model.Classes.Employee;
using HREmployee = MyCompany.HumanResources.Application.DataModel.Employee;

public NetworkEmployee CopyEmployeeData(HREmployee hrEmployee)
{
    NetworkEmployee networkEmployee = new NetworkEmployee();
    networkEmployee.Name = hrEmployee.Name;
    return networkEmployee;
}
```

# 外部程序集别名

有时情况比之前更糟；不仅两个类同名，而且它们位于同一个命名空间中。如果两个团队发布了相同的类，源文件可能相同，但如果它们位于不同的程序集中，编译器和运行时会将其视为不同的类型。¹

类型别名在这里无济于事，因为这两个类的完整名称（即命名空间 + 类名）是相同的。需要一种在程序集级别为它们赋予不同名称的方法。这可以通过在命令行中使用`/reference`限定符的别名形式，或在 Visual Studio 中设置引用的别名属性来实现，如图 10-1 所示。

```
csc /reference:HR = HRDataModel.dll /reference:Network = NetworkDataModel ...
```

![9781430245933_Fig10-01.jpg](img/9781430245933_Fig10-01.jpg)
图 10-1. 在 Visual Studio 项目属性中定义别名

要在代码中使用这些别名，首先必须定义它们。

```csharp
extern alias HR;
extern alias Network;
using NetworkEmployee = Network::MyCompany.DataModel.Employee;
using HREmployee = HR::MyCompany.DataModel.Employee;
```

然后就可以像之前一样在代码中使用它们了。

¹ 参见第 6 章中的此类示例。
² 换句话说，类型具有程序集标识。

# 第 11 章 语句与执行流

![image](img/frontdot.jpg)

以下各节详细介绍了 C# 语言中可用的不同语句。

## 选择语句

选择语句用于根据表达式的值执行操作。

### If

C# 中的 `if` 语句要求 `if` 语句内的条件计算结果为 `bool` 类型的表达式。换句话说，以下代码是非法的：³

```csharp
// 错误
using System;

class Test
{
    public static void Main()
    {
       int value = 0;
       if (value)       // 无效
       {
            System.Console.WriteLine("true");
       }
       if (value == 0)    // 必须使用此写法
       {
            System.Console.WriteLine("true");
       }
    }
}
```

### Switch

`switch` 语句历来容易出错；在 `case` 末尾不小心遗漏 `break` 语句，或者更常见的是，在阅读代码时未能注意到存在贯穿（fall-through）情况，都太容易发生了。

C# 通过要求在每一个 `case` 代码块末尾添加一个控制流语句（例如 `break`、`goto` 或另一个 `case` 标签）来消除这种可能性。

```csharp
using System;

class Test
{
    public void Process(int i)
    {
       switch (i)
       {
            case 1:
            case 2:
                // 此处代码同时处理 1 和 2 的情况
                Console.WriteLine("Low Number");
                break;
            case 3:
                Console.WriteLine("3");
                goto case 4;
            case 4:
                Console.WriteLine("Middle Number");
                break;
            default:
                Console.WriteLine("Default Number");
                break;
       }
    }
}
```

C# 还允许将 `switch` 语句与字符串变量一起使用。

```csharp
using System;

class Test
{
    public void Process(string htmlTag)
    {
       switch (htmlTag)
       {
            case "P":
                Console.WriteLine("Paragraph start");
                break;
            case "DIV":
                Console.WriteLine("Division");
                break;
            case "FORM":
                Console.WriteLine("Form Tag");
                break;
            default:
                Console.WriteLine("Unrecognized tag");
                break;
       }
    }
}
```

使用 `switch` 语句不仅比使用一系列 `if` 语句更易于编写，而且效率也更高，因为编译器会使用高效的算法来执行比较。

对于 `switch` 中条目数量较少⁴的情况，编译器会使用 .NET 运行时中一项名为*字符串留用（string interning）*的功能。运行时维护一个所有常量字符串的内部表，这样同一个程序中该字符串的所有出现都会指向同一个对象。在 `switch` 中，编译器会在运行时表中查找该 switch 字符串。如果找不到，则该字符串不可能是任何 `case` 的值，因此会调用 `default` 分支。如果找到了，则会对留用的 case 字符串进行顺序搜索以找到匹配项。

对于 `case` 中条目数量较多的情况，编译器会生成一个哈希函数和哈希表，并使用哈希表来高效地查找字符串。⁵

## 迭代语句

迭代语句通常被称为*循环语句*，用于在特定条件为真时重复执行操作。

### While

`while` 循环的功能符合预期：当条件为真时，循环体被执行。与 `if` 语句类似，`while` 需要一个布尔条件。

```csharp
using System;

class Test
{
    public static void Main()
    {
       int n = 0;
       while (n < 10)
       {
            Console.WriteLine("Number is {0}", n);
            n++;
       }
    }
}
```

可以使用 `break` 语句退出 `while` 循环，使用 `continue` 语句跳过当前迭代中 `while` 代码块剩余部分（直接跳到右花括号处），然后继续下一次迭代。

```csharp
using System;

class Test
{
    public static void Main()
    {
       int n = 0;
       while (n < 10)
       {
            if (n == 3)
            {
                n++;
                continue; // 不打印 3
            }
            if (n == 8)
            {
                break;
            }
            Console.WriteLine("Number is {0}", n);
            n++;
       }
    }
}
```

这段代码将生成以下输出：

```
Number is 0
Number is 1
Number is 2
Number is 4
Number is 5
Number is 6
Number is 7
```

### Do

`do` 循环的功能与 `while` 循环类似，区别在于条件是在循环结束时而非开始时进行判断。

```csharp
using System;

class Test
{
    public static void Main()
    {
       int n = 0;
       do
       {
            Console.WriteLine("Number is {0}", n);
            n++;
       } while (n < 10);
    }
}
```

³ 这是来自 C/C++/Java 等其他语言的常见错误。
⁴ 通常是 4 或更少。
⁵ 实际的选择会更复杂，但这是一个高层次的描述。

# C# 循环与语句

## while 循环

```csharp
       } while (n < 10);

    }

}
```

与 `while` 循环一样，可以使用 `break` 和 `continue` 语句来控制循环中的执行流程。

## For

`for` 循环用于对多个值进行迭代。循环变量可以作为 `for` 语句的一部分进行声明。

```csharp
using System;

class Test
{
    public static void Main()
    {
       for (int n = 0; n < 10; n++)
       {
            Console.WriteLine("Number is {0}", n);
       }
    }
}
```

在 `for` 循环中，循环变量的作用域是紧随 `for` 之后的语句或语句块的作用域。在循环结构外部无法访问该变量。

```csharp
// 错误
using System;

class Test
{
    public static void Main()
    {
       for (int n = 0; n < 10; n++)
       {
            if (n == 8)
            {
                break;
            }
            Console.WriteLine("Number is {0}", n);
       }
            // 错误；n 超出作用域
       Console.WriteLine("Last Number is {0}", n);
    }
}
```

与 `while` 循环一样，可以使用 `break` 和 `continue` 语句来控制循环中的执行流程。

## Foreach

这是一种非常常见的循环惯用法：

```csharp
using System;
using System.Collections.Generic;

class MyObject
{
}

class Test
{
    public static void Process(List<MyObject> items)
    {
       for (int nIndex = 0; nIndex < items.Count; nIndex++)
       {
            MyObject current = items[nIndex];
            Console.WriteLine("Item: {0}", current);
       }
    }
}
```

这种方法运行良好，但它要求程序员确保 `for` 语句中的数组与索引操作中使用的数组相匹配。如果它们不匹配，有时很难追踪到错误。此外，它还需要声明一个单独的索引变量，该变量可能会被意外地用于其他地方。

而且，这种写法代码量也很大。

某些语言⁴提供了不同的结构来处理这个问题，C# 也提供了这样的结构。前面的示例可以重写如下：

```csharp
using System;
using System.Collections.Generic;

class MyObject
{
}

class Test
{
    public static void Process(List<MyObject> items)
    {
       foreach (MyObject current in items)
       {
            Console.WriteLine("Item: {0}", current);
       }
    }
}
```

`foreach` 适用于任何实现了适当接口的对象。例如，它可以用于遍历哈希表的键。

```csharp
using System;
using System.Collections;

class Test
{
    public static void Main()
    {
       Hashtable hash = new Hashtable();
       hash.Add("Fred", "Flintstone");
       hash.Add("Barney", "Rubble");
       hash.Add("Mr.", "Slate");
       hash.Add("Wilma", "Flintstone");
       hash.Add("Betty", "Rubble");

       foreach (string firstName in hash.Keys)
       {
            Console.WriteLine("{0} {1}", firstName, hash[firstName]);
       }
    }
}
```

用户定义的对象也可以实现为能够使用 `foreach` 进行迭代；更多信息请参见第 20 章中的“索引器与 Foreach”部分。

在 `foreach` 循环中不能做的一件事是更改容器的内容。换句话说，在前面的示例中，`firstName` 变量不能被修改。如果容器支持索引，则可以通过该途径更改内容，不过许多支持 `foreach` 使用的容器并不提供索引。另一个需要注意的事项是确保在 `foreach` 期间容器不被修改；在这种情况下，行为是未定义的。⁵

与其他循环结构一样，`break` 和 `continue` 也可与 `foreach` 语句一起使用。

## 跳转语句

跳转语句的作用正如其名——从一个语句跳转到另一个语句。

### Break

`break` 语句用于跳出当前迭代或 `switch` 语句，并在该语句之后继续执行。

### Continue

`continue` 语句会跳过当前迭代语句中所有后续行，然后继续执行该迭代语句。

### Goto

`goto` 语句可用于直接跳转到某个标签。由于普遍认为使用 `goto` 语句是有害的，⁶ C# 禁止了其最恶劣的滥用行为。例如，`goto` 不能用于跳入一个语句块。唯一推荐使用 `goto` 的地方是 `switch` 语句，或者用于将控制权转移到嵌套循环外部，⁷ 尽管它也可以在其他地方使用。

### Return

`return` 语句用于返回到调用函数，并可选择性地返回一个值。

## 其他语句

以下语句将在其他章节中介绍。

### lock

`lock` 语句用于提供对线程的独占访问。请参见第 35 章中关于线程的章节。

### using

`using` 语句有两种用法。第一种用于指定命名空间，这在第 2 章中介绍。第二种用法是确保在代码块结束时调用 `Dispose()`，这在第 7 章中有详细说明。

### try、catch 和 finally

`try`、`catch` 和 `finally` 语句用于控制异常处理，在第 3 章中介绍。

### checked 和 unchecked

`checked` 和 `unchecked` 语句用于控制在转换或表达式溢出时是否抛出异常，在第 13 章中介绍。

### yield

`yield` 语句用于实现迭代器，在第 19 章中介绍。

---

¹ 在 C 和 C++ 中，可能会意外写出 `if (x = 1)`，这是一个赋值语句而非条件判断，因此结果始终为真。C# 的行为消除了这个问题。

² 实际数量取决于每种方法的性能权衡。

³ 如果你不熟悉哈希，建议查阅 `System.Collections.HashTable` 类或一本好的算法书籍。

⁴ 根据你的语言背景，这可能是 Perl 或 Visual Basic。

⁵ 建议在这种情况下让容器抛出异常，尽管检测该条件可能代价较高。

⁶ 参见 Edsger W. Dijkstra 的《“GO TO 语句有害论”》。

⁷ 在过去的几年里，我编写了大量 C# 代码，但从未想过要使用 `goto`。

---

# 第 12 章 变量作用域与明确赋值

![image](img/frontdot.jpg)

在 C# 中，局部变量必须被赋予名称，以便在整个方法中唯一标识所有变量。请考虑以下代码：

```csharp
using System;

class MyObject
{
    public MyObject(int x)
    {
       x = x;
    }
    int x;
}
```

由于编译器在查找成员变量之前会先查找参数，因此此示例中的构造函数并未执行任何有用操作；它只是将参数 `x` 的值复制给了参数 `x`。¹ 你可以通过在要引用成员变量的名称前添加 `this.` 来修复此问题。²

```csharp
using System;

class MyObject
{
    public MyObject(int x)
    {
       this.x = x;
    }
    int x;
}
```

# 明确赋值

在以下情况中，`for` 循环内部的 `x` 含义不明确，并且无法使其含义清晰。因此，这是一个错误。

```csharp
// 错误
using System;

class MyObject
{
    public void Process()
    {
       int x = 12;
       for (int y = 1; y < 10; y++)
       {
            int x = 14;
                // 我们指的是哪个 x？
            Console.WriteLine("x = {0}", x);
       }
    }
}
```

C# 设置此限制是为了提高代码的可读性和可维护性。可以在不同的作用域中多次使用同一个变量。

```csharp
using System;

class MyObject
{
    public void Process()
    {
       for (int y = 1; y < 10; y++)
       {
            int x = 14;
            Console.WriteLine("x = {0}", x);
       }

       for (int y = 1; y < 10; y++)
       {
            int x = 21;
            Console.WriteLine("x = {0}", x);
       }
    }
}
```

这是允许的，因为不存在歧义；始终清楚正在使用的是哪个 `x`。

## 明确赋值

明确赋值规则防止观察到未赋值变量的值。假设编写了以下代码：

```csharp
// 错误
using System;

class Test
{
    public static void Main()
    {
       int n;
       Console.WriteLine("Value of n is {0}", n);
    }
}
```

编译此代码时，编译器将报告错误，因为变量 `n` 的值在初始化之前就被使用了。

类似地，在类变量初始化之前，不能对其进行操作。

```csharp
// 错误
using System;

class MyClass
{
    public MyClass(int value)
    {
       m_value = value;
    }

    public int Calculate()
    {
       return m_value * 10;
    }

    public int m_value;
}

class Test
{
    public static void Main()
    {
       MyClass mine;
       Console.WriteLine("{0}", mine.m_value);       // 错误
       Console.WriteLine("{0}", mine.Calculate());    // 错误

       mine = new MyClass(12);
       Console.WriteLine("{0}", mine.m_value);       // 现在没问题了...
    }
}
```

在考虑明确赋值时，结构体的工作方式略有不同。运行时始终会确保它们被清零，但编译器仍会检查以确保它们在使用前已被初始化为某个值。

结构体通过调用构造函数或在使用前设置实例的所有成员来进行初始化。

```csharp
using System;

struct Complex
{
    public Complex(float real, float imaginary)
    {
       m_real = real;
       m_imaginary = imaginary;
    }

    public override string ToString()
    {
       return String.Format("({0}, {1})", m_real, m_imaginary);
    }

    public float m_real;
    public float m_imaginary;
}

class Test
{
    public static void Main()
    {
       Complex myNumber1;
       Complex myNumber2;
       Complex myNumber3;

       myNumber1 = new Complex();
       Console.WriteLine("Number 1: {0}", myNumber1);

       myNumber2 = new Complex(5.0F, 4.0F);
       Console.WriteLine("Number 2: {0}", myNumber2);

       myNumber3.m_real = 1.5F;
       myNumber3.m_imaginary = 15F;
       Console.WriteLine("Number 3: {0}", myNumber3);
    }
}
```

在第一部分中，`myNumber1` 通过调用 `new` 进行初始化。请记住，对于结构体，没有默认构造函数，因此此调用不执行任何操作；它仅具有将实例标记为已初始化的副作用。

在第二部分中，`myNumber2` 通过正常调用构造函数进行初始化。

在第三部分中，`myNumber3` 通过为实例的所有成员赋值来进行初始化。显然，这仅在成员可访问的情况下才能完成。

## 明确赋值与类成员

C# 不要求类成员在使用前进行明确赋值。请考虑以下代码：

```csharp
class AlwaysNullName
{
    string m_name;

    string GetName()
    {
       return m_name;
    }
}
```

当调用 `GetName()` 时，`m_name` 的值将为 `null`。在这种情况下，编译器会提供一条有用的警告，但还有其他情况它无法检测到。

## 明确赋值与数组

数组在确定性赋值方面的行为略有不同。对于引用类型和值类型（类与结构体）的数组，即使某个元素尚未用值初始化，也*可以*访问该元素。

例如，假设有一个 `Complex` 类型的数组。

```csharp
using System;

struct Complex
{
    public Complex(float real, float imaginary)
    {
       m_real = real;
       m_imaginary = imaginary;
    }

    public override string ToString()
    {
       return(String.Format("({0}, {1})", m_real, m_imaginary));
    }

    public float m_real;
    public float m_imaginary;
}

class Test
{
    public static void Main()
    {
       Complex[] arr = new Complex[10];
       Console.WriteLine("Element 5: {0}", arr[5]);       // 合法
    }
}
```

由于可能对数组执行的操作（例如 `Reverse()`），编译器无法在所有情况下跟踪确定性赋值，这可能导致虚假错误。因此，它不会尝试这样做。

¹ C# 编译器会标记此情况，并询问您是否想要执行其他操作。
² 我个人倾向于不为成员变量使用不同的名称，以免造成混淆。

# 第 13 章

![image](img/frontdot.jpg)

## 运算符与表达式

C# 的表达式语法与 C/C++ 的表达式语法非常相似。

### 运算符优先级

当表达式包含多个运算符时，运算符的优先级控制表达式各元素的计算顺序。可以通过使用括号对元素进行分组来更改默认优先级。

```csharp
int value1 = 1 + 2 * 3;        // 1 + (2 * 3) = 7
int value2 = (1 + 2) * 3;      // (1 + 2) * 3 = 9
```

在 C# 中，所有二元运算符都是左结合的，这意味着操作从左到右执行，但赋值运算符和条件运算符（`?:`）除外，它们是从右到左执行的。

## 表 13-1. 按优先级顺序排列的运算符

| 类别 | 运算符 |
| --- | --- |
| 基本 | `(x) x.y f(x) a[x] x++ x-- new typeof sizeof checked unchecked default delegate` |
| 一元 | `+ - ! ∼ ++x --x (T)x` |
| 乘法 | `* / %` |
| 加法 | `+ -` |
| 移位 | `<< >>` |
| 关系 | `< > <= >= is as` |
| 相等 | `== !=` |
| 逻辑与 | `&` |
| 逻辑异或 | `^` |
| 逻辑或 | `&#124;` |
| 条件与 | `&&` |
| 条件或 | `&#124;&#124;` |
| 空合并 | `??` |
| 条件 | `?:` |
| 赋值 | `= *= /= %= += -= <<= >>= &= ^= &#124;=` |
| 匿名函数/lambda | `(T x) => y` |

## 内置运算符

对于 C# 中的数值运算，`int`、`uint`、`long`、`ulong`、`float`、`double` 和 `decimal` 类型通常都有内置运算符。由于其他类型没有内置运算符，因此表达式必须先转换为存在运算符的类型之一，然后才能执行操作。

理解这一点的一个好方法是，考虑一个运算符（此处以 `+` 为例）¹ 具有以下内置重载：

```
int operator +(int x, int y);
uint operator +(uint x, uint y);
long operator +(long x, long y);
ulong operator +(ulong x, ulong y);
float operator +(float x, float y);
double operator +(double x, double y);
```

请注意，这些操作都接受两个相同类型的参数并返回该类型。为了让编译器执行加法，它只能使用这些函数之一。这意味着，较小的类型（例如两个 `short` 值）在不转换为 `int` 的情况下无法相加，并且此类操作将返回一个 `int`。

结果是，当使用可以隐式转换为 `int` 的数值类型（那些“小于”`int` 的类型）执行操作时，必须进行强制转换才能将结果存储到较小的类型中。²

```
// 错误
class Test
{
    public static void Main()
    {
       short s1 = 15;
       short s2 = 16;
       short ssum = (short) (s1 + s2);   // 需要强制转换

       int i1 = 15;
       int i2 = 16;
       int isum = i1 + i2;               // 无需强制转换
    }
}
```

## 用户定义的运算符

可以为类或结构体声明用户定义的运算符，它们的工作方式与内置运算符相同。换句话说，可以在类或结构体上定义 `+` 运算符，以便像 `a + b` 这样的表达式是有效的。在以下各节中，可重载的运算符会用下标“over”标记。更多信息请参见第 26 章。

## 数值提升

当变量从较小的类型（例如 2 字节的 `short` 整数）转换为较大的类型（例如 4 字节的 `int` 整数）时，就会发生数值提升。有关数值提升规则的详细信息，请参见第 15 章。

## 算术运算符

以下各节总结了可在 C# 中执行的算术运算。浮点类型遵循非常具体的规则。³ 有关完整详细信息，请参阅 CLR。如果在已检查的上下文中执行，非浮点类型的算术表达式可能会引发异常。

### 一元加号 (+)

对于一元加号，结果就是操作数的值。

### 一元减号 (−)

一元减号仅适用于存在有效负数表示的类型，它返回零减去操作数的值。

### 按位求补 (∼)

`∼` 运算符用于返回值的按位补码。

### 加法 (+)

在 C# 中，`+` 符号既用于加法，也用于字符串连接。

**数值加法**

两个操作数相加。

**字符串连接**

字符串连接可以在两个字符串之间，或者在一个字符串与一个 `object` 类型的操作数之间进行。⁴ 如果任一操作数为 null，则用空字符串替换该操作数。

非 `string` 类型的操作数将通过调用对象上的虚拟 `ToString()` 方法自动转换为字符串。

### 减法 (−)

从第一个操作数中减去第二个操作数。如果在已检查的上下文中计算表达式，并且差值超出结果类型的范围，则会引发 `OverflowException`。

### 乘法 (*)

两个操作数相乘。如果在已检查的上下文中计算表达式，并且结果超出结果类型的范围，则会引发 `OverflowException`。

### 除法 (/)

第一个操作数除以第二个操作数。如果第二个操作数为零，则会引发 `DivideByZero` 异常。

### 取余 (%)

结果 `x % y` 使用整数运算计算为 `x – (x / y) * y`。如果 `y` 为零，则会引发 `DivideByZero` 异常。

### 移位 (<< 和 >>)

对于左移，高位被丢弃，低位空位设置为零。

对于 `uint` 或 `ulong` 的右移，低位被丢弃，高位空位设置为零。

对于 `int` 或 `long` 的右移，低位被丢弃；如果 `x` 为非负数，则高位空位设置为零；如果 `x` 为负数，则设置为 1。

### 递增和递减 (++ 和 --)

递增运算符将变量的值增加 1，递减运算符将变量的值减少 1。⁵

递增和递减既可以用作前缀运算符（在读取变量之前修改变量），也可以用作后缀运算符（在修改变量之前返回值）。

示例如下：

```
int k = 5;
int value = k++;    // value 为 5
value = −-k;    // value 仍为 5
value = ++k;    // value 为 6
```

请注意，自增和自减操作是较小类型需要强制转换规则的一个例外。当两个 `short` 类型相加并赋值给另一个 `short` 时，需要进行强制转换。

```
short s = (short) a + b;
```

而对于 `short` 类型的自增操作，则不需要这样的强制转换。⁶

```
s++;
```

## 关系运算符与逻辑运算符

关系运算符用于比较两个值，而逻辑运算符用于对值执行按位运算。

### 逻辑非 (!)

`!` 运算符用于返回布尔值的逻辑非结果。

### 关系运算符 [续]

C# 定义了以下关系运算，如表 13-2 所示。

**表 13-2. C# 关系运算符**

| 运算 | 描述 |
| --- | --- |
| `a == b` | 如果 `a` 等于 `b`，则返回 true |
| `a != b` | 如果 `a` 不等于 `b`，则返回 true |
| `a < b` | 如果 `a` 小于 `b`，则返回 true |
| `a <= b` | 如果 `a` 小于或等于 `b`，则返回 true |
| `a > b` | 如果 `a` 大于 `b`，则返回 true |
| `a >= b` | 如果 `a` 大于或等于 `b`，则返回 true |

这些运算符返回 `bool` 类型的结果。

当对两个引用类型对象进行比较时，编译器会首先查找这些对象（或其基类）上定义的用户自定义关系运算符。如果未找到适用的运算符，且关系运算为 `==` 或 `!=`，则会从 `object` 类中调用相应的关系运算符。该运算符比较的是两个操作数是否引用同一个实例，而不是它们是否具有相同的值。

对于值类型，如果 `==` 和 `!=` 运算符被重载，过程是相同的。如果它们未被重载，则值类型没有默认实现，并会生成错误。

`==` 和 `!=` 的重载版本与 `Object.Equals()` 成员密切相关。更多信息请参见第 32 章。

对于 `string` 类型，关系运算符被重载，因此 `==` 和 `!=` 比较的是字符串的值，而不是引用。

要比较两个已重载关系运算符的实例的引用，请将操作数强制转换为 `object` 类型。

```
if ((object) string1 == (object) string2) // 引用比较
```

## 逻辑运算符

C# 定义了以下逻辑运算符，如表 13-3 所示。

**表 13-3. C# 逻辑运算符**

| 运算符 | 描述 |
| --- | --- |
| `&` | 两个操作数的按位与 |
| `|` | 两个操作数的按位或 |
| `^` | 两个操作数的按位异或 |
| `&&` | 两个操作数的逻辑与 |
| `||` | 两个操作数的逻辑或 |

运算符 `&`、`|` 和 `^` 通常用于整数数据类型，但也可以应用于 `bool` 类型。

运算符 `&&` 和 `||` 与单字符版本的区别在于它们执行短路求值。在表达式
```
a && b
```
中，仅当 `a` 为 `true` 时才会计算 `b`。在表达式
```
a || b
```
中，仅当 `a` 为 `false` 时才会计算 `b`。

## 条件运算符 (?:)

条件运算符有时也称为三元或问号运算符，它基于一个布尔表达式从两个表达式中选择一个。
```
int value = (x < 10) ? 15 : 5;
```
这等价于以下代码：
```
int value;

if (x < 10)
{
    value = 15;
}
else
{
    value = 5;
}
```
![image](img/sq.jpg) **提示** 条件运算符非常适合此类示例；它能节省代码行数且更易阅读。但对于包含方法调用或计算的复杂语句要小心；使用传统的 `if/else` 语句通常会更清晰。

## 空合并运算符 (??)

空合并运算符用于为空值提供默认值。以下示例
```
string s = name ?? " <unknown> ";
```
等价于：
```
string s;

if (name != null)
{
    s = name;
}
else
{
    s = " <unknown> ";
}
```
有关可为 null 类型的更多信息，请参阅第 27 章。

## 赋值运算符

赋值运算符用于将值赋给变量。有两种形式：简单赋值和复合赋值。

### 简单赋值

在 C# 中，简单赋值使用单个等号（`=`）完成。要使赋值成功，赋值右侧的类型必须能够隐式转换为赋值左侧变量的类型。

### 复合赋值

复合赋值运算符除了执行简单赋值外，还会执行某些操作。复合运算符如下：
```
+=   -=   *=   /=   %=   &=   |=   ^=   <<=   >>=
```
复合运算符
```
x <op>= y
```
的计算方式与以下写法完全相同：
```
x = x <op> y
```
但有两个例外：
- `x` 仅计算一次，且该计算结果同时用于运算和赋值。
- 如果 `x` 包含函数调用或数组引用，则仅执行一次。

根据常规转换规则，如果 `x` 和 `y` 都是短整型，那么计算
```
x = x + 3;
```
会产生编译时错误，因为加法是在 `int` 值上执行的，而 `int` 结果不能隐式转换为 `short`。在这种情况下，由于 `short` 可以隐式转换为 `int`，因此可以编写以下代码：
```
x = 3;
```

## 类型运算符

类型运算符用于处理对象的类型，而非对象的值。

### typeof

`typeof` 运算符返回对象的类型，该类型是 `System.Type` 类的一个实例。`typeof` 运算符有助于避免为了获取 `type` 对象而创建对象实例。如果实例已存在，则可以通过在实例上调用 `GetType()` 函数来获取 `type` 对象。

一旦为某个类型获取了 `type` 对象，就可以使用反射对其进行查询，以获取有关该类型的信息。有关更多信息，请参阅第 40 章中的“深入反射”部分。

### is

`is` 运算符用于确定对象引用是否可以转换为特定类型或接口。此运算符最常见的用途是确定对象是否支持特定接口。
```
using System;

interface IAnnoy
{
    void PokeSister(string name);
}

class Brother: IAnnoy
{
    public void PokeSister(string name)
    {
       Console.WriteLine("Poking {0}", name);
    }
}

class BabyBrother
{
}

class Test
{
    public static void AnnoyHer(string sister, params object[] annoyers)
    {
       foreach (object o in annoyers)
       {
            if (o is IAnnoy)
            {
                IAnnoy annoyer = (IAnnoy) o;
                annoyer.PokeSister(sister);
            }
       }
    }

    public static void Main()
    {
       Test.AnnoyHer("Jane", new Brother(), new BabyBrother());
    }
}
```
此代码产生以下输出：
```
Poking: Jane
```
在此示例中，`Brother` 类实现了 `IAnnoy` 接口，而 `BabyBrother` 类没有。`AnnoyHer()` 函数遍历传递给它的所有对象，检查对象是否支持 `IAnnoy`，如果对象支持该接口，则调用 `PokeSister()` 函数。

### as

`as` 运算符与 `is` 运算符非常相似，但它不仅确定对象是否为特定类型或接口，还会执行到该类型的显式转换。如果对象无法转换为该类型，则运算符返回 `null`。使用 `as` 比使用 `is` 运算符更高效，因为 `as` 运算符只需检查对象的类型一次，而使用 `is` 的示例在运算符使用时检查一次类型，在执行转换时再次检查。

在前面的示例中，这段代码
```
            if (o is IAnnoy)
            {
                IAnnoy annoyer = (IAnnoy) o;
                annoyer.PokeSister(sister);
            }
```
可替换为：
```
            IAnnoy annoyer = o as IAnnoy;
            if (annoyer != null)
            {
                annoyer.PokeSister(sister);
            }
```
请注意，`as` 运算符不能用于已装箱的值类型。以下示例：
```
int value = o as int;
```
无法工作，因为无法获取值类型的 `null` 值。

## Checked 和 Unchecked 表达式

在处理表达式时，通常很难在表达式求值的性能与表达式或转换中溢出检测之间取得恰当的平衡。有些语言选择性能而无法检测溢出，另一些语言则容忍性能下降并始终检测溢出。

在 C# 中，程序员能够为特定情况选择适当的行为。这是通过使用 `checked` 和 `unchecked` 关键字来实现的。

依赖溢出检测的代码可以包装在 `checked` 块中。
```
using System;

class Test
{
    public static void Main()
    {
       checked
       {
            byte a = 55;
            byte b = 210;
            byte c = (byte) (a + b);
       }
    }
}
```
当此代码被编译和执行时，它将生成一个 `OverflowException`。

类似地，如果代码依赖截断行为，则可以将代码包装在 `unchecked` 块中。
```
using System;

class Test
{
    public static void Main()
    {
       unchecked
       {
            byte a = 55;
            byte b = 210;
            byte c = (byte) (a + b);
       }
    }
}
```

对于其余代码，可以通过 `/checked` 编译器开关来控制行为。通常，在调试版本中会启用 `/checked` 以捕获可能的问题，然后在发布版本中禁用以提高性能。

## 类型推断 (var)

C# 允许使用 `var` 而非表达式的类型来声明已初始化的方法变量。示例如下：

```csharp
int age = 33;
var height = 72;
```

`age` 和 `height` 都是 `int` 类型；在第一种情况下，类型是显式设置的，而在第二种情况下，类型是从表达式的类型推断出来的。

类型推断被添加到 C# 中，是因为无法指定匿名类型的名称，因此需要某种方式来声明此类类型的变量。类型推断常用于 Linq；更多信息请参见第 28 章。

### 最佳实践

使用 `var` 时，在其带来的表达简洁性与可能造成的歧义之间存在矛盾。我建议仅在 Linq 以及使用它可以避免重复表述相同内容的情况下使用 `var`。以下示例：

```csharp
Dictionary<string, Guid> personIds = new Dictionary<string,Guid> ();
```

将同一类型列出了两次，而此替代方案：

```csharp
var personIds = new Dictionary<string,Guid> ();
```

更短且更易于输入，并且 `personIds` 的类型仍然非常清晰。然而，在其他情况下不推荐使用 `var`。以下示例：

```csharp
var personIds = CreateIdLookup();
```

没有提供任何关于 `personIds` 类型的线索，因此代码更难理解。

¹ 字符串也有重载，但这超出了本示例的范围。

² 你可能会对此提出异议，但如果 C# 的类型系统不这样工作，你实际上不会喜欢它。然而，这与 C++ 有相当大的差异。

³ 它们符合 IEEE 754 算术标准。

⁴ 由于任何类型都可以转换为 object，这意味着任何类型都可以。

⁵ 在非安全模式下，指针的增减量是所指向对象的大小。更多详情请参见第 40 章。

⁶ 换句话说，对于小于 `int` 和 `uint` 的类型，有预定义的递增和递减函数。

## 第 14 章

![image](img/frontdot.jpg)

## 转换

在 C# 中，转换分为隐式转换和显式转换。隐式转换是那些总是成功的转换；转换可以在没有数据丢失的情况下执行。对于数值类型，这意味着目标类型可以完全表示源类型的范围。例如，`short` 可以隐式转换为 `int`，因为 `short` 的范围是 `int` 范围的子集。显式转换可能导致数据丢失，因此必须直接指定。

### 数值类型

对于数值类型，所有有符号和无符号数值类型都存在扩宽隐式转换。图 14-1 显示了转换层次结构。如果可以从源类型到目标类型沿着箭头路径，则存在从源类型到目标类型的隐式转换。例如，存在从 `sbyte` 到 `short`、从 `byte` 到 `decimal` 以及从 `ushort` 到 `long` 的隐式转换。

![9781430245933_Fig14-01.jpg](img/9781430245933_Fig14-01.jpg)

图 14-1. C# 转换层次结构

请注意，图中从源类型到目标类型所采用的路径并不表示转换是如何完成的；它仅仅表示转换可以完成。换句话说，从 `byte` 到 `long` 的转换是通过单个操作完成的，而不是通过 `ushort` 和 `uint` 进行转换。虚线表示不太优选的隐式转换路径；这将在下一节中进一步讨论。

以下代码展示了一些转换：

```csharp
class Test
{
    public static void Main()
    {
            // 全部为隐式转换
       sbyte v = 55;
       short v2 = v;
       int v3 = v2;
       long v4 = v3;
// 显式转换为“更小”的类型
       v3 = (int) v4;
       v2 = (short) v3;
       v = (sbyte) v2;
    }
}
```

### 转换与成员查找

在考虑重载成员时，编译器可能需要在多个函数之间进行选择。考虑以下情况：

```csharp
using System;

class Conv
{
    public static void Process(sbyte value)
    {
       Console.WriteLine("sbyte {0}", value);
    }

    public static void Process(short value)
    {
       Console.WriteLine("short {0}", value);
    }

    public static void Process(int value)
    {
       Console.WriteLine("int {0}", value);
    }
}

class Test
{
    public static void Main()
    {
       int value1 = 2;
       sbyte value2 = 1;
       Conv.Process(value1);
       Conv.Process(value2);
    }
}
```

上述代码产生以下输出：

```
int 2
sbyte 1
```

在第一次调用 `Process()` 时，编译器只能将 `int` 参数匹配到其中一个函数，即接受 `int` 参数的那个函数。

然而，在第二次调用中，编译器有三个版本可供选择，分别接受 `sbyte`、`short` 或 `int`。为了选择一个版本，它首先尝试精确匹配类型。在这种情况下，它可以匹配 `sbyte`，因此被调用的就是该版本。如果 `sbyte` 版本不存在，它将选择 `short` 版本，因为 `short` 可以隐式转换为 `int`。换句话说，在转换层次结构中，`short` 比 `int` “更接近” `sbyte`，因此更受青睐。

上述规则处理了许多情况，但无法处理以下情况：

```csharp
using System;

class Conv
{
    public static void Process(short value)
    {
       Console.WriteLine("short {0}", value);
    }

    public static void Process(ushort value)
    {
       Console.WriteLine("ushort {0}", value);
    }
}

class Test
{
    public static void Main()
    {
       byte value = 3;
       Conv.Process(value);
    }
}
```

这里，前面的规则不允许编译器在两个函数之间做出选择，因为 `ushort` 和 `short` 之间不存在任何方向的隐式转换。

在这种情况下，另一条规则会生效，它规定：如果存在指向有符号类型的单箭头隐式转换，那么该转换将优先于所有指向无符号类型的转换。这在图 14-1 中用虚线箭头表示；编译器会选择一条实线箭头，而不是任意数量的虚线箭头。

### 显式数值转换

显式转换——即使用强制转换语法的转换——是与隐式转换方向相反的转换。从 `short` 转换为 `long` 是隐式的，因此从 `long` 转换为 `short` 就是显式转换。

换个角度看，显式数值转换可能导致结果值与原始值不同。¹

```csharp
using System;

class Test
{
    public static void Main()
    {
       uint value1 = 312;
       byte value2 = (byte) value1;
       Console.WriteLine("Value2: {0}", value2);
    }
}
```

上述代码将产生以下输出：

```
Value2: 56
```

在转换为 `byte` 时，`uint` 的最低有效部分（值最小的部分）会被放入 `byte` 值中。在许多情况下，程序员要么知道转换会成功，要么就是依赖这种转换行为。

### Checked 转换

在其他情况下，检查转换是否成功可能很有用。这可以通过在 `checked` 上下文中执行转换来实现。

```csharp
using System;

class Test
{
    public static void Main()
    {
       checked
       {
            uint value1 = 312;
            byte value2 = (byte) value1;
            Console.WriteLine("Value2: {0}", value2);
       }
    }
}
```

# checked 和 unchecked 转换

当在`checked`上下文中执行显式数值转换时，如果源值无法放入目标数据类型，则会抛出异常。

`checked`语句会创建一个代码块，在该块中会检查转换是否成功。转换是否被检查是在编译时确定的，并且检查状态不适用于从`checked`块内部调用的函数中的代码。

检查转换是否成功确实会带来轻微的性能开销，因此可能不适用于所有软件。然而，在开发软件时，检查所有显式数值转换可能很有用。C# 编译器提供了一个`/checked`编译器选项，该选项会为所有显式数值转换生成 checked 转换。可以在开发软件时使用此选项，然后在发布软件时将其关闭以提高性能（如果需要）。

如果程序员依赖 unchecked 行为，那么启用`/checked`可能会导致问题。在这种情况下，可以使用`unchecked`语句来指示块中的任何转换都不应被检查。

有时能够为单个语句指定 checked 状态也很有用；在这种情况下，可以在表达式开头指定`checked`或`unchecked`运算符。

```csharp
using System;

class Test
{
    public static void Main()
    {
       uint value1 = 312;
       byte value2;
       value2 = unchecked((byte) value1);    // 从不检查
       value2 = (byte) value1;               // 如果使用 /checked 则检查
       value2 = checked((byte) value1);      // 始终检查
    }
}
```

在此示例中，第一个转换永远不会被检查，第二个转换如果存在`/checked`语句则会被检查，第三个转换则始终会被检查。

# 类（引用类型）的转换

涉及类的转换与涉及数值的转换类似，不同之处在于对象转换处理的是沿对象继承层次结构向上和向下的强制转换，而不是沿数值类型层次结构向上和向下的转换。

C# 还允许重载不相关类（或结构体）之间的转换。这将在第 25 章中讨论。

与数值转换一样，隐式转换是那些始终会成功的转换，而显式转换则是可能失败的转换。

## 从对象到对象的基类

对对象的引用可以隐式转换为对对象基类的引用。请注意，这并没有将对象转换为基类的类型；只是引用变成了基类类型。以下示例说明了这一点：

```csharp
using System;

public class Base
{
    public virtual void WhoAmI()
    {
       Console.WriteLine("Base");
    }
}

public class Derived: Base
{
    public override void WhoAmI()
    {
       Console.WriteLine("Derived");
    }
}

public class Test
{
    public static void Main()
    {
       Derived d = new Derived();
       Base b = d;
       b.WhoAmI();
       Derived d2 = (Derived) b;
       object o = d;
       Derived d3 = (Derived) o;
    }
}
```

此代码产生以下输出：

```
Derived
```

最初，创建了一个新的`Derived`实例，变量`d`包含对该对象的引用。然后，引用`d`被转换为对基类型`Base`的引用。然而，两个变量引用的对象仍然是`Derived`；这一点通过调用虚函数`WhoAmI()`时调用了`Derived`的版本得以证明。² 也可以将`Base`引用`b`转换回`Derived`类型的引用，或者将`Derived`引用转换为`object`引用再转换回来。

转换为基类型是隐式转换，因为派生类始终是基类的一个实例。换句话说，`Derived`与`Base`之间存在“is-a”关系。

当类之间存在“could-be”关系时，可以在它们之间编写显式转换。由于`Derived`派生自`Base`，任何对`Base`的引用实际上都可能是对`Derived`对象的`Base`引用，因此可以尝试进行转换。在运行时，将检查`Base`引用（上例中的`b`）所引用的对象的实际类型，以确定它是否真的是对`Derived`的引用。如果不是，则在转换时会抛出异常。

由于`object`是最终的基类型，任何对类的引用都可以隐式转换为对`object`的引用，而对`object`的引用可以显式转换为对任何类类型的引用。

![9781430245933_Fig14-02.jpg](img/9781430245933_Fig14-02.jpg)
图 14-2. 对同一实例的不同引用

## 从对象到对象实现的接口

接口实现在某种程度上类似于类继承。如果一个类实现了某个接口，则可以使用隐式转换将对该类实例的引用转换为该接口。这种转换是隐式的，因为在编译时就知道它是可行的。

同样，转换为接口不会改变对象的底层类型。因此，对接口的引用可以显式转换回对实现该接口的对象的引用，因为接口引用“could-be”引用了指定对象的实例。

在实践中，从接口转换回对象是一种很少使用（即使有的话）的操作。

## 从对象到对象可能实现的接口

上一节讨论的从对象引用到接口引用的隐式转换并非普遍情况。在不确定对象是否实现某个接口的情况下，接口尤其有用。以下示例实现了一个调试跟踪例程，如果可用，它会使用接口：

```csharp
using System;

interface IDebugDump
{
    string DumpObject();
}

class Simple
{
    public Simple(int value)
    {
       m_value = value;
    }
    public override string ToString()
    {
       return(m_value.ToString());
    }
    int m_value;
}

class Complicated: IDebugDump
{
    public Complicated(string name)
    {
       m_name = name;
    }
    public override string ToString()
    {
       return(m_name);
    }
    string IDebugDump.DumpObject()
    {
       return(String.Format(
            "{0}\nLatency: {1}\nRequests: {2}\nFailures: {3}\n",
            new object[] { m_name, m_latency, m_requestCount, m_failedCount} ));
    }
    string m_name;
    int m_latency = 0;
    int m_requestCount = 0;
    int m_failedCount = 0;
}

class Test
{
    public static void DoConsoleDump(params object[] arr)
    {
       foreach (object o in arr)
       {
            IDebugDump dumper = o as IDebugDump;
            if (dumper !=null)
            {
                Console.WriteLine("{0}", dumper.DumpObject());
            }
            else
            {
                Console.WriteLine("{0}", o);
            }
       }
    }
    public static void Main()
    {
       Simple s = new Simple(13);
       Complicated c = new Complicated("Tracking Test");
       DoConsoleDump(s, c);
    }
}
```

第 15 章

# 数组

C# 中的数组是引用对象；它们在堆空间上分配，而不是在栈上。数组元素的存储方式由元素类型决定；如果元素类型是引用类型（如 `string`），则数组将存储对字符串的引用。如果元素类型是值类型（如数值类型或结构类型），则元素直接存储在数组中。

数组使用以下语法声明：

```
<类型> [] 标识符;
```

数组的初始值为 `null`。使用 `new` 创建数组对象。

```
int[] store = new int[50];
string[] names = new string[50];
```

创建数组时，它最初包含数组中类型的默认值。对于 `store` 数组，每个元素都是值为 0 的 `int`。对于 `names` 数组，每个元素都是值为 `null` 的 `string` 引用。

## 数组初始化

数组可以在创建的同时进行初始化。在初始化期间，可以省略 `new int[x]`，编译器将根据初始化列表中的项数确定要分配的数组大小。

```
int[] store = {0, 1, 2, 3, 10, 12};
```

上一行等价于：

```
int[] store = new int[6] {0, 1, 2, 3, 10, 12};
```

## 多维数组和交错数组

要索引多个维度中的元素，可以使用多维数组或交错数组。

### 多维数组

多维数组具有多个维度。

```
int[,] matrix = new int[4, 2];
matrix[0, 0] = 5;
matrix[3, 1] = 10;
```

`matrix` 数组的第一个维度为 5，第二个维度为 2。可以使用以下语句初始化此数组：

```
int[,] matrix = { {1, 1}, {2, 2}, {3, 5}, {4, 5} };
```

`matrix` 数组的第一个维度为 4，第二个维度为 2。

多维数组有时被称为*矩形数组*，因为元素可以写在矩形表格中（对于维度 <= 2）。当分配 `matrix` 数组时，会从堆中获取一个单独的内存块来存储整个数组。它可以用 图 15-1 来表示。

![9781430245933_Fig15-01.jpg](img/9781430245933_Fig15-01.jpg)

图 15-1 . 多维数组中的存储

以下是使用多维数组的示例：

```
using System;

class Test
{
    public static void Main()
    {
       int[,] matrix = { {1, 1}, {2, 2}, {3, 5}, {4, 5}, {134, 44} };
       for (int i = 0; i < matrix.GetLength(0); i++)
       {
            for (int j = 0; j < matrix.GetLength(1); j++)
            {
                Console.WriteLine("matrix[{0}, {1}] = {2}", i, j, matrix[i, j]);
            }
       }
    }
}
```

数组的 `GetLength()` 成员将返回该维度的长度。此示例产生以下输出：

```
matrix[0, 0] = 1
matrix[0, 1] = 1
matrix[1, 0] = 2
matrix[1, 1] = 2
matrix[2, 0] = 3
matrix[2, 1] = 5
matrix[3, 0] = 4
matrix[3, 1] = 5
matrix[4, 0] = 134
matrix[4, 1] = 44
```

### 交错数组

交错数组仅仅是数组的数组，之所以称为*交错*数组，是因为它不必是矩形的。示例如下：

```
int[][] matrix = new int[3][];
matrix[0] = new int[5];
matrix[1] = new int[4];
matrix[2] = new int[2];
matrix[0][3] = 4;
matrix[1][1] = 8;
matrix[2][0] = 5;
```

这里的 `matrix` 数组只有一个包含三个元素的维度。其元素是整数数组。第一个元素是一个包含五个整数的数组，第二个元素是一个包含四个整数的数组，第三个元素是一个包含两个整数的数组。

此数组可以用 图 15-2 来表示。`matrix` 变量是对一个包含三个对整数数组的引用的数组的引用。此数组需要四次堆分配。

![9781430245933_Fig15-02.jpg](img/9781430245933_Fig15-02.jpg)

图 15-2 . 交错数组中的存储

使用数组的初始化语法，可以编写一个完整的示例如下：

```
using System;

class Test
{
    public static void Main()
    {
       int[][] matrix = {new int[5], new int[4], new int[2] };
       matrix[0][3] = 4;
       matrix[1][1] = 8;
       matrix[2][0] = 5;
       for (int i = 0; i < matrix.Length; i++)
       {
            for (int j = 0; j < matrix[i].Length; j++)
            {
                Console.WriteLine("matrix[{0}, {1}] = {2}", i, j, matrix[i][j]);
            }
       }
    }
}
```

请注意，遍历代码与多维情况有所不同。由于 `matrix` 是一个数组的数组，因此需要使用嵌套的单维遍历。

## 引用类型数组

引用类型数组可能会有些令人困惑，因为数组元素会被初始化为 `null`，而不是元素类型本身。以下是一个示例：

```
class Employee
{
    public void LoadFromDatabase(int employeeID)
    {
       // 此处为加载代码
    }
}

class Test
{
    public static void Main()
    {
       Employee[] emps = new Employee[3];
       emps[0].LoadFromDatabase(15);
       emps[1].LoadFromDatabase(35);
       emps[2].LoadFromDatabase(255);
    }
}
```

当调用 `LoadFromDatabase()` 时，会引发空异常，因为所引用的元素从未被赋值，因此仍然为 `null`。

该类可以重写如下：

```
class Employee
{
    public static Employee LoadFromDatabase(int employeeID)
    {
       Employee emp = new Employee();
       // 此处为加载代码
       return emp;
    }
}
```

之后，可以正确地实例化和调用该类：

```
class Test
{
    public static void Main()
    {
       Employee[] emps = new Employee[3];
       emps[0] = Employee.LoadFromDatabase(15);
       emps[1] = Employee.LoadFromDatabase(35);
       emps[2] = Employee.LoadFromDatabase(255);
    }
}
```

# C# 数组

// 此处为加载代码
       return(emp);
    }
}

class Test
{
    public static void Main()
    {
       Employee[] emps = new Employee[3];
       emps[0] = Employee.LoadFromDatabase(15);
       emps[1] = Employee.LoadFromDatabase(35);
       emps[2] = Employee.LoadFromDatabase(255);
    }
}
```

这样，你可以创建实例、加载数据，然后将其存入数组。

数组未被初始化的原因是出于性能考虑。如果编译器执行了初始化，它需要对每个元素执行相同的初始化操作，而如果该初始化并非正确的方式，那么所有这些初始化都将被浪费。

## 数组转换

数组之间的转换基于维度数量以及元素类型之间可用的转换规则。

如果满足以下所有条件，则允许从数组 `S` 到数组 `T` 进行隐式转换：

*   两个数组具有相同的维度数量，
*   `S` 的元素类型存在到 `T` 的元素类型的隐式引用转换，
*   `S` 和 `T` 都是引用类型。

换句话说，如果存在一个类引用数组，它可以被转换为该类的基类型数组。

显式转换具有相同的要求，但 `S` 的元素必须能够显式转换为 `T` 的元素类型。

```csharp
using System;

class Test
{
    public static void PrintArray(object[] arr)
    {
       foreach (object obj in arr)
       {
            Console.WriteLine("Word: {0}", obj);
       }
    }

    public static void Main()
    {
       string s = "I will not buy this record, it is scratched.";
       char[] separators = {' '};
       string[] words = s.Split(separators);
       PrintArray(words);
    }
}
```

在此示例中，单词的 `string` 数组可以作为 `object` 数组传递，因为每个 `string` 元素都可以通过引用转换转换为 `object`。例如，如果存在用户定义的隐式转换，则无法实现此操作。

## `System.Array` 类型

由于 C# 中的数组基于 .NET 运行时的 `System.Array` 类型，因此可以对其执行一些传统数组类型不支持的操作。

### 排序和搜索

排序和搜索功能内置于 `System.Array` 类型中。`Sort()` 函数用于对数组项进行排序，而 `IndexOf()`、`LastIndexOf()` 和 `BinarySearch()` 函数用于在数组中搜索项。有关更多信息，请参阅第 33 章。

### 反转

调用 `Reverse()` 会直接反转数组中的所有元素。

```csharp
using System;

class Test
{
    public static void Main()
    {
       int[] arr = {5, 6, 7};
       Array.Reverse(arr);
       foreach (int value in arr)
       {
            Console.WriteLine("Value: {0}", value);
       }
    }
}
```

这将产生以下输出：

```
Value: 7
Value: 6
Value: 5
```

# 第 16 章 属性

![image](img/frontdot.jpg)

大多数面向对象语言都支持字段和方法。字段用于存储数据，方法用于执行操作。这种区分在组织类并使其易于理解方面非常有用。

假设你的代码需要获取当前日期和时间。它可以调用一个方法来执行此操作。

```csharp
DateTime now = DateTime.GetCurrent();
```

由于当前时间在概念上是一个单一值，因此它很适合映射为字段。如果你能编写以下代码，那将会好得多：

```csharp
DateTime now = DateTime.Current;
```

但要编写这样的代码，你需要一个看起来像字段但实际上调用方法的构造。这种构造在 C# 中被称为 *属性*，并且是 C# 类中的核心构建块之一。

## 访问器

一个属性由属性声明以及一个或两个代码块（称为 *访问器*¹）组成，这些代码块负责获取或设置属性。以下是一个简单示例：

```csharp
class Test
{
    private string m_name;

    public string Name
    {
       get { return m_name; }
       set { m_name = value; }
    }
}
```

该类声明了一个名为 `Name` 的属性，并为该属性定义了 getter 和 setter。getter 仅返回私有变量的值，而 setter 通过一个名为 `value` 的特殊参数更新内部变量。每当调用 setter 时，变量 `value` 包含属性应被设置的值。`value` 的类型与属性的类型相同。

属性可以包含 getter、setter 或两者。仅包含 getter 的属性称为 *只读属性*，仅包含 setter 的属性称为 *只写属性*。²

## 属性与继承

与成员函数一样，属性也可以使用 `virtual`、`override` 或 `abstract` 修饰符进行声明。这些修饰符放置在属性上，并影响两个访问器。

当派生类声明与基类中同名的属性时，它会隐藏整个属性；无法仅隐藏 getter 或 setter。

## 使用属性

属性将类的接口与类的实现分离开来。这在属性派生自其他字段，以及进行延迟初始化并仅在用户真正需要时才获取值的情况下非常有用。

假设一家汽车制造商希望能够生成一份报告，列出有关汽车生产的一些当前信息，但获取这些信息是一项开销很大的操作。这些信息可以被获取一次，并由属性缓存。

```csharp
using System;

class Auto
{
    public Auto(int id, string name)
    {
       m_id = id;
       m_name = name;
    }

       // 查询以查找已生产数量
    public int ProductionCount
    {
       get
       {
            if (m_productionCount == −1)
            {
                // 在此处从数据库获取计数。
            }
            return(m_productionCount);
       }
    }

    public int SalesCount
    {
       get
       {
            if (m_salesCount == −1)
            {
                // 查询每个经销商以获取数据
            }
            return(m_salesCount);
       }
    }

    string m_name;
    int m_id;
    int m_productionCount = −1;
    int m_salesCount = −1;
}
```

`ProductionCount` 和 `SalesCount` 属性都被初始化为 −`1`，并且计算它们的昂贵操作被推迟到实际需要时才执行。³

## 设置值时的副作用

属性在调用 setter 时，除了仅仅设置值之外，也非常有用。例如，当用户更改商品数量时，购物篮可以更新总价。

```csharp
using System;
using System.Collections;

class Basket
{
    internal void UpdateTotal()
    {
       m_total = 0;
       foreach (BasketItem item in m_items)
       {
            m_total += item.Total;
       }
    }

    ArrayList m_items = new ArrayList();
    Decimal m_total;
}

class BasketItem
{
    BasketItem(Basket basket)
    {
```

# C# 属性详解

## 静态属性
除了成员属性外，C# 还允许定义静态属性，这些属性属于整个类，而非类的特定实例。与静态成员函数一样，静态属性不能使用 `virtual`、`abstract` 或 `override` 修饰符声明。

在第 7 章讨论 `readonly` 字段时，有一个初始化某些静态只读字段的案例。使用静态属性也可以实现同样的效果，无需在必要时才初始化字段。值也可以在需要时生成，而不必存储。如果创建字段成本较高且可能再次使用，则应将值缓存在私有字段中。如果创建成本低廉或不太可能再次使用，则可以按需创建。

```csharp
class Color
{
    public Color(int red, int green, int blue)
    {
       m_red = red;
       m_green = green;
       m_blue = blue;
    }

    int m_red;
    int m_green;
    int m_blue;

    public static Color Red
    {
       get
       {
            return(new Color(255, 0, 0));
       }
    }

    public static Color Green
    {
       get
       {
            return(new Color(0, 255, 0));
       }
    }

    public static Color Blue
    {
       get
       {
            return(new Color(0, 0, 255));
       }
    }
}

class Test
{
    static void Main()
    {
       Color background = Color.Red;
    }
}
```

当用户需要某个预定义颜色值时，属性中的 `get` 会即时创建一个具有正确颜色的实例并返回该实例。

## 属性效率
让我们考虑一个非常简单的属性的效率。

```csharp
class Test
{
    private string m_name;

    public string Name
    {
       get { return m_name; }
       set { m_name = value; }
    }
}
```

这看起来可能是一种低效的设计，因为原本是字段访问的地方增加了一个成员函数调用。然而，底层运行时环境没有理由不能像内联其他简单函数一样内联这些访问器，因此选择属性而非简单字段通常不会带来性能损失。能够在以后修改实现而不改变接口，这种机会是无价的，因此对于公共成员，属性通常比字段更合适。

## 属性可访问性
通常，我们希望向类的使用者公开一个只读属性，同时提供一种方式允许派生类设置该属性的值。一种选择如下：

```csharp
class Test
{
    private string m_name;

    public string Name
    {
       get { return m_name; }
    }

    protected void SetName(string name)
    {
       m_name = name;
    }
}
```

这种方法可行但略显笨拙，因此 C# 提供了以下替代方案：

```csharp
class Test
{
    private string m_name;

    public string Name
    {
       get { return m_name; }
       protected set { m_name = value; }
    }
}
```

这里添加了一个可访问性修饰符，将 `set` 访问器的可见性改为 `protected`。可访问性修饰符只能用于降低访问器的可见性，并且只能应用于 `get` 或 `set` 中的一个，不能同时应用于两者。

### 混合可访问性的演变
在 C# 的早期版本中，这个特性（或者说缺乏这个特性）可能比其他任何设计决策引发了更多讨论。允许两种不同级别的可访问性破坏了属性模型的简洁性；你不再拥有一个单一的属性，而是为类的公共使用者（通常是只读）提供一种模型，为类的受保护使用者（通常是读写）提供另一种模型。

然而，可以肯定的是，变通方法既丑陋又令人困惑，而允许混合可访问性使代码更易于编写和理解，无论底层模型的简洁性如何。

随着自动属性（本章稍后介绍）的引入，混合可访问性成为一项需求。

## 虚属性
如果某个属性作为基类的一部分是有意义的，那么将其设为虚属性可能也是合理的。虚属性遵循与其他虚实体相同的规则。以下是一个虚属性的简单示例：

```csharp
using System;

public abstract class DrawingObject
{
    public abstract string Name { get; }
}

class Circle: DrawingObject
{
    string m_name = "Circle";

    public override string Name
    {
       get { return m_name; }
    }
}

class Test
{
    public static void Main()
    {
       DrawingObject drawing = new Circle();
       Console.WriteLine("Name: {0}", drawing.Name);
    }
}
```

抽象属性 `Name` 在 `DrawingObject` 类中声明，带有一个抽象的 `get` 访问器。该访问器必须在派生类中重写。

当通过基类引用访问 `Name` 属性时，将调用派生类中重写的属性。

## 自动属性
在 C# 的早期版本中，有很多属性看起来像第一个示例。

```csharp
string m_name;

public string Name
{
    get { return m_name; }
    set { m_name = value; }
}
```

这种样板代码很烦人；虽然容易编写，但你必须为每个属性都这样做，并且它使你的类看起来更复杂。因此，C# 提供了自动属性，编译器会为你完成这些工作。

```csharp
public string Name { get; set; }
```

# 泛型类型

有时，将类的实现（即它公开的成员和方法）与其使用的类型分离开来是很有用的。例如，一个项目列表，无论它是 `Decimal` 项的列表还是 `Employee` 项的列表，其行为方式都是相同的。

泛型类型用于创建这样的实现。*泛型*一词指的是实现是使用泛型类型而非特定类型编写的。

## 属性与字段

属性非常适合需要版本控制的代码；你可以修改底层代码，而使用该代码的用户无需重新编译。这对于需要向客户推送更新的公司来说非常棒，这也是基类库以及为库发布的框架设计指南强烈鼓励使用属性的原因。

在 C# 早期，这些是唯一可用的设计指南；大多数 C# 开发者在任何地方都使用属性，无论他们是在构建库，还是构建从未需要推送更新的客户端应用程序。⁷ 他们这样做，尽管不得不编写如下代码：

```
string m_name;

public string Name
{
    get { return m_name; }
    set { m_name = value; }
}
```

而不是仅仅编写：

```
public string Name;
```

曾有几次尝试讨论公共字段是否可行，但并未成功，⁸ 开发者们继续编写他们并不真正需要的属性，并请求语言让编写此类属性变得更简单。这最终随着自动属性的出现而实现，使得编写此类属性几乎和公共字段一样简单，从而将相关讨论留给了像本书这样的著作。

在许多情况下，仍然没有理由优先选择自动属性而非公共字段，但由于没有真正的缺点（除了元数据略有增加和一个使用限制⁹），也没有理由避免使用自动属性。而且，你将减少在“公共字段是否可行”这类冗长讨论上花费的时间。

### 属性格式化

我建议遵循以下属性格式化规则：

*   包含单个 `return` 或赋值语句的 getter 或 setter 应写在一行。
*   更复杂的 getter 或 setter 应始终扩展为方法格式，即使它只有一条语句。
*   自动属性应写在一行。

编译器将声明一个 `string` 类型的支持变量，以及独立的 `get` 和 `set` 访问器。在这种情况下，无法命名支持变量并直接访问它，因此常见以下写法：

```csharp
public string Name { get; private set; }
```

其中属性在类构造函数中初始化。

---

¹ 在某些语言/习惯用法中，`set` 访问器也被称为*赋值器*。

² 只写属性很少见——少到你应该考虑你所定义的是否真的是一个属性。

³ 另一种选择是使用可为 null 的类型（参见第 27 章）。我认为在这种情况下，使用 `-1` 作为哨兵值更清晰一些。

⁴ .NET 运行时的 Windows 版本确实会内联简单的访问器，但其他环境则不必如此。

⁵ 我从未遇到过希望 `get` 访问器的可见性低于 `set` 访问器的情况。

⁶ 这些在技术上被称为*自动实现的属性*，但大多数人只称其为*自动属性*。

⁷ 这是一个关于意外后果的绝佳例子；对属性的倡导与缺乏非框架设计指南的结合导致了这种情况。

⁸ 我尝试过几次，而且如果我没记错的话，至少有一次 Anders 表达了同样的观点，但很明显，木已成舟。

⁹ 属性不能作为参数传递给 `ref` 或 `out` 参数。

---

## 泛型类型

### 整数列表

考虑以下存储整数值的类：

```csharp
public class IntList
{
    int m_count = 0;
    int[] m_values;

    public IntList(int capacity)
    {
        m_values = new int[capacity];
    }

    public void Add(int value)
    {
        m_values[m_count] = value;
        m_count++;
    }

    public int this[int index]
    {
        get { return m_values[index]; }
        set { m_values[index] = value; }
    }

    public int Count { get { return m_count; } }
}
```

这个类只处理 `int` 值，所以如果你想存储其他类型的列表，你需要为每种数据类型创建一个单独的列表类（`ShortList`、`FloatList` 等）。这没什么意义，所以你可以寻找替代方案。

一种替代方案是注意到 C# 中的所有类型都派生自 `object` 基类，如果你创建一个可以存储对象的列表（`ObjectList`），你可以将其用于任何类型。这种方法可行，并且实际上是 C# 1.0 所采用的方法，但它有一些缺点。

*   它在编译时不是类型安全的；你可以向一个 `ObjectList` 实例添加一个 `string` 和一个 `Employee`，一切都能正常工作。当你访问列表中的项时，你必须指定你期望的类型，如果类型不是你所期望的，你将得到一个异常。
*   你插入到列表中的任何值类型都必须装箱为 `object` 实例才能添加，并在取出时取消装箱。
*   生成的代码很丑陋。

它可行，但这并不是你真正想要的。

### 为什么 C# 1.0 中缺少泛型？

前面的方法正是 C# 1.0 中使用的方法。

答案很简单；由于泛型的实现方式（稍后会详细介绍），它们需要在 C# 语言和 .NET 运行时中进行大量的工作。作为一个工作任务，它无法排入日程，因此决定发布一个没有泛型的 .NET 技术栈（C#、VB、库等）版本，比等待泛型完成要好。考虑到 C# 2.0 发布所花费的时间，这似乎是一个极好的选择。

仔细检查 `IntList` 类会发现，该类存储整数值这一事实并没有什么特别之处；如果它存储浮点数，类代码将是相同的。你需要一种方法，从一个标准实现为每个特定类型生成不同的实现。你可以从修改类开始，将所有 `int` 的实例替换为一个占位符。

```
class MyList
{
    int m_count = 0;
    T[] m_values;

    public MyList(int capacity)
    {
        m_values = new T[capacity];
    }

    public void Add(T value)
    {
        m_values[m_count] = value;
        m_count++;
    }

    public T this[int index]
    {
        get { return m_values[index]; }
        set { m_values[index] = value; }
    }

    public int Count { get { return m_count; } }
}
```

这个占位符被称为*类型参数*。¹ 现在，你只需要一种方法将这些 `T` 的实例替换为你想要的真实类型。这有点复杂；代码没有告诉你替换哪个占位符，而且存在一个名为 `T` 的类型也是合法的。你需要一种方法来告诉代码中的哪些标识符是类型参数。你可以通过在类名上添加一个修饰符来实现这一点。

```
class MyList <T>
```

现在很容易在类名中找到 `T`，当有人编写如下代码时：

```
MyList <int>
```

你知道你可以通过将所有 `T` 的实例替换为 `int` 并编译生成的代码来创建你想要的类。类型 `MyList <T>` 被称为*泛型类型*，而 `MyList <int>` 的使用被称为*构造类型*。`int` 的使用被称为*类型实参*。²

有两种不同的方式可以架构从泛型类型到构造类型的转换。

第一种是单步完成。在编译使用泛型类型的代码时：

```
MyList <int>
```

```markdown
你可以找到 `MyList<T>` 的定义，进行替换，然后编译生成的代码。这是 C++ 模板采用的方法；模板纯粹是编译器特性，在这个例子中，`MyList<int>` 类就是被编译的对象。

C# 和 .NET 采用两步法。第一步，泛型类型（本例中为 `MyList<T>`）会像任何非泛型类型一样被编译。当你想创建构造类型 `MyList<int>` 时，会引用 `MyList<T>` 的已编译定义，并基于该定义创建构造类型。

## C++ 模板与 C# 泛型

当 .NET 团队设计泛型时，有两个重要需求。

*   用一种语言编写的泛型类型必须能在任何其他支持泛型的 .NET 语言³中使用。
*   泛型类型在运行时访问时必须按预期工作。这意味着，除其他事项外，必须能够判断某个类型是否为泛型类型，并且能够根据其名称构造泛型类型的实例。

这两点在 C++ 世界中都没有意义，因为 C++ 不与其他语言互操作，也不在托管环境中运行。⁴

通过两步法支持泛型有一个很大的缺点。在编译诸如 `MyList<T>` 这样的类型时，C# 编译器不知道最终会用什么类型来替换 `T`，因此它只能基于已知信息生成代码。

在许多情况下，如果你对为什么 C# 中的泛型是现在这个样子，或者为什么它们不能做 C++ 能做的某些事情有疑问，那么问问自己：在编译泛型类型时，编译器知道什么，这会有助于你理解。

## 约束

如上一节所述，泛型相当受限。回到这个例子，也许你想创建 `MyConstructedList<T>` 类，它会在类创建时初始化每个元素。在这个类中，你编写了以下构造函数：

```csharp
public MyConstructedList(int capacity)
{
    m_values = new T[capacity];
    for (int i = 0; i < capacity; i++)
    {
        m_values[i] = new T();
    }
}
```

这段代码无法编译。类型 `T` 可以是 .NET 中的任何类型，这意味着编译器只知道类型 `T` 能做类型 `object` 能做的事情。它不知道 `T` 有一个无参构造函数，因此尝试编写以下代码：

```csharp
new T();
```

是非法的。我们需要一种方法来指定 `MyConstructedList<T>` 只能用于那些具有此类构造函数的类型。这可以通过在泛型类型的声明中引入一个约束⁵来实现。

```csharp
class MyConstructedList<T> where T : new()
```

此时，编译器知道类型 `T` 总会有一个无参构造函数。

### 接口约束

现在你想扩展你的列表，使其可排序。为此，你需要编写比较两个值的代码。

```csharp
if (m_values[x].CompareTo(m_values[y]) > 0)
```

这当然是非法的，因为编译器不知道是否有办法比较两个 `T` 值。你可以通过添加一个接口约束来解决这个问题。

```csharp
class MySortedList<T> where T: IComparable
```

现在编译器会要求 `T` 实现 `IComparable` 接口。由于一个类可以实现多个接口，因此一个泛型类可以指定多个接口约束。

### 基类约束

也可以指定类型参数必须是某个特定类或从该类派生的类。

```csharp
class Processor<T> where T: Employee
```

现在，任何在 `Employee` 上定义的实例方法都可以通过 `T` 使用。

![image](img/sq.jpg) **注意** 我不太喜欢基类约束。创建泛型类的目的是编写通用的代码，而将其绑定到特定类似乎会降低通用性。我认为接口约束通常是更好的选择。

### 类和结构约束

如果你想约束你的类，使得类型参数只能是类或只能是结构，可以使用 `class` 或 `struct` 约束。

```csharp
class Processor<T> where T: class

class Executor<T> where T: struct
```

### 多重约束

可以对单个类型参数设置多个约束，或者对多个类型参数添加约束。

```csharp
class Storer<T, U>
    where T: IComparable, IEnumerable
    where U: class
```

给定类型参数的约束以逗号分隔的列表形式列出，每个类型参数都有一个单独的 `where` 子句。

## 类型的默认值

有时需要编写初始化变量的代码。如果泛型类型不受约束，类型参数可以是结构或类，因此你需要一种方法来执行适当的操作。你可以编写以下代码：

```csharp
value = default(T);
```

如果泛型类型是类，则会将值设置为 `null`；如果类型是结构，则会将值清零。

## 泛型接口与继承

由于类可以是泛型的，接口也可以是泛型的。以下是一个示例：

```csharp
interface IMyList<T>
{
    void Add(T value);
}
```

指定泛型接口会强制要求实现该接口的类包含一个适当的方法。例如，泛型类可以匹配。

```csharp
class MyList<T>: IMyList<T>
{
    public void Add(T value) {...}
}
```

你也可以使用非泛型类进行匹配。

```csharp
class NewIntList : IMyList<int>
{
    public void Add(int value) { }
}
```

这是另一个示例：

```csharp
class NewIntList : MyList<int>, IMyList<int> {}
```

## 泛型方法

当你想让某个算法（而非类）成为泛型时，会使用泛型方法。考虑 `Shuffle` 类中的以下简单方法：

```csharp
public static List<string> Shuffle(List<string> list1, List<string> list2)
{
    List<string> shuffled = new List<string>();
    for (int i = 0; i < list1.Count; i++)
    {
        shuffled.Add(list1[i]);
        shuffled.Add(list2[i]);
    }
    return shuffled;
}
```

该方法调用方式如下：

```csharp
List<string> shuffledList = Shuffler.Shuffle(list1, list2);
```

用于执行洗牌操作的方法并不依赖于类型是 `string`，因此可以通过将所有 `string` 实例替换为 `T` 来轻松地使其成为泛型。

```csharp
public static List<T> Shuffle<T>(List<T> list1, List<T> list2)
{
    List<T> shuffled = new List<T>();
    for (int i = 0; i < list1.Count; i++)
    {
        shuffled.Add(list1[i]);
        shuffled.Add(list2[i]);
    }
    return shuffled;
}
```

该方法调用方式如下：

```csharp
List<string> shuffledList = Shuffler.Shuffle<string>(list1, list2);
```

使用 `<string>` 告诉编译器在泛型方法中用什么类型来替换 `T`。如果泛型类型参数（本例中为 `T`）在参数中使用，编译器能够推断出泛型类型参数，调用可以简化为以下形式：

```csharp
List<string> shuffledList = Shuffler.Shuffle(list1, list2);
```

`Shuffle()` 方法的第一个参数是 `List<T>`，而你传递的是 `List<string>`，因此在此调用中 `T` 必须是 `string`。

## 泛型委托

关于委托的介绍，请参见第 22 章。

泛型委托的声明方式与泛型方法类似。在泛型类中，泛型类型参数可以在委托的声明中使用。

```csharp
public class Stack<T> 
{
    public delegate void ItemAdded(T newItem);
}
```

委托也可以使用自己的类型参数进行声明。例如，基类库包含以下委托：

```csharp
public delegate void EventHandler<TEventArgs>(object sender, TEventArgs e)
                                      where TEventArgs : EventArgs
```

# 协变与逆变

此委托要求第二个参数必须是派生自 `EventArgs` 类的类。现在，无需定义自己的特定类型委托，即可轻松声明遵循 .NET 约定的事件。

```csharp
public event EventHandler<StackChangeEventArgs> StackChanged;
```

协变和逆变是描述类型之间如何执行转换的大术语。⁶

考虑以下代码：

```csharp
class Auto
{
}

class Sedan : Auto
{
}

void ReferenceCovariance()
{
    Sedan dodgeDart = new Sedan();
    Auto currentCar = dodgeDart;
}
```

这完全符合你的预期；因为 `Sedan` 派生自 `Auto`，每个 `Sedan` 都是一个 `Auto`，因此你可以安全地进行此赋值。

当你将此扩展到引用类型的数组时，情况会变得更有趣。

```csharp
void ArrayCovariance()
{
    Sedan[] sedans = new Sedan[1];
    sedans[0] = new Sedan();
    Auto[] autos = sedans;
    autos[0] = new Roadster();
}
```

能够将 `Sedan` 实例的数组赋值给 `Auto` 实例的数组是很有用的；这允许你编写将 `Auto` 实例数组作为参数的方法。不幸的是，这不是类型安全的；方法中的最后一条语句将一个 `Roadster` 实例赋值给了 `autos` 数组。如果 `autos` 数组实际上是 `Auto[]` 类型，那没问题，但它实际上是 `Sedan[]` 类型，因此该赋值在运行时失败。⁷

这种行为有点令人遗憾。如果泛型能提供更好的解决方案就好了。考虑以下示例：

```csharp
interface IFirstItem<T>
{
    T GetFirstItem();
}

class MyFirstList<T> : List<T>, IFirstItem<T>
{
    public MyFirstList() { }

    public T GetFirstItem()
    {
        return this[0];
    }
}
```

这里定义了一个名为 `IFirstItem<T>` 的接口和一个实现该接口的列表类。然后编写一些代码来使用它。

```csharp
void TestService()
{
    MyFirstList<Sedan> sedans = new MyFirstList<Sedan>();
    sedans.Add(new Sedan());
    PerformService(sedans);
}

void PerformService(IFirstItem<Auto> autos)
{
}
```

你将一个 `IFirstItem<Sedan>` 传递给一个接受 `IFirstItem<Auto>` 的函数，这是不允许的。编译器担心 `PerformService()` 会丢失 `Auto` 实际上是 `Sedan` 这一事实，并尝试执行某些会导致异常的操作。这与你在数组时遇到的情况相同。

如果你检查 `IFirstItem<T>` 接口，你会意识到没有问题；它所做的只是取出一个类型为 `T` 的实例，这不可能导致问题。你需要一种方法来告诉编译器类型参数 `T` 仅用作输出。

你可以通过以下方式做到这一点：

```csharp
interface IFirstItem<out T>
{
    T GetFirstItem();
}
```

现在代码可以工作了。这是泛型协变的一个示例；编译器现在知道将类型 `T` 转换为派生程度较低的类型是安全的，因此它允许你进行转换。

现在尝试通过添加一个额外的方法来扩展该接口。

```csharp
interface IFirstItem<out T>
{
    T GetFirstItem();
    void NotLegal(T parameter);
}
```

这会产生一个错误。⁸ 你声明将仅将泛型参数 `T` 用于输出，但 `NotLegal()` 方法将其用于输入。

## 逆变

逆变适用于不同的情况。考虑以下代码：

```csharp
interface IEqual<in T>
{
    bool IsEqual(T x, T y);
}

class Comparer : IEqual<object>
{
    public bool IsEqual(object x, object y)
    {
        return true;
    }
}

class GenericContravariance
{
    void Example()
    {
        Comparer comparer = new Comparer();
        TestEquality(comparer);
    }

    void TestEquality(IEqual<Auto> equalizer)
    {
    }
}
```

在这种情况下，类型 `T` 的实例仅流入接口，并且在接口外部不可见。这允许你做一些看起来有点令人惊讶的事情；你可以传递一个 `IEqual<object>` 来用作 `IEqual<Auto>`。这看起来是错误的。然而，如果你再仔细看看，你会发现如果你有一个 `IEqual<Auto>`，你会想在如下代码中使用它：

```csharp
Auto auto1 = ...;
Auto auto2 = ...;
bool equal = equalizer.IsEqual(auto1, auto2);
```

在这种情况下，使用`IEqual <object>`是完全安全的，因为你可以安全地将`Auto`参数转换为`object`参数。你通过在类型参数中添加`in`关键字来指示这种情况。

## 泛型与效率

正如你在本章前面所学到的，在构造泛型类型的实例时，运行时会将所有泛型类型参数替换为它们相应的实参类型。这种实现可能会导致大量的内存使用，因为`List <string>`、`List <Employee>`以及`List <T>`的所有其他用途都会有单独的实现。

.NET运行时将利用`string`和`Employee`类型的变量大小相同这一事实，因此对于所有引用类型，生成的代码是相同的（除了参数的类型），并且只生成一次。

值类型的大小不同，因此运行时为每次将值类型用作泛型类型参数的情况生成不同的实现。

## 泛型命名指南

泛型类型名称出现在两个地方：

*   在泛型类型的声明中，因此开发人员在使用泛型类型编写代码时都会看到。
*   在泛型类型的实现中。

选择有助于理解这两种情况的泛型类型参数名称是很有帮助的。我建议在命名泛型类型参数时遵循以下指南：

*   如果有一个可以是任何类型的单一类型参数，将其命名为`T`。
*   如果单个类型参数具有非泛型的含义，请将该含义包含在名称中，并将其命名为类似`TEntity`或`TComparable`的名称。这将使泛型类型的用户更容易理解。
*   如果有多个类型参数，请给它们起有用的名称，例如在`Dictionary <TKey, TValue>`中。⁹

除此之外，请考虑特定名称是否提高了可读性。

---

¹ 严格来说，是泛型类型参数。
² 这与方法的工作方式是对称的；方法定义参数，并使用实参进行调用。
³ 有“三大”Microsoft .NET语言（Visual Basic .NET、C#和C++），但也有许多不太常见的语言，让它们能够访问泛型类型是一个重要的目标。
⁴ 我指的是标准C++，而不是包含.NET支持的Microsoft版本。
⁵ 这里使用术语“约束”有点奇怪；你添加约束是为了让你的泛型代码能够比以前做更多的事情，通常，约束越严格，你能做的事情就越多。如果你从泛型类型参数的角度来看，这就更有意义了。
⁶ 本节中的信息可能会让你头疼。这完全正常；它也让我的头疼。
⁷ 这种行为的原因有点复杂。如果你想要所有细节，Eric Lippert有一系列关于C#中协变和逆变的优秀博客文章。
⁸ 无效的变体：类型参数`T`必须在`IFirstItem < T >` `.NotLegal(T)`上逆变有效。`T`是协变的。
⁹ 关于这种情况的最佳命名约定，一直存在大量讨论。我给出的命名方式与.NET Framework设计指南一致，但`T`前缀有时确实显得格格不入。

## 第十八章 索引器、枚举器和迭代器

![image](img/frontdot.jpg)

有时，能够将对象视为数组并通过索引访问它非常有用。这可以通过为对象编写一个*索引器*来实现。就像属性看起来像字段但具有执行`get`和`set`操作的访问器一样，索引器看起来像数组但具有执行数组索引操作的访问器。

几乎所有带有索引器的对象也会有一个枚举器。枚举器和迭代器提供了从对象返回值序列的两种方式。

### 使用整数索引进行索引

一个包含数据库行的类可以实现一个索引器来访问行中的列。

```csharp
using System;
using System.Collections.Generic;

class DataValue
{
    public DataValue(string name, object data)
    {
        Name = name;
        Data = data;
    }
    public string Name { get; set; }
    public object Data { get; set; }
}

class DataRow
{
    public DataRow()
    {
        m_row = new List<DataValue>();
    }

    public void Load()
    {
        /* load code here */
        m_row.Add(new DataValue("Id", 5551212));
        m_row.Add(new DataValue("Name", "Fred"));
        m_row.Add(new DataValue("Salary", 2355.23m));
    }

    // the indexer - implements a 1-based index.
    public DataValue this[int column]
    {
        get { return (m_row[column - 1]); }
        set { m_row[column - 1] = value; }
    }

    List<DataValue> m_row;
}

class Test
{
    public static void Main()
    {
        DataRow row = new DataRow();
        row.Load();
        Console.WriteLine("Column 0: {0}", row[1].Data);
        row[1].Data = 12;    // set the ID
    }
}
```

`DataRow`类具有加载一行数据的函数、保存数据的函数以及一个提供数据访问的索引器函数。在实际的类中，`Load()`函数会从数据库加载数据。

索引器函数的编写方式与属性相同，只是它接受一个索引参数。索引器使用名称`this`声明，因为它没有名称。¹

### 使用字符串索引进行索引

一个类可以有多个索引器。对于`DataRow`类，能够使用列名进行索引可能会很有用。

```csharp
using System;
using System.Collections.Generic;

class DataValue
{
    public DataValue(string name, object data)
    {
        Name = name;
        Data = data;
    }
    public string Name { get; set; }
    public object Data { get; set; }
}

class DataRow
{
    public DataRow()
    {
        m_row = new List<DataValue>();
    }

    public void Load()
    {
        /* load code here */
        m_row.Add(new DataValue("Id", 5551212));
        m_row.Add(new DataValue("Name", "Fred"));
        m_row.Add(new DataValue("Salary", 2355.23m));
    }

    public DataValue this[int column]
    {
        get { return (m_row[column - 1]); }
        set { m_row[column - 1] = value; }
    }

    int FindColumn(string name)
    {
        for (int index = 0; index < m_row.Count; index++)
        {
            if (m_row[index].Name == name)
            {
                return (index + 1);
            }
        }
        return (-1);
    }

    public DataValue this[string name]
    {
        get { return (this[FindColumn(name)]); }
        set { this[FindColumn(name)] = value; }
    }

    List<DataValue> m_row;
}

class Test
{
    public static void Main()
    {
        DataRow row = new DataRow();
        row.Load();
        DataValue val = row["Id"];
    }
}
```

# 索引器使用示例

```csharp
Console.WriteLine("Id: {0}", val.Data);
Console.WriteLine("Salary: {0}", row["Salary"].Data);
row["Name"].Data = "Barney";    // set the name
Console.WriteLine("Name: {0}", row["Name"].Data);
```

字符串索引器使用 `FindColumn()` 函数来查找名称的索引，然后使用 `int` 索引器执行相应操作。

## 使用多个参数进行索引

索引器可以接受多个参数来模拟多维虚拟数组。以下示例实现了一个棋盘，可以使用标准国际象棋记法（从 A 到 H 的字母后跟从 1 到 8 的数字）进行访问。第一个索引器用于使用字符串和整数索引访问棋盘，第二个索引器使用单个字符串，例如 "C5"。

```csharp
using System;

public class Player
{
    string m_name;

    public Player(string name)
    {
        m_name = name;
    }

    public override string ToString()
    {
        return(m_name);
    }
}

public class Board
{
    Player[,] board = new Player[8, 8];

    int RowToIndex(string row)
    {
        string temp = row.ToUpper();
        return((int) temp[0] - (int) 'A');
    }

    int PositionToColumn(string pos)
    {
        return(pos[1] - '0' - 1);
    }

    public Player this[string row, int column]
    {
        get
        {
            return(board[RowToIndex(row), column - 1]);
        }
        set
        {
            board[RowToIndex(row), column - 1] = value;
        }
    }

    public Player this[string position]
    {
        get
        {
            return(board[RowToIndex(position),
                    PositionToColumn(position)]);
        }
        set
        {
            board[RowToIndex(position),
                    PositionToColumn(position)] = value;
        }
    }
}

class Test
{
    public static void Main()
    {
        Board board = new Board();
        board["A", 4] = new Player("White King");
        board["H", 4] = new Player("Black King");
        Console.WriteLine("A4 = {0}", board["A", 4]);
        Console.WriteLine("H4 = {0}", board["H4"]);
    }
}
```

## 索引器的设计指南

索引器应仅用于类类似于数组的情况。

## 对象枚举

包含值的类可以实现 `IEnumerable<T>` 别名，该别名指定此类可以生成有序的值序列。枚举器和迭代器是实现对象枚举的两种方式（一种旧方式，一种新方式）。

### 枚举器和 Foreach

要理解启用 `foreach` 所需的条件，了解其幕后机制会有所帮助。

当编译器看到以下 `foreach` 块时：

```csharp
foreach (string s in myCollection)
{
    Console.WriteLine("String is {0}", s);
}
```

它将以下代码转换为：

```csharp
IEnumerator enumerator = ((IEnumerable) myCollection).GetEnumerator();
while (enumerator.MoveNext())
{
    string s = (string) enumerator.Current();
    Console.WriteLine("String is {0}", s);
}
```

该过程的第一步是将要迭代的项强制转换为 `IEnumerable`。如果转换成功，则表明该类支持枚举，并返回一个用于执行枚举的 `IEnumerator` 接口引用。随后调用该类的 `MoveNext()` 和 `Current` 成员来执行迭代。

### 启用枚举

要使一个类可枚举，你需要在类上实现 `IEnumerable` 接口。为此，你需要一个能够遍历列表的类（这里使用第 17 章中的 `IntList` 示例）。

```csharp
public class IntListEnumerator : IEnumerator
{
    IntList m_intList;
    int m_index;

    internal IntListEnumerator(IntList intList)
    {
        m_intList = intList;
        Reset();
    }

    public void Reset()
    {
        m_index = −1;
    }

    public bool MoveNext()
    {
        m_index++;
        return m_index < m_intList.Count;
    }

    public object Current
    {
        get { return (m_intList[m_index]); }
    }
}
```

然后，`IntList` 类可以使用这个枚举器类。

```csharp
public class IntList: IEnumerable
{
    int m_count = 0;
    int[] m_values;

    public IntList(int capacity)
    {
        m_values = new int[capacity];
    }

    public void Add(int value)
    {
        m_values[m_count] = value;
        m_count++;
    }

    public int this[int index]
    {
        get { return m_values[index]; }
        set { m_values[index] = value; }
    }

    public int Count { get { return m_count; } }

    public IEnumerator GetEnumerator()
    {
        return new IntListEnumerator(this);
    }
}
```

现在用户可以编写以下代码：

```csharp
IntList intList = new IntList(3);
intList.Add(1);
intList.Add(2);
intList.Add(4);

foreach (int number in intList)
{
    Console.WriteLine(number);
}
```

```markdown
## `IntListEnumerator` 类

`IntListEnumerator`类是一个简单的状态机，它跟踪当前在列表中的位置，并按枚举顺序返回元素。

## 枚举的历史

由于枚举功能是分多个阶段添加到C#中的，因此在C#中实现枚举的方式至少有四种。按引入顺序排列如下：

1.  枚举类可以实现`IEnumerator`接口。这与前面的示例类似，但`Current`属性的类型是`object`（因此它可以在没有泛型的世界中充当泛型）。
2.  可以使用前面示例中展示的方法，但进行修改，使`Current`属性的类型不再是`object`。这种基于模式的方法在C#和VB中有效，但可能并非在所有.NET语言中都有效。在C#早期，许多类使用这种方法并隐式实现了`IEnumerator`，实际上同时实现了这两种方法。
3.  实现泛型`IEnumerator<T>`接口。许多类也同时实现了方法#1和#2。
4.  可以使用迭代器。

前两种方法出现在C# 1.0中，第三种方法是在C# 2.0引入泛型类型时出现的，最后一种方法是当前的方法。这多少有些令人困惑。幸运的是，大多数类都使用迭代器，正如你将看到的，这是最简单的方法。

## 迭代器

在引入迭代器之前，编写枚举器是一项繁重的任务。⁴ 你必须编写所有样板代码并确保其正确无误，而且如果你有一个像树这样的数据结构，你还必须编写遍历方法，以便在每次调用时跟踪你在树中的位置。

简化这类事情正是编译器所擅长的，因此C#提供了一种称为*迭代器*的特性来简化这一过程。迭代器自动生成样板代码，更重要的是，它允许你将状态机表达为普通的程序代码。

```csharp
public class IntListNew : IEnumerable
{
    int m_count = 0;
    int[] m_values;

    public IntListNew(int capacity)
    {
        m_values = new int[capacity];
    }

    public void Add(int value)
    {
        m_values[m_count] = value;
        m_count++;
    }

    public int this[int index]
    {
        get { return m_values[index]; }
        set { m_values[index] = value; }
    }

    public int Count { get { return m_count; } }

    public IEnumerator GetEnumerator()
    {
        for (int index = 0; index < m_count; index++)
        {
            yield return m_values[index];
        }
    }
}
```

迭代器`GetEnumerator()`的工作方式如下：

1.  当类首次被枚举时，迭代器中的代码从头开始执行。
2.  当遇到`yield return`语句时，该值作为枚举值之一返回，并且编译器会记住它在枚举器代码中的位置。
3.  当请求下一个值时，代码的执行会紧接在上一个`yield return`语句之后继续。

编译器将完成创建状态机的所有繁重工作，从而使其成为可能。⁵ 在更复杂的类（例如树类）中，通常会在单个迭代器中包含多个`yield return`语句。

**注意** 那么，为什么语句是`yield return`而不是仅仅`yield`呢？如果迭代器出现在C#的第一个版本中，也许可以这样做，但单独使用`yield`会要求`yield`成为一个新关键字，这将破坏任何将`yield`用作变量名的现有代码。将其放在`return`旁边使其成为一个上下文关键字，从而保留了在其他地方使用标识符`yield`的能力。

## 命名迭代器

一个类可以支持多种迭代方法。可以向类中添加一个命名迭代器。

```csharp
public IEnumerable ReversedItems()
{
    for (int index = m_count - 1; index >= 0; index--)
    {
        yield return m_values[index];
    }
}
```

并且可以如下使用：

```csharp
foreach (int number in intList.ReversedItems())
{
    Console.WriteLine(number);
}
```

## 命名迭代器还是 LINQ 方法？

C#提供了多种执行列表反转和其他此类转换的方法；可以在类上定义迭代器方法，也可以使用Linq方法，如第28章所述。

在某些情况下，选择是显而易见的。树类可能需要支持前序、中序、后序和广度优先搜索，而实现这一点的唯一方法就是通过命名迭代器。另一方面，如果你正在处理别人编写的类，则无法添加命名迭代器，因此你需要依赖Linq。

在可以选择的情况下，我的建议是从单个迭代器开始，并使用Linq方法。如果性能分析显示该代码存在性能瓶颈，那么再回头添加命名迭代器。

## 迭代器与泛型类型

泛型迭代器通过实现`IEnumerable<T>`并返回`IEnumerator<T>`来定义。

```csharp
public class MyListNew<T> : IEnumerable<T>
{
    int m_count = 0;
    T[] m_values;

    public MyListNew(int capacity)
    {
        m_values = new T[capacity];
    }

    public void Add(T value)
    {
        m_values[m_count] = value;
        m_count++;
    }

    public T this[int index]
    {
        get { return m_values[index]; }
        set { m_values[index] = value; }
    }

    public int Count { get { return m_count; } }

    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }

    public IEnumerator<T> GetEnumerator()
    {
        for (int index = 0; index < m_count; index++)
        {
            yield return m_values[index];
        }
    }

    public IEnumerable<T> ReversedItems()
    {
        for (int index = m_count - 1; index >= 0; index--)
        {
            yield return m_values[index];
        }
    }
}
```

这非常直接，但有两个小注意事项：

*   除了实现泛型版本的`GetEnumerator()`之外，你还需要显式实现非泛型版本（参见粗体代码）。这使得不支持泛型的语言也能遍历你的类。
*   需要使用`using System.Collections;`语句才能使用非泛型的`IEnumerable`类型。

## 迭代器与资源管理

迭代器可能持有宝贵的资源，例如数据库连接或文件。当迭代器完成时，释放该资源将非常有用。事实上，如果枚举器实现了`IDisposable`，`foreach`语句将通过调用`Dispose()`来确保资源被释放。

迭代器本身也发挥了作用。考虑以下代码：

```csharp
class ByteStreamer
{
    string m_filename;
    public ByteStreamer(string filename)
    {
        m_filename = filename;
    }

    public IEnumerator<byte> GetEnumerator()
    {
        using (FileStream stream = File.Open(m_filename, FileMode.Open))
        {
```

# 第 19 章
## 字符串

```csharp
yield return (byte) stream.ReadByte();

}

}

}
```

这看起来就像使用 `using` 语句的常规模式。编译器会处理 `stream` 实例所需的任何清理工作，并确保在枚举结束时调用 `Dispose()` 时执行这些清理。

然而，这并不适用于异常处理；`yield return` 只能出现在没有 `catch` 块的 `try` 块中。它绝不能出现在 `catch` 或 `finally` 块中。

¹ 选择使用 `this` 作为关键字曾引发一些争议，但之所以选择它，是因为没有更明显的更好选择，并且重用现有关键字不会占用开发者希望在其他地方使用的名称。

² 我见过一些情况，一个不像数组的类实现了一个索引器，而不是一个接受整数参数的方法。这非常奇怪且难以理解。

³ 这有点过于简化了。如果 `IEnumerator` 实现了 `IDisposable`，编译器会将枚举包装在一个 `try-finally` 语句中，以确保调用 `Dispose` 方法。稍后会详细介绍。

⁴ 但我们做到了。而且我们还得跋涉过齐腰深的雪堆才能到达办公室，我们的字符只有 7 位（最后一部分实际上是真的）。

⁵ 这里涉及大量的代码生成魔法。我建议使用反编译器来查看生成的代码。

C# 中的所有字符串都是公共语言运行时中 `System.String` 类型的实例。因此，有许多可用于处理字符串的内置操作。例如，`String` 类定义了一个索引器函数，可用于遍历字符串中的字符。

```csharp
using System;

class Test
{
    public static void Main()
    {
       string s = "Test String";
       for (int index = 0; index < s.Length; index++)
       {
            Console.WriteLine("Char: {0}", s[index]);
       }
    }
}
```

### 操作

`string` 类是一个不可变类型的示例，这意味着字符串中包含的字符不能被字符串的使用者修改。`string` 类执行的所有对输入字符串进行修改的操作，都会返回字符串的修改版本，而不是修改调用该方法的实例。示例如下：

```csharp
string s = "Test String";
s.Replace("Test", "Best");
Console.WriteLine(s);
```

这段代码获取字符串，将 `Test` 替换为 `Best`，然后丢弃了结果。你应该这样写：

```csharp
s = s.Replace("Test", "Best");
```

不可变类型用于创建具有值语义的引用类型（换句话说，其行为有点像值类型）。

`String` 类支持表 19-1 和 19-2 中所示的比较和搜索方法。

表 19-1. 字符串比较和搜索方法

| 项目 | 描述 |
| --- | --- |
| `Compare()` | 比较两个字符串 |
| `CompareOrdinal()` | 使用序号比较比较两个字符串区域 |
| `CompareTo()` | 将当前实例与另一个实例进行比较 |
| `EndsWith()` | 确定字符串末尾是否存在子字符串 |
| `StartsWith()` | 确定字符串开头是否存在子字符串 |
| `IndexOf()` | 返回子字符串首次出现的位置 |
| `IndexOfAny()` | 返回字符串中任意字符首次出现的位置 |
| `LastIndexOf()` | 返回子字符串最后一次出现的位置 |
| `LastIndexOfAny()` | 返回字符串中任意字符最后一次出现的位置 |

`String` 类支持表 19-2 中的修改方法，所有这些方法都返回一个新的字符串实例。

表 19-2. 字符串修改方法

| 项目 | 描述 |
| --- | --- |
| `Concat()` | 连接两个或多个字符串或对象。如果传递的是对象，则会调用它们的 `ToString()` 函数。 |
| `CopyTo()` | 将指定数量的字符从此字符串中的某个位置复制到数组中。 |
| `Insert()` | 返回一个新字符串，其中在指定位置插入了子字符串。 |
| `Join()` | 连接字符串数组，在每个数组元素之间插入分隔符。 |
| `Normalize()` | 将字符串规范化为 Unicode 形式。 |
| `PadLeft()` | 在字段中右对齐字符串。 |
| `PadRight()` | 在字段中左对齐字符串。 |
| `Remove()` | 从字符串中删除字符。 |
| `Replace()` | 将所有出现的某个字符替换为另一个字符。 |
| `Split()` | 通过在字符串中每次出现一个或多个字符的位置进行拆分，创建一个字符串数组。 |
| `Substrng()` | 从字符串中提取子字符串。 |
| `ToLower()` | 返回字符串的小写版本。 |
| `ToUpper()` | 返回字符串的大写版本。 |
| `Trim()` | 从字符串中移除空白字符。 |
| `TrimEnd()` | 从字符串末尾移除一串字符。 |
| `TrimStart()` | 从字符串开头移除一串字符。 |

### 字符串字面量

字符串字面量在第 32 章中描述。

### 字符串编码与转换

C# 字符串始终是 Unicode 字符串。仅在 .NET 世界中操作时，这大大简化了字符串的处理。

不幸的是，有时需要处理其他类型字符串的繁琐细节，尤其是在处理旧版应用程序生成的文本文件时。`System.Text` 命名空间包含一些类，可用于在字节数组和字符编码（如 ASCII、Unicode、UTF7 或 UTF8）之间进行转换。每种编码都封装在一个类中，例如 `ASCIIEncoding`。

要从字符串转换为字节块，需要调用编码类上的 `GetEncoder()` 方法来获取一个 `Encoder`，然后使用它进行编码。类似地，要从字节块转换为特定编码，需要调用 `GetDecoder()` 来获取一个解码器。

### 将对象转换为字符串

内置类型重写了 `object.ToString()` 函数，以提供一种简单的方法将值转换为其字符串表示形式。调用 `ToString()` 会生成值的默认表示形式；可以通过调用 `String.Format()` 获得不同的表示形式。有关格式化的更多信息，请参见第 39 章中的格式化部分。

### 示例

`split` 函数可用于在分隔符处将字符串拆分为子字符串。

```csharp
using System;

class Test
{
    public static void Main()
    {
       string s = "Oh, I hadn't thought of that";
       char[] separators = new char[] {' ', ','};
       foreach (string sub in s.Split(separators))
       {
            Console.WriteLine("Word: {0}", sub);
       }
    }
}
```

此示例生成以下输出：

```
Word: Oh
Word:
Word: I
Word: hadn't
Word: thought
Word: of
Word: that
```

`separators` 字符数组定义了字符串将依据哪些字符进行拆分。`Split()` 函数返回一个字符串数组，而 `foreach` 语句会遍历该数组并将其打印出来。

在这个例子中，输出结果并不特别实用，因为 `","` 字符串被拆分了两次。这个问题可以通过使用正则表达式类来解决。

## StringBuilder

虽然可以使用 `String.Format()` 函数基于其他字符串的值来创建字符串，但它未必是组装字符串最高效的方式。运行时提供了 `StringBuilder` 类来简化这一过程。

`StringBuilder` 类支持 表 19-3 和 表 19-4 中描述的属性和方法。

表 19-3. StringBuilder 属性

| 属性 | 描述 |
| --- | --- |
| `Capacity` | 获取或设置 `StringBuilder` 可容纳的字符数。 |
| `[]` | `StringBuilder` 索引器用于获取或设置指定位置的字符。 |
| `Length` | 获取或设置长度。 |
| `MaxCapacity` | 获取 `StringBuilder` 的最大容量。 |

表 19-4 . StringBuilder 方法

| 方法 | 描述 |
| --- | --- |
| `Append()` | 追加对象的字符串表示形式 |
| `AppendFormat()` | 使用对象的特定格式字符串追加对象的字符串表示形式 |
| `EnsureCapacity()` | 确保 `StringBuilder` 有足够的空间容纳特定数量的字符 |
| `Insert()` | 在指定位置插入指定对象的字符串表示形式 |
| `Remove()` | 移除指定字符 |
| `Replace()` | 将所有实例的字符替换为新字符 |

以下示例演示了如何使用 `StringBuilder` 类从单独的字符串创建字符串：

```csharp
using System;
using System.Text;

class Test
{
    public static void Main()
    {
       string s = "I will not buy this record, it is scratched";
       char[] separators = new char[] {' ', ','};
       StringBuilder sb = new StringBuilder();
       int number = 1;
       foreach (string sub in s.Split(separators))
       {
            sb.AppendFormat("{0}: {1} ", number++, sub);
       }
       Console.WriteLine("{0}", sb);
    }
}
```

这段代码将创建一个带有编号单词的字符串，并生成以下输出：

```
1: I 2: will 3: not 4: buy 5: this 6: record 7: 8: it 9: is 10: scratched
```

由于对 `split()` 的调用同时指定了空格和逗号作为分隔符，它会认为逗号和后面的空格之间有一个单词，从而导致出现一个空条目。

## 正则表达式

如果 `String` 类中的搜索函数不够强大，`System.Text` 命名空间包含一个名为 `Regex` 的正则表达式类。正则表达式为执行搜索和/或替换功能提供了一种非常强大的方法。

虽然本节提供了一些使用正则表达式的示例，但对其的详细描述超出了本书的范围。MSDN 文档中有大量关于正则表达式的信息。市面上有几本关于正则表达式的书籍，该主题在大多数关于 Perl 的书籍中也有涉及。*精通正则表达式（第三版）*（O'Reilly，2006 年）作者 Jeffrey Friedl 和 *正则表达式食谱：问题解决方案方法*（Apress，2004 年）作者 Nathan A. Good 是两本极佳的参考书。

正则表达式类使用了一种相当有趣的技术来获得最佳性能。它不是为每次匹配都解释正则表达式，而是动态编写一个短程序来实现正则表达式匹配，然后运行该代码。¹

之前使用 `Split()` 的示例可以修改为使用正则表达式（而不是单个字符）来指定拆分方式。这将消除前一个示例中发现的空白单词。

```csharp
// file: regex.cs
using System;
using System.Text.RegularExpressions;

class Test
{
    public static void Main()
    {
       string s = "Oh, I hadn't thought of that";
       Regex regex = new Regex(@" |, ");
       char[] separators = {' ', ','};
       foreach (string sub in regex.Split(s))
       {
            Console.WriteLine("Word: {0}", sub);
       }
    }
}
```

此示例生成以下输出：

```
Word: Oh
Word: I
Word: hadn't
Word: thought
Word: of
Word: that
```

在正则表达式中，字符串要么按空格拆分，要么按逗号后跟空格进行拆分。

### 正则表达式选项

创建正则表达式时，可以指定多个选项来控制匹配的执行方式（参见 表 19-5）。`Compiled` 选项对于加速多次使用同一正则表达式的搜索特别有用。

表 19-5. 正则表达式选项

| 选项 | 描述 |
| --- | --- |
| `Compiled` | 将正则表达式编译为自定义实现，以便匹配更快 |
| `ExplicitCapture` | 指定唯一有效的捕获是命名捕获 |
| `IgnoreCase` | 执行不区分大小写的匹配 |
| `IgnorePatternWhitespace` | 从模式中移除未转义的空白以允许 # 注释 |
| `Multiline` | 更改 `^` 和 `$` 的含义，使它们匹配任何行的开头或结尾，而不是整个字符串的开头或结尾 |
| `RightToLeft` | 从右向左执行搜索，而不是从左向右 |
| `Singleline` | 单行模式，其中 `.` 匹配任何字符，包括 `\n` |

## 更复杂的解析

使用正则表达式来改进 `Split()` 的功能并不能真正展示其强大之处。以下示例使用正则表达式来解析一个 IIS 日志文件。该日志文件看起来像这样：

```
#Software: Microsoft Internet Information Server 4.0
#Version: 1.0
#Date: 1999-12-31 00:01:22
#Fields: time c-ip cs-method cs-uri-stem sc-status
00:01:31 157.56.214.169 GET /Default.htm 304
00:02:55 157.56.214.169 GET /docs/project/overview.htm 200
```

以下代码将把它解析成更有用的形式：

```csharp
// file = logparse.cs
// compile with: csc logparse.cs
using System;
using System.Net;
using System.IO;
using System.Text.RegularExpressions;
using System.Collections;

class Test
{
    public static void Main(string[] args)
    {
       if (args.Length == 0) // 我们需要一个文件来解析
       {
            Console.WriteLine("未指定日志文件。");
       }
       else
       {
            ParseLogFile(args[0]);
       }
    }

    public static void ParseLogFile(string filename)
    {
       if (!System.IO.File.Exists(filename))
       {
            Console.WriteLine ("指定的文件不存在。");
       }
       else
       {
            FileStream f = new FileStream(filename, FileMode.Open);
```

```
StreamReader stream = new StreamReader(f);

string line;

line = stream.ReadLine();    // 标题行

line = stream.ReadLine();    // 版本行

line = stream.ReadLine();    // 日期行

Regex regexDate = new Regex(@"\:\s(? < date > [^\s]+)\s");

Match match = regexDate.Match(line);

string date = "";

if (match.Length != 0)
{
    date = match.Groups["date"].ToString();
}

line = stream.ReadLine();    // 字段行

Regex regexLine =
    new Regex(       // 匹配数字或:
            @"(? < time > (\d|\:)+)\s" +
                // 匹配数字或.
        @"(? < ip > (\d|\.)+)\s" +
                // 匹配任何非空白字符
        @"(? < method > \S+)\s" +
                // 匹配任何非空白字符
        @"(? < uri > \S+)\s" +
                // 匹配任何非空白字符
        @"(? < status > \d+)");
    // 逐行读取，为每一行添加一个
    // IISLogRow 对象
while ((line = stream.ReadLine()) != null)
{
    //Console.WriteLine(line);
    match = regexLine.Match(line);
    if (match.Length != 0)
    {
       Console.WriteLine("日期: {0} {1}", date,
                         match.Groups["time"]);
       Console.WriteLine("IP 地址: {0}",
                         match.Groups["ip"]);
       Console.WriteLine("方法: {0}",
                         match.Groups["method"]);
       Console.WriteLine("状态: {0}",
                         match.Groups["status"]);
       Console.WriteLine("URI: {0}\n",
                         match.Groups["uri"]);
    }
}
f.Close();
}
}
}
```

这段代码的总体结构应该很熟悉。本示例中使用了两个正则表达式。日期字符串和用于匹配它的正则表达式如下：

```
#Date: 1999-12-31 00:01:22

\:\s(? < date > [^\s]+)\s
```

在代码中，正则表达式通常使用逐字字符串语法编写，因为正则表达式语法也使用反斜杠字符。如果将正则表达式分解为单独的元素，则最容易阅读。以下匹配冒号（`:`）：

```
\:
```

需要反斜杠（`\`），因为单独的冒号有其他含义。以下匹配单个空白字符（制表符或空格）：

```
\s
```

在下面一行中，`? < date >` 为将要匹配的值命名，以便稍后提取：

```
(? < date > [^\s]+)
```

`[^\s]` 被称为*字符组*，其中 `^` 字符表示“不包含以下任何字符”。因此，该组匹配任何非空白字符。最后，`+` 字符表示匹配前一个描述（非空白字符）的一次或多次出现。括号用于界定如何匹配提取的字符串。在前面的示例中，表达式的这一部分匹配 `1999-12-31`。

为了更精确地匹配，可以使用 `\d`（数字）说明符，整个表达式可以写成如下形式：

```
\:\s(? < date > \d\d\d\d-\d\d-\d\d)\s
```

这涵盖了简单的正则表达式。一个更复杂的正则表达式用于匹配日志文件的每一行。由于行的规律性，也可以使用 `Split()`，但这不够具有说明性。正则表达式的子句如下：

```
(? < time > (\d|\:)+)\s      // 匹配数字或: 以提取时间
(? < ip > (\d|\.)+)\s       // 匹配数字或. 以获取 IP 地址
(? < method > \S+)\s         // 任何非空白字符用于方法
(? < uri > \S+)\s            // 任何非空白字符用于 uri
(? < status > \d+)           // 任何数字用于状态
```

¹ 该程序使用 .NET 中间语言编写——与 C# 编译时输出的语言相同。有关其工作原理的信息，请参见第 36 章。

## 第 20 章

![image](img/frontdot.jpg)

### 枚举

当程序中的值只能具有一组特定的值时，枚举非常有用。例如，当控件仅支持四种颜色，或网络数据包仅支持两种协议时，可以使用枚举。

#### 线条样式枚举

在以下示例中，一个线条绘制类使用枚举来声明它可以绘制的线条样式：

```
using System;

public class Draw
{
    public enum LineStyle
    {
       Solid,
       Dotted,
       DotDash,       // 尾随逗号是可选的
    }

    public void DrawLine(int x1, int y1, int x2, int y2, LineStyle lineStyle)
    {
       switch (lineStyle)
       {
            case LineStyle.Solid:
                // 绘制实线
                break;
            case LineStyle.Dotted:
                // 绘制虚线
                break;
            case LineStyle.DotDash:
                // 绘制点划线
                break;
            default:
                throw(new ArgumentException("无效的线条样式"));
       }
    }
}

class Test
{
    public static void Main()
    {
       Draw draw = new Draw();
       draw.DrawLine(0, 0, 10, 10, Draw.LineStyle.Solid);
       draw.DrawLine(5, 6, 23, 3, (Draw.LineStyle) 35);
    }
}
```

# 枚举

`LineStyle` 枚举定义了可以为该枚举指定的值，然后在函数调用中使用相同的枚举来指定要绘制的线条类型。

虽然枚举确实可以防止意外指定枚举范围之外的值，但可以为枚举指定的值并不限于枚举声明中指定的标识符。对 `DrawLine()` 的第二次调用是合法的，因此传入函数的枚举值仍然需要验证，以确保它在有效值的范围内。¹ 如果参数无效，`Draw` 类会抛出无效参数异常。

## 枚举基类型

每个枚举都有一个基础类型，用于指定为该枚举分配多少存储空间。枚举的有效基础类型是 `byte`、`sbyte`、`short`、`ushort`、`int`、`uint`、`long` 和 `ulong`。如果未指定基础类型，则基础类型默认为 `int`。基础类型通过在枚举名称后列出基础类型来指定。

```
enum SmallEnum : byte
{
    A,
    B,
    C,
    D
}
```

如果大小是一个考虑因素，或者条目数量可能超过 `int` 的可能值数量，则指定基础类型会很有用。

## 初始化

默认情况下，枚举中第一个成员的值被设置为 `0`，后续每个成员的值依次递增。也可以为成员名称指定特定的值。

```
enum Values
{
    A = 1,
    B = 5,
    C = 3,
    D = 42
}
```

只要计算所依赖的值已在枚举中定义，也可以使用计算值。

```
enum Values
{
    A = 1,
    B = 2,
    C = A + B,
    D = A * C + 33
}
```

如果声明的枚举中没有 `0` 值，可能会导致问题。

```
enum Values
{
    A = 1,
    B = 2,
    C = A + B,
    D = A * C + 33
}

class Test
{
    public static void Member(Values value)
    {
       // 在此处进行一些处理
    }

    public static void Main()
    {
       Values value = 0;
       Member(value);
    }
}
```

在这种情况下，`Member()` 被调用时传入了一个未定义的值，程序可能会表现出未定义的行为。² 许多开发者会添加：

```
`None` = `0,`
```

到他们所有的枚举中，以使这一点更明显。

前面的示例展示了一种经常让人困惑的行为：执行赋值时不会对枚举值进行验证。这意味着枚举变量可以被赋值为其基础类型允许的任何有效值。以下是有效代码的一个示例：

```
Values value = 1837102383
```

在编写使用枚举器的代码时，你必须考虑已定义值集合之外的值。通常通过使用 `Enum.IsDefined()` 方法来实现这一点。

## 位标志枚举

通过为每个位指定不同的位值，枚举也可以用作位标志。以下是一个典型的定义：

```
using System;

[Flags]
enum BitValues : uint
{
    NoBits = 0,
    Bit1 = 0x00000001,
    Bit2 = 0x00000002,
    Bit3 = 0x00000004,
    Bit4 = 0x00000008,
    Bit5 = 0x00000010,
    AllBits = 0xFFFFFFFF
}

class Test
{
    public static void Member(BitValues value)
    {
       // 在此处进行一些处理
    }

    public static void Main()
    {
       Member(BitValues.Bit1 | BitValues.Bit2);
    }
}
```

枚举定义前的 `[Flags]` 属性用于让设计器和浏览器能够为标志枚举呈现不同的界面。在这样的枚举中，允许用户将多个位进行 `OR` 运算是合理的，而对于非标志枚举则没有意义。

`Main()` 函数将两个位值进行 `OR` 运算，然后将结果值传递给成员函数。

## 转换

枚举类型可以使用显式转换转换为其基础类型，反之亦然。

```
enum Values
{
    A = 1,
    B = 5,
    C = 3,
    D = 42
}

class Test
{
    public static void Main()
    {
       Values v = (Values) 2;
       int ival = (int) v;
    }
}
```

字面量 `0` 可以通过一种特殊的隐式转换转换为枚举类型，而无需强制转换。允许这样做是为了能够编写以下代码：

```
public void DoSomething(BitValues bv)
{
    if (bv == 0)
    {
    }
}
```

如果没有隐式转换，`if` 语句必须写成如下形式：

```
if (bv == (BitValues) 0)
```

对于这个例子来说还好，但如果枚举嵌套在层次结构深处，在实际使用中可能会相当繁琐。

```
if (bv == (CornSoft.PlotLibrary.Drawing.LineStyle.BitValues) 0)
```

这需要输入很多内容。

## `System.Enum` 类型

与其他预定义类型一样，`Enum` 类型提供了一些方法，使得 C# 中的枚举比 C++ 中的枚举有用得多。

首先，`ToString()` 函数被重写，以返回枚举值的文本名称，因此可以执行以下操作：

```
using System;

enum Color
{
    Red,
    Green,
    Yellow
}

public class Test
{
    public static void Main()
    {
       Color c = Color.Red;
       Console.WriteLine("c is {0}", c);
    }
}
```

该示例输出：

```
c is Red
```

而不仅仅是给出 `Color.red` 的数字等效值。还可以执行其他操作。

```
using System;

enum Color
{
    Red,
    Green,
    Yellow
}

public class Test
{
    public static void Main()
    {
       Color c = Color.Red;
       // 枚举值和名称
       foreach (int i in Enum.GetValues(c.GetType()))
       {
            Console.WriteLine("Value: {0} ({1})", i, Enum.GetName(c.GetType(), i));
       }
       // 或者仅名称
       foreach (string s in Enum.GetNames(c.GetType()))
       {
            Console.WriteLine("Name: {0}", s);
       }
       // 从字符串获取枚举值，忽略大小写
       c = (Color) Enum.Parse(typeof(Color), "Red", true);
       Console.WriteLine("string value is: {0}", c);
       // 检查特定值是否为已定义的枚举成员
       bool defined = Enum.IsDefined(typeof(Color), 5);
       Console.WriteLine("5 is a defined value for Color: {0}", defined);
    }
}
```

此示例的输出如下：

```
Value: 0 (Red)
Value: 1 (Green)
Value: 2 (Yellow)
Name: Red
Name: Green
Name: Yellow
string value is: Red
5 is a defined value for Color: False
```

# 特性

在此示例中，可以从枚举中获取枚举常量的值和/或名称，并且可以将值的字符串名称转换为枚举值。最后，检查一个值是否与某个已定义的常量相同。

> ¹ 请参阅本章后面关于 `System.Enum` 类的描述，了解处理此情况的另一种方法。
> ² 可能会发生错误的事情，程序可能会崩溃，你的猫的毛可能会掉光——诸如此类的事情。
> ³ 如果枚举不是标志枚举，这足以检查其有效性。如果是标志枚举，则需要做更多工作。

## 特性的概念

在大多数编程语言中，某些信息通过声明来表达，而其他信息则通过代码来表达。例如，在以下类成员声明中：

```csharp
public int Test;
```

编译器和运行时将为整数变量预留空间，并设置其可访问性，使其在任何地方都可见。这是声明性信息的一个示例；它之所以好，是因为表达简洁，并且编译器为你处理了细节。

通常，可以使用的声明性信息类型由语言设计者预定义，并且语言用户无法扩展。例如，想要将特定数据库字段与类的字段关联起来的用户，必须发明一种在语言中表达该关系的方法、一种存储该关系的方法以及一种在运行时访问该信息的方法。在像 C++ 这样的语言中，可以定义一个宏，将信息存储在作为对象一部分的字段中。这样的方案是可行的，但容易出错且不通用。而且它们也很丑陋。

.NET 运行时支持特性，特性仅仅是放置在源代码元素（如类、成员、参数等）上的注释。特性可用于更改运行时的行为、提供关于对象的事务信息，或向设计器传达组织信息。特性信息与元素的元数据一起存储，并且可以在运行时通过称为*反射*的过程轻松检索。

C# 使用条件特性来控制何时调用成员函数。条件特性的用法如下所示：

```csharp
using System.Diagnostics;

class Test
{
    [Conditional("DEBUG")]
    public void Validate()
    {
    }
}
```

虽然可以编写自己的自定义特性，但大多数程序员使用预定义特性的频率远高于编写自己的特性。

## 使用特性

假设跟踪对类执行的代码审查非常重要，这样你就可以确定代码审查何时完成。代码审查信息可以存储在数据库中，这样可以方便地查询状态；也可以存储在注释中，这样可以方便地同时查看代码和信息。

或者，也可以使用特性，它能够同时支持这两种访问方式。

为此，需要一个特性类。特性类定义了特性的名称、创建方式以及将要存储的信息。定义特性类的具体细节将在“创建自己的特性”一节中介绍。

特性类将如下所示：

```csharp
using System;

[AttributeUsage(AttributeTargets.Class)]
public class CodeReviewAttribute: System.Attribute
{
    public CodeReviewAttribute(string reviewer, string date)
    {
       m_reviewer = reviewer;
       m_date = date;
    }

    public string Comment
    {
       get { return(m_comment); }
       set { m_comment = value; }
    }

    public string Date
    {
       get { return(m_date); }
    }

    public string Reviewer
    {
       get { return(m_reviewer); }
    }

    string m_reviewer;
    string m_date;
    string m_comment;
}

[CodeReview("Eric", "01-12-2000", Comment = "Bitchin' Code")]
class Complex
{
}
```

类前面的 `AttributeUsage` 特性指定此特性只能放置在类上。当特性用于程序元素时，编译器会检查该特性在该程序元素上的使用是否被允许。

特性的命名约定是在类名的末尾附加 `Attribute`。这使得更容易区分哪些类是特性类，哪些类是普通类。所有特性都必须派生自 `System.Attribute`。

该类定义了一个构造函数，该构造函数接受审查者和日期作为参数，并且还具有公共字符串属性 `Comment`。

当编译器遇到类 `Complex` 上的特性使用时，它首先查找一个派生自 `Attribute` 且名为 `CodeReview` 的类。如果没有找到，它会接着查找一个名为 `CodeReviewAttribute` 的类，然后找到了。

接下来，它会检查该特性是否允许用于此用途（在类上）。

然后，它会检查是否存在与你在特性使用中指定的参数相匹配的构造函数。如果找到，就会创建该对象的一个实例——使用指定的值调用构造函数。

如果有命名参数，它会将参数名称与特性类中的字段或属性进行匹配，然后将该字段或属性设置为指定的值。

完成此操作后，特性类的当前状态将被保存到为其指定的程序元素的元数据中。

至少，*逻辑上*是这样发生的。实际上，它只是*看起来*是这样发生的；有关其实现方式的描述，请参阅“特性序列化”侧边栏。

### 特性序列化

有几个原因说明它实际上并不像描述的那样工作，这些原因与性能有关。要让编译器实际创建特性对象，需要运行 .NET 运行时环境，因此每次编译都必须启动该环境，并且每个编译器都必须作为托管可执行文件运行。

此外，对象创建并不是必需的，因为你只是要存储信息。

因此，编译器会验证它*可以*创建对象、调用构造函数并为任何命名参数设置值。然后，特性参数被序列化¹ 成一块二进制信息，该信息与对象的元数据一起存放。

### 更多细节

某些特性在给定的元素上只能使用一次。其他特性，称为*多用*特性，可以使用多次。例如，这可以用于将多个不同的安全特性应用于单个类。特性的文档将描述该特性是单次使用还是多次使用。

在大多数情况下，很明显特性适用于特定的程序元素。但是，请考虑以下情况：

```csharp
using System.Runtime.InteropServices;

class Test
{
    [return: MarshalAs(UnmanagedType.LPWStr)]
    public static extern string GetMessage();
}
```

在大多数情况下，该位置的特性将应用于成员函数，但此特性实际上与返回类型相关。编译器如何区分呢？

有几种情况可能会发生这种情况。
*   方法 vs. 返回值
*   事件 vs. 字段或属性
*   委托 vs. 返回值
*   属性 vs. 访问器 vs. getter 的返回值 vs. setter 的 `value` 参数

对于这些情况中的每一种，总有一种情况比另一种情况更常见，并且它成为默认情况。要为非默认情况指定特性，必须指定特性所应用的元素。

```csharp
using System.Runtime.InteropServices;

class Test
{
    [return: MarshalAs(UnmanagedType.LPWStr)]
    public static extern string GetMessage();
}
```

`return:` 表示此特性应应用于返回值。

即使没有歧义，也可以指定元素。表 21-1 描述了这些标识符。

**表 21-1. 特性标识符**

| 说明符 | 描述 |
| --- | --- |
| `assembly` | 特性应用于程序集。 |
| `module` | 特性应用于模块。 |
| `type` | 特性应用于类或结构。 |
| `method` | 特性应用于方法。 |
| `property` | 特性应用于属性。 |
| `event` | 特性应用于事件。 |
| `field` | 特性应用于字段。 |
| `param` | 特性应用于参数。 |
| `return` | 特性应用于返回值。 |

应用于程序集或模块的特性必须出现在任何 `using` 子句之后和任何代码之前。

```csharp
using System;

[assembly:CLSCompliant(true)]
class Test
{
    Test() {}
}
```

# 创建自己的特性

要定义特性类并在运行时反射它们，还需要考虑几个问题。本节将讨论在设计特性时需要考虑的一些事项。

编写特性时需要确定两个主要事项。第一个是特性可以应用到的程序元素，第二个是特性将存储的信息。

## 特性用法

将 `AttributeUsage` 特性放在特性类上可以控制该特性可以在何处使用。该特性的可能值在 `AttributeTargets` 枚举中定义，并在表 21-2 中描述。

表 21-2. `AttributeTargets` 值

| 用法 | 含义 |
| --- | --- |
| `Assembly` | 程序集 |
| `Module` | 当前程序文件 |
| `Class` | 类 |
| `Struct` | 结构体 |
| `Enum` | 枚举器 |
| `Constructor` | 构造函数 |
| `Method` | 方法（成员函数） |
| `Property` | 属性 |
| `Field` | 字段 |
| `Event` | 事件 |
| `Interface` | 接口 |
| `Parameter` | 方法参数 |
| `ReturnValue` | 方法返回值 |
| `Delegate` | 委托 |
| `All` | 任意位置 |
| `ClassMembers` | 类、结构体、枚举、构造函数、方法、属性、字段、事件、委托、接口 |

作为 `AttributeUsage` 特性的一部分，可以指定上述值之一，或通过 `OR` 运算组合成一个列表。

`AttributeUsage` 特性还用于指定某个特性是单次使用还是多次使用。这是通过命名参数 `AllowMultiple` 实现的。这样的特性示例如下：

```
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Event, AllowMultiple = true)]
```

## 特性参数

特性要存储的信息应分为两组：每次使用都必须提供的信息，以及可选信息。

每次使用都必须提供的信息应通过特性类的构造函数获取。这强制用户在使用特性时必须指定所有参数。

可选项目应作为命名参数实现，允许用户指定合适的可选项目。

如果某个特性有多种创建方式，且所需信息不同，可以为每种用法声明单独的构造函数。不要将单独的构造函数用作可选项目的替代方案。

## 特性参数类型

特性的序列化格式仅支持 .NET 运行时类型的一个子集，因此只有某些类型可用作特性参数。允许的类型如下：

*   `bool`、`byte`、`char`、`double`、`float`、`int`、`long`、`short`、`string`
*   `object`
*   `System.Type`
*   具有公共可访问性的 `enum`（不能嵌套在非公共类型内部）
*   上述类型的一维数组

## 获取特性值

一旦在代码上定义了特性，能够找到这些特性的值就很有用。这可以通过反射来实现。

以下代码展示了一个特性类、该特性在类上的应用，以及通过反射检索该特性的过程：

```
using System;
using System.Reflection;

[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class CodeReviewAttribute: System.Attribute
{
    public CodeReviewAttribute(string reviewer, string date)
    {
       m_reviewer = reviewer;
       m_date = date;
    }
    public string Comment
    {
       get { return(m_comment); }
       set { m_comment = value; }
    }
    public string Date
    {
       get { return(m_date); }
    }
    public string Reviewer
    {
       get { return(m_reviewer); }
    }
    string m_reviewer;
    string m_date;
    string m_comment;
}

[CodeReview("Eric", "01-12-2000", Comment = "Bitchin' Code")]
[CodeReview("Gurn", "01-01-2000", Comment = "Revisit this section")]
class Complex
{
}

class Test
{
    public static void Main()
    {
        Type type = typeof(Complex);
        foreach (CodeReviewAttribute att in
                    type.GetCustomAttributes(typeof(CodeReviewAttribute), false))
        {
            Console.WriteLine("Reviewer: {0}", att.Reviewer);
            Console.WriteLine("Date: {0}", att.Date);
            Console.WriteLine("Comment: {0}", att.Comment);
        }
    }
}
```

`Main()` 函数首先获取与 `Complex` 类型关联的类型对象。然后，它遍历附加到该类型的所有 `CodeReviewAttribute` 特性，并输出这些值。

或者，代码可以通过在调用 `GetCustomAttributes()` 时省略类型参数来获取所有特性。

```
foreach (object o in type.GetCustomAttributes(false))
{
    CodeReviewAttribute att = o as CodeReviewAttribute;
    if (att != null)
    {
        // 在此处写入值...
    }
}
```

此示例产生以下输出：

```
Reviewer: Eric
Date: 01-12-2000
Comment: Bitchin' Code
Reviewer: Gurn
Date: 01-01-2000
Comment: Revisit this section
```

在调用 `GetCustomAttributes` 时传入的 `false` 值告诉运行时忽略任何继承的特性。在这种情况下，这将忽略 `Complex` 基类上的任何特性。

在示例中，`Complex` 类型的类型对象是通过 `typeof` 获取的。也可以通过以下方式获取：

```
Complex c = new Complex();
Type t = c.GetType();
Type t2 = Type.GetType("Complex");
```

¹ 这个过程被称为`序列化`，以区别于序列化。

# 第 22 章

![image](img/frontdot.jpg)

## 委托、匿名方法和 Lambda 表达式

委托与接口类似，都指定了调用方和实现方之间的约定。委托不是指定一组方法，而只是指定单个函数的形式。此外，接口是在编译时创建的，是类型的固定方面，而委托是在运行时创建的，可用于在最初并非设计为协同工作的对象之间动态挂钩回调。

委托是 C# 中事件的基础，事件是 .NET Framework 使用的通用通知机制，它们将是下一章的主题。

匿名方法和 Lambda 表达式提供了两种替代方案，用于指定挂钩到委托的代码。

## 使用委托

委托的规范决定了函数的形式。要创建委托的实例，必须使用与该形式匹配的函数。委托有时被称为`安全函数指针`，这个类比不算差，但它们的作用远不止作为函数指针。

由于其动态特性，当用户可能想要更改行为时，委托非常有用。例如，如果一个集合类实现了排序，它可能希望支持不同的排序顺序。排序可以基于定义比较函数的委托来控制。

```
using System;

public class Container
```

# C# 委托示例

`Container` 类中定义的委托将两个待比较的对象作为参数，并返回一个整数来指定这两个对象的排序顺序。`Employee` 类中声明了两个与该委托匹配的静态函数，每个函数描述了一种不同的排序方式。

```csharp
{
    public delegate int CompareItemsCallback(object obj1, object obj2);

    public void Sort(CompareItemsCallback compare)
    {
        // 这不是真正的排序，只是展示内部循环代码可能的样子
        int x = 0;
        int y = 1;
        object item1 = m_arr[x];
        object item2 = m_arr[y];
        int order = compare(item1, item2);
    }

    object[] m_ arr = new object[1];    // 集合中的项
}

public class Employee
{
    public Employee(string name, int id)
    {
        m_name = name;
        m_id = id;
    }

    public static int CompareName(object obj1, object obj2)
    {
        Employee emp1 = (Employee) obj1;
        Employee emp2 = (Employee) obj2;
        return(String.Compare(emp1\. m_name, emp2\. m_name));
    }

    public static int CompareId(object obj1, object obj2)
    {
        Employee emp1 = (Employee) obj1;
        Employee emp2 = (Employee) obj2;
        if (emp1\. m_id > emp2\. m_id)
        {
            return(1);
        }
        else if (emp1\. m_id < emp2\. m_id)
        {
            return(−1);
        }
        else
        {
            return(0);
        }
    }

    string m_name;
    int m_id;
}

class Test
{
    public static void Main()
    {
        Container employees = new Container();
        // 在此处创建并添加一些员工
        // 创建用于按姓名排序的委托，并执行排序
        Container.CompareItemsCallback sortByName =
            new Container.CompareItemsCallback(Employee.CompareName);
        employees.Sort(sortByName);
        // employees 现在已按姓名排序
    }
}
```

当需要对容器进行排序时，可以传入一个描述应使用何种排序方式的委托，排序函数便会据此执行排序。¹

### 委托与实例成员

熟悉 C++ 的用户会发现委托与 C++ 函数指针有很多相似之处，但委托的功能远不止函数指针那么简单。

在处理 Windows 函数时，通常会传入一个函数指针，该指针在特定事件发生时被调用。由于 C++ 函数指针只能引用静态函数，而不能引用成员函数，²因此需要某种方式向函数传递一些状态信息，以便它知道该事件对应哪个对象。大多数函数通过传入一个指针来解决这个问题，该指针会被传递给回调函数。然后，该参数（至少在 C++ 中）会被转换为类实例，再处理事件。

在 C# 中，委托可以同时封装要调用的函数以及调用该函数的实例，因此无需额外的参数来携带实例信息。这也是一种类型安全机制，因为在指定要调用的函数的同时也指定了实例。

```csharp
using System;

public class User
{
    string m_name;

    public User(string name)
    {
       m_name = name;
    }

    public void Process(string message)
    {
       Console.WriteLine("{0}: {1}", m_name, message);
    }
}

class Test
{
    delegate void ProcessHandler(string message);

    public static void Main()
    {
       User user = new User("George");
       ProcessHandler handler = new ProcessHandler(user.Process);
       handler("Wake Up!");
    }
}
```

在此示例中，创建了一个指向 `User.Process()` 函数的委托，并关联了 `user` 实例，通过该委托进行的调用与直接调用 `user.Process()` 完全相同。

### 多播

如前所述，一个委托可以引用多个函数。基本上，委托封装了一个应按顺序调用的函数列表。`Delegate` 类提供了相关函数，可以接收两个委托并返回一个封装了这两者的委托，或者从一个委托中移除另一个委托。

要合并两个委托，可使用 `Delegate.Combine()` 函数。可以轻松修改上一个示例，使其调用多个函数。

```csharp
using System;

public class User
{
    string m_name;

    public User(string name)
    {
       m_name = name;
    }

    public void Process(string message)
    {
       Console.WriteLine("{0}: {1}", m_name, message);
    }
}

class Test
{
    delegate void ProcessHandler(string message);

    static public void Process(string message)
    {
       Console.WriteLine("Test.Process(\"{0}\")", message);
    }

    public static void Main()
    {
       User user = new User("George");
       ProcessHandler handler = new ProcessHandler(user.Process);
       handler = (ProcessHandler) Delegate.Combine(handler, new ProcessHandler(Process));
       handler("Wake Up!");
    }
}
```

现在调用 `handler` 会同时调用这两个委托。

然而，这种方法存在几个问题。首先，它不易理解。更重要的是，它在编译时不是类型安全的；`Delegate.Combine()` 的输入和返回类型都是 `Delegate`，因此在编译时无法知道这些委托是否兼容。

为了解决这些问题，C# 允许使用 `+=` 和 `-=` 运算符来调用 `Delegate.Combine()` 和 `Delegate.Remove()`，并确保类型兼容。示例中的调用修改如下：

```csharp
handler += new ProcessHandler(Process);
```

调用时，委托中封装的子委托会按照它们被添加到委托中的顺序同步调用。如果某个子委托抛出异常，则剩余的子委托将不会被调用。如果这种默认行为不符合需求，可以从委托中获取子委托列表（也称为*调用列表*），并直接调用每个子委托。可以使用以下代码代替：

```csharp
handler("Wake Up!");
```

如下所示：

```csharp
foreach (ProcessHandler subHandler in handler.GetInvocationList())
{
    try
    {
```

```markdown
# 委托的其他用法

除了用于事件处理外，委托还可以用于其他场景。例如，可以创建一个委托数组，并依次调用每个委托。

```csharp
subHandler("Wake Up!");
```

```csharp
catch (Exception e)
{
    // 在此处记录异常...
}
```

类似这样的代码也可用于实现“一票否决”式投票，即先调用所有委托以查看它们是否能够执行某个功能，如果全部同意，则再次调用它们。

需要调用多个函数的情况看似罕见，但在处理事件时却很常见，这将在第 23 章中介绍。

### 委托作为静态成员

这种方法的一个缺点是，想要使用排序功能的用户必须创建一个包含适当函数的委托实例。如果用户不必这样做就更好了，这可以通过将适当的委托定义为`Employee`的静态成员来实现。

```csharp
using System;

public class Container
{
    public delegate int CompareItemsCallback(object obj1, object obj2);

    public void Sort(CompareItemsCallback compare)
    {
        // 并非真正的排序，仅展示内部循环代码可能的样子
        int x = 0;
        int y = 1;
        object item1 = arr[x];
        object item2 = arr[y];
        int order = compare(item1, item2);
    }

    object[] arr = new object[1];    // 集合中的项
}

class Employee
{
    Employee(string name, int id)
    {
        m_name = name;
        m_id = id;
    }

    public static readonly Container.CompareItemsCallback SortByName =
        new Container.CompareItemsCallback(CompareName);

    public static readonly Container.CompareItemsCallback SortById =
        new Container.CompareItemsCallback(CompareId);

    public static int CompareName(object obj1, object obj2)
    {
        Employee emp1 = (Employee) obj1;
        Employee emp2 = (Employee) obj2;
        return(String.Compare(emp1.m_name, emp2.m_name));
    }

    public static int CompareId(object obj1, object obj2)
    {
        Employee emp1 = (Employee) obj1;
        Employee emp2 = (Employee) obj2;
        if (emp1.m_id > emp2.m_id)
        {
            return(1);
        }
        else if (emp1.m_id < emp2.m_id)
        {
            return(-1);
        }
        else
        {
            return(0);
        }
    }

    string m_name;
    int m_id;
}

class Test
{
    public static void Main()
    {
        Container employees = new Container();
        // 在此处创建并添加一些员工
        employees.Sort(Employee.SortByName);
        // employees 现在已按姓名排序
    }
}
```

这简单多了。`Employee`的用户无需知道如何创建委托——他们只需引用静态成员即可。

### 匿名方法

对于预先知道要执行哪些代码的场景（例如按钮事件处理程序），委托工作得很好。但在某些其他情况下，它们就不太适用了。例如，如果我有一个员工列表，想要找到第一个年龄超过 40 岁的员工，我需要执行类似以下的操作：

```csharp
class Employee
{
    public Employee(string name, int age, decimal salary)
    {
       Name = name;
       Age = age;
       Salary = salary;
    }
    public string Name { get; set; }
    public int Age { get; set; }
    public decimal Salary { get; set; }
}
class EmployeeFilterByAge
{
    int m_age;
    public EmployeeFilterByAge(int age)
    {
       m_age = age;
    }
    public bool OlderThan(Employee employee)
    {
       return employee.Age > m_age;
    }
}
```

`OlderThan()`方法可以传递给一个选择方法，如果员工年龄大于指定年龄，该方法将返回 true。然后可以在以下代码中使用它：

```csharp
List<Employee> employees = new List<Employee>();
employees.Add(new Employee("John", 33, 22000m));
employees.Add(new Employee("Eric", 42, 18000m));
employees.Add(new Employee("Michael", 33, 19500m));
EmployeeFilterByAge filterByAge = new EmployeeFilterByAge(40);
int index = employees.FindIndex(filterByAge.OlderThan);
```

这确实实现了我的需求，但我必须创建`EmployeeFilterByAge`类，这需要额外的时间和精力。我更希望有一种方式，能用更少的代码行来表达我想要的比较，并且能更清晰地表明我的意图。就像这样：

```csharp
int index = employees.FindIndex(
    delegate(Employee employee)
    {
       return employee.Age > 40;
    });
```

编译器会完成繁重的工作，将这几行代码转换为一个单独的类，其中包含一个可直接调用的委托。这种结构被称为*匿名委托*，是 C# 2.0 中一个受欢迎的新增特性。然而，仅仅为了表达条件，语法上还是略显冗余。

```
employee.Age > 40
```

这个问题在 C# 3.0 中通过引入 lambda 得到了解决。

### Lambda

术语 *lambda* 源自一种称为 *lambda 演算*的数学结构，它被广泛应用于许多函数式编程语言中。它提供了一种更简洁的函数表达方式。它将函数的声明简化为以下形式：

```
(parameters) => expression
```

以下方法接受一个整数参数，并返回该参数加一的值：

```csharp
int AddOne(int x)
{
    return x + 1;
}
```

用 lambda 表达，就变成了下面这样：

```csharp
(int x) => { return x + 1; }
```

lambda 语法支持一些简化形式。首先，如果可以根据编写 lambda 的上下文确定参数的类型，则可以省略类型。

```csharp
(x) => { return x + 1; }
```

如果函数只有一个参数，则可以省略括号。

```csharp
x => { return x + 1; }
```

最后，如果 lambda 主体所做的唯一事情就是返回一个值，则可以省略花括号和 `return` 语句。

```csharp
x => x + 1
```

这样你就得到了 lambda 表达式的最简版本。你可以重新审视之前对 `FindIndex()` 的调用，这次使用 lambda 而不是匿名委托。

```
## 实现

前面 lambda 的实现非常简单；编译器会创建以下方法：

```
private static bool MyAgeFilter(Employee employee)
{
    return employee.Age > 40;
}
```

不过，它不会将其命名为 `MyAgeFilter`。它会使用一个生成的名称，例如 `' <Example> b__0'`。

## 变量捕获

考虑以下代码：

```
List<Employee> employees = new List<Employee>();
employees.Add(new Employee("John", 33, 22000m));
employees.Add(new Employee("Eric", 42, 18000m));
employees.Add(new Employee("Michael", 32, 19500m));

int ageThreshold = 40;
Predicate<Employee> match = e => e.Age > ageThreshold;
ageThreshold = 30;

int index = employees.FindIndex(match);
Console.WriteLine(index);
```

这段代码会定位到 John（因为他的年龄大于 40），还是会定位到 Eric（因为他的年龄大于 32）？

这个问题的答案取决于 `ageThreshold` 在 lambda 表达式中的使用方式。在 lambda 表达式中，变量是被*捕获*的，这意味着表达式在求值时使用的是 `ageThreshold` 的当前值，而不是定义 lambda 时的值。因此，它会定位到 Eric。这种区别在 lambda 逃逸出当前作用域的情况下最为重要。

为了捕获变量，它会创建一个类。

```
class DisplayClass
{
    public int ageThreshold;
    public bool MyPredicate(Employee employee)
    {
       return employee.Age > ageThreshold;
    }
}
```

其用法大致⁵如下：

```
DisplayClass d = new DisplayClass();
d.ageThreadhold = 40;
Predicate<Employee> match = d.MyPredicate;
d.ageThreshold = 30;

int index = employees.FindIndex(match);
```

## 指南

对于 lambda，我推荐以下指南。

### 参数命名

Lambda 参数的命名应与对待其他参数一样谨慎。比较以下两个 lambda 的可读性：

```
int index = employees.FindIndex(employee => employee.Age > 40);
```

与这个：

```
int index = employees.FindIndex(x => x.Age > 40);
```

第一个显然更容易理解。当表达式涉及多个 lambda 时，这一点尤其重要。⁶

### 方法、匿名委托还是 Lambda？

C# 提供了三种选择；你应该使用哪种结构？

lambda 语法比匿名委托语法好得多，我认为没有理由再使用匿名委托，因此只剩下两种选择。在这两者之间选择是一种审美偏好，并且存在不同意见。以下是我的建议：

*   在将代码作为参数传递给另一个方法的任何地方，都使用 lambda。

*   使用方法来挂钩事件。

第二个建议有两个原因。第一个原因与取消订阅事件有关。

![image](img/sq.jpg) **注意** 在阅读本节之前，最好先阅读第 23 章。⁷

考虑以下代码：

```
Console.CancelKeyPress += (o, args) =>
    {
       Console.WriteLine("Boo");
       args.Cancel = true;
    };
Console.CancelKeyPress -= (o, args) =>
    {
       Console.WriteLine("Boo");
       args.Cancel = true;
    };
```

这看起来是标准的事件模式；第一个调用订阅事件，第二个调用取消订阅。它*确实*有点丑陋，因为你需要重写整个 lambda，但它有一个更严重的问题。

它不起作用。虽然这两个 lambda 看起来完全相同，但它们不会生成相同的委托实例，因此取消订阅事件的语句实际上什么也没做，⁸ 这很糟糕。

第二个原因是可读性。事件处理程序中的代码通常比本章中的简单表达式要多，这使得方法带来的额外语法显得不那么重要。在阅读代码时，能够看到参数的类型也是很好的。⁹ 如果你在一个方法的开头需要设置几个事件处理程序，最终所有的事件处理代码都会集中在一个方法中，这不利于可读性。最后，我发现没有处理程序代码干扰的订阅行更容易阅读。例如：

```
Console.CancelKeyPress += HandleControlC;
```

比等价的 lambda 版本易读得多。

¹ 嗯，如果它真的实现了的话，确实如此。

² 你可能会问，“那成员函数指针呢？” 成员函数确实做了类似的事情，但语法相当晦涩。C# 中的委托既更容易使用，功能也更强大。

³ 在这种用法中，该方法被称为*谓词*。

⁴ 我不太确定是否喜欢这种简化。代码写起来更简单了，但形式 `(int x) => { return x + 1; }` 比 `x => x + 1` 更清晰，至少在一开始是这样。

⁵ 为清晰起见，名称已作更改。

⁶ 你可能会看到大量代码仅使用 `x` 作为 lambda 参数。

⁷ 我在这里等你。

⁸ 你可以通过将 lambda 赋值给一个变量，并使用该变量进行订阅和取消订阅来获得所需的行为，但此时你已经非常接近使用方法的做法了。

⁹ 是的，你可以在 lambda 中指定参数名称，但几乎没人这么做。

## 第 23 章 事件

![image](img/frontdot.jpg)

第 22 章 讨论了如何使用委托来传递方法的引用，以便能够以通用的方式调用该方法。能够以这种方式调用方法在图形用户界面中非常有用，例如由 `System.Windows.Controls` 中的类提供的界面。使用委托构建这样的框架相当容易，但委托方法存在显著的局限性。事件消除了这些局限性。

### 一个使用委托的简单示例

以下是一个使用委托的简单示例：

```
using System;

public class Button
{
    public delegate void ClickHandler(object sender, EventArgs e);

    public ClickHandler Click;

    protected void OnClick()
    {
       if (Click != null)
       {
            Click(this, EventArgs.Empty);
       }
    }

    public void SimulateClick()
    {
       OnClick();
    }
}

class Test
{
    static public void ButtonHandler(object sender, EventArgs e)
    {
       Console.WriteLine("Button clicked");
    }

    public static void Main()
    {
       Button button = new Button();
       button.Click = ButtonHandler;
       button.SimulateClick();
    }
}
```

`Button` 类通过 `ClickHandler` 委托来指定可以挂钩的方法类型，然后可以将委托实例分配给事件，从而支持点击“事件”¹。`OnClick()` 方法随后调用此委托，一切工作正常——至少在这个简单案例中是这样。

在真实场景中，情况会变得更加复杂。在实际应用中，像这样的按钮会存在于一个窗体中，并且应用程序的多个组件可能都对按钮点击感兴趣。使用委托处理这个问题并不难，因为可以从单个委托实例调用多个方法。在前面的示例中，如果另一个类也希望在按钮被点击时被调用，可以使用 `+=` 运算符，如下所示：

```
button.Click += OtherMethodToCall;
```

![image](img/sq.jpg) **注意** 更多 lambda 示例，请参见第 29 章。
```

# C# 事件机制详解

## 问题引入：直接操作委托的隐患
不幸的是，如果另一个类不小心，它可能会执行以下操作：

```csharp
button.Click = OtherMethodToCall;
```

这很糟糕，因为这意味着 `ButtonHandler` 将被取消挂钩，只有新方法会被调用。

要从点击事件中取消挂钩，正确的做法是使用以下代码：

```csharp
button.Click -= OtherMethodToCall;
```

然而，可能会使用以下代码代替：

```csharp
button.Click = null;
```

这也是错误的。

我们需要某种方式来保护委托字段，使其只能通过 `+=` 和 `-=` 运算符进行访问。

## 解决方案一：添加和移除函数
一种方法是使委托字段成为私有字段，并编写几个可用于添加或移除委托的方法。

```csharp
using System;

public class Button
{
    public delegate void ClickHandler(object sender, EventArgs e);
    private ClickHandler click;

    public void AddClick(ClickHandler clickHandler)
    {
        click += clickHandler;
    }

    public void RemoveClick(ClickHandler clickHandler)
    {
        click -= clickHandler;
    }

    protected void OnClick()
    {
        if (click != null)
        {
            click(this, EventArgs.Empty);
        }
    }

    public void SimulateClick()
    {
        OnClick();
    }
}

class Test
{
    static public void ButtonHandler(object sender, EventArgs e)
    {
        Console.WriteLine("Button clicked");
    }

    public static void Main()
    {
        Button button = new Button();
        button.AddClick(ButtonHandler);
        button.SimulateClick();
        button.RemoveClick(ButtonHandler);
    }
}
```

在此示例中，添加了 `AddClick()` 和 `RemoveClick()` 方法，并且委托字段现在是私有的。类的用户现在在挂钩或取消挂钩时不可能做错事。

## 解决方案二：使用 `event` 关键字
这个示例让人想起第 16 章中的示例。你有两个访问器方法，添加属性使这两个方法看起来像一个字段。让我们为编译器添加一个功能，以便有一个名为 `Click` 的“类似属性”的委托。编译器可以为你编写 `AddClick()` 和 `RemoveClick()` 方法，并且它还可以将对 `+=` 或 `-=` 的使用更改为适当的添加或移除调用。这让你无需编写 `Add` 和 `Remove` 方法就能拥有它们。

你需要一个关键字来实现这个编译器增强功能，`event` 似乎是一个不错的选择。

```csharp
using System;

public class Button
{
    public delegate void ClickHandler(object sender, EventArgs e);
    public event ClickHandler Click;

    protected void OnClick()
    {
        if (Click != null)
        {
            Click(this, EventArgs.Empty);
        }
    }

    public void SimulateClick()
    {
        OnClick();
    }
}

class Test
{
    static public void ButtonHandler(object sender, EventArgs e)
    {
        Console.WriteLine("Button clicked");
    }

    public static void Main()
    {
        Button button = new Button();
        button.Click += ButtonHandler;
        button.SimulateClick();
        button.Click -= ButtonHandler;
    }
}
```

当 `event` 关键字被添加到委托时，编译器会创建一个私有字段来存储委托，并创建公共的 `add_Click()` 和 `remove_Click()` 方法。它还会发出一些元数据，表明存在一个名为 `Click` 的事件，并将该事件与添加和移除方法关联起来，以便对象浏览器能够告知该类上存在一个事件。

在 `Main()` 中，事件被当作委托来访问，但由于添加和移除方法是访问私有委托的唯一方式，因此 `+=` 和 `-=` 是唯一可以对事件执行的操作。

## 事件约定与自定义 EventArgs
这就是事件的基本原理。事件处理程序的参数 `object sender` 和 `EventArgs e` 是约定俗成的，其他公开事件的类也应遵循此约定。`sender` 参数允许代码的使用者知道是哪个对象触发了事件，而 `e` 参数包含与事件关联的信息。在此例中，没有额外的信息需要传递，因此使用了 `EventArgs`。如果需要传递额外信息，则应从 `EventArgs` 派生一个包含额外信息的类。例如，.NET Framework 中的 `KeyEventArgs` 类如下所示：

```csharp
using System;
using System.Windows.Forms;

class KeyEventArgs: EventArgs
{
    Keys    keyData;

    KeyEventArgs(Keys keyData)
    {
        this.keyData = keyData;
    }

    public Keys KeyData
    {
        get
        {
            return(keyData);
        }
    }

    // other functions here...
}
```

`OnKey` 方法将接收一个 `Keys` 类型的参数，将其封装到 `KeyEventArgs` 类中，然后调用委托。

## 安全的事件调用
前面的示例使用如下所示的代码来调用事件：

```csharp
if (Click != null)
{
    Click(this, EventArgs.Empty);
}
```

在多线程环境中，存在一种微小的可能性：线程在空值检查之后、事件调用之前被中断，并且中断的线程会取消订阅该事件。

可以通过以下构造来防止这种情况：

```csharp
ClickHandler clickHandler = Click;
if (clickHandler != null)
{
    clickHandler(this, EventArgs.Empty);
}
```

现在，当代码调用 `clickHandler` 时，可以保证它不为 null。

![image](img/sq.jpg)
**注意** 这实际上只是转移了竞态条件；现在存在一种情况，用户可能已经取消订阅了一个事件，但在取消订阅后仍可能被调用。有一些使用锁来防止这种情况的示例，但在我看来，这似乎是一个非常极端的案例。

## 使用泛型 EventHandler<T>
基类库提供了泛型委托 `EventHandler<T>`。可以使用此委托，而无需声明特定于事件的委托。沿用第一个示例，您可以按如下方式声明 `Key` 事件：

```csharp
public delegate void KeyHandler(object sender, KeyEventArgs e);
public event KeyHandler KeyDown;
```

使用 `EventHandler<T>`，可以简化为以下形式：

```csharp
public event EventHandler<KeyEventArgs> KeyDown;
```

# 第 24 章
## 动态类型
### dynamic 关键字

那`EventArgs<T>`呢？

`EventHandler<T>`委托使得声明事件变得容易，但如果您想随事件传递信息，仍然需要创建一个从`EventArgs`派生的单独类。许多人请求提供一个泛型的`EventArgs<T>`类³，这样，如果您只想传递一个字符串，就可以编写如下代码：
```csharp
public event EventHandler<EventArgs<string>> StringReceived;
```
然后就可以完成了。如果您想在事件参数中传递一个已经定义的类（例如`Employee`类），而该类并非派生自`EventArgs`，这也非常有用。⁴

这非常有用，以至于如果您在您喜欢的搜索引擎中搜索`EventArgs<T>`，就能找到它的实现。我编写了一个基本实现，并发现它在某些场景下非常有用。

这种方法的一个缺点是，很容易倾向于使用预定义类型（例如`int`）来传递数据，而这些数据如果存储在特定的类中会更易于理解。它还会阻止您在不破坏类的使用者的情况下，向事件参数类添加更多属性。

自定义添加和移除

由于编译器会为每个声明的事件创建一个私有委托字段，因此声明了大量事件的类将为每个事件使用一个字段。`System.Windows.Forms`中的`Control`类声明了超过 25 个事件，但对于给定的控件，通常只有其中几个事件被挂接。定义 25 个字段而只使用其中几个是一种浪费。我们需要一种方法，在不需要时为委托分配存储空间。

C# 语言支持这一点，它允许用更节省空间的实现来替换编译器提供的`add()`和`remove()`方法。一种典型的方法是定义一个`Dictionary`来存储委托。
```csharp
public class Button
{
    ConcurrentDictionary<object, EventHandler> m_delegateStore =
       new ConcurrentDictionary<object, EventHandler>();
    static object clickEventKey = new object();
    public event EventHandler Click
    {
       add
       {
            m_delegateStore.AddOrUpdate(
                clickEventKey,
                value,
                (key, oldValue) =>
                   (EventHandler)Delegate.Combine(oldValue, value));
       }
       remove
       {
            m_delegateStore.AddOrUpdate(
                clickEventKey,
                null,
                (key, oldValue) =>
                   (EventHandler)Delegate.Remove(oldValue, value));
       }
    }
    protected void OnClick()
    {
       EventHandler handler;
       if (m_delegateStore.TryGetValue(clickEventKey, out handler))
       {
            handler(this, EventArgs.Empty);
       }
    }
    public void SimulateClick()
    {
       OnClick();
    }
}
class Test
{
    static public void ButtonHandler(object sender, EventArgs e)
    {
       Console.WriteLine("Button clicked");
    }
    public static void Main()
    {
       Button button = new Button();
       button.Click += ButtonHandler;
       button.SimulateClick();
       button.Click -= ButtonHandler;
    }
}
```

`add()`和`remove()`方法使用类似于属性的语法编写，并使用`m_delegateStore`并发字典来存储委托。使用哈希表的一个问题是，需要想出一个可以用来存储和获取委托的键。事件本身没有可以充当唯一键的东西，因此`clickEventKey`是一个专门创建的对象，以便将其用作字典的键。它是静态的，因为相同的唯一值可以用于`Button`类的所有实例。

¹ 这不是 C# 意义上的“事件”，而只是某种事情发生的抽象概念。

² 这种语法可能看起来很奇怪，因为创建委托的新实例只是为了将其从委托中移除。当调用`Delegate.Remove()`时，它需要在调用列表中找到该委托，因此需要一个委托实例。

³ 我碰巧不知道基类库团队在这个领域的意见，但如果现在添加它，它会与人们已经在使用的现有`EventArgs<T>`类冲突，因此这样称呼它将是一个破坏性变更。也许他们可以称之为`EventArgsEx<T>`。

⁴ 而且更多情况下，无法以这种方式定义，因为 C# 只支持单继承。

![image](img/frontdot.jpg)

用 C# 编写的大部分代码都是强类型的。但在某些场景下，强类型系统无法工作，例如处理某些 COM 对象或使用动态类型语言时。本章探讨 C# 为动态类型编程提供的支持。

`dynamic`提供了一种声明变量的新方法。考虑以下代码：
```csharp
Employee george = new Employee("George", 15, 10M);
var jane = new Employee("Jane", 13, 9M);
dynamic astro = new Employee("Rastro", 7, 1M);
```

第一行声明`george`的类型是`Employee`。第二行使用`var`声明`jane`的类型将是表达式返回的任何类型，在此示例中也是`Employee`。

`dynamic`关键字非常不同，因为它不等同于特定类型。它的意思是“我不知道这个东西是什么类型，所以只保留一个对它的引用。我们稍后会弄清楚它能做什么。”由于所有这些变量都是对`Employee`类实例的引用，您可以编写以下代码：
```csharp
Console.WriteLine(george.Name);
Console.WriteLine(jane.Name);
Console.WriteLine(astro.Name);
```

当你编写`george.Name`或`jane.Name`时，其含义非常简单。由于你知道类型是`Employee`，因此你知道存在一个名为`Name`的属性，你只需调用该实例`Name`属性的 getter 方法即可。¹

当你编写`astro.Name`时，其含义则截然不同；由于你将`astro`声明为`dynamic`，你只知道它是某个对象的实例，但在编译代码时，你并不知道该对象能做什么。

要计算`astro.Name`，你需要执行以下步骤：
1. 确定`astro`是否有一个名为`Name`的成员。
2. 确定在此上下文中使用`astro.Name`是否有效。
3. 确定`Name`是一个属性，并且具有特定的 get 方法。
4. 调用该属性的 getter 方法。
5. 确定应如何处理属性 getter 的返回类型，以及是否需要进行任何转换。

所有这些操作都是通过 .NET 运行时中称为动态运行时的组件完成的。这比访问已知底层类型的属性要复杂得多，毫不奇怪，它比直接调用要慢得多。²

当使用`dynamic`时，许多编译时错误会变成运行时错误。考虑以下代码：
```csharp
string value = "a,b,c,d,e";
string[] items = value.Split(',');
foreach (string item in items)
{
    Console.WriteLine(item);
}
```

当它被重写为使用`dynamic`时，你很容易犯错。
```csharp
dynamic value = "a,b,c,d,e";
string[] items = value.SplitItUp(',');
```

在这个版本中，我不小心尝试调用了 `SplitItUp()` 方法而不是 `Split()` 方法。编译器接受了我的代码，并且直到代码执行时才能告诉我错误。

```csharp
foreach (string item in items)
{
    Console.WriteLine(item);
}
```

## 使用 dynamic 进行泛型算术运算

C# 缺乏支持的领域之一是泛型算术运算。内置数值类型（`int`、`short`、`long` 等）没有实现 `IArithmetic` 接口。这导致以下代码无法工作：

```csharp
public static T Add<T>(T first, T second)
{
    return first + second;
}
```

对于想要创建数学库的人来说，这种支持的缺失令人沮丧；矩阵乘法运算必须编写两次，一次针对 `float`，一次针对 `double`，尽管代码完全相同。`dynamic` 能否提供一种绕过此问题的方法？

事实上，它可以；动态运行时提供了对类型是否支持操作进行判断的支持（有关更多信息，请参见 `DynamicObject.TryBinaryOperation()`），利用这种支持，你可以编写以下代码：

```csharp
public static T Add<T>(T first, T second)
{
    return (dynamic) first + (dynamic) second;
}

public static void Test()
{
    Console.WriteLine(Add(5, 10));
    Console.WriteLine(Add(5.134, 10));
    Console.WriteLine(Add(10, 33.182274));
}
```

这将生成以下输出：

```
15
15.134
43.182274
```

这正是你所期望的结果，并且它可以用来编写泛型算法。不幸的是，它存在两个问题。

*   加法运算不是类型安全的；我可以编写尝试将两个非数值类型相加的代码。
*   它很慢，大约比直接执行数学运算慢 50 倍。

性能低下很可能使得这种技术在许多场景中无法使用。³

## 使用指南

使用 `dynamic` 存在性能缺陷，但性能并非唯一问题；由于编译器不知道底层类型是什么，Visual Studio 不支持对使用 `dynamic` 声明的类型进行语句完成。⁴

由于这些缺点，`dynamic` 应仅在以下情况下使用：

*   当它提供了在 C# 中无法以其他方式完成某些操作的能力时，例如调用 Python 代码
*   当它显著简化了现有 COM API 的使用时

### 脚注

¹ 如果你在意的话，它是一个名为 `get_Name` 的方法。即使你不在意，它仍然叫这个名字。

² 对 1000 万次属性访问的快速测试显示，直接访问耗时 12 毫秒，动态访问耗时 390 毫秒，使用反射耗时 2500 毫秒。

³ 有一种更好的方法来进行泛型计算；请参见 `www.codeproject.com/Articles/8531/Using-generics-for-calculations`。

⁴ 至少目前不支持。这样做需要它创建目标类型的对象，并使用 `dynamic` 来找出它们公开的属性和方法。这与 UI 控件在设计器中显示的方式类似，因此似乎是可行的。

# 第 25 章

![image](img/frontdot.jpg)

## 用户定义的转换

C# 允许在类或结构体与系统中的其他对象之间定义转换。用户定义的转换始终是静态函数，它们必须将声明它们的对象作为参数或返回值。这意味着不能在两个现有类型之间声明转换，这使语言更简单。

### 一个简单的示例

此示例实现了一个存储罗马数字的结构体。它也可以写成类，但由于它像内置值类型一样工作，因此使用结构体更有意义。

```csharp
struct RomanNumeral
{
    public RomanNumeral(short value)
    {
        if (value > 5000)
        {
            throw (new ArgumentOutOfRangeException());
        }
        m_value = value;
    }

    public static explicit operator RomanNumeral(short value)
    {
        RomanNumeral retval;
        retval = new RomanNumeral(value);
        return retval;
    }

    public static implicit operator short(RomanNumeral roman)
    {
        return roman.m_value;
    }

    static string NumberString(ref int value, int magnitude, char letter)
    {
        StringBuilder numberString = new StringBuilder();
        while (value >= magnitude)
        {
            value -= magnitude;
            numberString.Append(letter);
        }
        return numberString.ToString();
    }

    public static implicit operator string(RomanNumeral roman)
    {
        int temp = roman.m_value;
        StringBuilder retval = new StringBuilder();
        retval.Append(RomanNumeral.NumberString(ref temp, 1000, 'M'));
        retval.Append(RomanNumeral.NumberString(ref temp, 500, 'D'));
        retval.Append(RomanNumeral.NumberString(ref temp, 100, 'C'));
        retval.Append(RomanNumeral.NumberString(ref temp, 50, 'L'));
        retval.Append(RomanNumeral.NumberString(ref temp, 10, 'X'));
        retval.Append(RomanNumeral.NumberString(ref temp, 5, 'V'));
        retval.Append(RomanNumeral.NumberString(ref temp, 1, 'I'));
        return retval.ToString();
    }

    private short m_value;
}

class Test
{
    public static void Main()
    {
        short s = 12;
        RomanNumeral numeral = new RomanNumeral(s);
        s = 165;
        numeral = (RomanNumeral) s;
        Console.WriteLine("Roman as int: {0}", (int)numeral);
        Console.WriteLine("Roman as string: {0}", (string)numeral);
        short s2 = numeral;
    }
}
```

这个结构体声明了一个可以接受 `short` 值的构造函数，并且还声明了一个从 `short` 到 `RomanNumeral` 的转换。该转换被声明为 `explicit` 转换，因为它并非总是成功的转换；在这种情况下，如果数字大于结构体支持的量级，它可能会抛出异常。还有一个到 `short` 的转换被声明为 `implicit`，因为 `RomanNumeral` 中的值总是可以放入 `short` 中。最后，还有一个到 `string` 的转换，它给出了数字的罗马化版本。¹

当创建此结构体的实例时，可以使用构造函数来设置值。可以使用显式转换将整数值转换为 `RomanNumeral`。要获取 `RomanNumeral` 的罗马数字版本，可以编写以下代码：

```csharp
Console.WriteLine(roman);
```

如果这样做，编译器会报告存在歧义转换。该类包含到`short`和`string`的`implicit`转换，而`Console.WriteLine()`具有接受这两种版本的重载，因此编译器不知道应该调用哪一个。

在示例中，使用了`explicit`强制转换来消除歧义，但这有点丑陋。最好的做法可能是重载`ToString()`并移除字符串转换。

**转换前与转换后**

在前面的示例中，与`RomanNumeral`相互转换的基本类型与结构体本身声明的类型完全匹配。在源类型或目标类型与转换函数中的类型不完全匹配的情况下，也可以使用用户定义的转换。

如果源类型或目标类型不完全匹配，则必须存在适当的标准（即内置）转换，以便从源类型转换为用户定义转换的源类型，和/或从用户定义转换的目标类型进行转换，并且转换的类型（`implicit`或`explicit`）也必须兼容。

也许举个例子会更清楚一些。在前面的示例中，以下代码行
```
short s = numeral;
```
直接调用了隐式用户定义转换。由于这是对用户定义转换的隐式使用，因此最后还可以有另一个隐式转换。
```
int i = numeral;
```
这里，首先执行从`RomanNumeral`到`short`的隐式转换，然后执行从`short`到`long`的隐式转换。

在显式情况下，示例中有以下转换：
```
numeral = (RomanNumeral) 165;
```
由于用法是`explicit`，因此使用了从`int`到`RomanNumeral`的显式转换。此外，在调用用户定义转换之前，还可以发生额外的显式转换。
```
long bigvalue = 166;
short smallvalue = 12;
numeral = (RomanNumeral) bigvalue;
numeral = (RomanNumeral) smallvalue;
```
在第一个转换中，`long`值通过显式转换转换为整数，然后调用用户定义转换。第二个转换类似，不同之处在于在显式用户定义转换之前执行了隐式转换。

**结构体之间的转换**

处理类或结构体（而非基本类型）的用户定义转换的工作方式类似，只是需要考虑更多情况。由于用户转换可以在源类型或目标类型中定义，因此设计工作会更多一些，操作也稍微复杂一些。有关详细信息，请参阅本章后面的“工作原理”部分。

在前一节的`RomanNumeral`示例基础上，可以添加一个处理二进制数的结构体。
```
struct BinaryNumeral
{
    public BinaryNumeral(int value)
    {
       m_value = value;
    }
    public static implicit operator BinaryNumeral(int value)
    {
       return new BinaryNumeral(value);
    }
    public static implicit operator int(BinaryNumeral binary)
    {
       return binary.m_value;
    }
    public static implicit operator string(BinaryNumeral binary)
    {
       StringBuilder retval = new StringBuilder();
       return retval.ToString();
    }
    private int m_value;
}
class Test
{
    public static void Main()
    {
       RomanNumeral roman = new RomanNumeral(12);
       BinaryNumeral binary;
       binary = (BinaryNumeral)(int)roman;
    }
}
```
这些类可以一起使用，但由于它们并不真正了解彼此，因此需要额外编写一些代码。从`RomanNumeral`转换为`BinaryNumeral`需要先转换为`int`。

如果能够将`Main()`函数编写如下，那就太好了：
```
binary = roman;
roman = (RomanNumeral) binary;
```
这使得这些类型看起来像内置类型，但`RomanNumeral`的范围比二进制数小，因此在该部分需要显式转换。

要实现这一点，需要在`RomanNumeral`或`BinaryNumeral`类上定义用户定义转换。在这种情况下，将其放在`RomanNumeral`类上，原因在本章的“设计指南”部分会变得清晰。

修改后的类如下，添加了两个转换：
```
struct RomanNumeral
{
    public static implicit operator BinaryNumeral(RomanNumeral roman)
    {
       return new BinaryNumeral((short) roman);
    }
    public static explicit operator RomanNumeral(
    BinaryNumeral binary)
    {
       return new RomanNumeral((short) binary);
    }
}
class Test
{
    public static void Main()
    {
       RomanNumeral roman = new RomanNumeral(122);
       BinaryNumeral binary;
       binary = roman;
       roman = (RomanNumeral) binary;
    }
}
```
通过添加这些用户定义转换，现在可以在`RomanNumeral`和`BinaryNumeral`类型之间进行转换。

**类与转换前和转换后**

与基本类型一样，类也可以在用户定义转换之前或之后发生标准转换，甚至可以在之前*和*之后发生。然而，处理类的唯一标准转换是转换为基类或派生类，因此只考虑这些转换。

对于隐式转换，这非常简单，转换分三步进行：

1.  可选地执行从派生类到用户定义转换的源类的转换。
2.  执行用户定义转换。
3.  可选地执行从用户定义转换的目标类到基类的转换。

为了说明这一点，将修改示例以使用类而不是结构体，并添加一个从`RomanNumeral`派生的新类。
```
class RomanNumeral
{
    public RomanNumeral(short value)
    {
       if (value > 5000)
       {
            throw(new ArgumentOutOfRangeException());
       }
       m_value = value;
    }
    public static explicit operator RomanNumeral(short value)
    {
       return new RomanNumeral(value);
    }
    public static implicit operator short(RomanNumeral roman)
    {
       return roman.m_value;
    }
    static string NumberString(
    ref int value, int magnitude, char letter)
    {
       StringBuilder numberString = new StringBuilder();
       while (value >= magnitude)
       {
            value -= magnitude;
            numberString.Append(letter);
       }
       return numberString.ToString();
    }
    public static implicit operator string(
    RomanNumeral roman)
    {
       int temp = roman.m_value;
       StringBuilder retval = new StringBuilder();
```

```csharp
public static implicit operator string(RomanNumeral roman)

{
    int temp = roman.m_value;
    StringBuilder retval = new StringBuilder();
    retval.Append(`RomanNumeral.NumberString(ref temp, 1000, 'M')`);
    retval.Append(`RomanNumeral.NumberString(ref temp, 500, 'D')`);
    retval.Append(`RomanNumeral.NumberString(ref temp, 100, 'C')`);
    retval.Append(`RomanNumeral.NumberString(ref temp, 50, 'L')`);
    retval.Append(`RomanNumeral.NumberString(ref temp, 10, 'X')`);
    retval.Append(`RomanNumeral.NumberString(ref temp, 5, 'V')`);
    retval.Append(`RomanNumeral.NumberString(ref temp, 1, 'I')`);
    return retval.ToString();
}

public static implicit operator `BinaryNumeral`(`RomanNumeral roman`)
{
    return new `BinaryNumeral`((short) roman);
}

public static explicit operator `RomanNumeral`(
    `BinaryNumeral binary`)
{
    return new `RomanNumeral`((short)(int) binary);
}

private short m_value;
}

class `BinaryNumeral`

{
    public `BinaryNumeral`(int value)
    {
       m_value = value;
    }
    public static implicit operator `BinaryNumeral`(int value)
    {
       return new `BinaryNumeral`(value);
    }
    public static implicit operator int(`BinaryNumeral binary`)
    {
       return binary.m_value;
    }
    public static implicit operator string(`BinaryNumeral binary`)
    {
       StringBuilder    retval = new StringBuilder();
       return retval.ToString();
    }
    private int m_value;
}

class `RomanNumeralAlternate` : `RomanNumeral`

{
    public `RomanNumeralAlternate`(short value): base(value)
    {
    }
    public static implicit operator string(`RomanNumeralAlternate roman`)
    {
       return "NYI";
    }
}

class `Test`

{
    public static void Main()
    {
            // 隐式转换部分
       `RomanNumeralAlternate roman`;
       roman = new `RomanNumeralAlternate`(55);
       `BinaryNumeral binary` = roman;
            // 显式转换部分
       `BinaryNumeral binary2` = new `BinaryNumeral`(1500);
       `RomanNumeralAlternate roman2`;
       roman2 = (`RomanNumeralAlternate`) binary2;
    }
}

```

向 `BinaryNumeral` 的 `implicit` 隐式转换操作符合预期：首先发生从 `RomanNumeralAlternate` 到 `RomanNumeral` 的隐式转换，然后执行从 `RomanNumeral` 到 `BinaryNumeral` 的用户定义转换。

`explicit` 显式转换部分可能会让一些人感到困惑。从 `BinaryNumeral` 到 `RomanNumeral` 的用户定义函数返回一个 `RomanNumeral`，而后续向 `RomanNumeralAlternate` 的转换永远不可能成功。

该转换可以重写如下：

```csharp
using System;
using System.Text;

class `RomanNumeral`

{
    public `RomanNumeral`(short value)
    {
       if (value > 5000)
       {
            throw(new ArgumentOutOfRangeException());
       }
       m_value = value;
    }

    public static implicit operator short(`RomanNumeral roman`)
    {
       return roman.m_value;
    }

    static string `NumberString`(
          ref int value, int magnitude, char letter)
    {
       StringBuilder numberString = new StringBuilder();
       while (value >= magnitude)
       {
            value -= magnitude;
            numberString.Append(letter);
       }
       return numberString.ToString();
    }

    public static implicit operator string(`RomanNumeral roman`)
    {
       int temp = roman.m_value;
       StringBuilder retval = new StringBuilder();
       retval.Append(`RomanNumeral.NumberString(ref temp, 1000, 'M')`);
       retval.Append(`RomanNumeral.NumberString(ref temp, 500, 'D')`);
       retval.Append(`RomanNumeral.NumberString(ref temp, 100, 'C')`);
       retval.Append(`RomanNumeral.NumberString(ref temp, 50, 'L')`);
       retval.Append(`RomanNumeral.NumberString(ref temp, 10, 'X')`);
       retval.Append(`RomanNumeral.NumberString(ref temp, 5, 'V')`);
       retval.Append(`RomanNumeral.NumberString(ref temp, 1, 'I')`);
       return retval.ToString();
    }

    public static implicit operator `BinaryNumeral`(`RomanNumeral roman`)
    {
       return new `BinaryNumeral`((short) roman);
    }

    public static explicit operator `RomanNumeral`(`BinaryNumeral binary`)
    {
       int val = binary;
       if (val >= 1000)
       {
            return (`RomanNumeral`)
                   new `RomanNumeralAlternate`((short) val);
       }
```

# C#用户自定义类型转换示例与指南

## 代码示例

```csharp
class RomanNumeral
{
    public RomanNumeral(short value)
    {
        if (value > 5000)
        {
            throw(new ArgumentOutOfRangeException());
        }
        m_value = value;
    }

    public static explicit operator RomanNumeral(short value)
    {
        return new RomanNumeral(value);
    }

    public static implicit operator short(RomanNumeral roman)
    {
        return roman.m_value;
    }

    static string NumberString(
    ref int value, int magnitude, char letter)
    {
        StringBuilder numberString = new StringBuilder();
        while (value >= magnitude)
        {
            value -= magnitude;
            numberString.Append(letter);
        }
        return numberString.ToString();
    }

    public static implicit operator string(RomanNumeral roman)
    {
        int temp = roman.m_value;
        StringBuilder retval = new StringBuilder();
        retval.Append(RomanNumeral.NumberString(ref temp, 1000, 'M'));
        retval.Append(RomanNumeral.NumberString(ref temp, 500, 'D'));
        retval.Append(RomanNumeral.NumberString(ref temp, 100, 'C'));
        retval.Append(RomanNumeral.NumberString(ref temp, 50, 'L'));
        retval.Append(RomanNumeral.NumberString(ref temp, 10, 'X'));
        retval.Append(RomanNumeral.NumberString(ref temp, 5, 'V'));
        retval.Append(RomanNumeral.NumberString(ref temp, 1, 'I'));
        return retval.ToString();
    }

    public short ToShort()
    {
        return (short) this;
    }

    else
    {
        return new RomanNumeral((short) val);
    }
}

private short m_value;
}

class BinaryNumeral
{
    public BinaryNumeral(int value)
    {
        m_value = value;
    }

    public static implicit operator BinaryNumeral(int value)
    {
        return new BinaryNumeral(value);
    }

    public static implicit operator int(BinaryNumeral binary)
    {
        return binary.m_value;
    }

    public static implicit operator string(BinaryNumeral binary)
    {
        StringBuilder retval = new StringBuilder();
        return retval.ToString();
    }

    private int m_value;
}

class RomanNumeralAlternate : RomanNumeral
{
    public RomanNumeralAlternate(short value) : base(value)
    {
    }

    public static implicit operator string(
    RomanNumeralAlternate roman)
    {
        return "NYI";
    }
}

class Test
{
    public static void Main()
    {
        // 隐式转换部分
        RomanNumeralAlternate roman;
        roman = new RomanNumeralAlternate(55);
        BinaryNumeral binary = roman;

        // 显式转换部分
        BinaryNumeral binary2 = new BinaryNumeral(1500);
        RomanNumeralAlternate roman2;
        roman2 = (RomanNumeralAlternate) binary2;
    }
}
```

现在，用户定义的转换运算符不再返回一个`RomanNumeral`，而是返回一个指向`RomanNumeralAlternate`对象的`RomanNumeral`引用，并且该引用指向派生类型是完全合法的。这或许有些奇怪，但却是合法的。使用修订后的转换函数，从`BinaryNumeral`到`RomanNumeralAlternate`的`explicit`显式转换可能会成功，具体取决于该`RomanNumeral`引用是指向`RomanNumeral`对象还是`RomanNumeralAlternate`对象。

## 设计指南

在设计用户定义的转换时，应考虑以下指南。

### 隐式转换是安全转换

在定义类型之间的转换时，只有那些不会丢失任何数据且不会引发异常的转换才应设为隐式转换。这一点很重要，因为隐式转换可能在未明确提示发生转换的情况下发生。

### 在较复杂的类型中定义转换

这基本上意味着，不要为了转换成更复杂的类型而把简单类型搞得一团糟。对于与预定义类型之间的转换，除了将转换定义为类的一部分之外别无选择，因为源类型是不可用的。

然而，即使源类型是可用的，在`int`类中定义从`int`到`BinaryNumeral`或`RomanNumeral`的转换也会显得非常奇怪。有时，就像示例中那样，这些类是彼此对等的，并且没有明显更简单的类。在这种情况下，选择一个类，并将两个转换都放在那里。

### 与层次结构之间的单一转换

在我的示例中，只存在一个从用户定义类型到数值类型的转换，以及一个从数值类型到用户定义类型的转换。通常，这样做是一种良好的实践，然后利用内置的转换在目标类型之间进行转换。在选择要转换自或转换到的数值类型时，请选择对该类型来说最自然的尺寸。

例如，在`BinaryNumeral`类中，存在一个到`int`的隐式转换。如果用户想要一个更小的类型，比如`short`，可以轻松地进行强制转换。

如果有多个转换可用，重载规则将生效，结果可能对类的用户来说并不总是直观的。当同时处理有符号和无符号类型时，这一点尤其重要。

### 仅在需要时添加转换

我曾见过一个集合类，它定义了一个到整数的隐式转换，该转换返回集合中项目的数量。不要用用户定义的转换做意想不到的事情；多余的转换只会让用户的生活更艰难。

### 在其他语言中运行的转换

一些 .NET 语言不支持转换语法，并且调用具有奇怪名称的转换函数可能很困难或不可能。为了使类易于从这些语言中使用，应该提供转换的替代版本。例如，如果一个对象支持到`string`的转换，它也应该支持在该函数上调用`ToString()`。以下是`RomanNumeral`类的实现方式：

```csharp
using System;
using System.Text;

class RomanNumeral
{
    public RomanNumeral(short value)
    {
        if (value > 5000)
        {
            throw(new ArgumentOutOfRangeException());
        }
        m_value = value;
    }

    public static explicit operator RomanNumeral(short value)
    {
        return new RomanNumeral(value);
    }

    public static implicit operator short(RomanNumeral roman)
    {
        return roman.m_value;
    }

    static string NumberString(
    ref int value, int magnitude, char letter)
    {
        StringBuilder numberString = new StringBuilder();
        while (value >= magnitude)
        {
            value -= magnitude;
            numberString.Append(letter);
        }
        return numberString.ToString();
    }

    public static implicit operator string(RomanNumeral roman)
    {
        int temp = roman.m_value;
        StringBuilder retval = new StringBuilder();
        retval.Append(RomanNumeral.NumberString(ref temp, 1000, 'M'));
        retval.Append(RomanNumeral.NumberString(ref temp, 500, 'D'));
        retval.Append(RomanNumeral.NumberString(ref temp, 100, 'C'));
        retval.Append(RomanNumeral.NumberString(ref temp, 50, 'L'));
        retval.Append(RomanNumeral.NumberString(ref temp, 10, 'X'));
        retval.Append(RomanNumeral.NumberString(ref temp, 5, 'V'));
        retval.Append(RomanNumeral.NumberString(ref temp, 1, 'I'));
        return retval.ToString();
    }

    public short ToShort()
    {
        return (short) this;
    }
}
```

# 运算符重载

## 转换查找

在查找候选的用户定义转换时，编译器将搜索源类及其所有基类，以及目标类及其所有基类。这导致了一个有趣的情况。

```
public class S
{
    public static implicit operator T(S s)
    {
        // 此处进行转换
        return new T();
    }
}

public class TBase
{
}

public class T: TBase
{
}

public class Test
{
    public static void Main()
    {
        S myS = new S();
        TBase tb = (TBase) myS;
    }
}
```

在这个例子中，编译器会找到从 `S` 到 `T` 的转换，并且由于使用是显式的，它会匹配到 `TBase` 的转换，这只有在转换返回的 `T` 实际上只是一个 `TBase` 时才会成功。

稍微修改一下，从 `S` 中移除转换并将其添加到 `T` 中，你会得到以下结果：

```
// 错误
class S
{
}

class TBase
{
}

class T: TBase
{
    public static implicit operator T(S s)
    {
        return new T();
    }
}

class Test
{
    public static void Main()
    {
        S myS = new S();
        TBase tb = (TBase) myS;
    }
}
```

这段代码无法编译。转换是从 `S` 到 `TBase`，而编译器找不到转换的定义，因为类 `T` 没有被搜索。

> ¹ 不，这个结构体没有处理诸如将“IIII”替换为“IV”之类的细节，也没有处理将罗马数字字符串转换为 `short`。其余的实现留给读者作为练习。

## 第26章：运算符重载

运算符重载允许在类或结构体上定义运算符，以便它可以与运算符语法一起使用。这在那些对特定运算符的含义有明确定义的数据类型上最为有用，从而为用户提供表达上的简洁性。

关系运算符（`==`、`!=`、`>`、`<`、`>=`、`<=`）的重载在第32章中关于如何重载 .NET Framework 的 `Equals()` 函数的章节中有所介绍。

转换运算符的重载在第25章中介绍。

### 一元运算符

所有一元运算符都被定义为静态函数，它们接受一个类或结构体类型的单个操作数，并返回该类型的运算符。以下运算符可以被重载：

```
+ − ! ∼ ++ −- true false
```

前六个一元重载运算符在相应操作被调用在某个类型上时被调用。`true` 和 `false` 运算符可用于布尔类型，在这些类型中，以下代码：

```
if (a == true)
```

并不等同于：

```
if (! (a == false))
```

这种情况发生在 `System.Data.SQL` 命名空间中的 SQL 类型中，它们具有既不是 `true` 也不是 `false` 的 null 状态，也发生在可空类型中。在这种场景下，编译器将使用重载的 `true` 和 `false` 运算符来正确评估此类语句。这些运算符必须返回 `bool` 类型。

没有办法区分前置和后置的自增或自减操作。因为运算符是静态的（因此没有状态），所以这种区别并不重要。

### 二元运算符

所有二元运算符都接受两个参数，并且其中至少有一个必须是声明该运算符的类或结构体类型。二元运算符可以返回任何类型，但通常会返回定义它的类或结构体的类型。

以下二元运算符可以被重载：

```
+ − * / % & | ^ << >> == != >= <= > <
```

### 一个示例

以下类实现了一些可重载的运算符：

```
struct RomanNumeral
{
    public RomanNumeral(int value)
    {
       m_value = value;
    }

    public override string ToString()
    {
       return m_value.ToString();
    }

    public static RomanNumeral operator -(RomanNumeral roman)
    {
       return new RomanNumeral(-roman.m_value);
    }

    public static RomanNumeral operator +(
       RomanNumeral roman1,
       RomanNumeral roman2)
    {
       return new RomanNumeral(roman1.m_value + roman2.m_value);
    }

    public static RomanNumeral operator ++(RomanNumeral roman)
    {
       return new RomanNumeral(roman.m_value + 1);
    }

    int m_value;
}

class Test
{
    public static void Main()
    {
       RomanNumeral roman1 = new RomanNumeral(12);
       RomanNumeral roman2 = new RomanNumeral(125);
       Console.WriteLine("Increment: {0}", roman1++);
       Console.WriteLine("Addition: {0}", roman1 + roman2);
    }
}
```

此示例生成以下输出：

```
Increment: 12
Addition: 138
```

# 限制

无法重载以下任何运算符：

*   成员访问
*   方法调用（函数调用）
*   `=`、`&&`、`||`、`?:` 和 `new` 运算符

这是出于简化考虑；尽管通过此类重载可以实现有趣的功能，但会大大增加理解代码的难度，因为程序员必须时刻记住成员调用（例如）可能正在执行某些特殊操作。¹ `new` 运算符无法重载，因为 .NET 运行时负责管理内存，并且在 C# 惯用法中，`new` 仅表示“给我一个新实例”。

复合赋值运算符（`+=`、`*=` 等）也无法重载，因为它们始终会被展开为简单操作和赋值。这避免了出现一个被定义而另一个未被定义，或者（令人不寒而栗地）两者都被定义但含义不同的情况。

# 指南

运算符重载是一项应仅在必要时使用的功能。所谓“必要”，是指以使用户操作更轻松、更简单的方式。

运算符重载的良好示例是在复数或矩阵类上定义算术运算。

不良示例则是在 `string` 类上定义递增（`++`）运算符，使其含义变为“递增字符串中的每个字符”。一个好的指导原则是：除非典型用户无需任何文档就能理解运算符的作用，否则不应将其定义为运算符。不要为运算符编造新的含义。

在实践中，相等（`==`）和不相等（`!=`）运算符是最常被定义的，因为如果不这样做，可能会产生意外结果。²

如果类型的行为类似于内置数据类型（例如 `BinaryNumeral` 类），则重载更多运算符可能是有意义的。乍一看，似乎由于 `BinaryNumeral` 类实际上只是一个花哨的整数，它可以派生自 `System.Int32` 类并免费获得这些运算符。

但由于几个原因，这行不通。首先，值类型不能用作基类，而 `Int32` 是一个值类型。其次，即使可能，对于 `BinaryNumeral` 来说也行不通，因为 `BinaryNumeral` 不是一个整数；它只支持整数可能范围的一小部分。因此，派生不是一个好的设计选择。较小的范围意味着即使 `BinaryNumeral` 派生自 `int`，也不存在从 `int` 到 `BinaryNumeral` 的隐式转换，因此任何表达式都需要进行强制转换。

然而，即使这些都不是问题，这仍然没有意义，因为拥有数据类型的全部意义在于拥有轻量级的东西，而结构体比类更合适。当然，结构体不能从其他对象派生。

# 复数类

以下结构体实现了一个复数，并带有几个重载运算符。请注意，存在非重载版本，供不支持重载运算符的语言使用。

```
struct Complex
{
    public float m_real;
    public float m_imaginary;

    public Complex(float real, float imaginary)
    {
       m_real = real;
       m_imaginary = imaginary;
    }

    public float Real
    {
       get { return m_real; }
       set { m_real = value; }
    }

    public float Imaginary
    {
       get { return m_imaginary; }
       set { m_imaginary = value; }
    }

    public override string ToString()
    {
       return (String.Format("({0}, {1}i)", m_real, m_imaginary));
    }

    public static bool operator ==(Complex c1, Complex c2)
    {
       return (c1.m_real == c2.m_real) &&
               (c1.m_imaginary == c2.m_imaginary);
    }

    public static bool operator !=(Complex c1, Complex c2)
    {
       return !(c1 == c2);
    }

    public override bool Equals(object o2)
    {
       return this == (Complex) o2;
    }

    public override int GetHashCode()
    {
       return m_real.GetHashCode() ^ m_imaginary.GetHashCode();
    }

    public static Complex operator +(Complex c1, Complex c2)
    {
       return new Complex(c1.m_real + c2.m_real, c1.m_imaginary + c2.m_imaginary);
    }

    public static Complex operator -(Complex c1, Complex c2)
    {
       return new Complex(c1.m_real - c2.m_real, c1.m_imaginary - c2.m_imaginary);
    }

    // 两个复数的乘积
    public static Complex operator *(Complex c1, Complex c2)
    {
       return new Complex(c1.m_real * c2.m_real - c1.m_imaginary * c2.m_imaginary,
                           c1.m_real * c2.m_imaginary + c2.m_real * c1.m_imaginary);
    }

    // 两个复数的商
    public static Complex operator /(Complex c1, Complex c2)
    {
       if ((c2.m_real == 0.0f) &&
            (c2.m_imaginary == 0.0f))
       {
            throw new DivideByZeroException("Can't divide by zero Complex number");
       }

       float newReal =
            (c1.m_real * c2.m_real + c1.m_imaginary * c2.m_imaginary) /
            (c2.m_real * c2.m_real + c2.m_imaginary * c2.m_imaginary);

       float newImaginary =
            (c2.m_real * c1.m_imaginary - c1.m_real * c2.m_imaginary) /
            (c2.m_real * c2.m_real + c2.m_imaginary * c2.m_imaginary);

       return new Complex(newReal, newImaginary);
    }

    // 供其他语言使用的非运算符版本...
    public static Complex Add(Complex c1, Complex c2)
    {
       return c1 + c2;
    }

    public static Complex Subtract(Complex c1, Complex c2)
    {
       return c1 - c2;
    }

    public static Complex Multiply(Complex c1, Complex c2)
    {
       return c1 * c2;
    }

    public static Complex Divide(Complex c1, Complex c2)
    {
       return c1 / c2;
    }
}

class Test
{
    public static void Main()
    {
       Complex c1 = new Complex(3, 1);
       Complex c2 = new Complex(1, 2);
       Console.WriteLine("c1 == c2: {0}", c1 == c2);
       Console.WriteLine("c1 != c2: {0}", c1 != c2);
    }
}
```

# 第 27 章

## 可为空类型

有时了解某个值是否已被定义是很有用的。对于引用类型（类），可以通过使用 `null` 值来实现这一概念。而可空类型则用于在值类型（结构体）中支持这一概念。

## 一个简单的示例

假设你正在编写一个客户跟踪系统，并创建了以下类：

```csharp
class Customer
{
    public Customer(string name, string company)
    {
       Name = name;
       Company = company;
    }

    public string Name { get; set; }
    public string Company { get; set; }
    public string City { get; set; }
    public int YearOfBirth { get; set; }
}
```

除了每位客户的姓名和公司，你还想存储他们居住的城市以及出生年份（如果客户愿意提供这些信息）。存储城市信息很简单：如果你知道城市名，就存储它；否则存储 `null` 表示未知。然而，在存储 `YearOfBirth` 时却遇到了问题，因为对于像 `int` 这样的值类型，无法表示“未知”状态。¹ 你该如何处理呢？

你可以选择一个特定值（例如 `0`）来表示用户未提供出生日期，但这会带来风险：如果你忘记检查这个特定值，生成的报告可能会显示你的平均客户年龄略高于 2000 岁。

更好的方法是创建一个实现“整数值或未知”抽象的类型。²

```csharp
struct Integer
{
    int m_value;
    bool m_hasValue;

    public int Value
    {
       get
       {
            if (!m_hasValue)
            {
                throw new InvalidOperationException("Integer does not have a value");
            }
            return m_value;
       }
       set
       {
            m_value = value;
            m_hasValue = true;
       }
    }

    public bool HasValue
    {
       get { return m_hasValue; }
       set { m_hasValue = value; }
    }

    public Integer(int value)
    {
       m_value = value;
       m_hasValue = true;
    }

    public static implicit operator Integer(int value)
    {
       return new Integer(value);
    }

    public static Integer Null
    {
       get { return new Integer(); }
    }
}
```

有了这个结构体，你可以编写以下代码：

```csharp
static void IntegerExample()
{
    Integer value = 15;
    Process(value);

    Integer nullInteger = Integer.Null;
    Process(nullInteger);
}

static void Process(Integer integer)
{
    Console.WriteLine(integer.HasValue ? integer.Value.ToString() : "null");
}
```

使用 `Integer` 结构体，你可以判断是否存在值，如果尝试使用未定义的值，则会抛出异常。不过，我对此有一些不满意的地方。我希望能够这样写：

```csharp
Integer YearOfBirth = null;
```

而不是这样：

```csharp
Integer YearOfBirth = Integer.Null;
```

但在我的结构体中无法实现这一点。我还希望将 `Integer` 结构体修改为 `ValueOrNull <T>` 结构体，这样就不必为每个值类型都编写一个，但我无法编写从 `T` 到 `ValueOrNull <T>` 的隐式转换运算符，因此最终不得不写出类似这样的代码：

```csharp
ValueOrNull <int> value = new ValueOrNull <int> (15);
```

这让我很不满意。最后，我更喜欢一种更简洁的语法，这样就不必每次都写 `ValueOrNull <int>` 了。看来我需要编译器的帮助才能实现我的需求，而这正是 C# 通过可空类型提供的：基类库中的 `Nullable <T>` 实现，加上一些编译器支持³，使其更易于使用。

## 使用可空类型

有了可空支持，现在可以编写以下代码：

```csharp
static void NullableExample()
{
    int? value = 15;
    Process(value);

    int? nullValue = null;
    Process(nullValue);
}

static void Process(int? value)
{
    Console.WriteLine(value.HasValue ? value.Value.ToString() : "null");
}
```

使用 `int?` 完全等同于 `Nullable <int>`，但语法更甜美。⁴ 你可以使用可空类型编写表达式。

```csharp
int? i = 10;
int? j = 20;
int? n = null;
int? k = i * j;
int? s = k + n;
```

当这段代码运行时，`k` 的值将为 `200`，而 `s` 将为 `null`。

## 空合并

还有一个领域需要一些支持。通常需要从可空世界回到非可空世界，这涉及到：如果可空值存在则使用该值，否则使用默认值。这可以通过三元运算符简单地实现。

```csharp
int final = value.HasValue ? value.Value : 15;
```

为了使其更简单，`Nullable <T>` 提供了一个方法。

```csharp
int final = value.GetValueOrDefault(15);
```

最后，C# 为你提供了一个调用 `GetValueOrDefault()` 方法的快捷语法。

```csharp
int final = value ?? 15;
```

---
¹ 不过，有人可能会争辩说，成员访问可以通过属性进行重载。

² 正如你之前所见，如果你的类型是引用类型（类），使用 `==` 会比较你正在比较的两个东西是否引用同一个对象，而不是检查它们是否具有相同的内容。如果你的类型是值类型，并且定义了运算符 `==`，那么 `==` 将比较值类型的内容。

`??` 运算符被称为`空合并`运算符，因为它获取空值并将其合并回非可空世界。

## 可空类型与相等性

C# 中的可空类型和数据库世界中的空值对相等性有不同的定义。在数据库世界中，如果比较两个空值，结果是`null`；而在 C# 世界中，如果比较两个空值，结果是`true`。

## C# 行为与数据库行为

在设计可空类型期间，关于相等性应该如何工作进行了大量讨论。一方支持数据库的观点，而支持数据库的可空概念是添加可空支持的主要动机之一。另一方则支持 C# 的现有行为：比较两个空引用实例返回`true`，如果可空类型使用数据库的定义，那么两者之间会有所不同，并且会让开发者感到惊讶。现有的相等运算符也都定义为接受两个参数并返回一个布尔值，而不是可空布尔值。

在研究了多个提案之后，最终决定采用更符合现有 C# 设计的行为，让`null == null`返回 true。

¹ 浮点数定义了一个`NaN`（非数字），也许可以用于此，但`NaN`值的算术运算实际上是已定义的。

² 这是一种非常常见的数据库抽象。

³ 技术上称为`语法糖`。

⁴ `语法糖`为我们提供了更甜美的语法。

# 第 28 章

![image](img/frontdot.jpg)

## Linq to Objects

Linq 是一种编程范式，它将声明式方法与更传统的¹过程式方法融合在一起。由于声明式方法不同于其他 C# 代码中使用的过程式方法，因此需要一种不同的思维模型。在你熟悉这种新模型之前，代码有时会有点令人费解，但请坚持下去。Linq 有很多值得喜欢的地方；你可以用它编写更简洁、更易于编写和理解、且更不容易包含错误的代码。

Microsoft Linq 产品²包含三个主要部分：

*   `Linq to objects`，用于操作集合和类似集合的类。
*   `Linq to XML`，用于执行 XML 处理。
*   `Linq to SQL`，用于执行数据库查询。

本章将介绍`Linq to objects`，后续章节将介绍 XML 和 SQL 变体。

### Linq to Objects 入门

我们被自愿帮助一位朋友跟踪班级成绩。首要任务是计算每位学生的当前平均分，于是我们打开笔记本电脑，启动 Visual Studio，开始编码：

```
class Assignment
{
    public string Name { get; set; }
    public int Score { get; set; }
}

class Student
{
    public Student()
    {
       Assignments = new List<Assignment>();
    }
    public string Name { get; set; }
    public List<Assignment> Assignments { get; set; }

    public double GetAverageScore()
    {
       double sum = 0;
       foreach (Assignment assignment in Assignments)
       {
            sum += assignment.Score;
       }
       return sum / Assignments.Count;
    }
}
```

这段代码运行良好。但每次都要编写计算平均值的方法有点烦人，我们当然不希望重复做多次。让我们看看能否将其泛化。下面是一个更通用的平均值方法的起点：

```
public static double AverageV1(List<Assignment> values)
{
    double sum = 0;
    foreach (Assignment assignment in values)
    {
       sum += assignment.Score;
    }
    return sum / values.Count;
}
```

这个方法只适用于`Assignment`类型。有没有办法去掉`foreach`中的`assignment.Score`引用，使其适用于任何类型？要做到这一点，我们需要一种方法来访问实例并提取（或“选择”）要计算平均值的数据值。这正是委托/ lambda 魔法大显身手的地方：

```
public static double AverageV2(List<Assignment> values, Func<Assignment, int> selector)
{
    double sum = 0;
    foreach (Assignment value in values)
    {
       sum += selector(value);
    }
    return sum / values.Count;
}
```

`System.Func<T, TResult>`是一个委托，它定义了一个函数，该函数接受一个输入类型`T`的参数，并返回一个输出类型`TResult`的值。通过将其作为`Average`方法的参数，我们允许调用者指定如何提取值。

要调用它，我们需要指定从作业中提取分数的函数：

```
double average = Helpers.AverageV2(Assignments, a => a.Score);
```

第二个参数是一个 lambda 表达式，它接受一个作业并返回一个分数。我们仍然受限于`Assignment`类型，但也许我们可以让它变得通用：

```
public static double AverageV3<T>(List<T> values, Func<T, int> selector)
{
    double sum = 0;
    foreach (T value in values)
    {
       sum += selector(value);
    }
    return sum / values.Count;
}
```

通过将硬编码的`Argument`类型替换为泛型参数`T`，这个方法现在可以用于获取任何列表的总和。³ 我们还可以进行一些改进：

```
public static double AverageV4<T>(this IEnumerable<T> values, Func<T, int> selector)
{
    double sum = 0;
    int count = 0;
    foreach (T value in values)
    {
       sum += selector(value);
       count++;
    }
    return sum / count;
}
```

将其改为扩展方法使其更易于调用，并且让它接受`IEnumerable<T>`而不是`List<T>`，使其适用于任何值序列。可以按如下方式调用：

```
double average = Assignments.AverageV4(a => a.Score);
```

至此，我们的工作完成了，我们有了一个完全符合需求的方法。然后一位朋友向我们指出了`IEnumerable<T>`的文档，我们发现别人已经为我们完成了这项工作，提供了一个与我们刚编写的方法用法完全相同的方法：

```
double average = Assignments.Average(a => a.Score);
```

这类方法我称之为序列方法，⁴ 它们是 Linq 所做一切的基础。

### 筛选数据

我们的下一个任务是统计每位学生缺失的作业数量。我们编写了以下代码：

```
public int CountOfAssignmentsWithZeroScores()
{
    int count = 0;
    foreach (Assignment assignment in Assignments)
    {
       if (assignment.Score == 0)
       {
            count++;
       }
    }
    return count;
}
```

这种列表遍历多年来一直是基础代码，大多数程序员已经写过数千次。这并不难，但反复做却很繁琐。Linq 提供了一种有趣的替代方案。

首先，我们需要筛选出分数为零的作业：

```
Assignments.Where(a => a.Score == 0);
```

然后我们可以获取这些作业的数量：

```
Assignments.Where(a => a.Score == 0).Count();
```

`Where()`方法的功能与 SQL 中的`WHERE`语句相同；我们从所有作业开始，但只有满足条件的作业才能通过`Where()`方法被计数。

前面的语句可以使用`Count()`方法的另一个重载以不同方式编写：

```

# 转换数据

在这个版本中，我们统计序列中满足条件的所有项。⁵

我们的下一个项目是生成一个简单的平面列表，包含学生姓名和平均分。我们首先定义一个可以保存所需数据的类：

```csharp
class NameAndGrade
{
    public NameAndGrade(string name, double average)
    {
       Name = name;
       Average = average;
    }

    public string Name { get; set; }
    public double Average { get; set; }
}
```

有了这个类，我们可以创建一个表达式来生成`NameAndGrade`实例的集合：

```csharp
students.Select(s => new NameAndGrade(s.Name, s.GetAverageScore()));
```

这使用了`Select()`方法，它将当前序列转换为另一种类型的序列。⁶ 在这个例子中，`Student`序列被转换为`NameAndGrade`序列。

在使用`Select()`方法时，必须定义一个单独的类来保存新信息，这相当繁琐。这是程序员讨厌而编译器擅长处理的繁琐工作。

因此，C#提供了自动生成新类的支持，该类将保存`select`产生的结果项，因此可以直接编写以下代码：

```csharp
var nameAndAverages = students.Select(
    s => new {
       Name = s.Name,
       Average = s.GetAverageScore()
    });
```

在这种情况下，必须使用`var`，因为无法指定所创建的匿名类型的名称。编译器确实会生成一个类，但无法找到其名称。⁷ 这意味着你不能将该类型的实例传递给方法或从方法返回该类型；在这些情况下，你必须自己编写类型。⁸

当然，也可以消除对`GetAverageScore()`方法的调用，并用另一个Linq表达式代替：

```csharp
var nameAndAverages = students.Select(
       s => new
       {
            Name = s.Name,
            Average = s.Assignments.Average(a => a.Score)
       });
```

# 串联序列

下一个任务是计算所有作业的平均分。最直观的写法如下：

```csharp
var a1 = students.Average(s => s.GetAverageScore());
```

这是不正确的；所有平均分的平均值可能不是总体平均值，因为学生可能没有相同数量的作业。也许选择`Assignments`集合会有所帮助：

```csharp
var a2 = students.Select(s => s.Assignments);
```

不幸的是，这并非作业集合，而是作业集合的集合。我们需要一个运算符来枚举多个集合并将它们合并成一个单一序列。这可以通过`SelectMany()`方法实现：

```csharp
var a3 = students.SelectMany(s => s.Assignments).Average(a => a.Score);
```

# 幕后原理

要理解Linq能实现的所有功能，了解一些实现细节至关重要：即Linq是如何运作的。考虑以下表达式：

```csharp
var x = students.Where(s => s.Name.Length < 5).Skip(1).Average(s => s.Assignments.Average(a => a.Score));
```

这看起来很糟糕。如果按如下方式格式化，会清晰一些：

```csharp
var x = students
            .Where(s => s.Name.Length < 5)
            .Skip(1)
            .Average(s => s.Assignments.Average(a => a.Score));
```

C#的规则是表达式从左到右求值，因此操作将按以下顺序进行：

1.  `Where()`对所有学生进行操作，创建一个满足条件的`Student`实例列表。
2.  `Skip()`接收该列表，移除第一个元素，并将其传递下去。
3.  `Average()`接收该列表，遍历所有元素，并计算平均值。

实际上，这与它的实际工作方式几乎相反，因为Linq表达式处理的是`IEnumerable<T>`，而不是`List<T>`。实际的顺序如下：

1.  `Where()`创建一个枚举器，⁹ 该枚举器存储lambda表达式和来自`students`的枚举器，实现`IEnumerable<Student>`，并返回此实例。
2.  `Skip()`创建一个枚举器，该枚举器存储由`Where()`方法返回的枚举器，记住要跳过的元素数量，实现`IEnumerable<Student>`，并返回此实例。
3.  `Average()`存储来自`Skip()`的枚举器及其获取的lambda表达式，并初始化`count`和`sum`变量。然后开始计算平均值。
4.  `Average()`枚举器向`Skip()`枚举器请求一个元素。
5.  `Skip()`枚举器向`Where()`枚举器请求一个元素。
6.  `Where()`枚举器向学生列表请求一个元素。它重复此过程，直到找到满足条件的元素。一旦找到，就将其传递出去。
7.  `Skip()`枚举器递减其保存的跳过计数。如果跳过计数为正，则返回步骤4。否则，将元素传递出去。
8.  `Average()`方法接收该元素，调用lambda从中获取值，并递增`count`和`sum`变量。
9.  如果没有更多元素，`Average()`计算平均值并返回。否则，从步骤4继续该过程。

这种枚举器的链式连接具有许多优点：

*   它避免了中间列表，因此效率更高。¹⁰
*   它将操作的执行推迟到枚举时进行。
*   它允许执行一些有趣的操作。

在前面的示例中，是`Average()`方法启动了枚举，它之所以这样做，是因为它需要所有值来计算其返回值。如果省略了`Average()`：

```csharp
var x = students
            .Where(s => s.Name.Length < 5)
            .Skip(1);
```

则仅执行步骤1和2，因此没有执行任何操作。此语句执行后`x`的值是一个`IEnumerable<Student>`，在有人对其进行枚举之前，它不会执行任何工作。这种行为在Linq to SQL中非常重要。

方法之间的通信可能不仅仅是`IEnumerable<T>`。考虑以下情况：

```csharp
students.OrderBy(s => s.Assignments.Count());
```

这看起来很简单——根据每个学生的作业数量对学生进行排序。以下代码的作用是什么？

```csharp
students
    .OrderBy(s => s.Assignments.Count())
    .ThenBy(s => s.Assignments.Average(a => a.Score));
```

它首先按作业数量排序，然后对于与第一个排序键相等的任何元素，使用平均分数作为次级排序。这是通过`OrderBy()`和`ThenBy()`方法之间使用`IOrderedEnumerable<T>`接口进行的巧妙私有对话完成的，该接口允许将两个排序条件批量处理并一起应用，以数量作为主排序键，以平均值作为次级排序键。

其效果就好像两个选择器被写在一起：

```csharp
students
    .OrderByMany(
       s => s.Assignments.Count(),
       s => s.Assignments.Average(a => a.Score));
```

并且单个函数完成所有排序，¹¹ 这非常酷。

# 查询表达式

作为使Linq to SQL更类似SQL的目标的一部分，C#编译器支持Linq表达式的另一种语法。以下代码：

```csharp
var x = students
            .Where(s => s.Name.Length < 5)
            .Select(s => new
            {
                Name = s.Name,
                Average = s.Assignments.Average(a => a.Score)
            });
```

# LINQ 方法详解

本文档提供对 LINQ 方法的参考，包括聚合、转换、提取和子集方法。

## 概述

LINQ 查询可以通过两种语法表示：查询表达式和方法语法。例如，查询表达式如下：

```csharp
var y = from s in students
       where s.Name.Length < 5
       select new
       {
            Name = s.Name,
            Average = s.Assignments.Average(a => a.Score)
       };
```

这类似于 SQL 的 `select` 语法，但在指定 `select`、`where` 和 `from` 部分的顺序上有所不同。¹²

![image](img/sq.jpg) **注意** 如果在同一代码库中同时使用两种语法，可能会造成混淆。对我来说，标准的 C# 方法更有意义，并且我发现更容易将 Linq 语法与任何涉及的 SQL 查询分开。然而，这在 Linq to SQL 代码中可能不适用，因此最佳方法可能因团队而异。

## 自定义序列方法

编写额外的序列方法很简单。以下是一个跳过序列中偶数索引元素的子集方法：

```csharp
private class EveryOtherEnumerator<T> : IEnumerable<T>
{
    IEnumerable<T> m_baseEnumerable;

    public EveryOtherEnumerator(IEnumerable<T> baseEnumerable)
    {
        m_baseEnumerable = baseEnumerable;
    }

    public IEnumerator<T> GetEnumerator()
    {
        int count = 0;
        foreach (T value in m_baseEnumerable)
        {
            if (count % 2 == 0)
            {
                yield return value;
            }
            count++;
        }
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
}
```

## 序列方法参考

Linq 提供了大量方法，使你的工作更轻松。以下部分按功能对它们进行分组。

### 聚合方法

聚合方法接收一个序列并生成单个值，从而导致序列被枚举。聚合可以操作以下数据类型：

*   `Decimal`
*   `Double`
*   `Float`
*   `Int`
*   `Long`

此外，允许这些类型的任何可为空的值。聚合方法如表 28-1 所示。

**表 28-1. Linq 聚合方法**

| 方法 | 描述 |
| --- | --- |
| `Average()` | 返回值的平均值。 |
| `Count()` | 返回值的计数。 |
| `Min()` | 返回值的最小值。 |
| `Max()` | 返回值的最大值。 |
| `Sum()` | 返回值的总和。 |
| `Aggregate()` | 计算通用聚合。 |

`Aggregate` 方法可用于构建自定义聚合器，但在实践中，编写自定义序列方法更简单。

### 转换方法

转换方法接收一种类型的序列，并将其转换为另一种类型的序列。

#### Select()

`Select()` 方法将提供的表达式应用于序列中的每个元素，生成一个包含所有返回值的新序列。例如：

```csharp
students.Select(s => s.Name);
```

#### SelectMany()

`SelectMany()` 方法将序列中每个项上存在的集合连接成一个单一的序列。例如：

```csharp
students.SelectMany(s => s.Assignments);
```

#### Cast()

`Cast()` 方法将序列中的所有项强制转换为特定类型。例如：

```csharp
List<object> objects = new List<object>();
objects.Add("A");
objects.Add("B");
objects.Add("C");
var sequenceOfString = objects.Cast<string>();
```

`objects` 列表中的每一项都将被强制转换为字符串类型。

#### ToArray()

`ToArray()` 方法返回一个包含序列中所有项的数组。`ToArray()` 会强制执行序列的枚举。

#### ToDictionary()

`ToDictionary()` 方法接收一个实例序列，并将这些实例添加到字典中，使用指定的值作为字典中项的键。

```csharp
List<Student> students = new List<Student>();
Dictionary<string, Student> studentDictionary = students.ToDictionary(s => s.Name);
```

`Dictionary` 类型要求键值都是唯一的。如果键不唯一，`ToLookup()` 方法可能是更好的选择。`ToDictionary()` 会强制执行序列的枚举。

#### ToList()

`ToList()` 方法返回一个包含序列中所有项的 `List`。`ToList()` 会强制执行序列的枚举。

#### ToLookup()

`ToLookup()` 方法接收一个实例序列，并将这些实例添加到查找表中，使用指定的值作为查找表中项的键。`Lookup` 类与 `Dictionary` 类类似，但它存储的不是单个值，而是该值的 `IEnumerable`。

`Lookup` 类型为每个键存储一个值的集合，因此如果键值不唯一，它是一个很好的选择。`ToLookup()` 会强制执行序列的枚举。

### 提取方法

提取方法用于获取一个序列，并从该序列中提取单个元素。例如，`First()` 方法用于获取序列的第一个元素：

```csharp
Student firstStudent = students.First();
```

如果序列为空，则会抛出异常。

某些提取方法有一个“`OrDefault`”变体；此变体会返回该类型的默认值（即 `default(T)`），而不是抛出异常。

```csharp
Student firstStudent = students.FirstOrDefault();
```

有时需要在执行提取之前先过滤列表。例如，以下代码将返回名字长度超过五个字符的第一个学生：

```csharp
students.Where(s => s.Name.Length > 5).First();
```

`First()` 方法还有一个额外的重载，可以更简洁地编写此代码¹³：

```csharp
students.First(s => s.Name.Length > 5);
```

提取方法如表 28-2 所示。

**表 28-2. Linq 提取方法**

| 方法 | 描述 |
| --- | --- |
| `First()` | 返回匹配条件的第一个元素（或无条件的第一个元素），如果没有元素则抛出异常。 |
| `FirstOrDefault()` | 返回匹配条件的第一个元素（或无条件的第一个元素），如果没有元素则返回默认值。 |
| `Last()` | 返回匹配条件的最后一个元素（或无条件的最后一个元素），如果没有元素则抛出异常。 |
| `LastOrDefault()` | 返回匹配条件的最后一个元素（或无条件的最后一个元素），如果没有元素则返回默认值。 |
| `Single()` | 如果序列中只有一个元素，则返回匹配条件的元素（或无条件的元素），如果没有元素则抛出异常。 |
| `SingleOrDefault()` | 如果序列中只有一个元素，则返回匹配条件的元素（或无条件的元素），如果没有元素则返回默认值。 |
| `ElementAt()` | 返回序列中指定索引处的元素，如果元素不存在则抛出异常。 |
| `ElementAtOrDefault()` | 返回序列中指定索引处的元素，如果元素不存在则返回默认值。 |
| `DefaultIfEmpty()` | 如果序列中有元素，则返回该序列；否则返回一个包含一个默认值元素的序列。 |

### 子集方法

子集方法用于生成原始序列的一个子序列。其中最常用的是 `Where()` 方法。例如，以下代码生成所有名字长度少于五个字符的学生：

```csharp
var shortNameStudents = students.Where(s => s.Name.Length < 5);
```

## 子集方法

子集方法如表 28-3 所示。

表 28-3. Linq 子集方法

| 方法 | 描述 |
| --- | --- |
| `Where()` | 返回序列中匹配指定条件的子集。 |
| `Distinct()` | 返回序列中没有相等元素的子集，使用默认相等比较器或指定的相等比较器。 |
| `OfType()` | 返回序列中属于指定类型的子集。 |
| `Skip()` | 跳过序列开头的 *n* 个元素，并返回序列的剩余部分。 |
| `SkipWhile()` | 跳过序列开头所有匹配条件的元素。 |
| `Take()` | 返回序列开头的 *n* 个元素，然后跳过序列的剩余部分。 |
| `TakeWhile()` | 返回序列开头所有匹配条件的元素，然后跳过序列的剩余部分。 |

## 排序方法

排序方法用于重新排列序列中的元素。排序方法列于表 28-4 中。

表 28-4. Linq 排序方法

| 方法 | 描述 |
| --- | --- |
| `OrderBy()` | 根据键或比较器按升序对序列中的元素进行排序。 |
| `OrderByDescending()` | 根据键或比较器按降序对序列中的元素进行排序。 |
| `Reverse()` | 返回元素顺序反转的序列。 |
| `ThenBy()` | 根据键或比较器对先前排序方法中相等的元素进行排序。 |
| `ThenByDescending()` | 根据键或比较器对先前排序方法中相等的元素按降序进行排序。 |

## 整个序列方法

整个序列方法对整个序列执行操作。例如，以下代码生成两个整数列表的集合并集：

```csharp
int[] list1 = { 1, 3, 5, 7, 9 };
int[] list2 = { 1, 2, 3, 5, 8, 13 };
var unionOfLists = list1.Union(list2);
```

整个序列方法如表 28-5 所示。

表 28-5. Linq 整个序列方法

| 方法 | 描述 |
| --- | --- |
| `Intersect()` | 返回两个序列的集合交集。 |
| `Union()` | 返回两个序列的集合并集。 |
| `Except()` | 返回两个序列的集合差集。 |
| `Concat()` | 返回两个列表的串联元素。 |
| `Zip()` | 并行遍历两个序列，返回一个依赖于每个序列中对应元素的新序列。 |

比较操作可以使用默认的相等比较器执行，也可以通过指定相等比较器来执行。

结果序列中元素的顺序未定义。所有这些方法都会强制枚举序列。

## 条件方法

条件方法会计算一个序列并返回一个布尔值。例如，`Any()` 方法可用于判断是否有任何学生的姓名长度超过 30 个字符：

```csharp
bool veryLongNameStudents = _students.Any(s => s.Name.Length > 30);
```

条件方法如表 28-6 所示。

表 28-6. Linq 条件方法

| 方法 | 描述 |
| --- | --- |
| `All()` | 如果序列中的所有元素都满足条件，则返回 `true`。 |
| `Any()` | 如果序列中的任意元素满足条件，则返回 `true`。 |
| `Contains()` | 如果序列包含指定的元素，则返回 `true`。 |
| `SequenceEqual()` | 如果两个序列相等，则返回 `true`。 |

比较操作可以使用默认的相等比较器执行，也可以通过指定相等比较器来执行。

## 生成器方法

生成器方法用于生成序列。生成器方法如表 28-7 所示。

表 28-7. Linq 生成器方法

| 方法 | 描述 |
| --- | --- |
| `Range()` | 生成一个整数序列。 |
| `Repeat()` | 返回一个包含重复指定次数元素的序列。 |
| `Empty()` | 返回空序列。 |

### Join()

`Join()` 方法接受两个序列，并使用特定的键将它们连接在一起；这是数据库执行的“内连接”方法。考虑以下代码：

```csharp
class StudentEmail
{
    public string Name { get; set; }
    public string EmailAddress { get; set; }
}

List<Student> students = ...
List<StudentEmail> studentEmails = ...

var joined = students.Join(studentEmails,
    s => s.Name,
    e => e.Name,
    (s, e) => new
    {
        Name = s.Name,
        EmailAddress = e.EmailAddress,
        Average = s.GetAverageScore()
    });
```

`Student` 和 `StudentEmail` 类都存储了学生的姓名，因此可以使用姓名将它们关联起来。¹⁴ `Join()` 方法指定了第二个序列、用于确定要比较哪些值的两个选择器，以及一个用于创建结果的方法。

此连接操作的示例数据列于表 28-8 和 28-9 中。

表 28-8. 学生示例数据

| 姓名 | 平均分 |
| --- | --- |
| John | 20 |
| Bob | 15 |
| Sally | 18 |

表 28-9. StudentEmail 示例数据

| 姓名 | 电子邮件地址 |
| --- | --- |
| John | `John@school.org` |
| Bob | `Robert@school.org` |
| Tony | `Anthony@school.org` |

连接的结果如表 28-10 所示。

表 28-10. 连接结果

| 姓名 | 平均分 | 电子邮件地址 |
| --- | --- | --- |
| John | 20 | `John@school.org` |
| Bob | 15 | `Robert@school.org` |

结果集仅包含键值在两个序列中匹配的那些项。

在 `Join()` 内部，它会为第二个序列中的键创建一个 `Lookup`，然后使用该查找来查找与第一个序列中的键匹配的值，因此效率相当高。请注意，与 SQL 操作一样，`Join()` 方法是组合性的；如果学生序列中有两个“John Smith”条目，而电子邮件序列中有三个，则最终序列将包含六个“John Smith”条目。

![image](img/sq.jpg) **注意** 如果您有 SQL 经验，您可能会问自己“其他类型的连接在哪里？”只有内连接直接通过序列运算符支持，尽管相同的操作可以通过其他方式执行。如果您没有 SQL 经验，不必担心；这个话题将在第 30 章中更详细地讨论。

### GroupBy()

`GroupBy()` 方法用于获取整个序列，并根据特定的键值将其分组到不同的桶中。考虑以下数据：

```csharp
List<Demographics> data = new List<Demographics>();
data.Add(new Demographics("Fred",   55, 98008, 55000));
data.Add(new Demographics("Barney", 58, 98052, 125000));
data.Add(new Demographics("Wilma",  38, 98008, 250000));
data.Add(new Demographics("Dino",   12, 98001, 12000));
data.Add(new Demographics("George", 55, 98001, 80000));
data.Add(new Demographics("Elroy",   8, 98008,   8000));
data.Add(new Demographics("Judy",   16, 98008, 18000));
data.Add(new Demographics("Jane",   48, 98008, 251000));
```

`GroupBy()` 可用于按邮政编码对数据进行分组：

```csharp
var x = data.GroupBy(d => d.ZipCode);
```

结果看起来很像一个 `Lookup` 结构；每个唯一的键值都有一个不同的键，并且所有被分组的元素都存储在这些键之一下。

以下代码可用于输出结果：

```csharp
foreach (var group in x)
{
    Console.WriteLine(group.Key);
    foreach (var item in group)
    {
        Console.Write("    ");
        Console.WriteLine(item);
    }
}
```

输出：
```

Fred, 55, 98008, 55000
Wilma, 38, 98008, 250000
Elroy, 8, 98008, 8000
Judy, 16, 98008, 18000
Jane, 48, 98008, 251000
Barney, 58, 98052, 125000
Dino, 12, 98001, 12000
George, 55, 98001, 80000

数据分组后，可以使用聚合方法之一进行汇总：

```
var x = data
    .GroupBy(d => d.ZipCode)
    .Select(d => new
        {
            ZipCode = d.Key,
            AverageSalary = d.Average(d2 => d2.Salary)
        });
```

这将生成一个元素序列，其中包含邮政编码以及该组中所有邮政编码的平均薪资。

¹ 对于我们这些在过程式语言中长大的人来说，这更传统。

² Linq 使用的范式可以轻松扩展并应用于其他领域。

³ 您可能已经注意到硬编码的 `int` 作为第二个类型参数。如果能编写一个适用于所有“数值”类型的平均值方法，那就太好了，但是——与其他一些语言不同——C# 和 .NET 没有支持这种操作的类型系统，所以如果我们想使用不同的数值类型，就只能使用单独的重载。我们可以通过定义自己的数据类型来实现一个定义算术运算的接口来绕过这个问题，但为每种数值类型多次定义方法更简单、更清晰。

⁴ 据我所知，没有普遍接受的术语。从语言角度来看，它们只是方法，因此没有单独的名称。

⁵ 这种用同一个方法名做两件不同事情的重载方式令人困惑。像 `CountWhere()` 这样的名称对我来说更有意义。

⁶ 如果该方法命名为 `Transform()` 而非 `Select()` 会更清晰，但 `Select` 这个术语源自 SQL 领域，因此我们只能沿用这个命名，除非你能回到 20 世纪 70 年代去改变历史。

⁷ 严格来说，这种说法并不准确。你可以对程序集运行 `ILDASM` 来查明其名称，然后在代码中使用该名称——尽管这样做*真的*是个坏主意，坏到你应该忘掉我曾提过它。在这种情况下，该名称是 `<>f__AnonymousType0'@<'<Name>j__TPar','<Average>j__TPar'>.`

⁸ 在设计 Linq 期间，关于如何命名匿名类型（以便将其用作函数参数）曾有过大量讨论，但我们未能提出令人满意的解决方案。

⁹ 更具体地说，它创建了一个实现 `IEnumerable<Student>` 的类的实例，并返回该实例。

¹⁰ 某些方法（例如 `Reverse()`）需要完整枚举才能生成项目列表。

¹¹ 如果你好奇，该方法的定义如下：`public static IEnumerable<T> OrderByMany<T>(this IEnumerable<T> values, params Func<T, double>[] selector)` 具体实现留给读者作为练习。

¹² 顺序被重新排列，以便 IntelliSense 能在 `select` 子句中正常工作；在常规的 SQL 语法顺序（`select`、`from`、`where`）中，由于 `from` 子句尚未编写，无法在 `select` 子句中提供 IntelliSense。

¹³ 这个方法的命名不太理想；如果将其命名为 `FirstWhere()` 会更清晰，这样就能明显区别于 `First()`。

¹⁴ 在实际应用中，建议使用更具唯一性的标识，例如学生证号码。

## 第 29 章

![image](img/frontdot.jpg)

## Linq to XML

XML 是一种非常流行的格式——*非常*流行的格式——因此，它常常给开发者带来不小的麻烦，这多少有些令人惊讶。

### “老派”风格

.NET 基类的第一个版本提供了两种解析 XML 的方式。处理 XML 的简单方法是使用 `XML DOM`，它允许开发者轻松查找文档中的元素、根据架构验证元素以及执行此类操作。它使用起来相当简单¹，但也是一个相当笨重的工具；加载和解析 XML 需要一些时间，并且会消耗相当多的内存。

另一个极端是 `XmlReader` 和 `XmlWriter` 类。它们解析 XML 的速度非常快，但提供的帮助不多；开发者必须编写复杂的代码，这些代码最终难以理解且难以修改。但它们速度很快。

创建 XML 也有同样的选择：庞大的 DOM、`XmlWriter` 类，以及一直很流行的 `WriteLine()` 方法²。

不久之后，`XPathDocument` 类出现了，它为解析提供了一种折中方案；它比 DOM 更快，并且比 `XmlReader` 类更容易使用。但在创建 XML 文档方面，并没有改进的方法。

### Linq to XML

`Linq to XML` 这个名称有点用词不当。在这个总称下包含以下内容：

*   一种创建 XML 的新语法
*   一种更优雅的解析 XML 的方式
*   与其他 Linq 抽象的无缝对接

### 创建 XML

为了提供一些背景信息，下面是一些使用 DOM 创建 XML 的代码：

```
static public string CreateXmlExample1DOM()
{
    XmlDocument xmlDocument = new XmlDocument();
    XmlNode xmlBooksNode = xmlDocument.CreateElement("books");
    xmlDocument.AppendChild(xmlBooksNode);
    XmlNode xmlBookNode = xmlDocument.CreateElement("book");
    xmlBooksNode.AppendChild(xmlBookNode);
    XmlNode xmlNameNode = xmlDocument.CreateElement("name");
    xmlNameNode.InnerText = "Fox in socks";
    xmlBookNode.AppendChild(xmlNameNode);
    XmlNode xmlPriceNode = xmlDocument.CreateElement("price");
    xmlPriceNode.InnerText = "35.99";
    xmlBookNode.AppendChild(xmlPriceNode);
    return xmlDocument.OuterXml;
}
```

看看这段代码，并写下它生成的 XML。

我猜你花了一些时间才完成，而每当阅读这段代码时，也需要付出类似的努力。`Linq to XML` 的主要目标之一就是让 XML 的创建更易于编写和理解。以下是它生成的 XML：³

```
<books>
  <book>
    <name> Fox in socks</name>
    <price> 35.99</price>
  </book>
</books>
```

你将使用 `XElement` 类生成相同的 XML。先从其中一个内部元素开始。

```
XElement element = new XElement("name", "Fox in socks");
```

这样可以在一条语句中同时完成创建元素和设置值的操作，并且不需要单独的文档引用来创建新元素。这使得创建返回 `XElement` 的方法变得很容易。

现在，你可以添加其他元素。

```
XElement element =
    new XElement("books",
       new XElement("book",
            new XElement("name", "Fox in socks"),
            new XElement("price", "35.99")
       )
    );
return element.ToString();
```

很好，`XElement` 的构造函数允许你传递一个子元素列表，因此对于 `book` 元素，可以轻松地传递 `name` 和 `price` 子元素。这段代码比 `XDocument` 版本简短得多；代码的排列和格式与其生成的 XML 具有相同的结构。

更常见的情况是，你需要能够从某种数据结构生成书籍列表。通过一点 Linq 代码来生成书籍元素序列，可以轻松实现这一点。

```
class Book
{
    public string Name { get; set; }
    public Decimal Price { get; set; }
}
var books = new List <Book> (){
```

# 使用 XElement 创建 XML 文档

```csharp
new Book(){ Name = "Fox in socks", Price = 35.99M },
new Book(){ Name = "Rocks in box", Price = 12.99M },
new Book(){ Name = "Lox in crocks", Price = 9.99M } };

XElement element =
    new XElement("books",
            books.Select(x => new XElement("book",
                                      new XElement("name", x.Name),
                                      new XElement("price", x.Price)
                                )
                        )
    );
```

这将生成以下 XML：

```xml
<books>
    <book>
        <name> Fox in socks</name>
        <price> 35.99</price>
    </book>
    <book>
        <name> Rocks in box</name>
        <price> 12.99</price>
    </book>
    <book>
        <name> Lox in crocks</name>
        <price> 9.99</price>
    </book>
</books>
```

你可以通过创建属性而不是元素来节省一些空间。

```csharp
XElement element =
    new XElement("books",
            books.Select(x = > new XElement("book",
                                      new XAttribute("name", x.Name),
                                      new XAttribute("price", x.Price)
                                  )
                        )
            );
```

这段代码将生成以下 XML：

```xml
<books>
    <book name = "Fox in socks" price = "35.99" />
    <book name = "Rocks in box" price = "12.99" />
    <book name = "Lox in crocks" price = "9.99" />
</books>
```

## 命名空间

回顾之前的一段代码，请看下面：

```csharp
XElement element = new XElement("name", "Fox in socks");
```

如果你查看 `XElement` 的构造函数，会发现没有一个构造函数将字符串作为第一个参数，但确实有几个构造函数将 `XName` 作为第一个元素。进一步探索，你会发现 `XName` 声明了以下转换：

```csharp
public static implicit operator XName(string localName);
```

因此，这段代码等同于以下代码：

```csharp
XElement element = new XElement((XName) "name", "Fox in socks");
```

字符串 `"name"` 会被自动用于构造一个 `XName`，在此过程中它会设置 `XName` 类的 `LocalName` 属性。

这种构造方式会生成一个仅包含本地名称的元素。如果你需要创建带有命名空间的名称，可以使用以下方法：

```csharp
XNamespace myNamespace = "http://www.example.com";
XElement element = new XElement(myNamespace + "books");
```

`XNamespace` 同时定义了隐式转换和加法运算符：

```csharp
public static implicit operator XNamespace(string namespaceName);
public static XName operator + (XNamespace namespaceName, string localName);
```

转换操作用于从字符串创建命名空间，而加法运算符则用于从命名空间和本地名称创建 `XName`，最终生成如下 XML：

```xml
<books xmlns = "http://www.example.com" />
```

### 关于设计的简要讨论

此领域中的一些设计决策值得稍作讨论。

第一个决策是选择直接从字符串创建 `XName` 实例（通过重载的转换运算符），而不是采用传统方式重载 `XElement` 的构造函数和方法以接受字符串或 `XName`。这确实使方法的正确定义变得更容易，并带来了一定的简洁性，但理解其整体工作原理却更困难了。当 IntelliSense 显示一个接受 `XName` 的方法，而你却不知道如何创建一个 `XName` 时，可能会感到有些困惑。⁴

第二个决策是能够直接从字符串创建 `XNamespace` 实例。命名空间很少被创建，而且它们通常不会内联在 XML 创建代码中，因此不通过简单的构造函数来实现这一点几乎没有什么好处。

最后一个决策是使用加法运算符从 `XNamespace` 和字符串创建 `XName`。这允许开发者编写如下代码：

```csharp
var element = new XElement(myNamespace + "books");
```

这比替代方案略短，但可以说清晰度稍差。

```csharp
var element = new XElement(myNamespace.GetName("books"));
```

总之，我认为整体设计有点过于巧妙，我更希望它更传统一些，即使这会稍微牺牲可读性。在编写本节内容时，我发现编写以下代码是合法的，但这显然是错误的：

```csharp
var element = new XElement((XNamespace)"http://www.example.com" + "books");
```

### 命名空间前缀

通常希望在节点上使用命名空间前缀，而不是完整的命名空间。

```xml
<bk:books xmlns:bk="http://examplelibrary.com" xmlns:pr="http://pricelibrary.com">
    <bk:book>
        <bk:name> Fox in Sox</bk:name>
        <pr:price> 12.95</pr:price>
        <bk:pages> 55</bk:pages>
    </bk:book>
</bk:books>
```

你可以通过在适当位置添加定义前缀的命名空间属性来实现这一点，`XElement` 会在 XML 中使用这些前缀。

```csharp
XNamespace booksNamespace = "http://examplelibrary.com";
XNamespace priceNamespace = "http://pricelibrary.com";
XElement element =
    new XElement(booksNamespace + "books",
       new XAttribute(XNamespace.Xmlns + "bk", booksNamespace.NamespaceName),
       new XAttribute(XNamespace.Xmlns + "pr", priceNamespace.NamespaceName),
       new XElement(booksNamespace + "book",
            new XElement(booksNamespace + "name", "Fox in Sox"),
            new XElement(priceNamespace + "price", "12.95"),
            new XElement(booksNamespace + "pages", "55")
       )
    );
```

### 注释

你可以通过添加 `XComment` 实例轻松添加注释。以下代码添加了一条注释：

```csharp
XElement element =
    new XElement("books",
       new XElement("book",
            new XComment("name is the short name"),
```

### XText

`XText` 实例可用于在 XML 树的其他位置添加文本。例如，以下代码创建了一个同时包含子元素和文本的 `book` 节点：

```
XElement element =
    new XElement("books",
       new XElement("book",
            new XText("book status"),
            new XElement("name", "Fox in socks"),
            new XElement("price", "35.99")
       )
    );
```

这将生成以下内容：

```
<books>
<book> book status
<name> Fox in socks</name>
<price> 35.99</price>
</book>
</books>
```

### XDocument

`XElement` 类可用于大多数操作，但在某些情况下，`XDocument` 类的额外功能会很有用。它提供了以下功能：
* `Declaration` 属性，允许设置在生成的 XML 文件顶部 `<?xml ...`> 指令中发出的值
* 一个放置处理指令的位置，用于向应用程序传递信息
* 指定文档类型的方法

以下是使用 `XDocument` 的示例：

```
XDocument document = new XDocument(
    new XProcessingInstruction(
       "xml-stylesheet",
       @"type = ""text/xsl"" href = ""style.xsl"""),
    new XElement("books"));

document.Declaration = new XDeclaration("1.0", "utf-8", "yes");
document.Save(@"%temp%\test.xml");
```

这将生成以下文件：

```
<?xml version = "1.0" encoding = "utf-8" standalone = "yes"?>
<?xml-stylesheet type = "text/xsl" href = "style.xsl"?>
<books />
```

## 解析 XML

上一节并不是很“Linq 风格”，这并不奇怪，因为 Linq 中的 *q* 代表“查询”，而创建 XML 与查询完全无关。本节关于解析的内容将更多地依赖 Linq。

### 加载 XML

与创建 XML 类似，可以使用 `XDocument` 类或 `XElement` 类加载 XML。如果你需要 `XDocument` 的额外功能，请使用该类；否则，使用 `XElement`。

对于这两个类，有两种加载 XML 的方式。
* 可以使用 `Load()` 方法从文件、流、`XmlReader` 或 `TextReader` 加载 XML。
* 可以使用 `Parse()` 方法解析 XML 文本字符串。

以下是两种不同方式的示例：

```
XElement element1 = XElement.Load(@"c:\test.xml");
XElement element2 = XElement.Parse(" < books> <book> <name> Fox in Sox</name> </book> </books> ");
Console.WriteLine(element1);
Console.WriteLine(element2);
```

使用 `XDocument` 的代码是相同的，只是对 XML 的访问需要通过 `XDocument` 的 `Root` 属性。

### XElement 表示法

理解 `XElement` 用于 XML 树的模型和术语非常重要。考虑以下 XML：

```
<books>
<book>
<name> Fox in Sox</name>
<price> 12.95</price>
<editions>
<edition>
<number> 1</number>
<year> 1956</year>
<price> 1.49</price>
</edition>
<edition>
<number> 2</number>
<year> 1973</year>
<price> 5.59</price>
</edition>
</editions>
<pages> 55</pages>
</book>
<book>
<name> Fox in Crocs</name>
</book>
</books>
```

此 XML 的树形结构如图 29-1 所示。
![9781430245933_Fig29-01.jpg](img/9781430245933_Fig29-01.jpg)

图 29-1 . `editions` 节点的直接关系

如果你声明以下变量：

```
XElement editions;
```

# 节点关系与查询

并将其分配给图中中间位置（以黑色标记）的 `editions` 元素，则相关元素将如 表 29-1 所示。

表 29-1. 通过直接关系与 `editions` `XElement` 相关的元素

| 表达式 | 描述 |
| --- | --- |
| `editions.Parent` | `editions` 节点的父节点（`book`） |
| `editions.Elements()` | `editions` 节点的子节点（`edition`, `edition`） |
| `editions.ElementsBeforeSelf()` | `editions` 节点之前出现的同级节点（`name`, `price`） |
| `editions.ElementsAfterSelf()` | `editions` 节点之后出现的同级节点（`pages`） |

`Parent` 和 `Elements()` 表达式仅引用 `editions` 元素的上一级和下一级。如图 29-2 所示，还可以进一步向上或向下追溯。

![9781430245933_Fig29-02.jpg](img/9781430245933_Fig29-02.jpg)

图 29-2 . `editions` 节点的上下级关系

上下级关系在表 29-2 中进行了描述。

表 29-2. 通过上下级关系与 `editions` `XElement` 相关的元素

| 表达式 | 描述 |
| --- | --- |
| `editions.Ancestors()` | `editions` 节点的祖先节点，按距离 `editions` 节点由近到远的顺序排列（`book`, `books`） |
| `editions.Descendants()` | `editions` 节点的所有后代节点，按文档顺序排列（`edition`, `number`, `year`, `price`, `edition`, `number`, `year`, `price`） |

所有这些方法都有接受 `XName` 参数的重载，该参数仅返回与该 `XName` 匹配的元素。此外，`Ancestors()` 和 `Descendants()` 还有名为 `AncestorsAndSelf()` 和 `DescendantsAndSelf()` 的变体，它们会包含当前元素。

## 节点表达式

之前的所有表达式仅考虑树中的 `XElement` 实例。正如本章前面所见，树中可能还有其他节点，例如 `XComment`、`XText` 或 `XProcessingInstruction`。要获取 `XElement` 实例和其他节点，请使用表 29-3 中描述的表达式。

表 29-3. `XElement` 和所有节点表达式

| 仅 `XElement` | `XElement` 和其他节点 |
| --- | --- |
| `editions.Elements()` | `Editions.Nodes()` |
| `editions.ElementsBeforeSelf()` | `Editions.NodesAfterSelf()` |
| `editions.ElementsAfterSelf()` | `Editions.NodesBeforeSelf()` |
| `editions.Ancestors()` | 无节点版本⁸ |
| `editions.AncestorsAndSelf()` | 无节点版本 |
| `editions.Descendants()` | `editions.DescendantNodes()` |
| `editions.DescendantsAndSelf()` | `editions.DescendantNodesAndSelf()` |

## `XElement` 方法命名

`XElement` 中使用的命名目标是清晰区分 `XElement` 和其他节点类型，并在这两种操作之间使用通用的命名模式。

不幸的是，这导致最常用的操作之一——访问节点的子节点——使用了名称 `Elements`，而不是更显而易见的名称 `Children`。`Elements` 和 `ElementsBeforeSelf`/`ElementsAfterSelf` 这两个名称都使用了术语 `Element`，尽管前者指的是子元素，后者指的是同级元素。

我个人的偏好是，对于更常用的元素表达式使用自然名称（`Children`、`SiblingsBeforeSelf` 和 `SiblingsAfterSelf`），然后为节点表达式接受不太自然的名称。

## 在树中查找节点

使用上一节中的书籍示例，您想要查找所有书籍的名称。您编写的第一个代码版本如下：

```csharp
var books = booksElement.Elements("book");
foreach (var book in books)
{
    Console.WriteLine(book.Element("name").Value);
}
```

这生成了期望的结果，但有点笨拙；在 `books` 级别，您必须找到所有 book 子节点，然后在 `book` 级别，您必须找到所有 name 子节点并输出它们。也许 Linq 可以提供帮助。

```csharp
var bookNames = booksElement.Elements("book")
                   .SelectMany(book => book.Elements("name"))
                   .Select(name => name.Value);
```

嗯。这看起来更复杂了。下面这个怎么样？

```csharp
var bookNames = booksElement
                   .Descendants("name")
                   .Select(name => name.Value);
```

这看起来很有希望；您无需逐层遍历树，而是可以深入树中，通过一次操作提取值。事实上，这确实返回了您期望的两个书名。您能用 `price` 做类似的事情吗？这个怎么样？

```csharp
var bookPrices = booksElement
                     .Descendants("price")
                     .Select(name => name.Value);
```

这会生成四个 `price` 值，而不是您期望的两个。它不仅找到了作为 `book` 元素子节点的两个 `price` 元素，还找到了作为 `edition` 元素子节点的两个 `price` 元素。

这种方法的问题不在于此类情况，因为很明显您没有得到期望的值。问题在于，将来对 XML 的更改可能会在不同的上下文中使用相同的节点名称，从而导致难以发现的错误。

![image](img/sq.jpg) **提示**  如果节点名称在文档的其他地方被重用，使用 `Descendants()` 按名称查找节点的代码将会失效。请使用替代结构，例如下一节中的 `XPath` 方法。

## XPath 之美

需要一种方法来唯一指定树中的路径，这通常使用 `XPath` 表达式来完成。乍一看，`XElement` 世界不支持 `XPath` 表达式，但事实证明，支持是通过 `System.Xml.XPath` 中的扩展方法定义的，只需 `using` 该命名空间即可启用该支持。⁹

在您第一次尝试解析时，您编写了单独的语句来向下遍历树以找到所需的节点。`XPath` 允许您通过单个字符串语句指定穿过树的路径。

```csharp
var bookPrices = booksElement
                     .XPathSelectElements("book/price")
                     .Select(name => name.Value);
```

`XElement` 还公开了一个 `XPathEvaluate()` 方法，该方法可以计算任何通用的 XPath 表达式，但由于表达式可以返回几种不同的类型（`bool`、`double`、`string` 或 `IEnumerable <T>`），因此该方法返回类型为 `object`，这使得处理起来不太方便。考虑以下使用属性存储值的 XML：

```xml
<book>
  <price full = "15.99" wholesale = "7.99" />
</book>
```

提取批发价需要以下代码：

```csharp
var wholesale = ((IEnumerable <object>) book
       .XPathEvaluate("price/@wholesale"))
       .Cast <XAttribute> ()
       .Select(att => att.Value)
       .First();
```

代码量很大，考虑到属性如此常见，没有内置的辅助方法来获取它们有点令人惊讶。不过，您可以添加一个。

# 第 30 章：LINQ to SQL

像 C# 这样的面向对象语言和 SQL 关系数据库对世界的看法不同。这有时被称为*阻抗不匹配*。C# 中的对象和数据库中的行的概念看起来非常相似，并且有许多尝试将它们统一起来，Linq to SQL 就是其中比较成功的一个。

Linq to SQL 是一个非常庞大的主题，要彻底地介绍它需要一整本书。¹ 本章是对使用 Linq to SQL 的介绍。

## 手动连接

在出现简化工作的支持之前，有大量的代码是手动编写来访问数据库的，类似于下面这样：

```csharp
class Person
{
    public string LastName { get; set; }
    public string PersonType { get; set; }

    public Person (IDataReader reader)
    {
       int i = 0;
       LastName = (string)reader[i++];
       PersonType = (string)reader[i++];
    }
}

class PersonFetcher
{
    List<Person> GetPersons(string query)
    {
       List<Person> results = new List<Person>();

       SqlDataReader reader = Database.ExecuteReader(query);
       while (reader.Read())
       {
            Person person = new Person(reader);
            results.Add(person);
       }
       return results;
    }
}
```

`Person` 构造函数接收数据库行并将其映射到类的属性上。这是编写访问数据库代码时典型的样板代码。一个很大的缺点是，它仅在查询返回一组特定列（本例中为姓名、年龄和出生日期）时才有效。如果你需要获取地址信息，要么必须修改类（以及所有使用它的查询）以返回地址信息，要么创建一个新类（`PersonIncludingAddress`），要么修改 `Person` 类，使其在查询返回地址信息时保存该信息，否则保存为 null。²

另一个明显的缺点是，你必须编写代码来执行所有操作，而这并不是项目中最令人兴奋的部分。然而，这样做很容易理解代码在做什么，也易于调试，并且你可以利用数据库的强大功能来执行高效的查询。

## 查询和类生成

似乎你可以给用户一些帮助。在这里，你将通过几个向导对话框为用户提供一种指定查询和其他信息的方式，并且你将创建一个类来保存查询结果以及填充该类的方法。然后用户可以编写如下代码：

```csharp
PersonDataSetTableAdapters.PersonTableAdapter personTableAdapter =
    new PersonDataSetTableAdapters.PersonTableAdapter();
PersonDataSet.PersonDataTable personDataTable = personTableAdapter.GetData();

foreach (PersonDataSet.PersonRow personRow in personDataTable.Rows)
{
    // ...
}
```

## XPathHelper 工具类

下面是一个实用的 `XPathHelper` 类，用于简化从 XML 元素中提取属性值的操作。

```csharp
public static class XPathHelper
{
    public static IEnumerable<string> XPathSelectAttributes(
       this XElement element,
       string xpathExpression)
    {
       return ((IEnumerable<object>) element.XPathEvaluate(xpathExpression))
            .Cast<XAttribute>()
            .Select(att => att.Value);
    }

    public static string XPathSelectAttribute(
       this XElement element,
       string xpathExpression)
    {
       return XPathSelectAttributes(element, xpathExpression).First();
    }
}
```

定义好之后，现在提取属性的值就非常简单了。

```csharp
string wholesale = book.XPathSelectAttribute("price/@wholesale");
```

### 命名空间与解析

处理包含命名空间的 XML 文档是相当常见的。考虑以下 XML：

```xml
<books xmlns="http://examplelibrary.com">
    <book>
        <name>Fox in Sox</name>
        <price xmlns="http://pricelibrary.com">12.95</price>
        <pages>55</pages>
    </book>
    <book>
        <name>Fox in Crocs</name>
        <price xmlns="http://pricelibrary.com">9.95</price>
    </book>
</books>
```

我们很容易直接走到 `books` 元素前，要求获取所有 `book` 子元素。

```csharp
XElement booksElement = GetExampleXmlWithNamespaces();
foreach (var book in booksElement.Elements("book"))
{
    Console.WriteLine("N: {0}", book);
}
```

这样是行不通的，因为在默认命名空间中没有任何名为 `book` 的元素。你需要在正确的命名空间中查找。

```csharp
XNamespace booksNamespace = "http://examplelibrary.com";
XNamespace priceNamespace = "http://pricelibrary.com";

foreach (var book in booksElement.Elements(booksNamespace + "book"))
{
    Console.WriteLine(book.Element(booksNamespace + "name").Value);
    Console.WriteLine(book.Element(priceNamespace + "price").Value);
}
```

### 访问元素值

在前面的示例中，你从 `book` 节点中提取了 `price` 节点的字符串值。如果能将其作为数值而非字符串来处理，将会非常有用。你可以通过以下代码简单地实现这一点：

```csharp
string temp = book.Element(priceNamespace + "price").Value;
Decimal price = Decimal.Parse(temp);
```

然而，临时变量有点烦人。`XElement` 类定义了到多种不同数据类型的显式转换，因此前面的代码可以简化为以下形式：

```csharp
price = (Decimal) book.Element(priceNamespace + "price");
```

---

**脚注：**

¹ 假设你比我更擅长记住命名空间的工作原理。
² 纯粹主义者可能会皱眉，但有很多代码都是这样编写的。
³ 本章中的所有 XML 示例都经过格式化以便于阅读。实际生成的 XML 可能在空白字符上有所不同。
⁴ 对于 API，我有一条规则，叫做“无意外”。如果你想创建一个 `XName`，你首先会寻找实例构造函数（没有），然后寻找静态工厂类（也没有）。接着你不得不去阅读 MSDN 中的备注来理解发生了什么。
⁵ 除非必要，否则尽量避免这样做；它会使解析变得困难得多。
⁶ 因为这是存储的 XML 的一部分，而不是严格意义上的 XML 文档的一部分，所以只有在你保存 `XDocument` 时才会生成它。它不会出现在 `ToString()` 方法的返回值中。
⁷ 处理指令也可以添加到 `XElement` 中。
⁸ 该树仅由 `XElement` 节点表示，因此树中较高的节点必须是 `XElement` 类型。
⁹ 代码使用 `Descendants()` 而不是 XPath 的原因之一是，如果不添加这个 `using` 语句，XPath 支持就不会出现。当然，你的作者绝不会做那样的事……

## Console.WriteLine(personRow.PersonType);

}

```

好处是你无需创建 `Person` 类或编写获取数据并创建员工的方法，但这并非没有缺点。从这段代码中不清楚 `GetData()` 方法使用了什么查询，并且如果你修改底层 `Person` 表的定义以包含一个新列，你将不得不更新每个引用该表的查询。这可能比手动添加列时花费的时间更长。

还有一个问题。有一天，你收到一个请求，要求返回所有人员是员工的 `Person` 记录列表。这是一个简单的筛选，可以编写如下代码：

```
PersonDataSetTableAdapters.PersonTableAdapter personTableAdapter =
    new PersonDataSetTableAdapters.PersonTableAdapter();
PersonDataSet.PersonDataTable personDataTable = personTableAdapter.GetData();
List <PersonDataSet.PersonRow> employees = new List <PersonDataSet.PersonRow> r />();
foreach (PersonDataSet.PersonRow personRow in personDataTable.Rows)
{
    if (personRow.PersonType == "EM")
    {
       employees.Add(personRow);
    }
}
foreach (PersonDataSet.PersonRow personRow in employees)
{
    Console.WriteLine(personRow.LastName);
}
```

当你查看员工列表时，发现其中包含了你期望的所有姓名。恭喜你，你刚刚从数据库中获取了近 20,000 行人员数据，然后丢弃了除 273 行之外的所有数据。而且你获取了每个人的所有数据，即使你只对姓氏感兴趣。你的查询花费的时间比实际需要的长得多，占用了更多的网络带宽，并给你的服务器带来了更大的负载。

“正确做法”是返回数据集设计器，创建新的数据集类型，编写一个仅返回员工姓氏的查询，然后使用该查询。然而，如果这样做，你很快就会得到大量数据集和适配器，并且很难弄清楚你想要哪一个。

![image](img/sq.jpg) **注意**  毫无疑问，有些人会说：“不，你应该使用存储过程。”请记住这个想法；我将在本章后面再讨论它。

我们需要一种执行查询的方式，它简单、易于理解，并且不会创建大量无关的类。也许你可以将一些 Linq 技术应用于此场景。

## Linq to SQL

如果你从 `Person` 表中获取了所有行并放入 `List <Person>` 中，那么你可以使用一个简单的 Linq 查询来查找员工。

```
PersonDataSetTableAdapters.PersonTableAdapter personTableAdapter =
    new PersonDataSetTableAdapters.PersonTableAdapter();
PersonDataSet.PersonDataTable personDataTable = personTableAdapter.GetData();
List <PersonDataSet.PersonRow> persons = new List <PersonDataSet.PersonRow> ();
foreach (PersonDataSet.PersonRow personRow in personDataTable.Rows)
{
persons.Add(personRow);
}
var employees = persons.Where(person = > person.PersonType == "EM");
```

查询部分好多了；你现在可以确切地理解查询在做什么。设置代码很复杂，而且你仍然在获取所有行。由于你总是返回所有行，因此不需要设置查询的复杂过程。你可以直接访问表。因此，你可以大大简化设置代码。

```
AdventureWorksDataContext context = new AdventureWorksDataContext();
var employeeLastNames = context.Persons
                   .Where(person => person.PersonType == "EM")
                   .Select(person => person.LastName);
foreach (var lastName in employeeLastNames)
{
    Console.WriteLine(lastName);
}
```

这简单多了，而且你在做什么一目了然。通过一段非常巧妙的代码，你还解决了获取所有行的问题。

在第 28 章中，我讨论过 Linq 的执行方式并不像你第一次看到时那样；Linq 表达式的定义只创建表达式，但求值被延迟了。你还看到了 `OrderBy()` 和 `ThenBy()` 操作的实现如何协同执行它们的操作。

这里使用了相同的技术，只不过在这种情况下，`Where()` 和 `Select()` 操作与 `Persons` 表协同工作，根据你编写的内容创建查询定义，并将该定义发送到你的数据库服务器。在这种情况下，它们向数据库服务器发送以下 SQL 查询：

```
select LastName
from person
where PersonType = 'EM'
```

这就是 Linq to SQL 的酷炫之处；你可以编写看起来像客户端 C# 代码的内容，并让它在数据库上高效执行。如果你更喜欢 SQL 风格的语法，你可以使用以下相同的表达式来编写：

```
var employeeLastNames =
    from person in context.Persons
    where person.PersonType == "EM"
    select person.LastName;
```

![image](img/sq.jpg) **注意**  以下所有示例都假设你已经创建了到 AdventureWorks 示例 SQL 数据库的连接，并且你已使用 Visual Studio 数据库设计器将表和其他数据库实体拖放到设计图面上。

## 连接表

连接表很简单，如下例所示：

```
var salesByPerson =
    context.Persons.Join(context.SalesPersons,
                         person => person.BusinessEntityID,
                         salesPerson => salesPerson.BusinessEntityID,
                        (person, salesPerson) => new
                        {
                            FirstName = person.FirstName,
                            SalesLastYear = salesPerson.SalesLastYear
                        } );
```

或者，你可以使用 SQL 语法来实现：

```
var salesByPerson =
    from person in context.Persons
    join salesPerson in context.SalesPersons
    on person.BusinessEntityID equals salesPerson.BusinessEntityID
    select new
    {
       FirstName = person.FirstName,
       SalesLastYear = salesPerson.SalesLastYear
    };
```

正如预期的那样，该表达式被转换为 SQL 连接语句并发送到服务器执行。

为什么用“EQUALS”？

你可能已经注意到在 SQL 语法版本中奇怪地使用了 `equals`。两个版本都将连接到 `Join()` 方法，该方法接受四个参数：要连接的表、两个用于提取连接键的 lambda 表达式，以及连接后要返回的值。该方法需要两个 lambda 表达式，因为每个表达式从不同的源提取数据（在此示例中，一个来自 `person`，一个来自 `salesPerson`）。在 Linq to Objects 的情况下，从以下表达式：

`person.BusinessEntityID == salesPerson.BusinessEntityID`

转换为两个 lambda 表达式需要大量的开销，因此决定改用“equals”。

## 工作原理

在第 28 章中，涵盖了 Linq to Objects，你看到 Linq 会延迟值的生成，直到被请求时才生成。你还看到 `OrderBy()` 和 `ThenBy()` 操作协同执行单个操作。

Linq to SQL 使用了类似的技术，但更进一步；它不仅实现了延迟执行，还实现了在别处执行整个表达式。以下是前面的示例：

```csharp
var employeeLastNames = context.Persons
                   .Where(person => person.PersonType == "EM")
                   .Select(person => person.LastName);
```

从根开始，`Persons` 属性的类型是 `Table<Person>`，它实现了 `IQueryable<Person>` 接口。正如 `IEnumerable<T>` 是 Linq to Objects 使用的主要接口一样，`IQueryable<T>` 是 Linq to SQL 使用的主要接口。`IQueryable<T>` 定义了三个成员。

*   一个 `ExpressionTree`，定义了要执行的操作
*   一个 `ElementType`，定义了表达式返回的元素类型
*   一个 `Provider`，定义了查询提供程序，即系统中负责创建和执行查询的部分

逐步分析这个简单查询，操作如下：

1.  `Context.Persons` 公开了 `IQueryable<Person>`。
2.  `Queryable.Where()` 扩展方法接受步骤 1 中的可查询对象和一个 `Expression`，并同样公开 `IQueryable<Person>`。
3.  `Queryable.Select()` 扩展方法接受来自 `Where()` 方法的可查询对象和一个 `Expression`，并公开 `IQueryable<string>`。
4.  `IQueryable<string>` 实例被赋值给 `employeeLastNames` 变量。

这与 Linq to Objects 的方法略有不同；在这种情况下，`Where()` 和 `Select()` 方法接受这种新的 `Expression` 类型。语句中的 `Where` 部分，如下所示：

```csharp
.Where(person => person.PersonType == "EM")
```

大致被翻译为以下内容：³

```csharp
ParameterExpression parameterExpression1 =
       Expression.Parameter(typeof(Person), "person");
var binaryExpression = Expression.Equal(
    Expression.Property(parameterExpression1, Person.get_PersonType),
    Expression.Constant("EM", typeof(string)))
```

生成的 `binaryExpression` 对 `person.PersonType == "EM"` 表达式进行了编码，然后该表达式被传递给能够将其转换为适当形式的人。

## LINQ TO OBJECTS 与 LINQ TO SQL 对比

当 C# 编译器遇到如下表达式时：

`person.PersonType == "EM"`

它分两步处理。第一步（解析阶段），它获取表达式并将其转换为表达式树。一旦验证程序正确无误，它就会将表达式树转换为实际实现该表达式的 .NET IL 代码（在本例中是一个比较操作）。

在 Linq to SQL 场景中，仅执行流程的前半部分，因此得到的结果是语法树。然后，这个语法树可以传递给其他能够实现该表达式的组件；在 Linq to SQL 场景中，它会被转换为 SQL 查询，而不是 .NET IL。

由于表达式树是一种通用表示形式，它可以在 SQL 之外的其他场景中使用；存在针对 Excel、SharePoint 甚至 REST 接口（如亚马逊的图书搜索）的 Linq 提供程序。

# 修改数据

Linq 支持所有常见的 CRUD（创建/读取/更新/删除）数据库操作。以下是一个执行插入操作的示例：

```csharp
public static void Insert()
{
    AdventureWorksDataContext context = new AdventureWorksDataContext();
    Currency currency = new Currency();
    currency.CurrencyCode = "PNT";
    currency.Name = "Peanuts";
    currency.ModifiedDate = DateTime.Now;
    context.Currencies.InsertOnSubmit(currency);
    context.SubmitChanges();
}
```

所有在单个上下文上修改数据的操作都是延迟执行的；你所做的更改会保存在上下文中，直到你通过调用 `SubmitChanges()` 一次性提交它们。毫不意外，如果你忘记设置一个必需的值，当调用 `SubmitChanges()` 时会抛出一个异常。

![image](img/sq.jpg)
**注意** 这里一个显而易见的问题是：“`SubmitChanges()` 执行的所有更改是否都包装在一个事务中？”答案是：“是的，确实如此。”如果你想扩展事务的范围以包含更多操作，可以将所有操作放在一个 `TransactionScope` 内，而 `Submit` 操作将使用该事务范围。

更新对象甚至比插入对象更简单。

```csharp
public static void Update()
{
    AdventureWorksDataContext context = new AdventureWorksDataContext();
    var peanuts = context.Currencies
                   .Where(currency => currency.CurrencyCode == "PNT")
                   .Single();
    peanuts.Name = "Roasted Peanuts";
    context.SubmitChanges();
}
```

在这种情况下，你所要做的就是修改 `Name` 属性的值；属性设置器足够智能，能够记住所做的更改，然后在调用 `SubmitChanges()` 时执行它。

最后，来看删除操作。

```csharp
public static void Delete()
{
    AdventureWorksDataContext context = new AdventureWorksDataContext();
    var peanuts = context.Currencies
                   .Where(currency => currency.CurrencyCode == "PNT")
                   .Single();
    context.Currencies.DeleteOnSubmit(peanuts);
    context.SubmitChanges();
}
```

# 存储过程

执行数据库操作主要有两种方法。第一种是将数据库视为一个可以执行 SQL 语句的黑盒，并将所有关于操作的细节保留在客户端程序中。第二种是使用存储过程在数据库中实现底层数据库操作，并向客户端程序提供一个抽象化的视图。⁴

支持和反对每种方法的论点足以写满一本相当厚的书。⁵ 一般来说，存储过程往往用于较大的“企业级”系统，而直接 SQL 访问则用于较小的方案，但这并非普遍真理。有些系统最初使用直接访问，一旦弄清楚需要哪些操作，就会迁移到存储过程。

Linq to SQL 的优势之一在于，你只需用 C# 代码编写查询，系统会负责弄清楚如何执行这些查询并将数据返回给你。如果需要修改，你只需更改代码、重新编译，就万事大吉了。

如果你在数据库端使用存储过程，则不具备同样的灵活性，但你仍然可以使用 Linq to SQL 与它们通信。

```csharp
public static void OutputManagerEmployees(int managerId)
{
    AdventureWorksDataContext context = new AdventureWorksDataContext();
    var employees = context.uspGetManagerEmployees(managerId);
    foreach (var employee in employees)
    {
        Console.WriteLine(employee.FirstName);
    }
}
```

`uspGetManagerEmployees` 存储过程与添加表的方式相同（即通过拖放）被添加到数据库设计器中，并且设计器很好地包装了该存储过程，使其可以直接从上下文中调用。这当然很方便，我甚至可以对结果进行一些处理。

```csharp
public static void OutputManagerEmployeesAndFilter(int managerId)
{
    AdventureWorksDataContext context = new AdventureWorksDataContext();
    var mark = context.uspGetManagerEmployees(managerId)
                .Where(emp => emp.FirstName == "Mark")
                .First();
    Console.WriteLine(mark.LastName);
}
```

此方法输出经理手下名为 Mark 的第一个员工的姓氏。它是如何工作的？这是好代码吗？

嗯，`uspGetManagerEmployees()` 的返回类型不是 `IQueryable`，而是 `ISingleResult`，它实现了 `IEnumerable`。它*不是*一个 Linq to SQL 表达式，而是一个返回结果序列的简单方法，然后你使用 Linq to Objects 的 `Where()` 表达式对其进行过滤。

这使得它成为糟糕的代码；你从数据库中抓取了一堆员工，将它们传输到程序中，然后只选择一个。

![image](img/sq.jpg) **注意**  这是使用存储过程的缺点之一；很容易在存储过程的结果上添加一个 Linq to Objects 表达式，而实际发生的事情并不明显。

## Linq to Entities

如果你需要执行更复杂的数据库操作，例如连接表，请考虑使用 Linq to Entities 而不是 Linq to SQL。关于 Linq to Entities 的详细文档可以在 MSDN 上找到。

---
¹ 例如《Pro Linq》（Apress，2010 年）。
² 这可能相当令人困惑；你可能有一个属性有时因为其中没有数据而为 null，有时因为查询没有为其获取任何数据而为 null。祝你好运能搞清楚这一点。
³ 我简化了其中一部分以便于理解。
⁴ 好吧，还有第三种情况，客户端与另一个抽象层通信，即一个暴露特定操作的服务器层。服务器层可以通过直接与数据库通信或通过存储过程来实现。
⁵ 随后会有一整天的研讨会、一系列不断升级的博客文章以及无数愤怒的论坛帖子。说真的。

# 第 31 章 其他语言细节

![image](img/frontdot.jpg)

本章涉及一些关于该语言的杂项细节，包括如何使用 `Main()` 函数、预处理器如何工作以及如何编写字面值。

## Main 函数

`Main()` 函数最简单的版本应该已经在前面的章节中熟悉了。

```csharp
using System;

class Test
{
    public static void Main()
    {
        Console.WriteLine("Hello, Universe!");
    }
}
```

### 返回 Int 状态

有时从 `Main()` 函数返回一个状态可能很有用，特别是当程序被以编程方式调用时，因为返回状态可用于确定应用程序是否成功执行。这是通过将 `Main()` 的返回类型声明为整数来实现的。

```csharp
using System;

class Test
{
    public static int Main()
    {
        Console.WriteLine("Hello, Universe!");
        return(0);
    }
}
```

### 命令行参数

应用程序的命令行参数可以通过声明一个带有 `string` 数组参数的 `Main()` 方法来访问。随后可以通过索引该数组来处理这些参数。¹

```csharp
using System;

class Test
{
    public static void Main(string[] args)
    {
        foreach (string arg in args)
        {
            Console.WriteLine("Arg: {0}", arg);
        }
    }
}
```

## 多个 Main 方法

有时为了测试目的，在一个类中包含一个用于测试该类以确保其行为正确的 `static` 函数是很有用的。在 C# 中，这个 `static` 测试函数可以写成 `Main()` 方法，这使得自动化此类测试变得容易。

如果在编译过程中遇到单个 `main()` 方法，C# 编译器将使用它。如果存在多个 `main()` 方法，则可以在命令行中使用 `/main:<classname>` 选项来指定包含所需 `Main()` 方法的类。

```csharp
// error
using System;

class Complex
{
    static int Main()
    {
        // test code here
        Console.WriteLine("Console: Passed");
        return(0);
    }
}

class Test
{
    public static void Main(string[] args)
    {
        foreach (string arg in args)
        {
            Console.WriteLine(arg);
        }
    }
}
```

# C# 预处理器

## 编译选项与 Main 方法

使用 `/main:Complex` 编译此文件将使用 `Main()` 的测试版本，而使用 `/main:Test` 编译将使用真实版本。如果不使用任何选项进行编译，则会导致错误。

在 `Complex` 类型中声明的 `Main()` 并未声明为 `public`。实际上，并不要求 `Main()` 必须是公共的，将其保持为私有在此类情况下很有用，因为测试函数不应对该类的用户可见。

## 预处理器概述

关于 C# 预处理器，最重要的一点是它并不存在。C/C++ 处理器中的功能要么完全缺失，要么以有限的形式存在。在“缺失”类别中包括包含文件以及使用 `#define` 进行文本替换的能力。`#ifdef` 及相关指令以略微修改的形式存在，可用于控制代码的编译。

去掉 `#define` 的宏版本（例如 `#define MYINT int`）可以让程序员更清晰地理解程序的意图。一个不熟悉的名称必定来自某个命名空间，无需在包含文件中搜索。C# 代码的含义就是它字面表达的意思。²

去掉宏预处理和 `#include` 还简化了编译结构并加快了编译速度，并且无需创建单独的头文件并使其与实现文件保持同步。

当编译 C# 源文件时，各个文件的编译顺序并不重要，这相当于它们都在一个大文件中。无需前向声明或担心 `#include` 的顺序。

## 预处理指令

支持的预处理指令包括表 31-1 中所示的那些。

**表 31-1. C# 预处理指令**

| 指令 | 描述 |
| --- | --- |
| `#define 标识符` | 定义一个标识符。注意，不能为其设置值；它只能被定义。标识符也可以通过命令行定义。 |
| `#undef 标识符` | 取消定义一个标识符。 |
| `#if 表达式` | 如果表达式为真，则编译此部分中的代码。 |
| `#elif 表达式` | `Else-if` 结构。如果前一个指令未被采用且表达式为真，则编译此部分中的代码。 |
| `#else` | 如果前一个指令未被采用，则编译此部分中的代码。 |
| `#endif` | 标记一个部分的结束。 |

以下是一个如何使用它们的示例：

```csharp
#define DEBUGLOG
using System;
class Test
{
    public static void Main()
    {
       #if DEBUGLOG
       Console.WriteLine("In Main – Debug Enabled");
       #else
       Console.WriteLine("In Main – No Debug");
       #endif
    }
}
```

`#define` 和 `#undef` 必须位于文件中任何“实际代码”之前，否则会发生错误。前面的示例不能写成如下形式：

```csharp
// error
using System;
class Test
{
    #define DEBUGLOG
    public static void Main()
    {
       #if DEBUGLOG
       Console.WriteLine("In Main – Debug Enabled");
       #else
       Console.WriteLine("In Main – No Debug");
       #endif
    }
}
```

C# 还支持 `Conditional` 属性，用于基于预处理器标识符控制函数调用；更多信息请参见第 39 章。

## 预处理器表达式

表 31-2 中所示的运算符可用于预处理器表达式。

**表 31-2. C# 预处理器表达式**

| 运算符 | 描述 |
| --- | --- |
| `! ex` | 如果 `ex` 为假，则表达式为真 |
| `ex == value` | 如果 `ex` 等于 `value`，则表达式为真 |
| `ex != value` | 如果 `ex` 不等于 `value`，则表达式为真 |
| `ex1 && ex2` | 如果 `ex1` 和 `ex2` 都为真，则表达式为真 |
| `ex1 \|\| ex2` | 如果 `ex1` 或 `ex2` 为真，则表达式为真 |

可以使用括号对表达式进行分组。

```csharp
#if !(DEBUGLOG && (TESTLOG || USERLOG))
```

如果定义了 `TESTLOG` 或 `USERLOG` 并且定义了 `DEBUGLOG`，则括号内的表达式为真，然后被 `!` 取反。

## 内联警告控制

C# 编译器提供了使用 `/nowarn` 开关来抑制编译器警告的功能。在命令行中抑制的警告将对所有文件禁用，但在某些情况下，可能希望禁用单个警告实例。例如，如果程序使用了已标记为过时的方法：

```csharp
class Program
{
    static void Main(string[] args)
    {
       ObsoleteMethod();
    }

    [Obsolete]
    static void ObsoleteMethod()
    {
    }
}
```

该程序将生成一条警告消息：

```
'Program.ObsoleteMethod()' is obsolete
```

在这种情况下，禁用该警告消息可能很有用，因为预期警告的存在可能会隐藏其他警告。³ 这可以通过向程序添加 `#pragma warning disable` 指令来实现。

```csharp
class Program
{
    static void Main(string[] args)
    {
#pragma warning disable 612
       ObsoleteMethod();
#pragma warning restore 612
    }

    [Obsolete]
    static void ObsoleteMethod()
    {
    }
}
```

`disable` 指令关闭警告，然后 `restore` 指令重新打开它。可以通过用逗号分隔警告编号来禁用多个警告。

**注意**：如果您使用的是 Visual Studio，警告编号不会出现在错误窗口中，因此警告的编号并不明显。如果您选择“视图” ➤ “输出”，将显示输出窗口，其中将包含警告的完整文本，包括警告编号。

## 其他预处理器功能

除了 `#if` 和 `#define` 功能之外，还有一些其他可用的预处理器功能。

### #warning 和 #error

`#warning` 和 `#error` 允许在编译过程中报告警告或错误。当编译器到达该行时，`#warning` 或 `#error` 之后的所有文本都将被输出。

对于一段代码，您可以执行以下操作：

```csharp
#warning Check algorithm with John
```

这将在编译该行时输出字符串“Check algorithm with John”。

### #line

`#line` 指令提供了两种不同的功能。

首先，它可以用于指定当编译器遇到警告或错误时报告的行号和/或源文件名。这在用户编写的代码与自动生成的代码混合时非常有用；通过指定用户编写代码的行号和文件名，用户将在其代码中看到错误，而不是在合并后的文件中。可以仅指定行号，也可以同时指定行号和文件名。

```csharp
#line 255
#line 300 "UserCode.cs"
```

可以使用以下方式将行号和文件名重置为默认行为：

```csharp
#line default
```

其次，`#line` 还可用于对调试器单步执行隐藏数据。

```csharp
#line hidden
```

调试器随后将跳过所有后续行，直到遇到另一个 `#line` 指令。⁴ 如果代码是机器生成的，这也非常有用。

### #region

`#region` 和 `#endregion` 指令用于将代码分组到命名区域中，这些区域可以在编辑器内折叠或展开。例如，如果一个类实现了 `IXmlSerializable` 接口，将实现方法分组到一个区域中会很有用。

```csharp
class Employee: IXmlSerializable
{
    public string Name { get; set; }
    public Decimal Age { get; set; }
    public Employee(String name, Decimal age)
    {
       Name = name;
       Age = age;
    }

    #region IXmlSerializable
    // IXmlSerializable 方法放在这里...
    #endregion
}
```

```
# 区域滥用

在 C# 代码中，区域被以多种不同方式使用。在早期版本的 C#（引入分部类之前）中，它们被用来隐藏机器生成的代码，这是一件好事。将一组接口方法分组在一起也是一件好事。在其他情况下，区域被用来将属性组织到一个部分，方法组织到另一个部分，构造函数组织到第三个部分。我发现这种用法会使类更难阅读，因为通常需要同时查看这些不同区域中的项目。如果你发现自己想以这种方式使用区域，通常表明你的类变得太大，应该拆分成更小的类。

然后可以折叠此区域，以便在查看类型的其他成员时不会干扰视线。

# 词法细节

语言的词法细节处理在单个字符级别上重要的内容：如何编写数值常量、标识符以及语言的其他底层实体。

## 标识符

标识符是用于某些程序元素（如变量或函数）的名称。

当使用用其他语言编写的代码时，某些名称可能是 C# 关键字。要编写这样的名称，可以在名称前放置一个“at”字符（`@`），这仅向 C# 指示该名称不是关键字，而是标识符。

标识符必须以字母或下划线作为第一个字符，标识符的其余部分也可以包含数字字符。⁵ 可以使用 `\udddd` 指定 Unicode 字符，其中 `dddd` 指定 Unicode 字符的十六进制值。

类似地，使用 `@` 将关键字用作标识符。

```csharp
class Test
{
    public void @checked()
    {
    }
}
```

此类声明了一个名为 `checked` 的成员函数。不建议使用此功能使标识符与内置标识符相同，因为它可能会造成混淆。

## 关键字

关键字是保留字，不能用作标识符。C# 中的关键字如表 31-3 所示。

**表 31-3. C# 关键字**

![image](img/Table31-03.jpg)

C# 还定义了上下文关键字。上下文关键字可以用作变量、类或属性名称，但当它在特定上下文中使用时，它会变成关键字。`partial` 上下文关键字用于指定分部类，`where` 用于定义泛型约束，`yield` 用于实现迭代器，`value` 用于在 set 属性块中访问传入的值。表 31-4 列出了上下文关键字。

**表 31-4. C# 上下文关键字**

![image](img/Table31-04.jpg)

## 字面量

字面量是为变量编写值的方式。

### 布尔型

有两个布尔字面量：`true` 和 `false`。

### 整型

整数字面量只需编写数值即可。小到足以放入 `int` 数据类型⁶ 的整数字面量被视为 `int`；如果它们太大而无法放入 `int`，则它们将被创建为能够容纳该字面量的最小类型，即 `uint`、`long` 或 `ulong`。

以下是一些整数字面量示例：

```csharp
-15
```

整数字面量也可以使用十六进制格式编写，方法是在常量前放置 `0x`。

```csharp
0xFFFF
0x12AB
```

### 实型

实数字面量用于 `float`、`double` 和 `decimal` 类型。浮点字面量后面带有 `f` 或 `F`；双精度字面量后面带有 `d` 或 `D`，并且当未指定任何内容时是默认类型；`decimal` 字面量后面带有 `m` 或 `M`。

可以通过在实数字面量后附加 `e` 和指数来使用指数表示法。

以下是一些示例：

```csharp
1.345                   // double 常量
-8.99e12F               // float 常量
15.66m                  // decimal 常量
```

### 字符型

字符字面量是用单引号括起来的单个字符，例如 `x`。表 31-5 显示了支持的转义序列。

**表 31-5. 字符转义序列**

| 转义序列 | 描述 |
| --- | --- |
| `\'` | 单引号。 |
| `\"` | 双引号。如果双引号是字符字面量的一部分，则无需转义。 |
| `\\` | 反斜杠。 |
| `\0` | 空字符。 |
| `\a` | 警报。 |
| `\b` | 退格。 |
| `\f` | 换页。 |
| `\n` | 换行。 |
| `\r` | 回车。 |
| `\t` | 水平制表符。 |
| `\v` | 垂直制表符。 |
| `\xdddd` | 字符 `dddd`，其中 `d` 是十六进制数字。 |
| `\udddd` | Unicode 字符 dddd，其中 `d` 是十六进制数字。 |
| `\Udddddddd` | Unicode 字符 dddddddd，其中 `d` 是十六进制数字。 |

### 字符串型

字符串字面量被编写为用双引号括起来的字符序列，例如 `"Hello"`。字符串中支持所有字符转义序列。

字符串不能跨越多行，但可以通过连接它们来实现相同的效果。

```csharp
string s = "What is your favorite color?" +
           "Blue. No, Red. ";
```

编译此代码时，将创建一个由两个字符串连接而成的单个字符串常量。

### 逐字字符串

逐字字符串允许更简单地指定某些字符串。

如果字符串包含反斜杠字符（例如文件名），则可以使用逐字字符串来关闭对转义序列的支持。无需编写如下内容：

```csharp
string s = "c:\\Program Files\\Microsoft Office\\Office";
```

可以编写以下内容：

```csharp
string s = @"c:\Program Files\Microsoft Office\Office";
```

如果代码是由程序生成的，并且无法约束字符串的内容，则逐字字符串语法也很有用。所有字符都可以在此类字符串中表示，尽管任何出现的双引号字符都必须加倍。

```csharp
string s = @"She said, ""Hello""";
```

此外，使用逐字字符串语法编写的字符串可以跨越多行，并且任何空白字符（空格、制表符和换行符）都将被保留。

```csharp
using System;

class Test
{
    public static void Main()
    {
       string s = @"
       C: 你好，小姐？
       O: 你叫谁'小姐'？
       C: 抱歉，我感冒了。我想投诉。";
       Console.WriteLine(s);
    }
}
```

## 注释

C# 中的注释，单行注释用双斜杠表示，多行注释用 `/*` 和 `*/` 分别表示开始和结束。

```csharp
// 这是单行注释
/*
 * 这里是多行注释
 */
```

C# 还支持一种特殊类型的注释，用于将文档与代码关联起来；这些注释在第 38 章中进行了描述。

# 扩展内部可访问性

C# 的可访问性选项（`public`、`protected`、`internal` 和 `private`）通常提供了足够的灵活性，允许其他类访问某个类的成员。但在两种情况下，所提供的可访问性是不够的。

*   如果一个类很大且很少使用，那么概念上属于同一命名空间的一组类可能会被拆分到两个程序集中。
*   正在针对某个类编写测试，而开发者希望将该类的方法保持为 `internal`。

C# 提供了一种修改指定可访问性的方法。可以使用 `InternalsVisibleTo` 属性来指定，在建立可访问性时，将另一个程序集中的类视为与当前程序集处于同一程序集中。该属性的声明如下：

```csharp
[assembly: InternalsVisibleTo("ParserUnitTest")]
internal class Parser
{
    internal void Parse(string input);
}
```

现在，`ParserUnitTest` 程序集中的类被允许调用 `Parser.Parse()`。如果其中一个程序集已签名，则两个程序集都必须签名，并且该程序集的公钥必须列在属性中。

```csharp
[assembly: InternalsVisibleTo(
    "ParserUnitTest, PublicKey=<ParserUnitTest 的公钥>")]
```

# 第 32 章

## 与 .NET Framework 交朋友

前面章节中的信息足以编写能在 .NET 运行时中运行的对象，但这些对象在集合中使用或进行调试时，可能无法按预期工作。本章详细介绍了几种改善这种情况的方法。

¹ .NET 中没有命令行解析器，但有许多可用的免费库。

² 在 C++ 中，如果你愿意，可以将 `true` 定义为 `0`，将 `false` 定义为 `1`。

³ 使用 `/warnaserror` 编译器选项是个好主意，它不允许你忽略任何警告。在这种情况下，你可能需要禁用某些警告。

⁴ 没有 `#line show` 可以直接关闭 `hidden`，因此你只能使用 `#line default` 或设置特定的行号或文件名。

⁵ 实际上，这比描述的复杂得多，因为 C# 支持 Unicode。简而言之，字母可以是任何 Unicode 字母字符，除了下划线（`_`）之外的其他字符也可以用于组合。完整描述请参见在线 C# 语言参考。

⁶ 请参见第 3 章中的“基本数据类型”部分。

![image](img/frontdot.jpg)

### `ToString()`

重写 `object` 类中定义的 `ToString()` 函数，可以很好地表示对象中的值。如果不这样做，`object.ToString()` 将仅返回类的名称，这会使调试更加困难。

以下是默认行为的一个示例：

```csharp
using System;

public class Employee
{
    public Employee(int id, string name)
    {
       m_id = id;
       m_name = name;
    }

    int m_id;
    string m_name;
}

class Test
{
    public static void Main()
    {
       Employee herb = new Employee(555, "Herb");
       Console.WriteLine("Employee: {0}", herb);
    }
}
```

上述代码将产生以下结果：

```
Employee: Employee
```

通过重写 `ToString()`，表示形式可以更加有用。

```csharp
using System;

public class Employee
{
    public Employee(int id, string name)
    {
       m_id = id;
       m_name = name;
    }

    public override string ToString()
    {
       return(String.Format("{0}({1})", m_name, m_id));
    }

    int m_id;
    string m_name;
}

class Test
{
    public static void Main()
    {
       Employee herb = new Employee(555, "Herb");
       Console.WriteLine("Employee: {0}", herb);
    }
}
```

这将产生更好的结果：

```
Employee: Herb(555)
```

当 `Console.WriteLine()` 需要将对象转换为字符串表示形式时，它会调用 `ToString()` 虚函数，该函数将转发到对象的特定实现。如果需要更精细地控制格式，例如实现具有不同格式的浮点数类，则可以重写 `IFormattable` 接口。`IFormattable` 在第 38 章的“自定义对象格式化”部分中进行了介绍。

### 对象相等性

某些类具有强烈的相等性概念；例如，`Employee` 类可能有一个与之关联的唯一标识符。此类应公开该概念，以便其他类可以使用它来检查相等性。在 C# 中，有几种不同的方式可以定义对象相等性。

*   通过重写 `Equals(object obj)`
*   通过重载 `==` 和 `!=` 运算符
*   通过实现 `IEquatable<T>.Equals(T other)`

前两种方式在 C# 的所有版本中都存在。不幸的是，第一种方式的参数类型为 `object`；这意味着使用值类型调用 `Equals()` 会导致不必要的装箱和拆箱操作。它还允许你编写如下有趣的代码：

```csharp
bool result = 13.Equals("aardvark");
```

重载的运算符（`==` 和 `!=`）是强类型的，因此不会遇到同样的问题。随着泛型的引入，强类型的 `IEquatable<T>` 接口也被引入，并且原始版本的 `Equals()` 仅在参数类型为 `object` 时才会被调用。

所有这些实现保持一致非常重要。以下是一个扩展 `Employee` 的示例：

```csharp
public class Employee: IEquatable<Employee>
{
    public Employee(int id, string name)
    {
       m_id = id;
       m_name = name;
    }

    public bool Equals(Employee other)
    {
       return this == other;
    }

    public override bool Equals(object obj)
    {
       return Equals((Employee)obj);
    }

    public static bool operator ==(Employee emp1, Employee emp2)
    {
       if (emp1.m_id != emp2.m_id)
       {
            return false;
       }
       else if (emp1.m_name != emp2.m_name)
       {
            return false;
       }
       return true;
    }

    public static bool operator !=(Employee emp1, Employee emp2)
    {
       return !(emp1 == emp2);
    }

    int m_id;
    string m_name;
}

class Test
{
    public static void Main()
    {
       Employee herb = new Employee(555, "Herb");
       Employee herbClone = new Employee(555, "Herb");
       Employee andy = new Employee(123, "Andy");
       Console.WriteLine("Equal: {0}", herb.Equals(herbClone));
       Console.WriteLine("Equal: {0}", herb == herbClone);
       Console.WriteLine("Equal: {0}", herb == andy);
    }
}
```

这将产生以下输出：

```
Equal: True
Equal: True
Equal: False
```

# System.Array 与集合类

## 设计指南

任何重写了 `Equals()` 的类也应重写 `GetHashCode()`。事实上，如果你忘记这样做，C# 编译器会报错。报错的原因是，它可以防止该类在 `Dictionary` 或 `Hashtable` 中使用时出现奇怪且难以调试的行为。

这些类依赖于一个事实：所有相等的实例都具有相同的哈希值。然而，`GetHashCode()` 的默认实现会返回一个基于每个实例唯⼀的值。如果这个实现没有被重写，就很容易将对象放入哈希表，但无法再检索到它们。

### 值类型指南

`System.ValueType` 类包含一个适用于所有值类型的 `Equals()` 版本，但这个版本的 `Equals()` 通过反射工作，因此速度很慢。因此，建议为所有值类型重写 `Equals()`。⁴

### 引用类型指南

对于大多数引用类型，用户会期望 `==` 表示引用比较，在这种情况下，即使对象实现了 `Equals()`，也不应重载 `==`。

如果类型具有值语义（例如 `String` 或 `BigNum`），则应重写 `operator==()` 和 `Equals()`。如果一个类重载了 `+` 或 `−`，这很好地表明它也应该重写 `==` 和 `Equals()`。

## 使用数组和 .NET Framework 集合可以执行许多有用的操作。本章详细介绍了如何执行这些操作，以及需要哪些接口和函数来启用特定功能。

### 排序与搜索

.NET Framework 集合类为排序和搜索提供了一些有用的支持，内置了用于排序和二分搜索的函数。`Array` 类提供了相同的功能，但以静态函数而非成员函数的形式提供。

对整数数组进行排序非常简单，如下所示：

```csharp
using System;
class Test
{
    public static void Main()
    {
       int[] arr = {5, 1, 10, 33, 100, 4};
       Array.Sort(arr);
    }
}
```

## 哈希与 GetHashCode()

.NET Framework 包含两个相关的类：泛型之前的 `HashTable` 类和 `Dictionary<T>` 类，它们对于通过键快速查找对象非常有用。它们通过使用哈希函数来工作，该函数为类的特定实例生成一个整数“键”。这个键是实例内容的压缩版本。虽然不同的实例可能具有相同的哈希码，但这种情况很少发生。

哈希表利用这个键来大幅减少在对象集合中查找特定对象时必须搜索的对象数量。它首先获取对象的哈希值，这将排除所有具有不同哈希码的对象，只留下具有相同哈希码的对象进行搜索。由于具有该哈希码的实例数量很少，因此搜索可以快得多。

这就是基本思想。如需更详细的解释，请参考一本优秀的数据结构和算法书籍。² 哈希是一种极其有用的构造。

在用户编写的类中应重写 `GetHashCode()` 函数，因为 `GetHashCode()` 返回的值必须与 `Equals()` 返回的值相关。通过 `Equals()` 判定为相同的两个对象必须始终返回相同的哈希码。

`GetHashCode()` 的默认实现并非如此，因此必须重写它才能正常工作。如果不重写，哈希码将仅对同一对象实例相同，而对相等但非同一实例的对象进行搜索将会失败。因此，对于所有重写相等性判断的对象来说，重写 `GetHashCode()` 非常重要。

这里我扩展了示例以支持 `GetHashCode()`：

```csharp
public class Employee: IEquatable<Employee>
{
    public Employee(int id, string name)
    {
       m_id = id;
       m_name = name;
    }
    public bool Equals(Employee other)
    {
       return this == other;
    }
    public override bool Equals(object obj)
    {
       return Equals((Employee)obj);
    }
    public override int GetHashCode()
    {
       return m_id.GetHashCode();
    }
    public static bool operator ==(Employee emp1, Employee emp2)
    {
       if (emp1.m_id != emp2.m_id)
       {
            return false;
       }
       else if (emp1.m_name != emp2.m_name)
       {
            return false;
       }
       return true;
    }
    public static bool operator !=(Employee emp1, Employee emp2)
    {
       return !(emp1 == emp2);
    }
    int m_id;
    string m_name;
}
class Test
{
    public static void Main()
    {
       Employee herb = new Employee(555, "Herb");
       Employee george = new Employee(123, "George");
       Employee frank = new Employee(111, "Frank");
       Dictionary<Employee, string> employees =
                   new Dictionary<Employee, string>();
       employees.Add(herb, "414 Evergreen Terrace");
       employees.Add(george, "2335 Elm Street");
       employees.Add(frank, "18 Pine Bluff Road");
       Employee herbClone = new Employee(555, "Herb");
       string address = employees[herbClone];
       Console.WriteLine("{0} lives at {1}", herbClone, address);
    }
}
```

代码输出如下：

```
Herb(555) lives at 414 Evergreen Terrace
```

在 `Employee` 类中，`id` 成员是唯一的，因此它被用于哈希码。在 `Main()` 函数中，创建了几个员工对象，然后将它们用作键值来存储员工的地址。

如果没有单一的唯⼀字段，则应根据函数中包含的值创建哈希码。如果员工类没有唯⼀标识符，但有姓名和地址字段，则哈希函数可以使用这些字段。以下展示了一个可用的哈希函数：³

```csharp
public class Employee
{
    public Employee(string name, string address)
    {
       m_name = name;
       m_address = address;
    }
    public override int GetHashCode()
    {
       return m_name.GetHashCode() ^ m_address.GetHashCode();
    }
    string m_name;
    string m_address;
}
```

这个 `GetHashCode()` 的实现简单地将各元素的哈希码进行 `XOR` 运算并返回结果。

---

¹ 这有两个原因。第一，如果用户使用了 `==`，他们可以期望 `!=` 也能正常工作。另一个原因是为了支持可为空类型，对于这些类型，`a == b` 并*不*意味着 `!(a != b)`。

² 我一直很喜欢 Robert Sedgewick 的《算法》。

³ 这绝不是唯一可用的哈希函数，甚至也不是一个特别好的函数。任何优秀的算法书籍都会提供关于构建良好哈希函数的更多信息。

⁴ 这在概念上是合理的，因为具有值概念的类型通常也具有相等性的概念。

# 排序实例列表

```csharp
foreach (int v in arr)
{
    Console.WriteLine("Element: {0}", v);
}
```

上述代码给出以下输出：

```

```

这对于内置类型非常方便，但不适用于类或结构体，因为排序例程不知道如何对它们进行排序。

## 指定排序顺序

能够对实例列表进行排序是很有用的。要做到这一点，需要该类型定义 `IComparable<T>` 接口。在此例中，我使用的是泛型 `List<T>` 集合类：

```csharp
public class Employee : IComparable<Employee>
{
    public Employee(string name, int id)
    {
       m_name = name;
       m_id = id;
    }

    int IComparable<Employee>.CompareTo(Employee emp2)
    {
       if (m_id > emp2.m_id)
       {
            return 1;
       }
       else if (m_id < emp2.m_id)
       {
            return −1;
       }
       else
       {
            return 0;
       }
    }

    public override string ToString()
    {
       return String.Format("{0}:{1}", m_name, m_id);
    }

    string m_name;
    int m_id;
}

class Test
{
    public static void Main()
    {
       List<Employee> employees = new List<Employee>();
       employees.Add(new Employee("George", 1));
       employees.Add(new Employee("Fred", 2));
       employees.Add(new Employee("Tom", 4));
       employees.Add(new Employee("Bob", 3));
       employees.Sort();

       foreach (Employee employee in employees)
       {
            Console.WriteLine("Employee: {0}", employee);
       }

       // 在列表中查找员工 ID 为 2 的员工；
       Employee employeeToFind = new Employee(null, 2);
       int index = employees.BinarySearch(employeeToFind);
       if (index != −1)
       {
            Console.WriteLine("Found: {0}", employees[index]);
       }
    }
}
```

该程序输出如下：

```
Employee: George:1
Employee: Fred:2
Employee: Bob:3
Employee: Tom:4
Found: Fred:2
```

此示例使用 `BinarySearch()` 方法在列表中查找员工。要使此方法正常工作，数组必须已排序，否则结果将不正确。

使用 `IComparable<T>` 只能定义一种排序方式；你可以选择员工 ID 或姓名，但无法让用户选择他们偏好的排序顺序。

## 多种排序顺序

也可以为单个类定义多种排序顺序。每种排序顺序通过 `IComparer` 接口表达，并将相应的接口传递给排序或搜索函数。

然而，`IComparer` 接口不能在 `Employee` 上实现，因为每个类只能实现一次接口，这仅允许一种排序顺序。¹ 每种排序顺序需要一个单独的类，该类实现 `IComparer`。这个类将非常简单，因为它只需实现 `Compare()` 函数。

```csharp
class SortEmployeeByName : IComparer<Employee>
{
    public int Compare(Employee emp1, Employee emp2)
    {
       return String.Compare(emp1.Name, emp2.Name);
    }
}
```

`Compare()` 成员接受两个对象作为参数，并使用 `string` 内置的 `Compare()` 函数进行比较。

然后使用以下代码执行排序：

```csharp
employees.Sort(new SortEmployeeByName());
```

## 临时排序顺序

如果某种排序顺序可能会被多次使用，那么创建一个定义该排序顺序的类是有用的。如果该排序顺序不会被共享，则可以通过创建与 `Comparison<T>` 委托匹配的 lambda 表达式来更轻松地表达。

```csharp
employees.Sort((a, b) => String.Compare(a.Name, b.Name));
```

这显然比为比较方法创建一个单独的类要简单得多。

## 重载关系运算符

如果一个类通过实现 `IComparable<T>` 来表达排序，那么通常也有必要重载其他关系运算符。与 `==` 和 `!=` 一样，其他运算符必须成对声明，其中 `<` 和 `>` 为一对，`>=` 和 `<=` 为另一对。²

```csharp
using System;

public class Employee: IComparable<Employee>
{
    public Employee(string name, int id)
    {
       m_name = name;
       m_id = id;
    }

    int IComparable<Employee>.CompareTo(Employee emp2)
    {
       if (m_id > emp2.m_id)
       {
            return 1;
       }
       else if (m_id < emp2.m_id)
       {
            return −1;
       }
       else
       {
            return 0;
       }
    }

    public static bool operator <(Employee emp1, Employee emp2)
    {
       var icomp = (IComparable<Employee>)emp1;
       return icomp.CompareTo(emp2) < 0;
    }

    public static bool operator >(Employee emp1, Employee emp2)
    {
       var icomp = (IComparable<Employee>)emp1;
       return icomp.CompareTo(emp2) > 0;
    }

    public static bool operator <=(Employee emp1, Employee emp2)
    {
       var icomp = (IComparable<Employee>)emp1;
       return icomp.CompareTo(emp2) <= 0;
    }

    public static bool operator >=(Employee emp1, Employee emp2)
    {
       var icomp = (IComparable<Employee>)emp1;
       return icomp.CompareTo(emp2) >= 0;
    }

    public override string ToString()
    {
       return m_name + ":" + m_id;
    }

    string m_name;
    int m_id;
}
```

## Test 类

```csharp
class Test
{
    public static void Main()
    {
       Employee george = new Employee("George", 1);
       Employee fred = new Employee("Fred", 2);
       Employee tom = new Employee("Tom", 4);
       Employee bob = new Employee("Bob", 3);
       Console.WriteLine("George < Fred: {0}", george < fred);
       Console.WriteLine("Tom >= Bob: {0}", tom >= bob);
    }
}
```

此示例产生以下输出：

```
George < Fred: true
Tom >= Bob: true
```

## 哈希码的高级用法

在某些情况下，可能需要为特定对象定义多个哈希码。例如，这可用于允许根据员工 ID 或员工姓名来搜索 `Employee`。这是通过实现 `IHashCodeProvider` 接口来提供替代哈希函数来实现的，并且还需要一个匹配的 `IComparer` 实现。这些新的实现被传递给 `Dictionary` 的构造函数。

```csharp
class CompareEmployeeByName : IEqualityComparer<Employee>
{
    public bool Equals(Employee emp1, Employee emp2)
    {
       return String.Compare(emp1.Name, emp2.Name) == 0;
    }

    public int GetHashCode(Employee emp1)
    {
       return emp1.Name.GetHashCode();
    }
}

class Test
{
    public static void Main()
    {
       Employee herb = new Employee("Herb", 555);
       Employee george = new Employee("George", 123);
       Employee frank = new Employee("Frank", 111);

       Dictionary<Employee, string> employeeAddresses =
            new Dictionary<Employee, string>(new CompareEmployeeByName());

       employeeAddresses.Add(herb, "414 Evergreen Terrace");
       employeeAddresses.Add(george, "2335 Elm Street");
       employeeAddresses.Add(frank, "18 Pine Bluff Road");

       Employee herbClone = new Employee("Herb", 000);
       string address = employeeAddresses[herbClone];
       Console.WriteLine("{0} lives at {1}", herbClone, address);
    }
}
```

这将生成以下内容：

```
Herb:0 lives at 414 Evergreen Terrace
```

应谨慎使用此技术。通常更简单的方法是公开一个值（例如将员工姓名作为属性），并允许将其用作哈希键。

## 同步集合

当创建集合类（例如 `Dictionary`）时，它不是线程安全的，因为向此类添加同步会带来一些开销。如果需要线程安全版本，可以使用 `System.Collections.Concurrent` 命名空间中的 `ConcurrentDictionary` 类。

有关线程和同步的更多信息，请参见第 34 章。

## 不区分大小写的集合

为了以不区分大小写的方式处理字符串，可以使用不区分大小写的比较器来创建集合。

```csharp
new Dictionary<string, string>(StringComparer.CurrentCultureIgnoreCase);
```

# 集合类

表 33-1、33-2 和 33-3 描述了.NET 基类库提供的集合类。

## 表 33-1. `System.Collections.Generic` 集合

| 类 | 描述 |
| --- | --- |
| `Dictionary<TKey, TValue>` | 键和值的集合 |
| `HashSet<T>` | 值的集合 |
| `KeyedByTypeCollection<T>` | 以类型作为键的项的集合 |
| `LinkedList<T>` | 双向链表 |
| `Queue<T>` | 先进先出的项集合 |
| `SortedDictionary<TKey, TValue>` | 按键排序的键值对集合 |
| `SortedList<T>` | 排序的键值对列表 |
| `SortedSet<T>` | 保持排序顺序的项集合 |
| `Stack<T>` | 后进先出的项集合 |
| `SynchronizedCollection<T>` | 线程安全的值集合 |
| `SynchronizedKeyedCollection<K, T>` | 按键分组的线程安全值集合 |
| `SynchronizedReadOnlyCollection<T>` | 线程安全的只读值集合 |

## 表 33-2. `System.Collections.ObjectModel` 集合

| 类 | 描述 |
| --- | --- |
| `Collection<T>` | 集合的基类 |
| `KeyedCollection<TKey, TItem>` | 值中包含键的集合的抽象基类 |
| `ObservableCollection<T>` | 在发生更改时提供通知的集合 |
| `ReadOnlyCollection<T>` | 集合的只读包装器的基类 |
| `ReadOnlyObservableCollection<T>` | 可观察集合的只读包装器 |

## 表 33-3. `System.Collections.Concurrent` 集合

| 类 | 描述 |
| --- | --- |
| `BlockingCollection<T>` | 用于构建线程安全集合的辅助类 |
| `ConcurrentBag<T>` | 线程安全的无序对象集合 |
| `ConcurrentDictionary<TKey, TValue>` | 线程安全的字典 |
| `ConcurrentQueue<T>` | 线程安全的队列类 |
| `ConcurrentStack<T>` | 线程安全的栈类 |
| `ReadOnlyObservableCollection<T>` | 只读的可观察集合 |

## 设计指南

在决定实现哪些虚函数和接口时，应考虑对象的预期用途。表 33-4 提供了相关指南。

### 表 33-4. 接口和虚方法用途

| 对象用途 | 函数或接口 |
| --- | --- |
| 通用 | `ToString()` |
| 数组或集合 | `Equals()`, `operator==()`, `operator!=()`, `GetHashCode()` |
| 排序或二分查找 | `IComparable<T>` |
| 多种排序顺序 | `IComparer<T>` |
| 多种哈希查找 | `IEqualityComparer<T>` |

¹ `IComparable` *可以*实现一种排序顺序，而`IComparer`实现另一种，但这会让用户感到非常困惑。

² 对于许多类型，`>=`和`<=`运算符可以从其他运算符推导得出，但在某些情况下，最好单独定义它们。

# 第 34 章

![image](img/frontdot.jpg)

## 线程

现代计算机操作系统允许一个程序同时拥有多个执行线程。至少，它们允许表面上看起来同时进行多项操作。¹

利用这一特性，通过允许多个操作并行执行，通常非常有用。这可以防止程序在执行耗时任务时用户界面无响应，或者在等待阻塞操作（例如 I/O）完成时执行其他任务。

公共语言运行时提供了两种不同的方式来实现此类操作：通过线程和通过异步调用机制。

这是一个复杂的话题，本章及下一章的内容是实际应用的起点。大规模多线程是一个复杂且要求很高的主题，在诸如 Sasha Goldshtein 所著的 *Pro .NET Performance*（Apress，2012）和 Adam Freeman 所著的 *Pro .NET 4 Parallel Programming in C#*（Apress，2010）等书籍中有更深入的探讨。

### 数据保护与同步

同时执行多个操作为程序提供了宝贵的能力，但也带来了出错的可能。

#### 一个略有缺陷的示例

考虑以下代码：

```csharp
using System;

class Val
{
    int number = 1;
    public void Bump()
    {
       int temp = number;
       number = temp + 2;
       Console.WriteLine("number = {0}", number);
    }
    public override string ToString()
    {
       return(number.ToString());
    }
    public void DoBump()
    {
       for (int i = 0; i < 5; i++)
       {
            Bump();
       }
    }
}

class Test
{
    public static void Main()
    {
       Val v = new Val();
       v.DoBump();
    }
}
```

在此示例中，`Val` 类持有一个数字，并提供了对其加 2 的方法。运行该程序时，会生成以下输出：

```
number = 3
number = 5
number = 7
number = 9
number = 11
```

当该程序执行时，操作系统可能同时执行其他任务。代码可能在任意位置被中断，² 但中断后一切状态与之前相同，并且无法得知中断是否发生过。

让我们修改程序，使用线程并行执行操作。

```csharp
using System;
using System.Threading;

class Val
{
    int number = 1;
    public void Bump()
    {
       int temp = number;
       number = temp + 2;
       Console.WriteLine("number = {0}", number);
    }
    public override string ToString()
    {
       return(number.ToString());
    }
    public void DoBump()
    {
       for (int i = 0; i < 5; i++)
       {
            Bump();
       }
    }
}

class Test
{
    public static void Main()
    {
       Val v = new Val();
       for (int threadNum = 0; threadNum < 5; threadNum++)
       {
            Thread thread = new Thread(new ThreadStart(v.DoBump));
            thread.Start();
       }
    }
}
```

在这段代码中，创建了一个 `ThreadStart` 委托，它指向线程应执行的函数。运行该程序时，会生成以下输出：

```
number = 3
number = 5
number = 7
number = 9
number = 19
number = 21
number = 23
number = 25
number = 11
number = 27
number = 29
number = 31
number = 33
number = 13
number = 35
number = 37
number = 39
number = 15
number = 41
number = 43
number = 45
number = 17
number = 47
number = 49
number = 51
```

这个输出正确吗？嗯，`DoBump()` 被调用了 25 次，每次给结果加 2，因此预期结果是 51。虽然打印值的时机有些混乱，但最终结果是正确的。

这是编写多线程程序时非常常见的问题。该示例存在一个潜在错误，在某些情况下可能会显现，但在正常条件下运行时并不会暴露。这类错误是最难发现的，因为它们通常只在压力条件下才会出现。³

让我们修改代码，模拟操作系统造成的中断。

```csharp
public void Bump()
{
   int temp = number;
   Thread.Sleep(1);
   number = temp + 2;
   Console.WriteLine("number = {0}", number);
}
```

这个小小的改动导致了以下输出：

```
number = 3
number = 3
number = 3
number = 3
number = 3
number = 5
number = 5
number = 5
number = 5
number = 5
number = 7
number = 7
number = 7
number = 7
number = 7
number = 9
number = 9
number = 9
number = 9
number = 9
number = 11
number = 11
number = 11
number = 11
number = 11
```

这并非期望的结果。

调用 `Thread.Sleep(1)` 会使当前线程休眠一毫秒，然后才保存增加后的值。此时，另一个线程会介入并获取当前值。

代码没有针对这种情况提供保护，但不幸的是，这种情况足够罕见，以至于很难发现。创建多线程应用程序是一个需要良好设计技巧的领域。

## 保护技术

你可以使用多种不同的技术来防止问题。考虑到这一点而编写的代码被称为*线程安全*代码。通常，大多数代码并非线程安全，因为编写线程安全代码通常会带来性能损失。

### 不共享数据

防止此类问题的最佳技术之一是从一开始就不共享数据。通常可以通过架构设计，让每个线程处理自己的数据。例如，一个同时从多个网站获取数据的应用程序可以为每个线程创建一个独立的对象。⁴

如果可能不共享数据，这是最佳选择，因为它不会带来性能损失，也不会使代码变得杂乱。这需要一些谨慎，因为开发人员日后可能会意外地添加共享数据。

### 不可变对象

在示例中，你看到当多个线程可以修改同一份数据时，问题就会出现。如果能够改变设计，通过创建不可变对象，使得对象的数据在创建后无法修改，就可以避免这个问题。

`string` 类型是通过不可变性实现线程安全的一个绝佳示例。没有任何操作会修改字符串；所有看似会修改字符串值的操作（例如 `ToUpper()`）实际上都会返回一个新的 `string` 实例。如果一个线程正在枚举字符串的字符，同时另一个线程调用了 `ToUpper()`，那么进行枚举的线程不会受到影响，因为新的大写字符串是一个完全独立的对象，与原始字符串没有物理关联。

不可变性确实会给类型带来更高的设计和实现负担。该类型的方法必须设计得让使用者清楚，修改操作返回的是新实例，而不是修改调用它的实例，⁵ 并且通常明智的做法是为不可变类型提供一个可变的等效类型，以支持高性能的修改操作。对于 `string`，`StringBuilder` 就是等效的可变类型。

### 排斥原语

如果你需要共享数据，并且使用不可变类型不切实际，你可以请求运行时提供帮助。这通过排斥原语来实现，这些原语可以确保同一时间只有一个代码使用者。

`System.Threading` 命名空间包含许多有用的类，用于确保同一时间只有一个访问，从而防止前面示例中的问题。最常用的是 `Monitor` 类。可以通过在问题代码区域周围添加排斥原语来修改那个略有缺陷的示例。

```csharp
public void Bump()
{
   Monitor.Enter(this);
   int temp = number;
   Thread.Sleep(1);
   number = temp + 2;
   Console.WriteLine("number = {0}", number);
   Monitor.Exit(this);
}
```

调用 `Monitor.Enter()` 时传入了该对象的 `this` 引用。监视器的作用是确保：如果一个线程使用特定值调用了 `Monitor.Enter()`，那么任何其他使用相同值调用 `Monitor.Enter()` 的线程都将被阻塞，直到第一个线程调用了 `Monitor.Exit()`。当第一个线程调用 `Thread.Sleep()` 时，第二个线程会调用 `Monitor.Enter()` 并传入与第一个线程相同的对象，因此第二个线程将被阻塞。

![image](img/sq.jpg) **注意** 做过 Win32 编程的读者可能熟悉使用 `EnterCriticalSection()` 和 `LeaveCriticalSection()` 来阻止访问。`Monitor` 方法与之类似，但与 Win32 函数不同的是，`Monitor` 函数会锁定在特定对象上。这提供了更细粒度的锁定和更好的性能。

`Bump()` 的实现存在一个小问题。如果在受保护的块中抛出了异常，`Monitor.Exit()` 将永远不会被调用，其他线程也就无法进入该块。这很糟糕。为了确保 `Monitor.Exit()` 始终被调用，需要将这些调用包装在 `try`-`finally` 块中。这一点非常重要，以至于 C# 专门提供了一个语句来实现。

### lock 语句

由于这种场景非常常见，C# 提供了一个语句来简化正确操作。`lock` 语句只是对 `Monitor.Enter()` 和 `Monitor.Exit()` 调用的一个简单封装。以下代码：

```csharp
object m_lockObject = new object();
void MyMethod
{
    lock(m_lockObject)
    {
       // 语句
    }
}
```

会被编译器转换为以下代码：

```csharp
object m_lockObj = new object();
void MyMethod
{
    System.Threading.Monitor.Enter(m_lockObj);
    try
    {
       // 语句
    }
    finally
    {
       System.Threading.Monitor.Exit(m_lockObj);
    }
}
```

`lock` 语句中使用的对象反映了应获取锁的粒度。如果要保护的数据是实例数据，通常的做法是创建一个私有成员变量，并用它来防止并发访问。

如果要保护的数据是静态数据项，则应使用唯一的静态引用对象进行锁定。只需在类中添加一个 `object` 类型的静态字段即可实现。

```csharp
static readonly object staticLock = new object();
```

然后，在 `lock` 语句中使用该对象。

![image](img/sq.jpg) **警告** 重要的是，不要对类外部可访问的对象使用 `lock`。如果其他类能看到该对象，它们也可能锁定它。避免在 `lock` 语句中使用 `string` 或 `Type` 实例，因为看似不同的实例可能在内部指向同一个实例，从而导致相同的问题。

### 互锁操作

许多处理器支持一些不可中断的指令。这些指令在处理线程时非常有用，因为使用它们无需锁定。在公共语言运行时中，这些操作被封装在 `System.Threading` 命名空间的 `Interlocked` 类中。该类提供了 `Add()`、`Increment()`、`Decrement()`、`Exchange()` 和 `CompareExchange()` 方法，可用于 `int` 和 `long` 数据类型。

可以使用这些指令重写问题示例：

```csharp
public void Bump()
{
    Interlocked.Add(ref number, 2);
}
```

运行时保证这些递增操作不会被中断。如果互锁操作适用于某个应用程序，它可以提供不错的性能提升，因为它避免了锁定的开销。

### 互斥体

`lock` 语句在单个进程中运行良好，⁶ 但在某些情况下，需要一个能在机器上所有进程间工作的锁。一个常见的情况是，系统上永远不应运行超过一个应用程序实例。在这种情况下，应用程序可以创建一个互斥体来确保这一点。

```csharp
public class MyProgram
{
    const string MyMutexName = "MyProgramMutex";
    static void Main()
    {
       try
       {
```

# C# 并发编程：互斥体、内存重排序与单例模式

## 互斥体使用注意事项

```csharp
Mutex.OpenExisting(MyMutexName);

Console.WriteLine("互斥体已存在，正在退出...");

return;

}

catch (WaitHandleCannotBeOpenedException)

{

}

using (Mutex mutex = new Mutex(true, MyMutexName))

{

    Console.WriteLine("我已获得互斥体");

    Thread.Sleep(10 * 1000);

}

}

}

```

`Mutex` 比使用 `lock` 语句昂贵得多，应仅用于跨进程场景。

## 访问重排序与 Volatile

为了避免同步的开销，一些程序员会构建自己的优化原语。然而，在 C# 中，语言和运行时在指令排序方面的保证存在一些令人惊讶的微妙之处，尤其是对于那些熟悉 x86 架构（通常不执行指令重排序）的人来说。

这个话题很复杂，但如果你坚持使用本章前面讨论的同步方法，则无需完全理解它。

为了说明这一点，请考虑以下示例：

```csharp
class Problem

{

    int m_x;

    int m_y;

    int m_curx;

    int m_cury;

    public Problem()

    {

       m_x = 0;

       m_y = 0;

    }

    public void Process1()

    {

       m_x = 1;

       m_cury = m_y;

    }

    public void Process2()

    {

       m_y = 1;

       m_curx = m_x;

    }

    public void TestCurrent()

    {

       Console.WriteLine("curx, cury: {0} {1}", m_curx, m_cury);

    }

}

class ReorderingTest

{

    public static void Main()

    {

       Problem p = new Problem();

       Thread t1 = new Thread(new ThreadStart(p.Process1));

       Thread t2 = new Thread(new ThreadStart(p.Process2));

       t1.Start();

       t2.Start();

       t1.Join();

       t2.Join();

       p.TestCurrent();

    }

}
```

在此示例中，启动了两个线程：一个调用 `p.Process1()`，另一个调用 `p.Process2()`。图 34-1 展示了这一过程。

![9781430245933_Fig34-01.jpg](img/9781430245933_Fig34-01.jpg)

图 34-1 . 重排序示例

`curx` 和 `cury` 可能打印出哪些值？以下两种可能值并不令人意外：

```text
curx, cury: 1 0

curx, cury: 0 1
```

从 `Process1()` 和 `Process2()` 中代码的串行性质来看，这是合理的；任何一个函数都可以在另一个函数开始之前完成。

稍微不那么明显⁷ 的是以下输出：

```text
curx, cury: 1 1
```

这是一种可能性，因为其中一个线程可能在第一条指令之后被中断，而另一个线程可以继续运行。

然而，这个示例的重点在于，还有第四种可能的输出。

```text
curx, cury: 0 0
```

这是因为某些被假定为真但并非总是成立的情况。在查看 `Process1()` 中的代码时，常见的假设是这些行总是按照编写的顺序执行。令人惊讶的是，这并不正确；在某些情况下，指令可能会乱序执行。

1.  首先，编译器可以选择重排序语句，因为编译器无法知道这样做不安全。
2.  其次，JIT 可能会决定在执行任何一行代码之前，将 `x` 和 `y` 的值都加载到寄存器中。
3.  第三，处理器可能会重排序指令的执行以加快速度。⁸
4.  第四，在多处理器系统上，这些值可能不会在全局内存中同步。

解决这个问题需要一种方法来注解字段，从而抑制此类优化。C# 通过 `volatile` 关键字来实现这一点。

当一个字段被标记为 `volatile` 时，指令的重排序会被抑制，因此：

*   写入操作不能向前移动到 `volatile` 写入之前，并且
*   读取操作不能向后移动到 `volatile` 读取之后。

在示例中，如果 `curx` 和 `cury` 被标记为 `volatile`，则 `Process1()` 和 `Process2()` 中的代码不能被重排序。

```csharp
public void Process1()

{

   x = 1;

   cury = y;

}
```

由于 `cury` 现在是 `volatile` 的，对 `x` 的写入不能移动到对 `cury` 的写入之后。

除了防止此类重排序外，`volatile` 还意味着 JIT 不能将变量保留在寄存器中，并且该变量必须存储在多处理器系统的全局内存中。

那么，既然已经有了同步的方法，`volatile` 还有什么用呢？

## 单例模式

有时将类限制为单个共享实例（即*单例*）是很有用的。通过利用静态构造函数可以轻松实现这一点。

```csharp
class SingletonIndustrious

{

private static readonly SingletonIndustrious s_instance = new SingletonIndustrious();

private SingletonIndustrious() { } // 没有人能调用这个

public static SingletonIndustrious Instance

    {

       get { return s_instance; }

    }

}
```

`s_instance` 的初始化由运行时为你处理。如果单例的构造开销很小，这没问题。然而，如果构造开销很大且并不总是被使用，就会有问题；即使单例从未被引用，运行时也可能选择构造它。此时需要的是惰性实现。传统的惰性实现使用 `lock`。

```csharp
using System;

class Singleton

{

    static object s_sync = new object();

    static volatile Singleton s_singleton = null;

private Singleton()

    {

    }

    public static Singleton Instance

    {

       get

       {

            if (s_singleton == null)

            {

                lock (s_sync)

                {

                   if (s_singleton == null)

                   {

                        s_singleton = new Singleton();

                   }

                }

            }

            return (s_singleton);

       }

    }

}
```

这可行，但它需要丑陋的双重检查锁定，并且容易出错。这正是框架应该简化的事情。

使用 `Lazy<T>` 泛型类，可以编写一个更优雅的版本。

```csharp
class Singleton

{

    private static readonly Lazy<Singleton> s_singleton =

       new Lazy<Singleton>(() => new Singleton() );

    private Singleton()

    {

    }

    public static Singleton Instance

    {

       get { return s_singleton.Value; }

    }

}
```

`Lazy` 的实现现在将保证只创建一个实例。

## 线程

前面的例子已经展示了一些关于线程的内容，但还有一些细节需要介绍。当创建一个 `Thread` 实例时，会创建一个指向线程应运行函数的委托，并将其传递给构造函数。由于委托可以引用成员函数⁹和特定实例，因此无需向线程传递其他任何内容。

线程实例可用于控制线程的优先级、设置线程名称或执行其他线程操作，因此如果稍后要执行此类操作，有必要保存该线程实例。线程可以通过 `Thread.CurrentThread` 属性获取自身的线程实例。

![image](img/sq.jpg) **注意** 在开始编写线程代码之前，请先查看第 35 章中描述的异步支持。在大多数情况下，你将获得一个更易于创建且更好的实现。

## 连接

在创建线程来执行任务（例如进行计算密集型计算）之后，有时需要等待该线程完成。以下示例说明了这一点：

```csharp
using System;
using System.Threading;

class ThreadSleeper
{
    int m_seconds;

    private ThreadSleeper(int seconds)
    {
       m_seconds = seconds;
    }

    public void Nap()
    {
       Console.WriteLine("Napping {0} seconds", m_seconds);
       Thread.Sleep(m_seconds * 1000);
    }

    public static Thread DoSleep(int seconds)
    {
       ThreadSleeper threadSleeper = new ThreadSleeper(seconds);
       Thread thread = new Thread(new ThreadStart(threadSleeper.Nap));
       thread.Start();
       return(thread);
    }
}

class Test
{
    public static void Main()
    {
       Thread thread = ThreadSleeper.DoSleep(5);
       Console.WriteLine("Waiting for thread to join");
       thread.Join();
       Console.WriteLine("Thread Joined");
    }
}
```

`ThreadSleeper.Nap()` 函数模拟一个需要一段时间才能完成的操作。`ThreadSleeper.DoSleep()` 创建一个 `ThreadSleeper` 实例，执行 `Nap()` 函数，然后将线程实例返回给主程序。主程序随后在该线程上调用 `Join()` 以等待其完成。

在等待单个线程时，使用 `Join()` 效果很好，但如果存在多个活动线程，则必须为每个线程调用 `Join()`，这有点笨拙。

更好的解决方案是使用其中一个工具类。

### 使用 `WaitHandle` 等待

`WaitHandle` 抽象类提供了一种等待事件发生的简单方法。¹⁰ 除了等待单个事件发生外，它还可以用于等待多个事件，并在其中一个或所有事件发生时返回。`AutoResetEvent` 和 `ManualResetEvent` 类派生自 `WaitHandle`。`AutoResetEvent` 仅在调用 `Set()` 函数时释放单个线程，然后自动重置。`ManualResetEvent` 可以通过单次调用 `Set()` 释放多个线程，并且必须通过调用 `Reset()` 来清除。

前面的示例可以修改为使用 `AutoResetEvent` 来在事件完成时发出信号，并等待多个线程完成。

```csharp
using System;
using System.Threading;

class ThreadSleeper
{
    int m_seconds;
    AutoResetEvent m_napDone = new AutoResetEvent(false);

    private ThreadSleeper(int seconds)
    {
       m_seconds = seconds;
    }

    public void Nap()
    {
       Console.WriteLine("Napping {0} seconds", m_seconds);
       Thread.Sleep(m_seconds * 1000);
       Console.WriteLine("{0} second nap finished", m_seconds);
       m_napDone.Set();
    }

    public static WaitHandle DoSleep(int seconds)
    {
       ThreadSleeper threadSleeper = new ThreadSleeper(seconds);
       Thread thread = new Thread(new ThreadStart(threadSleeper.Nap));
       thread.Start();
       return(threadSleeper.m_napDone);
    }
}

class Test
{
    public static void Main()
    {
       WaitHandle[] waits = new WaitHandle[2];
       waits[0] = ThreadSleeper.DoSleep(8);
       waits[1] = ThreadSleeper.DoSleep(4);
       Console.WriteLine("Waiting for threads to finish");
       WaitHandle.WaitAll(waits);
       Console.WriteLine("Threads finished");
    }
}
```

输出如下：

```
Waiting for threads to finish
Napping 8 seconds
Napping 4 seconds
4 second nap finished
8 second nap finished
Threads finished
```

`DoSleep()` 函数现在不再返回 `Thread`，而是返回一个 `WaitHandle`，该句柄在线程完成时会被设置。创建一个 `WaitHandle` 数组，然后将其传递给 `WaitHandle.WaitAll()` 以等待所有事件被设置。

---

¹ 许多台式计算机现在拥有多个 CPU 核心，因此它们实际上可以同时执行多项任务，这使得本章比过去更加重要。

² 并非*任何*位置；不会被打断的情况将在后面介绍。

³ 例如在客户现场。

⁴ 对于此场景而言，这可能并非最佳选择。关于该主题的详细讨论，请参阅第 35 章。

⁵ `string`类型并非一个很好的示例；我们很容易写出`myString.Replace("x", "y")`这样的代码，然后惊讶地发现它没有任何效果。

⁶ 严格来说，它们仅适用于单个应用程序域。

⁷ 不过，鉴于本章前面的内容，我希望这仍然显而易见。

⁸ x86 处理器不会这样做，但其他处理器——包括英特尔的 IA64 架构——会经常进行指令重排。

⁹ 你也可以使用 lambda 表达式，但我认为你不应该这样做；如果将代码放在一个单独的方法中，会清晰得多。

¹⁰ 请注意，这是广义上的“事件”，而非“C#事件”概念中的事件。

# 第 35 章

## 异步与并行编程

在现代程序中，通常需要将代码分成小块运行，以保持用户界面的响应性，并并行执行操作以减少延迟并充分利用多核 CPU。C#和.NET Framework 为异步和并行编程提供了以下支持：

*   任务并行库
*   C#语言对异步执行的支持（`async`和`await`关键字）
*   并行 LINQ（PLINQ）

本章将探讨如何使用这些工具。

### 历史

在早期版本的.NET Framework 中，有两种执行异步操作的方式。第一种方式用于 I/O 操作。如果你编写代码从网站获取数据，最简单的代码是同步的。

```csharp
public void GetWebResponse(string url)
{
    WebRequest request = WebRequest.CreateHttp(url);
    WebResponse response = request.GetResponse();
    // 读取数据并处理...
```

进入`/path.to/xxx`目录，找到`xxx.json`。

在表达式`cvar = avar + bvar`中，加法运算符（`+`）将`avar`与`bvar`相加，得到它们的和`cvar`

在`List.of(arg0, arg1, arg2)`中，`List`接口的工厂方法`of()`接受一系列的元素，返回包含它们的只读列表。

之后我们这样调用`cmd`命令：`cmd arg0 arg1 arg2`。

```
if (condVar > someVal) {console.log("xxx")}
```

这将在不阻塞慢速操作的情况下返回两个结果的和。它会被调用三次。

- 启动任务以调用 `Process1()`
- 获取第一个任务的结果，并启动任务以调用 `Process2()`
- 获取第二个任务的结果，将其与第一个任务的结果相加，然后返回

![image](img/sq.jpg) **注意** 使用 `await` 作为关键字引发了大量讨论，因为（至少在某种意义上）程序并不会等待结果，而是去做其他事情。与语言设计中的常见情况一样，曾考虑过其他几个选项，而 `await` 是最佳选择。

## 任务与完成端口

任务也可以用于统一完成端口方法和任务方法²，并且 .NET Framework 中的一些类已经进行了修改以利用这一点。我将回到我的老朋友 `WebClient.DownloadString()`，它有一个新的辅助方法。

```csharp
async void WebMethodDownload(string url)
{
    string contents = await new WebClient().DownloadStringTaskAsync(url);
    c_label.Content = contents;
}
```

这会获取指定 URL 的内容并将其放入一个标签控件中。第二行可能会让人感到惊讶；在典型的异步代码中，你会期望看到调用 `Dispatcher.Invoke()` 来从后台线程切换到 UI 线程，但 C# 的 `async` 支持确保整个例程将使用最初调用该例程时的相同线程上下文来执行，这非常巧妙。

![image](img/sq.jpg) **注意** 这意味着如果最初是在 UI 线程上调用的，则使用 UI 线程；如果是在线程池上调用的，则使用线程池线程（不一定是同一个线程）。

## ASYNC、AWAIT 与并行操作

请注意，到目前为止你还没有执行任何并行操作。C# 中的 `async` 支持并非关于并行执行操作，而是关于防止操作阻塞当前线程。这已经让相当多的人感到困惑，他们期望 `async` 总是意味着“并行”。

## 任务与并行操作

到目前为止，所有任务示例都只同时执行一个操作。现在是时候探索并行执行操作了。以下代码将是你的起点。它使用了 `async` 和 `await`。

```csharp
async void LoadImagesAsync()
{
    List<string> urls = m_smugMugFeed.Fetch();
    int i = 0;
    foreach (string url in urls)
    {
        ImageItem imageItem = new ImageItem();
        await imageItem.LoadImageAsync(url);
        AddImageToUI(imageItem);
    }
}
```

这段代码与流行的 SmugMug 摄影网站通信，并请求热门照片列表³。你获取热门照片的 URL 列表，然后使用 `await` 循环遍历它们，这样就不会阻塞 UI。

这段代码运行良好；它不会阻塞 UI，但一次只下载一张照片，这需要很长时间⁣。你需要的是能够同时启动多个操作的代码。

```csharp
void LoadImage(string url)
{
    ImageItem imageItem = new ImageItem();
    imageItem.LoadImage(url);
    Dispatcher.BeginInvoke(new Action<ImageItem>(AddImageToUI), imageItem);
}

void LoadImagesAsyncNewInParallel()
{
    List<string> urls = m_smugMugFeed.Fetch();
    foreach (string url in urls)
    {
        Task.Run(() => LoadImage(url));
    }
}
```

你将内层循环的代码从主方法中提取出来，放入了 `LoadImage()` 方法中。该方法同步加载图像，然后将其添加到 UI。由于你在线程池中运行，因此需要回调到 UI 线程。这个版本大约需要 50 秒才能运行完毕，比上一个版本慢得多。这并不奇怪；当 `LoadImage()` 在一个线程上被调用时，它会阻塞直到整个操作完成。我的第一个想法是通过修改线程池的行为来投入更多线程。

```csharp
ThreadPool.SetMinThreads(25, 25);
```

这大约需要 30 秒，虽然有所改善，但仍然不理想，而且使用更多线程并非没有代价。如果有一种方法能让 `LoadImage()` 在等待响应时不阻塞线程池，以便其他线程可以运行，那就好了。

```csharp
async void LoadImage(string url)
{
    ImageItem imageItem = new ImageItem();
    await imageItem.LoadImageAsync(url);
    await Dispatcher.BeginInvoke(new Action<ImageItem>(AddImageToUI), imageItem);
}
```

这正是 `async` 和 `await` 的意义所在：让你在耗时的操作中不阻塞。在线程池线程上阻塞可能不像在 UI 线程上阻塞那么明显，但这仍然是一个坏主意。

这个版本速度快到难以精确计时，所以我只能说“不到四秒”。任务库和 C# 的 `async` 支持提供了一种很好的方式来加速代码，而且代码与你原本会编写的同步代码非常相似。

![image](img/sq.jpg) **注意** 看起来 `await` 和 `async` 在媒体上获得了所有关注，但在我看来，`Task` 类以及你能用它做什么至少同样重要。

## 数据并行

前面的示例说明了如何通过在有其他工作要做时不等待，以及跨多个线程并行执行操作来提高操作速度。节省的大部分时间并非因为你能同时执行多个操作，而是因为你不再等待缓慢的外部操作完成。

但如果你的操作都局限于本地机器呢？能够同样加速这些操作当然很好。请考虑以下方法：

```csharp
static List<int> m_numbersToSum;

static long SumNumbersLessThan(int limit)
{
    long sum = 0;
    for (int i = 0; i < limit; i++)
    {
        sum += 1;
    }
    return sum;
}

static void SumOfSums()
{
    foreach (int number in m_numbersToSum)
    {
        SumNumbersLessThan(number);
    }
}
```

你在 `m_numbersToSum` 中有一个从 0 到 50,000 的整数列表，并对每个数字调用 `SumNumbersLessThan()`。在我的电脑上，这大约需要 1.37 秒。但我的系统有四个 CPU 核心，如果能利用它们就好了。这时 `Parallel` 类登场了。

```csharp
static void SumOfSumsParallel()
{
    Parallel.ForEach(m_numbersToSum, number =>
    {
        SumNumbersLessThan(number);
    });
}
```

你传入要累加的数字集合和一个包含要运行代码的 lambda 表达式。`Parallel` 类（属于并行任务库的一部分）将调用分配到运行在不同核心上的不同任务，在我的机器上，该方法在 0.43 秒内完成，速度提升了三倍。⁵ 对于如此小的改动来说，这是一个不错的改进——不过，这段代码实际上并没有返回计算出的结果。在非并行版本中这很容易做到，但并行版本需要多做一些工作。

```csharp
static long m_sumOfSums;

static long SumOfSumsParallelWithResult()
{
    m_sumOfSums = 0;
    Parallel.ForEach(m_numbersToSum, number =>
    {
        long sum = SumNumbersLessThan(number);
        Interlocked.Add(ref m_sumOfSums, sum);
    });
    return m_sumOfSums;
}
```

在这个例子中，由于我只是在累加数字，所以可以使用 `Interlocked.Add()` 方法⁶将每个和累加到一个全局和中。更常见的情况是，我需要将结果累积到其他地方，然后在最后进行处理。

# ConcurrentBag与PLinq

```csharp
static ConcurrentBag<long> m_results = new ConcurrentBag<long>();

static long SumOfSumsParallelWithConcurrentBag()
{
    Parallel.ForEach(m_numbersToSum, number =>
    {
       long sum = SumNumbersLessThan(number);
       m_results.Add(sum);
    });
    return m_results.Sum();
}
```

这里使用了 `ConcurrentBag<T>` 类，它存储一个无序的项集合。由于你不关心结果的顺序，这种方法效果很好。⁷

## 多少个线程？

正如你之前所见，线程池中使用的线程数量会对性能产生显著影响。对于 `Parallel` 库，线程数量会根据机器的配置、线程的使用方式以及机器上的其他负载自动调整。在并行库中，可以（在一定程度上）控制这种行为，但我的建议是坚持使用默认值，除非你愿意投入大量精力进行分析。

## PLinq

对于这个例子，还有另一种选择：Linq 的并行版本，称为 PLinq。前面的例子用 PLinq 很容易实现。

```csharp
static long SumOfSumsPLinq()
{
    return
       m_numbersToSum
            .AsParallel()
            .Select(number => SumNumbersLessThan(number))
            .Sum();
}
```

`AsParallel()` 方法让你进入并行世界，然后 PLinq 可以自由地按需进行并行化。这种方法没有达到与之前相同的改进效果（只有大约两倍的速度提升），因为 PLinq 必须将序列拆开，并行化对 `SumNumbersLessThan()` 的调用，然后将结果重新组合以便求和。这些操作消耗了一部分性能提升。

## 设计指南

任务方法比之前的方案更容易使用，而且它统一了线程池和完成端口方法，这是它的另一个优点。`async` 和 `await` 在其设计用途上非常有用。我建议使用它们而不是之前的方法。

`Parallel.ForEach()` 和 PLinq 呈现了一些有趣的权衡；当结果彼此不相关时，前者肯定更快，而当结果相关时，PLinq 可能更快，并且如果你关心序列的顺序，PLinq 可能会好得多。关于何时选择其中一个的更多信息，请参阅微软在线提供的优秀论文《何时应使用 Parallel.ForEach？何时应使用 PLINQ？》。

---
¹ 这是一个简化说明；如果你想要更多细节，请对生成的代码运行 `ildasm`。

² 这种统一不是自动的；你需要修改你的类，使方法返回任务实例，但有一些辅助工具可以使这变得简单。更多信息请参阅 MSDN 主题“TPL 和传统 .NET 异步编程”。

³ 有关说明执行 `async` 操作的新旧两种方式的完整代码，请参阅本书的可下载内容。

⁴ 记住，`await` 和 `async` 是关于在一个方法中编写代码，而不是关于让它运行得快。这种方法获取 100 张照片大约需要 18 秒。

⁵ 你的实际效果可能有所不同。实际上，效果很可能会更低。

⁶ 有关互锁方法的更多信息，请参阅第 34 章。

⁷ 没有 `ConcurrentList<T>`，这看起来有点奇怪，尽管它对 `Parallel` 类来说不会特别有用，因为无法保证操作按你启动的顺序完成，因此维护顺序需要额外的工作。

# 第36章 运行时代码生成

![image](img/frontdot.jpg)

如果你有 C++ 背景，很可能你对世界持有一种非常“编译时”的看法。因为 C++ 编译器在代码编译时完成所有代码生成，所以 C++ 程序是在编译时完全已知的静态系统。

公共语言运行时提供了一种不同的做事方式。编译时的世界仍然存在，但也可以构建动态系统，通过加载程序集甚至动态编写自定义代码来添加新代码。

## 加载程序集

在 .NET 公共语言运行时中，可以从磁盘加载程序集，并创建该程序集中类的实例。为了演示这一点，我将展示如何构建一个简单的日志记录工具，客户可以在运行时扩展它，将信息消息发送到其他地方。

第一步是定义该工具的标准部分。

```csharp
public interface ILogger
{
    void Log(string message);
}

public class LogDriver
{
    List<ILogger> m_loggers = new List<ILogger>();

    public LogDriver()
    {
    }

    public void AddLogger(ILogger logger)
    {
       m_loggers.Add(logger);
    }

    public void Log(string message)
    {
       foreach (ILogger logger in m_loggers)
       {
            logger.Log(message);
       }
    }
}

public class LogConsole : ILogger
{
    public void Log(string message)
    {
       Console.WriteLine(message);
    }
}
```

你首先定义了日志记录器将实现的 `ILogger` 接口，以及当调用 `Log()` 函数时调用所有已注册日志记录器的 `LogDriver` 类。还有一个 `LogConsole` 实现，它将消息记录到控制台。此文件被编译成一个名为 `LogDriver.dll` 的程序集。

除了这个文件之外，还有一个小类来运行这些日志记录器。

```csharp
class Test
{
    public static void Main()
    {
       LogDriver logDriver = new LogDriver();
       logDriver.AddLogger(new LogConsole());

       logDriver.Log("Log start: " + DateTime.Now.ToString());
       for (int i = 0; i < 5; i++)
       {
            logDriver.Log("Operation: " + i.ToString());
       }
       logDriver.Log("Log end: " + DateTime.Now.ToString());
    }
}
```

这段代码只是创建了一个 `LogDriver`，将一个 `LogConsole` 添加到日志记录器列表中，并执行了一些日志记录操作。

### 实现动态化

现在是时候为系统添加一些动态能力了。我们需要一种机制，让 `LogDriver` 类能够在编译时未知的程序集中发现日志记录器。为了保持示例简单，代码将查找名为 `LogAddIn*.dll` 的程序集。

第一步是提出 `ILogger` 的另一个实现。`LogAddInToFile` 类将消息记录到 `logger.log`，并位于 `LogAddInToFile.dll` 中。

```csharp
// file=LogAddInToFile.cs
// 编译命令：csc /r:..\logdriver.dll /target:library logaddintofile.cs
using System;
using System.Collections;
using System.IO;

public class LogAddInToFile: ILogger
{
    StreamWriter streamWriter;

    public LogAddInToFile()
    {
       streamWriter = File.CreateText(@"logger.log");
       streamWriter.AutoFlush = true;
    }

    public void Log(string message)
    {
       streamWriter.WriteLine(message);
    }
}
```

这个类无需过多解释。接下来，需要将加载程序集的代码添加到 `LogDriver` 类中。

```csharp
    public void ScanDirectoryForLoggers()
    {
       DirectoryInfo dir = new DirectoryInfo(@".");

       foreach (FileInfo f in dir.GetFiles(@"LogAddIn*.dll"))
```

# 运行时代码生成

如果你的代码包含复杂的算法，并且性能取决于该算法的速度，那么有时创建该算法的自定义版本并使用它，比使用通用版本更高效。

![image](img/sq.jpg) **注意** XML 序列化器和正则表达式引擎是使用此技术来提高执行速度的两个地方。

此技术涉及三个步骤：用代码表达算法的自定义版本，将该版本转换为可执行代码并加载，以及调用该自定义版本的代码。

## 用代码表达算法

算法可以在两个不同级别表达：C# 源代码级别或 .NET 中间语言（IL）级别。

可以通过简单地创建一个包含 C# 源代码的文件，或使用 `System.CodeDom` 命名空间中的类来用 C# 编写代码。使用 `CodeDom` 命名空间需要你像编译器一样思考，并解析代码以创建 `CodeDom` 构造。通常直接创建 C# 源代码更容易。

要直接用 .NET IL 表达代码，你可以使用 `Reflection.Emit` 命名空间中的类，或者，如果代码量很小，可以使用 `DynamicMethod` 类。

用 .NET IL 表达算法的工作量要大得多，因为你必须完成编译器的工作。如果你选择采用这种方法，我的建议是先用 C# 编写代码并编译，使用 `ILDasm` 实用程序查看生成的 IL，然后基于该代码编写你的 IL。请务必在发布模式下编译，因为调试模式下的 IL 包含无关信息。

## 转换和加载代码

如果你直接创建了 .NET IL，那么这一步基本已经为你完成了；你手头有了一段 IL，从中获取一个可用的委托相当直接。

如果你创建了 C# 代码，则需要使用 `CodeDomProvider.CompileAssemblyFromFile()` 方法；该方法执行编译并加载生成的程序集。然后你可以使用反射来创建类的实例。

## 调用代码

方法可以通过三种方式调用。

*   使用反射和 `method.Invoke()`
*   获取方法的委托并通过它调用
*   获取类的接口并通过接口方法调用

第一种方法相当慢；第二种和第三种方法至少快十倍。

## 设计指南

在 C# 代码级别工作要容易得多，但如果这样做，你必须承担将 C# 代码编译成 IL 的成本，这大约需要半秒钟。如果你经常使用该代码和/或加速效果显著，这可能无关紧要，但对于小段代码，这个成本可能过高。

调用代码时，请确保使用强类型接口或委托；使用反射（或动态类型）会慢得多。

## 作为服务的 C# 编译器

所描述的代码生成方法中没有一种特别直接或优雅。你真正想要的是能够挂钩到 C# 编译器，让它为你完成繁重的工作。不幸的是，C# 编译器（包括 C# 5.0）是用 C++ 编写的，无法从 C# 中挂钩到它。

然而，有一个项目（代号 Roslyn）旨在用 C# 重写 C# 编译器，并将该版本作为 C# 6.0 发布。该编译器的预览版本已经可用，值得探索。

Roslyn 提供了许多新功能；你可以在编译的任何阶段——解析、绑定和 IL 生成——深入编译器内部，获取当前状态，甚至修改它。我将把这次探索限制在使用 Roslyn 动态生成代码上。

![image](img/sq.jpg) **注意** 此示例使用预发布代码。在此版本的 C# 发布之前，某些细节很可能会发生变化。

你将编写代码来计算数字的立方（三次方）。请考虑以下代码：

```
class CuberGenerator
{
    static string CubedExpression(double x)
    {
       return x.ToString() + " * " + x.ToString() + " * " + x.ToString();
    }
    public static Func<double> GetCuber(double x)
    {
       string program =
            @"class Cuber {public static double Cubed() { return " +
            CubedExpression(x) +
            "; } }";
       Console.WriteLine(program);
       SyntaxTree tree = SyntaxTree.ParseCompilationUnit(program);
       Compilation compilation = Compilation.Create(
                      "CuberGenerator.dll",
                      new CompilationOptions(OutputKind.DynamicallyLinkedLibrary),
                      new[] { tree },
                      new[] { new AssemblyFileReference(typeof(object).Assembly.Location) });
       Assembly compiledAssembly;
       using (var stream = new MemoryStream())
       {
            EmitResult compileResult = compilation.Emit(stream);
            compiledAssembly = Assembly.Load(stream.GetBuffer());
       }
       Type cuber = compiledAssembly.GetType("Cuber");
       MethodInfo getValue = cuber.GetMethod("Cubed");
       Func<double> cubedValue =
                (Func<double>)Delegate.CreateDelegate(typeof(Func<double>), getValue);
       return cubedValue;
    }
}
```

首先，你以字符串形式创建将要执行操作的类。然后将该字符串传递给 `SyntaxTree.ParseCompilationUnit()`，这相当于对你创建的类运行 C# 编译器的第一部分。这会生成一个 `SyntaxTree`，其中包含程序的解析版本。接着，语法树被传递给 `Compilation.Create()`，它实现编译的第二部分，将语法树转换为可由运行时执行的 .NET IL。然后，该程序集被加载到一个 `Assembly` 实例中，并使用反射来定位要调用的方法。随后，可以使用以下代码调用该方法：

```
Func<double> cuber = CuberGenerator.GetCuber(7);
Console.WriteLine(cuber());
```

```
void ScanDirectoryForLoggers()
{
    string[] files = Directory.GetFiles(".", "*.dll");

    foreach (string f in files)
    {
        ScanAssemblyForLoggers(f);
    }
}

void ScanAssemblyForLoggers(string filename)
{
    Assembly a = Assembly.LoadFrom(filename);

    foreach (Type t in a.GetTypes())
    {
        if (t.GetInterface("ILogger") != null)
        {
            ILogger iLogger = (ILogger)Activator.CreateInstance(t);
            m_loggers.Add(iLogger);
        }
    }
}
```

`ScanDirectoryForLoggers()` 函数会在当前目录中查找与预期文件格式匹配的任何文件。当找到其中一个文件时，会调用 `ScanAssemblyForLoggers()`。该函数加载程序集，然后遍历程序集中包含的每个类型。如果该类型实现了 `ILogger` 接口，则使用 `Activator.CreateInstance()` 创建该类型的一个实例，将该实例强制转换为接口，并将该接口添加到日志记录器列表中。

如果需要更动态的实现，可以使用 `FileChangeWatcher` 对象来监视特定目录，然后加载复制到该目录的任何程序集。

从磁盘加载程序集时需要注意几点。首先，运行时在加载程序集时会将其锁定。其次，无法卸载单个程序集，因此如果需要卸载程序集（例如，为了更新类），则需要在单独的应用域中加载它，因为应用域是可以卸载的。有关应用域的更多信息，请查阅 .NET 公共语言运行时文档。

# 第 37 章

## 互操作

C# 的重要能力之一是与现有代码进行互操作，无论是基于 COM 的代码还是原生 DLL 中的代码。本章简要概述了互操作的工作原理。

有关互操作的更多信息，请参阅 Andrew Troelsen 所著的 *COM and .NET Interoperability*（Apress，2002 年）。

### COM 对象

与 COM 对象的互操作是一个非常复杂的主题；COM 和 .NET 拥有不同——有时甚至不兼容——的对象模型和执行环境。

如果你想使用现有的 COM 对象，并且可以停留在简单的 COM 接口范围内，那么执行大多数功能通常相当直接。要调用 COM，你需要有一个互操作或代理库，该库是使用 `TLBIMP` 库从 COM 对象生成的（或者直接提供，例如 Microsoft Office 互操作程序集的情况）。¹ 一旦有了这个库，你就可以像使用其他 C# 类型一样使用这些类型。.NET 运行时负责处理 .NET 世界和 COM 世界之间的转换。

> **注意** 有时 `TLBIMP` 并不能完全提供你想要的接口。如果是这种情况，你可以将从 `TLBIMP` 获得的程序集通过反编译器（例如 JetBrain 的 dotPeek）运行，这将为你提供 C# 代码。然后你可以修改它以使其按你需要的方式工作。

运行时还允许 .NET 对象替代 COM 对象使用。`TLBEXP` 工具用于创建描述 COM 对象的类型库，以便其他基于 COM 的程序可以确定对象的接口；`REGASM` 工具用于注册程序集，以便可以通过 COM 访问它。当 COM 访问 .NET 类时，运行时创建 .NET 对象，伪造所需的任何 COM 接口，并在 .NET 世界和 COM 世界之间封送数据。

> **提示** 你可以通过将项目中互操作程序集引用的“嵌入互操作类型”属性设置为 true，将互操作类直接包含到你的程序集中。

### 调用原生 DLL 函数

C# 可以通过一种称为*平台调用*（简称 p/invoke）的运行时特性来调用用原生代码编写的 C 函数。函数所在的文件由 `DllImport` 属性指定，该属性也可用于指定默认的字符封送。在许多情况下，仅需该属性即可，但如果值通过引用传递，则可以指定 `ref` 或 `out` 来告知封送拆收器如何传递该值。示例如下：

```csharp
class CallMessageBox
{
    [DllImport("user32.dll")]
    static extern int MessageBox(IntPtr h, string m, string c, int type);

    public static void ShowMessageBox(string message)
    {
       int retval = MessageBox(IntPtr.Zero, message, "Caption", 0);
    }

    static void Main()
    {
       CallMessageBox.ShowMessageBox("Test");
    }
}
```

当此代码运行时，将出现一个消息框。请注意，代码使用的是 `MessageBox()` 而不是 ASCII 或 Unicode 特定版本；运行时将根据平台自动使用适当的函数（`MessageBoxA()` 或 `MessageBoxW()`），不过你可以在属性中指定要选择的变体以覆盖运行时的选择。

`IntPtr.Zero` 用于传递一个指针，该指针被定义为匹配底层平台的指针大小，这使得向 64 位（或更宽）平台的转换更加容易。

> **注意** `DllImport` 属性仅适用于调用 C 函数；它不能用于连接 C++ 类。与 C++ 类的互操作可以通过 COM 互操作或使用 C++/CLI 来完成。

### 指针和声明式固定

C 风格函数通常将指针作为其参数。这在 C# 中是有问题的，因为实例的实际位置在运行时垃圾回收器运行时可能会移动。我们需要一种方法，在短时间内保持实例不移动，以便安全地调用函数。这是通过使用 `fixed` 关键字的一种称为*声明式固定*的技术来完成的。

以下示例从 `kernel32.dll` 调用 `ReadFile()`：

```csharp
using System.Runtime.InteropServices;

class FileRead
{
    const uint GENERIC_READ = 0x80000000;
    const uint OPEN_EXISTING = 3;

    SafeFileHandle handle;

    public FileRead(string filename)
    {
       // 打开现有文件...
       handle = CreateFile(filename,
                GENERIC_READ,
                0,
                0,
                OPEN_EXISTING,
                0,
                0);
    }

    [DllImport("kernel32", SetLastError = true)]
    static extern SafeFileHandle CreateFile(
       string filename,
       uint desiredAccess,
       uint shareMode,
       uint attributes,       // 实际为 SecurityAttributes 指针
       uint creationDisposition,
       uint flagsAndAttributes,
       uint templateFile);

    // SetLastError = true 用于告知互操作层跟踪底层 Windows 错误
    [DllImport("kernel32", SetLastError = true)]
    static extern unsafe bool ReadFile(
       SafeFileHandle hFile,
       void* lpBuffer,
       int nBytesToRead,
       int* nBytesRead,
       int overlapped);

    public unsafe int Read(byte[] buffer, int count)
    {
       int n = 0;
       fixed(byte* p = buffer)
       {
            ReadFile(handle, p, count, &n, 0);
       }
       return n;
    }
}

class ReadFileUnsafeTest
{
    public static void Main()
    {
       FileRead fr = new FileRead(@"..\..\readfileunsafe.cs");
       byte[] buffer = new byte[128];
       ASCIIEncoding e = new ASCIIEncoding();
       // 循环读取，直到完成...
       Console.WriteLine("内容");
       int bytesRead = 0;
       while ((bytesRead = fr.Read(buffer, buffer.Length - 1)) != 0)
       {
            Console.Write("{0}", e.GetString(buffer, 0, bytesRead));
       }
    }
}
```

¹ 以及用 VB .NET 重写 VB .NET 编译器。

² 预览版可以在 Visual Studio 2010 和 Visual Studio 2012 上运行。搜索 `download Roslyn CTP`。

# .NET 互操作与不安全代码示例

## 不安全代码示例

在此示例中，`FileRead` 类封装了从文件读取的代码。它声明了要导入的函数以及 `unsafe` 读取函数。

在 `Read()` 方法中，`byte[]` 数组 `buffer` 是一个托管变量，这意味着垃圾回收器可以随时移动它。`fixed` 语句使得将指向缓冲区的指针传递给 `ReadFile()` 变得安全。调用结束后，标志被清除，程序继续执行。

这种方法的优点在于开销非常低——除非在 `fixed` 块内的代码执行期间发生垃圾回收（这种情况不太可能发生）。

此示例运行良好，但该类受到不安全代码的常规约束。请参阅第 38 章中关于输入和输出的部分。此示例还使用 `SafeFileHandle` 来封装从 `CreateFile()` 调用返回的文件句柄；这将确保句柄被关闭。

![image](img/sq.jpg) 提示 如果你尝试调用 Windows 中的某个函数，不妨前往 `www.pinvoke.net`，那里很可能已经有人写好了你需要的代码。

## 安全版本

由于 .NET 语言不需要指针支持，其他语言需要能够在不使用指针的情况下调用诸如 `ReadFile()` 之类的函数。运行时提供了大量支持，使从托管类型到非托管类型（包括指针类型）的封送处理变得透明。

前面的示例可以在不使用 `unsafe` 的情况下重写。只需更改 `ReadFile()` 和 `Read()` 函数的外部声明即可。

```csharp
[DllImport("kernel32", SetLastError=true)]
static extern bool ReadFile(
   SafeFileHandle hFile,
   byte[] buffer,
   int nBytesToRead,
   ref int nBytesRead,
   int overlapped);

public int Read(byte[] buffer, int count)
{
   int n = 0;
   ReadFile(handle, buffer, count, ref n, 0);
   return n;
}
```

缓冲区的指针参数已更改为 `byte[]`，读取的字符数被定义为 `ref int` 而不是 `int*`。

在此版本中，运行时会自动为你固定缓冲区，并且由于不需要 `unsafe`，此版本不受与前一示例相同的限制。

## 结构布局

运行时允许结构使用 `StructLayout` 属性指定其数据成员的布局。默认情况下，结构的布局是自动的，这意味着运行时可以自由地重新排列字段。当使用互操作调用本机代码或 COM 代码时，需要更好的控制。

指定 `StructLayout` 属性时，可以使用 `LayoutKind` 枚举指定三种布局类型。

*   `Auto`，运行时选择合适的方式来布局成员。
*   `Sequential`，所有字段按声明顺序排列。对于顺序布局，可以使用 `Pack` 属性指定打包类型。
*   `Explicit`，每个字段都有指定的偏移量。在显式布局中，必须在每个成员上使用 `StructOffset` 属性来指定元素的字节偏移量。²

此外，可以指定 `CharSet` 属性来设置字符串数据成员的默认封送处理方式。

默认情况下，C# 编译器为所有结构设置顺序布局。

## 调用带有结构参数的函数

要调用带有结构参数的函数，需要使用适当的参数定义该结构。此示例展示了如何调用 `GetWindowPlacement()` 方法：

```csharp
struct WindowPlacement
{
    public uint length;
    public uint flags;
    public uint showCmd;
    public Point minPosition;
    public Point maxPosition;
    public Rectangle normalPosition;

    public override string ToString()
    {
       return String.Format("最小、最大、正常:\n{0}\n{1}\n{2}",
            minPosition, maxPosition, normalPosition);
    }
}

class Window
{
    [DllImport("user32")]
    static extern IntPtr GetForegroundWindow();

    [DllImport("user32")]
    static extern bool GetWindowPlacement(IntPtr handle, ref WindowPlacement wp);

    public static void Main()
    {
       IntPtr window = GetForegroundWindow();
       WindowPlacement wp = new WindowPlacement();
       wp.length = (uint)Marshal.SizeOf(wp);
       bool result = GetWindowPlacement(window, ref wp);
       if (result)
       {
            Console.WriteLine(wp);
       }
    }
}
```

此示例使用 `Marshal.SizeOf()`，该方法将返回实例在封送处理后的本机端大小。这在调用许多 Windows 函数时非常有用。

## 固定大小缓冲区

C 语言应用程序通常使用固定大小缓冲区在内存和磁盘上存储数据。诸如 `int` 或 `char` 等基本类型的固定大小缓冲区非常容易且快速地填充；可以使用 C 运行时 `memcpy` 函数（或等效函数）将填充整个缓冲区所需的数据复制到整个缓冲区上。访问固定大小缓冲区的简单性和速度是以代码正确性和安全性为巨大代价的，并且固定大小缓冲区是许多严重安全漏洞的臭名昭著的根源，³ 这就是 .NET 使用不同模型的原因。

在 .NET 模型中，对缓冲区中所有元素的访问都经过检查，并且由于数组是引用类型，因此声明为结构一部分的数组实际上并不存在于结构内部。相反，对数组的引用被放置在结构内部，该引用指向堆上数组的位置。这意味着 `memcpy` 或等效操作将不起作用（即使它是合法的），因为缓冲区内的内存在内存中没有正确布局。

Windows API 函数 `GetVersionEx` 是使用固定大小缓冲区的 API 的一个很好的例子。传递给该函数的单个参数是指向 `OSVERSIONINFO` 结构的指针，该结构在 C 中定义如下：

```c
typedef struct _OSVERSIONINFO {
    DWORD dwOSVersionInfoSize;
    DWORD dwMajorVersion;
    DWORD dwMinorVersion;
    DWORD dwBuildNumber;
    DWORD dwPlatformId;
    TCHAR szCSDVersion[128];
} OSVERSIONINFO;
```

在 C# 中可以表示如下：

```csharp
unsafe struct OsVersionInfo
{
    public uint OsVersionInfoSize;
    public uint MajorVersion;
    public uint MinorVersion;
    public uint BuildNumber;
    public uint PlatformId;
    public fixed byte ServicePackVersion[128];
}

class OsVersionInfoTest
{
    [DllImport("Kernel32.dll", EntryPoint="GetVersionEx")]
    static extern bool GetVersion(ref OsVersionInfo lpVersionInfo);

    unsafe public static void Main()
    {
       OsVersionInfo versionInfo = new OsVersionInfo();
       versionInfo.OsVersionInfoSize = (uint) Marshal.SizeOf(versionInfo);
       bool res = GetVersion(ref versionInfo);
```

```
Console.WriteLine(Marshal.PtrToStringAnsi(new IntPtr(versionInfo.ServicePackVersion)));
```

与所有不安全代码一样，这存在风险，如果内存块的大小没有正确对齐，就可能导致应用程序崩溃和安全漏洞。

对于字符数组，运行时可以自动处理内联数组的创建。这个`OsVersionInfo`的定义更简洁，使用起来也更简单。

```
unsafe struct OsVersionInfo
{
    public uint OsVersionInfoSize;
    public uint MajorVersion;
    public uint MinorVersion;
    public uint BuildNumber;
    public uint PlatformId;
    [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 128)]
    public string ServicePackVersion;
}
```

## 连接到 Windows 回调

Win32 API 有时会使用回调函数来异步地将信息传回给调用者。在 C#（以及公共语言运行时）中，与回调函数最接近的类比是委托，因此运行时互操作层可以将委托映射到回调。以下是一个针对 `SetConsoleHandler()` API（用于捕获 Ctrl+C 的 API）的示例：

```
using System;
using System.Threading;
using System.Runtime.InteropServices;

class ConsoleCtrl
{
    public enum ConsoleEvent
    {
       CTRL_C = 0,       // 来自 wincom.h
       CTRL_BREAK = 1,
       CTRL_CLOSE = 2,
       CTRL_LOGOFF = 5,
       CTRL_SHUTDOWN = 6
    }
    public delegate void ControlEventHandler(ConsoleEvent consoleEvent);
    public event ControlEventHandler ControlEvent;
    // 保存委托，防止垃圾回收器回收它。
    ControlEventHandler eventHandler;
    public ConsoleCtrl()
    {
            // 将其保存到私有变量中，防止垃圾回收器回收它...
       eventHandler = new ControlEventHandler(Handler);
       SetConsoleCtrlHandler(eventHandler, true);
    }
    private void Handler(ConsoleEvent consoleEvent)
    {
       if (ControlEvent != null)
            ControlEvent(consoleEvent);
    }
    [DllImport("kernel32.dll")]
    static extern bool SetConsoleCtrlHandler(ControlEventHandler e, bool add);
}

class Test
{
    public static void MyHandler(ConsoleCtrl.ConsoleEvent consoleEvent)
    {
       Console.WriteLine("事件: {0}", consoleEvent);
    }
    public static void Main()
    {
       ConsoleCtrl cc = new ConsoleCtrl();
       cc.ControlEvent += new ConsoleCtrl.ControlEventHandler(MyHandler);
       Console.WriteLine("输入 'E' 退出");
       Thread.Sleep(15000); // 休眠 15 秒
    }
}
```

`ConsoleCtrl`类封装了 API 函数。它定义了一个与 Win32 回调函数签名匹配的委托，然后将其用作传递给 Win32 函数的类型。它公开了一个事件，其他类可以挂钩到该事件上。

此示例的一个微妙之处与以下代码行有关：

```
ControlEventHandler eventHandler;
```

# 运行时行为警告

运行时会自动防止在函数执行期间回收传递给 `DllImport` 函数的任何参数，但运行时无法知道该指针需要一直保留。如果委托没有存储在垃圾回收器可以找到的位置，那么下次垃圾回收器运行时，它就会被回收。如果你忘记这样做，你的代码很可能会在将来的某个时刻崩溃。

## Marshal 类

`Marshal` 类提供了一组方法，可用于分配不同类型的非托管内存、在非托管内存之间复制数据，以及直接与 COM 交互。

## 设计指南

以下指南可用于决定使用哪种互操作方法以及如何使用它。

### C# 还是 C++？

与现有 C 库进行互操作的两种选择是：使用平台调用（即 `DllImport`）直接从 C# 调用函数，以及使用 Visual C++/CLI 类将 C 函数封装在一个良好的托管类中。

哪个是更好的选择取决于所调用的接口。通过使其工作所需的工作量很容易判断。如果很简单，那么用 C# 实现很容易。如果你多次问自己“如何在 C# 中做到这一点？”，或者开始使用大量不安全代码，那么使用托管扩展可能是一个更好的选择。对于复杂的接口尤其如此，例如结构包含指向其他结构的指针，或者结构的大小不固定。

在这种情况下，你需要从 C 风格的操作方式转换为 .NET 托管风格的操作方式。这可能涉及从联合中获取值，或遍历可变大小的结构，然后将值放入集合类中的相应变量中。在 C++ 中执行此类操作比在 C# 中容易得多，而且你可能已经有可用的 C++ 代码，可以将其作为 C# 代码的基础。

### 封送处理最佳实践

在将函数导入 C# 时，请考虑以下最佳实践：

*   通常，数据封送处理层会做正确的事情。选择最接近你所需类型的类型。
*   对于不透明类型（如指针），如果你真正关心的只是变量的大小，请使用适当的 `SafeHandle` 派生类（或 `IntPtr.Zero`），如果你只需要传递一个空句柄。
*   要控制数据封送处理，请使用 `MarshalAs` 属性。这最常用于控制字符串封送处理。
*   不要为参数使用指针类型，而应使用 `ref` 或 `out` 来定义它。
*   阅读 .NET Framework 开发人员规范中的“数据封送规范”部分。
*   如果情况变得复杂，请改用 C++/CLI。改用 C++/CLI 的范围可以从编写一个小的包装器（然后从 C# 调用）到在应用程序的大部分中使用 C++/CLI。最佳技术取决于可用开发人员的技能组合。

¹ 这些有时被称为*主互操作程序集* (PIA)。

² 这也可用于创建 C 风格的联合。

³ 如果你能让代码写入固定大小缓冲区的末尾之外，你通常可以更改它执行的代码。

---

# 第 38 章 .NET 基类库概述

.NET 基类库 (BCL) 包含许多通常在特定语言运行时库中找到的函数。因此，了解 BCL 中有哪些类可用非常重要。

## 数字格式设置

数字类型通过该数据类型的 `Format()` 成员函数进行格式化。可以直接调用此函数，也可以通过 `String.Format()`（它会调用每个数据类型的 `Format()` 函数）或 `Console.WriteLine()`（它会调用 `String.Format()`）来调用。

本章后面的“自定义对象格式化”一节将讨论如何为用户定义的对象添加格式。本节讨论的是如何对内置类型进行格式化。

指定数字格式有两种方法。可以使用标准格式字符串将数字类型转换为特定的字符串表示形式。如果希望对输出进行更精细的控制，则可以使用自定义格式字符串。

### 标准格式字符串

标准格式字符串由一个指定格式的字符组成，后跟一个指定精度的数字序列。表 38-1 中列出了支持的格式。

**表 38-1. 标准格式字符串**

| 格式字符 | 说明 |
| --- | --- |
| `C`, `c` | 货币 |
| `D`, `d` | 十进制 |
| `E`, `e` | 科学计数法（指数） |
| `F`, `f` | 定点数 |
| `G`, `g` | 常规 |
| `N`, `n` | 数字 |
| `R`, `r` | 往返转换 |
| `X`, `x` | 十六进制 |

#### 货币

货币格式字符串将数值转换为包含特定区域货币金额的字符串。默认情况下，格式信息由当前区域决定，但可以通过传递一个 `NumberFormatInfo` 对象来更改。例如：

```csharp
Console.WriteLine("{0:C}", 33345.8977);
Console.WriteLine("{0:C}", -33345.8977);
```

将输出：

```
$33,345.90
($33,345.90)
```

`C` 后面的整数指定要使用的小数位数；如果省略该整数，则使用两位小数。

#### 十进制

十进制格式字符串将数值转换为整数。最小位数由精度说明符决定。结果会在左侧补零以达到所需的位数。例如：

```csharp
Console.WriteLine("{0:D}", 33345);
Console.WriteLine("{0:D7}", 33345);
```

将输出：

```
33345
0033345
```

#### 科学计数法（指数）

科学计数法（指数）格式字符串将值转换为以下形式的字符串：

```
m.dddE+xxx
```

小数点前始终有一位数字，小数位数由精度说明符指定，默认使用六位。格式说明符控制输出中显示的是 `E` 还是 `e`。例如：

```csharp
Console.WriteLine("{0:E}", 33345.8977);
Console.WriteLine("{0:E10}", 33345.8977);
Console.WriteLine("{0:e4}", 33345.8977);
```

将输出：

```
3.334590E+004
3.3345897700E+004
3.3346e+004
```

#### 定点数

定点数格式字符串将值转换为字符串，小数点后的位数由精度说明符指定。如果省略精度说明符，则使用两位小数。例如：

```csharp
Console.WriteLine("{0:F}", 33345.8977);
Console.WriteLine("{0:F0}", 33345.8977);
Console.WriteLine("{0:F5}", 33345.8977);
```

将输出：

```
33345.90
33346
33345.89770
```

#### 常规

常规格式字符串将值转换为定点数或科学计数法格式，以更紧凑的格式为准。例如：

```csharp
Console.WriteLine("{0:G}", 33345.8977);
Console.WriteLine("{0:G7}", 33345.8977);
Console.WriteLine("{0:G4}", 33345.8977);
```

将输出：

```
33345.8977
33345.9
3.335E+04
```

#### 数字

数字格式字符串将值转换为带有千位分隔符的数字，如下所示：

```
12,345.11
```

默认情况下，数字格式化为小数点右侧有两位数字。这可以通过在格式说明符后指定位数来控制。例如：

```csharp
Console.WriteLine("{0:N}", 33345.8977);
Console.WriteLine("{0:N4}", 33345.8977);
```

将输出：

```
33,345.90
33,345.8977
```

可以通过向 `Format()` 函数传递一个 `NumberFormatInfo` 对象来控制用于小数点的字符。

#### 往返转换

考虑以下代码：

```csharp
class RoundTrip
{
    public static void Main()
    {
        Random random = new Random();
        while (true)
        {
            double value = random.NextDouble();
            if (value != ToStringAndBack(value))
            {
                Console.WriteLine("Different: {0}", value);
            }
        }
    }
    public static double ToStringAndBack(double value)
    {
        string valueAsString = value.ToString();
        return Double.Parse(valueAsString);
    }
}
```

## 介绍

`ToStringAndBack()` 方法将一个 `double` 值转换为文本，然后再将其转换回 `double`。这与将 `double` 值写入文件然后再读回的操作相同。这段代码会向控制台输出任何内容吗？

令人惊讶的答案是“会”。`double` 类型使用 IEEE 754 浮点表示法¹，这种表示法存储了接近（但不完全）16 位十进制数字。当你将 `double` 转换为字符串时，转换例程只会返回它确信正确的 15 位精度，额外的位会丢失。

如果你需要保留精确的数值，可以使用 `R` 格式。

```csharp
string valueAsString = value.ToString("R");
```

这可以确保读回的值与保存的值完全相同²。

![image](img/sq.jpg) **注意**  如果你在进行数值计算，这种精度损失可能很重要。有关此问题及浮点数其他属性的更多信息，请在线搜索“*每个计算机科学家都应该了解的浮点运算知识*”。

## 十六进制

十六进制格式字符串将值转换为十六进制格式。最小位数由精度说明符设置；数字将用零填充到该宽度。

使用 `X` 将导致转换后的值中出现大写字母；使用 `x` 将导致小写字母。例如：

```csharp
Console.WriteLine("{0:X}", 255);
Console.WriteLine("{0:x8}", 1456);
```

将输出：

```
FF
000005b0
```

## NumberFormatInfo

`NumberFormatInfo` 类用于控制数字的格式化。通过设置此类中的属性，程序员可以控制货币符号、小数分隔符以及其他格式化属性。

## 自定义格式字符串

当标准格式字符串无法满足需求时，可以使用自定义格式字符串来获得对转换过程的更多控制。在自定义格式字符串中，特殊字符构成一个模板，数字将按照该模板进行格式化。格式字符串中任何没有特殊含义的字符都会原样复制到输出中。表 38-2 描述了可用的自定义字符串。

表 38-2. 自定义格式字符串

| 字符 | 说明 | 结果 |
| --- | --- | --- |
| `0` | 显示零占位符 | 如果数字的位数少于格式中零的个数，则显示前导零。 |
| `#` | 显示数字占位符 | 仅对有效数字用数字替换 `#`。 |
| `.` | 小数点 | 显示小数点。 |
| `,` | 组分隔符和乘数 | 分隔数字组，例如 1,000。当放在数字后面时，将其除以 1,000。 |
| `%` | 显示%符号 | 显示百分号。 |
| `;` | 节分隔符 | 对正数、负数和零值使用不同的格式。 |

### 数字或零占位符

零（`0`）字符用作数字或零占位符。如果数值在格式字符串中 `0` 出现的位置有数字，则该数字会出现在结果中。如果没有，则该位置会出现一个零。例如：

```csharp
Console.WriteLine("{0:000}", 55);
Console.WriteLine("{0:000}", 1456);
```

将输出：

```
055
1456
```

### 数字或空格占位符

井号（`#`）字符用作数字或空格占位符。其功能与 `0` 占位符完全相同，区别在于如果该位置没有数字，则该字符会被省略。以下示例：

```csharp
Console.WriteLine("{0:#####}", 255);
Console.WriteLine("{0:#####}", 1456);
Console.WriteLine("{0:###}", 32767);
```

将输出：

```
255
1456
32767
```

### 小数点

格式字符串中出现的第一个句点（`.`）字符决定了结果中小数分隔符的位置。格式化字符串中用作小数分隔符的字符由 `NumberFormatInfo` 实例控制。以下示例：

```csharp
Console.WriteLine("{0:#####.000}", 75928.3);
Console.WriteLine("{0:##.000}", 1456.456456);
```

将输出：

```
75928.300
1456.456
```

### 组分隔符

逗号（`,`）字符用作组分隔符。如果逗号出现在显示数字占位符的中间且位于小数点（如果存在）的左侧，则会在字符串中插入一个组分隔符。格式化字符串中使用的字符以及分组数字的数量由 `NumberFormatInfo` 实例控制。以下示例：

```csharp
Console.WriteLine("{0:##,###}", 2555634323);
Console.WriteLine("{0:##,000.000}", 14563553.593993);
Console.WriteLine("{0:#,#.000}", 14563553.593993);
```

将输出：

```
2,555,634,323
14,563,553.594
14,563,553.594
```

### 数字预缩放

逗号（`,`）字符也可用于指示应对数字进行预缩放。在这种用法中，逗号必须直接位于小数点之前或格式字符串的末尾。

对于此位置出现的每个逗号，数字在格式化之前都会除以 1,000。以下示例：

```csharp
Console.WriteLine("{0:000,.##}", 158847);
Console.WriteLine("{0:000,,,.###}", 1593833);
```

将输出：

```
158.85
000.002
```

### 百分比表示法

百分号（`%`）字符用于指示要显示的数字应以百分比形式显示。该数字在格式化之前会乘以 100。以下示例：

```csharp
Console.WriteLine("{0:##.000 %}", 0.89144);
Console.WriteLine("{0:00 %}", 0.01285);
```

将输出：

```
89.144 %
01 %
```

### 指数表示法

当 `E+0`、`E-0`、`e+0` 或 `e-0` 直接出现在 `#` 或 `0` 占位符之后的格式字符串中时，数字将以指数表示法格式化。指数中的位数由指数说明符中出现的 `0` 占位符数量控制。`E` 或 `e` 会直接复制到格式化字符串中，`+` 表示该位置将出现加号或减号，而减号表示仅当数字为负数时该位置才有字符。以下示例：

```csharp
Console.WriteLine("{0:###.000E-00}", 3.1415533E+04);
Console.WriteLine("{0:#.0000000E+000}", 2.553939939E+101);
```

将输出：

```
314.155E-02
2.5539399E+101
```

### 节分隔符

分号（`;`）字符用于根据数字是正数、负数还是零来指定不同的格式字符串。如果只有两个节，则第一个节适用于正数和零值，第二个节适用于负数值。如果有三个节，则它们分别适用于正值、负值和零值。以下示例：

```csharp
Console.WriteLine("{0:###.00;0;(###.00)}", -456.55);
Console.WriteLine("{0:###.00;0;(###.00)}", 0);
Console.WriteLine("{0:###.00;0;(###.00)}", 456.55);
```

将输出：

```
(456.55)
0
456.55
```

### 转义与字面量

反斜杠（`\`）字符可用于转义字符，使其不被解释为格式化字符。由于反斜杠在 C# 字面量中已有含义，因此使用逐字字面量语法指定字符串会更简单；否则，需要在输出字符串中使用双反斜杠（`\\`）来生成单个反斜杠。

可以通过将未解释的字符括在单引号中来指定它们；这可能比使用反斜杠字符更方便。以下示例：

```csharp
Console.WriteLine("{0:###\\#}", 255);
Console.WriteLine(@"{0:###\#}", 255);
Console.WriteLine("{0:###'#0 %;'}", 1456);
```

将输出：

```
255#
255#
1456#0 %;
```

# 日期和时间格式化

`DateTime`类提供了灵活的格式化选项。可以指定多个单字符格式，并且也支持自定义格式化。表 38-3 指定了标准的`DateTime`格式。

## 表 38-3. 日期和时间格式

| 字符 | 模式 | 描述 |
| --- | --- | --- |
| `D` | MM/dd/yyyy | 短日期模式 |
| `D` | dddd, MMMM dd, yyy | 长日期模式 |
| `F` | dddd, MMMM dd, YYYY HH:mm | 完整（长日期 + 短时间） |
| `F` | dddd, MMMM dd, yyyy HH:mm:ss | 完整日期时间模式（长日期 + 长时间） |
| `G` | MM/dd/yyyy HH:mm | 常规（短日期 + 短时间） |
| `G` | MM/dd/yyyy HH:mm:ss | 常规（短日期 + 长时间） |
| `m`, `M` | MMMM dd | 月日模式 |
| `r`, `R` | ddd, dd MMM yy HH':'mm':'ss 'GMT' | RFC1123 模式 |
| `S` | yyyy-MM-dd HH:mm:ss | 可排序日期时间模式（ISO 8601） |
| `S` | YYYY-mm-DD hh:MM:SS GMT | 带时区信息的可排序模式 |
| `T` | HH:mm | 短时间模式 |
| `T` | HH:mm:ss | 长时间模式 |
| `U` | yyyy-MM-dd HH:mm:ss | 与`s`相同，但使用世界时而非本地时间 |
| `U` | dddd, MMMM dd, yyyy HH:mm:ss | 通用可排序日期时间模式 |

## 自定义 DateTime 格式

表 38-4 列出了可用于构建自定义格式的模式。

### 表 38-4. 自定义日期格式

| 模式 | 描述 |
| --- | --- |
| `D` | 月份中的日期，以数字表示，个位数日期无前导零 |
| `Dd` | 月份中的日期，以数字表示，个位数日期有前导零 |
| `Ddd` | 星期几，以三个字母的缩写表示 |
| `dddd` | 星期几，以完整名称表示 |
| `M` | 月份，以数字表示，个位数月份无前导零 |
| `MM` | 月份，以数字表示，有前导零 |
| `MMM` | 月份，以三个字母的缩写表示 |
| `MMMM` | 月份，以完整名称表示 |
| `Y` | 年份的最后两位数字，无前导零 |
| `Yy` | 年份的最后两位数字，有前导零 |
| `Yyyy` | 由四位数字表示的年份 |

日和月份名称由`DateTimeFormatInfo`类中的相应字段确定。

## 自定义对象格式化

前面的示例通过重写`ToString()`函数来提供函数的字符串表示形式。对象可以通过定义`IFormattable`接口，然后根据函数的字符串更改表示形式来提供不同的格式。

例如，一个`employee`类可以使用不同的格式字符串添加附加信息。以下示例：

```csharp
using System;

class Employee: IFormattable
{
    public Employee(int id, string firstName, string lastName)
    {
       m_id = id;
       m_firstName = firstName;
       m_lastName = lastName;
    }
    public string ToString (string format, IFormatProvider fp)
    {
       if ((format != null) && (format.Equals("F")))
       {
            return String.Format("{0}: {1}, {2}",
                m_id, m_lastName, m_firstName);
       }
       else
       {
            return(m_id.ToString(format, fp));
       }
    }
    int m_id;
    string m_firstName;
    string m_lastName;
}

class Test
{
    public static void Main()
    {
       Employee fred = new Employee(123, "Fred", "Morthwaite");
       Console.WriteLine("No format: {0}", fred);
       Console.WriteLine("Full format: {0:F}", fred);
    }
}
```

将产生以下输出：

```
No format: 123
Full format: 123: Morthwaite, Fred
```

`ToString()`函数会查找`F`格式。如果找到，它会输出完整信息。如果未找到，它会使用对象的默认格式。

`Main()` 函数在第二个 `WriteLine()` 调用中传递了格式标志。

## 数值解析

数值通过数值数据类型提供的 `Parse()` 方法进行解析。可以传递 `NumberStyles` 类的标志来指定允许哪些样式，也可以传递 `NumberFormatInfo` 实例来控制解析过程。

如果指定了 `NumberStyles.Any` 样式，则任何由标准格式说明符（十六进制除外）生成的数字字符串都能保证被正确解析。示例如下：

```csharp
using System;

class Test
{
    public static void Main()
    {
       int value = Int32.Parse("99953");
       double dval = Double.Parse("1.3433E + 35");
       Console.WriteLine("{0}", value);
       Console.WriteLine("{0}", dval);
    }
}
```

将产生以下输出：

```
1.3433E35
```

### 使用 TryParse 避免异常

如果输入字符串很可能包含无效字符，这意味着 `Parse()` 将无法转换为适当的类型并抛出异常，则应改用 `TryParse()` 方法。如果输入无法成功转换，`TryParse()` 不会抛出异常，而是返回一个 `boolean` 值来表示转换是否成功，并将转换结果作为 `out` 参数返回。

```csharp
Console.WriteLine("Please enter an integer and press Enter");
int numberEntered;
while(!int.TryParse(Console.ReadLine(), out numberEntered))
{
    Console.WriteLine("Please try again");
}
Console.WriteLine("You entered " + numberEntered.ToString());
```

# 输入与输出

.NET 公共语言运行时在 `System.IO` 命名空间中提供了 I/O 函数。该命名空间包含用于执行 I/O 操作以及其他 I/O 相关功能（如目录遍历、文件监视等）的类。

读写操作通过 `Stream` 类完成，该类仅描述如何从某种后备存储读取字节以及向其写入字节。`Stream` 是一个抽象类，因此实际中会使用从 `Stream` 派生的类。表 38-5 列出了可用的流类。

**表 38-5. 基本的 .NET 流类**

| 类 | 描述 |
| --- | --- |
| `FileStream` | 磁盘文件上的流 |
| `MemoryStream` | 存储在内存中的流 |
| `NetworkStream` | 网络连接上的流 |
| `BufferedStream` | 在另一个流之上实现缓冲区 |
| `GZipStream` | 能够使用 GZip（RFC 1952）压缩或解压缩通过它的数据的流 |
| `DeflateStream` | 能够使用 LZW77（RFC 1951）压缩或解压缩通过它的数据的流 |

除了 `BufferedStream`、`GZipStream` 和 `DeflateStream`（它们位于另一个流之上）之外，每个流都定义了写入数据的去向。

`Stream` 类提供了在字节级别进行同步和异步读写的原始函数。然而，通常更希望在流之上有一个更高级别的接口，并且根据所需的最终格式，可以选择几个现成的接口。

## 二进制

`BinaryReader` 和 `BinaryWriter` 类用于以二进制（或原始）格式读写值。例如，可以使用 `BinaryWriter` 写入一个 `int`，然后写入一个 `float`，再写入另一个 `int`。这些类在流上操作。

## 文本

`TextReader` 和 `TextWriter` 抽象类定义了文本的读写方式。它们允许对字符、行、块等进行操作。`TextReader` 有两种不同的实现。

名称有些奇怪的 `StreamWriter` 类用于“常规”I/O（打开文件，读取行），并在 `Stream` 上操作。

`StringReader` 和 `StringWriter` 类可用于从字符串中读写数据。

## XML

`XmlTextReader` 和 `XmlTextWriter` 类用于读写 XML。它们在设计上与 `TextReader` 和 `TextWriter` 类似，但由于它们处理的是 XML 实体而非文本，因此并不从这些类派生。它们是用于从头创建或解码 XML 的低级类。有关处理 XML 的更多信息，请参见第 29 章。

## 串行端口

可以使用 `System.IO.Ports` 命名空间中的 `SerialPort` 类访问机器上的串行端口。`SerialPort` 类允许设置波特率、奇偶校验和超时等属性。`SerialPort` 提供了直接访问流经端口的数据的方法，并且还支持基于流的访问，因此可以使用诸如 `BufferedStream` 之类的辅助流或异步操作。

此示例展示了直接方法和基于流的方法：

```csharp
using System.IO.Ports;

...

byte[] buffer = new byte[256];

using (SerialPort sp = new SerialPort("COM1", 19200))
{
    sp.Open();
    //直接读取
    sp.Read(buffer, 0, (int)buffer.Length);
    //使用流读取
    sp.BaseStream.Read(buffer, 0, (int)buffer.Length);
}
```

## 写入文件

使用 `File` 和 `StreamWriter`³ 类可以轻松创建文件。

```csharp
using (StreamWriter writer = File.CreateText("output.txt"))
{
    writer.WriteLine("{0} {1}", "test", 55);
}
```

## 读取文件

读取文件也很简单；这次你将使用 `File` 和 `StreamReader` 类。

```csharp
using (StreamReader reader = File.OpenText("output.txt"))
{
    string line = reader.ReadLine();
    Console.WriteLine(line);
}
```

## 遍历目录

此示例演示如何遍历目录结构。它定义了一个 `DirectoryWalker` 类，该类接受要为每个目录和文件调用的委托以及要遍历的路径。

```csharp
public static class DirectoryWalker
{
    public static void DoWalk(
       Action <DirectoryInfo, int> directoryCallback,
       Action <FileInfo, int> fileCallback,
       string rootDirectory)
    {
       DoWalk(
            directoryCallback,
            fileCallback,
            new DirectoryInfo(rootDirectory),
            0);
    }

    static void DoWalk(
       Action <DirectoryInfo, int> directoryCallback,
       Action <FileInfo, int> fileCallback,
       DirectoryInfo dir,
       int level)
    {
       foreach (FileInfo file in dir.EnumerateFiles())
       {
            if (fileCallback != null)
            {
                fileCallback(file, level);
            }
       }

       foreach (DirectoryInfo directory in dir.EnumerateDirectories())
       {
            if (directoryCallback != null)
            {
                directoryCallback(directory, level);
            }

            DoWalk(directoryCallback, fileCallback, directory, level + 1);
       }
    }
}

public class DirectoryWalkerTest
{
    public static void PrintDir(DirectoryInfo d, int level)
    {
       Console.WriteLine(new string(' ', level * 2));
       Console.WriteLine("Dir: {0}", d.FullName);
    }

    public static void PrintFile(FileInfo f, int level)
    {
       Console.WriteLine(new string(' ', level * 2));
       Console.WriteLine("File: {0}", f.FullName);
    }

    public static void Main()
    {
       DirectoryWalker.DoWalk(
            PrintDir,
            PrintFile,
            "..");
    }
}
```

## 启动进程

.NET BCL 提供了 `Process` 类，用于启动进程。以下示例演示如何启动记事本：

```csharp
using System.Diagnostics;

class Test
{
    public static void Main()
    {
       ProcessStartInfo startInfo = new ProcessStartInfo();
       startInfo.FileName = "notepad.exe";
       startInfo.Arguments = "process.cs";
       Process.Start(startInfo);
    }
}
```

# C# 进程控制与序列化

## 进程控制

启动进程时使用的参数包含在 `ProcessStartInfo` 对象中。

### 重定向进程输出

有时获取进程的输出很有用。这可以通过以下代码实现：

```csharp
using System;
using System.Diagnostics;

class Test
{
    public static void Main()
    {
       Process process = new Process();
       process.StartInfo.FileName = "cmd.exe";
       process.StartInfo.Arguments = "/c dir *.cs";
       process.StartInfo.UseShellExecute = false;
       process.StartInfo.RedirectStandardOutput = true;
       process.Start();
       string output = process.StandardOutput.ReadToEnd();
       Console.WriteLine("Output:");
       Console.WriteLine(output);
    }
}
```

### 检测进程完成

也可以检测进程何时退出。

```csharp
using System;
using System.Diagnostics;

class Test
{
    static void ProcessDone(object sender, EventArgs e)
    {
       Console.WriteLine("Process Exited");
    }

    public static void Main()
    {
       Process process = new Process();
       process.StartInfo.FileName = "notepad.exe";
       process.StartInfo.Arguments = "process3.cs";
       process.EnableRaisingEvents = true;
       process.Exited += ProcessDone;
       process.Start();
       process.WaitForExit();
       Console.WriteLine("Back from WaitForExit()");
    }
}
```

此示例展示了检测进程完成的两种不同方式。当触发 `Exited` 事件时，会调用 `ProcessDone()` 函数；当进程完成时，`WaitForExit()` 函数也会返回。

## 序列化

序列化是运行时用于将对象持久化到某种存储中，或将其从一个位置传输到另一个位置的过程。

对象上的元数据信息包含了足够的信息供运行时序列化字段，但运行时需要一点帮助才能正确执行。

这种帮助通过两个属性提供。`[Serializable]` 属性用于将对象标记为可序列化。`[NonSerialized]` 属性可应用于字段或属性，以指示不应序列化它。如果它是缓存或派生值，这将非常有用。

以下示例有一个名为 `MyRow` 的容器类，其中包含 `MyElement` 类的元素。`MyElement` 中的 `cacheValue` 字段被标记为 `[NonSerialized]` 属性，以防止它被序列化。

在此示例中，`MyRow` 对象被序列化和反序列化为二进制格式：

```csharp
using System;
using System.IO;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.Serialization;
using System.Runtime.Serialization.Formatters.Binary;

[Serializable]
public class MyElement
{
    public MyElement(string name)
    {
       m_name = name;
       m_cacheValue = 15;
    }
    public override string ToString()
    {
       return String.Format("{0}: {1}", m_name, m_cacheValue);
    }
    string m_name;
    // 此字段不会被持久化。
    [NonSerialized]
    int m_cacheValue;
}

[Serializable]
public class MyRow
{
    public void Add(MyElement myElement)
    {
       m_elements.Add(myElement);
    }
    public override string ToString()
    {
       return String.Join(
            "\n",
            m_elements
                .Select(element => element.ToString())
                .ToList());
    }
    List<MyElement> m_elements = new List<MyElement>();
}

public class SerializationTest
{
    public static void Main()
    {
       MyRow row = new MyRow();
       row.Add(new MyElement("Gumby"));
       row.Add(new MyElement("Pokey"));
       Console.WriteLine("Initial value");
       Console.WriteLine("{0}", row);
       // 写入二进制文件，再读回
       using (Stream streamWriter = File.Create("MyRow.bin"))
       {
            BinaryFormatter binaryWriter = new BinaryFormatter();
            binaryWriter.Serialize(streamWriter, row);
       }
       MyRow rowBinary = null;
       using (Stream streamReader = File.OpenRead("MyRow.bin"))
       {
            BinaryFormatter binaryReader = new BinaryFormatter();
            rowBinary = (MyRow)binaryReader.Deserialize(streamReader);
       }
       Console.WriteLine("Values after binary serialization");
       Console.WriteLine("{0}", rowBinary);
    }
}
```

该示例产生以下输出：

```
Initial value
Gumby: 15
Pokey: 15
Values after binary serialization
Gumby: 0
Pokey: 0
```

字段 `cacheValue` 未被保留，因为它被标记为 `[NonSerialized]`。文件 `MyRow.Bin` 将包含二进制序列化结果。要序列化为 XML，请使用 `XmlSerializer` 类。

### 自定义序列化

如果标准序列化不能完全满足需求，或者无法提供足够的控制，类可以精确定义其序列化方式，如下例所示：

```csharp
using System;
using System.IO;
using System.Runtime.Serialization;
using System.Runtime.Serialization.Formatters.Binary;

[Serializable]
class Employee : ISerializable
{
    int m_id;
    string m_name;
    string m_address;
```

# .NET 序列化指南

## BinaryFormatter 自定义序列化

要执行自定义序列化，对象必须实现 `ISerializable` 接口。`GetObjectData()` 方法是该接口上的唯一方法。该方法的实现通过在每个值上调用 `AddValue()` 并传入字段名称和字段值来存储每个值。

要反序列化对象，运行时依赖于一个特殊的构造函数。此构造函数将调用适当的 get 函数来根据名称获取值。

尽管这种方法确实需要一些额外空间来存储名称，并且需要一点时间来查找它们，但它的版本控制非常好，允许添加新值而不会使现有存储文件失效。

```csharp
public class Employee : ISerializable
{
    private int m_id;
    private string m_name;
    private string m_address;

    public Employee(int id, string name, string address)
    {
        m_id = id;
        m_name = name;
        m_address = address;
    }

    public override string ToString()
    {
        return (String.Format("{0} {1} {2}", m_id, m_name, m_address));
    }

    protected Employee(SerializationInfo info, StreamingContext content)
    {
        m_id = info.GetInt32("id");
        m_name = info.GetString("name");
        m_address = info.GetString("address");
    }

    // 调用以保存对象数据...
    public void GetObjectData(SerializationInfo info, StreamingContext content)
    {
        info.AddValue("id", m_id);
        info.AddValue("name", m_name);
        info.AddValue("address", m_address);
    }
}

class CustomSerializationTest
{
    public static void Serialize(Employee employee, string filename)
    {
        using (Stream streamWrite = File.Create(filename))
        {
            IFormatter writer = new BinaryFormatter();
            writer.Serialize(streamWrite, employee);
        }
    }

    public static Employee Deserialize(string filename)
    {
        Employee employee = null;
        using (Stream streamRead = File.OpenRead(filename))
        {
            IFormatter reader = new BinaryFormatter();
            employee = (Employee)reader.Deserialize(streamRead);
        }
        return (employee);
    }

    public static void Main()
    {
        Employee employee = new Employee(15, "Fred", "Bedrock");
        Serialize(employee, "emp.dat");
        Employee employeeBack = Deserialize("emp.dat");
        Console.WriteLine("Employee: {0}", employeeBack);
    }
}
```

## XmlSerializer 序列化

`XmlSerializer` 类可用于将对象序列化为 XML 表示形式。以下是一个示例：

```csharp
public class Employee
{
    public string Name { get; set; }
    public Decimal Salary { get; set; }
    public DateTime DateOfBirth { get; set; }
}

public static void SaveEmployee()
{
    Employee employee = new Employee();
    employee.Name = "Peter";
    employee.Salary = 15123M;
    employee.DateOfBirth = DateTime.Parse("12/31/1994");
    XmlSerializer serializer = new XmlSerializer(typeof(Employee));
    using (Stream writeStream = File.OpenWrite("Employee.xml"))
    {
        serializer.Serialize(writeStream, employee);
    }
}
```

此代码将生成以下输出：

```xml
<?xml version="1.0"?>
<Employee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" >
  <Name> Peter</Name>
  <Salary> 15123</Salary>
  <DateOfBirth> 1994-12-31T00:00:00</DateOfBirth>
</Employee>
```

将对象读回同样简单。

```csharp
public static Employee LoadEmployee()
{
    XmlSerializer serializer = new XmlSerializer(typeof(Employee));
    using (Stream readStream = File.OpenRead("Employee.xml"))
    {
        return (Employee) serializer.Deserialize(readStream);
    }
}
```

### XmlSerializer 属性控制

`XmlSerializer` 类提供了对 XML 表示格式的大量控制。以下是一个示例：

```csharp
[XmlType(TypeName = "Employee2005")]
public class Employee
{
    [XmlElement("FullName")]
    public string Name { get; set; }

    [XmlAttribute("Salary")]
    public Decimal Salary { get; set; }

    public DateTime DateOfBirth { get; set; }

    [XmlIgnore]
    public int Weight { get; set; }
}
```

这些属性的效果如下：

*   `XmlType` 属性将 `Employee` 元素的名称更改为 `Employee2005`。
*   `XmlElement` 属性将 `Name` 属性的名称更改为 `FullName`。
*   `XmlAttribute` 属性将薪水保存为属性而不是元素。
*   `XmlIgnore` 属性在序列化期间跳过体重值。

以下是生成的 XML：

```xml
<?xml version="1.0"?>
<Employee2005 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" Salary="15123">
  <FullName> Peter</FullName>
  <DateOfBirth> 1994-12-31T00:00:00</DateOfBirth>
</Employee2005>
```

### XmlSerializer 还是 XElement？

读写 XML 可以通过使用 `XmlSerializer` 类或使用第 29 章中讨论的 `XElement` 类来完成。使用 `XmlSerializer` 通常稍微容易一些，但可能比使用 `XElement` 编写的相同代码更难理解。我的建议是，如果数据的目标是一个可以使用序列化属性轻松表达的类，则使用 `XmlSerializer`；对于其余场景，则使用 `XElement`。

### 读取网页

以下示例演示了如何使用 C#⁵ 获取网页：

```
using System;
using System.Net;
using System.IO;
using System.Text;
using System.Text.RegularExpressions;

static class PageFetcher
{
    public static string Fetch(string url)
    {
       WebRequest req = WebRequest.Create(new Uri(url));
       WebResponse resp = req.GetResponse();
       string contents = null;
       using (Stream stream = resp.GetResponseStream())
       using (StreamReader reader = new StreamReader(stream))
       {
            contents = reader.ReadToEnd();
       }
       return (contents);
    }
}

class WebPageTest
{
    public static void Main()
    {
       string page = PageFetcher.Fetch("http://www.microsoft.com");
       Console.WriteLine(page);
    }
}
```

### 访问环境设置

`System.Environment` 类可用于获取有关机器和环境的信息，如下例所示：

```
using System;
using System.Collections;

class EnvironmentTest
{
    public static void Main()
    {
       Console.WriteLine("Command Line: {0}", Environment.CommandLine);
       Console.WriteLine("Current Directory: {0}", Environment.CurrentDirectory);
       Console.WriteLine("Machine Name: {0}", Environment.MachineName);
       Console.WriteLine("Environment Variables");
       foreach (DictionaryEntry var in Environment.GetEnvironmentVariables())
       {
            Console.WriteLine("    {0}={1}", var.Key, var.Value);
       }
    }
}
```

¹ 实际上，几乎所有内容都使用 IEEE 754。

² *相同* 意味着“具有完全相同的位模式”。

³ 此时，您可能会问：“为什么我使用 `StreamWriter` 类读写文本文件？为什么我不使用 `TextWriter` 类？”很多人问过这个问题，答案是这只是框架中少数不幸的命名选择之一。

⁴ 如果您熟悉 Visual C++ 中 MFC 序列化的工作方式，那么这种方法会显得相当熟悉。

⁵ 有关此主题的更多信息，请参见第 35 章。

# 第 39 章

![image](img/frontdot.jpg)

## 深入 C#

本章将深入探讨你在使用 C# 时可能遇到的一些问题。其中涵盖了库/框架作者感兴趣的一些主题，例如样式指南和 XML 文档，同时还讨论了如何编写不安全代码以及 .NET 运行时的垃圾回收器是如何工作的。

### C# 样式

大多数语言都会形成一种惯用的表达方式。例如，在处理 C 字符串时，通常的惯用做法是使用指针算术而非数组引用。目前存在多种不同的 C# 指南，其中比较流行的是 .NET 文档中的“类库设计指南”部分。

![image](img/sq.jpg) **注意** 已发布的指南是为那些编写供其他团队和/或客户使用的类库的人设计的。如果你并非如此，那么其中一些指南并不适用。

本书中的示例均遵循这些指南，因此你应该已经相当熟悉了。.NET 公共语言运行时类和示例中也有许多例子。

#### 命名

有两种命名约定被使用。

*   **帕斯卡命名法** 将每个单词的首字母大写。
*   **驼峰命名法** 与帕斯卡命名法相同，但第一个单词的首字母不大写。

通常，帕斯卡命名法用于类外部可见的任何内容，例如类、枚举、方法等。但方法参数是个例外，它们使用驼峰命名法定义。

类的私有成员（例如字段）使用驼峰命名法定义。

命名方面还有其他一些约定。

*   避免在命名中使用常见关键字，以减少在其他语言中发生冲突的可能性。
*   事件类应以 `EventArgs` 结尾。
*   异常类应以 `Exception` 结尾。
*   接口应以 `I` 开头。
*   特性类应以 `Attribute` 结尾。

在 C# 代码中不鼓励使用匈牙利命名法（在变量名称前加上变量类型的前缀），因为关于变量的附加信息不如让代码更易读重要。例如，`strEmployeeName` 比 `employeeName` 更难阅读。¹

在字段开头添加 `m_` 或 `_` 来表示该字段属于某个实例，这类约定属于个人选择。

### 库作者指南

以下指南对于编写供他人使用的库的程序员来说非常有用。

#### 类命名

为了帮助防止不同公司提供的命名空间和类之间发生冲突，命名空间应使用 `CompanyName.TechnologyName` 约定来命名。例如，用于控制 X 射线激光器的类的完整名称可能如下所示：

```
AppliedEnergy.XRayLaser.Controller
```

### 不安全上下文

.NET 运行时的代码验证有许多好处。能够验证代码是类型安全的，不仅支持下载场景，还能防止许多常见的编程错误。

当处理二进制结构、与包含指针的 COM 对象通信，或者性能至关重要时，需要更多的控制权。在这些情况下，可以使用不安全代码。

*不安全* 仅仅意味着运行时无法验证该代码是否可以安全执行。因此，只有在程序集具有完全信任权限时才能执行，这意味着它不能在下载场景或任何其他缺乏完全信任权限的场景中使用。

以下是一个使用不安全代码快速复制结构数组的示例。被复制的结构是一个由 x 和 y 值组成的点结构。

有三个版本的函数用于克隆点数组。`ClonePointArray()` 是在不使用不安全特性的情况下编写的，只是逐个复制数组条目。第二个版本 `ClonePointArrayUnsafe()` 使用指针来遍历内存并进行复制。最后一个版本 `ClonePointArrayMemcpy()` 调用系统函数 `CopyMemory()` 来执行复制。

为了进行时间对比，我们对以下代码进行了性能检测：

```
public struct Point
{
    public Point(int x, int y)
    {
       m_x = x;
       m_y = y;
    }

    // 安全版本
    public static Point[] ClonePointArray(Point[] sourceArray)
    {
       Point[] result = new Point[sourceArray.Length];
       for (int index = 0; index < sourceArray.Length; index++)
       {
            result[index] = sourceArray[index];
       }
       return (result);
    }

    // 使用指针运算的非安全版本
    unsafe public static Point[] ClonePointArrayUnsafe(Point[] sourceArray)
    {
       Point[] result = new Point[sourceArray.Length];
       // sourceArray 和 result 被固定；在 fixed 块内，它们不会被垃圾回收器移动。
```

# XML 文档

保持文档与实际实现的同步始终是一个挑战。保持文档更新的方法之一是将文档作为源代码的一部分编写，然后将其提取到单独的文件中。

C# 支持基于 XML 的文档格式。编译器会验证 XML 格式是否正确，执行一些基于上下文的验证，添加一些只有编译器才能始终正确获取的信息，并将其写入单独的文件。

C# XML 支持可以分为两部分：编译器支持和文档约定。在编译器支持部分，有一些标签由编译器特殊处理，用于验证内容或符号查找。其余标签定义了 .NET 文档约定，并由编译器原封不动地传递。

## 编译器支持标签

编译器支持标签是编译器魔法的绝佳示例；它们使用只有编译器才知道的信息进行处理。以下示例说明了支持标签的用法：

```csharp
// file: employee.cs

using System;

namespace Payroll
{
    /// <summary>
    /// Employee 类保存员工的数据。
    /// 此类包含一个 <see cref="String">string</see>
    /// </summary>
    public class Employee
    {
        /// <summary>
        /// Employee 实例的构造函数。请注意
        /// <paramref name="name">name2</paramref> 是一个字符串。
        /// </summary>
        /// <param name="id">员工 ID 号</param>
        /// <param name="name">员工姓名</param>
        public Employee(int id, string name)
        {
            m_id = id;
            m_name = name;
        }

        /// <summary>
        /// 员工实例的无参数构造函数
        /// </summary>
        /// <remarks>
        /// <seealso cref="Employee(int, string)">Employee(int, string)</seealso>
```

计时函数使用委托来描述克隆函数，以便它可以调用任意一个克隆函数。

与任何基准测试一样，内存的初始状态非常重要。为了控制这一因素，`TimeFunction()` 对每个方法执行五次，并只输出最短的时间。通常，第一次迭代较慢，因为 CPU 缓存尚未就绪，后续时间会更快。

该程序使用不同的 `Points` 和 `Iterations` 值运行了多次。表 39-1 总结了结果。

表 39-1. 数组复制计时

![image](img/Table39-01.jpg)

对于小型数组，调用 `CopyMemory()` 的开销（涉及互操作转换）使其速度较慢。对于中型数组，它更快，而对于大型数组，两者速度不相上下。

这里的要点是，非安全代码并不总是更快，因此如果你考虑使用它，请务必衡量性能。它会因场景而异，也会因机器而异。

```csharp
public class Point
{
    int m_x;
    int m_y;

    public override string ToString()
    {
        return (String.Format("({0}, {1})", m_x, m_y));
    }

    // 从 kernel32 导入 CopyMemory
    [DllImport("kernel32.dll")]
    unsafe public static extern void
    CopyMemory(void* dest, void* src, int length);

    // 调用 CopyMemory() 的非安全版本
    unsafe public static Point[] ClonePointArrayCopyMemory(Point[] sourceArray)
    {
        Point[] result = new Point[sourceArray.Length];
        fixed (Point* src = sourceArray, dest = result)
        {
            CopyMemory(dest, src, sourceArray.Length * sizeof(Point));
        }
        return (result);
    }

    // ... (其他方法定义，例如 ClonePointArrayUnsafe, ClonePointArray)
}

class Test
{
    const int Iterations = 20000;    // 复制次数
    const int Points = 1000;         // 数组中的点数
    const int TimeCount = 5;         // 计时次数

    public delegate Point[] CloneFunction(Point[] sourceArray);

    public static void TimeFunction(Point[] sourceArray,
        CloneFunction cloneFunction, string label)
    {
        Point[] result = null;
        TimeSpan minimumElapsedTime = TimeSpan.MaxValue;
        Stopwatch stopwatch = new Stopwatch();

        // 将整个复制过程执行 TimeCount 次，找出最快时间
        for (int retry = 0; retry < TimeCount; retry++)
        {
            stopwatch.Start();
            for (int iteration = 0; iteration < Iterations; iteration++)
            {
                result = cloneFunction(sourceArray);
            }
            stopwatch.Stop();
            if (stopwatch.Elapsed < minimumElapsedTime)
            {
                minimumElapsedTime = stopwatch.Elapsed;
            }
        }
        Console.WriteLine("{0}: {1} seconds", label, minimumElapsedTime);
    }

    public static void Main()
    {
        Console.WriteLine("Points, Iterations: {0} {1}", Points, Iterations);

        Point[] sourceArray = new Point[Points];
        for (int index = 0; index < Points; index++)
        {
            sourceArray[index] = new Point(3, 5);
        }

        TimeFunction(sourceArray, Point.ClonePointArrayCopyMemory, "Memcpy");
        TimeFunction(sourceArray, Point.ClonePointArrayUnsafe, "Unsafe");
        TimeFunction(sourceArray, Point.ClonePointArray, "Baseline");
    }
}
```

# C# XML 文档处理

## 编译器处理

编译器对四个文档标签执行特殊处理。对于 `param` 和 `paramref` 标签，它会验证标签内引用的名称是否是函数的参数名称。

对于 `see` 和 `seealso` 标签，它会获取 `cref` 属性中传递的名称，并使用标识符查找规则进行查找，以便将名称解析为完全限定名称。然后，它会在名称前面放置一个代码，以指示该名称所指的内容。例如，以下内容：

```
<see cref="String">
```

变为：

```
<see cref="T:System.String">
```

`String` 解析为 `System.String` 类，而 `T:` 表示它是一个类型。

`seealso` 标签以类似方式处理。以下内容：

```
<seealso cref="Employee(int, string)">
```

变为：

```
<seealso cref="M:Payroll.Employee.#ctor(System.Int32,System.String)">
```

该引用指向一个构造函数方法，其第一个参数为 `int`，第二个参数为 `string`。

除了上述转换之外，编译器还会将每个代码元素的 XML 信息包装在一个 `member` 标签中，该标签使用相同的编码指定成员的名称。这允许后处理工具轻松地将成员与对成员的引用匹配起来。

上述示例生成的 XML 文件如下（进行了少量换行）：

```
<?xml version="1.0"?>
<doc>
    <assembly>
       <name>employee</name>
    </assembly>
    <members>
       <member name="T:Payroll.Employee">
            <summary>
            Employee 类用于保存员工数据。
            该类包含一个 <see cref="T:System.String">字符串</see>
            </summary>
       </member>
       <member name="M:Payroll.Employee.#ctor(System.Int32,System.String)">
            <summary>
            Employee 实例的构造函数。请注意，
            <paramref name="name2">name</paramref> 是一个字符串。
            </summary>
            <param name="id">员工 ID 编号</param>
            <param name="name">员工姓名</param>
       </member>
       <member name="M:Payroll.Employee.#ctor">
            <summary>
            员工实例的无参数构造函数
            </summary>
            <remarks>
            <seealso cref="M:Payroll.Employee.#ctor(System.Int32,System.String)">Employee(int, string)</seealso>
            </remarks>
       </member>
    </members>
</doc>
```

## 生成真实文档

从编译器生成的 XML 输出中生成文档的最佳方式是使用 SandCastle，² 这是一个由微软支持的免费工具。它可以生成类似于 MSDN 文档的文档。

## XML 文档标签

其余 XML 文档标签描述了 .NET 文档约定。这些标签列于表 39-2 中。

**表 39-2 . XML 文档标签**

| 标签 | 描述 |
| --- | --- |
| `<c>` | 将字符格式化为其他文本中的代码 |
| `<code>` | 多行代码段——通常用于 `<example>` 部分 |
| `<example>` | 使用类或方法的示例 |
| `<exception>` | 类抛出的异常 |
| `<include>` | 包含来自外部文件的 XML |
| `<list>` | 项目列表 |
| `<para>` | 向文本添加段落 |
| `<param>` | 描述成员函数的参数 |
| `<paramref>` | 在其他文本中对参数的引用 |
| `<permission>` | 应用于成员的权限 |
| `<remarks>` | 对某个项目的详细描述 |
| `<returns>` | 函数的返回值 |
| `<see cref="member">` | 指向当前编译环境中成员或字段的链接 |
| `<seealso cref="member">` | 文档“另请参阅”部分中的链接 |
| `<summary>` | 对项目的简短描述 |
| `<value>` | 描述属性的值 |
| `<typeparam>` | 描述泛型类型参数 |
| `<typeparamref>` | 标识一个作为泛型类型参数的词 |

编译器不会对 XML 注释中使用的 XML 标签强制执行特定的架构；它只要求 XML 格式良好。这允许随意扩展；如果需要，团队可以添加一个 `272103_1_En` 标签或 `<version>` 标签，并且它会被传递到生成的 XML 文件中。

## XML 包含文件

在拥有独立技术写作团队的项目中，将 XML 文本保留在代码之外可能更方便。为此，C# 为 XML 文档提供了一种包含语法。无需在函数前放置所有文档，可以使用以下包含语句：

```
/// <include file='Foo.csx' path='doc/member[@name="Foo.Comp"]' />
```

这将打开 `Foo.csx` 文件，并查找 `<doc>` 标签。在 doc 部分内部，它将查找一个具有 `name` 属性为 `Foo.Comp` 的 `<member>` 标签。示例如下：

```
<doc>
    <member name="Foo.Comp">
       <summary>例程的描述</summary>
       <param name="obj1">第一个对象</param>
    </member>
    . . .
</doc>
```

# .NET 运行时中的垃圾回收

在软件世界的某些领域，垃圾回收名声不佳。一些程序员认为他们在内存分配方面可以比垃圾回收器（`GC`）做得更好。

他们是对的；他们确实可以做得更好，但前提是为每个程序（甚至可能为每个类）使用自定义分配器。自定义分配器编写、理解和维护起来工作量很大。

在绝大多数情况下，经过良好调优的垃圾回收器会提供与非托管堆分配器相似或更好的性能。

本节将解释垃圾回收器的工作原理、如何控制它，以及在垃圾回收的世界中哪些是无法控制的。这里提供的信息描述了 PC 等平台的情况。资源更受限的系统可能拥有更简单的 GC 系统。

另请注意，针对多处理器和服务器机器进行了优化，这将在本节后面介绍。

## 分配

在 .NET 运行时世界中，堆分配非常快；系统所要做的就是确保托管堆中有足够的空间来容纳请求的对象，返回指向该内存的指针，并将指针递增到对象的末尾。

垃圾回收器以分配时的简单性换取清理时的复杂性。在大多数情况下，分配非常非常快，尽管如果没有足够的空间，可能需要进行垃圾回收才能获得足够的空间来分配对象。

当然，为了确保有足够的空间，系统可能必须执行垃圾回收。

为了提高性能，大对象（大小超过 85KB，但此数字可能会更改）是从大对象堆中分配的。

## 标记和压缩

.NET 垃圾回收器使用“标记和压缩”算法。执行回收时，垃圾回收器从根对象（包括全局对象、静态对象、局部变量和 CPU 寄存器）开始，并查找从这些根对象引用的所有对象。这些对象的集合表示回收时正在使用的对象，因此系统中所有其他对象都不再需要。

为了完成回收过程，所有被引用的对象都被复制到托管堆中，并且指向这些对象的指针都被修复。然后，下一个可用位置的指针被移动到被引用对象的末尾。

由于垃圾回收器正在移动对象和对象引用，系统中不能有任何其他操作在进行。换句话说，在 GC 发生时，所有有用的工作都必须停止。

![image](img/sq.jpg) **注意** 此讨论指的是在桌面计算机上运行的垃圾回收器的行为。在其他运行时变体（服务器版本、精简版本和微型版本）中的行为可能在重要方面有所不同。

## 代

遍历所有当前被引用的对象代价高昂。执行此操作的大部分工作将是徒劳的，因为对象越老，它越有可能继续存在。相反，对象越年轻，它越有可能不再被引用。

运行时通过在垃圾回收器中实现“代”来利用这种行为。它将堆中的对象分为三代。

第 0 代对象是尚未被考虑回收的新分配对象。第 1 代对象已经历过一次垃圾回收，第 2 代对象已经历过多次垃圾回收。在设计上，第 2 代倾向于包含长生命周期对象，例如应用程序；第 1 代倾向于包含中等生命周期对象，例如窗体或列表；第 0 代倾向于包含短生命周期对象，例如局部变量。

当运行时需要执行垃圾回收时，它首先执行第 0 代回收。这一代包含最大比例的无引用对象，因此能以最少的工作量回收最多的内存。如果回收该代未能释放足够的内存，则会接着回收第 1 代，最后，如果需要，再回收第 2 代。

图 39-1 展示了垃圾回收发生前堆上分配的一些对象。数字后缀表示对象的代；最初，所有对象都是第 0 代。堆上仅显示了活动对象，但仍有空间可供分配更多对象。

![9781430245933_Fig39-01.jpg](img/9781430245933_Fig39-01.jpg)

图 39-1 . 任何垃圾回收前的初始内存状态

在第一次垃圾回收时，`B` 和 `D` 是唯一仍在使用的对象。回收后的堆如图 39-2 所示。

![9781430245933_Fig39-02.jpg](img/9781430245933_Fig39-02.jpg)

图 39-2 . 第一次垃圾回收后的内存状态

由于 `B` 和 `D` 在一次回收中幸存，它们的代递增为 1。随后分配新对象，如图 39-3 所示。

![9781430245933_Fig39-03.jpg](img/9781430245933_Fig39-03.jpg)

图 39-3 . 分配新对象

时间流逝。当另一次垃圾回收发生时，`D`、`G` 和 `H` 是存活对象。垃圾回收器尝试进行第 0 代回收，结果布局如图 39-4 所示。

![9781430245933_Fig39-04.jpg](img/9781430245933_Fig39-04.jpg)

图 39-4 . 第 0 代回收后的内存状态

尽管 `B` 已不再存活，但它并未被回收，因为此次回收仅针对第 0 代。在分配了几个新对象后，堆如图 39-5 所示。

![9781430245933_Fig39-05.jpg](img/9781430245933_Fig39-05.jpg)

图 39-5 . 分配更多新对象

时间流逝，存活对象为 `D`、`G` 和 `L`。下一次垃圾回收同时执行了第 0 代和第 1 代回收，结果布局如图 39-6 所示。

![9781430245933_Fig39-06.jpg](img/9781430245933_Ch39.xhtml#Fig6)

图 39-6 . 第 0 代和第 1 代垃圾回收后的内存状态

## 终结

垃圾回收器支持一种称为终结的概念，这有点类似于 C++ 中的析构函数。在 C# 规范中，它们被称为析构函数，并使用与 C++ 析构函数相同的语法（使用 `∼ClassName` 语法）声明，但从运行时的角度来看，它们被称为终结器³，这也是我将使用的名称。

终结器提供了在对象被垃圾回收之前执行某些清理操作的机会。当类拥有垃圾回收器不了解的资源时，它们非常有用；例如，类可能创建了非托管资源以执行互操作。

当分配一个带有终结器的对象时，运行时会将对象引用添加到一个需要终结的对象列表中。当发生垃圾回收时，如果一个对象没有引用但包含在终结列表中，它会被标记为准备终结。

垃圾回收完成后，终结器线程被唤醒，并为所有准备终结的对象调用终结器。在对象的终结器被调用后，它会从需要终结器的对象列表中移除，这将使其在下一次垃圾回收时可供回收。

这种方案导致了关于终结器的以下限制：

*   具有终结器的对象在系统中开销更大，并且存在时间更长；一个本可被回收的对象必须等到下一次回收。这也意味着该对象会被提升到下一代，因此你需要等待更长时间才能回收该对象。
*   终结发生在与执行线程不同的独立线程上，这使得回收的时机不确定。
*   终结的顺序没有保证。如果对象 `a` 引用了对象 `b`，并且两个对象都有终结器，那么对象 `b` 的终结器可能在对象 `a` 的终结器之前运行，因此对象 `a` 在终结期间可能没有有效的对象 `b` 可用。
*   虽然终结器通常在程序正常退出时被调用，但有时这种情况不会发生。如果进程被强制终止（例如，调用了 Win32 `TerminateProcess` 函数），终结器将不会运行。如果终结队列在进程退出时长时间卡在运行终结器上，终结器也可能无法运行。在这种情况下，尝试运行终结器将会超时。

终结器应仅在以下情况下使用：

*   类持有非托管资源，并且需要在类的实例不再使用时释放该资源。如果可能，类应使用 `SafeHandle` 实例来持有非托管资源，而不是创建终结器。如果类确实声明了终结器，则还应实现 `Dispose()` 模式。
*   单例类需要执行关闭操作。
*   在程序开发期间，终结器可以识别出未调用 `Dispose()` 的情况。

## 控制 GC 行为

有时，控制 GC 行为可能很有用。但这应适度进行；托管环境的全部意义在于它控制着正在发生的事情，而严格控制可能会导致其他地方出现问题。

### 强制回收

可以调用 `System.GC.Collect()` 函数来强制进行回收。有两种合理的时机可以强制回收。

*   当你比垃圾回收器更了解情况时。例如，如果你刚刚关闭了一个大型文档，并且知道周围有大量空闲对象，你*可能*会选择强制回收。
*   当你在追踪一个 bug 并希望确保它不是由回收问题引起时。如果你忘记保存传递给本机例程的委托，可能会导致一个偶尔出现的 bug。如果你强制进行回收，可能会使该 bug 稳定重现。

### 抑制终结

如前所述，对象实例在创建时会被放入终结列表。如果发现某个对象不需要被终结（例如，因为已经调用了清理函数），则可以使用 `System.GC.SupressFinalize()` 函数将该对象从终结列表中移除。

## 深入反射

特性部分中的示例展示了如何使用反射来确定附加到类上的特性。反射还可用于查找程序集中的所有类型，或动态定位并调用程序集中的函数。它甚至可以用于动态发出 .NET 中间语言，以生成可直接执行的代码。

.NET 公共语言运行时的文档包含了关于使用反射的更多细节。

### 列出程序集中的所有类型

此示例遍历一个程序集并定位该程序集中的所有类型。

# 反射（Reflection）

## 获取程序集中的类型

本示例展示了如何获取并列出程序集中定义的所有类型（类、枚举、结构体等）。

```
using System;
using System.Reflection;

enum MyEnum
{
    Val1,
    Val2,
    Val3
}

class MyClass
{
}

struct MyStruct
{
}

class Test
{
    public static void Main(String[] args)
    {
        // 列出作为参数传入的程序集中的所有类型
        Assembly assembly = Assembly.LoadFrom(args[0]);
        Type[] types = assembly.GetTypes();

        // 遍历每个类型，并输出相关信息
        foreach (Type type in types)
        {
            Console.WriteLine("名称: {0}", type.FullName);
            Console.WriteLine("命名空间: {0}", type.Namespace);
            Console.WriteLine("基类: {0}", type.BaseType.FullName);
        }
    }
}
```

如果运行此示例，并传入 `.exe` 的名称，将生成以下输出：

```
名称: MyEnum
命名空间:
基类: System.Enum
名称: MyClass
命名空间:
基类: System.Object
名称: MyStruct
命名空间:
基类: System.ValueType
名称: Test
命名空间:
基类: System.Object
```

## 查找成员

此示例将列出某个类型的成员。

```
using System;
using System.Reflection;

class MyClass
{
    MyClass() {}
    static void Process()
    {
    }
    public int DoThatThing(int i, Decimal d, string[] args)
    {
       return(55);
    }
    public int m_value = 0;
    public float m_log = 1.0f;
    public static int m_value2 = 44;
}

class Test
{
    public static void Main(String[] args)
    {
        // 遍历类的字段
        Console.WriteLine("MyClass 的字段");
        Type type = typeof(MyClass);
        foreach (MemberInfo member in type.GetFields())
        {
            Console.WriteLine("{0}", member);
        }

        // 并遍历类的方法
        Console.WriteLine("MyClass 的方法");
        foreach (MethodInfo method in type.GetMethods())
        {
            Console.WriteLine("{0}", method);
            foreach (ParameterInfo parameter in method.GetParameters())
            {
                Console.WriteLine(" 参数: {0} {1}",
                   parameter.ParameterType, parameter.Name);
            }
        }
    }
}
```

此示例生成以下输出：

```
MyClass 的字段
Int32 value
Single log
Int32 value2
MyClass 的方法
Void Finalize ()
Int32 GetHashCode ()
Boolean Equals (System.Object)
  参数: System.Object obj
System.String ToString ()
Void Process ()
Int32 DoThatThing (Int32, System.Decimal, System.String[])
  参数: Int32 i
  参数: System.Decimal d
  参数: System.String[] args
System.Type GetType ()
System.Object MemberwiseClone ()
```

关于如何反射枚举的信息，请参阅第 21 章。

当遍历 `MyClass` 中的方法时，来自 `object` 的标准方法也会显示出来。

## 调用函数

在此示例中，将使用反射来打开命令行上所有程序集的名称，搜索其中实现特定接口的类，然后创建这些类的实例并调用实例上的函数。

这对于提供一种非常晚绑定的架构非常有用，在这种架构中，一个组件可以与其他组件的运行时集成。

此示例由四个文件组成。第一个文件定义了将要搜索的 `IProcess` 接口。第二个和第三个文件包含实现此接口的类，每个类都编译到单独的程序集中。最后一个文件是驱动程序文件；它打开命令行上传入的程序集，并搜索实现 `IProcess` 的类。当找到这样的类时，它会实例化该类的一个实例并调用 `Process()` 函数。

### 文件 `IProcess.cs`

```
namespace MamaSoft
{
    interface IProcess // 我们将要搜索的接口
    {
       string Process(int param);
    }
}
```

### 文件 `Process1.cs`

```
using System;
namespace MamaSoft
{
    class Processor1: IProcess
    {
       public Processor1() {}
       public string Process(int param)
       {
            Console.WriteLine("在 Processor1.Process() 中: {0}", param);
            return("升起主帆！ ");
       }
    }
}
```

### 文件 `Process2.cs`

```
using System;
namespace MamaSoft
{
    class Processor2: IProcess
    {
       public Processor2() {}
       public string Process(int param)
       {
            Console.WriteLine("在 Processor2.Process() 中: {0}", param);
            return("让我颤抖吧！ ");
       }
    }
}

class Unrelated
{
}
```

# 第 40 章 日志记录与调试技术

![image](img/frontdot.jpg)

.NET 运行时提供了一些工具来降低编程风险。条件方法和跟踪可用于向应用程序添加检查与日志代码，以便在开发期间捕获错误，并在已发布代码中诊断错误。

## 条件方法

条件方法通常用于编写仅在特定编译方式下执行操作的代码。这常用于添加仅在调试版本中调用、而在其他版本中不调用的代码，通常是因为额外的检查速度太慢。

在 C++ 中，你可以通过在 `include` 文件中使用宏来实现这一点，如果未定义调试符号，该宏会将函数调用变为空操作。然而，这在 C# 中行不通，因为 C# 没有 `include` 文件或宏。

在 C# 中，方法可以用 `conditional` 特性标记，该特性指示何时应生成对它的调用。示例如下：

```csharp
using System;
using System.Diagnostics;

class MyClass
{
    public MyClass(int i)
    {
```

## 使用反射的示例

```csharp
文件 Driver.cs
using System;
using System.Reflection;
using MamaSoft;
class Test
{
    public static void ProcessAssembly(string aName)
    {
       Console.WriteLine("正在加载: {0}", aName);
       Assembly assembly = Assembly.LoadFrom(aName);
            // 遍历程序集中的每个类型
       foreach (Type type in assembly.GetTypes())
       {
                // 如果是类，则可能是我们需要的
            if (type.IsClass)
            {
                Console.WriteLine(" 找到类: {0}", type.FullName);
                   // 检查它是否实现了 IProcess
                if (type.GetInterface("IProcess") == null)
                   continue;
                   // 它实现了 IProcess。创建该对象的实例
                object o = Activator.CreateInstance(type);
                   // 创建参数列表，调用它，并打印返回值
                Console.WriteLine("    正在调用 {0} 上的 Process()",
                            type.FullName);
                object[] args = new object[] {55};
                object result;
                result = type.InvokeMember("Process",
                   BindingFlags.Default |
                   BindingFlags.InvokeMethod,
                   null, o, args);
                Console.WriteLine("    结果: {0}", result);
            }
       }
    }
    public static void Main(String[] args)
    {
       foreach (string arg in args)
            ProcessAssembly(arg);
    }
}
```

所有文件编译完成后，可以使用以下命令运行：

```
process process1.dll process2.dll
```

这将生成以下输出：

```
正在加载: process1.dll
  找到类: MamaSoft.Processor1
    正在调用 MamaSoft.Processor1 上的 Process()
在 Processor1.Process() 中: 55
    结果: 升起主帆！
正在加载: process2.dll
  找到类: MamaSoft.Processor2
    正在调用 MamaSoft.Processor2 上的 Process()
在 Processor2.Process() 中: 55
    结果: 让我颤抖吧！
  找到类: MamaSoft.Unrelated
```

关于在运行时生成代码的更多信息，请参阅第 32 章。

当使用 `MemberInvoke()` 调用函数时，抛出的任何异常都将被包装在 `TargetInvocationException` 中，因此需要通过内部异常来访问实际的异常。

## 处理泛型

反射也可以与泛型类型一起使用。判断特定类型是否为泛型的最简单方法是使用 `Type` 的新属性 `IsGenericTypeDefinition`。仅当类型是泛型且泛型类型尚未绑定到非泛型类型时，此属性才返回 true。

```csharp
class Program
{
    static void Main(string[] args)
    {
       List<int> list = new List<int>();
       // 将为 false
       bool b1 = list.GetType().IsGenericTypeDefinition;
       // 将为 true
       bool b2 = list.GetType().GetGenericTypeDefinition().IsGenericTypeDefinition;
    }
}
```

在这种情况下，对于类型 `List<int>`（一个没有任何泛型参数的类型），`IsGenericTypeDefinition` 返回 false。方法 `GetGenericTypeDefinition()` 可用于从构造类型 `List<int>` 获取对未绑定泛型类型 `List<T>` 的引用。`IsGenericTypeDefinition` 属性对此未绑定泛型类型返回 true。

类型或方法的泛型参数可以通过 `GetGenericArguments()` 方法访问。考虑以下泛型类型：

```csharp
class MyGenericClass<T> { }
```

泛型参数可以通过以下代码显示：

```csharp
static void DumpGenericTypeParams(Type type)
{
    if (type.IsGenericTypeDefinition)
    {
       foreach (Type genericType in type.GetGenericArguments())
       {
            Console.WriteLine(genericType.Name);
       }
    }
}
```

当针对 `typeof(MyGenericClass<>)` 运行此代码时，输出结果如下：

```
T
```

虽然仅仅输出类型名称可能没有太大用处，但存在多种反射方法可用于访问信息，例如适用于泛型参数的约束条件（`Type.GetGenericParameterConstraints()`）以及将泛型参数绑定到非泛型类型（`Type.BindGenericParameters()`）。

## 优化

.NET 中执行的大部分代码优化由运行时完成，但 C# 编译器在使用 `/optimize+` 标志时也会执行一些优化。

*   从未读取的局部变量会被消除，即使它们已被赋值。
*   不可达代码（例如 `return` 之后的代码）会被消除。
*   带有空 `try` 块的 `try`-`catch` 会被消除。
*   带有空 `try` 块的 `try`-`finally` 会被转换为普通代码。
*   带有空 `finally` 块的 `try`-`finally` 会被转换为普通代码。
*   会执行分支优化。
*   将成员变量设置为其默认值的字段初始化器会被移除。

此外，当优化开启时，它也会启用 JIT 编译器的优化。

¹ 我唯一的例外是，在编写不安全代码时，会在任何指针变量前加上“p”。这能非常清楚地表明该变量是某种特殊变量。

² 可在 `http://www.sandcastledocs.com` 找到它。配合 Sandcastle Help File Builder 使用，地址为 `http://shfb.codeplex.com`。

³ 由于它们的行为与 C++ 析构函数差异巨大，复用这个术语可能是个糟糕的选择。

## 使用条件属性控制方法编译


```csharp
       m_i = i;

    }

    [Conditional("DEBUG")]

    public void VerifyState()

    {

       if (m_i != 0)

       {

            Console.WriteLine("Bad State");

       }

    }

    int m_i = 0;

}

class Test

{

    public static void Main()

    {

       MyClass myClass = new MyClass(1);

       myClass.VerifyState();

    }

}
```

`VerifyState()` 函数应用了 `Conditional` 特性，并将 `DEBUG` 作为条件字符串。当编译器遇到对此类函数的调用时，它会检查条件字符串是否已定义。如果未定义，对该函数的调用将被消除。

如果此代码在命令行中使用 `/D:DEBUG` 编译，运行时将输出 `Bad State`。如果在未定义 `DEBUG` 的情况下编译，该函数将不会被调用，并且不会有任何输出。

![image](img/sq.jpg) **注意** 由于条件方法有时会缺失，因此它们不能用于任何缺失会导致问题的场景。这包括返回值、重写虚方法或实现接口方法。

## 断言

断言就是一个应成立的条件声明，后跟如果条件为假时要输出的一些文本。前面的代码示例可以更好地写成这样：

```csharp
using System;

using System.Diagnostics;

class MyClass

{

    public MyClass(int i)

    {

       m_i = i;

    }

    public void VerifyState()

    {

       Debug.Assert(m_i == 0, "Bad State");

    }

    int m_i = 0;

}

class AssertExample

{

    public static void Test()

    {

       MyClass myClass = new MyClass(1);

       myClass.VerifyState();

    }

}
```

对 `Debug.Assert()` 的调用会验证指定条件是否为真。如果条件不为真且程序是以调试版本构建的，运行时将显示一个包含指定文本的消息框。

如果希望在所有版本中都获得相同的行为，则应使用 `Trace.Assert()` 代替 `Debug.Assert()`。

## 调试还是跟踪？

传统观点认为，使用 `Debug.Assert()` 是件好事；它能提高代码质量，并且不会对实际软件的性能造成任何影响。

这没错。然而，还有另外两点也是事实。

- 大多数断言的开销很小，不会对程序性能产生可衡量的影响。
- 当你在程序发布后尝试调试问题时，断言产生的信息类型极具价值。

如果一个断言重要到值得编写，那么它在调试版本和发布版本中很可能都有用。不过，对于发布版本，通常更有用的是将信息写入文件，而不是向用户显示一个难看的对话框。下一节将展示如何做到这一点。

## 更改断言行为

前面的示例展示了调用 `Assert()` 的默认行为。这可能不是某些程序期望的行为；网页或服务无法显示消息框，即使在带有 UI 的程序中，也可能不希望用这些信息中断用户。

```csharp
class AssertToFileExample

{

    public static void Test()

    {

       Debug.Listeners.Clear();

       Debug.Listeners.Add(new ConsoleTraceListener());

       MyClass myClass = new MyClass(1);

       myClass.VerifyState();

    }

}
```

`Debug` 和 `Trace` 类都公开了一个 `TraceListener` 实例集合，当需要发送 `Assert()` 消息时，该类会将断言消息发送给每个监听器。有各种预定义的监听器，它们可以将输出发送到事件日志、文件、网页或其他目标。如果这些还不够，可以创建自定义的跟踪监听器。

## 向调试或跟踪输出添加其他消息

除了断言之外，`Debug` 和 `Trace` 类还可用于向当前的调试或跟踪监听器发送有用信息。这是运行调试器的一个有用补充，因为它侵入性较小，并且可以在发布版本中启用以生成日志文件。

`Write()` 和 `WriteLine()` 函数将输出发送到当前监听器。这些在调试中很有用，但在已发布的软件中并不实用，因为很少需要一直记录某些内容。

`WriteIf()` 和 `WriteLineIf()` 函数仅在第一个参数为 true 时发送输出。这允许通过类中的静态变量来控制行为，该变量可以在运行时更改，以控制执行的日志记录量。

```csharp
using System;

using System.Diagnostics;

class MyClass

{

    public MyClass(int i)

    {

       m_i = i;

    }

    public void VerifyState()

    {

       Debug.WriteLineIf(debugOutput, "In VerifyState");

       Debug.Assert(m_i == 0, "Bad State");

    }

    static public bool DebugOutput {get; set;}

    int m_i = 0;

}

class Test

{

    public static void Main()

    {

       Debug.Listeners.Clear();

       Debug.Listeners.Add(new TextWriterTraceListener(Console.Out));

       MyClass myClass = new MyClass(1);

       myClass.VerifyState();

       MyClass.DebugOutput = true;

       myClass.VerifyState();

    }

}
```

此代码产生以下输出：

```
Fail: Bad State

In VerifyState

Fail: Bad State
```

## 使用开关控制调试和跟踪

前面的示例展示了如何基于一个 `bool` 变量来控制日志记录。这种方法的缺点在于，必须在程序内部设置该变量。更有用的方式是能够在外部设置此类变量的值。

`BooleanSwitch` 和 `TraceSwitch` 类提供了这一功能。它们的行为可以通过设置环境变量或注册表项在运行时进行控制。

### BooleanSwitch

`BooleanSwitch` 类封装了一个简单的布尔变量，用于控制日志记录。

```csharp
using System;

using System.Diagnostics;

class MyClass

{

    public MyClass(int i)

    {

       m_i = i;

    }

    [Conditional("DEBUG")]

    public void VerifyState()

    {

       Debug.WriteLineIf(m_debugOutput.Enabled, "VerifyState Start");

       if (m_debugOutput.Enabled)

       {

            Debug.WriteLine("VerifyState End");

       }

    }

    BooleanSwitch m_debugOutput =

            new BooleanSwitch("MyClassDebugOutput", "Control debug output");

    int m_i = 0;

}

class Test

{

    public static void Main()

    {

       Debug.Listeners.Clear();

       Debug.Listeners.Add(new TextWriterTraceListener(Console.Out));

       MyClass myClass = new MyClass(1);

       myClass.VerifyState();

    }

}
```

在此示例中，创建了一个 `BooleanSwitch` 实例作为类的静态成员，并使用该变量控制是否输出。如果运行此代码，不会产生任何输出，但可以通过在程序集的配置文件中设置值来控制 `debugOutput` 变量。该文件名为 `<assembly-name>.config`，在此示例中即 `boolean.exe.config`，且必须与程序集位于同一目录。毫不意外，配置文件使用 XML 存储其值。以下是该示例的配置文件：

```xml
<configuration>
  <system.diagnostics>
    <switches>
      <add name="MyClassDebugOutput" value="1" />
    </switches>
  </system.diagnostics>
</configuration>
```

使用此文件运行代码会产生以下结果：

```
VerifyState Start
VerifyState End
```

`VerifyState` 中的代码展示了使用该变量控制输出的两种方式。第一种用法是将标志传递给 `WriteLineIf()` 函数，编写起来更简单。然而，这种方式效率稍低，因为即使变量为 false，也会调用 `WriteLineIf()` 函数。第二种版本在调用前测试变量，避免了函数调用，因此效率略高。

## TraceSwitch

有时使用布尔值以外的类型来控制日志记录会更有用。通常会有不同的日志记录级别，每个级别向日志写入不同数量的信息。

`TraceSwitch` 类定义了四个信息日志记录级别。它们定义在 `TraceLevel` 枚举中（参见表 40-1）。

**表 40-1. `TraceSwitch` 定义的日志记录级别**

| 级别 | 数值 |
| --- | --- |
| `Off` | 0 |
| `Error` | 1 |
| `Warning` | 2 |
| `Info` | 3 |
| `Verbose` | 4 |

每个较高级别都隐含了较低级别；如果级别设置为 `Info`，则 `Error` 和 `Warning` 也会被设置。通过环境变量或注册表设置标志时，会使用这些数值。

`TraceSwitch` 类公开了一些属性，用于指示是否设置了特定的跟踪级别，典型的日志记录语句会检查相应的属性是否已设置。以下是之前的示例，修改为使用不同的日志记录级别：

```csharp
using System;
using System.Diagnostics;

class MyClass
{
    public MyClass(int i)
    {
        m_i = i;
    }

    [Conditional("DEBUG")]
    public void VerifyState()
    {
        Debug.WriteLineIf(m_debugOutput.TraceInfo, "VerifyState Start");
        Debug.WriteLineIf(m_debugOutput.TraceVerbose,
             "Starting field verification");

        if (m_debugOutput.TraceInfo)
        {
             Debug.WriteLine("VerifyState End");
        }
    }

    static TraceSwitch m_debugOutput =
        new TraceSwitch("MyClassDebugOutput", "Control debug output");
    int m_i = 0;
}

class Test
{
    public static void Main()
    {
        Debug.Listeners.Clear();
        Debug.Listeners.Add(new TextWriterTraceListener(Console.Out));

        MyClass c = new MyClass(1);
        c.VerifyState();
    }
}
```

## 用户定义的开关

`Switch` 类很好地封装了从注册表获取开关值的功能，因此如果 `TraceSwitch` 的值不适用，可以轻松派生出自定义开关。

以下示例实现了 `SpecialSwitch`，它实现了 `Mute`、`Terse`、`Verbose` 和 `Chatty` 日志记录级别：

```csharp
using System;
using System.Diagnostics;

enum SpecialSwitchLevel
{
    Mute = 0,
    Terse = 1,
    Verbose = 2,
    Chatty = 3
}

class SpecialSwitch: Switch
{
    public SpecialSwitch(string displayName, string description) :
        base(displayName, description)
    {
    }

    public SpecialSwitchLevel Level
    {
        get
        {
            return((SpecialSwitchLevel) base.SwitchSetting);
        }
        set
        {
            base.SwitchSetting = (int) value;
        }
    }

    public bool Mute
    {
        get { return(base.SwitchSetting == 0); }
    }

    public bool Terse
    {
        get
        {
            return(base.SwitchSetting >= (int) (SpecialSwitchLevel.Terse));
        }
    }

    public bool Verbose
    {
        get
        {
            return(base.SwitchSetting >= (int) SpecialSwitchLevel.Verbose);
        }
    }

    public bool Chatty
    {
        get
        {
            return(base.SwitchSetting >=(int) SpecialSwitchLevel.Chatty);
        }
    }

    protected new int SwitchSetting
    {
        get
        {
            return((int) base.SwitchSetting);
        }
        set
        {
            if (value < 0)
            {
                value = 0;
            }
            else if (value > 4)
            {
                value = 4;
            }
            base.SwitchSetting = value;
        }
    }
}

class MyClass
{
    public MyClass(int i)
    {
        m_i = i;
    }

    [Conditional("DEBUG")]
    public void VerifyState()
    {
        Console.WriteLine("VerifyState");
        Debug.WriteLineIf(m_debugOutput.Terse, "VerifyState Start");
        Debug.WriteLineIf(m_debugOutput.Chatty,
             "Starting field verification");

        if (m_debugOutput.Verbose)
        {
             Debug.WriteLine("VerifyState End");
        }
    }

    static SpecialSwitch m_debugOutput =
```

此开关可以使用与其他示例相同的配置文件进行控制。

捕获进程元数据

在复杂情况下，仅凭典型跟踪调用中写入的简单信息可能不足以定位问题；了解创建跟踪的线程和进程可能至关重要。为了在不强制开发人员手动编码检索的情况下捕获这些信息，`Trace` 类包含一个名为 `TraceInformation()` 的方法。

该方法可以提供以下信息：
* 调用堆栈
* 发出 `Trace` 语句的日期和时间
* 逻辑操作堆栈（即当前调用上下文中的调用链，可能跨越多个线程）
* 进程 ID
* 线程 ID
* 时间戳，包含系统计时器的滴答数。

跟踪的使用者决定使用哪些信息。要输出所有可用信息，可以使用以下代码：

```csharp
ConsoleTraceListener ctl = new ConsoleTraceListener();

ctl.TraceOutputOptions =
    TraceOptions.Callstack | TraceOptions.DateTime |
    TraceOptions.LogicalOperationStack | TraceOptions.ProcessId |
    TraceOptions.ThreadId | TraceOptions.Timestamp;

System.Diagnostics.Trace.Listeners.Add(ctl);
Trace.TraceInformation("An error occured ");
```

此代码产生以下输出：

```
Trace.exe Information: 0 : An error occured   ProcessId=2324
    LogicalOperationStack=
    ThreadId=1
    DateTime=2005-01-25T10:52:56.4135000Z
    Timestamp=15259908099
Callstack=   at System.Environment.GetStackTrace(Exception e,
Boolean needFileInfo)
   at System.Environment.get_StackTrace()
   at System.Diagnostics.TraceEventCache.get_Callstack()
   at System.Diagnostics.TraceListener.WriteFooter(TraceEventCache eventCache)
   at System.Diagnostics.TraceListener.TraceEvent(TraceEventCache eventCache,
    String source, TraceEventType severity, Int32 id, String message)
   at System.Diagnostics.TraceInternal.TraceEvent(TraceEventType severity,
   Int32 id, String format, Object[] args)
   at System.Diagnostics.Trace.TraceInformation(String message)
   at Trace1.Program.Main(String[] args) in
z:\code\trace\trace\program.cs:line 17
```

收集所有这些信息是一个开销很大的过程，程序应该只收集必要的信息。

改善调试器体验

Visual Studio 调试器提供了一些很好的功能，允许您在调试时检查变量的值；您可以深入查看变量的值，甚至可以在一个漂亮的弹出窗口中查看 XML 或文本变量的内容。但经常被忽视的是，可以使用一组统称为*调试器可视化工具*的功能来自定义和扩展此行为。

考虑以下类：

```csharp
class CommaSeparatedValues
{
    public CommaSeparatedValues(string valuesAsString)
    {
        m_values = valuesAsString.Split(',');
    }
    string[] m_values;
}
```

这个类接收一个简单的逗号分隔字符串，并将其分解为单独的值。如果您在代码中使用此类并查看此类型的变量，调试器将显示以下值：

```
CommaSeparatedValues
```

当然，这仅仅是调用 `ToString()` 的结果。您可以添加一个重写。

```csharp
public override string ToString()
{
    return String.Format("({0}) {1}", m_values.Length, String.Join(",", m_values));
}
```

现在的输出如下：

```
(5) a,b,c,d,efg
```

这既显示了项目数量，也显示了实际字符串，两者都对调试很有用。但这又引入了另一个问题；您不能使用 `ToString()` 从类中获取实际的逗号分隔字符串。您需要一种方法来指定在调试期间使用的不同字符串。

`DebuggerDisplay` 特性

`DebuggerDisplay` 特性正是为此而设计的：指定项目在调试器中应如何显示。

```csharp
[DebuggerDisplay("({m_values.Length}) {ToString()}")]
class CommaSeparatedValues
{
    public CommaSeparatedValues(string valuesAsString)
    {
        m_values = valuesAsString.Split(',');
    }
    public override string ToString()
    {
        return String.Join(",", m_values);
    }
    string[] m_values;
}
```

`DebuggerDisplay` 特性声明了一个字符串，调试器将使用该字符串来显示实例的值。您想要显示的值列在花括号（`{}`）内。现在，在调试器中，该值将显示如下：

```
(5) "a,b,c,d,efg"
```

请注意，计数是从私有字段 `m_values` 获取的；该特性由调试器评估，调试器可以访问所有字段。

调试器显示格式是类似 `String.Format` 的方法和 C# 表达式方法的混合；这使得它难以阅读，并且如果您使用 C# 特定的语法（例如 `?` 或 `??` 运算符），它在其他语言中使用时会失败。有一种更好的方法。

```csharp
[DebuggerDisplay("{DebuggerDisplay,nq}")]
class CommaSeparatedValues
{
    public CommaSeparatedValues(string valuesAsString)
    {
        m_values = valuesAsString.Split(',');
    }
    public override string ToString()
    {
        return String.Join(",", m_values);
    }
    public string DebuggerDisplay
    {
        get
        {
            return String.Format(@"({0}) ""{1}""",
                m_values.Length,
                ToString());
        }
    }
    string[] m_values;
}
```

# 自定义 Visual Studio 调试器显示

该类现在公开了一个 `DebuggerDisplay` 属性，而该特性仅引用此属性。特性中的 `nq` 指定该值不应在引号内显示。

## 更改现有类型的显示

如果您不拥有一个在调试器中显示不佳的类型，您仍然可以更改该类型的显示方式。您可以在 `<user>\Documents\Visual Studio XXXX\Visualizers` 目录中找到 `autoexp.cs` 文件。在其中，您会看到一系列类似这样的行：

```csharp
[assembly: DebuggerDisplay(@"\{X = {x} Y = {y}}", Target = typeof(Point))]
```

这为 `System.Drawing.Point` 类型定义了一个 `DebuggerDisplay` 特性。

## 更改类型的详细信息显示

当用户单击显示的 + 图标时，调试器将显示该实例的所有字段。您可以通过添加 `DebuggerBrowsable` 特性来控制每个成员的可见性和默认状态。

```csharp
[DebuggerBrowsable(DebuggerBrowsableState.Never)]
string[] m_values;
```

值数组将不再显示在实例的详细信息视图中。另一方面，如果您希望始终显示该数组中的所有值，可以使用以下代码：

```csharp
[DebuggerBrowsable(DebuggerBrowsableState.RootHidden)]
string[] m_values;
```

这将从显示中移除 `m_values` 行，而是显示数组的内容；显示效果如下：

```
[0]	a
[1]	b
[2]	c
[3]	d
[4]	efg
```

此功能对于向类的使用者隐藏实现细节非常有用。

## 完全自定义详细信息显示

当用户单击显示的 + 图标时，调试器将显示该实例的所有公共属性和字段。有时需要替换为修改后的视图。这可以通过为该类型定义一个调试器类型代理来实现。

```csharp
[DebuggerTypeProxy(typeof(CommaSeparatedValuesDebuggerProxy))]
class CommaSeparatedValues
{
    public CommaSeparatedValues(string valuesAsString)
    {
       m_values = valuesAsString.Split(',');
    }

    string[] m_values;

    class CommaSeparatedValuesDebuggerProxy
    {
       CommaSeparatedValues m_commaSeparatedValues;

       public CommaSeparatedValuesDebuggerProxy(CommaSeparatedValues commaSeparatedValues)
       {
            m_commaSeparatedValues = commaSeparatedValues;
       }

       public int Count
       {
            get { return m_commaSeparatedValues.m_values.Length; }
       }

       public string FirstItem
       {
            get
            {
                return m_commaSeparatedValues.m_values.Length != 0 ?
                   m_commaSeparatedValues.m_values[0] : null;
            }
       }

       public string[] Items { get { return m_commaSeparatedValues.m_values; } }
    }
}
```

`DebuggerTypeProxy` 特性指示调试器：当需要显示 `CommaSeparatedValues` 实例的详细信息时，应改为构造一个 `CommaSeparatedValuesDebuggerProxy` 实例，并假装用户请求显示该实例的值。这允许自定义调试器显示的格式；成员可以重命名，隐藏的列表可以提升到顶层，等等。在这种情况下，调试器现在将显示以下内容：

```
Count         5
FirstItem     "a"
Items         {string[5]}
```

# 调试器可视化工具

默认的调试器详细信息视图仅限于基于网格的方式，每个元素占一行。对于许多类型来说，这并不是查看数据的有用方式。调试器提供了一种编写可视化工具的方法，它可以为实例提供你想要的任何视图（`string` 的文本、XML 和 HTML 视图就是作为可视化工具实现的）。还可以编写允许编辑当前实例的可视化工具。

有关更多信息，请参阅 MSDN 文档中的“如何：编写可视化工具”。

## 调试 .NET Framework

Visual Studio 调试器使得调试你编写的代码变得非常简单，但在某些场景下，能够调试 .NET Framework 源代码会非常有用。

Visual Studio 调试器支持此功能。请参阅 MSDN 文档中的“如何：调试 .NET Framework 源代码”主题。

## 第 41 章

![image](img/frontdot.jpg)

# IDE 和实用工具

在开发 C# 程序时，许多资源可能会有所帮助；本章列出了一些最有用的资源。

## IDE

如果你在 Windows 上运行，可以使用 Visual Studio Pro、Visual Studio Express（Visual Studio 的免费版本）或 SharpDevelop（一个免费的开源 IDE）。

如果你在使用 Mono 运行时的其他系统上运行，可以使用 MonoDevelop IDE，并且 SharpDevelop 对 Mono 提供了一些支持。

## 单元测试和 TDD

如果你正在使用 TDD 或想要进行单元测试，有三个库比较流行。¹

*   NUnit，一个基本的单元测试库和 TDD 工具
*   xUnit.net，由 NUnit 的作者编写，旨在解决他们从 NUnit 中学到的一些经验教训
*   MSTest，随 Visual Studio 一起提供

## 测试实用工具/运行器

许多实用工具可以使测试执行更快、更容易。我建议你逐一查看它们，并找出最适合你情况的一个（或多个）。

*   TestDriven.net 是一个在 Visual Studio 中运行的单元测试插件。
*   Gallio 是一个位于各种测试库之上的系统，提供通用的对象模型。
*   Resharper 和 CodeRush 在 Visual Studio 中提供了改进的测试运行体验。
*   NCrunch 是 Visual Studio 的一个自动化并行持续测试工具。
*   Visual Studio 提供了运行单元测试的支持。

## 反汇编器和反编译器

反汇编器和反编译器有助于理解库代码的工作原理，或者在使用 Linq 或 lambda 等特性时了解 C# 编译器在做什么。

.NET 自带 ILDASM 反汇编器，可让你浏览程序集并查看所有方法的中间语言（IL）。

我曾使用过 Red Gate 的 Reflector 和 JetBrains 的 dotPeek 反编译器，两者都很好用。此外还有其他可用的反编译器。

## 混淆器

混淆器会使生成的 IL 更加晦涩，即在反汇编或反编译时更难理解。我未曾使用过任何混淆器，因此无法推荐，但市面上确实有这类工具。

## 通用生产力工具

如果你使用 Visual Studio，不妨看看 JetBrains 的 Resharper 或 DevExpress 的 CodeRush。它们能通过大量功能提升你的 Visual Studio 使用体验。CodeRush 为 Visual Studio 的非 Express 版本提供了免费版。

## 正则表达式

一款好的正则表达式工具能大大简化正则表达式的开发，而且有许多优秀的免费工具可供选择。

如果找不到合适的工具，还有一款我编写的、略显古老的工具，名为 Regex Workbench。

## 性能分析器

Visual Studio Professional（及更高版本）自带一款出色的执行和内存分析器。内存分析器可单独获取；请搜索 CLR profiler。此外，Red Gate、SciTech 和 JetBrains 也提供了第三方解决方案。

## 解答你的疑问

如果你有 C# 相关问题，可以在 MSDN C# 论坛上提问。我还发现 StackOverflow（`http://stackoverflow.com/`）非常有用。

¹ 当然，还有其他库。有人说，一个好的单元测试库应该足够简单，以至于你应该自己编写，但开发一个好的测试运行器成本更高，而且我不相信“重新发明轮子”的做法。

# 索引

![images](img/square1.jpg)  **A**

*   抽象类
*   C# 中的可访问性选项
*   访问器
*   访问重排序与易变性
*   单例模式
*   加法运算符
    *   数值加法
    *   字符串拼接
*   `Add()` 方法
*   临时排序顺序
*   `Aggregate()` 方法
*   别名
    *   外部程序集别名
    *   类型别名
*   `All()` 条件方法
*   匿名方法
*   匿名类型类
*   `Any()` 条件方法
*   算术运算符
    *   加法运算符
    *   按位求补
    *   自增和自减运算符
    *   左移和右移运算符
    *   乘法运算符
    *   数值运算
    *   字符串拼接
    *   取余运算符
    *   减法运算符
    *   一元负号
    *   一元正号
*   工程师数组
*   数组
    *   转换
    *   明确赋值
    *   初始化
    *   交错数组
    *   多维数组
    *   引用元素类型
    *   引用类型数组
    *   语法
    *   `System.Array`，排序与搜索支持
*   `System.Array` 类型
    *   `BinarySearch()` 函数
    *   `IndexOf()` 函数
    *   `LastIndexOf()` 函数
    *   `Reverse()` 函数
    *   `Sort()` 函数
*   值元素类型
*   `as` 运算符
*   程序集加载
*   断言行为变更
*   断言
*   赋值运算符
    *   复合赋值
    *   简单赋值
*   异步编程。*参见* 并行编程
*   `Async` 关键字
*   特性
    *   条件特性
    *   描述
    *   设计
    *   参数类型
    *   目标值
*   标识符
*   多用特性
*   预定义特性
*   反射
*   返回类型
*   用法
*   值获取
*   自动属性
*   `Average()` 聚合方法
*   `Await` 关键字

![images](img/square1.jpg)  **B**

*   基类与继承
    *   抽象类
    *   `CalculateCharge()`
    *   `TypeName()`
    *   工程师数组
    *   工程师类
    *   密封类与方法
    *   简单继承
    *   虚函数
*   基类约束
*   基类库 (BCL)
    *   自定义格式
    *   自定义对象格式化
    *   日期和时间格式化
    *   环境设置访问
    *   I/O 函数
        *   `BinaryReader` 和 `BinaryWriter` 类
        *   目录遍历
        *   `File` 和 `StreamReader` 类
        *   `File` 和 `StreamWriter` 类
        *   `Process` 类
        *   `TextReader` 和 `TextWriter` 类
    *   XML
    *   命名空间
    *   .NET Framework
    *   数值解析
    *   数值类型格式化 (*参见* 数值类型格式化)
    *   程序与支持
    *   序列化
        *   自定义
        *   XML
    *   用于创建应用程序/服务的特殊库
    *   `TryParse()`
    *   网页读取
*   二元运算符
*   `BinaryReader` 类
*   `BinarySearch()` 函数
*   `BinaryWriter` 类
*   位标志枚举
*   按位求补运算符
*   布尔字面量
*   `BooleanSwitch`
*   装箱
*   `Break` 语句
*   `Button` 类

![images](img/square1.jpg)  **C**

*   C#
    *   分配
    *   终结
    *   GC 行为控制
    *   第 0 代和第 1 代
    *   标记和压缩算法
*   基类与继承（*参见* 基类与继承）
*   行为 *vs*. 数据库行为
*   类（*参见* 类）
*   类命名指南
*   代码优化
*   编译器
    *   编译器即服务
    *   开发
    *   反编译器
    *   ILDASM
    *   NGEN
    *   混淆器
    *   值得关注的工具
*   基础知识
    *   特性
    *   类
    *   委托和事件
    *   枚举
    *   实现
    *   接口
    *   语句
    *   结构体
*   垃圾回收
*   泛型 *vs*. C++ 模板
*   命名约定风格
*   反射
    *   函数调用
*   泛型
    *   类型成员列表
    *   程序集中的类型列表
    *   规则
*   不安全代码
*   XML 文档
    *   编译器支持的标签
    *   文件
    *   实际文档生成
    *   标签
*   回调函数
    *   调用函数
    *   调用者需谨慎
    *   调用者易混淆
    *   调用者需告知
*   不区分大小写的集合
*   `Cast()` 方法
*   `Catch` 块选择
*   `Catch` 语句
*   字符转义序列
*   字符字面量
*   字符封送
*   已检查的转换
*   已检查的表达式
*   已检查的语句
*   类
    *   可访问性
    *   匿名类型
    *   常量
    *   构造函数
    *   私有
    *   析构函数
    *   `Dispose()`
    *   扩展方法
    *   使用指南
    *   生成
    *   初始化
    *   成员函数
    *   成员，明确赋值
    *   命名
    *   嵌套
    *   对象初始化器
    *   其他嵌套
    *   非内存资源管理
    *   重载
    *   参数
        *   `getpoint` 参数
        *   `out` 参数
        *   `ref` 参数
    *   分部类和方法
    *   只读字段
    *   简单类
    *   容器
    *   字段
    *   字段命名约定
    *   实例
    *   `Main()` 函数
    *   `Point` 类
    *   静态类
    *   静态构造函数
    *   静态字段
    *   静态成员函数
    *   以及结构约束
*   `Using` 语句
*   CLR。*参见* .NET 公共语言运行时 (CLR)
*   代码生成
    *   程序集加载
    *   作为服务的 C# 编译器
    *   动态
    *   运行时
    *   代码中的算法
    *   代码调用
    *   代码翻译与加载
    *   设计指南
*   代码优化
*   代码跟踪
*   集合类
    *   不区分大小写的集合
    *   并发集合
    *   设计指南，接口和虚方法
    *   泛型集合
    *   ObjectModel 集合
    *   同步集合
*   命令行参数
*   注释
*   公共语言运行时
*   COM 对象
*   编译器支持标签
*   完成端口方法
*   复数类
*   复合赋值运算符
*   `Concat()` 整个序列方法
*   并发集合
*   条件属性
*   条件方法
*   条件运算符
*   常量
*   约束
    *   基类约束
    *   类和结构约束
    *   接口约束
    *   多重约束
*   构造函数
    *   和结构
*   `Contains()` 条件方法
*   上下文关键字
*   `Continue` 语句
*   逆变
*   转换查找
*   转换。*另请参阅* 用户定义的转换
    *   数组
    *   类/引用类型的转换
    *   基类
    *   接口实现
    *   接口引用转换
    *   对象到接口引用转换
    *   显式转换
    *   隐式转换
    *   数值类型
    *   `checked` 转换
    *   显式转换
    *   成员查找
    *   结构体/值类型的转换
*   `Count()` 聚合方法
*   协变和逆变
*   C++ 模板 *与* C# 泛型
*   货币格式字符串
*   自定义日期格式
*   自定义格式字符串
    *   小数点
    *   数字或空格占位符
    *   数字或零占位符
    *   转义和文本
    *   指数表示法
    *   组分隔符
    *   数字预缩放器
    *   百分比表示法
    *   节分隔符
*   自定义对象格式化

![images](img/square1.jpg)  **D**

*   数据库行为 *与* C# 行为
*   数据过滤
*   数据并行
*   数据保护与同步
    *   示例
    *   互斥原语
    *   不可变对象
    *   互锁操作
    *   `lock` 语句
    *   互斥体
    *   数据非共享
*   数据转换
*   数据类型
    *   引用类型
    *   值类型
*   日期和时间格式化
    *   自定义格式
*   `DebuggerDisplay` 特性
*   调试器体验改进
    *   `DebuggerDisplay` 特性
    *   调试器可视化工具
    *   详细信息显示自定义
    *   类型详细信息显示更改
    *   类型显示更改
*   调试器可视化工具
*   调试技术
    *   断言行为更改
    *   断言
    *   代码跟踪
    *   条件方法
    *   调试器体验改进
        *   `DebuggerDisplay` 特性
        *   调试器可视化工具
        *   详细信息显示自定义
        *   类型详细信息显示更改
        *   类型显示更改
    *   调试/跟踪输出消息
    *   调试/跟踪开关控制,
        *   `BooleanSwitch`
        *   进程元数据捕获
        *   `TraceSwitch`
        *   用户定义的开关
    *   在 .NET 框架中
*   调试/跟踪开关控制
    *   `BooleanSwitch`
    *   进程元数据捕获
    *   `TraceSwitch`
    *   用户定义的开关
*   十进制格式字符串
*   小数点分隔符
*   反编译器
*   递减运算符
*   `DefaultIfEmpty()` 方法
*   明确赋值
    *   和数组
    *   和类成员
*   `Delegate.Combine()` 函数
*   委托
    *   匿名方法
    *   描述
    *   实例成员
    *   Lambda 实现
    *   Lambda 指南
        *   构造选择
        *   参数命名
    *   多播
    *   作为静态成员
    *   用法
    *   变量捕获
*   设计指南
    *   添加转换
    *   转换的替代版本
    *   复杂类型转换
    *   转换查找
*   `DLL` 函数调用
    *   C# 或 C++
    *   数据封送
*   异常
    *   捕获
    *   异常条件
    *   异常包装
    *   重新抛出
    *   重试逻辑
    *   特定类型
    *   隐式转换
    *   接口和虚方法
*   并行编程
    *   引用类型指南
    *   运行时代码生成
    *   与层次结构的单一转换
    *   值类型指南
*   析构函数
*   数字或空格占位符
*   数字或零占位符
*   指令，预处理
    *   内联警告控制
    *   预处理器表达式
*   目录遍历
*   反汇编器
*   `Dispose()`
*   `Distinct()` 子集方法
*   `DLL` 函数调用
    *   设计指南
    *   C# 或 C++
    *   数据封送
    *   固定大小缓冲区
    *   `Marshall` 类
    *   指针与声明式固定
    *   结构布局
    *   使用结构参数
    *   Windows 回调
*   `Do` 语句
*   动态代码生成
*   动态失败
*   `dynamic` 关键字
*   动态运行时
*   动态类型
*   `dynamic` 失败
*   `dynamic` 关键字
*   泛型算术
    *   使用指南

![images](img/square1.jpg)  **E**

*   `ElementAt()` 方法
*   `ElementAtOrDefault()` 方法
*   `Empty()` 生成器方法
*   `#Endregion` 函数
*   `Engineer` 类
*   枚举。另请参阅 对象枚举
    *   基类型
    *   位标志枚举
    *   链式调用
    *   初始化
    *   行式枚举
    *   `System.Enum` 类型
    *   类型转换
    *   值
*   枚举器。另请参阅 对象枚举
*   环境设置访问
*   相等性
    *   相等性与可为空类型
*   `#Error` 函数
*   转义与字面量
*   `EventArgS<T>`
*   `EventHandler<T>`
*   事件
    *   `add()` 方法
    *   *与* 委托对比
        *   `EventArgS<T>`
        *   `EventHandler<T>`
    *   使用委托的示例
    *   函数添加/移除
    *   `remove()` 方法
    *   安全事件调用
*   异常处理
    *   调用函数
    *   调用者需谨慎
    *   调用者困惑
    *   调用者通知
    *   `catch` 块选择
    *   设计指南
    *   捕获
    *   异常条件
    *   异常包装
    *   重新抛出
    *   重试逻辑
    *   特定类型
    *   效率与开销
    *   最终清理
    *   返回码
    *   顶级异常处理程序
    *   `try` 和 `catch` 块
    *   用户定义的异常类
*   `Except()` 整个序列方法
*   排除基元
*   执行流控制。*参见* 迭代语句
*   显式接口
*   显式数值转换
*   指数表示法
*   表达式
    *   `checked`
    *   运算符优先级顺序
    *   类型推断
    *   `var` 用法
    *   `unchecked`
*   扩展方法
    *   使用指南
*   外部程序集别名
*   提取方法
    *   `DefaultIfEmpty()` 方法
    *   `ElementAt()` 方法
    *   `ElementAtOrDefault()` 方法
    *   空序列
    *   `First()` 方法
    *   `Last()` 方法
    *   `LastOrDefault()` 方法
    *   列表筛选
    *   `Single()` 方法
    *   `SingleOrDefault()` 方法

![images](img/square1.jpg)  **F**

*   字段 *vs.* 属性
*   数据筛选
*   终结化
*   `Finally` 语句
*   `First()` 提取方法
*   `FirstOrDefault()` 提取方法
*   定点格式字符串
*   固定大小缓冲区
*   `Foreach` 语句
*   属性的格式化
*   `For` 语句
*   函数调用

![images](img/square1.jpg)  **G**

*   垃圾回收
    *   分配
    *   终结化
    *   GC 行为控制
    *   强制回收
    *   抑制终结化
    *   第 0 代和第 1 代
    *   标记-压缩算法
*   常规格式字符串
*   生成器方法
*   泛型算术
*   泛型集合
*   泛型委托
*   泛型方法
*   泛型命名指南
*   泛型类型
    *   在 C# 1.0 中
    *   约束
        *   基类约束
        *   类和结构约束
        *   接口约束
        *   多重约束
    *   逆变
    *   协变和逆变
    *   C++ 模板 *vs.* C# 泛型
    *   默认类型值
*   泛型委托
*   泛型方法
*   接口和继承
*   和迭代器
*   整数值列表
*   命名指南
*   与运行时效率
*   `GetHashCode()` 函数
*   `Goto` 语句
*   `GroupBy()` 方法
*   组分隔符
*   指南。*参见* 设计指南

![images](img/square1.jpg)  **H**

*   哈希码的使用
*   十六进制格式字符串

![images](img/square1.jpg)  **I**

*   标识符
*   集成开发环境 (IDE)
    *   反汇编器和反编译器
    *   混淆器
    *   生产力
    *   性能分析器
    *   正则表达式
    *   软件包使用
    *   单元测试与测试驱动开发 (TDD)
    *   测试工具/运行器
*   `IEnumerable`
*   `If` 语句
*   ILDASM。*参见* 中间语言 [IL] 反汇编器 (ILDASM)
*   不可变类
*   不可变对象
*   阻抗不匹配
*   自增运算符
*   索引
    *   设计指南
    *   整数索引
    *   字符串索引
    *   使用多个参数
*   `IndexOf()` 函数
*   继承
    *   层次结构
    *   与属性
    *   类的初始化
*   内联警告控制
*   整数索引
*   整数字面量
*   接口约束
*   接口
    *   基于接口
    *   约束
    *   设计指南
    *   `DiagramObject` 类
    *   继承层次结构
    *   多重实现
    *   显式接口
    *   实现隐藏
    *   对象转换
        *   `as` 运算符
    *   与结构体
*   互锁操作
*   中间语言 [IL] 反汇编器 (ILDASM)
*   互操作
    *   COM 对象
    *   原生 `DLL` 函数调用
    *   设计指南
    *   固定大小缓冲区
    *   `Marshall` 类
    *   指针与声明式固定
    *   结构体布局
    *   Windows 回调
    *   使用结构体参数
*   `Intersect()` 整个序列方法
*   数组的初始化
*   输入/输出 (I/O) 函数
    *   `BinaryReader` 和 `BinaryWriter` 类
    *   目录遍历
    *   `File` 和 `StreamReader` 类
    *   `File` 和 `StreamWriter` 类
    *   `Process` 类
    *   输出重定向
    *   进程完成检测
    *   `TextReader` 和 `TextWriter` 类
    *   XML、串口
*   `Is` 运算符
*   迭代语句
    *   `do` 语句
    *   `foreach` 语句
    *   `for` 语句
    *   `while` 语句
*   迭代器
    *   与泛型类型
    *   命名迭代器
    *   与资源管理

![images](img/square1.jpg)  **J**

*   交错数组
*   联接
*   `Join()` 方法
*   跳转语句
    *   `break` 语句
    *   `continue` 语句
    *   `goto` 语句
    *   `return` 语句

![images](img/square1.jpg)  **K**

*   关键字

![images](img/square1.jpg)  **L**

*   Lambda 实现
*   Lambda 指南
    *   构造选择
    *   实现
    *   参数命名
*   `LastIndexOf()` 函数
*   `Last()` 方法
*   `LastOrDefault()` 方法
*   词法细节
    *   注释
    *   上下文关键字
    *   标识符
    *   关键字
    *   字面量
        *   布尔型
        *   字符型
        *   整型
        *   实型
        *   字符串型
        *   逐字字符串
*   `#Line` 函数
*   行式枚举
*   Linq
    *   优势
    *   查询
    *   序列方法
        *   聚合方法
        *   条件方法
        *   提取方法（*参见* 提取方法）
        *   生成器方法
        *   `GroupBy()` 方法
        *   `Join()` 方法
        *   排序方法
        *   子集方法
        *   转换方法（*参见* 转换方法）
        *   全序列方法
    *   到实体
    *   到对象
    *   枚举器链的优势
    *   C# 规则
    *   数据过滤
    *   数据转换
    *   `IEnumerable`
    *   *vs*. Linq to SQL
    *   查询表达式
    *   序列串接
    *   转换为 SQL
    *   转换为 XML
*   Linq to SQL
    *   数据库访问
    *   数据修改
    *   `equals`
    *   阻抗不匹配
    *   Linq 查询
*   Linq to Entities
    *   *vs*. Linq to objects
    *   查询与类生成
    *   存储过程
    *   表连接
    *   工作原理
*   Linq to XML
    *   命名空间
    *   注释
    *   设计决策
    *   前缀
    *   `XDocument`
    *   `XText` 实例
    *   XML 创建
    *   XML 解析
        *   元素值访问
        *   命名空间与解析
        *   节点表达式
        *   树节点遍历
        *   `XElement` 方法命名
        *   `XElement` 表示
    *   XML 加载
    *   `XPath` 表达式
*   字面量
    *   布尔
    *   字符
    *   整数
    *   实数
    *   字符串
    *   逐字字符串
*   `Lock` 语句
*   日志记录技术。*参见* 调试技术
*   逻辑非运算符
*   循环语句。*参见* 迭代语句

![images](img/square1.jpg)  **M**

*   `Main()` 函数
    *   命令行参数
    *   `Int` 状态
    *   静态测试函数
*   托管代码 *vs*. 非托管代码
*   标记与压缩算法
*   `Marshall` 类
*   `Max()` 聚合方法
*   成员可访问性
    *   与类可访问性
    *   默认参数
    *   *vs*. 方法重载
    *   `internal` 修饰符
    *   `internal` 级别访问
    *   `internal protected` 修饰符
    *   级别
*   方法重载
    *   *vs*. 默认参数
    *   隐式转换
    *   方法隐藏
*   命名参数
*   可变长度参数列表
*   方法重载
    *   *vs*. 默认参数
    *   隐式转换
    *   方法隐藏
*   `Min()` 聚合方法
*   多播
*   多维数组
*   多重约束
*   多个接口
    *   显式接口
    *   实现隐藏
*   多重排序顺序
*   乘法运算符
*   可变结构体
*   互斥锁

![images](img/square1.jpg)  **N**

*   命名迭代器
*   命名空间
    *   程序集
    *   注释
    *   设计决策
    *   与解析
    *   前缀
    *   语句
    *   `XDocument`
    *   `XText` 实例
*   命名约定，C#
*   本机映像生成器 (NGEN)
*   嵌套类
*   .NET 基类库。*参见* 基类库 (BCL)
*   .NET 公共语言运行时 (CLR)
*   .NET 框架
    *   设计指南
        *   引用类型指南
        *   值类型指南
    *   `GetHashCode()` 函数
    *   对象相等性
    *   `ToString()` 函数
*   NGEN。*参见* 本机映像生成器 (NGEN)
*   可为空类型
    *   C# 行为 *与* 数据库行为
    *   客户跟踪系统示例
    *   定义
    *   与相等性
    *   空合并
    *   使用
*   空合并
*   空合并运算符
*   `NumberFormatInfo` 格式字符串
*   数字格式字符串
*   数字预缩放器
*   数值加法运算符
*   数值解析
    *   `TryParse()`
*   数值提升
*   数值类型格式化
    *   自定义格式字符串
    *   小数点
    *   数字或空格占位符
    *   数字或零占位符
    *   转义与字面量
    *   指数表示法
    *   组分隔符
    *   数字预缩放器
    *   百分比表示法
    *   节分隔符
    *   标准格式字符串
        *   货币
        *   十进制
        *   定点
        *   常规
        *   十六进制
        *   数字
        *   `NumberFormatInfo`
        *   往返
        *   科学计数法（指数）
*   数值类型
    *   已检查的转换
    *   转换与成员查找
    *   显式转换

![images](img/square1.jpg)  **O**

*   混淆器
*   对象类型转换
*   对象枚举
    *   启用
    *   枚举器与 foreach
    *   历史
*   迭代器
    *   与泛型类型
    *   命名迭代器
    *   与资源管理
*   对象相等性
*   对象初始化器
*   ObjectModel 集合
*   `OfType()` 子集方法
*   `OnKey` 方法
*   运算符重载
    *   二元运算符
    *   复数类
    *   定义
    *   示例
    *   指南
    *   限制
    *   一元运算符
*   运算符
    *   算术运算符
        *   加法运算符
        *   按位求补
        *   除法运算符
        *   自增与自减运算符
        *   左移与右移运算符
        *   乘法运算符
        *   取余运算符
        *   减法运算符
        *   一元负号
        *   一元正号
    *   赋值运算符
        *   复合赋值
        *   简单赋值
    *   条件运算符
    *   逻辑非运算符
    *   空合并运算符
    *   数值提升
    *   优先级顺序
    *   关系运算符
    *   类型运算符
        *   `as` 运算符
        *   `is` 运算符
        *   `typeof`
    *   `typeof` 运算符
    *   用户定义的运算符
*   `OrderByDescending()` 排序方法
*   `OrderBy()` 排序方法
*   排序方法
*   运算符重载。*参见* 运算符重载

![images](img/square1.jpg)  **P**

*   并行编程
    *   `async`、`await` 与并行操作
    *   `async` 关键字
    *   `await` 关键字
    *   数据并行
    *   设计指南
    *   缺点
    *   历史
    *   .NET 框架支持
    *   PLinq
    *   任务并行库，返回值
    *   任务与完成端口方法
    *   任务与并行操作
    *   线程编号
    *   线程池
*   参数命名
*   分部类与分部方法
*   百分号表示法
*   平台调用 (P/Invoke)
*   PLinq
*   指针与声明式固定
*   `Point` 结构体
*   运算符优先级
*   预处理
    *   指令
    *   内联警告控制
    *   预处理器表达式
    *   预处理器函数
    *   `#line` 函数
    *   `#region` 和 `#endregion` 函数
    *   区域滥用
    *   `#warning` 和 `#error` 函数
*   预处理器表达式
*   预处理器函数
    *   `#line` 函数
    *   `#region` 和 `#endregion` 函数
    *   区域滥用
    *   `#warning` 和 `#error` 函数
*   私有构造函数
*   `Process` 类
    *   输出重定向
    *   进程完成检测
*   进程元数据捕获
*   探查器
*   属性
    *   可访问性
    *   访问器
    *   自动属性
    *   定义
    *   效率
    *   *与*字段
    *   格式化
    *   与继承
    *   方法
    *   混合可访问性演变
    *   只读属性
    *   静态属性
    *   使用属性
    *   值设置，副作用
    *   虚拟属性
    *   只写属性

![images](img/square1.jpg)  **问**

*   查询表达式
*   查询生成

![images](img/square1.jpg)  **答**

*   `Range()` 生成器方法
*   只读字段
*   只读属性
*   实数字面量
*   引用类型指南
*   反射
    *   函数调用
    *   泛型
    *   过程
    *   类型成员列表
    *   程序集中的类型列表
*   `#Region` 函数
    *   区域滥用
*   正则表达式
*   关系运算符重载
*   关系运算符
*   取余运算符
*   `Remove()` 方法
*   `Repeat()` 生成器方法
*   资源管理与迭代器
*   返回码
*   返回语句
*   `Reverse()` 函数
*   `Reverse()` 排序方法
*   往返格式字符串
*   运行时代码生成
    *   算法中的代码
    *   代码调用
    *   代码翻译与加载
    *   设计指南

![images](img/square1.jpg)  **S**

*   安全事件调用
*   安全函数指针
*   科学计数法（指数）格式字符串
*   密封类
*   节分隔符
*   选择语句
    *   `if` 语句
    *   `switch` 语句
*   `SelectMany()` 方法
*   `Select()` 方法
*   `SequenceEqual()` 条件方法
*   序列方法
    *   聚合方法
    *   条件方法
    *   提取方法（*参见* 提取方法）
    *   生成器方法
    *   `GroupBy()` 方法
    *   `Join()` 方法
    *   排序方法
    *   子集方法
    *   转换方法（*参见* 转换方法）
    *   全序列方法
*   序列化
    *   自定义
    *   XML
    *   `XmlSerializer` 或 `XElement`
*   串行端口
*   移位运算符
*   简单赋值运算符
*   `Single()` 方法
*   `SingleOrDefault()` 方法
*   单例
*   `Skip()` 子集方法
*   `SkipWhile()` 子集方法
*   `Sort()` 函数
*   排序与搜索功能
    *   临时排序顺序
    *   哈希码的使用
    *   多重排序顺序
    *   关系运算符重载
    *   排序顺序规范
*   SQL
    *   数据库访问
    *   数据修改
    *   相等性
    *   阻抗不匹配
    *   Linq 查询
    *   Linq to Entities
    *   查询与类生成
    *   存储过程
    *   表连接
    *   工作原理
*   标准格式字符串
    *   货币
    *   十进制
    *   定点数
    *   常规
    *   十六进制
    *   数字
    *   `NumberFormatInfo`（数字格式信息）
    *   往返格式
    *   科学计数法（指数）
*   语句
    *   `catch` 语句
    *   `checked` 语句
    *   `finally` 语句
    *   迭代语句
        *   `do` 语句
        *   `foreach` 语句
        *   `for` 语句
        *   `while` 语句
    *   跳转语句
        *   `break` 语句
        *   `continue` 语句
        *   `goto` 语句
        *   `return` 语句
    *   `lock` 语句
    *   选择语句
        *   `if` 语句
        *   `switch` 语句
    *   `try` 语句
    *   `unchecked` 语句
    *   `using` 语句
    *   `yield` 语句
*   静态类
*   静态构造函数
*   静态字段
*   静态成员函数
*   静态成员
*   静态属性
*   静态测试函数
*   存储过程
*   `StreamReader` 类
*   `StreamWriter` 类
*   `StringBuilder`
    *   方法
    *   属性
    *   字符串创建
*   字符串连接运算符
*   字符串索引
*   字符串驻留
*   字符串字面量
*   字符串
    *   比较和搜索方法
    *   编码和转换
    *   字面量
    *   修改方法
    *   对象到字符串的转换
*   正则表达式
    *   复杂解析
    *   选项
    *   拆分函数
*   `StringBuilder`
    *   方法
    *   属性
    *   字符串创建
*   结构体
    *   和构造函数
    *   装箱
    *   设计指南
    *   不可变类
    *   和接口
    *   可变结构体
    *   点结构体
    *   拆箱
*   减法运算符
*   `Sum()` 聚合方法
*   `Switch` 语句
*   同步。*参见* 数据保护与同步
*   同步集合
*   `System.Array`
    *   排序和搜索支持
    *   临时排序顺序
    *   哈希码的使用
    *   多重排序顺序
    *   关系运算符重载
    *   排序顺序规范
*   `System.Array` 类型
    *   `BinarySearch()` 函数
    *   `IndexOf()` 函数
    *   `LastIndexOf()` 函数
    *   `Reverse()` 函数
    *   `Sort()` 函数
*   `System.Enum` 类型

![images](img/square1.jpg)  **T**

*   表连接
*   `Take()` 子集方法
*   `TakeWhile()` 子集方法
*   `Task` 方法
*   任务并行库
    *   返回值
*   测试工具/运行器
*   `TextReader` 类
*   `TextWriter` 类
*   `ThenByDescending()` 排序方法
*   `ThenBy()` 排序方法
*   线程处理。*另请参阅* 多线程
    *   访问重排序与易变性
    *   单例
    *   数据保护与同步
    *   示例
        *   互斥基原
        *   不可变对象
        *   互锁操作
        *   `lock` 语句
        *   互斥体
        *   数据非共享
    *   线程
    *   线程池
*   线程
*   联接
*   `WaitHandle` 抽象类
*   线程安全代码
*   `ToArray()` 方法
*   `ToDictionary()` 方法
*   `ToList()` 方法
*   `ToLookup()` 方法
*   顶级异常处理程序
*   `ToString()` 函数
*   `TraceSwitch`
*   转换方法
    *   `Cast()` 方法
    *   `SelectMany()` 方法
    *   `Select()` 方法
    *   `ToArray()` 方法
    *   `ToDictionary()` 方法
    *   `ToList()` 方法
    *   `ToLookup()` 方法
*   数据转换
*   树节点遍历
*   `Try` 块
*   `TryParse()`
*   `Try` 语句
*   类型
    *   别名
    *   转换
    *   显示更改
    *   推断
    *   `var` 用法
    *   程序集中的列表
    *   成员列表
    *   可为空类型（*参见* 可为空类型）
    *   运算符
        *   `as` 运算符
        *   `is` 运算符
        *   `typeof`
    *   `typeof` 运算符
*   类型化。*参见* 动态类型化

![images](img/square1.jpg)  **U**

*   一元减运算符
*   一元运算符
*   一元加运算符
*   拆箱
*   未检查的表达式
*   未检查的语句
*   `Union()` 整个序列方法
*   单元测试与 TDD
    *   测试工具/运行器
*   非托管代码 *与* 托管代码
*   不安全代码
    *   使用指南
        *   动态类型化
*   用户定义的转换
    *   类，转换前与转换后
    *   结构体之间的转换
    *   设计指南
        *   添加转换
        *   转换的替代版本
        *   复杂类型转换
        *   转换查找
        *   隐式转换
        *   与层次结构的单一转换（双向）
        *   示例
            *   转换前与转换后
        *   静态函数
*   用户定义的异常类
*   用户定义的运算符
*   用户定义的 `switch`
*   使用属性
*   `using` 语句

![images](img/square1.jpg)  **V**

*   值类型指南
*   值类型。*参见* 结构体
*   变量捕获
*   可变长度参数列表
*   变量作用域
*   逐字字符串
*   版本控制
    *   编码规范
    *   定义
    *   外部程序集别名
    *   场景
    *   类型别名
*   虚函数
*   虚属性
*   易变性

![images](img/square1.jpg)  **W**

*   `WaitHandle` 抽象类
*   `#Warning` 函数
*   网页读取
*   `Where()` 子集方法
*   `while` 语句
*   整个序列方法
*   Windows 回调
*   只写属性

![images](img/square1.jpg)  **X**

*   `XDocument`
*   `XElement` 方法命名
*   `XElement` 表示
*   XML
    *   创建
    *   命名空间
    *   注释
    *   设计决策
    *   前缀
    *   `XDocument`
    *   `XText` 实例
    *   解析
        *   元素值访问
        *   命名空间与解析
        *   节点表达式
        *   树节点遍历
        *   `XElement` 方法命名
        *   `XElement` 表示
    *   XML 加载
    *   `XPath` 表达式
*   XML 文档
    *   编译器支持标签
    *   文件
    *   实际文档生成
    *   标签
*   XML 序列化
    *   `XmlSerializer` 或 `XElement`
*   `XPath` 表达式
*   `XText` 实例

![images](img/square1.jpg)  **Y**

*   `yield` 语句

![images](img/square1.jpg)  **Z**

*   `Zip()` 整个序列方法