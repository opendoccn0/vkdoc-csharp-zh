# 企业级系统中的插件架构挑战

开发企业级系统面临诸多挑战；当开始涉足插件架构这一棘手领域时，这些挑战会进一步加剧。必须建立契约和接口、编写样板代码、处理并考虑异常情况。随着复杂度的提升，这确实是一项令人生畏的任务。整个工作可以归结为一个核心挑战：创建一个既不过度复杂、又能保持安全可用性并提供所需可扩展性的系统。本章将探讨动态语言运行时（DLR）和托管可扩展性框架（MEF），这两项技术均已集成到`.NET 4`中；我们对这些技术的介绍将帮助我们用更少的代码和更短的时间创建这样的系统。

## 托管可扩展性框架（MEF）

软件可重用性在开发者中堪称圣杯，这是一个崇高的目标，但在实际意义上已被证明极难实现。大量代码是为解决特定场景中的独特问题而编写的。托管可扩展性框架（MEF）并未聚焦于组件本身及其在何处可被重用，而是定义了一个以通用方式促进重用的系统，将具体实现细节留给开发者，使其能够根据特定情况实现组件。MEF 旨在优雅地解决开发可重用软件组件时遇到的诸多问题和挑战，并且它确实非常有效地做到了这一点。

### 手动方式

在`C#`中，完全可以在没有 MEF 等框架辅助的情况下创建灵活的插件架构；在基本层面上，至少需要完成以下任务：

- 定义插件和调用代码所遵循的接口（契约）
- 创建完全实现此接口的组件
- 在宿主应用程序中创建加载和执行插件组件的代码

毫无疑问，大部分工作和设计都集中在最后一点上；执行插件的系统可能会迅速变得非常复杂。程序集通过`.NET`的反射类加载，并由宿主应用程序根据组件本身的实现以及宿主应用程序提供的能力来执行。清单 4-1 详细展示了一个完整的示例`Forms`应用程序；该应用程序在指定目录中查找实现了`IPlugin`接口的插件。

此接口定义了一个名为`Calculate`的方法，该方法接受两个整数。

***清单 4-1.** 基本插件系统的完整实现*

```
using System;
using System.Reflection;
using System.Windows.Forms;

namespace pluginTest
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            Assembly objAssembly = Assembly.LoadFrom(Application.StartupPath + "/test.dll");
            IPlugin plugin = (IPlugin)ExamineAssembly(objAssembly, "IPlugin");
            double result = plugin.Calculate(1, 2);
        }

        /// <summary>
        /// Retrieves object metadata about a specified plugin
        /// </summary>
        /// <param name="objAssembly">the Assembly object to examine</param>
        /// <param name="interfaceName">the interface we expect to be defined</param>
        /// <returns>the plugin object</returns>
        public object ExamineAssembly(Assembly objAssembly, string interfaceName)
        {
            foreach(var objType in objAssembly.GetTypes())
            {
                if (!objType.IsPublic) continue;
                Assembly plugin;
                try
                {
                    plugin = Assembly.LoadFrom(objAssembly.Location);
                    return plugin.CreateInstance(objType.FullName);
                }
                catch(Exception ex)
                {
                    // error handling here...
                }
            }
            return null;
        }
    }
}
```

尽管功能可用，但它有些脆弱，并且没有为我们提供太多选择。它确实允许插件功能，但既不便于移植也不灵活。如果我们创建一个需要插件的新应用程序，就必须迁移这段代码并可能重新调整其用途。

### MEF 方式

虽然我们不可能完全避开列表中的前两个要求，但 MEF 在开放第三个要求方面做得非常出色，它提供了一种方式，让我们无需编写大量繁琐的样板代码即可在系统中包含插件。让我们创建一个示例控制台应用程序，看看 MEF 如何处理类似情况；我们将控制台应用程序命名为`MEFPluginTest`。

`System.ComponentModel.Composition.dll`文件是整个 MEF 操作的核心，因此我们首先要做的是在应用程序中添加对该文件的引用，如图 4-1 所示。

***图 4-1.** `System.ComponentModel.Composition`库默认包含在`.NET 4`中。*

### 从用法到实现

根据经验，我发现从实现反向设计代码是有益的。通过首先创建理想的用法，而不是支持它的底层管道，我们确保最常用于完成任务的代码是干净且可管理的。

在插件方面，这种方法具有更重要的意义：设计可重用组件是一项艰巨的任务，如果这些组件中使用的 API 笨拙或设计不良，任务会更加复杂。因此，出于本示例的目的，我们将创建一个名为`SharedLibrary`的新类库项目，用于存放我们的契约。

### 通过 MEF 公开库

可重用、模块化软件的基石之一是接口的使用。面向接口编程有效地解耦了软件组件，使开发者能够动态切换方法和实现。清单 4-2 展示了一个比较实例化类型的示例。

***清单 4-2.** 面向接口编程可在需求和软件变化时提供更好的灵活性*

```
// concrete implementation; tightly coupled
Administrator admin = new Administrator();

// coding to an interface; loosely coupled
IUser admin = new Administrator();
```

在这两种情况下，都创建了一个名为`admin`的新对象；第二种情况的区别在于，任何符合`IUser`类型接口要求的对象都被视为可接受。实际上，接口定义了实现类必须遵守的契约。从编码角度来看，这意味着你可以定义系统中特定用户必须拥有的公共属性和方法，然后在代码中基于`IUser`接口进行实例化。添加其他用户类型不需要你大量修改代码，从而缩短了维护和编码时间。

> **注意** 如果你热衷于使用`var`关键字（表示隐式类型变量），这可能会带来麻烦。考虑以下情况：
> 
> `var admin = new Administrator();`
> 
> `var`关键字将从右侧的声明推断类型，创建一条在功能上与前面示例中第一种情况完全相同的语句：
> 
> `Administrator admin = new Administrator();`
> 
> 因此，你必须显式地在赋值左侧使用接口声明，以便`C#`能够理解你想要使用它。

### 一个简单的插件契约

现在我们已经介绍了面向接口编程，可以创建一个用于描述简单插件的接口了。我们将使用此契约作为与 MEF 和应用程序通信的方式，告知它们存在已准备好加载并实现了特定方法和属性的库。



首先，在 `SharedLibrary` 项目中创建一个名为 `IPlugin` 的接口。清单 4-3 展示了该接口的代码。

***清单 4-3.** 简单插件接口*

```
namespace SharedLibrary
{
    public interface IPlugin
    {
        string MessageProperty { get; }
        string DiagnosticMessage();
        string DiagnosticParameters(int x, int y);
    }
}
```

虽然这个插件很简单，但它将向我们展示如何在 MEF 中通过属性以及方法（包括带参数的方法）进行通信。请注意，在这种情况下，我们不需要添加对 `System.ComponentModel.Composition` 库的引用；接口本身无需指定其应用方式。

### 实现插件

我们的接口已经创建好了；现在需要一个项目来包含该接口的实现代码。创建一个名为 `MEFTestLib` 的新类库，并添加一个名为 `Test` 的新类文件。你还需要为此项目添加对 `System.ComponentModel.Composition` 库的引用。清单 4-4 展示了一个 MEF 插件示例的实现。

***清单 4-4.** 在 Test.cs 中实现简单插件*

```
using System;
using System.Collections.Generic;
using System.ComponentModel.Composition;
using System.Linq;
using System.Text;
using SharedLibrary;

namespace MEFTestLib
{
    [Export(typeof(IPlugin))]
    public class Test : IPlugin
    {
        public string MessageProperty
        {
            get { return "MEFTestLib.Test : Message property successfully updated."; }
        }

        public string DiagnosticMessage()
        {
            return "MEFTestLib.Test.DiagnosticMessage() : Successfully called the DiagnosticMessage() method.";
        }

        public string DiagnosticParameters(int x, int y)
        {
            return "MEFTestLib.Test.DiagnosticParameters(int, int) : You passed " + x + " and " + y + ".";
        }
    }
}
```

这部分内容应该都很熟悉；`Test` 类实现了 `IPlugin` 接口并返回一些示例数据。值得注意的是类声明上方的 `Export` 属性，如清单 4-5 所示。

**清单 4-5.** *向 MEF 公开我们的类*

```
[Export(typeof(IPlugin))]
```

> **提示** 在此示例中，我们导出了整个类。你也可以根据需要仅公开某些属性或方法；MEF 在这方面非常灵活。在 CMS 中，我们假设整个类已被导出。

这正是我们针对接口进行编码的原因；`Export` 属性向 MEF 表明，我们希望将 `Test` 类公开给宿主应用程序，并且期望的类型是 `IPlugin`。调用代码将期望所有 `IPlugin` 类型的对象都被公开并可供使用，这意味着你可以创建多个实现 `IPlugin` 的库，并使它们无缝集成；这是 CMS 处理可嵌入性和可扩展性的核心。

> **警告** 在 MEF 中实现单个库与实现多个库是不同的。我的意思是，如果你有一个公共的库文件夹（我们稍后会创建），并在其中放置多个导出公共方法和属性的 DLL，那么你的调用代码必须考虑到可能存在多个可用库的情况。

这个要求稍后会变得更加清晰。

### 使用插件

现在，我们可以将注意力转回到之前创建的孤零零的 `MEFPluginTest` 控制台应用程序上。让我们向此项目添加一个名为 `PluginManager` 的类。清单 4-6 中的代码将完成与我们的库进行通信的实际工作。

> **提示** 请注意，在清单 4-6 中，我将 MEF 插件的预期位置定义为 `C:\MEFTestLibraries`；你显然可以自由选择任何你喜欢的位置。如果你选择了其他位置，并且正在跟随从 Apress 网站下载的源代码进行操作，请记得也要更新该代码中的这个位置。

***清单 4-6.** 控制台应用程序中的 PluginManager 类*

```
using System;
using System.ComponentModel.Composition;
using System.ComponentModel.Composition.Hosting;
using System.Collections.Generic;
using System.Reflection;
using System.Linq;
using System.Text;
using SharedLibrary;

namespace MEFPluginTest
{
    public class PluginManager
    {
        [Import(typeof(IPlugin))]
        public IPlugin TestPlugin { get; set; }

        public void ExecutePlugin()
        {
            try
            {
                var catalog = new AggregateCatalog();
                catalog.Catalogs.Add(new DirectoryCatalog(@"C:\MEFTestLibraries"));
                catalog.Catalogs.Add(new AssemblyCatalog(Assembly.GetExecutingAssembly()));
                var container = new CompositionContainer(catalog);
                container.ComposeParts(this);

                Console.WriteLine(TestPlugin.MessageProperty);
                Console.WriteLine(TestPlugin.DiagnosticMessage());
                // 请原谅这里使用了“魔数”...
                Console.WriteLine(TestPlugin.DiagnosticParameters(1, 2));
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
                Console.WriteLine(ex.InnerException);
            }
            Console.ReadLine();
        }
    }
}
```

创建了一个 `AggregateCatalog`，它包含一个 `DirectoryCatalog` 和一个 `AssemblyCatalog`（稍后会详细介绍）。定义了位置后，组合可用的部件，并使用不同的参数调用其部分方法。

请注意，宿主应用程序对插件和所需的连接了解最多；这正是我们期望的状态。我们的插件应该是“傻瓜式”的，只在需要时执行，并且对它们将在何时、何地以及如何使用一无所知。这是 CMS 中的一个核心概念。

现在，我们需要修改 `Program.cs` 文件来实例化我们的 `PluginManager` 类并执行插件，如清单 4-7 所示。

***清单 4-7.** 调用 PluginManager 类*

```
using System;

namespace MEFPluginTest
{
    class Program
    {
        static void Main(string[] args)
        {
            var pm = new PluginManager();
            pm.ExecutePlugin();
            Console.ReadLine();
        }
    }
}
```

继续生成应用程序（但先不要运行它）。应用程序成功编译后，将 `SamplePlugin.dll` 文件从 `/bin/Debug` 文件夹移动到 `C:\MEFTestLibraries`（或者如果你更新了代码，则移动到任何你偏好的位置）。一旦该 DLL 被移动到正确的位置，运行应用程序。

> **提示** 以这种方式开发 MEF 部件的一个省时技巧是使用 .NET 项目中可用的生成后事件。为类库选择 `属性` > `生成事件`，然后对生成后事件使用以下命令：`copy $(TargetDir)$(TargetFileName) C:\MEFTestLibraries\$(TargetFileName)`。这将在成功生成后自动将 DLL 文件移动到 `C:\MEFTestLibraries\`。

请记住，.NET 程序集无法从正在运行的 `AppDomain` 中卸载，因此如果你的宿主应用程序正在运行，你需要在尝试覆盖程序集之前停止它，否则你会看到一条指示生成后事件失败的消息。

如果你在共享网络环境中工作，当你尝试运行宿主应用程序时，可能会看到类似图 4-2 中的消息。

![Image 49](img/index-120_1.jpg)

***图 4-2.** 尝试从“不安全”位置加载程序集会生成异常。*

在默认安全设置下，.NET 会限制对位于网络共享上的程序集的访问。幸运的是，通过一个快速修复方法可以非常轻松地解决这个问题：向 `MEFPluginTest` 控制台应用程序添加一个新的 `App.config` 文件，并修改它使其包含以下内容。

***清单 4-8.** 修改 App.config 以支持加载不安全程序集*

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <runtime>
        <loadFromRemoteSources enabled="true"/>
    </runtime>
</configuration>
```



这会指示运行时允许加载远程位置的程序集。请注意，这可能会带来安全风险，并且仅当您需要访问位于网络或其他不受信任位置的程序集时才真正必要。在本地计算机上使用所有程序集运行此代码不应产生错误，也无需修改 `App.config`。

如果您之前收到过错误，这应该能解决该问题，并且您应该会看到如图 4-3 所示的输出。

![Image 50](img/index-121_1.jpg)

**图 4-3.** 我们的插件已通过 MEF 从主机应用程序成功调用。

### 目录与容器

那么，我们已经创建了一个定义插件的接口，创建了一个实现该接口并通过属性元数据向 MEF 公开方法和属性的插件，还创建了一个主机应用程序，它将加载导出我们所描述预期功能的程序集。这一切是如何运作的呢？

MEF 的核心构造之一就是目录，如清单 4-9 所示。目录告诉 MEF，我们期望导入和导出存在于特定位置。MEF 中有三种类型的目录：`AggregateCatalog`、`DirectoryCatalog` 和 `AssemblyCatalog`。

**清单 4-9.** 定义目录以告知 MEF 我们期望导出数据的位置

```
var catalog = new AggregateCatalog();
catalog.Catalogs.Add(new DirectoryCatalog(@"C:\MEFTestLibraries"));
catalog.Catalogs.Add(new AssemblyCatalog(Assembly.GetExecutingAssembly()));
```

`DirectoryCatalog` 表示我们期望 MEF 插件（用 MEF 术语来说即 *部件*）存在于特定目录中；`AssemblyCatalog` 表示部件应存在于特定的 .NET 程序集中；而 `AggregateCatalog` 则用于存储这些位置的组合。

关于 `DirectoryCatalog`，任何 .NET 可访问的位置都可以正常工作，但我发现在测试时，将库存储在一个公共位置是有益的；这就是我们在 `C:` 盘根目录下创建 `MEFTestLibraries` 文件夹的原因。

一旦确定了部件的位置（或多个位置），MEF 就可以检查这些位置并检索预期的导入类型。

整个操作的核心是 `CompositionContainer`，如清单 4-10 所示，它负责将所有内容连接起来。我们添加当前类的一个实例，以便正确连接所有库依赖项，最后调用 `ComposeParts`，此时我们便可以通过 MEF 访问我们的插件库。

**清单 4-10.** CompositionContainer 负责对象的连接和组合

```
var container = new CompositionContainer(catalog);
container.ComposeParts(this)
```

我认为，就开发一个相当高级的插件系统而言，六行 C# 代码的入门门槛非常低。我们能够将接口作为组件之间的主要桥梁（实际上，`SharedLibrary` 即使不完全是，也主要由 DTO 组成），并且在主机应用程序中没有任何具体的插件实例。事实上，我们唯一引用的就是 `SharedLibrary`；在编译时，`MEFPluginTest` 控制台应用程序甚至根本不知道 `SamplePlugin` 库的存在。这真的就是我们所有需要考虑的吗？

### 支持多个部件

之前我提到过，如果我们打算从单个位置导入多个 MEF 插件，则必须在主机应用程序中对此进行适配。

创建一个名为 `SamplePlugin2` 的新类库，并向其中添加一个名为 `Test` 的新类库。

接下来，添加对 `SharedLibrary` DLL 的引用，以便我们可以使用 `IPlugin` 接口。同时，添加对 `System.ComponentModel.Composition` 的引用，以便我们可以提供 MEF 元数据。清单 4-11 详细说明了 `SamplePlugin2` 中 `Test` 的代码。



**列表 4–11.** `SamplePlugin2` 库是 `IPlugin` 的一个实现，具有不同的输出

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.Composition;
using System.Linq;
using System.Text;
using SharedLibrary;

namespace MEFTestLib
{
    [Export(typeof(IPlugin))]
    public class Test : IPlugin
    {
        public string MessageProperty
        {
            get { return "来自第二个插件的完全不同的消息属性！"; }
        }

        public string DiagnosticMessage()
        {
            return "已在第二个插件中调用 DiagnosticMessage() 方法。";
        }

        public string DiagnosticParameters(int x, int y)
        {
            return "您传入了 " + x + " 和 " + y + "。这些数字的和是 " + (x + y) + "。";
        }
    }
}
```

![Image 51](img/index-123_1.jpg)

生成（但不要运行）解决方案；编译完成后，将 `SamplePlugin2.dll` 移动到 `C:\MEFTestLibraries` 文件夹（或您指定的位置）。现在，此文件夹中应有两个库，如图 4–4 所示。

**图 4–4.** 共享位置中现在有多个库。

现在您可以运行应用程序；您将看到图 4–5 中显示的相当不友好的消息。

![Image 52](img/index-124_1.jpg)

**图 4–5.** 多个插件暴露 MEF 导出导致当前设计出现问题。

**列表 4–12.** MEF 提供的不友好但信息丰富的错误消息

组合产生了 1 个组合问题。下面提供了严重级别为 `'error'` 的前几个问题。请查看 `Issues` 集合以获取更详细的信息。

`CM:TooManyExportsThatMatchConstraint : Error : 找到多个与约束 '(composableItem.ContractName == "SharedLibrary.IPlugin")' 匹配的导出。此合约的导入仅需要一个导出。`

问题出在哪里？问题可以追溯到我们在宿主应用程序中实际导入类的方式。我们（在未意识到的情况下）假设实际上只有一个且仅有一个插件类的实例。让我们看看列表 4–13，了解如何解决此问题。

**列表 4–13.** 设计中导入处理不当

```csharp
[Import(typeof(IPlugin))]
public IPlugin TestPlugin { get; set; }
```

此问题的具体解决方案实际上取决于插件的实现和用法。由于我们只是向屏幕显示一些测试信息，因此我们可以创建一个 `IPlugin` 对象的泛型列表，如列表 4–14 所示。

**列表 4–14.** 处理多个插件导入

```csharp
[Import(typeof(IPlugin))]
public List<IPlugin> TestPlugin { get; set; }
```

接下来，我们需要修改对插件的实际调用以使用列表；具体来说，我们需要枚举列表中的项并遍历它们，调用我们想要的方法或访问属性。列表 4–15 展示了如何遍历插件列表。

![Image 53](img/index-125_1.jpg)

**列表 4–15.** 遍历 `IPlugin` 对象列表

```csharp
foreach (var plugin in TestPlugin)
{
    Console.WriteLine(plugin.MessageProperty);
    Console.WriteLine(plugin.DiagnosticMessage());
    Console.WriteLine(plugin.DiagnosticParameters(1, 2));
    Console.WriteLine();
}
```

再次运行应用程序应表明我们已经处理了这种情况，并且输出按预期显示，如图 4–6 所示。

**图 4–6.** 问题已得到纠正，并且支持多个插件。

我在列表 4–16 中包含了宿主应用程序的完整代码，为方便起见，最近更新的行以粗体显示。

**列表 4–16.** 完整的应用程序宿主代码

```csharp
using System;
using System.ComponentModel.Composition;
using System.Collections.Generic;
using System.Reflection;
using System.Linq;
using System.Text;
using SharedLibrary;

namespace MEFPluginTest
{
    public class PluginManager
    {
        [Import(typeof(IPlugin))]
        public List<IPlugin> TestPlugin { get; set; }
    }
}
```



