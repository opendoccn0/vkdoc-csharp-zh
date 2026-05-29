# 排版后的文档

如果你查阅过 .NET Framework 4.7 SDK 文档，可能会注意到 `[Obsolete]` 属性的实际类名是 `ObsoleteAttribute`，而不是 `Obsolete`。按照命名约定，所有 .NET 属性（包括你可能自己创建的自定义属性）都以 `Attribute` 标记作为后缀。然而，为了简化应用属性的过程，C# 语言不要求你输入 `Attribute` 后缀。因此，以下 `HorseAndBuggy` 类型的迭代版本与之前的版本完全相同（只是多敲了几个键）：

```csharp
[SerializableAttribute]
[ObsoleteAttribute("Use another vehicle!")]
public class HorseAndBuggy
{
// ...
}
```

请注意，这是 C# 提供的一种便利。并非所有支持 .NET 的语言都支持这种简写属性语法。

## 为属性指定构造函数参数

请注意，`[Obsolete]` 属性能够接受看似构造函数参数的内容。如果你通过右键单击代码编辑器中的 `[Obsolete]` 属性并选择“转到定义”菜单选项来查看其正式定义，你会发现该类确实提供了一个接收 `System.String` 的构造函数。

```csharp
public sealed class ObsoleteAttribute : Attribute
{
    public ObsoleteAttribute(string message, bool error);
    public ObsoleteAttribute(string message);
    public ObsoleteAttribute();
    public bool IsError { get; }
    public string Message { get; }
}
```

需要理解的是，当你为属性提供构造函数参数时，该属性并不会立即分配内存，直到这些参数被另一个类型或外部工具反射。在属性级别定义的字符串数据只是作为元数据的一个片段存储在程序集中。

## Obsolete 属性的实际应用

现在 `HorseAndBuggy` 已被标记为过时，如果你尝试分配该类型的一个实例：

```csharp
static void Main(string[] args)
{
    HorseAndBuggy mule = new HorseAndBuggy();
}
```

你会发现提供的字符串数据会被提取并显示在 Visual Studio 的“错误列表”窗口中，以及当你将鼠标悬停在过时类型上时，也会显示在有问题的代码行上（参见图 15-4）。

![A340876_8_En_15_Fig4_HTML.jpg](img/A340876_8_En_15_Fig4_HTML.jpg)

图 15-4. 属性在起作用

在这种情况下，反射 `[Obsolete]` 属性的“其他软件”是 C# 编译器。理想情况下，此时你应该理解关于 .NET 属性的以下关键点：

- 属性是派生自 `System.Attribute` 的类。
- 属性会产生嵌入的元数据。
- 属性基本上是无用的，直到另一个代理对其执行反射。
- 在 C# 中，属性使用方括号来应用。

接下来，让我们探讨如何构建自己的自定义属性，以及如何构建一段自定义软件来反射嵌入的元数据。

### 源代码

你可以在 `Chapter 15` 子目录中找到 `ApplyingAttributes` 项目。

## 构建自定义属性

构建自定义属性的第一步是创建一个派生自 `System.Attribute` 的新类。为了与本书贯穿始终的汽车主题保持一致，假设你创建了一个名为 `AttributedCarLibrary` 的新 C# 类库项目。该程序集将定义一些车辆，每辆车都使用一个名为 `VehicleDescriptionAttribute` 的自定义属性来描述，如下所示：

```csharp
// A custom attribute.
public sealed class VehicleDescriptionAttribute : System.Attribute
{
    public string Description { get; set; }
    public VehicleDescriptionAttribute(string vehicalDescription) => Description = vehicalDescription;
    public VehicleDescriptionAttribute(){ }
}
```

如你所见，`VehicleDescriptionAttribute` 使用自动属性（`Description`）来维护一段字符串数据。除了该类派生自 `System.Attribute` 之外，这个类定义并没有什么独特之处。

> **注意**：出于安全原因，.NET 最佳实践建议将所有自定义属性设计为密封类。事实上，Visual Studio 提供了一个名为 `Attribute` 的代码片段，它会将一个派生自 `System.Attribute` 的新类转储到你的代码窗口中。有关使用代码片段的完整说明，请参见第 2 章；不过，请记住，你可以通过输入代码片段名称并按两次 Tab 键来展开任何代码片段。

### 应用自定义属性

鉴于 `VehicleDescriptionAttribute` 派生自 `System.Attribute`，你现在可以按照自己的意愿为车辆添加注解。为了测试，将以下类定义添加到你的新类库中：

```csharp
// Assign description using a "named property."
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

请注意，`Motorcycle` 的描述是使用一种称为“命名属性”的新属性中心语法来赋值的。在第一个 `[VehicleDescription]` 属性的构造函数中，你通过使用 `Description` 属性来设置底层字符串数据。如果该属性被外部代理反射，该值将被输入到 `Description` 属性中（命名属性语法仅在属性提供可写的 .NET 属性时才合法）。

相比之下，`HorseAndBuggy` 和 `Winnebago` 类型没有使用命名属性语法，而是通过自定义构造函数直接传递字符串数据。无论如何，一旦你编译了 `AttributedCarLibrary` 程序集，就可以使用 `ildasm.exe` 查看为你的类型注入的元数据描述。例如，图 15-5 显示了 `Winnebago` 类的嵌入描述，具体是 `ildasm.exe` 中 `beforefieldinit` 项内的数据。

![A340876_8_En_15_Fig5_HTML.jpg](img/A340876_8_En_15_Fig5_HTML.jpg)

图 15-5. 嵌入的车辆描述数据

### 限制属性使用范围

默认情况下，自定义属性可以应用于代码的几乎任何方面（方法、类、属性等）。因此，如果合理的话，你可以使用 `VehicleDescription` 来限定方法、属性或字段（以及其他内容）。

```csharp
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

在某些情况下，这正是你所需的行为。然而，在其他情况下，你可能希望构建一个只能应用于选定代码元素的自定义属性。如果你想限制自定义属性的作用范围，你需要在自定义属性的定义上应用 `[AttributeUsage]` 属性。`[AttributeUsage]` 属性允许你提供来自 `AttributeTargets` 枚举的任何值组合（通过 `OR` 运算），如下所示：

```
// This enumeration defines the possible targets of an attribute.
public enum AttributeTargets
{
All, Assembly, Class, Constructor,
Delegate, Enum, Event, Field, GenericParameter,
Interface, Method, Module, Parameter,
Property, ReturnValue, Struct
}
```

`[AttributeUsage]` 还允许你通过一个命名属性（`AllowMultiple`）来设置该特性是否可以在同一项上多次应用（默认值为 `false`）。同样，`[AttributeUsage]` 允许你通过 `Inherited` 命名属性来设定该特性是否应被派生类继承（默认值为 `true`）。

若要规定 `[VehicleDescription]` 特性只能在类或结构上应用一次，你可以按如下方式更新 `VehicleDescriptionAttribute` 的定义：

```
// 这次，我们使用 AttributeUsage 特性
// 来注解我们的自定义特性。
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Struct, Inherited = false)]
public sealed class VehicleDescriptionAttribute : System.Attribute
{
...
}
```

这样一来，如果开发者试图在类或结构之外的任何内容上应用 `[VehicleDescription]` 特性，就会收到编译时错误。

### 程序集级别特性

还可以使用 `[assembly:]` 标记将特性应用于给定程序集中的所有类型。例如，假设你想确保程序集中定义的每个公共类型的每个公共成员都符合 CLS 规范。

> **注意**
>
> 第 1 章提到了符合 CLS 规范的程序集的作用。回顾一下，符合 CLS 规范的程序集可以被所有 .NET 编程语言直接使用。如果你创建了公开非 CLS 兼容编程结构（如无符号数据或指针参数）的公共类型的公共成员，其他 .NET 语言可能无法使用你的功能。因此，如果你正在构建需要被多种 .NET 语言使用的 C# 代码库，检查 CLS 合规性是必须的。

为此，只需在任何 C# 源代码文件的顶部添加以下程序集级别特性。请注意，所有程序集或模块级别的特性都必须列在任何命名空间作用域之外！如果你要向项目中添加程序集或模块级别的特性，建议遵循以下文件布局：

```
// 首先列出 "using" 语句。
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
// 现在列出任何程序集或模块级别的特性。
// 强制此程序集中的所有公共类型符合 CLS 规范。
[assembly: CLSCompliant(true)]
// 现在，是你的命名空间和类型。
namespace AttributedCarLibrary
{
// 类型...
}
```

如果你现在添加一段不符合 CLS 规范的代码（例如公开的无符号数据）：

```
// ulong 类型与 CLS 不兼容。
public class Winnebago
{
public ulong notCompliant;
}
```

你会收到编译器警告。

### Visual Studio 的 AssemblyInfo.cs 文件

默认情况下，Visual Studio 项目会收到一个名为 `AssemblyInfo.cs` 的文件，可以通过展开解决方案资源管理器中的 Properties 图标来查看（见图 15-6）。

![A340876_8_En_15_Fig6_HTML.jpg](img/A340876_8_En_15_Fig6_HTML.jpg)

**图 15-6.** `AssemblyInfo.cs` 文件

这个文件是放置要在程序集级别应用的特性的便捷位置。你可能还记得第 14 章在检查 .NET 程序集时提到，清单包含程序集级别的元数据，其中大部分来自表 15-4 中所示的程序集级别特性。

**表 15-4.** 选定的程序集级别特性

| 特性 | 含义 |
| --- | --- |
| `[AssemblyCompany]` | 保存基本的公司信息 |
| `[AssemblyCopyright]` | 保存产品或程序集的任何版权信息 |
| `[AssemblyCulture]` | 提供程序集支持的区域性或语言信息 |
| `[AssemblyDescription]` | 保存构成程序集的产品或模块的友好描述 |
| `[AssemblyKeyFile]` | 指定包含用于对程序集进行签名的密钥对的文件名（即建立强名称） |
| `[AssemblyProduct]` | 提供产品信息 |
| `[AssemblyTrademark]` | 提供商标信息 |
| `[AssemblyVersion]` | 指定程序集的版本信息，格式为 `<主版本.次版本.生成号.修订号>` |

### 源代码

你可以在第 `15` 章的子目录中找到 `AttributedCarLibrary` 项目。

## 使用早期绑定反射特性

请记住，除非有其他软件反射其值，否则特性是毫无用处的。一旦发现某个给定的特性，该软件就可以采取任何必要的行动。现在，像任何应用程序一样，这个“其他软件”可以使用早期绑定或晚期绑定来发现自定义特性的存在。如果你想使用早期绑定，你需要客户端应用程序在编译时拥有所讨论的特性（本例中为 `VehicleDescriptionAttribute`）的定义。鉴于 `AttributedCarLibrary` 程序集已将此自定义特性定义为公共类，早期绑定是最佳选择。

为了说明反射自定义特性的过程，创建一个名为 `VehicleDescriptionAttributeReader` 的新 C# 控制台应用程序项目。接下来，添加对 `AttributedCarLibrary` 程序集的引用。最后，用以下代码更新你的初始 `*.cs` 文件：

```
// 使用早期绑定反射特性。
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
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
Console.WriteLine("-> {0}\n", v.Description);
}
}
}
```

`Type.GetCustomAttributes()` 方法返回一个对象数组，该数组表示应用于由 `Type` 表示的成员的所有特性（布尔参数控制搜索是否应沿继承链向上扩展）。一旦获得特性列表，就遍历每个 `VehicleDescriptionAttribute` 类，并打印通过 `Description` 属性获得的值。

### 源代码

你可以在第 `15` 章的子目录中找到 `VehicleDescriptionAttributeReader` 项目。

## 使用晚期绑定反射特性

前面的示例使用早期绑定来打印 `Winnebago` 类型的车辆描述数据。这是可能的，因为 `VehicleDescriptionAttribute` 类类型在 `AttributedCarLibrary` 程序集中被定义为公共成员。也可以使用动态加载和晚期绑定来反射特性。

创建一个名为 `VehicleDescriptionAttributeReaderLateBinding` 的新项目，并将 `AttributedCarLibrary.dll` 复制到项目的 `\bin\Debug` 目录。现在，按如下方式更新你的 `Program` 类：

```markdown
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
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
Assembly asm = Assembly.Load("AttributedCarLibrary");
// 获取 VehicleDescriptionAttribute 的类型信息。
Type vehicleDesc = asm.GetType("AttributedCarLibrary.VehicleDescriptionAttribute");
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
Console.WriteLine("-> {0}: {1}\n", t.Name, propDesc.GetValue(o, null));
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

如果你能跟上本章中的示例，这段代码应该（或多或少）是不言自明的。唯一值得注意的地方是使用了 `PropertyInfo.GetValue()` 方法，该方法用于触发属性的访问器。以下是当前示例的输出：

```
***** VehicleDescriptionAttribute 的值 *****
-> Motorcycle: My rocking Harley
-> HorseAndBuggy: The old gray mare, she ain't what she used to be...
-> Winnebago: A very long, slow, but feature-rich auto
```

你可以在第 15 章子目录中找到 `VehicleDescriptionAttributeReaderLateBinding` 项目。

### 正确看待反射、后期绑定和自定义属性

尽管你已经看到了大量关于这些技术的实际应用示例，但你可能仍然想知道在程序中何时使用反射、动态加载、后期绑定和自定义属性。可以肯定的是，这些主题在编程中看起来有点学术化（根据你的观点，这可能是好事也可能是坏事）。为了将这些主题映射到实际场景中，你需要一个可靠的示例。假设你正在一个编程团队中，该团队正在构建一个具有以下要求的应用程序：

- 产品必须能够通过使用额外的第三方工具进行扩展。

“可扩展”到底是什么意思？好吧，考虑一下 `Visual Studio IDE`。在开发此应用程序时，代码库中插入了各种“钩子”，以允许其他软件供应商将自定义模块“卡入”（或插入）到 IDE 中。显然，`Visual Studio` 开发团队无法设置对尚未开发的外部 `.NET` 程序集的引用（因此无法进行早期绑定），那么应用程序究竟如何提供所需的钩子呢？以下是解决此问题的一种可能方法：

1.  首先，可扩展的应用程序必须提供某种输入机制，以允许用户指定要插入的模块（例如对话框或命令行标志）。这需要动态加载。

2.  其次，可扩展的应用程序必须能够确定模块是否支持正确的功能（例如一组必需的接口）以插入到环境中。这需要反射。

3.  最后，可扩展的应用程序必须获取对所需基础设施（例如一组接口类型）的引用，并调用成员以触发底层功能。这可能需要后期绑定。

简而言之，如果可扩展的应用程序已预先编程以查询特定接口，它就能在运行时确定该类型是否可以被激活。一旦通过了此验证测试，所讨论的类型可能支持其他接口，这些接口为其功能提供了多态结构。这正是 `Visual Studio` 团队采用的方法，而且，无论你在想什么，这都一点也不难！

### 构建可扩展的应用程序

在接下来的章节中，我将带你完成一个示例，该示例演示了构建一个可以通过外部程序集功能进行增强的应用程序的过程。作为路线图，这个可扩展的应用程序包含以下程序集：

- `CommonSnappableTypes.dll`：此程序集包含每个插件对象将使用的类型定义，并将被 Windows 窗体应用程序直接引用。

- `CSharpSnapIn.dll`：一个用 C# 编写的插件，它利用了 `CommonSnappableTypes.dll` 中的类型。

- `VbSnapIn.dll`：一个用 Visual Basic 编写的插件，它利用了 `CommonSnappableTypes.dll` 中的类型。

- `MyExtendableApp.exe`：一个控制台应用程序，可以通过每个插件的功能进行扩展。

此应用程序将使用动态加载、反射和后期绑定来动态获取它事先不知道的程序集的功能。

> **注意**
>
> 你可能会想，“我的老板从未让我构建过控制台应用程序”，你可能是对的！用 C# 构建的面向用户的应用程序绝大多数是智能客户端（`WinForms` 或 `WPF`）或 Web（`ASP.NET Web Forms` 或 `ASP.NET MVC`）。我们使用控制台应用程序是为了让你（读者）能够专注于示例的具体概念，在本例中是动态加载、反射和后期绑定。在本书的后面部分，你将使用 `WPF` 和 `ASP.NET MVC` 探索真正的面向用户的应用程序。

### 构建多项目 `ExtendableApp` 解决方案

到目前为止，本书中的每个应用程序都是一个独立项目。这样做是为了保持示例的简单和专注。然而，在实际开发中，你通常需要同时处理多个项目。`Visual Studio` 正是为此而设计的，本示例将向你展示如何做到这一点。到目前为止你创建的所有项目也都包含一个包装该项目的解决方案。默认情况下，解决方案名称与第一个项目名称相同，但并非必须如此（而且大多数情况下不会相同）。

要创建 `ExtendableApp` 解决方案，请首先选择 **文件 ➤ 新建项目** 以加载“新建项目”对话框。选择 **类库**，并输入名称 `CommonSnappableTypes`。在单击 **确定** 之前，输入解决方案名称 `ExtendableApp`，如图 15-7 所示。

![A340876_8_En_15_Fig7_HTML.jpg](img/A340876_8_En_15_Fig7_HTML.jpg)

**图 15-7.** 创建 `CommonSnappableTypes` 项目和 `ExtendableApp` 解决方案

在本示例的其余部分，你将把其他项目添加到 `ExtendableApp` 解决方案中，学习如何添加项目引用、设置生成操作以及定义解决方案的启动项目。

#### 构建 `CommonSnappableTypes.dll`

删除默认的 `Class1.cs` 文件，并添加一个名为 `SnappableTypes.cs` 的新文件。`CommonSnappableTypes` 类库项目定义了两个类型，如下所示：

```csharp
namespace CommonSnappableTypes
{
public interface IAppFunctionality
{
void DoIt();
}
[AttributeUsage(AttributeTargets.Class)]
public sealed class CompanyInfoAttribute : System.Attribute
{
public string CompanyName { get; set; }
public string CompanyUrl { get; set; }
}
}
```

# 构建可扩展应用程序

`IAppFunctionality`接口为所有可被可扩展应用程序使用的插件提供了一个多态接口。鉴于本示例纯粹是说明性的，您只需提供一个名为`DoIt()`的方法。一个更真实的接口（或一组接口）可能允许对象生成脚本代码、将图像渲染到应用程序的工具箱中，或集成到宿主应用程序的主菜单中。

`CompanyInfoAttribute`类型是一个自定义特性，可以应用于任何希望被插入到容器中的类类型。从这个类的定义可以看出，`[CompanyInfo]`允许插件的开发者提供关于组件来源的一些基本信息。

### 向解决方案添加项目

接下来，您需要创建一个实现`IAppFunctionality`接口的类型。要向解决方案中添加另一个项目，请在解决方案资源管理器中右键单击`ExtendableApp`名称（或单击“文件” ➤ “添加” ➤ “新建项目”），然后选择“添加” ➤ “新建项目”，如图 15-8 所示。

![A340876_8_En_15_Fig8_HTML.jpg](img/A340876_8_En_15_Fig8_HTML.jpg)

图 15-8. 向解决方案添加另一个项目

现在出现的“添加新项目”对话框略有不同；如图 15-9 所示，解决方案选项不再存在。

![A340876_8_En_15_Fig9_HTML.jpg](img/A340876_8_En_15_Fig9_HTML.jpg)

图 15-9. 向现有解决方案添加项目时的“添加新项目”对话框

将类库项目命名为`CSharpSnapIn`，然后单击“确定”。

### 添加项目引用

此类库定义了一个名为`CSharpModule`的类类型。鉴于此类必须使用`CommonSnappableTypes`中定义的类型，您需要添加对`CommonSnappableTypes`项目（而非程序集）的引用。实际的引用确实指向编译后的程序集，但 Visual Studio 会为您处理。

要添加项目引用，首先在解决方案资源管理器中右键单击“引用”节点，然后选择“添加引用”。在引用管理器的左侧，选择“项目” ➤ “解决方案”。这将列出解决方案中的所有项目（目前只有一个），如图 15-10 所示。选择此项作为引用，然后单击“确定”。

![A340876_8_En_15_Fig10_HTML.jpg](img/A340876_8_En_15_Fig10_HTML.jpg)

图 15-10. 添加项目引用

### 构建 C#插件

现在引用已就位，请删除项目中的`Class1.cs`文件，添加一个名为`CSharpModule.cs`的新文件，并将代码更新为以下内容（确保添加了`CommonSnappableTypes`的`using`语句）：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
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

请注意，在支持`IAppFunctionality`接口时，我选择使用显式接口实现（参见第 9 章）。这不是必需的；然而，其思路是，系统中唯一需要直接与此接口类型交互的部分是宿主应用程序。通过显式实现此接口，`DoIt()`方法不会直接从`CSharpModule`类型中公开。

### 构建 Visual Basic 插件

现在，为了模拟偏好 Visual Basic 而非 C#的第三方供应商的角色，请添加一个新的 Visual Basic 类库（`VbSnapIn`），该库引用`CommonSnappableTypes`项目，就像之前的`CSharpSnapIn`项目一样。删除`Class1.vb`文件，并添加一个名为`VbSnapIn.vb`的新文件。

代码（同样）有意保持简单。

```
Imports CommonSnappableTypes

Public Class VbSnapIn
Implements IAppFunctionality
Public Sub DoIt() Implements CommonSnappableTypes.IAppFunctionality.DoIt
Console.WriteLine("You have just used the VB snap in!")
End Sub
End Class
```

请注意，在 Visual Basic 语法中应用特性需要使用尖括号（`< >`）而不是方括号（`[ ]`）。另外请注意，`Implements`关键字用于在给定的类或结构上实现接口类型。

### 设置启动项目

要添加的最后一个项目是一个新的 C#控制台应用程序（`MyExtendableApp`）。当解决方案中有多个项目时，需要告知 Visual Studio 在单击“运行”时应运行哪个项目（或多个项目；多项目启动将在本书后面介绍）。默认情况下，它是添加到解决方案中的第一个项目。您需要将`MyExtendableApp`项目设为第一个。

设置启动项目很简单。在解决方案资源管理器中右键单击`MyExtendableApp`项目，然后选择“设为启动项目”，如图 15-11 所示。

![A340876_8_En_15_Fig11_HTML.jpg](img/A340876_8_En_15_Fig11_HTML.jpg)

图 15-11. 设置启动项目

> **注意**：如果您右键单击的是`ExtendableApp`解决方案而不是其中一个项目，则显示的上下文菜单选项是“设置启动项目”。除了在单击“运行”时只执行一个项目外，您还可以设置多个项目同时执行。如果您的解决方案包含一个 Web API RESTful 服务项目和一个使用该服务的 Web 应用程序，这会很有帮助。要运行 Web 应用程序，RESTful 服务也必须启动。这将在后面的章节中演示。

### 设置项目生成顺序

将`MyExtendableApp`控制台应用程序添加到解决方案并将其设置为启动项目后，请添加对`CommonSnappableTypes`项目的引用以及对`System.Windows.Forms`库的引用，但不要添加对`CSharpSnapIn.dll`或`VbSnapIn.dll`项目的引用。

当 Visual Studio 收到运行解决方案的命令时，如果检测到任何更改，则会生成启动项目和所有被引用的项目；但是，任何未被引用的项目都不会被生成。这可以通过在“项目生成顺序”上下文菜单下设置项目依赖关系来更改。通过右键单击解决方案来访问此菜单，如图 15-12 所示。

![A340876_8_En_15_Fig12_HTML.jpg](img/A340876_8_En_15_Fig12_HTML.jpg)

图 15-12. 访问“项目生成顺序”上下文菜单

单击“依赖关系”选项卡，然后在下拉列表中选择`MyExtendableApp`。请注意，`CommonSnappableTypes`项目已被选中且复选框处于禁用状态。这是因为它是直接引用的。同时选中`CSharpSnapIn`和`VbSnapIn`项目的复选框，如图 15-13 所示。

![A340876_8_En_15_Fig13_HTML.jpg](img/A340876_8_En_15_Fig13_HTML.jpg)

图 15-13. 设置项目依赖关系

现在，每次生成`MyExtendableApp`项目时，`CSharpSnapIn`和`VbSnapIn`项目也会随之生成。

### 构建可扩展的控制台应用程序

现在所有基础设施设置已完成，是时候构建可扩展的应用程序了。请记住，此应用程序的整个目标是使用后期绑定和反射来确定由第三方供应商创建的独立二进制文件的“可插入性”。

将`System.Reflection`、`System.Windows.Forms`、`System.IO`和`CommonSnappableTypes`命名空间的`using`语句添加到`Program.cs`文件的顶部。接下来，添加`LoadSnapin()`方法。此方法创建“打开文件”对话框，提示用户选择一个文件，然后将选定的文件发送到`LoadExternalModule()`方法进行处理（假设它不是`CommonSnappableTypes.dll`程序集）。

# 第15章 反射与动态加载

```csharp
static void LoadSnapin()
{
    // 允许用户选择要加载的程序集。
    OpenFileDialog dlg = new OpenFileDialog
    {
        // 将初始目录设置为该项目所在的路径
        InitialDirectory = Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location),
        Filter = "程序集 (*.dll)|*.dll|所有文件 (*.*)|*.*",
        FilterIndex = 1
    };
    if (dlg.ShowDialog() != DialogResult.OK)
    {
        Console.WriteLine("用户在打开文件对话框中取消了操作。");
        return;
    }
    if (dlg.FileName.Contains("CommonSnappableTypes"))
        Console.WriteLine("CommonSnappableTypes 中没有管理单元！");
    else if (!LoadExternalModule(dlg.FileName))
        Console.WriteLine("没有类型实现 IAppFunctionality！");
}
```

`LoadExternalModule()`方法执行以下任务：
- 动态地将所选程序集加载到内存中
- 确定程序集是否包含任何实现`IAppFunctionality`的类型
- 使用后期绑定创建类型

如果找到实现`IAppFunctionality`的类型，则调用`DoIt()`方法，然后将其发送到`DisplayCompanyData()`方法，以从反射类型输出附加信息。

```csharp
private static bool LoadExternalModule(string path)
{
    bool foundSnapIn = false;
    Assembly theSnapInAsm = null;
    try
    {
        // 动态加载所选程序集。
        theSnapInAsm = Assembly.LoadFrom(path);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"加载管理单元时发生错误：{ex.Message}");
        return foundSnapIn;
    }
    // 获取程序集中所有兼容 IAppFunctionality 的类。
    var theClassTypes = from t in theSnapInAsm.GetTypes()
                        where t.IsClass && (t.GetInterface("IAppFunctionality") != null)
                        select t;
    // 现在，创建对象并调用 DoIt() 方法。
    foreach (Type t in theClassTypes)
    {
        foundSnapIn = true;
        // 使用后期绑定创建类型。
        IAppFunctionality itfApp = (IAppFunctionality)theSnapInAsm.CreateInstance(t.FullName, true);
        itfApp?.DoIt();
        //lstLoadedSnapIns.Items.Add(t.FullName);
        // 显示公司信息。
        DisplayCompanyData(t);
    }
    return foundSnapIn;
}
```

最后一项任务是显示由`[CompanyInfo]`属性提供的元数据。创建`DisplayCompanyData()`方法如下。请注意，此方法接受一个`System.Type`参数。

```csharp
private static void DisplayCompanyData(Type t)
{
    // 获取 [CompanyInfo] 数据。
    var compInfo = from ci in t.GetCustomAttributes(false) where (ci is CompanyInfoAttribute) select ci;
    // 显示数据。
    foreach (CompanyInfoAttribute c in compInfo)
    {
        Console.WriteLine($"关于 {c.CompanyName} 的更多信息可以在 {c.CompanyUrl} 找到");
    }
}
```

最后，将`Main()`方法更新为以下内容（注意在方法顶部添加的属性）：

```csharp
[STAThread]
static void Main(string[] args)
{
    Console.WriteLine("***** 欢迎使用 MyTypeViewer *****");
    do
    {
        Console.WriteLine("\n 是否要加载管理单元？[Y,N]");
        // 获取类型名称。
        string answer = Console.ReadLine();
        // 用户是否想退出？
        if (!answer.Equals("Y", StringComparison.OrdinalIgnoreCase))
        {
            break;
        }
        // 尝试显示类型。
        try
        {
            LoadSnapin();
        }
        catch (Exception ex)
        {
            Console.WriteLine("抱歉，找不到管理单元");
        }
    }
    while (true);
}
```

`STAThread`属性是打开文件对话框所必需的；所有 Windows GUI 应用程序都是单线程的（针对用户界面）。这将在后续章节中讨论。现在只需知道，要使用打开文件对话框，启动进程必须标记为 STA。

太棒了！示例应用程序到此结束。我希望你能看到本章介绍的主题在现实世界中非常有用，并且不仅限于工具构建者。

#### 源代码

你可以在`第 15 章`子目录中找到`ExtendableApp`解决方案。

### 总结

反射是健壮的面向对象环境中的一个有趣方面。在.NET 世界中，反射服务的关键在于`System.Type`类和`System.Reflection`命名空间。正如你所见，反射是在运行时将类型置于放大镜下，以了解给定项的谁、什么、哪里、何时、为什么以及如何的过程。

后期绑定是在没有事先了解成员具体名称的情况下创建类型实例并调用其成员的过程。后期绑定通常是动态加载的直接结果，动态加载允许你以编程方式将.NET 程序集加载到内存中。正如本章的可扩展应用程序示例所示，这是工具构建者和工具使用者都使用的强大技术。

本章还探讨了基于属性的编程的角色。当你用属性修饰类型时，结果是底层程序集元数据的增强。