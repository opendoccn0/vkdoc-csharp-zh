# 实现 `SaveChanges()` 辅助方法

接下来，添加一个方法来封装上下文的 `SaveChanges()` 方法。通常，调用这些方法会涉及大量的代码和错误处理代码，最好只编写一次并将其放在基类中。`DbContext` 上 `SaveChanges()` 方法的异常处理程序是存根。在生产应用程序中，你需要相应地处理任何异常。

```
internal int SaveChanges()
{
    try
    {
        return _db.SaveChanges();
    }
    catch (DbUpdateConcurrencyException ex)
    {
        //当发生并发错误时抛出
        //目前，仅重新抛出异常
        throw;
    }
    catch (DbUpdateException ex)
    {
        //当数据库更新失败时抛出
        //检查内部异常以获取更多
        //详细信息和受影响的对象
        //目前，仅重新抛出异常
        throw;
    }
    catch (CommitFailedException ex)
    {
        //在此处处理事务失败
        //目前，仅重新抛出异常
        throw;
    }
    catch (Exception ex)
    {
        //发生了其他异常，应进行处理
        throw;
    }
}
```

> **注意：** 从性能角度来看，创建 `DbContext` 的新实例可能是一个开销很大的过程。这是一个示例代码，它在每次创建仓库实例时都会创建一个新的 `AutoLotEntities` 实例。如果这没有达到你期望（或需要）的性能，那么可以考虑只使用一个上下文类，并在仓库之间共享它。没有绝对唯一的编码方式，因为每种情况都不同，必须根据你的特定应用程序进行定制。