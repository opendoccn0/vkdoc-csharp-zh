# 重复

([01]?\d\d?|2[0-4]\d|25[0-5])

";

Regex regex = new Regex( pattern,

RegexOptions.IgnorePatternWhitespace );

Match match = regex.Match( args[0] );

while( match.Success ) {

Console.WriteLine( "IP Address found at {0} with " +

"value of {1}",

match.Index,

match.Value );

match = match.NextMatch();

}

}

}

请注意，在正则表达式的注释中，你可以表达得多么清晰。考虑到正则表达式可能变得多么复杂，这确实不是一件坏事。

**总结**

在本章中，我仅触及了.NET Framework 和 C#字符串处理能力的冰山一角。由于字符串类型是一种广泛使用的类型，CLR 设计者没有仅仅将其包含在基类库中，而是选择将其纳入内置类型集合中。考虑到字符串使用的普遍性，这是一件好事。此外，该库通过 CultureInfo 提供了对特定文化模式的全面实现，这在创建大量处理字符串的全局软件时通常是必需的。

我展示了如何使用 CultureAndRegionInfoBuilder 类轻松创建自己的区域性。本质上，任何直接与用户交互且旨在全球范围内使用的软件，都需要准备好满足特定区域的需求。最后，我简要介绍了.NET Framework 的正则表达式功能，尽管对正则表达式语言的完整处理超出了本书的范围。我想你会同意，CLR、.NET Framework 和 C#语言中内置的字符串和文本处理设施设计精良且易于使用。

在第 9 章中，我将介绍数组以及.NET Framework 中其他更通用的集合类型。此外，我还会花相当多的时间介绍 C#中对迭代器的新支持。

8733c09CMP2.qrk 9/26/07 6:43 PM 第 221 页

**5**

第 9 章

数组、集合类型和迭代器

**集**合类型自编程诞生以来就以各种形式存在。我相信你还记得学习编写程序时的链表练习。在本章中，我将简要概述数组，但不会深入细节，因为数组在.NET 的各个版本之间变化不大。

然而，我将花更多时间解释主要的泛型集合接口和迭代器，以及你可以用它们做的各种酷事。传统上，为集合类型创建枚举器既繁琐又令人烦恼。迭代器使这项任务变得轻而易举，同时让你的代码在这个过程中更具可读性。

**数组简介**

C#数组以及 CLR 中的数组，是从 C/C++数组高度进化而来的。在 C/C++中，你通常通过偏移一个指向内存块中连续项目范围起始位置的指针来访问数组。C/C++数组没有内置的范围检查，这是无数错误的根源。C#和 CLR 通过将数组类型设为运行时的内置隐式类型，优雅地解决了这个问题。

当你声明一个类型（无论是类还是结构体）时，运行时保留基于该新类型静默生成数组类型的权利。它生成的数组类型是引用类型——因此，所有数组实例都是类类型。它生成的引用类型派生自 System.Array，并最终派生自 System.Object。因此，你可以通过 System.Array 的引用以多态方式处理所有 C#数组。当然，这意味着每个数组，无论其具体类型是什么，都实现了 System.Array 的所有方法和属性。



在 C# 中声明数组的方式与 C/C++ 类似，不同之处在于语言设计者认为他们让语法更直观了一些，即声明中的方括号跟在类型后面，而不是数组变量名后面。以下示例展示了创建整数数组并将其打印到控制台的三种方法：

```csharp
using System;

public class EntryPoint
{
    static void Main() {
        int[] array1 = new int[ 10 ];
        for( int i = 0; i < array1.Length; ++i ) {
            array1[i] = i*2;
        }

        int[] array2 = new int[] { 2, 4, 6, 8 };
        int[] array3 = { 1, 3, 5, 7 };
    }
}
```

创建数组实例并用初始值填充的完整写法如 `array1` 的初始化所示。数组元素通过索引器进行索引，索引通常大于或等于 0。

你可能知道，CLR 中的数组可以具有用户定义的下界。然而，在 C# 中，为了满足 CLS 关于数组下界为 0 的限制，下界始终为 0。`array2` 和 `array3` 使用的初始化技术展示了实现相同功能的更简洁的写法。请注意，在所有情况下，都必须首先使用 `new` 运算符在堆上分配数组实例。`array3` 实例也是如此，但编译器会为你完成此操作，以简化这种简写形式。有趣的是，`object` 类型的数组——即 `System.Object[]`——本身也是 `System.Object` 类型。

.NET 数组的便利之处之一在于它们会进行范围检查。因此，如果你越界访问数组，即超出边界，运行时将抛出 `IndexOutOfRangeException`，而不是像原生 C/C++ 那样修改随机内存。所以，你可以告别那些潜伏的、难以发现的边界错误，因为 CLR 不会让它们潜伏太久，而且它们肯定不会再长时间不被发现。

最后，请注意，你可以使用 C# 的 `foreach` 语句方便地遍历数组中的元素。这是因为 `System.Array` 实现了 `IEnumerable`。关于 `IEnumerable` 及其近亲 `IEnumerator`，我将在后面的“`IEnumerable<T>`、`IEnumerator<T>`、`IEnumerable` 和 `IEnumerator`”一节中详细说明。

**隐式类型数组**

C# 3.0 引入了一种在运行时可以推断数组类型时初始化数组的简化方式。让我们看看以下代码片段中的新语法：

```csharp
using System;

public class EntryPoint
{
    static void Main() {
        // 传统数组
        int[] conventionalArray = new int[] { 1, 2, 3 };

        // 隐式类型数组
        var implicitlyTypedArray = new [] { 4, 5, 6 };
        Console.WriteLine( implicitlyTypedArray.GetType() );

        // 双精度浮点数数组
        var someNumbers = new [] { 3.1415, 1, 6 };
        Console.WriteLine( someNumbers.GetType() );

        // 无法编译！
        // var someStrings = new [] { "int",
        //                           someNumbers.GetType() };
    }
}
```

为了便于比较，第一个数组变量 `conventionalArray` 使用了声明和实例化数组的传统语法之一。然而，下一个变量 `implicitlyTypedArray` 使用了新的更短的语法，因此它没有任何类型信息。我没有向编译器提供类型信息，而是依赖编译器推断数组中的每个元素都是 `int` 类型。为了进一步减少按键次数并让我的工作更轻松，`implicitlyTypedArray` 被声明为隐式类型的局部变量。如果你执行这段代码，你会看到它下面的 `WriteLine()` 方法调用显示该隐式类型变量是 `System.Int32[]` 类型。实际上，你可以将同一行代码写成如下形式：

```csharp
int[] implicitlyTypedArray = new [] { 4, 5, 6 };
```

然而，既然你已经让编译器推断数组元素的类型，不妨更进一步，让它推断整个数组类型，特别是当该变量仍然是此方法作用域内的局部变量时。但是，如果你在初始化列表中使用多种类型声明数组，会发生什么情况呢？

当编译器在隐式类型数组的初始化列表中遇到多种类型时，它会确定一个所有给定类型都可以隐式转换到的类型。当然，实际上，任何类型实例都可以转换为其自身类型。因此，在示例中 `someNumbers` 实例的声明中，编译器确定大括号内的所有类型都可以转换为 `System.Double[]`。毫不奇怪，下面的 `WriteLine()` 方法调用证实了这一点。但是，如果这些类型不能全部隐式转换为单一类型，会发生什么情况呢？

当编译器找不到所有数组变量都可以转换到的公共类型时，它会给出编译器警告 CS0826，内容为：

找不到隐式类型数组的最佳类型

如果你取消注释我声明 `someStrings` 变量的那一行，就会看到这种行为，因为 `System.Type` 实例不能隐式转换为 `System.String`。

但是，如果你声明一个包含两个元素的数组，并且这两种类型可以相互转换，会发生什么情况呢？遇到这种情况非常罕见，通常需要有两个自定义类型，并且它们都包含到对方类型的隐式转换运算符¹。为了看看会发生什么，我确实这样做了。当我尝试声明一个包含每种类型一个元素的隐式类型数组时，我再次遇到了 CS0826 编译器错误，这在我的意料之中。

你可能已经在思考隐式类型数组的许多有用应用。但在大多数情况下，它们只是为你节省了一些输入²。如果你的数组包含需要大量输入才能指定其类型的封闭泛型类型，这会很方便。因此，在这方面，隐式类型数组可以使代码更具可读性。但在其他情况下，如果了解声明点处的数组类型对于轻松阅读和理解代码功能至关重要，那么它们实际上可能会使维护工程师更难理解代码。然而，由于隐式类型变量实际上是隐式类型的**局部**变量，那么除非你正在阅读的方法过于复杂和庞大，否则你应该能够自己推断出类型。如果你通过查看代码难以推断类型，这可能意味着该函数过于复杂，需要重构。

¹ 我将在第 6 章介绍如何定义自己的自定义隐式和显式转换运算符。

² 隐式类型数组在与 LINQ 一起使用时也非常有用。事实上，C# 3.0 的大多数新功能都是如此。单独来看，它们提供的便利性增加有限，但作为一个整体并与 LINQ 一起使用时，它们提供了创建极具表现力的表达式的能力。我将在第 16 章介绍 LINQ。

尽管如此，隐式类型数组非常适合实例化元素的 n 元组。例如，以下代码片段展示了一种声明整数矩阵的简洁方式：

```csharp
using System;

public class EntryPoint {
    static void Main() {
        var threeByThree = new [] {
            new [] { 1, 2, 3 },
            new [] { 4, 5, 6 },
            new [] { 7, 8, 9 }
        };

        foreach( var i in threeByThree ) {
            foreach( var j in i ) {
                Console.Write( "{0}, ", j );
            }
            Console.Write( "\n" );
        }
    }
}
```

**类型可转换性与协变**



当你声明一个数组包含某种类型的实例时，实际放入该数组的实例可以是该类型的派生类型。例如，如果你创建一个包含 Animal 类型实例的数组，那么只要 Dog 和 Cat 都继承自 Animal，你就可以将 Dog 或 Cat 的实例放入其中。

■**注意** 在 C/C++ 中，强烈不建议将 Dog 或 Cat 类型的实例作为 Animal 类型存入数组，因为如果按值持有对象，对象会被截断，Cat 和 Dog 的特性会被切除，最终只剩下 Animal 的特性。但在 C# 中则不然，因为数组只是引用堆上的对象。如果类比 C/C++ 数组，C# 数组类似于通过指向 Animal 类型的指针来持有指向 Cat 和 Dog 的指针的 C/C++ 数组。

你还可以通过另一种更有趣的方式强制转换数组类型：使用 System；

public class Animal { }

public class Dog : Animal { }

public class Cat : Animal { }

public class EntryPoint

{

static void Main() {

Dog[] dogs = new Dog[ 3 ];

Cat[] cats = new Cat[ 2 ];

Animal[] animals = dogs;

Animal[] moreAnimals = cats;

}

}

8733c09CMP2.qrk 9/26/07 6:43 PM Page 225

第 9 章 ■ 数组、集合类型和迭代器

**225**

将 dogs 赋值给 animals 以及将 cats 赋值给 animals 的操作，在原生 C/C++ 中是绝对无法做到的。只要数组的秩匹配，并且包含的类型可以相互转换，数组就是可赋值的。CLR 中数组赋值的这种能力源于数组是协变的，而非不变的。由于上述示例中的两个数组秩均为 1，且 Dog 和 Cat 可类型转换为 Animal，因此赋值操作是可行的。C# 设计者在 CLR 中包含协变数组支持，主要是为了支持 Java 语言。

■**注意** 数组的完整类型信息包括其秩（有多少个维度）以及它包含的类型。

**可排序性与可搜索性**

如果你查看 MSDN 文档中记录的整个 System.Array 接口，你会注意到有几个方法涉及对数组内项目进行排序。当包含的类型实现了 IComparable（即特定类型项目进行比较的标准接口）时，这些方法才可用。3 当然，你无法对多维数组进行排序，如果尝试这样做，你需要准备好捕获 RankException 类型的异常。此外，如果你尝试对数组中一个或多个成员不支持 IComparable 的数组进行排序，你可能会看到 InvalidOperationException 类型的异常。因此，在调用数组方法执行看似万无一失的操作时，始终要意识到可能出错的情况。

使用静态方法 Index() 和 LastIndexOf()，你可以在数组中定位特定值。如果方法未能找到请求的值，它会返回 -1。这些方法不涉及特定的搜索算法，只是前者从数组开头开始搜索，后者从末尾开始搜索。如果你希望执行更快的搜索，可以使用 BinarySearch 静态方法。但在此之前，你必须对数组进行排序，当然，这要求数组内的项目实现 IComparable。

**同步**

很多时候，你会发现有必要同步对数组或实现 ICollection 的集合类型的访问。4 System.Array 类型实现了 ICollection 和 IList。ICollection 的属性之一是 IsSynchronized，对于常规数组，它总是返回 false。

这是因为常规数组默认不同步，因为强制执行这样的规则会导致那些不需要同步的人付出代价。因此，你必须自己管理同步。

3.
IComparable<T>（IComparable 的泛型形式）也可用。

4.
第 12 章详细介绍了同步和并发，以及 .NET Framework 中的线程主题。

你可以在第 12 章中了解更多关于 System.Monitor 和其他同步技术的信息。

8733c09CMP2.qrk 9/26/07 6:43 PM Page 226

**226**

第 9 章 ■ 数组、集合类型和迭代器

管理同步的最简单方法是通过 System.Monitor 类，你通常使用 C# 的 lock 关键字来使用它。该类允许你获取对象上的内置同步锁。5 然而，你不应该对数组对象本身加锁，而应该对 ICollection.SyncRoot 对象加锁。

■**注意** 你可以对 CLR 中引用的任何对象加锁。每个对象都有一个延迟创建的同步块，其中包含 System.Monitor 尝试获取锁时 CLR 内部管理的锁变量。

许多数组和集合实现可以自由地通过 ICollection.SyncRoot 属性返回对实际容器的引用，但出于各种原因，它们可能不会这样做。

ICollection.SyncRoot 提供了一种同步访问数组和集合的通用方法。在“集合同步”部分介绍 ICollection 接口时，我还会进一步讨论同步。

**向量 vs. 数组**

值得注意的是，CLR 支持两种特殊类型来处理 C# 代码中的数组。如果你的数组恰好是一维的，并且下界为 0（这对于 C# 数组通常是成立的 6），那么 CLR 会使用一种称为*向量*的特殊内置类型，它实际上是 System.Array 的子类型。CLR 支持专门为直接操作向量而定义的 IL 指令。

如果你的数组是多维的，则不会使用 CLR 向量类型，而是使用数组对象。为了演示这一点，让我们快速查看以下简短示例生成的一些 IL 代码：

public class EntryPoint

{

static void Main() {

int val = 123;

int newVal;

int[] vector = new int[1];

int[,] array = new int[1,1];

vector[0] = val;

array[0,0] = val;

newVal = vector[0];

newVal = array[0,0];

}

}

5.
你可以在第 12 章中了解更多关于 System.Monitor 和其他同步技术的信息。

6.
使用 C# 数组语法声明的数组总是具有零下界。如果你需要一个非零下界的数组，必须通过 System.Array.CreateInstance() 方法创建实例。

8733c09CMP2.qrk 9/26/07 6:43 PM Page 227

第 9 章 ■ 数组、集合类型和迭代器

**227**

查看 Main 方法生成的 IL：

.method private hidebysig static void Main() cil managed

{

.entrypoint

// Code size 46 (0x2e)

.maxstack 4

.locals init ([0] int32 val,

[1] int32 newVal,

[2] int32[] ‘vector’,

[3] int32[0...,0...] ‘array’)

IL_0000: nop

IL_0001: ldc.i4.s 123

IL_0003: stloc.0

IL_0004: ldc.i4.1

IL_0005: newarr [mscorlib]System.Int32

IL_000a: stloc.2

IL_000b: ldc.i4.1

IL_000c: ldc.i4.1

IL_000d: newobj instance void int32[0...,0...]::.ctor(int32, int32)

IL_0012: stloc.3

IL_0013: ldloc.2

IL_0014: ldc.i4.0

IL_0015: ldloc.0

IL_0016: stelem.i4

IL_0017: ldloc.3

IL_0018: ldc.i4.0

IL_0019: ldc.i4.0

IL_001a: ldloc.0

IL_001b: call instance void int32[0...,0...]::Set(int32, int32,

int32)

IL_0020: ldloc.2

IL_0021: ldc.i4.0

IL_0022: ldelem.i4

IL_0023: stloc.1

IL_0024: ldloc.3

IL_0025: ldc.i4.0

IL_0026: ldc.i4.0

IL_0027: call instance int32 int32[0...,0...]::Get(int32, int32)

IL_002c: stloc.1

IL_002d: ret

} // end of method EntryPoint::Main

注意两个 C# 数组用法之间的区别。在第 IL_0005 行，newarr IL



指令创建由向量变量表示的实例。存储在变量 `array` 中的多维数组在 IL_000d 行创建。在第一种情况下，由原生 IL 指令处理该操作，而在第二种情况下，则由常规构造函数调用来处理该操作。类似地，在访问元素时，向量使用 IL 指令 `stelem` 和 `ldelem`，而对多维数组元素的访问则通过常规方法调用来处理。

由于对向量的支持是由专门为向量定制的特定 IL 指令处理的，因此可以放心地认为，使用向量往往比使用多维数组更高效，尽管两者的实例都派生自 `System.Array`。

8733c09CMP2.qrk 9/26/07 6:43 PM 第 228 页

**228**

第 9 章 ■ 数组、集合类型和迭代器

**多维矩形数组**

C# 和 CLR 直接支持多维数组，也称为*矩形数组*，这是 C 和 C++ 不直接支持的特性。你可以在 C# 中轻松声明一个具有多个维度的数组。只需在方括号中引入逗号来分隔维度，如下例所示：

```csharp
using System;

public class EntryPoint

{

static void Main() {

int[,] twoDim1 = new int[5,3];

int[,] twoDim2 = { {1, 2, 3},

{4, 5, 6},

{7, 8, 9} };

foreach( int i in twoDim2 ) {

Console.WriteLine( i );

}

}

}
```

使用矩形数组时需要注意几点。这些数组的所有使用最终都归结为对 CLR 生成的引用类型的方法调用，而内置的向量类型在此并不涉及。注意这两个声明。在每种情况下，声明类型时都不需要每个维度的大小。同样，这是因为数组是根据其包含的类型和秩（rank）进行类型化的。但是，一旦创建了数组类型的实例，就必须提供维度的大小。在本例中，我通过两种不同的方式做到了这一点。在创建 `twoDim1` 时，我明确指定了维度大小；而在创建 `twoDim2` 时，编译器根据初始化表达式推断出了大小。

在示例中，我使用 `foreach` 循环按行优先顺序列出了数组中的所有项。我也可以使用两个嵌套的 `for` 循环来实现相同的目标，并且如果我想以任何其他顺序遍历数组元素，则肯定需要这样做。这样做时，请记住 `Array.Length` 属性返回数组中项的总数。为了获取每个维度的计数，必须调用 `Array.GetLength` 方法并提供你感兴趣的维度。例如，我可以使用以下语法遍历数组中的项，结果将是相同的：

```csharp
using System;

public class EntryPoint

{

static void Main() {

int[,] twoDim = { {1, 2, 3},

{4, 5, 6},

{7, 8, 9} };

for( int i = 0; i != twoDim.GetLength(0); ++i ) {

for( int j = 0; j != twoDim.GetLength(1); ++j ) {

Console.WriteLine( twoDim[i,j] );

}

}

8733c09CMP2.qrk 9/26/07 6:43 PM 第 229 页

第 9 章 ■ 数组、集合类型和迭代器

**229**

for( int i = twoDim.GetLowerBound(0);

i <= twoDim.GetUpperBound(0);

++i ) {

for( int j = twoDim.GetLowerBound(1);

j <= twoDim.GetUpperBound(1);

++j ) {

Console.WriteLine( twoDim[i,j] );

}

}

}

}
```

为了更全面，我展示了使用两种方法遍历数组维度的方法。第一种方法假设每个维度的下界为 0，第二种方法则不假设。在所有对 `GetLength()`、`GetUpperBound()` 和 `GetLowerBound()` 的调用中，你必须提供你感兴趣的 `Array` 的从零开始的维度。

■**注意** 所有使用标准 C# 数组声明语法在 C# 中创建的数组，其下界都为 0。

但是，如果你处理的是用于数学目的的数组，或者来自用其他语言编写的程序集的数组，则可能需要考虑下界可能不为 0 的情况。

当你访问多维数组的项时，编译器会生成对 `Get` 和 `Set` 方法的调用，这些方法类似于 `GetValue()` 和 `SetValue()`。这些方法被重载以接受一个可变长度的整数列表，用于指定数组中每个维度的序号。

在将多维数组映射到数学概念时，矩形数组是最自然且首选的方式。然而，创建参数可能是可变秩数组的方法比较棘手，因为必须将参数接受为 `System.Array` 类型，并动态处理数组的秩。你可以使用 `Array.Rank` 属性访问数组的秩。因此，由于通过调用 `System.Array` 的方法来访问所有数组项在语法上负担较重，创建秩通用的代码比较棘手，但这完全是可行的。此外，最通用的数组操作代码还应处理各个秩中非零下界的情况。

**多维交错数组**

如果你有 C/C++ 或 Java 背景，你可能已经熟悉交错数组，因为这些语言不像 C# 那样支持矩形多维数组。实现多维数组的唯一方法是创建数组的数组，这正是交错数组的定义。然而，由于顶层数组的每个元素都是一个单独的数组实例，因此顶层数组中的每个数组实例可以是任意大小。因此，该数组不一定是矩形的——因此得名*交错数组*。

在 C# 中声明交错数组的语法模式与其同类语言 C++ 和 Java 类似。以下示例展示了如何分配和使用交错数组：

```csharp
using System;

using System.Text;

public class EntryPoint

{

static void Main() {

8733c09CMP2.qrk 9/26/07 6:43 PM 第 230 页

**230**

第 9 章 ■ 数组、集合类型和迭代器

int[][] jagged = new int[3][];

jagged[0] = new int[] { 1, 2};

jagged[1] = new int[] {1, 2, 3, 4, 5};

jagged[2] = new int[] {6, 5, 4};

foreach( int[] ar in jagged ) {

StringBuilder sb = new StringBuilder();

foreach( int n in ar ) {

sb.AppendFormat( "{0} ", n );

}

Console.WriteLine( sb.ToString() );

}

Console.WriteLine();

for( int i = 0; i < jagged.Length; ++i ) {

StringBuilder sb = new StringBuilder();

for( int j = 0; j < jagged[i].Length; ++j ) {

sb.AppendFormat( "{0} ", jagged[i][j] );

}

Console.WriteLine( sb.ToString() );

}

}

}
```

如你所见，分配和创建交错数组比矩形数组稍微复杂一些，因为必须单独处理所有子数组的分配，而矩形数组是一次性分配完成的。注意输出结果呈现锯齿状，因为每个子数组的大小不同：

```
1 2
1 2 3 4 5
6 5 4
```

在示例中，我展示了两种遍历数组的方法，只是为了说明访问交错数组中单个项的语法，以及该语法与访问矩形数组中项的语法有何不同。该语法类似于 C++ 和 Java。使用 `foreach` 方法遍历数组更加优雅，并且正如我稍后将介绍的，使用 `foreach` 允许你使用相同的代码来遍历可能不是数组的集合。

■**注意** 最好使用 `foreach` 来遍历数组和集合。这样，你以后可以更改容器的类型，只要它支持 `IEnumerable` 接口，`foreach` 块就无需更改。如果你改用 `for` 循环，则可能需要更改用于访问每个单独元素的方法。此外，`foreach` 处理数组具有非零下界的情况。



使用交错数组而非矩形数组通常更有意义。例如，当从数据库读取信息时，顶层数组中的每个条目可能代表一个集合，而每个子集合中的项数可能差异很大。如果大多数子集合只包含少量项，但其中一个包含 100 项，那么矩形数组会浪费大量空间，因为它会为每个子集合分配 100 个条目，无论实际情况如何。交错数组通常更节省空间，但代价是访问交错数组中的项时需要更加小心，因为你不能假设每个子数组包含相同数量的项。

■**注意** 交错数组可能在计算效率上更高，因为交错数组通常是单维、下界为零的数组，CLR 会将其表示为向量，如前文所述。

**集合类型**

自 .NET Framework 诞生以来，它便提供了多种集合类型，用于管理从可扩展数组（通过 ArrayList）、队列（Queue）、栈（Stack）到字典（通过 HashTable 类）等各种数据结构。多年来，.NET Framework 的新版本不断扩展了这些类型。通常，集合是指任何持有对象集合并实现 `IEnumerable` 或 `IEnumerable<T>` 的类型。集合中的对象通常以问题领域定义的某种方式相互关联。

我假设你已经熟悉 .NET 1.1 中可用的非泛型集合类型和集合接口——具体来说，是定义在 `System.Collections` 和 `System.Collections.Specialized` 命名空间中的那些。你可以在 MSDN 中找到大量相关文档。在接下来的讨论中，我将旧集合类型称为非泛型集合类型，以区别于定义在 `System.Collections.Generic` 和 `System.Collections.ObjectModel` 命名空间中的新集合类型和接口。

**比较 ICollection<T> 与 ICollection**

从 .NET 2.0 Framework 开始，集合类型最明显的补充是定义在 `System.Collections.Generic` 命名空间中的类型。这些类型是强类型的，从而为编译器提供了更强的类型安全工具，以便在编译时发现类型不匹配的错误。此外，当用于包含值类型时，它们效率更高，因为没有不必要的装箱操作。可以说，所有泛型集合类型的根类型是 `ICollection<T>`。以下是它的声明：
```csharp
public interface ICollection<T> : IEnumerable<T>, IEnumerable
{
    int Count { get; }
    bool IsReadOnly { get; }
    void Add( T item );
    void Clear();
    bool Contains( T item );
    void CopyTo( T[] array, int arrayIndex );
    bool Remove( T item );
}
```
为了便于比较，我也列出了非泛型 `ICollection` 接口的定义：
```csharp
public interface ICollection : IEnumerable
{
    int Count { get; }
    bool IsSynchronized { get; }
    object SyncRoot { get; }
    void CopyTo( Array array, int index );
}
```
现在，让我们看看这些差异及其对代码的影响。非泛型集合一直缺少的一个特性是用于管理集合内容的统一接口。例如，非泛型的 `Stack` 和 `Queue` 类型都有 `Clear` 方法来清除其内容。正如预期，它们都实现了 `ICollection`。然而，由于 `ICollection` 不包含任何修改方法，你通常无法在代码中以多态方式处理这两个类型的实例。因此，你总是需要将实例变量强制转换为 `Stack` 类型才能调用 `Stack.Clear()`，并强制转换为 `Queue` 类型才能调用 `Queue.Clear()`。

`ICollection<T>` 通过声明一些修改集合的方法来帮助解决这个问题。与大多数通用解决方案一样，它并不一定适用于所有情况。例如，`ICollection<T>` 还声明了一个 `IsReadOnly` 属性，因为有时你需要在设计中引入不可变集合。对于这些情况，你应期望调用 `Add()`、`Clear()` 和 `Remove()` 会抛出 `InvalidOperationException`。

■**注意** 为了获得更好的性能，建议调用代码先检查 `IsReadOnly` 属性以确定此类操作是否被禁止，从而完全避免异常。

由于 `ICollection<T>` 的一个主要目的是提供更强的类型安全，因此 `ICollection<T>` 提供其强类型版本的 `CopyTo()` 方法也就合情合理了。`ICollection.CopyTo()` 只知道第一个参数是一个数组，而 `ICollection<T>.CopyTo()` 还提供了数组的秩以及包含的类型。显然，你只能将一维数组传递给 `ICollection<T>.CopyTo()`。事实上，非泛型的 `ICollection.CopyTo()` 也只接受一维数组，但由于编译器在编译时无法确定 `System.Array` 类型的秩，如果你将多维数组传递给 `ICollection.CopyTo()` 的正确实现，就会在运行时抛出 `ArgumentException` 类型的异常。注意，我说的是“正确的实现”。不仅 `ICollection.CopyTo()` 的调用者应该知道这个规则，实现 `ICollection` 的类型也应该知道。

`ICollection<T>.CopyTo()` 中增加的类型信息不仅保护了调用者和实现者免于犯此错误，还提供了更高的效率。

你会注意到，所有泛型集合类型都同时实现了 `ICollection<T>` 和 `ICollection`。这两个接口都为容器类型提供了有用的功能。`ICollection` 中与 `ICollection<T>` 重叠的任何方法都应显式实现。

■**注意** 在定义自己的集合类型时，除非有充分的理由不这样做，否则应从 `System.Collections.ObjectModel` 命名空间中的 `Collection<T>` 派生。例如，`Collection<T>` 可能包含你不想要的功能，或者你必须明确指定项在集合中的存储方式。当你不从 `Collection<T>` 派生时，你的工作会繁重得多，因为你必须重新实现 `Collection<T>` 已经实现的大部分功能。

**集合同步**

`ICollection` 中存在但泛型版本中缺少的一个功能是跨所有集合处理多线程同步的机制。默认情况下，大多数集合类型是不同步的。你可以访问 `IsSynchronized` 属性来确定集合是否已同步。大多数情况下，包括 `System.Array`，答案都是 `false`。然而，有时在从多个线程访问这些集合时，你需要同步。



控制对 `ICollection.IsSynchronized` 返回 false 的集合进行同步有几种方法。最基本的方法是使用 `ICollection.SyncRoot` 属性，该属性返回一个对象，你可以随后将其与 `System.Monitor`（通常通过 C# 的 `lock` 语句）一起使用，以保护对集合的访问。以这种方式处理，在访问集合时能提供更大的灵活性，因为你可以精确控制锁的获取和释放时机。然而，确保锁被正确处理的责任落在了你身上，因为集合本身不会在内部尝试获取锁。

■**注意** 选择如何实现同步，是在设计实现 `ICollection` 的新集合时一个经典的工程权衡决策。你可以在集合内部实现同步，但不需要同步的客户端会因此付出性能代价。你也可以通过实现 `ICollection.SyncRoot` 将同步外部化，但这需要依赖客户端来正确管理同步。

在两者之间做出选择时，你应该充分考虑你的应用领域。

在某些情况下，集合类型会直接为 `ICollection.SyncRoot` 返回 `this`。因此，重要的是，你永远不要通过将集合引用传递给 `System.Monitor` 来同步对它的访问。相反，始终使用通过 `SyncRoot` 属性获取的对象，即使它实际上可能返回 `this`。

作为手动管理 `SyncLock` 的替代方案，标准库中的大多数非泛型集合类型都实现了一个 `Synchronized` 方法，该方法返回一个包装了集合并为你管理同步锁的对象。在创建你自己的集合类型时，你可能需要考虑应用相同的模式。通过使用 `Synchronized` 方法返回的包装器，使用该集合的客户端代码无需更改即可在多线程环境中工作。在实现你自己的集合时，始终允许客户端选择是否使用同步，并且永远不要强制他们使用。

**列表**

`ICollection<T>` 中缺少的一个东西（并且有充分的理由）是索引器，它允许你使用熟悉的数组访问语法来访问集合中的项。事实上，并非所有实现 `ICollection<T>` 的具体类型都需要有索引器，并且在某些情况下，它们拥有索引器是没有意义的。例如，整数列表的索引器可能接受一个 `int` 类型的参数，而字典类型的索引器则接受一个与字典中键类型相同的参数类型。

如果你正在定义一个适合通过索引访问项的集合，那么你希望该集合实现 `IList<T>`。具体的泛型列表集合类型通常实现 `IList<T>` 和 `IList` 接口。`IList<T>` 实现 `ICollection<T>`，而 `IList` 实现 `ICollection`，因此任何列表类型也都是集合类型。`IList<T>` 接口如下所示：

```csharp
public interface IList<T> : ICollection<T>, IEnumerable<T>, IEnumerable
{
    T this[ int index ] { get; set; }
    int IndexOf( T item );
    void Insert( int index, T item );
    void RemoveAt( int index );
}
```

`IList` 接口稍微大一些：

```csharp
public interface IList : ICollection, IEnumerable
{
    bool IsFixedSize { get; }
    bool IsReadOnly { get; }
    object this[ int index ] { get; }
    int Add( object value );
    void Clear();
    bool Contains( object value );
    int IndexOf( object value );
    void Insert( int index, object value );
    void Remove( object value );
    void RemoveAt( int index );
}
```

如你所见，`IList<T>` 和 `IList` 之间存在一些重叠，但 `IList` 中有许多有用的属性和方法，是像 `List<T>` 这样的泛型容器或你创建的任何其他泛型列表所想要的。与 `ICollection<T>` 和 `ICollection` 一样，典型的模式是实现这两个接口。你应该显式实现 `IList` 中与 `IList<T>` 功能重叠的方法，这样访问它们的唯一方式就是先将实例引用转换为 `IList` 类型。

■**注意** 通常，在实现你自己的列表类型时，你应该从 `System.Collections.ObjectModel` 命名空间中的 `Collection<T>` 派生你的实现。

**字典**

.NET 2.0 Framework 引入了 `IDictionary<TKey, TValue>` 类型，作为 `IDictionary` 的泛型（因此也是强类型）对应物。像往常一样，实现 `IDictionary<TKey, TValue>` 的具体类型也应该实现 `IDictionary`。两者之间存在大量重叠，并且泛型接口声明了 `IDictionary` 中某些属性和方法的类型安全版本。然而，`IDictionary<TKey, TValue>` 上还有一个名为 `TryGetValue` 的新方法，你可以使用它来尝试根据给定的键获取值。该方法通过 `out` 参数返回值，而方法的实际返回值指示该项是否在字典中。虽然你也可以使用索引器并在项不存在时捕获 `KeyNotFoundException` 来做同样的事情，但如果你知道该项可能不存在，避免异常总是更高效的。出于控制流的目的使用异常是一种应该避免的做法，原因有二。首先，将异常用于控制流效率低下，因为异常开销很大。其次，它淡化了异常是真正异常事件这一事实。

当使用异常进行控制流时，你是在用异常来处理预期的事件。你会在整个 .NET Framework 中发现更多这种 `Try...` 方法调用模式，因为 .NET 团队做出了协调一致的努力来避免此类效率瓶颈。

■**注意** 在实现泛型字典时，你有几个派生实现的选择。首先，你可以使用 `SortedDictionary<TKey, TValue>`，它提供 O(log n) 的检索，并实现 `IDictionary<TKey, TValue>` 以及集合接口。然而，你也可以选择使用 `System.Collections.ObjectModel` 命名空间中的 `KeyedCollection<TKey, TValue>`。虽然它实际上并未实现字典接口，但它在大多数情况下提供 O(1) 的检索。更多详细信息，请参阅 MSDN 文档。

**集合**

.NET 3.5 Framework 引入了另一个有用的集合类，称为 `HashSet`，它定义在 `System.Collections.Generic` 命名空间中。`HashSet` 实现了你所期望的典型集合操作。例如，你可以调用 `IntersectWith` 方法来修改当前集合，使其包含当前项与给定的 `IEnumerable<T>` 类型中包含的项的交集。相反，`UnionWith` 修改当前集合以包含两个集合的并集。其他有用的方法包括 `IsSubsetOf`、`IsSupersetOf`、`ExceptWith`、`SymmetricExceptWith`、`Contains` 等。这些只是集合可用的几个有用方法。

■**注意** 请注意，`HashSet` 实现的各种集合操作方法接受 `IEnumerable<T>` 类型的参数。这非常方便，因为它允许你将任何集合类型用作这些方法的参数，而不仅仅是 `HashSet` 实例。



与集合操作的典型情况一致，你只能向 `HashSet` 的实例添加唯一的值。例如，如果你已经向一个 `HashSet<int>` 实例添加了值 1、2 和 3，那么你就不能再添加与这些值中任何一个对应的整数。这就是 `Add` 方法返回一个布尔值以指示操作是否成功的原因。在这种情况下抛出异常效率低下，因此结果通过 `Add` 的返回值来指示。

**System.Collections.ObjectModel**

对于那些需要定义自己集合类型的人来说，你会发现 `System.Collection.ObjectModel` 命名空间中定义的类型非常有用。事实上，如果可能的话，你应该从该命名空间中的对象派生你的实现。这个命名空间只包含三种类型，而该命名空间的存在本身也引发了一些争议。将这些类型分离到它们自己的命名空间主要有两个原因。首先，Visual Basic 环境已经包含了一个由其默认导入的命名空间实现的 `Collection` 类型，Visual Basic 团队担心 VB 用户可能会因为在 IntelliSense 中看到两个名称相似但行为截然不同的类型而感到困惑。其次，基类库（BCL）团队认为用户很少需要这个命名空间中的类型。这种说法是否正确，将随着时间的推移而得到验证。我的观点是，这些类型对于编写库或供他人使用的代码极其有用。微软的一项指南甚至建议，在公开集合时，你应该考虑创建这些类型的子类，即使只是为了提供一个更丰富的类型名称来描述该集合以及一个易于访问的扩展点。

8733c09CMP2.qrk 9/26/07 6:43 PM 第 236 页

**236**

第 9 章 ■ 数组、集合类型和迭代器

如果你正在定义自己的集合类型，这些类型会非常有用。你可以轻松地从 `Collection<T>` 派生你的类型，以获得默认的集合行为，包括实现 `ICollection<T>`、`IList<T>` 和 `IEnumerable<T>`。`Collection<T>` 还实现了非泛型接口 `ICollection`、`IList` 和 `IEnumerable`。但是，你可能需要显式地将类型转换为这些接口之一，才能访问它们的属性和方法，因为其中许多是显式实现的。此外，`Collection<T>` 类型使用 NVI 模式 7 为派生类型提供一组可以重写的受保护虚方法。我不会在此列出 `Collection<T>` 的完整公共接口，因为你可以在 MSDN 文档中找到详细信息。

然而，你可以重写的受保护虚方法如下所示：
```csharp
public class Collection<T> : ICollection<T>, IList<T>, IEnumerable<T>, ICollection, IList, IEnumerable
{
    ...
    protected virtual void ClearItems();
    protected virtual void InsertItem( int index, T item );
    protected virtual void RemoveItem( int index );
    protected virtual void SetItem( int index, T item );
    ...
}
```

你不能通过重写这些方法来修改集合的存储位置。`Collection<T>` 管理项目的存储，项目通过一个类型为 `IList<T>` 的私有字段在内部持有。但是，你可以重写这些方法来管理由这些操作触发的额外信息。只需确保在你的重写中调用基类的版本即可。

最后，`Collection<T>` 类型提供了两个构造函数：一个创建空实例，另一个接受一个 `IList<T>`。构造函数将传入的 `IList<T>` 实例的内容，按照从 `IList<T>.GetEnumerator()` 返回的枚举器所提供的顺序复制到新集合中。这个顺序很重要，因为你在下一节关于枚举器和迭代器块的内容中会看到一种控制它的方法。源列表的枚举器实现可以通过提供适当的枚举器实现，来执行诸如反转项目放入集合时的顺序等操作。就个人而言，我认为 `Collection<T>` 应该提供更多接受 `IEnumerator<T>` 和 `IEnumerable<T>` 接口的构造函数，以便提供更灵活的填充集合的方式。你可以通过将额外的构造函数引入到从 `Collection<T>` 派生的类型中来解决这个问题，如下所示：
```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;

public class MyCollection<T> : Collection<T>
{
    public MyCollection() : base() {
    }

    public MyCollection( IList<T> list )
        : base(list) { }

    public MyCollection( IEnumerable<T> enumerable )
        : base() {
        foreach( T item in enumerable ) {
            this.Add( item );
        }
    }

    public MyCollection( IEnumerator<T> enumerator )
        : base() {
        while( enumerator.MoveNext() ) {
            this.Add( enumerator.Current );
        }
    }
}

public class EntryPoint
{
    static void Main() {
        MyCollection<int> coll =
            new MyCollection<int>( GenerateNumbers() );
        foreach( int n in coll ) {
            Console.WriteLine( n );
        }
    }

    static IEnumerable<int> GenerateNumbers() {
        for( int i = 4; i >= 0; --i ) {
            yield return i;
        }
    }
}
```
在 `Main` 方法中，你可以看到通过传入 `GenerateNumbers` 方法返回的 `IEnumerable<int>` 类型来创建 `MyCollection<int>` 的实例。如果 `GenerateNumbers` 方法中的 `yield` 关键字对你来说很陌生，那可能是因为它是 C# 2.0 中新增的特性。我将在本章稍后部分解释这个关键字。本质上，它定义了一个所谓的*迭代器块*，它会从代码中创建一个由编译器生成的枚举器。创建了 `MyCollection<T>` 构造类型后，你仍然可以持有它并仅通过 `Collection<T>` 引用来使用它。毕竟，`MyCollection<T>` 是一种 `Collection<T>`。顺便提一下，我没有费心去创建接受非泛型 `IEnumerable` 和 `IEnumerator` 的构造函数，仅仅是因为我更倾向于更强的类型安全性。

你可能已经注意到 `System.Collections.Generic` 命名空间中存在 `List<T>`。在需要向使用者提供泛型列表类型时，你可能会倾向于在应用程序中使用 `List<T>`。但是，请考虑使用 `Collection<T>` 而不是 `List<T>`。`List<T>` 没有实现 `Collection<T>` 所实现的受保护虚方法。因此，如果你从 `List<T>` 派生列表类型，那么当列表发生修改时，你的派生类型将无法响应。另一方面，当你需要在类型中嵌入一个原始的类似列表的存储实现时，`List<T>` 是一个很好的工具，因为它没有像 `Collection<T>` 那样的虚方法调用，因此效率更高。

7. 我在第 13 章中描述了 NVI 模式。

8733c09CMP2.qrk 9/26/07 6:43 PM 第 237 页

第 9 章 ■ 数组、集合类型和迭代器

**237**



`System.Collections.ObjectModel` 命名空间中的另一个有用类型是 `ReadOnlyCollection<T>`，它是一个包装器，可用于实现只读集合。由于 C# 语言缺少像 C++ 中的 `const` 关键字，因此在必要时创建不可变类型并将其传递给方法以替代 `const` 参数至关重要。`ReadOnlyCollection<T>` 的构造函数接受 `IList<T>` 参数类型。因此，你可以使用 `ReadOnlyCollection<T>` 包装任何实现 `IList<T>` 的类型，包括 `Collection<T>`。自然地，如果用户访问 `ICollection<T>.IsReadOnly` 属性，返回值将为 `true`。任何时候用户调用修改方法（例如 `ICollection<T>.Clear()`），都会抛出 `NotSupportedException` 类型的异常。此外，为了调用修改方法，必须将 `ReadOnlyCollection<T>` 引用强制转换为包含该方法的接口，因为 `ReadOnlyCollection<T>` 显式实现了所有修改方法。显式实现这些方法的最大好处是帮助你在编译时避免使用它们。

8733c09CMP2.qrk 9/26/07 6:43 PM 第 238 页

**238**

第 9 章 ■ 数组、集合类型和迭代器

**效率**

当有选择余地时，应始终优先使用泛型集合类型而非非泛型版本，因为前者具有更高的类型安全性和效率。让我们更仔细地考虑效率方面。当包含值类型时，泛型类型可以避免任何不必要的装箱和拆箱。装箱绝对是一种比拆箱昂贵得多的操作，因为装箱需要堆分配，而拆箱操作则不需要。Rico Mariani 在他的博客 *Rico Mariani's Performance Tidbits*8 中指出了许多其他效率瓶颈。他指出，开发团队花费了大量时间专门关注性能问题，并简化事物以使其更好。他提供的一个极好示例说明了 `List<T>` 在许多 `foreach` 迭代中如何比 `ArrayList` 快得多。然而，速度并非因为明显的装箱/拆箱原因，而是因为 `ArrayList` 使用了过多的虚方法，尤其是在枚举期间。`ArrayList.GetEnumerator()` 是虚方法，并且嵌套的枚举器类型 `ArrayListEnumeratorSimple` 也虚实现了 `MoveNext()` 方法和 `Current` 属性。这导致在枚举期间需要调用大量昂贵的虚方法。除非你像疯狂的恶魔一样枚举 `ArrayList`，否则你不会注意到这种性能损失，但这正好说明了 BCL 开发团队最近在效率方面投入了多少关注。

这是一个很好的例子，说明为什么你需要清晰地分析你的类设计，以确保你有充分的理由使你的类可继承。除非你确信有人需要重写它，否则不要将方法设为虚方法；如果确实需要，请确保使用第 13 章中介绍的 NVI 模式。我坚信，除非你绝对确定人们有充分的理由想要继承你的类，否则你应该倾向于创建密封类。如果你想不出他们想要继承的理由，就不要仅仅因为认为将来有人可能想出好理由而将其保持非密封。如果你想不出好理由，那么你很可能在设计类时没有考虑到继承，并且对于任何从你的类派生的类来说，它可能无法按预期工作。可继承性应该是一个有意识的设计决策，而不是下意识的。

■**注意** 即使你的类派生自使用虚方法的类，将其声明为 `sealed` 也会更高效，因为编译器在通过派生类型的引用调用这些虚方法时，可以以非虚方式调用它们。

到目前为止提到的所有内容都有一个警告：在不了解后果的情况下过度使用泛型或任何特性，从来都不是好事。每当创建一个完全构造的类型时，运行时必须在内存中生成该代码。此外，从具有静态字段的泛型类型创建的完全构造类型，每个类型都会获得自己的静态字段副本。而且，它们都会获得自己的静态构造函数版本。因此，如果泛型包含如下字段：`public class MyGeneric<T> { public static int staticField; }`，那么 `MyGeneric<int>.staticField` 和 `MyGeneric<long>.staticField` 将引用不同的存储位置。

这个故事的寓意是，你必须权衡工程上的利弊。虽然泛型有助于避免装箱并通常生成更高效的代码，但它们也可能增加应用程序工作集的大小。如果有疑问，请使用性能分析工具测量结果，以确定正确的路线。

8. 你可以在 http://blogs.msdn.com/ricom/ 找到 Rico 的博客。

8733c09CMP2.qrk 9/26/07 6:43 PM 第 239 页

第 9 章 ■ 数组、集合类型和迭代器

**239**

**IEnumerable<T>、IEnumerator<T>、IEnumerable 和 IEnumerator**

你已经了解了如何使用 C# `foreach` 语句方便地遍历对象集合，包括 `System.Array`、`ArrayList`、`List<T>` 等。这是如何工作的？答案是，每个期望与 `foreach` 一起工作的集合都必须实现 `IEnumerable<T>` 或 `IEnumerable` 接口，`foreach` 使用该接口获取一个知道如何枚举（或迭代）集合中项的对象。从 `IEnumerable<T>` 获取的迭代器对象必须实现 `IEnumerator<T>` 或 `IEnumerator` 接口。泛型集合类型通常实现 `IEnumerable<T>`，而枚举器对象实现 `IEnumerator<T>`。`IEnumerable<T>` 派生自 `IEnumerable`，`IEnumerator<T>` 派生自 `IEnumerator`。这允许你在使用非泛型集合的地方使用泛型集合。严格来说，你的集合类型不需要实现枚举器，并且如果你通过实现 `IList<T>` 提供了索引运算符，用户可以使用 `for` 循环遍历集合。然而，这样做不会让你交到很多朋友，而且一旦我向你展示使用迭代器块创建枚举器是多么容易，你就会发现实现 `IEnumerable<T>` 和 `IEnumerator<T>` 是小菜一碟。

你们中的许多人可能已经熟悉非泛型枚举器接口以及如何在你的集合类型上实现枚举器。在本节的其余部分，我将快速介绍从头开始创建枚举器的要点，并迅速过渡到如何使用迭代器块以新的改进方式创建枚举器。如果你愿意，可以跳到下一节关于迭代器的内容。或者，如果你想复习一下实现枚举器，请继续阅读本节的其余部分。

`IEnumerable<T>` 接口的存在是为了让客户端有一种定义良好的方式来获取集合上的枚举器。以下代码定义了 `IEnumerable<T>` 和 `IEnumerable` 接口：

```csharp
public interface IEnumerable<T> : IEnumerable
{
    IEnumerator<T> GetEnumerator();
}

public interface IEnumerable
{
    IEnumerator GetEnumerator();
}
```

由于两个接口都实现了具有相同重载签名的 `GetEnumerator()`（记住，返回值不参与重载解析），任何实现 `IEnumerable<T>` 的集合都需要显式实现其中一个 `GetEnumerator` 方法。最合理的做法是显式实现非泛型的 `IEnumerable.GetEnumerator` 方法。`IEnumerator<T>` 和 `IEnumerator` 接口如下所示：

```csharp
public interface IEnumerator<T> : IEnumerator, IDisposable
{
    T Current { get; }
}

public interface IEnumerator
{
    object Current { get; }
    bool MoveNext();
    void Reset();
}
```

8733c09CMP2.qrk 9/26/07 6:43 PM 第 240 页

**240**



第 9 章 ■ 数组、集合类型与迭代器

同样，这两个接口实现了一个具有相同签名的成员，在本例中就是 `Current` 属性。在实现 `IEnumerator<T>` 时，你应该显式实现 `IEnumerator.Current`。另外，请注意 `IEnumerator<T>` 实现了 `IDisposable` 接口。稍后我会解释为什么这是一件好事。

现在，我将向你展示如何为自定义集合类型实现 `IEnumerable<T>` 和 `IEnumerator<T>`。优秀的老师总是会在介绍“简单方法”之前，先教你如何用“困难方法”完成某件事。我认为这种技巧很有用，因为它能迫使你理解底层发生了什么。当你了解了底层机制后，在使用“简单方法”时，就能更熟练地处理可能出现的各种技术细节。让我们通过引入一个自定义整数集合的例子，来看看如何用困难方法实现 `IEnumerable<T>` 和 `IEnumerator<T>`。我将展示如何实现泛型版本，因为这意味着你也必须同时实现非泛型版本。在这个例子中，我没有实现 `ICollection<T>`，以免使示例过于杂乱，因为我主要关注的是枚举接口：

```csharp
using System;
using System.Threading;
using System.Collections;
using System.Collections.Generic;

public class MyColl<T> : IEnumerable<T>
{
    public MyColl( T[] items ) {
        this.items = items;
    }

    public IEnumerator<T> GetEnumerator() {
        return new NestedEnumerator( this );
    }

    IEnumerator IEnumerable.GetEnumerator() {
        return GetEnumerator();
    }

    // 枚举器定义。
    class NestedEnumerator : IEnumerator<T>
    {
        public NestedEnumerator( MyColl<T> coll ) {
            Monitor.Enter( coll.items.SyncRoot );
            this.index = -1;
            this.coll = coll;
        }

        public T Current {
            get { return current; }
        }

        object IEnumerator.Current {
            get { return Current; }
        }

        public bool MoveNext() {
            if( ++index >= coll.items.Length ) {
                return false;
            } else {
                current = coll.items[index];
                return true;
            }
        }

        public void Reset() {
            current = default(T);
            index = 0;
        }

        public void Dispose() {
            try {
                current = default(T);
                index = coll.items.Length;
            }
            finally {
                Monitor.Exit( coll.items.SyncRoot );
            }
        }

        private MyColl<T> coll;
        private T current;
        private int index;
    }

    private T[] items;
}

public class EntryPoint
{
    static void Main() {
        MyColl<int> integers =
            new MyColl<int>( new int[] {1, 2, 3, 4} );
        foreach( int n in integers ) {
            Console.WriteLine( n );
        }
    }
}
```

■**注意** 在大多数实际场景中，你会从 `Collection<T>` 派生自定义集合类，并免费获得 `IEnumerable<T>` 的实现。

这个示例用一组预设的整数初始化了 `MyColl<T>` 内部的数组，这样枚举器就有数据可以处理了。当然，一个真正的容器应该实现 `ICollection<T>`，以便你能动态地向集合中添加元素。`foreach` 语句会展开为代码，通过调用 `IEnumerable<T>` 接口上的 `GetEnumerator` 方法来获取一个枚举器。在这种情况下，编译器足够聪明，会使用 `IEnumerator<T>.GetEnumerator()` 而不是 `IEnumerator.GetEnumerator()`。一旦获取了枚举器，它就会启动一个循环：首先调用 `MoveNext()`，然后用 `Current` 返回的值初始化变量 `n`。如果循环中没有其他退出路径，循环会一直持续到 `MoveNext()` 返回 `false`。此时，枚举器完成了对集合的枚举，你必须调用枚举器上的 `Reset()` 方法才能再次使用它。

尽管你可以显式创建并使用枚举器，但我建议你改用 `foreach` 结构。这样需要编写的代码更少，也就意味着引入意外错误的机会更少。当然，你可能也有充分的理由直接操作枚举器。例如，你的枚举器可能实现了特定于具体枚举器类型的特殊方法，而这些方法需要在枚举集合时调用。如果你必须直接操作枚举器，请务必始终在 `using` 块内进行，因为 `IEnumerator<T>` 实现了 `IDisposable`。

请注意，默认情况下枚举器中并没有内置同步机制。因此，一个线程可能正在枚举集合，而另一个线程却在修改它。如果在枚举器引用集合时修改了集合，那么该枚举器在语义上就是无效的，后续使用可能会产生未定义的行为。如果必须在这样的情况下保持完整性，那么你可能希望枚举器通过 `ICollection.SyncRoot` 属性提供的对象来锁定集合。获取锁的明显位置是在枚举器的构造函数中。但是，你也必须在某个时刻释放锁。你已经知道，为了提供这种确定性的清理，你必须实现 `IDisposable` 接口。这正是 `IEnumerator<T>` 实现 `IDisposable` 接口的原因之一。此外，`foreach` 语句生成的代码会在底层创建一个 `try/finally` 块，并在 `finally` 块中调用枚举器的 `Dispose()` 方法。你可以在前面的例子中看到这种技术的实际应用。

**生成集合的类型**

我已经提到过，当枚举器正在枚举集合时，集合的内容可能会发生变化。如果集合发生变化，可能会使枚举器失效。在接下来的关于迭代器的章节中，我将展示如何创建一个在枚举时锁定对容器访问的枚举器。虽然这是可行的，但从效率的角度来看，这可能不是最佳做法。例如，如果遍历集合中的所有项需要很长时间怎么办？`foreach` 循环可能会对每个项进行一些耗时的处理，在此期间，其他人可能会被阻止修改集合。

在这种情况下，让 `foreach` 循环遍历集合的副本而不是原始集合本身可能是有意义的。如果你决定这样做，就需要确保你理解集合的副本意味着什么。如果集合包含值类型，那么副本就是深拷贝，只要其中的值类型内部不持有引用类型。如果集合包含引用类型，你需要决定集合的副本是否必须克隆每个包含的项。无论哪种方式，最好有一个设计指南来遵循，以便知道何时返回副本。

当前，在从你的类型中返回集合类型时，经验法则是：始终从方法返回集合的副本，而通过类型的属性访问时则返回实际集合的引用。虽然这条规则并非一成不变，你也完全没有义务遵循它，但它在语义上确实有一定道理。方法往往表示你在对类型执行某种操作，并且你可能期望从该操作中获得结果。另一方面，属性访问往往表示你需要直接访问对象本身的状态。因此，这条经验法则在语义上是合理的。总的来说，将这种语义分离应用到类型中的所有属性和方法上是很有意义的。

**迭代器**



在上一节中，我展示了一个为集合类型创建枚举器的粗略且轻量级的示例。当你重复执行几次后，这项任务就会变得单调乏味。而一旦任务变得单调，我们人类就更容易犯一些低级错误。C# 引入了一种名为迭代器块的新构造，使这项任务变得简单得多。在我深入探讨迭代器的繁琐细节之前，让我们先快速看一下如何完成与上一节示例相同的任务。这就是我所说的“简便方法”：

using System;

using System.Collections;

using System.Collections.Generic;

public class MyColl<T> : IEnumerable<T>

{

    public MyColl( T[] items ) {

        this.items = items;

    }

    public IEnumerator<T> GetEnumerator() {

        foreach( T item in items ) {

            yield return item;

        }

    }

    IEnumerator IEnumerable.GetEnumerator() {

        return GetEnumerator();

    }

    private T[] items;

}

public class EntryPoint

{

    static void Main() {

        MyColl<int> integers =

            new MyColl<int>( new int[] {1, 2, 3, 4} );

        foreach( int n in integers ) {

            Console.WriteLine( n );

        }

    }

}

没有比这更简单的了。请注意，上一节示例中的枚举器实现已简化为 `GetEnumerator` 方法中的三行代码。

整个方法的关键在于 `yield` 关键字。`yield` 关键字的存在将这段代码定义为一个 yield 块。当你第一次看到它时，可能会有点困惑，难以理解到底发生了什么。当调用 `GetEnumerator()` 时，包含 `yield` 语句的方法中的代码实际上并不会立即执行。相反，编译器会生成一个枚举器类，该类包含 yield 块代码。返回的是该类的一个实例。因此，当 `Main()` 中的 `foreach` 语句调用 `IEnumerator<T>` 方法时，yield 块中的代码才会被使用。

上一节示例中缺少的一个内容是同步。让我们探讨如何为 yield 块返回的枚举器添加同步。以下是之前 `GetEnumerator` 方法的替代版本：

public IEnumerator<T> GetEnumerator() {

    lock( items.SyncRoot ) {

        for( int i = 0; i < items.Length; ++i ) {

            yield return items[i];

        }

    }

}

这简直简单得令人惊叹！为了举例说明，我改变了遍历集合的方式，使用 `for` 循环而不是 `foreach`。现在，让我解释一下编译器在这里施展了什么魔法。和之前一样，yield 块代码不会立即执行。相反，会返回一个枚举器对象。在内部，枚举器可以处于几种状态之一。第一次在枚举器上调用 `MoveNext()` 时，代码块会一直执行到遇到第一个 `yield` 语句。

每次后续调用 `MoveNext()` 都会继续执行循环，直到遇到 `yield break` 语句或循环执行到方法末尾。一旦发生这种情况，枚举器就会进入其最终状态，你无法再使用它来枚举集合。实际上，`Reset` 方法不能用于从 yield 块生成的枚举器，如果你调用它，会抛出 `NotSupportedException`。在枚举结束时，yield 块中的任何 `finally` 块都会按预期执行。在这种情况下，这意味着释放锁，因为 C# 的 `lock` 语句在底层归结为 `try/finally` 构造。此外，如果枚举器在循环结束前被释放，编译器会足够智能地将 `finally` 块中的代码放入枚举器的 `Dispose()` 实现中，以确保锁始终被释放。



如你所见，使用迭代器时，编译器在幕后为你做了大量工作。作为最后一个示例，我展示了遍历此集合中元素的另一种方法：`public IEnumerator<T> GetEnumerator( bool synchronized ) {`

`if( synchronized ) {`

`Monitor.Enter( items.SyncRoot );`

`}`

`try {`

`int index = 0;`

`while( true ) {`

`if( index < items.Length ) {`

`yield return items[index++];`

`} else {`

`yield break;`

`}`

`}`

`}`

`finally {`

`if( synchronized ) {`

`Monitor.Exit( items.SyncRoot );`

`}`

`}`

`}`

`public IEnumerator<T> GetEnumerator() {`

`return GetEnumerator( false );`

`}`

这并不是一种优雅的遍历元素方式，但我希望向你展示一个使用 `yield break` 语句的示例。另外，请注意我创建了一个新的 `GetEnumerator` 方法，它接受一个 `bool` 参数，用于指示调用者需要同步枚举器还是非同步枚举器。这里需要注意的重要一点是，编译器创建的枚举器对象现在拥有一个名为 `synchronized` 的公共字段。传递给包含 `yield` 块的方法的任何参数，都会作为公共字段添加到生成的枚举器类中。

■**注意** 由于从 `yield` 块生成的枚举器会捕获局部变量和参数，因此在实现 `yield` 块的方法上尝试声明 `ref` 或 `out` 参数是无效的。

8733c09CMP2.qrk 9/26/07 6:43 PM 第 245 页

第 9 章 ■ 数组、集合类型和迭代器

**245**

你可能会争辩说，添加的字段应该是私有的而不是公共的，因为在枚举期间访问这些字段并修改公共字段确实会搞乱枚举器。

在这种情况下，如果你在枚举期间修改 `synchronized` 字段并将其更改为 `false`，其他实体将很难访问该集合，因为锁永远不会被释放。

即使你必须使用反射来访问从 `yield` 块生成的枚举器的公共字段，如果使用不当，这样做也很容易且危险。这并不是说这种技术没有用处，正如我在“前向、反向和双向迭代器”一节中演示如何创建双向迭代器时所示例的那样。

你可以通过引入众所周知的额外间接层来避免这个棘手的问题。

不要将 `GetEnumerator()` 的参数设为 `bool`，而是将其设为自定义的不可变类型，例如 `ImmutableBool`。以下示例展示了如何通过这种方式避免外部实体干扰编译器生成的枚举器的公共字段：`using System;`

`using System.Threading;`

`using System.Reflection;`

`using System.Collections;`

`using System.Collections.Generic;`

`public struct ImmutableBool`

`{`

`public ImmutableBool( bool b ) {`

`this.b = b;`

`}`

`public bool Value {`

`get { return b; }`

`}`

`private bool b;`

`}`

`public class MyColl<T> : IEnumerable<T>`

`{`

`public MyColl( T[] items ) {`

`this.items = items;`

`}`

`public IEnumerator<T> GetEnumerator(`

`ImmutableBool synchronized ) {`

`if( synchronized.Value ) {`

`Monitor.Enter( items.SyncRoot );`

`}`

`try {`

`foreach( T item in items ) {`

`yield return item;`

`}`

`}`

`finally {`

`if( synchronized.Value ) {`

`Monitor.Exit( items.SyncRoot );`

`}`

`}`

`}`

8733c09CMP2.qrk 9/26/07 6:43 PM 第 246 页

**246**

第 9 章 ■ 数组、集合类型和迭代器

`public IEnumerator<T> GetEnumerator() {`

`return GetEnumerator( new ImmutableBool(false) );`

`}`

`IEnumerator IEnumerable.GetEnumerator() {`

`return GetEnumerator();`

`}`

`private T[] items;`

`}`

`public class EntryPoint`

`{`

`static void Main() {`

`MyColl<int> integers =`

`new MyColl<int>( new int[] {1, 2, 3, 4} );`

`IEnumerator<int> enumerator =`

`integers.GetEnumerator( new ImmutableBool(true) );`

`// 获取对 synchronized 字段的引用。`

`object field = enumerator.GetType().`

`GetField("synchronized").GetValue( enumerator );` `while( enumerator.MoveNext() ) {`

`Console.WriteLine( enumerator.Current );`

`// 抛出异常。`

`field.GetType().GetProperty("Value").`

`SetValue( field, false, null );`

`}`

`}`

`}`



在 `Main` 方法中，你可以看到我直接使用了枚举器，而不是通过 `foreach`。尽管不推荐这样做，但我还是这么做了，因为我扮演的是一个想在枚举过程中修改枚举器状态的“邪恶开发者”。你可以在 `while` 循环中看到，我试图通过反射修改枚举器中 `ImmutableBool` 的属性值。这会抛出一个异常，因为该属性没有定义 setter。

■**注意** 熟悉反射复杂性的读者会意识到，代码在技术上有可能修改 `ImmutableBool` 实例内部的私有字段。然而，这要求代码通过 `ReflectionPermission` 代码访问安全（CAS）检查。除非运行此代码的人明确授予了该权限（这不太可能），否则此检查会失败。CAS 超出了本书的范围，但关于 CAS 的所有细节，包括如何扩展它以满足你的需求，我推荐阅读 Brian A. LaMacchia 等人所著的 *.NET Framework Security*（Upper Saddle River, NJ: Pearson Education, 2002）。

使用不可变类型，你可以高枕无忧，因为没有人能够篡改枚举器的状态并导致非常糟糕的事情发生。

8733c09CMP2.qrk 9/26/07 6:43 PM 第 247 页

第 9 章 ■ 数组、集合类型和迭代器

**247**

到目前为止，你已经了解了迭代器块在创建枚举器方面的便利性。然而，你也可以使用它们来生成可枚举类型。例如，假设你想遍历 2 的前几个幂。你可以这样做：

```csharp
using System;
using System.Collections.Generic;

public class EntryPoint
{
    static public IEnumerable<int> Powers( int from,
                                           int to ) {
        for( int i = from; i <= to; ++i ) {
            yield return (int) Math.Pow( 2, i );
        }
    }

    static void Main() {
        IEnumerable<int> powers = Powers( 0, 16 );
        foreach( int result in powers ) {
            Console.WriteLine( result );
        }
    }
}
```

在这个例子中，编译器生成了一个单一类型，它实现了四个接口：`IEnumerable<int>`、`IEnumerable`、`IEnumerator<int>` 和 `IEnumerator`。因此，这个类型既充当了可枚举类型，也充当了枚举器。底线是，任何包含 `yield` 块的方法必须返回 `IEnumerable<T>`、`IEnumerable`、`IEnumerator<T>` 或 `IEnumerator` 类型，其中 `T` 是该方法的 yield 类型。编译器会处理其余的事情。我建议你尽量使用泛型版本，因为它们可以避免值类型不必要的装箱，并增强类型安全引擎的能力。在前面的例子中，`from` 和 `to` 值作为公共字段存储在可枚举类型中，如本节前面所示。因此，如果你希望防止用户在枚举期间修改它们，可以考虑将它们封装在不可变类型中。

■**提示** *Framework Design Guidelines: Conventions, Idioms, and Patterns for Reusable .NET Libraries*（作者：Krzysztof Cwalina 和 Brad Abrams，Boston, MA: Addison-Wesley Professional, 2005）建议，一个类型永远不应同时实现 `IEnumerable<T>` 和 `IEnumerator<T>`，因为从语义上讲，一个类型要么是集合，要么是枚举器，不应同时是两者。然而，由 `yield` 块生成的对象违反了这一规则。对于手工编写的集合，你应该尽量遵守该规则，尽管很明显 C# 这样做是为了让 `yield` 块更有用。

**前向、反向和双向迭代器**

许多在其容器类型上支持迭代器的库都支持三种主要的迭代器风格：前向、反向和双向迭代器。前向迭代器类似于实现 `IEnumerator<T>` 的常规枚举器，.NET 库中容器类型的 `GetEnumerator` 方法通常公开这种迭代器。但是，如果你需要反向迭代器或双向迭代器呢？C# 迭代器使得创建这些东西变得非常容易。

8733c09CMP2.qrk 9/26/07 6:43 PM 第 248 页

**248**



第 9 章 ■ 数组、集合类型与迭代器

要为你的容器获取一个反向迭代器，你只需创建一个按逆序遍历集合中项的 yield 块即可。更方便的是，你通常可以将 yield 块声明在集合外部，如下例所示：

```csharp
using System;
using System.Collections.Generic;

public class EntryPoint
{
    static void Main() {
        List<int> intList = new List<int>();
        intList.Add( 1 );
        intList.Add( 2 );
        intList.Add( 3 );
        intList.Add( 4 );

        foreach( int n in CreateReverseIterator(intList) ) {
            Console.WriteLine( n );
        }
    }

    static IEnumerable<T> CreateReverseIterator<T>( IList<T> list ) {
        int count = list.Count;
        for( int i = count-1; i >= 0; --i ) {
            yield return list[i];
        }
    }
}
```

该示例的核心在于 `CreateReverseIterator<T>` 方法。此方法仅适用于 `IList<T>` 类型的集合，但你也可以轻松编写另一种形式的 `CreateReverseIterator<T>`，使其接受其他集合类型。在创建此类实用方法时，最好尽可能使接受的类型具有通用性。例如，能否通过接受 `ICollection<T>` 类型来使 `CreateReverseIterator<T>` 更具通用性？不能，因为 `ICollection<T>` 并未声明索引器。

不过，`IList<T>` 确实声明了索引器。

现在，让我们将注意力转向双向迭代器。为了从枚举器中构建一个双向迭代器，你需要能够切换其方向。正如我之前所示，通过接受参数并包含 yield 块的方法创建的枚举器，具有可修改的公共字段。尽管你必须使用反射来访问这些字段，但你仍然可以做到。首先，让我们看看双向迭代器的一个可能使用场景：

```csharp
static void Main() {
    LinkedList<int> intList = new LinkedList<int>();
    for( int i = 1; i < 6; ++i ) {
        intList.AddLast( i );
    }

    BidirectionalIterator<int> iter =
        new BidirectionalIterator<int>(intList,
                                       intList.First,
                                       TIteratorDirection.Forward);

    foreach( int n in iter ) {
        Console.WriteLine( n );
        if( n == 5 ) {
            iter.Direction = TIteratorDirection.Backward;
        }
    }
}
```

你需要一种方法来创建一个支持 `IEnumerable<T>` 的迭代器对象，然后在 `foreach` 语句中使用它来开始枚举。在 `foreach` 块内的任何时候，你都希望能够反转迭代方向。下面的示例展示了一个 `BidirectionalIterator` 类，它实现了上述使用模型：

```csharp
public enum TIteratorDirection {
    Forward,
    Backward
};

public class BidirectionalIterator<T> : IEnumerable<T>
{
    public BidirectionalIterator( LinkedList<T> list,
                                  LinkedListNode<T> start,
                                  TIteratorDirection dir ) {
        enumerator = CreateEnumerator( list,
                                       start,
                                       dir ).GetEnumerator();
        enumType = enumerator.GetType();
    }

    public TIteratorDirection Direction {
        get {
            return (TIteratorDirection) enumType.GetField("dir")
                                                .GetValue( enumerator );
        }
        set {
            enumType.GetField("dir").SetValue( enumerator,
                                               value );
        }
    }

    private IEnumerator<T> enumerator;
    private Type enumType;

    private IEnumerable<T> CreateEnumerator( LinkedList<T> list,
                                             LinkedListNode<T> start,
                                             TIteratorDirection dir ) {
        LinkedListNode<T> current = null;
        do {
            if( current == null ) {
                current = start;
            } else {
                if( dir == TIteratorDirection.Forward ) {
                    current = current.Next;
                } else {
                    current = current.Previous;
                }
            }

            if( current != null ) {
                yield return current.Value;
            }
        } while( current != null );
    }

    public IEnumerator<T> GetEnumerator() {
        return enumerator;
    }

    IEnumerator IEnumerable.GetEnumerator() {
        return GetEnumerator();
    }
}
```



从技术上讲，我本不必将枚举器包装在 `BidirectionalIterator` 类中。我本可以直接在 `foreach` 块内部通过反射访问 `direction` 变量。然而，要做到这一点，`foreach` 块内的代码需要知道传递给 `BidirectionalIterator.CreateEnumerator` 方法（该方法包含 `yield` 块）的参数名称。为了避免这种脱节的耦合，我将逻辑整理到了 `BidirectionalIterator` 包装类中，并提供了一个 `Direction` 属性来访问枚举器上的公共字段。

最后，下面的示例展示了如何使用相同的技术来实现一个循环迭代器。你可以将其用于游戏循环等场景，在这些场景中，你需要无限地遍历一组实体，每次遍历都更新它们的状态，直到请求退出：

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

public class EntryPoint
{
    static void Main() {
        LinkedList<int> intList = new LinkedList<int>();
        for( int i = 1; i < 6; ++i ) {
            intList.AddLast( i );
        }

        CircularIterator<int> iter =
            new CircularIterator<int>(intList,
                                      intList.First);

        int counter = 0;
        foreach( int n in iter ) {
            Console.WriteLine( n );
            if( counter++ == 100 ) {
                iter.Stop();
            }
        }
    }
}

public class CircularIterator<T> : IEnumerable<T>
{
    public CircularIterator( LinkedList<T> list,
                             LinkedListNode<T> start ) {
        enumerator = CreateEnumerator( list,
                                       start,
                                       false ).GetEnumerator();
        enumType = enumerator.GetType();
    }

    public void Stop() {
        enumType.GetField("stop").SetValue( enumerator, true );
    }

    private IEnumerator<T> enumerator;
    private Type enumType;

    private IEnumerable<T> CreateEnumerator( LinkedList<T> list,
                                             LinkedListNode<T> start,
                                             bool stop ) {
        LinkedListNode<T> current = null;
        do {
            if( current == null ) {
                current = start;
            } else {
                current = current.Next;
                if( current == null ) {
                    current = start;
                }
            }
            yield return current.Value;
        } while( !stop );
    }

    public IEnumerator<T> GetEnumerator() {
        return enumerator;
    }

    IEnumerator IEnumerable.GetEnumerator() {
        return GetEnumerator();
    }
}
```

我在 `CircularIterator<T>` 上添加了一个 `Stop` 方法，以便你可以轻松地告诉它停止迭代。当然，与双向迭代器示例一样，`Stop` 方法使用反射来设置编译器生成的枚举器上的公共字段 `stop`。我相信你会同意，`yield` 块在创建复杂迭代路径方面还有许多更具创意的用途。

**集合初始化器**

C# 3.0 引入了一种新的简化语法用于初始化集合，类似于“对象初始化器”一节中展示的对象初始化器语法。如果你尝试初始化的集合类型实例实现了 `System.Collections.Generic` 命名空间中的 `ICollection<T>`，你就可以使用这种新语法，如下代码所示：

```csharp
using System;
using System.Collections.Generic;

public class Employee
{
    public string Name { get; set; }
}

public class CollInitializerExample
{
    static void Main() {
        var developmentTeam = new List<Employee> {
            new Employee { Name = "Michael Bolton" },
            new Employee { Name = "Samir Nagheenanajar" },
            new Employee { Name = "Peter Gibbons" }
        };

        Console.WriteLine( "Development Team:" );
        foreach( var employee in developmentTeam ) {
            Console.WriteLine( "\t" + employee.Name );
        }
    }
}
```

在底层，编译器会生成相当多的代码来帮助你完成这项工作。对于集合初始化列表中的每一项，编译器都会生成对该集合的 `Add()` 方法的调用。请注意，我还使用了新的对象初始化器语法来初始化初始化器列表中的每个实例。



正如我所提到的，集合类型必须实现 `ICollection<T>`。如果未实现，你将收到编译时错误。此外，该集合只能实现 `ICollection<T>` 的一个特化版本；也就是说，它只能为一种类型 `T` 实现 `ICollection<T>`。最后，集合初始化列表中的每个项都必须能够隐式转换为类型 `T`。

**总结**

在本章中，我简要概述了数组在 CLR 和 C# 中的工作方式，为讨论泛型集合类型做准备。在回顾了 `System.Collections.Generic` 中定义的泛型集合类型后，我涵盖了效率和用法方面的注意事项，并向你介绍了 `System.Collections.ObjectModel` 中定义的有用类型。接着，我将重点转向枚举器，并向你展示了如何通过使用 C# 2.0 语言中新增的迭代器 `yield` 块来高效地创建有效的枚举器。最后，我向你展示了 C# 3.0 中的新语法，该语法简化了在实例化时初始化集合的过程。尽管本章并未深入探讨每种集合类型的细微细节，但在阅读本章后，你应该能够有效地掌握所需信息，从而在何时使用哪种泛型集合类型方面做出明智的选择。我鼓励你经常查阅 MSDN 文档，以了解有关集合类型 API 的所有更详细的信息。

在下一章中，我将介绍委托、事件和匿名方法。匿名方法是该语言的一个很好的补充。它们对于在向调用者注册回调的位置内联创建可调用代码非常有用。

8733c10CMP3.qrk 10/4/07 10:27 PM Page 253

**4**

第 10 章

委托、匿名函数和事件

**委**托提供了一种内置的、受语言支持的机制，用于定义和执行回调。它们的灵活性允许你定义回调的确切签名，并且该信息成为委托类型本身的一部分。匿名函数是委托的一种形式，它允许你简化某些委托语法，这些语法在许多情况下是多余且繁琐的。¹ 在委托的基础上，C# 和 .NET 平台提供了对事件的支持。事件提供了一种统一的模式，用于将回调实现（可能包括多个实例）挂接到触发回调的代码上。

**委托概述**

CLR 提供了一个显式支持灵活回调机制的运行时。从最初开始，或者至少从 Windows 时代开始，就一直需要一种回调函数，系统或其他实体在特定时间调用该函数以通知你某些有趣的事情。毕竟，回调提供了一种方便的机制，用户可以通过该机制扩展组件的功能。即使是 Win32 GUI 应用程序最基本的组件——窗口过程——也是一个向系统注册的回调函数。每当系统需要通知你窗口的消息已到达时，它就会调用该函数。这种机制在基于 C 的编程环境中运行良好。

随着面向对象语言（如 C++）的广泛使用，情况变得有些棘手。开发人员立即希望系统能够调用对象上的实例方法，而不是全局函数或静态方法。针对这个问题存在许多解决方案。但无论你使用哪种解决方案，底线是，在某个地方，必须有人存储指向该对象的实例指针，并通过该实例指针调用实例方法。实现通常由一个 *thunk* 组成，它只不过是一个中间数据块或代码块，通过实例指针调用实例方法。这个 thunk 是实际向系统注册的函数。多年来，在 C++ 中已经开发了许多创造性的 thunk 解决方案。你忠实的作者可以深情地回忆起此类设计的许多迭代。

委托现在是 CLR 中实现回调的首选方法。委托实例本质上与 thunk 完全相同，只是它是 CLR 的一等公民。事实上，当你在代码中声明委托时，C# 编译器会生成一个派生自 `MulticastDelegate` 的类，并且 CLR 在运行时动态实现委托的所有有趣方法。这就是为什么如果你使用 ILDASM 检查编译后的模块，你不会看到这些委托方法背后的任何 IL 代码。

委托包含几个有用的字段。第一个字段保存对对象的引用，第二个字段保存方法指针。当你调用委托时，会在所包含的引用上调用实例方法。但是，如果对象引用为 null，则运行时理解这意味着该方法是静态方法。一个委托类型可以处理对实例方法或静态方法的回调。此外，在语法上调用委托与调用常规函数完全相同。因此，委托是实现回调的理想选择。

正如你所见，委托提供了一种极好的机制，可以将实例上调用的方法与实际的调用者解耦。事实上，委托的调用者不知道也没有必要知道它是在调用实例方法还是静态方法，也不知道它具体在调用哪个实例。对于调用者来说，它只是在调用任意代码。调用者可以通过任何适当的方式获取委托实例，并且可以与其实际调用的实体完全解耦。想一想对话框中的 UI 元素，例如“提交”按钮，以及有多少外部方可能对知道该按钮何时被选中感兴趣。如果表示该按钮的类必须直接调用感兴趣的各方，它就需要深入了解这些方或对象的布局，并且必须知道在每个对象上调用哪个方法。显然，这种要求在按钮类和感兴趣的各方之间增加了过多的耦合，而耦合带来了复杂性。委托挺身而出，打破了这种联系。现在，感兴趣的各方只需要向按钮注册一个预先配置好的委托，以调用他们想要的任何方法。这种解耦机制描述了 CLR 支持的事件。我将在本章后面的“事件”部分进一步讨论 CLR 事件。让我们继续看看如何在 C# 中创建和使用委托。

**委托的创建和使用**

委托声明看起来几乎与抽象方法声明完全相同，只是它们多了一个关键字：`delegate` 关键字。以下是一个有效的委托声明：
`public delegate double ProcessResults( double x, double y );`
当 C# 编译器遇到这一行时，它会定义一个派生自 `MulticastDelegate` 的类型，该类型还实现了一个名为 `Invoke` 的方法，该方法具有与委托声明中描述的方法完全相同的签名。出于所有实际目的，该类看起来如下：
`public class ProcessResults : System.MulticastDelegate`
`{`
    `public double Invoke( double x, double y );`
    `// 为清晰起见省略了其他内容`
`}`
尽管编译器创建了类似于上面列出的类型，但编译器也通过语法快捷方式抽象了委托的使用。事实上，编译器不允许你直接调用委托上的 `Invoke` 方法。相反，你使用一种看起来类似于函数调用的语法，我稍后将展示这一点。



当你实例化一个委托实例时，必须将其连接到一个在调用时要执行的方法。你连接的方法可以是与委托签名兼容的静态方法或实例方法。因此，参数类型和返回类型必须与委托声明匹配，或者可以隐式转换为委托声明中的类型。

8733c10CMP3.qrk 10/4/07 10:27 PM 第 255 页

第 10 章 ■ 委托、匿名函数和事件

**255**

■**注意** 在 .NET 1.x 中，连接到委托的方法的签名必须与委托声明完全匹配。在 .NET 2.0 中，这一要求有所放宽，允许声明中使用兼容类型的方法。

**单一委托**

以下示例展示了如何创建委托的基本语法：

```csharp
using System;

public delegate double ProcessResults( double x,
    double y );

public class Processor
{
    public Processor( double factor ) {
        this.factor = factor;
    }

    public double Compute( double x, double y ) {
        double result = (x+y)*factor;
        Console.WriteLine( "InstanceResults: {0}", result );
        return result;
    }

    public static double StaticCompute( double x,
        double y ) {
        double result = (x+y)*0.5;
        Console.WriteLine( "StaticResult: {0}", result );
        return result;
    }

    private double factor;
}

public class EntryPoint
{
    static void Main() {
        Processor proc1 = new Processor( 0.75 );
        Processor proc2 = new Processor( 0.83 );

        ProcessResults delegate1 = new ProcessResults( proc1.Compute );
        ProcessResults delegate2 = new ProcessResults( proc2.Compute );
        ProcessResults delegate3 = new ProcessResults( Processor.StaticCompute );

        double combined = delegate1( 4, 5 ) +
            delegate2( 6, 2 ) +
            delegate3( 5, 2 );

        Console.WriteLine( "Output: {0}", combined );
    }
}
```

8733c10CMP3.qrk 10/4/07 10:27 PM 第 256 页

**256**

第 10 章 ■ 委托、匿名函数和事件

在这个示例中，我创建了三个委托。其中两个指向实例方法，一个指向静态方法。请注意，委托是通过创建 `ProcessResults` 类型的实例来创建的，该类型是由委托声明创建的类型。创建委托实例时，需要在构造函数中传递它们必须调用的方法。注意参数的格式。在前两个例子中，你传递的是 `proc1` 和 `proc2` 实例上的实例方法。然而，在第三个例子中，你传递的是类型上的方法指针，而不是实例。这就是创建指向静态方法而非实例方法的委托的方式。在调用委托时，语法是相同的，无论委托指向的是实例方法还是静态方法。当然，这个例子有些刻意，但它清晰地展示了 C# 中委托的基本用法。

在上述代码的所有情况中，当委托被调用时，只执行一个操作。但也可以将委托链接在一起，以便执行多个操作。

**委托链**

委托链允许你创建一个委托的链表，这样当链表头部的委托被调用时，链中的所有委托都会被调用。`System.Delegate` 类提供了一些静态方法来管理委托列表。要创建委托列表，你需要依赖 `System.Delegate` 类型中声明的以下方法：

```csharp
public class Delegate : ICloneable, ISerializable
{
    public static Delegate Combine( Delegate[] );
    public static Delegate Combine( Delegate first, Delegate second );
}
```

请注意，`Combine` 方法接受要合并的委托，并返回另一个 `Delegate`。返回的 `Delegate` 是一个新的 `MulticastDelegate` 实例。这是因为 `Delegate` 实例被视为不可变的。例如，`Combine` 的调用者可能希望创建一个委托列表，但保持原始委托实例的状态不变。实现这一点的唯一方法是在创建委托链时将委托实例视为不可变的。

注意，前面列出的 `Combine` 的第一个版本接受一个委托数组作为新委托列表的组成部分，而第二个版本只接受一对委托。然而，在这两种情况下，任何一个 `Delegate` 实例本身可能已经是一个委托链。因此，你可以看到这里可能发生相当复杂的嵌套。

要从列表中移除委托，你需要依赖 `System.Delegate` 上的以下两个静态方法：

```csharp
public class Delegate : IClonable, ISerializable
{
    public static Delegate Remove( Delegate source, Delegate value );
    public static Delegate RemoveAll( Delegate source, Delegate value );
}
```

与 `Combine` 方法一样，`Remove` 和 `RemoveAll` 方法返回一个由前两个参数创建的新 `Delegate` 实例。`Remove` 方法移除源委托列表中 `value` 的最后一次出现，而 `RemoveAll` 则从源委托列表中移除所有出现的 `value` 委托列表。注意，我说的是 `value` 参数可能代表一个委托列表，而不仅仅是单个委托。同样，这些方法能够满足任何复杂的委托列表管理需求。

8733c10CMP3.qrk 10/4/07 10:27 PM 第 257 页

第 10 章 ■ 委托、匿名函数和事件

**257**

让我们看看上一节代码示例的修改形式，了解如何合并委托：

```csharp
using System;

public delegate double ProcessResults( double x,
    double y );

public class Processor
{
    public Processor( double factor ) {
        this.factor = factor;
    }

    public double Compute( double x, double y ) {
        double result = (x+y)*factor;
        Console.WriteLine( "InstanceResults: {0}", result );
        return result;
    }

    public static double StaticCompute( double x,
        double y ) {
        double result = (x+y)*0.5;
        Console.WriteLine( "StaticResult: {0}", result );
        return result;
    }

    private double factor;
}

public class EntryPoint
{
    static void Main() {
        Processor proc1 = new Processor( 0.75 );
        Processor proc2 = new Processor( 0.83 );

        ProcessResults[] delegates = new ProcessResults[] {
            new ProcessResults( proc1.Compute ),
            new ProcessResults( proc2.Compute ),
            new ProcessResults( Processor.StaticCompute )
        };

        ProcessResults chained = (ProcessResults) Delegate.Combine( delegates );

        double combined = chained( 4, 5 );

        Console.WriteLine( "Output: {0}", combined );
    }
}
```

8733c10CMP3.qrk 10/4/07 10:27 PM 第 258 页

**258**

第 10 章 ■ 委托、匿名函数和事件

请注意，这个示例没有调用所有委托，而是将它们链接在一起，然后通过调用链的头部来调用它们。这个示例与之前的示例相比有一些主要区别，我将其列出如下：

• 链式调用产生的最终 `double` 结果是最后一个被调用的委托的返回值，在本例中，是指向静态方法 `StaticCompute` 的委托。链中其他委托的返回值会被直接丢弃。
• 如果链中的任何委托抛出异常，委托链的处理将终止，CLR 将开始在堆栈上搜索下一个异常处理帧。
• 请注意，如果你声明了按引用传递参数的委托，那么每个使用该引用参数的委托都会看到链中前一个委托所做的更改。这可能是期望的效果，也可能是一个意外，具体取决于你的意图。


• 最后，请注意，在调用委托链之前，必须将委托显式转换回具体的委托类型。这是为了让编译器知道如何调用该委托所必需的。`Combine` 和 `Remove` 方法返回的类型是 `System.Delegate`，它没有足够的类型信息供编译器判断如何调用。

**遍历委托链**

有时你需要调用一个委托链，但需要收集每次调用的返回值，或者你可能需要指定链中调用的顺序。在这种情况下，所有委托都派生自的 `System.Delegate` 类型提供了 `GetInvocationList` 方法，用于获取一个委托数组，其中数组中的每个元素都对应于调用列表中的一个委托。一旦获得此数组，你就可以按任意顺序调用这些委托，并适当地处理每个委托的返回值。你还可以为列表中的每个条目设置异常处理框架，这样某个委托调用中的异常就不会中止其余调用的执行。以下是前一个示例的修改版本，展示了如何显式调用链中的每个委托：

```csharp
using System;

public delegate double ProcessResults( double x,
                                       double y );

public class Processor
{
    public Processor( double factor ) {
        this.factor = factor;
    }

    public double Compute( double x, double y ) {
        double result = (x+y)*factor;
        Console.WriteLine( "InstanceResults: {0}", result );
        return result;
    }

    public static double StaticCompute( double x,
                                        double y ) {
        double result = (x+y)*0.5;
        Console.WriteLine( "StaticResult: {0}", result );
        return result;
    }

    private double factor;
}

public class EntryPoint
{
    static void Main() {
        Processor proc1 = new Processor( 0.75 );
        Processor proc2 = new Processor( 0.83 );

        ProcessResults[] delegates = new ProcessResults[] {
            new ProcessResults( proc1.Compute ),
            new ProcessResults( proc2.Compute ),
            new ProcessResults( Processor.StaticCompute )
        };

        ProcessResults chained = (ProcessResults) Delegate.Combine( delegates );
        Delegate[] chain = chained.GetInvocationList();

        double accumulator = 0;
        for( int i = 0; i < chain.Length; ++i ) {
            ProcessResults current = (ProcessResults) chain[i];
            accumulator += current( 4, 5 );
        }

        Console.WriteLine( "Output: {0}", accumulator );
    }
}
```

**未绑定（开放实例）委托**

到目前为止，所有委托示例都展示了如何将委托绑定到特定类型上的静态方法或特定实例上的实例方法。这种抽象提供了出色的解耦能力，但委托本身并不真正模仿或表示一个指向方法的指针，因为它绑定到了特定实例上的方法。如果你希望让一个委托代表一个实例方法，然后通过该委托在一组实例上调用同一个实例方法，该怎么办？

对于此任务，你需要使用*开放实例委托*。当你调用实例上的方法时，参数列表的开头有一个隐藏参数，称为 `this`，它代表当前实例。² 当你将一个封闭实例委托绑定到对象实例上的实例方法时，委托在调用该实例方法时会将该对象实例作为 `this` 引用传递。而对于开放实例委托，委托将此操作推迟给任何调用该委托的代码。因此，你可以在委托调用时提供要调用的对象实例。

让我们看一个示例来了解其具体形式。假设有一个 `Employee` 类型的集合，公司决定在年底给每个人加薪 10%。所有 `Employee` 对象都包含在一个集合类型中，现在你需要遍历每个员工，通过调用 `Employee.ApplyRaiseOf` 方法来应用加薪：

```csharp
using System;
using System.Reflection;
using System.Collections.Generic;
```



delegate void ApplyRaiseDelegate( Employee emp,

Decimal percent );

2.

关于引用类型和值类型的更多细节，请参考第 4 章。

8733c10CMP3.qrk 10/4/07 10:27 PM 第 260 页

**260**

第 10 章 ■ 委托、匿名函数和事件

public class Employee

{

private Decimal salary;

public Employee( Decimal salary ) {

this.salary = salary;

}

public Decimal Salary {

get {

return salary;

}

}

public void ApplyRaiseOf( Decimal percent ) {

salary *= (1 + percent);

}

}

public class EntryPoint

{

static void Main() {

List<Employee> employees = new List<Employee>(); employees.Add( new Employee(40000) );

employees.Add( new Employee(65000) );

employees.Add( new Employee(95000) );

// 创建开放式实例委托。

MethodInfo mi =

typeof(Employee).GetMethod( "ApplyRaiseOf",

BindingFlags.Public |

BindingFlags.Instance );

ApplyRaiseDelegate applyRaise = (ApplyRaiseDelegate )

Delegate.CreateDelegate( typeof(ApplyRaiseDelegate),

mi );

// 应用加薪。

foreach( Employee e in employees ) {

applyRaise( e, (Decimal) 0.10 );

// 将新薪资输出到控制台。

Console.WriteLine( e.Salary );

}

}

}

首先，请注意委托声明在参数列表的开头声明了一个 Employee 类型。这就是你暴露隐藏实例指针的方式，以便稍后可以绑定它。如果你使用此委托来表示封闭式实例委托，则 Employee 参数将被省略。不幸的是，C# 语言没有任何特殊的语法来创建开放式实例委托。因此，你必须使用更通用的 Delegate.CreateDelegate 重载之一来创建委托实例，如所示，在此之前，你必须使用反射来获取表示要绑定方法的 MethodInfo 实例。

8733c10CMP3.qrk 10/4/07 10:27 PM 第 261 页

第 10 章 ■ 委托、匿名函数和事件

**261**

这里需要注意的关键点是，在委托实例化过程中，你无需提供特定的对象实例。直到委托调用时你才需要提供。foreach 循环展示了如何调用委托并同时提供要调用的实例。即使委托连接到的 ApplyRaiseOf 方法只接受一个参数，委托调用也需要两个参数，这样你才能提供进行调用的实例。

前面的示例展示了如何创建和调用开放式实例委托；然而，从广义上讲，该委托仍然可以更通用、更有用。在该示例中，你声明的委托知道它将在 Employee 类型上调用方法。因此，在调用时，你只能对 Employee 实例或从 Employee 派生的类型进行调用。你可以使用泛型委托来声明委托，使得在声明时被调用的类型未指定³。这样的委托可能更有用。它允许你声明以下内容：“我想表示一个由尚未指定的类型支持的、与此签名匹配的方法。”只有在委托实例化时，你才需要提供将被调用的具体类型。请查看对前面示例的以下修改：

**delegate void ApplyRaiseDelegate<T>( T instance,**

**Decimal percent );**

public class EntryPoint

{

static void Main() {

List<Employee> employees = new List<Employee>(); employees.Add( new Employee(40000) );

employees.Add( new Employee(65000) );

employees.Add( new Employee(95000) );

// 创建开放式实例委托

MethodInfo mi =

typeof(Employee).GetMethod( "ApplyRaiseOf",

BindingFlags.Public |

BindingFlags.Instance );

**ApplyRaiseDelegate<Employee> applyRaise =**

**(ApplyRaiseDelegate<Employee> )**

**Delegate.CreateDelegate(**

**typeof(ApplyRaiseDelegate<Employee>),**

**mi );**

// 应用加薪。

foreach( Employee e in employees ) {

applyRaise( e, (Decimal) 0.10 );



// 将新薪资发送到控制台。

Console.WriteLine( e.Salary );

}

}

}

3.

我在第 11 章中介绍了泛型。

8733c10CMP3.qrk 10/4/07 10:27 PM Page 262

**262**

第 10 章 ■ 委托、匿名函数和事件

现在，这个委托更加通用了。你可以想象，这个委托在某些情况下会很有用。例如，考虑一个支持对画布上各种对象应用滤镜的图像处理程序。假设你需要一个委托来表示一种通用的滤镜类型，当应用该滤镜时，会提供一个百分比值来指示它对对象应产生多大的效果。使用通用的开放实例委托，你可以表示这种一般概念。

**事件**

在许多情况下，当你将委托用作回调机制时，可能只是想通知某人某个事件发生了，比如 UI 中的按钮按下。假设你正在设计一个媒体播放器应用程序。UI 中的某个位置有一个“播放”按钮。在一个设计良好的系统中，UI 和控制逻辑通过一个定义良好的抽象层分离，通常使用桥接模式的一种形式来实现。这种抽象层便于以后更换不同的 UI，甚至更好的是，由于 UI 操作通常是平台相关的，它便于将应用程序移植到另一个平台。例如，桥接模式在你希望将控制逻辑与 UI 解耦的情况下效果很好。

■**注意** 桥接模式的目的，正如《设计模式：可复用面向对象软件的基础》（Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides 著，波士顿，Addison-Professional 出版社，1995 年）中所定义的，是将抽象与实现解耦，以便两者可以独立变化。

通过使用桥接模式，你可以实现这样的场景：核心系统中的变化不会强制 UI 发生变化，最重要的是，UI 中的变化也不会强制核心系统发生变化。实现这种模式的一种常见方法是为核心系统创建定义良好的接口，UI 通过这些接口与核心系统通信，反之亦然。委托是用于帮助定义此类接口的绝佳机制。使用委托，你可以开始表达诸如“当用户想要播放时，我希望你调用已注册的方法，并传递与操作相关的任何信息”这样的抽象概念。其美妙之处在于，核心系统并不关心用户如何向 UI 指示他想要播放器开始播放媒体。它可以是按钮按下，也可以是某种脑电波检测设备识别用户的想法。对于核心系统来说，这并不重要，你可以独立地更改和互换两者，而不会破坏另一方。双方都遵守相同的约定接口契约，在这种情况下，该契约是一个特定形式的委托以及一种将该委托注册到事件生成实体的方法。4

这种使用模式，也称为发布/订阅，非常普遍，甚至在 UI 开发领域之外也是如此，以至于.NET 运行时设计者慷慨地定义了一个形式化的内置事件机制。当你在类中声明一个事件时，编译器内部会实现一些隐藏的方法，允许你注册和注销委托，当特定事件被触发时，这些委托会被调用。本质上，事件是一种快捷方式，可以节省你自行编写管理委托链的注册和注销方法的时间。让我们基于前面的讨论来看一个简单的事件示例：

using System;

// 当播放事件发生时从 UI 传递的参数。

public class PlayEventArgs : EventArgs

{

4.

在第 5 章中，我详细介绍了契约和接口的主题。

8733c10CMP3.qrk 10/4/07 10:27 PM Page 263

第 10 章 ■ 委托、匿名函数和事件

**263**

public PlayEventArgs( string filename ) {



this.filename = filename;

}

private string filename;

public string Filename {

get { return filename; }

}

}

public class PlayerUI

{

// 定义用于播放通知的事件。

public event EventHandler<PlayEventArgs> PlayEvent;

public void UserPressedPlay() {

OnPlay();

}

protected virtual void OnPlay() {

// 触发事件。

EventHandler<PlayEventArgs> localHandler

= PlayEvent;

if( localHandler != null ) {

localHandler( this,

new PlayEventArgs("somefile.wav") );

}

}

}

public class CorePlayer

{

public CorePlayer() {

ui = new PlayerUI();

// 注册我们的事件处理程序。

ui.PlayEvent += this.PlaySomething;

}

private void PlaySomething( object source,

PlayEventArgs args ) {

// 播放文件。

}

private PlayerUI ui;

}

public class EntryPoint

{

static void Main() {

CorePlayer player = new CorePlayer();

}

}

8733c10CMP3.qrk 10/4/07 10:27 PM Page 264

**264**

第 10 章 ■ 委托、匿名函数和事件

尽管这个简单事件的语法看起来可能很复杂，但总体思路是创建一个定义良好的接口，通过该接口通知相关方用户想要播放一个文件。这个定义良好的接口封装在 `PlayEventArgs` 类中。

事件对委托的使用方式施加了某些规则。委托不能返回任何值，并且必须接受两个参数。第一个参数是一个对象引用，代表生成事件的一方。第二个参数必须是派生自 `System.EventArgs` 的类型。你自定义的 `EventArgs` 派生类用于定义任何特定于事件的参数。

■**注意** 在 .NET 1.1 中，你必须显式定义事件背后的委托类型。从 .NET 2.0 开始，你可以使用新的泛型 `EventHandler<T>` 类来避免这项繁琐的工作。

请注意，我使用泛型 `EventHandler<T>` 类声明了该事件。当使用 `+=` 运算符注册处理程序时，作为一种快捷方式，你只需提供要调用的方法的引用，编译器就会为你创建 `EventHandler<T>` 实例。你也可以选择在 `+=` 运算符后面跟上创建 `EventHandler<T>` 新实例的 `new` 表达式，但如果编译器提供了所示的快捷方式，何必输入更多使代码更难读的语法呢？

请注意在 `PlayerUI` 类中使用 `event` 关键字定义事件的方式。`event` 关键字后面首先跟着定义的事件委托，然后是事件的名称——在本例中为 `PlayEvent`。`PlayEvent` 标识符根据你处于解耦的哪一侧，意味着两种完全不同的东西。从事件生成者（本例中为 `PlayerUI`）的角度来看，`PlayEvent` 事件的使用方式与委托相同。你可以在 `OnPlay` 方法中看到这种用法。通常，像 `OnPlay` 这样的方法是在响应 UI 按钮按下时调用的。它通过调用 `PlayEvent` 事件（委托）来通知所有已注册的监听器。

■**注意** 引发事件时常用的惯用做法是在一个名为 `On<event>` 的受保护虚方法中引发事件，其中 `<event>` 替换为事件的名称——在本例中为 `OnPlay`。这样，派生类可以轻松修改在需要引发事件时采取的操作。在 C# 中，你必须在调用事件之前检查它是否为 `null`；否则，结果可能导致 `NullReferenceException`。`OnPlay` 方法在检查 `null` 之前先创建事件的本地副本。这避免了在空检查通过之后、事件被引发之前，事件被另一个线程设置为 `null` 的竞态条件。

从事件消费方的角度来看，`PlayEvent` 标识符的使用方式完全不同，正如你在 `CorePlayer` 构造函数中所见。C# 语言重载了事件的 `+=` 和 `-=` 运算符，以提供一种紧凑的表示法来注册和注销事件监听器。

在 `CorePlayer` 构造函数中，你也可以按如下方式注册事件：`ui.PlayEvent += this.PlaySomething;`


好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


这就是事件的基本结构。正如我之前提到的，.NET 事件是创建委托以及用于注册这些委托的接口的一种快捷方式。作为证明，你可以检查编译上一个示例所生成的 IL。在底层，编译器生成了两个方法：`add_OnPlay` 和 `remove_OnPlay`，当你使用重载的 `+=` 和 `-=` 运算符时，就会调用这两个方法。这些方法管理着事件委托链中委托的添加和移除。事实上，C# 编译器不允许你显式地调用这些方法，因此你必须使用运算符。

8733c10CMP3.qrk 10/4/07 10:27 PM 第 265 页

第 10 章 ■ 委托、匿名函数和事件

**265**

事件机制定义了两个隐藏的函数成员，或称访问器，这与属性定义隐藏访问器的方式类似。你可能想知道是否有办法像控制属性那样控制这些函数成员的主体。答案是肯定的，并且语法与属性类似。我修改了 `PlayerUI` 类，以展示显式处理事件添加和移除操作的方式：

```csharp
public class PlayerUI
{
    // 为播放通知定义事件。
    private EventHandler<PlayEventArgs> playEvent;

    public event EventHandler<PlayEventArgs> PlayEvent {
        add {
            playEvent = (EventHandler<PlayEventArgs>)
                Delegate.Combine( playEvent, value );
        }
        remove {
            playEvent = (EventHandler<PlayEventArgs>)
                Delegate.Remove( playEvent, value );
        }
    }

    public void UserPressedPlay() {
        OnPlay();
    }

    protected virtual void OnPlay() {
        // 触发事件。
        EventHandler<PlayEventArgs> localHandler
            = playEvent;
        if( localHandler != null ) {
            localHandler( this,
                new PlayEventArgs("somefile.wav") );
        }
    }
}
```

在事件声明的 `add` 和 `remove` 部分中，通过 `value` 关键字引用正在添加或移除的委托，这与属性设置器的工作方式相同。此示例使用 `Delegate.Combine` 和 `Delegate.Remove` 来管理一个名为 `playEvent` 的内部委托链。这个例子有点刻意，因为默认的事件机制本质上做的是同样的事情，但我在这里展示它是为了举例说明。

■**注意** 如果你需要定义某种自定义事件存储机制，或者需要在注册或注销事件时执行任何其他类型的自定义处理，那么你可能需要显式地定义自定义事件访问器。

最后，关于设计模式还需要说明一点。如上所述，你可以看到事件是实现发布/订阅设计模式的理想选择，在该模式中，许多监听器注册以接收事件的通知（发布）。类似地，你可以使用 .NET 事件来实现观察者模式的一种形式，在该模式中，各种实体注册以接收其他实体已更改的通知。这只是事件促进的两种设计模式。

8733c10CMP3.qrk 10/4/07 10:27 PM 第 266 页

**266**

第 10 章 ■ 委托、匿名函数和事件

**匿名方法**

很多时候，你可能会发现自己正在为执行非常简单操作的回调创建一个委托。想象一下，你正在实现一个处理整数数组的简单引擎。假设你灵活地设计了系统，以便当处理器处理整数数组时，它使用你在调用点提供的算法。这种使用模式称为策略模式。在这种模式中，你可以通过提供一种机制来指定在运行时使用的算法，从而选择使用不同的计算策略。委托是实现此类系统的完美工具。让我们看一个示例：

```csharp
using System;

public delegate int ProcStrategy( int x );

public class Processor
{
    private ProcStrategy strategy;

    public ProcStrategy Strategy {
        set {
            strategy = value;
        }
    }

    public int[] Process( int[] array ) {
        int[] result = new int[ array.Length ];
        for( int i = 0; i < array.Length; ++i ) {
            result[i] = strategy( array[i] );
        }
        return result;
    }
}

public class EntryPoint
{
    private static int MultiplyBy2( int x ) {
        return x*2;
    }

    private static int MultiplyBy4( int x ) {
        return x*4;
    }

    private static void PrintArray( int[] array ) {
        for( int i = 0; i < array.Length; ++i ) {
            Console.Write( "{0}", array[i] );
            if( i != array.Length-1 ) {
                Console.Write( ", " );
            }
        }
        Console.Write( "\n" );
    }

    static void Main() {
        // 创建一个整数数组。
        int[] integers = new int[] {
            1, 2, 3, 4
        };
```

8733c10CMP3.qrk 10/4/07 10:27 PM 第 267 页

第 10 章 ■ 委托、匿名函数和事件

**267**

```csharp
        Processor proc = new Processor();
        proc.Strategy = new ProcStrategy( EntryPoint.MultiplyBy2 );
        PrintArray( proc.Process(integers) );

        proc.Strategy = new ProcStrategy( EntryPoint.MultiplyBy4 );
        PrintArray( proc.Process(integers) );
    }
}
```

从概念上讲，这个想法听起来非常简单。然而，在实践中，你必须做一些复杂的事情才能使其工作。首先，你必须定义一个委托类型来表示策略方法。在上一个示例中，这就是 `ProcStrategy` 委托类型。然后，你必须自己编写各种策略方法。之后，创建委托并将其绑定到这些方法，并注册到处理器。本质上，这些操作在流程上感觉是脱节的。能够以更简洁的方式定义委托方法会感觉自然得多。很多时候，使用委托所需的基础设施使得代码难以理解，因为机制的各个部分分散在代码中的不同位置。

匿名方法提供了一种更简单、更紧凑的方式来定义像这样的简单委托。匿名方法是在 C# 2.0 中引入的，简而言之，它们允许你在实例化委托的地方定义委托的方法体。让我们看看如何修改前面的示例以使用匿名方法。以下是该示例的修订部分：

```csharp
public class EntryPoint
{
    private static void PrintArray( int[] array ) {
        for( int i = 0; i < array.Length; ++i ) {
            Console.Write( "{0}", array[i] );
            if( i != array.Length-1 ) {
                Console.Write( ", " );
            }
        }
        Console.Write( "\n" );
    }

    static void Main() {
        // 创建一个整数数组。
        int[] integers = new int[] {
            1, 2, 3, 4
        };

        Processor proc = new Processor();
        proc.Strategy = **delegate(int x) {**
            **return x*2;**
        **}**;
        PrintArray( proc.Process(integers) );

        proc.Strategy = **delegate(int x) {**
            **return x*4;**
        **}**;
        PrintArray( proc.Process(integers) );

        proc.Strategy = **delegate {**
            **return 0;**
        **}**;
        PrintArray( proc.Process(integers) );
    }
}
```

8733c10CMP3.qrk 10/4/07 10:27 PM 第 268 页

**268**

第 10 章 ■ 委托、匿名函数和事件

请注意，`MultiplyBy2` 和 `MultiplyBy4` 这两个方法已经消失了。取而代之的是，在将其赋值给 `Processor.Strategy` 属性的地方，使用一种特殊的匿名方法语法创建了一个委托。你可以看到，语法几乎就像你将委托声明和委托所连接的方法合并在一起。基本上，在任何可以将委托实例作为参数传递的地方，你都可以传递一个匿名方法。

当你在接受委托的参数列表中传递匿名方法，或者当你从匿名方法赋值给委托类型时，你必须关注匿名方法的类型转换。在幕后，你的匿名方法被转换为一个常规委托，其处理方式与任何其他委托实例一样。



当你将匿名方法赋值给委托实例存储位置时，必须遵循若干规则。首先，委托的参数类型必须与匿名方法的参数类型兼容。在前一个示例的前两个委托用法中，我展示了声明匿名方法的冗长方式。部分读者可能注意到示例中第三种用法采用了不同的语法。我省略了参数列表，因为方法体根本未使用它。然而，我仍然能够基于此匿名方法设置 `Strategy` 属性，显然这里发生了某种类型转换。基本上，如果匿名方法没有参数列表，那么只要委托类型的参数列表不包含 `out` 或 `ref` 参数，该匿名方法就可以转换为该委托类型。如果存在 `out` 参数，匿名方法必须在声明时在其参数列表中列出这些参数。

其次，如果匿名方法在声明中列出了任何参数，则必须列出与委托类型相同数量的参数，并且每个参数的类型必须能够隐式转换为委托声明中的类型。最后，匿名方法返回的返回类型必须能够隐式转换为所赋值委托类型的声明返回类型。由于匿名方法声明语法未明确声明返回类型，编译器必须检查匿名方法中的每个 `return` 语句，确保其返回的类型符合可转换性规则。

到目前为止，匿名方法节省了少量输入工作，并使代码更具可读性。但让我们看看匿名方法涉及的作用域规则。使用 C# 时，你已经知道花括号定义了嵌套作用域单元。界定匿名方法的花括号也不例外。请看以下对前一个示例的修改：

```csharp
using System;

public delegate int ProcStrategy( int x );

public class Processor
{
    private ProcStrategy strategy;

    public ProcStrategy Strategy {
        set { strategy = value; }
    }

    public int[] Process( int[] array ) {
        int[] result = new int[ array.Length ];
        for( int i = 0; i < array.Length; ++i ) {
            result[i] = strategy( array[i] );
        }
        return result;
    }
}

public class Factor
{
    public Factor( int fact ) {
        this.fact = fact;
    }

    private int fact;

    public ProcStrategy Multiplier {
        get {
            // 这是一个匿名方法。
            return delegate(int x) {
                return x*fact;
            };
        }
    }

    public ProcStrategy Adder {
        get {
            // 这是一个匿名方法。
            return delegate(int x) {
                return x+fact;
            };
        }
    }
}

public class EntryPoint
{
    private static void PrintArray( int[] array ) {
        for( int i = 0; i < array.Length; ++i ) {
            Console.Write( "{0}", array[i] );
            if( i != array.Length-1 ) {
                Console.Write( ", " );
            }
        }
        Console.Write( "\n" );
    }

    static void Main() {
        // 创建一个整数数组。
        int[] integers = new int[] {
            1, 2, 3, 4
        };

        Factor factor = new Factor( 2 );
        Processor proc = new Processor();

        proc.Strategy = factor.Multiplier;
        PrintArray( proc.Process(integers) );

        proc.Strategy = factor.Adder;
        factor = null;
        PrintArray( proc.Process(integers) );
    }
}
```

请特别注意此示例中的 `Factor` 类。我使 `Processor` 更加灵活，以便可以通过乘法或加法以不同方式应用因子。

请注意，`Factor` 类中的匿名方法使用了其定义作用域内可访问的变量——即 `fact` 实例字段。你可以这样做，因为常规作用域规则同样适用于匿名方法的代码块。不过，这里存在一些微妙之处。看到我在 `Main` 中将 `factor` 实例变量设置为 `null` 了吗？请注意，我是在使用从 `Factor.Adder` 属性获取的委托之前执行此操作的。这没问题，因为 `Adder` 属性返回一个委托实例，尽管我决定将委托声明为匿名方法而非原始方式。但 `Factor.fact` 实例字段呢？如果我在 `Main` 中将 `factor` 变量设置为 `null`，那么垃圾回收器（GC）甚至可以在使用该字段的委托完成之前回收 `factor` 对象，对吗？如果 GC 在委托使用完 `Factor.fact` 实例之前回收它，这难道不会造成易失性竞态条件吗？答案是否定的，因为委托已经捕获了该变量。

在匿名方法声明中，任何在匿名方法作用域之外定义但可被匿名方法作用域访问的变量（包括 `this` 引用）都被视为外部变量。每当匿名方法体引用这些变量之一时，就称匿名方法“捕获”了该变量。因此，前一个示例中的 `Factor.fact` 字段将继续存在，因为它仍被活动委托所引用。

匿名方法体能够访问其包含定义作用域内的变量，这一能力极为有用。想象一下，如果使用常规委托来实现与示例中相同的机制，那将多么困难。你必须创建一个独立于委托的机制来维护委托要使用的因子。使用标准委托时的一种解决方案是引入一个类作为间接层，正如解决此类问题时经常采用的做法。然而，我相信你会同意，匿名方法可以节省大量工作，更不用说它们能使代码显著更简洁、更易读。

**警惕捕获变量带来的意外**

当变量被匿名方法实例捕获时，你必须小心其可能带来的影响。请记住，捕获变量的表示形式存在于堆上的某处，而委托实例中的变量仅是对该数据的引用。因此，完全有可能从匿名方法创建的两个委托实例持有对同一变量的引用。让我展示一个示例来说明我的意思：

```csharp
using System;

public delegate void PrintAndIncrement();

public class EntryPoint
{
    public static PrintAndIncrement[] CreateDelegates() {
        PrintAndIncrement[] delegates = new PrintAndIncrement[3];
        int someVariable = 0;
        int anotherVariable = 1;

        for( int i = 0; i < 3; ++i ) {
            delegates[i] = delegate {
                Console.WriteLine( someVariable++ );
            };
        }

        return delegates;
    }

    static void Main() {
        PrintAndIncrement[] delegates = CreateDelegates();

        for( int i = 0; i < 3; ++i ) {
            delegates[i]();
        }
    }
}
```

`CreateDelegates` 方法内部的匿名方法捕获了 `someVariable`，这是 `CreateDelegates` 方法作用域内的局部变量。然而，由于三个匿名方法实例被放入数组中，这三个匿名方法实例现在捕获了同一变量的同一实例。因此，当运行上述代码时，结果如下所示：

```
0
```



每当调用一个委托时，它都会打印并递增同一个变量。现在，考虑一下对 `CreateDelegates` 方法进行微小改动可能产生的影响。如果将 `someVariable` 的声明移到创建委托数组的循环内部，那么每次循环时都会实例化一个全新的局部变量。请注意对 `CreateDelegates` 方法所做的以下修改：

public static PrintAndIncrement[] CreateDelegates() {

PrintAndIncrement[] delegates = new PrintAndIncrement[3];

for( int i = 0; i < 3; ++i ) {

int someVariable = 0;

delegates[i] = delegate {

Console.WriteLine( someVariable++ );

};

}

return delegates;

}

这次，输出结果如下：

这就是为什么在匿名委托中使用变量捕获时需要格外小心。在第一种情况下，三个委托都捕获了同一个变量。在第二种情况下，它们各自捕获了变量的不同实例，因为 `for` 循环的每次迭代都会在栈上创建一个新的（独立的）变量。虽然你应该将这个强大的特性收入囊中，但必须清楚自己在做什么，以免搬起石头砸自己的脚。

精明的读者可能会好奇，这段代码怎么可能在不崩溃的情况下正常运行，因为被捕获的变量默认是存储在栈上的值类型。请记住，值类型是在栈上创建的，除非它们被声明为在堆上创建的引用类型中的字段（包括装箱的情况）。然而，`someVariable` 是一个局部变量，因此在正常情况下，它是在栈上创建的。但这里并非正常情况。显然，匿名方法的实例不可能捕获栈上的局部变量，并期望在以后需要引用它时它还在那里。它必须存在于堆上。被捕获的局部值类型变量，其生命周期规则必须与未被捕获的此类变量不同。因此，当编译器遇到被捕获的局部值类型变量时，它会在幕后施展大量魔法。

8733c10CMP3.qrk 10/4/07 10:27 PM 第 272 页

**272**

第 10 章 ■ 委托、匿名函数和事件

当编译器遇到被捕获的值类型变量时，它会在幕后静默地创建一个类。在代码初始化局部变量的地方，编译器会生成 IL 代码来创建这个透明类的实例，并初始化字段（在本例中，该字段代表 `someVariable`）。如果你在 ILDASM 中打开第一个示例的编译代码，就可以验证这一点。我加入了虚拟变量 `anotherVariable`，以便你能看到 IL 对它们的处理有何不同。由于 `anotherVariable` 未被捕获，它如你所料在栈上创建。以下代码包含了在启用调试符号编译示例后，`CreateDelegates` 调用的部分 IL：

// 代码大小 85 (0x55)

.maxstack 5

.locals init ([0] class PrintAndIncrement[] delegates,

[1] int32 anotherVariable,

[2] int32 i,

[3] class PrintAndIncrement '<>9__CachedAnonymousMethodDelegate1',

[4] class EntryPoint/'<>c__DisplayClass2' ‘<>8__locals3',

[5] class PrintAndIncrement[] CS$1$0000,

[6] bool CS$4$0001)

IL_0000: ldnull

IL_0001: stloc.3

IL_0002: newobj instance void EntryPoint/'<>c__DisplayClass2'::.ctor() IL_0007: stloc.s '<>8__locals3'

IL_0009: nop

IL_000a: ldc.i4.3

IL_000b: newarr PrintAndIncrement

IL_0010: stloc.0

IL_0011: ldloc.s '<>8__locals3'

IL_0013: ldc.i4.0

IL_0014: stfld int32 EntryPoint/'<>c__DisplayClass2'::someVariable IL_0019: ldc.i4.1

IL_001a: stloc.1

IL_001b: ldloc.1

IL_001c: call void [mscorlib]System.Console::WriteLine(int32) 请注意这两个变量的使用方式。在 IL_0002 行，创建了隐藏类的一个新实例。在本例中，编译器将该类命名为 `<>c__DisplayClass2`。该类包含一个名为 `someVariable` 的公共实例字段，该字段在 IL_0014 行被赋值。编译器以类的形式透明地插入了众所周知的额外间接层，以解决匿名方法捕获局部值类型这个棘手问题。此外，请注意 `anotherVariable` 被当作普通的基于栈的变量处理，这可以从它在方法的局部变量部分声明这一事实得到证明。

**匿名方法作为委托参数绑定器**

匿名方法与变量捕获相结合，可以为委托实现*参数绑定*提供便捷手段。参数绑定是一种技术，当你希望调用一个通常具有多个参数的委托时，可以固定一个或多个参数，而其他参数在每次委托调用时可以变化。例如，如果你有一个接受两个参数的委托，并且希望将其转换为一个只接受一个参数的委托（其中另一个参数被固定），那么可以使用参数绑定来实现这一壮举。熟悉 STL 或 Boost 库的 C++ 程序员可能对参数绑定器并不陌生。让我展示一个例子来说明我的意思：

using System;

public delegate int Operation( int x, int y );

8733c10CMP3.qrk 10/4/07 10:27 PM 第 273 页

第 10 章 ■ 委托、匿名函数和事件

**273**

public class Bind2nd

{

public delegate int BoundDelegate( int x );

public Bind2nd( Operation del, int arg2 ) {

this.del = del;

this.arg2 = arg2;

}

public BoundDelegate Binder {

get {

return delegate( int arg1 ) {

return del( arg1, arg2 );

};

}

}

private Operation del;

private int arg2;

}

public class EntryPoint

{

static int Add( int x, int y ) {

return x + y;

}

static void Main() {

Bind2nd binder = new Bind2nd(

new Operation(EntryPoint.Add),

4 );

Console.WriteLine( binder.Binder(2) );

}

}

在这个例子中，类型为 `Operation`（接受两个参数，并回调静态方法 `EntryPoint.Add`）的委托被转换为只接受一个参数的委托。第二个参数通过 `Bind2nd` 类被固定。基本上，实例字段 `Bind2nd.arg2` 被设置为你希望固定的第二个参数的值。然后，`Bind2nd.Binder` 属性以匿名方法实例的形式返回一个新委托，该委托捕获了实例字段，并将其与调用时提供的第一个参数一起应用。

熟悉 C++ STL 的读者可能会惊呼，如果 `Bind2nd` 是泛型的，从而能够支持泛型的双参数委托（就像 STL 中的绑定器那样），那么这个例子将变得无比有用。这确实很好；然而，一些语言障碍使其变得有些棘手。让我们先尝试让 `Bind2nd` 类中的委托类型变为泛型。你可以尝试以下代码：

// 无法编译 !!!

public class Bind2nd< DelegateType >

{

public delegate int BoundDelegate( int x );

public Bind2nd( DelegateType del, int arg2 ) {

this.del = del;

this.arg2 = arg2;

}

8733c10CMP3.qrk 10/4/07 10:27 PM 第 274 页

**274**

第 10 章 ■ 委托、匿名函数和事件

public BoundDelegate Binder {

get {

return delegate( int arg1 ) {

return del( arg1, arg2 ); // 哎呀！

};

}

}

private DelegateType del;

private int arg2;

}

这是一个勇敢的尝试，但不幸的是，它彻底失败了，因为编译器在匿名方法体内感到困惑，并抱怨实例字段被当作方法使用。编译器是对的。这确实是你想做的事情，尽管编译器无法理解它。程序员该怎么办呢？



另一种尝试涉及泛型约束。通过使用约束，你可以声明：即使类型是泛型的，它也必须派生自某个基类或实现特定接口。这很合理！让我们帮编译器一把，告诉它 `DelegateType` 将派生自 `System.Delegate`，如下所示：

```csharp
// 仍然无法编译！！！

public class Bind2nd< DelegateType >
    where DelegateType : Delegate
{
    public delegate int BoundDelegate( int x );
    public Bind2nd( DelegateType del, int arg2 ) {
        this.del = del;
        this.arg2 = arg2;
    }
    public BoundDelegate Binder {
        get {
            return delegate( int arg1 ) {
                return del( arg1, arg2 ); // 哎呀！
            };
        }
    }
    private DelegateType del;
    private int arg2;
}
```

唉，我们又卡住了！这次编译器说，不允许使用 `Delegate` 类型的约束。事实证明，解决方案在于结合使用泛型委托和 `Delegate.CreateDelegate` 静态方法。以下是该问题的解决方案：

```csharp
using System;
using System.Reflection;

public delegate int Operation( int x, int y );

public class Bind2nd<Arg1Type, Arg2Type, ReturnType>
{
    public delegate ReturnType UnboundDelegate<UBArg1Type, UBArg2Type>(
        UBArg1Type arg1,
        UBArg2Type arg2 );
    public delegate ReturnType BoundDelegate<BArg1Type>( BArg1Type x );

    public Bind2nd( Delegate del, Arg2Type arg2 ) {
        // 从委托中获取类型信息。
        object target = del.Target;
        MethodInfo targetMethod = del.Method;
        Type targetType = targetMethod.ReflectedType;

        if( target == null ) {
            // 静态方法
            this.del = (UnboundDelegate<Arg1Type, Arg2Type>)
                Delegate.CreateDelegate(
                    typeof(UnboundDelegate<Arg1Type, Arg2Type>),
                    targetType,
                    targetMethod.Name );
        } else {
            // 实例方法
            this.del = (UnboundDelegate<Arg1Type, Arg2Type>)
                Delegate.CreateDelegate(
                    typeof(UnboundDelegate<Arg1Type, Arg2Type>),
                    target,
                    targetMethod.Name );
        }
        this.arg2 = arg2;
    }

    public BoundDelegate<Arg1Type> Binder {
        get {
            return delegate( Arg1Type arg1 ) {
                return del( arg1, arg2 );
            };
        }
    }

    private UnboundDelegate<Arg1Type, Arg2Type> del;
    private Arg2Type arg2;
}

public class EntryPoint
{
    static int Add( int x, int y ) {
        return x + y;
    }

    static void Main() {
        Bind2nd<int,int,int> binder = new Bind2nd<int,int,int>(
            new Operation(EntryPoint.Add),
            4 );
        Console.WriteLine( binder.Binder(2) );
    }
}
```

这个解决方案的巧妙之处在于两点。首先，为了让匿名方法能够将 `del` 字段当作方法来使用，编译器必须知道它是一个委托。而且，它不能仅仅是 `System.Delegate` 类型。为了使用方法调用语法来调用委托，它必须是具体的委托类型。这就是泛型委托 `UnboundDelegate` 发挥作用的地方。此外，我还引入了 `BoundDelegate` 类型，它是一个只接受一个参数（即未绑定的参数）的泛型委托。第二个巧妙之处在于构造函数。

不幸的是，C# 语言不允许将一种类型的委托快捷地转换为另一种类型，即使两种委托类型支持完全相同的方法签名。因此，你必须从原始委托中解析出目标类型和方法信息，以便通过调用 `Delegate.CreateDelegate` 来构建一个 `UnboundDelegate` 实例。掌握了这两个技巧，你现在就有了一个可用的泛型绑定器。

**策略模式**

委托为实现策略模式提供了一种便捷的机制。简而言之，策略模式允许你根据运行时情况动态地交换计算算法。例如，考虑对一组项目进行排序的常见情况。假设你希望排序尽可能快。然而，由于系统环境的原因，需要更多的临时内存才能实现这种速度。这对于大小合理的集合来说效果很好，但如果集合变得非常大，执行快速排序所需的内存量可能会超过系统资源容量。对于这些情况，你可以提供一种速度慢得多但对系统资源消耗也少得多的排序算法。

策略模式允许你根据条件在运行时交换这些算法。这个例子虽然有点刻意，但完美地说明了策略模式的目的。

通常，你使用接口来实现策略模式。你声明一个所有策略实现都遵循的接口。这样，算法的使用者就不必关心它使用的是哪个具体的策略实现。图 10-1 展示了一个描述这种典型用法的图表。

```
消费者
    |
    | 使用
    v
«接口» 策略
    ^
    |
    | 实现
    |
具体策略 1    具体策略 2
```

**图 10-1.** *基于接口的策略模式的典型实现*

委托提供了一种比使用接口实现简单策略更轻量级的替代方案。接口仅仅是实现编程契约的一种机制。相反，你可以将你的委托声明视为用于实现契约，任何匹配该委托签名的方法都是一个潜在的具体策略。现在，消费者不再持有对抽象策略接口的引用，而是简单地保留一个委托实例。下面的例子说明了这种情况：

```csharp
using System;
using System.Collections;

public delegate Array SortStrategy( ICollection theCollection );

public class Consumer
{
    public Consumer( SortStrategy defaultStrategy ) {
        this.strategy = defaultStrategy;
    }

    private SortStrategy strategy;

    public SortStrategy Strategy {
        get { return strategy; }
        set { strategy = value; }
    }

    public void DoSomeWork() {
        // 使用策略。
        Array sorted = strategy( myCollection );
        // 对结果进行处理。
    }

    private ArrayList myCollection;
}

public class SortAlgorithms
{
    static Array SortFast( ICollection theCollection ) {
        // 执行快速排序。
    }

    static Array SortSlow( ICollection theCollection ) {
        // 执行慢速排序。
    }
}
```

当 `Consumer` 对象被实例化时，它被传入一个默认的排序策略，这不过是一个实现了 `SortStrategy` 委托签名的方法。如果运行时条件合适，排序策略就会被替换，并且 `Consumer.DoSomeWork` 方法会自动调用替换后的策略。你可以认为，以这种方式实现策略模式甚至比使用接口更灵活，因为委托可以绑定到静态方法和实例方法。因此，你可以创建一个包含操作所需状态数据的具体策略实现，只要委托指向一个包含该状态数据的类上的实例方法即可。类似地，委托也可以是由该类的属性返回的匿名方法。

**总结**



委托提供了一种一流的、由系统定义和实现的机制，用于统一表示回调。在本章中，你看到了声明和创建不同类型委托的各种方法，包括单播委托、多播委托、开放实例委托和匿名方法（这些方法本身就是委托）。此外，我还展示了如何使用委托作为事件的构建块。你可以使用委托来实现各种设计模式，因为委托是定义编程契约的绝佳手段。几乎所有设计模式的核心都是一个定义良好的契约。

下一章将详细介绍泛型，它可以说是 CLR 和 C# 语言中用于创建类型安全代码的最强大功能之一。

8733c11CMP3.qrk 10/4/07 10:41 PM 第 279 页

**2**

第 11 章

泛型

**对**泛型的支持是 C# 和 .NET 最出色的特性之一。泛型允许你创建开放类型，这些类型在运行时转换为封闭类型。每个唯一的封闭类型本身都是一个独特的类型。只有封闭类型才能被实例化。当你声明一个泛型类型时，你需要在声明中指定一个类型参数列表，通过提供类型实参来创建封闭类型，如下例所示：

```csharp
public class MyCollection<T>
{
    public MyCollection() {
    }
    private T[] storage;
}
```

在这个例子中，我声明了一个泛型类型 `MyCollection<T>`，它将集合中的类型视为未指定的类型。在此示例中，类型参数列表仅包含一个类型，其描述语法为：泛型类型列在尖括号之间，并用逗号分隔。标识符 `T` 实际上只是任何类型的占位符。在某个时刻，`MyCollection<T>` 的使用者将通过指定 `T` 所代表的具体类型来声明所谓的封闭类型。例如，假设另一个程序集想要创建一个包含 `int` 类型成员的 `MyCollection<T>` 构造类型。那么它可以像下面这样实现：

```csharp
public void SomeMethod() {
    MyCollection<int> collectionOfNumbers = new MyCollection<int>();
}
```

此示例中的 `MyCollection<int>` 就是封闭类型。`MyCollection<int>` 可以像任何其他声明的类型一样使用，并且它也遵循所有其他非泛型类型所遵循的相同规则。唯一的区别在于它源自一个泛型类型。在实例化时，`MyCollection<T>` 实现背后的 IL 代码会以这样一种方式进行 JIT 编译：`MyCollection<T>` 实现中所有使用类型 `T` 的地方都会被替换为 `int` 类型。

请注意，从同一个泛型类型创建的所有唯一的构造类型，实际上是完全不同的类型，它们之间没有隐式转换能力。例如，`MyCollection<long>` 是与 `MyCollection<int>` 完全不同的类型，你不能执行类似下面的操作：

```csharp
// 这行不通！！！
public void SomeMethod( MyCollection<int> intNumbers ) {
    MyCollection<long> longNumbers = intNumbers; // 错误！
}
```

**279**

8733c11CMP3.qrk 10/4/07 10:41 PM 第 280 页

**280**

第 11 章 ■ 泛型

如果你熟悉允许执行以下操作的数组协变规则，那么你可能会惊讶于无法使用构造的泛型类型实现同样的功能：

```csharp
public void ProcessStrings( string[] myStrings ) {
    object[] objs = myStrings;
    foreach( object o in objs ) {
        Console.WriteLine( o );
    }
}
```

区别在于，对于数组协变，赋值的源和目标属于同一类型 `System.Array`。数组协变规则只是允许你将一个数组赋值给另一个数组，只要数组中元素的声明类型在编译时可隐式转换。然而，对于两个构造的泛型类型，它们是完全独立的类型。

**泛型与 C++ 模板的区别**

当 C# 中所有其他元素的语法都基于相应的 C++ 语法时，泛型的语法与 C++ 模板相似并非偶然。这种方法允许你利用现有的知识。正如 C# 的典型风格，设计者简化了语法并去除了一些冗长之处。然而，相似之处仅此而已，因为 C# 泛型的行为与 C++ 模板截然不同，如果你来自 C++ 世界，必须确保理解这些差异。否则，你可能会发现自己试图以泛型根本无法工作的方式应用你的 C++ 模板知识。

两者之间的主要区别在于，泛型的扩展是动态的，而 C++ 模板的扩展是静态的。换句话说，C++ 模板总是在编译时扩展。因此，C++ 编译器必须能够访问所有模板类型——通常通过头文件——以及在编译时用于从模板类型创建封闭类型的任何类型。仅凭这一点，就不可能将 C++ 模板打包到库中。我知道许多开发者在第一次学习 C++ 模板时会对这个事实感到困惑。我记得有很多次，如果能将 C++ 模板打包到静态库或 DLL 中就好了。不幸的是，这是不可能的。这就是为什么 C++ 模板类型的所有代码通常都存在于头文件中。这使得将专有库代码打包到 C++ 模板中变得困难，因为你基本上必须将代码提供给任何需要使用它的人。STL 就是一个完美的例子：请注意，你最喜欢的 STL 实现的几乎每一部分都存在于头文件中。

另一方面，泛型可以打包到程序集中并在以后使用。构造类型不是在编译时形成的，而是在运行时形成的，更具体地说，是在 JIT 编译时形成的。在许多方面，这使得泛型更加灵活。然而，正如工程领域中的几乎所有事物一样，优势也伴随着劣势。在设计时，你必须以与 C++ 模板截然不同的方式对待泛型，正如你将在本章末尾看到的那样。

■**注意** 每次 JIT 编译器形成一个封闭类型时，都会为使用它的应用程序域初始化一个新类型。这自然会对应用程序的内存消耗（也称为工作集）提出要求。一旦一个类型被初始化并加载到应用程序域中，你就无法在不销毁应用程序域的情况下取消初始化并卸载它。在极少数情况下，你可能需要在设计使用泛型的系统时考虑这些后果。不过，一般来说，这种担忧通常很小。如果你的泛型类型声明了许多静态字段，从中创建许多封闭类型可能会对内存造成压力，因为每个封闭类型都会获得这些静态字段的自己的副本。此外，如果这些封闭类型在多个应用程序域中使用，那么对于加载该类型的每个应用程序域，都会有一份该静态数据的副本。

8733c11CMP3.qrk 10/4/07 10:41 PM 第 281 页

第 11 章 ■ 泛型

**281**

**泛型的效率与类型安全**

可以说，在集合中使用值类型时提高的效率是 C# 中泛型带来的最大好处之一。虽然基于 `System.Array` 的常规数组可以包含从多种类型创建的实例的异构集合，只要它持有对公共基类型（如 `System.Object`）的引用，但它确实有其缺点。看看下面的用法：

```csharp
public void SomeMethod( ArrayList col ) {
    foreach( object o in col ) {
        ISomeInterface iface = (ISomeInterface) o;
        o.DoSomething();
    }
}
```



由于 CLR 中的所有内容都派生自 System.Object，通过 col 变量传入的 ArrayList 可能包含各种混杂的对象。其中一些对象可能实际上并未实现 ISomeInterface。正如你所料，这段代码可能会引发 InvalidCastException。

然而，如果能够利用 C# 编译器的类型引擎在编译时帮助识别此类问题，那岂不是很好？这正是泛型让你能够做到的事情。使用泛型，你可以设计出类似下面的代码：

public void SomeMethod( IList<ISomeInterface> col ) {

foreach( ISomeInterface iface in col ) {

o.DoSomething();

}

}

在这里，该方法接受一个 IList<T> 接口。由于构造类型的类型参数是 ISomeInterface 类型，因此该列表只能包含 ISomeInterface 类型的对象。

这样一来，编译器在强制类型安全方面就有了更大的“权力”。

■**注意** 在编译时增加类型安全总是一件好事，因为在编译时尽早捕获基于类型不匹配的错误，远比在运行时才发现要好得多。

你也可以在不使用泛型的情况下解决同样的问题，但这需要手动编写一个类，其作用与 `List<ISomeInterface>` 构造类型相同。因此，泛型的另一个美妙之处与 C++ 模板类似：它们为构建新类型提供了一个易于特化的“外壳”。

编译器是你的朋友，你应该始终为其提供尽可能多的类型信息，以帮助它完成工作。由于 C# 和 CLR 中的一切都以某种方式派生自 System.Object，你可以轻易地剥离对象的所有类型信息，从而削弱编译器的能力。如果你来自 C++ 环境，想象一下如果倾向于将指向对象的指针作为 `void*` 传递，事情会变得多么糟糕。更不用说这种疯狂做法会带来的难以发现的 bug 了。

你刚刚看到的示例展示了如何使用泛型来获得更好的类型安全。然而，从效率角度来看，你还没有获得太多好处。真正的效率提升是在类型参数为值类型时体现出来的。请记住，插入到 System.Collections 命名空间中的集合（如 ArrayList）的值类型必须首先进行装箱，因为 ArrayList 维护的是一个 System.Object 类型的集合。一个仅用于保存一组整数的 ArrayList 会遭受严重的效率问题，因为整数在插入以及从 ArrayList 中引用或提取时，必须分别进行装箱和拆箱。此外，C# 中的拆箱操作通常由一个 IL 拆箱操作指令配合值类型数据的复制操作组成。泛型挺身而出，终结了这种疯狂。例如，编译以下代码，然后将程序集加载到 ILDASM 中，比较接受 Stack 实例的每个方法生成的 IL：

using System;

using System.Collections;

using System.Collections.Generic;

public class EntryPoint

{

static void Main() {

}

public void NonGeneric( Stack stack ) {

foreach( object o in stack ) {

int number = (int) o;

Console.WriteLine( number );

}

}

public void Generic( Stack<int> stack ) {

foreach( int number in stack ) {

Console.WriteLine( number );

}

}

}

你会注意到，NonGeneric 方法生成的 IL 代码比泛型版本多至少 10 条指令。这主要归因于 NonGeneric 方法必须进行的类型强制转换和拆箱操作。此外，如果 NonGeneric 方法在运行时遇到无法显式强制转换和拆箱为整数的对象，它可能会抛出 InvalidCastException。

显然，泛型通过不在编译时剥离宝贵的类型信息，为编译器提供了更大的自由度来帮助其完成工作。然而，你也可以认为效率提升如此之大，以至于 CLR 中引入泛型的主要动机是为了避免不必要的装箱操作。无论哪种方式，这两种优势都极其显著，值得充分利用。

**泛型类型占位符命名约定**

虽然没有硬性规定来命名泛型参数占位符，但建议你至少提供一个能稍微描述该类型将如何使用的名称。此外，按照惯例，占位符标识符的首字母应为大写 T，以表示它是一个类型。像这样的命名约定，类似于接口名称以大写 I 开头的约定，可以使代码通常更易于阅读。如果泛型类型定义只有一个类型参数且易于理解，通常将其命名为 T。

**泛型类型定义和构造类型**

正如我之前提到的，泛型类型是一种已编译的类型，但在从中创建封闭类型之前是无法使用的。非泛型类型也称为封闭类型，而泛型类型则称为开放类型。然而，可以通过泛型定义一个新的开放类型，如下例所示：

public class MyClass<T>

{

private T innerObject;

}

public class Consumer<T>

{

private MyClass< Stack<T> > obj;

}

在这种情况下，定义了一个泛型类型 `Consumer<T>`，并且它包含一个基于另一个泛型类型的字段。在声明 `Consumer<T>.obj` 字段的类型时，`MyClass< Stack<T> >` 保持开放状态，直到有人基于 `Consumer<T>` 声明一个构造类型，从而为包含的字段创建一个封闭类型。

**泛型类和结构体**

到目前为止，我向你展示的所有示例都是泛型类，但泛型的所有规则同样适用于结构体。事实上，你将使用的最常见的泛型声明类型是泛型类和结构体。此外，我之前在术语使用上比较随意，所以从现在开始，我会更加明确。

总的来说，所有泛型结构体和类类型的声明都遵循与常规结构体和类类型相同的规则。任何时候，只要类声明包含类型参数列表，那么从那时起，它就是一个泛型类型。同样，任何在泛型类型作用域内声明的嵌套类声明——无论它本身是否是泛型——本身也是一个泛型类型。这是因为封闭类型的完全限定名称需要一个类型参数才能完整指定嵌套类型。

泛型类型根据其类型参数列表中的参数数量进行重载。下面的例子说明了我的意思：

public class Container {}

public class Container<T> {}

public class Container<T, R> {}

这些声明在同一个命名空间中都是有效的。你可以根据需要声明任意多个基于 Container 标识符的泛型类型，只要每个类型的类型参数数量不同即可。你不能声明另一个名为 `Container<X, Y>` 的类型，即使类型参数列表中使用的标识符不同。泛型声明的名称重载规则基于类型参数的数量，而不是其占位符的名称。

当你声明一个泛型类型时，你声明的是所谓的开放类型。之所以这样称呼，是因为它的完整指定类型尚不可知。当你基于泛型类型定义声明另一个类型时，你声明的是所谓的构造类型，如下所示：

public class MyClass<T>

{

private Container<int> field1;

private Container<T> field2;

}



在之前的 `MyClass<T>` 声明中，两个字段都是构造类型，因为它们都基于泛型类型 `Container<T>` 声明了新的类型。然而，并非每个构造类型都是封闭类型。只有 `field1` 是封闭类型，而 `field2` 是开放类型，因为它的最终类型仍必须在运行时根据 `MyClass<T>` 的类型参数来确定。

8733c11CMP3.qrk 10/4/07 10:42 PM 第 284 页

**284**

第 11 章 ■ 泛型

在 C# 中，所有标识符都在特定作用域内声明并有效。例如，在方法内部，任何在方法花括号内声明的局部变量标识符仅在该作用域内可用。泛型中的类型参数标识符也存在类似的规则。在前面的示例中，标识符 `T` 仅在类声明本身的作用域内有效。考虑以下嵌套类示例：

```csharp
public class MyClass<T>
{
    public class MyNestedClass<R>
    {
    }
}
```

标识符 `R` 仅在嵌套类的作用域内有效，你不能在 `MyClass<T>` 声明的外部作用域中使用它。但是，你可以在嵌套类中使用 `T`，因为嵌套类定义在 `T` 有效的作用域内。通常认为，在嵌套作用域中隐藏外部参数标识符是一种不好的做法，就像在嵌套执行作用域中隐藏变量名标识符一样。例如，请尝试理解以下令人困惑的代码：

```csharp
public class MyClass<T>
{
    public class MyNestedClass<T>
    {
    }
    private Container<T> field1;
    static void Main() {
        // 这对 MyNestedClass 意味着什么？
        MyClass<int> closedTypeInstance = null;
    }
}
```

当在 `Main` 中声明封闭类型 `MyClass<int>` 时，这对嵌套类型意味着什么？

答案是：什么也不意味。尽管 `MyNestedClass<T>` 声明使用了相同的类型参数，但它并不会展开为以下形式：

```csharp
// 实际情况并非如此！
public class MyClass<int>
{
    public class MyNestedClass<int>
    {
    }
    private Container<int> field1;
}
```

仅仅因为 `MyClass<T>` 类型的类型参数已被指定，并不意味着 `MyNestedClass<T>` 也已被指定。事实上，将生成的 `MyClass<int>` 描述如下更为准确：

```csharp
public class MyClass<int>
{
    public class MyNestedClass<T>
    {
    }
    private Container<int> field1;
}
```

8733c11CMP3.qrk 10/4/07 10:42 PM 第 285 页

第 11 章 ■ 泛型

**285**

`MyNestedClass<T>` 仍然是开放的，即使它在参数列表中使用了与包含类型相同的标识符。实际发生的情况是，在 `MyNestedClass<T>` 的花括号内，外部类型 `MyClass<T>` 的类型参数被内部作用域的标识符隐藏而无法访问。更好的声明方式如下：

```csharp
public class MyClass<T>
{
    public class MyNestedClass<R>
    {
        private T innerfield1;
        private R innerfield2;
    }
    private Container<T> field1;
    static void Main() {
        MyClass<int> closedTypeInstance = null;
    }
}
```

现在，`MyNestedClass<R>` 的声明作用域可以同时访问 `T` 和 `R` 类型参数，如图所示。

泛型结构体和类，就像普通结构体和类一样，可以包含静态类型。然而，基于泛型类型的每个封闭类型都包含其自身的静态类型实例。当你考虑到每个封闭类型都是一个独立的、具体的类型时，这个事实就完全说得通了。因此，如果你需要在基于同一泛型类型的不同封闭类型之间共享静态数据，你必须设计其他方法来实现。一种技术涉及一个单独的、非泛型的类型，该类型包含被泛型类型引用的静态数据。这种机制通常使用单例模式实现。

■**注意** 请记住，带有静态初始化器的泛型类型要求每次 CLR 基于该泛型类型创建封闭类型时，都运行初始化代码。如果基于此类泛型类型创建了过多的封闭类型，复杂的类型初始化器或静态构造函数可能会增加应用程序的工作集。例如，如果你在泛型类型初始化器中创建了一个相当大的、按类型划分的数据结构，那么当基于它形成许多类型时，你可能会创建一个隐藏的内存消耗源。

**泛型接口**

除了类和结构体，你还可以声明泛型接口。这个概念是结构体和类泛型的自然延伸。自然地，.NET 1.1 基类库中声明的大量接口都是基于它们创建泛型版本的绝佳候选。一个完美的例子是 `IEnumerable<T>`。当泛型容器包含值类型时，它们生成的代码比非泛型容器高效得多，因为它们避免了任何不必要的装箱。任何泛型可枚举接口都必须有一种方法来枚举其中的泛型项，这是很自然的。因此，`IEnumerable<T>` 存在，并且你实现的任何可枚举容器都应该实现此接口。或者，你可以通过从 `Collection<T>` 派生自定义容器来免费获得它。

8733c11CMP3.qrk 10/4/07 10:42 PM 第 286 页

**286**

第 11 章 ■ 泛型

■**注意** 在创建自己的自定义集合类型时，应从 `System.Collections.ObjectModel` 命名空间中的 `Collection<T>` 派生它们。其他类型，如 `List<T>`，不适合被派生，并且旨在作为较低级别的存储机制。`Collection<T>` 实现了受保护的虚方法，你可以重写这些方法来自定义其行为，而 `List<T>` 则没有。

**泛型方法**

C# 支持泛型方法。存在于结构体、类或接口中的任何方法声明都可以声明为泛型方法。这包括静态方法以及虚方法或抽象方法。此外，你可以在非泛型类型上声明泛型方法。要声明泛型方法，只需在方法名称的末尾、方法的参数列表之前附加一个类型参数列表。你可以使用方法参数列表中的任何类型（包括方法返回类型）作为泛型参数之一。与嵌套类一样，在嵌套作用域（此处为泛型方法的作用域）中重用相同的标识符来隐藏外部类型标识符是一种不好的做法。让我们考虑一个泛型方法可能有用的示例。在以下代码中，我创建了一个容器，我想将另一个泛型容器的内容添加到此容器中：

```csharp
using System;
using System.Collections.Generic;

public class MyContainer<T> : IEnumerable<T>
{
    public void Add( T item ) {
        impl.Add( item );
    }

    // Converter<TInput, TOutput> 是 .NET Framework 2.0 中引入的一种新的委托类型，
    // 可以连接到知道如何将 TInput 类型转换为 TOutput 类型的方法。
    public void Add<R>( MyContainer<R> otherContainer, Converter<R, T> converter ) {
        foreach( R item in otherContainer ) {
            impl.Add( converter(item) );
        }
    }

    public IEnumerator<T> GetEnumerator() {
        foreach( T item in impl ) {
            yield return item;
        }
    }

    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() {
        return GetEnumerator();
    }

    private List<T> impl = new List<T>();
}

public class EntryPoint
{
    static void Main() {
```

8733c11CMP3.qrk 10/4/07 10:42 PM 第 287 页

第 11 章 ■ 泛型

**287**

```csharp
        MyContainer<long> lContainer = new MyContainer<long>();
        MyContainer<int> iContainer = new MyContainer<int>();
        lContainer.Add( 1 );
        lContainer.Add( 2 );
        iContainer.Add( 3 );
        iContainer.Add( 4 );
        lContainer.Add( iContainer,
                         EntryPoint.IntToLongConverter );
        foreach( long l in lContainer ) {
            Console.WriteLine( l );
        }
    }

    static long IntToLongConverter( int i ) {
        return i;
    }
}
```



static long IntToLongConverter( int i ) {

return i;

}

}

首先，请注意泛型方法 `Add<R>` 的语法，同时也要留意 `MyContainer<T>` 中 `Add` 的两个重载。显然，你需要一个方法来添加类型 `T` 的实例——因此需要 `Add( T )`。然而，如果能从 `MyContainer<T>` 形成的另一个封闭类型中添加整个对象范围，那将非常方便，只要源容器的封闭类型可以转换为目标容器的封闭类型。如果你查看 `Main` 方法，就能明白这里的意图。我想将 `MyContainer<int>` 实例中包含的对象放入 `MyContainer<long>` 的实例中。因此，我创建了一个泛型方法 `Add<R>`，以允许我接受包含任意类型的另一个容器。

不过，这种技巧有一个转折点。从逻辑上讲，我试图做的事情在类型上是完全合理的。

我想将一组 `int` 添加到一组 `long` 中，并且我知道 `int` 可以轻松隐式转换为 `long`，所以我应该能够做到这一点。虽然事实如此，但你必须考虑到泛型是在运行时动态形成的。而在运行时，无法保证 `Add<R>` 方法会看到由 `MyContainer<T>` 形成的哪种封闭类型。它可能是 `MyContainer<Apples>`，而 `Apple` 可能无法隐式转换为 `long`（假设它被传递给 `MyContainer<long>.Add<Apples>`）。那些习惯使用 C++ 模板的人会意识到这样做行不通，因为编译器会在编译时告知你是否试图执行无效转换。然而，泛型没有这种编译时的便利，因此在编译时会施加更多限制来禁止此类操作。因此，你必须寻找另一种解决方案，而一个好的方案是提供一个转换委托来完成这项工作。

基类库为此提供了 `System.Converter<T, R>` 委托。

这个委托的语法可能看起来有点陌生，但它只是一个泛型委托声明，我将在“泛型委托”一节中详细讨论。当调用者调用 `Add<R>` 时，他们还必须提供一个指向某个方法的泛型 `Converter<T, R>` 委托实例，该方法知道如何从源类型转换为目标类型。这就解释了上一个示例中 `IntToLongConverter` 方法的必要性。然后，`Add<R>` 方法使用这个委托来执行从一种类型到另一种类型的实际转换。在这种情况下，转换是隐式的，但仍然必须这样外部化，因为在编译时，编译器必须适应 `Add<R>` 方法可能接收任何类型的事实。

8733c11CMP3.qrk 10/4/07 10:42 PM 第 288 页

**288**

第 11 章 ■ 泛型

为了方便容器的枚举，我还声明了 `MyContainer<T>` 以实现 `IEnumerable<T>`。这允许你使用语法直观的 `foreach` 构造。

如果你不熟悉 C# 迭代器，你可能会注意到一些看起来陌生的语法。1 然而，请注意使用 `yield` 关键字为这个类创建枚举器是多么容易。这是该语言一个受欢迎的补充，因为声明和构造枚举容器的对象传统上是一项费力的任务。

**泛型委托**

通常，泛型用于容器类型的上下文中，其中封闭类型的字段或内部数组基于给定的类型参数。泛型方法通过提供更细粒度的泛型作用域来扩展泛型类型的能力。我还没有讨论泛型委托的强大功能。

你已经熟悉了传统的委托。如果你要声明一个接受两个参数（第一个是 `long`，第二个是 `object`）的委托，你可以声明如下委托：

public delegate void MyDelegate( long l, object o );



在上一节中，当我展示泛型转换器委托的用法时，你已经初步了解了泛型委托。泛型转换器委托的声明如下所示：  
`public delegate TOutput Converter<TInput, TOutput>(TInput input);`  

它看起来与其他委托无异，只是在其名称后紧跟了一个类型参数列表，这是泛型的典型特征。正如非泛型委托看起来与没有方法体的方法声明相似，泛型委托的声明几乎与没有方法体的泛型方法声明相同。类型参数列表位于委托名称之后，但在委托的参数列表之前。

泛型转换器在其类型参数列表中使用了占位符标识符 `TInput` 和 `TOutput`，这些类型在委托声明的其他部分被使用。在泛型委托声明中，类型参数列表中的类型在整个委托声明范围内有效，包括返回类型，如前面泛型转换器委托的声明所示。

创建 `Converter<TInput, TOutput>` 委托的实例与创建其他任何委托的实例相同。创建泛型委托实例时，你可以使用 `new` 运算符，并在编译时显式提供类型列表。或者，你也可以使用上一节 `MyContainer<T>` 示例中使用的简化语法，此时编译器会推断类型参数。为方便起见，我重新打印了该示例的 `Main` 方法：

```csharp
static void Main() {
    MyContainer<long> lContainer = new MyContainer<long>();
    MyContainer<int> iContainer = new MyContainer<int>();
    lContainer.Add( 1 );
    lContainer.Add( 2 );
    iContainer.Add( 3 );
    iContainer.Add( 4 );
    lContainer.Add( iContainer,
        EntryPoint.IntToLongConverter );
    foreach( long l in lContainer ) {
        Console.WriteLine( l );
    }
}
```

注意，最后一个 `Add` 方法的第二个参数只是对方法的引用，而不是显式创建委托本身。这是可行的，因为 C# 语言定义了方法组转换规则。当从方法实际创建委托时，泛型的封闭类型会通过一个复杂的模式匹配算法，从 `IntToLongConverter` 方法本身的参数类型中推断出来。事实上，对 `Add<T>` 的调用在调用点没有任何显式的类型参数列表。编译器能够执行完全相同的模式匹配，以推断所调用的 `Add<T>` 方法的封闭形式，在本例中为 `Add<int>`。

你也可以将代码写成如下形式，其中每个类型都显式提供：

```csharp
static void Main() {
    MyContainer<long> lContainer = new MyContainer<long>();
    MyContainer<int> iContainer = new MyContainer<int>();
    lContainer.Add( 1 );
    lContainer.Add( 2 );
    iContainer.Add( 3 );
    iContainer.Add( 4 );
    lContainer.Add<int>( iContainer,
        new Converter<int, long>( EntryPoint.IntToLongConverter) );
    foreach( long l in lContainer ) {
        Console.WriteLine( l );
    }
}
```

在这个示例中，所有类型都显式给出，编译器无需在编译时推断它们。无论哪种方式，生成的 IL 代码都是相同的。大多数情况下，你可以依赖编译器的类型推断引擎。然而，根据代码的复杂程度，有时你可能需要显式提供类型列表来帮助编译器。

除了像前面的示例那样提供从容器类型外部化类型转换的方法外，泛型委托还有助于解决一个特殊问题，我在以下代码中演示了这一点：

```csharp
// 这不会按预期工作！！！
using System;
using System.Collections.Generic;

public delegate void MyDelegate( int i );

public class DelegateContainer<T>
{
```


public void Add( T del ) {

imp.Add( del );

}

8733c11CMP3.qrk 10/4/07 10:42 PM Page 290

**290**

第 11 章 ■ 泛型

public void CallDelegates( int k ) {

foreach( T del in imp ) {

// del( k );

}

}

private List<T> imp = new List<T>();

}

public class EntryPoint

{

static void Main() {

DelegateContainer<MyDelegate> delegates =

new DelegateContainer<MyDelegate>();

delegates.Add( EntryPoint.PrintInt );

}

static void PrintInt( int i ) {

Console.WriteLine( i );

}

}

如上所述，前面的代码可以编译通过。但请注意 `CallDelegates` 方法中被注释掉的那一行。如果你取消注释并尝试使用微软编译器重新编译，将会得到以下错误：

error CS0118: 'del' 是一个 '变量'，但被当作 '方法' 使用

问题在于编译器无法知道占位符 `T` 所表示的类型是一个委托。那些在本章中一直超前阅读的读者可能会疑惑，为什么没有一种约束形式（我稍后会介绍约束）来向编译器提示它是一个委托。好吧，即使有这种约束，编译器也不可能知道如何调用该委托。约束无法携带委托接受多少个参数的信息。请记住，与 C++ 模板不同，泛型是动态的，封闭类型是在运行时而非编译时形成的。因此，在运行时，由 `del` 表示的委托可以接受任意数量的参数。我简直无法想象，试图设计一种在调用委托之前将动态数量的参数压入堆栈的方法会带来多大的麻烦。基于所有这些原因，创建一个封闭类型（其中某个类型参数是委托类型）通常意义不大，因为毕竟你无法正常地通过它进行调用。

在这种情况下，你可以做的是应用一个泛型委托，向编译器提供更多关于你想用这个委托做什么的信息。例如，使用泛型委托，你可以有效地表达：“我希望你只使用那些接受两个参数并返回任意类型的委托。” 这足以让编译器越过障碍，并允许它生成对泛型有意义的代码。毕竟，如果你向编译器提供这么多信息，它至少知道在通过委托进行调用之前需要将多少个参数压入堆栈。以下代码展示了如何解决前面提到的情况：

using System;

using System.Collections.Generic;

public delegate void MyDelegate<T>( T i );

public class DelegateContainer<T>

{

8733c11CMP3.qrk 10/4/07 10:42 PM Page 291

第 11 章 ■ 泛型

**291**

public void Add( MyDelegate<T> del ) {

imp.Add( del );

}

public void CallDelegates( T k ) {

foreach( MyDelegate<T> del in imp ) {

del( k );

}

}

private List<MyDelegate<T> > imp = new List<MyDelegate<T> >();

}

public class EntryPoint

{

static void Main() {

DelegateContainer<int> delegates =

new DelegateContainer<int>();

delegates.Add( EntryPoint.PrintInt );

delegates.CallDelegates( 42 );

}

static void PrintInt( int i ) {

Console.WriteLine( i );

}

}

**泛型类型转换**

正如我在本章前面所介绍的，对于由同一个泛型类型形成的不同构造类型，不存在隐式类型转换。在确定 `List<int>` 类型的对象是否可以隐式转换为 `List<object>` 类型的对象时，适用的规则与确定 `X` 类型的对象是否可以隐式转换为 `Y` 类型的对象时相同。当需要这种转换时，你必须创建一个自定义的隐式转换运算符，就像在转换 `X` 类型和 `Y` 类型的对象（当它们没有继承关系时）一样。否则，你需要创建一个转换方法来实现从一种类型到另一种类型的转换。例如，以下代码是无效的：

// 无效代码！！！

public void SomeMethod( List<int> theList ) {

List<object> theSameList = theList; // 哎呀！！！

}



如果你看过 `List<T>` 的文档，可能会注意到一个名为 `ConvertAll<TOutput>` 的泛型方法。使用此方法，你可以将 `List<int>` 类型的泛型列表转换为 `List<object>`。但是，你必须按照上一节所述，向该方法传递一个泛型转换委托的实例。这是该方法能够知道如何将每个包含的实例从源类型转换为目标类型的唯一途径。即使你可以调用一个方法将 `List<int>` 转换为 `List<object>`，你仍然必须提供明确的手段，说明它如何将 `int` 转换为 `object`。

熟悉策略模式的人可能会觉得这很熟悉。本质上，你可以在运行时为 `ConvertAll<TOutput>` 方法提供一种对包含的实例进行转换的方式，根据转换的复杂程度，这种方式可能针对其运行的平台进行调优。换句话说，如果你要将 `List<Apples>` 转换为 `List<Oranges>`，你可以根据情况提供几种不同的转换方法供选择。例如，其中一种方法可能针对资源丰富的环境进行了高度优化，因此在这些环境中运行速度更快。另一种版本可能针对最小资源使用进行了优化，但速度要慢得多。在运行时，会构建适当的转换委托，以绑定到适合当前任务的转换方法。

**默认值表达式**

有时，在处理泛型类型定义和泛型方法定义时，你需要将参数化类型的对象或值实例初始化为其默认值。回想一下，引用类型的默认值等同于将其设置为 `null`，而值类型的默认值则等同于将其所有底层位设置为 0。你需要一个用于泛型的表达式来考虑这两种语义差异，为此，你可以使用以下代码示例中所示的默认值表达式：

```csharp
using System;

public class MyContainer<T>
{
    public MyContainer() {
        // 创建初始容量。
        imp = new T[ 4 ];
        for( int i = 0; i < imp.Length; ++i ) {
            imp[i] = default(T);
        }
    }

    public bool IsNull( int i ) {
        if( i < 0 || i >= imp.Length ) {
            throw new ArgumentOutOfRangeException();
        }
        if( imp[i] == null ) {
            return true;
        } else {
            return false;
        }
    }

    private T[] imp;
}

public class EntryPoint
{
    static void Main() {
        MyContainer<int> intColl =
            new MyContainer<int>();
        MyContainer<object> objColl =
            new MyContainer<object>();

        Console.WriteLine( intColl.IsNull(0) );
        Console.WriteLine( objColl.IsNull(0) );
    }
}
```

请注意 `MyContainer<T>` 构造函数中的语法，其中数组中的每个项都显式初始化为其默认值。在运行时，`T` 的类型可能是值类型或引用类型，因此你不能简单地将值设置为 `null` 并期望它对值类型也有效。事实上，如果你尝试将 `imp[i]` 赋值为 `null`，编译器会友好地提醒你以下错误：

```
default_value_1.cs(8,13): error CS0403: Cannot convert null to type parameter ➥
'T' because it could be a value type. Consider using 'default(T)' instead.
```

在测试变量是否为 `null` 时，你也应该使用 `default` 表达式，因为毕竟它可能是值类型。但是，在这种情况下，编译器无法帮助你识别何时应该这样做，正如你在示例中看到的那样。如果你运行前面的代码，你会得到如下输出：

```
False
True
```

这可能不是预期的结果。如果你修改代码，使 `IsNull` 方法看起来像下面的示例，你将得到更符合预期结果的输出：

```csharp
public class MyContainer<T>
{
    public MyContainer() {
        // 创建初始容量。
        imp = new T[ 4 ];
        for( int i = 0; i < imp.Length; ++i ) {
            imp[i] = default(T);
        }
    }

    public bool IsNull( int i ) {
        if( i < 0 || i >= imp.Length ) {
            throw new ArgumentOutOfRangeException();
        }
        if( Object.Equals(imp[i], default(T)) ) {
            return true;
        } else {
            return false;
        }
    }

    private T[] imp;
}
```

**可为空类型**

与前面的讨论相关的是 `null` 值的概念及其所承载的语义含义。引用类型的 `null` 状态很容易表示。如果引用的值设置为 `null`，通常意味着该变量没有值。这在语义上与说值为 0 有很大不同。从语义上讲，设置为 `null` 的变量没有值，甚至没有 0 这个值。

对于值类型，传统上表示 `null` 的语义含义要麻烦得多。如果你将值设置为 0，这可能意味着该值为 `null`。那么，当值实际上是 0 而不是 `null` 时，你又该如何表示呢？许多技术涉及维护另一个布尔值来指示该值类型实际上传达了含义，例如一个名为 `isNull` 的 `bool` 值。

为了帮助你避免管理这种繁琐且容易出错的机制，.NET 基类库为你提供了 `System.Nullable<T>` 类型，如下面的代码所示：

```csharp
using System;

public class Employee
{
    public Employee( string firstName,
                     string lastName ) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.terminationDate = null;
        this.ssn = default(Nullable<long>);
    }

    public string firstName;
    public string lastName;
    public Nullable<DateTime> terminationDate;
    public long? ssn; // 简写表示法
}

public class EntryPoint
{
    static void Main() {
        Employee emp = new Employee( "Vasya",
                                     "Pupkin" );
        emp.ssn = 1234567890;

        Console.WriteLine( "{0} {1}",
                           emp.firstName,
                           emp.lastName );

        if( emp.terminationDate.HasValue ) {
            Console.WriteLine( "Start Date: {0}",
                               emp.terminationDate );
        }

        long tempSSN = emp.ssn ?? -1;
        Console.WriteLine( "SSN: {0}",
                           tempSSN );
    }
}
```

这段代码演示了声明可为空类型的两种方式。`Employee` 类型中的第一个可为空字段是 `terminationDate` 字段，它使用 `System.Nullable<DateTime>` 类型声明。

`Nullable<T>` 的一个属性是 `HasValue`，当可为空值非 `null` 时返回 `true`，否则返回 `false`。`Employee` 中的第二个可为空值是 `ssn` 字段；不过，这次我选择使用 C# 中可为空类型的简写表示法，只需在字段的类型声明后跟一个问号即可。在内部，编译器处理此方式与处理 `terminationDate` 字段的声明完全相同。

■**提示** 就个人而言，我觉得即使显式使用 `Nullable<T>` 需要更多输入，但在阅读代码时，它肯定比字段类型末尾的小问号更难被忽略。始终倾向于编写清晰可读的代码，而不是花哨、取巧的代码。



使用可为空类型时，最后需要考虑的一点是如何对其进行赋值和取值。在 `Employee` 的构造函数中，你可以看到我首先将 `null` 赋值给了这些可为空类型。编译器会为 `null` 值使用隐式转换来正确处理。实际上，当我在构造函数中为 `ssn` 字段赋值时，我使用了 `default` 表达式语法，这与编译器将 `terminationDate` 可为空值赋值为 `null` 时所做的操作相同。最后，你必须考虑将可为空类型赋值给非空类型意味着什么。例如，在 `Main` 方法中，我想根据 `emp.ssn` 的值来赋值 `tempSSN`。但是，由于 `emp.ssn` 是可空类型，如果 `emp.ssn` 恰好没有值，那么 `tempSSN` 应该被赋值为什么呢？这时，你就必须使用空合并运算符 `??`。这个运算符允许你指定，当你要赋值的可空值没有值时，你希望将非空值设置为什么。因此，在上面的例子中，我是在说：“将 `tempSSN` 的值设置为 `emp.ssn`，如果 `emp.ssn` 没有值，则将 `tempSSN` 设置为 `-1`。” 有了这些工具，在系统中表示语义上可能为 null 的值就变得轻而易举了，当你使用值来表示数据库字段中可为空的字段时，这非常方便。

**构造类型控制可访问性**

当你从泛型类型构建构造类型时，必须考虑泛型类型和作为类型参数提供的类型的可访问性，以确定整个构造类型的可访问性。例如，以下代码是无效的，无法编译：

```csharp
public class Outer
{
    private class Nested
    {
    }

    public class GenericNested<T>
    {
    }

    private GenericNested<Nested> field1;
    public GenericNested<Nested> field2; // 哎呀！
}
```

问题出在 `field2` 上。`Nested` 类型是私有的，那么 `GenericNested<Nested>` 怎么可能成为公共类型呢？当然，答案是不能。对于构造类型，其可访问性是泛型类型的可访问性与参数列表中提供的类型的可访问性的交集。

**泛型与继承**

C# 泛型类型不能直接从类型参数派生。但是，你可以使用以下类型参数来构造它们所派生的基类型：

```csharp
// 这是无效的！！
public class MyClass<T> : T
{
}
```

```csharp
// 但这是有效的。
public class MyClass<T> : Stack<T>
{
}
```

■**提示** 使用 C++ 模板时，直接从类型参数派生提供了一种特殊的灵活性。如果你曾经使用过活动模板库 (ATL) 进行 COM 开发，那么你无疑会遇到过这种技术，因为 ATL 广泛使用它来避免对虚方法调用的需求。同样的技术也用于 C++ 模板，以便在编译时生成整个层次结构。更多示例，我建议你阅读 Andrei Alexandrescu 的《Modern C++ Design: Generic Programming and Design Patterns Applied》（波士顿，马萨诸塞州：Addison-Wesley Professional，2001 年）。这是另一个例子，展示了 C++ 模板本质上是静态的，而 C# 泛型是动态的。

让我们研究一下可以用来在一定程度上模拟相同行为的技术。通常情况下，你可以通过增加一层间接性来实现类似的效果。很多时候，在 C++ 中，当模板类型直接从某个类型参数派生时，会假定为该类型参数指定的类型表现出某种期望的行为。例如，你可以使用 C++ 模板执行以下操作：

```cpp
// 注意：这是用于示例的 C++ 代码
class Employee
{
public:
    long get_salary() {
        return salary;
    }
    void set_salary( long salary ) {
        this->salary = salary;
    }
private:
    long salary;
};

template< class T >
class MyClass : public T
{
};

void main()
{
    MyClass<Employee> myInstance;
    myInstance.get_salary();
}
```



在 `main` 函数中，请注意对 `get_salary` 的调用。尽管初看有些奇怪，但它运行良好，因为 `MyClass<T>` 继承了编译时为 `T` 指定的任何类型的实现。在本例中，该类型 `Employee` 实现了 `get_salary`，而 `MyClass<Employee>` 继承了该实现。显然，这里对 `MyClass<T>` 中为 `T` 提供的类型施加了一个假设，即该类型将支持一个名为 `get_salary` 的方法。如果不支持，C++ 编译器会在编译时报错。这是一种静态多态性或基于策略的

8733c11CMP3.qrk 10/4/07 10:42 PM 第 297 页

第 11 章 ■ 泛型

**297**

编程形式。在传统情况下，多态性是在称为动态多态性的虚方法上下文中解释的。你无法使用 C# 泛型实现静态多态性。

但是，你可以通过一种称为*约束*的机制，要求形成封闭类型时给定的类型参数支持特定的契约，我将在下一节中介绍这一点。

**约束**

到目前为止，我展示的大多数泛型示例都涉及某种集合风格的类，该类保存一组特定类型的对象或值。但很多时候，你需要创建不仅包含各种类型实例，而且还能通过调用其方法或访问其属性来直接使用这些对象的泛型类型。例如，假设你有一个泛型类型，它保存任意几何形状的实例，这些形状都实现了一个名为 `Area` 的属性。此外，你需要该泛型类型实现一个属性——比如 `TotalArea`——用于累加所有包含形状的面积。这里的保证是，泛型容器中的每个几何形状都将实现 `Area` 属性。你可能会倾向于编写如下代码：

```csharp
using System;
using System.Collections.Generic;

public interface IShape
{
    double Area {
        get;
    }
}

public class Circle : IShape
{
    public Circle( double radius ) {
        this.radius = radius;
    }

    public double Area {
        get {
            return 3.1415*radius*radius;
        }
    }

    private double radius;
}

public class Rect : IShape
{
    public Rect( double width, double height ) {
        this.width = width;
        this.height = height;
    }

    public double Area {
        get {
            return width*height;
        }
    }
```

8733c11CMP3.qrk 10/4/07 10:42 PM 第 298 页

**298**

第 11 章 ■ 泛型

```csharp
    private double width;
    private double height;
}

public class Shapes<T>
{
    public double TotalArea {
        get {
            double acc = 0;
            foreach( T shape in shapes ) {
                // 这行代码无法编译！！！
                acc += shape.Area;
            }
            return acc;
        }
    }

    public void Add( T shape ) {
        shapes.Add( shape );
    }

    private List<T> shapes = new List<T>();
}

public class EntryPoint
{
    static void Main() {
        Shapes<IShape> shapes = new Shapes<IShape>();
        shapes.Add( new Circle(2) );
        shapes.Add( new Rect(3, 5) );
        Console.WriteLine( "Total Area: {0}",
            shapes.TotalArea );
    }
}
```

有一个主要问题，即代码无法编译。有问题的代码行位于 `Shapes<T>` 的 `TotalArea` 属性内部。编译器报错如下：

```
error CS0117: 'T' does not contain a definition for 'Area'
```

所有这些关于要求包含的类型 `T` 支持 `Area` 属性的讨论听起来很像一个契约，因为它确实就是！C# 泛型本质上是动态的而非静态的，因此如果没有一些额外信息，你无法达到预期效果。每当你在 C# 世界中听到*契约*这个词时，你可能会开始想到接口。因此，我选择让我的两个形状都实现 `IShape` 接口。这样，`IShape` 接口定义了契约，而形状实现了该契约。然而，这仍然不足以让 C# 编译器能够编译之前的代码。

C# 泛型必须有一种方法在运行时强制执行类型 `T` 支持特定契约的规则，因为构造类型是在运行时动态形成的。一个天真的解决尝试可能如下所示：

```csharp
public class Shapes<T>
{
    public double TotalArea {
        get {
```


8733c11CMP3.qrk 10/4/07 10:42 PM 第 299 页

**第 11 章 ■ 泛型**

**299**

double acc = 0;

foreach( T shape in shapes ) {

// 不要这样做！！！

IShape theShape = (IShape) shape;

acc += theShape.Area;

}

return acc;

}

}

public void Add( T shape ) {

shapes.Add( shape );

}

private List<T> shapes = new List<T>();

}

对 `Shapes<T>` 的这种修改在大多数情况下的确能够编译并运行。然而，由于在 `foreach` 循环中进行了类型转换，这个泛型已经失去了一些“纯洁性”。试想一下，如果在深夜因咖啡因作用而精神恍惚时，你尝试创建一个构造类型 `Shapes<int>`。编译器会很乐意地满足你。但是，如果你试图从 `Shapes<int>` 实例中获取 `TotalArea` 属性，会发生什么呢？正如所料，当 `TotalArea` 属性访问器尝试将 `int` 转换为 `IShape` 时，你会得到一个运行时异常。使用泛型的主要好处之一是更好的类型安全性，但在这个例子中，我已经将类型安全性抛到了九霄云外。那么，你应该怎么做呢？答案在于一个称为*泛型约束*的概念。请看下面正确的实现：

public class Shapes<T>

where T: IShape

{

public double TotalArea {

get {

double acc = 0;

foreach( T shape in shapes ) {

acc += shape.Area;

}

return acc;

}

}

public void Add( T shape ) {

shapes.Add( shape );

}

private List<T> shapes = new List<T>();

}

注意类声明第一行下面使用 `where` 关键字的那一行。它的意思是：“定义类 `Shapes<T>`，其中 `T` 必须实现 `IShape`。”现在，编译器拥有了强制类型安全所需的一切，而 JIT 编译器也拥有了在运行时构建可工作代码所需的一切。当你尝试创建 `T` 未实现 `IShape` 的构造类型时，编译器会得到一个提示，从而通过编译时错误来通知你。

约束的语法非常简单。每个类型参数可以有一个 `where` 子句。在 `where` 子句中，类型参数后面可以列出任意数量的接口，但最多只能有一个类。这个限制是直观的，因为一个给定类型只能从一个类派生，但可以实现无限数量的接口。此外，你可以在约束子句中使用特殊关键字来指定特定的类型参数。只有一个约束可以命名一个类类型（因为 CLR 没有多重继承的概念），因此该约束被称为*主要约束*。另外，主要约束可以不指定类名，而是列出特殊关键字 `class` 或 `struct`，用于指示类型参数必须是类或结构体。然后，约束子句可以包含尽可能多的次要约束，这些通常是一系列接口。最后，你可以列出一个构造函数约束，其形式为 `new()`。

这约束了参数化类型，使其必须具有一个默认的无参构造函数。类类型必须显式定义一个默认构造函数，而对于值类型，`new()` 约束是自动的，因为它们具有系统生成的默认构造函数。

习惯上，每个 `where` 子句在类头下方单独成行，顺序不限。`where` 子句中冒号后的每个约束之间用逗号分隔。话虽如此，让我们来看一些约束示例：

using System.Collections.Generic;

public class MyValueList<T>

where T: struct

// 但不能这样做

// where T: struct, new()

{

public void Add( T v ) {

imp.Add( v );

}

private List<T> imp = new List<T>();

}

public class EntryPoint

{

static void Main() {

MyValueList<int> intList =

new MyValueList<int>();

intList.Add( 123 );

// 不能这样做。

// MyValueList<object> objList =

// new MyValueList<object>();

}

}

在这段代码中，你可以看到一个 `struct` 约束的例子。出于某种原因，你可能需要创建一个只能包含值类型的容器。或者，约束也可以声明为只允许类类型。顺便提一下，在 Visual Studio 版本的 C# 编译器中，我无法创建同时包含 `class` 和 `struct` 的约束。当然，这样做毫无意义，因为在约束列表中既不包含 `struct` 也不包含 `class` 也能达到同样的效果。尽管如此，如果你尝试这样做，编译器会报错，提示如下：

error CS0449: 'class' 或 'struct' 约束必须出现在任何其他约束之前

8733c11CMP3.qrk 10/4/07 10:42 PM 第 301 页

**第 11 章 ■ 泛型**

**301**

这个编译器错误似乎可以更好地表述为：一个约束子句中只允许有一个主要约束。你还会看到我注释掉了一行备选约束，其中我尝试包含 `new()` 约束来强制为 `T` 指定的类型支持默认构造函数。显然，对于值类型，这个约束是多余的，指定它应该是无害的。即便如此，编译器也不允许你同时提供 `new()` 约束和 `struct` 约束。现在让我们看一个稍微复杂一点的例子，它展示了两个约束子句：

using System;

using System.Collections.Generic;

public interface IValue

{

// IValue 方法。

}

public class MyDictionary<TKey, TValue>

where TKey: struct, IComparable<TKey>

where TValue: IValue, new()

{

public void Add( TKey key, TValue val ) {

imp.Add( key, val );

}

private Dictionary<TKey, TValue> imp

= new Dictionary<TKey, TValue>();

}

我声明 `MyDictionary<TKey, TValue>` 的方式是将键值约束为值类型。我还希望这些键值是可比较的，因此我要求 `TKey` 类型实现 `IComparable<TKey>`。这个例子展示了两个约束子句，每个类型参数一个。

在这种情况下，我允许 `TValue` 类型是结构体或类，但我确实要求它支持定义的 `IValue` 接口以及一个默认构造函数。

总的来说，C# 泛型中内置的约束机制简单明了。约束的复杂性易于管理和解读，几乎不会出现意外。随着语言和 CLR 的发展，我怀疑随着泛型应用的不断探索，这个领域会有所增加。例如，在约束子句中使用 `class` 和 `struct` 约束的能力是相对较晚才加入标准的。

最后，泛型接口的约束格式与泛型类和结构体完全相同。

**非类类型上的约束**

到目前为止，我讨论的约束都是在类、结构体和接口的上下文中。实际上，任何可以声明为泛型的实体都可以拥有可选的约束子句。对于泛型方法和委托声明，约束子句位于方法或委托的形参列表之后。在方法和委托声明中使用约束子句确实会产生一些看起来奇怪的语法，如下例所示：

using System;

public delegate R Operation<T1, T2, R>( T1 val1,

T2 val2 )

where T1: struct

8733c11CMP3.qrk 10/4/07 10:42 PM 第 302 页

**302**

**第 11 章 ■ 泛型**

where T2: struct

where R: struct;

public class EntryPoint

{

public static double Add( int val1, float val2 ) {

return val1 + val2;

}

static void Main() {

Operation<int, float, double> op =

new Operation<int, float, double>( EntryPoint.Add ); Console.WriteLine( "{0} + {1} = {2}",

1, 3.2, op(1, 3.2f) );

}

}



我为一个接受两个参数并具有返回值的运算符方法声明了一个泛型委托。我的约束条件是参数和返回值都必须是值类型。对于泛型方法，约束子句位于方法声明之后，但在方法体之前。请注意，在 Main 方法中创建委托时，我必须告诉编译器我需要的 `Operation<T1, T2, R>` 委托的确切构造类型。

**泛型系统集合**

在 C# 和 CLR 中，泛型最自然的用途似乎就是集合类型。这可能是因为，与 `System.Collections` 命名空间中的集合类型相比，使用泛型容器来保存值类型可以极大地提高效率。当然，你也不能忽视使用泛型集合所带来的额外类型安全性。

任何时候，只要你获得了额外的类型安全性，就一定能减少运行时类型转换异常，因为编译器可以在编译时捕获许多此类异常。

我鼓励你去查看 .NET Framework 文档中关于 `System.Collections.Generic` 命名空间的内容。在那里，你会找到 Framework 提供的所有泛型集合类。该命名空间包括 `Dictionary<TKey, TValue>`、`LinkedList<T>`、`List<T>`、`Queue<T>`、`SortedDictionary<TKey, TValue>`、`SortedList<T>`、`HashSet<T>` 和 `Stack<T>`。

根据它们的名称，与 `System.Collections` 下的非泛型类相比，这些类型的用途应该会让你感到熟悉。尽管 `System.Collections.Generic` 命名空间中的容器可能无法完全满足你的需求，但你仍然可以创建自己的集合，特别是考虑到 `System.Collections.ObjectModel` 中提供了可扩展的类型。

在创建自己的集合类型时，你经常会发现需要能够比较所包含的对象。在用 C# 编码时，使用内置的相等和不等运算符来执行比较是很自然的。然而，我建议你远离它们，因为类和结构体对运算符的支持——尽管是可能的——并不是 CLS 的一部分。一些语言对运算符的支持进展缓慢。因此，你的容器必须为包含不支持比较运算符的类型的情况做好准备。这也是 `IComparer` 和 `IComparable` 等接口存在的原因之一。

当你在 `System.Collections` 中创建 `SortedList` 类型的实例时，你可以提供一个支持 `IComparer` 的对象的实例。然后，`SortedList` 在需要比较其包含的两个键实例时，就会使用该对象。如果你不提供支持 `IComparer` 的对象，`SortedList` 会查找所包含的键对象上的 `IComparable` 接口来进行比较。自然，如果所包含的键对象不支持 `IComparable`，你就需要提供一个显式的比较器。接受 `IComparer` 类型的构造函数重载版本正是为此情况而存在的。

泛型版本的排序列表 `SortedList<TKey, TValue>` 遵循类似的模式。当你创建 `SortedList<TKey, TValue>` 时，你可以选择提供一个实现了 `IComparer<T>` 接口的对象，以便它能比较两个键。如果你不提供，`SortedList<TKey, TValue>` 默认会使用所谓的*泛型比较器*。泛型比较器只是一个派生自抽象类 `Comparer<T>` 的对象，可以通过静态属性 `Comparer<T>.Default` 获得。基于非泛型 `SortedList`，你可能会认为，如果 `SortedList<TKey, TValue>` 的创建者没有提供比较器，它就会查找所包含的键类型上的 `IComparable<T>`。这种方法会导致问题，因为所包含的键类型可能支持 `IComparable<T>`，也可能支持非泛型的 `IComparable`。因此，默认比较器充当了一个额外的间接层。默认比较器会检查类型参数中提供的类型是否实现了 `IComparable<T>`，如果没有，则检查它是否支持 `IComparable`，从而使用它找到的第一个接口。使用这个额外的间接层为所包含的类型提供了更大的灵活性。让我们看一个例子来说明我刚才描述的内容：

```csharp
using System;
using System.Collections.Generic;

public class EntryPoint
{
    static void Main() {
        SortedList<int, string> list1 =
            new SortedList<int, string>();
        SortedList<int, string> list2 =
            new SortedList<int, string>( Comparer<int>.Default );
        list1.Add( 1, "one" );
        list1.Add( 2, "two" );
        list2.Add( 3, "three" );
        list2.Add( 4, "four" );
    }
}
```

我声明了两个 `SortedList<TKey, TValue>` 实例。在第一个实例中，我使用了无参构造函数；在第二个实例中，我显式地为整数提供了一个比较器。在这两种情况下，结果都是一样的，因为我在 `list2` 的构造函数中提供了默认的泛型比较器。我这样做主要是为了让你看到传入默认泛型比较器的语法。你也可以轻松地为 `Comparer` 的类型参数列表提供任何其他类型，只要它支持 `IComparable` 或 `IComparable<T>`。

**泛型系统接口**

鉴于运行时库提供了容器类型的泛型版本，那么它也提供了常用接口的泛型版本也就不足为奇了。这对于那些试图实现最大类型安全性的人来说是一件好事。例如，你的类和结构体可以实现 `IComparable<T>` 和/或 `IComparable`，以及 `IEquatable<T>`。自然，`IComparable<T>` 是 `IComparable` 的一个类型更安全的版本，在可能的情况下应优先使用。

■**注意** `IEquatable<T>` 是在 .NET 2.0 中添加的，它提供了一个类型安全的接口，通过该接口可以对值类型或引用类型执行相等性比较。

`System.Collections.Generic` 命名空间还定义了大量接口，它们是 `System.Collections` 中接口的泛型版本。这些接口包括 `ICollection<T>`、`IDictionary<TKey, TValue>` 和 `IList<T>`。其中有两个接口值得特别提及：`IEnumerator<T>` 和 `IEnumerable<T>`。在开发后期，微软的开发团队决定让 `IEnumerator<T>` 派生自 `IEnumerator`，让 `IEnumerable<T>` 派生自 `IEnumerable`，他们认为这是一个好主意。这个决定已被证明是颇具争议的。C# 语言的开发者之一 Anders Hejlsberg 指出，`IEnumerable<T>` 继承自 `IEnumerable` 是因为它可以这样做。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


他的论点大致如下：你可以想象，如果实现 `IList<T>` 的容器也实现了 `IList`，那将会很不错。如果 `IList<T>` 继承自 `IList`，那么容器作者将被迫实现 `Add` 方法的两个版本：`Add<T>` 和 `Add`。如果最终用户能够调用非泛型的 `Add`，那么通过 `IList<T>` 获得的类型安全性的全部好处都将丧失，因为 `Add` 的存在本身就为容器实现带来了运行时强制转换异常的风险。因此，让 `IList<T>` 继承自 `IList` 是一个坏主意。另一方面，`IEnumerable<T>` 和 `IEnumerator<T>` 与其他泛型接口的不同之处在于，类型 `T` 仅用于返回值位置。因此，在实现两者时不会丢失类型安全性。

这就是为什么可以说 `IEnumerable<T>` 可以继承自 `IEnumerable`，并且 `IEnumerator<T>` 可以继承自 `IEnumerator` 的理由基础，因为它们确实可以。微软 Framework 库的一位开发人员指出，`IEnumerable<T>` 和 `IEnumerator<T>` 之所以这样实现，是为了解决泛型缺乏协变性的问题。是的，这确实令人头晕目眩。

编写一个实现 `IEnumerable<T>` 的类型需要一点技巧，因为必须使用显式接口实现来实现 `IEnumerable` 方法。此外，为了避免编译器混淆，可能需要使用其命名空间完全限定 `IEnumerable`，如下例所示：

```csharp
using System;
using System.Collections.Generic;

public class MyContainer<T> : IEnumerable<T>
{
    public void Add( T item ) {
        impl.Add( item );
    }

    public void Add<R>( MyContainer<R> otherContainer, Converter<R, T> converter ) {
        foreach( R item in otherContainer ) {
            impl.Add( converter(item) );
        }
    }

    public IEnumerator<T> GetEnumerator() {
        foreach( T item in impl ) {
            yield return item;
        }
    }

    System.Collections.IEnumerator
        System.Collections.IEnumerable.GetEnumerator() {
        return GetEnumerator();
    }

    private List<T> impl = new List<T>();
}
```

第 9 章涵盖了 `IEnumerator<T>` 和 `IEnumerable<T>` 提供的功能，以及如何使用 C# 迭代器轻松实现它们。

**305**

**精选问题与解决方案**

在本节中，我想举例说明如何创建泛型类型，这些示例展示了在创建泛型代码时的一些有用技巧。我向你保证，学习如何有效使用泛型的道路会不时地充满许多惊喜，因为有时你必须以一种不自然或复杂的方式来实现概念上非常自然的事情。

■**注意** 如果你正从 C++ 模板的概念过渡到泛型，当你发现泛型的动态特性所带来的约束时，你们中的许多人无疑会感受到那种不自然的感觉。

**泛型类型中的转换和运算符**

在泛型中，从一种类型转换为另一种类型，或者对参数化类型应用运算符，可能会很棘手。为了说明这一点，让我们开发一个表示复数的泛型 `Complex` 结构。假设出于某种原因，你希望能够指定内部使用什么值类型来表示复数的实部和虚部。这个例子有点牵强，因为通常你会使用诸如 `System.Double` 之类的东西来表示虚数的分量。然而，为了举例，让我们想象你可能希望使用 `System.Int64` 来表示这些分量。在整个讨论中，为了减少杂乱并专注于泛型相关的问题，我将忽略泛型 `Complex` 结构应该实现的所有规范构造。

你可以像下面这样开始定义 `Complex` 数：

```csharp
using System;

public struct Complex<T>
    where T: struct
{
    public Complex( T real, T imaginary ) {
        this.real = real;
        this.imaginary = imaginary;
    }

    public T Real {
        get { return real; }
        set { real = value; }
    }

    public T Img {
        get { return imaginary; }
        set { imaginary = value; }
    }

    private T real;
    private T imaginary;
}

public class EntryPoint
{
    static void Main() {
        Complex<Int64> c =
            new Complex<Int64>( 4, 5 );
    }
}
```

这是一个好的开始，但现在让我们让这个值类型更有用一些。拥有一个 `Magnitude` 属性会很有帮助，该属性返回两个分量相乘后的平方根。让我们尝试创建这样一个属性：

```csharp
using System;

public struct Complex<T>
    where T: struct
{
    public Complex( T real, T imaginary ) {
        this.real = real;
        this.imaginary = imaginary;
    }

    public T Real {
        get { return real; }
        set { real = value; }
    }

    public T Img {
        get { return imaginary; }
        set { imaginary = value; }
    }

    public T Magnitude {
        get {
            // 无法编译！！！
            return Math.Sqrt( real * real +
                              imaginary * imaginary );
        }
    }

    private T real;
    private T imaginary;
}

public class EntryPoint
{
    static void Main() {
        Complex<Int64> c =
            new Complex<Int64>( 3, 4 );
        Console.WriteLine( "Magnitude is {0}",
            c.Magnitude );
    }
}
```

如果你尝试编译此代码，可能会惊讶地看到以下编译器错误：
`error CS0019: Operator '*' cannot be applied to operands of type 'T' and 'T'`

这是泛型代码中使用运算符时出现问题的完美示例。编译问题的根源在于，你必须以泛型方式编译泛型代码，以适应运行时形成的构造类型可能由不支持该运算符的值类型构成的情况。在这种情况下，编译器不可能知道未来某个时刻在构造类型中为 `T` 指定的类型是否支持乘法运算符。你该怎么办？一种常见的技术是将操作从 `Complex<T>` 定义本身外部化，然后要求 `Complex<T>` 的用户提供该操作。委托是实现这一点的完美工具。让我们看一个这样做的 `Complex<T>` 示例：

```csharp
using System;

public struct Complex<T>
    where T: struct, IConvertible
{
    // 用于执行乘法的委托。
    public delegate T BinaryOp( T val1, T val2 );

    public Complex( T real, T imaginary,
                    BinaryOp mult,
                    BinaryOp add,
                    Converter<double, T> convToT ) {
        this.real = real;
        this.imaginary = imaginary;
        this.mult = mult;
        this.add = add;
        this.convToT = convToT;
    }

    public T Real {
        get { return real; }
        set { real = value; }
    }

    public T Img {
        get { return imaginary; }
        set { imaginary = value; }
    }

    public T Magnitude {
        get {
            double magnitude =
                Math.Sqrt( Convert.ToDouble(add(mult(real, real),
                                                mult(imaginary, imaginary))) );
            return convToT( magnitude );
        }
    }

    private T real;
    private T imaginary;
    private BinaryOp mult;
    private BinaryOp add;
    private Converter<double, T> convToT;
}

public class EntryPoint
{
    static void Main() {
        Complex<Int64> c =
            new Complex<Int64>(
                3, 4,
                EntryPoint.MultiplyInt64,
                EntryPoint.AddInt64,
                EntryPoint.DoubleToInt64 );
        Console.WriteLine( "Magnitude is {0}",
            c.Magnitude );
    }

    static Int64 MultiplyInt64( Int64 val1, Int64 val2 ) {
        return val1 * val2;
    }

    static Int64 AddInt64( Int64 val1, Int64 val2 ) {
        return val1 + val2;
    }

    static Int64 DoubleToInt64( double d ) {
        return Convert.ToInt64( d );
    }
}
```



你看着这段代码，可能在想：明明只是想求一个复数的模，为什么复杂度会变得这么高？正如前面提到的，你必须提供一个委托来处理泛型类型外部的乘法运算。因此，我定义了 `Complex<T>.Multiply` 委托。在构造时，`Complex<T>` 构造函数必须传入第三个参数，该参数引用一个方法，供乘法委托调用。在本例中，`EntryPoint.MultiplyInt64` 负责处理乘法。因此，当 `Magnitude` 属性需要计算各分量的乘积时，它必须使用委托，而不是乘法运算符。当然，当委托被调用时，它最终还是会归结为对乘法运算符的调用。然而，运算符的应用现在实际上被转移到了泛型类型 `Complex<T>` 的外部。

毫无疑问，你已经注意到了属性访问器中额外的复杂性。首先，`Math.Sqrt` 接受 `System.Double` 类型的参数。这就解释了为什么要调用 `Convert.ToDouble` 方法。并且，为了确保一切顺利，我为 `T` 添加了一个约束，要求提供的类型支持 `IConvertible`。但这还没完。`Math.Sqrt` 返回一个 `System.Double`，你必须将该值类型转换回类型 `T`。为此，你不能依赖 `System.Convert` 类，因为在编译时你不知道要转换的目标类型。于是，你又一次不得不将操作外部化，这次是转换操作。这正是框架定义 `Converter<TInput, TOuput>` 委托的原因之一。在本例中，`Complex<T>` 需要一个 `Converter<double, T>` 转换委托。在构造时，你必须传入一个方法供此委托调用，在本例中是 `EntryPoint.DoubleToInt64`。经过所有这些步骤后，`Complex<T>.Magnitude` 属性才能按预期工作，但这无疑增加了额外的工作量。

8733c11CMP3.qrk 10/4/07 10:42 PM 第 309 页

第 11 章 ■ 泛型

**309**

■**注意** 如前例所示，使用 `Complex<T>` 的复杂性可以通过 lambda 表达式大大降低，lambda 表达式将在第 15 章全面介绍。通过使用 lambda 表达式，你可以完全避免像示例中那样定义 `MultiplyInt64`、`AddInt64` 和 `DoubleToInt64` 等操作方法。

假设你希望 `Complex<T>` 的实例能够用作 `SortedList<TKey, TValue>` 泛型类型中的键值。为此，`Complex<T>` 需要实现 `IComparable<T>`。让我们看看需要做些什么来实现这一点：

```csharp
using System;

public struct Complex<T> : IComparable<Complex<T> > where T: struct, IConvertible**, IComparable**
{
    // 用于乘法的委托。
    public delegate T BinaryOp( T val1, T val2 );

    public Complex( T real, T imaginary,
                    BinaryOp mult,
                    BinaryOp add,
                    Converter<double, T> convToT ) {
        this.real = real;
        this.imaginary = imaginary;
        this.mult = mult;
        this.add = add;
        this.convToT = convToT;
    }

    public T Real {
        get { return real; }
        set { real = value; }
    }

    public T Img {
        get { return imaginary; }
        set { imaginary = value; }
    }

    public T Magnitude {
        get {
            double magnitude =
                Math.Sqrt( Convert.ToDouble(add(mult(real, real),
                                                mult(imaginary, imaginary))) );
            return convToT( magnitude );
        }
    }

    **public int CompareTo( Complex<T> other ) {**
        **return Magnitude.CompareTo( other.Magnitude );**
    **}**

    private T real;
    private T imaginary;
    private BinaryOp mult;
    private BinaryOp add;
```

8733c11CMP3.qrk 10/4/07 10:42 PM 第 310 页

**310**

第 11 章 ■ 泛型

```csharp
    private Converter<double, T> convToT;
}

public class EntryPoint
{
    static void Main() {
        Complex<Int64> c =
            new Complex<Int64>(
                3, 4,
                EntryPoint.MultiplyInt64,
                EntryPoint.AddInt64,
                EntryPoint.DoubleToInt64 );
        Console.WriteLine( "Magnitude is {0}",
                           c.Magnitude );
    }

    static Int64 MultiplyInt64( Int64 val1, Int64 val2 ) {
        return val1 * val2;
    }

    static Int64 AddInt64( Int64 val1, Int64 val2 ) {
        return val1 + val2;
    }

    static Int64 DoubleToInt64( double d ) {
        return Convert.ToInt64( d );
    }
}
```

我对 `IComparable<Complex<T>>` 接口的实现认为，如果两个 `Complex<T>` 类型的模相等，则它们等价。因此，比较所需的大部分工作已经完成。然而，同样地，我无法依赖 C# 语言的不等运算符，而需要使用一种不依赖运算符的机制。在本例中，我使用了 `CompareTo` 方法。当然，这要求我对类型 `T` 施加另一个约束：它必须支持非泛型的 `IComparable` 接口。

有一点值得注意：之前对非泛型 `IComparable` 接口的约束使得 `Complex<T>` 难以包含泛型结构体，因为泛型结构体可能实现的是 `IComparable<T>` 而非 `IComparable`。事实上，根据当前的定义，无法定义 `Complex<Complex<int>>` 这样的类型。如果 `Complex<T>` 能够由实现了 `IComparable<T>` 或 `IComparable`（甚至两者都实现）的类型构造，那就更好了。让我们看看如何实现这一点：

```csharp
using System;
**using System.Collections.Generic;**

public struct Complex<T> : IComparable<Complex<T> > **where T: struct**
{
    // 用于乘法的委托。
    public delegate T BinaryOp( T val1, T val2 );

    public Complex( T real, T imaginary,
                    BinaryOp mult,
                    BinaryOp add,
                    Converter<double, T> convToT ) {
        this.real = real;
        this.imaginary = imaginary;
```

8733c11CMP3.qrk 10/4/07 10:42 PM 第 311 页

第 11 章 ■ 泛型

**311**

```csharp
        this.mult = mult;
        this.add = add;
        this.convToT = convToT;
    }

    public T Real {
        get { return real; }
        set { real = value; }
    }

    public T Img {
        get { return imaginary; }
        set { imaginary = value; }
    }

    public T Magnitude {
        get {
            double magnitude =
                Math.Sqrt( Convert.ToDouble(add(mult(real, real),
                                                mult(imaginary, imaginary))) );
            return convToT( magnitude );
        }
    }

    public int CompareTo( Complex<T> other ) {
        **return Comparer<T>.Default.Compare( this.Magnitude, other.Magnitude );**
    }

    private T real;
    private T imaginary;
    private BinaryOp mult;
    private BinaryOp add;
    private Converter<double, T> convToT;
}

public class EntryPoint
{
    static void Main() {
        Complex<Int64> c =
            new Complex<Int64>(
                3, 4,
                EntryPoint.MultiplyInt64,
                EntryPoint.AddInt64,
                EntryPoint.DoubleToInt64 );
        Console.WriteLine( "Magnitude is {0}",
                           c.Magnitude );
    }

    **static void DummyMethod( Complex<Complex<int> > c ) {**
    **}**

    static Int64 AddInt64( Int64 val1, Int64 val2 ) {
        return val1 + val2;
    }
```

8733c11CMP3.qrk 10/4/07 10:42 PM 第 312 页

**312**

第 11 章 ■ 泛型

```csharp
    static Int64 MultiplyInt64( Int64 val1, Int64 val2 ) {
        return val1 * val2;
    }

    static Int64 DoubleToInt64( double d ) {
        return Convert.ToInt64( d );
    }
}
```

在这个例子中，我不得不移除对 `T` 要求实现 `IComparable` 接口的约束。取而代之的是，`CompareTo` 方法依赖于 `System.Collections.Generic` 命名空间中定义的默认泛型比较器。

■**注意** 泛型比较器类 `Comparer<T>` 在比较两个实例时，引入了一个额外的间接层（以类的形式）。实际上，它将实例的可比较性外部化了。如果你需要自定义的 `IComparer` 实现，应该从 `Comparer<T>` 派生。

此外，我还不得不移除对 `T` 的 `IConvertible` 约束，以便 `DummyMethod` 能够编译。这是因为 `Complex<T>` 没有实现 `IConvertible`，当 `T` 被替换为 `Complex<T>`（从而形成 `Complex<Complex<T>>`）时，结果就是 `T` 没有实现 `IConvertible`。

■**注意** 在创建泛型类型时，尽量不要对包含的类型施加过多约束，以免限制过死。例如，不要强制所有包含的类型都实现 `IConvertible`。很多时候，你可以通过使用辅助对象配合委托来将此类约束外部化。



请暂时思考一下移除这个约束的情况。在 Magnitude 属性中，你依赖了 `Convert.ToDouble` 方法。然而，由于你移除了约束，就存在出现运行时异常的可能性——例如，当 `T` 所表示的类型没有实现 `IConvertible` 时。由于泛型旨在提供更好的类型安全并帮助你避免运行时异常，因此一定有更好的方法。事实上，确实存在，你可以通过给 `Complex<T>` 再提供一个转换器来做得更好，这个转换器以构造函数中的 `Convert<T, double>` 委托的形式存在，如下所示：

```csharp
using System;

using System.Collections.Generic;

public struct Complex<T> : IComparable<Complex<T> > where T: struct
{

    // 用于乘法的委托。
    public delegate T BinaryOp( T val1, T val2 );

    public Complex( T real, T imaginary,
                    BinaryOp mult,
                    BinaryOp add,
                    **Converter<T, double> convToDouble,**
                    Converter<double, T> convToT ) {
        this.real = real;
        this.imaginary = imaginary;
        this.mult = mult;
        this.add = add;
        **this.convToDouble = convToDouble;**
        this.convToT = convToT;
    }

    public T Real {
        get { return real; }
        set { real = value; }
    }

    public T Img {
        get { return imaginary; }
        set { imaginary = value; }
    }

    public T Magnitude {
        get {
            double magnitude =
                **Math.Sqrt( convToDouble(add(mult(real, real),**
                **mult(imaginary, imaginary))) );**
            return convToT( magnitude );
        }
    }

    public int CompareTo( Complex<T> other ) {
        return Comparer<T>.Default.Compare( this.Magnitude, other.Magnitude );
    }

    private T real;
    private T imaginary;
    private BinaryOp mult;
    private BinaryOp add;
    **private Converter<T, double> convToDouble;**
    private Converter<double, T> convToT;
}

public class EntryPoint
{
    static void Main() {
        Complex<Int64> c =
            new Complex<Int64>(
                3, 4,
                EntryPoint.MultiplyInt64,
                EntryPoint.AddInt64,
                **EntryPoint.Int64ToDouble,**
                EntryPoint.DoubleToInt64 );
        Console.WriteLine( "Magnitude is {0}",
            c.Magnitude );
    }

    static void DummyMethod( Complex<Complex<int> > c ) {
    }

    static Int64 MultiplyInt64( Int64 val1, Int64 val2 ) {
        return val1 * val2;
    }

    static Int64 AddInt64( Int64 val1, Int64 val2 ) {
        return val1 + val2;
    }

    static Int64 DoubleToInt64( double d ) {
        return Convert.ToInt64( d );
    }

    **static double Int64ToDouble( Int64 i ) {**
        **return Convert.ToDouble( i );**
    **}**
}
```

现在，`Complex<T>` 类型可以包含任何类型的结构体，无论它是否是泛型。但是，你必须为其提供必要的手段，使其能够与 `double` 类型进行相互转换，以及能够对组成类型进行乘法和加法运算。这个 `Complex<T>` 结构体绝非要作为复数表示的参考。相反，它是一个有点牵强的例子，旨在说明为了创建有效的泛型类型，你必须处理的许多问题。

在处理基类库中存在的泛型容器时，你将看到其中一些技术在实际中的应用。

**动态创建构造类型**

鉴于 CLR 的动态特性以及你可以在运行时实际生成类和代码的事实，很自然地会考虑在运行时从泛型构造封闭类型的可能性。到目前为止，本书中的所有示例都涉及在编译时创建封闭类型。

此功能源于元数据规范为适应泛型而进行的自然扩展。`System.Type` 类型是你在 CLR 中动态处理类型时的功能基石，并且它自然也被扩展以处理泛型。`System.Type` 上的一些新方法从名称上就一目了然，包括 `GetGenericArguments`、`GetGenericParameterConstraints` 和 `GetGenericTypeDefinition`。当你已经拥有一个表示封闭类型的 `System.Type` 实例时，这些方法会很有帮助。

然而，让事情变得有趣的方法是 `MakeGenericType`，它允许你传递一个 `System.Type` 对象数组，这些对象表示要用于结果构造类型的参数列表中的类型。

那些有 C++ 模板背景的人可能时不时会对泛型感到沮丧，因为它们缺乏模板的静态编译时能力。但是，我认为你最终会同意，泛型的动态能力弥补了这一点。想象一下，能够在运行时从泛型创建封闭类型是多么方便。例如，为某种基于 XML 的语言创建一个解析引擎，该引擎可以从泛型定义新类型，这简直是小菜一碟。

让我们看一个如何使用 `MakeGenericType` 方法的示例：

```csharp
using System;
using System.Collections.Generic;

public class EntryPoint
{
    static void Main() {
        IList<int> intList =
            (IList<int>) CreateClosedType<int>( typeof(List<>) );

        IList<double> doubleList =
            (IList<double>)
                CreateClosedType<double>( typeof(List<>) );

        Console.WriteLine( intList );
        Console.WriteLine( doubleList );
    }

    static object CreateClosedType<T>( Type genericType ) {
        Type[] typeArguments = {
            typeof( T )
        };

        Type closedType =
            genericType.MakeGenericType( typeArguments );

        return Activator.CreateInstance( closedType );
    }
}
```

这段代码的核心在于泛型方法 `CreateClosedType<T>`。所有工作都是通过从可用元数据创建的 `Type` 引用来以通用方式完成的。首先，你需要获取对泛型开放类型 `List<>` 的引用，它作为参数传入。之后，你只需创建一个 `Type` 实例数组传递给 `MakeGenericType`，以获得对封闭类型的引用。一旦该阶段完成，剩下要做的就是调用 `System.Activator` 类的 `CreateInstance` 方法。`System.Activator` 是你必须用来创建仅在运行时已知类型的实例的工具。在这个例子中，我调用了封闭类型的默认构造函数。然而，`Activator` 有 `CreateInstance` 的重载，允许你调用需要参数的构造函数。

■**注意** 我使用了 C# 的 `typeof` 运算符，而不是 `Type.GetType` 方法来获取类型的 `Type` 实例。如果类型在编译时已知，`typeof` 运算符会在那时执行元数据查找，而不是在运行时——因此，它更高效。

当你运行前面的示例时，你会看到封闭类型被输出到控制台，显示它们的完全限定类型名称，从而证明封闭类型最终被正确创建了。

在运行时创建封闭类型的能力是你工具箱中用于创建高度动态系统的又一个强大工具。你不仅可以在代码中声明泛型类型以编写灵活的代码，还可以在运行时从这些泛型定义创建封闭类型。花点时间思考一下你可以用这些技术解决的问题范围，就很容易看出泛型是 C# 和 CLR 的一个极其强大的补充。

**总结**

在本章中，我展示了如何使用 C# 声明和使用泛型，包括泛型类、结构体、接口、方法和委托。我还讨论了泛型约束，这对于编译器创建代码是必要的，这些代码在运行时对为泛型类型参数提供的类型参数施加了某些功能假设。集合类型通过泛型在效率和安全性方面获得了真正可衡量的提升。



.NET 和 C# 对泛型的支持是一项受欢迎的改进。泛型不仅允许你在使用值类型与容器时生成更高效的代码，还赋予了编译器在强制类型安全方面更强大的能力。作为一条准则，你应该始终优先选择编译时类型安全，而非运行时类型安全。你可以在软件部署之前修复编译时错误，但运行时错误通常会在生产环境中导致 `InvalidCastException` 异常被抛出。根据具体情况，这种运行时错误可能会给最终用户造成巨大损失，同时也会让你作为开发者感到非常难堪。因此，请始终赋予编译器尽可能多的能力来强制类型安全，让它能够发挥其最大的作用——成为你的得力助手。

下一章将探讨 C# 和 .NET 运行时中的线程处理话题。与线程处理相伴而来的，是始终至关重要的同步问题。

8733c12CMP5.qrk 10/16/07 6:34 PM Page 317

**2**

第 12 章

C# 中的线程处理

**仅**仅提及多线程，就足以让一些程序员心生恐惧。而对另一些人来说，这反而会激发他们迎接挑战的热情。无论你对这个话题作何反应，多线程领域都布满了雷区。除非你表现出应有的严谨，否则一个线程错误就可能突然冒出来咬你一口——而且咬在你很难找到的地方。线程错误可能是最难发现的错误之一，因为它们是异步的。线程错误在单处理器机器上已经很难发现，但若增加一个处理器，这些错误就会变得更加难以捉摸。事实上，有些线程错误直到你在多处理器机器上运行应用程序时才会露出狰狞面目，因为只有这样才能实现真正的并发多线程。因此，我始终建议任何开发多线程应用程序的人，都要在多处理器机器上进行测试，并且要经常测试。否则，你就有可能将潜伏着线程错误的产品交付出去。

我对此记忆犹新，仿佛就在昨天：在我之前任职的一家公司，我们即将把金盘母版交付给制造商，并制作数十万张磁盘，这时终于有人碰巧在实验室的多处理器机器上测试了该应用程序。不用说，整个团队都从中吸取了深刻的教训，一个棘手的错误在发布之前被及时修复了。

**C# 和 .NET 中的线程处理**

尽管多年来线程处理环境带来了诸多挑战和障碍，并且未来也将如此，但 CLR 和 .NET 基类库减轻了其中许多风险，并提供了一个清晰的模型供我们在此基础上构建。然而，创建高质量线程化代码的最大挑战仍然是同步问题。.NET Framework 使得创建新线程或利用系统管理的线程池比以往任何时候都更加容易，并且提供了直观的对象来帮助你同步这些线程。不过，确保正确使用这些对象仍然是你的责任。

托管线程是虚拟线程，从某种意义上说，它们与操作系统线程并非一一对应。

托管线程实际上确实是并发运行的，但如果你认为当前运行特定托管线程代码的操作系统线程只会运行该线程的托管代码，那就错了。事实上，在 CLR 的当前实现中，一个操作系统线程可以在多个应用程序域中为多个托管线程运行托管代码。归根结底，不要对操作系统线程和托管线程之间的关联性做任何假设。如果你通过 P/Invoke 层深入操作系统线程以直接调用 Win32 函数，请务必确保仅将该信息用于调试目的，并且绝对不要基于它编写任何程序逻辑。否则，你最终得到的东西可能会在另一个 CLR 实现上运行时立即崩溃。



如果认为多线程编程仅仅是创建额外的线程来执行耗时任务，那就大错特错了。诚然，这是其中的一部分。当你创建桌面应用程序时，肯定希望使用线程技术来确保在长时间计算操作期间用户界面保持响应，因为我们都知道，当桌面应用程序失去响应时，不耐烦的用户会怎么做：他们会强行关闭程序！但重要的是要认识到，线程编程的复杂性远不止创建额外线程来运行一些随机代码那么简单。在 C# 环境中，这项任务实际上相当简单，让我们来看看它到底有多简单。

**启动线程**

正如我所说，创建线程非常简单。请看下面的示例来理解我的意思：

```csharp
using System;
using System.Threading;

public class EntryPoint
{
    private static void ThreadFunc() {
        Console.WriteLine( "Hello from new thread {0}!", Thread.CurrentThread.GetHashCode() );
    }

    static void Main() {
        // 创建新线程。
        Thread newThread =
            new Thread( new ThreadStart(EntryPoint.ThreadFunc) );

        Console.WriteLine( "Main Thread is {0}",
            Thread.CurrentThread.GetHashCode() );
        Console.WriteLine( "Starting new thread..." );

        // 启动新线程。
        newThread.Start();

        // 等待新线程结束。
        newThread.Join();

        Console.WriteLine( "New thread has finished" );
    }
}
```

你只需创建一个新的 `System.Thread` 对象，并将 `ThreadStart` 委托的实例作为参数传递给构造函数。`ThreadStart` 委托引用一个不接受参数且不返回参数的方法。在上面的示例中，我选择使用静态方法 `ThreadFunc` 作为新线程的执行起点。我也可以选择任何其他对创建线程的代码可见的方法，只要该方法既不接受参数也不返回参数即可。请注意，代码还输出了线程的哈希码，以演示如何在托管世界中标识线程。在非托管的 C++ 世界中，你会使用通过 Win32 API 获取的线程 ID。而在托管世界中，则使用 `GetHashCode` 返回的值。只要该线程处于活动状态，就能保证不会与同一进程中任何应用程序域内的其他线程发生冲突。线程哈希码在整个系统中并不是全局唯一的。此外，你还可以看到如何通过访问静态属性 `Thread.CurrentThread` 来获取对当前线程的引用。最后，请注意对 `newThread` 对象上 `Join` 方法的调用。

在原生 Win32 代码中，通常通过等待线程句柄来等待线程结束。当线程运行结束时，操作系统会触发其句柄信号，等待随即完成。`Thread.Join` 方法封装了这一功能。在此例中，代码会无限期等待线程结束。`Thread.Join` 还提供了几个重载，允许你指定等待的超时时间。

在托管环境中，`System.Thread` 类很好地封装了所有可能在线程上执行的操作。如果你有某种状态数据需要传递给新线程，以便它在启动执行时能够使用这些数据，你可以简单地创建一个辅助对象，并将 `ThreadStart` 委托初始化为指向该对象上的一个实例方法。通过引入一个类作为间接层，你又解决了一个问题。

假设你有一个系统，其中填充了多个任务队列，然后在某个时刻，你想创建一个新线程来处理传入的特定队列中的项目。以下代码演示了实现这一目标的一种方法：

```csharp
using System;
using System.Threading;
using System.Collections;
```



public class QueueProcessor
{
    public QueueProcessor( Queue theQueue ) {
        this.theQueue = theQueue;
        theThread = new Thread( new ThreadStart(this.ThreadFunc) );
    }

    private Queue theQueue;
    private Thread theThread;

    public Thread TheThread {
        get {
            return theThread;
        }
    }

    public void BeginProcessData() {
        theThread.Start();
    }

    public void EndProcessData() {
        theThread.Join();
    }

    private void ThreadFunc() {
        // ... 在此处清空 theQueue。
    }
}

public class EntryPoint
{
    static void Main() {
        Queue queue1 = new Queue();
        Queue queue2 = new Queue();
        // ... 用数据填充队列的操作。

        // 在单独的线程中处理每个队列。
        QueueProcessor proc1 = new QueueProcessor( queue1 );
        8733c12CMP5.qrk 10/16/07 6:34 PM 第 320 页

        **320**

        第 12 章 ■ C# 中的线程处理

        proc1.BeginProcessData();
        QueueProcessor proc2 = new QueueProcessor( queue2 );
        proc2.BeginProcessData();

        // ... 在此期间执行一些其他工作。

        // 等待工作完成。
        proc1.EndProcessData();
        proc2.EndProcessData();
    }
}

如果在新线程开始工作后有人访问这些队列，这里存在一些潜在的同步问题。但我会将同步问题留到本章后面再讨论。

这个解决方案很简洁，并且也大致遵循了 .NET Framework 中异步处理的典型模式。增加这一层间接性的类是 `QueueProcessor` 类。它干净地封装了工作线程，并公开了一个轻量级的接口来完成工作。在此示例中，主线程通过调用 `EndProcessData` 来等待工作完成。该方法仅对封装的线程调用 `Join`。然而，如果你需要某种关于工作完成状态的信息，`EndProcessData` 方法本可以将其返回给你。

当你创建一个单独的线程时，它和任何其他线程一样，都受系统线程调度器规则的约束。然而，有时你需要创建一些线程，当调度算法决定接下来执行哪个线程时，这些线程的权重会稍高或稍低。

你可以通过 `Thread.Priority` 属性来控制托管线程的优先级。你可以在线程执行期间根据需要调整此值。实际上，你很少需要调整此值。所有线程的初始优先级都是 `ThreadPriority` 枚举中的 `Normal`。

**IOU 模式与异步方法调用**

在标题为“异步方法调用”的部分（我将在其中讨论异步 I/O 和线程池），你会看到 `BeginProcessData/EndProcessData` 是 .NET Framework 中广泛使用的一种异步处理通用模式。.NET Framework 中异步编程的 `BeginMethod/EndMethod` 模式类似于 Allan Vermeulen 在其文章“一种异步设计模式”（*Dr. Dobb's Journal*，1996 年 6 月）中描述的 IOU 模式。在该模式中，调用一个函数来启动异步操作，作为回报，调用者会得到一个“我欠你”（IOU）对象。之后，调用者可以使用该对象来检索异步操作的结果。这种模式的美妙之处在于，它将希望完成异步工作的调用者与实际完成工作的机制完全解耦。这种模式在 .NET Framework 中被广泛使用，我建议你在异步方法调用中也采用它，因为它会给你的客户端带来熟悉的外观和感觉。

**线程的状态**

托管线程的状态由运行时明确定义。尽管状态转换有时可能看起来令人困惑，但它们并不比操作系统线程的状态转换更令人困惑。在托管世界中还有其他需要考虑的因素，因此允许的状态和状态转换自然更加复杂。图 12-1 显示了托管线程的状态图。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 321 页

第 12 章 ■ C# 中的线程处理

**321**

**图 12-1.** *托管线程的状态图*

8733c12CMP5.qrk 10/16/07 6:34 PM 第 322 页

**322**

第 12 章 ■ C# 中的线程处理

状态图中的状态基于 CLR 为托管线程定义的状态，如 `ThreadState` 枚举中所定义。每个托管线程的生命周期都始于 `Unstarted` 状态。一旦你在新线程上调用 `Start`，它就进入 `Running` 状态。进入托管运行时的操作系统线程会立即从 `Running` 状态开始，从而绕过 `Unstarted` 状态。请注意，无法回到 `Unstarted` 状态。状态图中的主导状态是 `Running` 状态。这是线程正常执行代码时的状态，包括任何异常处理和任何 `finally` 块的执行。如果在线程创建期间通过 `ThreadStart` 委托实例传入的主线程方法正常结束，那么线程将进入 `Finished` 状态，如图 12-1 所示。一旦进入此状态，线程就完全死亡，永远不会再唤醒。如果你的进程中所有前台线程都进入 `Finished` 状态，进程将正常退出。

前面提到的三种状态涵盖了托管线程状态转换的基础知识，假设你有一个只执行一些代码然后退出的线程。一旦你开始在执行路径中添加同步结构，或者希望控制线程的状态（无论是从另一个线程还是当前线程），事情就变得复杂了。

例如，假设你正在为新线程编写代码，并希望让它休眠一段时间。你会调用 `Thread.Sleep` 并为其提供一个超时时间，例如休眠多少毫秒。这与让操作系统线程休眠的方式类似。当你调用 `Sleep` 时，线程进入 `WaitSleepJoin` 状态，其执行会在超时期间内被挂起。一旦休眠结束，线程重新进入 `Running` 状态。

同步操作也可以将线程置于 `WaitSleepJoin` 状态。正如该状态的名称可能暗示的那样，在另一个线程上调用 `Thread.Join` 以等待其完成，会使调用线程进入 `WaitSleepJoin` 状态。调用 `Monitor.Wait` 也会进入 `WaitSleepJoin` 状态。现在你知道了最初命名该状态的三个因素。你可以对线程使用其他同步方法，我将在本章后面的“在线程之间同步工作”部分介绍这些方法。和之前一样，一旦线程的等待要求得到满足，它就会重新进入 `Running` 状态并继续正常执行。

需要注意的是，每当线程处于 `WaitSleepJoin` 状态时，当另一个线程在等待的线程上调用 `Thread.Interrupt` 时，它可能会被强制推回 `Running` 状态。Win32 程序员会认识到这种行为类似于操作系统中的可报警等待状态。请注意，当一个线程对另一个线程调用 `Thread.Interrupt` 时，被中断的线程会收到一个抛出的 `ThreadInterruptedException`。因此，即使被中断的线程重新进入 `Running` 状态，它也不会在那里停留太久，除非有适当的异常处理框架就位。否则，一旦异常未经处理地冒泡到线程堆栈的顶部，线程很快就会进入 `Finished` 状态。

线程状态可以从 `WaitSleepJoin` 状态转换出来的另一种方式是，当另一个线程对当前线程调用 `Thread.Abort` 时。从技术上讲，一个线程可以对自己调用 `Abort`。然而，我认为这是一种罕见的执行流程，并且没有在图 12-1 中显示。一旦调用了 `Thread.Abort`，线程就会进入 `AbortRequested` 状态。这个状态实际上是 `Running` 状态的一种形式，因为线程会被抛出一个 `ThreadAbortException` 并且必须处理该异常。



然而，正如我稍后将解释的，托管线程会以特殊方式处理此异常，因此下一个状态将是最终的 **已中止** 状态，除非调用 `Thread.Abort` 的线程设法在此之前调用 `Thread.ResetAbort`。顺便提一下，没有任何机制能阻止正在被中止的线程调用 `ResetAbort`。但是，你必须避免这样做，因为它可能导致不良行为。例如，如果一个前台线程因为不断重置中止而永远无法被中止，那么进程将永远不会退出。

■**注意** 从 .NET 2.0 开始，宿主能够在应用程序域关闭期间，通过使用所谓的“粗暴线程中止”来强制终止线程。在这种情况下，线程无法通过使用 `Thread.ResetAbort` 来维持自身存活。

8733c12CMP5.qrk 10/16/07 6:34 PM Page 323

第 1 2 章 ■ C # 中 的 线 程

**323**

最后，一个正在运行的线程在调用 `Thread.Suspend` 自身，或者另一个线程对其调用 `Suspend` 后，会进入 **挂起请求** 状态。此后不久，线程会自动进入 **已挂起** 状态。一旦线程进入 **挂起请求** 状态，就无法阻止它最终进入 **已挂起** 状态。稍后，在“暂停线程和唤醒睡眠线程”一节中，我将讨论为什么在线程被挂起时需要这个中间状态。但现在，重要的是要认识到 **挂起请求** 状态在某种意义上是一种运行状态，因为它仍在执行托管代码。

以上就是关于托管线程状态转换的宏观概述。在本章剩余部分阅读与线程状态相关的话题时，请务必参考图 12-1。

**终止线程**

当你调用 `Thread.Abort` 时，目标线程最终会收到一个 `ThreadAbortException`。因此，为了优雅地处理这种情况，如果在线程被中止时需要执行任何特定操作，你必须处理 `ThreadAbortException`。还有一个 `Abort` 的重载版本，它接受一个任意对象引用，该引用随后会被封装在后续的 `ThreadAbortException` 中。这允许中止线程的代码向 `ThreadAbortException` 处理程序传递某种上下文信息，例如调用 `Abort` 的原因。

CLR 不会传递 `ThreadAbortException`，除非线程在托管上下文中运行。如果你的线程通过 P/Invoke 层调用了一个本机函数，并且该函数需要很长时间才能完成，那么对该线程的线程中止将被挂起，直到执行返回到托管空间。

■**注意** 在 .NET 2.0 及更高版本中，如果 `finally` 块正在执行，`ThreadAbortException` 的传递将被挂起，直到执行离开 `finally` 块。在 .NET 1.x 中，无论如何都会传递中止异常。

对线程调用 `Abort` 并不会强制终止线程，因此如果你需要等待线程真正执行完毕，你必须对该线程调用 `Join`，以等待 `ThreadAbortException` 异常处理程序中的所有代码执行完毕。在这种等待期间，明智的做法是设置超时时间，这样你就不会因为等待线程完成自身清理而永远卡住。尽管异常处理程序中的代码应遵循其他异常处理程序的编码规范，但处理程序仍有可能需要很长时间，甚至，天哪，永远无法完成其工作。让我们来看一个 `ThreadAbortException` 处理程序，看看它是如何工作的：

```csharp
using System;
using System.Threading;

public class EntryPoint
{
    private static void ThreadFunc() {
        ulong counter = 0;
        while( true ) {
            try {
                Console.WriteLine( "{0}", counter++ );
            }
            catch( ThreadAbortException ) {
                // 尝试吞掉异常并继续执行。
                Console.WriteLine( "Abort!" );
8733c12CMP5.qrk 10/16/07 6:34 PM Page 324

**324**

C H A P T E R 1 2 ■ T H R E A D I N G I N C #
            }
        }
    }

    static void Main() {
        Thread newThread =
            new Thread( new ThreadStart(EntryPoint.ThreadFunc) );
        newThread.Start();
        Thread.Sleep( 2000 );
        // 中止线程。
        newThread.Abort();
        // 等待线程结束。
        newThread.Join();
    }
}
```

粗略一看代码，似乎对 `newThread` 实例调用 `Join` 会永远阻塞。然而，事实并非如此。看起来，由于 `ThreadAbortException` 在线程函数的循环内被处理，无论主线程尝试中止该线程多少次，异常都会被吞掉，循环会继续执行。但事实证明，通过 `Thread.Abort` 方法抛出的 `ThreadAbortException` 是特殊的。

当你的线程处理完中止异常后，运行时会在你的异常处理程序末尾隐式地重新抛出它。这与你自行重新抛出异常的效果相同。因此，任何外部的异常处理程序或 `finally` 块仍会正常执行。在示例中，对 `Join` 的调用不会像最初预期的那样永远等待。

有一种方法可以阻止系统重新抛出 `ThreadAbortException`，即调用 `Thread.ResetAbort` 静态方法。然而，一般的建议是，只从调用 `Abort` 的线程中调用 `ResetAbort`。如果你想从被中止线程的中止处理程序内部实现这一点，就需要某种棘手的线程间通信技术。如果你发现自己正试图实现这样一种技术来中止线程中止，那么也许是时候重新评估系统的设计了。换句话说，糟糕的设计警报！

尽管运行时提供了一种更简洁的线程中止机制，使得你可以在线程中止时通知相关方，但你仍然需要正确地实现 `ThreadAbortException` 处理程序。

■**注意** `ThreadAbortException` 实例可以被异步地抛入任意托管线程，这一事实使得创建健壮的异常安全代码变得棘手。请务必阅读第 7 章中的“约束执行区域”部分。

**暂停线程和唤醒睡眠线程**

与本机线程类似，也存在一些机制，用于让线程在定义的时间段内休眠，或者实际暂停执行，直到被显式释放。如果线程只想在指定的时间内暂停自身，它可以调用静态方法 `Thread.Sleep`。`Sleep` 方法的唯一参数是线程应休眠的毫秒数。调用时，此方法会使线程放弃其剩余的处理器时间片并进入休眠状态。时间到期后，线程可能会再次被考虑进行调度。当然，你传递给 `Sleep` 的时间持续时间是相当准确的，但并不精确。这是因为，在持续时间结束时，线程不会立即获得处理器时间。在它之前，队列中可能还有其他优先级更高的线程。因此，强烈不建议使用 `Sleep` 来同步两个线程之间的执行。

■**警告** 如果你发现自己通过在代码中引入对 `Sleep` 的调用来解决同步问题，那么你根本没有解决问题。你只是在进一步掩盖问题。



甚至有一个特殊值 `Timeout.Infinite`，你可以将其传递给 `Sleep`，使线程永久休眠。你可以通过 `Thread.Interrupt` 实例方法中断线程来唤醒它。`Interrupt` 与 `Abort` 类似，它会唤醒目标线程并抛出一个 `ThreadInterruptedException`。因此，如果你的线程函数没有准备好处理该异常，它将会一直沿着调用堆栈向上传播，直到运行时结束线程的执行。为了安全起见，你应该在 `try` 块中调用 `Sleep`，并捕获 `ThreadInterruptException`。与 `ThreadAbortException` 不同，`ThreadInterruptException` 在异常处理程序结束时不会被运行时自动重新抛出。

■**注意** `Thread.Sleep` 的另一个特殊参数值是 0。如果你传递 0，`Thread.Sleep` 将导致线程放弃其剩余的时间片。然后，当系统线程调度器再次调度到该线程时，它将被允许再次运行。

另一种让线程无限期休眠的方法是通过 `Thread.Suspend` 实例方法。调用 `Suspend` 将挂起线程的执行，直到它被显式恢复。你可以通过调用 `Resume` 实例方法或 `Interrupt` 来恢复线程。但是，使用 `Interrupt` 时，目标线程需要在 `Suspend` 调用周围有一个合适的异常处理程序；否则，线程将退出。从技术上讲，在线程上调用 `Abort` 会恢复线程，但只是为了向它发送一个 `ThreadAbortException` 并导致线程退出。请记住，任何具有足够权限的线程都可以在另一个线程上调用 `Suspend`——甚至当前线程也可以调用 `Suspend`。如果当前线程调用 `Suspend`，它会在该点阻塞，等待下一次 `Resume` 调用。

需要注意的是，当你对一个线程调用 `Suspend` 时，该线程并不会立即被挂起。相反，线程被允许执行到所谓的*安全点*。一旦到达安全点，线程就会被挂起。安全点是托管代码中允许安全进行垃圾回收的位置。例如，如果 CLR 确定是时候执行垃圾回收了，它必须在执行回收期间暂时挂起所有线程。然而，可以想象，如果一个线程正在执行一个访问堆上对象的多指令操作，然后 GC 过来将该对象移动到系统内存中的另一个位置，那么只会发生糟糕的事情。因此，当 GC 为了回收而挂起线程时，它必须等待所有线程都到达一个安全点，此时在堆上移动对象才是安全的。出于这个原因，`Suspend` 调用允许线程在实际挂起之前到达一个安全点。我还想强调，你绝不应该使用 `Suspend` 和 `Resume` 来编排线程同步。当然，系统允许线程继续运行直到到达安全点这一事实，已经足以成为不依赖此机制的理由，而且这也是一种糟糕的设计实践。

**等待线程退出**

在本章前面的示例中，我使用了 `Join` 方法来等待特定线程退出。事实上，这正是它的用途。在非托管的 Win32 应用程序中，你可能习惯于等待线程句柄变为有信号状态以指示线程完成。

`Join` 方法实际上也是同样的机制。该方法的名字暗示了你正在将当前线程的执行路径与你调用 `Join` 的线程的执行路径连接起来，并且在你连接的线程到达之前，你无法继续执行。

自然，你应该避免在当前线程上调用 `Join`。其效果类似于从当前线程调用 `Suspend`。线程会被阻塞，直到被中断。即使线程因调用 `Join` 而阻塞，也可以通过调用 `Interrupt` 或 `Abort` 来唤醒，如上一节所述。

有时，你会想调用 `Join` 来等待另一个线程完成，但又不希望永远等待下去。`Join` 提供了重载，允许你指定愿意等待的时间。这些重载返回一个布尔值，`true` 表示线程实际终止，`false` 表示超时。

**前台线程和后台线程**

当你在 .NET 托管环境中创建一个线程时，它默认作为前台线程存在。这意味着托管执行环境（以及进程）将在线程存活期间保持活动状态。考虑以下代码：

```csharp
using System;
using System.Threading;

public class EntryPoint
{
    private static void ThreadFunc1() {
        Thread.Sleep( 5000 );
        Console.WriteLine( "Exiting extra thread" );
    }

    static void Main() {
        Thread thread1 =
            new Thread( new ThreadStart(EntryPoint.ThreadFunc1) );
        thread1.Start();
        Console.WriteLine( "Exiting main thread" );
    }
}
```

如果你运行这段代码，你会看到 `Main` 在额外线程完成之前退出，正如预期的那样。（C++ 开发者会发现这与他们习惯的行为非常不同，在 C++ 中，一旦应用程序的主例程退出，进程通常会终止。）有时，你可能希望当主线程完成时进程终止，即使后台还有其他线程。你可以通过将额外线程的 `Thread.IsBackground` 属性设置为 `true`，将其转换为后台线程，从而在运行时实现这一点。对于执行诸如监听网络连接端口或其他类似后台任务的线程，你应该考虑这样做。不过，请记住，你始终需要确保你的线程在关闭之前有机会进行适当的清理（如果需要）。当后台线程因进程退出而关闭时，它不会像有人调用 `Interrupt` 或 `Abort` 那样收到任何类型的异常。因此，如果线程以某种未完成的状态持有持久化数据，关闭进程对该持久化数据肯定是不利的。因此，在创建后台线程时，请确保它们的编码方式使其能够在任何时候被粗暴地终止而不会产生任何不利影响。你也可以实现某种机制来通知线程进程即将关闭。创建这样的机制会很麻烦，因为主线程在发出通知后需要等待一段合理的时间，以便额外线程执行其清理工作。在这一点上，将线程重新变回前台线程几乎就变得合理了。

**线程本地存储**

你可以在托管环境中创建线程本地存储。根据你的应用程序，你可能需要一个类的静态字段对于使用该类的每个线程是唯一的。在 C# 中，大多数情况下这都非常容易实现。如果你有一个必须是线程相关的静态字段，只需用 `ThreadStaticAttribute` 属性修饰它即可。一旦你这样做了，该字段将为每个访问它的线程进行初始化。在底层，每个线程都被赋予了自己线程相关的位置来保存值或引用。但是，当使用对象的引用时，请小心你对对象创建的假设。以下代码展示了一个需要避免的陷阱：

```csharp
using System;
using System.Threading;

public class TLSClass
{
    public TLSClass() {
        Console.WriteLine( "Creating TLSClass" );
    }
}

public class TLSFieldClass
{
    [ThreadStatic]
```



public static TLSClass tlsdata = new TLSClass();

}

public class EntryPoint

{

private static void ThreadFunc() {

Console.WriteLine( "线程 {0} 启动...",

Thread.CurrentThread.GetHashCode() );

Console.WriteLine( "当前线程的 tlsdata 为 \"{0}\"", TLSFieldClass.tlsdata );

Console.WriteLine( "线程 {0} 退出",

Thread.CurrentThread.GetHashCode() );

}

static void Main() {

Thread thread1 =

new Thread( new ThreadStart(EntryPoint.ThreadFunc) );

Thread thread2 =

new Thread( new ThreadStart(EntryPoint.ThreadFunc) );

thread1.Start();

thread2.Start();

}

}

8733c12CMP5.qrk 10/16/07 6:34 PM 第 328 页

**328**

第 12 章 ■ C# 中的线程处理

这段代码创建了两个线程，它们都访问 `TLSFieldClass` 中一个线程相关的静态成员。为了说明这个陷阱，我将该线程特定槽的类型设为 `TLSClass`，并在类定义中通过初始化器尝试初始化该槽，该初始化器只是对类的默认构造函数调用了 `new`。现在，看看输出结果有多么令人惊讶：线程 3 启动...

线程 4 启动...

正在创建 TLSClass

当前线程的 tlsdata 为 "TLSClass"

线程 3 退出

当前线程的 tlsdata 为 ""

线程 4 退出

■**警告** 请始终牢记，除非使用特定的同步机制，否则多线程程序中代码的执行顺序永远无法得到保证。此输出结果是在单处理器系统上生成的。如果在多处理器系统上运行相同的应用程序，你很可能会看到输出以完全不同的顺序执行。尽管如此，此示例的目的并未改变。

需要注意的重要一点是，`TLSClass` 的构造函数只被调用了一次。

构造函数为第一个线程调用了，但没有为第二个线程调用。对于第二个线程，该字段被初始化为 `null`。由于 `tlsdata` 是静态的，它的初始化实际上是在 `TLSFieldClass` 的静态构造函数被调用时完成的。然而，每个应用程序域中，每个类的静态构造函数只能被调用一次。因此，你应该避免在声明点分配线程相关的槽。这样，它们将始终被分配为其默认值。对于引用类型，这意味着 `null`；对于值类型，这意味着将其底层存储中的所有位设置为 0。然后，在首次访问线程特定槽时，你可以测试该值是否为 `null`，并相应地创建一个实例。当然，实现这一目标最简洁的方法始终是通过一个静态属性来访问线程本地槽。

另外请注意，不要以为你可以通过增加一层间接性（例如根据静态方法的返回值来分配线程相关槽）来欺骗编译器。你会发现你的静态方法只会被调用一次。如果 CLR 要为你“修复”这个问题，它无疑会降低效率，因为它必须测试该字段是否首次被访问，如果是，则调用初始化代码。仔细想想，你会发现这项任务比听起来要困难得多，因为不可能 100% 地做到正确无误。

还有另一种使用线程本地存储的方法，它不需要用特性来修饰静态方法。你可以通过使用 `Thread.AllocateDataSlot` 或 `Thread.AllocateNamedDataSlot` 方法来动态分配线程特定的存储。如果你在运行时之前不知道需要分配多少个线程特定槽，那么你会想使用这些方法。

否则，通常使用静态字段方法要容易得多。当你调用 `AllocateDataSlot` 时，会在所有线程中分配一个新槽，用于保存对 `System.Object` 类型实例的引用。该方法以 `LocalDataStoreSlot` 对象实例的形式返回一个句柄。你可以使用线程上的 `GetData` 和 `SetData` 方法来访问此位置。让我们看看前面示例的一个修改版本：

using System;

using System.Threading;

public class TLSClass

{

8733c12CMP5.qrk 10/16/07 6:34 PM 第 329 页

第 12 章 ■ C# 中的线程处理

**329**

static TLSClass() {

tlsSlot = Thread.AllocateDataSlot();

}

public TLSClass() {

Console.WriteLine( "正在创建 TLSClass" );

}

public static TLSClass TlsSlot {

get {

Object obj = Thread.GetData( tlsSlot );

if( obj == null ) {

obj = new TLSClass();

Thread.SetData( tlsSlot, obj );

}

return (TLSClass) obj;

}

}

private static LocalDataStoreSlot tlsSlot = null;

}

public class EntryPoint

{

private static void ThreadFunc() {

Console.WriteLine( "线程 {0} 启动...",

Thread.CurrentThread.GetHashCode() );

Console.WriteLine( "当前线程的 tlsdata 为 \"{0}\"", TLSClass.TlsSlot );

Console.WriteLine( "线程 {0} 退出",

Thread.CurrentThread.GetHashCode() );

}

static void Main() {

Thread thread1 =

new Thread( new ThreadStart(EntryPoint.ThreadFunc) );

Thread thread2 =

new Thread( new ThreadStart(EntryPoint.ThreadFunc) );

thread1.Start();

thread2.Start();

}

}

如你所见，使用动态槽比使用静态字段方法要复杂一些。然而，它确实提供了一些额外的灵活性。请注意，槽是在类型初始化器中分配的，也就是你在示例中看到的静态构造函数。这样，在运行时初始化该类型以供使用时，槽就会为所有线程分配好。注意，我在 `TLSClass` 的属性访问器中测试了槽是否为 `null`。当你使用 `AllocateDataSlot` 分配槽时，每个线程的槽都会被初始化为 `null`。

你可能会发现通过字符串名称而不是通过 `LocalDataStoreSlot` 实例的引用来访问线程特定存储会更方便。但是，你必须小心使用一个相当唯一的名称，以免代码中其他地方使用相同的名称造成不良影响。你可以考虑使用 GUID 的字符串表示形式来命名你的槽，这样你就可以合理地假设没有人会尝试创建同名的槽。当你需要访问该槽时，可以调用 `GetNamedDataSlot`，它会简单地将你的字符串转换为一个 `LocalDataStoreSlot` 实例。我强烈建议你阅读 MSDN 上关于命名线程本地存储槽的文档以获取更多详细信息。

对于在 Win32 中使用过线程本地存储的开发人员来说，这些内容大部分都很熟悉。不过有一个改进：由于托管 TLS 槽的实现方式不同，Win32 TLS 槽的数量限制不再适用。

**非托管线程与 COM 单元如何适配**

非托管线程有可能从外部进入托管环境。例如，托管对象可以通过 COM 互操作层向本机代码公开。当本机线程通过调用进入该对象时，它就进入了托管环境。当这种情况发生时，CLR 会记录这一事实，并且如果这是该非托管线程首次调用 CLR，它会设置必要的簿记结构，使其能够在托管运行时内作为托管线程运行。正如我之前提到的，以这种方式进入托管环境的线程最初会以“运行中”状态开始其托管线程生命周期，如图 12-1 所示。

一旦设置了这些簿记信息，那么每次同一个非托管线程进入运行时，它都会与同一个托管线程相关联。

正如托管对象可以作为 COM 对象向本机世界公开一样，COM 对象也可以作为托管对象向托管世界公开。当托管线程以这种方式调用 COM 对象时，运行时将放弃对线程状态的控制，直到它重新进入托管环境。



假设一个用原生 C++编写的 COM 对象调用了`WaitForSingleObject` Win32 API 函数来等待某个同步对象变为有信号状态。此时，如果某个托管线程调用`Thread.Abort`或`Thread.Interrupt`来唤醒该线程，唤醒操作将被挂起，直到该线程重新进入托管环境。换句话说，当线程正在执行非托管代码时，这些操作不会产生任何效果。因此，你需要合理了解原生 COM 对象（即你的原生代码所调用的对象）使用了哪些类型的同步机制。

最后，如果你过去曾大量从事 COM 开发，那么你应该熟悉 COM 单元（apartment）以及与之配套的代理（proxy）和存根（stub）的概念。¹

当托管代码调用 COM 对象时，重要的是将托管代码设置为通过单线程单元（STA）或多线程单元（MTA）来调用非托管 COM 对象。你可以通过设置`Thread.ApartmentState`属性来为新创建的托管线程设置此属性。一旦线程进行了 COM 调用，此状态就会被锁定。换句话说，之后你就无法再更改它。你可以在第一次 COM 调用后随意设置该属性，但不会产生任何效果。当从托管代码调用 COM 对象时，最好了解这些 COM 对象将在哪种单元中运行。这样，你就可以明智地选择你的线程应在哪种 COM 单元中运行。选择错误的类型可能会因强制调用通过代理和存根而引入效率低下的问题。更糟糕的情况下，COM 对象可能无法从其他单元类型进行调用。

使用`Thread.ApartmentState`，你可以控制你创建的新托管线程的 COM 单元属性。但应用程序的主线程呢？事实是，一旦托管应用程序的主线程开始运行，再设置`ApartmentState`属性就为时已晚了。这是因为托管运行时在托管应用程序初始化时会将主线程初始化为 MTA 状态。如果你需要将主线程的`ApartmentState`更改为 STA，唯一的方法是用`STAThreadAttribute`属性修饰`Main`方法。

¹ 关于 COM 单元及其工作原理的详细描述，我建议你阅读 Don Box 的《*Essential* *COM*》（马萨诸塞州波士顿：Addison-Wesley Professional，1997 年）。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 331 页

第 12 章 ■ C# 中的线程

**331**

顺便提一下，你也可以用`MTAThreadAttribute`属性来修饰它，但这会是多余的，因为那是 CLR 的默认选择。以下代码展示了我所说的示例：

```csharp
public class EntryPoint
{
    [STAThread]
    static void Main() {
    }
}
```

如果你曾经使用过 Windows Forms 应用程序，尤其是那些由 Visual Studio 向导生成的应用程序，你可能已经见过这个属性，并想知道它的作用。通过用此属性修饰 GUI 应用程序的主 UI 线程，你可以更轻松地在 GUI 中集成原生 ActiveX 控件，因为这些控件通常运行在 STA 中。

请注意，托管线程的`ApartmentState`属性对托管代码的执行没有影响。更重要的是，当托管对象通过 COM 互操作层被原生应用程序使用时，`ApartmentState`并不控制从原生应用程序角度来看该对象所在的单元。从原生端来看，所有托管对象都表现为位于 MTA 中并集成了自由线程封送器（FTM）的 COM 对象。此外，在 CLR 线程池中创建的所有线程始终位于进程的 MTA 中。

**在线程之间同步工作**

同步可以说是创建多线程应用程序中最困难的部分。你可以创建额外的线程整天执行工作，而无需担心同步问题，只要这些线程在启动时消耗一些其他线程不使用的数据并执行一些工作即可。

没有人需要知道它们何时完成或它们的操作结果是什么。显然，你创建这样一个线程的情况很少见。在大多数情况下，你需要与正在运行的线程通信，等待它到达代码中定义的状态，或者可能处理其他线程正在处理的相同对象或值实例。

在所有这些情况以及更多情况下，你必须依赖同步技术来同步线程，以避免竞态条件和死锁。对于竞态条件，两个线程可能需要访问同一块内存，而一次只能有一个线程安全地这样做。在这些情况下，你必须使用一种同步机制，该机制一次只允许一个线程访问数据并锁定另一个线程，使其等待直到第一个线程完成。多线程环境本质上是随机的，你永远不知道调度程序何时会从线程手中夺走控制权。经典的例子是，一个线程在更改一块内存的过程中途失去控制，然后另一个线程获得控制权并开始读取内存，假设它处于有效状态。死锁的一个例子是两个线程互相等待对方释放资源。两个线程最终都在等待对方，并且由于没有一个线程能在等待得到满足之前运行，它们将永远等待下去。

在所有同步任务中，你应该使用你能承受的最轻量级的同步机制，不要使用更重的。例如，如果你试图在同一进程中的两个线程之间共享一个数据块，并且必须控制两者之间的访问，请使用诸如`Monitor`锁之类的东西，而不是`Mutex`。为什么？因为`Mutex`旨在控制进程间对共享资源的访问，因此它是一个重量级的操作系统对象，在获取和释放锁时会减慢进程速度。如果不需要进程间锁定，请改用`Monitor`。甚至比`Monitor`更轻量级的是`Interlocked`类中的一组方法。当你确定在获取锁时实际需要等待很长时间的可能性很低时，这些方法是理想的选择。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 332 页

**332**

第 12 章 ■ C# 中的线程

■**注意** 任何对内核对象的等待——例如等待`Mutex`、`Semaphore`、`EventWaitHandle`或任何其他归结为等待 Win32 内核对象的等待——都需要转换到内核模式。转换到内核模式代价高昂，你应该尽可能避免它们。例如，如果你正在同步的线程位于同一进程中，内核同步对象可能过于重量级。最轻量级的同步技术涉及巧妙地使用`Threading.Interlocked`类。它的方法完全在用户模式下实现，从而允许你避免用户到内核模式的转换。

在多线程环境中使用同步对象时，你应该尽可能短地持有锁。例如，如果你获取同步锁来读取一个共享结构实例，并且获取锁的方法中的代码出于某种目的使用了该结构实例，那么最好在栈上创建该结构的本地副本，然后立即释放锁，除非这在逻辑上不可能。这样，你就不会拖累系统中需要访问受保护变量的其他线程。

当你需要同步线程执行时，永远不要依赖诸如`Thread.`之类的方法。



使用 `Thread.Suspend` 或 `Thread.Resume` 来控制线程同步。如果你还记得本章前面部分的内容，调用 `Thread.Suspend` 实际上并不会立即挂起线程。相反，它必须到达托管代码中的一个安全点才能暂停执行。并且，永远不要使用 `Thread.Sleep` 来同步线程。`Thread.Sleep` 适用于你对某个实体进行某种轮询循环的情况，例如刚刚重置且无法通知任何人它已恢复在线的设备硬件。在这种情况下，你不希望反复在循环中检查状态。

相反，更好的做法是在轮询之间稍微休眠一段时间，以便让调度器允许其他线程运行。我在前面部分已经说过这一点，但因为它非常重要，所以我要再说一遍：如果你发现自己通过在代码中某个看似随机的点引入对 `Thread.Sleep` 的调用来解决同步错误，那么你根本没有解决问题。相反，你只是把它隐藏得更深了。千万不要这样做！

**使用 Interlocked 类进行轻量级同步**

那些来自非托管 Win32 API 编程世界的人可能已经知道 `Interlocked...` 函数系列。值得庆幸的是，这些函数已通过 `System.Threading` 命名空间中的 `Interlocked` 类的静态方法暴露给托管 C# 开发者。有时，在运行多个线程时，有必要在多个线程之间维护一个简单的变量——通常是值类型，但也可能是对象。例如，假设你有理由在某个静态整数中跟踪正在运行的线程数量。当一个线程开始时，它会递增该值，当它结束时，它会递减该值。显然，你必须以某种方式同步对该值的访问，因为调度器可能会在一个线程正在更新该值的过程中夺走其控制权并交给另一个线程。更糟糕的是，相同的代码可能同时在多处理器机器上执行。对于此任务，你可以使用 `Interlocked.Increment` 和 `Interlocked.Decrement`。这些方法保证在系统中所有处理器上原子性地修改该值。请看以下示例：

```csharp
using System;
using System.Threading;

public class EntryPoint
{
    static private int numberThreads = 0;
    static private Random rnd = new Random();

    private static void RndThreadFunc() {
        // 管理线程计数并等待
        // 1 到 12 秒之间的随机时间。
        Interlocked.Increment( ref numberThreads );
        try {
            int time = rnd.Next( 1000, 12000 );
            Thread.Sleep( time );
        }
        finally {
            Interlocked.Decrement( ref numberThreads );
        }
    }

    private static void RptThreadFunc() {
        while( true ) {
            int threadCount = 0;
            threadCount =
                Interlocked.Exchange( ref numberThreads,
                                     numberThreads );
            Console.WriteLine( "{0} thread(s) alive",
                              threadCount );
            Thread.Sleep( 1000 );
        }
    }

    static void Main() {
        // 启动报告线程。
        Thread reporter =
            new Thread( new ThreadStart(
                EntryPoint.RptThreadFunc) );
        reporter.IsBackground = true;
        reporter.Start();

        // 启动等待随机时间的线程。
        Thread[] rndthreads = new Thread[ 50 ];
        for( uint i = 0; i < 50; ++i ) {
            rndthreads[i] =
                new Thread( new ThreadStart(
                    EntryPoint.RndThreadFunc) );
            rndthreads[i].Start();
        }
    }
}
```

这个小程序创建了 50 个前台线程，它们除了等待 1 到 12 秒之间的随机时间外什么都不做。它还创建了一个后台线程，用于报告当前有多少线程处于活动状态。如果你看一下 `RndThreadFunc` 方法（即这 50 个线程使用的线程函数），可以看到它使用 `Interlocked` 方法来递增和递减整数值。请注意，我使用了一个 `finally` 块来确保无论线程如何退出，该值都会被递减。你可以通过将递增和递减操作包装在一个实现 `IDisposable` 的单独类中，来使用 `using` 关键字的可处置技巧。这样可以去掉丑陋的 `finally` 块。但是，在这种情况下，这对你完全没有帮助，因为你还必须创建一个引用类型来包含整数计数变量，因为你无法将对整数的 `ref` 引用作为字段存储在辅助类中。

你已经看到了 `Interlocked.Increment` 和 `Interlocked.Decrement` 的实际应用。但是报告线程使用的 `Interlocked.Exchange` 呢？请记住，由于多个线程试图写入 `threadCount` 变量，报告线程也必须以同步方式读取该值。这就是 `Interlocked.Exchange` 的用武之地。顾名思义，`Interlocked.Exchange` 允许你以原子方式将一个变量的值与另一个变量的值进行交换，并返回之前存储在该位置的值。由于 `Interlocked` 类没有提供以原子操作方式简单读取 `Int32` 值的方法，我所做的只是将 `numberThreads` 变量的值与其自身进行交换，而作为副作用，`Interlocked.Exchange` 方法会返回该槽位中原来的值。

**SMP 系统上的 Interlocked 方法**

在 Intel 对称多处理（SMP）平台和大多数其他 SMP 系统上，对原生大小的内存槽的简单读取和写入是自动同步的。在 IA-32 系统上，对正确对齐的 32 位值的读取和写入是同步的。因此，在前面的示例中，我展示了使用 `Interlocked.Exchange` 仅仅是为了读取一个 `Int32` 值，如果变量正确对齐，这本来是不必要的。

默认情况下，CLR 会努力确保值在自然边界上正确对齐。但是，你可以使用字段上的 `FieldOffsetAttribute` 来覆盖类或结构内值的放置位置，从而强制产生未对齐的数据字段。如果 `Int32` 未对齐，则前一段中提到的保证将失效。在这种情况下，你必须使用 `Interlocked.Exchange` 来可靠地读取该值。

在 IA-32 系统上，所有 `Interlocked...` 方法都是使用 `lock` 前缀实现的。该前缀会导致处理器断言 `LOCK#` 信号。这可以防止系统中的其他处理器同时访问该值，这对于递增等复杂操作是必需的。`lock` 前缀的一个方便特性是，未对齐的数据字段不会对锁的完整性产生不利影响。

换句话说，它对于未对齐的数据也能完美工作。这就是为什么 `Interlocked.Exchange` 是原子性地读取未对齐数据的正确方法。

最后，考虑一下 `Interlocked` 类实现了某些方法的重载，以便它们能够处理 64 位值、浮点数和对象引用。事实上，`Interlocked...` 甚至提供了用于处理对象引用的泛型重载。考虑一下在 32 位系统上原子性地处理 64 位值意味着什么。自然，如果不借助 `Interlocked` 类，就不可能原子性地读取这样的值。事实上，正是由于这个原因，.NET 2.0 版本的 `Interlocked` 类引入了用于 `Int64` 值的 `Interlocked.Read`。自然，在 64 位系统上不需要这样的东西，它应该简化为常规读取。然而，CLR 旨在多个平台上工作，因此你在处理 64 位值时应该始终使用 `Interlocked.Read`。



基于这些原因，始终使用 `Interlocked.Exchange` 以原子方式读写值会更稳妥，因为若以原始方式读写数据前，要验证数据未对齐且不超过本机大小，可能会很麻烦。在平台上确定本机大小并据此有条件地编写代码，这与托管代码的跨平台精神背道而驰。

`Interlocked` 类中最后一个要介绍的方法是 `CompareExchange`。这个小方法确实很实用。它与 `Interlocked.Exchange` 类似，允许以原子方式交换某个位置或槽的值。不过，它仅在原始值与提供的比较值相等时才进行交换。无论如何，该方法始终返回原始值。

`CompareExchange` 方法的一个极其实用的用途是创建轻量级的*自旋锁*。自旋锁得名于这样一个事实：如果它无法获取锁，就会在一个紧密循环中自旋，直到能够获取为止。通常，在实现自旋锁时，每次尝试获取锁失败后，会让线程休眠非常短的一段时间。这样，线程调度器可以在你等待时将处理器时间让给另一个线程。如果你不想让线程休眠，只想释放其时间片，可以向 `Thread.Sleep` 传递值 0。让我们看一个示例：

```csharp
using System;
using System.IO;
using System.Threading;

public class SpinLock
{
    public SpinLock( int spinWait ) {
        this.spinWait = spinWait;
    }

    public void Enter() {
        while( Interlocked.CompareExchange(ref theLock,
                                           1,
                                           0) == 1 ) {
            // 锁已被占用，自旋。
            Thread.Sleep( spinWait );
        }
    }

    public void Exit() {
        // 重置锁。
        Interlocked.Exchange( ref theLock,
                              0 );
    }

    private int theLock = 0;
    private int spinWait;
}

public class SpinLockManager : IDisposable
{
    public SpinLockManager( SpinLock spinLock ) {
        this.spinLock = spinLock;
        spinLock.Enter();
    }

    public void Dispose() {
        spinLock.Exit();
    }

    private SpinLock spinLock;
}

public class EntryPoint
{
    static private Random rnd = new Random();
    private static SpinLock logLock = new SpinLock( 10 );
    private static StreamWriter fsLog =
        new StreamWriter( File.Open("log.txt",
                                    FileMode.Append,
                                    FileAccess.Write,
                                    FileShare.None) );

    private static void RndThreadFunc() {
        using( new SpinLockManager(logLock) ) {
            fsLog.WriteLine( "线程启动" );
            fsLog.Flush();
        }

        int time = rnd.Next( 10, 200 );
        Thread.Sleep( time );

        using( new SpinLockManager(logLock) ) {
            fsLog.WriteLine( "线程退出" );
            fsLog.Flush();
        }
    }

    static void Main() {
        // 启动等待随机时间的线程。
        Thread[] rndthreads = new Thread[ 50 ];
        for( uint i = 0; i < 50; ++i ) {
            rndthreads[i] =
                new Thread( new ThreadStart(
                    EntryPoint.RndThreadFunc) );
            rndthreads[i].Start();
        }
    }
}
```

这个示例与上一个类似。它创建了 50 个等待随机时间的线程。不过，它没有管理线程计数，而是向日志文件输出一行内容。由于写入操作来自多个线程，而 `StreamWriter` 的实例方法并非线程安全，因此必须在锁的上下文中以安全方式进行写入。这就是 `SpinLock` 类的用武之地。它在内部以整数形式管理一个锁变量，并使用 `Interlocked.CompareExchange` 来控制对锁的访问。`SpinLock.Enter` 中对 `Interlocked.CompareExchange` 的调用含义如下：

1.  如果锁的值等于 0，则将其替换为 1 以表示锁已被占用；否则，不做任何操作。
2.  如果槽的值已经包含 1，则表示锁已被占用，必须休眠并自旋。

这两项操作都通过 `Interlocked` 类以原子方式完成，因此不可能有多个线程同时获取锁。当调用 `SpinLock.Exit` 方法时，它只需重置锁。然而，这也必须以原子方式完成——因此调用了 `Interlocked.Exchange`。

在这个示例中，我决定演示如何使用 disposable/using 惯用法来实现确定性析构，即引入另一个类（此处为 `SpinLockManager`）来实现 RAII 惯用法。这让你不必到处记住编写 `finally` 块。当然，你仍然需要记住使用 `using` 关键字，但如果你比这个示例更严格地遵循该惯用法，你会实现一个终结器，在调试版本中如果它运行且对象尚未被释放，则会触发断言²。

² 有关此技术的更多信息，请参见第 13 章。

请记住，以这种方式实现的自旋锁是不可重入的。任何已获取锁的函数在释放锁之前都不能再次被调用。这并不意味着你不能在递归编程技术中使用自旋锁。它只是意味着你必须在递归之前释放锁，否则会导致死锁。

■**注意** 如果你需要可重入的等待机制，可以使用更结构化的等待对象，例如 `Monitor` 类（我将在下一节介绍）或基于内核的等待对象。

顺便提一下，如果你想看点“热闹”，可以尝试在 `RndThreadFunc` 方法中取消注释自旋锁的使用，并多次运行结果。你很可能会注意到日志文件中的输出变得有些混乱。如果你在多处理器机器上尝试同样的测试，混乱程度应该会增加。

**Monitor 类**

在上一节中，我向你展示了如何使用 `Interlocked` 类的方法实现自旋锁。自旋锁并不总是最高效的同步机制，尤其是在几乎肯定需要等待的环境中使用时。线程调度器必须不断唤醒线程并允许其重新检查锁变量。正如我之前提到的，当你需要一个轻量级、不可重入的同步机制，并且线程首先需要等待的可能性很低时，自旋锁是理想的选择。当你知道等待的可能性很高时，应该使用一种允许调度器在锁可用之前避免唤醒线程的同步机制。.NET 提供了 `System.Threading.Monitor` 类来实现同一进程内线程之间的同步。你可以使用这个类来保护对某些变量的访问，或控制对一次只能在一个线程上运行的代码的访问。

■**注意** `Monitor` 模式提供了一种确保同步的方法，使得一次只有一个方法或一个受保护的代码块执行。`Mutex` 通常用于相同的任务。然而，`Monitor` 更轻量且更快。`Monitor` 适用于必须保护对单个进程内代码的访问时。`Mutex` 适用于必须保护对来自多个进程的资源的访问时。

关于 `Monitor` 类的一个潜在混淆点是，你无法实例化这个类的实例。`Monitor` 类与 `Interlocked` 类非常相似，仅仅是一组执行工作的静态方法的容器命名空间。如果你习惯使用 Win32 中的临界区，你会知道在某个时候你必须分配并初始化一个 `CRITICAL_SECTION`。



结构。然后，要进入和退出锁，你需要调用 Win32 的 `EnterCriticalSection` 和 `LeaveCriticalSection` 函数。在托管环境中，你可以使用 `Monitor` 类完成完全相同的任务。要进入和退出临界区，你需要调用 `Monitor.Enter` 和 `Monitor.Exit`。当你向 Win32 临界区函数传递一个 `CRITICAL_SECTION` 对象时，你需要向 `Monitor` 方法传递一个对象引用。

在内部，CLR 为进程中的每个对象实例管理一个同步块。基本上，它是一个标志，类似于上一节描述 `Interlocked` 类的示例中使用的整数。当你获得一个对象上的锁时，这个标志被设置。当锁被释放时，这个标志被重置。`Monitor` 类是访问这个标志的门户。这种方案的通用性在于，CLR 中的每个对象实例都可能包含这些锁之一。我说“可能”是因为 CLR 以惰性方式分配它们，因为并非每个对象实例的锁都会被使用。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 338 页

**338**

第 12 章 ■ C# 中的线程

为了实现一个临界区，你所要做的就是创建一个 `Object` 的实例。让我们通过修改上一节的示例来看一个使用 `Monitor` 类的例子：

```csharp
using System;
using System.Threading;

public class EntryPoint
{
    static private object theLock = new Object();
    static private int numberThreads = 0;
    static private Random rnd = new Random();

    private static void RndThreadFunc() {
        // 管理线程计数并等待
        // 1 到 12 秒之间的随机时间。
        try {
            Monitor.Enter( theLock );
            ++numberThreads;
        }
        finally {
            Monitor.Exit( theLock );
        }

        int time = rnd.Next( 1000, 12000 );
        Thread.Sleep( time );

        try {
            Monitor.Enter( theLock );
            --numberThreads;
        }
        finally {
            Monitor.Exit( theLock );
        }
    }

    private static void RptThreadFunc() {
        while( true ) {
            int threadCount = 0;
            try {
                Monitor.Enter( theLock );
                threadCount = numberThreads;
            }
            finally {
                Monitor.Exit( theLock );
            }

            Console.WriteLine( "{0} thread(s) alive",
                threadCount );
            Thread.Sleep( 1000 );
        }
    }

    static void Main() {
        // 启动报告线程。
        8733c12CMP5.qrk 10/16/07 6:34 PM 第 339 页

        第 12 章 ■ C# 中的线程

        **339**
        Thread reporter =
            new Thread( new ThreadStart(
            EntryPoint.RptThreadFunc) );
        reporter.IsBackground = true;
        reporter.Start();

        // 启动等待随机时间的线程。
        Thread[] rndthreads = new Thread[ 50 ];
        for( uint i = 0; i < 50; ++i ) {
            rndthreads[i] =
                new Thread( new ThreadStart(
                EntryPoint.RndThreadFunc) );
            rndthreads[i].Start();
        }
    }
}
```

请注意，我以对象锁的形式，在临界区内执行对 `numberThreads` 变量的所有访问。每次访问之前，访问者必须获得 `theLock` 对象实例上的锁。`theLock` 字段的类型是 `object`，仅仅因为它的实际类型无关紧要。唯一重要的是它是一个引用类型——也就是说，它是 `object` 的一个实例，而不是一个值类型。由于你只需要对象实例来利用其内部的同步块，你可以直接实例化一个 `System.Object` 类型的对象。

你可能还注意到的一件事是，这段代码比使用 `Interlocked` 方法的版本更丑陋。每当你调用 `Monitor.Enter` 时，你都希望保证无论发生什么，匹配的 `Monitor.Exit` 都会执行。在之前的示例中，我通过将 `Interlocked` 类方法的使用包装在一个名为 `SpinLockManager` 的类中，缓解了这个问题。你能想象如果因为异常而跳过了 `Monitor.Exit` 调用，可能会造成怎样的混乱吗？因此，在这些情况下，你总是希望使用 `try/finally` 块。C# 语言的创建者认识到，开发人员为了确保这些 `finally` 块到位付出了很多努力，而他们所做的只是调用 `Monitor.Exit`。因此，他们通过引入 `lock` 关键字让我们的生活更轻松。再次考虑同一个示例，这次使用 `lock` 关键字：

```csharp
using System;
using System.Threading;

public class EntryPoint
{
    static private object theLock = new Object();
    static private int numberThreads = 0;
    static private Random rnd = new Random();

    private static void RndThreadFunc() {
        // 管理线程计数并等待
        // 1 到 12 秒之间的随机时间。
        lock( theLock ) {
            ++numberThreads;
        }

        int time = rnd.Next( 1000, 12000 );
        Thread.Sleep( time );

        lock( theLock ) {
            8733c12CMP5.qrk 10/16/07 6:34 PM 第 340 页

            第 12 章 ■ C# 中的线程

            **340**
            --numberThreads;
        }
    }

    private static void RptThreadFunc() {
        while( true ) {
            int threadCount = 0;
            lock( theLock ) {
                threadCount = numberThreads;
            }

            Console.WriteLine( "{0} thread(s) alive",
                threadCount );
            Thread.Sleep( 1000 );
        }
    }

    static void Main() {
        // 启动报告线程。
        Thread reporter =
            new Thread( new ThreadStart(
            EntryPoint.RptThreadFunc) );
        reporter.IsBackground = true;
        reporter.Start();

        // 启动等待随机时间的线程。
        Thread[] rndthreads = new Thread[ 50 ];
        for( uint i = 0; i < 50; ++i ) {
            rndthreads[i] =
                new Thread( new ThreadStart(
                EntryPoint.RndThreadFunc) );
            rndthreads[i].Start();
        }
    }
}
```

请注意，代码现在干净多了，实际上，根本不再有任何对 `Monitor` 方法的显式调用。然而，在底层，编译器会将 `lock` 关键字扩展为熟悉的 `try/finally` 块，其中包含对 `Monitor.Enter` 和 `Monitor.Exit` 的调用。你可以通过使用 ILDASM 检查生成的 IL 代码来验证这一点。

在许多情况下，类内部实现的同步就像以这种方式实现临界区一样简单。但是，当整个类中的所有方法只需要一个锁对象时，你可以通过在使用 `Monitor` 类获取锁时使用 `this` 关键字来消除额外的 `System.Object` 虚拟实例，从而进一步简化模型。你可能会在 C# 代码中经常遇到这种用法模式。虽然它让你不必实例化一个 `System.Object` 类型的对象——我补充一下，这非常轻量级——但它确实有其自身的风险。例如，你对象的外部消费者实际上可能会在你调用任何将尝试获取同一锁的方法之前，通过调用 `Monitor.Enter` 来尝试利用你对象内的同步块。从技术上讲，这没问题，因为同一个线程可以多次调用 `Monitor.Enter`。换句话说，`Monitor` 锁是可重入的，这与上一节的自旋锁不同。然而，当锁被释放时，必须通过调用匹配次数的 `Monitor.Exit` 来释放。因此，现在你必须依赖你对象的消费者要么使用 `lock` 关键字，要么使用 `try/finally` 块，以确保他们对 `Monitor.Enter` 的调用与 `Monitor.Exit` 适当匹配。任何时候，只要你能避免这种

8733c12CMP5.qrk 10/16/07 6:34 PM 第 341 页

第 12 章 ■ C# 中的线程

**341**



因此，我建议不要通过 `this` 关键字进行锁定，而是建议使用一个私有的 `System.Object` 实例作为你的锁。如果存在某种方法可以将对象的同步块标志声明为私有，你也能达到同样的效果，但可惜的是，这并不可行。

**警惕装箱**

当你使用 `Monitor` 方法来实现锁定时，`Monitor` 内部会使用对象实例的同步块来管理锁。由于每个对象实例都可能拥有一个同步块，因此你可以使用任何对象的引用，甚至是一个指向已装箱值的对象引用。尽管可以这样做，但你绝不应该将值类型实例传递给 `Monitor.Enter`，如下面的代码示例所示：

```csharp
using System;

using System.Threading;

public class EntryPoint

{

    static private int counter = 0;

    // 绝对不要这样做！！！

    static private int theLock = 0;

    static private void ThreadFunc() {

        for( int i = 0; i < 50; ++i ) {

            Monitor.Enter( theLock );

            try {

                Console.WriteLine( ++counter );

            }

            finally {

                Monitor.Exit( theLock );

            }

        }

    }

    static void Main() {

        Thread thread1 =

            new Thread( new ThreadStart(EntryPoint.ThreadFunc) );

        Thread thread2 =

            new Thread( new ThreadStart(EntryPoint.ThreadFunc) );

        thread1.Start();

        thread2.Start();

    }

}
```

如果你尝试执行这段代码，会立即遇到一个 `SynchronizationLockException` 异常，提示“从未同步的代码块中调用了对象同步方法”。为什么会这样？要找到答案，你需要记住：当你将一个值类型传递给一个接受引用类型的方法时，会发生隐式装箱。并且，多次将同一个值类型传递给同一个方法，每次都会产生一个不同的装箱引用类型。因此，在 `Monitor.Exit` 方法体内使用的引用对象与在 `Monitor.Enter` 方法体内使用的引用对象是不同的。这是 C# 语言中隐式装箱可能导致问题的另一个例子。你可能已经注意到，在这个例子中我使用了旧的 `try/finally` 方法。这是因为 C# 语言的设计者创建 `lock` 语句时，使其不接受值类型。所以，如果你坚持使用 `lock` 语句来处理临界区，就永远不必担心会无意中将一个已装箱的值类型传递给 `Monitor` 方法。

**Pulse 和 Wait**

无论怎么强调 `Monitor` 方法在实现临界区方面的实用性都不为过。然而，`Monitor` 方法的能力远不止实现简单的临界区。你还可以使用它们来实现线程间的握手，以及实现对共享资源的排队访问。

当一个线程成功进入一个锁定区域后，它可以通过调用 `Monitor.Wait` 来放弃锁并进入等待队列。`Monitor.Wait` 的第一个参数是对象引用，其同步块代表正在使用的锁。第二个参数是超时值。

`Monitor.Wait` 返回一个布尔值，指示等待是否成功或是否达到超时。如果等待成功，结果为 `true`；否则为 `false`。当调用 `Monitor.Wait` 的线程成功完成等待后，它会以锁拥有者的身份离开等待状态。

如果线程可以放弃锁并进入等待状态，那么必须存在某种机制来通知 `Monitor`，它可以尽快将锁交还给其中一个等待线程。这种机制就是 `Monitor.Pulse` 方法。只有当前持有锁的线程才允许调用 `Monitor.Pulse`。当它被调用时，等待队列中排在第一位的线程会被移动到一个就绪队列中。一旦拥有锁的线程通过调用 `Monitor.Exit` 或 `Monitor.Wait` 释放了锁，就绪队列中的第一个线程就会被允许运行。就绪队列中的线程包括那些被 `Pulse` 唤醒的线程，以及那些在调用 `Monitor.Enter` 后被阻塞的线程。

此外，拥有锁的线程可以通过调用 `Monitor.PulseAll` 将所有等待线程移动到就绪队列中。

你可以使用 `Monitor.Pulse` 和 `Monitor.Wait` 方法完成许多复杂的同步任务。例如，考虑下面这个实现两个线程之间握手机制的示例。目标是让两个线程以交替的方式递增一个计数器：

```csharp
using System;

using System.Threading;

public class EntryPoint

{

    static private int counter = 0;

    static private object theLock = new Object();

    static private void ThreadFunc1() {

        lock( theLock ) {

            for( int i = 0; i < 50; ++i ) {

                Monitor.Wait( theLock, Timeout.Infinite );

                Console.WriteLine( "{0} from Thread {1}",

                    ++counter,

                    Thread.CurrentThread.GetHashCode() );

                Monitor.Pulse( theLock );

            }

        }

    }

    static private void ThreadFunc2() {

        lock( theLock ) {

            for( int i = 0; i < 50; ++i ) {

                Monitor.Pulse( theLock );

                Monitor.Wait( theLock, Timeout.Infinite );

                Console.WriteLine( "{0} from Thread {1}",

                    ++counter,

                    Thread.CurrentThread.GetHashCode() );

            }

        }

    }

    static void Main() {

        Thread thread1 =

            new Thread( new ThreadStart(EntryPoint.ThreadFunc1) );

        Thread thread2 =

            new Thread( new ThreadStart(EntryPoint.ThreadFunc2) );

        thread1.Start();

        thread2.Start();

    }

}
```

你会注意到，这个示例的输出显示两个线程以交替的方式递增计数器。

作为另一个示例，你可以使用 `Monitor.Wait` 和 `Monitor.Pulse` 实现一个简陋的线程池。实际上可能没有必要这样做，因为 .NET Framework 提供了 `ThreadPool` 对象，它很健壮，并且可能使用了底层操作系统的优化 I/O 完成端口。然而，为了举例说明，我将展示如何实现一个工作线程池，这些线程等待工作项被加入队列：

```csharp
using System;

using System.Threading;

using System.Collections;

public class CrudeThreadPool

{

    static readonly int MAX_WORK_THREADS = 4;

    static readonly int WAIT_TIMEOUT = 2000;

    public delegate void WorkDelegate();

    public CrudeThreadPool() {

        stop = 0;

        workLock = new Object();

        workQueue = new Queue();

        threads = new Thread[ MAX_WORK_THREADS ];

        for( int i = 0; i < MAX_WORK_THREADS; ++i ) {

            threads[i] =

                new Thread( new ThreadStart(this.ThreadFunc) );

            threads[i].Start();

        }

    }

    private void ThreadFunc() {

        lock( workLock ) {

            int shouldStop = 0;

            do {

                shouldStop = Interlocked.Exchange( ref stop,

                    stop );

                if( shouldStop == 0 ) {

                    WorkDelegate workItem = null;

                    if( Monitor.Wait(workLock, WAIT_TIMEOUT) ) {

                        // 处理队列前端的项

                        lock( workQueue ) {

                            workItem =

                                (WorkDelegate) workQueue.Dequeue();

                        }

                        workItem();

                    }

                }

            } while( shouldStop == 0 );

        }

    }

    public void SubmitWorkItem( WorkDelegate item ) {

        lock( workLock ) {

            lock( workQueue ) {

                workQueue.Enqueue( item );

            }

            Monitor.Pulse( workLock );

        }

    }

    public void Shutdown() {

        Interlocked.Exchange( ref stop, 1 );

    }

    private Queue workQueue;

    private Object workLock;

    private Thread[] threads;

    private int stop;

}

public class EntryPoint

{

    static void WorkFunction() {

        Console.WriteLine( "WorkFunction() called on Thread {0}", Thread.CurrentThread.GetHashCode() );

    }

    static void Main() {

        CrudeThreadPool pool = new CrudeThreadPool();
```


for( int i = 0; i < 10; ++i ) {

pool.SubmitWorkItem(

new CrudeThreadPool.WorkDelegate(

EntryPoint.WorkFunction) );

}

pool.Shutdown();

}

}

在此例中，工作项由一个既不接受也不返回任何值的委托表示。当创建 `CrudeThreadPool` 对象时，它会创建一个线程池，并启动这些线程运行主工作项处理方法。该方法仅调用 `Monitor.Wait` 来等待

8733c12CMP5.qrk 10/16/07 6:34 PM 第 345 页

第 12 章 ■ C# 中的线程处理

**345**

有项目被加入队列。当调用 `SubmitWorkItem` 时，一个项目被推入队列，并调用 `Monitor.Pulse` 来释放其中一个工作线程。自然，对队列的访问必须同步。在此例中，用于同步访问的引用类型就是队列本身。此外，工作线程不能永远等待，因为它们需要定期唤醒并检查一个标志，以确定是否应优雅地关闭。或者，你也可以通过在 `Shutdown` 方法中设置 `IsBackground` 属性，简单地将工作线程转换为后台线程。然而，在这种情况下，工作线程可能会在处理完工作之前就被关闭。根据你的具体情况，这可能有利也可能不利。请注意，我选择使用 `Interlocked` 方法来管理用于指示工作线程应退出的停止标志。

■**注意** 另一种通知线程关闭的有用技术是创建一种特殊类型的工作项，该工作项指示线程关闭。诀窍在于，你需要确保向队列中推送的这类特殊工作项的数量与线程池中的线程数量相同。

**锁定对象**

.NET Framework 提供了几种高级锁定对象，你可以使用它们来同步多个线程对数据的访问。上一节我专门介绍了一种锁：`Monitor`。然而，`Monitor` 类并未实现内核锁对象；相反，它提供了对每个 .NET 对象实例的同步锁的访问。在本章前面，我还介绍了可用于实现自旋锁的基本 `Interlocked` 类方法。自旋锁被认为如此原始的一个原因是它们不可重入，因此不允许你多次获取同一把锁。其他更高级的锁定对象通常允许这样做，只要锁操作的数量与释放操作的数量相匹配。在本节中，我想介绍一些 .NET Framework 提供的有用锁定对象。

无论你使用哪种类型的锁定对象，都应始终努力编写尽可能短时间持有锁的代码。例如，如果你在一个可能需要相当长时间来处理数据的方法中获取锁以访问某些数据，那么只需在本地栈上复制数据时持有锁，然后尽快释放锁。

通过使用这种技术，你将确保系统中的其他线程不会因访问同一数据而阻塞过长时间。

ReaderWriterLock

在同步线程间对共享数据的访问时，你经常会遇到这样的情况：有多个线程在读取（或消费）数据，而只有一个线程在写入（或生产）数据。显然，所有线程在接触数据之前都必须获取锁，以防止出现一个线程在写入数据而另一个线程正在读取数据时发生竞态条件，从而可能为读取者产生垃圾数据。然而，对于多个仅读取数据而不修改数据的线程来说，它们之间相互锁定显然效率低下。没有理由不让它们同时读取数据，而不必担心相互干扰。

`ReaderWriterLock` 巧妙地避免了这种低效。简而言之，它允许多个读取者同时访问数据，但一旦有一个线程需要写入数据，除写入者之外的所有线程都必须停止访问。`ReaderWriterLock` 通过使用两个内部队列来管理这一功能。一个队列用于等待的读取者，另一个用于等待的写入者。图 12-2 展示了 `ReaderWriterLock` 内部结构的高级框图。在此场景中，系统中有四个线程在运行，并且当前没有线程尝试访问锁中的数据。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 346 页

**346**

第 12 章 ■ C# 中的线程处理

线程

线程

A

C

线程

线程

B

D

ReaderWriterLock

读取者队列

写入者队列

锁所有者

**图 12-2.** *未使用的 ReaderWriterLock*

要访问数据，读取者调用 `AcquireReaderLock`。鉴于图 12-2 所示的锁状态，该读取者将立即被放入“锁所有者”类别。请注意这里使用了复数形式，因为可以存在多个读取锁所有者。一旦其中一个线程通过调用 `AcquireWriterLock` 尝试获取写入锁，情况就变得有趣了。在这种情况下，由于读取者当前持有锁，写入者被放入写入者队列，如图 12-3 所示。

ReaderWriterLock

读取者队列

线程

A

线程

C

写入者队列

线程

线程

D

B

锁所有者

**图 12-3.** *写入者线程正在等待 ReaderWriterLock*

8733c12CMP5.qrk 10/16/07 6:34 PM 第 347 页

第 12 章 ■ C# 中的线程处理

**347**

一旦所有读取者通过调用 `ReleaseReaderLock` 释放了它们的锁，写入者（在此例中是线程 B）就被允许进入“锁所有者”区域。但是，如果线程 A 释放了它的读取锁，然后在写入者有机会获取锁之前尝试重新获取读取锁，会发生什么？如果允许线程 A 重新获取锁，那么任何在写入者队列中等待的线程都可能被无限期地剥夺获取锁的机会。为了避免这种情况，任何在写入者队列中有写入者时尝试获取读取锁的线程都会被放入读取者队列，如图 12-4 所示。

ReaderWriterLock

读取者队列

线程

A

线程

C

写入者队列

线程

线程

D

B

锁所有者

**图 12-4.** *读取者尝试重新获取锁* 自然，这种方案优先考虑写入者队列。考虑到你希望任何读取者都能获取到最新信息，这是有道理的。当然，如果需要在 `ReaderWriterLock` 处于图 12-2 所示状态时获取写入锁的线程调用了 `AcquireWriterLock`，它将被立即放入“锁所有者”类别，而无需经过写入者队列。

`ReaderWriterLock` 是可重入的。因此，一个线程可以多次调用任何一个锁获取方法，只要它调用相同次数的匹配释放方法即可。每次重新获取锁时，内部锁计数都会递增。显而易见，单个线程不能同时拥有读取锁和写入锁，也不能同时在 `ReaderWriterLock` 的两个队列中等待。然而，一个线程可以升级或降级它所拥有的锁类型。例如，如果一个线程当前拥有一个读取锁并调用了 `UpgradeToWriterLock`，无论锁计数是多少，它的读取锁都会被释放，然后它被放入写入者队列。`UpgradeToWriterLock` 返回一个 `LockCookie` 类型的对象。



你应该持有此对象，并在写操作完成后将其传递给 `DowngradeFromWriterLock`。`ReaderWriterLock` 使用该 cookie 来恢复对象上的读取器锁计数。即使你通过 `UpgradeToWriterLock` 获取写入器锁后可以增加其计数，但无论写入锁计数是多少，调用 `DowngradeFromWriterLock` 都会释放写入器锁。因此，最好避免在升级后的写入器锁中依赖写入器锁计数。

与 .NET Framework 中几乎所有其他同步对象一样，你几乎可以为每个锁获取方法提供超时时间。此超时时间以毫秒为单位。然而，这些方法并非返回一个布尔值来指示锁是否成功获取，而是在超时过期时抛出 `ApplicationException` 类型的异常。

因此，如果你向这些函数传递除 `Timeout.Infinite` 之外的任何超时值，请务必在 `try` 块内进行调用，以捕获潜在的异常。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 348 页

**348**

第 12 章 ■ C# 中的线程处理

ReaderWriterLockSlim

.NET 3.5 引入了一种新型的读取器/写入器锁，称为 `ReaderWriterLockSlim`。它带来了一些增强功能，包括更好的死锁保护、更高的效率以及可释放性。默认情况下，它也不支持递归，这有助于提高其效率。如果你需要递归，`ReaderWriterLockSlim` 提供了一个重载的构造函数，该构造函数接受 `LockRecursionPolicy` 枚举中的一个值。微软建议在任何新的开发中使用 `ReaderWriterLockSlim` 而不是 `ReaderWriterLock`。

对于 `ReaderWriterLockSlim`，线程可以处于以下四种状态：

*   未持有
*   读取模式
*   可升级模式
*   写入模式

未持有意味着线程根本不尝试读取或写入资源。如果线程处于读取模式，则在成功调用 `EnterReadLock` 方法后，它对资源具有读取访问权限。同样，如果线程处于写入模式，则在成功调用 `EnterWriteLock` 后，它对线程具有写入访问权限。与 `ReaderWriterLock` 一样，一次只能有一个线程处于写入模式，并且当任何线程处于写入模式时，所有线程都被阻止进入读取模式。自然，当仍有任何线程处于读取模式时，尝试进入写入模式的线程会被阻塞。一旦它们全部退出，等待写入模式的线程就会被释放。那么什么是可升级模式呢？

如果你有一个线程需要对资源进行读取访问，但有时也需要对资源进行写入访问，那么可升级模式就很有用。如果没有可升级模式，线程需要先退出读取模式，然后依次尝试进入写入模式。在它处于未持有模式期间，另一个线程可能进入读取模式，从而阻塞尝试获取写入锁的线程。一次只能有一个线程处于可升级模式，它通过调用 `EnterUpgradeableReadLock` 进入可升级模式。可升级线程可以递归地进入读取模式或写入模式，即使对于创建时关闭了递归的 `ReaderWriterLockSlim` 实例也是如此。本质上，可升级模式是一种更强大的读取模式，可以在进入写入模式时提供更高的效率。如果一个线程尝试进入可升级模式，而另一个线程处于写入模式，或者有线程在队列中等待进入写入模式，则调用 `EnterUpgradeableReadLock` 的线程将阻塞，直到另一个线程退出写入模式并且队列中的线程已进入并退出写入模式。这与尝试进入读取模式的线程的行为相同。

`ReaderWriterLockSlim` 在某些情况下可能会抛出 `LockRecursionException`。

由于 `ReaderWriterLockSlim` 实例默认不支持递归，因此从同一线程多次尝试调用 `EnterReadLock`、`EnterWriteLock` 或 `EnterUpgradeableReadLock` 将导致这些异常之一。此外，无论实例是否支持递归，已经处于可升级模式并尝试调用 `EnterReadLock` 的线程，或者处于写入模式并尝试调用 `EnterReadLock` 的线程，都可能导致系统死锁，因此在这些情况下也会抛出 `LockRecursionException`。

如果你熟悉 `Monitor` 类，你可能会认出 `ReaderWriterLockSlim` 方法名称中体现的惯用模式。每次线程进入一个状态时，它必须调用一个 `Enter...` 方法，每次离开该状态时，它必须调用一个相应的 `Exit...` 方法。此外，就像 `Monitor` 一样，`ReaderWriterLockSlim` 提供了允许你尝试进入锁而不会无限期阻塞的方法，例如 `TryEnterReadLock`、`TryEnterUpgradeableReadLock` 和 `TryEnterWriteLock`。每个 `Try...` 方法都允许你传入一个超时值，指示你愿意等待多长时间。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 349 页

第 12 章 ■ C# 中的线程处理

**349**

使用 `Monitor` 时的一般指导原则是不要直接使用 `Monitor`，而是通过 C# 的 `lock` 关键字间接使用。这样你就不必担心忘记调用 `Monitor.Exit`，也不必编写 `finally` 块来确保在所有情况下都调用 `Monitor.Exit`。不幸的是，没有等效的机制可以更轻松地使用 `ReaderWriterLockSlim` 进入和退出锁。请务必在完成锁操作后调用 `Exit...` 方法，并在 `finally` 块中调用它，以便即使在异常情况下也能被调用。

Mutex

`Mutex` 对象是一种更重的锁类型，可用于实现对资源的互斥访问。.NET Framework 支持两种类型的 `Mutex` 实现。如果创建时没有名称，你会得到一个所谓的本地互斥体。但是，如果你使用名称创建它，则该 `Mutex` 可在多个进程间使用，并通过 Win32 内核对象实现，这是最重的锁对象类型之一。我的意思是，当用于保护受保护资源免受多个线程访问时，它是最慢的并且开销最大。其他锁类型，例如 `ReaderWriterLock` 和 `Monitor` 类，严格限于在单个进程范围内使用。因此，为了效率，你应该只在确实需要跨多个进程同步执行或对某些资源的访问时才使用 `Mutex` 对象。

与其他高级同步对象一样，`Mutex` 是可重入的。当你的线程需要获取排他锁时，你调用 `WaitOne` 方法。像往常一样，你可以在等待 `Mutex` 对象时传入以毫秒为单位的超时值。如果等待成功，该方法返回 `true`；如果超时过期，则返回 `false`。一个线程可以根据需要多次调用 `WaitOne` 方法，只要它与相同数量的 `ReleaseMutex` 调用匹配即可。

由于你可以在多个进程间使用 `Mutex` 对象，因此每个进程都需要一种方法来标识该 `Mutex`。因此，你可以在创建 `Mutex` 实例时提供一个可选的名称。提供名称是另一个进程识别并打开该互斥体的最简单方法。由于所有 `Mutex` 名称都存在于整个操作系统的全局命名空间中，因此为互斥体提供一个足够唯一的名称非常重要，这样它就不会与其他应用程序创建的 `Mutex` 名称冲突。我建议使用基于 `GUIDGEN.exe` 生成的 GUID 字符串形式的名称。



■**注意** 我曾提到内核对象的名称在整个机器范围内是全局的。但如果你考虑 Windows 快速用户切换和终端服务，这个说法并不完全正确。在这些情况下，包含这些内核对象名称的命名空间会为每个登录用户创建实例。当你确实希望名称存在于全局命名空间时，可以在名称前加上特殊字符串“\Global”。更多信息请参考 Mark E. Russinovich 和 David A. Solomon 合著的《Microsoft Windows Internals, Fourth Edition: Microsoft Windows Server 2003, Windows XP, and Windows 2000》（Redmond, WA: Microsoft Press, 2004）。

如果 Mutex 对象的一切对于原生 Win32 开发者来说听起来非常熟悉，那是因为其底层机制实际上就是 Win32 Mutex 对象。事实上，你可以通过从 WaitHandle 基类继承的 SafeWaitHandle 属性获取实际的 OS 句柄。关于 WaitHandle 类，我将在“Win32 同步对象与 WaitHandle”一节中进一步讨论其优缺点。需要注意的是，由于你使用内核互斥体来实现 Mutex，每次操作或等待 Mutex 时都会发生到内核模式的转换。这种转换非常缓慢，如果你运行的是时间关键型代码，应尽量减少这种转换。

8733c12CMP5.qrk 10/16/07 6:34 PM Page 350

**350**

第 12 章 ■ C# 中的线程处理

■**提示** 尽可能避免使用内核模式对象来同步同一进程内的线程。

应优先使用更轻量级的机制，例如 Monitor 类或 Interlocked 类。当需要在多个进程之间有效同步线程时，你别无选择，只能使用内核对象。在我当前的测试机器上，一个简单测试显示，使用 Mutex 所花费的时间比 Interlocked 类多 44 倍以上，比 Monitor 类多 34 倍以上。

**信号量**

.NET Framework 通过 System.Threading.Semaphore 类支持信号量。它们用于允许可计数的线程数同时获取资源。每次线程通过 WaitOne 或任何其他 Wait...方法进入信号量时，信号量计数会递减。当拥有线程调用 Release 时，计数会递增。如果线程在计数为零时尝试进入信号量，它将阻塞，直到另一个线程调用 Release。当线程调用 Release 时，计数会递增。

与 Mutex 一样，创建信号量时，你可以选择是否提供一个名称供其他进程识别。如果创建时没有名称，你将得到一个仅在同一进程内有用的本地信号量。无论哪种方式，底层实现都使用 Win32 信号量内核对象。因此，它是一个非常重量级的同步对象，速度慢且效率低下。除非出于安全原因需要在多个进程之间同步访问，否则应优先使用本地信号量而非命名信号量。

请注意，线程可以递归地进入信号量。但是，它必须调用适当次数的 Release 来恢复信号量的可用计数。匹配 Wait...方法调用和后续 Release 调用的任务完全由你负责。没有任何机制阻止你过多地调用 Release。如果你这样做了，那么当另一个线程稍后调用 Release 时，它可能会尝试将计数推高到允许的限制之上，此时会抛出 SemaphoreFullException。这些错误很难发现，因为故障点与错误点是不连续的。

**事件**

在 .NET Framework 中，你可以使用两种类型来发出事件信号：ManualResetEvent 和 AutoResetEvent。与 Mutex 对象一样，这些事件对象直接映射到 Win32 事件对象。

如果你熟悉使用 Win32 事件，那么使用 .NET 事件对象会感到得心应手。

与 Mutex 对象类似，使用事件对象会导致缓慢的内核模式转换。当有人调用事件实例上的 Set 方法时，两种事件类型都会变为有信号状态。此时，等待该事件的线程将被释放。线程通过调用继承的 WaitHandle.WaitOne 方法来等待事件，这与等待 Mutex 变为有信号状态时调用的方法相同。

我谨慎地指出，当事件变为有信号状态时，一个等待线程会被释放。实际上，当事件变为有信号状态时，可能有多个线程被释放。这恰恰是 ManualResetEvent 和 AutoResetEvent 之间的区别。当 ManualResetEvent 变为有信号状态时，所有等待它的线程都会被释放。它会保持有信号状态，直到有人调用其 Reset 方法。如果在 ManualResetEvent 已经处于有信号状态时，任何线程调用 WaitOne，那么等待会立即成功完成。另一方面，AutoResetEvent 对象只释放一个等待线程，然后立即自动重置为无信号状态。你可以想象所有等待 AutoResetEvent 的线程都在一个队列中等待，当事件变为有信号状态时，只有队列中的第一个线程被释放。然而，尽管假设等待线程在队列中是有用的，

8733c12CMP5.qrk 10/16/07 6:34 PM Page 351

第 12 章 ■ C# 中的线程处理

**351**

你不能对哪个等待线程会首先被释放做出任何假设。基于这种行为，AutoResetEvent 也被称为*同步事件*。

使用 AutoResetEvent 类型，你可以实现一个简陋的线程池，其中多个线程等待 AutoResetEvent 信号，以被告知有工作可用。当新的工作项被添加到工作队列时，事件被触发以释放其中一个等待线程。以这种方式实现线程池效率不高，并且会带来一些问题。例如，当所有线程都忙碌且工作项被推入队列时，处理起来会变得棘手，特别是如果只允许一个线程完成一个工作项然后返回等待队列。如果所有线程都忙碌，并且在此期间有五个工作项排队，事件将被触发，但没有线程在等待。第一个返回等待队列的线程一旦调用 WaitOne 就会被释放，但其他线程不会，即使队列中还有四个工作项。解决这个问题的一个方法是不允许在所有线程忙碌时排队工作项。这实际上不是一个解决方案，因为它将部分同步逻辑推迟到尝试排队工作项的线程，迫使它针对排队工作项的失败尝试做出适当的反应。实际上，创建一个高效的线程池至少可以说是一件棘手的事情。因此，我建议你在尝试这样的壮举之前，先使用 ThreadPool 类。我将在“使用 ThreadPool”一节中详细讨论 ThreadPool 类。

由于 .NET 事件对象基于 Win32 事件对象，你可以使用它们在多个进程之间同步执行。与 Mutex 一样，由于涉及内核模式转换，它们也比替代方案（如 Monitor 类）效率更低。然而，ManualResetEvent 和 AutoResetEvent 的创建者并没有像 Mutex 对象那样在其构造函数中暴露命名事件对象的能力。因此，如果你需要创建命名事件，应改用 EventWaitHandle 类。

**Win32 同步对象与 WaitHandle**

在前两节中，我介绍了 Mutex、ManualResetEvent 和 AutoResetEvent 对象。

这些类型中的每一个都派生自 WaitHandle，这是一种通用机制，你可以在



.NET Framework 可用于管理任何可等待的 Win32 同步对象。这不仅仅包括事件和互斥体。无论你如何获取 Win32 对象句柄，都可以使用 WaitHandle 对象来管理它。我倾向于使用*管理*一词，而非*封装*，因为 WaitHandle 类在封装方面做得并不出色，其设计初衷也并非如此。它仅仅是一个包装器，旨在帮助你在处理操作系统句柄时，避免通过 P/Invoke 层进行大量对 Win32 的直接调用。

■**注意** 请花些时间理解何时以及如何使用 WaitHandle，因为许多 API 尚未映射到 .NET Framework 中，而且其中很多可能永远不会被映射。

我已经讨论过用于等待对象变为已终止状态的 WaitOne 方法。然而，WaitHandle 类提供了两个便捷的静态方法，可用于等待多个对象。第一个是 WaitHandle.WaitAny。你向其传递一个 WaitHandle 对象数组，当其中任何一个对象变为已终止状态时，WaitAny 方法会返回一个整数索引，指向数组中那个已终止的对象。另一个方法是 WaitHandle.WaitAll，可以想象，它会在所有对象都变为已终止状态后才返回。这两个方法都定义了接受超时值的重载。在调用 WaitAny 超时的情况下，返回值将等于 WaitHandle.WaitTimeout 常量。在调用 WaitAll 的情况下，会返回一个布尔值，如果所有对象都已终止则返回 true，如果等待超时则返回 false。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 352 页

**352**

第 12 章 ■ C# 中的线程处理

在 EventWaitHandle 类出现之前，为了获取一个命名事件，你必须先创建底层的 Win32 对象，然后用 WaitHandle 包装它，如下例所示：

using System;

using System.Threading;

using System.Runtime.InteropServices;

using System.ComponentModel;

using Microsoft.Win32.SafeHandles;

public class NamedEventCreator

{

[DllImport( "KERNEL32.DLL", EntryPoint="CreateEventW", SetLastError=true )]

private static extern SafeWaitHandle CreateEvent(

IntPtr lpEventAttributes,

bool bManualReset,

bool bInitialState,

string lpName );

public const int INVALID_HANDLE_VALUE = -1;

public static AutoResetEvent CreateAutoResetEvent(

bool initialState,

string name ) {

// 创建命名事件。
SafeWaitHandle rawEvent = CreateEvent( IntPtr.Zero,

false,

false,

name );

if( rawEvent.IsInvalid ) {

throw new Win32Exception(

Marshal.GetLastWin32Error() );

}

// 基于此句柄创建托管事件类型。
AutoResetEvent autoEvent = new AutoResetEvent( false );

// 在将其与命名句柄交换之前，必须清理 autoEvent 中当前的句柄。
autoEvent.SafeWaitHandle = rawEvent;

return autoEvent;

}

}

这里我使用了 P/Invoke 层来调用底层的 Win32 CreateEventW 函数以创建一个命名事件。此示例中有几点值得注意。例如，我完全忽略了句柄安全性，这与 .NET Framework 标准库中其他类的做法类似。

因此，CreateEvent 的第一个参数是 IntPtr.Zero，这是向 Win32 传递 NULL 指针的最佳方式。注意，你可以通过测试 SafeWaitHandle 上的 IsInvalid 属性来检测事件创建的成功或失败。当检测到此值时，你会抛出一个 Win32Exception 类型的异常。然后，你创建一个新的 AutoResetEvent 来包装刚刚创建的原始句柄。

WaitHandle 公开了一个名为 SafeWaitHandle 的属性，通过它你可以修改任何 WaitHandle 派生类型底层的 Win32 句柄。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 353 页

第 12 章 ■ C# 中的线程处理

**353**

■**注意** 你可能在文档中注意到了旧的 Handle 属性。你应该避免使用此属性，因为用一个新的内核句柄重新赋值它不会关闭之前的句柄，除非你自己关闭，否则会导致资源泄漏。你应该改用 SafeHandle 派生类型。SafeHandle 类型还使用约束执行区域来防止在发生异步异常（如 ThreadAbortException）时出现资源泄漏。你可以在第 7 章中阅读更多关于约束执行区域的内容。

在前面的示例中，你可以看到我将 CreateEvent 方法声明为返回 SafeWaitHandle。

虽然从 SafeWaitHandle 的文档中看不出来，但它有一个私有的默认构造函数，P/Invoke 层能够使用它来创建和初始化此类的实例。

请务必查看 Microsoft.Win32.SafeHandles 命名空间中的其他 SafeHandle 派生类型。具体来说，.NET 2.0 Framework 引入了 SafeHandleMinusOneIsInvalid 和 SafeHandleZeroOrMinusOneIsInvalid，以便于在定义你自己的基于 Win32 的 SafeWaitHandle 派生类时使用。

请注意，WaitHandle 类型实现了 IDisposable 接口。因此，在代码中使用 WaitHandle 实例或任何派生自它的类（如 Mutex、AutoResetEvent 和 ManualResetEvent）的实例时，你应该明智地使用 using 关键字。

使用 WaitHandle 对象及其派生类型对象时，你需要注意的最后一件事是：当托管线程通过 WaitHandle 的方法阻塞时，你无法及时中止或中断它们。由于在托管线程下运行的实际操作系统线程在操作系统内部被阻塞（因此处于托管执行环境之外），它只能在其重新进入托管环境时才能被中止或中断。

因此，如果你在这些线程上调用 Abort 或 Interrupt，该操作将被挂起，直到线程在操作系统级别完成等待。当你在托管线程中使用 WaitHandle 对象进行阻塞时，你需要意识到这一点。

**使用 ThreadPool**

线程池非常适合那些定期以异步方式执行小工作单元的系统。一个很好的例子是 Web 服务器或任何其他在端口上监听请求的服务器。当请求到来时，一个新线程被分配处理该请求。服务器通过在多线程中处理这些请求来实现高并发和最佳利用率。通常，计算机上最慢的操作是 I/O 操作。与处理器及其访问内存的能力相比，硬盘驱动器等存储设备非常慢。因此，为了最佳地利用系统，你希望在等待另一个线程中的 I/O 操作完成时，开始处理其他工作项。创建一个线程池来管理这样的系统是一项艰巨的任务，充满了许多细节和陷阱。然而，.NET 环境通过 ThreadPool 类公开了一个预构建、即用型的线程池。

ThreadPool 类与 Monitor 和 Interlocked 类类似，你实际上无法创建 ThreadPool 类的实例。相反，你使用 ThreadPool 类的静态方法来管理每个进程在 CLR 中默认获得的线程池。事实上，你甚至不必担心创建线程池。它会在首次使用时被创建。如果你在 Win32 世界中使用过线程池（无论是通过 Windows 2000 中引入的系统线程池，还是通过 I/O 完成端口），你会注意到 .NET 线程池本质上是同一个东西，只是在其上放置了一个托管接口。

要将工作项排入线程池，你只需调用 ThreadPool.QueueUserWorkItem，并向其传递一个 WaitCallback 委托的实例。线程池会在你的进程首次

8733c12CMP5.qrk 10/16/07 6:34 PM 第 354 页

**354**



第 12 章 ■ C# 中的线程

调用此函数。通过 `WaitCallback` 委托调用的回调方法接受一个对 `System.Object` 的引用，并返回 `void` 类型。该对象引用是一个可选的上下文对象，调用者可以将其提供给 `QueueUserWorkItem` 的重载版本。如果不提供上下文，则上下文引用将为 `null`。工作项入队后，线程池中的某个线程会在其可用时立即执行回调。工作项一旦入队，除非有线程完成该工作项，否则无法从队列中移除。因此，如果需要取消某个工作项，必须设计一种方式，让回调在调用时知晓应不执行任何操作。

线程池经过调优，能以最高效的方式处理机器上的工作项。它使用一种基于系统可用 CPU 数量的算法来确定池中应创建的线程数。然而，即使计算出应创建的线程数，线程池有时也可能包含比最初计算更多的线程。例如，假设算法决定线程池应包含四个线程。然后，假设服务器收到四个访问后端数据库的请求，这些请求需要一些时间。如果在此期间有第五个请求到达，则没有可用线程来分派该工作项。更糟的是，这四个繁忙线程只是闲置等待 I/O 完成。为了保持系统以峰值性能运行，线程池在得知所有其他线程都处于阻塞状态时，实际上会创建另一个线程。当所有工作项都完成且系统再次进入稳定状态后，线程池会终止像这样创建的任何额外线程。尽管无法轻松控制线程池中的线程数量，但可以通过调用 `GetMinThreads` 和 `SetMinThreads` 轻松控制池中等待工作的空闲线程的最小数量。

如果你计划直接处理线程池，我强烈建议你阅读 MSDN 文档中关于 `System.Threading.ThreadPool` 静态方法的详细信息。实际上，你很少需要直接将工作项插入线程池。还有另一种更优雅的方式进入线程池，即通过委托和异步过程调用，我将在下一节中介绍。

**异步方法调用**

虽然可以通过 `ThreadPool` 类直接管理放入线程池的工作项，但更常用的使用线程池的方式是通过异步委托调用。当你声明一个委托时，CLR 会为你定义一个派生自 `System.MulticastDelegate` 的类。其中定义的方法之一是 `Invoke` 方法，它采用与委托定义完全相同的函数签名。当然，C# 语言提供了调用 `Invoke` 方法的语法快捷方式。实际上，在 C# 中无法显式调用 `Invoke` 方法。但除了 `Invoke` 之外，CLR 还定义了两个方法 `BeginInvoke` 和 `EndInvoke`，它们是整个 CLR 中使用的异步处理模式的核心。此模式类似于本章前面介绍的 IOU 模式。

基本思想可能从方法名称中就能看出。当你在委托上调用 `BeginInvoke` 方法时，操作会被挂起，以便在另一个线程中完成。当你调用 `EndInvoke` 方法时，操作的结果会返回给你。如果在调用 `EndInvoke` 时操作尚未完成，则调用线程会阻塞，直到操作完成。让我们看一个简短示例，展示使用中的通用模式。假设你有一个计算年度税款的方法，并且你想异步调用它，因为它可能需要相当长的时间：

```csharp
using System;
using System.Threading;

public class EntryPoint
{
    // 为异步调用声明委托。
    private delegate Decimal ComputeTaxesDelegate( int year );

    // 计算税款的方法。
    private static Decimal ComputeTaxes( int year ) {
        Console.WriteLine( "Computing taxes in thread {0}", Thread.CurrentThread.GetHashCode() );
        // 这里是长时间计算的地方。
        Thread.Sleep( 6000 );
        // 你欠政府的钱。
        return 4356.98M;
    }

    static void Main() {
        // 通过创建委托并调用它来进行异步调用。
        ComputeTaxesDelegate work =
            new ComputeTaxesDelegate( EntryPoint.ComputeTaxes );
        IAsyncResult pendingOp = work.BeginInvoke( 2004,
                                                    null,
                                                    null );
        // 做一些其他有用的工作。
        Thread.Sleep( 3000 );

        // 完成异步调用。
        Console.WriteLine( "Waiting for operation to complete." );
        Decimal result = work.EndInvoke( pendingOp );
        Console.WriteLine( "Taxes owed: {0}", result );
    }
}
```

你首先会注意到，该模式中 `BeginInvoke` 方法的签名与 `Invoke` 方法不匹配。这是因为你需要某种方式来标识通过调用 `BeginInvoke` 挂起的特定工作项。因此，`BeginInvoke` 返回一个对实现 `IAsyncResult` 接口的对象的引用。这个对象就像一个令牌，你可以持有它来标识正在进行的工作项。通过 `IAsyncResult` 接口的方法，你可以检查操作的状态，例如是否已完成。稍后我将更详细地讨论这个接口，以及添加到 `BeginInvoke` 方法声明末尾的两个额外参数（我传入了 `null`）。当请求操作的线程最终准备好获取结果时，它会在委托上调用 `EndInvoke`。但是，由于该方法必须有一种方式来标识要获取结果的异步操作，因此你必须传入从 `BeginInvoke` 方法返回的对象。在此示例中，你会注意到随着操作完成，对 `EndInvoke` 的调用会阻塞一段时间。

■**注意** 如果在委托的目标代码在线程池中异步运行时生成了异常，则当发起线程调用 `EndInvoke` 时会重新抛出该异常。

委托实现的 IOU 异步模式的美妙之处在于，被调用的代码甚至不需要知道它正在被异步调用。当然，如果一个方法在设计时从未考虑过异步，并且它访问系统中其他方法也访问的数据而不使用任何同步机制，那么异步调用它很少是实用的。尽管如此，CLR 生成的委托以及每个进程的线程池已经减轻了围绕该方法创建异步调用基础设施的麻烦。此外，异步操作的发起者甚至不需要知道异步行为是如何实现的。

现在让我们更仔细地看看从 `BeginInvoke` 方法返回的对象的 `IAsyncResult` 接口。该接口声明如下：

```csharp
public interface IAsyncResult
{
    Object AsyncState { get; }
    WaitHandle AsyncWaitHandle { get; }
    bool CompletedSynchronously { get; }
    bool IsCompleted { get; }
}
```

在前面的示例中，我选择通过调用 `EndInvoke` 来等待计算完成。我也可以先等待 `IAsyncResult.AsyncWaitHandle` 属性返回的 `WaitHandle`，然后再调用 `EndInvoke`。在这种情况下，最终结果是一样的。然而，`IAsyncResult` 接口公开了 `WaitHandle`，这使得系统中的多个线程可以在需要时等待这一个操作完成。



另外两个属性允许你查询操作是否已完成。`IsCompleted` 属性直接返回一个布尔值来表示这一事实。你可以构建一个轮询循环来反复检查这个标志。然而，这比在 `WaitHandle` 上等待要低效得多。不过，如果你需要，它仍然可用。另一个布尔属性是 `CompletedSynchronously`。.NET Framework 中的异步处理模式提供了一种选项，即对 `BeginInvoke` 的调用实际上可以选择同步而非异步地处理工作。`CompletedSynchronously` 属性允许你判断是否发生了这种情况。按照当前的实现，当委托被异步调用时，CLR 永远不会这样做，但这随时可能改变。然而，由于建议你在设计任何可以异步调用的类型时都应用这种相同的异步模式，因此该功能被内置到了模式中。例如，假设你有一个类，其中支持一个用于同步处理通用操作的方法。如果其中一个操作只是返回该类的版本号，那么你知道该操作可以快速完成，并且你可以选择同步执行它。

最后，`IAsyncResult` 的 `AsyncState` 属性允许你将任何类型的特定上下文数据附加到异步调用中。这是 `BeginInvoke` 签名末尾添加的额外两个参数中的最后一个。在我之前的示例中，我传入了 `null`，因为我不需要使用它。

尽管我选择通过调用 `EndInvoke` 来获取操作的结果，但我也可以选择通过回调来获得通知。请考虑对之前示例的以下修改：

```csharp
using System;
using System.Threading;

public class EntryPoint
{
    // 声明用于异步调用的委托。
    private delegate Decimal ComputeTaxesDelegate( int year );

    // 计算税款的函数。
    private static Decimal ComputeTaxes( int year ) {
        Console.WriteLine( "Computing taxes in thread {0}", Thread.CurrentThread.GetHashCode() );
        // 这里是长时间计算发生的地方。
        Thread.Sleep( 6000 );
        // 你欠政府的钱。
        return 4356.98M;
    }

    private static void TaxesComputed( IAsyncResult ar ) {
        // 现在获取结果。
        ComputeTaxesDelegate work =
            (ComputeTaxesDelegate) ar.AsyncState;
        Decimal result = work.EndInvoke( ar );
        Console.WriteLine( "Taxes owed: {0}", result );
    }

    static void Main() {
        // 通过创建委托并调用它来进行异步调用。
        ComputeTaxesDelegate work =
            new ComputeTaxesDelegate( EntryPoint.ComputeTaxes );
        work.BeginInvoke( 2004,
                         new AsyncCallback(
                             EntryPoint.TaxesComputed),
                         work );
        // 做一些其他有用的工作。
        Thread.Sleep( 3000 );
        Console.WriteLine( "Waiting for operation to complete." );
        Thread.Sleep( 4000 );
    }
}
```

现在，我没有从调用 `BeginInvoke` 的线程中调用 `EndInvoke`，而是请求线程池通过我作为 `BeginInvoke` 倒数第二个参数传入的 `AsyncCallback` 委托实例来调用 `TaxesComputed` 方法。使用回调来处理结果完善了异步处理模式，它允许启动操作的线程继续工作，而无需显式等待工作线程。请注意，`TaxesComputed` 回调方法仍然必须调用 `EndInvoke` 来获取异步调用的结果。然而，为了做到这一点，它必须拥有一个委托实例。这就是 `IAsyncResult.AsyncState` 上下文对象的用武之地。在我的示例中，我通过将委托作为最后一个参数传递给 `BeginInvoke`，将其初始化为指向该委托。调用 `BeginInvoke` 的主线程不需要该调用返回的对象，因为它从不主动轮询操作的状态，也不显式等待操作完成。在 `Main` 方法末尾添加的睡眠是为了示例的需要。请记住，线程池中的所有线程都作为后台线程运行。因此，如果你此时不等待，进程会在操作完成之前很久就退出。如果你需要在后台线程中执行异步工作，最好创建一个实现 `BeginInvoke`/`EndInvoke` 异步模式的新类，并使用前台线程来完成工作。切勿通过当前线程的 `IsBackground` 属性更改线程池中线程的后台状态。即使你尝试这样做，也会发现它没有任何效果。

■**注意** 重要的是要认识到，当你的异步代码正在执行以及回调正在执行时，你是在一个任意的线程上下文中运行。你不能对哪个线程正在运行你的代码做出任何假设。在许多方面，这种技术类似于 Windows 平台上的驱动程序开发。

使用回调来处理工作项的完成在创建处理传入请求的服务器进程时非常方便。例如，假设你有一个进程在特定的 TCP/IP 端口上监听传入请求。当它收到一个请求时，它会用请求的信息进行回复。为了实现高利用率，你肯定希望将这些操作异步挂起。请考虑以下示例，该示例在端口 1234 上监听，当它收到任何内容时，只需回复“Hello World!”：

```csharp
using System;
using System.Text;
using System.Threading;
using System.Net;
using System.Net.Sockets;

public class EntryPoint {
    private const int CONNECT_QUEUE_LENGTH = 4;
    private const int LISTEN_PORT = 1234;

    static void ListenForRequests() {
        Socket listenSock =
            new Socket( AddressFamily.InterNetwork,
                        SocketType.Stream,
                        ProtocolType.Tcp );
        listenSock.Bind( new IPEndPoint(IPAddress.Any,
                                        LISTEN_PORT) );
        listenSock.Listen( CONNECT_QUEUE_LENGTH );

        while( true ) {
            using( Socket newConnection = listenSock.Accept() ) {
                // 发送数据。
                byte[] msg =
                    Encoding.UTF8.GetBytes( "Hello World!" );
                newConnection.Send( msg, SocketFlags.None );
            }
        }
    }

    static void Main() {
        // 启动监听线程。
        Thread listener = new Thread(
            new ThreadStart(
                EntryPoint.ListenForRequests) );
        listener.IsBackground = true;
        listener.Start();

        Console.WriteLine( "Press <enter> to quit" );
        Console.ReadLine();
    }
}
```



此示例创建了一个额外线程，该线程仅循环监听传入连接并在连接到达时立即处理。这种方法存在诸多问题。首先，只有一个线程处理传入连接。如果连接以高速率涌入，该线程将迅速不堪重负。想象一下一个每秒可能处理数千个请求的 Web 服务器。实际上，`Socket`类实现了.NET 框架的异步调用模式。利用该模式，你可以通过使用线程池来处理传入请求，从而使服务器性能有所提升，如下所示：

8733c12CMP5.qrk 10/16/07 6:34 PM 第 359 页

第 12 章 ■ C#中的线程

**359**

```csharp
using System;
using System.Text;
using System.Threading;
using System.Net;
using System.Net.Sockets;

public class EntryPoint {
    private const int CONNECT_QUEUE_LENGTH = 4;
    private const int LISTEN_PORT = 1234;

    static void ListenForRequests() {
        Socket listenSock =
            new Socket( AddressFamily.InterNetwork,
                        SocketType.Stream,
                        ProtocolType.Tcp );
        listenSock.Bind( new IPEndPoint(IPAddress.Any,
                                        LISTEN_PORT) );
        listenSock.Listen( CONNECT_QUEUE_LENGTH );

        while( true ) {
            **Socket newConnection = listenSock.Accept();**
            byte[] msg = Encoding.UTF8.GetBytes( "Hello World!" );
            **newConnection.BeginSend( msg,
                                     0, msg.Length,
                                     SocketFlags.None,
                                     null, null );**
        }
    }

    static void Main() {
        // 启动监听线程。
        Thread listener = new Thread(
            new ThreadStart(
                EntryPoint.ListenForRequests) );
        listener.IsBackground = true;
        listener.Start();

        Console.WriteLine( "Press <enter> to quit" );
        Console.ReadLine();
    }
}
```

服务器效率略有提升，因为它现在从线程池中的线程向传入连接发送数据。此代码还演示了使用异步模式时的“发射后不管”策略。调用者既不关心实现`IAsyncResult`的返回对象，也不关心设置工作完成时调用的回调方法。这种“发射后不管”的调用是提升服务器效率的一次勇敢尝试。然而，结果并不令人满意，因为服务器先前版本中的`using`语句消失了。`Socket`没有及时关闭，远程连接一直保持打开状态，直到垃圾回收器（GC）最终回收`Socket`对象。因此，异步调用需要包含一个回调来关闭连接。让监听线程等待`EndSend`方法是没有意义的，因为那样会让你回到之前效率低下的困境。

8733c12CMP5.qrk 10/16/07 6:34 PM 第 360 页

**360**

第 12 章 ■ C#中的线程

■**注意** 当你从启动异步操作中获取一个实现`IAsyncResult`的对象时，该对象必须实现`IAsyncResult.AsyncWaitHandle`属性，以允许用户获取一个可等待的句柄。对于`Socket`，返回的是`OverlappedAsyncResult`的实例。该类最终派生自`System.Net.LazyAsyncResult`。它实际上不会创建等待事件，直到有人通过`IAsyncResult.AsyncWaitHandle`属性访问它。这种延迟创建避免了创建大多数时候未使用的锁对象的负担。此外，`OverlappedAsyncResult`对象有责任在使用完操作系统句柄后将其关闭。

然而，在讨论回调之前，先考虑一下监听线程。它所做的只是循环监听传入请求。如果服务器也使用线程池来处理监听，效率不是更高吗？当然会！那么，现在让我展示一个全新改进的、充分利用进程线程池的“Hello World!”服务器：

```csharp
using System;
using System.Text;
using System.Threading;
using System.Net;
using System.Net.Sockets;

public class EntryPoint {
    private const int CONNECT_QUEUE_LENGTH = 4;
    private const int LISTEN_PORT = 1234;
    private const int MAX_CONNECTION_HANDLERS = 4;

    private static void HandleConnection( IAsyncResult ar ) {
        Socket listener = (Socket) ar.AsyncState;
        Socket newConnection = listener.EndAccept( ar );

        byte[] msg = Encoding.UTF8.GetBytes( "Hello World!" );
        newConnection.BeginSend( msg,
                                 0, msg.Length,
                                 SocketFlags.None,
                                 new AsyncCallback(
                                     EntryPoint.CloseConnection),
                                 newConnection );

        // 现在排队另一个接受操作。
        listener.BeginAccept(
            new AsyncCallback(EntryPoint.HandleConnection),
            listener );
    }

    static void CloseConnection( IAsyncResult ar ) {
        Socket theSocket = (Socket) ar.AsyncState;
        theSocket.Close();
    }

    static void Main() {
        Socket listenSock =
            new Socket( AddressFamily.InterNetwork,
                        SocketType.Stream,
                        ProtocolType.Tcp );
        listenSock.Bind( new IPEndPoint(IPAddress.Any,
                                        LISTEN_PORT) );
```

8733c12CMP5.qrk 10/16/07 6:34 PM 第 361 页

第 12 章 ■ C#中的线程

**361**

```csharp
        listenSock.Listen( CONNECT_QUEUE_LENGTH );

        // 挂起连接处理器。
        for( int i = 0; i < MAX_CONNECTION_HANDLERS; ++i ) {
            listenSock.BeginAccept(
                new AsyncCallback(EntryPoint.HandleConnection),
                listenSock );
        }

        Console.WriteLine( "Press <enter> to quit" );
        Console.ReadLine();
    }
}
```

现在，“Hello World”服务器充分利用了进程线程池，能够以最佳并发性处理传入的客户端请求。顺便提一下，使用内置的 Windows Telnet 客户端测试连接相当简单。只需从命令提示符或“开始 ➤ 运行”对话框中运行 Telnet，然后在提示符下输入以下命令，连接到本地机器上的端口 1234，同时服务器进程在另一个命令窗口中运行：

```
Microsoft Telnet> open 127.0.0.1 1234
```

**定时器**

线程池的另一个入口点是`System.Threading`命名空间中的`Timer`对象。顾名思义，你可以安排线程池在特定时间以及按固定间隔调用委托。让我们看一个如何使用`Timer`对象的示例：

```csharp
using System;
using System.Threading;

public class EntryPoint
{
    private static void TimerProc( object state ) {
        Console.WriteLine( "The current time is {0} on thread {1}",
                           DateTime.Now,
                           Thread.CurrentThread.GetHashCode() );
        Thread.Sleep( 3000 );
    }

    static void Main() {
        Console.WriteLine( "Press <enter> when finished\n\n" );
        Timer myTimer =
            new Timer( new TimerCallback(EntryPoint.TimerProc),
                       null,
                       0,
                       2000 );
        Console.ReadLine();
        myTimer.Dispose();
    }
}
```

创建定时器时，必须为其提供一个在指定时间调用的委托。因此，我创建了一个指向静态`TimerProc`方法的`TimerCallback`委托。`Timer`构造函数的第二个参数是一个可以传入的任意状态对象。当定时器回调被调用时，此状态对象会传递给定时器回调。在我的示例中，我不需要状态对象，所以只传递了`null`。构造函数的最后两个参数定义了回调何时被调用。倒数第二个参数指示定时器应首次触发的时间。在我的示例中，我传递了`0`，表示应立即触发。最后一个参数是回调被调用的周期。在我的示例中，我要求周期为两秒。如果你不希望定时器被周期性地调用，请将`Timeout.Infinite`作为最后一个参数传递。最后，要关闭定时器，只需调用其`Dispose`方法。



在我的示例中，你可能会好奇为什么我在 `TimerProc` 方法内部调用了 Sleep。这只是为了说明一点：任意线程都会调用 `TimerProc`。因此，任何因你的 `TimerCallback` 委托而执行的代码都必须是线程安全的。在我的示例中，线程池中第一个调用 `TimerProc` 的线程休眠时间超过了下一个超时时间，因此线程池在两秒后在另一个线程上调用了 `TimerProc` 方法，正如你在生成的输出中所见。如果你在 `TimerProc` 中增加休眠时间，确实可能会给线程池带来压力。

■**注意** 如果你曾经使用过 `System.Windows.Forms` 命名空间中的 `Timer` 类，你必须意识到它与 `System.Threading` 命名空间中的 `Timer` 类完全不同。首先，`Forms.Timer` 基于 Win32 Windows 消息机制——即 `WM_TIMER` 消息。`Forms.Timer` 的一个便利特性是，其定时器回调始终在同一线程上调用。然而，这之所以能够实现，唯一的前提是该定时器所属的 UI 线程拥有一个底层的 UI 消息泵。如果消息泵停滞，`Forms.Timer` 的回调也会随之停滞。因此，从某种意义上说，`Threading.Timer` 更强大，因为它不受此依赖关系的影响。但缺点是，你必须以线程安全的方式编写 `Threading.Timer` 的回调代码。

**总结**

在本章中，我介绍了 .NET 环境中托管线程的复杂性。我涵盖了用于管理线程间同步的各种机制，包括 `Interlocked`、`Monitor`、`AutoResetEvent`、`ManualResetEvent`、基于 `WaitHandle` 的对象等。接着，我描述了 IOU 模式以及 .NET Framework 如何广泛使用它来异步完成工作。该讨论围绕 CLR 基于 Windows 线程池实现来使用 `ThreadPool` 展开。

线程处理总是会增加应用程序的复杂性。然而，如果使用得当，它可以使应用程序对用户命令的响应更迅速，效率更高。尽管多线程开发存在陷阱，但 .NET Framework 和 CLR 在大多数情况下缓解了其中许多风险，并提供了一个模型，使你免受操作系统复杂性的困扰。例如，即使在 Windows 操作系统中添加了通用实现之后，线程池的实现也一直很困难。.NET 环境不仅在你的代码和 Windows 线程池的复杂性之间提供了一个良好的缓冲层，而且还允许你的代码在实现 .NET Framework 的其他平台上运行，例如在 Linux 上运行的 Mono 运行时。如果你理解 .NET 运行时提供的线程处理设施的细节，并且熟悉本章所涵盖的多线程同步技术，那么你就能很好地开发出高效的多线程应用程序。

在下一章中，我将探讨 C# 类型的规范形式。我将研究你在使用 C# 为 .NET Framework 设计任何类型时应该问自己的问题清单。

8733c13CMP4.qrk 10/8/07 9:15 PM Page 363

**9**

第 13 章

探寻 C# 规范形式

**许**多面向对象语言（包括 C#）都没有提供任何强制开发者设计出良好软件的措施。使用 C++ 实现面向对象设计时，这一点体现得最为明显。C# 比 C++ 稍微结构化一些；例如，你不能在已定义类型上下文之外创建自由的静态函数。尽管如此，C# 并不会强制你创建遵循良好软件设计公认实践的软件。

C++ 社区很快识别出一些规范形式，这些形式对于设计满足特定目的的类型非常有用。实际上，这些规范形式只是你在设计新类时可以使用的清单或配方。飞行员在让飞机退出登机口之前，必须经过严格的检查清单。本章的目标就是识别出在 C# 世界中创建健壮类型的此类清单。

当你探索这些清单时，需要考虑你正在创建的新类型的对象需要哪些行为。例如，你的新类型是否可克隆？换句话说，它能否被复制？如果你的新类型实例被放入集合中，它们能否被排序？比较该对象类型的两个引用是否相等意味着什么？换句话说，你是想知道两个引用是否指向同一个实例？还是想知道所引用的两个实例是否具有完全相同的状态？这些就是你在创建新类型时应该问自己的问题类型。

■**注意** 本章篇幅较长，但将如此多有用且相关的信息集中在一起非常重要。

总体而言，本章分为两部分。第一部分涵盖引用类型，第二部分涵盖值类型。我先详细讨论引用类型，因为某些内容同时适用于引用类型和值类型。最后，本章以设计新类型时需遵循的两个清单作为结尾。

**引用类型规范形式**

首先，让我们探讨 C# 中引用类型的规范形式。在 C# 中，对象存在于托管堆上，并通过包含对它们的引用的值类型进行访问。

**364**

第 13 章 ■ 探寻 C# 规范形式

■**注意** 用 C++ 的术语来说，你可以设想一个类似的系统，其中所有对象都使用 new 动态创建，并且你只能通过 new 返回的指针来引用它们。这基本上就是 CLR 中发生的事情，只不过 CLR 会跟踪所有这些“指针”或引用，并且它知道堆上的对象何时不再有引用指向它们，从而知道何时可以销毁它们。

更具体地说，请考虑这一点：多年来，C++ 社区利用了大量依赖于栈来帮助管理资源的惯用法。如果你在栈上创建 C++ 对象，那么编译器将确保在适当的时间调用对象的构造函数和析构函数，从而为你提供一个可控的点来放置资源清理代码。这里主要的惯用法称为资源获取即初始化（RAII），它在 C++ 以及任何其他具有确定性对象销毁机制的面向对象语言中被广泛使用。基本上，该惯用法背后的思想是：任何需要分配的资源都在构造函数体中获取，而资源的释放则在匹配的析构函数中进行。这个惯用法如此根深蒂固，以至于为了编写健壮、异常安全且异常中立的 C++ 代码，你必须广泛使用此惯用法，并将几乎每一次 new 和 delete 的使用都包含在构造函数和析构函数中。在 C# 领域，这个惯用法并不容易实现，因为 C# 的析构函数不是确定性的。因此，你必须以不同的方式来解决此惯用法所解决的问题，正如本节所讨论的。

**默认将类设为 sealed**



当你创建一个新类时，我坚信你应该自动将其标记为 `sealed`，并且只有在你能想到一个确凿的理由，证明有人需要从你的类派生时，才移除 `sealed` 关键字。为什么不反过来，默认让类不密封，只在你知道有人不应该从它派生时才将其密封呢？因为如果你没有采取特定的设计措施来支持继承，就无法预测别人会如何尝试从你的类派生。多年来，我见过许多设计，其中有人试图从一个从未打算被派生的类派生。例如，在一个良好的设计中，没有虚方法的类通常不打算被派生。缺少虚方法很可能表明该类的作者没有考虑过是否有人会想要继承该类型，并且可能本应将类标记为 `sealed`。如果你的类没有密封，并且你打算允许其他人继承它，请务必包含充分的文档，以便从你的类派生的人不会搬起石头砸自己的脚。

■**注意** 尽管你可能尽力创建不言自明的基类，但只要其中至少有一个可重写的虚方法，就几乎不可能避免为它们编写文档。继续阅读以了解原因。

即使那些确实包含虚方法并且有意被派生的类也可能存在问题。例如，如果你从一个提供了虚方法 `DoSomething` 的类派生，并希望通过重写它来扩展该方法，那么你需要在重写中调用基类版本吗？如果需要，你是在完成派生工作之前还是之后调用它？顺序重要吗？

如果基类中声明了受保护字段，那么顺序可能确实重要。1 如果你没有关于所派生类的非常好的文档，你可能永远无法知道这些问题的答案。在 1. 在第 4 章中，我讨论了封装及其在面向对象设计中的重要性。需要注意的是，受保护字段破坏了封装。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 365 页

第 13 章 ■ 寻找 C# 规范形式

**365**

事实上，这就是为什么在设计时，通过包含进行扩展通常比通过继承进行扩展更灵活、更强大的原因之一。通过包含进行扩展是动态的，并在运行时执行，而基于继承的扩展则更具限制性，因为它是静态的并在编译时绑定。更好的是，即使你想要扩展的类被标记为 `sealed`，你也可以进行基于包含的扩展。

除非你能想出一个非常好的理由，说明你的类应该作为基类，否则请将其标记为 `sealed`。否则，请准备好提供非常详细的文档，说明如何最好地从你的类派生。我保证你可以使用接口继承结合包含，而不是实现（类）继承，来设计出能够完成相同工作的不同方案。既然如此，几乎没有任何理由不将你设计的大多数类标记为 `sealed`。不要误解：我并不是说所有继承都是不好的。相反，如果使用得当，它非常有用。不幸的是，它被严重滥用了。与浅而平的层次结构树相比，深层次结构树通常是需要重新考虑设计的常见迹象。

■**注意** 当从具有虚方法的其他类派生的叶类被标记为 `sealed`，或者单个重写方法被标记为 `sealed` 时，运行时可以将对这些方法的调用转换为非虚调用，因为这些方法不可能存在更多派生实现。自然，这是一种性能提升。

**使用非虚接口（NVI）模式**

很多时候，当你专门设计一个能够在层次结构中充当基类的类时，你会声明虚方法，以便派生类可以修改行为。这种基类的初版可能如下所示：

```csharp
using System;

public class Base
{
    public virtual void DoWork() {
        Console.WriteLine( "Base.DoWork()" );
    }
}

public class Derived : Base
{
    public override void DoWork() {
        Console.WriteLine( "Derived.DoWork()" );
    }
}

public class EntryPoint
{
    static void Main() {
        Base b = new Derived();
        b.DoWork();
    }
}
```

毫不奇怪，该示例的输出如下：`Derived.DoWork()`

8733c13CMP4.qrk 10/8/07 9:15 PM 第 366 页

**366**

第 13 章 ■ 寻找 C# 规范形式

然而，这个设计可以更健壮一些。想象一下，你是 `Base` 的编写者，并且已经将 `Base` 部署给了数百万用户。当全世界许多人都在愉快地使用 `Base` 时，你出于某个很好的理由决定应该在 `DoWork` 内部进行一些预处理和后处理。例如，假设你想提供一个 `Base` 的调试版本，用于跟踪 `DoWork` 方法被调用的次数。按照之前编写的代码，如果不强制对已经使用你的类 `Base` 的数百万用户进行破坏性更改，你就无法做到这一点。

例如，你可以引入另外两个方法，命名为 `PreDoWork` 和 `PostDoWork`，并恳请你的用户重新实现他们的重写，以便在正确的时间调用这些方法。哎呀！现在，让我们考虑对原始设计进行一个小的修改，甚至不改变 `Base` 的公共接口：

```csharp
using System;

public class Base
{
    public void DoWork() {
        CoreDoWork();
    }

    protected virtual void CoreDoWork() {
        Console.WriteLine( "Base.DoWork()" );
    }
}

public class Derived : Base
{
    protected override void CoreDoWork() {
        Console.WriteLine( "Derived.DoWork()" );
    }
}

public class EntryPoint
{
    static void Main() {
        Base b = new Derived();
        b.DoWork();
    }
}
```

这个精巧的小模式被称为非虚接口（NVI）模式，它正是这样做的：它使基类的公共接口变为非虚，而可重写的行为被移到了另一个受保护的方法中，命名为 `CoreDoWork`。NVI 模式类似于 Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides 在《设计模式：可复用面向对象软件的基础》（波士顿，马萨诸塞州：Addison-Wesley Professional，1995）中描述的模板方法模式。.NET Framework 库广泛使用了 NVI 模式，并且出于显而易见的原因，它在微软的库设计指南中广为流传。为了给 `DoWork` 方法添加一些计量功能，你只需要修改 `Base` 及其所在的程序集。任何从该程序集派生的其他类甚至都不需要更改。

在 C++ 世界中，通常与 NVI 一起使用的另一种技术是实际将虚方法声明为 `private`，如下面的代码所示，但遗憾的是，由于我将要解释的原因，这段代码在 C# 中无法编译：

```csharp
// 无法编译!!!!!
using System;

public class Base
{
8733c13CMP4.qrk 10/8/07 9:15 PM 第 367 页

第 13 章 ■ 寻找 C# 规范形式

**367**

    public void DoWork() {
        CoreDoWork();
    }

    // 无法编译!!!!!
    private virtual void CoreDoWork() {
        Console.WriteLine( "Base.DoWork()" );
    }
}

public class Derived : Base
{
    // 无法编译!!!!!
    private override void CoreDoWork() {
        Console.WriteLine( "Derived.DoWork()" );
    }
}

public class EntryPoint
{
    static void Main() {
        Base b = new Derived();
        b.DoWork();
    }
}
```

这段代码实际上在 C# 的初始 .NET 1.0 版本中是可以编译的，并且该技术在 CLR 中完全有效，这反映了当时的 CLI 规范和 C# 希望尽可能匹配 C++ 语义。在我解释为什么这在现在的 C# 中行不通之前，让我先解释一下你最初为什么要这样做。



方法的可见性（visibility）与其可访问性（accessibility）之间存在根本区别。如果方法位于类或结构体的声明中，无论其保护级别如何，它都是可见的。传统上，派生类要重写一个方法，只需该方法可见即可，而无需可访问。

■**注意** 在 C++ 的私有虚方法中，`private` 的唯一含义是派生类不得调用基类的实现。如果你不信，可以尝试在原生 C++ 中运行这个示例。你会发现它按预期工作。

能够声明私有虚方法的美妙之处在于，你无需担心派生类误用你的基类。例如，你可能要求它们不要调用基类虚方法的实现。没问题，只需将其设为私有虚方法即可。事实上，使用这种技术，只有在你知道有充分理由需要基类调用它时，才应将方法设为受保护虚方法。如果这样做，你必须严格记录重写方法应在何时调用基类实现。许多人认为，仅仅因为方法被声明为私有，就不能被重写。但从严格意义上讲，受限的可访问性并不会使其对重写不可见。

现在，让我解释为什么在 C# 的 .NET 1.1 版本中关闭了这个特性。直到微软 Visual C++ 团队的 Brandon Bray 清晰地解释后，我才明白这一点。事实上，你可以跨程序集边界继承，这使该特性变成了某种安全漏洞。在原生 C++ 中，这从来不是问题。考虑一下：如果私有虚方法可以被重写，那么内部虚方法也可以被重写。问题就出在这里。这将允许你

8733c13CMP4.qrk 10/8/07 9:15 PM 第 368 页

**368**

第 13 章 ■ 探寻 C# 规范形式

重写某个特定程序集中某个随机类的内部虚方法的行为，而这正是安全漏洞的根源。因此，做出了权衡，从 1.1 版本开始的每个发行版都禁用了此特性。顺便提一下，同样的修复也添加到了 C++/CLI 中。虽然原生 C++ 类可以有效地使用私有虚方法特性，但 ref C++ 类却不能。当然，这是因为 ref C++ 类代表的是可以跨程序集边界继承的 .NET 引用类型。怎么样，有意思吧！

**对象是否可克隆？**

如你所知，C# 和 CLR 中的对象存在于堆上，并通过引用进行访问。

当你将一个对象变量赋值给另一个时，实际上并没有创建该对象的副本，如下代码所示：

```csharp
Object obj = new Object();
Object objCopy = obj;
```

执行这段代码后，`objCopy` 并不指向 `obj` 的副本；相反，你现在有两个引用指向同一个 `Object` 实例。

然而，有时能够创建对象的副本是有意义的。为此，标准库定义了 `ICloneable` 接口。当你的对象实现此接口时，它表明自己支持创建自身的副本。换句话说，它声称自己可以作为原型来创建新的对象实例。这种类型的对象可以参与原型工厂设计模式。在进一步讨论之前，让我们先看看 `ICloneable` 接口：

```csharp
public interface ICloneable
{
    object Clone();
}
```

如你所见，该接口只定义了一个方法 `Clone`，它返回一个对象引用。这个对象引用就是副本。你所要做的就是返回对象的副本，然后大功告成，对吧？嗯，别急。

你看，这个接口的定义存在一个不那么微妙的问题。该接口的文档并未指明返回的副本应该是深拷贝还是浅拷贝。事实上，文档将此决定权留给了类设计者。浅拷贝和深拷贝的区别仅在对象包含对其他对象的引用时才相关。对象的浅拷贝会创建一个副本，其中包含的对象引用指向与原型引用相同的对象。另一方面，深拷贝会创建原型的副本，其中所有包含的对象也会被复制。在深拷贝中，对象包含树会被一直遍历到底层，并创建每个对象的副本。

因此，深拷贝的结果与原型不共享任何底层对象。

这足以让一个优秀的软件设计师抓狂。似乎唯一合乎逻辑的是，如果你真的想创建一个对象的副本，那么深拷贝才是唯一正确的方式。好吧！从现在开始，当我说“克隆”时，我指的是深拷贝。

为了使对象能够有效地实现自身的克隆，请记住，我所说的克隆是深拷贝，因此其所有包含的对象都必须提供创建自身深拷贝的方法。你可以很快看到这个要求带来的问题。如果你的对象包含对某些自身无法进行深拷贝的对象的引用，那么你就无法保证深拷贝。这正是 `ICloneable` 接口文档及其缺乏拷贝语义规范所带来的困扰。此外，重要的是，这种规范的缺失迫使你必须清晰地记录任何实现 `ICloneable` 接口的对象上的实现方式，以便使用者知道该对象支持浅拷贝还是深拷贝。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 369 页

第 13 章 ■ 探寻 C# 规范形式

**369**

让我们考虑在对象上实现 `ICloneable` 接口的选项。如果你的对象只包含值类型，例如 `int`、`long`，或者基于不包含引用类型的结构体定义的值，那么你可以使用 `Object.MemberwiseClone` 这个快捷方式来实现 `Clone` 方法，如下代码所示：

```csharp
using System;

public sealed class Dimensions : ICloneable
{
    public Dimensions( long width, long height ) {
        this.width = width;
        this.height = height;
    }

    // ICloneable 实现
    public object Clone() {
        return this.MemberwiseClone();
    }

    private long width;
    private long height;
}
```

`MemberwiseClone` 是 `System.Object` 上实现的一个受保护方法，对象可以用它来创建自身的*浅*拷贝。然而，有一点需要注意，`MemberwiseClone` 在创建对象副本时不会调用新对象的任何构造函数。这是一个对象创建的快捷方式。如果你的对象依赖于在创建过程中调用构造函数——例如，如果在对象构造期间向控制台发送调试跟踪信息——那么 `MemberwiseClone` 就不适合你。如果你必须使用 `MemberwiseClone`，并且你的对象需要在构造函数调用期间完成某些工作，你必须将这些工作分解到一个单独的方法中。然后，你可以在构造函数中调用该方法，并且在你的 `Clone` 方法中，在调用 `MemberwiseClone` 创建新实例后，你可以对该新对象调用那个工作方法。

虽然可行，但这是一种繁琐的方法。实现克隆的另一种方法是使用私有拷贝构造函数，如下代码所示：

```csharp
using System;

public sealed class Dimensions : ICloneable
{
    public Dimensions( long width, long height ) {
        Console.WriteLine( "Dimensions( long, long) called" );
        this.width = width;
        this.height = height;
    }

    // 用于创建此对象副本的私有拷贝构造函数。
    private Dimensions( Dimensions other ) {
        Console.WriteLine( "Dimensions( Dimensions ) called" );
        this.width = other.width;
```


this.height = other.height;

}

8733c13CMP4.qrk 10/8/07 9:15 PM 第 370 页

**370**

第 13 章 ■ 探寻 C# 规范形式

// ICloneable 实现

public object Clone() {

return new Dimensions(this);

}

private long width;

private long height;

}

这种克隆对象的方法是最安全的，因为你可以完全控制副本的创建方式。任何关于对象复制方式的必要更改都可以在复制构造函数中进行。你需要注意在类中声明构造函数时会发生什么。每当你这样做时，编译器将不会像你未提供构造函数时那样发出默认构造函数。如果此处列出的私有复制构造函数是类中定义的唯一构造函数，则该类的用户将永远无法创建其实例。这是因为默认构造函数已不复存在，并且不存在其他可公开访问的构造函数。在这种情况下，你无需担心，因为你还定义了一个接受两个参数的公共构造函数。尽管如此，在类设计过程中，这是一个需要考虑的重要点。

现在，让我们也考虑那些自身包含对其他对象引用的对象。假设你有一个员工数据库，并且每个员工都用 Employee 类型的对象来表示。

该 Employee 类型包含重要信息，例如员工的姓名、职位和 ID 号码。

姓名和可能的格式化 ID 号码由字符串表示，而字符串本身是引用类型对象。为了举例说明，让我们将员工职位实现为一个名为 Title 的独立类。如果你遵循我之前提到的准则，即始终对克隆执行深拷贝，那么你可以实现以下克隆方法：using System;

// Title 类

//

public sealed class Title : ICloneable

{

public enum TitleNameEnum {

GreenHorn,

HotshotGuru

}

public Title( TitleNameEnum title ) {

this.title = title;

LookupPayScale();

}

private Title( Title other ) {

this.title = other.title;

LookupPayScale();

}

// ICloneable 实现

public object Clone() {

return new Title(this);

}

8733c13CMP4.qrk 10/8/07 9:15 PM 第 371 页

第 13 章 ■ 探寻 C# 规范形式

**371**

private void LookupPayScale() {

// 在数据库中查找薪资等级。薪资等级

// 基于职位。

}

private TitleNameEnum title;

private double minPay;

private double maxPay;

}

// Employee 类

//

public sealed class Employee : ICloneable

{

public Employee( string name, Title title, string ssn ) {

this.name = name;

this.title = title;

this.ssn = ssn;

}

private Employee( Employee other ) {

this.name = String.Copy( other.name );

this.title = (Title) other.title.Clone();

this.ssn = String.Copy( other.ssn );

}

// ICloneable 实现

public object Clone() {

return new Employee(this);

}

private string name;

private Title title;

private string ssn;

}

请注意，你不能使用 MemberwiseClone 复制 Title 对象，因为构造函数的副作用是在新对象上调用 LookupPayScale 以从数据库中检索该职位的薪资等级。假设该职位的薪资等级在原型创建和克隆操作之间可能发生变化，因此你总是希望在数据库中查找它。此外，请注意，包含的对象是使用它们各自的 ICloneable 方法进行复制的。对于 Title 对象，你只需调用其 Clone 实现。事实证明，System.String 实现了 ICloneable。但是，你不能使用 Clone 方法来创建 Employee 的深拷贝。如果你仔细阅读 String.Clone 实现的细则，你会发现它只是返回对自身的引用。这是一个完美的例子，说明了我之前谈到的关于现有 Clone 实现不一致的问题。相反，你必须使用静态的 String.Copy 方法来获取源字符串的真实副本。



`System.String` 在其 `ICloneable.Clone` 方法被调用时返回对自身的引用，这是其实现者引入的一项优化。尽管这一实现阻止你对任何包含字符串对象引用的对象进行真正的深拷贝，但该优化是合理的，原因有二。首先，文档并未明确要求实现深拷贝还是浅拷贝。我之前已经讨论过契约规范中这一遗漏的利弊。其次，`System.String` 是一个不可变对象。对象的不变性是一个强大的概念，我将在后面的“始终优先考虑类型安全”一节中介绍。其核心理念是，一旦你创建了一个字符串对象，在其生命周期内就永远无法更改它。因此，让 `String.Clone` 始终执行深拷贝会成为一种效率负担。

无论 `String.Clone` 执行深拷贝还是浅拷贝，`System.String` 的客户端都以相同的方式工作，这是由于其不可变性所致。

为了使 `ICloneable` 的实现能够自我说明，你可以使用自定义特性来标记 `Clone` 方法。这样，你对象的消费者就可以在设计时或运行时确定你的对象支持深拷贝还是浅拷贝。请考虑以下自定义特性：²

```csharp
using System;

namespace CloneHelpers
{
    public enum CloneStyle {
        Deep,
        Shallow
    }

    [AttributeUsageAttribute(AttributeTargets.Method)]
    public sealed class CloneStyleAttribute : Attribute
    {
        public CloneStyleAttribute( CloneStyle clonestyle ) {
            this.clonestyle = clonestyle;
        }

        public CloneStyle Style {
            get {
                return clonestyle;
            }
        }

        private CloneStyle clonestyle;
    }
}
```

使用此特性，你可以标记你的克隆实现，使其明确说明执行的是哪种类型的克隆操作。但请记住，如上所示，该特性只是一个标记，在运行时并不强制执行任何操作。这并非意味着你不能创建其他类型，基于附加的自定义特性在运行时强制执行策略。让我们重新审视 `Dimensions` 类并适当应用此特性：

```csharp
using System;
using CloneHelpers;

public sealed class Dimensions : ICloneable
{
    public Dimensions( long width, long height ) {
        this.width = width;
        this.height = height;
    }

    // ICloneable 实现
    [CloneStyleAttribute(CloneStyle.Deep)]
    public object Clone() {
        return this.MemberwiseClone();
    }

    private long width;
    private long height;
}
```

`Clone` 方法的实现方式毫无疑义，并且此对象的消费者将获得充分的信息。

经过这番讨论，我相信你会同意，实现像 `ICloneable` 这样看似无害的接口实际上并不简单。

■**警告** 避免实现 `ICloneable`。尽管这听起来令人担忧，但微软实际上正在推荐这种做法。问题源于契约并未指定拷贝应该是深拷贝还是浅拷贝。事实上，正如 Krzysztof Cwalina 和 Brad Abrams 在《框架设计指南：可复用 .NET 库的约定、惯用法与模式》（波士顿，马萨诸塞州：Addison-Wesley Professional，2005 年）中所指出的，Cwalina 搜索了整个 .NET Framework 的代码库，却找不到任何使用 `ICloneable` 的代码。如果框架设计者和开发者一直在使用这个接口，他们很可能早就发现了 `ICloneable` 规范中的遗漏并加以修正了。

² 对 .NET Framework 中自定义特性的全面介绍超出了本书的范围。更多信息，请查阅 MSDN 库文档或任何一本优秀的 CLR 相关书籍，例如 Andrew Troelsen 的《Pro C# with .NET 3.0》（伯克利，加利福尼亚州：Apress，2007 年）。


然而，这一建议并非意味着你不需要实现 Clone 方法。如果你的类需要克隆方法，你仍然可以在类的公共约定中实现一个，而无需实际实现 `ICloneable` 接口。

**对象是否可释放？**

我已经介绍了可释放对象的来龙去脉，但让我们进一步探讨它们可能对设计产生的影响。首先，你需要确定你的对象是否一开始就应该设计为可释放的。通常，如果它管理某种非托管资源，例如一块虚拟内存（或任何其他原生资源），那么该对象就需要是可释放的。如果你的对象包含其他本身是可释放的对象，那么你的对象也应该是可释放的。例如，一个持有以独占读写权限打开的文件引用的对象，应该是可释放的，这样该对象的客户端就能控制底层资源何时被关闭或清理。

如果一个对象实现了 `IDisposable` 接口，则声明它是可释放的。`IDisposable` 接口是另一个看似简单、实则暗藏诸多问题的接口，与 `ICloneable` 类似。让我们来看看这个接口本身：

```csharp
public interface IDisposable
{
    void Dispose();
}
```

它看起来足够简单。只需实现 `Dispose` 方法来清理资源，就大功告成了，对吧？嗯，也许吧。

如果你创建了一个可释放对象，其中包含其他可释放对象，那么在你的 `Dispose` 实现中，你应该调用所包含对象的 `Dispose` 方法。此外，客户端多次调用 `Dispose` 是完全合法的。因此，你不应该在后续调用时抛出异常（根据 `IDisposable` 的文档，这样做是无效的），而应该什么都不做。因此，你需要维护某种内部标志，以便在 `Dispose` 被多次调用时代码不会崩溃。这个内部标志还可以用于其他目的。通常，对已释放的对象调用方法是无效的，因此在这些情况下，你可以检查该标志，如果它指示该对象已被释放，则可以抛出 `ObjectDisposedException`。你已经可以看到，实现 `IDisposable` 的要求正在增加，这个看似简单的接口正变得越来越难以正确实现。让我们看一个实现 `IDisposable` 的例子。以下代码由一个自定义堆对象组成，该对象使用 Win32 函数来管理本地堆：

```csharp
using System;
using System.Runtime.InteropServices;

public sealed class Win32Heap : IDisposable
{
    [DllImport("kernel32.dll")]
    static extern IntPtr HeapCreate(uint flOptions, UIntPtr dwInitialSize, UIntPtr dwMaximumSize);

    [DllImport("kernel32.dll")]
    static extern bool HeapDestroy(IntPtr hHeap);

    public Win32Heap() {
        theHeap = HeapCreate( 0, (UIntPtr) 4096, UIntPtr.Zero );
    }

    // IDisposable 实现
    public void Dispose() {
        if( !disposed ) {
            HeapDestroy( theHeap );
            theHeap = IntPtr.Zero;
            disposed = true;
        }
    }

    private IntPtr theHeap;
    private bool disposed = false;
}
```

这个对象不包含任何实现 `IDisposable` 的对象，因此你不需要遍历包含树来调用 `Dispose`。

需要注意的是，在可释放模式中，所包含对象的实现会塑造容器对象：如果所包含的对象实现了 `IDisposable`，则会强制容器对象也实现 `IDisposable`。这是一种由内而外的关系。

由于 `IDisposable` 模式要求用户显式调用 `Dispose` 方法，因此用户有责任确保即使面对异常也能调用它。这使得客户端代码编写起来很繁琐。例如，考虑以下打开文件进行写入的代码：

```csharp
using System;
using System.IO;
```


public sealed class WriteStuff

{

static void Main(){

StreamWriter sw = new StreamWriter("Output.txt"); try {

sw.WriteLine( "This is a test of the emergency dispose mechanism" );

}

finally {

if( sw != null ) {

((IDisposable)sw).Dispose();

}

}

}

}

C# 的设计者认识到编写这样的代码可能非常令人头疼，因此在 .NET Framework 引入 `IDisposable` 接口的同时，设计者重载了 `using` 关键字，提供了 `using` 语句来帮助我们。在 `using` 语句中，你在括号内声明可释放的变量，然后当作用域离开后续代码块时，这些对象就会被释放。在内部，`using` 语句本质上执行与 `try/finally` 结构相同的操作。你可以查看生成的 IL 代码来证明这一点。`using` 语句确实很有帮助；然而，对象的使用者仍然需要首先记得使用它。让我们用 `using` 语句修改前面的示例：

using System;

using System.IO;

public sealed class WriteStuff

{

static void Main(){

using( StreamWriter sw = new StreamWriter("Output.txt") ) {

sw.WriteLine( "This is a test of the emergency dispose mechanism" );

}

}

}

现在，你能想到如果你的对象的使用者忘记调用 `Dispose` 或没有使用 `using` 语句会发生什么吗？显然，你有可能泄漏资源。这就是为什么你还需要实现一个终结器，正如我在下一节中描述的那样。

■**注意** 在前面的示例中，我没有考虑多个线程同时调用 `Dispose` 会发生什么。虽然这种情况看起来很糟糕，但如果你是开发供未知使用者使用的库代码的开发者，你必须为最坏的情况做好计划。

**对象是否需要终结器？**

终结器是一种你可以在类上实现的方法，它会在 GC 从堆中清理未使用的对象之前被调用。让我们先明确一个重要概念：终结器不是析构函数，你也不应该将它们视为析构函数。

析构函数与对象的确定性销毁相关联。终结器与对象的非确定性销毁相关联。不幸的是，终结器和析构函数之间的许多混淆源于 C# 语言设计者选择将终结器映射到 C# 析构函数语法，这与 C++ 析构函数语法相同。事实上，你会发现无法在 C# 中显式重载 `Object.Finalize`。如果你来自 C++ 世界，你可以通过使用你熟悉的析构函数语法来隐式重载它。C# 以这种方式实现终结器的唯一好处是，你永远不必担心调用基类的终结器。编译器会为你完成这项工作。

大多数情况下，当你的对象需要某种清理代码时——例如，一个抽象文件系统中文件的对象——它需要以确定性的方式发生；例如，在操作非托管资源时。换句话说，它需要在用户使用完对象时显式发生，而不是等到 GC 最终处理该对象时。在这些情况下，你需要通过实现 `IDisposable` 接口来使用可释放模式实现此功能。不要误以为你使用熟悉的析构函数语法为类编写的析构函数会在对象超出作用域时被调用，就像在 C++ 中那样。事实上，如果你仔细想想，你会发现需要实现终结器的情况极其罕见。

很难想到有什么清理任务是你无法使用 `IDisposable` 完成的。

■**注意** 实际上，你很少需要编写终结器。大多数情况下，你应该实现可释放模式来在你的对象中执行任何资源清理代码。然而，终结器对于以有保证的方式清理非托管资源可能很有用——也就是说，当用户忘记调用 `IDisposable.Dispose` 时。

在一个完美的世界里，你可以简单地将所有典型的析构函数代码实现在 `IDisposable.Dispose` 方法中。然而，C# 语言不支持确定性销毁有一个严重的副作用。C# 编译器不会在对象超出作用域时自动调用 `IDisposable.Dispose`。正如我之前提到的，C# 将调用 `IDisposable.Dispose` 的责任推给了对象的使用者。C# 语言通过重载 `using` 关键字，确实使在异常情况下保证这种行为变得更容易，但它仍然要求你的对象的使用者首先不要忘记 `using` 关键字。记住这一点很重要，这也是可能毁掉你“完美世界”梦想的原因。

我们并不生活在一个完美的世界里，因此为了可靠地清理直接持有的资源，对于任何实现 `IDisposable` 接口的对象，明智的做法是同时实现一个仅委托给 `Dispose` 方法的终结器³。这样，你可以捕获那些用户忘记使用可释放模式并且没有正确释放对象的错误。当然，未释放对象的清理现在将由 GC 决定，但至少它会发生。请注意：GC 终结器会从单独的线程调用正在被清理的对象的终结器。现在，你突然可能需要担心可释放对象中的线程问题。在终结过程中，线程问题不太可能困扰你，因为理论上，正在被终结的对象在任何地方都没有被引用。然而，这可能会成为一个因素，具体取决于你在 `Dispose` 方法中做了什么。例如，如果你的 `Dispose` 方法使用一个外部的、可能是非托管的对象来完成工作，而另一个实体可能持有对该对象的引用，那么该对象需要是*线程安全的*——也就是说，它必须在多线程环境中可靠地工作。在实现终结器时考虑线程问题，宁可谨慎，也不要事后后悔。

还有一件重要的事情需要考虑，我在前一章中已经提到过。当你通过终结器调用 `Dispose` 方法时，你不应该使用此对象字段中包含的引用对象。起初这听起来可能不直观，但你必须意识到对象的终结顺序是没有保证的。你对象字段中的对象可能在你的终结器运行之前就已经被终结了。因此，如果你使用它们，而它们恰好已经被销毁，就会引发可怕的未定义行为。我想你会同意，这可能是一个很难发现的 bug。现在，很明显，终结器可能会把你拖入一个充满陷阱的境地。

3. 需要注意的是，那些仅仅因为包含实现了 `IDisposable` 的类型而实现 `IDisposable` 的对象不应该有终结器。它们不直接管理资源，终结器会给 GC 的终结器线程带来不必要的压力。



■**警告** 在终结过程中，务必警惕所使用的任何对象，即使它并非你正在终结的对象中的字段，因为它也可能已被标记为待终结，并且可能尚未完成终结或已经完成终结。在终结器中使用对象引用确实是一个危险的滑坡。事实上，许多学派建议在终结器中避免使用任何外部对象。但实际情况是，当支持终结器的对象被移至 GC 中的终结队列时，对象图中的所有对象都会被移动，无论它们是否可终结。因此，如果你的可终结对象包含一个私有的、不可终结的对象，那么你可以在终结器中访问这个私有包含对象，因为你知道它仍然存活——它随你的对象一起被提升到终结队列，并且由于它没有终结器，它不可能在你的对象之前被终结。不过，请参阅下文中的下一个注释！

让我们重新审视上一节中的 Win32Heap 示例，并为其添加一个终结器。遵循推荐的 Disposable 模式，看看它如何变化：

```csharp
using System;
using System.Runtime.InteropServices;

public class Win32Heap : IDisposable
{
    [DllImport("kernel32.dll")]
    static extern IntPtr HeapCreate(uint flOptions, UIntPtr dwInitialSize, UIntPtr dwMaximumSize);
    [DllImport("kernel32.dll")]
    static extern bool HeapDestroy(IntPtr hHeap);

    public Win32Heap() {
        theHeap = HeapCreate( 0, (UIntPtr) 4096, UIntPtr.Zero );
    }

    // IDisposable 实现
    protected virtual void Dispose( bool disposing ) {
        if( !disposed ) {
            if( disposing ) {
                // 此处可以安全使用任何内部对象。不过这个类恰好没有任何内部对象。
            }
            // 如果使用你确定仍然存在的对象（例如实现单例模式的对象），务必确保这些对象是线程安全的。
            HeapDestroy( theHeap );
            theHeap = IntPtr.Zero;
            disposed = true;
        }
    }

    public void Dispose() {
        Dispose( true );
        GC.SuppressFinalize( this );
    }

    ~Win32Heap() {
        Dispose( false );
    }

    private IntPtr theHeap;
    private bool disposed = false;
}
```

让我们分析为支持终结器所做的更改。首先，注意我使用熟悉的析构函数语法添加了终结器¹。另外，注意我在 Dispose 实现中添加了第二层间接调用。这是为了让你知道你的私有 Dispose 方法是通过 Dispose 调用还是通过终结器调用的。此外，在这个示例中，`Dispose(bool)`是虚拟实现的，这样任何派生类型只需重写此方法即可修改释放行为。如果`Win32Heap`类被标记为`sealed`，你可以将该方法从`protected`改为`private`并移除`virtual`关键字。正如我之前提到的，如果你的 Dispose 方法是从终结器调用的，你就无法可靠地使用子对象。

■**注意** 有些人认为，在由终结器调用的 Dispose 方法中，所有对象引用都应被禁止访问。实际上，没有理由不能使用你确定仍然存活且状态良好的对象。但是，如果终结器是由于应用程序域关闭而被调用的，那么你假定存活的对象可能实际上并不存活。在现实中，几乎不可能 100%确定一个对象引用是否仍然有效。因此，如果可能的话，最好在终结阶段避免引用任何引用类型。

Dispose 方法具有性能提升的特点；注意对`GC.SuppressFinalize`的调用。这个对象的终结器仅仅调用私有的 Dispose 方法，而且你知道如果公共的 Dispose 方法被调用，终结器就不再需要执行该操作了。因此，你可以告诉 GC 在调用`IDisposable.Dispose`方法时不要将对象实例放入终结队列。一旦你考虑到实现终结器的对象比没有终结器的对象存活时间更长，这种优化就绝非微不足道。当 GC 遍历堆寻找可回收的死对象时，它通常只是压缩堆并回收它们的内存。然而，如果对象有终结器，GC 不会立即回收内存，而是将对象移到一个终结列表，由单独的终结线程处理。一旦终结线程完成对该对象的处理，该对象会被标记为待删除，GC 在后续的遍历中回收空间。这就是为什么实现终结器的对象比没有终结器的对象存活时间更长。如果你的对象占用大量堆内存，或者你的系统创建了大量此类对象，终结就会成为一个重要因素。它不仅使 GC 效率低下，还会消耗终结线程的处理器时间。这就是为什么在可能的情况下要在 Dispose 内部抑制终结的原因。

■**注意** 当一个对象有终结器时，它会被放入一个内部的 CLR 队列以跟踪这一事实，显然，`GC.SuppressFinalize`会影响该状态。在正常执行期间，如前所述，你无法保证其他对象引用是可到达的。然而，在应用程序关闭期间，终结线程实际上会直接从内部的可终结队列中终结对象，因此这些对象是可到达的，并且可以在终结器中被引用。你可以通过`Environment.HasShutdownStarted`或`AppDomain.IsFinalizingForUnload`来判断是否属于这种情况。但是，仅仅因为你可以这样做，并不意味着你应该在未经仔细考虑的情况下这样做。如果这种行为在未来的 CLR 版本中发生变化，请不要感到惊讶。

¹ 但请不断告诉自己，这不是析构函数！

让我们更仔细地考虑终结器对 GC 性能的影响。CLR GC 实现为分代 GC。这意味着分配在较高代中的对象被认为比分配在较低代中的对象存活时间更长，并且其回收频率低于较低代的对象。GC 回收算法的细节超出了本书的范围。然而，从高层次上了解它们是有益的。例如，GC 通常尝试将任何新对象分配到第 0 代。此外，GC


假设第 0 代中的对象生命周期相对较短。因此，当垃圾回收器（GC）尝试为某个对象分配空间，并发现堆需要压缩时，它会释放已死亡的第 0 代对象所占用的空间，而尚未死亡的对象会在压缩过程中被提升到第 1 代。此阶段完成后，如果 GC 能够为分配找到足够的空间，它就会停止压缩堆。除非需要更多空间，或者发现第 1 代堆已满且可能需要压缩，否则它不会尝试压缩第 1 代。如有必要，它会遍历所有代。然而，在垃圾回收器的整个遍历过程中，一个对象只能被提升一级。因此，如果在一次回收过程中，某个对象从第 0 代被提升到第 1 代，并且 GC 随后必须在同一次回收过程中继续压缩第 1 代，那么刚刚被提升的对象会停留在第 1 代。目前，CLR 堆仅包含三代。因此，自然而言，如果一个对象存在于第 2 代，它就无法被提升到更高的代。CLR 还包含一个用于大对象分配的特殊堆，在当前版本中，该堆包含大小超过 80 KB 的对象。不过，这个数值在未来的版本中可能会发生变化，所以不要依赖它保持不变。

现在，考虑一下当第 0 代对象在压缩过程中被提升到第 1 代时会发生什么。即使对第 1 代中某个对象的所有根引用都已超出作用域，其空间也可能不会立即被回收，因为 GC 不会频繁地压缩第 1 代。

实现了终结器（finalizer）的对象会被放入终结队列。该队列中的引用被视为根引用。因此，如果该对象当前位于第 0 代，它将被提升到第 1 代。但你已经知道这个对象正在消亡。事实上，一旦终结队列被清空，该对象很可能就死亡了，除非它在终结过程中被复活。所以，问题就在这里。这个带有终结器的对象正在消亡，但由于它被放入了终结队列，从而被提升到了更高的代，它的外壳可能会在 GC 中闲置腐烂，直到发生更高代的压缩。

因此，除非必要，否则不要实现终结器，这一点非常重要。如前所述，只有当你的对象直接维护那些必须以确定性方式释放或清理的资源时，才需要实现终结器。

■**注意** 必须以确定性方式清理的资源既可以是托管资源，也可以是非托管资源。

非托管资源的一个例子是 `System.IO.FileStream` 的实例，其中 `IDisposable.Dispose` 会调用 `FileStream.Close`，从而释放底层的非托管资源。在文件解锁之前，等待 GC 觉得有必要时才去调用 `FileStream` 上的终结器，这很可能是不理想的。

我想再多强调一下 `Dispose` 永远不会被自动调用这一事实，以及你的终结器如何帮助向客户端指出潜在的性能问题。假设你创建了一个对象，它分配了大量非托管系统资源。再假设你对象的客户端创建了一个每分钟处理大量请求的网站，并且每次请求，客户端都会创建你的对象的一个新实例。如果客户端在指向该对象的所有引用消失之前，忘记及时释放这些对象，那么客户端系统的性能将显著下降。当然，如果你像前面展示的那样实现了终结器，该对象最终会被释放。然而，释放只会在 GC 认为必要时才发生，因此资源很可能会耗尽并拖垮系统。此外，未能调用 `Dispose` 很可能会导致更多的终结操作，这会使 GC 更加不堪重负。客户端代码可以通过以下方式强制进行 GC 回收：



8733c13CMP4.qrk 10/8/07 9:15 PM Page 380

**380**

第 13 章 ■ 探寻 C# 规范形式

`GC.Collect` 方法。然而，强烈建议你永远不要调用它，因为它会干扰 GC 的算法。在 99.9% 的情况下，GC 比你更懂得如何管理自己的内存。

如果你能在对象的客户端在调试版本中忘记调用 `Dispose` 时通知他们，那就太好了。事实上，当对象的终结器运行时，如果它发现对象没有被正确释放，你可以记录一个错误。你甚至可以通过在创建对象时存储堆栈跟踪信息，将客户端精确指向对象创建的位置。这样，他们就能知道是哪行代码创建了有问题的实例。让我们用这种方法修改 `Win32Heap` 示例：

```csharp
using System;
using System.Runtime.InteropServices;
using System.Diagnostics;

public sealed class Win32Heap : IDisposable
{
    [DllImport("kernel32.dll")]
    static extern IntPtr HeapCreate(uint flOptions,
        UIntPtr dwInitialSize,
        UIntPtr dwMaximumSize);
    [DllImport("kernel32.dll")]
    static extern bool HeapDestroy(IntPtr hHeap);

    public Win32Heap() {
        creationStackTrace = new StackTrace(1, true);
        theHeap = HeapCreate( 0, (UIntPtr) 4096, UIntPtr.Zero );
    }

    // IDisposable 实现
    private void Dispose( bool disposing ) {
        if( !disposed ) {
            if( disposing ) {
                // 这里可以安全地使用任何内部对象。
                // 不过这个类恰好没有任何内部对象。
            } else {
                // 哎呀！我们正在终结这个对象，但它还没有被释放。
                // 如果应用程序域没有关闭，让我们通知用户。
                AppDomain currentDomain = AppDomain.CurrentDomain;
                if( !currentDomain.IsFinalizingForUnload() &&
                    !Environment.HasShutdownStarted ) {
                    Console.WriteLine(
                        "未能释放对象！！！" );
                    Console.WriteLine( "对象分配于：" );
                    for( int i = 0;
                        i < creationStackTrace.FrameCount;
                        ++i ) {
                        StackFrame frame =
                            creationStackTrace.GetFrame(i);
                        Console.WriteLine( " {0}",
                            frame.ToString() );
                    }
                }
            }
```

8733c13CMP4.qrk 10/8/07 9:15 PM Page 381

第 13 章 ■ 探寻 C# 规范形式

**381**

```csharp
            // 如果使用了你知道仍然存在的对象，例如实现了单例模式的对象，
            // 确保这些对象是线程安全的非常重要。
            HeapDestroy( theHeap );
            theHeap = IntPtr.Zero;
            disposed = true;
        }
    }

    public void Dispose() {
        Dispose( true );
        GC.SuppressFinalize( this );
    }

    ~Win32Heap() {
        Dispose( false );
    }

    private IntPtr theHeap;
    private bool disposed = false;
    private StackTrace creationStackTrace;
}

public sealed class EntryPoint
{
    static void Main()
    {
        Win32Heap heap = new Win32Heap();
        heap = null;
        GC.Collect();
        GC.WaitForPendingFinalizers();
    }
}
```

在 `Main` 方法中，注意我分配了一个新的 `Win32Heap` 对象，然后立即强制它被终结。由于该对象没有被释放，这触发了私有 `Dispose` 方法中的堆栈转储代码。因为你可能不关心由于应用程序域卸载而导致对象被终结的情况，所以我把堆栈转储代码包装在一个条件块内，该条件基于 `AppDomain.IsFinalizingForUnload && Environment.HasShutdownStarted` 的结果。如果在 `Main` 中将引用设为 `null` 之前调用了 `Dispose`，那么堆栈跟踪就不会被发送到控制台。你的库的客户端可能会感谢你指出了未释放的对象。我知道我会的。

■**注意** 当你编译前面的示例时，如果使用 `/debug+` 编译器开关进行编译，你将获得更有意义且更易读的输出。你甚至可能只想在调试和测试版本中启用此类报告。

我希望，经过这次讨论，你能看到实现终结器的风险。它们可能是巨大的资源消耗者，因为它们使对象存活时间更长，然而它们却隐藏在析构函数无害的语法背后。终结器唯一可取之处是能够指出对象何时未被正确释放，但我建议仅在调试版本中使用该技术。



8733c13CMP4.qrk 10/8/07 9:15 PM Page 382

**382**

第 13 章 ■ 探寻 C# 规范形式

构建。请注意，当你在对象上实现终结器时，会对系统造成效率影响。我建议你尽可能避免编写终结器。

熟悉终结器的开发者也都了解终结线程遍历终结队列并调用对象终结器所带来的开销。然而，还有许多隐藏成本容易被忽略。例如，由于 CLR 必须维护簿记以将对象标记为可终结，因此创建可终结对象所需的时间会稍长一些。当然，对于单个对象实例而言，这种成本极小，但如果你快速创建成千上万个小的可终结对象，成本就会累积起来。此外，某些版本的 CLR 只创建一个终结线程，因此如果你在多处理器系统上运行代码，并且多个处理器分配可终结对象的速度快于终结线程清理它们的速度，就会出现资源问题。更糟糕的是，你可以想象如果某个终结器长时间或无限期地阻塞线程会发生什么。另外，即使你可以使用一些巧妙的技术在可终结对象之间引入依赖关系，也要注意 CLR 团队正在积极考虑将终结操作移至进程线程池，而不是使用单个终结线程。这意味着那些巧妙的终结技术需要是线程安全的。请务必小心，并尽可能避免使用终结器。

**对于此对象，相等意味着什么？**

Object.Equals 是一个虚方法，你调用它以最通用的方式确定两个对象是否等价。表面上，重写 Object.Equals 方法似乎很简单。

然而，请注意，这又是一个看似简单但可能演变成语义难题的问题。理解 Object.Equals 的关键在于理解 CLR 中通常存在两种语义上的等价含义。引用类型（即对象）的默认等价含义是标识等价。这意味着，如果两个不同的引用都指向堆上的同一个对象实例，则它们被视为相等。因此，对于标识相等，即使你有两个引用分别指向两个内部状态完全相同的不同对象，Object.Equals 也会返回 false。

CLR 中的另一种等价形式是值相等。值相等是 C# 中值类型（或结构体）的默认等价形式。Equals 的默认版本由所有值类型派生的 ValueType 类内部的 Equals 重写提供，它使用反射遍历两个值的内部字段，并比较它们是否值相等。由于 CLR 中可能存在 Equals 的两种语义含义，因此值类型和引用类型对 Equals 具有不同的默认语义含义这一事实可能会引起一些混淆。在本节中，我将重点介绍如何为引用类型实现 Object.Equals。值类型将留到后面的章节讨论。

引用类型与标识相等

说一个类型是引用类型意味着什么？基本上，这意味着你操作的该类型的每个变量实际上都是指向堆上实际对象的指针。当你复制此引用时，你会得到另一个指向同一对象的引用。考虑以下代码：

public class EntryPoint

{

static void Main()

{

object referenceA = new System.Object();

object referenceB = referenceA;

}

}

8733c13CMP4.qrk 10/8/07 9:15 PM Page 383

第 13 章 ■ 探寻 C# 规范形式

**383**



在 Main 方法中，我创建了一个 `System.Object` 类型的新实例，然后立即复制了该引用。最终得到的结果类似于图 13-1 中的示意图。

referenceA

对象

堆上

referenceA

**图 13-1.** *引用变量*

在 CLR 中，表示引用的变量实际上是值类型，它们包含一个存储位置（用于指向所代表对象的指针）和一个关联类型。但请注意，一旦复制了引用，实际指向的对象并不会被复制。相反，你会得到两个指向同一对象的引用。通过一个引用对对象执行的操作，对于使用另一个引用的客户端来说将是可见的。

现在，让我们考虑一下比较这些引用意味着什么。两个引用变量之间的相等性意味着什么？答案是，这取决于你的需求以及你如何定义相等性。默认情况下，引用变量的相等性是指标识比较。

这意味着，如果两个引用变量指向同一个对象（如图 13-1 所示），则它们相等。再次强调，这种引用相等性（即标识）是基于堆的对象之间比较的默认行为。

从客户端代码的角度来看，你必须小心如何比较两个对象引用的相等性。考虑以下代码：

```csharp
public class EntryPoint
{
    static bool TestForEquality( object obj1, object obj2 )
    {
        return obj1.Equals( obj2 );
    }

    static void Main()
    {
        object obj1 = new System.Object();
        object obj2 = null;
        System.Console.WriteLine( "obj1 == obj2 is {0}", TestForEquality(obj1, obj2) );
    }
}
```

这里我创建了一个 `System.Object` 的实例，并想判断变量 `obj1` 和 `obj2` 是否相等。由于我在比较引用，相等性测试会判断它们是否指向同一个对象实例。从代码可以看出，显而易见的结果是 `obj1 != obj2`，因为 `obj2` 是 `null`。这是符合预期的。然而，考虑一下如果在调用 `TestForEquality` 时交换参数的顺序会发生什么。你会很快发现程序因未处理的异常而崩溃，因为 `TestForEquality` 试图在空引用上调用 `Equals`。因此，你应该修改代码以处理这种情况：

```csharp
public class EntryPoint
{
    static bool TestForEquality( object obj1, object obj2 )
    {
        if( obj1 == null && obj2 == null ) {
            return true;
        }
        if( obj1 == null )
        {
            return false;
        }
        return obj1.Equals( obj2 );
    }

    static void Main()
    {
        object obj1 = new System.Object();
        object obj2 = null;
        System.Console.WriteLine( "obj1 == obj2 is {0}", TestForEquality(obj2, obj1) );
        System.Console.WriteLine( "null == null is {0}", TestForEquality(null, null) );
    }
}
```

现在，代码可以交换调用 `TestForEquality` 时参数的顺序，并且你会得到预期的结果。注意，我还添加了一个检查，以便在两个参数都为 `null` 时返回正确的结果。现在，`TestForEquality` 就完整了。为了测试两个引用的相等性，似乎要做很多工作。好在 .NET Framework 标准库的设计者认识到了这个问题，并引入了 `Object.Equals` 的静态版本，它正是执行这种比较。

值得庆幸的是，只要你调用 `Object.Equals` 的静态版本，就无需担心在本示例中创建 `TestForEquality` 中的代码。

你已经看到了，对对象引用的相等性测试默认会测试标识。然而，有时这种等价性测试可能毫无意义。考虑一个表示复数的不可变对象：

```csharp
public class ComplexNumber
{
    public ComplexNumber( int real, int imaginary )
    {
        this.real = real;
        this.imaginary = imaginary;
    }

    private int real;
    private int imaginary;
}

public class EntryPoint
{
    static void Main()
    {
        ComplexNumber referenceA = new ComplexNumber( 1, 2 );
        ComplexNumber referenceB = new ComplexNumber( 1, 2 );
```



System.Console.WriteLine( "Result of Equality is {0}", referenceA == referenceB );

}

}

8733c13CMP4.qrk 10/8/07 9:15 PM Page 385

第 13 章 ■ 探寻 C# 规范形式

**385**

上述代码的输出如下：

Result of Equality is False

图 13-2 展示了引用在内存中的布局示意图。

Complex

referenceA

(1, 2)

Complex

referenceB

(1, 2)

**图 13-2.** *对* ComplexNumber *的引用*

这是基于引用之间相等性的默认含义所预期的结果。

然而，这对于 `ComplexNumber` 对象的用户来说并不直观。对图中两个引用的比较返回 `true` 会更有意义，因为这两个对象的值是相同的。要实现这样的结果，你需要为这些对象提供自定义的相等性实现。我稍后会展示如何做到这一点，但首先，让我们快速讨论一下值相等性的含义。

值相等性

从前面的章节来看，值相等性的含义应该很明显。当表示对象或值状态的字段的实际值相等时，两个值相等。在前一节的 `ComplexNumber` 示例中，当类的两个实例的实部和虚部字段的值相等时，值相等性成立。

在 CLR（以及 C#）中，这正是定义为结构体（struct）的值类型的相等性含义。值类型派生自 `System.ValueType`，而 `System.ValueType` 重写了 `Object.Equals` 方法。`ValueType.Equals` 使用反射来遍历值类型的字段并进行比较。这种通用实现适用于所有值类型。然而，如果你在结构体类型中重写 `Equals` 方法并直接比较字段，效率会高得多。尽管使用反射来完成此任务是一种普遍适用的方法，但效率非常低下。

■**注意** 在 `ValueType.Equals` 的实现诉诸反射之前，它会进行一些快速检查。如果被比较的两个类型不同，则相等性判定失败。如果它们是同一类型，它首先检查所包含字段的类型是否是可以按位比较的简单数据类型。如果是，则整个类型可以进行按位比较。如果这两个条件都不满足，则实现会转而使用反射。

由于 `ValueType.Equals` 的默认实现使用反射遍历值所包含的字段，它通过委托这些对象上的 `Object.Equals` 实现来确定这些单独字段的相等性。因此，如果你的值类型包含一个引用类型字段，根据该引用类型上实现的 `Equals` 方法的语义，你可能会遇到意外情况。通常，不建议在值类型中包含引用类型。

为引用类型重写 Object.Equals

很多时候，你可能需要重写对象的等价性含义。你可能希望引用类型的等价性是值相等性而非引用相等性（即标识），或者，正如你将在后面章节中看到的，你可能有一个自定义值类型，希望重写 `System.ValueType` 提供的默认 `Equals` 方法，以使操作更高效。无论你重写 `Equals` 的原因是什么，都必须遵循以下几条规则：

• `x.Equals(x) == true`。这是相等性的自反性。
• `x.Equals(y) == y.Equals(x)`。这是相等性的对称性。
• `x.Equals(y) && y.Equals(z)` 意味着 `x.Equals(z) == true`。这是相等性的传递性。
• 只要 `x` 和 `y` 的内部状态没有改变，`x.Equals(y)` 必须返回相同的结果。
• 对于所有非 null 的 `x`，`x.Equals(null) == false`。
• `Equals` 不得抛出异常。

`Equals` 的实现应遵守这些硬性规则。你还应遵循其他建议的指导原则，以使类上的 `Equals` 实现更加健壮。

如前所述，类继承的 `Object.Equals` 默认版本测试的是引用相等性，也称为标识。然而，在像使用 `ComplexNumber` 的示例中，这种测试并不直观。按字段逐个比较此类类型的实例是自然且符合预期的。正是出于这个原因，你应该为这些具有值语义的类类型重写 `Object.Equals`。

让我们再次回顾 `ComplexNumber` 示例，看看如何做到这一点：
public class ComplexNumber
{
    public ComplexNumber( int real, int imaginary )
    {
        this.real = real;
        this.imaginary = imaginary;
    }

    public override bool Equals( object obj )
    {
        ComplexNumber other = obj as ComplexNumber;
        if( other == null )
        {
            return false;
        }
        return (this.real == other.real) &&
               (this.imaginary == other.imaginary);
    }

    public override int GetHashCode()
    {
        return (int) real ^ (int) imaginary;
    }

    public static bool operator==( ComplexNumber me, ComplexNumber other )
    {
        return Equals( me, other );
    }

    public static bool operator!=( ComplexNumber me, ComplexNumber other )
    {
        8733c13CMP4.qrk 10/8/07 9:15 PM Page 387

        第 13 章 ■ 探寻 C# 规范形式

        **387**
        return Equals( me, other );
    }

    private double real;
    private double imaginary;
}

public class EntryPoint
{
    static void Main()
    {
        ComplexNumber referenceA = new ComplexNumber( 1, 2 );
        ComplexNumber referenceB = new ComplexNumber( 1, 2 );

        System.Console.WriteLine( "Result of Equality is {0}", referenceA == referenceB );

        // 如果我们确实想要引用相等性。
        System.Console.WriteLine( "Identity of references is {0}", (object) referenceA == (object) referenceB );
        System.Console.WriteLine( "Identity of references is {0}", ReferenceEquals(referenceA, referenceB) );
    }
}

在这个例子中，你可以看到 `Equals` 的实现相当直接，只是我必须测试一些条件。我必须确保我正在比较的对象引用既不为 null，并且确实引用了 `ComplexNumber` 的一个实例。一旦我完成了这些，我就可以简单地测试两个引用的字段以确保它们相等。你可以引入一个优化，在 `Equals` 中将 `this` 与 `other` 进行比较。如果它们引用同一个对象，你可以直接返回 `true` 而无需比较字段。不过，在这种情况下比较两个字段的工作量很小，所以我跳过了标识测试。

在大多数情况下，你不需要为引用类型对象重写 `Object.Equals`。建议你的对象使用标识比较来处理等价性，这是从 `Object.Equals` 免费获得的。然而，有时重写对象的 `Equals` 是有意义的。例如，如果你的对象自然感觉像一个值并且是不可变的，比如复数或 `System.String` 类，那么重写 `Equals` 以赋予该对象的 `Equals()` 实现值相等性语义是非常合理的。



在许多情况下，当在派生类中重写虚方法（例如 `Object.Equals`）时，在某个时刻调用基类实现是有意义的。然而，如果你的对象直接派生自 `System.Object`，这样做就没有意义了。这是因为 `Object.Equals` 可能携带与你重写的语义不同的含义。请记住，为对象重写 `Equals` 的唯一原因是为了将语义从标识相等性更改为值相等性。而且，你也不希望将这两种语义混合在一起。但这里有一个令人不快的转折。如果你的类派生自 `System.Object` 以外的类，并且那个类确实重写了 `Equals`，那么你*确实*需要调用基类的 `Equals` 版本。这是因为基类重写 `Object.Equals` 最可能的原因是为了切换到值语义。这意味着，如果你计划重写 `Object.Equals`，你必须对基类有深入的了解，这样才能知道是否要调用基类版本。这就是关于为引用类型重写 `Object.Equals` 的丑陋真相。

有时，即使你在处理引用类型，你也确实希望无论如何都要测试引用相等性。你不能总是依赖对象的 `Equals` 方法来确定引用相等性，因此你必须使用其他手段，因为该方法可能会像 `ComplexNumber` 示例那样被重写。

8733c13CMP4.qrk 10/8/07 9:15 PM Page 388

**388**

第 13 章 ■ 探寻 C# 规范形式

值得庆幸的是，你有两种方法可以处理这个任务，你可以在前面代码示例的 `Main` 方法末尾看到它们。C# 编译器保证，如果你将 `==` 运算符应用于 `Object` 类型的两个引用，你总是会得到引用相等性。此外，`System.Object` 提供了一个名为 `ReferenceEquals` 的静态方法，它接受两个引用参数，如果标识测试成立则返回 `true`。无论你选择哪种方式，结果都是一样的。

如果你确实更改了某个对象的 `Equals` 的语义含义，最好为你的对象的客户端清楚地记录这一事实。如果你为一个类重写了 `Equals`，我强烈建议你使用自定义属性来标记其语义含义，类似于之前为 `iCloneable` 实现引入的技术。这样，那些从你的类派生并希望更改 `Equals` 语义含义的人可以快速确定他们是否应该在此过程中调用你的实现。为了获得最大效率，自定义属性应服务于文档目的。尽管可以在运行时查找此类属性，但这会非常低效。

■**注意** 你永远不应该从 `Object.Equals` 的实现中抛出异常。相反，应返回 `false` 作为结果。

在整个讨论中，我故意避免谈论相等性运算符，因为将它们视为 `Object.Equals` 之外的额外一层是有益的。支持运算符重载并不是语言符合 CLS 的要求。因此，并非所有针对 CLR 的语言都完全支持它们。Visual Basic 是一种花了很长时间才支持运算符重载的语言，并且它直到 Visual Basic 2005 才开始完全支持它。

Visual Basic .NET 2003 支持在支持运算符重载的语言定义的对象上调用重载运算符，但必须通过为运算符生成的特殊函数名来调用它们。例如，`operator==` 在生成的 IL 代码中通过名称 `op_Equality` 实现。最好的方法是适当地实现 `Object.Equals`，并将任何 `operator==` 或 `operator!=` 的实现基于 `Equals`，同时仅将它们作为对支持它们的语言的一种便利提供。

■**注意** 考虑在你的类型上实现 `IEquatable<T>`，以获得类型安全的 `Equals` 版本。这对于值类型尤其重要，因为类型特定的方法版本可以避免不必要的装箱。

**如果你重写了 Equals，也要重写 GetHashCode**

当对象被用作哈希表的键时，会调用 `GetHashCode`。当哈希表在给定要查找的键后搜索条目时，它会向键询问其哈希码，然后使用该哈希码来识别键所在的哈希桶。一旦找到桶，它就可以查看该键是否在桶中。理论上，搜索桶应该是快速的，因为桶中的键应该非常少。如果你的 `GetHashCode` 方法为支持值相等语义的对象实例返回一个相当唯一的值，就会发生这种情况。

根据前面的讨论，你可以看到，如果你的哈希码算法在两个包含等效值的实例之间返回不同的值，那将是非常糟糕的。

在这种情况下，哈希表可能无法找到你的键所在的桶。因此，如果你为对象重写了 `Equals`，则必须重写 `GetHashCode`。事实上，如果你重写了 `Equals` 而没有重写 `GetHashCode`，C# 编译器会通过一个友好的警告通知你。而且，既然我们都在努力以零警告构建发布代码，我们应该认真对待编译器的警告。

8733c13CMP4.qrk 10/8/07 9:15 PM Page 389

第 13 章 ■ 探寻 C# 规范形式

**389**

■**注意** 前面的讨论应该足以证明，任何用作哈希表键的类型都应该是不可变的。毕竟，`GetHashCode` 值通常是根据对象本身的状态计算的。如果该状态发生变化，那么 `GetHashCode` 结果很可能会随之改变。

`GetHashCode` 的实现应遵循以下规则：

• 如果对于两个实例，`x.Equals(y)` 为 `true`，那么 `x.GetHashCode() == y.GetHashCode()`。
• `GetHashCode` 生成的哈希码不必是唯一的。
• `GetHashCode` 不允许抛出异常。

如果两个实例返回相同的哈希码值，则必须进一步使用 `Equals` 进行比较，以确定它们是否等效。顺便说一句，如果你的 `GetHashCode` 方法非常高效，你可以将 `operator!=` 和 `operator==` 实现的不相等代码路径基于它，因为相同类型的对象的不同哈希码意味着不相等。在某些情况下，以这种方式实现运算符可能更高效，但这完全取决于你的 `GetHashCode` 实现的效率以及你的 `Equals` 方法的复杂性。在某些情况下，使用这种技术时，对运算符的调用可能不如直接调用 `Equals` 高效，但在其他情况下，它们可能会显著提高效率。例如，考虑一个模拟空间中多维点的对象。假设这个点的维度（秩）数量很容易达到数百个。在内部，你可以使用整数数组来表示点的维度。假设你想通过计算数组中维度点的 CRC32 来实现 `GetHashCode` 方法。这也意味着这个 `Point` 类型是不可变的。如果每次调用都计算 CRC32，这个 `GetHashCode` 调用可能会很昂贵。因此，预先计算哈希并将其存储在对象中可能是明智的。在这种情况下，你可以像以下代码所示那样编写相等性运算符：

```csharp
sealed public class Point
{
    // 为清晰起见，省略了其他方法

    public override bool Equals( object other ) {
        bool result = false;
        Point that = other as Point;
        if( that != null ) {
            result = (this.coordinates == that.coordinates);
        }
        return result;
    }

    public override int GetHashCode() {
        return precomputedHash;
    }

    public static bool operator ==( Point pt1, Point pt2 ) {
        if( pt1.GetHashCode() != pt2.GetHashCode() ) {
            return false;
        } else {
            return Object.Equals( pt1, pt2 );
        }
    }
}
```



public static bool operator !=( Point pt1, Point pt2 ) {

8733c13CMP4.qrk 10/8/07 9:15 PM 第 390 页

**390**

第 13 章 ■ 探寻 C# 规范形式

if( pt1.GetHashCode() != pt2.GetHashCode() ) {

return true;

} else {

return !Object.Equals( pt1, pt2 );

}

}

private float[] coordinates;

private int precomputedHash;

}

在此示例中，只要预计算的哈希值足够唯一，重载运算符在某些情况下就能快速执行。在最坏的情况下，除了调用函数获取哈希值之外，还会执行两个整数（即哈希值）之间的额外一次比较。如果对 `Equals` 的调用开销很大，那么这种优化将在大量比较中带来一些性能提升。如果对 `Equals` 的调用开销不大，那么这种技术可能会增加开销，使代码效率降低。最好遵循那句老话：过早优化是糟糕的优化。只有在性能分析器指出了这个方向，并且你确信它会有所帮助时，才应该应用这种优化。

`Object.GetHashCode` 的存在是因为标准库的开发人员认为，能够将任何对象用作哈希表的键会很方便。事实上，并非所有对象都是哈希键的理想候选。通常，最好使用不可变类型作为哈希键。标准库中一个很好的不可变类型示例是 `System.String`。一旦创建了这样的对象，就永远无法更改它。因此，对同一个字符串实例调用 `GetHashCode` 保证始终返回相同的值。为可变对象生成哈希码则变得更加困难。在这些情况下，最好基于可变对象内部不可变字段的计算来实现 `GetHashCode`。

详细阐述生成哈希码的算法超出了本书的范围。我建议你参考 Donald E. Knuth 的《计算机程序设计艺术，第 3 卷：排序与查找，第二版》（马萨诸塞州波士顿：Addison-Wesley Professional，1998 年）。为了举例说明，假设你想为 `ComplexNumber` 类型实现 `GetHashCode`。一种解决方案是基于复数的模来计算哈希值，如下例所示：

using System;

public sealed class ComplexNumber

{

public ComplexNumber( double real, double imaginary ) {

this.real = real;

this.imaginary = imaginary;

}

public override bool Equals( object other ) {

bool result = false;

ComplexNumber that = other as ComplexNumber;

if( that != null ) {

result = (this.real == that.real) &&

(this.imaginary == that.imaginary);

}

return result;

}

public override int GetHashCode() {

return (int) Math.Sqrt( Math.Pow(this.real, 2) *

Math.Pow(this.imaginary, 2) );

8733c13CMP4.qrk 10/8/07 9:15 PM 第 391 页

第 13 章 ■ 探寻 C# 规范形式

**391**

}

public static bool operator ==( ComplexNumber num1, ComplexNumber num2 ) {

return Object.Equals(num1, num2);

}

public static bool operator !=( ComplexNumber num1, ComplexNumber num2 ) {

return !Object.Equals(num1, num2);

}

// 为清晰起见，省略了其他方法

private readonly double real;

private readonly double imaginary;

}

这个 `GetHashCode` 算法并非旨在成为一个高效的示例。事实上，它根本不高效率，因为它基于复杂的浮点数学例程。此外，舍入操作可能导致许多复数落入同一个桶中。在这种情况下，哈希表的效率会降低。我将把更高效的算法作为练习留给读者。

请注意，出于效率考虑，我没有使用 `GetHashCode` 方法来实现 `operator!=`。但更重要的是，我依赖静态的 `Object.Equals` 方法来比较它们是否相等。这个便捷的方法在调用实例的 `Equals` 方法之前会检查引用是否为 null，从而省去了你自己进行此检查的麻烦。如果我使用 `GetHashCode` 来实现 `operator!=`，我就必须在调用 `GetHashCode` 之前检查引用是否为 null。另外，请注意，用于计算哈希码的两个字段都是不可变的。因此，只要该对象的实例存在，它就会始终返回相同的哈希码值。事实上，你可以考虑在首次计算哈希码值后将其缓存起来，以获得更高的效率。

**对象是否支持排序？**

有时你会为那些旨在存储在集合中的对象设计一个类。当该集合中的对象需要排序时（例如通过对 `ArrayList` 调用 `Sort`），你需要一个定义良好的机制来比较两个对象。基类库设计者提供的模式依赖于实现以下 `IComparable` 接口：5

public interface IComparable

{

int CompareTo( object obj );

}

同样，这些接口中的另一个也仅包含一个方法。值得庆幸的是，`IComparable` 没有像 `ICloneable` 和 `IDisposable` 那样包含同样多的陷阱。`CompareTo` 方法相当直接。它可以返回一个正数、负数或零的值。表 13-1 列出了返回值的含义。

**表 13-1.** *IComparable.CompareTo* 返回值的含义

**CompareTo 返回值**

**含义**

正数

this > obj

零

this == obj

负数

this < obj

5.
对于值类型，你应该考虑使用第 10 章中介绍的泛型 `IComparable<T>` 接口。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 392 页

**392**

第 13 章 ■ 探寻 C# 规范形式

在实现 `IComparable.CompareTo` 时，你应该注意几点。首先，请注意返回值规范并未说明返回整数的实际值。它只定义了返回值的符号。因此，要表示 `this` 小于 `obj` 的情况，你可以简单地返回 `-1`。当你的对象表示一个具有整数含义的值时，一种计算比较值的有效方法是两者相减。将返回值视为不等程度的指示可能很诱人。尽管这是可能的，但我不推荐这样做，因为依赖这样的实现超出了 `IComparable` 规范的范围，并且不能期望所有对象都这样做。

其次，请记住，`CompareTo` 没有为无法比较两个对象的情况提供返回值定义。由于 `CompareTo` 的参数类型是 `System.Object`，你很容易尝试比较一个 `Apple` 实例和一个 `Orange` 实例。在这种情况下，无法进行比较，你必须通过抛出 `ArgumentException` 对象来指示这一点。

最后，从语义上讲，`IComparable` 接口是 `Object.Equals` 的超集。如果你从一个重写了 `Equals` 并实现了 `IComparable` 的对象派生，那么明智的做法是：要么在你的派生类中同时重写 `Equals` 并重新实现 `IComparable`，要么两者都不做。你需要确保你的 `Equals` 和 `CompareTo` 实现彼此保持一致。

基于所有这些信息，一个符合规范的 `IComparable` 接口应遵守以下规则：

• `x.CompareTo(x)` 必须返回 0。这是自反性属性。
• 如果 `x.CompareTo(y) == 0`，那么 `y.CompareTo(x)` 必须等于 0。这是对称性属性。
• 如果 `x.CompareTo(y) == 0` 且 `y.CompareTo(z) == 0`，那么 `x.CompareTo(z)` 必须等于 0。这是传递性属性。
• 如果 `x.CompareTo(y)` 返回一个非零值，那么 `y.CompareTo(x)` 必须返回一个符号相反的非零值。换句话说，该语句表明如果 `x < y`，那么 `y > x`；或者如果 `x > y`，那么 `y < x`。



• 如果 `x.CompareTo(y)` 返回非零值，且 `y.CompareTo(z)` 返回与前者符号相同的非零值，那么 `x.CompareTo(y)` 必须返回与前两者符号相同的非零值。换言之，该语句表明：若 x < y 且 y < z，则 x < z；若 x > y 且 y > z，则 x > z。

以下代码展示了 `ComplexNumber` 类的修改形式，该类实现了 `IComparable` 接口，并同时将部分代码整合到私有辅助方法中：

```csharp
using System;

public sealed class ComplexNumber : IComparable
{
    public ComplexNumber( double real, double imaginary ) {
        this.real = real;
        this.imaginary = imaginary;
    }

    public override bool Equals( object other ) {
        bool result = false;
        ComplexNumber that = other as ComplexNumber;
        if( that != null ) {
            result = InternalEquals( that );
        }
        return result;
    }

    public override int GetHashCode() {
        return (int) this.Magnitude;
    }

    public static bool operator ==( ComplexNumber num1, ComplexNumber num2 ) {
        return Object.Equals(num1, num2);
    }

    public static bool operator !=( ComplexNumber num1, ComplexNumber num2 ) {
        return !Object.Equals(num1, num2);
    }

    public int CompareTo( object other ) {
        ComplexNumber that = other as ComplexNumber;
        if( that == null ) {
            throw new ArgumentException( "Bad Comparison!" );
        }
        int result;
        if( InternalEquals(that) ) {
            result = 0;
        } else if( this.Magnitude > that.Magnitude ) {
            result = 1;
        } else {
            result = -1;
        }
        return result;
    }

    private bool InternalEquals( ComplexNumber that ) {
        return (this.real == that.real) &&
               (this.imaginary == that.imaginary);
    }

    public double Magnitude {
        get {
            return Math.Sqrt( Math.Pow(this.real, 2) +
                              Math.Pow(this.imaginary, 2) );
        }
    }

    // 为清晰起见，省略了其他方法
    private readonly double real;
    private readonly double imaginary;
}
```

**对象是否可格式化？**

当你创建一个新对象（或值类型的实例）时，它会从 `System.Object` 继承一个名为 `ToString` 的方法。该方法不接受参数，仅返回对象的字符串表示形式。在所有情况下，如果对对象调用 `ToString` 有意义，就需要重写此方法。`System.Object` 提供的默认实现仅返回对象类型名称的字符串表示形式，这对于需要基于其内部状态生成字符串表示的对象来说显然毫无用处。你应该始终考虑为所有类型重写 `Object.ToString`，即使只是为了方便将对象状态记录到调试输出日志中。

`Object.ToString` 对于快速获取对象的字符串表示形式很有用；但有时它还不够。例如，考虑之前的 `ComplexNumber` 示例。假设你想为该类提供一个 `ToString` 重写。一个显而易见的实现是将复数输出为一对括号内的有序对，例如 `"(1, 2)"`。

然而，`ComplexNumber` 的实部和虚部都是 `double` 类型。此外，浮点数在不同区域设置中的显示方式并不相同。美国人使用句点分隔浮点数的小数部分，而大多数欧洲人使用逗号。如果利用线程附带的默认区域设置信息，这个问题很容易解决。通过访问 `System.Threading.Thread.CurrentThread.CurrentCulture` 属性，你可以获取默认区域设置信息的引用，这些信息详细说明了如何表示数值（包括货币金额），以及如何表示时间和日期值。

■**注意** 我将在第 8 章更详细地介绍全球化和区域设置信息。

默认情况下，`CurrentCulture` 属性允许你访问 `System.Globalization.DateTimeFormatInfo` 和 `System.Globalization.NumberFormatInfo`。利用这些对象提供的信息，你可以以适合应用程序运行所在机器默认区域设置的格式输出 `ComplexNumber`。请查看第 8 章了解其工作原理的示例。

这个解决方案看起来相当简单。然而，你必须意识到，有时使用默认区域设置是不够的，你的对象用户可能需要指定使用哪种区域设置。不仅如此，用户可能还想指定输出的精确格式。例如，用户可能希望 `ComplexNumber` 实例的实部和虚部仅显示五位有效数字，同时使用德语区域设置信息。如果你为服务器开发软件，就会知道需要这种能力。一家在美国运行金融服务服务器并处理来自日本的请求的公司，希望以日本文化习惯的格式显示日元。你需要指定对象通过 `ToString` 转换为字符串时的格式化方式，而无需事先更改线程上的 `CurrentCulture`。

事实上，标准库为此提供了一个接口。当类或结构需要具备响应此类请求的能力时，它应实现 `IFormattable` 接口。以下代码展示了看似简单的 `IFormattable` 接口。然而，不要被它简单的表象所迷惑，因为根据对象的复杂程度，实现起来可能颇具技巧：

```csharp
public interface IFormattable
{
    string ToString( string format, IFormatProvider formatProvider );
}
```

我们先考虑第二个参数。如果客户端为 `formatProvider` 传递了 `null`，则应默认使用如前所述的当前线程附带的区域设置信息。但如果 `formatProvider` 不为 `null`，则需要通过 `IFormatProvider.GetFormat` 方法从提供者获取格式化信息。`IFormatProvider` 接口如下所示：

```csharp
public interface IFormatProvider
{
    object GetFormat( Type formatType );
}
```

为了尽可能通用，标准库的设计者将 `GetFormat` 设计为接受一个 `System.Type` 类型的对象。因此，对于实现 `IFormatProvider` 的对象可能支持的类型，该接口是可扩展的。如果你打算开发需要返回尚未定义的格式化信息的自定义格式提供程序，这种灵活性非常有用。

标准库提供了一个 `System.Globalization.CultureInfo` 类型，它很可能满足你的所有需求。`CultureInfo` 对象实现了 `IFormatProvider` 接口，你可以将其实例作为第二个参数传递给 `IFormattable.ToString`。稍后，当我修改 `ComplexNumber` 示例时，会展示其用法示例；但首先，让我们看看 `ToString` 的第一个参数。



`ToString` 的格式参数允许你指定如何格式化特定数字。格式提供程序可以描述如何根据文化偏好显示日期或货币，但你首先仍需知道如何格式化对象。标准库中的所有类型（例如 `Int32`）都支持 MSDN 库中“标准数字格式字符串”所描述的标准格式说明符。简而言之，格式字符串由一个指定格式的字母组成，后跟一个介于 0 到 99 之间的可选数字，用于声明精度。例如，你可以指定一个 `double` 以五位有效数字的浮点数形式输出，使用 `F5`。并非所有类型都需要支持所有格式，但有一种格式除外——`G` 格式，代表“常规”。实际上，当你对标准库中的大多数对象调用无参数的 `Object.ToString` 时，得到的就是 `G` 格式。某些类型在特殊情况下会忽略格式规范。例如，`System.Double` 可以包含表示 `NaN`（非数字）、`PositiveInfinity` 或 `NegativeInfinity` 的特殊值。在这种情况下，`System.Double` 会忽略格式规范，并显示由 `NumberFormatInfo` 提供的、适合当前文化的符号。

格式说明符也可以由自定义格式字符串组成。自定义格式字符串允许用户通过使用 MSDN 库中“自定义数字格式字符串”所描述的语法，来指定数字的确切布局以及混合的字符串字面量等。客户端可以为负数指定一种格式，为正数指定另一种格式，为零值指定第三种格式。我不会花时间详细说明这些不同的格式化功能。相反，我建议你参考 MSDN 资料以获取关于它们的详细信息。

如你所见，实现 `IFormattable.ToString` 可能相当繁琐，尤其是当你的格式字符串可能高度定制时。然而，在许多情况下——`ComplexNumber` 示例就是其中之一——你可以依赖标准类型的 `IFormattable` 实现。由于 `ComplexNumber` 使用 `System.Double` 来表示其实部和虚部，你可以将大部分工作委托给 `System.Double` 上的 `IFormattable` 实现。让我们看看对 `ComplexNumber` 示例的修改，以支持 `IFormattable`。假设 `ComplexNumber` 类型接受格式字符串的方式与 `System.Double` 完全相同，并且复数的每个分量都将使用相同的格式输出。当然，更好的实现可能会提供更多功能，例如允许你指定输出应采用笛卡尔坐标格式还是极坐标格式，但我将把它留作练习：using System;

using System.Globalization;

public sealed class ComplexNumber : IFormattable

{

public ComplexNumber( double real, double imaginary ) {

this.real = real;

this.imaginary = imaginary;

}

8733c13CMP4.qrk 10/8/07 9:15 PM Page 396

**396**

第 13 章 ■ 探寻 C# 规范形式

public override string ToString() {

return ToString( "G", null );

}

// IFormattable 实现

public string ToString( string format,

IFormatProvider formatProvider ) {

string result = "(" +

real.ToString(format, formatProvider) +

" " +

real.ToString(format, formatProvider) +

")";

return result;

}

// 为清晰起见，省略了其他方法

private readonly double real;

private readonly double imaginary;

}

public sealed class EntryPoint

{

static void Main() {

ComplexNumber num1 = new ComplexNumber( 1.12345678,

2.12345678 );

Console.WriteLine( "US 格式: {0}",

num1.ToString( "F5",

new CultureInfo("en-US") ) );

Console.WriteLine( "DE 格式: {0}",

num1.ToString( "F5",

new CultureInfo("de-DE") ) );

Console.WriteLine( "Object.ToString(): {0}",

num1.ToString() );

}

}

以下是运行此示例的输出：

US 格式: (1.12346 2.12346)

DE 格式: (1,12346 2,12346)

Object.ToString(): (1.12345678 2.12345678)



在 Main 方法中，请注意两个不同 CultureInfo 实例的创建和使用。首先，ComplexNumber 使用美国文化格式输出，其次，使用德国文化格式输出。在这两种情况下，我都指定仅使用五位有效数字来输出字符串。你会看到 System.Double 对 IFormattable.ToString 的实现甚至按预期对结果进行了四舍五入。最后，你可以看到 Object.ToString 的重写被实现为使用 G（常规）格式委托给 IFormattable.ToString 方法。

当你的对象的客户端对其有特定的格式化需求时，IFormattable 为它们提供了强大的能力。然而，这种能力是以实现成本为代价的。

实现 IFormattable.ToString 可能是一项非常注重细节的任务，需要花费大量时间和精力。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 397 页

第 13 章 ■ 寻找 C# 规范形式

**397**

**对象是否可转换？**

C# 编译器通过生成使用 conv IL 指令的 IL 代码，为通过强制转换将简单的内置值类型（例如 int 和 long）的实例从一种类型转换为另一种类型提供支持。conv 指令对于简单的内置类型效果很好，但是当你想将字符串转换为整数或反之亦然时，该怎么办？编译器无法自动为你完成此操作，因为此类转换可能很复杂，甚至需要参数，例如文化信息。

.NET 框架提供了几种完成此任务的方法。对于无法通过强制转换完成的非平凡转换，你应该依赖 System.Convert 类。我不会在此列出 Convert 实现的函数，因为列表非常长。我鼓励你在 MSDN 库中查找它。Convert 类包含将几乎任何内置类型转换为另一种类型（只要合理）的方法。因此，如果你想将 double 转换为 String，只需调用 ToString 静态方法，并将 double 传递给它，如下所示：
static void Main()
{
    double d = 12.1;
    string str = Convert.ToString( d );
}

与 IFormattable.ToString 类似，Convert.ToString 有各种重载，也允许你传递 CultureInfo 对象或任何其他支持 IFormatProvider 的对象，以便在进行转换时指定文化信息。你也可以使用其他方法，例如 ToBoolean 和 ToUint32。方法名称的一般模式显然是 ToXXX，其中 XXX 是你正在转换的目标类型。System.Convert 甚至有方法将字节数组与 base64 编码的字符串相互转换。如果你在 XML 文本或任何其他基于文本的介质中存储任何二进制数据，你会发现这些方法非常方便。

Convert 通常能满足你在内置类型之间的大部分转换需求。它是将一种类型的对象转换为另一种类型的一站式服务。仅通过查看它支持的大量方法，你就可以看到这一点。但是，当你的转换涉及 Convert 不知道的自定义类型时，会发生什么？答案在于 Convert.ChangeType 方法。

ChangeType 是 System.Convert 的可扩展性机制。它有多个重载，包括一些接受用于文化信息的格式提供程序的重载。然而，总体思路是它接受一个对象引用，并将其转换为传入的 System.Type 对象所表示的类型。

考虑以下代码，它使用了前面示例中的 ComplexNumber，并尝试使用 System.Convert.ChangeType 将其转换为字符串：

using System;

public sealed class ComplexNumber
{
    public ComplexNumber( double real, double imaginary ) {
        this.real = real;
        this.imaginary = imaginary;
    }
    // 为清晰起见，省略了其他方法
    private readonly double real;
    private readonly double imaginary;
}

public sealed class EntryPoint
{
8733c13CMP4.qrk 10/8/07 9:15 PM 第 398 页

**398**

第 13 章 ■ 寻找 C# 规范形式

    static void Main() {
        ComplexNumber num1 = new ComplexNumber( 1.12345678, 2.12345678 );
        string str =
            (string) Convert.ChangeType( num1, typeof(string) );
    }
}

你会发现代码编译得很好。但是，在运行时你会感到惊讶，因为你会发现它抛出了一个 InvalidCastException，并显示消息“对象必须实现 IConvertible。”尽管 ChangeType 是 System.Convert 的可扩展性机制，但可扩展性并非免费。你必须做一些工作才能使 ChangeType 与 ComplexNumber 一起工作。而且，正如你可能猜到的，所需的工作是实现 IConvertible 接口。

在转换对象时，IConvertible 接口是最后的防线。如果你希望你的自定义对象与 System.Convert 以及用户可能希望执行的转换类型良好协作，那么你最好实现 IConvertible。与 System.Convert 一样，我不会在此列出 IConvertible 方法，因为数量相当多。我鼓励你在 MSDN 文档中查找它们。你会看到每个内置类型都有一个转换方法。

此外，Convert 使用一个包罗万象的方法 IConvertible.ToType 来将一种自定义类型转换为另一种自定义类型。此外，IConvertible 方法接受一个格式提供程序，以便你可以向转换方法提供文化信息。

请记住，当你实现一个接口时，你需要为该接口的所有方法提供实现。但是，如果某个特定的转换对你的对象没有意义，那么你可以抛出一个 InvalidCastException。自然地，对于任何它不支持转换的泛型类型，你的实现肯定会在 IConvertible.ToType 内部抛出异常。

总而言之，在 C# 中似乎有很多方法可以将一种类型转换为另一种类型，而事实上确实如此。然而，一般的经验法则是，当强制转换不起作用时，依赖 System.Convert。此外，你的自定义对象（例如 ComplexNumber 类）应该实现 IConvertible，以便它们可以与 System.Convert 类协同工作。

■**注意** C# 提供了转换运算符，允许你基本上完成与实现 IConvertible 相同的事情。但是，C# 隐式和显式转换运算符不符合 CLS。因此，并非所有使用你的 C# 代码的语言都可以调用它们来进行转换。建议你不要仅依赖它们来处理转换。当然，如果你的项目使用支持转换运算符的 .NET 语言编写，那么你可以专门使用它们，但建议你也支持 IConvertible。

.NET 框架提供了另一种类型的转换机制，它通过 System.ComponentModel.TypeConverter 工作。它是另一个转换器，位于需要转换的对象实例的类外部，例如 System.Convert。使用 TypeConverter 的优点是你可以在 IDE 中的设计时以及运行时使用它。你为你的类创建自己的特殊类型转换器，该转换器派生自 TypeConverter，然后通过 TypeConverterAttribute 将你的新类型转换器关联到你的类。在设计时，IDE 可以检查你的类型的元数据，并根据从元数据收集到的信息，创建你的类型转换器的实例。这样，它就可以将你的类型转换为它认为适合使用的表示形式，反之亦然。我不会深入介绍创建 TypeConverter 派生类的细节，但如果你想要更多信息，请在 MSDN 文档中查找“通用类型转换”主题。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 399 页

第 13 章 ■ 寻找 C# 规范形式

**399**

**始终优先考虑类型安全**



你已经知道 C# 是一种强类型语言。强类型语言及其编译器构成了一对动态组合，能够在错误发生之前就将其嗅探出来。尽管托管世界中的每个对象都派生自 `System.Object`，但通过 `System.Object` 引用来泛化地处理每个对象并非良策。原因之一是效率问题；例如，如果你要通过 `System.Object` 引用来维护一个 `Employee` 对象的集合，那么在调用它们的 `Evaluate` 方法之前，你总是需要先将这些实例强制转换为 `Employee` 类型。虽然当使用引用类型且转换成功时，这种低效问题并不明显，但对于值类型来说，这个问题会被放大数个数量级，因为 IL 代码中会生成不必要的装箱操作。我将在后续关于值类型的章节中讨论装箱的低效问题。在使用引用类型时，所有这些强制转换的最大问题在于转换失败并抛出异常。通过使用强类型，你可以在编译时捕获并处理这些问题。

另一个倾向于使用强类型的重要原因与错误捕获有关。考虑实现 `ICloneable` 等接口的情况。请注意，`Clone` 方法返回一个类型为 `Object` 的实例。显然，这样做是为了让该接口能够泛化地适用于所有类型。然而，这可能会付出代价。

C++ 和 C# 都是强类型语言。每个变量都用类型声明。随之而来的是类型安全，编译器提供这种安全来帮助你避免错误。例如，它阻止你将 `MonkeyWrench` 类的实例赋值给 `Apple` 类的实例。然而，C#（以及 C++）允许你以类型安全性较低的方式工作。你可以通过 `Object` 类型来引用每个对象；但这样做会抛弃类型安全，并且只要两个引用都是 `Object` 类型，编译器就会允许你将 `MonkeyWrench` 类型的实例赋值给 `Apple` 类型的实例。不幸的是，即使代码能够编译，一旦 CLR 执行代码并意识到你试图进行何种疯狂操作时，你仍面临产生运行时错误的风险。因此，你越是利用编译器的类型安全，它就能在编译时检测到越多的错误，而在编译时捕获错误*总是*比在运行时捕获错误更可取。

让我们更仔细地看看问题的效率方面。当你需要向下转换为实际类型时，泛化地处理对象可能会带来运行时低效。实际上，对于 C# 中的托管引用类型，这种效率损失非常微小，除非你在循环中多次执行此操作。

在某些情况下，如果你为定义良好的方法提供类型安全的实现，C# 编译器将生成效率高得多的代码。考虑 C# 中这个典型的 `foreach` 语句：`foreach( Employee emp in collection ) { // 执行某些操作 }`

简单来说，这段代码会遍历 `collection` 中的所有项。在 `foreach` 语句的主体中，一个类型为 `Employee` 的变量 `emp` 在迭代期间引用集合中的当前项。C# 编译器对集合强制执行的一条规则是，它必须实现一个名为 `GetEnumerator` 的公共方法，该方法返回一个用于枚举集合中项的类型。此方法是通过集合类型实现 `IEnumerable` 接口来实现的，并且通常返回一个针对所包含对象集合的前向迭代器。6

对于枚举器类型，其中一条规则是它必须实现一个名为 `Current` 的公共属性，该属性允许访问当前元素。此属性是 `IEnumerator` 接口的一部分；但请注意，`IEnumerator.Current` 的类型是 `System.Object`。这引出了关于 `foreach` 语句的另一条规则。该规则指出，`IEnumerator.Current` 的对象类型，即实际 6。



我在这里使用“*通常*”这个词，是因为迭代器也可能是反向迭代器。在第 9 章中，我将展示如何轻松创建实现 `IEnumerator` 的反向和双向迭代器。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 400 页

**400**

第 13 章 ■ 探寻 C#规范形式

`object` 类型，必须能够显式转换为 `foreach` 语句中迭代器的类型，在本例中为 `Employee` 类型。如果你的集合枚举器将其 `Current` 属性类型化为 `System.Object`，编译器就必须始终执行到 `Employee` 类型的强制转换。然而，你可以看到，如果你的枚举器上的 `Current` 属性类型化为 `Employee`，编译器可以生成更高效的代码。

那么，在 C#世界中，你能做些什么来改善这种情况呢？基本上，每当你实现一个包含返回值为非类型化方法的接口时，考虑使用显式接口实现来隐藏该类公共接口中的方法，同时在该类的公共接口中实现一个类型更安全的版本。让我们看一个使用 `IEnumerator` 接口的例子：

```csharp
using System;
using System.Collections;

public class Employee
{
    public void Evaluate() {
        Console.WriteLine( "Evaluating Employee..." );
    }
}

public class WorkForceEnumerator : IEnumerator
{
    public WorkForceEnumerator( ArrayList employees ) {
        this.enumerator = employees.GetEnumerator();
    }

    public Employee Current {
        get {
            return (Employee) enumerator.Current;
        }
    }

    object IEnumerator.Current {
        get {
            return enumerator.Current;
        }
    }

    public bool MoveNext() {
        return enumerator.MoveNext();
    }

    public void Reset() {
        enumerator.Reset();
    }

    private IEnumerator enumerator;
}

public class WorkForce : IEnumerable
{
    public WorkForce() {
        employees = new ArrayList();
    }

8733c13CMP4.qrk 10/8/07 9:15 PM 第 401 页

第 13 章 ■ 探寻 C#规范形式

**401**

    // 为了演示，我们在这里添加一个员工。
    employees.Add( new Employee() );
}

    public WorkForceEnumerator GetEnumerator() {
        return new WorkForceEnumerator( employees );
    }

    IEnumerator IEnumerable.GetEnumerator() {
        return new WorkForceEnumerator( employees );
    }

    private ArrayList employees;
}

public class EntryPoint
{
    static void Main() {
        WorkForce staff = new WorkForce();
        foreach( Employee emp in staff ) {
            emp.Evaluate();
        }
    }
}
```

仔细看这个例子，注意接口中非类型化版本的方法是如何被显式实现的。请记住，要访问这些方法，你必须先将实例转换为接口类型。然而，编译器在生成 `foreach` 循环时并不会这样做。相反，它只会查找符合已提及规则的方法。7 因此，它会找到强类型版本并使用它们。我鼓励你使用调试器单步执行代码，看看实际效果。事实上，这些类型甚至不需要实现它们所实现的接口——即 `IEnumerable` 和 `IEnumerator`。你可以注释掉接口名称，只实现与接口中方法签名匹配的方法。此外，你可以通过使用泛型（我在第 11 章中介绍过）来使这段代码效率更高。

让我们更仔细地看看编译器生成的 `foreach` 循环，以便更好地了解你能获得哪些效率提升。在下面的代码中，我移除了接口方法的强类型版本，正如预期的那样，从外部角度来看，该示例的运行方式与之前几乎相同：

```csharp
using System;
using System.Collections;

public class Employee
{
    public void Evaluate() {
        Console.WriteLine( "Evaluating Employee..." );
    }
}
```

7. 这种技术通常被称为*鸭子类型*。鸭子类型是一种编程风格，类型通过实现契约中定义的方法（而不是继承自特定类型或接口）来实现契约或接口。更多信息，请参考 http://en.wikipedia.org/wiki/Duck_typing。



8733c13CMP4.qrk 10/8/07 9:15 PM 第 402 页

**402**

第 13 章 ■ 探寻 C#规范形式

public class WorkForceEnumerator : IEnumerator

{

public WorkForceEnumerator( ArrayList employees ) {

this.enumerator = employees.GetEnumerator();

}

**public object Current {**

get {

return enumerator.Current;

}

}

public bool MoveNext() {

return enumerator.MoveNext();

}

public void Reset() {

enumerator.Reset();

}

private IEnumerator enumerator;

}

public class WorkForce : IEnumerable

{

public WorkForce() {

employees = new ArrayList();

// 为演示目的，在此添加一名员工。

employees.Add( new Employee() );

}

**public IEnumerator GetEnumerator() {**

return new WorkForceEnumerator( employees );

}

private ArrayList employees;

}

public class EntryPoint

{

static void Main() {

WorkForce staff = new WorkForce();

foreach( Employee emp in staff ) {

emp.Evaluate();

}

}

}

当然，生成的 IL 代码效率并不高。要查看 foreach 循环中的效率提升，你需要将每个示例的编译版本加载到 ILDASM 中，并打开 Main 方法的 IL 代码。你会看到弱类型示例中包含了强类型示例所没有的额外 castclass 指令。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 403 页

第 13 章 ■ 探寻 C#规范形式

**403**

在我的开发机器上，我将 foreach 循环在一个紧凑循环中运行了 20,000,000 次，以创建一个粗略的基准测试。类型化版本的枚举器比非类型化版本快了 15%。如果你正在为下一款畅销的 Managed DirectX 游戏编写游戏循环，这将是一个相当可观的性能提升。

**使用不可变引用类型**

在创建设计良好的契约或接口时，你应始终考虑契约中声明的类型的可变性或不可变性。例如，如果你有一个接受参数的方法，你应该考虑该方法修改参数是否合理。假设你想确保方法体不能修改参数。如果参数是一个没有使用 ref 关键字传递的值类型，那么该方法会收到该参数的一个副本，并且可以保证源值不会被修改。然而，对于引用类型，情况要复杂得多，因为复制的是引用本身，而不是引用所指向的对象。

■**注意** 如果你有 C++背景，你会注意到不可变性是通过 const 关键字实现的。遵循这种技术就是做到 const 正确性。尽管对于那些因 C#不支持 const 而感到不满的人来说，C++可能显得更优越，但请记住，在 C++中，你可以使用 const_cast 来去除 const 属性。因此，不可变实现实际上优于 C++的 const 关键字，因为你不能简单地将其强制转换掉。

标准库中一个不可变类的绝佳例子是 System.String。一旦你创建了一个 String 对象，你就永远无法更改它。这是无法绕过的；该类就是这样设计的。你可以创建副本，这些副本可以是原对象的修改版本，但在原对象的整个生命周期内，除非使用不安全代码，否则你根本无法更改原始实例。如果你理解了这一点，你可能开始明白我的意图了：对于一个基于引用的对象，要将其传入方法，并保证客户端在方法调用期间该对象不会改变，那么该对象本身必须是不可变的。

在像 CLR 这样默认通过引用持有对象的世界里，这种不可变性的概念变得非常重要。假设 System.String 是可变的，并且假设你可以编写一个如下虚构的方法：public void PrintString( string theString )

{

// 假设下面这行代码不会创建新的
// String 实例，而是修改 theString
theString += ": there, I printed it!";
Console.WriteLine( theString );

}



想象一下，当调用者在调用此方法的代码中继续执行时，发现他们的字符串末尾被附加了额外内容，该有多沮丧。这就是如果 `System.String` 是可变的可能发生的情况。你可以看到，String 的不可变性是有原因的，也许你应该考虑在你的设计中加入同样的能力。

对于必须可变的对象，解决 C# const 参数问题有多种方法。一个通用的解决方案是，如果你希望客户端能够将对象的 const 版本传递给参数，那么为你创建的每个可变类创建两个类。举个例子，让我们重新审视之前的 `ComplexNumber` 类。如果作为对象而非值类型实现，`ComplexNumber` 是成为不可变类型的绝佳候选，类似于 `String`。在这种情况下，像 `ComplexNumber.Add` 这样的操作需要生成一个新的 `ComplexNumber` 实例，而不是修改 `this` 引用的对象。但为了论证，让我们考虑一下，如果允许 `ComplexNumber` 可变，你会想怎么做。你可以通过读写属性来访问实部和虚部字段。但是，你如何能够将对象传递给一个方法，并保证该方法不会通过访问其中一个属性的 setter 来改变它呢？与许多其他面向对象设计一样，一个答案是引入另一个类的技术。考虑以下代码：

```csharp
using System;

public sealed class ComplexNumber
{
    public ComplexNumber( double real, double imaginary ) {
        this.real = real;
        this.imaginary = imaginary;
    }

    public double Real {
        get {
            return real;
        }
        set {
            real = value;
        }
    }

    public double Imaginary {
        get {
            return imaginary;
        }
        set {
            imaginary = value;
        }
    }

    // 为清晰起见，省略了其他方法
    private double real;
    private double imaginary;
}

public sealed class ConstComplexNumber
{
    public ConstComplexNumber( ComplexNumber pimpl ) {
        this.pimpl = pimpl;
    }

    public double Real {
        get {
            return pimpl.Real;
        }
    }

    public double Imaginary {
        get {
            return pimpl.Imaginary;
        }
    }

    private readonly ComplexNumber pimpl;
}

public sealed class EntryPoint
{
    static void Main() {
        ComplexNumber someNumber = new ComplexNumber( 1, 2 );
        SomeMethod( new ConstComplexNumber(someNumber) );

        // 根据 ConstComplexNumber 的约定，我们保证此时 someNumber 未被更改。
    }

    static void SomeMethod( ConstComplexNumber number ) {
        Console.WriteLine( "( {0}, {1} )",
                           number.Real,
                           number.Imaginary );
    }
}
```

注意，我引入了一个名为 `ConstComplexNumber` 的垫片类。当一个方法想要接受一个 `ComplexNumber` 对象，但保证不会更改该参数时，它会接受一个 `ConstComplexNumber` 而不是 `ComplexNumber`。当然，对于 `ComplexNumber` 的情况，最好的解决方案是首先将其实现为不可变类型。9 但是，你可以很容易地想象一个比 `ComplexNumber` 复杂得多的类（无意双关……真的！），它可能需要类似的技术来保证方法不会修改它的实例。

与软件设计中的许多问题一样，你可以通过多种方式实现相同的目标。这种垫片技术并不是解决这个问题的唯一方法。你也可以使用接口来实现相同的目标。你可以定义一个接口来声明所有修改对象的方法——例如，`IModifiableComplexNumber`——以及另一个接口来声明不修改对象的方法——例如，`IConstantComplexNumber`。然后，你可以创建第三个接口 `IComplexNumber`，它从这两个接口派生，最后，`ComplexNumber` 将实现 `IComplexNumber` 接口。对于必须将参数视为不可变的方法，你可以简单地将实例作为 `IConstantComplexNumber` 类型传递。



在您将这些技巧视为学术练习而弃之不顾之前，请花些时间思考并理解不可变性在健壮软件设计中的强大力量。C++ 社区中之所以存在大量关于常量正确性的文章，是有充分理由的。而且，您没有理由不将这些相同的技巧应用到您的 C# 设计中。

**值类型的规范形式**

在研究值类型的规范形式概念时，您会发现一些适用于引用类型的概念在此也同样适用。然而，两者之间也存在许多显著差异。

对于那些对这个领域奇特名称感到好奇的人，可以阅读 Herb Sutter 所著的 *Exceptional C++: 47 Engineering Puzzles, Programming Problems, and Solutions*（波士顿，马萨诸塞州：Addison-Wesley Professional，2000 年）中关于 Pimpl 惯用法的内容。

为了避免这种复杂的纠缠，.NET Framework 定义的许多值类型实际上都是不可变的。

8733c13CMP4.qrk 10/8/07 9:15 PM Page 406

**406**

第 13 章 ■ 探寻 C# 规范形式

例如，在值类型上实现 `ICloneable` 是没有意义的。从技术上讲，您可以这样做，但由于 `ICloneable` 返回一个 `Object` 类型的实例，您的值类型对 `ICloneable.Clone` 的实现很可能只是返回其自身的装箱副本。只要您的值类型不包含任何引用类型，您只需将一个值类型实例转换为对 `System.Object` 的引用，就能获得完全相同的行为。事实上，您可以认为包含可变引用类型的值类型近乎于糟糕的设计。值类型最适合用于不可变的、轻量级的数据块。因此，只要您的值类型所包含的引用类型是不可变的——例如类似于 `System.String`——您就无需担心在值类型上实现 `ICloneable`。如果您发现自己被迫在值类型上实现 `ICloneable`，请仔细审视一下设计。您的值类型很可能应该是一个引用类型。

值类型不需要终结器，事实上，C# 也不允许您通过结构体上的析构器语法来创建终结器。类似地，值类型也无需实现 `IDisposable` 接口，除非它们通过引用包含实现了 `IDisposable` 的对象，或者它们持有了稀缺的系统资源。在这些情况下，值类型实现 `IDisposable` 就很重要。实际上，您可以将 `using` 语句与实现了 `IDisposable` 的值类型一起使用。

■**提示** 由于值类型无法实现终结器，因此即使使用者忘记显式调用 `Dispose`，它们也无法保证 `Dispose` 中的清理代码一定会执行。因此，应避免在值类型中声明引用类型的字段。如果该字段是一个需要释放的值类型，您无法保证释放操作会发生。

值类型和引用类型确实共享许多实现惯用法。例如，两者都适合考虑实现 `IComparable`、`IFormattable`，以及可能的 `IConvertible`。

在本节的剩余部分，我将介绍在设计值类型时应该应用的各种规范概念。具体来说，您需要重写 `Equals` 以获得更高的运行时效率，并且需要了解值类型实现接口意味着什么。

让我们开始吧。

**重写 Equals 以获得更好的性能**

您已经了解了 CLR 和 C# 中两种等价性之间的主要区别。例如，您现在知道引用类型（类实例）默认将相等性定义为标识测试，而值类型（结构体实例）则使用值相等性作为等价性测试。引用类型从 `Object.Equals` 获得其默认实现，而值类型则从 `System.ValueType` 对 `Equals` 的重写中获得其默认实现。所有结构体类型都隐式派生自 `System.ValueType`。



你应该为你定义的每个结构体实现自己的 Equals 重写。由于你在编译时就知道字段的类型和内容，因此可以更高效地比较对象的字段。让我们更新前面章节中的 `ComplexNumber` 示例，将其转换为结构体并实现自定义的 Equals 重写：

```csharp
using System;

public struct ComplexNumber : IComparable
{
    public ComplexNumber( double real, double imaginary ) {
        this.real = real;
        this.imaginary = imaginary;
    }

    public override bool Equals( object other ) {
        bool result = false;
        if( other is ComplexNumber ) {
            ComplexNumber that = (ComplexNumber) other ;
            result = InternalEquals( that );
        }
        return result;
    }

    public override int GetHashCode() {
        return (int) this.Magnitude;
    }

    public static bool operator ==( ComplexNumber num1,
                                    ComplexNumber num2 ) {
        return num1.Equals(num2);
    }

    public static bool operator !=( ComplexNumber num1,
                                    ComplexNumber num2 ) {
        return !num1.Equals(num2);
    }

    public int CompareTo( object other ) {
        if( !(other is ComplexNumber) ) {
            throw new ArgumentException( "Bad Comparison!" );
        }
        ComplexNumber that = (ComplexNumber) other;
        int result;
        if( InternalEquals(that) ) {
            result = 0;
        } else if( this.Magnitude > that.Magnitude ) {
            result = 1;
        } else {
            result = -1;
        }
        return result;
    }

    private bool InternalEquals( ComplexNumber that ) {
        return (this.real == that.real) &&
               (this.imaginary == that.imaginary);
    }

    public double Magnitude {
        get {
            return Math.Sqrt( Math.Pow(this.real, 2) +
                              Math.Pow(this.imaginary, 2) );
        }
    }

    // 为清晰起见，省略了其他方法
    private readonly double real;
    private readonly double imaginary;
}

public sealed class EntryPoint
{
    static void Main()
    {
        ComplexNumber num1 = new ComplexNumber( 1, 2 );
        ComplexNumber num2 = new ComplexNumber( 1, 2 );
        bool result = num1.Equals( num2 );
    }
}
```

查看示例代码，你会发现它与引用类型版本相比只有微小的变化。该类型现在被声明为结构体而非类，并且请注意它仍然支持 `IComparable`。关于结构体实现接口的更多内容，我将在后面的“此类型的值是否支持任何接口？”一节中详细说明。敏锐的读者可能会注意到，效率仍有相当大的提升空间。关键在于装箱和拆箱的概念。请记住，每当值类型实例作为方法参数列表中的 `object` 传递时，如果它尚未装箱，则必须隐式装箱。这意味着当 `Main` 方法调用 `Equals` 方法时，它必须首先对 `num2` 值进行装箱。更糟糕的是，该方法通常会拆箱该值以便使用它。因此，在比较两个值是否相等的过程中，你实际上对其中一个值进行了两次额外的复制。

为了解决这个问题，你可以定义两个 `Equals` 的重载。你需要一个类型安全的版本，它以 `ComplexNumber` 作为参数类型，同时你仍然需要像之前一样重写 `Object.Equals` 方法。

■**注意** .NET 2.0 框架通过泛型接口 `IEquatable<T>` 正式化了这一概念，该接口声明了一个方法，即 `Equals` 的类型安全版本。

让我们看看代码是如何变化的：

```csharp
using System;

public struct ComplexNumber : IComparable,
                              IComparable<ComplexNumber>,
                              IEquatable<ComplexNumber>
{
    public ComplexNumber( double real, double imaginary ) {
        this.real = real;
        this.imaginary = imaginary;
    }

    public bool Equals( ComplexNumber other ) {
        return (this.real == other.real) &&
               (this.imaginary == other.imaginary);
    }

    public override bool Equals( object other ) {
        bool result = false;
        if( other is ComplexNumber ) {
            ComplexNumber that = (ComplexNumber) other ;
            result = Equals( that );
        }
        return result;
    }

    public override int GetHashCode() {
        return (int) this.Magnitude;
    }

    public static bool operator ==( ComplexNumber num1,
                                    ComplexNumber num2 ) {
        return num1.Equals(num2);
    }

    public static bool operator !=( ComplexNumber num1,
                                    ComplexNumber num2 ) {
        return !num1.Equals(num2);
    }

    public int CompareTo( object other ) {
        if( !(other is ComplexNumber) ) {
            throw new ArgumentException( "Bad Comparison!" );
        }
        return CompareTo( (ComplexNumber) other );
    }

    public int CompareTo( ComplexNumber that ) {
        int result;
        if( Equals(that) ) {
            result = 0;
        } else if( this.Magnitude > that.Magnitude ) {
            result = 1;
        } else {
            result = -1;
        }
        return result;
    }

    public double Magnitude {
        get {
            return Math.Sqrt( Math.Pow(this.real, 2) +
                              Math.Pow(this.imaginary, 2) );
        }
    }

    // 为清晰起见，省略了其他方法
    private readonly double real;
    private readonly double imaginary;
}

public sealed class EntryPoint
{
    static void Main()
    {
        ComplexNumber num1 = new ComplexNumber( 1, 2 );
        ComplexNumber num2 = new ComplexNumber( 1, 2 );
        bool result = num1.Equals( num2 );
    }
}
```

现在，`Main` 内部的比较效率更高了，因为值不需要装箱。编译器会选择两个重载中最匹配的那个，当然，那就是接受 `ComplexNumber` 而非泛型 `object` 类型的强类型 `Equals` 重载。

在内部，`Object.Equals` 重写在检查对象类型并拆箱后，将工作委托给类型安全的 `Equals` 版本。需要注意的是，`Object.Equals` 重写首先检查类型是否为 `ComplexNumber`，更具体地说是装箱后的 `ComplexNumber`，然后再进行拆箱，以避免抛出异常。标准库中关于 `Object.Equals` 的文档明确指出，`Object.Equals` 的重写不得抛出异常。最后，请注意，`GetHashCode` 的相同经验法则同样适用于结构体和类。如果你重写了 `Object.Equals`，则必须同时重写 `Object.GetHashCode`，反之亦然。

请注意，我还实现了 `IComparable<ComplexNumber>`，它使用了与 `IEquatable<ComplexNumber>` 相同的技术来提供类型安全的 `IComparable` 版本。你应该始终考虑实现这些泛型接口，以便编译器在强制执行类型安全时有更大的自由度。

**此类型的值是否支持任何接口？**

在 CLR 中，值类型和引用类型之间的行为差异有时会导致头痛和困惑，尤其是对于那些刚接触 CLR 和 C# 的人来说。这些头痛通常源于在引用类型和值类型两个世界之间架起桥梁的棘手性质。考虑这样一个事实：所有值类型（结构体）都隐式派生自 `System.ValueType`。同时，考虑 `System.ValueType` 派生自 `System.Object`。你可能会倾向于认为，你可以简单地将一个值类型（例如 `ComplexNumber` 的实例）转换为 `Object`，从而弥合值类型世界和引用类型世界之间的鸿沟。这确实会发生，但可能并非你所期望的那样。

实际发生的情况是，CLR 为你创建了一个新对象，并且该新对象包含你的值类型的一个副本。你已经看到这个概念被定义为装箱。在底层，当 CLR 遇到结构体或值类型的定义时，它还会在内部定义一个引用类型，这就是我在谈论装箱操作时所说的“箱子”。你不能显式地创建该类型的实例，但当你对值实例执行装箱操作时，你实际上就是在做这件事。



当 CLR 在运行时创建这个内部装箱类型时，它会使用反射来实现你的值类型所实现的所有方法，而这些方法实现只是简单地将调用转发给值类型的包含副本。同样地，动态生成的装箱类型也会实现值类型所实现的任何接口。因此，对动态装箱类型（它是一种引用类型）实例的引用，可以强制转换为所实现接口类型的引用，这对于引用类型来说是自然的。但是，当你

8733c13CMP4.qrk 10/8/07 9:15 PM 第 411 页

第 13 章 ■ 探寻 C# 规范形式

**411**

将一个值类型实例强制转换为接口类型时，你认为会发生什么？答案是，该值必须首先被装箱。考虑到接口引用始终引用引用类型，这是有道理的。

你已经看到了装箱在 C# 中可能带来的麻烦。这是因为装箱是自动发生的，仿佛是为了帮助你。但除非你了解底层发生了什么，否则它可能带来的困惑多于帮助，因为你可能会无意中修改装箱内的值，然后将其丢弃，而不会将这些更改从装箱值传播回原始值。令人头晕目眩，不是吗？

你能想到一种方法来修改装箱内的值吗？如果你将装箱实例强制转换回其值类型，你会得到装箱中值的一个新副本。所以，这行不通。你需要的是触及内部装箱值的方法。接口就是答案。正如我之前所说，你从未见过的内部创建的装箱引用类型实现了结构体实现的所有接口。由于接口引用指向对象，如果你通过接口进行调用，它们可以修改装箱内值的状态。除了通过接口，你无法修改装箱内值的内容。

最后，重要的是要注意，如果你将实现了接口的值类型强制转换为它实现的接口类型，将会发生隐式装箱。同时，接口是你可以更改装箱内值的唯一机制。关于如何做到这一点的示例，请查看第 4 章的“装箱和拆箱”部分。

**实现接口成员和派生方法的类型安全形式**

我已在“始终优先考虑类型安全”一节中针对引用类型讨论过这个主题。大部分要点同样适用于值类型，同时还有一些额外的效率考虑。这些效率问题源于从值类型到引用类型以及反向的显式转换操作。如你所知，这些转换会在生成的 IL 代码中产生隐藏的装箱和拆箱操作。在许多情况下，装箱操作很容易扼杀你的效率。之前关于枚举方法的类型安全版本如何帮助 C# 编译器在 `foreach` 循环中生成更高效代码的要点，对于值类型来说效果要强十倍。这是因为与引用类型的类型转换（相对较快）相比，值类型转换产生的装箱操作会消耗更多的处理器时间。

你已经看到了 `ComplexNumber` 值类型如何实现接口——在本例中是 `IComparable`。这是因为你仍然希望值类型在存储在容器中时是可排序的。你会注意到 CLR 中的核心类型，例如 `System.Int32`，也支持像 `IComparable` 这样的接口。然而，从效率的角度来看，你不想每次比较一个值类型与另一个时都对其进行装箱。事实上，按照当前的写法，以下代码会对两个值都进行装箱：

```csharp
public void Main()
{
    ComplexNumber num1 = new ComplexNumber( 1, 3 );
    ComplexNumber num2 = new ComplexNumber( 1, 2 );
    int result = ((IComparable)num1).CompareTo( num2 );
}
```

你能看到这两个装箱操作吗？如上一节所示，`num1` 实例必须被装箱，以便获取其上的 `IComparable` 接口引用。其次，由于 `CompareTo` 接受一个 `System.Object` 类型的引用，`num2` 实例必须被装箱。这对效率来说是糟糕的。从技术上讲，我本不必为了通过 `IComparable` 调用而装箱 `num1`。然而，如果之前的 `ComplexNumber` 示例显式实现了 `IComparable` 接口，我就别无选择了。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 412 页

**412**

第 13 章 ■ 探寻 C# 规范形式

为了解决这个问题，你需要实现一个类型安全的 `CompareTo` 方法版本，同时实现 `IComparable.CompareTo` 方法。使用这种技术，前面代码中的比较调用将完全不会产生装箱操作。让我们看看如何修改 `ComplexNumber` 结构体来实现这一点：

```csharp
using System;

public struct ComplexNumber : IComparable,
                              IComparable<ComplexNumber>,
                              IEquatable<ComplexNumber>
{
    public ComplexNumber( double real, double imaginary ) {
        this.real = real;
        this.imaginary = imaginary;
    }

    public bool Equals( ComplexNumber other ) {
        return (this.real == other.real) &&
               (this.imaginary == other.imaginary);
    }

    public override bool Equals( object other ) {
        bool result = false;
        if( other is ComplexNumber ) {
            ComplexNumber that = (ComplexNumber) other ;
            result = Equals( that );
        }
        return result;
    }

    public override int GetHashCode() {
        return (int) this.Magnitude;
    }

    public static bool operator ==( ComplexNumber num1,
                                    ComplexNumber num2 ) {
        return num1.Equals(num2);
    }

    public static bool operator !=( ComplexNumber num1,
                                    ComplexNumber num2 ) {
        return !num1.Equals(num2);
    }

    public int CompareTo( ComplexNumber that ) {
        int result;
        if( Equals(that) ) {
            result = 0;
        } else if( this.Magnitude > that.Magnitude ) {
            result = 1;
        } else {
            result = -1;
        }
```

8733c13CMP4.qrk 10/8/07 9:15 PM 第 413 页

第 13 章 ■ 探寻 C# 规范形式

**413**

```csharp
        return result;
    }

    int IComparable.CompareTo( object other ) {
        if( !(other is ComplexNumber) ) {
            throw new ArgumentException( "Bad Comparison!" );
        }
        return CompareTo( (ComplexNumber) other );
    }

    public double Magnitude {
        get {
            return Math.Sqrt( Math.Pow(this.real, 2) +
                              Math.Pow(this.imaginary, 2) );
        }
    }

    // 为清晰起见，省略了其他方法
    private readonly double real;
    private readonly double imaginary;
}

public sealed class EntryPoint
{
    static void Main()
    {
        ComplexNumber num1 = new ComplexNumber( 1, 3 );
        ComplexNumber num2 = new ComplexNumber( 1, 2 );
        int result = num1.CompareTo( num2 );

        // 现在，尝试类型泛型版本
        result = ((IComparable)num1).CompareTo( num2 );
    }
}
```

经过修改后，`Main` 中对 `CompareTo` 的第一次调用将不会产生任何装箱操作。你还会注意到，我更进一步，显式实现了 `IComparable.CompareTo` 方法；这使得在不先将值实例显式强制转换为 `IComparable` 类型引用的前提下，更难无意中调用无类型版本的 `CompareTo`。为了稳妥起见，`Main` 方法演示了如何调用无类型版本的 `CompareTo`。现在，使用 `ComplexNumber` 值的客户端可以以自然的方式编写代码，并获得更好性能的好处。需要走接口的客户端（例如某些容器类型）可以使用 `IComparable` 接口，尽管会伴随一些装箱。如果你好奇，可以继续用 ILDASM 打开包含前面示例代码的已编译可执行文件，并检查 `Main` 方法。你会看到，对 `CompareTo` 的第一次调用不会导致多余的装箱，而对 `CompareTo` 的第二次调用确实如预期那样导致了两次装箱操作。



根据经验法则，你可以将这种惯用法应用于几乎所有值类型的方法，只要这些方法接受或返回该值类型的装箱实例。到目前为止，你已经看到了两个使用这种惯用法的例子。第一个是在为 `ComplexNumber` 类型实现 `Equals` 方法时，第二个是在实现 `IComparable.CompareTo` 时。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 414 页

**414**

第 13 章 ■ 探寻 C# 规范形式

**总结**

本章的全部内容可以总结为两个便捷的检查清单，你在 C# 中设计新类型时都可以使用它们。当你设计一个新的类或结构时，遵循每个类型的检查清单是一种良好的设计实践，就像飞行员在飞机离开登机口前所做的那样。如果你采用这种方法，你就能始终对自己的设计充满信心。

这些检查清单已经经过了一段时间的完善。它们绝非意味着完整无缺。你可能会发现需要扩充它们，或者为使用类或结构的新场景创建新的条目。这些检查清单旨在解决你在 C# 设计过程中最可能遇到的常见场景。

**引用类型检查清单**

•   *这个类是否应该不被密封？* 类默认应声明为密封的，除非它们明确被设计为用作基类。即便如此，你也应该详细记录如何将它们用作基类。优先选择密封类而非非密封类。

•   *对象是否可克隆？*

•   *实现* ICloneable，*并默认执行深拷贝*：如果对象是可变的，则默认执行深拷贝。否则，如果对象是不可变的，则考虑将浅拷贝作为一种优化。

•   *避免使用* MemberwiseClone：调用 `MemberwiseClone` 会创建一个新对象，而不会调用任何构造函数。这种做法可能很危险。

•   *对象是否可释放？*

•   *实现* IDisposable：如果你发现需要实现传统的析构函数，请改用 `IDispose` 模式。

•   *实现终结器*：可释放对象应实现一个终结器，以捕获客户端忘记释放的对象，或警告客户端他们忘记了释放。不要在 C# 析构函数（即终结器）中执行确定性的销毁工作。只应在 `Dispose` 方法中执行此类工作。

•   *在调用* Dispose *时抑制终结*：这将使垃圾回收（GC）运行得更加高效。否则，对象在堆上存活的时间会超过其必要时间。

•   *对象等价性检查是否应具有值语义？*

•   *重写* Object.Equals：在更改 `Equals` 的语义含义之前，请确保你有充分的理由这样做；否则，请保留对象默认的标识等价性。在你的 `Equals` 重写中抛出异常是错误的。

•   *知道何时调用基类* Equals *实现*：如果你的对象派生自一个类型，该类型的 `Equals` 版本在语义含义上不同于你的实现，则不要在重写中调用基类版本。否则，请务必调用它，并将其结果与你的结果合并。

•   *同时重写* GetHashCode：这是确保你可以将此类型的对象用作哈希码键的必要步骤。如果你重写了 `Equals`，请始终同时重写 `GetHashCode`。

•   *此类型的对象是否可比较？*

•   *实现* IComparable *并重写* Equals *和* GetHashCode：你会希望将它们作为一个组来重写，因为它们的实现是相互交织的。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 415 页

第 13 章 ■ 探寻 C# 规范形式

**415**

•   *对象是否可转换为* System.String *或反之？*

•   *重写* Object.ToString：从 `Object.ToString` 继承的实现仅返回对象类型的字符串名称。

•   *如果用户需要对字符串格式进行更精细的控制，则实现* IFormattable：通过使用格式字符串 `G` 和空格式提供程序调用 `IFormattable.ToString` 来实现 `Object.ToString` 重写。

•   *对象是否可转换？*

•   *重写* IConvertible *以使该类能与* System.Convert *一起工作*：在 C# 中，你必须实现接口的所有方法。但是，对于你的类没有意义的转换方法，只需抛出一个 `InvalidCastException` 对象。

•   *这个对象应该是不可变的吗？*

•   *考虑将字段设为只读，并仅提供只读属性*：从根本上表示简单值（例如字符串或复数）的对象是成为不可变对象的绝佳候选。

•   *你是否需要将此对象作为常量不可变方法参数传递？*

•   *考虑实现一个包含对可变对象引用的不可变填充类，该对象可以作为方法参数传递*：首先，检查你的类是否适合设计为不可变的。如果是，则无需此操作。如果你确实需要能够将可变对象作为不可变对象传递给方法，你可以通过使用接口来实现相同的效果。

**值类型检查清单**

•   *你是否希望你的值类型具有更高的效率？*

•   *重写* Equals *和* GetHashCode：`ValueType.Equals` 的泛型版本效率不高，因为它依赖反射来完成工作。通常，最好通过实现 `IEquatable<T>` 来提供类型安全的 `Equals` 版本，然后让无类型版本调用它。不要忘记同时重写 `GetHashCode`。

•   *提供继承的无类型方法和接口方法的类型安全重载*：对于任何接受或返回 `System.Object` 类型参数的方法，提供一个使用具体值类型代替的重载。这样，值类型的客户端可以避免不必要的装箱。对于接口，如果需要，考虑在显式接口实现后面隐藏无类型实现。

•   *需要修改值的装箱实例吗？*

•   *实现一个接口来做到这一点*：通过由值类型实现的接口成员进行调用，是更改装箱实例内值类型的唯一方法。

•   *此类型的值是否可比较？*

•   *实现* IComparable，*并重写* Equals *和* GetHashCode：你会希望将它们作为一个三元组来重写，因为它们的实现是相互交织的。如果你重写了 `Equals`，请采纳之前的建议，同时创建一个类型安全的版本。

•   *该值是否可转换为* System.String *或反之？*

•   *重写* ValueType.ToString：从 `ValueType` 继承的实现仅返回值类型的字符串名称。

8733c13CMP4.qrk 10/8/07 9:15 PM 第 416 页

**416**

第 13 章 ■ 探寻 C# 规范形式

•   *如果用户需要对字符串格式进行更精细的控制，则实现* IFormattable：实现一个 `ValueType.ToString` 重写，该重写使用格式字符串 `G` 和空格式提供程序调用 `IFormattable.ToString`。

•   *该值是否可转换？*

•   *重写* IConvertible *以使结构能与* System.Convert *一起工作*：在 C# 中，必须实现接口的所有方法。但是，对于你的结构没有意义的转换方法，只需抛出一个 `InvalidCastException` 对象。

•   *这个结构应该是不可变的吗？*

•   *考虑将字段设为只读，并仅提供只读属性*：值是成为不可变类型的绝佳候选。

8733c14CMP3.qrk 10/6/07 9:23 PM 第 417 页

**5**

第 14 章

扩展方法

**使**用扩展方法，你可以声明那些看似扩展了类型的公共接口（或约定）的方法。乍一看，它们似乎提供了一种扩展那些本不应被扩展的类的方法。然而，非常重要的一点是，扩展方法只能访问它们所扩展类型的公共成员。这是因为它们实际上根本不是实例方法，因此无法突破它们所扩展类型的封装外壳。

**扩展方法简介**



如前所述，扩展方法让你可以修改任何类型的公共接口。让我们快速看一个小例子来展示扩展方法的实际应用。

```csharp
using System;

namespace ExtensionMethodDemo
{
    public static class ExtensionMethods
    {
        public static void SendToLog( this String str ) {
            Console.WriteLine( str );
        }
    }

    public class ExtensionMethodIntro
    {
        static void Main() {
            String str = "Some useful information to log";
            // 调用扩展方法。
            str.SendToLog();
            // 以传统方式调用同一方法。
            ExtensionMethods.SendToLog( str );
        }
    }
}
```

**417**

8733c14CMP3.qrk 10/6/07 9:23 PM Page 418

**418**

第 14 章 ■ 扩展方法

首先看一下 `Main` 方法。注意，我先声明了一个 `System.String`，然后在 `str` 实例上调用了 `SendToLog` 方法。但等等！`System.String` 类型定义中并没有名为 `SendToLog` 的方法。这是因为 `SendToLog` 是在前面的 `ExtensionMethods` 类中声明的扩展方法。

乍一看，`ExtensionMethods.SendToLog` 似乎和其他普通的静态方法没什么两样。但请注意两点：它是在一个静态类（即 `ExtensionMethods`）内部声明的，并且静态方法 `SendToLog` 的第一个参数的类型前面加上了关键字 `this`。以这种方式使用 `this` 关键字，就是告诉编译器该方法是一个扩展方法。

注意，在 `Main` 方法的末尾，我演示了你仍然可以像调用其他普通静态方法一样调用 `SendToLog` 方法。事实上，从功能上讲，扩展方法并没有比常规静态方法提供更多的功能。扩展方法为语言添加了一定程度的语法糖，让你可以像调用正在操作的类型的实例方法一样调用它们。但就像语言的任何其他特性一样，它们也可能被滥用。因此，稍后在“使用建议”部分，我将介绍一些使用扩展方法时的最佳实践和指导原则。

**编译器如何查找扩展方法？**

当你在一个类型实例上调用实例方法时，编译器必须通过考虑实例的类型、其基类型（如果有）、以及它和它的基类型可能实现的任何接口等因素，来推导出你实际调用的方法。如第 5 章所示，编译器确定调用哪个方法所经历的步骤可能相当复杂。那么，编译器是如何处理查找要调用的扩展方法这一额外复杂性的呢？

扩展方法通常通过使用 `using` 关键字的命名空间导入到当前编译单元中。当你使用 `using` 关键字将特定命名空间中的类型导入到当前作用域时，你也就使得该命名空间中静态类实现的所有扩展方法都可以通过新语法进行调用。如果你没有导入包含实现你所需扩展方法的静态类的命名空间，那么你只能使用它们的完全限定名称将它们作为静态方法调用。请记住，使用命名空间中的类型并不要求你导入该命名空间。例如，你可以在应用程序中使用 `System.Console` 类型，而无需实际导入 `System` 命名空间的类型。但你通常为了方便会这样做。类似地，为了使用实例方法调用语法调用扩展方法，你必须导入该命名空间。

■**注意** 在 C# 3.0 中，导入命名空间作为访问其中类型的更便捷方式，如果该命名空间也包含扩展方法，则会产生副作用。我将在后面的“使用建议”部分更全面地讨论这一点。

当你调用一个实例方法时，编译器会在类型中搜索匹配的实例方法。如果搜索没有找到匹配的方法，编译器就会继续寻找匹配的扩展方法。它首先搜索包含当前代码的命名空间中声明的所有扩展方法，如果没有找到匹配项，则递归地搜索下一个外层封闭命名空间，直到默认命名空间，以寻找匹配项。如果未能找到匹配项，编译器将停止并报编译错误。相反，如果当前命名空间导入了多个匹配的扩展方法，编译器将发出错误，抱怨存在歧义。在这种情况下，你必须退而求其次，将方法作为静态方法调用，同时指定完全限定的方法名。

8733c14CMP3.qrk 10/6/07 9:23 PM Page 419

第 14 章 ■ 扩展方法

**419**

考虑下面的例子，它说明了所有这些要点：

```csharp
using System;

public static class ExtensionMethods
{
    static public void WriteLine( this String str ) {
        Console.WriteLine( "Default Namespace: " + str );
    }
}

namespace A
{
    public static class ExtensionMethods
    {
        static public void WriteLine( this String str ) {
            Console.WriteLine( "Namespace A: " + str );
        }
    }
}

namespace B
{
    public static class ExtensionMethods
    {
        static public void WriteLine( this String str ) {
            Console.WriteLine( "Namespace B: " + str );
        }
    }
}

namespace C
{
    using A;

    public class Employee
    {
        public Employee( String name ) {
            this.name = name;
        }

        public void PrintName() {
            name.WriteLine();
        }

        private String name;
    }
}

namespace D
{
    using B;
```

8733c14CMP3.qrk 10/6/07 9:23 PM Page 420

**420**

第 14 章 ■ 扩展方法

```csharp
    public class Dog
    {
        public Dog( String name ) {
            this.name = name;
        }

        public void PrintName() {
            name.WriteLine();
        }

        private String name;
    }
}

namespace E
{
    public class Cat
    {
        public Cat( String name ) {
            this.name = name;
        }

        public void PrintName() {
            name.WriteLine();
        }

        private String name;
    }
}

namespace Demo
{
    using A;
    using B;

    public class EntryPoint
    {
        static void Main() {
            C.Employee fred = new C.Employee( "Fred" );
            D.Dog thor = new D.Dog( "Thor" );
            E.Cat sylvester = new E.Cat( "Sylvester" );

            fred.PrintName();
            thor.PrintName();
            sylvester.PrintName();

            // String str = "Etouffe";
            // str.WriteLine();
        }
    }
}
```

8733c14CMP3.qrk 10/6/07 9:23 PM Page 421

第 14 章 ■ 扩展方法

**421**

在这个例子中，同一个扩展方法在三个不同的命名空间中声明，具体是命名空间 A、命名空间 B 和默认命名空间。此外，还定义了三个类型，每个都在自己的命名空间中：`Employee`、`Dog` 和 `Cat`。在 `Main` 方法中，创建了每个类型的一个实例，然后在每个实例上调用 `PrintName` 方法。每个类型的 `PrintName` 方法体随后在 `String` 类型的字段上调用 `WriteLine` 扩展方法，这就是事情变得有趣的地方。如果你编译并执行代码，你将在控制台上看到以下输出：

```
Namespace A: Fred
Namespace B: Thor
Default Namespace: Sylvester
```

注意，在这种情况下，实际调用的扩展方法的具体实现由导入到定义类型（`Employee`、`Dog` 或 `Cat`）的命名空间中的命名空间决定。因为命名空间 C 导入了命名空间 A，所以 `Employee` 最终会调用在命名空间 A 中定义的 `WriteLine`。类似地，因为命名空间 D 导入了命名空间 B，所以会调用命名空间 B 中的 `WriteLine` 扩展方法。因为命名空间 E 既没有导入命名空间 A 也没有导入命名空间 B，所以搜索会向外进行到默认命名空间，该命名空间也包含一个 `WriteLine` 扩展方法的实现。最后，注意 `Main` 方法末尾被注释掉的代码。如果你取消注释这些行并尝试编译，你会看到编译器抱怨无法确定调用哪个 `WriteLine`，因为 `Demo` 命名空间同时导入了命名空间 A 和 B。这个例子突出了不当使用这种新语法的危险性。

**幕后原理**



编译器如何实现扩展方法？由于扩展方法仅仅是一种语法快捷方式，运行时无需任何修改即可支持扩展方法。相反，编译器完全通过元数据来实现扩展方法。以下是编译上述示例后，从默认命名空间生成的 `ExtensionMethods.WriteLine` 方法的 IL 代码：

.method public hidebysig static void WriteLine(string str) cil managed

{

**.custom instance void [System.Core]System.Runtime.CompilerServices.** ➥

**ExtensionAttribute::.ctor() = ( 01 00 00 00 )**

// Code size 19 (0x13)

.maxstack 8

IL_0000: nop

IL_0001: ldstr "Default Namespace: "

IL_0006: ldarg.0

IL_0007: call string [mscorlib]System.String::Concat(string, string)

IL_000c: call void [mscorlib]System.Console::WriteLine(string) IL_0011: nop

IL_0012: ret

} // end of method ExtensionMethods::WriteLine

粗体文本是为了适应页面宽度而换行，但它向你展示的是该方法应用了一个新属性。该属性是 `ExtensionAttribute`，定义在 `System.Runtime.CompilerServices` 命名空间中。编译器还会将此属性应用于包含该方法的类，在本例中即 `ExtensionMethods`。在编译时，编译器会引用此信息来搜索可能调用的扩展方法。这完美地展示了元数据的强大之处，以及通过元数据中的自定义属性所能实现的各种功能。

如果你查看扩展方法调用点生成的 IL，你会发现扩展方法是作为普通静态方法被调用的。

**代码可读性与代码可理解性**

让我们面对现实。有太多公司为其应用程序代码提供的文档少得可怜。许多公司可能拥有高级设计文档，这些文档基本上只展示了应用程序的大组件，以及一些模糊的线条将它们连接起来以表达它们之间的关系。但很多时候，公司急于将产品推向市场，一旦开始编写代码并且设计在这里或那里发生了一些变化，他们就再也不费心去更新原始设计文档了。随着产品版本迭代，代码和文档进一步偏离，那么你最好还是把这些文档扔进回收站。

在另一个极端，你偶尔会看到一些组织事无巨细地记录一切，甚至在编码之前就用 UML 建模工具设计了应用程序的每个部分，等等。

大多数成功的项目都介于两者之间。通常你只需要足够的文档，这样，如果构思了渲染引擎核心功能的首席开发者遭遇不幸，那么后续的开发者可以接手，将文档中的信息与代码中的信息结合起来，继续推进工作。解决这个问题的关键之一是代码易于阅读，但同时也应该易于理解。

有什么区别？易于阅读的代码能让程序员在你阅读的地方的意图容易被吸收。例如，想象你正在阅读某人的代码，他们需要将某个字符串发送到某个日志文件。你可能会遇到类似下面的代码：

String s = "tasty information";

Logger.LogOutput( s );

在大多数情况下，很容易看出发生了什么。或者真的如此？`LogOutput` 做了什么？它是将字符串写入文件吗？是发送到控制台吗？还是发送到调试输出流？

仅看这段代码是无法判断的。相反，我们必须查看 `Logger.LogOutput` 方法的代码才能理解发生了什么。因此，有人可能会争辩说，可理解代码的关键是易于导航的代码，从而使其易于跟踪。

考虑一下使用扩展方法时这段代码可能的样子：

String info = "tasty information";

info.WriteTo( logFile );

瞬间，代码变得更容易阅读了。它读起来几乎就像一句书面句子。这是你在整个 .NET Framework 中都能看到的一种技术。在第二行中，它以主语开头，中间是动词，末尾是间接宾语。你可以把它读作是对 `info` 对象发出的一个命令式指令。

但是，如果 `WriteTo` 是作为扩展方法实现的呢？代码是否像读起来一样容易理解？实际上，这可能取决于你的工具。Visual Studio 中的 IntelliSense 肯定能帮上忙，因为它可以帮助你找到实现 `WriteTo` 扩展方法的静态类。但是，如果你最喜欢的编辑器是 Emacs 或 Vim，你就不得不确定哪些命名空间已被导入当前作用域，然后开始在这些命名空间中搜索实现该扩展方法的类。根据应用程序代码的复杂程度以及当前编译单元导入的命名空间数量，这可能是一场噩梦！

所以，这个故事的寓意是：就像任何其他语言特性一样，请确保正确、有节制地使用扩展方法，并且只在需要时使用。仅仅因为你可以用扩展方法实现某些功能，并不意味着你应该总是这样做。整个工程学科都是围绕着做出*工程决策*而建立的，我们收集信息并根据数据做出最佳决策，即使没有哪个选项是完美的。¹

**使用建议**

以下部分详细介绍了使用扩展方法的一些最佳实践和指导原则。

当然，随着扩展方法在语言中的使用不断发展，这套规则也会不断增长。

**优先考虑扩展方法而非继承**

当人们第一次遇到扩展方法时，很自然地会将其视为一种扩展单个类型或一组类型的公共契约的方式。鉴于扩展方法可以通过实例方法调用语法来调用，这是一个显而易见的结论。然而，我认为将扩展方法视为一种以更具吸引力的语法方式提供可应用于给定类型或多个类型的操作的方法更为有效——因为再次强调，它们实际上根本没有扩展类型的契约。

之前，我展示了一些简单的例子，说明如何使用扩展方法在 `String` 类型的实例上调用 `WriteLine`。或者，也可以尝试从 `String` 继承以提供相同的行为。在这种情况下，你会发现这种技术是不可能的，因为 `String` 是密封的。在第 13 章中，我解释了为什么我认为最好默认密封你创建的类型。只有在经过额外的思考、设计（和文档）使其适合作为基类之后，才应该取消密封。`System.String` 的设计者显然有充分的理由阻止我们将其用作基类型。

此外，为此目的过度使用继承会不必要地使你的设计复杂化。第 4 章描述了应该如何谨慎使用继承，以及使用包含（containment）通常比继承更灵活。继承是将两种类型静态绑定在一起的最强形式之一。过度使用这种“胶水”会创建一个难以处理的庞然大物。

例如，你可能需要对你未创建的某个类型实例应用 `WriteLine` 操作或其他有用的扩展方法。考虑一个从某个工厂方法返回的类型实例，如下面的代码所示：

public class MyFactory

{

public Widget CreateWidget() {

…

}

}



这里的 `CreateWidget` 是一个创建并返回 `Widget` 实例的方法，它被称为**工厂方法**。通常，你会有一个从 `Widget` 派生出的类型特化层次结构，而 `CreateWidget` 可能会接受一些参数，用于明确告知它需要创建哪种具体类型的 `Widget`。

无论如何，我们无法控制对象的创建方式或创建时机。因此，除非我们也能控制 `CreateWidget` 方法，否则无法通过继承来扩展 `Widget` 类型的约定。即使我们能控制该方法，它可能已经发布在某个经过认证且不易更改的其他程序集中。显然，在这种情况下，继承并不是为 `Widget` 类型添加 `WriteLine` 功能的正确方法。

1.

厌倦此道的人可能会称之为“两害相权取其轻”。

8733c14CMP3.qrk 10/6/07 9:23 PM 第 424 页

**424**

第 14 章 ■ 扩展方法

扩展方法还允许你提供一种可应用于整个类型层次结构实例的操作。例如，考虑一个第一个参数类型为 `System.Object` 的扩展方法。该扩展方法可以在任何类型上调用。这是继承无法实现的。要实现这一点，你需要有能力从 `System.Object` 创建一个派生类型（例如 `MyObject`），然后设法让 CLR 中的每个类型都从 `MyObject` 派生，而不是从 `System.Object` 派生。显然，没有必要过多思考这种不可能的事情。但仅仅因为你可以创建一个可在所有对象上调用的扩展方法，并不意味着你就应该这样做。除非该扩展方法仅操作 `System.Object` 的公共接口，否则你很可能会在扩展方法中编写一些代码，在运行时确定类型，以便执行某些特定于类型的操作。这种编码风格违背了 C# 及其编译器的强类型特性。

■**注意** 你也可以使用泛型将扩展方法应用于多种类型。声明泛型扩展方法与声明泛型实例方法或泛型委托一样简单。在“访问者模式”一节中，我将展示一个使用泛型扩展方法的示例。

**将扩展方法隔离到独立的命名空间中**

编写方法的基本准则之一是避免副作用。这意味着，如果你创建了一个名为 `LogToFile` 的方法，并在其实现中决定修改应用程序中其他组件使用的某些全局状态，那么你就引入了一个潜在的危险副作用。此类副作用通常是许多难以发现的错误的根源，因为在这种情况下，根据方法名称，修改全局状态可能并不直观。

同样，当客户端导入命名空间时，请尽量避免引入副作用。具体来说，最好将任何扩展方法声明在它们自己的命名空间中，与它们所扩展的类型的命名空间分开。通常，扩展方法位于一个嵌套的命名空间中。如果不为客户端提供这种粒度，当编译器尝试为实例方法调用查找方法时，可能会引起混淆。

试想一下，如果你在 `System` 命名空间中定义扩展方法，可能会造成怎样的混乱。没有任何机制阻止你这样做。几乎每个人都会将 `System` 命名空间导入到他们的代码中。因此，如果你以这种方式定义扩展方法，那么几乎每个人都会导入它们，而避免这种情况的唯一方法就是让他们忍受完全不导入 `System` 命名空间的不便！

如果你认为这没什么大不了的，那么请允许我描绘一个场景。假设你有一个应用程序，它使用了 Acme Widgets 的库。Acme Widgets 的开发人员认为，引入一个名为 `WriteToLog` 的扩展方法会很方便，这样你在使用他们的库时，工具箱里就多了一个调试工具。作为优秀的设计者，他们将这个扩展方法定义在一个名为 `AcmeWidgetExtensions` 的命名空间中。现在，两个版本之后，你遇到了一个 Ace Objects 的库，并且你非常需要它。在对代码进行任何更改之前，你在项目中引用了他们的程序集，然后突然之间，你的代码无法编译了；编译器报错 CS0121，提示对 `WriteToLog` 的调用存在歧义！进一步调查发现，Ace Objects 也认为提供一个名为 `WriteToLog` 的扩展方法会很方便。不幸的是，他们将其定义在了 `System` 命名空间中，而你的所有代码文件都导入了该命名空间。糟糕！

因此，这个故事给我们的启示是：始终将你的扩展方法定义在独立的命名空间中，以便让你的客户端在将其导入到自己的作用域时，拥有所需的粒度。

8733c14CMP3.qrk 10/6/07 9:23 PM 第 425 页

第 14 章 ■ 扩展方法

**425**

此外，如果你提供了一大组扩展方法，请考虑是否应该将它们进一步划分到多个命名空间中，以便为客户端提供更细的粒度。

**更改类型约定可能会破坏扩展方法**

当编译器查找与实例方法调用匹配的名称时，扩展方法是它最后查找的位置。这是有道理的，因为如果你有一个已经实现了名为 `WriteToLog` 的实例方法的类，那么你肯定不希望一个扩展方法来替换该功能。然而，请考虑以下场景。

你有一个应用程序，它使用了 Acme Widgets 的库。为了进一步帮助调试你的系统并生成丰富的日志记录机制，你创建了一个名为 `WriteToLog` 的扩展方法，用于将特定 widget 的信息发送到日志文件。时间流逝，现在你决定升级到 Acme Widgets 库的版本 2。但与此同时，Acme Widgets 库的创建者决定扩展其某些类型的公共约定，并添加了一个 `WriteToLog` 方法，因为在你实现自己的 `WriteToLog` 扩展方法之前，你曾向他们发送了一个功能请求，表达了此类功能的价值。在不知道他们已将此方法添加到其类型中的情况下，你重新编译了代码。没有错误，因为新的实例方法的签名恰好与你的扩展方法的签名完全匹配。但是，当你下次运行应用程序时，你会看到一些不同的行为，突然之间，日志文件中的格式完全变了！这是因为现在编译器优先选择实例方法而不是扩展方法。事实证明，如果类型定义包含一个与你的扩展方法同名的属性，也会发生类似的糟糕情况。但在那种情况下，你会得到一个编译器错误，因为它抱怨你试图将属性当作方法来调用。

如果你遇到这个问题，唯一的真正解决方案是切换到通过经典的静态方法调用语法来调用扩展方法，而不是使用扩展方法实例调用语法。但如果你不幸像我们场景中那样，切换是静默发生的，那么你可能需要过一段时间才会意识到需要以不同的方式调用扩展方法。

**转换**



尽管扩展方法仅仅是使用标准方法调用语法来调用静态方法的语法快捷方式，但有时即使是这种看似微不足道的特性，也能触发不同的思维过程，从而开启大量新思路。例如，假设你有一个数据集合。假设该集合实现了 `IEnumerable<T>`。现在，假设我们想对列表中的每个元素应用一个操作，并生成一个新列表。为了举例，我们假设有一个整数列表，并希望将它们转换为一个双精度浮点数列表，其值为原值的 1/3。你可以像下面这个示例一样处理这个问题：

```csharp
using System;
using System.Collections.Generic;

public class TransformExample
{
    static void Main() {
        var intList = new List<int>() { 1, 2, 3, 4, 5 };
        var doubleList = new List<double>();

        // 计算新列表。
        foreach( var item in intList ) {
            doubleList.Add( (double) item / 3 );
            Console.WriteLine( item );
        }

        Console.WriteLine();

        // 显示新列表。
        foreach( var item in doubleList ) {
            Console.WriteLine( item );
        }

        Console.WriteLine();
    }
}
```

这里使用的技术是典型的命令式编程风格，也是该问题的一个有效解决方案。不幸的是，它的可扩展性和可重用性不高。例如，想象一下，如果你想对第一个操作的结果应用其他操作，或者将三个操作链接在一起。或者，你可能希望尽可能多地重用这段代码。

在这个例子中，实际上至少有两个基本操作。第一个是遍历输入集合并生成一个新集合。另一个与第一个基本正交的操作是将每个元素除以 3。将这两者解耦不是很好吗？那么，如果编码正确，转换代码就可以在各种操作中重用。所以，首先，让我们将操作从转换中分离出来，看看代码可能是什么样子：

```csharp
using System;
using System.Collections.Generic;

public class TransformExample
{
    delegate double Operation( int item );

    static List<double> Transform( List<int> input, Operation op ) {
        List<double> result = new List<double>();
        foreach( var item in input ) {
            result.Add( op(item) );
        }
        return result;
    }

    static double DivideByThree( int n ) {
        return (double)n / 3;
    }

    static void Main() {
        var intList = new List<int>() { 1, 2, 3, 4, 5 };

        // 计算新列表。
        var doubleList = Transform( intList, DivideByThree );

        foreach( var item in intList ) {
            Console.WriteLine( item );
        }

        Console.WriteLine();

        // 显示新列表。
        foreach( var item in doubleList ) {
            Console.WriteLine( item );
        }

        Console.WriteLine();
    }
}
```

新代码更好了。现在，操作已被分离出来，并通过委托传递给 `Transform` 静态方法。可以想象，我们可以将 `Transform` 方法转换为扩展方法。但这还不是全部！我们还可以使用泛型使代码更具可重用性。

但是等等，还有更多！我们可以使用迭代器使 `Transform` 方法以惰性方式计算其元素。查看下一个示例，了解 `Transform` 的更具可重用性的版本：

```csharp
using System;
using System.Linq;
using System.Collections.Generic;

public static class MyExtensions
{
    public static IEnumerable<R> Transform<T, R>(
        this IEnumerable<T> input,
        Func<T, R> op ) {
        foreach( var item in input ) {
            yield return op( item );
        }
    }
}

public class TransformExample
{
    static double DivideByThree( int n ) {
        return (double)n / 3;
    }

    static void Main() {
        var intList = new List<int>() { 1, 2, 3, 4, 5 };

        // 计算新列表。
        var doubleList =
            intList.Transform( new Func<int, double>(DivideByThree) );

        foreach( var item in intList ) {
            Console.WriteLine( item );
        }

        Console.WriteLine();

        // 显示新列表。
        foreach( var item in doubleList ) {
            Console.WriteLine( item );
        }
    }
}
```

我们快成功了！首先注意，`Transform<T>` 现在是一个泛型扩展方法。此外，它接收并返回 `IEnumerable<T>` 类型。现在 `Transform<T>` 可以用于任何泛型集合，并接受一个描述如何转换每个元素的委托。`Func<TArg0,TResult>` 类型定义在 `System` 命名空间中，是 .NET 3.0 的新特性。由于使用迭代器从 `Transform<T>` 返回元素，每次推进返回的 `IEnumerable<T>` 类型的游标时，才会处理一个元素。在这个例子中，计算量的节省微不足道。然而，你可以很容易地想象到一种情况，即传入的操作可能需要相当长的时间来处理输入集合中的每个元素。例如，输入集合可能包含长字符串，而操作可能是一个加密操作。惰性求值如此方便的另一个原因是，输入集合甚至可能是一个无限序列。怎么会？查看下一个示例，它也展示了第 15 章将介绍的 lambda 表达式的预览：

```csharp
using System;
using System.Linq;
using System.Collections.Generic;

public static class MyExtensions
{
    public static IEnumerable<R> Transform<T, R>(
        this IEnumerable<T> input,
        Func<T, R> op ) {
        foreach( var item in input ) {
            yield return op( item );
        }
    }
}

public class TransformExample
{
    static IEnumerable<int> CreateInfiniteSeries() {
        int n = 0;
        while( true ) {
            yield return n++;
        }
    }

    static void Main() {
        var infiniteSeries1 = CreateInfiniteSeries();

        var infiniteSeries2 =
            infiniteSeries1.Transform( x => (double)x / 3 );

        IEnumerator<double> iter =
            infiniteSeries2.GetEnumerator();

        for( int i = 0; i < 25; ++i ) {
            iter.MoveNext();
            Console.WriteLine( iter.Current );
        }
    }
}
```

这有多酷？当然，在我的循环中我不能使用 `foreach`，否则程序永远不会结束，你将不得不强制终止它。`Transform<T>` 方法调用中那个有趣的语法是一个 lambda 表达式。以这种方式使用的 lambda 表达式定义了一个函数，在这个例子中，它作为委托传递。你可以将 lambda 表达式视为定义匿名方法的一种简洁语法。如果你等不及想了解 lambda 表达式到底是什么，请跳到第 15 章。

以这种方式使用，扩展方法使我们能够实现更多的函数式编程风格。毕竟，刚刚展示的 `Transform<T>` 方法就属于这一类。事实上，你会发现 C# 3.0 提供的大多数新特性都促进了函数式编程范式。这些特性包括扩展方法、lambda 表达式和 LINQ。这些特性中的每一个都将重点放在计算操作上，而不是计算本身的结构上。

函数式编程的好处数不胜数，可以写满一整本书来描述它们。例如，函数式编程有利于并行化，因为变量在初始赋值后通常不会改变；因此，需要的锁和同步块更少。



■**注意** 熟悉模板元编程的 C++ 开发者（如 David Abrahams 和 Aleksey Gurtovoy 所著优秀书籍《C++ Template Metaprogramming: Concepts, Tools, and Techniques from Boost and Beyond》（马萨诸塞州波士顿：Addison-Wesley Professional，2004 年）中所述）将会对这种函数式编程风格感到得心应手。事实上，模板元编程提供了一种更纯粹的函数式编程环境，因为一旦变量（或用函数式编程术语来说，符号）被赋值，就永远无法更改。另一方面，C# 提供了一种混合环境，你可以自由选择是否实现函数式编程。此外，熟悉标准模板库（STL）的人也会对这种编程风格感到熟悉。STL 在 20 世纪 90 年代初席卷了 C++ 编程社区，并鼓励了一种更具函数式编程思想的思维方式。

**操作链**

使用扩展方法，操作链成为一个更自然的过程。同样，这并不是你在 C# 2.0 中使用普通静态方法和匿名方法无法做到的事情。然而，借助简化的语法，链式操作实际上消除了杂乱，并能激发一些创新思维。让我们从上一节的示例开始，该示例将一个整数列表转换为一个双精度浮点数列表。这次，我们将探讨如何以流畅的方式实际链接操作。假设在将整数除以三之后，我们想要计算结果的平方。下面的代码展示了如何实现这一点。

```csharp
using System;
using System.Linq;
using System.Collections.Generic;

public static class MyExtensions
{
    public static IEnumerable<R> Transform<T, R>(
        this IEnumerable<T> input,
        Func<T, R> op ) {
        foreach( var item in input ) {
            yield return op( item );
        }
    }
}

public class TransformExample
{
```

2. 有关函数式编程的更多信息，请在 www.wikipedia.org 上搜索“functional programming”。

8733c14CMP3.qrk 10/6/07 9:23 PM 第 430 页

**430**

第 14 章 ■ 扩展方法

```csharp
    static IEnumerable<int> CreateInfiniteList() {
        int n = 0;
        while( true ) yield return n++;
    }

    static double DivideByThree( int n ) {
        return (double)n / 3;
    }

    static double Square( double r ) {
        return r * r;
    }

    static void Main() {
        var divideByThree =
            new Func<int, double>( DivideByThree );
        var squareNumber =
            new Func<double, double>( Square );

        **var result = CreateInfiniteList().**
            **Transform( divideByThree ).**
            **Transform( squareNumber );**

        var iter = result.GetEnumerator();
        for( int i = 0; i < 25; ++i ) {
            iter.MoveNext();
            Console.WriteLine( iter.Current );
        }
    }
}
```

这很酷吧？在一行代码中，我获取了一个无限的整数列表，依次应用了除法运算和平方运算，最终结果是一个惰性求值的 `IEnumerable<double>` 类型，它会根据需要计算每个元素。从这个角度看，函数式编程实际上非常有用。当然，你可以根据需要链接任意多的操作。例如，你可能想在末尾追加一个四舍五入操作。或者，你可能想追加一个过滤操作，只考虑符合特定条件的结果。为此，你可以创建一个类似于 `Transform<T>` 的通用 `Filter<T>` 扩展方法，该方法接受一个谓词委托作为参数，并用它来过滤集合中的项。

此时，我相信你正在思考可以创建哪些真正有用的扩展方法来操作数据。你可能想知道是否已经存在大量这样的扩展方法。请查看 `System.Linq.Queryable` 类。这个类提供了大量通常与 LINQ 一起使用的扩展方法，我将在第 16 章中介绍。主要区别在于，所有这些扩展方法都作用于 `IQueryable<T>` 类型，而该类型派生自 `IEnumerable<T>`。此外，`System.Linq.Enumerable` 类为实现了 `IEnumerable<T>` 的类型提供了相同的功能。

**自定义迭代器**

在第 9 章中，我介绍了迭代器，它是在 C# 2.0 中添加到语言中的。我还描述了一些创建自定义迭代器的方法。扩展方法提供了更大的灵活性，可以以一种非常富有表现力的方式为集合创建自定义迭代器。默认情况下，每个实现了 `IEnumerable` 或 `IEnumerable<T>` 的集合都有一个前向迭代器，因此需要自定义迭代器才能以不同于其默认迭代器的方式遍历集合。此外，你还需要

8733c14CMP3.qrk 10/6/07 9:23 PM 第 431 页

第 14 章 ■ 扩展方法

**431**

为不支持 `IEnumerable<T>` 的类型创建自定义迭代器，我将在下一节“借鉴函数式编程”中展示。让我们看看如何使用扩展方法在实现了 `IEnumerable<T>` 的类型上实现自定义迭代器。

例如，想象一个实现为 `List<List<int>>` 类型的二维矩阵。在对这种矩阵执行某些操作时，通常需要一个以行优先方式遍历矩阵的迭代器。这意味着迭代器先遍历第一行的所有项，然后是第二行，依此类推，直到到达最后一行的末尾。

你可以像下面这样以行优先形式遍历矩阵：

```csharp
using System;
using System.Collections.Generic;

public class IteratorExample
{
    static void Main() {
        var matrix = new List<List<int>> {
            new List<int> { 1, 2, 3 },
            new List<int> { 4, 5, 6 },
            new List<int> { 7, 8, 9 }
        };

        // 遍历矩阵的一种方式。
        foreach( var list in matrix ) {
            foreach( var item in list ) {
                Console.Write( "{0}, ", item );
            }
        }
        Console.WriteLine();
    }
}
```

是的，这段代码完成了任务，但可重用性不高。让我们看看如何使用扩展方法重写它：

```csharp
using System;
using System.Collections.Generic;

public static class CustomIterators
{
    **public static IEnumerable<T> GetRowMajorIterator<T>(**
        **this List<List<T>> matrix ) {**
        **foreach( var row in matrix ) {**
            **foreach( var item in row ) {**
                **yield return item;**
            **}**
        **}**
    **}**
}

public class IteratorExample
{
    static void Main() {
        var matrix = new List<List<int>> {
            new List<int> { 1, 2, 3 },
            new List<int> { 4, 5, 6 },
            new List<int> { 7, 8, 9 }
```

8733c14CMP3.qrk 10/6/07 9:23 PM 第 432 页

**432**

第 14 章 ■ 扩展方法

```csharp
        };

        // 一种更优雅的枚举项的方式。
        foreach( var item in matrix.GetRowMajorIterator() ) {
            Console.Write( "{0}, ", item );
        }
        Console.WriteLine();
    }
}
```

在这个版本中，我将迭代逻辑外部化到了 `GetRowMajorIterator<T>` 扩展方法中。同时，我使该扩展方法成为泛型方法，以便它能接受包含任何类型的二维嵌套列表，从而使其更具可重用性。

**借鉴函数式编程**

你可能已经注意到，C# 3.0 的许多新特性都促进了函数式编程模型。你一直能够在 C# 中实现函数式编程模型，但新的语言特性通过使语言更具表现力，在语法上使其更容易实现。

有时，函数式模型有助于更轻松地解决各种问题。各种语言被归类为函数式语言，Lisp 就是其中之一。

如果你曾经使用 Lisp 编程，你会知道列表是该语言的核心构造之一。在 C# 中，我们可以使用以下核心接口定义来建模这样的列表：

```csharp
public interface IList<T>
{
    T Head { get; }
    IList<T> Tail { get; }
}
```



这个列表的结构与普通的链表实现略有不同。请注意，它并非由一个包含值和指向下一个节点指针的节点组成，而是节点本身包含值以及列表的剩余部分。实际上，它在本质上相当具有递归性。这并不奇怪，因为递归技术是函数式编程模型的一部分。例如，如果你要在纸上用括号内的值来表示一个列表，传统的列表可能如下所示：

(1 2 3 4 5 6)

而使用上述 `IList<T>` 接口定义的列表则可能如下所示：(1 (2 (3 (4 (5 (6 (null null)))))))

每组括号包含两个项目：节点的值，以及嵌套在另一组括号中的列表剩余部分。因此，要表示一个只包含一个项目的列表，例如只有数字 1，我们可以这样表示：

(1 (null null))

当然，空列表可以这样表示：(null null)

在下面的示例代码中，我创建了一个名为 `MyList<T>` 的自定义列表，它实现了 `IList<T>` 接口。这里构建它的方式效率不高，稍后我会对此进行更多说明。

```csharp
using System;
using System.Collections.Generic;

8733c14CMP3.qrk 10/6/07 9:23 PM Page 433

C H A P T E R 1 4 ■ E X T E N S I O N M E T H O D S

**433**

public interface IList<T>
{
    T Head { get; }
    IList<T> Tail { get; }
}

public class MyList<T> : IList<T>
{
    public static IList<T> CreateList( IEnumerable<T> items ) {
        IEnumerator<T> iter = items.GetEnumerator();
        return CreateList( iter );
    }

    public static IList<T> CreateList( IEnumerator<T> iter ) {
        if( !iter.MoveNext() ) {
            return new MyList<T>( default(T), null );
        }
        return new MyList<T>( iter.Current, CreateList(iter) );
    }

    private MyList( T head, IList<T> tail ) {
        this.head = head;
        this.tail = tail;
    }

    public T Head {
        get {
            return head;
        }
    }

    public IList<T> Tail {
        get {
            return tail;
        }
    }

    private T head;
    private IList<T> tail;
}

public static class CustomIterators
{
    **public static IEnumerable<T>**
    **LinkListIterator<T>( this IList<T> theList ) {**
        **for( var list = theList;**
            **list.Tail != null;**
            **list = list.Tail ) {**
            **yield return list.Head;**
        **}**
    **}**
}

public class IteratorExample
{
    8733c14CMP3.qrk 10/6/07 9:23 PM Page 434

    **434**
    C H A P T E R 1 4 ■ E X T E N S I O N M E T H O D S

    static void Main() {
        var listInts = new List<int> { 1, 2, 3, 4 };
        var linkList =
            MyList<int>.CreateList( listInts );

        foreach( var item in linkList.LinkListIterator() ) {
            Console.Write( "{0}, ", item );
        }

        Console.WriteLine();
    }
}
```

首先，请注意在 `Main` 方法中，我使用一个 `List<int>` 来初始化 `MyList<int>` 的实例。`CreateList` 静态方法使用这些值递归地填充 `MyList<int>`。一旦 `CreateList` 完成，我们就得到了一个 `MyList<int>` 的实例，它可以被可视化为：(1 (2 (3 (4 (null null)))))

你可能想知道为什么列表没有用以下方式表示：(1 (2 (3 (4 null))))

你可以这样做；但是，你会发现无论是在构建列表还是使用列表时，这种方式都不太方便。说到使用列表，你可以想象有时需要遍历这些列表。在这种情况下，你需要一个自定义迭代器，我在示例中已将其突出显示。`Main` 方法中的代码使用这个迭代器将所有列表项输出到控制台。

输出如下：

1, 2, 3, 4,

在示例中，请注意 `LinkListIterator<T>` 方法通过一些假设来创建一个前向迭代器，这些假设涉及如何判断是否到达列表末尾以及如何在迭代过程中移动游标。如果我们把这些信息外部化会怎样？我们该如何做到这一点？如果你想到了委托的概念，那么你的思路就对了。请看下面迭代器扩展方法和 `Main` 方法的修订版本：

```csharp
public static class CustomIterators
{
    public static IEnumerable<T>
    **GeneralIterator<T>( this IList<T> theList,**
        **Func<IList<T>, bool> finalState,**
        **Func<IList<T>, IList<T>> incrementer ) {**
        **while( !finalState(theList) ) {**
            **yield return theList.Head;**
            **theList = incrementer( theList );**
        **}**
    **}**
}

public class IteratorExample
{
    8733c14CMP3.qrk 10/6/07 9:23 PM Page 435

    C H A P T E R 1 4 ■ E X T E N S I O N M E T H O D S

    **435**

    static void Main() {
        var listInts = new List<int> { 1, 2, 3, 4 };
        var linkList =
            MyList<int>.CreateList( listInts );

        **var iterator = linkList.GeneralIterator( delegate( IList<int> list ) {**
            **return list.Tail == null;**
        **},**
        **delegate( IList<int> list ) {**
            **return list.Tail;**
        **} );**

        foreach( var item in iterator ) {
            Console.Write( "{0}, ", item );
        }

        Console.WriteLine();
    }
}
```

请注意 `GeneralIterator<T>` 方法如何接受另外两个委托，其中一个被调用来检查游标是否在列表末尾，另一个则用于移动游标。

在 `Main` 方法中，我以匿名方法的形式传递了两个委托。现在，只需修改通过 `incrementer` 参数传入的委托，`GeneralIterator<T>` 方法就可以用来遍历列表中的每隔一个项目。

■**注意** 你们中的一些人可能已经熟悉 lambda 表达式，这是 C# 3.0 中的新特性。实际上，使用 lambda 表达式，你可以通过使用 lambda 表达式语法来替换上面的匿名委托，从而显著地清理这段代码。我将在第 15 章中介绍 lambda 表达式。

作为对 `IList<T>` 类型进行操作的最后一个扩展方法示例，考虑如何创建一个扩展方法来反转列表并返回一个新的 `IList<T>`。有几种方法可以考虑这样做，其中一些方法比其他方法高效得多。但是，我想向你展示一个使用某种递归形式的示例。请考虑以下 `Reverse<T>` 自定义方法实现：

```csharp
public static class CustomIterators
{
    public static IList<T> Reverse<T>( this IList<T> theList ) {
        var reverseList = new List<T>();

        Func<IList<T>, List<T>> reverseFunc = null;
        reverseFunc = delegate(IList<T> list) {
            if( list != null ) {
                reverseFunc( list.Tail );
                if( list.Tail != null ) {
                    reverseList.Add( list.Head );
                }
            }
            return reverseList;
        };

        return MyList<T>.CreateList( reverseFunc(theList) );
    }
}
```

8733c14CMP3.qrk 10/6/07 9:23 PM Page 436

**436**

C H A P T E R 1 4 ■ E X T E N S I O N M E T H O D S

如果你从未遇到过这种编码风格，它肯定会让你感到头晕目眩。其工作的关键在于定义了一个调用自身并在过程中捕获变量的委托。3 在上面的代码中，匿名方法被赋值给 `reverseFunc` 变量。正如你所看到的，匿名方法体调用了 `reverseFunc`，或者更准确地说，调用了它自己！在某种程度上，匿名方法捕获了它自己！触发所有工作完成的是 `Reverse<>` 方法中的最后一行。它启动了到匿名方法的递归调用链，然后将生成的 `List<T>` 传递给 `CreateList` 方法，从而创建了反转后的列表。

那些密切关注效率的人很可能会指出创建一个临时的 `List<T>` 实例然后将其传递给 `CreateList` 的效率低下。例如，如果 `MyList<T>` 的构造函数是公开的，你可以完全消除临时的 `List<T>`，并使用一个捕获变量来构建新的 `MyList<T>`，如下所示：

```csharp
public static class CustomIterators
{
    public static IList<T> Reverse<T>( this IList<T> theList ) {
        var reverseList = new MyList<T>(default(T), null);

        Func<IList<T>, MyList<T>> reverseFunc = null;
        reverseFunc = delegate(IList<T> list) {
            if( list.Tail != null ) {
                reverseList = new MyList<T>( list.Head, reverseList );
                reverseFunc( list.Tail );
            }
            return reverseList;
        };

        return reverseFunc(theList);
    }
}
```



熟悉函数式编程的读者可能会说，上述 `Reverse<T>` 扩展方法可以通过消除捕获变量并使用栈来简化。因此，我的最后一个 `Reverse<T>` 方法示例仅使用栈作为临时存储位置，同时构建新的反转列表：

```csharp
public static class CustomIterators
{
    public static IList<T> Reverse<T>( this IList<T> theList ) {
        Func<IList<T>, IList<T>, IList<T>> reverseFunc = null;
        reverseFunc = delegate(IList<T> list, IList<T> result) {
            if( list.Tail != null ) {
                return reverseFunc( list.Tail, new MyList<T>(list.Head, result) );
            }
            return result;
        };
        return reverseFunc(theList, new MyList<T>(default(T), null));
    }
}
```

3.

计算机科学爱好者喜欢将捕获变量的委托称为*闭包*，这是一种将函数与环境（如变量）打包在一起的构造。

8733c14CMP3.qrk 10/6/07 9:23 PM 第 437 页

第 14 章 ■ 扩展方法

**437**

■**注意** 此代码使用了 `Func<>` 定义，这是一个在 `System` 命名空间中定义的泛型委托。使用 `Func<>` 是一种快捷方式，可以避免到处声明委托类型。

你使用 `Func<>` 类型参数列表来声明委托的参数类型（如果有）和返回类型。

前面示例中使用的 `MyList<T>` 类在 `MyList<T>` 对象可用之前，完全从 `IEnumerable<T>` 类型构建链表。我使用了 `List<T>` 作为种子数据，但也可以使用任何实现 `IEnumerable<T>` 的类型来填充 `MyList<T>` 的内容。但如果 `IEnumerable<T>` 是一个无限迭代器，类似于本章“操作链”部分中 `CreateInfiniteList` 创建的迭代器，那该怎么办？如果你将 `CreateInfiniteList` 的结果传递给 `MyList<T>.CreateList`，你将不得不强制终止程序，或者等待内存耗尽，因为它会尝试构建 `MyList<T>`。如果你正在创建一个供通用使用的库，其中包含像 `MyList<T>` 这样的类型，该类型根据给定的 `IEnumerable<T>` 类型构建自身，那么你应该尽力适应可能遇到的所有场景。给定的 `IEnumerable<T>` 可能需要很长时间来计算枚举中的每个项。

例如，它可能正在枚举一个实时数据库，而数据库访问成本非常高。关于如何以惰性方式创建列表（仅在需要时创建每个节点）的示例，请查看 Wes Dyer 的优秀博客，特别是题为“Why all the love for lists?”4 的条目。迭代时进行惰性求值的技术是 LINQ 的一个基本特性，我将在第 16 章中介绍。

**访问者模式**

正如开创性模式书籍 *Design Patterns: Elements of Reusable Object-Oriented Software*（GoF 著）5 中所描述的，访问者模式允许你在一组类上定义新操作，而无需更改这些类本身。扩展方法为实现访问者模式提供了一种便捷的选择。

例如，考虑一组可能通过继承相关也可能不相关的类型，并设想你希望在应用程序的某个时刻添加功能来验证它们的实例。一种选择（尽管非常不吸引人）是修改所有类型的公共契约，在每个类型上引入一个 `Validate` 方法。有人甚至可能得出结论，最简单的方法是引入一个从 `System.Object` 派生的新基类型，将 `Validate` 实现为抽象方法，然后让所有其他类型从新类型派生，而不是从 `System.Object` 派生。这最终只会是一场维护噩梦。

现在你应该同意，一个扩展方法或一组扩展方法可以很好地解决这个问题。给定一组不相关的类型，你可能会实现一系列扩展方法。但美妙之处在于，你无需更改已定义的类型。事实上，如果这些类型一开始就不是你的，你无论如何也无法更改它们。请考虑以下代码：

```csharp
using System;
using ValidatorExtensions;

namespace ValidatorExtensions
{
```

4. 你可以在 blogs.msdn.com/wesdyer/ 找到 Wes Dyer 的博客“Yet Another Language Geek”。

5. *Design Patterns: Elements of Reusable Object-Oriented Software*，作者 Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides（波士顿，马萨诸塞州：Addison-Wesley Professional，1995 年）在本书末尾的参考文献中被引用。

8733c14CMP3.qrk 10/6/07 9:23 PM 第 438 页

**438**

第 14 章 ■ 扩展方法

```csharp
    public static class Validators
    {
        public static void Validate( this String str ) {
            // 执行某些操作来验证 String 实例。
            Console.WriteLine( "String with \"" +
                str +
                "\" Validated." );
        }
        public static void Validate( this SupplyCabinet cab ) {
            // 执行某些操作来验证 SupplyCabinet 实例。
            Console.WriteLine( "Supply Cabinet Validated." );
        }
        public static void Validate( this Employee emp ) {
            // 执行某些操作来验证 Employee 实例。
            Console.WriteLine( "** Employee Failed Validation! **" );
        }
    }
}

public class SupplyCabinet
{
}

public class Employee
{
}

public class MyApplication
{
    static void Main() {
        String data = "some important data";
        SupplyCabinet supplies = new SupplyCabinet();
        Employee hrLady = new Employee();

        data.Validate();
        supplies.Validate();
        hrLady.Validate();
    }
}
```

请注意，对于我们要验证的每种对象类型（在此示例中有三种），我都定义了一个单独的 `Validate` 扩展方法。应用程序的输出显示，为每个实例调用了正确的 `Validate` 方法，输出如下：

```
String with "some important data" Validated.
Supply Cabinet Validated.
** Employee Failed Validation! **
```

8733c14CMP3.qrk 10/6/07 9:23 PM 第 439 页

第 14 章 ■ 扩展方法

**439**

在此示例中，重要的是要注意，访问者（在本例中为名为 `Validate` 的扩展方法）必须将它们正在验证的实例视为黑盒。我的意思是，它们不具备真正实例方法的验证能力，因为只有真正的实例方法才能访问对象的内部状态。尽管如此，在此示例中，从客户端的角度进行实例验证可能是有意义的。

使用泛型和约束，你可以稍微扩展前面的示例，并提供一种通用形式的 `Validate` 扩展方法，如果实例支持一个众所周知的接口，则可以使用该方法。在这种情况下，这个众所周知的接口名为 `IValidator`。因此，创建一个特殊的 `Validate` 方法会很好，如果类型实现了 `IValidator` 接口，就会调用该方法。请考虑以下代码，其中以粗体显示了更改：

```csharp
using System;
using ValidatorExtensions;

namespace ValidatorExtensions
{
    public static class Validators
    {
        public static void Validate( this String str ) {
            // 执行某些操作来验证 String 实例。
            Console.WriteLine( "String with \"" +
                str +
                "\" Validated." );
        }
        public static void Validate( this Employee emp ) {
            // 执行某些操作来验证 Employee 实例。
            Console.WriteLine( "** Employee Failed Validation! **" );
        }

        **public static void Validate<T>( this T obj )**
        **where T: IValidator {**
            **obj.DoValidation();**
            **Console.WriteLine( "Instance of following type" +**
                **" validated: " +**
                **obj.GetType() );**
        **}**
    }
}

public interface IValidator
{
    void DoValidation();
}

public class SupplyCabinet **: IValidator**
{
    **public void DoValidation() {**
        **Console.WriteLine( "\tValidating SupplyCabinet" );**
    **}**
}

public class Employee
{
```

8733c14CMP3.qrk 10/6/07 9:23 PM 第 440 页

**440**

第 14 章 ■ 扩展方法

```csharp
}

public class MyApplication
{
```



static void Main() {

String data = "some important data";

SupplyCabinet supplies = new SupplyCabinet();

Employee hrLady = new Employee();

data.Validate();

supplies.Validate();

hrLady.Validate();

}

}

现在，如果我们调用 `Validate` 的实例恰好实现了 `IValidator`，并且没有专门将类型作为第一个参数的 `Validate` 版本，那么将调用泛型形式的 `Validate`，该形式会转而调用实例上的 `DoValidation` 方法。

请注意，我移除了第一个参数类型为 `SupplyCabinet` 的扩展方法，以便编译器选择泛型版本。如果我没有移除它，上面 `Main` 方法中的代码将调用被移除的那个版本。然而，即使我没有移除非泛型扩展方法，我也可以通过更改调用点的语法来强制编译器调用泛型版本，如下所示：

public class MyApplication

{

static void Main() {

String data = "some important data";

SupplyCabinet supplies = new SupplyCabinet();

Employee hrLady = new Employee();

data.Validate();

**// 强制调用泛型版本**

**supplies.Validate<SupplyCabinet>();**

hrLady.Validate();

}

}

在 `Main` 方法中，我向编译器提供了更多信息，以将其对 `Validate` 方法的搜索范围限制为接受一个泛型类型参数的扩展方法泛型形式。

8733c14CMP3.qrk 10/6/07 9:23 PM Page 441

第 14 章 ■ 扩展方法

**441**

**总结**

在本章中，我向你介绍了扩展方法，包括如何声明它们、如何调用它们，以及编译器如何在底层实现它们。此外，我们还看到了它们实际上只是语法糖，并不需要对底层运行时进行任何更改即可工作。扩展方法在不恰当地定义时可能会引起混淆，因此我们探讨了一些需要避免的注意事项。我向你展示了如何使用它们来创建有用的东西，例如在默认不可枚举的容器上创建迭代器（`IEnumerable<T>` 类型）。即使对于已经拥有枚举器的类型，你也可以定义以自定义方式迭代的枚举器。正如你将在第 15 章中看到的，当它们与 lambda 表达式结合时，扩展方法提供了某种程度的表达能力，这非常有用。在展示如何创建自定义迭代器时，我稍微绕了个弯（使用匿名函数而不是 lambda 表达式），向你展示了 C# 3.0 新特性所开启的函数式编程世界。当你使用 lambda 表达式而不是匿名方法时，这些示例的代码将变得更加简洁。

在下一章中，我将向你介绍 lambda 表达式，它真正使 C# 中的函数式编程在语法上变得简洁。此外，它们允许你将函数表达式分别转换为 IL 代码形式的代码或表达式树形式的数据。

8733c14CMP3.qrk 10/6/07 9:23 PM Page 442

8733c15CMP3.qrk 10/7/07 2:18 PM Page 443

**11**

第 15 章

Lambda 表达式

**C**# 3.0 的大多数新特性为 C# 程序员打开了一个富有表现力的函数式编程世界。纯形式的函数式编程是一种构建在不可变变量（有时称为符号）、能够生成其他函数的函数以及递归等基础之上的编程方法论。一些著名的函数式编程语言包括 Lisp、Haskell、F#¹ 和 Scheme²。然而，函数式编程并不需要纯函数式语言，人们可以在传统的命令式语言（如基于 C 的语言，包括 C#）中使用和实现函数式编程规范。

C# 3.0 的新特性将这种语言转变为一种更具表现力的混合语言，其中命令式和函数式编程技术可以和谐地使用。Lambda 表达式可以说是函数式编程这块蛋糕中最大的一块。

**Lambda 表达式简介**

使用 lambda 表达式，你可以简洁地定义函数对象以供随时使用。C# 一直通过委托支持这种能力，即你创建一个函数对象（以委托的形式），并在创建时将其连接到后台代码。Lambda 表达式将这两个动作——创建和连接——结合到代码中一个富有表现力的语句中。此外，你可以轻松地将环境与函数对象关联起来。一个*函数式*是一个在其参数列表中接受函数并对这些函数进行操作，甚至可能返回另一个函数作为结果的函数。例如，一个函数式可以接受两个函数，其中一个执行一种数学运算，另一个执行另一种数学运算，并返回由这两个函数构建的复合函数作为第三个函数。Lambda 表达式提供了一种更自然的方式来创建和调用函数式。

从简单的语法角度来看，lambda 表达式是一种语法，你可以通过它以一种更流畅、更富有表现力的方式声明匿名函数（委托）。同时，正如你将看到的，它们远不止于此。几乎每个匿名方法的使用都可以被 lambda 表达式替代。也就是说，你完全可以在 C# 2.0³ 中使用函数式编程技术。起初，lambda 表达式的语法可能需要一些时间来适应。总的来说，当你单独看一个 lambda 表达式时，其语法非常直接。然而，当嵌入到代码中时，它们可能有点难以解读，并且可能需要一些时间来适应它们的语法。

Lambda 表达式实际上有两种形式。在语法上最直接替代匿名方法的形式包括大括号内的语句块。我喜欢称它们为 lambda 语句。这些 lambda 语句是匿名方法的直接替代品。另一方面，Lambda 表达式提供了一种更简略的方式来声明匿名方法，并且不需要大括号内的代码或 return 语句。两种类型的 lambda 表达式都可以转换为委托。然而，没有语句块的 lambda 表达式提供了一些真正令人印象深刻的东西。你可以根据 `System.Linq.Expressions` 命名空间中的类型将它们转换为表达式树。换句话说，代码中描述的函数被转换为数据。我将在本章后面的“表达式树”一节中介绍从 lambda 表达式创建表达式树的主题。

**Lambda 表达式**

首先让我们看看更简单的 lambda 表达式形式；即那些没有语句块的形式。如前一节所述，lambda 表达式是声明简单匿名方法的一种简写方式。以下 lambda 表达式可以用作接受一个参数并返回对该参数执行操作结果的委托：`x => x / 2`

¹ F# 是一种令人兴奋的、面向 .NET Framework 的新型函数式编程语言。欲了解更多信息，我邀请你阅读 Robert Pickering 的《Foundations of F#》（Berkeley, CA: Apress, 2007）。

² 我经常使用的一种语言是 C++。熟悉 C++ 元编程的读者肯定熟悉函数式编程技术。如果你使用 C++ 并且对元编程感到好奇，我邀请你查阅 David Abrahams 和 Aleksey Gurtovoy 的精彩著作《C++ Template Metaprogramming: Concepts, Tools, and Techniques from Boost and Beyond》（Boston, MA: Addison-Wesley Professional, 2005）。

³ 我在第 14 章中介绍了一些使用匿名方法的函数式编程示例。

**443**

8733c15CMP3.qrk 10/7/07 2:18 PM Page 444

**444**

第 15 章 ■ LAMBDA 表达式



这句话的意思是：“将 x 作为参数，并返回对 x 执行以下操作的结果。”请注意，lambda 表达式不包含任何类型信息。但这并不意味着该表达式是无类型的。相反，编译器会根据使用它的上下文来推断参数 x 的类型和结果的类型。也就是说，如果你将一个 lambda 表达式赋值给一个委托，委托定义的类型将用于确定 lambda 表达式中的类型。以下代码展示了将 lambda 表达式赋值给委托类型时发生的情况：

```csharp
using System;
using System.Linq;

public class LambdaTest
{
    static void Main() {
        Func<int, double> expr = **x => x / 2;**
        int someNumber = 9;
        Console.WriteLine( "Result: {0}", expr(someNumber) );
    }
}
```

我已将 lambda 表达式加粗，以便突出显示。`Func<>` 类型是 `System` 命名空间提供的一种新的辅助类型，你可以用它来声明接受最多四个参数并返回结果的简单委托。在此例中，我声明了一个变量 `expr`，它是一个接受 `int` 并返回 `double` 的委托。当编译器将 lambda 表达式赋值给 `expr` 变量时，它会利用委托的类型信息来确定 `x` 的类型必须是 `int`，返回值的类型必须是 `double`。

现在，如果你执行这段代码，你会发现结果并不完全精确。也就是说，结果被四舍五入了。这是意料之中的，因为 `x / 2` 的结果被表示为 `int`，然后被强制转换为 `double`。你可以通过在委托声明中指定不同的类型来解决这个问题，如下所示：

```csharp
using System;
using System.Linq;

public class LambdaTest
{
    static void Main() {
        Func<**double**, double> expr = **(double x) => x / 2**;
        int someNumber = 9;
        Console.WriteLine( "Result: {0}", expr(someNumber) );
    }
}
```

这个 lambda 表达式拥有所谓的显式类型参数列表，在此例中，`x` 被声明为 `double` 类型。同时请注意，`expr` 的类型现在是 `Func<double, double>`，而不是 `Func<int, double>`。编译器要求，任何时候你在 lambda 表达式中使用类型化参数列表并将其赋值给委托时，委托的参数类型必须完全匹配。然而，由于 `int` 可以显式转换为 `double`，你可以在调用时将 `someNumber` 传递给 `expr`，如上所示。

■**注意** 使用类型化参数列表时，请注意参数列表必须用括号括起来。当声明一个接受多个参数或不接受参数的委托时，也需要使用括号，稍后我会展示。实际上，你随时都可以使用括号；对于只有一个隐式类型参数的 lambda 表达式，括号是可选的。

当 lambda 表达式被赋值给委托时，表达式的返回类型通常由参数类型推导得出。因此，在下面的代码语句中，由于参数 `x` 的推断类型是 `double`，表达式的返回类型是 `double`：
```csharp
Func<double, **int**> expr = (x) => x / 2; // 编译器错误!!!!
```
然而，由于 `double` 不能隐式转换为 `int`，编译器会报错：
`error CS1662: 无法将“lambda 表达式”转换为委托类型“System.Func<double,int>”，因为块中的某些返回类型不能隐式转换为委托返回类型`

你可以通过将 lambda 表达式主体的结果强制转换为 `int` 来“修复”这个问题：
```csharp
Func<double, **int**> expr = (x) => (**int**) x / 2;
```

■**注意** 如果你要将 lambda 表达式赋值给具有 `out` 或 `ref` 参数的委托，则必须在 lambda 表达式的参数列表中显式指定类型。有人可能会认为，在 lambda 表达式中显式固定参数类型会削弱其表达能力的优雅性。这确实可能使代码更难阅读。

现在，我想向你展示一个不接受参数的简单 lambda 表达式：
```csharp
using System;
using System.Linq;

public class LambdaTest
{
    static void Main() {
        int counter = 0;
        WriteStream( **() => counter++** );
        Console.WriteLine( "Final value of counter: {0}", counter );
    }

    static void WriteStream( Func<int> counter ) {
        for( int i = 0; i < 10; ++i ) {
            Console.Write( "{0}, ", counter() );
        }
        Console.WriteLine();
    }
}
```

请注意，使用这个 lambda 表达式，将函数作为参数传递给 `WriteStream` 方法是多么简单。此外，传入的函数捕获了其运行的环境，即 `Main` 方法中的 `counter` 值。回到 C# 1.0 的“美好旧时光”，这确实是一个痛苦的过程，需要像下面这样做：
```csharp
using System;

**unsafe public class MyClosure**
**{**
    **public MyClosure( int* counter )**
    **{**
        **this.counter = counter;**
    **}**
    **public delegate int IncDelegate();**
    **public IncDelegate GetDelegate() {**
        **return new IncDelegate( IncrementFunction );**
    **}**
    **private int IncrementFunction() {**
        **return (*counter)++;**
    **}**
    **private int* counter;**
**}**

public class LambdaTest
{
    **unsafe** static void Main() {
        int counter = 0;
        **MyClosure closure = new MyClosure( &counter );**
        WriteStream( **closure.GetDelegate()** );
        Console.WriteLine( "Final value of counter: {0}", counter );
    }

    static void WriteStream( **MyClosure.IncDelegate incrementor** ) {
        for( int i = 0; i < 10; ++i ) {
            Console.Write( "{0}, ", incrementor() );
        }
        Console.WriteLine();
    }
}
```

看看没有 lambda 表达式需要做多少工作。我已经将额外的工作和代码中的其他更改加粗了。首要任务是创建一个对象来表示委托及其环境。在此例中，环境是指向 `Main` 方法中 `counter` 变量的指针。我决定使用一个类来封装函数及其环境。请注意在 `MyClosure` 类中使用了 `unsafe` 代码来实现这一点。然后，在 `Main` 方法中，我创建了一个 `MyClosure` 实例，并传递了一个通过调用 `GetDelegate` 创建的委托给 `WriteStream`。

真是费了大力气！而且最重要的是，这确实让代码变得难以理解。

在 C# 2.0 中，引入了匿名方法来减轻我刚才描述的这种负担。然而，它们在功能表达上不如 lambda 表达式，因为它们仍然带有旧的命令式编程风格，并且需要在参数列表中指定参数类型。此外，匿名方法的语法相当冗长。为了公平起见，下面展示了如何使用匿名方法实现前面的示例，以便你看到与 lambda 表达式在语法上的区别。

```csharp
using System;

public class LambdaTest
{
    static void Main() {
        int counter = 0;
        WriteStream( **delegate () {**
            **return counter++;**
        **}** );
        Console.WriteLine( "Final value of counter: {0}", counter );
    }

    static void WriteStream( Func<int> counter ) {
        for( int i = 0; i < 10; ++i ) {
            Console.Write( "{0}, ", counter() );
        }
        Console.WriteLine();
    }
}
```

我已将此示例与原始 lambda 表达式示例之间的差异加粗。它绝对比你在 C# 1.0 时代实现的方式要简洁得多。

然而，它仍然不如 lambda 表达式版本那样富有表现力和简洁。最后，在 C# 3.0 中，我们拥有了一种优雅的方式来定义可能非常复杂的函数，使用 lambda 表达式，甚至可以通过组合其他函数来构建它们。



■**注意** 在前面的代码示例中，你可能已经注意到在 lambda 表达式中引用计数器变量所隐含的意义。毕竟，`counter` 实际上是 `Main` 作用域内的一个局部变量，但在调用委托时，它却在 `WriteStream` 的作用域内被引用。在第 10 章的“警惕捕获变量带来的意外”一节中，我描述了如何用匿名方法实现同样的功能。用函数式编程的术语来说，这被称为**闭包**。本质上，每当 lambda 表达式融入其周围的环境时，就会产生闭包。正如我将在接下来的“闭包（变量捕获）与记忆化”一节中展示的那样，闭包非常有用。然而，如果使用不当，它们也可能带来一些令人头疼的意外。

最后，我想向你展示一个接受多个参数的 lambda 表达式示例：

```csharp
using System;
using System.Linq;
using System.Collections.Generic;

public class LambdaTest
{
    static void Main() {
        var teamMembers = new List<string> {
            "Lou Loomis",
            "Smoke Porterhouse",
            "Danny Noonan",
            "Ty Webb"
        };
        FindByFirstName( teamMembers,
            "Danny",
            **(x, y) => x.Contains(y)** );
    }

    static void FindByFirstName(
        List<string> members,
        string firstName,
        Func<string, string, bool> predicate ) {
        foreach( var member in members ) {
            if( predicate(member, firstName) ) {
                Console.WriteLine( member );
            }
        }
    }
}
```

在这个例子中，lambda 表达式用于创建一个接受两个 `string` 类型参数并返回 `bool` 类型的委托。如你所见，lambda 表达式提供了一种简洁优雅的方式来创建谓词。在后面的“重温迭代器”一节中，我将基于第 14 章的一个示例，展示如何使用 lambda 表达式作为谓词来创建灵活的迭代器。

**Lambda 语句**

到目前为止，我展示的所有 lambda 表达式都属于表达式类型。另一种类型的 lambda 表达式，我喜欢称之为 lambda 语句。它在形式上与上一节的 lambda 表达式类似，区别在于它由花括号内的复合语句块组成。因此，带有语句块的 lambda 必须包含 `return` 语句。

通常，上一节中展示的所有 lambda 表达式都可以转换为带有语句块的 lambda，只需在右侧表达式前加上 `return` 语句，并用花括号将整个表达式括起来即可。例如，以下 lambda 表达式：
`(x, y) => x * y`
可以重写为以下带有语句块的 lambda：
`(x, y) => { return x * y; }`

在形式上，带有语句块的 lambda 与匿名方法几乎相同。但带有语句块的 lambda 与 lambda 表达式之间有一个主要区别。

带有语句块的 lambda 只能转换为委托类型，而 lambda 表达式既可以转换为委托，也可以转换为表达式树——这些表达式树由以 `System.Linq.Expressions.Expression<T>` 为核心的系列类型定义。我将在下一节讨论表达式树。

■**注意** 带有语句块的 lambda 与匿名方法之间的主要区别在于：匿名方法必须显式指定其参数类型，而编译器在几乎所有情况下都能根据上下文推断 lambda 的参数类型。lambda 表达式提供的简化语法，有助于培养更具函数式编程风格的思维方式和实践方法。

**表达式树**

到目前为止，我已经向你展示了 lambda 表达式如何替代委托的功能。如果就此打住，那将是对你的极大误导。因为 C# 3.0 编译器还能够基于 `System.Linq.Expressions` 命名空间中的类型，将 lambda 表达式转换为表达式树。我将在后面的“作为数据的函数”一节中解释这为何如此强大。例如，你已经看到如何将 lambda 表达式转换为委托，如下所示：



`Func<int, int> func1 = n => n+1;`

在这行代码中，表达式被转换为一个接受单个 `int` 参数并返回 `int` 的委托。但请看下面的修改：`Expression<Func<int, int>> expr = n => n+1;` 这非常酷！Lambda 表达式不再被转换为可调用的委托，而是被转换为表示操作的数据结构。`expr` 变量的类型是 `Expression<T>`，其中 `T` 被替换为 lambda 可以转换成的委托类型。编译器注意到你试图将 lambda 表达式转换为 `Expression<Func<int,int>>` 实例，并在内部生成所有代码来实现这一点。在之后的某个时间点，你可以将表达式编译为可用的委托，如下一个示例所示：

```csharp
using System;
using System.Linq;
using System.Linq.Expressions;

public class EntryPoint
{
    static void Main() {
        Expression<Func<int, int>> expr = n => n+1;
        // 8733c15CMP3.qrk 10/7/07 2:18 PM Page 450
        // **450**
        // C H A P T E R 1 5 ■ L A M B D A E X P R E S S I O N S
        **Func<int, int> func = expr.Compile();**
        for( int i = 0; i < 10; ++i ) {
            Console.WriteLine( func(i) );
        }
    }
}
```

加粗的行显示了将表达式编译为委托的步骤。如果你稍微思考一下，可能很快就会开始想象如何在编译之前修改这个表达式树，甚至组合多个表达式树来创建更复杂的表达式树。甚至可以定义一种新的表达式语言，或者为已有的表达式语言实现一个解析器。事实上，当你将 lambda 表达式赋值给 `Expression<T>` 类型实例时，编译器就充当了表达式解析器的角色。在底层，它会生成构建表达式树的代码，如果你使用 ILDASM 查看生成的代码，就能看到它的实际运作。前面的示例可以不用 lambda 表达式重写如下：

```csharp
using System;
using System.Linq;
using System.Linq.Expressions;

public class EntryPoint
{
    static void Main() {
        **var n = Expression.Parameter( typeof(int), "n" );**
        **var expr = Expression<Func<int,int>>.Lambda<Func<int,int>>(**
            **Expression.Add(n, Expression.Constant(1)),**
            **n );**
        Func<int, int> func = expr.Compile();
        for( int i = 0; i < 10; ++i ) {
            Console.WriteLine( func(i) );
        }
    }
}
```

这里加粗的行替换了前一个示例中 `expr` 变量被赋值为 lambda 表达式 `n => n+1` 的那一行。我想你会同意第一个示例更易读。然而，这个手写示例有助于展示表达式树的真正灵活性。让我们分解构建表达式的步骤。首先，你需要表示 lambda 表达式参数列表中的参数。在这个例子中，只有一个参数，即变量 `n`。因此我们从以下代码开始：

```csharp
var n = Expression.Parameter( typeof(int), "n" );
```

■**注意** 在这些示例中，我使用隐式类型变量来节省大量输入，并减少杂乱以提高可读性。请记住，这些变量仍然是强类型的。编译器只是在编译时推断它们的类型，而不是要求你提供类型。

// 8733c15CMP3.qrk 10/7/07 2:18 PM Page 451
// C H A P T E R 1 5 ■ L A M B D A E X P R E S S I O N S
// **451**

这行代码表示我们需要一个名为 `n` 的 `int` 类型变量。请记住，在普通的 lambda 表达式中，这个类型可以根据提供的委托类型推断出来。现在，我们需要构造一个表示加法操作的 `BinaryExpression` 实例，如下所示：

```csharp
Expression.Add(n, Expression.Constant(1))
```

这里，我指定了 `BinaryExpression` 应该由将常量（数字 1）加到参数 `n` 上组成。你可能已经注意到一种模式。框架实现了一种抽象工厂设计模式来创建表达式元素的实例。

也就是说，你不能使用 `new` 运算符和类型的构造函数来创建 `BinaryExpression` 或表达式树的任何其他构建块的新实例。构造函数是不可访问的，因此，你必须使用 `Expression` 类上的静态方法来创建这些实例。它们作为消费者赋予我们表达所需内容的灵活性，并允许 `Expression` 实现决定我们真正需要的类型。

现在我们有了 `BinaryExpression`，我们需要使用 `Expression.Lambda<>` 方法将表达式（本例中为 `n+1`）与参数列表中的参数（本例中为 `n`）绑定。

请注意，在示例中我使用了泛型 `Lambda<>` 方法，以便创建类型 `Expression<Func<int,int>>`。使用泛型形式为编译器提供了更多类型信息，以便在编译时捕获我可能引入的任何错误，而不是让这些错误在运行时造成麻烦。

■**注意** 如果我使用了 `Expression.Lambda` 方法的非泛型版本，结果将是一个 `LambdaExpression` 实例。`LambdaExpression` 也实现了 `Compile` 方法；但是，它返回的不是强类型委托，而是 `Delegate` 类型的实例。在调用 `Delegate` 实例之前，你必须将其强制转换为特定的委托类型（在本例中为 `Func<int, int>` 或具有相同签名的其他委托），或者必须对委托调用 `DynamicInvoke`。如果你的表达式与你认为它应该生成的委托类型不匹配，这两种方法都可能在运行时抛出异常。

**对表达式进行操作**

现在，我想向你展示一个示例，说明如何获取从 lambda 表达式生成的表达式树，并对其进行修改以创建新的表达式树。在这个例子中，我将获取表达式 `(n+1)` 并将其转换为 `2*(n+1)`：

```csharp
using System;
using System.Linq;
using System.Linq.Expressions;

public class EntryPoint
{
    static void Main() {
        Expression<Func<int,int>> expr = n => n+1;

        // 现在，通过将原始表达式乘以 2 来重新赋值 expr
        **expr = Expression<Func<int,int>>.Lambda<Func<int,int>>(**
            **Expression.Multiply( expr.Body,**
                                 **Expression.Constant(2) ),**
            **expr.Parameters );**

        Func<int, int> func = expr.Compile();
        // 8733c15CMP3.qrk 10/7/07 2:18 PM Page 452
        // **452**
        // C H A P T E R 1 5 ■ L A M B D A E X P R E S S I O N S
        for( int i = 0; i < 10; ++i ) {
            Console.WriteLine( func(i) );
        }
    }
}
```

加粗的行显示了我将原始 lambda 表达式乘以 2 的阶段。非常重要的一点是，传递给 `Lambda<>` 方法的参数必须与原始表达式中的参数实例完全相同；也就是说，必须是 `expr.Parameters`。这是必需的。你不能向上述 `Lambda<>` 方法传递 `ParameterExpression` 的新实例；否则，在运行时你将收到类似于以下的异常，因为新的 `ParameterExpression` 实例，即使名称相同，实际上也是不同的参数实例。

`System.InvalidOperationException: Lambda Parameter not in scope`

`Expression` 类有许多派生类，以及许多用于创建其实例和组合其他表达式的静态方法。在这里逐一描述它们将是浪费时间的。因此，我建议你参考 MSDN 库中关于 `System.Linq.Expressions` 命名空间的文档，以了解所有精彩的细节。

**函数作为数据**

如果你曾经学习过诸如 Lisp 之类的函数式语言，你可能会注意到表达式树与 Lisp 及类似语言将函数表示为数据结构的方式之间的相似性。大多数人是在学术环境中接触 Lisp 的，很多时候在学术中学到的概念并不直接适用于现实世界。但是，在你将表达式树仅仅视为学术练习而摒弃之前，我想指出它们实际上非常有用。


正如你可能已经猜到的，在 C# 3.0 的范畴内，表达式树在应用于 LINQ 时极为有用。我将在第 16 章对 LINQ 进行全面介绍，但就我们这里的讨论而言，最重要的一点是：LINQ 提供了一种语言原生的、富有表现力的语法，用于描述那些无法以面向对象方式自然建模的数据操作。例如，你可以创建一个 LINQ 表达式，在大型内存数组（或任何其他 IEnumerable 类型）中搜索匹配特定模式的项。LINQ 是可扩展的，并且可以提供一种操作其他类型存储（如 XML 和关系数据库）的手段。事实上，C# 3.0 开箱即用，为关系数据库上的 LINQ 提供了多种实现（包括 LINQ to SQL、LINQ to Dataset、LINQ to Entities、LINQ to XML 和 LINQ to Objects），这些实现共同允许你对任何支持 IEnumerable 的类型执行 LINQ 操作。

那么，表达式树是如何发挥作用的呢？假设你正在实现 LINQ to SQL 来查询关系数据库。用户的数据库可能远在半个地球之外，执行一个简单的查询代价可能非常高昂。除此之外，你无法判断用户的 LINQ 表达式可能有多复杂。自然，你会想尽一切办法来提供尽可能高效的体验。

如果 LINQ 表达式以数据形式（作为表达式树）而非 IL 形式（作为委托）表示，那么你就可以对其进行操作。也许你有一个算法能够发现可以进行优化的地方，从而简化表达式。或者，当你的实现分析该表达式时，你确定可以将整个表达式打包，通过网络发送，并在服务器上完整执行。

表达式树赋予了你这种重要的能力。然后，当你完成对数据的操作后，你可以通过诸如 `LambdaExpression.Compile` 方法之类的机制，将表达式树转换为最终的可执行操作并执行。如果从一开始表达式就只能以 IL 代码的形式存在，那么你的灵活性将受到严重限制。我希望现在你能体会到 C# 3.0 中表达式树的真正威力。

**Lambda 表达式的实用应用**

既然我已经向你展示了 lambda 表达式是什么样子的，那么让我们来考虑一下可以用它们做些什么。实际上，你可以使用匿名方法或委托在 C# 2.0 中实现以下大多数示例。然而，令人惊叹的是，仅仅在语言中添加一个简单的语法糖，就能拨开迷雾，开启表达能力的无限可能。

**重温迭代器与生成器**

我已经在本书的几个地方描述过如何使用 C# 创建自定义迭代器。4 现在，我想演示如何使用 lambda 表达式来创建自定义迭代器。我想强调的是，实现算法（在本例中是迭代算法）的代码是如何被提取出来，成为一个几乎可以在任何场景中复用的方法的。

■**注意** 那些同时也是 C++ 程序员并熟悉标准模板库（STL）的读者会发现这个概念很熟悉。在 `<algorithm>` 头文件中 `std` 命名空间下定义的大多数算法，都需要你提供谓词来完成其工作。当 STL 在 20 世纪 90 年代初出现时，它像一股清新的函数式编程之风，席卷了 C++ 编程社区。

我想展示如何迭代一个泛型类型，该类型可能严格来说是一个集合，也可能不是。此外，你可以将迭代游标的行为以及如何访问集合的当前值外部化。稍加思考，你就可以从自定义迭代器创建方法中提取出几乎所有内容，包括存储项的类型、游标的类型、游标的起始状态、游标的结束状态以及如何推进游标。所有这些都在以下示例中得到了演示：

```csharp
using System;
using System.Linq;
using System.Collections.Generic;

public static class IteratorExtensions
{
    public static IEnumerable<TItem>
    MakeCustomIterator<TCollection, TCursor, TItem>(
        this TCollection collection,
        TCursor cursor,
        Func<TCollection, TCursor, TItem> getCurrent,
        Func<TCursor, bool> isFinished,
        Func<TCursor, TCursor> advanceCursor) {
        while( !isFinished(cursor) ) {
            yield return getCurrent( collection, cursor );
            cursor = advanceCursor( cursor );
        }
    }
}

public class IteratorExample
{
    static void Main() {
        var matrix = new List<List<double>> {
            new List<double> { 1.0, 1.1, 1.2 },
            new List<double> { 2.0, 2.1, 2.2 },
            new List<double> { 3.0, 3.1, 3.2 }
        };

        var iter = matrix.MakeCustomIterator(
            new int[] { 0, 0 },
            (coll, cur) => coll[cur[0]][cur[1]],
            (cur) => cur[0] > 2 || cur[1] > 2,
            (cur) => new int[] { cur[0] + 1,
                                 cur[1] + 1 } );

        foreach( var item in iter ) {
            Console.WriteLine( item );
        }
    }
}
```

看看 `MakeCustomIterator<>` 的复用性有多强！诚然，需要一些时间来适应 lambda 语法，习惯于阅读命令式编码风格的人可能会觉得难以理解。请注意，它接受三个泛型类型参数。`TCollection` 是集合的类型，在本例中，在使用点被指定为 `List<List<double>>`。`TCursor` 是游标的类型，在本例中是一个简单的整数数组，可以看作是 `matrix` 变量的坐标。而 `TItem` 是代码通过 `yield` 语句返回的类型。`MakeCustomIterator<>` 的其余参数是委托类型，它使用这些委托来决定如何迭代集合。首先，它需要一种访问集合中当前项的方法，这在以下 lambda 表达式中体现：

`(coll, cur) => coll[cur[0]][cur[1]]`

然后，它需要一种方法来确定是否已到达集合的末尾，为此我提供了以下 lambda 表达式：

`(cur) => cur[0] > 2 || cur[1] > 2`

最后，它需要知道如何推进游标，我通过以下 lambda 表达式提供了这一点：

`(cur) => new int[] { cur[0] + 1, cur[1] + 1 }`

`MakeCustomIterator<>` 的其他实现可以接受一个类型为 `IEnumerable<T>` 的第一个参数，在本例中将是 `IEnumerable<double>`。然而，当你施加这种限制时，传递给 `MakeCustomIterator<>` 的任何内容都必须实现 `IEnumerable<>`。`matrix` 变量确实实现了 `IEnumerable<>`，但并非以易于使用的形式，因为它是 `IEnumerable<List<double>>`。此外，你可以假设该集合实现了第 4 章“索引器”一节中描述的索引器，但这样做又会限制 `MakeCustomIterator<>` 的复用性以及你可以对其使用的对象。在上面的例子中，索引器实际上被用来访问当前项，但其使用被外部化了，并封装在用于访问当前项的 lambda 表达式中。



此外，由于访问集合当前项的操作被外部化，你甚至可以在迭代过程中转换原始矩阵变量中的数据。例如，我可以在访问集合当前项的 lambda 表达式中将每个值乘以 2，如下所示：

(coll, cur) => coll[cur[0]][cur[1]] * 2;

你能想象在 C# 1.0 时代使用委托实现 `MakeCustomIterator<>` 会有多痛苦吗？这正是我所说的，即使只是 C# 3.0 中 lambda 表达式语法的加入，也让人看到了令人难以置信的可能性。如果你执行前面的示例，你会看到我遍历了矩阵的对角线，如下输出所示：

2.1

3.2

作为最后一个示例，考虑你的自定义迭代器甚至根本不遍历任何项集合，而是用作数字生成器的情况，如下所示：

using System;

using System.Linq;

using System.Collections.Generic;

public class IteratorExample

{

static IEnumerable<T> MakeGenerator<T>( T initialValue, Func<T, T> advance ) {

T currentValue = initialValue;

while( true ) {

yield return currentValue;

currentValue = advance( currentValue );

}

}

static void Main() {

var iter = MakeGenerator<double>( 1,

x => x * 1.2 );

var enumerator = iter.GetEnumerator();

for( int i = 0; i < 10; ++i ) {

enumerator.MoveNext();

Console.WriteLine( enumerator.Current );

}

}

}

8733c15CMP3.qrk 10/7/07 2:18 PM Page 456

**456**

第 15 章 ■ LAMBDA 表达式

执行此代码后，你将看到以下结果：

1

1.2

1.44

1.728

2.0736

2.48832

2.985984

3.5831808

4.29981696

5.159780352

你可以让此方法无限运行下去，只有在遇到溢出异常或你手动停止执行时才会停止。但关键是，你正在迭代的项并不以集合的形式存在；相反，它们是在每次推进迭代器时按需生成的。你可以将这个概念应用于多种场景，甚至可以使用 C# 迭代器实现一个随机数生成器。

**闭包（变量捕获）与记忆化**

在第 10 章“警惕捕获变量的意外”一节中，我描述了匿名方法如何捕获其词法环境的上下文。许多人将这种现象称为变量捕获。在函数式编程术语中，它也被称为闭包。5 以下是一个简单的闭包示例：

using System;

using System.Linq;

public class Closures

{

static void Main() {

int delta = 1;

Func<int, int> func = (x) => x + delta;

int currentVal = 0;

for( int i = 0; i < 10; ++i ) {

currentVal = func( currentVal );

Console.WriteLine( currentVal );

}

}

}

变量 `delta` 和委托 `func` 构成了闭包。表达式体引用了 `delta`，因此在稍后执行时必须能够访问它。为此，编译器会为委托“捕获”该变量。在底层，这意味着委托体包含对实际变量 `delta` 的引用。此外，由于被捕获的变量对委托和包含 lambda 表达式的上下文都是可访问的，这意味着被捕获的变量可以在委托的作用域之外和带外被修改。这种行为可以为你所用，但若出乎意料，则可能导致严重的混乱。

5.
关于闭包更一般的讨论，请访问 http://en.wikipedia.org/wiki/Closure_%28computer_
science%29。

8733c15CMP3.qrk 10/7/07 2:18 PM Page 457

第 15 章 ■ LAMBDA 表达式

**457**

■**注意** 实际上，当形成闭包时，C# 3.0 编译器会获取所有这些变量，并将它们封装到一个生成的类中。它还将委托实现为该类的一个方法。在极少数情况下，你可能需要关注这一点，尤其是在性能分析中发现这成为效率负担时。

现在，我想向你展示闭包的一个绝佳应用。函数式编程的基础之一是将函数本身视为一等对象，可以对其进行操作、运算以及调用。你已经看到 lambda 表达式如何被转换为表达式树，以便你可以对其进行操作，生成或复杂或简单的表达式。但我尚未讨论的一个主题是，如何使用函数本身作为构建块来创建新函数。为了快速说明我的意思，考虑两个 lambda 表达式：

x => x * 3

x => x + 3.1415

你可以创建一个方法来组合这样的 lambda 表达式，以创建一个复合 lambda 表达式，如下所示：

using System;

using System.Linq;

public class Compound

{

**static Func<T, S> Chain<T, R, S>( Func<T, R> func1,** **Func<R, S> func2 ) {**

**return x => func2( func1(x) );**

**}**

static void Main() {

Func<int, double> func = Chain( (int x) => x * 3, (int x) => x + 3.1415 );

Console.WriteLine( func(2) );

}

}

`Chain<>` 方法接受两个委托，并通过组合它们生成第三个委托。在 `Main` 方法中，你可以看到我如何使用它来生成复合表达式。调用 `Chain<>` 后得到的委托，等同于将以下 lambda 表达式转换为委托时得到的委托：

x => (x * 3) + 3.1415

拥有一个像这样链接任意表达式的方法确实很有用，但让我们看看生成派生函数的其他方式。想象一个需要很长时间才能计算完成的操作。例如阶乘运算或计算第 n 个斐波那契数的运算。我最终想展示的一个示例是倒数斐波那契常数，其定义为：

其中 F 是斐波那契数。6

k

6.
Weisstein, Eric W. “Reciprocal Fibonacci Constant.” 来自 MathWorld——Wolfram 网络资源。
http://mathworld.wolfram.com/ReciprocalFibonacciConstant.html。

8733c15CMP3.qrk 10/7/07 2:18 PM Page 458

**458**

第 15 章 ■ LAMBDA 表达式

为了开始从计算上证明这个常数的存在，我们首先需要想出一个计算第 n 个斐波那契数的操作：

using System;

using System.Linq;

public class Proof

{

static void Main() {

**Func<int, int> fib = null;**

**fib = (x) => x > 1 ? fib(x-1) + fib(x-2) : x;**

for( int i = 30; i < 40; ++i ) {

Console.WriteLine( fib(i) );

}

}

}

当你查看这段代码时，首先映入眼帘的是斐波那契例程的形成，即 `fib` 委托。它对自己形成了一个闭包！这绝对是我所期望的一种递归形式和行为。然而，如果你执行这个示例，除非你有一台四核的强大机器，否则你会注意到它有多慢，尽管我所做的只是输出第 30 到第 39 个斐波那契数！如果是这样，那么我们甚至没有希望来演示斐波那契常数。这种缓慢源于这样一个事实：对于每个我们计算的斐波那契数，我们需要做的工作比计算前两个斐波那契数时稍微多一点，你可以看到这项工作是如何迅速膨胀的。

我们可以通过将斐波那契数缓存在内存中，用一点空间来换取时间，从而解决这个问题。但是，与其修改原始表达式，不如看看如何创建一个方法，该方法接受原始委托作为参数，并返回一个新委托来替换原始委托。最终目标是能够用派生委托替换原始委托，而不影响使用它的代码。其中一种技术称为记忆化。7


好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


这是一种缓存函数返回值及其关联输入参数的技术。该技术仅适用于无熵函数，即对于相同的输入参数，它总是返回相同的结果。然后，在调用实际函数之前，首先检查给定参数集的结果是否已被计算过，如果已计算，则直接返回该结果，而无需调用函数。对于非常复杂的函数，这种技术用少量的内存空间换取了显著的性能提升。让我们看一个例子。

using System;

using System.Linq;

using System.Collections.Generic;

public static class Memoizers

{

**public static Func<T,R> Memoize<T,R>( this Func<T,R> func ) {**

**var cache = new Dictionary<T,R>();**

**return (x) => {**

**R result = default(R);**

**if( cache.TryGetValue(x, out result) ) {**

**return result;**

**}**

7.

你可以在 http://en.wikipedia.org/wiki/Memoization 阅读更多关于记忆化的内容。此外，Wes Dyer 在他的博客 http://blogs.msdn.com/wesdyer/archive/2007/01/26/function-memoization.aspx 上有一篇关于记忆化的精彩文章。

8733c15CMP3.qrk 10/7/07 2:18 PM Page 459

第 15 章 ■ LAMBDA 表达式

**459**

**result = func(x);**

**cache[x] = result;**

**return result;**

**};**

**}**

}

public class Proof

{

static void Main() {

Func<int, int> fib = null;

fib = (x) => x > 1 ? fib(x-1) + fib(x-2) : x;

**fib = fib.Memoize();**

for( int i = 30; i < 40; ++i ) {

Console.WriteLine( fib(i) );

}

}

}

首先，请注意在 `Main` 方法中，我只添加了一条语句，即应用 `Memoize<>` 方法到委托上，以生成一个新的委托。其他所有内容保持不变，因此实现了透明可替换性的目标。`Memoize<>` 方法将原始委托（通过 `func` 参数传入）包装在另一个闭包中，该闭包包含一个 `Dictionary<>` 实例，用于存储给定委托 `func` 的缓存值。在 `Memoize<>` 接受一个委托并返回另一个委托的过程中，它引入了一个缓存，极大地提高了效率。每次调用派生委托时，它首先检查缓存，看该值是否已被计算过。

■**警告** 当然，记忆化仅适用于确定性可重复的函数，即对于相同参数保证能获得相同结果的函数。例如，真正的随机数生成器就不能被记忆化。

在你的机器上运行前面两个例子，看看它们惊人的差异。现在，我们可以通过修改 `Main` 方法，继续计算斐波那契倒数常数，如下所示：

static void Main() {

Func<ulong, ulong> fib = null;

fib = (x) => x > 1 ? fib(x-1) + fib(x-2) : x;

fib = fib.Memoize();

**Func<ulong, decimal> fibConstant = null;**

**fibConstant = (x) => {**

**if( x == 1 ) {**

**return 1 / ((decimal)fib(x));**

**} else {**

**return 1 / ((decimal)fib(x)) + fibConstant(x-1);**

**}**

**};**

**fibConstant = fibConstant.Memoize();**

Console.WriteLine( "\n{0}\t{1}\t{2}\t{3}\n",

"计数",

"斐波那契数".PadRight(24),

8733c15CMP3.qrk 10/7/07 2:18 PM Page 460

**460**

第 15 章 ■ LAMBDA 表达式

"1/斐波那契数".PadRight(24),

"斐波那契常数".PadRight(24) );

for( ulong i = 1; i <= 93; ++i ) {

Console.WriteLine( "{0:D5}\t{1:D24}\t{2:F24}\t{3:F24}", i,

fib(i),

(1/(decimal)fib(i)),

fibConstant(i) );

}

}

粗体文本显示了我创建的用于计算第 n 个斐波那契倒数常数的委托。

当你用越来越大的 x 值调用这个委托时，你应该会看到结果越来越接近斐波那契倒数常数。请注意，我也对 `fibConstant` 委托进行了记忆化。如果不这样做，当你用越来越大的 x 值调用 `fibConstant` 时，可能会因为递归而导致堆栈溢出。所以你可以看到，记忆化也使用了堆空间来换取栈空间。在输出的每一行中，代码都会输出中间值以供参考，但有趣的值在最右侧的列中。请注意，我在第 93 次迭代时停止了计算。这是因为第 94 个斐波那契数会导致 `ulong` 溢出。我可以通过使用 `System.Numeric` 命名空间中的 `BigInteger` 来解决溢出问题。

然而，这并非必要，因为这里展示的第 93 次迭代的斐波那契倒数常数已经足够接近，足以证明本例的要点。

**3.359885666243177553**039387

我已经将有效数字加粗了。8 我想你会同意记忆化是非常有用的。就此而言，使用接受函数并生成其他函数的方法可以做更多有用的事情，我将在下一节中展示。

**柯里化**

在上一节关于闭包的内容中，我演示了如何创建一个方法，该方法接受一个以委托形式给出的函数，并生成一个新函数。这个概念非常强大，而上一节中展示的记忆化就是它的一个强大应用。在本节中，我想向你展示柯里化 9 技术，其本质是创建一个操作（通常是一个方法），该操作接受一个多参数函数（通常是一个委托），并生成一个仅接受单个参数的函数。

■**注意** 如果你是熟悉 STL 的 C++ 程序员，那么如果你曾经使用过任何参数绑定器（如 `Bind1st` 和 `Bind2nd`），你无疑已经使用过柯里化操作。

假设你有一个如下所示的 lambda 表达式：`(x, y) => x + y`

8.
你可以在 http://www.research.att.com/~njas/sequences/A079586 查看斐波那契倒数常数的更多小数位。

9.
关于柯里化的更多信息，请访问 http://en.wikipedia.org/wiki/Currying。

8733c15CMP3.qrk 10/7/07 2:18 PM Page 461

第 15 章 ■ LAMBDA 表达式

**461**

现在，假设你有一个 `double` 列表，并且你想使用这个 lambda 表达式将一个常量值添加到列表中的每个项，从而生成一个新列表。理想的做法是基于原始 lambda 表达式创建一个新的委托，其中某个变量被强制为一个静态值。这个概念被称为*参数绑定*，那些在 C++ 中使用过 STL 的人可能对此非常熟悉。请看下一个例子，我在其中展示了参数绑定的实际应用：

using System;

using System.Linq;

using System.Collections.Generic;

public static class CurryExtensions

{

**public static Func<TArg1, TResult>**

**Bind2nd<TArg1, TArg2, TResult>(**

**this Func<TArg1, TArg2, TResult> func,**

**TArg2 constant ) {**

**return (x) => func( x, constant );**

**}**

}

public class BinderExample

{

static void Main() {

var mylist = new List<double> { 1.0, 3.4, 5.4, 6.54 }; var newlist = new List<double>();

// 这是原始表达式。

Func<double, double, double> func = (x, y) => x + y;

// 这是柯里化后的函数。

var funcBound = func.Bind2nd( 3.2 );

foreach( var item in mylist ) {

Console.Write( "{0}, ", item );

newlist.Add( funcBound(item) );

}

Console.WriteLine();

foreach( var item in newlist ) {

Console.Write( "{0}, ", item );

}

}

}



本示例的核心在于 **Bind2nd<>** 扩展方法，我已将其加粗。可以看到，它创建了一个闭包，并返回一个仅接受一个参数的新委托。然后，当调用这个新委托时，它会将其唯一参数作为第一个参数传递给原始委托，并将提供的常量作为第二个参数传递。为了举例说明，我遍历了 `mylist` 列表，构建了一个保存在 `newlist` 变量中的第二个列表，同时使用原始方法的柯里化版本为每个元素加上 3.2。

为了更全面地说明，我想向你展示另一种执行柯里化的方式，它与前一个示例略有不同。

```csharp
using System;
using System.Linq;
using System.Collections.Generic;
```

8733c15CMP3.qrk 10/7/07 2:18 PM 第 462 页

**462**

第 15 章 ■ LAMBDA 表达式

```csharp
public static class CurryExtensions
{
    **public static Func<TArg2, Func<TArg1, TResult>>** **Bind2nd<TArg1, TArg2, TResult>(**
        **this Func<TArg1, TArg2, TResult> func ) {**
        **return (y) => (x) => func( x, y );**
    **}**
}

public class BinderExample
{
    static void Main() {
        var mylist = new List<double> { 1.0, 3.4, 5.4, 6.54 }; 
        var newlist = new List<double>();

        // 这是原始表达式。
        Func<double, double, double> func = (x, y) => x + y;

        // 这是柯里化后的函数。
        **var funcBound = func.Bind2nd()(3.2);**

        foreach( var item in mylist ) {
            Console.Write( "{0}, ", item );
            newlist.Add( funcBound(item) );
        }

        Console.WriteLine();

        foreach( var item in newlist ) {
            Console.Write( "{0}, ", item );
        }
    }
}
```

我已将与上一个示例不同的部分加粗。在第一个示例中，`Bind2nd<>` 返回一个接受单个整数并返回一个整数的委托。在这个示例中，我将 `Bind2nd<>` 改为返回一个接受单个参数（即要绑定到原始函数第二个参数的值）的委托，并返回另一个委托，即柯里化后的函数。两种形式都是完全有效的。但纯粹主义者可能更喜欢第二种形式。

**匿名递归**

在之前题为“闭包（变量捕获）与记忆化”的小节中，我展示了一种在计算斐波那契数列时使用闭包的递归形式。为了便于讨论，让我们看一个类似的闭包，它可以用来计算一个数的阶乘。

```csharp
Func<int, int> fact = null;
fact = (x) => x > 1 ? x * fact(x-1) : 1;
```

这段代码之所以能工作，是因为 `fact` 对自身形成了一个闭包，并且也调用了自身。也就是说，在第二行中，`fact` 被赋值为用于计算阶乘的 lambda 表达式，它捕获了 `fact` 委托本身。尽管这种递归有效，但它极其脆弱，使用时必须非常小心。

请记住，即使闭包捕获了一个变量供匿名方法（此处以 lambda 表达式实现）内部使用，这个被捕获的变量仍然可以从捕获它的匿名方法或 lambda 表达式的外部上下文进行访问和修改。

8733c15CMP3.qrk 10/7/07 2:18 PM 第 463 页

第 15 章 ■ LAMBDA 表达式

**463**

例如，考虑如果你执行以下操作会发生什么：

```csharp
Func<int, int> fact = null;
fact = (x) => x > 1 ? x * fact(x-1) : 1;
**Func<int, int> newRefToFact = fact;**
```

由于 CLR 中的对象是引用类型，`newRefToFact` 和 `fact` 现在引用同一个委托。现在，想象一下你随后做了类似这样的事情：

```csharp
Func<int, int> fact = null;
fact = (x) => x > 1 ? x * fact(x-1) : 1;
Func<int, int> newRefToFact = fact;
**fact = (x) => x + 1;**
```

现在递归被破坏了！你能看出原因吗？原因是我们修改了被捕获的变量 `fact`。我们将 `fact` 重新赋值为引用基于 lambda 表达式 `(x) => x+1` 的新委托。但是 `newRefToFact` 仍然引用 lambda 表达式 `(x) => x > 1 ? x * fact(x-1) : 1`。

然而，当 `newRefToFact` 引用的委托调用 `fact` 时，它最终会得到新的表达式 `(x) => x+1`，这与我们之前的递归行为不同。

有几种方法可以解决这个问题，但典型的方法是使用匿名递归¹⁰。最终的做法是修改上面的阶乘 lambda 表达式，使其接受另一个参数，该参数是在需要递归时调用的委托。本质上，这移除了闭包，并将被捕获的变量转换为委托的一个参数。最终得到的结果类似于以下内容：

```csharp
delegate TResult AnonRec<TArg,TResult>( AnonRec<TArg,TResult> f, TArg arg ); 
AnonRec<int, int> fact = (f, x) => x > 1 ? x * f(f, x-1) : 1;
```

这里的关键是，不再依赖作为委托的被捕获变量进行递归，而是将要递归的委托作为参数传递。在这个例子中，递归委托由参数 `f` 表示。因此，请注意 `fact` 不仅接受 `f` 作为参数，而且为了递归而调用它，并将 `f` 传递给委托的下一次迭代。本质上，被捕获的变量现在存在于栈上，因为它被传递给表达式的每次递归。然而，由于它在栈上，它被递归机制从底层修改的危险现在已经消失了。

关于这种技术的更多细节，我强烈建议你阅读 Wes Dyer 在 http://blogs.msdn.com/wesdyer 上发表的题为“Anonymous Recursion in C#”的博客文章。Wes 是 C# 团队的成员之一，也是一位卓越的函数式编程爱好者。在他的博客文章中，他演示了如何实现一个 Y 不动点组合子，该组合子推广了前面展示的匿名递归的概念¹¹。

¹⁰. 关于匿名递归的更多理论细节，请参考 http://en.wikipedia.org/wiki/Anonymous_recursion 上的文章。
¹¹. 在 http://en.wikipedia.org/wiki/Fixed_point_combinator 上阅读更多关于 Y 不动点组合子的信息。

8733c15CMP3.qrk 10/7/07 2:18 PM 第 464 页

**464**

第 15 章 ■ LAMBDA 表达式

**小结**

在本章中，我向你介绍了 lambda 表达式的语法，它在很大程度上是匿名方法的替代品。事实上，lambda 表达式没有随 C# 2.0 一起出现是一种遗憾，因为那样的话就不需要匿名方法了。我展示了如何将带有和不带有语句体的 lambda 表达式转换为委托。此外，你还看到了不带语句体的 lambda 表达式如何基于 `System.Linq.Expression` 命名空间中定义的 `Expression<T>` 类型转换为表达式树。使用表达式树，你可以在实际将其编译为委托并调用之前，对表达式树应用转换。在本章的最后，我向你展示了 lambda 表达式的一些有用应用。这些应用包括创建通用迭代器、使用闭包进行记忆化、使用柯里化进行委托参数绑定，以及介绍匿名递归的概念。

几乎所有这些都是函数式编程的基础。尽管人们可以使用匿名方法在 C# 2.0 中实现所有这些技术，但 lambda 语法被引入该语言使得使用这些技术更加自然，也更少繁琐。

下一章将介绍 LINQ，它是所有 C# 3.0 新特性的集大成者。我还将继续关注它所带来的函数式编程方面。

8733c16CMP5.qrk 10/10/07 7:59 PM 第 465 页

**11**

第 16 章

LINQ：语言集成查询



**C** 风格语言（包括 C#）本质上是命令式的，这意味着重点放在系统的状态上，并随时间对该状态进行修改。而 SQL 等数据采集语言本质上是函数式的，这意味着重点放在操作上，并且过程中很少或根本不使用不可变数据。LINQ 弥合了命令式编程风格与函数式编程风格之间的鸿沟。LINQ 是一个庞大的主题，值得用整本书来专门介绍它以及你能用它做什么。¹ 有几种现成的 LINQ 实现，它们是 LINQ to Objects、LINQ to SQL、LINQ to Dataset 和 LINQ to XML。我将重点介绍 LINQ to Objects，因为我能够在无需引入额外层和技术的情况下传达 LINQ 的核心思想。

■**注意** LINQ 的开发始于微软一段时间以前，源于 Anders Hejlsberg 和 Peter Golde 的努力。其想法是创建一种更自然、与语言集成的数据访问方式，以便从 C# 等语言内部访问数据。然而，同时，人们也不希望以破坏 C# 编译器稳定性或使语言变得过于笨重的方式来实现它。事实证明，在语言中实现一些基础构建块以提供 LINQ 的功能和表现力是合理的。因此，我们有了 lambda 表达式、匿名类型、扩展方法和隐式类型变量等特性。这些特性本身都非常出色，但可以说它们是由 LINQ 催生出来的。

LINQ 在让程序员专注于业务逻辑方面做得非常出色，同时减少了编写通常与数据访问代码相关的繁琐样板代码的时间。如果你有构建数据感知应用程序的经验，想想你有多少次发现自己一遍又一遍地编写相同类型的样板代码。LINQ 减轻了其中的一些负担。

**通往数据的桥梁**

在本书中，我一直强调 C# 3.0 中引入的几乎所有新特性都促进了函数式编程模型。这是有充分理由的，因为数据查询通常是一个函数式过程。例如，一条 SQL 语句精确地告诉服务器你想要什么以及要做什么。它并不真正描述对象和结构以及它们如何在静态和动态上相互关联，而这正是你在使用面向对象语言设计新应用程序时通常会做的事情。因此，函数式编程是这里的关键，你从其他函数式编程语言（如 Lisp、Scheme 或 F#）中熟悉的任何技术都适用。

¹
关于 LINQ 的更广泛介绍，我建议你查阅 Joseph C. Rattz, Jr. 所著的 *Pro LINQ: Language Integrated Query in C# 2008*（伯克利，加州：Apress，2007 年）。

**465**

8733c16CMP5.qrk 10/10/07 7:59 PM 第 466 页

**466**

第 16 章 ■ LINQ：语言集成查询

**查询表达式**

乍一看，LINQ 查询表达式看起来很像 SQL 表达式。但不要搞错。LINQ 不是 SQL。首先，LINQ 是强类型的。毕竟，C# 是一种强类型语言，因此 LINQ 也是如此。该语言添加了八个用于构建查询表达式的新关键字。然而，从编译器的角度来看，它们的实现非常简单。LINQ 查询表达式会被转换为对序列或集合的一系列扩展方法调用。这组扩展方法被明确定义，称为*标准查询运算符*。

■**注意** 这种 LINQ 模型具有相当的可扩展性。如果编译器只是将查询表达式转换为一系列扩展方法调用，那么你就可以提供这些扩展方法的自定义实现。事实上，情况正是如此。例如，`System.Linq.Enumerable` 类为 LINQ to Objects 提供了这些方法的实现，而 `System.Linq.Queryable` 则为 LINQ to SQL 提供了这些方法的实现。

让我们直接开始，看看查询是什么样的。考虑以下示例，我创建了一个 Employee 对象集合，然后执行一个简单查询：

```csharp
using System;
using System.Linq;
using System.Collections.Generic;

public class Employee
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public Decimal Salary { get; set; }
    public DateTime StartDate { get; set; }
}

public class SimpleQuery
{
    static void Main() {
        // 创建我们的员工数据库。
        var employees = new List<Employee> {
            new Employee {
                FirstName = "Joe",
                LastName = "Bob",
                Salary = 94000,
                StartDate = DateTime.Parse("1/4/1992") },
            new Employee {
                FirstName = "Jane",
                LastName = "Doe",
                Salary = 123000,
                StartDate = DateTime.Parse("4/12/1998") },
            new Employee {
                FirstName = "Milton",
                LastName = "Waddams",
                Salary = 1000000,
                StartDate = DateTime.Parse("12/3/1969") }
        };

        var query = from employee in employees
                    where employee.Salary > 100000
                    orderby employee.LastName, employee.FirstName
                    select new { LastName = employee.LastName,
                                 FirstName = employee.FirstName };

        Console.WriteLine( "高薪员工:" );
        foreach( var item in query ) {
            Console.WriteLine( "{0}, {1}",
                item.LastName,
                item.FirstName );
        }
    }
}
```

首先，99% 的情况下，你都需要导入 `System.Linq` 命名空间，正如我在下面“标准查询运算符”一节中所示。在这个例子中，我将查询表达式加粗以使其突出。如果你是第一次看到 LINQ 表达式，那会相当令人震惊！毕竟，C# 是一种语法上从 C++ 和 Java 演变而来的语言，而 LINQ 语法看起来与这些语言完全不同。

■**注意** 对于熟悉 SQL 的人来说，你首先注意到的可能是这个查询与你习惯的顺序相反。在 SQL 中，`select` 子句通常是表达式的开头。在 C# 中这种反转是有道理的，原因有几个。一个原因是让 Intellisense 能够工作。在这个例子中，如果 `select` 子句出现在前面，Intellisense 将很难知道 `employee` 提供了哪些属性，因为它甚至还不知道 `employee` 的类型。

在查询表达式之前，我创建了一个简单的 Employee 实例列表，只是为了有一些数据可以处理。每个查询表达式都以一个 `from` 子句开始，该子句声明了一个所谓的*范围变量*。我们示例中的 `from` 子句与 `foreach` 语句非常相似，因为它遍历 `employees` 集合，并在每次迭代中将集合中的每个项存储在变量 `employee` 中。在 `from` 子句之后，查询由一系列子句组成，我们可以使用各种查询运算符来过滤由范围变量表示的数据。如你所见，在我的示例中，我应用了一个 `where` 子句和一个 `orderby` 子句。最后，表达式以一个*投影*运算符结束。当你在查询表达式中执行投影时，你通常是在创建另一个信息集合或一条信息，它是范围变量所迭代集合的转换版本。在前面的例子中，我只想要结果中员工的名字和姓氏。



构建查询表达式的最终结果会形成一个所谓的*查询变量*，在此示例中即为 `query`。请注意，我使用隐式类型变量来引用它。毕竟，你能想象出 `query` 的类型是什么吗？如果你有兴趣，可以将 `query.GetType` 发送到控制台，你会看到其类型如下所示：

System.Linq.Enumerable+<SelectIterator>d__b`2[Employee, ➥

<>f__AnonymousType0`2[System.String,System.String]]

另一件需要注意的事情是，我在 `select` 子句中使用了匿名类型。我希望查询能将原始数据转换为一个结构集合，其中每个实例仅包含 `FirstName` 属性和 `LastName` 属性，别无其他。诚然，我可以在查询之前定义这样一个结构，并让 `select` 子句实例化该类型的实例，但这样做会削弱 LINQ 查询的便利性和表现力。

最重要的是，正如我稍后在“惰性的优点”一节中详细说明的那样，查询表达式在查询变量被赋值时并不会执行。相反，此示例中的查询变量实现了 `IEnumerable` 的泛型形式，随后在查询变量上使用 `foreach` 才产生了示例的最终结果。

**再探扩展方法和 Lambda 表达式**

在我更详细地分解 LINQ 表达式的各个元素之前，我想向你展示另一种完成工作的方式。实际上，这或多或少就是编译器在底层所做的事情。

在像 C# 这样以命令式为主的语言中，LINQ 语法看起来非常陌生。人们很容易得出结论，认为 C# 语言为了实现 LINQ 经历了大规模修改。实际上，编译器只是简单地将 LINQ 表达式转换为一系列接受 lambda 表达式的扩展方法调用。

如果你查看 `System.Linq` 命名空间，你会发现两个有趣的静态类，它们充满了扩展方法：`Enumerable` 和 `Queryable`。`Enumerable` 定义了一组可用于 `IEnumerable` 类型的泛型扩展方法，而 `Queryable` 则定义了同样一组可用于 `IQueryable` 类型的泛型扩展方法。如果你查看这些扩展方法的名称，你会发现它们与查询表达式中的子句名称相同。这并非巧合，因为这些扩展方法实现了我在上一节中提到的标准查询运算符。事实上，上一节示例中的查询表达式可以用以下代码替换：

```csharp
var query = employees
    .Where( emp => emp.Salary > 100000 )
    .OrderBy( emp => emp.LastName )
    .OrderBy( emp => emp.FirstName )
    .Select( emp => new {LastName = emp.LastName,
                         FirstName = emp.FirstName} );
```

请注意，这仅仅是 `employees` 实现的 `IEnumerable` 上的一系列扩展方法调用。实际上，你可以更进一步，通过移除扩展方法语法，直接将其作为静态方法调用来翻转语句，如下所示：

```csharp
var query =
    Enumerable.Select(
        Enumerable.OrderBy(
            Enumerable.OrderBy(
                Enumerable.Where(
                    employees, emp => emp.Salary > 100000),
                emp => emp.LastName ),
            emp => emp.FirstName ),
        emp => new {LastName = emp.LastName,
                    FirstName = emp.FirstName} );
```

但你为什么要这样做呢？我在此展示它仅仅是为了说明，以便你了解底层实际发生的事情。那些对 C# 2.0 匿名方法情有独钟的人甚至可以更进一步，用匿名方法替换 lambda 表达式。毋庸置疑，即使在 LINQ 上下文之外，`Enumerable` 和 `Queryable` 扩展方法也非常有用。

**标准查询运算符**

LINQ 建立在标准查询运算符的使用之上，这些运算符是操作序列（例如实现 `IEnumerable` 或 `IQueryable` 的集合）的方法。如前所述，当 C# 编译器遇到查询表达式时，它会将该表达式转换为对实现该行为的扩展方法的一系列调用。

这种方法有两个好处。其一，你通常可以通过直接调用扩展方法来执行与 LINQ 查询表达式相同的操作。生成的代码不如使用查询表达式的代码易读。然而，有时你可能需要扩展方法的功能，而完整的查询表达式可能显得大材小用。

这种方法的最大好处是 LINQ 是可扩展的。也就是说，你可以定义自己的扩展方法集，编译器在编译 LINQ 查询表达式时会生成对它们的调用。例如，假设你没有导入 `System.Linq` 命名空间，而是想提供自己的 `Where` 和 `Select` 实现。你可以像下面这样做：

```csharp
using System;
using System.Collections.Generic;

public static class MySqoSet
{
    public static IEnumerable<T> Where<T> (
        this IEnumerable<T> source,
        System.Func<T,bool> predicate ) {
        Console.WriteLine( "My Where implementation called." );
        return System.Linq.Enumerable.Where( source,
            predicate );
    }

    public static IEnumerable<R> Select<T,R> (
        this IEnumerable<T> source,
        System.Func<T,R> selector ) {
        Console.WriteLine( "My Select implementation called." );
        return System.Linq.Enumerable.Select( source,
            selector );
    }
}

public class CustomSqo
{
    static void Main() {
        int[] numbers = { 1, 2, 3, 4 };
        var query = from x in numbers
                    where x % 2 == 0
                    select x * 2;
        foreach( var item in query ) {
            Console.WriteLine( item );
        }
    }
}
```

请注意，我无需导入 `System.Linq` 命名空间。除了增加便利性之外，这也有助于证明我的观点，因为不导入 `System.Linq` 命名空间会阻止编译器自动在 `System.Linq.Enumerable` 中找到扩展方法。在 `MySqoSet` 静态类中，我提供了标准查询运算符 `Where` 和 `Select` 的自定义实现，它们只是记录一条消息，然后转发给 `Enumerable` 中的实现。如果你运行此示例，输出将如下所示：

```
My Where implementation called.
My Select implementation called.
```

你可以将这个练习再深入一步，想象一下你想对不支持 `IEnumerable` 的集合使用 LINQ。虽然你通常会让你自己的集合支持 `IEnumerable`，但为了讨论，假设它支持自定义接口 `IMyEnumerable`。在这种情况下，你可以提供自己的一套标准查询运算符，这些运算符操作 `IMyEnumerable` 而不是 `IEnumerable`。不过，有一个缺点。如果你的类型不是派生自 `IEnumerable`，那么你就不能使用 LINQ 查询表达式，因为 `from` 子句需要一个实现 `IEnumerable` 的数据源。但是，你可以在你的 `IMyEnumerable` 类型上调用标准查询运算符来达到同样的效果。我将在后面的“函数式编程技术”一节中展示一个例子，该节基于第 14 章的一个示例进行构建。

**C# 查询关键字**

C# 2008 引入了一小组用于创建 LINQ 查询表达式的新关键字。它们是 `from`、`join`、`where`、`group`、`into`、`let`、`orderby` 和 `select`。在接下来的几节中，我将介绍它们使用的主要要点。

**from 子句和范围变量**



每个查询都以 `from` 子句开头。`from` 子句是一个生成器，同时也定义了范围变量，这是一种局部变量，用于在查询表达式应用于输入集合时表示集合中的每个项。`from` 子句类似于命令式编程风格中的 `foreach` 构造，而范围变量的用途与 `foreach` 语句中的迭代变量相同。

一个查询表达式可能包含多个 `from` 子句。在这种情况下，你会有多个范围变量，这类似于嵌套的 `foreach` 子句。下一个示例使用多个 `from` 子句生成你可能在小学时见过的乘法表，尽管不是表格格式，并且略有重复：

```csharp
using System;

using System.Linq;

public class MultTable

{

static void Main() {

**var query = from x in Enumerable.Range(0,10)**

**from y in Enumerable.Range(0,10)**

**select new {**

**X = x,**

**Y = y,**

**Product = x * y**

**};**

foreach( var item in query ) {

Console.WriteLine( "{0} * {1} = {2}",

item.X,

item.Y,

item.Product );

}

}

}
```

请记住，LINQ 表达式会被编译为强类型代码。那么在这个示例中，`x` 和 `y` 的类型是什么？编译器会根据 `Range` 返回的 `IEnumerable<T>` 接口的类型参数来推断这两个范围变量的类型。由于 `Range` 返回的类型是 `IEnumerable<int>`，因此 `x` 和 `y` 的类型是 `int`。现在，你可能想知道，如果要将查询表达式应用于仅支持非泛型 `IEnumerable` 接口的集合，会发生什么情况。在这些情况下，你必须显式指定范围变量的类型，如下所示：

```csharp
using System;

using System.Linq;

using System.Collections;

public class NonGenericLinq

{

static void Main() {

ArrayList numbers = new ArrayList();

numbers.Add( 1 );

numbers.Add( 2 );

var query = from int n in numbers

select n * 2;

foreach( var item in query ) {

Console.WriteLine( item );

}

}

}
```

你可以看到，我显式地将范围变量 `n` 的类型指定为 `int`。在运行时，会执行强制转换，这可能会因 `InvalidCastException` 而失败。因此，最好尽量使用泛型、强类型的 `IEnumerable<T>` 而不是 `IEnumerable`，这样这类错误就能在编译时而不是运行时被捕获。

■**注意** 正如我在本书中一直强调的，编译器是你最好的朋友。尽可能多地利用它的功能，在编译时而不是运行时捕获编码错误。像 C# 这样的强类型语言依赖编译器来验证我们对代码中定义的类型所执行操作的完整性。如果你抛弃类型，处理诸如 `System.Object` 这样的通用类型，而不是对象的真实具体类型，你就抛弃了编译器最强大的能力之一。那么，如果代码中存在基于类型的错误，并且在发布前质量保证未能捕获它，你可以肯定，客户会以最直接的方式让你知道！

**join 子句**

在 `from` 子句之后，你可以使用 `join` 子句来关联两个独立来源的数据。在对象通过层次结构和其他关联关系链接的环境中，通常不需要连接操作。然而，在关系数据库世界中，两个独立集合（或表）中的项之间通常没有硬性链接，除了每个记录中项之间的相等关系。当你在创建 `join` 子句时，由你来定义这种相等操作。请考虑以下示例：

```csharp
using System;

using System.Linq;

using System.Collections.Generic;

public class EmployeeId

{

public string Id { get; set; }

public string Name { get; set; }

}
```


public class EmployeeNationality
{
    public string Id { get; set; }
    public string Nationality { get; set; }
}

public class JoinExample
{
    static void Main() {
        // 构建员工集合
        var employees = new List<EmployeeId>() {
            new EmployeeId{ Id = "111-11-1111",
                Name = "Ed Glasser" },
            new EmployeeId{ Id = "222-22-2222",
                Name = "Spaulding Smails" },
            new EmployeeId{ Id = "333-33-3333",
                Name = "Ivan Ivanov" },
            new EmployeeId{ Id = "444-44-4444",
                Name = "Vasya Pupkin" }
        };

        // 构建国籍集合
        var empNationalities = new List<EmployeeNationality>() {
            new EmployeeNationality{ Id = "111-11-1111",
                Nationality = "American" },
            new EmployeeNationality{ Id = "333-33-3333",
                Nationality = "Russian" },
            new EmployeeNationality{ Id = "222-22-2222",
                Nationality = "Irish" },
            new EmployeeNationality{ Id = "444-44-4444",
                Nationality = "Russian" }
        };

        // 构建查询
        var query = from emp in employees
                    **join n in empNationalities**
                    **on emp.Id equals n.Id**
                    orderby n.Nationality descending
                    select new {
                        Id = emp.Id,
                        Name = emp.Name,
                        Nationality = n.Nationality
                    };

        foreach( var person in query ) {
            Console.WriteLine( "{0}, {1}, \t{2}",
                person.Id,
                person.Name,
                person.Nationality );
        }
    }
}

在此示例中，我有两个集合。第一个集合仅包含员工数据库及其员工标识号。第二个集合包含员工国籍数据库，其中每位员工仅通过员工 ID 标识。为简化示例，所有数据均为字符串。现在，我希望获取所有员工姓名及其国籍的列表，并按国籍降序排序。由于没有单一数据源包含此信息，因此 `join` 子句在此处非常有用。`join` 允许我们融合两个数据源的信息，而 LINQ 让这一切变得轻而易举！在查询表达式中，我已突出显示了 `join` 子句。对于范围变量 `emp` 引用的每个项，它会在 `empNationalities` 集合中查找 `Id` 与 `emp` 引用的 `Id` 相等的项。然后，我的投影子句（即 `select` 子句）在构建结果时从两个集合中提取数据，并将这些数据投影到匿名类型中。因此，查询的结果是一个单一集合，其中来自 `employees` 和 `empNationalities` 的每个项都融合为一个。如果执行此示例，结果如下所示：

333-33-3333, Ivan Ivanov, Russian
444-44-4444, Vasya Pupkin, Russian
222-22-2222, Spaulding Smails, Irish
111-11-1111, Ed Glasser, American

当查询包含 `join` 操作时，除非其后跟有 `into` 子句，否则编译器会在底层将其转换为 `Join` 扩展方法调用。如果存在 `into` 子句，编译器将使用 `GroupJoin` 扩展方法，该方法还会对结果进行分组。有关 `join` 和 `into` 子句更高级用法的更多信息，请参考 MSDN 上关于 LINQ 的文档，或参阅 Joseph C. Rattz, Jr. 所著的 *Pro LINQ: Language Integrated Query in C# 2008*（Apress, 2007）。

■**注意** 查询中完全可以包含多个 `join` 子句，以同时融合来自三个不同集合的数据。在前面的示例中，您可能有一个表示每个国家所使用语言的集合，并且您可以将 `empNationalities` 集合中的每个项与该语言集合中的项进行连接。为此，您只需将一个 `join` 子句放在另一个之后即可。

**where 子句与筛选器**

在一个或多个 `from` 子句生成器（或 `join` 子句，如果有的话）之后，通常需要放置一个或多个筛选子句。筛选器由 `where` 关键字后跟一个谓词表达式组成。



`where` 子句会被转换为对 `Where` 扩展方法的调用，而谓词则以 lambda 表达式的形式传递给 `Where` 方法。如果你对 `IEnumerable` 类型执行查询，则会调用 `Enumerable.Where`，它会将 lambda 表达式转换为委托。相反，如果你通过 `IQueryable` 接口对集合执行查询，则会调用 `Queryable.Where`，它会将 lambda 表达式转换为表达式树。² 稍后，在名为“再谈表达式树”的小节中，我将进一步讨论 LINQ 中的表达式树。

**orderby 子句**

`orderby` 子句用于对查询结果序列进行排序。`orderby` 关键字后面紧跟的是排序依据项，通常是范围变量的某个属性。你可以按升序或降序排序，如果未使用 `ascending` 或 `descending` 关键字指定，则默认采用升序。在 `orderby` 子句之后，你可以通过逗号分隔每个排序项来设置无限数量的子排序，如下所示：

```csharp
using System;
using System.Linq;
using System.Collections.Generic;

public class Employee
{
    public string LastName { get; set; }
    public string FirstName { get; set; }
    public string Nationality { get; set; }
}

public class OrderByExample
{
    static void Main() {
        var employees = new List<Employee>() {
            new Employee {
                LastName = "Glasser", FirstName = "Ed", Nationality = "American"
            },
            new Employee {
                LastName = "Pupkin", FirstName = "Vasya", Nationality = "Russian"
            },
            new Employee {
                LastName = "Smails", FirstName = "Spaulding", Nationality = "Irish"
            },
            new Employee {
                LastName = "Ivanov", FirstName = "Ivan", Nationality = "Russian"
            }
        };

        var query = from emp in employees
                    **orderby emp.Nationality,**
                    **emp.LastName descending,**
                    **emp.FirstName descending**
                    select emp;

        foreach( var item in query ) {
            Console.WriteLine( "{0},\t{1},\t{2}",
                item.LastName,
                item.FirstName,
                item.Nationality );
        }
    }
}
```

注意，由于 `select` 子句只是返回范围变量，因此整个查询表达式实际上只是一个排序操作。但这在 C# 中确实是一种非常便捷的排序方式。在此示例中，我首先按 `Nationality` 升序排序，然后 `orderby` 子句中的第二个表达式按 `LastName` 降序对每个国籍组的结果进行排序，最后，每个组再按 `FirstName` 降序排序。

在编译时，编译器会将 `orderby` 子句中的第一个表达式转换为对 `OrderBy` 标准查询运算符扩展方法的调用。任何后续的次要排序表达式都会被转换为链式调用的 `ThenBy` 扩展方法。

**select 子句与投影**

在 LINQ 查询中，`select` 子句用于生成查询的最终结果。它被称为*投影器*，因为它将查询中的数据投影（即转换）为便于消费的形式。如果查询表达式中存在任何过滤用的 `where` 子句，它们必须位于 `select` 子句之前。编译器会将 `select` 子句转换为对 `Select` 扩展方法的调用。

`select` 子句的主体被转换为一个 lambda 表达式，该表达式被传递给 `Select` 方法，用于生成结果集中的每一项。

匿名类型在这里非常实用，你可能会猜对，匿名类型特性正是在 LINQ 开发过程中，从 `select` 操作中诞生的。为了说明为什么匿名类型在这种情况下如此方便，请看以下示例：

```csharp
using System;
using System.Linq;

public class Result
{
```


public Result( int input, int output ) {

Input = input;

Output = output;

}

public int Input { get; set; }

public int Output { get; set; }

}

public class Projector

{

static void Main() {

int[] numbers = { 1, 2, 3, 4 };

8733c16CMP5.qrk 10/10/07 7:59 PM Page 476

**476**

第 16 章 ■ LINQ：语言集成查询

var query = from x in numbers

select new Result( x, x*2 );

foreach( var item in query ) {

Console.WriteLine( "Input = {0}, Output = {1}",

item.Input,

item.Output );

}

}

}

这段代码可以工作。然而，请注意我不得不声明一个新类型 `Result` 仅仅为了保存查询的结果。现在，如果将来我想把结果改为包含 x、x*2 和 x*3，该怎么办？我必须先去修改 `Result` 类的定义来适应这种变化。哎呀！使用匿名类型要简单得多，如下所示：

using System;

using System.Linq;

public class Projector

{

static void Main() {

int[] numbers = { 1, 2, 3, 4 };

var query = from x in numbers

select **new {**

**Input = x,**

**Output = x*2 };**

foreach( var item in query ) {

Console.WriteLine( "Input = {0}, Output = {1}",

item.Input,

item.Output );

}

}

}

现在好多了！我可以去给结果类型添加一个新属性，比如叫它 `Output2`，并且除了查询表达式内部的匿名类型实例化之外，它不会强制任何其他更改。现有代码将继续工作，任何想使用新属性 `Output2` 的人都可以使用它。

当然，在某些情况下，你确实希望在 `select` 子句中使用预定义类型。然而，你越是能尽量使用匿名类型，将来就越灵活。

**let 子句**

`let` 子句引入了一个新的局部标识符，该标识符可以在查询的后续部分中被引用。可以把它看作一个局部变量，仅在查询表达式内部可见，就像普通代码块中的局部变量仅在该块内可见一样。考虑以下示例：

using System;

using System.Linq;

using System.Collections.Generic;

8733c16CMP5.qrk 10/10/07 7:59 PM Page 477

第 16 章 ■ LINQ：语言集成查询

**477**

public class Employee

{

public string LastName { get; set; }

public string FirstName { get; set; }

}

public class OrderByExample

{

static void Main() {

var employees = new List<Employee>() {

new Employee {

LastName = "Glasser", FirstName = "Ed"

},

new Employee {

LastName = "Pupkin", FirstName = "Vasya"

},

new Employee {

LastName = "Smails", FirstName = "Spaulding"

},

new Employee {

LastName = "Ivanov", FirstName = "Ivan"

}

};

var query = from emp in employees

**let fullName = emp.FirstName +**

**" " + emp.LastName**

orderby fullName

select fullName;

foreach( var item in query ) {

Console.WriteLine( item );

}

}

}

在这个示例中，我想按升序对姓名进行排序，但排序依据是由 `FirstName` 和 `LastName` 组合而成的全名。我通过使用 `let` 子句来定义 `fullName` 变量，从而引入了这个结构。

由 `let` 子句引入的局部标识符的另一个好处是，如果它们引用了集合，那么你可以将该变量用作另一个 `from` 子句的输入，以创建一个新的、派生的范围变量。在之前题为“from 子句和范围变量”的部分中，我给出了一个使用多个 `from` 子句生成乘法表的示例。以下是该示例的一个细微变体，使用了 `let` 子句：

using System;

using System.Linq;

public class MultTable

{

static void Main() {

var query = from x in Enumerable.Range(0,10)

**let innerRange = Enumerable.Range(0, 10)**

**from y in innerRange**

8733c16CMP5.qrk 10/10/07 7:59 PM Page 478

**478**

第 16 章 ■ LINQ：语言集成查询

select new {

X = x,

Y = y,

Product = x * y

};

foreach( var item in query ) {

Console.WriteLine( "{0} * {1} = {2}",

item.X,

item.Y,

item.Product );

}

}

}



我已将本次查询与之前示例的变更部分加粗显示。请注意，我新增了一个名为 `innerRange` 的中间标识符，然后通过紧随其后的 `from` 子句对该集合进行迭代。

**group 子句**

查询表达式可以包含一个可选的 `group` 子句，该子句在划分查询输入方面非常强大。`group` 子句是一个投影器，因为它将数据投影到 `IGrouping` 接口的集合中。正因如此，`group` 子句可以像 `select` 子句一样，成为查询中的最后一个子句。`IGrouping` 接口定义在 `System.Linq` 命名空间中，并且它派生自 `IEnumerable` 接口。因此，你可以在任何可以使用 `IEnumerable` 接口的地方使用 `IGrouping` 接口。`IGrouping` 带有一个名为 `Key` 的属性，该属性是界定子集的对象。每个结果集都是通过对 `Key` 与一条输入数据或从输入数据派生的数据应用等价运算符而形成的。让我们看一个示例，该示例接受一系列整数，并将它们划分为奇数和偶数集合。³

using System;

using System.Linq;

public class GroupExample

{

static void Main() {

int[] numbers = {

0, 1, 2, 3, 4, 5, 6, 7, 8, 9

};

// 将数字划分为奇数和偶数。

**var query = from x in numbers**

**group x by x % 2;**

foreach( var group in query ) {

Console.WriteLine( "mod2 == {0}", group.Key );

foreach( var number in group ) {

Console.Write( "{0}, ", number );

}

³

在讨论 `group` 子句时，我是在集合论的语境下使用*划分*这个词。也就是说，空间 S 的一个集合划分是一组不相交子集的集合，这些子集的并集等于 S。

8733c16CMP5.qrk 10/10/07 7:59 PM 第 479 页

第 16 章 ■ LINQ：语言集成查询

**479**

Console.WriteLine( "\n" );

}

}

}

首先，请注意此查询中没有 `select` 子句。查询的最终结果是一个包含两个 `IGrouping` 实例的序列。结果序列中的第一个实例包含偶数，第二个实例包含奇数，如下输出所示：mod2 == 0

0, 2, 4, 6, 8,

mod2 == 1

1, 3, 5, 7, 9,

第一个 `foreach` 循环遍历这两个组，或者更确切地说，遍历这两个 `IGrouping` 实例。由于每个 `IGrouping` 都实现了 `IEnumerable`，因此存在一个嵌套的 `foreach` 循环来遍历组中的所有项。如你所见，这个简单的查询遍历了源数据集合 `numbers` 中的所有项，并生成了两个结果组。在内部，编译器会将每个 `group` 子句转换为对 `GroupBy` 标准查询运算符的调用。

`group` 子句还可以使用多个键（也称为复合键）来划分输入集合。我更倾向于将其视为根据一个由多个数据片段组成的键进行排序。

为了执行这样的分组，你可以使用匿名类型将多个键引入查询，如下例所示：

using System;

using System.Linq;

using System.Collections.Generic;

public class Employee

{

public string LastName { get; set; }

public string FirstName { get; set; }

public string Nationality { get; set; }

}

public class OrderByExample

{

static void Main() {

var employees = new List<Employee>() {

new Employee {

LastName = "Jones", FirstName = "Ed",

Nationality = "American"

},

new Employee {

LastName = "Ivanov", FirstName = "Vasya", Nationality = "Russian"

},

new Employee {

LastName = "Jones", FirstName = "Tom", Nationality = "Welsh"

},

new Employee {

8733c16CMP5.qrk 10/10/07 7:59 PM 第 480 页

**480**

第 16 章 ■ LINQ：语言集成查询

LastName = "Smails", FirstName = "Spaulding", Nationality = "Irish"

},

new Employee {

LastName = "Ivanov", FirstName = "Ivan", Nationality = "Russian"

}

};

**var query = from emp in employees**

**group emp by new {**

**Nationality = emp.Nationality,**

**LastName = emp.LastName**

**};**

foreach( var group in query ) {

Console.WriteLine( group.Key );

foreach( var employee in group ) {



Console.WriteLine( employee.FirstName );

}

Console.WriteLine();

}

}

}

请注意 group 子句中的匿名类型。它的意思是：我希望将输入集合划分为多个组，这些组中 Nationality 和 LastName 都相同。在这个示例中，除了一个组之外，每个组最终都只有一个实体，而这个组就是 Nationality 为 Russian 且 LastName 为 Ivanov 的组。其工作原理本质上是：对于每个项，它都会构建一个匿名类型的实例，并检查该键实例是否与现有组的键相等。

如果相等，该项就归入该组。如果不相等，则使用该匿名类型实例作为键创建一个新组。

分组本身确实很有用。但是，如果你想在查询中对每个组进行进一步操作，从而将生成的分区视为一个中间步骤，那该怎么办呢？这时就要用到 `into` 关键字了，下一节将对此进行描述。

**into 子句与延续**

`into` 关键字与 `let` 关键字类似，它定义了一个在查询作用域内局部的标识符。使用 `into` 子句，你可以告诉查询，你想将分组或联接操作的结果分配给一个标识符，该标识符可以在查询的后续部分中使用。在查询术语中，这被称为*延续*，因为 `group` 子句并不是查询中的最终投影器。然而，`into` 子句的作用类似于生成器，就像 `from` 子句那样，并且由 `into` 子句引入的标识符类似于 `from` 子句中的范围变量。让我们看一些示例：

using System;

using System.Linq;

public class GroupExample

{

static void Main() {

int[] numbers = {

0, 1, 2, 3, 4, 5, 6, 7, 8, 9

};

// 将数字划分为奇数和偶数。

**var query = from x in numbers**

**group x by x % 2 into partition**

**where partition.Key == 0**

**select new {**

**Key = partition.Key,**

**Count = partition.Count(),**

**Group = partition**

**};**

foreach( var item in query ) {

Console.WriteLine( "mod2 == {0}", item.Key );

Console.WriteLine( "Count == {0}", item.Count );

foreach( var number in item.Group ) {

Console.Write( "{0}, ", number );

}

Console.WriteLine( "\n" );

}

}

}

在这个查询中，延续（即 `into` 子句之后的查询部分）通过使用 `where` 子句过滤出 Key 为 0 的组序列。这过滤掉了偶数组成的组。然后我将该组投影到一个匿名类型中，生成组中项的计数，以及 Key 属性和组中的项。因此，控制台输出只包含一个组。

但是，如果我想为分区中的每个组都添加一个计数呢？正如我之前所说，`into` 子句是一个生成器。所以，我可以通过将查询修改为以下内容来产生所需的结果：

var query = from x in numbers

group x by x % 2 into partition

select new {

Key = partition.Key,

Count = partition.Count(),

Group = partition

};

当使用此版本的查询执行时，该示例会产生以下期望的输出：

mod2 == 0

Count == 5

0, 2, 4, 6, 8,

mod2 == 1

Count == 5

1, 3, 5, 7, 9,

**惰性的优点**

当你构建一个 LINQ 查询表达式并将其赋值给一个查询变量时，该语句中执行的代码非常少。只有当你遍历该查询变量时，数据才变得可用，这会为结果集中的每个结果执行一次查询。因此，例如，如果结果集包含 100 个项，而你只遍历前十个，那么你就不需要为计算结果集中剩余的 90 个项付出代价。

■**注意** 你可以使用 `Take` 扩展方法来减少结果集中的项数；然而，它仍然会产生一个使用延迟执行的枚举器。类似有用的方法还有 `TakeWhile`、`Skip` 和 `SkipWhile`。

这种延迟执行方法的好处很多。首先，查询表达式中描述的操作可能非常昂贵。由于这些操作是由用户提供的，并且 LINQ 的设计者无法预测这些操作的复杂性，因此最好只在必要时才获取每个项。其次，数据可能位于地球另一端的数据库中。在这种情况下，你绝对希望延迟求值站在你这边。最后，范围变量实际上可能遍历一个无限序列。我将在下一节中展示一个示例。

**C# 迭代器促进惰性**

在内部，查询变量是使用 C# 迭代器通过 `yield` 关键字实现的。我在第 9 章中解释过，包含 `yield` 语句的代码实际上会编译成一个迭代器对象。因此，当你将 LINQ 表达式赋值给查询变量时，几乎唯一执行的代码就是迭代器对象的构造函数。迭代器可能依赖于其他嵌套对象，这些对象也会被初始化。一旦你开始使用 `foreach` 语句或 `IEnumerator` 接口遍历查询变量，你就会得到 LINQ 表达式的结果。

举个例子，让我们看看一个查询，它是对前面“LINQ 查询表达式”一节中的代码稍作修改得到的。为方便起见，相关代码如下：

var query = from employee in employees

where employee.Salary > 100000

select new { LastName = employee.LastName,

FirstName = employee.FirstName };

Console.WriteLine( "高薪员工:" );

foreach( var item in query ) {

Console.WriteLine( "{0}, {1}",

item.LastName,

item.FirstName );

请注意，唯一的区别是我从原始的 LINQ 表达式中移除了 `orderby` 子句；我将在下一节解释原因。请记住，这个查询被转换为对 `employees` 变量的一系列链式扩展方法调用。这些方法中的每一个都返回一个实现 `IEnumerable<T>` 的对象。实际上，这些对象是由 `yield` 语句创建的迭代器。

让我们考虑一下当你开始在 `foreach` 块中遍历结果时会发生什么。为了获取下一个结果，首先，`from` 子句从 `employees` 集合中获取下一个项，并使范围变量 `employee` 引用它。然后，在底层，`where` 子句将范围变量引用的下一个项传递给 `Where` 扩展方法。如果它被过滤器捕获，执行会回溯到 `from` 子句以获取集合中的下一个项。它会一直执行这个循环，直到 `employees` 完全为空，或者 `employees` 中的某个元素通过了 `where` 子句的谓词。然后，`select` 子句通过创建一个匿名类型并将其返回来将该项投影为我们想要的格式。一旦它从 `select` 子句返回该项，它的工作就完成了，直到查询变量游标被下一次迭代推进。

■**注意** LINQ 查询表达式可以重复使用。例如，假设你已经开始遍历查询表达式的结果。现在，想象一下范围变量只遍历了输入集合中的几个项，并且引用该集合的变量被更改为引用一个不同的集合。你可以继续遍历同一个查询，它会拾取新输入集合中的更改，而无需你重新定义查询。这怎么可能呢？提示：思考一下闭包和变量捕获，以及如果捕获的变量在闭包上下文之外被修改会发生什么。

**破坏惰性**



在上一节中，我从查询表达式中移除了 `orderby` 子句，你可能一直对此感到疑惑。这是因为某些查询操作会破坏延迟计算。毕竟，除非 `orderby` 查看了前面所有子句的结果，否则它如何能完成其工作呢？它当然不能，因此 `orderby` 会强制其之前的子句迭代完成。

■**注意** `orderby` 并不是唯一会破坏查询表达式延迟计算（或延迟执行）的子句。

`group . . . by` 和 `join` 也是如此。此外，任何时候你对查询变量调用生成单值（例如 `Count`）的扩展方法时，都会强制整个查询迭代完成。

前面“LINQ 查询表达式”一节中使用的原始查询表达式如下所示：

var query = from employee in employees

where employee.Salary > 100000

**orderby employee.LastName, employee.FirstName**

select new { LastName = employee.LastName,

FirstName = employee.FirstName };

Console.WriteLine( "高薪员工:" );

foreach( var item in query ) {

Console.WriteLine( "{0}, {1}",

item.LastName,

item.FirstName );

}

我已将 `orderby` 子句加粗以突出显示。当你请求结果集中的下一个项时，`from` 子句会将 `employees` 中的下一个项发送给 `where` 子句过滤器。如果它通过了过滤，就会被发送到 `orderby` 子句。然而，现在 `orderby` 子句需要查看通过过滤器的其余输入，因此它会强制执行回溯到 `from` 子句以获取下一个通过过滤器的项。它会在这个循环中持续进行，直到 `employees` 集合中不再有剩余项。然后，根据条件对项进行排序后，它会将排序集合中的第一个项传递给 `select` 投影器。当 `foreach` 请求结果集中的下一个项时，计算会从 `orderby` 子句开始，因为它已经缓存了之前所有子句的结果。它会从其内部缓存中取出下一个项，并将其传递给 `select` 投影器。这个过程会持续进行，直到查询变量的使用者遍历完所有结果，从而耗尽 `orderby` 形成的缓存。

现在，前面我提到了表达式中的范围变量在无限循环上迭代的情况。考虑以下示例：

using System;

using System.Linq;

using System.Collections.Generic;

public class InfiniteList

{

static IEnumerable<int> AllIntegers() {

int count = 0;

while( true ) {

yield return count++;

}

}

static void Main() {

**var query = from number in AllIntegers()**

**select number * 2 + 1;**

foreach( var item in query.Take(10) ) {

Console.WriteLine( item );

}

}

}

注意在加粗的查询表达式中，它调用了 `AllIntegers`，这只是一个从零开始迭代所有整数的迭代器。`select` 子句将这些整数投影为所有奇数。然后我使用 `Take` 和一个 `foreach` 循环来显示前十个奇数。请注意，如果我没有使用 `Take`，程序将永远运行下去，除非你使用 `/checked+` 编译器选项编译它以捕获溢出。

■**注意** 创建无限集合迭代器的方法（如前例中的 `AllIntegers` 方法）有时被称为流。`Queryable` 和 `Enumerable` 类也包含一些生成有限集合的有用方法。这些方法包括 `Empty`（返回一个空元素集）、`Range`（返回一个数字序列）以及 `Repeat`（给定要返回的对象和返回次数，生成一个重复的常量对象流）。我希望如果向 `Repeat` 传递一个负数作为次数，它能永远迭代下去。

考虑一下，如果我像下面这样稍微修改一下查询表达式会发生什么：

var query = from number in AllIntegers()

orderby number descending

select number * 2 + 1;

如果你试图对查询变量进行哪怕一次迭代以获取第一个结果，那么你最好准备好终止应用程序。这是因为 `orderby` 子句会强制其之前的子句迭代完成。在这种情况下，这永远不会发生。

即使你的范围变量不是在无限集合上迭代，`orderby` 子句之前的子句执行起来也可能非常昂贵。所以，这个故事给我们的启示是：在查询表达式中使用 `orderby`、`group . . . by` 和 `join` 时，要小心相关的性能开销。

**立即执行查询**

有时你需要立即执行整个查询。也许你想在本地内存中缓存查询结果，或者你需要最小化对 SQL 数据库的锁定时间。

你可以通过几种方式做到这一点。你可以在查询之后立即使用一个 `foreach` 循环来迭代查询变量，将每个结果塞入一个 `List<T>` 中。但这太命令式了！你难道不想更函数式一些吗？相反，你可以在查询变量上调用 `ToList` 扩展方法，它通过一个简单的方法调用就能完成同样的事情。与上一节中的 `orderby` 示例一样，在返回无限结果集的查询上调用 `ToList` 时要小心。

还有一个 `ToArray` 扩展方法用于将结果转换为数组。我将在后面的“替换 foreach 语句”一节中展示 `ToArray` 的一个有趣用法。

除了 `ToList`，还有其他一些扩展方法（称为聚合运算符）会强制立即执行整个查询。它们包括 `Count`、`Sum`、`Max`、`Min`、`Average`、`Last`、`Reverse` 以及任何其他必须执行整个查询才能产生结果的方法。

**再谈表达式树**

在第 15 章中，我描述了 lambda 表达式如何被转换为表达式树。我还简要提到了这对于 LINQ to SQL 非常有用。

当你使用 LINQ to SQL 时，那些归结为 lambda 表达式的 LINQ 子句的主体由表达式树表示。然后，这些表达式树被用于将整个表达式转换为针对服务器的 SQL 语句。当你像本章中一直做的那样执行 LINQ to Objects 时，lambda 表达式会被转换为委托，形式为 IL 代码。显然，这对于 LINQ to SQL 是不可接受的。你能想象将 IL 转换为 SQL 有多困难吗？

现在你已经知道，LINQ 子句归结为在 `System.Linq.Enumerable` 或 `System.Linq.Queryable` 中实现的扩展方法调用。但是，何时使用哪一组扩展方法呢？如果你查看 `Enumerable` 中方法的文档，你会发现谓词被转换为委托，因为这些方法都接受基于 `Func<>` 泛型委托类型的参数。然而，`Queryable` 中的扩展方法（与 `Enumerable` 中的方法同名）都将 lambda 表达式转换为表达式树，因为它们接受类型为 `Expression<T>` 的参数。显然，LINQ to SQL 使用的是 `Queryable` 中的扩展方法。

■**注意** 顺便提一下，当你使用 `Enumerable` 中的扩展方法时，你可以向它们传递 lambda 表达式或匿名函数，因为它们的参数列表接受委托。然而，`Queryable` 中的扩展方法只能接受 lambda 表达式，因为匿名函数无法转换为表达式树。

**函数式编程的技巧**



在接下来的章节中，我将探讨一些在 C# 3.0 新特性中普遍存在的函数式编程概念。您很快就会发现，有些问题通过巧妙使用由 lambda 表达式创建的委托来增加众所周知的额外间接层得以解决。我还将展示如何用更具函数式风格的编程方式，替换许多命令式编程风格的结构（如 `for` 循环和 `foreach` 循环）的用法。

**自定义标准查询运算符与惰性求值**

在本节中，我将重新审视第 14 章中介绍的一个示例，该示例展示了如何实现一个 Lisp 风格的前向链表，以及一些对该链表进行操作的扩展方法。

该链表的主要接口如下所示：

```csharp
public interface IList<T>
{
    T Head { get; }
    IList<T> Tail { get; }
}
```

第 14 章中展示了一个基于此类型的集合的可能实现；为了方便起见，我在此重复如下：

```csharp
public class MyList<T> : IList<T>
{
    public static IList<T> CreateList( IEnumerable<T> items ) {
        IEnumerator<T> iter = items.GetEnumerator();
        return CreateList( iter );
    }

    public static IList<T> CreateList( IEnumerator<T> iter ) {
        if( !iter.MoveNext() ) {
            return new MyList<T>( default(T), null );
        }
        return new MyList<T>( iter.Current, CreateList(iter) );
    }

    public MyList( T head, IList<T> tail ) {
        this.head = head;
        this.tail = tail;
    }

    public T Head {
        get {
            return head;
        }
    }

    public IList<T> Tail {
        get {
            return tail;
        }
    }

    private T head;
    private IList<T> tail;
}
```

8733c16CMP5.qrk 10/10/07 7:59 PM 第 487 页

第 16 章 ■ LINQ：语言集成查询

**487**

请注意，我提供了两个 `CreateList` 方法，以便可以使用 `IEnumerable` 或 `IEnumerator` 类型创建 `MyList` 的实例。现在，假设我们想要实现 `Where` 和 `Select` 标准查询运算符。基于 `MyList` 的这个实现，这些运算符可以实现如下：

```csharp
public static class MyListExtensions
{
    public static IEnumerable<T>
    GeneralIterator<T>( this IList<T> theList,
                        Func<IList<T>, bool> finalState,
                        Func<IList<T>, IList<T>> incrementer ) {
        while( !finalState(theList) ) {
            yield return theList.Head;
            theList = incrementer( theList );
        }
    }

    public static IList<T> Where<T>( this IList<T> theList, Func<T, bool> predicate ) {
        Func<IList<T>, IList<T>> whereFunc = null; whereFunc = list => {
            IList<T> result = new MyList<T>(default(T), null); if( list.Tail != null ) {
                if( predicate(list.Head) ) {
                    result = new MyList<T>( list.Head, whereFunc(list.Tail) );
                } else {
                    result = whereFunc( list.Tail );
                }
            }
            return result;
        };
        return whereFunc( theList );
    }

    public static IList<R> Select<T,R>( this IList<T> theList, Func<T,R> selector ) {
        Func<IList<T>, IList<R>> selectorFunc = null; selectorFunc = list => {
            IList<R> result = new MyList<R>(default(R), null); if( list.Tail != null ) {
                result = new MyList<R>( selector(list.Head),
                                        selectorFunc(list.Tail) );
            }
            return result;
        };
        return selectorFunc( theList );
    }
}
```

8733c16CMP5.qrk 10/10/07 7:59 PM 第 488 页

**488**

第 16 章 ■ LINQ：语言集成查询

`Where` 和 `Select` 这两个方法都使用了一个内嵌的 lambda 表达式，该表达式被转换为委托以完成工作。

■**注意** 第 14 章演示了类似的技术，但由于当时尚未引入 lambda 表达式，因此使用了匿名方法。当然，lambda 表达式极大地简化了语法。

在这两个方法中，内嵌的 lambda 表达式用于执行简单的递归计算以得出所需结果。递归的最终结果产生了我们想要从每个方法中得到的产物。

前面示例中的 `GeneralIterator` 方法用于创建一个迭代器，该迭代器在 `MyList` 对象实例上实现 `IEnumerable`。它实际上与第 14 章示例中展示的相同。

最后，您可以将所有这些组合起来，并执行以下代码来观察其实际效果：

```csharp
public class SqoExample
{
    static void Main() {
        var listInts = new List<int> { 5, 2, 9, 4, 3, 1 };
        var linkList =
            MyList<int>.CreateList( listInts );

        // 现在进行排序。
        var linkList2 = linkList.Where( x => x > 3 ).Select( x => x * 2 );
        var iterator2 = linkList2.GeneralIterator( list => list.Tail == null,
                                                   list => list.Tail );

        foreach( var item in iterator2 ) {
            Console.Write( "{0}, ", item );
        }
        Console.WriteLine();
    }
}
```

当然，您需要导入相应的命名空间才能使代码编译通过。这些命名空间是 `System`、`System.Linq` 和 `System.Collections.Generic`。如果您执行此代码，将看到以下结果：

```
10, 18, 8,
```

不过，这个示例中有一些非常重要的问题需要解决。首先，请注意，我的查询并非使用 LINQ 查询表达式编写的，尽管我确实使用了标准查询运算符 `Where` 和 `Select`。这是因为 `from` 子句要求给定的集合必须实现 `IEnumerable`。由于我们的 `IList` 接口没有实现 `IEnumerable`，因此无法使用 `foreach` 或 `from` 子句。我们可以使用 `GeneralIterator` 扩展方法在 `IList` 上获取一个 `IEnumerable` 接口，然后在 LINQ 查询表达式的 `from` 子句中使用它。在这种情况下，就无需实现自定义的 `Where` 和 `Select` 方法。但是，查询的结果将是 `IEnumerable` 形式，而不是 `IList` 形式，因此您必须将查询结果重新转换回 `IList`。尽管所有这些转换都是可行的，但为了示例起见，我们假设要求标准查询运算符必须接受 `IList` 类型并返回 `IList` 类型。在这样的要求下，无法使用 LINQ 查询表达式，我们必须直接调用标准查询运算符。

8733c16CMP5.qrk 10/10/07 7:59 PM 第 489 页

第 16 章 ■ LINQ：语言集成查询

**489**

■**注意** 您可以看到 LINQ 分层设计和实现的力量。即使您的自定义集合类型没有实现 `IEnumerable`，您仍然可以使用自定义标准查询运算符执行操作，尽管您无法使用 LINQ 查询表达式。

到目前为止，`MyList` 的实现以及 `MyListExtensions` 类中的扩展方法存在一个主要问题。它们效率极其低下！LINQ 实现中普遍采用的函数式编程技术之一是惰性求值。在题为“懒惰的美德”一节中，我展示了当您创建 LINQ 查询表达式时，此时执行的代码非常少，并且仅在您迭代查询结果时才按需执行操作。到目前为止，为 `IList` 展示的 `Where` 和 `Select` 实现并未遵循这种方法。例如，当您调用 `Where` 时，整个输入列表会在任何结果返回给调用者之前被处理完毕。这很糟糕，因为如果输入的 `IList` 是一个无限列表呢？对 `Where` 的调用将永远不会返回。

■**注意** 在开发标准查询运算符或任何其他需要惰性求值的方法的实现时，我喜欢使用无限列表作为输入，作为检验我的惰性求值代码是否按预期工作的试金石。当然，正如“破坏惰性”一节所示，有些操作无法使用惰性求值来编码。



让我们将注意力转向使用惰性求值重新实现上一示例中的自定义标准查询运算符。首先考虑 Where 操作。我们如何重新实现它以使用惰性求值？它接受一个 IList 并返回一个新的 IList，那么 Where 怎么可能一次只返回一个项呢？解决方案实际上在于 MyList 类的实现。让我们暂时考虑典型的 IEnumerator 实现。它有一个内部游标，指向 IEnumerable.Current 属性返回的项，并且有一个 MoveNext 方法来移动到下一个项。IEnumerable.MoveNext 方法是仅在需要时检索每个值的关键。当你调用 MoveNext 时，你是在调用操作以生成下一个结果，但仅在需要时进行，从而使用了惰性求值。

我曾提到过 Andrew Koenig 的“软件工程基本定理”，即所有问题都可以通过引入一个额外的间接层来解决。⁴ 虽然它并非真正的定理，但它是正确的且非常有用。在 C 语言中，这种间接形式通常是指针。在 C++ 和其他面向对象语言中，这种额外的间接层通常是一个类，有时称为包装类。在函数式编程中，这种额外的间接层通常是一个委托形式的函数。

那么，我们如何通过添加这个众所周知的额外间接层来解决 MyList 中的这个问题呢？实际上从根本上来说非常简单。在请求 IList.Tail 之前，不要计算它。考虑 MyList 实现中的更改，如下所示：

```csharp
public class MyList<T> : IList<T>
{
    public static IList<T> CreateList( IEnumerable<T> items ) {
        IEnumerator<T> iter = items.GetEnumerator();
        return CreateList( iter );
    }

    public static IList<T> CreateList( IEnumerator<T> iter ) {
        Func<IList<T>> tailGenerator = null;
        tailGenerator = () => {
            if( !iter.MoveNext() ) {
                return new MyList<T>( default(T), null );
            }
            return new MyList<T>( iter.Current, tailGenerator );
        };
        return tailGenerator();
    }

    public MyList( T head, Func<IList<T>> tailGenerator ) {
        this.head = head;
        this.tailGenerator = tailGenerator;
    }

    public T Head {
        get {
            return head;
        }
    }

    public IList<T> Tail {
        get {
            if( tailGenerator == null ) {
                return null;
            } else if( tail == null ) {
                tail = tailGenerator();
            }
            return tail;
        }
    }

    private T head;
    private Func<IList<T>> tailGenerator;
    private IList<T> tail = null;
}
```

我已将代码中值得关注的部分加粗。注意，构造函数仍然接受分配给 head 的项，但第二个参数不再接受 IList tail，而是接受一个知道如何计算 tail 的委托。这就是我们的额外间接层！

另外，注意 Tail 属性的 get 访问器如何在需要时按需使用该委托来计算 tail。最后，从 IEnumerator 构建 IList 的静态方法 CreateList 必须传入一个委托，该委托仅从 IEnumerator 中获取下一个项。

因此，即使你使用 IEnumerable 初始化 MyList，IEnumerable 类型也不会像第 14 章的示例那样在创建时被完全消耗。这绝对是一个优点，因为即使传入的 IEnumerable 可以引用一个无限的对象流。

现在，让我们将注意力转向标准查询运算符所需的修改，以便它们能够在这个新的 MyList 实现上工作。考虑如下所示的修改：

```csharp
public static class MyListExtensions
{
    public static IEnumerable<T>
```

⁴ 我第一次遇到 Koenig 所谓的软件工程基本定理，是在他与 Barbary Moo 合著的优秀著作《Ruminations on C++》（马萨诸塞州波士顿：Addison-Wesley Professional，1996 年）中。

8733c16CMP5.qrk 10/10/07 7:59 PM 第 490 页

**490**

第 16 章 ■ LINQ：语言集成查询



`GeneralIterator<T>( this IList<T> theList,`

`Func<IList<T>,bool> finalState,`

`Func<IList<T>,IList<T>> incrementer ) {`

`while( !finalState(theList) ) {`

`yield return theList.Head;`

`theList = incrementer( theList );`

`}`

`}`

`public static IList<T> Where<T>( this IList<T> theList, Func<T, bool> predicate ) {`

**`Func<IList<T>> whereTailFunc = null;`**

**`whereTailFunc = () => {`**

**`IList<T> result = null;`**

**`if( theList.Tail == null ) {`**

**`result = new MyList<T>( default(T), null );`**

**`}`**

**`if( predicate(theList.Head) ) {`**

**`result = new MyList<T>( theList.Head,`**

**`whereTailFunc );`**

**`}`**

**`theList = theList.Tail;`**

**`if( result == null ) {`**

**`result = whereTailFunc();`**

**`}`**

**`return result;`**

**`};`**

`return whereTailFunc();`

`}`

`public static IList<R> Select<T,R>( this IList<T> theList, Func<T,R> selector ) {`

**`Func<IList<R>> selectorTailFunc = null;`**

**`selectorTailFunc = () => {`**

**`IList<R> result = null;`**

**`if( theList.Tail == null ) {`**

**`result = new MyList<R>( default(R), null );`**

**`} else {`**

**`result = new MyList<R>( selector(theList.Head),`**

**`selectorTailFunc );`**

**`}`**

**`theList = theList.Tail;`**

**`return result;`**

**`};`**

`return selectorTailFunc();`

`}`

`}`

现在，`Where` 和 `Select` 的实现构建了一个委托，该委托知道如何计算结果集中的下一个项，并将该委托传递给它们返回的 `MyList` 新实例。

因此，我们实现了惰性求值。请注意，每个方法中的每个 lambda 表达式都形成了一个闭包，该闭包使用传入的信息来构成递归代码，从而生成列表中的下一个元素。现在，让我们通过引入一个无限链表的值来测试惰性求值。

在你能用无限列表证明惰性求值之前，你需要要么使用 `for` 循环遍历结果（因为 `foreach` 循环会试图迭代到不存在的末尾），要么不采用 `for` 循环，而是实现标准查询运算符 `Take`，它从列表中返回指定数量的元素。以下是使用我们新的惰性 `MyList` 实现 `Take` 的一种可能实现。

`public static class MyListExtensions`

`{`

`public static IList<T> Take<T>( this IList<T> theList, int count ) {`

`Func<IList<T>> takeTailFunc = null;`

`takeTailFunc = () => {`

`IList<T> result = null;`

`if( theList.Tail == null || count-- == 0 ) {`

`result = new MyList<T>( default(T), null );`

`} else {`

`result = new MyList<T>( theList.Head,`

`takeTailFunc );`

`}`

`theList = theList.Tail;`

`return result;`

`};`

`return takeTailFunc();`

`}`

`}`

这个 `Take` 的实现与 `Select` 非常相似，不同之处在于赋值给 `takeTailFunc` 的 lambda 表达式形成的闭包还捕获了 `count` 参数。

■**注意** 使用 `Take` 是一种更函数式的编程方法，而不是使用 `for` 循环来遍历集合中的前几个项。

有了 `Take` 方法，我们可以通过以下代码证明惰性求值是有效的：

`public class SqoExample`

`{`

**`static IList<T> CreateInfiniteList<T>( T item ) {`**

**`Func<IList<T>> tailGenerator = null;`**

**`tailGenerator = () => {`**

**`return new MyList<T>( item, tailGenerator );`**

**`};`**

**`return tailGenerator();`**

**`}`**

**`static void Main() {`**

`var infiniteList = CreateInfiniteList<int>( 21 );`

**`var linkList = infiniteList.Where( x => x > 3 )`**

**`.Select( x => x * 2 )`**

**`.Take( 10 );`**

`var iterator = linkList.GeneralIterator(`

`list => list.Tail == null,`

`list => list.Tail );`

`foreach( var item in iterator ) {`

`Console.Write( "{0}, ", item );`

`}`

`Console.WriteLine();`

`}`

`}`

`Main` 方法使用 `CreateInfiniteList` 方法创建一个无限的 `IList` 流，该流返回常量 21。在创建 `infiniteList` 之后，是对我们自定义标准查询运算符的链式调用。请注意，链中的最后一个方法是 `Take` 方法，我只请求结果集中的前 10 项。如果没有这个调用，后面的 `foreach` 循环将无限循环下去。由于 `Main` 方法实际上运行到了结束，这证明了编码到新 `MyList` 以及 `Where`、`Select` 和 `Take` 新实现中的惰性求值按预期工作。如果其中任何一个被破坏，执行将陷入无限循环。

**替换 foreach 语句**

与 C# 3.0 的大多数新特性一样，LINQ 为语言注入了函数式编程的味道，如果使用得当，会在味蕾上留下甜美的余味。由于多年来函数式编程被认为在内存和 CPU 资源消耗方面效率较低，因此不恰当地使用 LINQ 实际上可能导致效率低下。与软件开发中的几乎所有事情一样，适度往往是成功的关键。通过足够的使用和足够的函数式编程示例，你可能会惊讶地发现，使用 LINQ 和函数式编程实践，而不是 C#、C++ 和 Java 等 C 风格语言典型的命令式编程风格，可以以不同且有时更清晰的方式解决多少问题。

在本书的许多示例中，我将项目列表发送到控制台以说明示例的结果。当结果集是一个集合时，我通常会在 `foreach` 语句中使用 `Console.WriteLine` 方法调用来迭代结果。现在，我想向你展示如何使用 LINQ 以不同的方式完成此操作，如下例所示：

`using System;`

`using System.Linq;`

`using System.Collections.Generic;`

`public static class Extensions`

`{`

`public static string Join( this string str,`

`IEnumerable<string> list ) {`

`return string.Join( str, list.ToArray() );`

`}`

`}`

`public class Test`

`{`

`static void Main() {`

`var numbers = new int[] { 5, 8, 3, 4 };`

**`Console.WriteLine(`**

**`string.Join(", ",`**

**`(from x in numbers`**

**`orderby x`**

**`select` x.ToString()).ToArray()) );**

`}`

`}`

我已经将代码中感兴趣的部分加粗了。在一个语句中，我将 `numbers` 集合中的所有项发送到控制台，用逗号分隔并按升序排序。是不是很酷？它的工作方式是，我的查询表达式被立即求值，因为我调用了它的 `ToArray` 扩展方法，将查询结果转换为数组。这就是典型的 `foreach` 子句消失的地方。静态方法 `String.Join` 不应与 LINQ `join` 子句或使用 `System.Linq` 命名空间时获得的 `Join` 扩展方法混淆。它的作用是将第一个字符串（在本例中为逗号）插入到给定字符串数组中的每个字符串之间，在此过程中构建一个大字符串。然后我简单地将 `String.Join` 的结果传递给 `Console.WriteLine`。

■**注意** 在我看来，LINQ 之于 C#，就如同标准模板库（STL）之于 C++。当 STL 在 20 世纪 90 年代初首次出现时，它确实震撼了 C++ 程序员，促使他们更多地以函数式方式思考。这无疑是一股清新的空气。LINQ 对 C# 也有同样的效果，我相信随着时间的推移，你会看到越来越多使用 LINQ 巧妙运用函数式编程技术的例子。例如，如果一个 C++ 程序员有效地使用了 STL，那么几乎不需要编写 `for` 循环，因为 STL 提供了算法，用户可以将一个函数连同要操作的集合一起传递给算法，然后算法会对集合中的每个项调用该函数。



有人可能会好奇为什么这种技术如此有效。原因之一在于，`for` 循环是容易无意中引入“差一错误”的常见地方。当然，C# 的 `foreach` 关键字也有助于缓解这个问题。

经过充分思考，你或许可以用 LINQ 查询表达式替换程序中几乎所有的 `foreach` 块。

**总结**

LINQ 显然是 C# 3.0 大部分新特性的集大成者。或者换种说法，C# 3.0 的大部分新特性都源于 LINQ。在本章中，我展示了 LINQ 查询的基本语法，包括 LINQ 查询表达式最终如何编译成一系列被称为标准查询运算符的扩展方法。接着，我描述了为 LINQ 表达式引入的所有新 C# 关键字。虽然你不必使用 LINQ 查询表达式，可以选择直接调用扩展方法，但这确实能让代码更易读。不过，我也说明了当你在未实现 `IEnumerable` 的集合类型上实现标准查询运算符时，可能无法使用 LINQ 查询表达式。

随后，我探讨了惰性求值（或称延迟执行）的实用性，该特性在库提供的针对 `IEnumerable` 和 `IQueryable` 类型的 LINQ 标准运算符中被广泛使用。最后，在本章结尾，我探讨了如何在定义自己的标准查询运算符自定义实现时应用惰性求值的概念。

LINQ 是一个如此庞大的主题，我无法在一章中涵盖所有细微之处。例如，你会注意到我只介绍了 LINQ to Objects，而没有涉及 LINQ to SQL、XML 或 DataSet。有整本书专门介绍 LINQ。我强烈建议你经常查阅 MSDN 上关于 LINQ 的文档。此外，你也可以参考由 Fabio Claudio Ferracchiati 所著的 *LINQ for Visual C# 2005*，或由 Joseph C. Rattz, Jr. 所著的 *Pro LINQ: Language Integrated Query in C# 2008*，这两本书均由 Apress 出版。

8733cApp3.qrk 10/16/07 2:14 PM Page 495

**0**

附 录

参考文献

**以**下出版物列表作为参考文献和/或推荐阅读：Abrams, Brad. *.NET Framework Standard Library Annotated Reference, Volumes 1 and 2*. Boston, MA: Addison-Wesley Professional, 2004, 2005.

Alexandrescu, Andrei. *Modern C++ Design: Generic Programming and Design Patterns Applied*.

Boston, MA: Addison-Wesley Professional, 2001.

Archer, Tom, and Andrew Whitechapel. *Inside C#, Second Edition.* Redmond, WA: Microsoft Press, 2002.

Box, Don. *Essential COM*. Boston, MA: Addison-Wesley Professional, 1997.

Box, Don, with Chris Sells. *Essential .NET, Volume 1: The Common Language Runtime*. Boston, MA: Addison-Wesley Professional, 2003.

Box, Don with Anders Hejlsberg. “The LINQ Project.” http://msdn2.microsoft.com/en-us/library/

aa479865.aspx, September 2005.

Brown, Keith. *The .NET Developer’s Guide to Windows Security*. Boston, MA: Addison-Wesley Professional, 2004.

Coplien, James O. *Advanced C++ Programming Styles and Idioms*. Boston, MA: Addison-Wesley Professional, 1991.

Cwalina, Krzysztof, and Brad Abrams. *Framework Design Guidelines: Conventions, Idioms, and* *Patterns for Reusable .NET Libraries*. Boston, MA: Addison-Wesley Professional, 2005.

Ecma International. *Standard ECMA-334: C# Language Specification, Third Edition*. June 2005.

Ecma International. *Standard ECMA-335: Common Language Infrastructure (CLI), Third Edition*.

June 2005.

Ecma International. *Standard ECMA-372: C++/CLI Language Specification*. December 2005.

Gamma, Erich, Richard Helm, Ralph Johnson, and John Vlissides. *Design Patterns: Elements of* *Reusable Object-Oriented Software*. Boston, MA: Addison-Wesley Professional, 1995.

Hejlsberg, Anders, Scott Wiltamuth, and Peter Golde. *The C# Programming Language*. Boston, MA: Addison-Wesley Professional, 2003.

Horton, Anson. “The Evolution of LINQ and It’s Impact On the Design of C#,” *MSDN Magazine*, June 2007.



Kaplan, Michael, 和 Cathy Wissink. “定制文化：利用 .NET Framework 2.0 新特性扩展代码的全球影响力,” *MSDN 杂志*, 2005 年 10 月.

LaMacchia, Brian A., Sebastian Lange, Matthew Lyons, Rudi Martin, 和 Kevin T. Price. *.NET*

*Framework 安全性*. Upper Saddle River, NJ: Pearson Education, 2002.

**495**

8733cApp3.qrk 10/16/07 2:14 PM 页码 496

**496**

附 录 ■ 参 考 文 献

Meyers, Scott. *Effective C++, 第二版：改善程序与设计的 50 个具体方法*.

Boston, MA: Addison-Wesley Professional, 1997.

Meyers, Scott. *More Effective C++：改善程序与设计的 35 个新方法*. Boston, MA: Addison-Wesley Professional, 1995.

Microsoft Corporation. “C# 语言规范 3.0 版.” 2007 年 9 月.

Miller, Jim, 和 Susann Ragsdale. *通用语言基础架构注释标准*. Boston, MA: Addison-Wesley Professional, 2003.

Nathan, Adam. *.NET 与 COM：完全互操作指南*. Indianapolis, IN: Sams, 2002.

Richter, Jeffrey. *应用 Microsoft .NET Framework 编程.* Redmond, WA: Microsoft Press, 2002.

Robbins, John. “.NET Framework 2.0 中的未处理异常与跟踪,” *MSDN 杂志*, 2005 年 7 月.

Russinovich, Mark E., 和 David A. Solomon. *Microsoft Windows 内部原理, 第四版：Microsoft* *Windows Server 2003, Windows XP, 和 Windows 2000*. Redmond, WA: Microsoft Press, 2004.

Schmidt, Douglas C. “监视器对象：一种用于并发编程的对象行为模式,”

计算机科学与工程系, 华盛顿大学, 圣路易斯, MO, 2005 年 4 月.

Stroustrup, Bjarne. *C++ 的设计与演化*. Boston, MA: Addison-Wesley Professional, 1994.

Sutter, Herb. *Exceptional C++：47 个工程谜题、编程问题与异常安全* *解决方案*. Boston, MA: Addison-Wesley Professional, 1999.

Sutter, Herb. *Exception C++ 风格：40 个新工程谜题、编程问题与解决方案*.

Boston, MA: Addison-Wesley Professional, 2004.

Sutter, Herb. *More Exceptional C++：40 个新工程谜题、编程问题与* *解决方案*. Boston, MA: Addison-Wesley Professional, 2001.

Toub, Stephen. “高可用性：利用 .NET Framework 的可靠性特性保持代码运行,” *MSDN 杂志*, 2005 年 10 月.

Troelsen, Andrew. *Pro C# 2005 与 .NET 2.0 平台*. Berkeley, CA: Apress, 2005.

Vermeulen, Allan. “一种异步设计模式,” *Dr. Dobb’s 杂志*, 1996 年 6 月.

**博客**

http://blogs.msdn.com/brada/

http://blogs.msdn.com/cbrumme/

http://blogs.msdn.com/kcwalina/

http://blogs.msdn.com/maoni/

http://blogs.msdn.com/ricom/

http://pluralsight.com/blogs/dbox/

http://pluralsight.com/blogs/hsutter/

http://www.sellsbrothers.com/news/

http://blogs.msdn.com/wesdyer/

http://blogs.msdn.com/charlie/default.aspx

8733IndCMP3.qrk 10/17/07 9:52 AM 页码 497

索引

**符号**

用法, 267–268

@ 字符，位于逐字字符串之前, 196

virtual, 115–118

{ } (花括号), 268, 284

匿名递归, 462–463

+ (加法) 运算符, 151, 209

匿名类型, 6, 81–82, 84, 475–476, 480

++ (后缀) 运算符, 151

AOP (面向切面编程), 23

+= 运算符, 264

AOSD (面向切面软件开发),

-= 运算符, 264

— (前缀) 运算符, 151

ApartmentState 属性, 330

; (分号), 19

AppDomain.UnhandledException, 164

?: (三元) 运算符, 153, 158

AppDomain.UnloadException, 165

Append 方法, 210

■**A**

AppendFormat 方法, 204, 210

Abort 方法, 322–324

ApplicationException, 186

AbortRequested 状态, 线程, 322

应用程序

Abrahams, David, 429

托管, 1, 10

Abrams, Brad, 27, 64, 75, 247

本机, 2

抽象类, 65

ApplyRaiseOf 方法, 261

抽象工厂模式, 451

ArgumentException, 232

abstract 关键字, 65, 115

ArgumentOutOfRangeException, 164, 166, 171,

抽象方法, 115

175, 210

访问修饰符, 41, 55, 56, 125

Array 类, 280

可访问性, 41, 55, 56, 57, 125

数组协变规则, 与

访问器属性, 47–48

构造泛型类型比较, 224, 280

AcquireReaderLock 方法, 346



Array.GetLength 方法，228, 229

AcquireWriterLock 方法，346

Array.Length 属性，228

活动模板库 (ATL)，296

ArrayList，281

Add 方法，273, 287, 289, 304

Array.Rank 属性，229

Adder 属性，270

数组

加法 (+) 运算符，151, 209

协变与，224, 280

聚合运算符，485

创建，221

A.InitZ 方法，42

声明，221

Alexandrescu, Andrei，296

隐式类型，222–224

已分配资源，使用，186–190

交错数组，229–231

AllocateDataSlot 方法，328

多维数组，228–231

AllocateNamedDataSlot 方法，328

秩，225, 229

匿名方法

矩形数组，228

优势，270

可排序性，225

捕获的变量，270–272

向量，226

声明，3

*《计算机程序设计艺术 第 3 卷：排序与查找（第二版）》*

委托，266–271, 272–274, 276

（高德纳），390

描述，5, 45

函数成员，比较，56

as 运算符，29–30

泛型，286

面向切面编程 (AOP)，23

隐藏，126, 134, 137

面向切面软件开发 (AOSD)，

Lambda 表达式，444, 447, 449

匹配规则，135–139

程序集，11–14

命名约定，124

异步代码，320, 354–361

重写，115

“一种异步设计模式”

参数，268

(Vermeulen)，320

作用域，268, 270

异步方法调用，320

**497**

8733IndCMP3.qrk 10/17/07 9:52 AM 第 498 页

**498**

■索引

ATL（活动模板库），296

与 C# 比较，1, 24, 150, 364, 429

特性，41

跨语言兼容性，14

增强接口，141

默认可访问性，56

自动实现的属性，6, 47–51, 85

设计资源，296

AutoResetEvent，350

RAII，109

Average 方法，485

模板，31, 280–281, 296, 429

virtual 关键字，116

■**B**

虚拟方法，103, 115, 366, 367

后台线程，326

*C++ 模板元编程：来自 Boost 及其它库的概念、工具与技术*

向后兼容性，语言问题，26–27

(Abrahams & Gurtovoy)，429

基类，40, 364, 365–368

回调，253–262, 357

base 关键字，45, 62–64, 101

CallDelegates 方法，290

beforefieldinit 特性，99

BeginInvoke 方法，354–357

BeginMethod/EndMethod 异步编程模式，320

规范形式

双向迭代器，247–251

引用类型，363–405

BidirectionalIterator 类，249

值类型，405–413

捕获的变量，5, 270–272, 436, 456–460

CAS（代码访问安全），246

二元运算符，45, 62–64, 101, 150, 153

case 关键字，35

BinarySearch 方法，225

catch 块，164

Bind2nd 类，273

CER（约束执行区域），179

Binder 属性，273

链式委托，256–259

bool 类型，20

ChangeType 方法，397

布尔运算符，158–160

char 类型，20

Boost 库，272

/checked+ 编译器选项，156

BoundDelegate，276

循环迭代器，250–251

Box, Don，9, 13, 115

CirculatorIterator&< T&> 方法，251

装箱/拆箱

class 关键字，21, 39, 41, 71

转换，28

类

效率，93, 238

抽象类，65

显式接口实现与，141

基类，40, 364, 365–368

Monitor 类与，341

约束，300–301

拆箱，87–93

契约实现与，142

值类型接口实现与，

定义，39, 41–75

134, 411

派生类，40

break 语句，36

泛型类，283–285

Bridge 模式，262

嵌套类，65–68

Brown, Keith，9

new 关键字，96

内置类型，19

非嵌套类，66

byte 类型，20, 22

分部类，70

密封类，64, 364–365, 423

■**C**

Clear 方法，232

C#

Clone 方法，41, 188, 195, 368, 372, 373

匿名方法，266–276

Close 方法，129

与 C++ 比较，1, 24, 150, 364, 429

封闭类型，282

跨语言兼容性，14

闭包，5

函数式编程特性，432, 434

闭包，436, 448, 456–460

泛型，3, 16, 279

CLR（公共语言运行时），1, 9–15, 55

历史，467

CLS（公共语言规范），11, 20

迭代器，237, 242–247, 288

代码，托管代码，1

Lambda 表达式，446–447

代码访问安全 (CAS)，246

相关资源，9

代码分析，Visual Studio，27

static 修饰符，72

编码实践，163, 422–425

语法，17–37

Collection 接口，234, 236, 285

2.0 版新特性，5, 70

集合。另见 ICollection 接口

3.0 版新特性，6, 443

HashSet，235

yield 关键字，237, 243

初始化器，6, 251–252

C++

性能，238



COM 建模，145

同步，226

类型，31，231–238，302，486–490，492–493

8733IndCMP3.qrk 10/17/07 9:52 AM 第 499 页

■索引

**499**

COM，123，145，330

Copy 方法，195，371

Combine 方法，256，258，265

CopyTo 方法，232

*通用语言基础结构*

CORBA 开发，123

*注释标准*（Miller &

Count 方法，485

Ragsdale），15

协变，数组，224，280

公共语言运行时 (CLR)，1，9–15，55

Create 方法，207

公共语言规范 (CLS)，11，20

CreateClosedType<T> 方法，315

通用类型系统 (CTS)，20

CreateDelegate 方法，260，271，274

Comparable<T>，153

CreateEnumerator 方法，250

CompareExchange 方法，334，336

CreateEvent 函数 (Win32)，184

比较器，泛型，303

CreateFile 函数 (Win32)，184

Comparer<T>，312

CreateInstance 方法，315

CompareTo 方法，139，391–393，412

CreateReverseIterator&< T&> 方法，248

比较运算符，153–154

关键终结器，179，181–184

Compile 方法，452

CriticalFinalizerObject，181

编译器

横切关注点，23

命令行，4

跨语言兼容性，14

作为开发工具，471

CS1058 警告，167

扩展方法处理，418–419，

CTS（通用类型系统），20

421–422

区域性，12，199，200。*另请参阅* CultureInfo

迭代器处理，244

CultureAndRegionInfoBuilder 类，199

JIT，280

CultureInfo，198，199，206，207，395

LINQ，468

花括号 ({}), 268, 284

选项，156

Current 属性，240

编译器生成的类型名称，2，82

CurrentCulture 属性，394

CompilerServices 命名空间，179

CurrentThread 属性，318

CompletedSynchronously 属性，356

柯里化，460–462

ComplexNumber 类，392，403

创建自定义异常类，185

Console.WriteLine 方法，202，204

Cwalina, Krzysztof，27，64，75，247

const 关键字，403

约束执行区域 (CER)，179

■**D**

约束

数据字段。*请参阅* 字段

类，300–301

数据类型。*另请参阅* 规范形式；泛型

泛型，274，296–302，312

类型；引用类型；类型转换；

new，300

值类型

非类类型，301

匿名，6，81–82，84，475–476，480

主要，300

布尔，20

结构，300–301

内置，19

构造类型，224，280，282，295，297，314

字节，20，22

构造函数

字符，20

一般，8，40，44，76–78，95

集合，31，231–238，302，486–490，

实例，44，101–104

492–493

静态，8，9，44，98–101，171

可转换性，224，397

Consumer<T>，283

声明，3

Container 标识符，283

通用，471

Container<T>，283

非泛型，282

包含，118–122

可为空，293

延续 (LINQ)，480

数值，20，22，397

continue 语句，36

部分，5

契约，123，125，142–148，298

相关资源，247

控制流，35–36，173

安全性，281，399–403，411–413

conv IL 指令，397

“DBG” 格式字符串，201

转换，类型。*请参阅* 类型转换

decimal 类型，20

转换运算符，58，149，153–154，

Decrement 方法，332

156–158，398

深拷贝，对象和，368，373

Convert 类，135，397

默认变量初始化，25

ConvertAll<TOutput> 方法，291

Delegate 类，256，274

Converter<T, R> 委托，287，308

delegate 关键字，254

Converter<Tinput, TOutput> 委托，288

8733IndCMP3.qrk 10/17/07 9:52 AM 第 500 页

**500**

■索引

委托

EndInvoke 方法，354–357

匿名方法，266–271，272–274，276

EndProcessData 方法，320

用于回调，253–262

Enter 方法

链式，256–259

Monitor 类，339，342

创建/使用，254–262

SpinLock 类，336

事件，262–265

EnterUpgradeableReadLock 方法，348

与继承的比较，120

Enumerable 类，484

Lambda 表达式和，444–447，449–450

Enumerable.Where 方法，474

开放实例，259–262

枚举器（枚举）。*另请参阅* IEnumerable

从列表中移除，256

接口

未绑定，259–262，276

可访问性，56

用途，118–122，259，434–435，443

C# 语法，22

变量捕获，436

创建，239–242，250

派生类，40

缺点，221

设计模式

获取，239，241，243

抽象工厂，451

迭代器，247

BeginMethod/EndMethod 异步，

StringComparison，206

桥接，262

ThreadState，322

信封/信函惯用法，195

可释放，376

相等性，95，382–388

专家，172



相等运算符, 388

IOU, 320

Equals 方法, 382–388, 406–410

非虚接口, 365–368

错误处理, 173\. *另见* 异常处理

相关资源, 27, 64, 75, 123, 247, 296, 320,

转义序列, 196

*Essential .NET, Volume I: The Common*

单例模式, 74, 143, 285

*Language Runtime* (Box & Sells), 9, 13,

策略模式, 266, 276

模板方法模式, 366

event 关键字, 264

访问者模式, 437–440

EventHandler&< T&> 类, 264

*Design Patterns: Elements of Reusable Object-*

事件, 75, 262–265, 350, 351

*Oriented Software* (Gamma 等), 123,

示例. *另见* 示例代码

异常处理

析构, 确定性/非确定性,

清理, 163, 173

106, 186, 190, 376

自定义异常类, 185

析构函数, 75, 375\. *另见* 垃圾回收器

异常命名约定, 185

(GC)

异常安全代码, 173–184

开发指南, 422–425

重要性, 193

菱形层次结构, 126

机制, 164–172

字典, 234

.NET, 107

Dictionary<TKey, TValue> 类, 302

程序执行流程, 173

Direction 属性, 250

相关资源, 173

可释放对象, 107–111, 373, 375

责任方, 172–173

Disposable 模式, 376

回滚行为, 190–193

Dispose 方法, 107–109, 129, 187, 242,

未处理异常, 164

375–381

处理异常, 186–190

DLL, 11, 13

*Exceptional C++* 系列 (Sutter), 176

do 语句, 35

Exception.InnerException 属性, 169

DoSomeWork 方法, 277

异常安全代码, 163, 173–184

double 类型, 20

异常

DowngradeFromWriterLock 方法, 347

控制流, 173

Dyer, Wes, 437, 463

终结器, 170

在 finally 块中, 169

■**E**

内部异常, 169

效率, 93, 238, 281

命名约定, 185

Empty 方法, 484

重新抛出, 167

封装, 51–55, 120

线程, 348

编码, 字符串, 195, 208

抛出, 164–172

EncodingGetByteCount 方法, 209

转换, 168

8733IndCMP3.qrk 10/17/07 9:52 AM Page 501

■索引

**501**

未定义行为, 107

Finalize 方法, 95, 105, 375

未处理, 164

终结器

异常安全编码, 163

优点/缺点, 381

Exchange 方法, 334, 336

C# 语法, 80

.exe 文件, 11

关键终结器, 179, 181–184

Exit 方法, 339, 342

与析构函数比较, 375

Expert 模式, 172

Dispose 方法, 376–381

显式接口实现, 129, 139–141

抛出的异常, 170

显式类型转换, 27, 40

垃圾回收器, 105, 375

Expression 类, 451–452

IDisposable 接口, 376

表达式树

值类型, 406

构建过程, 450–451

finally 块, 19, 109, 165, 169

Lambda 表达式, 444, 449–450, 485

Finished 状态, 线程, 322

LINQ, 474

float 类型, 20

修改, 451–452

浮点值, 转换为字符串, 199

用途, 452

流程控制, 35–36, 173

表达式, 18, 101, 211–220, 292\. *另见*

for 语句, 35

Lambda 表达式

foreach 语句

扩展方法

数组, 迭代, 222, 230

优点, 429

数组, 多维, 228

Find it faster a

调用, 418, 422

枚举器, 239, 288

编译器处理, 418–419, 421–422

实现, 242

用于自定义迭代器, 430–432

LINQ, 484–485, 493–494

声明, 418

语法, 36

描述, 417

类型安全, 399–403

开发指南, 422–425

用途, 5

t http://superinde

示例, 417–418, 427–428

前台线程, 326

强制立即执行, 485

Format 方法, 202, 204

泛型, 424, 427–428, 439–440

格式说明符, 197–207, 395

使用指南, 422–425

格式字符串, 201–206

与继承比较, 423–424

前向迭代器, 247–251

限制, 417

*Foundations of LINQ in C#* (Rattz), 494

LINQ, 430, 466, 468, 469–470, 473, 485

*Framework Design Guidelines: Conventions,*

x.apr

列表操作, 435–436

*Idioms, and Patterns for Reusable .NET*

命名空间, 424–425

ess.com/

操作链, 429–430

*Libraries* (Cwalina & Abrams), 27, 64,

在 System.Ling.Queryable 类中, 430

from 子句 (LINQ), 470, 482–483

75, 247

this 关键字, 418

完全限定程序集, 12

ToArray, 494

FuncOPEN<>, 437, 444

ToList, 485

函数式编程. *另见* Lambda 表达式

用途, 6, 424–425

using 关键字, 418

优点, 429–430, 493

■**F**

C# 3.0 支持, 432, 434

Factor 类, 270

C++ 与 C# 对比, 429

族与程序集访问修饰符, 55



foreach 替换，493–494

Ferracchiati, Fabio Claudio，494

语言，465

斐波那契常数，459–460

链表示例，434–437，486–490，

字段修饰符，2, 4, 42, 43, 44

492–493

字段

列表操作，432

可访问性，42–44

函数式，描述，443

声明，41, 51–55

函数，成员与方法比较，56

定义，43–44

“软件工程基本定理”（Koenig），489

初始化，42–43, 44, 97

实例，42

FxCop，27, 75

公共，42

只读公共，48

■**G**

同步，244

GAC（全局程序集缓存），12

不可言说的名称，2, 82

Gamma, Erich，123, 366, 437

8733IndCMP3.qrk 10/17/07 9:52 AM 第 502 页

**502**

■索引

四人组，123, 366, 437

Helm, Richard，123, 366, 437

垃圾回收器（GC），2, 24, 40, 105, 364, 375

隐藏成员，2–6, 60–62, 68, 126–127, 134,

泛型类型，471

GenerateNumbers 方法，237

层次结构，菱形格，126

泛型匿名方法，286

泛型类，283–285

■**I**

泛型集合，31, 302

ICloneable 接口，40–41, 94–95, 195,

泛型比较器，303

368–373, 406

泛型约束，274, 296–302, 312

ICollection 接口，225, 231, 304

泛型委托，288–291, 301

ICollection&<T&> 接口，与 ICollection 比较，231

泛型扩展方法，424, 427–428,

ICollection.SyncRoot，226, 233, 242

439–440

IComparable 接口

泛型接口，285, 303

比较运算符，153

泛型方法，282, 286, 292, 301

描述，95

泛型结构体，283–285

泛型系统集合，302–303

泛型类型

数组协变规则比较，224, 280

引用类型和，391–393

C++ 模板比较，280–281

排序，225

约束，312

值类型，135, 139, 406, 411

转换，3–14, 291, 305

IComparer 接口，207, 302, 303

声明，279, 283

IConvertible 接口，135, 398, 406

默认值表达式，292

ICustomFormatter 接口，204–206

定义，282

标识相等性，382–385

效率，281

IDictionary 接口，234, 304

继承，295–296

IDisposable 接口

内存问题，280

具体类型，126

参数占位符，282

描述，107–109

问题/解决方案，305–315

确定性销毁，187, 190, 242, 376

类型安全，281

显式接口实现，129

get 访问器，48

终结器，376

Get 方法，多维数组，229

引用类型，373

GetEnumerator 方法，239, 241, 243

线程，333, 353

GetFormat 方法（IFormatProvider），204

值类型，406

GetHashCode 方法，318, 388–391

IDL（接口定义语言），14

GetLength 方法，228, 229

IEnumerable 接口，67, 222, 231, 304, 489

GetLowerBound 方法，229

IEnumerable&<T&> 接口，231,

GetMinThreads 方法，354

239–242

GetString 方法，209

IEnumerable<T> 接口，285, 288, 304

GetType 方法，14, 94, 315

IEnumerator 接口，67, 239–242, 304, 489

GetUpperBound 方法，229

IEquatable<T> 接口，303–304, 408

GetValue 方法，多维数组和，229

if 语句，19, 35

if-else 语句，35

全局程序集缓存（GAC），12

IFormatProvider 接口，198, 203–204, 394

全局命名空间，33

IFormattable 接口，135, 198, 202–204, 394,

全球化，197–207

Golde, Peter，465

IGrouping 接口，478

goto 语句，35–36

IL（中间语言），1, 10, 397

group 子句（LINQ），478–480, 483, 485

IL 汇编器（ILASM），2

分组，213–216

ILDASM（中间语言反汇编器），10, 74, 93

GroupJoin 扩展方法（LINQ），473

IList 接口，233, 281, 304

Gurtovoy, Aleksey，429

不可变引用类型，403

■**H**

ImmutableBool，245

Handle 属性，353

命令式编程语言，465

句柄/主体惯用法，195

隐式接口实现，128

哈希码，390

隐式类型转换，27, 40, 58

哈希表，388–391

隐式类型化，数组，222–224

HashSet 集合类，235

隐式类型化局部变量，6, 25–26, 450

Hejlsberg, Anders，304, 465

IMyDatabase 接口，126

8733IndCMP3.qrk 10/17/07 9:52 AM 第 503 页

■索引

**503**

Increment 方法，332

Intern 方法，197

Index 方法，225

内部池，196

索引器，69, 75

internal 访问修饰符，55

IndexOf 方法，211

internal 字段修饰符，42

IndexOutOfRangeException，222



内部虚方法，C++，367

间接引用，245–246，489–490，492–493

中断方法，322，325

继承

into 子句 (LINQ)，473，480–481

委托/组合比较，120

IntToLongConverter 方法，287，289

描述，40，57–64，115–122

InvalidCastException，281–282，398

封装，120

InvalidOperationException，225，232

扩展方法比较，423–424

不变性，225

泛型类型，295–296

InvariantCulture 属性，206–207

接口比较，119，126

InvariantCultureIgnoreCase 属性，207

初始化器表达式，101

Invoke 方法，254，354

初始化器

IOException，188

集合，6，251–252

IOU 模式，320

表达式，101

is 运算符，29

字段，42–43，44，97

IsBackground 属性，326，345，357

对象，6，50–51，84，85–87

IsCompleted 属性，356

投影，84

ISerializable 接口，126

更快查找

变量，默认，292

IShape 接口，298

内部异常，169

IsInvalid 属性，184

InnerException 属性，171

IsReadOnly 属性，232

Insert 方法，210

IsSynchronized 属性，225，232

实例构造函数，44，101–104

迭代器块，237，242–247

实例字段，42

迭代器

t http://superinde

实例方法，46

优势，221，242

int 类型，20，22，397

双向，247–251

Intellisense，422，467

C# 2.0 支持，5，237，242–247，288

接口描述语言 (IDL)，14

循环，250–251

interface 关键字，125

编译器行为，244

接口表，与 vtable 比较，137

创建，242–251

基于接口的编程，123

自定义，430–432，434，453–456

x.apr

接口。*另请参阅各个接口*

可枚举类型，生成，247

访问修饰符，56，125

扩展方法，430–432

ess.com/

增强型，141

前向，247–251

COM 和，145

间接引用，245–246

契约实现，144–148

无限集合上的，484

创建，125–128

查询变量，482–483

声明，124

反向，247–251

定义，125–128

描述，56

■**J**

显式实现，129，139–141

交错数组，229–231

泛型，285，303

JIT（即时）编译，1，10–11，280

实现，119，128–135，139–141

Johnson, Ralph，123，366，437

隐式实现，128

join 子句 (LINQ)，472–473，483，485

继承，119，126

Join 方法，319，322，494

命名，125，141，146

跳转语句，36

已发布，145

JIT（即时）编译，1，10–11，280

重新实现，132

相关资源，123，137

■**K**

Strategy 模式，276

内核模式，转换到，332

结构体，81

内核对象，名称，349

值类型实现，134，139–141，

KeyedCollection&< Tkey, TValue&>，235

410，411

KeyNotFoundException，234

virtual 关键字，133

关键字，26–27。*另请参阅各个单词*

Interlocked 类，178，331，332–337，350

Kiczales, Gregor，23

中间语言反汇编器

Knuth, Donald E.，390

(ILDASM)，10，74，93

Koenig, Andrew，489

中间语言 (IL)，1，10，397

8733IndCMP3.qrk 10/17/07 9:52 AM 第 504 页

**504**

■索引

■**L**

Lisp，432，452

LaMacchia, Brian A.，9，246

区域数据标记语言，199

lambda 表达式。*另请参阅*表达式树

强类型，17，399

优势，447–448，453

Last 方法，485

匿名方法，444，447，449

LastIndexOf 方法，211，225

好处，429

LastIndexOfAny 方法，211

C# 3.0 支持，446–447

LDML（区域数据标记语言），199

闭包，448

叶类，64，365

委托，444–447，449–450

Length 属性，228

描述，444，447

let 子句 (LINQ)，477–478

表达式树，444，449–450，485

库，4，6，64

创建自定义迭代器，453–456

LinkedList<T> 类，302

链表示例，487–488

LINQ。*请参阅*语言集成查询

在 LINQ 中，468

*LINQ for Visual C# 2005* (Ferracchiati)，494

列表迭代，435

Lisp 编程语言，432，452

操作方法，绕过定义，309

List<T> 类，286，302

语法，443–449

列表。*另请参阅* IList 接口

用途，6，428，443，453–463

二元运算符，153

LambdaExpression.Compile 方法，452

Collection&< T&> 接口和，234

语言集成查询 (LINQ)

委托，256，434–435

优势，465，493–494

扩展方法，435–436

匿名类型，475–476，480

lambda 表达式，435，487–488

好处，429

排序，302，303



编译器行为，468

一元运算符，153

延续，480

`ListSwap` 方法，177

描述，452, 465–466

本地程序集，13

执行，延迟，482–483, 489–490, 492

本地互斥对象，349

执行，立即，483–485

区域数据标记语言 (LDML)，199

表达式树，474

`lock` 关键字，226, 339

扩展方法，430, 466, 468, 469–470,

`lock` 语句，19, 233

473, 485

锁

历史，465

`Monitor`，226, 322, 331, 337–345, 348–350

可用的实现，465

互斥体，349–350

对 C# 的影响，465

对象，345–350

Lambda 表达式，468

读取器/写入器，345, 347–349

链表示例，434–437, 486–490,

`long` 类型，20, 22, 397

492–493

■

局部标识符，477–478

**M**

查询执行，468

`Main` 方法，3, 46, 287–288

查询表达式可重用性，483

`MakeGenericType` 方法，314

查询语法，466–468, 470–481, 482–483,

托管应用程序，1, 10

484–485

清单，11

相关资源，494

`ManualResetEvent`，350

结果显示示例，493–494

Mariani, Rico，238

`Skip` 方法，482

`Match` 方法，212–213, 219

`SkipWhile` 方法，482

`Max` 方法，485

SQL，466, 485

成员匹配规则，135–139

标准查询运算符，466, 469–470

成员

`Take` 扩展，482, 484, 492–493

可访问性，57

`TakeWhile` 方法，482

隐藏，2–6, 60–62, 68, 126–127, 134, 137

`ThenBy` 扩展方法，475

保留名称，74

用途，6, 452

虚拟，62

变量命名，25

`MemberwiseClone` 方法，94, 369–371

编程语言

记忆化，458–460

向后兼容性，26–27

元数据，3, 11, 13, 15

跨语言兼容性，14

方法表，相关资源，115

函数式编程，465

方法。*另请参阅* 匿名方法；

接口描述语言，14

扩展方法

中间语言，1, 10, 397

抽象，115

8733IndCMP3.qrk 10/17/07 9:52 AM Page 505

■索引

**505**

命名约定，124

本机应用程序，2

重载，114

本机代码，2

参数类型，111–114

嵌套类，65–68

分部，6, 71–72

.NET

密封，118

`catch` 子句，167

静态，48

异常处理，107

虚拟，103, 115–118, 264, 366, 367

线程，3, 17, 331

Microsoft 基础类 (MFC)，134

未处理异常，164

*Microsoft Windows Internals, Fourth Edition:*

*.NET and COM: The Complete Interoperability*

*Microsoft Windows Server 2003*

*Guide* (Nathan)，9

*Windows XP and Windows 2000*

*The .NET Developer’s Guide to Windows Security*

(Russinovich & Solomon)，349

(Brown)，9

Miller, Jim，15

*.NET Framework Security* (LaMacchia)，9, 246

`Min` 方法，485

`new` 关键字

镜像重载，151

约束，300

*Modern C++ Design: Generic Programming and*

成员隐藏，62, 68, 127, 134

*Design Patterns Applied*

方法重写，115

(Alexandrescu)，296

修饰符，125

`Monitor` 类，226, 322, 331, 337–345, 348–350

运算符，24, 288

`MoveNext` 方法，241, 244

用途，96

更快地查找

`MTAThreadAttribute` 特性，331

非确定性销毁，106

`MulticastDelegate` 类，254

`NonGeneric` 方法，282

多维数组，228–231

非泛型类型，282

`MultiplyBy2` 方法，268

非嵌套类，66

`MultiplyBy4` 方法，268

非虚拟接口 (NVI) 模式，365–368

多线程。*请参阅* 线程

`NotSupportedException`，237, 244

http://superinde

避免改变操作数，150

`null` 值，293

`Mutex` 类，331, 337

可为空类型，293

互斥对象，349–350

`Nullable<T>`，294

`MyClass`，283, 284

`NullReferenceException`，164, 172, 264

`MyCollection`，279, 287

NVI（非虚拟接口）模式，365–368

`MyContainer`，287, 293

`MyNestedClass<T>`，284

■**O**

x.apr

对象初始化器，6, 50–51, 84, 85–87

■**N**

`object` 关键字，94

ess.com/

名称冲突，75

`object` 类型，20

命名空间

`ObjectDisposedException`，374

可访问性，56

`Object.Equals` 方法，95, 382–388

C# 支持，4, 32–35

面向对象分析/设计 (OOA/D)，127

编码实践，424–425

面向对象方法论，23

声明，33

面向对象编程，描述，465

扩展方法，424–425

对象。*另请参阅* 析构函数

全局，33

C# 与 C++ 对比，24, 364

导入，418

副本，368–373

命名约定，32

创建，95–104, 364

避免副作用，424

销毁，7, 10, 104–107

使用，418

可释放的，107–111, 373, 375

`using` 关键字和，34

内核，349



命名约定

互斥体，349–350

区域性名称，199

术语，24

异常，185

Win32 同步，351

泛型类型参数占位符与

Object.ToString 方法，198, 201, 204

On<event> 方法，264

接口，125, 141

OOA/D（面向对象分析/设计），127

方法，124

开放实例委托，259–262

命名空间，32

开放类型。*参见* 泛型类型

Nathan, Adam，9

操作数，150

操作链，429–430

8733IndCMP3.qrk 10/17/07 9:52 AM 第 506 页

**506**

■索引

运算符重载

前缀运算符 (—)，151

加法，151

PrepareConstrainedRegions 方法，179

二元，153

主要约束，300

布尔，158–160

printf 方法，与 String.Format 比较，202

比较运算符，153–155

Priority 属性，320

转换运算符，156–158

private 访问修饰符，55

格式，149–150

私有程序集，12

可变，150

private 字段修饰符，42

参数顺序，151

私有虚方法，C++，366

不使用的原因，149

*Pro C# 2005 and the .NET 2.0 Platform, Third*

语义，149

*Ed.* (Troelsen)，9

一元，153

ProcessResults 类型，256

运算符

投影初始值设定项，84

应用于参数化类型，305–314

投影运算符，467

声明，C# 与 C++ 对比，150

相等运算符，388

优先级，18

属性，6, 47–51, 75, 85

优化，CLR，11

protected 访问修饰符，55

orderby 子句 (LINQ)，474–475, 482–483, 485

protected 字段修饰符，2, 4

Ordinal 属性，207

protected internal 访问修饰符，55

OrdinalIgnoreCase 属性，207

protected virtual 方法，264

out 关键字，113

public 访问修饰符，55

out 参数，78, 113–114

public 字段修饰符，42

OutOfMemoryException，96, 179, 181

发布/订阅，262

溢出错误，156

Pulse 方法，342, 345

重载方法，114

override 关键字，115

■**Q**

查询变量 (LINQ)，467, 482–483

■**P**

Queryable 类，474, 484

参数数组，114

Queue<T> 类，302

param 参数，114

Queue.Clear 方法，232

参数

QueueProcessor 类，320

匿名方法，268

QueueUserWorkItem 方法，353

二元运算符，150

绑定，272–276, 461

■**R**

泛型类型，282

R 标识符，284–285

运算符，用于，305–314

Ragsdale, Susann，15

顺序，151

RAII（资源获取即初始化），

out，78, 113–114

106, 187, 364

param，114

范围检查，222

ref，112, 114

Range 方法，484

this，96

范围变量 (LINQ)，467, 470–471, 482,

类型，方法，111–114

484–485

一元运算符，150

秩，数组，225, 229

params 关键字，114

RankException，225

分部类，5, 70

Rattz, Joseph C., Jr.，494

分部方法，6, 71–72

读取线程模式，348

部分命名程序集，12

ReaderWriterLock，345, 347–349

PassAsOutParam 方法，114

ReaderWriterLockSlim，348–349

PassByRef 方法，112

readonly 字段修饰符，43

PassByValue 方法，112

只读属性，48

模式，设计。*参见* 设计模式

readonly 公共字段，48

PE（可移植可执行）文件格式，2

矩形数组，228

性能，集合类型与，238

递归，匿名，462–463

P/Invoke，181–184

递归，线程，348

多态性，40, 58, 115

ref 参数，112

可移植可执行 (PE) 文件格式，2

ref 关键字，113

后缀运算符 (++)，151

ref 参数，112, 114

优先级，运算符，18

8733IndCMP3.qrk 10/17/07 9:52 AM 第 507 页

■索引

**507**

引用类型

sbyte 类型，20, 22

C# 支持，21, 24

密封类，64, 364–365, 423

规范形式，363–405

sealed 关键字，64, 118, 364

清单，363, 414

密封方法，118

CLR，40

可搜索性，225

描述，87

select 子句 (LINQ)，473, 475–476, 483–484

显式接口实现，139

Sells, Chris，9, 13, 115

标识相等性，382–385

SemaphoreFullExceptions，350

不可变，403

信号量，350

Object.Equals 方法，重写，385–388

分号 (;)，在单行表达式中，19

引用，3

Serializable 属性，41, 185

反射，14, 245–246

面向服务的架构 (SOA) 系统

Regex 类，211–220

设计，123

RegexOptions，219

set 访问器，48

RegionInfo 类型，199

Set 方法，多维数组，229

Register 方法，200

SetMinThreads 方法，354

正则表达式，211–220

集合，235



Release 方法, 350

SetValue 方法, 多维数组, 229

ReleaseHandle 方法, 184

浅拷贝, 对象与, 368, 373

ReleaseMutex 方法, 349

short 类型, 20, 22

更快地查找

ReleaseReaderLock 方法, 347

Shutdown 方法, 345

ReliabilityContractAttribute (ListSwap 方法),

单例模式, 74, 143, 285

Skip 方法 (LINQ), 482

Remove 方法, 256, 258, 265

SkipWhile 方法 (LINQ), 482

RemoveAll 方法, 256, 258

Sleep 方法, 322, 324, 332, 335

Repeat 方法, 484

SMP (对称多处理), 334

Replace 方法, 213, 216, 219

SOA (面向服务的架构) 系统

保留成员名称, 74

设计, 123

Reset 方法, 241, 244

Solomon, David A., 349

ResetAbort 方法, 322, 324

SomeFunction 方法, 46

资源获取即初始化 (RAII),

SomeMethod 方法, 116

106, 187, 364

SomeOperation 方法, 46

Resume 方法, 325, 332

可排序性, 225

重新抛出异常, 167

SortedDictionary 类, 235, 302

return 语句, 36

SortedList 类, 302, 303

反向迭代器, 247–251

排序, 475

Reverse 方法, 485

SortStrategy 委托, 277

RndThreadFunc 方法, 333, 337

特化, 58

回滚行为, 190–193

自旋锁, 334

粗暴线程中止, 322

SpinLock 类, 336

Running 状态, 线程, 322, 330

SpinLockManager 类, 336

RuntimeCompatibilityAttribute, 167

SQL, 466–467

RuntimeHelpers 类, 179

Stack<T> 类, 302

RuntimeWrappedException, 167

Stack.Clear 方法, 232

Russinovich, Mark E., 349

StackOverflowException, 179

标准模板库 (STL), 272, 429, 453,

■**S**

460, 494

安全代码, 25

Start 方法, 322

安全点, 325

StartsWith 方法, 211

SafeHandle 类, 106, 181–184, 353

语句, 19

SafeWaitHandle 类, 353

STAThreadAttribute 特性, 330

示例代码

静态类, 72

匿名类型, 81–82

静态构造函数, 8, 9, 44, 98–101, 171

复数, 3, 14, 305, 392

静态字段, 42

委托, 259, 434–435

静态方法, 45

事件, 262–265

StaticCompute 方法, 258

扩展方法, 417–418, 427–428

STL (标准模板库), 272, 429, 453,

Lambda 表达式, 487–488

460, 494

链表, 434–437, 486–490, 492–493

Stop 方法, 251

LINQ, 434–437, 486–490, 492–494

8733IndCMP3.qrk 10/17/07 9:52 AM Page 508

**508**

■索引

策略模式, 266, 276

System.Double 命名空间, 201

Strategy 属性, 268

System.Exception 异常, 166, 169, 185

无限集上的流。*参见* 迭代器

System.Globalization 命名空间, 199

StreamWriter, 336

System.Int32, 135

String 类, 197, 202, 204, 206, 371, 494

System.Int32.MaxValue, 210

字符串字面量, 196

System.Ling 命名空间, 467

string 类型, 20

System.Ling.Enumerable 类, 466, 485

StringBuilder 类, 204, 209

System.Ling.Expressions 命名空间, 444, 449,

StringComparer 类, 207

StringComparison 枚举, 206

System.Ling.Expressions.Expression<T>, 449

字符串

System.Ling.Queryable 类, 430, 466, 485

比较, 206

System.Monitor 类, 226, 322, 331, 337–345,

复合, 209

348–350

转换, 397

System.Object 类, 94–95, 139, 221

“DBG” 格式, 201

System.Object 类型, 471

编码, 195, 208

System.OutOfMemoryException, 96, 179, 181

浮点值, 转换为, 199

System.String 类, 195, 206, 209, 371

格式说明符, 197–207, 395

System.Text.Encoding 类, 196, 208

字面量, 196

System.Thread 类, 319

内存问题, 210

System.Threading 命名空间, 178, 362

外部来源, 208

System.Threading.Semaphore 类, 350

使用正则表达式搜索, 211–220

System.Type 命名空间, 314

逐字, 196

System.TypeInitializationException, 171

强命名程序集, 12

System.WindowsForms 命名空间, 362

强类型语言, 17, 399

强类型变量, 6, 25–26, 450

■**T**

结构约束, 300–301

T 标识符, 284–285

struct 关键字, 21, 40, 76

Take 扩展 (LINQ), 482, 484, 492–493

结构成员定义, 访问修饰符, 55

TakeWhile 方法 (LINQ), 482

结构体, 76, 81, 283–285

TBL (类型库), 14

SubmitWorkItem 方法, 345

模板元编程 (C++), 429

订阅, 262

模板方法模式, 366

Sum 方法, 485

三元 (?:) 运算符, 153, 158

SuppressFinalize 方法, 109, 378



TestForEquality 方法, 383

Suspend 方法, 323, 325, 332

文本替换, 216

线程挂起状态, 323

ThenBy 扩展方法 (LINQ), 475

SuspendRequested 线程状态, 323

this 关键字, 45, 46, 69, 78, 259, 418

Sutter, Herb, 176

this 参数, 96

switch 语句, 35

Thread 类, 319

对称多处理 (SMP), 334

线程池, 353–362

同步事件, 351

Thread.Abort 方法, 322–323

同步

ThreadAbortException, 165, 179, 322–325

集合, 232

Thread.AllocateDataSlot 方法, 328

枚举器, 243

Thread.AllocateNamedDataSlot 方法, 328

线程, 317, 331–353

Thread.ApartmentState 属性, 330

同步字段, 244

Thread.CurrentThread 属性, 318

Synchronized 方法, 233

ThreadFunc 方法, 318

SyncRoot 属性, 226, 233, 242

Threading.Interlocked 类, 332

sysglobl.dll 程序集, 200

Thread.Interrupt 方法, 322, 325

System 命名空间, 20, 32

ThreadInterruptedException, 322, 325

System.Activator 命名空间, 315

Thread.IsBackground 属性, 326, 345, 357

System.Array, 221, 226, 229

Thread.Join 方法, 319, 322

System.Collections 命名空间, 231, 281

线程本地存储, 327–330

System.Collections.Generic 命名空间, 231,

ThreadPool 类, 353

302, 304

ThreadPool.QueueUserWorkItem 方法, 353

System.Collections.ObjectModel 命名空间,

Thread.Priority 属性, 320

231–232, 235–237

Thread.ResetAbort 方法, 322, 324

System.Collections.Specialized 命名空间, 231

Thread.Resume 方法, 332

System.Convert 类, 210

8733IndCMP3.qrk 10/17/07 9:52 AM Page 509

■索引

**509**

线程

■**U**

中止, 322

uint 类型, 20, 22

后台, 326

ulong 类型, 20, 22

创建, 318

一元运算符, 150, 153

数据存储, 327–330

未绑定委托, 259–262, 276

Dispose 方法, 375

UnboundDelegate, 276

异常, 348

拆箱, 87–93\. *另请参阅* 装箱/拆箱

前台, 326

未定义行为异常, 107

模式, 348

未处理异常, 164

.NET 与, 3, 17, 331

UnhandledException, 164

递归, 348

UnhandledExceptionEventArgs, 164

状态, 320, 322, 323, 330, 348

未持有线程模式, 348

同步, 331–353

UnloadException, 165

终止/停止, 323–325

不安全代码技术, 24

非托管, 330

不可言说的字段名, 2, 82

唤醒, 324

Unstarted 线程状态, 322

Thread.Sleep 方法, 322, 324, 332, 335

可升级线程模式, 348

ThreadStart 委托, 318

UpgradeToWriterLock 方法, 347

ThreadState 枚举, 322

ushort 类型, 20, 22

ThreadStaticAttribute 特性, 327

using 指令, 4

更快地找到它

Thread.Suspend 方法, 323, 325, 332

using 关键字

throw 语句, 36, 164, 167, 174, 176

确定性析构, 190, 376

抛出异常, 164–172

可释放对象, 375

形实转换程序, 253

扩展方法, 418

Timer 类, 361, 362

命名空间, 34

TimerProc 方法, 362

重载, 19, 110

http://superinde

计时器, 361–362

TInput 占位符标识符, 288

■**V**

TLSClass, 328

Validate 方法, 186

TLSFieldClass, 328

值参数, 111

ToArray 扩展方法, 494

值相等性, 382, 385

ToList 扩展方法, 485

value 关键字, 265

ToString 方法, 95, 198, 201–202, 204,

值类型

x.apr

393–396, 397

C# 支持, 21

TOutput 占位符标识符, 288

规范形式, 405–413

ess.com/

转换, 425–429

检查清单, 363, 415

转换异常, 168

定义, 40, 75–81

Troelsen, Andrew, 9

描述, 87

try 语句, 165, 173

终结器, 406

try/catch 语句, 19

ICloneable 接口, 406

try/finally 语句, 19, 109, 242

IComparable 接口, 406, 411

TryGetValue 方法, 234

IConvertible 接口, 406

类型转换

IDisposable 接口, 406

转换运算符, 58, 149, 153, 156–158,

IFormattable 接口, 406

接口实现, 134, 139–141, 410,

显式, 27, 40

泛型, 3–14, 291, 305

new 关键字, 96

隐式, 27, 40, 58

术语, 24

从大到小, 156

类型安全, 411–413

类型库 (TLB), 14

用途, 3

类型安全, 281, 399–403, 411–413

ValueType 类, 410

TypeConverter 类, 398

ValueType.Equals 方法, 385

TypeInitializationException, 171, 185

var 关键字, 6, 26

typeof 关键字, 14

VarArgs 方法, 114

typeof 运算符, 315

变量. *另请参阅* 数据类型

类型, 数据. *另请参阅* 数据类型

捕获, 5, 270–272, 436, 456–460

默认, 初始化, 292

隐式类型, 6, 25–26, 450

命名, LINQ, 25

8733IndCMP3.qrk 10/17/07 9:52 AM Page 510

**510**

■索引

向量, 数组比较, 226

WaitOne 方法, 349–350

逐字字符串, 196

WaitSleepJoin 线程状态, 322

Vermeulen, Allan, 320

唤醒线程, 324

版本控制, 13, 141

where 子句 (LINQ), 475, 483

virtual 关键字, 115–116, 133

where 关键字, 299

虚拟成员, 62

Where 方法, 474

虚方法, 103, 115–118, 264, 366, 367

while 语句, 19, 35

访问者模式, 437–440

Win32 函数, 184

Visual Basic 集合类型, 235

Win32 同步对象, 351

Visual Studio 代码分析, 27

写入线程模式, 348

Vlissides, John, 123, 366, 437

只写属性, 48

volatile 字段修饰符, 44

vtables, 接口表比较, 137

■**Y**

Y 不动点组合子, 463

■**W**

“Yet Another Language Geek” 博客, 437

Wait 方法, 322, 342

yield 块, 243, 244–245, 247–248, 251, 482

WaitAll 方法, 351

yield break 语句, 244

WaitAny 方法, 351

yield 关键字, 237, 243, 288

WaitHandle 类, 349–353

