# XPath 节点选择与导航

## 选择包含特定文本的节点

要选择名字中包含 “Nancy” 的员工：

```
employees/employee[contains(firstname,'Nancy')]
```

要选择第一个员工的名字：

```
employees/employee/firstname[text()]
```

## 选择单个节点

`Select()` 方法返回评估 XPath 表达式后获得的所有节点。还有一个名为 `SelectSingleNode()` 的方法，它执行提供的 XPath 表达式并返回一个 `XPathNavigator` 对象（而不是 `XPathNodeIterator`），该对象包含指定表达式的第一个匹配节点。然后，您可以使用 `XPathNavigator` 对象来导航节点。当您知道 XPath 表达式将只返回一个节点时，`SelectSingleNode()` 非常方便。例如，在我们的文档中，我们可以使用 `SelectSingleNode()` 来提取匹配特定员工 ID 的员工。

为了说明 `SelectSingleNode()` 的用法，您需要开发一个如图 4-4 所示的应用程序。

![A160895_2_En_4_Fig4_HTML.jpg](img/A160895_2_En_4_Fig4_HTML.jpg)

**图 4-4.** 使用 `SelectSingleNode()` 方法

该应用程序包含一个用于接受员工 ID 的文本框和九个标签。单击“Show”按钮会显示员工的详细信息，并且由于员工 ID 在 `Employees.xml` 中是唯一的，我们可以安全地在此处使用 `SelectSingleNode()`。清单 4-4 显示了相关代码。

```
private void button1_Click(object sender, EventArgs e)
{
    XPathDocument doc =
        new XPathDocument($"{Application.StartupPath}\\employees.xml");
    XPathNavigator navigator = doc.CreateNavigator();
    XPathNavigator result =
        navigator.SelectSingleNode($"employees/employee
        [@employeeid={textBox1.Text}]");
    result.MoveToFirstChild();
    do
    {
        switch (result.Name)
        {
            case "firstname":
                label6.Text=result.Value;
                break;
            case "lastname":
                label7.Text=result.Value;
                break;
            case "homephone":
                label8.Text=result.Value;
                break;
            case "notes":
                label9.Text=result.Value;
                break;
        }
    }
    while (result.MoveToNext());
}
```

**清单 4-4.** 调用 `SelectSingleNode()` 方法

代码从 `XPathDocument` 类获取一个 `XPathNavigator` 对象。为了检索具有指定员工 ID 的 `<employee>` 节点，我们通过提供适当的 XPath 表达式来使用 `SelectSingleNode()`。它依次返回包含返回节点的 `XPathNavigator` 对象。

然后，代码遍历返回的 `<employee>` 节点的所有子节点（`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`）。每次迭代中，通过使用 `XPathNavigator` 的 `Value` 属性提取相应的值。

## 选择子节点、祖先节点和后代节点

除了 `Select()` 和 `SelectSingleNode()` 之外，您还可以使用三种专门的方法：

*   `SelectChildren()` 方法接受子节点的名称，并返回一个 `XPathNodeIterator`，其中包含当前节点中所有匹配所提供名称的子节点。
*   `SelectAncestors()` 方法接受要选择的祖先节点的名称，并返回一个 `XPathNodeIterator`，其中包含当前节点的所有祖先节点。
*   `SelectDescendants()` 方法接受一个节点名称，并返回一个 `XPathNodeIterator`，其中包含当前节点中所有匹配所提供名称的后代节点。

这些方法针对性能进行了优化，因此比等效的 XPath 表达式更快。

## 编译 XPath 表达式

如果您反复使用相同的 XPath 表达式，可以通过使用 `XPathNavigator` 类的 `Compile()` 方法来提高代码性能。此方法接受一个 XPath 表达式字符串，对其进行编译，并返回一个 `XPathExpression` 类的实例。然后可以将此实例提供给 `Select()` 和 `SelectSingleNode()` 方法。

要查看 `Compile()` 方法的实际应用，您需要修改我们为选择节点开发的示例（参见“选择节点”部分）。修改后的代码在清单 4-5 中给出。

```
private void button1_Click(object sender, EventArgs e)
{
    XPathDocument doc =
        new XPathDocument($"{Application.StartupPath}\\employees.xml");
    XPathNavigator navigator = doc.CreateNavigator();
    XPathExpression expression = navigator.Compile(textBox1.Text);
    XPathNodeIterator iterator = navigator.Select(expression);
    try
    {
        ...
```

**清单 4-5.** 使用 `XPathExpression` 和 `Compile()` 方法

请注意以粗体标记的行。代码通过调用 `XPathNavigator` 的 `Compile()` 方法创建了一个 `XPathExpression` 类的实例。然后将此 `XPathExpression` 实例传递给 `Select()` 方法。应用程序的其余代码保持不变。您可以将同一个 `XPathExpression` 实例传递给任意数量的 `Select()` 或 `SelectSingleNode()` 调用。

## 在属性之间导航

之前，我们通过使用 `XPathNavigator` 类的 `GetAttribute()` 方法来访问属性值。但是，还有一种替代技术，允许您通过使用 `XPathNavigator` 的三个方法在可用属性之间移动：`MoveToAttribute()`、`MoveToFirstAttribute()` 和 `MoveToNextAttribute()`。这些方法分别允许您移动到特定属性、第一个属性和下一个属性。

前面的示例可以修改为如清单 4-6 所示。

```
navigator.MoveToAttribute("employeeid", "");
string id = navigator.Value;
navigator.MoveToParent();
```

**清单 4-6.** 使用 `MoveTo...` 方法访问属性

如您所见，代码现在调用 `MoveToAttribute()` 方法而不是 `GetAttribute()`。`MoveToAttribute()` 方法接受与 `GetAttribute()` 相同的两个参数，即属性名称和属性命名空间。这次要访问属性的值，我们使用 `XPathNavigator` 的 `Value` 属性。由于光标已移动到 `employeeid` 属性，`Value` 属性返回其值。在继续之前，通过调用 `MoveToParent()` 方法将光标重新定位到 `<employee>` 节点。

## 检索内部和外部 XML

在前面的章节中，我们使用 `XPathNavigator` 的 `Value` 属性来访问各种属性和节点的文本。还有两个属性——`InnerXml` 和 `OuterXml`——它们将 `XPathNavigator` 的内容作为字符串返回。`InnerXml` 属性返回所有子节点的完整标记（不包括当前节点的任何标记），而 `OuterXml` 属性返回该节点及其所有子节点的完整标记。

要查看这些属性的用法，您需要开发一个如图 4-5 所示的应用程序。

![A160895_2_En_4_Fig5_HTML.jpg](img/A160895_2_En_4_Fig5_HTML.jpg)

**图 4-5.** 内部和外部 XML

# 该应用程序包含两个单选按钮...清单 4-7

该应用程序包含两个单选按钮，用于指示内部或外部 XML 选项。“Read”按钮读取 `Employees.xml` 文件，并根据所做的选择显示内容。清单 4-7 显示了包含相关代码的“Read”按钮的 `Click` 事件处理程序。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XPathDocument doc=new XPathDocument($"{Application.StartupPath}\\employees.xml");
    XPathNavigator navigator = doc.CreateNavigator();
    navigator.MoveToRoot();
    navigator.MoveToFirstChild();
    while (navigator.MoveToNext())
    {
        if (radioButton1.Checked)
        {
            MessageBox.Show(navigator.InnerXml);
        }
        else
        {
            MessageBox.Show(navigator.OuterXml);
        }
    }
}
```

`清单 4-7.` 使用 `InnerXml` 和 `OuterXml` 属性

代码像之前一样创建了一个 `XPathDocument` 实例。然后通过调用 `XPathDocument` 类的 `CreateNavigator()` 方法获取 `XPathNavigator`。正如你在前面的示例中所学，光标被定位在 `<employees>` 节点上。最后，通过使用 `XPathNavigator` 类的 `InnerXml` 和 `OuterXml` 属性来检索 `<employees>` 节点的全部内容。`InnerXml` 和 `OuterXml` 的结果消息框分别如图 4-6 和 4-7 所示。

![A160895_2_En_4_Fig7_HTML.jpg](img/A160895_2_En_4_Fig7_HTML.jpg)

图 4-7. `OuterXml` 属性的输出

![A160895_2_En_4_Fig6_HTML.jpg](img/A160895_2_En_4_Fig6_HTML.jpg)

图 4-6. `InnerXml` 属性的输出

请注意 `OuterXml` 如何返回 `<employees>` 节点的标记，而 `InnerXml` 则不会。

## 从 `XPathNavigator` 获取 `XmlReader`

尽管 `XPathNavigator` 允许你读取 XML 文档，但有时你可能希望将一组节点从 `XPathNavigator` 传递给 `XmlReader`。然后 `XmlReader` 可以进一步读取返回的节点。这可以通过使用 `XPathNavigator` 的 `ReadSubTree()` 方法来实现。

为了演示如何从 `XPathNavigator` 获取 `XmlReader`，你需要构建一个如图 4-8 所示的 Windows 窗体应用程序。

![A160895_2_En_4_Fig8_HTML.jpg](img/A160895_2_En_4_Fig8_HTML.jpg)

图 4-8. 从 `XPathNavigator` 获取 `XmlReader`

该应用程序包含一个用于输入员工 ID 的文本框、一个按钮和九个标签。单击“显示”按钮后，窗体上会显示员工详细信息。

清单 4-8 显示了“显示”按钮的 `Click` 事件处理程序。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XPathDocument doc=new XPathDocument($"{Application.StartupPath}\\employees.xml");
    XPathNavigator navigator = doc.CreateNavigator();
    navigator.MoveToRoot();
    navigator.MoveToFirstChild();
    while (navigator.MoveToNext())
    {
        navigator.MoveToFirstChild();
        do
        {
            string id = navigator.GetAttribute("employeeid", "");
            if (id == textBox1.Text)
            {
                XmlReader reader=navigator.ReadSubtree();
                DisplayDetails(reader);
            }
        }
        while (navigator.MoveToNext());
    }
}
```

`清单 4-8.` 调用 `ReadSubtree()` 方法

代码首先创建了一个 `XPathDocument` 实例。然后通过调用 `CreateNavigator()` 获取 `XPathNavigator`。接着代码遍历文档。导航逻辑你应该很熟悉，因为我们在前面的示例中使用过。每次迭代时，都会将 `employeeid` 属性与文本框中提供的值进行比较。如果匹配，则调用 `XPathNavigator` 的 `ReadSubtree()` 方法。在这种情况下，它会返回一个包含一个 `<employee>` 节点及其所有子节点的 `XmlReader` 实例。返回的 `XmlReader` 被传递给一个名为 `DisplayDetails()` 的辅助函数，如清单 4-9 所示。

```csharp
private void DisplayDetails(XmlReader reader)
{
    while (reader.Read())
    {
        if (reader.NodeType == XmlNodeType.Element)
        {
            switch (reader.Name)
            {
                case "firstname":
                    label6.Text = reader.ReadString();
                    break;
                case "lastname":
                    label7.Text = reader.ReadString();
                    break;
                case "homephone":
                    label8.Text = reader.ReadString();
                    break;
                case "notes":
                    label9.Text = reader.ReadString();
                    break;
            }
        }
    }
    reader.Close();
}
```

`清单 4-9.` `DisplayDetails()` 辅助函数

`DisplayDetails()` 函数遍历所提供的 `XmlReader` 对象，调用其 `Read()` 方法。每次迭代时，通过使用 `XmlReader` 类的 `ReadString()` 方法检索 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 节点的值，并将其分配给标签。最后，通过调用其 `Close()` 方法关闭读取器。

**注意：** 即使调用了 `ReadSubtree()` 方法，`XPathNavigator` 的位置也保持不变。

## 从 `XPathNavigator` 获取 `XmlWriter`

就像你可以从 `XPathNavigator` 创建 `XmlReader` 一样，你也可以从中创建 `XmlWriter`。这在你想将 `XPathNavigator` 中的选定节点写入文件或流时非常有用。`XPathNavigator` 提供了一个名为 `WriteSubtree()` 的方法，该方法接受一个 `XmlWriter` 并将当前节点写入其中。

为了说明这种技术的使用，你需要开发一个如图 4-9 所示的应用程序。

![A160895_2_En_4_Fig9_HTML.jpg](img/A160895_2_En_4_Fig9_HTML.jpg)

图 4-9. 从 `XPathNavigator` 获取 `XmlWriter`

该应用程序包含两个文本框：一个用于接受要提取的员工 ID，另一个用于指定存储提取的员工详细信息的文件路径。

清单 4-10 显示了“写入”按钮的 `Click` 事件处理程序。

# 使用 `XPathDocument` 和 `XPathNavigator` 提取 XML 节点

```csharp
private void button1_Click(object sender, EventArgs e)
{
XPathDocument doc =
new XPathDocument($"{Application.StartupPath}\\employees.xml");
XPathNavigator navigator = doc.CreateNavigator();
navigator.MoveToRoot();
navigator.MoveToFirstChild();
while (navigator.MoveToNext())
{
navigator.MoveToFirstChild();
do
{
string id = navigator.GetAttribute("employeeid", "");
if (id == textBox1.Text)
{
XmlTextWriter writer = new XmlTextWriter(textBox2.Text, null);
navigator.WriteSubtree(writer);
writer.Close();
if (MessageBox.Show("Do you want to see the file?",
"Question",
MessageBoxButtons.YesNo) == DialogResult.Yes)
{
System.Diagnostics.Process.Start(textBox2.Text);
}
}
}
while (navigator.MoveToNext());
}
}
清单 4-10. 调用 `WriteSubtree()` 方法
```

代码像之前一样创建了 `XPathDocument` 和 `XPathNavigator` 的实例。然后它开始导航文档并找到匹配的 `<employee>` 节点。找到匹配的员工后，代码创建一个 `XmlTextWriter` 实例（回想一下 `XmlTextWriter` 继承自 `XmlWriter` 抽象类），并将文本框中输入的文件路径提供给构造函数。虽然我们的示例将数据写入磁盘文件，但任何可写流都可以使用。

为了将匹配的员工写入 `XmlTextWriter`，代码调用了 `XPathNavigator` 的 `WriteSubtree()` 方法。`WriteSubtree()` 方法接受任何派生自 `XmlWriter` 基类的类，并将当前节点的内容写入其中。在我们的示例中，它将是 `<employee>` 节点及其子节点。写入完成后，通过调用其 `Close()` 方法关闭 `XmlTextWriter`。然后代码询问用户是否要打开生成的文件，如图 4-10 所示。

![A160895_2_En_4_Fig10_HTML.jpg](img/A160895_2_En_4_Fig10_HTML.jpg)

图 4-10. 提示用户打开生成的文件

如果用户单击“是”，则生成的 XML 文件会在浏览器中打开。请注意使用了 `System.Diagnostics` 命名空间中的 `Process` 类。该类的 `Start()` 方法接受一个文件名，并在其关联的应用程序中打开它。图 4-11 显示了一个提取了 `<employee>` 子树的示例输出文档。

![A160895_2_En_4_Fig11_HTML.jpg](img/A160895_2_En_4_Fig11_HTML.jpg)

图 4-11. 生成的 XML 文档

# 使用 `XPathNavigator` 类编辑 XML 文档

到目前为止，我们使用 `XPathNavigator` 来导航和读取底层 XML 文档中的值。但是，也可以修改底层文档，尽管必须从 `XmlDocument` 类获取 `XPathNavigator` 才能这样做。从 `XPathDocument` 获取的 `XPathNavigator` 实例是只读的，因此不能用于编辑。你可以通过使用 `XPathNavigator` 的 `CanEdit` 属性来检查其实例是否可编辑，如果实例可编辑则返回 `true`，否则返回 `false`。