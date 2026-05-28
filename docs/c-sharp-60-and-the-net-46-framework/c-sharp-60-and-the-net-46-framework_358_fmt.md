# 创建嵌套命名空间

在组织类型时，你可以自由地在其他命名空间内定义命名空间。.NET 基类库在许多地方都这样做，以提供更深层次的类型组织。例如，`System.IO`命名空间嵌套在`System`内部。如果你想创建一个包含现有`My3DShapes`命名空间的根命名空间，可以按如下方式更新代码：

```csharp
// 嵌套命名空间。
namespace Chapter14
{
  namespace My3DShapes
  {
    // 3D Circle 类。
    public class Circle{ }

    // 3D Hexagon 类。
    public class Hexagon{ }

    // 3D Square 类。
    public class Square{ }
  }
}
```

在许多情况下，根命名空间的作用仅仅是提供更深层次的作用域；因此，它可能不会在其作用域内直接定义任何类型（就像`Chapter14`命名空间的情况一样）。如果是这种情况，可以使用以下紧凑形式定义嵌套命名空间：

```csharp
// 嵌套命名空间（第二种方式）。
namespace Chapter14.My3DShapes
{
  // 3D Circle 类。
  public class Circle{ }

  // 3D Hexagon 类。
  public class Hexagon{ }

  // 3D Square 类。
  public class Square{ }
}
```

既然你现在已经将`My3DShapes`命名空间嵌套在`Chapter14`根命名空间内，就需要更新所有现有的`using`指令和类型别名，如下所示：

```csharp
using Chapter14.My3DShapes;
using The3DHexagon = Chapter14.My3DShapes.Hexagon;
```