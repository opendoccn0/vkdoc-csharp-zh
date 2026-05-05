# XPath 函数

`count()`
返回给定节点集中的节点总数。

`id()`
返回一个节点集，其中包含具有与指定值匹配的 ID 属性的节点。

`name()`
返回指定节点的完全限定名称。

`text()`
返回指定节点的文本。

`local-name()`
返回节点的本地名称。

`namespace-uri()`
返回节点的命名空间。

现在你已经对 XPath、位置路径和 XPath 函数有了很好的理解，让我们进一步深入 .NET Framework 的 XPath 数据模型。

## XPath 数据模型

.NET Framework 的 XPath 数据模型依赖于一个名为 `XPathNavigator` 的类，它位于 `System.Xml.XPath` 命名空间中。`XPathNavigator` 类是一个抽象类，为底层 XML 数据提供基于游标的导航模型。它还允许你编辑 XML 文档。你可以从任何实现 `IXPathNavigable` 接口的类中获取 `XPathNavigator` 实例。已经实现此接口的类包括 `XmlDocument` 和 `XPathDocument`。

你已经使用过 `XmlDocument` 类，因此无需解释。`XPathDocument` 类位于 `System.Xml.XPath` 命名空间中，它使用 XPath 数据模型提供 XML 文档的只读表示。它将文档加载到内存中，并自然提供对文档各个部分的快速访问。

从 `XmlDocument` 返回的 `XPathNavigator` 实例是可编辑的，而从 `XPathDocument` 返回的实例是只读的。

## 创建 XPathNavigator

你可以从 `XmlDocument` 或 `XPathDocument` 获取 `XPathNavigator` 实例。这两个类都实现了 `IXPathNavigable` 接口，并提供了一个名为 `CreateNavigator()` 的方法，该方法创建并返回一个 `XPathNavigator` 类型的对象。

要了解如何使用这些类，你需要开发一个如图 4-1 所示的 Windows 窗体应用程序。

![A160895_2_En_4_Fig1_HTML.jpg](img/A160895_2_En_4_Fig1_HTML.jpg)

图 4-1. 创建 `XPathNavigator`

该应用程序包含两个单选按钮，允许你选择使用 `XmlDocument` 还是 `XPathDocument` 来创建 `XPathNavigator`。当你单击“创建”按钮时，会根据选中的单选按钮创建 `XPathNavigator` 实例。请注意，在编写任何代码之前，你需要导入 `System.Xml` 和 `System.Xml.XPath` 命名空间。清单 4-1 显示了“创建”按钮的 `Click` 事件处理程序中的代码。

```
private void button1_Click(object sender, EventArgs e)
{
XPathNavigator navigator = null;
if (radioButton1.Checked)
{
XmlDocument doc = new XmlDocument();
doc.Load($"{Application.StartupPath}\\employees.xml");
navigator = doc.CreateNavigator();
}
else
{
XPathDocument doc =
new XPathDocument($"{Application.StartupPath}\\employees.xml");
navigator = doc.CreateNavigator();
}
MessageBox.Show("Navigator created successfully!");
}
```
清单 4-1. 创建 `XPathNavigator`

代码首先在事件处理程序顶部声明一个 `XPathNavigator` 类型的变量。然后检查选中了哪个单选按钮。如果要通过 `XmlDocument` 创建 `XPathNavigator`，它会创建一个 `XmlDocument` 类的实例。然后借助 `XmlDocument` 的 `Load()` 方法加载 `Employees.xml` 文件。接着调用 `XmlDocument` 的 `CreateNavigator()` 方法来创建并返回 `XPathNavigator` 类的实例。

如果要通过 `XPathDocument` 创建导航器，代码会创建一个 `XPathDocument` 类的实例。该类的构造函数有多个重载；我们的代码使用了接受 XML 文件路径的那个重载。`XPathDocument` 的 `CreateNavigator()` 方法创建并返回一个 `XPathNavigator` 实例。最后，显示一个消息框以报告操作成功。



