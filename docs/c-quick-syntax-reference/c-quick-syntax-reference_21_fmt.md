# 命名空间

摘要

命名空间提供了一种将相关的顶级成员分组到层次结构中的方法。它们也用于避免命名冲突。未包含在命名空间中的顶级成员（如类）被认为属于默认命名空间。通过将其包含在命名空间块中，可以将其移动到另一个命名空间。命名空间的命名约定与类相同，每个单词的首字母大写。

```
namespace MyNamespace
{
  class MyClass {}
}
```

## 嵌套命名空间

命名空间可以嵌套任意多层，以进一步定义命名空间层次结构。

```
namespace MyNamespace
{
  namespace NestedNamespace
  {
    class MyClass {}
  }
}
```

一种更快捷的写法是直接用点号分隔命名空间。

```
namespace MyNamespace.NestedNamespace
{
  class MyClass {}
}
```

请注意，在项目中的另一个类中再次声明相同的命名空间，其效果与将两个命名空间包含在同一个块中相同，即使该类位于另一个代码文件中也是如此。

## 命名空间访问

要从另一个命名空间访问类，需要指定其完全限定名称。

```
namespace MyNamespace.NestedNamespace
{
  public class MyClass {}
}

namespace OtherNamespace
{
  class MyApp
  {
    static void Main()
    {
      MyNamespace.NestedNamespace.MyClass myClass;
    }
  }
}
```

## Using 指令

通过使用 `using` 指令包含命名空间，可以缩短完全限定名称。然后，可以在代码文件中的任何位置访问该命名空间的成员，而无需在每个引用前都加上命名空间前缀。必须将 `using` 指令放在代码文件中所有其他成员之前。

```
using MyNamespace.NestedNamespace;
```

直接访问这些成员意味着，如果当前命名空间中存在冲突的成员签名，则包含的命名空间中的成员将被隐藏。例如，如果 `OtherNamespace` 中也有一个 `MyClass`，则默认会使用该类。要使用包含的命名空间中的类，则必须再次指定完全限定名称。

```
using MyNamespace.NestedNamespace;

namespace MyNamespace.NestedNamespace
{
  public class MyClass
  {
    public static int x;
  }
}

namespace OtherNamespace
{
  public class MyClass
  {
    static void Main()
    {
      int x = MyNamespace.NestedNamespace.MyClass.x
    }
  }
}
```

为了简化此引用，可以将 `using` 指令改为将命名空间分配给一个别名。

```
using MyAlias = MyNamespace.NestedNamespace;

//  ...
int x = MyAlias.MyClass.x;
```

更简短的方式是，使用相同的别名表示法，将完全限定的类名定义为代码文件的新类型。

```
using MyType = MyNamespace.NestedNamespace.MyClass;

//  ...
int x = MyType.x;
```