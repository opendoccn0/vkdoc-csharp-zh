# 使用 XPathNavigator 修改 XML 文档

要了解如何借助 `XPathNavigator` 修改 XML 文档，您需要开发一个如图 4-12 所示的应用程序。

![A160895_2_En_4_Fig12_HTML.jpg](img/A160895_2_En_4_Fig12_HTML.jpg)

**图 4-12.** 使用 `XPathNavigator` 修改 XML 文档

该应用程序包含用于提供员工 ID、名字、姓氏、家庭电话和备注值的文本框。有四个按钮，分别用于添加新员工、修改现有员工、删除现有员工以及保存更改后的文档。当您输入员工 ID 并单击“显示”按钮时，该员工的详细信息将显示在其余文本框中。您可以根据需要更改详细信息，并单击“添加”、“更新”或“删除”按钮来分别添加、更新或删除员工。要保存修改后的文档，您需要单击“保存”按钮。

在应用程序的源代码中，您会发现声明了两个窗体变量，如清单 4-11 所示。

```csharp
XmlDocument doc = new XmlDocument();
XPathNavigator navigator = null;
```

**清单 4-11.** 声明 `XmlDocument` 和 `XPathNavigator`

`Employees.xml` 文件被加载到该 `XmlDocument` 中，并从中获取一个 `XPathNavigator`。此代码位于窗体的 `Load` 事件中，如清单 4-12 所示。

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    doc.Load($"{Application.StartupPath}\\employees.xml");
    navigator = doc.CreateNavigator();
}
```

**清单 4-12.** 创建 `XPathNavigator`

当用户输入员工 ID 并单击“显示”按钮时，需要将该员工的详细信息显示在其余文本框中。“显示”按钮的 `Click` 事件处理程序执行此操作，如清单 4-13 所示。

```csharp
private void button1_Click(object sender, EventArgs e)
{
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
                navigator.MoveToFirstChild();
                do
                {
                    switch (navigator.Name)
                    {
                        case "firstname":
                            textBox2.Text = navigator.Value;
                            break;
                        case "lastname":
                            textBox3.Text = navigator.Value;
                            break;
                        case "homephone":
                            textBox4.Text = navigator.Value;
                            break;
                        case "notes":
                            textBox5.Text = navigator.Value;
                            break;
                    }
                }
                while (navigator.MoveToNext());
                navigator.MoveToParent();
            }
        }
        while (navigator.MoveToNext());
    }
}
```

**清单 4-13.** 检索员工详细信息

这段代码您应该很熟悉，因为我们在之前的示例中使用了类似的方法。代码遍历所有 `<employee>` 节点，找到与提供的员工 ID 匹配的节点。通过使用 `XPathNavigator` 的 `Value` 属性，将各个子节点（如 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`）的值显示在相应的文本框中。

## 添加节点

要向文档添加新节点，`XPathNavigator` 类提供了一个名为 `AppendChild()` 的方法。`AppendChild()` 方法返回一个 `XmlWriter` 实例，通过使用此 `XmlWriter`，您可以向文档写入额外的节点。新写入的节点将作为当前节点的子节点添加。清单 4-14 展示了如何实现这一点。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    navigator.MoveToRoot();
    navigator.MoveToFirstChild();
    while (navigator.MoveToNext())
    {
        XmlWriter writer = navigator.AppendChild();
        writer.WriteStartElement("employee");
        writer.WriteAttributeString("employeeid", textBox1.Text);
        writer.WriteElementString("firstname", textBox2.Text);
        writer.WriteElementString("lastname", textBox3.Text);
        writer.WriteElementString("homephone", textBox4.Text);
        writer.WriteElementString("notes", textBox5.Text);
        writer.WriteEndElement();
        writer.Close();
    }
}
```

**清单 4-14.** 追加新节点

代码首先导航到 `<employees>` 节点。这是我们想要添加新的 `<employee>` 子节点的地方。然后它调用 `XPathNavigator` 的 `AppendChild()` 方法。返回的 `XmlWriter` 用于添加一个新的 `<employee>` 节点，该节点带有一个 `employeeid` 属性。

`<employee>` 节点的子节点（`<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>`）也被添加。诸如 `WriteStartElement()` 和 `WriteEndElement()` 之类的方法，您应该已经从第 3 章中熟悉了。

> **注意**
>
> `AppendChild()` 方法还有其他几个重载。例如，一个重载接受新节点的完整 XML 标记片段，并将其追加到当前节点。然而，我们使用的那个更加灵活。

## 修改节点

要修改任何节点的内容，`XPathNavigator` 类提供了一个名为 `SetValue()` 的方法，该方法接受新值并将其分配给当前节点。清单 4-15 展示了如何使用此方法。

```csharp
private void button3_Click(object sender, EventArgs e)
{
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
                navigator.MoveToFirstChild();
                do
                {
                    switch (navigator.Name)
                    {
                        case "firstname":
                            navigator.SetValue(textBox2.Text);
                            break;
                        case "lastname":
                            navigator.SetValue(textBox3.Text);
                            break;
                        case "homephone":
                            navigator.SetValue(textBox4.Text);
                            break;
                        case "notes":
                            navigator.SetValue(textBox5.Text);
                            break;
                    }
                }
                while (navigator.MoveToNext());
                navigator.MoveToParent();
            }
        }
        while (navigator.MoveToNext());
    }
}
```

**清单 4-15.** 修改内容

和之前一样，代码找到要更新的 `<employee>` 节点。`switch` 语句检查 `XPathNavigator` 的 `Name` 属性，以匹配所需的节点名称（`firstname`、`lastname`、`homephone` 和 `notes`）。在每个 `case` 内部，通过从相应的文本框传递新值，在导航器上调用 `SetValue()` 方法。

## 删除节点

删除节点相当简单。`XPathNavigator` 的 `DeleteSelf()` 方法会删除当前节点。成功删除节点后，光标会移动到被删除节点的父节点。清单 4-16 展示了 `DeleteSelf()` 的用法。

```csharp
private void button4_Click(object sender, EventArgs e)
{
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
                navigator.DeleteSelf();
            }
        }
        while (navigator.MoveToNext());
    }
}
```

**清单 4-16.** 删除节点

与前面的情况一样，代码查找特定的 `<employee>` 节点。找到该节点后，它在导航器上调用 `DeleteSelf()` 方法。

## 保存更改

请务必记住，通过 `XPathNavigator` 进行任何修改时，更改不会自动保存到磁盘。更改仅影响加载到内存中的 DOM 树，因此您需要通过调用 `XmlDocument` 类的 `Save()` 方法来保存底层文档。这在清单 4-17 中进行了说明。

```csharp
private void button5_Click(object sender, EventArgs e)
{
    doc.Save($"{Application.StartupPath}\\employees.xml");
}
```

**清单 4-17.** 保存文档

## 总结



