# 更新记录

对于 `Save()` 方法，首先将实体的 `EntityState` 设置为 `EntityState.Modified`，然后调用 `SaveChanges()`。设置状态可确保上下文将更改传播到服务器。代码如下所示：

```
public int Save(T entity)
{
    _db.Entry(entity).State = EntityState.Modified;
    return SaveChanges();
}
```