# 生成并运行。等待 5 秒。警告框应该隐藏！

通常，对于父子组件通信（如事件和双向数据绑定），你应该优先使用 `EventCallback<T>` 而不是普通委托。但也有例外情况（例如，`EventCallback` 会触发组件重新渲染，这可能成为问题，此时使用委托可以解决）。

## 引用子组件

通常，你应该优先使用数据绑定让组件之间相互通信。这样，除了数据绑定之外，一个组件无需了解另一个组件的任何信息。这也让 Blazor 运行时负责根据变更更新组件。

不过，你也可以直接与子组件交互。来看一个示例：我们希望可关闭的警告框通过调用其 `Dismiss` 方法消失。请更新你的代码以匹配清单 3-17，其中我们使用 `@ref` 语法将组件的引用放入一个字段。请确保该字段的类型与组件类型一致。

```razor
@page "/"
Hello, world!

Blazor is so cool!

<Toggle @onclick="ToggleAlert" />
@if (ShowAlert)
{
    <DismissibleAlert @ref="alert" />
}
<button @onclick="() => alert.Dismiss()">Dismiss alert</button>

@code {
    public bool ShowAlert { get; set; } = true;
    public void ToggleAlert()
    {
        ShowAlert = !ShowAlert;
    }
    private DismissibleAlert alert = default!;
}
```
**Listing 3-17** Referring to a Child Component

在此示例中，Blazor 运行时会将 `DismissibleAlert` 组件的引用放入 `alert` 字段。你可以使用 `@ref` 语法指示 Blazor 执行此操作。当计时器在 5 秒后调用其 `Tick` 参数时，我们利用此引用来调用 `DismissibleAlert` 的 `Dismiss` 方法。

## 使用级联参数通信

当上层组件想要传递数据给直接子组件时，事情很简单。只需使用数据绑定。但是，当上层组件需要与更深层嵌套的组件共享某些数据时，通过数据绑定传递数据要求每个中间组件通过参数暴露该数据并将其向下传递到下一级。这不仅在组件有多层时很不方便，而且谁能保证你能控制这些组件？Blazor 通过级联值和级联参数解决了这个问题。让我们看一个示例。

打开 `MyFirstBlazor` 并添加清单 3-18 中的 `CounterData` 类。

```csharp
using System;
namespace Components
{
    public class CounterData
    {
        private int count;
        public int Count
        {
            get => this.count;
            set
            {
                if (value != count)
                {
                    this.count = value;
                    CountChanged?.Invoke(this.count);
                }
            }
        }
        public Action<int>? CountChanged { get; set; }
    }
}
```
**Listing 3-18** The CounterData Class

### 使用 CascadingValue 组件

我们的顶级组件（称为 `GrandMother`）希望将此数据作为级联值传递给任何后代组件。你可以使用 Blazor 内置的 `CascadingValue` 组件来实现。请看清单 3-19 中 `CascadingValue` 组件的使用示例。这里，我们将 `GrandMother` 的 `data` 字段（类型为 `CounterData`）作为级联值传递。现在，属于 `ChildContent` 的任何组件都将能够从 `GrandMother` 访问 `CounterData` 实例。

```razor
<CascadingValue Value="data">
    <div>GrandMother: @data.Count</div>
    @ChildContent
</CascadingValue>

@code {
    public CounterData data = new CounterData { Count = 10 };
    protected override void OnInitialized()
    {
        this.data.CountChanged += (newCount) => 
            this.StateHasChanged();
    }
    [Parameter]
    public RenderFragment ChildContent { get; set; } = default!;
}
```
**Listing 3-19** Use the CascadingValue Component to Pass Data to Descendants

打开 `Index.razor`，并像清单 3-20 那样添加 `GrandMother` 组件。该组件有两个子组件：一个是直接的 `GrandChild` 组件（我们稍后会构建它），另一个是被包裹在 `DismissibleAlert` 组件中的 `GrandChild` 组件。这最后一个组件对 `CounterData` 或 `GrandMother` 一无所知。但是，`GrandMother` 组件仍然能够将其级联值传递给 `GrandChild` 组件。

```razor
@page "/"
<GrandMother>
    <GrandChild />
    <DismissibleAlert>
        <GrandChild />
    </DismissibleAlert>
</GrandMother>
```
**Listing 3-20** Using the GrandMother Component

`GrandChild` 组件见清单 3-21（请将其作为另一个组件添加到 Pages 文件夹中）。该组件有一个类型为 `CounterData` 的属性，并通过添加 `CascadingParameter` 特性从 `GrandMother` 接收它。现在 `GrandMother` 和 `GrandChild` 共享同一个 `CounterData` 实例。如果这看起来像魔法，那是因为 `CascadingParameter` 会搜索所有与 `CascadingParameter` 类型相匹配的级联属性。如果有多个级联属性，你可以添加一个名称来获得更具体的匹配，我们将在下一节讨论。

```razor
<button @onclick="Increment">Inc</button>
@code {
    [CascadingParameter()]
    public CounterData gmData { get; set; } = default!;
    private void Increment()
    {
        gmData.Count += 1;
    }
}
```
**Listing 3-21** Receiving the Cascading Value

当你点击 `GrandChild` 的 `Inc` 按钮时，`CounterData` 的 `Count` 属性会增加。`GrandMother` 组件希望在每次增加时显示该值，因此 `CounterData` 会通知 `GrandMother` 变更。`GrandMother` 组件订阅这些变更并调用 `StateHasChanged` 来更新自身。共享对象如何处理此通知由你决定；例如，`CounterData` 使用委托。你也可以使用 `INotifyPropertyChanged`。如果你不熟悉此接口，它在许多 .NET 应用程序中用于通知相关方某个属性已更改。例如，Windows Presentation Foundation (WPF) 严重依赖此接口。如果你想了解更多，任何关于 WPF 的好书都会解释这一点，或者你可以在 [`docs.microsoft.com/dotnet/api/system.componentmodel.inotifypropertychanged`](https://docs.microsoft.com/dotnet/api/system.componentmodel.inotifypropertychanged) 找到更多信息。

#### 消除歧义

如果有多个组件暴露相同类型的级联值该怎么办？在这种情况下，你可以为级联值命名。例如，你可以像清单 3-22 那样命名 `GrandMother` 的级联值。

```
<CascadingValue Name="gm" Value="data">
    @ChildContent
</CascadingValue>
Listing 3-22
Use a Named Cascading Value in GrandMother
```

然后，`GrandChild` 组件应该像清单 3-23 那样接收级联值。

```
[CascadingParameter(Name = "gm")]
public CounterData gmData { get; set; } = default!;
Listing 3-23
Receive the Named Cascading Value
```

## 组件生命周期钩子

Blazor 组件与任何其他 .NET 对象一样具有生命周期。一个组件诞生、经历若干次变更，然后消亡。Blazor 组件提供了一些你可以重写的方法来捕获组件的生命周期。在本节中，我们将研究这些生命周期钩子，因为深入理解它们非常重要。将代码放在错误的生命周期钩子中很可能会破坏你的组件。你还应该记住，每个生命周期方法在每个组件中至少被调用一次。即使是一个没有参数的组件，其 `SetParametersAsync` 和 `OnParametersSetAsync` 等方法也至少会被调用一次。

### 生命周期概述

让我们先从大局观开始。我根据清单 3-24 和 3-25 创建了一个 `LifeCycle` 组件进行试验，它会在浏览器的控制台中显示每个生命周期钩子。因此，除了两个生命周期方法的异步版本 `OnInitializedAsync` 和 `OnParametersSetAsync` 之外，其他所有生命周期方法都被列出。如果你想跟着操作，可以使用本书附带的示例代码。

```
@implements IDisposable
LifeCycle @Counter
清单 3-25
LifeCycle 组件的标记
```

```
using Microsoft.AspNetCore.Components;
using System;
using System.Threading.Tasks;
namespace Components.Pages
{
public partial class LifeCycle
{
public LifeCycle()
{
Console.WriteLine("内部构造函数");
}
private int counter;
[Parameter]
public int Counter
{
get => counter;
set
{
counter = value;
Console.WriteLine($"Counter 设置为 {counter}");
}
}
public override Task SetParametersAsync(ParameterView parameters)
{
Console.WriteLine("调用了 SetParametersAsync");
return base.SetParametersAsync(parameters);
}
protected override void OnParametersSet()
=> Console.WriteLine("调用了 OnParametersSet");
protected override void OnInitialized()
=> Console.WriteLine("调用了 OnInitialized");
protected override void OnAfterRender(bool firstRender)
=> Console.WriteLine($"调用了 OnAfterRender，firstRender = {firstRender}");
protected override bool ShouldRender()
{
Console.WriteLine("调用了 ShouldRender");
return true;
}
public void Dispose()
=> Console.WriteLine("已释放");
}
}
清单 3-24
LifeCycle 组件的代码
```

清单 3-25 还展示了如何使用 `@implements` 语法在组件中实现接口。我还把这个组件添加到了 `Index` 组件中，如清单 3-26 所示。让我们运行它并检查输出。

```
@page "/"
...

增加
@code {
private int counter = 1;
public void Increment()
{
counter += 1;
}
...
}
清单 3-26
使用 LifeCycle 组件
```

当 `Index` 组件被创建时，它会创建嵌套的 `LifeCycle` 组件，从而产生以下输出：

```
内部构造函数
调用了 SetParametersAsync
Counter 设置为 1
调用了 OnInitialized
调用了 OnParametersSet
调用了 OnAfterRender，firstRender = True
```

`LifeCycle` 组件被构造（调用构造函数），然后 Blazor 调用 `SetParametersAsync` 方法。该方法通常会导致参数设置器被调用，这就是我们看到 `Counter` 属性输出的原因。接着，Blazor 运行时调用 `OnInitialized` 方法（以及为简化而省略的异步方法 `OnInitializedAsync`）。之后，调用 `OnParametersSet` 方法（以及异步方法 `OnParametersSetAsync`）。此时组件已准备好进行渲染，Blazor 运行时将其渲染出来。最后，调用 `OnAfterRender` 方法，该方法接收一个布尔值参数，在首次渲染时为 true。

整个过程如图 3-7 所示。

![../images/469993_3_En_3_Chapter/469993_3_En_3_Fig7_HTML.png](img/469993_3_En_3_Fig7_HTML.png)

图 3-7 组件生命周期概览

我的 `Index` 组件有一个 `Increment` 按钮，当我点击这个按钮时，输出如下：

```
调用了 SetParametersAsync
Counter 设置为 2
调用了 OnParametersSet
调用了 ShouldRender
调用了 OnAfterRender，firstRender = False
```

因为点击了 `Index` 组件的 `Increment` 按钮，它会调用点击处理程序，然后重新渲染自身。但首先，它设置 `LifeCycle` 组件上的参数，这导致 `SetParametersAsync` 方法再次被调用（该方法会设置 `Counter` 参数）。之后，调用 `OnParametersSet` 方法以指示所有参数都已更新（以及异步方法 `OnParametersSetAsync`）。那么，Blazor 运行时是否应该渲染该组件？为此，它会调用 `ShouldRender` 方法，如果返回 `true`，则会渲染 `LifeCycle` 组件（然后调用 `OnAfterRender` 方法）。再次点击 `Increment` 按钮会重复这一序列。

现在切换到 `FetchData` 组件会导致 `LifeCycle` 组件被销毁，从而产生以下输出：

```
已释放
```

### SetParametersAsync

如果你需要在设置参数之前执行一些代码，可以重写 `SetParametersAsync` 方法。`SetParametersAsync` 方法的默认实现会设置 `ParameterView` 参数中具有值的每个 `[Parameter]` 和 `[CascadingParameter]`。其他（在 `ParameterView` 中没有值的）参数保持不变。你可以在 `ParameterView` 参数中找到这些参数，它的行为类似于字典。让我们看一个示例，如清单 3-27 所示。该示例使用 `SetParametersAsync` 方法来检查参数，寻找一个名为“Counter”的参数。如果该参数是偶数，我们就调用基类方法；否则不执行任何操作，从而得到一个偶数值的 `Counter`。有一个小问题：当你不调用基类方法时，UI 不会更新，因此如果希望组件更新，你应该调用 `StateHasChanged`。最初，我们的 `LifeCycle` 组件可能接收到一个奇数值，这就是我们第一次调用 `StateHasChanged` 的原因。

还有一点说明：如果 `LifeCycle` 组件还有其他参数，由于我们并非在所有情况下都调用基类的 `SetParametersAsync` 方法，你的实现仍然需要负责设置这些参数。

## 重写 `SetParametersAsync`

```csharp
private bool firstParametersSet = true;
public override Task SetParametersAsync(ParameterView parameters)
{
    Console.WriteLine("调用了 SetParametersAsync");
    if (parameters.TryGetValue(nameof(Counter), out int counter))
    {
        // 忽略奇数值
        if (counter % 2 == 0)
        {
            return base.SetParametersAsync(parameters);
        }
        if(firstParametersSet)
        {
            firstParametersSet = false;
            StateHasChanged(); // 强制渲染
        }
    }
    return Task.CompletedTask;
}
```
清单 3-27 重写 `SetParametersAsync`

### `OnInitialized` 和 `OnInitializedAsync`

当你的组件被创建并且参数设置完成后，会调用 `OnInitialized` 和 `OnInitializedAsync` 方法。如果你希望在组件创建后执行一些一次性的额外初始化操作（例如，像项目中的 `FetchData` 组件那样从服务器获取一些数据），可以实现其中一个方法。`OnInitialized` 方法**仅在组件创建后被调用一次**。

使用 `OnInitialized` 处理**同步**代码，如清单 3-28 所示。这里我们执行同步代码，比如获取当前的 `DateTime`。

```csharp
DateTime created;
protected override void OnInitialized()
{
    created = DateTime.Now;
}
```
清单 3-28 `OnInitialized` 生命周期钩子

使用 `OnInitializedAsync`（清单 3-29）来调用**异步**方法，例如进行异步 REST 调用（我们将在后续章节中介绍进行 REST 调用）。

```csharp
protected override async Task OnInitializedAsync()
{
    forecasts = await Http.GetFromJsonAsync
    ("sample-data/weather.json");
}
```
清单 3-29 `OnInitializedAsync` 生命周期钩子

### `OnParametersSet` 和 `OnParametersSetAsync`

当你在参数发生变化后需要借助一个或多个参数来查询数据时，应使用 `OnParametersSet` 或 `OnParametersSetAsync` 方法，而不是 `OnInitialized`/`OnInitializedAsync` 方法。每当数据绑定更新你的一个或多个参数时，这些方法会被再次调用，因此它们非常适合用于计算属性、筛选等场景。例如，你可以有一个 `DepartmentSelector` 组件，让用户从公司中选择一个部门；另一个 `EmployeeList` 组件则接收所选部门作为参数。这样，`EmployeeList` 组件就可以在其 `OnParametersSetAsync` 方法中获取该部门的员工列表。

如果你只调用同步方法，请使用 `OnParametersSet`（清单 3-30）。

```csharp
DateTime lastUpdate;
protected override void OnParametersSet()
{
    lastUpdate = DateTime.Now;
    Console.WriteLine("OnParametersSet called");
}
```
清单 3-30 `OnParametersSet` 方法

如果你需要调用异步方法，请使用 `OnParametersSetAsync`（清单 3-31）。例如，从数据库中检索依赖于参数值的操作应该以异步方式进行。通常，任何耗时超过 60 毫秒的方法调用都应采用异步方式。

```csharp
[Parameter]
public DateTime Date { get; set; }
protected override async Task OnParametersSetAsync()
{
    forecasts = await weatherService.GetForcasts(Date);
}
```
清单 3-31 `OnParametersSetAsync` 方法

### `ShouldRender`

`ShouldRender` 方法返回一个布尔值，指示组件是否应重新渲染。请注意，首次渲染会忽略 `ShouldRender` 方法，因此组件至少会渲染一次。默认实现始终返回 `true`。你可以重写此方法以阻止组件重新渲染。

让我们对 `LifeCycle` 组件进行修改，如清单 3-32 所示。我们只想让它显示奇数值。所以当 `counter` 为偶数时，我们告诉 Blazor 引擎不要渲染该组件。

```csharp
public override Task SetParametersAsync(ParameterView parameters)
{
    shouldRender = true;
    if (parameters.TryGetValue(nameof(Counter), out int counter))
    {
        // 忽略偶数值
        if (counter % 2 == 0)
        {
            shouldRender = false;
        }
    }
    return base.SetParametersAsync(parameters);
}
private bool shouldRender;
protected override bool ShouldRender()
{
    return shouldRender;
}
```
清单 3-32 实现 `ShouldRender` 方法

### `OnAfterRender` 和 `OnAfterRenderAsync`

`OnAfterRender` 和 `OnAfterRenderAsync` 方法会在 Blazor 完全渲染组件之后被调用。这意味着浏览器 DOM 已经应用了对 Blazor 组件所做的更改。使用这些方法来调用需要访问 DOM 元素的 JavaScript 代码（我们将在第 [10] 章 JavaScript 中介绍）。该方法接收一个布尔参数 `firstRender`，允许你只附加一次 JavaScript 事件处理程序。

> **注意：** 避免在此方法中调用 `StateHasChanged`，否则可能导致无限循环。

使用清单 3-33 所示的 `OnAfterRender` 来调用同步方法，例如 JavaScript 中的方法。

```csharp
protected override void OnAfterRender(bool firstRender)
{
}
```
清单 3-33 `OnAfterRender` 生命周期钩子

使用清单 3-34 所示的 `OnAfterRenderAsync` 来调用异步方法，例如返回 promise 或 observable 的 JavaScript 方法。

```csharp
protected override Task OnAfterRenderAsync(bool firstRender)
{
}
```
清单 3-34 `OnAfterRenderAsync` 生命周期钩子

### `IDisposable`

如果你需要在组件从 UI 中移除时运行一些清理代码，请实现 `IDisposable` 接口。你可以在 razor 文件中使用 `@implements` 语法来实现该接口，例如清单 3-25 所示。通常，你会将 `@implements` 放在 `.razor` 文件的顶部；但如果使用代码分离，也可以在分部类上声明它。大多数情况下，依赖注入会负责调用 `Dispose`，因此如果只需要释放依赖项，通常不需要自己实现 `IDisposable`。

`IDisposable` 接口要求你实现一个 `Dispose` 方法，如清单 3-35 所示。

```csharp
public void Dispose()
{
    // 在此处编写清理代码
}
```
清单 3-35 实现 `Dispose` 方法

### 关于异步方法的说明

当 Blazor 运行时调用 `OnInitializedAsync` 和 `OnParametersSetAsync` 等异步方法时，它会 `await` 该方法，并且也会渲染组件。唯一的例外是 `OnAfterRenderAsync` 方法，它不会触发渲染（否则会导致无限渲染循环）。

这就是为什么你应当始终检查在异步方法中初始化的变量是否为 `null`。一个很好的例子是清单 3-36 中的 `FetchData` 组件。`forecasts` 字段在 `OnInitializedAsync` 方法中初始化，因此在完成该方法之前，`forecast` 字段是 `null`。这意味着我们应该像清单 3-37 那样检查该字段是否为 `null`。

```
@if (forecasts == null)
{
    <p>加载中...</p>
}
```

清单 3-37

检查 forecasts 是否为 null

```
private WeatherForecast[]? forecasts;
protected override async Task OnInitializedAsync()
{
    forecasts = await Http.GetFromJsonAsync<WeatherForecast[]>("sample-data/weather.json");
}
```

清单 3-36

初始化 forecasts

## 将 PizzaPlace 重构为多个组件

在上一章关于数据绑定的内容中，我们构建了一个用于订购披萨的网站。当时只使用了一个包含三个不同部分的组件。现在让我们将该组件拆分为更小、更易理解的组件，并尽量最大化复用。

### 创建一个用于显示披萨列表的组件

打开上一章中的 `PizzaPlace` Blazor 项目。你也可以使用本书附带的代码示例开始；请查找包含完整版本的第 [2] 章。首先查看 `Index.razor`。这是我们的主组件，可以说它包含三个主要部分：菜单、购物篮和顾客信息。菜单遍历披萨列表，并为每个披萨显示一个订购按钮。购物篮也显示一个披萨列表（但这次来自购物篮），并带有一个从订单中移除的按钮。看起来两者有共同之处：它们都需要显示披萨，并通过点击按钮来执行你选择的动作。因此，让我们创建一个用于显示披萨列表的组件，并使用一个嵌套组件来显示单个披萨的详细信息。我们还了解到，可以将组件拆分为一个包含标记的 razor 文件和一个包含代码的 C# 文件。我们现在就这么做！

在 `Pages` 文件夹中添加一个名为 `PizzaItem.razor` 的新组件。同时创建一个名为 `PizzaItem.razor.cs` 的新类。用清单 3-38 中的代码替换该类。你应该能够从 `Index` 中复制大部分代码。

```
using Microsoft.AspNetCore.Components;
using PizzaPlace.Shared;

namespace PizzaPlace.Client.Pages
{
    public partial class PizzaItem
    {
        [Parameter]
        public Pizza Pizza { get; set; } = default!;
        [Parameter]
        public string ButtonTitle { get; set; } = default!;
        [Parameter]
        public string ButtonClass { get; set; } = default!;
        [Parameter]
        public EventCallback<MouseEventArgs> Selected { get; set; }

        private string SpicinessImage(Spiciness spiciness)
            => $"images/{spiciness.ToString().ToLower()}.png";
    }
}
```

清单 3-38

PizzaItem 组件的代码

现在，用清单 3-39 中的内容替换 razor 文件。你可以从 `Index` 组件（第一个 `@foreach` 内部的部分）复制大部分标记，并稍作修改。

```
@Pizza.Name

@($"{Pizza.Price:0.00}")

Selected.InvokeAsync(Pizza))">
Add
```

清单 3-39

PizzaItem 组件

`PizzaItem` 组件会展示一个披萨，因此它有一个 `Pizza` 参数并不奇怪。该组件还显示一个按钮，但按钮的外观和行为会因使用位置的不同而有所差异。这就是为什么它拥有 `ButtonTitle` 和 `ButtonClass` 参数来改变按钮的外观，同时还有一个 `Selected` 事件回调，类型为 `EventCallback<Pizza>`，点击按钮时会触发该回调。你还记得我们为什么使用 `EventCallback<T>` 而不是 `Action<T>` 吗？请注意，这个组件只把一件事做得很好，而且仅此一件：展示披萨，并允许通过点击按钮对披萨执行一个操作。

现在我们可以使用这个组件来展示菜单（披萨列表）。在 `Pages` 文件夹中添加一个新组件，命名为 `PizzaList.razor`（以及 `PizzaList.razor.cs`），如清单 3-40 和 3-41 所示。

```
@if (Items is null || !Items.Any())
{
    Loading...
}
else
{
    @Title
    @foreach (var pizza in Items)
    {
        <PizzaItem Pizza="pizza"
                   ButtonClass="@ButtonClass"
                   ButtonTitle="@ButtonTitle"
                   Selected="@Selected" />
    }
}
```

清单 3-41

PizzaList 组件的标记

```
using Microsoft.AspNetCore.Components;
using PizzaPlace.Shared;
using System.Collections.Generic;
namespace PizzaPlace.Client.Pages
{
    public partial class PizzaList
    {
        [Parameter]
        public string Title { get; set; } = default!;
        [Parameter]
        public IEnumerable<Pizza> Items { get; set; } = default!;
        [Parameter]
        public string ButtonClass { get; set; } = default!;
        [Parameter]
        public string ButtonTitle { get; set; } = default!;
        [Parameter]
        public EventCallback<Pizza> Selected { get; set; }
    }
}
```

清单 3-40

PizzaList 组件的代码

首先注意 `@if` 的使用。这里我们需要决定当 `Items` 属性（类型为 `IEnumerable<Pizza>`）为 `null` 或空时应该做什么。在这种情况下，我们会显示一个加载中的 UI，假设稍后会填充 `Items` 集合。否则，`PizzaList` 组件会显示一个 `Title` 以及 `Items` 集合中的所有披萨，因此它将这些作为参数。它还接收一个 `Selected` 事件回调，你可以通过点击披萨旁边的按钮来调用它。注意，`PizzaList` 组件复用了 `PizzaItem` 组件来展示每个披萨，并且 `PizzaList` 的 `Selected` 事件回调被直接传递给了 `PizzaItem` 的 `Selected` 事件回调。按钮参数也是如此。`Index` 组件会设置这个回调，并由 `PizzaItem` 组件执行。

准备好 `PizzaItem` 和 `PizzaList` 组件后，我们可以在 `Index` 中使用它们，如清单 3-42 所示。

```
清单 3-42
在 Index.razor 中使用 PizzaList 组件
```

运行应用程序并尝试订购一个披萨。你选择的披萨应该被添加到购物篮中。得益于 `EventCallback<T>` 类型，无需调用 `StateHasChanged`。如果我们使用了 `Action<T>` 或 `Func<T>`，UI 将不会更新，并且每当从子组件接收到事件时，你都需要调用 `StateHasChanged`！

显示 ShoppingBasket 组件

在 `Pages` 文件夹中添加一个名为 `ShoppingBasket.razor`（以及代码隐藏文件）的新 razor 组件，并将其内容更改为清单 3-43 和 3-44 所示。

```
@if (Orders is not null && Orders.Any())
{
    <h3>Your current order</h3>
    @foreach (var (pizza, pos) in Pizzas)
    {
        <div>
            <span>@pizza.Name</span>
            <span>@($"{pizza.Price:0.00}")</span>
            <button class="btn btn-danger"
                    @onclick="@(() => Selected.InvokeAsync(pos))">
                Remove
            </button>
        </div>
    }
    <div>
        <strong>Total:</strong>
        <span>@($"{TotalPrice:0.00}")</span>
    </div>
}
清单 3-44
ShoppingBasket 组件的标记
```

```
using Microsoft.AspNetCore.Components;
using PizzaPlace.Shared;
using System;
using System.Collections.Generic;
using System.Linq;
namespace PizzaPlace.Client.Pages
{
    public partial class ShoppingBasket
    {
        [Parameter]
        public IEnumerable<int> Orders { get; set; } = default!;
        [Parameter]
        public EventCallback<int> Selected { get; set; } = default!;
        [Parameter]
        public Func<int, Pizza> GetPizzaFromId { get; set; }
            = default!;
        private IEnumerable<(Pizza pizza, int pos)> Pizzas
        { get; set; } = default!;
        private decimal TotalPrice { get; set; } = default!;
        protected override void OnParametersSet()
        {
            Pizzas = Orders.Select((id, pos)
                => (pizza: GetPizzaFromId(id), pos: pos));
            TotalPrice = Pizzas.Select(tuple
                => tuple.pizza.Price).Sum();
        }
    }
}
清单 3-43
ShoppingBasket 组件的代码
```

`ShoppingBasket` 组件与 `PizzaList` 组件类似，但有一些很大的不同（这就是为什么我们没有复用 `PizzaList` 组件。我们将在下一章中这样做）。`ShoppingBasket` 类（来自共享项目）仅使用披萨的 ID 来跟踪订单，因此我们需要某种方式获取披萨对象。这是通过 `GetPizzaFromId` 委托实现的（同样，我们不希望这个组件了解太多其他类）。另一个变化是 `OnParametersSet` 方法。当组件的参数被设置时，会调用 `OnParametersSet` 方法。这里我们重写它来构建一个 `(pizza, position)` 元组列表，这些元组在数据绑定期间需要，并用于计算订单的总价。元组只是 C# 中的另一种类型。但在现代 C# 中，我们得到了这种非常方便的语法；例如，`IEnumerable<(Pizza pizza, int pos)>` 表示一个类型，它是披萨和位置对的列表。可以把元组看作是匿名类型的一个很好的替代品，它可以让你快速获得编译器生成的类型。

在 `Index` 中使用 `ShoppingBasket` 组件很容易，如清单 3-45 所示。

```
清单 3-45
使用 ShoppingBasket 组件
```

再次运行你的项目。一切应该仍然正常工作（并且看起来一样）。

## 添加 CustomerEntry 组件

在 `Pages` 文件夹中添加一个新的 `CustomerEntry` 组件，如清单 3-46 和 3-47 所示。

```
@Title
<EditForm Model="@Customer" OnValidSubmit="@ValidSubmit">
    <div>
        <label>Name:</label>
        <InputText @bind-Value="@Customer.Name" />
    </div>
    <div>
        <label>Street:</label>
        <InputText @bind-Value="@Customer.Street" />
    </div>
    <div>
        <label>City:</label>
        <InputText @bind-Value="@Customer.City" />
    </div>
    <button class="@ButtonClass" type="submit">@ButtonTitle</button>
</EditForm>
清单 3-47
CustomerEntry 组件的标记
```

```
using Microsoft.AspNetCore.Components;
using PizzaPlace.Shared;
namespace PizzaPlace.Client.Pages
{
    public partial class CustomerEntry
    {
        [Parameter]
        public string Title { get; set; } = default!;
        [Parameter]
        public string ButtonTitle { get; set; } = default!;
        [Parameter]
        public string ButtonClass { get; set; } = default!;
        [Parameter]
        public Customer Customer { get; set; } = default!;
        [Parameter]
        public EventCallback ValidSubmit { get; set; } = default!;
    }
}
清单 3-46
CustomerEntry 组件的代码
```

`CustomerEntry` 组件为每个客户属性使用了一个 `<label>`、`InputText` 和 `ValidationMessage`。

现在我们已经准备好完成 `Index` 组件。清单 3-48 展示了完整的 `Index.razor` 文件。

# 清单 3-48 Index 组件

```
@page "/"
<PageTitle>Index</PageTitle>
<h1>Pizza Place</h1>
<PizzaList Title="Menu"
           Items="@State.Menu"
           ButtonClass="btn btn-primary"
           ButtonTitle="Select"
           Selected="@AddToBasket" />
<ShoppingBasket Orders="@State.Basket"
                Selected="@RemoveFromBasket"
                GetPizzaFromId="@GetPizza"
                ButtonClass="btn btn-danger"
                ButtonTitle="Remove" />
<CustomerEntry Title="Order Details"
               ButtonTitle="Place Order"
               ButtonClass="btn btn-success"
               Customer="@State.Customer"
               ValidSubmit="@PlaceOrder" />
@State.ToJson()
@code {
    private `State` `State` { get; } = new `State`();
    protected override void `OnInitialized`()
    {
        `State`.Menu.Add(
            new `Pizza`(1, "Pepperoni", 8.99M, `Spiciness`.Spicy));
        `State`.Menu.Add(
            new `Pizza`(2, "Margarita", 7.99M, `Spiciness`.None));
        `State`.Menu.Add(
            new `Pizza`(3, "Diabolo", 9.99M, `Spiciness`.Hot));
    }
    private void `AddToBasket`(`Pizza` pizza)
        => `State`.Basket.Add(pizza.Id);
    private void `RemoveFromBasket`(int pos)
        => `State`.Basket.RemoveAt(pos);
    private `Pizza` `GetPizza`(int id) => `State`.Menu.Single(p => p.Id == id);
    private void `PlaceOrder`()
    {
        Console.WriteLine("Placing order");
    }
}
```