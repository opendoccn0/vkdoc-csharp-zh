# 4. 按钮

按钮有两种形式：标准按钮和提交按钮。标准按钮通常由 `button` 标签创建，而提交按钮则由 `input` 标签创建（通常位于表单内）。参见图 4-1。

![](img/395095_3_En_4_Fig1_HTML.jpg)

截图展示了一个标有“Choose Selenium”的标准按钮，以及一个包含用户名输入字段的表单中的提交按钮。

图 4-1

按钮示例

**HTML 源代码：**

```
Choose Selenium

Username: 

```

请注意，某些控件看起来像按钮，但实际上是通过 CSS 样式设置的超链接。

## 根据文本点击按钮

```
driver.FindElement(By.XPath("//button[contains(text(),'Choose Selenium')]"))
.Click();
```

## 根据文本点击表单按钮

对于表单中的输入按钮（在 HTML `input` 标签中），按钮上显示的文本是 `value` 属性，并且可能包含额外的空格或不可见字符。

以下测试脚本将失败，因为末尾有一个空格字符：

```
driver.FindElement(By.XPath("//input[@value='Space After']")).Click();
```

改为精确匹配值即可修复：

```
driver.FindElement(By.XPath("//input[@value='Space After ']")).Click();
```

## 提交表单

在官方的 Selenium 教程中，点击表单提交按钮的操作是通过调用表单内输入元素的 `submit` 函数来完成的。例如，以下测试脚本用于测试用户登录：

```
IWebElement username_element = driver.FindElement(By.Name("user"));

username_element.SendKeys("agileway");

IWebElement password_element = driver.FindElement(By.Name("password"));

password_element.SendKeys("secret");

username_element.Submit();
```

然而，这不是我们推荐的方法。只要可能，我们都会这样编写测试脚本：一个测试步骤对应一个用户操作，例如输入文本或点击鼠标。这有助于我们在测试调试期间更快地识别问题。使用 `submit` 意味着测试人员需要一个步骤来定义一个变量来存储已识别的元素（上述测试脚本中的第 1 行）。我们认为这破坏了流程。以下是我们的版本：

```
driver.FindElement(By.Name("user")).SendKeys("agileway");

driver.FindElement(By.Name("password")).SendKeys("secret");

driver.FindElement(By.XPath("//input[@value='Sign in']")).Click();
```

此外，当表单中有多个提交按钮（虽然不太可能，但有可能）时，调用 `submit` 等同于仅点击第一个提交按钮，这可能会引起混淆。

## 根据 ID 点击按钮

一如既往，识别按钮的更好方法是使用 ID。如果存在 ID，这适用于所有控件。

```
driver.FindElement(By.Id("choose_selenium_btn")).Click();
```

对于与开发团队合作的测试人员来说，与其花费数小时寻找识别网页控件的方法，不如直接去找程序员，请他们添加 ID。对程序员来说，这通常只需很少的工作量。

## 根据名称点击按钮

对于输入按钮，与其他控件一样，你可以使用 `name` 属性来定位控件。

```
driver.FindElement(By.Name("submit_action")).Click();
```

## 点击图片按钮

还有另一种类型的按钮：一种在表单中充当提交按钮的图片。参见图 4-2。

![](img/395095_3_En_4_Fig2_HTML.jpg)

一个“Go”按钮的截图。

图 4-2

一个图片按钮

除了使用 ID，还可以通过 XPath 表达式中的 `src` 属性来识别该按钮，如下所示：

```
driver.FindElement(By.XPath("//input[contains(@src, 'button_go.jpg')]")).Click();
```

## 通过 JavaScript 点击按钮

你也可以通过 JavaScript 来调用点击按钮。我们曾遇到过一个情况，在 Firefox 上常规方法无法可靠地点击按钮，但以下 JavaScript 代码运行良好：

```
IWebElement aBtn = driver.FindElement(By.Id("choose_selenium_btn"));
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].click();", aBtn);
```

## 断言按钮是否存在

就像超链接一样，你可以使用 `Displayed` 来检查控件是否存在于网页上。此检查适用于 Selenium 中的大多数网页控件。

```
Assert.IsTrue(driver.FindElement(By.Id("choose_selenium_btn")).Displayed);
driver.FindElement(By.LinkText("Hide")).Click();
System.Threading.Thread.Sleep(500);
Assert.IsFalse(driver.FindElement(By.Id("choose_selenium_btn")).Displayed);
```

## 断言按钮是启用还是禁用

网页控件可以处于禁用状态。禁用的按钮不可点击，并且显示方式不同，如图 4-3 所示。

![](img/395095_3_En_4_Fig3_HTML.jpg)

一个“Choose Selenium”按钮的截图。

图 4-3

一个灰色显示的禁用按钮示例

通常，启用或禁用按钮（或其他网页控件）是由 JavaScript 触发的。

```
Assert.IsTrue(driver.FindElement(By.Id("choose_selenium_btn")).Enabled);
driver.FindElement(By.LinkText("Disable")).Click();
System.Threading.Thread.Sleep(500);
Assert.IsFalse(driver.FindElement(By.Id("choose_selenium_btn")).Enabled);
driver.FindElement(By.LinkText("Enable")).Click();
System.Threading.Thread.Sleep(500);
Assert.IsTrue(driver.FindElement(By.Id("choose_selenium_btn")).Enabled);
```

# 5. 文本字段和文本区域

文本字段通常用于表单中，将用户输入的文本数据传递给服务器。在 HTML5 之前，有两种变体：密码字段和文本区域。密码字段中的字符会被屏蔽（显示为星号或圆点）。文本区域允许输入多行文本。示例请参见图 5-1。

![](img/395095_3_En_5_Fig1_HTML.jpg)

截图显示了一个用户界面，其中包含用于输入用户名的输入字段（已输入 agile way）、密码字段和评论字段，评论字段允许输入多行文本。

图 5-1

典型的文本字段，包括常规类型、密码类型和多行文本区域

**HTML 源代码：**

```
Username: 
Password:  
Comments:

```

## 按名称在文本字段中输入文本

```
driver.FindElement(By.Name("username")).SendKeys("agileway");
```

`name` 属性是程序员用来处理数据的标识符。它适用于标准网页表单中的所有网页控件。

## 按 ID 在文本字段中输入文本

```
driver.FindElement(By.Id("user")).SendKeys("agileway");
```

## 在密码字段中输入文本

在 Selenium 中，密码文本字段被视为普通文本字段，只是输入的文本会被屏蔽。

```
driver.FindElement(By.Id("pass")).SendKeys("testisfun");
```

## 清除文本字段

对同一个文本字段调用 `SendKeys()` 会将新文本与旧文本拼接在一起。因此，最好先清除文本字段，然后再向其发送按键。

```
driver.FindElement(By.Name("username")).SendKeys("test");
driver.FindElement(By.Name("username")).SendKeys(" wisely"); // => 'test wisely'
driver.FindElement(By.Name("username")).Clear();
driver.FindElement(By.Name("username")).SendKeys("agileway");
```

在多行文本区域中输入文本

Selenium 将文本区域视为文本字段。

```
driver.FindElement(By.Id("comments")).SendKeys("Test Automation is\r\nFun!");
```

`\r\n` 在 Windows 平台上表示换行；在 Linux 和 macOS 上则为 `\n`。

断言值

```
driver.FindElement(By.Id("user")).SendKeys("testwisely");
Assert.AreEqual("testwisely",
driver.FindElement(By.Id("user")).GetAttribute("value"));
```

聚焦控件

识别一个控件后，你可以将焦点设置到它上面。Selenium 中没有针对*元素*的 `Focus()` 函数。你可以通过向控件发送空按键来实现聚焦，例如：

```
driver.FindElement(By.Id("pass")).SendKeys("");
```

或者使用 JavaScript，例如：

```
IWebElement elem = driver.FindElement(By.Id("pass"));
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].focus();", elem);
```

这种变通方法可能非常有用。当测试一个长网页且某些控件不可见时，尝试点击它们可能会抛出“元素不可见”的错误。在这种情况下，将焦点设置到该元素上可能会使其可见。

为只读或禁用的文本字段设置值

只读和禁用的文本字段不可编辑，并且在浏览器中显示方式不同（通常为灰色）。

只读文本字段：

禁用文本字段：

如果文本框设置为只读，以下测试步骤将不起作用：

```
driver.FindElement(By.Name("readonly_text")).SendKeys("new value");
```

以下是一种变通方法：

```
((IJavaScriptExecutor)driver)
.ExecuteScript("$('#readonly_text').val('bypass');");
Assert.AreEqual("bypass",
driver.FindElement(By.Id("readonly_text")).GetAttribute("value"));
((IJavaScriptExecutor)driver)
.ExecuteScript("$('#disabled_text').val('anyuse');");
```

图 5-2 显示了通过上述测试脚本注入了两个值的禁用和只读文本字段。

![](img/395095_3_En_5_Fig2_HTML.jpg)

截图显示了一个用户界面，其中包含一个禁用文本字段（包含占位符 any use）和一个只读文本字段（显示文本 bypass）。

图 5-2
禁用和只读文本字段

设置并断言隐藏字段的值

隐藏字段通常用于存储默认值。

以下测试脚本断言上述隐藏字段的值，并使用 JavaScript 更改其值：

```
IWebElement theHiddenElem = driver.FindElement(By.Name("currency"));
Assert.AreEqual("USD", theHiddenElem.GetAttribute("value"));
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].value='AUD';",
theHiddenElem);
Assert.AreEqual("AUD", theHiddenElem.GetAttribute("value"));
```

6. 单选按钮

图 6-1 显示了我们都很熟悉的典型单选按钮。

![](img/395095_3_En_6_Fig1_HTML.jpg)

单选按钮用于从男性和女性中选择选项。男性已被选中。

图 6-1

典型的单选按钮

**HTML 源代码：**

```
Male
Female
```

选择单选按钮

```
driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Click();
System.Threading.Thread.Sleep(500);
driver.FindElement(By.XPath("//input[@name='gender' and @value='male']")).Click();
```

同一单选按钮组中的单选按钮具有相同的 `name` 属性。要点击一个单选选项，需要指定其值。请注意，该值不是单选按钮旁边显示的文本；那是标签。要找出单选按钮的值，请检查 HTML 源代码。

一如既往，如果有 ID，使用 `By.Id` 会更简单。

```
driver.FindElement(By.Id("radio_female")).Click();
```

清除单选按钮的选择

点击当前已选中的单选按钮是可以的。但是，这不会产生任何效果。

```
driver.FindElement(By.Id("radio_female")).Click();
driver.FindElement(By.Id("radio_female")).Click(); // 已选中，无效果
```

一旦选中了一个单选按钮，你就无法在 Selenium 中直接清除该选择。（另一个测试框架 Watir 可以清除单选按钮的选择）。你需要选择另一个单选按钮。以下测试脚本将抛出一个错误：“无效的元素状态：元素必须可编辑才能清除。”

```
driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Click();
try
{
driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Clear();
}
catch (Exception ex)
{
// Selenium 不允许
Console.WriteLine("Selenium 不允许清除当前选中的单选按钮，请选择另一个");
driver.FindElement(By.XPath("//input[@name='gender' and @value='male']")).Click();
}
```

断言单选选项已被选中

以下脚本断言单选按钮已被选中：

```
driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Click();
Assert.IsTrue(driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Selected);
Assert.IsFalse(driver.FindElement(By.XPath("//input[@name='gender' and @value='male']")).Selected);
```

遍历单选按钮组中的单选按钮

到目前为止，我们一直专注于使用一种定位器 `FindElement` 来识别网页控件。这是另一种类型的定位器（我们称之为复数定位器）：`FindElements`。

```
Assert.AreEqual(2, driver.FindElements(By.Name("gender")).Count);
foreach (IWebElement rb in driver.FindElements(By.Name("gender")))
{
if (rb.GetAttribute("value").Equals("female"))
{
rb.Click();
}
}
```

它们与 `FindElement` 不同，后者只返回一个匹配的控件。`FindElements` 返回一个控件列表（也称为数组）。这在控件难以定位时尤其方便。

点击组中的第 N 个单选按钮

```
driver.FindElements(By.Name("gender"))[1].Click();
Assert.IsTrue(driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Selected);
driver.FindElements(By.Name("gender"))[0].Click();
Assert.IsTrue(driver.FindElement(By.XPath("//input[@name='gender' and @value='male']")).Selected);
```

提示

我们曾测试过一个包含许多时间段的在线日历，每个时间段的 HTML 完全相同。我们只需使用索引（如上所示）在某个“复数”定位器上定位时间段即可。

通过以下标签点击单选按钮

某些 .NET 控件会生成质量较差的 HTML 片段，如下所示：

```
是

否
```

上述两个单选按钮的 `id` 属性相同，且 `values` 对人类来说毫无意义。唯一可用于识别单选按钮的有意义信息是 `label` 元素中的文本。解决方案是使用 XPath 定位器。你可能已经注意到，`input`（单选按钮）和 `label` 在 HTML DOM 树中是兄弟节点。你可以利用这种关系构造一个 XPath，先识别标签文本，再定位单选按钮。

```
IWebElement elem  = driver.FindElement(By.XPath("//div[@id='q1']//label[contains(.,'是')]/../input[@type='radio']"));
elem.Click();
```

请注意上述 XPath 中 `/../` 的用法。当目标元素难以识别，但其某个兄弟元素容易识别时，可以使用这个技巧。

使用 iCheck 的自定义单选按钮

有许多插件可以将单选按钮定制成更时尚的形式，例如图 6-2 所示（使用 iCheck）。

![](img/395095_3_En_6_Fig2_HTML.jpg)

一个用于性别选择（男或女）的单选按钮。已选择“男”。

图 6-2

使用 iCheck 的自定义单选按钮

iCheck JavaScript 将单选按钮的 HTML 片段从

```
 男
```

转换为

以下是驱动 iCheck 单选按钮的测试脚本：

```
// 错误：元素不可点击
// driver.FindElement(By.Id("q2_1")).click();
driver.FindElements(By.ClassName("iradio_square-red"))[0].Click();
driver.FindElements(By.ClassName("iradio_square-red"))[1].Click();
// 使用 XPath 更精确
driver.FindElement(By.XPath("//div[contains(@class, 'iradio_square-red')]/input[@type='radio' and @value='male']/..")).Click();
```

7. 复选框

图 7-1 展示了一个典型的复选框。

![](img/395095_3_En_7_Fig1_HTML.jpg)

一个复选框提供选项：我有自行车和 我有汽车。复选框已勾选“我有汽车”。

图 7-1

典型复选框

**HTML 源码：**

```
我有自行车
我有汽车
```

按名称勾选

```
driver.FindElement(By.Name("vehicle_bike")).Click();
```

按 Id 勾选

实际上，复选框是一个开关。第一次点击勾选，下一次点击取消勾选。以下测试语句确保复选框一定被勾选：

```
IWebElement the_checkbox = driver.FindElement(By.Id("checkbox_car"));
if (!the_checkbox.Selected)
{
the_checkbox.Click();
}
```

取消勾选复选框

```
IWebElement the_checkbox = driver.FindElement(By.Name("vehicle_bike"));
the_checkbox.Click();
// 不能使用适用于文本字段的 Clear() 方法
if (the_checkbox.Selected)
{
the_checkbox.Click();
}
```

断言复选框已勾选（或未勾选）

```
IWebElement the_checkbox = driver.FindElement(By.Name("vehicle_bike"));
Assert.IsFalse(the_checkbox.Selected);
the_checkbox.Click();
Assert.IsTrue(the_checkbox.Selected);
```

链式调用 `FindElement` 查找子元素

你可以使用 `XPath` 定位器（参见第 2 章）来识别具有相同属性的元素，如下所示：

```
 Div 1 中的相同复选框

 Div 2 中的相同复选框
```

另一种方法是链式调用 `FindElement` 来查找子元素：

```
driver.FindElement(By.Id("div2")).FindElement(By.Name("same")).Click();
```

使用 iCheck 的自定义复选框

有许多插件可以将复选框定制成更时尚的形式，例如图 7-2 所示（使用 iCheck）。

![](img/395095_3_En_7_Fig2_HTML.jpg)

一个复选框提供选项：足球、篮球和棒球。复选框已勾选“篮球”。

图 7-2

使用 iCheck 的自定义复选框

iCheck JavaScript 将复选框的 HTML 片段从

```
  足球 
```

转换为

以下是驱动 iCheck 复选框的测试语句：

```
driver.FindElements(By.ClassName("icheckbox_square-red"))[0].Click();
driver.FindElements(By.ClassName("icheckbox_square-red"))[1].Click();  // 第二个
// 使用 XPath 更精确
driver.FindElement(By.XPath("//div[contains(@class, 'icheckbox_square-red')]/input[@type='checkbox' and @value='Soccer']/..")).Click();
```

8. 选择列表

选择列表也称为下拉列表或组合框（图 8-1）。

![](img/395095_3_En_8_Fig1_HTML.jpg)

截图显示了一个选项列表，可选择本田（日本）、沃尔沃（瑞典）和奥迪（德国）。

图 8-1

一个典型的选择列表

**HTML 源码：**

```
-- 请选择 --
本田（日本）
沃尔沃（瑞典）
奥迪（德国）
```

导入 `Selenium.Support`

要驱动选择列表，首先必须导入 `Selenium.Support` NuGet 包。如果没有导入，你会看到类似“找不到 `SelectElement`”的编译器错误。

在 VSCode 中，按 `Ctrl+Shift+P`（macOS 上为 `Cmd+Shift+P`）打开命令面板，选择 **NuGet Package Manager: Add Package**。然后输入 **Selenium** 并按回车键。见图 8-2。

![](img/395095_3_En_8_Fig2_HTML.jpg)

截图显示从其他选项中选择了 Selenium dot support。

图 8-2

在 Visual Studio Code 中添加 `Selenium.Support`

选择 `Selenium.Support` 及其最新版本（本例中为 4.10.0），如图 8-3 所示。

![](img/395095_3_En_8_Fig3_HTML.jpg)

截图显示从其他选项中选择了 4.10.0。

图 8-3

选择 `Selenium.Support` 的版本

点击 VS Code 右下角弹出窗口中的 **Restore** 按钮。

按文本选择选项

选择列表的标签就是你在浏览器中看到的内容。

```
IWebElement elem = driver.FindElement(By.Name("car_make"));
SelectElement select = new SelectElement(elem);
select.SelectByText("沃尔沃（瑞典）");
```

Selenium 中用于选择列表的标准类名是 `Select`（Java 中如此称呼）。由于 `Select` 是 C# 中的保留关键字，因此在 Selenium C# 绑定中，该类被命名为 `SelectElement`。

你也可以将上述三条测试语句替换为一条：

```csharp
new SelectElement(driver.FindElement(By.Name("car_make"))).SelectByText("本田（日本）");
```

## 按值选择选项

选择列表的值是传递给服务器的内容。

```csharp
IWebElement elem = driver.FindElement(By.Id("car_make_select"));
SelectElement select = new SelectElement(elem);
select.SelectByValue("audi");
```

## 按索引选择选项

有时你并不关心具体选项，只需要选择一个来通过验证。如果是这样，*按索引* 是更好的方法，尤其适用于动态选项。

```csharp
IWebElement elem = driver.FindElement(By.Id("car_make_select"));
SelectElement select = new SelectElement(elem);
select.SelectByIndex(1); // 基于 0 的索引
```

## 向选择元素发送按键

这不是推荐的方法。你可以向选择列表发送按键（选项文本的一部分）来选择选项。请注意，你是在 `<select>` 控件的元素上调用 `SendKeys()`，而不是在 `SelectElement` 上。

```csharp
driver.FindElement(By.Id("car_make_select")).SendKeys("honda"); // 选择 "Honda (Japan)"
System.Threading.Thread.Sleep(500); // 重要，需要在此处添加一些等待
driver.FindElement(By.Id("car_make_select")).SendKeys("Audi"); // 选择 "Audi (Germany)"
```

## 通过遍历所有选项来选择

这是一种更为复杂的选择列表选项的方法（当然，并非为了复杂而复杂）。一个选择列表可以包含多个选项，其中每个选项本身在 Selenium 中都是一个有效的控件。

```csharp
IWebElement selectElem = driver.FindElement(By.Id("car_make_select"));
foreach (IWebElement option in selectElem.FindElements(By.TagName("option")))
{
    if (option.Text.Equals("Volvo (Sweden)"))
    {
        option.Click();
    }
}
```

## 选择多个选项

选择列表也可以支持多选，如图 8-4 所示。

![一张截图展示了选择 R Web spec 和 Selenium 的框架选项。](img/395095_3_En_8_Fig4_HTML.jpg)

图 8-4 一个多选列表

**HTML 源代码：**

```html
<select id="test_framework" multiple="multiple">
    <option value="rwebspec">RWebSpec</option>
    <option value="watir">Watir</option>
    <option value="selenium">Selenium</option>
</select>
```

**测试脚本：**

```csharp
IWebElement elem = driver.FindElement(By.Name("test_framework"));
SelectElement select = new SelectElement(elem);
select.SelectByText("Selenium");
select.SelectByValue("rwebspec");
select.SelectByIndex(2);
Assert.AreEqual(3, select.AllSelectedOptions.Count);
```

## 清除单个选择

```csharp
IWebElement elem = driver.FindElement(By.Name("test_framework"));
SelectElement select = new SelectElement(elem);
select.SelectByText("RWebSpec");
select.SelectByText("Selenium");
select.DeselectByText("RWebSpec");
select.DeselectByValue("selenium");
// 再清除一个
// select.DeselectByIndex(0);
Assert.AreEqual(0, select.AllSelectedOptions.Count);
```

## 清除所有选择

清除选择的操作对于单选和多选列表的工作方式相同。

```csharp
IWebElement elem = driver.FindElement(By.Name("test_framework"));
SelectElement select = new SelectElement(elem);
select.SelectByText("Selenium");
select.SelectByText("RWebSpec");
select.DeselectAll();
Assert.IsTrue(select.AllSelectedOptions.Count == 0 );
```

## 断言已选择的选项

使用以下代码来验证选择列表中当前是否选择了特定选项：

```csharp
IWebElement elem = driver.FindElement(By.Id("car_make_select"));
SelectElement select = new SelectElement(elem);
select.SelectByValue("audi");
Assert.AreEqual("Audi (Germany)", select.SelectedOption.Text);
```

## 断言选择列表的标签或值

另一种快速（且简单）检查选择列表当前选中值的方法如下：

```csharp
IWebElement elem = driver.FindElement(By.Id("car_make_select"));
SelectElement select = new SelectElement(elem);
select.SelectByText("Volvo (Sweden)");
Assert.AreEqual("volvo", select.SelectedOption.GetAttribute("value"));
```

## 断言多个选择

一个多选列表可以同时选中多个选项。

```csharp
IWebElement elem = driver.FindElement(By.Name("test_framework"));
SelectElement select = new SelectElement(elem);
select.SelectByText("Selenium");
select.SelectByText("RWebSpec");
IList<IWebElement> selected = select.AllSelectedOptions;
Assert.AreEqual(2, selected.Count);
Assert.AreEqual("RWebSpec", selected[0].Text); // 显示顺序
Assert.AreEqual("Selenium", selected[1].Text);
```

请注意，尽管测试脚本先选择了 Selenium，但在断言时，第一个被选中的选项是 RWebSpec，而不是 Selenium。

# 9. 导航与浏览器

在第 2 章到第 8 章中，我们介绍了如何驱动常见的 Web 控件。在本章中，我们将向您展示如何管理浏览器窗口以及其中的页面导航。

## 访问一个 URL

```csharp
driver.Navigate().GoToUrl("https://google.com");
```

或者，您可以设置 `driver.Url` 属性。

```csharp
driver.Url = "https://testwisely.com";
```

## 访问站点内的页面

`driver.Navigate().GoToUrl()` 需要一个完整的 URL。大多数情况下，测试人员针对单个站点工作，因此无需指定完整的 URL（例如 `https://...`）。您可以创建一个可复用的函数来简化其使用。

```
String siteRootUrl = "https://agileway.com.au";
// ...
public void Visit(String path) {
driver.Navigate().GoToUrl(siteRootUrl + path);
}
[TestMethod]
public void TestGoToPageWithinSiteUsingFunction() {
Visit("/demo");
Visit("/demo/survey");
Visit("/");    // 首页
}
```

除了更具可读性之外，这种方法还有另一个好处。如果您想针对不同的服务器（部署在另一台机器上的相同应用程序，例如开发环境和预发布环境）运行相同的测试，您只需要更改一处：`siteRootUrl` 的值。

```
String siteRootUrl = "https://dev.agileway.com.au";
```

您可以通过右键单击上下文菜单执行后退、前进或刷新等操作。

右键单击上下文菜单的操作通常是页面导航，例如“返回上一页”。您可以通过直接调用测试框架的导航操作来实现相同的效果。

```
driver.Navigate().Back();
driver.Navigate().Refresh();
driver.Navigate().Forward();
```

## 以特定尺寸打开浏览器

许多现代网站使用响应式网页设计，这意味着页面内容布局会根据浏览器窗口大小而变化。是的，这增加了测试工作量，意味着测试人员需要在不同的浏览器窗口大小下测试网站。幸运的是，Selenium 提供了一种便捷的方式来调整浏览器窗口大小。

```
driver.Manage().Window.Size = new System.Drawing.Size(1024, 768);
```

## 最大化浏览器窗口

```
driver.Manage().Window.Maximize();
System.Threading.Thread.Sleep(1000);  // 等待 1 秒以查看效果
driver.Manage().Window.Size = new System.Drawing.Size(1024, 768);
```

## 移动浏览器窗口

您可以将浏览器窗口（由测试脚本启动）移动到屏幕上的特定位置。请注意，(0, 0) 是屏幕的左上角。浏览器窗口的位置不会影响测试结果。这对于某些实用程序应用程序可能很有用，例如，后台视频程序可以捕获屏幕上的特定区域。

```
driver.Manage().Window.Position = new System.Drawing.Point(100, 100);
System.Threading.Thread.Sleep(1000);
driver.Manage().Window.Position = new System.Drawing.Point(0, 0);
```

## 最小化浏览器窗口

令人惊讶的是，Selenium 中没有 `minimize` 窗口函数。以下技巧可以实现相同的效果：

```
driver.Manage().Window.Position = new System.Drawing.Point(-2000, 0);
driver.FindElement(By.LinkText("Hyperlink")).Click();
System.Threading.Thread.Sleep(2000);
driver.Manage().Window.Position = new System.Drawing.Point(0, 0);
```

当浏览器窗口最小化时，测试执行仍然可以在其中运行。

## 通过 JavaScript 滚动聚焦到控件

对于某些在网页中不可见的控件（由于 JavaScript 原因），WebDriver 无法点击它们，并会返回类似“Element is not clickable at point (1180, 43)”的错误。解决方案是将浏览器视图滚动到该控件。

```
IWebElement elem = driver.FindElement(By.Name("submit_action_2"));
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].scrollIntoView(true);", elem);
System.Threading.Thread.Sleep(500);
elem.Click();
```

请注意，短暂的 `Sleep(500)` 等待是必要的，以允许 JS 执行完成。这是在测试脚本中调用 JS 后的常见做法。

或者，您可以根据 Web 控件滚动到特定的垂直位置。

```
IWebElement elem = driver.FindElement(By.Name("submit_action_2"));
int elemPos = elem.Location.Y;
((IJavaScriptExecutor)driver).ExecuteScript("window.scroll(0, " + elemPos + ");");
System.Threading.Thread.Sleep(500);
elem.Click();
```

在测试自动化中，您还可以使用另外两种常见的滚动方式：

```
// 滚动到底部
((IJavaScriptExecutor)driver).ExecuteScript("window.scrollTo(0, document.body.scrollHeight);");
// 滚动到顶部
((IJavaScriptExecutor)driver).ExecuteScript("window.scrollTo(0, 0);");
```

## 使用滚轮操作进行滚动

Selenium v4.2 引入了滚轮操作^((14))，作为高级用户交互的一部分（详见第 17 章），使滚动更加便捷。

```
using OpenQA.Selenium.Interactions;
// ..
IWebElement elem = driver.FindElement(By.Name("submit_action_2"));
new Actions(driver).ScrollToElement(elem).Perform();
```

或者

```
// 向下滚动 100 像素
new Actions(driver).ScrollByAmount(0, 100).Perform();
```

就个人而言，我们更倾向于使用 `ScrollByAmount`，因为它能提供更精确的滚动控制。我们曾遇到过 `ScrollToElement` 偶尔出错的情况。

```
Selenium::WebDriver::Error::MoveTargetOutOfBoundsError:
move target out of bounds
```

## 在浏览器窗口或标签页之间切换

带有 `target='_blank'` 的超链接会在另一个浏览器窗口或标签页中打开页面（具体取决于浏览器设置）。Selenium 在单个浏览器窗口的范围内驱动浏览器。不过，你可以使用 Selenium 的 `SwitchTo` 函数来切换目标浏览器。

```
driver.FindElement(By.LinkText("Hyperlink")).Click();
driver.FindElement(By.LinkText("Open new window")).Click();
ReadOnlyCollection windowHandles = driver.WindowHandles;
String firstTab = (String) windowHandles[0];
String lastTab = windowHandles[windowHandles.Count - 1] ;
driver.SwitchTo().Window(lastTab);
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("This is url link page"));
driver.SwitchTo().Window(firstTab); // 返回第一个标签页/窗口
Assert.IsTrue(driver.FindElement(By.LinkText("Open new window")).Displayed);
```

## 新建浏览器窗口或标签页

Selenium 4 提供了一种处理浏览器窗口或标签页的新方法。它会创建新窗口/标签页，然后自动切换到该窗口/标签页。

```
driver.SwitchTo().NewWindow(WindowType.Window);
driver.Navigate().GoToUrl("https://whenwise.com");
driver.Close();
driver.SwitchTo().Window(driver.WindowHandles[0]);
```

标签页的操作方式相同。

# 使用 JavaScript 打开和关闭浏览器标签页

要打开浏览器标签页，请使用以下 JavaScript 代码：

```csharp
((IJavaScriptExecutor)driver).ExecuteScript("window.open('https://facebook.com', '_blank')");
```

要关闭浏览器标签页，请确保该标签页处于焦点状态（使用 `SwitchTo()`），然后调用 `driver.Close()`。示例如下：

```csharp
String newWebPageUrl = "https://whenwise.com";
((IJavaScriptExecutor)driver).ExecuteScript("window.open('" + newWebPageUrl + "', '_blank')");
ReadOnlyCollection windowHandles = driver.WindowHandles;
String firstTab = (String)windowHandles[0];
String lastTab = windowHandles[windowHandles.Count - 1];
driver.SwitchTo().Window(lastTab); // 切换到最后一个标签页
System.Threading.Thread.Sleep(2000);
driver.FindElement(By.LinkText("SIGN IN")).Click(); // 在新标签页中生效
// 现在尝试关闭第一个标签页
driver.SwitchTo().Window(firstTab);
driver.FindElement(By.LinkText("Hyperlink")).Click();
driver.Close();
Assert.IsTrue(driver.WindowHandles.Count() == windowHandles.Count - 1);
// 重新聚焦
driver.SwitchTo().Window(driver.WindowHandles[driver.WindowHandles.Count - 1]);
driver.FindElement(By.LinkText("Register")).Click();
```

**注意**

通过发送按键（例如 `Control + T`）来打开新浏览器标签页的方法效果不佳。它可能无法与最新版本的 Selenium WebDriver 和你的浏览器配合使用。此外，Mac 上的按键也不同：`Command + T`。使用 Selenium 4 的方式或 JavaScript 会更简单。

## 记住当前网页 URL 并在之后返回

你可以将页面的 URL 存储在一个实例变量中（例如 `url`）。

```csharp
String url; // 实例变量
[TestInitialize]
public void Before() {
    url = driver.Url;
}
//...
[TestMethod]
public void TestSelectOptionByLabel() {
    driver.FindElement(By.LinkText("Button")).Click();
    //...
    driver.Navigate().GoToUrl(url);
}
```

在前面的示例中，你使用了局部变量来存储某些值，并在之后进行检索。局部变量仅在其局部作用域内有效，通常在一个测试用例内（在你的上下文中，更具体地说，是在 `public void TestXXX() {` 与其对应的 `}` 之间）。在此示例中，`url` 变量在 `[TestInitialize]` 作用域内使用。为了使其对测试脚本文件中的测试用例可访问，你将其定义为一个实例变量 `url`。

## 脚注

### 10. 断言

没有断言（通常称为检查），测试脚本是不完整的。测试语法框架（例如 MS VSTest）提供了断言语法。测试 Web 应用程序的常见断言包括：

*   页面标题（等于）
*   页面文本（包含或不包含）
*   页面源代码（包含或不包含）
*   输入元素值（等于）
*   显示元素文本（等于）
*   元素状态（已选中、已禁用、已显示）

### 断言页面标题

```csharp
Assert.AreEqual("TestWise IDE", driver.Title);
```

### 断言页面文本

**示例网页：见图 10-1。**

![图 10-1](img/395095_3_En_10_Fig1_HTML.jpg)

文本断言的截图。文本是“text assertion”，前面有一个制表符和一个换行符。

图 10-1 用于文本断言的示例网页

**HTML 源代码：**

```html
Text assertion with a  (tab before), and
(new line before)!
```

**测试脚本：**

```csharp
String matching_str = "Text assertion with a  (tab before), and \n(new line before)!";
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(matching_str));
```

请注意，`driver.FindElement(By.TagName("body")).Text` 返回的是去除 HTML 标签后的网页文本视图，但可能与你在浏览器中看到的内容不完全相同。

### 断言页面源代码

页面源代码是从服务器返回的原始 HTML。

```csharp
String html_fragment = "Text assertion with a  (tab before), and \n(new line before)!";
Assert.IsTrue(driver.PageSource.Contains(html_fragment));
```

### 断言标签文本

**HTML 源代码：**

```html
NB123454
```

标签（Label）标签常用于网页中包裹一些文本。断言特定文本非常有用。

```csharp
Assert.AreEqual("First Label", driver.FindElement(By.Id("label_1")).Text);
```

### 断言 Span 文本

**HTML 源代码：**

```html
Second Span
```

出于测试目的，span 与 label 相同，只是标签名称不同。

```csharp
Assert.AreEqual("Second Span", driver.FindElement(By.Id("span_2")).Text);
```

### 断言 Div 文本或 HTML

**示例页面：见图 10-2。**

![图 10-2](img/395095_3_En_10_Fig2_HTML.jpg)

HTML div 的截图。文本是“Wise Products”、“TestWise”和“BuildWise”。

图 10-2 包含 HTML div 的示例网页

**HTML 源代码：**

```html
Wise Products

TestWise

BuildWise
```

**测试脚本：**

```csharp
Assert.AreEqual("TestWise", driver.FindElement(By.Id("div_child_1")).Text);
Assert.AreEqual("Wise Products\r\nTestWise\r\nBuildWise", driver.FindElement(By.Id("div_parent")).Text);
```

以下代码检查元素的 HTML 片段：

```
String line_ending_character = "\r\n"; // Windows 系统。Mac 系统使用 "\n"
IWebElement the_element = driver.FindElement(By.Id("div_parent"));
Object html = ((IJavaScriptExecutor)driver).ExecuteScript("return arguments[0].outerHTML;", the_element);
Console.WriteLine("html = " + html);
String expected = "" + line_ending_character
+ "     Wise Products" + line_ending_character
+ "     " + line_ending_character
+ "         TestWise" + line_ending_character
+ "     " + line_ending_character
+ "     " + line_ending_character
+ "         BuildWise" + line_ending_character
+ "     " + line_ending_character
+ "   ";
Assert.AreEqual(expected, html);
```

## 断言表格文本

### HTML 表格

HTML 表格常用于在网页上显示网格数据。

**示例页面：参见图 10-3。**

![](img/395095_3_En_10_Fig3_HTML.jpg)

一个 2 行 2 列表格的截图。第 1 行的数据是大写字母 A 和 B。第 2 行的数据是小写字母 a 和 b。

图 10-3 网页中的示例表格

**HTML 源码：**

```
<table>
  <tr>
    <td>A</td>
    <td>B</td>
  </tr>
  <tr>
    <td>a</td>
    <td>b</td>
  </tr>
</table>
```

**测试脚本：**

```
IWebElement the_element = driver.FindElement(By.Id("alpha_table"));
Assert.AreEqual("A B\r\na b", the_element.Text);
Object html = ((IJavaScriptExecutor)driver).ExecuteScript("return arguments[0].outerHTML;", the_element);
String htmlStr = (String)html;
Assert.IsTrue(htmlStr.Contains("A"));
```

### 断言表格单元格中的文本

如果表格单元格（`td` 标签）具有唯一的 ID，则操作很简单。

```
Assert.AreEqual("A", driver.FindElement(By.Id("cell_1_1")).Text);
```

另一种方法是使用行和列索引（均从 1 开始）来定位表格单元格。

```
Assert.AreEqual("b", driver.FindElement(By.XPath("//table/tbody/tr[2]/td[2]")).Text);
```

### 断言表格行中的文本

```
Assert.AreEqual("A B", driver.FindElement(By.Id("row_1")).Text);
```

## 断言图像是否存在

```
Assert.IsTrue(driver.FindElement(By.Id("next_go")).Displayed);
```

## 断言元素位置和宽度

```
IWebElement image_elem = driver.FindElement(By.Id("next_go"));
Assert.AreEqual(image_elem.Size.Width, 46);
Assert.IsTrue(image_elem.Location.X > 100);
```

## 断言元素 CSS 样式

```
IWebElement elem = driver.FindElement(By.Id("highlighted"));
Assert.AreEqual(elem.GetCssValue("font-size"), "15px");
Assert.AreEqual(elem.GetCssValue("background-color"), "rgba(206, 218, 227, 1)");
```

## 断言网页上的 JS 错误

JavaScript 错误可以在浏览器的控制台中检查，如图 10-4 所示。

![](img/395095_3_En_10_Fig4_HTML.jpg)

Chrome 浏览器控制台的截图。一系列选项被勾选。它们包括：在控制台中分组相似消息、即时求值、从历史记录自动补全、以及评估触发用户激活。底部的一条错误消息显示“无法加载资源”。

图 10-4 Chrome 浏览器控制台中的 JavaScript 错误

以下是使用 Selenium WebDriver 检测 JavaScript 错误的方法：

```
driver.Navigate().GoToUrl("https://agileway.com.au/demo/customer-interview");
ReadOnlyCollection logEntries = driver.Manage().Logs.GetLog(LogType.Browser);
Assert.AreEqual(logEntries.Count, 1);
Console.WriteLine(logEntries.First().ToString());
Assert.IsTrue(logEntries.First().ToString().Contains("Failed to load resource"));
```

以下是验证是否没有 JS 错误的方法：

```
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
ReadOnlyCollection logEntries = driver.Manage().Logs.GetLog(LogType.Browser);
Assert.AreEqual(logEntries.Count, 0);
```

请注意，此功能依赖于浏览器。目前，它仅在 Chrome 上有效。

## 11. 框架

HTML 框架被视为独立的页面，这不是一种良好的网页设计实践。事实上，在 HTML5 中，`<frame>` 标签已被弃用。因此，如今很少有现代网站使用框架。然而，有相当多的网站使用 iFrame。iFrame（内联框架）是嵌入在另一个 HTML 文档中的 HTML 文档（因此是内联的）。你可以将它们视为页面中的页面。

在自动化测试的上下文中，框架和 iFrame 是相同的。在本书中，我们将互换使用术语 *框架* 和 *iFrame*。

### 测试框架

图 11-1 展示了一个相当常见的框架布局：顶部是导航，左侧是菜单，右侧是主要内容。

![](img/395095_3_En_11_Fig1_HTML.jpg)

一幅插图展示了网页的布局，包括顶部的标题区域、左侧的侧边栏以及中间的内容区域。

图 11-1 一个包含三个框架的示例网页。每个彩色部分都是一个框架

**HTML 源码：**

要使用 Selenium 测试框架，首先需要识别框架，通常通过 ID 或 NAME 进行识别，然后切换焦点。后续的测试步骤将在所选框架的上下文中执行。使用 `SwitchTo().DefaultContent()` 可返回包含框架的页面。

```
driver.SwitchTo().Frame("topNav"); // 框架的名称
driver.FindElement(By.LinkText("Menu 2 in top frame")).Click();
// 再次切换前需要先切换回默认内容
driver.SwitchTo().DefaultContent();
driver.SwitchTo().Frame("menu_frame");
driver.FindElement(By.LinkText("Green Page")).Click();
driver.SwitchTo().DefaultContent();
driver.SwitchTo().Frame("content");
driver.FindElement(By.LinkText("Back to original page")).Click();
```

此脚本依次点击了三个框架（顶部、左侧菜单和内容）中的链接。

### 使用 FindElement 查找框架

在上述示例中，您使用了 `SwitchTo().Frame("FRAME ID OR NAME")` 来切换框架。

还有一种更通用的方法：使用 `driver.FindElement(...)` 查找框架元素，然后切换至该元素。

# 测试 IFrame

**示例页面（图 11-2）：**

![](img/395095_3_En_11_Fig2_HTML.jpg)

截图显示了用于输入姓名、用户名和密码的文本框，其后是一个登录按钮。底部有一个用于接受条款和条件的复选框。

图 11-2

示例登录页面，其中用户名和密码字段位于框架内

**HTML 源码：**

此测试脚本在主页面输入文本，在 iFrame 中填写登录表单，并勾选主页面上的复选框：

```csharp
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/iframe.html");
driver.FindElement(By.Name("user")).SendKeys("agileway");
driver.SwitchTo().Frame("Frame1"); // 框架的名称
driver.FindElement(By.Name("username")).SendKeys("tester");
driver.FindElement(By.Name("password")).SendKeys("TestWise");
driver.FindElement(By.Id("loginBtn")).Click();
Assert.IsTrue(driver.PageSource.Contains("Signed in"));
driver.SwitchTo().DefaultContent();
driver.FindElement(By.Id("accept_terms")).Click();
```

测试执行后的网页如图 11-3 所示。

![](img/395095_3_En_11_Fig3_HTML.jpg)

截图显示了顶部用于输入姓名的文本框，其后是显示“Signed in”的文本。用于接受条款和条件的复选框已被勾选。

图 11-3

执行上述测试后的框架登录页面

请注意，iFrame 的内容发生了变化，但主页面内容未变。

## 测试多个 IFrame

一个网页可能包含多个 iFrame。如果是这样，您可以使用框架索引进行切换。

```csharp
driver.SwitchTo().Frame(0);
driver.FindElement(By.Name("username")).SendKeys("agileway");
driver.SwitchTo().DefaultContent();
driver.SwitchTo().Frame(1);
driver.FindElement(By.Id("radio_male")).Click();
```

# 12. 测试 AJAX

AJAX（异步 JavaScript 和 XML）如今广泛应用于网站（Gmail 大量使用 AJAX）。我们先看一个示例；见图 12-1。

![](img/395095_3_En_12_Fig1_HTML.jpg)

截图显示了标题“Pay by credit card”，以及一组详细信息，包括费用、卡类型、持卡人姓名、卡号和有效期，以及一个“Pay now”按钮。

图 12-1

示例支付页面，显示支付进行中

点击“Pay now”按钮后，会显示一个动画加载旋转器，表示支付正在进行中。

![](img/395095_3_En_12_Fig2_HTML.jpg)

截图显示了标题“Pay by credit card”，以及一组详细信息，包括费用、卡类型、持卡人姓名、卡号和有效期，以及一个“Pay now”按钮。底部显示了确认详情。

图 12-2

示例支付页面，支付完成时

服务器处理完请求后，加载旋转器消失，并显示支付确认信息（图 12-2）。

从测试角度来看，一个测试步骤（如点击“Pay now”按钮）会立即完成。然而，网页更新可能会在未知的延迟后发生，这与传统的 Web 请求不同。

测试这类 AJAX 操作有两种常见方法：等待足够长的时间让 AJAX 完成，或者定期检查网页（设置最大超时时间）。

## 暂停特定时长

触发 AJAX 操作（例如，点击链接或按钮）后，您可以在测试脚本中设置一个定时器，等待所有异步更新完成后再执行下一步。

```csharp
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
System.Threading.Thread.Sleep(10000);
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Receipt No:"));
```

`Thread.Sleep(10000)` 表示在点击“Transfer”按钮后暂停 10 秒（10000 毫秒）。10 秒后，测试脚本将检查页面上是否存在 **Receipt No:** 文本。如果文本存在，则测试通过；否则，测试失败。换句话说，如果服务器在 11 秒内完成处理并正确返回结果，此测试执行仍将被标记为失败。

## 显式等待直至超时

显然，等待指定时间并不理想。即使操作提前完成，测试执行仍会继续等待。

与其被动等待，您可以编写测试脚本，等待某个条件满足，或等待达到超时时间。如果 Selenium 能在定义的超时值之前找到元素，代码执行将继续执行下一行代码。

```csharp
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
WebDriverWait wait = new WebDriverWait(driver, TimeSpan.FromSeconds(10));
wait.Until(d => d.FindElement(By.Id("receiptNo")) );
```

## 隐式等待直至超时

隐式等待告诉 Selenium，如果 Web 元素（或元素集）不能立即可用，则在特定时间内轮询查找它们。默认设置为 0。一旦设置，隐式等待将在 WebDriver 对象实例的整个生命周期内生效，直到下次重新设置。

```csharp
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
Assert.IsTrue(driver.FindElement(By.Id("receiptNo")).Text.Length > 0);
// 为后续步骤重置
driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(1);
```

**提示**

简而言之，显式等待是脚本中的一个*步骤*，用于定义在继续执行脚本之前等待某个条件的时间。隐式等待是脚本中的一个*设置*，用于决定查找任何元素/元素集时的等待时间。

我们建议您永远不要使用隐式等待，因为它们可能会引起混淆。

## 流畅等待直至超时

流畅等待与显式等待类似，但您还可以设置轮询间隔。

```csharp
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
WebDriverWait wait = new WebDriverWait(driver, timeout: TimeSpan.FromSeconds(10)) {
PollingInterval = TimeSpan.FromSeconds(1),
};
wait.Until(d => d.FindElement(By.Id("receiptNo")) );
```

## 创建您自己的轮询检查函数

Selenium 中的显式等待和隐式等待可以很好地处理 AJAX 操作。以下是从不同角度提供的另一种基础解决方案：

```
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
int timeout = 10000;
bool completed = false;
DateTime start = DateTime.UtcNow;
System.Exception lastError = null;
while ((DateTime.UtcNow - start).TotalMilliseconds < timeout) {
    try
    {
        // 执行操作
        Assert.IsTrue(driver.FindElement(By.Id("receiptNo")).Text.Length > 0);
        completed = true;
        break;
    }
    catch (System.Exception ex)
    {
        lastError = ex;
    }
    System.Threading.Thread.Sleep(1000); // 轮询间隔
}
if (!completed) { // 如果操作未成功完成，则抛出错误
    throw lastError;
}
```

## 使用可复用函数进行重构

上述测试脚本虽然能工作，但可读性较差。你可以通过将这一通用功能提取到可复用函数 `TryFor` 中来重构它。

```
public void TryFor(int timeout, int pollingInterval, Action action)
{
    bool completed = false;
    DateTime start = DateTime.UtcNow;
    System.Exception lastError = null;
    while ((DateTime.UtcNow - start).TotalMilliseconds < timeout) {
        try
        {
            // 执行操作
            action.Invoke();
            completed = true;
            break;
        }
        catch (System.Exception ex)
        {
            lastError = ex;
        }
        System.Threading.Thread.Sleep(pollingInterval); // 轮询间隔
    }
    if (!completed) { // 如果操作未成功完成，则抛出错误
        throw lastError;
    }
}
```

如果你感到困惑，别担心。这个函数已经包含在示例测试脚本中。如果你遵循本书使用的约定，你只需要知道如何使用它即可。

现在你的测试脚本看起来像这样：

```
[TestMethod]
public void TestPollingFunctionWaitRefactored()
{
    // 包含一个调用 TryFor 的辅助方法
    // ...
    driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
    int timeout = 10000; // 10 秒
    int pollingInterval = 1000; // 每 1 秒轮询一次
    Action action = delegate {
        Assert.IsTrue(driver.FindElement(By.Id("receiptNo")).Text.Length > 0);
    };
    TryFor(timeout, pollingInterval, action);
}
```

好多了，不是吗？使用 `TryFor` 的语法如下：

```
AJAX_OPERATION
Action action = delegate { NEXT_TEST_STATEMENT }
TryFor(TIMEOUT_MS, POLLING_INTERVAL_MS, action);
```

你可以将 `TryFor` 用于各种 AJAX 操作。

## 使用 JQuery 等待 AJAX 调用完成

如果目标应用程序使用 JQuery 进行 Ajax 请求（大多数都是），你可以使用 JavaScript 调用来检查活动的 Ajax 请求。`jQuery.active` 是 JQuery 内部用来跟踪并发 AJAX 请求数量的变量。

1.  驱动控件发起 AJAX 调用。

2.  等待直到 `jQuery.active` 的值为零。

3.  继续执行下一个操作。

等待通常在一个可复用函数中实现。

```
public void TestWaitUsingJQueryActiveFlag()
{
    driver.Navigate().GoToUrl("http://travel.agileway.net");
    // ...
    driver.FindElement(By.XPath("//input[@value='Pay now']")).Click();
    WaitForAjaxComplete(11);
    Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Booking number"));
}
public void WaitForAjaxComplete(int maxSeconds)
{
    bool is_ajax_compete = false;
    for (int i = 1; i <= maxSeconds; i++)
    {
        is_ajax_compete = (bool) ((IJavaScriptExecutor)driver).ExecuteScript("return jQuery.active == 0");
        if (is_ajax_compete)
        {
            return;
        }
        System.Threading.Thread.Sleep(1000);
    }
    throw new Exception("Timed out after " + maxSeconds + " seconds");
}
```

## 13. 文件上传和弹出对话框

在本章中，我们将向你展示如何处理文件上传和弹出对话框。大多数弹出对话框，例如“选择要上传的文件”，是原生窗口，而不是单独的浏览器窗口。这对测试来说可能是一个挑战，因为 Selenium 只能驱动浏览器。如果某个弹出窗口处理不当，测试执行将会停止。

### 文件上传

**示例文件上传对话框：见图 13-1。**

![](img/395095_3_En_13_Fig1_HTML.jpg)

“选择要上传的文件”窗口的截图。它包含文件夹。

图 13-1 示例文件上传对话框

**HTML 源代码：**

**测试脚本：**

不要尝试自动化实际的文件上传对话框，它是一个原生窗口（超出浏览器范围）。相反，只需通过 `SendKeys` 将文件路径设置到 `file` 元素，然后“选择要上传的文件”对话框将被跳过（不显示）。

```
String filePath =  @"c:\work\testdata\logo.png";

driver.FindElement(By.Name("document[file]")).SendKeys(filePath);
```

请记住使用规范路径，而不是像 `c:\work\testdata\..\testdata\logo.png` 这样的路径。

### 使用相对路径上传文件

经验丰富的测试人员会注意到上述测试脚本的问题，并说“硬编码文件路径不是一个好习惯”。这是正确的。通常最好将测试数据文件与测试脚本放在一起，然后使用相对路径来引用它们。这在像 Ruby 这样的脚本语言中非常容易：

```
file_path = File.join(File.dirname(__FILE__), "testdata", "users.csv")

driver.find_element(:name, "document[file]").send_keys(file_path)
```

在 C# 这种编译语言中，一旦代码被编译，“测试脚本文件”就会被替换为“TestClass”。本质上，相对文件路径指的是它与编译后类位置的相对关系。为了确保测试脚本的可靠执行，必须将相关文件包含在构建输出中。这可以通过在构建项目中配置“复制到输出目录”设置来实现。或者，你也可以通过手动（通过构建脚本）将文件复制到指定位置（例如 `{PROJECT}/bin/Debug/net7.0/`）来达到相同的结果。

```csharp
String filePath = Path.Combine(Environment.CurrentDirectory, "users.csv");

Console.WriteLine(filePath);

driver.FindElement(By.Name("document[file]")).SendKeys(filePath);
```

## JavaScript 弹出框

JavaScript 弹出框是使用 JavaScript 创建的，通常用于确认或向用户发出警报。见图 13-2。

![img/395095_3_En_13_Fig2_HTML.jpg](img/395095_3_En_13_Fig2_HTML.jpg)

图 13-2 一个典型的 JavaScript 确认弹出框

在论坛和 Wiki 上有很多关于处理 JavaScript 弹出框的讨论。我们尝试了几种方法。以下是两种稳定的方法。

### 使用 Alert API 处理 JavaScript 弹出框

这是 Selenium WebDriver 中的标准方式：

```csharp
driver.FindElement(By.XPath("//input[contains(@value, 'Buy Now')]")).Click();

IAlert a = driver.SwitchTo().Alert();

if (a.Text.Equals("Are you sure"))

{

    a.Accept();

}

else

{

    a.Dismiss();

}
```

### 使用 JavaScript 处理 JavaScript 弹出框

```csharp
((IJavaScriptExecutor)driver).ExecuteScript("window.confirm = function() {

    return true; }");

((IJavaScriptExecutor)driver).ExecuteScript("window.alert = function() {

    return true; }");

((IJavaScriptExecutor)driver).ExecuteScript("window.prompt = function() {

    return true; }");

driver.FindElement(By.XPath("//input[contains(@value, 'Buy Now')]")).Click();
```

与之前的方法不同，弹出对话框甚至不会显示出来。

## 模态对话框

灵活的 JavaScript 库，例如 Bootstrap Modals^(¹⁵)，取代了现代网站中使用的默认 JavaScript 警报对话框。严格来说，像图 13-3 中的模态对话框并不是一个弹出框。

![img/395095_3_En_13_Fig3_HTML.jpg](img/395095_3_En_13_Fig3_HTML.jpg)

图 13-3 示例 Bootstrap 模态确认对话框

与原始的 JavaScript `alert` 相比，针对模态弹出框编写自动化测试更容易。它就像驱动普通元素一样。

```csharp
driver.FindElement(By.Id("bootbox_popup")).Click();

System.Threading.Thread.Sleep(500);

driver.FindElement(By.XPath("//div[@class='modal-footer']/button[text()='OK']")).Click();
```

## 操作超时

当弹窗未被处理时，它会阻塞测试执行。这在运行大量测试用例时比测试失败更糟糕。对于容易卡住的操作，你可以添加一个带有指定最大时间的超时属性。

```csharp
[TestMethod]

[Timeout(30 * 1000)] // 30 秒

public void TestTimeout()

{

// 此处为操作

}
```

以下是测试用例执行超时时的示例测试输出：

```
Test 'TestTimeout' exceeded execution timeout period.
```

## 弹窗处理方法

还有其他类型的弹窗，例如基本身份验证和安全警告对话框。你如何处理它们？弹窗对话框处理背后的根本困难在于，其中一些对话框是原生窗口，不属于浏览器的一部分，这意味着它们超出了测试库（即 Selenium）的控制范围。

这里有一种处理各种弹窗对话框的通用方法。设置一个监控进程（我们称之为弹窗处理器），等待可能的新弹窗通知。一旦弹窗处理器收到通知，它将尝试使用 Windows 自动化技术（如 Appium 和 WinAppDriver）接收到的数据来处理弹窗对话框。

你的测试脚本如下：

```
// ...

NOTIFY_HANDLER_ABOUT_TO_TRIGGER_A_POPUP_OPERATION

PERFORM_OPERATION_THAT_WILL_SHOW_A_POPUP

ADD_SOME_DELAY

CONTINUE_TO_NEXT_TEST_STEP

// ...
```

这种方法设置起来相当复杂，但确实有效。好消息是，在现代网站上，阻塞式弹窗很少见。你极不可能需要用到它。

## 基本或代理身份验证对话框

图 13-4 显示了一个代理身份验证对话框窗口的示例。

![img/395095_3_En_13_Fig4_HTML.jpg](img/395095_3_En_13_Fig4_HTML.jpg)

图 13-4 典型 Windows 身份验证对话框示例

```csharp
String winTitle = "Windows Security";

String username = "tony";

String password = "password";

NotifyPopupHandlerBasicAuth(winTitle, username, password);

driver.Navigate().GoToUrl("http://testwisely.com:8080/svn");

System.Threading.Thread.Sleep(20000);

driver.FindElement(By.LinkText("tony/")).Click();

public static void NotifyPopupHandlerBasicAuth(String winTitle, String username, String password)

{

String handlerPath = "/basic_authentication/win_title=" + HttpUtility.UrlEncode(winTitle) + "&user=" + username + "&password=" + password;

GetUrlText(handlerPath);

}
```

相同的测试步骤也可应用于代理身份验证对话框。

## 通过在 URL 中嵌入用户名和密码来绕过基本身份验证

身份验证对话框，如图 13-5 所示，可能会给自动化测试带来麻烦。

![img/395095_3_En_13_Fig5_HTML.jpg](img/395095_3_En_13_Fig5_HTML.jpg)

图 13-5 Firefox 身份验证对话框示例

绕过基本或 NTLM（Windows 新技术局域网管理器）对话框的一个非常简单的方法是在 URL 中加上用户名和密码前缀。

```csharp
driver.Navigate().GoToUrl("http://agileway:SUPPORTWISE15@zhimin.com/books/bought-learn-ruby-programming-by-examples");

// 成功进入，看到特权链接

Assert.IsTrue(driver.FindElement(By.LinkText("Download")).Displayed);
```

Internet Explorer 模态对话框
模态对话框，仅在 Internet Explorer 中支持，是一种用户在与主网页交互之前必须处理的对话框（标题中带有“Webpage dialog”后缀）。这被认为是一种不良实践，在现代网站中很少见。然而，一些不幸的测试人员可能不得不处理模态对话框。

**示例页面：见图 13-6。**

![](img/395095_3_En_13_Fig6_HTML.jpg)

截图包含以下对话框：Webpage Dialog。

图 13-6
Internet Explorer 模态对话框示例

**HTML 源代码：**

```html
Show Modal Dialog
```

**测试脚本：**

```csharp
driver.FindElement(By.LinkText("Show Modal Dialog")).Click();

ReadOnlyCollection windowHandles = driver.WindowHandles;

String mainWin = windowHandles[0]; // 第一个是主窗口

String modalWin = windowHandles[windowHandles.Count - 1];

driver.SwitchTo().Window(modalWin);

driver.FindElement(By.Name("user")).SendKeys("in-modal");

driver.SwitchTo().Window(mainWin);

driver.FindElement(By.Name("status")).SendKeys("Done")
```

## 脚注

### 14. 调试测试脚本

调试通常意味着分析和移除代码中的错误。在自动化功能测试的上下文中，调试意味着找出测试步骤未按预期执行的原因，然后修复它。

#### 打印文本以进行调试

```csharp
Console.WriteLine("Now on page: " + driver.Title);

String app_no = driver.FindElement(By.Id("app_id")).Text;

Console.WriteLine("Application number is " + app_no);
```

以下是从命令行执行上述测试的输出：

```
Now on page: Assertion Test Page

Application number is 1234
```

当测试在持续集成（CI）服务器上执行时，输出通常会被捕获并显示。这在调试测试执行时非常有用。

#### 将页面源代码或元素 HTML 写入文件

当你要检查的文本很大时（例如页面源代码），将文本打印到控制台将没有帮助（文本太多）。更好的方法是将输出写入文件，稍后进行检查。通常，写入临时文本文件更好。

```csharp
using (StreamWriter outfile = new StreamWriter(TestHelper.TempDir() + @"\login_page.html"))

{

outfile.Write(driver.PageSource);

}
```

你也可以只转储网页的特定部分：

```csharp
IWebElement the_element = driver.FindElement(By.Id("div_parent"));

String the_element_html = (String)((IJavaScriptExecutor)driver).ExecuteScript("return arguments[0].outerHTML;", the_element);

using (StreamWriter outfile = new StreamWriter(TestHelper.TempDir() + @"\login_parent.xhtml"))

{

outfile.Write(the_element_html);

}
```

#### 截取屏幕截图

在发生错误/失败时截取当前浏览器窗口的屏幕截图是一种很好的调试技术。Selenium 以非常简单的方式支持这一点。

```csharp
Screenshot ss = ((ITakesScreenshot)driver).GetScreenshot();

ss.SaveAsFile(TestHelper.TempDir() + @"\screenshot.png", ScreenshotImageFormat.Png);
```

上述代码有效。但是，当第二次运行时，它会返回错误“文件已存在”。一个简单的解决方法是使用带时间戳的文件名写入文件，如下所示：

```csharp
// 保存到带时间戳的文件，例如 Exception-2014-07-14-0422.png

ITakesScreenshot ssdriver = driver as ITakesScreenshot;

Screenshot screenshot = ssdriver.GetScreenshot();

string timestamp = DateTime.Now.ToString("yyyy-MM-dd-hhmm");

screenshot.SaveAsFile(TestHelper.TempDir() + @"\Exception-" + timestamp + ".png", ScreenshotImageFormat.Png);
```

#### 测试完成后保持浏览器打开

一旦测试执行期间发生错误或失败，测试人员的本能反应是检查两件事：哪个测试语句（通过行号指示）失败了，以及当前网页是什么样子。第一点可以很容易地在测试工具（或命令行输出）中找到。你需要保持浏览器打开，以便在单个测试用例执行完成后查看网页。但是，在运行一组测试时你不希望这样，因为它会影响后续测试用例的执行。

通常，你将关闭浏览器的语句放在 `TestCleanup` 或 `ClassCleanup` 夹具中，如下所示：

```csharp
[ClassCleanup]

public static void AfterAll() {

driver.Quit();

}
```

理想情况下，你希望在运行单个测试用例后保持浏览器打开，而在 IDE 中运行多个测试脚本文件时关闭浏览器。`TestWise`^(¹⁶)，一个用于 Selenium Ruby 的 IDE，具备此功能。这可能是你可以添加到 C# IDE 中的一个扩展功能，或者使用一个标志位自行实现。我们可以告诉你的是，这个功能非常有用。

## 使用调试器调试测试执行

暂停（即停止执行并运行到特定语句）是编程 IDE 中典型的调试功能。

> **注意**
> 关于 Visual Studio 调试器的指南，请参见附录 B。以下内容适用于 Visual Studio Code。

### 启用断点

断点是用于调试目的的停止或暂停点。要设置断点，请将鼠标悬停并点击你想要设置断点的那一行代码左侧的空白区域，如图 14-1 所示。

![图 14-1](img/395095_3_En_14_Fig1_HTML.jpg)
*Visual Studio Code 窗口的截图。断点设置在行左侧的相邻位置。*
**图 14-1**
在 Visual Studio Code 中设置断点

设置完成后，断点所在的语句行会被高亮显示，如图 14-2 所示。

![图 14-2](img/395095_3_En_14_Fig2_HTML.jpg)
*Visual Studio Code 窗口的截图。断点设置在行左侧的相邻位置。*
**图 14-2**
在 Visual Studio Code 中设置的一个断点

你可以设置多个断点。要移除断点，只需再次点击该断点即可。

### 以调试模式执行一个测试用例

要开始调试一个测试用例，请在所选测试用例的代码行内右键单击，然后选择“调试测试”，如图 14-3 所示。

![图 14-3](img/395095_3_En_14_Fig3_HTML.jpg)
*一段代码片段。所选测试用例中的以下文本被高亮显示：调试测试。*
**图 14-3**
在 Visual Studio Code 中以调试模式运行测试的位置

测试执行开始（在调试模式下启动会稍慢一些）。见图 14-4。

![图 14-4](img/395095_3_En_14_Fig4_HTML.jpg)
*两行代码。左侧的箭头符号表示调试器已启动。*
**图 14-4**
以调试模式运行测试。左侧边距的箭头和黄色高亮显示指示调试器当前所在的代码行

一旦测试执行暂停，你就可以检查网页。

### 单步执行测试

要继续执行测试，请单击工具栏上的“单步跳过”按钮，如图 14-5 所示。

![图 14-5](img/395095_3_En_14_Fig5_HTML.jpg)
*Visual Studio Code 窗口工具栏的截图。“单步跳过”按钮被高亮显示。*
**图 14-5**
Visual Studio Code 顶部的“单步跳过”按钮

这将仅执行一条测试语句行。之后，执行将再次进入暂停模式。见图 14-6。

![图 14-6](img/395095_3_En_14_Fig6_HTML.jpg)
*三行代码。执行已暂停。*
**图 14-6**
单步执行到下一行后的 Visual Studio Code

---

## 脚注

15. 测试数据

在测试自动化中准备测试数据是一项重要但经常被忽视的活动。借助 C# 编程的强大功能，测试人员获得了生成或收集测试数据的新能力。

### 动态获取数据

```csharp
// 假设今天是 2014-12-29
String todaysDate = DateTime.Now.ToString("MM/dd/yyyy");
Console.WriteLine("todaysDate = " + todaysDate);
driver.FindElement(By.Name("username")).SendKeys(todaysDate); //=>12/29/2014
```

一种更灵活的方法是编写一些辅助函数来返回常见的日期格式。

```csharp
Today("dd/MM/yyyy"); // => 29/12/2014
Tomorrow("AUS");     // => 30/12/2014
Yesterday("ISO");    // => 2014-12-28

public static String GetDate(String format, int dateDiff)
{
    if (format == null)
    {
        format = "MM/dd/yyyy";
    }
    else if (format.Equals("AUS") || format.Equals("UK"))
    {
        format = "dd/MM/yyyy";
    }
    else if (format.Equals("ISO"))
    {
        format = "yyyy-MM-dd";
    }
    DateTime today = DateTime.Today;
    return today.AddDays(dateDiff).ToString(format);
}

public static String Today(String format)
{
    return GetDate(format, 0);
}

public static String Tomorrow(String format)
{
    return GetDate(format, 1);
}

public static String Yesterday(String format)
{
    return GetDate(format, -1);
}
```

**使用示例：**

```csharp
driver.FindElement(By.Id("date")).Text.Equals(Today("MM/dd/yyyy"));
```

### 获取随机布尔值

布尔值意味着要么是 `true`，要么是 `false`。获取随机的 `true` 或 `false` 听起来可能不那么有趣。我们最初学习时也是这么想的。后来，我们意识到它实际上非常强大，因为我们可以用非确定性的数据填充计算机程序（也包括测试脚本）。

```csharp
public static Boolean GetRandomBoolean()
{
    int random_0_or_1 = new Random().Next(0, 2);
    return random_0_or_1 > 0 ? true : false;
}
```

请注意，在 C# 中，如果你在短时间内连续为每个随机数创建新的随机实例 `new Random()`，你很可能会用相同的值对它们进行种子设定，并导致它们生成相同的随机数。以下语句可能会生成三个相同的值（要么都是 `true`，要么都是 `false`）：

```csharp
GetRandomBoolean();   // true
GetRandomBoolean();   // true
GetRandomBoolean();   // true
```

为了解决这个问题，常见的做法是在类级别初始化一个 `Random` 实例，并始终使用它来生成随机值。

```csharp
static Random _random;

[ClassInitialize]
public static void BeforeAll(TestContext context)
{
    _random = new Random();
}

// ...

public static Boolean GetRandomBoolean()
{
    int random_0_or_1 = _random.Next(0, 2);
    return random_0_or_1 > 0 ? true : false;
}
```

例如，在一个用户注册表单中，你可以编写两个用例：一个用于男性，一个用于女性。使用随机布尔值，你只需一个测试用例就能达到同样的效果。如果该测试用例运行多次，它将覆盖两种场景。

```csharp
String randomGender = GetRandomBoolean() ? "male" : "female";
driver.FindElement(By.XPath("//input[@type='radio' and @name='gender' and @value='" + randomGender + "']")).Click();
```

### 使用时间戳获取随机布尔值

获取非确定性布尔值的另一种方法是利用当前时间戳。如果秒数是偶数，则将其视为“true”，否则视为“false”。这同样有效地使测试变得随机。这种方法有点取巧，但简单且效果良好。

```csharp
int timestamp = DateTime.Now.Second; // 当前时间的秒数 0 - 59
String randomGender = timestamp % 2 == 0 ? "male" : "female";
driver.FindElement(By.XPath("//input[@type='radio' and @name='gender' and @value='" + randomGender + "']")).Click();
```

### 生成一个范围内的数字

```csharp
// 一个范围内的数字
public static int GetRandomNumber(int min, int max)
{
```

return `_random.Next(min, max)`;

}

```

以下测试语句将输入一个介于 16 和 99 之间的随机数字。如果测试运行数百次，对于自动化测试来说完全不是问题。它将覆盖所有允许年龄的驾驶员输入。

```

// 返回一个介于 16 和 99 之间的数字

`driver.FindElement(By.Name("drivers_age")).SendKeys("" + GetRandomNumber(16, 99))`;

```

获取随机字符

```

public static char `GetRandomChar`()

{

int num = `_random.Next(0, 26)`; // 零到二十五

char let = (char)('A' + num);

return let;

}

```

获取固定长度的随机字符串

```

public static String `GetRandomString`(int length)

{

StringBuilder sb = new StringBuilder();

for (int i = 0; i < length; i++)

{

sb.Append(`GetRandomChar`());

}

return sb.ToString();

}

[TestMethod]

public void `GestRandomStringForTextField`() throws Exception {

// ...

`driver.FindElement(By.Name("password")).SendKeys(GetRandomString(8))`;

}

```

通过创建一些实用函数（你可以在源项目中找到），你可以获得相当可读的测试脚本，如下所示：

```

`GetRandomString(7)`; // 示例："dolorem"

`GetRandomWords(5)`;  // 示例："sit doloremque consequatur accusantium aut"

`GetRandomSentences(3)`;

`GetParagraphs(2)`;

```

从集合中获取随机字符串

```

public static String `GetRandomStringIn`(String[] array)

{

return array[`GetRandomNumber(0, array.Length - 1)`];

}

//...

[TestMethod]

public void `TestRandomStringInCollection`()

{

`driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/text_field.html")`;

// 这些字符串之一

String[] allowableStrings = new String[] { "Yes", "No", "Maybe" };

`driver.FindElement(By.Name("username")).SendKeys(GetRandomStringIn(allowableStrings))`;

}

```

我们在测试脚本中经常使用这个功能。

生成固定大小的测试文件

在测试文件上传时，测试人员经常尝试不同大小的测试文件。在仓库中检入几个巨大的预创建文件并非最佳做法。以下语句会即时生成一个精确大小的测试文件：

```

String outputFilePath = `TestHelper.TempDir()` + @"\2MB.txt";

`File.WriteAllBytes( outputFilePath,  new byte[1024 * 1024 * 2])`;

```

从数据库中检索数据

获取准确测试数据的最终方法是从数据库中检索。对于许多软件项目，这可能不可行。但对于那些可行的项目，这提供了获取高质量测试数据的终极灵活性。

以下测试脚本用于将最年长（按年龄）用户的登录名输入到网页上的文本字段中。为了获取系统中这个最年长的用户，我们使用 SQL 直接查询一个 SQlite3 数据库（你的数据库可能不同，但概念相同），使用的是 `System.Data.SQLite`^(¹⁷)。

提示

在 VS Code 中，使用 NuGet 包管理器添加 `System.Data.SQLite` 版本 1.0.118 包。

```

//...

using System.Data.SQLite;

String oldestUserLogin = null;

SQLiteConnection connection = null;

try {

// 将测试数据从 testdata/folder 复制到输出文件夹

// String sourceFile =  Path.Combine(TestHelper.ScriptDir() + @"..\testdata\sample.db");

String dbFile = Path.Combine(Environment.CurrentDirectory, "sample.db");

connection = new SQLiteConnection("Data Source=" + dbFile + ";Version=3");

connection.Open();

String sql = "select login from users order by age desc";

SQLiteCommand command = new SQLiteCommand(sql, connection);

SQLiteDataReader reader = command.ExecuteReader();

while (reader.Read())  {    // 读取结果集

oldestUserLogin = (String) reader["login"];

break;

}

}

catch (Exception e) {

// 可能意味着未找到数据库文件

Console.WriteLine(e.Message);

}

finally {

try  {

if (connection != null) {

connection.Close();

}

}

catch (Exception e)  {  // 连接关闭失败。

Console.WriteLine(e);

}

}

Console.WriteLine(" => "+ oldestUserLogin );

`driver.FindElement(By.Id("user")).SendKeys(oldestUserLogin)`;

```

脚注

16. 浏览器配置文件与功能

Selenium 可以启动带有各种配置文件偏好的浏览器实例，这非常有用。显然，某些偏好设置是特定于浏览器的，因此你可能需要花些时间探索。本章将介绍一些常见用法。

获取浏览器类型和版本

检测你的浏览器类型和版本对于为不同浏览器编写自定义测试脚本非常有用。

```

driver = new FirefoxDriver();

ICapabilities caps = ((OpenQA.Selenium.WebDriver)driver).Capabilities;

String browserName = caps.GetCapability("browserName").ToString();

String browserVersion = caps.GetCapability("browserVersion").ToString();

Assert.AreEqual("firefox", browserName);

Console.WriteLine("browserVersion = " + browserVersion); // 111.0.1

driver.Quit();

driver = new ChromeDriver();

caps = ((OpenQA.Selenium.WebDriver)driver).Capabilities;

browserName = caps.GetCapability("browserName").ToString();

browserVersion = caps.GetCapability("browserVersion").ToString();

Assert.AreEqual("chrome", browserName);

Console.WriteLine("browserVersion = " + browserVersion); // 115.0.5790.114

driver.Quit();

```

# 设置页面加载策略

Selenium 允许你配置在执行下一个命令之前需要加载多少页面内容。

可用的三种策略是：

1.  `Normal`（*默认*）等待所有资源加载完成。
2.  `Eager` 等待 DOM 访问（某些元素如图像可能尚未就绪）。
3.  `None` 表示不等待；下一个命令立即开始。

对于几乎所有情况，默认策略就足够了。但是，如果你的应用程序加载 JavaScript/CSS/图像需要很长时间，你可以考虑更改页面加载策略，例如使用 `None`，以加快速度。但请注意，如果所需的元素尚未加载，这可能导致测试失败。

**注意**

如果你的应用程序使用 JavaScript 加载内容，上述加载策略可能不够。“页面加载完成”是基于 `document.readyState` 的。如果你的应用程序使用 JavaScript 动态加载内容，`readyState` 可能过早地报告“完成”。

```csharp
var chromeOptions = new ChromeOptions();
chromeOptions.PageLoadStrategy = PageLoadStrategy.Normal;
// 或 PageLoadStrategy.Eager 或 PageLoadStrategy.None
IWebDriver driver = new ChromeDriver(chromeOptions);
```

# 为浏览器设置 HTTP 代理

以下是为 Firefox 浏览器设置 HTTP 代理服务器的示例：

```csharp
FirefoxOptions capabilities = new FirefoxOptions();
FirefoxProfile firefoxProfile = new FirefoxProfile();
firefoxProfile.SetPreference("network.proxy.type", 1);
// 参见 http://kb.mozillazine.org/Network.proxy.type
firefoxProfile.SetPreference("network.proxy.http", "myproxy.com");
firefoxProfile.SetPreference("network.proxy.http_port", 3128);
capabilities.Profile = firefoxProfile;
driver = new FirefoxDriver(capabilities);
driver.Navigate().GoToUrl("http://itest2.com/svn-demo/");
```

# 在 Chrome 中验证文件下载

为了高效验证文件是否已下载，你需要：

*   将文件保存到特定文件夹。
*   避免出现“打开或保存文件”对话框。

```csharp
String myDownloadFolder = @"c:\temp\";
var options = new ChromeOptions();
options.AddUserProfilePreference("download.default_directory", myDownloadFolder);
driver = new ChromeDriver(options);
driver.Navigate().GoToUrl("http://zhimin.com/books/pwta");
driver.FindElement(By.LinkText("Download")).Click();
System.Threading.Thread.Sleep(10000); // 等待 10 秒下载
Assert.IsTrue(File.Exists(@"c:\temp\selenium-recipes-in-ruby-sample.pdf"));
```

# 在 Firefox 中验证文件下载

```csharp
String myDownloadFolder = @"c:\temp\";
FirefoxOptions options = new FirefoxOptions();
options.SetPreference("browser.download.folderList", 2);
options.SetPreference("browser.download.dir", myDownloadFolder);
options.SetPreference("browser.helperApps.neverAsk.saveToDisk", "application/pdf");
// 禁用 Firefox 内置的 PDF 查看器
options.SetPreference("pdfjs.disabled", true);
driver = new FirefoxDriver(options);
driver.Navigate().GoToUrl("http://zhimin.com/books/selenium-recipes");
driver.FindElement(By.LinkText("Download")).Click();
System.Threading.Thread.Sleep(10000); // 等待 10 秒下载完成
Assert.IsTrue(File.Exists(@"c:\temp\selenium-recipes-in-ruby-sample.pdf"));
```

# 使用 Firefox 的 AutoAuth 插件绕过基本认证

另一种复杂但相当实用的绕过基本认证的方法是使用浏览器扩展。以 Firefox 为例，Auto Login^(¹⁸) 会将记住的密码提交到 HTTP 认证对话框。

默认情况下，Selenium 会使用空配置文件启动 Firefox，这意味着没有记住的密码或扩展。你可以指示 Selenium 使用现有配置文件启动 Firefox。

1.  使用专用配置文件启动 Firefox。

在 Firefox 中访问 `about:profiles`，或运行以下命令（在 Windows 命令行中运行）：

![img/395095_3_En_16_Fig1_HTML.jpg](img/395095_3_En_16_Fig1_HTML.jpg)

Firefox 用户配置文件对话框的截图显示了创建、重命名和删除配置文件的选项。它突出显示了右侧的测试配置文件。底部有退出和启动 Firefox 的按钮。

图 16-1 在 Firefox 中创建用户配置文件

2.  创建一个配置文件（我们将其命名为“testing”），并使用此配置文件启动 Firefox。参见图 16-1。

```cmd
"C:\Program Files (x86)\Mozilla Firefox\firefox.exe" -p
```

![img/395095_3_En_16_Fig2_HTML.jpg](img/395095_3_En_16_Fig2_HTML.jpg)

对话框截图显示顶部有一段文字，内容为“仅安装您信任的作者提供的附加组件”。底部显示了要安装的项目，其后是“取消”和“立即安装”按钮。

图 16-2 AutoAuth 安装窗口

3.  安装 AutoAuth 插件。

一个简单的方法是将文件 `autoauth-3.1.1.xpi`（包含在测试项目中）拖拽到 Firefox 窗口中。参见图 16-2。

![img/395095_3_En_16_Fig3_HTML.jpg](img/395095_3_En_16_Fig3_HTML.jpg)

对话框截图显示了一段文字，询问用户是否要记住 i test 2 网站上的密码。底部标有“记住密码”按钮。

图 16-3 输入凭据并点击“记住密码”

4.  访问需要认证的网站。手动输入用户名和密码。点击“记住密码”选项。参见图 16-3。

现在准备工作已完成（且只需完成一次）。

```csharp
// 前提条件：密码已保存在 'testing' 配置文件中。
FirefoxProfile firefoxProfile = new FirefoxProfile(Environment.ExpandEnvironmentVariables("%APPDATA%") + @"\Mozilla\Firefox\Profiles\4pzuakwc.testing");
driver = new FirefoxDriver(firefoxProfile);
((FirefoxDriver) driver).InstallAddOnFromFile(TestHelper.ScriptDir() + @"\autoauth-3.1.1.xpi"); // 在 Selenium 4.0+ 中添加
driver.Navigate().GoToUrl("http://zhimin.com/books/bought-learn-ruby-programming-by-examples");
// 成功进入，查看特权链接
Assert.IsTrue(driver.FindElement(By.LinkText("Download")).Displayed);
driver.Quit();
```

硬编码的配置文件路径`8yggbtss.testing`并不理想，因为在另一台机器上运行时测试脚本会失败。以下代码解决了这个问题：

```csharp
// Firefox 配置文件文件夹有一个随机前缀，例如 "8yggbtss.testing"

// 此方法返回给定配置文件名称（例如 "testing"）的文件路径

public static String GetFirefoxProfileFolderByName(String name)

{

string pathToCurrentUserProfiles = Environment.ExpandEnvironmentVariables("%APPDATA%") + @"\Mozilla\Firefox\Profiles"; // 配置文件路径

string[] pathsToProfiles = Directory.GetDirectories(pathToCurrentUserProfiles, "*.*", SearchOption.TopDirectoryOnly);

foreach (var folder in pathsToProfiles)   {

if (folder.EndsWith(name))    {

return folder;

}

}

return null;

}

// 在你的测试中

FirefoxProfile firefoxProfile = new FirefoxProfile(GetFirefoxProfileFolderByName("testing"));
```

## 管理 Cookies

```csharp
driver.Navigate().GoToUrl("http://travel.agileway.net");

driver.Manage().Cookies.AddCookie(new Cookie("foo", "bar"));

var allCookies = driver.Manage().Cookies.AllCookies;

Cookie retrieved = driver.Manage().Cookies.GetCookieNamed("foo");

Assert.AreEqual("bar", retrieved.Value);
```

## 使用 Chrome 进行无头浏览器测试

无头浏览器是一种没有图形用户界面的网络浏览器。无头浏览器测试的主要优势在于性能。在为 Web 应用执行自动化端到端测试时，你可以像对待普通浏览器一样对待无头浏览器。

主流浏览器（如 Firefox 和 Chrome）现在都支持无头模式。以下是在 Chrome 无头模式下运行 Selenium 测试的方法：

```csharp
var chromeOptions = new ChromeOptions();

chromeOptions.AddArguments("headless");

driver = new ChromeDriver(chromeOptions);

driver.Navigate().GoToUrl("http://travel.agileway.net");

driver.FindElement(By.Id("username")).SendKeys("agileway");

// 脚本步骤在此...

Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Signed in!"));
```

如果你的目标应用相对稳定且不重度使用 JavaScript，选择无头模式是实现更快测试执行的合适选择。

坦率地说，我们并不推崇无头浏览器测试，原因如下：

*   在 Chrome v112 之前，它并非 100% 真实的浏览器。

*   当测试失败时，你需要检查网页，但在无头浏览器测试中无法做到这一点。我们遇到过不止一次这样的情况：测试在普通模式下通过，但在无头模式下却失败了！

*   为了获得更快的执行时间，我们更倾向于将测试分发到多个构建代理上并行运行，作为持续测试流程的一部分。这样，我们不仅能获得更快的执行时间（投入更多机器），还能获得有用的功能，例如快速反馈、在另一个构建代理上重新运行失败的测试、按优先级动态排序执行等，而且这一切都在真实浏览器中进行。

*   通过随意观察浏览器窗口中的测试执行，我们能在过程中发现一些错误。

## 测试响应式网站

现代网站采用响应式设计，以适应不同设备（如 iPad 和智能手机）的各种屏幕分辨率。Bootstrap 是一个非常流行的响应式框架。如何验证你网站的响应式能力？这是一个大问题。这取决于你想测试什么。一个快速的答案是使用 WebDriver 的 `driver.Manage().Window.Size` 将浏览器设置为目标分辨率，然后执行测试。

以下示例验证了文本框宽度在从台式电脑切换到 iPad 时是否发生变化（基本上，是验证响应式功能是否正常工作）：

```csharp
driver.Manage().Window.Size = new System.Drawing.Size(1024, 768); // 台式电脑

driver.Url = "https://support.agileway.net"; // 默认

int widthDesktop = driver.FindElement(By.Name("email")).Size.Width;

driver.Manage().Window.Size = new System.Drawing.Size(768, 1024); // iPad

int widthIPad = driver.FindElement(By.Name("email")).Size.Width;

Console.WriteLine(widthIPad);

Assert.IsTrue(widthDesktop < widthIPad); // 358 vs 960
```

## 脚注

17. 高级用户交互

Selenium WebDriver 中的高级用户交互 API 提供了一种设置和执行复杂用户交互的方法，特别是那些将一系列键盘和鼠标操作组合并发送到浏览器的交互。

**鼠标交互：**

*   `Click()`

*   `ClickAndHold()`

*   `ContextClick()`

*   `DoubleClick()`

*   `DragAndDrop()`

*   `DragAndDropToOffset()`

*   `MoveByOffset()`

*   `MoveToElement()`

*   `Release()`

**键盘交互：**

*   `KeyDown()`

*   `KeyUp()`

*   `SendKeys()`

**用法：**

```csharp
new Actions(driver). + 一个或多个上述操作 + .Perform();
```

**Actions** 命名空间：

```csharp
using OpenQA.Selenium.Interactions;
```

查看 Actions API^(¹⁹) 了解更多信息。

### 双击控件

```csharp
IWebElement elem = driver.FindElement(By.Id("quickfill"));

Actions builder = new Actions(driver);

builder.DoubleClick(elem).Perform();
```

### 将鼠标移动到控件上（鼠标悬停）

```csharp
IWebElement elem = driver.FindElement(By.Id("email"));

Actions builder = new Actions(driver);

builder.MoveToElement(elem).Perform();
```

### 点击并按住（选择多个项目）

以下测试语句通过点击并按住来选择网格中的三个控件（见图 17-1）：

![](img/395095_3_En_17_Fig1_HTML.jpg)

一张截图显示了一个包含 5 个项目的列表，其中项目 1、2 和 3 被高亮显示。

图 17-1
点击并按住以选择多个元素

```csharp
driver.Navigate().GoToUrl("http://jqueryui.com/selectable");

driver.FindElement(By.LinkText("Display as grid")).Click();

System.Threading.Thread.Sleep(500);

driver.SwitchTo().Frame(0);

ReadOnlyCollection listItems = driver.FindElements(By.XPath("//ol[@id='selectable']/li"));

Actions builder = new Actions(driver);

builder.ClickAndHold(listItems[1])

.ClickAndHold(listItems[3])

.Click()
```

.Perform();

`driver.SwitchTo().DefaultContent();`

## 上下文点击（右键点击控件）

在早期版本的 Firefox 浏览器中，鼠标右键点击后，你可以使用 Selenium 脚本通过 `SendKeys(Keys.DOWN)` 导航到上下文菜单中的链接（例如“后退”和“前进”）。然而，由于在较新版本中上下文菜单已转变为原生窗口，这种方法已不再适用。

某些 Web 应用（通常是企业级应用）会集成自定义的上下文菜单。你可以按如下方式与这些菜单项进行交互：

```csharp
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/context-menu/index.html");

System.Threading.Thread.Sleep(500);

IWebElement elem = driver.FindElement(By.TagName("body"));

// 以下操作会失败，因为上下文菜单尚未出现

// driver.FindElement(By.LinkText("WhenWise")).Click();

Actions builder = new Actions(driver);

builder.ContextClick(elem).Perform();

System.Threading.Thread.Sleep(500);

driver.FindElement(By.LinkText("WhenWise")).Click();
```

## 拖放

拖放功能在新网站中越来越常见。在 Selenium 中，测试此功能在很大程度上是可以实现的。我们说“在很大程度上”是指可以实现相同的最终结果，但并非“鼠标拖拽”这个动作本身。对于图 17-2 中的示例页面：

![img/395095_3_En_17_Fig2_HTML.jpg](img/395095_3_En_17_Fig2_HTML.jpg)

一张示意图显示了三个方块，分别标记为项目 1、项目 2、项目 3 和垃圾桶。一个箭头从项目 1 指向垃圾桶。

**图 17-2 拖放前的状态**

以下测试脚本将把项目 1 *拖放* 到垃圾桶中：

```csharp
// 此方法在 Chrome 上运行正常，在 Firefox 上出错，在 IE 上无效果

driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/drag_n_drop.html"));

IWebElement dragFrom = driver.FindElement(By.Id("item_1"));

IWebElement target = driver.FindElement(By.Id("trash"));

Actions builder = new Actions(driver);

IAction dragAndDrop = builder.ClickAndHold(dragFrom)

.MoveToElement(target)

.Release(target).Build();

dragAndDrop.Perform();
```

图 17-3 显示了测试执行后的页面。

![img/395095_3_En_17_Fig3_HTML.jpg](img/395095_3_En_17_Fig3_HTML.jpg)

一张示意图显示了三个方块，分别标记为项目 1、项目 2 和项目 3。项目 1 位于顶部，而项目 2 和 3 位于底部。

**图 17-3 测试之后**

## 拖动滑块

滑块（JQuery UI 库的一部分）为用户提供了一种直观的方式来调整数值（通常在设置页面中）。见图 17-4。

![img/395095_3_En_17_Fig4_HTML.jpg](img/395095_3_En_17_Fig4_HTML.jpg)

一张示意图显示了三个方块，分别标记为项目 1、项目 2 和项目 3。一个箭头从项目 1 指向垃圾桶。

**图 17-4 拖动前的滑块**

以下测试模拟了将滑块向右拖动：

```csharp
// 此方法在 Firefox 上尚无法工作

Assert.AreEqual("15%", driver.FindElement(By.Id("pass_rate")).Text);

IWebElement elem = driver.FindElement(By.Id("pass-rate-slider"));

Actions move = new Actions(driver);

move.DragAndDropToOffset(elem, 30, 0).Perform();

Assert.AreNotEqual("15%", driver.FindElement(By.Id("pass_rate")).Text);
```

关于 `DragAndDropToOffset()` 的更多信息可在 Selenium Actions .NET API 中找到^(²⁰)。图 17-5 是测试执行后的截图。

![img/395095_3_En_17_Fig5_HTML.jpg](img/395095_3_En_17_Fig5_HTML.jpg)

一张滑块条的截图，显示状态为 50%。

**图 17-5 拖动后的滑块**

请注意，执行上述测试后的数值（百分比）并不总是 50%（我们偶尔会看到 49%）。

## 发送按键序列（全选并删除）

此代码模拟键盘快捷键 `Control + A` 后跟一个 `backspace`：

```csharp
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/text_field.html");

driver.FindElement(By.Id("comments")).SendKeys("Multiple Line\r\n Text");

IWebElement elem = driver.FindElement(By.Id("comments"));

Actions builder = new Actions(driver);

builder.Click(elem)

.KeyDown(Keys.Control)

.SendKeys("a")

.KeyUp(Keys.Control)

.Perform();

// 这与点击元素不同，按键直接发送到浏览器

builder = new Actions(driver);

builder.SendKeys(Keys.Backspace).Perform();
```

请注意，最后一个测试语句与 `Element.SendKeys()` 不同。由 `Actions.SendKeys()` 触发的按键被发送到活动的浏览器窗口，而不是特定的元素。

## 脚注

18. HTML5 和 JavaScript

Web 技术正在不断发展。HTML5 包含许多新功能，用于构建更动态的 Web 应用程序和界面。此外，随着 JavaScript 的广泛使用（得益于流行的 JavaScript 库，如 JQuery），如今的网站变得更加动态。本章将展示一些 Selenium 示例，用于测试 HTML5 元素和交互式操作。请注意，某些测试仅适用于特定浏览器（Chrome 是最佳选择），因为某些 HTML5 功能尚未在所有浏览器中得到完全支持。

### HTML5 电子邮件类型字段

让我们从一个简单的开始。电子邮件类型字段用于应包含电子邮件地址的输入字段。从测试的角度来看，您可以像对待普通文本字段一样对待它。请参阅图 18-1。

![img/395095_3_En_18_Fig1_HTML.jpg](img/395095_3_En_18_Fig1_HTML.jpg)

一张截图显示了标题“电子邮件字段”及其下方的文本框。文本框中包含标签“Jam”。

**图 18-1 HTML5 电子邮件字段**

**HTML 源代码：**

```html
<!-- HTML 源代码内容 -->
```

**测试脚本：**

```csharp
driver.FindElement(By.Id("email")).SendKeys("test@wisely.com");
```

### HTML5 时间字段

HTML5 时间字段要复杂得多，如图 18-2 所示。

![img/395095_3_En_18_Fig2_HTML.jpg](img/395095_3_En_18_Fig2_HTML.jpg)

一张截图显示了标题“时间”，后面跟着一个指示时间为“8 17 A M”的框。

**图 18-2 HTML5 时间字段**

**HTML 源代码：**

```html
<!-- HTML 源代码内容 -->
```

以下测试脚本执行以下任务：

1.  确保焦点不在该时间字段控件上
2.  点击并聚焦时间字段
3.  清除现有时间
4.  输入新时间

```csharp
driver.FindElement(By.Id("start_time_1")).SendKeys("12:05AM");

// 聚焦到另一个元素...

driver.FindElement(By.Id("home_link")).SendKeys("");

System.Threading.Thread.Sleep(500);

// 现在返回修改它

driver.FindElement(By.Id("start_time_1")).Click();

// [:delete, :left, :delete, :left, :delete]

driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Delete);
```


driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Left);

driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Delete);

driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Left);

driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Delete);

driver.FindElement(By.Id("start_time_1")).SendKeys("08");

System.Threading.Thread.Sleep(300);

driver.FindElement(By.Id("start_time_1")).SendKeys("27");

System.Threading.Thread.Sleep(300);

driver.FindElement(By.Id("start_time_1")).SendKeys("AM");

```

## 调用 onclick JavaScript 事件

当用户点击文本字段控件时，提示文本（`最多 20 个字符`）会在以下示例中显示。请参阅图 18-3。

![img/395095_3_En_18_Fig3_HTML.jpg](img/395095_3_En_18_Fig3_HTML.jpg)

一张截图显示了一个带有闪烁光标的文本框。
右侧的文字显示“最多 20 个字符”。

图 18-3
JavaScript onclick 工具提示文本

### 示例页面

**HTML 源代码：**

```html
最多 20 个字符
```

当您在 Selenium 中使用普通的 `SendKeys()` 时，它可以正常输入文本，但不会显示提示文本。

```csharp
driver.FindElement(By.Name("person_name")).SendKeys("Wise Tester");
```

您可以简单地调用元素的 `Click` 方法来实现这一点。

```csharp
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/select_list.html");

driver.FindElement(By.Name("person_name")).Clear();

driver.FindElement(By.Name("person_name")).SendKeys("Wise Tester");

driver.FindElement(By.Name("person_name")).Click();

driver.FindElement(By.Id("tip")).Text.Equals("最多 20 个字符");
```

## 调用 JavaScript 事件，例如 OnChange

调用 `OnXXXX` 事件的通用方法是执行 JavaScript。以下是一个在文本框上调用 `OnChange` 事件的示例。

```csharp
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/select_list.html");

driver.FindElement(By.Id("person_name_textbox")).Clear();

driver.FindElement(By.Id("person_name_textbox")).SendKeys("Wise Tester too");

((IJavaScriptExecutor) driver).ExecuteScript("$('#person_name_textbox').trigger('change')");

Assert.IsTrue(driver.FindElement(By.Id("person_name_label")).Text.Equals("Wise Tester too"));
```

## 滚动到页面底部

调用 JavaScript API。

```javascript
String js = "window.scrollTo(0, document.body.scrollHeight);";

((IJavaScriptExecutor)driver).ExecuteScript(js);
```

或者发送键盘命令 `Ctrl+End`。

```csharp
driver.FindElement(By.TagName("body")).SendKeys(Keys.Control + Keys.End);
```

## Chosen - 标准选择框

Chosen 是一个流行的 JQuery 插件，它使长选择列表更加用户友好。它将标准的 HTML 选择列表框转换为图 18-4 中所示的样子。

![img/395095_3_En_18_Fig4_HTML.jpg](img/395095_3_En_18_Fig4_HTML.jpg)

一张下拉菜单的截图显示了一个用于输入国家名称的搜索栏，底部是一个国家列表。

图 18-4
Chosen 选择列表

**HTML 源代码：**

```html
United States

United Kingdom

Australia
```

除了 `chosen-select` 类之外，HTML 源代码与标准选择列表看起来没有太大区别。通过使用该类作为标识，页面中包含的 JavaScript 会生成以下 HTML 片段（位于 `select` 元素下方）：

**生成的 HTML 源代码：**

```html
Choose a Country...

United States

United Kingdom

Australia
```

请注意，此动态生成的 HTML 片段无法通过“查看页面源代码”看到。您需要启用检查工具（通常右键单击页面，然后选择“检查元素”）才能看到它。

在测试之前，您需要了解如何使用它。

*   点击“Choose a Country”选项。

*   选择一个选项。

这与标准选择列表没有区别。没错。您需要首先了解 Chosen 如何模拟标准选择列表。在 Chosen 中，点击“Choose a Country”就是点击一个带有 `chosen-single` 类的超链接，该链接位于 ID 为 `chosen_single_chosen` 的 `div` 下（该 ID 是 `select` 元素中设置的任何 ID，后跟 `_chosen`）；选择一个选项就是点击一个带有 `active-result` 类的列表项（标签：'`li`'）。有了这些知识，再加上 Selenium 中的 XPath，您就可以使用以下测试脚本驱动 Chosen 标准选择框：

```csharp
System.Threading.Thread.Sleep(2000);  // 等待足够时间加载 JS

driver.FindElement(By.XPath("//div[@id='chosen_single_chosen']//a[contains(@class,'chosen-single')]")).Click();

ReadOnlyCollection available_items = driver.FindElements(By.XPath("//div[@id='chosen_single_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));

foreach (IWebElement item in available_items)

{

    if (item.Text.Equals("Australia")) {

        item.Click();

        break;

    }

}

System.Threading.Thread.Sleep(1000);

driver.FindElement(By.XPath("//div[@id='chosen_single_chosen']//a[contains(@class,'chosen-single')]")).Click();

available_items = driver.FindElements(By.XPath("//div[@id='chosen_single_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));

foreach (IWebElement item in available_items)

{

    if (item.Text.Equals("United States")) {

        item.Click();

        break;

    }

}
```

Chosen 的一个简洁特性是允许用户搜索选项列表。以下是在 Selenium 中实现此功能的方法：

```csharp
System.Threading.Thread.Sleep(1000);

driver.FindElement(By.XPath("//div[@id='chosen_single_chosen']//a[contains(@class,'chosen-single')]")).Click();
```

IWebElement searchTextField = driver.FindElement(By.XPath("//div[@id='chosen_single_chosen']//div[@class='chosen-drop']//div[contains(@class,'chosen-search')]/input"));

searchTextField.SendKeys("United King");

System.Threading.Thread.Sleep(500); // 等待筛选完成

// 选择第一个筛选出的选项

searchTextField.SendKeys(Keys.Enter);

```

## Chosen - 多选

Chosen^(²¹) 也支持多选。参见图 18-5。

![Chosen 多选列表](img/395095_3_En_18_Fig5_HTML.jpg)

截图显示了一个搜索栏，其中包含澳大利亚和美国的名称。英国名称在底部高亮显示。

图 18-5 Chosen 多选列表

**HTML 源代码：**

```
United States
United Kingdom
Australia
```

同样，与标准多选列表相比，HTML 中唯一的区别是类名 `chosen-select`。

**生成的 HTML 源代码：**

```
Australia
United States
United States
United Kingdom
Australia
```

细心的读者会发现，生成的 HTML 片段与标准（单选）选择框有很大不同。这是因为使用方式不同。驱动控件的概念是相同的。我们把作业留给你，只展示测试脚本。

```
System.Threading.Thread.Sleep(2000);  // 等待足够时间加载 JS
driver.FindElement(By.XPath("//div[@id='chosen_multiple_chosen']//li[@class='search-field']/input")).Click();
ReadOnlyCollection available_items = driver.FindElements(By.XPath("//div[@id='chosen_multiple_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
foreach (IWebElement item in available_items) {
    if (item.Text.Equals("Australia")) {
        item.Click();
        break;
    }
}
System.Threading.Thread.Sleep(1000);
// 选择另一个
driver.FindElement(By.XPath("//div[@id='chosen_multiple_chosen']//li[@class='search-field']/input")).Click();
available_items = driver.FindElements(By.XPath("//div[@id='chosen_multiple_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
foreach (IWebElement item in available_items) {
    if (item.Text.Equals("United Kingdom")) {
        item.Click();
        break;
    }
}
```

要取消选择一个选项，请点击右侧的小 x。实际上，最好先清除所有选择，然后再选择所需的选项。

```
System.Threading.Thread.Sleep(500);
// 清除所有选择
ReadOnlyCollection closeButtons = driver.FindElements(By.XPath("//div[@id='chosen_multiple_chosen']//ul[@class='chosen-choices']/li[contains(@class,'search-choice')]/a[contains(@class,'search-choice-close')]"));
foreach (IWebElement item in closeButtons) {
    item.Click();
}
// 清除后选择特定选项
driver.FindElement(By.XPath("//div[@id='chosen_multiple_chosen']//li[@class='search-field']/input")).Click();
available_items = driver.FindElements(By.XPath("//div[@id='chosen_multiple_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
foreach (IWebElement item in available_items)
{
    if (item.Text.Equals("United States"))
    {
        item.Click();
        break;
    }
}
```

有些人可能会说测试脚本相当复杂。这是个好想法。如果你的许多测试步骤都这样编写，维护起来会相当困难。一种常见的方法是将它们提取为可重用的函数，如下所示：

```
public void ClearChosen(String elemId) {
    System.Threading.Thread.Sleep(500);
    ReadOnlyCollection closeButtons = driver.FindElements(By.XPath("//div[@id='" + elemId + "']//ul[@class='chosen-choices']/li[contains(@class,'search-choice')]/a[contains(@class,'search-choice-close')]"));
    foreach (IWebElement closeButton in closeButtons)
    {
        closeButton.Click();
    }
}

public void SelectChosenByLabel(String elemId, String label) {
    driver.FindElement(By.XPath("//div[@id='" + elemId + "']//li[@class='search-field']/input")).Click();
    ReadOnlyCollection availableItems = driver.FindElements(By.XPath("//div[@id='" + elemId + "']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
    foreach (IWebElement item in availableItems)
    {
        if (item.Text.Equals(label)) {
            item.Click();
            break;
        }
    }
}

[TestMethod]
public void TestChosenMultipleCallingMethods()
{
    driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/chosen/index.html"));
    // ... 导航到包含 chosen 选择列表的页面
    ClearChosen("chosen_multiple_chosen");
    selectChosenByLabel("chosen_multiple_chosen", "United States");
    selectChosenByLabel("chosen_multiple_chosen", "Australia");
}
```

你可以从 Zhimin 的著作 *Practical Web Test Automation*^(²²) 中找到更多编写可维护测试的技巧。

## AngularJS 网页

AngularJS 是一个流行的客户端 JavaScript 框架，可用于扩展 HTML。图 18-6 展示了一个用 AngularJS 开发的网页（一个简单的待办事项列表）。

![](img/395095_3_En_18_Fig6_HTML.jpg)

截图显示了三个复选框，分别标记为“学习 Angular”、“构建 Angular 应用”和“学习测试自动化”。第一个和最后一个复选框已勾选。末尾有一个文本框用于添加待办任务。

图 18-6 AngularJS 中的简单待办事项列表

### HTML 源代码：

页面源代码（通过浏览器中的“查看页面源代码”）与你在页面上看到的不同。它包含一些动态编码。

```
{{remaining()}} of {{todos.length}} remaining

[ archive ]

{{todo.text}}
```

作为 E2E 测试人员，你无需担心页面源代码中的 AngularJS 编程逻辑。要查看对测试至关重要的渲染后页面源代码，请右键单击页面并选择“检查元素”。

### 浏览器检查视图：图 18-7。

![](img/395095_3_En_18_Fig7_HTML.jpg)

截图显示了“元素”选项卡下的一段代码。它高亮显示了中间的一行，其中包含输入类型、`ng-model` 和复选框类的详细信息。底部高亮的一行显示“`input.ng-pristine.ng-valid`”。

图 18-7 AngularJS 页面的检查视图

细心的读者会注意到，`name` 属性在 `input` 元素中缺失，取而代之的是 `ng-model`。你可以使用 `XPath` 来定位该 web 元素。

以下测试脚本将：

*   在文本字段中添加一个新的待办事项。
*   点击添加按钮。
*   取消勾选第三个待办事项。

```
Assert.IsTrue(driver.PageSource.Contains("1 of 2 remaining"));

driver.FindElement(By.XPath("//input[@ng-model='todoText']")).SendKeys("Learn test automation");

driver.FindElement(By.XPath("//input[@type = 'submit' and @value='add']")).Click();

System.Threading.Thread.Sleep(500);

driver.FindElements(By.XPath("//input[@type = 'checkbox' and @ng-model='todo.done']"))[2].Click();

System.Threading.Thread.Sleep(1000);

Assert.IsTrue(driver.PageSource.Contains("1 of 3 remaining"));
```

## Ember JS 网页

Ember JS 是另一种 JavaScript Web 框架，类似于 AngularJS。网页的“页面源代码”视图（来自浏览器）是原始源代码，对测试没有用处。

### HTML 源代码：

```
Longitude

{{view Ember.TextField valueBinding="longitude"}}
```

### 浏览器检查视图：图 18-8。

![](img/395095_3_En_18_Fig8_HTML.jpg)

一段代码片段高亮显示了中间的一行，该行描述了控制组 `division` 类下 Ember JS 文本的输入 `ID`、类和类型的详细信息。

图 18-8 Ember JS 页面的检查视图

Ember JS 生成的元素（默认情况下）的 `ID` 属性会发生变化。例如，此文本字段的 `ID` 是 `ember412`；请参见图 18-9。

![](img/395095_3_En_18_Fig9_HTML.jpg)

一张截图高亮显示了一个文本框及其旁边的标签“longitude”。底部标注了输入 `ID` 和文本框尺寸的详细信息。

图 18-9 `ID` 为 `ember412` 的 Ember JS 元素

刷新页面后，`ID` 将变为另一个值 (`ember469`)，如图 18-10 所示。

![](img/395095_3_En_18_Fig10_HTML.jpg)

一张截图高亮显示了一个文本框及其旁边的标签“longitude”。文本框下方标注了输入 `ID` 和 Ember JS 元素尺寸的详细信息。

图 18-10 与图 18-9 中相同的 Ember JS 元素，其 `ID` 为 `ember469`

因此，你应该使用另一种方式来定位元素：索引。

```
ReadOnlyCollection emberTextFields = driver.FindElements(By.XPath("//div[@class='controls']/input[@class='ember-view ember-text-field']"));

emberTextFields[0].SendKeys("-24.0034583945");

emberTextFields[1].SendKeys("146.903459345");

emberTextFields[2].SendKeys("90%");

driver.FindElement(By.XPath("//button[text() ='Update record']")).Click();
```

## 使用 JavaScript 伪造地理位置

在基于位置的测试（例如“查找附近”）中，使用固定位置会很有帮助。使用 JavaScript 可以轻松实现这一点。

使用目标坐标的纬度和经度，JavaScript 可以通过以下脚本设置浏览器的位置。此代码使用悉尼歌剧院的坐标 (`-33.8571197`, `151.2138464`)。

```
window.navigator.geolocation.getCurrentPosition=function(success){; var position = {'coords' : {'latitude': '-33.8571197','longitude': '151.2138464'}}; success(position);}
```

在测试脚本中执行上述 JavaScript 来设置浏览器的位置。

```
Double latitude = -33.8571197;

Double longitude = 151.2138464;

((IJavaScriptExecutor) driver).ExecuteScript("window.navigator.geolocation.getCurrentPosition=function(success){; var position = {'coords' : {'latitude': '" + latitude + "','longitude': '" + longitude + "'}}; success(position);}");

driver.FindElement(By.Id("get-current-location-link")).Click();

System.Threading.Thread.Sleep(2500); // 等待位置信息填充

Assert.IsTrue(driver.FindElement(By.Id("location")).GetAttribute("value").Equals("2 Circular Quay E, Sydney NSW 2000, Australia"));
```

或者，Chrome 开发者工具也可以伪造地理位置。此方法将在后续章节中介绍。

## 将 SVG 图表保存为 PNG 图像

可缩放矢量图形 (SVG) 是一种基于 XML 的矢量图像格式，用于定义二维图形并支持交互和动画。它通常用于网页上的图表绘制。SVG 图像可以使用 `<svg> </svg>` 标签直接写入 HTML 文档。

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/charts.html");

System.Threading.Thread.Sleep(500); // 加载 JS

WebElement svg_parent_elem = (WebElement) driver.FindElement(By.TagName("svg"));

Screenshot screenshot =  svg_parent_elem.GetScreenshot();

screenshot.SaveAsFile("/tmp/svg.png", ScreenshotImageFormat.Png);
```


Assert.IsTrue(File.Exists("/tmp/svg.png"));

将 Canvas 保存为 PNG 图像

HTML `<canvas>` 元素用于通过 JavaScript 动态绘制图形。

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/canvas.html");

System.Threading.Thread.Sleep(500); // 加载 JS

var canvas_elem = driver.FindElement(By.TagName("canvas"));

// 提取 canvas 元素的内容

string js = "return arguments[0].toDataURL('image/png').substring(22);";

string canvas_base64 = (string) ((IJavaScriptExecutor) driver).ExecuteScript(js, canvas_elem);

// 从 base64 格式解码，获取图像二进制数据

using (StreamWriter writer = new StreamWriter("/tmp/c_sharp_base64.txt"))

{

writer.WriteLine(canvas_base64);

}

byte[] canvas_png = Convert.FromBase64String(canvas_base64);

using (BinaryWriter binWriter =

new BinaryWriter(File.Open("/tmp/c_sharp_chart.png", FileMode.Create)))

{

binWriter.Write(canvas_png);

}
```

## 脚注

### 19. WYSIWYG HTML 编辑器

WYSIWYG（“所见即所得”的缩写）HTML 编辑器如今作为嵌入式文本编辑器被广泛应用于 Web 应用程序中。本章将使用 Selenium WebDriver 测试几个流行的 WYSIWYG HTML 编辑器。

#### TinyMCE

TinyMCE 是一个基于 Web 的 WYSIWYG 编辑器。它声称是“世界上使用最广泛的 WYSIWYG 编辑器，被数百万人使用”。^(²³)

![img/395095_3_En_19_Fig1_HTML.jpg](img/395095_3_En_19_Fig1_HTML.jpg)

一张 HTML 编辑器的截图显示了一组文本。它们写着“Selenium web driver recipes in Ruby, Java, C hash, and Python”。其中“Ruby”文本颜色不同。

图 19-1 TinyMCE 截图

富文本在 TinyMCE 内的一个内联框架中呈现，如图 19-1 所示。要测试它，你需要“切换”到该框架。

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/tinymce-4.1.9/tinyice_demo.html"));

IWebElement tinymceFrame = driver.FindElement(By.Id("mce_0_ifr"));

driver.SwitchTo().Frame(tinymceFrame);

IWebElement editorBody = driver.FindElement(By.CssSelector("body"));

((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].innerHTML = 'HeadingAgileWay'", editorBody);

System.Threading.Thread.Sleep(500);

editorBody.SendKeys("New content");

System.Threading.Thread.Sleep(500);

editorBody.Clear();

// 点击 TinyMCE 编辑器的“编号列表”按钮

((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].innerHTML = 'onetwo'", editorBody);

// 切换出来，然后可以驱动主页面上的控件

driver.SwitchTo().DefaultContent();

IWebElement tinymceNumberListBtn = driver.FindElement(By.CssSelector(".mce-btn[aria-label='Numbered list'] button"));

tinymceNumberListBtn.Click();

// 使用 JavaScript 插入内容

((IJavaScriptExecutor)driver).ExecuteScript("tinyMCE.activeEditor.insertContent('Brisbane')");
```

#### CKEditor

CKEditor 是另一个流行的 WYSIWYG 编辑器。与 TinyMCE 一样，CKEditor 也使用内联框架。请参见图 19-2。

![img/395095_3_En_19_Fig2_HTML.jpg](img/395095_3_En_19_Fig2_HTML.jpg)

一张 HTML 编辑器的截图显示了一些示例文本。它们写着“Selenium web driver recipes in Ruby, Java, C hash, and Python”。编程语言的名称以项目符号列表形式呈现。

图 19-2 CKEditor 截图

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/ckeditor-4.4.7/samples/uicolor.html"));

System.Threading.Thread.Sleep(500); // 等待加载

IWebElement ckeditorFrame = driver.FindElement(By.ClassName("cke_wysiwyg_frame"));

driver.SwitchTo().Frame(ckeditorFrame);

IWebElement editorBody = driver.FindElement(By.TagName("body"));

editorBody.SendKeys("Selenium Recipes\n by Zhimin Zhan");

System.Threading.Thread.Sleep(500);

editorBody.SendKeys("New content");

System.Threading.Thread.Sleep(500);

editorBody.Clear();

// 清除内容的另一种方法：使用 ActionBuilder 清除

Actions builder = new Actions(driver);

builder.Click(editorBody)

.KeyDown(Keys.Control)

.SendKeys("a")

.KeyUp(Keys.Control)

.Perform();

builder.SendKeys(Keys.Backspace)

.Perform();

// 切换出来，以便驱动主页面上的控件

driver.SwitchTo().DefaultContent();

driver.FindElement(By.ClassName("cke_button__numberedlist")).Click(); // 编号列表
```

#### SummerNote

SummerNote 是一个基于 Bootstrap 的轻量级 WYSIWYG 编辑器。与 TinyMCE 或 CKEditor 不同，它不使用框架。参见图 19-3。

![img/395095_3_En_19_Fig3_HTML.jpg](img/395095_3_En_19_Fig3_HTML.jpg)

一张 HTML 编辑器的截图显示了一组文本。文本内容为：Selenium web driver recipes in Ruby, Java, C hash, and Python。编程语言名称以项目符号列出，而文本 ruby 则使用不同颜色显示。

图 19-3 SummerNote 截图

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/summernote-0.6.3/demo.html"));

System.Threading.Thread.Sleep(500);

driver.FindElement(By.XPath("//div[@class='note-editor']/div[@class='note-editable']")).SendKeys("Text");

// 点击格式按钮：无序列表

driver.FindElement(By.XPath("//button[@data-event='insertUnorderedList']")).Click();
```


// 切换到代码视图

`driver.FindElement(By.XPath("//button[@data-event='codeview']")).Click();`

// 插入代码（未格式化）

`driver.FindElement(By.XPath("//textarea[@class='note-codable']")).SendKeys("\nHTML");`

```
CodeMirror
```

CodeMirror 是一个用 JavaScript 实现的多功能文本编辑器。CodeMirror 不是一个 WYSIWYG 编辑器，但它常与之一同使用，用于编辑富文本内容的原始 HTML 源代码。参见图 19-4。

![](img/395095_3_En_19_Fig4_HTML.jpg)

一张截图展示了一段代码片段。标题为：write some x m l below。编程语言名称显示在 Selenium web driver recipes 的起始和结束标签之间。

图 19-4
CodeMirror 截图

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/codemirror-5.1/demo/xmlcomplete.html"));

System.Threading.Thread.Sleep(500);

IWebElement elem = driver.FindElement(By.ClassName("CodeMirror-scroll"));

elem.Click();

System.Threading.Thread.Sleep(500);

// elem.sendKeys 不起作用

Actions builder = new Actions(driver);

builder.SendKeys("Heading 3TestWise is Selenium IDE")

.Perform();
```

## 脚注

### 20. 利用编程

Selenium WebDriver 之所以能迅速超越其他商业测试工具（通常推崇录制回放），是因为它拥抱编程，这为维护可维护的自动化测试脚本提供了所需的灵活性。
本章将展示使用编程实践来满足测试需求的示例。

### 抛出异常以使测试失败

虽然 Visual Studio 单元测试框架和 NUnit 框架提供了断言，但抛出异常也可能很有用，如下所示：

```
string osPlatform = System.Environment.OSVersion.Platform.ToString();

System.Console.WriteLine(osPlatform);

if (osPlatform != "Win32NT")

{

throw new Exception("Unsupported platform: " + osPlatform);

}
```

测试内输出（在 Unix 上运行时）：

```
Unsupported platform: Unix
```

异常意味着发生了异常或特殊情况。处理异常的代码称为异常处理，这是编程中的一个重要概念。如果异常未被处理，程序执行将终止并显示该异常。

以下是另一个更完整的示例：

```
try {

driver = new ChromeDriver();

// ...

} catch (Exception ex) {

Console.WriteLine("Exception occurred: " + ex + ", " + ex.StackTrace);

} finally {

driver.Quit();

}
```

`catch` 块处理异常。如果异常被处理，程序（在此例中为测试执行）将继续运行。`ex.StackTrace` 返回所发生异常的堆栈跟踪。无论是否从 `try` 块抛出异常，`finally` 块都会（之后）始终运行。

我们经常在测试脚本中将异常用于非断言目的，例如：

1.  标记未完成的测试。

TODO 注释的问题在于你可能会忘记它们。

```
    [TestMethod]

    public void TestFooBar() {

    // TODO

    }
```

我们更喜欢这种方式：

```
    [TestMethod]

    public void TestFooBar() {

    throw new Exception("TO BE DONE");

    }
```

2.  在调试测试期间停止测试执行。

有时，你想利用自动化测试快速到达应用程序中的某个页面。

```
    // 测试步骤 ...

    throw new Exception("Stop here, I take over from now. I will delete this later.")

    // ...

```

### 可忽略的测试语句错误

当测试步骤无法正确执行时，执行会终止，并且测试被标记为失败。然而，有时未能执行某些测试步骤是可以接受的。例如，假设你想确保测试开始时没有活动的用户会话。如果用户当前已登录，则尝试注销。如果用户已经注销，执行注销操作将会失败，但这是可以接受的。

以下是一个在测试语句中（使用 C#）捕获错误/失败然后忽略它的示例：

```
try

{

driver.FindElement(By.Name("notExists")).Click();

}

catch (Exception ex)

{

Console.WriteLine("Error occurred:  " + ex + ", but it is OK to ignore");

}

// ...

```

### 读取外部文件

你可以使用 C# 的内置文件 I/O 函数从外部文件读取数据，通常是测试数据。尽量避免像这样使用绝对路径引用外部文件：

```
String filePath = @"C:\testdata\in.xml";  // 不好

String content = File.ReadAllText(filePath);

// ...

```

如果测试脚本被复制到另一台机器，它可能会失败。当你有很多对绝对文件路径的引用时，维护起来会很困难。一种常见的做法是从一个可重用的函数中获取测试数据文件夹（这样只需更新一次）。

```
/* 在辅助文件中 */

public static String ScriptDir() {

// 更好：使用环境变量使路径可动态设置

if (isWindows()) {

return @"C:\work\books\SeleniumRecipes-C#\recipes";

} else if (isMac()) {

return "/Users/zhimin/work/books/SeleniumRecipes-C#/recipes";

} else if (isUnix()) {

return "/home/zhimin/work/books/SeleniumRecipes-C#/recipes";

} else {

throw new RuntimeException("Your OS is not supported!");

}

}

/* 在测试文件中 */

[TestMethod]

public void TestReadExternalFile() throws Exception {

String filePath = TestHelper.ScriptDir() + @"\testdata\in.xml";

Assert.IsTrue(File.Exists(filePath));

String content = File.ReadAllText(filePath);

Console.WriteLine("content = " + content);

}
```

# 使用 Excel 进行数据驱动测试

数据驱动测试意味着测试的输入来自外部源，通常是 Excel 或 CSV 文件。例如，如果有一个包含不同角色的用户凭据列表，并且登录过程相同（但断言不同），你可以从 Excel 电子表格中提取测试数据并逐一执行。

表 20-1 中的电子表格 `users.xls` 包含三组用户名-密码组合。

**表 20-1 测试数据电子表格，users.xls**

| DESCRIPTION | LOGIN | PASSWORD | EXPECTED_TEXT |
| :--- | :--- | :--- | :--- |
| 有效登录 | Agileway | testwise | Welcome agileway |
| 用户名不存在 | Notexists | smartass | 登录无效 |
| 密码不匹配 | Agileway | badpass | 密码无效 |

要读取 Excel 电子表格（在 C# 中），你需要通过 NuGet 将 `Microsoft.Office.Interop.Excel` 库添加到项目引用中。见图 20-1。

![img/395095_3_En_20_Fig1_HTML.png](img/395095_3_En_20_Fig1_HTML.png)

一个对话框的截图，顶部有一个文本框，底部有一组选项。它高亮了第一个选项，内容为 `Microsoft.Office.Interop.Excel`。

**图 20-1 在 Visual Studio Code 中通过 NuGet 添加 `Microsoft.Office.Interop.Excel`**

此外，你还需要通过 NuGet 将 `Microsoft.CSharp` 程序集添加到项目引用中。见图 20-2。

![img/395095_3_En_20_Fig2_HTML.png](img/395095_3_En_20_Fig2_HTML.png)

一个对话框的截图，顶部有一个文本框，底部有一组选项。它高亮了第一个选项，内容为 `Microsoft.CSharp`。

**图 20-2 在 Visual Studio Code 中通过 NuGet 添加 `Microsoft.CSharp`**

以下测试脚本读取上述数据，并使用登录数据驱动浏览器执行测试：

```csharp
using Excel = Microsoft.Office.Interop.Excel;

// ...

String filePath = TestHelper.ScriptDir() + @"\testdata\users.xls";

Console.WriteLine("Excel file: " + filePath);

Excel.Application excelApp;

Excel.Workbook excelWorkbook;

Excel.Worksheet sheet;

Excel.Range range;

int rCnt = 0;

int cCnt = 0;

String description = null;

String login = null;

String password = null;

String expectedText = null;

excelApp = new Excel.Application();

// Opening Excel file

excelWorkbook = excelApp.Workbooks.Open(filePath);

sheet = excelWorkbook.Worksheets.get_Item(1);

range = sheet.UsedRange;

// starting from 2, skip the header row

for (rCnt = 2; rCnt <= range.Rows.Count; rCnt++)

{

Console.WriteLine("1.");

Excel.Range myIDBinder = (Excel.Range)sheet.get_Range("A"  + rCnt.ToString(), "A" + rCnt.ToString());

description = myIDBinder.Value.ToString();

myIDBinder = (Excel.Range)sheet.get_Range("B" + rCnt.ToString(), "B" + rCnt.ToString());

login = myIDBinder.Value.ToString();

myIDBinder = (Excel.Range)sheet.get_Range("C" + rCnt.ToString(), "C" + rCnt.ToString());

password = myIDBinder.Value.ToString();

myIDBinder = (Excel.Range)sheet.get_Range("D" + rCnt.ToString(), "D" + rCnt.ToString());

expectedText = myIDBinder.Value.ToString();

driver.Navigate().GoToUrl("http://travel.agileway.net");

driver.FindElement(By.Name("username")).SendKeys(login);

driver.FindElement(By.Name("password")).SendKeys(password);

driver.FindElement(By.Name("username")).Submit();

Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(expectedText));

try

{

// if logged in OK, try log out, so next one can continue

driver.FindElement(By.LinkText("Sign off")).Click();

}

catch (Exception ex)

{

// ignore

}

}

excelWorkbook.Close(true, null, null);

excelApp.Quit();
```

# 使用 CSV 进行数据驱动测试

CSV（逗号分隔值）文件以纯文本形式存储表格数据。CSV 文件通常用于应用程序的导入或导出。与 Excel 电子表格相比，CSV 文件是一个仅包含纯数据、无格式的文本文件。你可以使用 CSV 库（通过 NuGet 包），例如 `CsvHelper` 来解析 CSV 文件。这次，我们想展示另一种方法：使用同一项目中自定义实现的 `CSVReader` 类。

以下是上述用户登录示例的数据驱动测试的 CSV 版本：

```csharp
// Iterate each row in the CSV file, use data for test scripts

String csvFilePath = TestHelper.ScriptDir() + @"\testdata\users.csv";

IEnumerable<IList> data = CSVReader.FromFile(csvFilePath);

foreach (IList nextLine in data)

{

// nextLine[] is an array of values from the line

String login = nextLine[1];

String password = nextLine[2];

String expected_text = nextLine[3];

if (login.Equals("LOGIN"))

{ // head row

continue;

}

driver.Navigate().GoToUrl("http://travel.agileway.net");

driver.FindElement(By.Name("username")).SendKeys(login);

driver.FindElement(By.Name("password")).SendKeys(password);

driver.FindElement(By.Name("username")).Submit();

Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(expected_text));

try

{

// if logged in OK, try log out, so next one can continue

driver.FindElement(By.LinkText("Sign off")).Click();

}

catch (Exception ex)

{

// ignore

}

}
```

识别带有动态生成长前缀的元素 ID

以下是一个文本框的 HTML 片段。你可以看出，ID 或 NAME 的某些部分是机器生成的（可能在下一个构建版本中不同），而 `AppName` 部分是有意义的。

如果你能确定每个文本框的 `AppName` 是静态的，那么以下两个测试脚本都能生效：

```csharp
IWebElement elemByName = driver.FindElement(By.Name("ctl00$m$g_dcb0d043_e7f0_4128_99c6_71c113f45dd8$ctl00$tAppName"));
elemByName.SendKeys("full name");
elemByName.Clear();
System.Threading.Thread.Sleep(1000);
driver.FindElement(By.XPath("//input[contains(@name, 'AppName')]")).SendKeys("I still can");
```

基本上，这段代码指示 Selenium 查找一个 name 属性包含 `AppName` 的元素（Watir 可以直接在 Finder 中使用正则表达式，我们认为这更好）。

## 向元素或浏览器发送特殊键，例如 Enter

你可以使用 `.SendKeys()` 方法向 Web 控件发送特殊键（及组合键）。

```csharp
IWebElement elem = driver.FindElement(By.Id("user"));
elem.Clear();
elem.SendKeys("agileway");
System.Threading.Thread.Sleep(1000); // sleep for seeing the effect
// select all (Ctrl+A) then press backspace
elem.SendKeys(Keys.Control + "A");
elem.SendKeys(Keys.Backspace);
System.Threading.Thread.Sleep(1000);
elem.SendKeys("testwisely");
System.Threading.Thread.Sleep(1000);
elem.SendKeys(Keys.Enter);  //submit the form
```

以下是一些常见的特殊键：

```
Keys.Backspace
Keys.Delete
Keys.Tab
Keys.Shift
Keys.Control
Keys.PageUp
Keys.ArrowDown
Keys.Home
Keys.End
Keys.Escape
Keys.Enter
```

完整列表可在 Selenium 4 的 `Keys` 文档中找到^(²⁴)。

## 在测试脚本中使用 Unicode

Selenium 支持 Unicode。

```csharp
Assert.AreEqual("空気", driver.FindElement(By.Id("unicode_test")).Text);
driver.FindElement(By.Id("user")).SendKeys("проворный");
```

## 提取一组动态数据：按顺序验证搜索结果

图 20-3 显示了一个可排序的表格。用户可以通过点击表头对表格列进行升序或降序排序。

![图 20-3](img/395095_3_En_20_Fig3_HTML.jpg)

一个表格展示了产品名称、发布年份、URL 以及类似按钮。产品包括 build-wise、clinic-wise、site-wise C M S 和 test-wise，其发布年份分别为 2010、2013、2014 和 2007。

图 20-3

在这个可排序的表格中，信息按产品名称的字母顺序排序

要验证排序，你需要提取排序列中的所有数据，然后验证数据是否按所需顺序排列。需要具备使用列表或数组进行编码的知识。

```csharp
driver.FindElement(By.Id("heading_product")).Click(); // 升序排序
ReadOnlyCollection firstCells = driver.FindElements(By.XPath("//tbody/tr/td[1]"));
List productNames = new List();
foreach (IWebElement elem in firstCells) {;  productNames.Add(elem.Text); }
List sortedProductNames =  new List(productNames);
sortedProductNames.Sort();
Console.WriteLine(productNames);
Console.WriteLine(sortedProductNames);
Assert.AreEqual(productNames.ToString(), sortedProductNames.ToString());
driver.FindElement(By.Id("heading_product")).Click(); // 降序排序
System.Threading.Thread.Sleep(500);
firstCells = driver.FindElements(By.XPath("//tbody/tr/td[1]"));
productNames = new List();
foreach (IWebElement elem in firstCells) { ;  productNames.Add(elem.Text); }
sortedProductNames = new List(productNames);
sortedProductNames.Sort();
sortedProductNames.Reverse();
Assert.AreEqual(productNames.ToString(), sortedProductNames.ToString());
```

这种方法不仅限于表格中的数据。以下脚本从类似 `<span class="score">98</span>` 的元素中提取分数：

```csharp
ReadOnlyCollection scoreElems =
driver.FindElements(By.XPath("//div[@id='results']//span[@class='score']"));
List scores = new List();
foreach (IWebElement elem in scoreElems) { ;  scores.Add(elem.Text); }
// ...
```

## 验证一组数据的唯一性

与上面的方法类似，我们先提取数据并将其存储在一个数组中，然后将数组中的元素数量与另一个不含重复项的数组进行比较。

```csharp
ReadOnlyCollection secondCells;
secondCells = driver.FindElements(By.XPath("//tbody/tr/td[2]"));
List yearsReleased = new List();
foreach (IWebElement elem in secondCells) {; yearsReleased.Add(elem.Text); }
Assert.AreEqual(yearsReleased.Count,new HashSet(yearsReleased).Count);
```

## 从结果表中提取动态可见的数据行

许多网络搜索表单都带有过滤选项，可以隐藏不需要的结果条目。参见图 20-4。

![图 20-4](img/395095_3_En_20_Fig4_HTML.jpg)

表格展示了产品名称、发布年份、URL 和点赞按钮。产品按顺序排列，包括 ClinicWise、BuildWise、SiteWise CMS 和 TestWise。

图 20-4

一个可过滤的表格，过滤前

以下测试脚本验证第一个产品名称并点击对应的“点赞”按钮：

```csharp
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/data_grid.html");
ReadOnlyCollection rows = driver.FindElements(By.XPath("//table[@id='grid']/tbody/tr"));
Assert.AreEqual(4, rows.Count);
String firstProductName = driver.FindElement(By.XPath("//table[@id='grid']//tbody/tr[1]/td[1]")).Text;
Assert.AreEqual("ClinicWise", firstProductName);
driver.FindElement(By.XPath("//table[@id='grid']//tbody/tr[1]/td/button")).Click();
```

现在勾选“仅显示测试自动化产品”复选框。如图 20-5 所示，只显示两个产品。

![](img/395095_3_En_20_Fig5_HTML.jpg)

表格展示了产品名称、发布年份、URL 和点赞按钮。产品包括 BuildWise 和 TestWise。顶部的复选框已选中，仅用于筛选测试自动化产品。

图 20-5

一个可过滤的表格，过滤后

```
driver.FindElement(By.Id("test_products_only_flag")).Click();
System.Threading.Thread.Sleep(100);
// 元素当前不可见
driver.FindElement(By.XPath("//table[@id='grid']//tbody/tr[1]/td/button")).Click();
```

最后一个测试语句失败，并显示错误“元素当前不可见”。勾选“仅显示测试自动化产品”复选框后，屏幕上只会看到两行。然而，页面中实际有四行；另外两行被隐藏了。参见图 20-6。

![](img/395095_3_En_20_Fig6_HTML.jpg)

截图显示了 body 标签下的一段代码片段。它指明了 tr 的 class 和 style 属性。

图 20-6

隐藏行仍然存在的截图

由 XPath `//table[@id='grid']//tbody/tr[1]/td/button` 标识的按钮现在是隐藏的，因此无法点击。

解决方案是将可见行提取到一个数组中，然后按索引进行检查。

```
ReadOnlyCollection  displayedRows = driver.FindElements(By.XPath("//table[@id='grid']//tbody/tr[not(contains(@style,'display: none'))]"));
Assert.AreEqual(2, displayedRows.Count);
IWebElement firstRowElem = displayedRows[0];
String newFirstProductName = firstRowElem.FindElement(By.XPath("td[1]")).Text;
Assert.AreEqual("BuildWise", newFirstProductName);
firstRowElem.FindElement(By.XPath("td/button")).Click();
```

## 使用正则表达式提取符合模式的动态文本

要使用应用程序生成的动态数据（例如收据编号），你需要将其提取出来。理想情况下，这些数据会由专用的 ID 标记，例如 `<span id="receipt_number"></span>`。但情况并非总是如此。有时数据会与其他文本混合在一起。

（编程中）最常用的方法是使用正则表达式提取数据。正则表达式（缩写为 *regex* 或 *regexp*）是一种用于查找匹配文本的字符模式。几乎所有编程语言都支持正则表达式，只是略有差异。

![](img/395095_3_En_20_Fig7_HTML.jpg)

截图显示了一个用于获取优惠券代码的按钮，随后是优惠券代码值和一个用于输入优惠券代码的文本框。

图 20-7

动态生成的优惠券代码

以下测试脚本将从文本 *Your coupon code:* NWRI9H *used by 2023-9-5* 中提取 NWRI9H 和 2023-9-5，并将提取的优惠券代码输入到文本框中（也如图 20-7 所示）：

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/coupon.html");
driver.FindElement(By.Id("get_coupon_btn")).Click();
var couponText = driver.FindElement(By.Id("details")).Text;
System.Console.WriteLine(couponText);
Match match = Regex.Match(couponText, @"coupon code:\s+(\w+) used by\s([\d|-]+)");
if (match.Success)
{
string coupon = match.Groups[1].Value;
string expiryDate = match.Groups[2].Value;
// System.Console.WriteLine(coupon);
driver.FindElement(By.Name("coupon")).SendKeys(coupon);
}
else {
throw new Exception("Error: no valid coupon returned");
}
```

正则表达式非常强大，掌握它确实需要一些时间。然而，对于简单的文本匹配，入门并不难。在谷歌上搜索“C# regular expression”会找到一些不错的教程。Rubular^(²⁵) 是一个有用的工具，可以让你在线尝试正则表达式。

## 脚注

21. 优化

可工作的测试脚本只是成功实现测试自动化的第一步。自动化测试旨在频繁执行，而且我们都知道应用程序也经常变化。因此，你的测试脚本需要具备以下特点：

*   快速

*   易于阅读

*   简洁

在本章中，我们将展示一些优化测试脚本的示例。

### 断言页面源代码中的文本比文本视图更快

要验证网页上的一段文本（通常用于断言），你可以使用 `driver.PageSource` 或 `driver.FindElement(By.TagName("body")).Text`。除了输出结果明显不同之外，性能差异也很大。为了获取文本视图（针对整个页面或某个 Web 控件），WebDriver 需要分析原始 HTML 以生成文本视图，这需要时间。当原始 HTML 较小时，你通常不会注意到这个时间。但是，对于像 WebDriver 标准页面^(²⁶)（文件大小超过 430KB）这样的大型网页，错误地使用文本视图会显著降低测试执行速度。

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/WebDriverStandard.html");
var watch = Stopwatch.StartNew();
String checkText = "language-neutral wire protocol";
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(checkText));
watch.Stop();
var elapsedSec = watch.ElapsedMilliseconds / 1000.0;
Console.WriteLine("Method 1: Search page text took " + elapsedSec + " seconds");
watch = Stopwatch.StartNew();
Assert.IsTrue(driver.PageSource.Contains(checkText));
elapsedSec = watch.ElapsedMilliseconds / 1000.0;
Console.WriteLine("Method 2: Search page HTML took " + elapsedSec + " seconds");
```

输出：

```
Method 1: Search page text took 8.44 seconds
Method 2: Search page HTML took 0.17 seconds
```

### 从更具体的元素获取文本速度更快

一条经验法则是：通过缩小到更具体的控件范围，可以节省执行时间。以下两个断言语句虽然大致实现相同的目的，但执行时间差异巨大：

```
String checkText = "language-neutral wire protocol";
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(checkText));
```

执行时间：**8.44** 秒

```
Assert.IsTrue(driver.FindElement(By.Id("abstract")).Text.Contains(checkText));
```

执行时间：**0.05** 秒

### 尽可能避免编写 If-Else 代码块

程序员通常以编写应用程序的方式编写测试脚本，这不能说有错。但我们更倾向于简单、简洁且易于阅读的测试脚本。只要可能，我们就使用一行测试语句来匹配一个用户操作。这在调试测试脚本时非常有用。例如，通过使用三元运算符 `? :`，以下六行测试语句

# 优化测试脚本性能与可维护性

## 使用变量缓存不变的数据

我们经常看到人们编写如下测试来检查页面上的多个文本：

```csharp
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/WebDriverStandard.html");
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Firefox"));
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("chrome"));
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("W3C"));
```

执行时间：**25.9** 秒

上述三条测试语句效率非常低，因为每条测试语句都调用了 `driver.FindElement(By.TagName("body")).Text`。当网页很大时，这可能是一项昂贵的操作。

**解决方案：** 使用变量存储网页的文本（视图），这是编程中非常常见的做法。

```csharp
var thePageText = driver.FindElement(By.TagName("body")).Text;
Assert.IsTrue(thePageText.Contains("Firefox"));
Assert.IsTrue(thePageText.Contains("chrome"));
Assert.IsTrue(thePageText.Contains("W3C"));
```

执行时间：**8.3** 秒

如您所见，对于后续的检查，无论您在该页面上执行多少次断言，执行时间都相当恒定（只要您检查的页面文本没有变化，这种方法就有效）。

## 在文本框中输入大段文本

我们通常使用 `SendKeys` 在文本框中输入文本。当您要输入的文本字符串非常大时（例如数千个字符），请尽量避免使用 `SendKeys`，因为它效率不高。以下是一个示例：

```csharp
string longText= new string('*', 5000);
IWebElement textArea = driver.FindElement(By.Id("comments"));
textArea.SendKeys(longText);
```

执行时间：**3.8** 秒。

当在 Chrome 中执行此测试时，您会看到一批文本被“键入”到文本框中。此外，WebDriver 一次可以“发送”到文本框的字符数可能有限。我们见过一些测试脚本将长文本分成多个块，然后逐块发送，这种做法并不优雅。

解决方案其实很简单：使用 JavaScript。

```csharp
((IJavaScriptExecutor)driver).ExecuteScript("document.getElementById('comments').value = arguments[0];", longText);
```

执行时间：**0.02** 秒

## 使用环境变量动态更改测试行为

通常，您需要针对多个测试环境运行自动化测试，并且可能希望不时地在不同浏览器中运行相同的测试。我们在项目中经常看到如下测试脚本：

```csharp
static IWebDriver driver;
//..
static String siteRootUrl = "https://wisephysio.agileway.net"; // 英文
// static String siteRootUrl = "https://books.agileway.net"; // 中文
driver = new ChromeDriver();
// driver = new FirefoxDriver();
driver.Navigate().GoToUrl(siteRootUrl);
```

它的工作方式如下：测试人员通过注释和取消注释一组测试语句，让测试脚本在不同浏览器的不同服务器上运行。这不是一种理想的方法，因为它效率低下、容易出错，并且会引入不必要的代码签入（更改测试脚本文件但未更改测试逻辑）。

一个简单的解决方案是使用约定的环境变量，这样目标服务器 URL 和浏览器类型可以在测试脚本外部进行设置。

```csharp
String browserTypeSetInEnv = Environment.GetEnvironmentVariable("BROWSER");
Console.WriteLine(browserTypeSetInEnv);
if (!String.IsNullOrEmpty(browserTypeSetInEnv) && browserTypeSetInEnv.Equals("Chrome"))
{
driver = new ChromeDriver();
} else
{
driver = new FirefoxDriver();
}
if (!String.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("SITE_URL")))
{
siteRootUrl = Environment.GetEnvironmentVariable("SITE_URL");
}
driver.Navigate().GoToUrl(siteRootUrl);
```

例如，要在 Chrome 中针对另一台服务器运行此测试，请运行以下命令：

```bash
> set BROWSER=chrome
> set SITE_URL=http://wisephysio.agileway.net
```

然后，后续的测试执行将在 Chrome 中针对新的站点 URL 运行。这种方法在持续测试（CT）流程中很常用。请注意，环境变量值会在进程中被缓存。例如，如果您在系统属性中修改了环境变量，则需要重新启动 Visual Studio 才能生效。

## 测试多语言网站

以下测试语句验证了两个测试站点的用户身份验证，这两个站点是同一应用程序的两种语言版本：[`https://wisephysio.agileway.net`](https://wisephysio.agileway.net)（英文版）和 [`https://books.agileway.net`](https://books.agileway.net)（中文版）。虽然业务功能相同，但两个站点上显示的文本不同，测试用户帐户也不同。

```csharp
driver.Navigate().GoToUrl(siteRootUrl + "/admin"); // 可能动态设置
if (siteRootUrl.Contains("wisephysio"))
{
driver.FindElement(By.Id("sign_in_email")).SendKeys("natalie");
driver.FindElement(By.Id("sign_in_password")).SendKeys("test");
driver.FindElement(By.Id("sign_in_btn")).Click();
Assert.IsTrue(driver.PageSource.Contains("Invalid login or password"));
}
else if (siteRootUrl.Contains("yake.clinicwise.net"))
{
driver.FindElement(By.Id("username")).SendKeys("tuo");
driver.FindElement(By.Id("password")).SendKeys("test");
driver.FindElement(By.Id("signin_button")).Click();
Assert.IsTrue(driver.PageSource.Contains("不正确的用户名或密码"));
}
```

虽然上述测试脚本可以工作，但它显得冗长且重复。

```
public bool IsChinese()
{
    return siteRootUrl.Contains("book.agileway.net");
}
[TestMethod]
public void TestTwoLanguagesUsingTernaryOperator()
{
    driver = new ChromeDriver();
    driver.Navigate().GoToUrl(siteRootUrl); // 可能动态设置
    driver.FindElement(By.Id("username")).SendKeys(IsChinese() ? "tuo" : "natalie");
    driver.FindElement(By.Id("password")).SendKeys("test");
    driver.FindElement(By.Id("signin_button")).Click();
    Assert.IsTrue(driver.PageSource.Contains( IsChinese() ? "不正确的用户名或密码" : "Invalid login or password"));
}
```

## 使用 ID 可极大助力多语言测试

在进行多语言测试时，对于非用户输入操作，尽量不要使用页面上的实际文本。例如，以下测试语句并非最佳实践：

```
driver.FindElement(By.LinkText("Register")).Click();
```

// 或使用一些编程逻辑如下 ...

```
driver.FindElement(By.LinkText("Registre")).Click();  // 法语
driver.FindElement(By.LinkText("注册")).Click();  // 中文
```

使用 ID 则简单得多。

```
driver.FindElement(By.Id("register_link")).Click();
```

这适用于所有语言。

## 使用查找表进行多语言测试

```
// 返回站点当前使用的语言
public string SiteLang()
{
    if (siteRootUrl.Contains("yake.clinicwise.net"))
    {
        return "chinese";
    } else if (siteRootUrl.Contains("sandbox.clinicwise.net"))
    {
        return "french";
    } else
    {
        return "english";
    }
}
// 在测试用例中
if (SiteLang() == "chinese")
{
    driver.FindElement(By.Id("username")).SendKeys("tuo");
}
else if (SiteLang() == "french")
{
    driver.FindElement(By.Id("username")).SendKeys("dupont");
}
else { // 默认
    driver.FindElement(By.Id("username")).SendKeys("natalie");
}
driver.FindElement(By.Id("password")).SendKeys("test");
driver.FindElement(By.Id("signin_button")).Click();
```

如果这段代码只使用一次，那没问题。然而，如果登录测试步骤会被频繁使用，这将导致测试脚本冗长且难以维护，解决方案是使用查找表集中管理逻辑。

```
public String UserLookup(string username)
{
    switch (SiteLang())
    {
        case "chinese":
            return "tuo";
        case "french":
            return "dupont";
        default:
            return username;
    }
}
// 在测试用例中
driver.FindElement(By.Id("username")).SendKeys(UserLookup("natalie"));
```

敏锐的读者可能会指出，我们过度简化了情况，肯定不止一个测试用户。是的，确实如此。我们只是想用最简单的方式来阐述*查找表*的概念。

```
private static readonly Dictionary<string, string> natalieUserDict = new Dictionary<string, string> {
    { "english", "natalie" },
    { "chinese", "tuo" },
    { "french", "dupont" }
};
private static readonly Dictionary<string, string> markUserDict = new Dictionary<string, string> {
    { "english", "mark" },
    { "chinese", "li" },
    { "french", "marc" }
};
public String UserLookupDict(string username)
{
    switch (username)
    {
        case "natalie":
            return natalieUserDict[SiteLang()];
        case "mark":
            return markUserDict[SiteLang()];
        default:
            return username;
    }
}
// 在测试用例中
driver.FindElement(By.Id("username")).SendKeys(UserLookupDict("natalie"));
```

总而言之，选定语言（上例中的英语）的测试用户被用作查找其他语言版本的键。法语中与“natalie”等价的测试用户是“dupont”。

有些程序员这样编写测试脚本：

```
public String GetAdminUser() {
    // 逻辑写在这里
}
driver.FindElement(By.Id("username")).SendKeys(GetAdminUser());
```

如果只有少数几个测试用户，这可能还行。但我们经常看到像 `GetRegisteredUser1()` 和 `GetManager2()` 这样难以阅读的测试语句。谁是 Manager2？有些测试脚本更进一步，从外部配置文件中读取测试用户，这也同样难以维护。

## 脚注

22.  **常见陷阱**

总的来说，Selenium WebDriver API 相当直观。我们一句话总结：找到一个元素并对其执行操作。使用 Selenium WebDriver 编写测试脚本需要的不仅仅是了解 API；它还涉及编程、HTML、JavaScript 和 Web 浏览器。有些情况可能会让新手感到困惑。本章整理了一些常见的陷阱和故障排除方法，以帮助你顺利前行。

### 测试启动浏览器但无执行，只显示空白屏幕

一个可能的原因是安装的 Selenium WebDriver 或浏览器驱动的版本与你的浏览器版本不兼容。图 22-1 是 Selenium WebDriver 2.44.0 测试启动的 Firefox 41.0.2 的截图。

![](img/395095_3_En_22_Fig1_HTML.jpg)

一张 Web 浏览器截图，突出显示了顶部的地址栏，用于输入 URL。地址栏右侧有多个图标。

**图 22-1**

Firefox 和 Selenium 版本不匹配时测试挂起的截图

测试挂在那里。在我们升级 Selenium WebDriver 到 2.45 后，测试运行正常。

Chrome 也可能发生这种情况。由于浏览器和 Selenium WebDriver 的更新都非常频繁，出现不兼容问题并不奇怪。对于不了解这一点的测试工程师来说，这可能会非常令人困惑，因为测试可能前一天还运行良好，并且之后没有做任何更改。

一旦你知道原因，解决方案就很简单了：

*   **将 Selenium WebDriver 和浏览器都升级到最新版本。**

像 Chrome 这样的浏览器通常默认开启自动升级。我们建议在最新版 Selenium WebDriver 发布几天后升级。

*   **锁定 Selenium WebDriver 和浏览器的版本。**

关闭浏览器的自动升级功能，并谨慎升级 Selenium WebDriver。

*   **使用 Chrome for Testing，这是 Selenium WebDriver v4.11+ 和 Chrome v115+ 的一个新功能，可以将特定的 Chrome 浏览器版本与测试脚本绑定。**

参见第 23 章。

### 注意浏览器和驱动的变更

有一天，我们惊讶地发现最新的持续集成构建中出现了超过 40 个测试失败（总共约 400 个）。自上次所有测试都通过的构建以来，几乎没有做过任何更改。我们很快找到了原因：Chrome 自动升级到了 v44。Chrome 44 配合 ChromeDriver 2.17 改变了点击超链接的行为。点击链接后，有时测试执行会立即继续到下一个操作，而不等待“点击链接”操作完成。

```
driver.FindElement(By.Id("new_client")).Click();
// 针对 chrome v44 的变通方法，确保链接被点击
System.Threading.Thread.Sleep(1000);
```

一周后，我们注意到 ChromeDriver v2.18 的更新日志中只有一行：

```
"更改包括许多错误修复，使 ChromeDriver 能够更可靠地与 Chrome 44+ 配合使用。"
```

## 无法断言浏览器中复制的文本

要回答这个问题，我们先从一个例子开始。

图 22-2 显示了你在浏览器（Chrome）中看到的内容。

![](img/395095_3_En_22_Fig2_HTML.jpg)

一张截图显示了粗体和斜体的文本格式，后面跟着两行文字，分别是“Text assertion”和“new line before”。

**图 22-2**

Google Chrome 中显示的格式化文本

这是在 Internet Explorer 中渲染页面源代码（HTML）的结果（见图 22-3）。

![](img/395095_3_En_22_Fig3_HTML.jpg)

一张截图显示了指示粗体、斜体和 pre ID 标签的源代码片段。

**图 22-3**

图 22-2 所示文本的源代码

如你所见，存在差异。测试脚本可以编写来检查浏览器上的文本视图（你所看到的）或其原始页面源代码（HTML）。更复杂的是，过时的浏览器版本可能会产生略有不同的结果。

好的，作为高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

别担心。只要你明白浏览器中显示的文本源自原始的 HTML 源代码，经过几次尝试后，这通常就不是问题了。以下是用于验证上述示例中文本和源代码的测试脚本：

```
// tags in source not in text
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("BOLD Italic"));
Assert.IsTrue(driver.PageSource.Contains("BOLD  Italic"));
// HTML entities in source but shown as space in text
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("assertion  \r\n(new line before)"));
// note the second character after assertion is non-breakable space (&nbsp;)
Assert.IsTrue(driver.PageSource.Contains("assertion &nbsp;\r\n(new line before)"));
```

相同的测试在 Chrome 上有效，但在 IE 上无效

Chrome、Firefox、Safari 和 Edge 是不同的产品，而网络浏览器是非常复杂的软件。与其他测试框架相比，Selenium WebDriver 提供了与所有主流浏览器的卓越兼容性。尽管如此，某些操作在不同浏览器之间可能存在差异。

```
ICapabilities caps = ((RemoteWebDriver)driver).Capabilities;
String browserName = caps.BrowserName;
if (browserName == "chrome")
{
// chrome specific test statement
}
else if (browserName == "firefox")
{
// firefox specific test statement
}
else
{
throw new Exception("Unsupported browser: " + browserName);
}
```

有人可能会说这需要大量的工作。是的，跨浏览器测试显然需要更多的测试工作。然而，根据我们的观察，很少有 IT 经理承认这一点。这就是为什么跨浏览器测试经常被讨论，但很少被实施的原因。

## “unexpected tag name ‘input’”

这是因为有另一个控件匹配了你的 `FindElement()`，并且它是一个不同的控件类型（`input` 标签）。例如，

```
 VIP?

Yes
No/option>

```

以下测试脚本的意图是在下拉列表中选择“Yes”，但它不知道还有另一个共享相同 `name` 属性的复选框控件：

```
Selenium::WebDriver::Support::Select.new(driver.FindElement(By.Name("vip"))).SelectByText("Yes")
```

返回的错误如下：

```
'ArgumentError: unexpected tag name "input"'
```

了解原因后，解决方案就非常明显了：更改定位器，例如 `FindElement`。

一个非常常见的场景如下，其中隐藏元素和复选框元素共享相同的 ID 和 NAME 属性：

```

VIP?
```

在这种情况下，可能不会引发错误。然而，情况可能会变得更加微妙，因为操作可能会应用于不同的控件。

## 元素不可点击或不可见

对于某些控件，例如文本字段，即使它们在当前浏览器窗口中不可见，Selenium WebDriver 也会将焦点移动到它们身上。其他控件，例如按钮，可能不会出现这种行为。在这种情况下，尽管元素被 `FindElement` 找到，但它不可点击。

解决方案是使目标控件在浏览器中可见。

1.  **滚动窗口以使控件可见**。

找出控件的位置并滚动到该位置。

```
    IWebElement elem = driver.FindElement(By.Name("submit_action_2"));
    int elemPos = elem.Location.Y;
    ((IJavaScriptExecutor) driver).ExecuteScript("window.scroll(0, \" + elemPos + \");");
    ```

或者滚动到页面的顶部或底部。

```
    String js = "window.scrollTo(0, document.body.scrollHeight);";
    ((IJavaScriptExecutor) driver).ExecuteScript(js);
    ```

2.  **作为一种变通方法，如果附近有文本框，则调用** **SendKeys** **方法**。

```
    IWebElement nextBtn = driver.FindElement(By.Name("next_btn"));
    // found but not visible, unable to click
    // find a nearby text field
    driver.FindElement(By.Name(“age”)).SendKeys("");
    nextBtn.Click();
    ```

## 23. Selenium 4

Selenium WebDriver 4 于 2021 年 10 月发布。在本章中，我们将介绍 Selenium 4 中的一些新特性。

### Chrome for Testing

自 Selenium v4.11 和 Chrome 版本 115 起，现已支持 Chrome for Testing。这使得测试不同的浏览器版本变得更加容易。它允许你在测试脚本中指定浏览器版本，包括未发布的 Chrome 版本（例如 Beta 或 Dev）。

要进行设置，首先从 Chrome for Testing 页面下载 ChromeDriver。^(²⁷) 按照介绍中的相同步骤选择你想要的 Chrome 版本，下载 `chromedriver` 可执行文件，并将其放入 `%PATH%` 中。参见图 23-1。

![](img/395095_3_En_23_Fig1_HTML.jpg)

一个表格描述了频道、版本修订和状态的详细信息。频道包括 Stable、Beta、Dev 和 Canary。

**图 23-1**

截至 2023 年 8 月 3 日可用的 Chrome for Testing 版本

然后，在你的测试中，在 `ChromeOptions` 中设置浏览器版本。Selenium WebDriver 将在后台获取该版本（如果未安装）。

```
ChromeOptions options = new ChromeOptions();
options.BrowserVersion = "116"; // set your chromedriver version here
IWebDriver driver = new ChromeDriver(options);
```

注意

如果你的 Selenium 版本低于 4.11，上述代码将使用你常规的 Chrome 版本。

你应该会看到 Chrome 使用指定的版本启动。如果你使用的是非稳定版本（即 Beta、Dev 或 Canary），你将在浏览器窗口顶部看到一条消息。参见图 23-2。

![](img/395095_3_En_23_Fig2_HTML.jpg)

一张截图显示了在网页浏览器中打开的 Google 主页。背景中的代码片段指示了 Chrome 版本。

图 23-2

Chrome for Testing 浏览器 Beta 版本的横幅和图标截图

另请注意，在非稳定版本上，浏览器将被称为 Google Chrome for Testing 而不是 Google Chrome。浏览器的图标也应在左上角显示 TEST。参见图 23-3。

![](img/395095_3_En_23_Fig3_HTML.jpg)

一张网页浏览器的截图显示了搜索栏中的 Google 网址。底部的一段文字写着“Chrome for testing v 116 dot 0 dot 5845 dot 49 is only for automated testing”。

图 23-3

菜单栏中的 Chrome for Testing 浏览器名称

## 新浏览器窗口或标签页

Selenium 4 提供了一种快速启动新浏览器窗口或标签页的方法。

```csharp
// Opens a new window and switches to new window
driver.SwitchTo().NewWindow(WindowType.Window);
driver.Navigate().GoToUrl("https://whenwise.com");
driver.Close();
driver.SwitchTo().Window(driver.WindowHandles[0]);
```

标签页的工作方式相同：`driver.SwitchTo().NewWindow(WindowType.Tab)`。

## 通过 Register 进行基本认证

Selenium 4 引入了 `Register Basic Auth`^(²⁸) 功能，用于通过 CDP 实现处理基本认证。这仍处于实验阶段，并且不同语言绑定的语法差异很大。除 Ruby 外，其他语言中的此功能相当复杂。

```csharp
[TestMethod]
public async Task TestRegisterBasicAuth() {
    NetworkAuthenticationHandler handler = new NetworkAuthenticationHandler()
    {
        UriMatcher = (d) => d.Host.Contains("zhimin.com"),
        Credentials = new PasswordCredentials("agileway", "SUPPORTWISE15")
    };
    INetwork networkInterceptor = driver.Manage().Network;
    networkInterceptor.AddAuthenticationHandler(handler);
    await networkInterceptor.StartMonitoring();
    driver.Navigate().GoToUrl("http://zhimin.com/books/bought-learn-ruby-programming-by-examples");
    driver.FindElement(By.LinkText("Download"));
}
```

请注意方法签名中的 `async Task`，如果方法中使用了 `await` 关键字。我们仍然推荐使用第 13 章和第 16 章中的方法来传递基本认证。

## 打印为 PDF

将网页直接导出为 PDF 文件。

```csharp
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/image-map.html");
PrintOptions printOptions = new PrintOptions
{
    Orientation = PrintOrientation.Portrait
};
// 打印
PrintDocument printDocument = driver.Print(printOptions);
// 保存到文件
printDocument.SaveAsFile("/tmp/sample.pdf");
```

请注意，此新功能仅在**无头模式**下有效。

```csharp
ChromeOptions chromeOptions = new ChromeOptions();
chromeOptions.AddArguments("headless");
driver = new ChromeDriver(chromeOptions);
```

## 保存元素截图

在第 14 章中，我们展示了如何使用 `((ITakesScreenshot)driver).GetScreenshot()` 来截取页面截图并保存到文件。Selenium 4 还允许您截取**网页元素**的截图。

```csharp
driver.Navigate().GoToUrl(TestHelper.SiteUrl() +  "/coupon.html");
driver.FindElement(By.Id("get_coupon_btn")).Click();
System.Threading.Thread.Sleep(1000);
WebElement elem = (WebElement) driver.FindElement(By.Id("details"));
Screenshot screenshot =  elem.GetScreenshot();
screenshot.SaveAsFile("/tmp/coupon.png", ScreenshotImageFormat.Png);
```

请注意此处强制转换为 `(WebElement)`。如果您使用 `var elem = ...` 或 `IWebElement elem = ...`，则无法调用 `elem.GetScreenshot()`。

## 驱动 Shadow DOM 内部的元素

Shadow DOM（文档对象模型）是网页中一个**自包含**的 Web 组件。从测试角度来看，Shadow DOM 中的元素与页面 DOM 是分离的。一个 Shadow DOM 树以一个**影子根**（shadow root）开始。

默认情况下，自动化驱动程序处理的是主页面 DOM。标准的 WebDriver `driver.FindElement` 无法驱动 Shadow DOM 内部的 Web 元素。

解决方案是先找到影子根，然后执行 `shadowRoot.FindElement`。

![](img/395095_3_En_23_Fig4_HTML.jpg)

两张截图分别展示了左侧的对话框和右侧的代码片段。对话框显示了一个包含 5 个项目的可编辑列表以及一个用于添加新项目的输入框。代码片段表示在 `wcContainer svelte-` 类下的元素。

图 23-4

`#shadow-root`

1.  **找到影子根元素。**

让我们使用 Luigi Fiddle 演示页面^((29)) 进行说明。

在 Chrome 中打开“检查元素”（或其他浏览器的等效功能）。查看页面，有一个突出的元素*（不是标签）*：`shadow-root (open)`（在图 23-4 中高亮显示）。

影子根的父标签称为**影子宿主**（shadow host）；在上面的例子中，它是 `<luigi-wc-2f77632f6c6973742e6a73>`。

它有点像框架（它有一个样式标签，但标准的 Selenium 定位器无法在其中找到任何元素）。

1.  **获取影子根（搜索上下文）。**

```csharp
// Selenium 4 方式
ISearchContext shadowRoot = elem_shadow_root.GetShadowRoot();
```

```csharp
IWebElement elem_shadow_root = driver.FindElements(
    By.XPath("//div[contains(@class, 'wcContainer svelte-')]/*[1]"))[0];
```

返回的 `shadowRoot` 是一个 `SearchContext`，这意味着您可以使用它在 Shadow DOM 内部搜索元素。

**使用 JavaScript 的旧方法**

在 Selenium 4 之前，您也可以使用 JavaScript 检索搜索上下文。

## 使用影子根查找并驱动其中的元素

```java
WebElement shadowHost = driver.findElement(By.cssSelector("#shadow_host"));
JavascriptExecutor jsDriver = (JavascriptExecutor) driver;
WebElement shadowRoot = (WebElement) jsDriver.executeScript("return arguments[0].shadowRoot", shadowHost);
```

```csharp
var inputElem = shadowRoot.FindElement(By.CssSelector("input.add-new-list-item-input"));
inputElem.SendKeys("Peach here I come!");
shadowRoot.FindElement(By.CssSelector("button.editable-list-add-item.icon")).Click();
```

请注意，您必须使用 `CssSelector` 定位器，因为 `Xpath` 定位器在影子根内不起作用。

## 相对定位器

相对定位器是 Selenium 4 中引入的，它提供了一种基于另一个元素的位置来查找元素的新方法。共有五种相对定位器：

*   左侧（Left）
*   右侧（Right）
*   上方（Above）
*   下方（Below）
*   附近（Near）

### 获取复选框右侧的元素

见图 23-5。

![一张截图高亮显示了一个复选框及其旁边的标签“Test automation products only”。](img/395095_3_En_23_Fig5_HTML.jpg)

图 23-5：位于文本“Test automation products only”右侧的复选框

**HTML：**

```html
Test automation products only
```

**使用相对定位器（右侧）的脚本：**

```csharp
var start_cell = driver.FindElement(By.Id("test_products_only_flag"));
var elem_label = driver.FindElement(RelativeBy.WithLocator(By.TagName("span")).RightOf(start_cell));
Assert.AreEqual("Test automation products only", elem_label.Text);
```

**XPath 替代方案：**

```csharp
elem_label = driver.FindElement(By.XPath("//input[@id='test_products_only_flag']/../span"));
// 或者，更好的方式
elem_label = driver.FindElement(By.XPath("//input[@id='test_products_only_flag']/following-sibling::*"));
```

### 获取复选框左侧的元素

见图 23-6。

![一张截图显示了一个包含“test-wise”和“when-wise”详细信息的表格。它高亮显示了文本右侧用于接受条款和条件的复选框。](img/395095_3_En_23_Fig6_HTML.jpg)

图 23-6：位于文本“I accept Terms and Conditions”右侧的复选框

```html
I accept Terms and Conditions
```

**使用相对定位器（左侧）的脚本：**

```csharp
var start_cell = driver.FindElement(By.Id("accept_terms"));
var elem_label = driver.FindElement(RelativeBy.WithLocator(By.TagName("span")).LeftOf(start_cell));
Assert.AreEqual("I accept Terms and Conditions", elem_label.Text);
```

### 查找多个元素

您也可以将 `FindElements` 与相对定位器一起使用。

```csharp
ReadOnlyCollection leftSpans = driver.FindElements(RelativeBy.WithLocator(By.TagName("span")).LeftOf(start_cell));
Assert.AreEqual(6, leftSpans.Count);
Assert.AreEqual("I accept Terms and Conditions", leftSpans[0].Text);
Assert.AreEqual("ClinicWise", leftSpans.Last().Text);
```

请注意返回元素的顺序。第一个是最近的。

**XPath 替代方案：**

```csharp
elem_label = driver.FindElement(By.XPath("//input[@id='accept_terms']/preceding-sibling::*"));
```

### 表格中的上方元素

见图 23-7。

![一张截图显示了一个包含产品、发布年份和 URL 详细信息以及点赞按钮的表格。它高亮显示了“Product”下的“SiteWise CMS”。](img/395095_3_En_23_Fig7_HTML.jpg)

图 23-7：产品表格。每行包含产品名称、发布年份和 URL

```html
ClinicWise
BuildWise
SiteWise CMS
TestWise
WhenWise
```

**使用相对定位器（上方）的脚本：**

```csharp
var start_cell = driver.FindElement(By.Id("sitewise"));
var the_above = driver.FindElement(RelativeBy.WithLocator(By.TagName("span")).Above(start_cell));
Assert.AreEqual(the_above.Text, "BuildWise");
```

您也可以在此处使用 `FindElements`。在这种情况下，返回的文本是 `["BuildWise", "ClinicWise", ...]`。

```csharp
ReadOnlyCollection above_cells = driver.FindElements(RelativeBy.WithLocator(By.TagName("span")).Above(start_cell));
Assert.AreEqual(3, above_cells.Count);
var cell_texts = above_cells.Select(s => s.Text).ToArray();
CollectionAssert.AreEqual(new string[]{"BuildWise", "ClinicWise", "Test automation products only" },
cell_texts);
```

请注意此处使用了 `CollectionAssert`。常规的 `Assert` 不适用于数组内容检查。

### 表格中的下方元素

下方定位器的工作方式相同。以下是一个展示相对定位器不成熟状态的例子。

假设您选择“2014”作为起始单元格（第 3 行，第 2 列）。预期的下方单元格是“2007”，对吗？然而，事实并非如此。

```csharp
var start_cell = driver.FindElement(By.XPath("//tr[3]/td[2]"));
Assert.AreEqual("2014", start_cell.Text);
var the_below = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).Below(start_cell));
Console.WriteLine("The below 2014 is "+the_below.Text); //=> 2018, exp: 2007
```

返回的文本是“2018”，即更下方的那个。为什么？坦白说，我们也不清楚。但在进行以下实验后，我们得出了一种解释。这次我们选择了“2007”（第 4 行第 2 列）。我们没有使用标签 `td`，而是使用了 `td` 内部的标签 `span`。

```
var span_cell = driver.FindElement(By.XPath("//tr[3]/td[2]/span"));
Assert.AreEqual("2014", start_cell.Text);
the_below = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).Below(span_cell));
Assert.AreEqual("2007", the_below.Text);
```

这次成功了。有些人可能认为这只是一个变通方法，但之前的例子确实不正确。我同意。请记住，相对定位器仍然是*相对*较新的功能。

趁此机会，我们来找找它的其他相邻元素。

```
var start_cell = driver.FindElement(By.XPath( "//tr[4]/td[2]/span"));
Assert.AreEqual("2007", start_cell.Text);
var the_above = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).Above(start_cell));
var the_below = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).Below(start_cell));
var the_left = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).LeftOf(start_cell));
var the_right = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).RightOf(start_cell));
Assert.AreEqual("2014", the_above.Text);
Assert.AreEqual("2018", the_below.Text);
Assert.AreEqual("TestWise", the_left.Text);
Assert.AreEqual("https://testwisely.com/testwise", the_right.Text);
```

**XPath 替代方案:**

```
driver.FindElement(By.XPath("//table[@id='grid']//tr[4]/td[2]")).Text; //=>2017
driver.FindElement(By.XPath("//table[@id='grid']//tr[3]/td[2]")).Text; //=> 2014 (上方)
driver.FindElement(By.XPath("//table[@id='grid']//tr[5]/td[2]")).Text; //=> 2018 (下方)
driver.FindElement(By.XPath("//table[@id='grid']//tr[4]/td[1]")).Text; //=> TestWise (左侧)
driver.FindElement(By.XPath("//table[@id='grid']//tr[4]/td[3]")).Text;
// => https://testwisely.com/testwise (右侧)
```

## Near

见图 23-8。

![img/395095_3_En_23_Fig8_HTML.jpg](img/395095_3_En_23_Fig8_HTML.jpg)

一张截图展示了一个包含 When wise 的 URL 和发布年份详情的表格。它显示了当前页码为 2，位于上一页和下一页选项之间。

图 23-8

搜索结果的第二页。当前页（2）在“上一页”和“下一页”链接旁边被高亮显示。

**HTML:**

```
First
Prev 2 Next
Last
```

**使用相对定位器 (near) 的脚本:**

```
var start_cell = driver.FindElement(By.Id("current-page"));
ReadOnlyCollection neighbours = driver.FindElements(RelativeBy.WithLocator(By.TagName("a")).Near(start_cell));
Assert.AreEqual(2, neighbours.Count);
var cell_texts = neighbours.Select(s => s.Text).ToArray();
CollectionAssert.AreEqual(new string[]{"Prev", "Next"}, cell_texts);
```

然而，我们在 `neighbours.Count` 上遇到了一个“System.NullReferenceException: Object reference not set to an instance of an object”异常。类似的 Ruby 测试脚本则运行正常。

你可以通过提供距离约束来定义“邻近度”。

```
neighbours = driver.FindElements(RelativeBy.WithLocator(By.TagName("a")).Near(start_cell, 145));
cell_texts = neighbours.Select(s => s.Text).ToArray();
CollectionAssert.AreEqual(new string[]{"Prev", "Next", "First"}, cell_texts);
// 增加更多距离，这次是上面的链接
neighbours = driver.FindElements(RelativeBy.WithLocator(By.TagName("a")).Near(start_cell, 208));
cell_texts = neighbours.Select(s => s.Text).ToArray();
CollectionAssert.AreEqual(new string[]{"Prev", "Next", "First",
"https://whenwise.com", "http://sitewisecms.com",
"https://testwisely.com/testwise"}, cell_texts);
Assert.IsFalse(cell_texts.Contains("Last"));
```

## 总结

就个人而言，我们不会在我们的测试脚本中使用相对定位器，至少目前不会。正如你在上面的例子中所看到的，邻近度计算并不总是准确的。Selenium 项目负责人 Simon Stewart 在他的 Selenium 4 大师班^(³⁰)中也分享了同样的观点。

## 脚注

24. Selenium DevTools

Google Chrome 的 DevTools 使用一种称为 Chrome DevTools 协议（简称 CDP）的协议，供开发者调试 Web 应用和分析网页性能。顾名思义，CDP 并非为测试而设计。此外，其 API 的稳定性可能有所不同，因为其功能与所使用的 Chrome 浏览器的特定版本密切相关。

## WebDriver BiDi

是一个正在开发中的浏览器自动化协议，旨在结合经典的 WebDriver 和 CDP 用于测试目的。WebDriver BiDi 对 Web 自动化工程师意味着什么？你可以使用它来访问浏览器的底层控制。支持 DevTools 的 Selenium v4 版本被称为 Selenium DevTools。考虑到前面提到的 CDP 问题，建议谨慎使用它。

要在你的脚本中使用 CDP，首先需要导入其库。请注意这里的版本号。

```
using OpenQA.Selenium.Chrome;
using OpenQA.Selenium.DevTools;
// 替换版本号以匹配 Chrome 版本
using OpenQA.Selenium.DevTools.V115.Emulation;
using OpenQA.Selenium.DevTools.V115.Network;
using OpenQA.Selenium.DevTools.V115.Browser;
```

CDP 功能被分类到不同的组中，包括 Emulation、Network、Browser 等。在管理和调整浏览器行为方面，CDP 拥有强大的能力。

重要提示：许多 CDP 功能是实验性的（即未完全实现或可能不稳定）。所以请记住这一点。我们建议坚持使用 Selenium WebDriver 作为主要选择，并将 CDP 作为最后的手段。

在本章中，我们将展示一小部分 CDP 示例。一旦你掌握了概念和语法，就可以探索并利用广泛的 CDP 功能^(³¹)。

## 模拟浏览器崩溃

首先，让我们探索一个简单的任务：使浏览器崩溃。坦率地说，我们不确定这在测试自动化领域有什么实际应用；我们选择这个例子是因为它简单易懂。

```
using OpenQA.Selenium.Chrome;
using OpenQA.Selenium.DevTools;
// ...
[TestMethod]
public void TestBrowserCrash() {
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Browser.Crash();
System.Console.WriteLine("Still can reach here, browser is gone");
}
```

如你所见，脚本语法相当复杂。经验丰富的测试人员会担心 CDP 版本号被硬编码在 `OpenQA.Selenium.DevTools.V115` 中。我们也不喜欢这样。

话虽如此，这似乎只影响 C#，因为 Ruby 中的 Selenium DevTools 提供了更简洁的语法。

```
require "selenium/devtools"
#...
driver.devtools.browser.crash
```

这里没有固定的版本号，这样更好。

我们在这里包含 Ruby 版本的原因不是为了语法比较。而是为了展示执行过程也可能存在差异。对于 Ruby 版本，在浏览器按指令崩溃后，它会挂起 30 秒，然后出现超时错误。C# 版本没有这种行为。

## CDP 发送命令

CDP 通过一组命令控制 Chrome 浏览器，这些命令列在 chromedevtools.github.io^(³²)（数量很多）。

你之前看到的 `DevToolsSessionDomains.Browser.Crash` 只是一个用于发送 `Browser.crash` CDP 命令的 C# 接口。理论上，你可以直接发送这些命令。事实上，这是我们在使用 Ruby 编写脚本时的首选方法。

```
begin
Timeout::timeout(3) {
driver.devtools.send_cmd("Browser.crash")
}
rescue Timeout::Error
end
```

然而，我们未能找到对应的 C# 示例。这是使用 CDP 时常见的挑战；其文档相对有限。如果读者知晓此类示例，请务必告知我们。在此先行致谢。

## 模拟地理位置

以下测试脚本模拟了一个 Chrome 浏览器会话，其地理位置设置为悉尼歌剧院：

```
[TestMethod]
public void TestGeoLocation() {
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
var geoLocationOverrideCommandSettings = new SetGeolocationOverrideCommandSettings();
// 设置为悉尼歌剧院
geoLocationOverrideCommandSettings.Latitude = -33.856159;
geoLocationOverrideCommandSettings.Longitude = 151.215256;
geoLocationOverrideCommandSettings.Accuracy = 1;
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Emulation.SetGeolocationOverride(geoLocationOverrideCommandSettings);
driver.Navigate().GoToUrl("https://my-location.org/");
System.Threading.Thread.Sleep(500);
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Sydney Opera House"));
}
```

如您所见，其语法不如第 18 章中的 JavaScript 版本理想。

## 模拟区域设置

以下脚本更改了 Chrome 浏览器的区域设置（语言设置）：

```
driver.Url = "https://www.localeplanet.com/support/browser.html";
Assert.IsFalse(driver.FindElement(By.TagName("body")).Text.Contains("オーストラリア東部標準時"));
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
SetLocaleOverrideCommandSettings localeSettings = new SetLocaleOverrideCommandSettings();
localeSettings.Locale = "ja_JP";
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Emulation.SetLocaleOverride(localeSettings);
driver.Navigate().GoToUrl("https://www.localeplanet.com/support/browser.html");
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("オーストラリア東部標準時"));
```

我们包含了两个断言（*之前和之后*）来验证模拟是否实际生效，这是一个良好的测试设计实践。

## 模拟时区

以下脚本为测试目的设置了 Chrome 浏览器的时区：

```
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
var timezoneSettings = new SetTimezoneOverrideCommandSettings();
timezoneSettings.TimezoneId = "Asia/Tokyo";
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Emulation.SetTimezoneOverride(timezoneSettings);
driver.Navigate().GoToUrl("https://whatismytimezone.com");
System.Threading.Thread.Sleep(1500);
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Japan Standard Time"));
```

## 网络拦截

以下脚本访问网页，但不加载图片和样式：

```
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Network.Enable(new Network.EnableCommandSettings());
domains.Network.SetBlockedURLs(new Network.SetBlockedURLsCommandSettings()
{
Urls = new string[] { "*://*/*.css", "*://*/*.jpg", "*://*/*.png" }
});
driver.Url = "https://whenwise.agileway.net";
System.Console.WriteLine("页面已显示，但没有图片和样式");
```

## 网络延迟

首先，一个实用小贴士。我们不喜欢使用 CDP 版本号，多次出现就更糟了。创建别名的一个简单方法如下：

```
// 替换版本号以匹配 Chrome 版本
using Network = OpenQA.Selenium.DevTools.V115.Network;
```

以下测试脚本验证了添加网络延迟后，网页加载速度确实变慢：

```
using System.Diagnostics; // 使用 StopWatch
// ...
[TestMethod]
public void TestNetworkLatency() {
// 预热服务器
driver.Navigate().GoToUrl("https://travel.agileway.net");
Stopwatch sw1 = new Stopwatch();
sw1.Start();
driver.Navigate().GoToUrl("https://travel.agileway.net");
sw1.Stop();
long timing1 =  sw1.ElapsedMilliseconds;
Console.WriteLine("正常操作: " + timing1 + " (毫秒)");
var domains = devToolsSession.GetVersionSpecificDomains();
var networkSettings = new OpenQA.Selenium.DevTools.V115.Network.EmulateNetworkConditionsCommandSettings();
networkSettings.Latency = 3000;
domains.Network.EmulateNetworkConditions(networkSettings);
Stopwatch sw2 = new Stopwatch();
sw2.Start();
driver.Navigate().GoToUrl("https://travel.agileway.net");
sw2.Stop();
long timing2 =  sw2.ElapsedMilliseconds;
Console.WriteLine("带延迟操作: " + timing2 + " (毫秒)");
Assert.IsTrue( timing2 > 3000);
Assert.IsTrue( timing2 > timing1);
Assert.IsTrue( (timing2 - timing1) > 2000 ); // 未设置为 3000，以允许一些网络波动
}
```

我们使用了 `StopWatch.ElapsedMilliseconds` 进行计时。

## 安全性：忽略证书错误

当您访问存在证书错误的网页时，通常会显示一个警告页面。您可以通过指示 CDP（Chrome DevTools 协议）忽略证书错误来绕过此警告。

```
public void TestIgnoreCertificateErrors() {
driver.Url = "https://expired.badssl.com";
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("您的连接不是私密连接"));
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
SetIgnoreCertificateErrorsCommandSettings securitySettings = new SetIgnoreCertificateErrorsCommandSettings();
securitySettings.Ignore = true;
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Security.Enable();
domains.Security.SetIgnoreCertificateErrors(securitySettings);
driver.Navigate().GoToUrl("https://expired.badssl.com");
Assert.IsFalse(driver.FindElement(By.TagName("body")).Text.Contains("您的连接不是私密连接"));
}
```

## 脚注

## 25. Selenium Grid

质量保证工程师使用测试集成开发环境（IDE）开发 Selenium WebDriver 测试，并随后在此 IDE 中执行单个测试。然而，当需要运行大量耗时的 UI 测试时，建议使用专为执行和反馈管理设计的工具。Selenium Grid 就是这样一个工具。它由 Selenium 核心团队提供。Selenium Grid，以前称为 Selenium Remote Control (RC) Server，允许测试人员使用他们偏好的语言编写 Selenium 测试，并在另一台机器上执行。这里的“远程”意味着测试脚本和目标浏览器可能不在同一台机器上。在本章中，我们将向您展示如何在 Selenium Grid 中设置和运行测试。

远程 Selenium 执行由两部分组成：服务器和客户端。

*   **Selenium 服务器**：一个 Java 服务器，能够自动启动、驱动和关闭浏览器，目标浏览器需安装在机器上。

*   **客户端库**：使用某种语言绑定的测试脚本，例如 Ruby、Java、C# 或 Python。

### Selenium Server Standalone

请确保您已首先安装 Java 运行时环境（JRE）。C# 工程师们，我们知道你们中有些人对于使用竞争语言有何感受。据我们所知，Selenium Grid 服务器仅用 Java 实现。但这不会影响运行用不同语言编写的测试，我们稍后将向您展示这一点。

从 Selenium 下载页面^(³³) 下载 Selenium Server（`selenium-server-{VERSION}.jar`），并将其放置在安装了您要运行测试的浏览器的计算机上。然后使用以下命令启动服务器（以独立模式）：

```
java -jar selenium-server-4.11.0.jar standalone --port 1234
```

服务器就绪时的示例输出：

```
...
INFO [Standalone.execute] - Started Selenium Standalone 4.11.0 (revision 040bc5406b): http://192.168.1.27:1234
```

### 在远程机器上执行测试

**前提条件**：

*   确保 Selenium Server 已启动并正在运行。

*   记下服务器机器的 IP 地址及其运行端口。

    如果你刚刚启动服务器，该信息会打印在最后一行。

将现有的本地 Selenium 测试（在本地浏览器上运行）更改为远程 Selenium 测试（在远程浏览器上运行）非常简单。只需按如下方式更新 `Selenium::WebDriver` 的初始化：

```
using OpenQA.Selenium.Remote;
// ...
ChromeOptions opts = new ChromeOptions();
IWebDriver driver = new RemoteWebDriver(new Uri("http://localhost:1234"), opts);
driver.Navigate().GoToUrl("https://whenwise.agileway.net");
Assert.AreEqual("WhenWise - Booking Made Easy", driver.Title);
```

只需将 `driver = new ChromeDriver();` 替换为上面的两行代码。

### 设置 Selenium Grid

Selenium Grid 允许你并行运行 Selenium 测试，以缩短执行时间。Selenium Grid 使用一个 **hub** 和多个 **节点**。

1.  **启动 hub。**

Hub 接收测试请求并将其分发到节点。

```
java -jar selenium-server-4.11.0.jar hub
```

示例输出：

![](img/395095_3_En_25_Fig1_HTML.jpg)

一张截图展示了 Selenium Grid 的 Web 界面。左侧面板包含概览、会话和帮助选项，以及队列大小和并发数的值。主屏幕显示 URL 和类别。

图 25-1

Grid 的 Web 界面

1.  **启动节点。**

节点运行从 hub 接收到的测试。以下是启动节点的命令（在此示例中，我们在与 hub 相同的机器（macOS）上运行节点）：

```
java -jar selenium-server-4.11.0.jar node --hub http://192.168.1.27:4444
```

示例输出：


```
[NodeServer.createHandlers] - Reporting self as: http://192.168.1.27:5555
[NodeOptions.getSessionFactories] - Detected 12 available processors
[NodeOptions.discoverDrivers] - Discovered 3 driver(s)
[NodeOptions.report] - Adding Firefox for {"browserName": "firefox"} 12 times
[NodeOptions.report] - Adding Chrome for {"browserName": "chrome"} 12 times
[NodeOptions.report] - Adding Safari for {"browserName": "safari"} 1 times
[Node.] - Binding additional locator mechanisms: name, id, relative
[NodeServer$1.start] - Starting registration process for node id 4faa612e-...
[NodeServer.execute] - Started Selenium node 4.0.0 : http://192.168.1.27:5555
[NodeServer$1.lambda$start$1] - Sending registration event...
[NodeServer.lambda$createHandlers$2] - Node has been added
```

你可以在另一台机器（Windows）上运行相同的命令，以向此网格系统添加一个新节点。

```
java -jar C:\Users\CIO\Downloads\selenium-server-4.11.0.jar node --hub http://192.168.1.27:4444
```

请注意输出中不同的节点 IP 地址。

```
[NodeServer.execute] - Started Selenium node 4.11.0 (revision 040bc5406b): http://192.168.1.224:5555
[NodeServer$1.lambda$start$1] - Sending registration event...
[NodeServer.lambda$createHandlers$2] - Node has been added
```

## 2. 查看 Grid

访问 `http://192.168.1.27:4444/ui` 查看 Grid 的 Web 界面。参见图 25-1。

```
INFO [Hub.execute] - Started Selenium Hub 4.11.0 (revision 040bc5406b): http://192.168.1.27:4444
```

如你所见，那里显示了两个节点（一个 macOS 和一个 Windows，以及它们的 IP 地址）。

## 使用 Selenium Grid 运行测试

这非常简单；你只需更改测试脚本中的一行，将 `RemoteWebDriver` 指向 hub 即可。

```java
public void TestSeleniumGridHubChrome() {
// server started with
//    java -jar selenium-server-4.11.0.jar hub
// and at least one grid node up running
ChromeOptions opts = new ChromeOptions();
IWebDriver driver = new RemoteWebDriver(new Uri("http://192.168.1.27:4444/"),
opts);
driver.Navigate().GoToUrl("https://whenwise.agileway.net");
Assert.AreEqual("WhenWise - Booking Made Easy", driver.Title);
driver.Quit();
}
```

然后，像往常一样运行测试：在 Visual Studio Code 中、从命令行或在持续测试服务器中（参见下一章）。

测试将在其中一个节点上运行。可以在 Grid 的会话页面上查看分配情况，如图 25-2 所示。

![img/395095_3_En_25_Fig2_HTML.jpg](img/395095_3_En_25_Fig2_HTML.jpg)

一张截图显示了顶部的 URI 以及 2 个类别。它指示会话值为 1，最大并发数为 2，以及一个进度条显示完成 50%。

**图 25-2** 当有一个活动会话时的 Selenium Grid 会话页面

敏锐的读者可能会想知道如何管理 Selenium Grid 中的测试执行。例如，上次运行是在 Windows 10 节点上，那么如何让它针对 macOS 节点上的 Firefox 运行呢？为此，请在浏览器选项中指定 `PlatformName`。

```java
public void TestSeleniumGridHubFirefox() {
FirefoxOptions opts = new FirefoxOptions();
opts.PlatformName = "macOS";
IWebDriver driver = new RemoteWebDriver(new Uri("http://192.168.1.27:4444/"),
opts);
// ...
}
```

坦率地说，我们对 Selenium Grid 的接触有些有限，因为我们发现 Selenium Grid 虽然能用，但很复杂，而且缺乏持续测试所需的一些关键功能（见下文）。我们遇到过一些公司尝试使用 Selenium Grid 的案例，但这些尝试都没有成功。我们一直在使用 BuildWise^(³⁴)，一个免费开源的持续测试服务器，来管理 Selenium 测试执行。

## Selenium Grid 的问题

根据我们的经验，许多项目使用 Selenium Grid 仅仅是为了跨浏览器测试，而不是功能回归测试，后者要更具挑战性。我认为 Selenium 团队也意识到了这一点。“*Selenium Grid 4 是一个全新的实现，不共享之前版本的代码库*”（来自官方文档^(³⁵)）。

在我们看来，即使 v4 有所改进，Selenium Grid 仍然存在一些问题：

*   **复杂性**

对于每个 Selenium Grid 节点，你需要通过指定命令行参数或 JSON 文件来配置节点。详情请查看 Grid Wiki 页面^(³⁶)。

我们的理解是，将测试推送到 hub 后，hub 会根据配置处理其余部分。我们的经验告诉我们，这好得令人难以置信。

*   **控制非常有限**

Selenium Grid 带有一个可通过 Web 访问的控制台，在我们看来，它在查看测试执行状态（如输出和历史记录）以及控制测试执行（如取消和重新分配）方面非常基础（即使是在 Selenium Grid 4 中）。

*   **缺乏反馈**

UI 测试需要时间执行。更多的测试意味着更长的执行时间。Selenium Grid 的分布式模型旨在减少这一点。除了原始执行时间，还有反馈时间。团队希望在一个节点上完成测试执行后立即看到测试结果。更好的是，当我们将整个测试套件传递给 hub 时，它会“智能地”先运行新的或上次失败的测试。在我们看来，Selenium Grid 在这方面有所欠缺。

*   **缺乏重跑**

在理想世界中，所有测试每次都能按预期执行。但现实中，有很多因素会影响测试执行：

*   测试语句没有等待足够长的时间让 AJAX 请求完成（服务器负载）

*   浏览器崩溃（这种情况会发生）

*   节点磁盘空间不足

*   病毒扫描进程在后台启动

*   Windows 自动安装更新

*   …

在这种情况下，将失败的测试重新分配给另一个节点，可能会挽救一次原本可能成功的运行。

我们的观点是，我们可以快速搭建一个演示，使用 Selenium Grid 在不同节点（使用不同浏览器）上运行测试，这可能会给观众留下深刻印象。然而，当你有大量 UI 测试时，情况就完全不同了。整个过程需要简单、稳定、灵活，并且（非常重要的一点是）能够快速提供反馈。

本着敏捷的真正精神，如果有测试失败，则不应允许任何代码签入。这给 QA 工程师带来了很大压力，他们需要在频繁的应用程序变更中，维护一套高度可靠且有效的自动化 UI 测试套件。


通常，人们会将 Selenium Grid 与分布式测试执行和跨浏览器测试联系起来。然而，我们认为这种看法是不准确的，因为这两项活动是独立的，并非内在关联。分布式测试执行可以加速测试过程（可能针对单一浏览器类型），而跨浏览器测试则确保应用程序在各种浏览器上的兼容性。

随着 Google Chrome 和 Microsoft Edge 等基于 Chromium 的浏览器在桌面浏览器市场份额中占据主导地位，跨浏览器测试的重要性已经降低。对于大多数软件项目来说，仅在 Chrome 上执行端到端（E2E）测试通常就足够了。这与当前的普遍情况相符。

因此，Selenium Grid 的重要性在于其分布式测试执行的能力。我们强烈主张，应将带有反馈的 UI 测试执行集成到稳健的 CI 流程中。然而，像 Jenkins 这样的传统 CI 服务器是为运行单元测试和集成测试而设计的，这使得它们不太适合 E2E UI 测试。

尽管 Selenium Grid 是为执行 Selenium 测试而设计的，但我们注意到它在软件项目中很少被使用。一个促成因素是它与 CI 服务器存在显著差异，使其与 CI/CD 管道的概念不太契合。那么，执行 UI 测试套件的解决方案是什么呢？我们认为是一种持续测试服务器，这将是下一章的主题。

## 脚注

26. 持续测试

端到端（E2E）测试自动化只有在我们定期频繁执行整个测试套件以获得快速反馈时，才真正有用。显然，在 Visual Studio Code 和 TestWise 等 IDE 中频繁执行整个套件是不切实际的。相反，我们会在持续测试服务器中定期运行一套 E2E 测试，并使所有团队成员都能访问测试报告。

术语“持续测试”（简称 CT）源自 DevOps。根据维基百科，持续测试是“作为软件交付管道的一部分执行自动化测试的过程，以获取与软件发布候选版本相关的业务风险的即时反馈。”我们对 CT 的解释是：“在新构建上频繁运行自动化端到端（UI）测试作为回归测试。如果所有测试通过，软件即可准备生产发布。如果存在测试失败，团队必须根据反馈迅速采取行动。”

本书包含 200 多个测试配方，本质上形成了一个全面的测试套件。在本章中，我们将演示如何频繁执行这些测试。图 26-1 描述了在 BuildWise CT 服务器中执行所有 214 个配方测试的过程。

![img/395095_3_En_26_Fig1_HTML.jpg](img/395095_3_En_26_Fig1_HTML.jpg)

一张截图显示了一个成功的构建哈希 7193，用于 selenium 配方 C Sharp 第三版，于 2023 年 9 月 4 日启动。它包含了构建步骤、214 个测试的测试结果以及特定测试用例的执行详情。

图 26-1

BuildWise CT 服务器中本书所有配方的测试结果

只需点击一个按钮（在 BuildWise 的 Web UI 上），我们就能在大约 7 分钟内获得一份测试报告。

**注意**

BuildWise CT 服务器是 100% 开源的，由 Zhimin Zhan 使用 Ruby 开发。它荣获了 2018 年国际 Ruby 奖二等奖。

BuildWise 支持所有主流平台。虽然我们在之前的章节中主要使用了 macOS，但在本次练习中，我们将演示在 Windows 上的设置过程，因为通常认为 Windows 是服务器配置要求更高的平台。我们建议你按照本章提供的说明，在你的计算机上设置一台 BuildWise CT 服务器。

## CI 与 CT

毫无疑问，一些读者可能对持续测试（CT）与持续集成/持续交付（CI/CD）之间的区别感到好奇。对这个主题的深入探讨超出了本书的范围。请参考 Zhimin Zhan 所著的 *《实用持续测试》* 以获得全面理解。不过，在本节中，我们将提供一个简要的比较。见图 26-2。

![img/395095_3_En_26_Fig2_HTML.jpg](img/395095_3_En_26_Fig2_HTML.jpg)

一张表格展示了 CI 与 CT 之间的比较。CI 由开发人员在 Jenkins 等 CI 服务器上执行短时长的白盒测试。持续测试则面向整个团队，并在专用的 CT 服务器（BuildWise）上执行更长时间的黑盒测试。

图 26-2

持续集成与持续测试的对比表

图 26-3 展示了我们偏好的方式，即在一个团队内同时使用 CI 和 CT，但各有侧重。

![img/395095_3_En_26_Fig3_HTML.jpg](img/395095_3_En_26_Fig3_HTML.jpg)

一个流程图展示了 CI 和 CT 的流程。它从开发人员将代码和单元测试检入到 Git 开始。CI 服务器上的 Jenkins 触发流程，随后 CT 服务器上的 BuildWise 启动端到端和 UI 测试。单元测试和集成测试运行，涉及整个团队。

图 26-3

图示说明了团队内 CI 和 CT 流程之间的差异。软件开发工程师（SDE）与 CI 服务器交互，而测试软件工程师（SET）则在 CT 服务器上运行 UI 测试，供整个团队查看和访问。

## 准备工作

本质上，在进行测试时，CI 或 CT 服务器通过从命令行运行自动化测试来启动一个流程，随后在其用户界面中显示测试结果。因此，你首先需要关注的是理解如何从命令行执行测试。

### 在 Git 中管理源代码控制测试脚本

与程序员存储代码的方式类似，自动化测试脚本也需要在版本控制系统（如 Git）中进行管理。如果你不熟悉 Git（用于版本控制），你应该去学习它；事实上，这对于 CT 来说是必需的。网上有很多 Git 教程。我们建议使用命令行操作 Git。请参考《测试人员 Git 版本控制 10 分钟指南^(³⁷)》以快速入门。

**获取示例 Selenium WebDriver 测试脚本并运行它们。请参见** **图** **26-4****。**

![img/395095_3_En_26_Fig4_HTML.png](img/395095_3_En_26_Fig4_HTML.png)

一条命令使用 `cd` 将目录切换到工作目录，并将 GitHub 仓库 URL 的内容克隆到一个名为 `buildwise-samples` 的本地文件夹中。

图 26-4

从命令行克隆 BuildWise 示例测试脚本仓库

```
> cd c:\work
> git clone https://github.com/testwisely/buildwise-samples.git
```

检出的目录是 `C:\work\buildwise-samples`。此文件夹包含一组用于不同框架的测试项目；`e2e-vstest-selenium` 是用于 Selenium C# 的项目。我们将 `C:\work\buildwise-samples\e2e-vstest-selenium` 称为 `%TEST_PROJECT`。

### 编译测试脚本

打开一个命令窗口，运行以下命令进入包含 `xxx.csproj` 文件的测试项目文件夹：

```
> cd %TEST_PROJECT%
```

编译测试脚本。我们习惯先进行清理。

```
> dotnet clean
> dotnet build
```

如果成功，这将在 `bin\Debug\net7.0` 目录下生成一个 `%PROJECT_NAME%.dll` 文件。

### 从命令行执行测试脚本

使用测试类名运行一个测试脚本。

```
> cd %TEST_PROJECT%
> dotnet test bin\Debug\net7.0\e2e-vstest-selenium.dll --filter e2e_vstest_selenium.LoginTest
```

你将在新的 Chrome 浏览器窗口中看到测试执行过程（*如果没有，请确保 chromedriver 已正确安装*）。以下是示例输出：

```
Determining projects to restore...
All projects are up-to-date for restore.
e2e-vstest-selenium -> ...\bin\Debug\net7.0\e2e-vstest-selenium.dll
Test run for .../bin/Debug/net7.0/e2e-vstest-selenium.dll (.NETCoreApp,Version=v7.0)
Microsoft (R) Test Execution Command Line Tool Version 17.5.0 (x64)
Copyright (c) Microsoft Corporation.  All rights reserved.
Starting test execution, please wait...
A total of 1 test files matched the specified pattern.
Passed!  - Failed:     0, Passed:     2, Skipped:     0, Total:     2, Duration: 8 s
- e2e-vstest-selenium.dll (net7.0)
```

如果提供绝对路径，你也可以从任意文件夹运行。

```
> dotnet test %MY_TEST_PROJECT%\bin\Debug\net7.0\SeleniumRecipesCSharp.dll --filter e2e_vstest_selenium.FlightTest
```

**注意**

你也可以使用 `vstest.console` 命令执行 C# 测试。

`vstest.console SeleniumRecipes.dll /Tests:TestSendSpecialKeys,TestModalDialog`

更多 `VSTest.Console` 选项，请访问微软文档。^(³⁸)

## 使用 JUnit XML 执行测试脚本

大多数（如果不是全部）CI/CT 服务器都会分析 JUnit 报告 XML 格式的测试结果。

```
> dotnet test bin\Debug\net7.0\e2e-vstest-selenium.dll --filter e2e_vstest_selenium.LoginTest --logger "junit;LogFilePath=./TestResults.xml"
```

你将找到一个生成的 `TestResults.xml` 文件，内容如下：

## 设置 BuildWise 服务器

详细说明可以在 Courtney Zhan 的 Medium 博客文章“逐步设置 BuildWise CT 服务器”中找到^(³⁹)。这里我们简要说明。

1.  **安装 Ruby。**

在 macOS 和 Linux 上使用包管理器（如 macOS 上的 `brew` 和 Linux 上的 `apt-get`）安装 Ruby 非常简单。

对于 Windows 平台，请使用 Windows 版 RubyInstaller。我们建议使用 Ruby + DevKit 3.2.2–1 (x64)。请按照屏幕上的说明进行操作。

2.  **下载 BuildWise 服务器并解压。**

访问 [`https://agileway.com.au/buildwise`](https://agileway.com.au/buildwise) 并下载服务器包（*一个 zip 文件*）。

将其复制到一个文件夹，例如 `c:\agileway`，右键单击并解压到该文件夹。在这种情况下，BuildWise 服务器将安装在 `c:\agileway\buildwise-2.3.5` 目录下。

3.  **启动 BuildWise 服务器。**

安装 BuildWise 服务器所需的库（在 Ruby 中称为 gems）。

```
> cd C:\agileway\buildwise-2.3.5
> bundle
```

这需要几分钟时间。完成后，运行 `bundle-startup-demo.bat`（在命令窗口中）以启动服务器。

```
> cd C:\agileway\buildwise-2.3.5
> bundle-startup-demo.bat
```

首次运行时，你会看到一大段文本滚动显示（图 26-5）。这是用于设置数据库（一次性操作）。

![](img/395095_3_En_26_Fig5_HTML.jpg)

在目录 `C:\agileway\buildwise-2.3.5` 中执行命令 `bundle-startup-demo.bat` 会启动一个进程。以下行描述了数据库迁移，创建一个包含 `id` 列的 `build_queues` 表。

图 26-5

运行 `bundle-startup-demo.bat` 后 BuildWise 首次启动

当你看到图 26-6 中所示的文本时，表示服务器已启动并正在运行。

![](img/395095_3_En_26_Fig6_HTML.jpg)

信息消息“INFO server abcde 12345 is starting, listening on http://0.0.0.0:3618, use control-C to stop”表示服务器已启动。

图 26-6

BuildWise 服务器已启动并准备就绪

在浏览器中打开 `http://localhost:3618`。见图 26-7。

![](img/395095_3_En_26_Fig7_HTML.jpg)

一个窗口提示用户通过 localhost 的 3618 端口访问 BuildWise。它要求输入登录凭据，建议使用默认登录名 `admin` 和密码 `buildwise`。

图 26-7

BuildWise 的主页

以默认用户身份登录（`admin / buildwise`）。

## 设置构建项目

BuildWise 使用项目（project）的概念来限定如何执行测试的设置和构建活动。点击“Create a New Project”按钮。按照图 26-8 所示填写设置。避免在项目名称/标识符中使用特殊字符（例如，使用 Sharp 代替 #）。

![](img/395095_3_En_26_Fig8_HTML.jpg)

在 BuildWise 中，用户正在为 Selenium C Sharp agile travel 创建一个新项目。选项包括从工作文件夹加载或手动指定。提供了项目名称、标识符和测试配置等详细信息。

图 26-8

BuildWise 的新建项目页面，包含一个 C# 项目的设置

其中重要的是工作文件夹（working folder）。请使用你刚从父级 Git 仓库检出的那个文件夹（位于本地磁盘上）。现在可以忽略“Test framework”下拉菜单。点击 Create 按钮。

进入项目设置（通过点击主页上的项目名称）。添加一个新步骤，将其命名为 `Compile`，并输入文本 `-f e2e-vstest-selenium/Rakefile build`。参见图 26-9。

![](img/395095_3_En_26_Fig9_HTML.jpg)

截图展示了 BuildWise 中的构建步骤。它允许添加新步骤，例如构建准备、编译、UI 测试，并指定要执行的命令或脚本。

图 26-9

在 BuildWise 的构建步骤中添加编译步骤

然后在“Build Steps”下的下拉菜单中选择 **VSTest (C#)**。然后，保存项目设置。

## 在 BuildWise 中运行一套 C# 测试

点击 Build Now 按钮开始在 BuildWise 中运行。你会看到几个黑色窗口弹出并消失，这些是 BuildWise 启动的进程，用于执行以下构建步骤：

1.  从父级 Git 仓库获取最新的测试脚本。

2.  编译测试脚本。

3.  执行每个 Selenium C# 测试脚本。

看到测试执行（在 Chrome 浏览器中）完成后，你将得到一个如图 26-10 所示的测试报告。

![](img/395095_3_En_26_Fig10_HTML.jpg)

一张 BuildWise 截图展示了 Selenium C Sharp agile travel 项目的成功构建哈希 7。一次构建包含两个测试脚本：一个航班测试和一个登录测试，并附有测试用例、执行时间和结果的详细信息。

图 26-10

BuildWise 成功的测试执行报告

### 魔法何在？

BuildWise 采用开放式设计。用户可以通过修改 `Rakefile`（Ruby 的标准构建文件）获得最大程度的控制。有关持续测试的更多信息，请参阅 Zhimin Zhan 的著作 *Practical Continuous Testing*^(⁴⁰)。

## 脚注

27. 案例研究

到目前为止，你已经在这本书中看到了超过 200 个针对单个 Web 测试操作的技巧。在本章中，我们将展示来自我博客的一系列完整测试场景，这些场景应用了你所学的技术。

### 验证图表生成

**测试用例：验证网页上图表是否成功生成**

图表是现代 Web 应用程序中的常见功能。像 HighCharts 这样的图表包通常以 SVG（可缩放矢量图形）格式生成图表。虽然我们可以手动直观地确认生成的图表，但如何在自动化测试脚本中完成此任务呢？

### 测试设计

1.  通过检查 `svg` 标签来验证图表是否存在。

2.  将图表保存到文件。

3.  验证图像文件（在自动化测试脚本中）。

4.  在 CT 服务器上直观检查图像文件。

### 测试步骤

1.  **验证图表是否存在。**

要确认图表是否存在，你必须确定指定的 `div` 标签是否实际包含了图表。在 HighCharts 中，你必须创建一个 `div` 并为其指定一个 ID，然后 HighCharts 会在那里渲染图表。

以下是一个简单的 JavaScript 示例，它通常会在 `#chart-container` div 中生成一个 Highcharts 图表：

```javascript
Highcharts.chart('chart-container', {
    chart: {
        type: 'area'
    },
    xAxis: {
        categories: ['Jan', 'Feb', 'Mar']
    },
    series: [{
        data: [29.9, 71.5, 106.4]
    }]
});
```

加载网页时，你会注意到图表并不存在。以下测试脚本验证了这一点：

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/dynamic-chart.html");
try {
    driver.FindElement(By.TagName("svg"));
    Assert.Fail("The SVG should not existed yet");
} catch (OpenQA.Selenium.NoSuchElementException e) {
    Console.WriteLine("As expected");
}
```

点击 `Generate` 按钮后，上述 JavaScript 将渲染一个 SVG 图表。

现在查看页面源代码。你仍然看不到 `<svg>` 标签，但可以通过检查（右键单击页面并选择“检查”）找到它。以下测试脚本验证了这一点：

```
driver.FindElement(By.Id("gen-btn")).Click();
System.Threading.Thread.Sleep(1000); // 加载 JS
WebElement svg_elem = (WebElement) driver.FindElement(By.TagName("svg"));
```

## 2. 将图表保存为图像文件

这是验证图表的准备步骤。

```
Screenshot screenshot = svg_elem.GetScreenshot();
var savedChartPath = @"C:\temp\chart.png"
screenshot.SaveAsFile(savedChartPath, ScreenshotImageFormat.Png);
Assert.IsTrue(File.Exists(savedChartPath));
```

请注意，使用绝对路径并不好，但对于初次尝试来说是可以的。更好的方法是使用相对于测试脚本的路径。

```
savedChartPath = Path.Combine(Environment.CurrentDirectory, "chart.png");
```

由于 `C#` 是一种编译型语言，直接使用相对于测试脚本文件的路径是不可行的。相反，你可以利用测试执行启动时的当前目录，通常形式为 `{PROJECT}/bin/Debug/net7.0`。

## 3. 验证图像文件

你将图表保存为名为 `svg.png` 的文件，但无法保证它是一个有效的图像。

以下测试脚本尝试加载保存的图像文件并验证其是否为有效图像。如你所知（从 HTML 中），图表高度为 400 像素。这是检查保存图像的一个充分标准。

**注意**：`System.Drawing.Image`（通过 NuGet 添加 `System.Drawing.Common`）仅适用于 Windows 平台，这有点令人惊讶。

```
if (OperatingSystem.IsWindows()) {
    System.Drawing.Image img = System.Drawing.Image.FromFile(savedChartPath);
    Console.WriteLine("Width: " + img.Width + ", Height: " + img.Height);
    Assert.AreEqual(400, img.Height);
}
```

## 4. 在 CT 服务器上查看图像文件

自动化测试脚本在第 3 步之后完成。你还可以做得更好，让所有团队成员都能访问保存的图像文件。如果你希望其他团队成员（例如业务分析师）验证图表内容，这将非常有用。

如何实现这一点？将测试脚本与其他脚本一起在 BuildWise CT 服务器上运行。

在 BuildWise 中，你可以在项目设置下指定要归档的文件或目录。参见图 27-1。

![图 27-1 BuildWise 的归档文件设置](img/395095_3_En_27_Fig1_HTML.jpg)

一条指令指定归档相对于项目根目录的文件或目录 `u-i-tests/tmp/chart.png`。可以列出多个文件或目录，并用分号分隔。

构建完成后，您可以点击“构建产物（Build artifacts）”下拉菜单，查看列出的图表图片链接。请参见图 27-2。

![图 27-2 在测试结果中查看 BuildWise 内的构建产物](img/395095_3_En_27_Fig2_HTML.jpg)

一张截图显示了关于一个始于 2022 年 3 月 6 日 12:00 的进程的信息。它包含了诸如变更日志、带有文件大小的构建产物以及该进程的持续时间（持续了 24 秒）等详细信息。

点击该链接后，您可以直接从 CT 服务器在浏览器中查看图表！请参见图 27-3。

![图 27-3 直接在 BuildWise 中查看特定的构建产物（chart.png）](img/395095_3_En_27_Fig3_HTML.jpg)

一个窗口屏幕显示了一个名为 `chart.png`、尺寸为 1184x400 的图表。该图表以图形方式展示了从一月到十二月每个月的标题、数值和系列。URL 指明了图表产物的位置。

### 测试脚本

```
// savedChartFilePath 在 [ClassInitialize] 中定义
[TestMethod]
public void TestSaveChart() {
    driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/dynamic-chart.html");
    try {
        driver.FindElement(By.TagName("svg"));
        Assert.Fail("SVG 应该还不存在");
    } catch (OpenQA.Selenium.NoSuchElementException e) {
        Console.WriteLine("符合预期");
    }
    driver.FindElement(By.Id("gen-btn")).Click();
    System.Threading.Thread.Sleep(1000); // 加载 JS
    WebElement svg_elem = (WebElement) driver.FindElement(By.TagName("svg"));
    Screenshot screenshot = svg_elem.GetScreenshot();
    screenshot.SaveAsFile(savedChartFilePath, ScreenshotImageFormat.Png);
    Assert.IsTrue(File.Exists(savedChartFilePath));
    // 添加 nuget System.Drawing.Common，该包仅支持 Windows
    if (OperatingSystem.IsWindows()) {
        System.Drawing.Image img = System.Drawing.Image.FromFile(savedChartFilePath);
        Console.WriteLine("宽度: " + img.Width + ", 高度: " + img.Height);
        Assert.AreEqual(400, img.Height);
    }
}
```

## 在画布上绘图

您可以使用 Selenium WebDriver 的高级用户交互 API 来模拟鼠标事件，从而在网页内的画布上绘图。我们将演示如何在 WhenWise 应用中的人体图表（背景图片）上绘制标记，具体操作如下：

![图 27-4 本案例研究的预期输出是一个添加了形状和文本的画布](img/395095_3_En_27_Fig4_HTML.jpg)

一张截图展示了与工单哈希 1 相关的服务图表。有一个进入绘图模式的选项，左侧卡通人物上有一个错误符号，右侧卡通人物上则显示语句“selenium web driver is the best”。

*   绘制一个圆形并将其移动到背部的颈部位置。
*   绘制一个十字。
*   在画布上添加一段文本。请参见图 27-4。

示例网站是 `https://whenwise.agileway.net`，这是一个综合性服务预订应用的沙箱（非生产环境）服务器。

### 测试步骤

1.  找到画布。
2.  将画布作为锚点。
3.  编写 Selenium 的高级用户交互 API 语句。

### 登录并进入画布页面

此测试脚本登录到 WhenWise 沙箱服务器：

```
driver.Manage().Window.Size = new System.Drawing.Size(1156, 764);
driver.Navigate().GoToUrl("https://whenwise.agileway.net/reset");
driver.FindElement(By.Id("email")).SendKeys("physio@biz.com");
driver.FindElement(By.Id("password")).SendKeys("test01");
driver.FindElement(By.Id("login-btn")).Click();
driver.Navigate().GoToUrl("https://whenwise.agileway.net/work_orders/1");
```

这些 Selenium 语句很直接。敏锐的读者可能会注意到“`/reset`”和“`/work_orders/1`”。是的，测试数据是在 WhenWise 中预置的。数据预置是测试自动化中一个重要但常被忽视的实践。这超出了本书的讨论范围。您只需要知道 WhenWise 沙箱服务器提供了一个数据重置功能，以便更快地进入特定的测试场景。

## 设置固定画布并选择锚点

就像任何涉及绘图的任务一样，保持画布大小一致至关重要。您可以通过将浏览器窗口配置为特定尺寸来实现这一点。

```
driver.Manage().Window.Size = new System.Drawing.Size(1156, 764);
```

在进行像素级绘图时，您需要一个起始点，称为锚点。

```
var elem = driver.FindElement(By.TagName("canvas"));
// 然后使用 elem.Location.X 和 elem.Location.Y
```

您之后使用的任何 X、Y 坐标都基于此锚点。

## 绘制圆形并移动它

与许多画布实现类似，有外部按钮可以将预定义的形状放置到画布上。以下语句点击一个按钮来添加一个圆形，如图 27-5 所示。

![](img/395095_3_En_27_Fig5_HTML.jpg)

一张截图显示了一个卡通人物的正面和背面视图，肩部上方绘制了一个深色圆形。

图 27-5

说明如何将圆形添加到画布。首先，插入圆形，然后将其拖拽到所需位置

```
driver.FindElement(By.Id("drawing-circle")).Click();
```

此步骤的主要任务是将圆形移动到特定位置，在本例中，是背部的颈部位置。

```
Actions builder = new Actions(driver);
builder.MoveToLocation(elem.Location.X + 40, elem.Location.Y + 40);
builder.ClickAndHold();
builder.MoveByOffset(450, 60);
builder.Release();
builder.Perform();
```

## 绘制十字（手绘模式）

进入绘图模式，然后绘制两条线。

```
driver.FindElement(By.Id("drawing-mode")).Click();
System.Threading.Thread.Sleep(500);
builder = new Actions(driver);
builder.MoveToLocation(elem.Location.X + 50, elem.Location.Y + 50);
builder.ClickAndHold();
builder.MoveByOffset(50, 50);
builder.Release();
builder.MoveToLocation(elem.Location.X + 100, elem.Location.Y + 50);
builder.ClickAndHold();
builder.MoveByOffset(-50, +50);
builder.Release();
builder.Perform();
```

## 添加文本

通过外部操作按钮调用此功能，然后在模态对话框中输入文本。

```
driver.FindElement(By.Id("drawing-text")).Click();
System.Threading.Thread.Sleep(500);
var elemTextBox = driver.FindElement(By.XPath("//div[@class='modal open']//input[@type='text' and contains(@id, 'modal-input-')]"));
elemTextBox.SendKeys("Selenium WebDriver is the best!");
driver.FindElement(By.XPath("//div[@class='modal open']/div[@class='modal-footer']/a[@data-name='confirm']")).Click();
```

## 测试脚本

```
[TestMethod]
public void TestDrawCanvas() {
    driver = new ChromeDriver();
    driver.Manage().Window.Size = new System.Drawing.Size(1156, 764);
    driver.Navigate().GoToUrl("https://whenwise.agileway.net/reset");
    driver.FindElement(By.Id("email")).SendKeys("physio@biz.com");
    driver.FindElement(By.Id("password")).SendKeys("test01");
    driver.FindElement(By.Id("login-btn")).Click();
    System.Threading.Thread.Sleep(500);
    driver.Navigate().GoToUrl("https://whenwise.agileway.net/work_orders/1");
    driver.FindElement(By.Id("work-charts")).Click();
    System.Threading.Thread.Sleep(1000);
    var elem = driver.FindElement(By.TagName("canvas"));
    // add the a circle shape
    driver.FindElement(By.Id("drawing-circle")).Click();
    System.Threading.Thread.Sleep(1000);
    // move it to the back neck position
    Actions builder = new Actions(driver);
    builder.MoveToLocation(elem.Location.X + 40, elem.Location.Y + 40);
    builder.ClickAndHold();
    builder.MoveByOffset(450, 60);
    builder.Release();
    builder.Perform();
    // draw X
    driver.FindElement(By.Id("drawing-mode")).Click();
    System.Threading.Thread.Sleep(500);
    builder = new Actions(driver);
    builder.MoveToLocation(elem.Location.X + 50, elem.Location.Y + 50);
    builder.ClickAndHold();
    builder.MoveByOffset(50, 50);
    builder.Release();
    builder.MoveToLocation(elem.Location.X + 100, elem.Location.Y + 50);
    builder.ClickAndHold();
    builder.MoveByOffset(-50, +50);
    builder.Release();
    builder.Perform();
    // add Text
    driver.FindElement(By.Id("drawing-text")).Click();
    System.Threading.Thread.Sleep(500);
    var elemTextBox = driver.FindElement(By.XPath("//div[@class='modal open']//input[@type='text' and contains(@id, 'modal-input-')]"));
    elemTextBox.SendKeys("Selenium WebDriver is the best!");
    driver.FindElement(By.XPath("//div[@class='modal open']/div[@class='modal-footer']/a[@data-name='confirm']")).Click();
}
```

在懒加载页面上进行自动化测试元素

一些现代网站现在使用懒加载（也称为渐进式加载）。

它们不是一次性加载页面上的所有内容，而是随着你的滚动而加载项目。这给测试自动化带来了挑战，因为你要控制的元素可能尚未显示。一个示例网站是 Substack。如果你在这个网站上向下滚动，你会注意到页面底部会重新加载更多文章。

测试设计

1.  在页面上查找元素。

2.  如果元素不存在，则向下滚动页面。

3.  重复步骤 1-2。

测试步骤

1.  **在页面上查找元素。**

如果以下测试步骤通过，则说明标题包含“Micro-ISV 01”的文章已显示在页面上。

```
driver.Navigate().GoToUrl("https://agileway.substack.com/archive");
driver.FindElement(By.PartialLinkText("Micro-ISV 01"));
```

那么，为什么在 `FindElement` 之后没有 `Click()` 呢？

这是因为我们希望停留在当前页面。实际上，这个 `FindElement` 语句是一个检查操作。

```
driver.FindElement(By.LinkText("Fake End-to-End Test Automation Clarified")).Click();
```

上述测试步骤会因以下错误消息而失败，因为这篇过去的文章尚未显示：

```
OpenQA.Selenium.NoSuchElementException: no such element: Unable to locate element: {"method":"link text","selector":"Fake End-to-End Test Automation Clarified"}
```

2.  **如果元素不存在，则向下滚动。**

因为元素尚不存在，所以持续向下滚动页面直到它显示出来。最简单的方法是向浏览器发送 Page Down 键。

```
driver.FindElement(By.TagName("body")).SendKeys(Keys.PageDown);
```

由于你不确定需要向下滚动的次数，你最初会设置一个相对较高的值，例如 100。请务必设置一个条件，在找到所需元素时退出循环。

```
for (int i = 1; i <= 100; i++) {
    Console.WriteLine("Scroll: " + i);
    driver.FindElement(By.TagName("body")).SendKeys(Keys.PageDown);
    System.Threading.Thread.Sleep(1000);
    try {
        driver.FindElement(By.PartialLinkText("Page Object Model is universally applicable"));
        // quit the loop if found
        break;
    } catch (OpenQA.Selenium.NoSuchElementException e) {
        // not found, continue
    }
}
```

此代码块将：

*   启动一个最多循环 100 次的循环。

*   向浏览器发送 Page Down 键。

*   等待一秒钟以加载。

*   尝试点击特定文章。

*   如果找到该文章，则退出循环（`break`）。

*   如果找不到该文章，则继续循环。

循环完成后，点击文章链接并断言你已进入文章页面。

```
driver.FindElement(By.PartialLinkText("Page Object Model is universally applicable")).Click();
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("a well-known test design pattern in test automation"));
```

使用自动化脚本生成用户指南

**自动化案例：为 WhenWise 注册页面生成用户指南。**

虽然 `Selenium WebDriver` 主要用于 Web 测试自动化，但不要忘记 `Selenium` 是一个自动化框架，因此它可以用于其他自动化任务，而不仅仅是测试。在本案例研究中，我们将展示一种生成用户指南的酷炫（尽管不实用）方法。

测试设计

1.  截取注册页面的屏幕截图。

2.  对于每个步骤，驱动应用程序并保存特定 Web 控件的屏幕截图。

*重复所有步骤*。

3.  构建一个包含图片链接的 Markdown 文档。


*Markdown 是一种简洁且易于阅读的网页格式，可用于生成 HTML（GitHub 使用 Markdown）。*

*对于每个步骤，在列表中添加步骤描述和图片（如果适用）*。*完成后，将列表保存到 Markdown 文件中。*

4.  如有必要，将 Markdown 文件转换为 HTML。

*一种方法是调用 `md2html` 实用程序来完成此操作。*

## 测试步骤

1.  **保存整个网页的屏幕截图。**

    ```
    driver.Navigate().GoToUrl("https://whenwise.com/become-partner");
    Screenshot ss = ((ITakesScreenshot)driver).GetScreenshot();
    var imageFilePath = TestHelper.TempDir() +  "step_1.png";
    ss.SaveAsFile(imageFilePath, ScreenshotImageFormat.Png);
    ```

2.  **驱动一个 Web 控件并保存特定 Web 控件的屏幕截图。**

    ```
    driver.FindElement(By.Id("biz_name")).SendKeys("Wise Business");
    var dropdown_xpath = "//select[@name='biz[business_type]']/../..";
    driver.FindElement(By.XPath(dropdown_xpath)).Click();
    System.Threading.Thread.Sleep(250);
    WebElement elemBizTypeList = (WebElement) driver.FindElement(By.XPath(dropdown_xpath + "/ul"));
    ss = elemBizTypeList.GetScreenshot();
    ss.SaveAsFile(TestHelper.TempDir() + "step_2.png", ScreenshotImageFormat.Png);
    {lang:"java"}
    ```

    重复其他步骤。

3.  **构建一个包含图片链接的 Markdown 文档。**

    ```
    List guideList = new List();
    guideList.Add("## Guide: Business Sign up");
    guideList.Add("1\. **Open the sign up page**");
    guideList.Add("    ");
    guideList.Add("2\. **Enter your business name**");
    guideList.Add("3\. **Select business type**");
    guideList.Add("   ![](img/step_2.png)");
    guideList.Add("4\. **Click the 'SIGN UP' button**");
    guideList.Add("   ![](img/step_3.png)");
    string guide_markdown = String.Join("\r\n\r\n", guideList);
    var guide_md_path = TestHelper.TempDir() + "guide.md";
    using (StreamWriter outputFile = new StreamWriter(guide_md_path))
    {
    outputFile.WriteLine(guide_markdown);
    }
    ```

4.  **将 Markdown 文档转换为 HTML。**

    使用 `Process` 调用外部程序。

    ```
    // 执行 "md2html" 脚本（md2html gem 的一部分）
    string md2html_cmd = guide_md_path;
    ProcessStartInfo startInfo = new ProcessStartInfo()
    {
    FileName = "/Users/ME/.rbenv/shims/md2html",
    Arguments = guide_md_path,
    WorkingDirectory = TestHelper.TempDir()
    };
    Process proc = new Process()
    {
    StartInfo = startInfo,
    };
    proc.Start();
    ```

## 生成的文件

参见图 27-6。

![](img/395095_3_En_27_Fig6_HTML.jpg)

屏幕显示了一个包含用户指南图片和文档的文件目录。文件详情包括修改日期、大小和文件类型。

图 27-6

本案例研究中生成的文件，包括步骤、指南的 Markdown 版本以及指南的最终 HTML 版本

## 它看起来像什么？

图 27-7 是原始 HTML。通过应用样式表（扩展此脚本），它可以看起来非常专业，就像这个^(⁴¹)一样。

![](img/395095_3_En_27_Fig7_HTML.jpg)

截图展示了一个企业注册指南。步骤包括打开注册页面，选择企业类型（本例中为理疗或瑜伽），输入企业名称，然后点击“注册”按钮。

图 27-7

最终渲染的 HTML 用户指南截图

## 总结

我们之前用 Ruby 语言做过这个练习。与 C# 相比，Ruby 更强大，也更易于进行文本操作。

## 断链检查器

**自动化案例：检查网站是否存在断链**

### 测试设计

1.  创建一个待检查 URL 列表（使用 C# 的 `List` 数据结构），以网站首页 URL 为起点。

2.  从待检查 URL 列表中取出一个 URL。

3.  检查该 URL 是否为断链。

4.  如果有效，使用 Selenium WebDriver 访问该 URL。

5.  从页面获取超链接列表，并将有效的链接添加到待检查 URL 列表中（除非已存在）。

6.  重复步骤 2，直到待检查 URL 列表中的所有 URL 都被检查完毕。输出断链。

### 测试步骤

1.  **创建一个待检查 URL 列表（使用 C# 的 `List` 数据结构），以网站首页 URL 为起点。**

    ```
    static String site_host = "https://whenwise.agileway.net";
    List urls = new List();
    urls.Add(site_host);
    List brokenLinks = new List();
    int pointer = 0;
    ```

    `pointer` 用于跟踪程序当前正在查看 `urls` 中的哪个链接。

2.  **从待检查 URL 列表中取出一个 URL。**

    ```
    while(urls.Count > pointer) {
    var url = urls[pointer];
    pointer += 1;
    // 循环内的语句（见下文）
    }
    ```

3.  **检查该 URL 是否为断链。**

    如你所知，“404 未找到”是典型的断链。404 是一个 HTTP 状态码。还有其他状态码。200 表示有效。

    Selenium WebDriver 并非为检查 HTTP 状态码而设计。你可以使用 C# 的 `HttpWebRequest`（位于 `System.Net` 中）来完成此任务。

    将此逻辑提取到一个独立的 C# 函数中。

    ```
    public static bool IsBrokenLink(string url) {
    HttpWebRequest request = (HttpWebRequest) HttpWebRequest.Create(url);
    request.AllowAutoRedirect = true;
    try {
    HttpWebResponse response = (HttpWebResponse) request.GetResponse();
    if (response.StatusCode == HttpStatusCode.OK)  {
    response.Close();
    return false;
    } else {
    return true;
    }
    } catch { // 如果失败，视为断链
    return true;
    }
    }
    ```

4.  **如果有效，使用 Selenium WebDriver 访问该 URL。**


```
// 在循环内
var flagBroken = IsBrokenLink(url);
pointer += 1;
if (flagBroken) {
    brokenLinks.Add(url);
    continue;
}
driver.Navigate().GoToUrl(url);
System.Threading.Thread.Sleep(2); // 等待 JS 加载
```

5. **从页面获取超链接列表，并将有效的链接添加到待检查 URL 列表中（除非已存在）。**

```
ReadOnlyCollection linkElements = driver.FindElements(By.TagName("a"));
Console.WriteLine("New Links count: " + linkElements.Count);
foreach( IWebElement elem in linkElements ) {
    string new_url = elem.GetAttribute("href");
    if (new_url != null && new_url.Contains(site_host)) {
        if (!urls.Contains(new_url)) {
            Console.WriteLine("=> " + new_url);
            urls.Add(new_url);
        }
    }
}
```

6. **重复步骤 2，直到待检查 URL 列表中的所有 URL 均被检查完毕。打印出损坏的链接。**

```
Console.WriteLine("Total Page Count: " + urls.Count);
Console.WriteLine("Total Broken Links: " + brokenLinks.Count);
Console.WriteLine(string.Join(", ", brokenLinks));
```

## 脚注

## 索引

### A

- 高级用户交互
    - 点击并按住
    - 右键单击
    - 双击控件
    - 拖放
    - 拖动滑块
    - 键盘
    - 鼠标
    - 将鼠标移动到控件
    - 发送按键序列
- `AngularJS`
- 断言
    - `div` 文本/HTML
    - 元素 CSS 样式
    - 元素位置/宽度
    - 网页上的 JS 错误
    - 标签文本
    - 页面源代码
    - 页面文本
    - 页面标题
    - `span` 文本
    - 表格单元格
    - 表格行
    - 表格
- 测试 Web 应用程序
- 异步 JavaScript 和 XML (`AJAX`)
- 暂停一段时间
- 流畅等待
- `JQuery`
- 支付页面
- 轮询检查函数
- 可重用函数，重构
- 超时时间
- 网站

### B

- 损坏链接检查器
- 浏览器配置文件/功能
- 浏览器测试，`Chrome`
- 绕过身份验证，`Firefox` `AutoAuth` 插件
- 文件下载，`Chrome`
- `Firefox`，文件下载
- `HTTP` 代理服务器
- 管理 `Cookie`
- 现代网站
- 页面加载策略
- 类型/版本
- 按钮
    - 点击图片
    - 示例
    - 按文本查找表单按钮并点击
    - `ID`
    - 名称属性
    - 标准按钮和提交按钮
    - 提交表单
    - 通过 `JavaScript` 点击
- `Web` 控件

### C

- 画布，绘图
- 懒加载，自动化测试元素
- 测试脚本
- 测试步骤
- 带自动化脚本的用户指南
- 生成的文件
- 测试设计
- 测试步骤
- `WhenWise` 应用
- 图表生成，验证
- 测试设计
- 测试脚本
- 测试步骤
- 复选框
- 链式 `FindElements` 查找子元素
- 按名称勾选
- 已勾选或未勾选
- `iCheck`
- `Id`
- 取消勾选
- `Chrome DevTools` 协议 (`CDP`)
    - 浏览器崩溃
    - 功能
    - 地理位置
    - 导入库
    - 区域设置
    - 网络拦截
    - 网络延迟
    - 安全性
    - 发送命令
    - 时区
    - `WebDriver BiDi`
- `CKEditor`
- `CodeMirror`
- 逗号分隔值 (`CSV`)
- 持续集成/持续交付 (`CI/CD`)
- 持续测试 (`CT`)
    - `BuildWise CT` 服务器
    - 对比 `CI`
    - `Git`，源代码控制测试
    - `BuildWise` 示例测试脚本
    - 命令行，执行测试脚本
    - 编译测试脚本
    - `JUnit XML`
    - 集成开发环境 (`IDE`)
    - 准备工作
    - 运行 `C#` 测试套件
    - 设置构建项目
    - 设置 `BuildWise` 服务器
- 跨浏览器测试
    - `Chrome`
    - `Edge`
    - `Firefox`
    - `Internet Explorer`
    - `Safari`

### D

- 数据驱动测试
- 调试测试脚本
    - 测试完成后浏览器保持打开
    - 写入页面源代码/元素 `HTML`
    - 打印文本
    - 截取屏幕截图
- 测试执行
    - 启用断点
    - 执行测试用例
    - 暂停
    - 单步跳过按钮
- 文档对象模型 (`DOM`)
- `driver.Url` 属性
- 下拉列表/组合框

### E

- `Ember JS`
- 端到端 (`E2E`) 测试

### F

- 文件上传
    - 示例
    - 相对路径
- `Focus()` 函数
- 框架
    - 自动化测试
    - `FindElement`
    - `IFrame`
    - 测试

### G

- 陷阱
    - 断言复制的文本在浏览器中失败
    - 元素可点击/可见
    - 无执行，空白屏幕
    - 测试有效
    - 意外的标签名 `input`

### H

- `HTML5`
    - `AngularJS` 网页
    - 已选择
    - 元素和交互操作
    - 电子邮件类型字段
    - `Ember JS`
    - 伪造地理位置，`JavaScript`
    - 多选，已选择
    - `OnChange` 事件
    - `onclick` `JavaScript` 事件，调用
    - 将 `Canvas` 保存为 `PNG` 图像
    - 滚动到页面底部
    - 将 `SVG` 图表转换为 `PNG` 图像
    - 时间字段
- 超链接
    - 点击 `CSS` 选择器
    - 按 `ID` 点击链接
    - 按文本点击链接
    - 按 `XPath` 点击链接
    - 数据属性，获取链接
    - 定义
    - 新浏览器窗口
    - 点击具有相同标签的第 `N` 个链接
    - 验证链接是否存在

### I

- 集成开发环境 (`IDE`)
- `Internet Explorer`

### J, K, L

- `Java` 运行时环境 (`JRE`)

### M

- `MS VSTest`

### N

- 导航/浏览器
    - 移动浏览器窗口
    - 浏览器窗口/标签页
    - 通过 `JavaScript` 控制
    - 转到 `URL`
    - 最大化浏览器窗口
    - 最小化窗口函数
    - 打开浏览器，设置大小
    - 打开/关闭浏览器标签页，`JavaScript`
    - 滚动轮操作
    - 访问网站内的页面
    - 网页 `URL`
- `new Random()`
- `NUnit`

### O

- 优化
    - 在页面源代码中断言文本
    - 自动化测试
    - 将未更改的数据缓存到变量
    - 环境变量
    - 获取文本
    - 避免程序中的 `if-else` 块
    - 将大文本输入文本框
- 多语言测试
    - 多语言，测试网站
    - 测试脚本

### P, Q

- 弹出对话框
    - 身份验证对话框
    - 处理程序方法
    - `JavaScript` 弹出窗口
    - `alert` `API`
    - 处理 `Javascript`
    - 模态对话框，`Internet Explorer`
    - 模型样式对话框
    - 代理身份验证对话框
    - 超时操作
- 编程
    - `CSV`，数据驱动测试
    - 数据驱动测试，`Excel`
    - 动态数据，提取组
    - 提取动态文本，正则表达式
    - 提取动态可见数据行
    - 识别元素 `ID`
    - 读取外部文件
    - 发送按键
- 数据集
    - 测试语句错误，可忽略
    - 抛出异常，使测试失败
    - 测试脚本中的 `Unicode`
- 渐进式加载

### R

- 单选按钮
    - 清除单选选项选择
    - 点击组中的第 `N` 个按钮
    - `iCheck`
    - 遍历单选按钮
    - 标签
    - 脚本断言
    - 选择
- 远程控制 (`RC`)

### S

- `Safari`
- 可缩放矢量图形 (`SVG`)
- 选择列表
    - 断言已选中的选项
    - 清除所有选择
    - 清除一个选择
    - 导入 `Selenium.Support`
    - 标签/值
    - 多个选项
    - 按索引选择选项
    - 按值选择选项
    - 选择选项
    - 按文本选择选项
    - 发送按键
- `Selenium 4`
    - 通过注册进行基本身份验证
    - `Chrome` 测试
    - 新浏览器窗口/标签页
    - 打印为 `PDF`
    - 相对定位器
    - 复选框
    - 获取元素，左侧复选框
    - 另一个元素的位置
    - 表格
    - 测试脚本
    - 保存元素截图
    - 影子 `DOM`
- `Selenium Grid`
    - 在远程机器上执行测试
    - 执行
    - 问题
    - 运行测试
    - 服务器标准
    - 设置
- `Selenium WebDriver`
    - 语言绑定
    - `NUnit`
    - 运行配方脚本
    - 运行测试
    - 命令行
    - 查找测试用例
    - 单个测试用例
    - 测试脚本文件
    - `Visual Studio` 单元测试框架
    - `VS Code`，设置开发环境
    - `C#` 和 `NuGet` 包扩展
    - 创建测试项目
    - `IDE`
    - 安装 `.NET SDK`
    - `MSTest` 框架
    - 先决条件
    - 测试项目
- `.SendKeys()` 方法

### T, U

- 测试自动化
- 测试数据
    - `C#` 编程
    - 固定大小，生成测试文件
    - 获取数据
    - 范围内的数字
    - 随机布尔值
    - 随机字符
    - 随机字符串
    - 集合
    - 固定长度
    - 从数据库检索数据
    - 时间戳，随机布尔值
- 文本字段/文本区域
    - 断言值
    - 清除文本字段
    - 聚焦控件
    - 隐藏字段
    - 多行文本区域
    - 多个文本区域
    - 名称属性
    - 密码文本字段
    - 只读/禁用的文本字段
- `TinyMCE`

### V

- `Visual Studio IDE/VS Code`
    - 断点
    - 调试模式
    - 单步跳过按钮
- `Visual Studio`，运行测试

查找测试用例

单个测试用例

测试脚本文件

测试脚本

W

WebDriver BiDi

WebDriver 主导

Web 元素，定位器

相对

启动浏览器

链式 `FindElement` 查找子元素

`class` 属性

CSS 选择器

检查后消失

ID，查找元素

检查模式

链接文本

多个元素

名称属性

部分链接文本

相对定位器

标签名称

XPath

所见即所得 (WYSIWYG)

WhenWise

WYSIWYG HTML 编辑器

CKEditor

CodeMirror

SummerNote

TinyMCE

X, Y, Z

XPath

脚注

```

```

```

```

```

```

```

```