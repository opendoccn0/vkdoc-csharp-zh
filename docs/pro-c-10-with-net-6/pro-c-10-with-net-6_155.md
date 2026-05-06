# CORS 策略

**注意：** 有关 CORS 支持的更多信息，请参阅文档文章 [`docs.microsoft.com/en-us/aspnet/core/security/cors`](https://docs.microsoft.com/en-us/aspnet/core/security/cors)。

## 创建 CORS 策略

ASP.NET Core 对配置 CORS 提供了丰富的支持，包括允许/禁止标头、方法、来源、凭据等方法。在本示例中，我们将尽可能开放所有设置。请注意，这绝对不是你在实际应用程序中想要做的。配置从创建 CORS 策略并将其添加到服务集合开始。策略创建时需指定名称，后跟规则。

以下示例创建了一个名为 `AllowAll` 的策略，并执行了相应操作。将以下代码添加到 `Program.cs` 文件的顶层语句中，位于调用 `var app = builder.Build()` 之前：

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll", builder =>
    {
        builder
            .AllowAnyHeader()
            .AllowAnyMethod()
            .AllowAnyOrigin();
    });
});
```

## 将 CORS 策略添加到 HTTP 管道处理中

最后一步是将 CORS 策略添加到 HTTP 管道处理中。将以下行添加到 `Program.cs` 文件的顶层语句中，确保它位于 `app.UseHttpsRedirection()` 方法调用之后：

```csharp
app.UseHttpsRedirection();

//添加 CORS 策略
app.UseCors("AllowAll");
```

