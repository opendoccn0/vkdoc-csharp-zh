# 值类型与装箱

回顾本章开头的部分，类型可分为值类型和引用类型。简而言之，装箱将值类型转换为引用类型（对象引用），而拆箱则执行相反的操作。你可以将任何值类型装箱并获得一个对象引用，但这并不意味着你可以将任何对象拆箱并得到值类型：在 .NET 类型系统中，每个值类型都有自己的引用类型“外壳”，反之则不成立。至于为什么明明可以从任何包含数据的引用类型中提取数据部分，这又是一个修辞性问题。

当你声明一个值类型变量时，你创建了一个数据结构。当你对这个变量进行装箱时，会创建一个对象（类实例），其数据部分是数据结构的精确位拷贝。然后你可以像处理普通对象一样处理这个实例——例如，你可以将它传递给一个期望对象引用作为参数的方法。需要理解的是，值类型的“原始”实例在装箱后并不会消失，消失的是它的拷贝。而且这个拷贝发生的变化不会反映回原始的值类型实例。这种效应称为装箱值类型的可变性问题。由代码作者负责将可能对装箱后的值类型实例所做的更改传播回原始实例。

当拆箱一个已装箱的值类型时，不涉及实例拷贝。拆箱操作只是生成一个指向该对象数据部分的托管指针。

### 值类型的实例成员

值类型与其他类型一样，可以拥有静态成员和实例成员，包括方法和字段。要访问类的实例成员，你需要提供实例指针（在 C++ 中称为 `this`）。对于值类型，只需使用托管引用作为实例指针。

例如，假设你有一个 `4 字节整数` 类型的变量。（还有比这更平凡的吗？也许只有“更少字节整数”类型能与之相比？）这个值类型在 .NET Framework 类库中被定义为 `[mscorlib]System.Int32`。你可以不必装箱这个变量并获取对 `System.Int32` 类实例的引用，而只需获取对该变量的引用，然后调用该值类型的实例方法，比如 `ToString()`，它会返回该整数的字符串表示形式。

```
...
.locals init(int32J)// 声明变量 J 为值类型
...
ldc.i4 12345
stloc J  // J = 12345
...
ldloca J // 获取指向 J 的托管引用作为实例指针
// 调用此实例的方法
call instance string [mscorlib]System.Int32::ToString()
...
```

值类型可以有虚方法吗？可以。然而，要调用值类型的虚方法，你必须先对该值类型进行装箱。不过需要澄清的是：只有当通过虚表调度（使用 `callvirt` 指令）将虚方法作为虚方法调用时，才需要装箱值类型（方法和方法调用指令将在第 10、12 和 13 章讨论）。如果你使用 `call` 指令将虚方法作为普通实例方法调用，则不需要装箱值类型。这就是为什么在上面的代码片段中，尽管 `ToString()` 是一个虚方法，你在调用它之前无需对变量 `J` 进行装箱。

### 值类型的派生

所有值类型都派生自 `[mscorlib]System.ValueType` 类。不仅如此，任何派生自 `[mscorlib]System.ValueType` 的类型根据定义都是值类型，但有一个重要例外：`[mscorlib]System.Enum` 类，它是所有枚举的父类（将在下一节讨论）。

与 C++ 中结构体可以从另一个结构体派生很常见不同，公共语言运行时对象模型不允许从值类型进行任何派生。所有值类型都必须是密封的。（你可能还以为是我懒得在图 7-1 中绘制从值类型派生的更多分支呢！）至于为什么所有值类型都必须是密封的，恐怕这又是一个修辞性问题。

### 枚举

枚举（也称为枚举类型）是值类型的一个特殊子集。所有枚举都派生自 `[mscorlib]System.Enum` 类，这是唯一派生自 `[mscorlib]System.ValueType` 的引用类型。枚举可能是所有具有一定结构的类型中最原始的，并且针对它们的规则也是最严格的。

与装箱形式下的其他值类型不同，枚举器不显示任何“真正类”的特征。枚举只能包含字段作为成员——不能有方法、属性或事件。枚举不能实现接口；既然枚举不能有方法，实现接口的问题也就无从谈起。

下面是一个简单枚举的示例：

```
.class public enum Color
{
   .field public specialname int32 __value
   .field public static literal valuetype Color Red = int32(1)
   .field public static literal valuetype Color Green = int32(2)
   .field public static literal valuetype Color Blue = int32(3)
}
```

即使在字段方面，枚举也没有任何灵活性：枚举必须恰好有一个实例字段和至少一个静态文本字段。枚举的实例字段表示当前枚举实例的值，并且必须是整数、布尔或字符类型。实例字段的类型就是枚举的基础类型。枚举本身作为值类型，在除装箱之外的所有操作中都可以与其基础类型完全互换。如果某个操作（除装箱外）期望一个布尔变量作为参数，则可以使用基于布尔类型的枚举变量代替，反之亦然。然而，装箱操作始终产生一个装箱后的枚举，而不是装箱后的基础类型。

静态文本字段表示枚举自身的值，并且具有枚举类型。作为枚举的值，这些字段不仅必须是静态的（由类型的所有实例共享），而且还必须是文本——它们表示元数据中定义的常量。文本字段不是真正的字段，因为在枚举被加载和布局时，它们不占用加载器分配的内存。（第 9 章将讨论这一点以及字段的其他方面。）

一般来说，你可以将枚举视为对其基础类型限制到一个预定义的有限值集合（不过 CLR 并不强制执行这种限制）。因此，枚举显然不能有任何特定的布局要求，并且必须设置 `auto` 布局标志。

### 委托

委托是一种特殊的引用类型，其特定用途是表示函数指针。所有委托都派生自 `[mscorlib]System.MulticastDelegate` 类型，而后者又派生自 `[mscorlib]System.Delegate` 类型。委托本身是密封的（就像值类型一样），因此不能从中派生任何类型。

对委托结构的限制与对枚举器结构的限制一样严格。委托没有字段、事件或属性。它们只能有实例方法，要么两个，要么四个，并且这些方法的名称和签名是预定义的。

委托的两个必选方法是实例构造函数（`.ctor`）和 `Invoke`。实例构造函数返回 `void`（与所有实例构造函数一样），并接受两个参数：指向定义被委托方法的类型的对象引用，以及指向被委托的托管方法的函数指针。（关于实例构造函数的详细信息，请参阅第 10 章。）

这就引出一个问题：如果你能直接获取函数指针，为什么还需要委托呢？为什么不直接使用函数指针？你可以这样做，但那样就需要引入函数指针类型的字段或变量来保存这些指针——而函数指针类型被认为存在安全风险（因为指针值在从特定函数获取后可能被修改），并且被视为不可验证的。如果一个模块不可验证，它只能在完全信任模式下从本地驱动器执行，此时所有安全检查都被禁用。另一个缺点是，托管函数指针在调用非托管方法时不能封送为非托管函数指针，而委托却可以。（关于托管与非托管代码互操作的信息，请参阅第 18 章。）

委托首先是函数指针的安全、可验证、类型安全的表示形式，原因在于委托表示形式中的函数指针无法被篡改，因此比函数指针类型更受青睐。此外，委托还能提供其他有用的特性，我稍后会介绍。

第二个必选方法（`Invoke`）必须与被委托方法具有相同的签名。这两个必选方法（`.ctor` 和 `Invoke`）足以让委托用于同步调用——即调用线程被阻塞直到被调用方法返回的常规方法调用。第一个方法（`.ctor`）创建委托实例并将其绑定到被委托方法。`Invoke` 方法用于同步调用被委托方法。

委托也可用于异步调用，此时被调用方法在公共语言运行时为此目的创建的单独线程上执行，且不会阻塞调用线程。为了能够异步调用，委托必须定义另外两个方法：`BeginInvoke` 和 `EndInvoke`。

`BeginInvoke` 是一个线程启动器。它接受被委托方法的所有参数，外加两个额外参数：一个类型为 `[mscorlib]System.AsyncCallback` 的委托，表示调用完成时调用的回调方法；以及一个由你选择、用于指示调用线程最终状态的对象。`BeginInvoke` 返回接口 `[mscorlib]System.IAsyncResult` 的一个实例，该实例携带了你作为最后一个参数传递的对象。请记住，由于接口、委托和对象都是引用类型，当我说“接受一个委托”或“返回一个接口”时，实际指的是引用。

如果你想在调用完成时立即收到通知，必须指定 `AsyncCallback` 委托。相应的回调方法会在异步调用完成时被调用。这种事件驱动技术是响应异步调用完成最广泛使用的方式。

你也可以选择另一种方式来监控异步调用线程的状态：从主线程轮询。`BeginInvoke` 返回的接口具有方法 `bool get_IsCompleted()`，当异步调用完成时返回 `true`。你可以在主线程中不时调用此方法来检查调用是否完成。

# 异步调用与嵌套类

你还可以调用返回接口的另一个方法 `get_AsyncWaitHandle`，它会返回一个等待句柄，即 `[mscorlib]System.Threading.WaitHandle` 类的实例。获得等待句柄后，你可以任意方式监控它（类似于使用 Win32 API `WaitForSingleObject` 和 `WaitForMultipleObjects`）。如果你好奇，可以反汇编 `Mscorlib.dll` 并查看这个类。

如果你选择了轮询技术，可以省略回调函数，并指定 `null` 代替 `System.AsyncCallback` 委托实例。

`EndInvoke` 方法接受 `BeginInvoke` 返回的 `[mscorlib]System.IAsyncResult` 接口作为其唯一参数，并返回 `void`。该方法会等待异步调用完成，从而阻塞调用线程，因此在 `BeginInvoke` 之后立即调用它等同于使用 `Invoke` 进行同步调用。最终必须调用 `EndInvoke` 以清除相应的运行时线程表条目，但应在你知道异步调用已经完成时调用它。

委托的所有四个方法都是虚拟的，其实现由 CLR 自身提供——用户无需编写这些方法的主体。定义委托时，你只需声明这些方法而不提供实现，如下所示：

```
.class public sealed MyDelegate
   extends[mscorlib]System.MulticastDelegate
{
   .method public hidebysig instance
      void .ctor(object MethodsClass,
                 native unsigned int MethodPtr)
         runtime managed{ }

.method public hidebysig virtual instance
      int32Invoke(void*Arg1, void*Arg2)
         runtime managed{ }

.method public hidebysig newslot virtual instance
      class[mscorlib]System.IAsyncResult
         BeginInvoke(void*Arg1, void*Arg2,
                     class[mscorlib]System.AsyncCallback callBkPtr,
                     object) runtime managed{ }

.method public hidebysig newslot virtual instance
      void EndInvoke(class[mscorlib]System.IAsyncResult res )
         runtime managed{ }
}
```

## 嵌套类型

嵌套类型是指定义在其他类型内部的类型（类、接口、值类型）。然而，定义在另一个类型内部并不会使嵌套类型变成类似于成员类或 Java 内部类的东西。嵌套类型与其封闭类型的实例指针（`this`）没有任何关联。当封闭类的实例被创建时，嵌套类并不会自动获得对其封闭类 `this` 指针的访问权。

此外，实例化封闭类并不涉及实例化嵌套在其中的类。嵌套类必须单独实例化。实例化嵌套类不需要封闭类也被实例化。

类型嵌套并非关于成员关系和联合实例化；相反，它完全关乎可见性。正如前面“类属性”中所述，任何嵌套级别的嵌套类型都有其自身特定的可见性标志。当一个类型嵌套在另一个类型中时，嵌套类型的可见性会受到封闭类型可见性的“过滤”。例如，如果一个可见性设为 `nested public` 的类嵌套在一个 `private` 类中，那么这个嵌套类在程序集外部将不可见，尽管它自身声明了可见性。

这种可见性过滤在所有嵌套级别都有效。嵌套类的最终可见性由其自身声明的可见性定义，然后依次受到直接或间接封闭它的所有类的可见性的限制。

嵌套类在 ILAsm 中的定义方式与其他语言相同——即在封闭类声明的词法作用域内声明嵌套类，如下所示：

```
.class public MyNameSpace.Encl {
   ...
   .class nested public Nestd1 {
      ...
      .class nested family Nestd2 {
         ...
      }
   }
}
```

根据此声明，`Nestd2` 类嵌套在 `Nestd1` 类中，而 `Nestd1` 类又嵌套在 `MyNameSpace.Encl` 中，后者本身并非嵌套类。

嵌套类的全名完全不受其外部类名称的影响：无论是命名空间还是外部类的名称，都不会自动成为（也不需要成为）嵌套类全名的一部分。嵌套类的全名在其外部类的作用域内必须唯一，这意味着一个类中不能有两个同名的嵌套类。

由于嵌套类是通过其全名及其外部类（外部类又通过其作用域和全名来标识）来识别的，因此在 ILAsm 中引用嵌套类时，是将外部类引用、嵌套符号 `/`（正斜杠）和嵌套类的全名连接起来，如下所示：

```
<nested_class_ref> ::= <encloser_ref> / <full_type_name>
```

其中

```
<encloser_ref> ::= <nested_class_ref> | <class_ref>
```

而 `<class_ref>` 先前已定义为

```
<class_ref> ::= [<resolution_scope>]<full_type_name>
```

根据这些定义，类 `Nestd1` 和 `Nestd2` 将分别被引用为 `MyNameSpace.Encl/Nestd1` 和 `MyNameSpace.Encl/Nestd1/Nestd2`。嵌套类的名称在其外部类中必须唯一，这与顶级类的全名不同——顶级类的全名在模块内（对于公共类则在程序集内）必须唯一。

与 C# 不同——C# 对所有层级关系不加区分地使用点分隔符，因此 `One.Two.Three` 可能表示“命名空间 `One.Two` 中的类 `Three`”，或“命名空间 `One` 中嵌套在类 `Two` 中的类 `Three`”，甚至“嵌套在类 `One` 中的类 `Two` 的字段 `Three`”——ILAsm 对不同层级使用不同的分隔符：点号（`.`）用于类全名的层级；正斜杠（`/`）表示嵌套层级；而双冒号（`::`）——如“经典”C++ 中一样——表示类与成员的关系。我使用“经典”这个修饰词，是因为 Visual C++ 的*托管*版本在带点的名称中使用双冒号而非点分隔符，因此它出现了与 C# 同样的歧义问题，只不过它不是歧义的 `One.Two.Three`，而是同样歧义的 `One::Two::Three`。这确实是个巨大的差异。

到目前为止，讨论主要集中在“嵌套类不是什么”上。还需要注意另一个重要的否定性事实：嵌套类对其外部类的布局没有任何影响。如果你想声明一个结构的子结构，你必须在外部值类型（结构）内部声明一个嵌套值类型（子结构），然后定义一个子结构类型的字段。

```
.class public value Struct {
   ...
   .class nested public value Substruct {
      ...
   }
   .field public valuetype Struct/Substruct Substr
}
```

现在我需要说一些嵌套类的积极方面。嵌套类的成员可以无条件地访问外部类的所有成员，包括私有成员。在这方面，嵌套关系甚至比继承更强，也比 C++ 中的成员类关系更强——在 C++ 中，成员类不能访问其所属类的私有成员。当然，要访问外部类的实例成员，嵌套类型的成员首先需要获得外部类的实例指针。这种“完全透明”策略是单向的：外部类无法访问嵌套类的私有成员。

嵌套类型可以作为其他不需要嵌套的类型的基类。

```
.class public X {
   ...
   .class nested public Y {
      ...
   }
}
.class public Z extends X/Y {
   ...
}
```

当然，从嵌套类（`Y`）派生的类 `Z` 并不具备访问外部类（`X`）私有成员的任何权限。“完全透明”特权是不可继承的。

嵌套类可以从其外部类派生。在这种情况下，它保留访问外部类私有成员的权限，同时还获得重写外部类虚方法的能力。外部类不能从它的任何嵌套类派生。

![image](img/sq.jpg) `注意` 元数据有效性规则规定，嵌套类必须与其外部类定义在同一个模块中。然而，在 ILAsm 中，定义嵌套类的唯一方法是在外部类的词法作用域内声明它，这意味着即使在 ILAsm 中你试图违反此有效性规则，也是做不到的。

## 类增强

在 ILAsm 中，如同在 Visual Basic 和 C# 中一样，一个类的所有成员、属性和嵌套类均在该类的词法作用域内声明。不过，ILAsm 允许你重新打开一个已经关闭的类作用域，并定义额外的项。

```
.class public X extends Y implements IX,IY {
   ...
}
...
// 稍后在源代码中，可能位于另一个源文件中...
.class X {
   ... // 定义更多项
}
```

这种重新打开类作用域的操作称为*类增强*。一个类可以在整个源代码中被增强任意多次，且增强段可以位于不同的源文件中。以下简单的安全规则管理类增强：

*   类必须在模块内完全定义。换句话说，你不能增强一个定义在其他地方的类。（那岂不是很棒？再见了，安全性；永别了！）

*   类标志、`extends` 子句和 `implements` 子句必须在词法上第一次打开类作用域时完全定义，因为这些属性在增强段中被忽略。

*   任何增强段都不能包含重复的项声明。如果你在一个段中声明了字段 `int32 X`，然后在另一个段中再次声明它，ILAsm 编译器不会认为你指的是同一个字段，而会将其视为在同一类中定义了两个相同的字段，这是不允许的。

*   增强段没有显式编号，类按照源代码中增强段的顺序进行增强。这意味着如果你交换增强段，类项声明的顺序将会改变，这进而可能影响类的布局。

在 ILAsm 1.0 和 1.1 版本中编写程序的一个好策略是使用前向类声明（详见第 1 章）。该策略允许你声明当前模块的*所有*类（包括嵌套类），而不带任何成员和属性，然后在增强段中定义成员和属性。这样，IL 汇编器在引用任何类型之前就能完整了解模块的类型声明结构。当本地声明的类型被引用时，它们都已经定义好，并具有相应的 `TypeDef` 元数据记录。

不过，在 ILAsm 2.0 或更高版本中不再需要前向类声明。在 v2.0+ 中，每当提到一个类（无论是声明还是引用），IL 汇编器都会隐式地声明它。当然，在引用上隐式声明的类只是一个虚拟项——一个占位符。当在源代码中遇到该类的声明（`.class ... { ... }`）时，它会从虚拟项转变为“真正的”类声明。如果解析了所有编译单元后仍有“虚拟项”残留，则编译失败。

### 元数据有效性规则摘要

回忆一下，与类型相关的元数据表（除了与泛型类型相关的表，这些将在第 11 章中讨论）包括 `TypeDef`、`TypeRef`、`InterfaceImpl`、`NestedClass` 和 `ClassLayout`。这些表的记录包含以下条目：

*   `TypeDef` 表包含 `Flags`、`Name`、`Namespace`、`Extends`、`FieldList` 和 `MethodList` 条目。

*   `TypeRef` 表包含 `ResolutionScope`、`Name` 和 `Namespace` 条目。

*   `InterfaceImpl` 表包含 `Class` 和 `Interface` 条目。

*   `NestedClass` 表包含 `NestedClass` 和 `EnclosingClass` 条目。

*   `ClassLayout` 表包含 `PackingSize`、`ClassSize` 和 `Parent` 条目。

#### TypeDef 表有效性规则

*   `Flags` 条目只能设置 `CorHdr.h` 中枚举 `CorTypeAttr` 所定义的位（`tdForwarder` 标志除外，该标志保留用于导出类型，有效性掩码：`0x00173DBF`）。

*   [运行时] `Flags` 条目不能同时设置 `sequential` 和 `explicit` 位。

*   [运行时] `Flags` 条目不能同时设置 `unicode` 和 `autochar` 位。

*   如果在 `Flags` 条目中设置了 `rtspecialname` 标志，则 `Name` 字段必须设置为 `_Deleted*`，反之亦然。

*   [运行时] 如果在 `Flags` 条目中设置了 `0x00040000` 位，则必须有一个 `DeclSecurity` 记录或名为 `SuppressUnmanagedCodeSecurityAttribute` 的自定义属性与该 `TypeDef` 关联，反之亦然。

*   [运行时] 如果在 `Flags` 条目中设置了 `interface` 标志，则也必须设置 `abstract`。

*   [运行时] 如果在 `Flags` 条目中设置了 `interface` 标志，则不得设置 `sealed`。

*   [运行时] 如果在 `Flags` 条目中设置了 `interface` 标志，则该 `TypeDef` 不能有任何实例字段。

*   [运行时] 如果在 `Flags` 条目中设置了 `interface` 标志，则该 `TypeDef` 的所有实例方法都必须是抽象的。

*   [运行时] 非嵌套 `TypeDef` 的可见性标志必须设置为 `private` 或 `public`。

*   [运行时] 如果 `TypeDef` 的可见性标志设置为 `nested public`、`nested private`、`nested family`、`nested assembly`、`nested famorassem` 或 `nested famandassem`，则必须在 `NestedClass` 元数据表的某个记录的 `NestedClass` 条目中引用该 `TypeDef`，反之亦然。

*   `Name` 字段必须引用 #Strings 流中的一个非空字符串。

*   `Name` 和 `Namespace` 条目所引用的字符串总长度不得超过 1023 字节。

*   `TypeDef` 表中不能包含具有相同全名（命名空间加名称）的重复记录，除非该 `TypeDef` 是嵌套的或已删除。

*   [运行时] 对于设置了 `interface` 标志的 `TypeDef` 以及 Mscorlib 程序集中的 `TypeDef System.Object`，其 `Extends` 条目必须为 nil。

*   [运行时] 所有其他 `TypeDef` 的 `Extends` 条目必须持有对 `TypeDef`、`TypeRef` 或 `TypeSpec` 表的有效引用，并且该引用必须指向一个非密封类（不能是接口或值类型）。

*   [运行时] `Extends` 条目不得指向类型自身或其任何派生类型（继承循环）。

*   [运行时] `FieldList` 条目可以为 nil，或持有对 `Field` 表的有效引用。

*   [运行时] `MethodList` 条目可以为 nil，或持有对 `Method` 表的有效引用。

#### 枚举特有的有效性规则

如果该 `TypeDef` 是一个枚举——即如果 `Extends` 条目持有对 `[mscorlib]System.Enum` 类的引用——则适用以下附加规则：

*   [运行时] `Flags` 条目中不得设置 `interface`、`abstract`、`sequential` 和 `explicit` 标志。

*   必须在 `Flags` 条目中设置 `sealed` 标志。

*   该 `TypeDef` 不能有方法、事件或属性。

*   该 `TypeDef` 不能实现任何接口——即不能在 `InterfaceImpl` 表任何记录的 `Class` 条目中被引用。

*   [运行时] 该 `TypeDef` 必须至少有一个整数类型、`bool` 类型或 `char` 类型的实例字段。

*   [运行时] 该 `TypeDef` 的所有静态字段都必须是字面量（literal）。

*   该 `TypeDef` 的静态字段的类型必须是当前 `TypeDef` 自身。

#### TypeRef 表有效性规则

#### InterfaceImpl 表有效性规则

若 `Class` 条目设置为 `nil`，则表示该 `InterfaceImpl` 记录已删除。但如果 `Class` 条目非 `nil`，则适用以下规则：

- [运行时] `Class` 条目必须持有对 `TypeDef` 表的有效引用。

- [运行时] `Interface` 条目必须持有对 `TypeDef` 或 `TypeRef` 表的有效引用。

- 如果 `Interface` 字段引用 `TypeDef` 表，则对应的 `TypeDef` 记录必须在 `Flags` 条目中设置 `interface` 标志。

- 该表不得包含具有相同 `Class` 和 `Interface` 条目的重复记录。

#### NestedClass 表有效性规则

- `NestedClass` 条目必须持有对 `TypeDef` 表的有效引用。

- [运行时] `EnclosingClass` 条目必须持有对 `TypeDef` 表的有效引用，且该引用必须不同于 `NestedClass` 条目所持有的引用。

- 该表不得包含具有相同 `NestedClass` 条目的重复记录。

- 该表不得包含具有相同 `EnclosingClass` 条目以及引用名称匹配的 `TypeDef` 记录的 `NestedClass` 条目的记录。换言之，嵌套类在其外部类中必须具有唯一名称。

- 该表不得包含形成循环嵌套模式的一组记录，例如 A 嵌套在 B 中，B 嵌套在 C 中，C 嵌套在 A 中。

### ClassLayout 表有效性规则

若 `Parent` 条目设置为 `nil`，则表示该 `ClassLayout` 记录已删除。但如果 `Parent` 条目非 `nil`，则适用以下规则：

- `Parent` 条目必须持有对 `TypeDef` 表的有效引用，且被引用的 `TypeDef` 记录必须设置了 `Flags` 位 `explicit` 或 `sequential`，并且不得设置 `interface` 位。

- [运行时] `PackingSize` 条目必须设置为 `0`，或设置为 `1` 到 `128` 范围内 `2` 的幂。

- 该表不得包含具有相同 `Parent` 条目的重复记录。