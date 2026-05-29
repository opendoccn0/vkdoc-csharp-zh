# 添加记录

`Add()` 方法是上下文中相关 `Add()` 方法的包装器。其优势在于封装了 `SaveChanges()` 方法和相关的错误处理。

```csharp
public int Add(T entity)
{
    _table.Add(entity);
    return SaveChanges();
}
public int AddRange(IList<T> entities)
{
    _table.AddRange(entities);
    return SaveChanges();
}
```

> **注意：** 示例代码在每次执行时都会将更改持久化到数据库。你当然可以修改此代码以批量处理更改。