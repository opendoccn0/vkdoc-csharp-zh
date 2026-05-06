# 第 3 章 ■ 并行化

```csharp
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
        /// <returns>保存成功则返回 true</returns>
        public static bool SaveTags(string contentID, string tags, int userID)
        {
            try
            {
                // 组装标签元素的泛型列表
                var tagList = SplitTags(tags);
                // 确定系统中已存在的标签
                tagList = FillExistingTagIDs(tagList);
                // 向系统插入新标签
                InsertNewTagEntities(tagList);
            }
            catch(Exception ex)
            {
                // 将异常向上传递给父方法
                throw ex;
            }
            return true;
        }

        /// <summary>
        /// 按空格字符分割标签列表
        /// </summary>
        /// <param name="tags">以空格分隔的标签列表</param>
        /// <returns>标签的泛型列表</returns>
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
        /// <param name="tagList">标签的泛型列表</param>
        /// <returns>已填充现有 tagID 的标签列表</returns>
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

        /// <summary>
        /// 向数据库插入新标签
        /// </summary>
        /// <param name="tagList">标签的泛型列表</param>
        public static void InsertNewTagEntities(List<Tag> tagList)
        {
            foreach (var t in tagList)
            {
                if (t.tagID == null)
                {
                    Data.MetaContent.InsertNewTagEntity(t.tagText);
                }
            }
        }
    }
}
```

如果我们运行应用程序，可以从提供的链接中选择一个或两个标签，并额外提供一个新标签。然后点击`Save my Tags`，数据库就会更新为新标签。

### 内容标签

我们已经建立了一个系统，当用户输入标签时，标签会被添加到系统中；当用户为内容输入标签名称时，系统中不存在的标签会自动添加。接下来我们需要做的是提供功能，根据提供的用户数据，为特定内容存储标签 ID 数据。

我们可以从一个简单的存储过程开始，该过程清除特定用户和内容 ID 的内容标签条目（参见清单 3-37）。

**清单 3-37.** *用于清除用户和特定内容 ID 的内容标签的小型存储过程*

```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE ClearContentTagsByUserAndContentID
    @contentID INT,
    @userID INT
AS
BEGIN
    SET NOCOUNT ON;
    DELETE FROM ContentTags WHERE contentID = @contentID
        AND userID = @userID
END
GO
```

接下来，我们需要一个过程，用于为特定内容和给定用户插入新标签（参见清单 3-38）。

**清单 3-38.** *用于为内容和用户插入标签的存储过程*

```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE InsertContentTagsByUserAndContentID
    @contentID INT,
    @tagID INT,
    @userID INT
AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO ContentTags VALUES (@contentID, @tagID, @userID)
END
GO
```

现在我们需要修改数据层中的`MetaContent`类，以使用这两个过程（参见清单 3-39）。

**清单 3-39.** *在数据层调用我们的存储过程*

```csharp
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
```



/// <summary>
/// <param name="tagList">标签的泛型列表</param>
/// <returns>已填充现有标签 ID 的标签列表</returns>
public static List<Tag> FillExistingTagIDs(List<Tag> tagList)
{
    var existingTags = new List<Tag>();
    using (var conn = Factory.GetConnection())
    {
        var comm = new SqlCommand("SELECT tagID, tagText FROM Tags WHERE tagText IN (", conn);
        foreach (var t in tagList)
        {
            // 在追加前移除传入标签列表中可能不安全的字符
            t.tagText = t.tagText.Replace("'", "''").Replace(";", "");
            comm.CommandText += "'" + t.tagText.ToLower() + "'";
        }
        comm.CommandText = comm.CommandText.Replace("''", "','");
        comm.CommandText += ")";
        try
        {
            conn.Open();
            var reader = comm.ExecuteReader();
            while (reader.Read())
            {
                existingTags.Add(
                    new Tag {
                        tagID = reader.GetInt32(0),
                        tagText = reader.GetString(1)
                    }
                );
            }
        }
        finally
        {
            conn.Close();
        }
    }
    return existingTags;
}

/// <summary>
/// 向数据库中插入新的标签实体
/// </summary>
/// <param name="tagText">标签名称</param>
public static void InsertNewTagEntity(string tagText)
{
    using (var conn = Factory.GetConnection())
    {
        var comm = new SqlCommand("InsertNewTagEntity", conn);
        comm.Parameters.AddWithValue("@tagText", tagText);
        comm.CommandType = CommandType.StoredProcedure;
        try
        {
            conn.Open();
            comm.ExecuteNonQuery();
        }
        finally
        {
            conn.Close();
        }
    }
}

/// <summary>
/// 清除某内容和用户的标签
/// </summary>
/// <param name="contentID">内容 ID（整数）</param>
/// <param name="userID">用户 ID（整数）</param>
public static void ClearContentTagsByUserAndContentID(int contentID, int userID)
{
    using (var conn = Factory.GetConnection())
    {
        var comm = new SqlCommand("ClearContentTagsByUserAndContentID", conn);
        comm.Parameters.AddWithValue("@contentID", contentID);
        comm.Parameters.AddWithValue("@userID", userID);
        comm.CommandType = CommandType.StoredProcedure;
        try
        {
            conn.Open();
            comm.ExecuteNonQuery();
        }
        finally
        {
            conn.Close();
        }
    }
}

/// <summary>
/// 为某用户和内容 ID 插入新标签
/// </summary>
/// <param name="contentID">内容 ID（整数）</param>
/// <param name="tagID">标签 ID（整数）</param>
/// <param name="userID">用户 ID（整数）</param>
public static void InsertContentTagsByUserAndContentID(int contentID, int tagID, int userID)
{
    using (var conn = Factory.GetConnection())
    {
        var comm = new SqlCommand("InsertContentTagsByUserAndContentID", conn);
        comm.Parameters.AddWithValue("@contentID", contentID);
        comm.Parameters.AddWithValue("@tagID", tagID);
        comm.Parameters.AddWithValue("@userID", userID);
        comm.CommandType = CommandType.StoredProcedure;
        try
        {
            conn.Open();
            comm.ExecuteNonQuery();
        }
        finally
        {
            conn.Close();
        }
    }
}

此过程的最后一步是在业务层将所有内容整合在一起。已对`MetaContent`类进行了修改（参见清单 3-40）。

**清单 3-40.** 业务层已修改为保存内容标签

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
        /// <returns>保存成功则返回 true</returns>
        public static bool SaveTags(string contentID, string tags, int userID)
        {
            try
            {
                // 组装标签的泛型列表
                var tagList = SplitTags(tags);
                // 确定系统中已存在的标签
                tagList = FillExistingTagIDs(tagList);
                // 向系统插入新标签
                InsertNewTagEntities(tagList);
                // 为此内容插入标签
                InsertNewContentTags(tagList, Convert.ToInt32(contentID), userID);
            }
            catch(Exception ex)
            {
                // 将异常向上传递给父方法
                throw ex;
            }
            return true;
        }

        /// <summary>
        /// 按空格字符拆分标签列表
        /// </summary>
        /// <param name="tags">以空格分隔的标签列表</param>
        /// <returns>标签的泛型列表</returns>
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
        /// 检查数据库以填充可用的标签 ID
        /// </summary>
        /// <param name="tagList">标签的泛型列表</param>
        /// <returns>已填充现有标签 ID 的标签列表</returns>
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

        /// <summary>
        /// 向数据库插入新标签
        /// </summary>
        /// <param name="tagList">标签的泛型列表</param>
        public static void InsertNewTagEntities(List<Tag> tagList)
        {
            foreach (var t in tagList)
            {
                if (t.tagID == null)
                {
                    Data.MetaContent.InsertNewTagEntity(t.tagText);
                }
            }
        }

        /// <summary>
        /// 为某内容插入新标签
        /// </summary>
        /// <param name="tagList">标签的泛型列表</param>
        /// <param name="userID">用户 ID（整数）</param>
        public static void InsertNewContentTags(List<Tag> tagList, int contentID, int userID)
        {
            // 再次调用填充方法以获取所有标签 ID
            var existingTags = Data.MetaContent.FillExistingTagIDs(tagList);
            // 清除此内容的现有标签
            Data.MetaContent.ClearContentTagsByUserAndContentID(contentID, userID);
            foreach (var e in existingTags)
            {
                // ID 必须从可空类型显式转换
                Data.MetaContent.InsertContentTagsByUserAndContentID(
                    Convert.ToInt32(e.tagID), contentID, userID
                );
            }
        }
    }
}
```

## 总结

在减轻并行处理难度方面，.NET 4 为开发者提供了大量功能。我们讨论了并行化背后的概念，以及在开发并行代码时经常遇到的一些潜在（且常见）陷阱。我们探索了任务并行库（TPL）和 PLINQ，然后利用它们创建了一个 CMS 可嵌入组件，该组件对用户信息的示例数据集进行操作，以比较和对比性能影响。我们还了解了如何在 CMS 中实现标签功能，这是另一个利用并行化技术进行数据挖掘的优秀数据源。接下来，我们将更详细地探讨可嵌入控件；MEF 及其插件功能构成了 CMS 开发的基石。

