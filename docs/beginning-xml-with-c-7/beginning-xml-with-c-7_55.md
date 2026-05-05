# 处理 XML 命名空间与命名空间前缀

在传统的 XML 技术中，处理 XML 命名空间和命名空间前缀是一件繁琐的事情。`LINQ to XML` 通过在运行时自动进行适当的替换，为开发者消除了处理命名空间前缀的复杂性。

## 重命名 XML 节点

在 DOM 中，你无法直接重命名一个节点。你需要创建一个新节点，然后将旧节点的子节点复制到新节点中。`LINQ to XML` 通过允许你直接重命名节点来简化此任务。

## 用于加载 XML 的静态方法

在使用 DOM 时，你必须先实例化 `XmlDocument` 类，然后才能加载 XML 文档。然而，`LINQ to XML` 允许你通过静态方法加载 XML 数据，从而简化了你的代码。

## 空白处理

当你从磁盘读取 XML 文件时，它通常包含以缩进形式存在的空白。就 XML 处理而言，这种空白根本不是你的关注点。然而，在将数据保存回去时，你可能希望保留这些缩进。`LINQ to XML` 为你简化了空白处理。默认情况下，当你保存 XML 文档时，只会保存有意义的空白。当然，如果你愿意，可以更改此默认行为。

## XML 转换

XSLT 为 XML 数据转换提供了一种基于规则的声明式方法。然而，许多开发者发现 XSLT 难以掌握，并且花费大量时间开发 XSLT 样式表。`LINQ to XML` 提供了一种大多数开发者都熟悉的编程模型。你可以通过使用函数式构造、从各种来源收集数据并将其组装成新形式来转换 XML 文档。这可以降低开发和维护成本。在处理复杂的、以文档为中心的场景时，XSLT 仍然更胜一筹。

## 何时使用 LINQ to XML

总的来说，如果我们希望应用程序遵循 W3C 标准，并且希望修改已经使用传统方法的现有应用程序，那么传统的 XML 技术会更好。`LINQ to XML` 可以成为新开发的一个选择，前提是不需要遵循 W3C 标准，并且你希望使用熟悉的 C# 语法进行编码，而无需花费太多时间掌握 XML 技术家族。

## LINQ to XML 类层次结构

`LINQ to XML` 为各种目的提供了大量的类集合。这些类位于 `System.Xml.Linq.dll` 程序集的 `System.Xml.Linq` 命名空间中。图 13-3 展示了该层次结构中一些最常用的类。

![A160895_2_En_13_Fig3_HTML.jpg](img/A160895_2_En_13_Fig3_HTML.jpg)

*图 13-3. LINQ to XML 类层次结构*

`XNode` 抽象类表示 XML 树的一个节点。`XContainer`、`XText`、`XComment` 和 `XProcessingInstruction` 类继承自 `XNode` 类。`XContainer` 类又作为 `XDocument` 和 `XElement` 类的基类。正如你可能已经猜到的，这些类分别表示文本节点、注释、处理指令、XML 文档和元素。诸如 `XAttribute`、`XComment`、`XCData` 和 `XDeclaration` 之类的类独立于 `XNode` 层次结构，分别表示属性、注释、CDATA 节和 XML 声明。`XName` 类表示元素（`XElement`）或属性（`XAttribute`）的名称。类似地，`XNamespace` 类表示元素或属性的命名空间。

## 打开现有 XML 文档进行解析

在使用传统 XML DOM 时，你使用 `XmlDocument` 类来加载 XML 文档。`LINQ to XML` 提供了两个类来加载 XML 数据：`XDocument` 和 `XElement`。在大多数情况下，加载 XML 文件、流和片段只需要 `XElement`。然而，在少数情况下，你可能需要使用 `XDocument` 来代替。这些特殊情况包括：

*   你想在顶层添加注释。
*   你想在顶层添加处理指令。
*   你想为 XML 文档使用 DTD。

在任何情况下，你都可以从 URI、`TextReader`、`XmlReader` 甚至 XML 字符串加载 XML 数据。为了演示如何使用 `XElement` 加载 XML 数据，让我们构建一个如图 13-4 所示的应用程序。

![A160895_2_En_13_Fig4_HTML.jpg](img/A160895_2_En_13_Fig4_HTML.jpg)

*图 13-4. 在 XElement 中加载 XML 数据的应用程序*

该应用程序包含四个单选按钮，用于选择加载 XML 数据的位置。文本框允许你指定 XML 文件所在的 URL 或原始 XML 标记。单击“加载”按钮会将数据加载到 `XElement` 中，并显示一个带有成功消息的消息框。加载按钮的 `Click` 事件处理程序如清单 13-8 所示。

```
private void button1_Click(object sender, EventArgs e)
{
    try
    {
        XElement root = null;
        if (radioButton1.Checked)
        {
            root = XElement.Load(textBox1.Text);
        }
        if (radioButton2.Checked)
        {
            StreamReader reader = File.OpenText(textBox1.Text);
            root = XElement.Load(reader);
        }
        if (radioButton3.Checked)
        {
            XmlReader reader = XmlReader.Create(textBox1.Text);
            root = XElement.Load(reader);
        }
        if (radioButton4.Checked)
        {
            root = XElement.Parse(textBox1.Text);
        }
        MessageBox.Show("XML Data Loaded Successfully!");
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

*清单 13-8. 使用 XElement 加载 XML 数据*

该代码包含一系列用于检查所选单选按钮的 `if` 块。前三个 `if` 块使用 `XElement` 类的 `Load()` 方法。请注意，`Load()` 是 `XElement` 类的一个静态方法，它接受 URI、`TextReader` 或 `XmlReader` 作为 XML 数据的源。如果 XML 数据是原始字符串的形式，则使用 `Parse()` 方法而不是 `Load()`。`Load()` 和 `Parse()` 方法返回一个 `XElement` 类的实例，该实例可用于进一步处理。

**注意：** 为了编译清单 13-8 中的代码，你必须导入 `System.IO` 和 `System.Xml.Linq` 命名空间。这适用于本章中说明的大多数示例。

要测试该应用程序，你可以使用我们在第 2 章中创建的同一个 `Employees.xml` 文件（有关完整的 XML 标记，请参见清单 2-2）。

## 导航 XML 树

在 `LINQ to XML` 中，元素的所有子节点都可以通过 `Nodes()` 方法访问。`Nodes()` 方法返回一个 `IEnumerable<XNode>` 序列，可以对其进行迭代以访问各个节点。如果你只对元素感兴趣，可以使用 `Elements()` 方法，该方法返回一个 `IEnumerable<XElement>` 序列。`FirstNode` 和 `LastNode` 属性分别允许你访问第一个和最后一个节点。类似地，后代节点可以通过 `Descendants()` 方法访问。为了观察这些方法中的许多实际应用，我们将开发一个应用程序，该应用程序使用 `Employees.xml` 文件中的数据填充 `TreeView` 控件。应用程序用户界面如图 13-5 所示。

![A160895_2_En_13_Fig5_HTML.jpg](img/A160895_2_En_13_Fig5_HTML.jpg)

*图 13-5. 使用 LINQ to XML 导航 XML 树*

该应用程序包含一个用于显示多个 `<employee>` 元素的 `TreeView` 控件。每个员工的 `TreeNode` 进一步显示有关该员工的信息。填充树视图的实际代码位于“加载树”按钮的 `Click` 事件处理程序中（参见清单 13-9）。



```csharp
private void button1_Click(object sender, EventArgs e)
{
    XElement root = XElement.Load($"{Application.StartupPath}\\Employees.xml");
    TreeNode rootNode = new TreeNode(root.Name.LocalName);
    treeView1.Nodes.Add(rootNode);
    foreach(XElement employee in root.Elements())
    {
        TreeNode employeeNode = new TreeNode("Employee ID :" +
        employee.Attribute("employeeid").Value);
        rootNode.Nodes.Add(employeeNode);
        if (employee.HasElements)
        {
            foreach(XElement employeechild in employee.Descendants())
            {
                TreeNode childNode = new TreeNode(employeechild.Value);
                employeeNode.Nodes.Add(childNode);
            }
        }
    }
}
```
*清单 13-9. 用员工详细信息加载树形控件*

代码首先将 `Employees.xml` 文件加载到 `XElement` 类的实例中。`XElement` 类的 `Name` 属性类型为 `XName`，表示元素的名称。`XName` 类的 `LocalName` 属性返回不带命名空间限定符的基础元素名称。随后使用该名称添加 `TreeView` 的根节点。

由于我们只关心元素，代码使用 `Elements()` 方法检索 `<employees>` 元素的所有子元素。通过 `Attribute()` 方法访问 `<employee>` 元素的 `employeeid` 属性，该方法接受要检索值的属性名称，并返回一个表示该属性的 `XAttribute` 实例。`XAttribute` 类的 `Value` 属性提供了该属性的值。然后为该员工添加一个 `TreeNode` 到 `TreeView` 中。

`XElement` 类的 `HasElements` 布尔属性告诉我们一个元素是否包含任何子元素。如果有，我们使用其 `Descendants()` 方法遍历当前 `<employee>` 元素的所有后代。在我们的示例中，`Descendants()` 方法将分别返回 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 元素的四个 `XElement`。`XElement` 类的 `Value` 属性返回元素的内部内容，然后将其显示在 `TreeNode` 中。

> **注意**  
> 在前面的示例中，我们已知 XML 文档的结构。如果在设计时不知道 XML 标签的嵌套结构，可以使用递归代码遍历整个嵌套层次结构。

## 查找特定元素和属性

搜索 XML 数据是许多场景中的常见需求。LINQ to XML 提供了强大的数据搜索方式。你可以使用 LINQ 的所有功能来创建查询并查找 XML 数据。最常见的是我们需要搜索：

- 匹配特定标签名称的元素
- 包含特定值的元素
- 匹配特定值的属性

在接下来的章节中，我们将开发两个应用程序：一个允许你根据标签名称搜索元素，另一个允许你通过特定员工 ID 获取某个员工。

### 使用 `Descendants()` 方法检索特定元素

当你希望检索一组具有特定标签名称的元素时，`Descendants()` 方法会非常有用。为了演示 `Descendants()` 方法的使用，我们开发一个如图 13-6 所示的应用程序。

![A160895_2_En_13_Fig6_HTML.jpg](img/A160895_2_En_13_Fig6_HTML.jpg)

*图 13-6. 按标签名称搜索元素的应用程序*

该应用程序包含一个用于指定要搜索的标签名称的文本框。点击“搜索”按钮后，结果将显示在列表框中。从列表框中选择特定标签名称后，其值将显示在另一个只读文本框中。标题为“仅查找第一个匹配项”的复选框决定是查找标签名称的所有实例，还是在找到第一个匹配项后结束搜索。

使应用程序运行的代码如清单 13-10 所示。

```csharp
XElement root = null;
XElement[] datasource = null;
private void Form1_Load(object sender, EventArgs e)
{
    root = XElement.Load($"{Application.StartupPath}\\employees.xml");
}
private void button1_Click(object sender, EventArgs e)
{
    textBox2.Text = "";
    var subset = from item in root.Descendants(textBox1.Text)
                 select item;
    if (!checkBox1.Checked)
    {
        datasource = subset.ToArray();
    }
    else
    {
        if (subset.Count() > 0)
        {
            datasource = new XElement[1];
            datasource[0] = subset.First();
        }
    }
    listBox1.DataSource = datasource;
    listBox1.DisplayMember = "Name";
}
private void listBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    textBox2.Text= datasource[listBox1.SelectedIndex].Value;
}
```
*清单 13-10. 使用 `Descendants()` 方法搜索特定元素*

代码声明了两个类级变量：`root` 和 `datasource`。`root` 变量类型为 `XElement`，保存指向 `Employees.xml` 根节点的指针。`datasource` 变量是 `XElement` 类型的数组，用于数据绑定。在窗体的 `Load` 事件中，将 `Employees.xml` 文件加载到 `root` 变量中。

搜索标签名称的主要工作发生在“搜索”按钮的 `Click` 事件处理程序中。注意以粗体显示的 LINQ 查询。它使用了 `XElement` 类的 `Descendants()` 方法。`Descendants()` 方法有两个重载：一个不带任何参数，另一个以元素名称作为参数。前者返回当前节点的所有后代元素，而后者返回所有匹配指定标签名称的后代元素。如果复选框未选中（即我们希望显示指定标签的所有实例），则使用 `ToArray()` 方法将结果转换为 `XElement` 对象数组。否则，我们手动创建一个 `XElement` 数组，并将元素的第一个实例存储在其中。注意使用 `First()` 方法仅检索元素的第一个实例。然后将 `datasource` 变量绑定到列表框。

为了显示元素的实际值，代码处理了列表框的 `SelectedIndexChanged` 事件。在该事件中，只需从 `datasource` 数组中检索选定的 `XElement`，并将其 `Value` 属性显示在文本框中。

要测试该应用程序，请从 Visual Studio 运行它。在搜索文本框中输入 `firstname`，然后单击“搜索”按钮。应用程序应在列表框中列出 `<firstname>` 标签的三个实例。单击任意一个实例，您应该会在另一个文本框中看到其值。

### 基于属性值进行搜索

XML 数据通常需要根据属性值（而不仅仅是标签名称）进行搜索。`Attributes()` 和 `Attribute()` 方法可以帮助您实现这一点。为了演示这些方法的使用，我们将开发一个如图 13-7 所示的应用程序。

![A160895_2_En_13_Fig7_HTML.jpg](img/A160895_2_En_13_Fig7_HTML.jpg)

*图 13-7. 搜索属性值的应用程序*

该应用程序包含一个显示员工 ID 列表的组合框。回想一下，`Employees.xml` 文件将员工 ID 存储在 `<employee>` 元素的 `employeeid` 属性中。选择特定员工 ID 并单击“显示”按钮后，将显示该员工的详细信息（名字、姓氏、家庭电话和备注）。执行搜索的代码如清单 13-11 所示。



```csharp
private void Form1_Load(object sender, EventArgs e)
{
    root = XElement.Load($"{Application.StartupPath}\\employees.xml");
    var result = from item in root.Elements("employee")
                 where item.Attributes("employeeid").Count() > 0
                 select item.Attribute("employeeid").Value;
    foreach (var obj in result)
    {
        comboBox1.Items.Add(obj);
    }
}
private void button1_Click(object sender, EventArgs e)
{
    var result = from item in root.Elements("employee")
                 where item.Attribute("employeeid").Value == comboBox1.SelectedItem.ToString()
                 select item;
    foreach (var obj in result)
    {
        label6.Text = obj.Element("firstname").Value;
        label7.Text = obj.Element("lastname").Value;
        label8.Text = obj.Element("homephone").Value;
        label9.Text = obj.Element("notes").Value;
    }
}
```
*列表 13-11. 搜索属性值*

该代码在窗体的 `Load` 事件中将 `Employees.xml` 文件加载到 `XElement` 实例中。然后，它通过将标签名称指定为 `employee`，在根元素上调用 `Elements()` 方法。这样，只有带有 `employee` 标签名称的元素才会被返回。`where` 子句随后检查这些元素是否包含 `employeeid` 属性，如果包含，则返回 `employeeid` 属性的值。

`Attributes()` 方法有两个重载：一个不带参数，另一个接受属性名称作为参数。前一个重载返回元素的所有属性（以 `XAttribute` 集合的形式），而后一个重载仅返回具有指定名称的属性。`Attribute()` 方法接受要检索的属性名称，并返回与之关联的 `XAttribute` 实例。请注意，查询仅选择了属性值。然后，`foreach` 循环遍历结果，并将员工 ID 填充到组合框中。

在“显示”按钮的 `Click` 事件处理程序中，代码获取一个 `employeeid` 属性与组合框中所选值匹配的元素。`XAttribute` 类的 `Value` 属性表示属性的值。然后，结果会显示在标签控件中。

## 修改 XML 数据

LINQ to XML 提供了添加、删除和更改 XML 树内容的简便方法。这些方法可以通过一个示例得到最好的展示。让我们创建一个如图 13-8 所示的应用程序，它代表 `Employees.xml` 文件的数据录入界面。

![A160895_2_En_13_Fig8_HTML.jpg](img/A160895_2_En_13_Fig8_HTML.jpg)

*图 13-8. Employees.xml 文件的数据录入界面*

该应用程序显示来自 `Employees.xml` 文件的 `<employee>` 元素。您可以使用底部提供的 VCR 控件在各个员工之间导航。您还可以使用组合框跳转到具有特定员工 ID 的员工。“添加”、“更新”和“删除”按钮分别用于在底层 XML 树中添加、更改或删除 `<employee>` 元素。“保存”按钮将修改后的 XML 树保存回 `Employees.xml` 文件。

### 加载 XML 文档

当应用程序启动时，它会将 `Employees.xml` 文件加载到 `XElement` 类的实例中。这是在窗体的 `Load` 事件中完成的（参见列表 13-12）。

```csharp
XElement doc = null;
private void Form1_Load(object sender, EventArgs e)
{
    doc = XElement.Load($"{Application.StartupPath}\\Employees.xml");
    var result = from item in doc.Descendants("employee")
                 select item.Attribute("employeeid").Value;
    foreach (var obj in result)
    {
        comboBox1.Items.Add(obj);
    }
    FillControls();
}
```
*列表 13-12. 加载 XML 文档*

该代码在窗体级别声明了一个 `XElement` 类型的变量。在 `Load` 事件中，它将 `Employees.xml` 加载到该变量中。使用 `Descendants()` 方法检索根节点的后代元素（即所有 `<employee>` 元素），并将其属性添加到组合框中。`FillControls()` 方法（稍后讨论）仅获取与当前所选员工 ID 匹配的 `<employee>` 元素，并将其详细信息（名字、姓氏、家庭电话和备注）显示在相应的文本框中。

### 在各个节点之间导航

屏幕底部的 VCR 布局允许您在各个 `<employee>` 元素之间导航。“下一个”、“上一个”、“第一个”和“最后一个”按钮的 `Click` 事件处理程序（参见列表 13-13）主要调整组合框的选定索引，并调用 `FillControls()` 辅助方法来显示所选员工的详细信息。

```csharp
private void button4_Click(object sender, EventArgs e)
{
    comboBox1.SelectedIndex = 0;
    FillControls();
}
private void button5_Click(object sender, EventArgs e)
{
    if (comboBox1.SelectedIndex > 0)
    {
        comboBox1.SelectedIndex = comboBox1.SelectedIndex - 1;
    }
    FillControls();
}
private void button6_Click(object sender, EventArgs e)
{
    if (comboBox1.SelectedIndex < comboBox1.Items.Count - 1)
    {
        comboBox1.SelectedIndex = comboBox1.SelectedIndex + 1;
    }
    FillControls();
}
private void button7_Click(object sender, EventArgs e)
{
    comboBox1.SelectedIndex = comboBox1.Items.Count - 1;
    FillControls();
}
```
*列表 13-13. 在员工元素之间导航*

### 添加新内容

为了添加新员工，我们需要在相应的控件中指定员工 ID、名字、姓氏和备注，然后单击“添加”按钮。在“添加”按钮的 `Click` 事件内部，我们需要创建新的 `XElement` 实例，这些实例代表 `<employee>`、`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 元素。列表 13-14 展示了如何完成此操作。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XElement employee = new XElement("employee",
        new XElement("firstname", textBox1.Text),
        new XElement("lastname", textBox2.Text),
        new XElement("homephone", textBox3.Text),
        new XElement("notes",
            new XCData(textBox4.Text)));
    employee.SetAttributeValue("employeeid", comboBox1.Text);
    doc.Add(employee);
    comboBox1.Items.Add(comboBox1.Text);
    FillControls();
}
```
*列表 13-14. 添加新的员工元素*

请仔细注意列表 13-14 中的标记。该代码使用函数式构造创建了 `XElement` 类的新实例。使用函数式构造编写的代码可以直观地指示 XML 树的嵌套结构。查看我们的代码后，您可以轻松识别出 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 是 `<employee>` 元素的子元素。`XElement` 类的构造函数接受一个内容元素的参数数组。该代码提供了四个新的 `XElement` 类实例作为主 `XElement` 实例的第二个参数。由于表示备注的元素可以包含 CDATA，因此其值作为 `XCData` 类的实例传递。

新创建的 `<employee>` 元素的 `employeeid` 属性通过 `SetAttributeValue()` 方法进行赋值。`SetAttributeValue()` 方法接受属性名称及其值作为参数。如果该属性已存在，该方法会更改该属性的值；否则，它会添加该属性。

然后，使用 `XElement` 类的 `Add()` 方法将 `<employee>` 元素添加到根元素。`Add()` 方法将提供的内容添加为当前元素的子元素。

### 修改现有内容



