# `Editor` 页面

`Editor` 页面使用 `UserManager<T>.FindByIdAsync` 方法来定位用户，通过路由系统接收的 `id` 值查询数据库，该值也作为 `OnGetAsync` 方法的参数传入。查询返回的 `IdentityUser` 对象中的值用于填充页面视图部分显示的属性，确保在因验证错误而重新显示页面时这些值不会丢失。

当用户提交表单时，`FindByIdAsync` 方法用于查询数据库中的 `IdentityUser` 对象，该对象会使用表单中提供的 `UserName` 和 `Email` 值进行更新。密码需要采用不同的方法，在分配新密码之前必须从 `user` 对象中移除，如下所示：

```
...
await UserManager.RemovePasswordAsync(user);
result = await UserManager.AddPasswordAsync(user, Password);
...
```

`Editor` 页面仅在表单包含 `Password` 值且 `UserName` 和 `Email` 字段的更新成功时才会更改密码。来自 ASP.NET Core Identity 的错误会以验证消息的形式呈现，成功更新后浏览器会重定向到 `List` 页面。请求 `http://localhost:5000/Users/List`，点击 Joe 的编辑按钮，将 `UserName` 字段更改为全小写的 `bob`。点击提交按钮，您将看到用户列表中的更改已生效，如图 38-9 所示。

![](img/338050_9_En_38_Fig9_HTML.png)

**图 38-9** 编辑用户

> **注意**  
> 如果您点击 Alice 账户的编辑按钮，然后不做任何更改直接点击提交，将会看到一个错误。这是因为该账户是在验证策略更改之前创建的。ASP.NET Core Identity 会对更新应用验证检查，导致出现一种奇怪的情况：数据库中的数据可以被读取和使用，但必须更改后才能更新用户。

## 删除用户

我的基本用户管理应用程序所需的最后一个功能是删除用户，如清单 38-16 所示。

```
...
@functions {
public class ListModel : AdminPageModel {
public UserManager<UserManager> UserManager;
public ListModel(UserManager<UserManager> userManager) {
UserManager = userManager;
}
public IEnumerable<IdentityUser> Users { get; set; }
= Enumerable.Empty<IdentityUser>();
public void OnGet() {
Users = UserManager.Users;
}
public async Task<IActionResult> OnPostAsync(string id) {
IdentityUser user = await UserManager.FindByIdAsync(id);
if (user != null) {
await UserManager.DeleteAsync(user);
}
return RedirectToPage();
}
}
}
...
```

**清单 38-16** 在 Advanced 项目的 `Pages/Users` 文件夹中的 `List.cshtml` 文件中删除用户

`List` 页面已经为数据表中的每个用户显示了一个删除按钮，该按钮会提交一个包含要删除的 `IdentityUser` 对象的 `Id` 值的 POST 请求。`OnPostAsync` 方法接收 `Id` 值，并使用 `FindByIdAsync` 方法查询 Identity，将返回的对象传递给 `DeleteAsync` 方法，该方法会将其从数据库中删除。要检查删除功能，请求 `http://localhost:5000/Users/List`，然后点击 `Alice` 账户的删除按钮。该用户对象将被移除，如图 38-10 所示。

![](img/338050_9_En_38_Fig10_HTML.png)

**图 38-10** 删除用户

## 创建角色管理工具

某些应用程序仅强制执行两个级别的授权：经过身份验证的用户可以访问应用程序的所有功能，而未经过身份验证的用户则拥有较少或没有访问权限。第一部分中的 SportsStore 应用程序就采用了这种方法：只有一个用户，一旦通过身份验证，他们就可以访问应用程序的所有功能，包括管理工具，而未经过身份验证的用户则仅限于公共商店功能。

ASP.NET Core Identity 支持*角色*，适用于需要更精细授权的应用程序。用户被分配到一个或多个角色，他们的角色成员身份决定了哪些功能可以访问。在接下来的部分中，我将向您展示如何构建创建和管理角色的工具。

角色通过 `RoleManager<T>` 类进行管理，其中 `T` 是数据库中角色的表示形式。在本章开始时配置 ASP.NET Core Identity 时，我选择了 `IdentityRole`，这是 Identity 提供的用于描述角色的内置类，这意味着我将在这些示例中使用 `RoleManager<IdentityRole>` 类。`RoleManager<T>` 类定义了表 38-11 中所示的方法和属性，这些方法和属性允许创建和管理角色。

**表 38-11** `RoleManager<T>` 类定义的成员

| 名称 | 描述 |
| --- | --- |
| `CreateAsync(role)` | 创建一个新角色 |
| `DeleteAsync(role)` | 删除指定的角色 |
| `FindByIdAsync(id)` | 按 ID 查找角色 |
| `FindByNameAsync(name)` | 按名称查找角色 |
| `RoleExistsAsync(name)` | 如果存在具有指定名称的角色，则返回 `true` |
| `UpdateAsync(role)` | 存储对指定角色的更改 |
| `Roles` | 返回已定义角色的枚举 |

表 38-12 描述了 `IdentityRole` 类定义的关键属性。

**表 38-12** 有用的 `IdentityRole` 属性

| 名称 | 描述 |
| --- | --- |
| `Id` | 此属性包含角色的唯一 ID。 |
| `Name` | 此属性返回角色名称。 |

虽然角色通过 `RoleManager<T>` 类进行管理，但角色成员身份是通过 `UserManager<T>` 提供的方法来管理的，如表 38-13 所述。

**表 38-13** 用于管理角色成员身份的 `UserManager<T>` 方法

| 名称 | 描述 |
| --- | --- |
| `AddToRoleAsync(user, role)` | 此方法将用户添加到角色。 |
| `RemoveFromRoleAsync(user, role)` | 此方法将用户从角色中移除。 |
| `GetRolesAsync(user)` | 此方法返回用户所属的角色。 |
| `GetUsersInRoleAsync(role)` | 此方法返回属于指定角色的用户。 |
| `IsInRoleAsync(user, role)` | 如果用户是指定角色的成员，则此方法返回 `true`。 |

### 准备角色管理工具

为了准备角色管理工具，在 Advanced 项目中创建 `Pages/Roles` 文件夹，并向其中添加一个名为 `_Layout.cshtml` 的 Razor 布局，其内容如清单 38-17 所示。

```
<!DOCTYPE html>
<html>
<head>
    <title>Identity</title>
</head>
<body>
    <h1>角色管理</h1>
    @RenderBody()
</body>
</html>
```

**清单 38-17** Advanced 项目中 `Pages/Roles` 文件夹内 `_Layout.cshtml` 文件的内容

此布局将确保用户管理工具和角色管理工具之间存在明显区别。

### 枚举和删除角色

向 Advanced 项目中的 `Pages/Roles` 文件夹添加一个名为 `List.cshtml` 的 Razor 页面，其内容如清单 38-18 所示。

```
@page
@model ListModel

<table>
    <tr><th>ID</th><th>名称</th><th>成员</th><th></th></tr>
    @if (Model.Roles.Count() == 0) {
        <tr><td colspan="4">无角色</td></tr>
    } else {
        foreach (IdentityRole role in Model.Roles) {
            <tr>
                <td>@role.Id</td>
                <td>@role.Name</td>
                <td>@(await Model.GetMembersString(role.Name))</td>
                <td>
                    <a asp-page="Edit" asp-route-id="@role.Id">编辑</a>
                    <form method="post" asp-page-handler="Delete" asp-route-id="@role.Id">
                        <button type="submit">删除</button>
                    </form>
                </td>
            </tr>
        }
    }
</table>
```



