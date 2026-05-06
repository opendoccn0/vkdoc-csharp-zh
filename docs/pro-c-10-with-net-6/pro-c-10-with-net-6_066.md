# `DbSet<T>` 类

对于对象模型中的每个实体类型（`T`），你需要向派生的 `DbContext` 类添加一个类型为 `DbSet<T>` 的属性。`DbSet<T>` 类是一个专门的集合属性，用于与数据库提供程序交互，以读取、添加、更新或删除数据库中的记录。每个 `DbSet<T>` 为数据库交互提供多项核心服务，包括将对 `DbSet<T>` 属性执行的 LINQ 查询由数据库提供程序转换为数据库查询。表 21-2 描述了 `DbSet<T>` 类的一些核心成员。

**表 21-2.** `DbSet<T>` 的常见成员和扩展方法

| `DbSet<T>` 的成员 | 含义 |
|----------------------|-----------------|
| `Add()`/`AddRange()` | 开始以 `Added` 状态跟踪实体。调用 `SaveChanges()` 时将添加这些项。也提供异步版本。 |
| `AsAsyncEnumerable()` | 将集合作为 `IAsyncEnumerable<T>` 返回。 |
| `AsQueryable()` | 将集合作为 `IQueryable<T>` 返回。 |
| `Find()` | 按主键在 `ChangeTracker` 中搜索实体。如果在更改跟踪器中未找到，则查询数据存储以获取该对象。也提供异步版本。 |
| `Update()`/`UpdateRange()` | 开始以 `Modified` 状态跟踪实体。调用 `SaveChanges` 时将更新这些项。也提供异步版本。 |
| `Remove()`/`RemoveRange()` | 开始以 `Deleted` 状态跟踪实体。调用 `SaveChanges()` 时将移除这些项。也提供异步版本。 |
| `Attach()`/`AttachRange()` | 开始跟踪实体。具有定义为标识且值为零的数字主键的实体被跟踪为 `Added`。所有其他实体被跟踪为 `Unchanged`。也提供异步版本。 |
| `FromSqlRaw()` / `FromSqlInterpolated()` | 基于表示 SQL 查询的原始字符串或内插字符串创建 LINQ 查询。可与额外的 LINQ 语句结合用于服务器端执行。 |
| `AsQueryable()` | 从 `DbSet<T>` 返回一个 `IQueryable<T>` 实例。 |

`DbSet<T>` 类型实现了 `IQueryable<T>`，这使得可以使用 LINQ 查询从数据库中检索记录。除了 EF Core 添加的扩展方法外，`DbSet<T>` 还支持你在第 13 章中学到的相同扩展方法，例如 `ForEach()`、`Select()` 和 `All()`。

你将在"实体"部分向 `ApplicationDbContext` 添加 `DbSet<T>` 属性。

> **注意：** 表 21-2 中列出的许多方法与表 21-1 中的方法同名。主要区别在于 `DbSet<T>` 方法已经知道要操作的类型并拥有实体列表。而 `DbContext` 方法必须使用反射来确定要操作的内容。更常见的是使用 `DbSet<T>` 属性上的方法，而不是派生的 `DbContext` 上更通用的方法。

