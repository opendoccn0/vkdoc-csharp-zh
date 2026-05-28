# 12. 重定义成员

派生类中的成员可以重定义其基类中的成员。这可以对所有类型的继承成员进行，但最常用于为实例方法提供新的实现。要为方法提供新的实现，需要在子类中使用与基类中相同的签名来重定义该方法。签名包括方法的名称、参数和返回类型。

```csharp
class Rectangle
{ 
  public int x = 1, y = 10;
  public int GetArea() { return x * y; }
} 

class Square : Rectangle
{ 
  public int GetArea() { return 2 * x; }
}
```

## 隐藏成员

必须指定该方法是打算隐藏还是重写继承的方法。默认情况下，新方法会隐藏它，但编译器会发出警告，要求显式指定行为。要消除警告，需要使用 `new` 修饰符。这指定了意图是隐藏继承的方法，并用新的实现替换它。

```csharp
class Square : Rectangle
{ 
  public new int GetArea() { return 2 * x; }
}
```

## 重写成员

在可以重写方法之前，必须先将 `virtual` 修饰符添加到基类的方法中。此修饰符允许在派生类中重写该方法。

```csharp
class Rectangle
{ 
  public int x = 1, y = 10;
  public virtual int GetArea() { return x * y; }
} 
```

然后可以使用 `override` 修饰符来更改继承方法的实现。

```csharp
class Square : Rectangle
{ 
  public override int GetArea() { return 2 * x; }
}
```

## 隐藏与重写

`override` 和 `new` 之间的区别在 `Square` 向上转换为 `Rectangle` 时体现出来。如果使用 `new` 修饰符重定义方法，则允许访问在 `Rectangle` 中定义的先前被隐藏的方法。另一方面，如果使用 `override` 修饰符重定义方法，则向上转换后仍会调用在 `Square` 中定义的版本。基本上，`new` 修饰符在类层次结构中向下重定义方法，而 `override` 修饰符则在层次结构中向上和向下都重定义方法。

### sealed 关键字

若要阻止重写的方法在派生类的继承类中被进一步重写，可将该方法声明为 `sealed`，以抵消 `virtual` 修饰符的作用。

```csharp
class MyClass
{
  public sealed override int NonOverridable() {}
}
```

类也可以声明为 `sealed`，以防止任何类继承它。

```csharp
sealed class NonInheritable {}
```

### base 关键字

有一种方法可以访问父类的方法，即使它已被重新定义。这可以通过使用 `base` 关键字来引用基类实例来实现。无论方法是隐藏还是重写，都可以通过使用此关键字来访问。

```csharp
class Triangle : Rectangle
{
  public override GetArea() { return base.GetArea()/2; }
}
```

`base` 关键字也可用于从派生类构造函数调用基类构造函数。此时，该关键字在构造函数体之前用作方法调用，并以冒号为前缀。

```csharp
class Rectangle
{
  public int x = 1, y = 10;
  public Rectangle(int a, int b) { x = a; y = b; }
}

class Square : Rectangle
{
  public Square(int a) : base(a,a) {}
}
```

当派生类构造函数没有显式调用基类构造函数时，编译器将自动插入对无参数基类构造函数的调用，以确保基类被正确构造。

```csharp
class Square : Rectangle
{
  public Square(int a) {} // 隐式添加了 : base()
}
```

请注意，如果基类定义了非无参数的构造函数，编译器将不会创建默认的无参数构造函数。因此，在派生类中定义构造函数时，如果没有显式调用已定义的基类构造函数，将导致编译时错误。

```csharp
class Base { public Base(int a) {} }
class Derived : Base {} // 编译时错误
```