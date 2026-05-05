# `System.Math` 类

```csharp
namespace System
{
    public static class Math
    {
        public const double E = 2.71828;
        public const double PI = 3.14159;
        public static int Abs(int val);
        public static int Min(int val1, int val2);
        public static int Max(int val1, int val2);
        public static double Round(double a);
        public static double Ceiling(double a);
        public static double Floor(double d);
        public static double Pow(double x, double y);
    }
}
```

除了`System.Math`之外，还有一个 .NET Micro Framework 特有的`Math`类，位于`Microsoft.SPOT`命名空间中（参见清单 4-19）。`Microsoft.SPOT.Math`类提供了用于计算正弦和余弦以及生成随机数的方法。

## 清单 4-19：`Microsoft.SPOT.Math`类

```csharp
namespace Microsoft.SPOT
{
    public static class Math
    {
        public static int Sin(int angle);
        public static int Cos(int angle);
        public static void Randomize();
        public static int Random(int modulo);
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC04.fm Page 67 Monday, March 24, 2008 3:15 PM

第 4 章 ■ 介绍 .NET Micro Framework 基类库

**67**

为什么微软要创建两个`Math`类？如果你仔细观察正弦和余弦函数，你会发现它们的方法签名与完整 .NET Framework 中的方法不同。在完整 .NET Framework 中，正弦和余弦方法期望一个弧度角作为浮点数，并返回一个介于 -1 和 1 之间的`double`值。另一方面，.NET Micro Framework 版本的正弦和余弦函数期望一个以度为单位的整数角度，并返回一个介于 -1000 和 1000 之间的整数值。

随机数不是由完整 .NET Framework 中的`System.Math`类生成的，而是由一个功能更丰富的独立`System.Random`类生成的。在 .NET Micro Framework 中，只有两个方法可用：`Randomize`用于初始化随机数生成器，`Random`用于生成随机数。`Random`方法返回一个随机整数值。生成的数字大于或等于零，且小于`modulo`值。

> **注意**：微软本可以将所有数学函数都集中到 .NET Micro Framework 的一个类中。然而，在 .NET Micro Framework 中，.NET 基类库的属性、方法、类或命名空间只是被精简了，并没有添加或修改任何新内容。.NET Compact Framework 已经以同样的方式采用了这种方法。用于 Windows CE 的 .NET Compact Framework 同样是完整 Windows .NET Framework 的一个子集。微软一致地使用这种模型，并选择它以便应用程序能够与完整 .NET Framework 保持兼容。因此，如果完整 .NET Framework 中的某个方法或属性得以保留，你可以信赖它与完整 .NET Framework 的原始版本兼容。

例如，如前所述，用于输出诊断消息的`Debug`类就是一个例子。

### 异常处理

当发生错误时会抛出异常。.NET Framework 使用异常来指示意外事件，而不是像以前那样使用返回值。

如果发生错误，正常的程序流程会被中断，并抛出一个异常实例来描述错误情况。该异常会被传递，直到被异常处理程序捕获并处理。如果不存在异常处理程序，则该异常会被操作系统捕获并处理，或者在 .NET Micro Framework 的情况下，由运行时系统处理。这意味着，如果异常未被捕获，程序将被终止。

运行在微控制器上的 .NET Micro Framework 应用程序绝不应被终止。停止嵌入式应用程序的唯一原因应该是关闭设备。

因此，你应该在应用程序中提供适当的异常处理。



### 异常处理

所有异常都是`System.Exception`类的子类。.NET Micro Framework 基类库中可用的异常如图 4-2 所示。但你可以自由地从`Exception`类或任何其他现有异常派生自己的自定义异常类。

**图 4-2.** .NET Micro Framework 基类库异常层次结构

#### 抛出异常

使用`throw`关键字抛出异常。可以传递一条消息来描述错误情况：

```csharp
throw new Exception("Text to describe the error situation.");
```

> **注意** 在.NET Micro Framework 的基类库中，所有异常在抛出时都不会向构造函数传递错误消息，这保持了较小的运行时占用空间。在处理异常时，只能通过数据类型来区分它们，因此，在抛出异常时，如果需要，由你来指定错误消息。

以下是抛出异常的另一个示例：

```csharp
public MyClass(string str, int count)
{
    if(str == null)
        throw new ArgumentNullException("str");
    if(count <= 0)
        throw new ArgumentOutOfRangeException("count", "Count must be positive.");
}
```

你可以使用异常来检查传递给方法的参数。如果参数无效，方法或构造函数会抛出异常。因此，你的方法永远不会被无效参数调用。对于因无效参数而抛出异常的情况，应使用`ArgumentException`或其子类之一（见图 4-2）。

> **注意** 异常应谨慎使用。切勿使用异常来控制执行流程（例如，代替`if`语句）。当无法通过再次请求无效数据来解决问题，或者资源缺失时，使用异常是一种良好的做法。

#### 捕获异常

如果在方法中抛出异常，该异常会向上冒泡到最近的异常处理程序。

如果没有异常处理程序，异常将由运行时环境处理。如果在运行时捕获到异常，调用该方法的线程将被终止。如果抛出异常的方法位于应用程序的主线程中，则应用程序将被终止。

如果要捕获异常，请将关键代码包含在`try-catch`块组合中。要捕获所有类型的异常，可以编写如下代码：

```csharp
try
{
    int a = 1;
    int b = 0;
    int c = a / b; //除以零将在此处抛出异常
}
catch
{
    Debug.Print("Division failed.");
}
```

除法失败，因为`a`被零除。

上述代码类似于以下代码片段：

```csharp
try
{
    ...
}
catch(Exception)
{
    ...
}
```

两个示例都会捕获任何异常类型。

一旦发生异常，`try`块中的剩余代码将被忽略，并执行`catch`块。如果没有发生异常，程序将永远不会分支到`catch`块，并且`try`块将完全执行。



