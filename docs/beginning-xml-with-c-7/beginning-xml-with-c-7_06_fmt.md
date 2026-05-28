# XML 语法规则

在“什么是 XML？”一节中，你看到了一个 XML 文档的示例。但我并未谈及创建 XML 文档时需要遵循的任何规则。现在是时候讨论这些 XML 语法规则了。如果你曾使用过 HTML，你会发现 XML 的语法规则比 HTML 更为严格。然而，这种严格性并非坏事，因为这些规则有助于确保我们在解析、渲染或交换数据时不会出现错误。

在详细阐述规则之前，你需要熟悉 XML 文档的各个组成部分。请仔细观察图 1-3。

![A160895_2_En_1_Fig3_HTML.jpg](img/A160895_2_En_1_Fig3_HTML.jpg)
图 1-3. 典型 XML 文档的组成部分

第 1 行被称为处理指令。处理指令旨在向处理 XML 文档的应用程序提供某些信息。处理指令被包含在一对 `<?` 和 `?>` 中。图 1-3 中的 `xml` 处理指令有两个属性：`version` 和 `encoding`。W3C 对 XML 的推荐标准是 1.0 版本，因此 `version` 属性被设置为 `1.0`。

> **注意** 在进一步阅读 XML 规范时，你可能会遇到 XML 1.1。XML 1.0 和 XML 1.1 之间存在细微差别。然而，考虑到 1.0 版本的广泛接受度，大多数 XML 文档都倾向于使用该版本。当你使用 Visual Studio 添加新的 XML 文件时，其 `version` 属性会被设置为 `1.0`。你可以在 W3C 的官方网站上找到关于这些差异的更多详细信息。

第 2 行表示一条注释。注释可以出现在 XML 文档中 `xml` 处理指令之后的任何位置，并且可以跨越多行。

第 3 行包含 XML 文档的文档元素。一个 XML 文档有且仅有一个文档元素。XML 文档就像一棵倒置的树，文档元素位于根节点位置。因此，文档元素也被称为根元素。每个元素（无论是否为文档元素）都由一个开始标签和一个结束标签组成。开始标签是 `<customers>`，结束标签是 `</customers>`。

有必要指出三个术语之间的区别：元素、节点和标签。当你说元素时，你实际上是在谈论该元素的开始标签和结束标签的整体。当你说标签时，你是在谈论元素的开始标签或结束标签，具体取决于上下文。当你说节点时，你指的是一个元素及其所有内部内容，包括子元素和文本。

在 `<customers>` 元素内部，有两个 `<customer>` 节点。`<customer>` 元素有一个名为 `ID` 的属性。属性值用双引号括起来。`<customer>` 元素有三个子元素：`<name>`、`<email>` 和 `<comments>`。元素内部的文本值，例如 `<name>` 和 `<email>` 中的文本，通常被称为文本节点。有时，你想要放入节点内的文本内容可能包含特殊字符，例如 `<` 和 `>`。为了表示此类内容，你可以使用字符数据（`CDATA`）段。你放在 `CDATA` 段内的任何内容都将被视为字面字符串。图 1-3 中显示的 `<comments>` 标签说明了 `CDATA` 段的用法。

现在你有了这些背景知识，就可以开始了解 XML 语法的基本规则了。任何符合接下来提到的规则的 XML 文档都被称为格式良好的文档。

## 标记区分大小写

与某些编程语言（如 C#）一样，XML 标记是区分大小写的。这意味着 `<customer>`、`<Customer>` 和 `<CUSTOMER>` 都被视为不同的标签。

## 文档必须有且仅有一个根元素

一个 XML 文档必须有且仅有一个根元素。在前面的示例中，`<customers>` 元素就是根元素。请注意，XML 文档必须有一个根元素，这是强制性的。

## 开始标签必须有结束标签

每个开始标签都必须有一个对应的结束标签。在 HTML 中，这条规则并未被严格遵守——例如，像 `<br>`（换行）、`<hr>`（水平线）和 `<img>`（图像）这样的标签通常根本没有结束标签。在 XML 中，这就不算是格式良好的。对于不包含任何子元素或文本的元素，其结束标签可以使用更简短的表示法来编写。例如，假设 `<customer>` 标签不包含任何子元素，你可以将其写成 `<customer ID="C001"/>`。

## 开始标签和结束标签必须正确嵌套

在 HTML 中，关于正确嵌套标签的规则并未被严格遵守。例如，以下标记在浏览器中能正确显示：
```html
<p>Hello World</p>
```
然而，这在 XML 中是非法的，XML 中开始标签和结束标签的嵌套必须正确。上述标记在 XML 中的正确表示形式如下：
```xml
<p>Hello World</p>
```

### 属性值必须用引号括起来

在 HTML 中，属性值可以用引号括起来，也可以不用。例如，以下是 HTML 中的有效标记：
```html
<element attribute=value>
```
然而，这在 XML 中是不合法的。所有属性值都必须用引号括起来。因此，上述标记在 XML 中的可接受表示形式如下：
```xml
<element attribute="value">
```

### DTD 与 XML Schema

创建格式良好的 XML 文档只是问题的一部分。另一部分在于这些文档是否符合约定的结构，即 Schema。这正是文档类型定义（`DTD`）和 XML Schema 发挥作用的地方。

`DTD` 和 XML Schema 允许你将 XML 文档的结构传达给他人。例如，如果我让你创建一个 XML 文件，你会遵循什么结构？如何保证你创建的结构与我想象的一致？如果我给你提供该文档的 `DTD` 或 XML Schema，问题就解决了。这样，你就能确切地了解文档的外观、其元素、属性以及嵌套方式。

符合某个 `DTD` 或 XML Schema 的 XML 文档被称为**有效文档**。请注意，一个 XML 文档可以是格式良好的，但如果没有关联的 `DTD` 或 Schema，它可能不是有效的。

`DTD` 是一种较旧的验证 XML 文档的方式。如今，XML Schema（也称为 XML Schema Definition 或 `XSD`）因其提供的优势而更常用于验证 XML 文档。你将在第 5 章了解 `XSD` 相对于 `DTD` 的优势。在我们的讨论中，当谈到验证 XML 文档时，我指的是 XML Schema。

### 解析 XML 文档

XML 数据本身无法做任何事情；你需要处理这些数据才能做有意义的事情。正如我所说，处理 XML 文档的软件被称为解析器（或 XML 处理器）。XML 解析器允许你读取、写入和操作 XML 文档。根据处理 XML 文档的方式，XML 解析器可以分为三类：

- 基于 `DOM` 的解析器（`DOM` 代表文档对象模型）
- 基于 `SAX` 的解析器（`SAX` 代表 XML 简单 API）
- 拉模型解析器

`基于 DOM 的解析器`基于 W3C 的 DOM 建议，可能是最常见和最流行的。它们将你的 XML 文档视为一个倒置的树形结构。因此，图 1-3 中显示的 XML 文档将被 `DOM` 解析器视为图 1-4 所示。

![A160895_2_En_1_Fig4_HTML.jpg](img/A160895_2_En_1_Fig4_HTML.jpg)
图 1-4. XML 文档的 `DOM` 表示

基于 `DOM` 的解析器是读写解析器，这意味着你可以读取和写入 XML 文档。它们允许随机访问 XML 文档的任何特定节点，因此需要将整个 XML 文档加载到内存中。这也意味着基于 `DOM` 的解析器的内存占用较大。基于 `DOM` 的解析器也因其特性被称为`基于树的解析器`。

基于 `SAX` 的解析器不会一次性将整个 XML 文档读入内存。它们本质上是自上而下地串行扫描文档。当遇到文档的各个部分时，它们会触发事件，你可以处理这些事件来读取文档。`SAX` 解析器是只读解析器，这意味着你不能使用它们来修改 XML 文档。当你想要读取大型 XML 文档，且将此类文档加载到内存中不可取时，它们非常有用。这类解析器也被称为`基于事件的解析器`。

`拉模型解析器`顺序遍历 XML 文档。它们使用迭代器设计模式来创建迭代器。迭代器顺序访问文档的各个部分，例如元素和属性。你可以检查当前项的类型，以确定它是开始标签、结束标签还是文本节点。你还可以读取其属性。此外，你可以将迭代器移动到下一项。.NET Framework 的 `XmlReader` 就属于这一类。

解析器也可以分为`验证型`和`非验证型`。`验证型解析器`可以在解析文档时根据 `DTD` 或 XML Schema 验证 XML 文档。另一方面，`非验证型解析器`缺乏这种能力。

> **注意：** `LINQ to XML` 提供了一种在内存中读写 XML 文档的方式。你将在本章后面部分了解更多关于 `LINQ to XML` 的内容。第 13 章更详细地介绍了适用于 XML 数据操作的 `LINQ` 功能。

### XSLT

XML 解决了数据表示和交换的问题。然而，我们经常需要将这些 XML 数据转换为目标应用程序能够理解的格式。例如，如果你的目标是 Web 浏览器，则 XML 数据在浏览器中显示之前必须转换为 HTML。

# XML 在 .NET Framework 中的应用

## 引言

另一个例子是企业对企业（B2B）应用程序。假设应用程序 A 从最终用户那里捕获订单数据，并以某种 XML 格式表示。然后，这些数据需要发送给属于另一家企业的应用程序 B。应用程序 A 生成的 XML 格式很可能与应用程序 B 所需的格式不同。在这种情况下，你需要将源 XML 数据转换为目标系统可接受的格式。简而言之，在实际场景中，你需要将 XML 数据从一种形式转换为另一种形式。

这正是 `XSLT` 的用武之地。`XSLT` 代表可扩展样式表语言转换，它允许你将 XML 文档从一种形式转换为另一种形式。图 1-5 展示了这种转换是如何发生的。

![A160895_2_En_1_Fig5_HTML.jpg](img/A160895_2_En_1_Fig5_HTML.jpg)

`图 1-5.` 使用 `XSLT` 进行 XML 转换

### XPath

在 XML 文档中搜索和定位特定元素是一项相当常见的任务。`XPath` 是一种表达式语言，允许你在 XML 文档中导航元素和属性。`XPath` 包含各种 `XPath` 表达式和函数，你可以使用它们来查找和选择匹配特定模式的元素和属性。`XPath` 也是 W3C 的一项推荐标准。图 1-6 展示了 `XPath` 如何工作的一个示例。

![A160895_2_En_1_Fig6_HTML.jpg](img/A160895_2_En_1_Fig6_HTML.jpg)

`图 1-6.` 使用 `XPath` 选择节点

### .NET Framework

微软的 .NET Framework 是一个用于构建基于 Windows 和 Web 的应用程序、组件和服务的平台。图 1-7 展示了 .NET Framework 的堆栈。

![A160895_2_En_1_Fig7_HTML.jpg](img/A160895_2_En_1_Fig7_HTML.jpg)

`图 1-7.` .NET Framework 的堆栈

在最底层，你有操作系统。就 .NET Framework 而言，你的操作系统将是 Windows 的各种版本之一，例如 Windows 7、Windows 8.x 或 Windows 10。

> `注意：` 不要将 .NET Framework 与 `.NET Core` 混淆。它们是不同的框架。.NET Framework 在 Windows 平台上运行，而 `.NET Core` 是一个模块化的跨平台框架。本书中我们不使用 `.NET Core`。因此，在整本书中，当我说 .NET 时，我指的是适用于 Windows 的 .NET Framework。

在操作系统之上，是通用基础设施层，由 JIT 编译器、语言和其他运行时组件组成。该层是.NET Framework 的核心，为所有.NET 应用程序提供执行环境和运行时服务。该层的一些职责包括 JIT 编译、内存管理、线程管理和安全检查。

> `注意：` 本节仅讨论.NET Framework 的基础知识，以帮助您复习相关主题。对.NET Framework 及其架构的详细讨论超出了本书的范围。

在通用基础设施层之上，安装了一个庞大的类库集合，称为基类库（Base Class Library）。基类库提供了执行应用程序中几乎所有操作所需的类。它包括用于文件输入/输出（I/O）、数据库访问、XML 操作、Web 编程、Socket 编程等许多功能的类。如果您正在开发一个有用的.NET 应用程序，您很可能会使用基类库中的一个或多个类。

顶层由各种应用程序模型组成。一些选择包括 Windows Forms、Windows Presentation Foundation 和 ASP.NET。在本书中，您主要开发基于 Windows Forms 的应用程序。

要开发这些应用程序，您需要使用 Visual Studio。因此，编写代码、编译项目、调试代码等任务都在 Visual Studio IDE 中完成。

## .NET Framework 与 XML

.NET Framework 基类库提供了丰富的类集，允许您处理 XML 数据。.NET Framework 与 XML 的关系并不仅限于此。还有许多其他功能使用了 XML。这些功能包括：

- XML 解析
- XML 转换
- .NET 配置文件
- `ADO.NET`
- `ASP.NET` Web Forms 服务器控件
- XML 序列化
- Web 服务、WCF 服务和 Web API
- XML 文档
- XAML 标记
- SQL Server XML 功能

在本节中，您将简要了解这些功能中的每一个。

## 程序集和命名空间

来自基类库的与 XML 相关的类物理上位于名为 `System.Xml.dll` 的程序集中。该程序集包含多个命名空间，这些命名空间封装了各种与 XML 相关的类。LINQ to XML 类物理上位于 `System.Xml.Linq.dll` 程序集中。在以下各节中，您将简要了解这些程序集中的一些重要命名空间。

### System.Xml 命名空间

`System.Xml` 命名空间是最重要的命名空间之一。它提供了用于读取和写入 XML 文档的类。诸如 `XmlDocument` 之类的类代表了.NET Framework 基于 DOM 的解析器，而诸如 `XmlTextReader` 和 `XmlTextWriter` 之类的类则允许您快速读取和写入 XML 文档。该命名空间还包含表示 XML 文档各个部分的类；这些类包括 `XmlNode`、`XmlElement`、`XmlAttribute` 和 `XmlText`。我们将在本书中多次使用这些类。

### System.Xml.Schema 命名空间

`System.Xml.Schema` 命名空间包含各种允许您处理架构的类。.NET 的整个架构对象模型（SOM）由该命名空间中的类定义。这些类包括 `XmlSchema`、`XmlSchemaElement`、`XmlSchemaComplexType` 等。

### System.Xml.XPath 命名空间

`System.Xml.XPath` 命名空间提供了用于查找和选择 XML 文档子集的类和枚举。这些类提供了一种基于游标的模型，用于导航和编辑所选内容。这些类包括 `XPathDocument`、`XPathExpression`、`XPathNavigator`、`XPathNodeIterator` 等。

### System.Xml.Xsl 命名空间

`System.Xml.Xsl` 命名空间提供了对 XSLT 转换的支持。通过使用该命名空间中的类，您可以将 XML 数据从一种形式转换为另一种形式。该命名空间提供的类包括 `XslCompiledTransform`、`XslTransform`、`XsltSettings` 等。

### System.Xml.Serialization 命名空间

`System.Xml.Serialization` 命名空间提供了用于将对象序列化和反序列化为 XML 格式以及从 XML 格式反序列化对象的类和属性。这些类广泛用于 Web 服务基础设施中。该命名空间提供的主要类是 `XmlSerializer`。该命名空间还提供了一些常用的属性类，例如 `XmlAttributeAttribute`、`XmlRootAttribute`、`XmlTextAttribute` 等。

### System.Xml.Linq 命名空间

`System.Xml.Linq` 命名空间包含与 LINQ to XML 功能相关的类。使用这些类，您可以高效且轻松地操作 XML 文档和片段。您可以完成的一些重要任务包括：从文件或流加载 XML、通过代码创建 XML 树、使用 LINQ 运算符查询 XML 树、修改 XML 树、根据架构验证 XML 树以及转换 XML 树。`System.Xml.Linq` 命名空间中一些常用的类是 `XDocument`、`XElement`、`XNode`、`XAttribute` 和 `XText`。

## .NET Framework 的经典 XML 解析模型

前面的章节讨论了三种类型的解析器：基于 DOM 或树的解析器、基于 SAX 或事件的解析器以及拉取模型解析器。在这三种模型中，.NET Framework 支持两种。

在.NET Framework 中，您可以将 XML 解析器分为两类：

- 基于 DOM 的解析器
- 基于拉取模型或读取器模型的解析器

首先您可能会注意到缺少基于 SAX 的解析器。但不用担心，基于读取器的解析器以更高效的方式提供了类似的功能。

.NET Framework 的基于 DOM 的解析器主要由一个名为 `XmlDocument` 的类表示。通过使用此解析器，您可以像使用任何其他基于 DOM 的解析器一样加载、读取和修改 XML 文档。

基于读取器的解析器使用基于游标的方法来扫描 XML 文档。这些解析器的核心类是 `XmlReader`。您还可以使用 `XmlWriter` 来写入 XML 文档。这两个类是抽象类，其他类（例如 `XmlTextReader` 和 `XmlTextWriter`）继承自它们。如果您愿意，也可以创建自己的读取器和写入器。

因此，总结一下，.NET Framework 支持 DOM 解析，并提供了基于读取器模型的解析器。我将在后续章节中详细讨论这些解析器。

## .NET Framework 的基于 LINQ 的解析模型

语言集成查询（LINQ）是一组功能，允许您以统一的方式查询内存中的集合、数据库和 XML 文档。这意味着，无论底层数据源是什么，您的代码都将以相同的方式查询数据。LINQ 有三种形式：
- LINQ to Objects
- LINQ to ADO.NET
- LINQ to XML

LINQ to Objects 提供了一组标准查询运算符，用于查询内存中的对象。内存中的对象必须实现`IEnumerable<T>`接口。最常见的查询对象是泛型`List`和`Dictionary`对象。

LINQ to ADO.NET 提供了一组用于处理关系数据库数据的功能。LINQ to ADO.NET 有三种形式：LINQ to `DataSet`，它允许您查询 ADO.NET `DataSet`对象；LINQ to SQL，它允许您查询诸如 SQL Server 之类的关系数据库；以及 LINQ to Entities，它允许您查询 Entity Framework 实体。