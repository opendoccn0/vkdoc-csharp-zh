# C# 项目中的 `where` 关键字

无论如何，下面这几个（部分）代码示例说明了如何使用 `where` 关键字。

## 使用 `where` 关键字的示例

首先假设你已经创建了一个自定义泛型类，并且希望确保类型参数具有默认构造函数。当自定义泛型类需要创建 `T` 的实例时，这会很有用，因为默认构造函数是唯一可能对所有类型通用的构造函数。此外，以这种方式约束 `T` 可以让你获得编译时检查；如果 `T` 是引用类型，程序员会记得在类定义中重新定义默认构造函数（你可能还记得，当你定义自己的构造函数时，类中的默认构造函数会被移除）。

```csharp
// MyGenericClass 派生自 object，而
// 包含的项必须具有默认构造函数。
public class MyGenericClass<T> where T : new()
{
    ...
}
```

请注意，`where` 子句指定了被约束的类型参数，后跟一个冒号运算符。在冒号运算符之后，你列出每个可能的约束（在本例中为默认构造函数）。这是另一个示例：

```csharp
// MyGenericClass 派生自 object，而
// 包含的项必须是实现 IDrawable 的类
// 并且必须支持默认构造函数。
public class MyGenericClass<T> where T : class, IDrawable, new()
{
    ...
}
```

在这种情况下，`T` 有三个要求。它必须是引用类型（而不是结构），如 `class` 标记所示。其次，`T` 必须实现 `IDrawable` 接口。第三，它还必须具有默认构造函数。多个约束以逗号分隔的列表形式列出；但是，你应该注意，`new()` 约束必须始终列在最后！因此，以下代码将无法编译：

```csharp
// 错误！new() 约束必须列在最后！
public class MyGenericClass<T> where T : new(), class, IDrawable
{
    ...
}
```

如果你曾经创建过一个指定了多个类型参数的自定义泛型集合类，你可以使用单独的 `where` 子句为每个类型参数指定一组唯一的约束。

```csharp
// <K> 必须扩展 SomeBaseClass 并具有默认构造函数，
// 而 <T> 必须是结构并实现
// 泛型 IComparable 接口。
public class MyGenericClass<K, T> where K : SomeBaseClass, new()
    where T : struct, IComparable<T>
{
    ...
}
```

你很少会遇到需要构建完整自定义泛型集合类的情况；但是，你也可以在泛型方法上使用 `where` 关键字。例如，如果你想指定你的泛型 `Swap<T>()` 方法只能对结构进行操作，你可以像这样更新该方法：

```csharp
// 此方法将交换任何结构，但不能交换类。
static void Swap<T>(ref T a, ref T b) where T : struct
{
    ...
}
```

请注意，如果你以这种方式约束 `Swap()` 方法，你将无法再交换 `string` 对象（如示例代码所示），因为 `string` 是引用类型。

## 缺少运算符约束

在本章结束时，我想再对泛型方法和约束做一点说明。你可能会惊讶地发现，在创建泛型方法时，如果你对类型参数应用任何 C# 运算符（`+`、`-`、`*`、`==` 等），将会出现编译器错误。例如，想象一个可以对泛型类型进行加、减、乘、除运算的类会多么有用。

```csharp
// 编译器错误！无法对类型参数
// 应用运算符！
public class BasicMath<T>
{
    public T Add(T arg1, T arg2)
    { return arg1 + arg2; }

    public T Subtract(T arg1, T arg2)
    { return arg1 - arg2; }

    public T Multiply(T arg1, T arg2)
    { return arg1 * arg2; }

    public T Divide(T arg1, T arg2)
    { return arg1 / arg2; }
}
```

不幸的是，前面的 `BasicMath` 类无法编译。虽然这看起来像是一个主要限制，但你需要记住泛型是通用的。当然，数值数据可以使用 C# 的二元运算符。然而，为了论证，如果 `<T>` 是一个自定义类或结构类型，编译器无法假定该类支持 `+`、`-`、`*` 和 `/` 运算符。理想情况下，C# 应该允许泛型类型通过支持的运算符进行约束，如下例所示：

```csharp
// 仅用于说明的代码！
public class BasicMath<T> where T : operator +, operator -,
    operator *, operator /
{
    public T Add(T arg1, T arg2)
    { return arg1 + arg2; }

    public T Subtract(T arg1, T arg2)
    { return arg1 - arg2; }

    public T Multiply(T arg1, T arg2)
    { return arg1 * arg2; }

    public T Divide(T arg1, T arg2)
    { return arg1 / arg2; }
}
```

唉，当前版本的 C# 不支持运算符约束。但是，通过定义一个支持这些运算符的接口（C# 接口可以定义运算符！），然后为泛型类指定一个接口约束，是有可能（尽管需要更多工作）达到预期效果的。无论如何，这结束了本书对构建自定义泛型类型的初步探讨。在第 [12](https://doi.org/10.1007/978-1-4842-7869-7_12) 章中，我将在研究委托类型时再次讨论泛型主题。

#### 总结

本章首先研究了 `System.Collections` 和 `System.Collections.Specialized` 中的非泛型集合类型，包括许多非泛型容器相关的各种问题，例如缺乏类型安全以及装箱和拆箱操作的运行时开销。如前所述，正是由于这些原因，现代 .NET 程序通常会使用 `System.Collections.Generic` 和 `System.Collections.ObjectModel` 中的泛型集合类。

如你所见，泛型项允许你在创建对象（或在泛型方法的情况下调用）时指定占位符（类型参数）。虽然你通常只会使用 .NET 基类库中提供的泛型类型，但你也可以创建自己的泛型类型（和泛型方法）。当你这样做时，你可以选择指定任意数量的约束（使用 `where` 关键字）来提高类型安全级别，并确保你对*已知数量*的类型执行操作，这些类型保证表现出某些基本能力。

最后一点，请记住，泛型出现在 .NET 基类库的许多地方。在这里，你特别关注了泛型集合。但是，当你阅读本书的其余部分（以及当你自行深入研究该平台时）时，你肯定会在给定的命名空间中找到泛型类、结构和委托。同样，也要留意非泛型类中的泛型成员！

