# 附加外部 DTD 与 XML 模式

在附加外部 DTD 时，`<!DOCTYPE>` 声明后紧跟 XML 文档根元素的名称（本例中为 `employees`）。`SYSTEM` 声明后跟 DTD 文件的 URL。在前面的示例中，假设 DTD 位于名为 `employees.dtd` 的文件中。

## 内联 XML 模式

模式可以通过将其嵌入 XML 标记本身来内联指定。如清单 5-11 所示，完整的模式（从 `<xs:schema>` 到 `<xs:/schema>`）直接放置在根元素 `<employees>` 内部。模式必须放置在此处，因为 XML 文档不能有两个根元素。

```
...
清单 5-11.
内联 XML 模式
```

尽管 Visual Studio 的 XML 编辑器支持内联模式，但作为编程建议，应避免使用它们。W3C 建议允许内联模式，但此支持并非强制功能。这意味着并非所有供应商都提供对内联模式的支持。此外，由于它们包含在 XML 文档中，每次通过网络传输时会消耗更多网络带宽。

## 外部 XML 模式

外部模式位于物理文件中，通常带有 `.xsd` 扩展名。要将外部模式附加到 XML 文档，需要修改 XML 文档的根元素，如清单 5-12 所示。

```
...
清单 5-12.
外部 XML 模式
```

如您所见，`<employees>` 根元素现在具有一个 `xmlns:xsi` 属性，该属性指定了 XML 文档的 W3C 命名空间，这些文档被称为 XML 模式实例。`xsi:noNamespaceSchemaLocation` 属性指定了模式文件的 URL（本例中为 `employees.xsd`）。

在前面的示例中，我们的 XML 文档未使用命名空间。如果使用了命名空间，我们需要对模式和 XML 文档进行两项更改：
- 向模式声明添加 `targetNamespace` 属性。
- 使用 `xsi:schemaLocation` 属性代替 `xsi:noNamespaceSchemaLocation` 属性。

清单 5-13 显示了修改后的模式，清单 5-14 显示了修改后的 XML 文档。

```
...
清单 5-13.
带有目标命名空间的模式
```

如您所见，模式现在具有一个 `targetNamespace` 属性，该属性将目标命名空间指定为 `myns`。XML 文档必须使用此命名空间，如清单 5-14 所示。

```
...
清单 5-14.
带有命名空间的 XML 文档
```

请注意加粗的标记。根元素现在声明了一个名为 `myns` 的命名空间，并且不再使用 `xsi:noNamespaceSchemaLocation`，而是使用了 `xsi:schemaLocation` 属性。请仔细观察属性值的指定方式：它必须包含命名空间名称、一个空格，然后是 XSD 文件的 URL。

## 将常用模式添加到模式缓存

如果您发现自己反复使用相同的模式文件，可以考虑将模式添加到模式缓存中。一旦将模式存储到模式缓存中，就可以在 Visual Studio 的 XML 编辑器中随时访问它。可以通过 Visual Studio 的 `XML` ➤ `架构` 菜单选项查看模式缓存。请注意，仅当在 Visual Studio 编辑器中打开 XML 文件时，XML 菜单选项才可见。图 5-14 显示了默认可用的模式。

![`A160895_2_En_5_Fig14_HTML.jpg`](img/A160895_2_En_5_Fig14_HTML.jpg)

图 5-14. Visual Studio 的模式集

您可以通过分别单击 `添加` 或 `删除` 按钮来添加或删除缓存中的模式。添加特定模式后，您可以在编写 XML 文档时，通过选择 `架构集` 对话框中的 `使用此架构` 选项来使用它（见图 5-15）。

![`A160895_2_En_5_Fig15_HTML.jpg`](img/A160895_2_En_5_Fig15_HTML.jpg)

图 5-15. 使用架构集中的模式

## 使用 `XmlReader` 验证 XML 文档

`XmlReader` 类提供了一种验证 XML 文档的方法，即使用其 `Create()` 方法，该方法接受 XML 文档的 URL 和 `XmlReaderSettings` 类的实例。`XmlReaderSettings` 类配置 `XmlReader` 类，可用于表明您验证 XML 文档的意图。您还可以连接一个事件处理程序来接收有关验证错误的通知。`Create()` 方法返回的 `XmlReader` 实例可用于读取 XML 文档，方式与您在第 3 章中学到的相同。

为了说明如何使用 `XmlReader` 验证 XML 文档，您将开发一个如图 5-16 所示的应用程序。

![`A160895_2_En_5_Fig16_HTML.jpg`](img/A160895_2_En_5_Fig16_HTML.jpg)

图 5-16. 使用 `XmlReader` 类验证 XML 文档的应用程序

该应用程序包含一个用于接受 XML 文档文件名的文本框。假设此 XML 文档附加了外部 DTD 或外部 XML 模式（XSD）（如前几节所述）。单选按钮指示您是针对 DTD 还是 XSD 进行验证。单击 `验证` 按钮即可验证文档。验证过程中遇到的任何错误都会通过消息框指示。清单 5-15 显示了应用程序的完整代码。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XmlReaderSettings settings = new XmlReaderSettings();
    settings.XmlResolver = new XmlUrlResolver();
    if (radioButton1.Checked)
    {
        settings.DtdProcessing = DtdProcessing.Parse;
        settings.ValidationType = ValidationType.DTD;
    }
    else
    {
        settings.ValidationFlags = XmlSchemaValidationFlags.ProcessSchemaLocation;
        settings.ValidationType = ValidationType.Schema;
    }
    settings.ValidationEventHandler += new ValidationEventHandler(OnValidationError);
    XmlReader reader = XmlReader.Create(textBox1.Text, settings);
    while (reader.Read())
    {
        //您可以在此处放置代码
        //用于读取和处理
        //文档
    }
    reader.Close();
    MessageBox.Show("验证结束");
}
```
清单 5-15.
使用 `XmlReader` 验证 XML 文档

代码首先创建一个 `XmlReaderSettings` 对象。`XmlReaderSettings` 的 `XmlResolver` 属性被设置为一个新的 `XmlUrlResolver` 对象，以便在验证期间可以定位外部 DTD 或 XSD。

如果 XML 文档要针对 DTD 进行验证（由单选按钮指示），则将 `XmlReaderSettings` 类的 `DtdProcessing` 属性设置为 `DtdProcessing.Parse`。`DtdProcessing` 属性决定是否允许针对 DTD 进行验证。默认情况下，此属性为 `Prohibit`。

如果文档要针对 XML 模式（XSD）进行验证，则将 `ValidationFlags` 属性设置为 `ProcessSchemaLocation`（`XmlSchemaValidationFlags` 枚举），以便 `XmlResolver` 和 `XmlReaderSettings` 可以处理模式位置。

`ValidationType` 属性指示 `XmlReader` 是否应执行验证以及是使用 DTD 还是模式。`ValidationType` 属性是 `ValidationType` 类型的枚举，有五个可能的值，如表 5-3 所列。

**表 5-3. `ValidationType` 的可能值**

| 值 | 描述 |
| --- | --- |
| `None` | 不执行任何验证。这是默认值。 |
| `Auto` | 通过观察 XML 文档自动决定是针对 DTD 还是模式进行验证。 |
| `DTD` | 将针对 DTD 执行验证。 |
| `Schema` | 将针对 XML 模式（XSD）执行验证。 |
| `XDR` | 将针对 XDR 模式执行验证。 |

# XML文档验证

## 使用XmlReaderSettings验证XML文档

为了捕获验证错误，`XmlReaderSettings`类会引发`ValidationEventHandler`事件。仅当`ValidationType`属性不是`None`时，才会引发此事件。事件处理函数（在我们的示例中为`OnValidationError()`）的签名必须与此处显示的签名匹配：

```
void OnValidationError(object sender, ValidationEventArgs e)
{
MessageBox.Show(e.Message);
}
```

事件处理程序接收一个`ValidationEventArgs`对象作为事件参数，该对象允许您检查底层异常。您可以通过使用`Message`属性获取描述性错误消息，就像我们在示例中所做的那样。在这种情况下，我们只是显示一个包含验证错误消息的消息框。

然后，来自清单 5-15 的代码通过调用`XmlReader`类的`Create()`静态方法来创建其实例。XML 文档的 URL 或路径以及`XmlReaderSettings`的实例是参数。然后，一个`while`循环读取 XML 文档。如果在此读取操作期间检测到任何验证错误，则会引发`ValidationEventHandler`事件。如果需要，我们可以在`while`循环内放置读取元素和属性值的代码（有关使用`XmlReader`类读取 XML 文档的信息，请参阅第 3 章）。最后，读取器被关闭。

要测试上述代码，您需要运行应用程序，提供 XML 文档的完整路径和文件名，并从 DTD 或 XSD 单选按钮中选择。您可以使用我们在本章中一直使用的同一个`Employees.xml`文件。我们之前还为`Employees.xml`创建了一个 DTD 和一个 XML Schema。单击“验证”按钮后，`XmlReader`将尝试验证 XML 文档，并通知您任何验证错误。图 5-17 显示了在故意删除必需属性`employeeid`后生成的消息框。

![A160895_2_En_5_Fig17_HTML.jpg](img/A160895_2_En_5_Fig17_HTML.jpg)

图 5-17. 检测验证错误

## 使用 XmlDocument 验证 XML 文档

您不仅限于使用`XmlReader`方法来验证 XML 文档；您也可以使用`XmlDocument`来验证它们。这在您修改文档并希望确保新数据与底层架构或 DTD 一致时非常有用。`XmlDocument`类允许您通过两种方式验证 XML 文档：

*   您可以在文档被`XmlDocument`类加载时进行验证。

*   您可以在对文档执行任何修改（例如添加或删除节点）时显式验证文档。

在以下示例中，您将学习如何使用上述两种方法。我们将修改我们在第 2 章的“修改 XML 文档”部分中开发的同一个示例。图 5-18 显示了应用程序的用户界面。

![A160895_2_En_5_Fig18_HTML.jpg](img/A160895_2_En_5_Fig18_HTML.jpg)

图 5-18. 使用 XmlDocument 验证 XML 文档的应用程序

由于我们已经在第 2 章中剖析了完整的代码，因此我在此不再讨论。我只讨论验证 XML 文档所必需的修改。

在本节前面提到过，`XmlDocument`允许在加载 XML 文档时对其进行验证。这是通过将验证读取器传递给`XmlDocument`类的`Load()`方法来实现的。清单 5-16 显示了`Form_Load`事件处理程序的修改版本。

```
private void Form1_Load(object sender, EventArgs e)
{
XmlReaderSettings settings = new XmlReaderSettings();
settings.XmlResolver = new XmlUrlResolver();
settings.ValidationFlags = XmlSchemaValidationFlags.ProcessSchemaLocation;
settings.ValidationType = ValidationType.Schema;
settings.ValidationEventHandler += new
ValidationEventHandler(OnValidationError);
XmlReader reader =
XmlReader.Create($"{Application.StartupPath}\\employees.xml", settings);
doc.Load(reader);
reader.Close();
foreach (XmlNode node in doc.DocumentElement.ChildNodes)
{
comboBox1.Items.Add(node.Attributes["employeeid"].Value);
}
FillControls();
}
清单 5-16. 在加载时验证 XML 文档
```

请注意以粗体标记的代码。这段代码您应该很熟悉，因为我们在本章的前面部分已经讨论过。它本质上创建了一个`XmlReaderSettings`对象，并将其配置为根据`Employees.xsd`验证`Employees.xml`。`ValidationEventHandler`事件由`OnValidationError()`方法处理。然后，将`XmlReaderSettings`对象传递给`XmlReader`类的`Create()`方法，以获取一个`XmlReader`对象。

`XmlDocument`的`Load()`方法接受新创建的`XmlReader`对象作为参数，内部遍历`XmlReader`，然后进行验证。如果存在任何验证错误，则会调用`OnValidationError()`方法。

现在到了棘手的部分。`XmlDocument`类允许您修改文档。因此，文档在加载时可能是有效的，但在修改后可能变得无效。例如，根据我们的架构，电话号码不能超过 20 个字符。但是，表单的用户可以忽略此限制，并且加载的文档现在可能包含无效数据。这使得有必要重新验证对文档所做的更改。幸运的是，`XmlDocument`类提供了一个名为`Validate()`的方法来完成这项工作。清单 5-17 显示了在更新操作期间使用`Validate()`的情况。

```
private void button2_Click(object sender, EventArgs e)
{
XmlNode node =
doc.SelectSingleNode($"//employee[@employeeid='                          {comboBox1.SelectedItem}']");
if (node != null)
{
node.ChildNodes[0].InnerText = textBox1.Text;
node.ChildNodes[1].InnerText = textBox2.Text;
node.ChildNodes[2].InnerText = textBox3.Text;
XmlCDataSection notes = doc.CreateCDataSection(textBox4.Text);
node.ChildNodes[3].ReplaceChild(notes, node.ChildNodes[3].ChildNodes[0]);
}
doc.Validate(OnValidationError,node);
if (!isError)
{
doc.Save($"{Application.StartupPath}\\employees.xml");
}
}
清单 5-17. 显式验证节点
```

请注意以粗体标记的代码。`XmlDocument`的`Validate()`方法可以根据先前指定的架构或 DTD 验证整个文档或仅验证一个节点。`Validate()`方法接受两个参数：一个与`ValidationEventHandler`委托签名匹配的函数名称，以及要验证的`XmlNode`。`Validate()`还有一个重载，它只接受一个与`ValidationEventHandler`委托签名匹配的函数，并验证整个文档。`OnValidationError`函数如清单 5-18 所示。

```
void OnValidationError(object sender, ValidationEventArgs e)
{
MessageBox.Show(e.Message);
isError = true;
}
清单 5-18. OnValidationError 函数
```

该函数只是在消息框中显示错误消息，并将类级别的布尔变量`isError`设置为`true`。检查此变量以决定是否保存文档。要测试应用程序，请将任何员工的电话号码修改为超过 20 个字符，然后单击“更新”按钮。您应该会看到一个类似于图 5-19 所示的消息框。

![A160895_2_En_5_Fig19_HTML.jpg](img/A160895_2_En_5_Fig19_HTML.jpg)

图 5-19. 保存更改时的验证错误