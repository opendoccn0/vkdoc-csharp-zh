# 使用并发检查删除记录

要使用并发检查删除记录，你需要`Id`和`Timestamp`。HTTP DELETE 请求没有请求体，因此这些信息必须添加到路由中。将路由（在`HttpDelete`属性内）和方法签名更新为以下内容：

```
[HttpDelete("{id}/{timestamp}")]
public async Task DeleteInventory([FromRoute] int id,[FromRoute] string timestamp)
```

`Timestamp`属性（如你所知）是一个`byte`数组，它无法作为路由的一部分在 URL 中正常工作。对此操作方法的所有调用都必须将`Timestamp`编码为字符串，你将使用 Newtonsoft 的 JSON.NET 来完成此操作。在本章后面你将编码这些值；这里你需要做的只是将字符串转换回`byte`数组。需要注意的是，你必须为字符串添加引号才能使过程正常工作。执行此操作的代码如下所示：

```
if (!timestamp.StartsWith("\""))
{
    timestamp = $"\"{timestamp}\"";
}
var ts = JsonConvert.DeserializeObject(timestamp);
```

最后，该方法在`InventoryRepo`上调用`Delete()`，传入`Id`和`Timestamp`值，然后返回`Ok()`。完整的操作方法如下所示：

```
// DELETE: api/Inventory/5
[HttpDelete("{id}/{timestamp}")]
public async Task DeleteInventory([FromRoute] int id,[FromRoute] string timestamp)
{
    if (!timestamp.StartsWith("\""))
    {
        timestamp = $"\"{timestamp}\"";
    }
    var ts = JsonConvert.DeserializeObject(timestamp);
    _repo.Delete(id, ts);
    return Ok();
}
```

再次强调，错误处理由`AutoLotExceptionFilter`负责。