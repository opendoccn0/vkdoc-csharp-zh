# 21. 异常处理

摘要

异常处理允许程序员处理程序中可能出现的意外情况。例如，考虑使用 `System.IO` 命名空间中的 `StreamReader` 类打开文件。要查看此类可能抛出哪些类型的异常，可以在 Visual Studio 中将光标悬停在类名上。例如，`System.IO` 异常 `FileNotFoundException` 和 `DirectoryNotFoundException`。如果发生其中任何一个异常，程序将终止并显示错误消息。

```
using System;
using System.IO;

class ErrorHandling
{
  static void Main()
  {
    // 运行时错误
    StreamReader sr = new StreamReader("missing.txt");
  }
}
```

## Try-catch 语句

为避免程序崩溃，必须使用 try-catch 语句捕获异常。该语句由一个包含可能导致异常的代码的 try 块，以及一个或多个 catch 子句组成。如果 try 块成功执行，程序将在 try-catch 语句之后继续运行。但是，如果发生异常，执行将传递给第一个能够处理该异常类型的 catch 块。

```
try
{
  StreamReader sr = new StreamReader("missing.txt");
}
catch
{
  Console.Write("File not found");
}
```

## Catch 块

由于上面的 catch 块未设置为处理任何特定异常，因此它将捕获所有异常。这等效于捕获 `System.Exception` 类，因为所有异常都派生自该类。

`catch (Exception) {}`

要捕获更具体的异常，catch 块需要放在更通用的异常之前。

`catch (FileNotFoundException) {}`

`catch (Exception) {}`

catch 块可以选择定义一个异常对象，该对象可用于获取有关异常的更多信息，例如错误的描述。

```
catch (Exception e)
{
  Console.Write("Error: " + e.Message);
}
```

## Finally 块

作为 try-catch 语句中的最后一个子句，可以添加一个 finally 块。此块用于清理在 try 块中分配的某些资源。通常，有限的系统资源和图形组件在不再需要时需要以这种方式释放。无论是否发生异常，finally 块中的代码都将始终执行。即使 try 块以跳转语句（例如 return）结束，情况也是如此。

在前面使用的示例中，如果在 try 块中成功打开了文件，则应将其关闭。这在下一个代码段中正确完成。为了能够从 finally 子句中访问 `StreamReader` 对象，必须在 try 块外部声明它。请记住，如果忘记关闭流，垃圾回收器最终会为您关闭它，但自己动手是一种良好的实践。

```
StreamReader sr = null;
try
{
  sr = new StreamReader("missing.txt");
}
catch (FileNotFoundException) {}
finally
{
  if (sr != null) sr.Close();
}
```

上面的语句称为 try-catch-finally 语句。可以省略 catch 块以创建 try-finally 语句。此语句不会捕获任何异常。相反，它将确保正确处置在 try 块中分配的任何资源。如果分配的资源不抛出任何异常，这可能很有用。例如，`System.Drawing` 命名空间中的 `Bitmap` 类就是这样的类。

```
using System.Drawing;
//  ...
Bitmap b = null;
try
{
  b = new Bitmap(100, 100);
  System.Console.WriteLine("Width: "  + b.Width +
                         ", Height: " + b.Height);
}
finally
{
  if (b != null) b.Dispose();
}
```

请注意，在使用控制台项目时，需要手动添加对 `System.Drawing` 程序集的引用，才能访问这些成员。为此，请在解决方案资源管理器窗口中右键单击“引用”文件夹，然后选择“添加引用”。然后从“.NET”选项卡中选择 `System.Drawing` 程序集，然后单击“确定”将其引用添加到您的项目中。

## Using 语句

using 语句为编写 try-finally 语句提供了一种更简单的语法。此语句以 `using` 关键字开头，后跟要获取的资源（在括号中指定）。然后包含一个代码块，在该代码块中可以使用所获取的资源。当代码块执行完毕时，会自动调用对象的 `Dispose` 方法进行清理。此方法来自 `System.IDisposable` 接口，因此指定的资源必须实现此接口。下面的代码执行与上一个示例相同的功能，但代码行数更少。

```
using System.Drawing;
//  ...
using (Bitmap b = new Bitmap(100, 100))
{
  System.Console.WriteLine("Width: "  + b.Width +
                         ", Height: " + b.Height);
}
```

## 抛出异常

当方法遇到无法恢复的情况时，它可以生成一个异常来向调用者指示该方法已失败。这是使用 `throw` 关键字后跟一个派生自 `System.Exception` 的类的新实例来完成的。

```
static void MakeError()
{
  throw new System.DivideByZeroException("My Error");
}
```

然后，异常将沿着调用堆栈向上传播，直到被捕获。如果调用者捕获了异常但无法从中恢复，则可以使用仅包含 `throw` 关键字的语句重新抛出该异常。

```
static void Main()
{
  try { MakeError(); } catch { throw; }
}
```

如果没有更多的 try-catch 语句，程序将停止执行并显示错误消息。

