# 使用 SQL 检索记录

接口中最后要实现的方法是 SQL 字符串方法。它们将字符串和参数传递给 `DbSet<T>`，如下所示：

```
public List<T> ExecuteQuery(string sql) => _table.SqlQuery(sql).ToList();
public List<T> ExecuteQuery(string sql, object[] sqlParametersObjects)
    => _table.SqlQuery(sql, sqlParametersObjects).ToList();
```

> `注意：` 对数据存储运行原始 `SQL` 字符串时必须极其小心，尤其是当字符串接受用户输入时。这样做会使你的应用程序容易受到 `SQL` 注入攻击。本书不涉及安全性，但我确实想指出运行原始 `SQL` 语句的危险性。