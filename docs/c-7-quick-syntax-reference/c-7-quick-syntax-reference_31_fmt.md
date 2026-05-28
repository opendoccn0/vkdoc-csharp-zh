# 30. 异步方法

异步方法是一种可以在执行完毕之前就返回的方法。任何执行可能长时间运行任务（例如访问 Web 资源或读取文件）的方法，都可以通过异步化来提高程序的响应性。这在图形应用程序中尤其重要，因为在用户界面线程上执行时间过长的任何方法都会导致程序在等待该方法完成时失去响应。

## async 和 await 关键字

C# 5 引入了 `async` 和 `await` 关键字，允许使用与同步（常规）方法类似的简单结构来编写异步方法。`async` 修饰符指定该方法是异步的，因此它可以包含一个或多个 `await` 表达式。`await` 表达式由 `await` 关键字后跟一个可等待的方法调用组成。

```csharp
class MyApp
{
    async void MyAsync()
    {
        System.Console.Write("A");
        await System.Threading.Tasks.Task.Delay(2000);
        System.Console.Write("C");
    }
}
```

此方法将同步执行，直到遇到 `await` 表达式，此时该方法被挂起，执行权返回给调用者。被等待的任务被安排在同一个线程的后台运行。在这个例子中，任务是一个定时延迟，将在 2000 毫秒后完成。任务完成后，异步方法的剩余部分将继续执行。

从 `Main` 调用此异步方法将输出“A”，然后是“B”，延迟后再输出“C”。注意这里使用了 `ReadKey` 方法来防止控制台程序在异步方法完成之前退出。

```csharp
static void Main()
{
    new MyApp().MyAsync();
    System.Console.Write("B");
    System.Console.ReadKey();
}
```

## 异步返回类型

在 C# 5 中，异步方法可以具有三种内置返回类型之一：`Task<T>`、`Task` 和 `void`。指定 `Task` 或 `void` 表示该方法不返回值，而 `Task<T>` 表示它将返回一个类型为 `T` 的值。与 `void` 不同，`Task` 和 `Task<T>` 类型是可等待的，因此调用者可以使用 `await` 关键字挂起自身，直到任务完成。`void` 类型主要用于定义异步事件处理程序，因为事件处理程序需要 `void` 返回类型。

## 自定义异步方法

为了异步调用一个方法，需要将其包装在另一个返回已启动任务的方法中。为了说明，下面的方法定义、启动并返回一个任务，该任务需要 2000 毫秒执行，然后返回字母“Y”。这里为了简洁，使用 lambda 表达式来定义任务。

```csharp
using System.Threading.Tasks;
using System.Threading;
// ...
Task MyTask()
{
    return Task.Run( () => {
        Thread.Sleep(2000);
        return "Y";
    });
}
```

这个任务方法可以从一个异步方法中异步调用。这些方法的命名约定是在方法名后追加“Async”。本例中的异步方法等待任务的结果，然后打印它。

```csharp
async void MyTaskAsync()
{
    string result = await MyTask();
    System.Console.Write(result);
}
```

异步方法的调用方式与常规方法相同，如下面的 `Main` 方法所示。程序的输出将是“XY”。

```csharp
static void Main()
{
    new MyApp().MyTaskAsync();
    System.Console.Write("X");
    System.Console.ReadKey();
}
```

## 扩展的返回类型

C# 7.0 放宽了对异步方法可使用的返回类型的限制。当异步方法返回常量结果或可能同步完成时，这非常有用，因为在这种情况下，额外分配一个 `Task` 对象可能会带来不必要的性能开销。其条件是返回类型必须实现 `GetAwaiter` 方法，该方法返回一个 awaiter 对象。为了利用这一新特性，.NET 提供了 `ValueTask<T>` 类型，这是一种包含此方法的轻量级值类型。

举例来说，下面的 `PowTwo` 异步方法返回参数的二次幂（a²）结果。如果参数在正负十以内，它会同步执行，因此返回 `ValueTask<double>` 类型，以避免在这种情况下分配 `Task` 对象。请注意，这里的 `Main` 方法带有 `async` 修饰符。从 C# 7.1 开始允许这样做，用于像 `Main` 方法直接调用异步方法的情况。

```csharp
using System.Threading.Tasks;
public class MyAsyncValueTask
{
    static async Task Main()
    {
        double d = await PowTwo(10);
        System.Console.WriteLine(d); // "100"
    }
    private static async ValueTask<double> PowTwo(double a)
    {
        if (a > -10 && a < 10) { return System.Math.Pow(a, 2); }
        return await Task.Run(() => System.Math.Pow(a, 2));
    }
}
```

要使用 `ValueTask` 类型，你需要向项目添加一个 NuGet 包。NuGet 是一个包管理器，为 Visual Studio 提供免费的开源扩展。通过右键单击解决方案资源管理器中的“引用”并选择“管理 NuGet 包”来添加该包。切换到“浏览”选项卡并搜索“Tasks”，以找到 `System.Threading.Tasks.Extensions` 包。选择此包并单击安装。

# A

## 抽象类和接口
`GetArea` 成员

## 访问级别
指南

## 内部类
`internal` `private` `private protected` `protected` `protected internal` `public` 顶级

## 访问器

## 算术运算符

## 数组
访问 分配 赋值 声明 定义 交错 矩形

## 赋值运算符
组合 递增和递减运算符

## 异步方法
`async` 和 `await` 关键字 自定义 扩展的返回类型 返回类型

## 自动实现的属性

# B

## `Base` 关键字

## 二元运算符重载

## 位运算符

## `Bool` 类型

# C

## 调用方法

## `Catch` 块

## `Char` 类型

## 类
访问对象成员 构造函数链 默认 重载 默认值 析构函数 字段和方法 垃圾回收器 初始字段值 接口 可为空类型 空合并运算符 空条件运算符 `null` 关键字 对象创建 对象初始化器 分部 `this` 关键字

## 注释

## 比较运算符

## 条件编译

## 条件语句
`goto` 语句 `if` 语句 `switch` 语句 三元运算符

## 控制台

## 编译

## 常量
字段 指南 参数中 `readonly` 构造函数链 默认 重载 转换方法 显式 隐式

## C# 项目
创建 Hello World IDE IntelliSense 自定义异步方法

# D

## 数据类型

## 默认构造函数

## 委托
匿名方法 定义 泛型 lambda 表达式 多播 参数 签名 静态 语法

## 析构函数

## 诊断指令

## `Do-while` 循环

# E

## 枚举
访问级别和作用域 常量类型 常量值 定义 方法 `switch` 语句 转义字符

## 事件
访问级别 调用方 泛型 处理程序 发布方 引发 订阅方

## 异常筛选器

## 异常处理
`catch` 块 异常筛选器 `finally` 块 `StreamReader` 类 `throw` 关键字 `try-catch` 语句 `using` 语句

## 显式转换方法

## 表达式 lambda

## 扩展的返回类型

# F

## 字段初始化器

## `Finally` 块

## 浮点类型

## `Foreach` 循环

## `For` 循环

## 功能

## 接口

# G, H

## 垃圾回收器

## 泛型
调用方法 类 类继承 约束 默认值 委托 事件 接口 方法和对象 类型参数

## `Goto` 语句

# I

## `If` 语句

## 隐式转换方法

## 索引器
数据 `get` 和 `set` 访问器 重载 参数

## 继承
装箱 向下转换和向上转换 `is` 和 `as` 运算符 `object` 类 模式匹配 `Rectangle` 类 拆箱

## 内部类

## 整数类型

## 集成开发环境 (IDE)
IntelliSense

## 接口
类 定义 功能 `IComparable` 签名 内部访问

# J, K

## 交错数组

# L

## Lambda 表达式

## 语言版本

## 行指令

## 局部常量

## 局部方法

## 逻辑运算符

## 循环
`break` 和 `continue` `do-while` `for` `foreach` `while`

# M

## 方法
调用 定义 局部 命名参数 可选参数 `out` 关键字 重载 参数 `params` 关键字 按引用传递 按值传递 `ref` 关键字 返回语句 值类型和引用类型

## 多播委托

# N

## 命名参数

## 命名空间
访问 定义 嵌套 `using` 指令 `using static` 指令 嵌套命名空间

## 可为空类型

## 空合并运算符

## 空条件运算符

## `Null` 关键字

# O

## 对象初始化器

## 运算符重载
算术/位运算 二元 `MyNum` 对象 返回类型和参数 `true` 和 `false` 一元

## 运算符
算术 赋值 位运算 比较 定义 逻辑 优先级

## `Out` 关键字

# P, Q

## `Params` 关键字

## 分部类

## 按引用传递

## 按值传递

## 预处理器
条件编译 符号 `#define` 指令 `#error` 和 `#warning` 指令 `#if` 和 `#endif` 指令 `#line` 指令 `#region` 和 `#endregion` 指令 指令 语法

## `Private` 访问

## `Private protected` 访问

## 属性
访问级别 访问器 优势 自动实现 只读和只写

## `Protected` 访问

## `Protected internal` 访问

## `Public` 访问

# R

## 只读和只写属性

## 矩形数组

## 递归方法

## 重定义成员
`base` 关键字 隐藏 名称、参数和返回类型 重写 `sealed` 关键字

## `Ref` 关键字

## 区域指令

## 返回语句

# S

## `Sealed` 关键字

## 语句 lambda

## `Static` 访问
成员 类 构造函数 扩展方法 字段 实例 方法

## 方法

## 字符串
比较 连接 定义 转义字符 成员 `StringBuilder` 类

## 结构体
构造函数 字段初始化器 指南 继承 变量

## `Switch` 语句

# T

## 三元运算符

## `This` 关键字

## 抛出异常

## 顶级访问级别

## `True` 和 `false` 运算符重载

## `Try-catch` 语句

# U

## 一元运算符重载

## `using` 语句

# V

## 值类型和引用类型

## `var` 关键字

## 变量
赋值 `bool` 类型 `char` 类型 数据类型 声明 定义 浮点类型 整数类型 作用域

## Visual Studio
编译

# W, X, Y, Z

## `While` 循环