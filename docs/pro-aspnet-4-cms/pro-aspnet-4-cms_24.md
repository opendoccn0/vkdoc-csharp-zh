# 并行化

这是.NET 世界中一个长期存在的问题，它促使开发者提出了各种独特的解决方案，其中一些比其他方案更成功。当.NET 渲染页面并构建最终输出以交付给客户端时，在某些情况下，特定控件的`ID`会被.NET Framework 修改，以确保元素在页面层次结构中具有唯一的`ID`。

不用说，这可能会对客户端代码造成严重破坏，因为客户端代码不知道控件层次结构的修改。框架长期以来一直提供`.ClientID`属性供开发者使用，该属性会返回已生成的特定`ID`，但这实际上是一种权宜之计；我们从未在是否希望控件拥有重命名`ID`的问题上拥有选择权。

有时它是一个方便的救星；其他时候它则是一个真正的麻烦。

要在 Visual Studio 中解决此问题，如果属性窗口未显示在屏幕右侧，请按`F4`激活它。在`tags.ascx`文件上切换到拆分模式或设计模式，然后单击`TextBox`控件。右侧的属性窗口中有一个名为`ClientIDMode`的设置，包含多种选项。现在，选择`Static`（参见图 3-20）。

**图 3-20.** 在这种情况下，`ClientIDMode`应设置为`Static`。

现在如果我们再次点击标签链接，一切功能将恢复如初。

能够完全改变页面内控件命名方式的能力是一个巨大的时间节省器，并且在处理基于母版页或嵌套用户控件（例如我们正在构建的 CMS）的复杂页面时非常方便。如果您对其他`ClientIDMode`设置的作用感到好奇，它们详细说明如下：

- `Inherit`是默认设置；具有此设置的控件将继承其父控件的`ClientIDMode`设置。
- `Legacy`使用与旧版.NET Framework 相同的命名约定。如果在控件层次结构中的任何位置都没有定义`ClientIDMode`设置，则此设置将覆盖`Inherit`成为默认值。



`Predictable`主要用于数据重复器样式的控件。例如，如果我们定义了一个站点树，可能希望控件的`ID`自动绑定到数据源的主键，在本例中即`contentID`字段。

## 第 3 章 ■ 并行化

“属性”窗口只是代码中定义属性的快捷方式。你会注意到`tags.ascx`文件已更新，并且`TextBox`控件上设置了`ClientIDMode`属性。如果你更喜欢手动编辑，当然也可以这样做（参见**清单 3-19**）。

***清单 3-19.** 在控件标记中定义的`ClientIDMode`属性*

```
<asp:TextBox ID="txtTagBox" runat="server" CssClass="tagBox"
ClientIDMode="Static"></asp:TextBox>
```

现在我们已经解决了客户端 ID 问题，可以安全地删除`tags.ascx`文件中`<p>`标签之间的所有内容，只保留 JavaScript 和.NET 控件。

### 处理标签输入

流程的下一步是允许用户更新标签列表，并将该数据发送到服务器。一个潜在的问题是，到目前为止我们还没有设置任何让用户创建账户和建立用户 ID 的方法，因此从技术上讲，我们无法根据之前定义的表结构来存储信息。目前，我们假设用户 ID 为`-1`，稍后我们将删除所有`-1`的条目。

我们应该首先向控件添加一个按钮，允许用户使用他们选择的标签进行更新。你可以使用`LinkButton`或常规`Button`；我倾向于使用`LinkButton`（参见**清单 3-20**），但决定权在你。**图 3-21**显示了此更改的结果。

***清单 3-20.** 使用`LinkButton`保存标签信息*

```
<%@ Control Language="C#" AutoEventWireup="true" CodeFile="tags.ascx.cs"
Inherits="embeddables_tags" %>

<!-- 如果你愿意，可以将其移至外部 JavaScript 文件 -->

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

<asp:TextBox ID="txtTagBox" runat="server" CssClass="tagBox"
ClientIDMode="Static"></asp:TextBox>

<asp:LinkButton ID="lnkSaveTags" runat="server" CssClass="tagButton" ClientIDMode="Static"
Text="保存我的标签"></asp:LinkButton>

<asp:Panel ID="pnlTagLinks" runat="server" CssClass="tagPanel">
    <asp:PlaceHolder ID="plcTagLinks" runat="server"></asp:PlaceHolder>
</asp:Panel>
```

![Image 43](img/index-89_1.png)

## 第 3 章 ■ 并行化

***图 3-21.** 已向可嵌入控件添加了一个`LinkButton`。*

现在我们可以定义用户点击“保存”按钮以保留其标签时的行为。从之前的数据定义中我们知道，对于与用户评论相关的大部分数据，我们将依据`contentID`值进行关联；问题在于，鉴于地址栏只显示`/homepage-test/`，如何访问这个`contentID`值？

幸运的是，CMS 执行 URL 重写的方式有效地保留了此信息，并且可以像正常情况下一样访问它。`Request.QueryString`集合只是一个由传入请求参数填充的键值对列表；访问此集合并不特别依赖于地址栏内容。通过示例可能是展示此概念的最简单方法（参见**清单 3-21**和**图 3-22**）。

***清单 3-21.** 通过修改`tags.ascx.cs`进行简单测试*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

public partial class embeddables_tags : System.Web.UI.UserControl
{
    protected void Page_Load(object sender, EventArgs e)
    {
        Response.Write("此页面的 contentID 为 " + Request.QueryString["id"]);
    }
}
```

![Image 44](img/index-90_1.jpg)



