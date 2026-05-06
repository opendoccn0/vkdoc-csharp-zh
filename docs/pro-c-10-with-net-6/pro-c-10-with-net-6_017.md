# 包含集合类的命名空间数量

与简单的 C# 数组不同，集合类被设计为在插入或移除项时能够动态调整自身大小。此外，许多集合类提供了更高的类型安全性，并经过高度优化，能以内存高效的方式处理所包含的数据。在阅读本章时，你会很快注意到集合类可分为两大类。

- **非泛型集合**（主要位于 `System.Collections` 命名空间）
- **泛型集合**（主要位于 `System.Collections.Generic` 命名空间）

非泛型集合通常设计为对 `System.Object` 类型进行操作，因此是松散类型的容器（不过，某些非泛型集合仅对特定类型的数据进行操作，例如 `string` 对象）。相比之下，泛型集合的类型安全性要高得多，因为你在创建时必须指定它们所包含的“类型中的类型”。正如你将看到的，任何泛型项的显著标志是带有尖括号的“类型参数”（例如 `List<T>`）。稍后在本章中，你将详细了解泛型（包括它们提供的诸多好处）。现在，让我们先来研究 `System.Collections` 和 `System.Collections.Specialized` 命名空间中的一些关键非泛型集合类型。

## `System.Collections` 命名空间

当 .NET 平台首次发布时，程序员经常使用 `System.Collections` 命名空间中的非泛型集合类，该命名空间包含一组用于管理和组织大量内存数据的类。表 10-1 列出了该命名空间中一些较常用的集合类及其实现的核心接口。

**表 10-1.** `System.Collections` 中的有用类型

| 类 | 含义 | 实现的关键接口 |
|-------|-----------------|---------------------------|
| `ArrayList` | 表示按顺序排列的动态大小对象集合 | `IList`、`ICollection`、`IEnumerable` 和 `ICloneable` |
| `BitArray` | 管理一个紧凑的位值数组，这些位值表示为布尔值，其中 `true` 表示位为开（1），`false` 表示位为关（0） | `ICollection`、`IEnumerable` 和 `ICloneable` |
| `Hashtable` | 表示基于键的哈希码组织的键值对集合 | `IDictionary`、`ICollection`、`IEnumerable` 和 `ICloneable` |
| `Queue` | 表示标准的先进先出 (FIFO) 对象集合 | `ICollection`、`IEnumerable` 和 `ICloneable` |
| `SortedList` | 表示按键排序并可通过键和索引访问的键值对集合 | `IDictionary`、`ICollection`、`IEnumerable` 和 `ICloneable` |
| `Stack` | 一个后进先出 (LIFO) 堆栈，提供推入、弹出（和查看）功能 | `ICollection`、`IEnumerable` 和 `ICloneable` |

这些集合类实现的接口为了解其整体功能提供了巨大帮助。表 10-2 记录了这些关键接口的整体性质，其中一些接口你在[第 8 章](https://doi.org/10.1007/978-1-4842-7869-7_8)中已经亲手使用过。

**表 10-2.** `System.Collections` 类支持的关键接口

| 接口 | 含义 |
|-----------|-----------------|
| `ICollection` | 为所有非泛型集合类型定义通用特性（例如大小、枚举和线程安全性） |
| `ICloneable` | 允许实现对象向调用方返回自身的副本 |
| `IDictionary` | 允许非泛型集合对象使用键值对表示其内容 |
| `IEnumerable` | 返回一个实现 `IEnumerator` 接口的对象（参见下一个表项） |
| `IEnumerator` | 启用对集合项的 `foreach` 样式迭代 |
| `IList` | 提供在对象的顺序列表中添加、移除和索引项的行为 |

## 示例说明：使用 `ArrayList`



根据您的经验，您可能已经直接使用过（或实现过）一些经典数据结构，例如栈、队列和列表。如果您尚未接触过，我将在本章稍后介绍它们的泛型对应类型时，进一步说明它们之间的区别。

在此之前，这里有一个使用`ArrayList`对象的示例代码：

```csharp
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

请注意，您可以动态添加（或移除）元素，容器会自动相应地调整大小。

正如您所料，`ArrayList`类除了`Count`属性和`AddRange()`、`Add()`方法之外，还有许多有用的成员，请务必查阅.NET Core 文档以获取完整详情。与此相关的是，`System.Collections`中的其他类（`Stack`、`Queue`等）在.NET Core 帮助系统中也有完整的文档说明。

然而，需要指出的是，您的大多数.NET Core 项目很可能*不会*使用`System.Collections`命名空间中的集合类！可以肯定的是，如今更常见的是使用`System.Collections.Generic`命名空间中的泛型对应类。鉴于此，我将不再评论（或提供代码示例）`System.Collections`中剩余的非泛型类。

## `System.Collections.Specialized`命名空间概览

`System.Collections`并不是唯一包含非泛型集合类的.NET Core 命名空间。`System.Collections.Specialized`命名空间定义了一些（请允许我重复）专门的集合类型。表 10-3 记录了此特定集合中心命名空间中一些更有用的类型，所有这些类型都是非泛型的。

**表 10-3.** `System.Collections.Specialized` 中有用的类

| `System.Collections.Specialized` 类型 | 用途说明 |
| :--- | :--- |
| `HybridDictionary` | 此类通过`ListDictionary`实现`IDictionary`，当集合较小时使用，当集合变大时切换到`Hashtable`。 |
| `ListDictionary` | 当您需要管理少量（十个左右）且可能随时间变化的项目时，此类非常有用。它使用单向链表来维护其数据。 |
| `StringCollection` | 此类为管理大量字符串数据提供了一种优化方式。 |
| `BitVector32` | 此类提供了一个简单的结构，用于在 32 位内存中存储布尔值和小整数。 |

除了这些具体的类类型之外，此命名空间还包含许多额外的接口和抽象基类，您可以将它们用作创建自定义集合类的起点。虽然这些“专门”类型在某些情况下可能正是您的项目所需，但我不会在此讨论它们的用法。同样，在许多情况下，您可能会发现`System.Collections.Generic`命名空间提供了具有类似功能且具有额外好处的类。

**注意：** .NET Core 基类库中还有另外两个以集合为中心的命名空间（`System.Collections.ObjectModel`和`System.Collections.Concurrent`）。在您熟悉泛型主题之后，本章稍后将介绍前一个命名空间。`System.Collections.Concurrent`提供了非常适合多线程环境的集合类（关于多线程的信息，请参见第 15 章）。



