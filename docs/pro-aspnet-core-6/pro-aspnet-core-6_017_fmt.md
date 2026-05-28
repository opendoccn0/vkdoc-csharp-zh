# 默认缓存行为与过期策略

默认情况下，条目会无限期地保留在缓存中，但`SetString`和`SetStringAsync`方法接受一个可选的`DistributedCacheEntryOptions`参数，用于设置过期策略，该策略告知缓存何时应移除条目。表 17-4 展示了`DistributedCacheEntryOptions`类定义的属性。

**表 17-4：`DistributedCacheEntryOptions`属性**

| 名称 | 描述 |
| --- | --- |
| `AbsoluteExpiration` | 此属性用于指定绝对过期日期。 |
| `AbsoluteExpirationRelativeToNow` | 此属性用于指定相对过期日期。 |
| `SlidingExpiration` | 此属性用于指定一段不活动时间，在此之后，如果条目未被读取，则将被从缓存中移除。 |

在清单 17-5 中，端点使用`GetStringAsync`来检查是否有来自先前请求的缓存结果可用。如果没有缓存值，端点会执行计算，并使用`SetStringAsync`方法缓存结果，同时设置`AbsoluteExpirationRelativeToNow`属性，告知缓存在两分钟后移除该条目。

```
...
await cache.SetStringAsync(cacheKey, totalStr,
new DistributedCacheEntryOptions {
    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(2)
});
...
```

下一步是设置缓存服务，如清单 17-6 所示。

```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDistributedMemoryCache(opts => {
    opts.SizeLimit = 200;
});
var app = builder.Build();
app.MapEndpoint("/sum/{count:int=1000000000}");
app.MapGet("/", async context => {
    await context.Response.WriteAsync("Hello World!");
});
app.Run();
```

**清单 17-6：在 `Platform` 文件夹的 `Program.cs` 文件中添加服务**

`AddDistributedMemoryCache`与我在第 16 章中用于为会话数据提供数据存储的方法相同。这是用于为`IDistributedCache`服务选择实现的三种方法之一，如表 17-5 所述。

**表 17-5：缓存服务实现方法**

| 名称 | 描述 |
| --- | --- |
| `AddDistributedMemoryCache` | 此方法设置一个内存缓存。 |
| `AddDistributedSqlServerCache` | 此方法设置一个将数据存储在 SQL Server 中的缓存，并在安装了`Microsoft.Extensions.Caching.SqlServer`包时可用。详情请参阅“缓存响应”部分。 |
| `AddStackExchangeRedisCache` | 此方法设置一个 Redis 缓存，并在安装了`Microsoft.Extensions.Caching.Redis`包时可用。 |

清单 17-6 使用`AddDistributedMemoryCache`方法创建一个内存缓存，作为`IDistributedCache`服务的实现。此缓存使用`MemoryCacheOptions`类进行配置，其最有用的属性在表 17-6 中描述。

**表 17-6：有用的 `MemoryCacheOptions` 属性**

| 名称 | 描述 |
| --- | --- |
| `ExpirationScanFrequency` | 此属性用于设置一个`TimeSpan`，决定缓存扫描过期条目的频率。 |
| `SizeLimit` | 此属性指定缓存中的最大条目数。当达到此大小时，缓存将移除条目。 |
| `CompactionPercentage` | 此属性指定当达到`SizeLimit`时，缓存大小减少的百分比。 |

清单 17-6 中的语句使用`SizeLimit`属性将缓存限制为 200 个条目。使用内存缓存时，必须注意在分配足够内存以使缓存有效与不耗尽服务器资源之间找到正确的平衡。

要查看缓存的效果，请重启 ASP.NET Core 并请求`http://localhost:5000/sum`URL。重新加载浏览器，您将看到只有一个时间戳会改变，如图 17-3 所示。这是因为缓存提供了计算结果，使得端点无需重复计算即可产生结果。

![图 17-3](img/338050_9_En_17_Fig3_HTML.jpg)

**图 17-3：缓存数据值**

如果您等待两分钟然后重新加载浏览器，两个时间戳都会改变，因为缓存结果已被移除，端点将不得不执行计算来产生结果。