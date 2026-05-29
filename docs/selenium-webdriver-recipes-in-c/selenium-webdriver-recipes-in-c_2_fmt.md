# 2. 定位 Web 元素

你可能已经想到，要驱动页面上的一个元素，首先需要找到它。Selenium 使用定位器来查找和匹配网页上的元素。Selenium 中有八种定位器，如表 2-1 所示。

表 2-1

Selenium 定位器

| 定位器类型 | 示例 |
| --- | --- |
| ID | `FindElement(By.Id("user"))` |
| 名称 | `FindElement(By.Name("username"))` |
| 链接文本 | `FindElement(By.LinkText("Login"))` |
| 部分链接文本 | `FindElement(By.PartialLinkText("Next"))` |
| Xpath | `FindElement(By.Xpath("//div[@id='login']/input"))` |
| 标签名 | `FindElement(By.TagName("body"))` |
| 类名 | `FindElement(By.ClassName("table"))` |
| CSS | `FindElement(By.CssSelector, "#login > input[type="text"]"))` |

Selenium WebDriver 4（于 2021 年 10 月发布）增加了一种名为**相对**定位器的新类型，但我们目前认为它用处不大。本章中我们包含了一个使用相对定位器的简单示例，更多内容请参见第 25 章。

你可以使用任何一种定位器来缩小你要查找的元素的范围。

## 启动浏览器

测试网站从浏览器开始。

```
static WebDriver driver = new ChromeDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo")
// 或
driver.Url = "https://agileway.com.au/demo";
```

分别使用 `ChromeDriver`、`SafariDriver`、`EdgeDriver` 和 `FirefoxDriver` 在 Chrome、Safari、Edge 和 Firefox 中进行测试。

注意：测试站点

我们为这些示例准备了测试页面。你可以从本书的网站下载它们（压缩包形式）。解压到本地目录后，像这样引用测试页面：

`siteUrl = "file:///Users/courtney/work/books/SeleniumRecipes-C%23/site";driver.Navigate().GoToUrl(siteUrl + "/button.html");`

对于初学者，我们建议在测试类结束时关闭浏览器窗口。

```
driver.Quit();
```

还有 `driver.Close()` 方法，它会关闭当前聚焦的浏览器窗口。而 `driver.Quit()` 会关闭所有浏览器窗口并结束 WebDriver 会话。

### 在浏览器中检查网页元素

注意

每个网页都由其 HTML 页面源代码定义。

查找网页元素 HTML 片段的一个简单方法是在 Chrome 浏览器中右键点击该网页元素，然后选择**检查**，如图 2-1 所示。

![](img/395095_3_En_2_Fig1_HTML.jpg)

两张截图。左侧截图显示了一个上下文菜单，底部高亮显示了“检查”选项。右侧截图展示了一段代码片段，指示了 div 样式元素下的注释。

图 2-1

Chrome 浏览器中的检查模式

然后根据 HTML 片段选择合适的 Selenium 定位器。这并不难，你甚至不需要精通 HTML。经过一些尝试和错误（就像本书中的示例一样），你很快就能掌握。例如，对于图 2-1 中的文本框，可以使用 `name="comment"` 来定位它。

### 通过 ID 查找元素

如果存在的话，使用 ID 是定位 HTML 元素最简单、最安全的方式。对于符合 W3C HTML 标准的网页^(¹²)，ID 应该是唯一的，并且在 Web 控件中标识。与文本相比，使用 ID 的测试脚本更不容易受到应用程序更改的影响（例如，开发人员可能决定更改标签，但不太可能更改 ID）。

```
driver.FindElement(By.Id("submit_btn")).Click();   // 按钮
driver.FindElement(By.Id("cancel_link")).Click();   // 链接
driver.FindElement(By.Id("username")).SendKeys("agileway");  // 文本字段
driver.FindElement(By.Id("alert_div")).getText();  // HTML Div 元素
```

### 通过名称查找元素

`name` 属性用于表单控件，例如文本字段和单选按钮。提交表单时，`name` 属性的值会传递给服务器。就更改可能性最小而言，`name` 属性可能与 ID 一样好。

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/locators.html");
driver.FindElement(By.Name("comment")).SendKeys("Selenium Cool");
```

### 通过链接文本查找元素

仅对于超链接，使用链接的文本可能是点击链接最直接的方式，因为它是你在页面上看到的内容。

```
driver.FindElement(By.LinkText("Cancel")).Click();
```

### 通过部分链接文本查找元素

Selenium 允许你使用部分文本来识别超链接控件。当文本是动态生成时，这非常有用。换句话说，一个网页上的文本在你下次访问时可能会不同。你可以使用这些动态生成的链接文本所共有的文本来识别它们。

```
// 将点击 "Cancel" 链接
driver.FindElement(By.PartialLinkText("ance")).Click();
```

### 通过 XPath 查找元素

XPath，即 XML 路径语言，是一种用于从 XML 文档中选择节点的查询语言。当浏览器渲染网页时，它会将其解析为 DOM 树或类似结构。XPath 可用于引用 DOM 树中的某个节点。如果这对你来说听起来有点过于技术性，别担心；只需记住 XPath 是在 HTML 中查找特定 Web 控件最强大的方法。

```
// 点击 'div2' 容器下的复选框
driver.FindElement(By.XPath("//*[@id='div2']/input[@type='checkbox']")).Click();
```

一些测试人员会被 XPath 的复杂性吓到。然而，在实践中，测试人员只需要掌握有限范围的 XPath。

避免使用从浏览器开发者工具复制的 XPath

浏览器的开发者工具（右键点击选择“检查元素”以显示它）对于识别网页中的 Web 元素非常有用。你可以像图 2-2（在 Chrome 中）所示那样获取 Web 元素的 XPath。

![](img/395095_3_En_2_Fig2_HTML.jpg)

一张截图显示了一行代码，指示了开始和结束标签之间的一个 URL。它显示了一个上下文菜单，高亮显示了其中的“复制”选项，该选项又弹出了另一个上下文菜单，并高亮显示了底部的“复制 XPath”选项。

图 2-2

复制元素的 XPath

示例中第二个 **Click here** 链接的复制 XPath 如下：

```
//*[@id="container"]/div[3]/div[2]/a
```

它是有效的。但是，我们不推荐这种方法，因为测试脚本很脆弱。如果开发人员稍后在 `<div id="container">` 下添加另一个 `div`，复制的 XPath 将不再正确指向该元素，而 `//div[contains(text(), "Second")]/a[text()="Click here"]` 仍然有效。

总之，当 `Id`、`Name` 或 `LinkText` 不适用时，XPath 是一种非常强大的定位 Web 元素的方法。尽量使用不易受 Web 元素周围结构变化影响的 XPath 表达式。

### 通过标签名称查找元素

HTML 中的标签名称数量有限。换句话说，一个网页上的许多元素共享相同的标签名称。通常你不会单独使用 `tag_name` 定位器来定位元素。你经常会在链式定位器（参见下文）中将其与其他定位器一起使用。但有一个例外：

```
driver.FindElement(By.TagName("body")).Text;
```

上面的测试语句返回网页的文本视图。这非常有用，因为 Selenium WebDriver 没有内置的方法来返回网页的文本。

### 通过类名查找元素

HTML 元素的 `class` 属性用于样式设置。它也可以用于识别元素。通常，一个 HTML 元素的 `class` 属性有多个值，如下所示：

```
Cancel
Submit
```

你可以使用其中任何一个。

```
driver.FindElement(By.ClassName("btn-primary")).Click(); // 提交按钮
driver.FindElement(By.ClassName("btn")).Click();                  // 取消链接
// 下面这行会返回错误 "Compound class names not permitted"
// driver.FindElement((By.ClassName("btn btn-deault btn-primary")).Click();
```

`ClassName` 定位器对于测试 JavaScript/CSS 库（例如 TinyMCE）非常方便，这些库通常使用一组定义的类名。

```
// 内联编辑
driver.FindElement(By.Id("client_notes")).Click();
System.Threading.Thread.Sleep(500);
driver.FindElement(By.ClassName("editable-textarea")).SendKeys("inline notes");
System.Threading.Thread.Sleep(500);
driver.FindElement(By.ClassName("editable-submit")).Click();
```

### 通过 CSS 选择器查找元素

你也可以使用 CSS 路径来定位 Web 元素。

```
driver.FindElement(By.CssSelector("#div2 > input[type='checkbox']")).Click();
```

然而，使用 CSS 选择器通常更容易受到网页结构变化的影响。

### 通过相对定位器查找元素

相对定位器的目的是根据另一个元素的位置来查找特定元素。相对定位器（最初在 Sahi Pro 中引入）曾备受关注。然而，我们对此持保留态度，原因有二：

*   我们很少需要使用相对定位器，因此 XPath 就足够了。

*   邻近性检查（用于相对定位器）并不总能按预期工作。

    *以下是西蒙·斯图尔特在 TestGuild 上的 Selenium 4 大师课程中的引述*^(¹³)*：*

    *   “邻近性检查的工作方式是，有些元素看起来应该被找到，但有时却找不到。”

    *   “请注意，相对定位器对页面布局非常敏感。”

以下是一个简单的示例：

```
using static OpenQA.Selenium.RelativeBy;
IWebElement submitBtn = driver.FindElement(By.ClassName("btn"));
IWebElement textField = driver.FindElement(RelativeBy.WithLocator(By.Name("comment")).Above(submitBtn));
```

你将在第 25 章中找到更多使用这种新相对定位器的示例。

### 链式调用 FindElement 查找子元素

对于包含多个具有相同属性的元素的页面，如下所示，你可以使用 `XPath` 定位器。

```
 Same checkbox in Div 1

 Same checkbox in Div 2

```

还有另一种方法：你可以链式调用多个 `FindElement` 实例来查找子元素。

```
driver.FindElement(By.Id("div2")).FindElement(By.Name("same")).Click();
```

### 查找多个元素

顾名思义，`FindElements` 返回一个匹配元素的列表。其语法与 `FindElement` 相同，因此你可以使用八种定位器中的任何一种。

以下测试语句将找到 `div#container` 下的两个复选框并点击第二个：

```
ReadOnlyCollection checkbox_elems = driver.FindElements(By.XPath("//div[@id='container']//input[@type='checkbox']"));
System.Console.WriteLine(checkbox_elems);    // => 2
checkbox_elems[1].Click();
```

有时，由于页面上存在多个你未意识到的匹配元素，`FindElement` 会失败。此时 `FindElements` 就能派上用场，帮你找出它们。

### 定位检查后消失的 Web 元素

动态元素是即时生成的，通常不存在于静态页面源代码中。我们所知的唯一实用方法是直接检查动态元素来获取它们。然而，某些 Web 元素在你（通过右键单击）选择“检查”菜单项后会消失，因为它们的焦点丢失了。

有两种解决方法：

![img/395095_3_En_2_Fig3_HTML.jpg](img/395095_3_En_2_Fig3_HTML.jpg)

一张截图显示了两个连续的上下文菜单。第一个上下文菜单高亮了“Break on”选项，该选项弹出另一个菜单，顶部高亮了“subtree modifications”选项。

图 2-3

Chrome 的“Break on subtree modifications”设置

1.  打开 Chrome 的开发者工具并选择 **Elements** 选项卡，右键单击你要检查的元素的父节点，然后在上下文菜单中点击 **Break on** ➤ **Subtree modifications**（图 2-3）。

![img/395095_3_En_2_Fig4_HTML.jpg](img/395095_3_En_2_Fig4_HTML.jpg)

一张在调试器模式下打开的 Web 浏览器截图。它高亮了顶部一个标记为“Paused in debugger”的选项。右侧，一个对话框显示了控制台选项卡下的设置以及调试器的超时值。

图 2-4

Chrome 的浏览器调试器模式

1.  一个简单的解决方法（更像是一种技巧，但有效）是在浏览器控制台中输入以下内容：

    `setTimeout(() => { debugger; }, 5000)`

    这会在调试器出现之前给你 5 秒钟的时间来检查元素源代码。见图 2-4。

脚注 1   2