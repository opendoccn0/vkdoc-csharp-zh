# 3. 超链接

超链接（或链接）是网页的基本元素。事实上，超链接使万维网成为可能。图 3-1 显示了一个示例链接，然后我们展示了其 HTML 源代码。

![](img/395095_3_En_3_Fig1_HTML.jpg)

一段带下划线的文本写着“recommend selenium”。

图 3-1

一个超链接示例

***HTML 源代码：***

```
Recommend Selenium
```

## 通过文本点击链接

使用文本可能是 Selenium 中点击链接最直接的方式，因为这是我们页面上看到的内容。

```
driver.FindElement(By.LinkText("Recommend Selenium")).Click();
```

请注意，使用 CSS（例如 `text-transform: uppercase;`）可能会改变文本在 HTML 源代码中的显示效果。在这种情况下，请使用你看到的文本。

## 通过 ID 点击链接

```
driver.FindElement(By.Id("recommend_selenium_link")).Click();
```

此外，如果你正在测试一个多语言网站，使用 ID 可能是最受欢迎的选择。你不会想编写如下测试脚本：

```
if (isItalian()) {
driver.FindElement(By.LinkText("Accedi")).Click();
} else if (isChinese()) { // 一个辅助函数用于确定区域设置
driver.FindElement(By.LinkText, "登录").Click();
} else {
driver.FindElement(By.LinkText("Sign in")).Click();
}
```

## 通过部分文本点击链接

```
driver.FindElement(By.PartialLinkText("Recommend Seleni")).Click();
```

## 通过 XPath 点击链接

此示例在 `<p>` 标签下查找文本为“Recommend Selenium”的链接：

```
driver.FindElement(By.XPath("//p/a[text()='Recommend Selenium']")).Click();
```

你可能会说之前的示例（通过 `LinkText` 查找）更简单直观。没错，但让我们看看另一个示例，如图 3-2 所示。

![](img/395095_3_En_3_Fig2_HTML.jpg)

一张截图展示了两个 div 元素，分别带有标签“first div click here”和“second div click here”，表示可以点击的交互元素。

图 3-2

超链接示例

在此页面上，有两个 **Click here** 链接。

***HTML 源代码：***

```
First div
Click here

Second div
Click here

```

如果测试要求你点击第二个 **Click here** 链接，简单的

```
FindElement(By.LinkText("Click here"))
```

将不起作用（因为它会点击第一个）。以下是使用 XPath 实现此目的的方法：

```
driver.FindElement(By.XPath(
"//div[contains(text(), \"Second\")]/a[text()=\"Click here\"]")).Click();
```

## 点击具有完全相同标签的第 N 个链接

存在多个具有完全相同文本的链接的情况并不少见。默认情况下，Selenium 会选择第一个。如果你想点击第二个或第 N 个呢？

图 3-3 所示的网页包含三个“Show Answer”链接。

![](img/395095_3_En_3_Fig3_HTML.jpg)

一张截图展示了三个关于自动化测试的问题，每个问题都有一个对应的“show answer”选项。这些问题询问了感知的重要性、过去的实践以及导致全面自动化测试套件的变更。

图 3-3

三个具有相同标签的“Show Answer”链接

要点击第二个，

```
Assert.IsTrue(driver.FindElements(By.LinkText("Show Answer")).Count == 2);
ReadOnlyCollection links = driver.FindElements(By.LinkText("Show Answer"));
links[1].Click(); // 点击第二个
Assert.IsTrue(driver.PageSource.Contains("second link page")); // 第二个链接
```

`FindElements` 返回一个按出现顺序匹配条件的 Web 控件集合（有些人也称之为数组）。Selenium（实际上是 C#）使用基于 0 的索引（即，第一个是 0）。

## 通过 CSS 选择器点击第 N 个链接

你也可以使用 CSS 选择器来定位 Web 元素。

```
// 直接在 <p> 标签中点击第三个链接
driver.FindElement(By.CssSelector("p  > a:nth-child(3)")).Click();
```

然而，一般来说，使用样式表更容易发生变化。



## 验证链接是否存在

```
Assert.IsTrue(driver.FindElement(By.LinkText("Recommend Selenium")).Displayed);
Assert.IsTrue(driver.FindElement(By.Id("recommend_selenium_link")).Displayed);
```

## 获取链接数据属性

一旦识别出网页控件，就可以获取该元素的其他属性。这通常适用于大多数控件，常用于断言目的。

```
Assert.AreEqual(TestHelper.SiteUrl() + "/index.html",
driver.FindElement(By.LinkText("Recommend Selenium")).GetAttribute("href") );
Assert.AreEqual("recommend_selenium_link",
driver.FindElement(By.LinkText("Recommend Selenium")).GetAttribute("id"));
Assert.AreEqual("Recommend Selenium",
driver.FindElement(By.Id("recommend_selenium_link")).Text);
Assert.AreEqual("a",
driver.FindElement(By.Id("recommend_selenium_link")).TagName);
```

此外，你还可以获取该元素的自定义属性及其内联 CSS 样式的值。

```
Assert.AreEqual("font-size: 14px;",
driver.FindElement(By.Id("recommend_selenium_link")).GetAttribute("style"));
//  请注意，使用 attribute_value("style") 将不起作用
Assert.AreEqual("123",
driver.FindElement(By.Id("recommend_selenium_link")).GetAttribute("data-id"));
```

## 测试链接是否打开新浏览器窗口

点击以下链接将在新的浏览器窗口或标签页中打开链接的 URL：

```
Open new window
```

虽然你可以使用 `SwitchTo()` 方法（参见第 10 章）来查找新的浏览器窗口，但在一个浏览器窗口内完成所有测试更为简便。操作方法如下：

```
String currentUrl = driver.Url;
String newWindowUrl =
driver.FindElement(By.LinkText("Open new window")).GetAttribute("href");
driver.Navigate().GoToUrl(newWindowUrl);
driver.FindElement(By.Name("name")).SendKeys("sometext");
driver.Navigate().GoToUrl(currentUrl); // 返回
```

在此测试脚本中，你使用一个名为 `currentUrl` 的局部变量来存储当前 URL。

