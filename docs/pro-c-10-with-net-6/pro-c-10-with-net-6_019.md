# 装箱/拆箱操作码

如果你使用`ildasm.exe`检查编译后的程序集，你会发现以下内容：

```
.method assembly hidebysig static
void '<<Main>$>g__SimpleBoxUnboxOperation|0_0'() cil managed
{
  .maxstack 1
  .locals init (int32 V_0, object V_1, int32 V_2)
  IL_0000: nop
  IL_0001: ldc.i4.s 25
  IL_0003: stloc.0
  IL_0004: ldloc.0
  IL_0005: box [System.Runtime]System.Int32
  IL_000a: stloc.1
  IL_000b: ldloc.1
  IL_000c: unbox.any [System.Runtime]System.Int32
  IL_0011: stloc.2
  IL_0012: ret
} // end of method '<Program>$'::'<<Main>$>g__SimpleBoxUnboxOperation|0_0'
```

请记住，与执行典型类型转换不同，你*必须*将数据拆箱为适当的数据类型。

如果你尝试将数据拆箱为不正确的数据类型，则会抛出`InvalidCastException`异常。为了完全安全，你应该将每个拆箱操作包装在`try/catch`逻辑中；然而，对每个拆箱操作都这样做会相当繁琐。考虑以下代码更新，它将抛出一个错误，因为你试图将装箱的`int`拆箱为`long`：

```csharp
static void SimpleBoxUnboxOperation()
{
    // 创建一个值类型（int）变量。
    int myInt = 25;

    // 将 int 装箱为对象引用。
    object boxedInt = myInt;

    // 以错误的数据类型拆箱，以触发
    // 运行时异常。
    try
    {
        long unboxedLong = (long)boxedInt;
    }
    catch (InvalidCastException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

乍一看，装箱/拆箱似乎是一个相当平淡无奇的语言特性，更多是学术性的而非实用性的。毕竟，你很少需要像这里所示的那样将局部值类型存储在局部对象变量中。然而，事实证明装箱/拆箱过程非常有用，因为它允许你假设所有内容都可以被视为`System.Object`，而`CoreCLR`会为你处理与内存相关的细节。

## 第 10 章 ■ 集合与泛型

让我们看看这些技术的实际应用。我们将检查`System.Collections.ArrayList`类，并使用它来保存一批数值（栈分配）数据。`ArrayList`类的相关成员如下所示。请注意，它们被设计为操作`System.Object`数据。现在考虑`Add()`、`Insert()`和`Remove()`方法，以及类索引器。

```csharp
public class ArrayList : IList, ICloneable
{
    ...
    public virtual int Add(object? value);
    public virtual void Insert(int index, object? value);
    public virtual void Remove(object? obj);
    public virtual object? this[int index] { get; set; }
}
```

`ArrayList`被设计为操作对象，这些对象表示堆上分配的数据，因此以下代码能够编译并执行而不抛出错误可能看起来很奇怪：

```csharp
static void WorkWithArrayList()
{
    // 值类型在传递给需要对象的方法时会被自动装箱。
    ArrayList myInts = new ArrayList();
    myInts.Add(10);
    myInts.Add(20);
    myInts.Add(35);
}
```

尽管你直接将数值数据传递给需要对象的方法，但运行时会自动为你装箱基于栈的数据。稍后，如果你想使用类型索引器从`ArrayList`中检索项，你必须使用强制转换操作将堆分配的对象拆箱为栈分配的整数。请记住，`ArrayList`的索引器返回的是`System.Object`，而不是`System.Int32`。

```csharp
static void WorkWithArrayList()
{
    // 值类型在传递给需要对象的方法时会被自动装箱。
    ArrayList myInts = new ArrayList();
    myInts.Add(10);
    myInts.Add(20);
    myInts.Add(35);

    // 当对象被转换回基于栈的数据时，会发生拆箱。
    int i = (int)myInts[0];

    // 现在它被重新装箱，因为 WriteLine() 需要对象类型！
    Console.WriteLine("Value of your int: {0}", i);
}
```

## 第 10 章 ■ 集合与泛型

再次注意，在调用`ArrayList.Add()`之前，栈分配的`System.Int32`会被装箱。



`it`可以传入所需的`System.Object`。另请注意，当从`ArrayList`中通过强制转换操作检索`System.Object`时，它会被拆箱回`System.Int32`，然后当传递给`Console.WriteLine()`方法时，它会被再次装箱，因为该方法操作的是`System.Object`变量。

装箱和拆箱从程序员的角度来看很方便，但这种简化的堆栈/堆内存传输方式会带来性能问题（包括执行速度和代码大小）以及缺乏类型安全性的问题。要理解性能问题，请思考对一个简单整数进行装箱和拆箱时必须执行的以下步骤：

1. 必须在托管堆上分配一个新对象。
2. 基于栈的数据值必须传输到该内存位置。
3. 拆箱时，存储在基于堆的对象中的值必须传输回栈。
4. 堆上不再使用的对象将（最终）被垃圾回收。

尽管这个特定的`WorkWithArrayList()`方法不会在性能方面造成重大瓶颈，但如果一个`ArrayList`包含数千个你的程序经常操作的整数，你肯定会感受到影响。在理想情况下，你可以在容器中操作基于栈的数据而没有任何性能问题。理想情况下，如果你不必使用`try/catch`作用域从该容器中提取数据，那将非常好（这正是泛型让你实现的目标）。

## 类型安全性的问题

我在介绍拆箱操作时提到了类型安全性的问题。回想一下，你必须将数据拆箱为与装箱前声明的相同数据类型。然而，在无泛型的世界中，你还需要记住类型安全性的另一个方面：`System.Collections`中的大多数类通常可以容纳任何东西，因为它们的成员被设计为操作`System.Object`。例如，此方法构建了一个包含随机不相关数据的`ArrayList`：

```csharp
static void ArrayListOfRandomObjects()
{
    // The ArrayList can hold anything at all.
    ArrayList allMyObjects = new ArrayList();
    allMyObjects.Add(true);
    allMyObjects.Add(new OperatingSystem(PlatformID.MacOSX, new Version(10, 0)));
    allMyObjects.Add(66);
    allMyObjects.Add(3.14);
}
```

在某些情况下，你需要一个极其灵活的容器，可以容纳任何东西（如此处所示）。然而，大多数时候你希望有一个*类型安全*的容器，它只能操作特定类型的数据点。例如，你可能需要一个只能容纳数据库连接、位图或`IPointy`兼容对象的容器。

在泛型出现之前，解决类型安全性问题的唯一方法是手动创建一个自定义（强类型）集合类。假设你想创建一个只能包含`Person`类型对象的自定义集合。

**第 10 章 ■ 集合与泛型**

```csharp
namespace IssuesWithNonGenericCollections;

public class Person
{
    public int Age {get; set;}
    public string FirstName {get; set;}
    public string LastName {get; set;}
    public Person(){}
    public Person(string firstName, string lastName, int age)
    {
        Age = age;
        FirstName = firstName;
        LastName = lastName;
    }
    public override string ToString()
    {
        return $"Name: {FirstName} {LastName}, Age: {Age}";
    }
}
```

要构建一个只能容纳`Person`对象的集合，你可以在名为`PersonCollection`的类中定义一个`System.Collections.ArrayList`成员变量，并配置所有成员以操作强类型的`Person`对象，而不是`System.Object`类型。以下是一个简单示例（生产级自定义集合可以支持许多其他成员，并且可能扩展`System.Collections`或`System.Collections.Specialized`命名空间中的抽象基类）：

```csharp
using System.Collections;

namespace IssuesWithNonGenericCollections;

public class PersonCollection : IEnumerable
{
    private ArrayList arPeople = new ArrayList();

    // Cast for caller.
    public Person GetPerson(int pos) => (Person)arPeople[pos];
```


```csharp
// 仅插入 Person 对象。
public void AddPerson(Person p)
{
    arPeople.Add(p);
}

public void ClearPeople()
{
    arPeople.Clear();
}

public int Count => arPeople.Count;

// 支持 foreach 枚举。
IEnumerator IEnumerable.GetEnumerator() => arPeople.GetEnumerator();
```

#### 第 10 章：集合与泛型

请注意，`PersonCollection` 类实现了 `IEnumerable` 接口，从而支持对每个包含项进行类似 `foreach` 的迭代。同时，`GetPerson()` 和 `AddPerson()` 方法被设计为仅操作 `Person` 对象，而非位图、字符串、数据库连接或其他类型。定义这些类型后，由于 C# 编译器能够检测任何插入不兼容数据类型的尝试，因此可以确保类型安全。将 `Program.cs` 中的 `using` 语句更新为以下内容，并在当前代码末尾添加 `UsePersonCollection()` 方法：

```csharp
using System.Collections;
using IssuesWithNonGenericCollections;

// Program.cs 中的顶级语句
static void UsePersonCollection()
{
    Console.WriteLine("***** 自定义 Person 集合 *****\n");
    PersonCollection myPeople = new PersonCollection();
    myPeople.AddPerson(new Person("Homer", "Simpson", 40));
    myPeople.AddPerson(new Person("Marge", "Simpson", 38));
    myPeople.AddPerson(new Person("Lisa", "Simpson", 9));
    myPeople.AddPerson(new Person("Bart", "Simpson", 7));
    myPeople.AddPerson(new Person("Maggie", "Simpson", 2));

    // 这会导致编译时错误！
    // myPeople.AddPerson(new Car());

    foreach (Person p in myPeople)
    {
        Console.WriteLine(p);
    }
}
```

虽然自定义集合确实能保证类型安全，但这种方法要求你为每种要包含的独特数据类型创建一个（几乎相同的）自定义集合。因此，如果你需要一个仅能操作派生自 `Car` 基类的类的自定义集合，就必须构建一个高度相似的集合类。

```csharp
using System.Collections;

public class CarCollection : IEnumerable
{
    private ArrayList arCars = new ArrayList();

    // 为调用者进行强制转换。
    public Car GetCar(int pos) => (Car) arCars[pos];

    // 仅插入 Car 对象。
    public void AddCar(Car c)
    {
        arCars.Add(c);
    }

    public void ClearCars()
    {
        arCars.Clear();
    }

    public int Count => arCars.Count;

    // 支持 foreach 枚举。
    IEnumerator IEnumerable.GetEnumerator() => arCars.GetEnumerator();
}
```

然而，自定义集合类并不能解决装箱/拆箱的性能损失问题。即使你创建一个名为 `IntCollection` 的自定义集合，并设计其仅操作 `System.Int32` 项，你仍然需要分配某种类型的对象来保存数据（例如 `System.Array` 和 `ArrayList`）。

```csharp
using System.Collections;

public class IntCollection : IEnumerable
{
    private ArrayList arInts = new ArrayList();

    // 获取一个 int（执行拆箱！）。
    public int GetInt(int pos) => (int)arInts[pos];

    // 插入一个 int（执行装箱！）。
    public void AddInt(int i)
    {
        arInts.Add(i);
    }

    public void ClearInts()
    {
        arInts.Clear();
    }

    public int Count => arInts.Count;

    IEnumerator IEnumerable.GetEnumerator() => arInts.GetEnumerator();
}
```

无论你选择哪种类型来保存整数，使用非泛型容器都无法避免装箱问题。

## 初识泛型集合

使用泛型集合类时，你可以解决之前的所有问题，包括装箱/拆箱的性能损失和缺乏类型安全。此外，构建自定义（泛型）集合类的需求也变得非常罕见。你无需为包含人员、汽车和整数而构建独特的类，只需使用泛型集合类并指定类型即可。

考虑以下方法（添加到 `Program.cs` 底部），它使用泛型 `List<T>` 类（位于 `System.Collections.Generic` 命名空间中）以强类型方式包含各种类型的数据（暂时不必担心泛型语法的细节）：

```csharp
static void UseGenericList()
{
    Console.WriteLine("***** 泛型乐趣多 *****\n");

    // 这个 List<> 只能包含 Person 对象。
    List<Person> morePeople = new List<Person>();
    morePeople.Add(new Person ("Frank", "Black", 50));
    Console.WriteLine(morePeople[0]);

    // 这个 List<> 只能包含整数。
    List<int> moreInts = new List<int>();
    moreInts.Add(10);
    moreInts.Add(2);
    int sum = moreInts[0] + moreInts[1];

    // 编译时错误！不能将 Person 对象
    // 添加到 int 类型的列表中！
    // moreInts.Add(new Person());
}
```

第一个 `List<T>` 对象只能包含 `Person` 对象。因此，从容器中取出项时无需进行强制转换，这使得这种方法更加类型安全。第二个 `List<T>` 只能包含整数，且所有整数都分配在栈上；换句话说，不会出现非泛型 `ArrayList` 中隐藏的装箱或拆箱操作。以下是泛型容器相对于非泛型容器的一些优势：

- 泛型提供更好的性能，因为在存储值类型时不会产生装箱或拆箱的性能损失。
- 泛型是类型安全的，因为它们只能包含你指定的类型。
- 泛型大大减少了构建自定义集合类型的需求，因为你在创建泛型容器时指定了“类型”。

## 泛型类型参数的作用

你可以在 .NET Core 基类库中找到泛型类、接口、结构和委托，它们可能属于任何 .NET Core 命名空间。还要注意，泛型的用途远不止定义集合类。可以肯定的是，在本书的后续内容中，你会看到许多不同泛型用于各种目的。

> **注意：** 只有类、结构、接口和委托可以定义为泛型；枚举类型不能。

当你在 .NET Core 文档或 Visual Studio 对象浏览器中看到泛型项时，你会注意到一对尖括号，其中包含一个字母或其他标记。图 10-1 显示了 Visual Studio 对象浏览器中位于 `System.Collections.Generic` 命名空间内的多个泛型项，包括高亮显示的 `List<T>` 类。

![图 10-1](img/index-451_1.png)

**图 10-1.** 支持类型参数的泛型项

正式地说，这些标记被称为*类型参数*；但用更通俗的术语来说，你可以简单地称它们为*占位符*。你可以将符号 `<T>` 读作“of T”。因此，你可以将 `IEnumerable<T>` 读作“IEnumerable of T”，或者换句话说，“IEnumerable of type T”。

> **注意：** 类型参数（占位符）的名称无关紧要，由创建泛型项的开发者决定。然而，通常 `T` 用于表示类型，`TKey` 或 `K` 用于键，`TValue` 或 `V` 用于值。

当你创建泛型对象、实现泛型接口或调用泛型成员时，需要由你来为类型参数提供值。你将在本章及本书后续内容中看到许多示例。不过，为了铺垫，让我们先了解与泛型类型和成员交互的基础知识。

### 为泛型类/结构指定类型参数

创建泛型类或结构的实例时，需要在声明变量和调用构造函数时指定类型参数。正如在前面的代码示例中所见，`UseGenericList()` 定义了两个 `List<T>` 对象。

```csharp
// 这个 List<> 只能包含 Person 对象。
List<Person> morePeople = new List<Person>();

// 这个 List<> 只能包含整数。
List<int> moreInts = new List<int>();
```


你可以将上述代码片段中的第一行理解为“一个 `List<>` 的 `T`，其中 `T` 是 `Person` 类型”。或者更简单地说，可以理解为“一个 person 对象的列表”。一旦你为泛型项指定了类型参数，它就不能再更改（记住，泛型的关键在于类型安全）。当你为泛型类或结构指定类型参数时，所有占位符出现的位置都会被替换为你提供的值。

如果你使用 Visual Studio 对象浏览器查看泛型 `List<T>` 类的完整声明，你会看到占位符 `T` 贯穿于 `List<T>` 类型的整个定义中。以下是部分列表：

```
// List<T> 类的部分列表。
namespace System.Collections.Generic;
public class List<T> : IList<T>, IList, IReadOnlyList<T>
{
...
public void Add(T item);
public void AddRange(IEnumerable<T> collection);
public ReadOnlyCollection<T> AsReadOnly();
public int BinarySearch(T item);
public bool Contains(T item);
public void CopyTo(T[] array);
public int FindIndex(System.Predicate<T> match);
public T FindLast(System.Predicate<T> match);
public bool Remove(T item);
public int RemoveAll(System.Predicate<T> match);
public T[] ToArray();
public bool TrueForAll(System.Predicate<T> match);
public T this[int index] { get; set; }
}
```

当你创建一个指定了 `Person` 对象的 `List<T>` 时，就好像 `List<T>` 类型被定义成了下面这样：

```
namespace System.Collections.Generic;
public class List<Person>
: IList<Person>, IList, IReadOnlyList<Person>
{
...
public void Add(Person item);
public void AddRange(IEnumerable<Person> collection);
public ReadOnlyCollection<Person> AsReadOnly();
public int BinarySearch(Person item);
public bool Contains(Person item);
public void CopyTo(Person[] array);
public int FindIndex(System.Predicate<Person> match);
public Person FindLast(System.Predicate<Person> match);
public bool Remove(Person item);
public int RemoveAll(System.Predicate<Person> match);
public Person[] ToArray();
public bool TrueForAll(System.Predicate<Person> match);
public Person this[int index] { get; set; }
}
```

当然，当你创建一个泛型 `List<T>` 变量时，编译器并不会真的创建一个 `List<T>` 类的新实现。相反，它只会处理你实际调用的泛型类型的那些成员。

## 为泛型成员指定类型参数

非泛型类或结构支持泛型属性是完全可以的。在这种情况下，你需要在调用方法时指定占位符的值。例如，`System.Array` 支持几个泛型方法。具体来说，非泛型的静态 `Sort()` 方法现在有了一个名为 `Sort<T>()` 的泛型对应方法。请看下面的代码片段，其中 `T` 是 `int` 类型：

```
int[] myInts = { 10, 4, 2, 33, 93 };
// 为泛型 Sort<>() 方法指定占位符。
Array.Sort<int>(myInts);
foreach (int i in myInts)
{
Console.WriteLine(i);
}
```

## 为泛型接口指定类型参数

当你构建需要支持各种框架行为（例如克隆、排序和枚举）的类或结构时，实现泛型接口是很常见的。在第 8 章中，你了解了一些非泛型接口，例如 `IComparable`、`IEnumerable`、`IEnumerator` 和 `IComparer`。回想一下，非泛型的 `IComparable` 接口是这样定义的：

```
public interface IComparable
{
int CompareTo(object obj);
}
```

在第 8 章中，你还在你的 `Car` 类上实现了这个接口，以实现在标准数组中的排序。然而，由于参数是一个通用的 `System.Object`，所需的代码包含了几次运行时检查和强制转换操作。

```
public class Car : IComparable
{
...
// IComparable 实现。
int IComparable.CompareTo(object obj)
{
if (obj is Car temp)
```



#### 第 10 章：集合与泛型

```
{
    return this.CarID.CompareTo(temp.CarID);
}
throw new ArgumentException("Parameter is not a Car!");
```

现在假设你使用此接口的泛型版本。

```csharp
public interface IComparable<T>
{
    int CompareTo(T obj);
}
```

在这种情况下，你的实现代码将得到显著简化。

```csharp
public class Car : IComparable<Car>
{
    ...
    // IComparable<T> 实现。
    int IComparable<Car>.CompareTo(Car obj)
    {
        if (this.CarID > obj.CarID)
        {
            return 1;
        }
        if (this.CarID < obj.CarID)
        {
            return -1;
        }
        return 0;
    }
}
```

在这里，你无需检查传入参数是否为 `Car`，因为它*只能*是 `Car`！如果有人传入不兼容的数据类型，你将在编译时收到错误。现在你已经更好地掌握了如何与泛型项交互，以及类型参数（即占位符）的作用，接下来可以开始研究 `System.Collections.Generic` 命名空间中的类和接口了。

## `System.Collections.Generic` 命名空间

当你构建 .NET Core 应用程序并需要管理内存中的数据时，`System.Collections.Generic` 中的类很可能会满足你的需求。在本章开头，我简要提到了非泛型集合类所实现的一些核心非泛型接口。毫不意外的是，`System.Collections.Generic` 命名空间为其中许多接口定义了泛型替代版本。事实上，你会发现许多泛型接口扩展了其对应的非泛型接口。这看起来可能有些奇怪；然而，通过这种方式，实现类也将支持其非泛型同类中的遗留功能。例如，`IEnumerable<T>` 扩展了 `IEnumerable`。表 10-4 记录了在使用泛型集合类时你将遇到的核心泛型接口。

**表 10-4.** `System.Collections.Generic` 中的类所支持的关键接口

| `System.Collections.Generic` 接口 | 含义 |
| --- | --- |
| `ICollection<T>` | 为所有泛型集合类型定义通用特性（例如大小、枚举和线程安全）。 |
| `IComparer<T>` | 定义比较对象的方法。 |
| `IDictionary<TKey, TValue>` | 允许泛型集合对象使用键值对表示其内容。 |
| `IEnumerable<T>` / `IAsyncEnumerable<T>` | 返回给定对象的 `IEnumerator<T>` 接口。`IAsyncEnumerable`（C# 8.0 新增）将在第 15 章中介绍。 |
| `IEnumerator<T>` | 支持对泛型集合进行 `foreach` 风格的迭代。 |
| `IList<T>` | 提供在对象顺序列表中添加、删除和索引项的行为。 |
| `ISet<T>` | 为集合抽象提供基础接口。 |

`System.Collections.Generic` 命名空间还定义了多个实现上述许多关键接口的类。表 10-5 描述了该命名空间中一些常用的类、它们实现的接口以及基本功能。

**表 10-5.** `System.Collections.Generic` 中的类

| 泛型类 | 支持的关键接口 | 含义 |
| --- | --- | --- |
| `Dictionary<TKey, TValue>` | `ICollection<T>`, `IDictionary<TKey, TValue>`, `IEnumerable<T>` | 表示键和值的泛型集合。 |
| `LinkedList<T>` | `ICollection<T>`, `IEnumerable<T>` | 表示双向链表。 |
| `List<T>` | `ICollection<T>`, `IEnumerable<T>`, `IList<T>` | 可动态调整大小的顺序项列表。 |
| `Queue<T>` | `ICollection`（非笔误，这是非泛型集合接口）, `IEnumerable<T>` | 先进先出列表的泛型实现。 |
| `SortedDictionary<TKey, TValue>` | `ICollection<T>`, `IDictionary<TKey, TValue>`, `IEnumerable<T>` | 排序键值对集合的泛型实现。 |
| `SortedSet<T>` | `ICollection<T>`, `IEnumerable<T>`, `ISet<T>` | 表示按排序顺序维护且无重复对象的集合。 |
| `Stack<T>` | `ICollection`（非笔误，这是非泛型集合接口）, `IEnumerable<T>` | 后进先出列表的泛型实现。 |



