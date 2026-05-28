# 异常处理

异常处理允许程序员处理程序中可能出现的意外情况。例如，考虑使用 `System.IO` 命名空间中的 `StreamReader` 类打开文件。要查看此类可能抛出哪些类型的异常，可以在 Visual Studio 中将光标悬停在类名上。例如，您可能会看到 `System.IO` 的异常 `FileNotFoundException` 和 `DirectoryNotFoundException`。如果发生这些异常中的任何一个，程序将终止并显示错误消息。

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

为避免程序崩溃，必须使用 `try-catch` 语句来捕获异常。该语句由一个包含可能导致异常的代码的 `try` 块和一个或多个 `catch` 子句组成。如果 `try` 块成功执行，程序将在 `try-catch` 语句之后继续运行。但是，如果发生异常，执行将传递给第一个能够处理该异常类型的 `catch` 块。

```csharp
try {
    StreamReader sr = new StreamReader("missing.txt");
}
catch {
    Console.WriteLine("File not found");
}
```

## Catch 块

由于前面的 `catch` 块未设置为处理任何特定异常，因此它将捕获所有异常。这等效于捕获 `System.Exception` 类，因为所有异常都派生自该类。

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
catch (Exception e) {
    Console.WriteLine("Error: " + e.Message);
}
```

## 异常筛选器

异常筛选器是在 C# 6.0 中新增的，允许 `catch` 块包含条件。该条件使用 `when` 关键字附加到 `catch` 块。只有当条件计算结果为 `true` 时，才会捕获匹配的异常，如下例所示。

```csharp
try {
    StreamReader sr = new StreamReader("missing.txt");
}
catch (FileNotFoundException e)
when (e.FileName.Contains(".txt")) {
    Console.WriteLine("Missing file: " + e.FileName);
}
```

使用异常筛选器时，同一异常类型可能出现在多个 `catch` 子句中。此外，在某些情况下，可以将更通用的异常放在更具体的异常之前。在下一个示例中，通过调用一个日志记录方法作为异常筛选器来记录所有异常。由于该方法返回 `false`，因此不会捕获通用异常，从而允许另一个 `catch` 块来处理该异常。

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
        try {
            var sr = new StreamReader("missing.txt");
        }
        catch (Exception e) when (LogException(e)) {
            // 永远不会到达这里
        }
        catch (FileNotFoundException) {
            // 实际处理异常
        }
    }
}
```

## finally 块

作为 `try-catch` 语句中的最后一个子句，可以添加一个 `finally` 块。该块用于释放在 `try` 块中分配的某些资源。通常，有限的系统资源和图形组件一旦不再需要，就需要以这种方式释放。`finally` 块中的代码将始终执行，无论是否发生异常。即使 `try` 块以跳转语句（如 `return`）结束，情况也是如此。

在之前使用的示例中，如果在 `try` 块中成功打开了文件，则应将其关闭。下一个代码段正确地完成了此操作。为了能够从 `finally` 子句中访问 `StreamReader` 对象，必须在 `try` 块外部声明它。请记住，如果忘记关闭流，垃圾回收器最终会为您关闭它，但自己动手关闭是一种良好的实践。

```csharp
StreamReader sr = null;
try {
    sr = new StreamReader("missing.txt");
}
catch (FileNotFoundException) {}
finally {
    if (sr != null) sr.Close();
}
```

前面的语句称为 `try-catch-finally` 语句。也可以省略 `catch` 块来创建 `try-finally` 语句。此语句不会捕获任何异常。相反，它将确保正确释放在 `try` 块中分配的任何资源。如果分配的资源不会引发任何异常，这将非常有用。例如，`System.Drawing` 命名空间中的 `Bitmap` 类就是这样的类。

```csharp
using System.Drawing;
// ...
Bitmap b = null;
try {
    b = new Bitmap(100, 50);
    System.Console.WriteLine(b.Width); // "100"
}
finally {
    if (b != null) b.Dispose();
}
```

请注意，在使用控制台项目时，需要手动添加对 `System.Drawing` 程序集的引用，才能访问这些成员。为此，请在解决方案资源管理器窗口中右键单击“引用”文件夹，然后选择“添加引用”。然后从“程序集” ➤ “框架”中，选择 `System.Drawing` 程序集，然后单击“确定”将其引用添加到您的项目中。

## using 语句

`using` 语句为编写 `try-finally` 语句提供了一种更简单的语法。此语句以 `using` 关键字开头，后跟要获取的资源（在括号中指定）。然后，它包含一个代码块，在该代码块中可以使用所获取的资源。当代码块执行完毕时，会自动调用对象的 `Dispose` 方法进行清理。此方法来自 `System.IDisposable` 接口，因此指定的资源必须实现此接口。以下代码执行与上一个示例相同的功能，但代码行数更少。

```csharp
using System.Drawing;
// ...
void using (Bitmap b = new Bitmap(100, 50)) {
    System.Console.WriteLine(b.Width); // "100"
} // 已释放
```

C# 8.0 通过允许使用 `using` 声明进一步简化了资源管理。这消除了对花括号的需求，因为资源处理器在超出作用域时会自动释放。

```csharp
void MyBitmap()
{
    using Bitmap b = new Bitmap(100, 50);
    System.Console.WriteLine(b.Height); // "50"
} // 已释放
```

## 抛出异常

当方法遇到无法恢复的情况时，它可以生成一个异常来向调用者指示该方法已失败。这是通过使用 `throw` 关键字后跟一个派生自 `System.Exception` 的类的新实例来完成的。

```csharp
static void MakeError()
{
    throw new System.DivideByZeroException("我的错误");
}
```

然后，异常将沿着调用堆栈向上传播，直到被捕获。如果调用者捕获了异常但无法从中恢复，则可以使用仅包含 `throw` 关键字的语句重新抛出该异常。如果没有更多的 `try-catch` 语句，程序将停止执行并显示错误消息。

```csharp
static void Main()
{
    try {
        MakeError();
    }
    catch {
        throw; // 重新抛出错误
    }
}
```

作为一条语句，`throw` 关键字不能用于需要表达式的上下文中，例如在三元语句内部。C# 7.0 改变了这一点，允许 `throw` 也用作表达式。这扩展了可能抛出异常的位置，例如在下面的 null 合并表达式中。

```
using System;
class MyClass
{
    private string _name;
    public string name
    {
        get => _name;
        set => _name = value ?? throw new
            ArgumentNullException(nameof(name)+" 为 null");
    }
    static void Main()
    {
        MyClass c = new MyClass();
        c.name = null; // 异常：name 为 null
    }
}
```

请注意这里使用了 `nameof` 表达式，该表达式是在 C# 6.0 中引入的。此表达式将括号内的符号转换为字符串。如果属性被重命名，其好处就会显现出来，因为 IDE 可以找到并重命名此符号。如果使用了字符串，则情况并非如此。