# 路由配置与分页标签助手

没有人愿意看到或使用像`/?category=Soccer`这样丑陋的 URL。为了解决这个问题，我将修改`Program.cs`文件中`Configure`方法的路由配置，创建一组更有用的 URL，如代码清单 8-3 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using SportsStore.Models;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext(opts => {
opts.UseSqlServer(
builder.Configuration["ConnectionStrings:SportsStoreConnection"]);
});
builder.Services.AddScoped();
var app = builder.Build();
app.UseStaticFiles();
app.MapControllerRoute("catpage",
"{category}/Page{productPage:int}",
new { Controller = "Home", action = "Index" });
app.MapControllerRoute("page", "Page{productPage:int}",
new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("category", "{category}",
new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("pagination",
"Products/Page{productPage}",
new { Controller = "Home", action = "Index", productPage = 1 });
app.MapDefaultControllerRoute();
SeedData.EnsurePopulated(app);
app.Run();
```

*代码清单 8-3：在 SportsStore 文件夹的 Program.cs 文件中更改路由方案*

## 表 8-1：路由摘要

表 8-1 描述了这些路由所代表的 URL 方案。我将在第 13 章详细解释路由系统。

| URL | 作用 |
| --- | --- |
| `/` | 列出所有分类的第一页产品 |
| `/Page2` | 列出指定页面（此处为第`2`页），显示所有分类的商品 |
| `/Soccer` | 显示特定分类（此处为`Soccer`分类）的第一页商品 |
| `/Soccer/Page2` | 显示指定分类（此处为`Soccer`）中指定页面（此处为第`2`页）的商品 |

ASP.NET Core 路由系统处理来自客户端的*传入*请求，同时也会生成符合 URL 方案的*传出*URL，这些 URL 可以嵌入到网页中。通过同时使用路由系统处理传入请求和生成传出 URL，我可以确保应用程序中的所有 URL 保持一致。

`IUrlHelper`接口提供了访问 URL 生成功能的途径。我在上一章创建的标签助手中使用了这个接口及其定义的`Action`方法。现在我需要开始生成更复杂的 URL，因此需要一种方法从视图接收额外信息，而无需向标签助手类添加额外属性。幸运的是，标签助手有一个很好的特性，允许将具有公共前缀的属性集中收集到一个集合中，如代码清单 8-4 所示。

### 代码清单 8-4

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.Routing;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;
using SportsStore.Models.ViewModels;
namespace SportsStore.Infrastructure {
[HtmlTargetElement("div", Attributes = "page-model")]
public class PageLinkTagHelper : TagHelper {
private IUrlHelperFactory urlHelperFactory;
public PageLinkTagHelper(IUrlHelperFactory helperFactory) {
urlHelperFactory = helperFactory;
}
[ViewContext]
[HtmlAttributeNotBound]
public ViewContext? ViewContext { get; set; }
public PagingInfo? PageModel { get; set; }
public string? PageAction { get; set; }
[HtmlAttributeName(DictionaryAttributePrefix = "page-url-")]
public Dictionary PageUrlValues { get; set; }
= new Dictionary();
public bool PageClassesEnabled { get; set; } = false;
public string PageClass { get; set; } = String.Empty;
public string PageClassNormal { get; set; } = String.Empty;
public string PageClassSelected { get; set; } = String.Empty;
public override void Process(TagHelperContext context,
TagHelperOutput output) {
if (ViewContext != null && PageModel != null) {
IUrlHelper urlHelper = urlHelperFactory.GetUrlHelper(ViewContext);
TagBuilder result = new TagBuilder("div");
for (int i = 1; i <= PageModel.TotalPages; i++) {
TagBuilder tag = new TagBuilder("a");
PageUrlValues["productPage"] = i;
tag.Attributes["href"] = urlHelper.Action(PageAction,
PageUrlValues);
if (PageClassesEnabled) {
tag.AddCssClass(PageClass);
tag.AddCssClass(i == PageModel.CurrentPage
? PageClassSelected : PageClassNormal);
}
tag.InnerHtml.Append(i.ToString());
result.InnerHtml.AppendHtml(tag);
}
output.Content.AppendHtml(result.InnerHtml);
}
}
}
}
```

*代码清单 8-4：SportsStore/Infrastructure 文件夹中 PageLinkTagHelper.cs 文件中的前缀值*

使用`HtmlAttributeName`属性装饰标签助手属性，可以让我为元素上的属性名称指定前缀，在本例中前缀为`page-url-`。任何名称以此前缀开头的属性的值都会被添加到分配给`PageUrlValues`属性的字典中，然后该字典被传递给`IUrlHelper.Action`方法，用于生成标签助手生成的`a`元素的`href`属性的 URL。

在代码清单 8-5 中，我向由标签助手处理的`div`元素添加了一个新属性，指定了用于生成 URL 的分类。我只向视图添加了一个新属性，但任何具有相同前缀的属性都会被添加到字典中。

### 代码清单 8-5

```html
@model ProductsListViewModel
@foreach (var p in Model?.Products ?? Enumerable.Empty()) {

}

```

*代码清单 8-5：在 SportsStore/Views/Home 文件夹的 Index.cshtml 文件中添加新属性*

我在`page-url-category`表达式中使用了`null`包容运算符，以便可以传递`null`值而不会收到编译器警告。

在此更改之前，为分页链接生成的链接如下所示：

```
http://localhost:5000/Page1
```

如果用户点击这样的页面链接，分类筛选将会丢失，应用程序将显示包含所有分类产品的页面。通过添加从视图模型中获取的当前分类，我生成了如下所示的 URL：

```
http://localhost:5000/Chess/Page1
```

当用户点击此类链接时，当前分类将被传递给`Index`操作方法，并且筛选条件将被保留。要查看此更改的效果，请启动 ASP.NET Core 并请求`http://localhost:5000/Chess`，这将仅显示`Chess`分类中的产品，如图 8-2 所示。

![图 8-2](img/338050_9_En_8_Fig2_HTML.jpg)

*图 8-2：按分类筛选数据*