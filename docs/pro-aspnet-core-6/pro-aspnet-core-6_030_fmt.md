# 代码示例与说明

```csharp
@code {
[Inject]
public NavigationManager? NavManager { get; set; }
//[Inject]
DataContext? Context => Service;
[Parameter]
public long Id { get; set; }
public Person PersonData { get; set; } = new();
public IDictionary Departments { get; set; }
= new Dictionary();
public IDictionary Locations { get; set; }
= new Dictionary();
protected async override Task OnParametersSetAsync() {
if (Context != null) {
if (Mode == "Edit") {
PersonData = await Context.People.FindAsync(Id) ?? new Person();
}
Departments = await Context.Departments
.ToDictionaryAsync(d => d.Name, d => d.Departmentid);
Locations = await Context.Locations
.ToDictionaryAsync(l => $"{l.City}, {l.State}", l => l.LocationId);
}
}
public string Theme => Id == 0 ? "primary" : "warning";
public string Mode => Id == 0 ? "Create" : "Edit";
public async Task HandleValidSubmit()  {
if (Context != null) {
if (Mode == "Create") {
Context.Add(PersonData);
}
await Context.SaveChangesAsync();
NavManager?.NavigateTo("/forms");
}
}
}
```

**清单 36-22**

在 `Blazor/Forms` 文件夹的 `Editor.razor` 文件中添加应用程序功能

我添加了对新 URL 的支持，并使用 Bootstrap CSS 主题来区分创建新对象和编辑现有对象。我移除了验证摘要，以便只显示属性级别的验证消息，并添加了通过 Entity Framework Core 存储数据的支持。与使用控制器或 Razor Pages 创建的表单应用程序不同，我无需处理模型绑定，因为 Blazor 允许我直接操作 Entity Framework Core 从初始数据库查询中生成的对象。重启 ASP.NET Core 并请求 `http://localhost:5000/forms`。你将看到图 36-11 中所示的 `Person` 对象列表，点击“创建”、“详情”、“编辑”和“删除”按钮即可操作数据库中的数据。

![图 36-11](img/338050_9_En_36_Fig11_HTML.png)

**图 36-11**

使用 Blazor 处理数据

**提示**

如果需要重置数据库以撤销所做的更改，请打开命令提示符，在 `Advanced` 项目文件夹中运行 `dotnet ef database drop --force`。重启 ASP.NET Core 后，数据库将重新填充种子数据，你将看到图中所示的数据。

## 扩展 Blazor 表单功能

Blazor 表单功能很有效，但存在新技术中常见的粗糙之处。我预计未来的版本会完善这些功能集，但与此同时，Blazor 使得增强表单的工作方式变得很容易。`EditForm` 组件定义了一个级联的 `EditContext` 对象，该对象提供了对表单验证的访问，并通过表 36-8 中描述的事件、属性和方法，使得创建自定义表单组件变得简单。

**表 36-8**

`EditContext` 功能

| 名称 | 描述 |
| --- | --- |
| `OnFieldChanged` | 当任何表单字段被修改时触发此事件。 |
| `OnValidationRequested` | 当需要验证时触发此事件，可用于创建自定义验证流程。 |
| `OnValidationStateChanged` | 当整个表单的验证状态发生变化时触发此事件。 |
| `Model` | 此属性返回传递给 `EditForm` 组件的 `Model` 属性的值。 |
| `Field(name)` | 此方法用于获取描述单个字段的 `FieldIdentifier` 对象。 |
| `IsModified()` | 如果任何表单字段已被修改，此方法返回 `true`。 |
| `IsModified(field)` | 如果由 `FieldIdentifier` 参数指定的字段已被修改，此方法返回 `true`。 |
| `GetValidationMessages()` | 此方法返回一个序列，包含整个表单的验证错误消息。 |
| `GetValidationMessages(field)` | 此方法返回一个序列，包含单个字段的验证错误消息，使用从 `Field` 方法获取的 `FieldIdentifier` 对象。 |
| `MarkAsUnmodified()` | 此方法将表单标记为未修改状态。 |
| `MarkAsUnmodified(field)` | 此方法将特定字段标记为未修改状态，使用从 `Field` 方法获取的 `FieldIdentifier` 对象。 |
| `NotifyValidationStateChanged()` | 此方法用于指示验证状态的变化。 |
| `NotifyFieldChanged(field)` | 此方法用于指示字段何时发生变化，使用从 `Field` 方法获取的 `FieldIdentifier` 对象。 |
| `Validate()` | 此方法对表单执行验证，如果所有表单字段都通过验证则返回 `true`，否则返回 `false`。 |

### 创建自定义验证约束

如果内置的验证属性不够用，你可以创建应用自定义验证约束的组件。这种类型的组件不渲染自身内容，并且更容易定义为类。在 `Blazor/Forms` 文件夹中添加一个名为 `DeptStateValidator.cs` 的类文件，并使用它来定义清单 36-23 中所示的组件类。

## 创建仅验证通过时启用的提交按钮组件

为了结束本章，我将创建一个组件，该组件将为表单呈现一个提交按钮，该按钮仅在数据有效时启用。在`Blazor/Forms`文件夹中添加一个名为`ValidButton.razor`的Razor组件，其内容如清单36-25所示。

```csharp
using Advanced.Models;
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Forms;
namespace Advanced.Blazor.Forms {
    public class DeptStateValidator : OwningComponentBase {
        public DataContext Context => Service;
        [Parameter]
        public long DepartmentId { get; set; }
        [Parameter]
        public string? State { get; set; }
        [CascadingParameter]
        public EditContext? CurrentEditContext { get; set; }
        private string? DeptName { get; set; }
        private IDictionary? LocationStates { get; set; }
        protected override void OnInitialized() {
            if (CurrentEditContext != null) {
                ValidationMessageStore store =
                    new ValidationMessageStore(CurrentEditContext);
                CurrentEditContext.OnFieldChanged += (sender, args) => {
                    string name = args.FieldIdentifier.FieldName;
                    if (name == "DepartmentId" || name == "LocationId") {
                        Validate(CurrentEditContext.Model as Person, store);
                    }
                };
            }
        }
        protected override void OnParametersSet() {
            DeptName = Context.Departments.Find(DepartmentId)?.Name;
            LocationStates = Context.Locations
                .ToDictionary(l => l.LocationId, l => l.State);
        }
        private void Validate(Person? model, ValidationMessageStore store) {
            if (model?.DepartmentId == DepartmentId
                && LocationStates != null && CurrentEditContext != null
                && (!LocationStates.ContainsKey(model.LocationId)
                    || LocationStates[model.LocationId] != State)) {
                store.Add(CurrentEditContext.Field("LocationId"),
                    $"{DeptName} staff must be in: {State}");
            } else {
                store.Clear();
            }
            CurrentEditContext?.NotifyValidationStateChanged();
        }
    }
}
```

**清单 36-23**

`Blazor/Forms`文件夹中`DeptStateValidator.cs`文件的内容

此组件对部门可以定义的州施加了限制，例如，仅当选择了“开发”部门时，加利福尼亚州的地点才是有效选项，任何其他地点都会产生验证错误。该组件拥有自己的作用域`DataContext`对象，它通过使用`OwningComponentBase<T>`作为基类来获取该对象。父组件为`DepartmentId`和`State`属性提供值，这些值用于强制执行验证规则。级联的`EditContext`属性从`EditForm`组件接收，并提供对表36-8中描述的功能的访问。

当组件初始化时，会创建一个新的`ValidationMessageStore`。此对象用于注册验证错误消息，并接受`EditContext`对象作为其构造函数参数，如下所示：

```csharp
...
ValidationMessageStore store = new ValidationMessageStore(CurrentEditContext);
...
```

Blazor负责处理添加到存储中的消息，而自定义验证组件只需决定哪些消息是必需的，这由`Validate`方法处理。该方法检查`DepartmentId`和`LocationId`属性，以确保组合是允许的。如果存在问题，则会向存储中添加一条新的验证消息，如下所示：

```csharp
...
store.Add(CurrentEditContext.Field("LocationId"),
    $"{DeptName} 员工必须位于：{State}");
...
```

`Add`方法的参数是一个`FieldIdentifier`（用于标识错误关联的字段）和验证消息。如果没有验证错误，则会调用消息存储的`Clear`方法，这将确保组件先前生成的任何过期消息不再显示。

`Validation`方法由`OnFieldChanged`事件的处理程序调用，这使得组件能够在用户进行更改时做出响应。

```csharp
...
CurrentEditContext.OnFieldChanged += (sender, args) => {
    string name = args.FieldIdentifier.FieldName;
    if (name == "DepartmentId" || name == "LocationId") {
        Validate(CurrentEditContext.Model as Person, store);
    }
};
...
```

该处理程序接收一个`FieldChangeEventArgs`对象，该对象定义了一个`FieldIdentifer`属性，用于指示哪个字段已被修改。清单36-24将新的验证应用于`Editor`组件。

```razor
@page "/forms/edit/{id:long}"
@page "/forms/create"
@layout EmptyLayout
@inherits OwningComponentBase

@Mode

@if (Mode == "Edit") {

    ID

}

@code {
    // ...为简洁起见，省略了语句...
}
```

**清单 36-24**
在`Blazor/Forms`文件夹的`Editor.razor`文件中应用验证组件

`DepartmentId`和`State`属性指定了限制条件：开发部门只能选择加利福尼亚州的地点。重启ASP.NET Core并请求`http://localhost:5000/forms/edit/4`。为部门字段选择“开发”，您将看到一个验证错误，因为此`Person`的位置是纽约。此错误将一直可见，直到您选择加利福尼亚州的地点或更改部门，如图36-12所示。

![](img/338050_9_En_36_Fig12_HTML.png)

图 36-12

创建自定义验证组件

# 37. 使用 Blazor WebAssembly

在本章中，我将演示 Blazor WebAssembly 的使用，它是为 WebAssembly 编写的 Blazor 实现。WebAssembly 是在浏览器内运行的虚拟机。高级语言被编译成与语言无关的低级汇编格式，可以以接近原生的性能执行。WebAssembly 提供对 JavaScript 应用程序可用 API 的访问，这意味着 WebAssembly 应用程序可以访问文档对象模型、使用层叠样式表以及发起异步 HTTP 请求。

顾名思义，Blazor WebAssembly 是在 WebAssembly 虚拟机中运行的 Blazor 实现。Blazor WebAssembly 打破了对服务器的依赖，完全在浏览器中执行 Blazor 应用程序。结果是一个真正的客户端应用程序，可以访问 Blazor Server 的所有相同功能，但无需持久的 HTTP 连接。

WebAssembly 和 Blazor WebAssembly 都处于早期阶段，并且存在一些严重的限制。WebAssembly 是一项新技术，仅受最新浏览器版本支持。如果您的项目需要支持旧版浏览器（甚至现代浏览器的旧版本），您将无法使用 WebAssembly。Blazor WebAssembly 应用程序仅限于浏览器提供的 API 集，这意味着并非所有 .NET 功能都可以在 WebAssembly 应用程序中使用。与 Angular 等客户端框架相比，这并不会使 Blazor 处于劣势，但这确实意味着 Entity Framework Core 等功能不可用，因为浏览器将 WebAssembly 应用程序限制为只能发出 HTTP 请求。

尽管如此，尽管 Blazor WebAssembly 存在局限性，但它仍然是一项令人兴奋的技术，它提供了使用 C# 和 ASP.NET Core 编写真正的客户端应用程序的承诺，而无需 JavaScript 框架。表 37-1 将 Blazor WebAssembly 置于上下文中。

**表 37-1** Blazor WebAssembly 背景介绍

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | Blazor WebAssembly 是 Blazor 的一种实现，它使用 WebAssembly 在浏览器中运行。 |
| 为什么它很有用？ | `Blazor WebAssembly` 允许使用 `C#` 编写客户端应用程序，无需服务器端执行，也无需 `Blazor Server` 所需的持久 HTTP 连接。 |
| 如何使用？ | `Blazor` 组件被添加到专用于 `Blazor WebAssembly` 的项目中。 |
| 是否存在陷阱或限制？ | 并非所有浏览器都支持 `WebAssembly`。需要下载更大的文件来为浏览器提供其所需的代码，并且并非所有 `ASP.NET Core` 功能都可在 `Blazor WebAssembly` 组件中使用。 |
| 是否有替代方案？ | `Blazor WebAssembly` 是唯一使用 `ASP.NET Core` 编写的真正客户端应用程序的组合。如果可以接受服务器端支持，则可以使用 `Blazor Server`；否则，应使用 JavaScript 框架，例如 `Angular`、`React` 或 `Vue.js`。 |

## 本章准备

本章使用第 36 章的 `Advanced` 项目。为准备本章，请在 `Controllers` 文件夹中添加一个名为 `DataController.cs` 的类文件，并使用它来定义清单 37-1 中所示的 Web 服务控制器。

> **提示**
> 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

## 总结

在本章中，我描述了 Blazor 表单功能，并向您展示了如何使用它们创建验证数据的表单。我还解释了 Entity Framework Core 和 Blazor 之间的交互如何导致意外结果，以及如何通过创建依赖注入作用域和管理查询执行方式来解决这些问题。在下一章中，我将介绍 Blazor WebAssembly，它完全在浏览器中执行 Razor 组件。

此组件响应 `OnValidationStateChanged` 方法，该方法在表单的验证状态发生变化时触发。没有详细说明验证状态的 `EditContext` 属性，因此查看是否存在任何验证问题的最佳方法是检查是否存在任何验证消息。如果有，则存在验证问题。如果没有验证消息，则表单有效。为确保按钮状态正确显示，会调用 `Validation` 方法，以便在组件初始化后立即执行验证检查。

清单 36-26 使用新组件替换 `Editor` 组件中的常规按钮。

```
...

保存
返回

...
清单 36-26
在 Blazor/Forms 文件夹的 Editor.razor 文件中应用组件
```

重启 ASP.NET Core 并请求 `http://localhost:5000/forms/create`；您将看到每个表单元素都显示验证消息，并且“保存”按钮处于禁用状态。一旦每个验证问题得到解决，该按钮将被启用，如图 36-13 所示。

![](img/338050_9_En_36_Fig13_HTML.png)

图 36-13 创建自定义表单按钮

```
@ChildContent

@code {
[Parameter]
public RenderFragment? ChildContent { get; set; }
[Parameter]
public string BtnTheme { get; set; } = "primary";
[Parameter]
public string DisabledClass { get; set;} = "btn-outline-dark disabled";
[Parameter(CaptureUnmatchedValues = true)]
public IDictionary? Attributes { get; set; }
[CascadingParameter]
public EditContext? CurrentEditContext { get; set; }
public bool Disabled { get; set; }
public string ButtonClass =>
Disabled ? $"btn btn-{BtnTheme} {DisabledClass} mt-2"
: $"btn btn-{BtnTheme} mt-2";
protected override void OnInitialized() {
SetButtonState();
if (CurrentEditContext != null) {
CurrentEditContext.OnValidationStateChanged +=
(sender, args) => SetButtonState();
CurrentEditContext.Validate();
}
}
public void SetButtonState() {
if (CurrentEditContext != null) {
Disabled = CurrentEditContext.GetValidationMessages().Any();
}
}
}
清单 36-25
Blazor/Forms 文件夹中 ValidButton.razor 文件的内容
```

```
using Advanced.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
namespace Advanced.Controllers {
[ApiController]
[Route("/api/people")]
public class DataController : ControllerBase {
private DataContext context;
public DataController(DataContext ctx) {
context = ctx;
}
[HttpGet]
public IEnumerable GetAll() {
IEnumerable people
= context.People.Include(p => p.Department).Include(p => p.Location);
foreach (Person p in people) {
if (p.Department?.People != null) {
p.Department.People = null;
}
if (p.Location?.People != null) {
p.Location.People = null;
}
}
return people;
}
[HttpGet("{id}")]
public async Task GetDetails(long id) {
Person p = await context.People.Include(p => p.Department)
.Include(p => p.Location).FirstAsync(p => p.PersonId == id);
if (p.Department?.People != null) {
p.Department.People = null;
}
if (p.Location?.People != null) {
p.Location.People = null;
}
return p;
}
[HttpPost]
public async Task Save([FromBody] Person p) {
await context.People.AddAsync(p);
await context.SaveChangesAsync();
}
[HttpPut]
public async Task Update([FromBody] Person p) {
context.Update(p);
await context.SaveChangesAsync();
}
[HttpDelete("{id}")]
public async Task Delete(long id) {
context.People.Remove(new Person() { PersonId = id });
await context.SaveChangesAsync();
}
[HttpGet("/api/locations")]
public IAsyncEnumerable GetLocations() =>
context.Locations.AsAsyncEnumerable();
[HttpGet("/api/departments")]
public IAsyncEnumerable GetDepts() =>
context.Departments.AsAsyncEnumerable();
}
}
```

**清单 37-1**

`Controllers` 文件夹中 `DataController.cs` 文件的内容

此控制器提供了允许创建、读取、更新和删除 `Person` 对象的操作。我还添加了返回 `Location` 和 `Department` 对象的操作。我通常为每种数据类型创建单独的控制器，但这些操作仅用于支持 `Person` 功能，因此我将所有操作合并到一个控制器中。

## 删除数据库并运行应用程序

打开一个新的 PowerShell 命令提示符，导航到包含 `Advanced.csproj` 文件的文件夹，然后运行清单 37-2 中所示的命令来删除数据库。

```
dotnet ef database drop --force
```

**清单 37-2**

删除数据库

使用 PowerShell 命令提示符运行清单 37-3 中所示的命令。

```
dotnet run
```

**清单 37-3**

运行示例应用程序

使用浏览器请求 `http://localhost:5000/api/people`，这将生成数据库中 `Person` 对象的 JSON 表示形式，如图 37-1 所示。

![](img/338050_9_En_37_Fig1_HTML.jpg)

**图 37-1**

运行示例应用程序

## 设置 Blazor WebAssembly

`Blazor WebAssembly` 需要一个单独的项目，以便 Razor 组件可以编译并准备好在浏览器中执行。编译后的组件可以通过标准的 `ASP.NET Core` 服务器交付给浏览器，该服务器还可以通过 Web 服务提供数据。为了使 `Blazor WebAssembly` 组件能够轻松使用 `ASP.NET Core` 服务器提供的数据，需要第三个项目来包含两者之间共享的那些项。

创建这三个项目的过程比较复杂，部分原因是我要将一些现有的类从 `Advanced` 项目移动到数据模型项目中。虽然可以使用 Visual Studio 向导执行某些步骤，但我使用命令行工具列出了这些步骤，以最大限度地减少错误。

> **注意**
>
> 如果在执行步骤时遇到问题，你可以从本书的 GitHub 存储库下载所有三个项目，网址为 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6)。

### 创建共享项目

在开始之前，请确保 Visual Studio 或 Visual Studio Code 已关闭。打开一个新的 PowerShell 命令提示符，导航到 `Advanced` 项目文件夹（即包含 `Advanced.csproj` 文件的文件夹），然后运行清单 37-4 中所示的命令。

```
dotnet new classlib -o ../DataModel -f net6.0
dotnet add ../DataModel package System.ComponentModel.Annotations --version 6.0.0-preview.4.21253.7
Move-Item -Path @("Models/Person.cs", "Models/Location.cs", "Models/Department.cs") ../DataModel
```

**清单 37-4**

为 Blazor 准备项目

这些命令创建一个名为 `DataModel` 的新项目。它们安装 `System.ComponentModel.Annotations` 包（其中包含用于数据验证的属性），并将数据模型类移动到新项目。

### 创建 Blazor WebAssembly 项目

我通常更喜欢从一个空项目开始，然后添加应用程序所需的包和配置文件。使用 PowerShell 命令提示符，在 `Advanced` 项目文件夹（包含 `Advanced.csproj` 文件的文件夹）内运行清单 37-5 中所示的命令。

```
dotnet new blazorwasm -o ../BlazorWebAssembly -f net6.0
dotnet add ../BlazorWebAssembly reference ../DataModel
```

**清单 37-5**

创建 Blazor WebAssembly 项目

这些命令创建一个名为 `BlazorWebAssembly` 的 `Blazor WebAssembly` 项目，并添加对 `DataModel` 项目的引用，从而使 `Person`、`Department` 和 `Location` 类可用。

### 准备 ASP.NET Core 项目

使用 PowerShell 命令提示符，在 `Advanced` 项目文件夹中运行清单 37-6 中所示的命令。

```
dotnet add reference ../DataModel ../BlazorWebAssembly
dotnet add package Microsoft.AspNetCore.Components.WebAssembly.Server --version 6.0.0
```

**清单 37-6**

准备 Advanced 项目

这些命令创建对其他项目的引用，以便可以使用数据模型类和 `Blazor WebAssembly` 项目中的组件。

### 添加解决方案引用

在 `Advanced` 文件夹中运行清单 37-7 中所示的命令，以将新项目的引用添加到解决方案文件中。

# 配置 Blazor WebAssembly

```
dotnet sln add ../DataModel ../BlazorWebAssembly
```

**清单 37-7** 添加解决方案引用

## 打开项目

完成所有三个项目的设置后，启动 Visual Studio 或 Visual Studio Code。如果使用 Visual Studio，请打开 `Advanced` 文件夹中的 `Advanced.sln` 文件。所有三个项目都将打开以供编辑，如图 37-2 所示。如果使用 Visual Studio Code，请打开包含所有三个项目的文件夹，如图 37-2 所示。

![](img/338050_9_En_37_Fig2_HTML.jpg)

**图 37-2** 打开三个项目

## 完成 Blazor WebAssembly 配置

下一步是配置 ASP.NET Core 项目，使其能够将 Blazor WebAssembly 项目的内容交付给客户端。将清单 37-8 中所示的语句添加到 `Advanced` 文件夹中的 `Program.cs` 文件中。

> **警告**
> 务必密切关注正在编辑的文件。多个项目中存在同名文件，如果不严格遵循示例操作，最终将无法得到一个可正常运行的应用程序。未来版本的 Blazor 可能会更易于使用，但目前，细节至关重要。

```csharp
using Microsoft.EntityFrameworkCore;
using Advanced.Models;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext(opts => {
opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddSingleton();
var app = builder.Build();
app.UseStaticFiles();
app.MapControllers();
app.MapControllerRoute("controllers",
"controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");
app.UseBlazorFrameworkFiles("/webassembly");
app.MapFallbackToFile("/webassembly/{*path:nonfile}", "/webassembly/index.html");
var context = app.Services.CreateScope().ServiceProvider
.GetRequiredService();
SeedData.SeedDatabase(context);
app.Run();
```

**清单 37-8** 在 Advanced 项目的 `Program.cs` 文件中配置应用程序

这些语句配置了 ASP.NET Core 请求管道，使得对 `/webassembly` 的请求由 Blazor WebAssembly 使用 `BlazorWebAssembly` 项目的内容进行处理。

## 设置基础 URL

下一步是修改用于响应 `/webassembly` URL 请求的 HTML 文件。将清单 37-9 中所示的更改应用到 `BlazorWebAssembly` 文件夹的 `wwwroot` 文件夹中的 `index.html` 文件。

> **警告**
> 确保 `base` 元素的 `href` 属性中 `webassembly` 前后都有正斜杠（`/`）字符。如果省略了其中任何一个字符，Blazor WebAssembly 将无法正常工作。

```html
Project

BlazorWebAssembly

Loading...

An unhandled error has occurred.
Reload
❌
```

**清单 37-9** 在 BlazorWebAssembly 的 `wwwroot` 文件夹中的 `index.html` 文件中设置 URL

`base` 元素设置了文档中所有相对 URL 的基准 URL，这对于 Blazor WebAssembly 路由系统的正确运行是必需的。

## 设置静态 Web 资产基础路径

如果使用 Visual Studio，请在解决方案资源管理器中右键单击 BlazorWebAssembly 项目，从弹出菜单中选择**编辑项目文件**，然后添加清单 37-10 中所示的配置元素。如果使用 Visual Studio Code，请打开 `BlazorWebAssembly` 文件夹中的 `BlazorWebAssembly.csproj` 文件，并添加清单 37-10 中所示的配置元素。

```xml
...
net6.0
enable
enable
/webassembly/

...
```

**清单 37-10** 在 BlazorWebAssembly 文件夹中的 `BlazorWebAssembly.csproj` 文件中添加元素

元素标签名称为 `StaticWebAssetBasePath`，内容为 `/webassembly/`，以 `/` 字符开头和结尾。

> **警告**
> 确保 `base` 元素的 `StaticWebAssetBasePath` 属性中 `webassembly` 前后都有正斜杠（`/`）字符。如果省略了其中任何一个字符，Blazor WebAssembly 将无法正常工作。

## 测试占位组件

通过从**调试**菜单中选择**启动但不调试**或**运行但不调试**来启动 ASP.NET Core。如果更喜欢使用命令提示符，请在 `Advanced` 项目文件夹中运行清单 37-11 中所示的命令。

```
dotnet run
```

**清单 37-11** 运行示例应用程序

使用浏览器请求 `http://localhost:5000/webassembly`，您将看到用于创建 `BlazorWebAssembly` 项目的模板添加的占位内容。

使用 PowerShell 命令提示符，在 `Advanced` 项目文件夹内运行以下命令。点击 **Counter** 和 **Fetch Data** 链接，您将看到显示不同的内容，如图 37-3 所示。

![](img/338050_9_En_37_Fig3_HTML.png)

**图 37-3** Blazor WebAssembly 占位内容

## 创建 Blazor WebAssembly 组件

Blazor WebAssembly 采用与 Blazor Server 相同的方法，依赖组件作为应用程序的构建块，通过路由系统连接，并通过布局显示通用内容。在本节中，我将展示如何创建一个适用于 Blazor WebAssembly 的 Razor 组件，然后我将从第 36 章重新创建简单的表单应用程序。

### 导入数据模型命名空间

我将在本章中创建的组件都使用共享的 `DataModel` 项目中的类。与其在每个组件中添加 `@using` 表达式，不如将数据模型类的命名空间添加到 `BlazorWebAssembly` 项目根文件夹中的 `_Imports.razor` 文件中，如清单 37-12 所示。

```razor
@using System.Net.Http
@using System.Net.Http.Json
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.AspNetCore.Components.Web.Virtualization
@using Microsoft.AspNetCore.Components.WebAssembly.Http
@using Microsoft.JSInterop
@using BlazorWebAssembly
@using BlazorWebAssembly.Shared
@using Advanced.Models
```

**清单 37-12** 在 BlazorWebAssembly 项目的 `_Imports.razor` 文件中添加命名空间

请注意，尽管我将模型类移到了 `DataModel` 项目中，但我指定了 `Advanced.Models` 命名空间。这是因为我所移动的类文件都包含指定 `Advanced.Models` 的 `namespace` 声明，这意味着移动文件并没有改变这些类所在的命名空间。

## 创建组件

在之前的章节中，我将 Razor 组件定义在 `Blazor` 文件夹中，以便将新内容与 ASP.NET Core 的其他部分分开。`BlazorWebAssembly` 项目中只有 Blazor 内容，因此我将遵循项目模板采用的约定，使用 `Pages` 和 `Shared` 文件夹。

将一个名为 `List.razor` 的 Razor 组件添加到 `BlazorWebAssembly` 项目的 `Pages` 文件夹中，并添加清单 37-13 中所示的内容。

```
@page "/forms"
@page "/forms/list"
People (WebAssembly)

IDNameDeptLocation

@if  (People.Count() == 0) {
Loading Data...
} else {
@foreach (Person p in People) {

@p.PersonId
@p.Surname, @p.Firstname
@p.Department?.Name
@p.Location?.City

Details

Edit

HandleDelete(p))">

Delete

}
}
```

### 代码清单 37-13：BlazorWebAssembly 项目 Pages 文件夹中 `List.razor` 文件的内容

```csharp
@code {
    [Inject]
    public HttpClient? Http { get; set; }
    public Person[] People { get; set; } = Array.Empty<Person>();
    protected async override Task OnInitializedAsync() {
        await UpdateData();
    }
    private async Task UpdateData() {
        if (Http != null) {
            People = await Http.GetFromJsonAsync<Person[]>("/api/people")
                ?? Array.Empty<Person>();
        }
    }
    string GetEditUrl(long id) => $"forms/edit/{id}";
    string GetDetailsUrl(long id) => $"forms/details/{id}";
    public async Task HandleDelete(Person p) {
        if (Http != null) {
            HttpResponseMessage resp =
                await Http.DeleteAsync($"/api/people/{p.PersonId}");
            if (resp.IsSuccessStatusCode) {
                await UpdateData();
            }
        }
    }
}
```

如果你将这个组件与第 [36] 章中的 Blazor Server 等效组件进行比较，你会发现它们大体相同。两种类型的 Blazor 都使用相同的核心功能集，这就是为什么内容使用相同的 Razor 指令，通过 `@onclick` 属性处理事件，并使用相同的 `@code` 部分来编写 C# 语句。Blazor WebAssembly 组件被编译成一个 C# 类，就像它的 Blazor Server 对应物一样。当然，关键的区别在于，生成的 C# 类是在浏览器中执行的——这就是它与第 [36] 章中组件存在差异的原因。

## 在 Blazor WebAssembly 组件中导航

请注意，用于导航的 URL 在表达时没有前导斜杠字符，如下所示：

```
...
<a href="forms/create">Create</a>
...
```

应用程序的根 URL 是使用清单 [37-13] 中的 `base` 元素指定的，使用相对 URL 可确保导航相对于根目录执行。在这种情况下，相对 URL `forms/create` 与 `base` 元素指定的 `/webassembly/` 根目录相结合，导航将指向 `/webassembly/forms/create`。如果包含前导斜杠，则会导航到 `/forms/create`，这超出了应用程序 Blazor WebAssembly 部分管理的 URL 集合。此更改仅对导航 URL 是必需的。例如，使用 `@page` 指令指定的 URL 不受影响。

## 在 Blazor WebAssembly 组件中获取数据

最大的变化是 Blazor WebAssembly 不能使用 Entity Framework Core。尽管运行时可能能够执行 Entity Framework Core 类，但浏览器将 WebAssembly 应用程序限制为 HTTP 请求，从而阻止了 SQL 的使用。为了获取数据，Blazor WebAssembly 应用程序使用 Web 服务，这就是我在本章开头将 API 控制器添加到 Advanced 项目的原因。

作为 Blazor WebAssembly 应用程序启动的一部分，会为 `HttpClient` 类创建一个服务，组件可以使用标准的依赖注入功能接收该服务。`List` 组件通过一个使用 `Inject` 属性修饰的属性接收 `HttpClient` 组件，如下所示：

```
...
[Inject]
public HttpClient? Http { get; set; }
...
```

`HttpClient` 类提供了表 [37-2] 中描述的方法来发送 HTTP 请求。

**表 37-2：`HttpClient` 类定义的方法**

| 名称 | 描述 |
| --- | --- |
| `GetAsync(url)` | 此方法发送 HTTP GET 请求。 |
| `PostAsync(url, data)` | 此方法发送 HTTP POST 请求。 |
| `PutAsync(url, data)` | 此方法发送 HTTP PUT 请求。 |
| `PatchAync(url, data)` | 此方法发送 HTTP PATCH 请求。 |
| `DeleteAsync(url)` | 此方法发送 HTTP DELETE 请求。 |
| `SendAsync(request)` | 此方法发送 HTTP 请求，使用 `HttpRequestMessage` 对象进行配置。 |

表 [37-2] 中的方法返回一个 `Task<HttpResponseMessage>` 结果，该结果描述了从 HTTP 服务器接收到的对异步请求的响应。表 [37-3] 显示了最有用的 `HttpResponseMessage` 属性。

**表 37-3：有用的 `HttpResponseMessage` 属性**

| 名称 | 描述 |
| --- | --- |
| `Content` | 此属性返回服务器返回的内容。 |
| `HttpResponseHeaders` | 此属性返回响应标头。 |
| `StatusCode` | 此属性返回响应状态码。 |
| `IsSuccessStatusCode` | 如果响应状态码在 200 到 299 之间（表示请求成功），则此属性返回 `true`。 |

`List` 组件使用 `DeleteAsync` 方法在用户单击“删除”按钮时请求 Web 服务删除对象。

```
...
public async Task HandleDelete(Person p) {
    if (Http != null) {
        HttpResponseMessage resp =
            await Http.DeleteAsync($"/api/people/{p.PersonId}");
        if (resp.IsSuccessStatusCode) {
            await UpdateData();
        }
    }
}
...
```

当你不需要处理 Web 服务发回的数据时，这些方法很有用，例如在这种情况下，我只检查 DELETE 请求是否成功。请注意，在使用 `HttpClient` 服务时，我只指定了请求 URL 的路径，因为 Web 服务使用与应用程序相同的方案、主机和端口。

对于 Web 服务返回数据的操作，表 [37-4] 中描述的 `HttpClient` 类的扩展方法更有用。这些方法将数据序列化为 JSON，以便发送到服务器，并将 JSON 响应解析为 C# 对象。对于不返回结果的请求，可以省略泛型类型参数。

**表 37-4：`HttpClient` 扩展方法**

| 名称 | 描述 |
| --- | --- |
| `GetFromJsonAsync<T>(url)` | 此方法发送 HTTP GET 请求并将响应解析为类型 `T`。 |
| `PostJsonAsync<T>(url, data)` | 此方法发送 HTTP POST 请求，其中包含类型为 `T` 的序列化数据值。 |
| `PutJsonAsync<T>(url, data)` | 此方法发送 HTTP PUT 请求，其中包含类型为 `T` 的序列化数据值。 |

`List` 组件使用 `GetFromJsonAsync<T>` 方法从 Web 服务请求数据。

```csharp
...
private async Task UpdateData() {
    if (Http != null) {
        People = await Http.GetFromJsonAsync<Person[]>("/api/people")
            ?? Array.Empty<Person>();
    }
}
...
```

将泛型类型参数设置为 `Person[]` 会告诉 `HttpClient` 将响应解析为 `Person` 对象的数组。

> **注意**：`HttpClient` 类不存在任何作用域或生命周期问题，并且仅在调用表 [37-2] 或表 [37-4] 中描述的方法之一时发送请求。然而，需要考虑何时请求新数据。在此示例中，我在删除对象后重新查询 Web 服务，而不是简单地从组件初始化时请求的数据中移除该对象。这可能不适用于所有应用程序，因为它会反映其他用户对数据库所做的任何更改。

### 创建布局

用于创建 Blazor WebAssembly 项目的模板包含一个布局，该布局为占位符内容提供了导航功能。我不需要这些导航功能，所以第一步是创建一个新的布局。向 `BlazorWebAssembly` 项目的 `Shared` 文件夹添加一个名为 `EmptyLayout.razor` 的 Razor 组件，其内容如清单 [37-14] 所示。

```razor
@inherits LayoutComponentBase

@Body
```

**清单 37-14：BlazorWebAssembly 项目 Shared 文件夹中的 `EmptyLayout.razor` 文件**

我可以像第 36 章那样，使用 `@layout` 表达式应用新布局，但我打算通过更改路由配置将此布局设为默认布局。该配置定义在 `BlazorWebAssembly` 项目的 `App.razor` 文件中，如代码清单 37-15 所示。

```
抱歉，此地址没有内容。
```

**代码清单 37-15** 在 `BlazorWebAssembly` 项目的 `App.razor` 文件中应用布局

第 35 章描述了 `Router`、`RouteView`、`Found` 和 `NotFound` 组件。

## 定义 CSS 样式

模板为 Blazor WebAssembly 项目创建了其自带的 Bootstrap CSS 框架副本，并附带了一个额外的样式表，该样式表整合了配置 Blazor WebAssembly 错误和验证元素以及管理应用程序布局所需的样式。按照代码清单 37-16 所示，替换 HTML 文件中的 `link` 元素，并将样式直接应用于 `error` 元素。这样做的效果是移除 Microsoft 布局使用的样式，转而使用已添加到 Advanced 项目中的 Bootstrap CSS 样式表。

```
-->
加载中...
发生未处理的错误。
重新加载
❌
```

**代码清单 37-16** 修改 `BlazorWebAssembly` 项目中 `wwwroot` 文件夹内的 `index.html` 文件

要查看新组件，请重启 ASP.NET Core 并请求 `http://localhost:5000/webassembly/forms`，这将产生如图 37-4 所示的响应。

![img/338050_9_En_37_Fig4_HTML.png](img/338050_9_En_37_Fig4_HTML.png)

**图 37-4** 一个 Blazor WebAssembly 组件

Blazor WebAssembly 组件遵循标准的 Blazor 生命周期，该组件会显示从 Web 服务接收到的数据。

## 完成 Blazor WebAssembly 表单应用程序

目前只有 `List` 组件显示的“删除”按钮可以工作。在接下来的章节中，我将通过创建其他组件来完成 Blazor WebAssembly 表单应用程序。

### 创建 Details 组件

在 `BlazorWebAssembly` 项目的 `Pages` 文件夹中添加一个名为 `Details.razor` 的 Razor 组件，其内容如代码清单 37-17 所示。

```razor
@page "/forms/details/{id:long}"
详细信息 (WebAssembly)

ID

名字

姓氏

部门

地点

编辑
返回

@code {
[Inject]
public NavigationManager? NavManager { get; set; }
[Inject]
public HttpClient? Http { get; set; }
[Parameter]
public long Id { get; set; }
public Person PersonData { get; set; } = new Person();
protected async override Task OnParametersSetAsync() {
if (Http != null) {
PersonData = await Http.GetFromJsonAsync($"/api/people/{Id}")
?? new();
}
}
public string EditUrl => $"forms/edit/{Id}";
}
```

**代码清单 37-17** `BlazorWebAssembly` 项目中 `Pages` 文件夹内 `Details.razor` 文件的内容

`Details` 组件与其 Blazor Server 对应组件相比只有两个不同之处，遵循了 `List` 组件建立的模式：数据通过 `HttpClient` 服务获取，导航目标使用相对 URL 表示。在所有其他方面，例如从路由数据获取参数，Blazor WebAssembly 的工作方式与 Blazor Server 完全相同。

### 创建 Editor 组件

为了完成表单应用程序，在 `BlazorWebAssembly` 项目的 `Pages` 文件夹中添加一个名为 `Editor.razor` 的 Razor 组件，其内容如代码清单 37-18 所示。

# 37. Blazor WebAssembly

```razor
@page "/forms/edit/{id:long}"
@page "/forms/create"

@模式 (WebAssembly)

@if (模式 == "编辑") {

ID

}

名字
 PersonData.Firstname)" />

姓氏
 PersonData.Surname)" />

部门
 PersonData.DepartmentId)" />

选择部门
@foreach (var kvp in Departments) {
@kvp.Key
}

地点
 PersonData.LocationId)" />

选择地点
@foreach (var kvp in Locations) {
@kvp.Key
}

保存
返回

@code {
[Inject]
public HttpClient? Http { get; set; }
[Inject]
public NavigationManager? NavManager { get; set; }
[Parameter]
public long Id { get; set; }
public Person PersonData { get; set; } = new Person();
public IDictionary Departments { get; set; }
= new Dictionary();
public IDictionary Locations { get; set; }
= new Dictionary();
protected async override Task OnParametersSetAsync() {
if (Http != null) {
if (模式 == "编辑") {
PersonData = await Http.GetFromJsonAsync($"/api/people/{Id}")
?? new();
}
var depts = await Http.GetFromJsonAsync("/api/departments");
Departments = (depts ?? Array.Empty())
.ToDictionary(d => d.Name, d => d.Departmentid);
var locs = await Http.GetFromJsonAsync("/api/locations");
Locations = (locs ?? Array.Empty())
.ToDictionary(l => $"{l.City}, {l.State}", l => l.LocationId);
}
}
public string Theme => Id == 0 ? "primary" : "warning";
public string Mode => Id == 0 ? "创建" : "编辑";
public async Task HandleValidSubmit()  {
if (Http != null) {
if (模式 == "创建") {
await Http.PostAsJsonAsync("/api/people", PersonData);
} else {
await Http.PutAsJsonAsync("/api/people", PersonData);
}
NavManager?.NavigateTo("forms");
}
}
}
```

**代码清单 37-18** `BlazorWebAssembly`项目中`Pages`文件夹内`Editor.razor`文件的内容

该组件使用了第 36 章描述的 Blazor 表单功能，但使用 HTTP 请求向本章开头创建的 Web 服务读写数据。`GetFromJsonAsync<T>`方法用于从 Web 服务读取数据，而`PostAsJsonAsync`和`PutAsJsonAsync`方法用于在用户提交表单时发送 POST 或 PUT 请求。

请注意，我没有使用在第 36 章中创建的自定义`select`组件或验证组件。在项目之间共享组件——尤其是在开发开始后才引入 Blazor WebAssembly 时——会有些棘手。我期望这个过程在未来的版本中会有所改进，但就本章而言，我暂时没有使用这些功能。因此，`select`元素在选择值时不会触发验证，提交按钮不会自动禁用，并且对部门和地点的组合也没有限制。

重启 ASP.NET Core 并请求`http://localhost:5000/webassembly/forms`，您将看到 Blazor WebAssembly 版本的表单应用程序。点击表格中第一个项目的“详细信息”按钮，您将看到所选对象的字段。点击“编辑”按钮，您将看到一个可编辑的表单。进行更改后点击“保存”按钮，更改将被发送到 Web 服务并显示在数据表中，如图 37-5 所示。

![图 37-5 完成的 Blazor WebAssembly 表单应用程序](img/338050_9_En_37_Fig5_HTML.png)

**图 37-5** 完成的 Blazor WebAssembly 表单应用程序

## 总结

在本章中，我介绍了 Blazor WebAssembly，向您展示了如何将其添加到项目中，并演示了它与前面章节中描述的 Blazor Server 的相似之处（尽管并非完全相同）。在下一章中，我将解释如何使用 ASP.NET Core Identity 来保护应用程序。

## 38. 使用 ASP.NET Core Identity

ASP.NET Core Identity 是微软提供的一个 API，用于在 ASP.NET Core 应用程序中管理用户，并支持将身份验证和授权集成到请求管道中。ASP.NET Core Identity 是一个工具包，您可以使用它来创建应用程序所需的授权和身份验证功能。对于双因素身份验证、联合身份验证、单点登录和账户自助服务等功能，有无穷无尽的集成选项。有些选项仅在大型企业环境中或使用云托管用户管理时才有用。

ASP.NET Core Identity 已发展成独立的框架，其内容庞大，无法在本书中详尽阐述。因此，我重点关注 Identity API 中与 Web 应用程序开发相交的部分，这与我对 Entity Framework Core 的处理方式类似。在本章中，我将演示如何将 ASP.NET Core Identity 添加到项目中，并解释如何使用 ASP.NET Core Identity API 来创建执行基本用户和角色管理的工具。在第 39 章中，我将展示如何使用 ASP.NET Core Identity 来验证用户身份并执行授权。表 38-1 展示了 ASP.NET Core Identity 的上下文背景。

**表 38-1** ASP.NET Core Identity 的上下文背景

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | ASP.NET Core Identity 是一个用于管理用户的 API。 |
| 它为什么有用？ | 大多数应用程序都有一些不应向所有用户开放的功能。ASP.NET Core Identity 提供了允许用户验证自身身份并访问受限功能的功能。 |
| 如何使用？ | ASP.NET Core Identity 作为包添加到项目中，并使用 Entity Framework Core 将其数据存储在数据库中。用户管理通过定义良好的 API 执行，其功能作为特性应用，如第 39 章所述。 |
| 是否有陷阱或限制？ | ASP.NET Core Identity 很复杂，支持多种身份验证、授权和管理模型。理解所有选项可能很困难，且文档可能不够详尽。 |
| 是否有替代方案？ | 如果项目需要限制对功能的访问，则没有比 ASP.NET Core Identity 更合理的替代方案。 |

表 38-2 总结了本章内容。

**表 38-2** 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 为 Identity 准备应用程序 | 创建上下文类并使用它来准备应用于数据库的迁移。 | 4–7 |
| 管理用户账户 | 使用 `UserManager<T>` 类。 | 8–12, 15, 16 |
| 设置用户名和密码策略 | 使用选项模式配置 Identity。 | 13, 14 |
| 管理角色 | 使用 `RoleManager<T>` 类管理角色，并使用 `UserManager<T>` 类将用户分配到角色。 | 17–20 |

### 本章准备

本章使用第 37 章中的 Advanced、DataModel 和 BlazorWebAssembly 项目。如果你使用的是 Visual Studio，请打开上一章创建的 `Advanced.sln` 文件以打开所有三个项目。如果你使用的是 Visual Studio Code，请打开包含这三个项目的文件夹。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

打开一个新的 PowerShell 命令提示符，导航到包含 `Advanced.csproj` 文件的文件夹，并运行清单 38-1 中所示的命令以删除数据库。

```
dotnet ef database drop --force
```

清单 38-1 删除数据库

使用 PowerShell 命令提示符运行清单 38-2 中所示的命令。

```
dotnet run
```

清单 38-2 运行示例应用程序

使用浏览器请求 `http://localhost:5000`，将产生如图 38-1 所示的响应。

![](img/338050_9_En_38_Fig1_HTML.png)

`图 38-1` 运行示例应用程序

## 为 ASP.NET Core Identity 准备项目

设置 ASP.NET Core Identity 的过程需要向项目添加一个包、配置应用程序并准备数据库。首先，在 `Advanced` 项目文件夹中使用 PowerShell 命令提示符运行清单 38-3 中所示的命令，该命令将安装 ASP.NET Core Identity 包。如果你使用的是 Visual Studio，可以通过选择“项目”➤“管理 NuGet 包”来安装该包。

```
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 6.0.0
```

清单 38-3 安装 ASP.NET Core Identity 包

### 准备 ASP.NET Core Identity 数据库

ASP.NET Identity 需要一个数据库，该数据库通过 Entity Framework Core 进行管理。为了创建将提供对 Identity 数据访问的 Entity Framework Core 上下文类，请在 `Advanced/Models` 文件夹中添加一个名为 `IdentityContext.cs` 的类文件，其代码如清单 38-4 所示。

```
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
namespace Advanced.Models {
public class IdentityContext: IdentityDbContext {
public IdentityContext(DbContextOptions options)
: base(options) { }
}
}
```

清单 38-4 `Advanced` 项目的 `Models` 文件夹中 `IdentityContext.cs` 文件的内容

ASP.NET Core Identity 包包含 `IdentityDbContext<T>` 类，该类用于创建 Entity Framework Core 上下文类。泛型类型参数 `T` 用于指定将在数据库中表示用户的类。你可以创建自定义用户类，但我使用了名为 `IdentityUser` 的基本类，它提供了核心 Identity 功能。

**注意**

如果清单 38-4 中使用的类让你感到困惑，请不要担心。如果你不熟悉 Entity Framework Core，我建议你将该类视为一个黑盒。一旦为 ASP.NET Core Identity 设置了构建块，就很少需要更改，你可以将本章中的文件复制到你自己的项目中。

#### 配置数据库连接字符串

需要一个连接字符串来告诉 ASP.NET Core Identity 将其数据存储在哪里。在清单 38-5 中，我在 `appsettings.json` 文件中添加了一个连接字符串，与用于应用程序数据的连接字符串并列。

```
{
"Logging": {
"LogLevel": {
"Default": "Information",
"Microsoft.AspNetCore": "Warning",
"Microsoft.EntityFrameworkCore": "Information"
}
},
"AllowedHosts": "*",
"ConnectionStrings": {
"PeopleConnection": "Server=(localdb)\\MSSQLLocalDB;Database=People;MultipleActiveResultSets=True",
"IdentityConnection": "Server=(localdb)\\MSSQLLocalDB;Database=Identity;MultipleActiveResultSets=True"
}
}
```

清单 38-5 在 `Advanced` 项目的 `appsettings.json` 文件中添加连接字符串

该连接字符串指定了一个名为 `Identity` 的 LocalDB 数据库。

**注意**

由于打印页面宽度限制，无法对连接字符串进行合理的格式化，它必须出现在一个不间断的单行中。当你将连接字符串添加到自己的项目时，请确保它位于单行上。

#### 配置应用程序

下一步是配置 ASP.NET Core，以便将 Identity 数据库上下文设置为服务，如清单 38-6 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using Advanced.Models;
using Microsoft.AspNetCore.Identity;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext<DataContext>(opts => {
    opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
    opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddSingleton<Advanced.Models.IdentityContext>();
builder.Services.AddDbContext<IdentityContext>(opts =>
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:IdentityConnection"]));
builder.Services.AddIdentity<IdentityUser, IdentityRole>()
    .AddEntityFrameworkStores<IdentityContext>();

var app = builder.Build();
app.UseStaticFiles();
app.MapControllers();
app.MapControllerRoute("controllers",
    "controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");
app.UseBlazorFrameworkFiles("/webassembly");
app.MapFallbackToFile("/webassembly/{*path:nonfile}", "/webassembly/index.html");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);
app.Run();
```

列表 38-6 在 `Advanced` 项目的 `Program.cs` 文件中配置 Identity

### 创建并应用 Identity 数据库迁移

剩下的步骤是创建 Entity Framework Core 数据库迁移并应用它以创建数据库。打开一个新的 PowerShell 窗口，导航到 `Advanced` 项目文件夹，然后运行列表 38-7 中所示的命令。

```
# 38.7 创建并应用数据库迁移

```
dotnet ef migrations add --context IdentityContext Initial
dotnet ef database update --context IdentityContext
```

正如我在前面的章节中解释的，Entity Framework Core 通过一个名为`迁移`的功能来管理数据库架构的更改。现在项目中有了两个数据库上下文类，Entity Framework Core 工具需要 `--context` 参数来确定正在使用哪个上下文类。列表 38-7 中的命令创建了一个包含 ASP.NET Core Identity 架构的迁移，并将其应用到数据库。

## 重置 ASP.NET Core Identity 数据库

如果需要重置数据库，请在 `Advanced` 文件夹中运行 `dotnet ef database drop --force --context IdentityContext` 命令，然后运行 `dotnet ef database update --context IdentityContext` 命令。这将删除现有数据库并创建一个新的空数据库作为替代。请勿在生产系统上使用这些命令，因为您将删除用户凭据。如果需要重置主数据库，则运行 `dotnet ef database drop --force --context DataContext` 命令，然后运行 `dotnet ef database update --context DataContext` 命令。

## 创建用户管理工具

在本节中，我将创建通过 ASP.NET Core Identity 管理用户的工具。用户通过 `UserManager<T>` 类进行管理，其中 `T` 是用于在数据库中表示用户的类。在创建 Entity Framework Core 上下文类时，我指定了 `IdentityUser` 作为在数据库中表示用户的类。这是 ASP.NET Core Identity 提供的内置类，它提供了大多数应用程序所需的核心功能。表 38-3 描述了最有用的 `IdentityUser` 属性。（`IdentityUser` 类还定义了其他属性，但这里列出的是大多数应用程序所需的，也是我在本书中使用的属性。）

**表 38-3** 有用的 `IdentityUser` 属性

| 名称 | 描述 |
| --- | --- |
| `Id` | 此属性包含用户的唯一 ID。 |
| `UserName` | 此属性返回用户的用户名。 |
| `Email` | 此属性包含用户的电子邮件地址。 |

### 搭建 Identity 管理工具

Microsoft 提供了一个工具，可以生成一组用于用户管理的 Razor Pages。该工具从模板向项目添加通用内容（称为*脚手架*），然后您可以根据应用程序对其进行定制。我不喜欢脚手架或模板，这次也不例外。Microsoft Identity 模板经过深思熟虑，但它们的用途有限，因为它们侧重于自我管理，允许用户无需管理员干预即可创建帐户、更改密码等。您可以调整模板以限制用户执行的任务范围，但功能背后的前提保持不变。

如果您正在编写用户自行管理凭据类型的应用程序，那么脚手架选项可能值得考虑，详情请参见 [`docs.microsoft.com/en-us/aspnet/core/security/authentication/scaffold-identity`](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/scaffold-identity)。对于所有其他方法，应使用 ASP.NET Core Identity 提供的用户管理 API。

表 38-4 描述了我在本节中用于管理用户的 `UserManager<T>` 成员。

**表 38-4** 有用的 `UserManager<T>` 成员

| 名称 | 描述 |
| --- | --- |
| `Users` | 此属性返回一个序列，其中包含存储在数据库中的用户。 |
| `FindByIdAsync(id)` | 此方法查询数据库中具有指定 ID 的用户对象。 |
| `CreateAsync(user, password)` | 此方法使用指定的密码将新用户存储到数据库中。 |
| `UpdateAsync(user)` | 此方法修改数据库中现有的用户。 |
| `DeleteAsync(user)` | 此方法从数据库中删除指定的用户。 |

### 准备用户管理工具

为了准备创建管理工具，请将列表 38-8 中所示的表达式添加到 `Advanced` 项目的 `Pages` 文件夹中的 `_ViewImports.cshtml` 文件中。

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@using Advanced.Models
@using Microsoft.AspNetCore.Mvc.RazorPages
@using Microsoft.EntityFrameworkCore
@using System.ComponentModel.DataAnnotations
@using Microsoft.AspNetCore.Identity
@using Advanced.Pages
```

**列表 38-8** 在 `Advanced` 项目的 `Pages` 文件夹中的 `_ViewImports.cshtml` 文件中添加表达式

接下来，在 `Advanced` 项目中创建 `Pages/Users` 文件夹，并向其中添加一个名为 `_Layout.cshtml` 的 Razor 布局文件，内容如列表 38-9 所示。

```
<!DOCTYPE html>
<html>
<head>
    <title>Identity</title>
</head>
<body>
    <h1>用户管理</h1>
    @RenderBody()
</body>
</html>
```

**列表 38-9** `Advanced` 项目中 `Pages/Users` 文件夹中的 `_Layout.cshtml` 文件

将一个名为 `AdminPageModel.cs` 的类文件添加到 `Pages` 文件夹，并使用它来定义列表 38-10 中所示的类。

```
using Microsoft.AspNetCore.Mvc.RazorPages;

namespace Advanced.Pages {
    public class AdminPageModel: PageModel {
    }
}
```

**列表 38-10** `Pages` 文件夹中的 `AdminPageModel.cs` 文件

此类将作为本节中定义的页面模型类的基类。正如您将在第 39 章中看到的，在保护应用程序安全时，一个通用的基类非常有用。

### 枚举用户帐户

尽管数据库当前为空，但我将首先创建一个用于枚举用户帐户的 Razor Page。将名为 `List.cshtml` 的 Razor Page 添加到 `Advanced` 项目的 `Pages/Users` 文件夹中，内容如列表 38-11 所示。

```
@page
@model ListModel

<h2>ID</h2>
<h2>名称</h2>
<h2>电子邮件</h2>

@if (Model.Users.Count() == 0) {
    <p>没有用户帐户</p>
} else {
    foreach (IdentityUser user in Model.Users) {
        <div>
            <span>@user.Id</span>
            <span>@user.UserName</span>
            <span>@user.Email</span>
            <a href="#">编辑</a>
            <a href="#">删除</a>
        </div>
    }
}
```