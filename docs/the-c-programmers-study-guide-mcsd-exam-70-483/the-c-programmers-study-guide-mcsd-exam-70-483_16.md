# 9. 异常处理与验证应用程序输入



## 异常简介

异常是在运行时（应用程序运行期间）发生的意外错误。有时程序员并不知道运行时可能发生何种异常。例如，代码正在读取文件，但文件在读取位置缺失；正在通过网络访问或读取数据，但网络不可用；或者正在将某种数据加载到内存中，但系统内存不足，等等。在这些情况下，程序员编写的代码是正确的，但由于不可控因素，仍可能发生异常。

如果异常未得到妥善处理，它们可能会中断正在运行的程序的执行。为了处理异常，我们将可疑代码写在 `try-catch` 块中。当捕获到异常时，可以使用其对象来读取异常的详细信息，例如错误消息和异常堆栈等。

从编程角度来看，异常是一个 C# 类（`System.Exception`）。开发者可以通过继承 `System.Exception` 类来创建自定义异常，并对其进行相应定制。当开发者希望向 C# 代码提供自己的错误消息时，自定义异常非常有用。

以下是运行时可能发生的一些常见 .NET 异常列表。

- `System.Exception` 由系统或正在运行的应用程序引发，用于报告错误。
- `InvalidOperationException` 在对象的状态无法调用方法或执行表达式时引发。
- `ArgumentException` 在调用方法且其某个参数不符合参数规范时引发。
- `ArgumentNullException` 在调用方法且其某个参数参数为 `null` 时引发。
- `ArgumentOutOfRangeException` 在参数值超出所调用方法参数类型定义的值范围时引发。
- `NullReferenceException` 在尝试使用未初始化的引用，或尝试访问内存中未初始化的类型的成员时引发。
- `IndexOutOfRangeException` 在数组索引尝试访问超出数组范围的内容时引发。
- `StackOverflowException` 在堆栈包含过多嵌套方法且无法添加更多方法执行时引发。
- `OutOfMemoryException` 在内存不足无法运行程序时引发。
- `ArithmeticException` 在算术运算出错时引发。
- `DivideByZeroException` 在尝试将整数或十进制值除以零时引发。
- `OverflowException` 在算术运算返回的值超出数据类型范围时引发。
- `IOException` 在 IO 操作出错时引发。
- `DirectoryNotFoundException` 在尝试访问系统中未找到的目录时引发。
- `FileNotFoundException` 在尝试访问系统中未找到的文件时引发。
- `SqlException` 在 SQL 服务器返回警告或错误时引发。

## 处理异常

可以通过将可能引发运行时错误的代码写在 `try-catch` 或 `try-catch-finally` 块中来处理异常。

### `try-catch`

`try-catch` 是两个独立的块，它们共同处理异常。在 `try` 块中，我们编写可能在运行时引发异常的可疑代码；使用 `catch` 块来处理由 `try` 块中代码引发的异常，如下面的清单 9-1 所示。

**语法**

```
try
{
//编写可疑代码
}
catch
{
//发生异常时执行的操作
}
```

**代码片段**

```
using System;
namespace DemoProject
{
class Program
{
static void Main(string[] args)
{
int[] numbers = new int[2];
try
{
numbers[0] = 0;
numbers[1] = 1;
numbers[2] = 2;
foreach (int i in numbers)
{
Console.WriteLine(i);
}
}
catch
{
Console.WriteLine("抛出了一个异常");
}
}
}
}
//输出
抛出了一个异常
清单 9-1.
使用 try-catch 处理异常
```

**说明**

上述代码（清单 9-1）处理了异常，并且没有中断正在运行的程序的执行。

### `try-catch (ExceptionType ex)`

`try-catch` 是两个独立的块，它们共同处理异常。在 `try` 块中，我们编写可能在运行时引发异常的可疑代码；使用 `catch (ExceptionType ex)` 块来处理特定类型异常的对象。

**语法**

```
try
{
//编写可疑代码
}
Catch (ExceptionType ex)
{
//当指定类型的异常发生时执行的操作
}
```

**代码片段**

```
using System;
namespace DemoProject
{
class Program
{
static void Main(string[] args)
{
int[] numbers = new int[2];
try
{
numbers[0] = 0;
numbers[1] = 1;
numbers[2] = 2;
foreach (int i in numbers)
{
Console.WriteLine(i);
}
}
catch (IndexOutOfRangeException ex)
{
Console.WriteLine("错误消息: {0}", ex.Message);
}
}
}
}
//输出
错误消息: 索引超出了数组界限。
清单 9-2.
使用 try-catch (ExceptionType ex) 处理特定异常实例
```

**说明**

`catch` 块处理了由 `try` 块引发的 `IndexOutOfRangeException` 对象。`ex.Message` 属性用于显示异常的错误消息。

**代码片段**

```
using System;
namespace DemoProject
{
class Program
{
static void Main(string[] args)
{
int[] numbers = new int[2];
try
{
numbers[0] = 0;
numbers[1] = 1;
numbers[2] = 2;
foreach (int i in numbers)
{
Console.WriteLine(i);
}
}
catch (Exception ex)
{
Console.WriteLine("错误消息: {0}", ex.Message);
Console.WriteLine("异常类型: {0}", ex.GetType());
}
}
}
}
//输出
错误消息: 索引超出了数组界限。
异常类型: System.IndexOutOfRangeException
清单 9-3.
使用 try-catch (Exception ex) 处理所有异常实例
```

**说明**

`System.Exception` 是所有异常类型的基类，因此我们可以使用 `catch (Exception ex)` 来处理那些我们不知道其类型的异常。当在 `catch {}` 中处理异常时，我们可以使用 `ex.GetType()` 方法来获取异常的类型。此外，最佳实践是在 `catch` 块中编写 `Exception` 类，因为异常可能由多种原因引起。

### `try-catch (ExceptionType)`

`try-catch` 是两个独立的块，它们共同处理异常。在 `try` 块中，我们编写可能在运行时引发异常的可疑代码；在 `catch (ExceptionType)` 块中，我们处理特定类型的异常。但是，在 `catch (ExceptionType)` 中，我们无法持有异常对象的引用。

**语法**

```
try
{
//编写可疑代码
}
Catch (ExceptionType)
{
//当特定类型的异常发生时执行的操作
}
```

**代码片段**

```
using System;
namespace DemoProject
{
class Program
{
static void Main(string[] args)
{
int[] numbers = new int[2];
try
{
numbers[0] = 0;
numbers[1] = 1;
numbers[2] = 2;
foreach (int i in numbers)
{
Console.WriteLine(i);
}
}
catch (IndexOutOfRangeException)
{
Console.WriteLine("抛出了索引超出范围的异常");
}
}
}
}
//输出
抛出了索引超出范围的异常
清单 9-4.
使用 try-catch (ExceptionType) 处理特定异常
```

**说明**

`catch` 块处理类型为 `IndexOutOfRangeException` 的异常。`catch` 块无法持有 `IndexOutOfRangeException` 对象的引用。在 `catch` 块中，我们编写当引发特定类型异常时要执行的代码。



