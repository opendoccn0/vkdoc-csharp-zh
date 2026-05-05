# .NET 泛型约束

我在多个章节中介绍过 .NET 泛型。.NET 的另一个方面是*约束*的概念，它可以用于优化编程。.NET 泛型不必只是黑盒。只要代码使用了约束，就可以引用方法和属性。

三种约束类型分别是 `class`、`new` 和 `type`。通常，约束以 `where` 语句的形式添加，如下所示：

```
class Example<DataType> where DataType : new()
{

}
```

加粗的代码让你感觉像是在建立继承关系，其中 `DataType` 是 `new` 的子类。这种说法部分正确，因为子类化的行为就是定义特定功能。然而，在此上下文中，你并不是在子类化 .NET 泛型参数；而是表明 .NET 泛型参数具有这种功能。

## 使用 `type` 约束

`type` 约束允许你将一个类型与 .NET 泛型参数关联起来。例如，假设定义了以下接口：

```
interface IExample
{
    void Method();
}
```

向 .NET 泛型参数添加 `IExample` 约束，你可以这样定义一个类：

```
class ExampleMgr<DataType> where DataType : IExample
{
    DataType _inst;

    public ExampleMgr(DataType inst)
    {
        _inst = inst;
    }

    public void DoSomething()
    {
        _inst.Method();
    }
}
```

在这个例子中，`IExample` 约束允许开发者调用 `Method()`。如果没有这个约束，对 `Method()` 的引用将产生编译器错误。

但是，能够引用方法是一种优势吗？毕竟，我们也可以在不使用 .NET 泛型的情况下编写 `ExampleMgr` 代码，如下所示：

```
class ExampleMgr
{
    IExample _inst;

    public ExampleMgr(IExample inst)
    {
        _inst = inst;
    }

    public void DoSomething()
    {
        _inst.Method();
    }
}
```

.NET 泛型代码和基于接口的代码功能相同，因此使用 .NET 泛型并无优势。但情况并非总是如此。考虑以下修改后的 `ExampleMgr` 示例：

```
class ExampleMgr<DataType> where DataType : IExample
{
    DataType _inst;

    public ExampleMgr(DataType inst)
    {
        _inst = inst;
    }

    public void DoSomething()
    {
        _inst.Method();
    }

    public DataType Inst
    {
        get
        {
            return _inst;
        }
    }
}
```

使用 .NET 泛型，你可以编写一个在属性中引用基础类型的属性。如果我们使用纯基于接口的代码，`Inst` 属性必须是 `IExample` 类型。为了达到与 .NET 泛型示例相同的效果，就需要进行类型转换。类型转换并非世界末日，但它既不方便也不类型安全，因为我们在执行代码之前不知道类型转换是否有效。

你可以添加多个接口和类作为约束，尽管存在一些限制。这些限制与子类化类或接口时的限制相同。

-   你只能子类化一个类。
-   你可以根据需要子类化任意数量的接口，但它们必须在类之后声明。

## 使用 `new` 约束

`new` 约束的目的是允许你实例化一个数据类型，如下例所示：

```
class Example<DataType> where DataType : new()
{
    DataType _value;

    public Example()
    {
        _value = new DataType();
    }
}
```

如果没有 `new` 约束，加粗的代码将无法编译。使用 `new` 约束定义的构造函数不接受参数，这似乎有些麻烦。毕竟，我们可能希望用一些状态来实例化类型。我们可以做的是约束 `DataType`，然后使用对象初始化器来实例化类型。例如，以下是一个具有单个属性的接口：

```
interface IBase
{
    int Value { get; set; }
}
```

通过将 `IBase` 接口和 `new` 关键字组合作为约束，我们可以编写以下代码：

```
class Example<DataType> where DataType : IBase, new()
{
    DataType _value;

    public Example()
    {
        _value = new DataType { Value = 10 };
    }
}
```



