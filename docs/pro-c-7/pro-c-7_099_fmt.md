# 使用`Include()`和`ThenInclude()`处理相关数据

要添加的最后一个方法演示了`FromSql()`、`Include()`和`ThenInclude()`方法。

```csharp
public List GetRelatedData()
=> Context.Cars.FromSql("SELECT * FROM Inventory")
.Include(x => x.Orders).ThenInclude(x => x.Customer).ToList();
```

如前所述，`ThenInclude()`从关系树中的当前位置引入相关数据。