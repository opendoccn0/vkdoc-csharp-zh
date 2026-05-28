# 第 2 章 ■ CMS 架构与开发

```csharp
sb.AppendLine("[示例文本输出 – 可嵌入组件已正确加载。]");
sb.AppendLine("</div>");
output.Write(sb.ToString());
```

## 可嵌入组件权限

在 CMS 开发过程中决定，关于哪些可嵌入对象允许在特定存储桶中的限制将沿用自上一版 CMS，尽管实现方式需要大幅清理。

`CommonLibrary`项目包含一个名为`Permissions`的文件夹，该文件夹内又包含一个名为`EmbeddablePermissions`的类。如代码清单 2-7 所示，该类定义了描述可嵌入组件可设置权限的标志枚举。

**代码清单 2-7.** 可嵌入组件可用的权限

```csharp
using System;

namespace CommonLibrary.Permissions
{
    /// <summary>
    /// 定义可嵌入组件可能的存储桶位置。
    /// </summary>
    [Flags]
    public enum EmbeddablePermissions
    {
        None = 0,
        AllowedInHeader = 2,
        AllowedInPrimaryNav = 4,
        AllowedInContent = 8,
        AllowedInSubNav = 16,
        AllowedInFooter = 32
    }
}
```

> **提示** 该枚举已标记了`[Flags]`特性；这允许对枚举值应用按位运算，例如 AND、OR、NOT 和 XOR。有关该主题的更多信息，请查阅 MSDN C#编程指南，网址为`http://msdn.microsoft.com/en-us/library/cc138362.aspx`。

代码清单 2-6 描述了一个简单的 CMS 可嵌入组件，它包含一个名为`Permissions`的属性。对于该可嵌入组件而言，它被允许出现在页面的所有五个存储桶中。限制对存储桶的访问非常容易；代码清单 2-8 展示了一个可嵌入组件的示例权限，该组件仅允许出现在主级和次级导航存储桶中。

![图片 18](img/index-51_1.jpg)

**代码清单 2-8.** 更具限制性权限的示例

```csharp
public EmbeddablePermissions Permissions
{
    get
    {
        return (EmbeddablePermissions.AllowedInPrimaryNav |
                EmbeddablePermissions.AllowedInSubNav);
    }
}
```

除了灵活之外，这种方法还消除了开发者记忆哪些区域映射到哪个整数值的需要。Visual Studio IDE 提供的 IntelliSense 增强了可嵌入组件的开发工作，如图 2-5 所示。

CMS 中的可嵌入组件权限采用选择加入机制；默认情况下，可嵌入组件无权存在于任何页面的任何位置。开发者必须指定控件在页面上的有效位置。

这似乎与通常的操作方式相反；让存储桶定义其可以包含哪些内容似乎更有意义。从某种程度上说，这是对的，但这要求 CMS 更多地了解它将托管的控件。这种方法将确定有效位置的控制权交给了创建可嵌入组件的开发者，而 CMS 则简单地尊重这些意愿，并根据需要忠实地允许或限制。

**图 2-5.** 通过 IntelliSense 轻松访问权限

![图片 19](img/index-52_1.png)

## 处理 CMS 内容

现在我们已经了解了应用程序的整体架构，并探讨了页面构建和内部应用权限的底层细节；在此阶段，我们可以讨论“内容管理系统”中的“内容”部分。系统中的内容大致可以分为两个表：`Content`和`ContentVersion`。我们将分别介绍它们。

### Content 表

系统中最高级别的内容是相当基础的`Content`表。如图 2-6 所示，这是系统在检索将组装成最终 CMS 页面的素材时的第一站。

**图 2-6.** Content 表的结构

请注意，此表并未定义页面上是否会找到存储桶或可嵌入组件；它仅定义了唯一标识页面的 GUID、页面标题、页面所在站点的 ID，以及指向站点树中其他元素的指针。

![图片 20](img/index-53_1.png)

### ContentVersion 表

系统中第二级内容是`ContentVersion`表。如图 2-7 所示，这是系统在创建页面时的第二站。

**图 2-7.** ContentVersion 表的结构

每次用户保存其页面的修订版本时，此表都会更新。会为内容创建一个唯一标识符，并创建一个指向`Content`表中该修订版本条目的指针。用户可以将任何特定版本切换为“活动”状态；当 CMS 加载页面数据时，它将基于`isLive`字段设置为`true`的修订版本进行加载。最后，还有一个时间戳字段用于表示修订版本的创建时间。

### 按需组装内容

CMS 中用于组装内容的实际处理管道相当直接；图 2-8 使用一些虚构数据对其进行了列举。请注意，为节省空间，ID 使用的是整数而非 GUID。在实际的 CMS 代码中，所有标识符都是 GUID。

![图片 21](img/index-54_1.jpg)

**图 2-8.** CMS 中的内容处理过程

从图 2-8 中需要理解的重点是，`ContentVersion ID`字段的值实际上是 CMS 中内容检索的核心。`Content`表主要用于将友好的 URL 映射到一段内容，并为内容的不同修订版本提供父容器。

一旦识别出一段内容，`ContentVersion ID`将在请求的剩余部分中用于标识应传递给客户端的特定修订版本。这自然引出了可嵌入对象如何处理内容版本控制的话题。

### 可嵌入对象如何处理版本

我们在本章前面看到，`IEmbeddable`接口定义了可嵌入对象为了在 CMS 中使用而必须遵守的契约。代码清单 2-9 再次描述了该接口。

**代码清单 2-9.** IEmbeddable 接口

```csharp
using System;
using CommonLibrary.Permissions;

namespace CommonLibrary.Interfaces
{
    /// <summary>
    /// 可嵌入组件预期实现的接口。
    /// </summary>
    public interface IEmbeddable
    {
        Guid ContentID { get; set; }
        string EmbeddableName { get; }
        int EmbeddableID { get; }
        EmbeddablePermissions Permissions { get; set; }
    }
}
```

注意加粗显示的`ContentID`属性；这是 CMS 将特定版本内容的 ID 提供给可嵌入组件的地方。如前所述，可嵌入组件负责自身的版本控制，这意味着可嵌入组件可以决定如何（或是否）需要存储其自身内容的修订版本。

为什么可嵌入组件不存储修订版本？一个简单的例子可能是显示在 XML 文件中定义的轮播广告的可嵌入组件。当用户保存包含该可嵌入组件的页面时，将创建一个新的`ContentVersion ID`并传递给该可嵌入组件，以便它可以保存一个新的修订版本。对于这个可嵌入组件来说，内容没有变化；没有什么需要保存的。

可嵌入组件如何处理此类情况可能多种多样且各不相同，这正是将此类职责从 CMS 核心移交出去的动机。系统将简单地在其端创建必要的数据，并将该信息传递给其中的任何组件。只要每个组件使用相同的语言（即在彼此之间传递相同的版本 ID），CMS 就能在知道可嵌入控件正在根据需要处理自身职责的情况下正常运行。

## 总结

本章为后续的技术讨论奠定了基础。我们讨论了 CMS