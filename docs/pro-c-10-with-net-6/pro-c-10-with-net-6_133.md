# 隐式模型绑定

当要绑定的模型是操作方法（MVC/API 应用程序）或处理程序方法（Razor Pages 应用程序）的参数时，就会发生隐式模型绑定。它使用反射（对于复杂类型还会使用递归）将模型的可写属性名称与提交给操作方法的名称-值对中的名称进行匹配。如果名称匹配，绑定器会使用名称-值对中的值来尝试设置属性值。如果名称-值对中有多个名称匹配，则使用第一个匹配名称的值。如果在名称-值对中未找到某个属性，则该属性会被设置为其默认值。

名称-值对的搜索顺序如下：

- HTTP Post 方法中的表单值（包括 JavaScript AJAX 提交）
- 请求正文（适用于 API 控制器）
- 通过 ASP.NET Core 路由提供的路由值（适用于简单类型）
- 查询字符串值（适用于简单类型）
- 上传的文件（适用于 `IFormFile` 类型）

例如，以下方法将尝试隐式设置 `Car` 类型的所有属性。如果绑定过程顺利完成且没有错误，`ModelState.IsValid` 属性将返回 `true`。

```
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Create(Car entity)
{
    if (ModelState.IsValid)
    {
        //保存数据；
    }
}
```

以下是一个 Razor 页面 `PageModel` 类中的 `OnPostAsync()` 方法示例，它接受一个可选整数（来自路由或查询字符串）和一个隐式绑定的 `Car` 实体：

```
public async Task<ActionResult> OnPostAsync(int? id, Car entity)
{
    if (ModelState.IsValid)
    {
        //保存数据；
    }
}
```

