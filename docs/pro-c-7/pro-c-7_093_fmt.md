# 添加`DbSet<T>`

接下来，添加你想要由 EF 管理的表，就像在 EF 6 中一样。再次强调，区别在于不要为属性添加`virtual`修饰符。将以下代码添加到`AutoLotContext.cs`类中：

```csharp
public DbSet CreditRisks { get; set; }
public DbSet Customers { get; set; }
public DbSet Cars { get; set; }
public DbSet Orders { get; set; }
```

> **注意**：由于 ASP.NET Core 脚手架中的一个 bug，如果你的上下文和模型位于不同的程序集中，`DbSet<T>`属性中的类型必须使用命名空间限定，如上述代码所示。任何`using`语句都会被忽略。我预计这个问题很快会被修复，也许在你阅读本文时已经修复了。