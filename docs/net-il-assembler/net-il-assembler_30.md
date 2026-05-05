# 第 16 章

与事件类似，属性的可访问性由其访问器方法（例如，公共 getter 和受保护的 setter）的可访问性定义。属性本身无法从 IL 引用，因此不需要可访问性标志。

与事件标志类似，`specialname` 和 `rtspecialname` 标志被运行时用于在编辑并继续场景中标记已删除的属性。被删除的属性名称将更改为 `_Deleted*`。当为此属性发出 `Constant` 记录时，元数据发出 API 会设置标志 `0x1000`，表示该属性的默认值。

### PropertyMap 表

`PropertyMap` 表对于属性的作用与 `EventMap` 表对于事件的作用相同：它提供 `TypeDef` 表和 `Property` 表之间的映射。一条 `PropertyMap` 记录包含两个条目：

* `Parent`（`TypeDef` 表中的 RID）：声明属性的类型。
* `PropertyList`（`Property` 表中的 RID）：由 `Parent` 条目引用的类型所声明的属性的起始位置。

在未优化模型（#- 流）中，使用中间查找元数据表 `PropertyPtr` 来重新映射属性，使得它们看起来像是按父类型排序的。

### 属性声明

ILAsm 中属性声明的语法为

```
.property<flags> <ret_type> <name>(<param_type>[,<param _type>*] )
      [ <const_decl> ]  { <method_semantics_decl >* }
```

其中

```
<method_semantics_decl> ::= <semantics> <method_ref>
<semantics> ::= .set | .get | .other
<const_decl> ::=  = <const_type> [ ( <value> ) ]
```

`<ret_type>` 和 `<param_type>` 非终结符序列定义了属性的签名。`<semantics>` 定义了关联方法的类型：`.set` 用于设置器，`.get` 用于获取器，`.other` 用于为此属性定义的任何其他方法。可选的 `<const_decl>` 是属性默认值的声明，类似于字段或方法参数的默认值。属性的父级是声明该属性的类的作用域，与其他类成员（字段、方法和事件）的情况相同。

现在，作为练习，让我们声明一个简单的属性：

```
.class public A
{
   // theTally 是属性 Tally 的后备字段
   .field private uint32 theTally = int32(0xFFFFFFFF)
   // 构造函数：将 theTally 设置为 0xFFFFFFFF（尚未使用）
   .method public void .ctor()
   {
      ldarg.0
      dup
      call instance void .base:: .ctor()
      ldc.i4 0xFFFFFFFF
      stfld uint32 A::theTally
      ret
   }
   // 设置器：如果 Val 不是 0xFFFFFFFF，则将 Tally 设置为 Val
   .method public void set_Tally(uint32 Val)
   {
      ldarg.1
      ldc.i4 0xFFFFFFFF
      beq.s Return
      ldarg.0
      ldarg.1
      stfld uint32 A::theTally   // 设置后备字段
   Return:
      ret
   }
   // 获取器：返回 Tally 的值
   .method public uint32 get_Tally()
   {
      ldarg.0
      ldfld uint32 A::theTally   // 获取后备字段
      ret
   }
   //  其他方法：将 Tally 的值重置为 0xFFFFFFFF
   .method public void reset_Tally()
   {
      ldarg.0
      ldc.i4 0xFFFFFFFF
      stfld uint32 A::theTally
      ret
   }
   .property uint32 Tally(uint32)
     = int32(0xFFFFFFFF)
   {
      .set instance void A::set_Tally(uint32)
      .get instance uint32 A::get_Tally()
      .other instance void A::reset_Tally()
   }
}// A 类结束
```

### 元数据有效性规则摘要

与事件和属性相关的元数据表有：`Event`、`EventMap`、`Property`、`PropertyMap`、`Method`、`MethodSemantics`、`TypeDef`、`TypeRef` 和 `Constant`。前面的章节已经讨论了 `Method`、`TypeDef`、`TypeRef` 和 `Constant` 表的有效性规则。其余表的记录包含以下条目：

* `Event` 表：`EventFlags`、`Name` 和 `EventType`
* `EventMap` 表：`Parent` 和 `EventList`
* `Property` 表：`PropFlags`、`Name` 和 `Type`
* `PropertyMap` 表：`Parent` 和 `PropertyList`
* `MethodSemantics` 表：`Semantic`、`Method` 和 `Association`

#### Event 表有效性规则

* `EventFlags` 条目必须包含 `0`，必须设置 `specialname` 标志（`0x0200`），或者同时设置 `specialname` 和 `rtspecialname` 标志（`0x0600`）。
* `Name` 条目必须在 #Strings 流中包含一个有效的偏移量，索引一个 UTF-8 编码长度不超过 1023 字节的字符串。
* 如果设置了 `specialname` 和 `rtspecialname` 标志，则事件名称必须为 `_Deleted*`。
* 不允许存在重复记录（即同一类中具有相同名称的记录），除非事件名称为 `_Deleted*`。
* `EventType` 条目必须包含对 `TypeDef` 或 `TypeRef` 表的有效引用。

#### EventMap 表有效性规则

* `Parent` 条目必须持有对 `TypeDef` 表的有效引用。
* `EventList` 条目必须持有对 `Event` 表的有效引用。

#### Property 表有效性规则

* `PropFlags` 条目必须包含 `0`，或者是二进制标志 `specialname`（`0x0200`）、`rtspecialname`（`0x0400`）和 `0x1000` 的组合。
* 如果设置了 `rtspecialname` 标志，则也必须设置 `specialname` 标志。
* 如果设置了 `0x1000` 标志，则 `Constant` 表必须包含一条有效记录，该记录的 `Parent` 条目持有对此 `Property` 记录的引用，反之亦然。
* `Name` 条目必须在 #Strings 流中包含一个有效的偏移量，索引一个 UTF-8 编码长度不超过 1023 字节的字符串。
* 如果设置了 `specialname` 和 `rtspecialname` 标志，则属性名称必须为 `_Deleted*`。
* 不允许存在重复记录（即同一类中具有相同名称和签名的记录），除非属性名称为 `_Deleted*`。
* `Type` 条目必须在 #Blob 流中包含一个有效的偏移量，索引一个有效的属性签名。第 7 章 讨论了属性签名的有效性规则。

#### PropertyMap 表有效性规则

* `Parent` 条目必须持有对 `TypeDef` 表的有效引用。
* `PropertyList` 条目必须持有对 `Property` 表的有效引用。

#### MethodSemantics 表有效性规则

* `Semantic` 条目必须包含以下值之一：`msSetter`（`0x0001`）、`msGetter`（`0x0002`）、`msOther`（`0x0004`）、`msAddOn`（`0x0008`）、`msRemoveOn`（`0x0010`）和 `msFire`（`0x0020`）。
* `Method` 条目必须包含对 `Method` 表的有效索引。
* `Association` 条目必须包含对 `Event` 或 `Property` 表的有效引用。
* 如果 `Semantic` 条目包含 `msSetter` 或 `msGetter`，则 `Association` 条目必须引用 `Property` 表。
* 如果 `Semantic` 条目包含 `msAddOn`、`msRemoveOn` 或 `msFire`，则 `Association` 条目必须引用 `Event` 表。
* 不允许存在具有相同 `Method` 和 `Association` 条目的重复记录。
* 不允许存在具有相同 `Association` 和 `Semantic` 条目的重复记录，除非 `Semantic` 条目包含 `msOther`。
* 对于 `Association` 条目中引用的每个 `Event` 记录，该表只能包含一条 `Semantic` 条目等于 `msAddOn` 的 `MethodSemantics` 记录。
* 对于 `Association` 条目中引用的每个 `Event` 记录，该表只能包含一条 `Semantic` 条目等于 `msRemoveOn` 的 `MethodSemantics` 记录。
* 对于 `Association` 条目中引用的每个 `Event` 记录，该表最多只能包含一条 `Semantic` 条目等于 `msFire` 的 `MethodSemantics` 记录。

![image](img/frontdot.jpg)

## 自定义属性
```


## 每一个称得上强大的系统都需要可扩展性。描述可扩展系统的语言及其编译器同样需要可扩展性；否则，它们所描述的就不是系统的当下，而是其光辉的过去。

一个系统及其相关语言可以通过三种方式进行扩展。第一种方式是修改系统本身，改变其内部结构，并相应调整语言。这种方法只适用于系统用户极少的情况，因为每个新版本的系统（以及语言）基本上都与前一版本不同。这种方法是复杂系统生命周期早期阶段的典型特征。

第二种方式是保持系统和语言不变，构建一个并行的系统（以及并行的语言及其编译器），以提供额外的功能。这种方法的一个典型例子是，在现有的 C 运行时和 C/C++ 编译器基础上，引入了远程过程调用（RPC）标准和接口描述语言（IDL）。

第三种方式是在系统（及语言）中内置某种形式化的可扩展机制，然后在需要时使用这些机制。这种方法允许系统开发者在不改变系统基本特性的前提下，悄悄加入新特性和子系统。唯一的挑战是设计出既高效又通用的可扩展手段——高效是因为我们需要生产力，通用是因为我们不知道明天或一年后需要什么。这两个要求是矛盾的，通常通用性会胜出。如果以牺牲通用性为代价换取高效性，那么迟早设计者会无计可施，不得不转向第二种方式。

微软 .NET 平台（包括公共语言运行时、.NET Framework 和编译器）内置了一种可扩展机制。该机制使用称为 *自定义特性* 的元数据实体。

## 自定义特性的概念

*自定义特性* 是一种元数据项，专门设计为元数据扩展的通用工具。当然，自定义特性不会改变元数据架构（该架构是硬编码的，并且是公共语言运行时中神圣不可侵犯的一部分）。自定义特性也不扮演类似于泛型的角色——泛型是基于某些“模板”创建新类型。相反，自定义特性提供了一种为元数据项指定额外信息的方法，这些信息不由元数据项本身表示。

自定义特性携带的信息主要面向各种工具，如编译器、链接器和调试器。运行时只识别自定义特性的一小部分。

自定义特性也是编译器的救星。如果编译器和语言的设计者惊讶地发现，描述某个问题领域所需的功能比最初内置于语言或其编译器中的更多，他们可以通过引入新的自定义特性轻松扩展语言的描述能力。当然，语言及其编译器必须首先识别自定义特性的概念，但这几乎不成问题——所有托管语言及其编译器都做到了这一点。

我听到过一些诽谤性的言论，大意是：某种工具所使用的自定义特性数量，与该工具设计者在事后获得的智慧程度成正比。但这当然不是真的。

开个玩笑，自定义特性是非常有用的工具。考虑下面这个简单例子。如果我们希望托管代码能与传统的 COM 应用程序互操作，就需要遵循传统的 COM 规则。其中一条规则是：每个导出的接口都必须分配一个全局唯一标识符（GUID）。运行时会动态生成 GUID，但我们需要的可能不是 *任意* 的 GUID，而是分配给某个类的特定 GUID。该怎么办？在 `TypeDef` 记录中增加一个字段来存储指向 `#GUID` 流的偏移量？这无疑不会有助于减小元数据表的大小，尤其是考虑到所有 `TypeDef` 中只有一小部分可能被用于 COM 互操作。为了解决这个问题，我们可以引入一个携带 GUID 的自定义特性——实际上，我们已经有了 `System.Runtime.InteropServices.GuidAttribute`——并将此特性分配给参与 COM 互操作的任何 `TypeDef`。

自定义特性的问题在于，它们在资源方面非常昂贵。它们会使元数据膨胀。由于它们表示元数据的附加项，IL 代码无法直接访问它们。因此，必须通过反射方法来解析自定义特性，这种方法就像通过摩尔斯电码写信来进行愉快的聊天——如果你有无尽的时间，那倒是有趣。

关于自定义特性，有坏消息也有好消息。坏消息是，随着新工具和新特性的引入，自定义特性以惊人的速度不断繁殖。有时发明自定义特性并非出于需要，而是因为“我能做到”或者有人会想：“我为什么要费劲走那条路？” 它太好用了，难怪……咳咳！然而，好消息是，大多数自定义特性是特定于某些工具的，只有一小部分实际在运行时使用。

## CustomAttribute 元数据表

`CustomAttribute` 表包含可在运行时实例化自定义特性的数据。该表中的一条记录包含三个条目：

* `Parent`（类型为 `HasCustomAttribute` 的编码标记）：该条目引用关联了该特性的元数据项。
* `Type`（类型为 `CustomAttributeType` 的编码标记）：该条目定义自定义特性本身的类型。
* `Value`（`#Blob` 流中的偏移量）：该条目是自定义特性参数的二进制表示。

`CustomAttribute` 表必须按 `Parent` 字段排序。

鉴于自定义特性作为其他元数据项的信息附加物的性质，它们可以附加到任何具有特定令牌类型的元数据项上。唯一的例外是，自定义特性不能附加到另一个自定义特性上。第 5 章描述了 23 种令牌类型。令牌类型 `mdtCustomAttribute`（`0x0C000000`）属于自定义特性本身。剩下 22 个表提供了自定义特性的潜在所有者：`Module`、`TypeRef`、`TypeDef`、`Field`、`Method`、`Param`、`InterfaceImpl`、`MemberRef`、`DeclSecurity`、`StandAloneSig`、`Event`、`Property`、`ModuleRef`、`TypeSpec`、`Assembly`、`AssemblyRef`、`File`、`ExportedType`、`ManifestResource`、`GenericParam`、`GenericParamConstraint` 和 `MethodSpec`。没有元数据表引用 `CustomAttribute` 表。请注意，自定义特性可以分配给特定类型（`TypeRef`、`TypeDef`），但不能分配给类型的实例。


自定义属性的 `Type` 条目是一个类型为 `CustomAttributeType` 的编码标记，因此理论上可以是以下之一：`TypeRef`、`TypeDef`、`Method`、`MemberRef` 或 `String`。（参见第 5 章。）实际上，在公共语言运行时的现有版本中，由于要求自定义属性的类型必须是实例构造函数而不能是其他，因此选择仅限于 `Method` 或 `MemberRef`。其实例构造函数表示自定义属性类型的类必须派生自抽象类 `[mscorlib]System.Attribute`。

自定义属性的 `Value` 条目是一个二进制大对象（blob），其内容取决于自定义属性的性质。如果允许使用用户定义的字符串作为自定义属性类型，则 `Value` 将包含 Unicode 文本。但由于自定义属性类型仅限于实例构造函数，`Value` blob 包含构造函数的编码参数以及（可能）编码的名称/值对，用于设置自定义属性类的字段和属性。如果构造函数没有参数（因为仅仅存在自定义属性就被认为提供了足够的信息），则 `Value` 条目可以为 0。

## 自定义属性值编码

自定义属性的 `Value` blob 可能包含两类数据：实例构造函数的编码参数值，以及指定自定义属性类字段和属性初始化值的附加编码名称/值对。

`Value` blob 的编码基于 `CorHdr.h` 文件中 `CorSerializationType` 枚举的序列化类型代码。基本类型、字符串和向量的序列化代码与相应的 `ELEMENT_TYPE_*` 代码相同，即 `ELEMENT_TYPE_BOOLEAN` 等，如第 8 章所述。额外的序列化代码包括 `TYPE` (`0x50`)、`TAGGED_OBJECT` (`0x51`)、`FIELD` (`0x53`)、`PROPERTY` (`0x54`) 和 `ENUM` (`0x55`)。所有常量名称都带有前缀 `SERIALIZATION_TYPE_`，由于我天生懒惰，在此省略该前缀。

编码后的 blob 以序言（prolog）开头，该序言始终是 2 字节值 `0x0001`。这实际上是自定义属性 blob 编码方案的版本，自推出以来从未更改，因此所有现有运行时版本的序言都相同。序言之后是构造函数参数的值。这些值的大小和字节布局从构造函数的签名中推断得出。例如，作为 `int32` 类型参数提供的值 `0x1234` 被简单编码为小端序的 4 字节整数，即以下字节序列：

```
0x34 0x12 0x00 0x00
```

如果参数是向量，则其编码以 4 字节的元素计数开始，后跟元素值。例如，由三个 `unsigned int16` 值 `0x1122`、`0x3344` 和 `0x5566` 组成的向量编码如下：

```
0x03 0x00 0x00 0x00 0x22 0x11 0x44 0x33 0x66 0x55
```

如果参数是字符串，其编码以压缩后的字符串长度开始，后跟 UTF-8 编码的字符串本身，没有终止的 0 字节。长度压缩公式已在表 5-1 中讨论。例如，字符串 `Common Language Runtime` 编码为以下字节序列，前导字节 (`0x17`) 表示字符串长度（23 字节）：

```
0x17 0x43 0x6F 0x6D 0x6D 0x6F 0x6E 0x20 0x4C 0x61 0x6E 0x67 0x75 0x61 0x67 0x65 0x20 0x52 0x75 0x6E 0x74 0x69 0x6D 0x65
```

如果参数是对装箱后的基本值类型（`bool`、`char`、整数类型之一或浮点类型之一）的对象引用，则编码由 `SERIALIZATION_TYPE_TAGGED_OBJECT` (`0x51`) 组成，后跟 1 字节的基本类型编码，再后跟基本值类型的值。该编码不支持对装箱后的非基本值类型的对象引用。

最后，如果参数的类型是 `System.Type`，其编码类似于字符串的编码，其中该类型的完全限定名称扮演字符串常量的角色。在自定义特性 blob 编码中应用的完全限定类型名称格式规则是 Reflection 的规则，这与 ILAsm 约定不同。在 Reflection 和 ILAsm 中，完整类名的构成几乎相同，除了表示类嵌套的分隔符。ILAsm 表示法使用正斜杠，如下所示：

```
MyNamespace.MyEnclosingClass/MyNestedClass
```

而 Reflection 标准使用加号，如下所示：

```
MyNamespace.MyEnclosingClass+MyNestedClass
```

然而，我们在解析范围（resolution scope）的指定方式上发现了更大的差异。在 ILAsm 中，解析范围表示为外部程序集的别名（参见第 6 章），放在完整类名之前的方括号中。在 Reflection 表示法中，解析范围放在完整类名之后，用逗号分隔。此外，外部程序集别名的概念是 ILAsm 特有的，Reflection 并不识别它。因此，如果必须指定版本、公钥标记或区域性，则需要将其作为解析范围规范的一部分显式指定。下面是一个 ILAsm 示例：

```
.assembly extern OtherAssembly as OtherAsm2
{
   .ver1:2:3:4
   .publickeytoken= (01 02 03 04 05 06 07 08)
   .locale"fr-CA"
}
...
[OtherAsm2]MyNamespace.MyEnclosingClass/MyNestedClass
```

相比之下，这里是一个 Reflection 示例：

```
MyNamespace.MyEnclosingClass+MyNestedClass, OtherAssembly,
   Version=1.2.3.4, PublicKeyToken=0102030405060708, Culture=fr-CA
```

根据 Reflection 约定，如果所引用的类定义在当前程序集或 `Mscorlib.dll` 中，则可以省略解析范围规范。而在 ILAsm 中，如你所知，只有当类定义在当前模块中时才会省略解析范围。

表示 prolog 和构造函数参数的字节序列之后，是 2 字节的名称/值对计数。名称/值对指定了哪个特定的字段或属性必须被初始化为某个值。

名称/值对的编码以目标的序列化代码开始：`FIELD` 或 `PROPERTY`。下一个字节是目标类型的序列化代码，仅限于基元类型、枚举、`STRING` 和 `TYPE`。目标类型之后是目标的名称，其编码方式与字符串参数相同：压缩长度，后跟 UTF-8 编码的字符串本身，不带 0 终止符。紧随目标名称之后的是目标初始化值，其编码方式与参数类似。例如，将一个名为 `Inherited`（长度为 `0x09`）、类型为 `bool`（`0x02`）的字段（`0x53`）初始化为 `true`（`0x01`）的名称/值对，编码为以下字节序列：

```
0x53 0x02 0x09 0x49 0x6E 0x68 0x65 0x72 0x69 0x74 0x65 0x64 0x01
```

在名称/值对中对枚举有一种特殊的编码方式。如果字段或属性的类型是枚举，则目标类型编码以 `SERIALIZATION_TYPE_ENUM`（`0x55`）开头，而不是你可能期望的 `ELEMENT_TYPE_VALUETYPE`。`SERIALIZATION_TYPE_ENUM` 字节之后是枚举完整名称（采用 Reflection 表示法）的压缩长度，以及不带零终止符的名称本身。

自定义特性值的文本描述

ILAsm 编译器的 2.0 版本引入了自定义特性值 blob 的文本描述。这使得读取和写入自定义特性值变得更加容易。

序列化基元类型的定义类似于字段和属性的初始化值的定义（参见第 9 章）。例如，上一节中 `int32` 参数的值 `0x1234` 表示为 `int32(0x1234)`。布尔参数的值表示为 `bool(true)` 或 `bool(false)`。


字符串的定义以关键字 `string` 开头，后跟括号中用单引号括起来的字符串值。例如，上一节中的字符串 `Common Language Runtime` 可表示为 `string('Common Language Runtime')`。要表示空引用字符串，则使用结构 `string(nullref)`。

序列化类型（`[mscorlib]System.Type` 的实例）的定义以关键字 `type` 开头，后跟 ILAsm 表示法中的类型名称，或者关键字 `class` 以及 Reflection 表示法中用单引号括起来的类名称：

```
type([OtherAsm2]MyNamespace.MyEnclosingClass/MyNestedClass)
```

或

```
type(class'MyNamespace.MyEnclosingClass+MyNestedClass, OtherAssembly,
Version=1.2.3.4,PublicKeyToken=0102030405060708, Culture=fr-CA')
```

要表示空引用类型，则使用结构 `type(nullref)`。

基元值类型的装箱值的定义以关键字 `object` 开头，后跟括号中基元类型的定义，例如 `object(int32(0x1234))`。

数组的定义包含方括号中的元素个数和括号中以空格分隔的值序列，例如 `int323` 或 `string4`。

表示字段或属性初始化的名称/值对的定义分别以关键字 `field` 或 `property` 开头，后跟字段（属性）的类型及其名称，再后跟等号和前面所述的序列化初始化值的定义。例如：

```
field int32[] xxx = int323
property string yyy = string('Hello World!')
property enum MyEnum yyy = int32(2)
```

构成自定义属性值 blob 的所有序列化初始化值定义均以空格分隔的序列书写，并包含在花括号内。

**自定义属性声明**

ILAsm 中声明自定义属性的语法为

```
.custom<attribute_type> [ = ( <hexbytes> ) ]
```

或者，考虑到公共语言运行时现有版本中对 `<attribute_type>` 的限制（唯一合法的 `<attribute_type>` 是实例构造函数），也可写作

```
.custom instance void<class_ref>:: .ctor(<arg_list>)
   [ = ( <hexbytes> ) ]
```

其中 `<class_ref>` 是完全限定的类引用，`<arg_list>` 是实例构造函数的参数列表，`<hexbytes>` 是表示自定义属性 blob 中字节的两位十六进制数字序列。

ILAsm v2.0+ 中使用文本值描述声明自定义属性的语法为

```
.custom<attribute_type> [ = { <serialized values> } ]
```

或

```
.custom instance void<class_ref>:: .ctor(<arg_list>)
   [ = { <serialized values> } ]
```

要体会自定义属性值的文本表示与字节数组表示之间的区别，请考虑如下假设的自定义属性定义：

```
.custom instance void[System]System.SomeAttribute:: .ctor(bool, object)
  = {  bool(true)
       object(int32(1234))
       field type XXX = type([mscorlib]System.MulticastDelegate)
       field int32[] YYY = int323
       field string[] ZZZ = string3
       property enum MyEnum PPP = int32(2) }
```

与之相对的是：

```
.custom instance void[System]System.SomeAttribute:: .ctor(bool, object)
 = ( 01 00 01 08 D2 04 00 00 04 00 53 50 03 58 58 58
     65 53 79 73 74 65 6D 2E 4D 75 6C 74 69 63 61 73
     74 44 65 6C 65 67 61 74 65 2C 20 6D 73 63 6F 72
     6C 69 62 2C 20 56 65 72 73 69 6F 6E 3D 32 2E 30
     2E 30 2E 30 2C 20 43 75 6C 74 75 72 65 3D 6E 65
     75 74 72 61 6C 2C 20 50 75 62 6C 69 63 6B 65 79
     74 6F 6B 65 6E 3D 62 37 37 61 35 63 35 36 31 39
     33 34 65 30 38 39 53 1D 08 03 59 59 59 03 00 00
     00 01 00 00 00 02 00 00 00 03 00 00 00 53 1D 0E
     03 5A 5A 5A 03 00 00 00 03 61 62 63 03 64 65 66
     03 67 68 65 54 55 06 4D 79 45 6E 75 6D 03 50 50
     50 02 00 00 00 )
```

自定义属性的所有者，即附加了该属性的元数据项，由自定义属性声明的位置决定。乍一看，关于元数据项声明的规则很简单：如果项声明具有作用域（例如程序集、类或方法），则该项的自定义属性声明在此作用域内；否则——即项声明没有作用域（如文件、模块或字段）——该项的自定义属性声明在项声明之后**立即**进行。例如，请看以下 Mscorlib.dll 反汇编的摘录：

```
.assembly mscorlib
{
   // 程序集的自定义属性
   .custom instance void System.CLSCompliantAttribute:: .ctor(bool)
      = ( 01 00 01 00 00 )
   .custom instance void
      System.Resources.NeutralResourcesLanguageAttribute:: .ctor(string)
      = ( 01 00 05 65 6E 2D 55 53 00 00 )   // …en-US..
   ...
}
...
.module CommonLanguageRuntimeLibrary
// 模块的自定义属性
.custom instance void
   System.Security.UnverifiableCodeAttribute:: .ctor()
   = ( 01 00 00 00 )
...
.class interface public abstract auto ansi IEnumerable
{
   // 类的自定义属性
   .custom instance void
      System.Runtime.InteropServices.GuidAttribute:: .ctor(string)
      = ( 01 00 24 34 39 36 42 30 41 42 45 2D 43 44 45  45
          2D 31 31 64 33 2D 38 38 45 38 2D 30 30 39 30  32
          37 35 34 43 34 33 41 00 00 )
   .method public hidebysig newslot virtual abstract
      instance class System.Collections.IEnumerator
      GetEnumerator()
   {
      // 方法的自定义属性
      .custom instance void
         System.Runtime.InteropServices.DispIdAttribute:: .ctor(int32)
         = ( 01 00 FC FF FF FF 00 00 )
      ...
   } // End of method IEnumerable::GetEnumerator
   ...
} // End of class IEnumerable
...
```

这与 C# 等语言中声明自定义属性的方式形成鲜明对比，在 C# 中，属于某个项的自定义属性**位于**项声明之**前**。例如，以下摘录展示了前面代码中接口 `IEnumerable` 的 C# 声明：

```
[Guid("496B0ABE-CDEE-11d3-88E8-00902754C43A")]
public interface IEnumerable
{
   [DispId(-4)]
   IEnumerator GetEnumerator();
}
```

ILAsm 中自定义属性所属关系由属性声明位置决定的规则，若不加注意可能会带来困扰。请记住，当在另一个项的作用域内遇到无作用域项的声明时，自定义属性的所属关系会立即切换到这个新声明的项。因此，属于有作用域项的自定义属性不能随意声明在该项作用域内的任何地方。以下代码片段说明了这一点：

```
.class public MyClass
{
   .custom instance void MyClassAttribute:: .ctor()=(01 00 00 00)
   .field int32 MyField
   .custom instance void MyFieldAttribute:: .ctor()=(01 00 00 00)
   .method public int32 MyMethod([opt] int32 J)
   {
      .custom instance void MyMethodAttribute:: .ctor()=(01 00 00 00)
      .param[1] = int32(123456)
      .custom instance void MyParamAttribute:: .ctor()=(01 00 00 00)
      ...
   }
}
```

为了避免对自定义属性所属关系的混淆，最好在项的作用域打开后、该作用域内声明任何其他项之前，就声明该项的自定义属性。

上述讨论涵盖了将自定义属性分配给显式声明的项的规则。显然，这些规则无法应用于那些仅通过其在 ILAsm 指令和指示中的出现而隐式声明的元数据项。毕竟，诸如 `TypeRef`、`TypeSpec` 和 `MemberRef` 这样的元数据项也希望拥有它们应得的那份自定义属性。


# 为解决此问题，ILAsm 提供了自定义特性声明的另一种（完整）形式，显式指定自定义特性的所有者，例如

```
.custom( <owner_spec> ) instance void<class_ref>:: .ctor(<arg_list>)
        [ = ( <hexbytes> ) ]

其中

<owner_spec> ::= <class_ref> | <type_spec>
                 | method<method_ref> | field<field_ref>
```

例如，

```
.custom([mscorlib]System.String)
        instance void MyTypeRefAttribute:: .ctor()=(01 00 00  00)
.custom([mscorlib]System.String[])
        instance void MyTypeSpecAttribute:: .ctor()=(01 00 0 0 00)
.custom(method instance void[OtherAssem]Foo::Bar(int32, int32))
        instance void MyMemberRefAttribute1:: .ctor()=(01 00  00 00)
.custom(field int32[ .module OtherMod]Foo::Baz)
        instance void MyMemberRefAttribute2:: .ctor()=(01 00  00 00)
```

完整形式的自定义特性声明可以出现在 ILAsm 源代码中的任何位置，因为自定义特性的所有者是显式指定的，无需从自定义特性声明的定位来推断。IL 反汇编器会将完整形式的自定义特性声明放在源代码转储的末尾、数据转储之前。

请注意，IL 汇编器的 2.0 或更高版本还支持在完整形式的自定义特性声明中使用自然语言描述自定义特性值。

原则上，还有两类元数据项可以拥有自己的自定义特性：`InterfaceImpl` 和 `StandAloneSig`。现有的 ILAsm 版本没有提供语言手段来定义属于这些项的自定义特性，这一缺失将在 ILAsm 及其编译器的未来版本中得到修正。当然，到目前为止，还没有编译器或其他工具为这些项生成过自定义特性，但谁知道呢。工具发展迅速，自定义特性的扩散更为迅猛，所以迟早会有人设法将自定义特性分配给接口实现或独立签名。

### 自定义特性的分类

让我们集中讨论公共语言运行时或处理托管 PE 文件的工具所识别的自定义特性，看看哪些自定义特性是用于运行时和工具的各种子系统的。

然而，在继续之前，我必须提到一个独立于任何分类、真正独一无二的自定义特性。它就是 `System.AttributeUsageAttribute` 特性，该特性只能（也应当）由自定义特性类型所拥有。别搞错了——自定义特性不能拥有自定义特性，但正如你已经发现的，自定义特性的 `Type` 条目始终是对某个类的实例构造函数的引用。这个类应该拥有 `System.AttributeUsageAttribute` 特性，该特性标识了哪些种类的元数据项可以拥有以此类为类型的自定义特性、这些自定义特性是否可被派生类或重写方法继承，以及具体元数据项是否可以拥有多个此类型的自定义特性。由于所有与自定义特性相关的操作都是通过反射执行的，`AttributeUsageAttribute` 可以被视为唯一专门为反射本身设计的自定义特性。`AttributeUsageAttribute` 类型的实例构造函数有一个 `int32` 参数，表示各类元数据项作为以此特性类为类型的自定义特性的潜在所有者的二进制标志。这些标志在枚举 `System.AttributeTargets` 中定义。

以下是该枚举在 `Mscorlib.dll` 反汇编中的内容，可以省去你查找的时间：

```
.class public auto ansi serializable sealed AttributeTargets
       extends System.Enum
{
   //  以下自定义特性是给编译器用的
   //  它指示该枚举的值是二进制标志
   //  因此可以按位进行 OR 运算
   .custom instance void System.FlagsAttribute::.ctor()
           = ( 01 00 00 00 )
   .field public specialname rtspecialname int32 value__
   .field public static literal valuetype System.AttributeTargets
          Assembly = int32(0x00000001)
   .field public static literal valuetype System.AttributeTargets
          Module = int32(0x00000002)
   .field public static literal valuetype System.AttributeTargets
          Class = int32(0x00000004)
   .field public static literal valuetype System.AttributeTargets
          Struct = int32(0x00000008) // 值类型
   .field public static literal valuetype System.AttributeTargets
          Enum = int32(0x00000010)
   .field public static literal valuetype System.AttributeTargets
          Constructor = int32(0x00000020)
   .field public static literal valuetype System.AttributeTargets
          Method = int32(0x00000040)
   .field public static literal valuetype System.AttributeTargets
          Property = int32(0x00000080)
   .field public static literal valuetype System.AttributeTargets
          Field = int32(0x00000100)
   .field public static literal valuetype System.AttributeTargets
          Event = int32(0x00000200)
   .field public static literal valuetype System.AttributeTargets
          Interface = int32(0x00000400)
   .field public static literal valuetype System.AttributeTargets
          Parameter = int32(0x00000800)
   .field public static literal valuetype System.AttributeTargets
          Delegate = int32(0x00001000)
   .field public static literal valuetype System.AttributeTargets
          ReturnValue = int32(0x00002000)
   .field public static literal valuetype System.AttributeTargets
          GenericParameter = int32(0x00004000)
   .field public static literal valuetype System.AttributeTargets
          All = int32(0x00007FFF)
} // 类 AttributeTargets 结束
```

如你所见，反射列出的潜在自定义特性所有者比元数据的 22 张表略少一些。或许我们现在还不需要担心接口实现和独立签名的自定义特性。

`AttributeUsageAttribute` 的另外两个特性——布尔属性 `Inherited` 和 `AllowMultiple`——必须通过名称/值对来定义。其默认值分别为：潜在自定义特性所有者为 `All`，`Inherited` 为 `true`，`AllowMultiple` 为 `false`。

当你（注意我说的是“当”，而不是“如果”）决定发明自己的自定义特性时，你会发现这些信息很有用。现在，回到我们的分类方案。

### 执行引擎和 JIT 编译器

公共语言运行时的执行引擎和 JIT 编译器识别三个自定义特性：

以下是翻译后的文本，严格遵循给定的注意事项（保留格式、不翻译代码、翻译链接文本等）。


*   `System.Diagnostics.DebuggableAttribute`：此特性可属于程序集或模块，用于为 JIT 编译器设置特殊调试模式。它包含两个实例构造器。第一个继承自 1.0 和 1.1 版本，接受两个布尔参数：第一个参数使 JIT 编译器跟踪所生成代码的额外信息（IL 指令偏移量到生成本机代码偏移量的映射），第二个参数禁用 JIT 编译器优化。第二个实例构造器特定于 2.0 及更高版本，接受一个整数参数，该参数是以下标志的“或”组合：“默认行为”（`0x1`）、“忽略 PDB 中定义的序列点”（`0x2`）、“启用编辑并继续模式”（`0x4`）和“禁用 JIT 优化”（`0x100`）。第 19 章详细讨论了这些标志及其效果。当指定 `/DEBUG` 命令行选项时，ILAsm 编译器会自动发出此自定义特性。ILDASM 会输出此特性，但会将其注释掉。

    其他与调试相关的自定义特性（`DebuggerStepThroughAttribute`、`DebuggerHiddenAttribute`、`DebuggerBrowsableAttribute`、`DebuggerTypeProxyAttribute`、`DebuggerDisplayAttribute` 和 `DebuggerVisualizerAttribute`）是调试器专用的，不影响 JIT 编译器或执行引擎的操作。

*   `System.Security.UnverifiableCodeAttribute`：此特性可属于模块，指示该模块包含不可验证的代码。因此，由于结果已知，无需执行 IL 代码验证过程。实例构造器没有参数。拥有此特性的模块只能在完全信任模式下执行。

*   `System.ThreadStaticAttribute`：此特性可属于字段，指示该静态字段不在线程之间共享。相反，公共语言运行时会为每个线程创建该静态字段的单独副本。其效果大致相当于将静态字段映射到 TLS 数据，但这种效果是在运行时层面而非操作系统层面实现的。运行时提供的 TLS 速度稍慢，但不会引入平台依赖性。

#### 互操作子系统

我在第 18 章中讨论了托管代码与非托管代码之间的互操作，这里仅列出与此区域相关的自定义特性。本组中的所有自定义特性类型都属于命名空间 `System.Runtime.InteropServices`。以下列表仅通过类名引用它们：

*   `ClassInterfaceAttribute`：此特性可属于程序集或 `TypeDef`（类），指定是否为所特性类型生成 COM 类接口。此特性类型包含两个实例构造器，每个都接受一个参数。第一个构造器接受枚举 `ClassInterfaceType` 的值；第二个接受一个 `int16` 参数。可接受的参数值为 `0`（不自动生成接口）、`1`（自动生成 `IDispatch` 接口）或 `2`（自动生成双接口）。

*   `ComAliasNameAttribute`：此特性可属于参数（包括返回值）、字段或属性，指示所特性项的 COM 别名。实例构造器接受一个 `string` 参数。

*   `ComConversionLossAttribute`：此特性可属于任何项，指示在从类型库导入程序集时丢失了关于类或接口的信息。实例构造器没有参数。

*   `ComRegisterFunctionAttribute`：此特性可属于方法，指示当程序集注册供 COM 使用时必须调用该方法。这允许在注册过程中执行用户定义的代码。实例构造器没有参数。

*   `ComUnregisterFunctionAttribute`：此特性可属于方法，指示当程序集从 COM 注销时必须调用该方法。实例构造器没有参数。

*   `ComSourceInterfacesAttribute`：此特性可属于 `TypeDef`，标识一组接口，这些接口作为 COM 事件源公开给所特性类型。此特性类型包含五个实例构造器；最常用的一个接受单个 `string` 参数，其值应包含以零分隔的所有接口类型列表（使用反射表示法）。（参见本章前面的“自定义特性值编码”。）

*   `ComVisibleAttribute`：此特性可属于程序集、`TypeDef`、方法、字段或属性，指示所特性项对传统 COM 是否可见。实例构造器接受一个布尔参数：如果该项可见，则值为 `true`。

*   `DispIdAttribute`：此特性可属于方法、字段、属性或事件，指定所特性项的 COM `DispId`。实例构造器接受一个 `int32` 参数，即 `DispId` 的值。

*   `GuidAttribute`：此特性可属于程序集或 `TypeDef`，指定显式 GUID，用于运行时自动生成的 GUID 因某种原因不够“guid”（即不够好）的情况。实例构造器接受一个 `string` 参数，该参数应包含不带花括号的标准字面量表示形式的 GUID 值。

*   `IDispatchImplAttribute`：此特性可属于程序集或 `TypeDef`，指示 `IDispatch` 接口实现的种类。实例构造器接受一个类型为 `IDispatchImplType`（枚举）的参数，表示系统定义的实现（`0`）、内部实现（`1`）或兼容实现（`2`）。如果未指定此特性，`IDispatch` 接口实现默认为系统定义。

*   `ImportedFromTypeLibAttribute`：此特性可属于程序集，指示程序集内定义的类型最初是在 COM 类型库中定义的。此特性由 `TlbImp.exe` 实用工具自动设置。实例构造器接受一个 `string` 参数，该参数应包含导入的类型库的文件名。

*   `InterfaceTypeAttribute`：此特性可属于 `TypeDef`（接口），指示此接口作为 COM 特定接口类型公开。实例构造器接受一个 `int16` 参数。



#### 安全性

值 `0` 表示双接口，值 `1` 表示 `IUnknown`，值 `2` 表示 `IDispatch`。

- `ProgIdAttribute`：此属性可由 `TypeDef`（类）拥有，用于显式指定所修饰类的 COM `ProgId`。通常，`ProgId` 字符串会自动生成为完整的类名（命名空间加类名），但 `ProgId` 的长度限制为 39 字节再加一个空终止符。.NET 中的命名空间和类名往往相当冗长，因此 39 字节很可能连命名空间都装不下。其实例构造函数有一个 `string` 参数，该参数应包含 `ProgId` 字符串。
- `TypeLibFuncAttribute`：此属性可由方法拥有，用于指定最初从类型库导入的 COM 函数标志（COM 函数标志在 COM 文献和 Microsoft Developer Network [MSDN] 中有说明）。该属性由 `TlbImp.exe` 工具自动生成。其实例构造函数有一个 `int16` 参数，即标志的值。
- `TypeLibTypeAttribute`：此属性可由 `TypeDef` 拥有，与 `TypeLibFuncAttribute` 类似，区别在于它指定的是 COM 类型标志而非 COM 函数标志。
- `TypeLibVarAttribute`：此属性可由字段拥有，与 `TypeLibFuncAttribute` 和 `TypeLibTypeAttribute` 类似，区别在于其标志是 COM 变量标志。

#### 安全性

与安全相关的自定义属性是特殊的属性，它们会被转换为 `DeclSecurity` 元数据记录（将在下一章讨论）。通常，除了下一段要讨论的那一个之外，其他安全自定义属性都不会通过编译阶段——编译器会使用它们来创建 `DeclSecurity` 元数据，而不会将原始的自定义属性包含在模块的元数据中。然而，在一种情况下，安全自定义属性确实能“存活”过编译阶段并被发出到 PE 文件中。这种情况发生在：当程序集拥有的安全属性在程序集模块中被指定，然后通过程序集链接工具进一步链接到程序集时。此时，程序集拥有的安全属性会被程序集链接器转换为 `DeclSecurity` 元数据记录，但它们仍然保留在程序集模块中，尽管它们不再起任何作用。

其中一个安全自定义属性属于命名空间 `System.Security`：`SuppressUnmanagedCodeSecurityAttribute`。该属性可由方法或 `TypeDef` 拥有，用于指示必须禁止对通过 `P/Invoke` 机制调用的非托管代码进行安全检查。只有受信任的代码才能调用具有此属性的方法。其实例构造函数没有参数。此自定义属性与其他安全属性的不同之处在于，它不会被转换为 `DeclSecurity` 元数据，因此一旦发出就保持原样。

其余的安全自定义属性属于命名空间 `System.Security.Permissions`。所有安全自定义属性的拥有者仅限于程序集、`TypeDef`（类或值类型）或方法。这些属性的实例构造函数都有一个 `int16` 参数，即操作类型代码。第 17 章 讨论了安全操作类型及其各自的代码，以及各种权限类型。

以下列表简要描述了安全自定义属性；你可以在第 17 章中找到更多详细信息：

- `SecurityAttribute`：所有其他安全属性的抽象基类。
- `CodeAccessSecurityAttribute`：代码访问安全属性的抽象基类。从此类派生的其他属性用于保护对资源或可安全操作（securable operations）的访问。
- `EnvironmentPermissionAttribute`：此属性设置要应用于代码的环境权限的安全操作。
- `FileDialogPermissionAttribute`：此属性设置文件打开/保存对话框权限的安全操作。
- `FileIOPermissionAttribute`：此属性设置文件输入/输出权限（读取、写入、追加等）的安全操作。
- `IsolatedStorageFilePermissionAttribute`：此属性设置与独立存储文件相关的权限（每个用户可用的存储空间、独立存储包含类型）的安全操作。
- `KeyContainerPermissionAttribute`：此属性设置与强名称密钥对容器相关的权限的安全操作。
- `PermissionSetAttribute`：此属性设置的不是单个权限的安全操作，而是整个权限集的安全操作，该权限集在字符串、XML 文件或命名权限集中指定。
- `PrincipalPermissionAttribute`：此属性设置主体安全权限（针对活动主体的安全检查）的安全操作。
- `PublisherIdentityPermissionAttribute`：此属性设置与软件发布者标识相关的安全权限的安全操作。
- `ReflectionPermissionAttribute`：此属性设置反射权限的安全操作。
- `RegistryPermissionAttribute`：此属性设置注册表访问权限（读取、写入、创建项）的安全操作。
- `SecurityPermissionAttribute`：此属性设置安全权限的安全操作。
- `SiteIdentityPermissionAttribute`：此属性设置站点标识权限的安全操作。
- `StrongNameIdentityPermissionAttribute`：此属性设置程序集强名称操作权限的安全操作。
- `UIPermissionAttribute`：此属性设置用户界面权限（窗口标志、剪贴板操作标志）的安全操作。
- `UrlIdentityPermissionAttribute`：此属性设置 URL 权限的安全操作。
- `ZoneIdentityPermissionAttribute`：此属性设置安全区域（我的电脑、内网、Internet、受信任、不受信任）的安全操作。

关于 .NET 安全性的所有复杂细节，在一本优秀的书籍 *NET Framework Security*（Pearson, 2002）中有详细描述，作者是 Brian A. LaMacchia、Sebastian Lange、Matthew Lyons、Rudi Martin 和 Kevin T. Price。这些人 *创建* 了 .NET 安全性。

#### 远程处理子系统

公共语言运行时的远程处理子系统能够识别以下自定义属性，这些属性可由 `TypeDef` 拥有：


`System.Runtime.Remoting.Contexts.ContextAttribute`：此自定义特性类用于设置远程处理上下文，是所有上下文特性类的基类。它提供了接口 `IContextAttribute` 和 `IContextProperty` 的默认实现。实例构造函数有一个 `string` 参数，即特性名称。

`System.Runtime.Remoting.Activation.UrlAttribute`：此特性在调用站点使用，用于指定激活将发生的位置的 URL。实例构造函数有一个 `string` 参数，包含目标 URL。

`System.Runtime.Remoting.Contexts.SynchronizationAttribute`：此自定义特性指定所修饰类的同步要求和可重入能力。它定义了类在同步上下文（具有 `Synchronization` 属性的上下文）中的行为。如果上下文中存在此属性的实例，则会为该上下文（以及共享同一实例的所有上下文）强制实施一个同步域。这意味着在任何时刻，最多只有一个线程可以在共享此属性实例的所有上下文中执行。表 16-1 描述了同步要求标志。此特性类型有四个实例构造函数，如表 16-2 所述。

表 16-1. SynchronizationAttribute 的同步要求标志

| 值 | 含义 |
| --- | --- |
| 1 | 类不应在具有同步的上下文中实例化。 |
| 2 | 上下文是否具有同步对类无关紧要。 |
| 4 | 类应在具有同步的上下文中实例化。 |
| 8 | 类应在具有 `Synchronization` 属性新实例的上下文中实例化。 |

表 16-2. SynchronizationAttribute 的实例构造函数

| 构造函数 | 说明 |
| --- | --- |
| 无参数构造函数 | 将同步要求默认为 1，可重入标志默认为 `false` |
| 一个 `int32` 参数的构造函数 | 设置同步要求，可重入标志使用默认值 |
| 一个布尔参数的构造函数 | 设置可重入标志，同步要求使用默认值 |
| `int32` 和布尔参数的构造函数 | 同时设置两个值 |

此处提供的信息相当简短，但围绕远程处理实现相关话题的冗长讨论远远超出了本书的范围。这时候我们得记住：谦虚是美德。我宁愿推荐您阅读 Ingo Rammer 的佳作 *Advanced .NET Remoting*（第二版，Apress，2005 年）。

#### Visual Studio 调试器

以下两个自定义特性被 Microsoft Visual Studio 调试器识别。.NET Framework 调试器（`Cordbg.exe`）不识别它们。这两个自定义特性都属于 `System.Diagnostics` 命名空间。

- `DebuggerHiddenAttribute`：此特性可应用于方法或属性，指示调试器不要停在所修饰的方法中，并且不允许在该方法中设置断点。实例构造函数没有参数。
- `DebuggerStepThroughAttribute`：此特性与 `DebuggerHiddenAttribute` 类似，不同之处在于它*允许*在该方法中设置断点。调试器不会停在所修饰的方法中（除非在其中设置了断点）。

#### 程序集链接器

本节列出的五个自定义特性是供程序集链接器工具（`Al.exe`）使用的。该工具接受一组非主体模块，分析它们，并构造一个额外的主体模块，从而创建一个多模块程序集。此程序集的主体模块不携带任何功能，而是充当程序集的“官方发言人”。我将要讨论的这些自定义特性指定了程序集链接器要从多个模块创建的多模块程序集的特性。

这些特性最引人入胜之处在于它们的所有权。试想：当声明这些特性时，程序集尚不存在；如果已经存在了，我们一开始就不需要这些特性。因此，这些特性是在组成未来程序集的一个或多个模块中声明的。模块中的什么元素可以作为这些特性的所有者呢？解决方案很简单：.NET Framework 类库定义了 `System.Runtime.CompilerServices.AssemblyAttributesGoHere` 类（这个类的命名奖要颁给 Visual Studio 团队的 Ronald Laeremans），并且特定于程序集的特性被分配给该类的 `TypeRef`。拥有这些程序集特定特性是此类存在的唯一原因。

以下列表中的所有程序集特定特性都属于 `System.Reflection` 命名空间：

- `AssemblyCultureAttribute`：此特性指定程序集的语言区域。实例构造函数有一个 `string` 参数，包含语言区域标识字符串。
- `AssemblyVersionAttribute`：此特性指定程序集的版本。实例构造函数有一个 `string` 参数，包含版本的文本表示形式：主版本、次版本、生成号和修订号，以点分隔的十进制值。除主版本外的部分均可省略。如果指定了主版本和次版本，生成号和/或修订号可以省略或指定为星号（*），这将导致在程序集链接器运行时自动计算这些值。生成号的计算方法是：自 2000 年 1 月 1 日以来的当前天数。修订号的计算方法是：自午夜（本地时间）以来已过去的秒数模 2。
- `AssemblyKeyFileAttribute`：此特性指定包含用于生成强名称签名的密钥对的文件名。实例构造函数有一个 `string` 参数。
- `AssemblyKeyNameAttribute`：此特性指定包含用于生成强名称签名的密钥对的密钥容器名称。实例构造函数有一个 `string` 参数。
- `AssemblyDelaySignAttribute`：此特性指定程序集是在生成时立即签名还是延迟签名——换句话说，已完全准备好稍后由强名称签名实用工具（`Sn.exe`）进行签名。实例构造函数有一个布尔参数 `true` 表示程序集延迟签名。

## 公共语言规范 (CLS) 合规性

以下两个自定义特性是供编译器和类似工具使用的。这两个自定义特性都属于 `System` 命名空间。

*   `CLSComplianceAttribute`：此特性可由任何项拥有，用于指明被标注项（声称的）是否符合 CLS 规范。CLS 是 .NET 类型系统和 IL 代码构造的子集，所有符合 CLS 的语言都能理解它。如果某个编译器不能识别某样东西（别问它为什么不能——那可不礼貌），这样“东西”就不在 CLS 范围内。例如，`int32` 符合 CLS，而 `uint32` 不符合，因为 Visual Basic 不识别这一类型。全局字段和方法不符合 CLS，因为 C# 不识别它们。诸如此类，不胜枚举。我很好奇，如果有人写了一个不识别 `System.Object` 的编译器，CLS 会变成什么样——不过我扯远了。将这一特性分配给程序集并不会使该程序集符合或不符合 CLS；它只是你对此事意见的表达。实例构造函数有一个布尔参数；值为 `true` 表示符合 CLS 规范。
*   `ObsoleteAttribute`：此特性可由 `TypeDef`、方法、字段、属性或事件拥有，用于指明该项不应再被使用。该特性包含两个特征：一个 `string` 消息，在使用过时项时产生；一个布尔标志，指示是否应将该项的使用视为错误。此特性类型有三个实例构造函数，如表 16-3 所述。

表 16-3. `ObsoleteAttribute` 的实例构造函数

| 构造函数 | 说明 |
| --- | --- |
| 无参构造函数 | 不产生消息，也不视为错误 |
| 带 `string` 参数的构造函数 | 产生消息，但不视为错误 |
| 带 `string` 和布尔参数的构造函数 | 产生消息，并带错误标志 |

## 伪自定义属性

如前所述，自定义属性对编译器来说是救命稻草。一旦一门语言拥有了表达自定义属性的语法，它就可以自由地使用该语法来描述其主要语法无法表达的各种元数据异类。公共语言运行时与托管编译器的并行演进（运行时偶尔会超前一点）催生了所谓的“伪自定义属性”概念。这些属性被编译器像其他自定义属性一样感知和处理，但它们从未被实际发出。元数据发出 API 不会发出这些属性，而是直接设置元数据的特定值。

以下是 13 个伪自定义属性：

*   `System.Runtime.InteropServices.ComImportAttribute`：此属性设置类型定义的 `import` 标志。实例构造函数无参数。
*   `System.Runtime.InteropServices.DllImportAttribute`：此属性设置方法标志 `pinvokeimpl`、实现标志 `preservesig` 以及从中导入方法的非托管库的名称。实例构造函数有一个 `string` 参数，即非托管库的名称。入口点名称和封送标志通过 `EntryPoint`、`CharSet`、`SetLastError`、`ExactSpelling` 和 `CallingConvention` 属性的名称/值对来指定。
*   `System.SerializableAttribute`：此属性设置类型定义的 `serializable` 标志。实例构造函数无参数。
*   `System.NonSerializedAttribute`：此属性设置字段的 `notserialized` 标志。实例构造函数无参数。
*   `System.Runtime.InteropServices.InAttribute`：此属性设置参数标志 `in`。实例构造函数无参数。
*   `System.Runtime.InteropServices.OutAttribute`：此属性设置参数标志 `out`。实例构造函数无参数。
*   `System.Runtime.InteropServices.OptionalAttribute`：此属性设置参数标志 `opt`。实例构造函数无参数。
*   `System.Runtime.CompilerServices.MethodImplAttribute`：此属性设置方法实现标志。实例构造函数有一个 `int16` 参数，即实现标志。
*   `System.Runtime.InteropServices.MarshalAsAttribute`：此属性用于字段和方法参数的托管/非托管封送。实例构造函数有一个 `int16` 参数，即本机类型。
*   `System.Runtime.InteropServices.PreserveSigAttribute`：此属性设置 `preservesig` 方法实现标志。实例构造函数无参数。
*   `System.Runtime.InteropServices.StructLayoutAttribute`：此属性设置类型定义的布局标志（`auto`、`sequential` 或 `explicit`）、字符串封送标志（`ansi`、`unicode` 或 `autochar`）以及 `.pack` 和 `.size` 特征。实例构造函数有一个 `int16` 参数，即布局标志。`.pack` 和 `.size` 特征以及字符串封送标志分别通过 `Pack`、`Size` 和 `CharSet` 属性的名称/值对来指定。
*   `System.Runtime.InteropServices.FieldOffsetAttribute`：此属性设置显式或顺序类布局中的字段偏移量（序号）。实例构造函数有一个 `int32` 参数，即偏移量或序号值。
*   `System.Security.DynamicSecurityMethodAttribute`：此属性设置方法标志 `reqsecobj`。实例构造函数无参数。

ILAsm 语法足以描述此处列出的所有参数和特征，并且不使用伪自定义属性。

![图片](img/sq.jpg) **警告** 事实上，我应当提醒你不要使用伪自定义属性来代替 ILAsm 关键字和构造。使用伪自定义属性而不是关键字并非明智之举，部分原因是关键字比自定义属性声明更短。此外，你不应忘记，ILAsm 编译器并不需要自定义属性，它以一种哲学上的超然态度对待它们——换句话说，它原样发出它们，不做任何分析。因此，如果你通过伪自定义属性指定了重要标志，编译器将看不到这些标志，从而可能得出错误的结论。

### 元数据有效性规则摘要

`CustomAttribute` 表的记录包含三个条目：`Parent`、`Type` 和 `Value`。自定义属性的元数据有效性规则相当简单：

```markdown
