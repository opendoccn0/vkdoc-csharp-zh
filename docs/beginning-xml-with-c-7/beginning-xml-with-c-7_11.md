# XML 序列化

现代应用程序很少在单台机器上运行。它们是分布式的，跨越不止一台机器。图 1-8 展示了一个跨越三台机器的简单分布式应用程序。

![A160895_2_En_1_Fig8_HTML.jpg](img/A160895_2_En_1_Fig8_HTML.jpg)

图 1-8.

一个简单的分布式应用程序

在这里，数据库和数据访问组件位于单独的服务器上。类似地，业务逻辑组件位于它们自己的服务器上，客户端应用程序通过网络访问这些组件。想象一下，客户端想要从数据库中获取一些数据以显示给最终用户。数据从数据访问组件从数据库中取出。但它将如何到达客户端呢？这就是序列化发挥作用的地方。



序列化是一个将数据写入某种介质的过程。在前面的示例中，介质是网络——但它也可以是文件或任何其他流。数据访问组件将序列化请求的数据，以便其能够到达客户端应用程序。然后客户端应用程序对其进行反序列化——即从介质中读取数据，并在对象或任何其他数据结构中重建数据。对于 XML 序列化，数据以 XML 格式进行序列化。XML 序列化被 Web 服务、WCF 服务和 Web API 广泛使用。

`XmlSerializer`和`DataContractSerializer`类可用于序列化和反序列化对象。

**Web 服务、WCF 服务和 Web API**

随着互联网的发展，分布式应用程序跨越了不同的地理位置。你可能有一台服务器位于美国，而客户端从印度与之通信。客户端和服务器很可能运行着两种完全不同的平台（例如 Windows 和 Unix）。在这种情况下，有必要在服务器和客户端之间建立一种标准的通信模式，以便通信能够通过互联网进行。这就是 Web 服务发挥作用的地方。

正式地说，Web 服务是一组可编程的 API，你可以通过使用行业标准协议（HTTP、XML 以及一种名为 SOAP 的基于 XML 的协议）通过网络调用它们。你可以将 Web 服务视为一个可通过 Web 调用的组件。

由于 Web 服务旨在服务于跨平台环境，它严重依赖于 XML。HTTP、XML 和 SOAP 构成了 Web 服务架构的支柱。Web 服务是行业标准，并且与 XML 一样，由 W3C 进行标准化。

再看一下图 1-8。假设所涉及的三台机器通过互联网（而非局域网）连接。这些组件现在将被替换为 Web 服务，并且它们将执行与之前组件相同的工作。在这种情况下，客户端将调用驻留在业务逻辑服务器上的 Web 服务，该服务又调用驻留在数据库服务器上的 Web 服务。请求的数据以 XML 格式（SOAP）发送回客户端。无论客户端是 Windows 桌面应用程序、Java 应用程序还是 Web 应用程序，这都无关紧要。很强大，不是吗？你将在后续章节中探索 Web 服务。

尽管 Web 服务很强大，但它们也有自身的局限性。特别是，由于基于 XML 的协议冗长导致数据庞大，使得 Web 服务变得沉重。这就是为什么开发了新的框架来构建服务。值得注意的是，Windows Communication Foundation (WCF) 和 Web API 如今被广泛用于构建服务。WCF 是一个用于构建服务的通用框架，而 Web API 是一个用于构建 RESTful（表述性状态转移）服务的框架。这两个框架——WCF 和 Web API——都可以处理 XML 数据。你将在后续章节中学习如何操作。

**XML 文档**

每个人都知道编写良好文档的代码的重要性。然而，这项重要任务往往没有得到应有的重视。原因之一是开发人员留下的注释在创建程序文档或帮助文件时没有被正确捕获。C#以及 Visual Basic 支持一种基于 XML 的特殊注释语法。这些 XML 注释稍后可以转换为 HTML 文档。为了让你了解其工作原理，请参见清单 1-5 中所示的 C#代码。

```
/// <summary>
/// 这是起点。
/// </summary>
/// <param name="args">此参数接收命令行参数。</param>
static void Main(string[] args)
{
}
清单 1-5. XML 注释语法
```

如你所见，XML 注释语法使用三个斜杠（`///`）。诸如`<summary>`和`<parameter>`之类的标签是内置标签，我将在后续章节中详细介绍它们。要从此代码生成 XML 文档，你需要查看项目属性，如图 1-9 所示。

![A160895_2_En_1_Fig9_HTML.jpg](img/A160895_2_En_1_Fig9_HTML.jpg)

图 1-9. 为 XML 文档配置项目

注意标题为“XML 文档文件”的复选框。选中此复选框并指定输出路径后，编译器会生成一个 XML 文件，如清单 1-6 所示。

```
<成员名称="M:Program.Main(System.String[])">
    <摘要>
        这是起点。
    </摘要>
    <参数名称="args">
        此参数接收命令行参数。
    </参数>
</成员>
清单 1-6. 生成的 XML 注释
```

你现在可以将可扩展样式表语言（XSL）样式表应用于上述 XML 文件，以从中获取 HTML 文档。你也可以使用利用此 XML 生成复杂帮助文件的第三方工具。

**XAML 标记**

XAML（可扩展应用程序标记语言）是一种特殊的 XML 词汇表，用于定义用户界面。例如，WPF 应用程序使用 XAML 来定义其用户界面。XAML 标记通常位于扩展名为`.xaml`的文件中。负责应用程序运行（例如事件处理程序和方法等运行时逻辑）的代码则存放在 C#类中。

XAML 标记是一种 XML 标记，因此遵循 XML 语法的所有规则。你可以在任何 XML/文本编辑器中创建/编辑 XAML 标记，但 Visual Studio 提供了丰富的编辑器来处理它。

**SQL Server XML 功能**

SQL Server 是当今最强大的数据库引擎之一。而且，它来自.NET Framework 的创建者。自然，你可以期待该产品对 XML 的良好支持。

SQL Server 为`SELECT`语句提供了一些扩展，例如`FOR XML`、`AUTO`、`EXPLICIT`、`PATH`和`RAW`，这些扩展以 XML 形式返回请求的数据。这些查询返回的 XML 数据可以使用`SqlCommand`对象的`ExecuteXmlReader()`方法进行检索。此外，微软发布了一组名为 SQLXML 的托管类，这些类有助于以 XML 格式从 SQL Server 数据库读取、处理和更新数据。最后，SQL Server 提供了`xml`数据类型来存储 XML 数据。我将在第 11 章中详细介绍这些功能。

**使用 Visual Studio**

在本书的其余部分，你将使用 Visual Studio 2017 来开发各种应用程序。因此，快速说明如何使用 Visual Studio 开发 Windows 和 Web 应用程序是值得的。请注意，本节并非旨在让你详细了解 Visual Studio。对这些主题的详细讨论超出了本书的范围。我将把讨论限制在你稍后构建各种示例时所需的功能上。

**注意**

尽管本书中的示例是使用 Visual Studio 2017 专业版开发的，但对于大多数示例，你也可以使用 Visual Studio 2017 社区版。你可以从[`https://www.visualstudio.com`](https://www.visualstudio.com)下载 Visual Studio 2017 社区版。

**创建 Windows Forms 应用程序**

在本节中，你将学习如何使用 Visual Studio 创建 Windows Forms 应用程序。要开始创建此类应用程序，请从菜单栏中选择“文件” ➤ “新建” ➤ “项目”。这将打开“新建项目”对话框，如图 1-10 所示。

![A160895_2_En_1_Fig10_HTML.jpg](img/A160895_2_En_1_Fig10_HTML.jpg)

图 1-10. 在 Visual Studio 中创建 Windows Forms 应用程序

**注意**



.NET Framework 允许你使用 Windows Forms 和 Windows Presentation Foundation 构建 Windows 桌面应用程序。在本书中，我们使用 Windows Forms 构建大部分示例，因为使用 Windows Forms 开发应用程序相当简单，而且不需要了解任何其他技术，例如 WPF 和 XAML（以及相关的 Visual Studio 设计器）。使用 Windows Forms 将使我们能够专注于本书的主题，即 .NET Framework 的 XML 功能。

在“已安装的模板”下，选择“Visual C#”。这将显示所有适用于 C# 的项目模板。现在，从模板中选择“Windows Forms 应用”。将项目名称键入为 `HelloWindowsWorld`。同时，在磁盘上选择一个合适的位置来存储项目文件。如果需要，你还可以为 Visual Studio 解决方案文件指定一个解决方案名称。最后，单击“确定”按钮创建项目。

你的 Visual Studio IDE 应该类似于图 1-11。

![A160895_2_En_1_Fig11_HTML.jpg](img/A160895_2_En_1_Fig11_HTML.jpg)

图 1-11. 在 Visual Studio IDE 中新创建的 Windows 应用程序

该项目包含一个 Windows 窗体。你可以将控件从工具箱拖放到窗体上，并处理它们的事件。为了说明如何操作，将一个 `Button` 控件拖放到窗体上。通过“视图”菜单（或按 F4）打开“属性”窗口，并将其 `Text` 属性设置为 `Click Me`。你的窗体现在应该类似于图 1-12。

![A160895_2_En_1_Fig12_HTML.jpg](img/A160895_2_En_1_Fig12_HTML.jpg)

图 1-12. 带有 `Button` 控件的 Windows 窗体

双击 `Click Me` 按钮进入其 `Click` 事件处理程序。键入清单 1-7 中所示的代码。

```
private void button1_Click(object sender, EventArgs e)
{
MessageBox.Show("Hello from Windows Forms");
}
清单 1-7. 按钮控件的 Click 事件处理程序
```

该代码展示了 `Button` 控件的 `Click` 事件处理程序。请仔细注意事件处理程序的签名。事件处理程序的第一个参数提供了引发事件的控件（或一般对象）的引用。第二个参数（通常称为事件参数）提供有关事件的更多信息（如果有的话）。第二个参数可以是 `EventArgs` 类的直接实例，也可以是继承自 `EventArgs` 类的任何其他类的实例。

**注意**

你可能想知道为什么需要 `sender` 参数。在 .NET Framework 中，一个方法可以作为多个控件的事件处理程序。例如，你可以通过只编写一个事件处理函数来处理两个 `Button` 控件的 `Click` 事件。在这种情况下，`sender` 参数可用于识别引发事件的控件。

当你双击一个控件时，Visual Studio 会自动带你进入其默认事件处理程序。但是，你可以通过使用“属性”窗口手动连接各种事件及其处理程序。图 1-13 展示了如何操作。

![A160895_2_En_1_Fig13_HTML.jpg](img/A160895_2_En_1_Fig13_HTML.jpg)

图 1-13. 手动连接事件及其处理程序

在事件处理程序内部，我们使用了 `MessageBox` 类来显示一个消息框。`MessageBox` 类的 `Show()` 方法有许多重载。我们使用了接受要显示给用户的消息的那个重载。

现在，使用“生成”菜单编译应用程序。编译应用程序将创建一个可执行的 .NET 程序集。虽然你可以直接运行 `.exe` 文件，但你可能更倾向于通过 Visual Studio IDE 运行应用程序，以便在需要时进行调试。要运行应用程序，请从菜单中选择“调试”➤“开始调试”（或按 F5）。图 1-14 显示了应用程序的一个示例运行。

![A160895_2_En_1_Fig14_HTML.jpg](img/A160895_2_En_1_Fig14_HTML.jpg)

图 1-14. 应用程序的示例运行

## 创建类库

Windows Forms 应用类型的项目输出一个 `.exe` 程序集。通常，此类应用程序向用户呈现某种类型的用户界面。然而，有时你需要编写功能代码并创建一个组件。此类组件以动态链接库（`.dll` 文件）的形式存在，并且通常不包含任何表示逻辑。要使用 Visual Studio 创建动态链接库，你需要创建一个类库类型的项目。

为了学习如何创建和使用类库，你将创建一个类库项目。生成的程序集将由你在上一节中开发的 Windows Forms 应用程序使用。

再次从菜单中选择“文件”➤“新建”➤“项目”，打开“新建项目”对话框，如图 1-15 所示。

![A160895_2_En_1_Fig15_HTML.jpg](img/A160895_2_En_1_Fig15_HTML.jpg)

图 1-15. 添加类库项目

这次选择“类库”项目模板，并将名称键入为 `HelloWorldLib`。在对话框底部，有一个组合框，允许你将新解决方案添加到现有解决方案中。确保在此组合框中选择“添加到解决方案”。最后，单击“确定”按钮。你的解决方案资源管理器现在应该类似于图 1-16。

![A160895_2_En_1_Fig16_HTML.jpg](img/A160895_2_En_1_Fig16_HTML.jpg)

图 1-16. 添加类库项目后的 Visual Studio IDE

默认情况下，类库包含一个类。当然，如果需要，你可以在后续阶段添加更多类。现在，在类库中添加一个名为 `HelloWorld()` 的方法。该方法如清单 1-8 所示。

```
public string HelloWorld()
{
return "Hello from Windows Forms";
}
清单 1-8. HelloWorld() 方法
```

该方法只是向调用者返回一个字符串。一旦我们按照前面概述的方式编译了类库，我们的类库就可以在另一个应用程序中使用了。

从菜单中选择“项目”➤“添加引用”（确保你位于 `HelloWindowsWorld` 项目中），打开“添加引用”对话框（见图 1-17）。

![A160895_2_En_1_Fig17_HTML.jpg](img/A160895_2_En_1_Fig17_HTML.jpg)

图 1-17. 通过“添加引用”对话框添加引用

此对话框左侧包含几个节点。“程序集”和“COM”选项分别用于添加对内置 .NET Framework 程序集和 COM 组件的引用。“项目”选项用于添加对同一解决方案中另一个项目的引用。“浏览”选项可用于添加对位于你机器上某处的程序集的引用。在我们的示例中，你需要从“项目”选项添加对 `HelloWorldLib` 程序集的引用。

现在，更改 Windows Forms 应用程序的代码，如清单 1-9 所示。

```
using System;
using System.Windows.Forms;
using HelloWorldLib;
namespace HelloWindowsWorld
{
public partial class Form1 : Form
{
public Form1()
{
InitializeComponent();
}
private void button1_Click(object sender, EventArgs e)
{
Class1 obj = new Class1();
MessageBox.Show(obj.HelloWorld());
}
}
}
清单 1-9. 修改后的 Windows Forms 应用程序代码

注意以粗体标记的代码。该代码借助 `using` 语句导入了 `HelloWorldLib` 命名空间。在 `Click` 事件处理程序中，创建了来自 `HelloWorldLib` 项目的 `Class1` 对象。然后在该实例上调用 `HelloWorld()`，并将其提供给 `MessageBox` 类的 `Show()` 方法。

如果你在修改代码后（如清单 1-9 所示）运行应用程序，应该会得到与之前相同的结果。

**注意**



您将在第 9、10 和 12 章中了解更多关于网站和服务类型项目的内容。

## 摘要

`XML` 是用于在异构系统中表示、交换和传输数据的最广泛使用的标准之一。`XML` 技术家族的所有成员（`XML`、`XML Schema`、`XPath` 和 `XSLT`）都是行业标准，因此得到了所有软件厂商的广泛支持。借助这些标准，开发跨平台应用程序变得容易。

微软在开发 `.NET Framework` 时充分利用了 `XML` 的全部潜力。`System.Xml` 和 `System.Xml.Linq` 命名空间以及多个子命名空间提供了数十个类，允许您读取、写入和修改 `XML` 文档。`.NET Framework` 应用程序的配置文件专门使用 `XML` 标记。诸如 Web 服务、`WCF` 和 `Web API` 等服务开发框架也使用 `XML`。`C#` 语言支持 `XML` 注释，您可以使用它为应用程序生成 `XML` 文档。`.NET Framework` 还允许您轻松利用 `SQL Server` 的 `XML` 相关功能。

## 2. 使用文档对象模型操作 XML 文档

第 1 章讨论了各种类型的解析器——基于树的解析器、基于事件的解析器和拉模型解析器。您还了解到文档对象模型（`DOM`）是一组用于操作 `XML` 文档的 API。为此，本章涵盖了 `.NET Framework` 的 `DOM` 类提供的所有基本功能。具体来说，本章涵盖以下主题：

*   与 `DOM` 相关的 `System.Xml` 类
*   了解何时使用 `DOM`
*   使用 `DOM` 读取 `XML` 文档
*   使用 `DOM` 写入 `XML` 文档
*   处理空白和命名空间
*   处理 `XmlDocument` 类的事件

### 使用 DOM 解析器

`System.Xml` 命名空间提供了一组类，这些类共同允许对 `XML` 文档进行 `DOM` 操作。在 `.NET Framework` 中，`DOM` 操作的核心是一个名为 `XmlDocument` 的类。这个类是 `.NET Framework` 的 `DOM` 解析器。与任何其他 `DOM` 解析器一样，`XmlDocument` 将您的 `XML` 文档视为一棵树。它加载 `XML` 文档并在内存中构建其树形表示（由元素、属性、注释等组成）。

例如，请考虑清单 2-1。

```
<employees>
  <employee ID="1">
    <name>Nancy Davolio</name>
    <email>nancy@localhost</email>
  </employee>
  <employee ID="2">
    <name>Steven Buchanan</name>
    <email>steven@localhost</email>
  </employee>
</employees>
清单 2-1. 典型 XML 文档的组成部分
```

上述 `XML` 文档由表 2-1 中列出的部分组成。

**表 2-1. XML 文档的组成部分**

| 部分名称 | 部分类型 |
| --- | --- |
| `<?xml ...?>` | 处理指令 |
| `customers` | 文档元素或根节点 |
| `customer` | 元素 |
| `ID` | `<customer>` 元素的属性 |
| `name` | `<customer>` 元素的子元素 |
| `email` | `<customer>` 元素的子元素 |
| `comments` | `<customer>` 元素的子元素 |

除了上表所示的内容外，`<name>`、`<email>` 和 `<comments>` 元素包含的文本值称为文本节点。

上述文档由 `DOM` 解析器作为一棵树加载到内存中，类似于图 2-1。

![A160895_2_En_2_Fig1_HTML.jpg](img/A160895_2_En_2_Fig1_HTML.jpg)

**图 2-1. XML 文档的树形表示**

上图中的每个部分实际上都是一个节点。在 `.NET` 中，节点由一个名为 `XmlNode` 的抽象类表示。即使是文本值和属性也是节点。当然，它们的处理方式与其他节点不同。

表 2-1 中提到的每个部分都由一个类表示，每个类在表 2-2 中进行了描述。

**表 2-2. XML DOM 类**

| XML 文档部分 | 表示该部分的类 |
| --- | --- |
| 文档元素 | `XmlElement` |
| 处理指令 | `XmlProcessingInstruction` |
| 元素 | `XmlElement` |
| 属性 | `XmlAttribute` |
| 文本值 | `XmlText` |
| 节点 | `XmlNode` |

表 2-2 中的所有类都直接或间接继承自一个抽象基类 `XmlNode`。在使用 `XmlDocument` 类时，您经常会用到表 2-2 中的一个或多个类。

### 了解何时使用 DOM

在您继续使用 `DOM` 访问 `XML` 文档之前，您应该了解 `DOM` 最适合哪些领域，以及应避免使用它的领域。

是否使用 `DOM` 的决定由以下核心因素决定：

*   **读/写访问**：`DOM` 允许您读取和写入 `XML` 文档。但您真的需要更改底层文档吗？
*   **内存占用**：`DOM` 将整个文档加载到内存中。自然，`DOM` 的内存占用更大。您的文档是否很大，例如超过 100MB？
*   **访问类型**：`DOM` 允许您随机访问任何节点。这是可能的，因为整个文档树都在内存中可用。您需要这样的访问吗？还是顺序访问就足够了？

对上述问题的回答将帮助您决定是否使用 `DOM`。总结一下，`DOM` 最适合以下场景：

*   您想要修改 `XML` 文档，即只读访问不够用。
*   您想要随机访问各种节点，即顺序访问不够用。
*   您想要处理小尺寸的文档。
*   内存占用不是限制因素。

### 示例 XML 文档

在本章中，我们将使用一个位于磁盘上、名为 `Employees.xml` 的 `XML` 文档。`Employees.xml` 文件如清单 2-2 所示。

```
<employees>
  <employee employeeid="1">
    <firstname>Nancy</firstname>
    <lastname>Davolio</lastname>
    <homephone>(206) 555-9857</homephone>
    <notes><![CDATA[Education includes a BA in psychology from Colorado State University.]]></notes>
  </employee>
  <employee employeeid="2">
    <firstname>Andrew</firstname>
    <lastname>Fuller</lastname>
    <homephone>(206) 555-9482</homephone>
    <notes><![CDATA[Andrew received his BTS commercial degree and a Ph.D. in international marketing.]]></notes>
  </employee>
  <employee employeeid="3">
    <firstname>Janet</firstname>
    <lastname>Leverling</lastname>
    <homephone>(206) 555-3412</homephone>
    <notes><![CDATA[Janet has a BS degree in chemistry from Boston College.]]></notes>
  </employee>
</employees>
清单 2-2. 示例 XML 文档
```

这个 `XML` 文档代表一个员工列表。`<employees>` 元素构成文档元素，并包含三个 `<employee>` 子元素。`<employee>` 元素有一个名为 `employeeid` 的属性以及四个子元素：`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`。`<notes>` 元素包含存储为 `CDATA` 的描述性数据。

**注意**

您可能已经猜到，`Employees.xml` 文件基于 Northwind 数据库的 `Employees` 表——这是 `SQL Server` 的一个示例数据库。当然，本章的示例不需要 Northwind 数据库。

要创建 `XML` 文件，您可以借助 `Visual Studio IDE`，它通过自动补全结束标签、将属性放在引号中以及显示与文档格式不正确相关的错误，使您能够快速创建 `XML` 文档。由于我们将经常使用这个文件，我建议您创建它并将其保存在硬盘上的一个方便位置。

### 打开现有 XML 文档进行解析

要打开现有的 `XML` 文档，您需要使用 `XmlDocument` 类。`XmlDocument` 类允许您通过三种常见方式打开 `XML` 文档：

*   您可以指定 `XML` 文件的路径或 URL。
*   您可以使用包含 `XML` 数据的流对象，例如 `FileStream`。
*   您可以在内存中保存一个包含 `XML` 数据的字符串。

要了解如何使用上述每种方法，您需要开发一个如图 2-2 所示的 `Windows Forms` 应用程序。

![A160895_2_En_2_Fig2_HTML.jpg](img/A160895_2_En_2_Fig2_HTML.jpg)

**图 2-2. 打开 XML 文档**



# XML 文档加载与导航

该应用程序包含三个单选按钮，用于选择加载 XML 文档的来源。有一个文本框用于输入文件路径、URL 或 XML 字符串。最后，还有一个名为“打开文档”的按钮，该按钮根据选择打开 XML 文件，并显示一个包含成功消息的消息框。

> **注意**  
> 为了将示例的重点集中在 XML 相关代码上，我没有在示例中包含任何输入验证或异常处理。本书下载中的代码包含了基本的验证检查和必要的异常处理。

清单 2-3 展示了该按钮的 `Click` 事件处理程序。

```
private void button1_Click(object sender, EventArgs e)
{
    try
    {
        XmlDocument doc = new XmlDocument();
        if (radioButton1.Checked)
        {
            doc.Load(textBox1.Text);
        }
        if (radioButton2.Checked)
        {
            FileStream stream = new FileStream(textBox1.Text, FileMode.Open);
            doc.Load(stream);
            stream.Close();
        }
        if (radioButton3.Checked)
        {
            doc.LoadXml(textBox1.Text);
        }
        MessageBox.Show("XML Document Opened Successfully!");
    }
    catch(Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

*清单 2-3. 打开一个 XML 文档*

该代码创建了一个 `XmlDocument` 类的实例。`XmlDocument` 类有两个重要的方法：`Load()` 和 `LoadXml()`。前者可以接受指向要打开的 XML 文档的文件系统路径、URL 或流对象。后者接受一个包含要加载的 XML 数据的字符串。根据用户所做的选择，会调用 `Load()` 或 `LoadXml()`。请注意，根据选择的不同，你的文本框应包含一个 URL、文件系统路径或原始 XML 数据。

> **注意**  
> 你必须导入 `System.IO` 和 `System.Xml` 命名空间，才能成功编译清单 2-3 中所示的代码。这适用于本章中说明的大多数示例。

你可以运行该应用程序，并提供我们之前创建的 `Employees.xml` 文件的路径。

## 导航 XML 文档

一个 XML 文档由一个或多个节点组成，并且节点可以嵌套在其他节点内部。这种嵌套的节点称为*子节点*。

`XmlNode` 类有一个名为 `ChildNodes` 的集合，其中包含当前节点下所有子节点的列表。请注意，大多数其他与 DOM 相关的类都直接或间接继承自 `XmlNode` 类，因此 `ChildNodes` 集合对它们也可用。此外，`XmlNode` 类具有诸如 `ParentNode`、`FirstChild`、`LastChild`、`NextSibling` 和 `PreviousSibling` 等属性，这些属性允许你导航到相应的节点。因此，`ParentNode` 属性允许你访问当前节点的父节点，而 `NextSibling` 属性允许你访问与当前节点同一级别的下一个节点。

为了了解如何使用这些属性，我们将开发一个 Windows 窗体应用程序。该应用程序导航 `Employees.xml` 文件，并显示一个 `TreeView` 控件，其中包含根据文档结构嵌套的各种节点。

该应用程序如图 2-3 所示。

![A160895_2_En_2_Fig3_HTML.jpg](img/A160895_2_En_2_Fig3_HTML.jpg)

*图 2-3. 使用 DOM 导航 XML 文档*

该应用程序包含一个 `TreeView` 控件和一个名为“加载树”的按钮。单击该按钮后，应用程序使用 `XmlDocument` 类加载 `Employees.xml` 文件。然后，它遍历所有子节点并读取属性和节点的值。然后将 XML 节点作为 `TreeNodes` 添加到 `TreeView` 中。

清单 2-4 展示了“加载树”按钮的 `Click` 事件处理程序。

```
private void button1_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    doc.Load($"{Application.StartupPath}\\employees.xml");
    TreeNode root = new TreeNode(doc.DocumentElement.Name);
    treeView1.Nodes.Add(root);
    foreach (XmlNode node in doc.DocumentElement.ChildNodes)
    {
        TreeNode employee = new TreeNode("Employee ID :" +
        node.Attributes["employeeid"].Value);
        root.Nodes.Add(employee);
        if (node.HasChildNodes)
        {
            foreach (XmlNode childnode in node.ChildNodes)
            {
                TreeNode n2 = new TreeNode(childnode.Name + " : "+ childnode.InnerText);
                employee.Nodes.Add(n2);
            }
        }
    }
}
```

*清单 2-4. 加载树*

该代码创建了一个 `XmlDocument` 类的实例，并使用其 `Load()` 方法加载 `Employees.xml` 文件。然后，代码添加 `TreeView` 的根节点。XML 文档的根节点是 `<employees>`，可以通过使用 `XmlDocument` 类的 `DocumentElement` 属性来访问。`DocumentElement` 属性的类型是 `XmlElement`。它有一个名为 `Name` 的属性，该属性返回元素的名称（在我们的例子中是 employees）。

`<employees>` 节点包含三个 `<employee>` 子节点，可以通过使用 `DocumentElement` 的 `ChildNodes` 属性来访问。然后，一个 `foreach` 循环遍历它们。每次迭代，都会向 `TreeView` 添加一个新的 `TreeNode`，其文本为员工 ID。为了访问 `employeeid` 属性，我们使用 `XmlNode` 类的 `Attributes` 集合。你可以指定属性的索引或名称来检索其值。

然后，代码检查 `<employee>` 节点是否还有进一步的子节点。这是通过使用 `XmlNode` 类的一个名为 `HasChildNodes` 的布尔属性来完成的。如果此属性返回 `true`，则另一个 `foreach` 循环会遍历 `<employee>` 节点的子节点。每次迭代，都会添加一个新的 `TreeNode`，其文本与子节点的名称及其值相同。为了检索 `<firstname>`、`<lastname>` 等节点内部的数据，代码使用了 `XmlNode` 类的 `InnerText` 属性。`InnerText` 属性返回该节点及其所有子节点的连接值。

## 查找特定元素和节点

通常，我们对加载到内存中的整个 XML 文档不感兴趣，而只对其一部分感兴趣。这要求我们搜索特定的元素或节点以进行进一步处理。有几种方法可用于搜索 XML 文档：

- 使用 `GetElementsByTagName()` 方法检索特定元素
- 使用 `GetElementById()` 方法检索特定元素
- 使用 `SelectNodes()` 方法选择特定节点
- 使用 `SelectSingleNode()` 方法选择单个特定节点

### 使用 `GetElementsByTagName()` 方法检索特定元素

`XmlDocument` 类的 `GetElementsByTagName()` 方法接受标签的名称（不包括 `<` 和 `>`），并返回与该标签名称匹配的所有节点。匹配的节点作为 `XmlNodeList` 返回。`XmlNodeList` 类表示 `XmlNode` 对象的集合。

要查看 `GetElementsByTagName()` 的实际应用，我们需要开发一个 Windows 窗体应用程序，如图 2-4 所示。

![A160895_2_En_2_Fig4_HTML.jpg](img/A160895_2_En_2_Fig4_HTML.jpg)

*图 2-4. 使用 `GetElementsByTagName()` 方法*

该应用程序包含一个文本框，用于输入要查找的标签名称。单击“搜索”按钮后，匹配的标签将显示在列表框中。从列表框中选择一个标签会将其内容显示在一个只读文本框中。

使上述表单工作的代码如清单 2-5 所示。


```csharp
XmlNodeList list = null;
private void button1_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    doc.Load($"{Application.StartupPath}\\employees.xml");
    list = doc.GetElementsByTagName(textBox1.Text);
    listBox1.Items.Clear();
    foreach (XmlNode node in list)
    {
        listBox1.Items.Add(node.Name);
    }
}
private void listBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    textBox2.Text = list[listBox1.SelectedIndex].InnerXml;
}
```
**清单 2-5.** 使用 `GetElementsByTagName()` 方法

这段代码在窗体级别声明了一个 `XmlNodeList` 类型的变量。之所以需要在窗体级别声明该变量，是因为我们需要在两个事件处理程序中访问它。

在“搜索”按钮的 `Click` 事件处理程序中，创建了一个 `XmlDocument` 实例。通过其 `Load()` 方法将 `Employees.xml` 文件加载到该实例中。然后，代码调用了 `XmlDocument` 对象的 `GetElementsByTagName()` 方法，该方法接受要查找的标签名称。在我们的应用程序中，标签在 `textBox1` 中指定。如前所述，`GetElementsByTagName()` 方法的返回值类型为 `XmlNodeList`。`XmlNodeList` 类存储了 `XmlNode` 对象的集合。然后，代码遍历返回的 `XmlNodeList`，并将每个节点名称添加到列表框中。

用户可以选择列表框中显示的任何节点。为了显示所选节点的内容，代码处理了列表框的 `SelectedIndexChanged` 事件。在 `SelectedIndexChanged` 事件处理程序内部，从之前存储的 `XmlNodeList` 中检索所选节点。所选节点的内容通过 `XmlNode` 类的 `InnerXml` 属性显示，该属性返回所考虑节点内部的所有 XML 内容。

要查看应用程序的运行方式，请从 Visual Studio IDE 运行它。在搜索文本框中输入 `firstname`，然后单击“搜索”按钮。列表框应显示三个 `firstname` 条目。这是预期的结果，因为我们的 XML 文档包含三个 `<employee>` 节点，每个节点都有自己的 `<firstname>` 子元素。从列表框中单击任意一个 `firstname` 条目。列表框旁边的文本框应显示该 `firstname` 节点的值。

## 使用 `GetElementById()` 方法检索特定元素

通常，我们的 XML 元素具有一个属性，该属性对于 XML 文档中该元素的每个实例都是唯一的。我们可能希望根据此属性值查找特定元素。此过程类似于根据主键在数据库中查找记录。然而，不同之处在于，`XmlDocument` 类不会自动知道某个特定属性正在充当该元素的主键。形式上，这样的属性称为该元素的 ID。

要传达此信息，您必须使用 DTD 或 Schema。这两种技术都可以将属性标记为元素的 ID，然后 `XmlDocument` 类可以将其理解为 ID。在将 DTD 或 Schema 附加到 XML 文档后，您可以调用 `XmlDocument` 类的 `GetElementById()` 方法。`GetElementById()` 方法接受要搜索的元素的 ID，并将该元素作为 `XmlElement` 类的实例返回。然后，您可以访问此元素内的子元素或文本。

为了说明 `GetElementById()` 方法的使用，我们将构建一个如图 2-5 所示的应用程序。

![A160895_2_En_2_Fig5_HTML.jpg](img/A160895_2_En_2_Fig5_HTML.jpg)

**图 2-5.** 使用 `GetElementById()` 方法

该应用程序包含一个显示员工 ID 列表的组合框。选择 ID 并单击“显示详细信息”按钮后，将显示诸如 `firstname`、`lastname`、`homephone` 和 `notes` 等详细信息。

在继续应用程序开发之前，您必须修改 `Employees.xml` 文件，如 清单 2-6 所示。

```xml
<?xml version="1.0" encoding="utf-8" ?>
<!DOCTYPE employees [
  <!ELEMENT employees (employee)*>
  <!ELEMENT employee (firstname, lastname, homephone, notes)>
  <!ATTLIST employee employeeid ID #REQUIRED>
]>
<employees>
  <employee employeeid="1">
    <firstname>Nancy</firstname>
    <lastname>Davolio</lastname>
    <homephone>(206) 555-9857</homephone>
    <notes>Education includes a BA in psychology from Colorado State University.</notes>
  </employee>
  <employee employeeid="2">
    <firstname>Andrew</firstname>
    <lastname>Fuller</lastname>
    <homephone>(206) 555-9482</homephone>
    <notes>Andrew received his BTS commercial and a Ph.D. in international marketing.</notes>
  </employee>
  <employee employeeid="3">
    <firstname>Janet</firstname>
    <lastname>Leverling</lastname>
    <homephone>(206) 555-3412</homephone>
    <notes>Janet has a BS degree in chemistry from Boston College.</notes>
  </employee>
</employees>
```
**清单 2-6.** 带有 DTD 的 XML 文件

该文档与原始文档几乎相同。但是，在顶部添加了一个重要部分（请参见以粗体显示的标记）。我们为文档添加了一个 DTD。这里我不打算深入探讨 DTD 的细节，但只需说明 `ATTLIST` 部分为 `<employee>` 元素定义了一个名为 `employeeid` 的属性。更重要的是，`employeeid` 属性被标记为 ID，并且也是一个 `REQUIRED` 属性。这就是 `XmlDocument` 类如何知道元素的哪个属性充当 ID 的方式。

如果您查看应用程序的源代码，您会看到一个名为 `doc` 的 `XmlDocument` 类型的窗体级变量：

```csharp
XmlDocument doc = new XmlDocument();
```

窗体的 `Load` 事件处理程序包含如 清单 2-7 所示的代码。

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    doc.Load($"{Application.StartupPath}\\employees.xml");
    foreach (XmlNode node in doc.DocumentElement.ChildNodes)
    {
        string employeeid = node.Attributes["employeeid"].Value;
        comboBox1.Items.Add(employeeid);
    }
}
```
**清单 2-7.** 填充组合框

代码使用其 `Load()` 方法将新的 `Employees.xml` 文件加载到我们之前创建的 `XmlDocument` 实例中。然后，一个 `foreach` 循环遍历所有 `<employee>` 节点。每次迭代，都使用 `XmlNode` 类的 `Attributes` 集合检索 `<employee>` 节点的 `employeeid` 属性。该属性值被添加到组合框中。

当用户选择特定 ID 时，将显示该员工的详细信息。这是在“显示详细信息”按钮的 `Click` 事件处理程序中完成的。`Click` 事件处理程序内部的代码如 清单 2-8 所示。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XmlElement ele = doc.GetElementById(comboBox1.SelectedItem.ToString());
    label6.Text = ele.ChildNodes[0].InnerText;
    label7.Text = ele.ChildNodes[1].InnerText;
    label8.Text = ele.ChildNodes[2].InnerText;
    label9.Text = ele.ChildNodes[3].InnerText;
}
```
**清单 2-8.** 调用 `GetElementById()` 方法

代码调用 `XmlDocument` 类的 `GetElementById()` 方法，并传递要查找的员工 ID。`GetElementById()` 方法将匹配的元素作为 `XmlElement` 类型的对象返回。由于 `XmlElement` 类继承自 `XmlNode` 类，因此 `ChildNodes` 集合也可用于 `XmlElement` 类。为了检索 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 节点的值，通过使用相应元素的索引来访问 `ChildNodes` 集合。最后，每个 `XmlNode` 的 `InnerText` 属性提供相应节点内的文本。

## 使用 `SelectNodes()` 方法选择特定节点

在复杂情况下，您可能希望搜索与模式匹配的节点。这可以借助 XPath 来完成。虽然 XPath 不是本章的主题，但我将简要介绍如何使用它。我将在第 4 章中全面解释 XPath。

`XmlDocument` 类有一个名为 `SelectNodes()` 的方法，该方法接受用于过滤可用节点的 XPath 条件。它返回一个包含匹配节点的 `XmlNodeList`。

要了解 `SelectNodes()` 方法的工作原理，我们需要开发一个 Windows 窗体应用程序，如图 2-6 所示。

![A160895_2_En_2_Fig6_HTML.jpg](img/A160895_2_En_2_Fig6_HTML.jpg)

**图 2-6.** 使用 `SelectNodes()` 方法
```


