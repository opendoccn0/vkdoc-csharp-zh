# 十三、访问级别

每个类成员都有一个可访问性级别，它决定了该成员在哪里可见。C# 中有六种：`public`、`protected`、`internal`、`protected internal`、`private`、`private protected`，最后一种是在 C# 7.2 中添加的。类成员的默认访问级别是`private`。

## 私有访问

无论访问级别如何，所有成员都可以在声明它们的类（定义类）中访问。这是唯一可以访问私有成员的地方。

```cs
public class Base
{
  // Unrestricted access
  public int iPublic;

  // Defining assembly or derived class
  protected internal int iProtInt;

  // Derived class within defining assembly
  private protected int iPrivProt;

  // Defining assembly
  internal int iInternal;

  // Derived class
  protected int iProtected;

  // Defining class only
  private int iPrivate;

  void Test()
  {
    iPublic    = 0; // allowed
    iProtInt   = 0; // allowed
    iPrivProt  = 0; // allowed
    iInternal  = 0; // allowed
    iProtected = 0; // allowed
    iPrivate   = 0; // allowed
  }
}
```

## 受保护的访问

受保护的成员可以从派生类中访问，但不能从任何其他类访问。

```cs
class Derived : Base
{
  void Test()
  {
    iPublic    = 0; // allowed
    iProtInt   = 0; // allowed
    iPrivProt  = 0; // allowed
    iInternal  = 0; // allowed
    iProtected = 0; // allowed
    iPrivate   = 0; // inaccessible
  }
}
```

## 内部访问

可以在本地程序集中的任何位置访问内部成员，但不能从另一个程序集中访问。程序集是 .NET 项目的编译单元，可以是可执行程序（`.exe`）或库（`.dll`）。

```cs
// Defining assembly
class AnyClass
{
  void Test(Base b)
  {
    b.iPublic    = 0; // allowed
    b.iProtInt   = 0; // allowed
    b.iPrivProt  = 0; // inaccessible
    b.iInternal  = 0; // allowed
    b.iProtected = 0; // inaccessible
    b.iPrivate   = 0; // inaccessible
  }
}
```

在 Visual Studio 中，项目（程序集）包含在解决方案中。通过在“解决方案资源管理器”窗口中右击解决方案节点并选择“添加 ➤ 新项目”，可以向解决方案中添加第二个项目。

为了使第二个项目能够引用第一个项目中的可访问类型，您需要添加一个引用。为此，右键单击第二个项目的“引用”节点，然后单击“添加引用”。在“项目”下，选择第一个项目的名称，然后单击“确定”添加引用。

## 受保护的内部访问

受保护的内部访问意味着受保护的或内部的。因此，受保护的内部成员可以在当前程序集中的任何位置访问，或者在从封闭类派生的程序集外部的类中访问。

```cs
// Other assembly
class Derived : Base
{
  void Test()
  {
    iPublic    = 0; // allowed
    iProtInt   = 0; // allowed
    iPrivProt  = 0; // inaccessible
    iInternal  = 0; // inaccessible
    iProtected = 0; // allowed
    iPrivate   = 0; // inaccessible
  }
}
```

## 私人保护访问

私有受保护成员只能在从定义类型派生的类型的定义程序集中访问。换句话说，该访问级别将成员的可见性限制为受保护和内部。

```cs
// Defining assembly
class Derived : Base
{
  void Test()
  {
    iPublic    = 0; // allowed
    iProtInt   = 0; // allowed
    iPrivProt  = 0; // allowed
    iInternal  = 0; // allowed
    iProtected = 0; // allowed
    iPrivate   = 0; // inaccessible
  }
}
```

## 公共访问

`public`修饰符允许从任何可以引用成员的地方进行无限制的访问。

```cs
// Other assembly
class AnyClass
{
  void Test(Base b)
  {
    b.iPublic    = 0; // allowed
    b.iProtInt   = 0; // inaccessible
    b.iPrivProt  = 0; // inaccessible
    b.iInternal  = 0; // inaccessible
    b.iProtected = 0; // inaccessible
    b.iPrivate   = 0; // inaccessible
  }
}
```

## 顶级访问级别

顶级成员是在任何其他类型之外声明的类型。在 C# 中，可以在顶层声明以下类型：`class`、`interface`、`struct`、`enum`和`delegate`。默认情况下，这些未包含的成员具有内部访问权限。为了能够使用另一个程序集的顶级成员，该成员必须被标记为`public`。这是顶级成员唯一允许的其他访问级别。

```cs
internal class InternalClass {}
public class PublicClass {}
```

## 内部类

类可以包含内部类，可以设置为六个访问级别中的任何一个。访问级别对内部类的影响与对其他成员的影响相同。如果该类不可访问，则不能实例化或继承。默认情况下，内部类是私有的，这意味着它们只能在定义它们的类中使用。

```cs
class MyClass
{
  // Inner classes (nested classes)
  public class PublicClass {}
  protected internal class ProtIntClass {}
  private protected class PrivProtClass {}
  internal class InternalClass {}
  protected class ProtectedClass {}
  private class PrivateClass {}
}
```

## 访问级别指南

作为指南，在选择访问级别时，通常最好尽可能使用最严格的级别。这是因为成员可以被访问的位置越多，它可以被错误访问的位置就越多，这使得代码更难调试。使用限制性访问级别还会使修改一个类变得更容易，而不会破坏使用该类的任何其他程序员的代码。