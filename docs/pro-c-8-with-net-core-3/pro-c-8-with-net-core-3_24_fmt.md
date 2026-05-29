# 17. 类型反射、后期绑定和基于属性的编程

如第 16 章所示，程序集是 .NET Core 世界中的基本部署单元。使用 Visual Studio（以及众多其他 IDE）集成的对象浏览器，你可以检查项目引用的程序集集合中的类型。此外，诸如 `ildasm.exe` 之类的外部工具允许你窥探给定 .NET Core 二进制文件的底层 CIL 代码、类型元数据和程序集清单。除了这种设计时对 .NET Core 程序集的检查之外，你还可以使用 `System.Reflection` 命名空间以*编程方式*获取相同的信息。为此，本章的首要任务是定义反射的作用以及 .NET Core 元数据的必要性。

本章的其余部分将探讨一系列密切相关的话题，所有这些都依赖于反射服务。例如，你将学习 .NET Core 客户端如何利用动态加载和后期绑定来激活它在编译时未知的类型。你还将学习如何通过使用系统提供的和自定义的属性，将自定义元数据插入到你的 .NET Core 程序集中。为了将这些（看似深奥的）话题置于实际背景中，本章最后将演示如何构建几个“可插入对象”，你可以将它们插入到一个可扩展的控制台应用程序中。

## 类型元数据的必要性

使用元数据完整描述类型（类、接口、结构、枚举和委托）的能力是 .NET Core 平台的关键要素。许多 .NET Core 技术（如对象序列化）都要求在运行时能够发现类型的格式。此外，跨语言互操作性、众多编译器服务以及 IDE 的 IntelliSense 功能都依赖于对*类型*的具体描述。

回顾一下，`ildasm.exe` 工具允许你查看程序集的类型元数据。在生成的 `CarLibrary.il` 文件（来自第 16 章）中，导航到 `METAINFO` 部分即可查看 `CarLibrary` 的所有元数据。这里包含一小段示例：

```
// ==== M E T A I N F O ===
// ===========================================================
// ScopeName : CarLibrary.dll
// MVID      : {469494FE-CEB1-4DE0-9D60-EDA067D309EE}
// ===========================================================
// Global functions
// -------------------------------------------------------
//
// Global fields
// -------------------------------------------------------
//
// Global MemberRefs
// -------------------------------------------------------
//
// TypeDef #1 (02000002)
// -------------------------------------------------------
//   TypDefName: CarLibrary.EngineState  (02000002)
//   Flags     : [Public] [AutoLayout] [Class] [Sealed] [AnsiClass]  (00000101)
//   Extends   : 0100000E [TypeRef] System.Enum
//   Field #1 (04000001)
//   -------------------------------------------------------
//     Field Name: value__ (04000001)
//     Flags     : [Public] [SpecialName] [RTSpecialName]  (00000606)
//     CallCnvntn: [FIELD]
//     Field type:  I4
//
```

如你所见，.NET Core 类型元数据非常详细（实际的二进制格式要紧凑得多）。事实上，如果我要列出代表 `CarLibrary.dll` 程序集的整个元数据描述，它将跨越好几页。考虑到这样做会浪费大量纸张，我们只窥探一下 `CarLibrary.dll` 程序集的一些关键元数据描述。

**注意：** 在接下来的几节中，不必过于关注每一条 .NET Core 元数据的确切语法。更重要的是要理解，.NET Core 元数据描述性很强，并且列出了给定代码库中每个内部定义（以及外部引用）的类型。

### 查看 `EngineState` 枚举的（部分）元数据

当前程序集中定义的每个类型都使用 `TypeDef #n` 标记记录（其中 `TypeDef` 是 *type definition* 的缩写）。如果所描述的类型使用了在单独 .NET Core 程序集中定义的类型，则引用的类型使用 `TypeRef #n` 标记记录（其中 `TypeRef` 是 *type reference* 的缩写）。`TypeRef` 标记是指向外部程序集中被引用类型的完整元数据定义的指针（可以这么说）。简而言之，.NET Core 元数据是一组表，清晰地标记了所有类型定义（`TypeDef`）和引用类型（`TypeRef`），所有这些都可以使用 `ildasm.exe` 进行检查。

就 `CarLibrary.dll` 而言，一个 `TypeDef` 是 `CarLibrary.EngineState` 枚举的元数据描述（你的编号可能不同；`TypeDef` 编号基于 C# 编译器处理文件的顺序）。

```
// TypeDef #1 (02000002)
// -------------------------------------------------------
//   TypDefName: CarLibrary.EngineState  (02000002)
//   Flags     : [Public] [AutoLayout] [Class] [Sealed] [AnsiClass]  (00000101)
//   Extends   : 0100000E [TypeRef] System.Enum
//   Field #1 (04000001)
//   -------------------------------------------------------
//     Field Name: value__ (04000001)
//     Flags     : [Public] [SpecialName] [RTSpecialName]  (00000606)
//     CallCnvntn: [FIELD]
//     Field type:  I4
//
//   Field #2 (04000002)
//   -------------------------------------------------------
//     Field Name: EngineAlive (04000002)
//     Flags     : [Public] [Static] [Literal] [HasDefault]  (00008056)
//     DefltValue: (I4) 0
//     CallCnvntn: [FIELD]
//     Field type:  ValueClass CarLibrary.EngineState
//
...
```

这里，`TypDefName` 标记用于建立给定类型的名称，在本例中是自定义的 `CarLibrary.EngineState` 枚举。`Extends` 元数据标记用于记录给定 .NET Core 类型的基类型（在本例中，是引用的类型 `System.Enum`）。枚举的每个字段都使用 `Field #n` 标记标记。为简洁起见，我只列出了部分元数据。

### 查看 `Car` 类型的（部分）元数据

以下是 `Car` 类的部分转储，说明了以下几点：

* 字段如何根据 .NET Core 元数据定义

* 方法如何通过 .NET Core 元数据记录

* 自动属性如何在 .NET Core 元数据中表示

# .NET 元数据结构解析

首先，请注意 `Car` 类元数据标记了该类型的基类（`System.Object`），并包含了描述该类型如何构造的各种标志（例如，`[Public]`、`[Abstract]` 等）。方法（例如 `Car` 的构造函数）根据其参数、返回值和名称进行描述。

注意自动属性如何导致编译器生成一个私有的支持字段（命名为 `<PetName>k__BackingField`）和两个编译器生成的方法（对于读写属性），在本例中命名为 `get_PetName()` 和 `set_PetName()`。最后，实际属性使用 .NET Core 元数据 `Getter`/`Setter` 标记映射到内部的 `get`/`set` 方法。

```
// TypeDef #3 (02000004)
// -------------------------------------------------------
//   TypDefName: CarLibrary.Car  (02000004)
//   Flags     : [Public] [AutoLayout] [Class] [Abstract] [AnsiClass] [BeforeFieldInit]  (00100081)
//   Extends   : 0100000F [TypeRef] System.Object
//   Field #1 (04000009)
//   -------------------------------------------------------
//     Field Name: k__BackingField (04000009)
//     Flags     : [Private]  (00000001)
//     CallCnvntn: [FIELD]
//     Field type:  String
...
Method #1 (06000001)

MethodName: get_PetName (06000001)
Flags      : [Public] [HideBySig] [ReuseSlot] [SpecialName] (00000886)
RVA        : 0x000020d0
ImplFlags  : [IL] [Managed] (00000000)
CallCnvntn: [DEFAULT]
hasThis
ReturnType: String
No arguments.
...
//   Method #2 (06000002)
//   -------------------------------------------------------
//     MethodName: set_PetName (06000002)
//     Flags     : [Public] [HideBySig] [ReuseSlot] [SpecialName]  (00000886)
//     RVA       : 0x00002058
//     ImplFlags : [IL] [Managed]  (00000000)
//     CallCnvntn: [DEFAULT]
//     hasThis
//     ReturnType: Void
//     1 Arguments
//       Argument #1:  String
//     1 Parameters
//       (1) ParamToken : (08000001) Name : value flags: [none] (00000000)
...
//   Property #1 (17000001)
//   -------------------------------------------------------
//     Prop.Name : PetName (17000001)
//     Flags     : [none] (00000000)
//     CallCnvntn: [PROPERTY]
//     hasThis
//     ReturnType: String
//     No arguments.
//     DefltValue:
//     Setter    : (06000002) set_PetName
//     Getter    : (06000001) get_PetName
//     0 Others
...
```

## 检查 `TypeRef`

回顾一下，程序集的元数据不仅会描述内部类型集（`Car`、`EngineState` 等），还会描述内部类型引用的任何外部类型。例如，鉴于 `CarLibrary.dll` 定义了两个枚举，你会找到 `System.Enum` 类型的 `TypeRef` 块，如下所示：

```
// TypeRef #14 (0100000e)
// -------------------------------------------------------
// Token:             0x0100000e
// ResolutionScope:   0x23000001
// TypeRefName:       System.Enum
```

### 记录定义程序集

`CarLibrary.il` 文件还允许你使用 `Assembly` 令牌查看描述程序集本身的 .NET Core 元数据。以下是 `CarLibrary.dll` 清单的部分转储内容：

```
// Assembly
// -------------------------------------------------------
//   Token: 0x20000001
//   Name : CarLibrary
//   Public Key    :
//   Hash Algorithm : 0x00008004
//   Version: 1.0.0.1
//   Major Version: 0x00000001
//   Minor Version: 0x00000000
//   Build Number: 0x00000000
//   Revision Number: 0x00000001
//   Locale: 
//   Flags : [none] (00000000)
```

### 记录引用的程序集

除了 `Assembly` 令牌以及 `TypeDef` 和 `TypeRef` 块集合之外，.NET Core 元数据还使用 `AssemblyRef #n` 令牌来记录每个外部程序集。鉴于每个 .NET Core 程序集都引用了 `System.Runtime` 基类库程序集，你会找到一个用于 `System.Runtime` 程序集的 `AssemblyRef`，如下代码所示：

```
// AssemblyRef #1 (23000001)
// -------------------------------------------------------
//   Token: 0x23000001
//   Public Key or Token: b0 3f 5f 7f 11 d5 0a 3a
//   Name: System.Runtime
//   Version: 4.2.2.0
//   Major Version: 0x00000004
//   Minor Version: 0x00000002
//   Build Number: 0x00000002
//   Revision Number: 0x00000000
//   Locale: 
//   HashValue Blob:
//   Flags: [none] (00000000)
```

### 记录字符串字面量

关于 .NET Core 元数据的最后一个关注点是，代码库中的每个字符串字面量都记录在 `User Strings` 令牌下。

```
// User Strings
// -------------------------------------------------------
// 70000001 : (23) L"CarLibrary Version 2.0!"
// 70000031 : (13) L"Quiet time..."
// 7000004d : (11) L"Jamming {0}"
// 70000065 : (32) L"Eek! Your engine block exploded!"
// 700000a7 : (34) L"Ramming speed! Faster is better..."
```

> **注意**
> 如最后这个元数据列表所示，请始终注意，所有字符串都清晰地记录在程序集元数据中。如果你使用字符串字面量来捕获密码、信用卡号或其他敏感信息，这可能会带来巨大的安全隐患。

你接下来可能会想（最好的情况是）：“我如何在应用程序中利用这些信息？”或者（最坏的情况是）：“我为什么要关心元数据？”为了兼顾这两种观点，请允许我介绍 .NET Core 反射服务。请注意，在接下来的几页中介绍的主题，其用处可能直到本章结尾才会变得清晰。所以请耐心等待。

> **注意**
> 你还会在 `MetaInfo` 部分看到许多 `CustomAttribute` 令牌，它们记录了代码库中应用的特性。你将在本章后面了解 .NET Core 特性的作用。

## 理解反射

在 .NET Core 世界中，*反射* 是运行时类型发现的过程。通过使用反射服务，你可以利用友好的对象模型，以编程方式获取由 `ildasm.exe` 生成的相同元数据信息。例如，通过反射，你可以获取给定 `*.dll` 或 `*.exe` 程序集中包含的所有类型的列表，包括给定类型定义的方法、字段、属性和事件。你还可以动态发现给定类型支持的接口集合、方法的参数以及其他相关细节（基类、命名空间信息、清单数据等）。

与任何命名空间一样，`System.Reflection`（定义在 `System.Runtime.dll` 中）包含许多相关类型。表 17-1 列出了一些你应该熟悉的核心项。

**表 17-1.** `System.Reflection` 命名空间成员示例

| 类型 | 含义 |
| --- | --- |
| `Assembly` | 这个抽象类包含许多成员，允许你加载、调查和操作程序集。 |
| `AssemblyName` | 这个类允许你发现程序集标识背后的许多细节（版本信息、区域性信息等）。 |
| `EventInfo` | 这个抽象类保存给定事件的信息。 |
| `FieldInfo` | 这个抽象类保存给定字段的信息。 |
| `MemberInfo` | 这是为 `EventInfo`、`FieldInfo`、`MethodInfo` 和 `PropertyInfo` 类型定义通用行为的抽象基类。 |
| `MethodInfo` | 这个抽象类包含给定方法的信息。 |
| `Module` | 这个抽象类允许你访问多文件程序集中的给定模块。 |
| `ParameterInfo` | 这个类保存给定参数的信息。 |
| `PropertyInfo` | 这个抽象类保存给定属性的信息。 |

要理解如何利用 `System.Reflection` 命名空间以编程方式读取 .NET Core 元数据，你首先需要了解 `System.Type` 类。

### System.Type 类

`System.Type` 类定义了许多可用于检查类型元数据的成员，其中大量成员返回 `System.Reflection` 命名空间中的类型。例如，`Type.GetMethods()` 返回一个 `MethodInfo` 对象数组，`Type.GetFields()` 返回一个 `FieldInfo` 对象数组，等等。`System.Type` 公开的完整成员集相当庞大；然而，表 17-2 提供了 `System.Type` 支持的成员的部分快照（完整细节请参阅 .NET Core 文档）。

**表 17-2.** `System.Type` 的选定成员

| 成员 | 含义 |
| --- | --- |
| `IsAbstract` `IsArray` `IsClass` `IsCOMObject` `IsEnum` `IsGenericTypeDefinition` `IsGenericParameter` `IsInterface` `IsPrimitive` `IsNestedPrivate` `IsNestedPublic` `IsSealed` `IsValueType` | 这些属性（以及其他属性）允许你发现所引用的 `Type` 的一些基本特征（例如，它是否是抽象实体、数组、嵌套类等）。 |
| `GetConstructors()` `GetEvents()` `GetFields()` `GetInterfaces()` `GetMembers()` `GetMethods()` `GetNestedTypes()` `GetProperties()` | 这些方法（以及其他方法）允许你获取一个数组，表示你感兴趣的项（接口、方法、属性等）。每个方法返回一个相关的数组（例如，`GetFields()` 返回一个 `FieldInfo` 数组，`GetMethods()` 返回一个 `MethodInfo` 数组等）。请注意，这些方法中的每一个都有单数形式（例如，`GetMethod()`、`GetProperty()` 等），允许你按名称检索特定项，而不是获取所有相关项的数组。 |
| `FindMembers()` | 此方法基于搜索条件返回一个 `MemberInfo` 数组。 |
| `GetType()` | 此静态方法根据给定的字符串名称返回一个 `Type` 实例。 |
| `InvokeMember()` | 此方法允许对给定项进行“后期绑定”。你将在本章后面了解后期绑定。 |

### 使用 System.Object.GetType() 获取类型引用

你可以通过多种方式获取 `Type` 类的实例。但是，你不能使用 `new` 关键字直接创建 `Type` 对象，因为 `Type` 是一个抽象类。关于你的第一个选择，回想一下 `System.Object` 定义了一个名为 `GetType()` 的方法，该方法返回一个 `Type` 类的实例，该实例表示当前对象的元数据。

```csharp
// 使用 SportsCar 实例获取类型信息。
SportsCar sc = new SportsCar();
Type t = sc.GetType();
```

显然，这种方法仅在你在编译时知道要反射的类型（本例中为 `SportsCar`）并且当前在内存中有该类型的实例时才有效。鉴于这个限制，应该可以理解，像 `ildasm.exe` 这样的工具不会通过直接为每个类型调用 `System.Object.GetType()` 来获取类型信息，因为 `ildasm.exe` 并非针对你的自定义程序集编译的。

### 使用 `typeof()` 获取类型引用

获取类型信息的另一种方法是使用 C# 的 `typeof` 运算符，如下所示：

```csharp
// 使用 typeof 获取类型。
Type t = typeof(SportsCar);
```

与 `System.Object.GetType()` 不同，`typeof` 运算符的便利之处在于，你无需先创建对象实例即可提取类型信息。但是，你的代码库仍然需要在编译时了解你要检查的类型，因为 `typeof` 期望的是该类型的强类型名称。

### 使用 `System.Type.GetType()` 获取类型引用

要以更灵活的方式获取类型信息，你可以调用 `System.Type` 类的静态 `GetType()` 成员，并指定你要检查的类型的完全限定字符串名称。使用这种方法，你*不*需要在编译时了解你要从中提取元数据的类型，因为 `Type.GetType()` 接受一个无处不在的 `System.String` 实例。

**注意**

当我说调用 `Type.GetType()` 时不需要编译时了解，我指的是该方法可以接受任何字符串值（而不是强类型变量）。当然，你仍然需要以“字符串化”的格式知道类型的名称！

`Type.GetType()` 方法已被重载，允许你指定两个布尔参数，一个控制如果找不到类型是否应抛出异常，另一个建立字符串的大小写敏感性。为了说明，请思考以下内容：

```csharp
// 使用静态 Type.GetType() 方法获取类型信息
// （如果找不到 SportsCar 则不抛出异常，并忽略大小写）。
Type t = Type.GetType("CarLibrary.SportsCar", false, true);
```

在前面的示例中，请注意你传递给 `GetType()` 的字符串没有提及包含该类型的程序集。在这种情况下，假设该类型定义在当前执行的程序集中。但是，当你想要获取外部程序集中某个类型的元数据时，字符串参数的格式是使用该类型的完全限定名称，后跟逗号，再跟包含该类型的程序集的友好名称（不带任何版本信息的程序集名称），如下所示：

```csharp
// 获取外部程序集中某个类型的类型信息。
Type t = Type.GetType("CarLibrary.SportsCar, CarLibrary");
```

此外，要知道传递给 `Type.GetType()` 的字符串可以指定一个加号标记（`+`）来表示一个*嵌套类型*。假设你想要获取一个名为 `JamesBondCar` 的类中嵌套的枚举（`SpyOptions`）的类型信息。为此，你可以编写以下代码：

```csharp
// 获取当前程序集中嵌套枚举的类型信息。
Type t = Type.GetType("CarLibrary.JamesBondCar+SpyOptions");
```

## 构建自定义元数据查看器

# 反射基础与MyTypeViewer示例

为了说明反射的基本过程（以及 `System.Type` 的实用性），让我们创建一个名为 `MyTypeViewer` 的控制台应用程序项目。该程序将显示 `System.Runtime.dll`（回想一下，所有 .NET Core 应用程序都可以自动访问这个核心框架类库）或 `MyTypeViewer` 自身中任何类型的方法、属性、字段和所支持接口的详细信息（以及其他一些关注点）。创建应用程序后，请确保导入 `System.Reflection` 命名空间。

```csharp
// 需要导入此命名空间才能进行任何反射操作！
using System.Reflection;
```

### 反射方法

`Program` 类将被更新，以定义多个静态方法，每个方法都接受一个 `System.Type` 参数并返回 `void`。首先是 `ListMethods()`，它（正如你可能猜到的）会打印传入类型定义的每个方法的名称。请注意 `Type.GetMethods()` 如何返回一个 `System.Reflection.MethodInfo` 对象数组，可以使用标准的 `foreach` 循环对其进行枚举，如下所示：

```csharp
// 显示类型的方法名称。
static void ListMethods(Type t)
{
    Console.WriteLine("***** Methods *****");
    MethodInfo[] mi = t.GetMethods();
    foreach(MethodInfo m in mi)
    {
        Console.WriteLine("->{0}", m.Name);
    }
    Console.WriteLine();
}
```

在这里，我们只是使用 `MethodInfo.Name` 属性打印方法的名称。正如你可能猜到的，`MethodInfo` 有许多其他成员，允许你确定方法是静态的、虚拟的、泛型的还是抽象的。此外，`MethodInfo` 类型允许你获取方法的返回值和参数集。稍后我们将改进 `ListMethods()` 的实现。

如果你愿意，你也可以构建一个合适的 LINQ 查询来枚举每个方法的名称。回顾第 13 章，LINQ to Objects 允许你构建可以应用于内存中对象集合的强类型查询。一个好的经验法则是，每当你发现循环或决策编程逻辑块时，都可以使用相关的 LINQ 查询。例如，你可以像这样重写前面的方法（确保添加 `System.Linq` 的 `using` 指令）：

```csharp
using System.Linq;
static void ListMethods(Type t)
{
    Console.WriteLine("***** Methods *****");
    var methodNames = from n in t.GetMethods() select n.Name;
    foreach (var name in methodNames)
    {
        Console.WriteLine("->{0}", name);
    }
    Console.WriteLine();
}
```

### 反射字段和属性

`ListFields()` 的实现类似。唯一显著的区别是对 `Type.GetFields()` 的调用以及生成的 `FieldInfo` 数组。同样，为了简单起见，我们只使用 LINQ 查询打印每个字段的名称。

```csharp
// 显示类型的字段名称。
static void ListFields(Type t)
{
    Console.WriteLine("***** Fields *****");
    var fieldNames = from f in t.GetFields() select f.Name;
    foreach (var name in fieldNames)
    {
        Console.WriteLine("->{0}", name);
    }
    Console.WriteLine();
}
```

显示类型属性的逻辑类似。

```csharp
// 显示类型的属性名称。
static void ListProps(Type t)
{
    Console.WriteLine("***** Properties *****");
    var propNames = from p in t.GetProperties() select p.Name;
    foreach (var name in propNames)
    {
        Console.WriteLine("->{0}", name);
    }
    Console.WriteLine();
}
```

### 反射已实现的接口

接下来，你将编写一个名为 `ListInterfaces()` 的方法，该方法将打印传入类型所支持的任何接口的名称。这里唯一值得注意的点是，对 `GetInterfaces()` 的调用返回一个 `System.Type` 数组！这应该是有道理的，因为接口确实是类型。

```csharp
// 显示已实现的接口。
static void ListInterfaces(Type t)
{
    Console.WriteLine("***** Interfaces *****");
    var ifaces = from i in t.GetInterfaces() select i;
    foreach(Type i in ifaces)
    {
        Console.WriteLine("->{0}", i.Name);
    }
}
```

**注意**

请注意，`System.Type` 的大部分“get”方法（`GetMethods()`、`GetInterfaces()` 等）都已被重载，以允许你指定 `BindingFlags` 枚举中的值。这提供了对具体搜索内容（例如，仅静态成员、仅公共成员、包含私有成员等）更高级别的控制。详情请查阅文档。

### 显示各类杂项信息

最后但同样重要的一点是，你还有一个辅助方法，它仅用于显示传入类型的各类统计信息（例如指示该类型是否为泛型、基类是什么、是否为密封类等）。

```csharp
// 仅供参考。
static void ListVariousStats(Type t)
{
    Console.WriteLine("***** 各类统计信息 *****");
    Console.WriteLine("基类是: {0}", t.BaseType);
    Console.WriteLine("类型是抽象的吗？ {0}", t.IsAbstract);
    Console.WriteLine("类型是密封的吗？ {0}", t.IsSealed);
    Console.WriteLine("类型是泛型吗？ {0}", t.IsGenericTypeDefinition);
    Console.WriteLine("类型是类类型吗？ {0}", t.IsClass);
    Console.WriteLine();
}
```

### 实现 `Main()`

`Program` 类的 `Main()` 方法会提示用户输入一个类型的完全限定名称。一旦获取到这个字符串数据，就将其传递给 `Type.GetType()` 方法，并将提取出的 `System.Type` 对象传入你的每个辅助方法。这个过程会重复执行，直到用户按下 Q 键终止应用程序。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 欢迎使用 MyTypeViewer *****");
    string typeName = "";
    do
    {
        Console.WriteLine("\n 请输入要评估的类型名称");
        Console.Write("或输入 Q 退出: ");
        // 获取类型名称。
        typeName = Console.ReadLine();
        // 用户想退出吗？
        if (typeName.Equals("Q",StringComparison.OrdinalIgnoreCase))
        {
            break;
        }
        // 尝试显示类型。
        try
        {
            Type t = Type.GetType(typeName);
            Console.WriteLine("");
            ListVariousStats(t);
            ListFields(t);
            ListProps(t);
            ListMethods(t);
            ListInterfaces(t);
        }
        catch
        {
            Console.WriteLine("抱歉，找不到该类型");
        }
    } while (true);
}
```

至此，`MyTypeViewer.exe` 已经准备好进行测试了。例如，运行你的应用程序并输入以下完全限定名称（请注意，你调用 `Type.GetType()` 的方式要求使用区分大小写的字符串名称）：

*   `System.Int32`

*   `System.Collections.ArrayList`

*   `System.Threading.Thread`

*   `System.Void`

*   `System.IO.BinaryWriter`

*   `System.Math`

*   `MyTypeViewer.Program`

例如，以下是输入 `System.Math` 时的部分输出：

# 反射静态类型

如果你在前面的方法中输入 `System.Console`，第一个辅助方法会抛出异常，因为 `t` 的值将为 null。静态类型不能使用 `Type.GetType(typeName)` 方法加载。相反，你必须使用另一种机制，即 `System.Type` 中的 `typeof` 函数。像这样更新程序以处理 `System.Console` 这个特殊情况：

```
Type t = Type.GetType(typeName);
if (t == null && typeName.Equals("System.Console",
StringComparison.OrdinalIgnoreCase))
{
t = typeof(System.Console);
}
```

# 反射泛型类型

当你调用 `Type.GetType()` 来获取泛型类型的元数据描述时，必须使用一种特殊的语法，该语法涉及一个“反引号”字符（`` ` ``），后跟一个表示该类型所支持类型参数数量的数值。例如，如果你想打印出 `System.Collections.Generic.List<T>` 的元数据描述，你需要将以下字符串传入你的应用程序：

```
System.Collections.Generic.List`1
```

这里，你使用了数值 `1`，因为 `List<T>` 只有一个类型参数。然而，如果你想反射 `Dictionary<TKey, TValue>`，则需要提供数值 `2`，如下所示：

```
System.Collections.Generic.Dictionary`2
```

# 反射方法参数和返回值

到目前为止，一切顺利！让我们对当前应用程序做一个小的增强。具体来说，你将更新 `ListMethods()` 辅助函数，使其不仅列出给定方法的名称，还列出返回类型和传入参数的类型。`MethodInfo` 类型为此提供了 `ReturnType` 属性和 `GetParameters()` 方法。在以下修改后的代码中，请注意，你使用一个嵌套的 `foreach` 循环（未使用 LINQ）构建了一个包含每个参数类型和名称的字符串：

```
static void ListMethods(Type t)
{
Console.WriteLine("***** 方法 *****");
MethodInfo[] mi = t.GetMethods();
foreach (MethodInfo m in mi)
{
// 获取返回类型。
string retVal = m.ReturnType.FullName;
string paramInfo = "( ";
// 获取参数。
foreach (ParameterInfo pi in m.GetParameters())
{
paramInfo += string.Format("{0} {1} ", pi.ParameterType, pi.Name);
}
paramInfo += " )";
// 现在显示基本的方法签名。
Console.WriteLine("->{0} {1} {2}", retVal, m.Name, paramInfo);
}
Console.WriteLine();
}
```

如果你现在运行这个更新后的应用程序，你会发现给定类型的方法信息详细得多。如果你输入你的老朋友 `System.Object` 作为程序的输入，将显示以下方法：

```
***** 方法 *****
->System.Type GetType (  )
->System.String ToString (  )
->System.Boolean Equals ( System.Object obj  )
->System.Boolean Equals ( System.Object objA System.Object objB  )
->System.Boolean ReferenceEquals ( System.Object objA System.Object objB  )
->System.Int32 GetHashCode (  )
```

`ListMethods()` 的当前实现很有帮助，因为你可以直接使用 `System.Reflection` 对象模型来调查每个参数和方法的返回类型。作为一个极端的捷径，请注意，所有的 `XXXInfo` 类型（`MethodInfo`、`PropertyInfo`、`EventInfo` 等）都重写了 `ToString()` 方法来显示所请求项的签名。因此，你也可以像下面这样实现 `ListMethods()`（再次使用 LINQ，这里你只是选择所有的 `MethodInfo` 对象，而不仅仅是 `Name` 值）：

```
static void ListMethods(Type t)
{
Console.WriteLine("***** 方法 *****");
var methodNames = from n in t.GetMethods() select n;
foreach (var name in methodNames)
{
Console.WriteLine("->{0}", name);
}
Console.WriteLine();
}
```

有趣的东西，是吧？显然，`System.Reflection` 命名空间和 `System.Type` 类允许你反射一个类型的许多其他方面，超出了 `MyTypeViewer` 当前显示的内容。正如你所期望的，你可以获取一个类型的事件、获取给定成员的泛型参数列表，并收集数十个其他细节。

尽管如此，在这一点上，你已经创建了一个（还算有能力的）对象浏览器。当然，主要的限制是你无法反射当前程序集（`MyTypeViewer`）或始终可访问的 `mscorlib.dll` 之外的内容。这就引出了一个问题：“我如何构建能够加载（并反射）编译时未引用的程序集的应用程序？” 很高兴你问到了。

# 动态加载程序集

有时你需要以编程方式动态加载程序集，即使该程序集未在清单中记录。正式来说，按需加载外部程序集的行为被称为*动态加载*。

`System.Reflection` 定义了一个名为 `Assembly` 的类。通过使用这个类，你可以动态加载程序集，并发现程序集本身的属性。利用 `Assembly` 类型，你可以动态加载程序集，也可以加载位于任意位置的程序集。本质上，`Assembly` 类提供了方法（特别是 `Load()` 和 `LoadFrom()`），允许你以编程方式从磁盘加载程序集。

为了演示动态加载，创建一个名为 `ExternalAssemblyReflector` 的新控制台应用程序项目。你的任务是构建一个 `Main()` 方法，提示输入要动态加载的程序集名称（不含任何扩展名）。你将把 `Assembly` 引用传递给一个名为 `DisplayTypes()` 的辅助方法，该方法将简单地打印出程序集中包含的每个类、接口、结构、枚举和委托的名称。代码简洁明了。

# C# 反射教程

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Reflection;
using System.IO; // 用于 FileNotFoundException 定义。
namespace ExternalAssemblyReflector
{
    class Program
    {
        static void DisplayTypesInAsm(Assembly asm)
        {
            Console.WriteLine("\n***** 程序集中的类型 *****");
            Console.WriteLine("->{0}", asm.FullName);
            Type[] types = asm.GetTypes();
            foreach (Type t in types)
            {
                Console.WriteLine("类型: {0}", t);
            }
            Console.WriteLine("");
        }
        static void Main(string[] args)
        {
            Console.WriteLine("***** 外部程序集查看器 *****");
            string asmName = "";
            Assembly asm = null;
            do
            {
                Console.WriteLine("\n 输入要评估的程序集");
                Console.Write("或输入 Q 退出: ");
                // 获取程序集名称。
                asmName = Console.ReadLine();
                // 用户想退出吗？
                if (asmName.Equals("Q",StringComparison.OrdinalIgnoreCase))
                {
                    break;
                }
                // 尝试加载程序集。
                try
                {
                    asm = Assembly.LoadFrom(asmName);
                    DisplayTypesInAsm(asm);
                }
                catch
                {
                    Console.WriteLine("抱歉，找不到程序集。");
                }
            } while (true);
        }
    }
}
```

如果你想反射 `CarLibrary.dll`，你需要将 `CarLibrary.dll` 二进制文件（来自上一章）复制到 `ExternalAssemblyReflector` 应用程序的 `\bin\Debug\netcoreapp3.1` 目录下才能运行此程序。完成后，你将看到类似如下的输出：

```
***** 外部程序集查看器 *****
输入要评估的程序集
或输入 Q 退出: CarLibrary
***** 程序集中的类型 *****
->CarLibrary, Version=1.0.0.1, Culture=neutral, PublicKeyToken=null
类型: CarLibrary.MyInternalClass
类型: CarLibrary.EngineState
类型: CarLibrary.MusicMedia
类型: CarLibrary.Car
类型: CarLibrary.MiniVan
类型: CarLibrary.SportsCar
```

`LoadFrom` 方法也可以接受要查看的程序集的绝对路径（例如，`C:\MyApp\MyAsm.dll`）。使用此方法，你可以传入控制台应用程序项目的完整路径。因此，如果 `CarLibrary.dll` 位于 `C:\MyCode` 下，你可以输入 `C:\MyCode\CarLibrary`（注意扩展名是可选的）。

### 反射框架程序集

`Assembly.Load()` 方法已被多次重载。其中一个变体允许你指定区域性值（用于本地化程序集），以及版本号和公钥令牌值（用于框架程序集）。统称而言，标识程序集的项目集合称为*显示名称*。显示名称的格式是一个逗号分隔的名称-值对字符串，以程序集的友好名称开头，后跟可选的限定符（可以按任意顺序出现）。以下是需要遵循的模板（可选项目出现在括号中）：

```
名称 (,Version = 主版本.次版本.生成号.修订号) (,Culture = 区域性令牌) (,PublicKeyToken= 公钥令牌)
```

在构造显示名称时，约定 `PublicKeyToken=null` 表示需要绑定和匹配非强名称程序集。此外，`Culture=""` 表示匹配目标机器的默认区域性。示例如下：

```csharp
// 使用默认区域性加载 CarLibrary 的 1.0.0.0 版本。
Assembly a =
Assembly.Load("CarLibrary, Version=1.0.0.0, PublicKeyToken=null, Culture=\"\"");
```

还要注意，`System.Reflection` 命名空间提供了 `AssemblyName` 类型，它允许你在一个方便的对象变量中表示前面的字符串信息。通常，此类与 `System.Version` 一起使用，后者是程序集版本号的面向对象包装器。一旦你建立了显示名称，就可以将其传递给重载的 `Assembly.Load()` 方法，如下所示：

```csharp
// 使用 AssemblyName 定义显示名称。
AssemblyName asmName;
asmName = new AssemblyName();
asmName.Name = "CarLibrary";
Version v = new Version("1.0.0.0");
asmName.Version = v;
Assembly a = Assembly.Load(asmName);
```

要加载框架程序集，`Assembly.Load()` 参数应指定一个 `PublicKeyToken` 值，尽管在 .NET Core 中这不是必需的。例如，假设你有一个名为 `FrameworkAssemblyViewer` 的新控制台应用程序项目，该项目引用了 `Microsoft.EntityFrameworkCore` 包，并且你想要加载它以进行检查。鉴于该程序集中的类型数量相当大，以下应用程序仅使用一个简单的 LINQ 查询打印出公共枚举的名称：

```csharp
using System;
using System.Linq;
using System.Reflection;
public class Program
{
    private static void DisplayInfo(Assembly a)
    {
        Console.WriteLine("***** 关于程序集的信息 *****");
        Console.WriteLine($"程序集名称: {a.GetName().Name}" );
        Console.WriteLine($"程序集版本: {a.GetName().Version}");
        Console.WriteLine($"程序集区域性:
{a.GetName().CultureInfo.DisplayName}");
        Console.WriteLine("\n 以下是公共枚举:");
        // 使用 LINQ 查询查找公共枚举。
        Type[] types = a.GetTypes();
        var publicEnums =
            from pe in types
            where pe.IsEnum && pe.IsPublic
            select pe;
        foreach (var pe in publicEnums)
        {
            Console.WriteLine(pe);
        }
    }
    static void Main(string[] args)
    {
        Console.WriteLine("***** 框架程序集反射器应用 *****\n");
        // 加载 Microsoft.EntityFrameworkCore.dll
        var displayName =
            "Microsoft.EntityFrameworkCore, Version=3.1.3.0, Culture=\"\", PublicKeyToken=adb9793829ddae60";
        Assembly asm = Assembly.Load(displayName);
        DisplayInfo(asm);
        Console.WriteLine("完成！");
        Console.ReadLine();
    }
}
```

至此，你应该了解如何使用 `System.Reflection` 命名空间的一些核心成员在运行时发现元数据。当然，我意识到尽管“很酷”，但在你的工作场所，你可能并不需要经常构建自定义对象浏览器。不过，请记住，反射服务是许多常见编程活动（包括后期绑定）的基础。

## 理解后期绑定

简单来说，*后期绑定*是一种技术，它允许你在运行时创建给定类型的实例并调用其成员，而无需在编译时硬编码其存在信息。当你构建一个应用程序，需要后期绑定到外部程序集中的类型时，你无需设置对该程序集的引用；因此，调用方的清单中不会直接列出该程序集。

## 后期绑定概述

乍一看，后期绑定的价值并不明显。诚然，如果你可以“早期绑定”到一个对象（例如，添加程序集引用并使用 C# `new` 关键字分配类型），你应该选择这样做。原因之一在于，早期绑定允许你在编译时（而非运行时）确定错误。尽管如此，后期绑定在你可能构建的任何可扩展应用程序中都扮演着关键角色。在本章末尾的“构建可扩展应用程序”一节中，你将有机会构建这样一个“可扩展”程序。在此之前，让我们先研究一下 `Activator` 类的作用。

### System.Activator 类

`System.Activator` 类是 .NET Core 后期绑定过程的关键。对于下一个示例，我们只关注 `Activator.CreateInstance()` 方法，它用于通过后期绑定创建类型的实例。该方法已被多次重载，以提供极大的灵活性。`CreateInstance()` 成员最简单的变体接受一个有效的 `Type` 对象，该对象描述了你想在内存中动态分配的实体。

创建一个名为 `LateBindingApp` 的新控制台应用程序项目，并通过 C# `using` 关键字导入 `System.IO` 和 `System.Reflection` 命名空间。现在，按如下方式更新 `Program` 类：

```csharp
// 此程序将加载一个外部库，
// 并使用后期绑定创建一个对象。
public class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 后期绑定乐趣多 *****");
        // 尝试加载 CarLibrary 的本地副本。
        Assembly a = null;
        try
        {
            a = Assembly.LoadFrom("CarLibrary");
        }
        catch(FileNotFoundException ex)
        {
            Console.WriteLine(ex.Message);
            return;
        }
        if(a != null)
        {
            CreateUsingLateBinding(a);
        }
        Console.ReadLine();
    }

    static void CreateUsingLateBinding(Assembly asm)
    {
        try
        {
            // 获取 Minivan 类型的元数据。
            Type miniVan = asm.GetType("CarLibrary.MiniVan");
            // 动态创建一个 Minivan 实例。
            object obj = Activator.CreateInstance(miniVan);
            Console.WriteLine("使用后期绑定创建了一个 {0}！", obj);
        }
        catch(Exception ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}
```

现在，在运行此应用程序之前，你需要手动将 `CarLibrary.dll` 的副本放置到此新应用程序的 `bin\Debug\netcoreapp3.1` 文件夹中。如果你没有做第 16 章的示例，本章的代码示例中有一个 `CarLibrary.dll` 文件的副本。原因是你调用了 `Assembly.LoadFrom`；因此，CLR 只会在客户端文件夹中进行探测。（如果你愿意，也可以输入程序集的路径；不过在此示例中，没有必要这样做。）

**注意：** 对于此示例，不要使用 Visual Studio 添加对 `CarLibrary.dll` 的引用！这会将此库记录到客户端的清单中。后期绑定的全部意义在于，你试图创建一个在编译时未知的对象。

请注意，`Activator.CreateInstance()` 方法返回一个 `System.Object`，而不是强类型的 `MiniVan`。因此，如果你对 `obj` 变量应用点运算符，你将看不到 `MiniVan` 类的任何成员。乍一看，你可能会认为可以通过显式强制转换来解决这个问题，如下所示：

```csharp
// 通过强制转换来访问 MiniVan 的成员？
// 不行！编译器错误！
object obj = (MiniVan)Activator.CreateInstance(minivan);
```

然而，由于你的程序没有添加对 `CarLibrary.dll` 的引用，你不能使用 C# `using` 关键字来导入 `CarLibrary` 命名空间，因此，在强制转换操作中你不能使用 `MiniVan`！请记住，后期绑定的全部意义在于创建那些在编译时未知的对象的实例。鉴于此，你如何调用存储在 `System.Object` 引用中的 `MiniVan` 对象的底层方法呢？答案当然是使用反射。

### 调用无参数的方法

假设你想调用 `MiniVan` 的 `TurboBoost()` 方法。回想一下，此方法会将引擎状态设置为“熄火”并显示一个信息消息框。第一步是使用 `Type.GetMethod()` 获取 `TurboBoost()` 方法的 `MethodInfo` 对象。然后，从得到的 `MethodInfo` 中，你可以使用 `Invoke()` 调用 `MiniVan.TurboBoost`。`MethodInfo.Invoke()` 要求你传入所有要提供给 `MethodInfo` 所表示方法的参数。这些参数由一个 `System.Object` 类型的数组表示（因为给定方法的参数可以是任意数量的不同实体）。

鉴于 `TurboBoost()` 不需要任何参数，你可以直接传递 `null`（意思是“此方法没有参数”）。按如下方式更新你的 `CreateUsingLateBinding()` 方法：

```csharp
static void CreateUsingLateBinding(Assembly asm)
{
    try
    {
        // 获取 Minivan 类型的元数据。
        Type miniVan = asm.GetType("CarLibrary.MiniVan");
        // 动态创建 Minivan。
        object obj = Activator.CreateInstance(miniVan);
        Console.WriteLine($"使用后期绑定创建了一个 {obj}！");
        // 获取 TurboBoost 的信息。
        MethodInfo mi = miniVan.GetMethod("TurboBoost");
        // 调用方法（'null' 表示无参数）。
        mi.Invoke(obj, null);
    }
    catch(Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

此时，你将在控制台中看到引擎爆炸的消息。

### 调用带参数的方法

当你想要使用后期绑定来调用需要参数的方法时，应将参数打包成一个松散类型的 `object` 数组。回想一下，`CarLibrary.dll` 的 2.0.0.0 版本在 `Car` 类中定义了以下方法：

```csharp
public void TurnOnRadio(bool musicOn, MusicMedia mm)
{
    public void TurnOnRadio(bool musicOn, MusicMedia mm)
    => MessageBox.Show(musicOn ? $"正在播放 {mm}" : "安静时间...");
}
```

此方法接受两个参数：一个布尔值，表示汽车的音乐系统是否应打开或关闭；一个枚举，表示音乐播放器的类型。回想一下，这个枚举的结构如下：

```csharp
public enum MusicMedia
{
    musicCd,    // 0
    musicTape,  // 1
    musicRadio, // 2
    musicMp3    // 3
}
```

以下是 `Program` 类的一个新方法，它调用了 `TurnOnRadio()`。请注意，你正在使用 `MusicMedia` 枚举的底层数值来指定一个“收音机”媒体播放器。

```csharp
static void InvokeMethodWithArgsUsingLateBinding(Assembly asm)
{
    try
    {
        // 首先，获取跑车的元数据描述。
        Type sport = asm.GetType("CarLibrary.SportsCar");
        // 现在，创建跑车。
        object obj = Activator.CreateInstance(sport);
        // 使用参数调用 TurnOnRadio()。
        MethodInfo mi = sport.GetMethod("TurnOnRadio");
        mi.Invoke(obj, new object[] { true, 2 });
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

理想情况下，此时你应该能够看到反射、动态加载和后期绑定之间的关系。可以肯定的是，反射 API 提供了比这里所涵盖的更多功能，但如果你有兴趣，你应该已经具备了深入探究的良好基础。

再次强调，你可能仍然想知道在你的应用程序中究竟*何时*应该使用这些技术。本章的结论应该会阐明这个问题；然而，接下来要探讨的主题是 .NET Core 特性的作用。

# 理解 .NET 属性的作用

正如本章开头所述，.NET Core 编译器的作用之一是为所有定义和引用的类型生成元数据描述。除了程序集中包含的这些标准元数据之外，.NET Core 平台还提供了一种方法，允许程序员使用*属性*将额外的元数据嵌入到程序集中。简而言之，属性不过是可应用于给定类型（类、接口、结构等）、成员（属性、方法等）、程序集或模块的代码注解。

.NET Core 属性是扩展了抽象 `System.Attribute` 基类的类类型。在探索 .NET Core 命名空间时，你会发现许多可以在应用程序中使用的预定义属性。此外，你也可以通过创建从 `Attribute` 派生的新类型来构建自定义属性，以进一步限定类型的行为。

.NET Core 基类库在不同的命名空间中提供了许多属性。表 17-3 列出了部分预定义属性——但*绝对*不是全部。

**表 17-3.** 预定义属性小样本

| 属性 | 含义 |
| --- | --- |
| `[CLSCompliant]` | 强制被注解的项符合公共语言规范（CLS）的规则。请记住，符合 CLS 的类型保证可以在所有 .NET Core 编程语言中无缝使用。 |
| `[DllImport]` | 允许 .NET Core 代码调用任何基于非托管 C 或 C++ 的代码库，包括底层操作系统的 API。 |
| `[Obsolete]` | 标记已弃用的类型或成员。如果其他程序员尝试使用此类项，他们将收到编译器警告，描述其错误所在。 |
| `[Serializable]` | 将类或结构标记为“可序列化”，意味着它能够将其当前状态持久化到流中。 |
| `[NonSerialized]` | 指定类或结构中的某个字段在序列化过程中不应被持久化。 |

需要理解的是，当你在代码中应用属性时，嵌入的元数据基本上是没用的，除非有其他软件显式地反射这些信息。如果不是这种情况，嵌入在程序集中的元数据片段将被忽略，并且完全无害。

## 属性消费者

正如你所料，.NET Core 框架附带了大量确实在寻找各种属性的实用工具。C# 编译器（`csc.exe`）本身已被预先编程，以便在编译周期中发现各种属性的存在。例如，如果 C# 编译器遇到 `[CLSCompliant]` 属性，它会自动检查被注解的项，以确保其只公开符合 CLS 的构造。再举一个例子，如果 C# 编译器发现一个带有 `[Obsolete]` 属性的项，它会在 Visual Studio 错误列表窗口中显示编译器警告。

除了开发工具之外，.NET Core 基类库中的许多方法也被预先编程，以反射特定的属性。例如，如果你想将对象的状态持久化到文件中，你只需用 `[Serializable]` 属性注解你的类或结构。如果 `BinaryFormatter` 类的 `Serialize()` 方法遇到此属性，该对象就会自动以紧凑的二进制格式持久化到文件中。

最后，你可以构建应用程序，使其被编程为反射你自己的自定义属性，以及 .NET Core 基类库中的任何属性。通过这样做，你基本上可以创建一组被特定程序集理解的“关键字”。

## 在 C# 中应用属性

为了说明在 C# 中应用属性的过程，创建一个名为 `ApplyingAttributes` 的新控制台应用程序项目。假设你想构建一个名为 `Motorcycle` 的类，该类可以以二进制格式持久化。为此，只需将 `[Serializable]` 属性应用于类定义。如果你有一个不应被持久化的字段，可以应用 `[NonSerialized]` 属性。

```
// 此类可以保存到磁盘。
[Serializable]
public class Motorcycle
{
    // 但是，此字段不会被持久化。
    [NonSerialized]
    float weightOfCurrentPassengers;
    // 这些字段仍然是可序列化的。
    bool hasRadioSystem;
    bool hasHeadSet;
    bool hasSissyBar;
}
```

`注意`

一个属性应用于“紧随其后的”项。例如，`Motorcycle` 类中唯一不可序列化的字段是 `weightOfCurrentPassengers`。其余字段是可序列化的，因为整个类已被 `[Serializable]` 注解。

此时，不必关心对象序列化的实际过程（第 20 章将详细讨论）。只需注意，当你想应用一个属性时，属性的名称被放在方括号之间。

一旦此类被编译，你可以使用 `ildasm.exe` 查看额外的元数据。

```
// TypeDef #1 (02000002)
// -------------------------------------------------------
//  TypDefName: ApplyingAttributes.Motorcycle  (02000002)
//  Flags     : [Public] [AutoLayout] [Class] [Serializable] [AnsiClass] [BeforeFieldInit]  (00102001)
//  Extends   : 0100000C [TypeRef] System.Object
//  Field #1 (04000001)
//  -------------------------------------------------------
//   Field Name: weightOfCurrentPassengers (04000001)
//   Flags     : [Private] [NotSerialized]  (00000081)
//   CallCnvntn: [FIELD]
//   Field type:  R4
```

正如你可能猜到的，单个项可以被多个属性注解。假设你有一个遗留的 C# 类类型（`HorseAndBuggy`），它被标记为可序列化，但现在被认为已过时，不适合当前开发。与其从代码库中删除该类定义（并冒着破坏现有软件的风险），不如用 `[Obsolete]` 属性标记该类。要将多个属性应用于单个项，只需使用逗号分隔的列表，如下所示：

```
[Serializable, Obsolete("使用其他车辆！")]
public class HorseAndBuggy
{
    // ...
}
```

或者，你也可以通过堆叠每个属性来将多个属性应用于单个项，如下所示（最终结果相同）：

```
[Serializable]
[Obsolete("使用其他车辆！")]
public class HorseAndBuggy
{
    // ...
}
```

## C# 属性简写表示法

如果你查阅过 .NET Core 文档，可能会注意到 `[Obsolete]` 属性的实际类名是 `ObsoleteAttribute`，而不是 `Obsolete`。按照命名约定，所有 .NET Core 属性（包括你自己创建的自定义属性）都以 `Attribute` 标记作为后缀。然而，为了简化应用属性的过程，C# 语言不要求你输入 `Attribute` 后缀。鉴于此，以下 `HorseAndBuggy` 类型的迭代与之前的完全相同（只是多敲了几个键）：

```
[SerializableAttribute]
[ObsoleteAttribute("使用其他车辆！")]
public class HorseAndBuggy
{
    // ...
}
```

请注意，这是 C# 提供的一种便利。并非所有 .NET Core 语言都支持这种属性简写语法。

### 为特性指定构造函数参数

请注意，`[Obsolete]` 特性能够接受看似构造函数参数的内容。如果你在代码编辑器中右键单击 `[Obsolete]` 项并选择“转到定义”菜单选项来查看其正式定义，你会发现该类确实提供了一个接收 `System.String` 的构造函数。

```
public sealed class ObsoleteAttribute : Attribute
{
public ObsoleteAttribute(string message, bool error);
public ObsoleteAttribute(string message);
public ObsoleteAttribute();
public bool IsError { get; }
public string? Message { get; }
}
```

需要理解的是，当你为特性提供构造函数参数时，该特性*不会*立即分配到内存中，直到这些参数被另一个类型或外部工具通过反射获取。在特性级别定义的字符串数据只是作为元数据片段存储在程序集中。

## Obsolete 特性实战

现在 `HorseAndBuggy` 已被标记为过时，如果你尝试分配该类型的一个实例：

```
static void Main(string[] args)
{
HorseAndBuggy mule = new HorseAndBuggy();
}
```

你会发现编译器会发出一个警告。该警告具体为 `CS0618`，并且消息中包含传入特性的信息：

```
'HorseAndBuggy' is obsolete: 'Use another vehicle!'
```

Visual Basic 也通过 IntelliSense 提供帮助，其信息来源于反射。图 17-1 展示了 `Obsolete` 特性在 Visual Studio 中的效果：

![../images/340876_9_En_17_Chapter/340876_9_En_17_Fig1_HTML.jpg](img/340876_9_En_17_Fig1_HTML.jpg)

图 17-1. Visual Studio 中特性的实际应用

理想情况下，至此你应该理解关于 .NET Core 特性的以下关键点：

- 特性是派生自 `System.Attribute` 的类。

- 特性会生成嵌入的元数据。

- 特性在未被其他代理通过反射获取之前基本无用。

- 在 C# 中，特性通过方括号应用。

接下来，让我们探讨如何构建自己的自定义特性，以及如何编写自定义软件来反射嵌入的元数据。

## 构建自定义特性

构建自定义特性的第一步是创建一个派生自 `System.Attribute` 的新类。延续本书贯穿始终的汽车主题，假设你创建了一个名为 `AttributedCarLibrary` 的新 C# 类库项目（将解决方案命名为 `FunWithAttributes`）。

注意

如果你不熟悉如何更改解决方案名称，本章后面会介绍。

该程序集将定义若干车辆，每辆车都使用一个名为 `VehicleDescriptionAttribute` 的自定义特性进行描述，如下所示：

```
// 一个自定义特性。
public sealed class VehicleDescriptionAttribute : System.Attribute
{
    public string Description { get; set; }
    public VehicleDescriptionAttribute(string description)
        => Description = description;
    public VehicleDescriptionAttribute(){ }
}
```

如你所见，`VehicleDescriptionAttribute` 维护了一段字符串数据，并通过自动属性（`Description`）进行操作。除了该类派生自 `System.Attribute` 之外，这个类定义并无特别之处。

注意

出于安全原因，.NET 最佳实践建议将所有自定义特性设计为密封类。实际上，Visual Studio 提供了一个名为 `Attribute` 的代码片段，它会将一个新的 `System.Attribute` 派生类放入你的代码窗口。你可以通过键入代码片段名称并按 Tab 键来展开任何代码片段。

### 应用自定义特性

鉴于 `VehicleDescriptionAttribute` 派生自 `System.Attribute`，你现在可以根据需要为车辆添加注解。为了测试，将以下类定义添加到你的新类库中：

```
// 为简化起见，所有类放在一个文件中
// 使用“命名属性”分配描述。
[Serializable]
[VehicleDescription(Description = "My rocking Harley")]
public class Motorcycle
{
}
[Serializable]
[Obsolete ("Use another vehicle!")]
[VehicleDescription("The old gray mare, she ain't what she used to be...")]
public class HorseAndBuggy
{
}
[VehicleDescription("A very long, slow, but feature-rich auto")]
public class Winnebago
{
}
```

### 命名属性语法

请注意，`Motorcycle` 的描述是通过一种称为*命名属性*的新特性语法分配的。在第一个 `[VehicleDescription]` 特性的构造函数中，你通过使用 `Description` 属性设置了底层字符串数据。如果该特性被外部代理通过反射获取，该值会被传入 `Description` 属性（仅当特性提供了可写的 .NET Core 属性时，命名属性语法才合法）。

相比之下，`HorseAndBuggy` 和 `Winnebago` 类型没有使用命名属性语法，而是通过自定义构造函数直接传递字符串数据。无论如何，一旦你编译了 `AttributedCarLibrary` 程序集，就可以使用 `ildasm.exe` 查看注入到类型中的元数据描述。例如，以下展示了 `Winnebago` 类的嵌入描述：

```
// CustomAttribute #1 (0c000010)
// -------------------------------------------------------
//   CustomAttribute Type: 06000008
//   CustomAttributeName: AttributedCarLibrary.VehicleDescriptionAttribute :: instance void .ctor(class System.String)
//   Length: 45
//   Value : 01 00 28 41 20 76 65 72  79 20 6c 6f 6e 67 2c 20 >  (A very long, slow, but featuree-rich auto     <
//   ctor args: ("A very long, slow, but feature-rich auto")
```

### 限制特性使用范围

默认情况下，自定义特性可以应用于代码的几乎任何方面（方法、类、属性等）。因此，如果合理，你可以使用 `VehicleDescription` 来限定方法、属性或字段（以及其他方面）。

```
[VehicleDescription("A very long, slow, but feature-rich auto")]
public class Winnebago
{
    [VehicleDescription("My rocking CD player")]
    public void PlayMusic(bool On)
    {
        ...
    }
}
```

在某些情况下，这正是你所需的行为。但在其他情况下，你可能希望构建一个只能应用于选定代码元素的自定义特性。如果你想限制自定义特性的作用范围，则需要在自定义特性的定义上应用 `[AttributeUsage]` 特性。`[AttributeUsage]` 特性允许你提供 `AttributeTargets` 枚举中的任意值组合（通过 `OR` 运算），如下所示：

```
// 此枚举定义了特性的可能目标。
public enum AttributeTargets
{
    All, Assembly, Class, Constructor,
    Delegate, Enum, Event, Field, GenericParameter,
    Interface, Method, Module, Parameter,
    Property, ReturnValue, Struct
}
```

此外，`[AttributeUsage]` 还允许你通过可选的命名属性（`AllowMultiple`）指定该特性是否可以多次应用于同一项（默认值为 `false`）。同样，`[AttributeUsage]` 允许你通过 `Inherited` 命名属性（默认值为 `true`）确定派生类是否应继承该特性。

为了规定 `[VehicleDescription]` 特性只能应用于类或结构一次，你可以按如下方式更新 `VehicleDescriptionAttribute` 的定义：

```
// 这次，我们使用 AttributeUsage 特性
// 来注解我们的自定义特性。
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Struct, Inherited = false)]
public sealed class VehicleDescriptionAttribute : System.Attribute
{
    ...
}
```

这样一来，如果开发者尝试将 `[VehicleDescription]` 特性应用于类或结构之外的任何内容，编译器将发出编译时错误。

## 程序集级别特性

也可以使用 `[assembly:]` 标记将特性应用于给定程序集中的所有类型。例如，假设你想确保程序集中定义的每个公共类型的每个公共成员都符合 CLS 规范。为此，只需在任何 C# 源代码文件的顶部添加以下程序集级别特性即可。请注意，所有程序集或模块级别的特性都必须列在任何命名空间作用域之外！我建议在你的项目中添加一个名为 `AssemblyAttributes.cs`（而不是 `AssemblyInfo.cs`，因为后者是自动生成的）的新文件，并将你的程序集级别特性放在其中。

> **注意**
> 使用单独的文件并没有技术上的原因，纯粹是为了代码的可维护性。将所有程序集特性放在一个单独的文件中，可以非常清楚地表明你的项目使用了程序集级别特性以及它们的位置。

如果你要向项目中添加程序集或模块级别的特性，以下是推荐的一种文件布局：

```
// 首先列出 "using" 语句。
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
// 现在列出任何程序集或模块级别的特性。
// 对此程序集中的所有公共类型强制执行 CLS 合规性。
[assembly: CLSCompliant(true)]
```

如果你现在添加一段不符合 CLS 规范的代码（例如公开的无符号数据），编译器将会发出警告：

```
// Ulong 类型与 CLS 不兼容。
public class Winnebago
{
    public ulong notCompliant;
}
```

> **注意**
> .NET Core 有两个重大变化。第一个是 `AssemblyInfo.cs` 文件现在从项目属性自动生成，不建议进行自定义。第二个（且密切相关的）变化是，许多以前的程序集级别特性（`Version`、`Company` 等）已被项目文件中的属性所取代。

### 使用项目文件处理程序集特性

如第 16 章中关于 `InternalsVisibleToAttribute` 所示，程序集特性也可以添加到项目文件中。但有一个限制，即只有单个字符串参数的特性才能以这种方式使用。这对于可以在项目属性的“包”选项卡中设置的所有属性都是如此。

> **注意**
> 在撰写本文时，MSBuild GitHub 仓库中正在积极讨论关于增加对非字符串参数支持的功能。这将使得 `CLSCompliant` 特性能够通过项目文件而不是 `*.cs` 文件来添加。

继续操作，在解决方案资源管理器中右键单击项目，选择“属性”，然后单击“包”，设置一些属性（例如 `Authors`、`Description`）。另外，像你在第 16 章中所做的那样，添加 `InternalsVisibleToAttribute`。你的项目文件现在看起来像这样：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <Authors>Philip Japikse</Authors>
    <Description>This is a sample car library</Description>
    <AssemblyName>AttributedCarLibrary</AssemblyName>
  </PropertyGroup>
  <ItemGroup>
    <InternalsVisibleTo Include="CSharpCarClient" />
  </ItemGroup>
</Project>
```

编译项目后，导航到 `\obj\Debug\netcoreapp3.1` 目录，查找 `AttributedCarLibrary.AssemblyInfo.cs` 文件。打开它，你会看到这些属性以特性的形式存在（不幸的是，这种格式不太易读）：

```
using System;
using System.Reflection;
[assembly: System.Runtime.CompilerServices.InternalsVisibleToAttribute("CSharpCarClient")]
[assembly: System.Reflection.AssemblyCompanyAttribute("Philip Japikse")]
[assembly: System.Reflection.AssemblyConfigurationAttribute("Debug")]
[assembly: System.Reflection.AssemblyDescriptionAttribute("This is a sample car library")]
[assembly: System.Reflection.AssemblyFileVersionAttribute("1.0.0.0")]
[assembly: System.Reflection.AssemblyInformationalVersionAttribute("1.0.0")]
[assembly: System.Reflection.AssemblyProductAttribute("AttributedCarLibrary")]
[assembly: System.Reflection.AssemblyTitleAttribute("AttributedCarLibrary")]
[assembly: System.Reflection.AssemblyVersionAttribute("1.0.0.0")]
```

关于程序集特性的最后一点说明：如果你想自己管理这个过程，可以关闭 `AssemblyInfo.cs` 类的生成。

## 使用早期绑定反射特性

请记住，特性只有在另一段软件反射其值时才真正有用。一旦发现某个给定的特性，该软件就可以采取任何必要的行动。现在，像任何应用程序一样，这段“另一段软件”可以使用早期绑定或后期绑定来发现自定义特性的存在。如果你想使用早期绑定，则需要客户端应用程序在编译时拥有所讨论特性（此处为 `VehicleDescriptionAttribute`）的定义。鉴于 `AttributedCarLibrary` 程序集已将此自定义特性定义为公共类，早期绑定是最佳选择。

为了说明反射自定义特性的过程，在解决方案中添加一个名为 `VehicleDescriptionAttributeReader` 的新 C# 控制台应用程序项目。接下来，添加对 `AttributedCarLibrary` 项目的引用，并将新的控制台应用程序设置为 Visual Studio 中的启动项目（在解决方案资源管理器中右键单击项目，选择“设为启动项目”）。最后，使用以下代码更新你的初始 `*.cs` 文件：

```
using System;
using AttributedCarLibrary;

namespace VehicleDescriptionAttributeReader
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***** VehicleDescriptionAttribute 的值 *****\n");
            ReflectOnAttributesUsingEarlyBinding();
            Console.ReadLine();
        }

        private static void ReflectOnAttributesUsingEarlyBinding()
        {
            // 获取表示 Winnebago 的 Type。
            Type t = typeof(Winnebago);
            // 获取 Winnebago 上的所有特性。
            object[] customAtts = t.GetCustomAttributes(false);
            // 打印描述。
            foreach (VehicleDescriptionAttribute v in customAtts)
            {
                Console.WriteLine("-> {0}\n", v.Description);
            }
        }
    }
}
```

`Type.GetCustomAttributes()` 方法返回一个对象数组，该数组表示应用于由 `Type` 表示的成员的所有特性（布尔参数控制搜索是否应沿继承链向上扩展）。一旦获得特性列表，就遍历每个 `VehicleDescriptionAttribute` 类，并打印出通过 `Description` 属性获取的值。

## 使用后期绑定反射特性

前面的示例使用早期绑定来打印 `Winnebago` 类型的车辆描述数据。之所以可行，是因为 `VehicleDescriptionAttribute` 类类型在 `AttributedCarLibrary` 程序集中被定义为公共成员。也可以利用动态加载和后期绑定来反射特性。

在解决方案中添加一个名为 `VehicleDescriptionAttributeReaderLateBinding` 的新项目，将其设置为启动项目，并将 `AttributedCarLibrary.dll` 复制到项目的 `\bin\Debug\netcoreapp3.1` 目录中。现在，按如下方式更新你的 `Program` 类：

```csharp
using System;
using System.Reflection;
namespace VehicleDescriptionAttributeReaderLateBinding
{
class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** VehicleDescriptionAttribute 的值 *****\n");
ReflectAttributesUsingLateBinding();
Console.ReadLine();
}
private static void ReflectAttributesUsingLateBinding()
{
try
{
// 加载 AttributedCarLibrary 的本地副本。
Assembly asm =
Assembly.LoadFrom("AttributedCarLibrary");
// 获取 VehicleDescriptionAttribute 的类型信息。
Type vehicleDesc = asm.GetType(
"AttributedCarLibrary.VehicleDescriptionAttribute");
// 获取 Description 属性的类型信息。
PropertyInfo propDesc =
vehicleDesc.GetProperty("Description");
// 获取程序集中的所有类型。
Type[] types = asm.GetTypes();
// 遍历每个类型并获取任何 VehicleDescriptionAttributes。
foreach (Type t in types)
{
object[] objs =
t.GetCustomAttributes(vehicleDesc, false);
// 遍历每个 VehicleDescriptionAttribute 并使用后期绑定打印描述。
foreach (object o in objs)
{
Console.WriteLine("-> {0}: {1}\n", t.Name,
propDesc.GetValue(o, null));
}
}
}
catch (Exception ex)
{
Console.WriteLine(ex.Message);
}
}
}
}
```

如果你能跟上本章中的示例，这段代码应该（或多或少）不言自明。唯一值得注意的地方是使用了 `PropertyInfo.GetValue()` 方法，该方法用于触发属性的访问器。以下是当前示例的输出：

```
***** VehicleDescriptionAttribute 的值 *****
-> Motorcycle: My rocking Harley
-> HorseAndBuggy: The old gray mare, she ain't what she used to be...
-> Winnebago: A very long, slow, but feature-rich auto
```

## 正确看待反射、后期绑定和自定义特性

尽管你已经看到了大量实际应用这些技术的示例，但你可能仍然想知道在程序中何时使用反射、动态加载、后期绑定和自定义特性。可以肯定的是，这些主题在编程中可能显得有些学术化（根据你的观点，这可能是好事也可能是坏事）。为了将这些主题映射到实际场景中，你需要一个可靠的示例。假设你正在一个编程团队中，该团队正在构建一个具有以下要求的应用程序：

- 产品必须能够通过使用额外的第三方工具进行扩展。

*可扩展*到底是什么意思？好吧，考虑一下 Visual Studio IDE。在开发此应用程序时，代码库中插入了各种“钩子”，以允许其他软件供应商将自定义模块“卡入”（或插入）到 IDE 中。显然，Visual Studio 开发团队无法设置对尚未开发的外部 .NET 程序集的引用（因此无法进行早期绑定），那么应用程序究竟如何提供所需的钩子呢？以下是解决此问题的一种可能方法：

1. 首先，可扩展的应用程序必须提供某种输入机制，以允许用户指定要插入的模块（例如对话框或命令行标志）。这需要*动态加载*。

2. 其次，可扩展的应用程序必须能够确定模块是否支持正确的功能（例如一组必需的接口）以插入到环境中。这需要*反射*。

3. 最后，可扩展的应用程序必须获取对所需基础设施（例如一组接口类型）的引用，并调用成员以触发底层功能。这可能需要*后期绑定*。

简而言之，如果可扩展的应用程序已预先编程以查询特定接口，则它能够在运行时确定该类型是否可以被激活。一旦通过了此验证测试，所讨论的类型可能会支持其他接口，这些接口为其功能提供了多态结构。这正是 Visual Studio 团队采用的方法，而且不管你此刻怎么想，这其实一点也不难！

## 构建可扩展的应用程序

在接下来的章节中，我将带你完成一个示例，该示例演示了构建一个可以通过外部程序集功能进行增强的应用程序的过程。作为路线图，这个可扩展的应用程序包含以下程序集：

- `CommonSnappableTypes.dll`：此程序集包含每个插件对象将使用的类型定义，并将由 Windows 窗体应用程序直接引用。

- `CSharpSnapIn.dll`：一个用 C# 编写的插件，它利用了 `CommonSnappableTypes.dll` 中的类型。

- `VbSnapIn.dll`：一个用 Visual Basic 编写的插件，它利用了 `CommonSnappableTypes.dll` 中的类型。

- `MyExtendableApp.exe`：一个控制台应用程序，可以通过每个插件的功能进行扩展。

此应用程序将使用动态加载、反射和后期绑定来动态获取它事先不知道的程序集的功能。

> **注意**
> 你可能会想，“我的老板从未要求我构建一个控制台应用程序”，你可能是对的！用 C# 构建的面向用户的应用绝大多数是智能客户端（WinForms 或 WPF）或 Web（ASP.NET Core）。我们使用控制台应用程序是为了让你（读者）能够专注于示例的特定概念，在本例中是动态加载、反射和后期绑定。在本书的后面部分，你将使用 WPF 和 ASP.NET Core 探索“真正的”面向用户的应用程序。

### 构建多项目 ExtendableApp 解决方案

到目前为止，本书中的大多数应用程序都是独立项目，只有少数例外（比如上一个）。这样做是为了保持示例的简单和专注。然而，在实际开发中，你通常会同时处理多个项目。回想一下，默认情况下，Visual Studio 将解决方案命名为与该解决方案中创建的第一个项目相同的名称。但是，你可以轻松更改解决方案的名称，如图 17-2 所示。

要创建 `ExtendableApp` 解决方案，请首先选择“文件”➤“新建项目”以加载“新建项目”对话框。选择“类库”，并输入名称 **CommonSnappableTypes**。在单击“确定”之前，输入解决方案名称 **ExtendableApp**，如图 17-2 所示。

![../images/340876_9_En_17_Chapter/340876_9_En_17_Fig2_HTML.jpg](img/340876_9_En_17_Fig2_HTML.jpg)

图 17-2。创建 `CommonSnappableTypes` 项目和 `ExtendableApp` 解决方案

在本示例的其余部分，你将向 `ExtendableApp` 解决方案中添加其他项目。

提醒一下，你可以通过 .NET Core 命令行界面执行完全相同的过程：

```bash
dotnet new sln -n ExtendableApp
dotnet new classlib -n CommonSnappableTypes -f netcoreapp3.1
dotnet sln add CommonSnappableTypes
```

### 构建 `CommonSnappableTypes.dll`

删除默认的 `Class1.cs` 文件，添加一个名为 `IAppFunctionality.cs` 的新接口文件，并将其更新为以下内容：

```csharp
namespace CommonSnappableTypes
{
public interface IAppFunctionality
{
void DoIt();
}
}
```

添加一个名为 `CompanyInfoAttribute.cs` 的类文件，并将其更新为以下内容：

```
namespace CommonSnappableTypes
{
[AttributeUsage(AttributeTargets.Class)]
public sealed class CompanyInfoAttribute : System.Attribute
{
public string CompanyName { get; set; }
public string CompanyUrl { get; set; }
}
}
```

`IAppFunctionality` 接口为所有可被可扩展应用程序使用的插件提供了一个多态接口。鉴于本示例纯粹是说明性的，你只需提供一个名为 `DoIt()` 的单一方法。

`CompanyInfoAttribute` 类型是一个自定义特性，可以应用于任何希望被插入到容器中的类类型。从这个类的定义可以看出，`[CompanyInfo]` 允许插件的开发者提供关于组件来源的一些基本信息。

### 向解决方案添加项目

接下来，你需要创建一个实现 `IAppFunctionality` 接口的类型。要向解决方案中添加另一个项目，请在解决方案资源管理器中右键单击 `ExtendableApp` 名称（或单击“文件”➤“添加”➤“新建项目”），然后选择“添加”➤“新建项目”。当向现有解决方案中添加另一个项目时，“添加新项目”对话框现在会略有不同；如你所见，解决方案选项不再存在，只有项目信息（名称和位置）。将类库项目命名为 `CSharpSnapIn`，然后单击“创建”。

接下来，从 `CSharpSnapIn` 项目中添加对 `CommandSnappableTypes` 项目的引用。要在 Visual Studio 中执行此操作，请右键单击 `CSharpSnapin` 项目，然后选择“添加”➤“项目引用”。在“引用管理器”对话框中，从左侧选择“项目”➤“解决方案”（如果尚未选择），然后选中 `CommonSnappableTypes` 旁边的复选框。

若要从命令行执行相同操作，请输入以下命令：

```
dotnet new classlib -n CSharpSnapin -f netcoreapp3.1
dotnet sln add CSharpSnapin
dotnet add CSharpSnapin reference CommonSnappableTypes
```

### 构建 C# 插件

现在引用已就位，删除项目中的 `Class1.cs` 文件，添加一个名为 `CSharpModule.cs` 的新文件，并将代码更新为以下内容（确保添加了 `CommonSnappableTypes` 的 `using` 语句）：

```
using System;
using CommonSnappableTypes;
namespace CSharpSnapIn
{
[CompanyInfo(CompanyName = "FooBar", CompanyUrl = "www.FooBar.com")]
public class CSharpModule : IAppFunctionality
{
void IAppFunctionality.DoIt()
{
Console.WriteLine("You have just used the C# snap-in!");
}
}
}
```

请注意，在支持 `IAppFunctionality` 接口时，我选择使用显式接口实现（参见第 8 章）。这不是必需的；然而，其思路是，系统中唯一需要直接与此接口类型交互的部分是宿主应用程序。通过显式实现此接口，`DoIt()` 方法不会直接从 `CSharpModule` 类型中公开。

### 构建 Visual Basic 插件

现在，为了模拟一个偏好 Visual Basic 而非 C# 的第三方供应商的角色，添加一个新的 Visual Basic 类库（`VbSnapIn`），该库引用 `CommonSnappableTypes` 项目，就像之前的 `CSharpSnapIn` 项目一样。

从 .NET Core CLI，你也可以指定语言类型（C# 是默认值）：

```
dotnet new classlib -n VBSnapin -lang vb -f netcoreapp3.1
dotnet sln add VBSnapIn
dotnet add VBSnapin reference CommonSnappableTypes
```

删除 `Class1.vb` 文件，并添加一个名为 `VbModule.vb` 的新文件。代码（同样）有意保持简单。

```
Imports CommonSnappableTypes

Public Class VbSnapIn
Implements IAppFunctionality
Public Sub DoIt() Implements CommonSnappableTypes.IAppFunctionality.DoIt
Console.WriteLine("You have just used the VB snap in!")
End Sub
End Class
```

请注意，在 Visual Basic 语法中应用特性需要使用尖括号（`< >`）而不是方括号（`[ ]`）。还要注意，`Implements` 关键字用于在给定的类或结构上实现接口类型。

### 创建控制台应用程序

要添加的最后一个项目是一个新的 C# 控制台应用程序（`MyExtendableApp`）。当解决方案中有多个项目时，需要告知 Visual Studio 在单击“运行”时应运行哪个项目（或多个项目；多项目启动将在本书后面介绍）。默认情况下，它是添加到解决方案中的第一个项目。你需要 `MyExtendableApp` 项目成为第一个。设置启动项目很简单。在解决方案资源管理器中右键单击 `MyExtendableApp` 项目，然后选择“设为启动项目”。

**注意**

如果你右键单击的是 `ExtendableApp` 解决方案而不是其中一个项目，则显示的上下文菜单选项是“设置启动项目”。除了在单击“运行”时只执行一个项目外，你还可以设置多个项目同时执行。这将在后续章节中演示。

将 `MyExtendableApp` 控制台应用程序添加到解决方案并将其设置为启动项目后，添加对 `CommonSnappableTypes` 项目的引用，但*不要*添加对 `CSharpSnapIn.dll` 或 `VbSnapIn.dll` 项目的引用。

#### 设置项目生成依赖项

当 Visual Studio 收到运行解决方案的命令时，如果检测到任何更改，则会生成启动项目和所有引用的项目；但是，任何未引用的项目*不会*被生成。这可以通过设置项目依赖项来更改。为此，请在解决方案资源管理器中右键单击解决方案，选择“项目生成顺序…”，然后在出现的对话框中，选择“依赖项”选项卡，并将“项目”更改为 `MyExtendableApp`。

请注意，`CommonSnappableTypes` 项目已被选中，并且复选框处于禁用状态。这是因为它是直接引用的。同时选中 `CSharpSnapIn` 和 `VbSnapIn` 项目的复选框，如图 17-3 所示。

![../images/340876_9_En_17_Chapter/340876_9_En_17_Fig3_HTML.jpg](img/340876_9_En_17_Fig3_HTML.jpg)

**图 17-3.** 访问“项目生成顺序”上下文菜单

现在，每次生成 `MyExtendableApp` 项目时，`CSharpSnapIn` 和 `VbSnapIn` 项目也会随之生成。

#### 添加生成后事件

当项目被生成时（无论是从 Visual Studio 还是命令行），都可以挂接到一些事件。例如，我们希望在每次成功生成后将两个插件程序集复制到控制台应用程序的目标目录中。

为此，我们将利用几个内置宏。打开 `CSharpSnapin` 的项目属性（在解决方案资源管理器中右键单击，选择“属性”），然后导航到“生成事件”页面。

单击“编辑生成后”按钮，然后单击“宏>>”。这里有几个与路径相关的宏。使用这些宏的好处是它们与机器无关。例如，我在一个名为 `c-sharp-wf\code\chapter17\` 的目录中工作。你可能（并且很可能）使用不同的目录。通过使用宏，MSBuild 将始终使用相对于 `*.csproj` 文件的正确路径。

在“生成后”框中，输入（全部在一行上）

```
copy $(TargetPath) $(SolutionDir)MyExtendableApp\$(OutDir)$(TargetFileName) /Y
```

现在，通过在解决方案资源管理器中双击项目来编辑 `CSharpSnapIn` 项目文件。注意来自属性页的新 Target 元素。复制该元素，然后编辑 `VbSnapIn` 项目文件。将内容粘贴进去。

现在，当 VB 项目被生成时，它也会将其程序集复制到 `MyExtendableApp` 的目标目录中。

### 为 ExtendableApp 添加代码

首先，将 `Program.cs` 类顶部的 using 语句更新为以下内容：
```

# 反射与动态加载

`LoadExternalModule()` 方法执行以下任务：

- 将选定的程序集动态加载到内存中
- 确定程序集是否包含任何实现 `IAppFunctionality` 的类型
- 使用后期绑定创建类型

如果找到实现 `IAppFunctionality` 的类型，则调用 `DoIt()` 方法，然后将其发送到 `DisplayCompanyData()` 方法，以从反射类型输出附加信息。

```csharp
private static void LoadExternalModule(string assemblyName)
{
    Assembly theSnapInAsm = null;
    try
    {
        // 动态加载选定的程序集。
        theSnapInAsm = Assembly.LoadFrom(assemblyName);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"加载插件时发生错误：{ex.Message}");
        return;
    }
    // 获取程序集中所有兼容 IAppFunctionality 的类。
    var theClassTypes = theSnapInAsm
        .GetTypes()
        .Where(t => t.IsClass && (t.GetInterface("IAppFunctionality") != null))
        .ToList();
    if (!theClassTypes.Any())
    {
        Console.WriteLine("没有类型实现 IAppFunctionality！");
    }
    // 现在，创建对象并调用 DoIt() 方法。
    foreach (Type t in theClassTypes)
    {
        // 使用后期绑定创建类型。
        IAppFunctionality itfApp = (IAppFunctionality) theSnapInAsm.CreateInstance(t.FullName, true);
        itfApp?.DoIt();
        // 显示公司信息。
        DisplayCompanyData(t);
    }
}
```

最后一项任务是显示由 `[CompanyInfo]` 特性提供的元数据。按如下方式创建 `DisplayCompanyData()` 方法。请注意，此方法接受一个 `System.Type` 参数。

```csharp
private static void DisplayCompanyData(Type t)
{
    // 获取 [CompanyInfo] 数据。
    var compInfo = t
        .GetCustomAttributes(false)
        .Where(ci => (ci is CompanyInfoAttribute));
    // 显示数据。
    foreach (CompanyInfoAttribute c in compInfo)
    {
        Console.WriteLine($"关于 {c.CompanyName} 的更多信息可在 {c.CompanyUrl} 找到");
    }
}
```

最后，将 `Main()` 方法更新为以下内容：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 欢迎使用 MyTypeViewer *****");
    string typeName = "";
    do
    {
        Console.WriteLine("\n 输入要加载的插件");
        Console.Write("或输入 Q 退出：");
        // 获取类型名称。
        typeName = Console.ReadLine();
        // 用户想要退出吗？
        if (typeName.Equals("Q", StringComparison.OrdinalIgnoreCase))
        {
            break;
        }
        // 尝试显示类型。
        try
        {
            LoadExternalModule(typeName);
        }
        catch (Exception ex)
        {
            Console.WriteLine("抱歉，找不到插件");
        }
    }
    while (true);
}
```

太棒了！示例应用程序到此结束。希望你能看到本章介绍的主题在实际应用中非常有用，并且不仅限于工具构建者。

### 注意

本书的先前版本在此处使用了基于 Windows Forms 的示例。随着向 .NET Core 的迁移，我将其替换为控制台应用程序，以保持此示例的跨平台功能。Windows Forms 和 WPF（均包含在 .NET Core 3.0 及更高版本中）仍然仅适用于 Windows，不支持跨平台。

## 总结

反射是健壮的面向对象环境中的一个有趣方面。在 .NET Core 世界中，反射服务的关键在于 `System.Type` 类和 `System.Reflection` 命名空间。正如你所见，反射是在运行时将类型置于放大镜下，以理解给定项的对象、内容、位置、时间、原因和方式的过程。

后期绑定是在没有事先了解成员具体名称的情况下，创建类型实例并调用其成员的过程。后期绑定通常是*动态加载*的直接结果，它允许你以编程方式将 .NET Core 程序集加载到内存中。正如本章的可扩展应用程序示例所示，这是工具构建者和工具使用者都使用的强大技术。

本章还探讨了基于特性的编程的作用。当你使用特性修饰类型时，结果是底层程序集元数据的增强。