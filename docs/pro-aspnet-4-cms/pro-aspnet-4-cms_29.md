# 第 3 章 ■ 并行化

***图 3–25.** 我们设置的断点允许我们检查 `tagList` 变量的内容。*

### 插入标签

标签处理和存储的最后一步是将新标签插入数据库的方法。我们可以通过一个简短的存储过程非常简单地实现这一点（见清单 3–34）。

***清单 3–34.** 用于插入新标签的存储过程*

```
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE InsertNewTagEntity
@tagText
NVARCHAR(MAX)
AS
BEGIN
SET NOCOUNT ON;
INSERT INTO Tags VALUES (@tagText)
END
GO
```

