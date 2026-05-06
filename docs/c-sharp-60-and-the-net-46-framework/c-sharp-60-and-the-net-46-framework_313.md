# 方法重载

这样的代码不仅难以维护，而且调用者还必须痛苦地记住每个方法的名称。使用重载，你可以让调用者调用一个名为 `Add()` 的单一方法。同样，关键在于确保每个版本的方法都有不同的参数集（仅返回类型不同的方法不足以区分）。

![Image](img/image01664.jpeg) **注意** 如第 9 章所述，可以构建泛型方法，将重载的概念提升到新的高度。使用泛型，你可以为方法实现定义*类型占位符*，这些占位符在调用该成员时指定。

为了亲身体验，创建一个名为 `MethodOverloading` 的新控制台应用程序项目。现在，考虑以下类定义：

```csharp
// C# 代码。
class Program
{
  static void Main(string[] args)
  {
  }

  // 重载的 Add() 方法。
  static int Add(int x, int y)
  { return x + y; }

  static double Add(double x, double y)
  { return x + y; }

  static long Add(long x, long y)
  { return x + y; }
}
```

现在，调用者只需使用所需的参数调用 `Add()`，编译器就会愉快地执行，因为编译器能够根据提供的参数解析出要调用的正确实现。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 方法重载的乐趣 *****\n");

  // 调用 int 版本的 Add()
  Console.WriteLine(Add(10, 10));

  // 调用 long 版本的 Add()
  Console.WriteLine(Add(900000000000, 900000000000));

  // 调用 double 版本的 Add()
  Console.WriteLine(Add(4.3, 4.4));

  Console.ReadLine();
}
```

Visual Studio IDE 在调用重载方法时也提供了帮助。当你输入重载方法的名称（例如你的老朋友 `Console.WriteLine()`）时，IntelliSense 会列出该方法的每个版本。请注意，你可以使用图 4-1 中所示的上下箭头键循环浏览重载方法的每个版本。

![9781484213339_Fig04-01.jpg](img/image01700.jpeg)

图 4-1. Visual Studio IntelliSense 对重载方法的支持

![Image](img/image01664.jpeg) **源代码** `MethodOverloading` 应用程序位于 `第 4 章` 子目录中。

至此，我们初步探讨了如何使用 C# 语法构建方法。接下来，让我们看看如何构建和操作数组、枚举和结构。

