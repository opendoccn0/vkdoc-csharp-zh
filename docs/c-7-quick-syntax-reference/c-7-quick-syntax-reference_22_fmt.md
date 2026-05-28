# 21. 异常处理

异常处理允许程序员处理程序中可能出现的意外情况。例如，考虑使用 `System.IO` 命名空间中的 `StreamReader` 类打开文件。要查看此类可能抛出的异常类型，可以将光标悬停在 Visual Studio 中的类名上。例如，可能会看到 `System.IO` 异常 `FileNotFoundException` 和 `DirectoryNotFoundException`。如果发生这些异常中的任何一个，程序将终止并显示错误消息。

```csharp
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

## Try-Catch 语句

为了避免程序崩溃，必须使用 `try-catch` 语句来捕获异常。该语句由一个包含可能引发异常的代码的 `try` 块，以及一个或多个 `catch` 子句组成。如果 `try` 块成功执行，程序将在 `try-catch` 语句之后继续运行。然而，如果发生异常，执行流程将传递给第一个能够处理该异常类型的 `catch` 块。

```csharp
try
{
    StreamReader sr = new StreamReader("missing.txt");
}
catch
{
    Console.WriteLine("File not found");
}
```

## Catch 块

由于前面的 `catch` 块未设置为处理任何特定异常，因此它将捕获所有异常。这相当于捕获 `System.Exception` 类，因为所有异常都派生自该类。

```csharp
catch (Exception) {}
```

要捕获更具体的异常，需要将该 `catch` 块放在更通用的异常之前。

```csharp
catch (FileNotFoundException) {}
catch (Exception) {}
```

`catch` 块可以选择定义一个异常对象，该对象可用于获取有关异常的更多信息，例如错误的描述。

```csharp
catch (Exception e)
{
    Console.WriteLine("Error: " + e.Message);
}
```

## 异常筛选器

异常筛选器是在 C# 6 中新增的，允许 `catch` 块包含条件。该条件使用 `when` 关键字附加到 `catch` 块。只有当条件计算结果为 `true` 时，才会捕获匹配的异常，如下例所示。

```csharp
try
{
    StreamReader sr = new StreamReader("missing.txt");
}
catch (FileNotFoundException e)
when (e.FileName.Contains(".txt"))
{
    Console.WriteLine("Missing text file: " + e.FileName);
}
```

使用异常筛选器时，同一异常类型可能出现在多个 `catch` 子句中。此外，在某些情况下，可以将更通用的异常放在更具体的异常之前。在下一个示例中，所有异常都通过调用一个日志记录方法作为异常筛选器来记录。由于该方法返回 `false`，因此不会捕获通用异常，从而允许另一个 `catch` 块来处理该异常。

```csharp
using System;
using System.IO;
static class ErrorHandling
{
    // 扩展方法
    public static bool LogException(this Exception e)
    {
        Console.Error.WriteLine($"Exception: {e}");
        return false;
    }
    static void Main()
    {
        try
        {
            var sr = new StreamReader("missing.txt");
        }
        catch (Exception e) when (LogException(e))
        {
            // 永远不会到达这里
        }
        catch (FileNotFoundException)
        {
            // 实际处理异常
        }
    }
}
```

请注意此处 `var` 关键字的使用，它让编译器根据赋值来确定局部变量的类型。在这种情况下，当变量的类型从赋值中显而易见时，可以使用 `var` 来缩短代码并可以说提高可读性。当你不确定变量是什么类型时，可以将鼠标悬停在 IDE 中的变量上以显示其类型。请记住，`var` 仅当局部变量同时声明和初始化时才能使用。

## Finally 块

作为 `try-catch` 语句中的最后一个子句，可以添加一个 `finally` 块。此块用于清理在 `try` 块中分配的某些资源。通常，有限的系统资源和图形组件在不再需要时需要以这种方式释放。无论是否发生异常，`finally` 块中的代码都将始终执行。即使 `try` 块以跳转语句（例如 `return`）结束，情况也是如此。

在前面使用的示例中，如果在 `try` 块中成功打开了文件，则应将其关闭。这在下一个代码段中正确完成。为了能够从 `finally` 子句访问 `StreamReader` 对象，必须在 `try` 块之外声明它。请记住，如果你忘记关闭流，垃圾回收器最终会为你关闭它，但自己关闭是一种良好的实践。

```csharp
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

前面的语句称为 `try-catch-finally` 语句。也可以省略 `catch` 块以创建 `try-finally` 语句。此语句不会捕获任何异常。相反，它将确保正确释放在 `try` 块中分配的任何资源。如果分配的资源不会引发任何异常，这可能很有用。例如，这样的类将是 `System.Drawing` 命名空间中的 `Bitmap`。

```csharp
using System.Drawing;
// ...
Bitmap b = null;
try
{
    b = new Bitmap(100, 100);
    System.Console.WriteLine("Width: "  + b.Width + ",
Height: " + b.Height);
}
finally
{
    if (b != null) b.Dispose();
}
```

请注意，在使用控制台项目时，需要手动添加对 `System.Drawing` 程序集的引用，才能访问这些成员。为此，请在解决方案资源管理器窗口中右键单击“引用”文件夹，然后选择“添加引用”。然后从“程序集” ➤ “框架”中，选择 `System.Drawing` 程序集，然后单击“确定”将其引用添加到项目中。

## using 语句

`using` 语句为编写 `try-finally` 语句提供了一种更简单的语法。此语句以 `using` 关键字开头，后跟要获取的资源（在括号中指定）。然后它包含一个代码块，在该代码块中可以使用获取的资源。当代码块执行完毕时，会自动调用对象的 `Dispose` 方法进行清理。此方法来自 `System.IDisposable` 接口，因此指定的资源必须实现此接口。以下代码执行与上一个示例相同的功能，但代码行数更少。

```csharp
using System.Drawing;
// ...
using (Bitmap b = new Bitmap(100, 100))
{
    System.Console.WriteLine("Width: "  + b.Width + ",
Height: " + b.Height);
}
```

## 引发异常

当方法遇到无法恢复的情况时，它可以生成一个异常来向调用者指示该方法已失败。这是使用 `throw` 关键字后跟一个派生自 `System.Exception` 的类的新实例来完成的。

```csharp
static void MakeError()
{
    throw new System.DivideByZeroException("My Error");
}
```

然后，异常将沿着调用堆栈向上传播，直到被捕获。如果调用者捕获了异常但无法从中恢复，则可以使用仅 `throw` 关键字重新引发该异常。如果没有更多的 `try-catch` 语句，程序将停止执行并显示错误消息。

```csharp
static void Main()
{
    try { MakeError(); } catch { throw; }
}
```

作为语句，`throw` 关键字不能用于需要表达式的上下文中，例如在三元语句内部。C# 7.0 改变了这一点，允许 `throw` 也用作表达式。这扩展了可以引发异常的位置，例如在以下 null 合并表达式中。

```
using System;
class MyClass
{
    private string _name;
    public string name
    {
        get => _name;
        set => _name = value ?? throw new
        ArgumentNullException(nameof(name)+" was null");
    }
    static void Main()
    {
        MyClass c = new MyClass();
        c.name = null; // 异常：name was null
    }
}
```

请注意此处 `nameof` 表达式的使用，它是在 C# 6 中引入的。此表达式将括号内的符号转换为字符串。如果属性被重命名，其好处就会显现出来，因为 IDE 可以找到并重命名此符号。如果改用字符串，则不会出现这种情况。