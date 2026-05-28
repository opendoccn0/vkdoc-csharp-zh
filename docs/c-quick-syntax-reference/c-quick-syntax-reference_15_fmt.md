# 13. 访问级别

## 概述

每个类成员都有一个可访问性级别，该级别决定了成员在何处可见。C# 中有五种可访问性级别：`public`、`protected`、`internal`、`protected internal` 和 `private`。类成员的默认访问级别是 `private`。

## 私有访问

无论访问级别如何，所有成员在声明它们的类（即封闭类）中都是可访问的。这是唯一可以访问私有成员的地方。

```
class MyBase
{
  // 无限制访问
  public int myPublic;
  // 定义程序集或派生类
  protected internal int myProtInt;
  // 定义程序集
  internal int myInternal;
  // 定义类或派生类
  protected int myProtected;
  // 仅定义类
  private int myPrivate;

  void Test()
  {
    myPublic    = 0; // 允许
    myProtInt   = 0; // 允许
    myInternal  = 0; // 允许
    myProtected = 0; // 允许
    myPrivate   = 0; // 允许
  }
}
```

## 受保护访问

受保护成员也可以从派生类内部访问，但无法从其他类访问。

```
class Derived : MyBase
{
  void Test()
  {
    myPublic    = 0; // 允许
    myProtInt   = 0; // 允许
    myInternal  = 0; // 允许
    myProtected = 0; // 允许
    myPrivate   = 0; // 无法访问
  }
}
```

## 内部访问

内部成员可以在本地程序集内的任何位置访问，但不能从另一个程序集访问。在 .NET 中，程序集可以是程序（`.exe`）或库（`.dll`）。

```
// 定义程序集
class AnyClass
{
  void Test(MyBase m)
  {
    m.myPublic    = 0; // 允许
    m.myProtInt   = 0; // 允许
    m.myInternal  = 0; // 允许
    m.myProtected = 0; // 无法访问
    m.myPrivate   = 0; // 无法访问
  }
}
```

## 受保护内部访问

受保护内部访问意味着受保护或内部。因此，受保护内部成员可以在当前程序集内的任何位置访问，或者在程序集外部从封闭类派生的类中访问。

```
// 其他程序集
class Derived : MyBase
{
  void Test(MyBase m)
  {
    m.myPublic    = 0; // 允许
    m.myProtInt   = 0; // 允许
    m.myInternal  = 0; // 无法访问
    m.myProtected = 0; // 允许
    m.myPrivate   = 0; // 无法访问
  }
}
```

## 公共访问

公共访问允许从任何可以引用该成员的位置进行无限制访问。

```
// 其他程序集
class AnyClass
{
  void Test(MyBase m)
  {
    m.myPublic    = 0; // 允许
    m.myProtInt   = 0; // 无法访问
    m.myInternal  = 0; // 无法访问
    m.myProtected = 0; // 无法访问
    m.myPrivate   = 0; // 无法访问
  }
}
```

## 顶级访问级别

顶级成员是在任何其他类型之外声明的类型。在 C# 中，以下类型可以在顶级声明：`class`、`interface`、`struct`、`enum` 和 `delegate`。默认情况下，这些未包含的成员被赋予内部访问权限。为了能够从另一个程序集使用顶级成员，必须将这些成员标记为 `public`。这是顶级成员唯一允许的其他访问级别。

```
internal class MyInternalClass {}
public class MyPublicClass {}
```

## 内部类

类可以包含内部类，这些内部类可以设置为五种访问级别中的任何一种。访问级别对内部类的影响与对其他成员相同。如果类不可访问，则无法实例化或继承它。默认情况下，内部类是私有的，这意味着它们只能在定义它们的类中使用。

```
class MyBase
{
  // 内部类（嵌套类）
  public    class MyPublic {}
  protected internal class MyProtInt {}
  internal  class MyInternal {}
  protected class MyProtected {}
  private   class MyPrivate {}
}
```

## 访问级别指南

作为指南，在选择访问级别时，通常最好使用尽可能严格的级别。这是因为成员可被访问的地方越多，被错误访问的地方就越多，这会使代码更难调试。使用严格的访问级别还可以更容易地修改类，而不会破坏使用该类的其他程序员的代码。