# 位于 .NET `System.Enum` 派生类型作用域内的字段使用 `static` 和 `literal` 属性进行限定。正如你所料，这些属性将字段数据设置为可从类型本身访问的固定值（例如，`MyEnum.A`）。

> **注意**
> 分配给枚举值的值也可以使用带有 `0x` 前缀的十六进制表示。

当然，当你想在类或结构体中定义一个字段数据点时，你并不局限于公共静态字面量数据点。例如，你可以更新 `MyBaseClass` 以支持两个私有的实例级字段数据点，并将其设置为默认值：

```
.class public MyBaseClass
{
.field private string stringField = "hello!"
.field private int32 intField = int32(42)
}
```

与 C# 一样，类字段数据将自动初始化为适当的默认值。如果你希望允许对象用户在创建时为每个私有字段数据点提供自定义值，你（当然）需要创建自定义构造函数。

## 在 CIL 中定义类型构造函数

CTS 同时支持实例级和类级（静态）构造函数。在 CIL 中，实例级构造函数使用 `.ctor` 标记表示，而静态级构造函数则通过 `.cctor`（类构造函数）表示。这两个 CIL 标记都必须使用 `rtspecialname`（返回类型特殊名称）和 `specialname` 属性进行限定。简而言之，这些属性用于标识特定的 CIL 标记，该标记可以被给定的 .NET 语言以独特的方式处理。例如，在 C# 中，构造函数不定义返回类型；然而，在 CIL 中，构造函数的返回值实际上是 `void`。

```
.class public MyBaseClass
{
.field private string stringField
.field private int32 intField
.method public hidebysig specialname rtspecialname
instance void .ctor(string s, int32 i) cil managed
{
// TODO: 添加实现代码...
}
}
```

请注意，`.ctor` 指令已使用 `instance` 属性进行了限定（因为它不是静态构造函数）。`cil managed` 属性表示此方法的作用域包含 CIL 代码，而不是非托管代码，非托管代码可能在平台调用请求期间使用。

## 在 CIL 中定义属性

属性和方法也有特定的 CIL 表示形式。举例来说，如果 `MyBaseClass` 被更新以支持一个名为 `TheString` 的公共属性，你将编写以下 CIL（再次注意 `specialname` 属性的使用）：

```
.class public MyBaseClass
{
...
.method public hidebysig specialname
instance string get_TheString() cil managed
{
// TODO: 添加实现代码...
}
.method public hidebysig specialname
instance void set_TheString(string 'value') cil managed
{
// TODO: 添加实现代码...
}
.property instance string TheString()
{
.get instance string
MyNamespace.MyBaseClass::get_TheString()
.set instance void
MyNamespace.MyBaseClass::set_TheString(string)
}
}
```

在 CIL 中，属性映射到一对以 `get_` 和 `set_` 为前缀的方法。`.property` 指令利用相关的 `.get` 和 `.set` 指令将属性语法映射到正确的“特殊命名”方法。

> **注意**
> 请注意，属性 `set` 方法的传入参数被放在单引号中，这表示在方法作用域内赋值运算符右侧要使用的标记名称。

## 定义成员参数

简而言之，在 CIL 中指定参数与在 C# 中（或多或少）相同。例如，每个参数通过指定其数据类型，后跟参数名称来定义。此外，与 C# 一样，CIL 提供了一种定义输入、输出和按引用传递参数的方法。同时，CIL 允许你定义参数数组参数（即 C# 的 `params` 关键字）以及可选参数。

为了说明在原始 CIL 中定义参数的过程，假设你想构建一个方法，该方法接受一个 `int32`（按值传递）、一个 `int32`（按引用传递）、一个 `[mscorlib]System.Collection.ArrayList` 和一个输出参数（类型为 `int32`）。在 C# 中，这个方法看起来像下面这样：

```
public static void MyMethod(int inputInt,
ref int refInt, ArrayList ar, out int outputInt)
{
outputInt = 0; // 只是为了满足 C# 编译器...
}
```

如果你要将此方法映射到 CIL 术语中，你会发现 C# 的引用参数用附加在参数底层数据类型（`int32&`）后面的与号（`&`）标记。

输出参数也使用 `&` 后缀，但它们进一步使用 CIL 的 `[out]` 标记进行限定。还要注意，如果参数是引用类型（在本例中是 `[mscorlib]System.Collections.ArrayList` 类型），则 `class` 标记会作为数据类型的前缀（不要与 `.class` 指令混淆！）。

```
.method public hidebysig static void MyMethod(int32 inputInt,
int32& refInt,
class [mscorlib]System.Collections.ArrayList ar,
[out] int32& outputInt) cil managed
{
...
}
```

## 检查 CIL 操作码

本章你将学习的 CIL 代码的最后一个方面与各种操作码（opcodes）的作用有关。回想一下，操作码只是一个用于构建给定成员实现逻辑的 CIL 标记。完整的 CIL 操作码集合（相当庞大）可以分为以下几大类：

*   控制程序流的操作码
*   计算表达式的操作码
*   访问内存中值（通过参数、局部变量等）的操作码

为了深入了解通过 CIL 实现成员的世界，表 18-5 定义了一些与成员实现逻辑直接相关的更有用的操作码，并按相关功能进行了分组。

**表 18-5.** 各种特定于实现的 CIL 操作码

| 操作码 | 含义 |
| --- | --- |
| `add`, `sub`, `mul`, `div`, `rem` | 这些 CIL 操作码允许你对两个值进行加、减、乘、除运算（`rem` 返回除法运算的余数）。 |
| `and`, `or`, `not`, `xor` | 这些 CIL 操作码允许你对两个值执行按位运算。 |
| `ceq`, `cgt`, `clt` | 这些 CIL 操作码允许你以各种方式比较堆栈上的两个值。以下是一些示例：<br>`ceq`: 比较是否相等<br>`cgt`: 比较是否大于<br>`clt`: 比较是否小于 |
| `box`, `unbox` | 这些 CIL 操作码用于在引用类型和值类型之间进行转换。 |
| `ret` | 此 CIL 操作码用于退出方法并向调用者返回值（如果需要）。 |
| `beq`, `bgt`, `ble`, `blt`, `switch` | 这些 CIL 操作码（以及许多其他相关操作码）用于控制方法内的分支逻辑。以下是一些示例：<br>`beq`: 如果相等则跳转到代码标签<br>`bgt`: 如果大于则跳转到代码标签<br>`ble`: 如果小于或等于则跳转到代码标签<br>`blt`: 如果小于则跳转到代码标签<br>所有以分支为中心的操作码都要求你指定一个 CIL 代码标签，以便在测试结果为真时跳转。 |
| `call` | 此 CIL 操作码用于调用给定类型上的成员。 |
| `newarr`, `newobj` | 这些 CIL 操作码允许你分别将新数组或新对象类型分配到内存中。 |

下一大类 CIL 操作码（表 18-6 中显示了其子集）用于将参数加载（压入）到虚拟执行堆栈上。请注意这些特定于加载的操作码如何采用 `ld`（加载）前缀。

**表 18-6.** CIL 的主要以堆栈为中心的操作码

| 操作码 | 含义 |
| --- | --- |
| `ldarg`（有多种变体） | 将方法的参数加载到栈上。除了通用的 `ldarg`（与标识参数的给定索引配合使用）之外，还有许多其他变体。 |

例如，带有数字后缀的`ldarg`操作码（如`ldarg_0`）硬编码了要加载的参数。此外，`ldarg`操作码的变体允许你使用表 18-4 中所示的 CIL 常量表示法来硬编码数据类型（例如`ldarg_I4`用于`int32`），以及数据类型和值（例如`ldarg_I4_5`用于加载值为`5`的`int32`）。

`ldc`（有多种变体）
将常量值加载到栈上。

`ldfld`（有多种变体）
将实例级字段的值加载到栈上。

`ldloc`（有多种变体）
将局部变量的值加载到栈上。

`ldobj`
获取基于堆的对象所收集的所有值，并将它们放置在栈上。

`ldstr`
将字符串值加载到栈上。

除了特定于加载的操作码集之外，CIL 还提供了许多显式弹出栈顶值的操作码。正如本章前几个示例所示，从栈中弹出一个值通常涉及将该值存储到临时局部存储中以供进一步使用（例如作为即将进行的方法调用的参数）。鉴于此，请注意许多从虚拟执行栈中弹出当前值的操作码都带有`st`（存储）前缀。表 18-7 列出了重点内容。

**表 18-7. 各种以弹出为中心的操作码**

| 操作码 | 含义 |
| --- | --- |
| `pop` | 移除当前位于计算栈顶的值，但不存储该值 |
| `starg` | 将栈顶的值存储到指定索引的方法参数中 |
| `stloc`（有多种变体） | 从计算栈顶弹出当前值，并将其存储到指定索引的局部变量列表中 |
| `stobj` | 将指定类型的值从计算栈复制到提供的内存地址中 |
| `stsfld` | 用计算栈中的值替换静态字段的值 |

请注意，各种 CIL 操作码会隐式地从栈中弹出值以执行当前任务。例如，如果你尝试使用`sub`操作码对两个数字进行减法，很明显`sub`必须先弹出接下来的两个可用值，然后才能执行计算。计算完成后，结果值（意料之中）会再次被压入栈中。

### `.maxstack`指令

当你使用原始 CIL 编写方法实现时，需要注意一个名为`.maxstack`的特殊指令。顾名思义，`.maxstack`设置了在方法执行期间任何给定时刻可能被压入栈的最大变量数量。好消息是，`.maxstack`指令有一个默认值（`8`），这对于你可能编写的大多数方法来说应该是安全的。然而，如果你想明确指定，你可以手动计算栈上的局部变量数量并显式定义该值，如下所示：

```
.method public hidebysig instance void
Speak() cil managed
{
// 在此方法的作用域内，栈上恰好有 1 个值（字符串字面量）。
.maxstack 1
ldstr "Hello there..."
call void [mscorlib]System.Console::WriteLine(string)
ret
}
```

### 在 CIL 中声明局部变量

首先，我们来看看如何声明局部变量。假设你想在 CIL 中构建一个名为`MyLocalVariables()`的方法，该方法不接受参数并返回`void`。在该方法内部，你想定义三个局部变量，类型分别为`System.String`、`System.Int32`和`System.Object`。在 C#中，该成员如下所示（回想一下，局部作用域的变量不会获得默认值，应在进一步使用前设置初始状态）：

```
public static void MyLocalVariables()
{
    string myStr = "CIL code is fun!";
    int myInt = 33;
    object myObj = new object();
}
```

如果你要直接在 CIL 中构造`MyLocalVariables()`，可以编写如下代码：

```
.method public hidebysig static void
MyLocalVariables() cil managed
{
.maxstack 8
// 定义三个局部变量。
.locals init ([0] string myStr, [1] int32 myInt, [2] object myObj)
// 将一个字符串加载到虚拟执行栈上。
ldstr "CIL code is fun!"
// 弹出当前值并存储到局部变量[0]中。
stloc.0
// 加载一个类型为"i4"（int32 的简写）且值为 33 的常量。
ldc.i4 33
// 弹出当前值并存储到局部变量[1]中。
stloc.1
// 创建一个新对象并放置到栈上。
newobj instance void [mscorlib]System.Object::.ctor()
// 弹出当前值并存储到局部变量[2]中。
stloc.2
ret
}
```

如你所见，在原始 CIL 中分配局部变量的第一步是使用`.locals`指令，该指令与`init`属性配对使用。在相关括号的范围内，你的目标是为每个变量分配一个给定的数字索引（此处显示为`[0]`、`[1]`和`[2]`）。如你所见，每个索引由其数据类型和可选的变量名标识。定义局部变量后，你将一个值加载到栈上（使用各种以加载为中心的操作码），然后将该值存储到局部变量中（使用各种以存储为中心的操作码）。

### 在 CIL 中将参数映射到局部变量

你已经了解了如何使用`.locals init`指令在原始 CIL 中声明局部变量；然而，你尚未了解如何将传入参数映射到局部方法。考虑以下静态 C#方法：

```
public static int Add(int a, int b)
{
    return a + b;
}
```

这个看似简单的方法在 CIL 方面有很多内容。首先，传入的参数（`a`和`b`）必须使用`ldarg`（加载参数）操作码压入虚拟执行栈。接下来，将使用`add`操作码弹出栈上的下两个值，计算它们的和，然后将结果值再次存储到栈上。最后，通过`ret`操作码弹出该和并返回给调用者。如果你使用`ildasm.exe`反汇编这个 C#方法，你会发现`csc.exe`注入了许多额外的标记，但 CIL 代码的核心非常简单。

```
.method public hidebysig static int32 Add(int32 a,
int32 b) cil managed
{
.maxstack 2
ldarg.0 // 将"a"加载到栈上。
ldarg.1 // 将"b"加载到栈上。
add     // 将两个值相加。
ret
}
```

### 隐藏的`this`引用

请注意，两个传入参数（`a`和`b`）在 CIL 代码中通过其索引位置（索引 0 和索引 1）被引用，因为虚拟执行栈从位置 0 开始索引。

在检查或编写 CIL 代码时，需要注意的一点是，每个接受传入参数的非静态方法都会自动接收一个隐式的额外参数，该参数是对当前对象的引用（想想 C#中的`this`关键字）。鉴于此，如果`Add()`方法被定义为非静态，如下所示：

```
// 不再是静态的！
public int Add(int a, int b)
{
    return a + b;
}
```

传入的`a`和`b`参数将使用`ldarg.1`和`ldarg.2`（而不是预期的`ldarg.0`和`ldarg.1`操作码）加载。原因再次在于，槽位 0 实际上包含了隐式的`this`引用。请考虑以下伪代码：

```
// 这仅仅是伪代码！
.method public hidebysig static int32 AddTwoIntParams(
MyClass_HiddenThisPointer this, int32 a, int32 b) cil managed
{
ldarg.0 // 将 MyClass_HiddenThisPointer 加载到堆栈上。
ldarg.1 // 将 "a" 加载到堆栈上。
ldarg.2 // 将 "b" 加载到堆栈上。
...
}
```

### 在 CIL 中表示迭代结构

C# 编程语言中的迭代结构使用 `for`、`foreach`、`while` 和 `do` 关键字表示，每个关键字在 CIL 中都有特定的表示形式。考虑以下经典的 `for` 循环：

```
public static void CountToTen()
{
for(int i = 0; i < 10; i++)
;
}
```

现在，你可能还记得，`br` 操作码（`br`、`blt` 等）用于在满足某个条件时控制流程的中断。在此示例中，你设置了一个条件：当局部变量 `i` 等于或大于 10 时，`for` 循环应跳出其循环。每次循环，`i` 的值都会增加 1，此时会再次评估测试条件。

还要记住，当你使用任何 CIL 分支操作码时，都需要定义一个（或两个）特定的代码标签，用于标记条件为真时要跳转到的位置。考虑到这些要点，请思考以下通过 `ildasm.exe` 生成的（增强型）CIL 代码（包括自动生成的代码标签）：

# 使用 CIL 构建 .NET 程序集

现在你已经了解了原始 CIL 的语法和语义，是时候通过仅使用 `ilasm.exe` 和你选择的文本编辑器来构建一个 .NET 应用程序，以巩固你当前的理解了。具体来说，你的应用程序将包含一个私有部署的单文件 `*.dll`，其中包含两个类类型定义，以及一个与这些类型交互的基于控制台的 `*.exe`。

## 源代码

你可以在第 `18` 章子目录中找到 `CilTypes` 示例。

## 构建 `CILCars.dll`

首要任务是构建供客户端使用的 `*.dll`。打开一个文本编辑器，创建一个名为 `CILCars.il` 的新 `*.il` 文件。这个单文件程序集将使用两个外部 .NET 程序集。首先按如下方式更新你的代码文件：

```
// 引用 mscorlib.dll 和
// System.Windows.Forms.dll。
.assembly extern mscorlib
{
.publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
.ver 4:0:0:0
}
.assembly extern System.Windows.Forms
{
.publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
.ver 4:0:0:0
}
// 定义单文件程序集。
.assembly CILCars
{
.hash algorithm 0x00008004
.ver 1:0:0:0
}
.module CILCars.dll
```

此程序集将包含两个类类型。第一个类型 `CILCar` 定义了两个字段数据点（在此示例中为简单起见设为公共）和一个自定义构造函数。第二个类型 `CILCarInfo` 定义了一个名为 `Display()` 的静态方法，该方法将 `CILCar` 作为参数并返回 `void`。这两个类型都在 `CILCars` 命名空间中。在 CIL 中，`CILCar` 可以实现如下：

```
// CILCars.CILCar 类型的实现。
.namespace CILCars
{
.class public auto ansi beforefieldinit CILCar
extends [mscorlib]System.Object
{
// CILCar 的字段数据。
.field public string petName
.field public int32 currSpeed
// 自定义构造函数仅允许调用者
// 分配字段数据。
.method public hidebysig specialname rtspecialname
instance void .ctor(int32 c, string p) cil managed
{
.maxstack 8
// 将第一个参数加载到堆栈上并调用基类构造函数。
ldarg.0 // "this" 对象，而不是 int32！
call instance void [mscorlib]System.Object::.ctor()
// 现在将第一个和第二个参数加载到堆栈上。
ldarg.0 // "this" 对象
ldarg.1 // int32 参数
// 将堆栈顶部（int 32）成员存储在 currSpeed 字段中。
stfld int32 CILCars.CILCar::currSpeed
// 加载字符串参数并存储在 petName 字段中。
ldarg.0 // "this" 对象
ldarg.2 // 字符串参数
stfld string CILCars.CILCar::petName
ret
}
}
}
```

请记住，任何非静态成员的真正第一个参数都是当前对象引用，因此第一个 CIL 代码块只是加载对象引用并调用基类构造函数。接下来，你将传入的构造函数参数压入堆栈，并使用 `stfld`（存储在字段中）操作码将它们存储到类型的字段数据中。

现在让我们实现此命名空间中的第二个类型：`CILCarInfo`。该类型的核心在于静态 `Display()` 方法。简而言之，此方法的作用是获取传入的 `CILCar` 参数，提取其字段数据的值，并在 Windows 窗体消息框中显示它们。以下是 `CILCarInfo` 的完整实现（应在 `CILCars` 命名空间中定义），随后进行分析：

```
.class public auto ansi beforefieldinit CILCarInfo
extends [mscorlib]System.Object
{
.method public hidebysig static void
Display(class CILCars.CILCar c) cil managed
{
.maxstack 8
// 我们需要一个局部字符串变量。
.locals init ([0] string caption)
// 将字符串和传入的 CILCar 加载到堆栈上。
ldstr "{0}的速度是："
ldarg.0
// 现在将 CILCar 的 petName 值放在
// 堆栈上，并调用静态 String.Format() 方法。
ldfld string CILCars.CILCar::petName
call string [mscorlib]System.String::Format(string, object)
stloc.0
// 现在加载 currSpeed 字段的值并获取其字符串
// 表示形式（注意调用 ToString()）。
ldarg.0
ldflda int32 CILCars.CILCar::currSpeed
call instance string [mscorlib]System.Int32::ToString()
ldloc.0
// 现在使用加载的值调用 MessageBox.Show() 方法。
call valuetype [System.Windows.Forms]
System.Windows.Forms.DialogResult
[System.Windows.Forms]
System.Windows.Forms.MessageBox::Show(string, string)
pop
ret
}
}
```

尽管 CIL 代码量比你在 `CILCar` 实现中看到的要多一些，但事情仍然相当直接。首先，由于你定义的是一个静态方法，因此不必关心隐藏的对象引用（因此，`ldarg.0` 操作码实际上加载的是传入的 `CILCar` 参数）。

该方法首先将一个字符串（`"{0}的速度是："`）加载到堆栈上，然后是 `CILCar` 参数。在这两个值就位后，你加载 `petName` 字段的值，并调用静态的 `System.String.Format()` 方法，用 `CILCar` 的宠物名替换花括号占位符。

处理 `currSpeed` 字段时，执行的是相同的一般步骤，但请注意，这里使用的是 `ldflda` 操作码，该操作码会将参数的地址加载到栈上。此时，调用 `System.Int32.ToString()` 将该地址处的值转换为字符串类型。最后，在两个字符串都按需格式化后，调用 `MessageBox.Show()` 方法。

此时，你可以使用 `ilasm.exe` 通过以下命令编译新的 `*.dll`：

```
ilasm /dll CILCars.il
```

并使用 `peverify.exe` 验证所包含的 CIL，如下所示：

```
peverify CILCars.dll
```

## 构建 `CILCarClient.exe`

现在，你可以构建一个简单的 `*.exe` 程序集，其中包含一个 `Main()` 方法，该方法将执行以下操作：

*   创建一个 `CILCar` 对象
*   将该对象传递给静态方法 `CILCarInfo.Display()`

创建一个名为 `CarClient.il` 的新文件，并定义对 `mscorlib.dll` 和 `CILCars.dll` 的外部引用（不要忘记将此 .NET 程序集的副本放在客户端应用程序目录中！）。接下来，定义一个操作 `CILCars.dll` 程序集的单一类型（`Program`）。以下是完整代码：

```
// External assembly refs.
.assembly extern mscorlib
{
.publickeytoken = (B7 7A 5C 56 19 34 E0 89)
.ver 4:0:0:0
}
.assembly extern CILCars
{
.ver 1:0:0:0
}
// Our executable assembly.
.assembly CarClient
{
.hash algorithm 0x00008004
.ver 1:0:0:0
}
.module CarClient.exe
// Implementation of Program type.
.namespace CarClient
{
.class private auto ansi beforefieldinit Program
extends [mscorlib]System.Object
{
.method private hidebysig static void
Main(string[] args) cil managed
{
// Marks the entry point of the *.exe.
.entrypoint
.maxstack 8
// Declare a local CILCar variable and push
// values onto the stack for ctor call.
.locals init ([0] class
[CILCars]CILCars.CILCar myCilCar)
ldc.i4 55
ldstr "Junior"
// Make new CilCar; store and load reference.
newobj instance void
[CILCars]CILCars.CILCar::.ctor(int32, string)
stloc.0
ldloc.0
// Call Display() and pass in topmost value on stack.
call void [CILCars]
CILCars.CILCarInfo::Display(
class [CILCars]CILCars.CILCar)
ret
}
}
}
```

需要指出的一个重要操作码是 `.entrypoint`。回顾本章前面的讨论，此操作码用于标记 `*.exe` 中的哪个方法充当模块的入口点。实际上，由于 `.entrypoint` 是 CLR 识别要执行的初始方法的方式，因此该方法可以任意命名，尽管这里使用的是标准方法名 `Main()`。`Main()` 方法中的其余 CIL 代码是基本的基于栈的值的压入和弹出操作。

但请注意，创建 `CILCar` 对象涉及使用 `newobj` 操作码。与此相关，回顾一下，当你想使用原始 CIL 调用类型的成员时，需要使用双冒号语法，并且始终使用类型的完全限定名。至此，你可以使用 `ilasm.exe` 编译新文件，使用 `peverify.exe` 验证程序集，然后执行程序。在命令提示符下发出以下命令：

```
ilasm CarClient.il
peverify CarClient.exe
CarClient.exe
```

`源代码`

你可以在 `Chapter` `18` 子目录中找到 `CilCars` 示例。

`理解动态程序集`

可以肯定的是，用 CIL 构建一个复杂的 .NET 应用程序将是一项艰巨的工作。一方面，CIL 是一种极具表现力的编程语言，允许你与 CTS 允许的所有编程构造进行交互。另一方面，编写原始 CIL 代码是繁琐、易错且痛苦的。虽然知识就是力量，但你可能会想，记住 CIL 语法规则到底有多重要。答案是：“视情况而定。”可以肯定的是，你的大部分 .NET 编程工作都不需要你查看、编辑或编写 CIL 代码。然而，在掌握了 CIL 基础知识之后，你现在可以准备研究动态程序集（与静态程序集相对）的世界以及 `System.Reflection.Emit` 命名空间的作用。

你可能首先会问：“静态程序集和动态程序集之间到底有什么区别？”根据定义，静态程序集是直接从磁盘存储加载的 .NET 二进制文件，这意味着在 CLR 请求它们时，它们位于硬盘驱动器上的某个物理文件中（如果是多文件程序集，则可能是一组文件）。正如你可能猜到的，每次编译 C# 源代码时，最终都会得到一个静态程序集。

另一方面，动态程序集是在内存中即时创建的，使用的是 `System.Reflection.Emit` 命名空间提供的类型。`System.Reflection.Emit` 命名空间使得在运行时创建程序集及其模块、类型定义和 CIL 实现逻辑成为可能。完成此操作后，你可以将内存中的二进制文件保存到磁盘。当然，这会产生一个新的静态程序集。可以肯定的是，使用 `System.Reflection.Emit` 命名空间构建动态程序集的过程确实需要对 CIL 操作码的性质有一定程度的理解。

尽管创建动态程序集是一项相当高级（且不常见）的编程任务，但在各种情况下它们都很有用。以下是一个示例：

*   你正在构建一个 .NET 编程工具，需要根据用户输入按需生成程序集。
*   你正在构建一个程序，需要根据获取的元数据动态生成远程类型的代理。
*   你想要加载一个静态程序集，并动态地将新类型插入到二进制映像中。

话虽如此，让我们来看看 `System.Reflection.Emit` 中的类型。

`探索 System.Reflection.Emit 命名空间`

创建动态程序集需要你对 CIL 操作码有一定的熟悉程度，但 `System.Reflection.Emit` 命名空间的类型会尽可能地隐藏 CIL 的复杂性。例如，你可以直接使用 `TypeBuilder` 类，而不是直接指定定义类类型所需的 CIL 指令和属性。同样，如果你想定义一个新的实例级构造函数，则无需发出 `specialname`、`rtspecialname` 或 `.ctor` 标记；相反，你可以使用 `ConstructorBuilder`。表 18-8 记录了 `System.Reflection.Emit` 命名空间的关键成员。

**表 18-8.** `System.Reflection.Emit` 命名空间的选定成员

| 成员 | 含义 |
| :--- | :--- |
| `AssemblyBuilder` | 用于在运行时创建程序集（`*.dll` 或 `*.exe`）。`*.exe` 必须调用 `ModuleBuilder.SetEntryPoint()` 方法来设置作为模块入口点的方法。如果未指定入口点，将生成一个 `*.dll`。 |
| `ModuleBuilder` | 用于定义当前程序集中的模块集。 |
| `EnumBuilder` | 用于创建 .NET 枚举类型。 |
| `TypeBuilder` | 可用于在运行时在模块内创建类、接口、结构和委托。 |

### `System.Reflection.Emit` 核心类型

`MethodBuilder` `LocalBuilder` `PropertyBuilder` `FieldBuilder` `ConstructorBuilder` `CustomAttributeBuilder` `ParameterBuilder` `EventBuilder`

- 用于在运行时创建类型成员（如方法、局部变量、属性、构造函数和特性）。

`ILGenerator`

- 将 CIL 操作码发射到给定的类型成员中。

`OpCodes`

- 提供大量映射到 CIL 操作码的字段。此类型与 `System.Reflection.Emit.ILGenerator` 的各种成员结合使用。

通常，`System.Reflection.Emit` 命名空间中的类型允许你在构建动态程序集时以编程方式表示原始 CIL 令牌。你将在接下来的示例中看到许多这些成员；不过，`ILGenerator` 类型值得立即研究。

#### `System.Reflection.Emit.ILGenerator` 的作用

顾名思义，`ILGenerator` 类型的作用是将 CIL 操作码注入到给定的类型成员中。但是，你不能直接创建 `ILGenerator` 对象，因为此类型没有公共构造函数；相反，你可以通过调用构建器中心类型（如 `MethodBuilder` 和 `ConstructorBuilder` 类型）的特定方法来接收 `ILGenerator` 类型。示例如下：

```
// Obtain an ILGenerator from a ConstructorBuilder
// object named "myCtorBuilder".
ConstructorBuilder myCtorBuilder =
new ConstructorBuilder(/* ...various args... */);
ILGenerator myCILGen = myCtorBuilder.GetILGenerator();
```

一旦你拥有了 `ILGenerator`，就可以使用任意数量的方法发射原始 CIL 操作码。表 18-9 记录了 `ILGenerator` 的一些（但不是全部）方法。

表 18-9. `ILGenerator` 的各种方法

| 方法 | 含义 |
| --- | --- |
| `BeginCatchBlock()` | 开始一个 `catch` 块 |
| `BeginExceptionBlock()` | 开始一个异常作用域 |
| `BeginFinallyBlock()` | 开始一个 `finally` 块 |
| `BeginScope()` | 开始一个词法作用域 |
| `DeclareLocal()` | 声明一个局部变量 |
| `DefineLabel()` | 声明一个新标签 |
| `Emit()` | 被多次重载，允许你发射 CIL 操作码 |
| `EmitCall()` | 将 `call` 或 `callvirt` 操作码推入 CIL 流 |
| `EmitWriteLine()` | 发射对 `Console.WriteLine()` 的调用，使用不同类型的值 |
| `EndExceptionBlock()` | 结束一个异常块 |
| `EndScope()` | 结束一个词法作用域 |
| `ThrowException()` | 发射一条抛出异常的指令 |
| `UsingNamespace()` | 指定用于评估当前活动词法作用域的局部变量和监视的命名空间 |

`ILGenerator` 的关键方法是 `Emit()`，它与 `System.Reflection.Emit.OpCodes` 类类型配合使用。正如本章前面提到的，此类型公开了大量映射到原始 CIL 操作码的只读字段。这些成员的完整集合都在在线帮助中有文档记录，你将在接下来的页面中看到各种示例。

### 发射动态程序集

为了说明在运行时定义 .NET 程序集的过程，让我们逐步创建一个名为 `MyAssembly.dll` 的单文件动态程序集。在此模块中，有一个名为 `HelloWorld` 的类。`HelloWorld` 类支持一个默认构造函数和一个自定义构造函数，用于为 `string` 类型的私有成员变量（`theMessage`）赋值。此外，`HelloWorld` 支持一个名为 `SayHello()` 的公共实例方法，该方法向标准 I/O 流打印问候语，以及另一个名为 `GetMsg()` 的实例方法，该方法返回内部的私有字符串。实际上，你将编程生成以下类类型：

```csharp
// This class will be created at runtime
// using System.Reflection.Emit.
public class HelloWorld
{
    private string theMessage;
    HelloWorld() {}
    HelloWorld(string s) {theMessage = s;}
    public string GetMsg() {return theMessage;}
    public void SayHello()
    {
        System.Console.WriteLine("Hello from the HelloWorld class!");
    }
}
```

假设你已经创建了一个名为 `DynamicAsmBuilder` 的新 Visual Studio 控制台应用程序项目，并导入了 `System.Reflection`、`System.Reflection.Emit` 和 `System.Threading` 命名空间。在 `Program` 类中定义一个名为 `CreateMyAsm()` 的静态方法。这个单一方法负责以下事项：

- 定义动态程序集的特性（名称、版本等）
- 实现 `HelloClass` 类型
- 将内存中的程序集保存到物理文件

另请注意，`CreateMyAsm()` 方法接受一个 `System.AppDomain` 类型作为单个参数，该参数将用于获取与当前应用程序域关联的 `AssemblyBuilder` 类型（有关 .NET 应用程序域的讨论，请参见第 17 章）。以下是完整的代码，随后进行分析：

# 动态创建程序集

```csharp
// The caller sends in an AppDomain type.
public static void CreateMyAsm(AppDomain curAppDomain)
{
    // Establish general assembly characteristics.
    AssemblyName assemblyName = new AssemblyName();
    assemblyName.Name = "MyAssembly";
    assemblyName.Version = new Version("1.0.0.0");

    // Create new assembly within the current AppDomain.
    AssemblyBuilder assembly =
        curAppDomain.DefineDynamicAssembly(assemblyName, AssemblyBuilderAccess.Save);

    // Given that we are building a single-file
    // assembly, the name of the module is the same as the assembly.
    ModuleBuilder module =
        assembly.DefineDynamicModule("MyAssembly", "MyAssembly.dll");

    // Define a public class named "HelloWorld".
    TypeBuilder helloWorldClass = module.DefineType("MyAssembly.HelloWorld", TypeAttributes.Public);

    // Define a private String member variable named "theMessage".
    FieldBuilder msgField =
        helloWorldClass.DefineField("theMessage", Type.GetType("System.String"), FieldAttributes.Private);

    // Create the custom ctor.
    Type[] constructorArgs = new Type[1];
    constructorArgs[0] = typeof(string);
    ConstructorBuilder constructor =
        helloWorldClass.DefineConstructor(MethodAttributes.Public,
        CallingConventions.Standard ,
        constructorArgs);
    ILGenerator constructorIL = constructor.GetILGenerator();

    constructorIL.Emit(OpCodes.Ldarg_0);
    Type objectClass = typeof(object);
    ConstructorInfo superConstructor = objectClass.GetConstructor(new Type[0]);
    constructorIL.Emit(OpCodes.Call, superConstructor);
    constructorIL.Emit(OpCodes.Ldarg_0);
    constructorIL.Emit(OpCodes.Ldarg_1);
    constructorIL.Emit(OpCodes.Stfld, msgField);
    constructorIL.Emit(OpCodes.Ret);

    // Create the default ctor.
    helloWorldClass.DefineDefaultConstructor(MethodAttributes.Public);

    // Now create the GetMsg() method.
    MethodBuilder getMsgMethod =
        helloWorldClass.DefineMethod("GetMsg", MethodAttributes.Public ,
        typeof(string), null);
    ILGenerator methodIL = getMsgMethod.GetILGenerator();
    methodIL.Emit(OpCodes.Ldarg_0);
    methodIL.Emit(OpCodes.Ldfld, msgField);
    methodIL.Emit(OpCodes.Ret);

    // Create the SayHello method.
    MethodBuilder sayHiMethod =
        helloWorldClass.DefineMethod("SayHello",
        MethodAttributes.Public, null, null);
    methodIL = sayHiMethod.GetILGenerator();
    methodIL.EmitWriteLine("Hello from the HelloWorld class!");
    methodIL.Emit(OpCodes.Ret);

    // "Bake" the class HelloWorld.
    // (Baking is the formal term for emitting the type.)
    helloWorldClass.CreateType();

    // (Optionally) save the assembly to file .
    assembly.Save("MyAssembly.dll");
}
```

## 发射程序集和模块集

方法体首先通过使用`AssemblyName`和`Version`类型（定义在`System.Reflection`命名空间中）来建立关于程序集的最小特征集。接下来，通过实例级别的`AppDomain.DefineDynamicAssembly()`方法获取`AssemblyBuilder`类型（回想一下，调用者会将`AppDomain`引用传递给`CreateMyAsm()`方法），如下所示：

```csharp
// Establish general assembly characteristics
// and gain access to the AssemblyBuilder type.
public static void CreateMyAsm(AppDomain curAppDomain)
{
    AssemblyName assemblyName = new AssemblyName();
    assemblyName.Name = "MyAssembly";
    assemblyName.Version = new Version("1.0.0.0");
    // Create new assembly within the current AppDomain.
    AssemblyBuilder assembly =
        curAppDomain.DefineDynamicAssembly(assemblyName,
        AssemblyBuilderAccess.Save);
    ...
}
```

如你所见，在调用`AppDomain.DefineDynamicAssembly()`时，必须指定要定义的程序集的访问模式，`表 18-10`中列出了最常见的值。

**表 18-10.** `AssemblyBuilderAccess` 枚举的常用值

| 值 | 含义 |
| --- | --- |
| `ReflectionOnly` | 表示动态程序集只能被反射 |
| `Run` | 表示动态程序集可以在内存中执行，但不能保存到磁盘 |
| `RunAndSave` | 表示动态程序集可以在内存中执行，并保存到磁盘 |
| `Save` | 表示动态程序集可以保存到磁盘，但不能在内存中执行 |

下一个任务是为新程序集定义模块集。由于程序集是单文件单元，你只需要定义一个模块。如果要构建多文件程序集，可以使用`DefineDynamicModule()`方法，并指定一个可选的第二个参数来表示给定模块的名称（例如，`myMod.dotnetmodule`）。然而，在创建单文件程序集时，模块的名称将与程序集本身的名称相同。无论如何，一旦`DefineDynamicModule()`方法返回，你将获得一个有效的`ModuleBuilder`类型的引用。

```
// The single-file assembly.
ModuleBuilder module =
    assembly.DefineDynamicModule("MyAssembly", "MyAssembly.dll");
```

### `ModuleBuilder` 类型的作用

`ModuleBuilder` 是在开发动态程序集时使用的关键类型。正如你所料，`ModuleBuilder` 支持许多成员，允许你定义给定模块中包含的类型集（类、接口、结构等）以及其中包含的嵌入资源集（字符串表、图像等）。表 18-11 描述了一些以创建为中心的方法。（请注意，每个方法都会返回一个相关的类型，该类型表示你想要构造的类型。）

`表 18-11.` `ModuleBuilder` 类型的选择性成员

| 方法 | 含义 |
| --- | --- |
| `DefineEnum()` | 用于发出 .NET 枚举定义 |
| `DefineResource()` | 定义要存储在此模块中的托管嵌入资源 |
| `DefineType()` | 构造一个 `TypeBuilder`，允许你定义值类型、接口和类类型（包括委托） |

`ModuleBuilder` 类中需要了解的关键成员是 `DefineType()`。除了指定类型的名称（通过简单字符串）之外，你还需要使用 `System.Reflection.TypeAttributes` 枚举来描述类型本身的格式。表 18-12 列出了 `TypeAttributes` 枚举的一些（但不是全部）关键成员。

`表 18-12.` `TypeAttributes` 枚举的选择性成员

| 成员 | 含义 |
| --- | --- |
| `Abstract` | 指定该类型是抽象的 |
| `Class` | 指定该类型是一个类 |
| `Interface` | 指定该类型是一个接口 |
| `NestedAssembly` | 指定该类具有程序集可见性的嵌套，因此只能由其程序集内的方法访问。 |
| `NestedFamANDAssem` | 指定该类具有程序集和族可见性的嵌套，因此只能由其族和程序集交集内的方法访问。 |
| `NestedFamily` | 指定该类具有族可见性的嵌套，因此只能由其自身类型及任何子类型内的方法访问。 |
| `NestedFamORAssem` | 指定该类具有族或程序集可见性的嵌套，因此只能由其族和程序集并集内的方法访问。 |
| `NestedPrivate` | 指定该类具有私有可见性的嵌套。 |
| `NestedPublic` | 指定该类具有公共可见性的嵌套。 |
| `NotPublic` | 指定该类不是公共的。 |
| `Public` | 指定该类是公共的。 |
| `Sealed` | 指定该类是具体的且不能被扩展。 |
| `Serializable` | 指定该类可以被序列化。 |

### 发出 HelloClass 类型和字符串成员变量

现在你已经更好地理解了 `ModuleBuilder.CreateType()` 方法的作用，让我们看看如何发出公共的 `HelloWorld` 类类型和私有字符串变量。

```csharp
// Define a public class named "MyAssembly.HelloWorld".
TypeBuilder helloWorldClass = module.DefineType("MyAssembly.HelloWorld",
TypeAttributes.Public);
// Define a private String member variable named "theMessage".
FieldBuilder msgField =
helloWorldClass.DefineField("theMessage",
Type.GetType("System.String"),
FieldAttributes.Private);
```

注意 `TypeBuilder.DefineField()` 方法如何提供对 `FieldBuilder` 类型的访问。`TypeBuilder` 类还定义了其他方法，用于访问其他“构建器”类型。例如，`DefineConstructor()` 返回一个 `ConstructorBuilder`，`DefineProperty()` 返回一个 `PropertyBuilder`，依此类推。

### 发出构造函数

如前所述，`TypeBuilder.DefineConstructor()` 方法可用于为当前类型定义构造函数。然而，在实现 `HelloClass` 的构造函数时，你需要将原始 CIL 代码注入到构造函数体中，该代码负责将传入的参数赋值给内部的私有字符串。要获取 `ILGenerator` 类型，你可以从所引用的相应“构建器”类型（在本例中为 `ConstructorBuilder` 类型）调用 `GetILGenerator()` 方法。

`ILGenerator` 类的 `Emit()` 方法是负责将 CIL 放入成员实现的实体。`Emit()` 本身频繁使用 `OpCodes` 类类型，该类通过只读字段公开 CIL 的操作码集。例如，`OpCodes.Ret` 表示方法调用的返回，`OpCodes.Stfld` 对成员变量进行赋值，`OpCodes.Call` 用于调用给定方法（在本例中为基类构造函数）。鉴于此，请思考以下构造函数逻辑：

```csharp
// Create the custom constructor taking
// a single System.String argument.
Type[] constructorArgs = new Type[1];
constructorArgs[0] = typeof(string);
ConstructorBuilder constructor =
helloWorldClass.DefineConstructor(MethodAttributes.Public,
CallingConventions.Standard, constructorArgs);
// Now emit the necessary CIL into the ctor.
ILGenerator constructorIL = constructor.GetILGenerator();
constructorIL.Emit(OpCodes.Ldarg_0);
Type objectClass = typeof(object);
ConstructorInfo superConstructor = objectClass.GetConstructor(new Type[0]);
constructorIL.Emit(OpCodes.Call, superConstructor); // Call base class ctor.
// Load the object's "this" pointer on the stack .
constructorIL.Emit(OpCodes.Ldarg_0);
// Load incoming argument on virtual stack and store in msgField.
constructorIL.Emit(OpCodes.Ldarg_1);
constructorIL.Emit(OpCodes.Stfld, msgField); // Assign msgField.
constructorIL.Emit(OpCodes.Ret);             // Return.
```

现在，你很清楚，一旦为某个类型定义了自定义构造函数，默认构造函数就会被静默移除。要重新定义无参构造函数，只需按如下方式调用 `TypeBuilder` 类型的 `DefineDefaultConstructor()` 方法：

```csharp
// 重新插入默认构造函数。
helloWorldClass.DefineDefaultConstructor(MethodAttributes.Public);
```

这一行调用会发出用于定义默认构造函数的标准 CIL 代码。

```
.method public hidebysig specialname rtspecialname
instance void .ctor() cil managed
{
.maxstack 1
ldarg.0
call instance void [mscorlib]System.Object::.ctor()
ret
}
```

### 发出 `SayHello()` 方法

最后但同样重要的是，让我们来考察发出 `SayHello()` 方法的过程。第一项任务是从 `helloWorldClass` 变量中获取一个 `MethodBuilder` 类型。完成此操作后，你定义该方法并获取底层的 `ILGenerator` 来注入 CIL 指令，如下所示：
```

# CIL与动态程序集

```csharp
// 创建 SayHello 方法。
MethodBuilder sayHiMethod =
helloWorldClass.DefineMethod("SayHello",
MethodAttributes.Public, null, null);
methodIL = sayHiMethod.GetILGenerator();
// 向控制台写入一行。
methodIL.EmitWriteLine("Hello from the HelloWorld class!");
methodIL.Emit(OpCodes.Ret);
```

这里你建立了一个公共方法（`MethodAttributes.Public`），它不接受任何参数且不返回任何值（由 `DefineMethod()` 调用中包含的 `null` 条目标记）。同时请注意 `EmitWriteLine()` 调用。`ILGenerator` 类的这个辅助成员会自动向标准输出写入一行，省去了不少麻烦。

## 使用动态生成的程序集

现在你已经有了创建和保存程序集的逻辑，接下来只需要一个类来触发该逻辑。为了形成一个完整的闭环，假设你当前的项目定义了另一个名为 `AsmReader` 的类。`Main()` 中的逻辑通过 `Thread.GetDomain()` 方法获取当前的 `AppDomain`，该域将用于承载你动态创建的程序集。一旦获得引用，你就能调用 `CreateMyAsm()` 方法。

为了让事情更有趣一点，在调用 `CreateMyAsm()` 返回后，你将执行一些后期绑定（参见第 15 章），将新创建的程序集加载到内存中，并与 `HelloWorld` 类的成员进行交互。按如下方式更新你的 `Main()` 方法：

```csharp
static void Main(string[] args)
{
Console.WriteLine("***** 神奇动态程序集构建器应用 *****");
// 获取当前线程的应用程序域。
AppDomain curAppDomain = Thread.GetDomain();
// 使用我们的辅助函数创建动态程序集。
CreateMyAsm(curAppDomain);
Console.WriteLine("-> 已完成创建 MyAssembly.dll。");
// 现在从文件加载新程序集。
Console.WriteLine("-> 正在从文件加载 MyAssembly.dll。");
Assembly a = Assembly.Load("MyAssembly");
// 获取 HelloWorld 类型。
Type hello = a.GetType("MyAssembly.HelloWorld");
// 创建 HelloWorld 对象并调用正确的构造函数。
Console.Write("-> 输入要传递给 HelloWorld 类的消息：");
string msg = Console.ReadLine();
object[] ctorArgs = new object[1];
ctorArgs[0] = msg;
object obj = Activator.CreateInstance(hello, ctorArgs);
// 调用 SayHello 并显示返回的字符串。
Console.WriteLine("-> 通过后期绑定调用 SayHello()。");
MethodInfo mi = hello.GetMethod("SayHello");
mi.Invoke(obj, null);
// 调用方法。
mi = hello.GetMethod("GetMsg");
Console.WriteLine(mi.Invoke(obj, null));
}
```

实际上，你刚刚创建了一个能够在运行时创建和执行 .NET 程序集的 .NET 程序集！至此，我们对 CIL 和动态程序集角色的探讨就结束了。希望本章加深了你对 .NET 类型系统、CIL 的语法和语义，以及 C# 编译器在编译时如何处理代码的理解。

### 源代码

你可以在第 `18` 章的子目录中找到 `DynamicAsmBuilder` 项目。

## 总结

本章概述了 CIL 的语法和语义。与 C# 等更高级的托管语言不同，CIL 不仅仅定义了一组关键字，还提供了指令（用于定义程序集及其类型的结构）、属性（用于进一步限定给定指令）和操作码（用于实现类型成员）。

你了解了一些以 CIL 为中心的编程工具，并学习了如何使用往返工程通过新的 CIL 指令来修改 .NET 程序集的内容。之后，你花时间学习了如何建立当前（及引用的）程序集、命名空间、类型和成员。最后，我通过一个简单的示例，仅使用 CIL、命令行工具和一些努力，构建了一个 .NET 代码库和可执行文件。

最后，你初步了解了创建动态程序集的过程。使用 `System.Reflection.Emit` 命名空间，可以在运行时在内存中定义一个 .NET 程序集。正如你亲眼所见，使用这个特定的 API 需要你对 CIL 代码的语义有相当详细的了解。虽然构建动态程序集对于大多数 .NET 应用程序来说并非常见任务，但对于那些需要构建支持工具和其他编程实用程序的人来说，它可能非常有用。