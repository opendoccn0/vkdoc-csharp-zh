# 定义自定义命名空间

在深入探讨库部署和配置的各个方面之前，首要任务是学习将自定义类型打包到 .NET 命名空间中的细节。到目前为止，在本书中，你一直在构建利用 .NET 世界中现有命名空间（特别是 `System`）的小型测试程序。然而，当你构建包含许多类型的大型应用程序时，将相关类型分组到自定义命名空间中会很有帮助。在 C# 中，这是通过 `namespace` 关键字实现的。在创建 .NET `*.dll` 程序集时，显式定义自定义命名空间甚至更为重要，因为其他开发者需要引用该库并导入你的自定义命名空间才能使用你的类型。

## 创建项目与定义类

为了直接研究这些问题，首先创建一个名为 `CustomNamespaces` 的控制台应用程序项目。现在，假设你正在开发一组几何类，名为 `Square`、`Circle` 和 `Hexagon`。鉴于它们的相似性，你希望将它们分组到 `CustomNamespaces.exe` 程序集内一个名为 `MyShapes` 的独特命名空间中。你有两种基本方法。

首先，你可以选择在单个 C# 文件（`ShapesLib.cs`）中定义所有类，如下所示：

```csharp
// ShapesLib.cs
using System;

namespace MyShapes
{
  // Circle 类
  public class Circle { /* 有趣的成员... */ }

  // Hexagon 类
  public class Hexagon { /* 更有趣的成员... */ }

  // Square 类
  public class Square { /* 甚至更有趣的成员... */ }
}
```

虽然 C# 编译器对包含多个类型的单个 C# 代码文件没有问题，但当你想要在新项目中重用类定义时，这可能会很麻烦。例如，假设你正在构建一个新项目，只需要使用 `Circle` 类。如果所有类型都定义在一个代码文件中，你或多或少会被整个集合所束缚。

因此，作为替代方案，你可以将单个命名空间拆分到多个 C# 文件中。为了确保每个类型都打包到同一个逻辑组中，只需将给定的类定义包装在相同的命名空间范围内，如下所示：

```csharp
// Circle.cs
using System;

namespace MyShapes
{
  // Circle 类
  public class Circle { /* 有趣的方法... */ }
}
```

```csharp
// Hexagon.cs
using System;

namespace MyShapes
{
  // Hexagon 类
  public class Hexagon { /* 更有趣的方法... */ }
}
```

```csharp
// Square.cs
using System;

namespace MyShapes
{
  // Square 类
  public class Square { /* 甚至更有趣的方法... */ }
}
```

## 使用命名空间

在这两种情况下，请注意 `MyShapes` 命名空间如何充当这些类的概念性“容器”。当另一个命名空间（例如 `CustomNamespaces`）想要使用单独命名空间中的类型时，你可以使用 `using` 关键字，就像你使用 .NET 基类库的命名空间一样，如下所示：

```csharp
// 引入基类库中的命名空间。
using System;

// 使用 MyShapes 命名空间中定义的类型。
using MyShapes;

namespace CustomNamespaces
{
  public class Program
  {
    static void Main(string[] args)
    {
      Hexagon h = new Hexagon();
      Circle c = new Circle();
      Square s = new Square();
    }
  }
}
```

在这个特定示例中，我们假设定义 `MyShapes` 命名空间的 C# 文件（或多个文件）与包含 `CustomNamespaces` 命名空间定义的文件属于同一个控制台应用程序项目；换句话说，所有文件都用于编译一个独立的 .NET 可执行程序集。如果你在外部程序集中定义了 `MyShapes` 命名空间，则还需要添加对该库的引用才能成功编译。在本章后续内容中，你将学习构建使用外部库的应用程序的所有细节。