# 添加`GetTableName()`函数

要添加的最后一个方法是一个返回`DbSet<T>`的 SQL Server 表名的方法。这是必需的，因为类名和表名不必匹配，并且在数据初始化代码中（本章后面会提到）你将需要 SQL Server 表名。

将以下方法添加到`AutoLotContext.cs`类中：

```csharp
public string GetTableName(Type type)
{
return Model.FindEntityType(type).SqlServer().TableName;
}
```

至此，`AutoLotContext`类就完成了。