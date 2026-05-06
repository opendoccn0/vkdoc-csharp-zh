# 存储桶的概念

存储桶的概念源于本 CMS 在设计之初试图取代的旧系统中所存在的一些问题。旧系统中某些控件仅允许出现在页面的特定区域；例如，将页脚内容放在内容区域中间显然不太合理。

旧系统的实现方式最终变得复杂且笨拙：区域被编号，共存规则不明确且难以操作（更不用说重复性了）。要明确指定某个控件可以存在于这个区域和那个区域，但不能存在于另一个区域，并非易事。这还要求开发人员不断查阅哪些区域对应哪些编号。总的来说，这给各方面都带来了麻烦。

对于本 CMS，任何页面都有五个主要区域（或称存储桶）；没有哪个是必需的，但每个存储桶最多只能出现一次。它们允许使用枚举标志来非常有效地管理权限，我们稍后将对此进行讨论。

- 页眉
- 主导航
- 内容
- 次导航
- 页脚

尽管没有哪个存储桶是必需的，但控件不允许存在于这些存储桶之外；其原因我们稍后将进行讨论。

图 2-4 直观地展示了这些存储桶。重要的是要记住，存储桶本质上是页面上将出现的控件的抽象容器；因此，尽管图 2-4 展示了此类内容的一种典型组织方式，但它仅仅是一种排列方式，绝非在 CMS 中布局页面的唯一方法。

![Image 17](img/index-48_1.png)

**图 2-4.** CMS 页面拥有多个存储桶来容纳页面控件。

### 可嵌入对象

可嵌入对象，或称*embeddables*（CMS 中的称呼），是任何 CMS 页面的核心组成部分。它们是继承自`IEmbeddable`接口的服务器控件，并以非常有限的方式与 CMS 核心本身进行通信。它们只能存在于存储桶容器内；因此，它们与.NET WebPart 有些类似。

> **注意：** 选择服务器控件而非用户控件，是为了促进和鼓励跨多个系统的组件复用；此外，它们允许更轻松地部署到生产环境，并且可以存储在可浏览网页之外。

可嵌入对象负责自身的数据访问、版本控制、建立关于可接受位置的权限等。CMS 只知道通过`IEmbeddable`接口通信的内容，除此之外，它无需处理系统中任何单个组件的底层细节。

清单 2-6 展示了一个简单的 CMS 可嵌入对象，它向页面显示一个包含某些文本的`<div>`。虽然目前理解服务器控件或 MEF 并非关键（因为两者都将在第 4 章中介绍），但清单 2-6 中高亮显示的代码代表了可嵌入对象如何处理存储桶权限，我们接下来将对此进行讨论。

**清单 2-6.** 一个向页面显示少量文本的简单可嵌入对象

```csharp
using CommonLibrary.Interfaces;
using CommonLibrary.Permissions;

namespace Content
{
    [Export(typeof(IEmbeddable))]
    [DefaultProperty("Text")]
    [ToolboxData("<{0}:Content runat=server></{0}:Content>")]
    public class Content : WebControl, IEmbeddable
    {
        public Guid ContentID { get; set; }

        public EmbeddablePermissions Permissions
        {
            get
            {
                return (EmbeddablePermissions.AllowedInContent |
                        EmbeddablePermissions.AllowedInFooter |
                        EmbeddablePermissions.AllowedInHeader |
                        EmbeddablePermissions.AllowedInPrimaryNav |
                        EmbeddablePermissions.AllowedInSubNav);
            }
        }

        public string EmbeddableName
        {
            get { return "Content"; }
        }

        public int EmbeddableID
        {
            get { return 4; }
        }

        protected override void Render(HtmlTextWriter writer)
        {
            RenderContents(writer);
        }

        protected override void RenderContents(HtmlTextWriter output)
        {
            StringBuilder sb = new StringBuilder();
            sb.AppendLine("<div id=\"content\">");
        }
    }
}
```



