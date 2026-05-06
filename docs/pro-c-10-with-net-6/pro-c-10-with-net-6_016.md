# 集合与泛型

使用 .NET Core 平台创建的任何应用程序都需要处理在内存中维护和操作一组数据点的问题。这些数据点可以来自各种位置，包括关系数据库、本地文本文件、XML 文档、Web 服务调用，或者可能是用户提供的输入。

当 .NET 平台首次发布时，程序员经常使用 `System.Collections` 命名空间的类来存储和交互应用程序中使用的数据位。在 .NET 2.0 中，C# 编程语言得到了增强，支持一项称为*泛型*的特性；随着这一变化，基类库中引入了一个新的命名空间：`System.Collections.Generic`。

本章将为您概述 .NET Core 基类库中各种集合（泛型和非泛型）命名空间和类型。正如您将看到的，泛型容器通常比其非泛型对应物更受青睐，因为它们通常提供更好的类型安全性和性能优势。在您学习了如何创建和操作框架中的泛型项之后，本章的其余部分将探讨如何构建您自己的泛型方法和泛型类型。在此过程中，您将了解*约束*（以及相应的 C# `where` 关键字）的作用，它允许您构建极其类型安全的类。

## 集合类的动机

您可以用来保存应用程序数据的最原始容器无疑是数组。正如您在[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中所见，C# 数组允许您定义一组固定上限的相同类型项（包括 `System.Object` 数组，它本质上表示任何类型数据的数组）。同样从[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中回顾，所有 C# 数组变量从 `System.Array` 类中获得了大量功能。通过快速回顾，考虑以下代码，它创建了一个文本数据数组并以各种方式操作其内容：

```csharp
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
```

© Andrew Troelsen, Phil Japikse 2022
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_10`](https://doi.org/10.1007/978-1-4842-7869-7_10#DOI)

```csharp
Console.WriteLine();

// Reverse the array and print again.
Array.Reverse(strArray);
foreach (string s in strArray)
{
    Console.WriteLine("Array Entry: {0}", s);
}
Console.ReadLine();
```

虽然基本数组对于管理少量固定大小的数据很有用，但很多时候您需要更灵活的数据结构，例如动态增长和收缩的容器，或者只能保存满足特定条件的对象的容器（例如，仅从特定基类派生的对象或仅实现特定接口的对象）。当您使用简单数组时，请始终记住它们是以“固定大小”创建的。如果您创建一个包含三个项的数组，您只能得到三个项；因此，以下代码将导致运行时异常（确切地说是 `IndexOutOfRangeException`）：

```csharp
// Make an array of string data.
string[] strArray = { "First", "Second", "Third" };

// Try to add a new item at the end?? Runtime error!
strArray[3] = "new item?";
...
```

> **注意** 实际上可以使用泛型 `Resize<T>()` 方法更改数组的大小。但是，这会导致将数据复制到新的数组对象中，并且可能效率低下。

为了帮助克服简单数组的局限性，.NET Core 基类库附带了一系列



