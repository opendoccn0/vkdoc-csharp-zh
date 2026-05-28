# 18. 抽象类

抽象类提供了其他类可以构建的部分实现。当一个类被声明为抽象时，意味着除了普通的类成员之外，该类还可以包含必须在派生类中实现的不完整成员。

## 抽象成员

任何需要主体的成员都可以声明为抽象——例如方法、属性和索引器。这些成员随后保持未实现状态，仅指定其签名，而其主体由分号代替。

```csharp
abstract class Shape
{
    // 抽象方法
    public abstract int GetArea();
    // 抽象属性
    public abstract int area { get; set; }
    // 抽象索引器
    public abstract int this[int index] { get; set; }
    // 抽象事件
    public delegate void MyDelegate();
    public abstract event MyDelegate MyEvent;
    // 抽象类
    public abstract class InnerShape {};
}
```

## 抽象类示例

在以下示例中，该类有一个名为 `GetArea` 的抽象方法。

```csharp
abstract class Shape
{
    private int x = 100, y = 100;
    public abstract int GetArea();
}
```

如果某个类派生自这个抽象类，那么它必须重写该抽象成员。这与 `virtual` 修饰符不同，后者指定该成员可以选择性地重写。

```csharp
class Rectangle : Shape
{
    public int GetArea() { return x * y; }
}
```

派生类也可以声明为抽象类，在这种情况下，它不必实现任何抽象成员。

```csharp
abstract class Rectangle : Shape {}
```

抽象类也可以继承自非抽象类。

```csharp
class NonAbstract {}
abstract class Abstract : NonAbstract {}
```

如果基类有虚成员，则可以将这些成员重写为抽象成员，以强制进一步的派生类为它们提供新的实现。

```csharp
class MyClass
{
    void virtual Dummy() {}
}
abstract class Abstract : MyClass
{
    void abstract override Dummy() {}
}
```

抽象类可以用作接口来保存由派生类创建的对象。

```csharp
Shape s = new Rectangle();
```

不能实例化抽象类。即便如此，抽象类也可以拥有构造函数，这些构造函数可以通过使用 `base` 关键字从派生类中调用。

```csharp
Shape s = new Shape(); // 编译时错误
```

## 抽象类与接口

抽象类与接口在许多方面相似。两者都可以定义派生类必须实现的成员签名，但都不能被实例化。关键区别在于：首先，抽象类可以包含非抽象成员，而接口则不能；其次，一个类可以实现任意数量的接口，但只能继承自一个类（无论是否为抽象类）。

```csharp
// 定义默认功能与定义
abstract class Shape
{
    public int x = 100, y = 100;
    public abstract int GetArea();
}
class Rectangle : Shape {} // 类是一种 Shape

// 定义接口或特定功能
interface IComparable
{
    int Compare(object o);
}
class MyClass : IComparable {} // 类可进行比较
```

抽象类与非抽象类一样，可以扩展一个基类并实现任意数量的接口。然而，接口不能继承自类，但可以继承自另一个接口，这实际上将两个接口合并为一个。