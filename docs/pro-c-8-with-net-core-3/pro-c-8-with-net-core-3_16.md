# 10. 集合与泛型

你使用 .NET Core 平台创建的任何应用程序都需要处理在内存中维护和操作一组数据点的问题。这些数据点可以来自各种位置，包括关系数据库、本地文本文件、XML 文档、Web 服务调用，或者可能是用户提供的输入。

当 .NET 平台首次发布时，程序员经常使用 `System.Collections` 命名空间中的类来存储和操作应用程序中使用的数据位。在 .NET 2.0 中，C# 编程语言得到了增强，支持了一项称为*泛型*的特性；随着这一变化，基类库中引入了一个新的命名空间：`System.Collections.Generic`。

本章将为你概述 .NET Core 基类库中的各种集合（泛型和非泛型）命名空间和类型。你将看到，泛型容器通常比其非泛型对应物更受青睐，因为它们通常提供更高的类型安全性和性能优势。在你学习了如何创建和操作框架中的泛型项之后，本章的其余部分将探讨如何构建你自己的泛型方法和泛型类型。在此过程中，你将了解*约束*（以及相应的 C# `where` 关键字）的作用，它允许你构建极其类型安全的类。

## 集合类的动机

你可以用来保存应用程序数据的最原始容器无疑是数组。正如你在第 4 章中所见，C# 数组允许你定义一组具有固定上限的相同类型的项（包括一个 `System.Object` 数组，它本质上表示任何类型数据的数组）。同样从第 4 章中回顾，所有 C# 数组变量都从 `System.Array` 类中获得了大量功能。快速回顾一下，考虑以下 `Main()` 方法，它创建了一个文本数据数组并以各种方式操作其内容：

```
static void Main(string[] args)
{
    // 创建一个字符串数据数组。
    string[] strArray = {"First", "Second", "Third" };
    // 使用 Length 属性显示数组中的项数。
    Console.WriteLine("This array has {0} items.", strArray.Length);
    Console.WriteLine();
    // 使用枚举器显示内容。
    foreach (string s in strArray)
    {
        Console.WriteLine("Array Entry: {0}", s);
    }
    Console.WriteLine();
    // 反转数组并再次打印。
    Array.Reverse(strArray);
    foreach (string s in strArray)
    {
        Console.WriteLine("Array Entry: {0}", s);
    }
    Console.ReadLine();
}
```

虽然基本数组可用于管理少量固定大小的数据，但在许多其他情况下，你需要更灵活的数据结构，例如动态增长和收缩的容器，或者只能保存满足特定条件的对象的容器（例如，仅从特定基类派生的对象或仅实现特定接口的对象）。当你使用简单数组时，请始终记住它们是以“固定大小”创建的。如果你创建一个包含三个项的数组，你只能得到三个项；因此，以下代码将导致运行时异常（确切地说是 `IndexOutOfRangeException`）：

```
static void Main(string[] args)
{
    // 创建一个字符串数据数组。
    string[] strArray = { "First", "Second", "Third" };
    // 尝试在末尾添加一个新项？？运行时错误！
    strArray[3] = "new item?";
    ...
}
```

注意

实际上可以使用泛型 `Resize()<T>` 方法来更改数组的大小。但是，这会导致将数据复制到一个新的数组对象中，并且可能效率低下。

为了帮助克服简单数组的限制，.NET Core 基类库提供了许多包含*集合类*的命名空间。与简单的 C# 数组不同，集合类被设计为在插入或移除项时动态调整自身大小。此外，许多集合类提供了更高的类型安全性，并且经过高度优化，能够以内存高效的方式处理包含的数据。当你阅读本章时，你会很快注意到集合类可以属于两大类之一：

- 非泛型集合（主要位于 `System.Collections` 命名空间中）
- 泛型集合（主要位于 `System.Collections.Generic` 命名空间中）

非泛型集合通常设计为操作 `System.Object` 类型，因此是松散类型的容器（然而，一些非泛型集合仅操作特定类型的数据，例如 `string` 对象）。相比之下，泛型集合的类型安全性要高得多，因为你必须在创建时指定它们包含的“类型类型”。正如你将看到的，任何泛型项的显著标志是带有尖括号的“类型参数”（例如 `List<T>`）。你将在本章稍后部分详细研究泛型（包括它们提供的许多好处）。现在，让我们检查一下 `System.Collections` 和 `System.Collections.Specialized` 命名空间中的一些关键非泛型集合类型。



### `System.Collections` 命名空间

当 .NET 平台首次发布时，程序员经常使用 `System.Collections` 命名空间中的非泛型集合类，该命名空间包含一组用于管理和组织大量内存数据的类。表 10-1 记录了该命名空间下一些较常用的集合类及其实现的核心接口。

**表 10-1.** `System.Collections` 的有用类型

| `System.Collections` 类 | 含义 | 实现的关键接口 |
| --- | --- | --- |
| `ArrayList` | 表示一个按顺序排列的动态大小对象集合 | `IList`, `ICollection`, `IEnumerable`, 和 `ICloneable` |
| `BitArray` | 管理一个紧凑的位值数组，这些位值表示为布尔值，其中 true 表示该位为开 (1)，false 表示该位为关 (0) | `ICollection`, `IEnumerable`, 和 `ICloneable` |
| `Hashtable` | 表示一组基于键的哈希码组织的键/值对集合 | `IDictionary`, `ICollection`, `IEnumerable`, 和 `ICloneable` |
| `Queue` | 表示一个标准的先进先出 (FIFO) 对象集合 | `ICollection`, `IEnumerable`, 和 `ICloneable` |
| `SortedList` | 表示一组按键排序并可通过键或索引访问的键/值对集合 | `IDictionary`, `ICollection`, `IEnumerable`, 和 `ICloneable` |
| `Stack` | 一个后进先出 (LIFO) 的栈，提供 push 和 pop（以及 peek）功能 | `ICollection`, `IEnumerable`, 和 `ICloneable` |

这些集合类实现的接口为了解其整体功能提供了巨大帮助。表 10-2 记录了这些关键接口的整体性质，其中一些接口您在第 8 章中已经亲手使用过。

**表 10-2.** `System.Collections` 类支持的关键接口

| `System.Collections` 接口 | 含义 |
| --- | --- |
| `ICollection` | 为所有非泛型集合类型定义通用特性（例如，大小、枚举和线程安全） |
| `ICloneable` | 允许实现对象向调用者返回自身的副本 |
| `IDictionary` | 允许非泛型集合对象使用键/值对表示其内容 |
| `IEnumerable` | 返回一个实现 `IEnumerator` 接口的对象（参见下一个表项） |
| `IEnumerator` | 支持对集合项进行 `foreach` 风格的迭代 |
| `IList` | 提供在对象的顺序列表中添加、移除和索引项的行为 |

#### 一个说明性示例：使用 `ArrayList`

根据您的经验，您可能已经有一些使用（或实现）某些经典数据结构（如栈、队列和列表）的第一手经验。如果不是这样，我将在本章稍后介绍它们的泛型对应物时，提供更多关于它们差异的详细信息。在此之前，这里有一个使用 `ArrayList` 对象的 `Main()` 方法：

```
// 必须导入 System.Collections 才能访问 ArrayList。
static void Main(string[] args)
{
ArrayList strArray = new ArrayList();
strArray.AddRange(new string[] { "First", "Second", "Third" });
// 显示 ArrayList 中的项数。
Console.WriteLine("此集合有 {0} 项。", strArray.Count);
Console.WriteLine();
// 添加新项并显示当前计数。
strArray.Add("Fourth!");
Console.WriteLine("此集合有 {0} 项。", strArray.Count);
// 显示内容。
foreach (string s in strArray)
{
Console.WriteLine("条目: {0}", s);
}
Console.WriteLine();
}
```

请注意，您可以动态添加（或移除）项，并且容器会自动相应地调整自身大小。

正如您所料，除了 `Count` 属性以及 `AddRange()` 和 `Add()` 方法之外，`ArrayList` 类还有许多有用的成员，因此请务必查阅 .NET Core 文档以获取完整详细信息。与此相关的是，`System.Collections` 中的其他类（`Stack`、`Queue` 等）在 .NET Core 帮助系统中也有完整的文档说明。

然而，需要指出的是，您的大部分 .NET Core 项目很可能*不会*使用 `System.Collections` 命名空间中的集合类！可以肯定地说，如今更常见的是使用 `System.Collections.Generic` 命名空间中的泛型对应类。鉴于此，我将不再评论（或提供代码示例）`System.Collections` 中剩余的非泛型类。

### `System.Collections.Specialized` 命名空间概览

`System.Collections` 并不是唯一包含非泛型集合类的 .NET Core 命名空间。`System.Collections.Specialized` 命名空间定义了许多（请原谅这种重复）专门的集合类型。表 10-3 记录了这个以集合为中心的特定命名空间中一些更有用的类型，所有这些类型都是非泛型的。

**表 10-3.** `System.Collections.Specialized` 的有用类

| `System.Collections.Specialized` 类型 | 含义 |
| --- | --- |
| `HybridDictionary` | 当集合较小时，此类使用 `ListDictionary` 实现 `IDictionary`；当集合变大时，则切换到 `Hashtable`。 |
| `ListDictionary` | 当您需要管理少量（十个左右）可能随时间变化的项时，此类非常有用。此类使用单向链表来维护其数据。 |
| `StringCollection` | 此类提供了一种管理大量字符串数据集合的最佳方式。 |
| `BitVector32` | 此类提供了一个简单的结构，用于在 32 位内存中存储布尔值和小整数。 |

除了这些具体的类类型之外，此命名空间还包含许多额外的接口和抽象基类，您可以将它们用作创建自定义集合类的起点。虽然这些“专门的”类型在某些情况下可能正是您的项目所需要的，但我在此不再评论它们的用法。同样，在许多情况下，您可能会发现 `System.Collections.Generic` 命名空间提供了具有类似功能和额外好处的类。

**注意**

.NET Core 基类库中还有另外两个以集合为中心的命名空间（`System.Collections.ObjectModel` 和 `System.Collections.Concurrent`）。在您熟悉了泛型主题之后，将在本章稍后部分研究前一个命名空间。`System.Collections.Concurrent` 提供了非常适合多线程环境的集合类（有关多线程的信息，请参见第 15 章）。



## 非泛型集合的问题

尽管多年来确实有许多成功的 .NET 和 .NET Core 应用程序是使用这些非泛型集合类（和接口）构建的，但历史表明，使用这些类型可能会导致一些问题。

第一个问题是，使用 `System.Collections` 和 `System.Collections.Specialized` 类可能会导致性能较差的代码，尤其是在处理数值数据（例如值类型）时。稍后你将看到，当你将结构体存储到任何原型设计为操作 `System.Object` 的非泛型集合类中时，CoreCLR 必须执行大量内存传输操作，这会降低运行时执行速度。

第二个问题是，大多数非泛型集合类都不是类型安全的，因为（再次强调）它们被设计为操作 `System.Object`，因此它们可以包含任何内容。如果开发者需要创建一个高度类型安全的集合（例如，一个只能包含实现特定接口的对象的容器），唯一真正的选择是手动创建一个新的集合类。这样做虽然不算太费力，但确实有点繁琐。

在了解如何在程序中使用泛型之前，更仔细地审视非泛型集合类的问题会对你有所帮助；这将帮助你更好地理解泛型最初旨在解决的问题。如果你想跟着操作，请创建一个名为 `IssuesWithNonGenericCollections` 的新控制台应用程序项目。接下来，确保在 C# 代码文件的顶部导入 `System.Collections` 命名空间。

```
using System.Collections;
```

### 性能问题

你可能还记得第 4 章的内容，.NET Core 平台支持两大类数据：值类型和引用类型。鉴于 .NET Core 定义了这两大类类型，你有时可能需要将一种类型的变量表示为另一种类型的变量。为此，C# 提供了一种简单的机制，称为*装箱*，用于将值类型的数据存储在引用变量中。假设你在一个名为 `SimpleBoxUnboxOperation` 的方法中创建了一个 `int` 类型的局部变量。如果在应用程序运行过程中，你想将这个值类型表示为引用类型，你需要对值进行*装箱*，如下所示：

```
static void SimpleBoxUnboxOperation()
{
    // 创建一个值类型 (int) 变量。
    int myInt = 25;
    // 将 int 装箱到 object 引用中。
    object boxedInt = myInt;
}
```

装箱可以正式定义为将值类型显式赋值给 `System.Object` 变量的过程。当你对值进行装箱时，CoreCLR 会在堆上分配一个新对象，并将值类型的值（本例中为 `25`）复制到该实例中。返回给你的是对新分配的基于堆的对象的引用。

通过*拆箱*也可以进行相反的操作。拆箱是将对象引用中保存的值转换回栈上对应的值类型的过程。从语法上讲，拆箱操作看起来像普通的强制转换操作。然而，其语义却大不相同。CoreCLR 首先验证接收的数据类型是否与装箱的类型一致，如果一致，则将值复制回一个基于栈的局部变量。例如，鉴于 `boxedInt` 的底层类型确实是 `int`，以下拆箱操作会成功执行：

```
static void SimpleBoxUnboxOperation()
{
    // 创建一个值类型 (int) 变量。
    int myInt = 25;
    // 将 int 装箱到 object 引用中。
    object boxedInt = myInt;
    // 将引用拆箱回对应的 int。
    int unboxedInt = (int)boxedInt;
}
```

当 C# 编译器遇到装箱/拆箱语法时，它会发出包含 `box`/`unbox` 操作码的 CIL 代码。如果你使用 `ildasm.exe` 检查编译后的程序集，你会发现以下内容：

```
.method private hidebysig static
void  SimpleBoxUnboxOperation() cil managed
{
    .maxstack  1
    .locals init (int32 V_0, object V_1, int32 V_2)
    IL_0000:  nop
    IL_0001:  ldc.i4.s 25
    IL_0003:  stloc.0
    IL_0004:  ldloc.0
    IL_0005:  box [System.Runtime]System.Int32
    IL_000a:  stloc.1
    IL_000b:  ldloc.1
    IL_000c:  unbox.any [System.Runtime]System.Int32
    IL_0011:  stloc.2
    IL_0012:  ret
} // end of method Program::SimpleBoxUnboxOperation
```

请记住，与执行典型的强制转换不同，你*必须*将数据拆箱为适当的数据类型。如果你尝试将数据拆箱为不正确的数据类型，则会抛出 `InvalidCastException` 异常。为了完全安全，你应该将每个拆箱操作包装在 `try`/`catch` 逻辑中；然而，对每个拆箱操作都这样做会非常繁琐。考虑以下代码更新，它会抛出一个错误，因为你试图将装箱的 `int` 拆箱为 `long`：

```
static void SimpleBoxUnboxOperation()
{
    // 创建一个值类型 (int) 变量。
    int myInt = 25;
    // 将 int 装箱到 object 引用中。
    object boxedInt = myInt;
    // 拆箱为错误的数据类型以触发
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



## 装箱与拆箱

乍看之下，装箱/拆箱似乎是一种相当平淡无奇的语言特性，学术意义大于实用价值。毕竟，你很少需要像下面这样将局部值类型存储在局部 `object` 变量中。然而，事实证明装箱/拆箱过程非常有用，因为它让你可以假设所有内容都能被视为 `System.Object`，而 CoreCLR 会替你处理与内存相关的细节。

让我们看看这些技术的一个实际应用。我们来研究一下 `System.Collections.ArrayList` 类，并用它来保存一批数值型（栈分配）数据。`ArrayList` 类的相关成员如下所列。请注意，它们的原型都是针对 `System.Object` 数据进行操作的。现在考虑一下 `Add()`、`Insert()` 和 `Remove()` 方法，以及类的索引器。

```
public class ArrayList : IList, ICloneable
{
...
public virtual int Add(object? value);
public virtual void Insert(int index, object? value);
public virtual void Remove(object? obj);
public virtual object? this[int index] {get; set; }
}
```

`ArrayList` 被设计为对 `object`（代表堆上分配的数据）进行操作，因此以下代码能够编译并执行而不抛出错误，似乎有些奇怪：

```
static void WorkWithArrayList()
{
// 值类型在传递给需要 object 参数的方法时会被自动装箱。
ArrayList myInts = new ArrayList();
myInts.Add(10);
myInts.Add(20);
myInts.Add(35);
}
```

尽管你直接将数值数据传递给了需要 `object` 参数的方法，但运行时会自动替你完成基于栈的数据的装箱。之后，如果你想使用类型索引器从 `ArrayList` 中检索一个项，你必须通过强制转换操作将堆上分配的对象拆箱为栈上分配的整数。请记住，`ArrayList` 的索引器返回的是 `System.Object`，而不是 `System.Int32`。

```
static void WorkWithArrayList()
{
// 值类型在传递给需要 object 参数的成员时会被自动装箱。
ArrayList myInts = new ArrayList();
myInts.Add(10);
myInts.Add(20);
myInts.Add(35);
// 当对象被转换回基于栈的数据时，会发生拆箱。
int i = (int)myInts[0];
// 现在它又被重新装箱了，因为 WriteLine() 需要 object 类型！
Console.WriteLine("Value of your int: {0}", i);
}
```

再次注意，栈上分配的 `System.Int32` 在调用 `ArrayList.Add()` 之前被装箱，以便能够作为所需的 `System.Object` 传入。还要注意，`System.Object` 在通过强制转换操作从 `ArrayList` 中检索出来后，被拆箱回 `System.Int32`，然后当它被传递给 `Console.WriteLine()` 方法时，又*再次*被装箱，因为该方法操作的是 `System.Object` 变量。

从程序员的角度来看，装箱和拆箱很方便，但这种简化的栈/堆内存传输方式带来了性能问题（包括执行速度和代码大小）以及缺乏类型安全性的弊端。为了理解性能问题，请思考一下对一个简单的整数进行装箱和拆箱必须经历的步骤：

1. 必须在托管堆上分配一个新对象。
2. 基于栈的数据的值必须传输到该内存位置。
3. 拆箱时，存储在堆上对象中的值必须传输回栈。
4. 现在堆上不再使用的对象将（最终）被垃圾回收。

尽管这个特定的 `WorkWithArrayList()` 方法不会在性能方面造成重大瓶颈，但如果一个 `ArrayList` 包含数千个你的程序经常操作的整数，你肯定能感受到影响。在理想情况下，你可以在容器中操作基于栈的数据而没有任何性能问题。理想情况下，如果你不必费心使用 `try`/`catch` 作用域从这个容器中提取数据，那就太好了（这正是泛型让你实现的目标）。

### 类型安全性的问题

我在介绍拆箱操作时提到了类型安全性的问题。回想一下，你必须将数据拆箱为装箱前声明的相同数据类型。然而，在非泛型的世界中，还有另一个你必须牢记的类型安全性方面的问题：`System.Collections` 中的大多数类通常可以容纳任何东西，因为它们的成员原型都是针对 `System.Object` 进行操作的。例如，这个方法构建了一个包含随机不相关数据位的 `ArrayList`：

```
static void ArrayListOfRandomObjects()
{
// ArrayList 可以容纳任何东西。
ArrayList allMyObjects = new ArrayList();
allMyObjects.Add(true);
allMyObjects.Add(new OperatingSystem(PlatformID.MacOSX, new Version(10, 0)));
allMyObjects.Add(66);
allMyObjects.Add(3.14);
}
```

在某些情况下，你需要一个极其灵活的容器，可以容纳任何东西（如此处所示）。然而，大多数时候，你需要一个*类型安全*的容器，它只能操作特定类型的数据点。例如，你可能需要一个只能容纳数据库连接、位图或 `IPointy` 兼容对象的容器。

在泛型出现之前，解决这个类型安全性问题的唯一方法是手动创建一个自定义的（强类型）集合类。假设你想创建一个只能包含 `Person` 类型对象的自定义集合。

```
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

要构建一个只能容纳 `Person` 对象的集合，你可以在一个名为 `PersonCollection` 的类中定义一个 `System.Collections.ArrayList` 成员变量，并配置所有成员以操作强类型的 `Person` 对象，而不是 `System.Object` 类型。这里有一个简单的例子（生产级的自定义集合可以支持许多额外的成员，并且可能扩展来自 `System.Collections` 或 `System.Collections.Specialized` 命名空间的抽象基类）：

```
public class PersonCollection : IEnumerable
{
private ArrayList arPeople = new ArrayList();
// 为调用者进行强制转换。
public Person GetPerson(int pos) => (Person)arPeople[pos];
// 只插入 Person 对象。
public void AddPerson(Person p)
{ arPeople.Add(p); }
public void ClearPeople()
{ arPeople.Clear(); }
public int Count => arPeople.Count;
// 支持 foreach 枚举。
IEnumerator IEnumerable.GetEnumerator() => arPeople.GetEnumerator();
}
```

请注意，`PersonCollection` 类实现了 `IEnumerable` 接口，这允许对每个包含的项进行类似 `foreach` 的迭代。还要注意，你的 `GetPerson()` 和 `AddPerson()` 方法的原型被设计为只操作 `Person` 对象，而不是位图、字符串、数据库连接或其他项。定义了这些类型后，你现在就确保了类型安全性，因为 C# 编译器将能够检测到任何尝试插入不兼容数据类型的操作。

```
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
Console.WriteLine(p);
}
```



虽然自定义集合确实能保证类型安全，但这种方法会让你陷入一种困境：必须为每种想要包含的独特数据类型创建一个（几乎完全相同的）自定义集合。因此，如果你需要一个只能操作从 `Car` 基类派生的类的自定义集合，你就需要构建一个高度相似的集合类。

```
public class CarCollection : IEnumerable
{
private ArrayList arCars = new ArrayList();
// 为调用者进行强制类型转换。
public Car GetCar(int pos) => (Car) arCars[pos];
// 仅插入 Car 对象。
public void AddCar(Car c)
{ arCars.Add(c); }
public void ClearCars()
{ arCars.Clear(); }
public int Count => arCars.Count;
// 支持 foreach 枚举。
IEnumerator IEnumerable.GetEnumerator() => arCars.GetEnumerator();
}
```

然而，自定义集合类并不能解决装箱/拆箱的性能损失问题。即使你创建了一个名为 `IntCollection` 的自定义集合，并设计它只操作 `System.Int32` 类型的元素，你仍然需要分配某种类型的对象来保存数据（例如 `System.Array` 和 `ArrayList`）。

```
public class IntCollection : IEnumerable
{
private ArrayList arInts = new ArrayList();
// 获取一个 int（执行拆箱！）。
public int GetInt(int pos) => (int)arInts[pos];
// 插入一个 int（执行装箱！）。
public void AddInt(int i)
{ arInts.Add(i); }
public void ClearInts()
{ arInts.Clear(); }
public int Count => arInts.Count;
IEnumerator IEnumerable.GetEnumerator() => arInts.GetEnumerator();
}
```

无论你选择哪种类型来保存整数，使用非泛型容器都无法避免装箱问题。

## 初识泛型集合

当你使用泛型集合类时，就能纠正之前的所有问题，包括装箱/拆箱的性能损失和缺乏类型安全。此外，构建自定义（泛型）集合类的需求也变得非常罕见。你无需构建能够包含人、汽车和整数的独特类，而是可以使用一个泛型集合类，并指定其类型。

考虑以下方法，它使用泛型 `List<T>` 类（位于 `System.Collections.Generic` 命名空间中）以强类型方式包含各种类型的数据（暂时不必纠结泛型语法的细节）：

```
using System.Collections.Generic;
...
static void UseGenericList()
{
Console.WriteLine("***** 泛型乐趣无穷 *****\n");
// 这个 List 只能包含 Person 对象。
List<Person> morePeople = new List<Person>();
morePeople.Add(new Person ("Frank", "Black", 50));
Console.WriteLine(morePeople[0]);
// 这个 List 只能包含整数。
List<int> moreInts = new List<int>();
moreInts.Add(10);
moreInts.Add(2);
int sum = moreInts[0] + moreInts[1];
// 编译时错误！不能将 Person 对象添加到 int 类型的列表中！
// moreInts.Add(new Person());
}
```

第一个 `List<T>` 对象只能包含 `Person` 对象。因此，从容器中取出元素时无需进行强制类型转换，这使得这种方法类型更安全。第二个 `List<T>` 只能包含整数，且所有整数都分配在栈上；换句话说，不会像非泛型 `ArrayList` 那样存在隐藏的装箱或拆箱操作。以下是泛型容器相对于非泛型容器的一些优点：

*   泛型提供更好的性能，因为在存储值类型时不会产生装箱或拆箱的性能损失。
*   泛型是类型安全的，因为它们只能包含你指定的类型。
*   泛型大大减少了构建自定义集合类型的需求，因为你在创建泛型容器时指定了“类型”。

### 泛型类型参数的作用

你可以在 .NET Core 基类库中找到泛型类、接口、结构和委托，它们可能属于任何 .NET Core 命名空间。还要注意，泛型的用途远不止定义集合类。可以肯定的是，在本书的后续章节中，你会看到许多不同泛型因各种原因而被使用。

> **注意**  
> 只有类、结构、接口和委托可以定义为泛型；枚举类型不可以。

当你在 .NET Core 文档或 Visual Studio 对象浏览器中看到泛型项时，你会注意到一对尖括号，中间夹着一个字母或其他标记。图 10-1 显示了 Visual Studio 对象浏览器中位于 `System.Collections.Generic` 命名空间内的多个泛型项，其中高亮显示的是 `List<T>` 类。

![../images/340876_9_En_10_Chapter/340876_9_En_10_Fig1_HTML.jpg](img/340876_9_En_10_Fig1_HTML.jpg)

**图 10-1.** 支持类型参数的泛型项

正式地说，这些标记被称为*类型参数*；不过，用更通俗的术语来说，你可以直接称它们为*占位符*。你可以将符号 `<T>` 读作“T 的”。因此，你可以将 `IEnumerable<T>` 读作“`IEnumerable` of T”，或者换句话说，“`IEnumerable` of type T”。

> **注意**  
> 类型参数（占位符）的名称无关紧要，这取决于创建泛型项的开发者。不过，通常 `T` 用于表示类型，`TKey` 或 `K` 用于表示键，`TValue` 或 `V` 用于表示值。

当你创建泛型对象、实现泛型接口或调用泛型成员时，需要由你来为类型参数提供一个值。你将在本章及本书后续内容中看到许多示例。不过，为了铺垫，让我们先了解与泛型类型和成员交互的基础知识。



#### 为泛型类/结构指定类型参数

创建泛型类或结构的实例时，需要在声明变量和调用构造函数时指定类型参数。如前面的代码示例所示，`UseGenericList()` 定义了两个 `List<T>` 对象。

```
// 此 List 只能容纳 Person 对象。
List<Person> morePeople = new List<Person>();
// 此 List 只能容纳整数。
List<int> moreInts = new List<int>();
```

你可以将上述代码片段的第一行理解为“一个 `List<>` of `T`，其中 `T` 是 `Person` 类型”。或者更简单地说，可以理解为“一个人员对象列表”。一旦为泛型项指定了类型参数，该参数便无法更改（请记住，泛型关乎类型安全）。当你为泛型类或结构指定类型参数时，所有占位符出现的位置都将被替换为你提供的值。

如果你使用 Visual Studio 对象浏览器查看泛型 `List<T>` 类的完整声明，你会看到占位符 `T` 在整个 `List<T>` 类型的定义中都有使用。以下是部分列表（请注意**粗体**项）：

```
// List 类的部分列表。
namespace System.Collections.Generic
{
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
}
```

当你创建一个指定了 `Person` 对象的 `List<T>` 时，就好像 `List<T>` 类型被定义如下：

```
namespace System.Collections.Generic
{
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
}
```

当然，当你创建一个泛型 `List<T>` 变量时，编译器并不会真的创建一个 `List<T>` 类的新实现。相反，它只会处理你实际调用的泛型类型的成员。

#### 为泛型成员指定类型参数

非泛型类或结构支持泛型属性是完全可以的。在这种情况下，你还需要在调用方法时指定占位符的值。例如，`System.Array` 支持多个泛型方法。具体来说，非泛型的静态 `Sort()` 方法现在有一个名为 `Sort<T>()` 的泛型对应方法。考虑以下代码片段，其中 `T` 是 `int` 类型：

```
int[] myInts = { 10, 4, 2, 33, 93 };
// 为泛型 Sort() 方法指定占位符。
Array.Sort<int>(myInts);
foreach (int i in myInts)
{
Console.WriteLine(i);
}
```

#### 为泛型接口指定类型参数

当你构建需要支持各种框架行为（例如克隆、排序和枚举）的类或结构时，通常需要实现泛型接口。在第 8 章中，你了解了许多非泛型接口，例如 `IComparable`、`IEnumerable`、`IEnumerator` 和 `IComparer`。回想一下，非泛型 `IComparable` 接口是这样定义的：

```
public interface IComparable
{
int CompareTo(object obj);
}
```

在第 8 章中，你还在 `Car` 类上实现了此接口，以支持在标准数组中进行排序。但是，由于参数是通用的 `System.Object`，因此代码需要多次运行时检查和强制转换操作。

```
public class Car : IComparable
{
...
// IComparable 实现。
int IComparable.CompareTo(object obj)
{
if (obj is Car temp)
{
return this.CarID.CompareTo(temp.CarID);
}
throw new ArgumentException("参数不是 Car 类型！");
}
}
```

现在假设你使用此接口的泛型对应版本。

```
public interface IComparable<T>
{
int CompareTo(T obj);
}
```

在这种情况下，你的实现代码将大大简化。

```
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

在这里，你无需检查传入的参数是否为 `Car` 类型，因为它*只能*是 `Car` 类型！如果有人传入不兼容的数据类型，你将收到编译时错误。现在你已经更好地掌握了如何与泛型项交互，以及类型参数（又称占位符）的作用，接下来就可以准备研究 `System.Collections.Generic` 命名空间中的类和接口了。



## System.Collections.Generic 命名空间

在构建 .NET Core 应用程序并需要管理内存中的数据时，`System.Collections.Generic` 中的类很可能会满足你的需求。在本章开头，我简要提到了非泛型集合类所实现的一些核心非泛型接口。毫不意外的是，`System.Collections.Generic` 命名空间为其中许多接口定义了泛型替代版本。

事实上，你会发现许多泛型接口扩展了它们的非泛型对应接口。这看起来可能有些奇怪；然而，通过这样做，实现类也将支持其非泛型同类中的传统功能。例如，`IEnumerable<T>` 扩展了 `IEnumerable`。表 10-4 记录了在使用泛型集合类时会遇到的核心泛型接口。

**表 10-4.** `System.Collections.Generic` 类支持的关键接口

| System.Collections.Generic 接口 | 含义 |
| --- | --- |
| `ICollection<T>` | 为所有泛型集合类型定义通用特性（例如，大小、枚举和线程安全）。 |
| `IComparer<T>` | 定义比较对象的方法。 |
| `IDictionary<TKey, TValue>` | 允许泛型集合对象使用键值对表示其内容。 |
| `IEnumerable<T>/IAsyncEnumerable<T>` | 返回给定对象的 `IEnumerator<T>` 接口。`IAsyncEnumerable`（C# 8.0 中的新特性）将在第 15 章中介绍。 |
| `IEnumerator<T>` | 支持对泛型集合进行 `foreach` 风格的迭代。 |
| `IList<T>` | 提供在对象顺序列表中添加、移除和索引项的行为。 |
| `ISet<T>` | 为集合的抽象提供基础接口。 |

`System.Collections.Generic` 命名空间还定义了多个实现这些关键接口的类。表 10-5 描述了该命名空间的一些常用类、它们实现的接口以及基本功能。

**表 10-5.** `System.Collections.Generic` 的类

| 泛型类 | 支持的关键接口 | 含义 |
| --- | --- | --- |
| `Dictionary<TKey, TValue>` | `ICollection<T>`, `IDictionary<TKey, TValue>`, `IEnumerable<T>` | 表示键和值的泛型集合。 |
| `LinkedList<T>` | `ICollection<T>`, `IEnumerable<T>` | 表示双向链表。 |
| `List<T>` | `ICollection<T>`, `IEnumerable<T>`, `IList<T>` | 可动态调整大小的顺序项列表。 |
| `Queue<T>` | `ICollection`（不是笔误！这是非泛型集合接口）, `IEnumerable<T>` | 先进先出列表的泛型实现。 |
| `SortedDictionary<TKey, TValue>` | `ICollection<T>`, `IDictionary<TKey, TValue>`, `IEnumerable<T>` | 排序键值对集合的泛型实现。 |
| `SortedSet<T>` | `ICollection<T>`, `IEnumerable<T>`, `ISet<T>` | 表示按排序顺序维护且无重复的对象集合。 |
| `Stack<T>` | `ICollection`（不是笔误！这是非泛型集合接口）, `IEnumerable<T>` | 后进先出列表的泛型实现。 |

`System.Collections.Generic` 命名空间还定义了许多与特定容器配合使用的辅助类和结构。例如，`LinkedListNode<T>` 类型表示泛型 `LinkedList<T>` 中的一个节点，当尝试使用不存在的键从容器中获取项时会引发 `KeyNotFoundException` 异常，等等。请务必查阅 .NET Core 文档以了解 `System.Collections.Generic` 命名空间的完整详细信息。

无论如何，你的下一个任务是学习如何使用其中一些泛型集合类。不过，在此之前，请允许我介绍一个 C# 语言特性（首次引入于 .NET 3.5），它简化了用数据填充泛型（和非泛型）集合容器的方式。

### 理解集合初始化语法

在第 4 章中，你学习了*对象初始化语法*，它允许你在构造新变量时设置其属性。与此密切相关的是*集合初始化语法*。这个 C# 语言特性使得你可以使用类似于填充基本数组的语法来填充许多容器（例如 `ArrayList` 或 `List<T>`）。创建一个名为 `FunWithCollectionInitialization` 的新 .NET Core 控制台应用程序。

**注意：** 你只能对支持 `Add()` 方法的类应用集合初始化语法，该方法由 `ICollection<T>`/`ICollection` 接口正式定义。

考虑以下示例：

```
// 初始化一个标准数组。
int[] myArrayOfInts = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

// 初始化一个 int 类型的泛型 List。
List<int> myGenericList = new List<int> { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

// 用数值数据初始化一个 ArrayList。
ArrayList myList = new ArrayList { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
```

如果你的容器管理的是类或结构的集合，你可以将对象初始化语法与集合初始化语法结合使用，以生成功能性的代码。你可能还记得第 5 章中的 `Point` 类，它定义了两个名为 `X` 和 `Y` 的属性。如果你想构建一个 `Point` 对象的泛型 `List<T>`，可以编写以下代码：

```
List<Point> myListOfPoints = new List<Point>
{
    new Point { X = 2, Y = 2 },
    new Point { X = 3, Y = 3 },
    new Point { X = 4, Y = 4 }
};

foreach (var pt in myListOfPoints)
{
    Console.WriteLine(pt);
}
```

同样，这种语法的好处是为你节省了大量的按键操作。虽然如果你不注意格式，嵌套的花括号可能会变得难以阅读，但想象一下，如果没有集合初始化语法，填充以下 `Rectangle` 的 `List<T>` 需要多少代码。

```
List<Rectangle> myListOfRects = new List<Rectangle>
{
    new Rectangle {
        Height = 90, Width = 90,
        Location = new Point { X = 10, Y = 10 }
    },
    new Rectangle {
        Height = 50, Width = 50,
        Location = new Point { X = 2, Y = 2 }
    },
};

foreach (var r in myListOfRects)
{
    Console.WriteLine(r);
}
```



### 使用 `List<T>` 类

创建一个名为 `FunWithGenericCollections` 的新控制台应用程序项目。为 `System.Collections.Generic` 命名空间添加一条 `using` 语句：

```
using System.Collections.Generic;
```

你将研究的第一个泛型类是 `List<T>`，在本章中你已经见过它一两次了。`List<T>` 类很可能是你在 `System.Collections.Generic` 命名空间中最常用的类型，因为它允许你动态调整容器内容的大小。为了说明该类型的基本用法，请思考 `Program` 类中的以下方法，该方法利用 `List<T>` 来操作本章前面展示的一组 `Person` 对象；你可能还记得，这些 `Person` 对象定义了三个属性（`Age`、`FirstName` 和 `LastName`）以及一个自定义的 `ToString()` 实现：

```
static void UseGenericList()
{
    // 使用集合/对象初始化语法创建一个 Person 对象列表。
    List people = new List()
    {
        new Person {FirstName= "Homer", LastName="Simpson", Age=47},
        new Person {FirstName= "Marge", LastName="Simpson", Age=45},
        new Person {FirstName= "Lisa", LastName="Simpson", Age=9},
        new Person {FirstName= "Bart", LastName="Simpson", Age=8}
    };
    // 打印列表中的项目数量。
    Console.WriteLine("Items in list: {0}", people.Count);
    // 遍历列表。
    foreach (Person p in people)
    {
        Console.WriteLine(p);
    }
    // 插入一个新的人。
    Console.WriteLine("\n->Inserting new person.");
    people.Insert(2, new Person { FirstName = "Maggie", LastName = "Simpson", Age = 2 });
    Console.WriteLine("Items in list: {0}", people.Count);
    // 将数据复制到一个新数组中。
    Person[] arrayOfPeople = people.ToArray();
    foreach (Person p in arrayOfPeople)
    {
        Console.WriteLine("First Names: {0}", p.FirstName);
    }
}
```

在这里，你使用集合初始化语法将对象填充到 `List<T>` 中，这是调用 `Add()` *多次*的简写形式。在打印出集合中的项目数量（并遍历每个项目）之后，你调用了 `Insert()`。如你所见，`Insert()` 允许你在指定索引处向 `List<T>` 中插入一个新项目。

最后，请注意对 `ToArray()` 方法的调用，它基于原始 `List<T>` 的内容返回一个 `Person` 对象数组。从这个数组中，你使用数组的索引器语法再次遍历项目。如果你在 `Main()` 中调用此方法，将得到以下输出：

```
***** Fun with Generic Collections *****
Items in list: 4
Name: Homer Simpson, Age: 47
Name: Marge Simpson, Age: 45
Name: Lisa Simpson, Age: 9
Name: Bart Simpson, Age: 8
->Inserting new person.
Items in list: 5
First Names: Homer
First Names: Marge
First Names: Maggie
First Names: Lisa
First Names: Bart
```

`List<T>` 类定义了许多其他有用的成员，因此请务必查阅文档以获取更多信息。接下来，让我们看看另外几个泛型集合，特别是 `Stack<T>`、`Queue<T>` 和 `SortedSet<T>`。这将使你处于一个有利的位置，能够理解如何保存自定义应用程序数据的基本选择。

### 使用 `Stack<T>` 类

`Stack<T>` 类表示一个以后进先出方式维护项目的集合。正如你所料，`Stack<T>` 定义了名为 `Push()` 和 `Pop()` 的成员，用于将项目放入堆栈或从堆栈中移除。以下方法创建了一个 `Person` 对象的堆栈：

```
static void UseGenericStack()
{
    Stack stackOfPeople = new Stack();
    stackOfPeople.Push(new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 });
    stackOfPeople.Push(new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 });
    stackOfPeople.Push(new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 });
    // 现在查看顶部项目，弹出它，然后再查看。
    Console.WriteLine("First person is: {0}", stackOfPeople.Peek());
    Console.WriteLine("Popped off {0}", stackOfPeople.Pop());
    Console.WriteLine("\nFirst person is: {0}", stackOfPeople.Peek());
    Console.WriteLine("Popped off {0}", stackOfPeople.Pop());
    Console.WriteLine("\nFirst person item is: {0}", stackOfPeople.Peek());
    Console.WriteLine("Popped off {0}", stackOfPeople.Pop());
    try
    {
        Console.WriteLine("\nnFirst person is: {0}", stackOfPeople.Peek());
        Console.WriteLine("Popped off {0}", stackOfPeople.Pop());
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine("\nError! {0}", ex.Message);
    }
}
```

在这里，你构建了一个包含三个人的堆栈，按照他们名字的顺序添加：Homer、Marge 和 Lisa。当你查看堆栈时，你总是首先看到顶部的对象；因此，第一次调用 `Peek()` 会显示第三个 `Person` 对象。经过一系列 `Pop()` 和 `Peek()` 调用后，堆栈最终变空，此时额外的 `Peek()` 和 `Pop()` 调用会引发系统异常。你可以在此处看到输出：

```
***** Fun with Generic Collections *****
First person is: Name: Lisa Simpson, Age: 9
Popped off Name: Lisa Simpson, Age: 9
First person is: Name: Marge Simpson, Age: 45
Popped off Name: Marge Simpson, Age: 45
First person item is: Name: Homer Simpson, Age: 47
Popped off Name: Homer Simpson, Age: 47
Error! Stack empty.
```

### 使用 `Queue<T>` 类

队列是确保项目以先进先出方式访问的容器。遗憾的是，我们人类整天都要排队：在银行排队，在电影院排队，在早上的咖啡馆排队。当你需要模拟一个按先到先服务原则处理项目的场景时，你会发现 `Queue<T>` 类非常合适。除了支持的接口提供的功能外，`Queue` 还定义了表 10-6 中所示的关键成员。

**表 10-6.** `Queue<T>` 类型的成员

| `Queue<T>` 的选定成员 | 含义 |
| --- | --- |
| `Dequeue()` | 移除并返回 `Queue<T>` 开头的对象 |
| `Enqueue()` | 向 `Queue<T>` 的末尾添加一个对象 |
| `Peek()` | 返回 `Queue<T>` 开头的对象但不移除它 |

现在让我们来使用这些方法。你可以再次利用你的 `Person` 类，构建一个模拟排队等待点咖啡的人的 `Queue<T>` 对象。

```
static void UseGenericQueue()
{
    // 创建一个包含三个人的队列。
    Queue peopleQ = new Queue();
    peopleQ.Enqueue(new Person {FirstName= "Homer", LastName="Simpson", Age=47});
    peopleQ.Enqueue(new Person {FirstName= "Marge", LastName="Simpson", Age=45});
    peopleQ.Enqueue(new Person {FirstName= "Lisa", LastName="Simpson", Age=9});
    // 查看队列中的第一个人。
    Console.WriteLine("{0} is first in line!", peopleQ.Peek().FirstName);
    // 从队列中移除每个人。
    GetCoffee(peopleQ.Dequeue());
    GetCoffee(peopleQ.Dequeue());
    GetCoffee(peopleQ.Dequeue());
    // 尝试再次出队？
    try
    {
        GetCoffee(peopleQ.Dequeue());
    }
    catch(InvalidOperationException e)
    {
        Console.WriteLine("Error! {0}", e.Message);
    }
    // 本地辅助函数
    static void GetCoffee(Person p)
    {
        Console.WriteLine("{0} got coffee!", p.FirstName);
    }
}
```

在这里，你使用 `Queue<T>` 类的 `Enqueue()` 方法向其中插入了三个项目。调用 `Peek()` 允许你查看（但不移除）队列中当前的第一个项目。最后，调用 `Dequeue()` 将项目从队列中移除，并将其发送到 `GetCoffee()` 辅助函数进行处理。请注意，如果你尝试从空队列中移除项目，则会引发运行时异常。以下是调用此方法时收到的输出：

```
***** Fun with Generic Collections *****
Homer is first in line!
Homer got coffee!
Marge got coffee!
Lisa got coffee!
Error! Queue empty.
```



### 使用 `SortedSet<T>` 类

`SortedSet<T>` 类非常实用，因为它能在你插入或移除元素时自动确保集合中的项目保持排序。不过，你需要通过构造函数参数传入一个实现了泛型 `IComparer<T>` 接口的对象，来明确告知 `SortedSet<T>` 类你希望*如何*对对象进行排序。

首先，创建一个名为 `SortPeopleByAge` 的新类，该类实现 `IComparer<T>`，其中 `T` 的类型为 `Person`。回忆一下，该接口定义了一个名为 `Compare()` 的单一方法，你可以在其中编写所需的任何比较逻辑。以下是该类的简单实现：

```
class SortPeopleByAge : IComparer
{
public int Compare(Person firstPerson, Person secondPerson)
{
if (firstPerson?.Age > secondPerson?.Age)
{
return 1;
}
if (firstPerson?.Age < secondPerson?.Age)
{
return -1;
}
return 0;
}
}
```

现在，添加以下新方法，演示如何使用 `SortedSet<Person>`：

```
static void UseSortedSet()
{
// 创建一些年龄不同的人。
SortedSet setOfPeople = new SortedSet(new SortPeopleByAge())
{
new Person {FirstName= "Homer", LastName="Simpson", Age=47},
new Person {FirstName= "Marge", LastName="Simpson", Age=45},
new Person {FirstName= "Lisa", LastName="Simpson", Age=9},
new Person {FirstName= "Bart", LastName="Simpson", Age=8}
};
// 注意，项目已按年龄排序！
foreach (Person p in setOfPeople)
{
Console.WriteLine(p);
}
Console.WriteLine();
// 添加几个新人，年龄各不相同。
setOfPeople.Add(new Person { FirstName = "Saku", LastName = "Jones", Age = 1 });
setOfPeople.Add(new Person { FirstName = "Mikko", LastName = "Jones", Age = 32 });
// 仍然按年龄排序！
foreach (Person p in setOfPeople)
{
Console.WriteLine(p);
}
}
```

运行应用程序时，对象的列表现在始终根据 `Age` 属性的值进行排序，无论你插入或移除对象的顺序如何。

```
***** 泛型集合乐趣多 *****
Name: Bart Simpson, Age: 8
Name: Lisa Simpson, Age: 9
Name: Marge Simpson, Age: 45
Name: Homer Simpson, Age: 47
Name: Saku Jones, Age: 1
Name: Bart Simpson, Age: 8
Name: Lisa Simpson, Age: 9
Name: Mikko Jones, Age: 32
Name: Marge Simpson, Age: 45
Name: Homer Simpson, Age: 47
```

### 使用 `Dictionary<TKey, TValue>` 类

另一个方便的泛型集合是 `Dictionary<TKey,TValue>` 类型，它允许你保存任意数量的对象，这些对象可以通过唯一的键来引用。因此，与其使用数字标识符从 `List<T>` 中获取项目（例如，“给我第二个对象”），不如使用唯一的文本键（例如，“给我键为 Homer 的对象”）。

与其他集合对象一样，你可以通过手动调用泛型 `Add()` 方法来填充 `Dictionary<TKey,TValue>`。不过，你也可以使用集合初始化语法来填充 `Dictionary<TKey,TValue>`。请注意，在填充此集合对象时，键名必须唯一。如果你错误地多次指定相同的键，将会收到运行时异常。

考虑以下方法，它使用各种对象填充 `Dictionary<K,V>`。请注意，在创建 `Dictionary<TKey,TValue>` 对象时，你需要将键类型（`TKey`）和底层对象类型（`TValue`）作为构造函数参数指定。在此示例中，你使用 `string` 数据类型作为键，使用 `Person` 类型作为值。还要注意，你可以将对象初始化语法与集合初始化语法结合使用。

```
private static void UseDictionary()
{
// 使用 Add() 方法填充
Dictionary peopleA = new Dictionary();
peopleA.Add("Homer", new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 });
peopleA.Add("Marge", new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 });
peopleA.Add("Lisa", new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 });
// 获取 Homer。
Person homer = peopleA["Homer"];
Console.WriteLine(homer);
// 使用初始化语法填充。
Dictionary peopleB = new Dictionary()
{
{ "Homer", new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 } },
{ "Marge", new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 } },
{ "Lisa", new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 } }
};
// 获取 Lisa。
Person lisa = peopleB["Lisa"];
Console.WriteLine(lisa);
}
```

还可以使用当前 .NET 版本引入的、特定于此类型容器的相关初始化语法（毫不奇怪，称为*字典初始化*）来填充 `Dictionary<TKey,TValue>`。与之前代码示例中用于填充 `personB` 对象的语法类似，你仍然需要为集合对象定义一个初始化范围；但是，你可以使用索引器来指定键，并将其分配给一个新对象，如下所示：

```
// 使用字典初始化语法填充。
Dictionary peopleC = new Dictionary()
{
["Homer"] = new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 },
["Marge"] = new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 },
["Lisa"] = new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 }
};
```

## `System.Collections.ObjectModel` 命名空间

现在你已经了解了如何使用主要的泛型类，我们将简要探讨另一个以集合为中心的命名空间 `System.Collections.ObjectModel`。这是一个相对较小的命名空间，包含少数几个类。表 10-7 记录了你最应该了解的两个类。

**表 10-7.** `System.Collections.ObjectModel` 的有用成员

| `System.Collections.ObjectModel` 类型 | 含义 |
| --- | --- |
| `ObservableCollection<T>` | 表示一个动态数据集合，当添加项目、移除项目或刷新整个列表时，它会提供通知 |
| `ReadOnlyObservableCollection<T>` | 表示 `ObservableCollection<T>` 的只读版本 |

`ObservableCollection<T>` 类非常有用，因为它能够在其内容以某种方式发生变化时通知外部对象（正如你可能猜到的，使用 `ReadOnlyObservableCollection<T>` 类似，但本质上是只读的）。



### 使用 `ObservableCollection<T>`

创建一个名为 `FunWithObservableCollections` 的新控制台应用程序项目，并将 `System.Collections.ObjectModel` 命名空间导入到你的初始 C# 代码文件中。在许多方面，使用 `ObservableCollection<T>` 与使用 `List<T>` 是相同的，因为这两个类都实现了相同的核心接口。`ObservableCollection<T>` 类的独特之处在于它支持一个名为 `CollectionChanged` 的事件。每当插入新项、移除（或重新定位）当前项或修改整个集合时，此事件都会触发。

与任何事件一样，`CollectionChanged` 是通过委托定义的，在本例中为 `NotifyCollectionChangedEventHandler`。此委托可以调用任何以 `object` 作为第一个参数、以 `NotifyCollectionChangedEventArgs` 作为第二个参数的方法。考虑以下 `Main()` 方法，它填充了一个包含 `Person` 对象的可观察集合，并连接了 `CollectionChanged` 事件：

```
class Program
{
static void Main(string[] args)
{
// 创建一个要观察的集合
// 并添加几个 Person 对象。
ObservableCollection people = new ObservableCollection()
{
new Person{ FirstName = "Peter", LastName = "Murphy", Age = 52 },
new Person{ FirstName = "Kevin", LastName = "Key", Age = 48 },
};
// 连接 CollectionChanged 事件。
people.CollectionChanged += people_CollectionChanged;
}
static void people_CollectionChanged(object sender, System.Collections.Specialized.NotifyCollectionChangedEventArgs e)
{
throw new NotImplementedException();
}
}
```

传入的 `NotifyCollectionChangedEventArgs` 参数定义了两个重要属性：`OldItems` 和 `NewItems`，它们将分别提供事件触发前集合中已有的项列表以及参与更改的新项列表。但是，你只应在正确的情况下检查这些列表。回想一下，`CollectionChanged` 事件可以在添加、移除、重新定位或重置项时触发。要发现是哪个操作触发了该事件，你可以使用 `NotifyCollectionChangedEventArgs` 的 `Action` 属性。`Action` 属性可以与 `NotifyCollectionChangedAction` 枚举中的以下任何成员进行比较：

```
public enum NotifyCollectionChangedAction
{
Add = 0,
Remove = 1,
Replace = 2,
Move = 3,
Reset = 4,
}
```

以下是 `CollectionChanged` 事件处理程序的一个实现，当项被插入或从当前集合中移除时，它将遍历旧集合和新集合（注意添加了 `System.Collections.Specialized` 的 using 指令）：

```
using System.Collections.Specialized;
...
static void people_CollectionChanged(object sender,
NotifyCollectionChangedEventArgs e)
{
// 是什么操作导致了该事件？
Console.WriteLine("此事件的操作: {0}", e.Action);
// 他们移除了某些东西。
if (e.Action == NotifyCollectionChangedAction.Remove)
{
Console.WriteLine("以下是旧项:");
foreach (Person p in e.OldItems)
{
Console.WriteLine(p.ToString());
}
Console.WriteLine();
}
// 他们添加了某些东西。
if (e.Action == NotifyCollectionChangedAction.Add)
{
// 现在显示被插入的新项。
Console.WriteLine("以下是新项:");
foreach (Person p in e.NewItems)
{
Console.WriteLine(p.ToString());
}
}
}
```

现在，更新你的 `Main()` 方法来添加和移除一个项：

```
// 现在添加一个新项。
people.Add(new Person("Fred", "Smith", 32));
// 移除一个项。
people.RemoveAt(0);
```

当你运行程序时，你将看到类似于以下的输出：

```
此事件的操作: Add
以下是新项:
姓名: Fred Smith, 年龄: 32
此事件的操作: Remove
以下是旧项:
姓名: Peter Murphy, 年龄: 52
```

至此，我们完成了对各种以集合为中心的命名空间的探讨。为了结束本章，你现在将学习如何构建自己的自定义泛型方法和自定义泛型类型。

## 创建自定义泛型方法

虽然大多数开发人员通常使用基类库中的现有泛型类型，但也可以构建自己的泛型成员和自定义泛型类型。让我们看看如何将自定义泛型整合到你自己的项目中。第一步是构建一个泛型交换方法。首先创建一个名为 `CustomGenericMethods` 的新控制台应用程序。

当你构建自定义泛型方法时，你实现了传统方法重载的增强版本。在第 2 章中，你了解到重载是定义单个方法的多个版本的行为，这些版本在参数的数量或类型上有所不同。

虽然重载是面向对象语言中的一个有用特性，但一个问题是，你很容易最终得到大量本质上做相同事情的方法。例如，假设你需要构建一些可以使用简单交换例程来交换两条数据的方法。你可能首先编写一个可以对整数进行操作的新方法，如下所示：

```
// 交换两个整数。
static void Swap(ref int a, ref int b)
{
int temp = a;
a = b;
b = temp;
}
```

到目前为止，一切顺利。但现在假设你还需要交换两个 `Person` 对象；这将需要编写一个新版本的 `Swap()`。

```
// 交换两个 Person 对象。
static void Swap(ref Person a, ref Person b)
{
Person temp = a;
a = b;
b = temp;
}
```

毫无疑问，你可以预见这会走向何方。如果你还需要交换浮点数、位图、汽车、按钮等等，你将不得不构建更多的方法，这将成为一个维护噩梦。你可以构建一个对 `object` 参数进行操作的单一（非泛型）方法，但随后你将面临本章前面讨论的所有问题，包括装箱、拆箱、缺乏类型安全、显式强制转换等等。

每当你有一组仅因传入参数而不同的重载方法时，这就是一个提示，表明泛型可以让你的生活更轻松。考虑以下可以交换任意两个 `T` 的泛型 `Swap<T>` 方法：

```
// 此方法将交换任意两个项。
// 由类型参数 <T> 指定。
static void Swap<T>(ref T a, ref T b)
{
Console.WriteLine("你向 Swap() 方法发送了一个 {0}", typeof(T));
T temp = a;
a = b;
b = temp;
}
```

请注意，泛型方法是通过在方法名之后、参数列表之前指定类型参数来定义的。在这里，你声明 `Swap<T>()` 方法可以对类型为 `<T>` 的任意两个参数进行操作。为了增加一点趣味，你还使用 C# 的 `typeof()` 运算符将所提供占位符的类型名称打印到控制台。现在考虑以下交换整数和字符串的 `Main()` 方法：

```
static void Main(string[] args)
{
Console.WriteLine("***** 自定义泛型方法乐趣 *****\n");
// 交换 2 个整数。
int a = 10, b = 90;
Console.WriteLine("交换前: {0}, {1}", a, b);
Swap(ref a, ref b);
Console.WriteLine("交换后: {0}, {1}", a, b);
Console.WriteLine();
// 交换 2 个字符串。
string s1 = "Hello", s2 = "There";
Console.WriteLine("交换前: {0} {1}!", s1, s2);
Swap(ref s1, ref s2);
Console.WriteLine("交换后: {0} {1}!", s1, s2);
Console.ReadLine();
}
```

输出如下所示：

```
***** 自定义泛型方法乐趣 *****
交换前: 10, 90
你向 Swap() 方法发送了一个 System.Int32
交换后: 90, 10
交换前: Hello There!
你向 Swap() 方法发送了一个 System.String
交换后: There Hello!
```

这种方法的主要好处是，你只需要维护一个版本的 `Swap<T>()`，但它可以以类型安全的方式对给定类型的任意两个项进行操作。更好的是，基于栈的项保留在栈上，而基于堆的项保留在堆上！



### 类型参数的推断

当调用诸如 `Swap<T>` 这样的泛型方法时，如果（且仅当）该泛型方法需要参数，你可以选择省略类型参数，因为编译器能够根据成员参数推断出类型参数。例如，你可以通过向 `Main()` 方法中添加以下代码来交换两个 `System.Boolean` 值：

```
// 编译器将推断出 System.Boolean。
bool b1 = true, b2 = false;
Console.WriteLine("交换前: {0}, {1}", b1, b2);
Swap(ref b1, ref b2);
Console.WriteLine("交换后: {0}, {1}", b1, b2);
```

尽管编译器能够根据声明 `b1` 和 `b2` 时使用的数据类型发现正确的类型参数，但你应养成始终显式指定类型参数的习惯。

```
Swap(ref b1, ref b2);
```

这能让你的同事清楚地知道这个方法确实是泛型的。此外，类型参数的推断仅在泛型方法至少有一个参数时才有效。例如，假设你的 `Program` 类中有以下泛型方法：

```
static void DisplayBaseClass<T>()
{
    // BaseType 是反射中使用的方法，
    // 将在第 17 章中介绍
    Console.WriteLine("{0} 的基类是: {1}.", typeof(T), typeof(T).BaseType);
}
```

在这种情况下，你必须在调用时提供类型参数。

```
static void Main(string[] args)
{
    ...
    // 如果方法不带参数，则必须提供类型参数。
    DisplayBaseClass<int>();
    DisplayBaseClass<string>();
    // 编译器错误！没有参数？必须提供占位符！
    // DisplayBaseClass();
    Console.ReadLine();
}
```

当然，泛型方法不必像这些示例中那样是静态的。所有适用于非泛型方法的规则和选项也同样适用。

## 创建自定义泛型结构和类

现在你已经了解了如何定义和调用泛型方法，是时候将注意力转向在一个名为 `GenericPoint` 的新控制台应用程序项目中构建泛型结构了（构建泛型类的过程与此相同）。假设你构建了一个泛型 `Point` 结构，它支持一个类型参数，该参数表示 (*x, y*) 坐标的底层存储。然后，调用者可以像下面这样创建 `Point<T>` 类型：

```
// 使用 int 的 Point。
Point<int> p = new Point<int>(10, 10);
// 使用 double 的 Point。
Point<double> p2 = new Point<double>(5.4, 3.3);
// 使用 string 的 Point。
Point<string> p3 = new Point<string>("i", "3i");
```

使用字符串创建点起初可能看起来有点奇怪，但考虑一下虚数的情况。那么，使用字符串来表示点的 X 和 Y 值可能就说得通了。无论如何，这都展示了泛型的强大功能。以下是 `Point<T>` 的完整定义：

```
// 一个泛型 Point 结构。
public struct Point<T>
{
    // 泛型状态数据。
    private T _xPos;
    private T _yPos;

    // 泛型构造函数。
    public Point(T xVal, T yVal)
    {
        _xPos = xVal;
        _yPos = yVal;
    }

    // 泛型属性。
    public T X
    {
        get => _xPos;
        set => _xPos = value;
    }

    public T Y
    {
        get => _yPos;
        set => _yPos = value;
    }

    public override string ToString() => $"[{_xPos}, {_yPos}]";
}
```

如你所见，`Point<T>` 在其字段数据、构造函数参数和属性定义的定义中利用了其类型参数。

### 泛型中的默认值表达式

随着泛型的引入，C# 的 `default` 关键字被赋予了双重身份。除了在 `switch` 结构中使用外，它还可以用于将类型参数设置为其默认值。这很有用，因为泛型类型事先不知道实际的占位符，这意味着它无法安全地假设默认值是什么。类型参数的默认值如下：

*   数值类型的默认值为 `0`。
*   引用类型的默认值为 `null`。
*   结构的字段被设置为 `0`（对于值类型）或 `null`（对于引用类型）。

要重置 `Point<T>` 的实例，你可以直接将 `X` 和 `Y` 值设置为 `0`。但这假设调用者只会提供数值数据。字符串版本呢？这就是 `default(T)` 语法的用武之地。`default` 关键字将变量重置为其数据类型的默认值。添加一个名为 `ResetPoint` 的方法，如下所示：

```
// 将字段重置为类型参数的默认值。
// "default" 关键字在 C# 中被重载。
// 当与泛型一起使用时，它表示类型参数的默认值。
public void ResetPoint()
{
    _xPos = default(T);
    _yPos = default(T);
}
```

现在你已经有了 `ResetPoint` 方法，就可以充分练习 `Point<T>` 结构的方法了。

```
static void Main(string[] args)
{
    Console.WriteLine("***** 泛型结构乐趣多 *****\n");

    // 使用 int 的 Point。
    Point<int> p = new Point<int>(10, 10);
    Console.WriteLine("p.ToString()={0}", p.ToString());
    p.ResetPoint();
    Console.WriteLine("p.ToString()={0}", p.ToString());
    Console.WriteLine();

    // 使用 double 的 Point。
    Point<double> p2 = new Point<double>(5.4, 3.3);
    Console.WriteLine("p2.ToString()={0}", p2.ToString());
    p2.ResetPoint();
    Console.WriteLine("p2.ToString()={0}", p2.ToString());
    Console.WriteLine();

    // 使用 string 的 Point。
    Point<string> p3 = new Point<string>("i", "3i");
    Console.WriteLine("p3.ToString()={0}", p3.ToString());
    p3.ResetPoint();
    Console.WriteLine("p3.ToString()={0}", p3.ToString());

    Console.ReadLine();
}
```

以下是输出结果：

```
***** 泛型结构乐趣多 *****
p.ToString()=[10, 10]
p.ToString()=[0, 0]
p2.ToString()=[5.4, 3.3]
p2.ToString()=[0, 0]
p3.ToString()=[i, 3i]
p3.ToString()=[, ]
```

### 默认字面量表达式（C# 7.1 新增）

除了设置属性的默认值之外，C# 7.1 还引入了默认字面量表达式。这消除了在 `default` 语句中指定变量类型的需要。将 `ResetPoint` 方法更新如下：

```
public void ResetPoint()
{
    _xPos = default;
    _yPos = default;
}
```

`default` 表达式不仅限于简单的变量，还可以应用于复杂类型。例如，要创建并初始化 `Point` 结构，你可以编写以下代码：

```
Point<int> p4 = default;
Console.WriteLine("p4.ToString()={0}", p4.ToString());
Console.WriteLine();

Point<string> p5 = default;
Console.WriteLine("p5.ToString()={0}", p5.ToString());
```

### 泛型中的模式匹配（C# 7.1 新增）

C# 7.1 的另一个更新是能够对泛型进行模式匹配。以下方法检查 `Point` 实例所基于的数据类型（虽然可能不完整，但足以展示概念）：

```
static void PatternMatching(Point<T> p)
{
    switch (p)
    {
        case Point<string> pString:
            Console.WriteLine("Point 基于字符串");
            return;
        case Point<int> pInt:
            Console.WriteLine("Point 基于整数");
            return;
    }
}
```

要练习模式匹配代码，请将以下行添加到 `Main` 方法中（更新部分以粗体显示）：

```
Point<int> p4 = default;
Point<string> p5 = default;
PatternMatching(p4);
PatternMatching(p5);
```



## 约束类型参数

如本章所示，任何泛型项都至少有一个类型参数，你需要在与泛型类型或成员交互时指定该参数。仅凭这一点，你就可以构建一些类型安全的代码；然而，你还可以使用 `where` 关键字来极其精确地指定给定类型参数必须满足的条件。

使用此关键字，你可以为给定的类型参数添加一组约束，C# 编译器将在编译时检查这些约束。具体来说，你可以按照表 10-8 所述的方式约束类型参数。

**表 10-8.** 泛型类型参数的可能约束

| 泛型约束 | 含义 |
| --- | --- |
| `where T : struct` | 类型参数 `<T>` 在其继承链中必须包含 `System.ValueType`（即 `<T>` 必须是结构）。 |
| `where T : class` | 类型参数 `<T>` 在其继承链中不得包含 `System.ValueType`（即 `<T>` 必须是引用类型）。 |
| `where T : new()` | 类型参数 `<T>` 必须具有默认构造函数。如果你的泛型类型需要创建类型参数的实例，这会很有用，因为你无法假定自定义构造函数的格式。请注意，此约束必须列在多约束类型的最后。 |
| `where T : NameOfBaseClass` | 类型参数 `<T>` 必须派生自 `NameOfBaseClass` 指定的类。 |
| `where T : NameOfInterface` | 类型参数 `<T>` 必须实现 `NameOfInterface` 指定的接口。多个接口可以用逗号分隔列表的形式列出。 |

除非你需要构建一些极其类型安全的自定义集合，否则你可能永远不需要在 C# 项目中使用 `where` 关键字。尽管如此，下面几个（部分）代码示例说明了如何使用 `where` 关键字。

### 使用 `where` 关键字的示例

首先假设你创建了一个自定义泛型类，并且希望确保类型参数具有默认构造函数。当自定义泛型类需要创建 `T` 的实例时，这会很有用，因为默认构造函数是可能对所有类型都通用的唯一构造函数。此外，以这种方式约束 `T` 可以让你获得编译时检查；如果 `T` 是引用类型，程序员记得在类定义中重新定义默认构造函数（你可能还记得，当你定义自己的构造函数时，类中的默认构造函数会被移除）。

```
// MyGenericClass 派生自 object，而
// 包含的项必须具有默认构造函数。
public class MyGenericClass<T> where T : new()
{
...
}
```

请注意，`where` 子句指定了要约束的类型参数，后跟冒号运算符。在冒号运算符之后，你列出每个可能的约束（在此例中为默认构造函数）。这是另一个示例：

```
// MyGenericClass 派生自 object，而
// 包含的项必须是实现 IDrawable 的类
// 并且必须支持默认构造函数。
public class MyGenericClass<T> where T : class, IDrawable, new()
{
...
}
```

在此例中，`T` 有三个要求。首先，它必须是引用类型（而不是结构），由 `class` 标记指定。其次，`T` 必须实现 `IDrawable` 接口。第三，它还必须具有默认构造函数。多个约束以逗号分隔列表的形式列出；但是，你应该注意，`new()` 约束必须始终列在最后！因此，以下代码将无法编译：

```
// 错误！new() 约束必须列在最后！
public class MyGenericClass<T> where T : new(), class, IDrawable
{
...
}
```

如果你曾经创建过指定多个类型参数的自定义泛型集合类，你可以使用单独的 `where` 子句为每个类型参数指定一组唯一的约束。

```
// <K> 必须扩展 SomeBaseClass 并具有默认构造函数，
// 而 <T> 必须是结构并实现
// 泛型 IComparable 接口。
public class MyGenericClass<K, T> where K : SomeBaseClass, new()
                                    where T : struct, IComparable<T>
{
...
}
```

你很少会遇到需要构建完整的自定义泛型集合类的情况；但是，你也可以在泛型方法上使用 `where` 关键字。例如，如果你想指定你的泛型 `Swap<T>()` 方法只能对结构进行操作，你可以像这样更新该方法：

```
// 此方法将交换任何结构，但不交换类。
static void Swap<T>(ref T a, ref T b) where T : struct
{
...
}
```

请注意，如果你以这种方式约束 `Swap()` 方法，你将无法再交换 `string` 对象（如示例代码所示），因为 `string` 是引用类型。

### 缺少运算符约束

在本章接近尾声时，我想再对泛型方法和约束做一点说明。你可能会惊讶地发现，在创建泛型方法时，如果你对类型参数应用任何 C# 运算符（`+`、`-`、`*`、`==` 等），将会出现编译器错误。例如，想象一个可以对泛型类型进行加、减、乘、除运算的类会多么有用。

```
// 编译器错误！无法对类型参数
// 应用运算符！
public class BasicMath<T>
{
    public T Add(T arg1, T arg2)
    { return arg1 + arg2; }
    public T Subtract(T arg1, T arg2)
    { return arg1 - arg2; }
    public T Multiply(T arg1, T arg2)
    { return arg1 * arg2; }
    public T Divide(T arg1, T arg2)
    { return arg1 / arg2; }
}
```

不幸的是，上述 `BasicMath` 类无法编译。虽然这看起来像是一个重大限制，但你需要记住，泛型是通用的。当然，数值数据可以很好地与 C# 的二元运算符配合使用。然而，为了论证，如果 `<T>` 是一个自定义类或结构类型，编译器无法假定该类支持 `+`、`-`、`*` 和 `/` 运算符。理想情况下，C# 应该允许泛型类型通过支持的运算符进行约束，如下例所示：

```
// 仅用于说明的代码！
public class BasicMath<T> where T : operator +, operator -,
                                    operator *, operator /
{
    public T Add(T arg1, T arg2)
    { return arg1 + arg2; }
    public T Subtract(T arg1, T arg2)
    { return arg1 - arg2; }
    public T Multiply(T arg1, T arg2)
    { return arg1 * arg2; }
    public T Divide(T arg1, T arg2)
    { return arg1 / arg2; }
}
```

唉，当前版本的 C# 不支持运算符约束。然而，通过定义一个支持这些运算符的接口（C# 接口可以定义运算符！），然后为泛型类指定一个接口约束，是有可能（尽管需要更多工作）达到预期效果的。无论如何，这结束了本书对构建自定义泛型类型的初步探讨。在第 12 章中，我将在研究委托类型的过程中再次讨论泛型这一主题。



## 总结

本章首先考察了 `System.Collections` 和 `System.Collections.Specialized` 中的非泛型集合类型，包括许多非泛型容器存在的各种问题，例如缺乏类型安全以及装箱和拆箱操作的运行时开销。如前所述，正是由于这些原因，现代 .NET 程序通常会使用 `System.Collections.Generic` 和 `System.Collections.ObjectModel` 中的泛型集合类。

如你所见，泛型允许你指定占位符（类型参数），这些占位符在创建对象时（或调用泛型方法时）指定。虽然你通常只会使用 .NET 基类库中提供的泛型类型，但你也可以创建自己的泛型类型（和泛型方法）。当你这样做时，你可以选择指定任意数量的约束（使用 `where` 关键字）来提高类型安全级别，并确保你对*已知类型*执行操作，这些类型保证具有某些基本能力。

最后一点，请记住，泛型在 .NET 基类库中随处可见。在这里，我们重点讨论了泛型集合。然而，在阅读本书剩余部分时（以及当你自行深入研究该平台时），你肯定会发现给定命名空间中的泛型类、结构和委托。同样，也要留意非泛型类中的泛型成员！

