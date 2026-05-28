# XSD 架构与数据类型

XSD 架构相较于 DTD 的一个关键优势在于其支持数据类型。这些数据类型与 .NET 框架的数据类型相对应；因此，XSD 数据类型可以用 .NET 框架中对应的数据类型来表示。表 5-2 列出了一些常见的 XSD 数据类型及其对应的 .NET 类型。

**表 5-2.** XSD 数据类型

| XSD 数据类型 | .NET 数据类型 | 描述 |
| --- | --- | --- |
| `Boolean` | `System.Boolean` | 表示布尔值（`true` 或 `false`） |
| `Byte` | `System.SByte` | 表示一个 8 位有符号整数（字节） |
| `dateTime` | `System.DateTime` | 表示日期和时间 |
| `decimal` | `System.Decimal` | 表示一个十进制数 |
| `Double` | `System.Double` | 表示一个双精度浮点数 |
| `Float` | `System.Single` | 表示一个单精度浮点数 |
| `Int` | `System.Int32` | 表示一个 4 字节有符号整数 |
| `Long` | `System.Int64` | 表示一个 8 字节有符号整数 |
| `String` | `System.String` | 表示字符串数据 |

现在您对 XSD 架构、其组成部分以及数据类型有了初步了解，接下来我们将通过描述的各种方法来创建 XSD 架构。

## Employees.xml 的 XSD

要创建任何 XML 架构，首先需要考虑其中包含的简单类型、复杂类型、元素和属性。让我们针对 `Employees.xml` 文件进行此项练习。

我们将为 `Employees.xml` 创建三个简单类型：

*   `NameSimpleType`：此简单类型表示 XML 文档中使用的名称（名字和姓氏）。它对名称施加了限制：最小长度必须为 3，最大长度必须小于 255。
*   `PhoneSimpleType`：此简单类型表示电话号码（XML 文档中的 `<homephone>` 元素）。它将电话号码限制为不超过 20 个字符。
*   `NotesSimpleType`：此简单类型表示备注（文档中的 `<notes>` 元素）。它将输入的备注限制为长度不超过 500 个字符。

这三个简单类型将构成一个名为 `EmployeeType` 的复杂类型。`EmployeeType` 复杂类型包含以下内容：

*   一个名为 `<firstname>` 的元素，其类型为简单类型 `NameSimpleType`
*   一个名为 `<lastname>` 的元素，其类型为简单类型 `NameSimpleType`
*   一个名为 `<homephone>` 的元素，其类型为简单类型 `PhoneSimpleType`
*   一个名为 `<notes>` 的元素，其类型为简单类型 `NotesSimpleType`
*   一个必需的属性，名为 `employeeid`，其类型为 `int`

最后，我们将有一个名为 `<employees>` 的元素，它将包含零个或多个名为 `<employee>` 的子元素。`<employee>` 子元素的类型为复杂类型 `EmployeeType`。

## 在 Visual Studio 设计器中创建 XSD

在 Visual Studio 中创建 XML 架构很容易，因为 IDE 提供了用于创建、编辑和浏览 XML 架构的可视化工具。要创建新的 XML 架构，您需要使用“添加新项”对话框向项目中添加一个。将新的架构文件命名为 `Employees.xsd`。图 5-2 显示了带有相关选项的“添加新项”对话框。

![A160895_2_En_5_Fig2_HTML.jpg](img/A160895_2_En_5_Fig2_HTML.jpg)

**图 5-2.** 向项目添加新的 XML 架构

添加 XML 架构后，您将看到 XML 架构设计器或 XSD 设计器。XSD 设计器如图 5-3 所示。

![A160895_2_En_5_Fig3_HTML.jpg](img/A160895_2_En_5_Fig3_HTML.jpg)

**图 5-3.** Visual Studio 的 XSD 设计器

如图 5-3 所示，XSD 设计器包含 XML 架构资源管理器和几个视图。它还链接到 XML 编辑器，以便编辑架构。让我们快速了解每个部分的作用：

*   **XML 架构资源管理器**：XML 架构资源管理器以树形结构呈现您的架构。您可以浏览、导航和查找节点。
*   **XML 编辑器**：XML 编辑器是您创建和编辑 XSD 的地方。由于 XSD 本身就是一个 XML 文档，因此用于创建 XML 文档的同一个 XML 编辑器也可用于创建 XSD。
*   **起始视图**：起始视图类似于主页，允许您切换到其他视图或架构资源管理器。
*   **内容模型视图**：内容模型视图允许您以图形方式查看架构节点及其组成部分，例如简单类型、复杂类型、元素和属性。
*   **图形视图**：图形视图允许您以图形方式查看架构节点及其关系，以便于可视化和理解。

> **注意：** 对 XSD 设计器的详细讨论超出了本书的范围。MSDN 文档包含了此处提到的每个部分的详细说明。就我们的目的而言，XML 编辑器已经足够。

现在您已经添加了 `Employees.xsd`，请从 XSD 设计器的起始视图中单击 XML 编辑器选项。这将打开 XML 编辑器，如图 5-4 所示。

![A160895_2_En_5_Fig4_HTML.jpg](img/A160895_2_En_5_Fig4_HTML.jpg)

**图 5-4.** 准备创建 XSD 的 XML 编辑器

现在，在 XML 编辑器中输入清单 5-3 中的标记。

```
Listing 5-3.
XML Schema for Employees.xml
```

架构声明以 `<schema>` 标签开始。XML 命名空间 `http://www.w3.org/2001/XMLSchema` 是必需的，并表明这是一个 XML 架构。`xmlns` 属性指定此架构所有标签的命名空间前缀将为 `xs`。

然后，架构使用 `<element>` 标签声明 `<employees>` 元素。`<employees>` 元素包含名为 `<employee>` 的子元素，这些子元素的类型为复杂类型 `EmployeeType`。复杂类型由 `<complexType>` 元素指示。`<employee>` 子元素可以出现零次或多次，这分别由 `minOccurs` 和 `maxOccurs` 属性定义。请注意使用 `unbounded` 关键字来指示该元素可以存在任意数量。

接下来，架构使用 `<complexType>` 元素定义了一个名为 `EmployeeType` 的复杂类型。`<complexType>` 的 `name` 属性指示所定义的复杂类型的名称。`EmployeeType` 复杂类型包含四个子元素和一个属性。元素使用 `<element>` 标签及其两个属性 `name` 和 `type` 来声明。`name` 属性指定元素的名称，而 `type` 属性指示元素的数据类型。

属性使用 `<attribute>` 标签来声明。`<attribute>` 元素的 `name` 属性指定属性的名称，`type` 属性指示属性的数据类型。在我们的例子中，`employeeid` 属性的类型为 `int`，并且是必需的，如 `use` 属性所示。

然后，架构使用 `<simpleType>` 元素定义了 `NameSimpleType` 简单类型。因为我们希望 `NameSimpleType` 的数据类型为 `string`，所以我们在 `<restriction>` 元素中指明了这一点。元素的最小和最大长度分别由 `minLength` 和 `maxLength` 属性决定。在我们的例子中，名称的长度必须大于 3 个字符，且不应超过 255 个字符。

接下来定义了 `PhoneSimpleType` 简单类型。它是一个不超过 20 个字符的字符串。最后，定义了 `NotesSimpleType` 简单类型。它也是一个字符串，但长度不得超过 500 个字符。

就是这样！在 XML 编辑器中输入上述标记后，保存 `Employees.xsd` 文件。

在进一步深入之前，我们先快速浏览一下 `Employees.xsd` 的节点在 XML 架构资源管理器、内容模型视图和图形视图中的显示效果。

从起始视图点击 XML 架构资源管理器链接，以打开 XML 架构资源管理器（见图 5-5）。

![A160895_2_En_5_Fig5_HTML.jpg](img/A160895_2_En_5_Fig5_HTML.jpg)

**图 5-5.** XML 架构资源管理器中的 `Employees.xsd`

请注意 `EmployeeType` 复杂类型以及 `NameSimpleType`、`NotesSimpleType` 和 `PhoneSimpleType` 简单类型的显示方式。同时显示的还有 `employees` 根元素以及零个或多个 `employee` 元素。

如果你点击内容模型视图，然后将 `employees.xsd` 节点从 XML 架构资源管理器中拖放，你将看到类似于图 5-6 的内容。

![A160895_2_En_5_Fig6_HTML.jpg](img/A160895_2_En_5_Fig6_HTML.jpg)

图 5-6. 在内容模型视图中查看 `employees` 元素

请注意 `employees` 元素、`employee` 元素以及其他子元素是如何以图形方式显示的。当然，如果你想编辑某些内容，你需要再次切换到 XML 编辑器并进行所需的更改。

图 5-7 展示了图形视图中的各种类型和元素。

![A160895_2_En_5_Fig7_HTML.jpg](img/A160895_2_En_5_Fig7_HTML.jpg)

图 5-7. 图形视图中的各种类型和元素

最后，看一下起始视图的底部部分。它列出了架构的摘要。图 5-8 显示了 `employees.xsd` 的这些详细信息。

![A160895_2_En_5_Fig8_HTML.jpg](img/A160895_2_En_5_Fig8_HTML.jpg)

图 5-8. 起始视图中显示的架构摘要

到目前为止，你已经创建了 XSD——`employees.xsd`。但它尚未附加到 `employees.xml`。你将在后续章节中学习如何操作。

## 使用 Visual Studio IDE 从 XML 文档创建架构

在上一节中，你通过手动编辑 `employees.xsd` 文件创建了架构。这种方法让你对 XSD 拥有完全的控制权。然而，有时你已经准备好了 XML 文档，并希望快速为其创建 XSD。幸运的是，Visual Studio IDE 提供了一种简单的方法来实现这一点。

要了解 Visual Studio 如何为你完成此操作，请在 Visual Studio XML 编辑器中打开 `employees.xml` 文件。你会注意到菜单栏现在多了一个菜单——XML。图 5-9 显示了此菜单。

![A160895_2_En_5_Fig9_HTML.jpg](img/A160895_2_En_5_Fig9_HTML.jpg)

图 5-9. Visual Studio 的 XML 菜单

请注意，XML 菜单有一个选项——创建架构——该选项可为打开的 XML 文档创建架构。如果在 `employees.xml` 打开时选择此选项，Visual Studio 将为你生成一个架构。图 5-10 显示了 XML 架构资源管理器中的架构。

![A160895_2_En_5_Fig10_HTML.jpg](img/A160895_2_En_5_Fig10_HTML.jpg)

图 5-10. 显示新生成架构的 XML 架构资源管理器

如果你观察架构的完整标记，它将类似于清单 5-4。

```
清单 5-4. 新生成架构的标记
```

你会注意到，清单 5-4 中显示的架构处理了基本的元数据，例如元素名称、属性及其类型。如果你需要自定义，则需要根据你的需求修改 XSD。

## 使用 XML 架构定义工具创建架构

在上一节中，你使用了 XML 架构设计器来创建架构。你还从现有的 XML 文档创建了架构。还有另一种创建架构的方法——使用 XML 架构定义工具。XML 架构定义工具 (`xsd.exe`) 允许你从以下内容创建 XSD 架构：

*   现有的 XML 文档

*   现有的 XDR 架构

*   程序集（`.exe` 或 `.dll`）中定义的类型

XML 架构定义工具以 `xsd.exe` 的形式提供，可以从 Visual Studio 命令提示符调用。在以下各节中，你将学习如何使用此工具从 XML 文档和程序集创建架构。

### 从 XML 文档创建架构

假设你手头有 `Employees.xml` 文件，并希望使用 `xsd.exe` 命令行工具为其创建 XSD。为此，请打开 Visual Studio 命令提示符。然后在命令提示符下输入以下命令：

```
xsd.exe "C:\Test\Employees.xml" /outputdir:"C:\Test"
```

第一个参数是要为其生成架构的 XML 文件的路径和文件名。假定 `Employees.xml` 文件存在于 `C:\Test` 文件夹中。`/outputdir` 开关指定应创建生成的 XSD 文件的文件夹。

调用该命令后，你将在指定文件夹中找到 `.xsd` 文件。默认情况下，架构文件的名称与 XML 文件名相同。清单 5-5 显示了该工具生成的架构。

```
清单 5-5. xsd.exe 工具生成的架构
```

如你所见，生成的架构定义了一个名为 `<employees>` 的根元素。`<employees>` 元素可以包含零个或多个 `<employee>` 元素。`<employee>` 元素被定义为复杂类型，并包含四个子元素：`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`。该架构还指出这些元素必须按相同顺序出现（如 `<sequence>` 标签所示）。还定义了 `employeeid` 属性。你可以自定义生成的架构以满足你的需求。

> **注意**：你也可以在标准命令提示符下调用 `xsd.exe` 工具。但是，在调用时需要指定 `xsd.exe` 工具的完整路径。或者，你可以导航到该工具所在的 .NET 安装文件夹，然后调用它。你甚至可以将它添加到 `PATH` 变量中。

### 从程序集创建架构

你可能想知道为什么需要从程序集创建架构。然而，此功能在 XML 序列化期间会派上用场，在此期间你经常以 XML 格式序列化你的类以进行网络传输。因此，从程序集中提取的 XSD 架构代表了此序列化 XML 的元数据。

> **注意**：你将在第 8 章中了解更多关于 XML 序列化的信息。

为了了解 `xsd.exe` 工具如何从程序集生成架构，我们将创建一个类库项目。该类库将有一个名为 `Employee` 的类。`Employee` 类的源代码如清单 5-6 所示。

```csharp
namespace ClassLibrary1
{
public class Employee
{
public int EmployeeID { get; set; }
public string FirstName { get; set; }
public string LastName { get; set; }
public string HomePhone { get; set; }
public string Notes { get; set; }
}
清单 5-6. Employee 类
```

`Employee` 类非常简单，包含五个公共属性——`EmployeeID`、`FirstName`、`LastName`、`HomePhone` 和 `Notes`。

创建类后，确保编译它，以便输出其程序集——`ClassLibrary1.dll`。现在按如下所示调用 `xsd.exe` 工具：

```
xsd.exe "C:\ ClassLibrary1\bin\Debug\classlibrary1.dll" /outputdir:"C:\ClassLibrary1"
```

`xsd.exe` 的第一个参数指定程序集的路径和文件名，而 `/outputdir` 开关指定应创建 XSD 的目标文件夹。清单 5-7 显示了基于我们的 `Employee` 类的 XSD。

```
清单 5-7. 为 Employee 类生成的架构
```

如您在清单 5-7 中所见，该模式定义了一个名为`<Employee>`的元素，其类型为复杂类型`Employee`。复杂类型`Employee`包含五个子元素：`<EmployeeID>`、`<FirstName>`、`<LastName>`、`<HomePhone>`和`<Notes>`。您可能已经猜到，这些元素的名称是从类属性的名称中提取的。这些元素必须按顺序出现，如`<sequence>`标签所示。与之前的情况一样，您可以根据需要自定义此模式。

**注意**

当您使用上述命令时，该工具会为程序集中的所有类生成一个模式。您可以通过使用`/type`开关来仅指定某些类。`xsd.exe`工具还可以从模式创建类。这对于在.NET 应用程序中反序列化 XML 数据非常有用。

## 使用架构对象模型 (SOM) 创建架构

到目前为止，我们使用多种技术创建了架构，所有这些技术都是设计时技术。这意味着我们自己使用文本编辑器、Visual Studio 或`xsd.exe`工具创建了架构。然而，事情远不止于此。.NET Framework 还允许您以编程方式创建架构。

# 架构对象模型（SOM）

您可以加载现有架构，或从头开始创建一个新架构。然后，您可以通过添加或删除各种部分（例如元素、属性、简单类型和复杂类型）来操作架构。在根据您的需求操作架构后，您可以对其进行编译。编译架构可确保架构结构中没有错误。

为了执行架构操作，`.NET Framework` 提供了一组称为架构对象模型（简称 SOM）的类。SOM 类位于 `System.Xml.Schema` 命名空间中。SOM 之于架构，就如同 DOM 之于 XML 文档：SOM 类表示架构的各个部分。例如，为了表示简单类型，SOM 提供了一个名为 `XmlSchemaSimpleType` 的类；为了表示元素，SOM 提供了一个名为 `XmlSchemaElement` 的类。还有许多其他类表示属性、方面、组、复杂类型等。

在下一节中，您将了解一些核心的 SOM 类。请注意，SOM 非常广泛，我在此不讨论所有可用的类。

## 核心 SOM 类

图 5-11 显示了核心 SOM 类的对象层次结构。如您所见，所有 SOM 类都继承自一个名为 `XmlSchemaObject` 的抽象基类。该类为所有子类提供通用的基础功能。

![A160895_2_En_5_Fig11_HTML.jpg](img/A160895_2_En_5_Fig11_HTML.jpg)
*图 5-11. SOM 对象层次结构*

`XmlSchemaAnnotated` 类表示任何可以包含注释元素的元素的基类。诸如 `XmlSchema`、`XmlSchemaType`、`XmlSchemaAttribute`、`XmlSchemaParticle` 和 `XmlSchemaFacet` 等类都继承自 `XmlSchemaAnnotated` 类。

> **注意**
> 您可以使用注释元素来提供有关 XML 架构的信息。注释可以出现在架构中的任何位置，以解释任何元素、属性或类型定义。

`XmlSchema` 类表示 XML 架构的内存中表示形式。该类允许您读取、写入和编译 XML 架构。

`XmlSchemaType` 表示 XML 架构中的类型，并充当所有简单类型和复杂类型的基类。`XmlSchemaSimpleType` 和 `XmlSchemaComplexType` 类继承自该类，分别允许您定义新的简单类型和复杂类型。

`XmlSchemaAttribute` 表示元素的属性。最后，`XmlSchemaParticle` 类为所有粒子类型（例如 `XmlSchemaElement`）提供基础功能。

## 使用 SOM 创建 XML 架构

既然您已经了解了什么是 SOM，那么让我们用它来为我们的 `Employees.xml` 文件创建一个架构。该架构将包含三种简单类型：

*   `name` 的简单类型：此简单类型表示我们的 XML 文档中使用的名称（名字和姓氏）。它限制了名称长度；最小长度为 3，最大长度小于 255。
*   `phone` 的简单类型：此简单类型表示电话号码（我们 XML 文档中的 `<homephone>` 元素）。它强制要求电话号码长度不超过 20 个字符。
*   `notes` 的简单类型：此简单类型表示备注（我们文档中的 `<notes>` 元素）。它强制要求输入的备注长度不超过 500 个字符。

这三种简单类型将构成一个表示员工的复杂类型。该复杂类型包含以下内容：

*   一个名为 `<firstname>` 的元素，它是 `name` 简单类型。
*   一个名为 `<lastname>` 的元素，它是 `name` 简单类型。
*   一个名为 `<homephone>` 的元素，它是 `phone` 简单类型。
*   一个名为 `<notes>` 的元素，它是 `notes` 简单类型。
*   一个名为 `employeeid` 的必需属性，其类型为 `int`。

最后，我们将有一个名为 `<employees>` 的元素，它将包含零个或多个名为 `<employee>` 的子元素。`<employee>` 子元素将是我刚才提到的复杂类型。

要使用 SOM 创建架构，您需要创建一个如图 5-12 所示的 Windows 应用程序。

![A160895_2_En_5_Fig12_HTML.jpg](img/A160895_2_En_5_Fig12_HTML.jpg)
*图 5-12. 使用 SOM 创建架构的应用程序*

该应用程序包含一个文本框，您可以在其中指定目标架构文件的完整路径和名称。单击“创建架构”按钮会生成、编译架构并将其保存到指定位置。

“创建架构”按钮的 `Click` 事件处理程序如清单 5-8 所示。

```csharp
// 清单 5-8. 使用 SOM 创建架构的代码
```

# 清单 5-8. 使用 SOM 创建架构

这段代码有点长，因此我们将分段剖析。

## 创建架构

内存中的架构由 `XmlSchema` 类表示。代码在顶部声明了一个 `XmlSchema` 实例：

```csharp
XmlSchema schema = new XmlSchema();
```

## 为名称创建简单类型

架构需要为名称定义一个简单类型。接下来定义如下：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XmlSchema schema = new XmlSchema();
    //定义 NameSimpleType
    XmlSchemaSimpleType nametype = new XmlSchemaSimpleType();
    XmlSchemaSimpleTypeRestriction nameRes = new XmlSchemaSimpleTypeRestriction();
    nameRes.BaseTypeName =
        new XmlQualifiedName("string", "http://www.w3.org/2001/XMLSchema");
    XmlSchemaMinLengthFacet nameFacet1 = new XmlSchemaMinLengthFacet();
    nameFacet1.Value = "3";
    XmlSchemaMaxLengthFacet nameFacet2 = new XmlSchemaMaxLengthFacet();
    nameFacet2.Value = "255";
    nameRes.Facets.Add(nameFacet1);
    nameRes.Facets.Add(nameFacet2);
    nametype.Content = nameRes;
    //定义 PhoneSimpleType
    XmlSchemaSimpleType phonetype = new XmlSchemaSimpleType();
    XmlSchemaSimpleTypeRestriction phoneRes = new XmlSchemaSimpleTypeRestriction();
    phoneRes.BaseTypeName =
        new XmlQualifiedName("string", "http://www.w3.org/2001/XMLSchema");
    XmlSchemaMaxLengthFacet phoneFacet1 = new XmlSchemaMaxLengthFacet();
    phoneFacet1.Value = "20";
    phoneRes.Facets.Add(phoneFacet1);
    phonetype.Content = phoneRes;
    //定义 NotesSimpleType
    XmlSchemaSimpleType notestype = new XmlSchemaSimpleType();
    XmlSchemaSimpleTypeRestriction notesRes = new XmlSchemaSimpleTypeRestriction();
    notesRes.BaseTypeName =
        new XmlQualifiedName("string", "http://www.w3.org/2001/XMLSchema");
    XmlSchemaMaxLengthFacet notesFacet1 = new XmlSchemaMaxLengthFacet();
    notesFacet1.Value = "500";
    notesRes.Facets.Add(notesFacet1);
    notestype.Content = notesRes;
    //定义 EmployeeType 复杂类型
    XmlSchemaComplexType employeetype = new XmlSchemaComplexType();
    XmlSchemaSequence sequence = new XmlSchemaSequence();
    XmlSchemaElement firstname = new XmlSchemaElement();
    firstname.Name = "firstname";
    firstname.SchemaType = nametype;
    XmlSchemaElement lastname = new XmlSchemaElement();
    lastname.Name = "lastname";
    lastname.SchemaType = nametype;
    XmlSchemaElement homephone = new XmlSchemaElement();
    homephone.Name = "homephone";
    homephone.SchemaType = phonetype;
    XmlSchemaElement notes = new XmlSchemaElement();
    notes.Name = "notes";
    notes.SchemaType = notestype;
    sequence.Items.Add(firstname);
    sequence.Items.Add(lastname);
    sequence.Items.Add(homephone);
    sequence.Items.Add(notes);
    employeetype.Particle = sequence;
    //定义 employeeid 属性
    XmlSchemaAttribute employeeid = new XmlSchemaAttribute();
    employeeid.Name = "employeeid";
    employeeid.SchemaTypeName =
        new XmlQualifiedName("int", "http://www.w3.org/2001/XMLSchema");
    employeeid.Use = XmlSchemaUse.Required;
    employeetype.Attributes.Add(employeeid);
    //定义顶层复杂类型
    XmlSchemaComplexType complextype = new XmlSchemaComplexType();
    XmlSchemaSequence sq = new XmlSchemaSequence();
    XmlSchemaElement employee = new XmlSchemaElement();
    employee.Name = "employee";
    employee.SchemaType = employeetype;
    employee.MinOccurs = 0;
    employee.MaxOccursString = "unbounded";
    sq.Items.Add(employee);
    complextype.Particle = sq;
    //定义元素
    XmlSchemaElement employees = new XmlSchemaElement();
    employees.Name = "employees";
    employees.SchemaType = complextype;
    schema.Items.Add(employees);
    //编译架构
    XmlSchemaSet set = new XmlSchemaSet();
    set.Add(schema);
    set.Compile();
    //保存架构
    XmlTextWriter writer = new XmlTextWriter(textBox1.Text,null);
    schema.Write(writer);
    writer.Close();
    MessageBox.Show("架构创建成功！");
}
```

# 简单类型

```csharp
XmlSchemaSimpleType nametype = new XmlSchemaSimpleType();
XmlSchemaSimpleTypeRestriction nameRes = new XmlSchemaSimpleTypeRestriction();
nameRes.BaseTypeName =
    new XmlQualifiedName("string", "http://www.w3.org/2001/XMLSchema");
XmlSchemaMinLengthFacet nameFacet1 = new XmlSchemaMinLengthFacet();
nameFacet1.Value = "3";
XmlSchemaMaxLengthFacet nameFacet2 = new XmlSchemaMaxLengthFacet();
nameFacet2.Value = "255";
nameRes.Facets.Add(nameFacet1);
nameRes.Facets.Add(nameFacet2);
nametype.Content = nameRes;
```

简单类型由 `XmlSchemaSimpleType` 类表示。名称的简单类型具有某些限制：
* 数据类型必须是字符串。
* 最小长度必须为 3。
* 长度不得超过 255。

为了表示这些限制，创建了一个 `XmlSchemaSimpleTypeRestriction` 类的实例。`XmlSchemaSimpleTypeRestriction` 类的 `BaseTypeName` 属性（类型为 `XmlQualifiedName`）指定了此限制使用的基础数据类型。`XmlQualifiedName` 类可用于表示内置的 XSD 数据类型，例如 `string` 和 `int`。在我们的示例中，我们需要 `string`，因此将其作为构造函数的第一个参数传递。第二个参数指示数据类型所属的命名空间。最小和最大长度限制可以通过 facet 类来强制执行。

我们需要的两个 facet 类是 `XmlSchemaMinLengthFacet` 和 `XmlSchemaMaxLengthFacet`。这些 facet 类继承自 `XmlSchemaFacet` 基类，分别表示简单类型的最小长度和最大长度，由每个类的 `Value` 属性指示。然后，通过使用 `Add()` 方法将这些 facet 添加到 `XmlSchemaSimpleTypeRestriction` 实例中。最后，将 `XmlSchemaSimpleType` 对象的 `Content` 属性设置为我们创建的限制。

## 为电话号码创建简单类型

为电话号码创建简单类型的过程与前面讨论的相同。但是，限制要求略有不同。相关代码如下所示：

```csharp
XmlSchemaSimpleType phonetype = new XmlSchemaSimpleType();
XmlSchemaSimpleTypeRestriction phoneRes = new XmlSchemaSimpleTypeRestriction();
phoneRes.BaseTypeName =
    new XmlQualifiedName("string", "http://www.w3.org/2001/XMLSchema");
XmlSchemaMaxLengthFacet phoneFacet1 = new XmlSchemaMaxLengthFacet();
phoneFacet1.Value = "20";
phoneRes.Facets.Add(phoneFacet1);
phonetype.Content = phoneRes;
```

和之前一样，创建了 `XmlSchemaSimpleType` 和 `XmlSchemaSimpleTypeRestriction` 的实例。这次我们只需要一个 facet 来指定电话号码的最大长度。因此，代码声明了一个 `XmlSchemaMaxLengthFacet` 类的实例，并将其 `Value` 属性设置为 `20`。和之前一样，将该 facet 添加到限制中，并将 `XmlSchemaSimpleType` 实例的 `Content` 属性设置为电话号码限制。

## 为备注创建简单类型

为备注创建简单类型与我之前讨论的相同。唯一的更改在于最大长度值。相关代码如下所示：

```csharp
XmlSchemaMaxLengthFacet notesFacet1 = new XmlSchemaMaxLengthFacet();
notesFacet1.Value = "500";
```

## 创建表示员工的复杂类型

复杂类型由 `XmlSchemaComplexType` 类表示。在我们的示例中，四个子元素（`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`）必须按相同顺序出现，这由 `XmlSchemaSequence` 类定义。定义复杂类型的代码如下所示：

```csharp
XmlSchemaComplexType employeetype = new XmlSchemaComplexType();
XmlSchemaSequence sequence = new XmlSchemaSequence();
XmlSchemaElement firstname = new XmlSchemaElement();
firstname.Name = "firstname";
firstname.SchemaType = nametype;
XmlSchemaElement lastname = new XmlSchemaElement();
lastname.Name = "lastname";
lastname.SchemaType = nametype;
XmlSchemaElement homephone = new XmlSchemaElement();
homephone.Name = "homephone";
homephone.SchemaType = phonetype;
XmlSchemaElement notes = new XmlSchemaElement();
notes.Name = "notes";
notes.SchemaType = notestype;
sequence.Items.Add(firstname);
sequence.Items.Add(lastname);
sequence.Items.Add(homephone);
sequence.Items.Add(notes);
employeetype.Particle = sequence;
//定义 employeeid 属性
XmlSchemaAttribute employeeid = new XmlSchemaAttribute();
employeeid.Name = "employeeid";
employeeid.SchemaTypeName =
new XmlQualifiedName("int", "http://www.w3.org/2001/XMLSchema");
employeeid.Use = XmlSchemaUse.Required;
employeetype.Attributes.Add(employeeid);
```

这段代码首先声明了 `XmlSchemaComplexType` 和 `XmlSchemaSequence` 类的实例。接下来我们需要四个元素。每个元素都由 `XmlSchemaElement` 类定义，并应假定为之前定义的简单类型之一。`XmlSchemaElement` 类的 `Name` 属性指定元素的名称；`SchemaType` 属性指定元素的数据类型，可以设置为简单类型或复杂类型。所有四个元素定义完成后，通过使用其 `Add()` 方法将它们添加到 `XmlSchemaSequence` 对象中。

序列实例准备就绪后，需要将 `XmlSchemaComplexType` 对象的 `Particle` 属性设置为该序列。`Particle` 属性指定复杂类型的组合器类型，复杂类型的属性由 `XmlSchemaAttribute` 类表示。`XmlSchemaAttribute` 的 `Name` 属性指定属性的名称。属性的数据类型通过 `SchemaTypeName` 属性指定，该属性的类型为 `XmlQualifiedName`。在我们的例子中，`employeeid` 属性是一个整数，因此 `XmlQualifiedName` 使用 `int` 作为数据类型。`XmlSchemaAttribute` 类的 `Use` 属性指示该属性在 XML 文档中的使用方式。此属性是 `XmlSchemaUse` 类型的枚举。在我们的例子中，`employeeid` 属性是必需的，因此我们将 `Use` 属性设置为 `Required`。

## 创建顶级复杂类型

我们 XML 文档的根元素需要包含零个或多个 `<employee>` 元素的实例，该元素属于我们在上一节中定义的复杂类型。为了表示 `<employee>` 元素，我们将其定义为另一个复杂类型，如下所示：

```csharp
XmlSchemaComplexType complextype = new XmlSchemaComplexType();
XmlSchemaSequence sq = new XmlSchemaSequence();
XmlSchemaElement employee = new XmlSchemaElement();
employee.Name = "employee";
employee.SchemaType = employeetype;
employee.MinOccurs = 0;
employee.MaxOccursString = "unbounded";
sq.Items.Add(employee);
complextype.Particle = sq;
```

该代码像之前一样创建了 `XmlSchemaComplexType` 和 `XmlSchemaSequence` 类的实例。这次它创建了一个单独的 `XmlSchemaElement` 来表示 `<employee>` 元素。此元素的类型为 `employeetype`（我们在上一节中定义的复杂类型）。

`XmlSchemaElement` 类的 `MinOccurs` 属性指示该元素在文档中必须出现的最小次数。类似地，`MaxOccursString` 属性指示元素的最大允许实例数。请注意，此属性接受字符串形式的数字。如果对数量没有限制，可以将其设置为 `unbounded`。元素创建后，将其添加到序列中，并将该序列分配给 `XmlSchemaComplexType` 类的 `Particle` 属性。

## 创建根元素

模式需要有一个 `<employees>` 根元素，它可以包含一个或多个 `<employee>` 元素。根元素定义如下：

```csharp
//定义元素
XmlSchemaElement employees = new XmlSchemaElement();
employees.Name = "employees";
employees.SchemaType = complextype;
```

和之前一样，创建了一个 `XmlSchemaElement` 实例。其 `Name` 属性设置为 `employees`，其 `SchemaType` 属性设置为我们上一节中创建的顶级复杂类型。

## 编译模式

现在我们已经完成了所有简单类型、复杂类型和属性。我们现在可以将根元素添加到模式中。这是通过使用 `XmlSchema` 类的 `Items` 集合的 `Add()` 方法来完成的：

```csharp
schema.Items.Add(employees);
```

模式准备就绪后，您可以编译它。编译模式可确保模式在语法上正确且格式良好。`XmlSchemaSet` 类表示一组模式，并允许您编译它们。相关代码如下：

```csharp
//编译模式
try
{
    XmlSchemaSet set = new XmlSchemaSet();
    set.Add(schema);
    set.Compile();
}
catch (Exception ex)
{
    MessageBox.Show("模式编译失败");
    return;
}
```

`XmlSchemaSet` 类的 `Add()` 方法接受要添加到模式集中的 `XmlSchema` 对象。`XmlSchemaSet` 类的 `Compile()` 方法编译给定集中的所有模式。

## 保存模式

现在我们已经创建并编译了模式，可以将其写入磁盘：

```csharp
XmlTextWriter writer = new XmlTextWriter(textBox1.Text,null);
schema.Write(writer);
writer.Close();
```

`XmlSchema` 类的 `Write()` 方法将模式写入流，并且有许多重载。我们使用了一个接受指向所需文件的 `XmlWriter` 的重载。写入操作结束后，关闭 `XmlWriter`。

就是这样！您刚刚使用 SOM 创建了一个完整的模式。您可以运行应用程序并查看模式是如何生成的。图 5-13 显示了生成的模式。

![A160895_2_En_5_Fig13_HTML.jpg](img/A160895_2_En_5_Fig13_HTML.jpg)

**图 5-13.** 使用 SOM 生成的模式

## 将 DTD 和 XML 模式附加到 XML 文档

到目前为止，您已经了解了什么是 DTD 和 XML 模式。您还学习了如何创建 DTD 和 XML 模式。现在是时候学习如何根据 DTD 和 XML 模式验证 XML 文档了。

在验证 XML 文档之前，必须将 DTD 或 XML 模式附加到它。DTD 或 XML 模式可以通过两种技术附加：

*   **内联 DTD 或 XML 模式：** 在这种技术中，DTD 或模式在 XML 文档的顶部指定。
*   **外部 DTD 或 XML 模式：** 在这种技术中，DTD 或模式位于其自己的文件中——也就是说，它位于 XML 文档外部。然后将 DTD 或模式附加到 XML 文档。

### 内联 DTD

要以内联方式指定 DTD，您需要在 XML 文档顶部添加一个 `<!DOCTYPE>` 声明。清单 5-9 显示了如何为 `Employees.xml` 执行此操作。

```xml
<?xml version="1.0"?>
<!DOCTYPE Employees [
  <!ELEMENT Employees (Employee)*>
  <!ELEMENT Employee (FirstName, LastName, HomePhone, Notes)>
  <!ELEMENT FirstName (#PCDATA)>
  <!ELEMENT LastName (#PCDATA)>
  <!ELEMENT HomePhone (#PCDATA)>
  <!ELEMENT Notes (#PCDATA)>
  <!ATTLIST Employee employeeid ID #REQUIRED>
]>
<Employees>
  <Employee employeeid="1">
    <FirstName>Nancy</FirstName>
    <LastName>Davolio</LastName>
    ...
  </Employee>
</Employees>
```

**清单 5-9.** 内联 DTD

请注意粗体标记：它与我们之前创建的 DTD 相同。但是，这次它被内联放置在 XML 文档中的 `<!DOCTYPE>` 声明内部。请注意，`<!DOCTYPE>` 声明必须位于 XML 标记的根元素之前。当您的 XML 文档很小并且您不想维护单独的 DTD 文件时，使用内联 DTD 会很方便。

### 外部 DTD

外部 DTD 存储在单独的文件中，通常带有 `.dtd` 扩展名。然后使用 `<!DOCTYPE>` 声明将 DTD 链接到 XML 文档。清单 5-10 显示了如何执行此操作。

```xml
<?xml version="1.0"?>
<!DOCTYPE Employees SYSTEM "Employees.dtd">
<Employees>
  <Employee employeeid="1">
    <FirstName>Nancy</FirstName>
    <LastName>Davolio</LastName>
    ...
  </Employee>
</Employees>
```

**清单 5-10.** 外部 DTD