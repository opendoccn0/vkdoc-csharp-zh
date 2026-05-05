# 第 17 章 接口

- 什么是接口？
- 声明接口
- 实现接口
- 接口是引用类型
- 实现多个接口
- 用重复成员实现接口
- 多个接口的引用
- 继承成员作为实现
- 显式接口成员实现
- 接口可以继承接口
- 在接口中使用 `as` 运算符

### 什么是接口？

**接口**是一种引用类型，它表示一组函数成员，但不实现这些成员。其他类型（类或结构）可以实现接口。

为了直观理解接口，我先展示一个已定义好的接口。`BCL` 中声明了一个名为 `IComparable` 的接口，如下代码所示。注意接口体中只包含一个方法 `CompareTo` 的声明，它接受一个 `object` 类型的参数。尽管该方法有名称、参数和返回类型，但没有实现，而是用分号代替了实现。


```text
关键字 接口名称
   ↓           ↓
public interface IComparable
{
    int CompareTo( object obj );
} ↑
分号代替方法实现
```

图 17-1 演示了接口`IComparable`。`CompareTo`方法以灰色显示，表示它不包含实现。

**图 17-1.** *接口的表示* `IComparable`

尽管接口声明没有为方法提供实现，但接口`IComparable`的.NET 文档描述了该方法应该做什么，以防你决定创建一个实现该接口的类或结构体。文档指出，当调用该方法时，它应返回以下值之一：

- 负值，如果当前对象小于参数对象。
- 正值，如果当前对象大于参数对象。
- 零，如果两个对象在比较中被视为相等。

## 第 17 章 - 接口

#### 使用 IComparable 接口的示例

要理解这意味着什么以及它为什么有用，我们先来看以下代码，它接受一个未排序的整数数组并按升序排序。

- 第一行创建一个包含五个整数的数组，这些整数没有特定顺序。
- 第二行使用`Array`类的静态`Sort`方法对元素进行排序。
- `foreach`循环将它们打印出来，显示这些整数现在已按升序排列。

```csharp
int[] MyInt = new int[5] { 20, 4, 16, 9, 2 }; // Create an array of ints.
Array.Sort(MyInt); // Sort elements by magnitude.
foreach (int i in MyInt) // Print them out.
    Console.Write("{0} ", i);
```

这段代码产生以下输出：

2 4 9 16 20

`Sort`方法在`int`数组上工作得很好，但是如果你尝试在自己的类上使用它，会发生什么？如下所示：

```csharp
class MyClass // Declare a simple class.
{
    public int TheValue;
}
...
MyClass[] mc = new MyClass[5]; // Create an array of five elements.
... // Create and initialize the elements.
Array.Sort(mc); // Try to use Sort--raises exception
```

当你尝试运行这段代码时，它会引发异常。那么为什么它适用于`int`数组，却不适用于`MyClass`对象数组呢？

`Sort`不适用于用户定义对象数组的原因是，它依赖于数组中的对象实现`IComparable`接口。当`Sort`运行时，它通过调用元素的`CompareTo`方法并传入另一个元素的引用作为参数来比较数组中的一个元素与另一个元素。

`int`类型实现了`IComparable`，但`MyClass`没有，所以当`Sort`尝试调用`MyClass`不存在的`CompareTo`方法时，它会引发异常。

那么如何让`Sort`方法适用于`MyClass`类型的对象呢？要实现一个接口，类或结构体必须做两件事：

- 它必须在基类列表中列出接口名称。
- 它必须为接口的每个成员提供实现。

例如，以下代码更新了`MyClass`以实现`IComparable`接口。请注意代码的以下几点：

- 接口名称被列在类声明的基类列表中。
- 该类实现了一个名为`CompareTo`的方法，其参数类型和返回类型与接口成员相匹配。
- `CompareTo`方法按照接口文档中给出的定义实现。也就是说，根据其值与传入方法的对象进行比较的结果，返回-1、1 或 0。

```csharp
// Interface name in base class list
//         ↓
class MyClass : IComparable
{
    public int TheValue;
    public int CompareTo(object obj) // Implementation of interface method
    {
        MyClass mc = (MyClass)obj;
        if (this.TheValue < mc.TheValue) return -1;
        if (this.TheValue > mc.TheValue) return 1;
        return 0;
    }
}
```


## 第 17 章：接口

图 17-2 展示了更新后的类。从灰色接口方法指向类方法的箭头表示接口方法不包含代码，而是由类级别的方法实现。

**图 17-2.** *在 `MyClass` 中实现 `IComparable`*

现在 `MyClass` 实现了 `IComparable`，`Sort` 方法也能对它起作用。顺便提一下，仅声明 `CompareTo` 方法是不够的——它必须作为实现接口的一部分，这意味着要将接口名放在基类列表中。

下面展示了完整的更新后代码，现在可以使用 `Sort` 方法对 `MyClass` 对象的数组进行排序。`Main` 创建并初始化了一个 `MyClass` 对象数组，然后将其打印出来。接着它调用 `Sort` 并再次打印数组，以显示它们已被排序。

```csharp
class MyClass: IComparable     // Class implements interface
{
    public int TheValue;

    public int CompareTo(object obj)   // Implement the method.
    {
        MyClass mc = (MyClass)obj;
        if (this.TheValue < mc.TheValue) return -1;
        if (this.TheValue > mc.TheValue) return 1;
        return 0;
    }
}

class Program
{
    static void PrintOut(string s, MyClass[] ma)
    {
        Console.Write(s);
        foreach (MyClass i in ma)
            Console.Write("{0} ", i.TheValue);
        Console.WriteLine("");
    }

    static void Main()
    {
        int[] MyInt = new int[5] { 20, 4, 16, 9, 2 };
        MyClass[] MyMc = new MyClass[5];   // Create array of MyClass objs
        for (int i = 0; i < 5; i++)        // Initialize the array.
        {
            MyMc[i] = new MyClass();
            MyMc[i].TheValue = MyInt[i];
        }

        PrintOut("Initial Order: ", MyMc);   // Print the initial array.
        Array.Sort(MyMc);                    // Sort the array.
        PrintOut("Sorted Order: ", MyMc);    // Print the sorted array.
    }
}
```

这段代码产生以下输出：

```
Initial Order: 20 4 16 9 2
Sorted Order: 2 4 9 16 20
```

### 声明接口

上一节使用了基类库（BCL）中已声明的接口。本节将介绍如何声明接口。

关于声明接口，需要了解的重要事项如下：

- 接口声明只能包含以下几类函数成员的声明：
  - 方法
  - 属性
  - 事件
  - 索引器
- 这些函数成员的声明不能包含任何实现代码。相反，每个成员声明的主体必须使用分号。
- 接口声明不能包含数据成员。
- 按照约定，接口名称以大写字母 *I* 开头（例如 `ISaveable`）。

例如，下面的代码展示了一个包含两个方法成员的接口声明：

```csharp
interface IMyInterface1
{
    int DoStuff(int nVar1, long lVar2);
    double DoOtherStuff(string s, long x);
}
```

接口的可访问性与接口成员的可访问性之间存在重要区别。

- 接口声明可以使用任何访问修饰符：`public`、`protected`、`internal` 或 `private`。
- 但接口的*成员*是隐式 `public` 的，不允许使用任何访问修饰符，包括 `public`。

```csharp
public interface IMyInterface2
{
    private int Method1(int nVar1, long lVar2);   // Error
}
```

接口允许使用访问修饰符。接口成员不允许使用访问修饰符。

### 实现接口

接口只能由类或结构实现。如 `Sort` 示例所示，要实现接口，类或结构必须


## 包含接口

-   在基类列表中包含接口名称。
-   为接口的每个成员提供实现。

例如，以下代码展示了类 `MyClass` 的新声明，该类实现了上一节中声明的接口 `IMyInterface1`。注意，接口名称列在冒号后的基类列表中，并且该类为接口成员提供了实际的实现代码。

冒号 接口名
↓      ↓

```
class MyClass: IMyInterface1
{
    int DoStuff(int nVar1, long lVar2)
    { ... } // 实现代码
    double DoOtherStuff(string s, long x)
    { ... } // 实现代码
}
```

关于实现接口，需要了解以下几个重要事项：

-   如果一个类实现了一个接口，它必须实现该接口的所有成员。
-   如果一个类派生自一个基类，并且还实现了接口，那么基类的名称必须列在任何接口之前的基类列表中，如下所示：

基类必须在前    接口名称
↓                           ↓

```
class Derived : MyBaseClass, IIfc1, IEnumerable, IEnumerator
{
    ...
}
```

#### 简单接口示例

以下代码声明了一个名为 `IIfc1` 的接口，其中包含一个名为 `PrintOut` 的方法。类 `MyClass` 通过在其基类列表中列出 `IIfc1` 并提供与接口成员签名和返回类型匹配的 `PrintOut` 方法来实现该接口。`Main` 创建了该类的一个对象，并通过该对象调用方法。

```
interface IIfc1           // 声明接口
{                         // 用分号代替方法体
    void PrintOut(string s);
}

class MyClass : IIfc1     // 实现接口
{
    public void PrintOut(string s)   // 实现
    {
        Console.WriteLine("Calling through: {0}", s);
    }
}

class Program
{
    static void Main()
    {
        MyClass mc = new MyClass();   // 创建实例
        mc.PrintOut("object.");       // 调用方法
    }
}
```

该代码生成以下输出：

```
Calling through: object.
```

### 接口是引用类型

接口不仅仅是类或结构体需要实现的成员列表。它是一种引用类型。

你无法直接通过类对象的成员来访问接口。但是，你可以通过将类对象引用强制转换为接口类型来获取*对接口的引用*。一旦你获得了对接口的引用，就可以使用点语法通过该引用来调用接口成员。

例如，以下代码展示了如何从类对象引用获取接口引用。

-   在第一行语句中，变量 `mc` 是一个实现了接口 `IIfc1` 的类对象的引用。该语句将该引用强制转换为对接口的引用，并将其赋值给变量 `ifc`。
-   第二行语句使用对接口的引用来调用实现方法。

接口               转换为接口
↓                  ↓
`IIfc1 ifc = (IIfc1) mc;`   // 获取对接口的引用
↑                  ↑
接口引用            类对象引用

`ifc.PrintOut("interface");`   // 使用对接口的引用调用成员
↑
使用点语法通过对接口的引用进行调用。

例如，以下代码声明了一个接口和一个实现该接口的类。`Main` 中的代码创建了该类的一个对象，并通过类对象调用实现方法。它还创建了一个接口类型的变量，将类对象的引用强制转换为接口类型，然后通过对接口的引用来调用实现方法。

```
interface IIfc1
{
    void PrintOut(string s);
}

class MyClass : IIfc1
{
    public void PrintOut(string s)
    {
        Console.WriteLine("Calling through: {0}", s);
    }
}

class Program
{
    static void Main()
    {
        MyClass mc = new MyClass();
        IIfc1 ifc = (IIfc1) mc;
        ifc.PrintOut("interface");
    }
}
```


## 第 17 章：接口

```csharp
static void Main()
{
    MyClass mc = new MyClass(); // Create class object
    mc.PrintOut("object."); // Call class object implementation method
    IIfc1 ifc = (IIfc1)mc; // Cast class object ref to interface ref
    ifc.PrintOut("interface."); // Call interface method
}
}
```

图 17-3 展示了该类以及指向该接口的引用。

**图 17-3.** *指向类对象的引用和指向接口的引用*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 实现多个接口

在到目前为止的示例中，类都只实现了一个接口。

- 一个类或结构可以实现任意数量的接口。
- 所有已实现的接口都必须列在基类列表中，并用逗号分隔（如果存在基类，则跟在基类名称后面）。

例如，以下代码展示了类 `MyData`，它实现了两个接口：`IDataRetrieve` 和 `IDataStore`。图 17-4 展示了前面代码中类的多接口实现。

```csharp
interface IDataRetrieve { int GetData(); } // Declare interface
interface IDataStore { void SetData( int x ); } // Declare interface

class MyData: IDataRetrieve, IDataStore // Declare class
{
    int mem1; // Declare field
    public int GetData() { return mem1; }
    public void SetData( int x ){ mem1 = x; }
}

class Program {
    static void Main() { // Main
        MyData data = new MyData();
        data.SetData( 5 );
        Console.WriteLine("Value = {0}", data.GetData());
    }
}
```

**图 17-4.** *实现多个接口的类*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 实现具有重复成员的接口

由于一个类可以实现任意数量的接口，因此有可能两个或更多接口成员具有相同的签名和返回类型。编译器如何处理这种情况？

例如，假设有两个接口——`IIfc1` 和 `IIfc2`，如下所示。每个接口都有一个名为 `PrintOut` 的方法，且具有相同的签名和返回类型。如果要创建一个同时实现这两个接口的类，应该如何应对这些重复的接口方法？

```csharp
interface IIfc1
{
    void PrintOut(string s);
}

interface IIfc2
{
    void PrintOut(string t);
}
```

答案是：如果一个类实现了多个接口，并且其中几个接口具有相同签名和返回类型的成员，那么该类可以实现一个单独的成员来满足所有包含该重复成员的接口。

例如，以下代码展示了类 `MyClass` 的声明，它同时实现了 `IIfc1` 和 `IIfc2`。其 `PrintOut` 方法的实现同时满足两个接口的要求。

```csharp
class MyClass : IIfc1, IIfc2 // Implement both interfaces
{
    public void PrintOut(string s) // Single implementation for both
    {
        Console.WriteLine("Calling through: {0}", s);
    }
}

class Program
{
    static void Main()
    {
        MyClass mc = new MyClass();
        mc.PrintOut("object.");
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

这段代码产生以下输出：

```
Calling through: object.
```

图 17-5 展示了重复的接口方法被一个单一的类级别方法实现所实现。

**图 17-5.** *同一个类成员实现的多个接口*

## 多个接口的引用

之前你了解到接口是引用类型，并且可以通过将对象引用强制转换为接口类型来获取对接口的引用。如果一个类实现了多个接口，你可以为每个接口分别获取引用。

例如，以下类实现了两个接口，但只有一个 `PrintOut` 方法。`Main` 中的代码通过三种方式调用 `PrintOut` 方法：

- 通过类对象
- 通过对 `IIfc1` 接口的引用

