# 应用程序说明

该应用程序包含一个文本框，用于输入员工的名字或姓氏。单选按钮允许您选择是按名字还是姓氏进行搜索。点击“搜索”按钮后，会调用 `SelectNodes()` 方法。返回的 `<employee>` 节点被收集在一个 `XmlNodeList` 中。组合框显示匹配的员工 ID 列表。您可以选择一个员工 ID，然后点击“显示详情”按钮来显示员工详细信息。

如果您查看应用程序的源代码，您会在窗体级别找到一个 `XmlNodeList` 类型的变量声明：

```csharp
XmlNodeList list = null;
```

我们在窗体级别声明该变量，因为它会在多个事件处理函数中使用。

“搜索”按钮的 `Click` 事件处理程序如清单 2-9 所示。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    doc.Load($"{Application.StartupPath}\\employees.xml");
    if (radioButton1.Checked)
    {
        list = doc.SelectNodes($"//employee[./firstname/text()='{textBox1.Text}']");
    }
    else
    {
        list = doc.SelectNodes($"//employee[./lastname/text()='{textBox1.Text}']");
    }
    foreach (XmlNode node in list)
    {
        comboBox1.Items.Add(node.Attributes["employeeid"].Value);
    }
}
清单 2-9. 使用 SelectNodes() 方法
```

上述代码首先创建了一个 `XmlDocument` 类的实例。然后，它使用 `Load()` 方法加载 `Employees.xml` 文件。接着，它检查单选按钮以确定是按名字还是姓氏进行搜索。我们想要搜索 `<employee>` 节点，这些节点的 `<firstname>` 或 `<lastname>` 与文本框中输入的值匹配。这是通过调用 `XmlDocument` 类的 `SelectNodes()` 方法实现的。`SelectNodes()` 方法接受 XPath 字符串，并返回一个包含匹配节点的 `XmlNodeList`。请仔细查看 XPath 语法。因为我们想要选择 `<employee>` 节点，所以指定了 `//employee`。但我们并不想选择所有的 `<employee>` 节点，因此我们将过滤条件放在一对方括号（`[]`）中。为了表示 `<firstname>` 和 `<lastname>` 节点的文本值，我们使用了 `text()` XPath 函数。

然后，代码遍历 `XmlNodeList` 并将员工 ID 添加到组合框中。`employeeid` 属性的值通过使用 `XmlNode` 类的 `Attributes` 集合来检索。

用户将选择他们想要查看详情的员工 ID，然后点击“显示详情”按钮。清单 2-10 显示了“显示详情”按钮的 `Click` 事件处理程序中的代码。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    label8.Text = list[comboBox1.SelectedIndex].ChildNodes[0].InnerText;
    label9.Text = list[comboBox1.SelectedIndex].ChildNodes[1].InnerText;
    label10.Text = list[comboBox1.SelectedIndex].ChildNodes[2].InnerText;
    label11.Text = list[comboBox1.SelectedIndex].ChildNodes[3].InnerText;
}
清单 2-10. 显示员工详细信息
```

该代码只是从 `XmlNodeList` 中检索所需的 `XmlNode`。节点的子节点通过使用 `ChildNodes` 集合来访问。`XmlNode` 类的 `InnerText` 属性返回每个子节点的文本。

## 使用 `SelectSingleNode()` 方法选择单个特定节点

`SelectSingleNode()` 方法与您刚刚学到的 `SelectNodes()` 方法非常相似，但有一个区别。它不是以 `XmlNodeList` 的形式返回一个 `XmlNode` 对象列表，而是简单地返回第一个匹配的 `XmlNode`。

要测试此方法，您可以修改前面的示例，如清单 2-11 所示。

```csharp
XmlNode node = null;
private void button1_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    doc.Load($"{Application.StartupPath}\\employees.xml");
    if (radioButton1.Checked)
    {
        node = doc.SelectSingleNode($"//employee[./firstname/text()='{textBox1.Text}']");
    }
    else
    {
        node = doc.SelectSingleNode($"//employee[./lastname/text()='{textBox1.Text}']");
    }
    if (node != null)
    {
        comboBox1.Items.Add(node.Attributes["employeeid"].Value);
    }
}
private void button2_Click(object sender, EventArgs e)
{
    label8.Text = node.ChildNodes[0].InnerText;
    label9.Text = node.ChildNodes[1].InnerText;
    label10.Text = node.ChildNodes[2].InnerText;
    label11.Text = node.ChildNodes[3].InnerText;
}
清单 2-11. 使用 SelectSingleNode() 方法
```

现在，代码在窗体级别声明了一个 `XmlNode` 类型的变量。“搜索”按钮的 `Click` 事件处理程序调用了 `SelectSingleNode()` 方法，该方法接受与上一个示例相同的 XPath 表达式。此方法返回第一个匹配的节点，而不是一个 `XmlNodeList`，尽管我们的搜索条件不一定能返回任何匹配的节点。因此，代码仅在 `XmlNode` 变量不为 `null` 时才访问它。在“显示详情”按钮的 `Click` 事件中，`XmlNode` 变量 `node` 被用来检索员工详细信息。

## 修改 XML 文档

到目前为止，我们已经了解了如何读取 XML 文档、如何导航文档以及如何根据标签名称、ID 和 XPath 表达式进行搜索。但是如何修改它们呢？这就是本节的主题。

通常，业务需求要求修改底层的 XML 文档。这种修改可以是添加、删除或更改节点或属性。正如您之前所见，DOM 是一个可读写的解析器。这意味着 DOM API 也允许您修改文档。

为了说明使用多个 `System.Xml` 类来修改 XML 文档，我们将开发一个 Windows Forms 应用程序，如图 2-7 所示。

![A160895_2_En_2_Fig7_HTML.jpg](img/A160895_2_En_2_Fig7_HTML.jpg)

图 2-7. Employees.xml 文件的数据录入界面

该应用程序代表了 `Employees.xml` 文件的完整数据录入界面。该应用程序允许我们执行以下任务：
*   借助 VCR 按钮（用于导航到上一条、下一条、第一条和最后一条记录的按钮通常称为 VCR 按钮）在可用员工之间导航。
*   添加新员工。
*   修改特定员工的详细信息。员工 ID 属性充当 XML 文档的主键，因此不能更改。
*   删除现有员工。

如果您查看上述应用程序的源代码，您会看到两个窗体级别的变量，如下所示：

```csharp
XmlDocument doc = new XmlDocument();
int CurrentNodeIndex = 0;
```

`XmlDocument` 实例在整个应用程序中使用。整型变量 `CurrentNodeIndex` 用于跟踪当前正在显示的员工记录（它主要用于导航按钮）。

窗体的 `Load` 事件处理程序如清单 2-12 所示。

# XML文档操作示例

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    doc.Load($"{Application.StartupPath}\\employees.xml");
    foreach (XmlNode node in doc.DocumentElement.ChildNodes)
    {
        comboBox1.Items.Add(node.Attributes["employeeid"].Value);
    }
    FillControls();
}
```

清单 2-12. 填充控件

前面的代码通过 `Load()` 方法加载了 `Employees.xml` 文件。然后它遍历所有 `<employee>` 节点，并用员工 ID 填充组合框。`employeeid` 属性通过 `XmlNode` 类的 `Attributes` 集合获取。最后，代码调用了一个名为 `FillControls()` 的辅助方法。该方法简单地从当前 `<employee>` 节点中提取名字、姓氏、家庭电话和备注，并显示在各个文本框中。我们稍后将详细讨论 `FillControls()` 方法。

## 在各种节点间导航

该应用程序借助 VCR 导航按钮，允许你在各个 `<employee>` 节点间导航。清单 2-13 展示了导航按钮的工作原理。

```
//go to first record
private void button4_Click(object sender, EventArgs e)
{
CurrentNodeIndex = 0;
FillControls();
}
//go to previous record
private void button5_Click(object sender, EventArgs e)
{
CurrentNodeIndex--;
if (CurrentNodeIndex = doc.DocumentElement.ChildNodes.Count)
{
CurrentNodeIndex = doc.DocumentElement.ChildNodes.Count-1;
}
FillControls();
}
//go to last record
private void button7_Click(object sender, EventArgs e)
{
CurrentNodeIndex = doc.DocumentElement.ChildNodes.Count - 1;
FillControls();
}
```

清单 2-13. 导航按钮的工作原理

在“第一条记录（<<）”按钮的 `Click` 事件中，代码将 `CurrentNodeIndex` 变量设置为 `0`，并调用 `FillControls()` 方法。然后，`FillControls()` 方法根据 `CurrentNodeIndex` 变量的值填充各个控件。

“上一条记录（<）”按钮的 `Click` 事件处理程序会递减 `CurrentNodeIndex` 变量。如果该值小于零，事件处理程序会将其设置为 `0`。然后调用 `FillControls()` 方法。

在“下一条记录（>）”按钮的 `Click` 事件处理程序中，代码会递增 `CurrentNodeIndex` 变量。如果该值超过了 `<employee>` 节点的总数，事件处理程序会将其设置为员工节点总数减一的新值。这是必要的，因为与.NET 中的任何其他集合一样，`ChildNodes` 集合也是从零开始的。

最后，“最后一条记录（>>）”按钮的 `Click` 事件处理程序将 `CurrentNodeIndex` 变量设置为员工节点总数减一。

现在你已经了解了应用程序的导航系统是如何工作的，让我们进入更有趣的部分——修改、删除和添加 XML 内容。

## 修改现有内容

要修改一个 `<employee>` 节点，我们首先需要从 `<employee>` 节点列表中检索它。员工的 ID 将从组合框中获取。要检索 `<employee>` 节点，我们可以使用 `SelectNodes()` 或 `SelectSingleNode()` 方法。在我们的示例中，因为只有一个 `<employee>` 节点与给定的员工 ID 匹配，所以 `SelectSingleNode()` 是更好的选择。获取对 `<employee>` 节点的引用后，我们可以更改其子节点。实现此逻辑的完整代码如清单 2-14 所示。

```
private void button2_Click(object sender, EventArgs e)
{
XmlNode node=doc.SelectSingleNode($"//employee[@employeeid='{comboBox1.Text}']");
if (node != null)
{
node.ChildNodes[0].InnerText = textBox1.Text;
node.ChildNodes[1].InnerText = textBox2.Text;
node.ChildNodes[2].InnerText = textBox3.Text;
XmlCDataSection notes = doc.CreateCDataSection(textBox4.Text);
node.ChildNodes[3].ReplaceChild(notes, node.ChildNodes[3].ChildNodes[0]);
}
doc.Save($"{Application.StartupPath}\\employees.xml");
}
```

清单 2-14. 修改现有内容

首先，代码通过 `SelectSingleNode()` 方法检索与所选员工 ID 匹配的 `<employee>` 节点。请仔细注意所使用的 XPath 表达式。在 XPath 表达式中，属性以 `@` 符号为前缀。因此，`@employeeid` 指的是 `<employee>` 节点的 `employeeid` 属性。`SelectSingleNode()` 方法以 `XmlNode` 对象的形式返回所选节点。在继续并更改其内容之前，我们需要确保 `SelectSingleNode()` 已返回一个节点。这是通过检查返回的节点是否为 null 来完成的。

从 `SelectSingleNode()` 方法返回的 `XmlNode` 将是一个 `<employee>` 节点。这意味着它将有四个子节点：`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`。这四个子节点的 `InnerText` 属性就是相应节点的文本值。在 `if` 条件内部，代码将所有四个子节点的 `InnerText` 属性设置为各自文本框中的值。这里有一件有趣的事情需要注意。`<notes>` 元素包含自由文本，其中可能包含特殊标记符号，如 `<`、`>` 和 `"`。如果我们简单地将 `<notes>` 节点的 `InnerText` 属性赋值为新值，那么在以后访问文档时可能会产生问题。

请记住，我们之前将 `<notes>` 节点的内容写成了 `CDATA` 节以避免此类问题，因此我们也必须将新数据写为 `CDATA` 节。`CDATA` 节由一个名为 `XmlCDataSection` 的类表示。`XmlDocument` 类的 `CreateCDataSection()` 方法使用提供的文本创建一个新的 `CDATA` 节（提供的整个文本都放在 `<![CDATA[. . .]]>` 内）。要更改现有 `CDATA` 节的内容，代码会调用 `XmlNode` 类的 `ReplaceChild()` 方法。`ReplaceChild()` 方法接受新节点和旧节点作为参数。然后，旧节点将被新节点替换。

在对 XML 文档进行任何更改后，必须将整个文档保存到磁盘以持久化更改。这是通过使用 `XmlDocument` 类的 `Save()` 方法完成的。`Save()` 方法接受你想要保存文件的目标路径。在我们的示例中，因为我们想用修改后的版本覆盖现有的 `Employees.xml` 文件，所以我们提供了与原始文件相同的路径。

## 删除现有内容

删除一个 `<employee>` 节点需要根据员工 ID 从可用员工列表中找到它，然后将其从文档中移除。实现删除功能的代码如清单 2-15 所示。

```
private void button3_Click(object sender, EventArgs e)
{
XmlNode node = doc.SelectSingleNode($"//employee[@employeeid='{comboBox1.Text}']");
if (node != null)
{
doc.DocumentElement.RemoveChild(node);
}
doc.Save($"{Application.StartupPath}\\employees.xml");
UpdateLabel();
}
```

清单 2-15. 删除一个节点

代码通过`SelectSingleNode()`方法检索我们要删除的节点。要从`ChildNodes`集合中删除节点，`XmlNode`类提供了一个名为`RemoveChild()`的方法。`RemoveChild()`方法接受一个对要从`ChildNodes`集合中移除的`XmlNode`的引用。在我们的例子中，我们想要移除整个`<employee>`节点，它是`<employees>`根元素的一个子节点。因此，代码在`DocumentElement`（即文档的根节点）上调用了`RemoveChild()`方法。

节点被删除后，通过使用`XmlDocument`类的`Save()`方法将文件保存到磁盘。`UpdateLabel()`辅助方法简单地更新状态标签上显示的当前记录编号。

## 添加新内容