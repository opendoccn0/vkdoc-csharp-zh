# 构建可释放对象

如你所见，当垃圾回收器启动时，终结器可用于释放非托管资源。然而，鉴于许多非托管对象是“宝贵资源”（例如原始数据库或文件句柄），尽快释放它们可能比依赖垃圾回收更有价值。作为重写`Finalize()`的替代方案，你的类可以实现`IDisposable`接口，该接口定义了一个名为`Dispose()`的方法，如下所示：

```
public interface IDisposable
{
  void Dispose();
}
```

当你实现`IDisposable`接口时，假设是当*对象使用者*使用完对象后，对象使用者会在允许对象引用超出作用域之前手动调用`Dispose()`。通过这种方式，对象可以执行任何必要的非托管资源清理，而无需承受被放入终结队列的开销，也无需等待垃圾回收器触发类的终结逻辑。

![Image](img/image01664.jpeg) **注意** 结构体和类类型都可以实现`IDisposable`（这与重写`Finalize()`不同，后者仅保留给类类型），因为调用`Dispose()`方法的是对象使用者（而非垃圾回收器）。

为了说明这个接口的用法，创建一个名为`SimpleDispose`的新 C# 控制台应用程序项目。下面是一个更新后的`MyResourceWrapper`类，它现在实现了`IDisposable`，而不是重写`System.Object.Finalize()`：

```
// 实现 IDisposable。
class MyResourceWrapper : IDisposable
{
  // 对象使用者应在使用完对象后调用此方法。
  public void Dispose()
  {
    // 清理非托管资源...

    // 释放其他包含的可释放对象...

    // 仅用于测试。
    Console.WriteLine("***** In Dispose! *****");
  }
}
```

请注意，`Dispose()`方法不仅负责释放类型的非托管资源，还可以调用任何其他包含的可释放对象的`Dispose()`方法。与`Finalize()`不同，在`Dispose()`方法中与其他托管对象通信是完全安全的。原因很简单：垃圾回收器对`IDisposable`接口一无所知，也永远不会调用`Dispose()`。因此，当对象使用者调用此方法时，该对象仍在托管堆上活跃地存在，并且可以访问所有其他堆分配的对象。调用逻辑如下所示，非常直接：

```
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Fun with Dispose *****\n");
    // 创建一个可释放对象并调用 Dispose()
    // 以释放任何内部资源。
    MyResourceWrapper rw = new MyResourceWrapper();
    rw.Dispose();
    Console.ReadLine();
  }
}
```

当然，在尝试调用对象的`Dispose()`方法之前，你需要确保该类型支持`IDisposable`接口。虽然你通常可以通过查阅 .NET Framework 4.5 SDK 文档来了解哪些基类库类型实现了`IDisposable`，但也可以使用第 6 章中讨论的`is`或`as`关键字进行编程检查。

```
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Fun with Dispose *****\n");
    MyResourceWrapper rw = new MyResourceWrapper();
    if (rw is IDisposable)
      rw.Dispose();
    Console.ReadLine();
  }
}
```

这个例子揭示了关于内存管理的另一条规则。

![Image](img/image01664.jpeg) **规则** 对于你直接创建的任何对象，如果该对象支持`IDisposable`，最好调用其`Dispose()`方法。你应该假设，如果类设计者选择支持`Dispose()`方法，那么该类型有一些清理工作要做。如果你忘记了，内存最终会被清理（所以不要惊慌），但这可能会花费比必要更长的时间。

上述规则有一个注意事项。基类库中有许多类型实现了`IDisposable`接口，它们为`Dispose()`方法提供了一个（有点令人困惑的）别名，试图让这个以释放为中心的方法听起来对定义类型更自然。例如，虽然`System.IO.FileStream`类实现了`IDisposable`（因此支持`Dispose()`方法），但它也定义了以下用于相同目的的`Close()`方法：

```
// 假设你已导入
// System.IO 命名空间...
static void DisposeFileStream()
{
  FileStream fs = new FileStream("myFile.txt", FileMode.OpenOrCreate);

  // 令人困惑，至少可以这么说！
  // 这些方法调用做的是同一件事！
  fs.Close();
  fs.Dispose();
}
```

虽然“关闭”文件确实比“释放”文件感觉更自然，但这种清理方法的重复可能会令人困惑。对于少数提供别名的类型，只需记住：如果一个类型实现了`IDisposable`，调用`Dispose()`始终是安全的做法。

## 重用 C# 的 using 关键字

当你处理一个实现了`IDisposable`的托管对象时，通常使用结构化异常处理来确保在发生运行时异常时调用该类型的`Dispose()`方法，如下所示：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Dispose *****\n");
  MyResourceWrapper rw = new MyResourceWrapper ();
  try
  {
    // 使用 rw 的成员。
  }
  finally
  {
    // 始终调用 Dispose()，无论是否有错误。
    rw.Dispose();
  }
}
```

虽然这是一个防御性编程的好例子，但事实上很少有开发者会热衷于为了确保调用`Dispose()`方法而将每个一次性类型都包装在`try`/`finally`块中。为了以更不引人注目的方式实现相同的结果，C#支持一种特殊的语法，如下所示：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Dispose *****\n");
  // 当 using 作用域退出时，Dispose() 会被自动调用。
  using(MyResourceWrapper rw = new MyResourceWrapper())
  {
    // 使用 rw 对象。
  }
}
```

如果你使用`ildasm.exe`查看`Main()`方法的 CIL 代码，你会发现`using`语法确实扩展为`try`/`finally`逻辑，并包含对`Dispose()`的预期调用：

```
.method private hidebysig static void Main(string[] args) cil managed
{
...
  .try
  {
    ...
  } // end .try
  finally
  {
...
  IL_0012: callvirt instance void
    SimpleFinalize.MyResourceWrapper::Dispose()
  } // end handler
...
} // end of method Program::Main
```

![Image](img/image01664.jpeg) **注意** 如果你尝试“使用”一个未实现`IDisposable`接口的对象，将会收到编译器错误。

虽然这种语法确实消除了手动将一次性对象包装在`try`/`finally`逻辑中的需要，但不幸的是，C#的`using`关键字现在有了双重含义（导入命名空间和调用`Dispose()`方法）。尽管如此，当你使用支持`IDisposable`接口的.NET 类型时，这种语法结构将确保一旦`using`块退出，“正在使用”的对象会自动调用其`Dispose()`方法。

另外，请注意，可以在一个`using`作用域内声明多个*相同类型*的对象。正如你所料，编译器会注入代码来对每个声明的对象调用`Dispose()`。

# 资源管理与释放模式

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Dispose *****\n");

  // 使用逗号分隔的列表来声明多个要释放的对象。
  using(MyResourceWrapper rw = new MyResourceWrapper(),
                        rw2 = new MyResourceWrapper())
  {
    // 使用 rw 和 rw2 对象。
  }
}
```

![Image](img/image01664.jpeg) **源代码** `SimpleDispose` 项目包含在 `Chapter 13` 子目录中。

## 构建可终结和可释放的类型

到目前为止，你已经看到了两种不同的方法来构造一个清理内部非托管资源的类。一方面，你可以使用终结器。使用这种技术，你可以放心地知道对象在垃圾回收时（无论何时）会自行清理，无需用户交互。另一方面，你可以实现 `IDisposable`，为对象用户提供一种在对象使用完毕后立即清理它的方法。但是，如果调用者忘记调用 `Dispose()`，非托管资源可能会无限期地保留在内存中。

正如你可能猜到的，可以将这两种技术结合到一个类定义中。通过这样做，你获得了两种模型的最佳效果。如果对象用户记得调用 `Dispose()`，你可以通过调用 `GC.SuppressFinalize()` 通知垃圾回收器跳过终结过程。如果对象用户忘记调用 `Dispose()`，对象最终将被终结，并有机会释放内部资源。好消息是，对象的内部非托管资源无论如何都会被释放。

以下是 `MyResourceWrapper` 的下一个迭代版本，它现在既可终结又可释放，定义在一个名为 `FinalizableDisposableClass` 的 C# 控制台应用程序项目中：

```csharp
// 一个复杂的资源包装器。
public class MyResourceWrapper : IDisposable
{
  // 如果对象用户忘记调用 Dispose()，垃圾回收器将调用此方法。
  ~MyResourceWrapper()
  {
    // 清理任何内部非托管资源。
    // `不要` 对任何托管对象调用 Dispose()。
  }
  // 对象用户将调用此方法以尽快清理资源。
  public void Dispose()
  {
    // 在此处清理非托管资源。
    // 对其他包含的一次性对象调用 Dispose()。
    // 如果用户调用了 Dispose()，则无需终结，
    // 因此抑制终结。
    GC.SuppressFinalize(this);
  }
}
```

请注意，此 `Dispose()` 方法已更新为调用 `GC.SuppressFinalize()`，这通知 CLR 当此对象被垃圾回收时不再需要调用析构函数，因为非托管资源已通过 `Dispose()` 逻辑释放。

## 正式的释放模式

`MyResourceWrapper` 的当前实现确实工作得相当好；然而，它还存在一些小的缺点。首先，`Finalize()` 和 `Dispose()` 方法都必须清理相同的非托管资源。这可能导致重复代码，从而很容易成为维护的噩梦。理想情况下，你应该定义一个由任一方法调用的私有辅助函数。

其次，你需要确保 `Finalize()` 方法不会尝试释放任何托管对象，而 `Dispose()` 方法应该这样做。最后，你还需要确保对象用户可以安全地多次调用 `Dispose()` 而不会出错。目前，`Dispose()` 方法没有这样的安全措施。

为了解决这些设计问题，微软定义了一种正式的、严谨的释放模式，它在健壮性、可维护性和性能之间取得了平衡。以下是 `MyResourceWrapper` 的最终（带注释的）版本，它使用了这种官方模式：

```csharp
class MyResourceWrapper : IDisposable
{
  // 用于确定 Dispose() 是否已被调用。
  private bool disposed = false;

  public void Dispose()
  {
    // 调用我们的辅助方法。
    // 指定 "true" 表示对象用户触发了清理。
    CleanUp(true);

    // 现在抑制终结。
    GC.SuppressFinalize(this);
  }

  private void CleanUp(bool disposing)
  {
    // 确保我们尚未被释放！
    if (!this.disposed)
    {
      // 如果 disposing 等于 true，则释放所有托管资源。
      if (disposing)
      {
        // 释放托管资源。
      }
      // 在此处清理非托管资源。
    }
    disposed = true;
  }

  ~MyResourceWrapper()
  {
    // 调用我们的辅助方法。
    // 指定 "false" 表示 GC 触发了清理。
    CleanUp(false);
  }
}
```

请注意，`MyResourceWrapper` 现在定义了一个名为 `CleanUp()` 的私有辅助方法。通过指定 `true` 作为参数，你表明对象用户已启动清理，因此你应该清理所有托管*和*非托管资源。然而，当垃圾回收器启动清理时，你在调用 `CleanUp()` 时指定 `false`，以确保内部的一次性对象*不被*释放（因为你不能假设它们仍在内存中！）。最后但同样重要的是，在退出 `CleanUp()` 之前，`bool` 成员变量（`disposed`）被设置为 `true`，以确保可以多次调用 `Dispose()` 而不会出错。

![Image](img/image01664.jpeg) **注意** 在对象被“释放”后，客户端仍然可以调用其成员，因为它仍在内存中。因此，一个健壮的资源包装器类还需要为类的每个成员添加额外的编码逻辑，实际上就是说：“如果我已经被释放，则不执行任何操作并从该成员返回。”

为了测试 `MyResourceWrapper` 的最终迭代版本，在你的终结器作用域内添加一个对 `Console.Beep()` 的调用，如下所示：

```csharp
~MyResourceWrapper()
{
  Console.Beep();
  // 调用我们的辅助方法。
  // 指定 "false" 表示
  // 是 GC 触发了清理操作。
  CleanUp(false);
}
```

接下来，按如下方式更新 `Main()`：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Dispose() / 析构函数组合套餐 *****");

  // 手动调用 Dispose()。这不会调用终结器。
  MyResourceWrapper rw = new MyResourceWrapper();
  rw.Dispose();

  // 不调用 Dispose()。这会触发终结器
  // 并发出哔声。
  MyResourceWrapper rw2 = new MyResourceWrapper();
}
```

请注意，你显式调用了 `rw` 对象的 `Dispose()` 方法，因此析构函数的调用被抑制了。然而，你“忘记”调用 `rw2` 对象的 `Dispose()` 方法，因此当应用程序终止时，你会听到一声哔响。如果你注释掉 `rw` 对象上对 `Dispose()` 的调用，则会听到两声哔响。

![Image](img/image01664.jpeg) **源代码** `FinalizableDisposableClass` 项目包含在 `Chapter 13` 子目录中。

至此，我们完成了对 CLR 如何通过垃圾回收管理对象的探讨。虽然关于回收过程还有一些（较为深奥的）细节我尚未涉及（例如弱引用和对象复活），但你现在已经具备了进一步自主探索的绝佳基础。为了结束本章，你将学习一个名为 `对象延迟实例化` 的编程特性。