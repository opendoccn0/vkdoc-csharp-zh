# 4. 高级组件

在第 [3] 章中，我们学习了如何为 Blazor 构建组件。但这还没完。关于组件还有很多需要讨论的内容。其中我们尤其需要了解的是模板化组件和 Razor 模板。接着我们将学习组件库、虚拟化和动态组件。

## 使用模板化组件

组件是 Blazor 实现复用的构建块。在 C# 中，泛型被广泛用于复用；想想你使用泛型时的各种集合，比如 `List<T>`。如果 Blazor 也有类似泛型组件的东西，岂不是很好？没错，Blazor 确实支持！

Blazor 支持**模板化组件**，你可以将一个或多个 UI 模板作为参数传入，这使得模板化组件更具复用性！例如，你的应用程序中可能到处都在使用表格（网格）。现在你可以为 `Grid` 构建一个模板化组件，以网格中使用的类型作为参数（非常类似于在 .NET 中构建泛型类型），并分别为每个条目指定 UI！让我们来看一个例子。


## 创建网格模板化组件

创建一个新的 Blazor 项目，命名为 `Components.Advanced`。然后在项目的 `Pages` 文件夹中添加一个新的 Razor 组件，并将其命名为 `Grid`，如代码清单 4-1 和 4-2 所示。

这是一个模板化组件，因为它在 razor 文件中使用 `@typeparam TItem` 语法将 `TItem` 声明为一个*类型参数*。查看代码清单 4-1 中对应的 `Grid<TItem>` 分部类。这是在 C# 中声明的一个*泛型类型*。可以类比 `List<T>` 类，其中 `T` 是一个类型参数。你可以根据需要设置任意多个类型参数，只需使用 `@typeparam` 语法列出每个类型参数即可；但对于这个 `Grid<TItem>` 组件，我们只需要一个。

```
@typeparam TItem

@Header

@foreach (var item in Items)
{
    @Row(item)
}

@Footer
```

**代码清单 4-2**  
模板化网格组件的标记

```
using Microsoft.AspNetCore.Components;
using System.Collections.Generic;

namespace Components.Advanced.Pages
{
    public partial class Grid<TItem>
    {
        [Parameter]
        public RenderFragment Header { get; set; } = default!;
        [Parameter]
        public RenderFragment<TItem> Row { get; set; } = default!;
        [Parameter]
        public RenderFragment Footer { get; set; } = default!;
        [Parameter]
        public IReadOnlyList<TItem> Items { get; set; } = default!;
    }
}
```

**代码清单 4-1**  
模板化网格组件的代码

`Grid` 组件包含四个参数。`Header` 和 `Footer` 参数的类型是 `RenderFragment`，它代表一些标记（HTML、Blazor 组件），我们可以在使用 `Grid` 组件时指定这些标记（稍后在进一步解释 `Grid` 组件后，我们会看一个示例）。观察代码清单 4-2 中 `Grid` 组件里的 `<thead>` 元素。这里我们使用了 `@Header` razor 语法，告诉 `Grid` 组件将 `Header` 参数的标记放置在此处。`Footer` 同理。`Row` 参数的类型是 `RenderFragment<TItem>`，它是 `RenderFragment` 的泛型版本。在这种情况下，你可以指定能够访问 `TItem` 实例的标记，从而可以访问 `TItem` 的属性和方法。这里的 `Items` 参数是一个 `IReadOnlyList<TItem>`，它可以数据绑定到任何实现了 `IReadOnlyList<TItem>` 接口的类，例如 `List<T>`。观察代码清单 4-2 中的 `<tbody>` 元素。我们使用 `foreach` 循环遍历 `IReadOnlyList<TItem>` 中的所有 `TItem` 类型的项，然后使用 `@Row(item)` razor 语法应用 `Row` 参数，并将当前 `item` 作为参数传入。

## 使用网格模板化组件

现在来看一个使用 `Grid` 模板化组件的示例。打开 `Components.Advanced` 项目中的 `FetchData` 组件。将 `<table>` 替换为 `Grid` 组件，如代码清单 4-3 所示。

> **注意**  
> `FetchData` 组件使用了一些特性，例如 `@page` 和 `@inject`，我们将在后续章节中讨论，所以请先暂时接受这个示例。

`FetchData` 组件使用了 `Grid` 组件，并将 `Items` 参数指定为 `WeatherForecast` 实例的数组 `forecasts`。再次查看 `Grid` 组件中 `Items` 的类型：`IReadOnlyList<TItem>`。编译器足够智能，可以由此推断出 `Grid` 的类型参数（`TItem`）就是 `WeatherForecast` 类型。我喜欢类型推断！

```
@page "/fetchdata"
@inject HttpClient Http

<h1>Weather forecast</h1>
<p>This component demonstrates fetching data from the server.</p>

@if (forecasts == null)
{
    <p><em>Loading...</em></p>
}
else
{
    <Grid Items="forecasts">
        <Header>
            <table>
                <th>Date</th>
                <th>Temp. (C)</th>
                <th>Temp. (F)</th>
                <th>Summary</th>
            </tr>
        </Header>
        <Row>
            <tr>
                <td>@context.Date</td>
                <td>@context.TemperatureC</td>
                <td>@context.TemperatureF</td>
                <td>@context.Summary</td>
            </tr>
        </Row>
        <Footer>
            <tr>
                <td colspan="4">Spring is in the air!</td>
            </tr>
        </Footer>
    </Grid>
}

@code {
    private WeatherForecast[] forecasts;

    protected override async Task OnInitializedAsync()
    {
        forecasts = await Http.GetFromJsonAsync<WeatherForecast[]>("sample-data/weather.json");
    }

    public class WeatherForecast
    {
        public DateTime Date { get; set; }
        public int TemperatureC { get; set; }
        public string Summary { get; set; }
        public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);
    }
}
```

**代码清单 4-3**  
在 FetchData 组件中使用网格模板化组件

现在观察代码清单 4-3 中 `Grid` 组件的 `Header` 参数。这种语法会将 `<Header>` 元素内的任何内容绑定到 `Grid` 的 `Header` 参数（类型为 `RenderFragment`）。在此示例中，我们指定了一些 HTML 表格标题（`<th>`）。网格会将这些标题放入代码清单 4-2 中的表格行（`<tr>`）元素内。`Footer` 参数类似。

检查代码清单 4-3 中的 `Row` 参数。在 `<Row>` 元素内部，我们希望使用代码清单 4-2 中循环遍历的当前项。但如何访问当前项呢？默认情况下，Blazor 会将该项作为 `context` 参数（类型为 `TItem`）传递，因此你可以通过 `@context.Date` 来访问预报实例的日期。

你可以覆盖该参数的名称，如代码清单 4-4 所示。我们通过使用 `<Row Context="forecast">` 来利用 Blazor 提供的 `Context` 参数实现这一点。现在，可以使用 `forecast` 参数来访问循环中的项。你能猜到 `Grid` 的输出会是什么吗？

```
<Row Context="forecast">
    <tr>
        <td>@forecast.Date</td>
        <td>@forecast.TemperatureC</td>
        <td>@forecast.TemperatureF</td>
        <td>@forecast.Summary</td>
    </tr>
</Row>
<Footer>
    <tr>
        <td colspan="4">Spring is in the air!</td>
    </tr>
</Footer>
```

**代码清单 4-4**  
覆盖 Context 参数

运行解决方案，从导航菜单中选择“Fetch data”链接。欣赏你全新的模板化组件，如图 4-1 所示！

![../images/469993_3_En_4_Chapter/469993_3_En_4_Fig1_HTML.jpg](img/469993_3_En_4_Fig1_HTML.jpg)

**图 4-1**  
使用网格模板化组件显示天气预报

现在我们有了一个可复用的 `Grid` 组件，可以用来显示任何项列表，只需将列表传递给 `Items` 参数，并指定要在 `Header`、`Row` 和 `Footer` 参数中显示的内容即可！但还不止这些！

## 显式指定类型参数的类型

通常，编译器可以推断出 `TItem` 类型参数的类型，但如果结果不如预期，你可以显式指定类型。请注意，这就是类型参数的名称，与 `List<TItem>` 相同。你可以使用任何有意义的名称。只需在使用组件时，将类型参数指定为 `TItem`（即模板化组件中使用的类型参数名称）即可，如代码清单 4-5 所示。

```
<Grid TItem="WeatherForecast" Items="forecasts">
    ...
</Grid>
```

**代码清单 4-5**  
显式指定类型参数

## 使用泛型类型约束

使用 C# 泛型，你可以通过 `where` 语法对泛型类型指定约束。代码清单 4-6 展示了一个使用纯 C# 的示例。约束声明：将要用于 `T` 的任何类型都必须实现 `IDisposable` 接口。你可以在以下链接了解更多信息：[`docs.microsoft.com/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters`](https://docs.microsoft.com/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)。

```
public class DisposableList<T> where T : IDisposable
```

**代码清单 4-6**  
使用约束的泛型

对于模板化组件，我们也可以这样做。例如，我们可以声明 `Grid` 模板化组件的 `TItem` 应该实现 `IDisposable`，如代码清单 4-7 所示。

```
@typeparam TItem where TItem : IDisposable
```

**代码清单 4-7**  
在模板化组件中使用约束

## Razor 模板

在模板化组件中，可以使用 `RenderFragment` 类型的参数，然后通过标记为其赋值。也可以使用 Razor 模板为 `RenderFragment` 或 `RenderFragment<TItem>` 赋值。Razor 模板是一种定义 UI 片段的方式，例如 `@<span>Hello!</span>`，然后可以将其传入 `RenderFragment`。Razor 模板通常采用 `@<element>...</element>` 语法。在示例中，我们指定了一个不带任何参数的 `RenderFragment`，例如用于 `Grid` 组件的 `Header` 参数。但如果需要向 `RenderFragment<TItem>` 传入参数，则需要使用类似 lambda 函数的语法来创建 Razor 模板。可以将 Razor 模板视为创建 `RenderFragment` 的一种特殊 C# 语法。

来看一个示例。首先新建一个名为 `ListView` 的组件，如代码清单 4-8 和 4-9 所示。该组件将使用 HTML 元素 `<ul>` 和 `<li>` 显示一个无序列表（类型为 `TItem` 的项）。

```html
@typeparam TItem

@foreach (var item in Items)
{

    @ItemTemplate(item)

}
```

代码清单 4-9：模板化 ListView 组件的标记

```csharp
using Microsoft.AspNetCore.Components;
using System.Collections.Generic;
namespace Components.Advanced.Pages
{
    public partial class ListView
    {
        [Parameter]
        public RenderFragment ItemTemplate { get; set; }
        = default!;
        [Parameter]
        public IReadOnlyList Items { get; set; }
        = default!;
    }
}
```

代码清单 4-8：模板化 ListView 组件的代码

现在将 `ListView` 添加到 `FetchData` 组件中，如代码清单 4-10 所示（未改变的部分已省略）。`ItemTemplate` 参数现在使用 `forecastTemplate` 这个 `RenderFragment`，它在 `@code` 节中定义。请看代码清单 4-10 中的 `forecastTemplate`。它使用的语法非常类似 C# lambda 函数，以 `forecast` 为参数，并通过 `(forecast) => @<span>@forecast.Summary</span>` 的 Razor 语法返回一个 `RenderFragment<TItem>`。

在 `ListView` 组件的 `ItemTemplate` 中，我们就像调用 lambda 函数一样直接调用该模板。因此可以说，Razor 模板就像一个可调用的函数，返回一个 `RenderFragment`！

```csharp
@page "/fetchdata"
...

@forecastTemplate(context)

}
@code {
    private RenderFragment forecastTemplate =
        (forecast) => @@forecast.Summary;
...
```

代码清单 4-10：将 ListView 组件与 RenderFragment 结合使用

## 猪-假发语法

让我们更进一步：能否有 `RenderFragment<RenderFragment>`？目前我们的 `ListView<TItem>` 使用 `<ul>` 来包裹列表项，但如果 `ListView<TItem>` 的使用者想用 `<ol>` 或其他不同的元素呢？

查看 `ListView` 的标记（代码清单 4-9），这意味着我们希望用模板来替换外层（`<ul>`）标记，遍历列表项，并用另一个模板来渲染每一项。

新建一个名为 `ListView2` 的组件，如代码清单 4-11 和 4-12 所示（算是 `ListView` 的增强版）。注意在代码清单 4-11 中，`ListTemplate` 参数的类型是 `RenderFragment<RenderFragment>`。为什么需要这样呢？因为我们希望将 `ListTemplate` 作为包裹另一个 `RenderFragment` 的外层容器，所以 `RenderFragment<RenderFragment>` 是合理的。

```csharp
using Microsoft.AspNetCore.Components;
using System.Collections.Generic;
namespace Components.Advanced.Pages
{
    public partial class ListView2
    {
        [Parameter]
        public RenderFragment? ListTemplate
        { get; set; }
        [Parameter]
        public RenderFragment ItemTemplate
        { get; set; } = default!;
        [Parameter]
        public IReadOnlyList Items
        { get; set; } = default!;
    }
}
```

代码清单 4-11：使用 RenderFragment

```html
@typeparam TItem
@if(ListTemplate is null )
{
    <ul>
    @foreach (var item in Items)
    {
        <li>
            @ItemTemplate(item)
        </li>
    }
    </ul>
} else
{
}
```

代码清单 4-12：ListView2 组件

目前 `ListView2` 的标记中，如果未使用 `ListTemplate`（因此将其设为可为空）则会使用默认的 `<ul>` 列表。但现在我们需要讨论如何使用 `ListTemplate`。我们的目标是什么？希望 `ListTemplate` 能包裹那个随后会调用 `ItemTemplate` 的 `foreach` 循环。因此需要向 `ListTemplate` 传入一个包含 `foreach` 循环的 `RenderFragment`。但如何在组件中实现这一点呢？

请允许我介绍 *猪-假发语法*：`@:@{`。之所以这么叫，是因为它看起来像一头发着脾气、戴着假发的猪（这个说法可不是我发明的！）。

在我们的 `ListView2` 组件内部，我们将像代码清单 4-13 所示那样调用 `ListTemplate`，其中使用了猪-假发语法，传入一个遍历每个项并调用 `ItemTemplate` 的 `RenderFragment`。猪-假发语法由两部分组成：`@:` 部分告诉 Razor 切换到 C# 模式，而 `@{` 告诉 C# 编译器创建一个 Razor 模板。

```html
@typeparam TItem
@if(ListTemplate is null )
{
    <ul>
    @foreach (var item in Items)
    {
        <li>
            @ItemTemplate(item)
        </li>
    }
    </ul>
} else
{
    @ListTemplate(
        @:@{
            foreach(var item in Items)
            {
                @ItemTemplate(item)
            }
        }
    )
}
```

代码清单 4-13：使用猪-假发语法

现在开始使用 `ListView2` 组件，如代码清单 4-14 所示。请将其添加到 `FetchData` 组件中，放在第一个 `ListView` 的下方。由于 `ListTemplate` 接受一个 `RenderFragment` 作为参数，我们在这里调用这个上下文（称为 `innerTemplate`），并用列表的标记将其包裹起来。这将调用 `foreach` 循环，进而调用 `ItemTemplate`。因此，作为 `ListView2` 组件的使用者，你提供了 `ListTemplate`，同时也要调用 `innerTemplate`，以允许 `ListView2` 组件渲染它的猪-假发模板。呼……

```html
<ol>
    @innerTemplate
</ol>

@code {
    RenderFragment<WeatherForecast> forecastTemplate = (forecast) => @<span>@forecast.Summary</span>;
}
```

代码清单 4-14：使用带 ListTemplate 的模板化组件

## 使用 Blazor 错误边界

使用像模板化组件这样的可复用组件时，你允许组件使用者注入他们自己的逻辑。但如果那个逻辑有缺陷并开始抛出异常怎么办？Blazor 错误边界允许你在组件内部处理异常，并提供友好的 UI 来指示问题，而不会让异常拖垮整个页面。

来看一个例子：首先更新 `WeatherForecast` 类，在温度过低时抛出异常，如代码清单 4-15 所示。

```csharp
public class WeatherForecast
{
    public DateTime Date { get; set; }
    public int TemperatureC { get; set; }
    public string? Summary { get; set; }
    public int TemperatureF
        => TemperatureC > 0 ? 32 + (int)(TemperatureC / 0.5556)
        : throw new DivideByZeroException();
}
```

代码清单 4-15：模拟有缺陷的逻辑

运行应用程序并选择 `FetchData` 组件，整个页面会崩溃。这不是一个好的用户体验。

更新 `Grid` 模板化组件，使用 `ErrorBoundary` 组件，如代码清单 4-16 所示。如果想在内部元素抛出异常时显示错误 UI，只需用 `ErrorBoundary` 将其包裹起来。

```html
@typeparam TItem

<ErrorBoundary>
    <HeaderTemplate>
        @Header
    </HeaderTemplate>
    <RowTemplate>
        @foreach (var item in Items)
        {
            <tr>
                @Row(item)
            </tr>
        }
    </RowTemplate>
    <FooterTemplate>
        @Footer
    </FooterTemplate>
</ErrorBoundary>
```

代码清单 4-16：使用 ErrorBoundary

运行应用程序并选择 `FetchData` 组件，现在错误将如图 4-2 所示显示。

![../images/469993_3_En_4_Chapter/469993_3_En_4_Fig2_HTML.jpg](img/469993_3_En_4_Fig2_HTML.jpg)

图 4-2：使用 ErrorBoundary

## 默认情况下，`ErrorBoundary` 的错误 UI 使用一个带有 `blazor-error-boundary` CSS 类的空 `div`。你可以自定义这个 CSS 类来更改整个应用程序的错误 UI。

你还可以使用 `ErrorContent` 参数自定义特定 `ErrorBoundary` 组件的错误 UI，示例如代码清单 4-17 所示。

```
@Row(item)

Too cold!

Listing 4-17
Customizing an ErrorBoundary
```

## 构建组件库

组件应该是可复用的。但你不希望通过在项目间复制粘贴来复用组件。这种情况下，构建一个 `组件库` 要好得多，而且你会发现这并不难！将 Blazor 组件放入组件库后，你可以将其包含到不同的 Blazor 项目中，既可用于客户端 Blazor 也可用于服务器端 Blazor，甚至可以将其发布为 `NuGet` 包！现在我们要做的是将 `Grid` 和 `ListView2` 组件移到一个库中，然后在我们的 Blazor 项目中使用这个库。

## 创建组件库项目

根据你的开发环境，创建组件库的方式有所不同。我们将介绍如何使用 Visual Studio 和 `dotnet` CLI（它与开发环境无关，因此无论你选择哪种 IDE 都能使用）。

使用 Visual Studio 时，右键单击解决方案，选择“添加新项目”。查找 Razor 类库项目模板，如图 4-3 所示。

![../images/469993_3_En_4_Chapter/469993_3_En_4_Fig3_HTML.jpg](img/469993_3_En_4_Fig3_HTML.jpg)

图 4-3
添加新的组件库项目

单击“下一步”。将此项目命名为 `Components.Library`，选择其他项目旁边的文件夹，然后单击“下一步”。在下一个屏幕中，单击“创建”。

使用 `dotnet` CLI 时，打开命令提示符或使用 Visual Studio Code 中的集成终端（你可以使用 `Ctrl-`` 作为快捷键来切换 Code 中的终端）。将当前目录更改为其他项目所在的文件夹。键入以下命令：

```
dotnet new razorclasslib -n Components.Library
```

`dotnet new` 命令将基于 `razorclasslib` 模板创建一个新项目。如果希望将项目创建在子目录中，可以使用 `-o <<子目录>>` 参数指定。

执行此命令后，你应该会看到类似下面的输出：

```
The template "Razor Class Library" was created successfully.
```

切换到解决方案的目录。通过键入以下命令将其添加到解决方案中（其中 `<<path-to>>` 是供你替换的占位符）：

```
dotnet sln add >Components.Library
```

## 向库中添加组件

首先，打开 `Components.Library` 项目文件，添加对可为空引用类型的支持：

```
<PropertyGroup>
  <Nullable>enable</Nullable>
  <TargetFramework>net6.0</TargetFramework>
</PropertyGroup>
```

同时删除库项目中所有现有的文件（`_Imports.razor` 文件和 `wwwroot` 文件夹除外）。之前我们构建了几个模板化组件。其中一些组件的可复用性很强，因此我们将把它们移到库项目中。从 `Grid` 开始。将 `Grid.razor` 和 `Grid.razor.cs` 文件从你的 `Components.Advanced` 项目移动到 `Components.Library` 项目（可以使用 Shift + 拖放）。对 `ListView2` 组件执行相同操作。这两个组件仍然使用客户端的命名空间，因此请将它们的命名空间更新为 `Components.Library`。生成库项目应该会成功。生成解决方案时，客户端项目仍会出现编译器错误，因为我们需要从客户端项目添加对组件库的引用，这将在下一部分修复。

## 从你的项目中引用库

现在库已经准备好，我们将在项目中使用它。库的工作方式意味着我们也可以在其它项目中使用它（就像 .NET 中的任何其他库项目一样）。嘿，你甚至可以把它做成一个 NuGet 包（如需更多信息，请查看 [`https://docs.microsoft.com/dotnet/core/deploying/creating-nuget-packages`](https://docs.microsoft.com/dotnet/core/deploying/creating-nuget-packages)），让全世界享受你的成果！要在项目中使用我们的组件库，有两种选择。

使用 Visual Studio 时，首先右键单击客户端项目，选择“添加”➤“项目引用”。确保勾选 `Components.Library`，然后单击“确定”。Blazor 组件库只是另一种库/程序集。

使用项目文件（例如使用 Visual Studio Code）时，打开 `Components.Advanced.csproj` 文件，向其中添加 `<ProjectReference>` 元素，如代码清单 4-18 所示。

```
...

Listing 4-18
Add a Reference to Another Project
```

## 使用库组件

现在你已经添加了对组件库的引用，就可以像使用任何其他组件一样使用这些组件，只不过这些组件位于另一个命名空间中。就像在 C# 中一样，你可以使用完全限定名称来引用组件，如代码清单 4-19 所示。

```
...

Listing 4-19
Using the Fully Qualified Component Name
```

并且与 C# 中一样，你可以添加 `@using` 语句，以便直接使用组件的名称，如代码清单 4-20 所示。将 `@using` 语句添加到 razor 文件的顶部。

```
@page "/fetchdata"
@inject HttpClient Http
@using Components.Library
...

...
Listing 4-20
Add a @using Statement in Razor
```

使用 razor 时，你可以将 `@using` 语句添加到 `_Imports.razor` 文件中，如代码清单 4-21 所示，这将使你在同一目录或子目录中的所有 `.razor` 文件中都能使用该命名空间。最简单的理解方式是：Blazor 会将 `_Imports.razor` 文件的内容复制到该目录及子目录中每个 `.razor` 文件的顶部。

```
@using System.Net.Http
@using System.Net.Http.Json
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.AspNetCore.Components.Web.Virtualization
@using Microsoft.AspNetCore.Components.WebAssembly.Http
@using Microsoft.JSInterop
@using Components.Advanced
@using Components.Advanced.Shared
@using Components.Library @* Added using *@
Listing 4-21
Add a @using to _Imports.razor
```

现在你的解决方案应该可以编译并像以前一样运行了。为什么我们要将组件移入组件库？是为了让组件库中的组件可以被其他项目复用。只需添加对库的引用，就可以使用其中的组件！

## 组件库中的静态资源

也许你想在组件库中使用图像（或一些其他静态文件，如 CSS 或 JavaScript）。Blazor 运行时要求你将静态资源放在项目的 `wwwroot` 文件夹中。如果你希望静态资源位于应用程序中而不是库中，则应将它们放在应用程序项目的 `wwwroot` 文件夹中。对于这两种情况，都需要将它们放在 `wwwroot` 文件夹中；唯一的区别在于，对于库项目，你需要使用不同的 URL。

我从 https://openclipart.org/ 下载了一张云朵图片，并将其复制到 `wwwroot` 文件夹下（任意图片均可）。然后，你可以使用指向该资源内容路径的 URL 来引用这个静态资源。如果资源位于 Blazor 应用的项目中，路径从 `wwwroot` 文件夹开始；但对于库项目，URL 应以 `_content/{LibraryProjectName}` 开头，并指向库项目中的 `wwwroot` 文件夹。例如，要引用 `Components.Library` 项目中的 `cloud.png` 文件，请打开 `Index.razor`，并按照代码清单 4-22 添加图片。

```
@page "/"
Hello, world!
Welcome to your new app.

Listing 4-22
Referring to a Static Resource in a Component Library
```

运行项目，你应该能看到图片。你也可以在主项目中使用相同的 URL 引用组件库中的静态内容。

## 虚拟化

有时你需要显示大量数据，可能有数千行。如果使用简单的 `foreach` 循环为每一行创建 UI，你会在数据加载与呈现之间感受到明显的延迟，因为 Blazor 运行时需要为每一行创建 UI。这里，我们将了解内置的虚拟化功能，它只渲染可见的行。

### 显示大量行

首先，为数据构建一个类，再构建一个能生成大量此类数据实例的类。

在 `Components.Advanced` 项目中添加一个 `Data` 文件夹，然后添加代码清单 4-23 中的 `Measurement` 类。你也可以从本书的源码中复制这个类，以节省输入时间。

```
using System;
namespace Components.Advanced.Data
{
    public class Measurement
    {
        public Guid Guid { get; set; }
        public double Min { get; set; }
        public double Avg { get; set; }
        public double Max { get; set; }
    }
}
Listing 4-23
The Measurement Class
```

现在，将代码清单 4-24 中的 `MeasurementsService` 类添加到 `Data` 文件夹。`MeasurementsService` 类只有一个 `GetMeasurements()` 方法，该方法返回大量行。你可以修改 `nrOfRows` 常量来调整行数。那么，为什么 `GetMeasurements()` 方法返回 `ValueTask<T>`？因为这允许我稍后改变主意，调用某个异步方法（例如，通过 REST 调用获取数据）。你可以把 `ValueTask<T>` 理解为 `T` 和 `Task<T>` 的联合，让你可以选择同步或异步实现方法。关于 `ValueTask<T>` 的更多信息，请参阅 https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/。

```
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
namespace Components.Advanced.Data
{
    public class MeasurementsService
    {
        public ValueTask<List<Measurement>> GetMeasurements()
        {
            const int nrOfRows = 5000;
            var result = new List<Measurement>();
            var rnd = new Random();
            for (int i = 0; i < nrOfRows; i++)
            {
                var baseValue = rnd.NextDouble() * 100;
                result.Add(new Measurement
                {
                    Guid = Guid.NewGuid(),
                    Min = baseValue - 10,
                    Avg = baseValue,
                    Max = baseValue + 10
                });
            }
            return new ValueTask<List<Measurement>>(result);
        }
    }
}
Listing 4-24
The MeasurementsService Class
```

将代码清单 4-25 中名为 `NonVirtualMeasurements` 的 Razor 组件添加到 `Pages` 文件夹。同样，你可以从提供的源码中复制。这个组件看起来很像 `FetchData` 组件：我们获取数据，然后用 `foreach` 循环遍历。`NonVirtualMeasurements` 组件还包含一些逻辑，通过 .NET 的 `Stopwatch` 类来显示渲染该组件所花费的时间。`Stopwatch` 类有 `Start()` 和 `Stop()` 方法，可以测量它们之间的时间间隔。

```
@using Components.Advanced.Data
@using System.Diagnostics
@if (measurements is null)
{
    <p>Loading...</p>
}
else
{
    <table class="table">
        <thead>
            <tr><th>Guid</th><th>Min</th><th>Avg</th><th>Max</th></tr>
        </thead>
        <tbody>
            @foreach (var measurement in measurements)
            {
                 <tr>
                     <td>@measurement.Guid.ToString()</td>
                     <td>@measurement.Min</td>
                     <td>@measurement.Avg</td>
                     <td>@measurement.Max</td>
                 </tr>
            }
        </tbody>
    </table>
}
```


```csharp
}
@code {
private List<Measurement>? measurements;
private Stopwatch timer = new Stopwatch();
protected override async Task OnInitializedAsync()
{
    MeasurementsService measurementService = new MeasurementsService();
    measurements = await measurementService.GetMeasurements();
    timer.Start();
}
protected override void OnAfterRender(bool firstRender)
{
    timer.Stop();
    Console.WriteLine($"Full rendering took {timer.ElapsedMilliseconds} ms.");
}
}
```

清单 4-25 显示多行的组件

要完成这部分演示，请将 `NonVirtualMeasurements` 组件添加到你的 `Index.razor` 文件中，如清单 4-26 所示。

```razor
@page "/"
Hello, world!
Welcome to your new app.

Listing 4-26
Using the NonVirtualMeasurements Component
```

构建并运行应用程序。根据计算机的速度，你会看到 Blazor 构建 UI 时有明显的延迟（甚至可能内存不足或浏览器崩溃！）。我们还可以查看浏览器的调试控制台，了解渲染花费了多长时间。在我的机器上，得到了以下输出：

```
Full rendering took 746 ms.
```

考虑到所创建的行数，这还不算太差。

## 使用 Virtualize 组件

那么我们如何减轻负担？Blazor 正好有一个 `Virtualize` 组件！`Virtualize` 组件只会为可见的行创建 UI，根据屏幕高度，此演示中渲染的行数大约为 20 行。比 5000 行好多了！滚动时，`Virtualize` 组件会动态渲染变为可见的新行。这有一些限制。首先，所有行的高度应相同；否则，`Virtualize` 组件在不渲染所有前面的行的情况下，无法计算要渲染的行。只有在有很多不可见行时才应使用此组件。是时候看看实际效果了。复制粘贴 `NonVirtualMeasurements.razor` 文件，并将其命名为 `VirtualMeasurements.razor`。将 `foreach` 循环替换为清单 4-27 所示。`Virtualize` 组件是一个模板化组件，通过 `Items` 参数接收其项，并使用 `Virtualize.ItemContent` 参数渲染每个项。可以把 `<ItemContent>` 视为 `for` 循环的主体。

```razor
<Virtualize Items="measurements" Context="measurement">
    <ItemContent>
        <tr>
            <td>@measurement.Guid.ToString()</td>
            <td>@measurement.Min</td>
            <td>@measurement.Avg</td>
            <td>@measurement.Max</td>
        </tr>
    </ItemContent>
</Virtualize>

Listing 4-27
Replace the foreach with the Virtualize Component
```

将 `Index.razor` 中的 `NonVirtualMeasurements` 组件替换为 `VirtualMeasurements` 组件。

构建并运行。现在 UI 几乎瞬间渲染完成，当我查看浏览器的调试控制台时，看到：

```
Full rendering took 28 ms.
```

快多了！尝试滚动，滚动非常流畅！使用 `Virtualize` 组件，几乎不费力气就能获得很多功能。但这还不是全部！

## 添加分页

我们还可以做更多。我们的组件从服务加载所有数据，而我们只显示一小部分行。使用 `Virtualize` 组件，我们可以改变服务，使其只返回正在显示的行。我们通过设置 `Virtualize` 组件的 `ItemsProvider` 参数来实现，这是一个异步委托，接受 `ItemsProviderRequest` 并返回 `ItemsProviderResult<T>`。

让我们修改测量数据来实现这一点。首先，在 `MeasurementsService` 类中实现 `GetMeasurementsPage` 方法，如清单 4-28 所示。该方法返回一个元组，包含行的片段和总行数（所有行，不仅仅是片段大小）。

```csharp
public ValueTask<(List<Measurement>, int)> GetMeasurementsPage
(int from, int count, CancellationToken cancellationToken)
{
    const int maxMeasurements = 5000;
    var result = new List<Measurement>();
    var rnd = new Random();
    count = Math.Max(0, Math.Min(count, maxMeasurements - from));
    for (int i = 0; i < count; i++)
    {
        result.Add(new Measurement()
        {
            Guid = Guid.NewGuid(),
            Min = rnd.Next(40),
            Avg = rnd.Next(40),
            Max = rnd.Next(40, 100)
        });
    }
    return new ValueTask<(List<Measurement>, int)>((result, maxMeasurements));
}
```

清单 4-28 向 MeasurementsService 添加分页



## 动态组件

复制粘贴 `VirtualMeasurements.razor` 文件并将其命名为 `PagedVirtualMeasurements.razor`。然后像清单 4-29 中那样，使用 `ItemsProvider` 参数更新 `Virtualize` 组件。现在 `Virtualize` 组件会要求 `ItemsProvider` 获取若干行数据。当然，它需要估算屏幕上一屏能显示多少行，因此我还提供了 `ItemSize` 参数。

`ItemsProvider` 是一个异步方法，它接受一个 `ItemsProviderRequest` 参数，该参数包含三个属性：`StartIndex`、`Count` 和 `CancellationToken`。我们利用这些属性调用 `GetMeasurementPage()` 方法，该方法返回一个行集合以及总行数。然后将其作为 `ItemsProviderResult` 返回。

```
@using Components.Advanced.Data
@using System.Diagnostics

<Virtualize ItemsProvider="LoadMeasurements" ItemSize="50">
    <ItemContent>
        <tr>
            <th>Guid</th>
            <th>Min</th>
            <th>Avg</th>
            <th>Max</th>
        </tr>
        <tr>
            <td>@measurement.Guid.ToString()</td>
            <td>@measurement.Min</td>
            <td>@measurement.Avg</td>
            <td>@measurement.Max</td>
        </tr>
    </ItemContent>
    <Placeholder>
        <tr>
            <td colspan="4">Loading...</td>
        </tr>
    </Placeholder>
</Virtualize>

@code {
    private async ValueTask<ItemsProviderResult<Measurement>> LoadMeasurements(ItemsProviderRequest request)
    {
        MeasurementsService measurementService = new MeasurementsService();
        var (measurements, totalItemCount) = await measurementService.GetMeasurementsPage(request.StartIndex, request.Count, request.CancellationToken);
        return new ItemsProviderResult<Measurement>(measurements, totalItemCount);
    }

    private Stopwatch timer = new Stopwatch();

    protected override void OnInitialized()
    {
        timer.Start();
    }

    protected override void OnAfterRender(bool firstRender)
    {
        timer.Stop();
        Console.WriteLine($"Full rendering took {timer.ElapsedMilliseconds} ms.");
    }
}
```

清单 4-29 使用 ItemsProvider

在 `Index.razor` 中，将 `VirtualMeasurements` 组件替换为 `PagedVirtualMeasurements` 组件。现在我们可以运行了。体验依然非常流畅。UI 瞬间渲染，滚动也很快。当然，这里有点取巧。我们并没有模拟通过网络获取数据时可能存在的延迟。让我们模拟一下。通过添加清单 4-30 中的延迟来减慢 `GetMeasurementsPage()` 方法。这里我们添加了一个 `Task.Delay` 调用来模拟延迟。你可以调整 `delay` 常量使速度更慢。

```
public async ValueTask<(IEnumerable<Measurement>, int)> GetMeasurementsPage(int from, int count, CancellationToken cancellationToken)
{
    const int maxMeasurements = 5000;

    // Start Add delay
    const int delay = 50;
    await Task.Delay(delay, cancellationToken);
    // End Add delay

    var result = new List<Measurement>();
    var rnd = new Random();
    count = Math.Max(0, Math.Min(count, maxMeasurements - from));

    for (int i = 0; i < count; i += 1)
    {
        result.Add(new Measurement()
        {
            Guid = Guid.NewGuid(),
            Min = rnd.Next(0, 100),
            Avg = rnd.Next(100, 300),
            Max = rnd.Next(300, 400),
        });
    }

    return (result, maxMeasurements);
}
```

清单 4-30 使用 Task.Delay 模拟缓慢获取

运行它并开始滚动。由于延迟的存在，`Virtualize` 组件可能暂时没有可渲染的行，因此会显示 `Placeholder` 参数指定的占位符。当然，一旦行数据加载完成，占位符就会被 `ItemContent` 替换。

## 动态组件

有时候你可能不知道需要渲染哪个组件来显示 UI。或许你需要等待用户做出选择，然后根据用户的选择显示相应的组件。你打算怎么做？你可以为每个选项编写复杂的 `if` 语句，但这样很快就会变成维护的噩梦！不过，Blazor 现在提供了 `DynamicComponent` 组件，使得在运行时选择组件变得容易。假设你想开一家宠物旅馆，人们需要能够登记他们的宠物。起初，你只接收猫和狗，但长远来看，你可能想接收其他动物。那么你可以先从清单 4-31 中的 `enum` 开始。

```
namespace Components.Advanced.Data
{
    public enum AnimalKind
    {
        Unknown,
        Dog,
        Cat
    }
}
```

清单 4-31 AnimalKind 枚举

接下来，你添加清单 4-32 中的类，每种 `Animal` 对应一个类，并利用继承来更方便地重用部分属性。

```
namespace Components.Advanced.Data
{
    public class Animal
    {
        public string Name { get; set; } = string.Empty;
    }

    public class Dog : Animal
    {
        public bool IsAGoodDog { get; set; }
    }

    public class Cat : Animal
    {
        public bool Scratches { get; set; }
    }
}
```

清单 4-32 不同种类的动物

你还需要一些组件，每种动物对应一个。让我们从清单 4-33 中的 `Animal` 基类组件开始。是的，Blazor 组件如果继承自 `ComponentBase`，你也可以使用继承！

```
using Components.Advanced.Data;
using Microsoft.AspNetCore.Components;

namespace Components.Advanced.Pages
{
    public partial class AnimalComponent : ComponentBase
    {
        [Parameter]
        public EventCallback ValidSubmit { get; set; }
    }
}
```

清单 4-33 AnimalComponent 基类

现在我们从它派生出 `CatComponent`，如清单 4-34 和 4-35 所示。所有这些你应该都已熟悉，只是标记中你会看到继承另一个组件的语法：`@inherits AnimalComponent` 告诉编译器从 `AnimalComponent` 而不是 `ComponentBase` 派生。

```
@inherits AnimalComponent

<EditForm Model="@Instance" OnValidSubmit="@ValidSubmit">
    <div>
        <label>Name:</label>
        <InputText @bind-Value="Instance.Name" />
    </div>
    <div>
        <label>Scratches</label>
        <InputCheckbox @bind-Value="Instance.Scratches" />
    </div>
    <button type="submit">Save</button>
</EditForm>
```

清单 4-35 CatComponent 标记

```
using Components.Advanced.Data;
using Microsoft.AspNetCore.Components;

namespace Components.Advanced.Pages
{
    public partial class CatComponent
    {
        [Parameter]
        public Cat Instance { get; set; } = default!;
    }
}
```

清单 4-34 CatComponent 代码

以非常相似的方式（意味着你可以复制粘贴大部分内容），我们有了 `DogComponent`，如清单 4-36 和 4-37 所示。

```
@inherits AnimalComponent

<EditForm Model="@Instance" OnValidSubmit="@ValidSubmit">
    <div>
        <label>Name:</label>
        <InputText @bind-Value="Instance.Name" />
    </div>
    <div>
        <label>Is a good dog</label>
        <InputCheckbox @bind-Value="Instance.IsAGoodDog" />
    </div>
    <button type="submit">Save</button>
</EditForm>
```

清单 4-37 DogComponent 标记

```
using Components.Advanced.Data;
using Microsoft.AspNetCore.Components;

namespace Components.Advanced.Pages
{
    public partial class DogComponent
    {
        [Parameter]
        public Dog Instance { get; set; } = default!;
    }
}
```

清单 4-36 DogComponent 代码

现在添加一个名为 `AnimalSelector` 的新组件，如清单 4-38 所示。这个组件将使用 `DynamicComponent`。为什么？因为我们将让用户选择一种动物，然后显示与该动物匹配的组件。

```
<select @onchange="AnimalSelected">
    <option value="">Please select:</option>
    @foreach (AnimalKind kind in Enum.GetValues(typeof(AnimalKind)))
    {
        <option value="@kind.ToString()">@kind.ToString()</option>
    }
</select>

<DynamicComponent Type="@MetaData?.ComponentType" Parameters="@MetaData?.Parameters" />
```

清单 4-38 AnimalSelector 标记

现在当用户选择一种动物时，我们调用 `AnimalSelected()` 方法，见清单 4-39。该方法接收一个包含 `AnimalKind` 值的字符串实例，因此我们将该字符串解析为 `AnimalKind`，并使用该值选择 `ComponentMetaData` 类的实例。

```
using Components.Advanced.Data;
using System;

namespace Components.Advanced.Pages
{
    public partial class AnimalSelector
    {
        ComponentMetaData? MetaData;

        private void AnimalSelected(object? value)
        {
            string? val = value?.ToString();
            if (Enum.TryParse(val, out AnimalKind kind))
            {
                MetaData = kind.ToMetaData();
            }
        }
    }
}
```

清单 4-39 AnimalSelector 代码



## 组件元数据

清单 [4-40] 中的 `ComponentMetaData` 包含哪些内容？它包含一个 `Type` 属性（没错，类型为 `Type`）和一个名为 `Dictionary<string,object>` 的 `Parameters` 属性。这些属性被 `DynamicComponent` 用于选择要显示的组件（例如，当 `Type` 为 `CatComponent` 时，`DynamicComponent` 会将自身替换为 `CatComponent`）。现在，`CatComponent` 有一个 `[Parameter]` 属性（名为 `Instance`），因此 `DynamicComponent` 需要提供这个参数。`ComponentMetaData` 的 `Parameters` 字典将包含一个名为 `Instance` 的键，其值即为 `Instance` 参数设置的值。

```csharp
using System;
using System.Collections.Generic;
namespace Components.Advanced.Data
{
    public class ComponentMetaData
    {
        public ComponentMetaData(Type type, Dictionary parameters)
        {
            Type = type;
            Parameters = parameters;
        }
        public Type Type { get; set; }
        public Dictionary Parameters { get; }
    }
}
```

清单 4-40 ComponentMetaData 类

还有一个细节可以完善这个示例：看一下清单 [4-39] 中的 `AnimalSelected` 方法。我们如何将 `AnimalKind` 转换为 `ComponentMetaData` 实例？为此，我在清单 [4-41] 的 `AnimalMetaData` 类中编写了一个 `ToMetaData` 扩展方法。该方法使用了新的 C# 模式匹配 `switch` 语句，非常适合此类需求。在这里，我们根据 `AnimalKind` 的值进行分支切换：如果是 `Dog`，则返回狗的 `ComponentMetaData`；类似地处理 `Cat`；对于其余所有情况（使用 `_` 弃元语法），我们返回 `null` 值。

```csharp
using Components.Advanced.Pages;
using System.Collections.Generic;
namespace Components.Advanced.Data
{
    public static class AnimalMetaData
    {
        private static Dictionary ToParameters(this object instance)
            => new Dictionary { { "Instance", instance } };
        public static ComponentMetaData? ToMetaData(this AnimalKind animal)
            => animal switch
            {
                AnimalKind.Dog => new ComponentMetaData(typeof(DogComponent),
                                  new Dog().ToParameters()),
                AnimalKind.Cat => new ComponentMetaData(typeof(CatComponent),
                                  new Cat().ToParameters()),
                _ => null
            };
    }
}
```

清单 4-41 AnimalMetaData 类

为了完成 `AnimalSelector` 组件，我们将查看 `MetaData` 属性的值（见清单 [3-39]），并使用 `DynamicComponent` 为所选动物选择合适的组件并设置其参数，如清单 [4-42] 所示。

```html
<select @bind="selectedAnimal">
    <option value="@null">请选择：</option>
    @foreach (AnimalKind kind in Enum.GetValues(typeof(AnimalKind)))
    {
        <option value="@kind">@kind.ToString()</option>
    }
</select>

@if (MetaData is not null)
{
    <DynamicComponent Type="@MetaData.Type" Parameters="@MetaData.Parameters" />
}
```

清单 4-42 完成 AnimalSelector 组件

将 `AnimalSelector` 添加到你的 `Index` 组件中（如清单 [4-43] 所示）。

```html
@page "/"

<AnimalSelector />
```

清单 4-43 包含 AnimalSelector 的 Index 组件

运行应用程序。现在当你选择一种动物时，会显示相应的编辑器，如图 [4-4] 所示。

![../images/469993_3_En_4_Chapter/469993_3_En_4_Fig4_HTML.jpg](img/469993_3_En_4_Fig4_HTML.jpg)

图 4-4 选择 Dog 后的 AnimalSelector

## 组件复用与 PizzaPlace

在第 [3] 章中，我们为 `PizzaPlace` 应用程序构建了几个组件。当时存在进一步复用的机会，现在我们将在本章中实现它。我们将构建一个用于显示披萨列表的模板化组件，然后复用它来显示菜单和购物篮。打开上一章（或本书附带的源代码）中的 `PizzaPlace` 解决方案。

首先回顾一下。我们有一个 `PizzaItem` 组件用于显示 `Pizza` 的详细信息；还有一个 `PizzaList` 组件用于显示菜单中的披萨；以及一个 `ShoppingBasket` 组件用于列出订单中的披萨。`PizzaList` 和 `ShoppingBasket` 都会遍历列表，因此这里存在复用的机会。按照清单 [4-44] 和 [4-45] 创建一个名为 `ItemList` 的新组件。其中，我们有类型为 `RenderFragment?` 的 `Header` 和 `Footer`，以及类型为 `RenderFragment<TItem>` 的 `RowTemplate` 参数。`Header` 和 `Footer` 参数是可选的，因此我们使用 `@if`。此外还有一个类型为 `IEnumerable<TItem>` 的 `Items` 参数，这个参数允许编译器在赋值集合时推断 `TItem` 的类型。我们使用 `@foreach` 遍历该参数，并调用 `RowTemplate`。

```html
@typeparam TItem
@if (Header is not null)
{
    @Header
}
@foreach (TItem item in Items)
{
    @RowTemplate(item)
}
@if (Footer is not null)
{
    @Footer
}
```

清单 4-45 ItemList 组件的标记

```csharp
using Microsoft.AspNetCore.Components;
using System.Collections.Generic;
namespace PizzaPlace.Client.Pages
{
    public partial class ItemList
    {
        [Parameter]
        public RenderFragment? Header { get; set; }
        [Parameter]
        public RenderFragment RowTemplate { get; set; } = default!;
        [Parameter]
        public RenderFragment? Footer { get; set; }
        [Parameter]
        public IEnumerable Items { get; set; } = default!;
    }
}
```

清单 4-44 ItemList 组件的代码

现在我们有了这个模板化组件，就可以同时在 `PizzaList` 和 `ShoppingBasket` 组件中使用它。

按清单 [4-46] 更新 `PizzaList` 组件的标记。

```html
<ItemList Items="Pizzas" Header="@Title">
    <RowTemplate>
        <PizzaItem Pizza="@context" />
    </RowTemplate>
</ItemList>
```

清单 4-46 使用 ItemList 的 PizzaList 组件

然后用清单 [4-47] 替换 `ShoppingBasket` 的标记。

```html
@if (Pizzas.Any())
{
    <ItemList Items="Pizzas" Header="Your current order">
        <Header>
            <button class="btn btn-danger float-right"
                    @onclick="ClearBasket">
                Clear
            </button>
        </Header>
        <RowTemplate>
            <li class="list-group-item">
                @context.Name - @($"{context.Price:0.00}")
                <button class="btn btn-sm btn-danger float-right"
                        @onclick="() => Selected.InvokeAsync(context)">
                    Remove
                </button>
            </li>
        </RowTemplate>
        <Footer>
            <strong>Total: @($"{TotalPrice:0.00}")</strong>
        </Footer>
    </ItemList>
}
```

清单 4-47 使用 ItemList 的 ShoppingBasket 组件

现在，我们通过添加一个模板化组件增强了 `PizzaPlace` 应用程序，并在 `PizzaList` 和 `ShoppingBasket` 组件中复用了它。编译并运行，`PizzaPlace` 应用程序应能像以前一样正常工作。

## 总结

在本章中，我们了解到在 Blazor 中可以构建模板化组件，它们类似于泛型类。这些模板化组件可以通过参数化来呈现不同的 UI，从而具有相当高的可复用性！我们讨论了 Razor 模板，它允许我们在 C# 中编写标记，并看到了奇怪的 pig-wig 语法。我们可以构建组件库以最大限度地复用我们的组件。最后，我们了解了虚拟化——处理大型列表的绝佳方法，以及动态组件如何在运行时提供灵活性。我们通过构建一个简单但需要在多处使用的显示披萨列表的模板化组件来应用这些知识。

