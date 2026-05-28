# 第 3 章 ■ 并行化

修改数据层中的 `MetaContent` 类以使用此存储过程是微不足道的（见清单 3–35）。

## 清单 3–35. 修改后的数据层用于插入新标签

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
        /// </summary>
        /// <param name="tagList">标签的泛型列表</param>
        /// <returns>已填充任何现有 tagID 的标签列表</returns>
        public static List<Tag> FillExistingTagIDs(List<Tag> tagList)
        {
            var existingTags = new List<Tag>();
            using (var conn = Factory.GetConnection())
            {
                var comm =
                    new SqlCommand("SELECT tagID, tagText FROM Tags WHERE tagText IN (", conn);
                foreach (var t in tagList)
                {
                    // 在追加之前从传入的标签列表中移除潜在的不安全字符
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
        /// 向数据库中插入一个新的标签实体
        /// </summary>
        /// <param name="tagText">标签的名称</param>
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
    }
}
```