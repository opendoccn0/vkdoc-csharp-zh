# 特定实体的仓库

这种设计允许创建特定实体的仓库，以提供额外的功能，例如排序搜索或预先加载。你目前不需要任何此类仓库，但你会创建它们以备将来使用。它们都遵循相同的模式：继承自 `BaseRepo<T>` 并添加自定义的数据访问方法。以下是一个带有自定义 `GetAll()` 方法的 `InventoryRepo` 示例：

```
public class InventoryRepo : BaseRepo<Inventory>
{
    public override List<Inventory> GetAll() => `Context.Inventory.OrderBy(x=>x.PetName).ToList()`;
}
```