# 深入理解 ASP.NET Core 中的 RESTful 服务

在下一章中我们将深入探讨 ASP.NET Core 中的 RESTful 服务，目前只需理解基本身份验证会获取用户名和密码，将它们拼接在一起（用冒号分隔），然后进行 Base64 编码。其余代码设置了 `HttpClient` 的 `BaseAddress`，并指定客户端期望返回 JSON 格式。

```csharp
public ApiServiceWrapperBase(
    HttpClient client, 
    IOptionsMonitor<ApiServiceSettings> apiSettingsMonitor, 
    string endPoint)
{
    Client = client;
    _endPoint = endPoint;
    ApiSettings = apiSettingsMonitor.CurrentValue;
    ApiVersion = ApiSettings.ApiVersion;
    
    Client.BaseAddress = new Uri(ApiSettings.Uri);
    client.DefaultRequestHeaders.Accept.Add(
        new MediaTypeWithQualityHeaderValue("application/json"));
    
    var authToken = Convert.ToBase64String(
        Encoding.UTF8.GetBytes($"{apiSettingsMonitor.CurrentValue.UserName}:{apiSettingsMonitor.CurrentValue.Password}"));
    
    client.DefaultRequestHeaders.Authorization = 
        new AuthenticationHeaderValue("basic", authToken);
}
```

## 内部支持方法

该类包含四个由公共方法使用的支持方法。

### POST 和 PUT 辅助方法

这些方法封装了相关的 `HttpClient` 方法。

```csharp
internal async Task<HttpResponseMessage> PostAsJsonAsync(string uri, string json)
{
    return await Client.PostAsync(uri, 
        new StringContent(json, Encoding.UTF8, "application/json"));
}

internal async Task<HttpResponseMessage> PutAsJsonAsync(string uri, string json)
{
    return await Client.PutAsync(uri, 
        new StringContent(json, Encoding.UTF8, "application/json"));
}
```

### HTTP DELETE 辅助方法调用

最后一个辅助方法用于执行 HTTP DELETE 操作。HTTP 1.1 规范（及后续版本）允许在 DELETE 语句中传递请求体，但 `HttpClient` 目前还没有相应的扩展方法。必须从头构建 `HttpRequestMessage`。

第一步是使用对象初始化器创建请求消息，设置 `Content`、`Method` 和 `RequestUri`。完成后，发送消息并将响应返回给调用代码。方法如下所示：

```csharp
internal async Task<HttpResponseMessage> DeleteAsJsonAsync(string uri, string json)
{
    HttpRequestMessage request = new HttpRequestMessage
    {
        Content = new StringContent(json, Encoding.UTF8, "application/json"),
        Method = HttpMethod.Delete,
        RequestUri = new Uri(uri)
    };
    
    return await Client.SendAsync(request);
}
```

### HTTP GET 调用

有两个 GET 调用：一个用于获取所有记录，另一个用于获取单条记录。它们都遵循相同的模式。调用 `GetAsync()` 方法返回 `HttpResponseMessage`。使用 `EnsureSuccessStatusCode()` 方法检查调用是否成功，如果调用未返回成功状态码，则会抛出异常。然后将响应体序列化回属性类型（作为单个实体或实体列表）并返回给调用代码。端点从设置中构建，`ApiVersion` 作为查询字符串值附加。每个方法如下所示：

```csharp
public async Task<IList<TEntity>> GetAllEntitiesAsync()
{
    var response = await Client.GetAsync(
        $"{ApiSettings.Uri}{_endPoint}?v={ApiVersion}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadFromJsonAsync<IList<TEntity>>();
    return result;
}

public async Task<TEntity> GetEntityAsync(int id)
{
    var response = await Client.GetAsync(
        $"{ApiSettings.Uri}{_endPoint}/{id}?v={ApiVersion}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadFromJsonAsync<TEntity>();
    return result;
}
```

请注意将响应体序列化为单个项目（或项目列表）的改进。在早期版本的 ASP.NET Core 中，必须使用以下代码代替更简洁的 `ReadFromJsonAsync()` 方法：

```csharp
var result = await JsonSerializer.DeserializeAsync<IList<TEntity>>(
    await response.Content.ReadAsStreamAsync());
```

### HTTP POST 调用



