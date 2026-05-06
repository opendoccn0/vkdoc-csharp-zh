# 当执行策略处于活动状态时

当执行策略处于活动状态时（下一章"连接弹性"部分将介绍），在创建显式事务之前，必须获取当前使用中的执行策略的引用。

然后调用策略上的 `Execute()` 方法来创建显式事务。

```csharp
static void TransactionWithExecutionStrategies()
{
    //此工厂不应如此使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var strategy = context.Database.CreateExecutionStrategy();

    strategy.Execute(() =>
    {
        using var trans = context.Database.BeginTransaction();

        try
        {
            //actionToExecute();
            trans.Commit();
            Console.WriteLine("插入成功");
        }
        catch (Exception ex)
        {
            trans.Rollback();
            Console.WriteLine($"插入失败: {ex.Message}");
        }
    });
}
```

