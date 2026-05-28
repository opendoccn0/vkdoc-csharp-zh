# 使用实例化类型

要使用实例化类型，我们需要将其类型转换为已公开声明的类型。

我们将继续使用 `Implementations1.Implementation` 示例，并弄清楚如何实例化和操作实例化对象。但在讨论相关代码之前，我们需要先了解一个额外的编程特性：单例。

## 使用单例

`ConfigurationManager` 类是静态的，这意味着我们无法实例化该类。静态类、静态方法和静态数据成员共同构成了一个单一用途的类。要获得相同的效果，另一种方法是创建一个*单例*，其行为类似于静态类，但区别在于该类可以被实例化。使用单例方法的一个优势是，你可以拥有同一类型的多个单例。相比之下，静态类只能有一个。

打个比方：锁当然有钥匙，有时一把锁只有一把钥匙。那么，可以把这把唯一的钥匙想象成静态类。如果这把钥匙是用来打开金库的，你很可能只希望一个人拥有钥匙。但如果这把钥匙是你家房门的钥匙呢？你可能想复制多把钥匙，但你肯定想控制谁能拿到这些钥匙。所以，你可能只有一把家门钥匙，也可能有多把，但无论如何，你始终掌握着控制权。

家门钥匙的例子类似于单例的使用。你可能会争辩说，单例同样可以用来打开金库，因为我们可以创建一把唯一的钥匙。但单例的问题在于，如果源代码编写不当，我们可能会实例化出第二个或第三个单例实例。而如果使用静态类，源代码就无法实例化出第二个实例，从而强制遵循某种编程风格。

让我们将 `ConfigurationLoader` 类定义为单例，这包含两层含义：
- 创建一个名为 `Instance` 的属性，它引用 `ConfigurationLoader` 的单个实例。
- 将 `ConfigurationLoader` 定义为私有，这意味着只有 `ConfigurationLoader` 自身才能实例化 `ConfigurationLoader` 的实例。这确保了 `ConfigurationLoader` 的行为类似于静态类，因为使用者无法实例化该类型的实例。

以下是 `ConfigurationLoader` 的单例代码（位于 `Definitions` 程序集中）：

```csharp
static ConfigurationLoader _instance;

static ConfigurationLoader() {
    _instance = new ConfigurationLoader();
}

ConfigurationLoader() {
    _availableTypes = new Dictionary<string, ConfigurationInfo>();
}

public static ConfigurationLoader Instance {
    get {
        return _instance;
    }
}
```

单例属性 `Instance` 被声明为静态，允许通过 `ConfigurationLoader.Instance` 进行引用。该静态属性的实现必须引用一个静态数据成员，在本例中就是数据成员 `_instance`。而数据成员 `_instance` 则由静态构造函数 `static ConfigurationLoader()` 实例化。实例构造函数将实例化 `Dictionary _availableTypes`。注意，这里没有 `public` 作用域声明，这意味着它是私有声明。

## 使用实例化类型

现在我们已经介绍了单例方面，需要回到最初的问题：编写代码来动态实例化一个类型。以下代码用于实例化 `Impl1`：

```csharp
ConfigurationLoader.Instance.Load();
IDefinition definition =
    ConfigurationLoader.Instance.Instantiate<IDefinition>("Impl1");
Console.WriteLine(definition.TranslateWord("hello"));
```

> **注意：** 运行代码时可能会收到错误。如果出现错误，是因为程序集不在同一路径下，导致动态加载方法无法找到程序集。解决方法是将所有程序集复制到同一个文件夹中，然后运行代码。

第一行用于从配置文件中检索程序集和类型信息。

第二行用于实例化 `Impl1`，然后将 `Implementations1.Implementation` 类型转换为 `IDefinition` 类型。此转换能够成功，是因为 `IDefinition` 接口已由 `Implementations1.Implementation` 实现。赋值后的变量 `definition` 将引用一个有效的对象实例，该实例实现了 `IDefinition` 接口和 `TranslateWord()` 方法。

此时，我们需要退一步思考一下所发生的事情。我们在配置文件中定义了一个类型的位置。应用程序中的某些源代码在运行时读取了该配置文件，并存储了可用的类型。调用代码只知道抽象类型 `Impl1`，并且知道它实现了 `IDefinition` 接口。然后，利用涉及动态技术的 .NET 魔法，加载并实例化了该类型的程序集。

这个过程是独一无二的，因为管理员有能力更新应该实例化和调用哪个类型以及它的位置——而无需重新编译或更新基础设施。这种灵活性使得我们能够更简单地更新功能，而无需更新功能的调用者。

> **注意：** 动态更新功能的能力对应用程序的管理员是有益的。对开发人员来说好处甚微，因为开发人员已经将架构转换为使用组件。通常，开发人员将这种组件方法视为构建插件架构。

## 增强配置文件

配置文件的定义有点笨拙，因为所有可用的类型都存储在一个键/值对中。在配置文件中定义自定义项会更有用，如下所示：

```xml
<loader easyname="Impl1"
        typename="Implementations1.Implementation"
        assemblyname="Implementations1.dll" />
```

这种方法更可取，因为它更易于阅读和理解，从而减少了遇到错误的可能性。此外，由于各种标识符被拆分，我们不需要构建冗长的单行字符串。

> **注意：** 为简单起见，我们只使用一个动态类型，由 `<loader>` XML 元素表示。在完整的解决方案中，你会使用相同的方法——但使用不同的接口和类型。

如果你将示例 XML 添加到配置文件中并运行 .NET 应用程序，将会收到配置初始化失败的错误。这是因为 XML 节点 `<loader>` 不是标准配置项，因此需要自定义解析。当你需要自定义解析时，你需要告诉 .NET 配置基础设施要执行什么代码。以下是包含自定义处理标签的完整 .NET 配置文件：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="loader" type="Definitions.LoaderSection,Definitions" />
  </configSections>
  <appSettings>
    <add key="Assemblies"
         value="Impl1,Implementations1.Implementation,Implementations1.dll, Impl2,Implementations2.Implementation,Implementations2.dll" />
  </appSettings>
  <loader easyname="Impl1"
          typename="Implementations1.Implementation"
          assemblyname="Implementations1.dll" />
</configuration>
```

加粗部分代表了配置文件中的一个新部分，可以称之为“配置的配置”。`<configSections>` 部分内的任何 XML 节点都用于自定义配置解析基础设施。在示例中，XML 节点 `<section>`有两个属性，它们指明了配置基础设施在遇到特定 XML 节点时应执行的操作。`name`属性指定 XML 节点的名称，`type`属性引用一个将处理该 XML 节点的类型（`Definitions.LoaderSection`）和程序集（`Definitions`）。

我建议你退一步思考这里发生的事情。XML 节点 `<section>`使用动态加载的类型来配置配置处理器。这种方法表明，动态加载和执行代码片段并非高深莫测的技术，而是.NET 中开发组件的日常部分。

由于配置配置基础设施使用了与我们基础设施相同的技术，因此为配置基础设施实现功能也意味着要实现标准类型。在我们的代码中，`Implementations1.Implementation`类型实现了一个接口，而在配置基础设施中，我们需要子类化一个预定义的类。这两种方法都是可接受的，并且正如你将看到的，子类化预定义类型提供了一个特定的优势。

## 编组配置文件数据

# 在配置文件中使用自定义节点

当你想在配置文件中使用自定义节点时，你需要实现一个子类化`System.Configuration.ConfigurationSection`的类。自定义类的目的是将配置文件中的数据处理并结构化为用户可以操作的内容。换句话说，我们正在将数据从配置文件编组到.NET 环境。

.NET 基础设施通过提供类类型来帮助你实现编组例程，这些类类型允许你将 XML 属性或关键字与某个变量显式关联。

例如，假设你想将 XML 属性`easyname`与一个.NET 类型进行交叉引用。为此，你首先需要使用`ConfigurationProperty`类型定义该属性的性质和类型。

```csharp
_propEasyName = new ConfigurationProperty(
    "easyname", typeof(string),
    null, ConfigurationPropertyOptions.IsRequired);
```

此示例使用了`ConfigurationProperty`构造函数，该函数有四个参数：

*   `"easyname"`：标识将被交叉引用的 XML 属性标识符。
*   `typeof(string)`：标识属性的类型，也可以是`double`和`int`来表示数字。
*   `null`：如果属性不存在，则标识属性的默认值。
*   `ConfigurationPropertyOptions.IsRequired`：标识属性的某些特性；在此示例中，该属性是必需的。

> **注意** `ConfigurationProperty`有多个构造函数。更多信息，请查看 MSDN 文档（`http://msdn2.microsoft.com/en-us/library/system.configuration.configurationproperty.configurationproperty.aspx`）。

在定义了一个属性之后，我们需要将其与一个属性和基类`ConfigurationSection`进行交叉引用：

```csharp
[ConfigurationProperty("easyname", IsRequired = true)]
public string EasyName {
    get {
        return (string)base[_propEasyName];
    }
}
```

每当我们引用`EasyName`属性时，与该属性关联的特性会提供与配置文件的交叉引用。每当调用该属性时，基类索引器（其数据成员引用了`ConfigurationProperty`）会被调用，并将数据从配置文件编组到.NET 类型。

用于处理 XML 节点`<loader>`的完整实现如下所示（添加到`Definitions`程序集中）：

```csharp
using System.Configuration;

namespace Definitions
{
    public class LoaderSection : ConfigurationSection {
        static ConfigurationProperty _propEasyName;
        static ConfigurationProperty _propTypeName;
        static ConfigurationProperty _propAssemblyName;
        static ConfigurationPropertyCollection _properties;

        static LoaderSection() {
            _propEasyName = new ConfigurationProperty(
                "easyname", typeof(string),
                null, ConfigurationPropertyOptions.IsRequired);
            _propTypeName = new ConfigurationProperty(
                "typename", typeof(string),
                null, ConfigurationPropertyOptions.IsRequired);
            _propAssemblyName = new ConfigurationProperty(
                "assemblyname", typeof(string),
                null, ConfigurationPropertyOptions.IsRequired);
            _properties = new ConfigurationPropertyCollection();
            _properties.Add(_propEasyName);
            _properties.Add(_propTypeName);
            _properties.Add(_propAssemblyName);
        }

        [ConfigurationProperty("easyname", IsRequired = true)]
        public string EasyName {
            get {
                return (string)base[_propEasyName];
            }
        }

        [ConfigurationProperty("typename", IsRequired = true)]
        public string TypeName {
            get {
                return (string)base[_propTypeName];
            }
        }

        [ConfigurationProperty("assemblyname", IsRequired = true)]
        public string AssemblyName {
            get {
                return (string)base[_propAssemblyName];
            }
        }
    }
}
```

`LoaderSection`类完成两项工作：它告诉底层配置基础设施`LoaderSection`对什么感兴趣，并为配置数据提供一个易于使用的 API。第一项工作只能算是“锦上添花”，但第二项工作绝对至关重要。

数据结构的许多部分被声明为`static`，因为我们使用这些数据成员作为引用数据成员，以便在检索数据成员的值时更加容易。为了理解发生了什么，我们将考虑一个从配置文件中检索值的示例。

## 读取增强的配置文件

如你所见，`<configSections>`元素声明了一个自定义 XML 节点，当遇到该节点时，会实例化一个特定的类型——在此示例中实例化的是`LoaderSection`。

从自定义配置中检索值的过程如下：

*   配置基础设施读取各种特性，例如`[ConfigurationProperty("easyname", IsRequired=true)]`。
*   配置基础设施进行交叉引用，以确定存在哪些属性以及它们是否是必需的。将此步骤视为自定义配置信息所需的簿记工作。
*   配置基础设施等待应用程序代码调用`EasyName`、`TypeName`或`AssemblyName`属性。在各个属性的实现中，我们引用基类索引器（例如`LoaderSection.TypeName`中的`base[_propTypeName]`），然后通过属性描述符（声明为静态成员）检索配置项的值。

我们可以使用以下代码来读取自定义配置项（添加到`Definitions`程序集中）。此代码是替换先前声明的`Load()`功能的示例：

```csharp
public void Load() {
    LoaderSection loader =
        ConfigurationManager.GetSection("loader") as LoaderSection;
    if (loader != null) {
        _availableTypes.Add(loader.EasyName,
            new ConfigurationInfo {
                EasyName = loader.EasyName,
                TypeName = loader.TypeName,
                AssemblyName = loader.AssemblyName
            });
    }
}
```

这段代码与之前的`Load()`代码之间唯一的主要区别是`ConfigurationManager`引用。在之前的`Load()`实现中，我们假设所有配置设置都存储在`<appSettings>`部分中。这次，我们检索`<loader>`部分，该部分被定义为`LoaderSection`类型。我们仍然使用`_availableTypes`字典集合创建所有可用的类型，但不再需要解析和拆分各种缓冲区。

■**注意** 编写自己的配置节并非难事，但过程较为繁琐，因为你需要明确告知配置基础设施每个条目的含义以及如何使用它们。没有简单的捷径可走，因为配置基础设施需要知道哪些配置项需要处理以及如何处理。要实现包含多个条目的配置节，你需要按照这个简单示例所展示的方式，使用更多预定义的配置基础设施组件。更多信息请参阅 .NET 配置基础设施文档，网址为 `http://support.microsoft.com/kb/815786/`。

## 加载具有强名称的程序集

在上一节中，示例演示了动态加载技术，即显式指定程序集的位置，然后实例化该程序集中的类型。另一种实例化程序集的方式涉及使用类型的正式声明。

在 .NET 中，引用程序集有简单和复杂两种方式。这类似于识别一个人的简单方法和复杂方法。

识别我的简单方法是使用我的名字 Christian Gross，这在某种程度上是有效的。问题在于，这个星球上并非只有我一个 Christian Gross。精确找到我的方法是查看我的护照。护照方法可行，但它有一个又长又难记的丑陋数字。

程序集 `Implementations2.dll` 就像一个通用的程序集标识符，类似于“Christian Gross”。

以下是该程序集精确的 .NET 标识符：

`Implementations2, Version=1.0.0.0, Culture=neutral, PublicKeyToken=6bc4c8c27c08ba48`

这个标识符虽然很长，但它包含了我们需要知道的所有信息。它指定了名称为 `Implementations2`、版本号、区域（语言和国家的组合）以及一个固定签名的标识符。当区域定义为 `neutral` 时，表示只考虑语言，而不考虑国家特定的部分。例如，如果区域是 `en-CA`，使用 `neutral` 时，`CA` 部分将被忽略。

使用所有这些属性，我们可以唯一地标识一个程序集。这使我们能够加载特定版本的程序集，从而允许同时加载多个相似的程序集。

这种特定的引用方式允许我们根据版本和语言来使用组件。

额外的信息在默认创建的源代码文件 `AssemblyInfo.cs` 中指定。以下是 `Implementations2.dll` 的摘录。要查看 `AssemblyInfo.cs`，请展开项目的 `Properties` 节点，然后双击该文件名。

```csharp
[assembly: AssemblyTitle("Implementations2")]
[assembly: AssemblyDescription("")]
[assembly: AssemblyConfiguration("")]
[assembly: AssemblyCompany("devspace.com")]
[assembly: AssemblyProduct("Implementations2")]
[assembly: AssemblyCopyright("Copyright (c) devspace.com 2007")]
[assembly: AssemblyTrademark("")]
[assembly: AssemblyCulture("")]
[assembly: Guid("9b0a35bc-7170-4104-815b-b97b07a7d2ee")]

// 程序集的版本信息由以下四个值组成：
//
// 主版本
// 次版本
// 内部版本号
// 修订号
//
// 你可以指定所有值，也可以通过使用 '*' 来默认内部版本号和修订号
// 如下所示：
// [assembly: AssemblyVersion("1.0.*")]
[assembly: AssemblyVersion("1.0.0.0")]
[assembly: AssemblyFileVersion("1.0.0.0")]
```

请注意，所有程序集描述符都声明为 .NET 属性。加粗的属性引用了程序集的版本和区域。通过调整这些属性，我们可以调整加载哪个程序集，这将在接下来的“程序集版本控制”部分中详细说明。

要加载特定程序集，我们需要创建一个程序集名称，如下所示：`AssemblyName assemblyName = new AssemblyName(value);`

`Assembly assembly = Assembly.Load(assemblyName);`

`object obj = assembly.CreateInstance(info.TypeName);`

`value` 变量包含程序集的精确 .NET 标识符，并作为构造函数参数传递给 `AssemblyName`。生成的实例被传递给 `Assembly.Load()` 方法，该方法用于加载程序集。类型的实例化遵循与之前概述相同的顺序。

请注意，我们并未指明程序集的位置。默认位置是执行进程的本地工作目录和 GAC。

**注意：** 有关程序集加载的更多详细信息，请参阅 Don Box 与 Chris Sells 合著的 *Essential .NET Volume 1: The Common Language Runtime*（Addison-Wesley, 2002）。

## 将强命名程序集重新定位到 GAC

除了能够调整加载哪个程序集之外，使用精确程序集名称的另一个原因是从 GAC 加载程序集。当程序集被放置在 GAC 中时，它就拥有了全局共享访问权限。可以将 GAC 视为 .NET 环境中的 `Windows\System32` 文件夹。默认配置的精确位置是 `c:\windows\assembly`，如图 12-8 所示。

尽管 GAC 只是另一个文件夹，但你不应该像对待其他文件夹那样随意删除和添加程序集。要从 GAC 中删除文件，请使用上下文相关的“卸载”菜单项，如图 12-9 所示。

要将程序集添加到 GAC，请使用随 .NET SDK（而非 Visual C# Express）一起分发的 `gacutil` 实用程序。

以下命令行演示了如何将 Definitions 和 Implementations2 程序集添加到 GAC（假设 `implementations.dll` 和 `definitions.dll` 文件位于当前文件夹中）：

```cmd
gacutil /I definitions.dll
gacutil /I implementations2.dll
```

请记住添加 Definitions，因为 Implementations2 依赖于它。未能添加 Definitions 将导致 `gacutil` 报错。

![Image 58](img/index-357_1.png)

![Image 59](img/index-357_2.png)

**图 12-8.** *GAC 文件夹*

**图 12-9.** *从 GAC 中删除程序集*

## 组织动态代码

如果你打算将文件放入 GAC，在进行生产发布时，请不要使用本书中演示的技术。本书讨论的技术面向开发人员，且仅面向开发人员。这些技术是捷径，假设你知道依赖项是什么，并且清楚自己在做什么。出于分发目的，请使用 Microsoft Windows Installer 应用程序将文件安装到 GAC 中。

在 Visual C# Express 中编写动态代码是可能的，但该 IDE 在很多方面有所欠缺。更高级别的 Visual Studio 则面向动态编码。所有内容都需要保持井井有条。在 Visual C# Express 中，这种组织依赖于你正确地完成所有操作。在更高级别的 Visual Studio 中，大部分工作都是自动化的。

编写动态代码时，其理念是将组件的开发和组件的调用者分开并完全隔离。因此，你不应在同一个项目中开发这两部分。应创建单独的项目，并让它们与测试例程一起工作。然后在运行时组合功能，一切应该都能正常工作（前提是你已正确测试了代码）。

## 使用版本号

版本号提供了一种控制应用程序功能和健壮性的方法。在打包软件市场中，版本号的概念几乎已经消失。想想微软无版本号的操作系统版本：Windows 95、Windows 98、Windows 2000、Windows XP、Windows Vista 等等。

在开源软件中，版本号被广泛使用，并且被认为非常重要。是的，版本号看起来像彩票号码，但它们确实遵循一种约定。理解这种约定可以更容易地选择开源软件包。更重要的是，应用这种版本控制策略可以让你更容易地理解自己的程序集。

### 理解版本号

假设你想下载开源程序 Capivara（一个 Java 文件管理和同步程序）。你看到版本号 0.8.2。版本号包含三个部分：

- `主版本号`：示例中的`主版本号`是 0。如果软件尚未达到数字 1，则该版本被视为测试版。但通常，测试版标识并不意味着该版本不可用。更改`主版本号`表示功能发生了重大变化：在版本 1 中能用的功能在版本 2 中可能无法使用。一个例子是 Apache HTTPD 服务器项目，其中 1.*x* 和 2.*x* 系列是两个不同的实现。

- `次版本号`：示例中的`次版本号`是 8。它用于定义软件中的次要功能变更。更改`次版本号`（例如从 7 到 8）表示提供了新功能，但旧功能仍然受支持。变更也可能包括错误修复或补丁。

- `补丁号`：示例中的`补丁号`是 2。它用于定义软件的补丁版本，该版本仅包含错误修复或其他微小更改。这些更改不包括新功能，功能也没有变化。

当你尝试下载一个开源软件包时，通常会遇到多个版本。例如，你可能会看到版本号 4.23 和 4.29（测试版）。因为大多数人都想要最新最好的，他们可能会倾向于下载 4.29。但请记住，开源项目会提供多个版本。在这个例子中，你应该下载版本 4.23，因为 4.29 是一个测试版，可能能用也可能不能用。版本 4.23 被认为是稳定的，因此是可用的。

开源社区通常使用以下术语来描述软件发布：

- `稳定版`：可以在生产环境中使用且不应崩溃的版本。

- `不稳定版`：不应在生产环境中使用的版本，但可能可以运行，只是偶尔会崩溃。

- `每日构建版`：一切皆有可能的版本，意味着该版本可能能用也可能不能用。使用`每日构建版`是为了监控进度和检查特定问题。此类版本不面向消费者，仅面向开发人员。

- `Alpha 版`：用于演示构成软件未来版本概念的版本。然而，在`Alpha`版本中，今天可用的功能明天可能就消失了。

### 程序集版本控制

.NET 程序集版本号与开源软件包使用的版本号不同。以下是对程序集进行版本控制的示例：

```
[assembly: AssemblyVersion("1.1.0.0")]
[assembly: AssemblyFileVersion("1.1.0.0")]
```

属性`AssemblyVersion`和`AssemblyFileVersion`可以添加到程序集或应用程序中的任何位置。如果你使用的是 Visual C# Express，这些属性很可能被添加到文件`AssemblyInfo.cs`中。

文件的版本有四个重要部分（由小数点分隔）。从左到右依次是：`主版本号`、`次版本号`、内部版本号和修订号。内部版本号可以代表每日构建号，但这不是必需的。修订标识符可以代表一个随机数，但也不是必需的。对于我的程序集，我使用修订号 0，并将内部版本号视为`补丁号`。