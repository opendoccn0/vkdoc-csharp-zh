# 30. 高级 ASP.NET Core Identity

在本章中，我将通过展示 ASP.NET Core Identity 提供的一些高级功能来完成对其的描述。我将演示如何通过在用户类上定义自定义属性来扩展数据库架构，以及如何使用数据库迁移来应用这些属性，而无需删除 ASP.NET Core Identity 数据库中的数据。我还将解释 ASP.NET Core Identity 如何支持声明（claims）的概念，并演示如何通过策略（policies）灵活地授权对操作方法的访问。在本章的最后，我将向您展示 ASP.NET Core Identity 如何轻松地通过第三方对用户进行身份验证。我将演示使用 Google 账户进行身份验证，但 ASP.NET Core Identity 也内置了对 Microsoft、Facebook 和 Twitter 账户的支持。表 30-1 总结了本章内容。

表 30-1. 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 为用户存储自定义数据 | 向用户类添加属性并更新 Identity 数据库 | 1–3 |
| 执行细粒度授权 | 使用声明 | 4–6 |
| 创建自定义声明 | 使用声明转换 | 7, 8 |
| 使用声明数据评估用户访问权限 | 创建策略 | 9–13 |
| 使用策略访问资源 | 在操作方法内评估策略 | 14–19 |
| 允许第三方执行身份验证 | 接受来自身份验证提供程序（如 Microsoft、Google 和 Facebook）的声明 | 20–23 |

## 准备示例项目

在本章中，我将继续处理我在第 28 章创建并在第 29 章增强的 Users 项目。启动应用程序并确保数据库中有用户。图 30-1 显示了我的数据库状态，其中包含上一章中的用户 Admin、Alice、Bob 和 Joe。要检查用户，请启动应用程序，请求`/Admin` URL，然后使用电子邮件地址`admin@example.com`和密码`secret`以 Admin 用户身份进行身份验证。

![A338050_6_En_30_Fig1_HTML.jpg](img/A338050_6_En_30_Fig1_HTML.jpg)

图 30-1. Identity 数据库中的初始用户

本章我还需要一些角色。导航到`/RoleAdmin` URL，创建名为`Users`和`Employees`的角色，并将用户分配给这些角色，如表 30-2 所述。

表 30-2. 示例应用程序所需的角色和成员

| 角色 | 成员 |
| --- | --- |
| `Users` | `Alice`, `Joe` |
| `Employees` | `Alice`, `Bob` |

图 30-2 展示了由 `RoleAdmin` 控制器显示的所需角色配置。

![A338050_6_En_30_Fig2_HTML.jpg](img/A338050_6_En_30_Fig2_HTML.jpg)

图 30-2. 配置本章所需的角色

## 添加自定义用户属性

在第 28 章中创建用于表示用户的 `AppUser` 类时，我曾解释过基类定义了一组用于描述用户的基本属性，例如电子邮件地址和电话号码。

大多数应用程序需要存储更多关于用户的信息，包括持久的应用程序偏好设置以及地址等详细信息——简而言之，就是任何对运行应用程序有用且应在会话之间持久保存的数据。由于 ASP.NET Core Identity 系统默认使用 Entity Framework Core 来存储数据，因此定义额外的用户信息意味着要向用户类添加属性，并让 EF Core 创建存储这些属性所需的数据库架构。

代码清单 30-1 展示了如何向 `AppUser` 类添加两个简单属性，分别表示用户所在城市及其资质等级。

```csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
namespace Users.Models {
public enum Cities {
None, London, Paris, Chicago
}
public enum QualificationLevels {
None, Basic, Advanced
}
public class AppUser : IdentityUser {
public Cities City { get; set; }
public QualificationLevels Qualifications { get; set; }
}
}
```

代码清单 30-1. 在 `AppUser.cs` 文件中添加属性

名为 `Cities` 和 `QualificationLevels` 的枚举定义了一些城市和不同资质等级的值。这些枚举被添加到 `AppUser` 类中的 `City` 和 `Qualification` 属性所使用。

代码清单 30-2 中添加到 `Home` 控制器的操作允许用户查看和编辑其 `City` 和 `Qualification` 属性。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;
using Users.Models;
using Microsoft.AspNetCore.Identity;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
namespace Users.Controllers {
public class HomeController : Controller {
private UserManager<AppUser> userManager;
public HomeController(UserManager<AppUser> userMgr) {
userManager = userMgr;
}
[Authorize]
public IActionResult Index() => View(GetData(nameof(Index)));
[Authorize(Roles = "Users")]
public IActionResult OtherAction() => View("Index",
GetData(nameof(OtherAction)));
private Dictionary<string, object> GetData(string actionName) =>
new Dictionary<string, object> {
["Action"] = actionName,
["User"] = HttpContext.User.Identity.Name,
["Authenticated"] = HttpContext.User.Identity.IsAuthenticated,
["Auth Type"] = HttpContext.User.Identity.AuthenticationType,
["In Users Role"] = HttpContext.User.IsInRole("Users"),
["City"] = CurrentUser.Result.City,
["Qualification"] = CurrentUser.Result.Qualifications
};
[Authorize]
public async Task<IActionResult> UserProps() {
return View(await CurrentUser);
}
[Authorize]
[HttpPost]
public async Task<IActionResult> UserProps(
[Required]Cities city,
[Required]QualificationLevels qualifications) {
if (ModelState.IsValid) {
AppUser user = await CurrentUser;
user.City = city;
user.Qualifications = qualifications;
await userManager.UpdateAsync(user);
return RedirectToAction("Index");
}
return View(await CurrentUser);
}
private Task<AppUser> CurrentUser =>
userManager.FindByNameAsync(HttpContext.User.Identity.Name);
}
}
```

代码清单 30-2. 在 `HomeController.cs` 文件中添加对自定义用户属性的支持

新的 `CurrentUser` 属性使用 `UserManager<AppUser>` 类来检索表示当前用户的 `AppUser` 实例。`AppUser` 对象在 `UserProps` 操作方法的 `GET` 版本中用作视图模型对象，而 `POST` 方法则使用它来更新新的 `City` 和 `QualificationLevel` 属性的值。

`GetData` 方法已更新，使其返回的字典包含当前用户的自定义属性值，这意味着这些属性的值将显示在 `Index` 和 `OtherAction` 操作方法所显示的视图中。

为了给 `UserProps` 操作方法提供视图，我在 `Views/Home` 文件夹中添加了一个名为 `UserProps.cshtml` 的文件，并添加了代码清单 30-3 中所示的标记。

```
@model AppUser
<h2>@Model.UserName</h2>
<form method="post">
  <div>
    <label>选择一个城市</label>
    <select name="city" asp-items="@new SelectList(Enum.GetNames(typeof(Cities)))">
      <option value="">选择一个城市</option>
    </select>
  </div>
  <div>
    <label>资质等级</label>
    <select name="qualifications" asp-items="@new SelectList(Enum.GetNames(typeof(QualificationLevels)))">
      <option value="">选择一个城市</option>
    </select>
  </div>
  <button type="submit">提交</button>
  <a asp-action="Index">取消</a>
</form>
```

代码清单 30-3. `Views/Home` 文件夹中 `UserProps.cshtml` 文件的内容

该视图包含一个带有 `select` 元素的表单，这些元素填充了代码清单 30-1 中定义的枚举值。提交表单时，将从 Identity 中检索表示当前用户的 `AppUser` 对象，并使用用户选择的值更新自定义属性的值，如下所示：

```
...
AppUser user = await CurrentUser;
user.City = city;
user.Qualifications = qualifications;
await userManager.UpdateAsync(user);
return RedirectToAction("Index");
...
```

请注意，我必须通过调用 `UpdateAsync` 方法明确告知用户管理器更新用户的数据库记录以反映更改。之前我不必这样做，因为在我用来进行 Identity 更改的方法中，`UpdateAsync` 方法已经为我调用了，但是当你直接更改属性时，你需要负责告知用户管理器执行更新。

## 准备数据库迁移

所有支持新属性的应用程序基础设施都已就位，剩下的就是更新数据库，使其表能够存储自定义属性值。

第一步是创建一个新的数据库迁移文件，该文件将包含更新数据库架构所需的 SQL 命令。打开包管理器控制台并运行以下命令：

```
Add-Migration CustomProperties
```

此命令完成后，你将在 `Migrations` 文件夹中看到一个名称包含 `CustomProperties` 的新文件。确切名称包含一个数字 ID，但如果你打开此文件，可以看到一个 C# 类，其中包含一个名为 `Up` 的方法，该方法执行向数据库添加对自定义属性支持所需的 SQL 命令。还有一个名为 `Down` 的方法，它执行将数据库降级到先前架构的命令。

**警告**

当前版本的 Entity Framework Core 工具不会将包含模型类的命名空间添加到迁移文件中。要解决此问题，你必须编辑 `Migrations` 文件夹中名称包含 `CustomProperties` 的文件，并在文件顶部添加 `using Users.Models;`。

下一步是将数据库迁移到新架构，这通过运行以下命令完成：

```
Update-Database
```

命令完成后，数据库中存储用户数据的表将包含表示自定义属性的新列。

**警告**

在包含真实用户数据的生产数据库上执行数据库迁移时要小心。很容易创建会删除列或整个表的迁移，这可能会产生破坏性影响。确保你彻底测试了数据库迁移的效果，并确保拥有关键数据的备份，以防出现问题。

## 测试自定义属性