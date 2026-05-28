# 使用 XPathNavigator 导航 XML 文档

在上一节中，你学习了如何从 `XmlDocument` 和 `XPathDocument` 创建 `XPathNavigator`。在本节中，你将了解如何使用 `XPathNavigator` 访问各种元素和属性。

要完成本节内容，你需要创建一个如图 4-2 所示的 Windows 窗体应用程序。

![A160895_2_En_4_Fig2_HTML.jpg](img/A160895_2_En_4_Fig2_HTML.jpg)

图 4-2. 使用 XPathNavigator 进行导航

该应用程序包含一个 `TreeView` 和一个按钮。单击“加载树”按钮后，`TreeView` 将填充来自 `Employees.xml` 文件的员工信息。“加载树”按钮的 `Click` 事件处理程序包含如代码清单 4-2 所示的代码。

```csharp
private void button1_Click(object sender, EventArgs e)
{
XPathDocument doc =
new XPathDocument($"{Application.StartupPath}\\employees.xml");
XPathNavigator navigator = doc.CreateNavigator();
navigator.MoveToRoot();
navigator.MoveToFirstChild();
TreeNode root = treeView1.Nodes.Add("Employees");
while (navigator.MoveToNext())
{
if (navigator.HasChildren)
{
navigator.MoveToFirstChild();
do
{
string id = navigator.GetAttribute("employeeid", "");
TreeNode empnode = new TreeNode($"Employee ID :{id}");
root.Nodes.Add(empnode);
navigator.MoveToFirstChild();
do
{
string name = navigator.Name;
TreeNode node = new TreeNode($"{name} : {navigator.Value}");
empnode.Nodes.Add(node);
} while (navigator.MoveToNext());
navigator.MoveToParent();
} while (navigator.MoveToNext());
}
}
}
```

代码清单 4-2. 使用 XPathNavigator 进行导航

代码首先通过将 XML 文件的路径传递给其构造函数来创建 `XPathDocument` 类的实例。然后，它通过调用 `XPathDocument` 类的 `CreateNavigator()` 方法来创建 `XPathNavigator`。我们需要从根节点开始遍历文档，因此我们调用了 `XPathNavigator` 的 `MoveToRoot()` 方法。此方法将 `XPathNavigator` 的光标移动到文档的根节点。请注意，这里的文档根节点是包含整个节点树的节点。因为我们希望从 `<employees>` 节点开始迭代，所以我们调用了 `MoveToFirstChild()` 方法。调用此方法会将导航器光标定位在 `<employees>` 节点上。然后添加一个 `TreeView` 的根节点。

接下来是三个循环。最外层的循环遍历根节点的所有子节点。在我们的例子中，这个循环只会执行一次，因为只有一个 `<employees>` 节点。第二个循环遍历所有 `<employee>` 节点，而最内层的循环遍历 `<employee>` 节点的子节点，即 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 节点。

最外层的循环使用 `XPathNavigator` 类的 `MoveToNext()` 方法将光标前进到下一个节点。然后，它使用 `HasChildren` 属性判断是否存在任何 `<employee>` 节点。如果当前节点有子节点，`HasChildren` 属性返回 `true`；否则返回 `false`。如果存在 `<employee>` 节点，则通过调用 `MoveToFirstChild()` 方法将光标移动到第一个 `<employee>` 节点，该方法将导航器光标移动到第一个子节点。

现在代码开始遍历所有 `<employee>` 节点。每次迭代中，都使用 `GetAttribute()` 方法检索 `employee` 属性的值。此方法接受两个参数：要检索的属性名称和属性命名空间。由于我们的文档不包含任何命名空间，因此将空字符串作为第二个参数传递。为该员工 ID 添加一个 `TreeView` 节点。然后，使用我们之前讨论过的 `MoveToFirstChild()` 方法将光标移动到 `<employee>` 节点的第一个子节点。此调用之后，光标将位于 `<firstname>` 节点上。

现在最内层的循环开始。每次迭代中，都使用 `Name` 属性检索节点名称，并使用 `Value` 属性检索节点值。对所有子节点（即 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`）执行相同的过程。

最内层循环结束后，导航器光标移回父级 `<employee>` 节点。这是借助 `MoveToParent()` 方法完成的，该方法将光标指针移动到当前节点的父节点。对剩余的 `<employee>` 节点重复相同的过程。

## 选择节点

本章首先简要概述了 XPath 及其词汇，包括轴、节点测试、谓词和函数等术语。你可能想知道它们在哪里发挥作用。现在是时候看看这些特性是如何实际应用的了。

为了测试各种 XPath 表达式，我们将创建一个如图 4-3 所示的简单应用程序。

![A160895_2_En_4_Fig3_HTML.jpg](img/A160895_2_En_4_Fig3_HTML.jpg)

图 4-3. 执行 XPath 表达式

该应用程序顶部有一个文本框，用于输入 XPath 表达式。单击“执行”按钮后，给定的表达式将被执行，其结果将显示在底部的另一个文本框中。底部的标签显示表达式返回的总行数。代码清单 4-3 显示了“执行”按钮的 `Click` 事件处理程序。

```csharp
private void button1_Click(object sender, EventArgs e)
{
XPathDocument doc =
new XPathDocument($"{Application.StartupPath}\\employees.xml");
XPathNavigator navigator = doc.CreateNavigator();
XPathNodeIterator iterator = navigator.Select(textBox1.Text);
try
{
label3.Text = $"The expressions returned {iterator.Count} nodes";
if (iterator.Count > 0)
{
while (iterator.MoveNext())
{
textBox2.Text = iterator.Current.OuterXml;
}
}
else
{
textBox2.Text = "No results";
}
}
catch (Exception ex)
{
MessageBox.Show(ex.Message);
}
}
```

代码清单 4-3. 使用 `Select()` 方法

代码通过传递 `Employees.xml` 文件的路径来创建 `XPathDocument` 的实例。然后，使用 `XPathDocument` 的 `CreateNavigator()` 方法获取 `XPathNavigator`。代码接着调用 `XPathNavigator` 的 `Select()` 方法，该方法接受一个 XPath 表达式并返回 `XPathNodeIterator` 的实例。

`XPathNodeIterator` 类允许你遍历返回的节点，并拥有许多属性和方法来帮助你。首先，`Count` 属性告诉你 `Select()` 方法选择了多少个节点。在确认有结果后，你可以使用 `MoveNext()` 方法遍历选定的节点。在每个节点上，你使用 `Current` 属性获取定位在当前节点的 `XPathNavigator` 的引用。然后，你可以调用 `XPathNavigator` 的任何方法和属性。

在我们的示例中，我们简单地在文本框中显示底层 `XPathNavigator` 的 `OuterXml` 属性。虽然我们的示例中没有使用，但 `XPathNodeIterator` 的 `CurrentPosition` 属性返回当前正在访问的节点的索引。

现在，让我们使用我们的应用程序尝试一些 XPath 表达式。与我们的 XML 文档（`Employees.xml`）相关的一些 XPath 表达式在表 4-6 中给出。

### 表 4-6. XPath 表达式示例

| 目的 | 表达式 |
| --- | --- |
| 选择员工 ID 为 1 的员工 | `employees/employee[@employeeid=1]` |
| 选择名字为 Andrew 的员工 | `employees/employee[firstname/text()='Andrew']` |
| 选择文档中的最后一个员工 | `employees/employee[last()]` |
| 选择索引为 2 的员工 | `employees/employee[position()=2]` |