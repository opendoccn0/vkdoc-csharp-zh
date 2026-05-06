# 并行化

随着系统中越来越多的用户对内容进行标记和评论，你实际上创造了一个绝佳的数据挖掘机会，可以引导用户发现其兴趣范围内可能未曾找到的内容。通过这种方式，你可以深入了解你的受众，并洞察如何进一步扩大受众群体。

随着数据集不断增大，并行化的潜力也随之增长。假设某个用户对你关于本地汽车经销商的文章给出了很高的评分；而另一位对另一篇关于第三方汽车保修文章进行评分的用户，很可能也会对了解这篇文章感兴趣。你有能力分析这两位用户的选择，并据此提供相关内容的建议。

由于这类信息属于“即发即弃”类型（且数量可能迅速增长），因此它是并行化的绝佳候选。例如，如果我们根据评分搜索相关内容，可以轻松地将工作负载分配到多个线程：线程 A 可以搜索同类内容的高评分，线程 B 可以搜索中等评分，以此类推。收集到的信息可以在流程结束时轻松整合并展示给用户；正是这一特性使其对并行处理具有吸引力。

我们将从设计一些用于捕获用户数据的表和系统开始。目标是创建可嵌入的控件；这为我们未来更改、添加或删除功能提供了灵活性。首先，我们将使用清单 3-14 中所示的 T-SQL 代码创建一个用于存储标签的表。

标签的表定义非常简单。要定义标签数据，我们只需要以下两个字段：

- 标签的 ID 编号
- 标签的文本

***清单 3-14.** 定义包含标签的表的 T-SQL 代码*

```
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].Tags NOT NULL,
    [tagText] nvarchar COLLATE SQL_Latin1_General_CP1_CI_AS NOT NULL,
    CONSTRAINT [PK_Tags] PRIMARY KEY CLUSTERED ([tagID] ASC)
    WITH (
        PAD_INDEX = OFF,
        IGNORE_DUP_KEY = OFF)
    ON [PRIMARY]
) ON [PRIMARY]
```

我们将`tagID`列设置为自动递增字段，同时也是主键。接下来，我们需要一个表来存储应用于特定内容的标签。此表的定义（见清单 3-15）包含以下要求：

- 内容 ID 编号
- 所应用标签的 ID 编号
- 应用标签的用户 ID

***清单 3-15.** 定义特定内容标签条目的 T-SQL 代码*

```
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].ContentTags ON [PRIMARY]
```

![Image 39](img/index-81_1.jpg)

尽管这个结构相当简单，但它确实开辟了广泛的用途。例如，在处理标签时，当用户想要标记某内容时，提供该内容当前已应用的标签列表会很有用；用户只需点击标签列表即可添加或移除标签，这更加方便。一个很好的例子是热门网站 Delicious，它允许用户创建公开书签列表并为其添加标签以便于访问（见图 3-17）。

***图 3-17.** Delicious 网站支持一键标签和公开书签功能。*

页面底部的“标签”选项卡列出了特定内容（此处指网站或网站内的特定 URL）常用的标签；单击其中一个标签会自动将其添加到 NOTES 正下方的 TAGS 文本框中。再次单击该标签则会自动将其从文本框中移除。这是为用户提供的一个不错选项，也是如何在实际网站中应用标签的一个示例。

> **提示** 如果你以任何方式使用过 Delicious，可能会注意到标签选项卡允许你按字母顺序或出现频率对标签进行排序。按出现频率排序标签所需的数据处理，正是我会考虑作为并行化可能机会的领域。

## 客户端标签处理

通常我喜欢完全从数据层面反向工作，但我们的某些设计考虑会受到客户端实际处理标签方式的影响，因此我们将花一点时间构建标签嵌入控件及其必要的 JavaScript 代码。

首先，在我们的嵌入控件文件夹中添加一个名为`tags.ascx`的新控件。标签文件的标记代码如清单 3-16 所示。请注意，这不是最终实现；我们现在只是构建一个简单的（硬编码）测试。稍后我们将使其真正由数据驱动。

***清单 3-16.** 标签控件的标记和 JavaScript 代码*

```
<%@ Control Language="C#" AutoEventWireup="true" CodeFile="tags.ascx.cs"
    Inherits="embeddables_tags" %>
<!-- 如果愿意，可以移至外部 JavaScript 文件 -->
<script type="text/javascript">
    function ModifyTagList(tagname) {
        var tagboxContents = document.getElementById('txtTagBox').value;
        if (tagboxContents.indexOf(tagname) > -1) {
            tagboxContents = tagboxContents.replace(tagname + ' ', '');
            document.getElementById('txtTagBox').value = tagboxContents;
        }
        else {
            document.getElementById('txtTagBox').value += tagname + ' ';
        }
    }
</script>
<input id="txtTagBox" type="text" />
<p>
    <a href="#" onclick="javascript:ModifyTagList('apress');return false;">apress</a>
    <a href="#" onclick="javascript:ModifyTagList('book');return false;">book</a>
    <a href="#" onclick="javascript:ModifyTagList('.net');return false;">.net</a>
    <a href="#" onclick="javascript:ModifyTagList('c#');return false;">c#</a>
</p>
```

> **提示** 为什么每个超链接中的 JavaScript 调用都包含`return false;`？如果没有它，当用户点击链接时，哈希符号（`#`）会被附加到当前 URL 后面；`http://mysite.com/homepage/`会变成`http://mysite.com/homepage/#`。前面的方法能为用户带来更简洁的实现和体验。

让我们看看这里发生了什么；如果你是 JavaScript 专家，可以安全地跳过这部分，但其他人可能会对这里的分解说明感兴趣。

`ModifyTagList`方法接受一个参数：要添加或移除的标签名称。页面元素（`txtTagBox`）的值被赋给一个名为`tagBoxContents`的变量。我们检查这个值，看其中是否包含特定标签；如果包含，则需要移除它（用户第二次点击，因此希望将其从列表中移除）。如果不包含，则需要将其添加到`tagBoxContents`值中。最后，将`tagBoxContents`的值赋给`txtTagBox`元素。

![Image 40](img/index-83_1.png)

如图 3-18 所示，标签嵌入控件在技术上显示在第三位；这是因为模板嵌入控件优先于用户可编辑控件。不过，它在内容层次结构中次于文章嵌入控件。

***图 3-18.** 标签控件出现在内容中。*



点击这些标签中的某一个，会将该标签放入文本框；再次点击则会将其移除。JavaScript 代码会识别当前文本框中的标签，并且由于我们选择的设计方式，我们可以输入匹配的文本字符串，它也会被正确处理。例如，在文本框中输入`apress`，然后点击对应的标签链接；`apress`文本应立即从文本框中消失（见图 3-19）。

![Image 41](img/index-84_1.png)

**图 3-19.** 一些标签已被点击并添加到文本框中。注意 URL 保持干净。

这自然引出了一些明显的服务器端决策。我们可以轻松地按空格字符拆分文本框内容，得到一个标签元素数组；系统中已存在的标签无需添加到`Tags`表中，而不存在的标签则会被添加。

因此，我们需要按特定顺序处理信息，如下所示：

- 如果标签是新的，将其添加到系统并获取新分配的标签 ID。
- 如果标签不是新的，从`Tags`表中检索其 ID。
- 根据数组内容更新`ContentTags`表中每个用户的条目。

在开始创建存储过程来处理此问题之前，我们先编写一些 C# 服务器端代码；在着手编写存储过程之前，我们需要对数据处理做出一些判断。

### 完善标签嵌入控件

我们需要做的第一件事是再次打开标签嵌入控件，并调整其以支持数据驱动的方法，如清单 3-17 所示。我们将通过用 .NET `TextBox` 控件替换标准的 HTML `input` 元素来实现；我们还将添加一个`Panel`，用于包含一个`PlaceHolder`。`PlaceHolder`控件将作为基于数据库的实际标签链接的容器。

请注意，我们还定义了一些`CssClass`属性；虽然我们还没有为这些元素定义具体的样式，但我们肯定希望在后续进行一些优化，因此提前设置好钩子是有益的。

**清单 3-17.** 修改`tags.ascx`标记以支持数据驱动代码

```aspx-cs
<%@ Control Language="C#" AutoEventWireup="true" CodeFile="tags.ascx.cs"
    Inherits="embeddables_tags" %>

<!-- 如果愿意，可以移动到外部 JavaScript 文件 -->
<script type="text/javascript">
    function ModifyTagList(tagname) {
        var tagboxContents = document.getElementById('txtTagBox').value;
        if (tagboxContents.indexOf(tagname) > -1) {
            tagboxContents = tagboxContents.replace(tagname + ' ', '');
            document.getElementById('txtTagBox').value = tagboxContents;
        }
        else {
            document.getElementById('txtTagBox').value += tagname + ' ';
        }
    }
</script>

<asp:TextBox ID="txtTagBox" runat="server" CssClass="tagBox"></asp:TextBox>
<asp:Panel ID="pnlTagLinks" runat="server" CssClass="tagPanel">
    <asp:PlaceHolder ID="plcTagLinks" runat="server"></asp:PlaceHolder>
</asp:Panel>

<p>
    <a href="#" onclick="javascript:ModifyTagList('apress');return false;">apress</a>
    <a href="#" onclick="javascript:ModifyTagList('book');return false;">book</a>
    <a href="#" onclick="javascript:ModifyTagList('.net');return false;">.net</a>
    <a href="#" onclick="javascript:ModifyTagList('c#');return false;">c#</a>
</p>
```

为什么我们要在标记中保留段落元素和演示链接？因为点击这些链接不再会导致标签被添加到`TextBox`中。让我们来探究一下。

### 名称问题

如果你熟悉使用 .NET 母版页或用户控件构建的页面，你可能已经猜到了问题所在。你可能不知道的是，.NET 4 能多么轻松地让你纠正这个问题。标签无法更新的答案在于为用户生成的页面的 HTML 标记中。让我们查看此页面的源代码，看看哪里出了问题（见清单 3-18）。

**清单 3-18.** `ID`属性与我们的 JavaScript 期望的不匹配

```html
<!DOCTYPE html>
<html >
```



