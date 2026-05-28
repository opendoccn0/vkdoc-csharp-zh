# 34. 使用 Blazor Server，第 2 部分

在本章中，我将继续描述 Blazor Server，重点介绍如何将 Razor 组件组合在一起以创建更复杂的功能。表 34-1 总结了本章内容。

`表 34-1` 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 使用 Blazor 创建复杂功能 | 组合组件以减少重复。 | 3, 4 |
| 配置组件 | 使用 `Parameter` 属性从属性中接收值。 | 5–10 |
| 定义自定义事件和绑定 | 使用 `EventCallbacks` 接收事件的处理程序，并遵循约定创建绑定。 | 11–14 |
| 在组件中显示子内容 | 使用名为 `ChildContent` 的 `RenderFragment`。 | 15, 16 |
| 创建模板 | 使用命名的 `RenderFragment` 属性。 | 17, 25 |
| 广泛分发配置设置 | 使用级联参数。 | 26, 27 |
| 响应连接错误 | 使用连接元素和类。 | 28, 29 |
| 响应未处理的错误 | 使用错误元素和类，或定义错误边界。 | 30–35 |

## 本章准备

本章使用第 33 章的 Advanced 项目。无需进行任何更改即可开始本章内容。

`提示`

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书其他所有章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

打开一个新的 PowerShell 命令提示符，导航到包含 `Advanced.csproj` 文件的文件夹，然后运行清单 34-1 中所示的命令来删除数据库。

```
dotnet ef database drop --force
清单 34-1
删除数据库
```

使用 PowerShell 命令提示符运行清单 34-2 中所示的命令。

```
dotnet run
清单 34-2
运行示例应用程序
```

使用浏览器请求 `http://localhost:5000/controllers`，将显示一个数据项列表。请求 `http://localhost:5000/pages/blazor`，你将看到第 33 章中用于演示数据绑定的组件。图 34-1 显示了这两个响应。

![img/338050_9_En_34_Fig1_HTML.png](img/338050_9_En_34_Fig1_HTML.png)

图 34-1 运行示例应用程序

## 组合组件

Blazor 组件可以组合起来创建更复杂的功能。在接下来的章节中，我将向你展示如何将多个组件一起使用，以及组件之间如何进行通信。首先，在 `Blazor` 文件夹中添加一个名为 `SelectFilter.razor` 的 Razor 组件，其内容如清单 34-3 所示。

```
@Title

选择 @Title
@foreach (string val in Values) {

@val

}

@code {
public IEnumerable Values { get; set; } = Enumerable.Empty();
public string? SelectedValue { get; set; }
public string Title { get; set; } = "Placeholder";
}
清单 34-3
Blazor 文件夹中 SelectFilter.razor 文件的内容
```

该组件渲染一个 `select` 元素，允许用户选择一个城市。在清单 34-4 中，我应用了 `SelectFilter` 组件，替换了原有的 `select` 元素。

```

ID 姓名部门位置

@foreach (Person p in People ?? Enumerable.Empty()) {

@p?.PersonId
@p?.Surname, @p?.Firstname
@p?.Department?.Name
@p?.Location?.City, @p?.Location?.State

}

@code {
[Inject]
public DataContext? Context { get; set; }
public IEnumerable? People =>
Context?.People.Include(p => p.Department).Include(p => p.Location);
public IEnumerable? Cities => Context?.Locations.Select(l => l.City);
public string SelectedCity { get; set; } = string.Empty;
public string GetClass(string? city) =>
SelectedCity == city ? "bg-info text-white" : "";
}
清单 34-4
在 Blazor 文件夹的 PeopleList.razor 文件中应用组件
```

当组件被添加到控制器视图或 Razor 页面渲染的内容中时，会使用 `component` 元素，如第 33 章所示。当组件被添加到另一个组件渲染的内容中时，则使用该组件的名称作为元素。在本例中，我将 `SelectFilter` 组件添加到 `PeopleList` 组件渲染的内容中，这是通过一个 `SelectFilter` 元素实现的。务必注意大小写必须完全匹配。

组合组件时，效果是一个组件将其布局的一部分职责委托给另一个组件。在本例中，我移除了 `PeopleList` 组件用于向用户提供城市选择的 `select` 元素，并将其替换为 `SelectFilter` 组件，该组件将提供相同的功能。这些组件形成了父子关系；`PeopleList` 组件是父组件，`SelectFilter` 组件是子组件。

在一切完全集成之前还需要额外的工作，但你可以通过重启 ASP.NET Core 并请求 `http://localhost:5000/controllers` 来看到添加 `SelectFilter` 元素会显示 `SelectFilter` 组件，这将产生如图 34-2 所示的响应。

![img/338050_9_En_34_Fig2_HTML.jpg](img/338050_9_En_34_Fig2_HTML.jpg)

图 34-2 将一个组件添加到另一个组件渲染的内容中

## 使用属性配置组件

我对 `SelectList` 组件的目标是创建一个通用功能，可以在整个应用程序中使用，每次使用时配置其显示的值。Razor 组件通过添加到应用它们的 HTML 元素上的属性进行配置。分配给 HTML 元素属性的值会赋值给组件的 C# 属性。`Parameter` 属性应用于组件允许配置的 C# 属性，如清单 34-5 所示。

```
@Title

选择 @Title
@foreach (string val in Values) {

@val

}

@code {
[Parameter]
public IEnumerable Values { get; set; } = Enumerable.Empty();
public string? SelectedValue { get; set; }
[Parameter]
public string Title { get; set; } = "Placeholder";
}
清单 34-5
在 Blazor 文件夹的 SelectFilter.razor 文件中声明可配置属性
```

组件可以有选择地决定允许配置哪些属性。在本例中，`Parameter` 属性已应用于 `SelectFilter` 组件定义的两个属性。在清单 34-6 中，我修改了 `PeopleList` 组件用于应用 `SelectFilter` 组件的元素，以添加配置属性。

## 设置和接收批量配置

对于每个需要配置的属性，都会在父组件的 HTML 元素上添加一个同名的属性。属性值可以是固定值，例如分配给 `title` 属性的字符串 `City`，也可以是 Razor 表达式，例如 `@Cities`，它将 `Cities` 属性中的对象序列赋值给 `values` 属性。

**提示**

`EditorRequired` 属性可以与 `Parameter` 属性一起使用，以标记需要值的属性。如果组件在未提供必需属性的情况下使用，将产生警告。

如果存在许多配置设置，为每个属性单独定义接收值的方式容易出错，尤其是当这些值由组件接收并需要传递给子组件或常规 HTML 元素时。在这种情况下，可以指定一个属性来接收未被其他属性匹配的任何属性值，然后将其作为一个集合应用，如清单 34-7 所示。

### 清单 34-7 在 Blazor 文件夹的 SelectFilter.razor 文件中接收批量属性

```razor
@Title

Select @Title
@foreach (string val in Values) {

@val

}

@code {
    [Parameter]
    public IEnumerable<string> Values { get; set; } = Enumerable.Empty<string>();
    public string? SelectedValue { get; set; }
    [Parameter]
    public string Title { get; set; } = "Placeholder";
    [Parameter(CaptureUnmatchedValues = true)]
    public Dictionary<string, object>? Attrs { get; set; }
}
```

将 `Parameter` 属性的 `CaptureUnmatchedValues` 参数设置为 `true`，可将该属性标识为未匹配属性的捕获器。该属性的类型必须为 `Dictionary<string, object>`，以便表示属性名称和值。

类型为 `Dictionary<string, object>` 的属性可以使用 `@attribute` 表达式应用于元素，如下所示：

```html
<SelectFilter Values="@Cities" Title="City" @attributes="Attrs" />
```

这被称为*属性展开*，它允许一次性应用一组属性。清单 34-7 中的更改意味着 `SelectFilter` 组件将接收 `Values` 和 `Title` 属性值，而任何其他属性都将分配给 `Attrs` 属性并传递给 `select` 元素。清单 34-8 添加了一些属性来演示效果。

### 清单 34-8 在 Blazor 文件夹的 PeopleList.razor 文件中添加元素属性

```razor
<table class="table table-striped">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Dept</th>
            <th>Location</th>
        </tr>
    </thead>
    <tbody>
        @foreach (Person p in People ?? Enumerable.Empty<Person>()) {
            <tr class="@GetClass(p?.Location?.City)">
                <td>@p?.PersonId</td>
                <td>@p?.Surname, @p?.Firstname</td>
                <td>@p?.Department?.Name</td>
                <td>@p?.Location?.City, @p?.Location?.State</td>
            </tr>
        }
    </tbody>
</table>

<SelectFilter Values="@Cities" Title="City" class="form-control" />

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

重启 ASP.NET Core 并导航到 `http://localhost:5000/controllers`。传递给 `select` 元素的属性不会影响外观，但如果你右键点击 `select` 元素并从弹出菜单中选择“检查”，你将看到添加到 `PeopleList` 组件中 `SelectFilter` 元素的属性已被添加到 `SelectFilter` 组件渲染的元素上，如下所示：

```html
<select class="form-control">
    <option value="">City</option>
    <option value="New York">New York</option>
    <option value="San Jose">San Jose</option>
    <option value="Chicago">Chicago</option>
</select>
```

## 在控制器视图或 Razor 页面中配置组件

当使用 `component` 元素应用组件时，属性也用于配置组件。在清单 34-9 中，我为 `PeopleList` 组件添加了属性，用于指定应从数据库显示多少项，以及一个将传递给 `SelectFilter` 组件的字符串值。

### 清单 34-9 在 Blazor 文件夹的 PeopleList.razor 文件中添加配置属性

```razor
<table class="table table-striped">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Dept</th>
            <th>Location</th>
        </tr>
    </thead>
    <tbody>
        @foreach (Person p in People ?? Enumerable.Empty<Person>()) {
            <tr class="@GetClass(p?.Location?.City)">
                <td>@p?.PersonId</td>
                <td>@p?.Surname, @p?.Firstname</td>
                <td>@p?.Department?.Name</td>
                <td>@p?.Location?.City, @p?.Location?.State</td>
            </tr>
        }
    </tbody>
</table>

<SelectFilter Values="@Cities" Title="@SelectTitle" />

@code {
    [Inject]
    public DataContext? Context { get; set; }
    public IEnumerable<Person>? People => Context?.People
        .Include(p => p.Department).Include(p => p.Location).Take(ItemCount);
    public IEnumerable<string>? Cities => Context?.Locations.Select(l => l.City);
    public string SelectedCity { get; set; } = string.Empty;
    public string GetClass(string? city) =>
        SelectedCity == city ? "bg-info text-white" : "";
    [Parameter]
    public int ItemCount { get; set; } = 4;
    [Parameter]
    public string? SelectTitle { get; set; }
}
```

C# 属性的值通过向 `component` 元素添加名称以 `param-` 开头、后跟属性名的属性来提供，如清单 34-10 所示。

### 清单 34-10 在 Views/Home 文件夹的 Index.cshtml 文件中添加配置属性

```html
@model PeopleListViewModel
<div class="m-2">
    <component type="typeof(PeopleList)" render-mode="ServerPrerendered"
               param-itemcount="4" param-selecttitle="@("City")" />
</div>
```

`param-itemcount` 属性为 `ItemCount` 属性提供值，`param-selecttitle` 属性为 `SelectTitle` 属性提供值。

使用 `component` 元素时，可以解析为数值或 `bool` 值的属性值被视为字面值，而不是 Razor 表达式，这就是为什么我可以将 `ItemCount` 属性的值指定为 `4`。其他值则被视为 Razor 表达式，即使它们没有以 `@` 为前缀。这种特殊性意味着，由于我想将 `SelectTitle` 属性的值指定为字面字符串，我需要一个 Razor 表达式，如下所示：

```html
param-selecttitle="@("City")"
```

要查看配置属性的效果，请重启 ASP.NET Core 并请求`http://localhost:5000/controllers`，这将产生如图 34-3 所示的响应。

![](img/338050_9_En_34_Fig3_HTML.jpg)

Figure 34-3

Configuring components with attributes

## 创建自定义事件和绑定

`SelectFilter`组件从其父组件接收数据值，但无法指示用户何时进行了选择。为此，我需要创建一个自定义事件，父组件可以为其注册处理程序方法，就像为常规 HTML 元素的事件注册一样。清单 34-11为`SelectFilter`组件添加了一个自定义事件。

```
@Title

Select @Title
@foreach (string val in Values) {

@val

}

@code {
[Parameter]
public IEnumerable Values { get; set; } = Enumerable.Empty();
public string? SelectedValue { get; set; }
[Parameter]
public string Title { get; set; } = "Placeholder";
[Parameter(CaptureUnmatchedValues = true)]
public Dictionary? Attrs { get; set; }
[Parameter]
public EventCallback CustomEvent { get; set; }
public async Task HandleSelect(ChangeEventArgs e) {
SelectedValue = e.Value as string;
await CustomEvent.InvokeAsync(SelectedValue);
}
}
```

Listing 34-11
Creating an Event in the SelectFilter.razor File in the Blazor Folder

自定义事件通过添加类型为`EventCallback<T>`的属性来定义。泛型类型参数是父事件处理程序将接收的类型，在此例中为`string`。我已更改`select`元素，使`@onchange`属性在`select`元素触发其`onchange`事件时注册`HandleSelect`方法。

`HandleSelect`方法更新`SelectedValue`属性，并通过调用`EventCallback<T>.InvokeAsync`方法触发自定义事件，如下所示：

```
...
await CustomEvent.InvokeAsync(SelectedValue);
...
```

`InvokeAsync`方法的参数用于使用从`select`元素接收的`ChangeEventArgs`对象中的值来触发事件。清单 34-12更改了`PeopleList`组件，使其接收`SelectList`组件发出的自定义事件。

```
IDNameDeptLocation


```

```razor

@foreach (Person p in People ?? Enumerable.Empty()) {

@p?.PersonId

@p?.Surname, @p?.Firstname

@p?.Department?.Name

@p?.Location?.City, @p?.Location?.State

}

@code {

[Inject]

public DataContext? Context { get; set; }

public IEnumerable? People => Context?.People

.Include(p => p.Department)

.Include(p => p.Location).Take(ItemCount);

public IEnumerable? Cities => Context?.Locations.Select(l => l.City);

public string SelectedCity { get; set; } = string.Empty;

public string GetClass(string? city) =>

SelectedCity == city ? "bg-info text-white" : "";

[Parameter]

public int ItemCount { get; set; } = 4;

[Parameter]

public string? SelectTitle { get; set; }

public void HandleCustom(string newValue) {

SelectedCity = newValue;

}

}

```

**清单 34-12**
在 `Blazor` 文件夹的 `PeopleList.razor` 文件中处理事件

要设置事件处理程序，需要在应用子组件的元素上添加一个属性，该属性使用子组件的 `EventCallback<T>` 属性名称。属性的值是一个 Razor 表达式，用于选择接收类型为 `T` 的参数的方法。

重启 ASP.NET Core，请求 `http://localhost:5000/controllers`，然后从城市列表中选择一个值。自定义事件完成了父组件与子组件之间的关联。父组件通过子组件的属性对其进行配置，以指定标题和将呈现给用户的数据值列表。子组件使用自定义事件在用户选择值时通知父组件，从而使父组件能够在其 HTML 表格中高亮显示相应的行，如图 34-4所示。

![图 34-4](img/338050_9_En_34_Fig4_HTML.jpg)

**图 34-4**
使用自定义事件

## 创建自定义绑定

如果父组件定义了一对属性，其中一个属性被分配数据值，另一个属性是自定义事件，则父组件可以在子组件上创建绑定。属性的名称很重要：事件属性的名称必须与数据属性相同，并加上单词 `Changed`。清单 34-13更新了 `SelectFilter` 组件，使其呈现绑定所需的属性。

```razor

@Title

Select @Title

@foreach (string val in Values) {

@val

}

@code {

[Parameter]

public IEnumerable Values { get; set; } = Enumerable.Empty();

[Parameter]

public string? SelectedValue { get; set; }

[Parameter]

public string Title { get; set; } = "Placeholder";

[Parameter(CaptureUnmatchedValues = true)]

public Dictionary? Attrs { get; set; }

[Parameter]

public EventCallback SelectedValueChanged { get; set; }

public async Task HandleSelect(ChangeEventArgs e) {

SelectedValue = e.Value as string;

await SelectedValueChanged.InvokeAsync(SelectedValue);

}

}

```

**清单 34-13**
在 `Blazor` 文件夹的 `SelectFilter.razor` 文件中准备自定义绑定

请注意，`Parameter` 属性必须同时应用于 `SelectedValue` 和 `SelectedValueChanged` 属性。如果省略了任一属性，数据绑定将无法按预期工作。

父组件使用 `@bind-<name>` 属性绑定到子组件，其中 `<name>` 对应于子组件定义的属性。在此示例中，子组件属性的名称为 `SelectedValue`，父组件可以使用 `@bind-SelectedValue` 创建绑定，如清单 34-14所示。

```razor

IDNameDeptLocation

@foreach (Person p in People ?? Enumerable.Empty()) {

@p?.PersonId

@p?.Surname, @p?.Firstname

@p?.Department?.Name

@p?.Location?.City, @p?.Location?.State

}

SelectedCity = "Oakland")">

Change

@code {

[Inject]

public DataContext? Context { get; set; }

public IEnumerable? People => Context?.People
```

# 在组件中显示子内容

显示子内容的组件充当其父组件提供的元素的包装器。要了解如何管理子内容，请在 `Blazor` 文件夹中添加一个名为 `ThemeWrapper.razor` 的 Razor 组件，其内容如清单 34-15 所示。

```razor
@Title

@ChildContent

@code {

[Parameter]

public string? Theme { get; set; }

[Parameter]

public string? Title { get; set; }

[Parameter]

public RenderFragment? ChildContent { get; set; }

}
```

**清单 34-15**
`Blazor` 文件夹中 `ThemeWrapper.razor` 文件的内容

要接收子内容，组件需要定义一个名为 `ChildContent` 的属性，其类型为 `RenderFragment`，并且已使用 `Parameter` 属性进行修饰。`@ChildContent` 表达式将子内容包含在组件的 HTML 输出中。清单中的组件将其子内容包装在一个 `div` 元素中，该元素使用 Bootstrap 主题颜色进行样式设置，并显示一个标题。主题颜色的名称和标题文本也作为参数接收。

## 限制元素重用

在更新呈现给用户的内容时，Blazor 会尽可能重用元素，因为创建新元素是一项相对昂贵的操作。这在显示值序列的元素时尤其如此，例如使用 `@for` 或 `@foreach` 表达式时。如果序列发生变化，Blazor 将重用为旧数据值创建的元素来显示新数据。

如果在 Blazor 控制之外对元素进行了更改（例如使用自定义 JavaScript 代码），这可能会导致问题。Blazor 不知道这些更改，当元素被重用时，这些更改将持续存在。虽然这种情况很少见，但您可以通过使用 `@key` 属性并提供一个表达式，将元素与序列中的某个数据值关联起来，从而限制元素的重用，如下所示：

```razor
...

@foreach (Person p in People ?? Enumerable.Empty()) {

@p?.PersonId

@p?.Surname, @p?.Firstname

@p?.Department?.Name

@p?.Location?.City, @p?.Location?.State

}

...
```

仅当存在具有相同键的数据项时，Blazor 才会重用元素。对于其他值，将创建新元素。

子内容是通过在应用组件时在开始和结束标签之间添加 HTML 元素来定义的，如清单 34-16 所示。

```razor
IDNameDeptLocation

@foreach (Person p in People ?? Enumerable.Empty()) {

@p?.PersonId

@p?.Surname, @p?.Firstname

@p?.Department?.Name

@p?.Location?.City, @p?.Location?.State

}

SelectedCity = "Oakland")">

Change

@code {

// ...为简洁起见，省略了语句...

}
```

**清单 34-16**
在 `Blazor` 文件夹的 `PeopleList.razor` 文件中定义子内容

配置子内容无需额外属性，系统会自动处理并将其分配给 `ChildContent` 属性。要查看 `ThemeWrapper` 组件如何呈现其子内容，请重启 ASP.NET Core 并请求 `http://localhost:5000/controllers`。您将看到用于选择主题的配置属性以及用于生成响应（如图 34-6 所示）的标题文本。

![图 34-6](img/338050_9_En_34_Fig6_HTML.png)

**图 34-6**
使用子内容

## 创建模板组件

模板组件为子内容的呈现带来了更清晰的结构，允许显示多个内容区域。模板组件是整合应用程序中通用功能、避免代码和内容重复的好方法。

要了解其工作原理，请在 `Blazor` 文件夹中添加一个名为 `TableTemplate.razor` 的 Razor 组件，其内容如清单 34-17 所示。

```razor
@if (Header != null) {
@Header
}
@Body

@code {
[Parameter]
public RenderFragment? Header { get; set; }
[Parameter]
public RenderFragment? Body { get; set; }
}
```

**清单 34-17**
`Blazor` 文件夹中 `TableTemplate.razor` 文件的内容

该组件为其支持的每个子内容区域定义了一个 `RenderFragment` 属性。`TableTemplate` 组件定义了两个 `RenderFragment` 属性，分别命名为 `Header` 和 `Body`，它们代表表格的内容区域。每个子内容区域都通过 Razor 表达式 `@Header` 和 `@Body` 进行渲染，您可以通过检查属性值是否为 `null` 来判断某个特定区域是否提供了内容，该组件对 `Header` 区域就采用了这种检查方式。

使用模板组件时，每个区域的内容都包含在一个 HTML 元素中，该元素的标签与对应的 `RenderFragment` 属性名称相匹配，如清单 34-18 所示。

```razor
.Include(p => p.Department)

.Include(p => p.Location).Take(ItemCount);

public IEnumerable? Cities => Context?.Locations.Select(l => l.City);

public string SelectedCity { get; set; } = string.Empty;

public string GetClass(string? city) =>

SelectedCity == city ? "bg-info text-white" : "";

[Parameter]

public int ItemCount { get; set; } = 4;

[Parameter]

public string? SelectTitle { get; set; }

//public void HandleCustom(string newValue) {

//    SelectedCity = newValue;

//}

}

```

**清单 34-14**
在 `Blazor` 文件夹的 `PeopleList.razor` 文件中使用自定义绑定

重启 ASP.NET Core，请求 `http://localhost:5000/controllers`，然后从城市列表中选择 New York。自定义绑定将使 `select` 元素中选择的值通过表格中的高亮显示反映出来。单击 Change 按钮测试另一个方向的绑定，您将看到高亮显示的城市发生变化，如图 34-5 所示。

![图 34-5](img/338050_9_En_34_Fig5_HTML.png)

**图 34-5**
使用自定义绑定

子内容被组织成与模板组件属性 `Header` 和 `Body` 相对应的区域，这使得 `TableTemplate` 组件负责表格结构，而 `PeopleList` 组件负责提供具体细节。重启 ASP.NET Core 并请求 `http://localhost:5000/controllers`，您将看到模板组件生成的输出，如图 34-7 所示。

![](img/338050_9_En_34_Fig7_HTML.jpg)

图 34-7 使用模板组件

## 在模板组件中使用泛型类型参数

我在上一节中创建的模板组件是有用的，因为它提供了一致的表格表示形式，可以在示例应用程序中使用。但它也有局限性，因为它依赖父组件来负责生成表格主体的行。该模板组件对其呈现的内容没有任何了解，这意味着除了显示内容之外，它无法对这些内容进行任何操作。

通过使用泛型类型参数，可以使模板组件具备数据感知能力，这允许父组件提供一系列数据对象以及用于呈现它们的模板。模板组件将负责为每个数据对象生成内容，从而能够提供更有用的功能。作为演示，我将为模板组件添加支持，使其能够选择显示多少表格行以及选择表格行。第一步是向组件添加一个泛型类型参数，并使用它来渲染表格主体的内容，如清单 34-19 所示。

```
@typeparam RowType

@if (Header != null) {
@Header
}

@if (RowData != null && RowTemplate != null) {
@foreach (RowType item in RowData) {
@RowTemplate(item)
}
}

@code {
[Parameter]
public RenderFragment? Header { get; set; }
[Parameter]
public RenderFragment? RowTemplate { get; set; }
[Parameter]
public IEnumerable? RowData { get; set; }
}
```

清单 34-19 在 Blazor 文件夹的 `TableTemplate.razor` 文件中添加泛型类型参数

泛型类型参数使用 `@typeparam` 属性指定，在本例中，我将该参数命名为 `RowType`，因为它将引用组件为其生成表格行的数据类型。

**提示**

Blazor 泛型类型参数可以使用 C# 的 `where` 关键字进行约束，以便只能使用具有指定特征的类型，例如实现特定接口的类。详情请参阅 [`docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint)。

组件将要处理的数据通过添加一个属性来接收，该属性的类型是泛型类型对象的序列。我将该属性命名为 `RowData`，其类型为 `IEnumerable<RowType>`。组件将为每个对象显示的内容通过 `RenderFragment<T>` 属性接收。我将此属性命名为 `RowTemplate`，其类型为 `RenderFragment<RowType>`，以反映我为泛型类型参数选择的名称。

当组件通过 `RenderFragment<T>` 属性接收内容区域时，它可以通过像调用方法一样调用该区域并将对象作为参数来为单个对象渲染该内容，如下所示：

```
...
@foreach (RowType item in RowData) {
@RowTemplate(item)
}
...
```

这段代码枚举了 `RowData` 序列中的 `RowType` 对象，并为每个对象渲染通过 `RowTemplate` 属性接收的内容区域。

### 使用泛型模板组件

我简化了 `PeopleList` 组件，使其仅使用模板组件来生成 `Person` 对象的表格，并移除了之前的功能，如清单 34-20 所示。

```
@typeparam RowType

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>ID</th>
<th>Name</th>
<th>Dept</th>
<th>Location</th>
</tr>
</thead>
<tbody>
@foreach (Person p in People ?? Enumerable.Empty()) {
<tr>
<td>@p?.PersonId</td>
<td>@p?.Surname, @p?.Firstname</td>
<td>@p?.Department?.Name</td>
<td>@p?.Location?.City, @p?.Location?.State</td>
</tr>
}
</tbody>
</table>

@code {
[Inject]
public DataContext? Context { get; set; }
public IEnumerable<Person>? People => Context?.People
.Include(p => p.Department)
.Include(p => p.Location);
}
```

清单 34-20 在 Blazor 文件夹的 `PeopleList.razor` 文件中使用泛型模板组件

`RowType` 属性用于指定泛型类型参数的值。`RowData` 属性指定模板组件将处理的数据。`RowTemplate` 元素表示将为每个数据对象生成的元素。当为 `RenderFragment<T>` 属性定义内容部分时，`Context` 属性用于为当前正在处理的对象分配名称。在此例中，`Context` 属性用于为当前对象分配名称 `p`，然后在用于填充内容部分元素的 Razor 表达式中引用该名称。整体效果是模板组件被配置为显示 `Person` 对象。该组件将为每个 `Person` 生成一个表格行，其中包含 `td` 元素，其内容使用当前 `Person` 对象的属性设置。

由于我在清单 34-20 中移除了带有 `Parameter` 属性的属性，因此需要从应用 `PeopleList` 组件的元素中移除相应的属性，如清单 34-21 所示。

```
@model PeopleListViewModel
<h1 class="bg-info text-white p-2">People</h1>
<PeopleList></PeopleList>
```

清单 34-21 在 Views/Home 文件夹的 `Index.cshtml` 文件中移除属性

要查看泛型模板组件，请重启 ASP.NET Core 并请求 `http://localhost:5000/controllers`。`PeopleList` 组件提供的数据和内容部分已被 `TableTemplate` 组件用于生成图 34-8 所示的表格。

![](img/338050_9_En_34_Fig8_HTML.jpg)

图 34-8 使用泛型模板组件

## 为泛型模板组件添加功能

这看起来像是倒退了一步，但正如你将看到的，让模板组件了解其处理的数据为添加功能奠定了基础，如清单 34-22 所示。

# 在 Blazor 文件夹的 TableTemplate.razor 文件中添加功能

```csharp
@typeparam RowType

@if (Header != null) {
@Header
}

@if (RowTemplate != null) {
@foreach (RowType item in SortedData()) {
@RowTemplate(item)
}
}

@code {
[Parameter]
public RenderFragment? Header { get; set; }
[Parameter]
public RenderFragment? RowTemplate { get; set; }
[Parameter]
public IEnumerable RowData { get; set; }
= Enumerable.Empty();
[Parameter]
public Func Highlight { get; set; } = (row) => String.Empty;
public IEnumerable HighlightChoices() =>
RowData.Select(item => Highlight(item)).Distinct();
public string? HighlightSelection { get; set; }
public string IsHighlighted(RowType item) =>
Highlight(item) == HighlightSelection ? "table-dark text-white": "";
[Parameter]
public Func SortDirection { get; set; }
= (row) => String.Empty;
public string[] SortDirectionChoices =
new string[] { "Ascending", "Descending" };
public string SortDirectionSelection { get; set; } = "Ascending";
public IEnumerable SortedData() =>
SortDirectionSelection == "Ascending"
? RowData.OrderBy(SortDirection)
: RowData.OrderByDescending(SortDirection);
}
```

清单 34-22

这些更改通过本章前面创建的`SelectFilter`组件向用户呈现了两个`select`元素。这些新元素允许用户按升序和降序对数据进行排序，并选择一个用于高亮表格行的值。父组件提供了额外的参数，这些参数为模板组件提供了用于选择排序和高亮属性的函数，如清单 34-23 所示。

```razor
@page "/people"
<h3>People</h3>

<TableTemplate Items="People" Highlight="@(p => p.Location?.City)" SortDirection="@(p => p.Surname)">
    <Header>
        <th>ID</th>
        <th>姓名</th>
        <th>部门</th>
        <th>地点</th>
    </Header>
    <RowTemplate>
        <td>@p.PersonId</td>
        <td>@p.Surname, @p.Firstname</td>
        <td>@p.Department?.Name</td>
        <td>@p.Location?.City, @p.Location?.State</td>
    </RowTemplate>
</TableTemplate>

@code {
    [Inject]
    public DataContext? Context { get; set; }
    public IEnumerable<Person>? People => Context?.People
        .Include(p => p.Department)
        .Include(p => p.Location);
}
```

清单 34-23

`Highlight`属性为模板组件提供了一个用于选择高亮表格行属性的函数，`SortDirection`属性提供了一个用于选择排序属性的函数。要查看效果，请重启 ASP.NET Core 并请求`http://localhost:5000/controllers`。响应将包含新的`select`元素，可用于更改排序顺序或选择用于筛选的城市，如图 34-9 所示。

![img/338050_9_En_34_Fig9_HTML.png](img/338050_9_En_34_Fig9_HTML.png)

图 34-9

为模板组件添加功能

## 重用泛型模板组件

添加到模板组件的功能都依赖于泛型类型参数，这使得组件能够修改其呈现的内容，而无需绑定到特定的类。结果是一个组件，可以在需要表格的任何地方用于显示、排序和高亮任何数据类型。在`Blazor`文件夹中添加一个名为`DepartmentList.razor`的 Razor 组件，内容如清单 34-24 所示。

```razor
@page "/departments"
<h3>Departments</h3>

<TableTemplate Items="Departments" Highlight="@(d => d.Name)"
SortDirection="@(d => d.Name)">
    <Header>
        <th>ID</th>
        <th>名称</th>
        <th>人员</th>
        <th>地点</th>
    </Header>
    <RowTemplate>
        <td>@d.Departmentid</td>
        <td>@d.Name</td>
        <td>@(String.Join(", ", d.People!.Select(p => p.Surname)))</td>
        <td>@(String.Join(", ", d.People!.Select(p =>
            p.Location!.City).Distinct()))</td>
    </RowTemplate>
</TableTemplate>

@code {
    [Inject]
    public DataContext? Context { get; set; }
    public IEnumerable<Department>? Departments => Context?.Departments?
        .Include(d => d.People!).ThenInclude(p => p.Location!);
}
```

清单 34-24

`TableTemplate`组件用于向用户呈现数据库中的`Department`对象列表，以及相关的`Person`和`Location`对象的详细信息，这些信息通过 Entity Framework Core 的`Include`和`ThenInclude`方法查询。清单 34-25 更改了名为`Blazor`的 Razor 页面显示的 Razor 组件。

```razor
@page "/pages/blazor"
<h3>部门</h3>

<DepartmentList />
```

清单 34-25

重启 ASP.NET Core 并请求`http://localhost:5000/pages/blazor`。响应将使用模板化组件呈现，如图 34-10 所示。

![img/338050_9_En_34_Fig10_HTML.jpg](img/338050_9_En_34_Fig10_HTML.jpg)

图 34-10

重用泛型模板组件

## 级联参数

随着组件数量的增加，组件向组件层次结构中深处的后代提供配置数据可能会很有用。这可以通过让链中的每个组件接收数据并将其传递给所有子组件来实现，但这容易出错，并且要求每个组件都参与该过程，即使其后代都不使用它传递的数据。

Blazor 通过支持*级联参数*提供了此问题的解决方案，其中组件提供的数据值可直接用于其任何后代，而无需由中间组件中继。级联参数使用`CascadingValue`组件定义，该组件用于包裹一段内容，如清单 34-26 所示。

```razor
@page "/departments"
<h3>Departments</h3>

<CascadingValue Value="Theme">
    <TableTemplate Items="Departments" Highlight="@(d => d.Name)"
    SortDirection="@(d => d.Name)">
        <Header>
            <th>ID</th>
            <th>名称</th>
            <th>人员</th>
            <th>地点</th>
        </Header>
        <RowTemplate>
            <td>@d.Departmentid</td>
            <td>@d.Name</td>
            <td>@(String.Join(", ", d.People!.Select(p => p.Surname)))</td>
            <td>@(String.Join(", ", d.People!.Select(p =>
                p.Location!.City).Distinct()))</td>
        </RowTemplate>
    </TableTemplate>
</CascadingValue>

@code {
    [Inject]
    public DataContext? Context { get; set; }
    public IEnumerable<Department>? Departments => Context?.Departments?
        .Include(d => d.People!).ThenInclude(p => p.Location!);
    public string Theme { get; set; } = "info";
    public string[] Themes = new string[] { "primary", "info", "success" };
}
```

# 清单 34-26 在`Blazor`文件夹的`DepartmentList.razor`文件中创建级联参数

`CascadingValue`元素使其所包含的组件及其后代组件能够访问一个值。`Name`属性指定参数的名称，`Value`属性指定值，`isFixed`属性用于指定该值是否会发生变化。在清单 34-26 中，使用了`CascadingValue`元素来创建一个名为`BgTheme`的级联参数，其值由`SelectFilter`组件的一个实例设置，该组件向用户提供 Bootstrap CSS 主题名称的选择。

**提示**

每个`CascadingValue`元素创建一个级联参数。如果需要传递多个值，可以嵌套`CascadingValue`元素，或者创建一个通过字典提供多个设置的简单参数。

级联参数由需要它们的组件通过`CascadingParameter`属性直接接收，如清单 34-27 所示。

```html
@Title

<select @bind="SelectedValue" @onchange="HandleSelect">

    @foreach (string val in Values) {

        <option value="@val">@val</option>

    }

</select>

@code {

    [Parameter]

    public IEnumerable<string> Values { get; set; } = Enumerable.Empty<string>();

    [Parameter]

    public string? SelectedValue { get; set; } = "ph";

    [Parameter]

    public string Title { get; set; } = "Placeholder";

    [Parameter(CaptureUnmatchedValues = true)]

    public Dictionary<string, object>? Attrs { get; set; }

    [Parameter]

    public EventCallback<string> SelectedValueChanged { get; set; }

    public async Task HandleSelect(ChangeEventArgs e) {

        SelectedValue = e.Value as string;

        await SelectedValueChanged.InvokeAsync(SelectedValue);

    }

    [CascadingParameter(Name = "BgTheme")]

    public string Theme { get; set; } = "";

    public string TextColor() => String.IsNullOrEmpty(Theme)

        ? "text-dark" : "text-light";

}
```

# 清单 34-27 在`Blazor`文件夹的`SelectFilter.razor`文件中接收级联参数

`CascadingParameter`属性的`Name`参数用于指定级联参数的名称。在清单 34-26 中定义的`BgTheme`参数被清单 34-27 中的`Theme`属性接收，并用于设置组件的背景。重启 ASP.NET Core 并请求`http://localhost:5000/pages/blazor`，将产生如图 34-11 所示的响应。

![图 34-11](img/338050_9_En_34_Fig11_HTML.png)

*图 34-11 使用级联参数*

此示例中使用了三个`SelectFilter`组件实例，但只有两个位于`CascadingValue`元素所包含的层次结构中。另一个实例定义在`CascadingValue`元素之外，因此不会接收级联值。

## 处理错误

在以下部分中，我将描述 Blazor 提供的用于处理连接错误和未处理应用程序错误的功能。

### 处理连接错误

Blazor 依赖于浏览器与 ASP.NET Core 服务器之间的持久 HTTP 连接。当连接中断时，应用程序无法正常运行，并且会显示一个模态错误消息，阻止用户与组件交互。

Blazor 允许通过定义一个具有特定`id`的元素来自定义连接错误，如清单 34-28 所示。

```html
@page "/pages/blazor"

<DepartmentList />

<div id="components-reconnect-modal">

    <div class="reconnect">

        <h1>Blazor 连接丢失</h1>

        <p>正在尝试重新连接...</p>

    </div>

    <div class="failed">

        <h1>重新连接失败。</h1>

        <button onclick="window.Blazor.reconnect()">重新连接</button>

    </div>

    <div class="rejected">

        <h1>重新连接被拒绝。</h1>

        <button onclick="location.reload()">重新加载</button>

    </div>

</div>
```

# 清单 34-28 在`Pages`文件夹的`Blazor.cshtml`文件中定义连接错误元素

自定义错误元素的`id`属性必须为`components-reconnect-modal`。当发生连接错误时，Blazor 会定位此元素并将其添加到表 34-2 中描述的四个类之一。

**表 34-2 连接错误类**

| 名称 | 描述 |
| --- | --- |
| `components-reconnect-show` | 当连接丢失且 Blazor 正在尝试重新连接时，元素会被添加到此类。应向用户显示错误消息，并阻止与 Blazor 内容的交互。 |
| `components-reconnect-hide` | 如果连接重新建立，元素会被添加到此类。应隐藏错误消息，并允许交互。 |
| `components-reconnect-failed` | 如果 Blazor 重新连接失败，元素会被添加到此类。可以向用户提供一个按钮，该按钮调用`window.Blazor.reconnect()`以尝试重新连接。 |
| `components-reconnect-rejected` | 如果 Blazor 能够到达服务器但用户的连接状态已丢失，元素会被添加到此类。这通常发生在服务器重启时。可以向用户提供一个按钮，该按钮调用`location.reload()`以重新加载应用程序并重试。 |

该元素最初不会添加到任何这些类中，因此我显式地将其添加到`components-reconnect-hide`类，以便在出现问题之前它不可见。

我想为重新连接过程中可能出现的每种情况向用户呈现特定的消息。为此，我添加了为每种情况显示消息的元素。为了管理它们的可见性，将一个名为`connectionErrors.css`的 CSS 样式表添加到`wwwroot`文件夹，并使用它来定义清单 34-29 中所示的样式。

```css
#components-reconnect-modal {

    position: fixed; top: 0; right: 0; bottom: 0;

    left: 0; z-index: 1000; overflow: hidden; opacity: 0.9;

}

.components-reconnect-hide { display: none; }

.components-reconnect-show { display: block; }

.components-reconnect-show > .reconnect { display: block; }

.components-reconnect-show > .failed,

.components-reconnect-show > .rejected {

    display: none;

}

.components-reconnect-failed > .failed {

    display: block;

}

.components-reconnect-failed > .reconnect,

.components-reconnect-failed > .rejected {

    display: none;

}

.components-reconnect-rejected > .rejected {

    display: block;

}
```

# 处理未捕获的应用程序错误

仅通过浏览器无法测试成功的连接恢复，因为无法中断持久 HTTP 连接。我使用了优秀的 Fiddler 代理工具 [`https://www.telerik.com/fiddler`](https://www.telerik.com/fiddler)，它允许我在不停止 ASP.NET Core 服务器的情况下终止连接。

`Blazor` 对未捕获的应用程序错误处理不佳，这些错误几乎总是被视为致命错误。为了演示异常的处理方式，清单 34-30 引入了一个异常，当用户选择特定值时将抛出该异常。

```csharp
@Title

选择 @Title

@foreach (string val in Values) {

@val

}

@code {

[Parameter]

public IEnumerable Values { get; set; } = Enumerable.Empty();

[Parameter]

public string? SelectedValue { get; set; } = "ph";

[Parameter]

public string Title { get; set; } = "占位符";

[Parameter(CaptureUnmatchedValues = true)]

public Dictionary? Attrs { get; set; }

[Parameter]

public EventCallback SelectedValueChanged { get; set; }

public async Task HandleSelect(ChangeEventArgs e) {

SelectedValue = e.Value as string;

if (SelectedValue == "Sales") {

throw new Exception("无法选择 Sales");

}

await SelectedValueChanged.InvokeAsync(SelectedValue);

}

[CascadingParameter(Name = "BgTheme")]

public string Theme { get; set; } = "";

public string TextColor() => String.IsNullOrEmpty(Theme)

? "text-dark" : "text-light";

}
```

*清单 34-30：在 `Blazor` 文件夹的 `SelectFilter.razor` 文件中引入异常*

重启 ASP.NET Core，请求 `http://localhost:5000/pages/blazor`，然后从 Highlight 菜单中选择 Sales。浏览器中看不到任何变化，但点击按钮时服务器抛出的异常已被证明是致命的：用户仍然可以使用 select 元素选择值（因为这些元素由浏览器呈现），但响应选择的事件处理程序不再工作，应用程序基本上已经失效。

当出现未处理的应用程序错误时，`Blazor` 会查找 `id` 为 `blazor-error-ui` 的元素，并将其 CSS `display` 属性设置为 `block`。清单 34-31 向 `Blazor.cshtml` 文件添加了一个具有此 `id` 的元素，并设置了样式以显示有用的消息。

```html
@page "/pages/blazor"

部门

Blazor 连接已丢失

正在尝试重新连接...

重新连接失败。

重新连接

重新连接被拒绝。

重新加载

发生错误。此应用程序在重新加载前将无响应。

重新加载
```

*清单 34-31：在 `Pages` 文件夹的 `Blazor.cshtml` 文件中添加错误元素*

当该元素显示时，用户将看到一条警告信息和一个用于重新加载浏览器的按钮。要查看效果，请重启 ASP.NET Core，请求 `http://localhost:5000/pages/blazor`，然后从 Highlight 菜单中选择 Sales，此时将显示如图 34-13 所示的消息。

![图 34-13：显示错误消息](img/338050_9_En_34_Fig13_HTML.png)

## 使用错误边界

错误边界用于在组件层次结构中包含错误，以便组件可以对其自身的异常及其子组件抛出的异常负责。清单 34-32 引入了一个错误边界来包含 `SelectFilter` 组件抛出的异常。

```razor
...

@typeparam RowType

@if (Header != null) {

@Header

}

@if (RowTemplate != null) {

@foreach (RowType item in SortedData()) {

@RowTemplate(item)

}

}

...
```

*清单 34-32：在 `Blazor` 文件夹的 `TableTemplate.razor` 文件中定义错误边界*

错误边界使用 `ErrorBoundary` 组件定义，该组件在抛出异常之前正常显示其子内容，抛出异常后，子内容被移除，并显示一个分配给 `blazor-error-boundary` 类的 `div` 元素。要定义将显示的内容和样式，请在 `wwwroot` 文件夹中添加一个名为 `errorBoundaries.css` 的 CSS 样式表，内容如清单 34-33 所示。

```css
.blazor-error-boundary {

background-color: darkred;

color: white;

padding: 1rem;

text-align: center;

vertical-align: middle;

height: 100%;

font-size: large;

font-weight: bold;

}

.blazor-error-boundary::after {

content: "错误：已选择 Sales"

}
```

*清单 34-33：`wwwroot` 文件夹中 `errorBoundaries.css` 文件的内容*

样式表中的 CSS 显示一条基本错误消息，样式为白字红底。（不必担心这些样式的工作原理，因为稍后我会解释有更简单的方法来定义错误消息。）

要查看错误边界的效果，请重启 ASP.NET Core，请求 `http://localhost:5000/pages/blazor`，然后从 Highlight 菜单中选择 Sales。进行选择时会抛出一个异常，该异常被错误边界包含，并显示如图 34-14 所示的消息。只有 `ErrorBoundary` 组件中包含的内容受异常影响，这意味着应用程序的其余部分正常工作，用户仍然可以更改排序顺序。

![图 34-14：使用错误边界](img/338050_9_En_34_Fig14_HTML.png)

### 在边界内定义错误内容

在 CSS 样式表中定义错误消息比较麻烦，我更喜欢将错误内容定义为错误边界的一部分，如清单 34-34 所示。

```razor
...

内联错误：已选择 Sales

...
```

# 总结

在本章中，我向你展示了如何组合 Razor 组件以创建更复杂的功能。我介绍了如何创建组件之间的父子关系、如何通过属性配置组件，以及如何创建自定义事件来在发生重要变化时发出信号。我还展示了组件如何从其父组件接收内容，以及如何使用模板组件（可通过一个或多个泛型类型参数定义）一致地生成内容。在本章末尾，我演示了 Blazor 应用程序如何响应连接错误和应用程序错误。下一章将介绍 Blazor 提供的高级功能。

*清单 34-34：在 `Blazor` 文件夹的 `TableTemplate.razor` 文件中定义错误内容*

`ChildContent` 和 `ErrorContent` 标签用于指定正常情况下和抛出异常时显示的内容。重启 ASP.NET Core，请求 `http://localhost:5000/pages/blazor`，然后从 Highlight 菜单中选择 Sales，即可看到新的错误消息，如图 34-15 所示。

![](img/338050_9_En_34_Fig15_HTML.jpg)

*图 34-15：在边界内定义的错误内容*

### 从异常中恢复

错误边界允许应用程序从异常中恢复，如清单 34-35 所示，但应注意确保最初导致问题的任何问题确实已得到解决。

```razor
@typeparam RowType

内联错误：已选择 Sales

boundary?.Recover())">恢复

@if (Header != null) {

@Header

}

@if (RowTemplate != null) {

@foreach (RowType item in SortedData()) {

@RowTemplate(item)

}

}

@code {

ErrorBoundary? boundary;

// ...为简洁起见，省略了其他成员...

}
```

*清单 34-35：在 `Blazor` 文件夹的 `TableTemplate.razor` 文件中定义可恢复的错误边界*

`@ref` 绑定用于获取对 `ErrorBoundary` 的引用，该组件定义了一个 `Recover` 方法。呈现给用户的错误内容包含一个按钮，点击该按钮时调用 `Recover` 方法，允许用户从错误中恢复。

重启 ASP.NET Core，请求 `http://localhost:5000/pages/blazor`，然后从 Highlight 菜单中选择 Sales 以触发错误；然后点击“恢复”按钮，该按钮将再次显示子内容，如图 34-16 所示。

![](img/338050_9_En_34_Fig16_HTML.png)

*图 34-16：从错误中恢复*

# 35. Blazor 高级功能

在本章中，我将解释 Blazor 如何支持 URL 路由，以便通过单个请求显示多个组件。我将向你展示如何设置路由系统、如何定义路由，以及如何在布局中创建通用内容。

本章还涵盖了组件生命周期，它允许组件主动参与 Blazor 环境，一旦你开始使用 URL 路由功能，这一点尤其重要。最后，本章解释了组件在之前章节描述的父子关系之外进行交互的不同方式。表 35-1 将这些功能置于上下文中。

## 表 35-1：将 Blazor 路由和生命周期组件交互置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 路由功能允许组件响应 URL 的变化，而无需建立新的 HTTP 连接。生命周期功能允许组件定义在应用程序执行时调用的方法，而交互功能则提供了在组件之间以及与其他 JavaScript 代码进行通信的有用方式。 |
| 它们为什么有用？ | 这些功能允许创建利用 Blazor 架构的复杂应用程序。 |
| 如何使用它们？ | URL 路由通过内置组件设置，并使用 `@page` 指令进行配置。生命周期功能通过重写组件 `@code` 部分中的方法来使用。交互功能的使用方式取决于组件与什么进行交互。 |
| 是否有任何陷阱或限制？ | 这些是高级功能，必须谨慎使用，尤其是在 Blazor 之外创建交互时。 |
| 是否有替代方案？ | 本章描述的所有功能都是可选的，但如果没有它们，很难创建复杂的应用程序。 |

表 35-2 总结了本章内容。

## 表 35-2：章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 根据当前 URL 选择组件 | 使用 URL 路由。 | 6–12 |
| 定义将被多个组件使用的内容 | 使用布局。 | 13, 14 |
| 响应组件生命周期的各个阶段 | 实现生命周期通知方法。 | 15–17 |
| 协调多个组件的活动 | 使用 `@ref` 表达式保留引用。 | 18–19 |
| 与 Blazor 外部的代码协调 | 使用互操作功能。 | 20–35 |

## 本章准备

本章使用第 35 章中的 Advanced 项目。本章无需进行任何更改。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

打开一个新的 PowerShell 命令提示符，导航到包含 `Advanced.csproj` 文件的文件夹，然后运行清单 35-1 中所示的命令以删除数据库。

```powershell
dotnet ef database drop --force
```

*清单 35-1：删除数据库*

使用 PowerShell 命令提示符运行清单 35-2 中所示的命令。

```powershell
dotnet run
```

*清单 35-2：运行示例应用程序*

使用浏览器请求 `http://localhost:5000/controllers`，将显示一个数据项列表。请求 `http://localhost:5000/pages/blazor`，您将看到第 34 章中用于演示绑定的组件。图 35-1 显示了这两个响应。

![](img/338050_9_En_35_Fig1_HTML.png)

*图 35-1：运行示例应用程序*

## 使用组件路由

Blazor 支持基于 ASP.NET Core 路由系统选择要显示给用户的组件，以便应用程序通过显示不同的 Razor 组件来响应 URL 的变化。首先，在 `Blazor` 文件夹中添加一个名为 `Routed.razor` 的 Razor 组件，其内容如清单 35-3 所示。

```razor
No Matching Route Found
```

*清单 35-3：`Blazor` 文件夹中 `Routed.razor` 文件的内容*

`Router` 组件包含在 ASP.NET Core 中，提供了 Blazor 与 ASP.NET Core 路由功能之间的链接。`Router` 是一个通用模板组件，定义了 `Found` 和 `NotFound` 部分。

`Router` 组件需要 `AppAssembly` 属性，该属性指定要使用的 .NET 程序集。对于大多数项目，这是当前程序集，指定方式如下：

```razor
...
...
```

`Router` 组件的 `Found` 属性的类型是 `RenderFragment<RouteData>`，它通过其 `RouteData` 属性传递给 `RouteView` 组件，如下所示：

```razor
...
...
```

`RouteView` 组件负责显示当前路由匹配的组件，并且，正如我稍后将解释的，通过布局显示公共内容。`NotFound` 属性的类型是 `RenderFragment`，没有泛型类型参数，当找不到当前路由的组件时，它会显示一段内容。

## 准备 Razor 页面

如前面章节所示，单个组件可以显示在现有的控制器视图和 Razor 页面中。但是，在使用组件路由时，最好创建一组与 Blazor 操作不同的 URL，因为 URL 的支持方式有限，并且会导致繁琐的变通方法。在 `Pages` 文件夹中添加一个名为 `_Host.cshtml` 的 Razor 页面，并添加清单 35-4 所示的内容。

```cshtml
@page "/"

@{ Layout = null; }

@ViewBag.Title
```

*清单 35-4：`Pages` 文件夹中 `_Host.cshtml` 文件的内容*

# 基本路由配置

此页面包含一个 `component` 元素，该元素应用了清单 35-4 中定义的 `Routed` 组件，以及一个用于 Blazor JavaScript 代码的 `script` 元素。还有一个用于 Bootstrap CSS 样式表的 `link` 元素。修改示例应用程序的配置，以便在现有 URL 路由未匹配请求时，将 `_Host.cshtml` 文件用作回退，如清单 35-5 所示。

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

var app = builder.Build();

app.UseStaticFiles();
app.MapControllers();
app.MapControllerRoute("controllers",
    "controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);

app.Run();
```

**Listing 35-5** Adding the Fallback in the Progam.cs File in the Advanced Folder

`MapFallbackToPage` 方法配置路由系统，将 `_Host` 页面作为未匹配请求的最后手段。

## 向组件添加路由

组件使用 `@page` 指令声明应为其显示的 URL。清单 35-6 向 `PeopleList` 组件添加了 `@page` 指令。

```razor
@page "/people"

<table class="table table-striped table-bordered">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Dept</th>
            <th>Location</th>
        </tr>
    </thead>
    <tbody>
        @foreach (Person? p in People) {
            <tr>
                <td>@p.PersonId</td>
                <td>@p.Surname, @p.Firstname</td>
                <td>@p.Department?.Name</td>
                <td>@p.Location?.City, @p.Location?.State</td>
            </tr>
        }
    </tbody>
</table>

@code {
    [Inject]
    public DataContext? Context { get; set; }

    public IEnumerable<Person>? People => Context?.People
        .Include(p => p.Department)
        .Include(p => p.Location);
}
```

**Listing 35-6** Adding a Directive in the PeopleList.razor File in the Blazor Folder

清单 35-6 中的指令意味着 `PeopleList` 组件将针对 `http://localhost:5000/people` URL 显示。组件可以使用多个 `@page` 指令声明支持多个路由。清单 35-7 向 `DepartmentList` 组件添加了 `@page` 指令以支持两个 URL。

```razor
@page "/departments"
@page "/depts"

<table class="table table-striped table-bordered">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>People</th>
            <th>Locations</th>
        </tr>
    </thead>
    <tbody>
        @foreach (Department? d in Departments) {
            <tr>
                <td>@d.Departmentid</td>
                <td>@d.Name</td>
                <td>@(String.Join(", ", d.People!.Select(p => p.Surname)))</td>
                <td>@(String.Join(", ", d.People!.Select(p =>
                    p.Location!.City).Distinct()))</td>
            </tr>
        }
    </tbody>
</table>

@code {
    [Inject]
    public DataContext? Context { get; set; }

    public IEnumerable<Department>? Departments => Context?.Departments?
        .Include(d => d.People!).ThenInclude(p => p.Location!);

    public string Theme { get; set; } = "info";
    public string[] Themes = new string[] { "primary", "info", "success" };
}
```

**Listing 35-7** Adding a Directive in the DepartmentList.razor File in the Blazor Folder

第 13 章中描述的大多数路由模式功能都可以在 `@page` 表达式中使用，但全包段变量和可选段变量除外。使用两个 `@page` 表达式（其中一个带有段变量）可以重新创建可选变量功能，如第 36 章所示，我将在其中演示如何使用 Blazor 实现 CRUD 应用程序。

要查看基本的 Razor 组件路由功能，请重新启动 ASP.NET Core 并请求 `http://localhost:5000/people` 和 `http://localhost:5000/depts`。每个 URL 显示应用程序中的一个组件，如图 35-2 所示。

![img/338050_9_En_35_Fig2_HTML.png](img/338050_9_En_35_Fig2_HTML.png)

**Figure 35-2** Enabling Razor Component routing in the example application

## 设置默认组件路由

清单 35-5 中的配置更改设置了请求的回退路由。应用程序的某个组件中需要一个相应的路由，以标识应为应用程序的默认 URL `http://localhost:5000` 显示的组件，如清单 35-8 所示。

```razor
@page "/people"
@page "/"

<table class="table table-striped table-bordered">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Dept</th>
            <th>Location</th>
        </tr>
    </thead>
    <tbody>
        @foreach (Person? p in People) {
            <tr>
                <td>@p.PersonId</td>
                <td>@p.Surname, @p.Firstname</td>
                <td>@p.Department?.Name</td>
                <td>@p.Location?.City, @p.Location?.State</td>
            </tr>
        }
    </tbody>
</table>

@code {
    [Inject]
    public DataContext? Context { get; set; }

    public IEnumerable<Person>? People => Context?.People
        .Include(p => p.Department)
        .Include(p => p.Location);
}
```

**Listing 35-8** Defining the Default Route in the PeopleList.razor File in the Blazor Folder

重新启动 ASP.NET Core 并请求 `http://localhost:5000`，您将看到 `PeopleList` 组件生成的内容，如图 35-3 所示。

![img/338050_9_En_35_Fig3_HTML.jpg](img/338050_9_En_35_Fig3_HTML.jpg)

**Figure 35-3** Displaying a component for the default URL

## 在路由组件之间导航

基本路由配置已经就绪，但使用路由相比前几章演示的独立组件有何优势可能并不明显。改进之处在于 `NavLink` 组件，它能渲染出与路由系统关联的锚点元素。清单 35-9 将 `NavLink` 添加到了 `PeopleList` 组件中。

```razor
@page "/people"
@page "/"

<table class="table table-striped table-bordered">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Dept</th>
            <th>Location</th>
        </tr>
    </thead>
    <tbody>
        @foreach (Person? p in People) {
            <tr>
                <td>@p.PersonId</td>
                <td>@p.Surname, @p.Firstname</td>
                <td>@p.Department?.Name</td>
                <td>@p.Location?.City, @p.Location?.State</td>
            </tr>
        }
    </tbody>
</table>

<NavLink class="nav-link" href="departments">
    Departments
</NavLink>
```

@code {

[Inject]

public DataContext? Context { get; set; }

public IEnumerable? People => Context?.People

.Include(p => p.Department)

.Include(p => p.Location);

}

清单 35-9 在 Blazor 文件夹的 `PeopleList.razor` 文件中添加导航

与 ASP.NET Core 其他部分使用的锚点元素不同，`NavLink`组件是通过 URL 进行配置的，而不是组件、页面或操作名称。此示例中的`NavLink`会导航到`DepartmentList`组件的`@page`指令所支持的 URL。

导航也可以通过编程方式执行，这在组件响应事件后需要导航到不同 URL 时非常有用，如清单 35-10 所示。

```
@page "/departments"

@page "/depts"

d.Name)"

SortDirection="@(d => d.Name)">

IDNamePeopleLocations

@d.Departmentid

@d.Name

@(String.Join(", ", d.People!.Select(p => p.Surname)))

@(String.Join(", ", d.People!.Select(p =>

p.Location!.City).Distinct()))

People

@code {

[Inject]

public DataContext? Context { get; set; }

public IEnumerable? Departments => Context?.Departments?

.Include(d => d.People!).ThenInclude(p => p.Location!);

public string Theme { get; set; } = "info";

public string[] Themes = new string[] { "primary", "info", "success" };

[Inject]

public NavigationManager? NavManager { get; set; }

public void HandleClick() => NavManager?.NavigateTo("/people");

}
```

清单 35-10 在 Blazor 文件夹的 `DepartmentList.razor` 文件中进行编程式导航

`NavigationManager`类提供了对导航的编程式访问。表 35-3 描述了`NavigationManager`类提供的最重要成员。

**表 35-3** 有用的 `NavigationManager` 成员

| 名称 | 描述 |
| --- | --- |
| `NavigateTo(url)` | 此方法导航到指定的 URL，且不发送新的 HTTP 请求。 |
| `ToAbsoluteUri(path)` | 此方法将相对路径转换为完整的 URL。 |
| `ToBaseRelativePath(url)` | 此方法从完整的 URL 中获取相对路径。 |
| `LocationChanged` | 当位置发生变化时触发此事件。 |
| `Uri` | 此属性返回当前 URL。 |

`NavigationManager`类作为一个服务提供，Razor 组件通过使用`Inject`属性来接收它，该属性提供了对第 14 章描述的依赖注入功能的访问。`NavigationManager.NavigateTo`方法用于导航到一个 URL，在此示例中用于导航到`/people` URL，该 URL 将由`PeopleList`组件处理。

要了解路由和导航的重要性，请重启 ASP.NET Core 并请求`http://localhost:5000/people`。点击样式为按钮的“Departments”链接，将显示`DepartmentList`组件。点击“People”链接，您将返回到`PeopleList`组件，如图 35-4 所示。

![img/338050_9_En_35_Fig4_HTML.png](img/338050_9_En_35_Fig4_HTML.png)

**图 35-4** 在路由组件之间导航

如果在打开 F12 开发者工具的情况下执行此操作，您会看到从一个组件到另一个组件的转换无需单独的 HTTP 请求即可完成，即使浏览器显示的 URL 发生了变化。Blazor 通过显示第一个组件时建立的持久 HTTP 连接来交付每个组件渲染的内容，并使用 JavaScript API 进行导航，而无需加载新的 HTML 文档。

> **提示**
> `NavigationManager.NavigateTo`方法接受一个可选参数，当该参数为`true`时，会强制浏览器发送新的 HTTP 请求并重新加载 HTML 文档。

## 接收路由数据

组件可以通过使用`Parameter`属性装饰属性来接收段变量。为了演示，在`Blazor`文件夹中添加一个名为`PersonDisplay.razor`的 Razor 组件，内容如清单 35-11 所示。

```
@page "/person"

@page "/person/{id:long}"

Editor for Person: @Id

Return

@code {

[Parameter]

public long Id { get; set; }

}
```

清单 35-11 Blazor 文件夹中 `PersonDisplay.razor` 文件的内容

此组件除了显示从路由数据接收到的值之外，不做任何其他事情，我将在本章后面添加功能。`@page`表达式包含一个名为`id`的段变量，其类型指定为`long`。组件通过定义一个同名属性并使用`Parameter`属性装饰它来接收分配给段变量的值。

> **提示**
> 如果在`@page`表达式中没有为段变量指定类型，则必须将属性的类型设置为`string`。

清单 35-12 使用`NavLink`组件为`PeopleList`组件显示的每个`Person`对象创建导航链接。

```
@page "/people"

@page "/"

 p.Location?.City)" SortDirection="@(p => p.Surname)">

IDNameDeptLocation

@p.PersonId

@p.Surname, @p.Firstname

@p.Department?.Name

@p.Location?.City, @p.Location?.State

Edit

Departments

@code {

[Inject]

public DataContext? Context { get; set; }

public IEnumerable? People => Context?.People

.Include(p => p.Department)

.Include(p => p.Location);

public string GetEditUrl(long id) => $"/person/{id}";

}
```

清单 35-12 在 Blazor 文件夹的 `PeopleList.razor` 文件中添加导航链接

Razor 组件不支持在属性值中混合使用静态内容和 Razor 表达式。因此，我定义了`GetEditUrl`方法来为每个`Person`对象生成导航 URL，调用该方法来生成`NavLink href`属性的值。

重启 ASP.NET Core，请求`http://localhost:5000/people`，然后点击其中一个“Edit”按钮。浏览器将导航到新的 URL，而无需重新加载 HTML 文档，并显示由`PersonDisplay`组件生成的占位符内容，如图 35-5 所示，该图展示了组件如何从路由系统接收数据。

![img/338050_9_En_35_Fig5_HTML.png](img/338050_9_En_35_Fig5_HTML.png)

**图 35-5** 在 Razor 组件中从路由系统接收数据

## 使用布局定义通用内容

布局是为 Razor 组件提供通用内容的模板组件。要创建布局，请在`Blazor`文件夹中添加一个名为`NavLayout.razor`的 Razor 组件，并添加清单 35-13 所示的内容。

```
@inherits LayoutComponentBase

@foreach (string key in NavLinks.Keys) {

@key

}

@Body

@code {

public Dictionary NavLinks

= new Dictionary {

{"People", "/people" },

{"Departments", "/depts" },

{"Details", "/person" }

};

}
```

清单 35-13 Blazor 文件夹中 `NavLayout.razor` 文件的内容

布局使用 `@inherits` 表达式来指定 `LayoutComponentBase` 类作为 Razor 组件生成的类的基类。`LayoutComponentBase` 类定义了一个名为 `Body` 的 `RenderFragment` 类，用于指定布局显示的通用内容中来自组件的内容。在此示例中，布局组件创建了一个网格布局，为应用程序中的每个组件显示一组 `NavLink` 组件。`NavLink` 组件配置了两个新属性，如表 35-4 所述。

**表 35-4** `NavLink` 配置属性

| 名称 | 描述 |
| --- | --- |
| `ActiveClass` | 此属性指定一个或多个 CSS 类，当当前 URL 与 `href` 属性值匹配时，`NavLink` 组件渲染的锚点元素将添加这些类。 |
| `Match` | 此属性使用 `NavLinkMatch` 枚举中的值指定当前 URL 如何与 `href` 属性匹配。其值包括 `Prefix`（如果 `href` 匹配 URL 的开头，则视为匹配）和 `All`（要求整个 URL 相同）。 |

`NavLink` 组件配置为使用 `Prefix` 匹配，并在匹配时将其渲染的锚点元素添加到 Bootstrap 的 `btn-primary` 和 `text-white` 类中。

## 应用布局

有三种方式可以应用布局。组件可以使用 `@layout` 表达式选择自己的布局。父组件可以通过将子组件包裹在内置的 `LayoutView` 组件中，为其子组件应用布局。可以通过设置 `RouteView` 组件的 `DefaultLayout` 属性，将布局应用于所有组件，如清单 35-14 所示。

```
未找到匹配路由
```

**清单 35-14** 在 `Blazor` 文件夹的 `Routed.razor` 文件中应用布局

重启 ASP.NET Core 并请求 `http://localhost:5000/people`。布局将显示，并包含 `PeopleList` 组件渲染的内容。布局左侧的导航按钮可用于在应用程序中导航，如图 35-6 所示。

![](img/338050_9_En_35_Fig6_HTML.png)

**图 35-6** 使用布局组件

> **注意**
> 如果你请求 `http://localhost:5000`，你将看到 `PeopleList` 组件的内容，但相应的导航按钮不会高亮显示。我将在本章后面向你展示如何解决此问题。

## 理解组件生命周期方法

Razor 组件具有明确定义的生命周期，通过组件可以实现的方法来表示，以接收关键转换的通知。表 35-5 描述了生命周期方法。

**表 35-5** Razor 组件生命周期方法

| 名称 | 描述 |
| --- | --- |
| `OnInitialized()` / `OnInitializedAsync()` | 这些方法在组件首次初始化时调用。 |
| `OnParametersSet()` / `OnParametersSetAsync()` | 这些方法在应用了带有 `Parameter` 属性的属性值后调用。 |
| `ShouldRender()` | 此方法在组件内容渲染之前调用，以更新呈现给用户的内容。如果该方法返回 `false`，则组件内容将不会渲染，并且更新被抑制。此方法不会抑制组件的初始渲染。 |
| `OnAfterRender(first)` / `OnAfterRenderAsync(first)` | 此方法在组件内容渲染后调用。当 Blazor 执行组件的初始渲染时，`bool` 参数为 `true`。 |

使用 `OnInitialized` 或 `OnParameterSet` 方法对于设置组件的初始状态非常有用。上一节中定义的布局不处理默认 URL，因为 `NavLink` 组件仅匹配单个 URL。`DepartmentList` 组件也存在同样的问题，可以通过 `/departments` 和 `/depts` 路径请求该组件。

### 理解路由组件的生命周期

使用 URL 路由时，当 URL 更改时，组件可能会从显示中移除。组件可以实现 `System.IDisposable` 接口，Blazor 将在组件被移除时调用该方法。

创建匹配多个 URL 的组件需要使用生命周期方法。为了理解原因，在 `Blazor` 文件夹中添加一个名为 `MultiNavLink.razor` 的 Razor 组件，内容如清单 35-15 所示。

```
@ChildContent

@code {

    [Inject]
    public NavigationManager? NavManager { get; set; }

    [Parameter]
    public IEnumerable<string> Href { get; set; } = Enumerable.Empty<string>();

    [Parameter]
    public string Class { get; set; } = string.Empty;

    [Parameter]
    public string ActiveClass { get; set; } = string.Empty;

    [Parameter]
    public NavLinkMatch? Match { get; set; }

    public NavLinkMatch ComputedMatch { get =>
        Match ?? (Href.Count() == 1 ? NavLinkMatch.Prefix : NavLinkMatch.All); }

    [Parameter]
    public RenderFragment? ChildContent { get; set; }

    public string ComputedClass { get; set; } = string.Empty;

    public void HandleClick() {
        NavManager?.NavigateTo(Href.First());
    }

    private void CheckMatch(string currentUrl) {
        string path = NavManager!.ToBaseRelativePath(currentUrl);
        path = path.EndsWith("/") ? path.Substring(0, path.Length - 1) : path;
        bool match = Href.Any(href => ComputedMatch == NavLinkMatch.All
            ? path == href : path.StartsWith(href));
        ComputedClass = match ? $"{Class} {ActiveClass}" : Class;
    }

    protected override void OnParametersSet() {
        ComputedClass = Class;
        NavManager!.LocationChanged += (sender, arg) => CheckMatch(arg.Location);
        Href = Href.Select(h => h.StartsWith("/") ? h.Substring(1) : h);
        CheckMatch(NavManager!.Uri);
    }
}
```

**清单 35-15** `Blazor` 文件夹中 `MultiNavLink.razor` 文件的内容

此组件的工作方式与常规 `NavLink` 相同，但接受一个路径数组进行匹配。该组件依赖于 `OnParametersSet` 生命周期方法，因为需要一些初始设置，而这些设置只有在将值分配给带有 `Parameter` 属性的属性后才能执行，例如提取各个路径。此组件通过监听 `NavigationManager` 类定义的 `LocationChanged` 事件来响应当前 URL 的变化。事件的 `Location` 属性为组件提供当前 URL，用于更改锚点元素的类。清单 35-16 在布局中应用了新组件。

> **提示**
> 请注意，我已移除了清单 35-14 中的 `Match` 属性。新组件支持此属性，但默认根据通过 `href` 属性接收的路径数量进行匹配。

```
@inherits LayoutComponentBase

@foreach (string key in NavLinks.Keys) {
    <NavLink class="btn btn-outline-primary" href="@key">@key</NavLink>
}

@Body

@code {
    public Dictionary<string, string[]> NavLinks
        = new Dictionary<string, string[]> {
            {"People", new string[] {"/people", "/" } },
            {"Departments", new string[] {"/depts", "/departments" } },
            {"Details", new string[] { "/person" } }
        };
}
```

**清单 35-16** 在 `Blazor` 文件夹的 `NavLayout.razor` 文件中应用新组件

重启 ASP.NET Core 并请求 `http://localhost:5000` 和 `http://localhost:5000/departments`。两个 URL 都会被识别，并且相应的导航按钮会高亮显示，如图 35-7 所示。

![](img/338050_9_En_35_Fig7_HTML.png)

**图 35-7** 使用生命周期方法

## 将生命周期方法用于异步任务

### 生命周期方法与组件交互

生命周期方法同样适用于执行那些可能在组件初始内容渲染完成后才完成的任务，例如查询数据库。清单 35-17 替换了 `PersonDisplay` 组件中的占位内容，并使用生命周期方法通过接收到的参数值来查询数据库。

```razor
@page "/person"

@page "/person/{id:long}"

@if (Person == null) {

    <p>加载中...</p>

} else {

    <div>

        编号: @Person.PersonId<br />

        姓氏: @Person.Surname<br />

        名字: @Person.Firstname<br />

    </div>

}

<button @onclick="(() => HandleClick(false))">上一个</button>

<button @onclick="(() => HandleClick(true))">下一个</button>

@code {

    [Inject]

    public DataContext? Context { get; set; }

    [Inject]

    public NavigationManager? NavManager { get; set; }

    [Parameter]

    public long Id { get; set; } = 0;

    public Person? Person { get; set; }

    protected async override Task OnParametersSetAsync() {

        await Task.Delay(1000);

        if (Context != null) {

            Person = await Context.People.FirstOrDefaultAsync(p => p.PersonId == Id)

                ?? new Person();

        }

    }

    public void HandleClick(bool increment) {

        Person = null;

        NavManager?.NavigateTo($"/person/{(increment ? Id + 1 : Id - 1)}");

    }

}
```

*清单 35-17：在 Blazor 文件夹的 PersonDisplay.razor 文件中查询数据*

组件在参数值设置完成之前无法查询数据库，因此 `Person` 属性的值是在 `OnParametersSetAsync` 方法中获取的。由于数据库与 ASP.NET Core 服务器并行运行，我在查询数据库之前添加了一秒的延迟，以帮助强调组件的工作方式。

在查询完成之前，`Person` 属性的值为 `null`，此时它要么是一个表示查询结果的对象，要么在查询无结果时是一个新的 `Person` 对象。当 `Person` 对象为 `null` 时，会显示一条加载消息。

重启 ASP.NET Core 并请求 `http://localhost:5000`。点击表格中显示的某个“编辑”按钮，`PersonDisplay` 组件将显示数据摘要。点击“上一个”和“下一个”按钮，查询具有相邻主键值的对象，产生如图 35-8 所示的结果。

![](img/338050_9_En_35_Fig8_HTML.png)

*图 35-8：在组件中执行异步任务*

请注意，Blazor 在向用户显示内容之前，不会等待 `OnParametersSetAsync` 方法中执行的 `Task` 完成，这就是为什么当 `Person` 属性为 `null` 时，加载消息很有用。一旦 `Task` 完成并且为 `Person` 属性分配了一个值，组件的视图会自动重新渲染，并且更改会通过持久的 HTTP 连接发送到浏览器以显示给用户。

### 管理组件交互

大多数组件通过参数和事件协同工作，允许用户的交互驱动应用程序的更改。Blazor 还提供了用于管理组件交互的高级选项，我将在以下部分中介绍。

#### 使用对子组件的引用

父组件可以获取对子组件的引用，并使用它来访问子组件定义的属性和方法。作为准备，清单 35-18 为 `MultiNavLink` 组件添加了一个禁用状态。

```razor
@if (Enabled) {

    @ChildContent

} else {

    @("已禁用")

}

@code {

    [Inject]

    public NavigationManager? NavManager { get; set; }

    [Parameter]

    public IEnumerable<string> Href { get; set; } = Enumerable.Empty<string>();

    [Parameter]

    public string Class { get; set; } = string.Empty;

    [Parameter]

    public string ActiveClass { get; set; } = string.Empty;

    [Parameter]

    public string DisabledClasses { get; set; } = string.Empty;

    [Parameter]

    public NavLinkMatch? Match { get; set; }

    public NavLinkMatch ComputedMatch { get =>

        Match ?? (Href.Count() == 1 ? NavLinkMatch.Prefix : NavLinkMatch.All); }

    [Parameter]

    public RenderFragment? ChildContent { get; set; }

    public string ComputedClass { get; set; } = string.Empty;

    public void HandleClick() {

        NavManager?.NavigateTo(Href.First());

    }

    private void CheckMatch(string currentUrl) {

        string path = NavManager!.ToBaseRelativePath(currentUrl);

        path = path.EndsWith("/") ? path.Substring(0, path.Length - 1) : path;

        bool match = Href.Any(href => ComputedMatch == NavLinkMatch.All

            ? path == href : path.StartsWith(href));

        if (!Enabled) {

            ComputedClass = DisabledClasses;

        } else {

            ComputedClass = match ? $"{Class} {ActiveClass}" : Class;

        }

    }

    protected override void OnParametersSet() {

        ComputedClass = Class;

        NavManager!.LocationChanged += (sender, arg) => CheckMatch(arg.Location);

        Href = Href.Select(h => h.StartsWith("/") ? h.Substring(1) : h);

        CheckMatch(NavManager!.Uri);

    }

    private bool Enabled { get; set; } = true;
```

## 在 Blazor 文件夹的 MultiNavLink.razor 文件中添加功能

```csharp
public void SetEnabled(bool enabled) {
    Enabled = enabled;
    CheckMatch(NavManager!.Uri);
}
```

*清单 35-18：在 Blazor 文件夹的 `MultiNavLink.razor` 文件中添加功能*

在清单 35-19 中，我更新了共享布局，使其保留对 `MultiNavLink` 组件的引用以及一个切换其 `Enabled` 属性值的 `button`。

```razor
@inherits LayoutComponentBase

@foreach (string key in NavLinks.Keys) {
    <MultiNavLink @ref="Refs[key]" Href="NavLinks[key]">@key</MultiNavLink>
}

<button @onclick="ToggleLinks">切换链接</button>

@Body

@code {
    public Dictionary<string, string[]> NavLinks
        = new Dictionary<string, string[]> {
            {"人员", new string[] {"/people", "/" } },
            {"部门", new string[] {"/depts", "/departments" } },
            {"详情", new string[] { "/person" } }
        };

    public Dictionary<string, MultiNavLink> Refs
        = new Dictionary<string, MultiNavLink>();

    private bool LinksEnabled = true;

    public void ToggleLinks() {
        LinksEnabled = !LinksEnabled;
        foreach (MultiNavLink link in Refs.Values) {
            link.SetEnabled(LinksEnabled);
        }
    }
}
```

*清单 35-19：在 Blazor 文件夹的 `NavLayout.razor` 文件中保留引用*

对组件的引用是通过添加 `@ref` 属性并指定应将组件分配到的字段或属性的名称来创建的。由于 `MultiNavLink` 组件是在由 `Dictionary` 驱动的 `@foreach` 循环中创建的，因此保留引用的最简单方法也是使用 `Dictionary`，如下所示：

```razor
<MultiNavLink @ref="Refs[key]" Href="NavLinks[key]">@key</MultiNavLink>
```

每创建一个 `MultiNavLink` 组件，它就会被添加到 `Refs` 字典中。Razor 组件被编译成标准的 C# 类，这意味着 `MultiNavLink` 组件的集合就是 `MultiNavLink` 对象的集合。

```csharp
public Dictionary<string, MultiNavLink> Refs
    = new Dictionary<string, MultiNavLink>();
```

重启 ASP.NET Core，请求 `http://localhost:5000`，然后点击“切换链接”按钮。事件处理程序调用 `ToggleLinks` 方法，该方法会设置每个 `MultiNavLink` 组件的 `Enabled` 属性值，如图 35-9 所示。

![图 35-9：保留对组件的引用](img/338050_9_En_35_Fig9_HTML.png)

*图 35-9：保留对组件的引用*

**警告**

只有在组件的内容被渲染并且 `OnAfterRender`/`OnAfterRenderAsync` 生命周期方法被调用之后，才能使用引用。这使得引用非常适合在事件处理程序中使用，但不适用于较早的生命周期方法。

### 从其他代码与组件交互

组件可以被 ASP.NET Core 应用程序中的其他代码使用，从而在复杂项目的各部分之间实现更丰富的交互。清单 35-20 修改了 `MultiNavLink` 组件中的方法，使其能够被 ASP.NET Core 应用程序的其他部分调用，以启用和禁用导航。

```razor
@if (Enabled) {
    @ChildContent
} else {
    @("Disabled")
}

@code {
    // ...为简洁起见，省略了其他属性和方法...
    private bool Enabled { get; set; } = true;

    public void SetEnabled(bool enabled) {
        InvokeAsync(() => {
            Enabled = enabled;
            CheckMatch(NavManager!.Uri);
            StateHasChanged();
        });
    }
}
```

**清单 35-20** 替换 `Blazor` 文件夹中 `MultiNavLink.razor` 文件里的一个方法

Razor 组件提供了两种用于在 Blazor 环境外部调用的代码中的方法，如表 35-6 所述。

**表 35-6** Razor 组件外部调用方法

| 名称 | 描述 |
| --- | --- |
| `InvokeAsync(func)` | 此方法用于在 Blazor 环境内部执行一个函数。 |
| `StateHasChanged()` | 当在正常生命周期之外发生更改时调用此方法，如下一节所示。 |

`InvokeAsync` 方法用于在 Blazor 环境内部调用一个函数，确保更改被正确处理。当所有更改都已应用时，会调用 `StateHasChanged` 方法，触发 Blazor 更新，并确保更改反映在组件的输出中。

为了创建一个在整个应用程序中都可用的服务，请创建 `Advanced/Services` 文件夹，并向其中添加一个名为 `ToggleService.cs` 的类文件，其代码如清单 35-21 所示。

```csharp
using Advanced.Blazor;

namespace Advanced.Services {
    public class ToggleService {
        private List<MultiNavLink> components = new List<MultiNavLink>();
        private bool enabled = true;

        public void EnrolComponents(IEnumerable<MultiNavLink> comps) {
            components.AddRange(comps);
        }

        public bool ToggleComponents() {
            enabled = !enabled;
            components.ForEach(c => c.SetEnabled(enabled));
            return enabled;
        }
    }
}
```

**清单 35-21** `Services` 文件夹中 `ToggleService.cs` 文件的内容

此服务管理一个组件集合，并在其 `ToggleComponents` 方法被调用时，对所有组件调用 `SetEnabled` 方法。此服务中没有任何特定于 Blazor 的内容，它依赖于 Razor 组件文件编译时生成的 C# 类。清单 35-22 更新了应用程序配置，将 `ToggleService` 类配置为单例服务。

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
builder.Services.AddSingleton<Advanced.Services.ToggleService>();

var app = builder.Build();

app.UseStaticFiles();
app.MapControllers();
app.MapControllerRoute("controllers",
```

# 将 JavaScript 集成到 Blazor 应用程序中

## 使用 JavaScript 与组件交互

Blazor 提供了一系列用于 JavaScript 与服务器端 C# 代码交互的工具，如下列章节所述。

### 从组件调用 JavaScript 函数

为准备这些示例，请向 `wwwroot` 文件夹添加一个名为 `interop.js` 的 JavaScript 文件，并添加清单 35-25 所示的代码。

```javascript
function addTableRows(colCount) {
    let elem = document.querySelector("tbody");
    let row = document.createElement("tr");
    elem.append(row);
    for (let i = 0; i < colCount; i++) {
        let cell = document.createElement("td");
        cell.innerText = "New Elements"
        row.append(cell);
    }
}
```

`清单 35-25` `wwwroot` 文件夹中 `interop.js` 文件的内容

JavaScript 代码使用浏览器提供的 API 来定位一个 `tbody` 元素（该元素表示表格的主体），并添加一个新行，其中包含由函数参数指定数量的单元格。

要将 JavaScript 文件集成到应用程序中，请将清单 35-26 所示的元素添加到 `_Host` Razor 页面中，该页面已被配置为将 Blazor 应用程序交付给浏览器的回退页面。

```html
@page "/"
@{ Layout = null; }
@ViewBag.Title
```

`清单 35-26` 在 `Pages` 文件夹的 `_Host.cshtml` 文件中添加元素

清单 35-27 修改了 `PersonDisplay` 组件，使其渲染一个按钮，当触发 `onclick` 事件时调用 JavaScript 函数。我还移除了之前为了演示组件生命周期方法而添加的延迟。

```razor
@page "/person"
@page "/person/{id:long}"

@if (Person == null) {
    <h6 class="bg-info text-white p-2">加载中...</h6>
} else {
    <h6 class="bg-info text-white p-2">Id: @Person.PersonId</h6>
    <h6 class="bg-info text-white p-2">Surname: @Person.Surname</h6>
    <h6 class="bg-info text-white p-2">Firstname: @Person.Firstname</h6>
}
<button class="btn btn-outline-primary" @onclick="HandleClick">调用 JS 函数</button>

@code {
    [Inject]
    public DataContext? Context { get; set; }

    [Inject]
    public NavigationManager? NavManager { get; set; }

    [Inject]
    public IJSRuntime? JSRuntime { get; set; }

    [Parameter]
    public long Id { get; set; } = 0;

    public Person? Person { get; set; }

    protected override async Task OnInitializedAsync() {
        await Task.Delay(500);
        Person = await Context!.People
            .Include(p => p.Department)
            .Include(p => p.Location)
            .FirstOrDefaultAsync(p => p.PersonId == Id) ?? new Person();
    }

    public async Task HandleClick() {
        if (JSRuntime != null) {
            await JSRuntime.InvokeVoidAsync("addTableRows", 3);
        }
    }
}
```

`清单 35-27` 在 `Blazor` 文件夹的 `PersonDisplay.razor` 文件中调用 JavaScript 函数

清单 35-22 在 `Advanced` 文件夹的 `Program.cs` 文件中配置服务

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext<DataContext>(opts =>
    opts.UseSqlServer(builder.Configuration["ConnectionStrings:AppData"]));
builder.Services.AddScoped<ToggleService>();

var app = builder.Build();

app.UseStaticFiles();
app.UseRouting();

app.MapControllerRoute("controllers",
    "controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);

app.Run();
```

清单 35-23 更新了 Blazor 布局，以便保留对 `MultiNavLink` 组件的引用，并将其注册到新服务中。

```razor
@inherits LayoutComponentBase
@using Advanced.Services

<div class="container-fluid">
    <div class="row">
        <div class="col-3">
            @foreach (string key in NavLinks.Keys) {
                <MultiNavLink @key="@key"
                    Href="@NavLinks[key][0]"
                    Enabled="@(Refs.ContainsKey(key) && Refs[key].Enabled)">
                    @key
                </MultiNavLink>
            }
            <button class="btn btn-outline-primary btn-sm mt-2"
                    @onclick="ToggleLinks">
                Toggle Links
            </button>
        </div>
        <div class="col">
            @Body
        </div>
    </div>
</div>

@code {
    [Inject]
    public ToggleService? Toggler { get; set; }

    public Dictionary<string, string[]> NavLinks
        = new Dictionary<string, string[]> {
            {"People", new string[] {"/people", "/" } },
            {"Departments", new string[] {"/depts", "/departments" } },
            {"Details", new string[] { "/person" } }
        };

    public Dictionary<string, ComponentReference<MultiNavLink>> Refs
        = new Dictionary<string, ComponentReference<MultiNavLink>>();

    //private bool LinksEnabled = true;

    protected override void OnAfterRender(bool firstRender) {
        if (firstRender && Toggler != null) {
            Toggler.EnrolComponents(Refs.Values);
        }
    }

    public void ToggleLinks() {
        Toggler?.ToggleComponents();
    }
}
```

`清单 35-23` 在 `Blazor` 文件夹的 `NavLayout.razor` 文件中使用服务

如前一节所述，组件引用在内容渲染完成之后才可用。清单 35-23 使用 `OnAfterRender` 生命周期方法将组件引用注册到通过依赖注入接收的服务中。

最后一步是从 ASP.NET Core 应用程序的不同部分使用该服务。清单 35-24 向 `Home` 控制器添加了一个简单的操作方法，该方法每次处理请求时都会调用 `ToggleService.ToggleComponents` 方法。

```csharp
using Advanced.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Advanced.Services;

namespace Advanced.Controllers {
    public class HomeController : Controller {
        private DataContext context;
        private ToggleService toggleService;

        public HomeController(DataContext dbContext, ToggleService ts) {
            context = dbContext;
            toggleService = ts;
        }

        public IActionResult Index([FromQuery] string selectedCity) {
            return View(new PeopleListViewModel {
                People = context.People
                    .Include(p => p.Department).Include(p => p.Location),
                Cities = context.Locations.Select(l => l.City).Distinct(),
                SelectedCity = selectedCity
            });
        }

        public string Toggle() => $"Enabled: { toggleService.ToggleComponents() }";
    }

    public class PeopleListViewModel {
        public IEnumerable<Person> People { get; set; } = Enumerable.Empty<Person>();
        public IEnumerable<string> Cities { get; set; } = Enumerable.Empty<string>();
        public string SelectedCity { get; set; } = String.Empty;

        public string GetClass(string? city) =>
            SelectedCity == city ? "bg-info text-white" : "";
    }
}
```

`清单 35-24` 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加操作方法

重启 ASP.NET Core 并请求 `http://localhost:5000`。打开一个单独的浏览器窗口并请求 `http://localhost:5000/controllers/home/toggle`。当 ASP.NET Core 应用程序处理第二个请求时，操作方法将使用该服务，该服务会切换导航按钮的状态。每次请求 `/controllers/home/toggle` 时，导航按钮的状态都会改变，如图 35-10 所示。

![img/338050_9_En_35_Fig10_HTML.png](img/338050_9_En_35_Fig10_HTML.png)

`图 35-10` 调用组件方法

## 调用 JavaScript 函数

调用 JavaScript 函数是通过 `IJSRuntime` 接口完成的，组件通过依赖注入接收该接口。该服务作为 Blazor 配置的一部分自动创建，并提供表 35-7 中描述的方法。

**表 35-7** `IJSRuntime` 方法

| 名称 | 描述 |
| --- | --- |
| `InvokeAsync<T>(name, args)` | 此方法使用提供的参数调用指定的函数。结果类型由泛型类型参数指定。 |
| `InvokeVoidAsync(name, args)` | 此方法调用一个不产生结果的函数。 |

在清单 35-27 中，我使用 `InvokeVoidAsync` 方法调用 `addTableRows` JavaScript 函数，并为函数参数提供了一个值。重启 ASP.NET Core，导航到 `http://localhost:5000/person/1`，然后点击**调用 JS 函数**按钮。Blazor 将调用 JavaScript 函数，该函数会在表格末尾添加一行，如图 35-11 所示。

![](img/338050_9_En_35_Fig11_HTML.png)

**图 35-11** 调用 JavaScript 函数

```csharp
public IJSRuntime? JSRuntime { get; set; }

[Parameter]
public long Id { get; set; } = 0;

public Person? Person { get; set; }

protected async override Task OnParametersSetAsync() {
    //await Task.Delay(1000);
    if (Context != null) {
        Person = await Context.People.FirstOrDefaultAsync(p => p.PersonId == Id)
            ?? new Person();
    }
}

public async Task HandleClick() {
    await JSRuntime!.InvokeVoidAsync("addTableRows", 2);
}
```

清单 35-27 在 Blazor 文件夹的 `PersonDisplay.razor` 文件中调用 JavaScript 函数

## 保留对 HTML 元素的引用

Razor 组件可以保留对它们创建的 HTML 元素的引用，并将这些引用传递给 JavaScript 代码。清单 35-28 更改了上一个示例中的 JavaScript 函数，使其操作通过参数接收的 HTML 元素。

```javascript
function addTableRows(colCount, elem) {
    //let elem = document.querySelector("tbody");
    let row = document.createElement("tr");
    elem.parentNode.insertBefore(row, elem);
    for (let i = 0; i < colCount; i++) {
        let cell = document.createElement("td");
        cell.innerText = "New Elements"
        row.append(cell);
    }
}
```

清单 35-28 在 `wwwroot` 文件夹的 `interop.js` 文件中定义参数

在清单 35-29 中，`PersonDisplay` 组件保留了对它创建的某个 HTML 元素的引用，并将其作为参数传递给 JavaScript 函数。

```razor
@page "/person"
@page "/person/{id:long}"

@if (Person == null) {
    <p>加载中...</p>
} else {
    <p>Id: @Person.PersonId</p>
    <p>Surname: @Person.Surname</p>
    <p>Firstname: @Person.Firstname</p>
    <button @onclick="HandleClick">调用 JS 函数</button>
}

@code {
    [Inject]
    public DataContext? Context { get; set; }

    [Inject]
    public NavigationManager? NavManager { get; set; }

    [Inject]
    public IJSRuntime? JSRuntime { get; set; }

    [Parameter]
    public long Id { get; set; } = 0;

    public Person? Person { get; set; }

    protected async override Task OnParametersSetAsync() {
        //await Task.Delay(1000);
        if (Context != null) {
            Person = await Context.People.FirstOrDefaultAsync(p => p.PersonId == Id)
                ?? new Person();
        }
    }

    public ElementReference RowReference { get; set; }

    public async Task HandleClick() {
        await JSRuntime!.InvokeVoidAsync("addTableRows", 2, RowReference);
    }
}
```

清单 35-29 在 Blazor 文件夹的 `PersonDisplay.razor` 文件中保留引用

`@ref` 属性将 HTML 元素分配给一个属性，其类型必须是 `ElementReference`。重启 ASP.NET Core，请求 `http://localhost:5000/person/1`，然后点击**调用 JS 函数**按钮。`ElementReference` 属性的值通过 `InvokeVoidAsync` 方法作为参数传递给 JavaScript 函数，产生如图 35-12 所示的结果。

![](img/338050_9_En_35_Fig12_HTML.png)

**图 35-12** 保留对 HTML 元素的引用

> **注意：** 对常规 HTML 元素的引用的唯一用途是将其传递给 JavaScript 函数。请使用前面章节描述的绑定和事件功能与组件渲染的元素进行交互。

## 从 JavaScript 调用组件方法

从 JavaScript 调用 C# 方法的基本方法是使用 `static` 方法。清单 35-30 向 `MultiNavLink` 组件添加了一个更改启用状态的静态方法。

```razor
@if (Enabled) {
    @ChildContent
} else {
    @("Disabled")
}

@code {
    // ...为简洁起见，省略了其他方法和属性...

    [JSInvokable]
    public static void ToggleEnabled() => ToggleEvent?.Invoke(null, new EventArgs());

    private static event EventHandler? ToggleEvent;

    protected override void OnInitialized() {
        ToggleEvent += (sender, args) => SetEnabled(!Enabled);
    }
}
```

清单 35-30 在 Blazor 文件夹的 `MultiNavLink.razor` 文件中引入静态成员

静态方法必须使用 `JSInvokable` 属性进行修饰，然后才能从 JavaScript 代码中调用。使用 `static` 方法的主要限制是难以更新单个组件，因此我定义了一个 `static` 事件，组件的每个实例都将处理该事件。该事件名为 `ToggleEvent`，由将从 JavaScript 调用的静态方法触发。为了监听该事件，我使用了 `OnInitialized` 生命周期事件。当接收到事件时，通过实例方法 `SetEnabled` 切换组件的启用状态，该方法使用了在 Blazor 外部进行更改时所需的 `InvokeAsync` 和 `StateHasChanged` 方法。

清单 35-31 向 JavaScript 文件添加了一个函数，该函数创建一个按钮元素，点击该按钮时会调用静态 C# 方法。

```javascript
function addTableRows(colCount, elem) {
    //let elem = document.querySelector("tbody");
    let row = document.createElement("tr");
    elem.parentNode.insertBefore(row, elem);
    for (let i = 0; i < colCount; i++) {
        let cell = document.createElement("td");
        cell.innerText = "New Elements"
        row.append(cell);
    }
}
```

# 从 JavaScript 函数调用组件方法

清单 35-31 在 `wwwroot` 文件夹的 `interop.js` 文件中添加函数。

```javascript
cell.innerText = "New Elements"

row.append(cell);

}

let buttons = document.getElementsByTagName("button");

let button = buttons[0];

let newButton = document.createElement("button");

newButton.innerText = "Toggle";

button.parentNode.insertBefore(newButton, button.nextSibling);

newButton.onclick = () => DotNet.invokeMethodAsync("Advanced", "ToggleEnabled");

}
```

新函数定位一个现有的 `button` 元素，并在其后添加一个新按钮。当点击该按钮时，会调用组件方法，如下所示：

```javascript
...

button.onclick = () => DotNet.invokeMethodAsync("Advanced", "ToggleEnabled");

...
```

务必密切关注用于 C# 方法的 JavaScript 函数的大小写：它是 `DotNet`，后跟一个句点，然后是 `invokeMethodAsync`，其中 `i` 是小写。参数是程序集的名称和静态方法的名称。（不需要组件的名称。）

`button` 元素在清单 35-31 中查找的函数，直到 Blazor 为用户渲染内容后才可用。因此，清单 35-32 在 `NavLayout` 组件定义的 `OnAfterRenderAsync` 方法中添加了一条语句，仅在内容渲染完成后才调用 JavaScript 函数。（`NavLayout` 组件是 `MultiNavLink` 组件的父级，当调用 `static` 方法时，这些组件将受到影响，并且这允许我确保 JavaScript 函数仅被调用一次。）

清单 35-32 在 Blazor 文件夹的 `NavLayout.razor` 文件中调用 JavaScript 函数。

```razor
...

@code {

[Inject]

public ToggleService? Toggler { get; set; }

[Inject]

public IJSRuntime? JSRuntime { get; set; }

public Dictionary<string, string[]> NavLinks

= new Dictionary<string, string[]> {

{"People", new string[] {"/people", "/" } },

{"Departments", new string[] {"/depts", "/departments" } },

{"Details", new string[] { "/person" } }

};

public Dictionary<string, ElementReference> Refs

= new Dictionary<string, ElementReference>();

protected async override Task OnAfterRenderAsync(bool firstRender) {

if (firstRender && Toggler != null) {

Toggler.EnrolComponents(Refs.Values);

await JSRuntime!.InvokeVoidAsync("createToggleButton");

}

}

public void ToggleLinks() {

Toggler?.ToggleComponents();

}

}

...
```

重启 ASP.NET Core 并请求 `http://localhost:5000`。一旦 Blazor 渲染完其内容，JavaScript 函数将被调用并创建一个新按钮。点击该按钮会调用 `static` 方法，触发事件以切换导航按钮的状态，并导致 Blazor 更新，如图 35-13 所示。

![图 35-13 从 JavaScript 调用组件方法](img/338050_9_En_35_Fig13_HTML.png)

## 从 JavaScript 函数调用实例方法

上一个示例的部分复杂性来自于响应 `static` 方法以更新 Razor 组件对象。另一种方法是向 JavaScript 代码提供实例方法的引用，然后它可以直接调用该方法。

第一步是将 `JSInvokable` 属性添加到 JavaScript 代码将要调用的方法上。我将调用 `ToggleService` 类定义的 `ToggleComponents` 方法，如清单 35-33 所示。

清单 35-33 在 Services 文件夹的 `ToggleService.cs` 文件中应用属性。

```csharp
using Advanced.Blazor;

using Microsoft.JSInterop;

namespace Advanced.Services {

public class ToggleService {

private List<IToggleable> components = new List<IToggleable>();

private bool enabled = true;

public void EnrolComponents(IEnumerable<IToggleable> comps) {

components.AddRange(comps);

}

[JSInvokable]

public bool ToggleComponents() {

enabled = !enabled;

components.ForEach(c => c.SetEnabled(enabled));

return enabled;

}

}

}
```

下一步是向 JavaScript 函数提供其方法将被调用的对象的引用，如清单 35-34 所示。

清单 35-34 在 Blazor 文件夹的 `NavLayout.razor` 文件中提供实例。

```razor
...

protected async override Task OnAfterRenderAsync(bool firstRender) {

if (firstRender && Toggler != null) {

Toggler.EnrolComponents(Refs.Values);

await JSRuntime!.InvokeVoidAsync("createToggleButton",

DotNetObjectReference.Create(Toggler));

}

}

...
```

`DotNetObjectReference.Create` 方法创建一个对象的引用，该引用作为参数通过 `JSRuntime.InvokeVoidAsync` 方法传递给 JavaScript 函数。最后一步是在 JavaScript 中接收对象引用，并在点击按钮元素时调用其方法，如清单 35-35 所示。

清单 35-35 在 `wwwroot` 文件夹的 `interop.js` 文件中调用 C# 方法。

```javascript
function addTableRows(colCount, elem) {

//let elem = document.querySelector("tbody");

let row = document.createElement("tr");

elem.parentNode.insertBefore(row, elem);

for (let i = 0; i < colCount; i++) {

let cell = document.createElement("td");

row.append(cell);

}

}

function createToggleButton(toggleServiceRef) {

let buttons = document.getElementsByTagName("button");

let button = buttons[0];

let newButton = document.createElement("button");

newButton.innerText = "Toggle";

button.parentNode.insertBefore(newButton, button.nextSibling);

newButton.onclick = () => toggleServiceRef.invokeMethodAsync("ToggleComponents");

}
```

JavaScript 函数接收对 C# 对象的引用作为参数，并使用 `invokeMethodAsync` 调用其方法，将方法名称指定为参数。（也可以提供方法的参数，但在此示例中不需要。）重启 ASP.NET Core，请求 `http://localhost:5000`，然后点击 JS Toggle 按钮。结果与图 35-13 所示相同，但组件中的更改是通过 `ToggleService` 对象管理的。

## 总结

在本章中，我解释了组件如何与路由结合，以根据当前 URL 更改显示给用户的内容。我描述了组件生命周期以及它在每个阶段可以实现的方法，最后我通过解释从 Blazor 外部调用组件方法的不同方式（包括与 JavaScript 的互操作性）来结束本章。在下一章中，我将描述 Blazor 为 HTML 表单提供的功能。

## 36. Blazor 表单与数据

在本章中，我将描述 Blazor 为处理 HTML 表单提供的功能，包括对数据验证的支持。我介绍了 Blazor 提供的内置组件，并向您展示如何使用它们。在本章中，我还解释了 Blazor 模型如何导致 Entity Framework Core 出现意外结果，并向您展示如何解决这些问题。我通过创建一个用于创建、读取、更新和删除数据（CRUD 操作）的简单表单应用程序来结束本章，并解释如何扩展 Blazor 表单功能以改善用户体验。表 36-1 将 Blazor 表单功能置于上下文中。

表 36-1 Blazor 表单功能背景

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | Blazor 提供了一组内置组件，为用户呈现一个易于验证的表单。 |
| 为什么它们有用？ | 表单仍然是 Web 应用程序的核心构建块之一，这些组件提供了大多数项目中都会需要的功能。 |
| 如何使用它们？ | `EditForm` 组件用作各个表单字段组件的父级。 |
| 是否有陷阱或限制？ | Entity Framework Core 和 Blazor 协同工作时可能会出现问题，这些问题在使用表单时尤其明显。 |
| 是否有替代方案？ | 您可以创建自己的表单组件和验证功能，尽管本章描述的功能适用于大多数项目，并且正如我所演示的，可以轻松扩展。 |

表 36-2 总结了本章内容。

表 36-2 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建 HTML 表单 | 使用 `EditForm` 和 `Input*` 组件。 | 7–9, 13 |
| 验证数据 | 使用标准验证属性和 `EditForm` 组件发出的事件。 | 10–12 |
| 丢弃未保存的数据 | 显式释放数据或为组件创建新作用域。 | 14–16 |
| 避免重复查询数据库 | 显式管理查询执行。 | 17–19 |

## 本章准备

本章使用第 35 章中的 Advanced 项目。为准备本章，请创建 `Blazor/Forms` 文件夹，并向其中添加一个名为 `EmptyLayout.razor` 的 Razor 组件，内容如清单 36-1 所示。我将使用此组件作为本章的主布局。

提示：你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```razor
@inherits LayoutComponentBase

@Body
```

代码清单 36-1 `Blazor/Forms` 文件夹中 `EmptyLayout.razor` 文件的内容

在 `Blazor/Forms` 文件夹中添加一个名为 `FormSpy.razor` 的 `RazorComponent`，其内容如代码清单 36-2 所示。我将使用此组件来显示表单元素及其正在编辑的值。

```razor
@ChildContent

数据摘要

ID@PersonData?.PersonId

名字@PersonData?.Firstname

姓氏@PersonData?.Surname

部门 ID@PersonData?.DepartmentId

地点 ID@PersonData?.LocationId

@code {

[Parameter]

public RenderFragment? ChildContent { get; set; }

[Parameter]

public Person PersonData { get; set; } = new();

}
```

代码清单 36-2 `Blazor/Forms` 文件夹中 `FormSpy.razor` 文件的内容

接下来，在 `Blazor/Forms` 文件夹中添加一个名为 `Editor.razor` 的组件，并添加代码清单 36-3 所示的内容。此组件将用于编辑现有的 `Person` 对象以及创建新的对象。

**警告**：在阅读完本章剩余部分之前，请勿在实际项目中使用 `Editor` 和 `List` 组件。我将在本章后面解释一些常见的陷阱。

```razor
@page "/forms/edit/{id:long}"

@layout EmptyLayout

编辑

人员 ID

名字

姓氏

部门 ID

返回

@code {

[Inject]

public NavigationManager? NavManager { get; set; }

[Inject]

DataContext? Context { get; set; }

[Parameter]

public long Id { get; set; }

public Person PersonData { get; set; } = new();

protected async override Task OnParametersSetAsync() {

if (Context != null) {

PersonData = await Context.People.FindAsync(Id) ?? new Person();

}

}

}
```

代码清单 36-3 `Blazor/Forms` 文件夹中 `Editor.razor` 文件的内容

代码清单 36-3 中的组件使用 `@layout` 表达式来覆盖默认布局并选择 `EmptyLayout`。并排布局用于将 `PersonTable` 组件与占位符一起呈现，我将在占位符处添加一个表单。

最后，在 `Blazor/Forms` 文件夹中创建一个名为 `List.razor` 的组件，并添加代码清单 36-4 所示的内容，以定义一个向用户显示列出 `Person` 对象的表格的组件。

```razor
@page "/forms"

@page "/forms/list"

@layout EmptyLayout

人员

ID 姓名部门地点

@if  (People.Count() == 0) {

正在加载数据...

} else {

@foreach (Person p in People) {

@p.PersonId

@p.Surname, @p.Firstname

@p.Department?.Name

@p.Location?.City

编辑

}

}

@code {

[Inject]

public DataContext? Context { get; set; }

public IEnumerable People { get; set; } = Enumerable.Empty();

protected override void OnInitialized() {

People = Context?.People?.Include(p => p.Department).Include(p => p.Location)

?? Enumerable.Empty();

}

string GetEditUrl(long id) => $"/forms/edit/{id}";

}
```

代码清单 36-4 `Blazor/Forms` 文件夹中 `List.razor` 文件的内容

## 删除数据库并运行应用程序

打开一个新的 PowerShell 命令提示符，导航到包含 `Advanced.csproj` 文件的文件夹，然后运行代码清单 36-5 中所示的命令来删除数据库。

```powershell
dotnet ef database drop --force
```

代码清单 36-5 删除数据库

使用 PowerShell 命令提示符运行代码清单 36-6 中所示的命令。

```powershell
dotnet run
```

代码清单 36-6 运行示例应用程序

使用浏览器请求 `http://localhost:5000/forms`，这将生成一个数据表。单击其中一个“编辑”按钮，您将看到表单的占位符以及显示所选 `Person` 对象当前属性值的摘要，如图 36-1 所示。

![](img/338050_9_En_36_Fig1_HTML.png)

图 36-1 运行示例应用程序

## 使用 Blazor 表单组件

Blazor 提供了一组内置组件，用于呈现表单元素，确保在用户交互后更新服务器端组件属性并集成验证。表 36-3 描述了 Blazor 提供的组件。

表 36-3 Blazor 表单组件

| 名称 | 描述 |
| --- | --- |
| `EditForm` | 此组件呈现一个已连接数据验证的 `form` 元素。 |
| `InputText` | 此组件呈现一个绑定到 C# `string` 属性的 `input` 元素。 |
| `InputCheckbox` | 此组件呈现一个 `type` 属性为 `checkbox` 且绑定到 C# `bool` 属性的 input 元素。 |
| `InputDate` | 此组件呈现一个 `type` 属性为 `date` 且绑定到 C# `DateTime` 或 `DateTimeOffset` 属性的 input 元素。 |
| `InputNumber` | 此组件呈现一个 `type` 属性为 `number` 且绑定到 C# `int`、`long`、`float`、`double` 或 `decimal` 值的 input 元素。 |
| `InputTextArea` | 此组件呈现一个绑定到 C# `string` 属性的 `textarea` 组件。 |

必须使用 `EditForm` 组件，其他任何组件才能正常工作。在代码清单 36-7 中，我添加了一个 `EditForm`，以及代表 `Person` 类定义的两个属性的 `InputText` 组件。

```
@page "/forms/edit/{id:long}"

@layout EmptyLayout

编辑

人员 ID

名字

姓氏

部门 ID

返回

@code {

[Inject]

public NavigationManager? NavManager { get; set; }

[Inject]

DataContext? Context { get; set; }

[Parameter]

public long Id { get; set; }

public Person PersonData { get; set; } = new();

protected async override Task OnParametersSetAsync() {

if (Context != null) {

PersonData = await Context.People.FindAsync(Id) ?? new Person();

}

}

}
```

代码清单 36-7 在 Blazor/Forms 文件夹的 `Editor.razor` 文件中使用表单组件

`EditForm` 组件呈现一个 `form` 元素，并为“验证表单数据”部分中描述的验证功能提供基础。`Model` 属性为 `EditForm` 提供表单用于编辑和验证的对象。表 36-3 中名称以 `Input` 开头的组件用于为单个模型属性显示 `input` 或 `textarea` 元素。这些组件定义了一个名为 `Value` 的自定义绑定，该绑定通过 `@bind-Value` 属性与模型属性关联。属性级组件必须与其呈现给用户的属性类型相匹配。正因如此，我对 `Person` 类的 `Firstname` 和 `Surname` 属性使用了 `InputText` 组件，而对 `PersonId` 和 `DepartmentId` 属性使用了 `InputNumber` 组件。如果您将属性级组件与错误类型的模型属性一起使用，当组件尝试解析输入到 HTML 元素中的值时，您将收到错误。

重新启动 ASP.NET Core 并请求 `http://localhost:5000/forms/edit/2`，您将看到显示三个 `input` 元素。编辑这些值，然后按 Tab 键移动焦点，您将看到窗口右侧的摘要数据更新，如图 36-2 所示。内置表单组件支持属性展开，这就是为什么应用于 `PersonId` 属性的 `InputNumber` 组件的 `disabled` 属性已被应用于 `input` 元素。

![](img/338050_9_En_36_Fig2_HTML.png)

图 36-2 使用 Blazor 表单元素

## 创建自定义表单组件

Blazor 仅为 `input` 和 `textarea` 元素提供了内置组件。幸运的是，创建一个能集成到 Blazor 表单功能中的自定义组件是一个简单的过程。将一个名为 `CustomSelect.razor` 的 Razor 组件添加到 `Blazor/Forms` 文件夹中，并使用它来定义清单 36-8 中所示的组件。

```
@typeparam TValue

@inherits InputBase<TValue>

@using System.Diagnostics.CodeAnalysis

<select @bind="CurrentValueAsString" class="@CssClass" @onchange="(ChangeEventArgs ev) => CurrentValueAsString = ev.Value as string">

    @ChildContent

    @foreach (KeyValuePair<string, TValue> kvp in Values) {

        <option value="@kvp.Value">@kvp.Key</option>

    }

</select>

@code {

    [Parameter]

    public RenderFragment? ChildContent { get; set; }

    [Parameter]

    public IDictionary<string, TValue> Values { get; set; }

        = new Dictionary<string, TValue>();

    [Parameter]

    public Func<string?, TValue?>? Parser { get; set; }

    protected override bool TryParseValueFromString(string? value,

        [MaybeNullWhen(false)] out TValue? result,

        [NotNullWhen(false)] out string? validationErrorMessage) {

        try {

            if (Parser != null && value != null) {

                result = Parser(value);

                validationErrorMessage = null;

                return true;

            }

            result = default(TValue);

            validationErrorMessage = "Value or parser not defined";

            return false;

        } catch {

            result = default(TValue);

            validationErrorMessage = "The value is not valid";

            return false;

        }

    }

}
```

表单组件的基类是 `InputBase<TValue>`，其中的泛型类型参数是组件所代表的模型属性类型。

基类负责处理大部分工作，并提供了 `CurrentValueAsString` 属性，当用户选择新值时，该属性用于在事件处理程序中提供当前值，如下所示：

```
<select @bind="CurrentValueAsString" class="@CssClass" @onchange="(ChangeEventArgs ev) => CurrentValueAsString = ev.Value as string">
```

为了准备下一节将要描述的数据验证，此组件在 `select` 元素的 `class` 属性中包含了 `CssClass` 属性的值，如下所示：

```
```

# 自定义表单组件与验证

## 实现自定义 Select 组件

```html
<select @bind="CurrentValueAsString" class="@CssClass" @onchange="(ChangeEventArgs ev) => CurrentValueAsString = ev.Value as string">
```

必须实现抽象的 `TryParseValueFromString` 方法，以便基类能够在 HTML 元素使用的字符串值与 C# 模型属性对应的值之间进行映射。我不想将自定义的 `select` 元素实现为特定的 C# 数据类型，因此我使用了 `@typeparam` 表达式来定义一个泛型类型参数。

> **注意**
> 在撰写本文时，在 Visual Studio 中键入 `override` 并从选项列表中选择 `TryParseValueFromString` 会创建一个签名错误的方法。密切关注参数非常重要，尤其是在使用第 5 章中描述的代码分析属性时。

`Values` 属性用于接收一个字典，该字典将显示给用户的字符串值与将用作 C# 值的 `TValue` 值进行映射。该方法接收两个 `out` 参数，用于设置解析后的值以及一个解析器验证错误消息，如果出现问题，该消息将显示给用户。由于我处理的是泛型类型，`Parser` 属性接收一个函数，该函数被调用来将字符串值解析为 `TValue` 值。

清单 36-9 应用了新的表单组件，以便用户可以为 `Person` 类定义的 `DepartmentId` 和 `LocationId` 属性选择值。

```razor
@page "/forms/edit/{id:long}"

@layout EmptyLayout

<h3>编辑</h3>

<div>
    <label>人员 ID</label>
    <input @bind="PersonData.PersonId" />
</div>

<div>
    <label>名字</label>
    <input @bind="PersonData.Firstname" />
</div>

<div>
    <label>姓氏</label>
    <input @bind="PersonData.Surname" />
</div>

<div>
    <label>部门 ID</label>
    <CustomSelect TValue="long" Values="@Departments" Parser="@((string str) => long.Parse(str))"
                  @bind-Value="PersonData.DepartmentId">
        <option value="">选择一个部门</option>
    </CustomSelect>
</div>

<div>
    <label>地点 ID</label>
    <CustomSelect TValue="long" Values="@Locations" Parser="@((string str) => long.Parse(str))"
                  @bind-Value="PersonData.LocationId">
        <option value="">选择一个地点</option>
    </CustomSelect>
</div>

<div>
    <a href="/forms">返回</a>
</div>

@code {
    [Inject]
    public NavigationManager? NavManager { get; set; }

    [Inject]
    DataContext? Context { get; set; }

    [Parameter]
    public long Id { get; set; }

    public Person PersonData { get; set; } = new();

    public IDictionary<string, long> Departments { get; set; }
        = new Dictionary<string, long>();

    public IDictionary<string, long> Locations { get; set; }
        = new Dictionary<string, long>();

    protected async override Task OnParametersSetAsync() {
        if (Context != null) {
            PersonData = await Context.People.FindAsync(Id) ?? new Person();
            Departments = await Context.Departments
                .ToDictionaryAsync(d => d.Name, d => d.Departmentid);
            Locations = await Context.Locations
                .ToDictionaryAsync(l => $"{l.City}, {l.State}", l => l.LocationId);
        }
    }
}
```

我使用 Entity Framework Core 的 `ToDictionaryAsync` 方法从 `Department` 和 `Location` 数据创建值和标签的集合，并使用它们来配置 `CustomSelect` 组件。重启 ASP.NET Core 并请求 `http://localhost:5000/forms/edit/2`；你将看到图 36-3 中所示的 `select` 元素。当你选择一个新值时，`CustomSelect` 组件将更新 `CurrentValueAsString` 属性，这将导致调用 `TryParseValueFromString` 方法，其结果用于更新 `Value` 绑定。

![图 36-3](img/338050_9_En_36_Fig3_HTML.png)

**图 36-3**
使用自定义表单元素

## 验证表单数据

Blazor 提供了使用标准属性执行验证的组件。表 36-4 描述了这些验证组件。

**表 36-4**
Blazor 验证组件

| 名称 | 描述 |
| --- | --- |
| `DataAnnotationsValidator` | 此组件将应用于模型类的验证属性集成到 Blazor 表单功能中。 |
| `ValidationMessage` | 此组件显示单个属性的验证错误消息。 |
| `ValidationSummary` | 此组件显示整个模型对象的验证错误消息。 |

验证组件会生成分配给某些类的元素，这些类在表 36-5 中描述，可以通过 CSS 设置样式以引起用户注意。

**表 36-5**
Blazor 验证组件使用的类

| 名称 | 描述 |
| --- | --- |
| `validation-errors` | `ValidationSummary` 组件生成一个分配给此类的 `ul` 元素，它是验证消息摘要的顶级容器。 |
| `validation-message` | `ValidationSummary` 组件为其 `ul` 元素填充分配给此类的 `li` 元素，每个验证消息对应一个。`ValidationMessage` 组件渲染一个分配给此类的 `div` 元素，用于其属性级别的消息。 |

Blazor 的 `Input*` 组件将它们生成的 HTML 元素添加到表 36-6 中描述的类中，以指示验证状态。这包括我派生 `CustomSelect` 组件所用的 `InputBase<TValue>` 类，这也是清单 36-8 中 `CssClass` 属性的用途。

**表 36-6**
添加到表单元素的验证类

| 名称 | 描述 |
| --- | --- |
| `modified` | 一旦用户编辑了值，元素就会被添加到此类中。 |
| `valid` | 如果元素包含的值通过验证，则将其添加到此类中。 |
| `invalid` | 如果元素包含的值未通过验证，则将其添加到此类中。 |

这种组件和类的组合起初可能令人困惑，但关键是根据表 36-5 和 36-6 中的类，从定义你所需的 CSS 样式开始。将一个名为 `blazorValidation.css` 的 CSS 样式表添加到 `wwwroot` 文件夹中，其内容如清单 36-10 所示。

```css
.validation-errors {
    background-color: rgb(220, 53, 69);
    color: white;
    padding: 8px;
}
```

## CSS 样式与 Blazor 验证组件

```css
text-align: center; font-size: 16px; font-weight: 500;

}

div.validation-message { color: rgb(220, 53, 69); font-weight: 500 }

.modified.valid { border: solid 3px rgb(40, 167, 69); }

.modified.invalid { border: solid 3px rgb(220, 53, 69); }

```

*列表 36-10*
*`wwwroot` 文件夹中 `blazorValidation.css` 文件的内容*

这些样式将错误消息格式化为红色，并为各个表单元素应用红色或绿色边框。列表 36-11 导入了 CSS 样式表并应用了 Blazor 验证组件。

```razor
@page "/forms/edit/{id:long}"

@layout EmptyLayout

<EditForm Model="@PersonData">

    <div>编辑</div>

    <div>人员 ID: @PersonData.PersonId</div>

    <div>名字: <InputText @bind-Value="PersonData.Firstname" /></div>

    <div>姓氏: <InputText @bind-Value="PersonData.Surname" /></div>

    <div>部门 ID: <InputSelect @bind-Value="PersonData.DepartmentId">

        <option value="">选择部门</option>

        @foreach (var dept in Departments) {

            <option value="@dept.Value">@dept.Key</option>

        }

    </InputSelect></div>

    <div>地点 ID: <InputSelect @bind-Value="PersonData.LocationId">

        <option value="">选择地点</option>

        @foreach (var loc in Locations) {

            <option value="@loc.Value">@loc.Key</option>

        }

    </InputSelect></div>

    <div><a href="/forms">返回</a></div>

</EditForm>

@code {

    [Inject]

    public NavigationManager? NavManager { get; set; }

    [Inject]

    DataContext? Context { get; set; }

    [Parameter]

    public long Id { get; set; }

    public Person PersonData { get; set; } = new();

    public IDictionary<string, long> Departments { get; set; } = new Dictionary<string, long>();

    public IDictionary<string, long> Locations { get; set; } = new Dictionary<string, long>();

    protected async override Task OnParametersSetAsync() {

        if (Context != null) {

            PersonData = await Context.People.FindAsync(Id) ?? new Person();

            Departments = await Context.Departments.ToDictionaryAsync(d => d.Name, d => d.Departmentid);

            Locations = await Context.Locations.ToDictionaryAsync(l => $"{l.City}, {l.State}", l => l.LocationId);

        }

    }

}
```

*列表 36-11*
*在 `Blazor/Forms` 文件夹的 `Editor.razor` 文件中应用验证组件*

`DataAnnotationsValidator` 和 `ValidationSummary` 组件无需任何配置属性即可应用。`ValidationMessage` 属性通过 `For` 属性进行配置，该属性接收一个返回组件所代表属性的函数。例如，以下是选择 `Firstname` 属性的表达式：

```razor
<ValidationMessage For="@(() => PersonData.Firstname)" />
```

该表达式不定义参数，并从用于 `EditForm` 组件的 `Model` 属性的对象中选择属性，而不是从模型类型中选择。在本例中，这意味着该表达式作用于 `PersonData` 对象，而不是 `Person` 类。

> **提示**
>
> Blazor 并不总能确定 `ValidationMessage` 组件属性的类型。如果收到异常，可以添加 `TValue` 属性来显式设置类型。例如，如果 `ValidationMessage` 组件所代表的属性类型是 `long`，则添加 `TValue="long"` 属性。

启用数据验证的最后一步是将属性应用于模型类，如列表 36-12 所示。

```csharp
using System.ComponentModel.DataAnnotations;

namespace Advanced.Models {

    public class Person {

        public long PersonId { get; set; }

        [Required(ErrorMessage = "必须提供名字")]

        [MinLength(3, ErrorMessage = "名字必须至少包含 3 个字符")]

        public string Firstname { get; set; } = String.Empty;

        [Required(ErrorMessage = "必须提供姓氏")]

        [MinLength(3, ErrorMessage = "姓氏必须至少包含 3 个字符")]

        public string Surname { get; set; } = String.Empty;

        [Range(1, long.MaxValue, ErrorMessage = "必须选择一个部门")]

        public long DepartmentId { get; set; }

        [Range(1, long.MaxValue, ErrorMessage = "必须选择一个地点")]

        public long LocationId { get; set; }

        public Department? Department { get; set; }

        public Location? Location { get; set; }

    }

}
```

# 列表 36-12
在 `Models` 文件夹的 `Person.cs` 文件中应用验证属性

要查看验证组件的效果，请重启 ASP.NET Core 并请求 `http://localhost:5000/forms/edit/2`。清除 `Firstname` 字段，然后按 Tab 键或单击另一个字段来移动焦点。当焦点改变时，将执行验证并显示错误消息。`Editor` 组件同时显示摘要和每个属性的消息，因此您会看到相同的错误消息显示两次。从 `Surname` 字段中删除除前两个字符之外的所有字符，当您更改焦点时，将显示第二条验证消息，如图 36-4 所示。（其他属性也有验证支持，但 `select` 元素不允许用户选择无效值。如果您更改值，`select` 元素将用绿色边框装饰以指示有效选择，但在演示如何使用表单组件创建新数据对象之前，您将无法看到无效响应。）

![图 36-4](img/338050_9_En_36_Fig4_HTML.png)

图 36-4
使用 Blazor 验证功能

## 处理表单事件

`EditForm` 组件定义了允许应用程序响应用户操作的事件，如表 36-7 所述。

表 36-7
`EditForm` 事件

| 名称 | 描述 |
| --- | --- |
| `OnValidSubmit` | 当表单提交且表单数据通过验证时触发此事件。 |
| `OnInvalidSubmit` | 当表单提交且表单数据未通过验证时触发此事件。 |
| `OnSubmit` | 当表单提交且在验证执行之前触发此事件。 |

这些事件通过在 `EditForm` 组件包含的内容中添加一个常规的提交按钮来触发。`EditForm` 组件处理其渲染的 `form` 元素发送的 `onsubmit` 事件，应用验证，并触发表中描述的事件。列表 36-13 向 `Editor` 组件添加了一个提交按钮，并处理了 `EditForm` 事件。

```razor
@page "/forms/edit/{id:long}"

@layout EmptyLayout

<EditForm Model="@PersonData" OnValidSubmit="@HandleValidSubmit" OnInvalidSubmit="@HandleInvalidSubmit">

    <div>编辑 @FormSubmitMessage</div>

    <div>人员 ID: @PersonData.PersonId</div>

    <div>名字: <InputText @bind-Value="PersonData.Firstname" /></div>

    <div>姓氏: <InputText @bind-Value="PersonData.Surname" /></div>

    <div>部门 ID: <InputSelect @bind-Value="PersonData.DepartmentId">

        <option value="">选择部门</option>

        @foreach (var dept in Departments) {

            <option value="@dept.Value">@dept.Key</option>

        }

    </InputSelect></div>

    <div>地点 ID: <InputSelect @bind-Value="PersonData.LocationId">

        <option value="">选择地点</option>

        @foreach (var loc in Locations) {

            <option value="@loc.Value">@loc.Key</option>

        }

    </InputSelect></div>

    <button type="submit">提交</button>

    <div><a href="/forms">返回</a></div>

</EditForm>

@code {

    // ...为简洁起见，省略了其他语句...

    public string FormSubmitMessage { get; set; } = "表单数据未提交";

    public void HandleValidSubmit() => FormSubmitMessage = "已提交有效数据";

    public void HandleInvalidSubmit() => FormSubmitMessage = "已提交无效数据";

}
```

列表 36-13
在 `Blazor/Forms` 文件夹的 `Editor.razor` 文件中处理 `EditForm` 事件

重启 ASP.NET Core 并请求 `http://localhost:5000/forms/edit/2`。清除 `Firstname` 字段，然后单击“提交”按钮。除了验证错误之外，您还会看到一条消息，指示表单提交了无效数据。在字段中输入一个名称并再次单击“提交”，消息将更改，如图 36-5 所示。

![图 36-5](img/338050_9_En_36_Fig5_HTML.png)

图 36-5
处理 `EditForm` 事件

## 将 Entity Framework Core 与 Blazor 结合使用

Blazor 模型改变了 Entity Framework Core 的行为方式，如果您习惯于编写传统的 ASP.NET Core 应用程序，这可能会导致意外结果。在接下来的部分中，我将解释这些问题以及如何避免可能出现的问题。

### 理解 Entity Framework Core 上下文范围问题

要查看第一个问题，请请求 `http://localhost:5000/forms/edit/4`，清除 `Firstname` 字段，将 `Surname` 字段的内容更改为 **La**，然后按 Tab 键更改焦点。

这两个新值均未通过验证，当你在表单元素间移动时，会看到错误消息。点击 `Back` 按钮，你会发现数据表反映了你所做的更改，如图 36-6 所示，尽管这些更改是无效的。

![图 36-6](img/338050_9_En_36_Fig6_HTML.png)

图 36-6 编辑数据的效果

在使用控制器或 Razor Pages 编写的传统 ASP.NET Core 应用程序中，点击按钮会触发一个新的 HTTP 请求。每个请求被独立处理，并且每个请求都会收到自己的 Entity Framework Core 上下文对象，该对象被配置为作用域服务。结果是，处理一个请求时创建的数据只有在写入数据库后才会影响其他请求。

在 Blazor 应用程序中，路由系统响应 URL 变化时不会发送新的 HTTP 请求，这意味着多个组件仅使用 Blazor 维护到服务器的持久 HTTP 连接来显示。这导致多个组件共享一个依赖注入作用域，如图 36-7 所示，一个组件所做的更改会影响其他组件，即使这些更改尚未写入数据库。

![图 36-7](img/338050_9_En_36_Fig7_HTML.jpg)

图 36-7 在 Blazor 应用程序中使用 Entity Framework Core 上下文

Entity Framework Core 试图提供帮助，这种方法允许在存储（或丢弃）之前，随时间执行复杂的数据操作。不幸的是，就像我在第 35 章中描述的 Entity Framework Core 处理相关数据时那种“乐于助人”的方式一样，这给那些期望组件像 ASP.NET Core 其他部分一样处理数据的粗心开发者带来了一个陷阱。

## 丢弃未保存的数据更改

如果在组件之间共享上下文很有吸引力（对于某些应用程序来说确实如此），那么你可以采用这种方法，并确保组件在销毁时丢弃任何更改，如清单 36-14 所示。

```razor
@page "/forms/edit/{id:long}"

@layout EmptyLayout

@implements IDisposable

@code {

// ...为简洁起见，省略了语句...

public void HandleInvalidSubmit() => FormSubmitMessage = "Invalid Data Submitted";

public void Dispose() {

if (Context != null) {

Context.Entry(PersonData).State = EntityState.Detached;

}

}

}
```

# 清单 36-14 在 `Blazor/Forms` 文件夹的 `Editor.razor` 文件中丢弃未保存的数据更改

正如我在第 35 章中指出的，组件可以实现 `System.IDisposable` 接口，当组件即将被销毁时（发生在导航到另一个组件时），将调用 `Dispose()` 方法。在清单 36-14 中，`Dispose()` 方法的实现告诉 Entity Framework Core 忽略 `PersonData` 对象，这意味着它不会被用来满足未来的请求。要查看效果，请重启 ASP.NET Core，请求 `http://localhost:5000/forms/edit/4`，清除 `Firstname` 字段，然后点击 `Back` 按钮。当 Entity Framework Core 向 `List` 组件提供数据时，修改后的 `Person` 对象被忽略，如图 36-8 所示。

![](img/338050_9_En_36_Fig8_HTML.png)

**图 36-8** 丢弃数据对象

## 创建新的依赖注入作用域

如果你想保留 ASP.NET Core 其余部分使用的模型，并让每个组件接收自己的 Entity Framework Core 上下文对象，则必须创建新的依赖注入作用域。这可以通过使用 `@inherits` 表达式将组件的基类设置为 `OwningComponentBase` 或 `OwningComponentBase<T>` 来实现。

`OwningComponentBase` 类定义了一个 `ScopedServices` 属性，该属性由组件继承，并提供一个 `IServiceProvider` 对象，可用于获取在特定于组件生命周期的作用域中创建的服务，并且不会与任何其他组件共享，如清单 36-15 所示。

```razor
@page "/forms/edit/{id:long}"

@layout EmptyLayout

@inherits OwningComponentBase

@using Microsoft.Extensions.DependencyInjection

@code {

    [Inject]
    public NavigationManager? NavManager { get; set; }

    //[Inject]
    DataContext? Context => ScopedServices.GetService<DataContext>();

    [Parameter]
    public long Id { get; set; }

    // ...为简洁起见，省略了语句...

    public void HandleInvalidSubmit() => FormSubmitMessage = "Invalid Data Submitted";

    //public void Dispose() {
    //    if (Context != null) {
    //        Context.Entry(PersonData).State = EntityState.Detached;
    //    }
    //}

}
```

**清单 36-15** 在 `Blazor/Forms` 文件夹的 `Editor.razor` 文件中使用新作用域

在清单中，我注释掉了 `Inject` 属性，并通过获取 `DataContext` 服务来设置 `Context` 属性的值。`Microsoft.Extensions.DependencyInjection` 命名空间包含扩展方法，使得从 `IServiceProvider` 对象获取服务更加容易，如第 14 章所述。

> **注意**
> 更改基类不会影响使用 `Inject` 属性接收的服务，这些服务仍将在请求作用域内获取。你在专用组件作用域中需要的每个服务都必须通过 `ScopedServices` 属性获取，并且不应将 `Inject` 属性应用于该属性。

`OwningComponentBase<T>` 类定义了一个额外的便捷属性，该属性提供对类型为 `T` 的作用域服务的访问，如果组件只需要单个作用域服务，这会很有用，如清单 36-16 所示（尽管仍然可以通过 `ScopedServices` 属性获取其他服务）。

```razor
@page "/forms/edit/{id:long}"

@layout EmptyLayout

@inherits OwningComponentBase<DataContext>

Edit

@FormSubmitMessage

@code {

    [Inject]
    public NavigationManager? NavManager { get; set; }

    //[Inject]
    DataContext? Context => Service;

    [Parameter]
    public long Id { get; set; }

    // ...为简洁起见，省略了语句...

}
```

**清单 36-16** 在 `Blazor/Forms` 文件夹的 `Editor.razor` 文件中使用类型化基类

作用域服务通过名为 `Service` 的属性提供。在此示例中，我将 `DataContext` 指定为基类的类型参数。

无论使用哪个基类，结果都是 `Editor` 组件拥有自己的依赖注入作用域和自己的 `DataContext` 对象。`List` 组件未被修改，因此它将接收请求作用域的 `DataContext` 对象，如图 36-9 所示。

![](img/338050_9_En_36_Fig9_HTML.jpg)

**图 36-9** 为组件使用作用域服务

重启 ASP.NET Core，导航到 `http://localhost:5000/forms/edit/4`，清除 `Firstname` 字段，然后点击 `Back` 按钮。`Editor` 组件所做的更改未保存到数据库，并且由于 `Editor` 组件的数据上下文与 `List` 组件使用的数据上下文是分开的，因此编辑过的数据被丢弃，产生与图 36-8 相同的响应。

## 理解重复查询问题

Blazor 尽可能高效地响应状态变化，但仍然需要渲染组件的内容以确定应发送到浏览器的更改。

Blazor 工作方式的一个后果是，它可能导致发送到数据库的查询数量急剧增加。为了演示这个问题，清单 36-17 向 `List` 组件添加了一个递增计数器的按钮。

```razor
@page "/forms"
@page "/forms/list"

@layout EmptyLayout

人员

ID 姓名部门位置

@if  (People.Count() == 0) {
    正在加载数据...
} else {
    @foreach (Person p in People) {
        @p.PersonId
        @p.Surname, @p.Firstname
        @p.Department?.Name
        @p.Location?.City
        编辑
    }
}

计数器++)">增加

计数器: @Counter

@code {
    [Inject]
    public DataContext? Context { get; set; }

    public IEnumerable People { get; set; } = Enumerable.Empty();

    protected override void OnInitialized() {
        People = Context?.People?.Include(p => p.Department).Include(p => p.Location)
            ?? Enumerable.Empty();
    }

    string GetEditUrl(long id) => $"/forms/edit/{id}";

    public int Counter { get; set; } = 0;
}
```

*清单 36-17：在 `Blazor/Forms` 文件夹的 `List.razor` 文件中添加按钮*

重启 ASP.NET Core 并请求 `http://localhost:5000/forms`。点击按钮并观察 ASP.NET Core 服务器的输出。每次点击按钮时，事件处理程序都会被调用，并向数据库发送一个新的数据库查询，产生类似以下的日志消息：

```
...
info: Microsoft.EntityFrameworkCore.Database.Command[20101]
      Executed DbCommand (0ms) [Parameters=[], CommandType='Text',
      CommandTimeout='30']
      SELECT [p].[PersonId], [p].[DepartmentId], [p].[Firstname], [p].[LocationId],
      [p].[Surname], [d].[Departmentid], [d].[Name], [l].[LocationId], [l].[City],
      [l].[State]
```

# 管理 Blazor 与 Entity Framework Core 的查询交互

## 问题描述

每次组件渲染时，Entity Framework Core 都会向数据库发送两个相同的请求，即使点击的是 `Increment` 按钮（该操作不执行任何数据操作）也是如此。只要使用 Entity Framework Core 就可能出现此问题，而 Blazor 会加剧该问题。虽然将数据库查询分配给 `IEnumerable<T>` 属性是常见做法，但这掩盖了 Entity Framework Core 的一个重要特性：其 LINQ 表达式是查询的表达式，而非结果。每次读取该属性时，都会向数据库发送一个新的查询。`List` 组件会读取 `People` 属性的值两次：一次通过 `Count` 属性判断数据是否已加载，另一次通过 `@foreach` 表达式生成 HTML 表格的行。当用户点击 `Increment` 按钮时，Blazor 会重新渲染 `List` 组件以确定发生了什么变化，这会导致 `People` 属性被再次读取两次，从而产生两个额外的数据库查询。

Blazor 和 Entity Framework Core 都在按预期工作。Blazor 必须重新渲染组件的输出，以确定需要向浏览器发送哪些 HTML 更改。在渲染元素并评估所有 Razor 表达式之前，它无法知道点击按钮会产生什么效果。Entity Framework Core 在每次读取属性时都会执行其查询，确保应用程序始终拥有最新数据。

这种特性组合带来了两个问题。第一个问题是，不必要的查询被发送到数据库，这可能会增加应用程序所需的容量（尽管并非总是如此，因为数据库服务器擅长处理查询）。第二个问题是，数据库的更改将反映在用户进行无关交互后呈现给用户的内容中。例如，如果另一个用户向数据库添加了一个 `Person` 对象，那么当用户下次点击 `Increment` 按钮时，该对象就会出现在表格中。用户期望应用程序只反映他们自己的操作，意外的更改会令人困惑和分心。

## 管理组件中的查询

Blazor 和 Entity Framework Core 之间的交互不会对所有项目都构成问题，但如果确实存在问题，那么最佳方法是只查询数据库一次，并且仅对用户可能期望更新的操作进行重新查询。某些应用程序可能需要向用户提供显式的重新加载数据选项，特别是对于可能发生用户希望看到的更新的应用程序，如清单 36-18 所示。

```razor
@page "/forms"
@page "/forms/list"
@layout EmptyLayout

<h3>人员</h3>

<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>姓名</th>
            <th>部门</th>
            <th>位置</th>
        </tr>
    </thead>
    <tbody>
        @if (People.Count() == 0)
        {
            <tr>
                <td colspan="4">正在加载数据...</td>
            </tr>
        }
        else
        {
            @foreach (Person p in People)
            {
                <tr>
                    <td>@p.PersonId</td>
                    <td>@p.Surname, @p.Firstname</td>
                    <td>@p.Department?.Name</td>
                    <td>@p.Location?.City</td>
                    <td><a href="@GetEditUrl(p.PersonId)">编辑</a></td>
                </tr>
            }
        }
    </tbody>
</table>

<button @onclick="UpdateData">更新</button>
<button @onclick="() => Counter++">增加</button>
<p>计数器: @Counter</p>

@code {
    [Inject]
    public DataContext? Context { get; set; }

    public IEnumerable<Person> People { get; set; } = Enumerable.Empty<Person>();

    protected async override Task OnInitializedAsync()
    {
        await UpdateData();
    }

    private async Task UpdateData()
    {
        if (Context != null)
        {
            People = await Context.People.Include(p => p.Department)
                .Include(p => p.Location).ToListAsync();
        }
        else
        {
            People = Enumerable.Empty<Person>();
        }
    }

    string GetEditUrl(long id) => $"/forms/edit/{id}";

    public int Counter { get; set; } = 0;
}
```

*清单 36-18：在 `Blazor/Forms` 文件夹的 `List.razor` 文件中控制查询*

`UpdateData()` 方法执行相同的查询，但应用了 `ToListAsync()` 方法，这会强制评估 Entity Framework Core 查询。结果被赋值给 `People` 属性，可以重复读取而不会触发额外的查询。为了让用户控制数据，我添加了一个按钮，点击时调用 `UpdateData()` 方法。重启 ASP.NET Core，请求 `http://localhost:5000/forms`，然后点击 Increment 按钮。监控 ASP.NET Core 服务器的输出，你会看到只有在组件初始化时才会执行一次查询。要显式触发查询，请点击 Update 按钮。

某些操作可能需要新的查询，这很容易实现。为了演示，清单 36-19 向 `List` 组件添加了一个排序操作，该操作通过新查询和不通过新查询两种方式实现。

```razor
@page "/forms"
@page "/forms/list"
@layout EmptyLayout

<h3>People</h3>

<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Dept</th>
            <th>Location</th>
        </tr>
    </thead>
    <tbody>
        @if (People.Count() == 0)
        {
            <tr>
                <td colspan="4">Loading Data...</td>
            </tr>
        }
        else
        {
            @foreach (Person p in People)
            {
                <tr>
                    <td>@p.PersonId</td>
                    <td>@p.Surname, @p.Firstname</td>
                    <td>@p.Department?.Name</td>
                    <td>@p.Location?.City</td>
                    <td><a href="@GetEditUrl(p.PersonId)">Edit</a></td>
                </tr>
            }
        }
    </tbody>
</table>

<button @onclick="UpdateData">UpdateData</button>
<button @onclick="SortWithQuery">Sort (With Query)</button>
<button @onclick="SortWithoutQuery">Sort (No Query)</button>
<button @onclick="() => Counter++">Increment</button>
<p>Counter: @Counter</p>

@code {
    [Inject]
    public DataContext? Context { get; set; }

    public IEnumerable<Person> People { get; set; } = Enumerable.Empty<Person>();

    protected async override Task OnInitializedAsync()
    {
        await UpdateData();
    }

    private IQueryable<Person> Query =>
        Context!.People.Include(p => p.Department).Include(p => p.Location);

    private async Task UpdateData(IQueryable<Person>? query = null) =>
        People = await (query ?? Query).ToListAsync();

    public async Task SortWithQuery()
    {
        await UpdateData(Query.OrderBy(p => p.Surname));
    }

    public void SortWithoutQuery()
    {
        People = People.OrderBy(p => p.Firstname).ToList();
    }

    string GetEditUrl(long id) => $"/forms/edit/{id}";

    public int Counter { get; set; } = 0;
}
```

*清单 36-19：在 `List.razor` 文件中添加排序功能*

# Adding Operations to the List.razor File in the Blazor/Forms Folder

Entity Framework Core 查询以 `IQueryable<T>` 对象表示，允许在将查询发送到数据库服务器之前，使用其他 LINQ 方法组合查询。示例中的新操作都使用了 LINQ 的 `OrderBy` 方法，但一个操作将其应用于 `IQueryable<T>`，然后通过 `ToListAsync()` 方法评估并发送查询。另一个操作将 `OrderBy` 方法应用于现有的结果数据，在不发送新查询的情况下进行排序。要查看这两个操作，请重启 ASP.NET Core，请求 `http://localhost:5000/forms`，然后点击 `Sort` 按钮，如图 36-10 所示。当点击 `Sort (With Query)` 按钮时，你会看到一条日志消息，指示已向数据库发送了查询。

![](img/338050_9_En_36_Fig10_HTML.png)

Figure 36-10 Managing component queries

## 避免重叠查询陷阱

你可能会遇到一个异常，提示“在此上下文上启动了第二个操作，而前一个操作尚未完成”。当子组件使用 `OnParametersSetAsync` 方法执行异步 Entity Framework Core 查询，并且在查询完成之前，父组件数据的更改触发了对 `OnParametersSetAsync` 的第二次调用时，就会发生这种情况。第二次方法调用启动了一个重复的查询，从而导致异常。这个问题可以通过同步执行 Entity Framework Core 查询来解决。你可以在清单 36-23 中看到一个示例，我同步执行查询，因为父组件在接收到数据时会触发更新。

## 执行创建、读取、更新和删除操作

为了展示前面章节中描述的功能如何协同工作，我将创建一个简单的应用程序，允许用户对 `Person` 对象执行 CRUD 操作。

### 创建列表组件

`List` 组件包含我所需的基本功能。清单 36-20 移除了前面章节中不再需要的某些功能，并添加了允许用户导航到其他功能的按钮。

```razor
@page "/forms"
@page "/forms/list"
@layout EmptyLayout
@inherits OwningComponentBase

<h3>People</h3>

<table>
    <thead>
        <tr><th>ID</th><th>Name</th><th>Dept</th><th>Location</th></tr>
    </thead>
    <tbody>
        @if (People.Count() == 0) {
            <tr><td colspan="4">Loading Data...</td></tr>
        } else {
            @foreach (Person p in People) {
                <tr>
                    <td>@p.PersonId</td>
                    <td>@p.Surname, @p.Firstname</td>
                    <td>@p.Department?.Name</td>
                    <td>@p.Location?.City</td>
                    <td><a href="@GetDetailsUrl(p.PersonId)">Details</a></td>
                    <td><a href="@GetEditUrl(p.PersonId)">Edit</a></td>
                    <td><button @onclick="() => HandleDelete(p)">Delete</button></td>
                </tr>
            }
        }
    </tbody>
</table>

<a href="/forms/create">Create</a>

@code {
    //[Inject]
    public DataContext? Context => Service;
    public IEnumerable<Person> People { get; set; } = Enumerable.Empty<Person>();

    protected async override Task OnInitializedAsync() {
        await UpdateData();
    }

    private IQueryable<Person> Query =>
        Context!.People.Include(p => p.Department).Include(p => p.Location);

    private async Task UpdateData(IQueryable<Person>? query = null) =>
        People = await (query ?? Query).ToListAsync();

    public async Task SortWithQuery() {
        await UpdateData(Query.OrderBy(p => p.Surname));
    }

    public void SortWithoutQuery() {
        People = People.OrderBy(p => p.Firstname).ToList();
    }

    string GetEditUrl(long id) => $"/forms/edit/{id}";
    string GetDetailsUrl(long id) => $"/forms/details/{id}";

    public async Task HandleDelete(Person p) {
        if (Context != null) {
            Context.Remove(p);
            await Context.SaveChangesAsync();
            await UpdateData();
        }
    }
}
```

Listing 36-20 Preparing the Component in the List.razor File in the Blazor/Forms Folder

创建、查看和编辑对象的操作会导航到其他 URL，但删除操作由 `List` 组件执行，并在保存更改后重新加载数据以向用户反映更改。

### 创建详情组件

详情组件显示数据的只读视图，这不需要 Blazor 表单功能，也不会给 Entity Framework Core 带来任何问题。将一个名为 `Details.razor` 的 Blazor 组件添加到 `Blazor/Forms` 文件夹中，内容如清单 36-21 所示。

```razor
@page "/forms/details/{id:long}"
@layout EmptyLayout
@inherits OwningComponentBase

<h3>Details</h3>

<div>
    <label>ID</label>
    <p>@PersonData.PersonId</p>
</div>
<div>
    <label>Firstname</label>
    <p>@PersonData.Firstname</p>
</div>
<div>
    <label>Surname</label>
    <p>@PersonData.Surname</p>
</div>
<div>
    <label>Department</label>
    <p>@PersonData.Department?.Name</p>
</div>
<div>
    <label>Location</label>
    <p>@PersonData.Location?.City</p>
</div>

<a href="@EditUrl">Edit</a>
<a href="/forms/list">Back</a>

@code {
    [Inject]
    public NavigationManager? NavManager { get; set; }

    DataContext Context => Service;

    [Parameter]
    public long Id { get; set; }

    public Person PersonData { get; set; } = new();

    protected async override Task OnParametersSetAsync() {
        if (Context != null) {
            PersonData = await Context.People.Include(p => p.Department)
                .Include(p => p.Location).FirstOrDefaultAsync(p => p.PersonId == Id)
                ?? new();
        }
    }

    public string EditUrl => $"/forms/edit/{Id}";
}
```

Listing 36-21 The Contents of the Details.razor File in the Blazor/Forms Folder

此组件显示的所有 `input` 元素都被禁用，这意味着无需处理事件或处理用户输入。

### 创建编辑器组件

其余功能将由 `Editor` 组件处理。清单 36-22 移除了前面示例中不再需要的功能，并添加了对创建和编辑对象的支持，包括持久化数据。

```razor
@page "/forms/edit/{id:long}"
@page "/forms/create"
@layout EmptyLayout
@inherits OwningComponentBase

<h3>@Mode</h3>

@if (Mode == "Edit") {
    <div>
        <label>ID</label>
        <p>@PersonData.PersonId</p>
    </div>
}
<div>
    <label>Firstname</label>
    <input @bind="PersonData.Firstname" />
</div>
<div>
    <label>Surname</label>
    <input @bind="PersonData.Surname" />
</div>
<div>
    <label>Deptartment</label>
    <select @onchange="e => PersonData.DepartmentId = long.Parse(e.Value?.ToString() ?? "0")"
            @bind="PersonData.DepartmentId">
        <option value="0">Choose a Department</option>
        @foreach (Department dept in Context?.Departments ?? Enumerable.Empty<Department>()) {
            <option value="@dept.DepartmentId">@dept.Name</option>
        }
    </select>
</div>
<div>
    <label>Location</label>
    <select @onchange="e => PersonData.LocationId = long.Parse(e.Value?.ToString() ?? "0")"
            @bind="PersonData.LocationId">
        <option value="0">Choose a Location</option>
        @foreach (Location loc in Context?.Locations ?? Enumerable.Empty<Location>()) {
            <option value="@loc.LocationId">@loc.City</option>
        }
    </select>
</div>

<button @onclick="HandleSubmit">Save</button>
<a href="/forms/list">Back</a>

@code {
    [Inject]
    public DataContext? Context { get; set; }

    [Parameter]
    public long Id { get; set; }

    public Person PersonData { get; set; } = new();
    public string Mode => Id == 0 ? "Create" : "Edit";

    protected override void OnInitialized() {
        if (Context != null && Id != 0) {
            PersonData = Context.People.Find(Id) ?? new();
        }
    }

    public async Task HandleSubmit() {
        if (Context != null) {
            if (Id == 0) {
                Context.Add(PersonData);
            }
            await Context.SaveChangesAsync();
        }
    }
}
```