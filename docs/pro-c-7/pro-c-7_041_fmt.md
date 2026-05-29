# 添加 `BaseRepo`

接下来，在 `Repos` 目录中添加另一个名为 `BaseRepo` 的类。这个类将实现 `IRepo` 接口，并为特定类型的仓库（接下来会介绍）提供核心功能。将 `using` 语句更新为以下内容：

```
using System;
using System.Collections.Generic;
using System.Data.Entity;
using System.Data.Entity.Infrastructure;
using System.Linq;
using AutoLotDAL.EF;
using AutoLotDAL.Models.Base;
```

## 实现 `IRepo` 和 `IDisposable`

将类设为公共类，并实现 `IRepo` 和 `IDisposable`。在构造函数中，创建一个新的 `AutoLotEntities` 实例，并将其赋值给一个类级别的变量。`Set<T>` 方法指向上下文中与 `T` 类型相同的属性，例如 `Cars` 属性，并且可以通过 `Set<Inventory>` 访问。同时添加一个受保护的属性，以便派生类可以访问上下文。代码如下所示：

```
public class BaseRepo<T> : IDisposable, IRepo<T> where T : EntityBase, new()
{
    private readonly DbSet<T> _table;
    private readonly AutoLotEntities _db;
    public BaseRepo()
    {
        _db = new AutoLotEntities();
        _table = _db.Set<T>();
    }
    protected AutoLotEntities Context => _db;
    public void Dispose()
    {
        _db?.Dispose();
    }
}
```