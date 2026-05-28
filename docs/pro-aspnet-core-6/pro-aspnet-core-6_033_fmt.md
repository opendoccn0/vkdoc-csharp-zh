# 创建

```csharp
@functions {
    public class ListModel : AdminPageModel {
        public UserManager UserManager;
        public RoleManager RoleManager;
        public ListModel(UserManager userManager,
            RoleManager roleManager) {
            UserManager = userManager;
            RoleManager = roleManager;
        }
        public IEnumerable Roles { get; set; }
            = Enumerable.Empty();
        public void OnGet() {
            Roles = RoleManager.Roles;
        }
        public async Task GetMembersString(string role) {
            IEnumerable users
                = (await UserManager.GetUsersInRoleAsync(role));
            string result = users.Count() == 0
                ? "No members"
                : string.Join(", ", users.Take(3).Select(u => u.UserName).ToArray());
            return users.Count() > 3 ? $"{result}, (plus others)" : result;
        }
        public async Task OnPostAsync(string id) {
            IdentityRole role = await RoleManager.FindByIdAsync(id);
            await RoleManager.DeleteAsync(role);
            return RedirectToPage();
        }
    }
}
```

`列表 38-18`

Advanced 项目中 `Pages/Roles` 文件夹内 `List.cshtml` 文件的内容

角色被枚举出来，同时显示最多三个角色成员的姓名，如果没有成员则显示占位消息。页面中还有一个“创建”按钮，每个角色都配有“编辑”和“删除”按钮，遵循与用户管理工具相同的模式。“删除”按钮向 Razor 页面发送 POST 请求。`OnPostAsync` 方法使用 `FindByIdAsync` 方法检索角色对象，并将其传递给 `DeleteAsync` 方法以从数据库中删除。

## 创建角色

在 Advanced 项目的 `Pages/Roles` 文件夹中添加一个名为 `Create.cshtml` 的 Razor 页面，其内容如列表 38-19 所示。

```html
@page
@model CreateModel
Create Role

Role Name

Submit
Back

@functions {
    public class CreateModel : AdminPageModel {
        public RoleManager RoleManager;
        public CreateModel(UserManager userManager,
            RoleManager roleManager) {
            RoleManager = roleManager;
        }
        [BindProperty]
        public string Name { get; set; } = string.Empty;
        public async Task OnPostAsync() {
            if (ModelState.IsValid) {
                IdentityRole role = new IdentityRole { Name = Name };
                IdentityResult result = await RoleManager.CreateAsync(role);
                if (result.Succeeded) {
                    return RedirectToPage("List");
                }
                foreach (IdentityError err in result.Errors) {
                    ModelState.AddModelError("", err.Description);
                }
            }
            return Page();
        }
    }
}
```

`列表 38-19`

Advanced 项目中 `Pages/Roles` 文件夹内 `Create.cshtml` 文件的内容

用户会看到一个包含 `input` 元素的表单，用于指定新角色的名称。提交表单后，`OnPostAsync` 方法会创建一个新的 `IdentityRole` 对象，并将其传递给 `CreateAsync` 方法。

## 分配角色成员

为了支持管理角色成员，在 Advanced 项目的 `Pages/Roles` 文件夹中添加一个名为 `Editor.cshtml` 的 Razor 页面，其内容如列表 38-20 所示。

```markdown
```html
@page "{id}"
@model EditorModel
Edit Role: @Model.Role.Name

Members

UserEmail

@if ((await Model.Members()).Count() == 0) {
    No members
}
@foreach (IdentityUser user in await Model.Members()) {
    @user.UserName
    @user.Email
    Change
}

Non-Members

UserEmail

@if ((await Model.NonMembers()).Count() == 0) {
    No non-members
}
@foreach (IdentityUser user in await Model.NonMembers()) {
    @user.UserName
    @user.Email
    Change
}

Back
@functions {
    public class EditorModel : AdminPageModel {
        public UserManager UserManager;
        public RoleManager RoleManager;
        public EditorModel(UserManager userManager,
            RoleManager roleManager) {
            UserManager = userManager;
            RoleManager = roleManager;
        }
        public IdentityRole Role { get; set; } = new();
        public Task> Members() =>
            UserManager.GetUsersInRoleAsync(Role.Name);
        public async Task> NonMembers() =>
            UserManager.Users.ToList().Except(await Members());
        public async Task OnGetAsync(string id) {
            Role = await RoleManager.FindByIdAsync(id);
        }
        public async Task OnPostAsync(string userid,
            string rolename) {
            Role = await RoleManager.FindByNameAsync(rolename);
            IdentityUser user = await UserManager.FindByIdAsync(userid);
            IdentityResult result;
            if (await UserManager.IsInRoleAsync(user, rolename)) {
                result = await UserManager.RemoveFromRoleAsync(user, rolename);
            } else {
                result = await UserManager.AddToRoleAsync(user, rolename);
            }
            if (result.Succeeded) {
                return RedirectToPage();
            } else {
                foreach (IdentityError err in result.Errors) {
                    ModelState.AddModelError("", err.Description);
                }
                return Page();
            }
        }
    }
}
```

**列表 38-20**

Advanced 项目中 `Pages/Roles` 文件夹内 `Editor.cshtml` 文件的内容

用户会看到一个表格，显示属于该角色的成员，以及另一个显示非成员的表格。每一行都包含一个“更改”按钮，用于提交表单。`OnPostAsync` 方法使用 `UserManager.FindByIdAsync` 方法从数据库中检索用户对象。`IsInRoleAsync` 方法用于判断用户是否是该角色的成员，而 `AddToRoleAsync` 和 `RemoveFromRoleAsync` 方法则分别用于添加和移除用户。

重启 ASP.NET Core 并请求 `http://localhost:5000/roles/list`。由于数据库中没有角色，列表将为空。点击“创建”按钮，在文本字段中输入 **Admins**，然后点击“提交”按钮创建一个新角色。角色创建完成后，点击“编辑”按钮，您将看到可以添加到该角色的用户列表。点击“更改”按钮可以将用户移入或移出该角色。点击“返回”，列表将更新以显示该角色的成员，如图 38-11 所示。

![](img/338050_9_En_38_Fig11_HTML.png)

**图 38-11**

管理角色

### 警告

ASP.NET Core Identity 在更改角色分配时会重新验证用户详细信息，如果您尝试修改其详细信息与当前限制不匹配的用户，将会导致错误。这种情况通常发生在应用程序部署后引入了新的限制，而数据库中已存在旧角色下创建的用户时。正是出于这个原因，列表 38-20 中的 Razor 页面会检查添加或移除用户操作的结果，并将任何错误显示为验证消息。

## 总结

在本章中，我向您展示了如何将 ASP.NET Core Identity 添加到项目中，并准备其数据库以存储用户和角色。我描述了基本的 ASP.NET Core Identity API，并向您展示了如何使用它来创建管理用户和角色的工具。在下一章中，我将向您展示如何应用 ASP.NET Core Identity 来控制对控制器、Razor 页面、Blazor 应用程序和 Web 服务的访问。
```