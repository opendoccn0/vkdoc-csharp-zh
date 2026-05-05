# 注意

为了使系统时间的更改在 .NET Micro Framework 设备断电重启后仍然保留，该设备必须内置有备用电池时钟。

### 使用计时器

使用计时器，你可以按特定的时间间隔执行方法。在 .NET Micro Framework 中，有两个可用的计时器类：`System.Threading.Timer`（在完整版 .NET Framework 中也可用）和 `Microsoft.SPOT.ExtendedTimer`（这是 .NET Micro Framework 独有的）。你可以在清单 4-5 中看到 `Timer` 类的成员。

**清单 4-5.** *System.Threading.Timer 类*

```
namespace System.Threading
{
    public sealed class Timer : MarshalByRefObject, IDisposable
    {
        public Timer(TimerCallback callback, object state, int dueTime, int period);
        public Timer(TimerCallback callback, object state, TimeSpan dueTime,
                     TimeSpan period);
        public bool Change(int dueTime, int period);
        public bool Change(TimeSpan dueTime, TimeSpan period);
        public void Dispose();
    }
}
```

创建计时器时，通过 `callback` 参数传递计时器回调方法。使用 `state` 参数，你可以传递任何包含附加信息或数据的对象。



对象在被调用时传递给回调方法。如果不需要此功能，只需指定`null`。

该类有两个构造函数，区别在于时间跨度的指定方式。第一种方式是直接将时间间隔作为毫秒数传递。另一种方式是将时间间隔作为`System.TimeSpan`类的实例传递，该类也描述一个时间间隔。

参数`dueTime`描述定时器回调方法首次调用前的延迟。值为`0`毫秒或`TimeSpan.Zero`会使定时器方法立即启动。值为`-1`或`new TimeSpan(-1)`会停用`Timer`类实例，这意味着该方法将永远不会被执行。

参数`period`指示方法再次被调用的时间间隔，以及调用是否为重复性的。值为`-1`毫秒或`new TimeSpan(-1)`会导致该方法仅被调用一次。

定时器方法并非在创建并启动定时器的同一线程中执行，而是在线程池中的某个线程上执行。调用`Dispose`方法将停止定时器并释放其占用的资源，例如，将线程池中已使用的线程释放以供其他用途。

清单 4-6 中的代码示例创建了一个定时器，该定时器在创建后立即调用`OnTimer`方法，然后每 500 毫秒调用一次。在`OnTimer`方法的调用间隔期间，程序（更确切地说是微控制器）处于休眠模式，几乎不消耗能量。

**清单 4-6.** *使用定时器*

```
using System;
using Microsoft.SPOT;
using System.Threading;

namespace TimerSample
{
    public class Program
    {
        public static void Main()
        {
            Debug.Print("Start");
            System.Threading.Timer timer =
                new System.Threading.Timer(new TimerCallback(OnTimer), null, 0, 500);
            Thread.Sleep(Timeout.Infinite);
        }

        private static void OnTimer(object state)
        {
            Debug.Print("Timer");
        }
    }
}
```

第二个定时器类`Microsoft.SPOT.ExtendedTimer`（见清单 4-7）在`System.Threading.Timer`类的基础上增加了功能。首先，它允许定时器方法在特定日期开始执行一次或重复执行。例如，这可用于创建闹钟或提醒功能。

此外，`ExtendedTimer`类提供了为特定时间事件（如新的秒、分钟、小时或日）以及更改时间（使用`SetTime`方法）或更改时区后调用定时器方法的可能性。

**清单 4-7.** *`Microsoft.SPOT.ExtendedTimer`类*

```
namespace Microsoft.SPOT
{
    public sealed class ExtendedTimer : IDisposable
    {
        public ExtendedTimer(TimerCallback callback, object state,
            ExtendedTimer.TimeEvents ev);
        public ExtendedTimer(TimerCallback callback, object state, DateTime dueTime, TimeSpan period);
        public ExtendedTimer(TimerCallback callback, object state, int dueTime,
            int period);
        public ExtendedTimer(TimerCallback callback, object state, TimeSpan dueTime, TimeSpan period);
        public void Change(DateTime dueTime, TimeSpan period);
        public void Change(int dueTime, int period);
        public void Change(TimeSpan dueTime, TimeSpan period);
        public void Dispose();
        public TimeSpan LastExpiration { get; }

        public enum TimeEvents
        {
            Second = 0,
            Minute = 1,
            Hour = 2,
            Day = 3,
            TimeZone = 4,
            SetTime = 5,
        }
    }
}
```

一个`ExtendedTimer`只能由恰好一个时间事件触发。不能组合`TimeEvents`枚举的值，并且回调方法始终是一个仅包含`object`类型`state`参数的`TimerCallback`委托。一个响应时区变化的`ExtendedTimer`如下所示：



`ExtendedTimer timer = new ExtendedTimer(new TimerCallback(OnTimer), null, ExtendedTimer.TimeEvents.TimeZone);`

> **注意**：`TimeEvents`类是`ExtendedTimer`类的内部类；因此，必须使用外部类`ExtendedTimer`作为前缀。

### 使用字符串

几乎所有应用程序都会使用字符串，如果使用不当，可能会给垃圾回收器带来压力。以下章节将展示如何高效地使用字符串和编码。

### `System.String`类

在所有.NET Framework 中，字符串都由`System.String`类表示。在.NET Micro Framework 运行时环境中，字符串内部以 UTF-8 格式存储。但`String`类以 Unicode 格式向您提供字符串，就像在.NET Micro Framework 中一样。

> **注意**：C#语言的关键字`string`是`System.String`的别名。

清单 4-8 展示了`String`类的方法和属性。完整.NET Framework 中的大多数成员在.NET Micro Framework 中同样可用。

**清单 4-8.** *`System.String`类*

```csharp
namespace System
{
    [Serializable]
    public sealed class String
    {
        public static readonly string Empty;
        public String(char[] value);
        public String(char c, int count);
        public String(char[] value, int startIndex, int length);
        public static bool operator !=(string a, string b);
        public static bool operator ==(string a, string b);
        public int Length { get; }
        public char this[int index] { get; }
        public static int Compare(string strA, string strB);
        public int CompareTo(object value);
        public int CompareTo(string strB);
        public static string Concat(object arg0);
        public static string Concat(params object[] args);
        public static string Concat(params string[] values);
        public static string Concat(object arg0, object arg1);
        public static string Concat(string str0, string str1);
        public static string Concat(object arg0, object arg1, object arg2);
        public static string Concat(string str0, string str1, string str2);
        public static string Concat(string str0, string str1, string str2, string str3);
        public static bool Equals(string a, string b);
        public int IndexOf(char value);
        public int IndexOf(string value);
        public int IndexOf(char value, int startIndex);
        public int IndexOf(string value, int startIndex);
        public int IndexOf(char value, int startIndex, int count);
        public int IndexOf(string value, int startIndex, int count);
        public int IndexOfAny(char[] anyOf);
        public int IndexOfAny(char[] anyOf, int startIndex);
        public int IndexOfAny(char[] anyOf, int startIndex, int count);
        public static string Intern(string str);
        public static string IsInterned(string str);
        public int LastIndexOf(char value);
        public int LastIndexOf(string value);
        public int LastIndexOf(char value, int startIndex);
        public int LastIndexOf(string value, int startIndex);
        public int LastIndexOf(char value, int startIndex, int count);
        public int LastIndexOf(string value, int startIndex, int count);
        public int LastIndexOfAny(char[] anyOf);
        public int LastIndexOfAny(char[] anyOf, int startIndex);
        public int LastIndexOfAny(char[] anyOf, int startIndex, int count);
        public string[] Split(params char[] separator);
        public string[] Split(char[] separator, int count);
        public string Substring(int startIndex);
        public string Substring(int startIndex, int length);
        public char[] ToCharArray();
        public char[] ToCharArray(int startIndex, int length);
        public string ToLower();
        public override string ToString();
        public string ToUpper();
        public string Trim();
        public string Trim(params char[] trimChars);
        public string TrimEnd(params char[] trimChars);
        public string TrimStart(params char[] trimChars);
    }
}
```

#### 连接字符串

如果您从多个子字符串创建一个字符串（例如在循环中），那么每次运行时都会创建一个新的`String`实例。为了避免这种情况，在完整.NET Framework 中，您可以使用`System.Text.StringBuilder`类来构建字符串。但`StringBuilder`类在.NET Micro Framework 中不可用。

为了高效使用字符串，您应该考虑这种连接代码的方式：`string s = a + b + c;`

上一行代码会被编译器翻译为以下代码：`string s = String.Concat(a, b, c);`

`String`类的静态方法`Concat`将最多四个子字符串连接成一个，并返回新字符串。以下代码创建了与第一个示例完全相同的字符串；然而，编译后的代码效率较低：

```csharp
string s = a;
s += b;
s += c;
```

前面的指令被编译为以下代码：

```csharp
string s = a;
s = String.Concat(s, b);
s = String.Concat(s, c);
```

因此，请尽可能避免分配中间结果。

#### 编码字符串

您可能希望将字符串转换为字节数组，或者反过来，例如从流或串行端口读取数据。您可以使用`System.Text.Encoding`类进行转换，如清单 4-9 所示。在.NET Micro Framework 中，仅提供 UTF-8 编码，由`UTF8Encoding`类实现。`Encoding`类的静态属性`UTF8`提供了`UTF8Encoding`类的一个实例。

> **提示**：如果需要，可以通过从抽象类`Encoding`派生您自己的类来添加其他编码。

**清单 4-9.** *`System.Text.Encoding`类*

```csharp
namespace System.Text
{
    [Serializable]
    public abstract class Encoding
    {
        protected Encoding();
        public static Encoding UTF8 { get; }
        public virtual byte[] GetBytes(string s);
        public virtual char[] GetChars(byte[] bytes);
    }
}
```

清单 4-10 演示了`Encoding`类的用法。`Encoding`没有直接将字节数组转换为字符串的方法；它只有一个将字节数组转换为字符数组的方法。然而，`String`类有一个构造函数，它接受一个字符数组来创建字符串实例。

**清单 4-10.** *使用`System.Text.Encoding`*

```csharp
string text = "Hello World";
byte[] bytes = Encoding.UTF8.GetBytes(text);
string restoredText = new string(Encoding.UTF8.GetChars(bytes));
Debug.Print(restoredText);
```

### 使用数组

以下章节演示如何高效地使用数组。

#### 多维数组

在 C#中，有两种多维数组。一种是矩形数组，其定义如清单 4-11 所示。

**清单 4-11.** *一个矩形数组*

```csharp
byte[,] rectArray = new byte[10, 3];
```

另一种是交错数组，即元素本身是数组的数组。子数组可以有不同的长度。清单 4-12 展示了交错数组的声明和初始化。

**清单 4-12.** *一个交错数组*

```csharp
byte[][] jaggedArray = new byte[10][];
for (int i = 0; i < jaggedArray.Length; ++i)
    jaggedArray[i] = new byte[3];
```

> **警告**：在.NET Micro Framework 中，您*只能*使用交错数组。

#### 组合字节数组

在硬件相关的平台上工作时，您经常需要复制或连接数组。



由于字节数组最常用于通过流交换数据或访问硬件组件，.NET Micro Framework 提供了特别针对字节数组优化的辅助函数。使用基类库中这些已实现的系统方法，总是比在循环中手动复制数据更高效，因为这些内置例程会在微处理器上执行优化的本机代码。

在 `Microsoft.SPOT.Native.dll` 程序集的 `Microsoft.SPOT.Hardware` 命名空间的 `Utility` 类中，你可以找到 `CombineArrays` 方法，这是一种专门用于合并字节数组的方法。该方法有两个重载：一个用于合并两个完整的数组，另一个用于合并子范围。清单 4-13 演示了如何使用这些实用方法来合并字节数组。

**清单 4-13.** *使用 `Microsoft.SPOT.Hardware.Utility` 类合并字节数组*

```
using System;
using Microsoft.SPOT.Hardware;

namespace ArraySample
{
    public class Class1
    {
        public static void Main()
        {
            //合并两个字节数组
            byte[] byteArray1 = new byte[] { 0, 1, 2, 3, 4, 5, 6, 7 };
            byte[] byteArray2 = new byte[] { 8, 9, 10, 11, 12, 13, 14, 15 };
            byte[] byteArray3 = Utility.CombineArrays(byteArray1, byteArray2);
            byte[] byteArray4 = Utility.CombineArrays(byteArray1, //数组 1
                                                      2,          //起始索引 1
                                                      3,          //数组 1 中的元素数量
                                                      byteArray2, //数组 2
                                                      5,          //起始索引 2
                                                      2);         //数组 2 中的元素数量
        }
    }
}
```

所有语句执行完毕后，`byteArray3` 包含从 0 到 15 的八个字节，而 `byteArray4` 则由五个值组成：2、3、4、13、14。

### 从数组中提取范围

你可以在 `Utility` 类中找到一种方法，用于从完整数组中提取部分数组。该方法仅适用于字节数组，并具有以下签名：

`public static byte[] ExtractRangeFromArray(byte[] data, int offset, int count);`

该方法创建一个包含 `count` 个元素的新字节数组，并从完整数组的 `offset` 位置开始，将 `count` 个元素复制到新数组中。这里再次执行了本机机器代码，因此这种方法比手动创建新数组并在循环中复制元素要高效得多。

### 合并和复制非字节数组

你可以使用 `Array` 类的 `Copy` 方法来复制 .NET Micro Framework 中的任何数组，这与完整的 .NET Framework 完全相同。例如，在清单 4-14 中，通过两次复制操作合并了两个字符数组。这种方法要求你先创建一个目标数组。数组元素会被自动初始化为零值，但随后立即被复制操作覆盖。

**清单 4-14.** *使用 `Array.Copy` 方法合并非字节数组*

```
using System;

namespace ArraySample
{
    public class Program
    {
        public static void Main()
        {
            //连接两个任意数组
            char[] charArray1 = new char[] { 'A', 'B', 'C', 'D' };
            char[] charArray2 = new char[] { 'E', 'F', 'G', 'H' };
            char[] charArray3 = new char[charArray1.Length + charArray2.Length];
            Array.Copy(charArray1, 0, charArray3, 0, charArray1.Length);
            Array.Copy(charArray2, 0, charArray3, charArray1.Length, charArray2.Length);
        }
    }
}
```

### 整数与字节数组

前面提到的 `Utility` 类允许你将无符号 8 位、16 位或 32 位整数的各个字节插入到字节数组中，也可以从字节数组中复制或提取整数值。



### 向数组中插入值

向数组中插入一个字节、16 位或 32 位整数的方法如下：`public static void InsertValueIntoArray(byte[] data, int pos, int size, uint val);` 你需要指定目标数组、目标数组中的起始索引、整数值的大小以及值本身。有效的大小为 1、2 或 4 字节。字节的顺序取决于.NET Micro Framework 平台所使用的处理器。有些处理器以小端序处理数据，另一些则以大端序处理。对于小端序处理器，最低有效字节首先存储，因此位于最低内存地址。而大端序字节顺序中，最高有效字节在前。在模拟器上运行应用程序时，数据会以小端序格式存储，这与所有采用 X86 兼容处理器的 Windows PC 相同。同样，目前所有可用的.NET Micro Framework 设备都采用小端序处理器，但其他设备（大端序处理器）日后可能会推出。由于此方法依赖于处理器的字节顺序，因此你需要考虑这一点。

在与其他设备交换数据时，你必须考虑字节顺序。如果数据仅本地存储和使用，那么此方法提供了一种将整数值复制到字节数组中的便捷方式。

反向操作也是可行的。通过`ExtractValueFromArray`方法，可以从字节数组中提取一个无符号整数。其字节顺序和整数大小的有效规则与`InsertValueIntoArray`相同。

`public static uint ExtractValueFromArray(byte[] data, int pos, int size);`

借助`InsertValueIntoArray`或`ExtractValueFromArray`方法，你可以在运行时确定你的.NET Micro Framework 应用程序所运行的平台使用的是小端序还是大端序字节顺序：

```
bool isLittleEndian =
Utility.ExtractValueFromArray(new byte[] { 0xAA, 0xBB }, 0, 2) == 0xBBAA;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC04.fm Page 61 Monday, March 24, 2008 3:15 PM

