# 排版后的文本

支持跨域请求服务的第二种文件格式是名为 `clientaccesspolicy.xml` 的文件。这是一个仅适用于 Silverlight 的文件，但它比更广泛支持的 `crossdomain.xml` 文件提供了更多功能，因为它允许你将跨域访问限制在服务网站的特定路径上。清单 7-4 展示了一个 `clientaccesspolicy.xml` 文件的示例。

**清单 7-4.** *一个 `clientaccesspolicy.xml` 文件示例*

```
<?xml version="1.0" encoding="utf-8"?>
<access-policy>
  <cross-domain-access>
    <policy>
      <allow-from http-request-headers="*">
        <domain uri="http://*">
      </allow-from>
      <grant-to>
        <resource path="/public" include-subpaths="true">
      </grant-to>
    </policy>
  </cross-domain-access>
</access-policy>
```

### 网页互操作性

约翰·多恩曾写下名言：“没有人是一座孤岛，可以自全。” Silverlight 应用程序亦是如此；它是一个网页中的优秀成员，该网页除了 Silverlight 内容外，还可能包含 HTML 和 JavaScript。事实上，如果在应用程序架构中需要考虑带宽问题，你肯定会考虑使用由 Silverlight 内容增强的 HTML 内容，而不是将所有内容都放在 Silverlight 中呈现。这种解决方案能充分发挥两种媒介的优势。

你可以在 HTML 页面和 Silverlight 内容之间进行双向互操作：从 Silverlight 托管代码到 HTML DOM，以及从 JavaScript 到托管代码中的方法。这两种互操作选项为设计 Web 应用程序提供了某些架构场景：

- **在托管代码中使用 C# 操作 HTML DOM** – 例如，你可以将数据服务调用的结果渲染到 HTML 中。
- **从 JavaScript 调用 C# 方法** – 例如，你可以调用一个在托管代码中执行业务逻辑的方法，或者针对 Silverlight 控件执行某些呈现逻辑的方法。

与解释型 JavaScript 相比，在 C# 编译后的托管代码中运行逻辑会带来性能提升。此外，使用 C# 这样的面向对象语言相比过程式语言，在可维护性方面也有优势。然而，JavaScript 作为一种函数式语言，其可扩展性和灵活性使其广受欢迎，对于简单逻辑而言，它是一种高效的编程语言。你可能也会因为技能集的原因而偏向其中一种语言。无论你的情况如何，Silverlight 提供的互操作性使你能够选择最适合自身情况的方案。

#### 从托管代码访问 HTML DOM

Silverlight 通过 `System.Windows.Browser` 命名空间提供从托管代码访问 HTML 的功能。`HtmlDocument` 对象公开了承载 Silverlight 内容的网页的 HTML DOM。可以通过访问 `HtmlPage.Document` 静态属性来获取对 `HtmlDocument` 对象的引用。`HtmlDocument` 对象提供了 `GetElementByID` 方法，用于获取 HTML DOM 中元素（类型为 `HtmlElement`）的引用。

`HtmlElement` 对象包含两个方法：`GetProperty` 和 `SetProperty`，用于获取和设置 HTML DOM 中的元素属性。此外，`GetStyleAttribute` 和 `SetStyleAttribute` 方法用于获取和设置 CSS 样式属性。还可以通过调用 `HtmlElement` 对象的 `AttachEvent` 方法在托管代码中处理 HTML DOM 事件，你需要实例化一个新的 `EventHandler<HtmlEventArgs>` 委托来处理该事件。清单 7-5 展示了一个访问 HTML DOM 的 Silverlight 控件代码隐藏文件。

**清单 7-5.** *从 Silverlight 代码隐藏文件访问 HTML DOM*

```
using System;
using System.Windows;
using System.Windows.Browser;
namespace SilverlightHtmlSample
{
    public partial class Page : UserControl
    {
        private HtmlDocument document;
        public Page()
        {
            InitializeComponent();
            document = HtmlPage.Document;
            document.GetElementByID("InputText").SetProperty("value", "hello");
            document.GetElementByID("InputText").SetAttribute("style",
                "background-color: yellow;");
            // 为按钮点击附加处理程序
            HtmlElement searchButton = document.GetElementByID("SearchButton");
            searchButton.AttachEvent("onclick",
                new EventHandler<HtmlEventArgs>(OnSearchButtonClick));
        }
        void OnSearchButtonClick(object sender, HtmlEventArgs e)
        {
            HtmlElement inputText = document.GetElementByID("InputText");
            inputText.SetProperty("value", inputText.GetProperty("value")
                .ToString().ToUpper());
        }
    }
}
```

Silverlight 还允许你通过调用 `HtmlPage.Window.Invoke` 方法从托管代码调用 JavaScript 方法，该方法将 JavaScript 方法名称作为字符串传入，后跟方法的参数列表。例如：

```
HtmlPage.Window.Invoke("myJavaScriptFunction", variableOne, variableTwo);
```

这段代码将调用一个名为 `myJavaScriptFunction` 的 JavaScript 函数，并将两个对象作为参数传入，参数名为 `variableOne` 和 `variableTwo`。

#### 从 JavaScript 访问 Silverlight 托管代码

你可以将 Silverlight 控件的方法公开给网页，以便从 JavaScript 调用托管代码。

实现此目的的方法主要基于属性驱动；首先，将 `[ScriptableType]` 属性添加到 Silverlight 控件的类中，以将该控件标记为可由 JavaScript 访问。

接下来，你需要公开一个名称，以便通过 HTML DOM 标识 Silverlight 内容。为此，你需要调用 `HtmlPage.RegisterScriptableObject` 方法，传入一个字符串来标识 Silverlight 控件以及对该控件的引用。例如，代码可能为 `HtmlPage.RegisterScriptableObject("MyControl", this);`。

任何你希望从 Silverlight 控件公开的方法都需要附加 `[ScriptableMember]` 属性。完成此操作后，你就可以从 JavaScript 调用这些方法了。

要从 JavaScript 调用 Silverlight 方法，必须使用 `getElementByID` 方法获取对 object 元素的引用。例如，如果你想从名为 `silverlightControl` 的 object 元素执行一个名为 `MyMethod` 的托管代码方法，并且你将可编写脚本的 Silverlight 控件注册为名称 `MyControl`，则需要在 JavaScript 中调用 `silverlightControl.content.MyControl.MyMethod();`。

### 调试 Silverlight 代码

Visual Studio 提供对调试 Silverlight 应用程序的支持，其体验与调试其他任何 .NET 代码类似。为了调试 Silverlight 应用程序，你需要确保已安装 Silverlight 插件的开发版本，该版本作为 Silverlight Tools for Visual Studio 的一部分安装。请确保不要在此安装之上安装 Silverlight 插件的发布版本，否则你将失去 Visual Studio 中的调试支持。

Silverlight 调试的工作方式与调试其他任何 .NET 应用程序完全相同。代码是从编译后的代码文件（XAP 文件）中进行调试的，该文件位于承载 Silverlight 应用程序的网站的 `ClientBin` 文件夹中（当 Silverlight 项目生成时，Silverlight 项目会自动将 XAP 文件放入该文件夹）。

### 练习 7-1：在 Silverlight 中构建 ADO.NET 数据服务客户端


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


