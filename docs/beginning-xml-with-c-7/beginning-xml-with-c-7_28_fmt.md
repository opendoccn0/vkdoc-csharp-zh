# 使用 `XPathNavigator` 验证 XML 文档

你可能正在使用 `XPathNavigator` 读取 XML 文档，并希望对这些文档执行验证。回顾第 4 章，`XPathNavigator` 可以通过使用 `XmlDocument` 或 `XPathDocument` 类来获取。通过 `XmlDocument` 获取的 `XPathNavigator` 是可编辑的，而通过 `XPathDocument` 获取的则是只读的。`XPathNavigator` 类本身不允许你验证数据，但你可以使用底层的 `XmlDocument` 或 `XPathDocument` 类来执行验证。

我们已经了解了使用 `XmlDocument` 执行的验证，但与 `XmlDocument` 类似，`XPathDocument` 类允许你在加载期间根据架构或 DTD 验证 XML 文档。在这种情况下，`XPathDocument` 的构造函数可以接受一个用于验证的 `XmlReader` 来执行验证。由于通过 `XPathDocument` 获取的 `XPathNavigator` 是只读的，因此在文档加载后无法重新验证。清单 5-19 展示了如何通过 `XPathDocument` 获取的 `XPathNavigator` 来执行验证。

```csharp
XmlReaderSettings settings = new XmlReaderSettings();
settings.XmlResolver = new XmlUrlResolver();
settings.ValidationFlags = XmlSchemaValidationFlags.ProcessSchemaLocation;
settings.ValidationType = ValidationType.Schema;
settings.ValidationEventHandler += new ValidationEventHandler(OnValidationError);
XmlReader reader = XmlReader.Create(@"C:\Demos\employees.xml", settings);
XPathDocument doc = new XPathDocument(reader);
XPathNavigator navigator = doc.CreateNavigator();
```
清单 5-19. 使用 `XPathNavigator` 进行验证

该代码像之前一样创建了一个 `XmlReaderSettings` 对象。`XmlReader` 的 `Create()` 方法接受此 `XmlReaderSettings` 对象并返回一个 `XmlReader` 实例。然后将该 `XmlReader` 实例提供给 `XPathDocument` 类的构造函数。`XPathDocument` 的 `CreateNavigator()` 方法最终创建了 `XPathNavigator`，可用于导航 XML 文档。

## 通过代码指定 XML 架构

在前面的示例中，`Employees.xml` 文件关联了一个 DTD 或 XML 架构。设想一种情况：你有一个未关联任何架构的 XML 文件，但你想使用某个架构来验证该 XML 文件。

假设你有一个允许以 XML 格式导出数据的应用程序。导出的 XML 文件没有关联任何架构（内联或外部架构文件），因为它只是应用程序导出功能的结果。

进一步假设，需要将这些先前导出的文件导入到其他应用程序中。作为一种安全措施，你希望确保导入的文件符合特定的架构。但由于导出的 XML 文件没有关联任何架构，除非像之前讨论的那样打开每个文件并向其中添加架构信息，否则你无法验证它们。

幸运的是，有一种编程方式可以完成此任务。你可以通过代码指定架构来验证此类 XML 文件（未关联任何架构）。因此，不是由 XML 文件来提及架构信息，而是由你以编程方式指定架构。要完成此任务，你需要在 `XmlReaderSettings` 的 `Schemas` 集合中添加一个架构。`Schemas` 集合是一个 `XmlSchemaSet` 对象，它表示 XSD 架构的缓存。你可以使用其 `Add()` 方法向其中添加架构。

为了理解如何实现这一点，你将开发一个 Windows 窗体应用程序，如图 5-20 所示。

![A160895_2_En_5_Fig20_HTML.jpg](img/A160895_2_En_5_Fig20_HTML.jpg)
图 5-20. 通过代码附加架构的应用程序

该应用程序包含两个文本框和一个按钮。第一个文本框用于指定 XML 文档的路径，而第二个文本框用于指定 XML 架构（XSD）文件的路径。单击“验证”按钮会根据指定的 XML 架构验证 XML 文件。验证错误（如果有）将像之前一样通过消息框显示。

清单 5-20 显示了“验证”按钮的 `Click` 事件处理程序。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XmlReaderSettings settings = new XmlReaderSettings();
    settings.ValidationType=ValidationType.Schema;
    settings.Schemas.Add("", textBox2.Text);
    settings.ValidationEventHandler += new ValidationEventHandler(OnValidationError);
    XmlReader reader=XmlReader.Create(textBox1.Text, settings);
    while (reader.Read())
    {
        //你可以在此处放置代码
        //用于读取和处理
        //文档
    }
    reader.Close();
    MessageBox.Show("验证结束");
}
```
清单 5-20. 在 `XmlSchemaSet` 中添加架构

注意用粗体标记的代码。`ValidationType` 被设置为 `Schema`。这种验证 XML 文档的技术仅适用于 XML 架构。此外，该代码将一个 XML 架构添加到 `XmlReaderSettings` 的 `Schemas` 集合中。这样，`textBox2` 中指定的 XML 架构就可用于验证 `textBox1` 中指定的 XML 文档。

代码的其余部分你应该很熟悉，因为之前已经结合前面的示例讨论过。

为了测试此应用程序，请从 `Employees.xml` 文件中移除架构信息，然后运行该应用程序。在相应的文本框中指定 `Employees.xml` 文件的路径和 `Employees.xsd` 架构文件的路径。单击“验证”按钮将验证 XML 文档。图 5-21 显示了当从第一个 `<employee>` 元素中故意移除 `employeeid` 属性时的示例错误消息。

![A160895_2_En_5_Fig21_HTML.jpg](img/A160895_2_En_5_Fig21_HTML.jpg)
图 5-21. 针对以编程方式添加的架构进行验证的文档

## 总结

本章向你介绍了 DTD 和架构。你学习了如何创建 DTD 和 XML 架构。你还学习了使用 Visual Studio 工具创建架构。.NET Framework 的架构对象模型（SOM）是一个庞大的对象集合，允许你以编程方式创建架构。你学习了 SOM 层次结构中的一些重要且常用的类。

创建架构或 DTD 只是故事的一半。另一半涉及根据指定的架构或 DTD 实际验证你的 XML 文档。要针对架构或 DTD 验证 XML 文档，你可以使用多种方法——即使用 `XmlReader`、`XmlDocument` 和 `XPathNavigator` 类。所有这些方法本质上都依赖于两个类：`XmlReaderSettings` 和 `XmlReader`。前一个类配置 `XmlReader` 以执行验证。它还附加了一个事件处理程序来处理验证事件。后一个类实际读取文档并通知你验证错误。