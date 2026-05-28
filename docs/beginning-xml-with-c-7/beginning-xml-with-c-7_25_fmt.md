# XSD 模式规范

`XSD 模式`（或 XML 模式）是为定义 XML 结构提供标准化努力的成果。`XSD` 规范是 W3C 的推荐标准。`XSD` 的主要优势之一在于它支持数据类型。`XSD` 本身是一个 XML 文档，并且克服了 `DTD` 的大部分局限性。如果你正在为 XML 文档构建新的模式，应该使用 `XSD` 标准来创建，而不是 `DTD` 或 `XDR` 标准。`XSD` 在很大程度上已经取代了 `DTD` 以及其他定义 XML 文档元数据的方式。

## 为 XML 文档创建结构

既然你已经了解了定义 XML 结构的可能方式，那么让我们逐一实践这些方式。在本节中，你将使用 `DTD` 和 `XSD` 标准为同一个 `Employees.xml` 文档创建正式的结构。由于 `XDR` 现在被视为过时的标准，因此这里将不涉及 `XDR`。

### `Employees.xml` 的结构

你已经知道 `Employees.xml` 文件的外观。我们的目标是使用 `DTD` 和 `XSD` 标准来定义该文档的结构，以便后续能够验证该文档。`Employees.xml` 的结构如下：

*   根元素必须是 `<employees>`。
*   根元素可以包含零个或多个 `<employee>` 元素。
*   `<employee>` 元素必须有一个名为 `employeeid` 的属性。
*   `<employee>` 元素必须包含 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 子元素。
*   `<firstname>`、`<lastname>` 和 `<homephone>` 元素包含纯文本值。
*   `<notes>` 元素包含字符数据（`CDATA`）。
*   `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 子元素必须按相同顺序出现。

牢记上述要求，我们先创建 `DTD`，然后再创建 `XSD`。

## 创建 DTD

在本节中，你将学习如何创建一个 `DTD` 来表示 `Employees.xml` 文件的结构。清单 5-1 展示了该文档的完整 `DTD`。

```
清单 5-1.
Employees.xml 的 DTD
```

`DTD` 将 XML 文档的根元素定义为 `<employees>`。这是通过使用 `<!ELEMENT>` 声明完成的，该声明指定了元素的名称（本例中为 `employees`）以及其内部可以包含的内容。在本例中，`<employees>` 元素可以包含零个或多个 `<employee>` 元素，而不能包含任何其他元素或文本。通过将可接受的元素名称（本例中为 `employee`）放在方括号内来强制执行此约束。星号（`*`）表示可以在 `<employees>` 元素内放置零个或多个 `<employee>` 元素。与 `*` 类似，你还可以使用加号（`+`）和问号（`?`）。`+` 运算符表示该元素可以出现一次或多次，而 `?` 表示该元素是可选的。

接下来，我们使用相同的 `<!ELEMENT>` 声明来定义 `<employee>` 元素。由于 `<employee>` 元素必须包含 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 子元素，因此将它们指定为逗号分隔的列表。逗号分隔的元素列表必须按指定的顺序出现。如果你希望允许元素以任意顺序出现，可以使用管道符（`|`）代替逗号。

然后，文档定义了 `<employee>` 元素的每个子元素。为了表示这些元素包含纯字符数据且没有其他子元素，我们使用 `#PCDATA`，它代表纯字符数据。因此，`DTD` 强制规定 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 元素只能包含纯字符数据，不能包含标记或子元素。如果我们的元素既包含字符数据又包含子元素，我们可以使用 `ANY` 而不是 `#PCDATA`。同样，如果我们的元素是空的（即既不包含字符数据也不包含子元素），我们可以使用 `EMPTY`。

最后，`DTD` 使用 `<!ATTLIST>` 声明为 `<employee>` 元素定义了 `employeeid` 属性。`<!ATTLIST>` 声明接受正在定义属性的元素，后跟一个属性列表。标记中的 `CDATA` 表示属性值包含字符数据。你可以通过将属性类型指定为 `ID` 来将其标记为唯一标识符。声明中的 `#REQUIRED` 表示此属性是必需的，必须在文档中提供。

> 注意：
>
> 回想一下，在第 2 章中，我们使用了 `XmlDocument` 类的 `GetElementById()` 方法。此方法要求要搜索的元素应具有类型为 `ID` 的属性。

要创建 `DTD`，你可以使用 `Visual Studio IDE`。添加一个新的文本文件，并将其命名为 `Employees.dtd`。输入清单 5-1 中显示的整个标记并保存文件。在 `Visual Studio IDE` 中打开 `Employees.xml`，并在其顶部添加一个 `DOCTYPE` 声明，如清单 5-2 所示。

```
Nancy
...
清单 5-2.
将 DTD 附加到 XML 文档
```

如你所见，在 XML 文件的顶部，我们放置了 `<!DOCTYPE>` 声明。`<!DOCTYPE>` 声明用于将 `DTD` 附加到 XML 文件。`<!DOCTYPE>` 声明后面紧跟着 `<employees>`——文档的根元素。`SYSTEM` 标识符指定了为此 XML 文档提供结构的 `DTD` 文件的 URI。在本例中，它是 `employees.dtd`（假设 XML 文档和 `DTD` 位于同一文件夹中）。

> 注意：
>
> 与 `SYSTEM` 标识符类似，还有 `PUBLIC` 标识符，用于指定许多应用程序都可以使用的众所周知的公共模式。而 `SYSTEM` 标识符则用于指定特定于应用程序的模式（例如，本例中的 `employees.dtd`）。

你可能想知道为什么我们要在 `Visual Studio` 中创建 `DTD`。除了提供 `IntelliSense` 之外，它并没有多大帮助，不是吗？但在你下结论之前，请稍等片刻，因为它还有更多功能。现在，在你的项目中添加一个新的 XML 文件，然后向其中添加清单 5-2 中所示的 `<!DOCTYPE>` 声明。当你开始创建文档时，你会观察到 IDE 在 `IntelliSense` 中显示了各种元素和属性。图 5-1 展示了这个 `IntelliSense` 的外观。

IDE 还会在你输入时验证你的文档。如果你输入了违反 `DTD` 规则的标记或属性，它会显示错误消息。

![A160895_2_En_5_Fig1_HTML.jpg](img/A160895_2_En_5_Fig1_HTML.jpg)

图 5-1. 针对 DTD 的 Visual Studio IntelliSense

## 创建 XML 模式

在本节中，你将学习如何通过三种方式创建 `XSD` 模式：

*   使用 `Visual Studio IDE` 创建 XML 模式
*   使用 `Visual Studio IDE` 从现有 XML 文档创建 XML 模式
*   使用 `xsd.exe` 命令行工具（通常称为 XML 模式定义工具）创建 XML 模式

XML 模式通常存储在扩展名为 `.xsd` 的文件中。一个模式由多个部分组成，其中一些部分列在表 5-1 中。

**表 5-1.** XSD 模式的组成部分

| 部分名称 | 描述 |
| --- | --- |
| 元素 | 表示单个元素。 |
| 属性 | 表示元素的单个属性。 |
| 属性组 | 表示一组可以在复杂类型中进一步使用的属性。 |
| 简单类型 | 简单类型仅包含文本值，没有子元素——例如，字符串、数字、日期等。元素和属性都可以是简单类型。 |
| 复杂类型 | 复杂类型由一个或多个简单类型组成。只有元素可以是复杂类型。 |