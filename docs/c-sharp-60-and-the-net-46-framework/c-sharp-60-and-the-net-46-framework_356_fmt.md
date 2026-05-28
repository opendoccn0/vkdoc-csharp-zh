# 使用完全限定名称解决名称冲突

从技术上讲，在引用外部命名空间中定义的类型时，并不强制要求使用 C# 的 `using` 关键字。你可以使用类型的*完全限定名称*，正如你可能从第 1 章中回忆的那样，完全限定名称是类型名称前面加上定义它的命名空间。示例如下：

```
// 注意：我们不再导入 MyShapes！
using System;

namespace CustomNamespaces
{
  public class Program
  {
    static void Main(string[] args)
    {
      MyShapes.Hexagon h = new MyShapes.Hexagon();
      MyShapes.Circle c = new MyShapes.Circle();
      MyShapes.Square s = new MyShapes.Square();
    }
  }
}
```

通常，没有必要使用完全限定名称。它不仅需要更多的按键输入，而且在代码大小或执行速度方面没有任何区别。实际上，在 `CIL` 代码中，类型*始终*使用完全限定名称来定义。从这个角度来看，C# 的 `using` 关键字只是一个节省输入时间的工具。

然而，当使用多个包含同名类型的命名空间时，完全限定名称有助于（有时是必要的）避免潜在的名称冲突。假设你有一个名为 `My3DShapes` 的新命名空间，它定义了以下三个类，能够以惊艳的 3D 效果渲染形状：

```
// 另一个以形状为中心的命名空间。
using System;
namespace My3DShapes
{
  // 3D Circle 类。
  public class Circle { }

  // 3D Hexagon 类。
  public class Hexagon { }

  // 3D Square 类。
  public class Square { }
}
```

如果你像下面这样更新 `Program` 类，将会出现多个编译时错误，因为两个命名空间都定义了同名的类：

```
// 歧义丛生！
using System;
using MyShapes;
using My3DShapes;

namespace CustomNamespaces
{
  public class Program
  {
    static void Main(string[] args)
    {
      // 我该引用哪个命名空间？
      Hexagon h = new Hexagon(); // 编译器错误！
      Circle c = new Circle();   // 编译器错误！
      Square s = new Square();   // 编译器错误！
    }
  }
}
```

可以使用类型的完全限定名称来解决歧义，如下所示：

```
// 我们现在已经解决了歧义。
static void Main(string[] args)
{
  My3DShapes.Hexagon h = new My3DShapes.Hexagon();
  My3DShapes.Circle c = new My3DShapes.Circle();
  MyShapes.Square s = new MyShapes.Square();
}
```