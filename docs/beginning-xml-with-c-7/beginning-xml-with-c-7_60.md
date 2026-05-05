# XElement 类的事件

最后，VCR 显示的状态标签会更新以反映当前员工的位置。

**注意**

除了`SetElementValue()`和`SetAttributeValue()`方法之外，你还可以使用`XElement`和`XAttribute`类的`Value`属性来分别设置现有元素或属性的值。类似地，除了`Add()`方法之外，你还可以使用`AddBeforeSelf()`和`AddAfterSelf()`方法来分别在当前元素之前和之后添加内容。

## XElement 类的事件

每当添加、删除或重命名任何元素时，`XElement`类都会引发`Changing`和`Changed`事件。`Changing`事件在实际更改发生之前引发，而`Changed`事件在更改完成后引发。这些事件让你有机会执行与更改相关的前置操作和后置操作。

为了说明这些事件的用法，让我们修改前面的应用程序以添加对`Changing`和`Changed`事件的支持。

修改窗体的`Load`事件以反映清单 13-19 中所示的更改。

```
private void Form1_Load(object sender, EventArgs e)
{
doc=XElement.Load($"{Application.StartupPath}\\employees.xml");
doc.Changing += new EventHandler(doc_Changing);
doc.Changed += new EventHandler(doc_Changed);
var result=from item in doc.Descendants("employee")
select item.Attribute("employeeid").Value;
foreach (var obj in result)
{
comboBox1.Items.Add(obj);
}
FillControls();
}
Listing 13-19.
Wiring Changing and Changed Event Handlers
```

请注意以粗体标记的代码。该代码为`Changing`和`Changed`事件连接了事件处理程序。这两个事件都接收一个类型为`XObjectChangeEventArgs`的事件参数。`doc_Changed`事件处理程序的事件处理程序如清单 13-20 所示。

```
void doc_Changed(object sender, XObjectChangeEventArgs e)
{
string msg = "";
switch (e.ObjectChange)
{
case XObjectChange.Add:
msg = "A new element has been added";
break;
case XObjectChange.Remove:
msg = "An element has been removed";
break;
case XObjectChange.Name:
msg = "An element has been renamed";
break;
case XObjectChange.Value:
msg = "Value has been changed";
break;
}
MessageBox.Show(msg);
}
Listing 13-20.
Handling a Changed Event of XElement
```

`XObjectChangeEventArgs`类仅提供关于事件原因的提示。可能的原因包括添加元素（`Add`）、删除元素（`Remove`）、重命名元素（`Name`）以及更改元素的值（`Value`）。根据原因，代码可能只是向用户显示一条消息。

为了测试这些事件，运行应用程序，更改员工详细信息，然后单击“更新”按钮。你应该会看到一系列消息框，告知你有关更改的信息。图 13-9 显示了应用程序的示例运行。

![A160895_2_En_13_Fig9_HTML.jpg](img/A160895_2_En_13_Fig9_HTML.jpg)

Figure 13-9.

修改员工信息后引发的 Changed 事件

## 处理空白

当你对`XElement`或`XDocument`调用`Load()`、`Parse()`和`Save()`方法时，可以控制空白的行为。`Load()`和`Parse()`方法提供了接受`LoadOptions`类型参数的重载。`LoadOptions`枚举允许你指定在加载 XML 树时是否保留空白。类似地，`Save()`方法提供了一个接受`SaveOptions`类型参数的重载。`SaveOptions`枚举允许你指定在序列化 XML 树时是否应保留空格。

为了说明`LoadOptions`和`SaveOptions`枚举的用法，让我们开发一个如图 13-10 所示的应用程序。

![A160895_2_En_13_Fig10_HTML.jpg](img/A160895_2_En_13_Fig10_HTML.jpg)

Figure 13-10.

演示空白处理的应用程序

当你单击“加载”按钮时，应用程序会加载`Employees.xml`文件。“保留空白”复选框指示我们是否希望在文档加载和保存期间保留空白。“加载”按钮的`Click`事件处理程序如清单 13-21 所示。

```
private void button1_Click(object sender, EventArgs e)
{
XElement root = null;
string path= $"{Application.StartupPath}\\employees.xml";
if (!checkBox1.Checked)
{
root=XElement.Load(path, LoadOptions.None);
MessageBox.Show(root.ToString());
root.Save(path, SaveOptions.None);
}
else
{
root=XElement.Load(path, LoadOptions.PreserveWhitespace);
MessageBox.Show(root.ToString());
root.Save(path, SaveOptions.DisableFormatting);
}
}
Listing 13-21.
Using LoadOptions and SaveOptions Enumerations
```

该代码将`Employees.xml`文件加载到`XElement`类的实例中。根据复选框的状态，它决定适当的`LoadOptions`值。`None`值表示我们不打算保留无关紧要的空白，而`PreserveWhitespace`值表示我们希望保留空白。类似地，在将文档保存回磁盘时，`SaveOptions`值控制空白行为。`None`值表示文档将被缩进，并且不会保留无关紧要的空白，而`DisableFormatting`值表示我们不想缩进文档，并且空白将按原样保留。加载到`XElement`中的 XML 内容使用`XElement`类的`ToString()`方法显示在消息框中。

尝试在取消选中复选框（见图 13-11）和选中复选框（见图 13-12）的情况下运行应用程序。请注意，图 13-12 中的消息框保留了空白。

![A160895_2_En_13_Fig12_HTML.jpg](img/A160895_2_En_13_Fig12_HTML.jpg)

Figure 13-12.

使用 LoadOptions.PreserveWhitespace 的输出

![A160895_2_En_13_Fig11_HTML.jpg](img/A160895_2_En_13_Fig11_HTML.jpg)

Figure 13-11.

使用 LoadOptions.None 的输出

**注意**

请记住，就像 XML DOM 一样，当你保留空白时，解析过程会受到影响（请参阅第 2 章“处理空白”部分的讨论）。但是，由于 LINQ to XML 允许你以灵活的方式查询 XML 树，因此只要你不依赖逻辑中的元素计数，空白就不会造成任何问题。

## 处理命名空间

有时，你正在处理的 XML 数据可能使用了 XML 命名空间。在这种情况下，你可能希望找出有关 XML 数据使用的命名空间的信息。`XElement`类的`Name`属性提供了一个方便的位置来获取有关命名空间的所有信息。

为了说明`Name`属性的用法，我们将创建一个如图 13-13 所示的应用程序。

![A160895_2_En_13_Fig13_HTML.jpg](img/A160895_2_En_13_Fig13_HTML.jpg)

Figure 13-13.

获取命名空间信息

该应用程序包含一个“加载”按钮，用于加载`Employees.xml`文件。然后，命名空间详细信息会显示在标签控件中。在此示例中，我们使用第 2 章清单 2-21 中的`Employees.xml`文件。完整文件的一部分在清单 13-22 中提供。

```

Nancy
Davolio
(206) 555-9857
...
Listing 13-22.
带有命名空间的 Employees.xml
```

此清单的各种标记标签都带有命名空间限定。“加载”按钮的`Click`事件处理程序如清单 13-23 所示。



```csharp
private void button1_Click(object sender, EventArgs e)
{
    XElement root = XElement.Load($"{Application.StartupPath}\\employees.xml");
    label4.Text = root.Name.NamespaceName;
    label5.Text = root.Name.LocalName;
    label6.Text = root.Name.ToString();
}
```
*清单 13-23. 使用 Name 属性获取命名空间信息*

该代码将 `Employees.xml` 文件加载到 `XElement` 类的实例中。`XElement` 的 `Name` 属性类型为 `XName`。`XName` 类的 `Namespace` 属性提供完整的命名空间名称。`LocalName` 属性返回不带命名空间限定符的元素名称，例如 `employee`，而调用 `ToString()` 方法则返回元素名称及其命名空间限定符。请注意，图 13-13 中显示了命名空间限定的元素名称。命名空间用大括号（`{` 和 `}`）括起来，后跟元素的本地名称。

## 构造元素时指定命名空间

当以编程方式创建 XML 树时，需要使用 `XNamespace` 类指定与之关联的命名空间信息。为了说明如何实现，我们将开发一个如图 13-14 所示的应用程序。

![A160895_2_En_13_Fig14_HTML.jpg](img/A160895_2_En_13_Fig14_HTML.jpg)

*图 13-14. 创建带有命名空间的 XML 树的应用程序*

该应用程序包含四个文本框，用于输入命名空间名称、命名空间前缀（如果有）、名字和姓氏。单击“创建 XML 树”按钮，将按需创建 `XElement` 和 `XAttribute` 实例，并在消息框中显示生成的 XML 树。该按钮的 `Click` 事件处理程序如清单 13-24 所示。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XNamespace ns = textBox1.Text;
    XElement root = new XElement(ns + "employee",
        new XElement(ns + "firstname", textBox3.Text),
        new XElement(ns + "lastname", textBox4.Text)
    );
    if (textBox2.Text == "")
    {
        root.SetAttributeValue("xmlns", ns);
    }
    else
    {
        root.SetAttributeValue(XNamespace.Xmlns + textBox2.Text, ns);
    }
    MessageBox.Show(root.ToString());
}
```
*清单 13-24. 使用 XNamespace 指定命名空间信息*

该代码创建了一个 `XNamespace` 类的实例，并按照文本框中的指示设置命名空间名称。请注意，`=` 运算符已被重载，因此可以直接将字符串值赋给其实例。然后创建 `<employee>` 元素。在指定元素名称时，代码将元素名称附加到命名空间之后。如果未指定命名空间前缀，则会向根元素添加一个名为 `xmlns` 的属性。通过这种方式，代码为 XML 树定义了一个默认命名空间。如果指定了命名空间前缀，则该前缀会被附加到 `xmlns` URI 之后（有关 `xmlns` 的更多信息，请参见 [`http://www.w3.org/2000/xmlns/`](http://www.w3.org/2000/xmlns/)）。请注意 `XNamespace.Xmlns` 属性的使用，它返回一个对应于 `xmlns` URI 的 `XNamespace` 对象。最后，使用消息框显示生成的 XML 树。图 13-15 展示了一个 XML 树的生成示例。

![A160895_2_En_13_Fig15_HTML.jpg](img/A160895_2_En_13_Fig15_HTML.jpg)

*图 13-15. 包含命名空间信息的 XML 树*

## 验证 XML 文档

XML 文档通常会根据 XML 架构进行验证，以确保数据的正确性。在第 5 章中，您学习了使用 `XmlDocument`、`XmlReader` 和 `XPathNavigator` 进行验证的技术。现在，我们来了解如何使用 LINQ to XML 根据 XML 架构验证 XML 文档。`XDocument` 和 `XElement` 类都提供了一个名为 `Validate()` 的扩展方法，用于根据 XML 架构验证 XML 数据。请记住，要访问 `Validate()` 扩展方法，必须在代码中导入 `System.Xml.Schema` 命名空间。

> **注意**  
> 扩展方法使您能够向现有类添加方法，而无需继承或修改原始类。它们是一种特殊的静态方法，调用方式如同扩展类上的实例方法。

为了说明 `Validate()` 方法的使用，我们将创建一个如图 13-16 所示的应用程序。

![A160895_2_En_13_Fig16_HTML.jpg](img/A160895_2_En_13_Fig16_HTML.jpg)

*图 13-16. 根据 XML 架构验证 XDocument 的应用程序*

该应用程序包含两个文本框和一个按钮。文本框分别接受要验证的 XML 文档的路径和 XML 架构文件的路径。单击“验证”按钮会将 XML 文档加载到 `XDocument` 实例中，并根据提供的架构验证该文档。验证过程中的错误（如果有）会报告给用户。在此示例中，我们将使用在第 5 章中开发的 `Employees.xsd` 架构文件来验证 `Employees.xml` 文件。为了快速回顾 XSD 架构文件的结构，清单 13-25 展示了其中的一部分。

```
...
```
*清单 13-25. Employees.xsd 的部分标记*

“验证”按钮的 `Click` 事件处理程序如清单 13-26 所示。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XDocument doc = XDocument.Load(textBox1.Text);
    XmlSchemaSet schema = new XmlSchemaSet();
    schema.Add(null, textBox2.Text);
    ValidationEventHandler handler = new ValidationEventHandler(MyHandler);
    doc.Validate(schema, handler);
}
public void MyHandler(object sender, ValidationEventArgs e)
{
    MessageBox.Show(e.Message);
}
```
*清单 13-26. 根据 XSD 架构进行验证*

该代码将源 XML 文档加载到 `XDocument` 类的实例中。然后，它创建一个 `XmlSchemaSet`，并使用 `Add()` 方法将指定的 XML 架构添加到其中。`XDocument` 类的 `Validate()` 扩展方法接受两个参数：`XmlSchemaSet` 和一个事件处理程序，该处理程序在验证失败时被调用。事件处理程序的类型为 `ValidationEventHandler`。在我们的示例中，`MyHandler()` 方法充当事件处理程序。通过调用 `Validate()` 方法触发验证。如果存在任何验证错误，则会调用 `MyHandler()` 事件处理程序。`MyHandler()` 事件处理程序接收一个类型为 `ValidationEventArgs` 的参数。`ValidationEventArgs` 类的 `Message` 属性提供有关验证错误的信息。

为了测试代码，请从 `Employees.xml` 文件的第一个 `<employee>` 元素中移除 `employeeid` 属性，然后运行应用程序。图 13-17 显示了示例运行后的验证错误消息。

![A160895_2_En_13_Fig17_HTML.jpg](img/A160895_2_En_13_Fig17_HTML.jpg)

*图 13-17. 验证错误*

## 转换 XML 树

在第 6 章中，我们讨论了如何使用 XSLT 样式表转换 XML 数据。尽管该方法仍然有效，但 LINQ to XML 提供了一种新的便捷方式来转换 XML 数据。使用这种新方法，您可以在完全不了解 XSLT 的情况下，将 XML 从一种结构转换为另一种结构。



