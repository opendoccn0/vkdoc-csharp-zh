# 第 4 章 ■ 介绍.NET Micro Framework 基类库

**61**

### 使用集合

以下部分演示了如何使用`ArrayList`类来管理集合。

#### 理解 ArrayList 类

如果你预先知道项的数量，并且项的数量不会改变，那么可以使用数组。然而，你可能需要更高的灵活性；例如，你可能希望随着集合中添加更多项，存储容量能够动态增长。

正是出于这个目的，.NET 在`System.Collections`命名空间中提供了`ArrayList`类（参见清单 4-15）。`ArrayList`对象会在必要时增加其存储容量。`ArrayList`包含类型为`object`的元素。由于`object`类型是所有数据类型的基类，因此`ArrayList`可以包含任何元素类型，包括各种不同类型的项。

**清单 4-15.** *ArrayList 类*

```
using System;
using System.Diagnostics;
using System.Reflection;

namespace System.Collections
{
    [Serializable]
    [DebuggerDisplay("Count = {Count}")]
    public class ArrayList : IList, ICollection, IEnumerable, ICloneable
    {
        public ArrayList();
        public virtual int Capacity { get; set; }
        public virtual int Count { get; }
        public virtual bool IsFixedSize { get; }
        public virtual bool IsReadOnly { get; }
        public virtual bool IsSynchronized { get; }
        public virtual object SyncRoot { get; }
        public virtual object this[int index] { get; set; }
        public virtual int Add(object value);
        public virtual int BinarySearch(object value, IComparer comparer);
        public virtual void Clear();
        public virtual object Clone();
        public virtual bool Contains(object item);
        public virtual void CopyTo(Array array);
        public virtual void CopyTo(Array array, int arrayIndex);
        public virtual IEnumerator GetEnumerator();
        public virtual int IndexOf(object value);
        public virtual int IndexOf(object value, int startIndex);
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC04.fm Page 62 Monday, March 24, 2008 3:15 PM

**62**



## 第 4 章：介绍 .NET Micro Framework 基类库

`public virtual int IndexOf(object value, int startIndex, int count);`

`public virtual void Insert(int index, object value);`

`public virtual void Remove(object obj);`

`public virtual void RemoveAt(int index);`

`public virtual object[] ToArray();`

`public virtual Array ToArray(Type type);`

> **注意：** `ArrayList` 类的使用方式与完整版 .NET Framework 类似。然而，`ArrayList` 类是 .NET Micro Framework 中唯一用于管理集合的类。泛型版本不可用，因为 .NET Micro Framework 根本不支持泛型。

### 使用 ArrayList 类

你可以按如下方式创建列表：

```
ArrayList myList = new ArrayList();
```

之后，你可以通过调用 `Add` 方法向列表中添加项：

```
myList.Add(1);
myList.Add("Item");
```

可以通过索引器访问这些项，索引从零开始计数。索引器始终返回一个 `object` 元素。因此，在赋值和使用之前，必须将项强制转换为其相应的数据类型。

```
int i = (int)myList[0];
string s = (string)myList[1];
```

`Count` 属性会告诉你列表中存储的项数。使用 `for` 循环，你可以遍历列表并检索所有项。这里假设列表中的所有项都是 `int` 类型。

```
for(int i = 0; i < myList.Count; ++i)
{
    int item = (int)myList[i];
    Debug.Print(item.ToString());
}
```

`ArrayList` 类实现了 `System.Collections` 命名空间中的 `ICollection` 接口；因此你可以使用 `foreach` 循环来遍历列表。

```
foreach(int item in myList)
{
    Debug.Print(item.ToString());
}
```

> **提示：** 最佳实践是尽可能避免使用 `foreach` 循环，因为它们会降低性能。使用 `foreach` 循环遍历项需要额外的方法调用。

### 处理数字

每个应用程序都需要处理数字。以下部分将探讨 .NET Micro Framework 的限制，并演示如何输出和解析数字。

#### 实十进制数

`decimal` 数字类型在 .NET Micro Framework 中不可用。在完整版 .NET 和 .NET Compact Framework 中，使用此类型可以用十进制浮点数进行计算，而不会出现舍入误差。使用 `float` 和 `double` 数字时，在十进制和二进制系统之间转换可能会发生舍入误差。此外，实十进制数在 PC 上并非由处理器原生支持；它们只是被模拟出来的。在 .NET Micro Framework 系统上模拟实十进制运算会对性能提出过高要求，并产生过大的内存占用。这就是微软决定省略 `decimal` 类型的原因。

> **注意：** C# 关键字 `decimal` 是公共语言运行时（CLR）类型 `System.Decimal` 的别名；同样，`float` 代表 `System.Single`，而 `double` 在 C# 中可用于表示 `System.Double`。

#### 十六进制数字输出

在为硬件相关平台编程时，尤其是在进行诊断输出时，你可能经常需要将整数转换为十六进制。.NET Micro Framework 不提供通过 `ToString` 方法使用 `"X"` 格式进行转换的功能。

以下代码片段在完整版 .NET Framework 中可以正常工作，但在 .NET Micro Framework 中，当使用 `"X"` 或 `"X8"` 作为格式参数调用 `ToString` 方法时，会引发 `ArgumentException`：

```
int i = 16;
string hex = i.ToString("X");
```

在 .NET Micro Framework 中，你需要自己实现此功能。



`Listing 4-16`中的方法展示了如何将字节值转换为十六进制字符串。

**Listing 4-16.** *将字节值转换为十六进制字符串*
```
public static string ByteToHex(byte b)
{
    const string hex = "0123456789ABCDEF";
    int lowNibble = b & 0x0F;
    int highNibble = (b & 0xF0) >> 4;
    string s = new string(new char[] { hex[highNibble], hex[lowNibble] });
    return s;
}
```

**解析数字**

在 .NET Micro Framework 中，简单的数值数据类型（如整数和浮点数）没有用于从字符串解析数字的 `Parse` 方法。因此，我实现了一个自定义的 `NumberParser` 类，其中包含 `ParseInt64`、`ParseUInt64`、`ParseUInt64Hex` 和 `ParseDouble` 方法，以及每个方法对应的 `TryParse` 变体。该代码库源自 DotGNU 项目（一个类似于 Mono 项目的、将 .NET Framework 移植到 Linux 的开源项目）。当我将其移植到 .NET Micro Framework 时，也对其进行了简化和优化。

`NumberParsingSample` 项目（见 `Listing 4-17`）演示了这些功能。

**Listing 4-17.** *使用 `Kuehner.NumberParser` 类解析数字*
```
using System;
using Microsoft.SPOT;
using Kuehner;

namespace NumberParsingSample
{
    public class Program
    {
        public static void Main()
        {
            Debug.Print(NumberParser.ParseInt64("1234").ToString());
            Debug.Print(NumberParser.ParseInt64("-1234").ToString());
            Debug.Print(NumberParser.ParseUInt64("1234").ToString());
            Debug.Print(NumberParser.ParseUInt64Hex("FF").ToString());
            Debug.Print(NumberParser.ParseDouble("1234.56").ToString());
            Debug.Print(NumberParser.ParseDouble("-1234.56").ToString());
            Debug.Print(NumberParser.ParseDouble("+1234.56").ToString());
            Debug.Print(NumberParser.ParseDouble("1,234.56").ToString());
            Debug.Print(NumberParser.ParseDouble("1.23e2").ToString());
            Debug.Print(NumberParser.ParseDouble("1.23e-2").ToString());
            Debug.Print(NumberParser.ParseDouble("123e+2").ToString());

            double result;
            if (NumberParser.TryParseDouble("1234.56a", out result))
                Debug.Print(result.ToString());
            else
                Debug.Print("1234.56a is not a valid number.");
        }
    }
}
```

> **注意：** 你可以在第 4 章目录下的 `NumberParsingSample` 项目中找到 `NumberParser` 类的源代码，该目录可从 Apress 网站的源代码页面获取。

`NumberParser` 类可以处理带有千位分隔符的浮点数，并能处理科学记数法（指数）。该类公开了以下静态方法：

- `bool TryParseInt64(string str, out long result)`
- `long ParseInt64(string str)`
- `bool TryParseUInt64(string str, out ulong result)`
- `ulong ParseUInt64(string str)`
- `bool TryParseUInt64Hex(string str, out ulong result)`
- `ulong ParseUInt64Hex(string str)`
- `bool TryParseDouble(string str, out double result)`
- `double ParseDouble(string str)`

> **提示：** 条件编译允许你包含或排除代码部分。取消定义编译器常量 `SUPPORT_FLOATINGPOINT_NUMERICS` 将排除对浮点数解析的支持，以减少设备上部署代码的占用空间。

**数学函数**

.NET Micro Framework 中的数学函数与完整 .NET Framework 中的实现方式相同——都在 `System.Math` 类中。然而，针对 .NET Micro Framework，这个类被大幅精简（见 `Listing 4-18`）。例如，对于 `Abs`、`Min` 和 `Max` 方法，仅提供整数重载。`float` 和 `double` 等浮点数缺乏支持，而像正弦和余弦计算这样的三角函数则被完全从该类中移除。

**Listing 4-18.** *`System.Math` 类*



