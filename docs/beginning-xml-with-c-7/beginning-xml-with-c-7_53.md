# 使用 XML 注释记录类

要描述你的类及其成员，可以使用两个标签：`<summary>` 和 `<remarks>`。`<summary>` 标签用于描述类型或其成员。`<remarks>` 标签用于指定关于类型或成员的额外信息，这些信息超出了 `<summary>` 中指定的内容。清单 12-32 展示了在添加 `<summary>` 和 `<remarks>` 标签后的 `Calculator` 类。

```
/// <summary>
/// This is a class that represents
/// a simple mathematical calculator.
/// </summary>
/// <remarks>
/// This class is developed on .NET Framework 4.7
/// </remarks>
public class Calculator
{
...
Listing 12-32.
Adding <summary> and <remarks>
```

## 添加段落

`<summary>` 或 `<remarks>` 可能由多个文本段落组成。每个段落由 `<para>` 标签表示。请注意，`<para>` 标签始终是 `<summary>` 或 `<remarks>` 的子元素。清单 12-33 展示了 `<para>` 标签的使用。

```
/// <summary>
/// This is a class that represents
/// a simple mathematical calculator.
/// <para>
/// You can use it to add, subtract,
/// divide and multiply integers and
/// fractional numbers.
/// </para>
/// </summary>
/// <remarks>
/// <para>
/// This class is developed on .NET Framework 4.7
/// </para>
/// </remarks>
Listing 12-33.
Using a <para> Tag
```

## 记录方法参数和返回值

方法通常接受一个或多个参数。它们也可能向调用者返回某个值。参数由 `<param>` 标签表示，而返回值由 `<return>` 标签表示。`<param>` 标签有一个属性——`name`——用于指示参数的名称。清单 12-34 展示了这两个标签在 `Add()` 方法上的使用。

```
/// <summary>
/// This method adds two integers.
/// </summary>
/// <param name="a">The first number</param>
/// <param name="b">The second number</param>
/// <returns>An integer representing addition of a and b</returns>
public int Add(int a, int b)
{
return (a + b);
}
Listing 12-34.
Documenting Parameters and Return Values
```

## 指定作用域和权限

你的类可能包含私有、受保护或公共成员。这些成员的作用域可以通过使用 `<permission>` 标签来指示。`<permission>` 标签有一个名为 `cref` 的属性，用于指定给定上下文中成员的名称。清单 12-35 展示了使用 `<permission>` 标签的示例。

```
/// <summary>
/// This method adds two integers.
/// </summary>
/// <param name="a">The first number</param>
/// <param name="b">The second number</param>
/// <returns>An integer representing addition of a and b</returns>
/// <permission cref="Add">Public method</permission>
public int Add(int a, int b)
{
return (a + b);
}
Listing 12-35.
Using the <permission> Tag
```

## 指定指向其他成员的链接

你可能需要交叉引用你类的成员。MSDN 库本身就是一个很好的例子。在许多地方，一个类的文档会指向另一个相关的类。此外，在文档页面的底部，会出现一个名为“另请参阅”的部分。你可以通过使用 `<see>` 和 `<seealso>` 标签为你的文档实现同样的效果。`<see>` 标签必须用在 `<summary>` 或 `<remarks>` 标签内部。`<seealso>` 标签有一个名为 `cref` 的属性，用于指向另一个成员，并且可以在 `<summary>` 标签外部使用。清单 12-36 以示例形式说明了 `<seealso>` 标签的使用。

```
/// <summary>
/// This method adds two integers.
/// </summary>
/// <param name="a">The first number</param>
/// <param name="b">The second number</param>
/// <returns>An integer representing addition of a and b</returns>
/// <permission cref="Add">Public method</permission>
/// <seealso cref="Add"/>
public int Add(int a, int b)
{
return (a + b);
}
Listing 12-36.
Using the <seealso> Tag
```

## 添加列表

你的文档可能需要项目符号列表或编号列表。这可以通过使用三个标签来实现：`<list>`、`<item>` 和 `<listheader>`。`<item>` 和 `<listheader>` 标签必须出现在 `<list>` 标签内部。`<list>` 标签有一个名为 `type` 的属性，可以取值为 `bullet`、`number` 或 `table`。`<listheader>` 标签用于提供列表的标题。最后，`<item>` 标签封装了列表中的单个项。清单 12-37 展示了这些标签的使用。

```
/// <summary>
/// This is a class that represents
/// a simple mathematical calculator.
/// <para>
/// You can use it to add, subtract,
/// divide and multiply integers and
/// fractional numbers.
/// </para>
/// <list type="bullet">
/// <listheader>
/// <term>Supported Operations</term>
/// </listheader>
/// <item>Addition</item>
/// <item>Subtraction</item>
/// <item>Division</item>
/// <item>Multiplication</item>
/// </list>
/// </summary>
/// <remarks>
/// <para>
/// This class is developed on .NET Framework 4.7
/// </para>
/// </remarks>
public class Calculator
{
...
Listing 12-37.
Using the <list>, <item>, and <listheader> Tags
```

## 从注释生成 XML 文档

要从源代码注释生成 XML 文档，你需要打开项目属性对话框（见图 12-29）。

![A160895_2_En_12_Fig29_HTML.jpg](img/A160895_2_En_12_Fig29_HTML.jpg)

图 12-29. 生成 XML 文档

“生成”选项卡的“输出”部分允许你指定是否生成 XML 文档以及文件名。将文件名指定为 `XmlComments.xml`，然后生成 `XmlComments` 类库。编译的结果是，你将在输出文件夹中得到 `XmlComments.dll` 和 `XmlComments.xml`。图 12-30 显示了在浏览器中打开的 `XmlComments.xml`。

![A160895_2_En_12_Fig30_HTML.jpg](img/A160895_2_En_12_Fig30_HTML.jpg)

图 12-30. 在浏览器中查看的 `XmlComments.xml`

你可能已经猜到，XML 格式的文档很好，但需要转换为更易读的格式，例如 HTML 或帮助文件。在 Visual Studio 中没有内置的方法来实现这一点。一些生成用户友好文档文件的方法包括：

*   编写一个 XSLT 样式表，将 XML 文档转换为 HTML。
*   使用第三方工具，该工具读取 XML 注释或 XML 文档文件，并为你生成可读的文档。

在下一节中，你将使用后一种技术从 XML 注释生成文档。

## 使用 Sandcastle Help File Builder 生成帮助文件

Sandcastle Help File Builder (SHFB) 是一个用于从你在上一节中学到的 XML 注释生成文档的工具。该工具可在 GitHub 上的 [`https://github.com/EWSoftware/SHFB`](https://github.com/EWSoftware/SHFB) 获取。你可以将任何 .NET 程序集提供给该工具，并以以下任何格式生成文档：

*   HTML Help 1 (`.chm`)
*   MS Help Viewer (`.mshc`)
*   Open XML (`.docx`)
*   Markdown (`.md`)
*   HTML (`.htm`/`.html`)

为了使用 SHFB，你必须安装它及其依赖项。安装向导会引导你完成所有步骤。

安装 SHFB 后，打开它并通过选择“文件” ➤ “新建项目”来创建一个新的 SHFB 项目。将新创建的项目保存在某个文件夹中。然后，右键单击“项目资源管理器”下的“文档源”，并从上一个示例中选择 `XmlComments.dll` 文件。这样做表明你想从这个程序集生成文档。在此阶段，你的 SHFB 窗口将如图 12-31 所示。

![A160895_2_En_12_Fig31_HTML.jpg](img/A160895_2_En_12_Fig31_HTML.jpg)

图 12-31. 添加到 SHFB 的文档源

请注意，“文档源”也会自动列出 `XmlComments.xml`。从帮助文件格式列表中，选中“仅网站”选项。选择此选项将以 HTML 格式生成文档，你可以轻松地在任何浏览器中查看它。



接下来，从菜单中选择 `Documentation ➤ Build Project`，让工具为你生成文档。文档生成后，你可以进入 SHFB 项目文件夹下的 `Help` 文件夹，并在任意浏览器中打开 `Index.html`。图 12-32 展示了为 `XmlComments` 程序集生成的文档。

![A160895_2_En_12_Fig32_HTML.jpg](img/A160895_2_En_12_Fig32_HTML.jpg)

图 12-32. `Calculator` 类的文档

如你所见，SHFB 将你的 XML 注释转换成了格式美观、样式得体的网页。尝试使用左侧的树状结构导航到文档的各个部分。

## 总结

.NET Framework 不仅允许你使用一系列 XML 技术，而且其自身也在许多地方使用了 XML。本章向你介绍了这些领域。

你从 WPF 应用程序开始，其用户界面由 XAML 定义。你还将 XML 文档中的数据展示在了 WPF 应用程序的 `DataGrid` 中。

ASP.NET 大量使用 XML 进行服务器控件标记和配置。接着，你学习了应用程序配置文件。具体来说，你学习了如何存储和检索应用程序配置设置以及数据库连接字符串。`web.config` 文件是一个存储 ASP.NET 配置信息的 XML 文件。你学习了如何配置你的网站以使用表单身份验证和会话状态。你还学习了如何配置自定义错误页面，以处理网站中出现的意外错误。

最后，你学习了 XML 注释——一个有助于生成文档的功能。你还使用了 Sandcastle Help File Builder (SHFB) 将 XML 注释转换为 HTML 文档。

