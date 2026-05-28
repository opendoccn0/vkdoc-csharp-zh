# 如何使用 XSLT 转换 XML 文档

-   如何使用 `XslCompiledTransform` 转换 XML 文档

-   如何使用 XSLT 扩展对象

-   如何向 XSLT 样式表传递参数

-   如何在 XSLT 样式表中嵌入脚本

## XSLT 概述

XML 标记在投入使用之前通常需要经过转换。为了满足这一需求，W3C 引入了可扩展样式表语言（XSL）——一种用于表示 XML 文档样式表的标准。XSL 的设计初衷与用于 HTML 页面样式化的层叠样式表（CSS）类似。然而，随着时间的推移，W3C 意识到了转换 XML 文档的复杂性，因此将整个 XSL 标准拆分为 `XSLT`、`XPath` 和 `XSL-FO`。在这三个主要分支中，`XSLT` 专门用于转换 XML 文档。

> **注意**
>
> `XPath` 标准允许你查询和导航 XML 文档；第 4 章已介绍过 `XPath`。XSL 格式化对象（`XSL-FO`）用于格式化 XML 文档，不在本书讨论范围之内。

`XSLT` 由一系列元素和函数组成，它们共同使你能够转换 XML 文档。为了理解如何使用 `XSLT` 元素和函数，我们将看一个简单的示例。

假设你有一个如 6-1 所示的 XML 文档。如你所见，这正是我们所有示例中一直使用的同一个 `Employees.xml` 文件。

```
Nancy
Davolio
(206) 555-9857

Andrew
Fuller
(206) 555-9482

Janet
Leverling
(206) 555-3412

清单 6-1. 示例 XML 文档 (Employees.xml)
```

现在进一步假设你想在 Web 浏览器中显示这个 XML 文件，如图 6-1 所示。

![A160895_2_En_6_Fig1_HTML.jpg](img/A160895_2_En_6_Fig1_HTML.jpg)

**图 6-1.** 转换为 HTML 表格的 XML 文档

这意味着你想将 XML 标记转换为 HTML 标记。这种转换由 `XSLT` 完成。让我们看看具体是如何实现的。

6-2 展示了 `Employees.xslt`——一个将应用于 `Employees.xml` 的 `XSLT` 样式表。

```
Employee Listing

Employee ID
First Name
Last Name
Home Phone
Notes

清单 6-2. 用于将 Employees.xml 转换为 HTML 表格的 XSLT
```

`XSLT` 文件本身也是一个 XML 文档，正如顶部的 XML 处理指令所示。任何 `XSLT` 样式表的根元素必须是 `<xsl:stylesheet>`。一个 `XSLT` 样式表由一个或多个模板组成，这些模板由 `<xsl:template>` 元素标记。每个模板根据 `match` 属性的指示，作用于 XML 文件中的一个或多个元素。正斜杠 (`/`) 表示根元素。`match` 属性可以接受任何有效的 `XPath` 表达式。

在最外层的 `<xsl:template>` 元素内部，标记输出一个包含四列的 HTML 表格：Employee ID、First Name、Last Name 和 Notes。我们希望从文档中提取每个 `<employee>` 元素，并获取其属性和子元素的值。`<xsl:for-each>` 元素的工作方式类似于任何编程语言中的 `for each` 循环，它根据 `select` 属性中指定的条件选择一个节点集。在我们的示例中，由于我们要处理 `<employee>` 元素，因此 `select` 属性设置为 `employees/employee`。`<xsl:for-each>` 的 `select` 属性可以接受任何有效的 `XPath` 表达式。

在 `<xsl:for-each>` 结构内部，通过使用 `<xsl:value-of>` 元素来获取属性和元素的值。`<xsl:value-of>` 的 `select` 属性必须是任何有效的 `XPath` 表达式，该表达式返回要输出的值。请注意使用 `@employeeid` 来获取 `employeeid` 属性的值。因此，`employeeid` 属性和四个子元素（`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`）的值被输出到 HTML 表格的单元格中。

对于 `Employees.xml` 文件中的所有员工，都会重复相同的过程。

现在你已经熟悉了 `XSLT` 样式表，是时候将该样式表附加到 XML 文档上了。为此，你必须将 6-3 中所示的标记添加到 `Employees.xml` 文件中。

```
Nancy
...
清单 6-3. 将 XSLT 样式表附加到 XML 文档
```

请注意 `<?xml-stylesheet?>` 处理指令的使用。此处理指令表明所应用的样式表类型是 XSL，并且它位于 `href` 属性指定的 URL 处。将样式表附加到 XML 文档后，你可以在浏览器中查看该 XML 文件，应该会看到类似于图 6-1 的输出。

在接下来的章节中，你将学习 `XSLT` 的更多结构。

## 使用 `<xsl:apply-templates>` 应用模板

`<xsl:apply-templates>` 元素将模板应用于其 `select` 属性指定的元素。为了说明 `<xsl:apply-templates>` 的用法，我们将创建一个 `XSLT` 样式表，该样式表渲染来自 `Employees.xml` 的 XML 标记，如图 6-2 所示。

![A160895_2_En_6_Fig2_HTML.jpg](img/A160895_2_En_6_Fig2_HTML.jpg)

**图 6-2.** 通过应用模板渲染 `Employees.xml`

相应的样式表如 6-4 所示。

```
Employee Listing

Employee ID :

First Name :

Last Name :

Home Phone :

Remarks :

清单 6-4. 使用 <xsl:apply-templates>
```

这一次，最顶层的 `<xsl:template>` 元素包含一个 `<xsl:apply-templates>` 元素。如果 `<xsl:apply-templates>` 元素在没有 `select` 属性的情况下使用，则 `<xsl:apply-templates>` 会将匹配的模板应用于所有子元素。然后，`XSLT` 分别为 `<employee>`、`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 元素声明了五个模板。

`<employee>` 元素的模板实际上决定了其余模板的应用顺序。这是通过在 `<xsl:apply-templates>` 元素中指定 `select` 属性来实现的。`select` 属性可以包含任何有效的 `XPath` 表达式。

## 使用 `<xsl:if>` 进行条件分支

`XSLT` 标准提供了 `<xsl:if>` 元素，它相当于许多编程语言提供的 `if` 语句。假设你只想显示名字为 Nancy 的员工的详细信息。你可以通过使用 `<xsl:if>` 来实现这一点，如 6-5 所示。

```
Employee Listing

Employee ID
First Name
Last Name
Home Phone
Notes

>
>
清单 6-5. 使用 <xsl:if>
```

这与我们在第一个示例中使用的样式表相同，但这次它包含了 `<xsl:if>` 结构。`<xsl:if>` 的 `test` 属性用于测试特定条件。我们示例中的条件检查 `<firstname>` 元素的值 (`text()`) 是否为 `Nancy`。如果是 `Nancy`，则详细信息会输出到生成的 HTML 表格中。图 6-3 显示了应用上述样式表后 `Employees.xml` 文件的示例视图。

![A160895_2_En_6_Fig3_HTML.jpg](img/A160895_2_En_6_Fig3_HTML.jpg)

**图 6-3.** 使用 `<xsl:if>` 后的输出

## 使用 `<xsl:choose>` 和 `<xsl:when>` 进行条件分支

`<xsl:choose>` 和 `<xsl:when>` 元素相当于编程语言中使用的 `switch` 语句。使用我们的示例文件，假设你想在生成的 HTML 表格中显示一个名为 Qualification 的额外列。你想在员工的备注中搜索特定的资格，并据此在该额外列中显示它们。6-6 显示了完成此任务的样式表。

```
Employee Listing

Employee ID
First Name
Last Name
Home Phone
Notes
Qualification

BA (Arts)

BS (Science)

BTS (Other)

Unknown

清单 6-6. 使用 <xsl:choose> 和 <xsl:when>
```