# `/* Default value has been set as of string type */`

```csharp
/* Default value has been set as of string type */
        public static void GetNameWithDefaultValue(
            string name = "Expert C# 5.0: with the .NET 4.5 Framework",
            string language = ": C#")
        {
            Console.WriteLine("{0} {1}", name, language);
        }
    }
}
```

在上述代码中，`GetNameWithDefaultValue` 方法定义了两个 `string` 类型的参数 `name` 和 `language`，其默认值分别为 `"Expert C# 5.0: with the .NET 4.5 Framework"` 和 `": C#"`。该方法的调用方（例如 `Main` 方法）不必为 `name` 和 `address` 参数传递任何值，当然也可以传递。要进一步探究，请查看 清单 3-18 生成的 IL 代码，如 清单 3-19 所示。

## 清单 3-19. GetNameWithDefaultValue 方法的 IL 代码

```asm
.class private auto ansi beforefieldinit Program extends [mscorlib]System.Object
{
/* Code removed */
    .method public hidebysig static void
        GetNameWithDefaultValue([opt] string name, [opt] string language) cil managed
    {
        .param [1] = string('Expert C# 5.0: with the .NET 4.5 Framework')
        .param [2] = string(': C#')
        .maxstack 8
        L_0000: nop
        L_0001: ldstr "{0} {1}"

        /* Load the argument value at position 0 and 1 from the argument values
         * of the Method state description table into the evaluation stack and
         * execute the following IL instruction using those values from the
         * evaluation stack.*/
        L_0006: ldarg.0     /* refers to the name */
        L_0007: ldarg.1     /* refers to the language */

        L_0008: call void [mscorlib]System.Console::WriteLine(string, object, object)
        L_000d: nop
        L_000e: ret
    }

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 8
        L_0000: nop

        /* In the compile time the C# compiler extract the default values set for the parameter
         * name and language from the GetNameWithDefaultValue method and
         * embed into the IL instruction L_0001 and L_0006.
         * The CLR load the given string into the heap as result those string will have
         * memory address on the heap. The CLR use memory addresses as the parameter
         * value for the GetNameWithDefaultValue method call.    */
        L_0001: ldstr "Expert C# 5.0: with the .NET 4.5 Framework"
        L_0006: ldstr ": C#"

        L_000b: call void Ch03.Program::GetNameWithDefaultValue(string, string)
        L_0010: nop

        /* The CLR load the given string into the heap as result those string will have
         * memory address on the heap. The CLR use memory addresses as the parameter
         * value for the GetNameWithDefaultValue method call.    */
        L_0011: ldstr "Expert C# 5.0 by Mohammad Rahman"
        L_0016: ldstr "C#"

        L_001b: call void Ch03.Program::GetNameWithDefaultValue(string, string)
        L_0020: nop
        L_0021: ret
    }
}
```

你可以看到，在 `L_0001` 和 `L_0006` 处，CLR 使用 `ldstr` 指令将 `GetNameWithDefaultValue` 方法的参数数组中的 `"Expert C# 5.0: with the .NET 4.5 Framework"` 和 `":C#"` 加载到 `Main` 方法中。这些将用作调用 `GetNameWithDefaultValue` 方法的参数，如 `Main` 方法中从 `L_0001` 到 `L_000b` 的 IL 指令所示。另一方面，对于 `L_0011` 和 `L_0016`，当从 `Main` 方法执行 `GetNameWithDefaultValue("Expert C# 5.0 by Mohammad Rahman", "C#")` 时，CLR 不会从 `GetNameWithDefaultValue` 方法加载参数值。图 3-12 展示了执行不带任何默认值的 `GetNameWithDefaultValue` 方法时形成的堆栈和堆信息。

![图片](img/9781430248606_Fig03-12.jpg)

## 图 3-12. CLR 执行 GetNameWithDefaultValue();

从 图 3-12 可以看出，所有相关的 `string` 值都已存储到堆中，CLR 仅使用内存引用来访问这些值。这展示了在未为参数设置任何值的情况下执行 `GetNameWithDefaultValue` 方法的情形。然而，在 图 3-13 中，你可以看到 CLR 以相同的方式处理 `GetNameWithDefaultValue` 方法调用，但这次参数值已直接设置给 `GetNameWithDefaultValue` 方法，而不是由 CLR 从方法签名中获取。

![图片](img/9781430248606_Fig03-13.jpg)

## 图 3-13. CLR 执行 GetNameWithDefaultValue(“Expert C# 5.0 by Mohammad Rahman”, “C#”);

## 小结

本章介绍了参数的相关内容，包括值类型和引用类型。当对值类型和引用类型使用 `ref` 和 `out` 关键字时，CLR 会采用一些特殊的机制，这可以通过 `windbg.exe` 工具生成的调试信息来观察。下一章我们将探讨 C# 中使用的方法。

## 第 4 章

![图片](img/3squ.jpg)

#### 方法

本章将讨论以下几种 C# 方法：实例方法、静态方法、匿名方法和扩展方法。在此过程中，你将了解 `this` 关键字与这些方法的关系，以及 CLR 在运行时如何通过检查堆栈数据为用作参数的 `this` 关键字传递值。

你还将探究匿名方法在引用外部变量和不引用外部变量时的不同工作方式。此外，你将了解在这两种情况下 `this` 关键字的使用方式。

最后，你将了解扩展方法在编译时和运行时的行为，以及 C# 编译器如何从扩展方法签名中消除 `this` 关键字。


## 实例方法、静态方法与 `this` 关键字

`this` 关键字指向类的当前实例，并且只允许在实例构造函数、实例方法或实例访问器的代码块中使用（这些内容已在第 1 章中介绍）。当 `this` 关键字出现在实例构造函数或实例方法中时，CLR 会将其视为调用该构造函数、实例方法或访问器所对应的对象的值。例如，假设有一个类型 `T`，它包含一个实例方法 `M` 或实例构造函数 `C`，并且这些成员中使用了 `this` 关键字。那么运行时，`M` 和 `C` 中的 `this` 关键字指向的就是那个 `T` 类型的实例对象 `O`，而 `M` 和 `C` 正是通过这个对象尝试访问 `this` 关键字的。

这种用法只适用于实例方法或实例构造函数。静态方法中不能使用 `this` 关键字，因为静态类无法实例化。在运行时，对于实例方法或实例构造函数，CLR 会额外传递一个调用参数，即 `this` 参数的值。`this` 的值指向当前正在调用该方法或构造函数的那一个类型实例。下一节中，你将通过观察某个类型的实例方法和静态方法在运行时的堆栈信息，来进一步理解这一点。

代码清单 4-1 中的程序使用了一个实例方法和一个静态方法来对两个 `int` 值执行加法操作，以此展示 C# 编译器在后台如何将 `this` 关键字作为参数传递给实例方法。静态方法则没有 `this` 参数。

*代码清单 4-1. 实例方法与静态方法示例*

```
using System;

namespace Ch04
{
    class Program
    {
        static void Main(string[] args)
        {
            int valueOfA = 10, valueOfB = 20;
            Calculator calculator = new Calculator();

            Console.WriteLine("The sum using instance method \t{0} \nand using static method \t{1}",
                calculator.Add(valueOfA, valueOfB),
                CalculatorAsStatic.Add(valueOfA, valueOfB));
        }
    }

    public class Calculator
    {
        public int Add(int a, int b)    /* An extra this parameter will be added in behind the
                                         * scene to the Parameters section of Add
                                         * methods stack */
        {
            return a + b;
        }
    }

    public static class CalculatorAsStatic
    {
        public static int Add(int a, int b) /* No extra this parameter will be added to the
                                             * Parameters section of Add methods
                                             * stack */
        {
            return a + b;
        }
    }
}
```

该程序将产生以下输出：

```
The sum using instance method       30
and using static method             30
```

### 运行实例方法时的内存信息

图 4-1 展示了在 `Add` 方法堆栈的 `PARAMETERS` 节中，存在一个额外的 `this` 参数，它持有 `Add` 方法所属对象的引用。`this` 参数的值由 `Main` 方法传递。例如，`Main` 方法 `LOCALS` 节中的地址 `0x0180b6dc` 指向的就是 `Calculator` 类的实例。

![images](img/9781430248606_Fig04-01.jpg)

***图 4-1.** 实例方法与 `this` 关键字*

下面是在使用 `windbg.exe` 工具调试代码清单 4-1 时，`Program` 类的 `Main` 方法和 `Calculator` 类的 `Add` 方法的堆栈信息：

```
0:000> !clrstack -a
OS Thread Id: 0x434 (0)
Child SP IP       Call Site
002aeed8 004201b9 Ch04.Calculator.Add(Int32, Int32) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch04\Program.cs @ 21]
    PARAMETERS:
        this (0x002aeee0) = 0x0180b6dc /* refers to the Calculator object as this */
        a (0x002aeedc)    = 0x0000000a
        b (0x002aeeec)    = 0x00000014
    LOCALS:
        0x002aeed8        = 0x0000001e

002aeef0 004200db Ch04.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch04\Program.cs @ 11]
    PARAMETERS:
        args (0x002aef20) = 0x0180b63c
    LOCALS:
        0x002aef1c        = 0x0000000a
        0x002aef18        = 0x00000014
        0x002aef0c        = 0x0180b6dc /* refers to the Calculator object */

002af154 5a8a21db [GCFrame: 002af154]
```

### 运行静态方法时的内存信息

在图 4-2 中可以看到，`Add` 方法的 `PARAMETERS` 节里没有额外的 `this` 参数。`CalculatorAsStatic` 类的 `Add` 方法在 `PARAMETERS` 节中只有 `a` 和 `b` 两个参数。

![images](img/9781430248606_Fig04-02.jpg)

***图 4-2.** 静态方法与 `this` 关键字*

下面是在使用 `windbg.exe` 工具调试代码清单 4-1 时，`Program` 类的 `Main` 方法和 `CalculatorAsStatic` 类的 `Add` 方法的堆栈信息：

```
0:000> !clrstack -a
OS Thread Id: 0x434 (0)
Child SP IP       Call Site
002aeedc 00420209 Ch04.CalculatorAsStatic.Add(Int32, Int32) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch04\Program.cs @ 29]
    PARAMETERS:
        a (0x002aeee4)     = 0x0000000a
        b (0x002aeee0)     = 0x00000014
    LOCALS:
        0x002aeedc         = 0x0000001e

002aeef0 00420106 Ch04.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch04\Program.cs @ 11]
    PARAMETERS:
        args (0x002aef20)       = 0x0180b63c
    LOCALS:
        0x002aef1c              = 0x0000000a
        0x002aef18              = 0x00000014
        0x002aef0c              = 0x0180b6dc

002af154 5a8a21db [GCFrame: 002af154]
```

至此，你已经学习了与 `this` 关键字相关的实例方法和静态方法。实例方法和静态方法是程序中最常用的方法类型。有时我们需要编写一个功能非常少的方法，为了不单独定义单独的方法，可以使用匿名方法，它允许你以内联方式编写一个没有有效名称的方法。下一节将对此进行更深入的介绍，并探讨 `this` 关键字与匿名方法之间的关系。


## 匿名方法

*匿名函数*是一种表达式，表示类型中的内联方法定义。它可以转换为兼容的`delegate`。

匿名函数的转换取决于目标类型，例如：

- 如果目标类型是*委托类型*，则转换结果为`delegate`值，该值引用匿名函数定义的方法。
- 如果目标类型是*表达式树类型*，则转换结果为表达式树，该树以对象结构的形式表示方法的结构。

可以通过两种方式使用匿名函数：

- Lambda 表达式
- 匿名方法

*匿名方法*在许多情况下提供了一种简单而优雅的解决方案，例如使用 `Array.ForEach<T>` 时。通常，当看到某个方法接受 `delegate` 作为参数时，就可以使用匿名方法。Lambda 表达式是一种匿名函数，可用于创建委托或表达式树类型。代码清单 4-2 给出了一个匿名方法的示例。

**代码清单 4-2.** 匿名方法示例

```
using System;

namespace Ch04
{
    class Program
    {
        static void Main(string[] args)
        {
            int valueOfA    = 10,
                valueOfB    = 20,
                increment   = 2;              /* 用作匿名方法的外部变量或捕获变量 */
            Calculator calculator = new Calculator();

            Console.WriteLine("The sum is \t:{0}", calculator.Add
                (delegate(int a, int b)       /* 匿名方法声明 */
                      {
                       return a + b + increment;   /* increment 是外部变量 */
                }, valueOfA, valueOfB));
        }
    }

    public class Calculator
    {
        public delegate int Adder(int a, int b);

        public int Add(Adder adder, int a, int b)
        {
            return adder(a, b);
        }
    }
}
```

该程序将产生以下输出：

```
The sum is      :32
```

在代码清单 4-2 中，`Calculator` 类有一个方法 `Add`，它接受 `Adder`（一种 `delegate` 类型）以及另外两个 `int` 类型参数。`Adder` 被声明为一个 `delegate`，它接受两个 `int` 类型输入并返回一个 `int`。`Program` 类的 `Main` 方法调用 `Calculator` 类的 `Add` 方法，并传入一个通过 `delegate` 定义的匿名方法。

#### 编译时

在代码清单 4-2 中可以看到，匿名方法是使用 `delegate` 类型定义的。`Calculator` 类的 `Add` 方法接受一个 `delegate` 输入，而 `Program` 类的 `Main` 方法将一个代码块作为输入传递给 `Add` 方法。这个代码块就是 C# 中使用的匿名方法。

C# 编译器按照以下方式编译匿名方法：

- 当在匿名方法主体中使用外部变量或捕获变量时，C# 编译器会生成一个类型，该类型包含一个方法，该方法包含匿名方法的原始主体。
- 如果匿名方法没有使用捕获变量，C# 编译器会使用用于匿名方法的代码，在定义原始匿名方法的同一个类中生成一个方法。

以下各节将详细介绍这两种情况。

#### 从匿名方法引用的外部变量

如果访问在匿名方法主体外部定义的任何变量，C# 编译器将按如下方式编译匿名方法：

- 它会生成一个新类，例如 `<>c__DisplayClass1`，如代码清单 4-2 所示。
- 它会生成一个包含匿名方法主体的方法，如代码清单 4-2 所定义。
- 它将外部变量（从匿名方法访问）添加为 `<>c__DisplayClass1` 类的字段。
- 匿名方法的调用方实例化 `<>c__DisplayClass1` 类的一个实例，并加载在 `<>c__DisplayClass1` 类中定义的匿名方法块所自动生成的方法的函数指针。匿名方法的函数指针在 `<>c__DisplayClass1` 中定义，用于实例化 `Adder` `delegate` 的实例，并将其作为参数传递给 `Calculator` 类的 `Add` 方法。

图 4-3 演示了使用 C# 编译器进行的匿名方法编译。可以看到，C# 编译器将匿名方法编译成一个类 `<>c__DisplayClass1`，该类包含一个方法 `<Main>b__0`，该方法包含你在 `Program` 类的 `Main` 方法中定义的匿名方法的主体。

![images](img/9781430248606_Fig04-03.jpg)

**图 4-3.** 编译时的匿名方法

C# 编译器生成 `Program` 类的方式，使得它可以使用在 `<>c__DisplayClass1` 类中生成的 `<Main>b__0` 方法。

为了进一步探索这一点，让我们检查代码清单 4-3 中的代码，它是代码清单 4-2 的反编译 IL 版本。它是使用 *.NET Reflector* 工具反编译的。

**代码清单 4-3.** 代码清单 4-2 的反编译 IL

```
.class private auto ansi beforefieldinit Program
    extends [mscorlib]System.Object
{
    .method public hidebysig specialname rtspecialname instance void .ctor() cil managed
    {
        .maxstack 8
        L_0000: ldarg.0
        L_0001: call instance void [mscorlib]System.Object::.ctor()
        L_0006: ret
    }
    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 5
        .locals init (
            [0] int32 valueOfA,
            [1] int32 valueOfB,
            [2] class Ch04.Calculator calculator,
            [3] class Ch04.Program/<>c__DisplayClass1 CS$<>8__locals2)

        /* 实例化 <>c__DisplayClass1 类的一个实例 */
        L_0000: newobj instance void Ch04.Program/<>c__DisplayClass1::.ctor()
        L_0005: stloc.3
        L_0006: nop
        L_0007: ldc.i4.s 10
        L_0009: stloc.0
        L_000a: ldc.i4.s 20
        L_000c: stloc.1
        L_000d: ldloc.3
        L_000e: ldc.i4.2

        /* 为外部变量 increment 添加值 */
        L_000f: stfld int32 Ch04.Program/<>c__DisplayClass1::increment
        L_0014: newobj instance void Ch04.Calculator::.ctor()
        L_0019: stloc.2
        L_001a: ldstr "The sum is \t:{0}"
        L_001f: ldloc.2
        L_0020: ldloc.3

        /* 加载由 C# 编译器为匿名方法块生成的方法 <Main>b__0 的函数指针 */
        L_0021: ldftn instance int32 Ch04.Program/<>c__DisplayClass1::<Main>b__0(int32, int32)

        /* 使用 L_0021 中加载的函数指针实例化 Adder 委托的实例 */
        L_0027: newobj instance void Ch04.Calculator/Adder::.ctor(object, native int)
        L_002c: ldloc.0
        L_002d: ldloc.1
```

```cil
/* 通过传递在 L_0027 中实例化的委托实例以及 Main 方法局部变量区中位置 0（valueOfA）和
 * 1（valueOfB）存储的值，调用 Calculator 类的 Add 方法 */
L_002e: callvirt instance int32 Ch04.Calculator::Add(class Ch04.Calculator/Adder, int32, int32)
L_0033: box int32
L_0038: call void [mscorlib]System.Console::WriteLine(string, object)
L_003d: nop
L_003e: nop
L_003f: ret
}

/* C# 编译器自动将匿名方法块生成为嵌入到自动生成的类 <>c__DisplayClass1 中的方法 */
.class auto ansi sealed nested private beforefieldinit <>c__DisplayClass1
    extends [mscorlib]System.Object
{
    { /* 代码已移除 */  }
    .method public hidebysig specialname rtspecialname instance void .ctor() cil managed
    { /* 代码已移除 */  }

    .method public hidebysig instance int32 <Main>b__0(int32 a, int32 b) cil managed
    {
        .maxstack 2
        .locals init (
            [0] int32 num)
        L_0000: nop
        L_0001: ldarg.1
        L_0002: ldarg.2
        L_0003: add
        L_0004: ldarg.0
        L_0005: ldfld int32 Ch04.Program/<>c__DisplayClass1::increment
        L_000a: add
        L_000b: stloc.0
        L_000c: br.s L_000e
        L_000e: ldloc.0
        L_000f: ret
    }
    .field public int32 increment
}
```

#### 从匿名方法引用的外部变量的内存信息

清单 4-3 演示了 C# 编译器为匿名方法自动生成 `<>c__DisplayClass1` 类。在这个类内部，定义了一个方法 `<Main>b__0`，其方法体与 `Program` 类的 `Main` 方法中定义的原始匿名方法完全相同。在 清单 4-3 的 `L_0000` 处，实例化了一个 `<>c__DisplayClass1` 的对象。CLR 在 `L_0021` 处从该对象的实例中加载 `<Main>b__0` 方法的函数指针。该函数指针将在 `L_0027` 处用于实例化 `Adder` 委托的一个实例，并将其作为参数传递给在 `L_0014` 处实例化的 `Calculator` 类实例的 `Add` 方法。图 4-4 演示了 CLR 在运行时如何处理匿名方法。

![images](img/9781430248606_Fig04-04.jpg)

***图 4-4.** 运行时中的匿名方法*

让我们使用 `windbg.exe` 工具调试 清单 4-2 时检查堆栈信息，你可以看到 `Add` 和 `Main` 方法的堆栈信息：

```text
0:000> !clrstack -a
OS Thread Id: 0x1358 (0)
Child SP IP       Call Site
002af234 003901f0 Ch04.Calculator.Add(Adder, Int32, Int32) [J:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch04\Program.cs @ 26]
    PARAMETERS:
        this (<CLR reg>) = 0x01d3b688
        adder (<CLR reg>)= 0x01d3b694 /* 包含对 _target 字段中 0x01d3b67c 的引用 */
        a (0x002af23c)   = 0x0000000a
        b (0x002af238)   = 0x00000014
    LOCALS:
        <no data>

002af240 00390127 Ch04.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch04\Program.cs @ 13]
    PARAMETERS:
        args (0x002af270)= 0x01d3b63c
    LOCALS:
        0x002af26c       = 0x0000000a
        0x002af268       = 0x00000014
        0x002af260       = 0x01d3b688
        0x002af25c       = 0x01d3b67c       /* <>c__DisplayClass1 的实例 */

002af4a8 5a8a21db [GCFrame: 002af4a8]
```

让我们查看 `Main` 方法 `LOCALS` 区域中使用的堆地址 `0x01d3b67c` 处的对象信息，该地址是 `<>c__DisplayClass1` 类的地址：

```text
0:000> !dumpobj 0x01d3b67c
Name:           Ch04.Program+<>c__DisplayClass1
MethodTable:    001438bc
EEClass:        001414fc
Size:                   12(0xc) bytes
File:                   J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch04\bin\Debug\Ch04.exe
Fields:
      MT       Field    Offset                Type      VT    Attr     Value    Name
54ff2978       4000001      4          System.Int32     1     instance 2        increment
```

地址 `0x01d3b694` 用于 `Calculator` 类的 `Add` 方法的 `Adder` 变量，它引用了 `Calculator` 类中委托 `Adder` 的实例，如下所示：

```text
0:000> !dumpobj 0x01d3b694
Name:           Ch09.Calculator+Adder
MethodTable:    002438ac
EEClass:        002413c8
Size:                    32(0x20) bytes
File:                    J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch09\bin\Debug\Ch09.exe
Fields:
      MT    Field      Offset    Type              VT   Attr      Value       Name
5654bba8    400002d    4         System.Object      0   instance  0x01d3b67c  _target
5654bba8    400002e    8         System.Object      0   instance  00000000    _methodBase
5654ac2c    400002f    c         System.IntPtr      1   instance  24c088      _methodPtr
5654ac2c    4000030    10        System.IntPtr      1   instance  0           _methodPtrAux
5654bba8    4000031    14        System.Object      0   instance  00000000    _invocationList
5654ac2c    4000032    18        System.IntPtr      1   instance  0           _invocationCount
```

#### 未从匿名方法引用的外部变量

CLR 还会将 `this` 参数的值传递给匿名方法。例如，若在运行时查看 `Program+<>c__DisplayClass1` 类中 `<Main>b__0` 方法的堆栈信息，你会发现 CLR 除了其他参数外，还将 `this` 参数的值传递给了 `<Main>b__0` 方法。为此，需要在调试清单 4-2 时使用 `windbg.exe` 工具设置断点，命令如下：

```
!bpmd Ch04.exe Ch04.Program.Main
!bpmd Ch04.exe Ch04.Program+<>c__DisplayClass1.<Main>b__0
```

设置断点后，在 `windbg.exe` 工具中执行 `!clrstack -a` 命令，该命令将显示 `Program+<>c__DisplayClass1` 类中 `<Main>b__0` 方法的详细堆栈信息：

```
0:000> !clrstack -a
OS Thread Id: 0x11ec (0)
Child SP       IP Call Site
0022eda4 00510257 Ch04.Program+<>c__DisplayClass1.<Main>b__0(Int32, Int32) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch04\Program.cs @ 17]
    PARAMETERS:
        /* this pointing to the instance of the  Ch04.Program+<>c__DisplayClass1*/    
        this (0x0022eda4)       = 0x01d3b67c
        a (0x0022edac)  = 0x0000000a
        b (0x0022edb8)  = 0x00000014
    LOCALS:
        0x0022eda8 = 0x00000000

0022edbc 0051020e Ch04.Calculator.Add(Adder, Int32, Int32) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch04\Program.cs @ 29]
    PARAMETERS:
        this (0x0022edc8)       = 0x01682480
        adder (0x0022edbc)      = 0x0168248c
        a (0x0022edd8)  = 0x0000000a
        b (0x0022edd4)  = 0x00000014
    LOCALS:
        0x0022edc4 = 0x00000000

0022eddc 00510119 Ch04.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch04\Program.cs @ 15]
    PARAMETERS:
        args (0x0022ee0c) = 0x01682434
    LOCALS:
        0x0022ee08      = 0x0000000a
        0x0022ee04      = 0x00000014
        0x0022edfc      = 0x01682480
        0x0022edf8      = 0x01682474

0022ef9c 53a43dd2 [GCFrame: 0022ef9c]
```

`Program+<>c__DisplayClass1` 类中 `<Main>b__0` 方法的堆栈信息表明，CLR 传递 `this` 参数的方式与之前探讨的实例方法完全相同。

下一节将研究不引用任何外部变量的匿名方法，你还会了解 CLR 如何为这类匿名方法传递 `this` 参数的值。

#### 未从匿名方法引用的外部变量

现在修改清单 4-2 中定义的匿名方法体，如清单 4-4 所示。在此修改版本中，匿名方法不使用任何外部或捕获的变量。

清单 4-4. 修改后的匿名方法

```csharp
static void Main(string[] args)
{
    int valueOfA = 10, valueOfB = 20;
    Calculator calculator = new Calculator();

    Console.WriteLine("The sum is \t:{0}", calculator.Add
        (delegate(int a, int b)
        {
            return a + b;
        }, valueOfA, valueOfB));
}
```

若不访问在匿名方法体外定义的任何变量，C# 编译器会按如下方式编译该匿名方法：

*   生成一个名为 `<Main>b__0` 的方法（例如，基于清单 4-4），该方法包含清单 4-4 中定义的匿名方法体。
*   匿名方法的调用方将加载匿名方法 `<Main>b__0` 的函数指针，CLR 使用此函数指针实例化一个 `delegate` `Adder` 的实例，并将其传递给 `Calculator` 类的 `Add` 方法。

为了更深入地探究这一点，清单 4-5 展示了使用 .NET Reflector 工具对清单 4-4 进行反编译得到的 IL 版本。

清单 4-5. 清单 4-4 的反编译 IL 版本

```cil
.class private auto ansi beforefieldinit Program
    extends [mscorlib]System.Object
{
/* Code removed */
     /* The C# compiler generates the anonymous method block as method  */
    .method private hidebysig static int32 <Main>b__0(int32 a, int32 b) cil managed
    {
/* Code removed */
        .maxstack 2
        .locals init (
            [0] int32 CS$1$0000)
        L_0000: nop
        L_0001: ldarg.0
        L_0002: ldarg.1
        L_0003: add
        L_0004: stloc.0
        L_0005: br.s L_0007
        L_0007: ldloc.0
        L_0008: ret
    }

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 5
        .locals init (
            [0] int32 valueOfA,
            [1] int32 valueOfB,
            [2] class Ch04.Calculator calculator)
        L_0000: nop
        L_0001: ldc.i4.s 10
        L_0003: stloc.0
        L_0004: ldc.i4.s 20
        L_0006: stloc.1

        /* Instantiates an instance of the Calculator class */
        L_0007: newobj instance void Ch04.Calculator::.ctor()
        L_000c: stloc.2
        L_000d: ldstr "The sum is \t:{0}"
        L_0012: ldloc.2

        L_0013: ldsfld class Ch04.Calculator/Adder Ch04.Program::
            CS$<>9__CachedAnonymousMethodDelegate1
        L_0018: brtrue.s L_002d
        L_001a: ldnull

        /* Loads the function pointer for the method <Main>b__0 generates
         * by the C# compiler for the anonymous method block */
        L_001b: ldftn int32 Ch04.Program::<Main>b__0(int32, int32)

        /* Instantiates an instance of the Adder delegate using the
         * function pointer load in L_0021 */
        L_0021: newobj instance void Ch04.Calculator/Adder::.ctor(object, native int)
}
```

```
L_0026: stsfld class Ch04.Calculator/Adder Ch04.Program:: CS$<>9__CachedAnonymousMethodDelegate1
L_002b: br.s L_002d
L_002d: ldsfld class Ch04.Calculator/Adder Ch04.Program:: CS$<>9__CachedAnonymousMethodDelegate1
L_0032: ldloc.0
L_0033: ldloc.1
/* 使用在 L_0027 处实例化的委托实例以及 Main 方法局部变量区位置 0 和 1 中存储的值，调用 Add 方法 */
L_0034: callvirt instance int32 Ch04.Calculator::Add(class Ch04.Calculator/Adder, int32, int32)
L_0039: box int32
L_003e: call void [mscorlib]System.Console::WriteLine(string, object)
L_0043: nop
L_0044: ret
}
.field private static class Ch04.Calculator/Adder Ch04.Program:: CS$<>9__CachedAnonymousMethodDelegate1
{ /* 代码已移除 */  }
}
```

列表 4-5 演示了 C# 编译器会自动生成一个方法 `<Main>b__0`，该方法包含了列表 4-4 中定义的匿名方法的内容。CLR 在 `L_001b` 处加载 `<Main>b__0` 的函数指针，并在 `L_0021` 处将该函数指针作为参数传递给 `Adder` 委托。CLR 在 `L_0026` 处使用此委托实例，将其存储到 `Program` 类的 `CS$<>9__CachedAnonymousMethodDelegate1` 字段中。CLR 将 `CS$<>9__CachedAnonymousMethodDelegate1` 的值连同在 `L_0007` 处实例化的 `Calculator` 类的实例的 `Add` 方法的另外两个参数一同传递。

列表 4-5 还表明，在此情况下匿名方法被编译为静态方法。因此，该匿名方法不会有任何 `this` 参数；例如在本例中，它就是 `<Main>b__0` 方法，如列表 4-5 所示。

到目前为止，我们已经研究了实例方法、扩展方法和匿名方法，但是当你为某个类型定义这些方法时，它们都必须位于定义该类型的同一程序集中。扩展方法并不要求你为要编写方法的那个类型在同一个程序集中定义该方法。

## 扩展方法

在 .NET 中，扩展方法提供了一种机制，通过这种机制你可以向某个类型添加功能而无需修改它，从而避免破坏现有应用程序中代码的风险。你还可以在不修改现有类库的情况下，向接口中添加额外的方法。

因此，扩展方法允许你扩展现有已编译类型，使其拥有新功能，而无需直接更新该类型。当你需要向没有现有代码库的类型注入新功能时，这非常有帮助。当某个类需要支持一组成员但又不能修改原始类型声明时，它也同样有用。使用扩展方法，你可以为已编译类型添加功能，同时让这些方法仿佛从一开始就存在一样。

若要使用 C# 提供的扩展方法技术来扩展类型的功能，你需要执行以下操作：

> *   创建一个 `static` 类。
> *   在这个 `static` 类中添加一个具有适当功能的静态方法。在此新方法的参数列表中，添加一个额外的 `this` 参数，后面跟着要扩展其功能的类型名称。例如，列表 4-6 中的 `GetLastCharacter` 方法扩展了 `string` 类型的功能。

在列表 4-6 中，为 `string` 类型定义了一个扩展方法。该扩展方法用于确定一个单词（其类型为 `string`）的最后一个字符。

***列表 4-6.** 扩展方法示例*

```csharp
using System;

namespace Ch04
{
    class Program
    {
        static void Main(string[] args)
        {
            string data = "abcd";
            Console.WriteLine("{0}", data.GetLastCharacter());    /* 调用为 string 类型定义的扩展方法 */
        }
    }
    public static class Ch04_ExtensionMethods               /* 定义的一个静态类 */
    {
        public static string GetLastCharacter(this string data)
/* 一个带有 this 参数以及类型名 string 的静态方法 */
        {
            if (data == null || data == string.Empty)
                return string.Empty;
            return data[data.Length - 1].ToString();
        }
        public static Int32 GetNum(this Int32 dd)
        {
            return dd;
        }
    }
}
```

程序将产生以下输出：

`d`

`GetLastCharacter` 扩展方法在输入数据不为 null 且不为空值时，从输入数据中确定最后一个字符。在列表 4-6 中，定义了一个静态类 `Ch04_ExtensionMethods`，并添加了一个静态方法 `GetLastCharacter`。第一个参数包含 `this` 关键字以及将要扩展的类型的参数，在本例中该类型是 `string`。

当你为某个类型定义任何扩展方法时，它会在 Visual Studio 的 IntelliSense 中与该类型的标准方法一同显示。在图 4-5 中，你会看到 `string` 类型的 `GetLastCharacter` 扩展方法与 `string` 类型的其他标准方法一起出现在 Visual Studio 的 IntelliSense 中。

![images](img/9781430248606_Fig04-05.jpg)

***图 4-5.** Visual Studio IntelliSense 中的扩展方法*

你已经了解了如何设计扩展方法，接下来的小节中你将更深入地探究扩展方法的内部工作机制，例如 C# 编译器如何将扩展方法的定义转换为静态方法，以及使用 `this` 关键字定义扩展方法时会发生什么。

### 扩展方法的内部工作

C# 编译器在编译扩展方法时，会从扩展方法的签名中移除 `this` 关键字，并为其添加 `ExtensionAttribute`。同时，编译器还会将调用扩展方法的代码改写为与静态方法调用相同的语法。

图 4-6 展示了 C#编译器在扩展方法及其调用约定上的编译过程。

![images](img/9781430248606_Fig04-06.jpg)

***图 4-6.** 扩展方法幕后工作原理*

从图 4-6 可以看出，C#编译器将 `Ch04_ExtensionMethods` 类编译为一个静态类，其中包含了原始类中定义的所有扩展方法，但方法参数列表中的 `this` 关键字已被编译器在编译时移除。

为了进一步探究，我们来看代码清单 4-7，它是代码清单 4-6 反编译后的 IL 代码版本。

***代码清单 4-7.** 扩展方法及调用类的 IL 代码*

```
.class public abstract auto ansi sealed
    beforefieldinit Ch04_ExtensionMethods
    extends [mscorlib]System.Object
{
     /* 部分代码已省略 */
     /* 原始 GetLastCharacter 方法被反编译为静态方法，并从参数列表中移除了 this 关键字 */
.method public hidebysig static string GetLastCharacter(string data) cil managed
    {
        .custom instance void [System.Core]System.Runtime.CompilerServices.ExtensionAttribute::.ctor()
        .maxstack 3
        .locals init (
            [0] string CS$1$0000,
            [1] bool CS$4$0001,
            [2] char CS$0$0002)
         /* 部分代码已省略 */
    }

     /* 原始 GetLastCharacter 方法被反编译为静态方法，并从参数列表中移除了 this 关键字 */
.method public hidebysig static int32 GetNum(int32 dd) cil managed
    {
        .custom instance void [System.Core]System.Runtime.CompilerServices.ExtensionAttribute::.ctor()
        .maxstack 1
        .locals init (
            [0] int32 CS$1$0000)
        /* 部分代码已省略 */
    }

}
```

在代码清单 4-7 中，可以看到 C#编译器从 `GetLastCharacter` 方法签名中移除了 `this` 关键字，并将其声明为一个接受 `string` 类型输入的 `static` 方法，同时还定义在一个 `static` 类中，如代码清单 4-7 所示。

C#编译器还会修改调用扩展方法 `GetLastCharacter` 的代码。从代码清单 4-8 可以看到，`Main` 方法中的 `GetLastCharacter` 方法被调用为 `Ch04.Ch04_ExtensionMethods::GetLastCharacter(string)`，这正是静态方法调用的语法。

***代码清单 4-8.** 使用 .NET Reflector 工具对代码清单 4-6 中的 Main 方法反编译后的 IL 代码*

```
.method private hidebysig static void Main(string[] args) cil managed
{
    .entrypoint
    .maxstack 2
    .locals init (
        [0] string data)
    L_0000: nop
    L_0001: ldstr "abcd"
    L_0006: stloc.0
    L_0007: ldstr "{0}"
    L_000c: ldloc.0

/* GetLastCharacter 方法以静态方法形式调用 */
    L_000d: call string Ch04.Ch04_ExtensionMethods::GetLastCharacter(string)

    L_0012: call void [mscorlib]System.Console::WriteLine(string, object)
    L_0017: nop
    L_0018: ret
}
```

在代码清单 4-8 的 `L_000d` 处，`GetLastCharacter` 方法被作为静态方法调用。在 `L_000c` 处，CLR 从方法状态描述表中将位置 0 存储的局部变量加载到计算栈上。在 `L_000d` 处，CLR 调用 `Ch04_ExtensionMethods` 类的静态方法 `GetLastCharacter`，并将（来自 `L_000c` 的）计算栈上的数据作为参数值传递。扩展方法本质上是另一项设计时的语法糖，用于简化开发，但在运行时，它的行为与静态类和静态方法完全一致。

### 扩展方法与解析

当使用来自不同命名空间的扩展方法时，需要显式指定其命名空间，如代码清单 4-9 所示。

***代码清单 4-9.** 扩展方法与解析*

```
namespace Ch04
{
    using System;

/* 必须在此处声明 CH04_Extensions，否则会发生编译时错误。 */
    using Ch04_Extensions;

    class Program
    {
        static void Main(string[] args)
        {
            string data = "abcd";
            Console.WriteLine("{0}", data.GetLastCharacter());
        }
    }
}

/* 扩展方法定义在 Ch04_ExtensionMethods 类中，该类位于 Ch04_Extensions 命名空间内 */
namespace Ch04_Extensions
{
    public static class Ch04_ExtensionMethods
    {
        public static string GetLastCharacter(this string data)
        {
            if (data == null || data == string.Empty)   return string.Empty;
            return data[data.Length - 1].ToString();
        }
    }
}
```

该程序将产生以下输出：

```
d
```

### 扩展方法与自定义类

你还可以为自定义类型添加扩展方法。例如，在代码清单 4-10 中，`Calculator` 类在 `Ch04_ExtensionMethods` 类中被扩展，扩展的功能命名为 `Sub`。下面来看它是如何工作的，如代码清单 4-10 所示。

***代码清单 4-10.** 扩展自定义类*

```
using System;

namespace Ch04
{
    class Program
    {
        static void Main(string[] args)
        {
            Calculator calculator = new Calculator();
            Console.WriteLine(calculator.Sub(10, 5));
        }
    }
    public static class Ch04_ExtensionMethods         /* 定义了一个静态类 */
    {
        public static int Sub(this Calculator calculator, int a, int b)
        {
            return a > b ? a - b : b - a;
        }
    }

    public class Calculator
    {
        public int Add(int a, int b)
        {
            return a + b;
        }
    }
}
```

代码清单 4-10 产生以下输出：

```
5
```

## 小结

本章通过分析栈信息，学习了 C# 中的实例方法、静态方法、匿名方法和扩展方法。我们探究了匿名方法在引用或不引用外部变量时的工作方式，还学习了 `this` 关键字在两种情形下的用法。最后，通过研究扩展方法在编译时和运行时的行为，深入了解了扩展方法。掌握这些方法的内在机制，将帮助你透彻理解它们幕后的工作原理，并写出更优质的代码。

## 第 5 章

![images](img/3squ.jpg)

## 自动属性声明

本章将讨论自动属性声明，这是一种为类声明属性的简化语法。同时还会讨论使用 `var` 关键字的隐式变量声明，并展示 `var` 在设计和运行时如何被 C# 编译器处理。最后会讨论匿名类型声明以及 C# 编译器如何编译它。


## 自动属性

你可以使用现实世界对象的类来封装其特征。例如，考虑一个现实中的物体，比如清单 5-1 中演示的`Book`类的一个`book`对象，可以看到它拥有`name`（书名）、`publication year`（出版年份）和`author`（作者）字段来定义它。

*清单 5-1. Book 类*

```csharp
namespace Ch05
{
    public class Book
    {
        private string name;                   /* name field to define Book*/
        private int publishedYear;             /* publishedYear field to define Book*/
        private string author;                 /* author field to define Book*/

        public Book()
        {
            name           = default(string);
            publishedYear  = default(int);
            author         = default(string);
        }

        public Book(string nameOfTheBook, int publishedYearOfTheBook, string authorOfTheBook)
        {
            name           = nameOfTheBook;
            publishedYear  = publishedYearOfTheBook;
            author         = authorOfTheBook;
        }

        /* A method to get the value of name field */
        public string GetName() { return name; }

        /* A method to set the value of name field */
        public void SetName(string nameOfTheBook) { name = nameOfTheBook; }

        /* A method to get the value of publishedYear field */
        public int GetPublishedYear() { return publishedYear; }

        /* A method to set the value of publishedYear field */
        public void SetPublishedYear(int publishedYearOfTheBook) { publishedYear = publishedYearOfTheBook; }

        /* A method to get the value of author field */
        public string GetAuthor() { return author; }

        /* A method to set the value of author field */
        public void SetAuthor(string authorOfTheBook) { author = authorOfTheBook; }
    }
}
```

清单 5-1 中的`Book`类有三个字段，这些字段可通过`get`和`set`访问器被`Book`类外部访问。使用`get`和`set`方法，你可以将`private`字段暴露给`Book`类的使用者。通过仅使用`get`方法或仅使用`set`方法，可以分别使字段成为只读、只写；同时使用`get`和`set`方法则可使其成为可读可写。在.NET 中，你还可以使用名为`Property`的概念来封装私有字段，并替代清单 5-1 中所用的`get`和`set`方法，如清单 5-2 所示。

*清单 5-2. 使用属性的 Book 类*

```csharp
namespace Ch05
{
    public class Book
    {
        private string name;
        private int publishedYear;
        private string author;

        public Book()
        {
            name           = default(string);
            publishedYear  = default(int);
            author         = default(string);
        }

        public Book(string nameOfTheBook, int publishedYearOfTheBook, string authorOfTheBook)
        {
            name           = nameOfTheBook;
            publishedYear  = publishedYearOfTheBook;
            author         = authorOfTheBook;
        }

        public string Name                    /* Name property */
        {
            get { return name; }
            set { name = value; }
        }

        public int PublishedYear              /* PublishedYear property */
        {
            get { return publishedYear; }
            set { publishedYear = value; }
        }

        public string Author                  /* Author property */
        {
            get { return author; }
            set { author = value; }
        }
    }
}
```

清单 5-2 中的`Book`类为私有字段`name`、`publishedYear`和`author`定义了属性`Name`、`PublishedYear`和`Author`。这些属性消除了在类型中手动定义`get`和`set`方法的需要；在幕后，当你使用属性来暴露私有字段时，C#编译器会处理这一切。当 C#编译器编译清单 5-2 中定义的`Book`类时，它会自动实现`get`和`set`方法来暴露属性所使用的`private`字段，例如`Name`属性对应的`name`字段。这是对`get`和`set`方法的一个包装，用于从类型中暴露字段。

让我们将清单 5-2 中的`Book`类反编译为 IL 代码，以进一步了解 C#编译器所定义的`Property`，如清单 5-3 所示。

*清单 5-3. Book 类的 IL 代码*

```il
.class public auto ansi beforefieldinit Book extends [mscorlib]System.Object
{
/* Code removed */
    .property instance string Author
    {
        .get instance string
        Ch05.Book::get_Author()              /* C# Compiler generates the get_Author method */
        .set instance void
        Ch05.Book::set_Author(string)        /* C# Compiler generates the set_Author method */
    }

    .property instance string Name
    {
        .get instance string
        Ch05.Book::get_Name()                /* C# Compiler generates the get_Name method */
        .set instance void
        Ch05.Book::set_Name(string)          /* C# Compiler generates the set_Name method */
    }

    .property instance int32 PublishedYear
    {
        .get instance int32
        Ch05.Book::get_PublishedYear()       /* C# Compiler generates the get_PublishedYear method */
        .set instance void
        Ch05.Book::set_PublishedYear(int32)  /* C# Compiler generates the set_PublishedYear method */
    }
    .field private string author             /* Private field*/
    .field private string name               /* Private field*/
    .field private int32 publishedYear       /* Private field*/
}
```

在清单 5-3 中，你可以看到 C#编译器为私有字段生成了`get`和`set`方法。例如，对于`Author`属性，它实现了两个新方法`get_Author`和`set_Author`来封装`author`字段。对于`Name`和`PublishedYear`属性也同样如此，C#编译器为它们分别实现了`get_Name`/`set_Name`以及`get_PublishedYear`/`set_PublishedYear`。

如果你查看 IL 实现中的`get_Author`和`set_Author`方法，如清单 5-4 所示，你就会理解 C#编译器是如何实现这些`get`和`set`方法的。

*清单 5-4. get_Author()和 set_Author(string)的实现*

```il
.method public hidebysig specialname instance string get_Author() cil managed
{
    .maxstack 1
    .locals init (
        [0] string CS$1$0000)
    L_0000: nop
    L_0001: ldarg.0
    L_0002: ldfld string Ch05.Book::author      /* It loads the value of the private field author */
    L_0007: stloc.0
    L_0008: br.s L_000a
    L_000a: ldloc.0
    L_000b: ret
}

.method public hidebysig specialname instance void set_Author(string 'value') cil managed
{
    .maxstack 8
    L_0000: nop
    L_0001: ldarg.0
    L_0002: ldarg.1
    L_0003: stfld string Ch05.Book::author      /* It replace the value of the field author with the given value */
    L_0008: ret
}
```


在代码清单 5-4 中，`get_Author` 方法加载 `author` 字段的值，并将其作为 `Author` 属性的返回值返回给调用方。`set_Author` 方法使用 `L_0002` 处的 `ldarg.1` 指令，将方法状态描述表（由 C# 编译器为 `set_Author` 定义）的参数数组中位置 1 的参数值加载到计算堆栈上。然后通过 `L_0003` 处的 `stfld` 指令将值存储到 `Book` 类的 `author` 字段中。

> *   `ldfld field` – 将对象（或值类型）`aObject` 的字段值推送到堆栈上。
> *   `stfld field` – 用 `value` 替换对象 `aObject` 的字段值。

C# 中的属性声明减少了在类中定义 get 和 set 方法的工作量。为了进一步简化，引入了自动属性声明概念，将属性声明概念又抽象了一层。在这一概念下，你无需为类定义任何私有字段，只需在类中声明带有 `get;` 和 `set;` 语句的属性即可，其余工作由 CLR 完成（即 CLR 会为相关属性定义私有字段，并定义相应的 get 和 set 方法，通过这些方法暴露 CLR 生成的私有字段）。

在代码清单 5-5 中，`Book` 类定义了三个自动属性：`Name`、`PublishedYear` 和 `Author`。

**代码清单 5-5. C# 中的自动属性**

```csharp
namespace Ch05
{
    public class Book
    {
        /* 为属性分配默认值 */
        public Book()
        {
            Name                = default(string);
            PublishedYear       = default(int);
            Author              = default(string);
        }

        /* 为属性分配值 */
        public Book(string nameOfTheBook, int publishedYearOfTheBook, string authorOfTheBook)
        {
            Name                = nameOfTheBook;
            PublishedYear       = publishedYearOfTheBook;
            Author              = authorOfTheBook;
        }

        /* Name 的自动属性声明 */
        public string Name {get; set;}

        /* PublishedYear 的自动属性声明 */
        public int PublishedYear { get;  set; }

        /* Author 的自动属性声明 */
        public string Author{get; set; }
    }
}
```

代码清单 5-5 中的 `Book` 类没有为 `Name`、`PublishedYear` 和 `Author` 属性声明任何私有字段，并且这些属性的 `get` 和 `set` 访问器中也没有实现代码（即没有显式指明要暴露哪个字段，这正是自动属性概念的妙处）。当你在一个类型中声明自动属性时，C# 编译器会：

> *   为该属性添加一个私有字段，例如为 `Name`、`Author` 和 `PublishedYear` 添加私有字段，CLR 会添加 `<Name>k__BackingField`、`<Author>k__BackingField` 和 `<PublishedYear>k__BackingField` 私有字段。
> *   实现针对该私有字段的 get 和 set 方法，以便从该属性获取和设置值，例如为 `Name` 属性生成 `get_Name` 和 `set_Name` 方法等。

现在我们将代码清单 5-5 中定义的 `Book` 类反编译为 IL 代码，以观察 C# 编译器是如何为自动属性添加私有字段以及 get 和 set 方法的，如代码清单 5-6 所示。

**代码清单 5-6. 自动属性的 IL 代码**

```
.class public auto ansi beforefieldinit Book  extends [mscorlib]System.Object
{
/* 代码已省略 */
    .property instance string Author
    {
/* C# 编译器生成 get_Author 方法 */
       .get instance string Ch05.Book::get_Author()    
/* C# 编译器生成 set_Author 方法 */
       .set instance void Ch05.Book::set_Author(string)
    }
    .property instance string Name
    {
/* C# 编译器生成 get_Name 方法 */
       .get instance string Ch05.Book::get_Name()    
/* C# 编译器生成 set_Name 方法 */
       .set instance void Ch05.Book::set_Name(string)    
    }
    .property instance int32 PublishedYear
    {
    .get instance int32         
    Ch05.Book::get_PublishedYear()              /* C# 编译器生成 get_PublishedYear
                                                 * 方法 */

    .set instance void
    Ch05.Book::set_PublishedYear(int32)         /* C# 编译器生成 set_PublishedYear
                                                 * 方法 */
    }
    .field private string       <Author>k__BackingField                 { /* 代码已省略*/ }
    .field private string       <Name>k__BackingField                   { /* 代码已省略*/ }
    .field private int32        <PublishedYear>k__BackingField          { /* 代码已省略*/ }
}
```

CLR 为 `Book` 类中的 `Author`、`Name` 和 `PublishedYear` 属性分别添加了三个私有字段：`<Author>k__BackingField`、`<Name>k__BackingField` 和 `<PublishedYear>k__BackingField`。并为这些私有字段实现了 get 和 set 方法，例如对于 `Author` 属性，CLR 添加了 `get_Author` 和 `set_Author` 方法，`Name` 和 `PublishedYear` 属性同理。

接下来，我们从代码清单 5-5 生成的 IL 代码中，剖析代码清单 5-7 所实现的 `get_Author` 和 `set_Author`、`get_Name` 和 `set_Name`、`get_PublishedYear` 和 `set_PublishedYear` 方法。

**代码清单 5-7. get 和 set 方法的 IL 代码**

```
/* 通过 Author 属性读取作者信息 */
.method public hidebysig specialname instance string get_Author() cil managed
{
    /* 代码已省略 */
    L_0001: ldfld string Ch05.Book::<Author>k__BackingField   /* 加载字段
                                                               * <Author>k__BackingField 的值 */
    /* 代码已省略 */
}

/* 通过 Author 属性写入作者信息。Author 属性可读可写 */
.method public hidebysig specialname instance void set_Author(string 'value') cil managed
{
    /* 代码已省略 */
    L_0002: stfld string Ch05.Book::<Author>k__BackingField    /* 将给定值替换
                                                               * 字段 <Author>k__BackingField
                                                               * 的值 */
    /* 代码已省略 */
}

/* 通过 Name 属性读取名称信息 */
.method public hidebysig specialname instance string get_Name() cil managed
{
    /* 代码已省略 */
    L_0001: ldfld string Ch05.Book::<Name>k__BackingField     /* 加载字段
                                                               * <Name>k__BackingField 的值 */
    /* 代码已省略 */
}

/* 通过 Name 属性写入名称信息。Name 属性可读可写 */
.method public hidebysig specialname instance void set_Name(string 'value') cil managed
{
    /* 代码已省略 */
    L_0002: stfld string Ch05.Book::<Name>k__BackingField     /* 将给定值替换
                                                               * 字段 <Name>k__BackingField 的值 */
    /* 代码已省略 */
}
```


```il
/* To read value from the PublishedYear property about the published year */
.method public hidebysig specialname instance int32 get_PublishedYear() cil managed
{
    /* Code removed */
    L_0001: ldfld int32 Ch05.Book::<PublishedYear>k__BackingField /* It loads the value of the field <PublishedYear>k__BackingField */
    /* Code removed */
}
```

![images](img/9781430248606_Fig05-01.jpg)

***图 5-1.** C#中的变量声明*

## var 隐式类型局部变量

在 C#中，可以使用类型名后跟变量名再加`;`的方式来声明变量，如图 5-1 所示。然后 C#编译器就会知道变量的类型和名称。

声明变量需要类型名，这会告诉 CLR 根据类型名分配适当的内存，为该内存分配地址，并将其与变量名关联。这是.NET 中的显式变量声明，你也可以在程序中使用关键字`var`来定义变量。`var`关键字的使用示例如清单 5-8 所示。

***清单 5-8.** 使用 var 关键字的隐式类型声明*

```csharp
using System;

namespace Ch05
{
    class Program
    {
        static void Main(string[] args)
        {
            var person     = new Person                                  /* type of Person */
            {
                Name       = "A Person"
            };
            var personAge  = 30;                                         /* type of int */
            var authorOf   = "Expert C# 5.0: with the .NET 4.5 Framework"; /* type of string */

            Console.WriteLine("Name:{0}\nAge: {1}\nBook: {2}",
                            person.Name, personAge, authorOf);
        }
    }

    public class Person
    {
        public string Name
        {
            get;
            set;
        }
    }
}
```

该程序将产生以下输出：

```
Name: A Person
Age:  30
Book: Expert C# 5.0: with the .NET 4.5 Framework
```

在清单 5-8 中，`Program`类使用`var`关键字定义了三个变量——`person`、`personAge`和`authorOf`。让我们探究 CLR 如何处理`var`关键字。

### 运行时的 var

C#编译器从右侧表达式推断变量的类型。例如，`person`的类型从右侧表达式`new Person{….}`的类型推断而来，这使得`person`的类型为`Person`，同样地`personAge`为`int`，`authorOf`为`string`。

让我们通过检查清单 5-8 的反编译 IL 代码来进一步探究，如清单 5-9 所示。

***清单 5-9.** 清单 5-8 中 C#代码的 IL 代码*

```il
.method private hidebysig static void Main(string[] args) cil managed
{
    .entrypoint
    .maxstack 4
    .locals init (
        [0] class Ch05.Person person,
        [1] int32 personAge,
        [2] string authorOf,
        [3] class Ch05.Person <>g__initLocal0)
    L_0000: nop

    /* newobj instantiates an instance of the Person type onto the Heap.*/
    L_0001: newobj instance void Ch05.Person::.ctor()

    /* Stores the heap address reference of the Person object instantiated in L_0001 into the
     * Locals section of the stack at position 3.*/
    L_0006: stloc.3

    /* Loads the Person object <>g__initLocal0 */
    L_0007: ldloc.3
    L_0008: ldstr "A Person"

    /* Sets the value for the Name property of the Person object*/
    L_000d: callvirt instance void Ch05.Person::set_Name(string)
    L_0012: nop

    /* Loads the Person object <>g__initLocal0 */
    L_0013: ldloc.3

    /* The Person object (<>g__initLocal0) at the position 3 (Load in L_0013) will be stored
     * into the Locals section of the Main method stack at position 0.*/
    L_0014: stloc.0
    L_0015: ldc.i4.s 30
    L_0017: stloc.1
    L_0018: ldstr "Expert C# 5.0: with the .NET 4.5 Framework"
    L_001d: stloc.2
    L_001e: ldstr "Name:{0}\nAge:{1}\nBook: {2}"
    L_0023: ldloc.0

    /* get the Name property value of the Person object*/
    L_0024: callvirt instance string Ch05.Person::get_Name()
    L_0029: ldloc.1
    L_002a: box int32
    L_002f: ldloc.2
    L_0030: call void [mscorlib]System.Console::WriteLine(string, object, object, object)
    L_0035: nop
    L_0036: ret
}
```

C#编译器将`person`对象的类型设置为`Ch05.Person`，`personAge`设置为`int32`，`authorOf`设置为`string`。在清单 5-9 中，还定义了另一个变量`<>g__initLocal0`，类型为`Ch05.Person`。在`L_0001`中，`newobj`指令实例化了一个`Person`类型的实例并将其存储在位置 3 的局部变量（`<>g__initLocal0`）中，然后在`L_000d`中设置`Name`属性的值。在`L_0013`中，`<>g__initLocal0`对象将被存储到位置 0 的局部变量（`person`）中。C#编译器设置指令将值 30（`0x1E`）加载到`Main`方法局部区位置 1 的局部变量中（用于`personAge`）。最后，它设置指令将字符串字面量`"Expert C# 5.0: with the .NET 4.5 Framework"`加载到`Main`方法局部区位置`2`的局部变量`authorOf`中。

在 C#中，使用`var`关键字声明的变量是强类型的，编译器确保在执行前将它们关联到适当的类型。下面清单 5-10 中展示的近似 C#代码是清单 5-8 中`Main`方法编译后的代码，

***清单 5-10.** 清单 5-8 的编译器修改后代码*


```csharp
private static void Main(string[] args)
{
    Person <>g__initLocal0 = new Person {                                                /* change var to Person */
        Name            = "A Person"
    };
    Person person     = <>g__initLocal0;
    int personAge     = 30;                                                              /* change var to int */
    string authorOf   = "Expert C# 5.0: with the .NET 4.5 Framework";                    /* change var to string */

    Console.WriteLine("Name:{0}\nAge:{1}\nBook: {2}", person.Name, personAge, authorOf);
}
```

![images](img/9781430248606_Fig05-02.jpg)

**图 5-2.** *在栈和堆中用 var 声明的变量*

在清单 5-10 中，可以看到 C#编译器为使用`var`关键字声明变量的相关语句设置了适当的类型。在运行时，CLR 会像处理普通变量一样处理所有用`var`声明的变量，在栈和堆方面没有区别。让我们通过检查 CLR 在`Program`类中处理`var`关键字时的内存（栈和堆）状态来进一步探讨这一点，如清单 5-8 所示。

图 5-2 展示了`Main`方法的方法状态描述表的`LOCALS`部分包含了一个在堆上实例化的`Person`对象的堆引用，地址为`0x0175b9c0`；一个在堆上实例化的`string`对象，地址为`0x0175b93c`；以及一个`int`值`0x1e`（30）。

![images](img/9781430248606_Fig05-03.jpg)

**图 5-3.** *设计时隐式变量声明*

### 设计时的 var

在设计时，C#编译器会为那些用`var`声明的变量设置适当的类型。使用`var`关键字声明的变量将是一个强类型变量，并且 C#编译器在设计时也会设置其类型。图 5-3 展示了编译器如何为使用`var`关键字的变量设置类型。

## 匿名类型

匿名类型是一种声明类型的方式，该类型包含属性，但不包含任何功能。当你需要声明一个仅包含属性的类型时，可以使用匿名类型。使用匿名类型可以做以下几件事：

> *   只能为类型定义属性。
> *   属性的类型无需声明，因为它会在运行时从赋予的值推断。
> *   不能在匿名类型内部定义任何方法。
> *   一旦用值定义了类型，就无法更改属性的值。

清单 5-11 展示了一个已定义的匿名类型`anObjectOfAnonymousType`，它包含四个属性：`Name`、`Language`、`PublishedOn`和`Description`，并在声明时为其赋值。

**清单 5-11.** *匿名类型声明*

```csharp
using System;

namespace Ch05
{
    class Program
    {
        static void Main(string[] args)
        {
            /* Anonymous type definition*/
            var anObjectOfAnonymousType = new     
            {
                /* a string  type */
                Name                   = "Expert C# 5.0: with the .NET 4.5 Framework",    
                /* a string  type */
                Language     = "C#",
                /* a int  type */
                PublishedOn  = 2012,        
                /* a DescriptionAboutBook type */
                Description     = new DescriptionAboutBook("This book is about C#")    
            };

            Console.WriteLine("{0}\n{1}\n{2}\n{3}",
                anObjectOfAnonymousType.Name,
                anObjectOfAnonymousType.Language,
                anObjectOfAnonymousType.PublishedOn,
                anObjectOfAnonymousType.Description.Description);
        }
    }
    public class DescriptionAboutBook
    {
        public DescriptionAboutBook(string data)
        {
            Description = data;
        }
        public string Description { get; set; }
    }
}
```

此程序产生以下输出：

```
Expert C# 5.0: with the .NET 4.5 Framework
C#
2012
This book is about C#
```

这个`anObjectOfAnonymousType`对象将持有一个匿名类型的对象，该对象具有的属性及其关联值如表 5-1 所示。

![images](img/tab_5_1.jpg)

当 C#编译器遇到清单 5-11 中所示的代码时，它会执行以下操作：

> *   定义一个新类型，该类型封装了`Name`、`Language`、`PublishedOn`和`Description`字段。
> *   创建该类型的一个实例，并将其存储到变量`anObjectOfAnonymousType`中。
> *   然后，`Main`方法中的其余代码就可以通过这个`anObjectOfAnonymousType`对象访问存储在该匿名类型字段中的值。

`<>f__AnonymousType0`接受四个泛型类型：

`<Name>j__TPar`
`<Language>j__TPar`
`<PublishedOn>j__TPar`
`<Description>j__TPar>`

`<>f__AnonymousType0`类还基于上述类型定义了四个字段，如表 5-2 所示。

![images](img/tab_5_2.jpg)

这个`<>f__AnonymousType0`类有一个构造函数，它接收四个参数：`Name`、`Language`、`PublishedOn`和`Description`，类型分别为`<Name>j__TPar`、`<Language>j__TPar`、`<PublishedOn>j__TPar`和`<Description>j__TPar>`，这些参数将用于初始化`<>f__AnonymousType0`类的`<Name>i__Field`、`<Language>i__Field`、`<PublishedOn>i__Field`和`<Description>i__Field`字段。
```


`<Name>j__TPar`、`<Language>j__TPar`、`<PublishedOn>j__TPar` 和 `<Description>j__TPar>` 这些类型的实际类型将由 `<>f__AnonymousType0` 匿名类型的消费者提供。这些匿名类型的消费者只能从此类型实例中读取字段的值，因为该匿名类型的属性被定义为只读（即仅定义了字段的 get 方法）。清单 5-12 展示了清单 5-11 中定义的匿名类型的反编译 IL 代码。

## 清单 5-12. `<>f__AnonymousType0` 类型的反编译代码

```il
.class private auto ansi sealed beforefieldinit <>f__AnonymousType0<
    <Name>j__TPar,                            /* 名称的泛型类型 */
    <Language>j__TPar,                        /* 语言的泛型类型 */
    <PublishedOn>j__TPar,                     /* 发布日期的泛型类型 */
    <Description>j__TPar>                     /* 描述的泛型类型 */
    extends [mscorlib]System.Object
{
   /* 构造函数 */
   .method public hidebysig specialname rtspecialname instance void .ctor
        (!<Name>j__TPar          Name,         /* 名称类型为 !<Name>j__TPar */
        !<Language>j__TPar       Language,     /* 语言类型为 !<Language>j__TPar */
        !<PublishedOn>j__TPar     PublishedOn,  /* 发布日期的类型为 !<PublishedOn>j__TPar */
        !<Description>j__TPar    Description)  /* 描述的类型为 !<Description>j__TPar */
        cil managed              { /* 代码已省略 */    }

    .property instance !<Description>j__TPar Description
    { .get instance !<Description>j__TPar  <>f__AnonymousType0'4::get_Description() }

    .property instance !<Language>j__TPar        Language
    { .get instance !<Language>j__TPar           <>f__AnonymousType0'4::get_Language() }

    .property instance !<Name>j__TPar            Name
    { .get instance !<Name>j__TPar               <>f__AnonymousType0'4::get_Name() }

    .property instance !<PublishedOn>j__TPar PublishedOn
    { .get instance !<PublishedOn>j__TPar        <>f__AnonymousType0'4::get_PublishedOn() }

.field private initonly !<Description>j__TPar Description>i__Field         { /* 代码已省略 */ }
.field private initonly !<Language>j__TPar     <Language>i__Field          { /* 代码已省略 */ }
.field private initonly !<Name>j__TPar         <Name>i__Field              { /* 代码已省略 */ }
.field private initonly !<PublishedOn>j__TPar   PublishedOn>i__Field       { /* 代码已省略 */ }
}
```

`<>f__AnonymousType0` 类定义了用于访问此匿名类型字段的 get 方法，但该类没有任何 set 方法。因此，字段或属性的值无法被更改（即只读）。此匿名类型的调用者，即清单 5-13 中 `Program` 类的 `Main` 方法，在 `L_001a` 处通过传递 `<>f__AnonymousType0` 类型名称及关联的泛型参数类型（例如：`<Name>j__TPar` 对应 `string`，`<Language>j__TPar` 对应 `string`，`<PublishedOn>j__TPar` 对应 `int32`，`<Description>j__TPar` 对应 `Ch05.DescriptionAboutBook`）来调用 `newobj` IL 指令。

在清单 5-13 的 `Main` 方法中，从 `L_0001` 到 `L_0015` 的指令初始化了相关数据，以创建 `<>f__AnonymousType0` 类型的实例。

## 清单 5-13. 来自清单 5-11 的 `Main` 方法的反编译 IL 代码

```il
.class private auto ansi beforefieldinit Program extends [mscorlib]System.Object
{
    .method public hidebysig specialname rtspecialname instance void .ctor() cil managed
    {
        /* 代码已省略 */
    }
    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 5
        .locals init (
            [0] class <>f__AnonymousType0'4
                 <string,                           /* 用于 <Name>j__TPar 的类型 */
                  string,                           /* 用于 <Language>j__TPar 的类型 */
                  int32,                            /* 用于 <PublishedOn>j__TPar 的类型 */
                  class Ch05.DescriptionAboutBook>  /* 用于 <Description>j__TPar 的类型 */
                                                     anObjectOfAnonymousType,
            [1] object[] CS$0$0000)

        L_0000: nop
        L_0001: ldstr "Expert C# 5.0: with the .NET 4.5 Framework"
        L_0006: ldstr "C#"
        L_000b: ldc.i4 0x7dc
        L_0010: ldstr "This book is about C#"
        L_0015: newobj instance void Ch05.DescriptionAboutBook::.ctor(string)

        /* 实例化一个 <>f__AnonymousType0'4 类型的实例 */
        L_001a: newobj instance void <>f__AnonymousType0'4
<string, /* 用于 <Name>j__TPar 的类型 */
                string,                            /* 用于 <Language>j__TPar 的类型 */
                int32,                             /* 用于 <PublishedOn>j__TPar 的类型 */
                class Ch05.DescriptionAboutBook>   /* 用于 <Description>j__TPar 的类型 */
                                                   ::.ctor(!0, !1, !2, !3)
        L_001f: stloc.0
        L_0020: ldstr "{0}\n{1}\n{2}\n{3}"
        L_0025: ldc.i4.4
        L_0026: newarr object
        L_002b: stloc.1
        L_002c: ldloc.1
        L_002d: ldc.i4.0

        /* 加载存储在局部变量区位置 0 处的 <>f__AnonymousType0'4 类型的实例 */
        L_002e: ldloc.0

        /* 从 <>f__AnonymousType0'4 类型的实例中读取字段值 */
        L_002f: callvirt instance !0 <>f__AnonymousType0'4
                <string,                         /* 用于 <Name>j__TPar 的类型 */
                string,                          /* 用于 <Language>j__TPar 的类型 */
                int32,                           /* 用于 <PublishedOn>j__TPar 的类型 */
                class Ch05.DescriptionAboutBook> /* 用于 <Description>j__TPar 的类型 */
                                                  ::get_Name()
        L_0034: stelem.ref
        L_0035: ldloc.1
        L_0036: ldc.i4.1

        /* 加载存储在局部变量区位置 0 处的 <>f__AnonymousType0'4 类型的实例 */
        L_0037: ldloc.0

        /* 从 <>f__AnonymousType0'4 类型的实例中读取字段值 */
        L_0038: callvirt instance !1 <>f__AnonymousType0'4
                <string,                          /* 用于 <Name>j__TPar 的类型 */
                string,                           /* 用于 <Language>j__TPar 的类型 */
                int32,                            /* 用于 <PublishedOn>j__TPar 的类型 */
                class Ch05.DescriptionAboutBook>  /* 用于 <Description>j__TPar 的类型 */
                                                  ::get_Language()
        L_003d: stelem.ref
        L_003e: ldloc.1
        L_003f: ldc.i4.2

        /* 加载存储在局部变量区位置 0 处的 <>f__AnonymousType0'4 类型的实例 */
        L_0040: ldloc.0
```



```il
/* 从 <>f__AnonymousType0'4 类型的实例中读取字段值 */
        L_0041: callvirt instance !2 <>f__AnonymousType0'4
                <string,                         /* <Name>j__TPar 的类型 */
                string,                          /* <Language>j__TPar 的类型 */
                int32,                           /* <PublishedOn>j__TPar 的类型 */
                class Ch05.DescriptionAboutBook>  /* <Description>j__TPar 的类型 */
                ::get_PublishedOn()
        L_0046: box int32
        L_004b: stelem.ref
        L_004c: ldloc.1
        L_004d: ldc.i4.3

       /* 加载存储在 Locals 段位置 0 的 <>f__AnonymousType0'4 类型实例 */
        L_004e: ldloc.0

/* 从 <>f__AnonymousType0'4 类型的实例中读取字段值 */
        L_004f: callvirt instance !3 <>f__AnonymousType0'4
                <string,                           /* <Name>j__TPar 的类型 */
                string,                            /* <Language>j__TPar 的类型 */
                int32,                             /* <PublishedOn>j__TPar 的类型 */
                class Ch05.DescriptionAboutBook>   /* <Description>j__TPar 的类型 */
                ::get_Description()
        L_0054: callvirt instance string Ch05.DescriptionAboutBook::get_Description()
        L_0059: stelem.ref
        L_005a: ldloc.1
        L_005b: call void [mscorlib]System.Console::WriteLine(string, object[])
        L_0060: nop
        L_0061: ret
    }
}
```

剩余的 IL 代码将访问这个 `<>f__AnonymousType0` 类型的实例，并访问相关属性，例如：

> *   `L_002e` 处的指令 `ldloc.0` 将存储在位置 0 的局部变量（即 `anObjectOfAnonymousType`）加载到计算栈上。
> *   在接下来的 IL 指令 `L_002f` 中，将调用 `DescriptionAboutBook` 类型的 `get_Name` 方法，以获取 `DescriptionAboutBook` 类型的 `Name` 字段的值。

从 `L_0037` 到 `L_0054` 的代码用于获取不同字段的值。最后，该值将作为输出显示在控制台上。

正如你之前所见，匿名类型属性的值是只读的，你可以在定义匿名类型时为其不同属性指定值，但在实例化之后无法更改属性的值。匿名类型的属性只实现了 get 方法，因此实例化后无法更改其值。当你通过添加 清单 5-14 所示的代码行来更新实例化匿名类型中的 `Name` 字段，从而编译清单 5-11 时，C# 编译器会显示一条错误消息。

***清单 5-14.** 修改匿名类型的 Name 属性*

```csharp
anObjectOfAnonymousType.Name = "Try to add new name";
```

当你尝试为匿名类型的 `Name` 属性赋新值时，C# 编译器会引发以下错误：

```
Error    1    Property or indexer 'AnonymousType#1.Name' cannot be assigned to -- it is read only
```

## 小结

在本章中，我们探讨了 C# 编译器如何在幕后实现自动属性。你还学习了使用 `var` 关键字的隐式类型局部变量以及匿名类型。在下一章中，你将学习 C# 中的 `enum`。

## 第 6 章

![images](img/3squ.jpg)

## 枚举

本章将讨论 C# 语言的一个优秀特性：枚举类型（简称 enum）。我将向你展示 .NET 框架中如何定义枚举类型，如何从枚举中获取符号名称和值，以及枚举在 C# 中的解析方式。

## 枚举与 .NET

C# 中的 `Enum` 是一种类型，它是一组符号名称和值（由你或 C# 编译器指定）的配对。例如：

```csharp
public enum Planets
{
    Sun = 0,
    Earth,
}
```

或者使用显式类型：

```csharp
public enum Planets : int        /* int 是底层类型，C# 编译器将使用它来为每个符号名称（如 Sun、Earth）设置值 */
{
    Sun = 0,
    Earth,
}
```

你也可以像下面这样定义，这是声明枚举最常用的方式：

```csharp
public enum Planets
{
    Sun,                         /* C# 编译器设置值 */
    Earth,
}
```

`Planets` 是一个 `Enum` 类型，包含两个符号名称——`Sun` 和 `Earth`——值分别为 0（已指定）和 1（由 C# 编译器分配）。你可以像下面这个例子一样使用这个 `Planets` `Enum`：

```csharp
Planets whereYouLive = Planets.Earth;             /* 将 Earth 赋给 whereYouLive 变量 */
bool liveInEarth = whereYouLive == Planets.Earth; /* 结果为 true */
```

枚举类型派生自 `System.Enum`，如图 6-1 所示。

![images](img/9781430248606_Fig06-01.jpg)

***图 6-1.** .NET 中的枚举*

`Enum` 类型定义在 `mscorlib.dll`（位于 `C:\WINDOWS\Microsoft.NET\Framework\v4.0.30319\mscorlib.dll`）的 `System` 命名空间中，它派生自 `System.ValueType`，如图 6-2 所示。

![images](img/9781430248606_Fig06-02.jpg)

***图 6-2.** .NET Framework 中的 System.Enum*

`Enum` 的类定义如下：

```csharp
public abstract class Enum : ValueType, IComparable, IFormattable, IConvertible
```

清单 6-1 展示了一个枚举示例，说明 .NET 如何处理 `Enum` 类型。

***清单 6-1.** Planets 枚举示例*

```csharp
namespace Ch06
{
    class Program
    {
        public enum Planets
        {
            Sun = 0,            /* 否则编译器会分配默认值 */
            Mercury,            /* C# 编译器将分配 1 */
            Venus,              /* C# 编译器将分配 2 */
            Earth,              /* C# 编译器将分配 3 */
            Mars,               /* C# 编译器将分配 4 */
            Jupiter,            /* C# 编译器将分配 5 */
            Saturn,             /* C# 编译器将分配 6 */
            Uranus,             /* C# 编译器将分配 7 */
            Neptune             /* C# 编译器将分配 8 */
        }

        static void Main(string[] args)
        {
            Planets planets = new Planets();
            planets = Planets.Earth;
        }
    }
}
```

在清单 6-1 中，定义了一个 `Enum` 类型 `Planets`，它包含九个符号名称，第一个项的初始值为 0。你不需要显式设置枚举项的初始值；C# 编译器可以帮你完成。清单 6-1 编译后，由于第一个项的初始值已经给出，C# 编译器将为 `Planets` `Enum` 中的其余项分配值。清单 6-2 展示了清单 6-1 反编译后的 IL 代码（使用 .Net Reflector 工具反编译），显示了 C# 编译器如何将枚举的每个项设为 `static` 并为其赋值。

***清单 6-2.** Planets 枚举反编译后的 IL 代码*



```
.class auto ansi sealed nested public Planets
    extends [mscorlib]System.Enum
{
    .field public static literal valuetype Ch06.Program/Planets Sun                 = int32(0)
    .field public static literal valuetype Ch06.Program/Planets Mercury             = int32(1)
    .field public static literal valuetype Ch06.Program/Planets Venus               = int32(2)
    .field public static literal valuetype Ch06.Program/Planets Earth               = int32(3)
    .field public static literal valuetype Ch06.Program/Planets Mars                = int32(4)
    .field public static literal valuetype Ch06.Program/Planets Jupiter             = int32(5)
    .field public static literal valuetype Ch06.Program/Planets Saturn              = int32(6)
    .field public static literal valuetype Ch06.Program/Planets Uranus              = int32(7)
    .field public static literal valuetype Ch06.Program/Planets Neptune             = int32(8)
    .field public specialname rtspecialname int32 value__
}
```

从清单 6-2 中可以看出，`Planets`枚举派生自`System.Enum`类，编译器为枚举中的每个项分配了一个`int32`类型的值（C#编译器给出的默认类型），该值从 0 开始递增，除非另有定义，如清单 6-3 所示。

*清单 6-3. 为枚举项分配的值*

```
public enum Planets
{
    Sun        = 10,       /* C# compiler will assign 10 */
    Mercury    = 12,       /* C# compiler will assign 12 */
    Venus      = 14,       /* C# compiler will assign 14 */
    Earth      = 16,       /* C# compiler will assign 16 */
    Mars       = 20,       /* C# compiler will assign 20 */
    Jupiter    = 24,       /* C# compiler will assign 24 */
    Saturn     = 32,       /* C# compiler will assign 32 */
    Uranus     = 16,       /* C# compiler will assign 16 */
    Neptune    = 99        /* C# compiler will assign 99 */
}
```

我们使用.Net Reflector 工具反编译清单 6-3，可以看到 C#编译器为每个`Enum`项分配了给定的值，如清单 6-4 所示。例如，Sun 为 10，Mercury 为 12，依此类推。除非应用程序需要，否则无需为枚举项设置值。

*清单 6-4. 使用.Net Reflector 工具反编译清单 6-3 得到的 IL 代码*

```
.class auto ansi sealed nested public Planets
    extends [mscorlib]System.Enum
{
    .field public static literal valuetype Ch06.Program/Planets Sun                 = int32(10)
    .field public static literal valuetype Ch06.Program/Planets Mercury             = int32(12)
    .field public static literal valuetype Ch06.Program/Planets Venus               = int32(14)
    .field public static literal valuetype Ch06.Program/Planets Earth               = int32(0x10)
    .field public static literal valuetype Ch06.Program/Planets Mars                = int32(20)
    .field public static literal valuetype Ch06.Program/Planets Jupiter             = int32(0x18)
    .field public static literal valuetype Ch06.Program/Planets Saturn              = int32(0x20)
    .field public static literal valuetype Ch06.Program/Planets Uranus              = int32(0x10)
    .field public static literal valuetype Ch06.Program/Planets Neptune             = int32(0x63)
    .field public specialname rtspecialname int32 value__
}
```

如果深入研究枚举，你会发现：

> *   C#编译器将给定的`Enum`值添加到可执行文件的元数据信息的`Constant`节中。`Constant`节中的每个常量项都将与元数据信息的`Blob`节相关联，如图 6-3 所示。例如，`Constant`节的第一行（1）指向`Blob`节的`blob#1b`；第二行（2）指向`Blob`节的`blob#20`，依此类推。
> *   每个 blob 项将包含枚举项的值，例如，blob 项`1b`包含`0x0a`，即 Sun 的十进制 10；blob 项`20`包含`0x0c`，即 Mercury 的十进制 12；依此类推。

图 6-3 展示了与清单 6-3 中定义的`Enum`相关的 C#枚举的元数据信息。

![图片](img/9781430248606_Fig06-03.jpg)

*图 6-3. 元数据信息中的枚举值*


## 如何从枚举中获取名称和值

定义枚举时，你可能需要获取枚举中定义的所有名称或值。代码清单 6-5 中的程序展示了如何从枚举中获取所有名称。

*代码清单 6-5. 获取枚举的名称*

```
using System;
using System.Linq;

namespace Ch06
{
    class Program
    {
        public enum Planets
        {
            Sun = 0,           /* Otherwise compiler will assign default value  */
            Mercury,           /* compiler will assign 1  */
            Venus,             /* compiler will assign 2  */
            Earth,             /* compiler will assign 3  */
            Mars,              /* compiler will assign 4  */
            Jupiter,           /* compiler will assign 5  */
            Saturn,            /* compiler will assign 6  */
            Uranus,            /* compiler will assign 7  */
            Neptune            /* compiler will assign 8  */
        }

        static void Main(string[] args)
        {
            Enum.GetNames(typeof(Planets)).ToList().ForEach(name => Console.Write(name + "\t"));
        }
    }
}
```

代码清单 6-5 中的程序将生成以下输出：

```
Sun     Mercury Venus   Earth   Mars    Jupiter Saturn  Uranus  Neptune
```

让我们来了解一下 `GetNames` 在 C# 内部是如何工作的。

第一步是 `GetNames` 方法内部调用 `RuntimeType` 类的 `GetEnumNames` 方法：

```
.method public hidebysig static string[] GetNames(class System.Type enumType) cil managed
{
/* Code removed */
    L_0015: callvirt instance string[] System.Type::GetEnumNames()
    L_001a: ret
}
```

此外，`GetEnumNames` 方法内部调用 `InternalGetNames` 方法，从给定的 `Enum` 中检索名称，并将其作为 `string` 数组返回，如下面的 `GetEnumNames` 方法实现所示：

```
public override string[] GetEnumNames()
{
string[] names = Enum.InternalGetNames(this); /* Get all the symbolic names define in the
given Enum. */
    string[] destinationArray = new string[names.Length];
    Array.Copy(names, destinationArray, names.Length);
    return destinationArray;
}
```

`InternalGetNames` 方法调用 `GetHashEntry` 方法来获取数据。该方法将所有名称及其关联值封装到一个 `HashEntry` 对象中。`HashEntry` 类已在 `Enum` 类中定义，如图 6-4 所示。

![images](img/9781430248606_Fig06-04.jpg)

*图 6-4. Enum 的 HashEntry 类*

`HashEntry` 类的实现如下：

```
private class HashEntry
{
    public string[] names;         /* Used to hold the Symbolic name defined in a Enum */
    public ulong[] values;         /* Used to hold the associate values for the symbolic names
* defined in a Enum */

    public HashEntry(string[] names, ulong[] values)
    {
        this.names = names;
        this.values = values;
    }
}
```

`GetHashEntry` 方法的实现如下：

```
private static HashEntry GetHashEntry(RuntimeType enumType)
{
    HashEntry entry = (HashEntry) fieldInfoHash[enumType];
/*Code removed*/
    ulong[] o = null;
    string[] strArray = null;
    GetEnumValues(
        enumType.GetTypeHandleInternal(),
        JitHelpers.GetObjectHandleOnStack<ulong[]>(ref o),
        JitHelpers.GetObjectHandleOnStack<string[]>(ref strArray));
    entry = new HashEntry(strArray, o);
    fieldInfoHash[enumType] = entry;
    return entry;
}
```

`GetHashEntry` 方法返回 `HashEntry` 的实例，其中包含符号名称和值。最后，`GetEnumNames` 方法从 `HashEntry` 对象返回名称数组。

代码清单 6-6 展示了 代码清单 6-5 经过修改后仅从给定的 `Enum` 中获取值。

*代码清单 6-6. 从枚举中获取值*

```
using System;
using System.Linq;

namespace Ch06
{
    class Program
    {
        public enum Planets
        {
            Sun = 0,           /* Otherwise compiler will assign default value */
            Mercury,           /* compiler will assign 1 */
            Venus,             /* compiler will assign 2 */
            Earth,             /* compiler will assign 3 */
            Mars,              /* compiler will assign 4 */
            Jupiter,           /* compiler will assign 5 */
            Saturn,            /* compiler will assign 6 */
            Uranus,            /* compiler will assign 7 */
            Neptune            /* compiler will assign 8 */
        }

        static void Main(string[] args)
        {
            Enum.GetValues(typeof(Planets)).Cast<int>().ToList().ForEach(
        name => Console.Write(name + "\t"));
        }
    }
}
```

该程序将生成以下输出：

```
0       1       2       3       4       5       6       7       8
```

CLR 将调用 `Enum` 类的 `GetValues` 方法，以从给定的 `Enum` 中检索所有值。`GetValues` 的实现如下所示：

```
public static Array GetValues(Type enumType)
{
  return enumType.GetEnumValues();
}
```

`GetValues` 方法调用 `RuntimeType` 类的 `GetEnumValues` 方法。在内部，这个 `GetEnumValues` 方法会调用 `Enum` 类的 `InternalGetValues` 方法。`InternalGetValues` 将以与上述 `GetNames` 方法相同的方式调用 `GetHashEntry` 方法，不同之处在于，该方法返回的是 `values` 而不是 `names`，这些值来自 `GetEnumValues` 方法返回的 `HashEntry` 实例。

## 确定某个项是否已定义

在许多情况下，我们需要查明某个特定项是否已在枚举类型中定义。例如，代码清单 6-7 中的代码展示了 `Planets` 枚举中定义了 `Jupiter`。

***代码清单 6-7.** 从枚举中查找项*

```csharp
using System;
using System.Linq;

namespace Ch06
{
    class Program
    {
        public enum Planets
        {
            Sun = 0,           /* 否则编译器将分配默认值 */
            Mercury,           /* 编译器分配 1 */
            Venus,             /* 编译器分配 2 */
            Earth,             /* 编译器分配 3 */
            Mars,              /* 编译器分配 4 */
            Jupiter,           /* 编译器分配 5 */
            Saturn,            /* 编译器分配 6 */
            Uranus,            /* 编译器分配 7 */
            Neptune            /* 编译器分配 8 */
        }

        static void Main(string[] args)
        {
            string enumItemToFind = "Jupiter";
            Console.WriteLine(
                "Is {0}, has been defined in the Planets enum? {1}",
                enumItemToFind,
                Enum.IsDefined(typeof(Planets), enumItemToFind));
        }
    }
}
```

该程序将产生以下输出：

```
Is Jupiter, has been defined in the Planets enum? True
```

让我们来了解 C# 中这个 `IsDefined` 方法是如何工作的。

`IsDefined` 方法调用了 `RuntimeType` 类的 `IsEnumDefined` 方法：

```csharp
public static bool IsDefined(Type enumType, object value)
{
    return enumType.IsEnumDefined(value);
}
```

接着，`IsDefined` 方法会调用 `Enum` 类中的 `InternalGetNames` 方法。`InternalGetNames` 方法将返回给定枚举中定义的所有名称，然后 CLR 利用 `Array` 类的 `IndexOf` 方法，判断指定的项（`IsDefined` 方法的输入）是否已在目标枚举中定义。`IsEnumDefined` 方法的实现如下所示：

```csharp
public override bool IsEnumDefined(object value)
{
    /* 代码已省略 */
    return (Array.IndexOf<object>
                  (Enum.InternalGetNames(this),         /* 返回枚举中的所有名称 */
                  value) >= 0);
    /* IndexOf 将根据枚举的名称查找值（名称） */
    /* 代码已省略 */
}
```

如果你希望基于值而非名称来查找项，例如：

`Enum.IsDefined(typeof(Planets), Planets.Neptune) /* Planets.Neptune 表示 9 */`

CLR 将依据以下代码查找该项：

```csharp
public override bool IsEnumDefined(object value)
{
    /* 代码已省略 */
    ulong[] values = Enum.InternalGetValues(this);
    ulong num = Enum.ToUInt64(value);
    return (Array.BinarySearch<ulong>(values, num) >= 0);
}
```

## 解析

代码清单 6-8 给出了一个示例，帮助我们理解 CLR 如何处理枚举解析。

***代码清单 6-8.** 将项解析为枚举*

```csharp
using System;
using System.Linq;

namespace Ch06
{
    class Program
    {
        public enum Planets
        {
            Sun = 0,           /* 否则编译器将分配默认值 */
            Mercury,           /* 编译器分配 1 */
            Venus,             /* 编译器分配 2 */
            Earth,             /* 编译器分配 3 */
            Mars,              /* 编译器分配 4 */
            Jupiter,           /* 编译器分配 5 */
            Saturn,            /* 编译器分配 6 */
            Uranus,            /* 编译器分配 7 */
            Neptune            /* 编译器分配 8 */
        }

        static void Main(string[] args)
        {
            string enumItemToFind = "Jupiter";
            Planets result;
            bool isParsable = Enum.TryParse<Planets>(enumItemToFind, true, out result);
        }
    }
}
```

代码清单 6-8 中的代码尝试判断 `enumItemToFind` 是否能被解析为 `Planets` 枚举，并将解析后的枚举值返回给 `result`。如果解析操作成功，CLR 会将相应的枚举项返回给 `result`；否则，它将返回枚举中的默认项（值为 0 的项或值最小的项）作为结果。在 代码清单 6-8 中，若解析成功则 `result` 将包含 `Jupiter`，否则将是 `Sun`，因为 `Sun` 是 `Planets` 枚举的默认项。让我们来了解其工作机制。

为了执行解析操作，CLR 会调用 `Enum` 类的 `TryParse` 方法。该方法将初始化一个 `EnumResult` 结构体的实例，如图 6-5 所示。请注意，在 `ildasm.exe` 工具中勾选“显示成员类型”选项时，你可以看到此视图。

![images](img/9781430248606_Fig06-05.jpg)

***图 6-5.** System.Enum 中的 EnumResult 结构体*

在 `TryParse` 方法中，CLR 会带着 `EnumResult` 结构体的实例调用 `TryParseEnum` 方法。CLR 将给定的项解析为枚举，将结果包装到 `EnumResult` 对象中，并将该实例回传给 `TryParse` 方法。`EnumResult` 对象会持有相应的枚举值，并返回布尔值给调用方，如下方 `TryParse` 方法的实现所示：

```csharp
public static bool TryParse<TEnum>(string value, bool ignoreCase, out TEnum result)
    where TEnum : struct
{
    bool flag;
    result = default(TEnum);
    EnumResult parseResult = new EnumResult();
    parseResult.Init(false);
    if (flag = TryParseEnum(typeof(TEnum), value, ignoreCase, ref parseResult))
    {
        result = (TEnum)parseResult.parsedEnum;
    }
    return flag;
}
```

## 小结

在本章中，我们学习了枚举类型是强类型的。例如，如果一个方法需要 `Planets.Neptune` 类型的值，而你传入了 `Universe` 枚举类型，C# 编译器会抛出编译错误。枚举类型使程序更易于编写、阅读和维护，而不是在程序中使用硬编码的值。我们还学习了 C# 编译器如何处理枚举，如何从枚举中获取值和名称，以及 CLR 如何解析枚举。下一章中，你将探索 C# 中的 `delegate`。

## 第七章

![images](img/3squ.jpg)

## 委托

本章将讨论委托。首先，我们将比较 C# 委托与 C 语言中的函数指针，这能让你初步了解 C 语言函数指针与 .NET 中 `delegate` 的相似之处。这也有助于建立关于函数指针的背景知识，帮助你理解委托的内部工作机制。最后，通过分析 C# 编译器如何处理 `Func` 和 `Action` 委托，你将探索 .NET 中的泛型委托，如 `Func` 和 `Action`。


## 理解委托

在 .NET 中，`delegate`（委托）定义了一种引用类型，可用于封装具有特定签名的方法（例如静态方法或实例方法）。当声明一个委托类型的变量时，CLR 会在其中存储一个方法指针作为其值，通过该委托类型变量，即可在适当位置调用所分配的方法。CLR 在后台为委托类型维护方法指针，因此在深入探讨委托的工作机制之前，我们先回顾一下指针的概念。

*指针*不过是存储在变量中的内存地址，它指向该地址所对应的值，也可用于指向某个方法。指针的本质是通过程序中的 `&` 和 `*` 符号访问变量或函数的地址，从而获取或更新其值。

指针可以保存变量的内存位置，例如：

变量指针（VP）= 将内存位置 P 存储在变量 V 中，则 V 称为 P 的指针，或者说 V 指向 P

它也可以将函数或方法的位置作为值保存。函数指针的声明语法如下：

`函数指针（FP）= 返回类型 ( *函数指针名称 ) (输入类型)`

该函数指针保存一个函数的地址，该函数的签名必须与定义为 `FP` 的函数指针签名匹配。当它保存变量位置（定义为 `VP`）时，可称为变量指针；当它保存函数位置时，可称为函数或方法指针。图 7-1 演示了变量指针和函数指针。

![images](img/9781430248606_Fig07-01.jpg)

***图 7-1.** 指针与内存位置*

为了进一步探究变量指针和函数指针，我们来看 代码清单 7-1 中的代码。该代码使用 C 语言声明了一个变量指针和一个函数指针，用以描述变量和函数的指针概念。

***代码清单 7-1.** C 语言中函数指针的示例*

```c
#include "stdafx.h"

int addition( int a )
{
       return a+10;
}

int pointerTest( int* a )
{
       *a=100;                     /* 改变指针变量 a 所指向的值 */
       return *a;                  /* 返回指针变量 a 所指向的值 */
}

int _tmain(int argc, _TCHAR* argv[])
{
       int aVariable =10;                       /* 声明一个 int 类型的变量 aVariable */
       printf("%d\n", pointerTest(&aVariable)); /* 将 aVariable 的地址传递给 pointerTest 函数 */
       int (*functionPointerInC)(int);          /* 声明一个接受 int 并返回 int 的函数指针 */
       functionPointerInC = &addition;          /* 将一个函数的地址赋给函数指针 */
       printf("%d",(*functionPointerInC)(1) );  /* 调用函数指针 */
       return 0;
}
```

该程序将产生以下输出：

在 代码清单 7-1 中，三个函数：`addition`（接受一个输入）、`pointerTest`（接受一个变量指针作为输入）和 `_tmain`（接受两个输入）执行程序。在 `_tmain` 方法中，声明了一个名为 `aVariable` 的 `int` 类型变量，其值为 10，并通过传递 `aVariable` 变量的地址来调用 `pointerTest` 函数。

`addition` 方法用于为函数指针 `functionPointerInC` 赋值：将 `addition` 函数的地址（`&addition` 表示 `addition` 函数的地址或位置）赋给它。

在运行时，`_tmain` 和 `pointerTest` 方法中变量 `aVariable` 的内容（值）和地址（位置）将如表 7-1 所示。

![Images](img/tab_7_1.jpg)

与变量指针 a 类似，`functionPointerInC` 在运行时会保存 `addition` 方法的地址作为其值，如表 7-2 所示。

![Images](img/tab_7_2.jpg)

![images](img/square.jpg) **注意：** 在你的环境中执行代码清单 7-1 时，地址会有所不同。

### 使用委托封装内存处理

从上述讨论和 C 代码中，你看到了在使用函数指针时需要如何处理内存地址。在 .NET 中，C# 引入了一种新方式，以面向对象的方式封装方法指针的所有内存处理，这就是 `delegate`（委托）。委托在概念上类似于前面描述的 C/C++ 中的函数指针，但它更易于使用，并且提供了类型安全性。

代码清单 7-2 提供了一个示例，帮助你理解委托。`DelegateOfTheCalculator` 被声明为委托类型，用于存储一个接受两个输入并返回 `int` 类型的方法。在 `DelegateHandler` 方法中，实例化了一个 `DelegateOfTheCalculator` 类型的实例，并为其分配了 `Add` 方法，此外还向 `delegateOfTheCalculator` 添加了 `Sub` 方法，之后再将其移除。

***代码清单 7-2.** C# 中委托的示例*

```csharp
using System;

namespace Ch07
{
    class Program
    {
        /* 声明一个委托类型。 */
        delegate int DelegateOfTheCalculator(int a, int b);

        static void Main(string[] args)
        {
            DelegateHandler();
        }

        static void DelegateHandler()
        {
            StandardCalculator standardCalculator = new StandardCalculator();

            DelegateOfTheCalculator delegateOfTheCalculator =
                                    new DelegateOfTheCalculator(standardCalculator.Add);
            delegateOfTheCalculator += standardCalculator.Sub;
            delegateOfTheCalculator -= standardCalculator.Sub;

            /* 执行 Add 方法 */
            Console.WriteLine("Sum of a and b is:{0}", delegateOfTheCalculator(10, 10));
        }
    }

    public class StandardCalculator
    {
        public int Add(int a, int b) { return a + b; }
        public int Sub(int a, int b) { return a > b ? a - b : 0; }
        public int Mul(int a, int b) { return a * b; }
    }
}
```

该程序将产生以下输出：

Sum of a and b is:20

在 代码清单 7-2 中，你可以看到与 代码清单 7-1 所示的函数指针相比，委托使得方法的访问更加容易。你还可以将多个方法添加到一个委托类型中，或者从委托中移除多个方法，而无需处理任何指针函数。下一节将进一步探讨 .NET 中的委托。


### .NET 中的委托

`Delegate` 和 `MulticastDelegate` 类定义在 `mscorlib.dll` 程序集中，如图 7-2 所示，它们负责处理 C# 中的底层函数指针。

![images](img/9781430248606_Fig07-02.jpg)

***图 7-2.** .NET 中的 Delegate 和 MulticastDelegate 类*

`MulticastDelegate` 类封装了分配给它的方法，并提供执行这些存储在 `MulticastDelegate` 类中的方法的功能。`Delegate` 和 `MulticastDelegate` 类的声明如代码清单 7-3 所示。

***代码清单 7-3.** IL 中的 MulticastDelegate 和 Delegate 类定义*

```
.class public abstract auto ansi serializable beforefieldinit MulticastDelegate
    extends System.Delegate
{
/* 代码已省略 */
    .field private     native int     _invocationCount
    .field private     object         _invocationList
}

.class public abstract auto ansi serializable beforefieldinit Delegate
    extends System.Object
    implements System.ICloneable, System.Runtime.Serialization.ISerializable
{
/* 代码已省略 */
    .field assembly     object         _methodBase
    .field assembly     native int     _methodPtr           { /* 代码已省略 */ }
    .field assembly     native int     _methodPtrAux        { /* 代码已省略 */ }
    .field assembly     object         _target              { /* 代码已省略 */ }
}
```

#### 字段

表 7-3 描述了 `Delegate` 和 `MulticastDelegate` 类中使用的重要字段。

![Images](img/tab_7_3.jpg)

### 委托的内部工作机制

当 C# 编译器编译如代码清单 7-2 所示的代码时，它将执行以下操作：

> 1. 将委托声明转换为一个类，该类继承自 `MulticastDelegate` 类，而 `MulticastDelegate` 类继承自 `Delegate` 类。因此，C# 编译器会将委托 `int DelegateOfTheCalculator(int a, int b)` 编译成一个继承自 `MulticastDelegate` 类的类，如代码清单 7-4 所示。
> 2. 实例化 `delegate` 类（为 `DelegateOfTheCalculator` 生成），并传入该 `delegate` 类被实例化时所关联的初始方法。对于代码清单 7-2，`Add` 方法作为初始方法被传递给 `DelegateOfTheCalculator` 类的实例。
> 3. 要从委托中添加或移除方法，CLR 会实例化相关 `delegate` 类的一个新实例，并与初始委托实例合并，从而向 `delegate` 对象添加新方法。如代码清单 7-2 所示，将实例化一个新的 `DelegateOfTheCalculator` 实例，并与初始委托实例合并，同时从初始委托实例中移除已存储的委托。

让我们进一步了解委托的更多细节。

#### 反编译后的委托类

代码清单 7-4 展示了使用 `ildasm.exe` 从代码清单 7-2 反编译得到的 IL 代码。

***代码清单 7-4.** 代码清单 7-2 反编译后的 IL 代码*

```
.class auto ansi sealed nested private DelegateOfTheCalculator
     extends [mscorlib]System.MulticastDelegate
{
    .method public hidebysig specialname rtspecialname instance void
        .ctor (object 'object', native int 'method') runtime managed    /* 构造函数 */
{ /* 代码已省略 */ }

/* 异步调用存储在委托中的方法 */
    .method public hidebysig newslot virtual instance class [mscorlib]System.IAsyncResult
        BeginInvoke
        (int32 a, int32 b, class [mscorlib]System.AsyncCallback callback, object 'object')
runtime managed
{ /* 代码已省略 */ }

/* 委托执行时将调用此方法 */
    .method public hidebysig newslot virtual instance int32
        EndInvoke
        (class [mscorlib]System.IAsyncResult result) runtime managed
{ /* 代码已省略 */ }

/* 同步调用存储在委托中的方法 */
    .method public hidebysig newslot virtual instance int32
        Invoke
        (int32 a, int32 b) runtime managed
{ /* 代码已省略 */ }
}
```


## 在委托中实例化、合并和移除

让我们使用 .NET Reflector 工具反编译清单 7-2 中的 `DelegateHandler`，该工具展示了委托实例化，以及针对多个方法合并和移除多个委托实例，如清单 7-5 所示。

## 清单 7-5. DelegateHandler 方法

```
.method private hidebysig static void DelegateHandler() cil managed
{
    .maxstack 4
    .locals init (
        [0] class Ch07.StandardCalculator standardCalculator,
        [1] class Ch07.Program/DelegateOfTheCalculator delegateOfTheCalculator)
    L_0000: nop
    L_0001: newobj instance void Ch07.StandardCalculator::.ctor()
    L_0006: stloc.0

    /* Loads the standardCalculator object (which has methods Add, Sub, Mul) onto the stack */
    L_0007: ldloc.0

    /* Loads the function pointer of the Add method from the standardCalculator onto the
    * stack */
    L_0008: ldftn instance int32 Ch07.StandardCalculator::Add(int32, int32)

    /* CLR passes the standardCalculator object and the function pointer loaded in L_0008
    * to the DelegateOfTheCalculator class which eventually call the constructor
    * of the Delegate class.*/
    L_000e: newobj instance void Ch07.Program/DelegateOfTheCalculator::.ctor(object, native int)
    L_0013: stloc.1
    L_0014: ldloc.1
    L_0015: ldloc.0

    /* Loads the function pointer of the Sub from standardCalculator onto the stack */
    L_0016: ldftn instance int32 Ch07.StandardCalculator::Sub(int32, int32)

    /* CLR passes the standardCalculator object and the function pointer loaded in L_0016
    * to the DelegateOfTheCalculator class which eventually calls the constructor
    * from the Delegate class.*/
    L_001c: newobj instance void Ch07.Program/DelegateOfTheCalculator::.ctor(object, native int)

    /* CLR passes delegate object instantiated in the L_001c and retrieved in L_0014
    * to the Combine method of the Delegate class*/
    L_0021: call class [mscorlib]System.Delegate [mscorlib]System.Delegate::Combine(class [mscorlib]System.Delegate, class [mscorlib]System.Delegate)
    L_0026: castclass Ch07.Program/DelegateOfTheCalculator
    L_002b: stloc.1
    L_002c: ldloc.1

    /* Loads the standardCalculator object into the stack */    
    L_002d: ldloc.0

    /* Loads the function pointer of the Sub method onto the stack */
    L_002e: ldftn instance int32 Ch07.StandardCalculator::Sub(int32, int32)

    /* CLR passes the standardCalculator object and the function pointer loaded in L_002e
    * to the DelegateOfTheCalculator class which calls the constructor
    * of the Delegate class.*/
    L_0034: newobj instance void Ch07.Program/DelegateOfTheCalculator::.ctor(object, native int)

    /* CLR passes delegate object instantiated in the L_0034 and retrieved in L_002c
    * to the Remove method of the Delegate class*/
    L_0039: call class [mscorlib]System.Delegate [mscorlib]System.Delegate::Remove(class [mscorlib]System.Delegate, class [mscorlib]System.Delegate)
    L_003e: castclass Ch07.Program/DelegateOfTheCalculator
    L_0043: stloc.1
    L_0044: ldstr "Sum of a and b is:{0}"
    L_0049: ldloc.1
    L_004a: ldc.i4.s 10
    L_004c: ldc.i4.s 10
    L_004e: callvirt instance int32 Ch07.Program/DelegateOfTheCalculator::Invoke(int32, int32)
    L_0053: box int32
    L_0058: call void [mscorlib]System.Console::WriteLine(string, object)
    L_005d: nop
    L_005e: ret
}
```

C# 编译器使用内存地址定位方法，但所有这些都被包装在方法指针、所属类型以及 `delegate` 和 `MulticastDelegate` 类中定义的不同字段之下。

让我们通过分析以下内容来进一步了解：

- **实例化**：在清单 7-5 的 `DelegateHandler` 方法中，在 `L_0008` 处，CLR 将 `Add` 方法的函数指针加载到计算堆栈上，并在 `L_000e` 处实例化一个 `DelegateOfTheCalculator` 的实例。
- **合并**：在清单 7-2 中，`Add` 方法已使用 `+` 运算符添加到委托中。CLR 会在内部使用 `Delegate` 类的 `Combine` 方法将方法添加到委托对象中。从清单 7-5 来看，在 `L_0016` 处，CLR 将 `Sub` 的函数指针加载到计算堆栈上，并使用 `L_0016` 中加载的函数指针在 `L_001c` 处实例化一个 `DelegateOfTheCalculator` 类的实例。在 `L_0021` 处，CLR 调用 `Delegate` 类的 `Combine` 方法，将原始委托对象与 `L_001c` 中实例化的实例合并。
- **移除**：在清单 7-2 中，`Sub` 方法已使用 `-` 运算符从委托中移除。CLR 会使用 `Delegate` 类的 `Remove` 方法移除存储在委托对象中的方法。从清单 7-5 来看，在 `L_002e` 处，CLR 将 `Sub` 方法的函数指针加载到计算堆栈上，并使用 `L_002e` 中加载的函数指针在 `L_0034` 处实例化一个 `DelegateOfTheCalculator` 类的实例。在 `L_0039` 处，CLR 调用 `Delegate` 类的 `Remove` 方法，以移除在 `L_0034` 中实例化的这个 `DelegateOfTheCalculator` 实例。

![图片](img/square.jpg) `ldftn method_name:` 将由 method 引用的方法的非托管指针（类型 native int）推送到堆栈上。


## 检查委托的内存

在 .NET 中，委托会将分配或组合的方法信息保存在 `_invocationList`、`_invocationCount`、`_methodPtr`、`_methodPtrAux` 和 `_target` 等字段中。让我们了解 CLR 在初始化 `DelegateOfTheCalculator` 类（以 `Add` 方法作为初始方法）时，在 `delegate` 类中维护了哪些初始信息，如表 7-4 所示。

![Images](img/tab_7_4.jpg)

表 7-4 显示，CLR 将 `StandardCalculator` 的 `Add` 方法的地址信息存储到了 `delegate` 的 `_methodPtr` 字段中。当 `DelegateOfTheCalculator` 类的实例存储来自 `StandardCalculator` 类的 `Add`、`Sub` 和 `Mul` 方法时，CLR 会向 `delegate` 对象中添加更多方法，如清单 7-6 所示。

**清单 7-6.** 将方法存储到 `DelegateOfTheCalculator` 类

```
DelegateOfTheCalculator delegateOfTheCalculator = new DelegateOfTheCalculator(standardCalculator.Add);
delegateOfTheCalculator += standardCalculator.Sub;
delegateOfTheCalculator += standardCalculator.Mul;
```

在这种情况下，CLR 会将方法信息保存在 `delegate` 对象中，如表 7-5 所示。

![Images](img/tab_7_5.jpg)

除了表 7-5 所示的信息之外，CLR 还会记录添加到 `delegate` 中的方法数量，如表 7-6 所示。

![Images](img/tab_7_6.jpg)

为了证明这一点，我们可以通过向清单 7-2 的 `Main` 方法中添加以下代码块，来获取 `StandardCalculator` 类中 `Add`、`Sub` 和 `Mul` 方法的地址。

```
StandardCalculator standardCalculator = new StandardCalculator();
var addressOfAddMethod = typeof(StandardCalculator).GetMethod("Add").MethodHandle.GetFunctionPointer();
var addressOfSubMethod = typeof(StandardCalculator).GetMethod("Sub").MethodHandle.GetFunctionPointer();
var addressOfMulMethod = typeof(StandardCalculator).GetMethod("Mul").MethodHandle.GetFunctionPointer();
```

它将返回内存信息，如表 7-7 所示。

![Images](img/tab_7_7.jpg)

从表 7-7 中可以看到，.NET 委托本质上就是方法地址，以及使用 `Delegate` 和 `MulticastDelegate` 类中定义的不同数据结构以面向对象方式管理这些地址。

![images](img/square.jpg) **注意：** 在本地运行此示例时，表 7-7 中显示的内存地址可能有所不同。

## Func 与 Action

`Func` 和 `Action` 委托是一组泛型委托，适用于具有任意返回类型（对于 `Func` 而言）以及合理数量参数的方法。这些委托定义在 `System` 命名空间中。`Action` 表示任何接受最多 16 个参数并返回 `void` 的函数，例如 `Action<T1>`，其中 `T1` 表示输入参数，可以是任意数据类型。`Func` 与 `Action` 类似，但它具有任意类型的返回值，例如 `Func<T1, TResult>`，其中 `T1` 输入参数可以是任意类型，`TResult` 是任意类型的返回值。`Action` 与 `Func` 的唯一区别在于返回值。在接下来的小节中，我们将进一步探讨 `Func` 和 `Action`。

### Func

`Func` 类用于在 C# 中封装方法信息。通过 `ildasm.exe` 可以看到，`Func` 类定义在 `mscorlib.dll` 中（位于 `C:\Windows\Microsoft.NET\Framework\v4.0.30319`），如图 7-3 所示。

![images](img/9781430248606_Fig07-03.jpg)

**图 7-3.** .NET 中的 `Func`

`Func<TResult>` 类的签名如清单 7-7 所示。

**清单 7-7.** `Func<TResult>` 的签名

```
.class public auto ansi sealed Func<+ TResult> extends System.MulticastDelegate
```

`Func` 类的声明（IL 格式）如清单 7-8 所示。

**清单 7-8.** IL 格式的 `Func` 类定义

```
.class public auto ansi sealed Func<+ TResult> extends System.MulticastDelegate
{
    .method public hidebysig specialname rtspecialname instance void
        .ctor(object 'object', native int 'method') runtime managed
    {}

    .method public hidebysig newslot virtual instance class System.IAsyncResult
        BeginInvoke(class System.AsyncCallback callback, object 'object') runtime managed
    {}

    .method public hidebysig newslot virtual instance !TResult
        EndInvoke(class System.IAsyncResult result) runtime managed
    {}

    .method public hidebysig newslot virtual instance !TResult
        Invoke() runtime managed
    {}
}
```

`Func<TResult>` 是一个泛型类型，它继承自 `MulticastDelegate` 类，而后者又继承自 `delegate` 类，如图 7-4 所示。

![images](img/9781430248606_Fig07-04.jpg)

**图 7-4.** `Func` 与 `Delegate` 的关系

由于 `Func<TResult>` 与 `MulticastDelegate` 和 `Delegate` 类之间的继承关系，`Func<TResult>` 类将拥有 `MulticastDelegate` 和 `Delegate` 类型的所有功能和属性。`Func` 类不仅包含构造函数方法，还包含 `BeginInvoke`、`EndInvoke` 和 `Invoke` 方法。如表 7-3 所述，`Func` 拥有 `_methodPtr`、`_target`、`_methodPtrAux` 等字段以及 `Method` 属性函数。

`Func` 类最多可以接受 16 个输入参数并返回一个值。清单 7-9 展示了 `Func` 的重载形式。

**清单 7-9.** `Func` 的签名

```
Func<TResult>
Func<ISource,TResult>
Func<ISource1,ISource2,TResult>
Func<ISource1,ISource2,ISource3,TResult>
Func<ISource1,ISource2,ISource3,ISource4,TResult>
Func<ISource1,ISource2,ISource3,ISource4,ISource5,TResult>
Func<ISource1,ISource2,ISource3,ISource4,ISource5,ISource6,TResult>
Func<ISource1,ISource2,ISource3,ISource4,ISource5,ISource6,ISource7,TResult>
Func<ISource1,ISource2,ISource3,ISource4,ISource5,ISource6,ISource7,ISource8,TResult>
Func<ISource1,ISource2,ISource3,ISource4,ISource5,ISource6,ISource7,ISource8,...,ISource16,TResult>
```

## Func 的内部工作原理

让我们来检查列表 7-10 中用于解释`Func`的示例。

**列表 7-10.** `Func<TResult>`类型的一个示例

```csharp
using System;

namespace Ch07
{
    class Program
    {
        static void Main(string[] args)
        {
            ExampleOfFunc exampleOfFunc = new ExampleOfFunc();

            Console.WriteLine("{0}", exampleOfFunc.Addition(exampleOfFunc.Add));
            Console.WriteLine("{0}", exampleOfFunc.Addition(
        () =>
                {
                    return 100 + 100;
                }));
        }
    }

    public class ExampleOfFunc
    {
        public int Addition(Func<int> additionImplementor)
        {
            if (additionImplementor != null)
                return additionImplementor();
            return default(int);
        }

        public int Add()
        {
            return 1 + 1;
        }
    }
}
```

该程序将产生以下输出：

```
2
200
```

C#编译器将`Func`声明编译如下：

> *   CLR 使用传递给它的方法实例化一个`Func<TResult>`实例。
> *   在实例化时，`Func<TResult>`调用`MulticastDelegate`的构造函数，该构造函数使用方法相关信息（传递给它的）初始化一组变量，例如方法指针、名称等。
> *   CLR 将此`Func`实例传回调用处，如列表 7-10 所示。`Addition`方法接受`Func`，CLR 将此新实例化的`Func<TResult>`对象传递给它。
> *   当`Func<TResult>`对象被执行时，CLR 将调用该`Func<TResult>`对象的`invoke`方法，该方法将执行`Func<TResult>`对象内部包含的方法。

图 7-5 展示了`Func`的实例化过程。

![images](img/9781430248606_Fig07-05.jpg)

**图 7-5.** CLR 中的`Func`实例化过程

列表 7-11 使用.NET Reflector 工具提供了来自列表 7-10 的反编译 IL 代码，以解释图 7-5 中描述的`Func`实例化过程。

**列表 7-11.** `Func<TResult>`示例的 IL 代码

```cil
.class private auto ansi beforefieldinit Program extends [mscorlib]System.Object
{
    .method public hidebysig specialname rtspecialname instance void .ctor() cil managed
{ **/* Code removed */** }

    .method private hidebysig static int32 <Main>b__0() cil managed
    {
        .custom instance void [mscorlib]System.Runtime.CompilerServices.
CompilerGeneratedAttribute::.ctor()
        .maxstack 1
        .locals init (
            [0] int32 CS$1$0000)
        L_0000: nop
        L_0001: ldc.i4 200          **/*  100 + 100 = 200*/**
**/* Code removed */**
    }

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 5
        .locals init (
            [0] class Ch07.ExampleOfFunc exampleOfFunc)
        L_0000: nop
        L_0001: newobj instance void Ch07.ExampleOfFunc::.ctor()
        L_0006: stloc.0
        L_0007: ldstr "{0}"

**/* Load the instance of the ExampleOfFunc from the locals section at position 0.  */**
        L_000c: ldloc.0
        L_000d: ldloc.0

**/* It loads the method pointer of the Add method on the stack*/**
        L_000e: ldftn instance int32 Ch07.ExampleOfFunc::Add()

**/* Using the method pointer an instance of System.Func'1<int32> */**
        L_0014: newobj instance void [mscorlib]
                       System.Func'1<int32>::.ctor(object, native int)

**/* Instance of the System.Func'1<int32> will be pass to the Addition method call */**
        L_0019: callvirt instance int32
                      Ch07.ExampleOfFunc::Addition(class [mscorlib]System.Func'1<int32>)
        L_001e: box int32
        L_0023: call void [mscorlib]System.Console::WriteLine(string, object)
        L_0028: nop
        L_0029: ldstr "{0}"
        L_002e: ldloc.0

**/* CLR load the CS$<>9__CachedAnonymousMethodDelegate1 field on to the stack */**
        L_002f: ldsfld class [mscorlib]
                       System.Func'1<int32> Ch07.Program::CS$<>9__CachedAnonymousMethodDelegate1
        L_0034: brtrue.s L_0049
        L_0036: ldnull

**/* It loads the method pointer of the <Main>b__0 anonymous method on the stack */**
        L_0037: ldftn int32 Ch07.Program::<Main>b__0()

**/* Using the method pointer an instance of System.Func'1<int32> instantiated onto
** the Heap */**
        L_003d: newobj instance void
                     [mscorlib]System.Func'1<int32>::.ctor(object, native int)
**/* CLR will store the instance of System.Func'1<int32> on the
** CS$<>9__CachedAnonymousMethodDelegate1 field */**
        L_0042: stsfld class [mscorlib]
                     System.Func'1<int32> Ch07.Program::CS$<>9__CachedAnonymousMethodDelegate1
        L_0047: br.s L_0049

**/* CLR load the CS$<>9__CachedAnonymousMethodDelegate1 field on to the stack */**
        L_0049: ldsfld class [mscorlib]
                System.Func'1<int32> Ch07.Program::CS$<>9__CachedAnonymousMethodDelegate1
**/* CLR will call the Addition method by passing
** the CS$<>9__CachedAnonymousMethodDelegate1 field */**
        L_004e: callvirt instance int32
                      Ch07.ExampleOfFunc::Addition(class [mscorlib]System.Func'1<int32>)

        L_0053: box int32
        L_0058: call void [mscorlib]System.Console::WriteLine(string, object)
        L_005d: nop
        L_005e: ret
    }

    .field private static class [mscorlib]System.Func'1<int32> CS$<>9__
CachedAnonymousMethodDelegate1
{ **/* Code removed */** }
}
```

让我们分析列表 7-11 中的 IL 代码，以理解 CLR 在执行列表 7-10 中的代码时是如何处理`Func`的。

### 匿名方法与 Func

C#编译器将`Program`类的`Main`方法中的匿名方法编译如下：

```csharp
() =>
{
  return 100 + 100;
}
```

转换为一个方法块`<Main>b__0`，并使用这个`<Main>b__0`，CLR 实例化一个`Func'1<int32>`类型的实例。为了实例化`Func'1<int32>`，CLR 使用`L_0037`处的`ldftn` IL 指令加载`<Main>b__0`的函数指针，然后使用`L_003d`处的`newobj` IL 指令实例化`Func'1<int32>`。该实例稍后将在`L_0042`处存储到字段`CS$<>9__CachedAnonymousMethodDelegate1`（类型为`Func'1<int32>`）中，如下所示：

```cil
**/* It loads the method pointer of the <Main>b__0 anonymous method on the stack */**
L_0037: ldftn int32 Ch07.Program::<Main>b__0()

**/* Using the method pointer an instance of System.Func'1<int32>  instantiated onto the Heap*/**
L_003d: newobj instance void
             [mscorlib]System.Func'1<int32>::.ctor(object, native int)

**/* CLR will store the instance of System.Func'1<int32> on the
 * CS$<>9__CachedAnonymousMethodDelegate1 field */**
L_0042: stsfld class [mscorlib]
              System.Func'1<int32> Ch07.Program::CS$<>9__CachedAnonymousMethodDelegate1
```

在`L_0049`处，CLR 加载`CS$<>9__CachedAnonymousMethodDelegate1`字段，并在`L_004e`处将参数传递给`Addition`方法，然后在`Addition`方法中，CLR 将执行`<Main>b__0`方法。


## 实例方法与 Func

在代码清单 7-11 的 `Main` 方法中，`L_000e` 处 CLR 将 `Add` 方法的函数指针加载到计算栈上，并在 `L_0014` 处实例化 `Func'1<int32>` 的一个实例，然后将此 `Func'1<int32>` 实例传递给 `Addition` 方法，`Add` 方法将在其中执行。

在 `Func` 中，你可以将某个方法或匿名方法赋值给它作为输入，当 CLR 执行该 `Func` 对象时，这个内嵌的方法就会被执行。我们再来看另一个 `Func` 的例子，它接受五个输入并返回一个输出，形式为 `Func<TSource1, TSource2, TSource3, TSource4, TSource5, TResult>`，如代码清单 7-12 所示。

**代码清单 7-12. Func<TSource1, TSource2, TSource3, TSource4, TSource5, TResult> 示例**

```csharp
using System;

namespace Ch07
{
    class Program
    {
        static void Main(string[] args)
        {
            ExampleOfFunc exampleOfFunc = new ExampleOfFunc();

            Console.WriteLine("{0}", exampleOfFunc.Addition(
                exampleOfFunc.Add,                              /* 传递方法名 */
                1, 2, 3, 4, 5));

            Console.WriteLine("{0}", exampleOfFunc.Addition(
                (a, b, c, d, e) =>
                {
                    return a + b + c + d + e;
                },                                              /* 传递匿名方法 */
                1, 2, 3, 4, 5));
        }
    }

    public class ExampleOfFunc
    {
        public int Addition(
            Func<int, int, int, int, int, int> additionImplementor,
            int a,
            int b,
            int c,
            int d,
            int e)
        {
            if (additionImplementor != null)
                return additionImplementor(a, b, c, d, e);

            return default(int);
        }

        public int Add(int a, int b, int c, int d, int e)
        {
            return a + b + c + d + e;
        }
    }
}
```

该程序将产生以下输出：

```plaintext
15
15
```

`Func` 是一个泛型委托，可用于传递某个方法的参数，该方法接受一个 `Func` 实例。`Func` 是在 .NET Framework 中定义的，因此你无需操心定义一个泛型委托（只要 `Func` 支持的输入参数数量满足你的需求即可）。如果你需要一个不返回任何类型（`void` 之外）的泛型委托，.NET Framework 为你提供了 `Action` 委托。`Action` 是另一种可在程序中使用的泛型委托，下一节将进一步探讨它。

## Action

`Action` 类用于在 C# 中封装方法信息。`Action` 类定义在 `mscorlib.dll`（`C:\Windows\Microsoft.NET\Framework\v4.0.30319`）中，如图 7-6 所示（使用 `ildasm.exe` 查看）。

![images](img/9781430248606_Fig07-06.jpg)

**图 7-6. .NET 中的 Action**

`Action<T>` 类的签名如代码清单 7-13 所示。

**代码清单 7-13. Action<T> 的签名**

```plaintext
.class public auto ansi sealed Action<- T> extends System.MulticastDelegate
```

`Action` 类的声明如代码清单 7-14 所示。

**代码清单 7-14. IL 格式的 Action 类定义**

```plaintext
.class public auto ansi sealed Action<- T1, - T2>
    extends System.MulticastDelegate
{
    .method public hidebysig specialname rtspecialname instance void
        .ctor(object 'object', native int 'method') runtime managed
   {}

    .method public hidebysig newslot virtual instance class System.IAsyncResult
        BeginInvoke(!T1 arg1, !T2 arg2, class System.AsyncCallback callback, object 'object')
        runtime managed
  {}

    .method public hidebysig newslot virtual instance void
        EndInvoke(class System.IAsyncResult result) runtime managed
  {}

    .method public hidebysig newslot virtual instance void
        Invoke(!T1 arg1, !T2 arg2) runtime managed
  {}
}
```

`Action` 是一个泛型类型，继承自 `MulticastDelegate` 类，而它又继承自 `delegate` 类，如图 7-7 所示。

![images](img/9781430248606_Fig07-07.jpg)

**图 7-7. Action 与 Delegate 的关系**

由于 `Action` 与 `MulticastDelegate` 和 `Delegate` 类之间的固有继承关系，`Action` 类将拥有 `MulticastDelegate` 和 `Delegate` 类型的所有功能和属性。`Action` 类包含 `BeginInvoke`、`EndInvoke`、`Invoke` 以及构造函数方法。`Action` 还具有 `_methodPtr`、`_target`、`_methodPtrAux` 和 `Method` 属性，它们的作用如表 7-3 所述。

`Action` 类最多可接受 16 个输入，但不返回任何值。在 .NET 中，`Action` 被实现为 17 个重载，分别具有不同数量的输入，如代码清单 7-15 所示。

**代码清单 7-15. Action 签名**

```plaintext
Action
Action<T>
Action<T1, T2>
Action<T1, T2, T3>
Action<T1, T2, T3, T4>
Action<T1, T2, T3, T4, T5>
Action<T1, T2, T3, T4, T5, T6>
Action<T1, T2, T3, T4, T5, T6, T7>
Action<T1, T2, T3, T4, T5, T6, T7, T8>
Action<T1, T2, T3, T4, T5, T6, T7, T8, T9>
Action<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10>
Action<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11>
Action<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12>
Action<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13>
Action<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14>
Action<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15>
Action<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16>
```



## Action 的内部工作原理

清单 7-16 提供了一个示例来解释 `Action`。

**清单 7-16. `Action<T1,T2>` 类型的示例**

```csharp
using System;
namespace Ch07
{
    class Program
    {
        static void Main(string[] args)
        {
            ExampleOfAction exampleOfAction = new ExampleOfAction();
            exampleOfAction.Addition(exampleOfAction.Add, 10, 10);
            exampleOfAction.Addition(
                (a, b) =>
                {
                    Console.WriteLine("{0}", a + b);
                }, 20, 20);
        }
    }

    public class ExampleOfAction
    {
        public void Addition(Action<int, int> additionImplementor, int a, int b)
        {
            if (additionImplementor != null)
                additionImplementor(a, b);
        }

        public void Add(int a, int b)
        {
            Console.WriteLine("{0}", a + b);
        }
    }
}
```

该程序产生以下输出：

```
20
40
```

C# 编译器编译 `Action` 声明的方式如下：

- CLR 使用传入的方法实例化一个 `Action<T1, T2>` 实例。
- 在实例化时，`Action<T1, T2>` 调用 `MulticastDelegate` 的构造函数，该构造函数基于传入的方法相关信息（如方法指针、名称等）初始化一组变量。
- CLR 将此 `Action` 实例传递回调用处，例如在清单 7-16 中，`Addition` 方法接受 `Action<int,int>`，因此 CLR 将新实例化的 `Action<T1, T2>` 对象传递给它。
- 当 `Action<T1, T2>` 对象被执行时，CLR 将调用该 `Action<T1, T2>` 对象的 `invoke` 方法，该方法将执行 `Action<T1, T2>` 对象内部包含的方法。

图 7-8 说明了 `Action` 的实例化过程。

![images](img/9781430248606_Fig07-08.jpg)

**图 7-8. CLR 中的 Action 创建过程**

让我们使用 .NET Reflector 工具对清单 7-16 进行反编译，得到如清单 7-17 所示的 IL 代码，以理解图 7-8 中所展示的 `Action` 实例化过程。

**清单 7-17. `Action<T1,T2>` 示例的 IL 代码**

```cil
.class private auto ansi beforefieldinit Program extends [mscorlib]System.Object
{
    .method public hidebysig specialname rtspecialname instance void .ctor() cil managed
    { /* Code removed */ }

    .method private hidebysig static void <Main>b__0(int32 a, int32 b) cil managed
    {
        .custom instance void [mscorlib]System.Runtime.CompilerServices.CompilerGeneratedAttribute::.ctor()
        .maxstack 8
        L_0000: nop
        L_0001: ldstr "{0}"
        L_0006: ldarg.0
        L_0007: ldarg.1
        L_0008: add
        L_0009: box int32
        L_000e: call void [mscorlib]System.Console::WriteLine(string, object)
        L_0013: nop
        L_0014: ret
    }

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 4
        .locals init (
            [0] class Ch07.ExampleOfAction exampleOfAction)
        L_0000: nop
        L_0001: newobj instance void Ch07.ExampleOfAction::.ctor()
        L_0006: stloc.0

        /* It loads the instance of the ExampleOfAction
         * from the locals section at position 0.  */
        L_0007: ldloc.0
        L_0008: ldloc.0

        /* It loads the method pointer of the Add method on the stack*/
        L_0009: ldftn instance void Ch07.ExampleOfAction::Add(int32, int32)

        /* Using the method pointer an instance of System.Action'2<int32, int32> */
        L_000f: newobj instance void [mscorlib]System.Action'2<int32, int32>::.ctor(object, native int)

        L_0014: ldc.i4.s 10
        L_0016: ldc.i4.s 10

        /* Instance of the System.Action'2<int32, int32> will be passed
         * to the Addition method call */
        L_0018: callvirt instance void Ch07.ExampleOfAction::Addition(class [mscorlib]System.Action'2<int32, int32>, int32, int32)
        L_001d: nop
        L_001e: ldloc.0

        /* CLR load the Ch07.Program::CS$<>9__CachedAnonymousMethodDelegate1
         * field on to the stack */
        L_001f: ldsfld class [mscorlib]System.Action'2<int32, int32> Ch07.Program::CS$<>9__CachedAnonymousMethodDelegate1
        L_0024: brtrue.s L_0039
        L_0026: ldnull

        /* It loads the method pointer of the <Main>b__0 anonymous method on the stack */
        L_0027: ldftn void Ch07.Program::<Main>b__0(int32, int32)

        /* Using the method pointer loaded in L_0027, an instance
         * of System.Action'2<int32, int32> will be instantiated*/
        L_002d: newobj instance void [mscorlib]System.Action'2<int32, int32>::.ctor(object, native int)

        /* CLR will store the instance of System.Action'2<int32, int32> on the
         * CS$<>9__CachedAnonymousMethodDelegate1 field */
        L_0032: stsfld class [mscorlib]System.Action'2<int32, int32> Ch07.Program::CS$<>9__CachedAnonymousMethodDelegate1
        L_0037: br.s L_0039

        /* CLR load the CS$<>9__CachedAnonymousMethodDelegate1 field on to the stack */
        L_0039: ldsfld class [mscorlib]System.Action'2<int32, int32> Ch07.Program::CS$<>9__CachedAnonymousMethodDelegate1
        L_003e: ldc.i4.s 20
        L_0040: ldc.i4.s 20

        /* CLR will call the Addition method by passing
         * the CS$<>9__CachedAnonymousMethodDelegate1 field */
        L_0042: callvirt instance void Ch07.ExampleOfAction::Addition(class [mscorlib]System.Action'2<int32, int32>, int32, int32)
        L_0047: nop
        L_0048: ret
    }

    .field private static class [mscorlib]System.Action'2<int32, int32> CS$<>9__CachedAnonymousMethodDelegate1
    { /* Code removed */ }
}
```

让我们分析清单 7-17 中的 IL 代码，以理解在执行清单 7-16 中的代码时，CLR 如何处理 `Action` 的底层方法。


### 匿名方法和 Action

C# 编译器将 `Program` 类的 `Main` 方法中的 `anonymous` 方法编译为如下形式：

```
(a, b) =>
{
    Console.WriteLine("{0}", a + b);
}
```

将其编译成一个名为 `<Main>b__0` 的方法块，并使用这个 `<Main>b__0` 实例化一个 `System.Action'2<int32, int32>` 类型的实例。为了实例化 `System.Action'2<int32, int32>`，CLR 在 `L_0027` 处使用 `ldftn` IL 指令加载 `<Main>b__0` 的函数指针，并在 `L_002d` 处使用 `newobj` IL 指令实例化 清单 7-17 中的 `System.Action'2<int32, int32>`。该实例稍后将在 `L_0032` 处存储到字段 `CS$<>9__CachedAnonymousMethodDelegate1`（类型为 `System.Action'2<int32, int32>`）中，如下所示：

```
/* 将 <Main>b__0 匿名方法的方法指针加载到堆栈上 */
L_0027: ldftn void Ch07.Program::<Main>b__0(int32, int32)

/* 使用方法指针创建 System.Action'2<int32, int32> 的实例 */
L_002d: newobj instance void
              [mscorlib]System.Action'2<int32, int32>::.ctor(object, native int)

/* CLR 将该实例存储到 CS$<>9__CachedAnonymousMethodDelegate1 字段中 */
L_0032: stsfld class
              [mscorlib]System.Action'2<int32, int32> Ch07.Program::CS$<>9__
CachedAnonymousMethodDelegate1
```

在 `L_0039` 处，CLR 加载 `CS$<>9__CachedAnonymousMethodDelegate1` 并在 `L_0042` 处将参数传递给 `Addition` 方法，在 `Addition` 方法内部 CLR 将执行 `<Main>b__0` 方法。

### 实例方法和 Action

在 清单 7-17 的 `Main` 方法中，在 `L_0009` 处，CLR 将 `Add` 方法的函数指针加载到计算堆栈上，并在 `L_000f` 处实例化 `System.Action'2<int32, int32>` 的实例，然后将其传递给 `Addition`，`Add` 方法将从 `Addition` 方法中被执行。

因此，通过使用 `Action`，你可以将方法或匿名方法作为输入传递给另一个方法，就像 清单 7-1 中展示的函数指针一样。`Action` 与 `Func` 的唯一区别在于：`Func` 返回一个值，而 `Action` 不返回任何值。

## 总结

在本章中，我们学习了 C# 中的 `delegate` 类型。首先，我们将 C# 的 `delegate` 与 C 语言的函数指针进行了比较，这展示了 C 语言函数指针与 .NET 中 `delegate` 的基本相似之处。我们还探讨了 C# 编译器如何帮助开发者处理 `delegate` 指针。最后，我们研究了 .NET 中的泛型委托 `Func` 和 `Action`。你还学习了 C# 编译器如何处理 `Func` 和 `Action` 委托。本章以讨论匿名方法在 `Func` 和 `Action` 中的使用作为结尾。下一章将探讨 C# 中的 `event`。

## 第 8 章

![images](img/3squ.jpg)

## 事件（Event）

本章将讨论 `event` 编程。一个定义了 `event` 成员的类型，允许其他类型在类型中发生某些事情时订阅通知。我们将从设计一个类型开始，当该类型暴露出 `event` 供订阅者订阅时，它实现处理 `event` 的代码，并解释 C# 语言中 `event` 的概念。接着，我们将探索 `event` 的幕后工作原理，例如 C# 编译器如何将 `event` 成员转换为实现 `add` 和 `remove` 方法。我们还将研究订阅运算符（例如 `+=` 和 `-=`）如何被转换为使用 C# 编译器为 `event` 成员编译生成的 `add` 和 `remove` 方法。最后，我们还将探讨 `event` 程序的不同部分在运行时是如何组合在一起的。

## 理解事件（Event）

在 .NET 中，`event` 是一种用于类的机制，例如，考虑一个名为 `EC` 的类，当该 `EC` 的对象发生某些事情时，它向该类的订阅者提供通知。事件最常见的用途是图形用户界面。通常，表示界面中控件的类具有事件，例如当用户单击按钮控件时会被通知。在 图 8-1 中，你可以看到一个典型的事件，它通常会暴露出来供订阅（`S1`, `S2`, ..., `Sn`，其中 `n` 是有效的订阅者范围），订阅者订阅该事件以接收通知。当事件从事件处理类中引发时，它将通过发送通知来通知订阅者，如 图 8-1 所示。

![images](img/9781430248606_Fig08-01.jpg)

***图 8-1.** 事件的基本示例。*

图 8-1 展示了 C# 中 `event` 的基础知识。它可以为对象（例如事件处理程序）提供一种通用且有用的方式，以通知客户端状态的更改，这对该对象的订阅者可能很有用。

事件使用 `delegate`（第 7 章）进行声明。`delegate` 对象封装了一个方法（通常称为回调方法），以便日后在需要时可以从适当的位置调用它。在 C# 中，`event` 为类提供了一种方式，允许订阅者提供 `delegate`，这些 `delegate` 将在事件发生时被调用。当事件发生时，事件处理程序将执行其订阅者提供的 `delegate`。

在接下来的小节中，我们将探讨如何设计带有 `event` 的类型、C# 编译器如何处理 `event`，以及 CLR 如何在运行时执行 `event`。

## 设计包含事件的类型

定义一个公开一个或多个事件成员的类型需要几个步骤。首先，在类型中使用 `EventHandler` 或 `EventHandler<TEventArgs>` 类型定义一个字段，后跟 `event` 关键字。这需要在该类型中定义一个公开事件的处理方法。当事件处理类中的另一个方法引发事件时，该处理程序将执行。在代码清单 8-1 中，`NewsManager` 类型公开了一个事件成员 `NewsEvent`，订阅者可通过将相关方法添加为该事件的回调方法来订阅通知。当 `NewsManager` 类型中有任何事件被引发时，该回调方法将由事件处理程序执行。因此，当 `NewsManager` 类型中引发事件时，订阅者将得到通知。事件的订阅者将相关方法添加到事件中。

代码清单 8-1 展示了程序中事件声明的示例。在该示例中，`NewsManager` 类公开了一个事件并实现了一个方法 `OnNewsArrival()`，该方法用于处理由 `PublishNews()` 引发的事件。稍后我们将更详细地探讨这一点。两个订阅者类 —— `Reviewer` 和 `Publisher` —— 用于演示订阅者如何订阅 `NewsManager` 类的 `NewsEvent` 事件以获取通知。

让我们来看一个程序的骨架，它声明了一个事件、一个订阅者以及一个事件参数类，用于将额外信息作为事件通知的一部分传递给订阅者。

*代码清单 8-1. 事件声明的骨架*

```csharp
namespace Ch08
{
    /* Event initialization and setup */
    class Program
    {
        static void Main(string[] args)                         {}
    }

    /* Subscribers of the event. When these classes subscribed to the
     * event, it passes an instance of the EventHandler instantiated
     * using the relevant function pointer of
     * the method it uses as callback.*/
    public class Reviewer                                               {}
    public class Publisher                                              {}

    /* This is the class which exposes the event that contains all
     * the subscribed methods for the event, handle the event when
     * it occurs and send the notification the
     * subscribed methods to notify them about the event. */
    public class NewsManager
    {
        public event EventHandler<NewsEventArgs> NewsEvent;
        public void PublishNews(string name, string detail)     {...}
        protected virtual void OnNewsArrival(NewsEventArgs args){...}
    }

    /* It is the event argument which uses to pass additional information
     * from the event to subscribers.*/
    public class NewsEventArgs : EventArgs                               {}
}
```

在接下来的小节中，你将更详细地了解代码清单 8-1 中提到的用于在程序中定义事件的步骤。

### EventHandler 声明

C# 的 `event` 关键字用于在类型中定义 `event` 成员，通过将其可访问性设为 `public` 以使其他类型能够使用它。在 `event` 关键字之后，需要指定一个委托类型，例如 `EventHandler<TEventArgs>`（派生自 `delegate`），以指示方法的原型以及用作事件名称的任何有效标识符。如下代码所示为 `NewsManager` 类定义的 `event` 成员 `NewsEvent`：

`public event EventHandler<NewsEventArgs> NewsEvent;`

事件的名称为 `NewsEvent`，类型为 `EventHandler<NewsEventArgs>`。事件的订阅者（以接收通知）必须提供一个回调方法，其原型与 `EventHandler<NewsEventArgs>` 委托类型相匹配。`EventHandler<NewsEventArgs>` 是泛型 `System.EventHandler` 委托，定义如下：

`public delegate void EventHandler<TEventArgs>(object sender, TEventArgs e);`

`EventHandler<TEventArgs>` 类型定义在 `mscorlib.dll` 程序集的 `System` 命名空间中，如图 8-2 所示。

![images](img/9781430248606_Fig08-02.jpg)

*图 8-2. EventArgs、EventHandler 和 EventHandler`1<TEventArgs>*

### 理解类型名称中的 `!` 和 `!!` 符号

1. 如果类型 `C` 具有一个或多个泛型参数，C# 编译器会在类型 `C` 的名称后面加上后缀 `` `n``，其中 `n` 是一个十进制整数常量（无前导零），表示 `C` 所具有的泛型参数个数。

2. 泛型类型定义的泛型参数通过其索引来引用。泛型参数零称为 `!0`，泛型参数一称为 `!1`，依此类推。

3. 在泛型方法定义的方法体内，其泛型参数通过其索引来引用；泛型参数零称为 `!!0`，泛型参数一称为 `!!1`，依此类推。

例如在 C# 中：

```csharp
public class GenericType<T, R>
{
    public T Method1(T a, R b)                      { return a; }
    public N GenericMethod<M, N>(M c, N d)           { return d; }
    public N GenericMethod<M, N, P>(M c, N d, P e)  { return d; }
}
public class GenericType<T, R, S>                   { }
```

`GenericType<T,R>` 和 `GenericType<T, R, S>` 类被编译为以下 IL 代码：

```il
/* '2 - ' symbol postfix with the number of parameter (2) defined in
 * the C# code */
.class public auto ansi beforefieldinit ConsoleApplication2.GenericType'2<T,R>
       extends [mscorlib]System.Object
{
  .method public hidebysig instance !T   Method1(!T a,!R b)                             cil
managed      {..}
  .method public hidebysig instance !!N  GenericMethod<M,N>(!!M c,!!N d)                cil
managed      {..}
  .method public hidebysig instance !!N  GenericMethod<M,N,P>
     (!!M c,!!N d,!!P e)   cil managed {..}
}

/* '3 - ' symbol postfix with the number of parameter (3) defined
 * in the C# code */
.class public auto ansi beforefieldinit
       ConsoleApplication2.GenericType'3<T,R,S>
       extends [mscorlib]System.Object {..}
```

`EventHandler<TEventArgs>` 派生自 `MulticastDelegate` 类，其定义如代码清单 8-2 所示。

*代码清单 8-2. EventHandler<TEventArgs> 类的 IL 定义*

```il
/* The EventHandler< TEventArgs> derived from the MulticastDelegate
 * class which derived from the Delegate class. */
.class public auto ansi serializable sealed EventHandler<TEventArgs>
    extends System.MulticastDelegate
{
    .method public hidebysig specialname rtspecialname instance void
        .ctor(object 'object', native int 'method') runtime managed    {}

    .method public hidebysig newslot virtual instance class System.IAsyncResult
        BeginInvoke
      (object sender, !TEventArgs e, class System.AsyncCallback callback,
                      object 'object')  runtime managed               {}

    .method public hidebysig newslot virtual instance void
        EndInvoke(class System.IAsyncResult result) runtime managed    {}

    /* The Invoke method will be used to start executing the methods
     * subscribed to the event to get the notification from the event.
     * This method will be called from the handler method of
     * the NewsManager.*/
    .method public hidebysig newslot virtual instance void
        Invoke(object sender, !TEventArgs e) runtime managed           {}
}
```

代码清单 8-2 展示了一个 `Invoke()` 方法，事件处理程序使用它在事件引发时向订阅者发送通知。

### 事件参数

若要将引发事件的对象中的附加信息传递给订阅方对象，需要定义一个封装这些附加信息的类型，该类型通常称为事件参数类。定义此类型时，添加私有字段以封装要传递的附加信息，并通过只读公共字段将这些信息暴露给订阅方。

持有要传递给事件处理程序的附加信息的类应派生自 `System.EventArgs`，该类定义在 `mscorlib.dll` 程序集的 `System` 命名空间中，如图 8-2 所示。清单 8-3 展示了 `EventArgs` 类的定义。

***清单 8-3.** EventArgs 的类定义*

```
public class EventArgs
{
    public static readonly EventArgs Empty;
    static EventArgs();
    public EventArgs();
}
```

事件参数类的名称应以 `EventArgs` 为后缀。本例中的 `NewsEventArgs` 类拥有标识新闻标题（`Title`）和新闻详情（`Detail`）的字段，如清单 8-4 所示。

***清单 8-4.** NewsEventArgs 类的示例*

```
public class NewsEventArgs : EventArgs
{
    /*  Declared few private fields */
    private string title;
    private string detail;

    public NewsEventArgs(string TitleOfTheNews, string DetailOfTheNews)
    {
        title = TitleOfTheNews;
        detail = DetailOfTheNews;
    }

    /* ReadOnly fields */
    public string Title         { get { return title; }  }
    public string Detail        { get { return detail; } }
}
```

### 事件处理程序

定义并公开事件的类负责为该事件定义一个事件处理程序，以便在事件引发时进行处理。该方法将响应事件而执行，例如在清单 8-5 中，当 `PublishNews` 方法引发事件时，`OnNewsArrival` 方法负责处理 `NewsManager` 类的事件。

通常，事件处理程序方法可定义为受保护的虚方法，由类及其派生类内部在事件即将引发时调用。该方法接受一个 `NewsEventArgs` 对象作为事件参数，其中包含传递给接收通知的对象的附加信息。此方法的默认实现仅检查是否有任何对象已注册对该事件的关注，如果有，则引发事件，从而通知已注册的方法事件已发生。我们来看一下事件处理程序类 `NewsManager`，如清单 8-5 所示。

***清单 8-5.** 事件处理程序类的示例*

```
public class NewsManager
{
    /* An container of the subscribed method to the event. Clients
    * can subscribe for the notification via NewsEvent event.*/
    public event EventHandler<NewsEventArgs> NewsEvent;

    public void PublishNews(string name, string detail)
    {
        NewsEventArgs na = new NewsEventArgs(name, detail);

        /* If news arrived and ready to publish then call OnNewsArrival
        * method which will execute subscribed methods.*/
        OnNewsArrival(na);
    }

    /* If anyone subscribe for the notification then this method will
    * invoke each of the subscribed method and execute all. */
    protected virtual void OnNewsArrival(NewsEventArgs args)
    {
        EventHandler<NewsEventArgs> newsHandler = NewsEvent;
        if (newsHandler != null)
        {
            newsHandler(this,args);
        }
    }
}
```

在 `NewsManager` 类中，`PublishNews` 方法调用 `OnNewsArrival` 方法，以指示 `NewsManager` 类中已到达一条新新闻消息。`PublishNews` 方法接收有关消息的信息，构造一个 `NewsEventArgs` 对象，将消息信息传递给其构造函数，然后调用 `NewsManager` 自身的虚方法 `OnNewsArrival`，以正式通知 `NewsManager` 对象新新闻消息的到来。这通常称为“事件引发”，它会通知所有需要被通知的已订阅方法。

### 订阅方

本节将探讨订阅方，即请求订阅 `NewsManager` 类的 `NewsEvent` 的一方。`Reviewer` 类在其构造函数中通过提供回调方法 `ReviewOnArrivedNews` 来订阅该事件。它还实现了 `UnSubscribe` 方法，以允许订阅方取消订阅该事件。

在清单 8-6 中，`Reviewer` 类在构造函数中使用 `+=` 运算符，将 `ReviewOnArrivedNews` 方法作为回调方法传递来订阅事件。`ReviewOnArrivedNews` 方法与 清单 8-5 中 `NewsManager` 类定义的 `NewsEvent` 事件具有相同的原型。如前所述，`NewsEvent` 是 `EventHandler<NewsEventArgs>` 委托类型，其签名表明它接受两个输入参数：`sender`（类型为 `object`）和 `e`（类型为 `TEventArgs`）。此外，`ReviewOnArrivedNews` 方法具有与 `EventHandler<NewsEventArgs>` 相同的签名，因此它可以被添加到 `NewsEvent` 事件或从中移除。

***清单 8-6.** 订阅方类的示例*

```
public class Reviewer
{
    public Reviewer(NewsManager nlm)
    {
        /* Subscribe to the NewsManager for the notification.*/
        nlm.NewsEvent += ReviewOnArrivedNews;
    }

    /* When news arrived if subscribe then execute this method.*/
    private void ReviewOnArrivedNews(object sender,NewsEventArgs na)
    {
        Console.WriteLine("Reviewed:\n{0},\t{1}", na.Title, na.Detail);
    }

    /* To unsubscribe from the NewsEvent */
    public void UnSubscribe(NewsManager nlm)
    {
        nlm.NewsEvent -= ReviewOnArrivedNews;
    }
}
```

清单 8-6 还展示了 `UnSubscribe` 方法，它使用 `-=` 运算符将 `ReviewOnArrivedNews` 方法从 `NewsEvent` 事件中取消订阅。在 `Reviewer` 构造函数中，`ReviewOnArrivedNews` 方法使用 `+=` 运算符订阅了 `NewsEvent` 事件。如前所述，当我们想要向 `NewsEvent` 事件添加或移除回调方法时，回调方法必须具有与 `EventHandler<NewsEventArgs>` 相同的签名。`ReviewOnArrivedNews` 方法具有与 `EventHandler<NewsEventArgs>` 相同的签名，因此它可以从 `NewsEvent` 中移除。清单 8-6 展示了 `Reviewer` 类，以说明订阅方的实现。`Publisher` 类的实现将与清单 8-8 所示的几乎相同。


### 执行定义的事件

`Program` 类实例化了一个 `NewsManager` 类的实例，并将其传递给订阅者类，让订阅者订阅通知。然后，`Program` 类调用 `NewsManager` 类的 `PublishNews` 方法来引发两个事件，如清单 8-7 所示。

**清单 8-7.** 事件执行器示例

```csharp
class Program
{
    static void Main(string[] args)
    {
        NewsManager nlm = new NewsManager();
        /* Initialize the client of the news manager event. The
         * clients will subscribe to the event in the initialization time. */
        /* Reviewer class defined in the Listing 8-8 */
        Reviewer subscriberOne = new Reviewer(nlm);

        /* Publisher class defined in the Listing 8-8 */
        Publisher subscriberTwo = new Publisher(nlm);

        /* Some news arrived to the NewsManager to publish and notify
         * to the subscribers. */
        nlm.PublishNews("Higgs particle",
                        "The Higgs particle is named after Peter Higgs.");
        nlm.PublishNews("Expert C# 5.0 with .NET Framework 4.5",
                        "A about the C# language.");

        /* Finished job so UnSubscribe the events */
        subscriberOne.UnSubscribe(nlm);
        subscriberTwo.UnSubscribe(nlm);

        /* Publishing new news but it not going to be notified as
         * subscriberOne and subscriberTwo already unsubscribes
         * by calling the UnSubscribe method */
        nlm.PublishNews("10th Dimensional world",
                        "Still under investigation so don't publish.");
    }
}
```

在清单 8-7 中，为订阅者 `subscriberOne` 和 `subscriberTwo` 调用了两次 `UnSubscribe` 方法以取消订阅通知。我们之前看到了用于解释事件的不同程序片段。在清单 8-8 中，展示了该程序的完整清单。

**清单 8-8.** 事件程序的完整清单

```csharp
using System;

namespace Ch08
{
    class Program
    {
        static void Main(string[] args)
        {
            NewsManager nlm = new NewsManager();
            /* Initialize the client of the news manager event. The
             * clients will subscribe to the event in the
             * initialization time. */
            Reviewer subscriberOne = new Reviewer(nlm);
            Publisher subscriberTwo = new Publisher(nlm);

            /* Some news arrived to the NewsManager to publish and
             * notify to the subscribers. */
            nlm.PublishNews("Higgs particle",
                   "The Higgs particle is named after Peter Higgs.");
            nlm.PublishNews("Expert C# 5.0 with .NET Framework 4.5",
                            "A about the C# language.");

            /* Finished job so UnSubscribe the events */
            subscriberOne.UnSubscribe(nlm);
            subscriberTwo.UnSubscribe(nlm);

            /* Publishing new news but it not going to be notified */
            nlm.PublishNews("10th Dimensional world",
                            "Still under investigation so don't publish.");
        }
    }

    public class Reviewer
    {
        public Reviewer(NewsManager nlm)
        {
            /* Subscribe to the NewsManager for the notification. */
            nlm.NewsEvent += ReviewOnArrivedNews;
        }

        /* When news arrived if subscribe then execute this method. */
        private void ReviewOnArrivedNews(object sender, NewsEventArgs na)
        {
            Console.WriteLine("Reviewed:\n{0},\t{1}", na.Title, na.Detail);
        }

        /* To unsubscribe from the NewsEvent */
        public void UnSubscribe(NewsManager nlm)
        {
            nlm.NewsEvent -= ReviewOnArrivedNews;
        }
    }

    public class Publisher
    {
        public Publisher(NewsManager nlm)
        {
            /* Subscribe to the NewsManager for the notification. */
            nlm.NewsEvent += PublishArrivedNews;
        }

        /* When news arrived if subscribe then execute this method. */
        private void PublishArrivedNews(object sender, NewsEventArgs na)
        {
            Console.WriteLine("Published:\n{0} news.", na.Title);
        }

        public void UnSubscribe(NewsManager nlm)
        {
            nlm.NewsEvent -= PublishArrivedNews;
        }
    }

    public class NewsManager
    {
        /* An container of the subscribed method to the event.
         * Clients can subscribe for the notification via
         * NewsEvent event. */
        public event EventHandler<NewsEventArgs> NewsEvent;

        public void PublishNews(string name, string detail)
        {
            NewsEventArgs na = new NewsEventArgs(name, detail);

            /* If news arrived and ready to publish then call OnNewsArrival
             * method which will execute subscribed methods. */
            OnNewsArrival(na);
        }

        /* If anyone subscribe for the notification then this method will
         * invoke each of the subscribed method and execute all. */
        protected virtual void OnNewsArrival(NewsEventArgs args)
        {
            EventHandler<NewsEventArgs> newsHandler = NewsEvent;
            if (newsHandler != null)
            {
                newsHandler(this, args);
            }
        }
    }

    public class NewsEventArgs : EventArgs
    {
        /*  Declared few private fields */
        private string title;
        private string detail;

        public NewsEventArgs(string TitleOfTheNews, string DetailOfTheNews)
        {
            title = TitleOfTheNews;
            detail = DetailOfTheNews;
        }

        /* ReadOnly fields */
        public string Title  { get { return title; } }
        public string Detail { get { return detail; } }
    }
}
```

该程序将产生以下输出：

```text
Reviewed:
Higgs particle, The Higgs particle is named after Peter Higgs.
Published:
Higgs particle news.
Reviewed:
Expert C# 5.0 with .NET Framework 4.5,  A about the C# language.
Published:
Expert C# 5.0 with .NET Framework 4.5 news.
```

## 幕后原理

当 C# 编译器编译清单 8-8 中呈现的代码时，它会重新生成 `NewsManager` 类以及 `event` 的订阅者 `Publisher` 和 `Reviewer` 类。`NewsManager` 类的 `event` 成员将被实现为包含 `add_<EventName>` 和 `remove_<EventName>`（`<EventName>` 将被替换为相关的事件名，例如 `add_<EventName>` 将是 `add_NewsEvent`，而 `remove_<EventName>` 方法将是 `remove_NewsEvent`）方法，用于向该 `event` 添加和移除订阅的方法。

订阅者的 `+=` 和 `-=` 操作符将被替换为 `Publisher` 和 `Reviewer` 类中的 `add_<EventName>` 和 `remove_<EventName>` 方法。在接下来的章节中，我们将通过查看清单 8-8 中给出的代码的反编译 IL 代码（使用 .NET Reflector 工具反编译）来进一步探讨这些内容。




### 在编译时

C# 编译器会编译 `NewsManager` 类，为其中声明的 `event` 成员 `NewsEvent` 生成 `add_<EventName>` 和 `remove_<EventName>` 方法。订阅者也使用这些方法来订阅事件的通知（稍后将在清单 8-10 中看到）。清单 8-9 展示了 `NewsManager` 类的反编译 IL 版本。

**清单 8-9.** NewsManager 的 IL 版本

```cil
.class public auto ansi beforefieldinit NewsManager extends [mscorlib]System.Object
{
/* The C# compiler translates NewsEvent into two methods add_NewsEvent
 * and remove_NewsEvent which will used by the CLR to add subscribed
 * method into the event using the add_NewsEvent method and also methods
 * can be unsubscribed from the event using the remove_NewsEvent method */
    .event [mscorlib]System.EventHandler'1<class Ch08.NewsEventArgs> NewsEvent
    {
/* to add subscribed method to the event */
        .addon instance void Ch08.NewsManager::add_NewsEvent
            (class [mscorlib]System.EventHandler'1<class Ch08.NewsEventArgs>)

/* removed unsubscribed method from the event */
        .removeon instance void Ch08.NewsManager::remove_NewsEvent
            (class [mscorlib]System.EventHandler'1<class Ch08.NewsEventArgs>)
    }

/* Execute the subscribed method to send the notification of
 * the event from the NewsEvent */
    .method family hidebysig newslot virtual instance void OnNewsArrival
        (class Ch08.NewsEventArgs args) cil managed
    {
        .maxstack 3
        .locals init (
            [0] class [mscorlib]System.EventHandler'1<class Ch08.NewsEventArgs>
                     newsHandler,
            [1] bool CS$4$0000)
        L_0000: nop
        L_0001: ldarg.0

/* Load the NewsEvent field on the evaluation stack */
        L_0002: ldfld class [mscorlib]System.EventHandler'1<class
                       Ch08.NewsEventArgs> Ch08.NewsManager::NewsEvent

/* and store into the local variable section at position 0. */
        L_0007: stloc.0

/* Load the NewsEvent object stored at local variable section
 * at position 0. */
        L_0011: ldloc.0

/* Load the object passed as this to this method call */
        L_0012: ldarg.0

/* Load NewsEventArgs object passed as args */
        L_0013: ldarg.1

/* Call the Invoke method from the object loaded in L_0011 to
 * start handling the event. */
        L_0014: callvirt instance void [mscorlib]System.EventHandler'1<class
                Ch08.NewsEventArgs>::Invoke(object, !0)

        L_0019: nop
        L_001a: nop
        L_001b: ret
    }

    .method public hidebysig instance void PublishNews (string name, string
            detail) cil managed
    {
/* Call the OnNewsArrival method on any news send to the
 * NewsManager to publish. It calls the OnNewsArrival due to
 * send notification to the subscribers */
        L_001b: callvirt instance void Ch08.NewsManager::OnNewsArrival
                (class Ch08.NewsEventArgs)
        L_0020: nop
        L_0021: ret
    }

/* The event in where the subscriber add the method which will
 * be execute later on to send the notification of the event. */
    .field private class [mscorlib]System.EventHandler'1<class
                                  Ch08.NewsEventArgs> NewsEvent

}
```

我们来探究一下 `add_NewsEvent` 和 `remove_NewsEvent` 方法（见清单 8-10），看看 C# 编译器如何生成这些方法，以便向事件的订阅者添加和移除回调方法。

**清单 8-10.** add_NewsEvent 和 remove_NewsEvent 方法

```csharp
public void add_NewsEvent(EventHandler<NewsEventArgs> value)
{
    EventHandler<NewsEventArgs> handler2;
    EventHandler<NewsEventArgs> newsEvent = this.NewsEvent;
    do
    {
        handler2 = newsEvent;
        EventHandler<NewsEventArgs> handler3 =
            (EventHandler<NewsEventArgs>) Delegate.Combine(handler2, value);
        newsEvent = Interlocked.CompareExchange<EventHandler<NewsEventArgs>>
                    (ref this.NewsEvent, handler3, handler2);
    }
    while (newsEvent != handler2);
}

public void remove_NewsEvent(EventHandler<NewsEventArgs> value)
{
    EventHandler<NewsEventArgs> handler2;
    EventHandler<NewsEventArgs> newsEvent = this.NewsEvent;
    do
    {
        handler2 = newsEvent;
        EventHandler<NewsEventArgs> handler3 =
            (EventHandler<NewsEventArgs>) Delegate.Remove(handler2, value);
        newsEvent = Interlocked.CompareExchange<EventHandler<NewsEventArgs>>
                    (ref this.NewsEvent, handler3, handler2);
    }
    while (newsEvent != handler2);
}
```

`add_NewsEvent` 方法供订阅者订阅事件使用，`remove_NewsEvent` 方法用于取消订阅。来自清单 8-9 的 `OnNewsArrival` 方法是 C# 编译器使用的另一个重要方法，它通过 `NewsManager` 类的 `Invoke` 方法触发处理程序，以处理 `NewsManager` 类中引发的事件。

C# 编译器会为订阅者类（例如 `Publisher` 和 `Reviewer` 类）重新生成代码，添加必要的代码来向事件添加和移除回调方法，以实现订阅和取消订阅。正如你在 `Publisher` 和 `Reviewer` 类的 C# 实现中所看到的，它们使用 `+=` 和 `-=` 运算符来订阅和取消订阅事件，这些运算符会被 C# 编译器转换为使用为事件 `NewsEvent` 生成的 `add_NewsEvent` 和 `remove_NewsEvent` 方法。

让我们来看一下 `Publisher` 类的反编译 IL 代码（见清单 8-11），了解 `Publisher` 类如何使用 `add_NewsEvent` 和 `remove_NewsEvent` 方法。

**清单 8-11.** Publisher 类的反编译 IL 代码

```cil
.class public auto ansi beforefieldinit Publisher
    extends [mscorlib]System.Object
{
    .method public hidebysig specialname rtspecialname instance void
            .ctor(class Ch08.NewsManager nlm) cil managed
    {
/* Code removed */

/* It loads the function pointer for the PublishArrivedNews
 * method onto the evaluation stack. */
        L_000a: ldftn instance void Ch08.Publisher::PublishArrivedNews
                 (object, class Ch08.NewsEventArgs)

/* It instantiates an instance of the EventHandler and use
 * in the L_0015 to add into the event to get notification. */
        L_0010: newobj instance void
                       [mscorlib]System.EventHandler'1<class
                          Ch08.NewsEventArgs>::.ctor(object, native int)

/* The add_NewsEvent is translation for the += and will be
 * used to add the subscribed method (created in L_0010)
 * into the event. */
        L_0015: callvirt instance void Ch08.NewsManager::
                add_NewsEvent(class [mscorlib]System.EventHandler'1<class
                                                   Ch08.NewsEventArgs>)
        L_001a: nop
        L_001b: nop
        L_001c: ret
    }

    .method private hidebysig instance void
            PublishArrivedNews(object sender, class Ch08.NewsEventArgs na)
            cil managed
{ /*code removed*/ }

    .method public hidebysig instance void
            UnSubscribe(class Ch08.NewsManager nlm) cil managed
    {
/* Code removed */
```



```il
/* It loads the function pointer for the PublishArrivedNews
         * method onto the evaluation stack.*/
        L_0003: ldftn instance void Ch08.Publisher::PublishArrivedNews
                  (object, class Ch08.NewsEventArgs)

/* It instantiates an instance of the EventHandler and use
 * in the L_0015 to add into the event to get notification.*/
        L_0009: newobj instance void
                [mscorlib]System.EventHandler'1<class
                Ch08.NewsEventArgs>::.ctor(object, native int)

/* The add_NewsEvent is translation for the += and will be
 * used to add the subscribed method
 * (created in L_0010) into the event.*/
        L_000e: callvirt instance void Ch08.NewsManager::
              remove_NewsEvent(class [mscorlib]
                    System.EventHandler'1<class Ch08.NewsEventArgs>)
        L_0013: nop
        L_0014: ret
    }
}
```

在清单 8-11 中，你可以看到在`Publisher`类的构造函数（`.ctor`）中，`add_NewsEvent`方法在`L_0015`处用于添加在`L_0010`处实例化的`EventHandler<NewsEventArgs>`实例，该实例使用了`L_000a`处所示的`PublishArrivedNews`的函数指针。如果你检查清单 8-11 中所示的`UnSubscribe`方法，你会发现它加载了`L_0003`处所示的`PublishArrivedNews`的函数指针，在`L_0009`处实例化了一个`EventHandler<NewsEventArgs>`实例，并用它来调用`L_000e`处的`remove_NewsEvent`方法，以从事件中取消订阅`PublishArrivedNews`方法。C#编译器编译`Reviewer`类的方式与编译`Publisher`类相同。

### 运行时

当订阅者（例如`Publisher`或`Reviewer`类）尝试订阅通知时，它会调用`NewsEvent`中的`add_NewsEvent`方法，该方法内部调用`Delegate`类中的`Combine`方法，而`Combine`方法内部又调用了`MulticastDelegate`类中的`CombineImpl`方法，如清单 8-12 所示。

**清单 8-12. Combine 方法的实现**

```csharp
public static Delegate Combine(Delegate a, Delegate b)
{
    if (a == null)
    {
        return b;
    }
    return a.CombineImpl(b);
}
```

如前所述，`NewsEvent`派生自`EventHandler`类，而`EventHandler`派生自`Delegate`类。因此，当订阅者调用`NewsEvent`的`add_NewsEvent`方法时，它会将通过回调方法实例化的`EventHandler`实例（例如，对于`Publisher`类是`PublishArrivedNews`，对于`Reviewer`类是`ReviewOnArrivedNews`）作为参数传递给`add_NewsEvent`方法。`CombineImpl`方法会将原始的`NewsEvent`与`EventHandler`实例合并，并将其传递给`add_NewsEvent`方法。它通过`NewMulticastDelegate`方法将合并后的`Delegate`作为`MulticastDelegate`返回，如清单 8-13 所示，并将其存回`NewsManager`的`NewsEvent`字段中。

**清单 8-13. NewMulticastDelegate 方法的实现**

```csharp
private MulticastDelegate NewMulticastDelegate(
        object[] invocationList, int invocationCount,
       bool thisIsMultiCastAlready)
{
    MulticastDelegate delegate2 = Delegate.InternalAllocLike(this);
    if (thisIsMultiCastAlready)
    {
        delegate2._methodPtr = base._methodPtr;
        delegate2._methodPtrAux = base._methodPtrAux;
    }
    else
    {
        delegate2._methodPtr = base.GetMulticastInvoke();
        delegate2._methodPtrAux = base.GetInvokeMethod();
    }
    delegate2._target = delegate2;
    delegate2._invocationList = invocationList;
    delegate2._invocationCount = (IntPtr) invocationCount;
    return delegate2;
}
```

图 8-3 展示了当 CLR 在步骤 A1 尝试订阅方法时，它会通过传递使用`PublishArrivedNews`或`ReviewOnArrivedNews`方法实例化的`EventHandler`实例来调用事件的`add_NewsEvent`方法。在步骤 A2 中，CLR 调用`Delegate`类的`Combine`方法，将该`EventHandler`实例与`NewsManager`类中声明的`NewsEvent`字段合并。在步骤 A3 中，`Delegate`类返回合并后的委托，并将其存回`NewsEvent`字段。

![images](img/9781430248606_Fig08-03.jpg)

**图 8-3.** 运行时事件在添加、移除订阅和执行事件时的状态。

当订阅者（例如来自`Publisher`类）在步骤 R1 尝试取消订阅（`-=`）通知时，它会调用`NewsEvent`事件的`remove_NewsEvent`方法，该方法在步骤 R2 调用`Delegate`类的`Remove`方法，而`Remove`方法内部调用`MulticastDelegate`类的`RemoveImpl`方法来更新`NewsEvent`，如清单 8-14 所示。

**清单 8-14. Delegate 类中 Remove 方法的实现**

```csharp
public static Delegate Remove(Delegate source, Delegate value)
{
    /* Code removed*/
    return source.RemoveImpl(value);
}
```

CLR 通过`NewMulticastDelegate`方法在步骤 R3 将`RemoveImpl`方法返回的更新后的`Delegate`作为`MulticastDelegate`传回，然后在步骤 R4 将其存回`NewsEvent`字段，如图 8-3 所示。

当 CLR 执行`OnNewsArrival`方法时，它会加载`NewsEvent`并调用`EventHandler`的`Invoke`方法。`Invoke`方法将执行存储在`_invocationList`数组中的所有方法。`_invocationList`维护着订阅事件的所有方法的指针，如图 8-4 所示：`ReviewOnArrivedNews`方法的指针为 1492808，`PublishArrivedNews`方法的指针为 1492848。

![images](img/9781430248606_Fig08-04.jpg)

**图 8-4.** 执行事件时的内存信息。

![Images](img/square.jpg) 在您的环境中执行清单 8-8 时，图 8-4 中显示的地址会有所不同。



## 摘要

在本章中，我们学习了 `event`（事件），如何设计一个向订阅者公开 `event` 以供其订阅并接收通知的类型，实现了处理 `event` 的代码，并解释了 C# 中 `event` 的概念。我们还通过查看反编译的事件成员、事件处理程序和订阅者代码的 IL 代码，探究了 `event` 的后台工作机制。此外，我们还学习了 `event` 在运行时的行为。

本章末尾通过检查一个简单的 Windows 应用程序（如列表 8-15 所示）来帮助您理解 `event` 在 Windows 应用程序中的工作方式。该应用程序会在您单击 `Generate` 按钮时生成一个 `Guid`。`Button` 类公开了 `Click` 事件，如果您通过提供事件处理程序来订阅此事件，然后单击 `Button` 的实例，它将执行订阅的事件处理程序。列表 8-15 显示了此 Windows 应用程序中事件的部分代码。

***列表 8-15.** 示例 Windows 应用程序*

```csharp
using System;
using System.Windows.Forms;
namespace Ch08_GUI
{
    public partial class frmMain : Form
    {
        public frmMain()
        {
            InitializeComponent();
        }
        /* This method used to subscribe to the Click event of the
         * Button class */
        private void btnGenerate_Click(object sender, EventArgs e)
        {
            lblGuid.Text = Guid.NewGuid().ToString("N");
        }
    }
}
```

```csharp
namespace Ch08_GUI
{
    partial class frmMain
    {
        /* code removed */
        private void InitializeComponent()
        {
            this.btnGenerate = new System.Windows.Forms.Button();
            /* code removed */
            /* Subscribe to the Click event of the Button class using
             * the btnGenerate_Click method */
            this.btnGenerate.Click += new
                 System.EventHandler(this.btnGenerate_Click);
            /* code removed */
        }
        private System.Windows.Forms.Button btnGenerate;
        private System.Windows.Forms.Label lblGuid;
    }
}
```

列表 8-15 产生的输出如图 8-5 所示。

![images](img/9781430248606_Fig08-05.jpg)

***图 8-5.** 展示事件用法的示例 Windows 应用程序*

下一章将使用 C# 探讨 .NET 中的迭代器。

## 第 9 章

![images](img/3squ.jpg)

## Foreach 和迭代器

本章将讨论 `foreach` 语句和迭代器块。`foreach` 语句用于迭代数组或实现了 `System.Collections.IEnumerable` 或 `System.Collections.Generic.IEnumerable<T>` 接口的对象集合。迭代器块也用于迭代数组或对象集合，其基于 C# 编译器自动生成的状态机。

## 状态机

在本章中，您将探究 C# 编译器如何为迭代器块生成状态机、状态机包含哪些状态，以及状态转换在迭代器部分是如何发生的。因此，本章以状态机的简要概述作为开始非常重要。

当程序中定义了迭代器方法时，C# 编译器会自动为迭代器代码块生成一个状态机。**状态机**是一种模型，对象根据其内部状态因事件而改变时，其行为也会随之改变。**状态**是状态机在其生命周期中执行特定操作的唯一条件。在状态机的语境下，**事件**是触发状态机进行转换的某种事物，而**转换**则展示了状态机在根据当前状态接收事件时所执行的动作。**动作**指的是状态机在转换过程中所执行的操作。

在 .NET 中，C# 编译器会为程序中的迭代器块生成状态机，并根据事件（称为 `MoveNext` 方法，我们将在本章后面探讨）维护其在每次状态转换时的状态。对于状态机中的每次转换，CLR 都会执行一些操作，例如，处理在相应状态中定义的迭代项并将其返回给调用者。

## Foreach 语句

`foreach` 语句遍历集合中的每个元素，关联的语句将处理它在迭代过程中从集合中检索到的每个元素。以下部分解释了如何在程序中声明 `foreach` 语句，稍后您将探究 C# 编译器如何编译程序中使用的 `foreach` 语句，以及 CLR 在运行时如何处理它。

### 声明

在程序中声明的 `foreach` 语句将具有以下语法：

```
foreach ( local_variable_type(LT) iteration_variable(IV) in an_expression(E)  )
{
    Statement or Statements (S)
}
```

局部变量类型（`LT`）定义了迭代变量（`IV`）的类型，但如果 `LT` 使用了 `var`，则称为隐式类型迭代变量，其类型是从表达式 `E` 获取的 `Enumerator` 对象的元素类型。迭代变量不能从 `foreach` 块所使用的 `语句（S）` 中更新，否则会发生编译时错误，如下所示，当尝试从 `foreach` 语句的语句块中更新迭代变量 `number` 时（如列表 9-1 所示）。

`Error 19  Cannot assign to 'number' because it is a 'foreach iteration variable'`

***列表 9-1.** 一个 Foreach 语句示例*

```csharp
using System;
using System.Collections.Generic;

namespace Ch09
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>
            {
                1,2,3,4,4,6,7,8,9,10
            };

            foreach (int number in numbers)
            {
                Console.Write("{0}\t", number);
            }
        }
    }
}
```

列表 9-1 中的程序产生以下输出：

`1       2       3       4       4       6       7       8       9       10`

### Foreach 的内部机制

在以下部分中，我们将探究 C# 编译器在编译时如何处理 `foreach` 语句，以及当程序中使用 `foreach` 语句时，CLR 在运行时如何处理它。

#### 编译时

C# 编译器在开始迭代集合之前，会为 `foreach` 语句确定表达式 `E`（在 `foreach` 声明中）的集合类型、枚举器类型（从 `E` 获取枚举器类型）和元素类型（`foreach` 声明中迭代变量的类型）。为了确定集合类型、枚举器类型和元素类型，C# 编译器会完成各种检查，如下面的部分所述。

##### 数组类型

如果 `表达式（E）` 的类型 `T` 是数组类型，则存在从 `T` 到 `IEnumerable` 接口的隐式引用转换（因为 `System.Array` 实现了此接口）。集合类型是 `IEnumerable` 接口，枚举器类型是 `IEnumerator` 接口，元素类型是数组类型 `T` 的元素类型。`IEnumerable` 和 `IEnumerator` 定义在 `System.Collections` 命名空间中。

##### 动态类型

如果 `foreach` 语句中使用的 `表达式（E）` 的类型 `T` 是动态的，则存在从表达式到 `IEnumerable` 接口的隐式转换。


#### 其他

如果在数组和动态类型检查阶段无法确定集合类型，则 C# 编译器会判断类型 `T` 是否包含合适的 `GetEnumerator` 方法。如果找到了 `GetEnumerator`，则执行以下操作：

> * 检查 `GetEnumerator` 方法的返回类型 `E` 是否为类、结构或接口类型，否则终止操作。
> * 在 `E` 上执行成员查找，查找属性 `Current` 和方法 `MoveNext`。若查找返回 true，则继续操作，否则终止操作。

在确定了集合类型 `T`、枚举器类型 `E` 以及元素类型之后，CLR 开始迭代该集合。

### 运行时

从代码清单 9-1 可以看出，C# 编译器找到了 `numbers` 的集合类型，即 `System.Collections.Generic.IEnumerable'1<int32>`，并从 `numbers` 中获取了 `Enumerator` 对象 `System.Collections.Generic.IEnumerator'1<int32>`。它遍历该 `Enumerator` 对象，从 `numbers` 中获取值并赋给迭代变量 `number`。图 9-1 展示了基于代码清单 9-1 的示例，`foreach` 语句在运行时的执行过程。

![images](img/9781430248606_Fig09-01.jpg)

***图 9-1.** 运行时的 foreach*

图 9-1 展示了：

> * CLR 通过对 `numbers`（代码清单 9-1 中使用）确定的集合类型调用其 `GetEnumerator` 方法，从 `numbers` 集合中获取 `Enumerator` 对象。
> * CLR 调用 `Enumerator` 的 `MoveNext` 方法，若 `MoveNext` 方法返回 true，则调用 `get_Current` 方法从集合中获取当前项，并处理该元素（如果存在）。

CLR 会持续调用 `Enumerator` 对象的 `MoveNext` 方法，直到 `MoveNext` 方法返回 false。

### foreach 执行的内部机制

我们使用 `ildasm.exe` 工具对代码清单 9-1 进行反编译，以了解 CLR 如何处理 `foreach` 语句，如代码清单 9-2 所示。

***代码清单 9-2.** foreach 语句的 IL 代码*

```
.method private hidebysig static void  Main(string[] args) cil managed
{
  .entrypoint
  // Code size       161 (0xa1)
  .maxstack  2
  .locals init (
            [0] class [mscorlib]System.Collections.Generic.IList'1<int32>
                numbers,
            [1] int32 number,
            [2] class [mscorlib]System.Collections.Generic.List'1<int32>
                '<>g__initLocal0',
            [3] class [mscorlib]System.Collections.Generic.IEnumerator'1<int32>
                CS$5$0000,
            [4] bool  CS$4$0001)
  IL_0000:  nop
  IL_0001:  newobj instance void class
             [mscorlib]System.Collections.Generic.List'1<int32>::.ctor()
  IL_0006:  stloc.2
  IL_0007:  ldloc.2
  IL_0008:  ldc.i4.1
  IL_0009:  callvirt   instance void class
             [mscorlib]System.Collections.Generic.List'1<int32>::Add(!0)
/* 其余 Add 方法调用已省略 */

/* 获取 Enumerator */
/* CLR 将 IL_0001 处实例化的集合中的 Enumerator 对象加载到计算堆栈上 */
  IL_005d:  callvirt   instance class
            [mscorlib]System.Collections.Generic.IEnumerator'1<!0> class
            [mscorlib]System.Collections.Generic.IEnumerable'1<int32>::
            GetEnumerator()

/* 将从 IL_005d 返回的 Enumerator 对象存储到局部变量 CS$5$0000（位置 3）中 */
  IL_0062:  stloc.3

/* 使用 foreach 语句时，编译器将 foreach 迭代块包装到 try 块中 */
  .try
  {
/* 将程序控制权转移到 IL_007f，从位置 3 的局部变量加载 Enumerator 对象 CS$5$0000，并从这里继续操作 */
    IL_0063:  br.s     IL_007f

/* CLR 将 IL_0001 处实例化的集合类型中的 Enumerator 对象加载到计算堆栈上 */
    IL_0065:  ldloc.3

/* Enumerator 的 get_Current 方法返回当前元素 */
    IL_0066:  callvirt instance !0 class
               [mscorlib]System.Collections.Generic.IEnumerator'1<int32>::
              get_Current()

/* 将从 IL_0066 返回的值存储到局部变量区的位置 1，并执行相关操作 */
    IL_006b:  stloc.1
    IL_006c:  nop
    IL_006d:  ldstr    "{0}\t"
    IL_0072:  ldloc.1
    IL_0073:  box       [mscorlib]System.Int32
    IL_0078:  call      void [mscorlib]System.Console::Write(string, object)
    IL_007d:  nop
    IL_007e:  nop

/* CLR 将 IL_0001 处实例化的集合类型中的 Enumerator 对象加载到计算堆栈上 */
    IL_007f:  ldloc.3

/* 执行 MoveNext 方法，以确定是否还能进一步迭代集合。
 * MoveNext 方法返回一个布尔值，若为 true 则继续遍历列表，
 * 若为 false 则执行 finally 块以终止迭代 */
    IL_0080:  callvirt  instance bool
               [mscorlib]System.Collections.IEnumerator::MoveNext()
    IL_0085:  stloc.s   CS$4$0001
    IL_0087:  ldloc.s   CS$4$0001

/* 将程序控制权转移到 IL_0065 以继续迭代。
 * 如果 IL_0080 处的 MoveNext 返回 true */
    IL_0089:  brtrue.s  IL_0065
    IL_008b:  leave.s   IL_009f
  }  // 结束 .try

finally /* finally 块无论何种情况都会执行，用于释放迭代器 */
  {
    IL_008d:  ldloc.3
    IL_008e:  ldnull
    IL_008f:  ceq
    IL_0091:  stloc.s    CS$4$0001
    IL_0093:  ldloc.s    CS$4$0001
    IL_0095:  brtrue.s   IL_009e
    IL_0097:  ldloc.3
    IL_0098:  callvirt   instance void [mscorlib]System.IDisposable::Dispose()
    IL_009d:  nop
    IL_009e:  endfinally
  }  // 结束处理程序

  IL_009f:  nop
  IL_00a0:  ret
}
```

![Images](img/square.jpg) **注意：** `br.s` target: 跳转到目标。
`brtrue.s` target: 如果值非零（true），则跳转到目标。

我们来分析代码清单 9-2，以理解底层 `foreach` 的执行过程。

#### 获取枚举器

在 `IL_005d` 处，CLR 通过调用在 `IL_0001` 处实例化的集合类型 `List'1<int32>` 的 `GetEnumerator` 方法来获取 `Enumerator` 对象。`GetEnumerator` 方法成功返回后，CLR 将该迭代器对象存储到 `Main` 方法局部变量区的 `CS$5$0000` 中。

#### 执行 MoveNext

当程序控制权转移到 `IL_0063` 时，它将控制权转移到 `IL_007f`，以调用 `MoveNext` 方法，该方法属于从 `IL_005d` 的 `GetEnumerator` 方法返回的 `Enumerator` 对象。CLR 加载存储在局部变量区位置 3 的 `Enumerator` 对象 `CS$5$0000`，并调用该 `Enumerator` 对象的 `MoveNext` 方法，以确保能够对集合进行迭代。当 `MoveNext` 方法返回 true 时，CLR 使用当前迭代的项处理与 `foreach` 语句关联的内嵌语句。

为了获取当前项，CLR 将程序控制权转移到 `IL_0065`，并加载存储在局部变量区位置 3 的 `Enumerator` 对象。通过在 `IL_0066` 处调用 `Enumerator` 对象的 `get_Current` 方法，从 `Enumerator` 对象获取当前项。在 `IL_006b` 到 `IL_007e` 之间，CLR 处理迭代的项，例如，将其作为输出显示在控制台上。


##### 迭代结束

当 CLR 调用 `IL_0080` 处的 `MoveNext` 方法且返回 true 时，CLR 会继续执行，如“执行 `MoveNext`”一节所述。当返回 false 时，CLR 执行 `IL_008b` 处的 `leave` 指令，该指令将执行定义在 `IL_008d` 到 `IL_009e` 之间的最近 `finally` 块。执行完 `IL_008d` 到 `IL_009e` 的指令后，CLR 将程序控制权转移到 `IL_009f`，并从 `IL_00a0` 处返回此方法。

`MoveNext` 方法返回 false 表示集合对象中没有更多可迭代的项，即操作已结束。

到目前为止，我们已经探讨了 `foreach` 语句在 C# 中的工作方式；现在我们将了解如何在迭代器块中使用 `foreach` 语句，并深入探讨迭代器在 C# 中的用法。

## 迭代器

当使用迭代器块（包含一个或多个 `yield` 语句的代码块）实现函数成员时，该成员被称为 `迭代器`。当 C# 编译器在方法中发现任何 `yield` 语句时，它会生成一个 `类`，该类是一个状态机，用于实现迭代器块中所表达的行为。在每个 `yield` 语句处，控制权返回给调用方，但 CLR 会将被调用方的状态维护到编译器为其生成的状态机中。迭代器块可以如图 9-2 所示进行声明。

![images](img/9781430248606_Fig09-02.jpg)

***图 9-2.** 迭代器声明*

迭代器块的返回类型为以下之一：

> *   *枚举器*：`System.Collections.IEnumerator` 或 `System.Collections.Generic.IEnumerator<T>`。
> *   *可枚举类型*：`System.Collections.IEnumerable` 或 `System.Collections.Generic.IEnumerable<T>`。

让我们来看一下代码清单 9-3 中提供的示例，其中使用 `yield` 关键字为 `Power` 方法定义了一个迭代器块。`Power` 方法根据给定的指数计算一个数的幂，并返回当前迭代的项（即该数的幂）给调用方。它会继续迭代，直到达到终止条件（`counter++ < exponent`）。

***代码清单 9-3.** 迭代器示例*

```csharp
using System;
using System.Collections;

namespace Ch09
{
    class Program
    {
        static void Main(string[] args)
        {
            int currentExponent = 0;
            int iterationPhase = 0;
            Console.WriteLine("{0,10}\t{1,10}\t{2,10}",
                    "Iteration Phase", "Power", "Next Power will be");
            foreach (int i in Power(2, 4))
            {
                currentExponent = i;
                Console.Write("{0,9}\t{1,9}",
                    ++iterationPhase, currentExponent);
            }
        }

        public static IEnumerable Power(int number, int exponent)
        {
            int counter = 0;
            int result = 1;
            while (counter++ < exponent)
            {
                result = result * number;
                yield return result;
                Console.WriteLine("\t{0,9}x{1}\t\u25BC", result, number);
            }
        }
    }
}
```

该程序将产生以下输出：

```
Iteration Phase      Power         Next Power will be
        1              2            2x2            ▼
        2              4            4x2            ▼
        3              8            8x2            ▼
        4              16           16x2           ▼
```

代码清单 9-3 展示了 CLR 从 `foreach` 语句调用 `Power` 方法并计算一个数的幂。只要 `while` 语句中指定的条件（`counter++ < exponent`）成立，`Power` 方法就会被调用。每次迭代时，CLR 在后台将 `Power` 方法的状态维护在 C# 编译器生成的状态机 `<Power>d__0` 中。状态机中存储的状态用于遍历集合。每次迭代，CLR 从状态机加载状态，并将状态更改为运行状态以继续操作。它会检查条件（`while` 语句中指定的条件），判断下一次迭代是否有效以继续，将状态及相关信息存回状态机，然后返回调用方。只要状态机的 `MoveNext` 方法调用返回 true，CLR 就会继续此操作。

`<Power>d__0` 状态机是从代码清单 9-3 生成的可执行文件中使用 `ildasm.exe` 工具提取出来的，如图 9-3 所示。

![images](img/9781430248606_Fig09-03.jpg)

***图 9-3.** 通过 ildasm.exe 工具探查的 <Power>d__0 状态机*

该状态机实现了 `MoveNext` 方法，用于控制状态机的状态转换。当 `MoveNext` 方法成功返回 true 时，迭代将继续；但如果返回 false，迭代将终止。

### 迭代器内部

在图 9-3 中，我们看到 C# 编译器为代码清单 9-3 生成了 `<Power>d__0` 状态机。在接下来的小节中，我们将深入探讨 `<Power>d__0` 状态机。

#### 迭代器与状态机

`<Power>d__0` 状态机有四种状态，用于维护迭代器块所使用的状态机的状态。表 9-1 列出了 `<Power>d__0` 状态机中用于迭代器块的状态。

![Images](img/tab_9_1.jpg)

##### 状态转换

在 `<Power>d__0` 状态机的状态转换过程中，CLR 会执行为该状态定义的具体任务，如表 9-2 所示。

![Images](img/tab_9_2.jpg)

`<Power>d__0` 状态机的 `MoveNext` 方法负责状态机中的状态转换以处理集合。让我们来探究 `MoveNext` 方法，如图 9-4 所示，其中展示了 `<Power>d__0` 状态机的状态转换。`<Power>d__0` 状态机的 `MoveNext` 方法是使用 .Net Reflector 工具从代码清单 9-3 的代码生成的可执行文件中提取出来的。

![images](img/9781430248606_Fig09-04.jpg)

***图 9-4.** 状态机 <Power>d__0 的状态转换*

### 探索状态机 <Power>d__0

让我们使用 `ildasm.exe` 工具反编译代码清单 9-3 中的代码，以理解迭代器的底层工作方式。反编译后的 IL 代码分为三类：

> *   `Foreach`：在此反编译的 IL 代码块（代码清单 9-4）中，你可以看到 CLR 如何遍历从迭代器块返回的 `Enumerator` 对象。
> *   *状态机的实例化*（`<Power>d__0`）：此方法（代码清单 9-5）实例化状态机 `<Power>d__0` 的一个实例。
> *   *状态机*（`<Power>d__0`）：`<Power>d__0` 状态机的反编译 IL 代码（代码清单 9-6）展示了该状态机的内部实现。



#### 使用 Foreach 语句处理迭代器块

如清单 9-4 所示，我们来反编译`Main`方法的 IL 代码。

***清单 9-4. 反编译后的 Main 方法***

```
.method private hidebysig static void Main(string[] args) cil managed
{
    .entrypoint
    .maxstack 4
    .locals init (
        [0] int32 currentExponent,
        [1] int32 iterationPhase,
        [2] int32 i,
        [3] class [mscorlib]System.Collections.IEnumerator CS$5$0000,
        [4] bool CS$4$0001,
        [5] class [mscorlib]System.IDisposable CS$0$0002)
    L_0000: nop

/* 代码已移除 */
    L_0020: ldc.i4.2
    L_0021: ldc.i4.4

/* 初始化状态机 */
/* Power 方法将返回 <Power>d__0 的实例，该实例封装了迭代器 */
    L_0022: call class [mscorlib]System.Collections.IEnumerable
                   Ch09.Program::Power(int32, int32)

/* 从 L_0022 返回的集合/可枚举对象中获取枚举器 */
    L_0027: callvirt instance class [mscorlib]System.Collections.IEnumerator
                   [mscorlib]System.Collections.IEnumerable::GetEnumerator()
    L_002c: stloc.3

/* 将程序控制转移到 L_005a，以执行枚举器的 MoveNext 方法，
 * 从而判断迭代是否应继续。 */
    L_002d: br.s L_005a
    L_002f: ldloc.3

/* 从枚举器获取当前项 */
    L_0030: callvirt instance object
                   [mscorlib]System.Collections.IEnumerator::get_Current()
    L_0035: unbox.any int32
    L_003a: stloc.2
    L_003b: nop
    L_003c: ldloc.2
    L_003d: stloc.0

/* 处理 L_0030 处枚举器返回的项（如果存在） */
    L_003e: ldstr "{0,9}\t{1,9}"
    L_0043: ldloc.1
    L_0044: ldc.i4.1
    L_0045: add
    L_0046: dup
    L_0047: stloc.1
    L_0048: box int32
    L_004d: ldloc.0
    L_004e: box int32
    L_0053: call void [mscorlib]System.Console::Write(string, object, object)
    L_0058: nop
    L_0059: nop

/* 加载存储在位置 3 的枚举器对象 (CS$5$0000) */
    L_005a: ldloc.3

/* 通过调用 MoveNext 方法检查列表中是否还有任何项，
 * 该方法会返回布尔值 true 或 false，以确定是否还有项 */
    L_005b: callvirt instance bool
                     [mscorlib]System.Collections.IEnumerator::MoveNext()
    L_0060: stloc.s CS$4$0001
    L_0062: ldloc.s CS$4$0001

/* 若返回 true，CLR 将程序控制转移到 L_002f 以继续处理 */
    L_0064: brtrue.s L_002f

/* 若返回 false，CLR 将执行最近的 finally 块，表示迭代结束 */   
    L_0066: leave.s L_0084
    L_0068: ldloc.3
/* 代码已移除 */
    L_0084: nop
    L_0085: ret
/* C# 编译器为 foreach 语句嵌入的 try finally */        
    .try L_002d to L_0068 finally handler L_0068 to L_0084
}
```

在清单 9-4 中，CLR 调用`Enumerator`的`MoveNext`方法来遍历集合。从`IEnumerable`对象中提取的`Enumerator`对象是在`L_0022`处返回的，正如你之前所见，因为 CLR 会为`foreach`语句中使用的表达式找到集合类型。在这种情况下，它将是 C# 编译器生成的枚举器或状态机。

在清单 9-3 中，表达式`Power(2,4)`被用于`foreach`语句，它会实例化 C# 编译器生成的`Enumerator`对象的实例或迭代器块的状态机。在`IL_0027`和`IL_002c`处，CLR 加载并存储从`Power`方法返回的`Enumerator`对象实例。CLR 调用`MoveNext`方法来遍历`Enumerator`对象，持续调用`MoveNext`方法直到`MoveNext`方法返回`false`。

#### 状态机（`<Power>d__0`）的实例化

C# 编译器生成了清单 9-5 所示的存根方法，用于实例化状态机`<Power>d__0`。我们来反编译用于实例化状态机`<Power>d__0`实例的`Power`方法的 IL 存根方法。

***清单 9-5. 反编译后的 Power 方法***

```
.method public hidebysig static class [mscorlib]System.Collections.IEnumerable
        Power(int32 number, int32 exponent) cil managed
{
    .maxstack 2
    .locals init (
        [0] class Ch09.Program/<Power>d__0 d__,
        [1] class [mscorlib]System.Collections.IEnumerable enumerable)
    L_0000: ldc.i4.s -2

/* 实例化 C# 编译器生成的状态机 */
    L_0002: newobj instance void Ch09.Program/<Power>d__0::.ctor(int32)
/* 代码已移除 */

    L_000a: stfld int32 Ch09.Program/<Power>d__0::<>3__number
/* 代码已移除 */

    L_0011: stfld int32 Ch09.Program/<Power>d__0::<>3__exponent
/* 代码已移除 */
}
```

这个存根方法实例化状态机、设置状态机的初始值，并调用状态机`<Power>d__0`的`MoveNext`方法来启动它。在下一节中，我们将详细探讨状态机中这一过程的工作原理。


## 状态机 `<Power>d__0`

清单 9-6 展示了 C# 编译器为 清单 9-3 中 `Power` 方法定义的迭代器块生成的状态机 `<Power>d__0`。状态机 `<Power>d__0` 的核心是 `MoveNext` 方法，它用于控制状态的转换。`MoveNext` 方法将执行以下操作：

* 维护 `Enumerator` 的状态。
* 返回一个指示标志，用于判断迭代是否可行：可行时返回 `true`，否则返回 `false`。同时设置 `Enumerator` 的 `Current` 项，以便 `Enumerator` 对象的消费者可以获取当前项。它通过将状态值设为 1 来将状态变为挂起，并返回一个指示标志给调用者，表明迭代的可能性。
* 在下一次迭代时，CLR 调用 `MoveNext` 方法，该方法会加载状态机的先前状态。CLR 将状态机的状态从挂起变为运行，并执行迭代项的相关代码，例如 清单 9-6 中所示的 `L_0068` 到 `L_00ac`。根据 `while` 语句中指定的循环条件，它会更新相关状态。此过程将持续到迭代完成。

我们来看一下反编译的 `<Power>d__0` 的 IL 代码，如 清单 9-6 所示。

**清单 9-6. 反编译的状态机 `<Power>d__0`**

```cil
.class auto ansi sealed nested private beforefieldinit <Power>d__0
    extends [mscorlib]System.Object
    implements
    [mscorlib]System.Collections.Generic.IEnumerable'1<object>,
    [mscorlib]System.Collections.IEnumerable,
    [mscorlib]System.Collections.Generic.IEnumerator'1<object>,
    [mscorlib]System.Collections.IEnumerator, [mscorlib]System.IDisposable
{
{ /*Code removed*/ }
    .method public hidebysig specialname rtspecialname instance void
        .ctor(int32 <>1__state) cil managed
{ /*Code removed*/ }

    .method private hidebysig newslot virtual final instance bool
        MoveNext() cil managed
    {
        .override [mscorlib]System.Collections.IEnumerator::MoveNext
        .maxstack 3
        .locals init (
            [0] bool CS$1$0000,
            [1] int32 CS$4$0001,
            [2] int32 CS$0$0002,
            [3] bool CS$4$0003)
        L_0000: ldarg.0
        L_0001: ldfld int32 Ch09.Program/<Power>d__0::<>1__state
        L_0006: stloc.1
        L_0007: ldloc.1

        /* Depending on the State of the State machine CLR will
         * switch between State 0 and State 1. For the first time or
         * first iteration, state of the State machine will be 0,
         * The CLR will  transfer the program control to the L_0019.*/
        L_0008: switch (L_0019, L_0017)
        L_0015: br.s L_001b
        L_0017: br.s L_0068
        L_0019: br.s L_0020
        L_001b: br L_00af

        /* The CLR start executing  from L_0020 to L_0066 while the state
        * of the state machine is 0.The CLR will store related information
        * in the state machine.*/
        L_0020: ldarg.0
        L_0021: ldc.i4.m1
        L_0022: stfld int32 Ch09.Program/<Power>d__0::<>1__state
        L_0027: nop
        L_0028: ldarg.0
        L_0029: ldc.i4.0
        L_002a: stfld int32 Ch09.Program/<Power>d__0::<counter>5__1
        L_002f: ldarg.0
        L_0030: ldc.i4.1
        L_0031: stfld int32 Ch09.Program/<Power>d__0::<result>5__2
        L_0036: br.s L_0091
        L_0038: nop
        L_0039: ldarg.0
        L_003a: ldarg.0
        L_003b: ldfld int32 Ch09.Program/<Power>d__0::<result>5__2
        L_0040: ldarg.0
        L_0041: ldfld int32 Ch09.Program/<Power>d__0::number
        L_0046: mul
        L_0047: stfld int32 Ch09.Program/<Power>d__0::<result>5__2
        L_004c: ldarg.0
        L_004d: ldarg.0
        L_004e: ldfld int32 Ch09.Program/<Power>d__0::<result>5__2
        L_0053: box int32
        L_0058: stfld object Ch09.Program/<Power>d__0::<>2__current
        L_005d: ldarg.0
        L_005e: ldc.i4.1
        L_005f: stfld int32 Ch09.Program/<Power>d__0::<>1__state
        L_0064: ldc.i4.1
        L_0065: stloc.0
        L_0066: br.s L_00b3

        /* The CLR start executing  from L_0068 to L_00ac while the state
        * of the state machine is 1.*/
        L_0068: ldarg.0
        L_0069: ldc.i4.m1
        L_006a: stfld int32 Ch09.Program/<Power>d__0::<>1__state
        L_006f: ldstr "\t{0,9}x{1}\t\u25bc"
        L_0074: ldarg.0
        L_0075: ldfld int32 Ch09.Program/<Power>d__0::<result>5__2
        L_007a: box int32
        L_007f: ldarg.0
        L_0080: ldfld int32 Ch09.Program/<Power>d__0::number
        L_0085: box int32
        L_008a: call void
                [mscorlib]System.Console::WriteLine(string, object, object)
        L_008f: nop
        L_0090: nop

        /* For State 1, CLR will keep continue to execute the
        * IL instruction from L_0091 to L_00ac (while loop) to
        * check the whether the <counter>5__1++ < this.exponent
        * condition meet*/
        L_0091: ldarg.0
        L_0092: dup
        L_0093: ldfld int32 Ch09.Program/<Power>d__0::<counter>5__1
        L_0098: dup
        L_0099: stloc.2
        L_009a: ldc.i4.1
        L_009b: add
        L_009c: stfld int32 Ch09.Program/<Power>d__0::<counter>5__1
        L_00a1: ldloc.2
        L_00a2: ldarg.0
        L_00a3: ldfld int32 Ch09.Program/<Power>d__0::exponent
        L_00a8: clt
        L_00aa: stloc.3
        L_00ab: ldloc.3

        /* On true transfer the control to the L_0038 */
        L_00ac: brtrue.s L_0038

        L_00ae: nop
        L_00af: ldc.i4.0
        L_00b0: stloc.0
        L_00b1: br.s L_00b3
        L_00b3: ldloc.0
        L_00b4: ret
    }

    .method private hidebysig newslot virtual final instance class
        [mscorlib]System.Collections.Generic.IEnumerator'1<object>
        System.Collections.Generic.IEnumerable<System.Object>.GetEnumerator()
        cil managed {}
    .method private hidebysig newslot virtual final instance class
        [mscorlib]System.Collections.IEnumerator
        System.Collections.IEnumerable.GetEnumerator() cil managed {}
    .method private hidebysig newslot virtual final instance void
        System.Collections.IEnumerator.Reset() cil managed {}
    .method private hidebysig newslot virtual final instance void
        System.IDisposable.Dispose() cil managed {}
}
```


```csharp
    .property instance object
              System.Collections.Generic.IEnumerator<System.Object>.Current
    {
        .get instance object Ch09.Program/<Power>d__0::
        System.Collections.Generic.IEnumerator<System.Object>.get_Current()
    }

    .property instance object System.Collections.IEnumerator.Current
    {
        .get instance object Ch09.Program/<Power>d__0::
             System.Collections.IEnumerator.get_Current()
    }

    .field private  int32         <>1__state
    .field private  object        <>2__current
    .field public   int32         <>3__exponent
    .field public   int32         <>3__number
    .field private  int32         <>l__initialThreadId
    .field public   int32         <counter>5__1
    .field public   int32         <result>5__2
    .field public   int32         exponent
    .field public   int32         number
}
```

清单 9-6 展示了状态机 `<Power>d__0`，它表明状态控制由 CLR 在运行时负责。在下一节中，我们将探讨 清单 9-6 的运行时行为，这也是由 CLR 负责的。

### 前状态 (0)

在前状态 (0) 中，CLR 将程序控制转移到 `L_0020`，并执行直到 `L_0066` 的指令以处理结果。在此过程开始时，CLR 在 `L_0021` 将状态机的状态设置为运行状态 -1，并继续处理。CLR 通过将程序控制从 `L_0036` 转移到 `L_0091`，在开始任何进一步处理之前检查循环条件的状态。在执行指令时，CLR 在 `L_00a8` 将 `<counter>5__1` 与 `exponent` 进行比较。如果在 `L_00a8` 返回 true，CLR 将程序控制从 `L_00ac` 移动到 `L_0038`，开始处理 `result`。否则，它将程序控制从 `L_00ae` 转移到 `L_00b4`，从 `MoveNext` 方法返回。

另一方面，当完成计算结果的处理后，它在 `L_005e` 和 `L_0066` 将状态机的状态设置为挂起状态 (1)，然后 CLR 再次将控制转移到 `L_00b3`，从 `MoveNext` 方法返回以终止本轮迭代。

图 9-5 将帮助你更深入地理解 `<Power>d__0` 的状态转换。

![images](img/9781430248606_Fig09-05.jpg)

***图 9-5.** 迭代器内部*

### 挂起状态 (1)

在下一次迭代中，当 CLR 调用 `MoveNext` 方法时，它将确定状态机的状态为挂起 (1)，即之前设置的状态。CLR 执行为挂起状态 (1) 定义的代码块，该代码块位于 `L_0068`。在 `L_0068` 的下一条指令中，CLR 在 `L_0069` 将状态机的状态更改为运行 (-1)。它开始处理上一次迭代中的结果，从 `L_006a` 到 `L_0090`。CLR 执行以下处理并产生以下结果：

`Console.WriteLine("\t{0,9}x{1}\t\u25BC", result, number);`

完成后，CLR 继续执行并到达 `L_0091`。在 `L_0091` 到 `L_00ac` 之间，CLR 将检查循环条件，判断是否可能继续遍历迭代器。在 `L_00a8` 处，`clt` 指令将 `<counter>5__1` 与 `exponent` 进行比较。如果返回 true，CLR 将程序控制从 `L_00ac` 移动到 `L_0038`，以处理下一个迭代项。CLR 将 `result` 存储在状态机中以供下次处理，并在 `L_0064` 将状态机的状态设回挂起 (1)。然后从 `L_0066` 的 `MoveNext` 方法返回到调用方。

![Images](img/square.jpg) **注意：** `ldc.i4.m1`：将 -1 作为 int32 推送到堆栈上。  
`ldc.i4.1`：将 1 作为 int32 推送到堆栈上。  
`Clt`：如果 value1 小于 value2 则推送 1，否则推送 0。

#### 检查状态机的内存

图 9-6 展示了使用 `windbg.exe` 工具调试由 清单 9-3 生成的可执行文件时捕获的内存信息。它显示了 `<Power>d__0` 状态机在 `Main` 方法中使用的 `foreach` 语句中遍历枚举器时的状态，以及每次迭代中 `Main` 方法的堆栈信息。

以下命令在 `windbg.exe` 工具中运行，用于在运行 清单 9-3 的可执行代码时设置断点。

```bash
!bpmd Ch09.exe Ch09.Program.Main
!bpmd Ch09.exe Ch09.Program.Power
!bpmd Ch09.exe Ch09.Program+<Power>d__0.MoveNext
!g
```

每次迭代中，在 `windbg.exe` 工具中执行 `Run` 命令后设置断点，以获取状态机 `<Power>d__0` 和 `Main` 方法的状态。

```bash
!clrstack -a
/* 0x018a4224 是 <Power>d__0 实例的地址 */
!dumpobj 0x018a4224
p
```

让我们看一下捕获到的 清单 9-3 可执行文件的内存信息，如 图 9-6 所示。

![images](img/9781430248606_Fig09-06.jpg)

***图 9-1.** 使用 windbg.exe 工具调试 清单 9-3 时的内存信息*

图 9-6 表明，除第 1 次和第 2 次迭代外，每次迭代 CLR 都会将状态机的状态设置为挂起 (1)。此外，每次迭代后，CLR 都会使用 `<Power>d__0` 的实例来存储状态机的状态。

## 小结

在本章中，我们通过一个示例程序学习了 `foreach` 语句和迭代器块的使用。C# 编译器使用 `try` `catch` 块包装 `foreach` 语句中使用的代码块。它根据枚举器对象的 `MoveNext` 方法返回的布尔值来遍历集合。你还学习了 C# 编译器为迭代器块生成的状态机如何在遍历集合时维护迭代状态。下一章我们将探讨字符串数据类型。

## 第 10 章

![images](img/3squ.jpg)

## 字符串数据类型

本章将讨论 Microsoft .NET Framework 中使用 C# 语言的字符串数据类型。首先我将展示 CLR 如何在 .NET 中实例化字符串。然后我将讨论字符串不可变性，CLR 通过它确保字符串一旦创建就不能被更改，并检查其内容、字符串中的链式操作以及 .NET Framework 中用于字符串的各种拼接技术。

在本章中，我会引用 `StringBuilder`，这是一个可以高效生成字符串的类。它也可以用于操作字符串，例如追加、插入或删除字符串。你将看到此类在多个示例中的使用，但直到本章后面部分我才会详细说明 `StringBuilder` 类的内部工作原理。我们将检查 `StringBuilder` 的构造函数以及 `加法`、`插入` 和 `删除` 操作，以了解 CLR 在使用 `StringBuilder` 生成字符串时如何处理字符串。


## .NET 中的字符串

在 C# 中，可以使用 `Int32` 数据类型表示诸如 1、2、3 等数字，使用 `char` 数据类型表示诸如 `'A'`、`'B'`、`'C'` 等字符。如果要表示单词、句子等，则可以使用 `String` 数据类型。在 .NET 中，C# 的 `string` 是一个密封类，定义在 `mscorlib.dll` 程序集的 `System` 命名空间中（位于 `C:\Windows\Microsoft.NET\Framework\v4.0.30319\mscorlib.dll`），如图 10-1 所示。

![images](img/9781430248606_Fig10-01.jpg)

图 10-1. `System.String` 命名空间中的 `String` 类

使用 `ildasm.exe` 提取的 `String` 类的类定义如代码清单 10-1 所示。

代码清单 10-1. .NET 中 `String` 类的定义

```csharp
.class public auto ansi serializable sealed beforefieldinit String
    extends
        System.Object
    implements
        System.IComparable, System.ICloneable, System.IConvertible,
        System.IComparable'1<string>, System.Collections.Generic.IEnumerable'1<char>,
        System.Collections.IEnumerable, System.IEquatable'1<string>
```

因此，根据类定义可以看出，`string` 类派生自 `System.Object`。由于它是密封的，因此无法从 `String` 类继承类型。由于 `String` 类实现了 `IEnumerable'1<char>` 接口，因此你将能够对 `String` 使用 Linq 功能（在第 12 章中讨论）。代码清单 10-2 给出了一个使用 C# 的 .NET 中 `String` 的示例。

代码清单 10-2. `String` 示例

```csharp
using System;
using System.Text;
namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            string bookName = "Expert C# 5.0: with the .NET 4.5 Framework";
            /* CLR will create a String with - by repeating the number
             * of the Length of the bookName string .*/
            string dashedLine = new string('-', bookName.Length);
            StringBuilder sb = new StringBuilder("by Mohammad Rahman");

            Console.WriteLine("{0}\n{1}\n{2}",
                bookName,          /* C# Compiler include the String Literal
                                    * used in bookName in metadata */
                dashedLine,        /* C# Compiler does not include the
                                    * String Literal used in dashedLine
                                    * in metadata */
                sb.ToString());    /* C# Compiler include the String Literal
                                    * used in the constructor in metadata and
                                    * will construct the String at runtime
                                    * using StringBuilder */
        }
    }
}
```

在代码清单 10-2 中，`bookName` 被声明为 `String` 类型，并赋值为字符串字面量 `Expert C# 5.0: with the .NET 4.5 Framework`；`dashedLine` 使用一个 `char` 构造；`StringBuilder` 用于构造 `string`。当该程序执行时，将产生以下输出：

```
Expert C# 5.0: with the .NET 4.5 Framework
--------------------------------------------------------
by Mohammad Rahman
```

让我们使用 `ildasm.exe` 打开代码清单 10-2 中程序的可执行文件，查看元数据信息。当 C# 编译器编译代码清单 12-2 中的代码时，它会将 `Program` 类中使用的字符串字面量嵌入到可执行文件的 `User Strings` 节中，如图 10-2 所示。

![images](img/9781430248606_Fig10-02.jpg)

图 10-2. MetaInfo 的 User Strings 节中的字符串字面量

C# 编译器将 `Expert C# 5.0: with the .NET 4.5 Framework`、`by Mohammad Rahman` 和 `{0}\n{1}\n{2}` 字符串字面量嵌入到可执行文件的元数据中，CLR 在需要时会使用它们。

## String 对象的实例化

如前所述，`String` 类派生自 `System.Object`，因此 `String` 是引用类型，在执行使用 `String` 的程序时它将位于堆中。然而，相比于其他引用类型，CLR 在实例化 `String` 实例时会稍有不同。让我们使用代码清单 10-3 中的示例进一步探讨。

代码清单 10-3. C# 字符串创建演示

```csharp
using System;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            string book = LoadStringLiteral();
        }
        static string LoadStringLiteral()
        { return "Expert C# 5.0: with the .NET 4.5 Framework"; }
    }
}
```

使用 `ildasm.exe` 对代码清单 10-3 程序进行反编译得到的 IL 代码（通过 .NET Reflector）如代码清单 10-4 所示。

代码清单 10-4. 代码清单 10-3 中程序的 IL 代码

```csharp
.class private auto ansi beforefieldinit Program
    extends [mscorlib]System.Object
{
    /* Code removed */
    .method private hidebysig static string LoadStringLiteral() cil managed
    {
       .maxstack 1
       .locals init (
           [0] string CS$1$0000)
       L_0000: nop
       /* String literal embedded by the C# compiler */
       L_0001: ldstr "Expert C# 5.0: with the .NET 4.5 Framework"
       L_0006: stloc.0
       L_0007: br.s L_0009
       L_0009: ldloc.0
       L_000a: ret
    }

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 1
        .locals init (
            [0] string book)
        L_0000: nop
        L_0001: call string Ch10.Program::LoadStringLiteral()
        L_0006: stloc.0
        L_0007: ret
    }
}
```

### CLR 如何处理字符串实例化

让我们分析代码清单 10-4 中的代码，以更好地理解 C# 中`String`创建的概念。

首先，在运行时，当 CLR 执行`Main`方法时，它会即时编译（JIT）`Main`方法的 IL 代码，但此时`LoadStringLiteral`方法不会被 JIT 编译，如下所示。

让我们在使用 `windbg.exe` 调试时，查看代码清单 10-3 中 `Program` 类的 `MethodDesc Table`。

```
MethodDesc Table
Entry         MethodDesc        JIT                 Name
55c8a7e0      55a64934          PreJIT              System.Object.ToString()
55c8e2e0      55a6493c          PreJIT              System.Object.Equals(System.Object)
55c8e1f0      55a6495c          PreJIT              System.Object.GetHashCode()
55d11600      55a64970          PreJIT              System.Object.Finalize()
001dc019      001d3808          NONE                Ch10.Program..ctor()
003b0070      001d37f0          JIT                 Ch10.Program.Main(System.String[])
003b00c0      001d37fc          NONE                Ch10.Program.LoadStringLiteral()
```

如你所见，对于 `Program` 类的 `MethodDesc Table`，`LoadStringLiteral` 方法尚未被 JIT 编译，因此堆中不会有任何与字符串字面量 `Expert C# 5.0: with the .NET 4.5 Framework` 相关的地址。

其次，一旦 CLR 开始执行经过 JIT 编译的 `LoadStringLiteral` 方法，它会使用字符串字面量 `Expert C# 5.0: with the .NET 4.5 Framework` 实例化一个 `String` 实例，并将其存储在堆中，然后将该 `String` 的地址作为引用传回 `LoadLiteralString` 方法的栈，如图 10-3 所示。

![images](img/9781430248606_Fig10-03.jpg)

***图 10-3.** 字符串的实例化*

从图 10-3 可以看出，在 `LoadStringLiteral` 方法预 JIT 状态下，堆中没有字符串字面量 `Expert C# 5.0: with the .NET 4.5 Framework` 的任何地址。当 CLR 对 `LoadStringLiteral` 进行 JIT 编译并开始执行时，它使用该字面量在堆中实例化一个 `string` 实例，并将引用（地址 `0x01eeb91c`）传回 `LoadStringLiteral` 方法，该引用将存储在局部变量 `CS$1$0000` 中，如代码清单 10-4 所示。

![Images](img/square.jpg) **注意** `ldstr`：`ldstr` 指令推送一个新的字符串对象，该对象表示元数据中存储为 `string` 的字面量（即字符串字面量）。

分析执行代码清单 10-3 时的栈信息，将进一步理解 .NET 中的字符串创建。图 10-4 显示了执行代码清单 10-3 中 `Program` 类的 `Main` 和 `LoadStringLiteral` 方法时的栈信息。

### 检查 CLR 将字符串加载到堆时的内存情况

`Main` 方法的局部变量部分包含 `book` 字符串的变量（变量位置 `0x001ef09c`），用于存储从 `LoadStringLiteral` 方法获取的数据。当 CLR 开始执行 `LoadStringLiteral` 方法时，它会将从堆中获取的 `book` 字符串的地址（`0x01eeb91c`）存储到局部变量中（`0x001ef08c` 指向代码清单 10-4 中的 `CS$1$0000`），如图 10-4 所示。

![images](img/9781430248606_Fig10-04.jpg)

***图 10-4.** 执行代码清单 10-3 时的栈信息*

从图 10-4 可以看出，在 `windbg.exe` 中执行 `dumpobj` 命令时，堆中的地址 `0x01eeb91c` 指向字符串字面量 `Expert C# 5.0: with the .NET 4.5 Framework`。

```
0:000> !dumpobj 0x01eeb91c
Name:           System.String
MethodTable:    565af9ac
EEClass:        562e8bb0
Size:           84(0x54) bytes
File:           C:\Windows\Microsoft.NET\assembly\GAC_32\mscorlib\
                v4.0_4.0.0.0__b77a5c561934e089\mscorlib.dll
String:         Expert C# 5.0: with the .NET 4.5 Framework
```

在 .NET 中，你可以使用 `char` 数组实例化一个 `string` 对象，如代码清单 10-5 所示。

***代码清单 10-5.** 使用字符数组构造字符串*

```csharp
using System;
namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            string book = new String(new char[]
            {
                'E',    'x',    'p',    'e',    'r',    't',    ' ',    'C',    '#',
                ' ',    '5',    '.',    '0',    ':',    ' ',    'w',    'i',    't',
                'h',    ' ',    't',    'h',    'e',    ' ',    '.',    'N',    'E',
                'T',    ' ',    '4',    '.',    '5',    ' ',    'F',    'r',    'a',
                'm',    'e',    'w',    'o',    'r',    'k'
            });
            Console.WriteLine(book);
        }
    }
}
```

该程序将产生以下输出：

```
Expert C# 5.0: with the .NET 4.5 Framework
```

要理解使用 `char` 数组构造 `string` 的过程，你需要查看 C# 编译器为代码清单 10-5 生成的 IL 代码。

### 使用字符数组实例化字符串

代码清单 10-6 中的反编译 IL 代码展示了 CLR 在运行时如何使用 `char` 数组实例化 `string` 对象。

***代码清单 10-6.** 代码清单 10-5 源代码对应的 IL 代码*

```csharp
.class private auto ansi beforefieldinit Program
    extends [mscorlib]System.Object
{
    .method public hidebysig specialname rtspecialname instance void
            .ctor() cil managed
    {
        /* 代码已移除 */
    }

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 3
        .locals init (
            [0] string book)
        L_0000: nop
        L_0001: ldc.i4.s 0x2a

        L_0003: newarr char
        /* 代码已移除 */

        /* CLR 创建字符串对象的新实例，并将地址传递给计算栈。*/
        L_0013: newobj instance void [mscorlib]System.String::.ctor(char[])

        /* 从计算栈顶部取出地址，存储到 Main 方法栈的 Locals 部分位置 0 的 book 变量中。*/
        L_0018: stloc.0

        /* 将局部变量 book 的地址从方法栈加载到计算栈 */
        L_0019: ldloc.0

        L_001a: call void [mscorlib]System.Console::WriteLine(string)
        L_001f: nop
        L_0020: ret
    }
}
```

让我们分析代码清单 10-6 中的代码，以理解使用 `char` 数组进行 `String` 实例化的过程。

## CLR 如何处理从字符数组实例化字符串

`Main` 方法中的 `L_0003` 标签会创建一个大小为 `0x2a`（42）的 `char` 数组，并将所有相关字符（例如 `'E'`、`'x'` 等）存入其中。CLR 会在 `L_0013` 处使用这个数组，通过 `newobj` 指令实例化一个 `string` 对象。

![图片](img/square.jpg) **注意** `newobj`：`newobj` 指令会在堆上分配类的新实例，并将初始化后的对象引用推送到栈上。

图 10-5 展示了以字符数组作为 `string` 类的输入来实例化字符串的过程。

![图片](img/9781430248606_Fig10-05.jpg)

***图 10-5.** 使用字符数组实例化字符串*

## 字符串能容纳多少字符？

在 `string` 类型中，查看 `string` 类的构造函数就会发现，你几乎可以存储 20 亿个字符：

```csharp
/* count - 表示重复字符 c 的次数，用于构造新的字符串对象 */
public extern String (char c, int count);
```

其中 `count` 的类型是 `int`。`int` 的最大值为 `0x7fffffff`（2147483647），大约 20 亿，这个数量的字符可以存储在一个 `string` 对象中。

## 字符串与方法链

方法链使用一种机制，允许你在同一行中调用一系列方法（每个方法都返回它所在类的同一类型）。例如，如果一个类 `C` 定义了方法 `Ma` 到 `Mz`，并且每个方法都返回类型 `C`，那么根据方法链机制，你可以这样调用每个方法：

`Ma().Mb().Mc()......Mz()`

清单 10-7 展示了如何在 `Book` 类上实现方法链。

***清单 10-7.** 字符串类型的方法链示例*

```csharp
using System;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            Book book = new Book();
            Console.WriteLine(
                book.
                SetBookName("Expert C# 5.0: with the .NET 4.5 Framework").
                SetPublishedYear(2012).ToString());
        }
    }

    public class Book
    {
        private string bookName = default(string);
        private Int32 publishedYear = default(int);

        public Book SetBookName(string nameOfTheBook)
        {
            bookName = nameOfTheBook;
            return this;
        }

        public Book SetPublishedYear(int yearOfThePublication)
        {
            publishedYear = yearOfThePublication;
            return this;
        }

        public override string ToString()
        {
            return string.Format("{0}:{1}", bookName, publishedYear);
        }
    }
}
```

`Book` 类具有 `SetBookName` 和 `SetPublishedYear` 方法，这些方法返回类型 `Book`，如图 10-6 所示。

![图片](img/9781430248606_Fig10-06.jpg)

***图 10-6.** 方法链*

因此，你可以将 `SetBookName` 和 `SetPublishedYear` 方法作为一系列方法调用来使用，例如：

`book.SetBookName("Jupiter").SetPublishedYear(9999)`

该程序将产生以下输出：

`Expert C# 5.0: with the .NET 4.5 Framework : 2012`

## 字符串是不可变的

不可变对象是指其实例化后状态无法改变的对象。类似地，字符串默认是不可变的（即，每当你创建一个 `string` 对象，就无法修改该字符串的内容，除非创建它的新实例）。本节将通过分析 `string` 对象的运行时行为，更详细地探讨 .NET 中字符串的不可变行为。

清单 10-8 展示了当你尝试修改 `string` 对象的内容时，C# 编译器会引发编译错误。

***清单 10-8.** 修改字符串内容*

```csharp
using System;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            string bookName = "A book name.";

            /* 替换整个字符串 */
            bookName = "Expert C# 5.0: with the .NET 4.5 Framework";

            /* 编译器会在这里生成错误 */
            bookName[2] = 'A';
        }
    }
}
```

在清单 10-8 中，变量 `bookName` 被声明为 `string`，字面值为 `A book name`。替换 `bookName` 变量的全部内容是可行的，但无法修改 `bookName` 字符串的第一个、第二个或任何单个字符/部分。当你尝试编译清单 10-8 中的代码时，C# 编译器将产生以下错误：

`Error 107 Property or indexer 'string.this[int]' cannot be assigned to -- it is read only J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch10\Program.cs 11 13 Ch10`

根据编译器生成的错误消息，你可以看到 `string` 类有一个索引属性，它接受 `int` 类型的输入并返回指定位置的字符。让我们使用 `ildasm.exe` 或 `NETReflector` 来探索 `string` 类的 `index`，你将看到 `string` 类的 `index` 属性的代码。清单 10-9 展示了 `string` 类的 `index` 属性以及从 `string` 类的 IL 代码转换而来的 C# 代码版本。

***清单 10-9.** 字符串类的索引*

```csharp
public char this[int index]
{
    get; /* 没有 set，因此成为只读属性 */
}
```

`string` 类的 `index` 属性显示它是 `readonly` 的，只定义了 `get` 方法。因此，在 .NET 中，每当需要对字符串执行修改操作时，它会将需要修改的字符串复制到一个新字符串中，在新字符串上应用更改，然后将其作为操作的结果返回。清单 10-10 给出了一个示例，以便我们观察 .NET 中 C# 字符串的不可变行为。

***清单 10-10.** 字符串不可变示例*

```csharp
using System;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            string myString =
                " Expert C# 5.0: with the .NET 4.5 Framework by Mohammad A Rahman ";
            myString = myString.ToUpper().ToLower().Trim();
            Console.WriteLine(myString);
        }
    }
}
```

清单 10-10 将产生以下输出：

`expert c# 5.0: with the .net 4.5 framework by mohammad a rahman`

让我们探究 CLR 处理字符串修改任务的内部机制。清单 10-10 展示了 `ToUpper` 和 `ToLower` 功能应用于 `myString`。在内部，CLR 会使用前一个操作（例如 `ToUpper` 或 `ToLower`）的字面值实例化一个新的字符串实例，继续执行操作，最终产生如图 10-7 所示的结果。

![图片](img/9781430248606_Fig10-07.jpg)

***图 10-7.** 字符串不可变*

## 字符串连接

CLR 会将 `myString` 的地址（`0x01f6b91c`）传递给 `ToUpper` 方法，该方法会实例化一个新字符串对象（`0x1f6bd08`），其值为 `myString` 的值。它会将新字符串（`0x1f6bd08`）的大小写进行转换，然后传递给 `ToLower` 方法，该方法与 `ToUpper` 类似，只是转换为小写，然后将这个新字符串（`0x01f6bd60`）传递给 `Trim` 方法，依此类推。让我们使用 `windbg.exe` 查看这些新创建的字符串的对象信息，如清单 10-10 所示。

```
!dumpobj 0x01f6b91c - Expert C# 5.0: with the .NET 4.5 Framework by Mohammad A Rahman
!dumpobj 0x01f6bd08 - EXPERT C# 5.0: WITH THE .NET 4.5 FRAMEWORK BY MOHAMMAD A RAHMAN
!dumpobj 0x01f6bd60 - expert c# 5.0: with the .NET 4.5 framework by mohammad a rahman
```

## 字符串连接

字符串连接指的是将两个字符串拼接在一起；例如，两个 `string` 对象 `Sa` 和 `Sb` 连接后会生成 `SaSb`。在日常编程中，你可能需要以某种方式处理字符串连接操作。在 .NET 中，有多种方式执行此连接操作，例如使用字符串连接运算符 `+`、.NET Framework 提供的连接方法，或者 `StringBuilder` 类。使用哪种 `string` 连接技术取决于具体场景以及需要连接的项数。表 10-1 展示了 C# 中使用的不同连接技术。

![Images](img/tab_10_1.jpg)

让我们看看这些操作在 .NET 中是如何执行的。

### + 运算符

连接运算符 `+` 可用于将多个字符串连接成一个。清单 10-11 提供了一个示例，演示如何使用连接运算符 `+` 将几个字符串连接成一个。`ConcatUsingOperator` 方法会将三个字符串字面量添加成一个，并返回结果，如清单 10-11 所示。

**清单 10-11.** 使用连接运算符进行字符串连接

```csharp
using System;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(ConcatUsingOperator());
            Console.WriteLine(ConcatUsingOperator("One,", "Two,", "Three"));
        }

        static string ConcatUsingOperator()
        {
            return "One," + "Two," + "Three.";
        }

        static string ConcatUsingOperator(string one, string two, string three)
        {
            return one + two + three;
        }
    }
}
```

该程序将产生以下输出：

```
One,Two,Three.
One,Two,Three
```

当 C# 编译器在编译过程中发现源代码中的任何 `string` 字面量时，它会将这些 `string` 字面量嵌入到该可执行文件的元数据信息的 `User Strings` 部分。如果编译清单 10-11 中的程序，并使用 `ildasm.exe` 打开生成的可执行文件查看元数据信息，你将会发现如清单 10-12 所示的 `string` 字面量被嵌入到元数据中。

**清单 10-12.** 元数据的用户字符串部分

```
User Strings
-------------------------------------------------------
70000001 : ( 4) L"One,"
7000000b : ( 4) L"Two,"
70000015 : ( 5) L"Three"
70000021 : (14) L"One,Two,Three."
```

CLR 将使用这些 `string` 字面量来执行 `ConcatUsingOperator()` 和 `ConcatUsingOperator(string one, string two, string three)` 方法。清单 10-11 的反编译 IL 代码如清单 10-13 所示，它演示了 C# 编译器内部如何使用连接运算符。

**清单 10-13.** 清单 10-11 中 `ConcatUsingOperator` 方法的 IL 代码

```cil
.class private auto ansi beforefieldinit Program
    extends [mscorlib]System.Object
{
    /* Code removed */
    .method private hidebysig static string
        ConcatUsingOperator() cil managed
    {
        .maxstack 1
        .locals init (
            [0] string CS$1$0000)
        L_0000: nop

/* 编译器在编译时连接所有字符串。 */
        L_0001: ldstr "One,Two,Three."
        L_0006: stloc.0
        L_0007: br.s L_0009
        L_0009: ldloc.0
        L_000a: ret
    }

    .method private hidebysig static string
        ConcatUsingOperator(
            string one, string two, string three) cil managed
    {
        .maxstack 3
        .locals init (
            [0] string CS$1$0000)
        L_0000: nop
        L_0001: ldarg.0
        L_0002: ldarg.1
        L_0003: ldarg.2

/* 连接运算符将被 Concat 方法替代 */
        L_0004: call string [mscorlib]System.String::Concat(string, string, string)
        L_0009: stloc.0
        L_000a: br.s L_000c
        L_000c: ldloc.0
        L_000d: ret
    }

    .method private hidebysig static void Main(string[] args) cil managed
    {
        /* Code removed */
        L_0001: call string Ch10.Program::ConcatUsingOperator()
        L_0006: call void [mscorlib]System.Console::WriteLine(string)
        L_000b: nop

        L_000c: ldstr "One,"
        L_0011: ldstr "Two,"
        L_0016: ldstr "Three"
        L_001b: call string Ch10.Program::ConcatUsingOperator(string, string, string)
        L_0020: call void [mscorlib]System.Console::WriteLine(string)
        L_0025: nop
        L_0026: ret
    }
}
```

`Main` 方法在执行 `L_0001` 指令时会调用 `ConcatUsingOperator` 方法。在 `ConcatUsingOperator` 方法内部，C# 编译器在栈上声明了一个局部变量 `CS$1$0000`，用于存储字符串 `One`、`Two`、`Three`，如 `L_0006` 指令所示。

CLR 将从元数据信息中提取 `string` 字面量，并将其放入 `Main` 方法的 `L_000c`、`L_0011`、`L_0016` 标签处，这些标签使用 `ldstr` 指令加载字符串，并在 `L_001b` 处将其作为参数传递给 `ConcatUsingOperator` 方法。CLR 会从 `Main` 方法执行 `L_001b` 指令，该指令将调用带有参数值 `One`、`Two` 和 `Three` 的 `ConcatUsingOperator(string, string, string)` 方法。该 `ConcatUsingOperator` 方法内部调用 `Concat` 方法来连接字符串（本章后面会详细介绍 `Concat` 方法）。CLR 将调用重载的 `ConcatUsingOperator` 方法中的 `Concat` 方法，并将结果存储到方法栈位置 0 的局部变量 `CS$1$0000` 中（如 `L_0009` 所示），然后在 `L_000c` 处将其作为输出返回。

### 连接 IEnumerable<T>

要连接 `IEnumerable<T>` 中的项，可以使用以下方法，其签名如下所示：

`public static string Concat<T>(IEnumerable<T> values)`
`public static string Concat(IEnumerable<string> values)`

清单 10-14 中的程序展示了一个 `string` 对象列表 `listOfNumbers`，用于连接该列表中的项。

**清单 10-14.** 连接字符串对象列表

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> listOfNumbers = new List<string>()
            {
                "One,", "Two,", "Three."
            };
            Console.WriteLine("{0}", ConcateUsingConcate(listOfNumbers));
        }

        static string ConcateUsingConcate(IEnumerable<string> enumerable)
        {
            return string.Concat<string>(enumerable);
        }
    }
}
```

清单 10-14 将产生以下输出：

`One,Two,Three.`

清单 10-14 中的代码使用 `Concat<T>(IEnumerable<T> values)` 方法来连接字符串列表。当 CLR 执行此方法时，它会检查给定列表是否为 null。如果为 null，则抛出 `ArgumentNullException`；否则，它将处理列表以连接成一个 `string` 对象。CLR 将执行以下步骤来处理连接操作：

> *   创建一个 `StringBuilder` 类型的实例，用于存储要连接的整个 `string` 对象。
> *   从 `IEnumerable<T>` 中获取 `Enumerator` 对象。
> *   循环遍历 `Enumerator` 对象，获取列表中的每一项，并将其追加到之前实例化的 `StringBuilder` 对象中。
> *   调用 `StringBuilder` 对象的 `ToString` 方法以获取最终连接后的字符串，并将其作为输出返回。

清单 10-15 展示了 `Concat<string>(IEnumerable<string> values)` 方法的实现。

**清单 10-15.** Concat<string>(IEnumerable<string> values) 的实现

```csharp
public static string Concat(IEnumerable<string> values)
{
    StringBuilder builder = new StringBuilder();
    using (IEnumerator<string> enumerator = values.GetEnumerator())
    {
        while (enumerator.MoveNext())
        {
            if (enumerator.Current != null)
            {
                builder.Append(enumerator.Current);
            }
        }
    }
    return builder.ToString();
}
```

### 连接对象数组

要连接给定 `Object` 数组中元素的字符串表示形式，可以使用以下方法之一：

`public static string Concat(params object[] args)`
`public static string Concat(params string[] values)`

清单 10-16 展示了第一个方法的用法，并用于解释 `Concat` 方法。

**清单 10-16.** Concat(params object[] args) 的用法

```csharp
using System;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("{0}", ConcatUsingConcat(new[]
            {
                "One,", "Two,", "Three."
            }));
        }

        static string ConcatUsingConcat(params object[] args)
        {
            return string.Concat(args);
        }
    }
}
```

该程序将产生以下输出：

`One,Two,Three.`

要执行 `object` 数组的 `Concat` 操作，CLR 将执行以下操作：

> 1.  *步骤 1*：检查 `args`（对象数组）是否为 null。如果为 null，则抛出 `ArgumentNullException`；否则继续处理操作。
> 2.  *步骤 2*：调用 `ConcatArray` 方法以进一步处理连接操作。`Concat` 方法的代码展示了 CLR 如何在内部调用 `ConcatArray` 方法，如清单 10-17 所示。
>     
>     **清单 10-17.** Concat 方法的实现
>     
>     ```csharp
>     public static string Concat(params object[] args)
>     {
>         /* 代码已移除 - 此部分执行步骤 1 所示的初始检查。*/
>         if (args == null)
>         {
>             throw new ArgumentNullException("args");
>         }
>         /* 代码已移除 - 此部分在步骤 2 中描述。*/
>         return ConcatArray(values, totalLength);
>     }
>     ```
> 3.  *步骤 3*：`ConcatArray` 接收一个字符串对象数组和该数组的总长度。然后，它将使用 `FastAllocateString` 方法分配一个大小为 `total length` 的字符串。这个新字符串将使用 `FillStringChecked` 方法用输入数组中的值填充，如清单 10-18 所示。`mscorlib.dll` 程序集中 `System.String` 类的 `ConcatArray` 方法的实现如清单 10-18 所示。
>     
>     **清单 10-18.** ConcatArray 的实现
>     
>     ```csharp
>     private static string ConcatArray(string[] values, int totalLength)
>     {
>         string dest = FastAllocateString(totalLength);
>         int destPos = 0;
>         for (int i = 0; i < values.Length; i++)
>         {
>             FillStringChecked(dest, destPos, values[i]);
>             destPos += values[i].Length;
>         }
>         return dest;
>     }
>     ```
> 4.  *步骤 4*：最后，连接后的字符串将作为输出返回。

### 连接对象

若要将三个对象中表示的一至三个字符串连接起来，可以使用 C# 中的以下 `Concat` 方法之一：

`public static string Concat(object arg0)`

`public static string Concat(object arg0, object arg1)`

`public static string Concat(object arg0, object arg1, object arg2)`

清单 10-19 展示了第一个方法的使用，并将用于解释 `Concat` 方法。

清单 10-19. 使用 `Concat(object arg0, object arg1)`

```csharp
using System;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("{0}",
                ConcatUsingConcat( "Expert C# 5.0: with the .NET 4.5 Framework ",
                                   " by Mohammad Rahman"));
        }

        static string ConcatUsingConcat(object args0, object args1)
        {
            return string.Concat(args0, args1);
        }
    }
}
```

该程序将产生以下输出：

Expert C# 5.0: with the .NET 4.5 Framework  by Mohammad Rahman

`Concat` 操作的工作原理如下：

> 1. *步骤 1*：CLR 将加载两个对象参数并调用它们的 `ToString` 方法。
> 2. *步骤 2*：然后它将调用 `Concat(string, string)` 方法来执行 `Concat` 操作。
>
>    `Concat` 方法的实现如清单 10-20 所示。
>
>    清单 10-20. `Concat` 方法的实现
>
>    ```il
>    .method public hidebysig static string  Concat(
>            object arg0, object arg1) cil managed
>    {
>      // Code size  38 (0x26)
>      .maxstack  8
>      IL_0000:  ldarg.0
>      IL_0001:  brtrue.s IL_000a
>
>      /* 当参数位置 0 没有参数值或参数值为 null 时，将执行以下 IL_0003 至 L_0008 指令 */  
>      IL_0003:  ldsfld   string System.String::Empty
>      IL_0008:  starg.s  arg0        /* 将值存储到参数位置 0 */
>
>      IL_000a:  ldarg.1
>      IL_000b:  brtrue.s IL_0014
>
>      /* 当参数位置 1 没有参数值或参数值为 null 时，将执行以下 IL_000d 至 L_0012 指令 */  
>      IL_000d:  ldsfld   string System.String::Empty
>      IL_0012:  starg.s  arg1        /* 将值存储到参数位置 1 */
>
>      IL_0014:  ldarg.0
>      IL_0015:  callvirt instance string System.Object::ToString()
>      IL_001a:  ldarg.1
>      IL_001b:  callvirt instance string System.Object::ToString()
>
>      /* 将调用 Concat 方法执行连接操作 */  
>      IL_0020:  call string System.String::Concat(string,string)
>      IL_0025:  ret
>    }
>    ```
> 3. *步骤 3*：该方法将返回连接后的字符串对象作为结果。

### 连接字符串

若要连接指定数量的字符串实例，可以使用以下方法之一：

`public static string Concat(string str0, string str1)`

`public static string Concat(string str0, string str1, string str2)`

`public static string Concat(string str0, string str1, string str2, string str3)`

清单 10-21 展示了第一个方法的使用，并将用于解释 `Concat` 方法。

清单 10-21. `Concat(string str0, string str1)` 示例

```csharp
using System;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("{0}",
                ConcatUsingConcat("Expert C# 5.0: with the .NET 4.5 Framework ",
                                  " by Mohammad Rahman"));
        }

        static string ConcatUsingConcat(string str0, string str1)
        {
            return string.Concat(str0, str1);
        }
    }
}
```

这将产生以下输出：

Expert C# 5.0: with the .NET 4.5 Framework  by Mohammad Rahman

`Concat` 操作的工作原理如下：

> 1. *步骤 1*：CLR 会在内部检查参数是否为空。逻辑是：如果 `str0` 为 null 或空，则编译器将检查 `str1`。如果 `str1` 为 null 或空，则返回 `string.Empty`，否则返回 `str1`。另一方面，如果 `str0` 不为 null 或空，或者 `str1` 为 null 或空，则编译器将返回 `str0` 作为 `Concat` 方法的结果。
>
>    ```csharp
>    if (IsNullOrEmpty(str0))
>    {
>        if (IsNullOrEmpty(str1))
>        {
>            return Empty;
>        }
>        return str1;
>    }
>    if (IsNullOrEmpty(str1))
>    {
>        return str0;
>    }
>    ```
>
> 2. *步骤 2*：CLR 将确定 `str0` 和 `str1` 的长度。然后以 `str0` 和 `str1` 长度之和作为新 `string` 实例的总长度，调用 `FastAllocateString` 方法。随后将调用 `FillStringChecked` 方法执行连接操作。这些操作的实现可能如下所示：
>
>    ```csharp
>    int length = str0.Length;
>    string dest = FastAllocateString(length + str1.Length);
>    FillStringChecked(dest, 0, str0);
>    FillStringChecked(dest, length, str1);
>    return dest;
>    ```
>
> 3. *步骤 3*：最后返回连接结果作为输出。

## StringBuilder

`StringBuilder` 类可用于表示 .NET 中的可编辑或可变字符串。你已经了解了如何使用 `StringBuilder` 类在 .NET 中构造 `string`。在本节中，你将学习关于 `StringBuilder` 类的更多细节，并探索 CLR 如何处理 `StringBuilder` 类以执行 `Append` 和 `Insert` 操作。

`StringBuilder` 类定义在 `mscorlib.dll` 程序集的 `System.Text` 命名空间中，如图 10-8 所示。

![images](img/9781430248606_Fig10-08.jpg)

***图 10-8.** System.Text 命名空间中的 StringBuilder 类*

`StringBuilder` 是一个密封类，定义如下：

```csharp
public sealed class StringBuilder : ISerializable
```

`StringBuilder` 类可以对字符串字面量执行 `append`（追加）、`insert`（插入）、`remove`（移除）、`replace`（替换）和 `clear`（清除）操作。在 .NET 中，`StringBuilder` 类拥有如清单 10-22 所示的方法。

***清单 10-22.** StringBuilder 类定义*

```csharp
public sealed class StringBuilder : ISerializable
{
    /* 6 个重载构造函数 */
    public StringBuilder()                                                                     {}

    /* 19 个重载 Append 方法 */
    public StringBuilder Append(bool value)                                                    {}

    /* 5 个重载 AppendFormat 方法 */
    public StringBuilder AppendFormat(string format, object arg0)                              {}

    /* 2 个重载 AppendFormat 方法 */
    public StringBuilder AppendLine()                                                          {}

    public StringBuilder Clear()                                                               {}
    public void CopyTo(int sourceIndex, char[] destination, int destinationIndex, int count)   {}
    public int EnsureCapacity(int capacity)                                                    {}
    public bool Equals(StringBuilder sb)                                                       {}

    /* 18 个重载 AppendFormat 方法 */
    public StringBuilder Insert(int index, char[] value)                                       {}

    public StringBuilder Remove(int startIndex, int length)                                    {}

    /* 4 个重载 AppendFormat 方法 */
    public StringBuilder Replace(char oldChar, char newChar)                                   {}

    /* 2 个重载 AppendFormat 方法 */
    public override unsafe string ToString()                                                   {}

    /* 属性 */
    public int Capacity                                                                        {}
    public char this[int index]                                                                {}
    public int Length                                                                          {}
    public int MaxCapacity                                                                     {}
}
```

清单 10-22 展示了 .NET 中 `StringBuilder` 类的定义。在接下来的部分中，你将探究 `StringBuilder` 类的内部工作机制，了解 CLR 如何实例化 `StringBuilder` 类的实例，以及它如何在 `StringBuilder` 类中执行 `Append` 和 `Insert` 操作。

### StringBuilder 的内部机制

`StringBuilder` 类在内部维护了几个私有字段来完成其工作。其中一个重要字段是 `m_ChunkChars`，它是一个 `char` 数组。除非另行定义，否则 CLR 会将该数组的初始大小设置为 `0x10` (16)，该值在内部定义为名为 `DefaultCapacity` 的 `int` 常量。清单 10-23 提供了使用 `StringBuilder` 类的 `Append` 和 `Insert` 方法的示例。

***清单 10-23.** StringBuilder 示例*

```csharp
using System;
using System.Text;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb = new StringBuilder();
            sb.Append("Expert C# 5.0: with the .NET 4.5 Framework ");
            sb.Insert(sb.Length, "by Mohammad A Rahman");
            Console.WriteLine(sb.ToString());
        }
    }
}
```

清单 10-23 将产生以下输出：

```text
Expert C# 5.0: with the .NET 4.5 Framework by Mohammad A Rahman
```

清单 10-23 展示了如何实例化 `StringBuilder` 类的实例，以及如何使用 `StringBuilder` 类的 `Append` 和 `Insert` 方法来追加和插入字符串。图 10-9 演示了 `StringBuilder` 类的实例化以及 `Append`、`Insert` 和 `ToString` 操作。

![images](img/9781430248606_Fig10-09.jpg)

***图 10-9.** StringBuilder 整体工作细节*

在以下部分中，你将详细探究图 10-9 中所示的 `StringBuilder` 实例化以及 `StringBuilder` 类中的 `Append` 和 `Insert` 操作。

#### StringBuilder 的实例化

当 CLR 执行 `StringBuilder` 的构造函数时，它会初始化 `m_ChunkChars` 数组并调用 `ThreadSafeCopy` 方法，该方法会将输入的字符串字面量（如果提供了任何输入）复制到 `m_ChunkChars` 数组中，如清单 10-24 所示。

***清单 10-24.** StringBuilder 构造函数的实现*

```csharp
public unsafe StringBuilder(string value, int startIndex, int length, int capacity)
{
    this.m_ChunkChars = new char[capacity];
    this.m_ChunkLength = length;
    fixed (char* str = ((char*) value))
    {
        char* chPtr = str;
        ThreadSafeCopy(
            chPtr + startIndex,         /* 源指针 */
            this.m_ChunkChars,          /* 目标 char 数组 */
            0,                          /* 目标索引 */
            length);                    /* 要复制的总长度 */
    }
}
```

清单 10-24 演示了使用 `ThreadSafeCopy` 方法的 `StringBuilder` 实例化的内部工作机制。`ThreadSafeCopy` 方法的实现将在下一节讨论。你可以使用 `Append` 方法向 `StringBuilder` 类的实例追加数据。在下一节中，你还将探究 `StringBuilder` 的 `Append` 方法的内部工作机制。

#### StringBuilder 中的 Append 操作

在执行 `Append` 方法时，CLR 将使用 `ThreadSafeCopy` 方法将输入的内容复制到 `m_ChunkChars` 数组中。清单 10-25 展示了 `ThreadSafeCopy` 方法的实现。有趣的是，`ThreadSafeCopy` 方法使用了 `string` 类中的 `wstrcpy` 方法来处理将输入字符串复制到 `m_ChunkChars` 数组的操作。

***清单 10-25.** ThreadSafeCopy 的实现*

```csharp
private static unsafe void ThreadSafeCopy(
    char* sourcePtr,
    char[] destination,
    int destinationIndex,
    int count)
{
    fixed (char* chRef = &(destination[destinationIndex]))
    {
        string.wstrcpy(chRef, sourcePtr, count);
    }
}
```

清单 10-25 演示了 `StringBuilder` 类的 `Append` 方法的内部工作机制。你可以使用 `StringBuilder` 类的 `Insert` 方法向 `StringBuilder` 类的实例插入数据，下一节将对此进行探讨。

## StringBuilder 中的插入操作

在插入时，CLR 会检查 `m_ChunkChars` 数组中空闲单元格的可用性，并根据需要调整 `m_ChunkChars` 数组的大小。然后，它会使用 `ReplaceInPlaceAtChunk` 方法将新值放入指定的索引位置。代码清单 10-26 展示了 `Insert` 方法的实现。

代码清单 10-26. Insert 方法的代码

```csharp
private unsafe void Insert(int index, char* value, int valueCount)
{
    this.MakeRoom(index, valueCount, out builder, out num, false);
    this.ReplaceInPlaceAtChunk(ref builder, ref num, value, valueCount);
}
```

在内部，`ReplaceInPlaceAtChunk` 方法会使用 `ThreadSafeCopy` 方法将值插入 `m_ChunkChars` 数组。代码清单 10-27 展示了 `ReplaceInPlaceAtChunk` 方法的实现。

代码清单 10-27. ReplaceInPlaceAtChunk 方法的实现

```csharp
private unsafe void ReplaceInPlaceAtChunk(
    ref StringBuilder chunk,
    ref int indexInChunk,
    char* value, int count)
{
    /* 代码已移除 */
    ThreadSafeCopy(value, chunk.m_ChunkChars, indexInChunk, num2);
    /* 代码已移除 */
}
```

您已经了解了如何实例化 `StringBuilder` 类的实例，以及如何向 `StringBuilder` 追加和插入数据。接下来，您将看到如何使用 `ToString` 方法从 `StringBuilder` 类中获取字符串。

## 从 StringBuilder 中获取字符串

当 CLR 执行 `StringBuilder` 类的 `ToString` 方法时，它会执行以下操作：

> 1. 分配一个新的 `string` 对象，其长度为 `StringBuilder` 类的 `m_ChunkChars` 数组的当前长度。
> 2. 将这个新分配的字符串和当前 `StringBuilder` 类的 `m_ChunkChars` 数组作为指针传递给 `string` 类的 `wstrcpy` 方法。`wstrcpy` 方法将字符从 `m_ChunkChars` 数组复制到 `string` 对象中。该字符串将作为 `StringBuilder` 类的 `ToString` 方法的返回值。

代码清单 10-28 展示了一个示例，演示了 `StringBuilder` 类的 `Append` 和 `ToString` 方法的用法。

代码清单 10-28. 使用 StringBuilder 连接字符串

```csharp
using System;
using System.Text;

namespace Ch10
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("{0}", ConcatUsingStringBuilder(
                "Expert C# 5.0: with the .NET 4.5 Framework ",
                "by Mohammad Rahman"));
            Console.WriteLine("{0}", ConcatUsingStringBuilder());
        }

        static string ConcatUsingStringBuilder(string str0, string str1)
        {
            StringBuilder builder = new StringBuilder();
            builder.Append(str0).Append("\t");
            builder.Append(str1).Append("\t");
            return builder.ToString();
        }

        static string ConcatUsingStringBuilder()
        {
            StringBuilder builder = new StringBuilder();

            bool boolValue = true;
            byte byteValue = 1;
            char charValue = 'A';
            decimal decimalValue = 10;
            double doubleValue = 100;
            short shortValue = 1000;
            char[] charArrayValue = new char[] { 'A', 'B', 'C' };
            int intValue = 10000;
            long longValue = 100000;
            object objectValue = new object();
            sbyte sByteValue = 2;
            float floatValue = 200;
            string stringValue = "Expert C# 5.0: with the .NET 4.5 Framework";
            ushort ushortValue = 10;
            uint uintValue = 4;
            ulong ulongValue = 400;

            builder
                .Append(boolValue).Append("\t")
                .Append(byteValue).Append("\t")
                .Append(charValue).Append("\t")
                .Append(decimalValue).Append("\t")
                .Append(doubleValue).Append("\t")
                .Append(shortValue).Append("\t")
                .Append(charArrayValue).Append("\t")
                .Append(intValue).Append("\t")
                .Append(longValue).Append("\t")
                .Append(objectValue).Append("\t")
                .Append(sByteValue).Append("\t")
                .Append(floatValue).Append("\t")
                .Append(stringValue).Append("\t")
                .Append(ushortValue).Append("\t")
                .Append(uintValue).Append("\t")
                .Append(ulongValue).Append("\t")
                .Append(charValue, 10).Append("\t")
                .Append(stringValue, 1, 2).Append("\t")
                .Append(charArrayValue, 1, 2);

            return builder.ToString();
        }
    }
}
```

该程序将产生以下输出：

```
Expert C# 5.0: with the .NET 4.5 Framework      by Mohammad Rahman
True    1       A            10      100     1000    ABC     10000   100000  System.O
bject   2       200          Expert C# 5.0: with the .NET 4.5 Framework       10
4       400     AAAAAAAAAA   xp      BC
```

代码清单 10-28 演示了使用 `StringBuilder` 类的 `Append` 操作，该操作将不同类型的值类型追加到 `StringBuilder` 类的实例中。

## 小结

在本章中，我们研究了 .NET 中字符串的内部工作原理，例如 CLR 如何实例化 `string` 对象，以及 `string` 对象与堆存储的关系。您还学习了可以使用的不同字符串连接技术。您了解了 `string` 类不同连接方法的内部实现，这将帮助您理解字符串连接。本章还探讨了 `StringBuilder` 类，并研究了 `StringBuilder` 的内部行为。最后，我们详细了解了 `StringBuilder` 类中的 `Append`、`Insert` 和 `ToString` 方法。下一章将研究 .NET 中的集合。

## 第 11 章

![images](img/3squ.jpg)

## 集合详解

本章将讨论 .NET 中不同的集合类型——`Array`、`List<T>`、`ArrayList`、`Stack`、`Queue`、`Hashtable` 和 `Dictionary`——它们用于在应用程序中存储和管理数据。我们将研究 `List<T>` 类的内部工作原理，包括 CLR 如何实例化 `List<T>` 类的实例、如何向其中添加项，以及如何扩展其内部数组以容纳更多项。我们还将研究 `ArrayList`、`Stack`、`Queue`、`Hashtable` 和 `Dictionary` 类的内部工作原理，以了解 CLR 如何处理这些类来存储信息。

## .NET 中的集合

.NET 中的 `System.Collections` 命名空间包含可在 C# 中用于定义不同类型集合的数据结构。所有集合类都实现 `ICollection` 接口，并附带额外功能。图 11-1 展示了 .NET 中不同的集合类。

![images](img/9781430248606_Fig11-01.jpg)

**图 11-1.** .NET 中使用的不同集合类

每个类都有其自己的功能和用法。表 11-1 总结了 图 11-1 中所示的不同集合类型。

![images](img/tab_11_1.jpg)

## Array 类

`Array` 类是所有一维和多维数组的隐式基类，并且是实现标准集合接口最基本类型之一。`Array` 类提供了类型统一性，因此无论数组的声明方式或底层元素类型如何，所有数组都可用一组公共的方法。

### .NET 中的 Array 类

`Array` 类提供了用于创建、操作、搜索和排序数组的方法。它是 CLR 中所有数组的基类。如图 11-2 所示，该类定义在 .NET 中的 `mscorlib.dll`（`C:\Windows\Microsoft.NET\Framework\v4.0.30319`）程序集中。

![images](img/9781430248606_Fig11-02.jpg)

***图 11-2.** System 命名空间中的 Array 类*

`Array` 类的签名如下：

`public abstract class Array : ICloneable, IList, ICollection, IEnumerable`

`Array` 类是一个抽象类型，它实现了 `ICloneable`、`IList`、`ICollection` 和 `IEnumerable` 接口。

## Array 类的成员

`Array` 类拥有多个公共属性和方法，可用于操作存储在 `Array` 类中的数据。下一节将探讨 `Array` 类的不同属性和方法。

#### 属性

表 11-2 列出了 `Array` 类的各种属性。

![images](img/tab_11_2.jpg)

#### 方法

`Array` 类提供了多种方法用于执行不同操作。表 11-3 列出了 `Array` 类的各种方法。

![images](img/tab_11_3.jpg)

![images](img/tab_11_3a.jpg)

## List

.NET 中使用的 `List<T>` 类表示对象的集合。该类公开了多种方法和属性，用于操作其中存储的对象。本节将介绍 `List<T>` 类。

### List<T> 的容量和大小

`List<T>` 是一个动态数组，其大小会根据需要增长。`List<T>` 能够容纳的元素数量称为 `List<T>` 类的容量。如果 `List<T>` 的初始容量（可容纳的项目数）为 N，那么在每次为了容纳更多项目而扩展 `List<T>` 时，CLR 会在 `List<T>` 的内部数组中额外添加 N 个空槽位，或者将其容量增加至 2N。图 11-3 演示了 `List<T>` 类的大小和扩展过程。

![images](img/9781430248606_Fig11-03.jpg)

***图 11-3.** List<T> 基础*

当实例化 `List<T>` 类而未指定容量时，`List<T>` 的初始容量为零。在首次对 `List<T>` 实例执行 `Add` 操作时，它会将 `capacity` 增加到默认容量 4（即 N），该值存储在 `List<T>` 类的内部字段 `_defaultCapacity` 中。当需要容纳更多项目时，`List<T>` 的容量会增加——例如 4(N) × 2 = 8 (2N)、8(N) × 2 = 16 (2N)、16(N) × 2 = 32 (2N)，依此类推。这意味着每次扩展 `List<T>` 类时，都会计算出新的容量，并且新容量是之前容量的两倍。`List<T>` 中实际占用的项目由 `List<T>` 类的 `Count` 属性（内部为 `_size` 字段）引用，而可以添加到 `List<T>` 中的项目总数由 `Capacity` 属性引用。当扩展 `List<T>` 的容量以容纳更多项目时，容量的值会更新。例如，假设一个 `List<T>` 实例的当前容量为 8（由 `Capacity` 属性引用），但实际包含 5 个项目，那么该 `List<T>` 实例的 `Count` 属性引用 5（内部为 `_size` 字段），而 `Capacity` 为 8。`List<T>` 的容量也可以通过以下方式设置：

- 显式设置 `Capacity` 属性
- 在实例化 `List<T>` 时指定
- 当 `List<T>` 类基于另一个 `ICollection` 类型的列表实例化时，该列表的大小将用作 `List<T>` 类的初始容量

可以通过调用 `TrimExcess` 方法来减小 `List<T>` 的容量。如果某个 `List<T>` 实例的容量为 N（其中 N = 4），而该实例中只存储了两个项目，则调用 CLR 的 `TrimExcess` 方法会从 `List<T>` 类的内部数组中移除 N‑2 个单元格，从而将容量减少为 2。

### List 声明

`List<T>` 类定义在 .NET 中 `mscorlib.dll`（`C:\Windows\Microsoft.NET\Framework\v4.0.30319`）程序集的 `System.Collections` 命名空间中，如图 11-4 所示。

![images](img/9781430248606_Fig11-04.jpg)

***图 11-4.** System.Collections.Generic 命名空间中的 List<T> 类*

`List<T>` 类的签名如下：

`public class List<T> : IList<T>, ICollection<T>, IEnumerable<T>, IList, ICollection, IEnumerable`

让我们看一个使用 `List<T>` 类创建 `numbers` 对象实例的示例，如清单 11-1 所示。

***清单 11-1.** List<T> 类示例*

```
using System;
using System.Collections;
using System.Collections.Generic;

namespace Ch11
{
    class Program
    {
        static void Main(string[] args)
        {
            List<int> numbers = new List<int>();
            numbers.Add(0);
            numbers.Add(1);       
            ShowResult(numbers);
        }
        public static void ShowResult(IEnumerable aList)
        {
            foreach (var item in aList)
                Console.Write("{0}\t", item);
            Console.WriteLine();
        }
    }
}
```

该程序将产生以下输出：

`0       1`

### List<T> 的实例化

当调用以下三个重载构造函数之一时，`List<T>` 对象被创建：

`public List() {}`  
`public List(int capacity) {}`  
`public List(IEnumerable<T> collection) {}`

当 CLR 执行第一个版本的 `List<T>` 构造函数时，它会用默认大小零初始化内部的 `_items` 数组，但在首次执行 `Add` 操作时，该数组大小将增加为 4。在第二个版本的构造函数中，它会使用参数 `capacity` 提供的指定大小来初始化 `_items` 数组。对于第三个版本，CLR 从输入集合的 `Count` 属性获取大小，然后初始化内部的 `_items` 数组，并将集合的全部内容复制到该数组中。图 11-5 演示了 `List<T>` 类的实例化过程。

![images](img/9781430248606_Fig11-05.jpg)

***图 11-5.** List<T> 类及其构造函数*

#### `List<T>` 中的添加操作

要将任意项添加到 `List<T>` 中，CLR 会检查该项是否可以存储在内部 `_items` 数组中。CLR 通过 `List<T>` 类的 `EnsureCapacity` 方法检查 `List<T>` 的 `_items` 数组中的元素数量来确保这一点。如果 `EnsureCapacity` 方法确认了大小，CLR 就会将该条目（类型必须相同，因为 `T` 指的是 `List<T>`）添加到 `_items` 数组中。图 11-6 展示了 `List<T>` 类的基本 `Add` 和 `AddRange` 操作。

![images](img/9781430248606_Fig11-06.jpg)

**图 11-6.** `List<T>` 类中的添加操作

`EnsureCapacity` 方法完成后台所有工作，以确保 `List<T>` 能够在 `_items` 数组中容纳所需数量的数据（基于可用内存）。CLR 使用当前 `List<T>` 的 `_size` 字段值 `+ 1` 来调用此方法。`EnsureCapacity` 方法计算 `_items` 数组的新容量，并将此新容量值设置到 `List<T>` 类的 `Capacity` 属性中。代码清单 11-2 展示了 `List<T>` 类的 `EnsureCapacity` 方法的实现。

**代码清单 11-2.** `List<T>` 类的 `EnsureCapacity` 方法的实现

```csharp
/* min = (当前 List<T> 的 _size 值 + 1) */
private void EnsureCapacity(int min)
{
    /* _items.Length 指的是 _items 数组的当前总长度或 _items 数组的总单元格数，
     * 而 List<T> 类的 _size 字段指的是 List<T> 类的 _items 数组中当前已使用的单元格数。
     * 要能够向 List<T> 添加新项，_size 必须小于 _items.Length */
    if (this._items.Length < min)
    {
        int num = (this._items.Length == 0) ? 4 : (this._items.Length * 2);
        if (num >  0x7fefffff)
        {
            num = 0x7fefffff;
        }
        if (num < min)
        {
            num = min;
        }
        this.Capacity = num;
    }
}
```

`List<T>` 类的 `Capacity` 属性会使用新容量值（来自代码清单 11-2 中的 `num`）作为新数组的总长度来创建一个新数组。它会将 `_items` 数组的现有内容复制到这个新数组中。新数组将包含所有现有项以及四个用于存储额外项的新空单元格。最后，这个新数组将替换现有的 `_items` 数组。让我们看看 `Capacity` 属性的实现，如代码清单 11-3 所示。

**代码清单 11-3.** `List<T>` 类的 `Capacity` 属性的实现

```csharp
public int Capacity
{
    get
    {
        return this._items.Length;
    }
    set
    {
        /*.....*/
        /* value 指的是由 EnsureCapacity 方法确保的新容量值。*/
        if (value > 0)
        {
            /* 用于容纳现有项和新空项的临时数组。*/
            T[] destinationArray = new T[value];
            if (this._size > 0)
            {
                /* 将现有项复制到新数组中。 */
                Array.Copy(
                    this._items,      /* 指源数组，项将从这里被复制 */
                    0,                /* 源数组中开始复制的位置 */
                    destinationArray, /* 指目标数组，项将被复制到这里 */
                    0,                /* 目标数组中复制后项将被放置的位置 */
                    this._size        /* 将从源数组复制的项的总数 */
                    );
            }
            /* 用临时数组替换 _items，该临时数组当前持有 _items 数组的现有内容
             * 以及为扩展单元格准备的空项。 */
            this._items = destinationArray;
        }
        else
        {
            /* 否则将 _items 设置为包含 0 个项，因为 _emptyArray 包含 0 个项。 */
            this._items = List<T>._emptyArray;
        }
       /*.....*/
    }
}
```

#### `List<T>` 中的插入操作

与 `Add` 方法相比，`InsertRange` 方法的工作方式略有不同。`InsertRange` 方法从 `_items` 数组的给定位置开始，向 `List<T>` 中添加一系列项。从代码清单 11-4 中可以看出，通过将现有项 `{3}` 从 `numbers` 列表复制到 `numbers` 列表的新位置，插入了值 `{22, 33, 77}`。它从 `numbers` 列表的位置 3 开始复制项，并一直持续到要复制的项数等于 `numbers`（原始序列）列表的大小 (4) 减去要插入的项数 (3)。计算新项将被复制到的新索引也很重要。位置 6 是通过索引加上计数计算得出的，其中 `index` 指从源数组开始复制的位置（作为输入提供给 `InsertRange`，即 3），`count` 指要插入到原始列表中的 `InsertRange` 方法提供的项数。因此，项 `{3}` 将被复制到数组位置 6，但原始列表 `numbers` 的容量为 4。因此需要扩展容量以容纳更多项。原始列表扩展后，扩展后的原始列表位置 `{3,4,5}` 的单元格中将复制新值 `{22,33,77}`。代码清单 11-4 展示了 `InsertRange` 方法的使用。

**代码清单 11-4.** `List<T>` 类的 `InsertRange` 方法示例

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

namespace Ch11
{
    class Program
    {
        static void Main(string[] args)
        {
            List<int> numbers = new List<int>()
            {
                0,1, 2, 3
            };
            numbers.InsertRange(3, new List<int>() { 22, 33, 77 });
            ShowResult(numbers);
        }

        public static void ShowResult(IEnumerable aList)
        {
            foreach (var item in aList)
                Console.Write("{0}\t", item);
            Console.WriteLine();
        }
    }
}
```

该程序将产生以下输出：

```
0       1       2       22      33      77      3
```

`InsertRange` 方法的工作方式如图 11-7 所示。

![images](img/9781430248606_Fig11-07.jpg)

**图 11-7.** `List<T>` 类中的 `InsertRange` 操作

从图 11-7 可以看出：

*   CLR 将从原始列表中从给定位置 (3)（对于代码清单 11-4）开始复制项，直到达到要复制的项数，即 1，因为它是通过 `this._size - index` 计算得出的，即 `(4 - 3) = 1`。因此，它将从位置 3 复制项，并将其存储到 `_items` 数组的位置 6。
*   将新值插入到 `_items` 数组的单元格三到五中，这将用新值 `{22, 33, 77}` 覆盖现有的 `{3, 0, 0}` 项。


#### `List<T>` 中的删除操作

在 `List <T>` 类中，可以使用 `Remove`、`RemoveAll` 或 `Clear` 方法对列表中的项执行删除或清空操作。来看看 `Remove` 方法内部是如何工作的：

* 当 CLR 执行 `Remove` 方法时，它将一个将要被删除的项作为参数。它会使用 `IndexOf` 方法在 `_items` 数组中查找该项的索引位置。该方法返回该项的索引，然后 CLR 将此索引作为输入传递给 `RemoveAt` 方法。
* `RemoveAt` 方法将从待删除项索引位置的下一个位置开始复制项，直到复制的项数达到 `_items` 数组的当前大小减去待删除项的位置（待删除项的索引），并将这些项复制到目标数组中待删除项索引所在的位置。
* CLR 会将类型 `T` 的默认值赋给 `_items` 数组的最后一项。

`RemoveAt` 方法的实现如代码清单 11-5 所示。

**代码清单 11-5.** `List<T>` 类的 `RemoveAt` 方法的实现

```
public void RemoveAt(int index)       /* index - The position of the item which is going to remove */
{
    if (index >= this._size)
    {
        ThrowHelper.ThrowArgumentOutOfRangeException();
    }
    this._size--;
    if (index < this._size)
    {
        Array.Copy(
              this._items,        /* Source array - from where items will be copied */
              index + 1,          /* Source index - the position from where the item will start copying */
              this._items,        /* Destination array - to where items will be copied over */
              index,              /* Destination index - the position in where the item will be placed after copied */
              this._size - index  /* Total number of item will be copied */
                  );
    }
    this._items[this._size] = default(T); /* Set the last item with the default value */
    this._version++;
}
```

#### `List<T>` 类成员

本节探讨 `List<T>` 中使用的不同字段、构造函数和成员。

#### 构造函数

`List<T>` 类有三个重载构造函数，用于初始化 `List<T>` 类的实例。表 11-4 列出了用于实例化 `List<T>` 类的三个构造函数。

![images](img/tab_11_4.jpg)

![images](img/tab_11_4a.jpg)

#### 属性

表 11-5 列出了 `List<T>` 类的不同属性。

![images](img/tab_11_5.jpg)

#### 方法

`List<T>` 类有多种方法可用于执行不同操作。表 11-6 列出了 `List<T>` 类的不同方法。

![images](img/tab_11_6.jpg)

![images](img/tab_11_6a.jpg)

![images](img/tab_11_6b.jpg)

![images](img/tab_11_6c.jpg)

## `ArrayList`

`ArrayList` 类是 .NET 中另一种集合类型。本节将更详细地探讨 `ArrayList` 类。

### .NET 中 `ArrayList` 的容量与大小

`ArrayList` 是一个动态数组，其大小会根据需要动态增长。`ArrayList` 能够容纳的元素数量称为 `ArrayList` 的容量。如果在内部 `_items` 数组扩展的每个阶段，为了容纳更多元素，`ArrayList` 的初始容量（可容纳的项数）为 `N`，则 CLR 会增加额外的 `N` 个项或将其增加到 `2N`。例如，`ArrayList` 的默认容量为 4，随后将按 4 × 2 = 8、8 × 2 = 16、16 × 2 = 32 等规律增长。图 11-8 展示了 `ArrayList` 类的大小与扩展。

![images](img/9781430248606_Fig11-08.jpg)

**图 11-8.** `ArrayList` 基础

当实例化 `ArrayList` 类而未指定初始 `Capacity` 时，`ArrayList` 的容量为零。在对 `ArrayList` 实例执行第一次 `Add` 操作时，它会将容量增加到 4（`N`），该值存储在 `ArrayList` 类的内部字段 `_defaultCapacity` 中。当需要容纳更多元素时，容量会进一步增加，例如 4(`N`) × 2 = 8(`2N`)、8(`N`) × 2 = 16(`2N`)、16(`N`) × 2 = 32(`2N`)，依此类推（如图 11-8 所示）。这意味着在每次扩展时，都会计算出新的容量，且新容量是先前容量的两倍。实际占用 `ArrayList` 的项称为 `ArrayList` 类的 `Count` 属性（内部为 `_size` 字段），而可以添加到 `ArrayList` 中的项的总数由 `Capacity` 属性表示。当 CLR 扩展 `ArrayList` 的容量以容纳更多项时，容量的值会更新。例如，假设有一个 `ArrayList` 实例，当前容量为 8（由 `Capacity` 属性指示），但实际包含 5 个项，那么该实例的 `Count` 属性值为 5（内部 `_size` 字段），而容量为 8。`ArrayList` 的容量也可以通过以下方式设置：

* 通过在 `Capacity` 属性中显式设置所需值。
* 在实例化 `ArrayList` 时。
* 当基于另一个 `ICollection` 类型的列表实例化 `ArrayList` 时，该列表的大小将用作 `ArrayList` 的初始容量。

`ArrayList` 的容量可以通过调用 `TrimToSize` 方法减小。如果一个 `ArrayList` 实例的容量为 `N`（其中 `N = 4`），但只存储了两个项，那么调用 `TrimToSize` 方法后，CLR 会从 `ArrayList` 类的内部数组中移除 `N-2` 个单元，从而将容量减少两个。

### `ArrayList` 声明

.NET 中定义在 `mscorlib.dll`（`C:\Windows\Microsoft.NET\Framework\v4.0.30319`）程序集的 `System.Collections` 命名空间下的 `ArrayList` 类如图图 11-9 所示。

![images](img/9781430248606_Fig11-09.jpg)

**图 11-9.** `System.Collections` 命名空间中的 `ArrayList` 类

`ArrayList` 类的签名如下：

```
public class ArrayList : IList, ICollection, IEnumerable, ICloneable
```

下面来看一个 `ArrayList` 的使用示例，如代码清单 11-6 所示。

**代码清单 11-6.** `ArrayList` 类的示例

```
using System;
using System.Collections;

namespace Ch11
{
    class Program
    {
        static void Main(string[] args)
        {
            ArrayList terrestrialPlanets = new ArrayList();
            terrestrialPlanets.Add("Mercury");   /* Default capacity is 4. */
            terrestrialPlanets.Add("Venus");
            terrestrialPlanets.Add("Earth");
            terrestrialPlanets.Add("Mars");

            ShowResult(terrestrialPlanets);
        }

        public static void ShowResult(
                           IEnumerable aList, char mySeparator = ' ')
        {
            foreach (string item in aList)
                Console.Write("{0}{1}", mySeparator, item);
            Console.WriteLine();
        }
    }
}
```

该程序的输出为：

```
Mercury Venus Earth Mars
```


### ArrayList 的实例化

当你调用以下三个重载构造函数之一时，`ArrayList` 便会被创建：

```
public ArrayList()                     {}
public ArrayList(int capacity)         {}
public ArrayList(ICollection c)        {}
```

当 CLR 执行第一个版本的 `ArrayList` 构造函数时，它会将内部的 `_items` 数组初始化为默认大小零。但在第一次执行 `Add` 操作时，它会被增加到 4。对于第二个版本的构造函数，它会使用传入 `capacity` 参数的指定大小来初始化 `_items` 数组。对于第三个版本的构造函数，CLR 通过 `c` 集合的 `Count` 属性获取参数 `c`（指向一个集合）的大小，并使用该大小来初始化 `_items` 数组。它会将 `c` 的全部内容复制到 `_items` 数组中。图 11-10 演示了使用不同构造函数实例化 `ArrayList` 的过程。

![images](img/9781430248606_Fig11-10.jpg)

***图 11-10.** `ArrayList` 类及其构造函数*

### ArrayList 类中的添加和插入操作

要向 `ArrayList` 中添加任何项，CLR 会检查该项是否可以存储到 `_items` 数组中。CLR 通过 `ArrayList` 类的 `EnsureCapacity` 方法来检查当前 `ArrayList` 类中的元素个数，从而确保这一点。如果 `EnsureCapacity` 方法确保了容量大小，CLR 就会将该元素添加到扩容后的 `_items` 数组中。图 11-11 演示了 `ArrayList` 中的 `Add` 和 `Insert` 操作。

![images](img/9781430248606_Fig11-11.jpg)

***图 11-11.** `ArrayList` 类的 `Add` 和 `Insert` 操作*

`ArrayList` 类的 `Add` 方法的实现如清单 11-7 所示。

***清单 11-7.** `ArrayList` 类的 `Add` 方法的实现*

```
public virtual int Add(object value)
{
    if (this._size == this._items.Length)
    {
        this.EnsureCapacity(this._size + 1);
    }
    this._items[this._size] = value;
    this._version++;
    return this._size++;
}
```

`EnsureCapacity` 方法将完成后台的所有工作，以确保 `ArrayList` 能够在其内部保存所需数量（基于可用内存）的数据。CLR 使用当前 `ArrayList` 的 `_size` 字段值加 1（即 `_size + 1`）来调用 `EnsureCapacity` 方法。`EnsureCapacity` 方法计算 `_items` 数组的当前新容量，并将这个新值设置到 `ArrayList` 类的 `Capacity` 属性中。清单 11-8 展示了 `ArrayList` 类的 `EnsureCapacity` 方法的实现。

***清单 11-8.** `ArrayList` 类的 `EnsureCapacity` 方法的实现*

```
/* min 是 List<T> 当前大小 (_size) 加 1 */
private void EnsureCapacity(int min)
{
    /* _items.Length 指的是 _items 数组的当前总长度或 _items 数组的总单元数，
     * 而 ArrayList 的 _size 字段指的是 ArrayList 类中 _items 数组中当前已使用的单元数。
     * 为了能够向 ArrayList 中添加任何项，_size 必须小于 _items.Length */
    if (this._items.Length < min)
    {
        int num = (this._items.Length == 0) ? 4 : (this._items.Length * 2);
        if (num < 0x7fefffff)
        {
            num = 0x7fefffff;
        }
        if (num < min)
        {
            num = min;
        }
        this.Capacity = num;
    }
}
```

`ArrayList` 类的 `Capacity` 属性会创建一个新数组，其大小为通过 `EnsureCapacity` 方法计算出的新容量值。它会将现有项从 `_items` 数组复制到这个新数组中。新数组将包含 `_items` 数组中的所有现有项以及四个新的空单元。最后，这个新数组将替换现有的 `_items` 数组。让我们来看一下 `Capacity` 属性的实现，如清单 11-9 所示。

***清单 11-9.** `ArrayList` 类的 `Capacity` 属性的实现*

```
public virtual int Capacity
{
    get
    {
        return this._items.Length;
    }
    set
    {
        if (value != this._items.Length)
        {
            /* value 指的是由 EnsureCapacity 方法确保的新容量值。 */
            if (value > 0)
            {
                /* 用于保存现有项和新空项的临时数组。 */
                object[] destinationArray = new object[value];

                if (this._size > 0)
                {
                    /* 将现有项复制到新数组中。 */
                    Array.Copy(
                        /* 指向源数组，项将从这里被复制 */
                        this._items,
                        /* 源数组中开始复制的起始位置 */
                        0,
                        /* 指向目标数组，项将被复制到其中 */
                        destinationArray,
                        /* 目标数组中复制后项将被放置的位置 */
                        0,
                        /* 要从源数组中复制的项的总数 */
                        this._size
                    );
                }
                /* 用临时数组替换 _items，该临时数组当前保存了 _items 数组的现有内容
                 * 以及为扩容单元准备的空项。 */
                this._items = destinationArray;
            }
            else
            {
                this._items = new object[4]; /* 否则将 _items 设置为包含 4 个项的数组。 */
            }
        }
    }
}
```

### 在 `ArrayList` 中插入一系列项

`InsertRange` 方法的工作方式与 `Add` 方法略有不同。`InsertRange` 方法会将一系列项添加到 `ArrayList` 中，从 `_items` 数组的指定位置开始插入。它会从 `numbers` 的位置 3（如传递给 `InsertRange` 方法的值）开始复制，一直复制到待复制项的数量等于 `numbers`（原始序列）的容量大小（4）为止，即要插入的项数（3）。同时，计算待复制项的新索引也很重要。位置 6 是通过索引加计数计算得出的，其中索引是指从源数组开始复制的位置（作为输入传递给 `InsertRange` 进行添加，值为 3），计数是指在 `InsertRange` 方法中要插入到原始列表的项数。因此，项 `{3}` 将被复制到数组的位置 6，但原始列表的容量为 4，因此需要扩容以容纳更多项。原始列表扩容后，对于扩容后列表中位置 `{3,4,5}` 的单元格，将复制新值 `{22,33,77}`。清单 11-10 演示了 `InsertRange` 方法。

*清单 11-10. `ArrayList` 类的 `InsertRange` 方法示例*

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

namespace Ch11
{
    class Program
    {
        static void Main(string[] args)
        {
            ArrayList numbers = new ArrayList()
            {
                0,1, 2, 3
            };
            numbers.InsertRange(3, new List<int>() { 22, 33, 77 });
            ShowResult(numbers);
        }

        public static void ShowResult(IEnumerable aList)
        {
            foreach (var item in aList)
                Console.Write("{0}\t", item);
            Console.WriteLine();
        }
    }
}
```

该程序将产生以下输出：

```
0       1       2       22      33      77      3
```

此过程如图 11-12 所示。

![images](img/9781430248606_Fig11-12.jpg)

*图 11-12. `ArrayList` 类的 `InsertRange` 操作*

从图 11-12 可以看出：

*   CLR 从原始列表复制项，从指定位置（在清单 11-10 中为 3）开始，直到达到要复制的项数（即 1，因为它是通过 `_size - index` 计算得出的，即 (4 - 3) = 1）。因此它会复制位置 3 的项，并将其存储在 `_items` 数组的位置 6。
*   CLR 会将新值插入到 `_items` 数组位置 3 至 5 的空闲单元格中。

### `ArrayList` 中的删除操作

如果要从 `ArrayList` 中删除项，可以使用 `Remove` 方法。清单 11-11 中的程序演示了 `ArrayList` 类的 `Remove` 方法的用法。

*清单 11-11. 从 `ArrayList` 中删除项*

```csharp
using System;
using System.Collections;

namespace Ch11
{
    class Program
    {
        static void Main(string[] args)
        {
            ArrayList terrestrialPlanets = new ArrayList();
            terrestrialPlanets.Add("Mercury");
            terrestrialPlanets.Add("Venus");
            terrestrialPlanets.Add("Earth");
            terrestrialPlanets.Add("Mars");

            terrestrialPlanets.Remove("Venus");
            ShowResult(terrestrialPlanets);
        }

        public static void ShowResult(IEnumerable aList)
        {
            foreach (string item in aList)
                Console.Write("{0}\t",item);
            Console.WriteLine();
        }
    }
}
```

该程序将产生以下输出：

```
Mercury Earth   Mars
```

CLR 执行 `terrestrialPlanets.Remove("Venus")` 语句时采取以下步骤：

*1. 步骤 1*：在 `Remove` 方法中，CLR 会尝试从 `ArrayList` 类的内部数组 `_items` 中找到 `Venus` 对象的索引。然后它会在内部调用 `RemoveAt` 方法，并传入找到的 `Venus` 项的索引。

![images](img/9781430248606_Fig11-13.jpg)

*图 11-13. `ArrayList` 类中的删除操作*

*2. 步骤 2*：在 `RemoveAt` 方法内部，CLR 会调用 `Array` 类的 `Copy` 方法，并传入相关参数，例如待删除项的计算索引以及 `ArrayList` 类的 `_size` 字段。此复制操作会逐一替换项。CLR 复制 `Earth` 和 `Mars`，以替换 `_items` 数组中的 `Venus` 和 `Earth`。`_items` 数组中将不再包含 `Venus`。CLR 会将 `_items` 数组中最后一个出现位置（`Mars`）的内容设置为 null。图 11-13 显示了最后一个被删除的项被设置为 null 值，并且（除非调用 `TrimToSize` 方法）内部数组 `_items` 会为已删除的项保留 null 值。`RemoveAt` 方法的实现如清单 11-12 所示。

*清单 11-12. `ArrayList` 类的 `RemoveAt` 方法的实现*

```csharp
/* index - 将要删除的项的位置 */
public virtual void RemoveAt(int index)
{
    this._size--;
    if (index < this._size)
    {
        Array.Copy(
              this._items,       /* 指向源数组——从中复制项 */
              index + 1,         /* 源数组中开始复制的位置 */
              this._items,       /* 指向目标数组——项将被复制到其中 */
              index,             /* 目标数组中放置复制项的位置 */
              this._size - index /* 将从源数组复制的项的总数 */
                  );
    }
    this._items[this._size] = null;
    this._version++;
}
```

### `ArrayList` 类的成员

本节将探讨 `ArrayList` 中使用的不同字段、构造函数和成员。

#### 字段

表 11-7 列出了 `ArrayList` 类内部用于实现 `ArrayList` 功能的不同字段。

![images](img/tab_11_7.jpg)

#### 构造函数

`ArrayList` 类有三个重载构造函数，用于初始化 `ArrayList` 类的实例。表 11-8 列出了可用于实例化 `ArrayList` 类的三个构造函数。

![images](img/tab_11_8.jpg)

#### 属性

表 11-9 列出了 `ArrayList` 类的不同属性。

![images](img/tab_11_9.jpg)

#### 方法

`ArrayList` 类具有不同的方法，可用于执行不同的操作。表 11-10 列出了 `ArrayList` 类的不同方法。

![images](img/tab_11_10.jpg)

![images](img/tab_11_10a.jpg)

![images](img/tab_11_10b.jpg)

### 数组与 `ArrayList` 的比较

`ArrayList` 是数组的高级版本。大多数需要使用数组的场景都可以改用 `ArrayList`。通常，`ArrayList` 更易于使用，并且性能与 object 类型的数组相似。表 11-11 列出了 `Array` 和 `ArrayList` 的组成元素。

![images](img/tab_11_11.jpg)

## `Stack`

`Stack` 是一种序列，只能从序列的一端访问其中的项。最后放入序列的数据项最先被处理。所有活动都发生在 `Stack` 的顶部。`Push` 操作将数据项放在 `Stack` 的顶部，而 `Pop` 从 `Stack` 顶部移除数据项。

### .NET 中的 Stack

当实例化 `Stack` 类而未指定容量时，`Stack` 的初始容量为 10。`Stack` 的初始容量将被设置为默认容量 `N`（= 10），该值默认存储于 `Stack` 类的内部字段 `_defaultCapacity` 中，除非另外提供了不同的初始容量。`Stack` 类在内部使用 `_size` 字段来表示内部 `_array` 当前持有的项数。如果 `Stack` 的当前容量为 10 且持有 3 项，则 `_size` 字段的值为 3。当需要时，容量将增加到 `2N` 以扩展内部 `_array`。图 11-14 演示了 `Stack` 操作的行为。

![images](img/9781430248606_Fig11-14.jpg)

**图 11-14. Stack 基础**

如果栈的当前容量为 10，并且需要添加另一项，它会将容量增加到 10 × 2 = 20（后续依次为 20 × 2 = 40、40 × 2 = 80、80 × 2 = 160、160 × 2 = 320、320 × 2 = 640，以此类推，以便在 `Stack` 中容纳更多项）。将新项添加到 `Stack` 后，它会将 `_size` 字段增加 1，因此在添加之后 `_size` 字段的值将变为 11。

### Stack 声明

在 .NET 中，`Stack` 类定义在 `mscorlib.dll`（`C:\Windows\Microsoft.NET\Framework\v4.0.30319`）程序集的 `System.Collections` 命名空间中，如图 11-15 所示。

![images](img/9781430248606_Fig11-15.jpg)

**图 11-15. System.Collections 命名空间中的 Stack 类**

`Stack` 类的签名如下：

```csharp
public class Stack : ICollection, IEnumerable, ICloneable
```

让我们看一个 `Stack` 使用的示例，如清单 11-13 所示。

**清单 11-13. Stack 类示例**

```csharp
using System;
using System.Collections;

namespace Ch11
{
    class Program
    {
        static void Main(string[] args)
        {
            Stack terrestrialPlanets = new Stack();
            terrestrialPlanets.Push("Mercury");
            terrestrialPlanets.Push("Venus");
            terrestrialPlanets.Push("Earth");
            terrestrialPlanets.Push("Mars");

            ShowResult(terrestrialPlanets);
        }

        public static void ShowResult(IEnumerable aList)
        {
            foreach (string item in aList)
                Console.Write("{0}\t", item);
            Console.WriteLine();
        }
    }
}
```

该程序将产生以下输出：

```
Mars    Earth   Venus   Mercury
```

### Stack 的实例化

当调用三个重载构造函数之一时，`Stack` 开始生效：

```csharp
public Stack()                          {}
public Stack(int initialCapacity)       {}
public Stack(ICollection col)           {}
```

当 CLR 执行第一个版本的 `Stack` 构造函数时，它使用默认值 10 初始化内部 `_array`。第二个版本的构造函数使用作为参数 `initialCapacity` 提供的给定大小初始化 `_array`。对于第三个版本的构造函数，CLR 获取参数 `col` 的大小（使用 `col` 的 `Count` 属性值），以此大小初始化 `_array`，并将 `col` 的全部内容复制到 `_array` 中。图 11-16 演示了 `Stack` 构造函数的实例化。

![images](img/9781430248606_Fig11-16.jpg)

**图 11-16. Stack 类及其构造函数**

`Stack` 构造函数的实现如清单 11-14 所示。

**清单 11-14. 重载 Stack 构造函数的实现**

```csharp
public Stack()
{
    this._array = new object[10];
    this._size = 0;
    this._version = 0;
}

public Stack(int initialCapacity)
{
    if (initialCapacity < 10)
    {
        initialCapacity = 10;
    }
    this._array = new object[initialCapacity];
    this._size = 0;
    this._version = 0;
}
```

从第二个构造函数可以看到，它使用 `initialCapacity` 来定义内部 `_array` 的大小。第三个版本的 `Stack` 构造函数接受一个 `Collection` 对象作为输入，并根据给定的 `Collection` 对象初始化 `Stack` 对象。清单 11-15 演示了 `Stack` 类第三个构造函数的实现。

**清单 11-15. 接受 Collection 作为输入的 Stack 构造函数的实现**

```csharp
public Stack(ICollection col) : this((col == null) ? 0x20 : col.Count)
{
    if (col == null)
    {
        throw new ArgumentNullException("col");
    }
    IEnumerator enumerator = col.GetEnumerator();
    while (enumerator.MoveNext())
    {
        this.Push(enumerator.Current);
    }
}
```

### Stack 中的 Push 操作

当 CLR 将元素推入 `Stack` 时，它会检查 `_size` 字段与内部 `_array` 的长度是否相同。如果相同，则 CLR：

*   在本地创建一个大小为当前 `_array x 2` 的临时新数组
*   将现有 `_array` 的内容复制到这个新数组中
*   将这个临时本地数组复制到 `_array`

图 11-17 演示了基于 `Stack` 类的内部 `_array` 的 `Push` 和 `Pop` 操作，CLR 将添加到 `Stack` 的项存储在该数组中。

![images](img/9781430248606_Fig11-17.jpg)

**图 11-17. Stack 中的 Push 和 Pop 操作**

`Push` 方法的实现如清单 11-16 所示。

**清单 11-16. Stack 类 Push 方法的实现**

```csharp
public virtual void Push(object obj)
{
    /* _size 表示 _array 中正在使用的单元数。 */
    if (this._size == this._array.Length)                                    
    {
        object[] destinationArray = new object[2 * this._array.Length];
        Array.Copy(this._array, 0, destinationArray, 0, this._size);
        this._array = destinationArray;
    }
    this._array[this._size++] = obj;
    this._version++;
}
```

### Stack 中的 Peek 和 Pop 操作

当 CLR 执行 `Peek` 方法时，它从 `Stack` 类的 `_array` 中返回顶部项的一个副本，如清单 11-17 使用 `Peek` 方法的实现所示。

**清单 11-17. Stack 类 Peek 方法的实现代码**

```csharp
public virtual object Peek()
{
    /* 它复制 _array 中位于位置 (_size - 1) 的项 */
    return this._array[this._size - 1];
}
```

另一方面，`Pop` 方法将从 `Stack` 的 `_array` 中返回最顶部的项，并将该位置的值设置为 null，以移除该位置的值。清单 11-18 演示了 `Stack` 类 `Pop` 方法的实现。

**清单 11-18. Stack 类 Pop 方法的实现**

```csharp
public virtual object Pop()
{
    /* 将 _array 中最顶部的值复制到 obj2 */
    object obj2 = this._array[--this._size];
    /* 将 _array 最顶部位置的值设为 null */
    this._array[this._size] = null;
    return obj2;
}
```

### 栈中的清空操作

`Stack` 类的 `Clear` 方法会将 `_array` 中存储的所有现有项重置为其默认值，并将 `Stack` 类的 `_size` 设置为零。`Clear` 方法不会调整 `_array` 的大小，而是清除其中存储的所有值。清单 11-19 展示了 `Clear` 方法的实现。

***清单 11-19. Stack 类 Clear 方法的实现***

```
public virtual void Clear()
{
    Array.Clear(
        this._array, /* The original array which to reset */
        0,           /* The starting index from where the reset will start */
        this._size   /* Total number of item to reset which is the size of
                      * the _array */
        );
    this._size = 0;  /* Set the size of the Stack as 0 which makes the Count
                      * property as 0 as the Count property is return
                      * this._size; */
    this._version++;
}
```

### Stack 类的成员

`Stack` 类提供了多种用于在列表中执行 `Push` 和 `Pop` 操作的方法。

#### 字段

表 11-12 列出了 `Stack` 类内部用于实现栈功能的各种字段。

![images](img/tab_11_12.jpg)

#### 构造函数

`Stack` 类有三个重载构造函数，用于初始化 `Stack` 类的实例。

![images](img/tab_11_13.jpg)

#### 属性

表 11-14 列出了 `Stack` 类的各种属性。

![images](img/tab_11_14.jpg)

#### 方法

`Stack` 类拥有多种方法，可用于执行不同操作。表 11-15 列出了 `Stack` 类中使用的各种方法。

![images](img/tab_11_15.jpg)

![images](img/tab_11_15a.jpg)

## Queue

`Queue` 是一种数据结构，它使 CLR 能够以“先进先出”的方式将数据输入列表。数据项从队列的后端进入，从前端离开。当项被添加到队列末尾时，称为 `Enqueue`（入队）；而当从队列开头移除项时，称为 `Dequeue`（出队）。

### .NET 中 Queue 的大小

`Queue` 的大小用 `N` 表示，`N` 的默认值为 32，除非为大小指定了其他值。图 11-18 演示了 `Queue` 类。

![images](img/9781430248606_Fig11-18.jpg)

***图 11-18. Queue 类基础***

### Queue 声明

定义在 `mscorlib.dll` 程序集的 `System.Collections` 命名空间中的 `Queue` 类如图 11-19 所示。

![images](img/9781430248606_Fig11-19.jpg)

***图 11-19. System.Collections 命名空间中的 Queue***

`Queue` 类的签名为：

```
public class Queue : ICollection, IEnumerable, ICloneable
```

让我们看一个 `Queue` 类的使用示例，如清单 11-20 所示。

***清单 11-20. Queue 类示例***

```
using System;
using System.Collections;

namespace Ch11
{
    class Program
    {
        static void Main(string[] args)
        {
            Queue terrestrialPlanets = new Queue();
            terrestrialPlanets.Enqueue("Mercury");
            terrestrialPlanets.Enqueue("Venus");
            terrestrialPlanets.Enqueue("Earth");
            terrestrialPlanets.Enqueue("Mars");
            ShowResult(terrestrialPlanets);
        }

        public static void ShowResult(IEnumerable aList)
        {
            foreach (string item in aList)
                Console.Write("{0}\t", item);
            Console.WriteLine();
        }
    }
}
```

该程序将产生以下输出：

```
Mercury   Venus   Earth   Mars
```

### Queue 的实例化

当你调用以下四个重载构造函数之一时，`Queue` 便开始生效：

```
public Queue()                                               {}
public Queue(int capacity)                                   {}
public Queue(ICollection col)                                {}
public Queue(int capacity, float growFactor)                 {}
```

当 CLR 执行第一个版本的 `Queue` 构造函数时，它会用默认值 32 初始化内部的 `_array`。第二个版本的构造函数使用通过 `capacity` 参数提供的给定大小来初始化 `_array`。对于第三个版本的构造函数，CLR 获取参数 `col` 的大小（使用 `col` 的 `Count` 属性值），并用此大小初始化 `_array`，然后将 `col` 的全部内容复制到 `_array` 中。图 11-20 演示了 `Queue` 构造函数的内部工作原理。

![images](img/9781430248606_Fig11-20.jpg)

***图 11-20. Queue 类及其构造函数***

清单 11-21 展示了 `Queue` 构造函数的实现。

***清单 11-21. Queue 类构造函数的实现***

```
public Queue() : this(0x20, 2f){}
public Queue(ICollection col) : this((col == null) ? 0x20 : col.Count)
{
    IEnumerator enumerator = col.GetEnumerator();
    while (enumerator.MoveNext())
    {
        this.Enqueue(enumerator.Current);
    }
}
public Queue(int capacity) : this(capacity, 2f){}
public Queue(int capacity, float growFactor)
{
    this._array = new object[capacity];
    this._head = 0;
    this._tail = 0;
    this._size = 0;
    this._growFactor = (int) (growFactor * 100f);
}
```

### Queue 中的 Enqueue 和 Dequeue 操作

当 CLR 将元素入队到 `Queue` 中时，它会检查 `_size` 字段与内部 `_array` 的长度是否相等。如果相等，则 CLR 会：

*   使用新长度（即 `_array` 的当前长度加四）来确保内部 `_array` 的容量
*   内部调用 `SetCapacity` 方法为 `Queue` 设置这个新值
*   将元素放入 `_array` 的顶部

图 11-21 演示了 `Queue` 类的 `Enqueue` 和 `Dequeue` 操作。

![images](img/9781430248606_Fig11-21.jpg)

***图 11-21. Queue 类中的 Enqueue 和 Dequeue 操作***

清单 11-22 演示了 `Dequeue` 方法的实现。

***清单 11-22. Queue 类 Dequeue 方法的实现***

```
public virtual object Dequeue()
{
    object obj2 = this._array[this._head];
    this._array[this._head] = null;
    this._head = (this._head + 1) % this._array.Length;
    this._size--;
    this._version++;
    return obj2;
}
```

清单 11-23 演示了 `Enqueue` 方法的实现。

***清单 11-23. Queue 类 Enqueue 方法的实现***

```
public virtual void Enqueue(object obj)
{
    if (this._size == this._array.Length)
    {
        int capacity = (int) ((this._array.Length * this._growFactor) / 100L);
        if (capacity < (this._array.Length + 4))
        {
            capacity = this._array.Length + 4;
        }
        this.SetCapacity(capacity);
    }
    this._array[this._tail] = obj;
    this._tail = (this._tail + 1) % this._array.Length;
    this._size++;
    this._version++;
}
```


### 队列中的清空操作

`Queue` 类的 `Clear` 方法会将 `_array` 中存储的所有现有项重置为其默认值，并将 `Queue` 类的 `_size`、`_head` 和 `_tail` 设置为零。`Clear` 方法并不会删除 `_array` 中存储的所有项，而是用默认值重置它们。`Clear` 方法的实现如清单 11-24 所示。

*清单 11-24. Queue 类的 Clear 方法的实现*

```
public virtual void Clear()
{
    Array.Clear(
        this._array,  /* 要重置的原始数组 */
        _head, ,      /* 重置开始位置的起始索引 */
        this._size,   /* 要重置的项总数 */
        );
    this._head = 0;
    this._tail = 0;
    this._size = 0;
    this._version++;
    this._size = 0; ,   /* 将 Queue 的大小设为 0，这会使 Count 属性返回 0，
                         * 因为 Count 属性返回 this._size； */
    this._version++;
}
```

### Queue 类的成员

本节将探讨 `Queue` 中使用的不同字段、构造函数和成员。

#### 字段

表 11-16 列出了 `Queue` 类内部用于实现队列功能的不同字段。

![images](img/tab_11_16.jpg)

#### 构造函数

`Queue` 类有四个重载构造函数，用于初始化 `Queue` 类的实例。表 11-17 列出了可用于实例化 `Queue` 类的四个构造函数。

![images](img/tab_11_17.jpg)

#### 属性

表 11-18 列出了 `Queue` 类的不同属性。

![images](img/tab_11_18.jpg)

#### 方法

`Queue` 类拥有不同的方法，可用于执行不同的操作。表 11-19 列出了 `Queue` 类中使用的不同方法。

![images](img/tab_11_19.jpg)

## Hashtable

`Hashtable` 类包含一个 `buckets` 数组，该数组存储集合中的元素。`bucket` 是 `Hashtable` 中元素的虚拟子组，这使得搜索和检索比大多数集合更快、更容易。.NET 中的 `Hashtable` 表示键值对的集合，这些键值对根据键的哈希码进行组织。*哈希函数*是一种算法，它根据键返回一个数值哈希码。哈希函数对于同一个键必须始终返回相同的哈希码，并且两个不同的键也可能生成相同的哈希码（冲突）。但是，如果哈希函数能为每个唯一键生成唯一的哈希码，则从哈希表中检索元素时性能会更好。

### .NET 中 Hashtable 的大小

`Hashtable` 的初始大小为 3（如表 11-20 所示的第一个质数），它将通过使用表 11-20 中显示的值之一来调整大小，以容纳更多项。

![images](img/tab_11_20.jpg)

CLR 使用 `primes` 数组中的 3（如表 11-20 所示）初始化其默认大小，并逐步添加 `primes` 数组中的下一个质数来扩展大小以容纳更多项。否则，CLR 会手动生成一个新的质数来调整 `Hashtable` 的大小。

### Hashtable 声明

`Hashtable` 类定义在 .NET 的 `mscorlib.dll`（`C:\Windows\Microsoft.NET\Framework\v4.0.30319`）程序集的 `System.Collections` 命名空间中，如图 11-22 所示。

![images](img/9781430248606_Fig11-22.jpg)

*图 11-22. System.Collections 命名空间中的 Hashtable 类*

`Hashtable` 类的签名如下：

```
public class Hashtable :
                  IDictionary, ICollection, IEnumerable, ISerializable,
                  IDeserializationCallback, ICloneable
```

清单 11-25 展示了一个 `Hashtable` 的示例。

*清单 11-25. Hashtable 类的示例*

```
using System;
using System.Collections;

namespace Ch11
{
    class Program
    {
        static void Main(string[] args)
        {
            Hashtable terrestrialPlanets = new Hashtable();
            terrestrialPlanets.Add("Mercury",       
                                   "The innermost of the eight planets.");
            terrestrialPlanets.Add("Venus",            
                                   "The second planet from the Sun.");
            terrestrialPlanets.Add("Earth",             
                                   "The third planet from the Sun.");
            terrestrialPlanets.Add("Mars",              
                                   "The fourth planet from the Sun.");
            terrestrialPlanets.Add("Vesta",              
                         "One of the largest asteroids in the Solar System.");

            Console.WriteLine(
                "Mercury\t{0}\nVenus\t{1}\nEarth\t{2}\nMars\t{3}\nVesta\t{4}",
                terrestrialPlanets["Mercury"],
                terrestrialPlanets["Venus"],
                terrestrialPlanets["Earth"],
                terrestrialPlanets["Mars"],
                terrestrialPlanets["Vesta"]);
        }
    }
}
```

该程序将产生以下输出：

```
Mercury               The innermost of the eight planets.
Venus                 The second planet from the Sun.
Earth                 The third planet from the Sun.
Mars                  The fourth planet from the Sun.
Vesta                 One of the largest asteroids in the Solar System.
```

### Hashtable 的实例化

当调用以下 15 个重载构造函数之一时，`Hashtable` 就会生效：

```
public Hashtable()                                                      {}
public Hashtable(bool trash)                                            {}
public Hashtable(IDictionary d)                                         {}
public Hashtable(IEqualityComparer equalityComparer)                    {}
public Hashtable(int capacity)                                          {}
public Hashtable(IDictionary d, IEqualityComparer equalityComparer)     {}
public Hashtable(IDictionary d, float loadFactor)                       {}
public Hashtable(IHashCodeProvider hcp, IComparer comparer)             {}
public Hashtable(int capacity, IEqualityComparer equalityComparer)      {}
public Hashtable(IDictionary d, IHashCodeProvider hcp,
                                                 IComparer comparer)    {}
public Hashtable(IDictionary d, float loadFactor, IEqualityComparer
                                                   equalityComparer)    {}
public Hashtable(int capacity, IHashCodeProvider hcp,
                                                 IComparer comparer)    {}
public Hashtable(int capacity, float loadFactor, IEqualityComparer
                                                   equalityComparer)    {}
public Hashtable(IDictionary d, float loadFactor, IHashCodeProvider hcp,
                                                 IComparer comparer)    {}
public Hashtable(int capacity, float loadFactor, IHashCodeProvider hcp,  
                                                 IComparer comparer)    {}
```

当 CLR 执行第一个版本的 `Hashtable` 构造函数时，它会使用默认大小 3 来初始化内部数组 `buckets`。在 `Add` 操作中，CLR 通过检查 `Hashtable` 中当前元素的数量来判断是否可以将项存储在 `buckets` 数组中，否则会增大 `Hashtable` 的大小以容纳新项。


### 哈希表中的添加操作

当你向 `Hashtable` 中添加新项时，CLR 会通过调用 `InitHash` 方法，为给定项关联的键计算哈希码：

```csharp
/* num3 指代给定项的键的哈希码 */
uint num3 = this.InitHash(key, this.buckets.Length, out num, out num2);
```

`InitHash` 方法会计算给定项键的哈希码。其实现如下：

```csharp
/* incr 保存 num2 的值 */
private uint InitHash(object key, int hashsize, out uint seed, out uint incr)
{
    uint num = (uint) (this.GetHash(key) & 0x7fffffff);
    seed = num;
    incr = 1 + ((uint) (((seed * 0x65) + 1) % (hashsize - 1)));
    return num;
}
```

CLR 使用 `num3` 变量（包含哈希码）来生成槽位索引（指向 `buckets` 数组中将要添加项的位置），以便将项存入 `buckets` 表（`buckets` 是一维数组，每个单元称为 `buckets` 的一个槽位）。`buckets` 数组的每个元素包含一个 `bucket`，它被定义为一个 `struct` 类型，如代码清单 11-26 所示。

***代码清单 11-26.** Hashtable 类中使用的 Bucket 结构体实现*

```csharp
private struct bucket
{
    public int           hash_coll;   /* 保存键的哈希码 */
    public object        key;         /* 存储键 */
    public object        val;         /* 存储键关联的值 */
}
```

槽位索引将使用给定键的哈希码和当前 `buckets` 数组的长度计算：

```csharp
/* num6 指代 buckets 表的槽位索引。 */
int num6 = (int) (num % this.buckets.Length);
```

CLR 使用该槽位索引作为 `buckets` 表中的位置，用于向 `buckets` 表添加项。计算出槽位索引后，CLR 会根据三种条件尝试向 `buckets` 添加项：无冲突、有冲突、重复检查。接下来的章节将详细探讨每一种情况。

#### 向哈希表添加项时无冲突

CLR 使用槽位索引（`num6`）在 `buckets` 中寻找空闲槽位，检查该位置是否已被占用或是否存在重复键。如果没有冲突，CLR 会将键和值添加到存储在 `buckets` 数组中的 `bucket` 实例里，该实例位于槽位索引（`num6`）所指的位置，如下实现所示：

```csharp
/* 通过检查 bucket 来判断 buckets 数组槽位索引（num6）位置的项是否包含任何键，
 * 从 buckets 数组 num6 位置返回的 bucket，其 Key 字段是否为 null */
if ((this.buckets[num6].key == null) ||
    ((this.buckets[num6].key == this.buckets) &&
    ((this.buckets[num6].hash_coll & 0x80000000L) == 0L)))
{
    if (index != -1)
    {
        num6 = index;
    }
    Thread.BeginCriticalRegion();
    this.isWriterInProgress = true;

    /* 将项的值存储到之前计算出的槽位索引 num6 位置的 buckets 数组中 */
    this.buckets[num6].val = nvalue;

    /* 将项的键存储到之前计算出的槽位索引 num6 位置的 buckets 数组中 */
    this.buckets[num6].key = key;

    /* num3 指代从键生成的哈希码 */
    this.buckets[num6].hash_coll |= (int) num3;

    /* 增加 count，它代表 buckets 数组中存储的项的总数。 */
    this.count++;
    this.UpdateVersion();
    this.isWriterInProgress = false;
    Thread.EndCriticalRegion();
}
```

因此，CLR 将项添加到 `buckets` 数组的槽位索引（`num6`）位置。

#### 向哈希表添加项时发生冲突

如果 `buckets` 中索引（`num6`）位置的槽位已被占用，CLR 会使用旧的槽位索引重新生成槽位索引（即 `num6` 的值会被重新生成）。同时，它还会通过对旧的 `hash_coll` 值执行“或”操作，来修改 `buckets` 数组中旧生成槽位索引（`num6`）位置所存储项的 `hash_coll` 值：

```csharp
/* 通过执行“或”操作更新 hash_coll 值 */
this.buckets[num6].hash_coll |= -2147483648;
```

这个新计算出的槽位索引（重新生成的 `num6`）用于检查 `buckets` 在该位置是否有空闲槽位。如果 CLR 在 `buckets` 中找到任何空闲槽位，则将给定项添加到该槽位；否则会重复查找 `buckets` 中的可用槽位。其实现如下：

```csharp
{
    if ((index == -1) && (this.buckets[num6].hash_coll >= 0))
    {
        /* 更改旧槽位项的哈希码值 */
        this.buckets[num6].hash_coll |= -2147483648;
        this.occupancy++;
    }

    /* 生成新的槽位索引并存入 num6。num2 参见前面讨论的 InitHash 方法 */
    num6 = (int) ((num6 + num2) % ((ulong) this.buckets.Length));
    if (++num4 < this.buckets.Length)
    {
        /* 转到 CLR 检查空闲槽位可用性的代码块 */
    }
}
```

当你尝试向 `Hashtable` 中添加更多项，但 `Hashtable` 中的总项数开始超过 `Hashtable` 的大小限制时，`buckets` 的大小必须扩展（如代码清单 11-25 所示，当前 `buckets` 大小为 3，而程序试图添加更多项）。CLR 会从 `primes` 数组中选取下一个素数（例如 7），并调用 `rehash` 方法，将现有项从旧的 `buckets` 重新分布到新的扩展后的 `buckets` 中，同时根据新的 `buckets` 长度和 `buckets` 数组中存储的每个现有键的哈希码值，为这些项计算新的槽位索引。在此阶段，CLR 会通过执行与 `0x7fffffff` 的“或”操作，将所有负的 `hash_coll` 值（如前所述，当索引被占用时 CLR 会更新该项的 `hash_coll`）替换掉，从而回滚该项之前 `hash_coll` 的值：

```csharp
bucket.hash_coll & 0x7fffffff
```

### 向哈希表添加项时出现重复项

当 CLR 向 `Hashtable` 中添加项时，如果发现任何重复的键，CLR 会引发异常，因为 `Hashtable` 不允许键重复。图 11-23 演示了 CLR 在 `Hashtable` 中执行 `Add` 操作的过程。

![images](img/9781430248606_Fig11-23.jpg)

图 11-23. `Hashtable` 中的 Add 操作

从图 11-23 可以看出：

* CLR 将 `buckets` 大小初始化为默认值 3，并且 `buckets` 中的每个桶都使用其默认值进行初始化。例如，`bucket` 结构体包含 `int` 类型的 `hash_coll`、`object` 类型的 `key` 和 `val`，因此 `buckets` 中的每个桶被初始化为 `{0, null, null}`。
* 第一个项 `Mercury` 被添加到 `buckets` 数组的位置 0，因为计算出的索引为 0。
* 在添加 `Venus` 的迭代中，CLR 为 `Venus` 生成了槽索引 0，但该位置已被 `Mercury` 占用。因此生成了一个新的槽索引 2，项 `Venus` 被添加到 `buckets` 数组的位置 2。此外，索引 0 的 `hash_coll` 值通过 `0x7fffffff` 进行按位或运算，这个按位或运算得到的值将在 `buckets` 扩容和重新哈希时被回滚。
* 当 CLR 尝试将 `Earth` 添加到 `Hashtable` 时，发现需要扩展现有的 `buckets`。它会扩容 `buckets`，对现有项进行重新哈希，并将所有现有项连同更新后的槽索引信息添加到 `buckets` 中。随后基于新的 `buckets` 重新计算槽索引，以添加 `Earth` 项。
* 基于此添加规则，`Mars` 和 `Vesta` 项被添加到 `Hashtable` 的 `buckets` 中。

### 哈希表中的删除操作

当你尝试根据键删除 `Hashtable` 中存储的某个项时，CLR 会计算哈希码，并使用该哈希码生成索引以在 `buckets` 数组中定位该键。如果该索引包含你试图删除的键，CLR 会将 `buckets` 数组该位置存储的项的 `key` 和 `val` 设置为 null，并将 `Hashtable` 的 `count` 字段减一。

### Hashtable 类的成员

本节将探讨 `Hashtable` 中使用的不同字段、构造函数和成员。

#### 属性

表 11-21 列出了 `Hashtable` 类的不同属性。

![images](img/tab_11_21.jpg)

#### 方法

`Hashtable` 类具有不同的方法，可用于执行不同的操作。表 11-22 列出了 `Hashtable` 类的不同方法。

![images](img/tab_11_22.jpg)

![images](img/tab_11_22a.jpg)

## Dictionary

`Dictionary<TKey,TValue>` 是一个泛型数据结构，表示 C# 中键/值的集合。它维护一个 `buckets` 表和一个 `entries` 表来实现 `Dictionary` 功能。`entries` 表包含一个条目结构体数组，用于保存键和值信息，而 `buckets` 表则根据存储在 `entries` 表中的键来维护项的索引或位置。图 11-24 演示了 `Dictionary<TKey,TValue>` 类中 `buckets` 表与 `entries` 表之间的关系。

![images](img/9781430248606_Fig11-24.jpg)

图 11-24. `Dictionary<TKey, TValue>` 类中的桶与条目关系

### .NET 中 Dictionary 的大小

`Dictionary<TKey, TValue>` 类将 `buckets` 和 `entries` 表初始化为默认大小 3，但该大小会变化以容纳更多放入其中的项。CLR 使用表 11-23 中显示的值（质数）之一来调整 `buckets` 和 `entries` 表的大小。否则，CLR 会手动生成一个质数来调整 `buckets` 和 `entries` 表的大小。

![images](img/tab_11_23.jpg)

### Dictionary 声明

`Dictionary<TKey, TValue>` 类定义在 .NET 中 `mscorlib.dll` 程序集的 `System.Collections.Generic` 命名空间下，如图 11-25 所示。

![images](img/9781430248606_Fig11-22.jpg)

图 11-25. `System.Collections.Generic` 命名空间中的 `Dictionary<TKey, TValue>`

`Dictionary<TKey, TValue>` 类的签名如下：

```
public class Dictionary<TKey, TValue> :
    IDictionary<TKey, TValue>,
    ICollection<KeyValuePair<TKey, TValue>>,
    IEnumerable<KeyValuePair<TKey, TValue>>,
    IDictionary,
    ICollection,
    IEnumerable,
    ISerializable,
    IDeserializationCallback
```

代码清单 11-27 给出了 `Dictionary<TKey, TValue>` 类的示例。

代码清单 11-27. `Dictionary<TKey,TValue>` 类的示例

```
using System;
using System.Collections.Generic;

namespace Ch11
{
    class Program
    {
        static void Main(string[] args)
        {
            IDictionary<string, string> terrestrialPlanets =
                                        new Dictionary<string, string>();

            terrestrialPlanets.Add("Mercury",
                                   "The innermost of the eight planets.");
            terrestrialPlanets.Add("Venus",
                                   "The second planet from the Sun.");
            terrestrialPlanets.Add("Earth",
                                   "The third planet from the Sun.");
            terrestrialPlanets.Add("Mars",
                                   "The fourth planet from the Sun.");
            terrestrialPlanets.Add("Vesta",
                         "One of the largest asteroids in the Solar System.");
            terrestrialPlanets.Add("Ceres",
                               "The dwarf planet in the inner Solar System.");
            terrestrialPlanets.Add("Pallas",
                                   "One of the largest in the Solar System.");

            Console.WriteLine("Mercury\t{0}\nVenus\t{1}\nEarth\t{2}\nMars\t{3}\nVesta\t{4}\nCeres\t{5}\nPallas\t{6}\n",
                terrestrialPlanets["Mercury"],
                terrestrialPlanets["Venus"],
                terrestrialPlanets["Earth"],
                terrestrialPlanets["Mars"],
                terrestrialPlanets["Vesta"],
                terrestrialPlanets["Ceres"],
                terrestrialPlanets["Pallas"]);
        }
    }
}
```

代码清单 11-27 中的程序将产生以下输出：

```
Mercury                 The innermost of the eight planets.
Venus                   The second planet from the Sun.
Earth                   The third planet from the Sun.
Mars                    The fourth planet from the Sun.
Vesta                   One of the largest asteroids in the Solar System.
Ceres                   The dwarf planet in the inner Solar System.
Pallas                  One of the largest in the Solar System
```

### Instantiation of the Dictionary

当你调用以下六个重载构造函数之一时，`Dictionary<TKey, TValue>` 便会被实例化：

```
public Dictionary()                                                {}
public Dictionary(IDictionary<TKey, TValue> dictionary)            {}
public Dictionary(IEqualityComparer<TKey> comparer)                {}
public Dictionary(int capacity)                                    {}
public Dictionary(IDictionary<TKey, TValue> dictionary, IEqualityComparer<TKey> comparer) {}
public Dictionary(int capacity, IEqualityComparer<TKey> comparer)  {}
```

当 CLR 执行 `Dictionary` 的构造函数时，它会初始化其内部数据结构 `buckets` 和 `entries`。`buckets` 表保存着 `entries` 表的索引，而 `entries` 表则根据使用 `Key` 计算出的索引保存 `{Key, Value}` 信息。`Key` 和 `Value` 信息通过 `Entry` 结构体存储在 `entries` 表中。`Entry` 结构体的实现如清单 11-28 所示。

*Listing 11-28. The Implementation of the Entry Struct Used in the Dictionary Class*

```
private struct Entry
{
    public int       hashCode;   /* It holds the hash code for the Key */
    public TKey      key;        /* It holds the key of the item */
    public int       next;       /* It holds the index of an Entry from the entries table */
    public TValue    value;      /* It holds the value of the item */
}
```

### Dictionary 中的添加操作

在 `Dictionary` 的 `Add` 操作中，CLR 首先初始化两个内部数据结构 `buckets` 和 `entries`。初始化这些数据结构之后，CLR 计算 `buckets` 表的索引，在该位置上 `buckets` 表的条目指向包含键和值的 `entries` 表。然后 CLR 将相关项添加到 `Dictionary` 中并存储键和值。

#### Bucket 和 Entry 的初始化

当 CLR 首次执行 `Dictionary<TKey, TValue>` 中的 `Add` 操作时，它会使用默认值初始化两个数据结构——`buckets` 和 `entries`。例如，`buckets` 中的每个项都初始化为 `-1`，而 `entries` 表中的每个项都初始化为其默认值：

```
{
     0        /* hashCode */,
     null     /* key */,
     0        /* next item in the entry */,
     null     /* value */
}
```

#### 索引计算

CLR 使用以下语句计算给定键 (`Ki`) 的哈希码 (`Hc`)：

```
/* Calculates the Hashcode */
int num = this.comparer.GetHashCode(key) & 0x7fffffff;
```

然后，CLR 使用 `Hc` (`num`) 和 `buckets` 的长度通过以下语句计算索引：

```
int index = num % this.buckets.Length;  /* Calculates the index */
```

这个索引 `Ib` 用于在 `buckets` 表中查找可用的空闲单元格（其值为 `-1`），如果找到，它将在 `buckets` 表中的 `Ib` 位置存储来自 `entries` 表的项的位置（相关项基于 `Dictionary` 的 `count` 字段存储）作为索引。

索引 `Ib` 用作 `buckets` 表中的位置，用于存储 `entries` 表的位置，而与该键关联的值（为其计算了索引 `Ib`）已存储在该位置。

#### 向 Dictionary 添加项时的无冲突、冲突和重复检查

在此过程中，CLR 会计算 `buckets` 的索引以存储相关项，此时可能发生一些冲突。以下各节将对此进行更详细的探讨。

##### 向 Dictionary 添加项时无冲突

CLR 检查 `buckets` 表中索引 `Ib`（用作在 `buckets` 表中查找的位置编号）是否有空闲单元格，或者该索引 `Ib` 位置上的 `buckets` 值是否已被填充，如以下语句所示：

`int i = this.buckets[index]; i >= 0; i = this.entries[i].next`

表达式 `i >= 0` 指示在计算出的索引 `Ib` 位置上的 `buckets` 中是否存在任何项。如果数组查找 (`this.buckets[index]`) 的结果是 `-1`（`-1` 由 CLR 设置用于初始化 `buckets` 表的桶），则该索引位置上的桶（单元格）尚未被使用。因此，`-1` 表示相关的桶单元格已被初始化但尚未使用。CLR 将使用此单元格在 `entries` 表中存储项的位置（将项与为其计算 `Ib` 的键关联），该位置基于 `Dictionary` 类的 `freeList` 字段（作为位置）。

CLR 使用 `Dictionary` 类的当前 `count`（`freeList` 使用 `count` 的值）作为位置（对于清单 11-27 中所示的键 `Mercury` `int`，该值为 `0`）来将项存储到 `entries` 表中：

```
/* freeList holds the value of the count of the Dictionary */
this.entries[freeList].hashCode = num;
/* The value of buckets at position index Ib stores into the next to do the linked with collide data */
this.entries[freeList].next           = this.buckets[index];
this.entries[freeList].key            = key;
this.entries[freeList].value          = value;
/* Update the value of the buckets at position of the computed index Ib with the current count (freeList) value. So now the entries and buckets holding the same index for the Key */
this.buckets[index]                   = freeList;
```

CLR 还会将 `Dictionary` 类的 `count` 增加 1，该值稍后将用作 `entries` 表的位置，以便将下一项添加到 `Dictionary` 中。

`buckets` 表中的每个项都包含索引信息，该信息引用回 `entries` 表中存储了与键关联的项的那个索引。

##### 向 Dictionary 添加项时的冲突和重复检查

如果数组查找 (`buckets[index]`) 的返回值大于 `-1`，则意味着 `buckets` 的单元格已被占用。因此，`entries` 表中存在一个条目，并且数组查找返回值指向 `entries` 表中可以找到该条目的位置。这称为*冲突*。为了解决冲突，CLR 首先遍历存储在 `entries` 表中某个位置的条目 (`Ec`)，该位置存储了 `buckets` 表中的索引 `Ib`（作为值）。然后，它检查该键的哈希码是否存储在 `entries` 表中的条目 `Ec` 项中，以及当前键（与要添加的项关联）的相关哈希码是否相同。如果相同，CLR 会抛出关于重复项的异常。

##### 向 Dictionary 添加项时的冲突

如果给定项 (`Gi`) 存在任何冲突，则 CLR 将通过 `freeList` 变量获取 `Dictionary` 类的当前 `count` 值，并将项 `Gi` 在该位置 (`freeList`) 作为条目添加到 `entries` 表中。对于该条目的 `next` 字段，CLR 将位于 `buckets[index]` 结果位置上的 `entries` 表中的条目放入，如以下代码所示：

```markdown
**`/* 将条目表中索引位置（即 buckets[index] 结果所指位置）的条目索引，添加到当前条目（存储于 freeList 所指的 entries 表位置）的 next 字段中 */`**
`this.entries[freeList].next = this.buckets[index];`

接着，CLR 会用当前的 `freeList` 值（即当前项 `Gi` 最近存储在 `entries` 表中的位置）来更新 `buckets` 表当前索引 `Ib` 处的信息：

**`/* 用当前的 freeList（即最新的计数值）更新 buckets 表索引 (Ib) 位置的信息 */`**
`this.buckets[index] = freeList;`

这样就能确保 `buckets` 中存储了与 `entries` 表中所有项相对应的正确映射索引。图 11-26 演示了 `Dictionary<TKey,TValue>` 中的 `Add` 操作。

![images](img/9781430248606_Fig11-26.jpg)

**图 11-26.** CLR 在运行时执行 `Add` 操作

从图 11-26 可以看到 CLR 向 `Dictionary` 添加项的过程：

* CLR 用 `-1` 初始化 `buckets` 数据，并为 `entries` 表中的每一项初始化 `{0, null, 0, null}`。
* 当 CLR 尝试添加键 `Mercury` 时，它会计算用于查找 `buckets` 的索引，并检查该位置是否可用，以便为 `Mercury` 项存储 `entries` 表的索引信息。与 `Mercury` 关联的项将存储在 `entries` 表的位置 0，同时也存储在 `buckets` 数组的索引位置 0。
* 当 CLR 尝试添加 `Venus` 时，它会计算索引位置（即位置 0），但该位置已被 `Mercury` 条目占用。因此 CLR 会自增 `Dictionary` 当前的 `count` 字段（变为位置 1），然后将 `Venus` 的信息添加到 `entries` 数组中该 `Dictionary` 的 `count` 位置，并将位置 0 的项与之链接（解决冲突）。CLR 将更新后的新位置信息存储到 `entries` 表中，并将索引信息存入 `buckets` 表的位置 0。此时 `buckets` 表位置 0 的值将由 0 变为 1。
* 当 CLR 尝试向 `Dictionary` 添加键 `Mars` 时，它发现需要扩充 `buckets` 和 `entries` 数组。因此扩充后，CLR 会对 `buckets` 和 `entries` 表中已存在的项及映射信息进行重新哈希。它会基于 `Mars` 键重新计算索引，并更新 `buckets` 数组的长度。最后将 `Mars` 添加到 `entries` 数组的正确位置，并更新 `buckets` 数组的映射信息。
* 重复上述步骤，即可向数组中添加其他项。

### Dictionary 查找

CLR 在 `Dictionary` 中根据键查找项时，会遵循若干步骤。首先，它通过提供键来访问索引属性以查找 `Dictionary`。接着调用 `FindEntry` 方法，该方法会检查 `buckets` 是否为空。然后它会为给定的键计算哈希码（`num`），并使用该哈希码和 `buckets` 的长度计算查找 `buckets` 表的索引：

`num % this.buckets.Length`

`bucket [num % this.buckets.Length]` 的返回值即为 `entries` 表中用于匹配键的关联索引。CLR 使用 `bucket [num % this.buckets.Length ]` 语句返回的值进行循环，直到该值 `>= 0`；如果它不大于 0，则为 `-1`，表示没有其他与此条目关联的项。如初始化部分所学，当 `buckets` 中没有项时，默认值为 `-1`，这一点如清单 11-29 中基于键进行 `Dictionary` 查找的实现所示。

**清单 11-29.** `Dictionary` 类中 `FindEntry` 方法的实现

```
private int FindEntry(TKey key)
{
    if (this.buckets != null)
    {
        int num = this.comparer.GetHashCode(key) & 0x7fffffff;
        for (int i = this.buckets[num % this.buckets.Length]; i >= 0;
                                            i = this.entries[i].next)
        {
            if ((this.entries[i].hashCode == num) &&
                 this.comparer.Equals(this.entries[i].key, key))
            {
                return i;
            }
        }
    }
    return -1;
}
```

在此迭代过程中，它会检查 `entries` 中的项是否与查找的键具有相同的哈希码和键值；如果是，CLR 停止迭代并返回 `i` 的值（即 `entries` 表的索引）。利用此位置值，CLR 从 `entries` 表中返回一个 `Entry`，其 `Index` 属性的实现如清单 11-30 所示。

**清单 11-30.** `Dictionary<TKey, TValue>` 类中索引器的实现

```
public TValue this[TKey key]
{
    get
    {
        int index = this.FindEntry(key);
        if (index >= 0)
        {
            return this.entries[index].value;
        }

        return default(TValue);
    }
    set {.....}
}
```

### Dictionary 类的成员

`Dictionary<TKey, TValue>` 类提供了用于创建、操作和搜索项的键和值的方法。后续章节将探讨 `Dictionary` 类中使用的不同字段、构造函数和成员。

#### 属性

表 11-24 列出了 `Dictionary` 类的各个属性。

![images](img/tab_11_24.jpg)

#### 方法

`Dictionary` 类包含多种可用于执行不同操作的方法。表 11-25 列出了 `Dictionary` 类的不同方法。

![images](img/tab_11_25.jpg)

## 小结

在本章中，我们学习了 .NET 中的各种集合类型，如 `Array`、`List`、`ArrayList`、`Stack`、`Queue`、`Hashtable` 和 `Dictionary`。你了解了这些类如何动态确保容量以适应所需的数据量，以及它们是如何在内部使用数组实现的。下一章你将深入探讨 C# 中的 Linq。

## 第 12 章

![images](img/3squ.jpg)

## C# 中的 Linq

本章将讨论 .NET 中的语言集成查询 (Linq)，并详细探讨 `Enumerable` 类中定义的、用于通过 C# 执行 Linq 操作的扩展方法。首先你将学习 Linq 的基础知识，然后剖析 `Enumerable` 类中提供的每个扩展方法的后台操作。基于它们基于委托的查询语法，你将借助 `ildasm.exe` 和 .NET Reflector 工具了解这些扩展方法的内部实现。
```

## 初探 .NET 中的 Linq

在 .NET 中，任何实现了 `mscorlib.dll` 程序集中 `System.Collections.Generic` 命名空间的 `IEnumerable<T>` 接口的数据结构，都可以访问 `System.Core.dll` 程序集中 `System.Linq` 命名空间的 `Enumerable` 类里定义的所有扩展方法。在深入探讨之前需要提到，基于委托的 Linq 查询操作符定义在 `System.Core.dll` 程序集的 `Enumerable` 类中，表 12-1 列出了这些操作符的完整清单。以下代码展示了一个例子，其中 `series` 包含三个元素：

`List<string> series = new List<string>(){"One","Two","Three"};`

你可以使用 `Where` 方法筛选列表，或者使用 `Select` 方法投影输出。因为 `List<T>` 类型实现了 `IEnumerable` 接口，而 `Where` 和 `Select` 扩展方法定义在 `Enumerable` 类中，所以其类型是 `IEnumerable<T>`。例如，`Where` 扩展方法的类型为 `IEnumerable<TSource>`，如下代码所示：

```
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source, Func<TSource, bool> predicate)
```

任何实现了 `IEnumerable<T>` 的类型都可以使用 `Enumerable` 类中定义的扩展方法。例如，`List<T>` 类实现了 `IEnumerable<T>`，如下面代码中 `List<T>` 类的签名所示：

```
public class List<T> :
    IList<T>,ICollection<T>,IEnumerable<T>,IList,ICollection,IEnumerable
```

`Enumerable` 类是一个静态不可继承的类。`Enumerable` 类的定义如下代码所示：

```
.class public abstract auto ansi sealed beforefieldinit
    System.Linq.Enumerable extends [mscorlib]System.Object
```

它定义在 `System.Core.dll` 程序集的 `System.Linq` 命名空间中，如图 12-1 所示。

![images](img/9781430248606_Fig12-01.jpg)

***图 12-1.** System.Linq 中的 System.Linq.Enumerable 类*

静态 `Enumerable` 类是 `IEnumerable<T>` 各种扩展方法类型的容器，例如：

```
public static bool Contains<TSource>(
    this IEnumerable<TSource> source, TSource value)                      {}
public static int Count<TSource>(this IEnumerable<TSource> source)        {}
public static IEnumerable<TSource> Distinct<TSource>(
    this IEnumerable<TSource> source, IEqualityComparer<TSource> comparer){}
   /* 等等 */
```

## 扩展方法

扩展方法是基于委托的 Linq 查询操作的核心。关于扩展方法的更多细节可参阅第 4 章。

## Linq 中的 Lambda 表达式和表达式树

在 .NET 中，Linq 查询方法（指那些定义在 `Enumerable` 类中的扩展方法）允许你对项序列执行不同的操作，例如筛选、投影、键提取或分组。在查询操作中，你可以使用 lambda 表达式的概念来代替这些函数（即筛选、投影等），这提供了一种便捷的方式来编写可作为参数传递以供后续计算的函数。Lambda 表达式是一种 CLR 委托函数，它必须封装一个由委托类型定义的方法。Lambda 表达式类似于 CLR 委托，并且必须遵循委托类型定义的方法签名。例如：

`string expressionName = "Lambda Expression";`
`Func<string, int> filter = item => item.Length > 3;`

我们可以在 `Where` 方法中使用这个 `filter` lambda，例如：

```
/* 筛选 expressionName 变量中的字符串 */
expressionName.Where(filter);
```

也可以写成：

`expressionName.Where(item => item.Length > 3);`

通常，你可以自由地在查询方法中使用命名方法、匿名方法或 lambda 表达式。Lambda 表达式的优势在于其提供了最直接、最简洁的编写语法。Linq 还允许你使用 `Expression<T>`（定义在 `System.Core.dll` 程序集的 `System.Linq.Expressions` 命名空间）来定义 lambda 表达式。当你使用 `Expression<T>` 创建 lambda 表达式时，C# 编译器会为该 lambda 表达式生成表达式树，而不是定义方法体。下面是一个使用 `Expression<T>` 的表达式树示例：

`Expression<Predicate<int>> expression = n => n < 10;`

在编译时，C# 编译器会根据 lambda 表达式在查询操作符中的使用方式，决定是生成 IL 指令还是表达式树。编译器根据以下基本规则决定为查询方法生成表达式树还是方法体：

*   当 lambda 表达式赋值给类型为委托的变量、字段或参数时，编译器会发出与匿名方法相同的 IL。
*   当 lambda 表达式赋值给类型为 `Expression<T>` 的变量、字段或参数时，编译器会生成一个表达式树。

本章将探讨可用于基于委托的方法的 Linq 查询方法。

## Linq 中的延迟执行

*延迟执行*是一种执行模型模式，CLR 通过它确保仅当需要从基于 `IEnumerable<T>` 的信息源中提取值时才会真正提取。当任何 Linq 操作符使用延迟执行时，CLR 会将相关信息（如原始序列、谓词或选择器（如有））封装到一个迭代器中，当使用 `ToList` 方法、`ForEach` 方法或手动使用 C# 中的底层 `GetEnumerator` 和 `MoveNext` 方法从原始序列中提取信息时，就会使用该迭代器。图 12-2 演示了 Linq 中的延迟执行。

![images](img/9781430248606_Fig12-02.jpg)

***图 12-2.** 延迟执行示例*

例如，如图 12-2 所示，为了从序列 `numbers` 中提取数据，CLR 会为 `Iterator` 对象准备相关信息，在“结果获取”阶段，它会实际执行迭代器，使用准备好的谓词和/或选择器从序列中获取数据。

在 C# 中，延迟执行是通过在相关迭代器块中直接使用 `yield` 关键字来实现的。表 12-1 列出了 C# 中使用 `yield` 关键字确保延迟执行的迭代器。

![images](img/tab_12_1.jpg)

![images](img/tab_12_1a.jpg)

## Linq 中的查询方法

这里我们将研究实现基于委托语法的 Linq 查询方法的后台操作。所有查询方法都有各自的类别，如表 12-2 所示，该表总结了所有的扩展方法及其相关类别。

![images](img/tab_12_2.jpg)

![images](img/tab_12_2a.jpg)

### 基于筛选和投影的方法

本节将探讨筛选方法 `Where` 和投影方法 `Select`。


## Where 和 Select

`Where` 和 `Select` 是 `IEnumerable<TSource>` 的两个常用扩展方法，用于筛选和投影列表或序列中的数据。列表配合这两个扩展方法使用时，需要实现 `IEnumerable<T>`。`Where` 和 `Select` 扩展方法的签名如下：

```
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source, Func<TSource, bool> predicate)
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source, Func<TSource, int, bool> predicate)
```

代码清单 12-1 演示了 `Where` 和 `Select` 扩展方法的使用。

**代码清单 12-1.** Where 和 Select 子句示例

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> numbers = new List<string>()
            {
                "One", "Two", "Three", "Four", "Five", "Six", "Seven"
            };

            var numbersLengthThree =
                numbers.Where(x => x.Length == 3).Select(x => x).ToList();

            numbersLengthThree.ForEach(x => Console.WriteLine(x));
        }
    }
}
```

代码清单 12-1 创建了一个字符串序列并存储在 `numbers` 中（类型为 `IList<string>`），然后从 `numbers` 中筛选出所有字符总数等于 3 的项，并将结果投影到一个新列表 `numbersLengthThree` 中。通过 `ForEach` 方法，它遍历这个新列表并将输出显示在控制台上。代码清单 12-1 的输出如下：

```
One
Two
Six
```

### Where 和 Select 执行的内部操作

让我们仔细分析代码清单 12-1 中的代码，真正理解 CLR 在执行程序时如何处理 `Where` 和 `Select` 扩展方法。请重点关注代码清单 12-1 中的以下代码行，看看 CLR 如何处理它：

```
numbers.Where(x => x.Length == 3).Select(x => x).ToList()
```

这行代码用于筛选和投影 `numbers` 序列中的数据。图 12-3 基于代码清单 12-1 演示了 `Where` 和 `Select` 扩展方法的工作原理。

![images](img/9781430248606_Fig12-03.jpg)

**图 12-3.** Where 和 Select 扩展方法的工作方式

从图 12-3 中可以看出：

- CLR 将 `numbers` 序列作为输入传递给 `Where` 方法，同时传递一个 `MulticastDelegate` 实例，该实例持有 C# 编译器为匿名方法块 `(x => x.Length == 3)` 在编译时编译的 `<Main>b__1` 方法的相关信息。
- `Where` 方法返回一个 `WhereListIterator<string>` 迭代器的实例，该实例随后用于 `Select` 方法，同时传递另一个 `MulticastDelegate` 实例，该实例持有从匿名方法 `(x => x)` 在编译时创建的方法 `<Main>b__2` 的相关信息。
- `Select` 方法根据输入的 enumerable 实例化相应的迭代器；例如，对于代码清单 12-1 中的程序，它将实例化 `WhereSelectListIterator<string, string>` 迭代器。到这一步为止，由于延迟执行，CLR 不会处理原始列表。
- CLR 将这个迭代器实例作为输入传递给 `ToList` 方法，`ToList` 方法最终通过使用筛选条件（`<Main>b__1`）遍历序列来处理原始列表，并使用投影（`<Main>b__2`）将结果生成为新列表输出。

#### Where 方法的执行

本节探讨 CLR 在执行 `Where` 方法时所采取的步骤。

*1. 步骤 1*：C# 编译器将 `Where` 方法中的匿名方法块 `x => x.Length == 3` 编译为 `<Main>b__1`。以下是 C# 编译器为匿名方法 `x => x.Length == 3` 生成的反编译 IL 代码：

```il
.method private hidebysig static bool <Main>b__1(string x) cil managed
{
/* 代码已省略 */
    L_0000: ldarg.0

/* 获取字符串的 Length */
    L_0001: callvirt instance int32 [mscorlib]System.String::get_Length()
    L_0006: ldc.i4.3

/* 检查长度是否相等 */
    L_0007: ceq
    L_0009: stloc.0
    L_000a: br.s L_000c
    L_000c: ldloc.0
    L_000d: ret
}
```

等效的 C# 代码为：

```csharp
private static bool <Main>b__1(string x) {
    return (x.Length == 3);
}
```

CLR 使用方法 `<Main>b__1` 实例化一个 `MulticastDelegate` 实例，该实例将作为委托用于从序列中筛选项。在编译时，C# 编译器还为 `(x => x)` 创建了另一个方法 `<Main>b__2`，如下面的 IL 代码所示：

```il
.method private hidebysig static string <Main>b__2(string x) cil managed
{
/* 代码已省略 */
    L_0000: ldarg.0
    L_0001: stloc.0
    L_0002: br.s L_0004
    L_0004: ldloc.0
    L_0005: ret
}
```

或者等效的 C# 代码：

```csharp
private static string <Main>b__2(string x)
{
    return x;
}
```

CLR 使用 `<Main>b__2` 实例化了另一个 `MulticastDelegate` 实例，该实例将作为投影器，用于投影筛选后序列中的项。

*2. 步骤 2*：当 CLR 开始执行代码清单 12-1 中的程序时，它开始执行 `Where` 方法。它将原始序列 numbers 和（在步骤 1 中创建的）`MulticastDelegate` 实例作为输入传递，如下面从代码清单 12-1 中反编译的 `Main` 方法的 IL 代码所示：

```il
.method private hidebysig static void Main(string[] args) cil managed {
    .entrypoint
    .maxstack 4
    .locals init (
        [0] class [mscorlib]System.Collections.Generic.IList'1<string> numbers
/* 代码已省略 */
    L_0000: nop

/* 步骤 1：为 numbers 创建 List<string> 对象 */
    L_0001: newobj instance void
            [mscorlib]System.Collections.Generic.List'1<string>::.ctor()
/* 代码已省略 */
    L_005c: stloc.0

/* 步骤 2：将 numbers 变量加载到求值栈上 */
    L_005d: ldloc.0
    L_005e: ldsfld class
            [mscorlib]System.Func'2<string, bool>  /* 字段类型 */
            Ch12.Program::CS$<>9__CachedAnonymousMethodDelegate4
    L_0063: brtrue.s L_0078
    L_0065: ldnull
    L_0066: ldftn bool Ch12.Program::<Main>b__1(string)

    L_006c: newobj instance void
            [mscorlib]System.Func'2<string, bool>::.ctor(object, native int)

    L_0071: stsfld class
            [mscorlib]System.Func'2<string, bool>
/* 现在它持有 <Main>b__1 */
            Ch12.Program::CS$<>9__CachedAnonymousMethodDelegate4

    L_0076: br.s L_0078
    L_0078: ldsfld class
            [mscorlib]System.Func'2<string, bool>
            Ch12.Program::CS$<>9__CachedAnonymousMethodDelegate4

/* 步骤 3：CLR 将通过传递在 L_005c 处取回的 numbers 以及在 L_0078 处的
 * System.Func'2<string, bool> 委托对象（继承自 MulticastDelegate）
 * 来调用 Where 扩展方法 */
    L_007d: call
/* Where 方法的返回类型 */
        class [mscorlib]System.Collections.Generic.IEnumerable'1<!!0>
        [System.Core]System.Linq.Enumerable::Where<string>(
/* 第一个参数类型，CLR 将为此参数传递值 */
            class [mscorlib]System.Collections.Generic.IEnumerable'1<!!0>,
/* 第二个参数类型，CLR 将为此参数传递值 */
            class [mscorlib]System.Func'2<!!0, bool>
        )
    /* 代码已省略 */
}
```

*3. 步骤 3*：根据 `numbers` 的数据类型，`Where` 方法返回适当的迭代器实例作为输出。代码清单 12-2 演示了 `Where` 方法返回适当迭代器的实现。

**代码清单 12-2.** Where 方法的实现

```csharp
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source, Func<TSource, bool> predicate)
{
    if (source is Iterator<TSource>)
        return ((Iterator<TSource>) source).Where(predicate);
    if (source is TSource[])
        return new WhereArrayIterator<TSource>((TSource[]) source, predicate);
    if (source is List<TSource>)
        return new WhereListIterator<TSource>(
                   (List<TSource>) source, predicate);
    return new WhereEnumerableIterator<TSource>(source, predicate);
}

public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source, Func<TSource, int, bool> predicate)
{
    return WhereIterator<TSource>(source, predicate);
}
```

你可以在 `System.Core.dll` 程序集的 Linq 中找到不同扩展方法所使用的迭代器类的完整列表。图 12-4 展示了用于 `Where` 方法的迭代器。

![images](img/9781430248606_Fig12-04.jpg)

**图 12-4.** System.Core.dll 程序集的 Enumerable 类中使用的迭代器类

例如，CLR 从 `Where` 方法返回 `WhereListIterator<TSource>` 迭代器，该迭代器包含作为源序列的原始列表和作为谓词的 `<Main>b__1`。CLR 将这个 `WhereListIterator<TSource>` 作为输入传递给 `Select` 方法。

#### Select 方法的执行

在执行 `Select` 方法时，CLR 根据输入的 `IEnumerable` 对象和选择器委托来实例化相应的迭代器。对于代码清单 12-1 中的程序，CLR 将返回一个 `WhereSelectListIterator<TSource,TResult>` 实例作为 `Select` 方法的输出。代码清单 12-3 演示了 `Select` 方法返回适当迭代器的实现。

**代码清单 12-3.** Select 方法的实现代码

```csharp
public static IEnumerable<TResult> Select<TSource, TResult>(
    this IEnumerable<TSource> source, Func<TSource, TResult> selector)
{
    if (source is Iterator<TSource>)
        return ((Iterator<TSource>) source).Select<TResult>(selector);
    if (source is TSource[])
        return new WhereSelectArrayIterator<TSource, TResult>(
              (TSource[]) source, null, selector);
    if (source is List<TSource>)
        return new WhereSelectListIterator<TSource, TResult>(
              (List<TSource>) source, null, selector);

    return new WhereSelectEnumerableIterator<TSource, TResult>(source, null, selector);
}

public static IEnumerable<TResult> Select<TSource, TResult>(
    this IEnumerable<TSource> source, Func<TSource, int, TResult> selector)
{
    return SelectIterator<TSource, TResult>(source, selector);
}
```

`Select` 方法返回的迭代器包含原始列表、谓词委托（`<Main>b__1`）以及选择器或投影器委托（`<Main>b__2`）。

*4. 步骤 4*：由于延迟执行，CLR 直到程序调用 `ToList` 方法或使用 `ForEach` 方法时才会处理序列。CLR 将这个 `WhereSelectListIterator<string,string>` 迭代器实例作为输入传递给 `ToList` 方法。在 `ToList` 方法中，CLR 通过将 `WhereSelectListIterator<string,string>` 迭代器作为输入传递给它，来实例化一个 `List<string>` 实例。

*5. 步骤 5*：CLR 遍历枚举器，从输入参数 `collection`（即 `WhereSelectListIterator<string,string>`）中获取项，对其应用筛选条件，并将结果添加到一个动态的 `_items` 数组（`List<TSource>` 类的一个字段）中。该列表对象作为原始列表的结果返回。代码清单 12-4 展示了 `List<TSource>` 构造函数的实现，该实现出现在 `Where` 和 `Select` 方法的新列表实例化过程中。

**代码清单 12-4.** List<TSource> 的构造函数

```csharp
public list(ienumerable<t> collection)
{
/* 将原始列表复制到 is2 中 */
    icollection<t> is2 = collection as icollection<t>;
    if (is2 != null)
    {
        int count = is2.count;

/* 使用原始列表中的项数初始化 _items */
        this._items = new t[count];
        is2.copyto(this._items, 0);
        this._size = count;
    }
    else
    {
        this._size = 0;
        this._items = new t[4];
        using (ienumerator<t> enumerator = collection.getenumerator())
        {
/* 遍历序列中的每一项，并对该项执行过滤函数 Predicate，
 * 如果返回 true，则将该项添加到新列表中 */
            while (enumerator.movenext())
            {
/* 此 Add 方法内部通过 EnsureCapacity 方法确保数组大小，
 * 从而实现动态数组的功能
 *（更多关于 EnsureCapacity 方法的内容请参见第 11 章）*/
            this.add(enumerator.current);
            }
        }
    }
}
```

你已经详细探讨了用于筛选和投影序列数据的 `Where` 和 `Select` 扩展方法。下一节将介绍 Linq 中基于分区的扩展方法，这些方法可用于操作序列。



### 基于分区的拆分方法

本节将探讨基于分区的拆分方法，例如 `Skip`、`SkipWhile`、`Take` 和 `TakeWhile`。

#### Skip

`Skip` 方法用于跳过序列中指定数量的元素，然后返回剩余元素作为输出。由于延迟执行，该方法的直接返回值是一个相关迭代器类型的对象，其中存储了执行跳过操作所需的所有信息。`Skip` 方法会遍历列表，并从列表开头跳过指定数量的项。指定的数量作为该方法的参数提供。`Skip` 扩展方法的签名如下：

`public static IEnumerable<TSource> Skip<TSource>(this IEnumerable<TSource> source, int count)`

代码清单 12-5 中的程序创建了一个 `string` 类型的序列 `numbers`，其中包含 "One"、"Two"、"Three"、"Four" 和 "Five" 作为该序列的项。

***代码清单 12-5.** Skip 方法示例*

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> numbers = new List<string>()
            {
                "One","Two","Three", "Four","Five"
            };

            var result = numbers.Skip(2);
            result.ToList().ForEach(number => Console.WriteLine(number));
        }
    }
}
```

代码清单 12-5 中的程序将产生以下输出：

```
Three
Four
Five
```

**Skip 方法的内部执行过程**

让我们看看 CLR 如何执行代码清单 12-5 中的 `numbers.Skip(2)`。

1.  步骤 1：CLR 从 `Skip` 方法返回 `SkipIterator<TSource>`（该迭代器保存原始列表和用于定义要跳过项数的计数）。

2.  步骤 2：由于延迟执行模式，CLR 在例如遍历用于 `ToList` 方法的序列时（如代码清单 12-5 所示）会执行此 `SkipIterator<TSource>`。在 `SkipIterator<TSource>` 内部，CLR 运行一个循环，直到要跳过的项数变为零。在此迭代过程中，CLR 会移动内部 `Enumerator` 对象的当前位置。当项数变为零时，它会再次循环遍历列表，返回原始序列中剩余的项作为输出，如代码清单 12-6 所示。

***代码清单 12-6.** Skip 方法的实现代码*

```
private static IEnumerable<TSource> SkipIterator<TSource>(
    IEnumerable<TSource> source,
    int count)
{
    using (IEnumerator<TSource> iteratorVariable0 = source.GetEnumerator())
    {
        /* 从列表开头跳过项，只要 count > 0 */
        /* 外层循环 */
        while ((count > 0) && iteratorVariable0.MoveNext())
            count--;
        /* 一旦 count 变为 0，CLR 将返回剩余项作为输出 */
        if (count <= 0)
        {
            /* CLR 将从外层循环离开的位置开始迭代原始列表 */
            /* 内层循环 */
            while (iteratorVariable0.MoveNext())
                yield return iteratorVariable0.Current;
        }
    }
}
```

#### SkipWhile

`SkipWhile` 扩展方法会在指定条件为真时跳过序列中的元素，然后返回剩余元素作为输出。该扩展方法的签名如下：

`public static IEnumerable<TSource> SkipWhile<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> predicate)`

`public static IEnumerable<TSource> SkipWhile<TSource>(this IEnumerable<TSource> source, Func<TSource, int, bool> predicate)`

代码清单 12-7 中给出了 `SkipWhile` 方法的使用示例。

***代码清单 12-7.** SkipWhile 方法示例*

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> numbers = new List<string>()
            {
                "One","Two","Three", "Four","Five"
            };

            var result = numbers.SkipWhile(number => number.Length == 3);
            result.ToList().ForEach(number => Console.WriteLine(number));
        }
    }
}
```

代码清单 12-7 中的程序将产生以下输出：

```
Three
Four
Five
```

**SkipWhile 方法的内部执行过程**

输出显示 `SkipWhile` 方法在输出序列中排除了那些长度为 3 的项。让我们详细分析代码清单 12-7 中的代码，以理解 CLR 执行 `SkipWhile` 方法时发生了什么。

1.  步骤 1：C# 编译器在编译时使用匿名方法 (`number => number.Length == 3`) 构造一个方法 `<Main>b__1`。CLR 将使用 `<Main>b__1` 方法作为 `SkipWhile` 的谓词来实例化一个 `MulticastDelegate` 实例。CLR 使用原始列表和谓词 `<Main>b__1` 实例化一个 `SkipWhileIterator` 迭代器实例。由于延迟执行，`SkipWhileIterator` 只有在 CLR 调用 `ToList` 或使用 `ForEach` 方法进行迭代时才会执行。

2.  步骤 2：CLR 对 `SkipWhile` 方法返回的 `SkipWhileIterator` 执行 `ToList` 方法，而在 `SkipWhileIterator` 内部，CLR 逐个遍历原始列表，并对每个项执行谓词。如果谓词返回 `false`，则 `SkipWhileIterator` 返回该项作为 `SkipWhile` 方法的结果；如果返回 `true`，则继续遍历列表，直到完成。CLR 在运行时使用的 `SkipWhileIterator` 的实现如代码清单 12-8 所示。

***代码清单 12-8.** SkipWhileIterator 的实现代码*

```
private static IEnumerable<TSource> SkipWhileIterator<TSource>(
    IEnumerable<TSource> source,
    Func<TSource, bool> predicate)
{
    bool iteratorVariable0 = false;
    foreach (TSource iteratorVariable1 in source)
    {
        if (!iteratorVariable0 && !predicate(iteratorVariable1))
            iteratorVariable0 = true;

        if (iteratorVariable0)
            yield return iteratorVariable1;
    }
}
```

#### Take

`Take` 方法用于从列表中返回指定数量的元素。代码清单 12-9 展示了 `Take` 方法的一个示例。

***代码清单 12-9.** Take 方法示例*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> series = new List<int>()
           {
               1,2,3,4,5,6,7
           };
            series.Take(4)
                .ToList()
                .ForEach(number =>
                         Console.Write(string.Format("{0}\t",number)));
        }
    }
}
```

该程序将产生以下输出：

```
1       2       3       4
```

它将返回 `TakeIterator`，该迭代器封装了原始列表和用于指定要获取元素数量的计数。当迭代器执行 `ToList` 或 `Foreach` 方法时，该迭代器将立即执行。


#### TakeWhile

`TakeWhile` 方法用于从序列中提取满足指定条件的那些项。清单 12-10 演示了 `TakeWhile` 方法的使用。

**清单 12-10.** TakeWhile 方法示例

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> series = new List<int>()
           {
               1,2,3,4,5,6,7
           };
            Console.WriteLine("When the condition is true");
            series.TakeWhile(number => number < 3)
                .ToList()
                .ForEach(number => Console.Write(string.Format("{0}\t",
                                                                 number)));

            Console.WriteLine("\nOn first false return iteration will stop ");
            series.TakeWhile(number => number > 3)
                .ToList()
                .ForEach(number => Console.Write(string.Format("{0}\t",
                                                                 number)));
        }
    }
}
```

该程序生成以下输出：

```
When the condition is true
1       2
On first false return iteration will stop
```

TakeWhile 方法的内部执行机制

`TakeWhile` 方法会返回一个 `TakeWhileIterator`，其中包含原始列表和谓词，并在对其执行 `ToList` 方法时将该迭代器传递给 `List` 类。`ToList` 会创建一个新的 `List`，并在 `List` 构造函数中循环遍历迭代器（即 `TakeWhileIterator`）。它会根据若干步骤从原始列表中返回项。只要列表中的项满足条件，它就会继续向下遍历列表以取出该项。但是，当谓词第一次返回 false 时，CLR 将停止遍历原始列表以取出项，并返回到目前为止已找到的所有项（即列表中满足条件的那些项，仅此而已）。实现此功能的代码如下：

```
private static IEnumerable<TSource> TakeWhileIterator<TSource>(
    IEnumerable<TSource> source,
    Func<TSource, bool> predicate)
{
    foreach (TSource iteratorVariable0 in source)
    {
        /* While the predicate return false for a item from the original list it will break the
        iteration*/
        if (!predicate(iteratorVariable0))
        {
            break;
        }
        /* Otherwise return that item from the original list */
        yield return iteratorVariable0;
    }
}
```

### 连接方法

本节详细讨论 `Concat` 方法的操作。

#### Concat

`Concat` 扩展方法将两个序列连接成一个序列。该方法与 `Union` 方法不同，因为 `Concat<TSource>` 返回输入序列中的所有原始元素（无论是否重复），而 `Union` 方法只返回序列中的唯一元素。该扩展方法的签名如下：

```
public static IEnumerable<TSource> Concat<TSource>(
    this IEnumerable<TSource> first, IEnumerable<TSource> second)
```

清单 12-11 中的程序演示了 `Concat` 方法。

**清单 12-11.** Concat 方法示例

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> listOne = new List<int>()
            {
                1,2,3,4,5,6
            };

            IList<int> listTwo = new List<int>()
            {
                6,7,8,9,10
            };

            var result = listOne.Concat(listTwo).ToList();
            result.ForEach(x => Console.Write(string.Format("{0}\t",x)));
        }
    }
}
```

清单 12-11 中的程序将生成以下输出：

```
1       2       3       4       5       6       6       7       8       9
10
```

Concat 方法的内部执行机制

CLR 将序列 `listOne` 和 `listTwo` 中的项连接成一个包含所有项的新序列，例如 `{ 1,2,3,4,5,6,6,7,8,9,10 }`，其中包含重复值。图 12-5 演示了 `Concat` 方法在内部的工作方式。

![images](img/9781430248606_Fig12-05.jpg)

**图 12-5.** Concat 扩展方法的工作原理

图 12-5 显示 CLR 将 `listOne` 和 `listTwo` 序列作为输入传递给 `Concat` 方法，并向调用方返回一个 `ConcatIterator<int>` 实例作为输出。由于 `Concat` 方法使用延迟执行模式，`ToList` 方法会遍历序列中的项，而 `ConcatIterator<int>` 则根据连接逻辑连接 `listOne` 和 `listTwo` 序列，以生成最终输出序列。让我们分析 清单 12-11 中的代码，以帮助解释 CLR 执行 `Concat` 方法时发生的情况。

1.    **步骤 1**：CLR 将原始列表 `listOne` 和 `listTwo` 作为输入传递给 `Concat<TSource>` 方法。

2.    **步骤 2**：在 `Concat` 方法中，CLR 实例化 `ConcatIterator<int>` 迭代器，该迭代器保存 `listOne` 和 `listTwo`，并返回给 `Concat` 方法的调用方。`Concat` 方法的实现如下：

```
public static IEnumerable<TSource> Concat<TSource>(
    this IEnumerable<TSource> first,
    IEnumerable<TSource> second)
{
    return ConcatIterator<TSource>(first, second);
}
```

3.    **步骤 3**：`ToList` 方法通过从 `ConcatIterator<int>` 实例返回的 `Enumerator` 对象循环遍历列表（例如 `listOne` 和 `listTwo`），并将 `listOne` 和 `listTwo` 中的每个项插入到一个新列表中，然后返回这个新列表作为 `Concat` 扩展的结果。

### 排序方法

本节将探讨 `ThenBy` 和 `Reverse` 排序方法。


#### ThenBy

`ThenBy` 方法对序列中的元素执行后续的升序排序。由于它遵循 `ThenBy` 中的延迟执行模式，其直接返回值是一个存储了所有相关信息（如原始列表、键选择器等）的相关类型对象。`ThenBy` 扩展方法的签名如下：

```csharp
public static IOrderedEnumerable<TSource> ThenBy<TSource, TKey>(
    this IOrderedEnumerable<TSource> source, Func<TSource, TKey> keySelector)
public static IOrderedEnumerable<TSource> ThenBy<TSource, TKey>(
    this IOrderedEnumerable<TSource> source,
    Func<TSource, TKey> keySelector, IComparer<TKey> comparer)
```

清单 12-12 演示了 `ThenBy` 方法。

**清单 12-12。** ThenBy 扩展方法示例

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<Person> persons = new List<Person>()
            {
                new Person(){ Name="Person F", Address= "Address of F",  
                              Id= 111116},
                new Person(){ Name="Person G", Address= "Address of G",
                              Id= 111117},
                new Person(){ Name="Person C", Address= "Address of C",  
                              Id= 111113},
                new Person(){ Name="Person B", Address= "Address of B",
                              Id= 111112},
                new Person(){ Name="Person D", Address= "Address of D",
                              Id= 111114},
                new Person(){ Name="Person A", Address= "Address of A",
                              Id= 111111},
                new Person(){ Name="Person E", Address= "Address of E",
                              Id= 111115}           
            };

            var result =
                persons.OrderBy(person => person.Id).ThenBy(person => person);

            foreach (Person person in result)
            {
                Console.WriteLine("{0,-15} {1,-20}{2,-20}",
                    person.Name,
                    person.Address,
                    person.Id);
            }
        }
    }

    public class Person
    {
        public string Name
        {
            get;
            set;
        }

        public string Address
        {
            get;
            set;
        }

        public double Id
        {
            get;
            set;
        }
    }
}
```

该程序产生的输出如下：

```text
Person A        Address of A        111111
Person B        Address of B        111112
Person C        Address of C        111113
Person D        Address of D        111114
Person E        Address of E        111115
Person F        Address of F        111116
Person G        Address of G        111117
```

#### ThenBy 方法的内部执行操作

该方法按以下步骤工作。

1. 第 1 步：它将调用 `CreateOrderedEnumerable` 方法，如清单 12-13 所示。

    **清单 12-13。** ThenBy 方法的实现

    ```csharp
    public static IOrderedEnumerable<TSource> ThenBy<TSource, TKey>(
        this IOrderedEnumerable<TSource> source,
        Func<TSource, TKey> keySelector)
    {
        return source.CreateOrderedEnumerable<TKey>(keySelector, null, false);
    }
    ```

2. 第 2 步：`CreateOrderedEnumerable` 方法实例化一个 `OrderedEnumerable` 对象，如清单 12-14 所示。

    **清单 12-14。** CreateOrderedEnumerable 方法的实现

    ```csharp
    IOrderedEnumerable<TElement> IOrderedEnumerable<TElement>.CreateOrderedEnumerable<TKey>(
        Func<TElement, TKey> keySelector,
        IComparer<TKey> comparer,
        bool descending)
    {
        return new OrderedEnumerable<TElement, TKey>(
            this.source,
            keySelector,
            comparer, descending)
        { parent = (OrderedEnumerable<TElement>) this };
    }
    ```

3. 第 3 步：`OrderedEnumerable` 类的实现如清单 12-15 所示。

    **清单 12-15。** OrderedEnumerable 类的实现

    ```csharp
    internal class OrderedEnumerable<TElement, TKey> : OrderedEnumerable<TElement>
    {
       /* 代码已省略 */
        internal OrderedEnumerable(
            IEnumerable<TElement> source,
            Func<TElement, TKey> keySelector,
            IComparer<TKey> comparer, bool descending)    {  /* 代码已省略 */ }

        internal override EnumerableSorter<TElement> GetEnumerableSorter(
            EnumerableSorter<TElement> next)
        {
            EnumerableSorter<TElement> enumerableSorter = new
                EnumerableSorter<TElement, TKey>(
                    this.keySelector,
                    this.comparer,
                    this.descending, next);
            if (this.parent != null)
            {
                enumerableSorter =       
                             this.parent.GetEnumerableSorter(enumerableSorter);
            }
            return enumerableSorter;
        }
    }
    ```


#### 反转

`Reverse` 方法反转序列中元素的顺序。此方法遵循延迟执行模式。与 `OrderBy` 不同，此排序方法在确定顺序时不考虑实际值本身，而是仅以与底层源生成元素的顺序相反的顺序返回元素。`Reverse` 扩展方法的签名为：

`public static IEnumerable<TSource> Reverse<TSource>(this IEnumerable<TSource> source)`

在清单 12-16 提供的示例中，`Reverse` 方法反转了原始序列。

**清单 12-16. Reverse 方法示例**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>() { 1, 2, 3, 4, 5 };
            var reverseNumbers = numbers.Reverse();

            var result = reverseNumbers.ToList();

            result.ForEach(x => Console.Write("{0}\t", x));
            Console.WriteLine();
        }
    }
}
```

清单 12-16 中的程序将产生以下输出：

```text
5       4       3       2       1
```

**Reverse 方法执行的内部操作**

让我们仔细分析清单 12-16 中的代码，以真正理解当 CLR 执行 `Reverse` 方法时发生了什么。

1. 步骤 1：CLR 会将原始序列（此处为 `numbers`）作为输入传递给 `Reverse` 方法，并实例化一个 `ReverseIterator<TSource>` 实例，该实例保存了相关信息，以便由 `ToList` 或 `ForEach` 方法执行。

2. 步骤 2：CLR 会将 `ReverseIterator<TSource>` 实例传递给 `ToList` 方法，该方法将此迭代器传递给 `List` 类，并基于 `ReverseIterator<TSource>` 中实现的迭代逻辑处理操作。最后，此方法产生反转后的序列作为输出，如清单 12-17 所示。

**清单 12-17. ReverseIterator<TSource> 的实现**

```csharp
private static IEnumerable<TSource> ReverseIterator<TSource>(
    IEnumerable<TSource> source)
{
    /* Copy the original list into this Buffer instance. Buffer is a struct
    * which hold input list into a internal array. */
    Buffer<TSource> iteratorVariable0 = new Buffer<TSource>(source);

    /* index will hold the last index of the buffer */
    int index = iteratorVariable0.count - 1;

    while (true)
    {
        if (index < 0)
            yield break;

        /* So the item at the last index from internal array of the Buffer
        * will be return and index will be decremented as long as the
        * while loop continue. */
        yield return iteratorVariable0.items[index];
        index--;
    }
}
```

`Buffer` 结构体的定义如下：

```csharp
.class private sequential ansi sealed beforefieldinit Buffer<TElement>     extends [mscorlib]System.ValueType
{

    .method assembly hidebysig specialname rtspecialname instance void
        .ctor(class
            [mscorlib]System.Collections.Generic.IEnumerable'1<!TElement>
            source) cil managed         { /* Code removed */ }

    .method assembly hidebysig instance !TElement[] ToArray() cil managed
{ /* Code removed  */ }
    .field assembly int32 count

/* items array will hold the data from the sequence*/
    .field assembly !TElement[] items
}
```

### 基于分组和连接的方法

本节将介绍不同的基于分组和连接的方法，例如 `Join`、`GroupJoin` 和 `GroupBy`。

#### Join

`Join` 运算符用于基于连接条件将两个序列合并为一个。图 12-6 演示了 `Join` 操作。

![images](img/9781430248606_Fig12-06.jpg)

**图 12-6. Join 基本操作**

`Join` 操作通过以下步骤进行：

1. 步骤 1：它使用内部序列和内部键选择器构建一个分组表。

2. 步骤 2：它将迭代外部序列并与分组表匹配以确定匹配项，然后将匹配项传递给结果选择器进行处理，并将其存储在 `<>f__AnonymousType0<string,string>` 类型的列表中。`<>f_AnonymousType0<string,string>` 类型是基于传递给结果选择器的匿名类型构造的。

`Join` 运算符的签名如下：

`public static IEnumerable<TResult> Join<TOuter, TInner, TKey, TResult>(`
`    this IEnumerable<TOuter> outer, IEnumerable<TInner> inner,`
`    Func<TOuter, TKey> outerKeySelector, Func<TInner, TKey> innerKeySelector,`
`    Func<TOuter, TInner, TResult> resultSelector)`

`public static IEnumerable<TResult> Join<TOuter, TInner, TKey, TResult>(`
`    this IEnumerable<TOuter> outer, IEnumerable<TInner> inner,`
`    Func<TOuter, TKey> outerKeySelector, Func<TInner, TKey> innerKeySelector,`
`    Func<TOuter, TInner, TResult> resultSelector, IEqualityComparer<TKey> comparer`
`)`

清单 12-18 中给出了 `Join` 操作的示例。

**清单 12-18. Join 操作的实现**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            List<Person> persons;
            List<Address> addresses;

            InitializeData(out persons, out addresses);

            /* persons - Outer Sequence */
            var result = persons.Join(
            /*addresses - Inner Sequence*/
                addresses,
            /* Outer Key Selector */
                person => person,
            /* Inner Key Selector */
                address => address.AddressOf,
            /* Result Selector */
                (person, address) =>
                    new
                    {
                        PersonName = person.PersonName,
                        AddressDetails = address.AddressDetails
                    }
                );

            result.ToList().
                ForEach(personAddress =>
                    Console.WriteLine("{0} \t{1}",
                    personAddress.PersonName, personAddress.AddressDetails));
        }

        private static void InitializeData(
            out List<Person> persons, out List<Address> addresses)
        {
            var personA = new Person
                { PersonID = "PA_01", PersonName = "A" };
            var personB = new Person
                { PersonID = "PB_01", PersonName = "B" };
            var personC = new Person
                { PersonID = "PC_01", PersonName = "C" };

            var addressOne = new Address
                { AddressOf = personA,
                  AddressDetails = "Mystery Street,Jupiter" };
            var addressTwo = new Address
                { AddressOf = personA, AddressDetails = "Dark Street,Mars" };
            var addressThree = new Address
                { AddressOf = personB, AddressDetails = "Sun Street,Jupiter" };
            var addressFour = new Address
                { AddressOf = personC, AddressDetails = "Dry Street,Neptune" };

            persons = new List<Person>
                { personA, personB, personC };
            addresses = new List<Address>
                { addressOne, addressTwo, addressThree, addressFour };
        }
    }

    public class Person
    {
        public string PersonID { get; set; }
        public string PersonName { get; set; }
    }
```

```csharp
public class Address
{
    public Person AddressOf { get; set; }
    public string AddressDetails { get; set; }
}
}
```

清单 12-18 中的程序产生了以下输出：

```
A       Mystery Street,Jupiter
A       Dark Street,Mars
B       Sun Street,Jupiter
C       Dry Street,Neptune
```

## Join 方法的内部执行机制

我们来分析清单 12-18 中的代码，以便深入理解 CLR 执行`Join`时发生的事情。图 12-7 展示了`Join`方法的内部细节。

![图片](img/9781430248606_Fig12-07.jpg)

**图 12-7.** Join 方法的工作原理

下面将详细探讨图 12-7 中展示的每个步骤。

1. **步骤 1：** CLR 将相关数据（如外部序列、内部序列、键选择器和结果选择器）传递给`Join`方法，该方法会选择适当的迭代器，如清单 12-19 所示。

    **清单 12-19.** Join 方法的实现

    ```csharp
    public static IEnumerable<TResult> Join<TOuter, TInner, TKey, TResult>(
        this IEnumerable<TOuter> outer,
        IEnumerable<TInner> inner,
        Func<TOuter, TKey> outerKeySelector,
        Func<TInner, TKey> innerKeySelector,
        Func<TOuter, TInner, TResult> resultSelector,
        IEqualityComparer<TKey> comparer)
    {
        /* JoinIterator will be returned which holds all the necessary information
         * to execute while enumerated either via ToList() or ForEach method*/
        return JoinIterator<TOuter, TInner, TKey, TResult>(
            outer,
            inner,
            outerKeySelector,
            innerKeySelector,
            resultSelector,
            comparer);
    }
    ```

    清单 12-19 显示，`Join`方法向调用方返回封装了相关信息的`JoinIterator`。`Join`方法的调用方不会立即执行`JoinIterator`。

2. **步骤 2：** 由于延迟执行，一旦`Join`方法的调用方调用`ToList`方法，CLR 就会开始执行`JoinIterator`。清单 12-20 展示了`JoinIterator`的实现代码。

    **清单 12-20.** Join 操作的实现

    ```csharp
    private static IEnumerable<TResult> JoinIterator<TOuter, TInner, TKey, TResult>(
        IEnumerable<TOuter> outer,
        IEnumerable<TInner> inner,
        Func<TOuter, TKey> outerKeySelector,
        Func<TInner, TKey> innerKeySelector,
        Func<TOuter, TInner, TResult> resultSelector,
        IEqualityComparer<TKey> comparer)
    {
        Lookup<TKey, TInner> iteratorVariable0 =
            Lookup<TKey, TInner>.CreateForJoin(inner, innerKeySelector, comparer);

        foreach (TOuter iteratorVariable1 in outer)
        {
            Lookup<TKey, TInner>.Grouping grouping =
                iteratorVariable0.GetGrouping(outerKeySelector(iteratorVariable1),
                                              false);

            if (grouping != null)
            {
                for (int i = 0; i < grouping.count; i++)
                    yield return resultSelector(iteratorVariable1,
                                                grouping.elements[i]);
            }
        }
    }
    ```

    清单 12-20 显示，CLR 将使用`CreateForJoin`方法初始化一个`Lookup`类，该类持有一个默认初始化的`Grouping`类型分组数组。CLR 会遍历原始内部序列，并根据内部的`keySelector`将迭代项添加到`Lookup`类的分组数组中。`CreateForJoin`方法的实现如下：

    ```csharp
    internal static Lookup<TKey, TElement> CreateForJoin(
        IEnumerable<TElement> source,
        Func<TElement, TKey> keySelector,
        IEqualityComparer<TKey> comparer)
    {
        /* It will initialize an array of Grouping into the groupings
         * with the default size 7 */
        Lookup<TKey, TElement> lookup = new Lookup<TKey, TElement>(comparer);
        foreach (TElement local in source)
        {
            TKey key = keySelector(local);
            if (key != null)
            {
                /* Add the relevant key into the groupings array */
                lookup.GetGrouping(key, true).Add(local);
            }
        }
        return lookup;
    }
    ```

3. **步骤 3：** CLR 将遍历外部序列，并使用外部键选择器从为内部序列创建的分组表中获取相关项。

4. **步骤 4：** CLR 通过`yield return`执行`resultSelector`以得到结果。

### GroupJoin

`GroupJoin`的工作方式与`Join`运算符相同，但它会产生层次结构输出。`GroupJoin`方法的签名如下：

```csharp
public static IEnumerable<TResult> GroupJoin<TOuter, TInner, TKey, TResult>(
    this IEnumerable<TOuter> outer, IEnumerable<TInner> inner,
    Func<TOuter, TKey> outerKeySelector, Func<TInner, TKey> innerKeySelector,
    Func<TOuter, IEnumerable<TInner>, TResult> resultSelector)
```

```csharp
public static IEnumerable<TResult> GroupJoin<TOuter, TInner, TKey, TResult>(
    this IEnumerable<TOuter> outer, IEnumerable<TInner> inner,
    Func<TOuter, TKey> outerKeySelector, Func<TInner, TKey> innerKeySelector,
    Func<TOuter, IEnumerable<TInner>, TResult> resultSelector, IEqualityComparer<TKey> comparer)
```

下面使用一个修改版的`Join`示例来演示`GroupJoin`运算符的用法，如清单 12-21 所示。

**清单 12-21.** GroupJoin 示例

```csharp
static void Main(string[] args)
{
    List<Person> persons;
    List<Address> addresses;
    InitializeData(out persons, out addresses);

    /* persons - Outer Sequence */
    var result = persons.GroupJoin(
        /*addresses - Inner Sequence*/
        addresses,
        /* Outer Key Selector */
        person => person,
        /* Inner Key Selector */
        address => address.AddressOf,
        /* Result Selector */
        (person, address) =>
            new
            {
                PersonName = person.PersonName,
                AddressDetails =
                address.Select(innerAddress=>innerAddress.AddressDetails)
            }
        );

    var rr = result.ToList();
    foreach (var item in result)
    {
        Console.WriteLine("{0}", item.PersonName);
        item.AddressDetails.ToList().ForEach(
            address => Console.WriteLine(address));
    }
}
```

它将产生以下输出：

```
A
Mystery Street,Jupiter
Dark Street,Mars
B
Sun Street,Jupiter
C
Dry Street,Neptune
```

## GroupBy

`GroupBy` 方法根据指定的键选择器对序列的元素进行分组。该方法有八个重载版本，其中之一为：

```csharp
public static IEnumerable<TResult> GroupBy<TSource, TKey, TElement, TResult>(     this IEnumerable<TSource> source, Func<TSource, TKey> keySelector,
    Func<TSource, TElement> elementSelector, Func<TKey, IEnumerable<TElement>, TResult> resultSelector,
    IEqualityComparer<TKey> comparer)
```

`GroupBy` 方法的一个示例见代码清单 12-22。

**代码清单 12-22.** GroupBy 方法示例

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            List<Person> persons;
            InitializeData(out persons);

            var result = persons.GroupBy(
                person => person.PersonAge,
                person => person.PersonID,
                (Age, Id) =>
                    new
                    {
                        PersonAge = Age,
                        PersonID = Id
                    }
                );

            Console.WriteLine("Age group \t No of person \t Persons are");
            result.ToList().ForEach(item =>
                Console.WriteLine(
                    string.Format("{0,5} \t {1,15} \t {2,-33}",
                        item.PersonAge,
                        item.PersonID.Count(),
                        string.Join(",", item.PersonID))));
        }

        private static void InitializeData(
            out List<Person> persons)
        {
            persons = new List<Person>
            {
                new Person { PersonID = "PA_01", PersonAge = 6 },
                new Person { PersonID = "PB_01", PersonAge = 7 },
                new Person { PersonID = "PC_01", PersonAge = 7 },
                new Person { PersonID = "PD_01", PersonAge = 4 },
                new Person { PersonID = "PE_01", PersonAge = 7 },
                new Person { PersonID = "PF_01", PersonAge = 5 },
                new Person { PersonID = "PG_01", PersonAge = 5 },
                new Person { PersonID = "PH_01", PersonAge = 9 },
                new Person { PersonID = "PI_01", PersonAge = 9 }
            };
        }
    }

    public class Person
    {
        public string PersonID { get; set; }
        public int PersonAge   { get; set; }
    }
}
```

该程序将生成以下输出：

```text
Age group        No of person    Persons are
    6                  1         PA_01
    7                  3         PB_01,PC_01,PE_01
    4                  1         PD_01
    5                  2         PF_01,PG_01
    9                  2         PH_01,PI_01
```

### GroupBy 方法的执行内部操作

我们来分析代码清单 12-22，以了解 CLR 执行 `GroupBy` 方法时的具体过程。图 12-8 展示了 `GroupBy` 方法的详细情况。

![images](img/9781430248606_Fig12-08.jpg)

**图 12-8.** GroupBy 方法的工作细节

图 12-8 中的每一步都将在下面的讨论中详细分析。

1. **步骤 1**：C# 编译器将使用匿名方法 `person => person.PersonAge.Name` 构造方法 `<Main>b__1`，使用 `person => person.PersonID` 构造 `<Main>b__2`，并使用如下所示的匿名方法构造 `<Main>b__3`：

    ```csharp
    (Age, Id) =>
    new
    {
        PersonAge = Age,
        PersonID = Id
    }
    ```

    CLR 将使用 `<Main>b__1`、`<Main>b__2` 和 `<Main>b__3` 方法实例化三个 `MulticastDelegate` 对象，将它们作为 `keySelector`、`elementSelector` 和 `resultSelector` 的输入传递给 `GroupedEnumerable` 类（来自 `GroupBy` 方法）：

    ```csharp
    public static IEnumerable<TResult> GroupBy<TSource, TKey, TElement, TResult>(
        this IEnumerable<TSource> source,
        Func<TSource, TKey> keySelector,
        Func<TSource, TElement> elementSelector,
        Func<TKey, IEnumerable<TElement>, TResult> resultSelector)
    {
        return new GroupedEnumerable<TSource, TKey, TElement, TResult>(
            source,
            keySelector,
            elementSelector,
            resultSelector, null);
    }
    ```

2. **步骤 2**：当 CLR 在构造函数中实例化 `GroupedEnumerable` 类时，它会初始化相关的数据结构，如 source（原始序列）、`keySelector`、`elementSelector` 和 `resultSelector`，并将构造函数输入中的 `keySelector`、`elementSelector` 和 `resultSelector` 保存下来。

3. **步骤 3**：由于 `GroupBy` 方法遵循延迟执行模式，CLR 会调用 `ToList` 方法，该方法通过调用步骤 1 中实例化的 `GroupedEnumerable` 类的 `GetEnumerator` 来使用枚举器初始化一个新列表。`GetEnumerator` 方法的实现如下：

    ```csharp
    public IEnumerator<TResult> GetEnumerator()
    {
    /* source - refers the Original sequence */
    * keySelector - refers The Key selector
    * elementSelector - refers The Element selector
    * comparer - refers The comparer
    * ApplyResultSelector - apply the result selector to extract the result */
        return Lookup<TKey, TElement>.Create<TSource>(
            this.source,                     
            this.keySelector,             
            this.elementSelector,      
            this.comparer).               
    /* Apply the result selector to extract the result */
            ApplyResultSelector<TResult>(this.resultSelector).GetEnumerator();
    }
    ```

    `GetEnumerator` 方法表明，`Lookup` 类将在执行 `Create` 和 `ApplyResultSelector` 之后保存分组结果。

4. **步骤 4**：在内部，`Lookup` 类的 `Create` 方法会实例化一个 `Lookup` 类的实例，该实例会初始化一个类型为 `Grouping` 的数据结构 `groupings`（一个默认大小为 7 的数组），如下面的 `Lookup` 类构造函数的部分代码所示：

    ```csharp
    private Lookup(IEqualityComparer<TKey> comparer)
    {
    /* Code removed */
       this.groupings = new Grouping<TKey, TElement>[7];
    }
    ```

    这个 `groupings` 数组最初会包含指定类型的默认值。然后 CLR 遍历原始列表。根据 `KeySelector` 和 `ElementSelector`，它从原始列表中提取数据，并将这些迭代项添加到 `groupings` 数组中：

    ```csharp
    foreach (TSource local in source)
    {
        lookup.GetGrouping(keySelector(local), true).Add(elementSelector(local));
    }
    ```

    在 `Create` 方法返回时，CLR 将返回保存了原始序列的 `Lookup` 表的 `Lookup` 类实例。`Lookup` 类中 `Create` 方法的代码实现为：

    ```csharp
    internal static Lookup<TKey, TElement> Create<TSource>(     IEnumerable<TSource> source,
        Func<TSource, TKey> keySelector,
        Func<TSource, TElement> elementSelector,
        IEqualityComparer<TKey> comparer)
    {
        Lookup<TKey, TElement> lookup = new Lookup<TKey, TElement>(comparer);
        foreach (TSource local in source)
        {
            lookup.GetGrouping(keySelector(local),
                               true).Add(elementSelector(local));
        }
        return lookup;
    }
    ```

## 基于集合的方法

本节将探讨不同的基于集合的方法，如 `Distinct`、`Except`、`Union` 和 `Intersect`。

## 去重

`Distinct` 方法返回序列中的非重复元素。该扩展方法的签名如下：

```
public static IEnumerable<TSource> Distinct<TSource>(this IEnumerable<TSource> source)
public static IEnumerable<TSource> Distinct<TSource>(this IEnumerable<TSource> source, IEqualityComparer<TSource> comparer)
```

这些扩展方法使用默认相等比较器来比较值。第一个方法返回序列中的非重复元素，第二个方法使用指定的 `IEqualityComparer<T>` 来比较值，从而返回序列中的非重复元素。

`Distinct` 扩展方法从列表中返回相同的项，例如 代码清单 12-23 中的程序从序列 `{1,1,1,2,2,2,3,3,3}` 中确定非重复项。

代码清单 12-23. Distinct 方法示例

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>()
            {
                1,1,1,2,2,2,3,3,3
            };

            var distinctedNumbers = numbers.Distinct().ToList();
            distinctedNumbers.ForEach(x => Console.Write(string.Format("{0}\t", x)));
        }
    }
}
```

该程序将产生以下输出：

```
1       2       3
```

### Distinct 方法的执行内部操作

让我们分析代码清单 12-23，以帮助理解 CLR 执行 `Distinct` 方法时发生的细节。图 12-9 演示了 Linq 中 `Distinct` 方法的详细过程。

![images](img/9781430248606_Fig12-09.jpg)

图 12-9. Distinct 方法的工作细节

下面的讨论将进一步详细探讨图 12-9 中的每一步。

1.  步骤 1：CLR 会将原始列表作为输入传递给 `Distinct` 方法，随后该方法通过封装原始列表来实例化一个 `DistinctIterator` 实例。
2.  步骤 2：从 `ToList` 方法开始，CLR 将步骤 1 中实例化的 `DistinctIterator` 实例作为输入传递给 `List` 类。在 `List` 类内部，它会实例化一个 `Set<TSource>` 实例，该实例用于临时存储序列，并通过 `DistinctIterator` 进行迭代，如代码清单 12-24 所示。

代码清单 12-24. Distinct 方法的实现代码

```
private static IEnumerable<TSource> DistinctIterator<TSource>(
    IEnumerable<TSource> source, IEqualityComparer<TSource> comparer)
{
    Set<TSource> iteratorVariable0 = new Set<TSource>(comparer);
    foreach (TSource iteratorVariable1 in source)
    {
        if (iteratorVariable0.Add(iteratorVariable1))
        {
            /* Only execute this line when able to add item in the Set */
            yield return iteratorVariable1;
        }
    }
}
```

当 CLR 遍历原始列表时，它会将遍历到的项添加到之前创建的 `Set<TSource>` 实例中。在内部，`Set<TSource>` 类使用 `Add` 和 `Find` 方法，仅当 `slots` 数组中不存在重复项时，才将给定序列中的项添加到内部数组槽中。

`slots` 是一个 `Slot` 类型的数组，该类型定义在 `System.Core.dll` 程序集的 `System.Linq` 命名空间中。以下代码通过 `ildasm.exe` 提取：

```
.class sequential ansi sealed nested assembly beforefieldinit
    Slot<TElement>
    extends [mscorlib]System.ValueType
{
    .field assembly int32 hashCode
    .field assembly int32 next
    /* This field will hold the value */
    .field assembly !TElement value
}
```

当 `Set` 中存在重复项时，`Add` 方法不会将该项添加到 `slots` 中，并会继续执行，直到 CLR 完成列表迭代，最终生成一个包含非重复项的列表。


#### Except

`Except` 扩展方法用于从一个列表项中移除另一个列表中的项。它生成两个序列的差集。例如，如果有一个列表项 `{1,2,3,4,5,6,7}` 和另一个列表 `{1,2,3}`，那么这两个列表的 `Except` 运算结果将是 `{4,5,6,7}`。

该扩展方法的签名如下：

```csharp
public static IEnumerable<TSource> Except<TSource>(
    this IEnumerable<TSource> first, IEnumerable<TSource> second)
public static IEnumerable<TSource> Except<TSource>(
    this IEnumerable<TSource> first, IEnumerable<TSource> second, IEqualityComparer<TSource> comparer)
```

这两个扩展方法将使用默认相等比较器来比较值。第一个版本生成两个序列的差集，第二个版本通过使用指定的 `IEqualityComparer<T>` 来比较值，从而生成两个序列的差集。

清单 12-25 中的程序演示了 `Except` 方法的使用。

***清单 12-25.** Except 方法示例*

```csharp
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> firstNumbers = new List<int>()
            {
                1,2,3,4,5,6,7
            };
            IList<int> secondNumbers = new List<int>()
            {
                1,2,3
            };

            var result = firstNumbers.Except(secondNumbers).ToList();
            result.ForEach(x => Console.Write(string.Format("{0}\t",x)));
        }
    }
}
```

清单 12-25 中的程序将产生以下输出：

```text
4       5       6       7
```

**Except 方法的内部执行机制**

让我们分析清单 12-25 来帮助理解 `Except` 方法执行时的内部情况。图 12-10 演示了 `Except` 方法的内部细节。

![images](img/9781430248606_Fig12-10.jpg)

***图 12-10.** Except 方法的工作细节*

图 12-10 中的每一步都将在下面的讨论中详细解释。

*1. 第 1 步*：CLR 将原始列表传递给 `Except` 方法，该方法内部会通过将原始列表封装在迭代器中来实例化 `ExceptIterator<TSource>`。由于延迟执行，这个迭代器在调用作用于迭代器对象上的 `ToList` 方法或 `ForEach` 方法之前不会执行。

*2. 第 2 步*：当 CLR 执行 `ToList` 方法时，它通过将第 1 步中创建的 `ExceptIterator` 实例作为输入来调用 `List` 类。`List` 类在遍历列表时调用 `ExceptIterator` 方法。

`ExceptIterator` 方法会创建一个新的 `Set<TSource>` 实例，并将第二个列表中的所有项添加到其中，如清单 12-26 所示。

***清单 12-26.** ExceptIterator 的实现代码*

```csharp
private static IEnumerable<TSource> ExceptIterator<TSource>(
    IEnumerable<TSource> first,
    IEnumerable<TSource> second,
    IEqualityComparer<TSource> comparer)
{
    Set<TSource> iteratorVariable0 = new Set<TSource>(comparer);
    foreach (TSource local in second)
        iteratorVariable0.Add(local);
    foreach (TSource iteratorVariable1 in first)
    {
        if (!iteratorVariable0.Add(iteratorVariable1))
            continue;
        yield return iteratorVariable1;
    }
}
```

在第二个循环中，CLR 遍历第一个列表并尝试将迭代的项添加到集合中。如果第二个列表的项在集合中不存在（`!iteratorVariable0.Add(iteratorVariable1)`），则返回该项并继续，直到第一个列表遍历完毕。

#### Union

`Union` 方法（表示为 `∪`）生成两个序列的并集。`Union` 方法会从输出序列中排除重复项。例如，如果有两个集合 `A = {1,2,3,4,5,6,7}` 和 `B = {5,6,7,8,9}`，它们的并集是 `A ∪ B = {1,2,3,4,5,6,7,8,9}`，如图 12-11 所示。

![images](img/9781430248606_Fig12-11.jpg)

***图 12-11.** Union 操作*

`Union` 方法的签名如下：

```csharp
public static IEnumerable<TSource> Union<TSource>(
    this IEnumerable<TSource> first, IEnumerable<TSource> second)
public static IEnumerable<TSource> Union<TSource>(
    this IEnumerable<TSource> first, IEnumerable<TSource> second, IEqualityComparer<TSource> comparer)
```

清单 12.27 中的程序演示了 `Union` 操作的使用方法。

***清单 12-27.** 使用 Union 方法进行 Union 操作的示例*

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> firstList = new List<int>()
            {
                1,2,3,4
            };

            IList<int> secondList = new List<int>()
            {
               7,9,3,4,5,6,7
            };

            var result = firstList.Union(secondList);
            result.ToList().ForEach(x =>
                            Console.Write(string.Format("{0}\t",x)));
        }
    }
}
```

清单 12-27 中的程序将产生以下输出：

```text
1       2       3       4       7       9       5       6
```

**Union 方法的内部执行机制**

为了执行 `Union` 方法，CLR 将遵循以下步骤：

*1. 第 1 步*：`Union` 方法返回 `UnionIterator<TSource>`，其中包含 `firstList` 和 `secondList`，`IEqualityComparer` 为 null，因为清单 12-27 中的程序没有使用比较器来比较项。

*2. 第 2 步*：由于延迟执行，`UnionIterator<TSource>` 将在 CLR 开始执行 `ToList` 方法时执行。在 `UnionIterator<TSource>` 内部，会实例化一个 `Set<TSource>` 类的新实例，该实例用于查找两个列表中的不同项，如清单 12-28 所示。

***清单 12-28.** UnionIterator 的实现代码*

```csharp
private static IEnumerable<TSource> UnionIterator<TSource>(
    IEnumerable<TSource> first,
    IEnumerable<TSource> second,
    IEqualityComparer<TSource> comparer)
{
    Set<TSource> iteratorVariable0 = new Set<TSource>(comparer);

    foreach (TSource iteratorVariable1 in first)
    {
        /* 如果 CLR 能够将第一个列表中迭代的项添加到 Set 中，
         * 则生成该迭代项并继续循环。
         * 这确保只返回第一个列表中唯一的项。*/
        if (iteratorVariable0.Add(iteratorVariable1))
            yield return iteratorVariable1;
    }
    foreach (TSource iteratorVariable2 in second)
    {
        /* 如果 CLR 无法将第二个列表中迭代的项添加到 Set 中
         * （以确保第一个列表和第二个列表之间没有重复），
         * 它将循环继续，直到能够将第二个列表中的迭代项添加到 Set 中。
         * 如果成功，则返回该项，并继续迭代直到第二个列表遍历完毕。*/
        if (!iteratorVariable0.Add(iteratorVariable2))
            continue;
        yield return iteratorVariable2;
    }
}
```


#### Intersect

`Intersect` 扩展方法生成两个序列的交集。例如，如果列表 `A` 包含项 `{1,2,3,4,5}`，列表 `B` 包含 `{4,5}`，那么这两个列表 `A` 和 `B` 的交集就是 `{4,5}`，如图 12-12 所示。

![images](img/9781430248606_Fig12-12.jpg)

***图 12-12.** Intersect 操作*

该扩展方法的签名如下：

```csharp
public static IEnumerable<TSource> Intersect<TSource>(
    this IEnumerable<TSource> first, IEnumerable<TSource> second)
public static IEnumerable<TSource> Intersect<TSource>(
    this IEnumerable<TSource> first, IEnumerable<TSource> second, IEqualityComparer<TSource> comparer)
```

该扩展方法使用默认相等比较器比较值，生成两个序列的交集；也可以使用指定的 `IEqualityComparer<T>` 来比较值，从而生成两个序列的交集。

清单 12-29 中的程序创建了两个列表：`listA` 包含 `1,2,3,4,5`，`listB` 包含 `4,5`。它演示了这两个列表之间的交集操作。

***清单 12-29.** Intersect 方法示例*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> listA = new List<int>() { 1, 2, 3, 4, 5 };
            IList<int> listB = new List<int>() { 4, 5 };

            var intersectResult = listA.Intersect(listB);

            intersectResult.ToList().ForEach(x => Console.Write("{0}\t", x));
        }
    }
}
```

该程序的输出为：

`4       5`

Intersect 方法执行的内部操作

在执行 `Intersect` 方法时，CLR 遵循以下步骤：

*1.    步骤 1*：CLR 使用原始列表初始化 `IntersectIterator<TSource>`，并将 `IntersectIterator<TSource>` 的实例返回给调用方。由于延迟执行，此迭代器在调用 `ToList` 方法之前不会执行。

*2.    步骤 2*：在执行 `IntersectIterator<TSource>` 时，CLR 实例化一个 `Set<TSource>` 实例，用于保存第二个列表，如 清单 12-30 中 `IntersectIterator` 的实现所示。

***清单 12-30.** IntersectIterator 方法的实现代码*

```csharp
private static IEnumerable<TSource> IntersectIterator<TSource>(
    IEnumerable<TSource> first,
    IEnumerable<TSource> second,
    IEqualityComparer<TSource> comparer)
{
    Set<TSource> iteratorVariable0 = new Set<TSource>(comparer);

**/* CLR 会将第二个列表中的所有项添加到该 Set 中。*/**
    foreach (TSource local in second)
        iteratorVariable0.Add(local);

**/* 遍历第一个列表 */**
    foreach (TSource iteratorVariable1 in first)
    {
**/* 如果 CLR 能够根据第一个列表中迭代到的项将其移除，
* 即第二个列表中存在相同的项，则返回该项；否则继续操作。*/**
        if (!iteratorVariable0.Remove(iteratorVariable1))
            continue;

        yield return iteratorVariable1;
    }
}
```

如前所述，CLR 随后会遍历第一个列表，并尝试从保存第二个列表项的 `Set<TSource>` 中移除第一个列表的每一项。如果能成功移除，则返回第一个列表中的该项；否则继续遍历第一个列表，直到遍历完成为止。

### 基于聚合的方法

本节将详细探讨不同的基于聚合的方法，如 `Sum`、`LongCount`、`Max`、`Min`、`Count`、`Average` 和 `Aggregate`。

#### Sum

要对列表中的项执行求和操作，可以使用 `Sum` 方法。`Sum` 方法有 20 个重载，其中 10 个是实例方法，其余是静态方法。`Sum` 方法的签名如下：

```csharp
public static int Sum( this IEnumerable<int> source)
public static int Sum<TSource>(this IEnumerable<TSource> source, Func<TSource, int> selector)
```

清单 12-31 给出了 `Sum` 扩展方法的一个示例。

***清单 12-31.** Sum 方法示例*

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>()
            {
                1,2,3,4,5,6,7,8,9,10
            };

            Console.WriteLine("Sum of the numbers :{0}", numbers.Sum());

            Console.WriteLine("Sum of the original numbers x 2 :{0}",
                numbers.Sum(x => x * 2));
        }
    }
}
```

该程序产生以下输出：

```
Sum of the numbers :55
Sum of the original numbers x 2 :110
```

Sum 方法执行的内部操作

为了执行 清单 12-31 中使用的第一个 `Sum` 扩展方法重载，CLR 遵循以下步骤：

*1.    步骤 1*：CLR 将原始列表作为输入传递给 `Sum` 扩展方法。

*2.    步骤 2*：`Sum` 方法循环遍历列表，对每个项执行求和操作，并生成结果，如以下实现代码所示：

```csharp
public static int Sum(this IEnumerable<int> source)
{
    int num = 0;
    foreach (int num2 in source)
        num += num2;
    return num;
}
```

让我们分析 清单 12-31，以帮助理解 CLR 执行第二个 `Sum` 扩展方法重载时发生的情况。图 12-13 演示了 `Sum` 方法的细节。

![images](img/9781430248606_Fig12-13.jpg)

***图 12-13.** Sum 方法的工作原理*

图 12-13 中的每个步骤将在下面的讨论中详细探讨。

*1.    步骤 1*：C# 编译器为匿名方法块 `(x => x * 2)` 构造方法 `<Main>b__1`，如以下 IL 代码所示：

```il
.method private hidebysig static int32 <Main>b__1(int32 x) cil managed
{
**/* 代码已省略 */**
    L_0000: ldarg.0
    L_0001: ldc.i4.2
**/* 将计算栈位置 0 处的参数乘以 2 */**
    L_0002: mul
    L_0003: stloc.0
    L_0004: br.s L_0006
    L_0006: ldloc.0
    L_0007: ret
}
```

CLR 使用方法 `<Main>b__1` 创建一个 `MulticastDelegate` 实例，如下所示 IL 代码（使用 .NET Reflector 工具从 清单 12-31 程序的 `Main` 方法反编译得到）：

```il
L_007f: ldftn
        int32
        Ch12.Program::<Main>b__1(int32)
L_0085: newobj instance
        void
        [mscorlib]System.Func'2<int32, int32>::.ctor(object, native int)
```

![images](img/square.jpg) **注意：** `System.Func<TSource,TResult>` 派生自 `MulticastDelegate`。

*2.    步骤 2*：CLR 将原始列表以及步骤 1 中创建的 `MulticastDelegate` 实例作为输入传递给 `Sum` 方法。`Sum` 方法以原始列表和 `MulticastDelegate` 实例为输入调用 `Select` 方法。CLR 从 `Select` 方法实例化相关的迭代器（例如 `WhereSelectListIterator<TSource, TResult>`），并将其返回给 `Sum` 方法（例如 `WhereSelectListIterator<TSource, TResult>`）。然后 CLR 调用重载的 `Sum` 方法。该重载 `Sum` 方法的实现类似于：

```csharp
public static float Sum(
    this IEnumerable<float> source)
{
    double num = 0.0;
    foreach (float num2 in source)
        num += num2;
    return (float) num;
}
```


3. 步骤 3：CLR 从传递给 `Sum` 方法的 `IEnumerable` 对象获取迭代器，例如 `WhereSelectListIterator` 的实例，如下面的反编译 `Sum` 方法代码所示：

```
.method public hidebysig static int32 Sum(
    class [mscorlib]System.Collections.Generic.IEnumerable'1<int32> source)
    cil managed
{
/* 代码已省略 */
/* 加载参数，即从调用方求值栈传递过来的 IEnumerable */
    L_0010: ldarg.0

    L_0011: callvirt instance
/* GetEnumerator 方法的返回类型 */
            class [mscorlib]System.Collections.Generic.IEnumerator'1<!0>
            [mscorlib]System.Collections.Generic.IEnumerable'1<int32>::
            GetEnumerator()
/* 代码已省略 */
}
```

4. 步骤 4：使用这个 `Enumerator`，CLR 遍历原始列表中的项。当 CLR 执行迭代器时，它通过调用相关枚举器的 `MoveNext` 方法遍历每一项，并执行作为输入传递给它的相关选择器方法。以下匿名方法用于在从原始列表中检索项之后、累加到总和之前修改该项：

`( x => x * 2 )` `/* 编译为 <Main>b__1，在 MoveNext 方法中用作选择器 */`

`WhereSelectListIterator<TSource, TResult>` 类的 `MoveNext` 方法的实现如下：

```
public override bool MoveNext()
{
    while (this.enumerator.MoveNext())
    {
        TSource current = this.enumerator.Current;
        if ((this.predicate == null) || this.predicate(current))
        {
            /* selector(current) 实际将执行为
             * <Main>b__1(current) */
            base.current = this.selector(current);
            return true;
        }
    }
    return false;
}
```

从中你会发现，`this.selector(current)` 语句对原始列表中的当前项执行选择器，并继续执行，除非它已经完成了对原始列表的迭代。

#### LongCount

`LongCount` 方法可用于返回一个 `Int64`，表示序列中的元素个数。此扩展方法的签名如下：

```
public static long LongCount<TSource>(this IEnumerable<TSource> source)
public static long LongCount<TSource>(this IEnumerable<TSource> source,
                                      Func<TSource, bool> predicate)
```

此扩展方法将返回一个 `Int64`，表示序列中的元素总数，并且将返回一个 `Int64`，表示序列中满足条件的元素个数。

清单 12-32 展示了 `LongCount` 方法的示例。

清单 12-32. LongCount 方法示例

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> firstList = new List<int>()
            {
                1,2,3,4
            };

            Console.WriteLine(firstList.LongCount());
        }
    }
}
```

该程序将产生以下输出：

`4`

LongCount 方法执行的内部操作

第一个 `LongCount` 方法的实现表明，CLR 将遍历原始列表并对每一项进行计数，将结果存储在 `num` 变量中：

```
public static long LongCount<TSource>(this IEnumerable<TSource> source) {
    long num = 0L;
    using (IEnumerator<TSource> enumerator = source.GetEnumerator())
    {
        while (enumerator.MoveNext())
        {
            num += 1L;
        }
    }
    return num;
}
```

第二个 `LongCount` 扩展方法的实现表明，CLR 遍历原始列表并根据提供的谓词（将返回满足条件的项）从列表中选择项，然后进行计数并存储在 `num` 变量中：

```
public static long LongCount<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> predicate) {
    long num = 0L;
    foreach (TSource local in source)
    {
        if (predicate(local))
            num += 1L;
    }
    return num;
}
```

#### Max

`Max` 扩展方法用于确定列表中的最大值。`Max` 方法的签名有 22 个重载方法，其中两个为：

```
public static int Max(this IEnumerable<int> source)
public static decimal Max<TSource>(this IEnumerable<TSource> source,
                                   Func<TSource, decimal> selector)
```

清单 12-33 展示了 `Max` 方法的示例。

清单 12-33. Max 方法示例

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>()
            {
                1,2,3,4,5,6,7,8,9,10
            };

            Console.WriteLine("Max of the numbers :{0}", numbers.Max());
            Console.WriteLine("Max of the original numbers x2 :{0}",
                numbers.Max(x => x * 2));
        }
    }
}
```

该程序产生以下输出：

```
Max of the numbers :10
Max of the original numbers x2 :20
```

Max 方法执行的内部操作

CLR 执行 `Max` 操作时遵循以下步骤：

1. 步骤 1：CLR 将原始列表作为输入传递给 `Max` 方法。

2. 步骤 2：`Max` 方法循环遍历列表并执行 `Max` 操作，如下面的 `Max` 实现所示：

```
public static int Max(
    this IEnumerable<int> source)
{
    int num = 0;
    bool flag = false;
    foreach (int num2 in source)
    {
        if (flag)
        {
            if (num2 > num)
                num = num2;
        }
        else
        {
            num = num2;
            flag = true;
        }
    }
    return num;
}
```

第二个重载的 `Max` 扩展方法的工作方式如图 12-14 所示。

![images](img/9781430248606_Fig12-14.jpg)

图 12-14. Max 方法的工作原理

CLR 在执行 `Max` 方法时遵循以下步骤：

1. 步骤 1：C# 编译器使用匿名方法（`x => x * 2`）构造一个 `<Main>b__1` 方法。CLR 将此 `<Main>b__1` 方法传递给 `MulticastDelegate` 类以实例化一个实例，并调用列表的 `Select` 方法，该方法以原始列表和 `MulticastDelegate` 的实例作为输入，并返回相关的迭代器实例（例如 `WhereSelectListIterator<TSource,TResult>`）作为输出。

2. 步骤 2：然后 CLR 调用重载的 `Max` 方法，该方法仅接受步骤 1 返回的迭代器。在此重载的 `Max` 方法中，强制使用 `ForEach` 方法遍历列表并根据 `Selector` 条件执行 `Max` 操作。



## Min

`Min` 扩展方法用于确定列表中的最小值。扩展方法 `Min`（共 22 个重载方法）的两个签名为：

```csharp
public static int Min(this IEnumerable<int> source)
public static int Min<TSource>(this IEnumerable<TSource> source, Func<TSource, int> selector)
```

清单 12-34 中的程序演示了 `Min` 扩展方法的使用。

### 清单 12-34. Min 方法示例

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>()
            {
                1,2,3,4,5,6,7,8,9,10
            };

            Console.WriteLine("Min of the numbers :{0}", numbers.Min());

            Console.WriteLine("Min of the original numbers x2 :{0}",
                numbers.Min(x => x * 2));
        }
    }
}
```

该程序将产生以下输出：

```
Min of the numbers :1
Min of the original numbers x2 :2
```

### Min 方法的内部执行机制

当 CLR 遇到第一个版本的 `Min` 扩展方法（如清单 12-34 所示）时，它会按照以下步骤执行操作。CLR 将原始列表作为输入传递给 `Min` 扩展方法。然后 `Min` 方法遍历列表并执行最小值计算操作。

第二个版本的 `Min` 扩展方法如图图 12-15 所示。

![images](img/9781430248606_Fig12-15.jpg)

### 图 12-15. Min 方法的工作细节

CLR 遵循以下步骤：

1. 步骤 1：C# 编译器使用匿名方法（`x => x * 2`）构造一个 `<Main>b__1` 方法，并将该 `<Main>b__1` 方法传递给 `MulticastDelegate` 类以实例化一个对象。然后它会调用 `Select` 方法，将原始列表和 `MulticastDelegate` 实例作为输入传入，该方法返回相关的迭代器实例（例如 `WhereSelectListIterator<TSource,TResult>`）作为列表的输出。

2. 步骤 2：CLR 将调用重载的 `Min` 方法，该方法仅接受步骤 1 中返回的迭代器。在这个重载的 `Min` 方法中，一个 `ForEach` 方法强制它使用提供的 `Selector` 迭代列表并执行 `Min` 操作。

## Count

`Count` 方法返回序列中的元素个数。该方法的签名如下：

```csharp
public static int Count<TSource>(this IEnumerable<TSource> source)
public static int Count<TSource>(this IEnumerable<TSource> source,
                                 Func<TSource, bool> predicate)
```

第一个版本返回序列中的元素个数。第二个版本返回指定序列中满足条件的元素个数。

`Count` 方法用于确定列表中的项数。例如，清单 12-35 中的程序确定了 `listOne` 中的项数，还确定了 `listOne` 中字符数超过三个的项数。

### 清单 12-35. Count 方法示例

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> listOne = new List<string>()
            {
                "One","Two","Three"
            };

            var result = listOne.Count();

            var fourOrMoreCharacters = listOne.Count(item => item.Length > 3);
            Console.WriteLine("{0}\n{1}", result, fourOrMoreCharacters);
        }
    }
}
```

清单 12-35 中的程序将产生以下输出：

```
3
1
```

### Count 方法的内部执行机制

让我们分析清单 12-35 中的代码，以帮助我们理解使用 `Count` 方法时发生了什么。

当 CLR 遇到第一个重载的 `Count` 方法实例时，它会尝试获取给定列表的枚举器，并遍历其中的项（使用列表的迭代器），直到枚举器的 `MoveNext` 方法返回 false。

清单 12-36 中所示的 `Count` 方法实现，在使用 `Count` 方法时，返回迭代次数作为列表的输出。

### 清单 12-36. Count 方法示例

```csharp
public static int Count<TSource>(this IEnumerable<TSource> source)
{
    int num = 0;
    using (IEnumerator<TSource> enumerator = source.GetEnumerator())
    {
        while (enumerator.MoveNext())
        {
            /* num will be increased as per the iteration of the while*/
            num++;
        }
    }
    return num;
}
```

图 12-16 演示了第二个版本的 `Count` 方法。

![images](img/9781430248606_Fig12-16.jpg)

### 图 12-16. Count 方法的工作细节

第二个版本的 `Count` 方法将接收原始列表和一个谓词，用于过滤列表中的项，并根据过滤后的项进行计数。该谓词将在编译时根据提供的匿名方法（`item => item.Length > 3`）创建。CLR 遍历列表中的项，并对每个项执行该谓词。如果在迭代中谓词满足项的条件，则增加项计数。

最后，它返回满足条件的项总数作为项计数。`Count` 方法的实现如下：

```csharp
public static int Count<TSource>(this IEnumerable<TSource> source,
    Func<TSource, bool> predicate)
{
    foreach (TSource local in source)
        if (predicate(local))
            num++;
    return num;
}
```



#### 平均值

`Average`方法计算数值序列的平均值。该扩展方法共有 11 个重载，其中两个签名如下：

`public static double Average(this IEnumerable<int> source)`
`public static decimal Average<TSource>(`
`    this IEnumerable<TSource> source, Func<TSource, decimal> selector)`

清单 12-37 给出了一个`Average`方法的示例。

***清单 12-37. Average 方法示例***

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>()
            {
                1,2,3,4,5,6,7,8,9,10
            };
            Console.WriteLine("Average of the numbers :{0}",
                numbers.Average());

            Console.WriteLine("Average of the original numbers x2 :{0}",
                numbers.Average((x => x * 2)));
        }
    }
}
```

该程序生成以下输出：

```
Average of the numbers :5.5
Average of the original numbers :11
```

**`Average` 方法的内部执行操作**

清单 12-37 展示了 CLR 将列表 `numbers` 作为输入传递给 `Average` 方法。该方法通过遍历处理原始列表，计算 `numbers` 中各项的平均值，并返回各项的平均值作为输出。CLR 按照以下步骤执行第一个版本的 `Average` 方法：

1. **步骤 1：** CLR 将原始列表（例如清单 12-37 中的 `numbers`）作为输入传递给 `Average` 方法。

2. **步骤 2：** `Average` 方法遍历列表并计算平均值。清单 12-38 展示了 `Average` 方法的实现。

***清单 12-38. Average 方法的内部操作***

```csharp
public static double Average(this IEnumerable<int> source)
{
    long num = 0L;
    long num2 = 0L;
    foreach (int num3 in source)
    {
        num += num3;
        num2 += 1L;
    }

    /* total of the numbers / to no of items in list */
    return (((double) num) / ((double) num2));
}
```

第二个版本的 `Average` 扩展方法按照图 12-17 中概述的步骤执行操作。

![images](img/9781430248606_Fig12-17.jpg)

***图 12-17. Average 扩展方法的工作细节***

图 12-17 展示了 CLR 将列表 `numbers` 以及 `MulticastDelegate` 类的实例传递给 `Average` 方法，该实例在编译时使用匿名方法 `(x => x * 2)` 实例化。CLR 会将该 `MulticastDelegate` 实例传递给 `Select` 方法，从中实例化适当的迭代器。对于清单 12-37 中的程序，将实例化 `WhereSelectListIterator<int,int>` 迭代器，它会在内部保存原始列表和选择器。CLR 将遍历列表并根据选择器中提供的筛选条件计算平均值。

我们来分析清单 12-37，以理解 CLR 执行第二个版本的 `Average` 方法时发生了什么。

1. **步骤 1：** CLR 将原始列表以及通过 `<Main>b__1` 方法（由 C# 编译器在编译时使用匿名方法 `(x => x * 2)` 生成）创建的 `MulticastDelegate` 实例作为输入传递给 `Average` 方法。

2. **步骤 2：** 在执行 `Average` 方法时，CLR 调用 `Select` 方法，该方法实例化从 `Select` 方法返回的 `WhereSelectListIterator<int, int>` 迭代器。

3. **步骤 3：** 然后 CLR 通过将步骤 2 中实例化的 `WhereSelectListIterator<int, int>` 作为输入，调用重载的 `Average` 方法。该迭代器包含原始列表以及作为选择器的 `MulticastDelegate` 实例。

4. **步骤 4：** 在 `Average` 方法中，`ForEach` 方法遍历列表并执行平均值计算，如 `foreach` 块的实现代码所示：

```csharp
foreach (int num3 in source)
{
    num += num3;
    num2 += 1L;
}
```


#### 聚合（Aggregate）

`Aggregate` 方法会组合序列中的一系列项。例如，如果你有一个包含 One、Two、Three、Four 的序列，并在该序列上应用 `Aggregate` 方法，则 CLR 会执行如图 12-18 所示的操作。

![images](img/9781430248606_Fig12-18.jpg)

***图 12-18.** 聚合操作的基本原理*

该方法的签名如下：

```csharp
public static TSource Aggregate<TSource>(this IEnumerable<TSource> source, Func<TSource, TSource, TSource> func)
public static TAccumulate Aggregate<TSource, TAccumulate>(this IEnumerable<TSource> source, TAccumulate seed, Func<TAccumulate, TSource, TAccumulate> func)
public static TResult Aggregate<TSource, TAccumulate, TResult>(this IEnumerable<TSource> source, TAccumulate seed, Func<TAccumulate, TSource, TAccumulate> func, Func<TAccumulate, TResult> resultSelector)
```

清单 12-39 演示了 `Aggregate` 方法的一个示例。

***清单 12-39.** Aggregate 方法的示例*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> numbers = new List<string>()
            {
                "One", "Two", "Three", "Four"
            };

            var result = numbers.Aggregate(
                (aggregatedValue, nextItem) =>
                nextItem + aggregatedValue);

            Console.WriteLine("Aggregated value : {0}", result);
        }
    }
}
```

该程序产生以下输出：

`Aggregated value : FourThreeTwoOne`

输出结果与原始列表不同，原因在于使用了 `nextItem + aggregatedValue`。换句话说，若采用另一种顺序，输出结果将为：

`Aggregated value : OneTwoThreeFour`

**Aggregate 方法的内部执行机制**

图 12-19 演示了 `Aggregate` 方法的内部操作。

![images](img/9781430248606_Fig12-19.jpg)

***图 12-19.** Aggregate 方法的工作原理*

我们来分析一下清单 12-39 中的代码，以便理解在调用 `Aggregate` 方法时发生了什么。

1. **步骤 1**：C# 编译器创建 `<Main>b__1` 方法，将匿名方法体 `(aggregatedValue, nextItem) => nextItem + aggregatedValue` 封装为 `<Main>b__1`，该方法将用作 `Aggregate` 方法的聚合委托 `func`。CLR 使用这个匿名方法来执行 `Aggregate`。编译后的 `<Main>b__1` 方法内容如下：

```csharp
.method private hidebysig static string <Main>b__1
    (string aggregatedValue, string nextItem) cil managed
{
    /* 代码已移除 */
    L_0000: ldarg.1
    L_0001: ldarg.0
    L_0002: call string [mscorlib]System.String::Concat(string, string)
    L_0007: stloc.0
    L_0008: br.s L_000a
    L_000a: ldloc.0
    L_000b: ret
}
```

2. **步骤 2**：当 CLR 执行 `Aggregate` 函数时，它将原始列表和步骤 1 中创建的匿名方法作为输入。它会遍历列表中的每一项，并使用列表中的第一项作为当前的聚合值：

`TSource current = enumerator.Current;`

列表中的第二项（通过 `enumerator.Current` 获取）作为输入传递给匿名方法（即生成新聚合值的聚合器）。这个新值将在下一次迭代中作为新的聚合值使用，并继续迭代直到列表结束。清单 12-39 中所使用的 `Aggregate` 方法的实现代码如清单 12-40 所示。

***清单 12-40.** Aggregate 方法的实现代码*

```csharp
public static TSource Aggregate<TSource>(
    this IEnumerable<TSource> source,
    Func<TSource, TSource, TSource> func)
{
    using (IEnumerator<TSource> enumerator = source.GetEnumerator())
    {
        /* 将当前项作为初始种子 */
        TSource current = enumerator.Current;
        /* enumerator 将向前移动，并从第二项开始循环 */
        while (enumerator.MoveNext())
            /* 将种子和迭代项传递给聚合器（即 func），以生成新种子。 */
            current = func(current, enumerator.Current);

        return current;
    }
}
```

接下来的讨论将探索 `Aggregate` 的重载方法，该方法接受一个值作为初始聚合值的输入。因此，CLR 不会像前面讨论的第一个版本的 `Aggregate` 方法那样，将列表中的第一项作为初始聚合值。清单 12-41 演示了使用一个聚合值作为输入的 `Aggregate` 方法。

***清单 12-41.** 清单 12-39 的修改版本*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> items = new List<string>()
            {
                "One", "Two", "Three", "Four"
            };
            var result = items.Aggregate(
                    /* 将 "Zero" 作为种子，用作初始聚合值 */
                    "Zero",
                    (temporaryAggregatedValue, nextItem) =>
                    {
                        Console.WriteLine(temporaryAggregatedValue);
                        return nextItem + temporaryAggregatedValue;
                    },
                    aggregatedResult =>
                    string.Format("Final result : {0}",
                                  aggregatedResult.ToUpper())
                );
            Console.WriteLine(result);
        }
    }
}
```

该程序将产生以下输出：

```
Zero
OneZero
TwoOneZero
ThreeTwoOneZero
Final result : FOURTHREETWOONEZERO
```

`Aggregate` 方法使用聚合器（基于初始种子和迭代项）生成种子。最终结果会以特定格式生成，例如，对于清单 12-41 中的代码，聚合方法的匿名方法 `<Main>b__2` 格式生成的最终结果如图 12-20 所示。

![images](img/9781430248606_Fig12-20.jpg)

***图 12-20.** Aggregate 方法的工作原理*

CLR 会将初始聚合值以及原始列表中的第一项（第一次迭代时）传递给 `<Main>b__1`，以生成聚合值，如清单 12-41 所示。执行初始聚合操作后，`<Main>b__1` 将返回新的聚合值。在第一次遍历列表后，CLR 会用 `<Main>b__1` 生成的新聚合值替换旧的聚合值，并继续遍历直到原始列表结束。`Aggregate` 方法的实现如清单 12-42 所示。

***清单 12-42.** Aggregate 方法的实现代码*

```csharp
public static TAccumulate Aggregate<TSource, TAccumulate>(
    this IEnumerable<TSource> source, TAccumulate seed, Func<TAccumulate, TSource, TAccumulate> func)
{
    TAccumulate local = seed;
    foreach (TSource local2 in source)
        local = func(local, local2);
    return local;
}
```

使用初始种子生成的聚合种子为：

```csharp
(temporaryAggregatedValue, nextItem) =>
{
    Console.WriteLine(temporaryAggregatedValue);
    return nextItem + temporaryAggregatedValue;
}
```

这段代码被编译为 `<Main>b__1`：

```csharp
.method private hidebysig static string <Main>b__1(
    string temporaryAggregatedValue, string nextItem) cil managed
{
    /* 代码已移除 */
    L_000a: call string [mscorlib]System.String::Concat(string, string)
    L_000f: stloc.0
    L_0013: ret
}
```

结果选择器方法 `aggregatedResult => string.Format("Final result : {0}", aggregatedResult.ToUpper())` 被编译为：

```csharp
.method private hidebysig static string <Main>b__2(string aggregatedResult) cil managed
{
    /* 代码已移除 */
    L_000b: call string [mscorlib]System.String::Format(string, object)
    L_0014: ret
}
```

### 基于量词的方法

本节将详细探讨 `All`、`Any` 和 `Contains` 扩展方法。

#### All

`All` 扩展方法用于确定序列中的所有元素是否都满足某个条件：如果源序列的每个元素都通过指定谓词中的条件，或者序列为空，则返回 true；否则返回 false。该扩展方法的签名如下：

`public static bool All<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> predicate)`

列表 12-43 演示了如何从序列中找出所有长度至少为 3 的项。

列表 12-43. All 方法示例

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> numbers = new List<string>()
            {
                "One", "Two", "Three", "Four", "Five", "Six", "Seven"
            };

            if (numbers.All<string>(x => x.Length >= 3))
                Console.WriteLine(
                        "All numbers have at least three characters.");
        }
    }
}
```

列表 12-43 中的程序将产生以下输出：

`All numbers have at least three characters.`

##### All 方法的内部执行机制

`All` 方法会匹配指定的筛选条件，从序列中查找项。图 12-21 演示了 Linq 中 `All` 方法的细节。

![images](img/9781430248606_Fig12-21.jpg)

图 12-21. All 方法的工作细节

从 图 12-21 可以看出，CLR 将 `numbers` 列表作为输入传递给 `All` 方法，同时还传递了一个使用匿名方法（`x => x.Length >= 3`）实例化的 `MulticastDelegate` 类实例。在 `All` 方法内部，CLR 处理列表，以确定每一项是否满足以谓词形式提供的条件。

让我们分析 列表 12-43 中的代码，理解 CLR 在列表上使用 `All` 方法时发生了什么。

1.  步骤 1：CLR 使用方法 `<Main>b__1`（`x => x.Length >= 3`）实例化 `MulticastDelegate` 的实例。CLR 将原始列表和此步骤中创建的 `MulticastDelegate` 类实例作为输入传递给扩展方法 `All`。

2.  步骤 2：`All` 方法将循环遍历列表，尝试确定序列中是否有任何元素不满足条件，如果有则返回 false，否则返回 true，作为操作结果。`All` 方法的实现如下：

```csharp
public static bool All<TSource>(
    this IEnumerable<TSource> source,
    Func<TSource, bool> predicate)
{
    foreach (TSource local in source)
        if (!predicate(local))
            return false;
    return true;
}
```

#### Any

`Any` 方法用于确定序列中是否存在任意元素，或者是否存在满足谓词条件的元素。该扩展方法的方法签名如下：

`public static bool Any<TSource>(this IEnumerable<TSource> source)`
`public static bool Any<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> predicate)`

`Any` 扩展方法的第一个版本确定项序列中是否包含任何元素。第二个版本确定序列中是否存在与谓词中提供的条件匹配的任何元素。

列表 12-44 演示了 `Any` 方法的使用。

列表 12-44. Any 扩展方法示例

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> numbers = new List<string>()
            {
                "One", "Two", "Three", "Four", "Five", "Six", "Seven"
            };

            if (numbers.Any<string>())
                Console.WriteLine("Contains");

            if (numbers.Any<string>(x => x.Length >= 3))
                Console.WriteLine("Contains");
        }
    }
}
```

该程序产生以下输出：

`Contains`
`Contains`

##### Any 方法的内部执行机制

当 CLR 执行 `Any` 方法的第一个版本时，它执行以下步骤：

1.  步骤 1：CLR 将原始序列或列表（此处为 `numbers`）作为输入发送给 `Any<TSource>(this IEnumerable<TSource> source)` 方法。

2.  步骤 2：此方法通过从数字列表返回的 `Enumerator` 对象循环遍历列表，检查枚举器在调用其 `MoveNext` 方法时是否返回 true，如果返回 true 则返回 true，否则返回 false（即序列中没有任何元素）。`Any` 方法的实现如 列表 12-45 所示。

列表 12-45. Any 扩展方法示例

```csharp
public static bool Any<TSource>(this IEnumerable<TSource> source)
{
    using (IEnumerator<TSource> enumerator = source.GetEnumerator())
    {
        if (enumerator.MoveNext())
            return true;
    }
    return false;
}
```

`Any` 方法的重载版本将按 图 12-22 所示执行。

![images](img/9781430248606_Fig12-22.jpg)

图 12-22. Any 语句示例

CLR 在执行 `Any` 方法时遵循以下步骤：

1.  步骤 1：CLR 使用方法 `<Main>b__1`（在编译时使用匿名方法 `x => x.Length >= 3` 构造）实例化 `MulticastDelegate` 的实例，并将其作为谓词，连同原始列表一起传递给 `Any` 扩展方法。

2.  步骤 2：CLR 循环遍历列表，将每个项作为输入传递给谓词来执行谓词。在迭代列表时，如果谓词返回 true，则方法返回 true；否则继续迭代直到找到匹配项。`Any` 方法的实现如 列表 12-46 所示。

列表 12-46. Any 方法的实现

```csharp
public static bool Any<TSource>(
    this IEnumerable<TSource> source,
    Func<TSource, bool> predicate)
{
    foreach (TSource local in source)
    {
        if (predicate(local))
            return true;
    }
    return false;
}
```


#### Contains

`Contains` 方法确定序列中是否包含指定元素，例如，如果序列包含 `1,2,3,4` 并且你使用 `Contains(4)`，则它会返回列表中 `4` 是否存在。该方法使用默认相等比较器确定序列是否包含指定元素，也可以使用指定的 `IEqualityComparer<T>` 来确定。

该扩展方法的签名如下：

```
public static bool Contains<TSource>(this IEnumerable<TSource> source, TSource value)
public static bool Contains<TSource>(this IEnumerable<TSource> source, TSource value, IEqualityComparer<TSource> comparer)
```

清单 12-47 演示了 `Contains` 方法的使用。

清单 12-47. 对 List<int> 类型使用 Contains 方法的示例

```
using System;
using System.Collections;
using System.Collections.Generic;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> listOne = new List<int>()
            {
                1,2,3,4,5
            };

            var resultAsTrue = listOne.Contains(2);
            var resultAsFalse = listOne.Contains(200);
            Console.WriteLine("{0}\n{1}", resultAsTrue, resultAsFalse);
        }
    }
}
```

该程序将生成以下输出：

```
True
False
```

##### Contains 方法的内部执行操作

在执行 `Contains` 方法时，CLR 将从列表中搜索特定项。此搜索有两个方向：如果输入是 `null` 值，它将循环遍历列表以匹配列表中的 `null` 项，如果列表中的某一项为 `null`，则返回 `true`；否则返回 `false`。对于非 `null` 值，CLR 会将提供的匹配值与列表中的每一项进行比较，根据是否匹配返回布尔值答案。`Contains` 方法的实现如清单 12-48 所示。

清单 12-48. Contains 方法的实现

```
public bool Contains(T item)
{
    /* First way of search */
    if (item == null)
    {
        for (int j = 0; j < this._size; j++)
        {
            if (this._items[j] == null)
                return true;
        }
        return false;
    }

    /* Second way of search when the First does not execute */
    EqualityComparer<T> comparer = EqualityComparer<T>.Default;
    for (int i = 0; i < this._size; i++)
    {
        if (comparer.Equals(this._items[i], item))
            return true;
    }
    return false;
}
```

### 基于元素的方法

本节将介绍各种基于元素的扩展方法，例如 `First`、`FirstOrDefault`、`Last`、`LastOrDefault`、`Single`、`SingleOrDefault`、`ElementAt`、`ElementAtOrDefault` 和 `DefaultIfEmpty`。

#### First

`First` 方法返回序列的第一个元素。该扩展方法的签名如下：

```
public static TSource First<TSource>(this IEnumerable<TSource> source)
public static TSource First<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> predicate)
```

该扩展方法的第一个版本从项序列中查找第一个项。第二个版本查找列表中满足谓词条件的第一个项。

清单 12-49 演示了 `First` 方法的使用。

清单 12-49. First 扩展方法的示例

```
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>()
            {
                1,2,3,4,5,6,7
            };

            var firstItem = numbers.First();
            var firstItemBasedOnConditions = numbers.First(item => item > 3);
            Console.WriteLine("{0}\n{1}",
                firstItem,
                firstItemBasedOnConditions);
        }
    }
}
```

该程序生成以下输出：

```
1
4
```

##### First 方法的内部执行操作

当 CLR 执行 `First` 方法的第一个版本时，它会按照以下步骤执行操作：

1. 步骤 1：CLR 将原始列表作为输入参数传递给 `First<TSource>(this IEnumerable<TSource> source)` 方法。
2. 步骤 2：该方法将返回原始列表中的第一个项，或者遍历原始列表并返回迭代过程中的第一个项作为结果。

`First` 方法的实现如清单 12-50 所示。

清单 12-50. First 方法的实现

```
public static TSource First<TSource>(this IEnumerable<TSource> source)
{
    IList<TSource> list = source as IList<TSource>;
    if (list != null)
    {
        if (list.Count > 0)
            return list[0];
    }
    else
    {
        using (IEnumerator<TSource> enumerator = source.GetEnumerator())
        {
            if (enumerator.MoveNext())
                return enumerator.Current;
        }
    }
}
```

为了执行接受谓词来筛选列表的 `First` 方法重载，CLR 将使用方法 `<Main>b__1`（`item => item > 3`）实例化一个 `MulticastDelegate` 实例。然后它会遍历列表，并根据谓词与序列中的每个元素进行匹配。在第一次匹配时返回，否则继续直到找到匹配项。

`First` 方法的实现如下：

```
public static TSource First<TSource>(
    this IEnumerable<TSource> source,
    Func<TSource, bool> predicate)
{
    foreach (TSource local in source)
    {
        if (predicate(local))
            return local;
    }
}
```


## FirstOrDefault

`FirstOrDefault` 方法返回序列的第一个元素；如果未找到任何元素，则返回默认值。`FirstOrDefault` 的方法签名如下：

`public static TSource FirstOrDefault<TSource>(this IEnumerable<TSource> source)`

`public static TSource FirstOrDefault<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> predicate)`

这两个方法将返回序列的第一个元素；如果序列中不包含任何元素，则返回默认值。该默认值就是列表实例化时所使用的泛型类型的默认值。例如，如果列表的类型是 `int`，那么当列表中没有元素时，默认值是零。若存在满足条件的元素，则返回序列中第一个满足条件的元素；否则返回默认值。

清单 12-51 给出了一个示例，演示了 `FirstOrDefault` 方法的使用。

**清单 12-51. FirstOrDefault 方法示例**

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> firstNumbers = new List<int>();

            IList<int> secondNumbers = new List<int>()
            {
                1,2,3,4,5,6,7
            };

            var firstItemOfFirstList = firstNumbers.FirstOrDefault();
            var firstItemIfFirstListBasedOnConditions =
                firstNumbers.FirstOrDefault(item => item > 3);

            var firstItemOfSecondList = secondNumbers.FirstOrDefault();
            var firstItemOfSecondListBasedOnConditions =
                secondNumbers.FirstOrDefault(item => item > 3);
            Console.Write(string.Format("{0}\t{1}\t{2}\t{3}",
                firstItemOfFirstList,
                firstItemIfFirstListBasedOnConditions,
                firstItemOfSecondList,
                firstItemOfSecondListBasedOnConditions
                ));
        }
    }
}
```

清单 12-51 中的程序生成以下输出：

```text
0       0       1       4
```

### FirstOrDefault 方法执行的内部操作

第一个重载的 `FirstOrDefault` 方法的实现如清单 12-52 所示。

**清单 12-52. 第一个 FirstOrDefault 方法的实现**

```csharp
public static TSource FirstOrDefault<TSource>(this IEnumerable<TSource> source)
{

    IList<TSource> list = source as IList<TSource>;
    if (list != null)
    {
        if (list.Count > 0)
            return list[0];
    }
    else
    {
        using (IEnumerator<TSource> enumerator = source.GetEnumerator())
        {
            if (enumerator.MoveNext())
                return enumerator.Current;
        }
    }
    return default(TSource);
}
```

第二个重载的 `FirstOrDefault` 方法的实现如清单 12-53 所示。

**清单 12-53. 第二个 FirstOrDefault 方法的实现**

```csharp
public static TSource FirstOrDefault<TSource>(
    this IEnumerable<TSource> source,
    Func<TSource, bool> predicate)
{
    foreach (TSource local in source)
    {
        if (predicate(local))
            return local;
    }
    return default(TSource);
}
```

## Last

`Last` 方法用于查找序列的最后一个元素。该扩展方法的方法签名如下：

`public static TSource Last<TSource>(this IEnumerable<TSource> source)`

`public static TSource Last<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> predicate)`

该方法的第一个版本会从序列中查找最后一项。第二个版本则会从列表中查找满足谓词条件的最后一项。

清单 12-54 中的程序演示了 `Last` 扩展方法的使用。

**清单 12-54. Last 扩展方法示例**

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>()
            {
                1,2,3,4,5,6,7
            };

            var lastItem = numbers.Last();
            Console.WriteLine(lastItem);
            var lastItemBasedOnConditions = numbers.Last(item => item > 3);
            Console.WriteLine(lastItemBasedOnConditions);
        }
    }
}
```

上述代码生成以下输出：

```text
7
7
```

### Last 方法执行的内部操作

当 CLR 执行第一个重载的 `Last` 方法时，原始列表会作为输入传递给 `Last<TSource>(this IEnumerable<TSource> source)` 方法。该方法会通过从原始列表获取的 `Enumerator` 对象遍历列表，在调用 `MoveNext` 的同时保留 `Enumerator` 中的当前项。只要 `MoveNext` 返回 `true`，迭代就会继续，并且枚举器中的当前项会保存在本地。如果 `MoveNext` 返回 `false`，迭代结束，当前值将作为列表的最后一项返回。该构造函数的实现如清单 12-55 所示。

**清单 12-55. Last 方法的实现**

```csharp
public static TSource Last<TSource>(this IEnumerable<TSource> source)
{
    IList<TSource> list = source as IList<TSource>;
    if (list != null)
    {
        int count = list.Count;
        if (count > 0)
            return list[count - 1];
    }
    else
    {
        using (IEnumerator<TSource> enumerator = source.GetEnumerator())
        {
            if (enumerator.MoveNext())
            {
                TSource current;
                do
                {
/* 保存原始列表中的当前项 */
                    current = enumerator.Current;
                }while (enumerator.MoveNext());
                return current;
            }
        }
    }
    throw Error.NoElements();
}
```

为了执行重载版本的 `Last` 方法（如清单 12-55 中的用法），C# 编译器会在编译时使用匿名方法（`item => item > 3`）构造一个方法 `<Main>b__1`，而 CLR 会使用 `<Main>b__1` 实例化一个 `MulticastDelegate` 实例。CLR 会将该实例传递给 `Last` 方法。CLR 会遍历列表，并根据谓词中提供的条件与序列中的每个元素进行匹配。这将返回最后一个满足条件的元素，否则返回该类型的默认值作为泛型类型，如清单 12-56 中 `Last` 方法的实现所示。

**清单 12-56. Last 方法的实现**

```csharp
public static TSource Last<TSource>(
    this IEnumerable<TSource> source,
    Func<TSource, bool> predicate)
{
    TSource local = default(TSource);
    bool flag = false;
    foreach (TSource local2 in source)
    {
        if (predicate(local2))
            local = local2;
            flag = true;
    }
    return local;
}
```

#### LastOrDefault

`LastOrDefault` 方法返回序列中的最后一个元素；如果未找到任何元素，则返回默认值。该扩展方法的签名如下：

```csharp
public static TSource LastOrDefault<TSource>(this IEnumerable<TSource> source)
public static TSource LastOrDefault<TSource>(
    this IEnumerable<TSource> source, Func<TSource, bool> predicate)
```

清单 12-57 演示了 `LastOrDefault` 方法的使用。

**清单 12-57。** LastOrDefault 方法示例

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> firstNumbers = new List<int>();

            IList<int> secondNumbers = new List<int>()
            {
                1,2,3,4,5,6,7
            };

            var lastItemOfFirstList = firstNumbers.LastOrDefault();
            var lastItemIfFirstListBasedOnConditions =
                firstNumbers.LastOrDefault(item => item > 3);

            var lastItemOfSecondList = secondNumbers.LastOrDefault();
            var lastItemOfSecondListBasedOnConditions =
                secondNumbers.LastOrDefault(item => item > 3);

            Console.Write(string.Format("{0}\t{1}\t{2}\t{3}",
                lastItemOfFirstList,
                lastItemIfFirstListBasedOnConditions,
                lastItemOfSecondList,
                lastItemOfSecondListBasedOnConditions
                ));
        }
    }
}
```

该程序将产生以下输出：

```plaintext
0       0       7       7
```

**LastOrDefault 方法的内部执行机制**

`LastOrDefault` 方法第一个版本的实现代码如下：

```csharp
public static TSource LastOrDefault<TSource>(this IEnumerable<TSource> source)
{
    IList<TSource> list = source as IList<TSource>;
    if (list != null)
    {
        int count = list.Count;
        if (count > 0)
            return list[count - 1];
    }
    else
    {
        using (IEnumerator<TSource> enumerator = source.GetEnumerator())
        {
            if (enumerator.MoveNext())
            {
                TSource current;
                do
                {
                    current = enumerator.Current;
                }
                while (enumerator.MoveNext());
                return current;
            }
        }
    }
    return default(TSource);
}
```

`LastOrDefault` 扩展方法的第二个版本的实现代码如下：

```csharp
public static TSource LastOrDefault<TSource>(
    this IEnumerable<TSource> source,
    Func<TSource, bool> predicate)
{
    TSource local = default(TSource);
    foreach (TSource local2 in source)
    {
        if (predicate(local2))
            local = local2;
    }
    return local;
}
```

#### Single 和 SingleOrDefault

`Single` 方法返回序列中唯一的特定元素。该扩展方法的签名如下：

```csharp
public static TSource Single<TSource>(this IEnumerable<TSource> source)
public static TSource Single<TSource>(this IEnumerable<TSource> source,
                                      Func<TSource, bool> predicate)
public static TSource SingleOrDefault<TSource>(this IEnumerable<TSource>
                                               source)
public static TSource SingleOrDefault<TSource>(
    this IEnumerable<TSource> source, Func<TSource, bool> predicate)
```

此方法返回序列中的唯一元素；如果序列中不恰好包含一个元素，则会引发异常。它返回序列中满足指定条件的唯一元素，如果存在多个这样的元素，也会引发异常。

清单 12-58 展示了一个使用 `Single` 扩展方法的程序。在该程序中，`Single` 方法作用于只包含一个项的 `numbers` 集合，并返回 `"One"` 作为输出。

**清单 12-58。** Single 扩展方法的使用

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> numbers = new List<string>
            {
                "One"
            };
            var result = numbers.Single();
            Console.WriteLine("{0}", result);
        }
    }
}
```

清单 12-58 中的程序将产生以下输出：

```plaintext
One
```

**Single 和 SingleOrDefault 方法的内部执行机制**

如果你修改清单 12-58 中的代码，在 `numbers` 列表中再添加一个项，CLR 将会引发异常：

```plaintext
Unhandled Exception: System.InvalidOperationException: Sequence contains more than one element    at System.Linq.Enumerable.SingleTSource
   at Ch12.Program.Main(String[] args) in J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch12\Program.cs:line 16
```

让我们了解一下其背后的工作原理。在执行 `Single` 方法时，CLR 会基于原始列表创建一个新的 `List<string>` 副本，并检查该新列表是否为 `null`。如果不是 `null`，则检查列表中的项数。如果项数为零，CLR 将引发异常；否则如果项数为一，则返回列表中第一个且唯一的项。`Single` 方法的实现如清单 12-59 所示。

**清单 12-59。** Single 方法的实现

```csharp
public static TSource Single<TSource>(this IEnumerable<TSource> source)
{
    IList<TSource> list = source as IList<TSource>;
    if (list != null)
    {
        switch (list.Count)
        {
            case 0:
                throw Error.NoElements();

            case 1:
                return list[0];
        }
    }
    else
    {
        using (IEnumerator<TSource> enumerator = source.GetEnumerator())
        {
            TSource current = enumerator.Current;
            if (!enumerator.MoveNext())
                return current;
        }
    }
    throw Error.MoreThanOneElement();
}
```

接下来，我们尝试使用带谓词函数的 `Single` 扩展方法，如清单 12-60 所示。

**清单 12-60。** Single 方法的使用

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
```


```csharp
namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> numbers = new List<string>
            {
                "One","Four"
            };
            var result = numbers.Single(x => x.Length > 3);
            Console.WriteLine("{0}", result);
        }
    }
}
```

该程序将产生以下输出：

```
Four
```

让我们分析代码清单 12-60，了解在执行 `Single` 方法时发生了什么，如图图 12-23 所示。

![images](img/9781430248606_Fig12-23.jpg)

**图 12-23. Single 方法的工作原理**

如果修改代码清单 12-60 中的程序，再添加一个长度超过三个字符的项，程序将抛出异常而失败。

`SingleOrDefault` 的工作方式与 `Single` 扩展方法基本相同，区别在于当没有项时，它不会抛出异常，而是返回作为泛型类型在方法调用中定义的类型的默认值。让我们通过代码清单 12-61 中的示例来了解 `SingleOrDefault` 方法的使用。

**代码清单 12-61. SingleOrDefault 方法示例**

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> listStringWithoutItem = new List<string>();
            IList<string> listStringWithItem = new List<string>() { "One" };
            IList<int> listInt = new List<int>();
            IList<char> listChar = new List<char>();
            IList<long> listLong = new List<long>();
            IList<double> listDouble = new List<double>();

            Console.WriteLine("string   : {0}",
                              listStringWithoutItem.SingleOrDefault());
            Console.WriteLine("string   : {0}",
                              listStringWithItem.SingleOrDefault());
            Console.WriteLine("int      : {0}", listInt.SingleOrDefault());
            Console.WriteLine("char     : {0}", listChar.SingleOrDefault());
            Console.WriteLine("long     : {0}", listLong.SingleOrDefault());
            Console.WriteLine("double   : {0}", listDouble.SingleOrDefault());
        }
    }
}
```

代码清单 12-61 中的程序将产生以下输出：

```
string      :
string      : One
int         : 0
char        :
long        : 0
double      : 0
```

让我们分析代码清单 12-61 中的代码，了解 `CLR` 执行 `SingleOrDefault` 方法时发生了什么。

`CLR` 会将原始列表复制到一个临时列表中。然后检查列表中的项数，如果为零，则 `CLR` 将返回所提供的类型的默认值，例如字符串 `listStringWithoutItem.SingleOrDefault<string>()`，或者从列表推断的类型（例如，`listStringWithoutItem` 的类型是 `IList<string>`，因此推断的类型将是字符串）。`SingleOrDefault` 方法的实现如代码清单 12-62 所示。

**代码清单 12-62. SingleOrDefault 方法的实现**

```csharp
public static TSource SingleOrDefault<TSource>(this IEnumerable<TSource> source)
{
    IList<TSource> list = source as IList<TSource>;
    if (list != null)
    {
        switch (list.Count)
        {
            case 0:
                return default(TSource);

            case 1:
                return list[0];
        }
    }
    else
    {
        using (IEnumerator<TSource> enumerator = source.GetEnumerator())
        {
            if (!enumerator.MoveNext())
                return default(TSource);

            TSource current = enumerator.Current;

            if (!enumerator.MoveNext())
                return current;
        }
    }
    throw Error.MoreThanOneElement();
}
```


#### ElementAt

`ElementAt` 扩展方法用于返回序列中指定索引处的元素。该扩展方法的签名如下：

`public static TSource ElementAt<TSource>(this IEnumerable<TSource> source, int index)`

列表 12-63 展示了使用 `ElementAt` 方法的程序。

**列表 12-63. ElementAt 方法示例**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<string> numbers = new List<string>()
            {
                "One","Two","Three"
            };

            var elementAt = numbers.ElementAt(1);

            Console.WriteLine(elementAt);
        }
    }
}
```

该程序生成以下输出：

`Two`

**ElementAt 方法的内部执行机制**

我们来仔细分析列表 12-63 中的代码，理解执行 `ElementAt` 方法时发生的过程。

1. **步骤 1**：CLR 在执行 `ElementAt<TSource>()` 扩展方法时，会调用 `System.Collections.Generic.List'1<T>` 的 `get_Item` 方法。列表 12-64 是从 `mscorlib.dll` 程序集的 `System.Linq.Enumerable` 类的 `ElementAt` 方法中，使用 `ildasm.exe` 提取出来的，如列表 12-64 所示。

**列表 12-64. ElementAt 方法示例**

```csharp
.method public hidebysig static !!TSource ElementAt<TSource>(
  class [mscorlib]System.Collections.Generic.IEnumerable'1<!!TSource> source,
       int32 index) cil managed
{
  IL_0018: ldloc.0
  /* 加载参数，该参数用作从数组中检索项的索引 */
  IL_0019: ldarg.1
  IL_001a: callvirt   instance !0 class
      [mscorlib]System.Collections.Generic.IList'1<!!TSource>::
           get_Item(int32)
  IL_001f: ret
} // end of method Enumerable::ElementAt
```

从这段代码中可以看到，CLR 使用索引（`ElementAt` 方法的输入参数）调用了 `System.Collections.Generic.List'1<T>` 类的 `get_Item(int32)` 方法。

2. **步骤 2**：`get_Item(int32)` 方法会加载该类的 `_items` 数组（在以下 IL 代码中标号为 `IL_000f`），并加载参数（标号 `IL_0014`）以获取索引，随后将根据该索引从 `_items` 数组中访问项。列表 12-65 中的 IL 代码是从 `mscorlib.dll` 的 `System.Collections.Generic.List'1<T>` 类中使用 `ildasm.exe` 提取出来的 `get_Item(int32)` 方法。

**列表 12-65. ElementAt 方法示例**

```csharp
.method public hidebysig newslot specialname virtual final
        instance !T  get_Item(int32 index) cil managed
{
  IL_000e:  ldarg.0
  /* 它将加载 _items 数组 */
  IL_000f:  ldfld      !0[] class System.Collections.Generic.List'1<!T>::_items
  IL_0014:  ldarg.1

  /* CLR 将根据提供的索引值将项加载到 !T 中 */
  IL_0015:  ldelem     !T
  IL_001a:  ret
} // end of method List'1::get_Item
```

在列表 12-65 中，`IL_000f` 处使用的 `ldfld` IL 指令会加载 `List<T>` 类的 `_items` 字段，而在标号 `IL_0014` 处会加载参数 1（即数组的索引），随后使用 `IL_0015` 处的 `ldelem` IL 指令从 `_items` 数组中访问项。

![images](img/square.jpg) `ldfld fieldName`：将指定字段的值推送到方法（`get_item`）的栈上。

![images](img/square.jpg) `ldelem indexPosition`：从数组的 `indexPosition` 指定位置处加载元素。

#### ElementAtOrDefault

`ElementAtOrDefault` 方法返回序列中指定索引处的元素；如果索引超出范围，则返回默认值。该方法的签名如下：

`public static TSource ElementAtOrDefault<TSource>(this IEnumerable<TSource> source, int index)`

列表 12-66 展示了 `ElementAtOrDefault` 方法的示例。

**列表 12-66. ElementAtOrDefault 方法示例**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;
namespace Ch12
{
    public struct MyStruct
    {
        public string Name { get; set; }
    }
    public class Person
    {
        public string PersonID { get; set; }
        public int PersonAge { get; set; }
    }
    class Program
    {
        static void Main(string[] args)
        {
            List<string> series = new List<string> { "One", "Two", "Three" };
            List<MyStruct> names = new List<MyStruct>
            {
                new MyStruct{ Name="A"},
                new MyStruct{ Name="B"},
            };
            List<Person> persons = new List<Person>
            {
                 new Person { PersonID = "PA_01", PersonAge = 6 },
                new Person { PersonID = "PB_01", PersonAge = 7 },
            };
            // 输出将为 null
            var item = series.ElementAtOrDefault(8);
            // 输出将包含一个 MyStruct 实例，其中 Name 为 null
            var name = names.ElementAtOrDefault(8);
            // 输出将为 null
            var person = persons.ElementAtOrDefault(8);
        }
    }
}
```

**ElementAtOrDefault 方法的内部执行机制**

对于 `ElementAtOrDefault` 方法，CLR 会将原始列表和索引传递给 `ElementAtOrDefault` 方法。然后它会从指定索引处查找项，否则返回默认值，例如引用类型和可空类型的默认值为 null，值类型的默认值为其默认值（参见第 1 章）。


### `DefaultIfEmpty`

`DefaultIfEmpty` 方法返回 `IEnumerable<T>` 中的元素；如果序列为空，则返回包含默认值的单元素集合。该扩展方法的签名如下：

```
public static IEnumerable<TSource> DefaultIfEmpty<TSource>(this IEnumerable<TSource> source)
public static IEnumerable<TSource> DefaultIfEmpty<TSource>(this IEnumerable<TSource> source, TSource defaultValue)
```

第一个重载返回指定序列中的元素；若序列为空，则返回包含该类型参数默认值的单元素集合。第二个重载返回指定序列中的元素；若序列为空，则返回包含指定默认值的单元素集合。

此方法可用于空列表。如果我们在空列表上调用该扩展方法，它将返回列表项类型的默认值。列表 12-67 展示了一个使用 `DefaultIfEmpty` 方法的程序。

**列表 12-67. 使用 DefaultIfEmpty 方法**

```
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<Person> persons = new List<Person>();
            IList<int> numbers = new List<int>();
            IList<string> names = new List<string>();
            /* Output: A list with 1 item with the null value */
            var defaultPersons = persons.DefaultIfEmpty();
            /* Output: A list with 1 item with the 0 value */
            var defaultNumbers = numbers.DefaultIfEmpty().ToList();       
            /* Output: A list with 1 item with the null value */
            var defaultNames = names.DefaultIfEmpty();
        }
    }

    class Person
    {
        public string Name
        {
            get;
            set;
        }

        public string Address
        {
            get;
            set;
        }

        public int Age
        {
            get;
            set;
        }
    }
}
```

**DefaultIfEmpty 方法的内部执行机制**

列表 12-67 中有三个列表：`persons`、`numbers` 和 `names`，其类型分别为 `Person`、`int` 和 `string`。这三个列表都不包含任何元素，因为它们的 `Count` 属性返回零。当对其中任何一个列表调用 `DefaultIfEmpty` 方法时，CLR 将执行以下操作：

* 将列表复制到 `DefaultIfEmpty` 方法中。通过该方法，CLR 会返回 `DefaultIfEmptyIterator<TSource>` 迭代器的实例，该迭代器将保存相关类型的默认值和源值。`defaultValue` 属性将包含当前处理的列表类型的默认值，而 `source` 属性则为原始列表。
* 将 `DefaultIfEmptyIterator` 传递给 `ToList` 方法，该方法会调用 `List` 类，并将 `DefaultIfEmptyIterator` 的对象作为输入传入。在此类中，CLR 将遍历原始列表并处理结果。

列表 12-68 展示了 `DefaultIfEmptyIterator` 的实现。

**列表 12-68. DefaultIfEmptyIterator 方法的实现**

```
private static IEnumerable<TSource> DefaultIfEmptyIterator<TSource>(
    IEnumerable<TSource> source,
    TSource defaultValue)
{
    using (IEnumerator<TSource> iteratorVariable0 = source.GetEnumerator())
    {
        if (iteratorVariable0.MoveNext())
            do
            {
                yield return iteratorVariable0.Current;
            }
            while (iteratorVariable0.MoveNext());
        else
            yield return defaultValue;
    }
}
```

从列表 12-68 可以看出，迭代器无法遍历，因此 CLR 将返回 `DefaultIfEmptyIterator` 的 `defaultValue` 值。在这种情况下，对于 `persons.DefaultIfEmpty()`，`DefaultIfEmptyIterator` 的 `defaultValue` 将保存 `null`（因为 `persons` 是 `IList<Person>` 类型）；对于 `numbers` 则保存零（因为它是 `IList<int>` 类型）；对于 `names` 则保存 `null`（因为它是 `IList<string>` 类型）。

## 基于生成的方法

本节将介绍 `Empty`、`Range` 和 `Repeat` 这三个扩展方法。

### `Empty`

`Empty` 方法返回一个空的 `IEnumerable<T>`。该扩展方法的签名如下：

```
public static IEnumerable<TResult> Empty<TResult>()
```

列表 12-69 展示了 `Empty` 方法的使用。

**列表 12-69. Empty 方法示例**

```
using System;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            var emptyList = Enumerable.Empty<int>();

            Console.WriteLine(emptyList.Count());
        }
    }
}
```

列表 12-69 中的程序输出：

```
0
```

**Empty 方法的内部执行机制**

当 CLR 执行 列表 12-69 中所示的 `Empty` 方法时，它会创建一个空的 `int` 列表。让我们分析 列表 12-69 中的代码，以帮助理解程序执行时发生的事情。

1. **步骤 1**：在执行 `Empty<TResult>` 方法时，CLR 调用 `EmptyEnumerable'1<!!TResult>`（`System.Core.dll` 程序集中 `System.Linq` 命名空间下的一个内部类）的 `get_Instance` 方法。该类包含一个给定类型（`!!TResult`）的数组字段，以及一个返回该数组字段的属性实例。列表 12-70 中 `Empty` 方法的 IL 代码（从 `System.Core.dll` 程序集反编译得到）演示了 `get_Instance` 方法是如何被调用的。

**列表 12-70. Empty 方法示例**

```
.method public hidebysig static class
  [mscorlib]System.Collections.Generic.IEnumerable'1<!!TResult>
        Empty<TResult>() cil managed
{
  IL_0000:  call class [mscorlib]System.Collections.Generic.IEnumerable'1<!0>
       class System.Linq.EmptyEnumerable'1<!!TResult>::get_Instance()
  IL_0005:  ret
} // end of method Enumerable::Empty
```

2. **步骤 2**：来自 `System.Linq.EmptyEnumerable'1<!!TResult>` 的实例属性将调用 `get_Instance` 方法。`get_Instance` 方法会创建一个包含零个元素的数组。CLR 首先使用 IL 指令 `ldc.i4.0`（如列表 12-71 中的标签 `IL_0007` 所示）将零作为 `int32` 类型压入堆栈。然后，利用 `newarr` IL 指令，CLR 创建一个包含零个元素的新数组并将其压入堆栈。在标签 `IL_000d` 处，CLR 使用 `stsfld` 替换字段值（即使用堆栈中的值替换实例字段的值）。

**列表 12-71. `get_Instance` 方法的内部操作**

```
.method public hidebysig specialname static
        class [mscorlib]System.Collections.Generic.IEnumerable'1<!TElement>
        get_Instance() cil managed
{
  // code size       24 (0x18)
  .maxstack  8
  IL_0000:  ldsfld    !0[] class  
            System.Linq.EmptyEnumerable'1<!TElement>::'instance'
  IL_0005:  brtrue.s   IL_0012
  IL_0007:  ldc.i4.0
  IL_0008:  newarr    !TElement
  IL_000d:  stsfld    !0[] class
            System.Linq.EmptyEnumerable'1<!TElement>::'instance'
  IL_0012:  ldsfld    !0[] class
            System.Linq.EmptyEnumerable'1<!TElement>::'instance'
  IL_0017:  ret
} // end of method EmptyEnumerable'1::get_Instance
```


#### `Range`

`Range` 方法生成指定范围内的整数序列，通过延迟执行实现。其直接返回值是一个相关的迭代器实例，其中存储了执行操作所需的所有信息。该方法的签名如下：

`public static IEnumerable<int> Range(int start, int count)`

该方法将根据起始数字创建一个 `int` 项列表，直至达到 `count` 指定的数量。代码清单 12-72 演示了 `Range` 方法的使用。

**代码清单 12-72.** `Range` 方法示例

```
using System;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            Enumerable.Range(1, 10).ToList().ForEach(x =>
                       Console.Write("{0}\t", x));
        }
    }
}
```

代码清单 12-72 中的程序将生成以下输出：

`1       2       3       4       5       6       7       8       9       10`

##### `Range` 方法的内部执行机制

图 12-24 演示了 CLR 如何执行 `Range` 方法。

![images](img/9781430248606_Fig12-24.jpg)

**图 12-24.** `Range` 方法的工作方式

CLR 执行 `Range` 操作遵循以下步骤：

1. **步骤 1**：CLR 将起始元素和生成序列的长度作为输入传递给 `Range` 方法。代码清单 12-73 中的代码演示了 CLR 将返回 `RangeIterator<int>`，该迭代器内部会保存所有相关信息（如起始元素和序列长度）作为返回值。

**代码清单 12-73.** `Range` 方法的实现

```
public static IEnumerable<int> Range(int start, int count)
{
    long num = (start + count) - 1L;
    return RangeIterator(start, count);
}
```

`RangeIterator<int>` 在 CLR 调用 `ToList` 方法之前不会执行（由于延迟执行）。

2. **步骤 2**：CLR 会将此 `RangeIterator<int>` 传递给 `ToList` 方法，再由 `ToList` 传递给 `List` 类，并基于 `RangeIterator<int>` 类中实现的迭代逻辑处理操作，生成范围内的序列作为输出。代码清单 12-74 展示了 `RangeIterator<int>` 的实现。

**代码清单 12-74.** `RangeIterator` 方法的实现

```
private static IEnumerable<int> RangeIterator(int start, int count)
{
    int iteratorVariable0 = 0;
    while (true)
    {
        if (iteratorVariable0 >= count)
            yield break;

        yield return (start + iteratorVariable0);
        iteratorVariable0++;
    }
}
```

#### `Repeat`

`Repeat` 方法生成一个包含重复值的序列，通过延迟执行实现。其直接返回值是一个相关的迭代器类型对象，其中存储了执行操作所需的所有信息。该扩展方法的签名如下：

`public static IEnumerable<TResult> Repeat<TResult>(TResult element, int count)`

它将生成一个由 `TResult` 类型定义的元素序列，重复次数由 `count` 决定，如代码清单 12-75 所示。

**代码清单 12-75.** `Repeat` 方法示例

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            Enumerable.Repeat(1, 5).ToList().
                       ForEach(x=>Console.Write("{0}\t",x));
        }
    }
}
```

`Enumerable` 类的 `Repeat` 方法将生成数字 1 共五次。它将产生以下输出：

`1       1       1       1       1       `

##### `Repeat` 方法的内部执行机制

CLR 执行 `Repeat` 方法时将遵循以下步骤：

1. **步骤 1**：CLR 将待重复的元素和重复次数作为输入传递给 `Repeat` 方法。在 `Repeat` 方法内部，它将构造 `RepeatIterator<TResult>` 迭代器，该迭代器会保存生成序列所需的相关信息。

2. **步骤 2**：CLR 将此 `RepeatIterator<TResult>` 实例传递给 `ToList` 方法，再由 `ToList` 传递给 `List` 类，并基于 `RepeatIterator<TResult>` 中实现的迭代逻辑处理操作，生成重复序列作为输出。`Repeat` 方法的实现如下：

```
private static IEnumerable<TResult> RepeatIterator<TResult>(TResult element, int count)
{
    int iteratorVariable0 = 0;
    while (true)
    {
        if (iteratorVariable0 >= count)
            yield break;

        yield return element;
        iteratorVariable0++;
    }
}
```

### 基于转换的方法

本节将介绍各种基于转换的扩展方法，例如 `Cast`、`ToArray`、`OfType`、`ToDictionary`、`ToList` 和 `ToLookup`。

#### `Cast`

`Cast` 方法将序列中的元素强制转换为指定类型。该方法通过延迟执行实现。代码清单 12-76 给出了 `Cast` 方法的示例。

**代码清单 12-76.** `Cast` 方法示例

```
using System;
using System.Collections;
using System.Linq;
namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            ArrayList numbers = new ArrayList();
            numbers.Add("One");
            numbers.Add("Two");
            numbers.Add("Three");
            numbers.Cast<string>().Select(number => number).ToList().ForEach(
                number => Console.Write("{0}\t", number));
        }
    }
}
```

该程序将生成以下输出：

`One     Two     Three   `

##### `Cast` 方法的内部执行机制

让我们分析代码清单 12-76 中的代码，以了解 CLR 执行 `Cast` 方法时的内部过程。图 12-25 展示了 `numbers` 将在内部作为输入传递给 `Cast` 方法。

![images](img/9781430248606_Fig12-25.jpg)

**图 12-25.** `Cast` 方法的内部操作

CLR 执行 `Cast` 方法时遵循若干步骤：

1. **步骤 1**：它将原始列表 `numbers` 封装到 `CastIterator` 中，并将其传递给 `Select` 方法。

2. **步骤 2**：`Select` 方法将构造 `WhereSelectEnumerableIterator`，并将其传递给 `ToList` 方法，然后该方法会遍历枚举器，并使用推断的类型（例如，对于代码清单 12-76 中的代码，该类型为 `string`）对迭代项进行强制转换。`CastIterator` 的实现如下：

```
private static IEnumerable<TResult> CastIterator<TResult>(IEnumerable source)
{
    IEnumerator enumerator = source.GetEnumerator();
    while (enumerator.MoveNext())
    {
        object current = enumerator.Current;
        yield return (TResult) current;
    }
}
```


#### ToArray

`ToArray` 方法会从给定列表创建一个数组。列表 12-77 中的程序演示了`ToArray`方法的使用。`ToList<TSource>`的行为类似，但它返回的是`List<T>`而非数组。该方法签名如下：

`public static TSource[] ToArray<TSource>(this IEnumerable<TSource> source)`

***列表 12-77**. ToArray 方法示例*

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> firstList = new List<int>()
            {
                1,2,3,4
            };

            var result = firstList.ToArray();
            result.ToList().ForEach(x =>
                            Console.Write(string.Format("{0}\t",x)));
        }
    }
}
```

该程序将产生以下输出：

```
1       2       3       4
```

**ToArray 方法执行的内部操作**

让我们分析列表 12-77 中的代码，以了解 CLR 执行`ToArray`方法时发生的情况。

1. **第 1 步**：CLR 将原始列表作为输入传递给`ToArray<TSource>`方法。在`ToArray`方法内部，它会通过传递原始列表对象作为输入，创建一个`Buffer<TSource>`类型的实例。

2. **第 2 步**：CLR 将原始列表中的每个项复制到一个名为`items`的内部数组中。`ToArray`方法的实现如下：

```csharp
public static TSource[] ToArray<TSource>(this IEnumerable<TSource> source)
{
    Buffer<TSource> buffer = new Buffer<TSource>(source);

    return buffer.ToArray();
}
```

`Buffer<TSource>`的内部结构为：

```csharp
internal struct Buffer<TElement>
{
    internal TElement[] items;
    internal int count;
    internal Buffer(IEnumerable<TElement> source)
    {
        TElement[] array = null;
        int length = 0;
        ICollection<TElement> i.= source as ICollection<TElement>;
        if (i.!= null)
        {
            length = i..Count;
            if (length > 0)
            {
                array = new TElement[length];
                i..CopyTo(array, 0);
            }
        }
        else
        {
            foreach (TElement local in source)
            {
                if (array == null)
                {
                    array = new TElement[4];
                }
                else if (array.Length == length)
                {
                    TElement[] destinationArray = new TElement[length * 2];
                    Array.Copy(array, 0, destinationArray, 0, length);
                    array = destinationArray;
                }
                array[length] = local;
                length++;
            }
        }
        this.items = array;
        this.count = length;
    }   
}
```

3. **第 3 步**：当 CLR 调用`ToArray`方法时，它会返回这些项。

`ToArray`方法的实现如下：

```csharp
internal TElement[] ToArray()
{
    if (this.count == 0)
        return new TElement[0];

    if (this.items.Length == this.count)
        return this.items;

    TElement[] destinationArray = new TElement[this.count];
    Array.Copy(this.items, 0, destinationArray, 0, this.count);
    return destinationArray;
}
```

从这段源代码可以看出，`items`数组的一个副本作为`ToArray`方法的输出被返回。

#### OfType

`OfType`扩展方法基于指定类型，使用延迟执行来筛选`IEnumerable`中的元素。它的即时返回值是一个迭代器类的对象，该对象存储了执行操作所需的所有信息。该扩展方法的签名如下：

`public static IEnumerable<TResult> OfType<TResult>(this IEnumerable source)`

列表 12-78 给出了一个使用`OfType`方法的示例。

***列表 12-78.** OfType\<TResult\>方法示例*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<object> numbers = new List<object>()
            {
                "One",
                "Two",
                1,
                2,
                "Three",
                new Person
                {
                     Name="A Person"
                }
            };

            var filteredNumbers = numbers.OfType<string>();

            filteredNumbers.ToList().ForEach(x => Console.Write("{0}\t", x));
            Console.WriteLine();
        }
    }

    public class Person
    {
        public string Name { get; set; }
    }
}
```

该程序会根据`OfType`方法中使用的字符串类型，从 numbers 列表中筛选出字符串值。程序将产生以下输出：

```
One     Two     Three
```

**OfType 方法执行的内部操作**

让我们分析列表 12-78 中的代码，以真正理解 CLR 执行`OfType`方法时发生的情况。

1. **第 1 步**：CLR 会将序列（本例中的 numbers）作为输入传递给`OfType`方法。在`OfType`方法内部，CLR 会实例化一个`OfTypeIterator`，它会在内部持有原始序列。`OfType`方法的实现如下：

```csharp
public static IEnumerable<TResult> OfType<TResult>(this IEnumerable source)
{
    return OfTypeIterator<TResult>(source);
}
```

2. **第 2 步**：CLR 会将`OfTypeIterator<TResult>`类的实例传递给`ToList`方法，后者会将该迭代器传递给`List`类，并基于`OfTypeIterator`中实现的迭代逻辑处理操作，生成范围序列作为输出。`RangeIterator`的实现如下：

```csharp
private static IEnumerable<TResult> OfTypeIterator<TResult>(IEnumerable source)
{
    IEnumerator enumerator = source.GetEnumerator();
    while (enumerator.MoveNext())
    {
        object current = enumerator.Current;
        if (current is TResult)
            yield return (TResult) current;
    }
}
```


#### ToDictionary

`ToDictionary` 方法根据 `IEnumerable<T>` 创建一个 `Dictionary<TKey, TValue>`。如果你想基于列表中的数据创建字典对象，此方法将为你处理，但你需要指定列表数据中的某个字段作为键。该方法的签名如下：

```
public static Dictionary<TKey, TSource> ToDictionary<TSource, TKey>(
    this IEnumerable<TSource> source, Func<TSource, TKey> keySelector)
public static Dictionary<TKey, TSource> ToDictionary<TSource, TKey>(
    this IEnumerable<TSource> source,
    Func<TSource, TKey> keySelector, IEqualityComparer<TKey> comparer)
public static Dictionary<TKey, TElement> ToDictionary<TSource, TKey, TElement>(
    this IEnumerable<TSource> source,
    Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector)
public static Dictionary<TKey, TElement> ToDictionary<TSource, TKey, TElement>(
    this IEnumerable<TSource> source, Func<TSource, TKey> keySelector,
    Func<TSource, TElement> elementSelector, IEqualityComparer<TKey> comparer)
```

清单 12-79 给出了一个例子来解释 `ToDictionary` 方法的使用。

**清单 12-79.** ToDictionary 方法示例

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<Person> persons = new List<Person>()
            {
                new Person(){ Name="Person A", Address= "Address of A",
                              Id= 111111},
                new Person(){ Name="Person B", Address= "Address of B",
                              Id= 111112},
                new Person(){ Name="Person C", Address= "Address of C",
                              Id= 111113},
                new Person(){ Name="Person D", Address= "Address of D",
                              Id= 111114},
            };

            var result = persons.ToDictionary(person => person.Id);

            foreach (KeyValuePair<double, Person> person in result)
            {
                Console.WriteLine("{0,-15} {1,-20}{2,-20}{3,-20}",
                    person.Key,
                    person.Value.Name,
                    person.Value.Address,
                    person.Value.Id);
            }
        }
    }

    public class Person
    {
        public string Name
        {
            get;
            set;
        }

        public string Address
        {
            get;
            set;
        }

        public double Id
        {
            get;
            set;
        }
    }
}
```

清单 12-79 中的程序生成以下输出：

```
111111          Person A           Address of A        111111
111112          Person B           Address of B        111112
111113          Person C           Address of C        111113
111114          Person D           Address of D        111114
```

## ToDictionary 方法的执行内部操作

从 清单 12-79 的代码中可以看出，创建了一个 `Person` 对象列表并存储在 `persons` 中，然后使用 `ToDictionary` 方法将 `persons` 转换为字典。`ToDictionary` 接受一个匿名方法作为输入。这个匿名方法实际上是一个键选择器，它将从列表中选择键并将其设置为字典对象中的键。例如，从 `Person` 中选择 `Id` 作为结果字典中的键，而值就是 `person` 对象本身。有趣的是，`Id` 属性将用作字典的键，同时它也会作为初始化后的 `person` 对象的一部分被存储。让我们分析 清单 12-79，以帮助理解 CLR 执行 `ToDictionary` 方法时的情况。

1. **步骤 1**：如果使用 `ildasm.exe` 打开来自 `System.core.dll` 程序集的 `System.Linq.Enumerable` 命名空间，可以看到 `ToDictionary` 方法内部调用了内部 `ToDictionary` 方法，其签名为：

```
public static Dictionary<TKey, TElement> ToDictionary<TSource, TKey, TElement>(
    this IEnumerable<TSource> source, Func<TSource, TKey> keySelector,
    Func<TSource, TElement> elementSelector, IEqualityComparer<TKey> comparer)
```

在 CLR 从 `ToDictionary` 扩展方法调用内部 `ToDictionary` 方法之前，它会创建一个元素选择器函数。尽管我们在 清单 12-79 中没有提供任何元素选择器，但 CLR 会使用默认的元素选择器，即 `IdentityFunction<TSource>.Instance`，这是一个内部类，将用作 `ToDictionary` 方法的元素选择器。图 12-26 显示了来自 `System.Core.dll` 程序集的这个类。

![images](img/9781430248606_Fig12-26.jpg)

**图 12-26.** System.Linq 中的 IdentityFunction

`ToDictionary` 方法的实现如 清单 12-80 所示。

**清单 12-80.** ToDictionary 方法的实现

```
public static Dictionary<TKey, TSource> ToDictionary<TSource, TKey>(
    this IEnumerable<TSource> source,
    Func<TSource, TKey> keySelector)
{
    return source.ToDictionary<TSource, TKey, TSource>(
        keySelector, IdentityFunction<TSource>.Instance, null);
}
```

2. **步骤 2**：当 CLR 执行上述方法时，它会调用重载的 `ToDictionary`，如 清单 12-81 所示。

**清单 12-81.** ToDictionary 方法的实现

```
public static Dictionary<TKey, TElement> ToDictionary<TSource, TKey, TElement>(
    this IEnumerable<TSource> source, Func<TSource, TKey> keySelector,
    Func<TSource, TElement> elementSelector, IEqualityComparer<TKey> comparer)
{
    Dictionary<TKey, TElement> dictionary =
              new Dictionary<TKey, TElement>(comparer);

    foreach (TSource local in source)
        dictionary.Add(keySelector(local), elementSelector(local));
    return dictionary;
}
```

这将实例化一个 `Dictionary<TKey, TElement>` 类的实例。然后它将遍历原始列表，每个遍历到的值都会被传递给 `KeySelector` 和 `ElementSelector` 函数，以从该值中提取 `Key` 和 `Value`。匿名方法（`person => person.Id`）将用作 `KeySelector`。C# 编译器会生成一个匿名方法 `<Main>b_5` 并将其传递给 `KeySelector`，该方法将从 `person` 对象返回 `Id`；同时编译器会编译 `ElementSelector`（`x=>x`，如 `IdentityFunction<TElement>` 中的那样，其中 `x=>x` 将被转换为 `<get_Instance>b__0`），它将返回值本身（即包含 `Name`、`Address` 和 `Id` 值的 `person` 对象）。


## ToList

`ToList` 方法可从 `IEnumerable<T>` 创建 `List<T>`。该扩展方法的签名如下：

`public static List<TSource> ToList<TSource>(this IEnumerable<TSource> source)`

清单 12-82 提供了 `ToList` 方法的工作细节。

*清单 12-82. ToList() 扩展方法示例*

```csharp
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> numbers = new List<int>()
            {
                1,2,3,4,5,6,7,8,9,10
            };

            var result = numbers.Where(x => x > 3).ToList();

            result.ForEach(x => Console.Write("{0}\t", x));
            Console.WriteLine();
        }
    }
}
```

该程序将产生以下输出：

```text
4       5       6       7       8       9       10
```

### ToList 方法的内部执行机制

让我们分析清单 12-82 中的代码，深入理解 CLR 执行 `ToList` 方法时的实际过程。

**步骤 1：** `ToList` 方法将接收一个 `IEnumerable<TSource>` 对象作为输入，并将该 `IEnumerable` 对象作为参数传递给 `List<TSource>` 类型：

```csharp
public static List<TSource> ToList<TSource>(this IEnumerable<TSource> source)
{
    return new List<TSource>(source);
}
```

**步骤 2：** `List<IEnumerable<TSource>>` 类型的构造函数接收一个 `IEnumerable<TSource>` 集合作为输入。在构造函数内部，CLR 会初始化一个类型为 `TSource` 的 `_items` 数组，默认将其初始大小设为 `4`。然后它会遍历输入列表的枚举器，如清单 12-83 所示。

*清单 12-83. List 构造函数的实现*

```csharp
public List(IEnumerable<T> collection)
{
    ICollection<T> i. = collection as ICollection<T>;
    if (i. != null)
    {
        int count = i..Count;
        this._items = new T[count];
        i..CopyTo(this._items, 0);
        this._size = count;
    }
    else
    {
        this._size = 0;
        this._items = new T[4];
        using (IEnumerator<T> enumerator = collection.GetEnumerator())
        {
            while (enumerator.MoveNext())
                this.Add(enumerator.Current);
        }
    }
}
```

**步骤 3：** CLR 将步骤 2 迭代过程中得到的每个元素传递给 `Add(TSource item)` 方法，将它们添加到步骤 2 初始化的 `_items` 数组中。`Add` 方法的实现如下：

```csharp
public void Add(T item) {
    if (this._size == this._items.Length)
        this.EnsureCapacity(this._size + 1);

    this._items[this._size++] = item;
    this._version++;
}
```

在 `Add` 方法中，最关键的一行代码是 `this.EnsureCapacity(this._size + 1)`。`_items` 数组的大小是动态的，由 `EnsureCapacity` 方法负责保证。

**步骤 4：** 完成迭代后，CLR 将返回列表对象作为 `ToList` 方法的输出，该列表对象的 `_items` 数组中包含了来自给定 `IEnumerable<TSource>` 对象的元素。


## ToLookup

`ToLookup` 方法根据指定的键选择器创建查找（lookup）。该扩展方法的签名如下：

```csharp
public static ILookup<TKey, TSource> ToLookup<TSource, TKey>(
    this IEnumerable<TSource> source, Func<TSource, TKey> keySelector)
public static ILookup<TKey, TSource> ToLookup<TSource, TKey>(
    this IEnumerable<TSource> source,
    Func<TSource, TKey> keySelector, IEqualityComparer<TKey> comparer)
public static ILookup<TKey, TElement> ToLookup<TSource, TKey, TElement>(
    this IEnumerable<TSource> source,
    Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector)
public static ILookup<TKey, TElement> ToLookup<TSource, TKey, TElement>(
    this IEnumerable<TSource> source, Func<TSource, TKey> keySelector,
    Func<TSource, TElement> elementSelector, IEqualityComparer<TKey> comparer)
```

`ToLookup` 方法会为给定列表创建 `Key` 与 `Value` 的映射。与 `Dictionary` 相比，该方法实现的是“一对多”映射（即 `Dictionary` 是一个键对应一个值），而 `ToLookup` 方法是一个键对应多个值。例如，假设有如下列表：

```plaintext
/* 应用 ToLookup 键和数据的组合之前 */
{ A, { A1.1,    A1.1  } }
{ A, { A2.2,    A2.2  } }
{ A, { A3.3,    A3.3  } }

{ B, { B1.1,    B1.1  } }

{ C, { C1.1,    C1.1  } }
{ C, { C2.1,    C2.2  } }
```

那么 `ToLookup` 将产生如下输出：

```plaintext
/* 应用 ToLookup 键和数据的组合之后 */
{ A,    { A1.1,     A1.1 } }
{       { A2.2,     A2.2 } }
{       { A3.3,     A3.3 } }

{ B,    { B1.1,     B1.1 } }

{ C,    { C1.1,     C1.1 } }
{       { C2.1,     C2.2 } }
```

可见在 `ToLookup` 方法组中，整个条目集合是基于键来组织的：

- 所有 A 类别的数据归入 A 组
- 所有 B 类别的数据归入 B 组
- 所有 C 类别的数据归入 C 组

图 12-27 演示了 `ToLookup` 方法的基本原理。

![images](img/9781430248606_Fig12-27.jpg)

**图 12-27.** ToLookup 方法的基本操作

代码清单 12-84 给出了一个 `ToLookup` 方法的示例。

**代码清单 12-84.** ToLookup 方法示例

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            List<Person> persons = CreatePersonList();
            var result = persons.ToLookup(
                (key) => key.Name,
                (groupItem) => groupItem.Address);

            result.ToList().ForEach(item =>
            {
                Console.Write("Key:{0,11}\nValue:\t{1,12}\n",
                    item.Key,
                    string.Join("\n\t", item.Select(groupItem =>
                        groupItem).ToArray()));
            });
        }

        private static List<Person> CreatePersonList()
        {
            return new List<Person>()
            {
                new Person{ Name="APerson",    Address="APerson's Address"},
                new Person{ Name="AAPerson",   Address="AAPerson's Address"},
                new Person{ Name="APerson",    
                            Address="APerson's Second Address"},
                new Person{ Name="BPerson",    Address="BPerson's Address"},
                new Person{ Name="BBPerson",   Address="BBPerson's Address"},
                new Person{ Name="BPerson",    
                            Address="BPerson's Second Address"},
                new Person{ Name="CPerson",    Address="CPerson's Address"},
                new Person{ Name="CCPerson",   Address="CCPerson's Address"},
                new Person{ Name="CPerson",    
                            Address="CPerson's Second Address"},           
            };
        }
    }

    public class Person
    {
        public string Name { get; set; }
        public string Address { get; set; }
    }
}
```

该程序将产生以下输出：

```plaintext
Key:    APerson
Value:  APerson's Address
        APerson's Second Address
Key:   AAPerson
Value:  AAPerson's Address
Key:    BPerson
Value:  BPerson's Address
        BPerson's Second Address
Key:   BBPerson
Value:  BBPerson's Address
Key:    CPerson
Value:  CPerson's Address
        CPerson's Second Address
Key:   CCPerson
Value:  CCPerson's Address
```

### ToLookup 方法的内部执行机制

让我们分析代码清单 12-84 中的代码，了解 CLR 在执行 `ToLookup` 方法时的具体过程。

1. **步骤 1**：C# 编译器会使用匿名方法 `(key) => key.Name` 构造一个方法 `<Main>b__1`，并使用匿名方法 `(groupItem) => groupItem.Address` 构造 `<Main>b__2`。CLR 会使用 `<Main>b__1` 和 `<Main>b__2` 方法实例化两个 `MulticastDelegate` 对象，将它们作为 `keySelector` 和 `elementSelector` 参数传入 `Lookup` 类：

```csharp
public static ILookup<TKey, TElement> ToLookup<TSource, TKey, TElement>(
        this IEnumerable<TSource> source,
        Func<TSource, TKey> keySelector, Func<TSource, TElement> elementSelector)  
{
        return (ILookup<TKey, TElement>) Lookup<TKey, TElement>.Create<TSource>(
                source,            /* 原始列表 */
                keySelector,       /* <Main>b__1 */
                elementSelector,   /* <Main>b__2 */
                null);             /* 比较器 */
}
```

2. **步骤 2**：`Lookup` 类的 `Create` 方法内部会实例化一个 `Lookup` 对象，该对象会初始化一个分组数据结构（一个大小为 7 的默认数组），数组类型为 `Grouping`。如下面的 `Lookup` 类构造函数代码片段所示：

```csharp
private Lookup(IEqualityComparer<TKey> comparer)
{
/* 部分代码已省略 */
            this.groupings = new Grouping<TKey, TElement>[7];
}
```

这个 `groupings` 数组最初会包含指定类型的默认值。随后 CLR 会遍历原始列表，并根据 `KeySelector` 和 `ElementSelector` 将遍历到的元素添加到 `groupings` 数组中：

```csharp
foreach (TSource local in source)
{
    lookup.GetGrouping(keySelector(local), true).Add(elementSelector(local));
}
```

`Create` 方法返回时，CLR 会返回 `Lookup` 类的实例，该实例持有原始序列的查找表。`Lookup` 类中 `Create` 方法的实现代码如下：

```csharp
internal static Lookup<TKey, TElement> Create<TSource>(
    IEnumerable<TSource> source, Func<TSource, TKey> keySelector,
    Func<TSource, TElement> elementSelector, IEqualityComparer<TKey> comparer)
{
    Lookup<TKey, TElement> lookup = new Lookup<TKey, TElement>(comparer);
    foreach (TSource local in source)
    {
        lookup.GetGrouping(keySelector(local),  
                           true).Add(elementSelector(local));
    }
    return lookup;
}
```

### 其他方法

本节将探讨 `Zip` 方法。

#### Zip

`Zip`方法将指定的函数应用于两个序列的对应元素，生成一个结果序列。该方法遍历两个输入序列，将函数`resultSelector`应用于两个序列的对应元素。该方法返回由`resultSelector`返回的值组成的序列。如果输入序列的元素个数不同，该方法将组合元素直到其中任一序列到达末尾。例如，如果一个序列有三个元素而另一个有四个，则结果序列只有三个元素。该方法通过延迟执行实现。立即返回值是一个存储执行操作所需全部信息的对象。

`Zip`扩展方法会根据提供的组合逻辑合并两个列表项。查看提供的方法签名，我们可以看到它是`IEnumerable<TFirst>`类型的扩展方法，接受`IEnumerable<TSecond>`类型的`second`参数和`Func<TFirst, TSecond, TResult>`类型的`resultSelector`参数作为输入：

```csharp
public static IEnumerable<TResult> Zip<TFirst, TSecond, TResult>(
    this IEnumerable<TFirst> first, IEnumerable<TSecond> second,
    Func<TFirst, TSecond, TResult> resultSelector)
```

因此，`first`列表和`second`列表中的项将逐项组合，基于`resultSelector`这个`Func`中提供的组合逻辑生成一个新列表。正如图 12-28 所示，`Zip`方法将组合列表中的每一项。

![images](img/9781430248606_Fig12-28.jpg)

**图 12-28.** `Zip`方法的基本操作

从图 12-28 可以看出，`Zip`方法将第一个列表（包含`{1, 2, 3, 4}`）中的项与第二个列表（包含`{"One","Two","Three","Four"}`）中的项按组合逻辑进行合并：第一个列表的项 + `":\t"` + 第二个列表的项。代码清单 12-85 给出了使用`Zip`方法的示例。

**代码清单 12-85.** `Zip`方法示例

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Ch12
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> firstList = new List<int>()
            {
                1,2,3,4
            };

            IList<string> secondList = new List<string>()
            {
                "One","Two","Three","Four"
            };

            var result = firstList.Zip(secondList, (x, y) => x + ":\t" + y);

            result.ToList().ForEach(x => Console.WriteLine(x));
        }
    }
}
```

该程序将产生以下输出：

```
1:      One
2:      Two
3:      Three
4:      Four
```

### `Zip`方法的内部执行机制

当 C#编译器遇到`Zip`方法时，它会执行以下步骤：

1. **步骤 1**：C#编译器将使用匿名方法`(x, y) => x + ":\t" + y`构造一个`<Main>b__2`方法。CLR 会将这个`<Main>b__2`方法传递给`MulticastDelegate`类，实例化一个委托实例。C#编译器将`(x, y) => x + ":\t" + y`代码块编译成方法，如代码清单 12-86 所示。

**代码清单 12-86.** `<Main>b__2`方法内容

```csharp
.method private hidebysig static string  '<Main>b__2'(int32 x,
                                                      string y) cil managed
{
  // code size       22 (0x16)
  .maxstack  3
  .locals init ([0] string CS$1$0000)
  IL_0000:  ldarg.0
  IL_0001:  box        [mscorlib]System.Int32
  IL_0006:  ldstr      ":\t"
  IL_000b:  ldarg.1
  IL_000c:  call       string [mscorlib]System.String::Concat(object,
                                                              object,
                                                              object)
  IL_0011:  stloc.0
  IL_0012:  br.s       IL_0014
  IL_0014:  ldloc.0
  IL_0015:  ret
} // end of method Program::'<Main>b__2'
```

2. **步骤 2**：CLR 会将步骤 1 中创建的`MulticastDelegate`实例传递给`Zip`方法，该方法在内部执行一些基本检查后返回`ZipIterator<TFirst, TSecond, TResult>`实例。`ZipIterator<TFirst, TSecond, TResult>`实例将持有`first`列表、`second`列表以及`resultSelector`（即步骤 1 中创建的`MulticastDelegate`实例），如图 12-29 所示。

![images](img/9781430248606_Fig12-29.jpg)

**图 12-29.** `Zip`方法的操作细节

3. **步骤 3**：由于此`Zip`扩展方法使用延迟执行模式，当 CLR 执行`ToList`方法时，它会遍历`ZipIterator`枚举器。在`ZipIterator`枚举器内部，CLR 会遍历每个列表，并从每个列表中获取`Current`项。然后将该`Current`项作为输入传递给`resultSelector`这个`Func`。

4. **步骤 4**：然后，`resultSelector`将把每个提供的项组合成一个单项（例如，来自`firstList`的`1`和来自`secondList`的`One`组合为`1: One`）并返回。这个过程会持续到两个列表都遍历完毕。

在此迭代过程中，如果其中一个列表的元素个数少于另一个列表，则该方法只返回两个列表中等数量的项。例如，如果列表 A 包含`{A1, B1, C1, D1}`项，而列表 B 包含`{A2, B2, C2}`项，则结果将基于组合逻辑（`+`）处理，得到结果`{A1A2, B1B2, C1C2}`。列表 A 中的`D1`将被舍弃。`Zip`扩展方法的实现如代码清单 12-87 所示。

**代码清单 12-87.** `Zip`扩展方法的实现

```csharp
private static IEnumerable<TResult> ZipIterator<TFirst, TSecond, TResult>(
    IEnumerable<TFirst> first,
    IEnumerable<TSecond> second,
    Func<TFirst, TSecond, TResult> resultSelector)
{
    using (IEnumerator<TFirst> iteratorVariable0 = first.GetEnumerator())
    {
        using (IEnumerator<TSecond> iteratorVariable1 = second.GetEnumerator())
        {
            while (iteratorVariable0.MoveNext() &&
                   iteratorVariable1.MoveNext())
            {
                yield return resultSelector(
                    iteratorVariable0.Current,
                    iteratorVariable1.Current);
            }
        }
    }
}
```

## 小结

在本章中，我们学习了 C#中的 LINQ，以及`Enumerable`类为 LINQ 提供的各种扩展方法。本章讨论的所有方法都基于查询语法进行了委托。通过检查每个扩展方法的内部操作，我们对这些方法有了更深入的理解，这将帮助您更高效地使用它们。下一章将讨论异常管理。

## 第 13 章

![images](img/3squ.jpg)

## 异常管理

本章将讨论.NET 中使用 C#的异常和异常处理。本章从异常的定义开始，然后通过讨论方法描述表中的异常处理信息以及 CLR 如何使用这些信息来管理异常，解释 CLR 如何在.NET 中管理异常。接着，我将通过检查.NET 中的受保护块以及 throw 和 rethrow 语句来讨论.NET 中的异常处理。然后，本章通过讨论 CLR 如何使用 throw 语句以及异常匹配在整个方法调用链中管理异常，来探讨堆栈覆盖问题。


## 什么是异常？

程序由一系列指令组成，这些指令用于基于给定数据（如有）执行特定操作，以产生预期的操作结果。如果在执行过程中，指令无法根据提供的数据完成操作，则会针对该操作引发错误或异常，以告知用户这种意外行为。系统可能因多种情况而对操作引发异常。在系统中，应当有恰当的机制来处理这种意外行为。在进一步探讨之前，我们先来看一下代码清单 13-1 中的示例，以便更好地理解.NET 应用程序中异常的概念。

***代码清单 13-1.** 除法操作示例*

```csharp
using System;

namespace Ch13
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 10, b = 5;
            Division div = new Division();
            Console.WriteLine("{0}/{1}={2}", a, b, div.Divide(a, b));
        }

        public class Division
        {
            public int Divide(int a, int b)
            {
                return a / b;
            }
        }
    }
}
```

代码清单 13-1 中的程序根据通过参数`a`、`b`传递的数据执行除法操作。例如，若`a = 10`且`b = 5`，则操作结果为 2，依此类推。我们使用表 13-1 中给出的值集来测试代码清单 13-1。

![images](img/tab_13_1.jpg)

该程序对于值`(10, 5)`和`(100, 50)`将正常运行。当程序使用`(100, 0)`作为输入执行除法操作时，它将无法工作，因为任何数除以零的结果都是无穷大。因此，在运行时，CLR 无法将无穷大作为结果处理，从而会引发一个通知，说明这种意外行为的原因。这种行为被称为类型的*异常行为*，从.NET 的角度来看，这就是一个*异常*。例如，当你使用`(100, 0)`作为输入运行代码清单 13-1 中的除法程序时，CLR 会生成一个错误通知来描述除法程序的意外行为，如图 13-1 所示。

![images](img/9781430248606_Fig13-01.jpg)

***图 13-1.** 代码清单 13-1 中除法程序发生异常的示例*

因此，*已处理*或*未处理*的异常类型是定义.NET 程序中异常或意外行为的关键概念，如图 13-1 所示。当 CLR 使用值 100 和 0 执行代码清单 13-1 中的除法程序时，它无法处理该操作，并显示有关此意外行为的详细信息，让用户了解程序的意外行为。

在.NET 中，使用异常处理机制来管理应用程序的意外行为。该机制基于一个简单的规则，例如，将相关代码标记为受保护块，并定义与受保护块关联的一些处理程序，当受保护块引发任何意外行为时，这些处理程序将被激活（即处理程序块将处理应用程序的任何意外行为）。可以使用`try`语句声明受保护块，并使用`catch`和`finally`语句声明处理程序块。

当实例化一个异常实例时，它包含与该异常相关的信息。在运行时，CLR 将程序控制权从引发异常的位置转移到程序中最匹配所实例化异常对象类型的适当处理程序块。CLR 执行匹配的处理程序块。如果 CLR 在方法中找不到任何匹配的处理程序块，程序控制权将移回该方法的调用者，以查找相关的处理程序块。它会沿着方法链一直向上搜索，直到最顶层。如果仍未找到处理程序块，CLR 会将该异常记录到 Windows 日志中（可通过事件查看器查看）。它会将程序控制权交给 Windows 错误报告，该报告也会将其写入 Windows 日志。

### 异常与.NET 框架

在.NET 中，`Exception`类定义在`mscorlib.dll`程序集的`System`命名空间中，如图 13-2 所示。

![images](img/9781430248606_Fig13-02.jpg)

***图 13-2.** mscorlib.dll 程序集中的 System.Exception 类*

`Exception`类具有以下定义：

```csharp
public class Exception : ISerializable, _Exception
{
    public Exception()                                                    {}
    public Exception(string message)                                      {}
    protected Exception(SerializationInfo info, StreamingContext context) {}
    public Exception(string message, Exception innerException)            {}
    public virtual Exception GetBaseException()                           {}
    public virtual void
        GetObjectData(SerializationInfo info, StreamingContext context)   {}
    public Type GetType()                                                 {}
    public override string ToString()                                     {}
    public virtual IDictionary Data                                       {}
    public virtual string HelpLink                                        {}
    public Exception InnerException                                       {}
    public virtual string Message                                         {}
    public virtual string Source                                          {}
    public virtual string StackTrace                                      {}
    public MethodBase TargetSite                                          {}
}
```

`System.Exception`是所有其他`Exception`类的基类，例如`DivisionByZeroException`或`NullReferenceException`。`Exception`类的定义表明，它通过`ISerializable`和`_Exception`接口（在`mscorlib.dll`的`System.Runtime.InteropService`命名空间中定义）实现，并继承自`System.Object`（正如.NET 中的所有类一样）。`_Exception`接口包含了`Exception`类的大部分重要属性，下一节将对此进行讨论。


### `_Exception` 接口

让我们来看一下 `_Exception` 接口，如代码清单 13-2 所示，该接口通过 `ildasm.exe` 从 `mscorlib.dll` 中提取。

代码清单 13-2. `_Exception` 接口的定义

```
.class public interface abstract auto ansi _Exception
{
    /* 代码已省略 */
    /* _Exception 接口中定义的属性 */
    .property instance string HelpLink                                             {}
    .property instance class System.Exception InnerException                       {}
    .property instance string Message                                              {}
    .property instance string Source                                               {}
    .property instance string StackTrace                                           {}
    .property instance class System.Reflection.MethodBase TargetSite               {}
}
```

`System.Exception` 类有几个重要的属性，用于在 CLR 引发异常时管理异常详细信息。在表 13-2 中，这些属性展示了 CLR 存储这些属性以管理异常的位置。

![images](img/tab_13_2.jpg)

表 13-2 演示了 `_message`、`_stackTraceString`、`_remoteStackTraceString`、`_helpURL`、`_source`、`_innerException`、`_exceptionMethod` 和 `_data` 是 `Exception` 类的内部字段，CLR 使用这些字段在引发异常时封装所有与异常相关的信息。

### C# 编译器在编译时如何处理异常

在 C# 程序的编译期间，C# 编译器会为程序中类的每个方法创建一个“方法状态描述”表。在“方法状态描述”表中，编译器会设置一个空条目或一个“异常处理信息块”的数组块（具体取决于代码中是否存在 `try...catch` 块），并且“方法状态描述”表中的每个方法都将与该类的“方法”表相关联。图 13-3 演示了“方法”表、“方法状态描述”表以及“异常处理信息块”或“异常条目”之间的关联。

![images](img/9781430248606_Fig13-03.jpg)

图 13-3. C# 编译器处理异常对象的过程

图 13-3 演示了 C# 编译器如何将异常处理信息（如果方法中的代码块已使用 `try...catch` 进行保护）包含在“方法状态描述”表中，并关联到类的方法。在“方法状态描述”表中，会存在一个空条目或一个异常条目数组。这些条目中的每一项（异常条目）都包含有关受保护块、保护块或 `try` 块、关联的筛选器及其处理程序（例如 `catch` 处理程序、`filter` 处理程序、`finally` 处理程序或 `fault` 处理程序）的信息。

在 .NET 中，类型的每个方法（类）可能都有一个异常条目（如果代码中存在 `try...catch` 块；如果代码中没有定义 `try...catch` 块，则没有条目），该条目将包含有关该方法的异常处理信息。`protected` 或 `guarded` 块使用 `trystart` 和 `trylength` 属性定义，而筛选器/处理程序块使用 `handlerstart` 和 `handlerlength` 定义。表 13-3 展示了处理程序数据结构的定义以及程序中不同的异常处理程序区域。

![images](img/tab_13_3.jpg)

下一节将探讨 CLR 如何在运行时处理异常。

### 探索运行时的异常详细信息

让我们进行一些研究，以确定 C# 编译器如何生成并使用“方法状态描述”表来存储程序中使用的异常处理信息。你可以使用 `windbg.exe` 来探索代码清单 13-3 中代码所用方法的异常处理信息。

代码清单 13-3. 演示类中方法描述表信息的示例

```
using System;

namespace Ch13
{
    class MainClass
    {
        static void Main(string[] args)
        {
            ExceptionInMethodStateDescription exInMSD =
                new ExceptionInMethodStateDescription();
            exInMSD.MethodOne();
            exInMSD.MethodTwo();
            exInMSD.MethodThree();
        }
    }

    public class ExceptionInMethodStateDescription
    {
        public void MethodOne()
        {
            try                                                                     {}
            catch (IndexOutOfRangeException indexOutOfRangeException)               {}
        }
        public void MethodTwo()
        {
            try                                                                     {}
            catch (ArgumentException argumentException)                             {}
        }
        public void MethodThree()
        {
            try                                                                     {}
            catch (Exception exception)                                             {}
        }
    }
}
```

当 C# 编译器编译代码清单 13-3 中的代码时，`MainClass` 和 `ExceptionInMethodStateDescription` 类将各自拥有一个“方法”表。`MainClass` 的“方法”表将包含 `MainClass` 的“方法描述”表信息，`ExceptionInMethodStateDescription` 类也是如此。“方法描述”表中的方法数量取决于类中定义的方法数量。对于代码清单 13-3 中演示的代码，可以使用类中“方法描述”表中的每个方法来确定关联的异常处理信息。

让我们使用 `windbg.exe` 调试可执行文件（由代码清单 13-3 生成），以探索 C# 编译器在编译时定义的异常处理信息。

由代码清单 13-3 生成的可执行文件（`Ch13.exe`）可以在 `windbg.exe` 中使用，以确定有关“方法”表和方法描述的相关信息，并找出异常处理信息如何存储到可执行程序（例如 `Ch13.exe`）的方法描述表中。当你使用 `windbg.exe` 运行该可执行程序时，你将找到以下信息。

1. 从可执行文件中提取 `MainClass` 和 `ExceptionInMethodStateDescription` 类的“方法表”地址。
2. 使用步骤 1 中提取的“方法表”地址信息，提取类型中定义的每个方法的“方法描述表”信息。
3. 使用步骤 2 中检索到的“方法描述地址”，检索与代码清单 13-3 中所用类中每个方法关联的异常处理信息（如果有的话）。

让我们使用 `windbg.exe` 程序调试可执行文件。

*步骤 1*：使用 `windbg.exe` 中的 `Name2EE` 命令提取 `MainClass` 和 `ExceptionInMethodStateDescription` 的 `MethodTable` 地址。

```
!Name2EE Ch13.exe Ch13.MainClass
!Name2EE Ch13.exe Ch13.ExceptionInMethodStateDescription
```

```markdown
以下命令将返回此处显示的 `MainClass` 和 `ExceptionInMethodStateDescription` 类的 `MethodTable` 地址信息（在本地运行时输出可能有所不同）：

```
Module:         00142e9c
Assembly:       Ch13.exe
Token:          02000003
MethodTable:    00143834
EEClass:        0014145c
Name:           Ch13.MainClass

Module:         00142e9c
Assembly:       Ch13.exe
Token:          02000003
MethodTable:    001438b8
EEClass:        001414c8
Name:           Ch13.ExceptionInMethodStateDescription
```

`MainClass` 的 `MethodTable` 地址是 `00143834`，而 `001438b8` 是 `ExceptionInMethodStateDescription` 类的地址，在步骤 2 中用于确定 `MainClass` 和 `ExceptionInMethodStateDescription` 类关联的 `Method Description` 表信息。

> *2. 步骤 2*：使用步骤 1 中的 `MethodTable` 地址，通过 `windbg.exe` 中的 `dumpmt` 命令获取 `MainClass` 和 `ExceptionInMethodStateDescription` 类的 `Method Description` 表信息。可以使用 `00143834` 作为 `MainClass` 的 `MethodTable` 地址，来确定 `MainClass` 中定义的每个方法的 Method Description 表（在本地运行时输出可能有所不同）。

```
!dumpmt -MD 00143834
EEClass:        0014145c
Module:         00142e9c
Name:           Ch13.MainClass
mdToken:        02000003
File:           J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch13\bin\Debug\Ch13.exe
BaseSize:               0xc
ComponentSize:          0x0
Slots in VTable:        6
Number of IFaces in IFaceMap: 0
--------------------------------------
MethodDesc Table
Entry           MethodDesc      JIT     Name
54efa7e0        54cd4934        PreJIT   System.Object.ToString()
54efe2e0        54cd493c        PreJIT   System.Object.Equals(System.Object)
54efe1f0        54cd495c        PreJIT   System.Object.GetHashCode()
54f81600        54cd4970        PreJIT   System.Object.Finalize()
0014c015        0014382c        NONE     Ch13.MainClass..ctor()
002a0070        00143820        JIT      Ch13.MainClass.Main(System.String[])
```

该输出显示 `MethodDesc Table` 地址 `00143820` 对应 `MainClass` 类的 `Main` 方法，依此类推。

此外，可以使用 `001438b8` 作为 `ExceptionInMethodStateDescription` 类的 `MethodTable` 地址，来确定 `ExceptionInMethodStateDescription` 类中定义的每个方法的 Method Description 表（在本地运行时输出可能有所不同）。

```
!dumpmt -MD 001438b8
EEClass:        001414c8
Module:         00142e9c
Name:           Ch13.ExceptionInMethodStateDescription
mdToken:        02000004
File:           J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch13\bin\Debug\Ch13.exe
BaseSize:               0xc
ComponentSize:          0x0
Slots in VTable:        8
Number of IFaces in IFaceMap: 0
--------------------------------------
MethodDesc Table
Entry       MethodDesc  JIT       Name
54efa7e0    54cd4934    PreJIT    System.Object.ToString()
54efe2e0    54cd493c    PreJIT    System.Object.Equals(System.Object)
54efe1f0    54cd495c    PreJIT    System.Object.GetHashCode()
54f81600    54cd4970    PreJIT    System.Object.Finalize()
002a00f0    001438b0    JIT       Ch13.ExceptionInMethodStateDescription..ctor()
002a0130    0014388c    JIT       Ch13.ExceptionInMethodStateDescription.MethodOne()
002a01a0    00143898    JIT       Ch13.ExceptionInMethodStateDescription.MethodTwo()
002a0210    001438a4    JIT       Ch13.ExceptionInMethodStateDescription.MethodThree()
```

输出显示，对于 `ExceptionInMethodStateDescription` 类，`MethodOne`、`MethodTwo` 和 `MethodThree` 的 Method Description 表地址分别为 `0014388c`、`00143898` 和 `001438a4`，这些地址将在步骤 3 中用于确定 `ExceptionInMethodStateDescription` 类的每个方法关联的异常处理信息。

> *3. 步骤 3*：使用相应的方法描述表地址，获取与 `MainClass` 和 `ExceptionInMethodStateDescription` 类关联的每个方法的异常处理块信息。例如，`00143820` 是 `MainClass` 的 `Main` 方法的 Method Description 表地址，如步骤 2 中获取的那样。

`!EHInfo 00143820`

`EHInfo` 命令将返回 `MainClass` 类的 `Main` 方法的异常处理块信息，如图 图 13-4 所示。

![images](img/9781430248606_Fig13-04.jpg)

***图 13-4.** MainClass 中 Main 方法的异常处理信息*

图 13-4 显示，在 `Main` 方法中，C# 编译器在编译时没有关联任何异常处理块信息，如 清单 13-3 所示。`MainClass` 中的 `Main` 方法没有定义任何异常处理代码（`try...catch` 块）。对于 `ExceptionInMethodStateDescription` 类，`0014388c`、`00143898` 和 `001438a4` 分别是步骤 2 中获取的 `MethodOne`、`MethodTwo` 和 `MethodThree` 的地址。

```
!EHInfo 0014388c
!EHInfo 00143898
!EHInfo 001438a4
```

`EHInfo` 命令将返回 `ExceptionInMethodStateDescription` 类的 `MethodOne`、`MethodTwo` 和 `MethodThree` 的异常处理块信息，如图 图 13-5 所示。

![images](img/9781430248606_Fig13-05.jpg)

***图 13-5.** ExceptionInMethodStateDescription 类的 MethodOne、MethodTwo 和 MethodThree 的异常处理信息*

图 13-5 展示了 C# 编译器为 `ExceptionInMethodStateDescription` 类添加的异常处理信息：`MethodOne` 的异常类型为 `IndexOutOfRangeException`，`MethodTwo` 的异常类型为 `ArgumentException`，`MethodThree` 的异常类型为 `Exception`。

在 .NET 应用程序中，如果为类的某个方法定义了异常处理块，C# 编译器会为该类中定义的每个方法添加异常处理信息块，如图 图 13-6 所示。该图展示了 `MainClass` 和 `ExceptionInMethodStateDescription` 类的每个方法均关联了其内部的异常处理信息。

![images](img/9781430248606_Fig13-06.jpg)

***图 13-6.** MainClass 和 ExceptionInMethodStateDescription 类的异常处理信息*
```

## .NET 中的异常处理

当程序中发生异常时，CLR 将通过以下三种方式之一处理该异常：

> *   它会搜索与方法关联的异常处理信息数组（如果存在），以确定相关的 `catch` 块或处理程序块。如果 CLR 在当前方法中找到匹配的处理块，则会执行该处理块中的代码。
> *   否则，它会继续向上层调用方法搜索相关的处理程序块，依此类推。
> *   最后，如果 CLR 在程序中未找到任何匹配的异常处理块，则会将异常中包含的堆栈跟踪信息记录到 Windows 日志中，并中止程序，如图 13-7 所示。如果在 `MethodA` 中发生异常，CLR 将从 `MethodA` 开始搜索异常处理信息，并继续向 `MethodB`、`MethodC` 搜索，直到找到任何信息。如果找到异常处理块，则执行并返回；否则将异常信息作为未处理异常转储到 Windows 日志中。

![images](img/9781430248606_Fig13-07.jpg)

***图 13-7.** 从方法状态到方法状态搜索异常处理信息*

到目前为止，我们已经了解了 CLR 在异常发生位置处理程序异常的方式。在很多情况下，你可能不希望在处理异常的位置进行处理，而是希望将该异常信息传回给该方法的调用方。图 13-8 展示了当方法调用序列（`MethodA` 调用 `MethodB`，`MethodB` 调用 `MethodC`）发生时的情况。

![images](img/9781430248606_Fig13-08.jpg)

***图 13-8.** 异常发生时的方法调用冒泡*

让我们修改代码清单 13-1 中的代码以实现以下两种方式：

> *   异常由方法自身处理。
> *   异常由 CLR 处理。

因此，修改后的除法程序的第一个版本将使用异常处理块自行处理异常，而第二个版本则不自行处理异常，而是让应用程序或 Windows 来处理异常，如代码清单 13-4 所示。

***代码清单 13-4.** 异常处理的第一种版本*

```
/* First version of the Exception handling */
using System;

namespace Ch13
{
    class MainClass
    {
        static void Main(string[] args)
        {
            Division div = new Division();
            div.Divide(100, 0);
        }
    }
    public class Division
    {
        public int Divide(int a,
            int b)
        {
            try
            {
                return a / b;
            }
            /* Exception is handled in here by catching all the exception. */
            catch (Exception exception)
            {
                Console.WriteLine(
                    exception.StackTrace);
                return -1;
            }
        }
    }
}
```

以下是异常处理的第二种版本：

```
using System;

namespace Ch13
{
    class MainClass
    {
        static void Main(string[] args)
        {
            Division div = new Division();
            div.Divide(100, 0);
        }
    }

    public class Division
    {
        public int Divide(int a,
            int b)
        {
            return a / b;
        }
    }
}
```

编译代码清单 13-4 中的第一个版本程序时，C# 编译器会为 `Division` 类的 `Divide` 方法的 `Method State Description` 表创建一个异常条目。在执行该第一个版本程序时，如果 `Divide` 方法中发生任何异常，CLR 将搜索该方法的 `Method State Description` 表以确定异常处理程序块信息（如果存在）。然后执行该处理块，通过访问异常对象显示异常的 `StackTrace` 信息，并返回并结束程序执行，如图 13-9 所示。

![images](img/9781430248606_Fig13-09.jpg)

***图 13-9.** 由程序自身处理的异常*

对于代码清单 13-4 中的第二个版本程序，编译器不会为 `Division` 类的 `Divide` 方法的 `Method State Description` 表创建任何 `ExceptionEntry`（它会为异常处理创建一个空数组）。该方法没有定义任何异常处理程序。在执行该第二个版本程序时，如果发生任何异常，CLR 将搜索该方法的 `Method State Description` 表，但找不到与之关联的异常处理程序。于是该程序会崩溃，并让 Windows 通过将异常信息写入事件查看器来处理该异常，如图 13-10 所示。

![images](img/9781430248606_Fig13-10.jpg)

***图 13-10.** 事件查看器中的 Windows 日志*

从图 13-10 可以看到，CLR 将异常详细信息写入了 Windows 日志，同时 Windows 错误报告也通过将异常详细信息写入 Windows 日志来对其进行处理。

### 异常处理与冒泡传播

如图 13-8 所示，`CLR`会沿着方法链逐一搜索每个方法，以找到匹配的异常处理块。如果找到，则执行该块；否则继续向上搜索。代码清单 13-5 给出了一个这方面的示例。

**代码清单 13-5.** 薪资计算示例

```csharp
using System;

namespace Ch13
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                Salary salary = new Salary();
                salary.CalculateSalary(10, 0);
            }
            catch (Exception exception)
            {
                Console.WriteLine("An error occured.");
            }
        }
    }

    public class Salary
    {
        public int CalculateSalary(int week, int rate)
        {
            try
            {
                Calculator calculator = new Calculator();
                return week * calculator.Divide(week, rate);
            }
            catch (DivideByZeroException divideByZeroException)
            {
                throw;
            }
        }
    }

    public class Calculator
    {
        public int Divide(int a, int b)
        {
            try
            {
                return a / b;
            }
            catch
            {
                throw;
            }
        }
    }
}
```

在代码清单 13-5 中，`Calculator`类和`Salary`类中定义的各个处理块处理异常的方式是：将异常详情从`Divide`方法返回到`Salary`类的`CalculateSalary`方法，最终再返回到`Program`类的`Main`方法。这一整套概念称为**冒泡传播**（*bubble up*），即异常一直向上返回到引发异常所在方法的调用方。图 13-11 展示了在运行代码清单 13-5 中的代码时，利用运行时提取的堆栈跟踪信息所体现的冒泡传播概念。

![images](img/9781430248606_Fig13-11.jpg)

**图 13-11.** 异常冒泡传播

当代码清单 13-5 中`Calculator`类的`Divide`方法发生异常时，`CLR`会生成一个`DivideByZeroException`类型的实例，其详细信息如图 13-11 所示。然后，`CLR`将该异常详情回传给`Salary`类的`CalculateSalary`方法。`CLR`会修改`StackTrace`，将来自`Divide`方法的`DivideByZeroException`异常对象所携带的信息合并进来，并将此信息回传给`Program`类的`Main`方法。`CLR`会修改异常对象的`StackTrace`，以捕获关于该异常的最新信息，并像定义了处理块一样处理该异常。

`CLR`执行代码清单 13-5 中的程序时，程序指针会移入`Calculator`类的`Divide`方法。一旦引发异常，`CLR`就会将该异常一直向上冒泡传播到`Program`类的`Main`方法，这一点可以通过使用`windbg.exe`查看该调用的堆栈跟踪来证实，如下所示：

```text
0:000> !clrstack -a
OS Thread Id: 0xd08 (0)
Child SP IP       Call Site
0039ee08 00400295 Ch13.Calculator.Divide(Int32, Int32) [J:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch13\Program.cs @ 40]
    PARAMETERS:
        this (0x0039ee10)       = 0x0153b688
        a (0x0039ee0c)          = 0x0000000a
        b (0x0039ee3c)          = 0x00000000
    LOCALS:
        0x0039ee08              = 0x00000000

0039ee40 004001d4 Ch13.Salary.CalculateSalary(Int32, Int32) [J:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch13\Program.cs @ 28]
    PARAMETERS:
        this (0x0039ee60)       = 0x0153b67c
        week (0x0039ee5c)       = 0x0000000a
        rate (0x0039ee8c)       = 0x00000000
    LOCALS:
        0x0039ee4c              = 0x0153b688
        0x0039ee48              = 0x00000000
        0x0039ee58              = 0x00000000

0039ee90 004000d7 Ch13.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch13\Program.cs @ 12]
    PARAMETERS:
        args (0x0039eea0)      = 0x0153b63c
    LOCALS:
        0x0039ee9c             = 0x0153b67c
        0x0039ee98             = 0x00000000

0039f0fc 5a8a21db [GCFrame: 0039f0fc]
```

上述`windbg.exe`输出展示了`CLR`执行代码清单 13-5 中程序时的堆栈信息。每个方法的堆栈依次叠放，例如`CalculateSalary`位于`Main`方法之上，`Divide`位于`CalculateSalary`方法之上。如果发生任何异常（例如在`Divide`方法中），`CLR`会先在该方法中搜索异常处理信息；如果找不到，就会按堆栈叠放顺序继续搜索`CalculateSalary`，最后搜索`Main`。图 13-12 演示了在`Calculator`类的`Divide`方法发生异常后，异常搜索与冒泡传播的过程。

![images](img/9781430248606_Fig13-12.jpg)

**图 13-12.** 代码中异常冒泡传播的示例

图 13-12 表明，程序指针已经从`Calculator`类的`Divide`方法返回到了`Program`类的`Main`方法的异常处理程序部分。

## 受保护块

使用 `try` 关键字声明受保护块（或称防护块）；处理程序块则通过 `catch` 或 `finally` 关键字定义。`catch` 块使用 `catch` 关键字声明，用于指定该子句将要处理的异常对象类型以及处理程序代码本身。`finally` 块使用 `finally` 关键字声明。通过 `try`、`catch` 和 `finally` 这些语句，你可以处理 .NET 应用程序中任何程序的所有异常行为。在 .NET 程序中使用 `try...catch` 语句的一般结构如图 13-13 所示。

![images](img/9781430248606_Fig13-13.jpg)

***图 13-13.** 类中定义的处理程序块与受保护块*

从图 13-13 可以看出，受保护块通过 `try` 块定义，而 `handler` 块则通过 `catch` 和 `finally` 块定义。清单 13-6 展示了 `protected` 和 `handler` 块的声明示例。

***清单 13-6.** .NET 中 try.catch.finally 的示例*

```
using System;

namespace Ch13
{
    class MainClass
    {
        static void Main(string[] args)
        {
            ExampleOfExceptionUsage eeu = new ExampleOfExceptionUsage();
        }
    }

    public class ExampleOfExceptionUsage
    {
        public void DoSomething()
        {
            try
            {
                /* Do some operation */
            }

            catch (ArgumentException argumentException)
            {
                /* handle ArgumentException exception */
            }

            catch (IndexOutOfRangeException indexOutOfRangeException)
            {
                /* handle IndexOutOfRangeException */
            }

            catch (Exception exception)
            {
                /* handle exception in general in here if ArgumentException
                 * and IndexOutOfRangeException did not occurred. */
            }

            finally
            {
                Console.WriteLine("It will execute all the time");
            }
        }
    }
}
```

在清单 13-6 的代码中，`try` 块是需要放置整个操作块的地方，它负责执行方法的实际功能操作。这里被称为受保护块或防护块。在受保护块中，如果发生参数未提供、数组索引超出范围或任何其他类型的意外行为，程序将使用 `catch` 块或 `finally` 块（称为处理程序块）来处理该意外行为。然而，无论方法中是否引发异常行为，`finally` 块都会执行。为了解释清单 13-6 中的代码如何工作，让我们看看清单 13-7 中的反编译 IL 代码，该代码是使用 `ildasm.exe` 从清单 13-6 生成的可执行文件中提取的。

***清单 13-7.** 清单 13-6 中定义的 DoSomething 方法的 IL 代码*

```
.method public hidebysig instance void  DoSomething() cil managed
{
  // Code size       39 (0x27)
  .maxstack  1
  .locals init (
    [0] class [mscorlib]System.ArgumentException
              argumentException,
    [1] class [mscorlib]System.IndexOutOfRangeException
              indexOutOfRangeException,
    [2] class [mscorlib]System.Exception
              exception)
  IL_0000:  nop
  .try
  {
    .try
    {
      IL_0001:  nop
      IL_0002:  nop
      IL_0003:  leave.s    IL_0014
    }  // end .try
    catch [mscorlib]System.ArgumentException
    {
      IL_0005:  stloc.0
      IL_0006:  nop
      IL_0007:  nop
      IL_0008:  leave.s    IL_0014
    }  // end handler
    catch [mscorlib]System.IndexOutOfRangeException
    {
      IL_000a:  stloc.1
      IL_000b:  nop
      IL_000c:  nop
      IL_000d:  leave.s    IL_0014
    }  // end handler
    catch [mscorlib]System.Exception
    {
      IL_000f:  stloc.2
      IL_0010:  nop
      IL_0011:  nop
      IL_0012:  leave.s    IL_0014
    }  // end handler
    IL_0014:  nop
    IL_0015:  leave.s    IL_0025
  }  // end .try

  finally
  {
    IL_0017:  nop
    IL_0018:  ldstr      "It will execute all the time"
    IL_001d:  call       void [mscorlib]System.Console::WriteLine(string)
    IL_0022:  nop
    IL_0023:  nop
    IL_0024:  endfinally
  }  // end handler

  IL_0025:  nop
  IL_0026:  ret
} // end of method ExampleOfExceptionUsage::DoSomething
```

在这个 IL 代码中，可以看到有两个 `try...catch` 块：一个用于内部执行块和异常处理程序块，另一个用于外部的 `try...catch`，该外部块由 `finally` 块执行，无论是否引发异常。让我们仔细分析代码，以真正理解这个 IL 代码中发生了什么。

当程序中未发生意外行为时，CLR 将按如下描述执行 IL 代码：

> *   程序将从标签 `IL_0000` 开始执行 IL 指令，一直执行到 `IL_0003`，在那里它会找到指令 `leave.s IL_0014`，该指令会将程序控制权转移到标签 `IL_0014`，同时也会寻找周围的 `finally` 块。由于没有找到，它会将程序控制权转移到 `IL_0014` 标签。
> *   程序控制权将进入 `IL_0014`，然后继续到 `IL_0015`，在那里它会找到指令 `leave.s IL_0025`。在执行 `leave.s IL_0025` 指令时，它会尝试判断是否存在匹配的 `finally` 块。在此例中存在一个，因此它会先执行该 `finally` 块，然后将程序指针移动到 `IL_0025` 标签，并从那里继续执行程序。

当程序中发生异常时，CLR 将按如下描述执行上述 IL 代码：

> *   程序将从标签 `IL_0000` 开始执行 IL 指令，一直执行到 `IL_0003`。当执行 `IL_0000` 到 `IL_0003` 的指令时，如果 CLR 引发了任何意外行为，它将实例化一个相关的异常对象，并尝试判断是否存在匹配的处理程序节，该节接受 CLR 试图匹配的异常对象类型。如果存在，程序将转移到该点。例如，如果 CLR 实例化了一个 `ArgumentException` 对象，那么程序指针将移动到 `IL_0005`，并开始执行从该点到 `IL_0008` 的指令。在此位置，CLR 将找到 `leave.s IL_0014` 指令，然后它会查找相关的 `finally` 块来执行，否则将程序控制权转移到 `IL_0014`。或者，如果程序中的异常处理程序节没有定义匹配的异常对象，那么它将执行 `catch (Exception exception)` 处理程序节，并从那里继续执行。
> *   当程序执行完处理程序节后，它将继续执行指令，并找到 `IL_0015: leave.s IL_0025` 指令。这个 `leave.s` 指令会尝试判断是否存在匹配的 `finally` 块，如果存在，则先执行该 `finally` 块，然后将程序指针移动到 `IL_0025`，并从那里继续执行程序。

在这两种情况下，无论异常处理程序的 `finally` 块如何（它无论如何都会执行），CLR 最终都会执行 `IL_0025` 和 `IL_0026` 标签处的指令。

## 引发与重新引发

C# 代码中的 `throw` 语句以及 C# 编译器生成的 `rethrow` IL 指令，在 .NET 应用程序中用于重新引发异常。`throw` 和 `rethrow` 指令可定义如下：

> *   `throw` 指令会引发堆栈上的异常对象。
> *   `rethrow` 指令只能在 `catch` 处理程序的主体内部使用，它会引发该处理程序捕获到的同一个异常。`rethrow` IL 指令不会更改对象中的堆栈跟踪。

到目前为止，所有示例都使用了 CLR 在执行程序时引发的异常，以确定程序运行时未预期的任何异常行为。接下来，我们看看如何使用 `throw` 和 `rethrow` 语句在程序中引发异常，如清单 13-8 和 13-9 所示。

清单 13-8. throw 语句示例

```csharp
using System;

namespace Ch13
{
    class Program
    {
        static void Main(string[] args)
        {
            throw new Exception("An exception object");
            Console.WriteLine("This will never execute.");
        }
    }
}
```

在执行此程序时，CLR 会使用字符串字面量 `An exception object` 创建一个 `Exception` 类型的实例。通过 `throw` 指令，CLR 使用该异常对象引发异常，实例化 `Exception` 类型的一个对象。如果使用 `.NETReflector` 程序检查清单 13-8 中程序的可执行文件生成的以下 IL 代码，你会发现 C# 编译器使用了 `throw` IL 指令来引发异常，如清单 13-9 所示。

清单 13-9. 使用 throw 语句时的 IL 代码

```il
.class private auto ansi beforefieldinit Program
    extends [mscorlib]System.Object
{
    .method public hidebysig specialname rtspecialname instance void
        .ctor() cil managed                                {}

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 8
        L_0000: nop
        L_0001: ldstr "An exception object"
        L_0006: newobj instance void [mscorlib]System.Exception::.ctor(string)

        /* CLR will raise an Exception using the exception instance
         * created in L_0006*/
        L_000b: throw
    }
}
```

在 IL 代码中，标签 `L_000b` 处有 `throw` IL 指令，它将指示程序引发在标签 `L_0006` 处创建的异常实例。另一方面，`rethrow` 不能直接在 C# 代码中使用，也不是 C# 关键字，因为它是 C# 编译器在编译异常处理块的特定 C# 代码模式时生成的 IL 指令，如清单 13-10 所示。

清单 13-10. 除法运算示例

```csharp
using System;

namespace Ch13
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                ExampleOfRethrow();
            }
            catch (Exception exception)
            {
                Console.WriteLine(exception.StackTrace);
            }
        }

        static void ExampleOfRethrow()
        {
            try
            {
                int a = 10, b = 0;
                var result = a / b;
            }
            catch
            {
                throw;
            }
        }
    }
}
```

在清单 13-10 中，你会看到在 `handler` 块中除了捕获异常对象并使用 `throw` 语句让异常由该方法的调用方处理之外，没有做任何其他事情。反编译清单 13-10 可执行文件得到的 IL 代码（如清单 13-11 所示）演示了 C# 编译器如何使用 `rethrow` 指令重新引发现有异常。

清单 13-11. 清单 13-10 代码的 IL 代码

```il
.class private auto ansi beforefieldinit Ch13.Program
       extends [mscorlib]System.Object
{
  .method private hidebysig static void  Main(string[] args) cil managed
  {
    .entrypoint
    // Code size       30 (0x1e)
    .maxstack  1
    .locals init ([0] class [mscorlib]System.Exception exception)
    IL_0000:  nop
    .try
    {
      IL_0001:  nop
      IL_0002:  call       void Ch13.Program::ExampleOfRethrow()
      IL_0007:  nop
      IL_0008:  nop
      IL_0009:  leave.s    IL_001c

    }  // end .try
    catch [mscorlib]System.Exception
    {
      IL_000b:  stloc.0
      IL_000c:  nop
      IL_000d:  ldloc.0
      IL_000e:  callvirt   instance string  
                [mscorlib]System.Exception::get_StackTrace()
      IL_0013:  call void [mscorlib]System.Console::WriteLine(string)
      IL_0018:  nop
      IL_0019:  nop
      IL_001a:  leave.s    IL_001c

    }  // end handler
    IL_001c:  nop
    IL_001d:  ret
  } // end of method Program::Main

  .method private hidebysig static void  ExampleOfRethrow() cil managed
  {
    // Code size       20 (0x14)
    .maxstack  2
    .locals init ([0] int32 a,
             [1] int32 b,
             [2] int32 result)
    IL_0000:  nop
    .try
    {
      IL_0001:  nop
      IL_0002:  ldc.i4.s   10
      IL_0004:  stloc.0
      IL_0005:  ldc.i4.0
      IL_0006:  stloc.1
      IL_0007:  ldloc.0
      IL_0008:  ldloc.1

      /* The CLR does the div operation
       * 1. if successful then it will store the result at position
       * 2 of method stack 2. Or otherwise move the execution in IL_00e */
      IL_0009:  div

      /* It stores the result at position 2 of method stack */
      IL_000a:  stloc.2

      IL_000b:  nop
      IL_000c:  leave.s    IL_0012

    }  // end .try
    catch [mscorlib]System.Object
    {
      /* If any exception raised by the CLR while doing the div operation
       * it creates an Exception (Or relevant type) object with the
       * exception details on the Heap and put that exception object
       * reference on top of the Evaluation Stack. Following pop
       * instruction loads that exception object from the Evaluation Stack and
       * rethrow it in IL_0010*/
      IL_000e:  pop

      IL_000f:  nop

      /* This rethrow instruction does not reset the stack trace of
       * the original exception object*/
      IL_0010:  rethrow

    }  // end handler
    IL_0012:  nop
    IL_0013:  ret
  } // end of method Program::ExampleOfRethrow

  .method public hidebysig specialname rtspecialname
          instance void  .ctor() cil managed
  {
    /* code removed */
  } // end of method Program::.ctor

} // end of class Ch13.Program
```

从这段 IL 代码中，`IL_0010: rethrow` 指令将重新引发当前异常，而不更改异常对象的起始点。`throw` 语句的另一种用法如清单 13-12 中的代码所示。

清单 13-12. 除法运算示例

```csharp
using System;

namespace Ch13
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            { ExampleOfRethrow(); }
```

```csharp
            catch (Exception exception)
            { Console.WriteLine(exception.StackTrace); }
        }

        static void ExampleOfRethrow()
        {
            try
            {
                int a = 10, b = 0;
                var result = a / b;
            }
            catch (Exception ex) { throw; }
        }
    }
}
```

在此示例中，`ExampleOfRethrow` 方法执行除法运算，并使用 `catch` 块处理意外行为以保护代码。该 `catch` 块将接收一个 `Exception` 类型的异常对象。在 `catch` 块中，我使用了 `throw` 语句，它会重新引发 CLR 在运行时创建的原始异常实例，而不会改变异常的起始点。让我们分析一下通过 `ildasm.exe` 从清单 13-12 生成的清单 13-13 中的 IL 代码。

## 清单 13-13. IL 代码中的 throw 示例

```il
.class private auto ansi beforefieldinit Ch13.Program
       extends [mscorlib]System.Object
{
  .method private hidebysig static void  Main(string[] args) cil managed
  {
    .entrypoint
    // Code size       30 (0x1e)
    .maxstack  1
    .locals init ([0] class [mscorlib]System.Exception exception)
    IL_0000:  nop
    .try
    {
      IL_0001:  nop
      IL_0002:  call       void Ch13.Program::ExampleOfRethrow()
      IL_0007:  nop
      IL_0008:  nop
      IL_0009:  leave.s    IL_001c

    }  // end .try
    catch [mscorlib]System.Exception
    {
      IL_000b:  stloc.0
      IL_000c:  nop
      IL_000d:  ldloc.0
      IL_000e:  callvirt   instance string
                [mscorlib]System.Exception::get_StackTrace()
      IL_0013:  call       void [mscorlib]System.Console::WriteLine(string)
      IL_0018:  nop
      IL_0019:  nop
      IL_001a:  leave.s    IL_001c

    }  // end handler
    IL_001c:  nop
    IL_001d:  ret
  } // end of method Program::Main

  .method private hidebysig static void  ExampleOfRethrow() cil managed
  {
    // Code size       20 (0x14)
    .maxstack  2
    .locals init ([0] int32 a,
             [1] int32 b,
             [2] int32 result,
             [3] class [mscorlib]System.Exception ex)
    IL_0000:  nop
    .try
    {
      IL_0001:  nop
      IL_0002:  ldc.i4.s   10
      IL_0004:  stloc.0
      IL_0005:  ldc.i4.0
      IL_0006:  stloc.1
      IL_0007:  ldloc.0
      IL_0008:  ldloc.1

      /*  CLR 执行除法操作：
       * 1. 如果成功，将结果存储在计算栈的顶部
       * 2. 否则，将执行跳转到 IL_000e */
      IL_0009:  div

      /* 如果除法操作成功，将除法的输出从计算栈中弹出，
       * 并存储到 result（该方法栈的局部变量区位置 2）。*/
      IL_000a:  stloc.2
      IL_000b:  nop
      IL_000c:  leave.s    IL_0012

    }  // end .try
    catch [mscorlib]System.Exception
    {
      IL_000e:  stloc.3
      IL_000f:  nop

      /* 如果 CLR 在执行除法操作时引发任何异常，
       * 它会在堆上创建一个包含异常详细信息的异常对象（或相关类型），
       * 然后在 IL_0010 处重新抛出原始异常（不重置原始堆栈跟踪）。*/
      IL_0010:  rethrow

    }  // end handler
    IL_0012:  nop
    IL_0013:  ret
  } // end of method Program::ExampleOfRethrow

  .method public hidebysig specialname rtspecialname
          instance void  .ctor() cil managed
  {
    /* 代码已省略 */
  } // end of method Program::.ctor
} // end of class Ch13.Program
```

CLR 将按如下方式执行 IL 代码：

1. 步骤 1：程序将从 `Main` 方法的 `IL_0002` 调用 `ExampleOfRethrow` 方法，然后程序将转到 `ExampleOfRethrow` 方法并继续从那里执行指令。
2. 步骤 2：如果 `ExampleOfRethrow` 方法中一切正常，CLR 将 `div` 结果存储在 `IL_000a` 中，并从该方法返回到 `Main` 方法以完成程序的执行。
3. 步骤 3：如果 `IL_0009` 的执行不正常，CLR 将在堆上实例化一个相关的异常对象，并将该异常引用放在计算栈的顶部。程序将到达 `IL_0010`，该指令从计算栈顶部加载当前异常详细信息，并重新抛出异常，该异常由此处理程序捕获，而不修改异常的起始点。然后 CLR 会将该异常传递给调用方。

如果你将清单 13-12 中的代码修改为清单 13-14 所示，C# 编译器将生成不同的 IL 指令，如清单 13-15 所示。

## 清单 13-14. 清单 13-12 中代码的修改版本

```csharp
using System;

namespace Ch13
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            { ExampleOfRethrow(); }
            catch (Exception exception)
            { Console.WriteLine(exception.StackTrace); }
        }

        static void ExampleOfRethrow()
        {
            try
            {
                int a = 10, b = 0;
                var result = a / b;
            }
            catch (Exception ex)
            {
                throw ex;
            }
        }
    }
}
```

在清单 13-14 的代码中，使用了 `throw ex` 语句而不是仅使用 `throw` 语句。当 CLR 执行 `throw ex` 语句时，它会覆盖异常对象的某些属性，如清单 13-15 所示。

## 清单 13-15. 清单 13-14 中代码的 IL

```il
.class private auto ansi beforefieldinit Ch13.Program
       extends [mscorlib]System.Object
{
  .method private hidebysig static void  Main(string[] args) cil managed
  {
    .entrypoint
    // Code size       30 (0x1e)
    .maxstack  1
    .locals init ([0] class [mscorlib]System.Exception exception)
    IL_0000:  nop
    .try
    {
      IL_0001:  nop
      IL_0002:  call       void Ch13.Program::ExampleOfRethrow()
      IL_0007:  nop
      IL_0008:  nop
      IL_0009:  leave.s    IL_001c

    }  // end .try
    catch [mscorlib]System.Exception
    {
      IL_000b:  stloc.0
      IL_000c:  nop
      IL_000d:  ldloc.0
      IL_000e:  callvirt   instance string
                [mscorlib]System.Exception::get_StackTrace()
      IL_0013:  call      void [mscorlib]System.Console::WriteLine(string)
      IL_0018:  nop
      IL_0019:  nop
      IL_001a:  leave.s   IL_001c

    }  // end handler
    IL_001c:  nop
    IL_001d:  ret
  } // end of method Program::Main

  .method private hidebysig static void  ExampleOfRethrow() cil managed
  {
    // Code size       20 (0x14)
    .maxstack  2
    .locals init ([0] int32 a,
             [1] int32 b,
             [2] int32 result,
             [3] class [mscorlib]System.Exception ex)
    IL_0000:  nop
    .try
    {
      IL_0001:  nop
      IL_0002:  ldc.i4.s   10
      IL_0004:  stloc.0
      IL_0005:  ldc.i4.0
      IL_0006:  stloc.1
      IL_0007:  ldloc.0
      IL_0008:  ldloc.1
```


```il
/*  CLR 执行除法操作
 * 1. 如果成功，则将结果存储在
 *    计算堆栈的顶部
 * 2. 否则将执行转移到 IL_000e */
IL_0009:  div

/* 将除法操作的结果从计算堆栈存储到
 * 此方法堆栈的局部变量节中的 result（位置 2）处。 */
IL_000a:  stloc.2
IL_000b:  nop
IL_000c:  leave.s    IL_0012

}  // 结束 .try
catch [mscorlib]System.Exception
{
/* 当发生任何异常时，CLR 会将该异常
 * 从计算堆栈存储到此方法堆栈的局部变量节
 * 的 ex 对象中。 */
IL_000e:  stloc.3
IL_000f:  nop

/* 从该方法堆栈的局部变量节加载位置 3 处的局部变量，
 * 该变量即为计算堆栈顶部的 ex */
IL_0010:  ldloc.3

/* CLR 将使用存储在局部变量节位置 3 的 ex 对象抛出异常，
 * 这会重置原始异常的起始点，并且 CLR 会将该异常标记为
 * 从此处引发，而非原始位置。*/
IL_0011:  throw

}  // 结束处理程序
IL_0012:  nop
IL_0013:  ret
} // 结束方法 Program::ExampleOfRethrow

.method public hidebysig specialname rtspecialname
        instance void  .ctor() cil managed
{
/* 代码已移除 */
} // 结束方法 Program::.ctor
} // 结束类 Ch13.Program
```

CLR 将按照如下描述执行此 IL 代码：

> *   **步骤 1**：程序将从 `Program` 类的 `Main` 方法的 `IL_0002` 处调用 `ExampleOfRethrow` 方法，然后转移到 `ExampleOfRethrow` 方法，并从那里继续执行指令。
> *   **步骤 2**：如果一切正常，则将执行 `ExampleOfRethrow` 方法中的 `IL_000c: leave.s IL_0012` 指令。此时，`leave.s` 指令不会找到任何 `finally` 块，因此它将转移到 `IL_0012: nop` 并从那里继续执行。
> *   **步骤 3**：如果 `ExampleOfRethrow` 方法中 `IL_0009` 处的 `div` 操作执行不正常，程序将转到 `IL_000e`，该指令会从计算堆栈加载当前异常详细信息，并将其存储在 `ExampleOfRethrow` 方法的局部变量节位置 3 中。在指令 `IL_0010: ldloc.3` 中，位置 3 的局部变量值被移到计算堆栈的顶部。然后 CLR 通过重置原始异常引发位置的起始点来抛出该异常（在 `IL_0011` 处），换句话说，它会覆盖堆栈信息。下一节中你将看到一个堆栈覆盖的示例。

图 13-14 演示了 CLR 在使用以下代码时如何更改异常信息：

```csharp
catch(Exception ex)
{
    throw;
}
catch
{
    throw;
}
```

或

```csharp
catch(Exception ex)
{
    throw ex;
}
```

![images](img/9781430248606_Fig13-14.jpg)

**图 13-14.** 仅使用 throw 的示例

CLR 会更改异常详细信息，该方法的调用方将无法获得正确的信息或关于异常原始起始点的信息，这会使得应用程序调试变得更加困难。因此，使用 `just throw` 语句不会改变异常的起始点，而使用 `throw exceptionObject` 语句则会如上所述改变异常的起始点。

## 堆栈覆盖

让我们看一个示例，了解 CLR 如何覆盖异常详细信息。以下程序将根据年份中的月份索引给出月份名称，如列表 13-16 所示。

**列表 13-16.** 堆栈覆盖示例

```csharp
using System;

namespace Ch13
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                Year year = new Year();
                year.GetMonth(22);
            }
            catch (Exception exception)
            {
                Console.WriteLine("{0}", exception.StackTrace);
            }
        }
    }

    public class Year
    {
        public string GetMonth(int position)
        {
            try
            {
                MonthNameFinder monthFinder = new MonthNameFinder();
                return monthFinder.Find(position);
            }
            catch (Exception exception)
            {
                throw;
            }
        }
    }

    public class MonthNameFinder
    {
        private string[] months =
        {
            "January",          "February",
            "March",            "April",
            "May",              "June",
            "July",             "August",
            "September",        "October",
            "November",         "December"
        };

        public string Find(int whichMonth)
        {
            try
            {
                return months[whichMonth];
            }
            catch (Exception exception)
            {
                throw;
            }
        }
    }
}
```

运行此程序将显示图 13-15 中提供的详细信息。

![images](img/9781430248606_Fig13-15.jpg)

**图 13-15.** 仅使用 throw 语句时

列表 13-17 显示了 `Year` 类的 `GetMonth` 方法的修改版本。

**列表 13-17.** `Year` 类中 `GetMonth(int position)` 的修改代码

```csharp
public class Year
{
    public string GetMonth(int position)
    {
        try
        {
            MonthNameFinder monthFinder = new MonthNameFinder();
            return monthFinder.Find(position);
        }
        catch (Exception exception)
        {
            throw exception;
        }
    }
}
```

该程序将产生如图 13-16 所示的异常详细信息。

![images](img/9781430248606_Fig13-16.jpg)

**图 13-16.** 使用带异常对象的 throw 语句时


## CLR 如何在运行时匹配异常

当你在程序中定义异常处理块时，可以使用不同类型的异常类型作为 `catch` 块的输入。这些被称为*处理程序块*。在运行时，当引发异常时，CLR 将选择应调用的处理程序块（取决于异常类型），否则 CLR 将选择默认定义为 `Exception` 类型的 catch 处理块。如果在类中没有定义或找到匹配的 catch 处理块，则程序控制将一直向上冒泡到方法的调用者，以确定最佳匹配的异常类型。这种 catch 块搜索或匹配维护了层次结构（即大多数派生异常类型）。在清单 13-18 中，`IndexOutOfRangeException` 是定义的 catch 块（最佳匹配），它将是链中的第一个，而最顶层（对于以下示例，`Exception`）将是最后一个。

**清单 13-18. 异常处理块中异常类型匹配示例**

```csharp
using System;

namespace Ch13
{
    class Program
    {
        static void Main(string[] args)
        {
            Division div = new Division();
            div.Divide(100, 0);
            Console.ReadLine();
        }

        public class Division
        {
            public int Divide(int a, int b)
            {
                try
                {
                    return a / b;
                }
                catch (IndexOutOfRangeException indexOutOfRangeException)
                {
                    Console.WriteLine("IndexOutOfRangeException");
                }
                catch (ArgumentException argumentException)
                {
                    Console.WriteLine("ArgumentException");
                }
                catch (DivideByZeroException divideByZeroException)
                {
                    Console.WriteLine("{0}\n{1}",
                        "DivideByZeroException",
                        "This handler block will execute.");
                }
                catch (Exception exception)
                {
                    Console.WriteLine("{0}",
                        "It will execute when there is no best matched found.");
                }
                return -1;
            }
        }
    }
}
```

因此，当 CLR 执行此程序时，会在 `Divide()` 方法中引发异常，如清单 13-18 所示，它将尝试将其与相关的异常处理程序块匹配，如图 13-17 所示。

![images](img/9781430248606_Fig13-17.jpg)

**图 13-17. 方法中发生异常时的异常匹配**

在清单 13-18 的程序中，处理程序块使用了 `IndexOutOfRangeException`、`ArgumentException`、`DivideByZeroException` 和 `Exception` 类型。例如，当 CLR 在执行 `a/b` 语句（值为 `10/0`）时在 `Divide()` 方法中引发异常，它首先会搜索 `Divide()` 方法中定义的处理程序块，以匹配引发的异常类型和处理程序块中定义的异常，从而执行匹配的异常处理程序块中的代码。最佳匹配的异常类型是 `DivideByZeroException`，因此 CLR 将执行 `DivideByZeroException` 的处理程序块并显示输出：

`DivideByZeroException This handler block will execute.`

如果你修改此程序，移除 `DivideByZeroException` 处理程序块然后执行程序，CLR 将尝试匹配最佳匹配的处理程序块并执行它，即 `Exception` 块，并产生以下输出：

`It will execute when there is no best matched found.`

### 未处理的异常

如果你移除 `Main()` 方法中处理 `Exception` 类型异常的 catch 块，并从 `Divide()` 方法中移除 `Exception` 类型和 `DivideByZeroException`，那么当 `Divide()` 方法中发生异常时，CLR 将尝试将引发的异常与 catch 块匹配。然而，它将找不到任何匹配，因为 `Divide()` 方法中不再有 `DivideByZeroException` 或 `Exception` 类型的处理程序块。CLR 将尝试为它引发的异常确定一个可能的处理程序块。如果在方法的调用者中定义了任何处理程序块（例如，在 `Program` 类的 `Main()` 方法中），CLR 将移动执行指针到该点，并尝试匹配处理程序块中定义的异常类型。如果找不到匹配，则该处理程序块将执行，如图 13-18 所示。

![images](img/9781430248606_Fig13-18.jpg)

**图 13-18. 执行方法中无匹配时的异常匹配**

如果在 `Program` 类的 `Main()` 方法中没有定义任何处理程序块，或者在 `Program` 类的 `Main()` 方法的处理程序块中没有定义最佳匹配的异常类型，则 CLR 会将异常信息写入 Windows 日志。


## Using 语句

C# 中的 `using` 语句允许你为 CLR 指定使用资源的对象应在何时释放它们。传递给 `using` 语句的对象必须实现 `IDisposable` 接口，该接口提供了 `Dispose` 方法。清单 13-19 演示了 `using` 语句的用法。

清单 13-19. Using 语句示例

```csharp
using System;
using System.Text;
using System.IO;

namespace Ch13
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb = new StringBuilder();
            sb.Append("StringBuilder\n");

            using (StringWriter sw = new StringWriter(sb))
            {
                sw.WriteLine("StringWriter");
            }
            Console.WriteLine("{0}", sb.ToString());
        }
    }
}
```

清单 13-19 中程序的解编译 IL 代码如清单 13-20 所示。

清单 13-20. 清单 13-19 的 IL 代码

```cil
.method private hidebysig static void  Main(string[] args) cil managed
{
  .entrypoint
  // Code size       77 (0x4d)
  .maxstack  2
  .locals init (
           [0] class [mscorlib]System.Text.StringBuilder sb,
           [1] class [mscorlib]System.IO.StringWriter sw,
           [2] bool CS$4$0000)

  /* Code removed */

  IL_0013:  ldloc.0
  IL_0014:  newobj     instance void
            [mscorlib]System.IO.StringWriter::.ctor(
                class [mscorlib]System.Text.StringBuilder)
  IL_0019:  stloc.1
   /* using 语句已被替换为作为受保护块的 try
    * 以及作为处理程序块的 finally  */
  .try
  {
    IL_001a:  nop
    IL_001b:  ldloc.1
    IL_001c:  ldstr      "StringWriter"
    IL_0021:  callvirt   instance void
              [mscorlib]System.IO.TextWriter::WriteLine(string)
    IL_0026:  nop
    IL_0027:  nop
    IL_0028:  leave.s    IL_003a
  }  // end .try
  finally
  {
    IL_002a:  ldloc.1
    IL_002b:  ldnull
    IL_002c:  ceq
    IL_002e:  stloc.2
    IL_002f:  ldloc.2
    IL_0030:  brtrue.s   IL_0039
    IL_0032:  ldloc.1
    IL_0033:  callvirt   instance void
              [mscorlib]System.IDisposable::Dispose()
    IL_0038:  nop
    IL_0039:  endfinally
  }  // end handler

  /* Code removed */
}
```

标签 `IL_0024` 处的 IL 代码会寻找周围的 `finally` 代码块，如果找到，则会执行那个 `finally` 块，并从标签 `IL_0030` 继续执行，直至完成。

## 小结

本章我们学习了 C# 异常、异常处理机制以及 CLR 如何在运行时处理异常。C# 编译器将与异常处理相关的信息嵌入到 `Method State Description` 表中，随后供 CLR 处理异常时使用。通过分析类型中定义的方法的运行时方法状态描述信息，你已详细了解了这些方法。本章深入讨论了 `throw` 语句和 `rethrow` IL 指令，以解释不同的场景以及 CLR 在不同情况下的工作方式有何不同。本章还探讨了未处理异常。下一章将讨论使用 `async` 和 `await` 的异步编程。

## 第 14 章

![images](img/3squ.jpg)

## 异步

C# 语言 5.0 为异步编程添加了一个强大的新特性。这个新特性以两个新关键字——`async` 和 `await`——的形式出现，它们用于将同步方法变为异步。当你在方法中使用这两个关键字时，C# 编译器会对你的方法代码执行转换，以生成适当的代码（如存根方法和状态机），从而在后台执行异步操作。这个新特性使得异步编程比 .NET 中现有的异步模式容易得多。

本章将定义同步和异步编程的基础知识，然后解释使用 .NET Framework 4.0 中引入的 `Task` 类进行异步编程。它将解释如何在 `Task` 类中添加延续块，并使用不同的选项，如 `TaskStatus` 和 `TaskContinuationOptions`。讨论了 `Task` 类中的异常处理，以展示这如何变得更容易。本章还将详细解释 `async` 和 `await`，如何使用它们，以及 C# 编译器如何负责处理这两个关键字以实现幕后的必要代码。最后，本章将展示如何使用 `async` 和 `await` 关键字来实现基于 `Task` 的异步模式。


## 同步与异步编程

同步操作在完成其任务之前不会返回调用方。例如，在同步上下文中，如果 `Method1` 调用 `Method2`，程序控制权要等到 CLR 完成 `Method2` 后才能返回 `Method1`，这使得同步操作成为一种阻塞操作。在同步上下文中，程序一次只允许做一件事。

图 14-1 展示了程序同步操作的行为，其中 `Method1`、`Method2`、`Method3`、`Method4` 和 `Method5` 被程序依次调用。每个方法大约需要 10 毫秒完成其操作，因此程序将阻塞约 50 毫秒以完成这五个方法的执行。

![images](img/9781430248606_Fig14-01.jpg)

***图 14-1.** 同步方法调用*

清单 14-1 展示了程序中调用的同步方法示例，并显示同步操作大约需要 50 毫秒完成执行。

***清单 14-1.** 同步方法调用示例*

```
using System;
using System.Diagnostics;
using System.Threading;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Stopwatch stopwatch = new Stopwatch();
            stopwatch.Start();
            Method1();
            Method2();
            Method3();
            Method4();
            Method5();
            stopwatch.Stop();
            Console.WriteLine("Elapsed time: {0}ms",
                              stopwatch.ElapsedMilliseconds);
            Console.ReadKey();
        }
        static void Method1() { Thread.Sleep(10); }
        static void Method2() { Thread.Sleep(10); }
        static void Method3() { Thread.Sleep(10); }
        static void Method4() { Thread.Sleep(10); }
        static void Method5() { Thread.Sleep(10); }
    }
}
```

此程序将产生输出（在本地运行时输出可能有所不同）：`Elapsed time: 50ms`

异步编程与同步编程相反：你应该以异步方式而不是同步方式编写长时间运行的函数。异步方法的不同之处在于，并发是在长时间运行的函数内部启动的，而不是从函数外部启动。异步编程被用于许多程序中，尤其是编写能高效处理大量并发输入/输出（I/O）的应用程序（通常是服务器端应用程序）。第二个用途是使富客户端应用程序中的线程安全更容易实现。

图 14-2 展示了异步编程的行为，从中可以看到，如果 `Method1` 以异步方式启动，它会立即将程序控制权返回到它离开的地方，以便继续进行其他操作。当 `Method1` 稍后完成其执行时，它会返回调用方（或执行回调函数，如果有的话）。在 `Method1` 执行期间，程序可以处理 `Method2`、`Method3`、`Method4` 和 `Method5`，如图 14-2 所示。

![images](img/9781430248606_Fig14-02.jpg)

***图 14-2.** 异步方法调用*

结果是，使用同步编程需要等待约 50 毫秒才能完成五个方法的执行，而在异步编程中，你无需阻塞程序那么长的时间即可继续执行其他操作。

.NET Framework 允许你在不阻塞调用程序的情况下异步执行某些方法，这些异步方法可能在不同的线程上执行，从而在调用另一个方法后允许调用程序继续做自己的工作。

在这类异步编程场景中，通常期望实现以下特性：

> *   允许在不同线程上执行特定任务（执行方法），而不阻塞调用线程
> *   允许在异步方法完成时执行另一个方法作为回调或延续
> *   允许检查任务的状态，以确定任务是准备运行、已完成，还是在执行过程中发生错误
> *   允许获取任务的进度状态信息
> *   允许取消正在运行的任务
> *   允许处理异步操作期间引发的异常

要使用 .NET Framework 实现异步方法，可以使用以下技术：

> *   异步编程模型 (APM)
> *   基于事件的异步模式
> *   基于任务的异步编程
> *   基于 Async-Await 的异步编程

本章将探讨在 .NET Framework 4.5 中使用基于 `async` 和 `await` 的技术进行异步编程。基于 `async` 的异步编程使用 `async` 和 `await` 关键字，基于 `Task` 的异步模式工作。本章将探讨基于 `Task` 的编程，以帮助你理解基于 `async` 和 `await` 的异步编程的精髓。

## 使用 Task 进行异步编程

`Task` 类用于表示 .NET 中的异步操作，是在 .NET Framework 4.0 中作为并行编程库的一部分引入的。`Task` 类具有更高层次的抽象，用于异步操作。任务是可组合的，并利用线程池来管理被分配的任务。

当你实例化 `Task` 类时，将任务作为一个 `Action` 代码块传入，然后调用其 `Start` 方法，根据可用线程来调度任务的执行。或者，你可以将 `Task` 类的实例作为参数传递给其他接受 `Task` 的方法，从那里执行。

`Thread` 类可以通过为新的操作启动新线程来执行异步操作，但它有一些局限性，例如，很难从你正等待 `Join` 的线程中取回数据，除非配置共享字段来传递数据。你启动的线程在完成任务后不能自行启动新线程。此外，最重要的是，在使用线程的并发编程中，异常处理并不容易。因此，使用线程来编写异步操作变得相当繁琐和复杂，同步也成了另一个问题。由于线程之间的上下文切换，使用 `Thread` 还会降低性能。

`Task` 类消除了这些问题中的大部分。当你实例化 `Task` 类时，`Task` 的实例将由 `TaskScheduler`（本章后面会讨论）调度执行，因此你无需维护 `Thread` 的创建。

### .NET 中的 Task 类

`Task` 类定义在 `mscorlib.dll` 程序集的 `System.Threading.Tasks` 命名空间中，如图 14-3 所示。

![images](img/9781430248606_Fig14-03.jpg)

***图 14-3.** `mscorlib.dll` 程序集中 `System.Threading.Tasks` 命名空间里的 `Task` 类*

清单 14-2 展示了 `Task` 类的方法和属性。

***清单 14-2.** `Task` 类的定义*

```
public class Task : IThreadPoolWorkItem, IAsyncResult, IDisposable
{
/* 8 个重载 */
    public Task(Action action)                                    {}
/* 21 个重载 */
    public ConfiguredTaskAwaitable ConfigureAwait(
        bool continueOnCapturedContext)                           {}
/* 4 个重载 */
    public static Task Delay(int millisecondsDelay)               {}
    public void Dispose()                                         {}
    public static Task<TResult> FromResult<TResult>
        (TResult result)                                          {}
    public TaskAwaiter GetAwaiter()                               {}
/* 8 个重载 */
    public static Task Run(Action action)                         {}
/* 2 个重载 */
    public void RunSynchronously()                                {}
/* 2 个重载 */
    public void Start()                                           {}

/* 5 个重载 */
    public void Wait()                                            {}
/* 5 个重载 */
    public static void WaitAll(params Task[] tasks)               {}
/* 5 个重载 */
    public static int WaitAny(params Task[] tasks)                {}
/* 4 个重载 */
    public static Task WhenAll(IEnumerable<Task> tasks)           {}
/* 4 个重载 */
    public static Task<Task> WhenAny(IEnumerable<Task> tasks)     {}
    public static YieldAwaitable Yield()                          {}
    public object AsyncState                                      {}
    public TaskCreationOptions CreationOptions                    {}
    public static int? CurrentId                                  {}
    public AggregateException Exception                           {}
    public static TaskFactory Factory                             {}
    public int Id                                                 {}
    public bool IsCanceled                                        {}
    public bool IsCompleted                                       {}
    public bool IsFaulted                                         {}
    public TaskStatus Status                                      {}
}
```

### 任务的创建与等待

要创建任务，可以使用 `Task` 类的 `Run` 方法，如清单 14-3 所示。

***清单 14-3.** 使用 `Run` 方法创建任务*

```
using System;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            /* 任务将被实例化并安排在稍后某个时间运行，
             * 并将 Task 实例返回给 displayTask 变量。 */
            Task displayTask = Task.Run(() =>
                Console.WriteLine("async in C# 5.0"));

            /* 持续等待直到任务完成 */
            while (true)
            {
                /* 检查任务是否已完成 */
                if (displayTask.IsCompleted)
                {
                    Console.WriteLine("Task completed!");
                    break;
                }
            }
            Console.ReadLine();
        }
    }
}
```

程序将产生以下输出：

```
async in C# 5.0
Task completed!
```

你也可以使用 `Task` 类的 `Start` 方法来启动任务，如清单 14-4 所示。

***清单 14-4.** 使用 `Task` 构造函数创建任务*

```
using System;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            /* 实例化一个 Task 实例。 */
            Task displayTask = new Task(
                /* Task 将执行 Action 块 */
                () => Console.WriteLine("async in C# 5.0"),
                /* 任务创建选项 */
                TaskCreationOptions.None
                );

            displayTask.Start();
            /* Task 将在稍后某时执行 */
            displayTask.Wait();
            /* 显式等待任务完成 */
            Console.ReadLine();
        }
    }
}
```

这将产生以下输出：

```
async in C# 5.0
```

### Task 中关于任务创建选项的详细信息

在清单 14-4 中，`Task` 类的实例 `displayTask` 是通过 `Task` 类的构造函数实例化的，该构造函数接受一个 `Action` 块（`Action` 块包含 `Task` 类将执行的操作代码）以及一个 `TaskCreationOptions` 枚举值，该枚举控制任务创建和执行的行为。实例化任务时，可以使用 `TaskCreationOptions` 枚举的不同值，这些值定义在 `mscorlib.dll` 程序集的 `System.Threading.Tasks` 命名空间中。清单 14-5 展示了可以使用的 `TaskCreationOptions` 枚举的不同值。

***清单 14-5.** `TaskCreationOptions` 枚举*

```
public enum TaskCreationOptions
{
    /* 表示创建的任务将附加到任务层次结构中的父任务 */
    AttachedToParent            = 4,

    /* 表示当子任务尝试附加时抛出 InvalidOperationException */
    DenyChildAttach             = 8,

    /* 防止即时计划程序在创建的任务中被视为当前计划程序 */
    HideScheduler               = 0x10,

    /* 表示新创建的任务将是长时间运行的任务 */
    LongRunning                 = 2,

    /* 表示创建任务时使用默认行为 */
    None                        = 0,

    /* 表示计划较早运行的任务将较早运行，
     * 计划较晚运行的任务将较晚运行。 */
    PreferFairness              = 1
}
```

清单 14-6 演示了 `TaskCreationOptions` 枚举的使用。

***清单 14-6.** `Task` 的返回值*

```
using System;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task<string> displayTask = new Task<string>(
                () => "async in C# 5.0", TaskCreationOptions.None);
            displayTask.Start();
            Console.WriteLine("Result from the Task : {0}",
                displayTask.Result);
            Console.ReadLine();
        }
    }
}
```

该程序将产生以下输出：

```
Result from the Task : async in C# 5.0
```


### 关于任务状态的详细信息

在清单 14-6 中，我们实例化了`Task`，它将被 CLR 安排在稍后执行。`Task`的发起者需要知道该`Task`是否已完成、正在取消或在执行过程中出错。为了确定这一点，`TaskStatus`枚举会跟踪你所发起任务的状态。`TaskStatus`枚举定义在`mscorlib.dll`程序集的`System.Threading.Tasks`命名空间中。清单 14-7 展示了`TaskStatus`枚举的不同取值。

**清单 14-7. TaskStatus 枚举**

```
public enum TaskStatus
{
    /* It indicates that the task has been canceled.*/
    Canceled                    = 6,

    /* It indicates that the CLR sets this status when the task has been
     * initialized but has not been scheduled yet. */
    Created                     = 0,

    /* It indicates that the CLR sets Faulted status if there is any
     * unhandled exception.*/
    Faulted                     = 7,

    /* It indicates that the task completed successfully.*/
    RanToCompletion             = 5,

    /* It indicates that the Task is Running but has not completed yet.*/
    Running                     = 3,

    /* It indicates that the CLR scheduled the Task internally but waiting
     * to be activated.*/
    WaitingForActivation        = 1,

    /* It indicates that the CLR finished executing the Task but waiting
     * for the attached child tasks to finish (if there is any).*/
    WaitingForChildrenToComplete = 4,

    /* It indicates that the CLR scheduled the task for execution still
     * waiting to execute.*/
    WaitingToRun                = 2
}
```

当你首次实例化一个任务时，CLR 会设置`Created`状态，一旦任务启动，就会将状态改为`WaitingToRun`。已启动的任务将根据为其分配的调度计划在稍后执行，当它开始运行时，CLR 会将其状态改为`Running`。如果它停止运行或正在等待任何子任务，则会进入`WaitingForChildrenToComplete`状态。当任务完全完成操作时，CLR 会分配以下三种状态之一：

> *   `RanToCompletion`
> *   `Canceled`
> *   `Faulted`

`RanToCompletion`表示任务已成功完成，`Canceled`表示任务已被取消，`Faulted`表示任务执行过程中发生了异常。清单 14-2 展示了`Task`类具有三个属性：

> *   `IsCompleted`
> *   `IsCanceled`
> *   `IsFaulted`

这些属性分别用于从`Task`类中判断`RanToCompletion`、`Canceled`或`Faulted`状态。清单 14-8 展示了如何使用`Task`类的`IsCompleted`、`IsCanceled`和`IsFaulted`属性来确定任务完成状态。

**清单 14-8. IsCompleted、IsCanceled 和 IsFaulted 示例**

```
using System;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task<string> displayTask = Task.Run(() =>
            {
                /* To simulate as doing something.*/
                for (int i = 0; i <= Int16.MaxValue; ++i) ;
                return "async in C# 5.0";
            });
            Console.WriteLine("Result from the Task : {0}",
                              displayTask.Result);

            if (displayTask.IsCompleted)
               Console.Write(TaskStatus.RanToCompletion.ToString());
            if (displayTask.IsCanceled)
               Console.Write(TaskStatus.Canceled.ToString());
            if (displayTask.IsFaulted)
               Console.Write(TaskStatus.Faulted.ToString());
            Console.ReadLine();
        }
    }
}
```

该程序将产生以下输出：

```
Result from the Task : async in C# 5.0
RanToCompletion
```

如果你使用`ContinueWith`、`ContinueWhenAll`、`ContinueWhenAny`或`FromAsync`方法实例化一个任务，CLR 会将`WaitingForActivation`作为该任务实例的状态。另外，如果你使用`TaskCompletionSource<TResult>`对象实例化一个任务，CLR 也会设置`WaitingForActivation`状态。清单 14-9 演示了任务不同状态的使用。

**清单 14-9. TaskStatus 示例**

```
using System;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task displayTask = Task.Run(() =>
            {
                Task.Delay(500000);
                for (int i = 0; i < byte.MaxValue; ++i) ;
                Console.WriteLine("async in C# 5.0");
            });

            while (true)
            {
                Console.WriteLine(displayTask.Status.ToString());
                if (displayTask.IsCompleted)
                    break;
            }
            Console.WriteLine(displayTask.Status.ToString());
            Console.ReadLine();
        }
    }
}
```

该程序将产生以下输出：

```
WaitingToRun
Running
Running
Running
async in C# 5.0
Running
RanToCompletion
```

你已经了解了如何实例化`Task`类的实例，并将任务实例交给调度器，待其被调度后执行。当任务被调度时，你可以继续执行其他操作，甚至无需等待任务完成。另外，你也可以使用`Task`类的`Wait`方法来显式等待被调度的任务完成。清单 14-10 展示了`Task`类中`Wait`方法的使用。

**清单 14-10. 等待任务完成**

```
using System;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task displayTask = Task.Run(
                 () => Console.WriteLine("async in C# 5.0"));

            Console.WriteLine(
                   "Task completion status : {0}, waiting to finish....",
                   displayTask.IsCompleted);
            displayTask.Wait();
            Console.ReadLine();
        }
    }
}
```

该程序将产生以下输出：

```
Task completion status : False, waiting to finish....
async in C# 5.0
```

### 任务的延续

在异步编程中，延续代码块指的是那些在异步操作完成后才会执行的语句。图 14-4 中第 5 条语句处，程序控制权转移到另一个位置以异步执行一些操作。其意图是，当这个异步操作完成后，程序控制权将返回到第 6 条语句，以完成第 6 至 10 条语句。这可以通过将第 6 至 10 条语句记住作为一个延续代码块来实现，该代码块将在异步操作完成后执行。

![图 14-4 异步方法中的延续](img/9781430248606_Fig14-04.jpg)

**图 14-4. 异步方法中的延续**

如图 14-4 所示，第 6 至 10 条语句将被设置为一个延续代码块，并在 MethodA 中定义的异步操作完成后执行。你可以使用以下技术设置任务的延续：

> *   使用`OnCompleted`方法
> *   使用`ContinueWith`方法
> *   使用`await`语句

在下一节中，我们将探讨除`await`语句之外的这些选项，`await`语句将在本章后面探讨。


#### 使用 `OnCompleted` 方法

在使用 `Task` 类进行异步编程时，你可以在任务中定义延续代码块，使其在原始任务执行完成后运行。延续是一种回调函数，会在 `Task` 类定义的操作完成时执行。你可以通过 `TaskAwaiter` 的 `OnCompleted` 方法来定义延续，在 `OnCompleted` 方法中设置延续的 `Action` 代码块。清单 14-11 演示了如何使用 `OnCompleted` 方法实现任务的延续。

***清单 14-11.** 使用 `Task` 延续的示例*

```
using System;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            ShowEvenNumbers();
            Console.WriteLine("Waiting.....");
            for (int i = 0; i <= Int16.MaxValue * 100; ++i) ;
            Console.ReadLine();
        }

        static void ShowEvenNumbers()
        {
            /* A Task is instantiated*/
            Task<int> evenNumbersTask = Task.Run(
                      () => Enumerable.Range(1,
                      new Random().Next(Int16.MaxValue)).Count(
                      item => item % 2 == 0));

            /* Retrieved the awaiter from the Task instantiated earlier */
            TaskAwaiter<int> awaiter = evenNumbersTask.GetAwaiter();

            /* Setup the continuation block in the awaiter of the Task
             * evenNumbersTask */
            awaiter.OnCompleted(() =>
            {
                 /* Continuation code block */
                Console.WriteLine("Complete, Total no of even : {0}",
                                  awaiter.GetResult());
            });

            /* Following line or lines is not part of the continuation
             * code block in relation to the Task  evenNumbersTask */
            Console.WriteLine("Schedule to complete...");
        }
    }
}
```

该程序将产生以下输出：

```
Schedule to complete...
Waiting.....
Complete, Total no of even : 10652
```

当 CLR 执行由清单 14-11 生成的可执行文件时，其工作方式如图 14-5 所示。

图 14-5 演示了：

![images](img/9781430248606_Fig14-05.jpg)

***图 14-5.** 延续与 `Task`*

> 1.  程序控制转移到 `ShowEvenNumbers` 方法。
> 2.  它实例化任务，并通过调用任务的 `GetAwaiter` 方法从任务中获取等待器类型 `TaskAwaiter<int>`。使用来自 `TaskAwaiter<TResult>`（`evenNumbersTask` 任务的等待器）的 `OnCompleted` 方法，为任务设置延续代码块，该代码块将在分配给任务的工作完成后执行。`TaskAwaiter` 或 `TaskAwaiter<TResult>` 结构体定义在 `mscorlib.dll` 程序集的 `System.Runtime.CompilerServices` 命名空间中。

清单 14-12 展示了 `TaskAwaiter<TResult>` 结构体的定义。

***清单 14-12.** `TaskAwaiter` 结构体*

```
public struct TaskAwaiter<TResult> :
                         ICriticalNotifyCompletion, INotifyCompletion
{
    public bool         IsCompleted                              {}
    public void         OnCompleted(Action continuation)         {}
    public void         UnsafeOnCompleted(Action continuation)   {}
    public TResult      GetResult()                              {}
}
```

`TaskAwaiter<TResult>` 结构体中的 `OnCompleted` 方法用于设置任务的延续，以便在任务完成其执行时运行。`OnCompleted` 方法内部调用了 `TaskAwaiter<TResult>` 结构体中的 `OnCompletedInternal` 方法，如清单 14-13 所示。

***清单 14-13.** `OnCompletedInternal` 方法*

```
internal static void OnCompletedInternal(
    Task task,  Action continuation,  bool continueOnCapturedContext,
    bool flowExecutionContext)
{
    if (continuation == null)
    {
        throw new ArgumentNullException("continuation");
    }
    StackCrawlMark lookForMyCaller = StackCrawlMark.LookForMyCaller;
    if (TplEtwProvider.Log.IsEnabled(EventLevel.Verbose, ~EventKeywords.None))
    {
        continuation = OutputWaitEtwEvents(task, continuation);
    }

   /* Setup the continuation for the Task */
    task.SetContinuationForAwait(
continuation, /* continuation - represents continuation code
                           * block which execute after finishing the Task.*/
            continueOnCapturedContext,
            flowExecutionContext,
            ref lookForMyCaller);
}
```

`OnCompletedInternal` 方法为任务设置延续代码块及其他参数，例如当前捕获的执行上下文（本章后面会讨论）。该延续代码块将在分配给任务的原始工作完成后执行。

> 3.  在 CLR 为任务设置延续后，程序控制立即返回到任务的发起方。

我们已经了解了如何使用 `TaskAwaiter<TResult>` 结构体的 `OnCompleted` 方法为任务设置延续。除了 `OnCompleted` 方法，你还可以使用 `Task` 类的 `ContinueWith` 方法，下一节将讨论。

#### 使用 `ContinueWith` 方法

要为任务设置延续，你还可以使用 `Task` 类的 `ContinueWith` 方法。`ContinueWith` 方法内部会为任务设置延续代码块。清单 14-14 展示了 `ContinueWith` 方法的示例。

***清单 14-14.** `ContinueWith` 示例*

```
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            ShowEvenNumbers();
            Console.WriteLine("Waiting.....");
            for (int i = 0; i <= Int16.MaxValue * 100; ++i) ;
            Console.ReadLine();
        }

        static void ShowEvenNumbers()
        {
            Task<int> evenNumbersTask = Task.Run(
                      () => Enumerable.Range(1,
                                       new Random().Next(Int16.MaxValue)).
                                       Count(item => item % 2 == 0));

            evenNumbersTask.ContinueWith(task =>
            {
                Console.WriteLine("Complete, Total no of even : {0}",
                                                        task.Result);
            });

            Console.WriteLine("Schedule to complete...");
        }
    }
}
```

该程序将产生以下输出：

```
Schedule to complete...
Waiting.....
Complete, Total no of even : 12896
```

至此，我们已经看到了两种为任务设置延续代码块的不同方式。我们可以使用 `TaskCreationOptions` 来指定任务创建的行为；或者在为任务设置延续时，使用 `TaskContinuationOptions` 枚举来指定任务延续的行为。

### 关于任务延续选项的详细信息

`TaskContinuationOptions` 枚举定义在 `mscorlib.dll` 程序集的 `System.Threading.Tasks` 命名空间中，它定义了任务的延续行为。代码清单 14-15 演示了 `TaskContinuationOptions` 枚举的不同值，这些值可用于设置延续行为。

**代码清单 14-15.** `TaskContinuationOptions` 枚举

```csharp
public enum TaskContinuationOptions
{
    AttachedToParent               = 4,
    DenyChildAttach                = 8,
    ExecuteSynchronously           = 0x80000,
    HideScheduler                  = 0x10,
    LazyCancellation               = 0x20,
    LongRunning                    = 2,
    None                           = 0,
    NotOnCanceled                  = 0x40000,
    NotOnFaulted                   = 0x20000,
    NotOnRanToCompletion           = 0x10000,
    OnlyOnCanceled                 = 0x30000,
    OnlyOnFaulted                  = 0x50000,
    OnlyOnRanToCompletion          = 0x60000,
    PreferFairness                 = 1
}
```

### 使用 `TaskScheduler` 调度任务

CLR 使用 `TaskScheduler` 来调度任务。默认的任务调度器基于 .NET Framework 4.0 的 `ThreadPool`。但是，如果需要特殊功能，你可以创建自定义调度器并使其对特定任务或查询生效。`TaskScheduler` 类定义在 `mscorlib.dll` 程序集的 `System.Threading.Tasks` 命名空间中。代码清单 14-16 展示了 `TaskScheduler` 类的定义。

**代码清单 14-16.** `TaskScheduler` 类的定义

```csharp
public abstract class TaskScheduler
{
    protected TaskScheduler()                                        {}
    public static TaskScheduler FromCurrentSynchronizationContext()  {}    
    protected internal virtual bool TryDequeue(Task task)            {}
    protected bool TryExecuteTask(Task task)                         {}

    /* abstract methods */
    protected abstract bool TryExecuteTaskInline(Task task,
                            bool taskWasPreviouslyQueued);
    protected abstract IEnumerable<Task> GetScheduledTasks();
    protected internal abstract void QueueTask(Task task);

    /* Properties */
    public static TaskScheduler Current                              {}
    public static TaskScheduler Default                              {}
    public int Id                                                    {}
    public virtual int MaximumConcurrencyLevel                       {}

    /* Event in TaskScheduler class */
    public static event EventHandler<UnobservedTaskExceptionEventArgs>
        UnobservedTaskException                                      {}
}
```

在 .NET 中，有两种任务调度器：

> *   线程池任务调度器
> *   同步上下文任务调度器

在 .NET 中，所有应用程序默认使用 `ThreadPool` 任务调度器，它维护一个全局的 FIFO（先进先出）工作队列。该 FIFO 为每个应用程序域中的线程所维护。当调用 `QueueUserWorkItem`（或 `UnsafeQueueUserWorkItem`）方法时，CLR 会将任务放入这个共享队列中，稍后再出队进行处理。

当 CLR 将任务排入队列时，它遵循两个线程：

> *   顶级任务（即不在另一个任务的上下文中创建的任务）被放入全局队列。
> *   子任务或嵌套任务（在另一个任务的上下文中创建）被放入一个局部队列，该队列专用于父任务正在执行的线程。局部队列按 LIFO（后进先出）方式工作。

当线程准备好工作时，CLR 会首先查看局部队列，如果有任何工作项等待执行，CLR 将优先处理它们。图 14-6 展示了 `TaskScheduler` 对顶级任务以及在另一个任务上下文中实例化的子任务的队列策略。

使用局部队列不仅减轻了全局队列的压力，而且还利用了数据局部性的优势。

![images](img/9781430248606_Fig14-06.jpg)

**图 14-6.** `TaskScheduler`

## ExecutionContext 捕获上下文

每个线程都关联有一个执行上下文数据结构，即定义在程序集 `mscorlib.dll` 的 `System.Threading` 命名空间中的 `ExecutionContext` 类。`ExecutionContext` 类允许用户代码在用户定义的异步点捕获和传递执行上下文。捕获的上下文可以从其他地方访问，并在之后用于执行操作。清单 14-17 展示了 `ExecutionContext` 类的定义。

***清单 14-17. ExecutionContext 类的定义***

```csharp
public sealed class ExecutionContext : IDisposable, ISerializable
{
    public     static ExecutionContext Capture()                            {}
    public     ExecutionContext CreateCopy()                                {}
    public     void Dispose()                                               {}
    public     void GetObjectData(SerializationInfo info,
                                StreamingContext context)                    {}
    public     static bool IsFlowSuppressed()                               {}
    public     static void RestoreFlow()                                    {}
    public     static void Run(ExecutionContext executionContext,
                     ContextCallback callback, object state)                 {}
    public     static AsyncFlowControl SuppressFlow()                       {}
}
```

执行上下文包含与逻辑线程执行相关的所有信息，例如安全设置（压缩堆栈、线程的 Principal 属性和 Windows 标识）、主机设置和逻辑调用上下文数据。`ExecutionContext` 用于捕获当前执行上下文并将其传递到相关位置以便在那里执行。例如，您可以将捕获的 `ExecutionContext` 传递给异步点，以便在捕获的执行上下文中执行某个操作块。除非您复制执行上下文，否则通过将一个线程的执行上下文设置到另一个线程来传递它会导致异常。清单 14-18 演示了状态机在捕获的执行上下文中运行的情况。

***清单 14-18. 在捕获的执行上下文上运行状态机的示例***

```csharp
using System;
using System.Threading;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            /* 实例化状态机的一个实例 */
            StateMachine sm = new StateMachine();

            /* 将状态机初始化为其默认值 */
            sm.State = 1;

            /* 启动状态机 */
            sm.MoveNext();

            /* 将捕获的执行上下文与工作项一起排入线程池，以便稍后处理。 */
            ThreadPool.QueueUserWorkItem(state =>
                RunLaterOn<object>(
                    /* 获取当前执行上下文 */
                    CaptureExecutionContext(),
                    /* 传递回调代码块 */
                    new Action<object>(Callback),
                    /* 维护状态的状态机 */
                    sm));

            /* 执行其他操作。 */
            for (int i = 0; i <= Int16.MaxValue; ++i)
                if (i % byte.MaxValue == 0)
                    Console.Write(".");
            Console.ReadLine();
        }

        /* 此代码块捕获当前执行上下文 */
        static ExecutionContext CaptureExecutionContext()
        {
            return ExecutionContext.Capture();
        }

        /* 此代码块将在捕获的执行上下文上运行回调代码块 */
        static void RunLaterOn<T>(
                    ExecutionContext context, Action<T> callback, object state)
        {
            ExecutionContext.Run(context,
                                 new ContextCallback(Callback), state);
        }

        /* 此代码块用作回调 */
        static void Callback(object state)
        {
            ((StateMachine)state).MoveNext();
        }
    }

    /* 用于维护操作状态的状态机 */
    public class StateMachine
    {
        public int State { get; set; }

        public void MoveNext()
        {
            switch (State)
            {
                case 0:
                    Console.Write("State 0");
                    State = 1;
                    break;
                case 1:
                    Console.Write("State 1");
                    for (int i = 0; i <= byte.MaxValue; ++i) ;
                    State = 0;
                    break;
                default:
                    Console.Write("State -1");
                    State = 10;
                    break;
            }
        }
    }
}
```

该程序将产生以下输出：

```
State 1.................................................................................State 0.
...............................................
```

在清单 14-18 中，在 `Program` 类的 `Main` 方法中实例化了一个状态机，其初始状态为 1。然后 CLR 调用 `StateMachine` 实例的 `MoveNext` 方法来更改状态机的状态。使用 `CaptureExecutionContext` 方法捕获了当前执行上下文。这个捕获的执行上下文和一个回调方法被传递给 `ThreadPool`，以将一个新工作项排入队列，供稍后调度运行。一旦它被排入 `ThreadPool` 等待稍后运行，程序控制权就会返回给调用者（即 `Main` 方法）以完成其余代码，即 `for` 循环块。

当排入 `ThreadPool` 的项执行时，它将运行回调方法，并根据使用捕获的执行上下文之前所处的状态来更改状态机的状态。

### 任务中的异常处理

使用 `Task` 类的一个主要好处是让并发编程中的异常处理变得简单。当使用 `Task` 类时，`CLR` 会将任务内部代码块抛出的未处理异常传播回实例化该任务的线程。如果在程序中使用任务或 `Task<TResult>` 类的 `Wait` 方法，`CLR` 会传播这些异常，并可以通过 `try-catch` 块进行处理。调用任务的代码块位于 `try` 块内，异常处理逻辑则放在 `catch` 块中。

`CLR` 会将所有异常聚合到一个 `AggregateException` 类中，该类定义在 `mscorlib.dll` 程序集的 `System` 命名空间下。清单 14-19 展示了 `AggregateException` 类的定义。

清单 14-19. AggregateException 类的定义

```csharp
public class AggregateException : Exception
{
    /* 7 个重载构造函数 */
    public AggregateException()                                          {}
    public AggregateException Flatten()                                  {}
    public override Exception GetBaseException()                         {}
    public override void GetObjectData(SerializationInfo info, StreamingContext context) {}
    public void Handle(Func<Exception, bool> predicate)                  {}
    public override string ToString()                                    {}
    public ReadOnlyCollection<Exception> InnerExceptions                 {}
}
```

`AggregateException` 类包含 `InnerExceptions` 属性，`CLR` 会将所有聚合的异常放入该属性中。通过枚举 `AggregateException` 类中的 `InnerExceptions`，可以获取所有原始异常。清单 14-20 展示了 `AggregateException` 类的用法。

清单 14-20. 任务中的异常处理

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            int limit = new Random().Next(Int32.MaxValue);

            Task<int> evenNumbersTask = Task.Run(
                () => Enumerable.Range(1, limit).Count(item =>
                {
                    if (item == Int16.MaxValue)
                        /* 超出范围的异常将与框架提供的原始异常消息拼接 */
                        throw new ArgumentOutOfRangeException(
                                                "Out of Range....");
                    return item % 2 == 0;
                }));
            try
            {
                evenNumbersTask.Wait(); /* 等待异常发生 */
            }
            catch (AggregateException aggregateException)
            {
                aggregateException
                    .InnerExceptions
                    .Where(item => item is ArgumentOutOfRangeException)
                    .ToList()   /* 包含 ArgumentOutOfRangeException */
                    .ForEach(age => Console.WriteLine(age.Message));
            }
        }
    }
}
```

该程序将产生以下输出：

```text
Specified argument was out of the range of valid values.
Parameter name: Out of Range....
```

#### 任务中的 UnobservedTaskException

可以在全局级别使用 `TaskScheduler` 类的 `UnobservedTaskException` 事件来订阅未被观察到的异常。该事件的处理程序可用于记录错误日志。

#### 附加有子任务的任务异常

清单 14-21 展示了附加有子任务的任务异常处理示例。

清单 14-21. 附加有子任务的任务异常示例

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            int limit = new Random().Next(Int32.MaxValue);

            var evenNumbersTask = Task.Factory.StartNew(() =>
            {
                var r = Task.Factory.StartNew(() =>
                {
                    Enumerable.Range(1, limit).Count(item =>
                    {
                        if (item == Int16.MaxValue)
                            /* 超出范围的异常将与框架提供的原始异常消息拼接 */
                            throw new ArgumentOutOfRangeException(
                                                  "Out of Range....");
                        return item % 2 == 0;
                    });
                }, TaskCreationOptions.AttachedToParent);
            }, TaskCreationOptions.AttachedToParent);

            try
            {
                evenNumbersTask.Wait();  /* 等待异常发生 */
            }
            catch (AggregateException aggregateException)
            {
                aggregateException
                    .Flatten()
                    .InnerExceptions
                    .Where(item => item is ArgumentOutOfRangeException)
                    .ToList()   /* 包含 ArgumentOutOfRangeException */
                    .ForEach(age => Console.WriteLine(age.Message));
            }
        }
    }
}
```

该程序将产生以下输出：

```text
Specified argument was out of the range of valid values.
Parameter name: Out of Range....
```

#### 拆离子任务的任务异常

清单 14-22 展示了拆离子任务的任务异常处理示例。

清单 14-22. 拆离子任务的任务异常示例

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            int limit = new Random().Next(Int32.MaxValue);

            var evenNumbersTask = Task.Factory.StartNew(() =>
            {
                var r = Task.Factory.StartNew(() =>
                {
                    Enumerable.Range(1, limit).Count(item =>
                    {
                        if (item == Int16.MaxValue)
                            /* 超出范围的异常将与框架提供的原始异常消息拼接 */
                            throw new ArgumentOutOfRangeException(
                                                   "Out of Range....");
                        return item % 2 == 0;
                    });
                });
                r.Wait();
            });

            try
            {
                evenNumbersTask.Wait(); /* 等待异常发生 */
            }
            catch (AggregateException aggregateException)
            {
                aggregateException
                    .Flatten()
                    .InnerExceptions
                    .Where(item => item is ArgumentOutOfRangeException)
                    .ToList()   /* 包含 ArgumentOutOfRangeException */
                    .ForEach(age => Console.WriteLine(age.Message));
            }
        }
    }
}
```

该程序将产生以下输出：

```text
Specified argument was out of the range of valid values.
Parameter name: Out of Range....
```


## 使用 Async 和 Await 进行异步编程

在本章前面，你学习了如何使用 `Task` 类手动设置延续代码块来编写异步方法。本节将探讨如何利用 C# 5.0 的新特性——`async` 和 `await` 关键字——来编写异步方法，而无需手动设置延续代码块。使用这些关键字，你将能够编写出与同步代码结构相同且同样简洁的异步代码。

C# 5.0 中的异步函数易于编写和处理，例如在 I/O 密集型应用和 CPU 密集型应用中。如前所述，当使用 `Task` 类进行异步操作时，你可以指定异步操作的延续，但需要手动设置。而在异步函数中使用 `await` 表达式时，你可以将延续的设置交给 C# 编译器，它会为你生成延续代码块。C# 编译器会利用它找到的第一个 `await` 语句之后的剩余代码来实现延续代码块。因此，为异步函数设置延续代码块的责任落在了 C# 编译器身上，而不是你。

由于可以将这一任务交给 C# 编译器，你就能编写出保持逻辑结构的代码，并消除异步操作中可能出现的许多流程问题。异步函数使用 `async` 和 `await` 关键字，需要满足以下几个要素：

-   在 C# 中，由 `async` 和 `await` 定义的异步函数，其返回类型只能是 `void`、`Task` 或 `Task<T>` 中的一种。
-   要创建一个异步函数，必须使用 `async` 修饰符进行标记；没有 `async` 修饰符的函数则被称为同步函数。
-   异步方法的执行与同步方法不同，因为其执行是非连续的。使用 `await` 语句，异步方法的执行可以被挂起，然后通过延续恢复执行。

接下来的小节将更深入地探讨 `async` 和 `await` 关键字及其用法，之后我们还将探索 C# 5.0 中异步实现机制的幕后工作原理，例如异步行为如何通过状态机实现，以及异步任务如何被调度到 `ThreadPool`。

### Async 修饰符

`async` 是用于将方法标记为异步函数的修饰符，没有 `async` 修饰符的函数被称为同步函数。`async` 修饰符的语法如下：

-   在方法中使用 `async` 修饰符：`async(可选) 方法签名`
-   在 Lambda 表达式中使用 `async` 修饰符：`async (可选) 匿名函数签名 => 匿名函数体`
-   在匿名方法表达式中使用 `async` 修饰符：`async(可选) delegate 显式匿名函数签名(可选) 代码块`

清单 14-23 展示了使用 `async` 修饰符定义的异步方法示例。

***清单 14-23.** 异步示例*

```csharp
using System;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task showNumber = ShowEvenNumbers();
            Console.ReadLine();
        }

        /* 用于定义异步方法的 async 修饰符 */
        public static async Task ShowEvenNumbers()
        {
            await Task.Run(() => Console.WriteLine("Async Function"));
        }
    }
}
```

该程序将产生以下输出：

```
Async Function
```

清单 14-24 展示了另一个异步方法的示例，该方法使用 `async` 修饰符定义并返回 `Task`。

***清单 14-24.** 具有不同返回语句的异步方法示例*

```csharp
using System;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task showNumber = ShowEvenNumbers();
            Console.ReadLine();
        }

        /* 用于定义异步方法的 async 修饰符 */
        public static async Task<int> ShowEvenNumbers()
        {
            return await Task.Run(() =>
            {
                Console.WriteLine("Async Function");
            });
        }
    }
}
```

清单 14-24 产生了以下编译时错误，因为 `ShowEvenNumbers` 方法中的 `return` 语句未返回任何整数值。

```
Error        150        Cannot implicitly convert type 'void' to 'int'
```

如果使用 `Task<T>` 作为异步方法的返回类型，则返回表达式必须能够隐式转换为 `T` 类型。例如，如果返回类型是 `Task<string>`，那么异步方法的返回表达式必须是 `string` 类型。

在公共语言运行时（CLR）找到第一个 `await` 表达式之前，返回 `Task` 的异步方法的初始调用与同步函数相同。


### Await

`await` 表达式用于挂起异步函数的执行，直到被等待的任务完成其操作。在清单 14-23 和 14-24 中，`await` 关键字被用在异步方法中。`await` 表达式的文法如下：

`unary-expression:`

`…`
`await-expression`
`await-expression:`
`await unary-expression`
`statement-expression:`
`…`
`await-expression`

当 `await` 用于标记了 `async` 修饰符的方法中时，`await` 表达式是允许的，否则编译器将产生编译时错误：

`The 'await' operator can only be used within an async method`

如果 `Task` (`T`) 被用在 await 表达式 (`AE`) 中，`await` 关键字就用于等待该任务，例如：

`AE = await T`

那么 `T` 必须有一个无参数的 `GetAwaiter` 方法，该方法返回类型 `R`，且 `R` 包含以下可访问成员：

`bool IsCompleted {get;}`
`void OnCompleted (Action);`
`void GetResult(); or`
`o GetResult(); where o refers to a type`

当 C# 编译器在源代码中发现 `await` 关键字时，它会编译该 `await` 语句，例如：

`从 Task (T) 获取 awaiter (A)`
`如果 T 中存在 A，则`
`         使用 A 的 OnCompleted 方法设置延续。`

然后 C# 编译器会计算 `await` 表达式：

> 1.  从 `await Task T` 后面的表达式获取类型为 `TaskAwaiter` 的 awaiter `A`。`TaskAwaiter` 用于为异步函数设置延续，并从异步函数获取结果。`TaskAwaiter` 在 `mscorlib.dll` 程序集中被定义为一个 `struct`，其定义如清单 14-25 所示。
>     
>     *清单 14-25. `TaskAwaiter` 的定义*
>     
>     ```
>     public struct TaskAwaiter : ICriticalNotifyCompletion, INotifyCompletion
>     {
>         public bool IsCompleted                                 {}
>         public void OnCompleted(Action continuation)            {}
>         public void UnsafeOnCompleted(Action continuation)      {}
>         public void GetResult()                                 {}
>     }
>     ```
> 2.  接着，CLR 通过检查 awaiter `A` 的 `IsCompleted` 属性来查看任务是否已完成。
> 3.  如果 `IsCompleted` 属性返回 true，则关联的延续将被执行；如果返回 false，则执行将被挂起，程序控制权将返回给调用此异步方法的方法。
> 4.  当被等待的任务完成时，CLR 会执行 `TaskAwaiter` 结构体中的 `GetResult` 方法，并将结果返回给异步函数的调用者；否则不返回任何结果。

### 基于 Async 和 Await 的异步程序分析

我们在上一节中探讨了 C# 的两个关键特性：`async` 和 `await`。本节将更详细地探讨 C# 编译器如何编译基于 `async` 和 `await` 的异步方法。

清单 14-26 演示了基于 `async` 和 `await` 的异步方法。该程序用于确定指定数字范围内的偶数个数。当程序在 `ShowEvenNumbers` 方法中执行异步操作时，`Main` 方法中的 `for` 循环块将模拟执行其他长时间运行的操作，以便你能从异步操作获得输出。

*清单 14-26. 异步程序示例*

```
using System;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Console.WriteLine("{0,15}{1,46}{2,15}",
                              "Method", "Description", "Thread Id");
            Console.WriteLine("{0,15}{1,46}{2,15}",
                "Main", "Start Processing.....",
                Thread.CurrentThread.ManagedThreadId);

            /* 调用异步方法 */
            Task showNumber = ShowEvenNumbers();

            /* for 循环用于模拟当异步操作执行其任务时，其他某些操作正在执行 */
            for (int i = 0; i < Int64.MaxValue; ++i)
                if (i % Int32.MaxValue == 0)
                    Console.WriteLine("{0,15}{1,46}{2,15}",
                        "Main", "something else is doing......",
                        Thread.CurrentThread.ManagedThreadId);
                /* 检查 Task 是否已完成 */
                else if (showNumber.IsCompleted)
                    break;

            Console.WriteLine("{0,15}{1,46}{2,15}",
                "Main", "Finished execution",
                Thread.CurrentThread.ManagedThreadId);
            Console.ReadLine();
        }

        public static async Task ShowEvenNumbers()
        {
            Console.WriteLine("{0,15}{1,46}{2,15}", "ShowEvenNumbers",
                "Processing is continuing.....",
                Thread.CurrentThread.ManagedThreadId);
            int limit = new Random().Next(Int32.MaxValue);
            string range = string.Format("({0},{1})", 1, limit);

            /* 初始化并安排一个稍后运行的 Task */
            Task<int> evenNumbersTask = Task.Run(
                () => Enumerable.Range(1, limit).Count(item => item % 2 == 0));

            /* await 语句通过设置延续代码块（在 Task 完成其工作后执行）来等待 Task 完成 */
            int count = await evenNumbersTask;

            /* 以下代码块将用作 evenNumbersTask 的延续代码块，
             * 并由 C# 编译器进行设置。 */
            Console.WriteLine("{0,15}{1,46}{2,15}", "ShowEvenNumbers",
                string.Format("In {0} Total: {1} On Thread", range, count),
                Thread.CurrentThread.ManagedThreadId);
            Console.WriteLine("{0,15}{1,46}{2,15}", "ShowEvenNumbers",
                "Processing is finished.....",
                Thread.CurrentThread.ManagedThreadId);
        }
    }
}
```

该程序将产生输出结果。

```
          Method                                     Description  Thread Id
            Main                          开始处理.....          1
ShowEvenNumbers                   处理继续.....          1
            Main                   正在做其他事情......          1
            Main                   正在做其他事情......          1
            Main                   正在做其他事情......          1
ShowEvenNumbers    在 (1,1507146102) 总计: 753573051 线程上          3
ShowEvenNumbers                     处理完成.....          3
            Main                              执行结束          1
```

从清单 14-26 的输出可以看出，`Main`方法启动处理并调用`ShowEvenNumbers`方法，后者通过将`Task`分配给调度器（在有能力时执行）来开始该过程，然后返回到`Main`方法执行其他操作。所有这些操作都在同一个线程中执行，如清单 14-26 的输出所示。稍后，`ShowEvenNumbers`方法显示它已处理完结果并继续执行其余操作，例如，从`ShowEvenNumbers`方法的延续部分在控制台上显示`"Processing is finished"`。`ShowEvenNumbers`的所有处理都在线程 3 中执行，该线程与其他线程不同，但调度控制会继续将计划任务分配到可用线程上。图 14-7 演示了 C#中`async`方法的基本控制流。

![images](img/9781430248606_Fig14-07.jpg)

***图 14-7.*** 异步程序的基本流程

当清单 14-26 开始执行时，它从`Main`方法开始，一直执行到步骤 1。从那里开始，CLR 按照以下步骤执行程序，如图 14-7 中的编号所示：

> 1.  程序控制转移到`ShowEvenNumbers`方法。
> 2.  CLR 继续执行`ShowEvenNumbers`方法中的语句，例如在控制台上显示初始消息`"Processing is continuing"`，生成`Random`数字，并实例化任务。
> 3.  当 CLR 遇到`await`表达式以执行任务时，它将延续分配给任务的等待器（awaiter）并暂停执行。
> 4.  程序控制立即返回到`Main`方法中离开的位置，即步骤 1 中调用`ShowEvenNumbers`方法的那一点。
> 5.  CLR 将继续执行`Main`方法中的其余语句。
> 6.  稍后，当等待的任务（步骤 3 中）完成时，它将到达图 14-7 中标记为步骤 6 的点，以完成其余操作的执行，包括`ShowEvenNumbers`方法中`await`表达式之后设置的所有语句（作为步骤 3 中的延续）。
> 7.  CLR 完成`ShowEvenNumbers`方法。

这解释了 C#中基于`async`和`await`的异步编程所使用的最基本的高级工作流。后续章节将进一步探讨 C#中这些异步方法的操作。

## 异步幕后

在.NET Framework 4.5 中，任何标记有`async`关键字的方法都被视为 C#中的异步方法。C#编译器将执行必要的转换，使用任务异步模式（TAP）以异步方式实现该方法。

C#编译器将异步方法编译成两个重要的代码块：

> *   *存根方法（Stub method）*包含异步方法的初始设置信息，包括生成与`AsyncTaskMethodBuilder`类相关的代码，并启动由 C#编译器为基于`async`的方法生成的状态机。
> *   *状态机（State machine）*维护异步方法的状态，例如，如前所述，基于`async`的方法通过分配延续以供稍后处理来恢复其执行。这个状态机维护方法在恢复启动之前所处的状态、恢复启动之后将处于的状态，或者方法完成执行后将执行的操作。

本节将探讨 C#编译器如何为基于`async`的方法生成必要的代码，以及这些生成的代码在运行时如何工作。

### 编译时的异步

图 14-8 演示了 C#编译器如何重新编译基于`async`的方法。使用.NET Reflector 工具对清单 14-26 生成的可执行文件进行反编译，以探索为`ShowEvenNumbers`方法生成的存根方法和状态机，如图 14-8 所示。

![images](img/9781430248606_Fig14-08.jpg)

***图 14-8.*** C#编译器为异步方法生成的代码

图 14-8 演示了 C#编译器将`ShowEvenNumbers`方法编译成两个代码块：

> *   存根方法用于启动 C#编译器为`ShowEvenNumbers`方法生成的状态机。它将用默认值 –1 初始化状态机并启动它。
> *   状态机是`ShowEvenNumbers`异步方法的核心，它维护操作的状态，以便稍后恢复操作时使用。

下一节将探讨 C#编译器为`ShowEvenNumbers`方法生成的存根方法和状态机。

#### 异步方法的存根方法

C# 编译器为清单 14-26 中展示的 `ShowEvenNumbers` 异步方法生成了存根方法，如清单 14-27 所示。

*清单 14-27. 存根方法的 IL 版本*

```
.method public hidebysig static class
        [mscorlib]System.Threading.Tasks.Task
        ShowEvenNumbers() cil managed
{
    /* 代码已省略 */
    .maxstack 2
    .locals init (
        [0] valuetype Ch14.Program/<ShowEvenNumbers>d__5 d__,
        [1] class [mscorlib]System.Threading.Tasks.Task task,
        [2] valuetype   
            [mscorlib]System.Runtime.CompilerServices.AsyncTaskMethodBuilder
            builder)

    L_0000: ldloca.s d__

    /* 它创建 AsyncTaskMethodBuilder 并存入 <>t__builder 字段 */        
    L_0002: call valuetype
            [mscorlib]System.Runtime.CompilerServices.AsyncTaskMethodBuilder
            [mscorlib]System.Runtime.CompilerServices.AsyncTaskMethodBuilder::
            Create()

    L_0007: stfld valuetype
            [mscorlib]System.Runtime.CompilerServices.AsyncTaskMethodBuilder
            Ch14.Program/<ShowEvenNumbers>d__5::<>t__builder

    L_000c: ldloca.s d__

     /* 以默认值 -1 初始化状态机 */
    L_000e: ldc.i4.m1
    L_000f: stfld int32 Ch14.Program/<ShowEvenNumbers>d__5::<>1__state

    L_0014: ldloca.s d__
    L_0016: ldfld valuetype
            [mscorlib]System.Runtime.CompilerServices.AsyncTaskMethodBuilder
            Ch14.Program/<ShowEvenNumbers>d__5::<>t__builder
    L_001b: stloc.2
    L_001c: ldloca.s builder
    L_001e: ldloca.s d__

    /* 通过执行 AsyncTaskMethodBuilder 的 Start 方法来启动状态机 */
    L_0020: call instance
            void
            [mscorlib]System.Runtime.CompilerServices.AsyncTaskMethodBuilder::
            Start<valuetype Ch14.Program/<ShowEvenNumbers>d__5>(!!0&)

    L_0025: ldloca.s d__
    L_0027: ldflda valuetype
            [mscorlib]System.Runtime.CompilerServices.AsyncTaskMethodBuilder
            Ch14.Program/<ShowEvenNumbers>d__5::<>t__builder

    /* 获取已初始化并调度稍后执行的任务 */
    L_002c: call instance class
            [mscorlib]System.Threading.Tasks.Task
            [mscorlib]System.Runtime.CompilerServices.AsyncTaskMethodBuilder::
            get_Task()

    L_0031: stloc.1
    L_0032: br.s L_0034
    L_0034: ldloc.1
    L_0035: ret
}
```

这个存根方法是 C# 编译器为基于 `async` 的 `ShowEvenNumbers` 方法生成的一段重要代码。它负责以初始值 –1 启动生成的状态机 `<ShowEvenNumbers>d__5`（该值在 `L_000f` 处通过设置状态机的 `<>1__state` 字段完成）。在 `L_0020` 处，它会调用 `AsyncTaskMethodBuilder` 类的 `Start` 方法来启动状态机 `<ShowEvenNumbers>d__5`。随后它调用 `AsyncTaskMethodBuilder` 类的 `get_Task` 方法以获取任务（无论是否完成），该任务将用于访问 `Task` 类的任何结果，或用于获取任务的状态。

#### 异步方法的状态机

清单 14-28 展示了 C# 编译器为清单 14-26 生成的状态机 `<ShowEvenNumbers>d__5`。

*清单 14-28. 编译器生成的状态机*

```
private struct <ShowEvenNumbers>d__5 : IAsyncStateMachine
{
    public  int                                   <>1__state;
    public  AsyncTaskMethodBuilder                <>t__builder;
    private object                                <>t__stack;
    private TaskAwaiter<int>                      <>u__$awaiter9;
    public  int                                    <count>5__8;
    public  Task<int>                             <evenNumbersTask>5__7;
    public  string                                 <range>5__6;
    public  Program.<>c__DisplayClass2            CS$<>8__locals3;

    private void MoveNext()
    {
        try
        {
            TaskAwaiter<int> CS$0$0001;
            bool <>t__doFinallyBodies = true;

            switch (this.<>1__state)
            {
                case -3:
                    goto Label_0196;

                case 0:
                    break;

                default:
                    this.CS$<>8__locals3 = new Program.<>c__DisplayClass2();

                    Console.WriteLine("{0,15}{1,46}{2,15}", "ShowEvenNumbers",
                        "Processing is continuing.....",
                        Thread.CurrentThread.ManagedThreadId);

                    this.CS$<>8__locals3.limit = new Random().Next(0x7fffffff);
                    this.<range>5__6 = string.Format("({0},{1})",
                                  1, this.CS$<>8__locals3.limit);

                    this.<evenNumbersTask>5__7 = Task.Run<int>(
                        new Func<int>(
                                this.CS$<>8__locals3.<ShowEvenNumbers>b__0));

                    CS$0$0001 = this.<evenNumbersTask>5__7.GetAwaiter();

                    if (CS$0$0001.IsCompleted)
                    {
                        goto Label_0104;
                    }
                    this.<>1__state = 0;
                    this.<>u__$awaiter9 = CS$0$0001;

                    this.<>t__builder.AwaitUnsafeOnCompleted<TaskAwaiter<int>,
                            Program.<ShowEvenNumbers>d__5>(
                                          ref CS$0$0001, ref this);
                    <>t__doFinallyBodies = false;

                    return;
            }

            CS$0$0001 = this.<>u__$awaiter9;
            this.<>u__$awaiter9 = new TaskAwaiter<int>();
            this.<>1__state = -1;

        Label_0104:
            int introduced6 = CS$0$0001.GetResult();

            CS$0$0001 = new TaskAwaiter<int>();

            int CS$0$0003 = introduced6;
            this.<count>5__8 = CS$0$0003;
            Console.WriteLine("{0,15}{1,46}{2,15}", "ShowEvenNumbers",
                string.Format("In {0} Total: {1} On Thread",
                    this.<range>5__6, this.<count>5__8),
                    Thread.CurrentThread.ManagedThreadId);
            Console.WriteLine("{0,15}{1,46}{2,15}", "ShowEvenNumbers",
                "Processing is finished.....",
                Thread.CurrentThread.ManagedThreadId);
        }
        catch (Exception <>t__ex)
        {
            this.<>1__state = -2;
            this.<>t__builder.SetException(<>t__ex);
            return;
        }
    Label_0196:
        this.<>1__state = -2;
        this.<>t__builder.SetResult();
    }

    /* 代码已省略 */
}
```

##### 状态机中的字段

C# 编译器会为状态机所拥有的每个字段生成相应的字段，如表 14.1 所示。

![images](img/tab_14_1.jpg)

![images](img/tab_14_1a.jpg)

根据 `async` 方法中使用的局部变量数量和具体情况，生成的字段可能会有所不同。

##### 状态机中的方法

C# 编译器为状态机生成两个方法：

> *   `MoveNext`：该方法包含 `switch` 块，用于根据状态机当前的状态控制操作。
> *   `SetStateMachine`：该方法用于设置状态机。

### 运行时中的异步

当 CLR 开始执行基于`async`的异步方法时，它从存根方法开始执行，以启动并运行状态机、调度任务，并在有需要时为任务设置延续（continuation），然后将异步任务交给调度器，等待后续调度执行。CLR 执行以下操作：

> *   启动状态机
> *   调度任务
> *   设置延续
> *   执行任务
> *   执行延续

本节将深入探讨这些步骤的细节，展示 CLR 如何在运行时执行基于`async`的异步方法。在清单 14-27 的`L_0002`处，CLR 通过调用`AsyncTaskMethodBuilder`类的`Create`方法实例化了`AsyncTaskMethodBuilder`类的一个实例。`Create`方法随后实例化了一个`AsyncTaskMethodBuilder`类的对象：

```csharp
public static AsyncTaskMethodBuilder Create()
{
    return new AsyncTaskMethodBuilder();
}
```

实例化`AsyncTaskMethodBuilder`类之后，CLR 按照后续小节描述的方式执行剩余的异步代码。

#### 启动状态机

CLR 使用之前创建的`AsyncTaskMethodBuilder`，通过调用其`Start`方法来启动状态机`<ShowEvenNumbers>d__5`（如图 14-9 中的步骤 1）。CLR 将初始化后的状态机`<ShowEvenNumbers>d__5`从存根方法作为输入传递给`AsyncTaskMethodBuilder`类的`Start`方法。清单 14-29 展示了`AsyncTaskMethodBuilder`类中的`Start`方法。

***清单 14-29.** `AsyncTaskMethodBuilder`类的`Start`方法*

```csharp
.method public hidebysig instance void Start<(System.Runtime.CompilerServices.IAsyncStateMachine) TStateMachine>(!!TStateMachine& stateMachine) cil managed
{
    .custom instance void
    System.Diagnostics.DebuggerStepThroughAttribute::.ctor()
    .custom instance void __DynamicallyInvokableAttribute::.ctor()
    .maxstack 8
    L_0000: ldarg.0
    L_0001: ldflda valuetype
       System.Runtime.CompilerServices.AsyncTaskMethodBuilder'1
        <valuetype System.Threading.Tasks.VoidTaskResult>
        System.Runtime.CompilerServices.AsyncTaskMethodBuilder::m_builder
    L_0006: ldarg.1
    L_0007: call instance void
       System.Runtime.CompilerServices.AsyncTaskMethodBuilder'1
        <valuetype System.Threading.Tasks.VoidTaskResult>::
        Start<!!TStateMachine>(!!0&)
    L_000c: ret
}
```

`Start`方法内部在清单 14-29 的`L_0007`处调用了`AsyncTaskMethodBuilder<VoidTaskResult>`类的`Start`方法。清单 14-30 展示了`AsyncTaskMethodBuilder<TResult>`类的`Start`方法。

***清单 14-30.** `AsyncTaskMethodBuilder<TResult>`类的`Start`方法*

```csharp
.method public hidebysig instance void Start
        <(System.Runtime.CompilerServices.IAsyncStateMachine) TStateMachine>
        (!!TStateMachine& stateMachine) cil managed
{
    .custom instance void System.Diagnostics.DebuggerStepThroughAttribute::.ctor()
    .custom instance void __DynamicallyInvokableAttribute::.ctor()
    .maxstack 8
    L_0000: ldarg.0

    L_0001: ldflda valuetype
            System.Runtime.CompilerServices.AsyncMethodBuilderCore
            System.Runtime.CompilerServices
                  .AsyncTaskMethodBuilder'1<!TResult>::m_coreState
    L_0006: ldarg.1

    /* Call the Start method of the AsyncMethodBuilderCore which will
     * start the given state machine.*/
    L_0007: call instance
            void System.Runtime.CompilerServices.AsyncMethodBuilderCore::
            Start<!!TStateMachine>(!!0&)
    L_000c: ret
}
```

从清单 14-30 中可以看到，CLR 在`L_0007`处调用了`AsyncMethodBuilderCore`类的`Start`方法，并将接收到的状态机作为参数传递。`Start`方法内部的工作方式如反编译后的代码清单 14-31 所示。

***清单 14-31.** `AsyncMethodBuilderCore`类的`Start`方法*

```csharp
.method assembly hidebysig instance void Start
    <(System.Runtime.CompilerServices.IAsyncStateMachine) TStateMachine>
    (!!TStateMachine& stateMachine) cil managed
{
    .custom instance void  
            System.Security.SecuritySafeCriticalAttribute::.ctor()
    .custom instance void
            System.Diagnostics.DebuggerStepThroughAttribute::.ctor()
    .maxstack 3
    .locals init (
        [0] class System.Threading.Thread thread,
        [1] valuetype System.Threading.ExecutionContextSwitcher switcher)
/* Code removed */

    /* The CLR calls the MoveNext method from the state machine to do a
     * transition in the state machine */
    L_003b: callvirt instance void
            System.Runtime.CompilerServices.IAsyncStateMachine::MoveNext()

/* Code removed */
    .try L_002b to L_0042 finally handler L_0042 to L_004b
}
```

`AsyncMethodBuilderCore`类的`Start`方法调用了传入的状态机的`MoveNext`方法。图 14-9 展示了运行时中存根方法和状态机`<ShowEvenNumbers>d__5`的执行过程。

![images](img/9781430248606_Fig14-09.jpg)

***图 14-9.** 运行时中异步方法的存根（清单 14-27）和状态机（清单 14-28）*

在图 14-9 的步骤 2 中，CLR 进入状态机，此时状态机的默认值为 -1（由存根方法设置），然后执行状态机`<ShowEvenNumbers>d__5`中`switch`块的默认分支。CLR 通过`Task`类的`Run`方法，使用需要执行的操作实例化了一个`Task`对象。`Run`方法内部调用了`Task`类的`StartNew`方法：

```csharp
public static Task<TResult> Run<TResult>(Func<TResult> function)
{
    StackCrawlMark lookForMyCaller = StackCrawlMark.LookForMyCaller;
    return Task<TResult>.StartNew(
            null,
            function,
            new CancellationToken(),
            TaskCreationOptions.DenyChildAttach,
            InternalTaskOptions.None,
            TaskScheduler.Default,
            ref lookForMyCaller);
}
```

`StartNew`方法启动一个任务，并通过调用`Task`类的`ScheduleAndStart`方法来调度新创建的任务：

```csharp
internal static Task<TResult> StartNew(
    Task parent,
    Func<TResult> function,
    CancellationToken cancellationToken,
    TaskCreationOptions creationOptions,
    InternalTaskOptions internalOptions,
    TaskScheduler scheduler,
    ref StackCrawlMark stackMark)
{
    /*Code removed*/
    Task<TResult> task = new Task<TResult>(
        function,
        parent,
        cancellationToken,
        creationOptions,
        internalOptions | InternalTaskOptions.QueuedByRuntime,
        scheduler,
        ref stackMark);

    /* Schedules the Task to execute when it is scheduled or sometime
     * later on */
    task.ScheduleAndStart(false);
    return task;
}
```


### 计划任务

在图 14-9 的第 3 步中，`Task`类的`ScheduleAndStart`方法利用从`TaskScheduler`类继承的`ThreadPoolTaskScheduler`类的`QueueTask`方法将任务排队。`Task`类中的`m_taskScheduler`字段保存了`TaskScheduler`类的实例。`QueueTask`是定义在`TaskScheduler`类中的一个`abstract`方法：

```
protected internal abstract void QueueTask(Task task);
```

我们来看一下`ThreadPoolTaskScheduler`类中`QueueTask`方法的实现：

```
protected internal override void QueueTask(Task task)
{
    TplEtwProvider log = TplEtwProvider.Log;
    if (log.IsEnabled(EventLevel.Verbose, ~EventKeywords.None))
    {
        Task internalCurrent = Task.InternalCurrent;
        Task parent = task.m_parent;
        log.TaskScheduled(base.Id,
            (internalCurrent == null) ? 0 : internalCurrent.Id,
            task.Id,
            (parent == null) ? 0 : parent.Id,
            (int) task.Options);
    }
    if ((task.Options & TaskCreationOptions.LongRunning) !=
                                   TaskCreationOptions.None)
    {
        new Thread(s_longRunningThreadWork)
                  { IsBackground = true }.Start(task);
    }
    else
    {
        bool forceGlobal = (task.Options & TaskCreationOptions.PreferFairness)
                                    != TaskCreationOptions.None;
        ThreadPool.UnsafeQueueCustomWorkItem(task, forceGlobal);
    }
}
```

`ThreadPool`类中`UnsafeQueueCustomWorkItem`方法的实现如下：

```
internal static void UnsafeQueueCustomWorkItem
                               (IThreadPoolWorkItem workItem, bool forceGlobal)
{
    EnsureVMInitialized();
    try
    {
    }
    finally
    {
        ThreadPoolGlobals.workQueue.Enqueue(workItem, forceGlobal);
    }
}
```

字段`workQueue`属于`ThreadPoolWorkQueue`类，它会调用`Enqueue`方法，最终将任务排入`ThreadPool`：

```
public void Enqueue(IThreadPoolWorkItem callback, bool forceGlobal)
{
    /* 代码已省略 */
    else
    {
        QueueSegment queueHead = this.queueHead;
        while (!queueHead.TryEnqueue(callback))
        {
            Interlocked.CompareExchange<QueueSegment>(
                                ref queueHead.Next, new QueueSegment(), null);
            while (queueHead.Next != null)
            {
                Interlocked.CompareExchange<QueueSegment>(
                               ref this.queueHead, queueHead.Next, queueHead);
                queueHead = this.queueHead;
            }
        }
    }
    this.EnsureThreadRequested();
}
```

### 设置延续

在图 14-9 的第 4 步中，CLR 返回已初始化的任务。在第 5 步中，完成任务初始化和调度后，CLR 通过检查第 4 步中从任务返回的等待器（awaiter）来判断任务是否已完成。如果任务尚未完成，则在该任务中设置延续（continuation）或恢复代码，即回调代码块。

在第 6 步中，程序控制权立即返回到`async`存根方法中 CLR 调用`Start`方法的位置（即存根方法代码清单 14-27 中的`L_0020`处）。

在第 7 步中，CLR 通过调用`L_002c`处的`get_Task`方法从`AsyncTaskMethodBuilder`获取任务，并将其返回给`async`方法`ShowEvenNumbers`的调用方。然后 CLR 继续执行调用方方法（即`Main`方法）中的操作（如果有的话）。

在第 8 步中，稍后，排入`ThreadPool`的任务将被操作系统调度程序触发并开始执行，如以下代码所示：

```
internal static class _ThreadPoolWaitCallback
{
    [SecurityCritical]
    internal static bool PerformWaitCallback()
    {
        return ThreadPoolWorkQueue.Dispatch();
    }
}
```

### 执行已计划的任务

在第 9 步中，CLR 将任务从`ThreadPool`中出队，并执行分配给该任务的操作，例如`b__1`方法，如下代码所示：

```
private static bool <ShowEvenNumbers>b__1(int item)
{
    return ((item % 2) == 0);
}
```

在第 10 步中，CLR 执行`b__1`方法，并将新状态设置到状态机中。它调用状态机的`MoveNext`方法以进入下一个状态，并执行与关联状态相关的代码。

在第 11 步中，延续或恢复代码块将被执行，以完成`async`方法的处理。随后状态机的状态转换将开始工作，如图 14-10 所示。

![images](img/9781430248606_Fig14-10.jpg)

***图 14-10.** 状态机的状态转换*

当 CLR 执行状态机时，其默认值为–1，这会执行`switch`块的默认分支，将状态更新为 0，设置延续，然后返回调用方。此时状态机值被设置为 0，每次 CLR 尝试通过调用状态机的`MoveNext`方法进行另一次转换时，它都会从状态值 0 开始。因此它会执行`case 0`，这将跳出`switch`块并执行`Label_0104`处的代码块以获取等待器并将状态更新为–1。当 CLR 输入状态–3 时，程序控制权转移到`Label_0196`，将状态机的状态更新为–2，并设置结果以供状态机的调用方获取。

## 测试用例

以下各节将探讨基于`async`和`await`关键字的异步方法的几种常见场景。


```markdown
### 当没有返回类型时

在设计程序时，你可能需要触发一个任务，但不等待该任务完成并返回结果。执行异步操作时，可以通过使用 `FireAndForget` 任务来实现这一点。要编写 `FireAndForget` 任务，你需要在基于 `async` 的方法中返回 `void`，而不是 `Task` 或 `Task<TResult>`。在 `FireAndForget` 任务中，C# 编译器在为其生成存根方法时不会生成并返回任何任务，因此调用方无法跟踪基于 `FireAndForget` 的任务的完成状态或状态。清单 14-32 展示了使用 `async` 和 `await` 语句的 `FireAndForget` 任务示例。

**清单 14-32. 异步方法返回 void 的示例**

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            FireAndForget();

            for (int i = 0; i < Int32.MaxValue; ++i)
            {
                if (i % (Int16.MaxValue*999) == 0)
                    Console.Write(".");
            }
            Console.ReadLine();
        }

        public static async void FireAndForget()
        {
            var evenNumbersTask = Task.Run(
                () =>
                {
                    Enumerable.Range(1, 5).ToList().ForEach(itemOuter =>
                    {
                        int limit = new Random().Next(Int16.MaxValue * 999);
                        var result = Enumerable.Range(
                        itemOuter, limit).Count(item =>
                        {
                            return item % 2 == 0;
                        });
                        Console.WriteLine(
                           "\nProcessing and processed result {0}.", result);
                    });
                });
            await evenNumbersTask;
        }
    }
}
```

该程序将产生以下输出：

```text
..
Processing and processed result 7689415.
Processing and processed result 335471.
..
Processing and processed result 6208074.
Processing and processed result 3476038.
.
Processing and processed result 1138061.
.............................................................
```

异步方法返回 `void` 与返回 `Task` 的区别在于：返回 `void` 的异步方法不能被等待。如果你向清单 14-32 中添加另一个方法：

```csharp
public static async void FireAndForget2()
{
    await FireAndForget();
}
```

C# 编译器将报错并显示以下错误信息：

```text
'Ch14.Program.FireAndForget()' does not return a Task and cannot be awaited. Consider changing
it to return Task.
```

如果要等待任何异步方法，该异步方法需要返回 `Task` 或 `Task<TResult>`。C# 编译器生成的存根方法不会为返回 `void` 的 `async` 方法返回 `Task`，因此没有什么可以等待的。所以你可以看到，对于 `FireAndForget` 方法，由于它不返回 `Task`，也就没有什么可以等待的。

让我们看看 C# 编译器为清单 14-32 中的 `FireAndForget` 方法生成的存根方法，如清单 14-33 所示。

**清单 14-33. C# 编译器为 清单 14-32 生成的存根方法**

```text
.method public hidebysig static void FireAndForget() cil managed
{
    /* code removed */
    .maxstack 2
    .locals init (
        [0] valuetype Ch14.Program/<FireAndForget>d__6 d__,
        [1] valuetype  
            [mscorlib]System.Runtime.CompilerServices.AsyncVoidMethodBuilder
            builder)
    L_0000: ldloca.s d__

    L_0002: call valuetype
            [mscorlib]System.Runtime.CompilerServices.AsyncVoidMethodBuilder
             [mscorlib]System.Runtime.CompilerServices.AsyncVoidMethodBuilder::
            Create()
    L_0007: stfld valuetype
            [mscorlib]System.Runtime.CompilerServices.AsyncVoidMethodBuilder
              Ch14.Program/<FireAndForget>d__6::<>t__builder
    L_000c: ldloca.s d__

    L_000e: ldc.i4.m1
    L_000f: stfld int32 Ch14.Program/<FireAndForget>d__6::<>1__state
    L_0014: ldloca.s d__

    L_0016: ldfld valuetype
            [mscorlib]System.Runtime.CompilerServices.AsyncVoidMethodBuilder
             Ch14.Program/<FireAndForget>d__6::<>t__builder
    L_001b: stloc.1
    L_001c: ldloca.s builder
    L_001e: ldloca.s d__

   /* State machine has  been started */
    L_0020: call instance void
            [mscorlib]System.Runtime.CompilerServices.AsyncVoidMethodBuilder::
              Start<valuetype Ch14.Program/<FireAndForget>d__6>(!!0&)

    /* There has not been return any Task from this Stub method */
    L_0025: br.s L_0027

    /* This method does not return  */
    L_0027: ret
}
```

清单 14-33 显示 CLR 不会返回 `Task` 作为结果，因此无法从 `FireAndForget` 方法获取状态。它仅用于调用，并将所有操作交给调用方法。

### 当异步方法中存在多个 Await 语句时

清单 14-34 展示了在程序中使用多个 `await` 语句的示例。

**清单 14-34. 多个 Await 语句**

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            MultipleAwait();

            for (int i = 0; i < Int16.MaxValue * 8; ++i)
            {
                if (i / byte.MaxValue==0)
                    Console.Write(">");
            }
            Console.WriteLine("Operation is completed.");
            Console.ReadLine();
        }
        public static async void MultipleAwait()
        {
            await EvenNumbers();
            await EvenNumbers();
        }

        public static async Task EvenNumbers()
        {
            int limit = new Random().Next(Int16.MaxValue);
            Task<int> evenNumbersTask = Task.Run(
                 () => Enumerable.Range(1, limit).Count(
               item => item % 2 == 0));
            await evenNumbersTask;
            Console.WriteLine("\n" + evenNumbersTask.Result);
        }
    }
}
```

该程序将产生以下输出：

```text
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
11635
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
8954
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>Operation is completed.
```
```


### 用户界面中的异步

到目前为止，你已经在控制台应用程序中看到了`async`方法的使用。代码清单 14-35 展示了图形用户界面(GUI)应用程序中使用`async`方法的示例。

**代码清单 14-35. GUI 异步示例**

```
using System;
using System.Linq;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Ch14_GUI
{
    public partial class EvenNumberDisplayWindow : Form
    {
        public EvenNumberDisplayWindow()
        {
            InitializeComponent();
        }

        private void btnProcess_Click(object sender, EventArgs e)
        {
            ShowEvenNumbers();
        }
        public async Task ShowEvenNumbers()
        {
            int limit = new Random().Next(Int32.MaxValue);
            string range = string.Format("({0},{1})", 1, limit);

            Task<int> evenNumbersTask = Task.Run(
                () => Enumerable.Range(1, limit).Count(item => item % 2 == 0));

            int count = await evenNumbersTask;
            txtEvenNumbers.Text = count.ToString();
        }

        private void btnCurrentTime_Click(object sender, EventArgs e)
        {
            txtCurrentTime.Text = DateTime.Now.ToLongTimeString();
        }
    }
}
```

该程序将产生如图图 14-11 所示的输出。

![images](img/9781430248606_Fig14-11.jpg)

**图 14.11. 使用 GUI 异步方法产生的输出**

## 基于任务的异步模式

基于任务的异步模式(TAP)用于在.NET Framework 中实现异步方法。它建立在`Task`和`Task<TResult>`类型的基础之上。当你定义遵循 TAP 的方法时，需要遵循一些规则，例如，它必须返回`Task`或`Task<TResult>`，并且除了任务组合器(如`WhenAll`、`WhenAny`)之外，方法要标记`async`。在 TAP 方法中，你还可以使用`CancellationToken`设置取消以在运行时取消任务，或者使用`IProgress<T>`获取正在运行任务的进度状态。下一节将探讨`Cancellation`和`IProgress`。

### 使用取消功能取消正在运行的任务

对于一个响应式系统来说，在执行长时间运行的操作时允许用户随时取消任务是常见的行为。对于异步操作，我们也希望能够随时取消任务。你可以通过使用取消标志来实现这一点，例如`CancellationToken`，这是在`mscorlib.dll`程序集的`System.Threading`命名空间中引入的一个类型。代码清单 14-36 展示了`CancellationToken`结构体的定义。

**代码清单 14-36. CancellationToken 结构体**

```
public struct CancellationToken
{
    public static CancellationToken None                                     {}
    public bool IsCancellationRequested                                      {}
    public bool CanBeCanceled                                                {}
    public System.Threading.WaitHandle WaitHandle                            {}
    public CancellationToken(bool canceled)                                  {}
    public CancellationTokenRegistration Register(Action callback)           {}
    public CancellationTokenRegistration Register
              (Action callback, bool useSynchronizationContext)              {}
    public CancellationTokenRegistration Register(Action<object> callback,  
                                             object state)                   {}
    public CancellationTokenRegistration Register(
        Action<object> callback, object state, bool useSynchronizationContext){}
    public bool Equals(CancellationToken other)                              {}
    public override bool Equals(object other)                                {}
    public override int GetHashCode()                                        {}
    public static bool operator ==
                  (CancellationToken left, CancellationToken right)          {}
    public static bool operator !=
                  (CancellationToken left, CancellationToken right)          {}
    public void ThrowIfCancellationRequested()                               {}   
}
```

`CancellationToken`是通过`CancellationTokenSource`创建的，后者也在`mscorlib.dll`程序集的`System.Threading`命名空间中定义。代码清单 14-37 展示了`CancellationTokenSource`结构体的定义。

**代码清单 14-37. CancellationTokenSource 结构体**

```
public class CancellationTokenSource : IDisposable
{
    static CancellationTokenSource()                               {}
    public CancellationTokenSource()                               {}
    public CancellationTokenSource(int millisecondsDelay)          {}
    public CancellationTokenSource(TimeSpan delay)                 {}
    public void Cancel()                                           {}
    public void Cancel(bool throwOnFirstException)                 {}
    public void CancelAfter(int millisecondsDelay)                 {}
    public void CancelAfter(TimeSpan delay)                        {}
    public static CancellationTokenSource
        CreateLinkedTokenSource(params CancellationToken[] tokens) {}
    public static CancellationTokenSource
        CreateLinkedTokenSource(CancellationToken token1,
                               CancellationToken token2)           {}
    public void Dispose()                                          {}
    public bool IsCancellationRequested                            {}    
    public CancellationToken Token                                 {}    
}
```

该源对象的`Token`属性返回`CancellationToken`，当源对象的`Cancel`方法被调用时，可以使用该令牌发出信号，如代码清单 14-38 所示。

**代码清单 14-38. 异步方法中任务取消的示例**

```
using System;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            CancellationTokenSource cancelSource = new CancellationTokenSource();

            /* Initialize the Task with the cancel Token from
             * the CancellationTokenSource */
            Task showNumber = ShowEvenNumbers(cancelSource.Token);

            /* Following for-loop simulates as something else is going on */
            for (int i = 0; i < Int64.MaxValue; ++i)
                if (i == byte.MaxValue)
                {
                    /* Call the Cancel method to cancel the task in sometime
                     * when the Task was executing it's Task*/
                    cancelSource.Cancel();
                    break;
                }
            Console.WriteLine("Cancel");
            Console.ReadLine();
        }

        public static async Task ShowEvenNumbers(CancellationToken cancelToken)
        {
            int limit = new Random().Next(Int32.MaxValue);
            string range = string.Format("({0},{1})", 1, limit);
            /* Pass the cancel token to the Task  */
            Task<int> evenNumbersTask = Task.Run(
                () => Enumerable.Range(1, limit).Count(
              item => item % 2 == 0), cancelToken);
            int count = await evenNumbersTask;
        }
    }
}
```

该程序将产生以下输出：

```
Cancel
```



### 使用 `IProgress<T>` 和 `Progress` 显示正在运行的任务的进度

当使用异步方法时，能够查看操作的进度状态是很有帮助的。要实现这一点，可以使用 `Progress<T>` 类的 `Report` 方法，传入一个 `Action` 委托，该委托会在任务进度发生变化时被触发。`Progress<T>` 类实现了 `IProgress<T>`，后者定义在 `mscorlib.dll` 程序集的 `System` 命名空间中。清单 14-39 展示了 `IProgress<T>` 和 `Progress<T>` 类的定义。

**清单 14-39.** `IProgress<in T>` 和 `Progress<T>` 的用法

```
public interface IProgress<in T>
{
    void Report(T value);
}

public class Progress<T> : IProgress<T>
{
    public event EventHandler<T> ProgressChanged                    {}
    public Progress()                                               {}
    public Progress(Action<T> handler)                              {}
    protected virtual void OnReport(T value)                        {}
    void IProgress<T>.Report(T value)                               {}
}
```

清单 14-40 展示了一个进度报告的示例。

**清单 14-40.** 进度报告示例

```
using System;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            CancellationTokenSource cancelSource = new
                                    CancellationTokenSource();
            Progress<int> progressReport = new Progress<int>((status) =>
            {
                Console.Clear();
                Console.WriteLine(status + " %");
            });
            Task showNumber = ShowEvenNumbers(cancelSource.Token,
                                              progressReport);

            for (int i = 0; i < Int64.MaxValue; ++i)
                if (i == Int32.MaxValue)
                {
                    cancelSource.Cancel();
                    break;
                }
            Console.WriteLine("Cancel");
            Console.ReadLine();
        }

        public static async Task ShowEvenNumbers(
            CancellationToken cancelToken,
            IProgress<int> onProgressChanged)
        {
            int limit = new Random().Next(Int32.MaxValue);
            string range = string.Format("({0},{1})", 1, limit);

            Task<int> evenNumbersTask = Task.Run(
                () => Enumerable.Range(1, limit).Count(item =>
                {
                    onProgressChanged.Report((item * 100) / limit);
                    return item % 2 == 0;
                }), cancelToken);
            int count = await evenNumbersTask;
        }
    }
}
```

### 组合器

在基于任务的异步模式中，组合器指的是任务的创建、操作或组合，例如 `WhenAll`、`WhenAny` 或 `Delay`。以下各节将探讨这些组合器。

#### 任务 WhenAll

`WhenAll` 方法用于异步等待一个表示多个异步操作的任务。该方法返回一个任务，当分配给该方法的全部任务都已完成时，该任务才会完成。`WhenAll` 方法具有以下重载签名：

```
public static Task WhenAll(IEnumerable<Task> tasks)                        {}
public static Task<TResult[]> WhenAll<TResult>(
                                   IEnumerable<Task<TResult>> tasks)         {}
public static Task WhenAll(params Task[] tasks)                             {}
public static Task<TResult[]> WhenAll<TResult>(params Task<TResult>[] tasks){}
```

清单 14-41 演示了 `WhenAll` 方法的使用。

**清单 14-41.** `WhenAll` 方法示例

```
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task<int> combinedResult = TestWhenAll();
            while (true)
            {
                if (combinedResult.IsCompleted)
                {
                    Console.WriteLine("Finished : {0}", combinedResult.Result);
                    break;
                }
                Console.Write(".");
            }
            Console.ReadLine();
        }

        public static async Task<int> TestWhenAll()
        {
            int[] combinedResult =
        await Task.WhenAll(CountEvenNumbers(),
                          CountEvenNumbers(), CountEvenNumbers());
            return combinedResult.Sum();
        }

        public static async Task<int> CountEvenNumbers()
        {
            return await Task.Run(
            () => Enumerable.Range(1, Int16.MaxValue).Count(x => x % 2 == 0));
        }
    }
}
```

该程序将产生以下输出：

```
..................Finished : 49149
```

如果上述示例代码中发生任何异常，例如其中一个方法抛出异常，CLR 会继续执行 `WhenAll` 方法中分配的其他任务，并在完成后将相关异常返回到任务的 `Exception` 的 `InnerException` 属性中。清单 14-42 展示了一个分配给 `WhenAll` 方法的任务发生异常时的示例。

**清单 14-42.** `WhenAll` 方法中的异常

```
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task<int> combinedResult = TestWhenAll();
            while (true)
            {
                if (combinedResult.IsCompleted)
                {
                    Console.WriteLine("Finished : {0}", combinedResult.Result);
                    break;
                }
                Console.Write(".");
            }
            Console.ReadLine();
        }

        public static async Task<int> TestWhenAll()
        {
            int[] combinedResult =
                  await Task.WhenAll(CountEvenNumbers(),
                       ThrowAnException(), CountEvenNumbers());
            return combinedResult.Sum();
        }

        public static async Task<int> ThrowAnException()
        {
            return await Task.Run(() =>
            {
                throw new Exception(
                          "There is something wrong in the processing....");
                return Enumerable.Range(1, Int16.MaxValue).Count(
                                                  x => x % 2 == 0);
            });
        }
        public static async Task<int> CountEvenNumbers()
        {
            return await Task.Run(() =>
            {
                int result = Enumerable.Range(1, Int16.MaxValue).Count(
                                                  x => x % 2 == 0);
                Console.WriteLine(result);
                return result;
            });
        }
    }
}
```

这将产生以下输出：

```
16383
16383
...
Unhandled Exception: System.AggregateException: One or more errors occurred. ---
> System.Exception: There is something wrong in the processing....
   at Ch14.Program.<ThrowAnException>b__4()
```

`/* 其余错误详细信息已省略 */`

此输出表明，CLR 处理 `CountEvenNumbers` 方法时返回了结果 16383 和 16383。另一方面，在处理 `ThrowAnException` 方法时，它抛出了一个异常，CLR 将其作为 `AggregateException` 传递。


#### Task WhenAny

`WhenAny` 方法用于当分配给它的多个方法中的任意一个完成其操作时触发。`WhenAny` 方法具有以下重载签名：

```csharp
public static Task<Task> WhenAny(IEnumerable<Task> tasks)      {}
public static Task<Task<TResult>> WhenAny<TResult>(
       IEnumerable<Task<TResult>> tasks)                       {}
public static Task<Task> WhenAny(params Task[] tasks)          {}
public static Task<Task<TResult>> WhenAny<TResult>(
                      params Task<TResult>[] tasks)            {}
```

清单 14-43 演示了 `WhenAny` 方法的用法。

清单 14-43. WhenAny 方法示例

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task<int> result = TestWhenAny();
            while (true)
            {
                if (result.IsCompleted)
                {
                    Console.WriteLine("Finished : {0}", result.Result);
                    break;
                }
                Console.Write(".");
            }
            Console.ReadLine();
        }

        public static async Task<int> TestWhenAny()
        {
            Task<int> firstCompleted=
        await Task.WhenAny(CountEvenNumbers(),
                          CountEvenNumbers(), CountEvenNumbers());
            return firstCompleted.Result;
        }

        public static async Task<int> CountEvenNumbers()
        {
            return await Task.Run(() => Enumerable.Range(1,
                                   Int16.MaxValue).Count(x => x % 2 == 0));
        }
    }
}
```

该程序产生的输出：

```
................................................................................................
...........................................................................Finished : 16383
```

#### Task Delay

`Task` 类中的 `Delay` 方法用于在异步方法执行过程中设置暂停。该方法可用于创建一个在延迟一段时间后完成的任务。`Delay` 方法具有以下重载签名：

```csharp
public static Task Delay(int millisecondsDelay)                             {}
public static Task Delay(TimeSpan delay)                                    {}
public static Task Delay(int millisecondsDelay,
              System.Threading.CancellationToken cancellationToken)         {}
public static Task Delay(TimeSpan delay,
              System.Threading.CancellationToken cancellationToken)         {}
```

清单 14-44 演示了 `WhenAny` 方法的用法。

清单 14-44. Delay 示例

```csharp
using System;
using System.Threading.Tasks;

namespace Ch14
{
    class Program
    {
        static void Main()
        {
            Task combinedResult = TestDelayWithWhenAny();

            while (true)
            {
                if (combinedResult.IsCompleted)
                {
                    Console.WriteLine("Finished waiting");
                    break;
                }
                Console.Write(".");
            }
            Console.ReadLine();
        }

        public static async Task TestDelayWithWhenAny()
        {
            await Task.WhenAny(Task.Delay(1), Task.Delay(2000));
        }
    }
}
```

该程序产生的输出：

```
................................................................................................
........................................................Finished waiting
```

## 小结

在本章中，我们探讨了使用 .NET Framework 中引入的 `Task` 类进行异步编程的方法。您学习了如何在 `Task` 类中设置延续、如何在实例化 `Task` 类时设置不同选项，以及在 `Task` 中设置延续时如何指定不同的延续选项。您还了解了使用 `Task` 类进行异步操作时的异常处理。

通过引入关键字 `async` 和 `await`，展示了如何使用这些新特性进行异步操作。随后深入探讨了 `async` 和 `await`，了解 C# 编译器如何生成存根方法和状态机，通过调度任务来执行异步操作（利用操作系统可用的调度程序，而不是阻塞程序的执行），从而处理异步操作。您还学习了这些新特性如何通过简化延续块中的设置、保持程序的流程和结构简单，从而改进异步编程。

最后，本章介绍了基于 `Task` 的异步模式，展示了异步编程中可用的内置组合器，以及如何使用 C# 在 .NET 中设置任务的取消和进度报告。下一章将介绍 .NET 中用于调试的诊断工具。

## 第 15 章

![images](img/3squ.jpg)

## .NET 中的诊断工具

本章将讨论 .NET Framework 中用于分析应用程序及其性能以及探索应用程序源代码的不同调试工具。本章将探讨用于 .NET 编写的应用程序的多种调试工具的使用，例如 `Windbg`、`ILDasm`、`.NET Reflector` 和 `CLR Profiler`。

讨论这些工具是为了向您展示如何分析与 C# 语言不同特性相关的内存、栈和堆（本书中曾讨论过这些概念）。

## Windbg 和 Son of Strike 调试扩展 DLL

`Windbg` 是一种用于用户模式和内核模式调试的调试工具。该工具来自 Microsoft，是 Windows 驱动程序工具包 (WDK) 的一部分。`Windbg` 是一个基于控制台调试器 (CDB)、NT 符号调试器 (NTSD) 和内核调试器 (KD) 并附带调试扩展的图形界面。Son of Strike (`SOS`) 调试扩展 DLL（动态链接库）通过提供有关 CLR 环境内部操作的信息来帮助调试托管程序集。`Windbg` 是一个强大的工具，可用于：

> *   通过允许设置断点来调试托管程序集
> *   使用符号文件查看源代码
> *   查看堆栈跟踪信息
> *   查看堆信息
> *   检查方法的参数、内存和寄存器
> *   检查异常处理信息

让我们看看如何下载和安装 `Windbg`。

### 下载与安装

`Windbg` 作为 Windows 调试工具包的一部分提供；它是免费的，可在 [`http://msdn.microsoft.com/en-us/windows/hardware/gg463009.aspx`](http://msdn.microsoft.com/en-us/windows/hardware/gg463009.aspx) 下载。下载并安装安装包后，从安装目录打开 `windbg.exe`。打开后，界面类似于图 15-1 的屏幕截图。

![images](img/9781430248606_Fig15-01.jpg)

图 15-1. `windbg.exe` 工具

图 15-1 显示命令提示符部分用于编写要由 `Windbg` 执行的命令，而在输出控制台部分，您可以看到执行命令生成的输出。安装 `Windbg` 后，它不能立即使用。还需要几个步骤才能使其准备好调试托管程序集。第一步是设置符号路径，第二步是确保使用正确版本的 `SOS` 调试扩展 DLL，我们将在以下各节中进一步探讨。

#### 设置符号路径

符号文件包含调试过程中可用的各种数据。符号文件可能包含：

> *   全局变量
> *   局部变量
> *   函数名及其入口点地址
> *   帧指针省略（FPO）记录
> *   源代码行号

当调试器工具（如 Windbg）需要访问相关的符号文件时，要求你设置符号文件位置。微软为此提供了一个符号服务器，因此最好将调试器指向该符号服务器。在 Windbg 中，要指向该符号服务器，你需要使用 `srv` 命令，并附带本地缓存文件夹（符号文件将下载到此文件夹）和将从中下载符号文件的服务器位置。通过 `srv` 命令使用符号服务器，就像在符号路径中使用正确的语法一样简单。通常，语法采用以下格式：

`SRV*你的本地缓存文件夹*http://msdl.microsoft.com/download/symbols`

你的本地缓存文件夹可以是某个驱动器或共享驱动器，用作符号目标位置。例如，要在 Windbg 中设置符号路径，请在调试器的命令窗口中输入以下命令：

`.sympath SRV*C:\symbols*http://msdl.microsoft.com/download/symbols`

或者，你可以通过 Windbg 的“文件”菜单下的“符号文件路径”来设置符号路径位置，如图 15-2 所示。

![images](img/9781430248606_Fig15-02.jpg)

***图 15-2.** windbg.exe 工具*

图 15-2 显示，在“符号搜索路径”窗口中，符号路径位置已设置为：

`SRV*c:\symbols*http://msdl.microsoft.com/download/symbols`

其中 `c:\symbols` 指本地缓存文件夹，符号文件将下载到此文件夹，下载位置指定为 [`http://msdl.microsoft.com/download/symbols`](http://msdl.microsoft.com/download/symbols)。

另一个重要步骤是，你需要使用正确版本的 SOS 调试扩展 DLL 来完成 Windbg 的设置。这将在下一节中探讨。

#### Son of Strike 调试扩展 DLL

SOS 调试扩展 DLL 可帮助你调试托管程序集。使用 SOS 时，你将能够：

> *   显示托管调用堆栈
> *   在托管代码中设置断点
> *   查找局部变量的值
> *   转储方法调用的参数
> *   执行大多数检查和控制调试操作，这些操作在本机代码调试中也可用，但没有源代码级调试的便利性

当 SOS 与 Windbg 工具一起使用时，要求你使用其正确版本。下一节将解释在调试可执行文件时如何设置 `SOS.dll` 扩展的版本。

### 在 Windbg 中加载 SOS 调试扩展 DLL

要将 SOS 调试扩展 DLL 加载到 Windbg 中，首先需要加载一个托管程序集。可使用清单 15-1 中的可执行文件来完成此操作。

***清单 15-1.** 示例程序*

```
using System;

namespace Ch15
{
    class Program
    {
        static void Main(string[] args)
        {
            Person aPerson = new Person()
            {
                Name = "A"
            };
            aPerson.ShowDetails();
        }
    }

    public class Person
    {
        public string Name { get; set; }
        public void ShowDetails()
        {
            Console.WriteLine(Name);
        }
    }
}
```

清单 15-1 产生的输出：

```
A
```

清单 15-1 生成的可执行文件需要加载到 Windbg 中。图 15-3 演示了如何执行此操作。让我们在 Windbg 中打开由清单 15-1 生成的可执行文件，如图 15-3 所示。

![images](img/9781430248606_Fig15-03.jpg)

***图 15-3.** 使用 windbg.exe 工具*

图 15-3 演示了在“文件”菜单下选择“打开可执行文件…”会弹出一个对话框窗口，你可以在其中选择由清单 15-1 生成的可执行文件的位置并选中它。现在，Windbg 工具已准备好加载 SOS 调试扩展 DLL。

需要运行以下命令（执行 `g` 命令可能会抛出异常，但请忽略它）来加载 `SOS.dll`，这将启动 Windbg 中的调试环境：

```
sxe ld clrjit
g
.loadby sos clr
.load sos.dll
```

`.load sos.dll` 命令用于加载 SOS，但如果 Windbg 找不到正确版本的 SOS，则会抛出异常。

在 .NET 中，每个 CLR 版本都有其自己的 SOS 扩展 DLL 副本。你必须始终加载 CLR 附带的正确版本的 SOS。要加载此版本的 SOS，你需要使用 `.load` 命令指定 SOS 的完整路径（安装在你系统中的）。路径语法为：

`.load <sos.dll 的完整路径>`

或者你可以使用：

`.load %windir%\Microsoft.NET\Framework\<版本>\sos.dll`

例如，如果 SOS 安装在目录 `C:\Windows\Microsoft.NET\Framework\v4.0.30319\` 中，你可能需要执行命令：

`.load C:\Windows\Microsoft.NET\Framework\v4.0.30319\sos.dll`

完整的命令列表将是：

```
sxe ld clrjit
g
.loadby sos clr
.load C:\Windows\Microsoft.NET\Framework\v4.0.30319\sos.dll
```

图 15-4 演示了 SOS 已加载到 Windbg 中。

![images](img/9781430248606_Fig15-04.jpg)

***图 15-4.** SOS 调试扩展 DLL 加载到 Windbg 工具中*

现在，Windbg 工具能够执行 SOS 命令来调试已加载的 `Ch15.exe` 可执行文件。在下一节中，你将使用不同的测试用例来探索 SOS 命令的强大功能，并了解如何结合 SOS 调试扩展 DLL 在 Windbg 中调试托管程序集。

### 在 Windbg 中使用 SOS 调试扩展 DLL

下一节将探讨不同的场景，展示如何使用不同的 SOS 命令来调试使用 Windbg 的托管程序集。

## 使用 name2ee 了解类型信息

如果你想探索类型信息，例如某个对象的 `MethodTable` 地址或已加载模块的 `EEClass` 地址，可以使用 `name2ee` 命令。`name2ee` 命令接受模块和类型名称作为输入，并输出有关给定类型的相关信息。

在开始之前，先加载类型信息以设置断点：

`!bpmd Ch15.exe Ch15.Person.ShowDetails`

然后执行命令：

`g`

接着执行以下命令，该命令以 `Ch15.exe` 作为模块名，`Ch15.Person` 作为类型名。此命令针对示例 15-1 中加载的可执行文件运行：

`!name2ee Ch15.exe Ch15.Person`

当 `name2ee` 命令成功执行后，将产生以下输出（在本章中，当你在本地运行命令时，输出可能会有所不同）：

```
Module:         00232e94
Assembly:       Ch15.exe
Token:          02000003
MethodTable:    002337bc /* 稍后将在 dumpmt 命令中使用 */
EEClass:        002312d8
Name:           Ch15.Person
```

输出显示了 `Person` 类型的 `MethodTable` 信息，其中包含 `Person` 类中所有方法的信息。你可以使用 `MethodTable` 的地址来探索 `Person` 类的方法信息。稍后我们将学习如何使用 `dumpmt` 命令来完成此操作。

`name2ee` 命令也可以用于探索类型中某个方法的信息，例如，执行以下命令来探索 `Person` 类的 `ShowDetails` 方法：

`!name2ee Ch15.exe Ch15.Person.ShowDetails`

这将产生如下输出：

```
Module:                 00232e94
Assembly:               Ch15.exe
Token:                  06000005
MethodDesc:             0023379c
Name:                   Ch15.Person.ShowDetails()
JITTED Code Address:    004f0148 /* 稍后用于探索本机代码 */
```

输出中包含重要信息，例如 `MethodDesc` 地址 `0023379c`，可以使用该地址执行以下命令来探索有关该方法的更多详细信息：

`!dumpmd 0023379c`

该命令将输出 `ShowDetails` 方法的详细信息：

```
Method Name:             Ch15.Person.ShowDetails()
Class:                   002312d8
MethodTable:             002337bc
mdToken:                 06000005
Module:                  00232e94
IsJitted:                yes
CodeAddr:                004f0148
Transparency:            Critical
```

你可以使用 `MethodDesc` 地址查看 `ShowDetails` 方法的 IL 代码。带有 `MethodDesc` 地址的 `dumpil` 命令将显示指定方法的 IL 代码。

让我们执行 `dumpil` 命令，如下所示：

`!dumpil 0023379c`

这将生成 `ShowDetails` 方法的 IL 版本：

```
ilAddr = 00f720a4
IL_0000: nop
IL_0001: ldarg.0
IL_0002: call Ch15.Person::get_Name
IL_0007: call System.Console::WriteLine
IL_000c: nop
IL_000d: ret
```

可以使用 `u` 命令来探索该方法的 JIT 编译后的本机代码（来自 `name2ee Ch15.exe Ch15.Person.ShowDetails` 输出的 Jitted 代码地址）。例如：

/* 004f0148 是通过 name2ee 探索 ShowDetails 方法时提取的 JITTED Code Address */

`!u 004f0148`

它产生以下输出：

```
Normal JIT generated code
Ch15.Person.ShowDetails()
Begin 004f0148, size 37

j:\Book\ExpertC#2012\SourceCode\BookExamples\Ch15\Program.cs @ 28:
>>> 004f0148 55                 push       ebp
004f0149 8bec                   mov        ebp,esp
004f014b 83ec08                 sub        esp,8
004f014e 33c0                   xor        eax,eax
004f0150 8945f8                 mov        dword ptr [ebp-8],eax
004f0153 894dfc                 mov        dword ptr [ebp-4],ecx
004f0156 833d6031230000         cmp        dword ptr ds:[233160h],0
004f015d 7405                   je         004f0164
004f015f e80b6a840f             call       clr!JIT_DbgIsJustMyCode (0fd36b6f)
004f0164 90                     nop

j:\Book\ExpertC#2012\SourceCode\BookExamples\Ch15\Program.cs @ 29:
004f0165 8b4dfc                 mov        ecx,dword ptr [ebp-4]
004f0168 ff158c372300           call       dword ptr ds:[23378Ch] (Ch15.Person.get_Name(), mdToken: 06000003)
004f016e 8945f8                 mov        dword ptr [ebp-8],eax
004f0171 8b4df8                 mov        ecx,dword ptr [ebp-8]
004f0174 e827a3b178             call       mscorlib_ni+0x2fa4a0 (7900a4a0) (System.Console.WriteLine(System.String), mdToken: 0600098f)
004f0179 90                     nop

j:\Book\ExpertC#2012\SourceCode\BookExamples\Ch15\Program.cs @ 30:
004f017a 90                     nop
004f017b 8be5                   mov        esp,ebp
004f017d 5d                     pop        ebp
004f017e c3                     ret
```

你可以使用 `name2ee` 命令探索 .NET Framework 程序集中不同类型的方法表信息。如果你想探索 `mscorlib.dll` 程序集中的 `String` 类，需要执行以下命令：

`!name2ee mscorlib.dll System.String`

这将显示 `String` 类的类型信息：

```
Module:         536b1000
Assembly:       mscorlib.dll
Token:          0200004c
MethodTable:    53aab808 /* 稍后在 dumpmt 命令中使用 */
EEClass:        536b4ec8
Name:           System.String
```

下一节将介绍 `dumpmt` 命令，该命令可用于查找类型的方法信息。`dumpmt` 命令将使用 `Person` 类的方法表地址 `002337bc`，该地址我们在前面的 `name2ee` 命令中看到过。

### 对象的方法表信息 dumpmt

如果想利用从 `Person` 类返回的方法表地址来探索方法表信息，可以结合方法表地址 `002337bc` 执行 `dumpmt` 命令。`dumpmt` 命令带有一个 `MD` 选项，用于显示方法描述的相关信息：

`!dumpmt -MD 002337bc`

该命令会输出以下内容：

```
EEClass:                            002312d8
Module:                             00232e94
Name:                               Ch15.Person
mdToken:                            02000003
File:                               J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch15\bin\Debug\Ch15.exe
BaseSize:                           0xc
ComponentSize:                      0x0
Slots in VTable:                    8
Number of IFaces in IFaceMap:       0
--------------------------------------
方法描述表
Entry           MethodDe    JIT         Name
78ff99d0        78d16a08    PreJIT      System.Object.ToString()
78fe4b70        78d16a10    PreJIT      System.Object.Equals(System.Object)
78fe4c80        78d16a30    PreJIT      System.Object.GetHashCode()
78fe1500        78d16a44    PreJIT      System.Object.Finalize()
004f00d0        002337a8    JIT         Ch15.Person..ctor()
004f0190        00233784    JIT         Ch15.Person.get_Name()
004f0108        00233790    JIT         Ch15.Person.set_Name(System.String)
004f0148        0023379c    JIT         Ch15.Person.ShowDetails()
```

`dumpmt` 命令也可用于探索 .NET Framework 类型的方法表。例如，`mscorlib.dll` 程序集中 `string` 类的方法表地址 `53aab808`（之前探讨过）可如下执行：

`!dumpmt -MD 53aab808`

输出结果：

```
EEClass:       536b4ec8
Module:        536b1000
Name:          System.String
mdToken:       0200004c
File:          C:\Windows\Microsoft.Net\assembly\GAC_32\mscorlib\v4.0_4.0.0.0__b77a5c561934e089\mscorlib.dll
BaseSize:                               0xc
ComponentSize:                          0x2
Slots in VTable:                        193
Number of IFaces in IFaceMap:           7
--------------------------------------
方法描述表
   Entry MethodDe    JIT Name
539a2cd0 5373f874 PreJIT System.String.ToString()
/* 部分信息已省略 */
539dfca0 5373fbd0 PreJIT System.String.ConcatArray(System.String[], Int32)
```

### 使用 dumpheap 探查堆

CLR 将所有引用类型（例如列表 15-1 中的 `Person` 类实例）存储在堆上。使用 `dumpheap` 命令可以查看 `Person` 对象当前在堆中的状态：

`!dumpheap -type Person`

该命令会输出：

```
Address          MT                Size
016c2374         002937bc          12
total 0 objects
Statistics:
MT               Count             TotalSize         Class Name
002937bc         1                 12                Ch15.Person
Total 1 objects
```

### 设置方法断点以暂停执行

`bpmd` 命令用于在已加载类型的方法中设置断点。例如，如果要在 `ShowDetails` 方法中设置断点，可执行以下命令：

`!bpmd Ch15.exe Ch15.Person.ShowDetails`

这会将断点设置在 `ShowDetails` 方法上，并输出以下信息以显示 `bpmd` 执行状态：

```
Found 1 methods in module 00142e94...
MethodDesc = 0014379c
Adding pending breakpoints...
```

`bpmd` 命令也可用于在 .NET Framework 方法中设置断点，例如使用 `bpmd` 命令为 `String` 类的 `ToUpper` 方法设置断点：

`!bpmd mscorlib.dll System.String.ToUpper`
`!bpmd mscorlib.dll System.String.ToLower`
`!bpmd mscorlib.dll System.String.Trim`

该命令会输出：

```
Found 2 methods in module 536b1000...
MethodDesc = 5373f850
MethodDesc = 5373f85c
Setting breakpoint: bp 53999956 [System.String.ToUpper(System.Globalization.CultureInfo)]
Setting breakpoint: bp 539A0ECC [System.String.ToUpper()]
Adding pending breakpoints...

Found 2 methods in module 536b1000...
MethodDesc = 5373f82c
MethodDesc = 5373f838
Setting breakpoint: bp 539A3936 [System.String.ToLower(System.Globalization.CultureInfo)]
Setting breakpoint: bp 53986690 [System.String.ToLower()]
Adding pending breakpoints...

Found 2 methods in module 536b1000...
MethodDesc = 5373f490
MethodDesc = 5373f88c
Setting breakpoint: bp 539AF41C [System.String.Trim()]
Setting breakpoint: bp 5399BF63 [System.String.Trim(Char[])]
Adding pending breakpoints...
```

当你想探索方法执行的堆栈信息时，`bpmd` 命令非常有用。

#### 应用程序的堆栈信息

可以使用 `dumpstack` 命令查找堆栈状态：

```
!dumpstack
```

该命令将生成如下输出：

```
0:000> !dumpstack
OS Thread Id: 0xa80 (0)
Current frame: ntdll!KiFastSystemCallRet
ChildEBP RetAddr  Caller, Callee
/* information removed */
0024ff50 7763b3f5 ntdll!__RtlUserThreadStart+0x70
0024ff90 7763b3c8 ntdll!_RtlUserThreadStart+0x1b, calling ntdll!__RtlUserThreadStart
```

要分析堆栈信息，需要使用 `clrstack` 命令，这是探索方法堆栈信息最重要的命令之一：

```
!clrstack
```

该命令将生成如下输出：

```
OS Thread Id:   0x450 (0)
Child SP        IP              Call Site
0028f4a8        002b0164        Ch15.Person.ShowDetails() [j:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch15\Program.cs @ 24]
0028f4b8        002b00b6        Ch15.Program.Main(System.String[]) [j:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch15\Program.cs @ 17]
0028f64c        6cd03dd2        [GCFrame: 0028f64c]
```

`clrstack` 命令可使用 `p` 选项来显示方法调用的参数部分。需要将断点设置在 `ShowDetails` 方法上，而当前程序控制权位于 `Main` 方法中。让我们执行 `g` 命令，并使用带有 `p` 选项的 `!clrstack`：

```
!clrstack -p
```

它生成如下输出：

```
OS Thread Id: 0xb7c (0)
Child SP IP     Call Site
0039f318 00610164 Ch15.Person.ShowDetails()
[j:\Book\ExpertC#2012\SourceCode\BookExamples\Ch15\Program.cs @ 28]
    PARAMETERS:
        this (0x0039f31c) = 0x016c2374
0039f328 006100b6 Ch15.Program.Main(System.String[])
[j:\Book\ExpertC#2012\SourceCode\BookExamples\Ch15\Program.cs @ 17]
    PARAMETERS:
        args (0x0039f334) = 0x016c2354
0039f4bc 0f593dd2 [GCFrame: 0039f4bc]
```

`clrstack` 命令还可以使用 `l` 选项来显示方法堆栈的局部变量（LOCALS）部分：

```
!clrstack -l
```

它生成如下输出：

```
OS Thread Id: 0xb7c (0)
Child SP        IP              Call Site
0039f318        00610164        Ch15.Person.ShowDetails() [j:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch15\Program.cs @ 28]

0039f328        006100b6        Ch15.Program.Main(System.String[]) [j:\Book\ExpertC#2012\
SourceCode\BookExamples\Ch15\Program.cs @ 17]
    LOCALS:
        0x0039f330 = 0x016c2374
        0x0039f32c = 0x016c2374
0039f4bc        0f593dd2        [GCFrame: 0039f4bc]
```

`p` 和 `l` 选项可以与 `a` 选项组合使用，以获取方法堆栈的完整详细信息：

```
!clrstack -a
```

这将生成如下输出：

```
OS Thread Id: 0xb7c (0)
Child           SP                      IP Call Site
0039f318        00610164        Ch15.Person.ShowDetails() [j:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch15\Program.cs @ 28]
    PARAMETERS:
        this (0x0039f31c) = 0x016c2374
0039f328        006100b6        Ch15.Program.Main(System.String[]) [j:\Book\ExpertC#2012\
SourceCode\BookExamples\Ch15\Program.cs @ 17]
    PARAMETERS:
        args (0x0039f334) = 0x016c2354
    LOCALS:
        0x0039f330 = `0x016c2374 /* Used later to explore object information*/`
        0x0039f32c = 0x016c2374
0039f4bc        0f593dd2 [GCFrame: 0039f4bc]
```

从这个输出中，我们可以看到 PARAMETERS 和 LOCALS 部分使用了一些地址（例如 `0x016c2374`）来引用堆上的某些对象。可以使用 `dumpobj` 命令来探索这些对象的信息。下一节将讨论 `dumpobj` 命令。

#### 使用 dumpobj 探索类型的对象信息

`dumpobj` 命令配合对象地址，可以显示存储在堆中的对象详细信息：

```
/* 地址取自上面输出的 LOCALS 部分，该地址引用的是 Person 实例 */
!dumpobj 0x016c2374
```

它生成了如下输出：

```
Name:           Ch15.Person
MethodTable:    002937bc
EEClass:        002912d8
Size:           12(0xc) bytes
File:           J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch15\bin\Debug\Ch15.exe
Fields:
MT        Field    Offset  Type           VT  Attr      Value     Name
7957b808  4000001  4       System.String  0   instance  016c2364  <Name>k__BackingField
```

#### 堆栈中的当前对象

使用 `dumpstackobjects` 命令，可以从堆栈中获取当前对象信息：

```
!dumpstackobjects
```

它生成如下输出：

```
OS Thread Id: 0xb7c (0)
ESP/REG         Object            Name
ecx             016c2374          Ch15.Person
0039F31C        016c2374          Ch15.Person
0039F328        016c2374          Ch15.Person
0039F32C        016c2374          Ch15.Person
0039F330        016c2374          Ch15.Person
0039F334        016c2354          System.Object[]    (System.String[])
0039F3B0        016c2354          System.Object[]    (System.String[])
0039F50C        016c2354          System.Object[]    (System.String[])
0039F544        016c2354          System.Object[]    (System.String[])
```

例如，可以使用 `Person` 类实例的地址 `0x016c2374`，通过 `dumpobject`（`do` 是 `dumpobject` 的简写）来查找对象信息：

```
!do 0x016c2374
```

它生成如下输出：

```
Name:           Ch15.Person
MethodTable:    002937bc
EEClass:        002912d8
Size:           12(0xc) bytes
File:          J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch15\bin\Debug\Ch15.exe
Fields:
MT       Field   Offset Type           VT  Attr      Value      Name
7957b808 4000001 4      System.String  0   instance  016c2364  < Name>k__BackingField
```

到目前为止，我们已经探索了一个类型的实例。如果想探索没有实例的静态类，可以使用 `dumpclass` 命令，该命令会显示静态类的信息，如下节所述。

#### 静态类信息

`dumpclass` 命令可以用来探索静态类。例如，`Console` 类是 `system` 命名空间内的一个静态类：

```
!name2ee mscorlib.dll System.Console
```

它生成如下输出：

```
Module:         536b1000
Assembly:       mscorlib.dll
Token:          020000af
MethodTable:    53a9d1f8
EEClass:        `53716970` /* used by the dumpclass */
Name:           System.Console
```

`dumpclass` 命令配合 EEClass 的地址 `0x53716970`，可以显示静态类 Console 的信息：

```
!dumpclass 53716970
```

它生成如下输出：

```
Class Name:                     System.Console
mdToken:                        020000af
File:                           C:\Windows\Microsoft.Net\assembly\GAC_32\
                        mscorlib\v4.0_4.0.0.0__b77a5c561934e089\mscorlib.dll
Parent Class:                   536b4f7c
Module:                         536b1000
Method Table:                   53a9d1f8
Vtable Slots:                   4
Total Method Slots:             5
Class Attributes:               100181  Abstract,
Transparency:                   Transparent
NumInstanceFields:              0
NumStaticFields:                16
MT    Field   Offset       Type VT     Attr    Value Name
53aad758  40002aa       60 ...t.UnicodeEncoding  0   shared   static StdConUnicodeEncoding
    >> Domain:Value  00083d70:018223d4 <<
53a9fcd8  40002ab       64 System.IO.TextReader  0   shared   static _in
    >> Domain:Value  00083d70:00000000 <<
53aae768  40002ac       68 System.IO.TextWriter  0   shared   static _out
    >> Domain:Value  00083d70:01824024 <<
/* Information removed */
```

#### 使用 `name2ee` 和 `ehinfo` 进行异常处理分析

SOS 调试扩展 DLL 提供了另一种检查 .NET 中异常处理机制的方法。我们将使用示例 15-2 中的程序来帮助探索异常处理。

**示例 15-2. 异常处理示例**

```csharp
using System;

namespace Ch15
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                int a = 100, b = 0;
                Console.WriteLine(a / b);
            }
            catch (DivideByZeroException dbze)
            {
                Console.WriteLine(dbze.Message);
            }
        }
    }
}
```

该程序将产生以下输出：

```
Attempted to divide by zero.
```

要调试示例 15-2 中的可执行文件，你需要从头开始（即，停止 Windbg 中之前的调试会话，并加载由示例 15-2 生成的可执行文件）。你需要加载 `SOS.dll`（需要说明的是，你不需要为 `windbg.exe` 再次加载符号），就像本章前面所做的那样，但这次要使用由示例 15-2 生成的新可执行文件。为了方便回顾，你将执行以下命令：

```
sxe ld clrjit
g
.loadby sos clr
.load C:\Windows\Microsoft.NET\Framework\v4.0.30319\sos.dll
```

这些命令将允许你执行进一步的命令，以分析编译时嵌入到方法中的异常处理信息。要探索异常处理，你需要执行 `name2ee`、`dumpmt` 和 `ehinfo` 命令。`name2ee` 命令将显示 `Program` 类的方法表信息：

```
0:000> !name2ee  Ch15.exe Ch15.Program
Module  : 00332e94
Assembly    : Ch15.exe
Token       : 02000002
MethodTable : 00333724
EEClass     : 00331264
Name        : Ch15.Program
```

要探索程序的方法描述表，你需要使用 `dumpmt` 命令，该命令会产生以下输出：

```
0:000> !dumpmt -md 00333724
EEClass : 00331264
Module  : 00332e94
Name      : Ch15.Program
mdToken : 02000002
File      :J:\Book\ExpertC#2012\SourceCode\
         BookExamples\Ch15\bin\Debug\Ch15.exe
BaseSize          : 0xc
ComponentSize     : 0x0
Slots in VTable   : 6
Number of IFaces in IFaceMap: 0
--------------------------------------
MethodDesc Table
Entry           MethodDesc    JIT       Name
78e499d0        78b66a08      PreJIT    System.Object.ToString()
78e34b70        78b66a10      PreJIT    System.Object.Equals(System.Object)
78e34c80        78b66a30      PreJIT    System.Object.GetHashCode()
78e31500        78b66a44      PreJIT    System.Object.Finalize()
0033c015        0033371c      NONE      Ch15.Program..ctor()
0033c011        00333710      NONE      Ch15.Program.Main(System.String[])
```

从 `Main` 方法的 JIT 编译状态可以看出，它尚未被 JIT 编译，因此要 JIT 编译 `Main` 方法，你需要执行 `g` 命令。它将执行 `Main` 方法并返回到调用方。这样一来，你将无法探索 `Main` 方法的详细信息。这需要暂停 `Main` 方法的执行，使用 `bpmd` 命令向 `Main` 方法添加一个断点：

```
!bpmd  Ch15.exe Ch15.Program.Main
```

它会产生以下输出：

```
Found 1 methods in module 00332e94...
MethodDesc = 00333710
Adding pending breakpoints...
```

现在执行 `g` 命令，这将启动 JIT 编译过程，JIT 编译器将编译 `Main` 方法。要了解更多信息，请执行以下命令：

```
0:000> !dumpmt -md 00333724
EEClass : 00331264
Module  : 00332e94
Name      : Ch15.Program
mdToken : 02000002
File      : J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch15\bin\Debug\Ch15.exe
BaseSize                : 0xc
ComponentSize   : 0x0
Slots in VTable : 6
Number of IFaces in IFaceMap: 0
--------------------------------------
MethodDesc Table
Entry            MethodDesc     JIT       Name
78e499d0        78b66a08        PreJIT    System.Object.ToString()
78e34b70        78b66a10        PreJIT    System.Object.Equals(System.Object)
78e34c80        78b66a30        PreJIT    System.Object.GetHashCode()
78e31500        78b66a44        PreJIT    System.Object.Finalize()
0033c015        0033371c        NONE      Ch15.Program..ctor()
0033c011        00333710        JIT       Ch15.Program.Main(System.String[])
```

`Main` 方法已被 JIT 编译，因此你可以使用 `MethodDesc` 引用异常处理信息来探索 `Main` 方法的异常处理信息，这些信息通过 `EHInfo` 命令提取：

```
0:000> !EHInfo 00333710
It produces the output:
MethodDesc:     00333710
Method Name:    Ch15.Program.Main(System.String[])
Class:          00331264
MethodTable:    00333724
mdToken:        06000001
Module:         00332e94
IsJitted:       yes
CodeAddr:       003b0050
Transparency:   Critical

EHHandler 0: TYPED
Clause  :  [003b0089, 003b00a9] [39, 59]
Handler :  [003b00a9, 003b00d2] [59, 82]
```

输出提供了关于 `Main` 方法的异常处理信息。你可以使用以下命令，在原生代码级别进一步探索 `MethodDesc` 地址 `00333710`：

```
!u -ehinfo -n 00333710
```

它会产生以下输出：

```asm
Normal JIT generated code
Ch15.Program.Main(System.String[])
Begin   003b0050, size 8b
003b0050        55                      push    ebp
003b0051        8bec                    mov     ebp,esp
003b0053        57                      push    edi
003b0054        56                      push    esi
003b0055        83ec2c                  sub     esp,2Ch
003b0058        8bf1                    mov     esi,ecx
003b005a        8d7dcc                  lea     edi,[ebp-34h]
003b005d        b90a000000              mov     ecx,0Ah
003b0062        33c0                    xor     eax,eax
003b0064        f3ab                    rep stos dword ptr es:[edi]
003b0066        8bce                    mov     ecx,esi
003b0068        894de0                  mov     dword ptr [ebp-20h],ecx
003b006b        833d6031330000          cmp     dword ptr ds:[333160h],0
003b0072        7405                    je      003b0079
003b0074        e8f66afd0e              call    clr!JIT_DbgIsJustMyCode (0f386b6f)
003b0079        33d2                    xor     edx,edx
003b007b        8955d4                  mov     dword ptr [ebp-2Ch],edx
003b007e        33d2                    xor     edx,edx
003b0080        8955d8                  mov     dword ptr [ebp-28h],edx
003b0083        33d2                    xor     edx,edx
003b0085        8955dc                  mov     dword ptr [ebp-24h],edx
003b0088        90                      nop

/* 异常捕获块从此处开始 */
EHHandler 0: TYPED CLAUSE BEGIN
003b0089        90                      nop
003b008a        c745dc64000000          mov     dword ptr [ebp-24h],64h
003b0091        33d2                    xor     edx,edx
003b0093        8955d8                  mov     dword ptr [ebp-28h],edx
003b0096        8b45dc                  mov     eax,dword ptr [ebp-24h]
003b0099        99                      cdq
003b009a        f77dd8                  idiv    eax,dword ptr [ebp-28h]
003b009d        8bc8                    mov     ecx,eax
003b009f        e8d4661679              call    mscorlib_ni+0x9b6778 (79516778) (System.Console.WriteLine(Int32), mdToken: 0600098a)
003b00a4        90                      nop
003b00a5        90                      nop
003b00a6        90                      nop
003b00a7        eb29                    jmp     003b00d2
EHHandler 0: TYPED CLAUSE END
/* 异常捕获块结束 */

/* 异常处理块开始 */
EHHandler 0: TYPED HANDLER BEGIN
003b00a9        8945d0                  mov     dword ptr [ebp-30h],eax
003b00ac        8b45d0                  mov     eax,dword ptr [ebp-30h]
003b00af        8945d4                  mov     dword ptr [ebp-2Ch],eax
003b00b2        90                      nop
003b00b3        8b4dd4                  mov     ecx,dword ptr [ebp-2Ch]
003b00b6        8b01                    mov     eax,dword ptr [ecx]
003b00b8        8b4028                  mov     eax,dword ptr [eax+28h]
003b00bb        ff5010                  call    dword ptr [eax+10h]
003b00be        8945cc                  mov     dword ptr [ebp-34h],eax
003b00c1        8b4dcc                  mov     ecx,dword ptr [ebp-34h]
003b00c4        e8d7a3aa78              call    mscorlib_ni+0x2fa4a0 (78e5a4a0) (System.Console.WriteLine(System.String), mdToken: 0600098f)
003b00c9        90                      nop
003b00ca        90                      nop
003b00cb        e8f53dd20e              call    clr!JIT_EndCatch (0f0d3ec5)
003b00d0        eb00                    jmp     003b00d2
EHHandler 0: TYPED HANDLER END
/* 异常处理块结束 */

003b00d2        90                      nop
003b00d3        90                      nop
003b00d4        8d65f8                  lea     esp,[ebp-8]
003b00d7        5e                      pop     esi
003b00d8        5f                      pop     edi
003b00d9        5d                      pop     ebp
003b00da        c3                      ret
```

#### 清除输出窗口

`.cls` 命令有助于清除 `windbg.exe` 中的命令输出窗口。

#### 命令完整列表

要获取单个命令的信息，例如获取 `clrstack` 命令的更多信息，请执行命令：

`!help clrstack`

## 中间语言反汇编程序

中间语言反汇编程序（`ILDasm`）工具用于以 IL 格式检查 .NET Framework 程序集，例如 `mscorlib.dll`，以及第三方或你自己创建的其他 .NET Framework 程序集。`ILDasm` 可解析任何 .NET Framework 托管程序集。`ILDasm` 可用于：

> *   浏览 Microsoft 中间语言（MSIL）代码
> *   显示命名空间和类型，包括它们的接口
> *   浏览可执行文件头信息

### 下载与安装

`ILDasm` 随 .NET Framework 软件开发工具包一起提供，因此你无需单独下载，它会作为 Visual Studio 安装的一部分被安装。

### 如何使用 ILDasm

在 `ILDasm` 中打开任意可执行文件后，生成的 IL 代码将如图 图 15-5 所示显示。

![images](img/9781430248606_Fig15-05.jpg)

***图 15-5.** 通过 ILDasm.exe 打开可执行文件*

在 `ILDasm` 中打开可执行文件后，生成的 IL 代码将如图 图 15-6 所示显示。

![images](img/9781430248606_Fig15-06.jpg)

***图 15-6.** IL 视图中的 Main 方法*

图 15-6 演示了你可以通过在 `ILDasm` 中从已浏览的程序集内容里双击方法名来浏览该方法的内部内容。方法内容将以 IL 格式呈现。

后续章节将探讨不同场景，展示如何使用 `ILDasm` 工具浏览托管程序集、托管程序集的元数据信息等。

#### 使用 ildasm.exe 浏览 .ctor 和 .cctor

C# 编译器编译类型的构造函数，并在编译后的 IL 代码中使用 `.ctor` 和 `.cctor` 扩展名来命名这些构造函数。代码清单 15-3 用于解释 C# 编译器为 C# 类的构造函数所编译的 `.ctor` 和 `.cctor`。

***代码清单 15-3.** Universe 类示例*

```csharp
namespace Ch15
{
    class Program
    {
        static void Main(string[] args)  {}
    }

    public class Universe
    {
        static double ageOfTheUniverse;
        public Universe()           {}    /* 编译为 .ctor */
        public Universe(double age) {}    /* 编译为 .ctor */
        static Universe()
        { ageOfTheUniverse = 13.75e+10; } /* 编译为 .cctor */
        public void EmtpyMethod()   {}    /* 方法声明 */
    }
}
```

让我们使用 `ILDasm` 对由代码清单 15-3 生成的可执行文件进行反编译。打开 `Universe` 类，它将显示编译后的 IL 代码，如图 图 15-7 所示。

![images](img/9781430248606_Fig15-07.jpg)

***图 15-7.** 通过 ildasm.exe 反编译的 IL 代码*

跟随反编译的 IL 代码可以看到 C# 编译器如何编译构造函数的 `.cctor` 和 `.ctor`（包括重载），如代码清单 15-4 所示。

***代码清单 15-4.** 代码清单 15-3 的反编译 IL 代码*

```csharp
.class public auto ansi Universe extends [mscorlib]System.Object
{
    /* 类型初始值设定项 */
    .method private hidebysig specialname rtspecialname
     static void .cctor() cil managed
    {
        .maxstack 8
        L_0000: nop
        L_0001: ldc.r8 137500000000
        L_000a: stsfld float64 Ch15.Universe::ageOfTheUniverse
        L_000f: ret
    }

    /* 实例构造函数 */
    .method public hidebysig specialname rtspecialname instance
     void .ctor() cil managed
    {
        .maxstack 8
        L_0000: ldarg.0
        L_0001: call instance void [mscorlib]System.Object::.ctor()
        L_0006: nop
        L_0007: nop
        L_0008: nop
        L_0009: ret
    }

    /* 实例构造函数 */
    .method public hidebysig specialname rtspecialname instance
     void .ctor(float64 age) cil managed
    {
        .maxstack 8
        L_0000: ldarg.0
        L_0001: call instance void [mscorlib]System.Object::.ctor()
        L_0006: nop
        L_0007: nop
        L_0008: nop
        L_0009: ret
    }

    /* 方法声明 */
    .method public hidebysig instance void EmtpyMethod() cil managed
    {
        .maxstack 8
        L_0000: nop
        L_0001: ret
    }
    .field private static float64 ageOfTheUniverse
}
```

从代码清单 15-4 可以看到，当 C# 编译器编译代码清单 15-3 中的 `Universe` 类的构造函数时，它将实例构造函数编译为 `.ctor` 扩展名，将类型初始值设定项编译为 `.cctor` 扩展名。

##### .ctor

从代码清单 15-4 可以看到有两个方法被命名为 `.ctor`。这些是实例构造函数。根据 CLI 规范第二部分（元数据定义与语义），实例构造函数被命名为 `.ctor`，并使用 `instance`、`rtspecialname` 和 `specialname` 进行标记。

##### .cctor

从代码清单 15-4 可以看到有一个方法被命名为 `.cctor`。它是类型初始值设定项，用于初始化类型本身。根据 CLI 规范第二部分（元数据定义与语义），此方法应为静态、无参数、无返回值，使用 `rtspecialname` 和 `specialname` 进行标记，并命名为 `.cctor`。除了构造函数之外，代码清单 15-4 还包含一个带有 `.field` 扩展名的字段声明和一个名为 `EmptyMethod` 的方法。

#### 使用 ILDasm 浏览程序集的元数据信息

`ILDasm` 工具可用于浏览程序集的元数据信息，例如，你可以查看字符串堆地址、用户字符串段等，如图 图 15-8 所示。

![images](img/9781430248606_Fig15-08.jpg)

***图 15-8.** 使用 ILDasm.exe 工具查看元数据信息*

#### 以 IL 代码浏览 .NET Framework 源代码

让我们通过 `ildasm.exe` 打开 `mscorblib.dll` 程序集中 `String` 类的 `ToUpper` 方法：

> *   将 `mscorblib.dll` 程序集拖放到 `ILDasm` 上。
> *   从 `mscorblib.dll` 中找到 `string` 类，然后双击 `string` 类中的 `ToUpper` 方法。

这将显示 `ToUpper` 方法的 IL 实现，如图 图 15-9 所示。

![images](img/9781430248606_Fig15-09.jpg)

***图 15-9.** 通过 ildasm.exe 打开 string 类*

## .NET Reflector：源代码浏览器

.NET Reflector 工具用于以 C# 或 IL 格式浏览 .NET 程序集的源代码，显示 .NET 程序集的内部实现。通过它可分析、浏览和调试 .NET 组件，例如以不同 .NET 语言编写的可执行文件或 DLL。该工具可用于：

> *   查看元数据
> *   查看程序集的 IL 代码
> *   查看资源和 XML 文档
> *   查看和调试 .NET Framework 代码

其 Analyzer 选项可用于查找程序集依赖项甚至 Windows DLL 依赖项。

一旦 .NET Reflector 工具与其他插件结合，它就可以成为促进测试和提高团队协作效率的工具。

```markdown
### 下载与安装

此工具可从 [`http://www.reflector.net/`](http://www.reflector.net/) 下载。安装 Reflector 后，可从安装目录中打开它。图 15-10 展示了通过 Reflector 打开的 `mscorlib.dll` 程序集中 `string` 类的源代码。

![images](img/9781430248606_Fig15-10.jpg)

***图 15-10.** .NET Reflector 工具介绍*

### .NET Reflector、`ILasm` 与 `ILDasm`

微软提供了两个用于检查程序集的工具：

> *   `ILasm`，微软 IL 汇编器。它接收 ASCII 汇编语言源代码文件，并生成二进制 IL（MSIL）代码。
> *   `ILDasm`，.NET 反汇编器。它是 .NET Framework 的一部分，作用相反：它从 IL 文件生成一个“程序集”文件。

`ILDasm` 工具有用，但仅凭它还不够。遗憾的是，`ILDasm` 仅在处理 CLI 程序集节时效果最佳。该工具可以显示程序集中的方法签名和成员变量，但代码将以 .NET IL 代码形式呈现。

为了能够从 .NET 程序集中提取所需的一切，并以最初创建该程序集所用的语言呈现，你需要 .NET Reflector。它还能让你浏览和检查程序集中的其他资源，甚至包括创建该程序集的 IDE（集成开发环境）所使用的 XML 文档。

#### 以 C# 或 IL 视图浏览 .NET Framework 源代码

Reflector 可用于以 C# 或 IL 语言浏览程序集的源代码。图 15-11 展示了 .NET Framework 中 `mscorlib.dll` 内 `String` 类的源代码。

你也可以浏览由代码清单 15-1 生成的可执行文件的源代码。当你拥有托管程序集但没有源代码时，这个工具非常方便。

![images](img/9781430248606_Fig15-11.jpg)

***图 15-11.** 使用 .NET Reflector 工具浏览 .NET Framework 源代码*

## CLR Profiler：内存分析器

CLR Profiler 是 .NET Framework 的内存分析器。它允许你分析托管堆和垃圾回收器的内容。该工具还可用于分析应用程序的执行、分配和内存消耗的相关信息，以及分析应用程序的性能。图 15-12 展示了 CLR Profiler 工具。

![images](img/9781430248606_Fig15-12.jpg)

***图 15-12.** CLR Profiler 4.0 介绍*

### 下载与安装

CLR Profiler 以自解压可执行文件的形式下载。解压后的内容包括源代码和可执行文件（`CLRProfiler.exe`）。下载文件中还包含一份详细的文档，提供关于 CLR Profiler 的详细信息。可从 [`http://www.microsoft.com/en-us/download/details.aspx?id=16273`](http://www.microsoft.com/en-us/download/details.aspx?id=16273) 下载。

#### CLR Profiler 中的视图

`CLRProfiler.exe` 具有不同的视图，可用于分析应用程序，如下所述。

##### 分配类型直方图

此视图显示应用程序生命周期内对象类型分配（按分配大小）的高层次视图。它还显示大对象堆（大于 85KB 的对象）。

##### 重定位类型直方图

它显示那些在垃圾回收中存活下来的对象移动到不同代（例如 Gen0、Gen1 和 Gen2）的情况。

##### 按地址查看对象

它显示任意给定时间的托管堆状态。

##### 按年龄直方图

通过此视图，你可以查看托管堆上对象的生命周期。

##### 分配图

此视图显示调用堆栈，并展示对象是如何分配的。你可以使用此视图来：

> *   按方法查看每次分配的成本
> *   隔离你不期望的分配
> *   查看某个方法可能存在的过度分配
> *   查看程序集、模块、函数和类图

##### 堆图

它显示托管堆上的对象及其连接关系。

##### 调用图

此视图帮助你查看哪些方法调用了其他方法以及调用频率。你可以使用此图来了解库调用的成本，并确定对方法的调用次数以及哪些方法被调用。

#### 时间线

此视图显示垃圾回收器在应用程序生命周期内的行为。你可以使用此视图来：

> *   分析垃圾回收器的行为
> *   探索三代（Gen0、Gen1 和 Gen2）及其发生频率
> *   确定哪些对象在垃圾回收中存活并被提升到下一代

你可以选择时间点或时间间隔，然后右键单击以显示该时间间隔内谁分配了内存。

##### 调用树视图

此视图可用于浏览基于文本的、按时间顺序的、层次化的应用程序执行视图。你可以使用此视图来：

> *   查看分配了哪些类型及其大小
> *   查看哪些程序集因方法调用而被加载

### 内存分析

让我们使用 CLR Profiler 对代码清单 15-5 中的程序进行内存分析。

***代码清单 15-5.** 内存分析示例*

```csharp
using System;
namespace Ch15
{
    class Program
    {
        static void Main(string[] args)
        {
            double result = default(double);
            for (int i = 0; i < Int16.MaxValue; ++i)
                result += i;
        }
    }
}
```

如果你通过 `ClrProfiler.exe` 工具打开由代码清单 15-5 生成的可执行文件，你将在 CLR 执行该可执行文件时看到内存的统计数据，如图 15-13 所示。

![images](img/9781430248606_Fig15-13.jpg)

***图 15-13.** 分析配置和应用程序*

图 15-13 表明，当 CLR Profiler 加载代码清单 15-5 中的程序时，它会显示堆统计数据，例如已分配的字节数、最终堆中的数量以及垃圾回收器的状态。

## 小结

调试是理解 C# 语言特性内部操作的最重要关键之一。使用调试器，你将更好地理解 C# 实际是如何工作的。本书探讨了堆和栈、方法调用中的参数传递、自动属性声明、CLR 如何处理枚举类型、迭代器中的状态机等等。本章通过探索使用调试工具（如 Windbg、`ILDasm`、.NET Reflector 和 CLR Profiler）将这些不同的概念整合在一起。

![images](img/3squ.jpg)

