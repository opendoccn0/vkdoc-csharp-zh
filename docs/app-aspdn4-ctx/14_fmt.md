# 十四、使用 WebForm 设计器

本章介绍 Visual Studio 为开发 WebForm 提供的设计工具。如果您使用过任何类型的快速应用开发（RAD）工具或拖放设计器，那么您将会认识到贯穿 Web Forms 工具的基本主题。

在这一章中，你可能会有这样的印象，我不是 WebForm 设计工具的粉丝。这有一定程度的真实性。我不喜欢在开发 web 应用时试图隐藏 HTML 和 HTTP 的细节，尤其是当这种抽象只到此为止的时候。也就是说，我确实喜欢这些工具彼此紧密集成的方式，即使它们没有达到最初的目标。这些工具既聪明又有用，而且非常方便。简而言之，我喜欢这些工具，但我更喜欢用它们来帮助我使用 HTML 和相关技术，而不是期望它们隐藏复杂性。

### 创建简单的 WebForm 项目

探索 Visual Studio WebForm 工具的最佳起点是创建一个简单的 Web 应用，如下所示:

1.  在 Visual Studio 中使用 `ASP.NET Empty Web Application` 模板创建一个新项目，如[图 14-1](#fig_14_1) 所示。我将项目命名为 `WebFormsApp`。![images](img/1401.jpg)

    ***图 14-1。**创建 web forms app ASP.NET 项目*

2.  在解决方案资源管理器窗口中右键单击该项目，并选择 Add ![images](img/U001.jpg) New Item 以打开 Add New Item 对话框。

3.  选择 `Web Form` 模板，并将新项的名称设置为 `Default.aspx`，如[图 14-2](#fig_14_2) 所示。![images](img/1402.jpg)

    ***图 14-2。**向项目添加 WebForm*

4.  单击 Add 按钮在项目中创建新的 WebForm。一个名为 `Default.aspx` 的新项目将显示在 Solution Explorer 窗口中，该项目的编辑器将打开。

如果这看起来很熟悉，那是因为这是我们在第四章中启动的同一个起点，尽管是通过一条更直接的路径。Web Forms 如此紧密地集成到 ASP.NET 框架中，以至于术语都混合在一起了。一个 ASP.NET `.aspx` 页面被称为 *WebForm*，即使它不使用任何 WebForm UI 控件。

我认为微软模糊了网络表单和更广泛的 ASP.NET 框架之间的界限，这是有害的。ASP.NET 框架是一个灵活、强大的平台，可用于使用各种开发技术创建不同种类的 web 应用，其中只有一种是 WebForm。当我想到所有错过的机会时，我会沮丧地叹息，因为项目团队决定不在项目中使用 ASP.NET 框架，仅仅是因为它的一部分——WebForm——不是他们想要的。

### 使用设计图面

当您将 WebForm 添加到项目中时，编辑器会自动打开。这个编辑器提供了三个视图，我们想要使用的是设计视图。编辑器页面的底部是一个工具栏。点击设计按钮，如图[图 14-3](#fig_14_3) 所示。这显示了*设计图面*，它是拖放设计器特性的关键元素。您可以在图 14-4 中看到[突出显示的设计表面。](#fig_14_4)

![images](img/1403.jpg)

***图 14-3。**切换到设计视图*

![images](img/1404.jpg)

***图 14-4。**Visual Studio 设计界面*

为了拥有一些可以拖放的用户界面（UI）控件，我们需要工具箱窗口。Visual Studio 可能已经自动打开了该窗口，但如果没有，请选择 View ![images](img/U001.jpg) Toolbox。在[图 14-4](#fig_14_4) 中，工具箱窗口位于设计界面的左侧。

#### 向设计图面添加控件

要使用 WebForm 控件，只需从工具箱窗口中拖动所需的内容，并将其放在设计图面中所需的位置。为了获得一些设计表面的经验，我们将重新创建第 6 章中的游泳计算器应用。提醒一下，[图 14-5 显示了应用](#fig_14_5)。

![images](img/1405.jpg)

***图 14-5。**游泳计算器 web 应用来自[第六章](06.html#ch6)*

首先，我们需要一个标签和一个文本框。方便的是，这些由工具箱窗口中的 `Label` 和 `TextBox` 控件表示。从工具箱中拖动一个标签，并将其释放到设计图面上。对文本框重复该过程。你的设计表面应该看起来类似于图 14-6 中的[所示。](#fig_14_6)

![images](img/1406.jpg)

***图 14-6。**向设计图面添加 UI 控件*

你可以看到我们已经有所进展。但是如果对下一行控件重复这个过程，就会遇到设计图面的第一个问题，如图[图 14-7](#fig_14_7) 所示。

![images](img/1407.jpg)

***图 14-7。**向设计图面添加其他控件*

如果您以前使用过拖放设计工具，您可能会将第二个 `Label` 控件放在第一个控件的下面，然后释放鼠标。当您放下控件时，它与现有控件位于同一行的右侧。

这是 WebForm 设计图面的抽象不太管用的一个例子。我们需要看看底层的 web 技术——在这个例子中是 HTML——来弄清楚正在发生什么。

通过在浏览器中查看页面，您可以清楚地看到了发生了什么，因此 ASP.NET 框架将 UI 控件呈现为 HTML。在 Solution Explorer 窗口中右键单击 `Default.aspx`，并从弹出菜单中选择 View in Browser。在浏览器中呈现页面后，查看 HTML 标记。

![images](img/square.jpg) **注意** 尽管浏览器遵循相同的模式，但在不同的浏览器中查看页面 HTML 所需的步骤略有不同。右键单击网页，并从弹出菜单中选择一个项目。对于 Google Chrome 和 Mozilla Firefox 来说，这个菜单项叫做查看页面源代码。对于 Microsoft Internet Explorer，菜单项只是查看源代码。Firefox 和 Internet Explorer 在单独的窗口中显示 HTML 标记。Chrome 会在现有窗口中打开一个新标签页。

我们的 `Default.aspx` 页面的 HTML 如[清单 14-1](#list_14_1) 所示。

***清单 14-1。**为用设计图面创建的页面生成的 HTML】*

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html >

<head>

    <title>

    </title>

</head>

<body>

    <form method="post" action="Default.aspx" id="form1">

        <div class="aspNetHidden">

            <input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE"
             value="/wEPDwULLTE5NTc4MjA0OTJkZPvWs0FKDBYDIB3YLyNoCH1/6p+U0SDMSkXs9+J+W/4a" />

        </div>

        <div class="aspNetHidden">          <input type="hidden" name="__EVENTVALIDATION"
 id="__EVENTVALIDATION"
             value="/wEWAwKOp9CaCQLs0bLrBgLs0fbZDHtJq92pLoksPAuKly67VmMIiANC6mkjdfrQtPGOgA/e" />

       </div>

       <span id="Label1">Label</span>

       <input name="TextBox1" type="text" id="TextBox1" />

       <span id="Label2">Label</span>

       <input name="TextBox2" type="text" id="TextBox2" />

    </form>

</body>

</html>
```

标签控件已经呈现为 `span` 元素，文本框控件已经呈现为 `input` 元素，其 `type` 为 `text`。问题是 HTML 元素是按顺序添加到标记中的，没有控制布局的结构。

### 使用绝对控制定位

![images](img/square.jpg) **注意**目前不用太担心 Web Forms UI 控件到 HTML 的映射。我们将在第 15 章回到这个话题，它提供了一个更完整的列表。

你可以用几种方式控制 UI 控件的布局，其中一种我不太喜欢。先说让我不舒服的那个。

选择工具![images](img/U001.jpg)选项并展开 HTML 设计器元素。在窗口左侧的列表中选择 CSS 样式项，勾选“对于使用工具箱、粘贴或拖放添加的控件，将定位改为绝对”选项，如图[图 14-8](#fig_14_8)所示。此功能支持控件在 HTML 页面上的绝对定位，有效地重新创建了传统的设计图面行为，并忽略了通常的 HTML 布局方法。

![images](img/1408.jpg)

**图 14-8。** 启用绝对控制定位*

启用此选项后，您从工具箱中拖动的控件将使用 CSS 样式准确地放置在您放置它们的位置。清单 14-2 显示了一个使用这种方法生成的 HTML 的例子。添加到每个 HTML 元素的样式属性以粗体显示。

**清单 14-2。** 为绝对定位的控件生成的 HTML*

```html
<span id="Label1" style="z-index: 1; left: 24px; top: 28px; position: absolute; height: 25px">Label</span>

<input name="TextBox1" type="text" id="TextBox1" style="z-index: 1; left: 140px; top: 33px; position: absolute" />
```

您可以看到位置被精确到像素。我不喜欢这个过程，因为它创建的 HTML 不像用户期望的那样工作。例如，当用户调整浏览器窗口大小时，HTML 控件不会移动，如果您高估或低估了用户计算机显示的大小，这可能会造成令人沮丧的体验。

![images](img/square.jpg) **注意**不要忘记在本章的剩余部分禁用 Visual Studio 中的绝对控件定位选项。我们不会再用它了。

### 让设计图面添加布局元素

下一个最好的方法是将控件移动到我们想要的位置，并让设计图面添加一些 HTML 元素来支持布局。

在设计图面上点击一个控件，会出现一个标识该控件的小标签，如图[图 14-9](#fig_14_9)所示。您可以拖动此选项卡，将控件重新定位到设计图面上的其他位置。当您选择 Label 控件(如图所示)并向下拖动时，您将看到一个插入符号出现，提示该控件可以添加到新的一行。如果松开控制，它会占据一个新的位置，如图[图 14-10](#fig_14_10)所示。

![images](img/1409.jpg)

**图 14-9。** 选择一个 WebForm 控件*

![images](img/1410.jpg)

**图 14-10。** 将 WebForm 控件移动到新的相对位置*

如果你选择一个文本框控件并拖动它的标签，你也可以把它放在第二行，如图[图 14-11](#fig_14_11)所示。

![images](img/1411.jpg)

**图 14-11。** 排列多个控件*

要了解设计图面在做什么，您需要在浏览器中查看 WebForm 页，并再次查看 HTML 标记。清单 14-3 显示了[图 14-11](#fig_14_11)所示设计的标记。

**清单 14-3。** 为相对定位的控件生成的 HTML 标记*

```html
    <span id="Label1">Label</span>

    <input name="TextBox1" type="text" id="TextBox1" />

    <p>

    <span id="Label2">Label</span>

    <input name="TextBox2" type="text" id="TextBox2" />

    </p>
```

HTML 中添加了一个段落(`p`)元素，为页面引入一些结构。与绝对定位相比，这是一个很大的进步，但仍然不理想。使用一个`p`元素给 HTML 页面添加结构本质上没有错，但是我不喜欢设计工具替我做这个决定。我希望能够从许多其他选择中进行选择来构建 HTML 页面。

通过选项卡拖动 WebForm UI 控件，您可以控制页面上相对于其他控件的粗略位置，但不能微调布局。你可以使用 UI 控件的属性来处理这个问题，你将在本章的后面学到。

### 使用分割视图

如您所见，使用设计图面意味着放弃对页面基本结构的一定程度的控制。在 Web Forms 诞生的时候，HTML 可能是一种奇怪而不寻常的技术，但现在肯定不是了。因此，让我们找到一种方法来收回对页面标记的一些控制。

当我使用设计图面时，我使用拆分视图。您可以使用设计图面窗口底部的 `Split` 按钮切换到该视图，如图[图 14-12](#fig_14_12)所示。

![images](img/1412.jpg)

**图 14-12。** 选择分割视图*

拆分视图显示设计图面和源窗口，这样可以看到页面标记，如图[图 14-13](#fig_14_13)所示。我喜欢使用这个视图的原因是，我可以获得使用 Web Forms UI 控件的好处(比如对属性和事件的支持，稍后我将向您展示)，而无需放弃对页面标记的控制。[图 14-13](#fig_14_13) 显示了 Visual Studio 拆分视图。

![images](img/1413.jpg)

**图 14-13。** Visual Studio 拆分视图*

从设计图面中移除四个控件，并添加一对 `div` 元素，这样您的标记就与清单 14-4 中的相匹配。可以通过直接在源窗口中键入或从工具箱窗口的 HTML 部分拖动一个 `Div` 控件来实现这一点。

**清单 14-4。** 通过源窗口直接添加页面结构*

```html
<html>

<head runat="server">

    <title></title>

</head>

<body>

    <form id="form1" runat="server">

    <div></div>

    <div></div>

    </form>

</body>

</html>
```

从工具箱中拖动一个 `Label` 控件，放到源窗口上，这样脱字符号就在第一组 `div` 元素之间，如图[图 14-14](#fig_14_14)所示。当你释放鼠标时，源代码将被更新以包含第一个 `div` 元素中的标签控件，如[清单 14-5](#list_14_5)所示。

![images](img/1414.jpg)

**图 14-14。** 拖动控件到源窗口*

**清单 14-5。** 向源窗口添加列表控件*

```html
<body>

    <form id="form1" runat="server">

    <div>

        <asp:Label ID="Label1" runat="server" Text="Label"></asp:Label>

    </div>

    <div></div>

    </form>

</body>
```

WebForm UI 控件由以 `asp:` 为前缀的特殊元素表示。在清单中，您可以看到标签控件由 `asp:Label` 元素表示。这些不是标准的 HTML 元素；在编译过程中，它们被呈现为标准的 HTML。

当您在源窗口中编辑标记时，您会看到一条消息显示在设计图面的顶部，告诉您视图不同步。通过直接处理标记，您可以将设计图面用作网页的预览。在保存网页或单击设计图面上显示的消息之前，此预览不会更新。

![images](img/square.jpg) **提示**如果你向下滚动工具箱窗口，你会看到一个叫做 HTML 的部分，它包含了一组代表我们在本书第二部分中使用的 HTML 控件的项目。例如，如果您不想键入像 `div` 这样的元素，您可以将一个 `Div` 项从工具箱的这个部分拖动到设计图面或源窗口。

源代码视图和设计图面很好地集成在一起。例如，当您在“源”视图中选择一个元素时，它在设计图面中被选中，反之亦然。您可以继续从工具箱中拖动 UI 控件，为 web 应用创建所需的 UI。您还可以在源视图或设计图面中的控件中剪切和粘贴标记部分。新元素将被自动分配唯一的 `ID` 属性值。清单 14-6 显示了我们游泳计算器需要的标记。

**清单 14-6。** 游泳计算器示例的基本标记*

```html
<body>

    <form id="form1" runat="server">

    <div>

        <asp:Label ID="Label1" runat="server" Text="Label"></asp:Label>
```


<asp:TextBox ID="TextBox1" runat="server"></asp:TextBox>

</div>

<div>

<asp:Label ID="Label2" runat="server" Text="Label"></asp:Label>

<asp:TextBox ID="TextBox2" runat="server"></asp:TextBox>

</div>

<div>

<asp:Label ID="Label3" runat="server" Text="Label"></asp:Label>

<asp:TextBox ID="TextBox3" runat="server"></asp:TextBox>

</div>

<div>

<asp:Label ID="Label4" runat="server" Text="Label"></asp:Label>

<asp:TextBox ID="TextBox4" runat="server"></asp:TextBox>

</div>

<div>

<asp:Button ID="Button1" runat="server" Text="Button" />

</div>

<asp:TextBox ID="TextBox5" runat="server"></asp:TextBox>

</form>

</body>

设计图面将为您提供 web 应用外观的预览。如果您已经创建了清单中所示的标记，那么设计图面应该看起来类似于图 14-15 。外观是非常基本的，但我们将很快整理出来。

![images](img/1415.jpg)

***图 14-15。**设计图面视图中的标记如[清单 14-6](#list_14_6) 中的*所示

通过混合常规的 HTML 元素和 Web Forms UI 控件，我们能够得到两个世界的最好的东西，尽管我们必须放弃 Web Forms 目标的部分基本抽象。我认为这种抽象不再有意义，但是一些好的 WebForm 特性可以让使用控件变得有价值。这些问题实际上与抽象的另一个重要部分有关，即隐藏 HTTP。我们将在本章的后面回到这个话题。

#### 使用属性配置 UI 控件

设计器擅长的功能之一是使用属性配置 UI 控件。如果您使用过大多数拖放式开发工具，您会对这个概念很熟悉:控件的外观和基本行为是通过设置一系列属性值来配置的。

如果属性窗口尚未打开，请选择查看![images](img/U001.jpg)属性窗口。该窗口通常出现在 Visual Studio 窗口的右侧。您可能需要使用窗口底部的选项卡将窗口置于最前面。默认情况下，Visual Studio 通常优先选择解决方案资源管理器窗口。

选择设计图面上的第一个 `Label` 控件(或在源窗口中单击相应的元素)，属性窗口将更新以显示该控件的属性。默认情况下，属性按功能分组，但您可以单击“属性”窗口顶部的 A-Z 按钮，按名称对它们进行排序。当我们在本章中学习时，您可能会发现在尝试定位特定属性时这更容易。

我们将首先更改 `Label` 控件显示的文本，配置将保存计算结果的 `TextBox`，并更改按钮中的文本。[表 14-1](#tab_14_1) 通过控件的`ID`属性和每个属性所需的改变来识别控件。

![images](img/t1401.jpg)

属性窗口通过用粗体文本显示任何非默认值，可以很容易地看到变化，正如你在图 14-16 中看到的。

![images](img/1416.jpg)

***图 14-16。**属性窗口中突出显示的非默认值*

通过查看生成的标记，可以看到设置这些属性的效果。举例来说，[清单 14-7](#list_14_7) 显示了在结果文本框控件上设置属性所导致的变化。

***清单 14-7。**应用属性更改后结果文本框控件的标记*

```
<asp:TextBox ID="TextBox5" runat="server" BorderStyle="None" ReadOnly="True"
    TextMode="MultiLine" Rows="3"></asp:TextBox>
```

您可以看到属性值是在元素属性中表达的。但是，这些是特殊的 WebForm 属性，而不是常规的 HTML 属性。在呈现过程中，当从 WebForm 生成 HTML 时，这些属性被转换为任何浏览器都可以理解的常规 HTML。[清单 14-8](#list_14_8) 显示了为[清单 14-7](#list_14_7) 中的`asp:TextBox`元素呈现的 HTML。

***清单 14-8。**为 WebForm UI 控件呈现的 HTML】*

```
<textarea name="TextBox5" rows="2" cols="20" readonly="readonly"
    rows="3" id="TextBox5" style="border-style:None;">
</textarea>
```

一些属性具有直接映射。例如，`ReadOnly`被呈现为`readonly`属性。其他的是间接的。例如，`BorderStyle`属性被呈现为`border-style` CSS 属性的值，该值是使用`style`属性设置的。

![images](img/square.jpg) **提示**源窗口支持 WebForm UI 控件的智能感知。如果将光标放在其中一个 UI 控件元素内并按空格键，Visual Studio 将显示一个属性弹出菜单，还会提供合适值的建议。

一旦[表 14-1](#tab_14_1) 中显示的属性被应用到 WebForm 控件中，设计图面看起来应该类似于[图 14-17](#fig_14_17) 中显示的。

![images](img/1417.jpg)

***图 14-17。**将属性值应用到样本控件*

### 在 WebForm UI 控件中使用 CSS

我们已经有了页面的基本结构，但是 WebForm 设计工具不能让我们很好地控制布局，除非我们启用绝对定位选项，我真的不喜欢这个选项。相反，我们将使用 CSS。

Visual Studio 提供了一些创建和管理 CSS 样式的基本工具。您不需要使用这些工具，但是它们方便且易于应用，并且在视觉上和行为上与 Visual Studio 的其他部分一致。

![images](img/square.jpg) **注** CSS 是一个宽泛的话题。在这里，我们将只涵盖一些例子，它与 ASP.NET 在 Visual Studio 中的使用。要了解更多关于 CSS 的知识，我推荐阅读杰夫·克罗夫特、伊恩·劳埃德和丹·鲁宾的*专业 CSS 技术*(a press，2006)。

#### 使用新样式对话框

首先，我们将定义稍后将应用于控件的样式。选择视图![images](img/U001.jpg)管理 CSS 样式以打开管理样式窗口。

在管理样式窗口的顶部有一个名为新建样式的按钮，在图 14-18 中有标记。单击此按钮将打开“新建样式”对话框，该对话框提供了一种定义 CSS 样式的结构化方法。

![images](img/1418.jpg)

***图 14-18。**点击新建样式按钮，打开新建样式对话框*

在新的样式对话框中，主要的 CSS 属性被分组到不同的类别中，有一个很好的样式效果预览，CSS 属性和它们的值被显示出来以供参考。

首先，我们将创建一个适用于所有`input`元素的简单样式。将选择器选项设置为`input`，并将定义选项设置为新样式表。在“方框”类别中，您会发现边距设置。将边距设置为 5 像素。确保选中所有复选框保持不变。[图 14-19](#fig_14_19) 显示了该样式的设置。

![images](img/1419.jpg)

***图 14-19。**使用新样式对话框定义新的 CSS 样式*

从对话框底部的描述区域可以看到，我们选择的选项的 CSS 是`margin:5px`。单击“确定”按钮创建样式。由于我们选择了将样式放置在新样式表中的选项，因此将提示您将样式表附加到当前页面。单击“是”按钮继续。

如果您查看 Solution Explorer 窗口，您会看到一个名为`StyleSheet9781430234678.css`的项目已经被添加到项目中。这是 CSS 样式表，其内容如[清单 14-9](#list_14_9) 所示。

***清单 14-9。**创建 CSS 样式*

```
body {

}

input
{
    margin: 5px;
}
```


这种样式在页面上的所有 `input` 元素周围增加了一些间距。设计工具创建完美的标准 CSS 样式（默认情况下创建 `body` 样式；我们不会在这个例子中使用它）。由于我们选择将新创建的样式表链接到我们的 web 页面，Visual Studio 在我们的标记中添加了对 `Stylesheet9781430234678.css` 的引用，如清单 14-10 中的[所示](#list_14_10)。

`清单 14-10。` 自动添加对 CSS 样式表的引用

```html
<html>

<head runat="server">

    <title></title>

    <link href="StyleSheet9781430234678.css" rel="stylesheet" type="text/css" />

</head>

<body>

...
```

使用新建样式对话框，在同一样式表中用选择器 `span` 创建第二个样式，使用[表 14-2](#tab_14_2) 中显示的属性和值。

![images](img/t1402.jpg)

这个样式应用于页面中所有的 `span` 元素。它增加了一些间距，使所有的 `span` 元素大小相同，并将文本向右对齐。一旦你创建了风格，设计界面就会显示出它所具有的效果，如图[图 14-20](#fig_14_20) 所示。

![images](img/1420.jpg)

`图 14-20。` 定义 CSS 样式的效果显示在设计图面上

注意，我们已经定义了一个选择 `span` 元素的样式，它已经自动应用到页面上的 `asp:Label` UI 控件。WebForm 设计工具足够聪明，可以知道每个 UI 控件呈现给哪些 HTML 元素，并关闭 UI 控件和 HTML 之间的循环。

我们定义的两个样式有自动应用于页面元素的选择器，这意味着我们不需要改变标记来应用样式。

创建一个新样式，其选择器为 `.results`（注意前导句点），属性值如[表 14-3](#tab_14_3) 所示。

![images](img/t1403.jpg)

一旦定义了样式，选择页面底部的 TextBox 控件（之前我们将 `TextMode` 属性设置为 MultiLine 的控件）。然后右键单击管理样式窗口中的 `.results` 样式，并从弹出菜单中选择应用样式。文本框的标记将被更新，如[清单 14-11](#list_14_11) 所示。

`清单 14-11。` 对 WebForm 控件应用 CSS 样式的效果

```html
<asp:TextBox ID="TextBox5" runat="server" BorderStyle="None" ReadOnly="True"
        TextMode="MultiLine" CssClass="results"></asp:TextBox>
...
```

标记已经更新，添加了 `CssClass` 属性。当页面呈现时，这将被转换成 HTML `class` 属性，如清单 14-12 中的[所示](#list_14_12)。

`清单 14-12。` WebForm CssClass 属性的效果

```html
<textarea name="TextBox5" rows="2" cols="20" readonly="readonly" id="TextBox5" rows="3"
    class="results" style="border-style:None;"></textarea>
...
```

注意，使用 `style` 属性直接在元素上指定的 CSS 属性优先于通过 `class` 属性设置的 CSS 属性。这意味着使用 CSS 表达的控件属性（如 `BorderStyle`）优先于 CSS 类样式。对于我们的例子，如果我们在 `results` 类中设置了 `border-style` 属性，我们的值将被忽略，因为 `BorderStyle` 控件属性为同一个 CSS 属性生成一个值，并将其直接附加到元素上。

### 使用 CSS 属性工具

新的样式对话框支持最常用的 CSS 属性，但是还不够全面。您可以使用 CSS 属性窗口获得更细粒度的控制，该窗口可以从 Visual Studio 的“视图”菜单中打开。Visual Studio 倾向于在打开管理样式窗口的同一位置打开 CSS 属性窗口，但是我们需要一起使用它们，所以花点时间移动其中一个窗口，如图 14-21 所示。

![images](img/1421.jpg)

`图 14-21。` 同时使用管理样式和 CSS 属性窗口

在管理样式窗口中选择一个样式，如 `.results`，CSS 属性窗口将显示该样式的详细信息。有一组更全面的属性可用，远远超过了新样式对话框中的可用属性。CSS 属性可以按组或字母顺序显示，那些已经设置了值的属性会在列表中突出显示，以便于识别。

您还可以使用“CSS 属性”窗口将 CSS 应用于单个元素。只需在设计图面上选择一个控件或在源窗口中单击相应的标记，CSS 属性窗口将显示应用于该元素的 CSS。显示的信息显示哪些 CSS 类应用于选定的元素，您所做的任何更改都将应用于定义 CSS 类的类。

如前所述，您不需要使用设计工具来管理 CSS。相反，你可以手动创建你的类并应用样式，就像我们在前面章节中所做的那样。为了完成我们的 CSS 修改，清单 14-13 展示了我们如何将一个常规的 HTML `style` 属性应用到一个 WebForm UI 控件的标记上。

`清单 14-13。` 向 WebForm UI 控件添加样式属性

```html
<asp:Button ID="Button1" runat="server" Text="Calculate" style="margin-left:100px"/>
...
```

当您组合自己的样式并使用使用 CSS 呈现的 UI 控件属性时，Web Forms 工具足够智能，可以合并 `style` 属性，例如我们为一个 TextBox 控件设置的 `BorderStyle` 属性。我们创建并应用的样式效果如图[图 14-22](#fig_14_22) 所示。

![images](img/1422.jpg)

`图 14-22。` 将 CSS 应用到 WebForm 页面

### 创建 UI 控件事件处理程序

在第 5 章中，你看到了 ASP.NET 框架是如何支持一系列应用级事件的。您可以实现在 web 应用进入各种状态时调用的特定方法。您还看到了当单个页面进入不同状态时，如何使用页面事件来实现类似的效果。

WebForm UI 控件实现的事件以类似的方式工作，但侧重于单个控件。所有 WebForm UI 控件都实现相同的一组核心事件，然后用特定于单个控件类型的事件对其进行补充。核心事件在[表 14-4](#tab_14_4) 中描述。

T2】

这些事件对应于第 5 章中介绍的页面级事件，但适用于特定的控件。可用的附加事件因控件而异。

为了完成我们的示例，我们将实现一个方法，当用户单击网页上的 Calculate 按钮时将调用该方法。

在 Visual Studio 中打开“属性”窗口，并选择设计图面上的 Button 控件（或单击源窗口中的标记）。在属性窗口的顶部有一对按钮，可以让你在控件可用的属性集和它实现的事件集之间切换，如图[图 14-23](#fig_14_23) 所示（事件按钮高亮显示）。

![images](img/1423.jpg)

`图 14-23。` 属性窗口顶部的按钮

单击“事件”按钮以显示由选定的 WebForm UI 控件实现的事件。在这种情况下，按钮控件被选中，如图[图 14-24](#fig_14_24) 所示，该控件实现了另外两个事件：`Click` 和 `Command`。

![images](img/1424.jpg)

`图 14-24。` WebForm 按钮控件实现的事件

当点击按钮控件时，`Click` 和 `Command` 事件都会被调用。不同之处在于，`Command` 事件使得实现单个处理程序方法变得更加容易，该方法可以处理来自多个控件的事件，这些控件可能是不同类型的。因为我们只需要处理来自一个控件的事件，所以我们将使用 `Click` 事件。

双击 `Click` 事件名称左侧的空框，Visual Studio 将在代码隐藏文件中为我们的页面创建一个新方法。我们可以使用这个方法来处理事件，如清单 14-14 所示。

![images](img/square.jpg) **注意** 我们只对本章中创建事件的过程感兴趣，因为我们的重点是支持 WebForm 的 Visual Studio 工具。我们将在下一章更详细地讨论这些事件。

`清单 14-14。` 处理按钮控件的点击事件

```csharp
protected void Button1_Click(object sender, EventArgs e) {
    // define the int values that will hold the values from the input elements
```


```csharp
int laps, length, mins, cals; // try to get the values from the form elements as ints

if (int.TryParse(TextBox1.Text, out laps)
    && int.TryParse(TextBox2.Text, out length)
    && int.TryParse(TextBox3.Text, out mins)
    && int.TryParse(TextBox4.Text, out cals))
{
    // perform the calculation
    SwimCalcResult calcResult
        = SwimCalc.PerformCalculation(laps, length, mins, cals);

    // compose the results
    StringBuilder stringBuilder = new StringBuilder();
    stringBuilder.AppendFormat("Distance: {0:F2} miles\n",
        calcResult.Distance);
    stringBuilder.AppendFormat("Calories Burned: {0:F0}\n",
        calcResult.Calories);
    stringBuilder.AppendFormat("Pace : {0:F0} sec/lap\n",
        calcResult.Pace);

    // set the results text
    TextBox5.Text = stringBuilder.ToString();
}
```

我从第 6 章中复制了这段代码，并把它改编成默认的控件名，当我们从工具箱中拖动控件时，Visual Studio 会分配这些默认的控件名。Visual Studio 向控件添加标记，指示将使用哪个方法来处理事件，如[清单 14-15](#list_14_15) 所示。

**清单 14-15。** 为控件添加标记以注册事件处理程序

```
<div>
    <asp:Button ID="Button1" runat="server" Text="Calculate"
        style="margin-left:100px" onclick="Button1_Click"/>
</div>
```

计算由一个名为`SwimCalc`的类执行，并由一个名为`SwimCalcResult`的结构表示。这些显示在[清单 14-16](#list_14_16) 中。

**清单 14-16。** 执行游泳计算

```csharp
public struct SwimCalcResult
{
    public float Distance;
    public float Calories;
    public float Pace;
}

public class SwimCalc
{
    private const float metersToMiles = 0.00062137119223733f;
    private const float minsPerHour = 60f;

    public static SwimCalcResult PerformCalculation(int lapsParam, int lengthParam,
        int minsParam, int calsPerHourParam)
    {
        // validate the parameter values - we need all values to be greater than zero
        foreach (int paramValue in new[] {lapsParam, lengthParam,
            minsParam, calsPerHourParam})
        {
            if (paramValue < 1)
            {
                // this is not a value we can work with
                throw new ArgumentOutOfRangeException();
            }
        }

        // create the result
        SwimCalcResult result = new SwimCalcResult();
        result.Distance = (lapsParam * lengthParam) * metersToMiles;
        result.Calories = (minsParam / minsPerHour) * calsPerHourParam;
        result.Pace = (minsParam * minsPerHour) / lapsParam;

        // return the result
        return result;
    }
}
```

通过运行应用，可以看到处理该事件的效果。在解决方案资源管理器中右键单击`Default.aspx`项，并选择在浏览器中查看。在文本框中输入一些数值，然后单击“计算”按钮。你可以在图 14-25 的[中看到应用是如何呈现的。](#fig_14_25)

![images](img/1425.jpg)

**图 14-25。** 浏览器中显示的网络应用

注意，我们不需要在`Page_Load`方法中处理表单 post，就像我们在[第 6 章](06.html#ch6)中所做的那样。Web Forms UI 控件事件系统为我们处理这些，并在收到表单时调用按钮的`Click`事件。

使用控件级事件并不妨碍我们使用应用级和页面级事件。作为示范，我们可以将[清单 14-17](#list_14_17) 中所示的语句添加到`Default.aspx.cs`代码隐藏文件中的`Page_Load`方法中。这些只是在页面加载时为 TextBox 控件设置默认值。

**清单 14-17。** 使用页面级加载事件

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        TextBox1.Text = "1";
        TextBox2.Text = "20";
        TextBox3.Text = "60";
        TextBox4.Text = "1070";
    }
}
```

我们检查`IsPostBack`属性的值，以确保当表单回发到 ASP.NET 服务器时，不会覆盖用户在文本框控件中输入的值，并使用`Text`属性设置控件的内容。

### 总结

在本章中，您已经看到了 Visual Studio 如何提供一组设计工具来帮助创建 WebForm 应用。我们使用设计图面和源窗口来创建一个简单的界面，并使用 CSS 工具来设计控件。我们还使用设计工具连接了一个事件处理方法，避免了直接处理表单帖子的需要。

您已经看到 WebForm 抽象是*泄漏的*，这意味着为了使用 WebForm UI 控件，您必须至少具备一些底层 Web 技术的知识。尤其是在设计风格的时候，CSS 知识是必不可少的。设计工具使得使用 CSS 更加流畅，但是你仍然需要知道 CSS 是什么，属性是做什么的，以及它们如何被浏览器呈现。

在我看来，当我们抛开抽象的概念，将设计工具视为开发人员生产力的辅助工具时，WebForm 设计工具的价值就体现出来了。紧密集成、混合常规 HTML 和 WebForm 元素的能力、包装精美的 CSS 以及属性/事件支持都非常有用。
