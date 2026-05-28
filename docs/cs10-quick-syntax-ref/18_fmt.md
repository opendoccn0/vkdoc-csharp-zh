# 十八、抽象

抽象类提供了部分实现，其他类可以在此基础上构建。当一个类被声明为抽象类时，这意味着除了正常的类成员之外，该类还可以包含必须在派生类中实现的不完整成员。

## 抽象成员

任何需要主体的成员都可以被声明为抽象的，比如方法、属性和索引器。这些成员没有实现，只指定它们的签名，而它们的主体用分号替换。

```cs
abstract class Shape
{
  // Abstract method
  public abstract int GetArea();

  // Abstract property
  public abstract int area { get; set; }

  // Abstract indexer
  public abstract int this[int index] { get; set; }

  // Abstract event
  public delegate void MyDelegate();
  public abstract event MyDelegate MyEvent;

  // Abstract class
  public abstract class InnerShape {};
}
```

## 抽象示例

在下面的例子中，该类有一个名为`GetArea`的抽象方法:

```cs
abstract class Shape
{
  protected int x = 100, y = 100;
  public abstract int GetArea();
}
```

如果一个类是从这个抽象类派生的，那么它将被强制重写这个抽象成员。这不同于`virtual`修饰符，它指定可以有选择地覆盖成员。

```cs
class Rectangle : Shape
{
  public override int GetArea() { return x * y; }
}
```

派生类也可以被声明为抽象的，在这种情况下，它不必实现任何抽象成员。

```cs
abstract class Rectangle : Shape {}
```

抽象类也可以从非抽象类继承。

```cs
class NonAbstract {}
abstract class Abstract : NonAbstract {}
```

如果基类有虚成员，这些虚成员可以被重写为抽象成员，以强制进一步的派生类为它们提供新的实现。

```cs
class Vehicle
{
  void virtual Move() {}
}

abstract class Car : Vehicle
{
  void abstract override Move() {}
}
```

抽象类可以用作接口来保存由派生类构成的对象。

```cs
Shape s = new Rectangle();
```

不可能实例化抽象类。即便如此，抽象类可能有构造函数，可以通过使用`base`关键字从派生类中调用这些构造函数。

```cs
Shape s = new Shape(); // compile-time error
```

## 抽象类和接口

抽象类在许多方面类似于接口。两者都可以定义派生类必须实现的成员签名，但是它们都不能被实例化。关键区别首先是抽象类可以包含抽象和非抽象成员，而接口只能包含抽象成员和默认实现。第二，一个类可以实现任意数量的接口，但只能从一个类继承，不管是不是抽象的。

```cs
// Defines default functionality and definitions
abstract class Shape
{
  protected int x = 100, y = 100;
  public abstract int GetArea();
}

// Class is a Shape
class Rectangle : Shape { /* ... */ }

// Defines an interface or a specific functionality
interface IComparable
{
  int Compare(object o);
}

// Class can be compared
class MyClass : IComparable { /* ... */ }
```

抽象类就像非抽象类一样，可以扩展一个基类并实现任意数量的接口。但是，接口不能从类继承。它可以从另一个接口继承，这有效地将两个接口合并为一个。