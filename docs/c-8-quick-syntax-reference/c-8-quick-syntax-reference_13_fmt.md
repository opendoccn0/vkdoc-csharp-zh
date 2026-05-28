# 访问级别

每个类成员都有一个可访问性级别，它决定了该成员在哪些位置可见。C# 中有六种可访问性级别：`public`、`protected`、`internal`、`protected internal`、`private` 和 `private protected`，最后一种是在 C# 7.2 中添加的。类成员的默认访问级别是 `private`。

## Private 访问

无论访问级别如何，所有成员在其声明的类（即定义类）中都是可访问的。这是唯一可以访问私有成员的地方。

```csharp
public class MyBase
{
    // 无限制访问
    public int myPublic;
    // 定义程序集或派生类
    protected internal int myProtInt;
    // 定义程序集内的派生类
    private protected int myPrivProt;
    // 定义程序集
    internal int myInternal;
    // 派生类
    protected int myProtected;
    // 仅定义类
    private int myPrivate;

    void Test()
    {
        myPublic    = 0; // 允许
        myProtInt   = 0; // 允许
        myPrivProt  = 0; // 允许
        myInternal  = 0; // 允许
        myProtected = 0; // 允许
        myPrivate   = 0; // 允许
    }
}
```

## Protected 访问

受保护成员可以从派生类内部访问，但不能从任何其他类访问。

```csharp
class Derived : MyBase
{
    void Test()
    {
        myPublic    = 0; // 允许
        myProtInt   = 0; // 允许
        myPrivProt  = 0; // 允许
        myInternal  = 0; // 允许
        myProtected = 0; // 允许
        myPrivate   = 0; // 不可访问
    }
}
```

## Internal 访问

内部成员可以在本地程序集中的任何位置访问，但不能从另一个程序集访问。程序集是 .NET 项目的编译单元，可以是可执行程序（`.exe`）或库（`.dll`）。

```csharp
// 定义程序集
class AnyClass
{
    void Test(MyBase m)
    {
        m.myPublic    = 0; // 允许
        m.myProtInt   = 0; // 允许
        m.myPrivProt  = 0; // 不可访问
        m.myInternal  = 0; // 允许
        m.myProtected = 0; // 不可访问
        m.myPrivate   = 0; // 不可访问
    }
}
```

在 Visual Studio 中，一个项目（程序集）包含在一个解决方案中。你可以通过右键单击“解决方案资源管理器”窗口中的“解决方案”节点，然后选择“添加”➤“新建项目”，向解决方案中添加第二个项目。

为了使第二个项目能够引用第一个项目中的可访问类型，你需要添加一个引用。为此，请右键单击第二个项目的“引用”节点，然后单击“添加引用”。在“项目”下，选择第一个项目的名称，然后单击“确定”以添加引用。

## Protected Internal 访问

`protected internal` 访问意味着要么是 `protected`，要么是 `internal`。因此，受保护内部成员可以在当前程序集中的任何位置访问，也可以在程序集外部从封闭类派生的类中访问。

```csharp
// 其他程序集
class Derived : MyBase
{
    void Test()
    {
        myPublic    = 0; // 允许
        myProtInt   = 0; // 允许
        myPrivProt  = 0; // 不可访问
        myInternal  = 0; // 不可访问
        myProtected = 0; // 允许
        myPrivate   = 0; // 不可访问
    }
}
```

## Private Protected 访问

`private protected` 成员只能在定义程序集中，从定义类型派生的类型内访问。换句话说，此访问级别将成员的可见性限制为同时是 `protected` 和 `internal`。

```csharp
// 定义程序集
class Derived : MyBase
{
    void Test()
    {
        myPublic    = 0; // 允许
        myProtInt   = 0; // 允许
        myPrivProt  = 0; // 允许
        myInternal  = 0; // 允许
        myProtected = 0; // 允许
        myPrivate   = 0; // 不可访问
    }
}
```

## Public 访问

`public` 修饰符提供从任何可以引用该成员的位置进行无限制的访问。

```csharp
// 其他程序集
class AnyClass
{
    void Test(MyBase m)
    {
        m.myPublic    = 0; // 允许
        m.myProtInt   = 0; // 不可访问
        m.myPrivProt  = 0; // 不可访问
        m.myInternal  = 0; // 不可访问
        m.myProtected = 0; // 不可访问
        m.myPrivate   = 0; // 不可访问
    }
}
```

## 顶级访问级别

顶级成员是在任何其他类型之外声明的类型。在 C# 中，以下类型可以在顶级声明：`class`、`interface`、`struct`、`enum` 和 `delegate`。默认情况下，这些未包含的成员被赋予 `internal` 访问权限。为了能够从另一个程序集使用顶级成员，该成员必须被标记为 `public`。这是顶级成员唯一允许的其他访问级别。

```csharp
internal class MyInternalClass {}
public class MyPublicClass {}
```

## 内部类

类可以包含内部类，这些内部类可以设置为六个访问级别中的任何一个。访问级别对内部类的影响与对其他成员相同。如果类不可访问，则无法实例化或继承它。默认情况下，内部类是私有的，这意味着它们只能在定义它们的类中使用。

```csharp
class MyBase
{
    // 内部类（嵌套类）
    public class MyPublic {}
    protected internal class MyProtInt {}
    private protected class MyPrivProt {}
    internal class MyInternal {}
    protected class MyProtected {}
    private class MyPrivate {}
}
```

## 访问级别指南

作为指南，在选择访问级别时，通常最好使用尽可能严格的级别。这是因为成员可被访问的位置越多，被错误访问的位置就越多，这会使代码更难调试。使用严格的访问级别还可以更容易地修改类，而不会破坏使用该类的其他程序员的代码。