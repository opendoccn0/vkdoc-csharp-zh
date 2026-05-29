# 1. 引言

Selenium WebDriver 是一个用于自动化 Web 应用程序的免费开源库。基本上，你可以用它来驱动浏览器中的 Web 应用，并用于测试目的。

## Selenium WebDriver

Selenium WebDriver 是 Selenium v1 与另一个由 Google 的 Simon Stewart 领导的自动化框架 WebDriver 合并的产物。（Simon 后来加入了 Facebook 和 Apple。）Selenium 2.0 于 2011 年 7 月发布。在本书中，我们交替使用“Selenium”、“WebDriver”和“Selenium WebDriver”。Selenium v3 和 v4 分别于 2016 年 10 月和 2021 年 10 月发布。

## Selenium 语言绑定

Selenium 脚本可以用多种编程语言编写，例如 Java、C#、JavaScript、Python 和 Ruby（核心语言）。本书中的所有示例均使用 C#绑定的 Selenium 编写。正如你在下面的示例中看到的，不同绑定中 Selenium 的使用非常相似。一旦掌握了一种，就可以很容易地将其应用于其他语言。请看一个用四种不同语言绑定编写的简单 Selenium 测试脚本：C#、Java、Python 和 Ruby。

**C#：**

```csharp
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;
class GoogleSearch
{
static void Main()
{
// 创建驱动程序的新实例
IWebDriver driver = new ChromeDriver();
// 现在用它访问 Google
driver.Navigate().GoToUrl("http://www.google.com");
// 通过名称查找文本输入元素
IWebElement query = driver.FindElement(By.Name("q"));
// 输入要搜索的内容
query.SendKeys("Hello Selenium WebDriver!");
// 基于表单中的元素提交表单
query.Submit();
// 检查页面标题
Console.WriteLine(driver.Title);
}
}
```

**Java：**

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.firefox.FirefoxDriver;
public class GoogleSearch  {
public static void main(String[] args) {
WebDriver driver = new FirefoxDriver();
driver.get("http://www.google.com");
WebElement element = driver.findElement(By.name("q"));
element.sendKeys("Hello Selenium WebDriver!");
element.submit();
System.out.println("Page title is: " + driver.getTitle());
}
}
```

**Python：**

```python
from selenium import webdriver
driver = webdriver.Firefox()
driver.get("http://www.google.com")
elem = driver.find_element_by_name("q")
elem.send_keys("Hello WebDriver!")
elem.submit()
print(driver.title)
```

**Ruby：**

```ruby
require "selenium-webdriver"
driver = Selenium::WebDriver.for :chrome
driver.navigate.to "http://www.google.com"
element = driver.find_element(:name, 'q')
element.send_keys "Hello Selenium WebDriver!"
element.submit
puts driver.title
```

## 搭建开发环境 - Visual Studio Code

免费的 Visual Studio Code（简称 VS Code）和传统的 Visual Studio IDE（Community 或 Enterprise 版）均可用于开发和执行 C# Selenium 测试。

VS Code 是一款广受欢迎的代码编辑器，即便不是*最*受欢迎的，也比 Visual Studio IDE 更轻量。Visual Studio IDE 更适合开发工作。如果你只进行测试，VS Code 完全够用。本书将使用 VS Code。如果你想使用 Visual Studio IDE，请参阅附录中的设置说明。

### 先决条件

*   下载并安装 VS Code。

*   一个浏览器，例如 Chrome 或 Firefox

*   将浏览器的驱动程序（例如 `ChromeDriver` 可执行文件）包含在 `PATH` 环境变量中。

### 设置 Visual Studio Code

![img/395095_3_En_1_Fig1_HTML.jpg](img/395095_3_En_1_Fig1_HTML.jpg)

Microsoft .NET SDK 安装截图。左侧列出了简介、目标选择、安装类型、安装和摘要。正在加载写入文件。

图 1-1

.NET SDK 安装程序截图

1.  **安装 .NET SDK。**

从 [`https://dotnet.microsoft.com/en-us/download/dotnet/7.0`](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)^(²) 下载。请注意，.NET SDK 现在适用于所有主流平台。我们选择了 macOS X64，因为我们使用的是 Mac。显然，它在 Windows 上也能运行。

运行安装程序（图 1-1）。

通过在新终端窗口中运行以下代码来验证安装是否正确：

![img/395095_3_En_1_Fig2_HTML.jpg](img/395095_3_En_1_Fig2_HTML.jpg)

Visual Studio 截图，搜索栏中键入了 C-sharp，下方显示了 C-sharp 扩展链接。

图 1-2

Visual Studio Code 的 C# 扩展

1.  **在 VS Code 中安装 C# 和 NuGet 包管理器扩展。**

单击 VS Code 左侧窗格中的“扩展”选项卡（在 Mac 上使用 `Command + Shift + X`，在 Windows 上使用 `Control + Shift + X`）。在扩展市场中搜索 C#。这将为 VS Code 添加对 C# 的支持。安装它（图 1-2）。

```
$ dotnet --version
7.0.202
```

对 NuGet 包管理器重复相同的过程，它有助于将库（例如 Selenium WebDriver）添加到测试项目中（图 1-3）。

![img/395095_3_En_1_Fig3_HTML.jpg](img/395095_3_En_1_Fig3_HTML.jpg)

Visual Studio 截图，搜索栏中键入了 NuGet，下方显示了 NuGet 包管理器扩展链接。

图 1-3

Visual Studio Code 的 NuGet 包管理器扩展

1.  **创建一个 MSTest 项目文件夹。**

MSTest 框架是一个测试框架，默认包含在 Microsoft Visual Studio 中。

在终端中，运行以下命令创建一个名为 `HelloSeleniumTest` 的项目：

```
$ dotnet new mstest -o HelloSeleniumTest
```

示例输出：

![img/395095_3_En_1_Fig4_HTML.jpg](img/395095_3_En_1_Fig4_HTML.jpg)

在 Visual Studio Code 中运行测试的截图。单元测试在资源管理器中被选中，右侧显示程序代码。输出显示在底部并用箭头标记。

图 1-4

如何在 Visual Studio Code 中运行空测试

1.  **在 VS Code 中打开新创建的测试项目文件夹。**

通过单击 `Run Test` 链接来运行（空的）测试用例，如图 1-4 所示。

模板 "MSTest Test Project" 已成功创建。
正在处理创建后操作...
正在还原 `/Users/courtney/tmp/HelloSeleniumTest/HelloSeleniumTest.csproj`:
正在确定要还原的项目...
已还原 `/Users/courtney/tmp/HelloSeleniumTest/HelloSeleniumTest.csproj`
（耗时 1.16 秒）。
还原成功。

对于只使用过脚本语言（如 Ruby 和 Python）的读者来说，由于 C# 是一种编译型语言，这里有一个额外的编译步骤，已由 VS Code 处理。如您所见，`HelloSeleniumTest.dll` 是编译（也称为构建）的输出。

这个空的测试用例没有意义，但如果它通过了，则意味着您的 MSTest 设置（含 SDK）是正确的。

![](img/395095_3_En_1_Fig5_HTML.jpg)

Visual Studio Code 截图。搜索栏中键入了 NuGet。从建议列表中选择了带有“添加包”选项的 NuGet 包管理器。

图 1-5

在 Visual Studio Code 中执行 NuGet 包管理器的“添加包”命令

1.  **将 Selenium WebDriver 包添加到测试项目。**

您想要运行一个驱动 Chrome 浏览器（在 macOS 上）的 Selenium C# 测试。有三个先决条件：

    *   Chrome 浏览器

*   与浏览器版本匹配的 ChromeDriver 位于 PATH 中

*   必须在测试项目中安装并配置 Selenium WebDriver 库。

前两个是通用的，是任何 WebDriver 驱动的自动化所必需的。第三个可以通过 NuGet 包管理器实现。

在 Mac 上按 `Command + Shift + P`（在 Windows 上按 `Control + Shift + P`）启动命令面板，键入 `NuGet`，然后选择 `NuGet Package Manager: Add Package` 选项，如图 1-5 所示。

然后键入 `Selenium` 并按 Enter 键（图 1-6）。

![](img/395095_3_En_1_Fig6_HTML.jpg)

Visual Studio Code 截图。搜索栏下方列出了 selenium 包列表。从列表中选择了 Selenium web driver。

图 1-6

在 Visual Studio Code 中添加包 `Selenium.WebDriver`

按 Enter 键选择 `Selenium.WebDriver`。然后选择最新版本（在我们的例子中是 4.8.2）。见图 1-7。

![](img/395095_3_En_1_Fig7_HTML.jpg)

Visual Studio Code 截图，显示 Selenium web driver 包版本列表。选择了版本 4 点 8 点 2。

图 1-7

在 Visual Studio Code 中选择 `Selenium.WebDriver` 的包版本

之后，您将在 VS Code 的右下角看到弹出窗口（图 1-8）。

![](img/395095_3_En_1_Fig8_HTML.jpg)

两个弹出消息的截图：一个用于执行未解析依赖项的还原命令，另一个是 Selenium web driver 写入成功的消息。

图 1-8

在 Visual Studio Code 中提示还原未解析的依赖项

单击“还原”按钮。

1.  **第一个 Selenium C# 测试**

向项目（在 VS Code 中）添加一个新文件 `LoginTest.cs`。粘贴以下内容：

```
namespace HelloSeleniumTest;
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;
[TestClass]
public class SeleniumLoginOkTest
{
    IWebDriver driver = null;
    [TestMethod]
    public void TestLoginOK()
    {
        driver = new ChromeDriver();
        driver.Navigate().GoToUrl("http://travel.agileway.net");
        driver.FindElement(By.Name("username")).SendKeys("agileway");
        driver.FindElement(By.Name("password")).SendKeys("testwise");
        driver.FindElement(By.Name("password")).Submit();
        Assert.IsTrue(driver.PageSource.Contains("Signed in!"));
        driver.Quit();
    }
}
```

运行它（如步骤 4 所示）。您将看到 Chrome 浏览器启动并登录到 AgileTravel 网站。

## 跨浏览器测试

在我们看来，Selenium WebDriver 相对于其他 Web 自动化框架的一大优势是它支持所有主流浏览器：Chrome、Safari、Microsoft Edge 和 Firefox。更准确地说，所有主流浏览器供应商都支持 WebDriver，这是一个 W3C 标准。

如今的浏览器市场更加多样化（根据 StatsCounter^(³) 的数据，2023 年 5 月 Chrome、Safari、Edge 和 Firefox 的使用份额分别为 66.0%、12.8%、9.9% 和 5.3%）。所有面向外部的网站都需要进行严格的跨浏览器测试，这是合乎逻辑的。Selenium 是实现此目的的自然选择，因为它远远超过其他 Web 自动化工具和框架。

### Chrome

要在谷歌浏览器中运行 Selenium 测试，除了 Chrome 浏览器本身，还需要安装 ChromeDriver^(⁴)。请访问 [`https://chromedriver.chromium.org/downloads`](https://chromedriver.chromium.org/downloads)^(⁵)，并选择一个与你的浏览器版本相匹配的版本（图 1-9）。

![](img/395095_3_En_1_Fig9_HTML.jpg)

ChromeDriver 下载页面的截图。它显示了父目录，其中包含适用于 Linux 64、Mac 64、Mac arm 64 和 Win 32 的 ChromeDriver 链接。

图 1-9

ChromeDriver 下载页面

下载适用于你目标平台的版本，解压缩，并将 `chromedriver` 可执行文件放入你的 PATH 环境变量中。要验证安装，请打开一个命令窗口，执行命令 `chromedriver –version`。你应该会看到类似图 1-10 的内容。

![](img/395095_3_En_1_Fig10_HTML.jpg)

在命令窗口中验证 ChromeDriver 版本的截图。它显示了 3 行命令行。

图 1-10

通过命令行验证 ChromeDriver 版本

以下代码会启动一个新的 Chrome 浏览器窗口，并在 1 秒后关闭它：

```
namespace HelloSeleniumTest;
using System;
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;
public class HelloSelenium {
    public static void main(String[] args) {
        IWebDriver driver = new ChromeDriver();
        System.Threading.Thread.Sleep(1000);
        driver.Quit();
    }
}
```

*C# 初学者在运行这段简单的代码片段时，可能会因为“项目”、“命名空间”和“编译”相关的问题而感到困惑或沮丧。别担心。我们稍后会介绍测试执行。对于使用过 Ruby 等优秀脚本语言的读者来说：是的，使用 Ruby 进行测试自动化要容易得多。*

### Firefox

Selenium 用于 Firefox 需要 geckodriver^(⁶)。以下测试脚本将在新的 Firefox 窗口中打开一个网站：

```
using OpenQA.Selenium.Firefox;
// ...
IWebDriver driver = new FirefoxDriver();
```

### Safari

Safari 是 macOS 的默认网页浏览器。虽然 Safari 原生支持 WebDriver，但你仍需进行少量设置才能启用自动化功能。

![](img/395095_3_En_1_Fig11_HTML.jpg)

Safari 高级设置的截图。它显示了一组用于智能搜索字段、辅助功能和阅读列表的单选按钮选项，以及用于样式表和默认编码的下拉列表。紧凑标签栏中显示颜色和在菜单栏中显示开发菜单已被勾选。

图 1-11

在 Safari 设置中启用“开发”菜单

1.  **在 Safari 中启用开发者工具。**

    打开 Safari 的偏好设置（顶部菜单栏的 `Safari ➤ 设置` 或按 `Command + ,`）。

    在“高级”选项卡中，勾选“在菜单栏中显示‘开发’菜单”复选框。见图 1-11。

现在你应该能在 Safari 的顶部菜单栏中看到“开发”菜单了。

![](img/395095_3_En_1_Fig12_HTML.jpg)

“开发”菜单选项卡中 4 个选项列表的截图。其中“允许远程自动化”选项已被勾选。

图 1-12

在 Safari 菜单栏中启用远程自动化

1.  **在 Safari 中启用远程自动化。**

    在“开发”菜单选项卡下，勾选“允许远程自动化”选项（图 1-12）。

```
using OpenQA.Selenium.Safari;
// ...
IWebDriver driver = new SafariDriver();
```

### Edge

Edge 是微软在 Windows 10+ 上的新默认网页浏览器。当前的 Edge 基于 Chromium（旧版已于 2021 年 3 月弃用）。要使用 WebDriver 驱动 Edge，你需要 Microsoft Edge WebDriver^(⁷)。其安装过程与 ChromeDriver 相同，文件名为 `msedgedriver.exe`。

```
using System.IO;
using OpenQA.Selenium.Edge;
// ...
IWebDriver driver = new EdgeDriver();
```

### Internet Explorer

Internet Explorer 已退役。在极少数情况下，如果你需要对某个特定网站进行 IE 测试，它仍然可行。Selenium 需要 `IEDriverServer` 来驱动 IE 浏览器。其安装过程与 ChromeDriver 非常相似。`IEDriverServer` 可在 `https://www.selenium.dev/downloads`^(⁸) 获取。请根据你的 Windows 版本（32 位或 64 位）选择正确的版本。

```
using OpenQA.Selenium.IE;
//...
IWebDriver driver = new InternetExplorerDriver();
```

## Visual Studio 单元测试框架

上面的脚本示例用于驱动浏览器。严格来说，它们并不是测试（*Selenium 是一个自动化框架*）。为了有效利用 Selenium 脚本进行测试，你需要将它们放入一个测试框架中，该框架定义了测试结构并提供了断言（在测试脚本中执行检查）。以下是使用 Visual Studio 单元测试框架的示例：

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using OpenQA.Selenium;
using OpenQA.Selenium.Firefox;
using OpenQA.Selenium.IE;
using OpenQA.Selenium.Chrome;
using OpenQA.Selenium.Edge;
using OpenQA.Selenium.Safari;
using System.Collections.ObjectModel;
[TestClass]
public class GoogleSearchDifferentBrowsersTest {
[TestMethod]
public void TestInIE() {
IWebDriver driver = new InternetExplorerDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
[TestMethod]
public void TestInFirefox() {
IWebDriver driver = new FirefoxDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
[TestMethod]
public void TestInChrome() {
IWebDriver driver = new ChromeDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
[TestMethod]
public void TestInSafari() {
IWebDriver driver = new SafariDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
[TestMethod]
public void TestInEdge() {
// 默认选项，MicrosoftWebDriver.exe 必须在 PATH 中
IWebDriver driver = new EdgeDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
}
```

`[TestMethod]` 用于注释其下方的测试用例，格式为 `TestCapitalCase`。你可以从其主页^(⁹)了解更多关于 VS 单元测试框架的信息。不过，我们诚实地认为这并非必要。测试脚本中使用的部分并不多，而且相当直观。在学习并尝试一些示例后，你会对它感到非常得心应手。

### Visual Studio 单元测试框架 Fixtures

如果你之前使用过 xUnit，你一定知道 `setUp()` 和 `tearDown()` 这两个 fixtures，它们会在每个测试之前或之后被调用。在 VS 单元测试框架中，通过使用注解（`[ClassInitialize]`、`[TestInitialize]`、`[TestCleanup]` 和 `[ClassCleanup]`），你可以为这些 fixtures 选择名称。示例如下：

```
[ClassInitialize]
public static void BeforeAll() {
// 在所有测试用例之前运行
}
[TestInitialize]
public void Before() {
// 在每个测试用例之前运行
}
[TestMethod]
public void TestCase1() {
// 一个测试用例
}
[TestMethod]
public void TestCase2() {
// 另一个测试用例
}
[TestCleanup]
public void After() {
// 在每个测试用例之后运行
}
[ClassCleanup]
public static void AfterAll() {
// 在所有测试用例之后运行，通常用于关闭浏览器
}
```

请注意，`[ClassCleanup]` 并不能保证在初始化新的测试类之前，一个测试类中的所有测试都已执行完毕。这对你的执行意味着什么？如果你在单个测试类中运行一个测试用例或所有测试用例，`[ClassCleanup]` 会被调用，并且会按预期运行。但是，当你一次性运行多个测试类时，`[ClassCleanup]` 被调用的时机是不确定的（这可能导致打开许多浏览器窗口）。这并不好。请阅读这篇 MSDN 博客文章以获取解释：“ClassCleanup May Run Later Than You Think.”^(¹⁰)

## 替代框架：NUnit

NUnit^((11)) 受 JUnit 启发，是一个用于 Microsoft .NET 平台的开源单元测试框架。如果你之前使用过 JUnit，你会发现 NUnit 与其有相似之处。与 VSTest 相比，NUnit 在通过命令行执行测试并生成 JUnit 风格的测试报告（可轻松与 CI 服务器集成）方面更加灵活。

然而，你需要花费一些精力才能让 NUnit 与 Visual Studio 协同工作。

## 运行示例脚本

本书网站提供了所有示例的测试脚本下载。它们都处于可立即运行的状态。我们包含了目标网页以及 Selenium 测试脚本。目标网页有两种类型：本地 HTML 文件和在线网站上的网页。运行针对在线网站编写的测试需要互联网连接。

## 在 VS Code 中运行测试

运行单个测试用例或测试套件最便捷的方式是在 IDE 中进行。当你有大量测试用例时，运行所有测试最有效的方式是通过持续测试流程来完成，我们将在后续章节中介绍。

### 查找测试用例

你可以通过跟随章节或按名称搜索来定位示例。一个测试项目中可能有数百个测试用例。当你的测试套件规模很大时，能够快速导航到测试用例非常重要。

Visual Studio Code 有一个“导航到符号”命令；其默认键盘快捷键在 Mac 上是 `Command` + `T`（在 Windows 上是 `Control` + `T`）。见图 1-13。

![](img/395095_3_En_1_Fig13_HTML.jpg)

一张谷歌搜索不同浏览器测试的截图。搜索栏中输入了符号哈希。它显示了一个测试文件列表。

图 1-13

Visual Studio Code 的“导航到符号”搜索框

一个弹出窗口会列出项目中所有工件（测试方法和类）供你选择。输入即开始搜索，如图 1-14 所示。

![](img/395095_3_En_1_Fig14_HTML.jpg)

一张谷歌搜索不同浏览器测试的截图。搜索栏中输入了符号哈希 fire。下方列出了 Firefox 中的测试。

图 1-14

Visual Studio Code 的“导航到符号”搜索框跳转到特定测试

### 运行单个测试用例

在 `[TestMethod]` 注解下，有一个名为 `Run Test` 的选项。点击此按钮即可运行单个测试用例（见图 1-15）。

![](img/395095_3_En_1_Fig15_HTML.jpg)

一张 Visual Studio Code 中程序代码的截图。顶部的“运行测试”选项被高亮显示。程序中调用了名为 `public void test in Firefox` 的函数。

图 1-15

Visual Studio Code 中的“运行测试”按钮

图 1-16 显示了一个测试用例通过后的执行面板截图。

![](img/395095_3_En_1_Fig16_HTML.jpg)

一张 Visual Studio Code 输出的截图。它显示了总测试数 1，通过 1，失败 0，跳过 0 的结果。

图 1-16

执行测试后的 Visual Studio Code 执行面板

### 运行测试脚本文件中的所有测试用例

你也可以通过点击 `[TestClass]` 注解下的 `Run All Tests` 按钮，运行当前打开的测试脚本文件中的所有测试用例，如图 1-17 所示。

![](img/395095_3_En_1_Fig17_HTML.jpg)

一张 Visual Studio Code 中程序代码的截图。顶部的“运行所有测试”选项被高亮显示。程序中调用了名为 `public class Google search different browsers test` 的类。

图 1-17

Visual Studio Code 中的“运行所有测试（在当前文件中）”按钮

图 1-18 是一个测试脚本文件中所有测试用例都通过后的执行面板截图。

![](img/395095_3_En_1_Fig18_HTML.jpg)

一张 Visual Studio Code 输出的截图。它显示了总测试数 4，通过 4，失败 0，跳过 0 的结果。

图 1-18

执行测试后的 Visual Studio Code 执行面板

### 从命令行运行测试

开源测试自动化框架（如 Selenium）的一个关键优势是**自由**。你可以在任何文本编辑器中编辑测试脚本，并从命令行运行它们。以下是测试自动化工程师必须知道如何从命令行执行测试的两个原因：

*   你可以排除工具带来的问题。

*   持续测试需要这样做，因为 CT 服务器通过这种方式调用测试执行。

要运行 C# 类，你需要先编译它（如果你使用 IDE，这通常在执行前自动完成）。

1.  **打开命令提示符。**

    你可以使用标准命令窗口（`cmd.exe`）或 PowerShell。此外，大多数 IDE（包括 VS Code）都提供终端界面。在 VS Code 中，你可以通过 `Control` + `` ` `` 跳转到终端。

2.  **将目录切换到你的解决方案/工作文件夹。**

    ```
    cd C:\books\SeleniumRecipes-C#\recipes\SeleniumRecipes
    ```

3.  **使用 `dotnet test` 运行一个测试脚本（类）中的所有测试用例。**

    使用 `dotnet test --filter NameSpace.TestClass` 运行文件中的所有测试。

    ```
    dotnet test --filter SeleniumRecipes.GoogleSearchDifferentBrowsersTest
    ```

4.  **运行单个测试用例。**

    要仅运行单个测试用例，请改用 `NameSpace.TestClass.TestMethod`。例如：

    ```
    dotnet test --filter SeleniumRecipes.GoogleSearchDifferentBrowsersTest.TestInFirefox
    ```

要运行多个测试用例，请在过滤器周围使用双引号，并使用 OR 运算符（`|`）分隔测试类：

```
dotnet test --filter "SeleniumRecipes.GoogleSearchDifferentBrowsersTest.TestInFirefox | SeleniumRecipes.GoogleSearchDifferentBrowsersTest.TestInChrome"
```

示例输出：

```
Starting test execution, please wait...
A total of 1 test files matched the specified pattern.
Passed!  - Failed:  0, Passed:  2, Skipped:  0, Total:  2, Duration: 12 s
- SeleniumRecipesCSharp.dll (net7.0)
```

脚注 1   2   3   4   5   6   7   8   9   10