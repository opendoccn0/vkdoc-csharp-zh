# 第 10 章

![image](img/frontdot.jpg)

## 方法

方法是支撑整个托管编程概念的三脚架的第三条也是最后一条腿，前两条是类型和字段。在执行层面，类型、字段和方法是核心角色，其余元数据仅提供关于这三者的附加信息。

方法项可以出现在三种上下文中：方法定义、方法引用（例如，调用方法时）和方法实现（当一个方法提供另一个方法的实现时）。

### 方法元数据

与字段相关的元数据类似，方法相关的元数据包括定义特定的和引用特定的元数据。此外，方法相关的元数据还包括方法实现（本章后面会讨论）、方法语义、方法互操作性和安全性元数据。（第 15 章描述了方法语义，第 18 章讨论了方法互操作性，第 17 章包含方法安全性。）图 10-1 展示了与方法定义和引用实现相关的元数据表及其相互依赖关系。为了避免图示杂乱，我没有包括其他三个方法相关方面的元数据表：方法语义、方法互操作性和安全性元数据。`MethodSpec` 表是在 CLR 2.0 版本中引入的，用于定义泛型方法实例化。该表将在第 12 章中讨论。

![9781430267614_Fig10-01.jpg](img/9781430267614_Fig10-01.jpg)

图 10-1. 与方法定义和引用相关的元数据表

### 方法表记录条目

方法定义的核心表是 `Method` 表，其关联的令牌类型为 `mdtMethodDef` (`0x06000000`)。`Method` 表中的一条记录包含六个条目：

*   `RVA`（4 字节无符号整数）：方法体在模块中的 `RVA`。方法体由头部、IL 代码和托管异常处理描述符组成。`RVA` 必须指向 PE 文件的只读节。

*   `ImplFlags`（2 字节无符号整数）：实现二进制标志，指示方法实现的具体细节。

*   `Flags`（2 字节无符号整数）：二进制标志，指示方法的可访问性及其他特征。

*   `Name`（`#Strings` 流中的偏移量）：方法的名称（不包括方法所属类的名称）。该条目必须索引一个长度非零且不超过 1023 字节（UTF-8 编码）的字符串。

*   `Signature`（`#Blob` 流中的偏移量）：方法签名。该条目必须索引一个大小非零的 blob，并且必须符合第 8 章中描述的方法定义签名规则。

*   `ParamList`（`Param` 表中的 RID）：属于该方法的参数列表起始位置的记录索引。参数列表的结束由下一个方法的参数列表起始位置或 `Param` 表的结束位置界定（与属于 `TypeDef` 的方法列表和字段列表的模式相同）。

与字段定义的情况类似，`Method` 记录不携带关于方法父类的任何信息。相反，`Method` 表被 `TypeDef` 记录的 `MethodList` 条目引用，索引属于每个特定 `TypeDef` 的 `Method` 记录的起始位置。

`RVA` 条目必须为 0，或者必须持有一个有效的相对虚拟地址，指向映像文件的只读节。如果 `RVA` 值指向读写节，加载器将拒绝该方法，除非应用程序从本地驱动器运行且禁用了所有安全检查。如果 `RVA` 条目为 0，则表示该方法在其他地方实现（从 COM 库导入、从非托管 DLL 平台调用，或者仅由拥有该方法的类的后代实现）。所有这些情况均由方法标志和实现标志的特殊组合来描述。

方法定义的 `ILAsm` 语法为

```
<method_def> ::=
.method<flags> <call_conv> <ret_type> <name>(<arg_list>) < impl> {
   <method_body> }
```

其中 `<call_conv>`、`<ret_type>` 和 `<arg_list>` 分别是方法调用约定、返回类型和定义方法签名的参数列表。

例如，

```
. method public instance void set_X(int32value) cil managed
{
  ldarg.0
  ldarg.1
  stfldint32 .this::x
  ret
}
```

### 方法标志

非终结符号 `<flags>` 标识方法二进制标志，这些标志在 `CorHdr.h` 的枚举 `CorMethodAttr` 中定义，并在以下列表中描述：

*   可访问性标志（掩码 `0x0007`），与字段的可访问性标志类似：

    *   `privatescope`（`0x0000`）：默认可访问性。私有范围方法无需满足“所有者、名称和签名”三要素唯一的要求，因此必须始终通过 `MethodDef` 令牌引用，绝不能通过 `MemberRef` 令牌引用。`privatescope` 方法在当前模块内的任何位置均可访问（可调用）。

    *   `private`（`0x0001`）：该方法可被其所属类以及嵌套在该类中的类访问。

    *   `famandassem`（`0x0002`）：该方法可被属于所有者族（即所有者本身及其所有派生类型）且在当前程序集中定义的类型访问。

    *   `assembly`（`0x0003`）：该方法可被当前程序集中定义的类型访问。

    *   `family`（`0x0004`）：该方法可被所有者的族访问。

    *   `famorassem`（`0x0005`）：该方法可被所有者的族以及当前程序集中定义的所有类型访问。

    *   `public`（`0x0006`）：该方法可被任何类型访问。

*   约定标志（掩码 `0x00F0`）：

    *   `static`（`0x0010`）：方法是静态的，由该类型的所有实例共享。

    *   `final`（`0x0020`）：方法不能被重写。此标志必须与 `virtual` 标志配对使用，否则无意义且会被忽略。

    *   `virtual`（`0x0040`）：方法是虚拟的。此标志不能与 `static` 标志配对。

    *   `hidebysig`（`0x0080`）：该方法隐藏父类中所有具有匹配签名和名称的方法（而不仅仅是匹配名称）。公共语言运行时忽略此标志，仅供编译器使用。IL 汇编器识别此标志但不使用它。

*   虚方法表（v-table）控制标志（掩码 `0x0300`）：

    *   `newslot`（`0x0100`）：为此虚方法在类的 v-table 中创建新槽位，使其不会覆盖该类从基类继承的同名同签名虚方法。此标志只能与 `virtual` 标志配合使用。

    *   `strict`（`0x0200`）：仅当重写类可访问此虚方法时，才能对其进行重写。此标志只能与 `virtual` 标志配合使用。

*   实现标志（掩码 `0x2C08`）：

    *   `abstract`（`0x0400`）：方法是抽象的，未提供实现。该方法必须由拥有抽象方法的类的非抽象派生类重写。任何拥有抽象方法的类都必须设置其自身的 `abstract` 标志。抽象方法记录的 `RVA` 项必须为 0。

    *   `specialname`（`0x0800`）：该方法在某种程度上是特殊的，如其名称所述。

    *   `pinvokeimpl( <pinvoke_spec> )`（`0x2000`）：该方法具有非托管实现，并通过平台调用机制 `P/Invoke` 调用，详见第 18 章。括号中的 `<pinvoke_spec>` 定义了实现映射，即 `ImplMap` 元数据表中的一条记录，该记录指定导出该方法的非托管 DLL 以及该方法的非托管调用约定。如果提供了 `<pinvoke_spec>` 中的 DLL 名称，则该方法的 `RVA` 必须为 0，因为该方法在外部实现。如果未指定 DLL 名称或未提供 `<pinvoke_spec>` 本身（即括号为空），则所定义的方法是本地 `P/Invoke`，实现在当前 PE 文件内嵌的非托管本机代码中；此时其 `RVA` 不能为 0，且必须指向当前 PE 文件中本机方法体的位置。

    *   `unmanagedexp`（`0x0008`）：将托管方法公开为非托管导出项。公共语言运行时当前未使用此标志。

*   保留标志（不能显式设置；掩码 `0xD000`）：

    *   `rtspecialname`（`0x1000`）：该方法具有为运行时内部使用保留的特殊名称。有四个保留的方法名称：实例构造函数的 `.ctor`，类构造函数的 `.cctor`，v-table 占位符的 `_VtblGap*`，以及标记为删除但未从元数据中实际移除的方法的 `_Deleted*`。IL 汇编器忽略关键字 `rtspecialname`，IL 反汇编器显示该关键字仅供信息参考。此标志必须伴随 `specialname` 标志。

    *   [无 ILAsm 关键字]（`0x4000`）：该方法要么有关联的 `DeclSecurity` 元数据记录（包含有关方法访问的安全性详细信息），要么有关联的自定义特性 `System.Security.SuppressUnmanagedCodeSecurityAttribute`。


`reqsecobj`（`0x8000`）：此方法调用了另一个包含安全代码的方法，因此需要额外的栈槽来存放安全对象。此标志正式属于 `Reserved` 掩码，因此不能显式设置。设置此标志需要发出伪自定义特性 `System.Security.DynamicSecurityMethodAttribute`。当 IL 汇编器遇到关键字 `reqsecobj` 时，它会精确地执行以下操作：发出该伪自定义特性，从而设置这个“保留”标志。既然任何人都可以通过发出伪自定义特性来设置此标志，我怀疑当初为什么要把这个标志放在 `Reserved` 掩码之下。这个标志完全可以保留为可赋值的。

我在前文中多处使用了“实现”一词；或许有必要稍作澄清，以免混淆。首先请注意，本章后面会讨论“一个方法为另一个方法提供实现”意义上的方法实现。方法的实现特定标志与该主题无关；它们指示的是当前方法的实现特性。其次，`Method` 记录包含两个二进制标志项：`Flags` 和 `ImplFlags`（实现标志）。碰巧 `Flags` 的一部分（掩码 `0x2C08`）也与实现相关。这就有很多实现的含义了。到目前为止，我一直在讨论 `Flags` 中与实现相关的部分。关于 `ImplFlags` 的信息，请参阅本章后面的“方法实现标志”。

### 方法名称

ILAsm 中的方法名称可以是简单名称，也可以是（2.0 版或更高版本中的）点分隔名称，或者是两个关键字 `.ctor` 或 `.cctor` 之一。如您所知，`.ctor` 是实例构造函数的保留名称，而 `.cctor` 是类构造函数或类型初始值设定项的保留名称。在 ILAsm 中，`.ctor` 和 `.cctor` 是关键字，因此不应像其他不规则简单名称那样用单引号引起来。

方法名称的一般要求很简单：名称必须包含 1 到 1,023 字节的 UTF-8 编码和一个空终止符，并且除非确有意图，否则不应匹配四个保留方法名称之一（`.ctor`、`.cctor`、`_VtblGap*`、`_Deleted*`）。如果为方法赋予这些保留名称之一，公共语言运行时将根据该名称处理该方法。

### 方法实现标志

方法定义形式中的非终结符 `<impl>` 表示方法的实现标志（`Method` 记录的 `ImplFlags` 项）。实现标志在 `CorHdr.h` 的枚举 `CorMethodImpl` 中定义，如下列表所述：

#### 代码类型（掩码 `0x0003`）

- `cil`（`0x0000`）：默认值。该方法以通用中间语言（CIL，亦称 IL 或 MSIL）实现。是的，我明白对于熟悉 Visual C++ 编译器内部细节的人来说，CIL 这个缩写听起来不太对，因为在该领域中它传统上指“C 中间语言”。如果你不喜欢 `cil`，可以使用 `il` 关键字。或者两者都不用——它毕竟是个默认标志。

- `native`（`0x0001`）：该方法以特定于平台的本机代码实现。

- `optil`（`0x0002`）：该方法以优化后的 IL 实现。公共语言运行时的现有版本不支持优化后的 IL，因此不应设置此标志。

- `runtime`（`0x0003`）：该方法实现由运行时自身自动生成。只有基类库（`Mscorlib.dll`）中的某些方法带有此标志。如果设置了此标志，该方法的 `RVA` 必须为 `0`。

#### 代码管理（掩码 `0x0004`）

- `managed`（`0x0000`）：默认值。代码是托管代码。在运行时的现有版本中，此标志不能与 `native` 标志同时使用。

- `unmanaged`（`0x0004`）：代码是非托管代码。此标志必须与 `native` 标志同时使用。

#### 实现与互操作（掩码 `0x10D8`）

- `forwardref`（`0x0010`）：方法已定义，但未提供该方法的 IL 代码。此标志主要用于“编辑并继续”场景以及由 Visual C++ 编译器生成的托管对象文件中。对于托管 PE 文件中的任何方法，都不应设置此标志。

- `preservesig`（`0x0080`）：在与经典 COM 代码进行互操作时，方法签名不能被改变。这在第 18 章中讨论。正如我在第 1 章中提到的，在 4.0 及更高版本中，对于 P/Invoke 方法的声明也应设置此标志。

- `internalcall`（`0x1000`）：保留供内部使用。此标志表示该方法是运行时内部的方法，必须以特殊方式调用。如果设置了此标志，该方法的 `RVA` 必须为 `0`。

- `synchronized`（`0x0020`）：指示 JIT 编译器自动插入代码，在进入方法时获取锁，在退出方法时释放锁。当调用实例的 `synchronized` 方法时，锁获取在实例引用（`this` 参数）上。对于静态方法，锁获取在与该方法的类相关联的 `System.Type` 对象上。属于值类型的方法不能设置此标志。

- `noinlining`（`0x0008`）：运行时不允许内联该方法——即，不允许用显式插入该方法的 IL 代码来替换方法调用。

请看下面的示例：

```
.method public static int32 Diff(int32, int32) cil managed
{
   ...
}
.method public void .ctor( ) runtime internalcall {}
```

### 方法参数

方法参数存放在 `Param` 元数据表中，该表的记录包含三个条目：

- `Flags`（2 字节无符号整数）：描述参数的二进制标志。

- `Sequence`（2 字节无符号整数）：参数的序号，`0` 对应方法返回值。

- `Name`（`#Strings` 流中的偏移量）：参数的名称，可以是零长度（因为参数名称仅用于反射，不参与任何按名称解析）。对于方法返回值，该名称必须为零长度。

参数标志在 `CorHdr.h` 的枚举 `CorParamAttr` 中定义，说明如下：

- 输入/输出标志（掩码 `0x0013`）：
  - `in`（`0x0001`）：输入参数。
  - `out`（`0x0002`）：输出参数。
  - `opt`（`0x0010`）：可选参数。

- 保留标志（不能显式设置；掩码 `0xF000`）：
  - [无 ILAsm 关键字]（`0x1000`）：该参数关联有一个 `Constant` 记录。当发出相应的 `Constant` 记录时，元数据发出 API 会设置此标志。
  - `marshal(<native_type>)`（`0x2000`）：该参数关联有一个 `FieldMarshal` 记录，该记录指定了当非托管代码使用该参数时（与第 18 章描述的非托管代码互操作）应如何进行封送处理。

为了描述参数定义的 ILAsm 语法，让我先回顾一下方法定义的形式：

```
<method_def> ::=
.method <flags> <call_conv> <ret_type> <name> ( <arg_list> ) <impl> {
   <method_body> }
```

其中

```
<ret_type> ::=  <type> [ marshal ( <native_type> ) ];
<arg_list> ::= [ <arg> [ , <arg>* ] ];
<arg> ::= [ [ <in_out_flag> ]* ] <type> [ marshal ( <native_type> ) ]
          [ <p_name> ];
<in_out_flag> ::= in | out | opt
```

显然，`<p_name>` 是参数的名称，如果提供，必须是一个简单的名称。

下面是一个参数定义的示例：

```
.method public static int32 marshal(int) Diff(
    [in] int32 marshal(int) First,
    [in] int32 marshal(int) Second)
{
   ...
}
```

该语法涵盖了 `Param` 记录的所有条目（`Flags`、`Sequence`、`Name`），并且在需要时也涵盖了关联的 `FieldMarshal` 记录（`Parent`、`NativeType`）。

要为参数设置默认值（属于 `Constant` 表中的记录），你需要在方法作用域内添加参数说明：

```
<param_const_def> ::= .param [ <sequence> ] = <const_type> [  ( <value> ) ]
```

`<sequence>` 是参数的序号。该序号不应为 `0`，因为序号 `0` 对应返回值，而“默认返回值”没有意义。`<const_type>` 和 `<value>` 与第 9 章中描述的字段默认值定义相同。例如：


```
.method public static int32 marshal(int) Diff(
[ in] int32 marshal(int) First,
[ opt] int32 marshal(int) Second)
{
   .param [2] = int32 (0)
   ...
}
```

根据公共语言运行时的元数据模型，并不需要为方法的每个返回值或参数都发出一个 `Param` 记录。实际上，只有当你想指定名称、标志、封送处理信息或默认值时才有必要这样做。IL 汇编器会无条件地为所有参数发出 `Param` 记录，并且只有当指定了封送处理信息时才会为方法返回值发出记录。名称、标志和默认值不适用于方法返回值。

### 引用方法

方法引用与字段引用类似，会转换为 `MethodDef` 标记或 `MemberRef` 标记。通常，对本地定义的方法的引用会转换为 `MethodDef` 标记。然而，即使是本地定义的方法也可以由 `MemberRef` 标记来表示；在某些情况下，例如对 `vararg` 方法的引用，`必须`由 `MemberRef` 标记来表示。

引用方法的 ILAsm 语法如下：

```
<method_ref> ::=
[ method ] <call_conv> <ret_type> <class_ref> :: <name> ( <arg_list> )
```

在以下两种情况下，由于上下文不能明确所引用元数据项的类型，需要使用不带前导点的 `method` 关键字：

- 当方法作为 `ldtoken` 指令的参数被引用时；
- 当在自定义属性的所有者的显式说明中引用方法时（更多信息请参见第 16 章）。

### 方法实现元数据

方法实现（Method Implementation）表示用于描述方法重写的特定元数据，其中一个虚方法的实现会被另一个虚方法的实现所替换。方法实现元数据存放在 `MethodImpl` 表中，该表具有以下结构：

*   `Class`（`TypeDef` 表中的 RID）：实现某个方法的 `TypeDef` 的记录索引——换句话说，用另一个方法的实现来替换该方法的实现。
*   `MethodBody`（类型为 `MethodDefOrRef` 的编码标记）：一个标记，用于索引 `Method` 表中与实现方法相对应的记录——即，其实现用来替换另一个方法实现的那个方法。此类编码标记也可以指向 `MemberRef` 表，但在公共语言运行时的现有版本中这是不合法的。`MethodBody` 所索引的方法必须是虚方法。在运行时的现有版本中，`MethodBody` 所索引的方法必须属于 `Class` 条目所索引的类。
*   `MethodDecl`（类型为 `MethodDefOrRef` 的编码标记）：一个标记，用于索引 `Method` 表或 `MemberRef` 表中与被实现方法相对应的记录——即，其实现被另一个方法实现所替换的那个方法。`MethodDecl` 所索引的方法必须是虚方法。

## 静态方法、实例方法、虚方法

我们可以用多种方式对方法进行分类：全局方法与成员方法、可变参数列表与固定参数列表，等等。全局方法和 `vararg` 方法将在后续章节中讨论。本节我将重点介绍静态方法与实例方法的区别。请看图 10-2。

![9781430267614_Fig10-02.jpg](img/9781430267614_Fig10-02.jpg)

图 10-2. 方法分类

静态方法由类型的所有实例共享。它们不需要实例引用（`this`），并且除非显式提供实例引用，否则无法访问实例成员。当类型被加载时，静态方法被放置在一个独立的、类型级的表中。

静态方法的签名与其声明完全一致，第一个指定的参数编号为 0。

```
.method public static void Bar(int32 i, float32 r)
{
   ldarg.0// 将 int32 i 加载到堆栈
   ...
}
```

实例方法与具体实例相关，并且拥有 `this` 实例引用作为签名中未列出的第一个（编号 0）参数。

```
.method public instance void Bar(int32 i, float32 r)
{
   ldarg.0// 将实例指针加载到堆栈
   ldarg.1// 将 int32 i 加载到堆栈
   ...
}
```

![image](img/sq.jpg)

`注意`  《在指定方法调用约定时要注意关键字 `instance` 的使用。定义方法时，其标志——包括 `static` 标志——是显式指定的。因此，在定义时不需要指定 `instance` 调用约定——它可以根据 `static` 标志是否存在来推断。然而，在引用方法时，其标志并未指定，所以此时对于实例方法`必须`显式指定 `instance` 关键字；否则，所引用的方法会被假定为静态方法。这造成了一个看似矛盾的情况：声明方法时，默认是 `instance`（未指定 `static` 标志）；而引用同一个方法时，默认却是 `static`（未指定 `instance`）。但 `static` 是一个标志，而 `instance` 是一种调用约定，实际上我们面对的是两种不同的默认选项。

实例方法又分为虚方法和非虚方法，通过是否存在 `virtual` 标志来区分。类的虚方法可以通过该类的虚方法表（v-table）调用，这增加了一层间接访问，用以实现所谓的后期绑定。通过虚方法表进行的方法调用（虚分派）由特殊的虚调用指令（`callvirt`）执行。派生类可以使用自己的、具有相同签名和名称的虚方法来重写基类的虚方法——甚至可以使用不同的名称，尽管这种重写需要显式声明，本章后面会对此进行说明。虚方法可以是抽象的，也可以提供一些实现。

如果在一个类中声明了一个非虚方法，并不表示不能在从这个类派生的类中声明另一个具有相同名称和签名的非虚方法。你可以这样做，但派生类中的这个方法将是一个不同的方法，与基类中声明的方法无关。派生类中的这种方法会隐藏基类中的相应方法，但如果你显式指定所属类，仍然可以调用被隐藏的方法。

然而，如果你对虚方法做同样的操作，派生类中声明的方法实际上会重写（在 v-table 中替换）基类中声明的方法。当然，除非你在重写方法上指定了 `newslot` 标志，在这种情况下，重写方法将占据 v-table 中的一个新条目，因此实际上不会重写任何内容。

为了说明这一点，请查看 Apress 网站上示例文件 `Virt_not.il` 中的以下代码：
```

```
.class public A
{
   .method public specialname void .ctor()
   {
      ldarg.0
      call instance void[mscorlib]System.Object:: .ctor()
      ret
   }
   .method public void Foo()
   {
      ldstr"A::Foo"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
   .method publicvirtual void Bar()
   {
      ldstr"A::Bar"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
   .method public virtual void Baz()
   {
      ldstr"A::Baz"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
}

.class public B extends A
{
   .method public specialname void .ctor()
   {
      ldarg.0
      call instance void A:: .ctor()
      ret
   }
   .method public void Foo()
   {
      ldstr"B::Foo"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
   .method public virtual void Bar()
   {
      ldstr"B::Bar"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
   .method publicvirtual newslot void Baz()
   {
      ldstr"B::Baz"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
}

.method public static void Exec()
{
   .entrypoint
   newobj instance void B::.ctor() // 创建派生类的实例
   castclass class A               // 将其转换为基类
   dup                             // We need 3 instance pointers
   dup                             // On stack for 3 calls
   call instance void A::Foo()
   callvirt instance void A::Bar()
   callvirt instance void A::Baz()
   ret
}
```

如果你编译并运行该示例，将得到以下输出：

```
A:Foo
B:Bar
A:Baz
```

方法`A::Foo`是非虚方法；因此，声明`B::Foo`不会以任何方式影响`A::Foo`。所以当你将`B`强制转换为`A`并调用`A::Foo`时，`B::Foo`不会参与其中；它是一个不同的方法。

`A::Bar`方法是虚方法，`B::Bar`也是，因此当你创建`B`的实例时，`B::Bar`会替换v-table中的`A::Bar`。之后将`B`强制转换为`A`不会改变任何东西：`B::Bar`位于类实例的v-table中，而`A::Bar`已经消失。因此，当你使用虚派发调用`A::Bar`时，实际调用的是“篡位者”`B::Bar`。

`A::Baz`和`B::Baz`方法都是虚方法，但`B::Baz`被标记为`newslot`。因此，`B::Baz`不会替换v-table中的`A::Baz`，而是占据一个新条目，与`A::Baz`和平共存。由于`A::Baz`仍然存在于实例的v-table中，这种情况实际上（哎呀，差点写成“虚地上”——我得注意，在这么严肃的书里可不能玩双关）与`A::Foo`和`B::Foo`的情况相同，区别仅在于调用是通过v-table完成的。Visual Basic .NET编译器喜欢这个概念，并相当广泛地使用它。

如果你不希望某个虚方法在类的派生类中被重写，可以用`final`标记它。如果试图重写一个`final`方法，加载器将失败并抛出`TypeLoad`异常。

未装箱的值类型实例没有指向v-table的指针。将虚方法声明为值类型的成员是完全合法的，但这些方法只能从该值类型的装箱实例中虚调用：

```
.class public value XXX
{
   .method public void YYY( )
   {
      ...
   }
   .method public virtual void ZZZ( )
   {
      ...
   }
}
.method public static void Exec( )
{
   .entrypoint
   .locals init(valuetype XXX xxx)   // Variable xxx is an
                                      // Instance of XXX
   ldloca xxx                        // Load managed ptr to xxx
   call instance void XXX::YYY( )    // Legal: access to value
                                      // type member
                                      // by managed ptr
   ldloca xxx
   callvirt instance void XXX::ZZZ( )// Illegal: virtual call of
                                      //  methods possible only
                                      //  by object reference.
   ldloca xxx
   call instance void XXX::ZZZ( )    // Legal: nonvirtual call,
                                      //  access to value type member
                                      //  by managed ptr.
   ldloc xxx                         //  Load instance of XXX.
   box valuetype XXX                 //  Convert it to object reference.
   callvirt instancevoid XXX::ZZZ( )// Legal
   ...
}
```

### 显式方法重写

到目前为止，我讨论的都是隐式虚方法重写——即类中定义的虚方法重写了该类祖先或所实现接口中定义的另一个同名同签名的虚方法。但隐式重写只涵盖最简单的情况。

考虑以下问题：类`A`实现了接口`IX`和`IY`，每个接口都定义了自己的虚方法`int32 Foo(int32)`。这些方法不同，必须分别实现。隐式重写在此情况下无能为力。这时就该使用`MethodImpl`元数据表了。

`MethodImpl`元数据表包含显式方法重写的描述符。显式重写指明了哪个方法重写了哪个其他方法。要在`ILAsm`中定义显式重写，可以在重写方法的作用域内使用以下指令：

```
.override<class_ref>::<method_name>
```

方法的签名无需指定，因为重写方法的签名必须与被重写方法的签名匹配，而重写方法的签名是已知的：即当前方法的签名。例如，

# IL汇编语言中的方法重写

## 基本概念与示例

```il
.class public interface IX {
   .method public abstract virtual int32Foo(int32) { }
}
.class public interface IY {
   .method public abstract virtual int32Foo(int32) { }
 }
.class public A implements IX,IY {
   .method public virtual int32XFoo(int32) {
      .override IX::Foo
      ...
    }
   .method public virtual int32YFoo(int32) {
      .override IY::Foo
      ...
    }
}
```

毫不意外，你不能在同一个类中用两个不同的方法重写同一个方法：v-table 中只有一个槽位可供重写。但是，你可以用同一个方法重写多个虚方法。让我们看一下 Apress 网站上示例文件 `Override.il` 中的以下代码：

```il
.class public A
{
   .method public specialname void .ctor()
   {
      ldarg.0
      call instance void[mscorlib]System.Object:: .ctor()
      ret
   }
   .method public void Foo()
   {
      ldstr"A::Foo"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
   .method publicvirtual void Bar()
   {
      ldstr"A::Bar"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
   .method public virtual void Baz()
   {
      ldstr"A::Baz"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
}
.class public B extends A
{
   .method publicspecialname void .ctor()
   {
      ldarg.0
      call instance void A:: .ctor()
      ret
   }
   .method public void Foo()
   {
      ldstr"B::Foo"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
   .method public virtual void BarBaz()
   {
      .override A::Bar
      .override A::Baz
      ldstr"B::BarBaz"
      call void[mscorlib]System.Console::WriteLine(string)
      ret
   }
}
...
.method publicstatic void Exec()
{
   .entrypoint
   newobj instance void B:: .ctor()//  Create instance of derived class
   castclass class A               // Cast it to base class

dup                             // We need 3 instance pointers
   dup                             // On stack for 3 calls

call instance void A::Foo()
   callvirt instance void A::Bar()
   callvirt instance void A::Baz()
   ...
   ret
}
```

这段代码的输出表明，方法 `B::BarBaz` 同时重写了 `A::Bar` 和 `A::Baz`：

```
A::Foo
```

```
B::BarBaz
```

```
B::BarBaz
```

## 重写的传播

虚方法重写（无论是隐式还是显式）都会传播到重写类的派生类，除非派生类自身重写了这些方法。示例文件 `Override.il` 的后半部分演示了这一点：

```il
...
.class public C extends B
{
   .method publicspecialname void .ctor()
   {
      ldarg.0
      call instance void B:: .ctor()
      ret
   }
   // No overrides; let's inherit everything from B
}
.method public static void Exec()
{
   .entrypoint
   ...
   newobj instance void C:: .ctor()//  Create instance of derived class
   castclass class A              // Cast it to "grandparent"

dup                             // We need 3 instance pointers
   dup                             // On stack for 3 calls

call instance void A::Foo()
   callvirt instance void A::Bar()
   callvirt instance void A::Baz()
   ret
}
```

输出相同，证明类 `C` 从类 `B` 继承了重写的方法：

```
A::Foo
```

```
B::BarBaz
```

```
B::BarBaz
```

## `.override` 指令的扩展形式

`ILAsm` 支持显式重写指令的一种扩展形式，放在类作用域内：

```
.override <class_ref>::<method_name> with <method_ref>
```

例如，如果你像下面这样定义类 `B`，那么前面代码中的覆盖效果将相同：

```il
.class public B extends A
{
    .method public specialname void .ctor()
    {
        ldarg.0
        call instance void A ::.ctor()
        ret
    }
    .method public void Foo()
    {
        ldstr "B::Foo"
        call void [mscorlib]System.Console::WriteLine(string)
        ret
    }
    .method public virtual void BarBaz()
    {
        ldstr "B::BarBaz"
        call void [mscorlib]System.Console::WriteLine(string)
        ret
    }
    .override A::Bar with instance void B::BarBaz()
    .override A::Baz with instance void B::BarBaz()
}
```

在 `.override` 指令的扩展形式中，必须完整指定覆盖方法，因为这种扩展形式是在覆盖类的范围内使用，而不是在覆盖方法的范围内。

说实话，在公共语言运行时的现有版本中，`.override` 指令的扩展形式并不是很有用，因为覆盖方法仅限于覆盖类自身的方法。在这种情况下，指令的短形式已经足够，我怀疑是否有人会愿意使用更繁琐的扩展形式。但我注意到这个行业的情况往往会发生变化。

## 其他特性与简化

还有一点：你可能已经注意到示例 `Override.il` 看起来冗长且重复：类的构造函数类似，以及多次调用 `[mscorlib]System.Console::WriteLine(string)`。正如第 3 章所讨论的，`ILAsm` 2.0 或更高版本允许你通过 `#define`、`typedef` 以及特殊关键字 `.this`、`.base` 和 `.nester` 来简化编程。请查看 Apress 网站上的示例 `Override_v2.il`：

## 方法覆盖与可访问性

我能覆盖一个不可访问的虚方法吗？例如，如果类 `A` 有一个私有的虚方法 `Foo`，我能从 `A` 派生类 `B` 并覆盖 `Foo` 吗？我知道我不能调用 `A::Foo`，但我不想调用它；我想覆盖它，以便 `A` 调用我自己的 `B::Foo`。可以吗？

“你可以”，C++ 说，“正是因为你不会调用 `A` 的私有方法 `Foo`。”

“你不能”，C# 说，“因为你根本无法访问 `A` 的私有方法 `Foo`。”

“呃？” Visual Basic 说…… 不，不，我当然是在开玩笑。实际上，VB 站在 C# 一边。

那么公共语言运行时对此有何看法？像往常一样，它找到了所有语言都能接受的共同基础。

有一个特殊标志 `strict`（`0x0200`）用于控制虚方法的“可覆盖性”。如果方法被声明为 `strict virtual`，那么只有能够访问它的类才能覆盖它。例如，一个 `private strict virtual` 方法原则上不能被覆盖，因此它完全可以被标记为 `final`。

如果没有指定 `strict` 标志，那么该方法可以在不考虑其可访问性的情况下被覆盖。

于是 C# 和 VB 将它们的方法声明为 `strict virtual`，C++ 将它的方法声明为 `virtual`，皆大欢喜。（注意，C# 和 VB 仅在具有受限可访问性（如 `internal`）的虚方法上放置 `strict` 标志；对于公共和受保护的方法，该标志没有意义，而且这些语言禁止私有虚方法。）

关于这种情况的一个有趣之处是，显式覆盖*总是*绑定到可访问性，就好像所有虚方法都是 `strict virtual` 一样。这在隐式和显式覆盖之间造成了令人遗憾的不对称性。

关于覆盖和可访问性的另一点：你不能用一个可访问性更受限制的方法来覆盖一个虚方法。例如，你不能用一个家族方法覆盖一个公共方法，但你可以用一个公共方法覆盖一个家族方法。这条规则同时适用于隐式和显式覆盖。我把这条规则背后的原因留给你去思考。

## 方法头属性

`Method` 记录的 RVA 值（如果非零）指向方法体。托管方法体由方法头、IL 代码以及一个可选的管理异常处理（EH）表组成，如图 10-3 所示。

![9781430267614_Fig10-03.jpg](img/9781430267614_Fig10-03.jpg)

图 10-3. 托管方法体结构

`CorHdr.h` 中定义了两种类型的方法头——胖头和瘦头。头的前两个位指示其类型：位 10 表示瘦格式，位 11 表示胖格式。为什么一个简单的二分法需要两个位？假设地说，将来可能会引入更多的方法头类型。

瘦方法头只有 1 个字节大小，前两个（最低有效）位保存类型——10——剩下的六个位保存方法 IL 代码的字节大小。如果方法没有局部变量也没有管理异常处理，并且默认计算栈深度为 8 个槽位就能正常工作，同时其代码大小小于 64 字节，则该方法会获得瘦头。胖头大小为 12 个字节，其结构如表 10-1 所述。胖头必须从 4 字节边界开始。图 10-4 展示了瘦头和胖头两种方法头的结构。

表 10-1. 胖头结构

| 条目大小 | 描述 |
| --- | --- |
| `WORD` | 低 2 位存放 fat 头类型码（`0x3`）；接下来 10 位存放`Flags`。高 4 位存放头的大小（以 DWORD 为单位），必须设为 3。当前使用的标志有`0x2`，表示 IL 代码之后还有更多节（即存在异常处理表）；以及`0x4`，表示进入方法时局部变量将自动初始化为 0。 |
| `WORD` | `MaxStack` 是计算栈的最大深度（以槽为单位）。IL 中的栈大小不以字节度量，而以槽为单位，每个槽可以容纳一个条目，不论条目大小多大。默认值为 8 个槽，栈深度可以在 ILAsm 中通过在方法作用域内使用指令 `.maxstack <整数>` 显式设置。注意不要试图通过指定低于默认值的 `.maxstack` 来节省方法运行时占用：如果指定的栈深度与默认深度不同，IL 汇编器只能给该方法一个 fat 头，即使该方法既没有局部变量也没有异常处理表，并且其代码大小小于 64 字节。 |
| `DWORD` | `CodeSize` 是 IL 代码的大小，以字节为单位。 |
| `DWORD` | `LocalVarSigTok` 是局部变量签名的 token（token 类型 `0x11000000`）。第 8 章讨论了局部变量签名的结构。如果该方法没有局部变量，则此项设为 0。 |

![9781430267614_Fig10-04.jpg](img/9781430267614_Fig10-04.jpg)

图 10-4. 微小和 fat 方法头的结构

### 局部变量

局部变量是在方法作用域内声明的类型化数据项，从方法被调用开始存在，直到方法返回为止。ILAsm 允许我们为局部变量分配名称并通过名称引用它们，但 IL 指令通过从零开始的序号来寻址局部变量。

当源代码以调试模式编译时，局部变量名称存储在与模块一起的 PDB 文件中，在这种情况下，局部变量名称可能在往返编译中保留下来。但通常情况下，这些名称不会被保留，因为它们不像字段和方法参数那样，不是元数据的一部分。

所有的局部变量，无论它们在方法作用域内何时声明，都会形成一个单一的签名，并保存在 `StandAloneSig` 元数据表（token 类型 `0x11000000`）中。引用相应签名的 token 是方法头的一部分。

局部变量在 ILAsm 中声明如下：

```
.method public void Foo(int32 ii, int32 jj)
{
   .locals init(float32 ff, float64 dd, object oo, string ss)
   ...
}
```

示例 `Override_v2.il` 不仅更易于阅读和编写，而且编译更快（只是略微加快；编译如此小的示例你不会注意到任何效果）。我将留给你用同样的方式修改示例 `Virt_not.il`。只是不要忘记，这些语法增强是特定于 2.0 或更高版本的，1.0 和 1.1 版不支持。

```
#define DEFLT_CTOR
" .method public specialname void .ctor()
   { ldarg.0; call instance void .base:: .ctor(); ret}"

.typedef method void [mscorlib]System.Console::WriteLine(string) as PrintString

.class public A
{
    DEFLT_CTOR
    .method public void Foo()
    {
        ldstr "A::Foo"
        call PrintString
        ret
    }
    .method public virtual void Bar()
    {
        ldstr "A::Bar"
        call PrintString
        ret
    }
    .method public virtual void Baz()
    {
        ldstr "A::Baz"
        call PrintString
        ret
    }
}

.class public B extends A
{
    DEFLT_CTOR
    .method public void Foo()
    {
        ldstr "B::Foo"
        call PrintString
        ret
    }
    .method public virtual void BarBaz()
    {
        .override .base::Bar
        .override .base::Baz
        ldstr "B::BarBaz"
        call PrintString
        ret
    }
}
...
.class public C extends B
{
    DEFLT_CTOR
    // 没有覆盖；直接从 B 继承所有内容
}
.method public static void Exec()
{
    .entrypoint
    ...
    newobj instance void C::.ctor()  // 创建派生类实例
    castclass class A                // 转换为“祖父类”
    dup                              // 需要三个实例指针
    dup                              // 压栈以便三次调用
    call instance void A::Foo()
    callvirt instance void A::Bar()
    callvirt instance void A::Baz()
    ret
}
```

# ILAsm 中的局部变量与类构造函数

## 局部变量初始化

关键字 `init` 设置了方法头中的标志 `0x4`，指示 JIT 编译器在开始执行方法之前必须注入初始化所有局部变量的代码。初始化意味着：对于声明时分配内存的值类型的所有变量，相应的内存被清零；所有对象引用类型的变量被设置为 `null`。包含未设置局部变量初始化标志的方法的代码被视为不可验证，只能在禁用验证的情况下运行。

ILAsm 不要求所有局部变量都在一处声明；下面的写法完全合法：

```il
.method public void Foo(int32ii, int32jj)
{
   .locals init(float32ff, float64dd, object oo, string ss)
   ...
   {
      .locals(int32kk, bool bb)
      ...
   }
   ...
   {
      .locals(int32mm, float32f)
      ...
   }
   ...
}
```

在这种情况下，最终的局部变量签名将包含类型 `float32`、`float64`、`object`、`string`、`int32`、`bool`、`int32` 和 `float32`。在同一方法后续的局部变量声明中重复 `init` 是不必要的，因为只要有一个 `.locals init` 指令就会设置局部变量初始化标志。

显而易见，组合签名中存在冗余的局部变量槽：当你需要 `mm` 时，你已经不再需要 `kk`，因此你可以重用该槽并缩小组合签名。在 ILAsm 中，你可以通过显式指定局部变量的从零开始的槽号来实现这一点。

```il
.method public void Foo(int32ii, int32jj)
{
   .locals init([0] float32ff, [1] float64dd,
                 [2] object oo, [3] string ss)
   ...
   {
      .locals([4] int32kk, [5] bool bb)
      ...
   }
   ...
   {
      .locals([4] int32mm, [6] float32f)
      ...
   }
   ...
}
```

你能为变量 `f` 重用槽 5 吗？不能，因为槽 5 的类型是 `bool`，而你需要一个类型为 `float32` 的槽给 `f`。只有保存相同类型的局部变量且使用范围不重叠的槽才可以被重用。

![image](img/sq.jpg) **注意** 方法中声明的局部变量的数量与 `.maxstack` 值完全无关，后者仅取决于你在计算过程中可能需要同时加载多少个条目。例如，如果你声明了 20 个局部变量，你不需要声明 `.maxstack 20`；但如果你的方法调用另一个需要 20 个参数的方法，你需要确保栈有足够的深度，因为你至少需要将所有 20 个参数都加载到栈上才能进行调用。

任何给定方法的局部变量数量不能超过 `65535`（`0xFFFF`），因为在 CLR 中局部变量序号由无符号短整数表示。出于同样的原因，方法参数（包括返回值）的数量也受到相同的限制。

## 类构造函数

类构造函数，或称类型初始值设定项，是特定于整个类型的方法，在类型加载之后、访问该类型的任何成员之前运行。你在上一章中已经遇到过类构造函数，其中讨论了静态字段初始化的方法。这正是类构造函数最常见的用途：静态字段初始化。

类构造函数是静态的，带有 `specialname` 和 `rtspecialname` 标志，不能使用 `vararg` 调用约定，没有参数也没有返回值（即返回类型为 `void`），其名称是 `.cctor`，在 ILAsm 中这是一个关键字而非名称。因此，每个类型只能声明一个类构造函数。通常，类构造函数永远不会从 IL 代码中调用。如果某个类型具有类构造函数，则该构造函数在类型加载后自动执行。然而，类构造函数像任何其他静态方法一样，也可以显式调用。显式调用后，该类型的全局字段会被重置为它们的初始值。显式调用 `.cctor` 不会导致类型重新加载。

## 类构造函数与 `beforefieldinit` 标志

类构造函数会在访问类的任何成员（静态或实例）之前执行。通常，这意味着 `.cctor` 在首次访问类的静态成员之前或首次实例化类之前（以先到者为准）立即执行。

但是，如果类设置了 `beforefieldinit` 标志（参见第 7 章），则 `.cctor` 的调用会按照“宽松的”（如 Ecma International/ISO 标准中所称）计划发生——`.cctor` 应当在首次访问类的静态字段之前的任何时间由 CLR 酌情调用。

事实上，在存在 `beforefieldinit` 标志的情况下，`.cctor` 的调用计划绝不是“宽松的”：`.cctor` 在类被引用时就会立即被调用，*即使从未访问类的任何成员*。

请看下面的代码（Apress 网站上的示例 `Cctors.il`）：

```il
.assembly extern mscorlib{ auto}
.assembly cctors {}
.module cctors.exe

.typedef[mscorlib]System.Console as TTY
```

```il
#define DEFLT_CTOR
    " .method public specialname void .ctor()
      { ldarg.0; call instance void .base:: .ctor(); ret;}"

.class public Base
{
    DEFLT_CTOR
    .method public void DoSomething()
    {
        ldarg.0
        pop
        ldstr "Base::DoSomething()"
        call void TTY::WriteLine(string)
        ret
    }
}
.class public /*beforefieldinit*/ A extends Base
{
    DEFLT_CTOR
    .method public static specialname void .cctor()
    {
        ldstr "A::.cctor()"
        call void TTY::WriteLine(string)
        ret
    }
}
.class public /*beforefieldinit*/ B extends Base
{
    DEFLT_CTOR
    .method public static specialname void .cctor()
    {
        ldstr "B::.cctor()"
        call void TTY::WriteLine(string)
        ret
    }
}

.method public static void Exec()
{
    .entrypoint
    .locals init(class Base b1)

    ldstr "Enter string"
    call void TTY::WriteLine(string)
    call string TTY::ReadLine()
    call bool string::IsNullOrEmpty(string)
    brtrue L1 // use result of IsNullOrEmpty

    // Instantiate class A with .cctor
    newobj instance void A::.ctor()
    stloc.s b1
    br L2
L1:
    // Instantiate class B with .cctor
    newobj instance void B::.ctor()
    stloc.s b1
L2:
    // Use the instance
    ldloc.s b1
    call instance void Base::DoSomething()

    ret
}
```

这段代码根据你输入的是非空字符串还是空字符串，分别实例化类 `A` 或 `B`。输出结果表明，相应类的类构造函数在该类实例化之前立即执行：

```text
>cctors.exe
```

```text
Enter string
```

```text
B::.cctor()
```

```text
Base::DoSomething()
```

```text
或
```

```text
>cctors.exe
```

```text
Enter string
```

```text
aaa

A::.cctor()
```

```text
Base::DoSomething()
```

但如果你取消注释类`A`和`B`声明上的`beforefieldinit`标志，然后重新汇编代码，输出会发生变化：

```text
>cctors.exe
```

```text
A::.cctor()
```

```text
B::.cctor()

Enter string
```

```text
Base::DoSomething()
```

如你所见，`A`和`B`的类构造函数甚至在程序请求输入字符串之前就已经执行了，更不用说在访问任一类的实例之前了。如果你的类构造函数非常无害，那倒还好；试想一下，如果`A`和`B`的类构造函数在某些方面互斥会发生什么情况。然而，如果没有`beforefieldinit`标志，运行时每次访问该类的成员时都必须检查`.cctor`是否已运行，这当然会带来性能损失。

这里要说明的道理是：如果你只想运行相关的类构造函数（即如果你有理由怀疑你的类构造函数之间可能相互冲突），那么应避免使用`beforefieldinit`标志。在C#中实现这一点的方法是，对于包含已初始化静态字段的类，始终显式指定静态构造函数。

### 模块构造函数

如果在任何类型作用域之外声明类型初始值设定项（`.cctor`），会发生什么？它会初始化哪种类型，以及何时初始化？

答案很简单：正如你已经知道的，全局静态方法和字段属于一个特殊类型（总是`TypeDef`表中的第一条记录），通常命名为`<Module>`，代表当前的托管模块（PE文件）。因此，全局声明的类型初始值设定项就是模块初始值设定项，或称模块构造函数。它会在模块加载时、在访问该模块的任何内容之前执行。从这个角度看，模块构造函数在功能上类似于`DllMain`，并合理地被称为`DLL_PROCESS_ATTACH`。模块构造函数最常见的用途是初始化全局字段，但你的想象力远不止于此。

### 实例构造函数

与类构造函数不同，实例构造函数特定于类型的实例，用于初始化该类型的静态字段和实例字段。在功能上，IL中的实例构造函数是C++构造函数的直接类比。实例构造函数可以有参数，但必须返回`void`，必须是`instance`实例方法，必须带有`specialname`和`rtspecialname`标志，并且必须具有名称`.ctor`（这是一个ILAsm关键字）。在公共语言运行时的现有版本中，实例构造函数不允许是虚方法。一个类型可以有多个实例构造函数，但它们的参数列表必须不同，因为名称（`.ctor`）和返回类型（`void`）是固定的。

请注意，如果引用类型没有实例构造函数，则无法实例化该类型。作为练习，设计一种技术来实例化一个只具有私有实例构造函数的引用类型。如果你现在不想练习，可以查看Apress网站上的示例`Privatector.il`。

通常，实例构造函数在执行`newobj`指令创建新类型实例时被调用：

```il
.class public Foo
{
   .field private int32 tally
   .method public void .ctor(int32 tally_init)
   {
      ldarg.0                // 加载实例引用
      dup                    // 栈上需要两个实例引用
      call instance void [mscorlib]System.Object::.ctor()
                             // 调用基类构造函数
      ldarg.1                // 加载初始值 tally_init
      stfld int32 Foo::tally // this->tally = tally_init;
      ret
   }
   ...
}
.method public static void Exec()
{
   .entrypoint
   .locals init(class Foo foo)
   // 此时 foo 是空引用
   ldc.i4   128             //  将 128 作为 Foo 构造函数的参数放入栈
   newobj instance void Foo::.ctor(int32)
   // 创建 Foo 的实例
   stloc.0                  // foo = new Foo(128);
   ...
}
```

但是，与类构造函数一样，实例构造函数也可以显式调用。显式调用实例构造函数会重置类型实例的字段，但不会创建新实例。显式调用类或实例构造函数的唯一问题是，如果某些要初始化的字段是对象引用类型，则构造函数中有时会包含类型实例化操作。在这种情况下，需要额外小心以避免多次类型实例化。

请注意，在调用任何实例方法之前，实例构造函数必须调用其父类的实例构造函数。这称为*实例初始化*，缺少它的话，后续对该类型已创建实例的任何实例方法调用都是不可验证的。然而，访问未初始化实例的实例字段是可验证的。

![image](img/sq.jpg) **注意** 显式调用类和实例构造函数，尽管原则上可行，但会使代码变得不可验证。此限制仅适用于引用类型（类）的构造函数，不涉及值类型的构造函数。当创建值类型的实例时（例如，声明某个值类型的局部变量），CLR不会执行值类型的实例构造函数，因此调用值类型实例构造函数的唯一方式是显式调用。在引用类型实例构造函数中，可以可验证地显式调用该类的直接后代类的实例构造函数。

类的构造函数不能作为`ldftn`指令的参数。换句话说，你无法获取指向类的`.ctor`或`.cctor`的函数指针。

### 类和实例构造函数

类和实例构造函数是仅允许的设置标记为`initonly`的静态字段和实例字段（分别）值的方法。属于其他类的方法（包括`.ctor`和`.cctor`）不能修改`initonly`字段，即使字段的可访问性允许也不行。后续对`.ctor`和`.cctor`的显式调用可以与第一次隐式初始化调用一样修改`initonly`字段。由类型构造函数之外的方法修改`initonly`字段会使代码变得不可验证。

值类型不使用`newobj`指令实例化，因此值类型的实例构造函数（如果指定）应使用`call`指令显式调用，即使声明值类型的变量会创建该值类型的一个实例。

接口根本不能有实例构造函数；不存在接口实例这种东西。

### 实例终结器

类实例的另一个特殊方法特征是终结器，它在许多方面类似于C++的析构函数。终结器必须具有以下签名：

```
.method family virtual instance void Finalize( )
{
   ...
}
```

与不能是虚方法的实例构造函数不同，实例析构函数——抱歉，我的意思是终结器——*必须*是虚方法。这个要求以及对终结器签名和名称的严格限制源于这样一个事实：任何特定的终结器都是类系统继承根`[mscorlib]System.Object`类（Microsoft .NET世界中所有类的最终祖先）的虚方法`Finalize`的重写。说实话，`Object`的终结器实际上什么也不做。但充满父爱的`Object`仍然声明了这个虚方法，以便`Object`的后代可以在它们实例不可避免消亡的时刻，若希望做些有意义的事情时重写它。在这个悲伤的时刻，`Object`的后代实例必须执行它们自己的终结器，即使它们（这些实例）被转换为`Object`类型。这也解释了为什么要求终结器是虚方法。

当运行时垃圾回收（GC）子系统决定应销毁某个类实例时，终结器由该子系统执行。没有人确切知道这发生在何时；唯一确凿的事实是它发生在实例不再被使用且变得不可访问之后——但之后多久就不得而知了。

如果你希望在*自己*认为不再需要该实例时执行该实例的临终遗嘱——即调用终结器，那么你可以通过显式调用终结器来实现。但随后你应该通知GC子系统，当它到时候决定处置废弃的类实例时，不需要再次调用终结器。你可以通过调用.NET Framework类库方法`[mscorlib]System.GC::SuppressFinalize`来实现，该方法以对象（对实例的引用）作为其唯一参数——实例仍然存在；你只是调用了它的终结器，但并未销毁它——并返回`void`。

如果之后由于某些原因你改变了主意，可以通过调用具有相同签名`void(object)`的方法`[mscorlib]System.GC::ReRegisterForFinalize`来通知GC子系统终结器仍然必须运行。你不必担心GC子系统会在你调用`ReRegisterForFinalize`之前，不经终结就销毁你那个饱受磨难的实例；只要你还能够引用该实例，GC就不会动它。这两个控制终结的方法都是公共静态方法，因此可以从任何地方调用。

### 可变参数列表

前面章节中遇到的可变参数列表（`vararg`）方法揭示了以下信息：

*   这些方法的调用约定是`vararg`。
*   在`vararg`方法声明中仅指定必需参数：

## vararg 方法的定义与调用

`.method public static vararg void Print(string Format)`

`{ ... }`

*   当且仅当在调用站点处的 `vararg` 方法引用中指定了可选参数时，它们前面会带有一个 sentinel —— 在 ILAsm 表示法中为省略号 —— 和一个逗号：

`call vararg void Print(string, ..., int32, float32, string)`

我不确定要求 sentinel 作为一个独立的以逗号分隔的参数出现是否是个好主意。毕竟，sentinel 不是一个真正的元素类型，而是紧接着的元素类型的修饰符。然而，在公共语言运行时的第一个版本中，ILAsm 表示法就是这样的，我们不得不与之共存一段时间。ILAsm 2.0 或更高版本解决了这个问题，以下表示法被认为是等价的：

```
call vararg void Print(string, ..., int32, float32, string)
                                                           // 适用于所有版本
call vararg void Print(string, ... int32, float32, string) // 仅适用于 v2.0+
```

调用站点处的 `vararg` 方法签名显然与方法定义时指定的签名不同，因为调用站点签名携带了有关可选参数的信息。这就是为什么 `vararg` 方法总是通过 `MemberRef` 令牌引用，而从不通过 `MethodDef` 令牌引用，即使该方法定义在当前模块中也是如此。（在这种情况下，对应于 `vararg` 调用站点的 `MemberRef` 记录会将相应的 `MethodDef` 作为其父级，这有点令人困扰，但只是第一眼看上去如此。）

## vararg 方法的实现

现在让我们看看 `vararg` 方法是如何实现的。除了 `arglist` 指令之外，IL 没有提供用于解析参数列表的特定指令，而 `arglist` 指令仅仅创建参数列表结构。要使用此结构并遍历参数列表，你需要使用 .NET Framework 类库值类型 `[mscorlib]System.ArgIterator`。该值类型应使用参数列表结构进行初始化，该结构是 `arglist` 指令返回的 `[mscorlib]System.RuntimeArgumentHandle` 值类型的一个实例。`ArgIterator` 提供了诸如 `GetRemainingCount` 和 `GetNextArg` 等有用的方法。

长话短说，让我们回顾一下 Apress 网站上示例文件 `Vararg.il` 中的以下代码片段：

```
// 计算未定义数量的参数之和
.method public static vararg unsigned int64
   Sum(/* 所有参数可选 */)
{
   .locals init(value class[mscorlib]System.ArgIterator Args,
                unsigned int64 Sum,
                int32 NumArgs)
   ldc.i8 0
   stloc Sum
   ldloca Args
   arglist                              // 创建参数列表结构
   // 用此结构初始化 ArgIterator：
   call instance void [mscorlib]System.ArgIterator::.ctor(
      valuetype [mscorlib]System.RuntimeArgumentHandle)

// 获取可选参数个数：
   ldloca Args
   call instance int32 System.ArgIterator::GetRemainingCount()
   stloc NumArgs

// 主循环：
LOOP:
   ldloc NumArgs
   brfalse RETURN                       // if(NumArgs == 0) goto RETURN;

// 获取下一个参数：
   ldloca Args
   call instance typedref [mscorlib]System.ArgIterator::GetNextArg()

// 将其解释为 unsigned int64：
   refanyval [mscorlib]System.UInt64
   ldind.u8

// 加到 Sum 上：
   ldloc Sum
   add
   stloc Sum                            // Sum += *((int64*)&next_arg)

   // 递减 NumArgs 并继续获取下一个参数：
   ldloc NumArgs
   ldc.i4.m1
   add
   stloc NumArgs
   br LOOP

RETURN:
   ldloc Sum
   ret
}
```

在这段代码中，我们没有指定任何必需参数，因此将 `GetRemainingCount` 的返回值作为参数个数。实际上，`GetRemainingCount` 仅返回可选参数的数量，这意味着如果我们指定了 `N` 个必需参数，则参数总数将多出 `N`。

## 方法重载

`GetNextArg` 方法返回一个类型化的引用 `typedref`，通过 `refanyval [mscorlib]System.UInt64` 指令将其转换为指向 8 字节无符号整数的托管指针。如果参数类型无法转换为所需类型，JIT 编译器将抛出 `InvalidCast` 异常。`refanyval` 指令将在第 13 章中详细讨论。

C# 和 C++ 等高级语言只允许在参数上进行方法重载。这意味着只有在同一类中多个方法的参数列表不同时，才能声明同名方法。然而，现在您已经知道，方法是通过三元组 `{名称, 签名, 父级}` 唯一标识的（暂时忽略 `privatescope` 方法），而且方法的签名包括调用约定和返回类型。我得出的结论是……没错！公共语言运行时允许根据返回类型甚至调用约定来重载方法。自然，ILAsm 也是如此。

请看来自 Apress 网站上 `Overloads.il` 示例的以下代码：

# ILAsm 方法重载与元数据规则

## 代码示例与输出

```ilasm
#define DEFLT_CTOR
" .method public specialname void .ctor()
     { ldarg.0; call instance void .base:: .ctor(); ret}"

.typedef method void[mscorlib]System.Console::WriteLine(string) as PrintString

.class public A
{
   DEFLT_CTOR
   .method public void Foo()
   {
      ldstr"instance void Foo"
      call PrintString
      ret
   }
   .method public static void Foo()
   {
      ldstr"static void Foo"
      call PrintString
      ret
   }
   .method public vararg void Foo()
   {
      ldstr"instance vararg void Foo"
      call PrintString
      ret
   }
   .method public static vararg void Foo()
   {
      ldstr"static vararg void Foo"
      call PrintString
      ret
   }
   .method public int32 Foo()
   {
      ldstr"instance int32 Foo"
      call PrintString
      ldc.i4.1
      ret
   }
   .method public static int32 Foo()
   {
      ldstr"static int32 Foo"
      call PrintString
      ldc.i4.1
      ret
   }

}
.method public static void Exec()
{
   .entrypoint
   newobj instance void A:: .ctor() //  创建 A 的实例
   dup                 // 需要 3 个实例指针
   dup                 // 压栈供 3 次调用使用
   call instance void A::Foo()
   call instance vararg void A::Foo()
   call instance int32 A::Foo()
   pop
   call void A::Foo()
   call vararg void A::Foo()
   call int32 A::Foo()
   pop
   ret
}
```

输出证明所有重载都被运行时成功识别：

```
instance void Foo
```

```
instance vararg void Foo
instance int32 Foo
static void Foo
static vararg void Foo
```

```
static int32 Foo
```

## 重载规则讨论

正如您可能推断出的，同样的原则也适用于字段：字段可以按类型重载，因此您可以在同一个类中拥有 `int32 foo` 和 `int16 foo` 字段。与方法不同，字段不能按调用约定重载，因为所有字段签名都具有相同的调用约定（`IMAGE_CEE_CS_CALLCONV_FIELD`）。

我所知的任何高级语言（包括 C# 和 C++）都不支持按返回类型的方法重载或按类型的字段重载。ILAsm 支持，因为在 ILAsm 中，当引用方法或字段时必须显式指定方法的返回类型和字段的类型。

让我重新表述一下：CLR 支持按返回类型/字段类型以及方法的调用约定进行重载，因此 ILAsm *必须*也支持它；这就是为什么在 ILAsm 中必须显式指定调用约定和返回类型。

为什么 C# 和 C++ 不支持按返回类型的方法重载？它们难道没有指定类型的语言手段吗？有的，并且它们用这些手段来区分按参数重载的方法。我指的是强制转换。为什么 C# 或 C++ 能够区分在以下两者之间调用哪个 `Foo` 方法：

```csharp
int i = Foo((int)j);
int i = Foo((short)j);
```

却无法区分：

```csharp
int i = (int)Foo();
int i = (int)(short)Foo();
```

这里最右边的强制转换作用于方法的返回值，用于指定方法的返回类型？我不知道为什么。

## 全局方法

全局方法类似于全局字段，定义在任何类作用域之外。全局字段和全局方法的大部分特性也是相似的：全局方法都是静态的，并且全局字段和方法的可访问性标志含义相同。

当然，有一种全局方法值得特别提及，即全局类构造函数 `.cctor`。如前一章所述，全局 `.cctor` 是初始化全局字段的最佳方式。以下代码片段来自 Apress 网站上的示例文件 `Gcctor.il`：

```ilasm
.field private static string Hello
.method private static void .cctor( )
{
   ldstr"Hi there! What's up?"
   stsfld string Hello
   ret
}
.method public static void Exec( )
{
   .entrypoint
   ldsfld string Hello// 全局字段在模块内可访问
   call void[mscorlib]System.Console::WriteLine(string)
   ret
}
```

## 元数据有效性规则总结

本章讨论的与方法相关的元数据表包括 `Method`、`Param`、`FieldMarshal`、`Constant`、`MemberRef` 和 `MethodImpl` 表。这些表中的记录具有以下条目：

- `Method` 表：`RVA`、`ImplFlags`、`Flags`、`Name`、`Signature` 和 `ParamList`
- `Param` 表：`Flags`、`Sequence` 和 `Names`
- `FieldMarshal` 表：`Parent` 和 `NativeType`（本机签名）
- `Constant` 表：`Type`、`Parent` 和 `Value`
- `MemberRef` 表：`Class`、`Name` 和 `Signature`
- `MethodImpl` 表：`Class`、`MethodBody` 和 `MethodDecl`

第 9 章总结了 `FieldMarshal`、`Constant` 和 `MemberRef` 表的有效性规则。关于 `MemberRef` 表，这里唯一需要提及的是：与引用字段的 `MemberRef` 记录不同，引用方法的记录可以在 `Parent` 条目中引用 `Method` 表。`Method` 表只能由表示 `vararg` 调用站点的 `MemberRef` 记录引用。

### Method 表有效性规则

*   `Flags` 条目只能设置枚举 `CorHdr.h` 中的 `CorMethodAttr` 所定义的位（有效掩码 `0xFDF7`）。
*   [运行时] 可访问性标志（掩码 `0x0007`）必须是以下之一：`privatescope`、`private`、`famandassem`、`assembly`、`family`、`famorassem` 或 `public`。
*   `static` 标志不得与以下任何标志结合：`final`、`virtual`、`newslot` 或 `abstract`。
*   `pinvokeimpl` 标志必须与 `static` 标志配对（但反之则不成立）。
*   具有 `privatescope` 可访问性的方法不得设置 `virtual`、`final`、`newslot`、`specialname` 或 `rtspecialname` 标志。
*   `abstract`、`newslot` 和 `final` 标志必须与 `virtual` 标志配对。
*   `abstract` 标志与实现标志 `forwardref` 互斥。
*   [运行时] 如果设置了标志 `0x4000`，则该方法必须要么具有关联的 `DeclSecurity` 元数据记录（其中包含有关方法访问的安全信息），要么具有关联的自定义特性 `System.Security.SuppressUnmanagedCodeSecurityAttribute`。反之亦然。
*   [运行时] 属于接口的方法必须设置 `static` 标志或 `virtual` 标志。
*   [运行时] 全局方法必须设置 `static` 标志。

*   如果设置了 `rtspecialname` 标志，则还必须设置 `specialname` 标志。

*   `ImplFlags` 条目只能设置枚举 `CorHdr.h` 中的 `CorMethodImplAttr` 所定义的位（有效掩码 `0x10BF`）。

*   实现标志 `forwardref` 仅在内存中的“编辑并继续”场景以及目标文件（由 MC++ 编译器生成）中使用，不得为托管 PE 文件中的任何方法设置。

*   [运行时] 实现标志 `cil` 和 `unmanaged` 互斥。

*   [运行时] 实现标志 `native` 和 `managed` 互斥。

*   实现标志 `native` 必须与 `unmanaged` 标志配对。

*   [运行时] 不得为属于值类型的方法设置实现标志 `synchronized`。

*   [运行时] 实现标志 `runtime` 和 `internalcall` 仅供内部使用，不得为 .NET Framework 系统程序集之外定义的方法设置。

*   [运行时] `Name` 条目必须持有对 #Strings 流的有效引用，索引一个非空字符串，其 UTF-8 编码长度不超过 1023 字节。

*   [运行时] 如果方法名称是 `.ctor`、`.cctor`、`_VtblGap*` 或 `_Deleted*`，则必须设置 `rtspecialname` 标志，反之亦然。

*   [运行时] 名为 `.ctor` 的方法（实例构造函数）不得设置 `static` 标志或 `virtual` 标志。

*   [运行时] 名为 `.cctor` 的方法（类构造函数）必须设置 `static` 标志。

*   [运行时] `Signature` 条目必须持有对 `#Blob` 流的有效引用，索引一个有效的方法签名。第 8 章讨论了方法签名的有效性规则。

*   [运行时] 名为 `.ctor` 的方法（实例构造函数）必须返回 `void`，并且必须具有默认调用约定。

*   [运行时] 名为 `.cctor` 的方法（类构造函数）必须返回 `void`，不能带有参数，并且必须具有默认调用约定。

*   除非可访问性标志为 `privatescope`，否则不应存在归于同一 `TypeDef` 且具有相同名称和签名的重复记录。

*   [运行时] `RVA` 条目必须为 0 或指向 PE 文件只读节的有效相对虚拟地址。
    *   [运行时] `RVA` 条目为 0 当且仅当：
        *   设置了 `abstract` 标志，或
        *   设置了实现标志 `runtime`，或
        *   设置了实现标志 `internalcall`，或
        *   拥有该方法的类设置了 `import` 标志，或
        *   设置了 `pinvokeimpl` 标志，未设置实现标志 `native` 和 `unmanaged`，并且 `ImplMap` 表包含引用当前 `Method` 记录的一条记录，且该记录包含有效的 ModuleRef 引用。

### Param 表有效性规则

*   `Flags` 条目只能设置枚举 `CorHdr.h` 中的 `CorParamAttr` 所定义的位（有效掩码 `0x3013`）。

*   [运行时] 如果设置了标志 `0x2000`（`pdHasFieldMarshal`），则 `FieldMarshal` 表必须包含一条引用此 `Param` 记录的记录，反之亦然。

*   [运行时] 如果设置了标志 `0x1000`（`pdHasDefault`），则 `Constant` 表必须包含一条引用此 `Param` 记录的记录，反之亦然。

*   [运行时] `Sequence` 条目必须持有一个不大于拥有此 `Param` 记录的方法的必需参数数量的值。

*   如果拥有此 `Param` 记录的方法返回 `void`，则 `Sequence` 条目不得为 0。

*   `Name` 条目必须为 0 或持有对 #Strings 流的有效引用，索引一个非空字符串，其 UTF-8 编码长度不超过 1023 字节。

#### MethodImpl 表有效性规则

*   [运行时] `Class` 条目必须持有指向 `TypeDef` 表的有效索引。

*   [运行时] `MethodDecl` 条目必须索引 `Method` 或 `MemberRef` 表中的一条记录。

*   [运行时] 由 `MethodDecl` 索引的方法必须是虚拟的。

*   [运行时] 由 `MethodDecl` 索引的方法不得是 final 的。

*   [运行时] 如果由 `MethodDecl` 索引的方法的父级不是由 `Class` 索引的 `TypeDef`，则该方法不得是私有的。

*   [运行时] 由 `MethodDecl` 索引的方法的父级不得是 sealed 的。

*   [运行时] 由 `MethodDecl` 和 `MethodBody` 索引的方法的签名必须匹配。

*   [运行时] `MethodBody` 条目必须索引 `Method` 表中的一条记录。

*   [运行时] 由 `MethodBody` 索引的方法必须是虚拟的。

*   [运行时] 由 `MethodBody` 索引的方法的父级必须是由 `Class` 索引的 `TypeDef`。

## 第 11 章

![image](img/frontdot.jpg)

### 泛型类型

泛型类型是在 CLR 2.0 版中引入的，与“普通”（非泛型）类型在一个主要方面有所不同：“普通”类型（即使是抽象的）也是完全定义的，而泛型类型则表示纯粹的抽象——用于生成（或实例化）“普通”类型的模板。泛型类型是纯粹的抽象，因为它们描述的类型不是由其他类型构造的，而是由抽象类型参数或 `类型变量` 构造的。因此，泛型类型有一个或多个类型参数，因而属于 `参数化类型`。您应该已经熟悉 CLR 1.0 和 1.1 版中实现的一种泛型类型——向量（一维、下限为零的数组）。向量本身并不存在——它始终是“某种类型的”向量，例如 32 位整数向量、字符串向量或对象向量，等等。向量（现在仍然）是一种内在的泛型类型，因为它由 CLR 实现，但没有表示为单独的类。

我提到模板并非错误。C++ 模板（参数化类型的另一种代表）可能是最广为人知的泛型编程工具，因此 C++ 模板和泛型（泛型类型和泛型函数，详见第 12 章）扮演着类似的角色。然而，相似之处到此为止，差异开始显现，包括两个最重要的：

*   C++ 模板可以有多种参数（类型参数、整数参数等），而泛型只能有类型参数。例如，你可以定义一个具有特定预设深度的栈模板，但不能定义一个具有特定预设深度的泛型栈。

*   泛型的类型参数可以被约束，这意味着你可以要求某个类型参数满足某些需求，而 C++ 没有语言层面的手段来指定模板参数的约束。

通常，参数化类型的参数集合被称为该类型的 `参数列表`，而用于实例化参数化类型的实际参数集合则称为实例化 `环境`。参数列表可以是同质的（所有参数种类相同，例如都是类型），也可以是异质的。参数列表也可以被约束，意味着对实例化上下文施加某些限制（例如，这个类型实参必须派生自类型 X，或者那个整数实参必须是质数）。因此，.NET 泛型是带有同质受约束参数列表的参数化类型，而 C++ 模板则代表带有异质无约束参数列表的参数化类型。

.NET 中的泛型是由微软研究院（英国剑桥）的 Don Syme 和 Andrew Kennedy 的杰出工作引入的。Don 和 Andrew 在 CLR 1.0 版本发布前不久开始了他们在 .NET 泛型上的工作。通往最终实现的道路漫长且不乏曲折，但从 2.0 版本开始，CLR 拥有了先进且功能完备的泛型支持。

作为构建具体类型的类似模板的抽象，泛型类型并不会改变第 7 章中讨论的 .NET 类型层次结构（参见图 7-1）。更确切地说，泛型类型为类型层次结构增加了一个“泛型”维度：可以存在泛型和非泛型的类、接口和值类型，例如，一个泛型接口与非泛型接口一样，都是接口。

为非泛型类型定义的所有继承（自基类）和实现（接口）概念同样适用于泛型类型。泛型和非泛型类型都只能扩展和实现非泛型类型或泛型类型的实例化，原因显而易见：泛型类型的实例化是真正的类型，可以在任何地方使用，而泛型类型是真正类型的模板，除了实例化之外不能在任何其他地方使用。

### 泛型类型元数据

正如我在第 7 章中提到的那样，非泛型类型元数据围绕类型定义（`TypeDef`）和类型引用（`TypeRef`）的概念进行组织。泛型类型元数据使用了另一个基本概念——类型规范（`TypeSpec`），它代表泛型类型的实例化。

非泛型类型的定义涉及以下信息：

*   被定义类型的完整名称

*   指示该类型应具有的特殊特征的标志

*   该类型所派生的类型

*   该类型实现的接口

*   加载器应如何在内存中布局该类型的对象

*   该类型是否嵌套在另一个类型中——如果是，嵌套在哪个类型中

*   该类型的字段和方法（如果有）位于何处

要定义一个泛型类型，你还需要提供类型参数列表，并定义每个类型参数的约束。

引用泛型类型是一个棘手的问题。严格来说，你不能直接引用一个泛型类型本身；你只能引用泛型类型的一个实例化，除了类型名称和解析范围之外，还要提供类型实参列表。

为了免去你翻回四章之前的麻烦，我重复一下展示参与类型定义和引用的元数据表的图（参见图 11-1）。箭头表示通过元数据令牌进行的跨表引用。

![9781430267614_Fig11-01.jpg](img/9781430267614_Fig11-01.jpg)

图 11-1。参与类型定义和引用的元数据表

图 11-1 下半部分的三个表（`TypeSpec`、`GenericParam` 和 `GenericParamConstraint`）及其关联链接与泛型类型相关，将在本章讨论。

图 11-1 中显示的其余表对于泛型和非泛型类型是通用的，因此我在第 7 章中关于这些表的所有论述对于泛型类型同样适用。这尤其意味着，查看一个 `TypeDef` 或 `TypeRef` 记录时，你无法判断该记录所代表的类型是否是泛型（对于 `TypeDef`，你需要查看 `GenericParam` 表，看它是否包含与该类型关联的泛型参数）。这反过来意味着，类型的泛型性（其类型参数列表，如果有的话）不能用于类型识别，类型识别仍然基于类型的完整名称和解析范围。换句话说，你不能在同一个模块中同时定义类型 `G`（非泛型）和 `G<T>`（带一个类型参数的泛型）。这相当有限制性，可以类比为禁止方法重载（之所以选择这种设计，是因为它允许通过元数据方案的增量更改来引入泛型；另一种选择是彻底改造元数据结构以及 CLR 中识别类型的方式）。

高级语言绕过了这个限制，允许你在同一个模块中定义类型 `G` 和 `G<T>`（以及 `G<T,U>` 等），方法是通过重整（mangling）泛型类型的名称，通常会在类型名称后添加泛型*元数*（类型参数的数量）。例如，VB 和 C# 将类型 `G` 生成为 `G`，将类型 `G<T>` 生成为 ``G`1``，将类型 `G<T,U>` 生成为 ``G`2``，依此类推（现在你可能已经猜到为什么反引号符号在 ILAsm 2.0 中被添加为合法的标识符符号了）。

由于泛型参数只能表示类型，用泛型元数重整类型名称足以模拟“基于泛型的类型重载”。如果你需要处理的是 C++ 模板而非泛型，你可能需要使用更复杂的名称重整方案来反映类型的“泛型签名”。

名称重整的负面副作用（比较轻微）是，泛型类型是以与高级语言代码中指定的名称不同的名称生成的。积极的效果是，你可以通过查看类型名称来识别泛型类型及其元数（然而，这并不适用于嵌套类型，我将在本章后面展示）。

IL 汇编器不会自动进行类型名称重整，而是将其留给程序员或生成 ILAsm 代码的工具（例如编译器）来处理。在示例中，我将遵循 C#/VB 的名称重整约定，但你应该记住这并非强制性要求。

达成一致后，让我们继续讨论特定于泛型类型的元数据表。

### GenericParam 元数据表

`GenericParam` 表包含有关泛型参数的信息。你可能会想为什么需要这个表；如果泛型参数只能是类型，那么它们的数量（泛型类型的元数）就足够了。`GenericParam` 表存在的主要原因是需要能够区分泛型类型和非泛型类型（泛型类型有关联的泛型参数），以及需要能够定义每个泛型参数的约束。

该表中的每条记录有四个条目：

* `Number`（2 字节无符号整数）：泛型类型参数列表中泛型参数的从零开始的序号。
* `Flags`（2 字节位域）：表示对该泛型参数施加的某些种类约束的二进制标志。我将在本章后面的“约束标志”一节中讨论这些标志的值及其代表的约束。
* `Owner`（类型为 `TypeOrMethodDef` 的编码标记）：该泛型参数所属的泛型类型或方法定义的标记。我将在第 12 章中讨论泛型方法。请注意，`TypeRef` 和 `MemberRef`（即使是泛型类型和方法的那些）不会在 `GenericParam` 表中表示其泛型参数；泛型参数及其约束总是与其所有者一起在同一个模块的元数据中定义。这并不意味着你不能从另一个模块引用泛型类型；它仅仅意味着，由于约束是在定义泛型类型时定义的，而 `GenericParam` 的作用是携带这些约束，因此将 `GenericParam` 与类型引用关联起来是没有意义的。
* `Name`（#Strings 流中的偏移量）：泛型参数的名称。此条目可以为零（未命名的参数）。

在优化后的元数据模型中，`GenericParam` 记录必须按其 `Owner` 字段排序。

### GenericParamConstraint 元数据表

`GenericParamConstraint` 元数据表包含对泛型参数施加的继承约束和实现约束。对泛型参数施加的继承约束意味着在泛型实例化中替换该参数的类型必须派生自指定的类型。实现约束意味着替换该参数的类型必须实现指定的接口。

该表中的每条记录有两个条目：

* `Owner`（`GenericParam` 表中的 RID）：描述此约束所属的泛型参数的 `GenericParam` 记录的索引。
* `Constraint`（类型为 `TypeDefOrRef` 的编码标记）：约束类型的标记，可以位于 `TypeDef`、`TypeRef` 或 `TypeSpec` 表中。约束的性质（继承或实现）由约束类型定义：如果是接口，则为实现约束；否则为继承约束。（这让我想起一句海军老格言：“向所有移动的东西敬礼，给所有不移动的东西刷漆。”）由于 CLR 仅支持单继承，因此对于某个特定泛型参数，最多只能有一条 `GenericParamConstraint` 记录的 `Constraint` 条目引用非接口类型。

在优化后的元数据模型中，`GenericParamConstraint` 记录必须按其 `Owner` 字段排序。

### TypeSpec 元数据表

`TypeSpec` 元数据表（你在第 8 章中已经遇到过）表示构造类型——在 1.0 和 1.1 版本中它表示向量和数组，在 2.0 版本中它还表示泛型类型的实例化。`TypeSpec` 表的每条记录只有一个条目：`Signature`（#Blob 流中的偏移量），表示构造类型的签名。第 8 章讨论了向量和数组的签名，我将在本章的“泛型类型实例化”一节中描述泛型类型实例化的签名。

我仍然不明白引入 `TypeSpec` 元数据表（以及 `StandAloneSig` 表）的初衷。这些表只是作为指向 #Blob 流的简单重定向器。更合理的做法是采用与 `mdtString` 标记相同的技巧——将 `mdtTypeSpec` 或 `mdtStandAloneSig` 标记的 RID 部分解释为 #Blob 流中的偏移量。也许是因为对 16MB 偏移量限制（标记的 RID 部分为 24 位宽）的担忧？不过这是我扯远了。

### 约束标志

约束标志描述了施加在泛型参数上、不属于继承或实现性质的约束。表 11-1 描述了 CLR 2.0 版本中定义的约束标志（另请参阅文件 `CorHdr.h` 中的枚举 `CorGenericParamAttr`）：

表 11-1. 约束标志

![Table11-1.jpg](img/Table11-1.jpg)

### 在 ILAsm 中定义泛型类型

定义泛型类型的 ILAsm 语法如下：

```
.class<flags> <dotted_name> < <gen_params> >
                   [ extends<class_ref>]
                   [ implements<class_refs>]
{
      ...
}
```

如你所见，泛型类型定义与非泛型类型定义之间的唯一区别在于存在 `<gen_params>` 子句（用尖括号括起来），例如

```
<gen_params> ::= <gen_param> [, <gen_param>]*
```

其中

```
<gen_param> ::= [<constraint_flags>] [( <constraints> )] <gen_param_name>
```

其中

```
<constraint_flags> ::= +| -| class| valuetype| .ctor
<constraints> ::= <class_ref> [, <class_ref>]*
<gen_param_name> ::= <simple_name>
```

例如，

```
.class public EventHandler`1< - class([mscorlib]System.IAsyncResult) T>
                 extends[mscorlib]System.MulticastDelegate
{
  // T 必须是实现 IAsyncResult 的逆变引用类型
  ...
}
```

指定为约束的类型不能比泛型类型本身具有更低的可见性。其理由显而易见：如果你定义了一个公共泛型类型，并用一个私有类型约束其类型参数，那么如果有人试图在他自己的程序集中实例化你的泛型类型，会发生什么？

# 泛型类型约束

指定为约束的类型可以是非泛型类型（如前例所示）、泛型实例化，甚至是同一类型的其他类型参数的引用。如果你不需要对泛型类型施加任何约束，直接声明为`G`1<T>`即可。不要声明为`G`1<([mscorlib]System.Object) T>`。这非常愚蠢：既然任何类型最终都派生自`System.Object`，那样“约束”泛型参数只会使`GenericParamConstraint`表膨胀并增加类型加载时间。我之所以这么说，是因为我曾见过有人甚至编译器都确实在这样做。

## 引用类型参数

泛型类型的类型参数在类型内部通过`!<name>`或`!<ordinal>`来引用，其中`<name>`是类型参数的名称，`<ordinal>`是参数在类型参数列表中的编号（从零开始）。例如，

```
.class public value Pair`1<T>
{
  .field public!T x
  .field public!0 y    // 字段 x 和 y 具有相同的类型 T
}
```

两种表示法都转换为单一编码类型`{E_T_VAR, <compressed_ordinal>}`，因此前面示例中的字段`x`和`y`都具有签名`{CALLCONV_FIELD, E_T_VAR, <compressed_ordinal>} = {0x06, 0x13, 0x00}`。`<compressed_ordinal>`是类型参数的序号（从零开始的索引），根据表 5-1 给出的公式进行压缩。对于小于 128 的值，该公式生成一个包含该值的单字节，因此在所有合理的用途中，`<compressed_ordinal>`只是一个包含类型参数序号的字节。我尚未见过具有超过 127 个类型参数的泛型类型。

在泛型类型的方法签名中，类型参数的引用方式相同：

```
.class public List`1<T>
{
  .method public void Append(!T val) { ... }
  .method public!T GetLast() { ... }
  ...
}
```

### 泛型类型实例化

泛型类型的实例化涉及两个项目——泛型类型本身和实例化上下文，后者表示替换泛型类型参数的实际类型实参列表。表示泛型实例化的 ILAsm 语法为：

`class<type_name>  <<type> [, <type>]* >`

或

`valuetype<type_name> <<type> [, <type>]* >`

其中 `<type_name>` 是泛型类型的完全限定名称，尖括号中的 `<type>` 序列表示类型实参列表。例如，

```
.field private class List`1< string> nameList
.field private class List`1<[mscorlib]System.Type> typeList
```

在泛型类型实例化的规范中，关键字 `class` 或 `valuetype` 是必需的，因为泛型类型实例化在元数据中由 `TypeSpec` 表示，而这些关键字指示 `ILAsm` 生成 `TypeSpec` 而不是 `TypeRef` 或 `TypeDef`。这是 `ILAsm` 的一般规则，并不仅限于泛型类型实例化。例如，记号 `[mscorlib]System.Type` 翻译为 `TypeRef`，而记号 `class [mscorlib]System.Type` 翻译为一个签名形式为 `{E_T_CLASS, <token>}` 的 `TypeSpec`，其中 `<token>` 是 `[mscorlib]System.Type` 的 `TypeRef` 标记。

表示泛型实例化的 `TypeSpec` 的签名具有以下形式：`{E_T_GENERICINST, E_T_CLASS, <gen_type_token>, <arity>, <arg_token>[, <arg_token>]*}`，其中 `<gen_type_token>` 是表示泛型类型的 `TypeRef` 或 `TypeDef` 标记，`<arity>` 是类型实参的压缩数，`<arg_token>` 序列是表示类型实参（实例化上下文）的 `TypeRef`、`TypeDef` 或 `TypeSpec` 标记（或元素类型代码）序列。例如，泛型实例化 `class List`1<string>` 由一个 `TypeSpec` 表示，其签名为 `{E_T_GENERICINST, E_T_CLASS, <token_of_List`1>, 1, E_T_STRING} = {0x15, 0x12, <token_of_List`1>, 0x01, 0x0E}`。

通常，任何满足约束（如果有）的类型都可以用作泛型实例化的类型实参。但有三个例外：指向某个类型的托管指针、`void`，以及包含对 IL 计算栈引用的值类型（例如 `[mscorlib]System.RuntimeArgumentHandle`）。这三种类型都不适合作为字段类型，这也是它们不允许作为类型实参的主要原因。CLR 不希望你在类 `A<T>` 中声明一个 `T` 类型的字段，然后实例化 `A<void>`。那样会很尴尬。

在泛型类型的作用域内，其类型参数被视为常规类型，因此泛型实例化可以使用这些类型参数作为类型实参：

```
.class public List`1<T>// 泛型类型
{
...
}
.class public Stack`1<T>// 泛型类型
{
  .field private class List`1<!T> stackList// 用宿主泛型类型的参数实例化的泛型类型
...
}
```

因此，在另一个泛型类型作用域内的泛型类型的实例化上下文本身也可以是泛型（类型参数化）。

实例化上下文还可以包含其他泛型类型的实例化，例如

```
.class public StackSet`1<T>
{
  .field private class List`1< class Stack`1<!T>> stackList
...
}
```

说到这里，让我们回到泛型类声明，还有一些未完成的内容。

### 定义泛型类型：继承、实现、约束

之前讨论泛型类型定义时，我故意没有详细阐述类型定义中的重要方面，如继承和接口实现。原因是这些类型的所有方面都可以是泛型实例化。对于泛型类型，所有这些方面（以及泛型参数约束）都被视为位于泛型类型的作用域内，因此它们的实例化上下文可以是参数化的，如下所示：

```
.class public A`2<T,U> extends class B`1<!T>
                        implements class IX`1<!T>, class IY`1<!U>
{
...
}
```

只有泛型类本身的声明才具有类型参数列表；对泛型类型的所有引用只能是泛型实例化。例如，前面示例的以下写法是错误的，因为它假定父类型和实现的接口具有类型参数，而实际上它们是在参数化上下文中的实例化：

```
.class public A`2<T,U> extends B`1<T> implements IX`1<T>, IY`1<U>// 非法
{
...
}
```

同样的规则适用于泛型参数约束的规范。例如，

```
.class public SortedList`1<(class[mscorlib]System.IComparable`1<!T>) T>
                     extends class List`1<!T>
{
...
}
```

这里声明了一个泛型排序列表，其类型参数必须实现自身的接口 `System.IComparable`1`（否则你如何能对列表进行排序？）。

一个重要提示：泛型类型的类型参数在其作用域内确实被视为合法类型，但它们是*不是*实例化。因此，你不能在 `extends` 或 `implements` 子句中使用“裸”类型参数。下面的代码示例是错误的：

```
.class public AnyonesChild`1<T> extends!T// 非法
{
...
}
```

这个限制使得运行时能够在声明时而不是实例化时检查泛型类型的有效性。后一种方式原则上可行，但可能非常昂贵。

同时，你可以使用“裸”类型参数作为其他类型参数的约束。例如，以下声明是完全合法的：

```
.class public ParentChild`2<T, (!T)U>// U 必须是 T 的后代类型
{
...
}
```

### 定义泛型类型：循环依赖

正如你在第 7 章中所知，类型继承和接口实现中的循环依赖是非法的。循环依赖意味着，例如，类 `A` 继承类 `B`，`B` 继承 `C`，`C` 继承 `A`。非泛型类型的循环依赖很容易被 CLR 加载器检测到，它会抛出 `Type Load` 异常并中止加载。

对于泛型类型，循环依赖问题变得更加复杂，因为它们在 `extends` 和 `implements` 子句中使用了带有参数化上下文的实例化，而这些上下文可能包含其他实例化，依此类推。

当加载泛型类型时，加载器在遇到该类型的基类或实现的接口之一是一个泛型实例化时，必须暂停处理该类型，加载该实例化，然后返回加载该类型。这个过程是递归的，如果实例化之间存在相互依赖的循环，可能会导致栈溢出。

例如，以下三个类型声明具有实例化的循环继承依赖：

```
.class public A`1<T> extends class C`1< class B`1<!T>>
{
...
}
.class public B`1<U> extends class A`1< class C`1<!U>>
{
...
}
.class public C`1<V>
{
...
}
```