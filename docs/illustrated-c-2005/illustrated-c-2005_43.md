# 第 17 章 ■ 接口

例如，在下面的代码中，类 `MyClass` 为两个接口的成员声明了显式接口成员实现。注意，此示例中只有显式接口成员实现，没有类级别的实现。

```
interface IIfc1 { void PrintOut(string s); } // Declare interface
interface IIfc2 { void PrintOut(string t); } // Declare interface
class MyClass : IIfc1, IIfc2

{ Qualified interface name
  ↓
  void IIfc1.PrintOut(string s)   // Explicit interface member
  {   // Implementation
      Console.WriteLine("IIfc1: {0}", s);
  }

  Qualified interface name
  ↓
  void IIfc2.PrintOut(string s)   // Explicit interface member
  {   // Implementation
      Console.WriteLine("IIfc2: {0}", s);
  }
}

class Program
{
    static void Main()
    {
        MyClass mc = new MyClass();     // Create class object
        IIfc1 ifc1 = (IIfc1) mc;        // Get reference to IIfc1
        ifc1.PrintOut("interface 1.");  // Call explicit implementation
        IIfc2 ifc2 = (IIfc2) mc;        // Get reference to IIfc2
        ifc2.PrintOut("interface 2.");  // Call explicit implementation
    }
}
```

这段代码产生以下输出：

IIfc1: interface 1.
IIfc2: interface 2.

图 17-9 展示了这段代码。注意图中接口方法并不指向类级别的实现，而是包含它们自己的代码。

图 17-9. 带有显式接口成员实现的接口引用

当存在显式接口成员实现时，允许但不要求有类级别的实现。显式实现满足类或结构必须实现该方法的要求。因此，你可以有以下三种实现场景中的任意一种：

- 类级别实现
- 显式接口成员实现
- 同时包含类级别实现和显式接口成员实现

## 访问显式接口成员实现

显式接口成员实现只能通过接口引用来访问。这意味着即使是同一类的其他成员也无法直接访问它们。

例如，下面的代码展示了类 `MyClass` 的声明，该类通过显式实现来实现了接口 `IIfc1`。注意，即使是同为 `MyClass` 成员的 `Method1` 也无法直接访问该显式实现。

- `Method1` 的前两行会产生编译错误，因为该方法试图直接访问显式实现。
- `Method1` 中只有最后一行能编译通过，因为它将当前对象 (`this`) 的引用转换为接口类型的引用，然后使用该接口引用来调用显式接口实现。

```
class MyClass : IIfc1
{
    void IIfc1.PrintOut(string s)   // Explicit interface implementation
    {
        Console.WriteLine("IIfc1");
    }
    public void Method1()
    {
        PrintOut("...");               // Compile error
        this.PrintOut("...");          // Compile error
        ((IIfc1)this).PrintOut("..."); // OK, call method
    } ↑
} Cast to a reference to the interface
```

这一限制对继承产生了重要影响。由于显式接口成员实现甚至无法被同一类的其他成员直接访问，显然派生自实现该接口的类的子类同样无法直接访问它们。

它们必须始终通过接口引用来访问。

### 接口可以继承接口


前面提到，接口实现可以从基类继承。而接口本身也可以从一个或多个其他接口继承。

- 若要指定接口应继承其他接口，请在接口声明中，于接口名称后的冒号后，用逗号分隔的列表列出基接口名称，如下所示：

```
冒号 基接口列表

↓    ↓

interface IDataIO : IDataRetrieve, IDataStore, IDataRestore

{ ...
```

- 与类不同（类的基类列表中只能有一个类名），接口的基接口列表中可以包含任意数量的接口。

  - 列表中的接口本身也可以有继承而来的接口。
  - 最终得到的接口包含它声明的所有成员，以及其所有基接口的全部成员。

图 17-10 中的代码展示了三个接口的声明。接口 `IDataIO` 派生自前两个接口。右侧的图示表明 `IDataIO` 包含了另外两个接口。

**图 17-10.** *继承多个接口的类*

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 393 页 2006 年 11 月 20 日 星期一 下午 3:29

第 17 章 ■ 接口

**393**

### 将 as 运算符用于接口

`as` 运算符将在第 18 章中详细讨论，但这里也提前提及，因为它常与接口一起使用。

前面提到，可以将类对象引用强制转换为它所实现的接口的引用。然而，如果尝试对未实现该接口的类对象进行强制转换，则会引发异常。为了避免这个问题，可以使用 `as` 运算符。其工作方式如下：

- 如果类实现了接口，表达式返回对该接口的引用。
- 如果类未实现接口，表达式返回 `null` 而不是引发异常。

以下代码演示了 `as` 运算符的使用。第一行使用 `as` 运算符从类对象获取接口引用。表达式的结果将 `b` 的值设置为 `null` 或指向 `ILiveBirth` 接口的引用。

```
类对象引用         接口名
       ↓                ↓
ILiveBirth b = a as ILiveBirth;   // 类似于强制转换：(ILiveBirth)a
       ↑                ↑
 接口引用           运算符
```

第二行检查 `b` 的值，如果不是 `null`，则执行调用接口成员方法的命令。

```csharp
if (b != null)
    Console.WriteLine("Baby is called: {0}", b.BabyCalled());
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 394 页 2006 年 11 月 20 日 星期一 下午 3:29

**394**

第 17 章 ■ 接口

## 不同类实现接口的示例

以下代码说明了前面介绍的接口的几个方面。程序声明了一个名为 `Animal` 的类，用作表示各种动物类型的其他几个类的基类。它还声明了一个名为 `ILiveBirth` 的接口。

`Cat`、`Dog` 和 `Bird` 类都派生自基类 `Animal`。`Cat` 和 `Dog` 都实现了 `ILiveBirth` 接口，但 `Bird` 类没有。

在 `Main` 方法中，程序创建一个 `Animal` 对象数组，并用三种动物类的类对象各一个填充该数组。最后，程序遍历该数组，使用 `as` 运算符检索具有 `ILiveBirth` 接口的每个对象的接口引用，并调用其 `BabyCalled` 方法。

```csharp
interface ILiveBirth   // 声明接口
{
    string BabyCalled();
}

class Animal { }   // 基类 Animal

class Cat : Animal, ILiveBirth   // 声明 Cat 类
{
    string ILiveBirth.BabyCalled()
    {
        return "kitten";
    }
}

class Dog : Animal, ILiveBirth   // 声明 Dog 类
{
    string ILiveBirth.BabyCalled()
    {
        return "puppy";
    }
}

class Bird : Animal   // 声明 Bird 类
{
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book 第 395 页 2006 年 11 月 20 日 星期一 下午 3:29

第 17 章 ■ 接口

**395**

```csharp
class Program
{
    static void Main()
    {
```


```markdown
Animal[] `AnimalArray` = new Animal[3]; // 创建 Animal 数组
`AnimalArray[0]` = new Cat(); // 插入 Cat 类对象
`AnimalArray[1]` = new Bird(); // 插入 Bird 类对象
`AnimalArray[2]` = new Dog(); // 插入 Dog 类对象
foreach (Animal `a` in `AnimalArray`) // 循环遍历数组
{
    ILiveBirth `b` = `a` as ILiveBirth; // 如果实现了 ILiveBirth...
    if (`b` != null)
        Console.WriteLine("Baby is called: {0}", `b.BabyCalled()`);
}
```

上述代码产生以下输出：

Baby is called: kitten  
Baby is called: puppy

图 17-11 展示了数组以及内存中的对象。

**图 17-11.** 基类 Animal 的不同对象类型在数组中交错存放。

