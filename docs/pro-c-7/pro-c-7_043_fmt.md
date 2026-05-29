# 检索记录

`GetOne()` 方法封装了 `DbSet<T>` 的 `Find()` 方法。类似地，`GetAll()` 方法封装了 `ToList()` 方法。代码如下所示：

```
public T GetOne(int? id) => _table.Find(id);
public virtual List<T> GetAll() => _table.ToList();
```