# 十、集合和泛型

使用.NET核心平台将需要处理在内存中维护和操作一组数据点的问题。这些数据点可以来自任何位置，包括关系数据库、本地文本文件、XML文档、web服务调用，或者用户提供的输入。

当.NET平台首次发布时，程序员经常使用`System.Collections`名称空间的类来存储应用中使用的数据并与之交互。在.NET 2.0中，C#编程语言被增强以支持一个被称为*泛型*的特性；随着这一变化，在基类库中引入了一个新的名称空间：`System.Collections.Generic`。

本章将向您概述在.NET核心基本类库中找到的各种集合（泛型和非泛型）命名空间和类型。正如您将看到的，泛型容器通常比非泛型容器更受青睐，因为它们通常提供更好的类型安全性和性能优势。在您学习了如何创建和操作框架中的泛型项之后，本章的剩余部分将研究如何构建您自己的泛型方法和泛型类型。当你这样做的时候，你将了解到*约束*（以及相应的C# `where`关键字）的作用，它允许你构建非常类型安全的类。

## 集合类的动机

可以用来保存应用数据的最原始的容器无疑是数组。正如你在第四章中看到的，C#数组允许你定义一组固定上限的相同类型的项（包括一个`System.Object`的数组，它本质上代表一个任何类型数据的数组）。还记得第四章中的所有C#数组变量都从`System.Array`类中收集了大量的功能。快速回顾一下，考虑下面的代码，它创建了一个文本数据数组，并以各种方式操作其内容：

```cs
// Make an array of string data.
string[] strArray = {"First", "Second", "Third" };

// Show number of items in array using Length property.
Console.WriteLine("This array has {0} items.", strArray.Length);
Console.WriteLine();

// Display contents using enumerator.
foreach (string s in strArray)
{
  Console.WriteLine("Array Entry: {0}", s);
}
Console.WriteLine();

// Reverse the array and print again.
Array.Reverse(strArray);
foreach (string s in strArray)
{
  Console.WriteLine("Array Entry: {0}", s);
}

Console.ReadLine();
```

虽然基本数组对于管理少量固定大小的数据很有用，但在很多其他情况下，您需要更灵活的数据结构，例如动态增长和收缩的容器，或者可以容纳仅满足特定标准的对象（例如，仅从特定基类派生的对象或仅实现特定接口的对象）的容器。当你使用一个简单的数组时，请记住它们是以“固定大小”创建的。如果你做一个三项的数组，你只能得到三项；因此，下面的代码将导致一个运行时异常（确切地说是一个`IndexOutOfRangeException`）：

```cs
// Make an array of string data.
string[] strArray = { "First", "Second", "Third" };

// Try to add a new item at the end?? Runtime error!
strArray[3] = "new item?";
...
```

**Note**

实际上可以使用通用的`Resize()<T>`方法来改变数组的大小。但是，这将导致数据复制到一个新的数组对象中，并且可能是低效的。

为了帮助克服简单数组的局限性，.NET核心基类库附带了许多包含*集合类*的名称空间。与简单的C#数组不同，当您插入或移除项时，集合类会动态调整自身大小。此外，许多集合类提供了更高的类型安全性，并经过高度优化，以内存高效的方式处理所包含的数据。当你阅读这一章时，你会很快注意到一个集合类可以属于两大类中的一类。

*   非泛型集合（主要在`System.Collections`名称空间中）
*   通用集合（主要在`System.Collections.Generic`名称空间中）

非泛型集合通常被设计为操作`System.Object`类型，因此是松散类型的容器（然而，一些非泛型集合确实只操作特定类型的数据，例如`string`对象）。相比之下，泛型集合更加类型安全，因为您必须在创建时指定它们包含的“类型的类型”。正如你将看到的，任何通用项目的指示符号是用尖括号标记的“类型参数”（例如，`List<T>`）。在本章的稍后部分，你将会研究泛型的细节（包括它们提供的许多好处）。现在，让我们研究一下`System.Collections`和`System.Collections.Specialized`名称空间中的一些关键的非泛型集合类型。

### 系统。集合命名空间

当.NET平台首次发布时，程序员经常使用在`System.Collections`名称空间中找到的非泛型集合类，它包含一组用于管理和组织大量内存数据的类。表10-1记录了这个名称空间的一些更常用的集合类和它们实现的核心接口。

**表10-1。`System.Collections`的有用类型**

| 系统。集合类 | 生命的意义 | 主要实现的接口 |
| :--- | :--- | :--- |
| `ArrayList` | 表示按顺序列出的动态调整大小的对象集合 | `IList`、`ICollection`、`IEnumerable`和`ICloneable` |
| `BitArray` | 管理以布尔值表示的位值的紧凑数组，其中true表示该位为开（1），false表示该位为关（0） | `ICollection`、`IEnumerable`和`ICloneable` |
| `Hashtable` | 表示基于键的哈希代码组织的键值对的集合 | `IDictionary`、`ICollection`、`IEnumerable`和`ICloneable` |
| `Queue` | 表示对象的标准先进先出（FIFO）集合 | `ICollection`、`IEnumerable`和`ICloneable` |
| `SortedList` | 表示按键排序并可按键和索引访问的键-值对的集合 | `IDictionary`、`ICollection`、`IEnumerable`和`ICloneable` |
| `Stack` | 一种后进先出（LIFO）堆栈，提供推入和弹出（以及窥视）功能 | `ICollection`、`IEnumerable`和`ICloneable` |

这些集合类实现的接口提供了对其整体功能的深入了解。表10-2记录了这些关键接口的总体性质，其中一些你在第八章中直接使用过。

**表10-2。`System.Collections`类支持的关键接口**

| 系统。收集界面 | 生命的意义 |
| :--- | :--- |
| `ICollection` | 定义所有非泛型集合类型的一般特征（例如，大小、枚举和线程安全） |
| `ICloneable` | 允许实现对象将自身的副本返回给调用方 |
| `IDictionary` | 允许非泛型集合对象使用键值对来表示其内容 |
| `IEnumerable` | 返回一个实现`IEnumerator`接口的对象（见下一个表项） |
| `IEnumerator` | 启用集合项目的`foreach`样式迭代 |
| `IList` | 提供在对象的顺序列表中添加、移除和索引项的行为 |

#### 一个说明性的例子:使用数组列表

根据您的经验，您可能有一些使用（或实现）这些经典数据结构（如堆栈、队列和列表）的第一手经验。如果不是这样，当你在本章稍后检查它们的通用对应物时，我将提供一些关于它们的差异的进一步细节。在此之前，下面是使用`ArrayList`对象的示例代码：

```markdown
## 系统概述：集合与专用命名空间

`System.Collections`不是唯一包含非泛型集合类的 .NET Core 命名空间。`System.Collections.Specialized`命名空间定义了许多（原谅冗余）专门化的集合类型。表 10-3 记录了这个特殊的以集合为中心的名称空间中一些更有用的类型，所有这些类型都是非泛型的。

**表 10-3. `System.Collections.Specialized`的有用类别**

| 系统。集合。专用类型 | 生命的意义 |
| --- | --- |
| `HybridDictionary` | 这个类通过在集合很小时使用一个`ListDictionary`来实现`IDictionary`，然后在集合变大时切换到一个`Hashtable`。 |
| `ListDictionary` | 当您需要管理少量（十个左右）会随时间变化的项目时，这个类非常有用。这个类使用一个单链表来维护它的数据。 |
| `StringCollection` | 这个类提供了管理大型字符串数据集合的最佳方式。 |
| `BitVector32` | 这个类提供了一个简单的结构，在 32 位内存中存储布尔值和小整数。 |

除了这些具体的类类型之外，这个命名空间还包含许多附加的接口和抽象基类，您可以将它们用作创建自定义集合类的起点。虽然这些“专门化”类型可能正是您的项目在某些情况下所需要的，但是我不会在这里对它们的用法进行评论。同样，在许多情况下，您可能会发现，`System.Collections.Generic`名称空间提供了具有类似功能和额外好处的类。

> **Note**
> 中有两个额外的以集合为中心的名称空间（`System.Collections.ObjectModel`和`System.Collections.Concurrent`）。NET 核心基本类库。在熟悉了泛型的主题之后，你将在本章的后面检查前一个名称空间。`System.Collections.Concurrent`提供了非常适合多线程环境的集合类（见第十五章关于多线程的信息）。

## 非一般性收藏的问题

虽然许多成功人士。NET 和。NET 核心应用已经使用这些非泛型集合类（和接口）构建了多年，历史表明使用这些类型会导致许多问题。

第一个问题是使用`System.Collections`和`System.Collections.Specialized`类会导致一些性能很差的代码，尤其是当你操作数字数据（例如值类型）的时候。正如您马上会看到的，当您在任何非泛型集合类中存储结构以对`System.Object`进行操作时，CoreCLR 必须执行大量内存转移操作，这会降低运行时执行速度。

第二个问题是，大多数非泛型集合类都不是类型安全的，因为（再次）它们是为在`System.Object`上操作而开发的，因此它们可以包含任何内容。如果开发人员需要创建一个高度类型安全的集合（例如，一个可以保存只实现某个接口的对象的容器），唯一真正的选择是手工创建一个新的集合类。这样做不需要太多的劳动，但是有点乏味。

在研究如何在程序中使用泛型之前，您会发现更仔细地研究一下非泛型集合类的问题是有帮助的；这将帮助你更好地理解泛型首先要解决的问题。如果您想继续操作，请创建一个名为`IssuesWithNonGenericCollections`的新控制台应用项目。接下来，确保将`System`和`System.Collections`名称空间导入到`Program.cs`文件的顶部，并清除剩余的代码。

```cs
using System;
using System.Collections;
```

### 性能的问题

你可能还记得第四章。NET 核心平台支持两大类数据：值类型和引用类型。鉴于此。NET Core 定义了两个主要的类型类别，您可能偶尔需要将一个类别的变量表示为另一个类别的变量。为此，C# 提供了一个简单的机制，称为*装箱*，将数据存储在引用变量的值类型中。假设您已经在一个名为`SimpleBoxUnboxOperation`的方法中创建了一个类型为`int`的局部变量。如果在应用的过程中，您要将这个值类型表示为一个引用类型，那么您应该*装箱*这个值，如下所示：

```cs
static void SimpleBoxUnboxOperation()
{
  // Make a ValueType (int) variable.
  int myInt = 25;

  // Box the int into an object reference.
  object boxedInt = myInt;
}
```

装箱可以被正式定义为将值类型显式分配给一个`System.Object`变量的过程。当您装箱一个值时，CoreCLR 在堆上分配一个新对象，并将值类型的值（在本例中为`25`）复制到该实例中。返回给您的是对新分配的基于堆的对象的引用。

通过*拆箱*也可以进行相反的操作。取消装箱是将对象引用中保存的值转换回堆栈上相应值类型的过程。从语法上来说，拆箱操作看起来像普通的造型操作。然而，语义却大相径庭。CoreCLR 首先验证接收数据类型是否等同于 boxed 类型，如果是，它将值复制回一个基于堆栈的局部变量。例如，假设`boxedInt`的底层类型确实是一个`int`，下面的拆箱操作会成功：

```cs
static void SimpleBoxUnboxOperation()
{
  // Make a ValueType (int) variable.
  int myInt = 25;

  // Box the int into an object reference.
  object boxedInt = myInt;

  // Unbox the reference back into a corresponding int.
  int unboxedInt = (int)boxedInt;
}
```

当 C# 编译器遇到装箱/拆箱语法时，它会发出包含`box` / `unbox`操作码的 CIL 代码。如果您使用`ildasm.exe`检查您编译的程序集，您会发现如下内容：

```cs
// You must import System.Collections to access the ArrayList.
using System.Collections;
ArrayList strArray = new ArrayList();
strArray.AddRange(new string[] { "First", "Second", "Third" });

// Show number of items in ArrayList.
System.Console.WriteLine("This collection has {0} items.", strArray.Count);
System.Console.WriteLine();

// Add a new item and display current count.
strArray.Add("Fourth!");
System.Console.WriteLine("This collection has {0} items.", strArray.Count);

// Display contents.
foreach (string s in strArray)
{
  System.Console.WriteLine("Entry: {0}", s);
}
System.Console.WriteLine();
```

请注意，您可以动态地添加（或删除）项目，容器会相应地自动调整大小。

如您所料，`ArrayList`类除了`Count`属性、`AddRange()`和`Add()`方法之外，还有许多有用的成员，所以请务必参考。NET 核心文档以了解全部详细信息。另外，`System.Collections`（`Stack`，`Queue`）的其他等级。）中也有完整的记录。NET 核心帮助系统。

然而，重要的是要指出，你的大多数。NET 核心项目最有可能*而不是*利用`System.Collections`名称空间中的集合类！可以肯定的是，如今使用在`System.Collections.Generic`名称空间中找到的通用对应类要普遍得多。鉴于这一点，我不会对`System.Collections`中剩余的非泛型类进行评论（或提供代码示例）。
```

# 装箱与拆箱

## 性能与类型安全

```cs
.method assembly hidebysig static
    void  '<<Main>$>g__SimpleBoxUnboxOperation|0_0'() cil managed
{
  .maxstack  1
  .locals init (int32 V_0, object V_1, int32 V_2)
    IL_0000:  nop
    IL_0001:  ldc.i4.s   25
    IL_0003:  stloc.0
    IL_0004:  ldloc.0
    IL_0005:  box        [System.Runtime]System.Int32
    IL_000a:  stloc.1
    IL_000b:  ldloc.1
    IL_000c:  unbox.any  [System.Runtime]System.Int32
    IL_0011:  stloc.2
    IL_0012:  ret
  } // end of method '<Program>$'::'<<Main>$>g__SimpleBoxUnboxOperation|0_0'
```

请记住，与执行典型的强制转换不同，您*必须*取消装箱成适当的数据类型。如果您试图将一段数据拆箱为不正确的数据类型，将会抛出一个`InvalidCastException`异常。为了绝对安全，你应该用`try` / `catch`逻辑包装每个拆箱操作；然而，对于每个拆箱操作来说，这将是相当劳动密集型的。考虑下面的代码更新，它将抛出一个错误，因为您试图将装箱的`int`解装箱成一个`long`:

```cs
static void SimpleBoxUnboxOperation()
{
  // Make a ValueType (int) variable.
  int myInt = 25;

  // Box the int into an object reference.
  object boxedInt = myInt;

  // Unbox in the wrong data type to trigger
  // runtime exception.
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

乍一看，装箱/取消装箱似乎是一个平淡无奇的语言特性，其学术性大于实用性。毕竟，您很少需要在本地`object`变量中存储本地值类型，如下所示。然而，事实证明装箱/拆箱过程非常有用，因为它允许您假设一切都可以被视为一个`System.Object`，而 CoreCLR 则代表您处理与内存相关的细节。

让我们看看这些技术的实际应用。我们将研究`System.Collections.ArrayList`类，并使用它保存一批数值(堆栈分配的)数据。下面列出了`ArrayList`类的相关成员。注意，它们的原型是对`System.Object`数据进行操作。现在考虑一下`Add()`、`Insert()`和`Remove()`方法，以及类索引器。

```cs
public class ArrayList : IList, ICloneable
{
...
  public virtual int Add(object? value);
  public virtual void Insert(int index, object? value);
  public virtual void Remove(object? obj);
  public virtual object? this[int index] {get; set; }
}
```

`ArrayList`已经被构建为在`object`上操作，这些表示在堆上分配的数据，因此下面的代码编译和执行时没有抛出错误可能看起来很奇怪:

```cs
static void WorkWithArrayList()
{
  // Value types are automatically boxed when
  // passed to a method requesting an object.
  ArrayList myInts = new ArrayList();
  myInts.Add(10);
  myInts.Add(20);
  myInts.Add(35);
}
```

尽管您将数字数据直接传递给需要一个`object`的方法，但运行时会自动为您将基于堆栈的数据装箱。稍后，如果您想使用类型索引器从`ArrayList`中检索一个项目，您必须使用一个转换操作将堆分配的对象拆箱为堆栈分配的整数。记住，`ArrayList`的索引器返回的是`System.Object` s，而不是`System.Int32` s

```cs
static void WorkWithArrayList()
{
  // Value types are automatically boxed when
  // passed to a member requesting an object.
  ArrayList myInts = new ArrayList();
  myInts.Add(10);
  myInts.Add(20);
  myInts.Add(35);

  // Unboxing occurs when an object is converted back to
  // stack-based data.
  int i = (int)myInts[0];

  // Now it is reboxed, as WriteLine() requires object types!
  Console.WriteLine("Value of your int: {0}", i);
}
```

同样，请注意，堆栈分配的`System.Int32`在调用`ArrayList.Add()`之前被装箱，因此它可以在所需的`System.Object`中传递。还要注意的是，一旦通过转换操作从`ArrayList`中检索到`System.Object`，它就被解装箱回一个`System.Int32`，只有当它被传递给`Console.WriteLine()`方法时才被再次装箱*，因为这个方法是对`System.Object`变量进行操作的。*

从程序员的角度来看，装箱和拆箱很方便，但是这种简化的堆栈/堆内存传输方法带来了性能问题(在执行速度和代码大小方面)和缺乏类型安全性。要理解性能问题，请考虑对一个简单整数进行装箱和拆箱时必须执行的以下步骤:

1.  必须在托管堆上分配一个新对象。
2.  基于堆栈的数据的值必须被传送到该存储器位置。
3.  取消装箱时，存储在基于堆的对象上的值必须传输回堆栈。
4.  堆上现在未使用的对象将(最终)被垃圾回收。

尽管这个特殊的`WorkWithArrayList()`方法不会导致性能方面的主要瓶颈，但是如果一个`ArrayList`包含了成千上万的整数，并且程序在一定程度上定期地对这些整数进行操作，那么您肯定会感觉到这种影响。在理想情况下，您可以在一个容器中操作基于堆栈的数据，而不会有任何性能问题。理想情况下，如果您不必费心使用`try` / `catch`范围从这个容器中提取数据就好了(这正是泛型让您实现的)。

### 类型安全的问题

在讨论拆箱操作时，我提到了类型安全的问题。回想一下，您必须将数据取消装箱为装箱前声明的相同数据类型。然而，在一个无泛型的世界里，你必须记住类型安全的另一个方面:事实上大多数的`System.Collections`类通常可以包含任何东西，因为它们的成员被原型化为在`System.Object`上操作。例如，这个方法构建了一个由不相关数据的随机比特组成的`ArrayList`:

```cs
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

在某些情况下，你会需要一个非常灵活的容器，几乎可以容纳任何东西(如此处所示)。然而，大多数时候你想要一个*类型安全的*容器，它只能在特定类型的数据点上操作。例如，您可能需要一个只能容纳数据库连接、位图或与`IPointy`兼容的对象的容器。

在泛型出现之前，解决类型安全问题的唯一方法是手动创建一个自定义(强类型)集合类。假设您想要创建一个自定义集合，它只能包含类型为`Person`的对象。

## 自定义集合类示例

首先，定义一个`Person`类。

```cs
namespace IssuesWithNonGenericCollections
{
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
}
```

要构建一个只能容纳`Person`对象的集合，可以在名为`PersonCollection`的类中定义一个`System.Collections.ArrayList`成员变量，并将所有成员配置为操作强类型`Person`对象，而不是操作`System.Object`类型。下面是一个简单的例子（产品级定制集合可以支持许多额外的成员，并且可能从`System.Collections`或`System.Collections.Specialized`名称空间扩展一个抽象基类）：

```cs
using System.Collections;
namespace IssuesWithNonGenericCollections
{
  public class PersonCollection : IEnumerable
  {
    private ArrayList arPeople = new ArrayList();

    // Cast for caller.
    public Person GetPerson(int pos) => (Person)arPeople[pos];

    // Insert only Person objects.
    public void AddPerson(Person p)
    {
      arPeople.Add(p);
    }

    public void ClearPeople()
    {
      arPeople.Clear();
    }

    public int Count => arPeople.Count;

    // Foreach enumeration support.
    IEnumerator IEnumerable.GetEnumerator() => arPeople.GetEnumerator();
  }
}
```

注意，`PersonCollection`类实现了`IEnumerable`接口，该接口允许对每个包含的项目进行类似于`foreach`的迭代。还要注意，您的`GetPerson()`和`AddPerson()`方法已经被原型化，只对`Person`对象进行操作，而不是位图、字符串、数据库连接或其他项目。有了这些定义的类型，现在就可以确保类型安全，因为 C# 编译器将能够确定任何插入不兼容数据类型的尝试。将`Program.cs`中的`using`语句更新为以下内容，并将`UsePersonCollection()`方法添加到当前代码的末尾：

```cs
using System;
using System.Collections;
using IssuesWithNonGenericCollections;
//Top level statements in Program.cs
static void UsePersonCollection()
{
  Console.WriteLine("***** Custom Person Collection *****\n");
  PersonCollection myPeople = new PersonCollection();
  myPeople.AddPerson(new Person("Homer", "Simpson", 40));
  myPeople.AddPerson(new Person("Marge", "Simpson", 38));
  myPeople.AddPerson(new Person("Lisa", "Simpson", 9));
  myPeople.AddPerson(new Person("Bart", "Simpson", 7));
  myPeople.AddPerson(new Person("Maggie", "Simpson", 2));

  // This would be a compile-time error!
  // myPeople.AddPerson(new Car());

  foreach (Person p in myPeople)
  {
    Console.WriteLine(p);
  }
}
```

虽然自定义集合确实可以确保类型安全，但是这种方法使您必须为要包含的每个唯一数据类型创建一个（几乎相同的）自定义集合。因此，如果您需要一个只能在从`Car`基类派生的类上操作的定制集合，您需要构建一个高度相似的集合类。

```cs
using System.Collections;
public class CarCollection : IEnumerable
{
  private ArrayList arCars = new ArrayList();

  // Cast for caller.
  public Car GetCar(int pos) => (Car) arCars[pos];

  // Insert only Car objects.
  public void AddCar(Car c)
  {
    arCars.Add(c);
  }

  public void ClearCars()
  {
    arCars.Clear();
  }

  public int Count => arCars.Count;

  // Foreach enumeration support.
  IEnumerator IEnumerable.GetEnumerator() => arCars.GetEnumerator();
}
```

然而，自定义集合类并不能解决装箱/拆箱惩罚的问题。即使您要创建一个名为`IntCollection`的定制集合，并设计为只对`System.Int32`项进行操作，您也必须分配某种类型的对象来保存数据（例如，`System.Array`和`ArrayList`）。

```cs
using System.Collections;
public class IntCollection : IEnumerable
{
  private ArrayList arInts = new ArrayList();

  // Get an int (performs unboxing!).
  public int GetInt(int pos) => (int)arInts[pos];

  // Insert an int (performs boxing)!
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

无论您选择哪种类型来保存整数，您都无法使用非泛型容器来摆脱装箱的困境。

## 泛型集合初探

当您使用泛型集合类时，您纠正了所有以前的问题，包括装箱/取消装箱惩罚和缺乏类型安全性。此外，构建定制（通用）集合类的需求变得非常少。您可以使用一个通用集合类并指定类型的类型，而不必构建可以包含人、车和整数的唯一类。将下面的`using`语句添加到`Program.cs`类的顶部：

```cs
using System.Collections.Generic;
```

考虑下面的方法（添加到`Program.cs`的底部），它使用泛型`List<T>`类（在`System.Collections.Generic`名称空间中）以强类型的方式包含各种类型的数据（此时不要担心泛型语法的细节）：

## 泛型类型参数的作用

中可以找到泛型类、接口、结构和委托。NET 核心基础类库，这些可能是任何。NET 核心命名空间。还要注意，泛型的用途远不止定义一个集合类。当然，出于各种原因，你会在本书的剩余部分看到许多不同的泛型。

> **Note**
> 只有类、结构、接口和委托可以通用地编写；枚举类型不能。

当您看到列在。NET 核心文档或 Visual Studio 对象浏览器，您会注意到一对尖括号，中间夹着一个字母或其他标记。图 10-1 显示了 Visual Studio 对象浏览器显示了位于`System.Collections.Generic`名称空间内的许多通用项，包括突出显示的`List<T>`类。

![img/340876_10_En_10_Fig1_HTML.jpg](img/340876_10_En_10_Fig1_HTML.jpg)

图 10-1。支持类型参数的一般项

正式来说，你把这些令牌叫做*类型参数*；然而，用更加用户友好的术语来说，你可以简单地称它们为*占位符*。你可以把符号`<T>`读作“of T”。因此，你可以把`IEnumerable<T>`读作“T 的`IEnumerable`”或者换一种说法，“T 型的`IEnumerable`”。

> **Note**
> 类型参数(占位符)的名称无关紧要，这取决于创建泛型项的开发人员。但是，通常 *T* 用于表示类型， *TKey* 或 *K* 用于键， *TValue* 或 *V* 用于值。

当创建泛型对象、实现泛型接口或调用泛型成员时，由您来决定是否向类型参数提供值。在这一章和正文的其余部分，你会看到许多例子。然而，为了做好准备，让我们看看与泛型类型和成员交互的基础知识。

### 为泛型类/结构指定类型参数

创建泛型类或结构的实例时，在声明变量和调用构造函数时指定类型参数。正如您在前面的代码示例中看到的，`UseGenericList()`定义了两个`List<T>`对象。

```cs
// This List<> can hold only Person objects.
List<Person> morePeople = new List<Person>();
// This List<> can hold only integers.
List<int> moreInts = new List<int>();
```

您可以将前面代码片段中的第一行理解为“a `List<>` of `T`，其中`T`属于类型`Person`或者，更简单地说，你可以把它理解为“一个人对象的列表”指定了泛型项的类型参数之后，就不能再更改了(记住，泛型都是关于类型安全的)。当您为泛型类或结构指定类型参数时，所有出现的占位符现在都将替换为您提供的值。

如果您要使用 Visual Studio 对象浏览器查看泛型`List<T>`类的完整声明，您将会看到占位符`T`贯穿于`List<T>`类型的定义中。以下是部分清单:

```cs
// A partial listing of the List<T> class.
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

当你创建一个指定`Person`对象的`List<T>`时，就好像`List<T>`类型被定义如下:

```cs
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

当然，当您创建一个通用的`List<T>`变量时，编译器并不会真的创建一个`List<T>`类的新实现。相反，它将只处理您实际调用的泛型类型的成员。

### 为泛型成员指定类型参数

非泛型类或结构可以支持泛型属性。在这些情况下，您还需要在调用方法时指定占位符值。例如，`System.Array`支持几种通用方法。具体来说，非泛型静态`Sort()`方法现在有了一个名为`Sort<T>()`的泛型对应方法。考虑下面的代码片段，其中`T`的类型是`int`:

```cs
static void UseGenericList()
{
  Console.WriteLine("***** Fun with Generics *****\n");

  // This List<> can hold only Person objects.
  List<Person> morePeople = new List<Person>();
  morePeople.Add(new Person ("Frank", "Black", 50));
  Console.WriteLine(morePeople[0]);

  // This List<> can hold only integers.
  List<int> moreInts = new List<int>();
  moreInts.Add(10);
  moreInts.Add(2);
  int sum = moreInts[0] + moreInts[1];

  // Compile-time error! Can't add Person object
  // to a list of ints!
  // moreInts.Add(new Person());
}
```

第一个`List<T>`对象只能包含`Person`对象。因此，当从容器中提取项时，不需要执行强制转换，这使得这种方法更加类型安全。第二个`List<T>`只能包含整数，全部分配在堆栈上；换句话说，不存在您在非泛型`ArrayList`中发现的隐藏装箱或取消装箱。下面是泛型容器相对于非泛型容器的优势列表:

*   泛型提供了更好的性能，因为它们在存储值类型时不会导致装箱或取消装箱的损失。
*   泛型是类型安全的，因为它们只能包含您指定的类型。
*   泛型极大地减少了构建自定义集合类型的需要，因为您在创建泛型容器时指定了“类型的类型”。

```cs
int[] myInts = { 10, 4, 2, 33, 93 };

// Specify the placeholder to the generic
// Sort<>() method.
Array.Sort<int>(myInts);

foreach (int i in myInts)
{
  Console.WriteLine(i);
}
```

## 为泛型接口指定类型参数

当您构建需要支持各种框架行为（例如，克隆、排序和枚举）的类或结构时，通常会实现泛型接口。在第八章中，你学习了一些非通用接口，比如`IComparable`、`IEnumerable`、`IEnumerator`和`IComparer`。回想一下，非泛型`IComparable`接口是这样定义的：

```cs
public interface IComparable
{
  int CompareTo(object obj);
}
```

在第八章中，你也在你的`Car`类中实现了这个接口来支持标准数组中的排序。然而，代码需要几次运行时检查和转换操作，因为参数是一个通用的`System.Object`。

```cs
public class Car : IComparable
{
...
  // IComparable implementation.
  int IComparable.CompareTo(object obj)
  {
    if (obj is Car temp)
    {
      return this.CarID.CompareTo(temp.CarID);
    }
    throw new ArgumentException("Parameter is not a Car!");
  }
}
```

现在假设您使用这个接口的通用对应物。

```cs
public interface IComparable<T>
{
  int CompareTo(T obj);
}
```

在这种情况下，您的实现代码将被大大清理。

```cs
public class Car : IComparable<Car>
{
...
  // IComparable<T> implementation.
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

这里，你不需要检查传入的参数是否是一个`Car`，因为它只能是一个`Car`！如果有人传入不兼容的数据类型，您会得到一个编译时错误。现在您已经更好地掌握了如何与通用项交互，以及类型参数（也称为占位符）的角色，您已经准备好检查`System.Collections.Generic`名称空间的类和接口了。

## System.Collections.Generic 命名空间

当您正在构建一个 .NET 核心应用，并且需要一种方法来管理内存中的数据时，`System.Collections.Generic`类最有可能满足您的需求。在这一章的开始，我简要地提到了一些由非泛型集合类实现的核心非泛型接口。毫不奇怪，`System.Collections.Generic`名称空间为它们中的许多定义了通用替换。

事实上，您可以找到许多扩展其非泛型对应物的泛型接口。这可能看起来很奇怪；然而，通过这样做，实现类也将支持在它们的非泛型兄弟中找到的遗留功能。比如`IEnumerable<T>`扩展`IEnumerable`。表 10-4 记录了你在使用通用集合类时会遇到的核心通用接口。

**表 10-4. `System.Collections.Generic`类支持的关键接口**

| `System.Collections.Generic` 接口 | 描述 |
| --- | --- |
| `ICollection<T>` | 定义所有泛型集合类型的一般特征（例如，大小、枚举和线程安全）。 |
| `IComparer<T>` | 定义一种与对象进行比较的方式。 |
| `IDictionary<TKey, TValue>` | 允许泛型集合对象使用键值对来表示其内容。 |
| `IEnumerable<T>`/`IAsyncEnumerable<T>` | 返回给定对象的`IEnumerator<T>`接口。`IAsyncEnumerable`（C# 8.0 中的新功能）包含在第十五章中。 |
| `IEnumerator<T>` | 对一般集合启用`foreach`样式的迭代。 |
| `IList<T>` | 提供在对象的顺序列表中添加、移除和索引项的行为。 |
| `ISet<T>` | 为集合的抽象提供基本接口。 |

名称空间还定义了几个实现这些关键接口的类。表 10-5 描述了这个名称空间的一些常用类，它们实现的接口，以及它们的基本功能。

**表 10-5. `System.Collections.Generic`的类别**

| 泛型类 | 支持的关键接口 | 描述 |
| --- | --- | --- |
| `Dictionary<TKey, TValue>` | `ICollection<T>`、`IDictionary<TKey, TValue>`、`IEnumerable<T>` | 这表示键和值的一般集合。 |
| `LinkedList<T>` | `ICollection<T>`，`IEnumerable<T>` | 这代表了一个双向链表。 |
| `List<T>` | `ICollection<T>`、`IEnumerable<T>`、`IList<T>` | 这是一个可动态调整大小的项目顺序列表。 |
| `Queue<T>` | `ICollection`（不是错别字！这是非泛型集合接口。），`IEnumerable<T>` | 这是先进先出列表的一般实现。 |
| `SortedDictionary<TKey, TValue>` | `ICollection<T>`、`IDictionary<TKey, TValue>`、`IEnumerable<T>` | 这是一组排序的键值对的一般实现。 |
| `SortedSet<T>` | `ICollection<T>`、`IEnumerable<T>`、`ISet<T>` | 这表示对象的集合，这些对象按排序顺序维护，没有重复。 |
| `Stack<T>` | `ICollection`（不是错别字！这是非泛型集合接口。），`IEnumerable<T>` | 这是后进先出列表的一般实现。 |

`System.Collections.Generic`名称空间还定义了许多与特定容器协同工作的辅助类和结构。例如，`LinkedListNode<T>`类型表示泛型`LinkedList<T>`中的一个节点，当试图使用不存在的键从容器中获取一个项目时会引发`KeyNotFoundException`异常，等等。请务必查阅 .NET 核心文档来获得关于`System.Collections.Generic`名称空间的全部细节。

无论如何，您的下一个任务是学习如何使用这些通用集合类。但是，在此之前，请允许我举例说明 C# 语言的一个特性（首先在 .NET 3.5），它简化了用数据填充通用（和非通用）收集容器的方式。

### 了解集合初始化语法

在第四章中，你学习了*对象初始化语法*，它允许你在构造的时候设置一个新变量的属性。与此密切相关的是*集合初始化语法*。C# 语言的这一特性使得通过使用与填充基本数组类似的语法来用项目填充许多容器（如`ArrayList`或`List<T>`）成为可能。创建新的名为 `funwithcollectioninitialization` 的 .NET 核心控制台应用。清除`Program.cs`中生成的代码，添加以下`using`语句：

```cs
using System;
using System.Collections;
using System.Collections.Generic;
using System.Drawing;
```

**Note**

您只能将集合初始化语法应用于支持`Add()`方法的类，该方法由`ICollection<T>` / `ICollection`接口形式化。

考虑下面的例子：

```markdown
# 使用集合初始化语法

如果您的容器正在管理一个类集合或一个结构，您可以将对象初始化语法与集合初始化语法结合起来，以生成一些功能代码。您可能还记得第五章中的`Point`类，它定义了两个名为`X`和`Y`的属性。如果您想构建一个通用的`Point`对象的`List<T>`，您可以编写如下代码:

```cs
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

同样，这种语法的好处是您可以节省大量的击键次数。如果您不介意格式，嵌套的花括号可能会变得难以阅读，想象一下如果您没有集合初始化语法，填充下面的`List<T>` of `Rectangle`将需要多少代码。

```cs
List<Rectangle> myListOfRects = new List<Rectangle>
{
  new Rectangle {
    Height = 90, Width = 90,
    Location = new Point { X = 10, Y = 10 }},
  new Rectangle {
    Height = 50,Width = 50,
    Location = new Point { X = 2, Y = 2 }},
};
foreach (var r in myListOfRects)
{
  Console.WriteLine(r);
}
```

## 使用 List<T> 类

创建一个名为`FunWithGenericCollections`的新控制台应用项目。添加一个新文件，命名为`Person.cs`，并添加以下代码(与之前的`Person`类代码相同):

```cs
namespace FunWithGenericCollections
{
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
}
```

清除`Program.cs`中生成的代码，添加以下`using`语句:

```cs
using System;
using System.Collections.Generic;
using FunWithGenericCollections;
```

您将研究的第一个泛型类是`List<T>`，您已经在本章中见过一两次了。在`System.Collections.Generic`命名空间中，`List<T>`类肯定是您最常用的类型，因为它允许您动态地调整容器内容的大小。为了说明这种类型的基本原理，考虑一下您的`Program`类中的以下方法，它利用`List<T>`来操作本章前面显示的一组`Person`对象；您可能还记得这些`Person`对象定义了三个属性(`Age`、`FirstName`和`LastName`)和一个定制的`ToString()`实现:

```cs
static void UseGenericList()
{
  // Make a List of Person objects, filled with
  // collection/object init syntax.
  List<Person> people = new List<Person>()
  {
    new Person {FirstName= "Homer", LastName="Simpson", Age=47},
    new Person {FirstName= "Marge", LastName="Simpson", Age=45},
    new Person {FirstName= "Lisa", LastName="Simpson", Age=9},
    new Person {FirstName= "Bart", LastName="Simpson", Age=8}
  };

  // Print out # of items in List.
  Console.WriteLine("Items in list: {0}", people.Count);

  // Enumerate over list.
  foreach (Person p in people)
  {
    Console.WriteLine(p);
  }

  // Insert a new person.
  Console.WriteLine("\n->Inserting new person.");
  people.Insert(2, new Person { FirstName = "Maggie", LastName = "Simpson", Age = 2 });
  Console.WriteLine("Items in list: {0}", people.Count);

  // Copy data into a new array.
  Person[] arrayOfPeople = people.ToArray();
  foreach (Person p in arrayOfPeople)
  {
    Console.WriteLine("First Names: {0}", p.FirstName);
  }
}
```

这里，您使用集合初始化语法用对象填充您的`List<T>`，作为多次调用`Add()`的简写符号。在打印出集合中的条目数量(以及枚举每个条目)之后，调用`Insert()`。如您所见，`Insert()`允许您在指定的索引处将一个新项目插入到`List<T>`中。

最后，注意对`ToArray()`方法的调用，它基于原始`List<T>`的内容返回一个`Person`对象的数组。从此数组中，使用数组的索引器语法再次循环遍历这些项。如果从顶级语句中调用此方法，将得到以下输出:

```cs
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

`List<T>`类定义了许多感兴趣的额外成员，所以请务必查阅文档以获得更多信息。接下来，让我们看看几个更通用的集合，具体来说就是`Stack<T>`、`Queue<T>`和`SortedSet<T>`。这将使您能够很好地理解关于如何保存自定义应用数据的基本选择。

## 使用 Stack<T> 类

`Stack<T>`类表示使用后进先出方式维护项目的集合。如您所料，`Stack<T>`定义了名为`Push()`和`Pop()`的成员来将项目放入堆栈或从堆栈中移除项目。下面的方法创建了一个`Person`对象的堆栈:
```

# 泛型集合的使用

## 使用泛型栈

```cs
static void UseGenericStack()
{
  Stack<Person> stackOfPeople = new();
  stackOfPeople.Push(new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 });
  stackOfPeople.Push(new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 });
  stackOfPeople.Push(new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 });

  // Now look at the top item, pop it, and look again.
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

在这里，您构建了一个包含三个人的堆栈，按照他们名字的顺序添加:Homer、Marge 和 Lisa。当你窥视堆栈时，你总是首先看到顶部的对象；因此，对`Peek()`的第一次调用揭示了第三个`Person`对象。在一系列的`Pop()`和`Peek()`调用之后，堆栈最终清空，此时额外的`Peek()`和`Pop()`调用引发一个系统异常。您可以在这里看到它的输出:

```cs
***** Fun with Generic Collections *****
First person is: Name: Lisa Simpson, Age: 9
Popped off Name: Lisa Simpson, Age: 9

First person is: Name: Marge Simpson, Age: 45
Popped off Name: Marge Simpson, Age: 45

First person item is: Name: Homer Simpson, Age: 47
Popped off Name: Homer Simpson, Age: 47

Error! Stack empty

.
```

### 使用队列类

队列是确保以先进先出的方式访问项目的容器。可悲的是，我们人类整天都在排队:在银行排队，在电影院排队，在早晨的咖啡馆排队。当您需要建立一个场景模型，在这个场景中，项目是按照先来先服务的原则处理的，您会发现`Queue<T>`类符合这个要求。除了被支持的接口所提供的功能外，`Queue`还定义了表 10-6 中所示的关键成员。

表 10-6。`Queue<T>`类型的成员

| 选择队列成员 | 生命的意义 |
| --- | --- |
| `Dequeue()` | 移除并返回`Queue<T>`开头的对象 |
| `Enqueue()` | 将一个对象添加到`Queue<T>`的末尾 |
| `Peek()` | 返回`Queue<T>`开头的对象，但不删除它 |

现在让我们将这些方法付诸实践。您可以再次利用您的`Person`类，构建一个`Queue<T>`对象来模拟排队等候点咖啡的人群。

```cs
static void UseGenericQueue()
{
  // Make a Q with three people.
  Queue<Person> peopleQ = new();
  peopleQ.Enqueue(new Person {FirstName= "Homer", LastName="Simpson", Age=47});
  peopleQ.Enqueue(new Person {FirstName= "Marge", LastName="Simpson", Age=45});
  peopleQ.Enqueue(new Person {FirstName= "Lisa", LastName="Simpson", Age=9});

  // Peek at first person in Q.
  Console.WriteLine("{0} is first in line!", peopleQ.Peek().FirstName);

  // Remove each person from Q.
  GetCoffee(peopleQ.Dequeue());
  GetCoffee(peopleQ.Dequeue());
  GetCoffee(peopleQ.Dequeue());
  // Try to de-Q again?
  try
  {
    GetCoffee(peopleQ.Dequeue());
  }
  catch(InvalidOperationException e)
  {
    Console.WriteLine("Error! {0}", e.Message);
  }
  //Local helper function
  static void GetCoffee(Person p)
  {
    Console.WriteLine("{0} got coffee!", p.FirstName);
  }
}
```

这里，您使用`Enqueue()`方法将三个项目插入到`Queue<T>`类中。对`Peek()`的调用允许您查看(但不能删除)当前在`Queue`中的第一个项目。最后，对`Dequeue()`的调用从行中删除项目，并将其发送到`GetCoffee()`辅助函数进行处理。请注意，如果试图从空队列中移除项，将会引发运行时异常。以下是调用此方法时收到的输出:

```cs
***** Fun with Generic Collections *****
Homer is first in line!
Homer got coffee!
Marge got coffee!
Lisa got coffee!
Error! Queue empty.
```

### 使用 SortedSet 类

`SortedSet<T>`类很有用，因为它能自动确保在插入或删除项目时对集合中的项目进行排序。然而，你确实需要通过传入一个实现通用`IComparer<T>`接口的对象作为构造函数参数，准确地通知`SortedSet<T>`类*你希望它如何*排序对象。

首先创建一个名为`SortPeopleByAge`的新类，它实现了`IComparer<T>`，其中`T`的类型是`Person`。回想一下，这个接口定义了一个名为`Compare()`的方法，在这个方法中，您可以编写任何需要进行比较的逻辑。下面是该类的一个简单实现:

```cs
using System.Collections.Generic;

namespace FunWithGenericCollections
{
  class SortPeopleByAge : IComparer<Person>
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
}
```

现在添加以下演示使用`SortedSet<Person>`的新方法:

```cs
static void UseSortedSet()
{
  // Make some people with different ages.
  SortedSet<Person> setOfPeople = new SortedSet<Person>(new SortPeopleByAge())
  {
    new Person {FirstName= "Homer", LastName="Simpson", Age=47},
    new Person {FirstName= "Marge", LastName="Simpson", Age=45},
    new Person {FirstName= "Lisa", LastName="Simpson", Age=9},
    new Person {FirstName= "Bart", LastName="Simpson", Age=8}
  };

  // Note the items are sorted by age!
  foreach (Person p in setOfPeople)
  {
    Console.WriteLine(p);
  }
    Console.WriteLine();

  // Add a few new people, with various ages.
  setOfPeople.Add(new Person { FirstName = "Saku", LastName = "Jones", Age = 1 });
  setOfPeople.Add(new Person { FirstName = "Mikko", LastName = "Jones", Age = 32 });

  // Still sorted by age!
  foreach (Person p in setOfPeople)
  {
    Console.WriteLine(p);
  }
}
```

当您运行应用时，对象列表现在总是基于`Age`属性的值进行排序，而不管您插入或移除对象的顺序。

```cs
***** Fun with Generic Collections *****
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

## 使用字典类

另一个方便的泛型集合是`Dictionary<TKey,TValue>`类型，它允许您保存任意数量的对象，这些对象可以通过一个惟一的键来引用。因此，您可以使用唯一的文本键(例如，“给我第二个对象”)，而不是使用数字标识符从`List<T>`获取项目(例如，“给我我键入为 Homer 的对象”)。

像其他集合对象一样，您可以通过手动调用通用的`Add()`方法来填充一个`Dictionary<TKey,TValue>`。但是，您也可以使用集合初始化语法填充一个`Dictionary<TKey,TValue>`。请注意，在填充这个集合对象时，键名必须是唯一的。如果多次错误地指定了同一个键，将会收到运行时异常。

考虑以下用各种对象填充`Dictionary<K,V>`的方法。注意，当您创建`Dictionary<TKey,TValue>`对象时，您指定键类型(`TKey`)和底层对象类型(`TValue`)作为构造函数参数。在这个例子中，您使用一个`string`数据类型作为键，使用一个`Person`类型作为值。另请注意，您可以将对象初始化语法与集合初始化语法结合使用。

```cs
private static void UseDictionary()
{
    // Populate using Add() method
    Dictionary<string, Person> peopleA = new Dictionary<string, Person>();
    peopleA.Add("Homer", new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 });
    peopleA.Add("Marge", new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 });
    peopleA.Add("Lisa", new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 });

    // Get Homer.
    Person homer = peopleA["Homer"];
    Console.WriteLine(homer);

    // Populate with initialization syntax.
    Dictionary<string, Person> peopleB = new Dictionary<string, Person>()
    {
        { "Homer", new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 } },
        { "Marge", new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 } },
        { "Lisa", new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 } }
    };

    // Get Lisa.
    Person lisa = peopleB["Lisa"];
    Console.WriteLine(lisa);
}
```

也可以使用特定于这种类型容器的相关初始化语法来填充`Dictionary<TKey,TValue>`(毫不奇怪地称为`字典初始化`)。类似于前面代码示例中用于填充`personB`对象的语法，您仍然为集合对象定义一个初始化范围；但是，您可以使用索引器来指定键，并将其分配给新对象，如下所示:

```cs
// Populate with dictionary initialization syntax.
Dictionary<string, Person> peopleC = new Dictionary<string, Person>()
{
    ["Homer"] = new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 },
    ["Marge"] = new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 },
    ["Lisa"] = new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 }
};
```

## System.Collections.ObjectModel 命名空间

既然您已经理解了如何使用主要的泛型类，我们将简要地研究一个额外的以集合为中心的名称空间，`System.Collections.ObjectModel`。这是一个相对较小的名称空间，包含少量的类。表 10-7 记录了你最应该知道的两个类别。

表 10-7. `System.Collections.ObjectModel`的有用成员

| System.Collections.ObjectModel 类型 | 生命的意义 |
| --- | --- |
| `ObservableCollection<T>` | 表示一个动态数据集合，该集合在添加项、移除项或刷新整个列表时提供通知 |
| `ReadOnlyObservableCollection<T>` | 表示只读版本的`ObservableCollection<T>` |

`ObservableCollection<T>`类是有用的，因为当它的内容以某种方式改变时，它能够通知外部对象(正如您可能猜到的，使用`ReadOnlyObservableCollection<T>`类似，但本质上是只读的)。

### 使用 ObservableCollection

# ObservableCollection 与自定义泛型方法

创建一个名为 `FunWithObservableCollections` 的新控制台应用项目，并将名称空间 `System.Collections.ObjectModel` 导入到初始 C# 代码文件中。在许多方面，使用 `ObservableCollection<T>` 与使用 `List<T>` 是相同的，因为这两个类实现了相同的核心接口。`ObservableCollection<T>` 类的独特之处在于它支持一个名为 `CollectionChanged` 的事件。每当插入新项、移除(或重新定位)当前项或修改整个集合时，都会触发此事件。

像任何事件一样，`CollectionChanged` 是根据委托定义的，在本例中是 `NotifyCollectionChangedEventHandler`。这个委托可以调用任何以一个对象作为第一个参数，以一个 `NotifyCollectionChangedEventArgs` 作为第二个参数的方法。考虑下面的代码，它填充了一个包含 `Person` 对象的可观察集合，并连接了 `CollectionChanged` 事件:

```cs
using System;
using System.Collections.ObjectModel;
using System.Collections.Specialized;
using FunWithObservableCollections;

// Make a collection to observe
//and add a few Person objects.
ObservableCollection<Person> people = new ObservableCollection<Person>()
{
  new Person{ FirstName = "Peter", LastName = "Murphy", Age = 52 },
  new Person{ FirstName = "Kevin", LastName = "Key", Age = 48 },
};

// Wire up the CollectionChanged event.
people.CollectionChanged += people_CollectionChanged;

static void people_CollectionChanged(object sender,
    System.Collections.Specialized.NotifyCollectionChangedEventArgs e)
{
  throw new NotImplementedException();
}
```

传入的 `NotifyCollectionChangedEventArgs` 参数定义了两个重要的属性，`OldItems` 和 `NewItems`，这将为您提供一个列表，其中列出了事件触发前集合中的当前项目以及变更中涉及的新项目。但是，您只希望在正确的情况下检查这些列表。回想一下，当添加、删除、重定位或重置项目时，会触发 `CollectionChanged` 事件。要发现这些动作中的哪一个触发了事件，您可以使用 `NotifyCollectionChangedEventArgs` 的 `Action` 属性。可以针对 `NotifyCollectionChangedAction` 枚举的以下任何成员测试 `Action` 属性:

```cs
public enum NotifyCollectionChangedAction
{
  Add = 0,
  Remove = 1,
  Replace = 2,
  Move = 3,
  Reset = 4,
}
```

下面是一个 `CollectionChanged` 事件处理程序的实现，当一个项目被插入到集合中或从集合中删除时，它将遍历旧的和新的集合(注意 `System.Collections.Specialized` 的 `using`):

```cs
using System.Collections.Specialized;
...
static void people_CollectionChanged(object sender,
  NotifyCollectionChangedEventArgs e)
{
  // What was the action that caused the event?
  Console.WriteLine("Action for this event: {0}", e.Action);

  // They removed something.
  if (e.Action == NotifyCollectionChangedAction.Remove)
  {
    Console.WriteLine("Here are the OLD items:");
    foreach (Person p in e.OldItems)
    {
      Console.WriteLine(p.ToString());
    }
    Console.WriteLine();
  }

  // They added something.
  if (e.Action == NotifyCollectionChangedAction.Add)
  {
    // Now show the NEW items that were inserted.
    Console.WriteLine("Here are the NEW items:");
    foreach (Person p in e.NewItems)
    {
      Console.WriteLine(p.ToString());
    }
  }
}
```

现在，更新您的调用代码来添加和移除一个项目。

```cs
// Now add a new item.
people.Add(new Person("Fred", "Smith", 32));
// Remove an item.
people.RemoveAt(0);
```

当您运行该程序时，您将看到类似如下的输出:

```cs
Action for this event: Add
Here are the NEW items:
Name: Fred Smith, Age: 32

Action for this event: Remove
Here are the OLD items:
Name: Peter Murphy, Age: 52
```

这就结束了对各种以集合为中心的名称空间的检查。作为本章的总结，现在您将研究如何构建自己的自定义泛型方法和自定义泛型类型。

## 创建自定义泛型方法

虽然大多数开发人员通常使用基类库中的现有泛型类型，但也可以构建自己的泛型成员和自定义泛型类型。让我们看看如何将自定义泛型合并到您自己的项目中。第一步是构建一个通用的交换方法。首先创建一个名为 `CustomGenericMethods` 的新控制台应用。

当您构建自定义泛型方法时，您实现了传统方法重载的增压版本。在第二章中，你学到了重载是定义一个方法的多个版本的行为，这些版本在参数的数量或类型上有所不同。

虽然重载在面向对象语言中是一个有用的特性，但有一个问题是，你很容易用大量本质上做同样事情的方法来结束。例如，假设您需要构建一些方法，这些方法可以使用一个简单的交换例程来交换两段数据。您可以从创建一个新的静态类开始，使用一个可以操作整数的方法，如下所示:

```cs
using System;
namespace CustomGenericMethods
{
  static class SwapFunctions
  {
    // Swap two integers.
    static void Swap(ref int a, ref int b)
    {
      int temp = a;
      a = b;
      b = temp;
    }
  }
}
```

目前为止，一切顺利。但是现在假设您还需要交换两个 `Person` 对象；这需要创作一个新版本的 `Swap()`。

```cs
// Swap two Person objects.
static void Swap(ref Person a, ref Person b)
{
  Person temp = a;
  a = b;
  b = temp;
}
```

毫无疑问，你可以看到这将走向何方。如果你还需要交换浮点数、位图、汽车、按钮等。，您将不得不构建更多的方法，这将成为维护的噩梦。你可以构建一个操作 `object` 参数的单一(非泛型)方法，但是你会面临你在本章前面检查过的所有问题，包括装箱、拆箱、缺乏类型安全、显式强制转换等等。

每当你有一组重载的方法，它们只有传入的参数不同，这是你的线索，泛型可以让你的生活更容易。考虑下面的通用 `Swap<T>()` 方法，它可以交换任意两个 `T`:

## 泛型方法

```cs
// This method will swap any two items.
// as specified by the type parameter <T>.
static void Swap<T>(ref T a, ref T b)
{
  Console.WriteLine("You sent the Swap() method a {0}", typeof(T));
  T temp = a;
  a = b;
  b = temp;
}
```

请注意，泛型方法是如何通过在方法名之后、参数列表之前指定类型参数来定义的。这里，您声明了`Swap<T>()`方法可以对任意两个类型为`<T>`的参数进行操作。为了增加一点趣味，您还可以使用 C# 的`typeof()`操作符将所提供的占位符的类型名称打印到控制台。现在考虑下面的调用代码，它交换整数和字符串:

```cs
Console.WriteLine("***** Fun with Custom Generic Methods *****\n");

// Swap 2 ints.
int a = 10, b = 90;
Console.WriteLine("Before swap: {0}, {1}", a, b);
SwapFunctions.Swap<int>(ref a, ref b);
Console.WriteLine("After swap: {0}, {1}", a, b);
Console.WriteLine();

// Swap 2 strings.
string s1 = "Hello", s2 = "There";
Console.WriteLine("Before swap: {0} {1}!", s1, s2);
SwapFunctions.Swap<string>(ref s1, ref s2);
Console.WriteLine("After swap: {0} {1}!", s1, s2);

Console.ReadLine();
```

输出如下所示:

```cs
***** Fun with Custom Generic Methods *****
Before swap: 10, 90
You sent the Swap() method a System.Int32
After swap: 90, 10

Before swap: Hello There!
You sent the Swap() method a System.String
After swap: There Hello!
```

这种方法的主要好处是您只需要维护一个版本的`Swap<T>()`,但是它可以以类型安全的方式对给定类型的任意两个项目进行操作。更好的是，基于栈的项留在栈上，而基于堆的项留在堆上！

### 类型参数的推断

当您调用泛型方法(如`Swap<T>`)时，如果(且仅当)泛型方法需要参数，您可以选择省略类型参数，因为编译器可以根据成员参数推断类型参数。例如，您可以通过在顶级语句中添加以下代码来交换两个`System.Boolean`值:

```cs
// Compiler will infer System.Boolean.
bool b1 = true, b2 = false;
Console.WriteLine("Before swap: {0}, {1}", b1, b2);
SwapFunctions.Swap(ref b1, ref b2);
Console.WriteLine("After swap: {0}, {1}", b1, b2);
```

即使编译器可以根据用于声明`b1`和`b2`的数据类型发现正确的类型参数，您也应该养成总是显式指定类型参数的习惯。

```cs
SwapFunctions.Swap<bool>(ref b1, ref b2);
```

这让你的程序员同事清楚，这个方法确实是通用的。此外，只有当泛型方法至少有一个参数时，类型参数的推断才有效。例如，假设您的`Program`类中有以下泛型方法:

```cs
static void DisplayBaseClass<T>()
{
  // BaseType is a method used in reflection,
  // which will be examined in Chapter 17
  Console.WriteLine("Base class of {0} is: {1}.", typeof(T), typeof(T).BaseType);
}
```

在这种情况下，您必须在调用时提供类型参数。

```cs
...
// Must supply type parameter if
// the method does not take params.
DisplayBaseClass<int>();
DisplayBaseClass<string>();

// Compiler error! No params? Must supply placeholder!
// DisplayBaseClass();
Console.ReadLine();
```

当然，泛型方法不需要像这些例子中那样是静态的。非泛型方法的所有规则和选项也适用。

## 创建自定义泛型结构和类

现在，您已经了解了如何定义和调用泛型方法，是时候将注意力转向在名为 GenericPoint 的新控制台应用项目中构造泛型结构了(构建泛型类的过程是相同的)。假设您已经构建了一个通用的`Point`结构，它支持单个类型参数，该参数表示( *x，y* )坐标的底层存储。然后调用者可以创建如下的`Point<T>`类型:

```cs
// Point using ints.
Point<int> p = new Point<int>(10, 10);

// Point using double.
Point<double> p2 = new Point<double>(5.4, 3.3);

// Point using strings.
Point<string> p3 = new Point<string>(""",""3"");
```

使用字符串创建一个点乍一看可能有点奇怪，但是考虑一下虚数的情况。那么使用字符串表示一个点的值`X`和`Y`可能是有意义的。无论如何，它展示了泛型的力量。这里是`Point<T>`的完整定义:

```cs
namespace GenericPoint
{
  // A generic Point structure.
  public struct Point<T>
  {
    // Generic state data.
    private T _xPos;
    private T _yPos;

    // Generic constructor.
    public Point(T xVal, T yVal)
    {
      _xPos = xVal;
      _yPos = yVal;
    }

    // Generic properties.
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
}
```

如您所见，`Point<T>`在字段数据的定义、构造函数参数和属性定义中利用了它的类型参数。

### 具有泛型的默认值表达式

随着泛型的引入，C# `default`关键字被赋予了双重身份。除了在`switch`构造中使用之外，它还可以用于将类型参数设置为默认值。这很有帮助，因为泛型类型事先不知道实际的占位符，这意味着它不能安全地假定默认值是什么。类型参数的默认值如下:

*   数值的默认值为`0`。

*   引用类型有一个默认值`null`。

*   结构的字段被设置为`0`(对于值类型)或`null`(对于引用类型)。

要重置`Point<T>`的实例，您可以直接将`X`和`Y`的值设置为`0`。这假定调用者将只提供数字数据。那`string`版本呢？这就是`default(T)`语法派上用场的地方。`default`关键字将变量重置为该变量数据类型的默认值。如下添加一个名为`ResetPoint()`的方法:

# 约束类型参数

如本章所示，任何泛型项都至少有一个类型参数，您需要在与泛型类型或成员交互时指定该类型参数。仅这一点就允许您构建一些类型安全的代码；但是，您也可以使用`where`关键字来非常具体地说明给定的类型参数应该是什么样子。

使用该关键字，可以向给定的类型参数添加一组约束，C# 编译器将在编译时检查这些约束。具体来说，你可以约束一个类型参数，如表 10-8 所述。

表 10-8。泛型类型参数的可能约束

| 通用约束 | 生命的意义 |
| --- | --- |
| `where T : struct` | 类型参数`<T>`在其继承链中必须有`System.ValueType`（即`<T>`必须是一个结构）。 |
| `where T : class` | 类型参数`<T>`的继承链中不能有`System.ValueType`（即`<T>`必须是引用类型）。 |
| `where T : new()` | 类型参数`<T>`必须有默认的构造函数。如果您的泛型类型必须创建类型参数的实例，这将很有帮助，因为您无法假定自己知道自定义构造函数的格式。请注意，在多约束类型中，该约束必须列在最后。 |
| `where T : NameOfBaseClass` | 类型参数`<T>`必须从`NameOfBaseClass`指定的类中派生。 |
| `where T : NameOfInterface` | 类型参数`<T>`必须实现`NameOfInterface`指定的接口。您可以用逗号分隔的列表分隔多个接口。 |

除非您需要构建一些极其类型安全的自定义集合，否则您可能永远不需要在 C# 项目中使用`where`关键字。不管怎样，下面几个（部分）代码示例说明了如何使用`where`关键字。

### 使用 where 关键字的示例

首先假设您已经创建了一个自定义泛型类，并且希望确保类型参数有一个默认的构造函数。当自定义泛型类需要创建`T`的实例时，这可能是有用的，因为默认构造函数是所有类型可能共有的唯一构造函数。同样，以这种方式约束`T`可以让您获得编译时检查；如果`T`是一个引用类型，程序员记得在类定义中重定义默认构造函数（您可能记得当您定义自己的构造函数时，默认构造函数在类中被移除了）。

```cs
// MyGenericClass derives from object, while
// contained items must have a default ctor.
public class MyGenericClass<T> where T : new()
{
  ...
}
```

注意，`where`子句指定了哪个类型参数被约束，后面跟着一个冒号操作符。在冒号操作符之后，您列出了每个可能的约束（在本例中，是一个默认的构造函数）。这是另一个例子：

```cs
// MyGenericClass derives from object, while
// contained items must be a class implementing IDrawable
// and must support a default ctor.
public class MyGenericClass<T> where T : class, IDrawable, new()
{
  ...
}
```

在这种情况下，`T`有三个要求。它必须是引用类型（不是结构），用`class`标记。第二，`T`必须实现`IDrawable`接口。第三，它还必须有一个默认的构造函数。多个约束列在逗号分隔的列表中；然而，你应该知道`new()`约束必须总是列在最后！因此，下面的代码不会编译：

```cs
// ERROR! new() constraint must be last!
public class MyGenericClass<T> where T : new(), class, IDrawable
{
  ...
}
```

现在，让我们看看如何使用`where`关键字来约束一个方法的类型参数。假设您有一个名为`PrintIfComparable<T>`的静态方法，它接受一个`T`类型的参数，并尝试将其与另一个`T`类型的参数进行比较。为了确保`T`是可比较的，您可以约束它必须实现`IComparable`接口。

```csharp
static void PrintIfComparable<T>(T item1, T item2) where T : IComparable
{
  if (item1.CompareTo(item2) > 0)
  {
    Console.WriteLine("{0} is greater than {1}", item1, item2);
  }
  else
  {
    Console.WriteLine("{0} is less than or equal to {1}", item1, item2);
  }
}
```

通过添加`where T : IComparable`约束，编译器现在知道`T`类型的任何参数都保证实现了`IComparable`接口，因此可以安全地调用`CompareTo`方法。如果没有这个约束，编译器将报错，因为它无法保证`T`具有`CompareTo`方法。

最后，让我们看一个更复杂的例子，其中约束了多个类型参数。假设您有一个名为`Swap<T, U>`的方法，它交换两个变量的值。为了确保`T`和`U`是相同的类型，您可以使用一个类型参数来约束另一个。

```csharp
static void Swap<T>(ref T a, ref T b)
{
  T temp = a;
  a = b;
  b = temp;
}
```

在这个例子中，`Swap`方法只接受一个类型参数`T`，并确保两个参数都是相同的类型。如果您尝试传递两个不同类型的变量，编译器将报错。

```csharp
int x = 10;
double y = 3.14;
Swap(ref x, ref y); // 编译错误！无法将类型“double”转换为“int”。
```

通过使用泛型和约束，您可以创建既灵活又类型安全的代码。`where`关键字是实现这一点的关键工具，它允许您在编译时强制执行类型参数的规则，从而减少运行时错误并提高代码的可靠性。

# 泛型约束

```cs
// Error! new() constraint must be listed last!
public class MyGenericClass<T> where T : new(), class, IDrawable
{
  ...
}
```

如果您曾经创建了一个指定多个类型参数的定制泛型集合类，那么您可以使用单独的`where`子句为每个类型参数指定一组唯一的约束。

```cs
// <K> must extend SomeBaseClass and have a default ctor,
// while <T> must be a structure and implement the
// generic IComparable interface.
public class MyGenericClass<K, T> where K : SomeBaseClass, new()
  where T : struct, IComparable<T>
{
  ...
}
```

您很少会遇到需要构建完整的自定义泛型集合类的情况；然而，您也可以在泛型方法上使用`where`关键字。例如，如果您想要指定您的泛型`Swap<T>()`方法只能在结构上操作，您将像这样更新该方法：

```cs
// This method will swap any structure, but not classes.
static void Swap<T>(ref T a, ref T b) where T : struct
{
  ...
}
```

注意，如果您以这种方式约束`Swap()`方法，您将不再能够交换`string`对象（如示例代码所示），因为`string`是一个引用类型。

## 缺乏对运算符的约束

在本章结束时，我想对泛型方法和约束再做一点评论。您可能会惊讶地发现，在创建泛型方法时，如果应用任何 C# 操作符（`+`、`-`、`*`、`==`等），都会出现编译器错误。例如，想象一下一个可以对泛型类型进行加、减、乘、除的类有多有用。

```cs
// Compiler error! Cannot apply
// operators to type parameters!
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

不幸的是，前面的`BasicMath`类无法编译。虽然这看起来是一个主要的限制，但是你需要记住泛型是通用的。当然，数值数据可以使用 C# 的二元运算符。然而，为了便于讨论，如果`<T>`是一个定制类或结构类型，编译器可以假设该类支持`+`、`-`、`*`和`/`操作符。理想情况下，C# 允许泛型类型受支持的运算符约束，如下例所示：

```cs
// Illustrative code only!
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

唉，当前版本的 C# 不支持运算符约束。然而，通过定义一个支持这些操作符的接口（C# 接口可以定义操作符！）来达到预期的效果是可能的（尽管这需要更多的工作！），然后指定泛型类的接口约束。无论如何，这总结了本书对构建定制泛型类型的初步看法。在第十二章中，我将在研究委托类型时再次提起泛型的话题。

## 摘要

本章从检查`System.Collections`和`System.Collections.Specialized`的非泛型集合类型开始，包括与许多非泛型容器相关的各种问题，包括缺乏类型安全性以及装箱和取消装箱操作的运行时开销。如上所述，由于这些原因，现代 .NET 程序通常会利用`System.Collections.Generic`和`System.Collections.ObjectModel`中的通用集合类。

正如您所看到的，泛型项允许您指定占位符（类型参数），这些占位符是您在对象创建（或调用，在泛型方法的情况下）时指定的。虽然您通常会简单地使用 .NET 基础类库，您也将能够创建自己的泛型类型（和泛型方法）。当您这样做时，您可以选择指定任意数量的约束（使用`where`关键字）来提高类型安全级别，并确保您对保证展示某些基本功能的*已知数量*的类型执行操作。

最后要注意的是，记住泛型出现在 .NET 基础类库。在这里，您特别关注了泛型集合。然而，当您阅读本书的剩余部分时（当您按照自己的方式深入平台时），您肯定会发现泛型类、结构和委托位于给定的名称空间中。同样，要注意非泛型类的泛型成员！