# 此示例中的初始区域设置为 `en-US`。当切换至 `en-GB` 时，月份和日期的显示顺序会发生变化。当切换至 `en-FR` 时，月份的缩写形式会发生变化。

## 让浏览器格式化日期

请注意，无论选择何种区域设置，清单 33-20 中第三个 `input` 元素显示的值都不会改变。该 `input` 元素既没有表 33-7 中描述的任何属性，但其 `type` 属性被设置为 `date`，如下所示：

```
...
...
```

当将 `type` 属性设置为 `date`、`datetime-local`、`month` 或 `time` 时，不应指定区域性（culture）或格式字符串，因为 Blazor 会自动将日期值格式化为区域性中立的格式，浏览器会将其转换为用户所在区域设置的格式。图 33-11 展示了日期在 `en-US` 区域设置下的格式，但用户将看到以其本地惯例表示的日期。

## 使用类文件定义组件

如果你不喜欢 Razor 组件所支持的代码与标记混合的方式，你可以使用 C# 类文件来定义组件的部分或全部内容。

### 使用代码隐藏类

Razor 组件的 `@code` 部分可以在一个单独的类文件中定义，这类文件被称为*代码隐藏类*或*代码隐藏文件*。Razor 组件的代码隐藏类被定义为 `partial` 类，其名称与它们提供代码的组件名称相同。

在 `Blazor` 文件夹中添加一个名为 `Split.razor` 的 Razor 组件，其内容如清单 33-21 所示。

```
@foreach (string name in Names) {
@name
}

清单 33-21
Blazor 文件夹中 Split.razor 文件的内容
```

该文件仅包含 HTML 内容和 Razor 表达式，并渲染一个它期望通过 `Names` 属性接收的名称列表。为了给该组件提供代码，请在 `Blazor` 文件夹中添加一个名为 `Split.razor.cs` 的类文件，并使用它来定义如清单 33-22 所示的 partial 类。

```
using Advanced.Models;
using Microsoft.AspNetCore.Components;
namespace Advanced.Blazor {
public partial class Split {
[Inject]
public DataContext? Context { get; set; }
public IEnumerable Names =>
Context?.People.Select(p => p.Firstname)
?? Enumerable.Empty();
}
}
清单 33-22
Blazor 文件夹中 Split.razor.cs 文件的内容
```

partial 类必须与其 Razor 组件定义在同一个命名空间中，并且具有相同的名称。在本例中，这意味着命名空间是 `Advanced.Blazor`，类名是 `Split`。代码隐藏类不定义构造函数，而是使用 `Inject` 属性来接收服务。清单 33-23 应用了这个新组件。

```
@page "/pages/blazor"
代码隐藏

清单 33-23
在 Pages 文件夹的 Blazor.cshtml 文件中应用新组件
```

重启 ASP.NET Core 并请求 `http://localhost:5000/pages/blazor`，你将看到如图 33-14 所示的响应。

![](img/338050_9_En_33_Fig14_HTML.jpg)

**图 33-14**  
使用代码隐藏类定义 Razor 组件

### 定义 Razor 组件类

Razor 组件可以完全在类文件中定义，尽管这可能不如使用 Razor 表达式那样富有表现力。在 `Blazor` 文件夹中添加一个名为 `CodeOnly.cs` 的类文件，并使用它来定义如清单 33-24 所示的类。

```
using Advanced.Models;
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Rendering;
using Microsoft.AspNetCore.Components.Web;
namespace Advanced.Blazor {
public class CodeOnly : ComponentBase {
[Inject]
public DataContext? Context { get; set; }
public IEnumerable Names => Context?.People.Select(p => p.Firstname)
?? Enumerable.Empty();
public bool Ascending { get; set; } = false;
protected override void BuildRenderTree(RenderTreeBuilder builder) {
IEnumerable data = Ascending
? Names.OrderBy(n => n) : Names.OrderByDescending(n => n);
builder.OpenElement(1, "button");
builder.AddAttribute(2, "class", "btn btn-primary mb-2");
builder.AddAttribute(3, "onclick",
EventCallback.Factory.Create(this,
() => Ascending = !Ascending));
builder.AddContent(4, new MarkupString("Toggle"));
builder.CloseElement();
builder.OpenElement(5, "ul");
builder.AddAttribute(6, "class", "list-group");
foreach (string name in data) {
builder.OpenElement(7, "li");
builder.AddAttribute(8, "class", "list-group-item");
builder.AddContent(9, new MarkupString(name));
builder.CloseElement();
}
builder.CloseElement();
}
}
}
清单 33-24
Blazor 文件夹中 CodeOnly.cs 文件的内容
```

组件的基类是 `ComponentBase`。通常以带注释的 HTML 元素形式表达的内容，通过重写 `BuildRenderTree` 方法并使用 `RenderTreeBuilder` 参数来创建。创建内容可能比较繁琐，因为每个元素都是通过多个代码语句创建和配置的，并且每个语句必须有一个序列号，编译器使用该序列号来匹配代码和内容。`OpenElement` 方法开始一个新元素，该元素使用 `AddAttribute` 和 `AddContent` 方法进行配置，然后通过 `CloseElement` 方法完成。常规 Razor 组件中所有可用的功能都可用，包括事件和绑定，这些功能通过向元素添加属性来设置，就像它们在 `.razor` 文件中字面定义一样。清单 33-24 中的组件显示一个排序后的名称列表，当点击 `button` 元素时，排序方向会改变。清单 33-25 应用了该组件，以便将其显示给用户。

```
@page "/pages/blazor"
仅类

清单 33-25
在 Pages 文件夹的 Blazor.cshtml 文件中应用新组件
```

重启 ASP.NET Core 并请求 `http://localhost:5000/pages/blazor` 以查看基于类的 Razor 组件生成的内容。当你点击按钮时，列表中名称的排序方向会改变，如图 33-15 所示。

![](img/338050_9_En_33_Fig15_HTML.png)

**图 33-15**  
完全在代码中定义组件

## 总结

在本章中，我介绍了 Blazor Server，解释了它解决的问题，并描述了它带来的优点和缺点。我向你展示了如何配置 ASP.NET Core 应用程序以启用 Blazor Server，并展示了使用 Razor 组件（即 Blazor 构建块）时可用的基本功能。在下一章中，我将继续描述 Blazor 提供的功能。

