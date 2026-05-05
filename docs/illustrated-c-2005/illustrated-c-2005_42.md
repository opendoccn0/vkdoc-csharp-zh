# 第 17 章 ■ 接口

- 通过指向 `IIfc2` 接口的引用。

[www.it-ebooks.info](http://www.it-ebooks.info/)

```csharp
interface IIfc1 { void PrintOut(string s); } // 声明接口
interface IIfc2 { void PrintOut(string s); } // 声明接口
class MyClass : IIfc1, IIfc2 { // 声明类
    public void PrintOut(string s)
    {
        Console.WriteLine("Calling through: {0}", s);
    }
}

class Program {
    static void Main()
    {
        MyClass mc = new MyClass();
        IIfc1 ifc1 = (IIfc1) mc; // 获取 IIfc1 引用
        IIfc2 ifc2 = (IIfc2) mc; // 获取 IIfc2 引用
        mc.PrintOut("object."); // 通过类对象调用
        ifc1.PrintOut("interface 1."); // 通过 IIfc1 调用
        ifc2.PrintOut("interface 2."); // 通过 IIfc2 调用
    }
}
```

这段代码产生以下输出：

```text
Calling through: object.
Calling through: interface 1.
Calling through: interface 2.
```

图 17-6 展示了类对象及其指向类对象、`IIfc1` 和 `IIfc2` 的引用。

**图 17-6.** *类中指向不同接口的独立引用*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 将继承成员作为实现

实现接口的类可以从其某个基类继承实现代码。例如，以下代码演示了一个类从基类继承实现代码。

- `IIfc1` 是一个包含名为 `PrintOut` 的方法成员的接口。
- `MyBaseClass` 包含一个与 `IIfc1` 方法匹配的名为 `PrintOut` 的方法。
- `Derived` 类声明体为空，但它派生自 `MyBaseClass`，并在其基类列表中包含 `IIfc1`。
- 尽管 `Derived` 的声明体为空，但基类中的代码满足了实现接口的要求。

```csharp
interface IIfc1 { void PrintOut(string s); }

class MyBaseClass // 声明基类
{
    public void PrintOut(string s) // 声明方法
    {
        Console.WriteLine("Calling through: {0}", s);
    }
}

class Derived : MyBaseClass, IIfc1 // 声明类
{
}

class Program {
    static void Main()
    {
        Derived d = new Derived(); // 创建类对象
        d.PrintOut("object."); // 调用方法
    }
}
```

图 17-7 展示了上述代码。注意从 `IIfc1` 指向基类代码的箭头。

**图 17-7.** *基类中的实现*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 显式接口成员实现

在前面的小节中，你看到可以使用单个类实现来实现多个接口。图 17-5 和图 17-6 对此进行了说明。

但如果你希望为每个接口提供单独的实现呢？在这种情况下，你可以创建所谓的*显式接口成员实现*。显式接口成员实现具有以下特点：

- 与所有接口实现一样，它被放置在实现接口的类或结构体中。
- 它使用*限定接口名称*来声明，该名称由接口名和成员名组成，中间用点分隔。

例如，以下代码展示了声明显式接口成员实现的语法。`MyClass` 实现的两个接口各自实现了自己版本的 `PrintOut` 方法。

```csharp
class MyClass : IIfc1, IIfc2
{                     // 限定接口名称
    void IIfc1.PrintOut(string s) // 显式实现
    { ... }
    void IIfc2.PrintOut(string s) // 显式实现
    { ... }
}
```

图 17-8 展示了类和接口。注意，代表显式接口成员实现的方框未显示为灰色，因为它们现在代表实际代码。

**图 17-8.** *显式接口成员实现*

