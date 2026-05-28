# 向 XML 文档添加新员工

添加新员工的代码比我们之前的示例要长一些，但也更有趣。现在你将学习如何从头开始创建 XML 文档内容。创建元素、属性、文本节点和 `CDATA` 部分都将在本节中揭晓。

首先，让我们数一数为了向 XML 文档添加新员工需要创建的元素、属性和节点。以下是需要添加的节点列表：

- 一个 `<employee>` 元素
- 一个 `<firstname>` 元素
- 一个 `<lastname>` 元素
- 一个 `<homephone>` 元素
- 一个 `<notes>` 元素
- 一个用于 `<employee>` 元素的 `employeeid` 属性
- 一个用于 `<firstname>` 值的文本节点
- 一个用于 `<lastname>` 值的文本节点
- 一个用于 `<homephone>` 值的文本节点
- 一个用于 `<notes>` 值的 `CDATA` 部分

请注意一个重要事项：作为 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 元素值出现的文本也被视为一个节点。

实现员工添加的完整代码如代码清单 2-16 所示。

```
private void button1_Click(object sender, EventArgs e)
{
    XmlElement employee = doc.CreateElement("employee");
    XmlElement firstname = doc.CreateElement("firstname");
    XmlElement lastname = doc.CreateElement("lastname");
    XmlElement homephone = doc.CreateElement("homephone");
    XmlElement notes = doc.CreateElement("notes");
    XmlAttribute employeeid = doc.CreateAttribute("employeeid");
    employeeid.Value = comboBox1.Text;
    XmlText firstnametext = doc.CreateTextNode(textBox1.Text);
    XmlText lastnametext = doc.CreateTextNode(textBox2.Text);
    XmlText homephonetext = doc.CreateTextNode(textBox3.Text);
    XmlCDataSection notestext = doc.CreateCDataSection(textBox4.Text);
    employee.Attributes.Append(employeeid);
    employee.AppendChild(firstname);
    employee.AppendChild(lastname);
    employee.AppendChild(homephone);
    employee.AppendChild(notes);
    firstname.AppendChild(firstnametext);
    lastname.AppendChild(lastnametext);
    homephone.AppendChild(homephonetext);
    notes.AppendChild(notestext);
    doc.DocumentElement.AppendChild(employee);
    doc.Save($"{Application.StartupPath}\\employees.xml");
    UpdateLabel();
}
代码清单 2-16. 添加新节点
```

该代码通过使用 `XmlDocument` 类的 `CreateElement()` 方法创建了五个元素。这五个元素是 `<employee>`、`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`。`CreateElement()` 方法接受元素的标签名称，并返回一个 `XmlElement` 类型的对象。请注意，`XmlElement` 继承自 `XmlNode` 类。

属性由 `XmlAttribute` 类表示，并使用 `XmlDocument` 类的 `CreateAttribute()` 方法创建。`CreateAttribute()` 方法接受属性名称作为参数，在本例中为 `employeeid`。属性的值可以通过设置 `XmlAttribute` 类的 `Value` 属性来赋值。

代码接着创建了三个文本节点，分别表示 `<firstname>`、`<lastname>` 和 `<homephone>` 元素的值。文本节点由一个名为 `XmlText` 的类表示。为了创建这些文本节点，代码使用了 `XmlDocument` 类的 `CreateTextNode()` 方法。`CreateTextNode()` 方法接受文本节点的值作为参数。

正如我之前所说，`<notes>` 元素包含字符数据（`CDATA`），而 `CDATA` 部分由一个名为 `XmlCDataSection` 的类表示。和之前一样，我们通过使用 `XmlDocument` 类的 `CreateCDataSection()` 方法来创建 `CDATA` 部分。

至此，元素、属性和节点的创建就完成了。然后，代码根据所需的 XML 结构，将各个元素嵌套起来。

`XmlNode` 的所有属性都存储在其 `Attributes` 集合中。要将 `employeeid` 属性添加到 `<employee>` 元素，需要使用 `Attributes` 集合的 `Append()` 方法。`Append()` 方法接受一个 `XmlAttribute` 类的实例。

`XmlNode` 类的 `AppendChild()` 方法接受另一个 `XmlNode`，并将其作为调用 `AppendChild()` 方法的节点的子节点。代码在 `<employee>` 元素上调用了 `AppendChild()` 方法，并将剩余的所有四个元素添加为其子节点。

接下来，代码使用相同的 `AppendChild()` 方法，将所有文本节点和 `CDATA` 部分添加到它们各自的父节点中。

最后，整个 `<employee>` 节点被追加到 `DocumentElement`，即 `<employees>` 根节点。由于我们向文档添加了一个新节点，因此需要使用 `Save()` 方法将更改后的文档保存到磁盘。

## 使用辅助方法

在前面的代码中，我们频繁使用了两个辅助方法：`FillControls()` 和 `UpdateLabel()`。这些方法如代码清单 2-17 所示。

```
private void FillControls()
{
    XmlNode node = doc.DocumentElement.ChildNodes[CurrentNodeIndex];
    comboBox1.Text = node.Attributes["employeeid"].Value;
    textBox1.Text = node.ChildNodes[0].InnerText;
    textBox2.Text = node.ChildNodes[1].InnerText;
    textBox3.Text = node.ChildNodes[2].InnerText;
    textBox4.Text = node.ChildNodes[3].InnerText;
    UpdateLabel();
}
private void UpdateLabel()
{
    label6.Text = $"Employee {(CurrentNodeIndex + 1)} of {doc.DocumentElement.ChildNodes.Count}";
}
代码清单 2-17. 应用程序中使用的辅助方法
```

`FillControls()` 方法获取对要显示的 `<employee>` 节点的引用。该节点的索引由 `CurrentNodeIndex` 变量指示。`employeeid` 从节点的 `Attributes` 集合中检索，并显示在组合框中。其他文本框则分别用 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 的 `InnerText` 填充。

`UpdateLabel()` 方法只是将导航状态标签的 `Text` 属性设置为当前员工索引。

## 处理空白字符

你已经学习了如何使用`XmlDocument`及相关类来读写XML文档。在各种操作中，我们几乎从未关心过空白字符。空白字符包括空格、制表符、回车符等。默认情况下，当你加载文档（通过`Load()`方法或`LoadXml()`方法）或保存文档（使用`Save()`方法）时，`XmlDocument`类会忽略所有空白字符。你可以通过一个名为`PreserveWhitespace`的布尔属性来切换此行为。将此属性设置为`true`将保留空白字符，而设置为`false`则会忽略它们。

为了了解`PreserveWhitespace`属性带来的差异，让我们创建一个如图 2-8 所示的简单应用程序。

![A160895_2_En_2_Fig8_HTML.jpg](img/A160895_2_En_2_Fig8_HTML.jpg)

图 2-8. PreserveWhiteSpace 属性的重要性

该应用程序包含一个复选框，允许你切换是否保留空白字符。当你单击“加载文档”按钮时，它会使用`Load()`方法加载`Employees.xml`文件，并在消息框中显示全部内容。

“加载文档”按钮的`Click`事件处理程序中的代码如代码清单 2-18 所示。

```
private void button1_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    doc.PreserveWhitespace = checkBox1.Checked;
    doc.Load($"{Application.StartupPath}\\employees.xml");
    MessageBox.Show(doc.InnerXml);
}
```
代码清单 2-18. 加载文档

代码创建了一个`XmlDocument`类的实例，并将其`PreserveWhitespace`属性设置为通过复选框选中的属性值。这意味着如果用户选中复选框，将赋值为`true`；否则，将赋值为`false`。然后，通过`Load()`方法加载`Employees.xml`文件。文件的完整内容通过`XmlDocument`实例的`InnerXml`属性获取，并显示在消息框中。

图 2-9 显示了取消选中复选框时显示的消息框。相比之下，图 2-10 显示了选中复选框时的消息框。

![A160895_2_En_2_Fig10_HTML.jpg](img/A160895_2_En_2_Fig10_HTML.jpg)

图 2-10. 将`PreserveWhitespace`属性设置为`true`时的输出

![A160895_2_En_2_Fig9_HTML.jpg](img/A160895_2_En_2_Fig9_HTML.jpg)

图 2-9. 将`PreserveWhitespace`属性设置为`false`时的输出

你可以看到区别：第二个消息框显示空白字符被保留了。

`PreserveWhitespace`属性会影响你的解析逻辑吗？这个问题的答案是肯定的。为了说明该属性对文档解析的影响，让我们修改前面的应用程序，如清单 2-19 所示。

```
private void button1_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    doc.PreserveWhitespace = checkBox1.Checked;
    doc.Load($"{Application.StartupPath}\\employees.xml");
    MessageBox.Show($"Employee node contains {doc.DocumentElement.ChildNodes.Count} child nodes");
}
```
清单 2-19. `PreserveWhitespace`属性的影响

前面的代码与之前的示例几乎相同，但这次消息框显示的是文档元素（即根节点`<employees>`）的子节点总数。请参见图 2-11 和图 2-12，分别对应`PreserveWhitespace`属性设置为`false`和`true`时的结果消息框。

![A160895_2_En_2_Fig12_HTML.jpg](img/A160895_2_En_2_Fig12_HTML.jpg)

图 2-12. `PreserveWhitespace`属性为`true`时的结果

![A160895_2_En_2_Fig11_HTML.jpg](img/A160895_2_En_2_Fig11_HTML.jpg)

图 2-11. `PreserveWhitespace`属性为`false`时的结果

感到惊讶吗？我们的文档中有三个`<employee>`元素。这意味着`<employees>`节点有三个子节点。图 2-11 中的消息框与此事实一致。然而，当你将`PreserveWhitespace`属性设置为`true`时，消息框显示`<employees>`元素有七个子节点。保留空白字符为`<employees>`元素增加了四个子节点。这些额外的节点类型为`XmlWhiteSpace`。如果你通过索引访问各种节点，切换空白字符设置可能会导致逻辑失败。还有一个与空白字符相关的类：`XmlSignificantWhitespace`。`XmlSignificantWhitespace`类表示混合内容节点中标记之间的空白字符。

理解`XmlWhiteSpace`和`XmlSignificantWhitespace`之间的区别非常重要。请考虑清单 2-20 中显示的标记。

```
<root>
    <fullname>Nancy Davolio</fullname>
    <address>
507 - 20th Ave. E.
Apt. 2A
Seattle,
WA 98122
USA
    </address>
</root>
```
清单 2-20. 理解`XmlWhiteSpace`和`XmlSignificantWhiteSpace`类之间的区别

在清单 2-20 显示的标记中，有几个空白区域。首先，标签之间（如`<root>`、`<fullname>`和`<address>`）存在空白字符。请记住，在 XML 中，回车和换行也被视为空白字符。各种元素之间的空白字符主要用于提高文档的可读性，由`XmlWhiteSpace`类表示。其次，`<address>`节点的内容中嵌入了空白字符。例如，在文本`Seattle`以及`WA 98122`之后有回车和换行。这种类型的空白字符由`XmlSignificantWhiteSpace`类表示。

## 处理命名空间

XML 命名空间的概念类似于.NET 命名空间。XML 命名空间允许你通过唯一限定 XML 文档中使用的元素和属性名称，将元素标识为单个组（命名空间）的一部分。每个命名空间由一个统一资源标识符（URI）标识。这允许开发人员将来自不同数据结构的信息组合到单个 XML 文档中，而不会在元素名称之间引起歧义和混淆。

例如，假设你有两个 XML 片段，一个与员工相关，另一个与客户相关。进一步假设这两个片段都包含一个名为`<name>`的标签。问题是，当你将它们混合在一起时，`<name>`标签就会产生歧义。XML 命名空间在这种情况下就派上了用场。

为了了解.NET Framework 如何为 XML 命名空间提供支持，我们将修改`Employees.xml`，如清单 2-21 所示。

```xml
<employees xmlns:emp="http://localhost/employees">
    <emp:name>Nancy</emp:name>
    <emp:surname>Davolio</emp:surname>
    <emp:phone>(206) 555-9857</emp:phone>
    <emp:name>Andrew</emp:name>
    <emp:surname>Fuller</emp:surname>
    <emp:phone>(206) 555-9482</emp:phone>
    <emp:name>Janet</emp:name>
    <emp:surname>Leverling</emp:surname>
    <emp:phone>(206) 555-3412</emp:phone>
</employees>
```
清单 2-21. 带有命名空间的 XML 文档

这是同一个文档，但我们为其添加了一个命名空间。请看以粗体显示的标记。在根元素`<employees>`中，我们指定了一个名为`emp`的 XML 命名空间，其 URI 为`http://localhost/employees`。虽然使用 URL 作为命名空间 URI 是一种常见做法，但任何唯一的字符串都可以。请注意，所有标签名称都以`emp`为前缀。你可以通过使用`XmlNode`类的三个属性来访问命名空间详细信息：`NamespaceURI`、`Prefix`和`LocalName`。

为了说明如何使用这些属性，我们将开发一个如图 2-13 所示的应用程序。

![A160895_2_En_2_Fig13_HTML.jpg](img/A160895_2_En_2_Fig13_HTML.jpg)

图 2-13. 检索命名空间详细信息

该应用程序加载新版本的`Employees.xml`，并提取文档元素的`NamespaceURI`、`Prefix`和`LocalName`属性。命名空间详细信息显示在标签中。清单 2-22 显示了“加载文档”按钮的`Click`事件处理程序。

## 理解 XmlDocument 类的事件

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    doc.Load($"{Application.StartupPath}\\employees.xml");
    label4.Text = doc.DocumentElement.NamespaceURI;
    label5.Text = doc.DocumentElement.Prefix;
    label6.Text = doc.DocumentElement.LocalName;
}
```

清单 2-22. 检索命名空间详细信息

代码通过`Load()`方法加载`employees.xml`文件。然后，它简单地检索`NamespaceURI`、`Prefix`和`LocalName`属性的值。需要注意的一点是，这三个属性是只读属性。如果你想写入这些详细信息，则必须在从`XmlDocument`类创建属性、元素和节点时提供它们。`XmlDocument`类的方法（如`CreateElement()`和`CreateAttribute()`）具有允许你指定命名空间详细信息的适当重载。

每当修改 XML 文档时，`XmlDocument`类都会引发多个事件。这些事件遵循前置和后置模式。前置事件在实际操作之前引发，而后置事件则在操作完成后引发。表 2-3 总结了这些事件。

表 2-3. `XmlDocument`类的事件

| 事件名称 | 描述 |
| --- | --- |
| `NodeChanging` | 当属于此文档的节点的值即将被更改时引发此事件。 |
| `NodeChanged` | 当属于此文档的节点的值已被更改时引发此事件。 |
| `NodeRemoving` | 当属于此文档的节点即将从文档中移除时引发此事件。 |
| `NodeRemoved` | 当属于此文档的节点已从其父节点中移除时引发此事件。 |
| `NodeInserting` | 当属于此文档的节点即将插入到另一个节点时引发此事件。 |
| `NodeInserted` | 当属于此文档的节点已插入到另一个节点时引发此事件。 |

上表中指定的每个事件都会接收一个类型为`XmlNodeChangedEventArgs`的事件参数。`XmlNodeChangedEventArgs`类提供了几个属性。其中一些列在表 2-4 中。

表 2-4. `XmlNodeChangedEventArgs`类的属性

| 属性 | 描述 |
| --- | --- |
| `Action` | 提供有关导致节点更改的操作的信息。此属性是`XmlNodeChangedAction`类型的枚举。可能的值包括`Change`、`Remove`和`Insert`。 |
| `OldParent` | 返回操作前正在更改的节点的父`XmlNode`。 |
| `NewParent` | 返回操作后正在更改的节点的父`XmlNode`。 |
| `OldValue` | 返回操作前节点的值。 |
| `NewValue` | 返回操作完成后节点的值。 |
| `Node` | 返回一个`XmlNode`对象，表示受影响的节点。 |

为了演示其中一些事件的实际效果，我们将修改之前开发的同一个员工数据录入应用程序。

修改`Form_Load`事件处理程序，如清单 2-23 所示。

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    doc.Load($"{Application.StartupPath}\\employees.xml");
    doc.NodeChanged += new XmlNodeChangedEventHandler(doc_NodeChanged);
    doc.NodeInserted += new XmlNodeChangedEventHandler(doc_NodeInserted);
    doc.NodeRemoved += new XmlNodeChangedEventHandler(doc_NodeRemoved);
    foreach (XmlNode node in doc.DocumentElement.ChildNodes)
    {
        comboBox1.Items.Add(node.Attributes["employeeid"].Value);
    }
    FillControls();
}
```

清单 2-23. 附加事件处理程序

请注意以粗体标记的行。代码分别将事件处理程序附加到`NodeChanged`、`NodeRemoved`和`NodeInserted`事件。这些事件的委托类型为`XmlNodeChangedEventHandler`。

清单 2-24 中的代码展示了这些事件处理程序。

```csharp
void doc_NodeRemoved(object sender, XmlNodeChangedEventArgs e)
{
    MessageBox.Show($"节点 {e.Node.Name} 已成功移除！");
}
void doc_NodeInserted(object sender, XmlNodeChangedEventArgs e)
{
    MessageBox.Show($"节点 {e.Node.Name} 已成功添加！");
}
void doc_NodeChanged(object sender, XmlNodeChangedEventArgs e)
{
    MessageBox.Show($"节点 {e.Node.Name} 已成功更改！");
}
```

清单 2-24. 处理`XmlDocument`类的事件

每个事件处理程序中的代码只是在一个消息框中显示受影响的节点。要测试这些事件，您需要运行应用程序并尝试更新、删除和添加新员工。您会发现，每次执行此类操作时，都会引发`NodeChanged`、`NodeRemoved`和`NodeInserted`事件。图 2-14 显示了应用程序的示例运行结果。

![A160895_2_En_2_Fig14_HTML.jpg](img/A160895_2_En_2_Fig14_HTML.jpg)

图 2-14. 处理`XmlDocument`类的事件

## 总结

本章详细介绍了`XmlDocument`类——.NET 框架的 DOM 解析器。您还使用了其他几个类，包括`XmlNode`、`XmlElement`、`XmlAttribute`和`XmlText`。您学习了如何加载 XML 文档、如何导航文档、如何读取内容以及最后如何修改它们。您还学习了如何处理空白和命名空间。最后，您处理了当您以某种方式更改文档时引发的`XmlDocument`的各种事件。

您可以基于目前所学的内容进行扩展。例如，您可以通过继承`XmlDocument`和其他类来创建自己的自定义扩展。虽然这种需求很少见，但可以通过继承这些类并添加额外的属性和方法来完成。

## 3. 读取和写入 XML 文档

第 2 章让您详细了解了 .NET 框架的 DOM 解析器，即`XmlDocument`类。您还了解了何时使用 DOM 解析器。在本章中，您将学习 XML 读取器和写入器类。讨论的主题包括以下内容：
*   使用读取器和写入器类
*   了解何时使用这些类而不是 DOM
*   使用`XmlTextReader`类读取 XML 文档
*   使用`XmlTextWriter`类写入 XML 文档
*   处理非文本数据

### 什么是 XML 读取器和写入器？

基于 DOM 的解析器最适合修改较小的 XML 文档。然而，对于大型 XML 文档，DOM 访问可能会在内存占用和性能方面带来问题。在这种情况下，必须采用一种替代方案，以便我们能够不受这些限制地读取和写入 XML 文档。传统上，基于 SAX 规范的事件驱动解析器用于处理此类场景。然而，.NET 的解决方案略有不同。

.NET 框架以名为`XmlReader`的类的形式提供了一个拉模型解析器。`XmlReader`以只向前的方式提供对 XML 文档的只读访问。虽然 SAX 和`XmlReader`听起来相似，但它们的行为不同。任何基于 SAX 的解析器本质上都是在遇到 XML 文档的各个部分时引发事件。因此它基于推模型工作。另一方面，`XmlReader`类允许您遍历文档并访问所需的内容，而不是引发事件。因此它使用拉模型。正如您稍后将看到的，从开发角度来看，这种拉模型更加灵活。`XmlReader`类不会将整个文档加载到内存中，从而实现了较小的内存占用。由于它是只读的，因此速度也更快。

正如`XmlReader`允许您读取 XML 文档一样，一个名为`XmlWriter`的类允许您写入 XML 文档。与`XmlReader`一样，`XmlWriter`也使用只向前模型。但是，它提供只写功能。

# XmlReader与XmlWriter详解

`XmlReader`和`XmlWriter`类是抽象类。这意味着您将无法在代码中直接实例化并使用它们。幸运的是，`System.Xml`命名空间包含两个继承自这些基类的现成类。这些类是`XmlTextReader`和`XmlTextWriter`。前者继承自`XmlReader`，而后者继承自`XmlWriter`。

### 何时使用读取器和写入器

在上一节中，您了解到在处理大型XML文档时，DOM解析器是一个糟糕的选择。通常，可以说`XmlReader`更适合以下情况：

-   您只需要读取文档。
-   文档非常庞大。
-   您需要保持较小的内存占用。
-   您要处理许多体积相当大的XML文档。
-   您不希望随机访问文档的各个部分。

同样，`XmlWriter`更适合以下情况：

-   您只想写入内容。
-   您希望保持较小的内存占用。
-   您正在编写大型XML文档并寻求更好的性能。

## Reader类

如您所见，`XmlReader`是一个抽象类。这意味着您不能在应用程序中直接实例化它；您必须继承它才能使用它。幸运的是，.NET Framework提供了三种`XmlReader`类的实现，您可以在代码中使用。本节将简要讨论这些实现。

### `XmlTextReader`类

`XmlTextReader`类可用于解析XML文档。该类具有非常快速的解析能力。它会检查底层文档格式是否良好，但不会根据DTD或Schema对其进行验证。

### `XmlValidatingReader`类

`XmlValidatingReader`类可以根据DTD或Schema验证XML文档。

### `XmlNodeReader`类

`XmlNodeReader`类允许您从DOM树中读取XML数据。`XmlNodeReader`的构造函数接受一个`XmlNode`类型的参数。这个`XmlNode`可以作为XPath查询的结果或直接从DOM文档中获得。在属性和方法方面，`XmlNodeReader`类与`XmlTextReader`类非常相似。

## 使用`XmlTextReader`读取XML文档

在本节中，您将学习以下内容：

-   如何使用`XmlTextReader`类打开XML文档
-   如何读取和访问内容
-   如何处理空白
-   如何使用名称表
-   如何处理命名空间

让我们从打开XML文档开始。在我们的示例中，我们将使用本书前面使用的同一个`Employees.xml`文件。

### 打开XML文档

为了说明如何打开XML文档进行读取，我们将开发一个如图[3-1]所示的Windows窗体应用程序。

![A160895_2_En_3_Fig1_HTML.jpg](img/A160895_2_En_3_Fig1_HTML.jpg)

`图 3-1.`使用`XmlTextReader`读取XML文档

该应用程序允许您选择打开文档的位置。可能的位置是URL、流或字符串。根据选择，您需要在文本框中输入URL、文件名或XML字符串，然后单击“打开文档”按钮。单击“打开文档”按钮将打开文档并显示一条成功消息框。

`XmlReader`类可以从URL或流中读取XML文档。流可以是任何类型的流，例如`FileStream`或`MemoryStream`。要读取字符串，首先需要将字符串读入`MemoryStream`，然后将此`MemoryStream`提供给`XmlReader`类。清单[3-1]中的代码展示了这三种技术。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XmlTextReader reader;
    if (radioButton1.Checked)
    {
        reader = new XmlTextReader(textBox1.Text);
    }
    if (radioButton2.Checked)
    {
        FileStream stream=File.OpenRead(textBox1.Text);
        reader = new XmlTextReader(stream);
        //some processing code
        stream.Close();
        reader.Close();
    }
    if (radioButton3.Checked)
    {
        MemoryStream ms=new MemoryStream();
        byte[] data=ASCIIEncoding.ASCII.GetBytes(textBox1.Text);
        ms.Write(data,0,data.Length);
        reader = new XmlTextReader(ms);
        //some processing code
        ms.Close();
        reader.Close();
    }
    MessageBox.Show("XML Document Opened Successfully!");
}
```

`清单 3-1.`在`XmlTextReader`中加载XML文档

**注意**

在编写上述代码之前，请确保导入`System.Xml`和`System.IO`命名空间。`XmlTextReader`类位于`System.Xml`命名空间中，`MemoryStream`类位于`System.IO`命名空间中。

该代码声明了一个`XmlTextReader`类型的变量。然后检查选择了哪个单选按钮。如果用户想要使用URL，则通过在构造函数中传递URL来创建`XmlTextReader`的新实例。

如果用户决定从磁盘读取文件，则首先将其读入流中。这是通过使用`File`类的`OpenRead()`方法完成的。`OpenRead()`方法以只读模式打开指定的文件。然后将生成的`FileStream`传递给`XmlTextReader`类的构造函数。

第三个条件将字符串读入`MemoryStream`。请注意使用`GetBytes()`方法将字符串转换为字节数组。生成的字节数组被写入`MemoryStream`对象。最后，将此`MemoryStream`实例提供给`XmlTextReader`类的构造函数。

一个消息框简单地显示一条消息，确认文档已成功打开。

### 读取属性、元素和值

在本节中，我们将开发一个Windows窗体应用程序，该应用程序将显示各种元素及其值的树。在此过程中，您将学习如何使用`XmlTextReader`类从XML文档中读取属性、元素和文本节点。

该应用程序如图[3-2]所示。

![A160895_2_En_3_Fig2_HTML.jpg](img/A160895_2_En_3_Fig2_HTML.jpg)

`图 3-2.`使用`XmlTextReader`读取XML文档

该应用程序由一个`TreeView`控件和一个`Button`控件组成。单击“加载树”按钮会在树视图中显示完整的节点树，如图所示。

核心逻辑位于“加载树”按钮的`Click`事件处理程序中，如清单[3-2]所示。

```
# 处理 XML：使用 XmlTextReader

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XmlTextReader reader =
        new XmlTextReader($"{Application.StartupPath}\\employees.xml");
    reader.WhitespaceHandling = WhitespaceHandling.None;
    TreeNode employeenode = null;
    TreeNode rootnode = null;
    while (reader.Read())
    {
        if (reader.NodeType == XmlNodeType.Element)
        {
            if (reader.Name == "employees")
            {
                rootnode = treeView1.Nodes.Add("Employees");
            }
            if (reader.Name == "employee")
            {
                string employeeid = reader.GetAttribute("employeeid");
                employeenode = new TreeNode("Employee ID :" + employeeid);
                rootnode.Nodes.Add(employeenode);
            }
            if (reader.Name == "firstname")
            {
                string firstname = reader.ReadElementString();
                TreeNode node = new TreeNode(firstname);
                employeenode.Nodes.Add(node);
            }
            if (reader.Name == "lastname")
            {
                reader.Read();
                string lastname = reader.Value;
                TreeNode node = new TreeNode(lastname);
                employeenode.Nodes.Add(node);
            }
            if (reader.Name == "homephone")
            {
                string homephone = reader.ReadElementString();
                TreeNode node = new TreeNode(homephone);
                employeenode.Nodes.Add(node);
            }
            if (reader.Name == "notes")
            {
                string notes = reader.ReadElementString();
                TreeNode node = new TreeNode(notes);
                employeenode.Nodes.Add(node);
            }
        }
    }
    reader.Close();
}
```

**清单 3-2.** 加载树

该代码通过传递 XML 文件的路径创建了 `XmlTextReader` 类的一个实例。`XmlTextReader` 的 `WhitespaceHandling` 属性控制读取器在读取空白时的行为。此属性是 `WhitespaceHandling` 类型的枚举，具有三个可能的值：`All`、`None` 或 `Significant`。我们将 `WhitespaceHandling` 设置为忽略任何空白。这将简化我们的编码。

一个 `while` 循环重复调用 `XmlTextReader` 的 `Read()` 方法。`Read()` 方法从文件中读取下一个节点，如果下一个节点可以成功读取，则返回 `true`；否则，返回 `false`。

在 `while` 循环内部，代码通过 `XmlTextReader` 类的 `NodeType` 属性获取节点的类型。`NodeType` 属性是 `XmlNodeType` 枚举类型，其值包括 `Attribute`、`CDATA`、`Comment`、`Element`、`EndElement`、`Text`、`Whitespace`、`SignificantWhitespace` 等。请注意，开始元素和结束元素是分开表示的。这是因为在扫描文档时，`XmlTextReader` 类会分别读取开始元素（例如 `<employee>`）和结束元素（例如 `</employee>`）。在我们的示例中，我们只对开始元素感兴趣，因此 `if` 条件仅检查节点类型是否为 `Element`。

然后，代码检查每个元素的名称。这是通过检查 `XmlTextReader` 类的 `Name` 属性并根据元素名称执行相应代码来完成的：

*   如果元素名称是 `employees`，代码会添加 `TreeView` 控件的根节点。

*   如果元素名称是 `employee`，代码会检索 `employeeid` 属性。为了检索属性值，`XmlTextReader` 提供了一个名为 `GetAttribute()` 的方法，该方法接受要检索值的属性名称，并以字符串形式返回该值。然后为此员工添加一个树节点。

*   如果元素名称是 `firstname`，则需要检索其内部的文本值。这借助 `ReadElementString()` 方法完成，该方法返回当前元素内的文本内容。对我们来说，它将返回员工的名字。请注意，你也可以使用 `ReadElementContentAsString()` 方法来实现此目的。

*   下一个 `if` 条件包含读取元素值的一种变体。它还说明了 `XmlTextReader` 的游标导向模型。当此 `if` 条件被触发时，`XmlTextReader` 正指向 `<lastname>` 元素。当我们再次调用 `Read()` 方法时，游标移动到 `<lastname>` 元素内部的文本节点。然后，`XmlTextReader` 的 `Value` 属性返回该文本节点的值。

*   `homephone` 和 `notes` 元素的值以类似方式读取。

最后，通过调用 `Close()` 方法关闭 `XmlTextReader`。

## 使用名称表提高性能

每当 `XmlTextReader` 解析任何 XML 文件时，它都会创建该文档中找到的元素名称列表。这个列表称为名称表。假设你正在解析数十个与 `Employees.xml` 结构相同的独立文件。这意味着 `XmlTextReader` 类需要一遍又一遍地生成相同的名称表。你可以通过提供一个现成的名称表（由 `XmlNameTable` 类表示）用于后续解析来提高此过程的效率。`XmlNameTable` 类是一个抽象类，但 .NET Framework 提供了一个名为 `NameTable` 的类，它继承自 `XmlNameTable`。因此，你可以在代码中使用这个 `NameTable` 类。

清单 3-3 中的代码片段将清晰地使用名称表。

```csharp
NameTable table = new NameTable();
XmlTextReader reader1 =
    new XmlTextReader($"{Application.StartupPath}\\employees1.xml", table);
//read using reader1 here
XmlTextReader reader2 =
    new XmlTextReader($"{Application.StartupPath}\\employees2.xml", table);
XmlTextReader reader3 =
    new XmlTextReader($"{Application.StartupPath}\\employees3.xml", table);
//process further
```

**Listing 3-3.** Using Name Tables

代码创建了一个 `NameTable` 类的新实例，该实例自然为空。然后创建了一个 `XmlTextReader` 实例。这次构造函数接受两个参数：文件名和一个 `NameTable`。当你第一次读取 XML 文档时（即使用 `reader1`），所提供的 `NameTable` 实例会被填充。这意味着我们有了一个可供使用的 `NameTable`。同一个 `NameTable` 作为参数提供给 `reader2` 和 `reader3`；它们将依次使用这个现成的 `NameTable`，从而提高代码效率。

## 处理命名空间

`XmlTextReader` 类具有与 `XmlNode` 类相同的三个与 XML 命名空间相关的属性。这些属性是 `NamespaceURI`、`Prefix` 和 `LocalName`。它们的含义与第 2 章中讨论的相同。

> **注意**
>
> 在你刚刚开发的示例中，使用了 `XmlReader` 的具体实现 `XmlTextReader`。你也可以使用 `XmlReader` 类的 `Create()` 方法创建一个读取器。你将在第 5 章中了解 `Create()` 方法。

## 在元素之间移动

在前面的示例中，你学习了如何使用 `XmlTextReader` 导航和读取 XML 文档。`XmlTextReader` 还有一些额外的方法允许你在元素之间移动并读取内容。本节将介绍这些方法。

### `ReadSubTree()` 方法

`ReadSubTree()` 方法读取当前节点的子节点，并将子树作为另一个 `XmlReader` 实例返回。当你在解析大型文档但希望一次只处理一小部分时，此方法非常有用。图 3-3 以图形方式展示了此方法的工作原理。
```

![A160895_2_En_3_Fig3_HTML.jpg](img/A160895_2_En_3_Fig3_HTML.jpg)

**图 3-3.** 使用 `ReadSubTree()` 方法

从图中可以看出，如果你的 `XmlTextReader` 位于文档的 `<employee>` 节点上，调用 `ReadSubTree()` 方法会返回另一个 `XmlReader`，其中包含该 `<employee>` 节点及其所有子节点（即 `<employee>` 节点的子树）。

### `ReadToDescendant()` 方法

`ReadToDescendant()` 方法将 `XmlTextReader` 前进到指定子节点的下一个匹配项。当你想要跳转到特定节点而不是顺序移动时，此方法非常方便。图 3-4 展示了此方法的工作原理。

![A160895_2_En_3_Fig4_HTML.jpg](img/A160895_2_En_3_Fig4_HTML.jpg)

**图 3-4.** 使用 `ReadToDescendant()` 方法

如图 3-4 所示，如果你在 `<employee>` 节点上调用 `ReadToDescendant()` 方法，并将 `notes` 指定为目标元素，你的读取器将跳转到下一个 `<notes>` 元素。

### `ReadToFollowing()` 方法

`ReadToFollowing()` 方法与 `ReadToDescendant()` 方法非常相似，但有一个区别。`ReadToDescendant()` 方法只能跳转到当前节点的后代元素，而 `ReadToFollowing()` 方法会跳转到指定元素的第一个匹配项，无论它是否是后代。

> **注意**
>
> 注意 `ReadToDescendant()` 和 `ReadToFollowing()` 方法之间的区别。假设你位于第二个员工的 `<employee>` 节点上，并希望跳转到同一员工的 `<notes>` 节点，你会使用 `ReadToDescendant()` 方法。另一方面，如果你位于第二个员工的 `<firstname>` 节点上，并希望跳转到下一个 `<firstname>` 节点，你会使用 `ReadToFollowing()` 方法。

### `ReadToNextSibling()` 方法

`ReadToNextSibling()` 方法将读取器从当前元素移动到同一级别的下一个元素。图 3-5 展示了此方法的工作原理。

![A160895_2_En_3_Fig5_HTML.jpg](img/A160895_2_En_3_Fig5_HTML.jpg)

**图 3-5.** 使用 `ReadToNextSibling()` 方法

如图 3-5 所示，当读取器位于第二个 `<employee>` 节点上时，如果调用 `ReadToNextSibling()`，读取器将跳转到第三个 `<employee>` 节点，因为它们互为兄弟节点。

### `Skip()` 方法

`Skip()` 方法会跳过子元素，直接跳转到下一个元素。当你希望根据特定条件绕过子节点时，`Skip()` 方法就派上了用场。图 3-6 展示了此方法的工作原理。

![A160895_2_En_3_Fig6_HTML.jpg](img/A160895_2_En_3_Fig6_HTML.jpg)

**图 3-6.** 使用 `Skip()` 方法

请注意 `ReadToNextSibling()` 方法与 `Skip()` 方法之间的区别。前者将读取器推进到下一个兄弟元素，而后者则在绕过子节点后，将读取器推进到下一个可能的元素（不一定是兄弟节点）。

### 在属性之间移动

`XmlTextReader` 类还提供了四种用于在属性之间移动的方法。这些方法仅对元素节点有用，具体如下：

- `MoveToAttribute()` 方法接受要导航到的属性的索引或名称，并将读取器移动到该属性。
- `MoveToFirstAttribute()` 方法将读取器移动到当前元素的第一个属性。
- `MoveToNextAttribute()` 方法将读取器移动到当前元素的下一个属性。
- `MoveToElement()` 方法将读取器移回刚刚读取完其属性的元素节点。

图 3-7 展示了所有这些方法的工作原理。

![A160895_2_En_3_Fig7_HTML.jpg](img/A160895_2_En_3_Fig7_HTML.jpg)

**图 3-7.** 在属性之间移动

如图 3-7 所示，如果你调用 `MoveToAttribute()` 并传入 `firstname` 作为参数，读取器将移动到 `firstname` 属性。当你在 `lastname` 属性上时，调用 `MoveToFirst()` 会将读取器带到 `id` 属性。当读取器位于 `id` 属性上时，调用 `MoveToNextAttribute()` 会将读取器推进到 `firstname` 属性。最后，从任何属性调用 `MoveToElement()` 都会将读取器带回 `<employee>` 元素。

### 读取内容

在前面的示例中，我们使用了 `Value` 属性和 `ReadElementString()` 方法来读取元素中的内容。在本节中，你将看到更多读取内容的方法。

#### `ReadInnerXml()` 方法

`ReadInnerXml()` 方法读取当前节点内部的所有 XML 内容，并将其作为字符串返回。返回的字符串不包含当前节点的标记。例如，如果你的读取器位于第一个 `<employee>` 元素上时调用 `ReadInnerXml()`，该方法将返回如代码清单 3-4 所示的标记。

```xml
Nancy
Davolio
(206) 555-9857
```

代码清单 3-4. `ReadInnerXml()` 方法的结果

#### `ReadOuterXml()` 方法

`ReadOuterXml()` 方法与 `ReadInnerXml()` 方法类似，但区别在于它同时包含了当前元素的标记。例如，当读取器位于第一个 `<employee>` 元素上时调用 `ReadOuterXml()`，`ReadOuterXml()` 将返回如代码清单 3-5 所示的标记。

```xml
Nancy
Davolio
(206) 555-9857
```

代码清单 3-5. `ReadOuterXml()` 方法的结果

#### `ReadString()` 方法

`ReadString()` 方法将元素或文本节点的内容作为字符串读取。它简单地返回元素中遇到任何标记之前的所有文本。例如，请看下面显示的 XML 标记：

```xml
<node2>Hello World</node2><node3>This is some text</node3>
```

如果在读取器位于 `<node2>` 上时调用 `ReadString()`，`ReadString()` 将返回 `Hello World`，而不会返回 `<node3>` 的剩余标记。

### 使用 `XmlTextWriter` 编写 XML 文档

在前面的章节中，你学习了如何使用 `XmlTextReader` 以顺序方式读取 XML 文档。读取 XML 文档只是故事的一半；通常你还需要编写 XML 文档。

`XmlTextReader` 的对应类是另一个名为 `XmlTextWriter` 的类。`XmlTextWriter` 类允许你快速地将 XML 文档序列化到文件或任何流中。`XmlTextWriter` 类继承自一个抽象类：`XmlWriter`。在本节中，你将学习如何使用这个类来编写 XML 文档。

为了演示 `XmlTextWriter` 类的实际应用，你将构建一个如图 3-8 所示的 Windows 窗体应用程序。

![A160895_2_En_3_Fig8_HTML.jpg](img/A160895_2_En_3_Fig8_HTML.jpg)

**图 3-8.** 使用 `XmlTextWriter` 类

该应用程序允许你将 SQL Server 数据库中任意表的数据导出到 XML 文件中。如图 3-8 所示，应用程序接受数据库连接字符串、要导出的表名以及数据要导出到的目标 XML 文件名。两个单选按钮允许你选择是将所有列导出为结果文档中的元素还是属性。单击“导出数据”按钮即可将数据导出到指定文件。

代码需要导入以下命名空间：

```csharp
using System.Data.SqlClient;
using System.Xml;
```

`System.Data.SqlClient` 命名空间代表 .NET Framework 的 SQL Server 数据提供程序，并提供了与数据访问相关的类，例如 `SqlConnection` 和 `SqlCommand`。

“导出数据”按钮的 `Click` 事件处理程序包含如代码清单 3-6 所示的代码。

# 代码清单 3-6. 导出数据

```csharp
private void button1_Click(object sender, EventArgs e)
{
    SqlConnection cnn = null;
    SqlCommand cmd = null;
    SqlDataReader reader = null;
    XmlTextWriter writer = null;
    try
    {
        cnn = new SqlConnection(textBox1.Text);
        cmd = new SqlCommand();
        cmd.Connection = cnn;
        cmd.CommandText = $"select * from {textBox2.Text}";
        cnn.Open();
        reader = cmd.ExecuteReader();
        writer = new XmlTextWriter(textBox3.Text, null);
        writer.WriteStartDocument();
        writer.WriteComment($"File exported on {DateTime.Now}");
        writer.WriteStartElement("table");
        while (reader.Read())
        {
            if (radioButton1.Checked)
            {
                writer.WriteStartElement("row");
                for (int i = 0; i < reader.FieldCount; i++)
                {
                    writer.WriteStartElement(reader.GetName(i));
                    writer.WriteString(reader.GetValue(i).ToString());
                    writer.WriteEndElement();
                }
                writer.WriteEndElement();
            }
            else
            {
                writer.WriteStartElement("row");
                for (int i = 0; i < reader.FieldCount; i++)
                {
                    writer.WriteAttributeString(reader.GetName(i),
                    reader.GetValue(i).ToString());
                }
                writer.WriteEndElement();
            }
        }
        writer.WriteEndElement();
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
    finally
    {
        writer.Close();
        reader.Close();
        cnn.Close();
    }
}
```

该代码通过传递数据库连接字符串作为参数，创建了 `SqlConnection` 类的一个实例。`SqlConnection` 类代表一个数据库连接。为了对数据库执行查询，需要创建一个 `SqlCommand` 对象。`SqlCommand` 的 `Connection` 属性代表将要通过其执行查询的 `SqlConnection` 对象。`CommandText` 属性指示要执行的 SQL 查询。在我们的示例中，我们需要通过拼接用户输入的表名来形成一个 `SELECT` 查询（当然，在实际应用程序中，出于安全原因，应避免以这种方式构建查询）。

然后，代码借助 `SqlConnection` 的 `Open()` 方法打开连接。`ExecuteReader()` 方法执行 `CommandText` 属性所指示的 `SELECT` 语句，并返回一个 `SqlDataReader` 对象。`SqlDataReader` 对象类似于一个只读且只进的光标，允许你遍历结果集。

随后，代码创建了一个 `XmlTextWriter` 类的实例，该类可以直接写入磁盘文件或任何流。在我们的示例中，我们将数据直接写入指定的磁盘文件。构造函数的第二个参数是要写入数据的编码。如果此参数为 `null`，则 `XmlTextWriter` 会以 UTF-8（Unicode 转换格式，8 位编码形式）写入数据，并从 XML 处理指令中省略 `encoding` 属性。`XmlTextWriter` 实例准备就绪后，实际的写入过程就开始了。

当用户选择将所有列导出为 XML 元素时，生成的文档将具有如图 3-9 所示的结构。

![A160895_2_En_3_Fig9_HTML.jpg](img/A160895_2_En_3_Fig9_HTML.jpg)

图 3-9. 导出为元素的列

根元素是 `<table>`，它包含一个或多个 `<row>` 元素。每个 `<row>` 元素进一步包含子元素，具体数量取决于表中的列数。子元素采用与数据库列名相同的名称。

类似地，当用户选择将所有列导出为属性时，生成的文档将具有如图 3-10 所示的结构。

![A160895_2_En_3_Fig10_HTML.jpg](img/A160895_2_En_3_Fig10_HTML.jpg)

图 3-10. 导出为属性的列

根元素同样是 `<table>`，它将包含一个或多个 `<row>` 元素。每个 `<row>` 元素将拥有一个或多个表示列值的属性。属性名称将与列名相同。

所有 XML 文档都需要在顶部包含 XML 处理指令。为了包含此处理指令，我们调用 `WriteStartDocument()` 方法。然后，代码写入一条注释，指明文件导出的日期和时间。`WriteComment()` 方法接受注释字符串并将其写入文档。接着，通过使用 `WriteStartElement()` 方法将根元素 `<table>` 写入文档，该方法接受要写入的元素名称并将其写入文件。请注意，在指定元素名称时，无需指定 `<` 和 `>` 字符。因此，当你将 `table` 作为参数传递给 `WriteStartElement()` 方法时，它会将 `<table>` 写入文件。

现在，代码开始遍历可用的记录。`SqlDataReader` 类的 `Read()` 方法将记录指针前进到下一行，并读取该行的值。如果记录可以成功读取，则返回 `true`；否则返回 `false`。

## 将列导出为元素

如果要将列导出为元素（即选中第一个单选按钮），则 `<row>` 元素将没有任何属性。一个 `for` 循环遍历当前行的所有列。`SqlDataReader` 类的 `FieldCount` 属性返回结果集中的总列数。在 `for` 循环的每次迭代中，都会使用 `WriteStartElement()` 方法创建一个新元素。这次，`WriteStartElement()` 方法接受由 `SqlDataReader` 类的 `GetName()` 方法返回的列名，该方法接受列索引并返回列名。

为了写入列的实际值，会调用 `WriteString()` 方法。该方法接受要写入的字符串，在我们的示例中，该字符串是通过使用 `SqlDataReader` 的 `GetValue()` 方法检索的。`GetValue()` 方法接受一个列索引，并将内容作为对象返回。然后，代码对返回的对象调用 `ToString()` 方法以获取其字符串表示形式。

写入元素值后，代码调用 `XmlTextWriter` 的 `WriteEndElement()` 方法，将最内层的结束元素写入文件。`WriteEndElement()` 方法会根据文档的嵌套层级正确地写入结束元素。

当你运行应用程序并导出表时，输出应类似于图 3-9。

## 将列导出为属性

如果要将列值作为属性而不是元素写入，则遵循类似的过程。不过，这次代码使用 `XmlTextWriter` 的 `WriteAttributeString()` 方法来写入属性。`WriteAttributeString()` 方法接受两个参数：属性名称和属性值。

在写入所有结束元素后，代码通过调用其 `Close()` 方法来关闭 `XmlTextWriter`。同样，`SqlDataReader` 和 `SqlConnection` 也会被关闭。

当你运行应用程序并导出表时，输出应类似于图 3-10。

## 指定字符编码

在前面的示例中，我们通过提供文件名和字符编码来构造 `XmlTextWriter` 类。在这种情况下，编码参数为 `null`，但 .NET Framework 中还有更多编码选项。它们作为 `Encoding` 类的属性提供，该类位于 `System.Text` 命名空间中。一些常见的编码如表 3-1 所示。

`表 3-1. Encoding 类的属性`

| 属性 | 类名 | 描述 |
| --- | --- | --- |
| `Encoding.ASCII` | `ASCIIEncoding` | 表示 ASCII 编码。此编码将 Unicode 字符编码为单个 7 位 ASCII 字符。 |
| `Encoding.Unicode` | `UnicodeEncoding` | 表示 Unicode 编码。此方案将 Unicode 字符编码为 2 个字节（UTF-16）。 |
| `Encoding.UTF7` | `UTF7Encoding` | 表示 UTF-7 编码。字符以 7 位格式存储。 |
| `Encoding.UTF8` | `UTF8Encoding` | 表示 UTF-8 编码。字符以 8 位格式存储。这是默认方案。 |

## 格式化输出

如果你在记事本中打开我们在上一个示例中创建的 XML 文档，它将看起来像图 3-11。

![A160895_2_En_3_Fig11_HTML.jpg](img/A160895_2_En_3_Fig11_HTML.jpg)

`图 3-11. 未进行任何格式化的 XML 文档`

问题出在哪里？嗯，就文档格式良好而言，没有问题。它确实遵循了 XML 语法的所有规则。但是，文档缺乏适当的格式。这样的文档对于人眼来说难以阅读。幸运的是，`XmlTextWriter` 类提供了多种格式化选项，可以帮助你创建格式良好的文档。

要了解这些格式化选项如何工作，你需要修改之前的应用程序，使其看起来像图 3-12 所示。

![A160895_2_En_3_Fig12_HTML.jpg](img/A160895_2_En_3_Fig12_HTML.jpg)

`图 3-12. 格式化 XML 文档`

该应用程序有一个复选框，用于切换文档是否将被格式化。你还可以指定缩进量以及缩进字符（空格或制表符）。

需要修改“导出数据”按钮的 `Click` 事件处理程序中的代码，如清单 3-7 所示。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    SqlConnection cnn = new SqlConnection(textBox1.Text);
    SqlCommand cmd = new SqlCommand();
    cmd.Connection = cnn;
    cmd.CommandText = $"SELECT * FROM {textBox2.Text}";
    cnn.Open();
    SqlDataReader reader = cmd.ExecuteReader();
    XmlTextWriter writer = new XmlTextWriter(textBox3.Text, null);
    if(checkBox1.Checked)
    {
        writer.Formatting = Formatting.Indented;
        writer.Indentation = int.Parse(textBox4.Text);
        writer.IndentChar = (radioButton3.Checked ? ' ' : '\t');
    }
    writer.WriteStartDocument();
    writer.WriteComment($"File exported on {DateTime.Now}");
    writer.WriteStartElement("table");
    while (reader.Read())
    {
        if (radioButton1.Checked)
        {
            writer.WriteStartElement("row");
            for (int i = 0; i < reader.FieldCount; i++)
            {
                writer.WriteStartElement(reader.GetName(i));
                writer.WriteString(reader.GetValue(i).ToString());
                writer.WriteEndElement();
            }
            writer.WriteEndElement();
        }
        else
        {
            writer.WriteStartElement("row");
            for (int i = 0; i < reader.FieldCount; i++)
            {
                writer.WriteAttributeString(reader.GetName(i),
                    reader.GetValue(i).ToString());
            }
            writer.WriteEndElement();
        }
    }
    writer.WriteEndElement();
    writer.Close();
    reader.Close();
    cnn.Close();
}
```

`清单 3-7. 在写入时格式化 XML 文档`

请注意代码中加粗的部分。`XmlTextWriter` 的 `Formatting` 属性控制文档是否会被格式化。`Formatting` 属性是 `Formatting` 类型的枚举，包含两个可能的值：`None` 和 `Indented`。`XmlTextWriter` 的 `Indentation` 属性指定文档中要写入的缩进字符数。仅当 `Formatting` 设置为 `Indented` 时，此属性才有效。`IndentChar` 属性保存用于缩进的字符。虽然你可以为 `IndentChar` 指定任何有效字符，但通常使用空格和制表符。

如果在进行上述修改后导出 `Customers` 表，生成的文档应类似于图 3-13。

![A160895_2_En_3_Fig13_HTML.jpg](img/A160895_2_En_3_Fig13_HTML.jpg)

`图 3-13. 格式良好的 XML 文档`

比之前的好多了，不是吗？

虽然我们的应用程序未涉及，但你也可以设置 `QuoteChar` 属性来决定用于括起属性值的字符。`QuoteChar` 的默认值是双引号字符。

## 包含命名空间支持

回顾第 2 章以及本章前面的讨论，XML 命名空间提供了一种方法，通过将元素和属性名称与命名空间关联，来唯一限定 XML 文档中使用的元素和属性名称。当你使用 `XmlTextWriter` 创建 XML 文档时，可能需要为生成的文档包含命名空间支持。这正是本节将要介绍的内容。

`XmlTextWriter` 的各种方法（例如 `WriteStartElement()`）提供了可用于指定命名空间和前缀信息的重载。要了解如何使用这些重载，你需要修改之前的应用程序，使其看起来像图 3-14 所示。

![A160895_2_En_3_Fig14_HTML.jpg](img/A160895_2_En_3_Fig14_HTML.jpg)

`图 3-14. XmlTextWriter 中的命名空间支持`

如图 3-14 所示，有用于接受用户输入的命名空间 URI 和前缀的文本框。添加命名空间支持的修改后代码如清单 3-8 所示。

```markdown
清单 3-8. `XmlTextWriter` 中的命名空间支持

```csharp
private void button1_Click(object sender, EventArgs e)
{
    SqlConnection cnn = new SqlConnection(textBox1.Text);
    SqlCommand cmd = new SqlCommand();
    cmd.Connection = cnn;
    cmd.CommandText = $"SELECT * FROM {textBox2.Text}";
    cnn.Open();
    SqlDataReader reader = cmd.ExecuteReader();
    XmlTextWriter writer = new XmlTextWriter(textBox3.Text, null);
    writer.WriteStartDocument();
    writer.WriteComment($"File exported on {DateTime.Now}");
    writer.WriteStartElement(textBox5.Text, "table", textBox4.Text);
    while (reader.Read())
    {
        if (radioButton1.Checked)
        {
            writer.WriteStartElement(textBox5.Text, "row", textBox4.Text);
            for (int i = 0; i < reader.FieldCount; i++)
            {
                writer.WriteStartElement(textBox5.Text, reader.GetName(i),
                    textBox4.Text);
                writer.WriteString(reader.GetValue(i).ToString());
                writer.WriteEndElement();
            }
            writer.WriteEndElement();
        }
        else
        {
            writer.WriteStartElement(textBox5.Text, "row", textBox4.Text);
            for (int i = 0; i < reader.FieldCount; i++)
            {
                writer.WriteAttributeString(textBox5.Text, reader.GetName(i),
                    textBox4.Text,
                    reader.GetValue(i).ToString());
            }
            writer.WriteEndElement();
        }
    }
    writer.WriteEndElement();
    writer.Close();
    reader.Close();
    cnn.Close();
}
```

请注意加粗的行。`WriteStartElement()` 和 `WriteAttributeString()` 方法有一个接受前缀和命名空间 URI 的重载。如果你使用这些重载创建 XML 文档，你的文档应类似于图 3-15。

![A160895_2_En_3_Fig15_HTML.jpg](img/A160895_2_En_3_Fig15_HTML.jpg)

图 3-15. 添加了命名空间和前缀的 XML 文档

请注意命名空间是如何添加到 `<table>` 元素中的，还要注意每个元素现在是如何带有前缀的。

## 处理非文本数据

到目前为止，我们一直使用 `XmlReader` 和 `XmlWriter` 来读取文本数据。然而，有时你可能也需要处理非文本数据。例如，你可能希望将图像文件或二进制文件序列化为 XML 数据，以便以对防火墙友好的方式通过互联网传输。幸运的是，`XmlTextReader` 和 `XmlTextWriter` 都提供了处理此类情况的方法。

为了帮助你理解如何使用 `XmlTextReader` 和 `XmlTextWriter` 处理非文本数据，我们将开发一个如图 3-16 所示的应用程序。

![A160895_2_En_3_Fig16_HTML.jpg](img/A160895_2_En_3_Fig16_HTML.jpg)

图 3-16. 处理非文本数据

该应用程序允许你读取任何图像文件并将其序列化为 XML 文档。你可以在文本框中指定源图像文件名和目标 XML 文件名。将图像保存为 XML 文档后，你可以通过将其加载到图片框中来验证序列化的图像是否正确。

### 序列化数据

清单 3-9 显示了“将图像保存为 XML”按钮的 `Click` 事件处理程序。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XmlTextWriter writer = new XmlTextWriter(textBox2.Text, null);
    FileStream fs = File.OpenRead(textBox1.Text);
    byte[] data = new byte[fs.Length];
    fs.Position = 0;
    fs.Read(data, 0, data.Length);
    fs.Close();
    writer.WriteStartDocument();
    writer.WriteStartElement("imagefile");
    writer.WriteAttributeString("filename", textBox1.Text);
    writer.WriteAttributeString("size", data.Length.ToString());
    writer.WriteBase64(data,0,data.Length);
    writer.WriteEndElement();
    writer.Close();
}
```

清单 3-9. 写入 Base64 数据

代码创建了一个 `XmlTextWriter` 对象，通过将目标 XML 文件的路径传递给构造函数。然后创建一个 `FileStream` 用于从图像文件读取数据。文件内容通过 `FileStream` 类的 `Read()` 方法读取，该方法接受三个参数：用于存储数据的字节数组、字节数组中开始写入的起始索引以及要读取的数据长度。接着 `XmlTextWriter` 开始写入文档。它首先写入 XML 处理指令和 `<imagefile>` 元素。`<imagefile>` 元素有两个属性：`filename` 和 `size`。`filename` 属性存储正在序列化为 XML 的图像文件的完整路径。`size` 属性包含源图像文件的大小。

图像文件包含非文本数据。当您想要将非文本数据序列化为 XML 文件时，有几种选择。您可以使用十六进制编码或 Base64 编码进行序列化。在我们的示例中，我们使用 Base64 编码。要将数据写入 Base64 格式，`XmlTextWriter` 类提供了一个名为 `WriteBase64()` 的方法，该方法接受三个参数：包含非文本数据的字节数组、开始写入的字节数组索引以及要写入的数据长度。`WriteBase64()` 方法将提供的字节数组作为 Base64 字符串写入目标 XML 元素内部。图 3-17 显示了序列化图像文件后 XML 文件的外观。

![A160895_2_En_3_Fig17_HTML.jpg](img/A160895_2_En_3_Fig17_HTML.jpg)

图 3-17. 以 Base64 格式序列化的图像文件

现在您已经了解了如何使用 `XmlTextWriter` 写入非文本数据，接下来将学习如何使用 `XmlTextReader` 读取文档。

## 反序列化数据

“验证文档”按钮的 `Click` 事件处理程序包含清单 3-10 中所示的代码。
```

```markdown
## 代码示例

```
private void button2_Click(object sender, EventArgs e)
{
    XmlTextReader reader = new XmlTextReader(textBox2.Text);
    reader.WhitespaceHandling = WhitespaceHandling.None;
    while (reader.Read())
    {
        if (reader.NodeType == XmlNodeType.Element)
        {
            if (reader.Name == "imagefile")
            {
                int length = int.Parse(reader.GetAttribute("size"));
                string filename = reader.GetAttribute("filename");
                byte[] imagedata = new byte[length];
                int i = reader.ReadElementContentAsBase64(imagedata, 0, length);
                MemoryStream ms = new MemoryStream();
                ms.Write(imagedata, 0, imagedata.Length);
                Image image = Image.FromStream(ms);
                pictureBox1.Image = image;
                ms.Close();
            }
        }
    }
}
```
清单 3-10. 读取 Base64 数据

## 代码说明

代码通过传递我们刚刚创建的 XML 文档来创建`XmlTextReader`类的实例。然后开始读取文档。如果元素名称是`imagefile`，代码会读取`filename`和`size`这两个属性。根据`size`属性的值，创建一个具有相应容量的字节数组。`<imagefile>`元素的内容通过`ReadElementContentAsBase64()`方法读取。

`ReadElementContentAsBase64()`方法将 Base64 编码的字符串转换为字节数组。该方法返回一个整数，指示写入数组的字节数。由`ReadElementContentAsBase64()`填充的字节数组被写入一个`MemoryStream`对象；然后`MemoryStream`被转换为一个`Image`对象。这是通过使用`Image`类的`FromStream()`静态方法完成的，该方法返回一个从提供的流构造的`Image`类实例。最后，`Image`实例被分配给图片框控件的`Image`属性。

## 总结

本章涵盖了两个重要的类：`XmlTextReader`和`XmlTextWriter`。它们分别是抽象基类`XmlReader`和`XmlWriter`的实现。`XmlTextReader`类表示一个只读解析器，可以非常快速地解析 XML 文档。因为它不会将整个 XML 文档加载到内存中，所以其内存占用很小。它提供了一个基于游标的模型来读取 XML 文档。`XmlTextWriter`类允许您快速创建 XML 文档，并以 Base64 或十六进制格式序列化非文本数据。

您还可以通过继承`XmlReader`和`XmlWriter`抽象类来创建自己的自定义读取器和写入器。
```