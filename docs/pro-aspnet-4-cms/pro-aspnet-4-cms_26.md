# .NET 4 中的表单操作属性处理

.NET 4 引入了一种更便捷的方式来处理这种情况，这应该会让过去遇到过此问题的开发者感到满意。现在我们可以直接修改表单元素的`action`属性，而无需绕任何弯路。打开`content.aspx.cs`文件，修改`Form_Load`方法（参见清单 3–30）。

***清单 3–30.** 我们可以直接访问表单的 Action 属性*

```
protected void Page_Load(object sender, EventArgs e)
{
    int id = Convert.ToInt32(Request.QueryString["id"]);
    form1.Action = HttpContext.Current.Request.RawUrl.ToString().ToLower();
    LoadTemplate(id);
    LoadContent(id);
}
```

如果再次运行应用程序，点击`LinkButton`将不再导致“死亡黄页”。查看源代码确认我们的努力已成功（参见清单 3–31）。

***清单 3–31.** Action 属性已被动态修改*

```
<!DOCTYPE html>
<html >
<head id="Head1"><title>
CMS Content Page
</title>
<!-- stylesheets -->
<link href="../css/main.css" rel="stylesheet" type="text/css" />
<!-- client-side libraries -->
<script src="js/jquery-1.3.2.min.js" type="text/javascript"></script>
</head>
<body>
<form name="form1" method="post" action="/homepage-test/" id="form1">
<!-- the remaining markup has been snipped for brevity -->
```

### 最终确定标签存储

解决了这个问题后，我们现在可以将注意力集中在基于内容存储标签的最后步骤上。让我们打开业务层中的`MetaContent.cs`类，并进行清单 3–32 所示的修改。

***清单 3–32.** 在可用时更新标签*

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
        /// Manages the parsing and storage of tag data for a particular user and content
        /// </summary>
        /// <param name="contentID">the ID of a CMS page</param>
        /// <param name="tags">a space-delimited list of tags</param>
        /// <param name="userID">the ID of the current user</param>
        /// <returns>true if the save was successful</returns>
        public static bool SaveTags(string contentID, string tags, int userID)
        {
            try
            {
                // assemble a generic List of tag elements
                var tagList = SplitTags(tags);
                // determine which tags already exist in the system
                tagList = FillExistingTagIDs(tagList);
            }
            catch(Exception ex)
            {
                // we want to pass the exception up to the parent method
                throw ex;
            }
            return true;
        }

        /// <summary>
        /// Splits a list of tags on the space character
        /// </summary>
        /// <param name="tags">a space-delimited list of tags</param>
        /// <returns>a generic list of Tags</returns>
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
        /// Checks the database to fill tagIDs where available
        /// </summary>
        /// <param name="tagList">a generic list of tags</param>
        /// <returns>the list of tags with any existing tagIDs filled in</returns>
        public static List<Tag> FillExistingTagIDs(List<Tag> tagList)
        {
            var existingTags = Data.MetaContent.FillExistingTagIDs(tagList);
            foreach(var t in tagList)
            {
                foreach (var e in existingTags)
                {
                    if (t.tagText == e.tagText)
                    {
                        t.tagID = e.tagID;
                    }
                }
            }
            return tagList;
        }
    }
}
```

`FillExistingTagIDs`方法已进行了显著更新：首先，它检索系统中的标签列表。接着，它循环遍历传入方法的每个标签，然后通过子循环迭代每个已存在的标签。如果两者之间存在匹配的标签，则更新父标签列表。

此方法的最终结果是，我们获得了一个完整的标签列表，其中可用位置的 ID 已填充。

现在我们可以向系统添加一些示例标签，并测试业务层处理的功能。清单 3–33 所示的 T-SQL 语句将向数据库添加测试链接的值。

***清单 3–33.** 用于创建一些示例标签的小型 T-SQL 语句*

```
INSERT INTO Tags (tagText)
```



