# 出于安全考虑，数据已被省略，以防止敏感数据存储在日志中。如果你在查询时遇到问题，需要查看发送到数据库的值，可以在配置数据库上下文时使用 `EnableSensitiveDataLogging` 方法，如清单 17-28 所示。

```
...
builder.Services.AddDbContext(opts => {
opts.UseSqlServer(builder.Configuration["ConnectionStrings:CalcConnection"]);
opts.EnableSensitiveDataLogging(true);
});
...
清单 17-28
在 Platform 文件夹的 Program.cs 文件中启用敏感数据日志记录
```

重新启动 ASP.NET Core MVC，并再次请求 `http://localhost:5000/sum/100` URL。当请求被处理时，Entity Framework Core 会将参数值包含在其创建的日志消息中，以显示 SQL 查询，如下所示：

```
...
Executed DbCommand (40ms) [Parameters=[@__count_0='100'], CommandType='Text',
CommandTimeout='30']
SELECT TOP(1) [c].[Id], [c].[Count], [c].[Result]
FROM [Calculations] AS [c]
WHERE [c].[Count] = @__count_0
...
```

此功能应谨慎使用，因为日志通常可以被那些通常无权访问应用程序处理的敏感数据（如信用卡号和账户详细信息）的人员访问。

## 总结

在本章中，我演示了 ASP.NET Core 平台中用于处理数据的有用功能。我向你展示了如何缓存单个数据值，无论是在本地还是在共享数据库中。我还展示了如何缓存响应，以及如何使用 Entity Framework Core 在数据库中读写数据。在本书的第三部分，我将解释如何基于 ASP.NET Core 平台构建 Web 应用程序。

