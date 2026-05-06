# 创建视图

最后一个组件是视图，它将显示用户的当前值，并允许将新值提交给控制器。清单 28-32 显示了`Edit.cshtml`文件的内容，我将其创建在`Views/Admin`文件夹中。

```
@model AppUser
<h1>Edit User</h1>
<form asp-action="Edit" method="post">
    <div class="form-group">
        <label>ID</label>
        <input class="form-control" value="@Model.Id" readonly />
    </div>
    <div class="form-group">
        <label>Email</label>
        <input asp-for="Email" class="form-control" />
    </div>
    <div class="form-group">
        <label>Password</label>
        <input name="password" class="form-control" />
    </div>
    <button type="submit" class="btn btn-primary">Save</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

清单 28-32. `Views/Admin`文件夹中`Edit.cshtml`文件的内容

此视图将无法更改的用户 ID 显示为静态文本，并提供一个用于编辑电子邮件地址和密码的表单，如图 28-13 所示。请注意，我没有为密码元素使用标签助手，因为用户类不包含密码信息，数据库中只存储哈希值。

![A338050_6_En_28_Fig13_HTML.jpg](img/A338050_6_En_28_Fig13_HTML.jpg)

图 28-13. 编辑用户账户

最后的更改是从`Startup`类中注释掉用户验证设置，以便使用用户名的默认字符，如清单 28-33 所示。由于数据库中的某些账户是在我更改验证设置之前创建的，你将无法编辑它们，因为用户名无法通过验证。并且由于在验证电子邮件地址时，验证会应用于整个用户对象，结果就是用户账户无法更改。



```csharp
...
services.AddIdentity(opts => {
opts.Password.RequiredLength = 6;
opts.Password.RequireNonLetterOrDigit = false;
opts.Password.RequireLowercase = false;
opts.Password.RequireUppercase = false;
opts.Password.RequireDigit = false;
opts.User.RequireUniqueEmail = true;
//opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";
}).AddEntityFrameworkStores();
...
```
*清单 28-33：在 Startup.cs 文件中禁用自定义验证设置*

要测试编辑功能，请运行应用程序，请求 `/Admin` URL，然后点击任意一个“编辑”按钮。更改电子邮件地址或输入新密码（或两者都改），然后点击“保存”按钮以更新数据库并返回 `/Admin` URL。

## 本章小结

在本章中，我展示了如何创建使用 ASP.NET Core Identity 所需的配置和类，并演示了如何应用它们来创建用户管理工具。在下一章中，我将展示如何使用 ASP.NET Core Identity 执行身份验证和授权。

