# 术语澄清与 Razor 组件详解

存在一个术语冲突：技术本身称为 *Blazor*，但关键的构建块被称为 *Razor 组件*。Razor 组件定义在扩展名为`.razor`的文件中，且文件名必须以大写字母开头。组件可以定义在任何位置，但通常将它们分组存放以保持项目结构清晰。在`Advanced`文件夹中创建一个`Blazor`文件夹，并向其中添加一个名为`PeopleList.razor`的 Razor 组件，其内容如清单 33-7 所示。

```
@* PeopleList.razor *@
<table class="table table-sm table-bordered table-striped">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Dept</th>
            <th>Location</th>
        </tr>
    </thead>
    <tbody>
        @foreach (Person p in People ?? Enumerable.Empty<Person>())
        {
            <tr>
                <td>@p?.PersonId</td>
                <td>@p?.Surname, @p?.Firstname</td>
                <td>@p?.Department?.Name</td>
                <td>@p?.Location?.City, @p?.Location?.State</td>
            </tr>
        }
    </tbody>
</table>

<select @bind="SelectedCity">
    <option value="">Select City</option>
    @foreach (string city in Cities ?? Enumerable.Empty<string>())
    {
        <option value="@city">@city</option>
    }
</select>

@code {
    [Inject]
    public DataContext? Context { get; set; }
    public IEnumerable<Person>? People =>
        Context?.People.Include(p => p.Department).Include(p => p.Location);
    public IEnumerable<string>? Cities => Context?.Locations.Select(l => l.City);
    public string SelectedCity { get; set; } = string.Empty;
    public string GetClass(string? city) =>
        SelectedCity == city ? "bg-info text-white" : "";
}
```

*清单 33-7：Blazor 文件夹中 PeopleList.razor 文件的内容*

Razor 组件与 Razor 页面类似。视图部分依赖于你在前几章中见过的 Razor 特性，使用`@`表达式将数据值插入到组件的 HTML 中，或为序列中的对象生成元素，如下所示：

```
...
@foreach (string city in Cities ?? Enumerable.Empty<string>())
{
    <option value="@city">@city</option>
}
...
```

这个`@foreach`表达式为`Cities`序列中的每个值生成`option`元素，与第 32 章中控制器视图和 Razor 页面中的等效表达式完全相同。

尽管 Razor 组件看起来熟悉，但存在一些重要差异。首先，没有页面模型类，也没有`@model`表达式。支持组件 HTML 的属性和方法直接在`@code`表达式中定义，这相当于 Razor 页面中的`@functions`表达式。例如，为了定义将为视图部分提供`Person`对象的属性，我只需在`@code`部分中定义一个`People`属性，如下所示：

```
...
public IEnumerable<Person>? People =>
    Context?.People.Include(p => p.Department).Include(p => p.Location);
...
```

并且，由于没有页面模型类，因此也没有构造函数来声明服务依赖项。相反，依赖注入会设置那些已使用`Inject`属性修饰的属性的值，如下所示：

```
...
[Inject]
public DataContext? Context { get; set; }
...
```

最显著的区别是在`select`元素上使用了一个特殊属性。

```
<select @bind="SelectedCity">
    ...
    <option value="">Select City</option>
    ...
</select>
```

这个 Blazor 属性在`select`元素的值与`@code`部分中定义的`SelectedCity`属性之间创建了一个数据绑定。我将在“使用数据绑定”部分更详细地描述数据绑定，但目前，只需知道当用户更改`select`元素的值时，`SelectedCity`的值将被更新即可。

## 使用 Razor 组件

Razor 组件作为 Razor 页面或控制器视图的一部分交付给浏览器。清单 33-8 展示了如何在控制器视图中使用 Razor 组件。

```
@* Index.cshtml *@
@model PeopleListViewModel
<component type="typeof(Advanced.Blazor.PeopleList)" render-mode="ServerPrerendered" />
```

*清单 33-8：在 Views/Home 文件夹的 Index.cshtml 文件中使用 Razor 组件*

Razor 组件通过`component`元素应用，该元素有一个对应的标签帮助器。`component`元素使用`type`和`render-mode`属性进行配置。`type`属性用于指定 Razor 组件。Razor 组件像控制器视图和 Razor 页面一样被编译成类。`PeopleList`组件定义在 Advanced 项目的`Blazor`文件夹中，因此其类型将是`Advanced.Blazor.PeopleList`，如下所示：

```
<component type="typeof(Advanced.Blazor.PeopleList)" render-mode="ServerPrerendered" />
```

`render-mode`属性用于选择组件生成内容的方式，它使用`RenderMode`枚举中的一个值，该枚举在表 33-3 中描述。

*表 33-3：RenderMode 值*

| 名称 | 描述 |
| --- | --- |
| `Static` | Razor 组件将其视图部分渲染为静态 HTML，不提供客户端支持。 |
| `Server` | HTML 文档随组件的占位符一起发送到浏览器。组件显示的 HTML 通过持久 HTTP 连接发送到浏览器并显示给用户。 |
| `ServerPrerendered` | 组件的视图部分包含在 HTML 中并立即显示给用户。HTML 内容随后通过持久 HTTP 连接再次发送。 |

对于大多数应用程序，`Server`选项是一个不错的选择。`ServerPrerendered`选项会在发送给浏览器的 HTML 文档中包含 Razor 组件视图部分的静态渲染版本。这充当占位符内容，以便在加载和执行 JavaScript 代码时，用户不会看到空白的浏览器窗口。一旦建立了持久 HTTP 连接，占位符内容将被删除，并替换为由 Blazor 发送的动态版本。向用户显示静态内容的想法很好，但这可能会造成混淆，因为 HTML 元素并未连接到应用程序的服务器端部分，用户的任何交互要么不起作用，要么在实时内容到达后被丢弃。

要查看 Blazor 的实际效果，请重启 ASP.NET Core，并使用浏览器请求`http://localhost:5000/controllers`。使用 Blazor 时无需提交表单，因为数据绑定会在`select`元素的值更改时立即响应，如图 33-4 所示。（你可能需要重新加载浏览器才能看到 Blazor 组件的实际效果。）

![图 33-4](img/338050_9_En_33_Fig4_HTML.png)

*图 33-4：使用 Razor 组件*

当你使用`select`元素时，你选择的值会通过持久 HTTP 连接发送到 ASP.NET Core 服务器，服务器会更新 Razor 组件的`SelectedCity`属性并重新渲染 HTML 内容。一组更新被发送到 JavaScript 代码，然后更新表格。

Razor 组件也可以在 Razor 页面中使用。在`Pages`文件夹中添加一个名为`Blazor.cshtml`的 Razor 页面，并添加清单 33-9 所示的内容。

```
@* Blazor.cshtml *@
@page "/pages/blazor"
<script>
    window.addEventListener("DOMContentLoaded", () => {
        document.getElementById("markElems").addEventListener("click", () => {
            document.querySelectorAll("td:first-child")
                .forEach(elem => {
                    elem.innerText = `M:${elem.innerText}`
                    elem.classList.add("border", "border-dark");
                });
        });
    });
</script>

<component type="typeof(Advanced.Blazor.PeopleList)" render-mode="ServerPrerendered" />
<button id="markElems" class="btn btn-primary">Mark Elements</button>
```

*清单 33-9：Pages 文件夹中 Blazor.cshtml 文件的内容*

清单 33-9 中的 Razor 页面包含额外的 JavaScript 代码，这有助于演示只发送更改，而不是发送一个全新的 HTML 表格。重启 ASP.NET Core 并请求`http://localhost:5000/pages/blazor`。点击“Mark Elements”按钮，ID 列中的单元格将更改为显示不同的内容并添加边框。现在使用`select`元素选择一个不同的城市，你将看到表格中的元素被修改而不会被删除，如图 33-5 所示。

![图 33-5](img/338050_9_En_33_Fig5_HTML.png)

*图 33-5：使用 Razor 组件时的元素更新*