# 第 3 章 ■ 并行化

***图 3–22.** `contentID` 的访问方式如同 URL 未被重写一般。*

由于我们无需费尽周折即可获取所需信息，因此可以将注意力转回构建理想 API，然后逆向推导（见代码清单 3–22）。一个简洁的实现方式是在点击 `LinkButton` 时，直接将必要信息传递给业务层；此时表示层无需承担任何实际职责（尽管我们可能希望向用户显示某些输出，以表明标签已成功保存）。

***代码清单 3–22.** 从使用场景逆向构建理想 API*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using Business;

public partial class embeddables_tags : System.Web.UI.UserControl
{
    protected void lnkSaveTags_Click(object sender, EventArgs e)
    {
        int tempUserID = -1;
        bool success = MetaContent.SaveTags(Request.QueryString["id"], txtTagBox.Text, tempUserID);
    }
}
```

■ **注意** 此 API 意味着我们将把额外功能整合到这个总括性的 `MetaContent` 类中。该类将用于存储标签、评分及其他形式的元数据（本质上是关于数据的数据）。

## 业务层中的标签处理

到目前为止，我们在业务层中创建的几个类本质上都是传递通道；表示层将它们用作与数据层通信的渠道（以及数据层的抽象）。

然而，标签处理的需求略有不同。我们需要解析标签列表，以便确定系统中标签的存在状态，并决定如何处理手头的数据。

让我们从为标签创建实体开始。

我们将在 `CommonLibrary` 项目的 `Entities` 文件夹中使用一个名为 `Tag.cs` 的类。该类将保存系统中标签的属性定义（见代码清单 3–23）。

***代码清单 3–23.** CMS 内容标签的实体定义*

```
namespace CommonLibrary.Entities
{
    /// <summary>
    /// 定义 CMS 中标签的属性
    /// </summary>
    public class Tag
    {
        public int? tagID { get; set; }
        public string tagText { get; set; }
    }
}
```

■ **注意** 我对 `tagID` 属性使用了可空整数，因为新生成的标签（在添加到数据库之前）尚未分配 `tagID`。

既然我们已经定义了实体，就可以开始在业务层中创建处理标签的方法。在 `Business` 项目中，我们需要一个名为 `MetaContent` 的类；代码清单 3–24 展示了该类的代码。

***代码清单 3–24.** `MetaContent` 类的骨架*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Business
{
    public static class MetaContent
    {
        /// <summary>
        /// 管理特定用户和内容的标签数据解析与存储
        /// </summary>
        /// <param name="contentID">CMS 页面的 ID</param>
        /// <param name="tags">以空格分隔的标签列表</param>
        /// <param name="userID">当前用户的 ID</param>
        /// <returns>如果保存成功则返回 true</returns>
        public static bool SaveTags(string contentID, string tags, int userID)
        {
            return false;
        }
    }
}
```

我们知道传入的标签列表将以空格分隔，因此需要一个方法来拆分该列表，并组装一个通用的 `List` 标签集合，供数据层使用（见代码清单 3–25）。

***代码清单 3–25.** 基于空格拆分标签列表的方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using CommonLibrary.Entities;

namespace Business
{
    public static class MetaContent
    {
        /// <summary>
        /// 管理特定用户和内容的标签数据解析与存储
        /// </summary>
        /// <param name="contentID">CMS 页面的 ID</param>
        /// <param name="tags">以空格分隔的标签列表</param>
        /// <param name="userID">当前用户的 ID</param>
```



/// <returns>如果保存成功则返回 true</returns>
`public static bool SaveTags(string contentID, string tags, int userID)`
```
{
    return false;
}
```

/// <summary>
/// 按空格字符分割标签列表
/// </summary>
/// <param name="tags">以空格分隔的标签列表</param>
/// <returns>一个泛型标签列表</returns>

## 第 3 章 ■ 并行化

`public static List<Tag> SplitTags(string tags)`
```
{
    var tagList = new List<Tag>();
    foreach (var t in tags.Split(' '))
    {
        tagList.Add(new Tag { tagID = null, tagText = t });
    }
    return tagList;
}
```

虽然列表中的每个标签初始配置为 `tagID` 属性为 `null`，但随着时间推移和系统中标签数量的增长，我们很可能会遇到已经定义过的标签，因此应该一致地使用它们的 `tagID`。为此，我们添加一个方法，用于根据数据库内容返回已分配 ID 的标签列表（参见清单 3-26）。

**清单 3-26.** 添加用于填充可用 `tagID` 的方法

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using CommonLibrary.Entities;

namespace Business
{
    public static class MetaContent
    {
        /// <summary>
        /// 管理特定用户和内容的标签解析与存储
        /// </summary>
        /// <param name="contentID">CMS 页面的 ID</param>
        /// <param name="tags">以空格分隔的标签列表</param>
        /// <param name="userID">当前用户的 ID</param>
        /// <returns>如果保存成功则返回 true</returns>
        public static bool SaveTags(string contentID, string tags, int userID)
        {
            return false;
        }

        /// <summary>
        /// 按空格字符分割标签列表
        /// </summary>
        /// <param name="tags">以空格分隔的标签列表</param>
        /// <returns>一个泛型标签列表</returns>
        public static List<Tag> SplitTags(string tags)
        {
            var tagList = new List<Tag>();
            foreach (var t in tags.Split(' '))
            {
                tagList.Add(new Tag { tagID = null, tagText = t });
            }
            return tagList;
        }

        /// <summary>
        /// 检查数据库以填充可用的 tagID
        /// </summary>
        /// <param name="tagList">一个泛型标签列表</param>
        /// <returns>填充了现有 tagID 的标签列表</returns>
        public static List<Tag> FillExistingTagIDs(List<Tag> tagList)
        {
            return Data.MetaContent.FillExistingTagIDs(tagList);
        }
    }
}
```

默认情况下，T-SQL 没有任何原生方法来处理从服务器端代码传递的数组。我们可以通过多种方式处理这种情况；虽然功能上可行，但如果为每个提供的标签都运行一个存储过程，性能会相当差。我们可以选择在存储过程中动态组装 SQL 语句。但由于实际工作负载非常简单，我们选择不使用存储过程，而是在 Data 项目中创建一个单一的动态 SQL 语句。

在 Data 项目中创建一个名为 `MetaContent.cs` 的新类文件；我们将创建一个名为 `FillExistingTagIDs` 的方法来满足 Business 项目的期望。我们先编写这段代码（参见清单 3-27），然后讨论中间较复杂部分的目的。

**清单 3-27.** 数据层中的 `MetaContent` 类

```
using System;
using System.Data;
using System.Data.SqlClient;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using CommonLibrary.Entities;

namespace Data
{
    public static class MetaContent
    {
        /// <summary>
        /// 检查数据库以填充可用的 tagID
        /// </summary>
        /// <param name="tagList">一个泛型标签列表</param>
        /// <returns>填充了现有 tagID 的标签列表</returns>
        public static List<Tag> FillExistingTagIDs(List<Tag> tagList)
        {
            var existingTags = new List<Tag>();
            using (var conn = Factory.GetConnection())
            {
                var comm =
```



`new SqlCommand("SELECT tagID, tagText FROM Tags WHERE tagText IN (", conn);`  
`foreach (var t in tagList)`  
`{`  
`    // 在追加前移除传入标签列表中的潜在不安全字符`  
`    t.tagText = t.tagText.Replace("'", "''").Replace(";", "");`  
`    comm.CommandText += "'" + t.tagText.ToLower() + "'";`  
`}`  
`comm.CommandText = comm.CommandText.Replace("''", "','");`  
`comm.CommandText += ")";`  
`try`  
`{`  
`    conn.Open();`  
`    var reader = comm.ExecuteReader();`  
`    while (reader.Read())`  
`    {`  
`        existingTags.Add(`  
`            new Tag { tagID = reader.GetInt32(0),`  
`                      tagText = reader.GetString(1) }`  
`        );`  
`    }`  
`}`  
`finally`  
`{`  
`    conn.Close();`  
`}`  
`}`  
`return existingTags;`  
`}`  
`}`  
`}`  

> **注意** 在开发者之间，关于应该只使用存储过程还是动态 SQL 语句，一直存在一场彻底的圣战。我个人通常偏好存储过程，即便仅仅是因为熟悉。一个常见的论点是，存储过程在性能计划方面能更好地被 SQL Server 维护，因此过程执行应该更快。就我们的标签代码而言，它执行频率不高且很可能经常变动，因此我对这个有限过程的性能并不特别担忧。

![图片 45](img/index-96_1.png)

## 第 3 章 ■ 并行化

初始代码段的目的是遍历每个标签，移除可能引入 SQL 注入机会的不安全字符，最后将每个标签名称追加到一条 SQL 语句中（参见清单 3-28）。

***清单 3-28.** 解析标签以移除不安全字符并构建 SQL 语句*  
```csharp
var comm = new SqlCommand("SELECT tagID, tagText FROM Tags WHERE tagText IN (", conn);
foreach (var t in tagList)
{
    // 在追加前移除传入标签列表中的潜在不安全字符
    t.tagText = t.tagText.Replace("'", "''").Replace(";", "");
    comm.CommandText += "'" + t.tagText.ToLower() + "'";
}
comm.CommandText = comm.CommandText.Replace("''", "','");
comm.CommandText += ")";
```

本质上，此方法的目的是创建一个大型的、通用的 SQL `IN` 语句。最终结果是将一条类似 `SELECT tagID, tagText FROM Tags WHERE tagText IN ('foo', 'bar')` 的语句传递给数据库。

### POST 问题

在此阶段，在我们完成这些层的连接之前，代码是可以编译并运行的。如果我们这样做，可以点击任意示例标签链接将其添加到 `TextBox` 中，然后点击 `Save my Tags` 按钮。如果这样做，我们会看到如图 3-23 所示的结果；请注意，该问题仅在回发到服务器时出现。

***图 3-23.** 存在一个我们尚未遇到的与回发相关的问题。*

## 第 3 章 ■ 并行化

可以合理地假设，由于我们承担了 URL 解析和路由的责任，可能在某个环节混淆了 .NET。值得注意的是，在我们点击 `LinkButton` 后，URL 发生了变化；现在 URL 末尾包含了 `?id=1`。让我们查看一下页面的源代码（参见清单 3-29）。

***清单 3-29.** 注意表单元素的 Action 属性*  
```html
<!DOCTYPE html>
<html >
<head id="Head1"><title>
CMS 内容页面
</title>
<!-- 样式表 -->
<link href="../css/main.css" rel="stylesheet" type="text/css" />
<!-- 客户端库 -->
<script src="js/jquery-1.3.2.min.js" type="text/javascript"></script>
</head>
<body>
<form name="form1" method="post" action="?id=1" id="form1">
<!-- 为简洁起见，其余标记已省略 -->
```

问题在于表单的 `action` 被设置为 `?id=1`，这会被追加到当前 URL 之后。

在 .NET 4 之前，我们的解决方案必须涉及使用正则表达式修改表单元素的 `action` 属性，或者在 `Global.asax` 文件中进行额外的检查和比较（这因此会包含额外的代码来将值解析为友好 URL）。



