# `ChangeTracker`

`ChangeTracker` 实例跟踪加载到 `DbContext` 实例内 `DbSet<T>` 中的对象的状态。表 21-3 列出了对象状态的可能值。

**表 21-3.** 实体状态枚举值

| 值 | 含义 |
|-------|-----------------|
| `Added` | 实体正在被跟踪，但数据库中尚不存在。 |
| `Deleted` | 实体正在被跟踪，并标记为从数据库中删除。 |
| `Detached` | 实体未被更改跟踪器跟踪。 |
| `Modified` | 条目正在被跟踪且已被更改。 |
| `Unchanged` | 实体正在被跟踪，存在于数据库中，且未被修改。 |

如果需要检查对象的状态，请使用以下代码：

```csharp
EntityState state = context.Entry(entity).State;
```

你也可以使用相同的机制以编程方式更改对象的状态。例如，要将状态更改为 `Deleted`，请使用以下代码：

```csharp
context.Entry(entity).State = EntityState.Deleted;
```

## ChangeTracker 事件

`ChangeTracker` 可以引发两个事件。第一个是 `StateChanged`，第二个是 `Tracked`。`StateChanged` 事件在实体状态更改时触发。它不会在实体首次被跟踪时触发。`Tracked` 事件在实体开始被跟踪时触发，无论是通过编程方式添加到 `DbSet<T>` 实例，还是从查询中返回。

将 `ApplicationDbContext` 类的构造函数更新为以下内容，以指定 `StateChanged` 和 `Tracked` 事件的事件处理程序：

```csharp
public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
    : base(options)
{
    ...
    ChangeTracker.StateChanged += ChangeTracker_StateChanged;
    ChangeTracker.Tracked += ChangeTracker_Tracked;
}
```

### `StateChanged` 事件

如前所述，`StateChanged` 事件在实体状态更改时触发，但不在实体首次被跟踪时触发。`OldState` 和 `NewState` 通过 `EntityStateChangedEventArgs` 公开。以下示例在实体被更新时向控制台写入信息：

```csharp
private void ChangeTracker_StateChanged(object sender, EntityStateChangedEventArgs e)
{
    if (e.OldState == EntityState.Modified && e.NewState == EntityState.Unchanged)
    {
        Console.WriteLine($"类型为 {e.Entry.Entity.GetType().Name} 的实体已被更新。");
    }
}
```

### `Tracked` 事件

`Tracked` 事件在 `ChangeTracker` 开始跟踪实体时触发。`EntityTrackedEventArgs` 的 `FromQuery` 属性指示实体是通过数据库查询加载的还是通过编程方式加载的。以下示例在实体从数据库加载时向控制台写入信息：

```csharp
private void ChangeTracker_Tracked(object sender, EntityTrackedEventArgs e)
{
    if (e.FromQuery)
    {
        Console.WriteLine($"类型为 {e.Entry.Entity.GetType().Name} 的实体已从数据库加载。");
    }
}
```

