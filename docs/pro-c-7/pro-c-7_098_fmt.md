# 执行 SQL LIKE 查询

EF Core 2.0 新增了`EF.Functions`属性，数据库提供程序可以使用它来实现特定操作。SQL Server 提供程序发布的第一个实现是 SQL `LIKE`运算符的.NET 实现。

要查看其实际效果，请添加以下代码（注意，您必须自己添加`%`运算符）：

```csharp
public List Search(string searchString)
=> Context.Cars.Where(c => Functions.Like(c.PetName, $"%{searchString}%")).ToList();
```

这使用`Like`函数创建以下 SQL 查询（假设`searchString == "foo"`）：

```sql
SELECT * FROM Inventory WHERE PetName like '%foo%'
```