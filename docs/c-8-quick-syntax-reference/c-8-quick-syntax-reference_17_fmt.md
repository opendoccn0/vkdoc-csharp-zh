# 17. 接口

接口用于指定派生类必须实现的成员。它们使用 `interface` 关键字后跟名称和代码块来定义。其命名约定是以大写字母 `I` 开头，然后每个单词的首字母大写。

```
interface IMyInterface {}
```

## 接口签名

接口代码块只能包含签名，并且只能是方法、属性、索引器和事件的签名。接口成员不能有任何实现。相反，它们的主体由分号代替。它们也不能有任何限制性访问修饰符，因为接口成员始终是公共的。

```
interface IMyInterface
{
    // 接口方法
    int GetArea();
    // 接口属性
    int Area { get; set; }
    // 接口索引器
    int this[int index] { get; set; }
    // 接口事件
    event System.EventHandler MyEvent;
}
```

## 接口示例

在以下示例中，定义了一个名为 `IComparable` 的接口，其中包含一个名为 `Compare` 的单一方法。

```
interface IComparable
{
    int Compare(object o);
}
```

接下来定义的 `Circle` 类使用与继承相同的表示法实现了此接口。然后，`Circle` 类必须定义 `Compare` 方法，对于此类，该方法将返回圆半径之间的差值。实现的成员必须是公共的，并且具有与接口中定义的签名相同的签名。

```
class Circle : IComparable
{
    int r;
    public int Compare(object o)
    {
        return r - (o as Circle).r;
    }
}
```

尽管一个类只能从一个基类继承，但它可以实现任意数量的接口。它通过在基类之后以逗号分隔的列表指定接口来实现这一点。

## 功能接口

`IComparable` 展示了接口的第一个用途，即定义类可以共享的特定功能。它允许程序员使用接口成员，而无需知道类的实际类型。为了说明这一点，以下方法接受两个 `IComparable` 对象并返回较大的一个。此方法适用于实现 `IComparable` 接口的同一类的任何两个对象，因为该方法仅使用通过该接口公开的功能。

```
static object Largest(IComparable a, IComparable b)
{
    return (a.Compare(b) > 0) ? a : b;
}
```

## 类接口

使用接口的第二种方式是为类提供一个实际的接口，通过该接口可以使用该类。这样的接口定义了使用该类的程序员所需的功能。

```
interface IMyClass
{
    void Exposed();
}
class MyClass : IMyClass
{
    public void Exposed() {}
    public void Hidden()  {}
}
```

然后，程序员可以通过将对象封装在接口类型的变量中，通过此接口查看类的实例。

```
IMyInterface m = new MyClass();
```

这种抽象提供了两个好处。首先，它使其他程序员更容易使用该类，因为他们现在只能访问与他们相关的成员。其次，它使类更加灵活，因为只要遵循接口，其实现就可以更改，而使用该类的其他程序员不会察觉到。

## 默认实现

C# 8.0 增加了为接口成员创建默认实现的能力。考虑以下简单日志记录接口的示例。

```
interface ILogger
{
    void Info(string message);
}
class ConsoleLogger : ILogger
{
    public void Info(string message)
    {
        Console.WriteLine(message);
    }
}
```

通过提供默认实现，可以用新成员扩展此现有接口，而不会破坏任何使用该接口的类。

```
interface ILogger
{
    void Info(string message);
    void Error(string message)
    {
        Console.WriteLine(message);
    }
}
```