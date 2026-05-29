# 删除记录

你将添加类似的代码用于 `Delete()` 方法。如果调用代码传入一个对象，`BaseRepo` 中的泛型方法会将其状态设置为 `EntityState.Deleted`，然后调用 `SaveChanges()`。如果调用代码传入一个键值和一个时间戳，则会创建一个新对象，将 `EntityState` 更改为 `Deleted`，然后调用 `SaveChanges()`。代码如下所示：

```csharp
public int Delete(int id, byte[] timeStamp)
{
    _db.Entry(new T() {Id = id, Timestamp = timeStamp}).State = EntityState.Deleted;
    return SaveChanges();
}
public int Delete(T entity)
{
    _db.Entry(entity).State = EntityState.Deleted;
    return SaveChanges();
}
```