# 19. 命名空间

命名空间提供了一种将相关的顶级成员分组到层次结构中的方式，同时也用于避免命名冲突。未包含在命名空间中的顶级成员（如类）被认为属于默认命名空间。通过将其包含在命名空间块中，可以将其移至其他命名空间。命名空间的命名约定与类相同，每个单词的首字母大写。

```
namespace MyNamespace
{
class MyClass {}
}
```

## 嵌套命名空间

命名空间可以嵌套任意层级，以进一步定义命名空间层次结构。

```
namespace MyNamespace
{
namespace NestedNamespace
{
class MyClass {}
}
}
```

更简洁的写法是用点号分隔命名空间。

```
namespace MyNamespace.NestedNamespace
{
class MyClass {}
}
```

请注意，在项目中的另一个类中再次声明相同的命名空间，其效果等同于将两个命名空间包含在同一个块中，即使该类位于另一个源代码文件中也是如此。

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

## using 指令

通过使用 `using` 指令包含命名空间，可以缩短完全限定名称。这样，该命名空间的成员就可以在代码文件中的任何位置访问，而无需在每个引用前都加上命名空间前缀。`using` 指令必须放在代码文件中所有其他成员之前。

```
using MyNamespace.NestedNamespace;
```

直接访问这些成员意味着，如果当前命名空间中存在冲突的成员签名，则包含的命名空间中的成员将被隐藏。例如，如果 `OtherNamespace` 中也存在 `MyClass`，则默认使用该类。要使用包含的命名空间中的类，则必须再次指定完全限定名称。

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
int x = MyNamespace.NestedNamespace.MyClass.x;
}
}
}
```

为了简化此引用，可以将 `using` 指令改为将命名空间分配给一个别名。

```
using MyAlias = MyNamespace.NestedNamespace;
// ...
int x = MyAlias.MyClass.x;
```

更简短的方式是使用相同的别名表示法，将完全限定的类名定义为代码文件的新类型。

```
using MyType = MyNamespace.NestedNamespace.MyClass;
// ...
int x = MyType.x;
```

C# 6 中新增了 `using static` 指令。该指令仅将类型的可访问静态成员导入当前命名空间。在以下示例中，由于 `using static` 指令，`Math` 类的静态成员无需限定即可使用。

```
using static System.Math;
public class Circle
{
public double radius { get; set; }
public double Area
{
get { return PI * Pow(radius, 2); }
}
}
```

