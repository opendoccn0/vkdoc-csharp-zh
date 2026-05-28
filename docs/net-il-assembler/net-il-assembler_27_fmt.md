# 编译器如何处理字面量字段

但编译器是如何处理字面量字段的呢？如果每次使用枚举（如你所知，枚举由字面量字段表示）中的常量时，编译器都会调用反射 API 来获取该常量的值，那么性能损失可想而知。大多数编译器比这更聪明：它们在编译时解析字面量字段，将对字面量字段的引用替换为这些字段的显式常量值，这样一来，字面量字段在运行时就不会起作用了。

`ILAsm` 严格遵循公共语言运行时的功能，它允许定义 `Constant` 元数据，但在编译时并不做符号到值的解析。从 `ILAsm` 和运行时的角度来看，枚举类型是真实的、有区别的类型，但枚举中列出的符号常量并不是真实的。你可以引用一个 `enum`，但永远不能引用它的字面量字段。

## 映射字段

通过将字段映射到 PE 文件中定义的数据，并将这些数据设置为初始化值，可以为静态字段提供无条件初始化。在 `ILAsm` 中将字段映射到数据的语法如下：

```
<mapped_field_decl> ::= .field<flags> <type> <name> at<data_label>
```

下面是一个示例：

```
.field public static int64ii at data_ii
```

非终结符 `<data_label>` 是一个简单名称，用于标记该字段所映射到的数据段。`ILAsm` 编译器允许将字段映射到“普通”数据段 (`.sdata`) 或线程本地存储段 (`.tls`)，具体取决于字段映射所引用的数据声明。字段只能映射到与其声明位于同一模块中的数据（数据声明的相关信息请参见下一节“数据常量声明”）。

映射字段的结果是在 `FieldRVA` 表中生成一条记录，该记录包含两个条目：

* `RVA`（4 字节无符号整数）：字段所映射到的数据的相对虚拟地址。
* `Field`（`Field` 表的 RID）：被映射的 `Field` 记录的索引。

多个字段可以映射到同一位置，但每个字段只能映射到一个位置。因此，重复的 `FieldRVA` 记录（具有相同的 `Field` 值和不同的 `RVA` 值）被视为无效元数据。不过，加载器对重复的 `FieldRVA` 记录并不特别在意；它只会使用该字段遇到的第一个可用记录，而忽略其余部分。

字段映射技术存在几个问题。第一个问题（嗯，其实算不上大问题）是，显然只有静态字段才能被映射。即使你可以映射实例字段，每个实例也会被映射到同一块物理内存，使得这些字段实际上成为静态的（被所有实例共享）。映射实例字段被视为无效元数据，但对加载器没有严重后果；如果字段不是静态的，加载器甚至不会去检查该字段是否被映射。映射实例字段的实际效果仅仅是让 `FieldRVA` 表变得臃肿。IL 汇编器会将映射实例字段视为错误，并产生错误消息。

第二个问题在某种程度上是第一个问题的衍生：被映射的静态字段是“静态中的静态”。当多个应用程序域共享同一个进程（例如在 ASP.NET 中）且多个应用程序域共享一个已加载的程序集时，该程序集被映射的字段会被所有应用程序域共享，这与“普通”静态字段（每个应用程序域独立拥有）不同。

第三个问题是：如果字段的类型包含对象引用（对象或数组），则该字段不能被映射。数据段不在垃圾回收器的可达范围之内，因此无法保证放置在数据段中的对象引用的有效性。如果加载器在映射字段的类型中发现对象引用，它会抛出 `TypeLoad` 异常并中止加载，即使代码是以完全信任模式从本地驱动器运行，并且所有与安全相关的检查都已禁用。加载器会检查字段类型的所有层级是否存在对象引用；换句话说，它会检查构成该类型的所有字段的类型，再检查构成这些类型的字段的类型，依此类推。

第四个问题是：在可验证代码中，如果字段的类型（当然是值类型）包含非公共实例字段，则该字段不能被映射。此限制背后的理由是：如果你用一个包含非公共成员的类型映射了一个字段，你可以将另一个全部为公共类型的字段映射到同一位置，然后通过这第二个映射，获得对第一个类型的非公共成员字段的无限制访问。加载器会检查映射字段类型的所有层级是否存在非公共成员，如果发现此类成员，则抛出 `TypeLoad` 异常。与对象引用检查不同，此检查仅在需要代码验证时执行；当代码以完全信任模式从本地驱动器运行时，该检查会被禁用。

但请注意，映射字段本身可以被声明为非公共的，这不会产生不良后果。这基于一个简单的假设：如果开发者决定让自己的非公共字段重叠，从而规避公共语言运行时对象模型的访问控制机制，那么他们很可能知道自己在做什么。

最后一个值得一提的问题是：初始化数据是“原样”提供的，即按照它在 PE 文件中定义的样子。如果你在创建该 PE 文件以外的平台上运行代码，可能会面临一些不良后果。举一个简单的例子：假设你将一个 `int32` 字段映射到包含字节 `0xAA`、`0xBB`、`0xCC` 和 `0xDD` 的数据。在小端平台上（例如 Intel 平台），该字段被初始化为 `0xDDCCBBAA`，而在大端平台上……嗯，你明白的。

上述这些问题并不妨碍编译器使用字段映射进行初始化。

IL 汇编器 2.0 或更高版本提供了一种将字段映射到显式指定内存地址的方法。在这种情况下，`<data label>` 名称必须采用 `@<十进制格式的 RVA>` 的形式。由于存在明显风险（通常在程序编译之前你不知道目标 RVA），这种方法很难推荐用于一般用途，但在某些有限的情况下（当你*事先知道* RVA 时）它可能很有用。例如，考虑以下声明：

```
.field public static int16NTHeaderMagic at@152
```

## 数据常量声明

`ILAsm` 中的数据常量声明语法如下：

```
<data_decl> ::= .data[ tls] [<data_label> = ] <data_items>
```

其中 `<data_label>` 是一个简单名称，在模块内唯一。

```
<data_items> ::= { <data_item> [ , <data_item>* ] } | <data_item>
```

而

```
<data_item> ::= <data_type> [ ( <value> ) ] [ [ <count> ]  ]
```

数据常量根据是否存在 `tls` 关键字被发送到 `.sdata` 段或 `.tls` 段，发送顺序与它们在源代码中的声明顺序相同。未标记的数据声明可用于在已标记的数据声明之间填充，大概没有其他用途，因为如果没有标签，就无法将字段映射到这些数据。未标记的——或者更准确地说，未被引用的——数据可能在往返（反汇编-重新汇编）过程中丢失，因为 IL 反汇编器只输出被引用的数据。

非终结符 `<data_type>` 指定数据类型（参见表 9-2）。IL 汇编程序仅使用该数据类型来识别 `<value>` 的大小和字节布局（以便正确生成数据），而不会将其作为元数据或数据本身的一部分发出。由于无法知道数据发出时的预期类型，IL 反汇编程序始终使用最通用的形式——字节数组——来表示数据。

表 9-2. 数据常量定义的类型

![Table9-2.jpg](img/Table9-2.jpg)

若未指定 `<value>`，数据将被初始化为所有位均为零的值。因此，从 PE 文件结构的角度来看，这仍然是“已初始化数据”，意味着该数据是 PE 文件磁盘映像的一部分。

方括号中可选的 `<count>` 表示数据项的重复次数。以下是一些示例：

```
.data tls T_01 = int32(1234)
// 4 bytes in .tls section, value 0x000004D2
.data tls int32
// unnamed 4 bytes padding in .tls section, value doesn't matter
.data D_01 = int32(1234)[32]      // 32 4-byte integers in .sdata section,
                                 //  Each equal to 0x000004D2
.data D_02 = char*("Helloworld!")// Unicode string in .sdata section
```

## 显式布局与联合声明

尽管实例字段无法映射到数据，但可以直接指定这些字段的位置。你可能还记得第 7 章的内容：类或值类型可以带有 `explicit` 标志——这是一个特殊标志，指示元数据中包含供加载器使用的关于此类布局的确切方案。该信息保存在 `FieldLayout` 元数据表中，其记录包含以下两个条目：

*   `OffSet`（4 字节无符号整数）：字段在类布局中的相对偏移量（*非* RVA），如果是顺序布局，则为字段的序号。该偏移量相对于类实例数据的起始位置。
*   `Field`（指向 `Field` 表的 RID）：为其指定偏移量的字段的索引。

在 ILAsm 中，字段偏移量通过在 `.field` 关键字后紧跟方括号中的偏移量值来指定，如下所示：

# 显式布局与全局字段

## 显式布局

```
.class public value sealed explicit MyStruct
{
   .field[0] public int32ii
   .field[4] public float64dd
   .field[12] public boolbb
}
```

只有实例字段可以指定偏移量。由于静态字段不属于类实例布局的一部分，为它们指定显式偏移量没有意义，并被视为元数据错误。如果为静态字段指定了偏移量，加载器的行为与处理映射的实例字段时相同：如果字段是静态的，加载器不会检查该字段是否指定了偏移量。因此，引用静态字段的 `FieldLayout` 记录不过是浪费内存。

在具有显式布局的类中，所有实例字段都必须指定偏移量。如果某个实例字段没有关联的 `FieldLayout` 记录，加载器将抛出 `TypeLoad` 异常并中止加载。显然，一个字段只能有一个偏移量，因此具有相同 `Field` 条目的重复 `FieldLayout` 记录是非法的。这在运行时不会被检查，因为这种元数据无效性并不严重：加载器会为当前字段采用第一个可用的 `FieldLayout` 记录，而忽略任何重复项。不过值得记住的是，虽然提供错误的元数据并不总是导致程序中止，但几乎必然会导致应用程序出现（程序员）意外行为。

对象引用（类、数组）的放置受到一个普遍限制：对象引用类型的字段必须按指针大小对齐——根据平台不同为 4 字节或 8 字节。

```
.class public value sealed explicit MyStruct
{
   .field[0] public int16ii
   .field[2] public string str   //Illegal on 32-bit and 64- bit
   .field[6] public int16jj
   .field[8] public int32kk
   .field[12] public object oo   //Illegal on 64-bit platform
   .field[16] public int32[]iArr//Legal on both platforms
}
```

此对齐要求可能导致平台依赖性，除非你决定始终将对象引用类型的字段对齐到 8 字节，这适用于 32 位和 64 位平台。

包含对象引用的显式布局值类型必须具有等于指针大小整数倍的总大小。原因显而易见：想象一下如果你声明一个此类值类型的数组会发生什么。

显式布局是在 IL 中实现联合的标准方法。通过显式指定字段偏移量，你可以让字段以任意方式重叠。例如，假设你想将一个 4 字节无符号整数同时视为一个整体、一对 2 字节的字，或者 4 个字节。用 C++表示法，相应的构造如下：

```
union MultiDword {
   DWORD dw;
   union {
      struct {
         WORD w1;
         WORD w2;
      };
      struct {
         BYTE b1;
         BYTE b2;
         BYTE b3;
         BYTE b4;
      };
   };
};
```

在 ILAsm 中，同一个联合将写成如下形式：

```
.class public value sealed explicit MultiDword
{
   .field[0] public uint32dw

.field[0] public uint16w1
   .field[2] public uint16w2

.field[0] public uint8b1
   .field[1] public uint8b2
   .field[2] public uint8b3
   .field[3] public uint8b4
}
```

对显式布局联合的唯一限制是：如果重叠的字段包含对象引用，这些对象引用不得与任何其他字段重叠。

```
.class public value sealed explicit StrAndIndex
{
   .field[0] public string Str// Reference, size 4 bytes
                                // on 32-bit platform
   .field[4] public uint32Index
}
.class public value sealed explicit MyUnion
{
   .field[0] public valuetype StrAndIndex str_and_index
   .field[0] public uint64whole_thing// Illegal!
   .field[0] public string str// Legal, but unverifiable
   .field[2] public uint32half_and_half// Illegal!
   .field[4] public uint32index//  Legal, object reference
                                  //  not overlapped
}
```

这种对对象引用的“联合化”将提供直接修改这些引用的手段，这可能会彻底扰乱垃圾回收器的运行。加载器会检查显式布局中对象引用是否重叠；如果发现任何重叠，它将抛出 `TypeLoad` 异常并中止加载。

不过，这条规则有一个有趣的例外：对象引用可以与其他对象引用重叠（只允许完全重叠，禁止部分重叠）。在我看来，这像是类型安全中的一个巨大漏洞。另一方面，这种重叠仅在完全信任模式下允许，而在完全信任模式下，你甚至可以做出更糟糕的事情（例如运行本机非托管代码）。

如果拥有某个字段的类型具有 `sequential` 布局，则该字段也可以有关联的 `FieldLayout` 记录。在这种情况下，`FieldLayout` 记录的 `OffSet` 条目保存的是字段序号而非偏移量。属于顺序布局类的字段不需要都有关联的 `FieldLayout` 记录，但如果类中某个字段有这样的关联记录，那么其余所有字段也必须都有。对于具有顺序布局的类型，ILAsm 中字段声明的语法与显式布局类似，只不过方括号中的整数值表示字段的序号而非偏移量：

```
.class public value sealed sequential OneTwoThreeFour
{
   .field[0] public uint8one
   .field[1] public uint8two
   .field[2] public uint8three
   .field[3] publicuint8four
}
```

## 全局字段

在任何类的作用域外部声明的字段被称为 `global` 字段。它们不属于任何类，而是属于声明它们的模块。一个模块由一个特殊的 `TypeDef` 记录表示，其 RID=1，名称为 `<Module>`，因此，所有关于字段记录如何通过其父 `TypeDef` 记录的引用来标识的规范都得到了遵守。

全局字段必须是静态的。由于程序集加载时只有一个模块实例存在，并且无法创建模块的其他实例，这一限制似乎显而易见。

全局字段可以具有 `public`、`private` 或 `privatescope` 可访问性标志——至少元数据的有效性规则是这样规定的。然而，正如你在第 1 章中所看到的，全局项（字段或方法）可以具有任何可访问性标志，而加载器仅将这些标志解释为 `assembly`、`private` 或 `privatescope`。`public`、`assembly` 和 `famorassem` 标志都被解释为 `assembly`，而 `family`、`famandassem` 和 `private` 标志都被解释为 `private`。全局字段不能从程序集外部访问，因此它们不具备真正的 `public` 可访问性。并且由于无法从 `<module>` 派生任何类型，与家族相关的可访问性问题也无实际意义。

无论声明了何种可访问性，全局字段都可以从模块内的任何位置访问。在这方面，在模块内声明并使用全局字段的类拥有与嵌套在模块中相同的访问权限。当然，元数据中并不包含这种嵌套的任何指示。

对同一模块内声明的全局字段的引用不包含 `<class_ref>::` 部分。

```
<global_field_ref> ::= [ field] <field_type> <field_name>
```

当引用的性质无法从上下文中推断时，例如在 `ldtoken` 指令中，会特别使用关键字 `field`。

对程序集内不同模块中声明的全局字段的引用也缺少类名，但具有解析范围。

```
<global_field_ref> ::= [ field] <field_type> [ .module<mod_name>]::<field_ name>
```

以下是此类声明的两个示例：

```
ldsfld int32 globalInt
// 来自本模块的 globalInt 字段
ldtoken field int32[ .module supporting.dll]::globalInt
// 来自其他模块的 globalInt
```

由于全局字段是静态的，除了通过将它们映射到数据之外，你不能显式指定其布局。因此，如果你使用全局字段实现你的 4-2-1 字节联合体`MultiDword`，它将如下所示：

```
.field public static uint32 dw at D_00
.field public static uint16 w1 at D_00
.field public static uint16 w2 at D_02
.field public static uint8 b1 at D_00
.field public static uint8 b2 at D_01
.field public static uint8 b3 at D_02
.field public static uint8 b4 at D_03
.data D_00 = int8(0)
.data D_01 = int8(0)
.data D_02 = int8(0)
.data D_03 = int8(0)
...
ldc.i4.1
stsfld uint8 b3  // 设置第三个字节的值
```

幸运的是，你不需要每次都需要全局联合体时都这样做。相反，你可以像之前一样声明值类型`MultiDword`，然后声明一个该类型的全局字段：

```
.field public static valuetype MultiDword multi_dword
...
ldc.i4.1
ldsflda valuetype MultiDword multi_dword
// 加载对该字段的引用
// 作为 MultiDword 的实例
stfld uint8 MultiDword::b3  // 设置第三个字节的值
```

## 构造函数与数据常量

你已经了解了字段映射作为一种字段初始化技术，我也列出了这种技术的缺点和限制。字段映射带有明显的“非托管”气息，但编译器仍然常规地使用它进行字段初始化。有没有一种方法可以在不映射字段的情况下初始化字段？答案是肯定的。

公共语言运行时对象模型提供了两种特殊方法：实例构造函数（`.ctor`）和类构造函数（`.cctor`），也称为类型初始化器。这里我们有点超前了；第 10 章会全面讨论方法，尤其是构造函数，因此我不在这里详述细节。现在，你只需要知道关于`.ctor`和`.cctor`的是：`.ctor`在创建类型的新实例时执行，而`.cctor`在类型加载之后、任何类型成员被访问之前执行。类构造函数是静态的，并且只能处理类型的静态成员，因此你有了一个完美的字段初始化设置：`.cctor`负责静态字段，`.ctor`负责实例字段。

那么全局字段呢？好消息是，你可以定义一个全局的`.cctor`。通过构造函数进行字段初始化远比字段映射优越，并且没有之前“映射字段”一节中描述的那些限制。坏处呢？不幸的是，构造函数初始化必须在运行时执行，消耗处理器周期，而映射字段在模块加载后“就在那里”。映射字段不需要额外的初始化操作。这种代价是否值得换取字段初始化方面更大的自由度和安全性，取决于具体情况，但总的来说，我认为是值得的。

让我通过构建一个替代枚举来说明这一点。由于枚举的所有值都存储在字面量字段中，而 IL 无法直接访问这些字段，因此编译器会在编译时将对这些字段的引用替换为各自的值。你可以使用一个非常简单的枚举作为模型，如下所示：

```
.class public enum sealed MagicNumber
{
   .field private specialname int32 value__
   .field public static literal valuetype
      MagicNumber MagicOne = int32(123)
   .field public static literal valuetype
      MagicNumber MagicTwo = int32(456)
   .field public static literal valuetype
      MagicNumber MagicThree = int32(789)
}
```

假设你的代码使用了某个第三方程序集中声明的枚举的符号常量。你编译代码，符号常量被替换为它们的值。暂且忘记你必须在编译时拥有那个第三方程序集。但每当枚举发生变化时，你都需要重新编译代码，而由于枚举是在你的管辖范围之外定义的，你无法控制它。在另一种情况下，当你在自己的某个模块中声明一个枚举时，一旦它被更改，你必须重新编译所有引用此枚举的模块。

为了论证，我们再假设你不喜欢这种情况，于是决定设计自己的枚举，如下所示：

```
.class public value sealed MagicNumber
{
   .field public int32 _value_  // Specialname value__ 保留给枚举使用
   .field public static valuetype MagicNumber MagicOne at D_00
   .field public static valuetype MagicNumber MagicTwo at D_04
   .field public static valuetype MagicNumber MagicThree at D_08
}
.data D_00 = int32(123)
.data D_04 = int32(456)
.data D_08 = int32(789)
```

这个解决方案看起来不错，除了在平台独立性方面。你解决了重新编译的问题，终于可以通过字段访问指令，用它们的符号（名称）来引用符号常量。然而，这种方法带来了一个问题：表示符号常量的字段可以被写入。

让我们再尝试使用类构造函数；请参考 Apress 网站上的示例 `MyEnums.il`。

```il
.class public value sealed MagicNumber
{
    .field private int32 _value_ // Specialname value__ is
                                 // reserved for enums
    .field public static initonly valuetype MagicNumber MagicOne
    .field public static initonly valuetype MagicNumber MagicTwo
    .field public static initonly valuetype MagicNumber MagicThree
    .method public static specialname void .cctor()
    {
        ldsflda valuetype MagicNumber MagicNumber::MagicOne
        ldc.i4 123
        stfld int32 MagicNumber::_value_

        ldsflda valuetype MagicNumber MagicNumber::MagicTwo
        ldc.i4 456
        stfld int32 MagicNumber::_value_

        ldsflda valuetype MagicNumber MagicNumber::MagicThree
        ldc.i4 789
        stfld int32 MagicNumber::_value_

        ret
    }
    .method public int32 ToBase()
    {
        ldarg.0 // Instance pointer
        ldfld int32 MagicNumber::_value_
        ret
    }
}
```

这似乎解决了所有剩余的问题。静态字段上的 `initonly` 标志保护它们不被类构造函数之外的地方覆盖。将符号常量的数值嵌入 IL 流中则解决了平台依赖问题。你没有映射字段，因此可以自由使用任何类型作为枚举的基础类型。当然，将 `_value_` 字段声明为私有，可以防止它被赋值为任意值，而公共方法 `ToBase()` 则允许任何需要的人查询 `_value_` 的值。

唉，这个解决方案有一个隐藏的问题：`initonly` 标志并不能完全防止任意覆盖字段。在构造函数之外，对 `initonly` 字段执行 `ldflda`（`ldsflda`）和 `stfld`（`stsfld`）操作是不可验证的。它们不可验证，但并非不可能，这意味着如果验证过程被禁用，那么 `initonly` 字段可以在任何方法中被覆盖。

看来我尝试设计一个“良好”的枚举等价物的努力失败了。如果你在这方面有什么新想法，请告诉我。

# 元数据有效性规则总结

与字段相关的元数据表有 `Field`、`FieldLayout`、`FieldRVA`、`FieldMarshal`、`Constant` 和 `MemberRef`。这些表的记录包含以下条目：

*   `Field` 表包含 `Flags`、`Name` 和 `Signature` 条目。
*   `FieldLayout` 表包含 `OffSet` 和 `Field` 条目。
*   `FieldRVA` 表包含 `RVA` 和 `Field` 条目。
*   `FieldMarshal` 表包含 `Parent` 和 `NativeType`（本机签名）条目。
*   `Constant` 表包含 `Type`、`Parent` 和 `Value` 条目。
*   `MemberRef` 表包含 `Class`、`Name` 和 `Signature` 条目。

## Field 表有效性规则

*   `Flags` 条目只能设置 `CorHdr.h` 中枚举 `CorFieldAttrEnum` 定义的位（有效性掩码 `0xB7F7`）。
*   [运行时] 可访问性标志（掩码 `0x0007`）必须是以下之一：`privatescope`、`private`、`famandassem`、`assembly`、`family`、`famorassem` 或 `public`。
*   `literal` 和 `initonly` 标志互斥。
*   如果设置了 `literal` 标志，则也必须设置 `static` 标志。
*   如果设置了 `rtspecialname` 标志，则也必须设置 `specialname` 标志。
*   [运行时] 如果设置了标志 `0x1000`（`fdHasFieldMarshal`），则 `FieldMarshal` 表必须包含一个引用此 `Field` 记录的记录，反之亦然。
*   [运行时] 如果设置了标志 `0x8000`（`fdHasDefault`），则 `Constant` 表必须包含一个引用此 `Field` 记录的记录，反之亦然。
*   [运行时] 如果设置了标志 `0x0100`（`fdHasFieldRVA`），则 `FieldRVA` 表必须包含一个引用此 `Field` 记录的记录，反之亦然。
*   [运行时] 由 `TypeDef <Module>` 拥有的全局字段必须设置 `static` 标志。
*   [运行时] `Name` 条目必须持有对 `#Strings` 流的有效引用，索引一个非空且 UTF-8 编码长度不超过 1023 字节的字符串。
*   [运行时] `Signature` 条目必须持有对 `#Blob` 流的有效引用，索引一个有效的字段签名。第 8 章讨论了字段签名的有效性规则。
*   不允许存在重复的记录——即归因于同一个 `TypeDef` 且具有相同 `Name` 和 `Signature` 值的记录，除非可访问性标志为 `privatescope`。
*   归因于枚举的字段必须遵守第 7 章中描述的附加规则。

## FieldLayout 表有效性规则

*   `Field` 条目必须持有对 `Field` 表的有效引用。
*   `Field` 条目中引用的字段不得设置 `static` 标志。
*   [运行时] 如果引用的字段是对象引用类型，并且属于具有显式布局的 `TypeDef`，则 `OffSet` 条目必须持有 `sizeof(void*)` 的倍数值。
*   [运行时] 如果引用的字段是对象引用类型，并且属于具有显式布局的 `TypeDef`，则该字段不得与任何其他字段重叠。

## FieldRVA 表有效性规则

*   [运行时] `RVA` 条目必须持有一个有效的非零相对虚拟地址。
*   `Field` 条目必须持有对 `Field` 表的有效索引。
*   不存在引用同一字段的重复记录。

## FieldMarshal 表有效性规则

*   `Parent` 条目必须持有对 `Field` 或 `Param` 表的有效引用。
*   不存在包含相同 `Parent` 值的重复记录。
*   `NativeType` 条目必须持有对 `#Blob` 流的有效引用，索引一个有效的封送签名。第 7 章描述了构成封送签名的本机类型。

## Constant 表有效性规则

*   `Type` 条目必须持有一个有效的 `ELEMENT_TYPE_*` 代码，为以下之一：`bool`、`char`、1 到 8 字节的有符号或无符号整数、`string` 或 `object`。
*   `Value` 条目必须持有 `#Blob` 流中的有效偏移量。
*   `Parent` 条目必须持有对 `Field`、`Property` 或 `Param` 表的有效引用。
*   不存在包含相同 `Parent` 值的重复记录。

## MemberRef 表有效性规则