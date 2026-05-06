# 类型反射、后期绑定、特性与动态类型

使用元数据完整描述类型（类、接口、结构、枚举和委托）的能力是 .NET 平台的关键要素。许多 .NET 技术（例如对象序列化）都要求在运行时能够发现类型的格式。此外，跨语言互操作性、众多编译器服务以及 IDE 的 IntelliSense 功能都依赖于对 `type` 的具体描述。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen 与 P. Japikse 合著，*Pro C# 10 with .NET 6*，[`doi.org/10.1007/978-1-4842-7869-7_17`](https://doi.org/10.1007/978-1-4842-7869-7_17)

回顾一下，`ildasm.exe` 工具允许你查看程序集的类型元数据。在生成的 `CarLibrary.il` 文件（来自第 [16](https://doi.org/10.1007/978-1-4842-7869-7_16) 章）中，导航到 `METAINFO` 部分即可查看 `CarLibrary` 的所有元数据。这里摘录一小段：

```
// ==== M E T A I N F O ===
// ===========================================================
// ScopeName : CarLibrary.dll
// MVID      : {DF92DBD2-2C47-4CF8-B25E-7319F1351625}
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
// TypeDef #1
// -------------------------------------------------------
// TypDefName: CarLibrary.Car
// Flags     : [Public] [AutoLayout] [Class] [Abstract] [AnsiClass] [BeforeFieldInit]
// Extends   : [TypeRef] System.Object
// Field #1
// -------------------------------------------------------
// Field Name: <PetName>k__BackingField
// Flags     : [Private]
// CallCnvntn: [FIELD]
// Field type: String
...
```

如你所见，.NET 类型元数据非常详尽（实际的二进制格式则紧凑得多）。事实上，如果我要列出描述 `CarLibrary.dll` 程序集的全部元数据，那将占据好几页篇幅。鉴于这样做会浪费大量纸张，我们只窥探一下 `CarLibrary.dll` 程序集中一些关键的元数据描述。

> **注意** 在接下来的几节中，不必过于纠结每段 .NET 元数据的确切语法。需要重点理解的是，.NET 元数据描述性极强，并且会列出给定代码库中所有内部定义（以及外部引用）的类型。

## 查看 `EngineStateEnum` 枚举的（部分）元数据

当前程序集中定义的每个类型都使用 `TypeDef #n` 标记进行记录（其中 `TypeDef` 是 *type definition* 的缩写）。如果所描述的类型使用了另一个 .NET 程序集中定义的类型，则被引用的类型会使用 `TypeRef #n` 标记进行记录（其中 `TypeRef` 是 *type reference* 的缩写）。`TypeRef` 标记是指向外部程序集中被引用类型完整元数据定义的指针（可以这样理解）。简而言之，.NET 元数据是一组表格，清晰地标记了所有类型定义（`TypeDefs`）和引用的类型（`TypeRefs`），所有这些都可以通过 `ildasm.exe` 进行检查。

就 `CarLibrary.dll` 而言，其中一个 `TypeDef` 就是 `CarLibrary.EngineStateEnum` 枚举的元数据描述（你的编号可能不同；`TypeDef` 的编号基于 C# 编译器处理文件的顺序）。

```
// TypeDef #2
// -------------------------------------------------------
// TypDefName: CarLibrary.EngineStateEnum
// Flags     : [Public] [AutoLayout] [Class] [Sealed] [AnsiClass]
// Extends   : [TypeRef] System.Enum
// Field #1
// -------------------------------------------------------
// Field Name: value__
// Flags     : [Public] [SpecialName] [RTSpecialName]
// CallCnvntn: [FIELD]
// Field type: I4
//
// Field #2
// -------------------------------------------------------
// Field Name: EngineAlive
// Flags     : [Public] [Static] [Literal] [HasDefault]
```



// DefltValue: (I4) 0

// CallCnvntn: [FIELD]

// Field type: ValueClass CarLibrary.EngineStateEnum

//

// Field #3 (04000007)

// -------------------------------------------------------

// Field Name: EngineDead (04000007)

// Flags : [Public] [Static] [Literal] [HasDefault] (00008056)

// DefltValue: (I4) 1

// CallCnvntn: [FIELD]

// Field type: ValueClass CarLibrary.EngineStateEnum

...

此处，`TypDefName` 标记用于建立给定类型的名称，在本例中为自定义的 `CarLibrary.EngineStateEnum` 枚举。`Extends` 元数据标记用于记录给定 .NET 类型的基类型（本例中为被引用的类型 `System.Enum`）。枚举的每个字段都使用 `Field #n` 标记进行标记。

**注意** 虽然它们看起来像拼写错误，但 `TypDefName` 中并没有我们通常期望的字母 *e*，而 `DefltValue` 中也没有 *au*。

###### 查看 Car 类型的（部分）元数据

以下是 `Car` 类的部分转储，说明了以下几点：

- 字段如何根据 .NET 元数据定义
- 方法如何通过 .NET 元数据记录
- 自动属性如何在 .NET 元数据中表示

```
// TypeDef #1
// -------------------------------------------------------
// TypDefName: CarLibrary.Car
// Flags : [Public] [AutoLayout] [Class] [Abstract] [AnsiClass] [BeforeFieldInit]
// Extends : [TypeRef] System.Object
// Field #1
// -------------------------------------------------------
// Field Name: <PetName>k__BackingField
// Flags : [Private]
// CallCnvntn: [FIELD]
// Field type: String
...
// Method #1
// -------------------------------------------------------
// MethodName: get_PetName
// Flags : [Public] [HideBySig] [ReuseSlot] [SpecialName]
// RVA : 0x00002050
// ImplFlags : [IL] [Managed]
// CallCnvntn: [DEFAULT]
// hasThis
// ReturnType: String
// No arguments.
...
// Method #2
// -------------------------------------------------------
// MethodName: set_PetName
// Flags : [Public] [HideBySig] [ReuseSlot] [SpecialName]
// RVA : 0x00002058
// ImplFlags : [IL] [Managed]
// CallCnvntn: [DEFAULT]
// hasThis
// ReturnType: Void
// 1 Arguments
// Argument #1: String
// 1 Parameters
// (1) ParamToken : Name : value flags: [none]
...
// Property #1
// -------------------------------------------------------
// Prop.Name : PetName
// Flags : [none]
// CallCnvntn: [PROPERTY]
// hasThis
// ReturnType: String
// No arguments.
// DefltValue:
// Setter : set_PetName
// Getter : get_PetName
// 0 Others
...
```

首先，请注意 `Car` 类元数据标记了该类型的基类（`System.Object`），并包含了描述该类型如何构建的各种标志（例如 `[Public]`、`[Abstract]` 等）。方法（例如 `Car` 的构造函数）通过其参数、返回值和名称进行描述。

注意自动属性如何导致编译器生成一个私有的后备字段（命名为 `<PetName>k__BackingField`）和两个编译器生成的方法（对于读写属性而言），在本例中分别命名为 `get_PetName()` 和 `set_PetName()`。最后，实际属性通过 .NET 元数据的 `Getter`/`Setter` 标记映射到内部的 get/set 方法。

###### 检查 TypeRef

回想一下，程序集的元数据不仅会描述内部类型集（`Car`、`EngineStateEnum` 等），还会描述内部类型所引用的任何外部类型。例如，鉴于 `CarLibrary.dll` 定义了两个枚举，你会找到 `System.Enum` 类型的 `TypeRef` 块，如下所示：

```
// TypeRef #19
// -------------------------------------------------------
// Token: 0x01000013
// ResolutionScope: 0x23000001
// TypeRefName: System.Enum
```

###### 记录定义程序集

`CarLibrary.il` 文件还允许你查看使用 `Assembly` 标记描述程序集本身的 .NET 元数据。以下是 `CarLibrary.dll` 清单的部分转储。请注意，版本与为该库设置的程序集版本一致。

```
// Assembly
```



// -------------------------------------------------------
// Token: 0x20000001
// Name : CarLibrary
// Public Key :
// Hash Algorithm : 0x00008004
// Version: 1.0.0.1
// Major Version: 0x00000001
// Minor Version: 0x00000000
// Build Number: 0x00000000
// Revision Number: 0x00000001
// Locale: <null>
// Flags : [none] (00000000)

###### 记录引用的程序集

除了程序集令牌和一组 `TypeDef` 与 `TypeRef` 块之外，.NET 元数据还使用 `AssemblyRef #n` 令牌来记录每个外部程序集。鉴于每个 .NET 程序集都会引用 `System.Runtime` 基类库程序集，因此你会发现一个针对 `System.Runtime` 程序集的 `AssemblyRef`，如下代码所示：

```
// AssemblyRef #1
// -------------------------------------------------------
// Token: 0x23000001
// Public Key or Token: b0 3f 5f 7f 11 d5 0a 3a
// Name: System.Runtime
// Version: 6.0.0.0
// Major Version: 0x00000006
// Minor Version: 0x00000000
// Build Number: 0x00000000
// Revision Number: 0x00000000
// Locale: <null>
// HashValue Blob:
// Flags: [none] (00000000)
```

###### 记录字符串字面量

关于 .NET 元数据的最后一个关注点是：代码库中的每个字符串字面量都会记录在 `User Strings` 令牌下。

```
// User Strings
// -------------------------------------------------------
// 70000001 : (23) L"CarLibrary Version 2.0!"
// 70000031 : (13) L"Quiet time..."
// 7000004d : (11) L"Jamming {0}"
// 70000065 : (32) L"Eek! Your engine block exploded!"
// 700000a7 : (34) L"Ramming speed! Faster is better..."
```

> **注意：** 如前面的元数据列表所示，请始终注意，所有字符串都清晰地记录在程序集元数据中。如果你使用字符串字面量来表示密码、信用卡号或其他敏感信息，这可能会带来巨大的安全隐患。

你接下来可能会想（最好的情况是）：“我该如何在应用程序中利用这些信息？”或者（最坏的情况是）：“我为什么要关心元数据？”为了兼顾这两种观点，请允许我介绍 .NET 反射服务。请注意，在接下来的几页中介绍的主题，其用处可能直到本章的尾声才会明朗。所以，请耐心等待。

> **注意：** 你还会在 `METAINFO` 部分看到许多 `CustomAttribute` 令牌，它们记录了代码库中应用的特性。你将在本章后面了解 .NET 特性的作用。

##### 理解反射

在 .NET 世界中，*反射* 是运行时类型发现的过程。利用反射服务，你可以通过友好的对象模型，以编程方式获取由 `ildasm.exe` 生成的相同元数据信息。例如，通过反射，你可以获取给定 `*.dll` 或 `*.exe` 程序集中包含的所有类型列表，包括给定类型定义的方法、字段、属性和事件。你还可以动态发现给定类型支持的接口集、方法的参数以及其他相关细节（基类、命名空间信息、清单数据等）。

与任何命名空间一样，`System.Reflection`（定义在 `System.Runtime.dll` 中）包含多个相关类型。表 17-1 列出了一些你应该熟悉的核心项。

**表 17-1.** `System.Reflection` 命名空间的成员示例

| 类型 | 含义 |
|------|------|
| `Assembly` | 这个抽象类包含允许你加载、调查和操作程序集的成员。 |
| `AssemblyName` | 这个类允许你发现程序集标识背后的众多细节（版本信息、区域性信息等）。 |
| `EventInfo` | 这个抽象类保存给定事件的信息。 |
| `FieldInfo` | 这个抽象类保存给定字段的信息。 |
| `MemberInfo` | |



##### 排版后的文档

这是为 `EventInfo`、`FieldInfo`、`MethodInfo` 和 `PropertyInfo` 类型定义通用行为的抽象基类。

## `MethodInfo`

此抽象类包含给定方法的信息。

## `Module`

此抽象类允许你访问多文件程序集中的给定模块。

## `ParameterInfo`

此类包含给定参数的信息。

## `PropertyInfo`

此抽象类包含给定属性的信息。

要理解如何利用 `System.Reflection` 命名空间以编程方式读取 .NET 元数据，你首先需要熟悉 `System.Type` 类。

## `System.Type` 类

`System.Type` 类定义了可用于检查类型元数据的成员，其中许多成员返回 `System.Reflection` 命名空间中的类型。例如，`Type.GetMethods()` 返回一个 `MethodInfo` 对象数组，`Type.GetFields()` 返回一个 `FieldInfo` 对象数组，依此类推。`System.Type` 公开的完整成员集相当庞大；不过，表 17-2 提供了 `System.Type` 所支持成员的部分概览（完整详情请参阅 .NET 文档）。

**表 17-2.** `System.Type` 的精选成员

| **成员** | **含义** |
| --- | --- |
| `IsAbstract` | 这些属性（以及其他属性）允许你发现所引用的 `Type` 的一些基本特征（例如，它是否为抽象实体、数组、嵌套类等）。 |
| `IsArray` | |
| `IsClass` | |
| `IsCOMObject` | |
| `IsEnum` | |
| `IsGenericTypeDefinition` | |
| `IsGenericParameter` | |
| `IsInterface` | |
| `IsPrimitive` | |
| `IsNestedPrivate` | |
| `IsNestedPublic` | |
| `IsSealed` | |
| `IsValueType` | |
| `GetConstructors()` | 这些方法（以及其他方法）允许你获取一个数组，该数组表示你感兴趣的项（接口、方法、属性等）。每个方法返回一个相关的数组（例如，`GetFields()` 返回一个 `FieldInfo` 数组，`GetMethods()` 返回一个 `MethodInfo` 数组等）。请注意，这些方法都有单数形式（例如 `GetMethod()`、`GetProperty()` 等），允许你按名称检索特定项，而不是获取所有相关项的数组。 |
| `GetEvents()` | |
| `GetFields()` | |
| `GetInterfaces()` | |
| `GetMembers()` | |
| `GetMethods()` | |
| `GetNestedTypes()` | |
| `GetProperties()` | |
| `FindMembers()` | 此方法根据搜索条件返回一个 `MemberInfo` 数组。 |
| `GetType()` | 此静态方法根据给定的字符串名称返回一个 `Type` 实例。 |
| `InvokeMember()` | 此方法允许对给定项进行“后期绑定”。你将在本章后面了解后期绑定。 |

### 使用 `System.Object.GetType()` 获取类型引用

你可以通过多种方式获取 `Type` 类的实例。但是，你不能直接使用 `new` 关键字创建 `Type` 对象，因为 `Type` 是一个抽象类。回想一下，`System.Object` 定义了一个名为 `GetType()` 的方法，该方法返回一个 `Type` 类的实例，该实例表示当前对象的元数据。

```
// 使用 SportsCar 实例获取类型信息。
SportsCar sc = new SportsCar();
Type t = sc.GetType();
```

显然，这种方法仅在你在编译时知道要反射的类型（本例中为 `SportsCar`）并且当前在内存中有该类型的实例时才有效。鉴于这种限制，可以理解像 `ildasm.exe` 这样的工具不会通过直接为每个类型调用 `System.Object.GetType()` 来获取类型信息，因为 `ildasm.exe` 并非针对你的自定义程序集编译的。

### 使用 `typeof()` 获取类型引用

获取类型信息的另一种方法是使用 C# 的 `typeof` 运算符，如下所示：

```
// 使用 typeof 获取类型。
Type t = typeof(SportsCar);
```

与 `System.Object.GetType()` 不同，`typeof` 运算符很有用，因为你无需先创建对象实例即可提取类型信息。但是，你的代码库仍然必须在编译时知道你要检查的类型，因为 `typeof` 期望的是类型的强类型名称。

### 使用 `System.Type.GetType()` 获取类型引用



为了以更灵活的方式获取类型信息，你可以调用`System.Type`类的静态`GetType()`成员，并指定你感兴趣检查的类型的完全限定字符串名称。

使用这种方法，你*不*需要拥有编译时对要提取元数据的类型的了解，因为`Type.GetType()`接受一个无处不在的`System.String`实例。

■ **注意** 当我说在调用`Type.GetType()`时不需要编译时了解，我指的是这个方法可以接受任何字符串值（而不是强类型变量）。当然，你仍然需要以“字符串化”格式知道类型的名称！

`Type.GetType()`方法已被重载，允许你指定两个布尔参数，一个控制如果找不到类型是否应抛出异常，另一个建立字符串的大小写敏感性。为了说明，请思考以下内容：

```
// Obtain type information using the static Type.GetType() method
// (don't throw an exception if SportsCar cannot be found and ignore case).
Type t = Type.GetType("CarLibrary.SportsCar", false, true);
```

在前面的示例中，请注意你传递给`GetType()`的字符串没有提及包含该类型的程序集。在这种情况下，假设该类型定义在当前执行的程序集中。然而，当你想要获取外部程序集中类型的元数据时，字符串参数使用类型的完全限定名称格式化，后跟逗号，再后跟包含该类型的程序集的友好名称（不带任何版本信息的程序集名称），如下所示：

```
// Obtain type information for a type within an external assembly.
Type t = Type.GetType("CarLibrary.SportsCar, CarLibrary");
```

此外，要知道传递给`Type.GetType()`的字符串可以指定一个加号标记（`+`）来表示一个*嵌套类型*。假设你想要获取嵌套在名为`JamesBondCar`的类中的枚举（`SpyOptions`）的类型信息。为此，你将编写以下内容：

```
// Obtain type information for a nested enumeration
// within the current assembly.
Type t = Type.GetType("CarLibrary.JamesBondCar+SpyOptions");
```

第 17 章 ■ 类型反射、后期绑定、属性和动态类型

构建自定义元数据查看器

为了说明反射的基本过程（以及`System.Type`的实用性），让我们创建一个名为`MyTypeViewer`的控制台应用程序项目。这个程序将显示`System.Runtime.dll`（回想所有.NET 应用程序都自动访问这个框架类库）或`MyTypeViewer`自身中任何类型的方法、属性、字段和支持的接口（以及其他一些感兴趣的点）的详细信息。一旦创建了应用程序，请确保导入`System.Reflection`命名空间。

```
// Need to import this namespace to do any reflection!
using System.Reflection;
```

反射方法

几个静态方法将被添加到`Program.cs`文件中，每个方法接受一个`System.Type`参数并返回`void`。首先是`ListMethods()`，它（正如你可能猜到的）打印传入类型定义的每个方法的名称。注意`Type.GetMethods()`返回一个`System.Reflection.MethodInfo`对象数组，可以使用标准的`foreach`循环枚举，如下所示：

```
// Display method names of type.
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

这里，你只是使用`MethodInfo.Name`属性打印方法的名称。正如你可能猜到的，`MethodInfo`有许多额外的成员，允许你确定方法是静态的、虚拟的、泛型的还是抽象的。此外，`MethodInfo`类型允许你获取方法的返回值和参数集。稍后你将改进`ListMethods()`的实现。

如果你愿意，你也可以构建一个合适的 LINQ 查询来枚举每个方法的名称。回想第[13](https://doi.org/10.1007/978-1-4842-7869-7_13)章，LINQ to Objects 允许你构建可以应用于内存对象集合的强类型查询。作为一个好的经验法则，每当你发现循环或决策编程逻辑块时，你可以使用相关的 LINQ 查询。例如，你可以像这样用 LINQ 重写前面的方法：

```
static void ListMethods(Type t)
{
  Console.WriteLine("***** Methods *****");
  var methodNames = from n in t.GetMethods() orderby n.Name select n.Name;
  // Using LINQ extensions:
  // var methodNames = t.GetMethods().OrderBy(m=>m.Name).Select(m=>m.Name);
  foreach (var name in methodNames)
  {
    Console.WriteLine("->{0}", name);
  }
  Console.WriteLine();
}
```

反射字段和属性

`ListFields()`的实现类似。唯一显著的区别是对`Type.GetFields()`的调用以及生成的`FieldInfo`数组。再次，为了保持简单，你只使用 LINQ 查询打印每个字段的名称。

```
// Display field names of type.
static void ListFields(Type t)
{
  Console.WriteLine("***** Fields *****");
  // var fieldNames = from f in t.GetFields() orderby f.Name select f.Name;
  var fieldNames = t.GetFields().OrderBy(m=>m.Name).Select(x=>x.Name);
  foreach (var name in fieldNames)
  {
    Console.WriteLine("->{0}", name);
  }
  Console.WriteLine();
}
```

显示类型属性的逻辑类似。

```
// Display property names of type.
static void ListProps(Type t)
{
  Console.WriteLine("***** Properties *****");
  var propNames = from p in t.GetProperties() orderby p.Name select p.Name;
  //var propNames = t.GetProperties().Select(p=>p.Name);
  foreach (var name in propNames)
  {
    Console.WriteLine("->{0}", name);
  }
  Console.WriteLine();
}
```

反射已实现的接口

接下来，你将编写一个名为`ListInterfaces()`的方法，它将打印传入类型上支持的任何接口的名称。这里唯一感兴趣的点是，对`GetInterfaces()`的调用返回一个`System.Type`数组！这应该是有道理的，因为接口确实是类型。

```
// Display implemented interfaces.
static void ListInterfaces(Type t)
{
  Console.WriteLine("***** Interfaces *****");
  var ifaces = from i in t.GetInterfaces() orderby i.Name select i;
  //var ifaces = t.GetInterfaces().OrderBy(i=>i.Name);
  foreach(Type i in ifaces)
  {
    Console.WriteLine("->{0}", i.Name);
  }
}
```

■ **注意** 请注意，`System.Type`的大多数“get”方法（`GetMethods()`、`GetInterfaces()`等）已被重载，以允许你指定`BindingFlags`枚举中的值。这提供了对应该搜索什么（例如，仅静态成员、仅公共成员、包括私有成员等）的更高级别的控制。详情请查阅文档。

显示各种杂项

最后但同样重要的是，你有一个最终的辅助方法，它将简单地显示关于传入类型的各种统计信息（指示类型是否是泛型的、基类是什么、类型是否是密封的等）。

```
// Just for good measure.
static void ListVariousStats(Type t)
{
  Console.WriteLine("***** Various Statistics *****");
  Console.WriteLine("Base class is: {0}", t.BaseType);
  Console.WriteLine("Is type abstract? {0}", t.IsAbstract);
  Console.WriteLine("Is type sealed? {0}", t.IsSealed);
  Console.WriteLine("Is type generic? {0}", t.IsGenericTypeDefinition);
  Console.WriteLine("Is type a class type? {0}", t.IsClass);
  Console.WriteLine();
}
```

添加顶级语句



`Program.cs`文件的顶层语句提示用户输入一个类型的完全限定名称。一旦获取到这个字符串数据，就将其传递给`Type.GetType()`方法，并将提取的`System.Type`发送到每个辅助方法中。此过程会重复执行，直到用户按下`Q`键终止应用程序。

```
Console.WriteLine("***** Welcome to MyTypeViewer *****");

string typeName = "";

do
{
    Console.WriteLine("\nEnter a type name to evaluate");
    Console.Write("or enter Q to quit: ");

    // Get name of type.
    typeName = Console.ReadLine();

    // Does user want to quit?
    if (typeName.Equals("Q", StringComparison.OrdinalIgnoreCase))
    {
        break;
    }

    // Try to display type.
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
        Console.WriteLine("Sorry, can't find type");
    }
} while (true);
```

此时，`MyTypeViewer.exe`已准备好进行测试。例如，运行应用程序并输入以下完全限定名称（请注意，`Type.GetType()`要求区分大小写的字符串名称）：

- `System.Int32`
- `System.Collections.ArrayList`
- `System.Threading.Thread`
- `System.Void`
- `System.Math`

例如，以下是指定`System.Math`时的部分输出：

```
***** Welcome to MyTypeViewer *****

Enter a type name to evaluate
or enter Q to quit: System.Math

***** Various Statistics *****
Base class is: System.Object
Is type abstract? True
Is type sealed? True
Is type generic? False
Is type a class type? True

***** Fields *****
->E
->PI
->Tau

***** Properties *****

***** Methods *****
->Abs
->Abs
...
->Acos
->Asin
->Atan
->Atan2
->Ceiling
->Cos
...
```

注意`Abs`的重复列出。这是因为`Abs()`方法至少有一个重载。稍后将扩展代码以显示参数和返回类型。

###### 反射静态类型

如果在上述方法中输入`System.Console`，则第一个辅助方法中会抛出异常，因为`t`的值将为`null`。静态类型不能使用`Type.GetType(typeName)`方法加载。相反，必须使用另一种机制，即`System.Type`中的`typeof`函数。像这样更新程序以处理`System.Console`的特殊情况：

```
Type t = Type.GetType(typeName);
if (t == null && typeName.Equals("System.Console",
    StringComparison.OrdinalIgnoreCase))
{
    t = typeof(System.Console);
}
```

###### 反射泛型类型

当调用`Type.GetType()`获取泛型类型的元数据描述时，必须使用一种特殊语法，该语法涉及一个反引号字符（`` ` ``），后跟一个表示该类型支持的类型参数数量的数值。例如，如果要打印`System.Collections.Generic.List<T>`的元数据描述，需要将以下字符串传递给应用程序：`System.Collections.Generic.List`1`

这里使用了数值`1`，因为`List<T>`只有一个类型参数。但是，如果要反射`Dictionary<TKey, TValue>`，则提供值`2`，如下所示：

`System.Collections.Generic.Dictionary`2`

## 反射方法参数和返回值

到目前为止一切顺利！接下来，我们将对当前应用程序进行小幅增强。具体来说，将更新`ListMethods()`辅助函数，使其不仅列出给定方法的名称，还列出返回类型和传入参数类型。`MethodInfo`类型为此提供了`ReturnType`属性和`GetParameters()`方法。在以下修改后的代码中，请注意我们使用嵌套的`foreach`循环（未使用 LINQ）构建了一个包含每个参数的类型和名称的字符串：

```
static void ListMethods(Type t)
{
    Console.WriteLine("***** Methods *****");
    MethodInfo[] mi = t.GetMethods().OrderBy(m=>m.Name).ToArray();
    foreach (MethodInfo m in mi)
    {
        // Get return type.
    }
}
```



`string retVal = m.ReturnType.FullName;`

`string paramInfo = "( ";`

`// 获取参数。`

`foreach (ParameterInfo pi in m.GetParameters())`

`{`

`paramInfo += string.Format("{0} {1} ", pi.ParameterType, pi.Name);`

`}`

`paramInfo += " )";`

`// 现在显示基本方法签名。`

`Console.WriteLine("->{0} {1} {2}", retVal, m.Name, paramInfo);`

`}`

`Console.WriteLine();`

`}`

如果现在运行这个更新后的应用程序，你会发现给定类型的方法信息更加详细，并且重复方法的谜团也解开了。如果你在程序中输入`System.Math`，那么两个`Abs()`方法（以及所有其他方法）都会显示返回类型和参数。

```
***** Methods *****
->System.Double Abs ( System.Double value )
->System.Single Abs ( System.Single value )
```

`ListMethods()`的当前实现很有帮助，因为你可以直接使用`System.Reflection`对象模型来检查每个参数和方法的返回类型。作为一个极端的快捷方式，请注意所有`XXXInfo`类型（`MethodInfo`、`PropertyInfo`、`EventInfo`等）都重写了`ToString()`方法，以显示所请求项的签名。因此，你也可以像下面这样实现`ListMethods()`（再次使用 LINQ，直接选择所有`MethodInfo`对象，而不仅仅是`Name`值）：

```
static void ListMethods(Type t)
{
    Console.WriteLine("***** Methods *****");
    var methods = t.GetMethods().OrderBy(m=>m.Name);
    foreach (var m in methods)
    {
        Console.WriteLine("->{0}", m);
    }
    Console.WriteLine();
}
```

有趣吧？显然，`System.Reflection`命名空间和`System.Type`类允许你反射类型的许多其他方面，远不止`MyTypeViewer`当前显示的内容。正如你所期望的，你可以获取类型的事件、获取给定成员的泛型参数列表，并收集数十个其他细节。

尽管如此，此时你已经创建了一个（功能尚可的）对象浏览器。这个特定示例的主要限制在于，你无法反射当前程序集（`MyTypeViewer`）或基类库中始终被引用的程序集之外的内容。这就引出了一个问题：“如何构建能够加载（并反射）编译时未引用的程序集的应用程序？” 问得好。

##### 动态加载程序集

有时你需要以编程方式动态加载程序集，即使该程序集在清单中没有记录。正式来说，按需加载外部程序集的行为被称为*动态加载*。

`System.Reflection`定义了一个名为`Assembly`的类。使用这个类，你可以动态加载程序集，并发现程序集本身的属性。本质上，`Assembly`类提供了允许你以编程方式从磁盘加载程序集的方法。

为了演示动态加载，创建一个名为`ExternalAssemblyReflector`的新控制台应用程序项目。你的任务是构建代码，提示输入要动态加载的程序集名称（不带任何扩展名）。你将把`Assembly`引用传递给一个名为`DisplayTypes()`的辅助方法，该方法将简单地打印出程序集中包含的每个类、接口、结构、枚举和委托的名称。代码出奇地简单。

```
using System.Reflection;

Console.WriteLine("***** 外部程序集查看器 *****");
string asmName = "";
Assembly asm = null;

do
{
    Console.WriteLine("\n 输入要评估的程序集");
    Console.Write("或输入 Q 退出：");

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

static void DisplayTypesInAsm(Assembly asm)
{
    Console.WriteLine("\n***** 程序集中的类型 *****");
    Console.WriteLine("->{0}", asm.FullName);
```



`Type[] types = asm.GetTypes();`

```
foreach (Type t in types)
{
    Console.WriteLine("Type: {0}", t);
}
Console.WriteLine("");
```

如果你想反射 `CarLibrary.dll`，需要将 `CarLibrary.dll` 二进制文件（来自上一章）复制到项目目录（如果使用 Visual Studio Code）或 `ExternalAssemblyReflector` 应用程序的 `\bin\Debug\net6.0` 目录（如果使用 Visual Studio）中才能运行此程序。在提示时输入 `CarLibrary`（扩展名可选），输出将如下所示：

```
***** 外部程序集查看器 *****
输入要评估的程序集
或输入 Q 退出：CarLibrary

***** 程序集中的类型 *****
->CarLibrary, Version=1.0.0.1, Culture=neutral, PublicKeyToken=null

Type: CarLibrary.Car
Type: CarLibrary.EngineStateEnum
Type: CarLibrary.MiniVan
Type: CarLibrary.MusicMediaEnum
Type: CarLibrary.MyInternalClass
Type: CarLibrary.SportsCar
```

`LoadFrom` 方法也可以接受要查看的程序集的绝对路径（例如 `C:\MyApp\MyAsm.dll`）。使用此方法，你可以传入控制台应用程序项目的完整路径。因此，如果 `CarLibrary.dll` 位于 `C:\MyCode` 下，你可以输入 `C:\MyCode\CarLibrary`（扩展名仍然可选）。

###### 反射框架程序集

`Assembly.Load()` 方法有多个重载。其中一个变体允许你指定区域性值（用于本地化程序集），以及版本号和公钥令牌值（用于框架程序集）。

总的来说，标识程序集的一组项目称为*显示名称*。显示名称的格式是一个以逗号分隔的名称-值对字符串，以程序集的友好名称开头，后跟可选限定符（可以按任意顺序出现）。以下是需要遵循的模板（可选项目显示在括号中）：

`Name (,Version = major.minor.build.revision) (,Culture = culture token) (,PublicKeyToken= public key token)`

在构造显示名称时，约定 `PublicKeyToken=null` 表示需要绑定和匹配非强名称程序集。此外，`Culture=""` 表示匹配目标计算机的默认区域性。示例如下：

```
// 使用默认区域性加载 CarLibrary 的 1.0.0.1 版本。
Assembly a =
    Assembly.Load("CarLibrary, Version=1.0.0.1, PublicKeyToken=null, Culture=\"\"");
// 在 C# 中，引号必须使用反斜杠进行转义
```

另请注意，`System.Reflection` 命名空间提供了 `AssemblyName` 类型，它允许你将上述字符串信息表示为一个方便的对象变量。通常，此类与 `System.Version` 结合使用，后者是程序集版本号的包装器。一旦建立了显示名称，就可以将其传递给重载的 `Assembly.Load()` 方法，如下所示：

```
// 使用 AssemblyName 定义显示名称。
AssemblyName asmName;
asmName = new AssemblyName();
asmName.Name = "CarLibrary";
Version v = new Version("1.0.0.1");
asmName.Version = v;
Assembly a = Assembly.Load(asmName);
```

要加载 .NET Framework 程序集（而非 .NET），`Assembly.Load()` 参数应指定一个 `PublicKeyToken` 值。在 .NET 中，由于强名称的使用减少，这不是必需的。例如，假设你有一个名为 `FrameworkAssemblyViewer` 的新控制台应用程序项目，该项目引用了 `Microsoft.EntityFrameworkCore` 包。提醒一下，这一切都可以通过 .NET 命令行界面 (CLI) 完成。

```
dotnet new console -lang c# -n FrameworkAssemblyViewer -o .\FrameworkAssemblyViewer -f net6.0
dotnet sln .\Chapter17_AllProjects.sln add .\FrameworkAssemblyViewer
dotnet add .\FrameworkAssemblyViewer package Microsoft.EntityFrameworkCore -v 6.0.0
```

回想一下，当你引用另一个程序集时，该程序集的副本会被复制到引用项目的输出目录中。使用 CLI 构建项目。

```
dotnet build
```



项目创建完成、引用了 `EntityFrameworkCode` 并成功生成后，即可加载并检查该程序集。由于该程序集中的类型数量相当庞大，以下应用程序仅通过一个简单的 LINQ 查询打印出公共枚举的名称：

```
using System.Reflection;

Console.WriteLine("***** The Framework Assembly Reflector App *****\n");

// 加载 Microsoft.EntityFrameworkCore.dll
var displayName =
"Microsoft.EntityFrameworkCore, Version=6.0.0.0, Culture=neutral, PublicKeyToken=a
db9793829ddae60";
Assembly asm = Assembly.Load(displayName);
DisplayInfo(asm);
Console.WriteLine("Done!");
Console.ReadLine();

static void DisplayInfo(Assembly a)
{
    AssemblyName asmNameInfo = a.GetName();
    Console.WriteLine("***** Info about Assembly *****");
    Console.WriteLine($"Asm Name: {asmNameInfo.Name}");
    Console.WriteLine($"Asm Version: {asmNameInfo.Version}");
    Console.WriteLine($"Asm Culture: {asmNameInfo.CultureInfo.DisplayName}");
    Console.WriteLine("\nHere are the public enums:");

    // 使用 LINQ 查询查找公共枚举
    var publicEnums = a.GetTypes().Where(p=>p.IsEnum && p.IsPublic);
    foreach (var pe in publicEnums)
    {
        Console.WriteLine(pe);
    }
}
```

至此，你应该已经了解如何使用 `System.Reflection` 命名空间中的一些核心成员在运行时发现元数据。当然，你可能并不需要经常（甚至永远不需要）构建自定义的对象浏览器。然而，反射服务是许多常见编程活动（包括后期绑定）的基础。

##### 理解后期绑定

简单来说，*后期绑定*是一种技术，它允许你在运行时创建给定类型的实例并调用其成员，而无需在编译时硬编码该类型的存在信息。当构建一个对外部程序集中的类型进行后期绑定的应用程序时，你无需设置对该程序集的引用；因此，调用方的清单中不会直接列出该程序集。

乍一看，后期绑定的价值并不明显。诚然，如果能够对对象进行“早期绑定”（例如，添加程序集引用并使用 C# 的 `new` 关键字分配类型），你应该优先选择这样做。原因之一在于，早期绑定允许你在编译时（而非运行时）确定错误。

尽管如此，后期绑定在你可能构建的任何可扩展应用程序中都扮演着关键角色。在本章稍后的“构建可扩展应用程序”一节中，你将有机会构建这样一个“可扩展”的程序。在此之前，让我们先研究一下 `Activator` 类的作用。

###### System.Activator 类

`System.Activator` 类是 .NET 后期绑定过程的关键。在接下来的示例中，我们只关注 `Activator.CreateInstance()` 方法，该方法用于通过后期绑定创建类型的实例。此方法已被多次重载，以提供极大的灵活性。`CreateInstance()` 成员最简单的变体接受一个有效的 `Type` 对象，该对象描述了你想要动态分配到内存中的实体。

创建一个名为 `LateBindingApp` 的新控制台应用程序项目，并按如下方式更新 `Program.cs` 文件：

```
using System.Reflection;

// 此程序将加载一个外部库，
// 并使用后期绑定创建一个对象。
Console.WriteLine("***** Fun with Late Binding *****");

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

static void CreateUsingLateBinding(Assembly asm)
{
    try
    {
        // 获取 Minivan 类型的元数据。
        Type miniVan = asm.GetType("CarLibrary.MiniVan");

        // 动态创建一个 Minivan 实例。
        object obj = Activator.CreateInstance(miniVan);
        Console.WriteLine("Created a {0} using late binding!", obj);
    }
```



##### 排版后的文本

`catch(Exception ex)`

`{`

`Console.WriteLine(ex.Message);`

`}`

`}`

现在，在运行此应用程序之前，你需要手动将一份 `CarLibrary.dll` 副本放置到新应用程序的项目文件夹中（如果使用 Visual Studio，则放入 `bin\Debug\net6.0` 文件夹）。

**注意** 此示例中**不要**添加对 `CarLibrary.dll` 的引用！后期绑定的全部意义在于，你试图创建一个在编译时未知的对象。

请注意，`Activator.CreateInstance()` 方法返回的是 `System.Object` 类型，而不是强类型的 `MiniVan`。因此，如果你对 `obj` 变量应用点运算符，将无法看到 `MiniVan` 类的任何成员。乍一看，你可能会认为可以通过显式强制转换来解决此问题，如下所示：

```
// 通过强制转换来访问 MiniVan 的成员？
// 不行！编译器错误！
object obj = (MiniVan)Activator.CreateInstance(minivan);
```

然而，由于你的程序尚未添加对 `CarLibrary.dll` 的引用，因此无法使用 C# 的 `using` 关键字导入 `CarLibrary` 命名空间，从而也无法在强制转换操作中使用 `MiniVan` 类型！请记住，后期绑定的全部意义在于创建那些在编译时未知的对象的实例。既然如此，你如何调用存储在 `System.Object` 引用中的 `MiniVan` 对象的底层方法呢？答案当然是使用反射。

## 调用无参数的方法

假设你想调用 `MiniVan` 的 `TurboBoost()` 方法。回想一下，此方法会将引擎状态设置为“熄火”并显示一条信息性消息。第一步是使用 `Type.GetMethod()` 获取 `TurboBoost()` 方法的 `MethodInfo` 对象。然后，从得到的 `MethodInfo` 中，你可以使用 `Invoke()` 调用 `MiniVan.TurboBoost`。`MethodInfo.Invoke()` 要求你传入所有要提供给 `MethodInfo` 所表示方法的参数。这些参数由 `System.Object` 类型的数组表示（因为给定方法的参数可以是任意数量的不同实体）。

鉴于 `TurboBoost()` 不需要任何参数，你可以直接传递 `null`（表示“此方法没有参数”）。按如下方式更新你的 `CreateUsingLateBinding()` 方法（更新内容以粗体显示）：

```
static void CreateUsingLateBinding(Assembly asm)
{
    try
    {
        // 获取 Minivan 类型的元数据。
        Type miniVan = asm.GetType("CarLibrary.MiniVan");

        // 动态创建 Minivan。
        object obj = Activator.CreateInstance(miniVan);
        Console.WriteLine($"使用后期绑定创建了 {obj}！");

        // 获取 TurboBoost 的信息。
        MethodInfo mi = miniVan.GetMethod("TurboBoost");

        // 调用方法（无参数时传入 'null'）。
        mi.Invoke(obj, null);
    }
    catch(Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

此时，你将在控制台中看到引擎爆炸的消息。

## 调用带参数的方法

当你想要使用后期绑定调用需要参数的方法时，应将参数打包成一个松散类型的对象数组。`Car` 类的一个版本带有收音机，并具有以下方法：

```
public void TurnOnRadio(bool musicOn, MusicMediaEnum mm)
    => MessageBox.Show(musicOn ? $"正在播放 {mm}" : "安静时间...");
```

此方法接受两个参数：一个 `Boolean` 类型，表示汽车的音响系统是否应开启；一个 `enum` 类型，表示音乐播放器的类型。回想一下，这个枚举是这样定义的：

```
public enum MusicMediaEnum
{
    musicCd,      // 0
    musicTape,    // 1
    musicRadio,   // 2
    musicMp3      // 3
}
```

以下是 `Program.cs` 文件中的一个新方法，它调用了 `TurnOnRadio()`。请注意，你正在使用 `MusicMediaEnum` 枚举的底层数值来指定一个“收音机”媒体播放器。

```
static void InvokeMethodWithArgsUsingLateBinding(Assembly asm)
{
    try
    {
        // 首先，获取跑车的元数据描述。
```

```csharp
Type sport = asm.GetType("CarLibrary.SportsCar");

// 现在，创建跑车对象。
object obj = Activator.CreateInstance(sport);

// 调用 TurnOnRadio() 方法并传入参数。
MethodInfo mi = sport.GetMethod("TurnOnRadio");
mi.Invoke(obj, new object[] { true, 2 });
}
catch (Exception ex)
{
Console.WriteLine(ex.Message);
}
```

理想情况下，此时你已经能够理解反射、动态加载和后期绑定之间的关系。可以肯定的是，反射 API 还提供了许多此处未涵盖的额外功能，但如果你感兴趣，应该已经具备了深入探究的基础。

你或许仍然会疑惑，究竟*何时*才应在自己的应用程序中使用这些技术。本章稍后介绍的“可扩展应用程序”将为你阐明这一问题；不过，接下来要探讨的主题是 .NET 特性的作用。

## 理解 .NET 特性的作用

如本章开头所述，.NET 编译器的作用之一是为所有定义和引用的类型生成元数据描述。除了程序集中包含的这些标准元数据之外，.NET 平台还提供了一种方式，允许程序员使用*特性*将额外的元数据嵌入到程序集中。简而言之，特性不过是可应用于给定类型（类、接口、结构等）、成员（属性、方法等）、程序集或模块的代码注释。

.NET 特性是扩展了抽象基类 `System.Attribute` 的类类型。在探索 .NET 命名空间时，你会发现许多可在应用程序中使用的预定义特性。此外，你也可以通过创建从 `Attribute` 派生的新类型，自由构建自定义特性，以进一步限定类型的行为。.NET 基类库在不同命名空间中提供了多种特性。表 17-3 列出了部分预定义特性——但*绝对*不是全部。

**表 17-3.** 预定义特性小览

| 特性 | 含义 |
|-----------|----------------|
| `[CLSCompliant]` | 强制被标注的项符合公共语言规范（CLS）的规则。请记住，符合 CLS 的类型可确保在所有 .NET 编程语言中无缝使用。 |
| `[DllImport]` | 允许 .NET 代码调用任何基于非托管 C 或 C++ 的代码库，包括底层操作系统的 API。 |
| `[Obsolete]` | 标记已弃用的类型或成员。如果其他程序员尝试使用此类项，他们将收到编译器警告，说明其用法错误。 |

需要理解的是，当你在代码中应用特性时，嵌入的元数据本质上毫无用处，除非其他软件显式地反射这些信息。如果不是这种情况，嵌入在程序集中的元数据片段将被忽略，且完全无害。

### 特性的消费者

正如你所料，.NET Framework 附带了大量确实会查找各种特性的实用工具。C# 编译器（`csc.exe`）本身已被预先编程，可在编译过程中发现各种特性的存在。例如，如果 C# 编译器遇到 `[CLSCompliant]` 特性，它会自动检查被标注的项，确保其仅公开符合 CLS 的构造。再举一个例子，如果 C# 编译器发现某个项被标注了 `[Obsolete]` 特性，它会显示一条编译器警告。

除了开发工具之外，.NET 基类库中的许多方法也被预先编程，用于反射特定的特性。第 19 章将介绍 XML 和 JSON 序列化，两者都使用特性来控制序列化过程。

最后，你可以自由构建应用程序，使其能够反射你自己的自定义特性，以及 .NET 基类库中的任何特性。通过这样做，你实际上可以创建一组被特定程序集理解的“关键字”。

### 在 C# 中应用特性

为了演示在 C# 中应用特性的过程，创建一个名为 `ApplyingAttributes` 的新控制台应用程序项目，并添加对 `System.Text.Json` NuGet 包的引用。更新 `Program.cs` 文件，使其包含以下全局 using 语句：

```csharp
global using System.Text.Json.Serialization;
global using System.Xml.Serialization;
```

假设你想构建一个名为 `Motorcycle` 的类，该类可以持久化为 JSON 格式。如果你有一个不应导出为 JSON 的字段，可以应用 `[JsonIgnore]` 特性。

```csharp
namespace ApplyingAttributes;

public class Motorcycle
{
    [JsonIgnore]
    public float weightOfCurrentPassengers;

    // 这些字段仍然可序列化。
    public bool hasRadioSystem;
    public bool hasHeadSet;
    public bool hasSissyBar;
}
```

**注意：** 特性应用于“紧随其后的”项。

此时，无需关心对象序列化的实际过程（同样，第 19 章将详细探讨）。只需注意，当你想应用一个特性时，特性名称被放在方括号之间。

正如你所料，单个项可以被多个特性标注。假设你有一个旧的 C# 类类型（`HorseAndBuggy`），它被标注了自定义 XML 命名空间。随着时间的推移，代码库发生了变化，该类在当前开发中已被视为过时。与其从代码库中删除该类定义（并冒着破坏现有软件的风险），不如使用 `[Obsolete]` 特性标记该类。要为单个项应用多个特性，只需使用逗号分隔的列表，如下所示：

```csharp
namespace ApplyingAttributes;

[XmlRoot(Namespace = "http://www.MyCompany.com"), Obsolete("使用其他交通工具！")]
public class HorseAndBuggy
{
    // ...
}
```

或者，你也可以通过堆叠每个特性来为单个项应用多个特性，如下所示：

```csharp
[XmlRoot(Namespace = "http://www.MyCompany.com")]
[Obsolete("使用其他交通工具！")]
public class HorseAndBuggy
{
    // ...
}
```

### C# 特性简写表示法

如果你查阅过 .NET 文档，可能会注意到 `[Obsolete]` 特性的实际类名是 `ObsoleteAttribute`，而不是 `Obsolete`。按照命名约定，所有 .NET 特性（包括你可能自己创建的自定义特性）都以 `Attribute` 标记作为后缀。然而，为了简化应用特性的过程，C# 语言不要求你键入 `Attribute` 后缀。鉴于此，以下 `HorseAndBuggy` 类型的迭代版本与前面的示例完全相同（只是多敲了几个键）：

```csharp
[XmlRootAttribute(Namespace = "http://www.MyCompany.com")]
[ObsoleteAttribute("使用其他交通工具！")]
public class HorseAndBuggy
{
    // ...
}
```

请注意，这是 C# 提供的一种便利。并非所有 .NET 语言都支持这种简写特性语法。

### 为特性指定构造函数参数

注意，`[Obsolete]` 特性可以接受看似构造函数参数的内容。如果你查看 `[Obsolete]` 特性的正式定义，会发现该类确实提供了一个接收 `System.String` 的构造函数。

```csharp
public sealed class ObsoleteAttribute : Attribute
{
    public ObsoleteAttribute();
    public ObsoleteAttribute(string? message);
    public ObsoleteAttribute(string? message, bool error);
    public string? Message { get; }
    public bool IsError { get; }
    public string DiagnosticId { get; set; }
    public string UrlFormat { get; set; }
}
```


理解：当你为特性提供构造函数参数时，该特性在参数被另一个类型或外部工具反射之前，*不会*被分配到内存中。在特性级别定义的字符串数据只是作为元数据片段存储在程序集中。

## `Obsolete` 特性实战

现在 `HorseAndBuggy` 已被标记为过时，如果你尝试实例化该类型：

```csharp
using ApplyingAttributes;

Console.WriteLine("Hello World!");

HorseAndBuggy mule = new HorseAndBuggy();
```

你会发现编译器会发出警告。该警告的编号为 CS0618，并且消息中包含传入特性的信息：

```
'HorseAndBuggy' is obsolete: 'Use another vehicle!'
```

Visual Studio 和 Visual Studio Code 也通过 IntelliSense 提供帮助，这些信息是通过反射获取的。图 17-1 展示了 Visual Studio 中 `Obsolete` 特性在 IntelliSense 中的效果，图 17-2 展示了 Visual Studio 代码编辑器中更详细的消息。请注意，两者都使用了术语 *deprecated* 而不是 *obsolete*。

![图 17-1](img/index-733_1.jpg)
![图 17-2](img/index-733_2.png)
![图 17-3](img/index-733_3.jpg)
![图 17-4](img/index-733_4.jpg)

**图 17-1.** Visual Studio 中特性实战  
**图 17-2.** 在 Visual Studio 编辑器窗口中悬停在 `Obsolete` 类型上

图 17-3 和图 17-4 展示了 Visual Studio Code 中 `Obsolete` 特性的效果。

**图 17-3.** Visual Studio Code 中特性实战  
**图 17-4.** 在 Visual Studio Code 编辑器中悬停在 `Obsolete` 类型上

理想情况下，此时你应该理解关于 .NET 特性的以下关键点：

- 特性是派生自 `System.Attribute` 的类。
- 特性会生成嵌入的元数据。
- 特性基本上是无用的，直到另一个代理（包括 IDE）对它们进行反射。
- 在 C# 中，特性使用方括号应用。

接下来，让我们探讨如何构建自己的自定义特性，以及如何编写自定义软件来反射嵌入的元数据。

## 构建自定义特性

构建自定义特性的第一步是创建一个派生自 `System.Attribute` 的新类。为了与本书贯穿始终的汽车主题保持一致，假设你创建了一个名为 `AttributedCarLibrary` 的新 C# 类库项目。

该程序集将定义一些车辆，每辆车都使用一个名为 `VehicleDescriptionAttribute` 的自定义特性来描述，如下所示：

```csharp
namespace AttributedCarLibrary;

// 一个自定义特性。
public sealed class VehicleDescriptionAttribute : Attribute
{
    public string Description { get; set; }

    public VehicleDescriptionAttribute(string description)
        => Description = description;

    public VehicleDescriptionAttribute() { }
}
```

如你所见，`VehicleDescriptionAttribute` 使用自动属性（`Description`）维护一段字符串数据。除了这个类派生自 `System.Attribute` 之外，这个类定义没有任何特别之处。

> **注意**：出于安全原因，.NET 最佳实践建议将所有自定义特性设计为密封类。事实上，Visual Studio 和 Visual Studio Code 都提供了一个名为 `Attribute` 的代码片段，它会在你的代码窗口中搭建一个新的派生自 `System.Attribute` 的类。你可以通过键入代码片段名称并按 Tab 键来展开任何代码片段。

## 应用自定义特性

鉴于 `VehicleDescriptionAttribute` 派生自 `System.Attribute`，你现在可以按需为你的车辆添加注解。为了测试，将以下类添加到你的新类库中：

```csharp
// Motorcycle.cs
namespace AttributedCarLibrary;

// 使用“命名属性”分配描述。
[VehicleDescription(Description = "My rocking Harley")]
public class Motorcycle
{
}

// HorseAndBuggy.cs
```


```csharp
namespace AttributedCarLibrary;

[Obsolete ("使用其他车辆！")]
```

#### 第 17 章：类型反射、后期绑定、特性与动态类型

```csharp
[VehicleDescription("那匹老灰马，已不复当年之勇...")]
public class HorseAndBuggy
{
}

//Winnebago.cs
namespace AttributedCarLibrary;

[VehicleDescription("一辆非常长、速度慢但功能丰富的汽车")]
public class Winnebago
{
}
```

## 命名属性语法

请注意，`Motorcycle`的描述是通过一种称为*命名属性*的新特性语法来赋值的。在第一个`[VehicleDescription]`特性的构造函数中，你通过`Description`属性设置了底层字符串数据。如果外部代理通过反射检查此特性，该值将被传入`Description`属性（仅当特性提供了可写的.NET 属性时，命名属性语法才合法）。

相比之下，`HorseAndBuggy`和`Winnebago`类型并未使用命名属性语法，而是直接通过自定义构造函数传递字符串数据。无论如何，一旦编译了`AttributedCarLibrary`程序集，就可以使用`ildasm.exe`查看注入到类型中的元数据描述。例如，以下内容展示了`Winnebago`类的嵌入描述：

```
// 自定义特性 #1
// -------------------------------------------------------
// 自定义特性类型: 06000005
// 自定义特性名称: AttributedCarLibrary.VehicleDescriptionAttribute :: instance void
.ctor(class System.String)
// 长度: 45
// 值 : 01 00 28 41 20 76 65 72 79 20 6c 6f 6e 67 2c 20 > (A very long, <
//        : 73 6c 6f 77 2c 20 62 75 74 20 66 65 61 74 75 72 >slow, but feature<
//        : 65 2d 72 69 63 68 20 61 75 74 6f 00 00             >e-rich auto <
// ctor args: ("一辆非常长、速度慢但功能丰富的汽车")
```

## 限制特性使用范围

默认情况下，自定义特性可以应用于代码的几乎任何方面（方法、类、属性等）。因此，如果合理，你可以使用`VehicleDescription`来限定方法、属性或字段（以及其他元素）。

```csharp
[VehicleDescription("一辆非常长、速度慢但功能丰富的汽车")]
public class Winnebago
{
    [VehicleDescription("我的摇滚 CD 播放器")]
    public void PlayMusic(bool On)
    {
        ...
    }
}
```

在某些情况下，这正是你所需的行为。但其他时候，你可能希望构建一个只能应用于特定代码元素的自定义特性。如果要限制自定义特性的作用范围，你需要在自定义特性的定义上应用`[AttributeUsage]`特性。`[AttributeUsage]`特性允许你通过`AttributeTargets`枚举提供任意值的组合（通过 OR 运算），如下所示：

```csharp
// 此枚举定义了特性的可能目标。
public enum AttributeTargets
{
    All, Assembly, Class, Constructor,
    Delegate, Enum, Event, Field, GenericParameter,
    Interface, Method, Module, Parameter,
    Property, ReturnValue, Struct
}
```

此外，`[AttributeUsage]`还允许你可选地设置一个命名属性（`AllowMultiple`），用于指定该特性是否可以多次应用于同一项（默认值为`false`）。同样，`[AttributeUsage]`允许你通过`Inherited`命名属性（默认值为`true`）来设定派生类是否应继承该特性。

为了规定`[VehicleDescription]`特性只能应用于类或结构一次，你可以按如下方式更新`VehicleDescriptionAttribute`定义：

```csharp
// 这次，我们使用 AttributeUsage 特性
// 来注解我们的自定义特性。
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Struct, Inherited = false)]
public sealed class VehicleDescriptionAttribute : System.Attribute
{
    ...
}
```

这样一来，如果开发者试图将`[VehicleDescription]`特性应用于类或结构之外的任何元素，就会收到编译时错误。

## 程序集级特性
```



也可以使用`[assembly:]`标签将特性应用于给定程序集中的所有类型。例如，假设你想确保程序集中定义的每个公共类型的每个公共成员都符合 CLS 规范。为此，只需在任何 C# 源代码文件的顶部（在任何命名空间声明之外）添加以下程序集级特性，如下所示：

```
[assembly: CLSCompliant]
namespace AttributedCarLibrary;
...
```

**注意**：所有程序集级或模块级特性必须列在任何命名空间作用域之外。

### 为程序集特性使用单独的文件

另一种方法是在项目中添加一个名为`AssemblyAttributes.cs`的新文件（任何名称都可以，但该名称能传达文件的用途），并将程序集级特性放在该文件中。在 .NET Framework 中，建议使用`AssemblyInfo.cs`；然而，在 .NET (Core) 中，该文件无法使用。将特性放在单独的文件中，可以使其他开发者更容易找到应用于项目的特性。

**注意**：.NET 中有两个重大变化。第一，`AssemblyInfo.cs`文件现在由项目属性自动生成，不供开发者使用。第二（也是相关的）变化是，许多以前的程序集级特性（`Version`、`Company`等）已被项目文件中的属性所取代。

创建一个名为`AssemblyAttributes.cs`的新文件，并将其更新为以下内容：

```
// 首先列出 "using" 语句。
// 现在列出任何程序集级或模块级特性。
// 对此程序集中的所有公共类型强制执行 CLS 合规性。
[assembly: CLSCompliant(true)]
```

如果你现在添加一些不符合 CLS 规范的代码（例如公开的无符号数据点），你将收到编译器警告。

```
// Ulong 类型与 CLS 不兼容。
public class Winnebago
{
    public ulong notCompliant;
}
```

### 为程序集特性使用项目文件

如第 [16](https://doi.org/10.1007/978-1-4842-7869-7_16) 章中关于`InternalsVisibleToAttribute`所示，程序集特性也可以添加到项目文件中。但有一个限制，即只有单字符串参数的特性才能以这种方式使用。对于可以在项目属性的“包”选项卡上设置的属性来说，情况确实如此。

**注意**：在撰写本文时，MSBuild GitHub 仓库中正在积极讨论关于增加对非字符串参数支持的功能。这将使得`CLSCompliant`特性能够通过项目文件而不是`*.cs`文件来添加。

继续设置一些属性（例如`Authors`、`Description`），方法是在解决方案资源管理器中右键单击项目，选择“属性”，然后单击“包”。另外，像你在第 [16](https://doi.org/10.1007/978-1-4842-7869-7_16) 章中所做的那样，添加`InternalsVisibleToAttribute`。你的项目文件现在看起来像这样：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>disable</Nullable>
    <Authors>Philip Japikse</Authors>
    <Company>Apress</Company>
    <Description>This is a simple car library with attributes</Description>
  </PropertyGroup>
</Project>
```

编译项目后，导航到`\obj\Debug\net6.0`目录，查找`AttributedCarLibrary.AssemblyInfo.cs`文件。打开它，你会看到这些属性以特性的形式存在（不幸的是，这种格式不太易读）。

```
using System;
using System.Reflection;

[assembly: System.Runtime.CompilerServices.InternalsVisibleToAttribute("CSharpCarClient")]
[assembly: System.Reflection.AssemblyCompanyAttribute("Philip Japikse")]
[assembly: System.Reflection.AssemblyConfigurationAttribute("Debug")]
[assembly: System.Reflection.AssemblyDescriptionAttribute("This is a sample car library with attributes")]
```



[assembly: System.Reflection.AssemblyFileVersionAttribute("1.0.0.0")]

[assembly: System.Reflection.AssemblyInformationalVersionAttribute("1.0.0")]

[assembly: System.Reflection.AssemblyProductAttribute("AttributedCarLibrary")]

[assembly: System.Reflection.AssemblyTitleAttribute("AttributedCarLibrary")]

[assembly: System.Reflection.AssemblyVersionAttribute("1.0.0.0")]

作为程序集属性的最后说明，如果你希望自行管理该过程，可以关闭 `AssemblyInfo.cs` 类的生成。

## 使用早期绑定反射特性

请记住，特性本身并无大用，直到另一段软件反射出它的值。一旦发现某个给定的特性，该软件就可以采取任何必要的行动。

现在，与任何应用程序一样，这段“另一段软件”可以使用早期绑定或晚期绑定来发现自定义特性的存在。如果你想使用早期绑定，需要客户端应用程序在编译时拥有该特性的定义（本例中为 `VehicleDescriptionAttribute`）。鉴于 `AttributedCarLibrary` 程序集已将该自定义特性定义为公共类，早期绑定是最佳选择。

为了演示反射自定义特性的过程，请在解决方案中添加一个名为 `VehicleDescriptionAttributeReader` 的新 C# 控制台应用程序项目。接下来，添加对 `AttributedCarLibrary` 项目的引用。使用 CLI 执行以下命令（每条命令必须独占一行）：

```
dotnet new console -lang c# -n VehicleDescriptionAttributeReader -o .\VehicleDescriptionAttributeReader -f net6.0
dotnet sln .\Chapter17_AllProjects.sln add .\VehicleDescriptionAttributeReader
dotnet add VehicleDescriptionAttributeReader reference .\AttributedCarLibrary
```

用以下代码更新 `Program.cs` 文件：

```csharp
using AttributedCarLibrary;

Console.WriteLine("***** VehicleDescriptionAttribute 的值 *****\n");

ReflectOnAttributesUsingEarlyBinding();

Console.ReadLine();

static void ReflectOnAttributesUsingEarlyBinding()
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
```

`Type.GetCustomAttributes()` 方法返回一个 `object` 数组，该数组表示应用于由 `Type` 表示的成员的所有特性（`Boolean` 参数控制搜索是否应沿继承链向上扩展）。获取特性列表后，遍历每个 `VehicleDescriptionAttribute` 类，并打印出通过 `Description` 属性获取的值。

## 使用晚期绑定反射特性

前面的示例使用早期绑定来打印 `Winnebago` 类型的车辆描述数据。之所以可行，是因为 `VehicleDescriptionAttribute` 类类型在 `AttributedCarLibrary` 程序集中被定义为公共成员。也可以使用动态加载和晚期绑定来反射特性。

在解决方案中添加一个名为 `VehicleDescriptionAttributeReaderLateBinding` 的新项目，将其设置为启动项目，并将 `AttributedCarLibrary.dll` 复制到项目的文件夹中（如果使用 Visual Studio，则复制到 `\bin\Debug\net6.0` 文件夹）。现在，按如下方式更新你的 `Program.cs` 文件：

```csharp
using System.Reflection;

Console.WriteLine("***** VehicleDescriptionAttribute 的值 *****\n");

ReflectAttributesUsingLateBinding();

Console.ReadLine();

static void ReflectAttributesUsingLateBinding()
{
    try
    {
        // 加载 AttributedCarLibrary 的本地副本。
        Assembly asm = Assembly.LoadFrom("AttributedCarLibrary");

        // 获取 VehicleDescriptionAttribute 的类型信息。
        Type vehicleDesc =
            asm.GetType("AttributedCarLibrary.VehicleDescriptionAttribute");
```


```csharp
// 获取 Description 属性的类型信息。
PropertyInfo propDesc = vehicleDesc.GetProperty("Description");

// 获取程序集中的所有类型。
Type[] types = asm.GetTypes();

// 遍历每个类型，获取所有 VehicleDescriptionAttributes。
foreach (Type t in types)
{
    object[] objs = t.GetCustomAttributes(vehicleDesc, false);

    // 遍历每个 VehicleDescriptionAttribute，并使用后期绑定打印描述。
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
```

如果你能跟上本章中的示例，这段代码应该（或多或少）是不言自明的。唯一值得注意的地方是使用了 `PropertyInfo.GetValue()` 方法，该方法用于触发属性的访问器。以下是当前示例的输出：

```
***** Value of VehicleDescriptionAttribute *****
-> Motorcycle: My rocking Harley
-> HorseAndBuggy: The old gray mare, she ain't what she used to be...
-> Winnebago: A very long, slow, but feature-rich auto
```

##### 第 17 章：类型反射、后期绑定、特性和动态类型

### 全面理解反射、后期绑定和自定义特性

尽管你已经看到了大量实际运用这些技术的示例，但你可能仍然想知道在程序中何时使用反射、动态加载、后期绑定和自定义特性。诚然，这些主题在编程中可能显得有些学术化（根据你的观点，这可能是好事也可能是坏事）。为了将这些主题与现实场景联系起来，你需要一个扎实的示例。假设你正在一个编程团队中，该团队正在构建一个具有以下要求的应用程序：

> 该产品必须能够通过额外的第三方工具进行扩展。

*可扩展*究竟是什么意思？想想 Visual Studio 或 Visual Studio Code 这些 IDE。在开发这些应用程序时，代码库中插入了各种“钩子”，以允许其他软件供应商将自定义模块“卡入”（或插入）到 IDE 中。显然，Visual Studio/Visual Studio Code 开发团队无法设置对尚未开发的外部 .NET 程序集的引用（因此无法进行早期绑定），那么应用程序究竟如何提供所需的钩子呢？以下是解决此问题的一种可能方法：

1.  首先，一个可扩展的应用程序必须提供某种输入机制，允许用户指定要插入的模块（例如对话框或命令行标志）。这需要*动态加载*。
2.  其次，一个可扩展的应用程序必须能够确定该模块是否支持正确的功能（例如一组必需的接口）以插入到环境中。这需要*反射*。
3.  最后，一个可扩展的应用程序必须获取对所需基础设施（例如一组接口类型）的引用，并调用成员以触发底层功能。这可能需要*后期绑定*。

简而言之，如果可扩展的应用程序已预先编程以查询特定接口，它就能在运行时确定该类型是否可以被激活。一旦通过了此验证测试，所讨论的类型可能支持额外的接口，这些接口为其功能提供了多态结构。这正是 Visual Studio 团队采用的方法，而且不管你此刻怎么想，这其实一点也不难！

### 构建一个可扩展的应用程序

在接下来的章节中，我将带你通过一个示例，该示例演示了构建一个可以通过外部程序集功能进行增强的应用程序的过程。作为路线图，这个可扩展的应用程序包含以下程序集：

- `CommonSnappableTypes.dll`：该程序集包含每个插件对象将使用的类型定义，并将被 Windows 窗体应用程序直接引用。


• `CSharpSnapIn.dll`：一个用 C# 编写的管理单元，利用了 `CommonSnappableTypes.dll` 中的类型。
• `VBSnapIn.dll`：一个用 Visual Basic 编写的管理单元，利用了 `CommonSnappableTypes.dll` 中的类型。
• `MyExtendableApp.exe`：一个控制台应用程序，可通过每个管理单元的功能进行扩展。

#### 第 17 章：类型反射、后期绑定、特性与动态类型

此应用程序将使用动态加载、反射和后期绑定，动态获取其事先未知的程序集的功能。

**注意：** 你可能会想：“我的老板从未让我构建过控制台应用程序”，你很可能是对的！用 C# 构建的业务线应用程序通常属于智能客户端（WinForms 或 WPF）、Web 应用程序/RESTful 服务（ASP.NET Core）或无头进程（Azure Functions、Windows 服务等）的范畴。我们使用控制台应用程序是为了专注于示例中的特定概念，在本例中即动态加载、反射和后期绑定。在本书后续部分，你将使用 WPF 和 ASP.NET Core 探索“真正的”面向用户的应用程序。

## 构建多项目 ExtendableApp 解决方案

到目前为止，本书中的大多数应用程序都是独立项目，只有少数例外（如前一个示例）。这样做是为了保持示例的简单性和专注性。然而，在实际开发中，你通常会在一个解决方案中处理多个项目。

### 使用 CLI 创建解决方案和项目

要开始使用 CLI，请输入以下命令来创建新解决方案、类库和控制台应用程序，以及项目引用：

```
dotnet new sln -n Chapter17_ExtendableApp
dotnet new classlib -lang c# -n CommonSnappableTypes -o .\CommonSnappableTypes -f net6.0
dotnet sln .\Chapter17_ExtendableApp.sln add .\CommonSnappableTypes
dotnet new classlib -lang c# -n CSharpSnapIn -o .\CSharpSnapIn -f net6.0
dotnet sln .\Chapter17_ExtendableApp.sln add .\CSharpSnapIn
dotnet add CSharpSnapin reference CommonSnappableTypes
dotnet new classlib -lang vb -n VBSnapIn -o .\VBSnapIn -f net6.0
dotnet sln .\Chapter17_ExtendableApp.sln add .\VBSnapIn
dotnet add VBSnapIn reference CommonSnappableTypes
dotnet new console -lang c# -n MyExtendableApp -o .\MyExtendableApp -f net6.0
dotnet sln .\Chapter17_ExtendableApp.sln add .\MyExtendableApp
dotnet add MyExtendableApp reference CommonSnappableTypes
```

### 在项目文件中添加生成后事件

当项目生成时（无论是从 Visual Studio 还是从命令行），都可以挂接事件。例如，我们希望在每次成功生成后，将两个管理单元程序集复制到控制台应用程序项目目录（使用 `dotnet run` 调试时）和控制台应用程序输出目录（使用 Visual Studio 调试时）。为此，我们将利用几个内置宏。

![](img/index-743_1.jpg)

如果你使用的是 Visual Studio，请将此标记块复制到 `CSharpSnapIn.csproj` 和 `VBSnapIn.vbproj` 文件中，该标记会将编译后的程序集复制到 `MyExtendableApp` 输出目录（`MyExtendableApp\bin\debug\net6.0`）：

```xml
<Target Name="PostBuild" AfterTargets="PostBuildEvent">
  <Exec Command="copy $(TargetPath) $(SolutionDir)MyExtendableApp\$(OutDir)$(TargetFileName) /Y" />
</Target>
```

如果你使用的是 Visual Studio Code，请将此标记块复制到 `CSharpSnapIn.csproj` 和 `VBSnapIn.vbproj` 文件中，该标记会将编译后的程序集复制到 `MyExtendableApp` 项目目录：

```xml
<Target Name="PostBuild" AfterTargets="PostBuildEvent">
  <Exec Command="copy $(TargetPath) $(ProjectDir)..\MyExtendableApp\$(TargetFileName) /Y" />
</Target>
```

现在，当每个项目生成时，其程序集也会被复制到 `MyExtendableApp` 的目标目录中。

### 使用 Visual Studio 创建解决方案和项目

回想一下，默认情况下，Visual Studio 会将解决方案命名为与该解决方案中创建的第一个项目相同的名称。



不过，你可以轻松更改解决方案的名称，如图 17-5 所示。

***图 17-5.** 创建 `CommonSnappableTypes` 项目和 `ExtendableApp` 解决方案*

## 第 17 章：类型反射、晚期绑定、特性与动态类型

要创建 `ExtendableApp` 解决方案，首先选择 **文件 ➤ 新建项目** 以加载 **新建项目** 对话框。选择 **类库** 并输入名称 `CommonSnappableTypes`。在单击 **确定** 之前，输入解决方案名称 `ExtendableApp`，如图 17-5 所示。

要向解决方案中添加另一个项目，请在 **解决方案资源管理器** 中右键单击解决方案名称（`ExtendableApp`）（或单击 **文件 ➤ 添加 ➤ 新建项目**），然后选择 **添加 ➤ 新建项目**。当向现有解决方案中添加另一个项目时，**添加新项目** 对话框会略有不同；解决方案选项不再显示，因此你只会看到项目信息（名称和位置）。将类库项目命名为 `CSharpSnapIn`，然后单击 **创建**。

接下来，从 `CSharpSnapIn` 项目中添加对 `CommonSnappableTypes` 项目的引用。在 Visual Studio 中，右键单击 `CSharpSnapIn` 项目并选择 **添加 ➤ 项目引用**。在 **引用管理器** 对话框中，从左侧选择 **项目 ➤ 解决方案**（如果尚未选择），然后选中 `CommonSnappableTypes` 旁边的复选框。

为新的 Visual Basic 类库（`VBSnapIn`）重复此过程，该库引用 `CommonSnappableTypes` 项目。

最后要添加的项目是一个名为 `MyExtendableApp` 的 .NET 控制台应用。添加对 `CommonSnappableTypes` 项目的引用，并将控制台应用设置为解决方案的启动项目。为此，请在 **解决方案资源管理器** 中右键单击 `MyExtendableApp` 项目，然后选择 **设为启动项目**。

> **注意：** 如果你右键单击 `ExtendableApp` 解决方案而不是其中一个项目，则显示的上下文菜单选项是 **设置启动项目**。除了在单击 **运行** 时只执行一个项目外，你还可以设置多个项目同时执行。这将在后续章节中演示。

### 设置项目生成依赖项

当 Visual Studio 收到运行解决方案的命令时，如果检测到任何更改，则会生成启动项目和所有被引用的项目；但是，任何未被引用的项目都*不会*生成。这可以通过设置项目依赖项来更改。为此，请在 **解决方案资源管理器** 中右键单击解决方案，选择 **项目生成顺序**，然后在弹出的对话框中选择 **依赖项** 选项卡，并将项目更改为 `MyExtendableApp`。

请注意，`CommonSnappableTypes` 项目已被选中且复选框处于禁用状态。这是因为它是直接引用的。同时选中 `CSharpSnapIn` 和 `VBSnapIn` 项目的复选框，如图 17-6 所示。

![](img/index-745_1.png)

***图 17-6.** 访问 **项目生成顺序** 上下文菜单*

现在，每次生成 `MyExtendableApp` 项目时，`CSharpSnapIn` 和 `VBSnapIn` 项目也会随之生成。

### 添加生成后事件

打开 `CSharpSnapIn` 的项目属性（在 **解决方案资源管理器** 中右键单击并选择 **属性**），然后导航到 **生成事件** 页面（C#）。单击 **编辑后期生成** 按钮，然后单击 **宏>>**。在这里你可以看到可用的宏，它们都指向路径和/或文件名。在生成事件中使用这些宏的优势在于，它们与机器无关，并且基于相对路径工作。例如，我在一个名为 `c-sharp-wf\code\chapter17\` 的目录中工作。你可能（并且很可能）使用不同的目录。通过使用宏，MSBuild 将始终使用相对于 `*.csproj` 文件的正确路径。

在 **后期生成** 框中，输入以下内容（分两行）：

```
copy $(TargetPath) $(SolutionDir)MyExtendableApp\$(OutDir)$(TargetFileName) /Y
copy $(TargetPath) $(SolutionDir)MyExtendableApp\$(TargetFileName) /Y
```



对 `VBSnapIn` 项目执行相同操作，唯一的区别是属性页名为 `Compile`，并且你可以从该页面点击 `Build Events` 按钮。

添加这些生成后事件命令后，每次编译程序集时，每个程序集都会被复制到 `MyExtendableApp` 的项目目录和输出目录中。

##### 第 17 章：类型反射、后期绑定、特性和动态类型

### 构建 `CommonSnappableTypes.dll`

在 `CommonSnappableTypes` 项目中，删除默认的 `Class1.cs` 文件，添加一个名为 `IAppFunctionality.cs` 的新接口文件，并将文件内容更新如下：

```csharp
namespace CommonSnappableTypes;

public interface IAppFunctionality
{
    void DoIt();
}
```

添加一个名为 `CompanyInfoAttribute.cs` 的类文件，并将其内容更新如下：

```csharp
namespace CommonSnappableTypes;

[AttributeUsage(AttributeTargets.Class)]
public sealed class CompanyInfoAttribute : System.Attribute
{
    public string CompanyName { get; set; }
    public string CompanyUrl { get; set; }
}
```

`IAppFunctionality` 接口为所有可被可扩展应用程序使用的插件提供了一个多态接口。鉴于本示例仅为说明性质，你只提供了一个名为 `DoIt()` 的方法。

`CompanyInfoAttribute` 类型是一个自定义特性，可以应用于任何希望被容器集成的类类型。从该类的定义可以看出，`[CompanyInfo]` 允许插件的开发者提供关于组件来源的一些基本信息。

### 构建 C# 插件

在 `CSharpSnapIn` 项目中，删除 `Class1.cs` 文件，并添加一个名为 `CSharpModule.cs` 的新文件。将代码更新为以下内容：

```csharp
using CommonSnappableTypes;

namespace CSharpSnapIn;

[CompanyInfo(CompanyName = "FooBar", CompanyUrl = "www.FooBar.com")]
public class CSharpModule : IAppFunctionality
{
    void IAppFunctionality.DoIt()
    {
        Console.WriteLine("You have just used the C# snap-in!");
    }
}
```

请注意，在实现 `IAppFunctionality` 接口时，我选择了使用显式接口实现（参见第 [8](https://doi.org/10.1007/978-1-4842-7869-7_8) 章）。这不是必须的；然而，这样做的目的是，系统中唯一需要直接与此接口类型交互的部分是宿主应用程序。通过显式实现此接口，`DoIt()` 方法不会直接从 `CSharpModule` 类型中暴露出来。

### 构建 Visual Basic 插件

接下来处理 `VBSnapIn` 项目，删除 `Class1.vb` 文件，并添加一个名为 `VBSnapIn.vb` 的新文件。代码（同样）有意保持简单。

```vb
Imports CommonSnappableTypes

<CompanyInfo(CompanyName:="Chucky's Software", CompanyUrl:="www.ChuckySoft.com")> 
Public Class VBSnapIn
    Implements IAppFunctionality

    Public Sub DoIt() Implements CommonSnappableTypes.IAppFunctionality.DoIt
        Console.WriteLine("You have just used the VB snap in!")
    End Sub
End Class
```

请注意，在 Visual Basic 语法中应用特性需要使用尖括号（`< >`）而不是方括号（`[ ]`）。另外，`Implements` 关键字用于在给定的类或结构上实现接口类型。

### 为 `ExtendableApp` 添加代码

最后一个需要更新的项目是 C# 控制台应用程序（`MyExtendableApp`）。将 `MyExtendableApp` 控制台应用程序添加到解决方案中并将其设置为启动项目后，添加对 `CommonSnappableTypes` 项目的引用，但**不要**添加对 `CSharpSnapIn.dll` 或 `VBSnapIn.dll` 项目的引用。

首先，将 `Program.cs` 类顶部的 `using` 语句更新为以下内容：

```csharp
using System.Reflection;
using CommonSnappableTypes;
```

`LoadExternalModule()` 方法执行以下任务：

- 将选定的程序集动态加载到内存中
- 确定该程序集是否包含任何实现了 `IAppFunctionality` 的类型
- 使用后期绑定创建该类型

如果找到了实现 `IAppFunctionality` 的类型，则会调用 `DoIt()` 方法，然后将其发送到 `DisplayCompanyData()` 方法，以输出从反射类型中获取的附加信息。



```csharp
static void LoadExternalModule(string assemblyName)
{
    Assembly theSnapInAsm = null;
    try
    {
        // 动态加载所选程序集。
        theSnapInAsm = Assembly.LoadFrom(assemblyName);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"加载管理单元时出错：{ex.Message}");
        return;
    }

    // 获取程序集中所有兼容 IAppFunctionality 的类。
    var theClassTypes = theSnapInAsm
        .GetTypes()
        .Where(t => t.IsClass && (t.GetInterface("IAppFunctionality") != null))
        .ToList();

    if (!theClassTypes.Any())
    {
        Console.WriteLine("没有类实现 IAppFunctionality！");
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
static void DisplayCompanyData(Type t)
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

最后，将顶层语句更新为以下内容：

```csharp
Console.WriteLine("***** 欢迎使用 MyTypeViewer *****");
string typeName = "";

do
{
    Console.WriteLine("\n 输入要加载的管理单元");
    Console.Write("或输入 Q 退出：");

    // 获取类型名称。
    typeName = Console.ReadLine();

    // 用户是否想退出？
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
        Console.WriteLine("抱歉，找不到管理单元");
    }
}
while (true);
```

示例应用程序到此结束。运行应用程序时，输入 `VBSnapIn` 或 `CSharpSnapIn`，即可查看程序运行效果。请注意，虽然 C# 区分大小写，但在使用反射时，大小写无关紧要。`CSharpSnapIn` 和 `csharpsnapin` 都能正常工作。

至此，我们对后期绑定的探讨就结束了。接下来将探索 C# 中的动态类型。

## C# dynamic 关键字的作用

在[第 3 章](https://doi.org/10.1007/978-1-4842-7869-7_3)中，你了解了 `var` 关键字，它允许你定义局部变量，其底层数据类型在编译时根据初始赋值确定（回想一下，这被称为*隐式类型*）。一旦完成初始赋值，你就拥有了一个强类型变量，任何尝试分配不兼容值的操作都会导致编译错误。

为了开始研究 C# 的 `dynamic` 关键字，创建一个名为 `DynamicKeyword` 的新控制台应用程序项目。现在，在 `Program.cs` 文件中添加以下方法，并验证如果取消注释，最后的代码语句确实会触发编译时错误：

```csharp
static void ImplicitlyTypedVariable()
{
    // a 的类型是 List<int>。
    var a = new List<int> {90};

    // 这会导致编译时错误！
    // a = "Hello";
}
```

正如你在[第 13 章](https://doi.org/10.1007/978-1-4842-7869-7_13)中看到的，隐式类型在 LINQ 中非常有用，因为许多 LINQ 查询会返回匿名类的枚举（通过投影），而这些类无法直接在 C# 代码中声明。

然而，即使在这种情况下，隐式类型变量实际上仍然是强类型的。在前面的示例中，变量 `a` 被强类型化为 `List<int>`。

与此相关的是，正如你在[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)中学到的，`System.Object` 是 .NET Core 框架中最顶层的父类，可以表示任何类型。如果你声明一个 `object` 类型的变量，你拥有的是一个强类型的数据；然而，它在内存中指向的内容可能因你的赋值而不同。



#### 第 17 章：类型反射、后期绑定、特性与动态类型

引用。要访问对象引用在内存中所指向的成员，你需要执行显式强制转换。

假设你有一个名为 `Person` 的简单类，它定义了两个自动属性（`FirstName` 和 `LastName`），都封装了字符串：

```csharp
//Person.cs
namespace DynamicKeyword;

class Person
{
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
}
```

现在，观察以下代码：

```csharp
static void UseObjectVariable()
{
    // 创建 Person 类的新实例
    // 并将其赋值给 System.Object 类型的变量
    object o = new Person() { FirstName = "Mike", LastName = "Larson" };

    // 必须将 object 强制转换为 Person 才能访问
    // Person 的属性。
    Console.WriteLine("Person's first name is {0}", ((Person)o).FirstName);
}
```

现在，回到 `dynamic` 关键字。从高层次来看，你可以将 `dynamic` 关键字视为 `System.Object` 的一种特殊形式，因为任何值都可以赋值给 `dynamic` 数据类型。乍一看，这可能会让人感到非常困惑，因为你现在似乎有三种方式来定义底层类型未在代码库中直接指示的数据。例如，这个方法：

```csharp
static void PrintThreeStrings()
{
    var s1 = "Greetings";
    object s2 = "From";
    dynamic s3 = "Minneapolis";

    Console.WriteLine("s1 is of type: {0}", s1.GetType());
    Console.WriteLine("s2 is of type: {0}", s2.GetType());
    Console.WriteLine("s3 is of type: {0}", s3.GetType());
}
```

如果从顶层语句中调用，将输出以下内容：

```
s1 is of type: System.String
s2 is of type: System.String
s3 is of type: System.String
```

`dynamic` 变量与隐式声明或通过 `System.Object` 引用声明的变量之间的巨大区别在于，它**不是强类型**的。换句话说，动态数据不是**静态类型**的。就 C# 编译器而言，使用 `dynamic` 关键字声明的数据点可以赋任何初始值，并且在其生命周期内可以重新赋任何新的（可能不相关的）值。考虑以下方法及其输出结果：

```csharp
static void ChangeDynamicDataType()
{
    // 声明一个名为 "t" 的
    // 动态数据点。
    dynamic t = "Hello!";
    Console.WriteLine("t is of type: {0}", t.GetType());

    t = false;
    Console.WriteLine("t is of type: {0}", t.GetType());

    t = new List<int>();
    Console.WriteLine("t is of type: {0}", t.GetType());
}
```

```
t is of type: System.String
t is of type: System.Boolean
t is of type: System.Collections.Generic.List`1[System.Int32]
```

在目前的研究阶段，请注意，如果你将 `t` 变量声明为 `System.Object`，上述代码的编译和执行结果将完全相同。然而，你很快就会看到，`dynamic` 关键字提供了许多额外的功能。

## 在动态声明的数据上调用成员

鉴于 `dynamic` 变量可以随时呈现任何类型的身份（就像 `System.Object` 类型的变量一样），你接下来可能会想到的问题是如何在 `dynamic` 变量上调用成员（属性、方法、索引器、注册事件等）。从语法上讲，这看起来并无不同。只需对 `dynamic` 数据变量应用点运算符，指定一个公共成员，并提供任何参数（如果需要）。

但是（这是一个非常重要的“但是”），你指定的成员的有效性不会被编译器检查！请记住，与定义为 `System.Object` 的变量不同，动态数据不是静态类型的。直到运行时，你才会知道你调用的动态数据是否支持指定的成员，是否传入了正确的参数，是否拼写正确，等等。因此，尽管看起来很奇怪，但以下方法可以完美编译：

```csharp
static void InvokeMembersOnDynamicData()
{
    dynamic textData1 = "Hello";
    Console.WriteLine(textData1.ToUpper());
```


```csharp
// 你可能会以为这里会有编译器错误！
// 但它们编译起来毫无问题。
Console.WriteLine(textData1.toupper());
Console.WriteLine(textData1.Foo(10, "ee", DateTime.Now));
}
```

#### 第 17 章：类型反射、后期绑定、特性与动态类型

请注意，第二个`WriteLine()`调用试图在动态数据点上调用一个名为`toupper()`的方法（注意大小写错误——应该是`ToUpper()`）。如你所见，`textData1`的类型是`string`，因此，你知道它并没有一个全小写字母的该方法。此外，`string`当然也没有一个名为`Foo()`的方法，该方法接受`int`、`string`和`DateTime`对象！

尽管如此，C#编译器却认为没问题。然而，如果你在`Main()`中调用这个方法，将会遇到类似下面输出的运行时错误：

```
Unhandled Exception: Microsoft.CSharp.RuntimeBinder.RuntimeBinderException:
'string' does not contain a definition for 'toupper'
```

调用动态数据成员与强类型数据成员的另一个明显区别是，当你对动态数据应用点运算符时，将*不会*看到预期的 Visual Studio IntelliSense。IDE 会允许你输入任何你能想到的成员名称。这意味着你在处理此类数据点编写 C# 代码时需要格外小心。任何拼写错误或成员大小写不正确都会引发运行时错误，具体来说是`RuntimeBinderException`类的实例。

`RuntimeBinderException`表示当你尝试调用一个动态数据类型上实际不存在的成员时（如`toupper()`和`Foo()`方法的情况）会抛出的错误。如果你为确实存在的成员指定了错误的参数数据，也会引发同样的错误。

由于动态数据非常不稳定，每当你对使用 C# `dynamic` 关键字声明的变量调用成员时，都可以将这些调用包装在适当的`try/catch`块中，并以优雅的方式处理错误，如下所示：

```csharp
static void InvokeMembersOnDynamicData()
{
    dynamic textData1 = "Hello";
    try
    {
        Console.WriteLine(textData1.ToUpper());
        Console.WriteLine(textData1.toupper());
        Console.WriteLine(textData1.Foo(10, "ee", DateTime.Now));
    }
    catch (Microsoft.CSharp.RuntimeBinder.RuntimeBinderException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

如果你再次调用这个方法，你会发现对`ToUpper()`（注意大写的 *T* 和 *U*）的调用能正确工作；然而，随后你会看到错误数据显示在控制台上。

```
HELLO
'string' does not contain a definition for 'toupper'
```

当然，将所有动态方法调用都包装在`try/catch`块中的过程相当繁琐。如果你注意拼写和参数传递，这并非必需。但是，当你可能事先不知道目标类型上是否存在某个成员时，捕获异常会非常方便。

## `dynamic` 关键字的作用范围

回想一下，隐式类型数据（使用`var`关键字声明）仅适用于成员作用域内的局部变量。`var`关键字永远不能用作返回值、参数或类/结构的成员。然而，`dynamic`关键字并非如此。考虑以下类定义：

```csharp
namespace DynamicKeyword;

class VeryDynamicClass
{
    // 一个动态字段。
    private static dynamic _myDynamicField;

    // 一个动态属性。
    public dynamic DynamicProperty { get; set; }

    // 一个动态返回类型和一个动态参数类型。
    public dynamic DynamicMethod(dynamic dynamicParam)
    {
        // 一个动态局部变量。
        dynamic dynamicLocalVar = "Local variable";
        int myInt = 10;

        if (dynamicParam is int)
        {
            return dynamicLocalVar;
        }
        else
        {
            return myInt;
        }
    }
}
```

现在你可以像预期那样调用公共成员；然而，由于你在操作动态方法和属性，你无法完全确定数据类型会是什么！虽然`VeryDynamicClass`定义在实际应用程序中可能没什么用，但它确实说明了你可以应用这个 C# 关键字的作用范围。

## `dynamic` 关键字的限制

虽然可以使用`dynamic`关键字定义很多东西，但其用法也存在一些限制。虽然这些限制并非致命问题，但要知道，动态数据项在调用方法时不能使用 lambda 表达式或 C# 匿名方法。例如，即使目标方法确实接受一个接受字符串值并返回 void 的委托参数，以下代码也总会导致错误：

```csharp
dynamic a = GetDynamicObject();
// 错误！动态数据上的方法不能使用 lambda！
a.Method(arg => Console.WriteLine(arg));
```

要规避这个限制，你需要直接使用底层委托，采用[第 12 章](https://doi.org/10.1007/978-1-4842-7869-7_12)中描述的技术。另一个限制是动态数据点无法理解任何扩展方法（参见[第 11 章](https://doi.org/10.1007/978-1-4842-7869-7_11)）。不幸的是，这也包括来自 LINQ API 的任何扩展方法。因此，使用`dynamic`关键字声明的变量在 LINQ to Objects 和其他 LINQ 技术中的用途有限。

```csharp
dynamic a = GetDynamicObject();
// 错误！动态数据找不到 Select() 扩展方法！
var data = from d in a select d;
```

## `dynamic` 关键字的实际用途

鉴于动态数据不是强类型的，在编译时不会检查，无法触发 IntelliSense，也不能作为 LINQ 查询的目标，你完全有理由认为仅仅为了使用而使用`dynamic`关键字是一种糟糕的编程实践。

然而，在某些情况下，`dynamic`关键字可以大幅减少你需要手动编写的代码量。具体来说，如果你正在构建一个大量使用后期绑定（通过反射）的 .NET 应用程序，`dynamic`关键字可以节省你的编码时间。同样，如果你正在构建一个需要与旧版 COM 库（如 Microsoft Office 产品）通信的 .NET 应用程序，你可以通过`dynamic`关键字大大简化代码库。最后一个例子，使用 ASP.NET Core 构建的 Web 应用程序经常使用`ViewBag`类型，该类型也可以使用`dynamic`关键字以简化的方式访问。

> **注意：** COM 交互严格来说是 Windows 的范式，会移除应用程序的跨平台能力。

像任何“捷径”一样，你需要权衡利弊。使用`dynamic`关键字是在代码简洁性和类型安全性之间的一种权衡。虽然 C# 本质上是一种强类型语言，但你可以在逐个调用的基础上选择启用（或禁用）动态行为。始终记住，你永远不需要使用`dynamic`关键字。你总是可以通过手动编写替代代码（通常要多得多）来达到相同的最终结果。

## 动态语言运行时的作用

现在你更好地理解了“动态数据”是什么，让我们来了解它是如何处理。自 .NET 4.0 发布以来，公共语言运行时 (CLR) 得到了一个名为动态语言运行时 (DLR) 的补充运行时环境的支持。“动态运行时”的概念当然并不新鲜。事实上，许多编程语言如 JavaScript、LISP、Ruby 和 Python 已经使用它多年了。简而言之，动态运行时允许动态语言完全在运行时发现类型，而无需编译时检查。

> **注意：** 虽然 DLR 的很多部分已被移植到 .NET Core（从 3.0 开始），但 .NET 6 和 .NET 4.8 中的 DLR 尚未实现功能对等。


如果你有强类型语言（包括不含动态类型的 C#）的背景，这种运行时的概念可能看起来不太理想。毕竟，你通常希望尽可能在编译时而非运行时收到错误。然而，动态语言/运行时确实提供了一些有趣的功能，包括以下内容：

-   极其灵活的代码库。你可以在无需对数据类型进行大量修改的情况下重构代码。
-   一种与在不同平台和编程语言中构建的多种对象类型进行互操作的简单方法。
-   一种在运行时于内存中向类型添加或移除成员的方法。

DLR 的一个作用是让各种动态语言能够在 .NET 运行时上运行，并为它们提供与其他 .NET 代码互操作的方式。这些语言存在于一个动态的宇宙中，其中类型仅在运行时被发现。然而，这些语言可以访问丰富的 .NET 基类库。更棒的是，得益于 `dynamic` 关键字的引入，它们的代码库可以与 C# 互操作（反之亦然）。

> **注意** 本章不会讨论如何使用 DLR 与动态语言集成。

## 表达式树的作用

DLR 利用*表达式树*以中立的方式捕获动态调用的含义。例如，以下 C# 代码：

```csharp
dynamic d = GetSomeData();
d.SuperMethod(12);
```

在此示例中，DLR 将自动构建一个表达式树，其效果相当于“在对象 `d` 上调用名为 `SuperMethod` 的方法，并传入数字 `12` 作为参数”。此信息（正式称为*有效负载*）随后被传递给正确的运行时绑定器，该绑定器可能是 C# 动态绑定器，甚至（稍后会解释）是旧版 COM 对象。

从这里开始，请求被映射到目标对象所需的调用结构中。这些表达式树的优点（除了你无需手动创建它们之外）在于，这允许你编写固定的 C# 代码语句，而无需担心底层目标究竟是什么。

## 表达式树的动态运行时查找

如前所述，DLR 会将表达式树传递给目标对象；然而，这种调度会受到几个因素的影响。如果动态数据类型在内存中指向一个 COM 对象，则表达式树会被发送到一个名为 `IDispatch` 的低级 COM 接口。你可能知道，这个接口是 COM 整合其自身动态服务集的方式。然而，COM 对象可以在不使用 DLR 或 C# `dynamic` 关键字的情况下在 .NET 应用程序中使用。但这样做（正如你将看到的）往往会导致更复杂的 C# 编码。

如果动态数据不指向 COM 对象，则表达式树可能会被传递给一个实现了 `IDynamicObject` 接口的对象。该接口在幕后使用，以允许诸如 IronRuby 之类的语言获取 DLR 表达式树并将其映射到 Ruby 特定的内容。

最后，如果动态数据指向一个*既不是* COM 对象也*没有*实现 `IDynamicObject` 的对象，那么该对象就是一个普通的 .NET 对象。在这种情况下，表达式树会被分派给 C# 运行时绑定器进行处理。将表达式树映射到 .NET 特定内容的过程涉及反射服务。

在表达式树被给定的绑定器处理之后，动态数据将被解析为真实的内存中数据类型，然后使用任何必要的参数调用正确的方法。现在，让我们看看 DLR 的一些实际用途，从简化后期绑定的 .NET 调用开始。

## 使用动态类型简化后期绑定调用

你可能决定使用 `dynamic` 关键字的一个场景是处理反射服务时，特别是在进行后期绑定方法调用时。在本章前面，你已经看到了几个这种类型的方法调用何时有用的示例，最常见的是在构建某种可扩展应用程序时。那时，你学习了如何使用 `Activator.CreateInstance()` 方法来创建一个你在编译时对其一无所知（除了其显示名称）的对象。然后，你可以利用 `System.Reflection` 命名空间中的类型通过后期绑定来调用成员。回顾之前的示例：

```csharp
static void CreateUsingLateBinding(Assembly asm)
{
    try
    {
        // 获取 Minivan 类型的元数据。
        Type miniVan = asm.GetType("CarLibrary.MiniVan");

        // 动态创建 Minivan。
        object obj = Activator.CreateInstance(miniVan);

        // 获取 TurboBoost 的信息。
        MethodInfo mi = miniVan.GetMethod("TurboBoost");

        // 调用方法（"null" 表示无参数）。
        mi.Invoke(obj, null);
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

虽然这段代码按预期工作，但你可能会同意它有点笨拙。你必须手动使用 `MethodInfo` 类，手动查询元数据，等等。以下是同一方法的另一个版本，现在使用了 C# `dynamic` 关键字和 DLR：

```csharp
static void InvokeMethodWithDynamicKeyword(Assembly asm)
{
    try
    {
        // 获取 Minivan 类型的元数据。
        Type miniVan = asm.GetType("CarLibrary.MiniVan");

        // 动态创建 Minivan 并调用方法！
        dynamic obj = Activator.CreateInstance(miniVan);
        obj.TurboBoost();
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

通过使用 `dynamic` 关键字声明 `obj` 变量，反射的重活累活都由 DLR 代劳了。

## 利用 `dynamic` 关键字传递参数

当你需要对带参数的方法进行后期绑定调用时，DLR 的实用性变得更加明显。当你使用“繁琐的”反射调用时，参数需要被打包成一个对象数组，然后传递给 `MethodInfo` 的 `Invoke()` 方法。

为了用一个新示例来说明，首先创建一个名为 `LateBindingWithDynamic` 的新 C# 控制台应用程序项目。接下来，添加一个名为 `MathLibrary` 的类库项目。将 `MathLibrary` 项目中初始的 `Class1.cs` 文件重命名为 `SimpleMath.cs`，并按如下方式实现该类：

```csharp
namespace MathLibrary;

public class SimpleMath
{
    public int Add(int x, int y)
    {
        return x + y;
    }
}
```

如果你使用的是 Visual Studio，请使用以下内容更新 `MathLibrary.csproj` 文件（以将编译后的程序集复制到 `LateBindingWithDynamic` 目标目录）：

```xml
<Target Name="PostBuild" AfterTargets="PostBuildEvent">
    <Exec Command="copy $(TargetPath) $(SolutionDir)LateBindingWithDynamic\$(OutDir)$(TargetFileName) /Y" />
</Target>
```

如果你使用的是 Visual Studio Code，请使用以下内容更新 `MathLibrary.csproj` 文件（以将编译后的程序集复制到 `LateBindingWithDynamic` 项目目录）：

```xml
<Target Name="PostBuild" AfterTargets="PostBuildEvent">
    <Exec Command="copy $(TargetPath) $(ProjectDir)..\LateBindingWithDynamic\$(TargetFileName) /Y" />
</Target>
```

现在，回到 `LateBindingWithDynamic` 项目和 `Program.cs` 文件，将 `using` 语句更新为以下内容：

```csharp
using System.Reflection;
using Microsoft.CSharp.RuntimeBinder;
```

接下来，将以下方法添加到 `Program.cs` 文件中，该方法使用典型的反射 API 调用来调用 `Add()` 方法：

```csharp
static void AddWithReflection()
{
    Assembly asm = Assembly.LoadFrom("MathLibrary");
    try
    {
        // 获取 SimpleMath 类型的元数据。
        Type math = asm.GetType("MathLibrary.SimpleMath");

        // 动态创建 SimpleMath。
        object obj = Activator.CreateInstance(math);

        // 获取 Add 的信息。
        MethodInfo mi = math.GetMethod("Add");

        // 调用方法（带参数）。
        object[] args = { 10, 70 };
```


```csharp
Console.WriteLine("Result is: {0}", mi.Invoke(obj, args));
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
}
```

现在，考虑使用 `dynamic` 关键字简化之前的逻辑，通过以下新方法：

```csharp
static void AddWithDynamic()
{
    Assembly asm = Assembly.LoadFrom("MathLibrary");
    try
    {
        // 获取 SimpleMath 类型的元数据。
        Type math = asm.GetType("MathLibrary.SimpleMath");
        // 动态创建 SimpleMath 实例。
        dynamic obj = Activator.CreateInstance(math);
        // 注意现在调用 Add() 方法有多简单。
        Console.WriteLine("Result is: {0}", obj.Add(10, 70));
    }
    catch (RuntimeBinderException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

##### 第 17 章：类型反射、后期绑定、特性和动态类型

相当不错！如果你同时调用这两个方法，会看到相同的输出。然而，使用 `dynamic` 关键字时，你省去了不少工作。借助动态定义的数据，你不再需要手动将参数打包成对象数组、查询程序集元数据或设置其他此类细节。如果你正在构建一个大量使用动态加载/后期绑定的应用程序，我相信你能看到这些代码节省量会随着时间推移而累积。

### 本章小结

反射是健壮的面向对象环境中一个有趣的方面。在 .NET 世界中，反射服务的关键在于 `System.Type` 类和 `System.Reflection` 命名空间。如你所见，反射是在运行时将类型置于“放大镜”下，以了解给定项目的谁、什么、哪里、何时、为什么以及如何等细节的过程。

后期绑定是在事先不知道成员具体名称的情况下，创建类型实例并调用其成员的过程。后期绑定通常是*动态加载*的直接结果，动态加载允许你以编程方式将 .NET 程序集加载到内存中。正如本章的可扩展应用程序示例所示，这是工具构建者和工具使用者都使用的一种强大技术。

本章还探讨了基于特性的编程的作用。当你用特性修饰类型时，结果是增强了底层程序集元数据。

`dynamic` 关键字允许你定义直到运行时才知道其标识的数据。当由动态语言运行时处理时，自动创建的“表达式树”将被传递给正确的动态语言绑定器，在那里有效负载将被解包并发送到正确的对象成员。

使用动态数据和 DLR，可以极大地简化复杂的 C# 编程任务，尤其是将 COM 库集成到 .NET 应用程序中的操作。

虽然这些特性确实可以简化你的代码，但请始终记住，动态数据会使你的 C# 代码类型安全性大大降低，并容易出现运行时错误。请务必在 C# 项目中权衡使用动态数据的利弊，并进行相应的测试！

##### 第 18 章：理解 CIL 和动态程序集的作用

当你构建一个完整的 .NET 应用程序时，你很可能会使用 C#（或类似的托管语言，如 Visual Basic），因为它具有固有的生产力和易用性。然而，正如你在本书开头所学到的，托管编译器的作用是将 *.cs 代码文件转换为 CIL 代码、类型元数据和程序集清单。事实证明，CIL 是一种成熟的 .NET 编程语言，拥有自己的语法、语义和编译器（`ilasm.exe`）。

在本章中，你将了解 .NET 的母语。在这里，你将理解 CIL *指令*、CIL *特性*和 CIL *操作码*之间的区别。然后，你将了解 .NET Core 程序集的往返工程以及各种 CIL 编程工具的作用。本章的其余部分将引导你学习使用 CIL 语法定义命名空间、类型和成员的基础知识。本章最后将探讨 `System.Reflection.Emit` 命名空间的作用，并解释如何在运行时动态构建程序集（包含 CIL 指令）。

当然，很少有程序员需要每天处理原始的 CIL 代码。因此，我将从探讨几个理由开始本章，说明为什么了解这种底层 .NET 语言的语法和语义可能值得你花时间。

### 学习 CIL 语法的动机

当你使用选择的托管语言（C#、VB、F# 等）构建 .NET 程序集时，相应的编译器会将你的源代码转换为 CIL 代码。与任何编程语言一样，CIL 提供了许多结构性和实现中心的标记。鉴于 CIL 只是另一种 .NET 编程语言，因此可以直接使用 CIL 和 CIL 编译器（`ilasm.exe`）构建 .NET 程序集也就不足为奇了。

> **注意** 如第 1 章所述，`ildasm.exe` 和 `ilasm.exe` 都不随 .NET 运行时一起提供。获取这些工具有两种选择。第一种是从位于 [`github.com/dotnet/runtime`](https://github.com/dotnet/runtime) 的源代码编译 .NET 运行时。第二种更简单的方法是从 [www.nuget.org](http://www.nuget.org) 下载所需版本。ILDasm 在 NuGet 上的 URL 是 [`www.nuget.org/packages/Microsoft.NETCore.ILDAsm/`](https://www.nuget.org/packages/Microsoft.NETCore.ILDAsm/)，ILAsm.exe 的 URL 是 [`www.nuget.org/packages/Microsoft.NETCore.ILAsm/`](https://www.nuget.org/packages/Microsoft.NETCore.ILAsm/)。请确保选择正确的版本（对于本书，你需要 6.0.0 或更高版本）。使用以下命令将 ILDasm 和 ILAsm NuGet 包添加到你的项目中：`dotnet add package Microsoft.NETCore.ILDAsm --version 6.0.0` 和 `dotnet add package Microsoft.NETCore.ILAsm --version 6.0.0`。这实际上并不会将 `ILDasm.exe` 或 `ILAsm.exe` 添加到你的项目中，而是将它们放在你的包文件夹中（在 Windows 上）：`%userprofile%\.nuget\packages\microsoft.netcore.ilasm\6.0.0\runtimes\native\` 和 `%userprofile%\.nuget\packages\microsoft.netcore.ildasm\6.0.0\runtimes\native\`。我还将这两个程序的 6.0.0 版本包含在了本书的 GitHub 仓库中。

虽然确实很少有（如果有的话！）程序员会选择直接用 CIL 构建整个 .NET 应用程序，但 CIL 仍然是一个非常有趣的智力追求。简而言之，你对 CIL 语法理解得越深，就越能进入高级 .NET 开发领域。通过一些具体示例，理解 CIL 的人能够做到以下几点：

- 反汇编现有的 .NET 程序集，编辑 CIL 代码，并将更新后的代码库重新编译为修改后的 .NET 二进制文件。例如，在某些场景下，你可能需要修改 CIL 以与某些高级 COM 功能互操作。
- 使用 `System.Reflection.Emit` 命名空间构建动态程序集。此 API 允许你生成内存中的 .NET 程序集，并可选择将其持久化到磁盘。对于需要动态生成程序集的工具构建者来说，这是一种有用的技术。
- 理解高级托管语言不支持但存在于 CIL 级别的公共类型系统（CTS）的各个方面。可以肯定的是，CIL


# 理解 CIL 与动态程序集的作用

`CIL` 是唯一允许你访问 `CTS` 所有方面的 .NET 语言。例如，使用原始 `CIL`，你可以定义全局级别的成员和字段（这在 `C#` 中是不允许的）。

再次强调，为了完全清楚说明，如果你选择*不*关心 `CIL` 代码的细节，你仍然可以掌握 `C#` 和 .NET 基类库。在许多方面，了解 `CIL` 类似于 C（和 C++）程序员理解汇编语言。那些了解底层“粘合剂”来龙去脉的人，可以为手头的任务创建相当高级的解决方案，并对底层编程（和运行时）环境有更深入的理解。所以，如果你准备好迎接挑战，让我们开始研究 `CIL` 的细节。

> **注意** 本章并非旨在全面介绍 `CIL` 的语法和语义。我们只是浅尝辄止。如果你想（或需要）更深入地了解 `CIL`，请查阅相关文档。

## 检查 CIL 指令、特性和操作码

当你开始研究像 `CIL` 这样的底层语言时，你一定会发现一些熟悉概念的新名称（通常听起来令人生畏）。例如，前几章展示的 `CIL` 示例包含以下一组项目：

`{new, public, this, base, get, set, explicit, unsafe, enum, operator, partial}`

在阅读了本书前面的章节后，你会理解它们是 `C#` 语言的关键字。然而，如果你更仔细地观察这组中的成员，你可能会发现，虽然每个项目确实是一个 `C#` 关键字，但它们具有截然不同的语义。例如，`enum` 关键字定义了一个 `System.Enum` 派生类型，而 `this` 和 `base` 关键字分别允许你引用当前对象或对象的父类。`unsafe` 关键字用于建立一段不能由 `CLR` 直接监视的代码块，而 `operator` 关键字允许你构建一个隐藏的（特殊命名的）方法，当应用特定的 `C#` 运算符（如加号）时，该方法将被调用。

与 `C#` 这样的高级语言形成鲜明对比的是，`CIL` 本身并不仅仅定义一组通用的关键字。相反，`CIL` 编译器理解的标记集根据语义被细分为以下三大类：

- `CIL` 指令
- `CIL` 特性
- `CIL` 操作码

每一类 `CIL` 标记都使用特定的语法表示，并且这些标记组合起来构建一个有效的 .NET 程序集。

### CIL 指令的作用

首先，有一组众所周知的 `CIL` 标记用于描述 .NET 程序集的整体结构。这些标记被称为*指令*。`CIL` 指令用于告知 `CIL` 编译器如何定义将填充程序集的命名空间、类型和成员。

指令在语法上使用单个点 (`.`) 前缀表示（例如，`.namespace`、`.class`、`.publickeytoken`、`.method`、`.assembly` 等）。因此，如果你的 `*.il` 文件（包含 `CIL` 代码的文件的常规扩展名）有一个 `.namespace` 指令和三个 `.class` 指令，`CIL` 编译器将生成一个定义单个 .NET Core 命名空间（包含三个 .NET 类类型）的程序集。

### CIL 特性的作用

在许多情况下，`CIL` 指令本身不足以完全描述给定 .NET 类型或类型成员的定义。鉴于此，许多 `CIL` 指令可以通过各种 `CIL` *特性*进一步指定，以限定指令应如何处理。例如，`.class` 指令可以用 `public` 特性（用于建立类型可见性）、`extends` 特性（用于显式指定类型的基类）和 `implements` 特性（用于列出类型支持的接口集）来修饰。

> **注意** 不要将 .NET 特性（参见第 [17](https://doi.org/10.1007/978-1-4842-7869-7_17) 章）与 `CIL` 特性混淆，这是两个截然不同的概念。

### CIL 操作码的作用

一旦使用各种指令和相关特性在 `CIL` 层面定义了 .NET 程序集、命名空间和类型集，最后剩下的任务就是提供类型的实现逻辑。这是*操作码*的工作。遵循其他底层语言的传统，许多 `CIL` 操作码往往晦涩难懂，对我们普通人来说完全无法发音。例如，如果你需要将一个字符串变量加载到内存中，你不会使用一个友好的操作码 `LoadString`，而是使用 `ldstr`。

公平地说，一些 `CIL` 操作码确实与它们对应的 `C#` 操作码非常自然地对应（例如，`box`、`unbox`、`throw` 和 `sizeof`）。正如你将看到的，`CIL` 的操作码总是在成员实现的作用域内使用，并且与 `CIL` 指令不同，它们从不以点前缀书写。

### CIL 操作码与 CIL 助记符的区别

正如刚才解释的，像 `ldstr` 这样的操作码用于实现给定类型的成员。然而，像 `ldstr` 这样的标记是实际*二进制 `CIL` 操作码*的 *`CIL` 助记符*。为了澄清区别，假设你在一个名为 `FirstSamples` 的 .NET 控制台应用程序中用 `C#` 编写了以下方法：

```csharp
int Add(int x, int y)
{
    return x + y;
}
```

两个数相加的操作使用 `CIL` 操作码 `0X58` 表示。类似地，两个数相减使用操作码 `0X59` 表示，而在托管堆上分配新对象的操作使用 `0X73` 操作码实现。鉴于这一事实，需要理解的是，由 `JIT` 编译器处理的“`CIL` 代码”实际上只是二进制数据的块。

值得庆幸的是，对于 `CIL` 的每个二进制操作码，都有一个对应的助记符。例如，可以使用 `add` 助记符代替 `0X58`，使用 `sub` 代替 `0X59`，使用 `newobj` 代替 `0X73`。考虑到这种操作码/助记符的区别，需要认识到像 `ildasm.exe` 这样的 `CIL` 反编译器会将程序集的二进制操作码翻译成它们对应的 `CIL` 助记符。例如，以下是 `ildasm.exe` 为之前的 `C#` `Add()` 方法呈现的 `CIL`（你的确切输出可能因 .NET Core 版本而异）：

```
.method /*06000002*/ assembly hidebysig static int32
'<<Main>$>g__Add|0_0'(int32 x, int32 y) cil managed
// SIG: 00 02 08 08 08
{
  // Method begins at RVA 0x2060
  // Code size 9 (0x9)
  .maxstack 2
  .locals /*11000001*/ init (int32 V_0)
  IL_0000: /* 00 | */ nop
  IL_0001: /* 02 | */ ldarg.0
  IL_0002: /* 03 | */ ldarg.1
  IL_0003: /* 58 | */ add
  IL_0004: /* 0A | */ stloc.0
  IL_0005: /* 2B | 00 */ br.s IL_0007
  IL_0007: /* 06 | */ ldloc.0
  IL_0008: /* 2A | */ ret
} // end of method '<Program>$'::'<<Main>$>g__Add|0_0'
```

除非你在构建一些极其底层的 .NET 软件（例如自定义托管编译器），否则你永远不需要关心 `CIL` 的字面数值二进制操作码。实际上，当 .NET 程序员谈论“`CIL` 操作码”时，他们指的是友好的字符串标记助记符集（正如我在本文中以及本章剩余部分所做的那样），而不是底层的数值。

### 压栈与弹栈：CIL 的基于栈的特性

高级 .NET 语言（如 `C#`）试图尽可能隐藏底层的 `CIL` 细节。



可能。.NET 开发中一个特别隐蔽的方面是，CIL 是一种基于栈的编程语言。回想一下对集合命名空间的探讨（见第 [10](https://doi.org/10.1007/978-1-4842-7869-7_10) 章），`Stack<T>` 类可用于将值压入栈，以及将栈顶的值弹出以供使用。当然，CIL 开发者并不会使用 `Stack<T>` 类型的对象来加载和卸载待求值的值；然而，同样的压栈和出栈思维仍然适用。

正式来说，用于保存一组待求值值的实体被称为*虚拟执行栈*。正如你将看到的，CIL 提供了多个操作码，用于将值压入栈；这个过程称为*加载*。同样，CIL 还定义了额外的操作码，通过称为*存储*的过程，将栈顶的值转移到内存中（例如，一个局部变量）。

在 CIL 的世界里，不可能直接访问一个数据点，包括局部定义的变量、传入的方法参数或类型的字段数据。相反，你需要显式地将该项加载到栈上，然后才能将其弹出以供后续使用（请牢记这一点，因为它将有助于解释为什么一段给定的 CIL 代码看起来可能有点冗余）。

**注意** 请记住，CIL 并非直接执行，而是按需编译。在 CIL 代码的编译过程中，许多这类实现上的冗余会被优化掉。此外，如果你为当前项目启用了代码优化选项（使用 Visual Studio 项目属性窗口的生成选项卡，或在项目文件的主属性组中添加 `<Optimize>true</Optimize>`），编译器也会移除各种 CIL 冗余。

为了理解 CIL 如何利用基于栈的处理模型，考虑一个简单的 C# 方法 `PrintMessage()`，它不接受任何参数，返回 void。在该方法的实现中，你只需将一个局部字符串变量的值打印到标准输出流，如下所示：

```
void PrintMessage()
{
    string myMessage = "Hello.";
    Console.WriteLine(myMessage);
}
```

如果你要检查 C# 编译器如何将此方法翻译成 CIL，你首先会发现 `PrintMessage()` 方法使用 `.locals` 指令为局部变量定义了一个存储槽。然后，使用 `ldstr`（加载字符串）和 `stloc.0` 操作码（可理解为“将当前值存储在存储槽 0 的局部变量中”）将局部字符串加载并存储到这个局部变量中。

接着，使用 `ldloc.0`（“加载索引 0 处的局部参数”）操作码将该值（同样，位于索引 0）加载到内存中，供 `System.Console.WriteLine()` 方法调用（使用 `call` 操作码指定）使用。最后，函数通过 `ret` 操作码返回。以下是 `PrintMessage()` 方法的（带注释的）CIL 代码（为简洁起见，我已从列表中移除了 `nop` 操作码）：

```
.method assembly hidebysig static void 
    '<<Main>$>g__PrintMessage|0_1'() cil managed
{
    // 方法始于 RVA 0x2064
    // 代码大小 13 (0xd)
    .maxstack 1
    // 定义一个局部字符串变量（位于索引 0）。
    .locals init (string V_0)
    // 将值为 "Hello." 的字符串加载到栈上。
    IL_0000: ldstr "Hello."
    // 将栈上的字符串值存储到局部变量中。
    IL_0005: stloc.0
    // 加载索引 0 处的值。
    IL_0006: ldloc.0
    // 使用当前值调用方法。
    IL_0007: call void System.Console::WriteLine(string)
    IL_000c: ret
} // 方法 '<Program>$'::'<<Main>$>g__PrintMessage|0_1' 结束
```

**注意** 如你所见，CIL 支持使用双斜杠语法（以及 `/*...*/` 语法）编写代码注释。与 C# 一样，代码注释会被 CIL 编译器完全忽略。

现在你已经掌握了 CIL 指令、属性和操作码的基础知识，让我们来看看 CIL 编程的一个实际应用，从往返工程这个主题开始。



# 理解往返工程

你已经知道如何使用 `ildasm.exe` 查看 C# 编译器生成的 CIL 代码（参见第 1 章）。

一旦你获得了 CIL 代码，就可以自由地编辑它，并使用 CIL 编译器 `ilasm.exe` 重新编译代码库。

从形式上讲，这种技术被称为*往返工程*，它在某些特定场景下非常有用，例如：

-   你需要修改一个已失去源代码的程序集。
-   你正在使用一个不太完美的 .NET 语言编译器，它生成了低效（或完全错误）的 CIL 代码，而你想修改代码库。
-   你正在构建一个 COM 互操作库，并希望处理在转换过程中丢失的一些 COM IDL 属性（例如 COM 的 `[helpstring]` 属性）。

#### 第 18 章：理解 CIL 与动态程序集的作用

为了演示往返过程，首先创建一个名为 `RoundTrip` 的新 C# .NET Core 控制台应用程序。将 `Program.cs` 文件更新为以下内容：

```
// 一个简单的 C# 控制台应用。
Console.WriteLine("Hello CIL code!");
Console.ReadLine();
```

使用 .NET Core CLI 编译你的程序：`dotnet build`。

> **注意：** 回顾第 1 章，所有 .NET Core 程序集（类库或控制台应用）默认都会被编译成扩展名为 `*.dll` 的程序集，并使用 `dotnet.exe` 执行。在 .NET Core 3.0（及更新版本）中，`dotnet.exe` 文件会被复制到输出目录，并重命名为与程序集名称匹配。因此，虽然看起来你的项目被编译成了 `RoundTrip.exe`，但实际上它被编译成了 `RoundTrip.dll`，同时 `dotnet.exe` 被复制为 `RoundTrip.exe`，并附带了执行 `RoundTrip.dll` 所需的命令行参数。如果你将其发布为单个文件（在第 16 章中介绍），那么 `RoundTrip.exe` 包含的内容将远不止你的代码。

接下来，使用以下命令（在解决方案文件夹级别执行）对 `RoundTrip.dll` 运行 `ildasm.exe`：

```
ildasm /all /METADATA /out=.\RoundTrip\RoundTrip.il .\RoundTrip\bin\Debug\net6.0\RoundTrip.dll
```

上述命令输出了程序集中包含的几乎所有内容，包括文件头、作为注释的十六进制命令、所有元数据等等。如果你希望在检查 IL 代码时使用更简洁的文件，可以省略 `/all` 和 `/METADATA` 选项。不过，对于这些示例，你需要所有这些额外信息。

> **注意：** 当将程序集内容转储到文件时，`ildasm.exe` 还会生成一个 `*.res` 文件。在本章中，这些资源文件可以忽略（并删除），因为你不会用到它们。该文件包含一些底层的 CLR 安全信息（以及其他内容）。

现在，你可以使用 Visual Studio、Visual Studio Code 或你选择的文本编辑器查看 `RoundTrip.il`。

首先，请注意 `*.il` 文件的开头声明了当前程序集所引用的每个外部程序集。如果你的类库在其他引用的程序集中使用了额外的类型（除了 `System.Runtime` 和 `System.Console` 之外），你会看到更多的 `.assembly extern` 指令。

```
.assembly extern System.Runtime
{
  .publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
  .ver 6:0:0:0
}
.assembly extern System.Console
{
  .publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
  .ver 6:0:0:0
}
```

接下来，你会找到 `RoundTrip.dll` 程序集的正式定义，它使用各种 CIL 指令（例如 `.module`、`.imagebase` 等）进行描述。

```
.assembly RoundTrip
{
  ...
  .hash algorithm 0x00008004
  .ver 1:0:0:0
}
.module RoundTrip.dll
.imagebase 0x00400000
.file alignment 0x00000200
.stackreserve 0x00100000
.subsystem 0x0003    // WINDOWS_CUI
.corflags 0x00000001 // ILONLY
```

在记录了外部引用的程序集并定义了当前程序集之后，你会看到



# 关于 CIL 代码的理解

## Program 类型的定义

`Program` 类型由顶级语句创建。请注意，`.class` 指令具有各种属性（其中许多是可选的），例如此处显示的 `extends`，它标记了该类型的基类：

```
.class private abstract auto ansi sealed beforefieldinit '<Program>$'
       extends [System.Runtime]System.Object
{ ... }
```

CIL 代码的主体部分代表了类的默认构造函数和自动生成的 `Main()` 方法的实现，这两者都（部分地）使用 `.method` 指令定义。一旦使用正确的指令和属性定义了成员，就可以使用各种操作码来实现它们。

```
.method private hidebysig static void '<Main>$'(string[] args) cil managed
{
    .entrypoint
    // Code size 18 (0x12)
    .maxstack 8
    IL_0000:  ldstr "Hello CIL code!"
    IL_0005:  call       void [System.Console]System.Console::WriteLine(string)
    IL_000a:  nop
    IL_000b:  call       string [System.Console]System.Console::ReadLine()
    IL_0010:  pop
    IL_0011:  ret
} // end of method '<Program>$'::'<Main>$'
```

关键要理解的是，在 CIL 中与 .NET Core 类型（如 `System.Console`）交互时，你*始终*需要使用类型的完全限定名称。此外，类型的完全限定名称*必须始终*以定义该程序集的友好名称（用方括号括起来）作为前缀，如下面从生成的 `Main()` 方法中摘录的两行所示：

```
IL_0005:  call       void [System.Console]System.Console::WriteLine(string)
IL_000b:  call       string [System.Console]System.Console::ReadLine()
```

##### CIL 代码标签的作用

你一定注意到，每一行实现代码都以 `IL_XXX:` 形式的标记作为前缀（例如 `IL_0000:`、`IL_0001:` 等）。这些标记被称为*代码标签*，你可以任意命名它们（前提是在同一个成员作用域内不重复）。当你使用 `ildasm.exe` 将程序集转储到文件时，它会自动生成遵循 `IL_XXX:` 命名约定的代码标签。但是，你可以将它们更改为更具描述性的标记。示例如下：

```
.method private hidebysig static void Main(string[] args) cil managed
{
    .entrypoint
    .maxstack 8
    Load_String:         ldstr "Hello CIL code!"
    PrintToConsole:      call       void [System.Console]System.Console::WriteLine(string)
    Nothing_2:           nop
    WaitFor_KeyPress:    call       string [System.Console]System.Console::ReadLine()
    RemoveValueFromStack: pop
    Leave_Function:      ret
}
```

事实上，大多数代码标签是完全可选的。只有在编写使用各种分支或循环结构的 CIL 代码时，代码标签才是真正必需的，因为你需要通过这些代码标签来指定逻辑的流向。对于当前示例，你可以完全删除这些自动生成的标签而不会产生任何不良影响，如下所示：

```
.method private hidebysig static void Main(string[] args) cil managed
{
    .entrypoint
    .maxstack 8
    ldstr "Hello CIL code!"
    call       void [System.Console]System.Console::WriteLine(string)
    nop
    call       string [System.Console]System.Console::ReadLine()
    pop
    ret
}
```

##### 与 CIL 交互：修改 *.il 文件

现在你已经对基本 CIL 文件的组成有了更好的理解，让我们完成这个往返实验。这里的目标非常简单：更改输出到控制台的消息。你可以做更多的事情，例如添加程序集引用或创建新的类和方法，但我们将保持简单。

要进行更改，你需要修改当前顶级语句的实现，该实现被创建为 `<Main>$` 方法。在 `*.il` 文件中找到此方法，并将消息更改为 `"Hello from altered CIL Code!"`。

实际上，你刚刚将 CIL 代码更新为对应于以下 C# 类定义：

```
static void Main(string[] args)
{
    Console.WriteLine("Hello from altered CIL code!");
    Console.ReadLine();
}
```



有两种方法可以使用 `*.il` 文件编译 .NET 程序集。使用 IL 项目类型提供了更大的灵活性，但操作起来稍微复杂一些。第二种方法则直接使用 `ILASM.EXE` 从 IL 文件创建 `*.dll` 文件。我们将首先探讨如何使用 `ILASM.EXE`。

## 使用 `ILASM.EXE` 编译 CIL 代码

首先，在你的机器上创建一个新目录（在 GitHub 上的示例中，我将新目录命名为 `RoundTrip2`）。在此目录中，复制更新后的 `RoundTrip.il` 文件。同时，从 `RoundTrip\bin\Debug\.net6.0` 文件夹中复制 `RoundTrip.runtimeconfig.json` 文件。使用 `ILASM.EXE` 创建的可执行文件需要此文件来配置目标框架名字对象和目标框架。作为参考，该文件的内容如下所示：

```
{
  "runtimeOptions": {
    "tfm": "net6.0",
    "framework": {
      "name": "Microsoft.NETCore.App",
      "version": "6.0.0-preview.3.21201.4"
    }
  }
}
```

最后，在 `RoundTrip2` 目录下使用以下命令编译程序集（根据需要更新 `ILASM.EXE` 的路径）：

```
..\..\ilasm /DLL RoundTrip.il /X64
```

要执行该程序，请使用 CLI，如下所示：

```
dotnet RoundTrip.dll
```

果然，你会在控制台窗口中看到更新后的消息。

## 使用 `Microsoft.NET.Sdk.il` 项目编译 CIL 代码

正如你刚才所见，使用 `ILASM.EXE` 编译 IL 有些局限。一种更强大的方法是创建一个使用 `Microsoft.NET.Sdk.IL` 项目类型的项目。不幸的是，在撰写本文时，此项目类型并未包含在标准项目模板中，因此需要手动干预。首先，创建一个名为 `RoundTrip3` 的新目录，并将修改后的 `RoundTrip.il` 文件复制到该新目录中。

**注意：** 在撰写本文时，Visual Studio 并不直接支持 `*.ilproj` 项目类型。虽然市场上有一些扩展，但我无法推荐或反对使用它们。Visual Studio Code 支持本节中的所有代码。

在此目录中，创建一个 `global.json` 文件。`global.json` 文件适用于当前目录及其下的所有子目录。它用于定义运行 .NET Core CLI 命令时将使用的 SDK 版本。将文件内容更新如下：

```
{
  "msbuild-sdks": {
    "Microsoft.NET.Sdk.IL": "6.0.0"
  }
}
```

下一步是创建项目文件。创建一个名为 `RoundTrip.ilproj` 的文件，并将其内容更新如下：

```xml
<Project Sdk="Microsoft.NET.Sdk.IL">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net6.0</TargetFramework>
    <MicrosoftNetCoreIlasmVersion>6.0.0</MicrosoftNetCoreIlasmVersion>
    <ProduceReferenceAssembly>false</ProduceReferenceAssembly>
  </PropertyGroup>
</Project>
```

最后，将更新后的 `RoundTrip.il` 文件复制到该目录中。使用 .NET Core CLI 编译程序集：

```
dotnet build
```

你会在通常的 `bin\debug\net6.0` 文件夹中找到生成的文件。此时，你可以通过执行 `RoundTrip.exe` 来运行你的新应用程序，就像使用标准 C# 控制台应用程序模板构建它一样。

除了获得更好的最终体验外，IL 项目还可以利用生成单文件程序集的功能，如[第 16 章](https://doi.org/10.1007/978-1-4842-7869-7_16)所述。将项目文件更新如下：

```xml
<Project Sdk="Microsoft.NET.Sdk.IL">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net6.0</TargetFramework>
    <MicrosoftNetCoreIlasmVersion>6.0.0-preview.3.21201.4</MicrosoftNetCoreIlasmVersion>
    <ProduceReferenceAssembly>false</ProduceReferenceAssembly>
    <PublishSingleFile>true</PublishSingleFile>
    <SelfContained>true</SelfContained>
    <RuntimeIdentifier>win-x64</RuntimeIdentifier>
    <PublishReadyToRun>true</PublishReadyToRun>
    <PublishTrimmed>true</PublishTrimmed>
  </PropertyGroup>
</Project>
```

现在，你可以像 C# 项目一样将其发布为独立文件。使用发布命令来查看实际效果。



`dotnet publish -r win-x64 -p:PublishSingleFile=true -c release -o singlefile --self-contained true`

虽然这个简单示例的输出并不惊人，但它确实展示了 CIL 编程的一个实际用途：往返转换。

## 理解 CIL 指令与特性

现在你已经了解了如何将 .NET Core 程序集转换为 IL 以及将 IL 编译为程序集，接下来可以深入探讨 CIL 本身的语法和语义了。接下来的章节将引导你完成创建包含一组类型的自定义命名空间的过程。不过，为简单起见，这些类型的成员暂时不包含任何实现逻辑。在理解如何创建空类型之后，你将把注意力转向使用 CIL 操作码定义“真正”成员的过程。

###### 在 CIL 中指定外部引用的程序集

在一个名为 `CILTypes` 的新目录中，复制上一个示例中的 `global.json` 文件。创建一个名为 `CILTypes.ilproj` 的新项目文件，并将其更新为以下内容：

```
<Project Sdk="Microsoft.NET.Sdk.IL">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <MicrosoftNetCoreIlasmVersion>6.0.0</MicrosoftNetCoreIlasmVersion>
    <ProduceReferenceAssembly>false</ProduceReferenceAssembly>
  </PropertyGroup>
</Project>
```

接下来，使用你选择的编辑器创建一个名为 `CILTypes.il` 的新文件。CIL 项目需要完成的首要任务是列出当前程序集所使用的外部程序集集合。在本示例中，你只会用到 `System.Runtime.dll` 中的类型。为此，需要使用 `external` 属性来限定 `.assembly` 指令。当引用强命名程序集（如 `System.Runtime.dll`）时，还需要指定 `.publickeytoken` 和 `.ver` 指令，如下所示：

```
.assembly extern System.Runtime
{
  .publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
  .ver 6:0:0:0
}

.assembly extern System.Runtime.Extensions
{
  .publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )
  .ver 6:0:0:0
}

.assembly extern mscorlib
{
  .publickeytoken = (B7 7A 5C 56 19 34 E0 89)
  .ver 6:0:0:0
}
```

###### 在 CIL 中定义当前程序集

接下来的任务是使用 `.assembly` 指令定义你要构建的程序集。在最简单的层面上，可以通过指定二进制文件的友好名称来定义程序集，如下所示：

```
// 我们的程序集。
.assembly CILTypes { }
```

虽然这确实定义了一个新的 .NET Core 程序集，但你通常会在程序集声明的作用域内放置额外的指令。在本示例中，请更新你的程序集定义，使用 `.ver` 指令包含版本号 `1.0.0.0`（注意每个数字标识符之间用*冒号*分隔，而不是 C# 中常用的点号表示法），如下所示：

```
// 我们的程序集。
.assembly CILTypes
{
  .ver 1:0:0:0
}
```

鉴于 `CILTypes` 程序集是一个单文件程序集，你将使用以下单个 `.module` 指令来完成程序集定义，该指令标记了 .NET 二进制文件的正式名称 `CILTypes.dll`：

```
.assembly CILTypes
{
  .ver 1:0:0:0
}

// 单文件程序集的模块。
.module CILTypes.dll
```

除了 `.assembly` 和 `.module` 之外，还有一些 CIL 指令可以进一步限定你所编写的 .NET 二进制文件的整体结构。表 18-1 列出了几个常见的程序集级别指令。

**表 18-1.** 其他以程序集为中心的指令

| 指令 | 含义 |
| --- | --- |
| `.mresources` | 如果你的程序集使用了内部资源（如位图或字符串表），此指令用于标识包含要嵌入资源的文件名。 |
| `.subsystem` | 此 CIL 指令用于建立程序集希望在其中执行的优先 UI。例如，值为 2 表示程序集应在 GUI 应用程序中运行，而值为 3 则表示控制台可执行文件。 |



###### 在 CIL 中定义命名空间

既然你已经定义了程序集的外观（以及所需的外部引用），就可以使用 `.namespace` 指令创建一个 .NET Core 命名空间（`MyNamespace`），如下所示：

```
// 我们的程序集只有一个命名空间。
.namespace MyNamespace {}
```

与 C# 类似，CIL 命名空间定义可以嵌套在更深层的命名空间中。这里无需定义根命名空间；但为了便于讨论，假设你想创建以下名为 `MyCompany` 的根命名空间：

```
.namespace MyCompany
{
    .namespace MyNamespace {}
}
```

与 C# 类似，CIL 允许你按如下方式定义嵌套命名空间：

```
// 定义一个嵌套命名空间。
.namespace MyCompany.MyNamespace {}
```

###### 在 CIL 中定义类类型

空的命名空间显然没什么意思，因此接下来我们看看如何使用 CIL 定义类类型。不出所料，`.class` 指令用于定义新类。不过，这个简单的指令可以附加许多额外的属性，以进一步限定类型的性质。为了说明这一点，在你的命名空间中添加一个名为 `MyBaseClass` 的公共类。与 C# 一样，如果你没有指定显式基类，你的类型将自动派生自 `System.Object`。

```
.namespace MyNamespace
{
    // 假定基类为 System.Object。
    .class public MyBaseClass {}
}
```

当你构建一个派生自 `System.Object` 以外任何类的类类型时，需要使用 `extends` 属性。每当需要引用同一程序集中定义的类型时，CIL 要求你使用完全限定名称（但如果基类型位于同一程序集中，则可以省略程序集的友好名称前缀）。因此，以下尝试扩展 `MyBaseClass` 的代码会导致编译器错误：

```
// 这不会编译通过！
.namespace MyNamespace
{
    .class public MyBaseClass {}
    .class public MyDerivedClass
        extends MyBaseClass {}
}
```

要正确定义 `MyDerivedClass` 的父类，必须按如下方式指定 `MyBaseClass` 的完整名称：

```
// 这样更好！
.namespace MyNamespace
{
    .class public MyBaseClass {}
    .class public MyDerivedClass
        extends MyNamespace.MyBaseClass {}
}
```

除了 `public` 和 `extends` 属性之外，CIL 类定义还可以使用许多额外的限定符来控制类型的可见性、字段布局等。表 18-2 展示了一些（并非全部）可与 `.class` 指令配合使用的属性。

**表 18-2.** 与 `.class` 指令配合使用的各种属性

| 属性 | 含义 |
| --- | --- |
| `public`、`private`、`nested assembly`、`nested famandassem`、`nested family`、`nested famorassem`、`nested public`、`nested private` | CIL 定义了多种用于指定给定类型可见性的属性。如你所见，原始 CIL 提供了比 C# 更多的可能性。如果你感兴趣，请参阅 ECMA 335 了解详情。 |
| `abstract`、`sealed` | 这两个属性可以附加到 `.class` 指令上，分别用于定义抽象类或密封类。 |
| `auto`、`sequential`、`explicit` | 这些属性用于指示 CLR 如何在内存中布局字段数据。对于类类型，默认布局标志（`auto`）是合适的。如果你需要使用 P/Invoke 调用非托管 C 代码，更改此默认值可能会有所帮助。 |
| `extends`、`implements` | 这些属性允许你定义类型的基类（通过 `extends`）或在类型上实现接口（通过 `implements`）。 |

###### 在 CIL 中定义和实现接口

尽管看起来可能很奇怪，但接口类型在 CIL 中也是使用 `.class` 指令定义的。然而，当 `.class` 指令附加了 `interface` 属性时，该类型就会被实现为 CTS 接口类型。一旦定义了接口，就可以使用 CIL 的 `implements` 属性将其绑定到类或结构类型，如下所示：

```
.namespace MyNamespace
{
    // 一个接口定义。
    .class public interface IMyInterface {}
}
```



// 一个简单的基类。
`.class public MyBaseClass {}`

`// MyDerivedClass 现在实现了 IMyInterface，`
第 18 章 ■ 理解 CIL 和动态程序集的作用
`// 并扩展了 MyBaseClass。`
`.class public MyDerivedClass`
`extends MyNamespace.MyBaseClass`
`implements MyNamespace.IMyInterface {}`

> **注意** `extends` 子句必须位于 `implements` 子句之前。此外，`implements` 子句可以包含一个以逗号分隔的接口列表。

正如你在第 10 章中回忆的那样，接口可以作为其他接口类型的基接口来构建接口层次结构。然而，与你可能想的相反，`extends` 属性不能用于从接口 B 派生接口 A。`extends` 属性仅用于限定类型的基类。当你想要扩展一个接口时，你将再次使用 `implements` 属性。示例如下：

```
// 在 CIL 中扩展接口。
.class public interface IMyInterface {}
.class public interface IMyOtherInterface
       implements MyNamespace.IMyInterface {}
```

## 在 CIL 中定义结构体

如果类型扩展了 `System.ValueType`，则可以使用 `.class` 指令来定义 CTS 结构体。此外，`.class` 指令必须使用 `sealed` 属性进行限定（因为结构体永远不能作为其他值类型的基结构体）。如果你尝试其他做法，`ilasm.exe` 将发出编译器错误。

```
// 结构体定义始终是密封的。
.class public sealed MyStruct
       extends [System.Runtime]System.ValueType{}
```

请注意，CIL 提供了一种简写符号来定义结构体类型。如果你使用 `value` 属性，新类型将自动从 `[System.Runtime]System.ValueType` 派生。因此，你可以如下定义 `MyStruct`：

```
// 声明结构体的简写符号。
.class public sealed value MyStruct{}
```

###### 在 CIL 中定义枚举

.NET Core 枚举（如你所回忆的）派生自 `System.Enum`，而 `System.Enum` 是一个 `System.ValueType`（因此也必须是 `sealed` 的）。当你想用 CIL 定义枚举时，只需扩展 `[System.Runtime]System.Enum`，如下所示：

```
// 一个枚举。
.class public sealed MyEnum
       extends [System.Runtime]System.Enum{}
```

与结构体定义类似，枚举可以使用 `enum` 属性以简写符号定义。示例如下：

```
// 枚举简写。
.class public sealed enum MyEnum{}
```

稍后你将看到如何指定枚举的名称-值对。

###### 在 CIL 中定义泛型

泛型类型在 CIL 语法中也有特定的表示形式。回顾第 10 章，一个给定的泛型类型或泛型成员可能有一个或多个类型参数。例如，`List<T>` 类型有一个类型参数，而 `Dictionary<TKey, TValue>` 有两个。在 CIL 中，类型参数的数量使用一个后倾的单引号（`` ` ``）后跟一个表示类型参数数量的数值来指定。与 C#一样，类型参数的实际值被括在尖括号中。

> **注意** 在美式键盘上，你通常可以在 Tab 键上方（以及 1 键左侧）的键上找到 `` ` `` 字符。

例如，假设你想创建一个 `List<T>` 变量，其中 `T` 是 `System.Int32` 类型。在 C#中，你会输入以下内容：

```
void SomeMethod()
{
    List<int> myInts = new List<int>();
}
```

在 CIL 中，你会编写以下内容（它可以出现在任何 CIL 方法作用域中）：

```
// 在 C#中：List<int> myInts = new List<int>();
newobj instance void class [System.Collections]
       System.Collections.Generic.List`1<int32>::.ctor()
```

注意，这个泛型类被定义为 `List`1<int32>`，因为 `List<T>` 有一个类型参数。然而，如果你需要定义一个 `Dictionary<string, int>` 类型，你可以这样做：

```
// 在 C#中：Dictionary<string, int> d = new Dictionary<string, int>();
newobj instance void class [System.Collections]
       System.Collections.Generic.Dictionary`2<string, int32>::.ctor()
```



`System.Collections.Generic.Dictionary`2<string,int32>`

`::.ctor()`

再举一个例子，如果你有一个泛型类型，它使用另一个泛型类型作为类型参数，你可以编写如下所示的 CIL 代码：

```
// 在 C# 中：List<List<int>> myInts = new List<List<int>>();
newobj instance void class [mscorlib]
System.Collections.Generic.List`1<class
[System.Collections]
System.Collections.Generic.List`1<int32>>
::.ctor()
```

##### 编译 CILTypes.il 文件

尽管你尚未向已定义的类型中添加任何成员或实现代码，但你已经能够将此 `*.il` 文件编译成一个 .NET Core DLL 程序集（由于你未指定 `Main()` 方法，因此必须这样做）。打开命令提示符并输入以下命令：

`dotnet build`

完成此操作后，你现在可以在 `ildasm.exe` 中打开编译后的程序集，以验证每个类型的创建情况。要了解如何向类型中填充内容，你首先需要检查 CIL 的基本数据类型。

##### .NET 基类库、C# 和 CIL 数据类型映射

表 18-3 展示了 .NET 基类类型如何映射到相应的 C# 关键字，以及每个 C# 关键字如何映射到原始 CIL。此外，表 18-3 还记录了每种 CIL 类型使用的简写常量表示法。稍后你将看到，许多 CIL 操作码经常引用这些常量。

**表 18-3.** 将 .NET 基类类型映射到 C# 关键字，以及将 C# 关键字映射到 CIL

| .NET Core 基类类型 | C# 关键字 | CIL 表示 | CIL 常量表示法 |
| --- | --- | --- | --- |
| `System.SByte` | `sbyte` | `int8` | `I1` |
| `System.Byte` | `byte` | `unsigned int8` | `U1` |
| `System.Int16` | `short` | `int16` | `I2` |
| `System.UInt16` | `ushort` | `unsigned int16` | `U2` |
| `System.Int32` | `int` | `int32` | `I4` |
| `System.UInt32` | `uint` | `unsigned int32` | `U4` |
| `System.Int64` | `long` | `int64` | `I8` |
| `System.UInt64` | `ulong` | `unsigned int64` | `U8` |
| `System.Char` | `char` | `char` | `CHAR` |
| `System.Single` | `float` | `float32` | `R4` |
| `System.Double` | `double` | `float64` | `R8` |
| `System.Boolean` | `bool` | `bool` | `BOOLEAN` |
| `System.String` | `string` | `string` | 不适用 |
| `System.Object` | `object` | `object` | 不适用 |
| `System.Void` | `void` | `void` | `VOID` |

> **注意：** `System.IntPtr` 和 `System.UIntPtr` 类型映射到 `native int` 和 `native unsigned int`（许多 COM 互操作和 P/Invoke 场景会广泛使用它们）。

##### 在 CIL 中定义类型成员

正如你所知，.NET 类型可能支持各种成员。枚举具有一些名称-值对。结构和类可以有构造函数、字段、方法、属性、静态成员等。在本书前 18 章中，你已经看到了前面提到的各项的部分 CIL 定义，但无论如何，这里快速回顾一下各种成员如何映射到 CIL 原语。

###### 在 CIL 中定义字段数据

枚举、结构和类都可以支持字段数据。在每种情况下，都将使用 `.field` 指令。例如，让我们为骨架 `MyEnum` 枚举注入一些生命，并定义以下三个名称-值对（注意，值在括号内指定）：

```
.class public sealed enum MyEnum
{
  .field public static literal valuetype
    MyNamespace.MyEnum A = int32(0)
  .field public static literal valuetype
    MyNamespace.MyEnum B = int32(1)
  .field public static literal valuetype
    MyNamespace.MyEnum C = int32(2)
}
```

位于 .NET Core `System.Enum` 派生类型范围内的字段使用 `static` 和 `literal` 属性进行限定。正如你所料，这些属性将字段数据设置为可从类型本身访问的固定值（例如，`MyEnum.A`）。

> **注意：** 分配给枚举值的值也可以使用 `0x` 前缀的十六进制表示。

当然，当你想在类或结构中定义一个字段数据点时，你并不局限于 `public static literal` 数据点。例如，你可以更新 `MyBaseClass` 以支持两个私有的实例级字段数据点，并设置为默认值。

```
.class public MyBaseClass
{
  .field private string stringField = "hello!"
```


`.field private int32 intField = int32(42)`

`}`

与 C# 一样，类字段数据会自动初始化为适当的默认值。如果你希望允许对象用户在创建时为每个私有字段数据点提供自定义值，那么（当然）需要创建自定义构造函数。

# 第 18 章 ■ 理解 CIL 与动态程序集的作用

###### 在 CIL 中定义类型构造函数

CTS 支持实例级别和类级别（静态）构造函数。在 CIL 中，实例级构造函数使用 `.ctor` 标记表示，而静态构造函数则通过 `.cctor`（类构造函数）表示。这两个 CIL 标记都必须使用 `rtspecialname`（返回类型特殊名称）和 `specialname` 属性进行限定。简而言之，这些属性用于标识特定的 CIL 标记，这些标记可以被给定的 .NET 语言以独特方式处理。例如，在 C# 中，构造函数不定义返回类型；但在 CIL 中，构造函数的返回值实际上是 `void`。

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

请注意，`.ctor` 指令已使用 `instance` 属性进行限定（因为它不是静态构造函数）。`cil managed` 属性表示此方法的作用域包含 CIL 代码，而非非托管代码（非托管代码可能在平台调用请求中使用）。

###### 在 CIL 中定义属性

属性和方法也有特定的 CIL 表示形式。举例来说，如果 `MyBaseClass` 被更新以支持一个名为 `TheString` 的公共属性，你需要编写以下 CIL（再次注意 `specialname` 属性的使用）：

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

在 CIL 中，属性映射到一对以 `get_` 和 `set_` 为前缀的方法。`.property` 指令使用相关的 `.get` 和 `.set` 指令，将属性语法映射到正确的“特殊命名”方法。

> **注意** 请注意，属性 `set` 方法的传入参数被放在单引号中，这表示在方法作用域内赋值运算符右侧要使用的标记名称。

###### 定义成员参数

简而言之，在 CIL 中指定参数与在 C# 中（或多或少）相同。例如，每个参数通过指定其数据类型，后跟参数名称来定义。此外，与 C# 一样，CIL 提供了一种定义输入、输出和按引用传递参数的方法。同时，CIL 允许你定义参数数组参数（即 C# 中的 `params` 关键字），以及可选参数。

为了说明在原始 CIL 中定义参数的过程，假设你要构建一个方法，该方法接受一个 `int32`（按值传递）、一个 `int32`（按引用传递）、一个 `[mscorlib]System.Collection.ArrayList` 和一个输出参数（类型为 `int32`）。在 C# 中，这个方法大致如下所示：

```
public static void MyMethod(int inputInt,
    ref int refInt, ArrayList ar, out int outputInt)
{
    outputInt = 0; // 只是为了满足 C# 编译器...
}
```

如果你要将此方法映射到 CIL 术语中，你会发现 C# 的引用参数在参数底层数据类型（`int32&`）后附加了一个与号（`&`）进行标记。



# 输出参数与 CIL 操作码

输出参数同样使用 `&` 后缀，但需要通过 CIL 的 `[out]` 标记进一步限定。另外请注意，如果参数是引用类型（本例中为 `[mscorlib]System.Collections.ArrayList` 类型），则类标记会作为数据类型的前缀（不要与 `.class` 指令混淆！）。

```
.method public hidebysig static void MyMethod(int32 inputInt,
    int32& refInt,
    class [System.Runtime.Extensions]System.Collections.ArrayList ar,
    [out] int32& outputInt) cil managed
{
    ...
}
```

##### 检查 CIL 操作码

本章中你将学习的 CIL 代码的最后一个方面涉及各种操作码的作用。回顾一下，操作码就是用于构建给定成员实现逻辑的 CIL 标记。完整的 CIL 操作码集（数量庞大）可以归为以下几大类：

-   控制程序流程的操作码
-   计算表达式的操作码
-   访问内存中值（通过参数、局部变量等）的操作码

为了深入了解通过 CIL 实现成员的世界，表 18-4 定义了一些与成员实现逻辑相关的、更有用的操作码，并按相关功能进行了分组。

**表 18-4.** 各种特定于实现的 CIL 操作码

| 操作码 | 含义 |
|---------|-----------------|
| `add`, `sub`, `mul`, `div`, `rem` | 这些 CIL 操作码允许你对两个值进行加、减、乘、除运算（`rem` 返回除法运算的余数）。 |
| `and`, `or`, `not`, `xor` | 这些 CIL 操作码允许你对两个值执行按位运算。 |
| `ceq`, `cgt`, `clt` | 这些 CIL 操作码允许你以多种方式比较栈上的两个值。例如：`ceq`：比较是否相等；`cgt`：比较是否大于；`clt`：比较是否小于。 |
| `box`, `unbox` | 这些 CIL 操作码用于在引用类型和值类型之间进行转换。 |
| `Ret` | 此 CIL 操作码用于退出方法并向调用者返回值（如果需要）。 |
| `beq`, `bgt`, `ble`, `blt`, `switch` | 这些 CIL 操作码（以及许多其他相关操作码）用于控制方法内的分支逻辑。例如：`beq`：如果相等则跳转到代码标签；`bgt`：如果大于则跳转到代码标签；`ble`：如果小于或等于则跳转到代码标签；`blt`：如果小于则跳转到代码标签。所有与分支相关的操作码都要求你指定一个 CIL 代码标签，以便在测试结果为真时跳转。 |
| `Call` | 此 CIL 操作码用于调用给定类型上的成员。 |
| `newarr`, `newobj` | 这些 CIL 操作码允许你在内存中分配新的数组或新的对象类型（分别对应）。 |

下一大类 CIL 操作码（表 18-5 中显示了其子集）用于将参数加载（压入）到虚拟执行栈上。请注意这些特定于加载的操作码如何采用 `ld`（加载）前缀。

**表 18-5.** CIL 的主要以栈为中心的操作码

| 操作码 | 含义 |
|--------|-----------------|
| `ldarg`（有多种变体） | 将方法的参数加载到栈上。除了通用的 `ldarg`（它与标识参数的给定索引一起使用）之外，还有许多其他变体。例如，带有数字后缀的 `ldarg` 操作码（`ldarg.0`）硬编码了要加载哪个参数。此外，`ldarg` 操作码的变体允许你使用表 18-4 中所示的 CIL 常量表示法（`ldarg_I4`，用于 `int32`）硬编码数据类型，以及数据类型和值（`ldarg_I4_5`，用于加载值为 5 的 `int32`）。 |
| `ldc`（有多种变体） | 将常量值加载到栈上。 |
| `ldfld`（有多种变体） | 将实例级字段的值加载到栈上。 |
| `ldloc`（有多种变体） | 将局部变量的值加载到栈上。 |
| `Ldobj` | 获取基于堆的对象收集的所有值，并将它们放置在栈上。 |
| `Ldstr` | 将字符串值加载到栈上。 |



除了特定于加载的操作码之外，CIL 还提供了许多*显式*弹出栈顶值的操作码。如本章前几个示例所示，弹出栈顶值通常涉及将该值存储到临时本地存储中以供进一步使用（例如作为即将进行的方法调用的参数）。鉴于此，请注意许多弹出当前值的操作码都带有`st`（存储）前缀。表 18-6 列出了其中的重点。

***表 18-6.** 各种以弹出为中心的操作码*

| **操作码** | **含义** |
| :--- | :--- |
| `Pop` | 移除当前位于计算栈顶的值，但不进行存储 |
| `Starg` | 将栈顶的值存储到指定索引的方法参数中 |
| `stloc`（有多种变体） | 从计算栈顶弹出当前值，并将其存储到指定索引的局部变量列表中 |
| `Stobj` | 将计算栈中指定类型的值复制到提供的内存地址 |
| `Stsfld` | 用计算栈中的值替换静态字段的值 |

请注意，各种 CIL 操作码会*隐式*弹出栈中的值以执行手头的任务。例如，如果你尝试使用`sub`操作码对两个数字进行减法，很明显`sub`必须先弹出接下来的两个可用值，然后才能执行计算。计算完成后，结果值（意料之中）会再次被压入栈中。

### `.maxstack` 指令

当你使用原始 CIL 编写方法实现时，需要注意一个名为`.maxstack`的特殊指令。顾名思义，`.maxstack` 规定了在方法执行期间，任何给定时刻可以压入栈中的最大变量数量。好消息是，`.maxstack` 指令有一个默认值（8），对于你可能编写的大多数方法来说，这个值应该是安全的。然而，如果你想明确指定，可以手动计算栈上局部变量的数量并显式定义该值，如下所示：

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

###### 在 CIL 中声明局部变量

首先，我们来看看如何声明一个局部变量。假设你想在 CIL 中构建一个名为`MyLocalVariables()`的方法，该方法不接受参数并返回`void`。在该方法内部，你想定义三个局部变量，类型分别为`System.String`、`System.Int32`和`System.Object`。在 C# 中，这个成员看起来如下所示（回想一下，局部作用域的变量不会获得默认值，应在进一步使用前初始化为初始状态）：

```csharp
public static void MyLocalVariables()
{
    string myStr = "CIL code is fun!";
    int myInt = 33;
    object myObj = new object();
}
```

如果你直接在 CIL 中构造`MyLocalVariables()`，可以编写如下代码：

```
.method public hidebysig static void
MyLocalVariables() cil managed
{
    .maxstack 8
    // 定义三个局部变量。
    .locals init (string myStr, int32 myInt, object myObj)

    // 将一个字符串加载到虚拟执行栈上。
    ldstr "CIL code is fun!"

    // 弹出当前值并存储到局部变量 [0] 中。
    stloc.0

    // 加载一个类型为 "i4"（int32 的简写）的常量，其值为 33。
    ldc.i4.s 33

    // 弹出当前值并存储到局部变量 [1] 中。
    stloc.1

    // 创建一个新对象并放置到栈上。
    newobj instance void [mscorlib]System.Object::.ctor()

    // 弹出当前值并存储到局部变量 [2] 中。
    stloc.2

    ret
}
```



在原始 CIL 中分配局部变量的第一步是使用`.locals`指令，该指令与`init`属性配对。每个变量由其数据类型和可选的变量名标识。定义局部变量后，您将值加载到堆栈上（使用各种以加载为中心的 opcode），并将该值存储在局部变量中（使用各种以存储为中心的 opcode）。

###### 在 CIL 中将参数映射到局部变量

您已经了解了如何使用`.locals init`指令在原始 CIL 中声明局部变量；然而，您尚未了解如何将传入参数精确映射到局部方法。考虑以下静态 C# 方法：

```csharp
public static int Add(int a, int b)
{
    return a + b;
}
```

这个看似简单的方法在 CIL 方面有很多内容。首先，必须使用`ldarg`（加载参数）opcode 将传入参数（`a`和`b`）推送到虚拟执行堆栈上。接下来，将使用`add` opcode 从堆栈中弹出接下来的两个值，计算它们的和，然后将该值再次存储到堆栈上。最后，通过`ret` opcode 将该和从堆栈中弹出并返回给调用者。

如果您使用`ildasm.exe`反汇编此 C# 方法，您会发现构建过程注入了许多额外的 token，但 CIL 代码的核心非常简单。

```cil
.method public hidebysig static int32 Add(int32 a,
    int32 b) cil managed
{
    .maxstack 2
    ldarg.0 // 将 "a" 加载到堆栈上。
    ldarg.1 // 将 "b" 加载到堆栈上。
    add     // 将两个值相加。
    ret
}
```

第 18 章 ■ 理解 CIL 和动态程序集的作用

###### 隐藏的 this 引用

请注意，两个传入参数（`a`和`b`）在 CIL 代码中通过其索引位置（索引 0 和索引 1）引用，因为虚拟执行堆栈从位置 0 开始索引。

在检查或编写 CIL 代码时，需要注意的一点是，每个接收传入参数的非静态方法都会自动接收一个隐式的额外参数，该参数是对当前对象的引用（类似于 C# 中的`this`关键字）。鉴于此，如果`Add()`方法被定义为*非静态*，如下所示：

```csharp
// 不再是静态的！
public int Add(int a, int b)
{
    return a + b;
}
```

那么传入的`a`和`b`参数将使用`ldarg.1`和`ldarg.2`（而不是预期的`ldarg.0`和`ldarg.1` opcode）加载。再次强调，原因是槽位 0 包含了隐式的`this`引用。考虑以下伪代码：

```cil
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

###### 在 CIL 中表示迭代结构

C# 编程语言中的迭代结构使用`for`、`foreach`、`while`和`do`关键字表示，每个关键字在 CIL 中都有特定的表示形式。考虑以下经典的`for`循环：

```csharp
public static void CountToTen()
{
    for(int i = 0; i < 10; i++)
    {
    }
}
```

现在，您可能还记得，`br` opcode（`br`、`blt`等）用于在满足某些条件时控制流程中断。在此示例中，您设置了一个条件，即当局部变量`i`等于或大于值 10 时，`for`循环应跳出其循环。每次迭代，值 1 被加到`i`上，然后再次评估测试条件。

还要记住，当您使用任何 CIL 分支 opcode 时，您需要定义一个（或两个）特定的代码标签，用于标记条件为真时要跳转到的位置。考虑到这些要点，请思考以下通过`ildasm.exe`生成的（经过编辑的）CIL 代码（包括自动生成的代码标签）：

```cil
.method public hidebysig static void CountToTen() cil managed
{
    .maxstack 2
    .locals init (int32 V_0, bool V_1)
    IL_0000: ldc.i4.0 // 将此值加载到堆栈上。
```



`IL_0001: stloc.0` // 将此值存储到索引“0”处。

`IL_0002: br.s IL_0007` // 跳转到 `IL_0008`。

`IL_0003: ldloc.0` // 加载索引 0 处的变量值。

`IL_0004: ldc.i4.1` // 将值“1”加载到堆栈上。

`IL_0005: add` // 将索引 0 处堆栈上的当前值相加。

`IL_0006: stloc.0`

`IL_0007: ldloc.0` // 加载索引“0”处的值。

`IL_0008: ldc.i4.s 10` // 将值“10”加载到堆栈上。

`IL_0009: clt` // 检查是否小于堆栈上的值

`IL_000a: stloc.1` // 将结果存储到索引“1”处

`IL_000b: ldloc.1` // 加载索引“1”处的值

`IL_000c: brtrue.s IL_0003` // 如果为真，则跳转回 `IL_0003`

`IL_000d: ret`

}

简而言之，这段 CIL 代码首先定义局部 `int32` 并将其加载到堆栈上。此时，你在代码标签 `IL_0008` 和 `IL_0004` 之间来回跳转，每次将 `i` 的值增加 1，并测试 `i` 是否仍然小于值 10。如果是，则退出该方法。

## CIL 最终总结

现在你已经了解了从 `*.IL` 文件创建可执行文件的过程，你可能会想“这工作量也太大了”，然后疑惑“这样做有什么好处？”对于绝大多数人来说，你永远不会从 IL 创建 .NET Core 可执行文件。然而，如果你试图深入研究一个没有源代码的程序集，理解 IL 的能力会很有帮助。

也有一些商业项目可以获取 .NET 程序集并将其逆向工程为源代码。如果你曾经使用过这些工具之一，现在你知道它们是如何工作的了！

##### 理解动态程序集

可以肯定的是，用 CIL 构建一个复杂的 .NET 应用程序将是一项耗费心血的工作。一方面，CIL 是一种极具表现力的编程语言，允许你与 CTS 允许的所有编程结构进行交互。另一方面，编写原始的 CIL 既繁琐、容易出错，又令人痛苦。虽然知识就是力量，但你可能会想，记住 CIL 语法规则到底有多重要。答案是“视情况而定”。可以肯定的是，你大部分的 .NET 编程工作都不需要你查看、编辑或编写 CIL 代码。然而，在掌握了 CIL 基础知识之后，你现在可以准备研究动态程序集（相对于静态程序集）的世界以及 `System.Reflection.Emit` 命名空间的作用了。

你可能遇到的第一个问题是“静态程序集和动态程序集到底有什么区别？”根据定义，*静态程序集*是直接从磁盘存储加载的 .NET 二进制文件，这意味着在 CLR 请求它们时，它们位于某个物理文件中（或者在多文件程序集的情况下，可能是一组文件）。正如你可能猜到的，每次编译 C# 源代码时，最终都会得到一个静态程序集。

另一方面，*动态程序集*是使用 `System.Reflection.Emit` 命名空间提供的类型，在内存中即时创建的。`System.Reflection.Emit` 命名空间使得在*运行时*创建程序集及其模块、类型定义和 CIL 实现逻辑成为可能。完成这些操作后，你可以自由地将内存中的二进制文件保存到磁盘。当然，这会产生一个新的静态程序集。可以肯定的是，使用 `System.Reflection.Emit` 命名空间构建动态程序集的过程确实需要对 CIL 操作码的本质有一定程度的理解。

尽管创建动态程序集是一项高级（且不常见）的编程任务，但在各种情况下它们都很有用。这里有一个例子：

-   你正在构建一个 .NET 编程工具，需要根据用户输入按需生成程序集。
-   你正在构建一个程序，需要根据获取的元数据，即时生成远程类型的代理。
-   你想要加载一个静态程序集，并动态地将新类型插入到二进制映像中。

让我们来看看 `System.Reflection.Emit` 中的类型。

### 探索 `System.Reflection.Emit` 命名空间

创建动态程序集需要你对 CIL 操作码有一定的熟悉程度，但 `System.Reflection.Emit` 命名空间的类型会尽可能地隐藏 CIL 的复杂性。例如，你无需指定定义类类型所需的 CIL 指令和属性，只需使用 `TypeBuilder` 类即可。同样，如果你想定义一个新的实例级构造函数，你无需发出 `specialname`、`rtspecialname` 或 `.ctor` 标记；相反，你可以使用 `ConstructorBuilder`。

**表 18-7.** `System.Reflection.Emit` 命名空间的选定成员

| **成员** | **生命周期含义** |
| :--- | :--- |
| `AssemblyBuilder` | 用于在运行时创建程序集（`*.dll` 或 `*.exe`）。`*.exe` 必须调用 `ModuleBuilder.SetEntryPoint()` 方法来设置作为模块入口点的方法。如果未指定入口点，将生成一个 `*.dll`。 |
| `ModuleBuilder` | 用于定义当前程序集中的模块集合。 |
| `EnumBuilder` | 用于创建 .NET 枚举类型。 |
| `TypeBuilder` | 可用于在运行时在模块内创建类、接口、结构和委托。 |
| `MethodBuilder`<br>`LocalBuilder`<br>`PropertyBuilder`<br>`FieldBuilder`<br>`ConstructorBuilder`<br>`CustomAttributeBuilder`<br>`ParameterBuilder`<br>`EventBuilder` | 用于在运行时创建类型成员（例如方法、局部变量、属性、构造函数和属性）。 |
| `ILGenerator` | 将 CIL 操作码发射到给定的类型成员中。 |
| `OpCodes` | 提供映射到 CIL 操作码的众多字段。此类型与 `System.Reflection.Emit.ILGenerator` 的各种成员结合使用。 |

总的来说，`System.Reflection.Emit` 命名空间的类型允许你在构建动态程序集的过程中，以编程方式表示原始的 CIL 标记。你将在接下来的示例中看到其中许多成员；不过，`ILGenerator` 类型值得立即研究一下。

### `System.Reflection.Emit.ILGenerator` 的作用

顾名思义，`ILGenerator` 类型的作用是将 CIL 操作码注入到给定的类型成员中。但是，你不能直接创建 `ILGenerator` 对象，因为此类型没有公共构造函数；相反，你可以通过调用以构建器为中心的类型（例如 `MethodBuilder` 和 `ConstructorBuilder` 类型）的特定方法来获取 `ILGenerator` 类型。示例如下：

```
// 从名为 "myCtorBuilder" 的 ConstructorBuilder 对象获取 ILGenerator。
ConstructorBuilder myCtorBuilder = helloWorldClass.DefineConstructor(
    MethodAttributes.Public,
    CallingConventions.Standard,
    constructorArgs);
ILGenerator myCILGen = myCtorBuilder.GetILGenerator();
```

一旦你拥有了一个 `ILGenerator`，你就可以使用任意数量的方法发射原始的 CIL 操作码。表 18-8 记录了 `ILGenerator` 的一些（但不是全部）方法。

**表 18-8.** `ILGenerator` 的各种方法

| **方法** | **生命周期含义** |
| :--- | :--- |
| `BeginCatchBlock()` | 开始一个 catch 块 |
| `BeginExceptionBlock()` | 开始一个异常的作用域 |
| `BeginFinallyBlock()` | 开始一个 finally 块 |
| `BeginScope()` | 开始一个词法作用域 |
| `DeclareLocal()` | 声明一个局部变量 |
| `DefineLabel()` | 声明一个新的标签 |
| `Emit()` | 被多次重载，允许你发射 CIL 操作码 |
| `EmitCall()` | 将 `call` 或 `callvirt` 操作码推入 CIL 流 |
| `EmitWriteLine()` | 发射一个对 `Console.WriteLine()` 的调用，并带有不同类型的值 |
| `EndExceptionBlock()` | 结束一个异常块 |
| `EndScope()` | 结束一个词法作用域 |
| `ThrowException()` | 发射一条抛出异常的指令 |
| `UsingNamespace()` | 指定用于评估当前活动词法作用域的局部变量和监视的命名空间 |

`ILGenerator` 的关键方法是 `Emit()`，它与 `System.Reflection` 协同工作。



`Emit.OpCodes`类类型。正如本章前面提到的，该类型公开了大量映射到原始 CIL 操作码的只读字段。这些成员的完整集合在在线帮助中有文档记录，您将在后续页面中看到各种示例。

# 第 18 章 ■ 理解 CIL 与动态程序集的作用

##### 发出动态程序集

为了说明在运行时定义.NET Core 程序集的过程，让我们逐步创建一个单文件动态程序集。该程序集中包含一个名为`HelloWorld`的类。`HelloWorld`类支持一个默认构造函数和一个自定义构造函数，自定义构造函数用于为`string`类型的私有成员变量（`theMessage`）赋值。此外，`HelloWorld`还支持一个名为`SayHello()`的公共实例方法（向标准 I/O 流输出问候语）和另一个名为`GetMsg()`的实例方法（返回内部的私有字符串）。实际上，您将编程生成以下类类型：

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

假设您已创建一个名为`DynamicAsmBuilder`的新控制台应用程序项目，并添加了`System.Reflection.Emit` NuGet 包。接下来，导入`System.Reflection`和`System.Reflection.Emit`命名空间。在`Program.cs`文件中定义一个名为`CreateMyAsm()`的静态方法。此单一方法负责以下事项：

- 定义动态程序集的特性（名称、版本等）
- 实现`HelloClass`类型
- 将`AssemblyBuilder`返回给调用方法

以下是完整代码，后续将进行分析：

```csharp
static AssemblyBuilder CreateMyAsm()
{
    // Establish general assembly characteristics.
    AssemblyName assemblyName = new AssemblyName
    {
        Name = "MyAssembly",
        Version = new Version("1.0.0.0")
    };

    // Create new assembly.
    var builder = AssemblyBuilder.DefineDynamicAssembly(
        assemblyName, AssemblyBuilderAccess.Run);

    // Define the name of the module.
    ModuleBuilder module =
        builder.DefineDynamicModule("MyAssembly");

    // Define a public class named "HelloWorld".
    TypeBuilder helloWorldClass =
        module.DefineType("MyAssembly.HelloWorld",
            TypeAttributes.Public);

    // Define a private String variable named "theMessage".
    FieldBuilder msgField = helloWorldClass.DefineField(
        "theMessage",
        Type.GetType("System.String"),
        attributes: FieldAttributes.Private);

    // Create the custom ctor.
    Type[] constructorArgs = new Type[1];
    constructorArgs[0] = typeof(string);
    ConstructorBuilder constructor =
        helloWorldClass.DefineConstructor(
            MethodAttributes.Public,
            CallingConventions.Standard,
            constructorArgs);

    ILGenerator constructorIl = constructor.GetILGenerator();
    constructorIl.Emit(OpCodes.Ldarg_0);
    Type objectClass = typeof(object);
    ConstructorInfo superConstructor =
        objectClass.GetConstructor(new Type[0]);
    constructorIl.Emit(OpCodes.Call, superConstructor);
    constructorIl.Emit(OpCodes.Ldarg_0);
    constructorIl.Emit(OpCodes.Ldarg_1);
    constructorIl.Emit(OpCodes.Stfld, msgField);
    constructorIl.Emit(OpCodes.Ret);

    // Create the default constructor.
    helloWorldClass.DefineDefaultConstructor(
        MethodAttributes.Public);

    // Now create the GetMsg() method.
    MethodBuilder getMsgMethod = helloWorldClass.DefineMethod(
        "GetMsg",
        MethodAttributes.Public,
        typeof(string),
        null);

    ILGenerator methodIl = getMsgMethod.GetILGenerator();
    methodIl.Emit(OpCodes.Ldarg_0);
    methodIl.Emit(OpCodes.Ldfld, msgField);
    methodIl.Emit(OpCodes.Ret);

    // Create the SayHello method.
    MethodBuilder sayHiMethod = helloWorldClass.DefineMethod(
        "SayHello", MethodAttributes.Public, null, null);
    methodIl = sayHiMethod.GetILGenerator();
    methodIl.EmitWriteLine("Hello from the HelloWorld class!");
    methodIl.Emit(OpCodes.Ret);
}
```



# 第 18 章 ■ 理解 CIL 与动态程序集的作用

```csharp
// "烘焙" HelloWorld 类。
// （烘焙是发出类型的正式术语。）
helloWorldClass.CreateType();
return builder;
```

###### 发出程序集和模块集

方法体首先使用 `AssemblyName` 和 `Version` 类型（定义在 `System.Reflection` 命名空间中）建立程序集的最小特征集。接着，通过静态方法 `AssemblyBuilder.DefineDynamicAssembly()` 获取 `AssemblyBuilder` 类型。

调用 `DefineDynamicAssembly()` 时，必须指定要定义的程序集的访问模式，表 18-9 列出了最常见的值。

**表 18-9.** `AssemblyBuilderAccess` 枚举的常见值

| 值 | 含义 |
|-------|-----------------|
| `RunAndCollect` | 程序集将立即卸载，一旦不再可访问，其内存将被回收。 |
| `Run` | 表示动态程序集可在内存中执行，但无法保存到磁盘。 |

下一步是为新程序集定义模块集（及其名称）。一旦 `DefineDynamicModule()` 方法返回，你将获得一个有效的 `ModuleBuilder` 类型的引用。

```csharp
// 创建新程序集。
var builder = AssemblyBuilder.DefineDynamicAssembly(
    assemblyName, AssemblyBuilderAccess.Run);
```

## `ModuleBuilder` 类型的作用

`ModuleBuilder` 是开发动态程序集时使用的关键类型。如你所料，`ModuleBuilder` 支持多个成员，允许你定义给定模块中包含的类型集（类、接口、结构等）以及其中包含的嵌入资源集（字符串表、图像等）。表 18-10 描述了两种以创建为中心的方法。（请注意，每个方法都会返回一个相关类型，该类型代表你要构造的类型。）

**表 18-10.** `ModuleBuilder` 类型的部分成员

| 方法 | 含义 |
|--------|-----------------|
| `DefineEnum()` | 用于发出 .NET 枚举定义 |
| `DefineType()` | 构造一个 `TypeBuilder`，允许你定义值类型、接口和类类型（包括委托） |

## 第 18 章 ■ 理解 CIL 与动态程序集的作用

`ModuleBuilder` 类中需要了解的关键成员是 `DefineType()`。除了指定类型的名称（通过简单字符串）外，你还需要使用 `System.Reflection.TypeAttributes` 枚举来描述类型本身的格式。表 18-11 列出了 `TypeAttributes` 枚举的部分关键成员（并非全部）。

**表 18-11.** `TypeAttributes` 枚举的部分成员

| 成员 | 含义 |
|--------|-----------------|
| `Abstract` | 指定该类型是抽象的 |
| `Class` | 指定该类型是一个类 |
| `Interface` | 指定该类型是一个接口 |
| `NestedAssembly` | 指定该类是嵌套的，具有程序集可见性，因此只能由其程序集内的方法访问 |
| `NestedFamANDAssem` | 指定该类是嵌套的，具有程序集和族可见性，因此只能由位于其族和程序集交集内的方法访问 |
| `NestedFamily` | 指定该类是嵌套的，具有族可见性，因此只能由其自身类型及任何子类型内的方法访问 |
| `NestedFamORAssem` | 指定该类是嵌套的，具有族或程序集可见性，因此只能由位于其族和程序集并集内的方法访问 |
| `NestedPrivate` | 指定该类是嵌套的，具有私有可见性 |
| `NestedPublic` | 指定该类是嵌套的，具有公共可见性 |
| `NotPublic` | 指定该类不是公共的 |
| `Public` | 指定该类是公共的 |
| `Sealed` | 指定该类是具体的且不可扩展 |
| `Serializable` | 指定该类可序列化 |

## 发出 `HelloClass` 类型和 `String` 成员变量

现在你已经对 `ModuleBuilder.CreateType()` 方法的作用有了更好的理解，让我们



# 理解 CIL 和动态程序集的作用

## 发出公共类类型和私有字符串变量

检查如何发出公共的 `HelloWorld` 类类型和私有的 `string` 变量。

```
// 定义一个名为 "HelloWorld" 的公共类。
TypeBuilder helloWorldClass =
    module.DefineType("MyAssembly.HelloWorld",
    TypeAttributes.Public);

// 定义一个名为 "theMessage" 的私有 String 变量。
FieldBuilder msgField = helloWorldClass.DefineField(
    "theMessage",
    Type.GetType("System.String"),
    attributes: FieldAttributes.Private);
```

注意 `TypeBuilder.DefineField()` 方法如何提供对 `FieldBuilder` 类型的访问。`TypeBuilder` 类还定义了其他方法，这些方法提供对其他“构建器”类型的访问。例如，`DefineConstructor()` 返回 `ConstructorBuilder`，`DefineProperty()` 返回 `PropertyBuilder`，依此类推。

###### 发出构造函数

如前所述，`TypeBuilder.DefineConstructor()` 方法可用于为当前类型定义构造函数。然而，在实现 `HelloClass` 的构造函数时，需要将原始 CIL 代码注入到构造函数体中，该代码负责将传入的参数赋值给内部的私有字符串。要获取 `ILGenerator` 类型，需要从所引用的相应“构建器”类型（在本例中为 `ConstructorBuilder` 类型）调用 `GetILGenerator()` 方法。

`ILGenerator` 类的 `Emit()` 方法负责将 CIL 放入成员实现中。`Emit()` 本身频繁使用 `OpCodes` 类类型，该类通过只读字段公开 CIL 的操作码集。例如，`OpCodes.Ret` 表示方法调用的返回，`OpCodes.Stfld` 对成员变量进行赋值，`OpCodes.Call` 用于调用给定方法（在本例中为基类构造函数）。也就是说，请思考以下构造函数逻辑：

```
// 创建接受单个字符串参数的自定义构造函数。
Type[] constructorArgs = new Type[1];
constructorArgs[0] = typeof(string);
ConstructorBuilder constructor =
    helloWorldClass.DefineConstructor(
    MethodAttributes.Public,
    CallingConventions.Standard,
    constructorArgs);

// 将必要的 CIL 注入到构造函数中
ILGenerator constructorIl = constructor.GetILGenerator();
constructorIl.Emit(OpCodes.Ldarg_0);
Type objectClass = typeof(object);
ConstructorInfo superConstructor =
    objectClass.GetConstructor(new Type[0]);
constructorIl.Emit(OpCodes.Call, superConstructor);

// 将 this 指针加载到栈上
constructorIl.Emit(OpCodes.Ldarg_0);
constructorIl.Emit(OpCodes.Ldarg_1);

// 将参数加载到虚拟栈上并存储到 msgField 中
constructorIl.Emit(OpCodes.Stfld, msgField);
constructorIl.Emit(OpCodes.Ret);
```

现在，如你所知，一旦为类型定义了自定义构造函数，默认构造函数就会被静默移除。要重新定义无参数构造函数，只需按如下方式调用 `TypeBuilder` 类型的 `DefineDefaultConstructor()` 方法：

```
// 创建默认构造函数。
helloWorldClass.DefineDefaultConstructor(
    MethodAttributes.Public);
```

###### 发出 SayHello() 方法

最后，让我们检查发出 `SayHello()` 方法的过程。第一个任务是从 `helloWorldClass` 变量获取 `MethodBuilder` 类型。完成此操作后，定义方法并获取底层的 `ILGenerator` 以注入 CIL 指令，如下所示：

```
// 创建 SayHello 方法。
MethodBuilder sayHiMethod = helloWorldClass.DefineMethod(
    "SayHello", MethodAttributes.Public, null, null);
methodIl = sayHiMethod.GetILGenerator();

// 写入控制台
methodIl.EmitWriteLine("Hello from the HelloWorld class!");
methodIl.Emit(OpCodes.Ret);
```

这里建立了一个公共方法（`MethodAttributes.Public`），它不接受任何参数且不返回任何内容（由 `DefineMethod()` 调用中包含的 `null` 条目标记）。还要注意 `EmitWriteLine()` 调用。`ILGenerator` 类的这个辅助成员会自动以最少的麻烦将一行内容写入标准输出。

###### 使用动态生成的程序集



现在你已经具备了创建程序集的逻辑，接下来只需执行生成的代码即可。调用代码中的逻辑会调用 `CreateMyAsm()` 方法，并获取对已创建 `AssemblyBuilder` 的引用。

接下来，你将运用一些后期绑定技术（参见第 [17](https://doi.org/10.1007/978-1-4842-7869-7_17) 章）来创建 `HelloWorld` 类的实例，并与其成员进行交互。请按如下方式更新你的顶级语句：

```
using System.Reflection;
using System.Reflection.Emit;

Console.WriteLine("***** 神奇的动态程序集构建器应用 *****");

// 使用辅助函数创建程序集构建器。
AssemblyBuilder builder = CreateMyAsm();

// 获取 HelloWorld 类型。
Type hello = builder.GetType("MyAssembly.HelloWorld");

// 创建 HelloWorld 实例并调用正确的构造函数。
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
```

实际上，你刚刚创建了一个能够在运行时创建并执行 .NET Core 程序集的 .NET Core 程序集！至此，我们对 CIL 和动态程序集作用的探讨就告一段落了。希望本章能加深你对 .NET Core 类型系统、CIL 语法和语义，以及 C# 编译器在编译时如何处理代码的理解。

#### 总结

本章概述了 CIL 的语法和语义。与 C# 等更高级的托管语言不同，CIL 不仅定义了一组关键字，还提供了指令（用于定义程序集及其类型的结构）、特性（用于进一步限定给定指令）和操作码（用于实现类型成员）。

你了解了一些以 CIL 为核心的编程工具，并学习了如何使用往返工程通过新的 CIL 指令来修改 .NET 程序集的内容。之后，你花时间学习了如何建立当前（及被引用）程序集、命名空间、类型和成员。最后，我通过一个简单的示例，演示了如何仅使用 CIL、命令行工具和一点手动操作来构建一个 .NET 代码库和可执行文件。

最后，你初步了解了创建*动态程序集*的过程。使用 `System.Reflection.Emit` 命名空间，可以在运行时于内存中定义一个 .NET Core 程序集。正如你所亲身体验到的，使用此 API 需要你对 CIL 代码的语义有相当详细的了解。虽然构建动态程序集对于大多数 .NET Core 应用程序来说并非常见任务，但对于那些需要构建支持工具和其他编程实用程序的人来说，它可能非常有用。

#### 第 19 章：文件 I/O 与对象序列化

在创建桌面应用程序时，在用户会话之间保存信息是很常见的需求。本章将从 .NET 框架的角度探讨几个与 I/O 相关的主题。首要任务是探索 `System.IO` 命名空间中定义的核心类型，并学习如何以编程方式修改机器的目录和文件结构。接下来的任务是探索从基于字符、基于二进制、基于字符串和基于内存的数据存储中进行读取和写入的各种方法。

在学习了如何使用核心 I/O 类型操作文件和目录之后，你将研究相关的*对象序列化*主题。你可以使用对象序列化将对象的状态持久化到（或从）任何派生自 `System.IO.Stream` 的类型中检索出来。



■ **注意** 为确保你能运行本章中的每个示例，请以管理员权限启动 Visual Studio（只需右键单击 Visual Studio 图标并选择“以管理员身份运行”）。如果不这样做，在访问计算机文件系统时可能会遇到运行时安全异常。

## 探索 `System.IO` 命名空间

在 .NET Core 框架中，`System.IO` 命名空间是基类库中专用于基于文件（和基于内存）的输入输出（I/O）服务的区域。与任何命名空间一样，`System.IO` 定义了一组类、接口、枚举、结构和委托，其中大部分可以在 `mscorlib.dll` 中找到。除了 `mscorlib.dll` 中包含的类型外，`System.dll` 程序集还定义了 `System.IO` 命名空间的附加成员。

`System.IO` 命名空间中的许多类型专注于对物理目录和文件的编程操作。然而，其他类型提供了对字符串缓冲区以及原始内存位置进行数据读写支持。表 19-1 概述了核心（非抽象）类，为 `System.IO` 中的功能提供了路线图。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_19`](https://doi.org/10.1007/978-1-4842-7869-7_19#DOI)

## 第 19 章 ■ 文件 I/O 与对象序列化

### 表 19-1. `System.IO` 命名空间的关键成员

| 非抽象 I/O 类类型 | 含义 |
| --- | --- |
| `BinaryReader` | 这些类允许你以二进制值的形式存储和检索原始数据类型（整数、布尔值、字符串等）。 |
| `BinaryWriter` | （同上） |
| `BufferedStream` | 此类为字节流提供临时存储，你可以稍后将其提交到存储中。 |
| `Directory` | 使用这些类来操作机器的目录结构。`Directory` 类型通过*静态成员*公开功能，而 `DirectoryInfo` 类型通过有效的*对象引用*公开类似功能。 |
| `DirectoryInfo` | （同上） |
| `DriveInfo` | 此类提供有关给定机器使用的驱动器的详细信息。 |
| `File` | 使用这些类来操作机器的文件集。`File` 类型通过*静态成员*公开功能，而 `FileInfo` 类型通过有效的*对象引用*公开类似功能。 |
| `FileInfo` | （同上） |
| `FileStream` | 此类提供对以字节流形式表示的数据的随机文件访问（例如，定位功能）。 |
| `FileSystemWatcher` | 此类允许你监视指定目录中外部文件的修改。 |
| `MemoryStream` | 此类提供对存储在内存中而非物理文件中的流式数据的随机访问。 |
| `Path` | 此类以平台无关的方式对包含文件或目录路径信息的 `System.String` 类型执行操作。 |
| `StreamWriter` | 使用这些类将文本信息存储到文件（或从文件检索文本信息）。这些类型不支持随机文件访问。 |
| `StreamReader` | （同上） |
| `StringWriter` | 与 `StreamReader`/`StreamWriter` 类类似，这些类也处理文本信息。但是，底层存储是字符串缓冲区，而不是物理文件。 |
| `StringReader` | （同上） |

除了这些具体的类类型之外，`System.IO` 还定义了几个枚举以及一组抽象类（例如 `Stream`、`TextReader` 和 `TextWriter`），这些抽象类为其所有后代定义了一个共享的多态接口。你将在本章中了解其中许多类型。

## `Directory(Info)` 和 `File(Info)` 类型

`System.IO` 提供了四个类，允许你操作单个文件，并与机器的目录结构进行交互。前两种类型 `Directory` 和 `File` 使用各种静态成员公开创建、删除、复制和移动操作。密切相关的 `FileInfo` 和 `DirectoryInfo` 类型将类似功能公开为实例级方法（因此，你必须使用 `new` 关键字来分配它们）。`Directory` 和 `File` 类直接扩展 `System.Object`，而 `DirectoryInfo` 和



`FileInfo`派生自抽象类型`FileSystemInfo`。

## 第 19 章 ■ 文件 I/O 与对象序列化

`FileInfo`和`DirectoryInfo`通常是获取文件或目录完整详细信息（例如创建时间或读/写能力）的更好选择，因为它们的成员倾向于返回强类型对象。相比之下，`Directory`和`File`类的成员倾向于返回简单的字符串值而非强类型对象。但这仅是一个指导原则；在许多情况下，使用`File`/`FileInfo`或`Directory`/`DirectoryInfo`可以完成相同的工作。

### 抽象基类`FileSystemInfo`

`DirectoryInfo`和`FileInfo`类型从抽象基类`FileSystemInfo`继承了许多行为。大多数情况下，您使用`FileSystemInfo`类的成员来发现给定文件或目录的一般特征（例如创建时间、各种属性等）。表 19-2 列出了一些核心属性。

***表 19-2.** `FileSystemInfo`属性*

| 属性 | 含义 |
|------|------|
| `Attributes` | 获取或设置与当前文件关联的属性，由`FileAttributes`枚举表示（例如，文件或目录是否为只读、加密、隐藏或压缩） |
| `CreationTime` | 获取或设置当前文件或目录的创建时间 |
| `Exists` | 确定给定文件或目录是否存在 |
| `Extension` | 检索文件的扩展名 |
| `FullName` | 获取目录或文件的完整路径 |
| `LastAccessTime` | 获取或设置当前文件或目录的最后访问时间 |
| `LastWriteTime` | 获取或设置当前文件或目录的最后写入时间 |
| `Name` | 获取当前文件或目录的名称 |

`FileSystemInfo`还定义了`Delete()`方法。派生类型实现该方法以从硬盘删除给定文件或目录。此外，您可以在获取属性信息之前调用`Refresh()`，以确保当前文件（或目录）的统计信息不是过时的。

### 使用`DirectoryInfo`类型

您将研究的第一个可创建的 I/O 中心类型是`DirectoryInfo`类。该类包含一组用于创建、移动、删除和枚举目录及子目录的成员。除了其基类（`FileSystemInfo`）提供的功能外，`DirectoryInfo`还提供了表 19-3 中详述的关键成员。

***表 19-3.** `DirectoryInfo`类型的关键成员*

| 成员 | 含义 |
|------|------|
| `Create()` | 在给定路径名称时创建目录（或一组子目录） |
| `CreateSubdirectory()` | 创建子目录 |
| `Delete()` | 删除目录及其所有内容 |
| `GetDirectories()` | 返回一个`DirectoryInfo`对象数组，表示当前目录中的所有子目录 |
| `GetFiles()` | 检索一个`FileInfo`对象数组，表示给定目录中的一组文件 |
| `MoveTo()` | 将目录及其内容移动到新路径 |
| `Parent` | 检索此目录的父目录 |
| `Root` | 获取路径的根部分 |

您通过将特定目录路径作为构造函数参数来开始使用`DirectoryInfo`类型。如果要获取对当前工作目录（执行应用程序的目录）的访问权限，请使用点（`.`）表示法。以下是一些示例：

```
// 绑定到当前工作目录。
DirectoryInfo dir1 = new DirectoryInfo(".");

// 绑定到 C:\Windows，
// 使用逐字字符串。
DirectoryInfo dir2 = new DirectoryInfo(@"C:\Windows");
```

在第二个示例中，您假设传递给构造函数的路径（`C:\Windows`）已存在于物理机器上。但是，如果您尝试与不存在的目录交互，则会抛出`System.IO.DirectoryNotFoundException`。因此，如果您指定了一个尚未创建的目录，则需要先调用`Create()`方法，如下所示：

```
// 绑定到一个不存在的目录，然后创建它。
```



`DirectoryInfo dir3 = new DirectoryInfo(@"C:\MyCode\Testing");`

`dir3.Create();`

前面示例中使用的路径语法以 Windows 为中心。如果你正在为不同平台开发 .NET 应用程序，则应使用 `Path.VolumeSeparatorChar` 和 `Path.DirectorySeparatorChar` 构造，它们会根据平台生成相应的字符。

将前面的代码更新为以下内容：

```
DirectoryInfo dir3 = new DirectoryInfo(
    $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}MyCode{Path.DirectorySeparatorChar}Testing");
```

创建 `DirectoryInfo` 对象后，你可以使用从 `FileSystemInfo` 继承的任何属性来检查底层目录的内容。为了演示这一点，请创建一个名为 `DirectoryApp` 的新控制台应用程序项目，并更新你的 C# 文件以导入 `System` 和 `System.IO`。用以下新的静态方法更新你的 `Program.cs` 文件，该方法创建一个映射到 `C:\Windows` 的新 `DirectoryInfo` 对象（如有必要，请调整你的路径），并显示一些有趣的统计信息：

```
Console.WriteLine("***** Fun with Directory(Info) *****\n");
ShowWindowsDirectoryInfo();
Console.ReadLine();

static void ShowWindowsDirectoryInfo()
{
    // 转储目录信息。如果你不在 Windows 上，请插入另一个目录
    DirectoryInfo dir = new DirectoryInfo($@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Windows");
    Console.WriteLine("***** Directory Info *****");
    Console.WriteLine("FullName: {0}", dir.FullName);
    Console.WriteLine("Name: {0}", dir.Name);
    Console.WriteLine("Parent: {0}", dir.Parent);
    Console.WriteLine("Creation: {0}", dir.CreationTime);
    Console.WriteLine("Attributes: {0}", dir.Attributes);
    Console.WriteLine("Root: {0}", dir.Root);
    Console.WriteLine("**************************\n");
}
```

虽然你的输出可能有所不同，但你应该会看到类似以下内容：

```
***** Fun with Directory(Info) *****
***** Directory Info *****
FullName: C:\Windows
Name: Windows
Parent:
Creation: 3/19/2019 00:37:22
Attributes: Directory
Root: C:\
**************************
```

> **注意** 如果你不在 Windows 机器上，这些示例的输出将显示不同的目录分隔符。

## 使用 DirectoryInfo 类型枚举文件

除了获取现有目录的基本详细信息之外，你还可以扩展当前示例以使用 `DirectoryInfo` 类型的一些方法。首先，你可以利用 `GetFiles()` 方法获取位于 `C:\Windows\Web\Wallpaper` 目录中的所有 `*.jpg` 文件的信息（如有必要，请将此目录更新为你的机器上包含图像的目录）。

`GetFiles()` 方法返回一个 `FileInfo` 对象数组，每个对象都公开了特定文件的详细信息（你将在本章后面了解 `FileInfo` 类型的完整详细信息）。在 `Program.cs` 文件中创建以下静态方法：

```
static void DisplayImageFiles()
{
    DirectoryInfo dir = new
        DirectoryInfo($@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Windows{Path.DirectorySeparatorChar}Web{Path.DirectorySeparatorChar}Wallpaper");
    // 获取所有扩展名为 *.jpg 的文件。
    FileInfo[] imageFiles =
        dir.GetFiles("*.jpg", SearchOption.AllDirectories);
    // 找到了多少个？
    Console.WriteLine("Found {0} *.jpg files\n", imageFiles.Length);
    // 现在打印每个文件的信息。
    foreach (FileInfo f in imageFiles)
    {
        Console.WriteLine("***************************");
        Console.WriteLine("File name: {0}", f.Name);
        Console.WriteLine("File size: {0}", f.Length);
        Console.WriteLine("Creation: {0}", f.CreationTime);
        Console.WriteLine("Attributes: {0}", f.Attributes);
        Console.WriteLine("***************************\n");
    }
}
```

请注意，在调用 `GetFiles()` 时指定了一个搜索选项；这样做是为了在根目录的所有子目录中进行查找。运行应用程序后，你将看到所有与搜索模式匹配的文件的列表。

## 使用 DirectoryInfo 类型创建子目录



您可以通过编程方式使用`DirectoryInfo.CreateSubdirectory()`方法扩展目录结构。该方法可以在单次函数调用中创建单个子目录，也可以创建多个嵌套子目录。以下示例演示了如何操作，在应用程序执行目录（用`.`表示）的目录结构中扩展一些自定义子目录：

```
static void ModifyAppDirectory()
{
    DirectoryInfo dir = new DirectoryInfo(".");
    // 在应用程序目录下创建 \MyFolder
    dir.CreateSubdirectory("MyFolder");
    // 在应用程序目录下创建 \MyFolder2\Data
    dir.CreateSubdirectory(
        $@"MyFolder2{Path.DirectorySeparatorChar}Data");
}
```

您不需要捕获`CreateSubdirectory()`方法的返回值，但应该知道，成功执行后会返回一个表示新创建项的`DirectoryInfo`对象。请考虑对上述方法进行以下更新：

```
static void ModifyAppDirectory()
{
    DirectoryInfo dir = new DirectoryInfo(".");
    // 在初始目录下创建 \MyFolder
    dir.CreateSubdirectory("MyFolder");
    // 捕获返回的 DirectoryInfo 对象
    DirectoryInfo myDataFolder = dir.CreateSubdirectory(
        $@"MyFolder2{Path.DirectorySeparatorChar}Data");
    // 打印路径 ..\MyFolder2\Data
    Console.WriteLine("New Folder is: {0}", myDataFolder);
}
```

如果从顶级语句调用此方法，并使用 Windows 资源管理器检查 Windows 目录，您将看到新的子目录已创建并存在。

## 使用 `Directory` 类型

您已经了解了`DirectoryInfo`类型的使用；现在可以学习`Directory`类型。大多数情况下，`Directory`的静态成员模仿了`DirectoryInfo`定义的实例级成员提供的功能。但请记住，`Directory`的成员通常返回字符串数据，而不是强类型的`FileInfo`/`DirectoryInfo`对象。

现在让我们看看`Directory`类型的一些功能。以下最终辅助函数显示当前计算机上映射的所有驱动器的名称（使用`Directory.GetLogicalDrives()`方法），并使用静态`Directory.Delete()`方法删除之前创建的`\MyFolder`和`\MyFolder2\Data`子目录。

```
static void FunWithDirectoryType()
{
    // 列出当前计算机上的所有驱动器
    string[] drives = Directory.GetLogicalDrives();
    Console.WriteLine("Here are your drives:");
    foreach (string s in drives)
    {
        Console.WriteLine("--> {0} ", s);
    }
    // 删除已创建的内容
    Console.WriteLine("Press Enter to delete directories");
    Console.ReadLine();
    try
    {
        Directory.Delete("MyFolder");
        // 第二个参数指定是否要销毁任何子目录
        Directory.Delete("MyFolder2", true);
    }
    catch (IOException e)
    {
        Console.WriteLine(e.Message);
    }
}
```

## 使用 `DriveInfo` 类类型

`System.IO`命名空间提供了一个名为`DriveInfo`的类。与`Directory.GetLogicalDrives()`类似，静态`DriveInfo.GetDrives()`方法允许您发现计算机驱动器的名称。但与`Directory.GetLogicalDrives()`不同的是，`DriveInfo`提供了许多其他详细信息（例如，驱动器类型、可用空间和卷标）。请考虑以下在名为`DriveInfoApp`的新控制台应用程序项目中定义的`Program.cs`文件：

```
// 获取所有驱动器的信息
DriveInfo[] myDrives = DriveInfo.GetDrives();
// 现在打印驱动器统计信息
foreach(DriveInfo d in myDrives)
{
    Console.WriteLine("Name: {0}", d.Name);
    Console.WriteLine("Type: {0}", d.DriveType);
    // 检查驱动器是否已挂载
    if(d.IsReady)
    {
        Console.WriteLine("Free space: {0}", d.TotalFreeSpace);
        Console.WriteLine("Format: {0}", d.DriveFormat);
        Console.WriteLine("Label: {0}", d.VolumeLabel);
    }
    Console.WriteLine();
}
Console.ReadLine();
```

以下是可能的输出：

```
***** Fun with DriveInfo *****
Name: C:\
Type: Fixed
Free space: 284131119104
Format: NTFS
Label: OS
```



#### 第 19 章：文件 I/O 与对象序列化

名称：`M:\`

类型：网络驱动器

可用空间：4711871942656

格式：NTFS

卷标：DigitalMedia

至此，你已经了解了`Directory`、`DirectoryInfo`和`DriveInfo`类的一些核心行为。接下来，你将学习如何创建、打开、关闭和删除填充指定目录的文件。

## 使用`FileInfo`类

如之前的`DirectoryApp`示例所示，`FileInfo`类允许你获取硬盘上现有文件的详细信息（例如创建时间、大小和文件属性），并辅助文件的创建、复制、移动和删除。除了继承自`FileSystemInfo`的功能集外，你还可以找到`FileInfo`类特有的一些核心成员，如表 19-4 所述。

**表 19-4.** `FileInfo`核心成员

| 成员 | 含义 |
|--------|-----------------|
| `AppendText()` | 创建一个`StreamWriter`对象（稍后介绍），用于向文件追加文本 |
| `CopyTo()` | 将现有文件复制到新文件 |
| `Create()` | 创建一个新文件并返回一个`FileStream`对象（稍后介绍），用于与新创建的文件交互 |
| `CreateText()` | 创建一个`StreamWriter`对象，用于写入新的文本文件 |
| `Delete()` | 删除与`FileInfo`实例绑定的文件 |
| `Directory` | 获取父目录的实例 |
| `DirectoryName` | 获取父目录的完整路径 |
| `Length` | 获取当前文件的大小 |
| `MoveTo()` | 将指定文件移动到新位置，并可选择指定新文件名 |
| `Name` | 获取文件名 |
| `Open()` | 以各种读/写和共享权限打开文件 |
| `OpenRead()` | 创建一个只读的`FileStream`对象 |
| `OpenText()` | 创建一个`StreamReader`对象（稍后介绍），用于从现有文本文件读取 |
| `OpenWrite()` | 创建一个只写的`FileStream`对象 |

请注意，`FileInfo`类的大多数方法都会返回一个特定的 I/O 核心对象（例如`FileStream`和`StreamWriter`），允许你开始以各种格式向关联文件写入数据或从中读取数据。稍后你将了解这些类型；不过，在查看工作示例之前，先了解使用`FileInfo`类类型获取文件句柄的各种方法会很有帮助。

## `FileInfo.Create()`方法

接下来的示例均位于名为`SimpleFileIO`的控制台应用程序中。创建文件句柄的一种方法是使用`FileInfo.Create()`方法，如下所示：

```csharp
Console.WriteLine("***** 使用 File 类型进行简单 I/O *****\n");

// 更改为你机器上具有读/写访问权限的文件夹，或以管理员身份运行
var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}temp{Path.DirectorySeparatorChar}Test.dat";

// 在 C 盘上创建一个新文件。
FileInfo f = new FileInfo(fileName);
FileStream fs = f.Create();

// 使用 FileStream 对象...
// 关闭文件流。
fs.Close();
```

**注意：** 根据你的用户权限和系统配置，这些示例可能需要以管理员身份运行 Visual Studio。

请注意，`FileInfo.Create()`方法返回一个`FileStream`对象，该对象公开了对底层文件的同步和异步写入/读取操作（稍后将详细介绍）。请注意，`FileInfo.Create()`返回的`FileStream`对象授予所有用户完全的读/写访问权限。

另外请注意，在使用完当前的`FileStream`对象后，必须确保关闭句柄以释放底层非托管流资源。鉴于`FileStream`实现了`IDisposable`，你可以使用 C#的`using`作用域让编译器生成清理逻辑（详见第 8 章），如下所示：

```csharp
var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
...

// 将文件流包装在 using 语句中
// 为文件 I/O 定义 using 作用域
FileInfo f1 = new FileInfo(fileName);
using (FileStream fs1 = f1.Create())
{
```



// 使用 `FileStream` 对象...

}

`f1.Delete();`

> **注意** 本章中的几乎所有示例都包含 `using` 语句。我本可以使用新的 `using` 声明语法，但在本次重写中选择了不使用，以便让示例专注于我们正在探讨的 `System.IO` 组件。

## `FileInfo.Open()` 方法

你可以使用 `FileInfo.Open()` 方法打开现有文件，也可以用它创建新文件，其精确度远超 `FileInfo.Create()`。这是因为 `Open()` 通常需要多个参数来精确指定如何操作你想要处理的文件。一旦 `Open()` 调用完成，你将获得一个 `FileStream` 对象。请考虑以下逻辑：

```
var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
...
// 通过 FileInfo.Open() 创建一个新文件。
FileInfo f2 = new FileInfo(fileName);
using(FileStream fs2 = f2.Open(FileMode.OpenOrCreate,
    FileAccess.ReadWrite, FileShare.None))
{
    // 使用 FileStream 对象...
}
f2.Delete();
```

这个重载版本的 `Open()` 方法需要三个参数。`Open()` 方法的第一个参数指定了 I/O 请求的基本类型（例如，创建新文件、打开现有文件、追加到文件），你可以使用 `FileMode` 枚举来指定（详情见表 19-5），如下所示：

```
public enum FileMode
{
    CreateNew,
    Create,
    Open,
    OpenOrCreate,
    Truncate,
    Append
}
```

**表 19-5.** `FileMode` 枚举的成员

| 成员 | 含义 |
| --- | --- |
| `CreateNew` | 通知操作系统创建一个新文件。如果文件已存在，则抛出 `IOException`。 |
| `Create` | 通知操作系统创建一个新文件。如果文件已存在，则会被覆盖。 |
| `Open` | 打开一个现有文件。如果文件不存在，则抛出 `FileNotFoundException`。 |
| `OpenOrCreate` | 如果文件存在则打开；否则，创建一个新文件。 |
| `Truncate` | 打开一个现有文件并将其大小截断为 0 字节。 |
| `Append` | 打开一个文件，移动到文件末尾，并开始写入操作（此标志仅可用于只写流）。如果文件不存在，则创建一个新文件。 |

`Open()` 方法的第二个参数是 `FileAccess` 枚举的一个值，用于确定底层流的读/写行为，如下所示：

```
public enum FileAccess
{
    Read,
    Write,
    ReadWrite
}
```

最后，`Open()` 方法的第三个参数 `FileShare` 指定了如何在其他文件处理程序之间共享文件。以下是核心名称：

```
public enum FileShare
{
    None,
    Read,
    Write,
    ReadWrite,
    Delete,
    Inheritable
}
```

## `FileInfo.OpenRead()` 和 `FileInfo.OpenWrite()` 方法

`FileInfo.Open()` 方法允许你以灵活的方式获取文件句柄，但 `FileInfo` 类也提供了名为 `OpenRead()` 和 `OpenWrite()` 的成员。正如你所想，这些方法会返回一个配置好的只读或只写 `FileStream` 对象，无需提供各种枚举值。与 `FileInfo.Create()` 和 `FileInfo.Open()` 类似，`OpenRead()` 和 `OpenWrite()` 返回一个 `FileStream` 对象。

请注意，`OpenRead()` 方法要求文件必须已经存在。以下代码创建文件，然后关闭 `FileStream`，以便 `OpenRead()` 方法可以使用它：

```
f3.Create().Close();
```

以下是完整示例：

```
var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
...
// 获取一个具有只读权限的 FileStream 对象。
FileInfo f3 = new FileInfo(fileName);
//使用 OpenRead 前文件必须存在
f3.Create().Close();
using(FileStream readOnlyStream = f3.OpenRead())
{
    // 使用 FileStream 对象...
}
f3.Delete();
```

```
// 现在获取一个具有只写权限的 FileStream 对象。
FileInfo f4 = new FileInfo(fileName);
using(FileStream writeOnlyStream = f4.OpenWrite())
{
    // 使用 FileStream 对象...
}
f4.Delete();
```

## `FileInfo.OpenText()` 方法



# 文件 I/O 与对象序列化

## 使用 `FileInfo` 类型

`FileInfo` 类型中另一个以 open 为核心的成员是 `OpenText()`。与 `Create()`、`Open()`、`OpenRead()` 或 `OpenWrite()` 不同，`OpenText()` 方法返回的是 `StreamReader` 类型的实例，而非 `FileStream` 类型。假设你的 `C:` 盘下有一个名为 `boot.ini` 的文件，以下代码片段可让你访问其内容：

```csharp
var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";

// 获取一个 StreamReader 对象。
// 如果不是在 Windows 机器上，请相应修改文件名
FileInfo f5 = new FileInfo(fileName);
// 使用 OpenText 前文件必须存在
f5.Create().Close();

using(StreamReader sreader = f5.OpenText())
{
    // 使用 StreamReader 对象...
}

f5.Delete();
```

稍后你将看到，`StreamReader` 类型提供了一种从底层文件读取字符数据的方法。

### `FileInfo.CreateText()` 和 `FileInfo.AppendText()` 方法

目前值得关注的最后两个 `FileInfo` 方法是 `CreateText()` 和 `AppendText()`。两者都返回一个 `StreamWriter` 对象，如下所示：

```csharp
var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";

FileInfo f6 = new FileInfo(fileName);
using(StreamWriter swriter = f6.CreateText())
{
    // 使用 StreamWriter 对象...
}
f6.Delete();

FileInfo f7 = new FileInfo(fileName);
using(StreamWriter swriterAppend = f7.AppendText())
{
    // 使用 StreamWriter 对象...
}
f7.Delete();
```

正如你可能猜到的，`StreamWriter` 类型提供了一种向底层文件写入字符数据的方法。

## 使用 `File` 类型

`File` 类型使用多个静态成员提供与 `FileInfo` 类型几乎相同的功能。与 `FileInfo` 类似，`File` 也提供了 `AppendText()`、`Create()`、`CreateText()`、`Open()`、`OpenRead()`、`OpenWrite()` 和 `OpenText()` 方法。在许多情况下，你可以互换使用 `File` 和 `FileInfo` 类型。请注意，`OpenText()` 和 `OpenRead()` 要求文件已存在。为了演示这一点，你可以改用 `File` 类型来简化之前的每个 `FileStream` 示例，如下所示：

```csharp
var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";

// 使用 File 代替 FileInfo
using (FileStream fs8 = File.Create(fileName))
{
    // 使用 FileStream 对象...
}
File.Delete(fileName);

// 通过 FileInfo.Open() 创建一个新文件。
using(FileStream fs9 = File.Open(fileName,
    FileMode.OpenOrCreate, FileAccess.ReadWrite,
    FileShare.None))
{
    // 使用 FileStream 对象...
}

// 获取一个具有只读权限的 FileStream 对象。
using(FileStream readOnlyStream = File.OpenRead(fileName))
{}

File.Delete(fileName);

// 获取一个具有只写权限的 FileStream 对象。
using(FileStream writeOnlyStream = File.OpenWrite(fileName))
{}

// 获取一个 StreamReader 对象。
using(StreamReader sreader = File.OpenText(fileName))
{}

File.Delete(fileName);

// 获取一些 StreamWriter 对象。
using(StreamWriter swriter = File.CreateText(fileName))
{}

File.Delete(fileName);

using(StreamWriter swriterAppend =
    File.AppendText(fileName))
{}

File.Delete(fileName);
```

### 其他以文件为核心的成员

`File` 类型还支持一些成员，如表 19-6 所示，这些成员可以极大地简化文本数据的读写过程。

**表 19-6.** `File` 类型的方法

| 方法 | 作用说明 |
|--------|----------------|
| `ReadAllBytes()` | 打开指定文件，将二进制数据作为字节数组返回，然后关闭文件 |
| `ReadAllLines()` | 打开指定文件，将字符数据作为字符串数组返回，然后关闭文件 |
| `ReadAllText()` | 打开指定文件，将字符数据作为 `System.String` 返回，然后关闭文件 |
| `WriteAllBytes()` | 打开指定文件，写入字节数组，然后关闭文件 |
| `WriteAllLines()` | 打开指定文件，写入字符串数组，然后关闭文件 |
| `WriteAllText()` | 打开指定文件，从指定字符串写入字符数据，然后关闭文件 |



你可以使用 `File` 类型的这些方法，仅需几行代码就能读写批量数据。更棒的是，这些成员都会自动关闭底层文件句柄。例如，以下代码以最简方式将字符串数据持久化到 `C:` 盘的新文件中（并将其读入内存）：

```
Console.WriteLine("***** 使用 File 类型进行简单 I/O *****\n");

string[] myTasks = {
    "修理浴室水槽", "给戴夫打电话",
    "给爸妈打电话", "玩 Xbox One"
};

// 将所有数据写入 C 盘文件。
File.WriteAllLines(@"tasks.txt", myTasks);

// 全部读回并打印输出。
foreach (string task in File.ReadAllLines(@"tasks.txt"))
{
    Console.WriteLine("待办事项: {0}", task);
}

Console.ReadLine();

File.Delete("tasks.txt");
```

这里的要点是，当你需要快速获取文件句柄时，`File` 类型能帮你省去不少敲键功夫。不过，先创建 `FileInfo` 对象的一个好处是，你可以利用抽象基类 `FileSystemInfo` 的成员来调查文件信息。

## 抽象流类

至此，你已经看到了多种获取 `FileStream`、`StreamReader` 和 `StreamWriter` 对象的方法，但尚未使用这些类型从文件读取数据或向文件写入数据。要理解如何操作，你需要熟悉*流*的概念。在 I/O 操作领域，*流*代表在源和目标之间流动的数据块。流提供了一种与*字节序列*交互的通用方式，无论存储或显示这些字节的设备（例如文件、网络连接或打印机）是什么类型。

抽象类 `System.IO.Stream` 定义了多个成员，这些成员支持与存储介质（例如底层文件或内存位置）进行同步和异步交互。

> **注意** 流的概念并不仅限于文件 I/O。实际上，.NET 库为网络、内存位置以及其他以流为中心的抽象提供了流访问。

再次强调，`Stream` 的后代将数据表示为原始的字节流；因此，直接处理原始流可能会相当晦涩。某些 `Stream` 派生类型支持*查找*，这指的是获取和调整流中当前位置的过程。表 19-7 通过描述 `Stream` 类的核心成员，帮助你理解该类提供的功能。

**表 19-7. 抽象 Stream 成员**

| 成员 | 含义 |
|--------|----------------|
| `CanRead` | 确定当前流是否支持读取、查找和/或写入。 |
| `CanWrite` | |
| `CanSeek` | |
| `Close()` | 关闭当前流并释放与当前流关联的所有资源（如套接字和文件句柄）。在内部，此方法被别名为 `Dispose()` 方法；因此，*关闭流*在功能上等同于*释放流*。 |
| `Flush()` | 使用缓冲区的当前状态更新底层数据源或存储库，然后清除缓冲区。如果流未实现缓冲区，则此方法不执行任何操作。 |
| `Length` | 返回流的长度（以字节为单位）。 |
| `Position` | 确定当前流中的位置。 |
| `Read()` | 从当前流中读取一个字节序列（或单个字节），并将流中的当前位置向前移动读取的字节数。 |
| `ReadByte()` | |
| `ReadAsync()` | |
| `Seek()` | 设置当前流中的位置。 |
| `SetLength()` | 设置当前流的长度。 |
| `Write()` | 向当前流中写入一个字节序列（或单个字节），并将此流中的当前位置向前移动写入的字节数。 |
| `WriteByte()` | |
| `WriteAsync()` | |

## 使用 FileStream

`FileStream` 类以适合基于文件的流式处理的方式，为抽象 `Stream` 成员提供了实现。它是一个原始流；只能读取或写入单个字节或字节数组。不过，你通常不需要直接与 `FileStream` 类型的成员交互。



# 文件 I/O 与对象序列化

相反，你可能会使用各种*流包装器*，它们使得处理文本数据或 `.NET` 类型更加容易。尽管如此，你会发现尝试 `FileStream` 类型的同步读写功能是很有帮助的。

假设你有一个名为 `FileStreamApp` 的新控制台应用程序项目（并确保 `System.Text` 命名空间已导入到你的初始 C# 代码文件中）。你的目标是向一个名为 `myMessage.dat` 的新文件写入一条简单的文本消息。然而，由于 `FileStream` 只能操作原始字节，你需要将 `System.String` 类型编码为相应的字节数组。幸运的是，`System.Text` 命名空间定义了一个名为 `Encoding` 的类型，它提供了将字符串编码为（或从）字节数组解码的成员。

编码后，字节数组通过 `FileStream.Write()` 方法持久化到文件中。要将字节读回内存，你必须使用 `Position` 属性重置流的内部位置，并调用 `ReadByte()` 方法。最后，你将原始字节数组和解码后的字符串显示到控制台。以下是完整代码：

```csharp
using System.Text;

// Don't forget to import the System.Text namespaces.

Console.WriteLine("***** Fun with FileStreams *****\n");

// Obtain a FileStream object.
using(FileStream fStream = File.Open("myMessage.dat",
    FileMode.Create))
{
    // Encode a string as an array of bytes.
    string msg = "Hello!";
    byte[] msgAsByteArray = Encoding.Default.GetBytes(msg);

    // Write byte[] to file.
    fStream.Write(msgAsByteArray, 0, msgAsByteArray.Length);

    // Reset internal position of stream.
    fStream.Position = 0;

    // Read the types from file and display to console.
    Console.Write("Your message as an array of bytes: ");
    byte[] bytesFromFile = new byte[msgAsByteArray.Length];
    for (int i = 0; i < msgAsByteArray.Length; i++)
    {
        bytesFromFile[i] = (byte)fStream.ReadByte();
        Console.Write(bytesFromFile[i]);
    }

    // Display decoded messages.
    Console.Write("\nDecoded Message: ");
    Console.WriteLine(Encoding.Default.GetString(bytesFromFile));
    Console.ReadLine();
}

File.Delete("myMessage.dat");
```

这个示例向文件填充了数据，但也凸显了直接使用 `FileStream` 类型的主要缺点：它要求操作原始字节。其他从 `Stream` 派生的类型也以类似方式工作。例如，如果你想向内存区域写入一系列字节，可以分配一个 `MemoryStream`。

如前所述，`System.IO` 命名空间提供了几种*读取器*和*写入器*类型，它们封装了与 `Stream` 派生类型交互的细节。

## 使用 `StreamWriter` 和 `StreamReader`

当你需要读取或写入基于字符的数据（例如字符串）时，`StreamWriter` 和 `StreamReader` 类非常有用。两者默认都使用 Unicode 字符工作；但是，你可以通过提供一个正确配置的 `System.Text.Encoding` 对象引用来更改这一点。为简单起见，假设默认的 Unicode 编码符合要求。

`StreamReader` 派生自一个名为 `TextReader` 的抽象类型，相关的 `StringReader` 类型也是如此（本章稍后讨论）。`TextReader` 基类为每个派生类提供了一组有限的功能；具体来说，它提供了读取和窥视字符流的能力。

`StreamWriter` 类型（以及 `StringWriter`，你将在本章稍后学习）派生自一个名为 `TextWriter` 的抽象基类。该类定义了允许派生类型向给定字符流写入文本数据的成员。

为了帮助你理解 `StreamWriter` 和 `StringWriter` 类的核心写入能力，表 19-8 描述了抽象 `TextWriter` 基类的核心成员。

**表 19-8.** `TextWriter` 的核心成员

| 成员 | 含义 |
|------|------|
| `Close()` | 关闭写入器并释放相关资源 |



# TextWriter 类成员

`Close()`

此方法关闭写入器并释放所有关联资源。在此过程中，缓冲区会自动刷新（再次说明，此成员在功能上等同于调用`Dispose()`方法）。

`Flush()`

此方法清除当前写入器的所有缓冲区，并将所有缓冲数据写入底层设备；但是，它不会关闭写入器。

`NewLine`

此属性指示派生写入器类的换行常量。Windows 操作系统的默认行终止符是回车符后跟换行符（`\r\n`）。

`Write()`

此重载方法将数据写入文本流，不带换行常量。

`WriteAsync()`

`WriteLine()`

此重载方法将数据写入文本流，并带换行常量。

`WriteLineAsync()`

> **注意** `TextWriter`类的最后两个成员可能看起来很熟悉。如果你还记得，`System.Console`类型具有`Write()`和`WriteLine()`成员，它们将文本数据推送到标准输出设备。实际上，`Console.In`属性包装了一个`TextReader`，而`Console.Out`属性包装了一个`TextWriter`。

派生的`StreamWriter`类为`Write()`、`Close()`和`Flush()`方法提供了适当的实现，并定义了额外的`AutoFlush`属性。当设置为`true`时，此属性强制`StreamWriter`在每次执行写入操作时刷新所有数据。请注意，如果将`AutoFlush`设置为`false`，并且在使用`StreamWriter`完成写入时始终调用`Close()`，则可以获得更好的性能。

## 写入文本文件

要查看`StreamWriter`类型的实际应用，请创建一个名为`StreamWriterReaderApp`的新控制台应用程序项目。以下代码使用`File.CreateText()`方法在当前执行文件夹中创建一个名为`reminders.txt`的新文件。使用获得的`StreamWriter`对象，你可以向新文件添加一些文本数据。

```
Console.WriteLine("***** Fun with StreamWriter / StreamReader *****\n");

// Get a StreamWriter and write string data.
using(StreamWriter writer = File.CreateText("reminders.txt"))
{
    writer.WriteLine("Don't forget Mother's Day this year...");
    writer.WriteLine("Don't forget Father's Day this year...");
    writer.WriteLine("Don't forget these numbers:");
    for(int i = 0; i < 10; i++)
    {
        writer.Write(i + " ");
    }
    // Insert a new line.
    writer.Write(writer.NewLine);
}

Console.WriteLine("Created file and wrote some thoughts...");
Console.ReadLine();

//File.Delete("reminders.txt");
```

运行此程序后，你可以检查此新文件的内容。你会在项目的根目录（Visual Studio Code）或`bin\Debug\net6.0`文件夹（Visual Studio）中找到此文件，因为你在调用`CreateText()`时未指定绝对路径，文件位置默认为程序集的当前执行目录。

## 从文本文件读取

接下来，你将学习如何使用相应的`StreamReader`类型以编程方式从文件读取数据。回想一下，此类派生自抽象类`TextReader`，它提供了表 19-9 中描述的功能。

**表 19-9.** `TextReader`核心成员

| 成员 | 含义 |
|------|------|
| `Peek()` | 返回下一个可用字符（表示为整数），而不更改读取器的位置。值`-1`表示你已到达流的末尾。 |
| `Read()` | 从输入流读取数据。 |
| `ReadAsync()` | |
| `ReadBlock()` | 从当前流中读取指定最大数量的字符，并将数据写入缓冲区，从指定索引开始。 |
| `ReadBlockAsync()` | |
| `ReadLine()` | 从当前流中读取一行字符，并将数据作为字符串返回（`null`字符串表示 EOF）。 |
| `ReadLineAsync()` | |
| `ReadToEnd()` | 从当前位置读取到流的末尾的所有字符，并将它们作为单个字符串返回。 |
| `ReadToEndAsync()` | |

如果现在扩展现有示例应用程序以使用`StreamReader`，则可以读取文本



从`reminders.txt`文件读取数据，如下所示：

```csharp
Console.WriteLine("***** Fun with StreamWriter / StreamReader *****\n");

// Now read data from file.
Console.WriteLine("Here are your thoughts:\n");

using(StreamReader sr = File.OpenText("reminders.txt"))
{
    string input = null;
    while ((input = sr.ReadLine()) != null)
    {
        Console.WriteLine (input);
    }
}

Console.ReadLine();
```

运行程序后，您将看到`reminders.txt`中的字符数据显示在控制台中。

## 直接创建`StreamWriter`/`StreamReader`类型

使用`System.IO`中的类型时，一个令人困惑的方面是，您通常可以使用不同的方法实现相同的结果。例如，您已经看到可以使用`CreateText()`方法通过`File`或`FileInfo`类型获取`StreamWriter`。碰巧的是，您还可以通过另一种方式使用`StreamWriter`和`StreamReader`：直接创建它们。例如，您可以按如下方式改造当前应用程序：

```csharp
Console.WriteLine("***** Fun with StreamWriter / StreamReader *****\n");

// Get a StreamWriter and write string data.
using(StreamWriter writer = new StreamWriter("reminders.txt"))
{
    ...
}

// Now read data from file.
using(StreamReader sr = new StreamReader("reminders.txt"))
{
    ...
}
```

尽管看到这么多看似相同的文件 I/O 方法可能会让人有些困惑，但请记住，这带来了更大的灵活性。无论如何，既然您已经了解了如何使用`StreamWriter`和`StreamReader`类型在给定文件中移动字符数据，那么您现在可以准备研究`StringWriter`和`StringReader`类的作用了。

## 使用`StringWriter`和`StringReader`

您可以使用`StringWriter`和`StringReader`类型将文本信息视为内存中的字符流。当您希望将基于字符的信息附加到底层缓冲区时，这可能会很有帮助。以下控制台应用程序项目（名为`StringReaderWriterApp`）通过将一块字符串数据写入`StringWriter`对象（而不是本地硬盘上的文件）来说明这一点（不要忘记导入`System.Text`）：

```csharp
using System.Text;

Console.WriteLine("***** Fun with StringWriter / StringReader *****\n");

// Create a StringWriter and emit character data to memory.
using(StringWriter strWriter = new StringWriter())
{
    strWriter.WriteLine("Don't forget Mother's Day this year...");

    // Get a copy of the contents (stored in a string) and dump
    // to console.
    Console.WriteLine("Contents of StringWriter:\n{0}", strWriter);
}

Console.ReadLine();
```

`StringWriter`和`StreamWriter`都派生自同一个基类（`TextWriter`），因此写入逻辑是相似的。但是，鉴于`StringWriter`的性质，您还应该知道，此类允许您使用以下`GetStringBuilder()`方法提取`System.Text.StringBuilder`对象：

```csharp
using (StringWriter strWriter = new StringWriter())
{
    strWriter.WriteLine("Don't forget Mother's Day this year...");
    Console.WriteLine("Contents of StringWriter:\n{0}", strWriter);

    // Get the internal StringBuilder.
    StringBuilder sb = strWriter.GetStringBuilder();
    sb.Insert(0, "Hey!! ");
    Console.WriteLine("-> {0}", sb.ToString());
    sb.Remove(0, "Hey!! ".Length);
    Console.WriteLine("-> {0}", sb.ToString());
}
```

当您想要从字符数据流中读取时，可以使用相应的`StringReader`类型，该类型（正如您所期望的）与相关的`StreamReader`类功能相同。实际上，`StringReader`类所做的只是重写继承的成员，以便从字符数据块（而不是文件）中读取，如下所示：

```csharp
using (StringWriter strWriter = new StringWriter())
{
    strWriter.WriteLine("Don't forget Mother's Day this year...");
    Console.WriteLine("Contents of StringWriter:\n{0}", strWriter);

    // Read data from the StringWriter.
    using (StringReader strReader = new StringReader(strWriter.ToString()))
    {
```


```csharp
string input = null;

while ((input = strReader.ReadLine()) != null)
{
    Console.WriteLine(input);
}
```

## 使用 `BinaryWriter` 和 `BinaryReader`

本节将介绍最后一组写入器/读取器：`BinaryReader` 和 `BinaryWriter`。两者都直接派生自 `System.Object`。这些类型允许你以紧凑的二进制格式将离散数据类型读写到底层流中。`BinaryWriter` 类定义了一个高度重载的 `Write()` 方法，用于将数据类型放入底层流中。除了 `Write()` 成员外，`BinaryWriter` 还提供了其他成员，允许你获取或设置派生自 `Stream` 的类型；它还支持对数据的随机访问（见表 19-10）。

**表 19-10.** `BinaryWriter` 核心成员

| 成员 | 含义 |
|--------|-----------------|
| `BaseStream` | 此只读属性提供对与 `BinaryWriter` 对象一起使用的底层流的访问。 |
| `Close()` | 此方法关闭二进制流。 |
| `Flush()` | 此方法刷新二进制流。 |
| `Seek()` | 此方法设置当前流中的位置。 |
| `Write()` | 此方法将值写入当前流。 |

`BinaryReader` 类通过表 19-11 中描述的成员补充了 `BinaryWriter` 提供的功能。

**表 19-11.** `BinaryReader` 核心成员

| 成员 | 含义 |
|--------|-----------------|
| `BaseStream` | 此只读属性提供对与 `BinaryReader` 对象一起使用的底层流的访问。 |
| `Close()` | 此方法关闭二进制读取器。 |
| `PeekChar()` | 此方法返回下一个可用字符，但不推进流中的位置。 |
| `Read()` | 此方法读取一组给定的字节或字符，并将其存储到传入的数组中。 |
| `ReadXXXX()` | `BinaryReader` 类定义了多种读取方法，用于从流中获取下一个类型（例如 `ReadBoolean()`、`ReadByte()` 和 `ReadInt32()`）。 |

第 19 章 ■ 文件 I/O 与对象序列化

以下示例（一个名为 `BinaryWriterReader` 的控制台应用程序项目，包含 `using System.IO;`）将一些数据类型写入一个新的 `*.dat` 文件：

```csharp
Console.WriteLine("***** 使用 Binary Writer / Reader 的乐趣 *****\n");

// 为文件打开一个二进制写入器。
FileInfo f = new FileInfo("BinFile.dat");
using(BinaryWriter bw = new BinaryWriter(f.OpenWrite()))
{
    // 打印 BaseStream 的类型。
    // （本例中为 System.IO.FileStream）。
    Console.WriteLine("基础流为: {0}", bw.BaseStream);

    // 创建一些要保存到文件中的数据。
    double aDouble = 1234.67;
    int anInt = 34567;
    string aString = "A, B, C";

    // 写入数据。
    bw.Write(aDouble);
    bw.Write(anInt);
    bw.Write(aString);
}

Console.WriteLine("完成！");
Console.ReadLine();
```

请注意，从 `FileInfo.OpenWrite()` 返回的 `FileStream` 对象是如何传递给 `BinaryWriter` 类型的构造函数的。使用这种技术可以轻松地在写入数据之前分层添加流。请注意，`BinaryWriter` 的构造函数接受任何派生自 `Stream` 的类型（例如 `FileStream`、`MemoryStream` 或 `BufferedStream`）。因此，只需提供一个有效的 `MemoryStream` 对象，就可以轻松地将二进制数据写入内存。

要从 `BinFile.dat` 文件中读取数据，`BinaryReader` 类型提供了多种选项。在这里，你调用各种以读取为中心的成员来从文件流中提取每个数据块：

```csharp
...
FileInfo f = new FileInfo("BinFile.dat");
...
// 从流中读取二进制数据。
using(BinaryReader br = new BinaryReader(f.OpenRead()))
{
    Console.WriteLine(br.ReadDouble());
    Console.WriteLine(br.ReadInt32());
    Console.WriteLine(br.ReadString());
}
Console.ReadLine();
```

第 19 章 ■ 文件 I/O 与对象序列化

## 以编程方式监视文件

现在你已经对各种读取器和写入器的使用有了更好的理解，接下来将介绍 `FileSystemWatcher` 类的作用。当你希望以编程方式监视（或“监控”）系统上的文件时，此类非常有用。具体来说，你可以指示 `FileSystemWatcher` 类型监视文件，以检测 `System.IO.NotifyFilters` 枚举指定的任何操作。

```csharp
public enum NotifyFilters
{
```


`Attributes`、`CreationTime`、`DirectoryName`、`FileName`、`LastAccess`、`LastWrite`、`Security`、`Size`

要开始使用 `FileSystemWatcher` 类型，你需要设置 `Path` 属性来指定包含要监视文件的目录名称（和位置），同时设置 `Filter` 属性来定义要监视文件的扩展名。

此时，你可以选择处理 `Changed`、`Created` 和 `Deleted` 事件，这些事件都与 `FileSystemEventHandler` 委托配合使用。该委托可以调用任何符合以下模式的方法：

```
// FileSystemEventHandler 委托必须指向
// 符合以下签名的方法。
void MyNotificationHandler(object source, FileSystemEventArgs e)
```

你还可以使用 `RenamedEventHandler` 委托类型处理 `Renamed` 事件，该委托可以调用符合以下签名的方法：

```
// RenamedEventHandler 委托必须指向
// 符合以下签名的方法。
void MyRenamedHandler(object source, RenamedEventArgs e)
```

接下来，让我们看看监视文件的过程。以下控制台应用程序项目（名为 `MyDirectoryWatcher`，并包含 `System.IO` 的 `using` 指令）监视 `bin\debug\net6.0` 目录中的 `*.txt` 文件，并在文件被创建、删除、修改或重命名时打印消息：

```
Console.WriteLine("***** 神奇的文件监视器应用 *****\n");

// 设置要监视的目录路径。
FileSystemWatcher watcher = new FileSystemWatcher();
try
{
    watcher.Path = @".";
}
catch(ArgumentException ex)
{
    Console.WriteLine(ex.Message);
    return;
}

// 设置需要关注的内容。
watcher.NotifyFilter = NotifyFilters.LastAccess
    | NotifyFilters.LastWrite
    | NotifyFilters.FileName
    | NotifyFilters.DirectoryName;

// 仅监视文本文件。
watcher.Filter = "*.txt";

// 添加事件处理程序。
// 指定文件被更改、创建或删除时的操作。
watcher.Changed += (s, e) =>
    Console.WriteLine($"文件: {e.FullPath} {e.ChangeType}!");
watcher.Created += (s, e) =>
    Console.WriteLine($"文件: {e.FullPath} {e.ChangeType}!");
watcher.Deleted += (s, e) =>
    Console.WriteLine($"文件: {e.FullPath} {e.ChangeType}!");

// 指定文件被重命名时的操作。
watcher.Renamed += (s, e) =>
    Console.WriteLine($"文件: {e.OldFullPath} 重命名为 {e.FullPath}");

// 开始监视目录。
watcher.EnableRaisingEvents = true;

// 等待用户退出程序。
Console.WriteLine(@"按 'q' 键退出应用。");

// 触发一些事件。
using (var sw = File.CreateText("Test.txt"))
{
    sw.Write("这是一些文本");
}
File.Move("Test.txt","Test2.txt");
File.Delete("Test2.txt");
while(Console.Read()!='q');
```

运行此程序时，最后几行代码将创建、更改、重命名然后删除一个文本文件，并沿途触发相应事件。你也可以导航到项目目录（Visual Studio Code）或 `bin\debug\net6.0` 目录（Visual Studio），手动操作文件（扩展名为 `*.txt`）来触发更多事件。

```
***** 神奇的文件监视器应用 *****
按 'q' 键退出应用。
文件: .\Test.txt 已创建!
文件: .\Test.txt 已更改!
文件: .\Test.txt 重命名为 .\Test2.txt
文件: .\Test2.txt 已删除!
```

至此，本章对 .NET 平台中基本 I/O 操作的介绍就结束了。虽然你肯定会在许多应用程序中使用这些技术，但你可能还会发现，*对象序列化*服务可以极大地简化持久化大量数据的过程。

## 理解对象序列化

术语*序列化*描述了将对象的状态持久化（并可能传输）到流（例如文件流或内存流）中的过程。持久化的数据序列包含重建（或*反序列化*）对象公共状态以供后续使用所需的所有必要信息。



使用此技术可以轻松保存大量数据。在许多情况下，使用序列化服务保存应用程序数据比使用`System.IO`命名空间中的读取器/写入器所需的代码更少。

例如，假设您想创建一个基于 GUI 的桌面应用程序，为最终用户提供保存其偏好设置（如窗口颜色和字体大小）的方法。为此，您可能会定义一个名为`UserPrefs`的类，该类封装了大约 20 个字段数据。现在，如果您使用`System.IO.BinaryWriter`类型，则需要*手动*保存`UserPrefs`对象的每个字段。同样，如果您要将文件中的数据加载回内存，则需要使用`System.IO.BinaryReader`并（再次）*手动*读取每个值以重新配置一个新的`UserPrefs`对象。

这些操作都是可行的，但您可以通过使用可扩展标记语言（XML）或 JavaScript 对象表示法（JSON）序列化来节省时间。这两种格式都允许将对象的公共状态表示为一个跨平台和编程语言可用的文本块。这样做意味着您只需几行代码即可持久化对象的整个公共状态。

■ **注意** 本书先前版本中介绍的`BinaryFormatter`类型存在高风险安全问题，您应立即停止使用它（[`aka.ms/binaryformatter`](http://aka.ms/binaryformatter)）。更安全的替代方案包括结合 XML 或 JSON 序列化使用`BinaryReaders`/`BinaryWriters`。

.NET 对象序列化使得持久化对象变得容易；然而，其背后使用的过程相当复杂。例如，当对象被持久化到流时，所有相关的公共数据（如基类数据和包含的对象）也会自动序列化。因此，如果您尝试持久化一个派生类，继承链上的所有公共数据都会随之而来。如您所见，您可以使用对象图来表示一组相互关联的对象。

最后，请理解您可以将对象图持久化到*任何*`System.IO.Stream`派生类型中。重要的是数据序列能正确表示图中对象的状态。

## 对象图的作用

如前所述，当对象被序列化时，.NET 运行时将考虑所有相关对象，以确保公共数据被正确持久化。这组相关对象被称为*对象图*。

对象图提供了一种简单的方法来记录一组项目如何相互引用。对象图*并不*表示 OOP 的*is-a*或*has-a*关系。相反，您可以将对象图中的箭头解读为“需要”或“依赖于”。

对象图中的每个对象都被分配了一个唯一的数值。请记住，分配给对象图中成员的数值是任意的，对外部世界没有实际意义。

一旦您为所有对象分配了数值，对象图就可以记录每个对象的依赖关系集。

例如，假设您创建了一组模拟某些汽车（当然）的类。您有一个名为`Car`的基类，它*has-a* `Radio`。另一个名为`JamesBondCar`的类扩展了`Car`基类型。图 19-1 显示了一个可能模拟这些关系的对象图。

![](img/index-822_1.png)

第 19 章 ■ 文件 I/O 与对象序列化

***图 19-1.** 一个简单的对象图*

在读取对象图时，您可以在连接箭头时使用短语*依赖于*或*引用*。因此，在图 19-1 中，您可以看到`Car`引用了`Radio`类（鉴于*has-a*关系）。`JamesBondCar`引用了`Car`（鉴于*is-a*关系），同时也引用了`Radio`（它继承了此受保护的成员变量）。

当然，CLR 并不会在内存中绘制图片来表示相关对象的图。相反，




图 19-1 中记录的关系可以用一个数学公式表示，如下所示：

`[Car 3, ref 2], [Radio 2], [JamesBondCar 1, ref 3, ref 2]`

解析这个公式，你可以看到对象 3（`Car`）依赖于对象 2（`Radio`）。对象 2（`Radio`）是一个独行侠，不依赖任何对象。最后，对象 1（`JamesBondCar`）依赖于对象 3 和对象 2。无论如何，当你序列化或反序列化一个 `JamesBondCar` 实例时，对象图会确保 `Radio` 和 `Car` 类型也参与这个过程。

序列化过程的美妙之处在于，表示对象之间关系的图会在后台自动建立。然而，正如你将在本章后面看到的，你可以通过使用属性自定义序列化过程，从而更深入地参与特定对象图的构建。

## 创建示例类型和顶级语句

创建一个名为 `SimpleSerialize` 的新控制台应用程序项目。将 `Program.cs` 文件更新为以下内容：

```csharp
global using System.Text.Json;
global using System.Text.Json.Serialization;
global using System.Xml;
global using System.Xml.Serialization;
using SimpleSerialize;

Console.WriteLine("***** Fun with Object Serialization *****\n");
```

接下来，添加一个名为 `Radio.cs` 的新类，并将代码更新为以下内容：

```csharp
namespace SimpleSerialize;

public class Radio
{
    public bool HasTweeters;
    public bool HasSubWoofers;
    public List<double> StationPresets;
    public string RadioId = "XF-552RR6";

    public override string ToString()
    {
        var presets = string.Join(",", StationPresets.Select(i => i.ToString()).ToList());
        return $"HasTweeters:{HasTweeters} HasSubWoofers:{HasSubWoofers} Station Presets:{presets}";
    }
}
```

接下来，添加一个名为 `Car.cs` 的类，并将代码更新为以下内容：

```csharp
namespace SimpleSerialize;

public class Car
{
    public Radio TheRadio = new Radio();
    public bool IsHatchBack;

    public override string ToString()
        => $"IsHatchback:{IsHatchBack} Radio:{TheRadio.ToString()}";
}
```

接下来，添加另一个名为 `JamesBondCar.cs` 的类，并使用以下代码：

```csharp
namespace SimpleSerialize;

public class JamesBondCar : Car
{
    public bool CanFly;
    public bool CanSubmerge;

    public override string ToString()
        => $"CanFly:{CanFly}, CanSubmerge:{CanSubmerge} {base.ToString()}";
}
```

最后一个类 `Person.cs` 如下所示：

```csharp
namespace SimpleSerialize;

public class Person
{
    // A public field.
    public bool IsAlive = true;
    // A private field.
    private int PersonAge = 21;
    // Public property/private data.
    private string _fName = string.Empty;

    public string FirstName
    {
        get { return _fName; }
        set { _fName = value; }
    }

    public override string ToString() =>
        $"IsAlive:{IsAlive} FirstName:{FirstName} Age:{PersonAge} ";
}
```

最后，将以下代码添加到 `Program.cs` 文件的起始代码中（保留之前添加的 `using` 语句）：

```csharp
Console.WriteLine("***** Fun with Object Serialization *****\n");

var theRadio = new Radio
{
    StationPresets = new() { 89.3, 105.1, 97.1 },
    HasTweeters = true
};

// Make a JamesBondCar and set state.
JamesBondCar jbc = new()
{
    CanFly = true,
    CanSubmerge = false,
    TheRadio = new()
    {
        StationPresets = new() { 89.3, 105.1, 97.1 },
        HasTweeters = true
    }
};

List<JamesBondCar> myCars = new()
{
    new JamesBondCar { CanFly = true, CanSubmerge = true, TheRadio = theRadio },
    new JamesBondCar { CanFly = true, CanSubmerge = false, TheRadio = theRadio },
    new JamesBondCar { CanFly = false, CanSubmerge = true, TheRadio = theRadio },
    new JamesBondCar { CanFly = false, CanSubmerge = false, TheRadio = theRadio },
};

Person p = new Person
{
    FirstName = "James",
    IsAlive = true
};
```

现在，你已经准备好探索 XML 和 JSON 序列化了。

## 可扩展标记语言 (XML)

XML 的原始目标之一是以人类和机器可读的方式表示一个对象（或一组对象）。




#### 第 19 章：文件 I/O 与对象序列化

## 可读格式

XML 文档是一个包含被序列化项（或多个项）的单一文件。为了符合标准（并能够被支持 XML 的软件系统使用），文档以 XML 声明开头，定义版本和可选的编码。下一行是根元素，包含 XML 命名空间。所有数据都包含在根元素的开始和结束标签之间。

例如，`Person`类可以用 XML 表示，如下例所示。你可以看到 XML 声明和根元素（`Person`），以及属性的附加标记。属性也可以选择使用特性来表示。

```xml
<?xml version="1.0"?>
<Person>
  <IsAlive>true</IsAlive>
  <FirstName>James</FirstName>
</Person>
```

如果你有一个对象列表，例如一个`JamesBondCar`对象的列表，其结构是相同的。在下面的示例中，根元素不是`JamesBondCar`，而是`JamesBondCar`的数组。然后数组中的每个`JamesBondCar`都包含在根元素内。以下示例展示了`CanFly`和`CanSubmerge`属性的特性语法：

```xml
<?xml version="1.0"?>
<ArrayOfJamesBondCar>
  <JamesBondCar CanFly="true" CanSubmerge="true">
    <TheRadio>
      <HasTweeters>false</HasTweeters>
      <HasSubWoofers>false</HasSubWoofers>
      <RadioId>XF-552RR6</RadioId>
      <StationPresets>
        <double>89.3</double>
        <double>105.1</double>
        <double>97.1</double>
      </StationPresets>
    </TheRadio>
    <IsHatchBack>false</IsHatchBack>
  </JamesBondCar>
  <JamesBondCar CanFly="true" CanSubmerge="false">
    <TheRadio>
      <HasTweeters>false</HasTweeters>
      <HasSubWoofers>false</HasSubWoofers>
      <RadioId>XF-552RR6</RadioId>
      <StationPresets>
        <double>89.3</double>
        <double>105.1</double>
        <double>97.1</double>
      </StationPresets>
    </TheRadio>
    <IsHatchBack>false</IsHatchBack>
  </JamesBondCar>
</ArrayOfJamesBondCar>
```

## 使用 XmlSerializer 进行序列化和反序列化

`System.Xml`命名空间提供了`System.Xml.Serialization.XmlSerializer`。你可以使用此格式化程序将给定对象的公共状态持久化为纯 XML。请注意，`XmlSerializer`要求你声明将要序列化（或反序列化）的类型。

### 控制生成的 XML 数据

如果你有 XML 技术的背景，你就会知道确保 XML 文档中的数据符合一组确立数据有效性的规则通常至关重要。需要理解的是，一个有效的 XML 文档与 XML 元素的语法正确性（例如，所有开始元素必须有对应的结束元素）无关。相反，有效文档遵循约定的格式化规则（例如，字段 X 必须表示为特性而不是子元素），这些规则通常由 XML 架构或文档类型定义（DTD）文件定义。

默认情况下，`XmlSerializer`将所有公共字段/属性序列化为 XML 元素，而不是 XML 特性。如果你想控制`XmlSerializer`如何生成最终的 XML 文档，你可以使用`System.Xml.Serialization`命名空间中的任意数量的附加.NET 特性来修饰类型。表 19-12 记录了一些（但不是全部）影响 XML 数据如何编码到流的.NET 特性。

**表 19-12.** `System.Xml.Serialization`命名空间的部分特性

| .NET 特性 | 含义 |
|---|---|
| `[XmlAttribute]` | 你可以在类的公共字段或属性上使用此.NET 特性，以告知`XmlSerializer`将数据序列化为 XML 特性（而不是子元素）。 |
| `[XmlElement]` | 该字段或属性将被序列化为一个你指定的名称的 XML 元素。 |
| `[XmlEnum]` | 此特性提供枚举成员的元素名称。 |
| `[XmlRoot]` | 此特性控制根元素的构建方式（命名空间和元素名称）。 |
| `[XmlText]` | 该属性或字段将被序列化为 XML 文本（即开始和结束标签之间的内容）。 |




标签和根元素的结束标签）。

[`XmlType`]

此属性提供 XML 类型的名称和命名空间。

当然，你可以使用许多其他 .NET 属性来控制 `XmlSerializer` 如何生成最终的 XML 文档。有关完整细节，请查阅 .NET 文档中的 `System.Xml.Serialization` 命名空间。

■ **注意** `XmlSerializer` 要求对象图中所有被序列化的类型都支持默认构造函数（因此，如果你定义了自定义构造函数，请务必将其添加回来）。

**第 19 章 文件 I/O 与对象序列化**

**使用 `XmlSerializer` 序列化对象**

考虑以下添加到 `Program.cs` 文件中的局部函数：

```csharp
static void SaveAsXmlFormat<T>(T objGraph, string fileName)
{
    //必须在 XmlSerializer 的构造函数中声明类型
    XmlSerializer xmlFormat = new XmlSerializer(typeof(T));
    using (Stream fStream = new FileStream(fileName,
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        xmlFormat.Serialize(fStream, objGraph);
    }
}
```

将以下代码添加到你的顶级语句中：

```csharp
SaveAsXmlFormat(jbc, "CarData.xml");
Console.WriteLine("=> Saved car in XML format!");
SaveAsXmlFormat(p, "PersonData.xml");
Console.WriteLine("=> Saved person in XML format!");
```

如果你查看新生成的 `CarData.xml` 文件，会发现如下所示的 XML 数据：

```xml
<?xml version="1.0"?>
<JamesBondCar>
  <TheRadio>
    <HasTweeters>true</HasTweeters>
    <HasSubWoofers>false</HasSubWoofers>
    <StationPresets>
      <double>89.3</double>
      <double>105.1</double>
      <double>97.1</double>
    </StationPresets>
    <RadioId>XF-552RR6</RadioId>
  </TheRadio>
  <IsHatchBack>false</IsHatchBack>
  <CanFly>true</CanFly>
  <CanSubmerge>false</CanSubmerge>
</JamesBondCar>
```

如果你想指定一个自定义的 XML 命名空间来限定 `JamesBondCar`，并将 `canFly` 和 `canSubmerge` 值编码为 XML 属性而非元素，可以通过修改 `JamesBondCar` 的 C# 定义来实现，如下所示：

```csharp
[Serializable, XmlRoot(Namespace = "http://www.MyCompany.com")]
public class JamesBondCar : Car
{
    [XmlAttribute]
    public bool CanFly;
    [XmlAttribute]
    public bool CanSubmerge;
    ...
}
```

这将生成以下 XML 文档（注意开头的 `<JamesBondCar>` 元素）：

```xml
<?xml version="1.0"?>
<JamesBondCar CanFly="true" CanSubmerge="false">
  ...
</JamesBondCar>
```

接下来，查看以下 `PersonData.xml` 文件：

```xml
<?xml version="1.0"?>
<Person xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <IsAlive>true</IsAlive>
  <FirstName>James</FirstName>
</Person>
```

注意 `PersonAge` 属性并未被序列化到 XML 中。这证实了 XML 序列化仅序列化公共属性和字段。

**序列化对象集合**

序列化集合的工作方式相同。将以下内容添加到你的顶级语句中：

```csharp
SaveAsXmlFormat(myCars, "CarCollection.xml");
Console.WriteLine("=> Saved list of cars!");
```

生成的 XML 与本节开头展示的示例一致，其中 `ArrayOfJamesBondCar` 作为根元素。

**反序列化对象和对象集合**

XML 反序列化实际上就是序列化对象（以及对象集合）的逆过程。考虑以下用于将 XML 反序列化回对象图的局部函数。请注意，同样地，待反序列化的类型必须传递给 `XmlSerializer` 的构造函数：

```csharp
static T ReadAsXmlFormat<T>(string fileName)
{
    // 创建 XmlSerializer 的类型化实例
    XmlSerializer xmlFormat = new XmlSerializer(typeof(T));
    using (Stream fStream = new FileStream(fileName, FileMode.Open))
    {
        T obj = default;
        obj = (T)xmlFormat.Deserialize(fStream);
        return obj;
    }
}
```

将以下代码添加到顶级语句中，以将你的 XML 重新构建回对象（或对象列表）：

```csharp
JamesBondCar savedCar = ReadAsXmlFormat<JamesBondCar>("CarData.xml");
Console.WriteLine("Original Car:\t {0}", jbc.ToString());
Console.WriteLine("Read Car:\t {0}", savedCar.ToString());
```




`List<JamesBondCar> savedCars = ReadAsXmlFormat<List<JamesBondCar>>("CarCollection.xml");` XML 序列化不仅用于存储和检索数据（如这些示例所示），还用于在系统之间发送数据，尤其是使用不同技术栈开发的系统。所有现代编程语言（以及许多数据库提供商）都内置了对 XML 的支持。

## JavaScript 对象表示法 (JSON) 序列化

虽然 XML 序列化仍被广泛使用，但在很大程度上，它已让位于使用 JSON 来共享、持久化和/或加载数据的系统。与 XML 一样，JSON 是对象（或对象图）的文本表示形式，具有跨平台兼容性，并遵循开放标准。使用各种语言和工具构建的系统都内置了对 JSON 的支持。

JSON 文档中的对象使用花括号（`{}`）内的属性名称-值对来指定。例如，一个 `Person` 实例在序列化为 JSON 时生成以下文档：

```
{
  "firstName": "James",
  "isAlive": true
}
```

请注意，与上一节中同一实例的 XML 表示形式相比，JSON 存在一些关键差异。没有声明或根名称，只有序列化对象的属性。这导致文本量大大减少，使其成为一种更高效的格式。

JSON 中缺少类名（`Person`）提供了额外的灵活性。发送方（此处指我们）可能将类称为 `Person`，而接收方可能将其称为 `Human`。只要属性匹配，JSON 就能正确地应用于该对象。

对象列表使用方括号（`[]`）存储为 JavaScript 数组。以下是包含两个 `JamesBondCar` 对象的列表：

```
[
  {
    "CanFly": true,
    "CanSubmerge": true,
    "TheRadio": {
      "StationPresets": ["89.3", "105.1", "97.1"],
      "HasTweeters": true,
      "HasSubWoofers": false,
      "RadioId": "XF-552RR6"
    },
    "IsHatchBack": false
  },
  {
    "CanFly": true,
    "CanSubmerge": false,
    "TheRadio": {
      "StationPresets": ["89.3", "105.1", "97.1"],
      "HasTweeters": true,
      "HasSubWoofers": false,
      "RadioId": "XF-552RR6"
    },
    "IsHatchBack": false
  }
]
```

请注意，整个文件以方括号开头和结尾，然后数组中的每个对象以花括号开头和结尾。收音机预设也是一个列表，因此它们被序列化为一个值数组。

## 使用 System.Text.Json 进行序列化和反序列化

`System.Text.Json` 命名空间提供了 `System.Text.Json.JsonSerializer`。你可以使用此格式化程序将给定对象的*公共*状态持久化为 JSON。

### 控制生成的 JSON 数据

默认情况下，`JsonSerializer` 使用对象属性名称相同的名称（和大小写）将所有公共属性序列化为 JSON 名称-值对。你可以使用属性控制序列化过程的许多方面；表 19-13. 列出了一些较常用的属性。

**表 19-13.** `System.Text.Json.Serialization` 命名空间的部分属性

| .NET 属性 | 含义 |
|----------------|----------------|
| `[JsonIgnore]` | 该属性将被忽略。 |
| `[JsonInclude]` | 该成员将被包含。 |
| `[JsonPropertyName]` | 指定序列化/反序列化成员时要使用的属性名称。常用于解决字符大小写问题。 |
| `[JsonConstructor]` | 指示将 JSON 反序列化回对象图时应使用的构造函数。 |

### 使用 JsonSerializer 序列化对象

`JsonSerializer` 包含静态的 `Serialize` 方法，用于将 .NET 对象（包括对象图）转换为公共属性的字符串表示形式。数据以 JavaScript 对象表示法的名称-值对表示。考虑以下添加到 `Program.cs` 文件中的本地函数：

```csharp
static void SaveAsJsonFormat<T>(T objGraph, string fileName)
{
    File.WriteAllText(fileName, System.Text.Json.JsonSerializer.Serialize(objGraph));
}
```



将以下代码添加到顶层语句中：

`SaveAsJsonFormat(jbc, "CarData.json");`

`Console.WriteLine("=> Saved car in JSON format!");`

`SaveAsJsonFormat(p, "PersonData.json");`

`Console.WriteLine("=> Saved person in JSON format!");`

当你检查创建的 JSON 文件时，可能会惊讶地发现 `CarData.json` 文件是空的（除了一对大括号），而 `PersonData.json` 文件只包含 `Firstname` 值。这是因为 `JsonSerializer` 默认只写入公共*属性*，而不写入公共字段。你将在下一节中纠正这个问题。

## 包含字段

要将公共字段包含到生成的 JSON 中，你有两个选项。另一种方法是使用 `JsonSerializerOptions` 类来指示 `JsonSerializer` 包含所有字段。第二种方法是更新你的类，为每个应包含在 JSON 输出中的公共字段添加 `[JsonInclude]` 特性。请注意，第一种方法（使用 `JsonSerializationOptions`）将包含对象图中的*所有*公共字段。要使用此技术排除某些公共字段，你必须在它们上使用 `JsonExclude` 特性来排除。

将 `SaveAsJsonFormat` 方法更新为以下内容：

```csharp
static void SaveAsJsonFormat<T>(T objGraph, string fileName)
{
    var options = new JsonSerializerOptions
    {
        IncludeFields = true,
    };
    File.WriteAllText(fileName, System.Text.Json.JsonSerializer.Serialize(objGraph, options));
}
```

除了使用 `JsonSerializerOptions`，你也可以通过将示例类中的所有公共字段更新为以下内容来实现相同的结果（请注意，你可以在类中保留 XML 特性，它们不会干扰 `JsonSerializer`）：

```csharp
//Radio.cs
public class Radio
{
    [JsonInclude]
    public bool HasTweeters;
    [JsonInclude]
    public bool HasSubWoofers;
    [JsonInclude]
    public List<double> StationPresets;
    [JsonInclude]
    public string RadioId = "XF-552RR6";
    ...
}

//Car.cs
public class Car
{
    [JsonInclude]
    public Radio TheRadio = new Radio();
    [JsonInclude]
    public bool IsHatchBack;
    ...
}

//JamesBondCar.cs
public class JamesBondCar : Car
{
    [XmlAttribute]
    [JsonInclude]
    public bool CanFly;
    [XmlAttribute]
    [JsonInclude]
    public bool CanSubmerge;
    ...
}

//Person.cs
public class Person
{
    // A public field.
    [JsonInclude]
    public bool IsAlive = true;
    ...
}
```

现在，当你使用任一方法运行代码时，所有公共属性*和字段*都会被写入文件。但是，当你检查内容时，你会看到 JSON 是以*压缩*格式写入的。压缩格式是一种移除所有无关空白和换行符的格式。这是默认格式，主要是因为 JSON 广泛用于 RESTful 服务，并且可以减少通过 HTTP/HTTPS 在服务之间发送信息时的数据包大小。

> **注意**：序列化 JSON 的字段处理与反序列化 JSON 相同。如果你选择在序列化 JSON 时设置包含字段的选项，那么在反序列化 JSON 时也必须包含该选项。

## 美化打印 JSON

除了包含公共字段的选项外，`JsonSerializer` 还可以被指示写入缩进（且人类可读）的 JSON。将你的方法更新为以下内容：

```csharp
static void SaveAsJsonFormat<T>(T objGraph, string fileName)
{
    var options = new JsonSerializerOptions
    {
        IncludeFields = true,
        WriteIndented = true
    };
    File.WriteAllText(fileName, System.Text.Json.JsonSerializer.Serialize(objGraph, options));
}
```

现在检查 `CarData.json` 文件；输出更加易读。

```json
{
    "canFly": true,
    "canSubmerge": false,
    "theRadio": {
        "stationPresets": [
            "89.3",
            "105.1",
            "97.1"
        ],
        "hasTweeters": true,
        "hasSubWoofers": false,
        "radioId": "XF-552RR6"
    },
    "isHatchBack": false
}
```

## PascalCase 或 camelCase JSON

Pascal 大小写是一种格式，它使用首字母大写，并且名称的每个重要部分也都大写。另一方面，Camel 大小写将第一个字符设置为小写（就像本节标题中的单词 *camelCase*），然后名称的每个重要部分都以大写字母开头。

以上面的 JSON 列表为例。`canSubmerge` 是 camel 大小写的一个例子。前一个例子的 Pascal 大小写版本是 `CanSubmerge`。

为什么这很重要？因为它很重要，因为大多数流行语言都是区分大小写的（如 C#）。这意味着 `CanSubmerge` 和 `canSubmerge` 是两个不同的项。正如你在本书中所见，C# 中命名公共事物（类、公共属性、函数等）的普遍接受标准是使用 Pascal 大小写。然而，大多数 JavaScript 框架更喜欢使用 camel 大小写。当使用 .NET 和 C# 向/从非 C#/.NET RESTful 服务传递 JSON 数据时，这可能会出现问题。

幸运的是，`JsonSerializer` 是可定制的，可以处理大多数情况，包括大小写差异。如果未指定命名策略，`JsonSerializer` 在序列化和反序列化 JSON 时将使用 camel 大小写。要将序列化过程更改为使用 Pascal 大小写，你需要将 `PropertyNamingPolicy` 设置为 `null`，如下所示：

```csharp
static void SaveAsJsonFormat<T>(T objGraph, string fileName)
{
    JsonSerializerOptions options = new()
    {
        PropertyNamingPolicy = null,
        IncludeFields = true,
        WriteIndented = true,
    };
    File.WriteAllText(fileName, System.Text.Json.JsonSerializer.Serialize(objGraph, options));
}
```

现在，当你执行调用代码时，生成的 JSON 全部采用 Pascal 大小写。

```json
{
    "CanFly": true,
    "CanSubmerge": false,
    "TheRadio": {
        "StationPresets": [
            "89.3",
            "105.1",
            "97.1"
        ],
        "HasTweeters": true,
        "HasSubWoofers": false,
        "RadioId": "XF-552RR6"
    },
    "IsHatchBack": false
}
```

读取 JSON 时，C# 默认是区分大小写的。`PropertyNamingPolicy` 的大小写设置用于反序列化。如果未设置该属性，则使用默认值（camel 大小写）。通过将 `PropertyNamingPolicy` 设置为 Pascal 大小写，所有传入的 JSON 都预期是 Pascal 大小写。如果大小写不匹配，反序列化过程（稍后介绍）将失败。

反序列化 JSON 时还有第三个选项，即大小写不敏感。通过将 `PropertyNameCaseInsensitive` 选项设置为 `true`，C# 将能够反序列化 `canSubmerge` 以及 `CanSubmerge`。

以下是设置该选项的代码：

```csharp
JsonSerializerOptions options = new()
{
    PropertyNameCaseInsensitive = true,
    IncludeFields = true
};
```

## 使用 JsonSerializer 忽略循环引用（新特性 10）

从 .NET 6/C# 10 开始引入，`System.Text.Json.JsonSerializer` 支持在序列化对象图时忽略循环引用。这是通过在 `JsonSerializerOptions` 中将 `ReferenceHandler` 设置为 `ReferenceHandler.IgnoreCycles` 来实现的。以下是设置序列化器忽略循环引用的代码：

```csharp
JsonSerializerOptions options = new()
{
    ReferenceHandler = ReferenceHandler.IgnoreCycles
};
```

表 19-14 列出了 `ReferenceHandler` 枚举中的可用值。

**表 19-14.** `ReferenceHandler` 枚举值

| 枚举值 | 含义 |
| :--- | :--- |
| `IgnoreCycles` | 循环引用不会被序列化，引用循环被替换为 `null`。 |
| `Preserve` | 在将 JSON 对象和数组反序列化为引用类型时，元数据属性将被处理；在序列化引用类型时，元数据属性将被写入。这对于从包含循环或重复引用的对象创建可往返的 JSON 是必要的。 |

## 使用 JsonSerializer 处理数字

数字的默认处理方式是 `Strict`，这意味着数字将作为数字（不带引号）进行序列化，并作为数字（不带引号）进行反序列化。`JsonSerializerOptions` 有一个 `NumberHandling` 属性。



# JsonNumberHandling 枚举值

`JsonNumberHandling` 是一个控制数字读写方式的属性。表 19-15 列出了 `JsonNumberHandling` 枚举中的可用值。

**表 19-15.** `JsonNumberHandling` 枚举值

| 枚举值 | 含义 |
|---|---|
| `Strict` (0) | 数字从数字类型读取，并以数字类型写入。不允许也不生成引号。 |
| `AllowReadingFromString` (1) | 数字可以从数字或字符串标记中读取。 |
| `WriteAsString` (2) | 数字以 JSON 字符串形式（带引号）写入。 |
| `AllowNamedFloatingPointLiterals` (4) | 可以读取 `Nan`、`Infinity` 和 `-Infinity` 字符串标记，并且 `Single` 和 `Double` 值将以其对应的 JSON 字符串表示形式写入。 |

该枚举具有 `flags` 属性，允许对其值进行按位组合。例如，如果您希望从字符串（和数字）中读取，并将数字以字符串形式写入，可以使用以下选项设置：

```
JsonSerializerOptions options = new()
{
    ...
    NumberHandling = JsonNumberHandling.AllowReadingFromString & JsonNumberHandling.WriteAsString
};
```

进行此更改后，为 `Car` 类生成的 JSON 如下所示：

```json
{
    "canFly": true,
    "canSubmerge": false,
    "theRadio": {
        "hasTweeters": true,
        "hasSubWoofers": false,
        "stationPresets": [
            "89.3",
            "105.1",
            "97.1"
        ],
        "radioId": "XF-552RR6"
    },
    "isHatchBack": false
}
```

# JSON 属性排序（C# 10 新特性）

随着 .NET 6/C# 10 的发布，`JsonPropertyOrder` 属性可以控制序列化期间的属性排序。数字越小（包括负值），属性在生成的 JSON 中出现的位置越靠前。未指定顺序的属性将获得默认顺序零。将 `Person` 类更新为以下内容：

```csharp
namespace SimpleSerialize;

public class Person
{
    [JsonPropertyOrder(1)]
    public bool IsAlive = true;

    private int PersonAge = 21;
    private string _fName = string.Empty;

    [JsonPropertyOrder(-1)]
    public string FirstName
    {
        get { return _fName; }
        set { _fName = value; }
    }

    public override string ToString() => $"IsAlive:{IsAlive} FirstName:{FirstName} Age:{PersonAge} ";
}
```

经过此更改，属性将按 `FirstName` (-1) 然后 `IsAlive` (1) 的顺序进行序列化。`PersonAge` 不会被序列化，因为它是私有的。如果将其设为公有，它将获得默认顺序零，并位于其他两个属性之间。

# 对 `IAsyncEnumerable` 的支持（C# 10 新特性）

随着 .NET 6/C# 10 的发布，`System.Text.Json.JsonSerializer` 现在支持对异步流进行序列化和反序列化。

## 流式序列化

为了演示流式序列化，首先添加一个返回 `IAsyncEnumerable<int>` 的新方法：

```csharp
static async IAsyncEnumerable<int> PrintNumbers(int n)
{
    for (int i = 0; i < n; i++)
    {
        yield return i;
    }
}
```

接下来，从 `Console` 创建一个 `Stream`，并序列化从 `PrintNumbers()` 函数返回的 `IAsyncEnumerable<int>`。

```csharp
async static void SerializeAsync()
{
    Console.WriteLine("Async Serialization");
    using Stream stream = Console.OpenStandardOutput();
    var data = new { Data = PrintNumbers(3) };
    await JsonSerializer.SerializeAsync(stream, data);
    Console.WriteLine();
}
```

## 流式反序列化

有一个新的 API 支持流式反序列化：`DeserializeAsyncEnumerable<T>()`。为了演示其用法，添加一个新方法，该方法将创建一个新的 `MemoryStream`，然后从该流中进行反序列化：

```csharp
async static void DeserializeAsync()
{
    Console.WriteLine("Async Deserialization");
    var stream = new MemoryStream(System.Text.Encoding.UTF8.GetBytes("[0,1,2,3,4]"));
    await foreach (int item in JsonSerializer.DeserializeAsyncEnumerable<int>(stream))
    {
        Console.Write(item);
    }
    Console.WriteLine();
}
```

# 使用 `JsonSerializerOptions` 的潜在性能问题

使用 `JsonSerializerOption` 时，最好创建一个单一实例并在整个应用程序中重复使用它。考虑到这一点，请将您的顶级语句和 JSON 方法更新为以下内容：

```csharp
JsonSerializerOptions options = new()
{
    PropertyNameCaseInsensitive = true,
```



```csharp
//PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
PropertyNamingPolicy = null, //Pascal 命名法
IncludeFields = true,
WriteIndented = true,
NumberHandling = JsonNumberHandling.AllowReadingFromString | JsonNumberHandling.WriteAsString
};

SaveAsJsonFormat(options, jbc, "CarData.json");
Console.WriteLine("=> 已将汽车数据保存为 JSON 格式！");
SaveAsJsonFormat(options, p, "PersonData.json");
Console.WriteLine("=> 已将人员数据保存为 JSON 格式！");

static void SaveAsJsonFormat<T>(JsonSerializerOptions options, T objGraph, string fileName)
    => File.WriteAllText(fileName, System.Text.Json.JsonSerializer.Serialize(objGraph, options));
```

## `JsonSerializer` 的 Web 默认值

在构建 Web 应用程序时，可以使用专用构造函数设置以下属性：
- `PropertyNameCaseInsensitive = true`
- `PropertyNamingPolicy = JsonNamingPolicy.CamelCase`
- `NumberHandling = JsonNumberHandling.AllowReadingFromString`

你仍然可以通过对象初始化设置其他属性或覆盖默认值，如下所示：
```csharp
JsonSerializerOptions options = new(JsonSerializerDefaults.Web)
{
    WriteIndented = true,
    ReferenceHandler = ReferenceHandler.IgnoreCycles
};
```

## `JsonSerializer` 的常规默认值

如果你希望从更通用的设置开始，将 `JsonSerializerDefaults.General` 传入构造函数将设置以下属性：
- `PropertyNameCaseInsensitive = false`
- `PropertyNamingPolicy = null` //Pascal 命名法
- `NumberHandling = JsonNumberHandling.Strict`

与 Web 版本类似，你仍然可以通过对象初始化设置其他属性或覆盖默认值，如下所示：
```csharp
JsonSerializerOptions options = new(JsonSerializerDefaults.General)
{
    WriteIndented = true,
    ReferenceHandler = ReferenceHandler.IgnoreCycles,
    PropertyNameCaseInsensitive = true
};
```

## 序列化对象集合

将对象集合序列化为 JSON 的方式与单个对象相同。在顶级语句中添加以下代码行：
```csharp
SaveAsJsonFormat(options, myCars, "CarCollection.json");
```

## 反序列化对象和对象集合

JSON 反序列化是序列化的逆过程。以下函数将使用该方法的泛型版本将 JSON 反序列化为指定类型：
```csharp
static T ReadAsJsonFormat<T>(JsonSerializerOptions options, string fileName) =>
    System.Text.Json.JsonSerializer.Deserialize<T>(File.ReadAllText(fileName), options);
```

在顶级语句中添加以下代码，将 XML 重新还原为对象（或对象列表）：
```csharp
JamesBondCar savedJsonCar = ReadAsJsonFormat<JamesBondCar>(options, "CarData.json");
Console.WriteLine("读取汽车数据：{0}", savedJsonCar.ToString());

List<JamesBondCar> savedJsonCars = ReadAsJsonFormat<List<JamesBondCar>>(options, "CarCollection.json");
Console.WriteLine("读取汽车数据：{0}", savedJsonCar.ToString());
```

请注意，反序列化过程中创建的类型可以是单个对象，也可以是泛型集合。

## `JsonConverters`

通过添加自定义转换器，你可以进一步控制序列化/反序列化过程。自定义转换器继承自 `JsonConverter<T>`（其中 `T` 是转换器操作的类型），并重写基类的 `Read()` 和 `Write()` 方法。以下是需要重写的抽象基方法：
```csharp
public abstract T? Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options);
public abstract void Write(Utf8JsonWriter writer, T value, JsonSerializerOptions options);
```

一种常见场景是将对象中的 null 值转换为 JSON 中的空字符串，再转换回对象中的 null。为演示这一点，添加一个名为 `JsonStringNullToEmptyConverter.cs` 的新文件，将类设为 public，继承自 `JsonConverter<string>`，并实现抽象成员。以下是初始代码：
```csharp
namespace SimpleSerialize
{
    public class JsonStringNullToEmptyConverter : JsonConverter<string>
    {
        public override string Read(ref Utf8JsonReader reader, Type typeToConvert,
```



`JsonSerializerOptions options)`

`{`

`}`

`public override void Write(Utf8JsonWriter writer, string value, JsonSerializerOptions options)`

`{`

`}`

`}`

`}`

在`Read`方法中，使用`Utf8JsonReader`实例读取节点的字符串值，如果该值为`null`或空字符串，则返回`null`。否则，返回读取的值：

```
public override string Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
{
    var value = reader.GetString();
    if (string.IsNullOrEmpty(value))
    {
        return null;
    }
    return value;
}
```

在`Write`方法中，如果值为`null`，则使用`Utf8JsonWriter`写入空字符串：

```
public override void Write(Utf8JsonWriter writer, string value, JsonSerializerOptions options)
{
    value ??= string.Empty;
    writer.WriteStringValue(value);
}
```

自定义转换器的最后一步是强制序列化器处理`null`值。默认情况下，为了提高性能，`null`值不会经过转换过程。然而，在此场景中，我们希望处理`null`值，因此重写基属性`HandleNull`并将其设置为`true`，而不是默认的`false`值。

```
public override bool HandleNull => true;
```

## 第 19 章 ■ 文件 I/O 与对象序列化

最后一步是将自定义转换器添加到序列化选项中。创建一个名为`HandleNullStrings()`的新方法，并添加以下代码：

```
static void HandleNullStrings()
{
    Console.WriteLine("Handling Null Strings");
    var options = new JsonSerializerOptions
    {
        PropertyNameCaseInsensitive = true,
        PropertyNamingPolicy = null,
        IncludeFields = true,
        WriteIndented = true,
        Converters = { new JsonStringNullToEmptyConverter() },
    };

    //创建一个包含空字符串的新对象
    var radio = new Radio
    {
        HasSubWoofers = true,
        HasTweeters = true,
        RadioId = null
    };

    //将对象序列化为 JSON
    var json = JsonSerializer.Serialize(radio, options);
    Console.WriteLine(json);
}
```

当从顶级语句调用此方法时，您可以看到 JSON 中的`RadioId`属性确实是一个空字符串，而不是`null`。`StationPresets`值在 JSON 中仍然为`null`，因为自定义转换器仅作用于字符串类型，而不作用于`List<string>`类型。

```
{
    "StationPresets": null,
    "HasTweeters": true,
    "HasSubWoofers": true,
    "RadioId": null
}
```

#### 总结

本章首先探讨了`Directory(Info)`和`File(Info)`类型的使用。如您所学，这些类允许您操作硬盘上的物理文件或目录。接着，您研究了从抽象`Stream`类派生的几个类。鉴于`Stream`派生类型操作的是原始字节流，`System.IO`命名空间提供了许多读写器类型（例如`StreamWriter`、`StringWriter`和`BinaryWriter`）来简化该过程。在此过程中，您还了解了`DriveType`提供的功能，学习了如何使用`FileSystemWatcher`类型监视文件，并了解了如何以异步方式与流进行交互。

本章还向您介绍了对象序列化服务的主题。如您所见，.NET 平台使用对象图来考虑您想要持久化到流中的全部相关对象集。然后，您学习了 XML 和 JSON 的序列化与反序列化。

## 第 20 章

## 使用 ADO.NET 进行数据访问

.NET 平台定义了多个允许您与关系数据库系统交互的命名空间。统称而言，这些命名空间被称为 ADO.NET。在本章中，您将了解 ADO.NET 的整体角色以及核心类型和命名空间，然后进入 ADO.NET 数据提供程序的主题。.NET 平台支持众多数据提供程序（既有作为.NET Framework 一部分提供的，也有来自第三方来源的），每个提供程序都针对与特定数据库管理系统（例如 Microsoft SQL Server、Oracle 和 MySQL）的通信进行了优化。

在理解了各种数据提供程序提供的通用功能之后，您将……



# 理解 ADO.NET 数据提供程序

查看数据提供程序工厂模式。如您所见，通过使用 `System.Data` 命名空间（包括 `System.Data.Common` 以及特定于数据库提供程序的命名空间，如 `Microsoft.Data.SqlClient`、`System.Data.Odbc` 和仅适用于 Windows 的数据库提供程序命名空间 `System.Data.Oledb`）中的类型，您可以构建一个单一的代码库，该代码库能够动态选择底层数据提供程序，而无需重新编译或重新部署应用程序的代码库。

接下来，您将学习如何直接使用 SQL Server 数据库提供程序，创建并打开连接以检索数据，然后继续学习插入、更新和删除数据，接着探讨数据库事务的主题。最后，您将使用 `ADO.NET` 执行 SQL Server 的批量复制功能，将记录列表加载到数据库中。

> **注意** 本章重点介绍原始的 `ADO.NET`。从第 [21](https://doi.org/10.1007/978-1-4842-7869-7_21) 章开始，我将介绍 Entity Framework (EF) Core，这是 Microsoft 的对象关系映射 (ORM) 框架。由于 `EF Core` 在底层使用 `ADO.NET` 进行数据访问，因此在排查数据访问问题时，扎实理解 `ADO.NET` 的工作原理至关重要。此外，还存在一些 `EF Core` 无法解决的场景（例如执行 SQL 批量复制），您需要了解 `ADO.NET` 来解决这些问题。

## ADO.NET 与 ADO

如果您有使用 Microsoft 之前基于 COM 的数据访问模型（Active Data Objects [ADO]）的背景，并且刚开始使用 .NET 平台，您需要理解 `ADO.NET` 与 `ADO` 除了字母 *A*、*D* 和 *O* 之外几乎没有什么关系。虽然这两个系统之间确实存在一些关系（例如，两者都有连接对象和命令对象的概念），但一些熟悉的 `ADO` 类型（例如 `Recordset`）已不复存在。此外，您会发现许多在经典 `ADO` 中没有直接对应项的新类型（例如数据适配器）。

© Andrew Troelsen, Phil Japikse 2022

A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_20`](https://doi.org/10.1007/978-1-4842-7869-7_20#DOI)

## 第 20 章 ■ 使用 ADO.NET 进行数据访问

### 理解 ADO.NET 数据提供程序

`ADO.NET` 并不提供一组与多个数据库管理系统 (DBMS) 通信的单一对象。相反，`ADO.NET` 支持多个*数据提供程序*，每个提供程序都针对与特定 DBMS 交互进行了优化。这种方法的首要好处是，您可以针对特定的数据提供程序进行编程，以访问特定 DBMS 的任何独特功能。第二个好处是，特定的数据提供程序可以直接连接到目标 DBMS 的底层引擎，而无需在层之间设置中间映射层。

简而言之，数据提供程序是在给定命名空间中定义的一组类型，这些类型知道如何与特定类型的数据源进行通信。无论您使用哪个数据提供程序，每个提供程序都定义了一组提供核心功能的类类型。表 20-1 记录了一些核心基类及其实现的关键接口。

**表 20-1.** ADO.NET 数据提供程序的核心对象

| 基类 | 相关接口 | 生命周期中的含义 |
| :--- | :--- | :--- |
| `DbConnection` | `IDbConnection` | 提供连接和断开数据存储的能力。连接对象还提供对相关事务对象的访问。 |
| `DbCommand` | `IDbCommand` | 表示 SQL 查询或存储过程。命令对象还提供对提供程序的数据读取器对象的访问。 |
| `DbDataReader` | `IDataReader`, `IDataRecord` | 使用服务器端游标提供对数据的只进、只读访问。 |
| `DbDataAdapter` | `IDataAdapter`, `IDbDataAdapter` | 在调用者和数据存储之间传输 `DataSet`。数据适配器包含一个连接和一组四个内部命令对象，用于从数据存储中选择、插入、更新和删除信息。 |
| `DbParameter` | `IDataParameter`, `IDbDataParameter` | 表示参数化查询中的命名参数。 |



# DbTransaction

`IDbTransaction`

封装了一个数据库事务。

尽管这些核心类在不同数据提供程序中的具体名称有所不同（例如 `SqlConnection` 与 `OdbcConnection`），但每个类都派生自实现相同接口（例如 `IDbConnection`）的同一个基类（对于连接对象而言是 `DbConnection`）。因此，你可以合理地推断，一旦学会如何使用某个数据提供程序，其他提供程序的使用也会相当直接。

**注意** 在 ADO.NET 中引用连接对象时，实际上引用的是某个特定的 `DbConnection` 派生类型；并不存在一个字面名称为 `Connection` 的类。命令对象、数据适配器对象等也是如此。按照命名惯例，特定数据提供程序中的对象会以相关 DBMS 的名称作为前缀（例如 `SqlConnection`、`SqlCommand` 和 `SqlDataReader`）。

![](img/index-844_1.png)

第 20 章 ■ 使用 ADO.NET 进行数据访问

图 20-1 展示了 ADO.NET 数据提供程序的整体架构。客户端程序集可以是任何类型的 .NET 应用程序：控制台程序、Windows Forms、Windows Presentation Foundation、ASP.NET Core、.NET 代码库等。

***图 20-1.** ADO.NET 数据提供程序提供对特定 DBMS 的访问*

除了图 20-1 中所示的对象外，数据提供程序还会提供其他类型；然而，这些核心对象定义了所有数据提供程序的通用基线。

## ADO.NET 数据提供程序

与 .NET 中的所有组件一样，数据提供程序以 NuGet 包的形式提供。微软支持多个数据提供程序，此外还有大量第三方提供程序可用。表 20-2 列出了微软支持的部分数据提供程序。

***表 20-2.** 微软支持的部分数据提供程序*

| **数据提供程序** | **命名空间/NuGet 包名称** |
| --- | --- |
| Microsoft SQL Server | `Microsoft.Data.SqlClient` |
| ODBC | `System.Data.Odbc` |
| OLE DB（仅限 Windows） | `System.Data.OleDb` |

Microsoft SQL Server 数据提供程序提供对 Microsoft SQL Server 数据存储的直接访问——并且*仅*针对 SQL Server 数据存储（包括 SQL Azure）。`Microsoft.Data.SqlClient` 命名空间包含 SQL Server 提供程序所使用的类型。

**注意** 虽然 `System.Data.SqlClient` 仍受支持，但所有与 SQL Server（及 SQL Azure）交互的开发工作都集中在新的 `Microsoft.Data.SqlClient` 提供程序库上。

ODBC 提供程序（`System.Data.Odbc`）提供对 ODBC 连接的访问。`System.Data.Odbc` 命名空间中定义的 ODBC 类型通常仅在需要与没有自定义 .NET 数据提供程序的特定 DBMS 通信时才有用。这是因为 ODBC 是一种广泛使用的模型，可提供对多种数据存储的访问。

OLE DB 数据提供程序由 `System.Data.OleDb` 命名空间中定义的类型组成，允许你访问支持经典基于 COM 的 OLE DB 协议的任何数据存储中的数据。由于依赖于 COM，该提供程序仅能在 Windows 操作系统上运行，并且在 .NET 的跨平台世界中应被视为已弃用。

## System.Data 命名空间的类型

在所有 ADO.NET 命名空间中，`System.Data` 是最低公共分母。该命名空间包含所有 ADO.NET 数据提供程序共享的类型，无论底层数据存储是什么。除了大量以数据库为中心的异常（例如 `NoNullAllowedException`、`RowNotInTableException` 和 `MissingPrimaryKeyException`）之外，`System.Data` 还包含表示各种数据库原语（例如表、行、列和约束）的类型，以及由数据提供程序对象实现的通用接口。表 20-3 列出了一些你应该了解的核心类型。

***表 20-3.** System.Data 命名空间的核心成员*

| **类型** | **用途说明** |
| --- | --- |
| `Constraint` | 表示给定 `DataColumn` 对象的约束 |



# `DataColumn`

表示 `DataTable` 对象中的单个列

# `DataRelation`

表示两个 `DataTable` 对象之间的父子关系

# `DataRow`

表示 `DataTable` 对象中的单行数据

# `DataSet`

表示由任意数量的相关 `DataTable` 对象组成的数据的内存缓存

# `DataTable`

表示内存中数据的表格化数据块

# `DataTableReader`

允许将 `DataTable` 视为流水游标（仅向前、只读的数据访问方式）

# `DataView`

表示用于排序、筛选、搜索、编辑和导航的 `DataTable` 自定义视图

# `IDataAdapter`

定义数据适配器对象的核心行为

# `IDataParameter`

定义参数对象的核心行为

# `IDataReader`

定义数据读取器对象的核心行为

# `IDbCommand`

定义命令对象的核心行为

# `IDbDataAdapter`

扩展 `IDataAdapter` 以提供数据适配器对象的附加功能

# `IDbTransaction`

定义事务对象的核心行为

## 第 20 章 ■ 使用 ADO.NET 进行数据访问

你的下一个任务是从高层次审视 `System.Data` 的核心接口；这有助于你理解任何数据提供程序所提供的通用功能。在本章中你还会学习到具体细节；不过，目前最好先关注每个接口类型的整体行为。

### `IDbConnection` 接口的作用

`IDbConnection` 类型由数据提供程序的*连接对象*实现。该接口定义了一组成员，用于配置与特定数据存储的连接。它还允许你获取数据提供程序的事务对象。以下是 `IDbConnection` 的正式定义：

```csharp
public interface IDbConnection : IDisposable
{
    string ConnectionString { get; set; }
    int ConnectionTimeout { get; }
    string Database { get; }
    ConnectionState State { get; }
    IDbTransaction BeginTransaction();
    IDbTransaction BeginTransaction(IsolationLevel il);
    void ChangeDatabase(string databaseName);
    void Close();
    IDbCommand CreateCommand();
    void Open();
    void Dispose();
}
```

### `IDbTransaction` 接口的作用

`IDbConnection` 定义的重载 `BeginTransaction()` 方法提供了对提供程序*事务对象*的访问。你可以使用 `IDbTransaction` 定义的成员以编程方式与事务会话及底层数据存储进行交互。

```csharp
public interface IDbTransaction : IDisposable
{
    IDbConnection Connection { get; }
    IsolationLevel IsolationLevel { get; }
    void Commit();
    void Rollback();
    void Dispose();
}
```

### `IDbCommand` 接口的作用

接下来是 `IDbCommand` 接口，它将由数据提供程序的*命令对象*实现。与其他数据访问对象模型一样，命令对象允许以编程方式操作 SQL 语句、存储过程和参数化查询。命令对象还通过重载的 `ExecuteReader()` 方法提供对数据提供程序的数据读取器类型的访问。

```csharp
public interface IDbCommand : IDisposable
{
    string CommandText { get; set; }
    int CommandTimeout { get; set; }
    CommandType CommandType { get; set; }
    IDbConnection Connection { get; set; }
    IDbTransaction Transaction { get; set; }
    IDataParameterCollection Parameters { get; }
    UpdateRowSource UpdatedRowSource { get; set; }
    void Prepare();
    void Cancel();
    IDbDataParameter CreateParameter();
    int ExecuteNonQuery();
    IDataReader ExecuteReader();
    IDataReader ExecuteReader(CommandBehavior behavior);
    object ExecuteScalar();
    void Dispose();
}
```

### `IDbDataParameter` 和 `IDataParameter` 接口的作用

请注意，`IDbCommand` 的 `Parameters` 属性返回一个实现 `IDataParameterCollection` 的强类型集合。该接口提供对一组符合 `IDbDataParameter` 规范的类类型（例如参数对象）的访问。

```csharp
public interface IDbDataParameter : IDataParameter
{
    // 加上 IDataParameter 接口中的成员
    byte Precision { get; set; }
    byte Scale { get; set; }
    int Size { get; set; }
}
```

`IDbDataParameter` 扩展了 `IDataParameter` 接口，以获得以下附加行为：



`public interface IDataParameter`

```
{
DbType DbType { get; set; }
ParameterDirection Direction { get; set; }
bool IsNullable { get; }
string ParameterName { get; set; }
string SourceColumn { get; set; }
DataRowVersion SourceVersion { get; set; }
object Value { get; set; }
}
```

正如你所见，`IDbDataParameter` 和 `IDataParameter` 接口的功能允许你通过特定的 ADO.NET 参数对象（而非硬编码的字符串字面量）来表示 SQL 命令（包括存储过程）中的参数。

## `IDbDataAdapter` 和 `IDataAdapter` 接口的作用

你使用*数据适配器*来将 `DataSet` 推入或拉出给定的数据存储。`IDbDataAdapter` 接口定义了以下一组属性，你可以用它们来维护相关的 select、insert、update 和 delete 操作的 SQL 语句：

```
public interface IDbDataAdapter : IDataAdapter
{
//Plus members of IDataAdapter
IDbCommand SelectCommand { get; set; }
IDbCommand InsertCommand { get; set; }
IDbCommand UpdateCommand { get; set; }
IDbCommand DeleteCommand { get; set; }
}
```

除了这四个属性之外，ADO.NET 数据适配器还继承了基接口 `IDataAdapter` 中定义的行为。该接口定义了数据适配器类型的关键功能：即使用 `Fill()` 和 `Update()` 方法在调用方与底层数据存储之间传输 `DataSet` 的能力。`IDataAdapter` 接口还允许你通过 `TableMappings` 属性将数据库列名映射为更友好的显示名称。

```
public interface IDataAdapter
{
MissingMappingAction MissingMappingAction { get; set; }
MissingSchemaAction MissingSchemaAction { get; set; }
ITableMappingCollection TableMappings { get; }
DataTable[] FillSchema(DataSet dataSet, SchemaType schemaType);
int Fill(DataSet dataSet);
IDataParameter[] GetFillParameters();
int Update(DataSet dataSet);
}
```

## `IDataReader` 和 `IDataRecord` 接口的作用

下一个需要了解的关键接口是 `IDataReader`，它代表了给定数据读取器对象所支持的常见行为。当你从 ADO.NET 数据提供程序中获取与 `IDataReader` 兼容的类型时，你可以以只进、只读的方式遍历结果集。

```
public interface IDataReader : IDisposable, IDataRecord
{
//Plus members from IDataRecord
int Depth { get; }
bool IsClosed { get; }
int RecordsAffected { get; }
void Close();
DataTable GetSchemaTable();
bool NextResult();
bool Read();
Dispose();
}
```

最后，`IDataReader` 扩展了 `IDataRecord`，后者定义了许多成员，允许你从流中提取强类型值，而无需对从数据读取器的重载索引器方法中检索到的通用 `System.Object` 进行强制转换。以下是 `IDataRecord` 接口的定义：

```
public interface IDataRecord
{
int FieldCount { get; }
object this[ int i ] { get; }
object this[ string name ] { get; }
bool GetBoolean(int i);
byte GetByte(int i);
long GetBytes(int i, long fieldOffset, byte[] buffer,
int bufferoffset, int length);
char GetChar(int i);
long GetChars(int i, long fieldoffset, char[] buffer,
int bufferoffset, int length);
IDataReader GetData(int i);
string GetDataTypeName(int i);
DateTime GetDateTime(int i);
Decimal GetDecimal(int i);
double GetDouble(int i);
Type GetFieldType(int i);
float GetFloat(int i);
Guid GetGuid(int i);
short GetInt16(int i);
int GetInt32(int i);
long GetInt64(int i);
string GetName(int i);
int GetOrdinal(string name);
string GetString(int i);
object GetValue(int i);
int GetValues(object[] values);
bool IsDBNull(int i);
}
```

> **注意：** 你可以使用 `IDataReader.IsDBNull()` 方法，在尝试从数据读取器获取值之前，以编程方式发现指定字段是否设置为 null（以避免触发运行时异常）。另外请记住，C# 支持可为空的数据类型（参见第 [4](https://doi.org/10.1007/978-1-4842-7869-7_4) 章），这对于处理数据库表中可能为 null 的数据列非常理想。



# 使用接口抽象化数据提供程序

至此，您应该对在所有 .NET 数据提供程序中发现的通用功能有了更好的了解。回想一下，尽管实现类型的确切名称在不同数据提供程序中会有所不同，但您可以用类似的方式对这些类型进行编程——这就是基于接口的多态性的美妙之处。例如，如果您定义一个接受 `IDbConnection` 参数的方法，您可以传入任何 ADO.NET 连接对象，如下所示：

```
public static void OpenConnection(IDbConnection cn)
{
    // 为调用者打开传入的连接。
    connection.Open();
}
```

**注意：** 接口并非严格必需；您也可以使用抽象基类（例如 `DbConnection`）作为参数或返回值来实现相同级别的抽象。然而，使用接口而不是基类是普遍接受的最佳实践。

成员返回值也是如此。创建一个名为 `MyConnectionFactory` 的新 .NET 控制台应用程序。将以下 NuGet 包添加到项目中（请注意，`OleDb` 包仅在 Windows 上有效）：

- `Microsoft.Data.SqlClient`
- `System.Data.Common`
- `System.Data.Odbc`
- `System.Data.OleDb`

接下来，添加一个名为 `DataProviderEnum.cs` 的新文件，并将代码更新为以下内容：

```
namespace MyConnectionFactory;

// OleDb 仅适用于 Windows，在 .NET Core/.NET 5+ 中不受支持
enum DataProviderEnum
{
    SqlServer,
#if PC
    OleDb,
#endif
    Odbc,
    None
}
```

如果您在开发机器上使用 Windows 操作系统，请更新项目文件以定义条件编译符号 `PC`：

```
<PropertyGroup>
    <DefineConstants>PC</DefineConstants>
</PropertyGroup>
```

如果您使用的是 Visual Studio，请右键单击项目，选择“属性”，然后转到“生成”选项卡以输入“条件编译符号”的值。

以下代码示例允许您根据自定义枚举的值获取特定的连接对象。出于诊断目的，您只需使用反射服务打印底层连接对象。

```
using System.Data;
using System.Data.Odbc;
#if PC
using System.Data.OleDb;
#endif
using Microsoft.Data.SqlClient;
using MyConnectionFactory;

Console.WriteLine("**** 非常简单的连接工厂 *****\n");

Setup(DataProviderEnum.SqlServer);
#if PC
Setup(DataProviderEnum.OleDb); // 在 macOS 上不受支持
#endif
Setup(DataProviderEnum.Odbc);
Setup(DataProviderEnum.None);

Console.ReadLine();

void Setup(DataProviderEnum provider)
{
    // 获取特定的连接。
    IDbConnection myConnection = GetConnection(provider);
    Console.WriteLine($"您的连接是 {myConnection?.GetType().Name ?? "无法识别的类型"}");
    // 打开、使用并关闭连接...
}

// 此方法根据 DataProvider 枚举的值
// 返回特定的连接对象。
IDbConnection GetConnection(DataProviderEnum dataProvider)
    => dataProvider switch
    {
        DataProviderEnum.SqlServer => new SqlConnection(),
#if PC
        // 在 macOS 上不受支持
        DataProviderEnum.OleDb => new OleDbConnection(),
#endif
        DataProviderEnum.Odbc => new OdbcConnection(),
        _ => null,
    };
```

使用 `System.Data` 的通用接口（或者，就此而言，`System.Data.Common` 的抽象基类）的好处在于，您有更大的机会构建一个能够随时间演变的灵活代码库。例如，今天您可能正在构建一个针对 Microsoft SQL Server 的应用程序；但是，您的公司有可能切换到不同的数据库。如果您构建的解决方案硬编码了 `System.Data.SqlClient` 中特定于 Microsoft SQL Server 的类型，那么您将需要为新数据库提供程序编辑、重新编译和重新部署代码。

至此，您已经编写了一些（相当简单的）ADO.NET 代码，这些代码允许您创建不同类型的特定于提供程序的连接对象。然而，获取连接对象只是使用 ADO.NET 的一个方面。要构建一个有价值的数据提供程序工厂库，您还需要考虑命令对象、数据读取器、事务对象和其他以数据为中心的类型。构建这样的代码库不一定困难，但需要大量的代码和时间。

自 .NET 2.0 发布以来，雷德蒙德的好心人已经将此功能直接构建到 .NET 基类库中。此功能已针对 .NET Core 和 .NET 5+ 进行了重大更新。您稍后将研究这个正式的 API；但是，首先您需要创建一个自定义数据库，以便在本章（以及后续许多章节）中使用。

# 设置 SQL Server 和 Azure Data Studio

在您学习本章的过程中，您将针对一个名为 `AutoLot` 的简单 SQL Server 测试数据库执行查询。为了与本书中使用的汽车主题保持一致，该数据库将包含五个相互关联的表（`Inventory`、`Makes`、`Orders`、`Customers` 和 `CreditRisks`），这些表包含代表一家虚构汽车销售公司信息的各种数据。在深入了解数据库细节之前，您必须设置 SQL Server 和 SQL Server IDE。

**注意：** 如果您使用的是基于 Windows 的开发机器并已安装 Visual Studio 2022，那么您也安装了一个特殊的 SQL Server Express 实例（称为 `LocalDb`），该实例可用于本书中的所有示例。如果您愿意使用该版本，请跳至“安装 SQL Server IDE”部分。

## 安装 SQL Server

对于本章以及本书剩余的大部分章节，您需要能够访问 SQL Server 实例。如果您使用的是非基于 Windows 的开发机器，并且没有可用的外部 SQL Server 实例，或者选择不使用外部 SQL Server 实例，您可以在基于 Mac 或 Linux 的工作站上的 Docker 容器中运行 SQL Server。Docker 也适用于 Windows 机器，因此无论您选择何种操作系统，都欢迎使用 Docker 运行本书中的示例。

**注意：** 容器化是一个庞大的主题，本书没有足够的篇幅深入探讨容器或 Docker 的细节。本书将只涵盖足以让您完成示例的内容。

### 在 Docker 容器中安装 SQL Server

Docker Desktop 可以从 [www.docker.com/get-started](http://www.docker.com/get-started) 下载。下载并安装适合您工作站的版本（Windows、Mac、Linux）（您需要一个免费的 DockerHub 用户帐户）。确保在提示时选择 Linux 容器。

**注意：** 容器选择（Windows 或 Linux）是容器内运行的操作系统，而不是您工作站的操作系统。

### 拉取镜像并运行 SQL Server 2019

容器基于镜像，每个镜像都是一个分层集合，最终构建成最终产品。要获取在容器中运行 SQL Server 2019 所需的镜像，请打开命令窗口并输入以下命令：

```
docker pull mcr.microsoft.com/mssql/server:2019-latest
```

将镜像加载到机器上后，您需要启动 SQL Server。为此，请输入以下命令（全部在一行内）：

```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" -p 5433:1433 --name AutoLot -h AutoLotHost -d mcr.microsoft.com/mssql/server:2019-latest
```

上述命令接受最终用户许可协议，设置密码（在实际环境中，您需要使用强密码），设置端口映射（您机器上的端口 5433 映射到容器中 SQL Server 的默认端口 1433），命名容器（`AutoLot`），命名主机（`AutoLotHost`），最后通知 Docker 使用之前下载的镜像。



■ **注意** 这些并非你应在实际开发中使用的设置。如需了解更改 SA 密码的信息并查看教程，请[访问 `https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-ver15&pivots=cs1-cmd`](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-ver15&pivots=cs1-cmd)。

要确认它正在运行，请在命令提示符中输入命令 `docker ps -a`。你将看到类似如下的输出（为简洁起见，省略了部分列）：

```
C:\Users\japik>docker ps -a
CONTAINER ID   IMAGE                                        PORTS                    NAMES
347475cfb823   mcr.microsoft.com/mssql/server:2019-latest   0.0.0.0:5433->1433/tcp   AutoLot
```

要停止容器，请输入 `docker stop 34747`，其中数字 `34747` 是容器 ID 的前五个字符。要重启容器，请输入 `docker start 34747`，同样将命令中的 ID 替换为你容器 ID 的开头部分。

■ **注意** 你也可以在 Docker CLI 命令中使用容器的名称（本例中为 `AutoLot`），例如 `docker start AutoLot`。请注意，Docker 命令（无论操作系统如何）都是区分大小写的。

如果你想使用 Docker 仪表板，请右键单击 Docker 图标（位于系统托盘中）并选择“仪表板”，你应该会看到该映像正在端口 `5433` 上运行。将鼠标悬停在映像名称上，你将看到停止、启动和删除等命令，如图 20-2 所示。

![](img/index-854_1.jpg)

**图 20-2.** Docker 仪表板

■ **注意** 要使用加密连接连接到 SQL Server，必须在主机上安装证书。请按照文档中的说明在 Docker 容器中安装证书并启用安全连接：[`https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-docker-container-security?view=sql-server-ver15`](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-docker-container-security?view=sql-server-ver15)。对于本书，我们将使用未加密的连接连接到 SQL Server，这不应在实际开发中使用。

## 安装 SQL Server 2019

Visual Studio 2022 会安装一个名为 `LocalDb` 的特殊 SQL Server 实例。如果你选择不使用 SQL Server Express LocalDB 或 Docker，并且你使用的是 Windows 机器，则需要安装 SQL Server 2019 开发人员版。SQL Server 2019 开发人员版是免费的，可以从以下位置下载：

`https://www.microsoft.com/en-us/sql-server/sql-server-downloads`

如果你拥有其他版本，也可以将其用于本书；你只需更改连接字符串以匹配你安装的实例即可。

## 安装 SQL Server IDE

Azure Data Studio 是一个用于 SQL Server 的新 IDE。它是免费的且跨平台，因此可以在 Windows、Mac 或 Linux 上运行。可以从以下位置下载：

`https://docs.microsoft.com/en-us/sql/azure-data-studio/download-azure-data-studio`

■ **注意** 如果你使用的是 Windows 机器，并且更倾向于使用 SQL Server Management Studio (SSMS)，你可以从此处下载最新版本：[`https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms`](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms)。

![](img/index-855_1.jpg)

## 连接到 SQL Server

安装好 Azure Data Studio 或 SSMS 后，就可以连接到你的数据库实例了。以下部分将介绍如何连接到 Docker 容器中的 SQL Server 或使用 `LocalDb` 实例。



# 连接到 SQL Server

如果你使用的是其他 SQL Server 实例，请相应更新以下各节中使用的连接字符串。

## 连接到 Docker 容器中的 SQL Server

要连接到在 Docker 容器中运行的 SQL Server 实例，首先请确保该实例已启动并正在运行。

接下来，在 Azure Data Studio 中单击“创建连接”，如图 20-3 所示。

***图 20-3.** 在 Azure Data Studio 中创建连接*

在“连接详细信息”对话框中，为“服务器”值输入 `.,5433`。点号表示当前主机，`5433` 是在 Docker 容器中创建 SQL Server 实例时指定的端口。主机和端口必须用逗号分隔。输入 `sa` 作为用户名；密码与创建 SQL Server 实例时输入的密码相同。名称是可选的，但可以让你在后续的 Azure Data Studio 会话中快速选择此连接。图 20-4 显示了这些连接选项。

***图 20-4.** 设置 Docker SQL Server 的连接选项*

## 连接到 SQL Server LocalDb

要连接到随 Visual Studio 安装的 SQL Server Express LocalDb 版本，请将连接信息更新为与图 20-5 所示一致。

***图 20-5.** 设置 SQL Server LocalDb 的连接选项*

连接到 LocalDb 时，可以使用 Windows 身份验证，因为该实例与 Azure Data Studio 运行在同一台机器上，并且与当前登录用户具有相同的安全上下文。

## 连接到任何其他 SQL Server 实例

如果你要连接到任何其他 SQL Server 实例，请相应更新连接属性。

## 还原 AutoLot 数据库备份

无需从头开始构建数据库，你可以使用 SSMS 或 Azure Data Studio 来还原存储库中本章文件内包含的某个备份。提供了两个备份：名为 `AutoLotWindows.ba_` 的备份适用于 Windows 机器（LocalDb、Windows Server 等），名为 `AutoLotDocker.ba_` 的备份适用于 Docker 容器。

> **注意：** Git 默认会忽略扩展名为 `bak` 的文件。在还原数据库之前，你需要将扩展名从 `ba_` 重命名为 `bak`。

### 将备份文件复制到容器中

如果你在 Docker 容器中使用 SQL Server，则必须先将备份文件复制到容器中。幸运的是，Docker CLI 提供了一种处理容器文件系统的机制。首先，在主机的命令窗口中，使用以下命令为备份创建一个新目录：

```
docker exec -it AutoLot mkdir var/opt/mssql/backup
```

路径结构必须与容器的操作系统（此处为 Ubuntu）匹配，即使你的主机是基于 Windows 的。接下来，使用以下命令将备份复制到新目录（将 `AutoLotDocker.bak` 的位置更新为你本地机器的相对或绝对路径）：

**Windows：**

```
docker cp .\AutoLotDocker.bak AutoLot:var/opt/mssql/backup
```

**非 Windows：**

```
docker cp ./AutoLotDocker.bak AutoLot:var/opt/mssql/backup
```

请注意，源目录结构与主机（在我的示例中是 Windows）匹配，而目标则是容器名称，后跟目录路径（采用目标操作系统的格式）。

### 使用 SSMS 还原数据库

要使用 SSMS 还原数据库，请右键单击对象资源管理器中的“数据库”节点。选择“还原数据库”。选择“设备”并单击省略号。这将打开“选择备份设备”对话框。

### 将数据库还原到 SQL Server（Docker）

保持“备份媒体类型”设置为“文件”，然后单击“添加”，导航到容器中的 `AutoLotDocker.bak` 文件，然后单击“确定”。返回主还原屏幕后，单击“确定”，如图 20-6 所示。



# 第 20 章 ■ 使用 ADO.NET 进行数据访问

***图 20-6.** 使用 SSMS 还原数据库*

## 将数据库还原到 SQL Server（Windows）

将“备份介质类型”保持为“文件”，然后单击“添加”，导航到`AutoLotWindows.bak`，再单击“确定”。返回主还原界面后，单击“确定”，如图 20-7 所示。

![](img/index-860_1.jpg)

***图 20-7.** 使用 SSMS 还原数据库*

## 使用 Azure Data Studio 还原数据库

要使用 Azure Data Studio 还原数据库，请单击“视图”，选择“命令面板”（或按`Ctrl+Shift+P`），然后选择“还原”。将“还原来源”选项设置为“备份文件”，然后选择刚刚复制的文件。目标数据库和相关字段将自动填充，如图 20-8 所示。

![](img/index-861_1.jpg)

***图 20-8.** 使用 Azure Data Studio 将数据库还原到 Docker*

> **注意** 使用 Azure Data Studio 还原 Windows 版本的备份过程相同。只需调整文件名和路径即可。

## 创建 AutoLot 数据库

本节专门介绍如何使用 Azure Data Studio（或 SQL Server Management Studio）创建 AutoLot 数据库。如果您已还原备份，可以直接跳到“ADO.NET 数据提供程序工厂模型”一节。

> **注意** 所有脚本文件都位于 Git 仓库中本章代码所在的`Scripts`文件夹内。

### 创建数据库

要创建 AutoLot 数据库，请使用 Azure Data Studio 连接到您的数据库服务器。通过选择“文件”➤“新建查询”（或按`Ctrl+N`）打开一个新查询，并输入以下命令文本：

```
USE [master]
GO
CREATE DATABASE [AutoLot]
GO
ALTER DATABASE [AutoLot] SET RECOVERY SIMPLE
GO
```

除了将恢复模式更改为简单模式外，此操作还将使用 SQL Server 默认设置创建 AutoLot 数据库。单击“运行”（或按`F5`）以创建数据库。

### 创建表

AutoLot 数据库包含五个表：`Inventory`、`Makes`、`Customers`、`Orders`和`CreditRisks`。

#### 创建 Inventory 表

数据库创建完成后，接下来创建表。首先是`Inventory`表。打开一个新查询并输入以下 SQL：

```
USE [AutoLot]
GO
CREATE TABLE [dbo].Inventory NOT NULL,
    [MakeId] [int] NOT NULL,
    [Color] nvarchar NOT NULL,
    [PetName] nvarchar NOT NULL,
    [TimeStamp] [timestamp] NULL,
    CONSTRAINT [PK_Inventory] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    ) ON [PRIMARY]
) ON [PRIMARY]
GO
```

单击“运行”（或按`F5`）以创建表。

> **注意** 如果您不熟悉 SQL Server 的`TimeStamp`数据类型（在 C#中映射为`byte[]`），目前无需担心。只需知道它用于行级并发检查，并将在 Entity Framework Core 中介绍。

#### 创建 Makes 表

`Inventory`表存储了一个指向（尚未创建的）`Makes`表的外键。创建一个新查询并输入以下 SQL 来创建`Makes`表：

```
USE [AutoLot]
GO
CREATE TABLE [dbo].Makes NOT NULL,
    [Name] nvarchar NOT NULL,
    [TimeStamp] [timestamp] NULL,
    CONSTRAINT [PK_Makes] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    ) ON [PRIMARY]
) ON [PRIMARY]
GO
```

单击“运行”（或按`F5`）以创建表。

#### 创建 Customers 表

`Customers`表（顾名思义）将包含客户列表。创建一个新查询并输入以下 SQL 命令：

```
USE [AutoLot]
GO
CREATE TABLE [dbo].Customers NOT NULL,
    [FirstName] nvarchar NOT NULL,
    [LastName] nvarchar NOT NULL,
    [TimeStamp] [timestamp] NULL,
    CONSTRAINT [PK_Customers] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    ) ON [PRIMARY]
) ON [PRIMARY]
GO
```

单击“运行”（或按`F5`）以创建`Customers`表。

#### 创建 Orders 表



您将使用接下来的表`Orders`来表示客户订购的汽车。创建一个新查询，输入以下代码，然后点击运行（或按`F5`）：

```
USE [AutoLot]
GO

CREATE TABLE [dbo].Orders NOT NULL,
    [CustomerId] [int] NOT NULL,
    [CarId] [int] NOT NULL,
    [TimeStamp] [timestamp] NULL,
    CONSTRAINT [PK_Orders] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    ) ON [PRIMARY]
) ON [PRIMARY]
GO
```

## 创建`CreditRisks`表

您将使用最后一张表`CreditRisks`来表示被视为信用风险的客户。

创建一个新查询，输入以下代码，然后点击运行（或按`F5`）：

```
USE [AutoLot]
GO

CREATE TABLE [dbo].CreditRisks NOT NULL,
    [FirstName] nvarchar NOT NULL,
    [LastName] nvarchar NOT NULL,
    [CustomerId] [int] NOT NULL,
    [TimeStamp] [timestamp] NULL,
    CONSTRAINT [PK_CreditRisks] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    ) ON [PRIMARY]
) ON [PRIMARY]
GO
```

## 创建表关系

本节将添加相互关联的表之间的外键关系。

### 创建`Inventory`到`Makes`的关系

打开一个新查询，输入以下`SQL`，然后点击运行（或按`F5`）：

```
USE [AutoLot]
GO

CREATE NONCLUSTERED INDEX [IX_Inventory_MakeId] ON [dbo].[Inventory]
(
    [MakeId] ASC
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Inventory] WITH CHECK ADD CONSTRAINT [FK_Make_Inventory] FOREIGN
KEY([MakeId])
REFERENCES [dbo].[Makes] ([Id])
GO

ALTER TABLE [dbo].[Inventory] CHECK CONSTRAINT [FK_Make_Inventory]
GO
```

### 创建`Inventory`到`Orders`的关系

打开一个新查询，输入以下`SQL`，然后点击运行（或按`F5`）：

```
USE [AutoLot]
GO

CREATE NONCLUSTERED INDEX [IX_Orders_CarId] ON [dbo].[Orders]
(
    [CarId] ASC
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Orders] WITH CHECK ADD CONSTRAINT [FK_Orders_Inventory] FOREIGN
KEY([CarId])
REFERENCES [dbo].[Inventory] ([Id])
GO

ALTER TABLE [dbo].[Orders] CHECK CONSTRAINT [FK_Orders_Inventory]
GO
```

### 创建`Orders`到`Customers`的关系

打开一个新查询，输入以下`SQL`，然后点击运行（或按`F5`）：

```
USE [AutoLot]
GO

CREATE UNIQUE NONCLUSTERED INDEX [IX_Orders_CustomerId_CarId] ON [dbo].[Orders]
(
    [CustomerId] ASC,
    [CarId] ASC
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Orders] WITH CHECK ADD CONSTRAINT [FK_Orders_Customers] FOREIGN
KEY([CustomerId])
REFERENCES [dbo].[Customers] ([Id])
ON DELETE CASCADE
GO

ALTER TABLE [dbo].[Orders] CHECK CONSTRAINT [FK_Orders_Customers]
GO
```

### 创建`Customers`到`CreditRisks`的关系

打开一个新查询，输入以下`SQL`，然后点击运行（或按`F5`）：

```
USE [AutoLot]
GO

CREATE NONCLUSTERED INDEX [IX_CreditRisks_CustomerId] ON [dbo].[CreditRisks]
(
    [CustomerId] ASC
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[CreditRisks] WITH CHECK ADD CONSTRAINT [FK_CreditRisks_Customers]
FOREIGN KEY([CustomerId])
REFERENCES [dbo].[Customers] ([Id])
ON DELETE CASCADE
GO

ALTER TABLE [dbo].[CreditRisks] CHECK CONSTRAINT [FK_CreditRisks_Customers]
GO
```

> **注意**：如果您想知道为什么会有`FirstName`和`LastName`列，并且还与客户表存在关系，这仅仅是为了演示目的。我可以为此想出一个有创意的理由，但归根结底，它们将在本书后面的示例中使用。

## 创建`GetPetName()`存储过程

在本章后面，您将学习如何使用`ADO.NET`调用存储过程。您可能已经知道，存储过程是存储在数据库内执行某些操作的代码例程。与`C#`方法类似，存储过程可以返回数据，也可以仅对数据进行操作而不返回任何内容。您将添加一个存储过程，该过程将根据提供的`carId`返回汽车的昵称。为此，创建一个新的查询窗口并输入以下`SQL`命令：

```
USE [AutoLot]
GO

CREATE PROCEDURE [dbo].[GetPetName]
    @carID int,
    @petName nvarchar(50) output
AS
    SELECT @petName = PetName from dbo.Inventory where Id = @carID
GO
```

点击运行（或按`F5`）以创建存储过程。

## 添加测试记录



没有数据的数据库相当乏味，因此准备一些能快速将测试记录加载到数据库中的脚本是个好主意。

## 创建记录（Makes）

新建一个查询，并执行以下 SQL 语句，向 `Makes` 表中添加记录：

```sql
USE [AutoLot]
GO
SET IDENTITY_INSERT [dbo].[Makes] ON
INSERT INTO [dbo].[Makes] ([Id], [Name]) VALUES (1, N'VW')
INSERT INTO [dbo].[Makes] ([Id], [Name]) VALUES (2, N'Ford')
INSERT INTO [dbo].[Makes] ([Id], [Name]) VALUES (3, N'Saab')
INSERT INTO [dbo].[Makes] ([Id], [Name]) VALUES (4, N'Yugo')
INSERT INTO [dbo].[Makes] ([Id], [Name]) VALUES (5, N'BMW')
INSERT INTO [dbo].[Makes] ([Id], [Name]) VALUES (6, N'Pinto')
SET IDENTITY_INSERT [dbo].[Makes] OFF
```

## 库存表记录（Inventory Table Records）

要向第一个表中添加记录，请新建一个查询，并执行以下 SQL 语句，向 `Inventory` 表中添加记录：

```sql
USE [AutoLot]
GO
SET IDENTITY_INSERT [dbo].[Inventory] ON
GO
INSERT INTO [dbo].[Inventory] ([Id], [MakeId], [Color], [PetName]) VALUES (1, 1, N'Black', N'Zippy')
INSERT INTO [dbo].[Inventory] ([Id], [MakeId], [Color], [PetName]) VALUES (2, 2, N'Rust', N'Rusty')
INSERT INTO [dbo].[Inventory] ([Id], [MakeId], [Color], [PetName]) VALUES (3, 3, N'Black', N'Mel')
INSERT INTO [dbo].[Inventory] ([Id], [MakeId], [Color], [PetName]) VALUES (4, 4, N'Yellow', N'Clunker')
INSERT INTO [dbo].[Inventory] ([Id], [MakeId], [Color], [PetName]) VALUES (5, 5, N'Black', N'Bimmer')
INSERT INTO [dbo].[Inventory] ([Id], [MakeId], [Color], [PetName]) VALUES (6, 5, N'Green', N'Hank')
INSERT INTO [dbo].[Inventory] ([Id], [MakeId], [Color], [PetName]) VALUES (7, 5, N'Pink', N'Pinky')
INSERT INTO [dbo].[Inventory] ([Id], [MakeId], [Color], [PetName]) VALUES (8, 6, N'Black', N'Pete')
INSERT INTO [dbo].[Inventory] ([Id], [MakeId], [Color], [PetName]) VALUES (9, 4, N'Brown', N'Brownie')
SET IDENTITY_INSERT [dbo].[Inventory] OFF
GO
```

## 客户记录（Customer Records）

要向 `Customers` 表中添加记录，请新建一个查询，并执行以下 SQL 语句：

```sql
USE [AutoLot]
GO
SET IDENTITY_INSERT [dbo].[Customers] ON
INSERT INTO [dbo].[Customers] ([Id], [FirstName], [LastName]) VALUES (1, N'Dave', N'Brenner')
INSERT INTO [dbo].[Customers] ([Id], [FirstName], [LastName]) VALUES (2, N'Matt', N'Walton')
INSERT INTO [dbo].[Customers] ([Id], [FirstName], [LastName]) VALUES (3, N'Steve', N'Hagen')
INSERT INTO [dbo].[Customers] ([Id], [FirstName], [LastName]) VALUES (4, N'Pat', N'Walton')
INSERT INTO [dbo].[Customers] ([Id], [FirstName], [LastName]) VALUES (5, N'Bad', N'Customer')
SET IDENTITY_INSERT [dbo].[Customers] OFF
```

## 订单记录（Order Records）

现在向 `Orders` 表中添加数据。新建一个查询，输入以下 SQL 语句，然后点击运行（或按 F5 键）：

```sql
USE [AutoLot]
GO
SET IDENTITY_INSERT [dbo].[Orders] ON
INSERT INTO [dbo].[Orders] ([Id], [CustomerId], [CarId]) VALUES (1, 1, 5)
INSERT INTO [dbo].[Orders] ([Id], [CustomerId], [CarId]) VALUES (2, 2, 1)
INSERT INTO [dbo].[Orders] ([Id], [CustomerId], [CarId]) VALUES (3, 3, 4)
INSERT INTO [dbo].[Orders] ([Id], [CustomerId], [CarId]) VALUES (4, 4, 7)
SET IDENTITY_INSERT [dbo].[Orders] OFF
```

## 信用风险记录（CreditRisk Records）

最后一步是向 `CreditRisks` 表中添加数据。新建一个查询，输入以下 SQL 语句，然后点击运行（或按 F5 键）：

```sql
USE [AutoLot]
GO
SET IDENTITY_INSERT [dbo].[CreditRisks] ON
INSERT INTO [dbo].[CreditRisks] ([Id], [FirstName], [LastName], [CustomerId]) VALUES (1, N'Bad', N'Customer', 5)
SET IDENTITY_INSERT [dbo].[CreditRisks] OFF
```

至此，`AutoLot` 数据库就创建完成了！当然，这与真实世界的应用程序数据库相去甚远，但它足以满足本章的需求，并且将在 Entity Framework Core 相关章节中进一步扩展。现在你已经有了一个可用于测试的数据库，可以深入探究 ADO.NET 数据提供程序工厂模型的细节了。

## ADO.NET 数据提供程序工厂模型



# .NET 数据提供程序工厂模式

`.NET` 数据提供程序工厂模式允许您使用通用数据访问类型构建单一代码库。要理解数据提供程序工厂的实现，请回顾表 20-1，数据提供程序中的类都派生自 `System.Data.Common` 命名空间中定义的相同基类。

- `DbCommand`：所有命令类的抽象基类
- `DbConnection`：所有连接类的抽象基类
- `DbDataAdapter`：所有数据适配器类的抽象基类
- `DbDataReader`：所有数据读取器类的抽象基类
- `DbParameter`：所有参数类的抽象基类
- `DbTransaction`：所有事务类的抽象基类

## 第 20 章 ■ 使用 ADO.NET 进行数据访问

每个符合 `.NET` 标准的数据提供程序都包含一个派生自 `System.Data.Common.DbProviderFactory` 的类类型。该基类定义了多个用于检索提供程序特定数据对象的方法。以下是 `DbProviderFactory` 的成员：

```csharp
public abstract class DbProviderFactory
{
    public virtual bool CanCreateDataAdapter { get; }
    public virtual bool CanCreateCommandBuilder { get; }
    public virtual DbCommand CreateCommand();
    public virtual DbCommandBuilder CreateCommandBuilder();
    public virtual DbConnection CreateConnection();
    public virtual DbConnectionStringBuilder CreateConnectionStringBuilder();
    public virtual DbDataAdapter CreateDataAdapter();
    public virtual DbParameter CreateParameter();
    public virtual DbDataSourceEnumerator CreateDataSourceEnumerator();
}
```

要获取数据提供程序的 `DbProviderFactory` 派生类型，每个提供程序都提供了一个用于返回正确类型的静态属性。要返回 SQL Server 版本的 `DbProviderFactory`，请使用以下代码：

```csharp
// 获取 SQL 数据提供程序的工厂。
DbProviderFactory sqlFactory =
    Microsoft.Data.SqlClient.SqlClientFactory.Instance;
```

为了使程序更加通用，您可以创建一个 `DbProviderFactory` 工厂，该工厂根据应用程序的 `appsettings.json` 文件中的设置返回特定风格的 `DbProviderFactory`。您稍后将学习如何实现这一点；目前，一旦获取了数据提供程序的工厂，您就可以获取相关的提供程序特定数据对象（例如连接、命令和数据读取器）。

## 完整的数据提供程序工厂示例

作为一个完整示例，创建一个新的 C# 控制台应用程序项目（命名为 `DataProviderFactory`），该程序打印 `AutoLot` 数据库的汽车库存。对于这个初始示例，您将直接在控制台应用程序中硬编码数据访问逻辑（为简单起见）。随着本章的深入，您将看到更好的实现方式。

将 `Microsoft.Extensions.Configuration.Json`、`System.Data.Common`、`System.Data.Odbc`、`System.Data.OleDb` 和 `Microsoft.Data.SqlClient` 包添加到项目中。接下来，定义 `PC` 编译器常量（如果您使用的是 Windows 操作系统）。

```xml
<PropertyGroup>
  <DefineConstants>PC</DefineConstants>
</PropertyGroup>
```

接下来，添加一个名为 `DataProviderEnum.cs` 的新文件，并将代码更新为以下内容：

```csharp
namespace DataProviderFactory;

// OleDb 仅适用于 Windows
enum DataProviderEnum
{
    SqlServer,
#if PC
    OleDb,
#endif
    Odbc
}
```

向项目添加一个名为 `appsettings.json` 的新 JSON 文件，并将其内容更新为以下内容（根据您的具体环境更新连接字符串）：

```json
{
  "ProviderName": "SqlServer",
  //"ProviderName": "OleDb",
  //"ProviderName": "Odbc",
  "SqlServer": {
    // 对于 localdb，请使用 @"Data Source=(localdb)\mssqllocaldb;Integrated Security=true;Initial Catalog=AutoLot"
    "ConnectionString": "Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot;Encrypt=False;"
  },
  "Odbc": {
    // 对于 localdb，请使用 @"Driver={ODBC Driver 17 for SQL Server};Server=(localdb)\mssqllocaldb;Database=AutoLot;Trusted_Connection=Yes"
    "ConnectionString": "Driver={ODBC Driver 17 for SQL Server};Server=localhost,5433;"
  }
}
```


```json
{
  "formatted": "## 配置数据库连接字符串\n\n`Database=AutoLot;UId=sa;Pwd=P@ssw0rd;Encrypt=False;\"`\n\n`\"OleDb\"`：\n\n```json\n// 如果使用 localdb，请使用 @\"Provider=SQLNCLI11;Data Source=(localdb)\\mssqllocaldb;Initial Catalog=AutoLot;Integrated Security=SSPI\")\n\"ConnectionString\": \"Provider=SQLNCLI11;Data Source=.,5433;User Id=sa;Password=P@ssw0rd; Initial Catalog=AutoLot;Encrypt=False;\"\n```\n\n> **注意**：当在未安装证书的 Docker 容器中使用 SQL Server 时，连接字符串必须未加密，这就是我们在 Docker 连接字符串中设置 `Encrypt=False;` 的原因。对于实际应用程序，请勿使用此设置；相反，请确保容器（或您的 SQL Server 实例）具有证书，并使用 `Encrypt=True;`。\n\n## 配置 MSBuild 复制 JSON 设置文件\n\n 配置 MSBuild 以在每次生成时将 JSON 设置文件复制到输出目录。通过添加以下内容更新项目文件：\n\n```xml\n<ItemGroup>\n  <None Update=\"appsettings.json\">\n    <CopyToOutputDirectory>Always</CopyToOutputDirectory>\n  </None>\n</ItemGroup>\n```\n\n> **注意**：`CopyToOutputDirectory` 对空格敏感。确保它全部在一行上，并且单词 `Always` 周围没有任何空格。\n\n## 读取配置并设置数据提供程序\n\n 现在您已经有了一个合适的 `appsettings.json`，您可以使用 .NET 配置读取提供程序和 `connectionString` 值。首先清除文件中的所有代码，并在 `Program.cs` 文件顶部添加以下 `using` 语句：\n\n```csharp\nusing System.Data.Common;\nusing System.Data.Odbc;\n#if PC\nusing System.Data.OleDb;\n#endif\nusing Microsoft.Data.SqlClient;\nusing Microsoft.Extensions.Configuration;\nusing DataProviderFactory;\n```\n\n 将以下代码添加到 `Program.cs` 文件中：\n\n```csharp\nConsole.WriteLine(\"***** Fun with Data Provider Factories *****\\n\");\nvar (provider, connectionString) = GetProviderFromConfiguration();\nDbProviderFactory factory = GetDbProviderFactory(provider);\n\n// Now get the connection object.\nusing (DbConnection connection = factory.CreateConnection())\n{\n    Console.WriteLine($\"Your connection object is a: {connection.GetType().Name}\");\n    connection.ConnectionString = connectionString;\n    connection.Open();\n\n    // Make command object.\n    DbCommand command = factory.CreateCommand();\n    Console.WriteLine($\"Your command object is a: {command.GetType().Name}\");\n    command.Connection = connection;\n    command.CommandText =\n        \"Select i.Id, m.Name From Inventory i inner join Makes m on m.Id = i.MakeId \";\n\n    // Print out data with data reader.\n    using (DbDataReader dataReader = command.ExecuteReader())\n    {\n        Console.WriteLine($\"Your data reader object is a: {dataReader.GetType().Name}\");\n        Console.WriteLine(\"\\n***** Current Inventory *****\");\n        while (dataReader.Read())\n        {\n            Console.WriteLine($\"-> Car #{dataReader[\"Id\"]} is a {dataReader[\"Name\"]}.\");\n        }\n    }\n}\nConsole.ReadLine();\n```\n\n## 添加辅助方法\n\n 接下来，将以下代码添加到 `Program.cs` 文件的末尾。这些方法读取配置，将 `DataProviderEnum` 设置为正确的值，获取连接字符串，并返回 `DbProviderFactory` 的实例：\n\n```csharp\nstatic DbProviderFactory GetDbProviderFactory(DataProviderEnum provider)\n    => provider switch\n    {\n        DataProviderEnum.SqlServer => SqlClientFactory.Instance,\n        DataProviderEnum.Odbc => OdbcFactory.Instance,\n#if PC\n        DataProviderEnum.OleDb => OleDbFactory.Instance,\n#endif\n        _ => null\n    };\n\nstatic (DataProviderEnum Provider, string ConnectionString)\n    GetProviderFromConfiguration()\n{\n    IConfiguration config = new ConfigurationBuilder()\n        .SetBasePath(Directory.GetCurrentDirectory())\n        .AddJsonFile(\"appsettings.json\", true, true)\n        .Build();\n\n    var providerName = config[\"ProviderName\"];\n    if (Enum.TryParse<DataProviderEnum>\n        (providerName, out DataProviderEnum provider))\n    {\n        return (provider,config[$\"{providerName}:ConnectionString\"]);\n    };\n    throw new Exception(\"Invalid data provider value supplied.\");\n}\n```\n\n 请注意，出于诊断目的，我们使用反射服务来打印底层连接、命令和数据读取器的名称。如果您运行此应用程序，您将发现 `AutoLot` 数据库的 `Inventory` 表中的当前数据打印到控制台：\n\n```\n***** Fun with Data Provider Factories *****\n```"
}
```


##### 排版后的文档

您的连接对象是：`SqlConnection`

您的命令对象是：`SqlCommand`

您的数据读取器对象是：`SqlDataReader`

***** 当前库存 *****

-> 汽车 #1 是大众。
-> 汽车 #2 是福特。
-> 汽车 #3 是萨博。
-> 汽车 #4 是尤格。
-> 汽车 #9 是尤格。
-> 汽车 #5 是宝马。
-> 汽车 #6 是宝马。
-> 汽车 #7 是宝马。
-> 汽车 #8 是平托。

## 第 20 章 ■ 使用 ADO.NET 进行数据访问

现在，更改设置文件以指定不同的提供程序。代码将选取相关的连接字符串，并产生与之前相同的输出，但类型特定的信息除外。

当然，根据您使用 ADO.NET 的经验，您可能不太确定连接、命令和数据读取器对象实际上*做*什么。暂时不必纠结于细节（毕竟本章还有不少篇幅！）。此时，只需知道您可以使用 ADO.NET 数据提供程序工厂模型来构建一个单一的代码库，该代码库能够以声明方式使用各种数据提供程序。

### 数据提供程序工厂模型的一个潜在缺点

尽管这是一个强大的模型，但您必须确保代码库仅通过抽象基类的成员使用所有提供程序共有的类型和方法。因此，在编写代码库时，您只能使用 `DbConnection`、`DbCommand` 以及 `System.Data.Common` 命名空间中其他类型所公开的成员。

鉴于此，您可能会发现这种通用方法会阻止您直接访问特定 DBMS 的某些高级功能。如果您必须能够调用底层提供程序的特定成员（例如 `SqlConnection`），则可以使用显式强制转换来实现，如下例所示：

```
if (connection is SqlConnection sqlConnection)
{
    // 打印出所使用的 SQL Server 版本。
    WriteLine(sqlConnection.ServerVersion);
}
```

然而，这样做时，您的代码库会变得稍微难以维护（且灵活性降低），因为您必须添加许多运行时检查。尽管如此，如果您需要以尽可能灵活的方式构建 ADO.NET 数据访问库，数据提供程序工厂模型为此提供了一种极好的机制。

> **注意** Entity Framework Core 及其对依赖注入的支持极大地简化了需要访问不同数据源的数据访问库的构建。

在完成第一个示例之后，您现在可以深入了解使用 ADO.NET 的细节。

## 深入探讨连接、命令和数据读取器

如前面的示例所示，ADO.NET 允许您使用数据提供程序的连接、命令和数据读取器对象与数据库进行交互。现在，您将创建一个扩展示例，以更深入地了解 ADO.NET 中的这些对象。

在前面的示例中，当您想要连接到数据库并使用数据读取器对象读取记录时，需要执行以下步骤：

1.  分配、配置并打开您的连接对象。
2.  分配并配置一个命令对象，将连接对象指定为构造函数参数或使用 `Connection` 属性。
3.  在配置好的命令类上调用 `ExecuteReader()`。
4.  使用数据读取器的 `Read()` 方法处理每条记录。

首先，创建一个名为 `AutoLot.DataReader` 的新控制台应用程序项目，并添加 `Microsoft.Data.SqlClient` 包。以下是 `Program.cs` 文件中的完整代码（随后进行分析）：

```
using Microsoft.Data.SqlClient;

Console.WriteLine("***** 数据读取器乐趣无穷 *****\n");

// 创建并打开一个连接。
using (SqlConnection connection = new SqlConnection())
{
    connection.ConnectionString =
        @"Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot;Encrypt=False;";
    connection.Open();

    // 创建一个 SQL 命令对象。
    string sql =
        @"Select i.id, m.Name as Make, i.Color, i.Petname
          FROM Inventory i
          INNER JOIN Makes m on m.Id = i.MakeId";
    SqlCommand myCommand = new SqlCommand(sql, connection);

    // 通过 ExecuteReader() 获取数据读取器。
    using (SqlDataReader myDataReader = myCommand.ExecuteReader())
    {
        // 循环遍历结果。
        while (myDataReader.Read())
        {
            Console.WriteLine($"-> 品牌: {myDataReader["Make"]}, 昵称: {myDataReader["PetName"]}, 颜色: {myDataReader["Color"]}.");
        }
    }
}

Console.ReadLine();
```

### 使用连接对象

使用数据提供程序时的第一步是使用连接对象（如您所记，它派生自 `DbConnection`）与数据源建立会话。.NET 连接对象带有一个格式化的*连接字符串*；此字符串包含多个由分号分隔的名称-值对。您使用此信息来标识要连接的机器名称、所需的安全设置、该机器上的数据库名称以及其他特定于数据提供程序的信息。

从前面的代码可以推断出，`Initial Catalog` 名称指的是您要与之建立会话的数据库。`Data Source` 名称标识维护该数据库的机器名称。我使用的是 `.,5433`，它指的是主机（句点等同于使用 "localhost"）和端口 5433，该端口是 Docker 容器映射到 SQL Server 端口的端口。如果您使用的是不同的实例，则应将属性定义为 `machinename,port\instance`。例如，`MYSERVER\SQLSERVER2019` 表示 `MYSERVER` 是运行 SQL Server 的服务器名称，使用的是默认端口，而 `SQLSERVER2019` 是实例名称。如果机器是本地开发机器，则可以使用句点 (`.`) 或令牌 (`localhost`) 作为服务器名称。如果 SQL Server 实例是默认实例，则省略实例名称。例如，如果您在本地计算机上设置为默认实例的 Microsoft SQL Server 安装上创建了 `AutoLot`，则应使用 `"Data Source=localhost"`。

除此之外，您还可以提供任意数量的表示安全凭据的令牌。如果 `Integrated Security` 设置为 `true`，则将使用当前的 Windows 帐户凭据进行身份验证和授权。

建立连接字符串后，您可以调用 `Open()` 来与 DBMS 建立连接。除了 `ConnectionString`、`Open()` 和 `Close()` 成员之外，连接对象还提供了许多成员，允许您配置有关连接的附加设置，例如超时设置和事务信息。表 20-4 列出了 `DbConnection` 基类的一些（但不是全部）成员。

**表 20-4.** `DbConnection` 类型的成员

| 成员 | 含义 |
|--------|-----------------|
| `BeginTransaction()` | 使用此方法开始一个数据库事务。 |
| `ChangeDatabase()` | 使用此方法更改打开的连接上的数据库。 |
| `ConnectionTimeout` | 此只读属性返回在终止连接并生成错误之前等待建立连接的时间（默认值取决于提供程序）。如果您想更改默认值，请在连接字符串中指定 `Connect Timeout` 段（例如 `Connect Timeout=30`）。 |
| `Database` | 此只读属性获取连接对象所维护的数据库的名称。 |
| `DataSource` | 此只读属性获取连接对象所维护的数据库的位置。 |
| `GetSchema()` | 此方法返回一个包含数据源架构信息的 `DataTable` 对象。 |
| `State` | 此只读属性获取连接的当前状态，该状态由 `ConnectionState` 枚举表示。 |



`DbConnection`类型的属性通常是只读的，仅在需要获取运行时连接特性时有用。当需要覆盖默认设置时，必须修改连接字符串本身。例如，以下连接字符串将连接超时设置从默认值（SQL Server 为 15 秒）更改为 30 秒：

```
using(SqlConnection connection = new SqlConnection())
{
    connection.ConnectionString =
        @"Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot;Encrypt=False
;Connect Timeout=30";
    connection.Open();
}
```

以下代码输出传入的`SqlConnection`的详细信息：

```
static void ShowConnectionStatus(SqlConnection connection)
{
    // Show various stats about current connection object.
    Console.WriteLine("***** Info about your connection *****");
    Console.WriteLine($"Database location: {connection.DataSource}");
    Console.WriteLine($"Database name: {connection.Database}");
    Console.WriteLine($"Timeout: {connection.ConnectionTimeout}");
    Console.WriteLine($"Connection state: {connection.State}");
}
```

虽然这些属性大多不言自明，但`State`属性值得特别说明。可以将此属性赋值为`ConnectionState`枚举中的任何值，如下所示：

```
public enum ConnectionState
{
    Broken,
    Closed,
    Connecting,
    Executing,
    Fetching,
    Open
}
```

然而，唯一有效的`ConnectionState`值是`ConnectionState.Open`、`ConnectionState.Connecting`和`ConnectionState.Closed`（该枚举的其余成员保留供将来使用）。此外，即使连接状态当前为`ConnectionState.Closed`，关闭连接始终是安全的。

## 使用`ConnectionStringBuilder`对象

以编程方式处理连接字符串可能很繁琐，因为它们通常表示为字符串字面量，难以维护且容易出错。符合.NET 标准的数据提供程序支持*连接字符串生成器对象*，允许使用强类型属性建立名称-值对。考虑以下对当前代码的更新：

```
var connectionStringBuilder = new SqlConnectionStringBuilder
{
    InitialCatalog = "AutoLot",
    DataSource = ".,5433",
    UserID = "sa",
    Password = "P@ssw0rd",
    ConnectTimeout = 30,
    Encrypt=false
};
connection.ConnectionString =
    connectionStringBuilder.ConnectionString;
```

在此迭代中，创建了`SqlConnectionStringBuilder`的实例，相应地设置属性，并使用`ConnectionString`属性获取内部字符串。另请注意，使用了该类型的默认构造函数。如果愿意，还可以通过传入现有连接字符串作为起点来创建数据提供程序的连接字符串生成器对象的实例（当从外部源动态读取这些值时，这很有帮助）。一旦用初始字符串数据填充了对象，就可以使用相关属性更改特定的名称-值对。

## 使用`Command`对象

现在更好地理解了连接对象的作用后，下一步是了解如何向相关数据库提交 SQL 查询。`SqlCommand`类型（派生自`DbCommand`）是 SQL 查询、表名或存储过程的面向对象表示。使用`CommandType`属性指定命令类型，该属性可以取`CommandType`枚举中的任何值，如下所示：

```
public enum CommandType
{
    StoredProcedure,
    TableDirect,
    Text // Default value.
}
```

创建命令对象时，可以将 SQL 查询作为构造函数参数或直接使用`CommandText`属性来建立。此外，创建命令对象时，需要指定要使用的连接。同样，可以将其作为构造函数参数或使用`Connection`属性来完成。考虑以下代码片段：

```
// Create command object via ctor args.
string sql =
```



##### 排版后的文本

```sql
SELECT i.id, m.Name as Make, i.Color, i.Petname
FROM Inventory i
INNER JOIN Makes m on m.Id = i.MakeId
```

`SqlCommand myCommand = new SqlCommand(sql, connection);`

```csharp
// Create another command object via properties.
SqlCommand testCommand = new SqlCommand();
testCommand.Connection = connection;
testCommand.CommandText = sql;
```

请注意，此时你实际上尚未将 SQL 查询提交到 `AutoLot` 数据库，而是为将来使用准备好了命令对象的状态。表 20-5 强调了 `DbCommand` 类型的一些其他成员。

**表 20-5.** `DbCommand` 类型的成员

| 成员 | 含义 |
|------|------|
| `CommandTimeout` | 获取或设置执行命令时等待终止尝试并生成错误的时间。默认值为 30 秒。 |
| `Connection` | 获取或设置此 `DbCommand` 实例使用的 `DbConnection`。 |
| `Parameters` | 获取用于参数化查询的 `DbParameter` 对象集合。 |
| `Cancel()` | 取消命令的执行。 |
| `ExecuteReader()` | 执行 SQL 查询并返回数据提供程序的 `DbDataReader` 对象，该对象提供对查询结果的只进、只读访问。 |
| `ExecuteNonQuery()` | 执行 SQL 非查询（例如，插入、更新、删除或创建表）。 |
| `ExecuteScalar()` | `ExecuteReader()` 方法的轻量级版本，专门为单例查询（例如，获取记录计数）而设计。 |
| `Prepare()` | 在数据源上创建命令的准备（或编译）版本。如你所知，*预准备查询*执行速度稍快，并且在需要多次执行相同查询（通常每次使用不同参数）时非常有用。 |

## 使用数据读取器

建立活动连接和 SQL 命令后，下一步是将查询提交到数据源。正如你可能猜到的，有多种方法可以做到这一点。`DbDataReader` 类型（实现了 `IDataReader`）是从数据存储中获取信息的最简单、最快的方法。回想一下，数据读取器表示一次返回一条记录的只进、只读数据流。因此，数据读取器仅在向底层数据存储提交 SQL 选择语句时有用。

当你需要快速遍历大量数据且不需要维护内存中的表示时，数据读取器非常有用。例如，如果你从表中请求 20,000 条记录以存储到文本文件中，将所有这些信息保存在 `DataSet` 中会相当消耗内存（因为 `DataSet` 会同时将整个查询结果保存在内存中）。

更好的方法是创建一个数据读取器，使其尽可能快地遍历每条记录。但请注意，数据读取器对象（与你稍后将检查的数据适配器对象不同）会保持与数据源的打开连接，直到你显式关闭连接。

你可以通过调用 `ExecuteReader()` 从命令对象获取数据读取器对象。数据读取器表示它从数据库读取的当前记录。数据读取器有一个索引器方法（例如，C# 中的 `[]` 语法），允许你访问当前记录中的列。你可以按名称或按从零开始的整数访问列。

以下数据读取器的用法利用了 `Read()` 方法来确定何时到达记录的末尾（使用 `false` 返回值）。对于从数据库读取的每条传入记录，你使用类型索引器打印每辆汽车的制造商、宠物名称和颜色。另请注意，在处理完记录后立即调用 `Close()`，这会释放连接对象。

```csharp
// Obtain a data reader via ExecuteReader().
using (SqlDataReader myDataReader = myCommand.ExecuteReader())
{
    // Loop over the results.
    while (myDataReader.Read())
    {
        // 处理每条记录
    }
}
```



`WriteLine($"-> Make: { myDataReader["Make"]}, PetName: { myDataReader["PetName"]}, Color: { myDataReader["Color"]}.");`

```
}

}

ReadLine();
```

在前面的代码片段中，你重载了数据读取器对象的索引器，使其可以接受一个`string`（代表列名）或一个`int`（代表列的序号位置）。因此，你可以通过以下更新来清理当前的读取器逻辑（并避免硬编码的字符串名称）（注意使用了`FieldCount`属性）：

```
while (myDataReader.Read())
{
    for (int i = 0; i < myDataReader.FieldCount; i++)
    {
        Console.Write(i != myDataReader.FieldCount - 1
            ? $"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)}, "
            : $"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)} ");
    }
    Console.WriteLine();
}
```

如果此时编译并运行项目，你应该会看到`AutoLot`数据库中`Inventory`表的所有汽车列表。

```
***** 数据读取器趣味示例 *****
***** 关于连接的详细信息 *****
数据库位置：.,5433
数据库名称：AutoLot
超时时间：30
连接状态：已打开

id = 1, Make = VW, Color = Black, Petname = Zippy
id = 2, Make = Ford, Color = Rust, Petname = Rusty
id = 3, Make = Saab, Color = Black, Petname = Mel
id = 4, Make = Yugo, Color = Yellow, Petname = Clunker
id = 5, Make = BMW, Color = Black, Petname = Bimmer
id = 6, Make = BMW, Color = Green, Petname = Hank
id = 7, Make = BMW, Color = Pink, Petname = Pinky
id = 8, Make = Pinto, Color = Black, Petname = Pete
id = 9, Make = Yugo, Color = Brown, Petname = Brownie
```

## 使用数据读取器获取多个结果集

数据读取器对象可以使用单个命令对象获取多个结果集。例如，如果你想从`Inventory`表中获取所有行，同时从`Customers`表中获取所有行，你可以使用分号分隔符指定两个 SQL `SELECT`语句，如下所示：

```
sql += ";Select * from Customers;";
```

> **注意：** 开头的分号并非笔误。当使用多个语句时，它们必须用分号分隔。由于初始语句末尾没有分号，因此在这里将其添加到第二个语句的开头。

获取数据读取器后，你可以使用`NextResult()`方法遍历每个结果集。请注意，你总是会自动获得第一个结果集。因此，如果你想读取每个表中的所有行，可以构建以下迭代结构：

```
do
{
    while (myDataReader.Read())
    {
        for (int i = 0; i < myDataReader.FieldCount; i++)
        {
            Console.Write(i != myDataReader.FieldCount - 1
                ? $"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)}, "
                : $"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)} ");
        }
        Console.WriteLine();
    }
    Console.WriteLine();
} while (myDataReader.NextResult());
```

至此，你应该对数据读取器对象所提供的功能有了更清晰的认识。请始终记住，数据读取器只能处理 SQL `Select`语句；你不能使用它们通过`Insert`、`Update`或`Delete`请求来修改现有的数据库表。修改现有数据库需要对命令对象进行进一步研究。

## 使用创建、更新和删除查询

`ExecuteReader()`方法提取一个数据读取器对象，该对象允许你以只进、只读的信息流方式检查 SQL `Select`语句的结果。然而，当你想要提交导致修改给定表（或任何其他非查询 SQL 语句，例如创建表或授予权限）的 SQL 语句时，你需要调用命令对象的`ExecuteNonQuery()`方法。此单一方法根据命令文本的格式执行插入、更新和删除操作。

> **注意：** 从技术上讲，*非查询*是指不返回结果集的 SQL 语句。因此，`Select`语句是查询，而`Insert`、`Update`和`Delete`语句则不是。鉴于此，`ExecuteNonQuery()`返回一个表示受影响行数的`int`，而不是一组新的记录。



