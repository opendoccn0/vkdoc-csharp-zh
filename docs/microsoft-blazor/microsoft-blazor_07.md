# 3. Blazor 应用程序的组件与结构
```


## 在前一章关于数据绑定的内容中，你使用 Blazor 构建了一个名为 PizzaPlace 的单一单体应用程序。过不了多久，因为一切都堆在一个地方，导致只有一个巨大的 razor 文件，维护起来会越来越困难。

在现代 Web 开发中，我们通过组件来构建应用程序，而这些组件通常又由更小的组件构建而成。Blazor 组件是一个独立自洽的用户界面块。Blazor 组件是基于 razor 和 C# 构建的类，具有单一特定职责（也称为*单一职责原则*），因此更容易理解、调试和维护。当然，你可以在不同页面中复用同一个组件，这将是一个巨大的优势。

在本章中，我们将探讨如何构建 Blazor 组件。

## 什么是 Blazor 组件？

简单来说，Blazor 中的每个 razor 文件就是一个组件。就这么简单！Blazor 中的 razor 文件包含标记，并在 `@code` 节中包含代码。我们在 MyFirstBlazor 项目中一直使用的每个页面都是一个组件！组件可以通过添加其他组件作为子组件来构建。

任何派生自 `ComponentBase` 类的类都会成为 Blazor 组件；稍后我们将构建一个这样的示例。当你使用 razor 文件时，生成的类也会派生自 `ComponentBase`。

还记得前一章中的 MyFirstBlazor 项目吗？在 Visual Studio（或 Code）中像之前一样新建一个，然后我们来看看其中的一些组件。

打开 `Index.razor`，如代码清单 3-1 所示。看到 `SurveyPrompt` 了吗？它是 Blazor 模板自带的组件之一。它接受一个参数 `Title`，我们可以在想要使用该组件的地方设置这个参数。让我们仔细看看 `SurveyPrompt` 组件。

```
@page "/"
Hello, world!
Welcome to your new app.

代码清单 3-1
Index 页面
```

## 检查 SurveyPrompt 组件

打开 `SurveyPrompt.razor`，如代码清单 3-2 所示，它位于客户端项目的 Shared 文件夹中。该组件名为 SurveyPrompt，因为组件的名称与其所在的 razor 文件相同。

```
@Title

请参加我们的

简短调查

并告诉我们您的想法。

@code {
    // 演示父组件如何提供参数
    [Parameter]
    public string Title { get; set; }
}
代码清单 3-2
SurveyPrompt 组件
```

看看 Razor 标记。这是一个简单的 Blazor 组件，它在 `Title` 前显示一个图标（如图 3-1 所示），然后显示一个指向调查的链接（这是一个真实的调查，你应该参加一下 ![../images/469993_3_En_3_Chapter/469993_3_En_3_Figa_HTML.gif](img/469993_3_En_3_Figa_HTML.gif) – 这会向微软表明你对 Blazor 感兴趣）。

![../images/469993_3_En_3_Chapter/469993_3_En_3_Fig1_HTML.jpg](img/469993_3_En_3_Fig1_HTML.jpg)

**图 3-1**  
SurveyPrompt 组件

`@code` 节仅包含一个属性 `Title`，它使用单向数据绑定在组件中进行渲染。请注意 `Title` 属性上的 `[Parameter]` 特性。对于希望向父组件公开其*公共*属性的组件来说，这是必需的。这样我们就可以将数据传递给嵌套组件，例如 `Index` 组件如何将 `Title` 传递给 `SurveyPrompt` 组件。

## 使用 Razor 构建一个简单的 Alert 组件

我们来构建一个自己的 Blazor 组件，它将显示一个简单的提示框。提示框用于吸引用户注意某些消息，例如警告。

### 使用 Visual Studio 创建新组件

打开 MyFirstBlazor 解决方案。右键单击 Pages 文件夹，选择“添加”➤“新建项…”。此时应打开“添加新项”窗口，如图 3-2 所示。

![../images/469993_3_En_3_Chapter/469993_3_En_3_Fig2_HTML.jpg](img/469993_3_En_3_Fig2_HTML.jpg)

**图 3-2**  
“添加新项”窗口

选择“Razor 组件”，将其命名为 `Alert.razor`。单击“添加”。

### 使用代码创建新组件

右键单击客户端项目的 Pages 文件夹，选择“新建文件”。将其命名为 `Alert.razor`。与 Visual Studio 不同的是，这不会在文件中生成任何代码。有一些可用于创建 Blazor 组件的扩展。我会让你探索最喜欢哪一种（例如，[`https://visualstudiomagazine.com/articles/2020/04/08/vs-code-blazor.aspx`](https://visualstudiomagazine.com/articles/2020/04/08/vs-code-blazor.aspx)）。

### 实现 Alert 组件

删除 `Alert.razor` 中的所有现有内容，并将其替换为代码清单 3-3 中的代码。让我们来看看这个组件。

`Alert` 组件中的第一行使用了一个 `@if` 来控制是否显示其内部内容。这是一种常用的条件显示内容的技术。因此，如果 `Show` 公共属性（实际上是参数）为 `false`，则整个组件都不会显示。这使我们能够“隐藏”组件，直到需要它为止。

我们的 `Alert` 组件将在 `<div>` 元素中显示一些内容作为提示框（使用 bootstrap 样式），那么如何将这些内容传递给 `Alert` 组件呢？在 `@if` 内部，有一个 `<div>` 元素，其子元素是 `@ChildContent`。如果你想访问 `Alert` 组件中的嵌套元素，可以使用 `@ChildContent`，就像我们在代码清单 3-4 中使用 `Alert` 组件时会看到的那样。

Blazor 规定这个属性/参数应该命名为 `ChildContent`，并且其类型必须是 `RenderFragment`，因为这是 Blazor 引擎传递它的方式（我们将在本章后面讲到）。

```
@if (Show)
{
    <div class="alert alert-primary alert-dismissible fade show m-2" role="alert">
        @ChildContent
        <button type="button" class="close" data-dismiss="alert" aria-label="Close">
            <span aria-hidden="true">&times;</span>
        </button>
    </div>
}
@code {
    [Parameter]
    public bool Show { get; set; }
    [Parameter]
    public RenderFragment ChildContent { get; set; } = default!;
}
代码清单 3-3
Alert 组件
```

**注意**  
默认的 Blazor 模板使用 Bootstrap 4 进行样式设计。Bootstrap（[`http://getbootstrap.com`](http://getbootstrap.com)）是一个非常流行的 CSS 框架，最初是为 Twitter 构建的，可以为网页提供简单的布局。但是，Blazor 并不要求你必须使用 bootstrap，因此你可以使用任何你喜欢的样式。在这种情况下，你需要像常规 Web 开发一样，更新解决方案中所有使用其他样式的 razor 文件。在本书中，我们将使用 bootstrap，纯粹是因为它就在那里。

回到 `Index.razor` 来添加该元素。

当你开始键入时，Visual Studio 和 Code 足够智能，会为 `Alert` 组件及其参数提供 IntelliSense，如图 3-3 所示！

![../images/469993_3_En_3_Chapter/469993_3_En_3_Fig3_HTML.jpg](img/469993_3_En_3_Fig3_HTML.jpg)

**图 3-3**  
Visual Studio 对自定义 Blazor 组件的 IntelliSense 支持

按代码清单 3-4 完成 `Alert` 并添加一个按钮。

```
@page "/"
Hello, world!

<Alert Show="@ShowAlert">
    <span class="oi oi-check" aria-hidden="true"></span>
    Blazor 太酷了！
</Alert>
<button @onclick="ToggleAlert" class="btn btn-primary">切换</button>
@code {
    public bool ShowAlert { get; set; } = true;
    public void ToggleAlert() => ShowAlert = !ShowAlert;
}
代码清单 3-4
在 Index.razor 中使用我们的 Alert 组件
```

在 `<Alert>` 标签内部，有一个 `<span>` 使用 open-iconic 字体显示一个对勾图标，以及一个 `<strong>` 元素显示一条简单的消息。这些将被设置为 `Alert` 组件的 `ChildContent` 属性。

构建并运行你的项目。当你点击 `<button>` 时，它会调用 `ToggleAlert` 方法，该方法会隐藏和显示 `Alert`，如图 3-4 所示。

![../images/469993_3_En_3_Chapter/469993_3_En_3_Fig4_HTML.jpg](img/469993_3_En_3_Fig4_HTML.jpg)

**图 3-4**  
点击切换按钮之前我们简单的 Alert 组件

## 分离视图与视图模型

你可能不喜欢这种将标记（`view`）与代码（`view model`）混杂在一起的方式。如果愿意，你可以使用两个单独的文件：一个用 Razor 编写视图，另一个用 C# 编写视图模型。视图负责显示来自视图模型的数据，视图中的事件处理程序会调用视图模型中的方法。有些人偏好这种工作方式，因为它更接近 `MVVM` 模式。每个 Blazor Razor 文件都会生成一个 C# 分部类。若想将代码从 razor 文件中分离出来，只需将代码放入一个与组件同名的分部类中。C# 编译器会将两个文件中的代码合并成一个类。我们来试试吧！

## 创建一个可关闭提示框组件

如果还没打开 MyFirstBlazor 解决方案，请先打开它。在 Visual Studio 中，右键单击 Pages 文件夹，选择“添加” ➤ “新建项…”。此时应弹出如图 3-2 所示的“添加新项”对话框。这次选择“Razor 组件”，将其命名为 `DismissibleAlert.razor`。同时，再添加一个新的 C# 类，文件名为 `DismissibleAlert.razor.cs`。若使用 Visual Studio Code，请右键单击 Pages 文件夹，选择“新建文件”，命名为 `DismissibleAlert.razor`；重复此操作再新建一个文件，命名为 `Dismissible.razor.cs`。

`Dismissible` 是一个带小 x 按钮的提示框，用户点击该按钮即可关闭提示框。它和之前的 `Alert` 组件非常相似。将 razor 文件中的标记替换为代码清单 3-5 的内容。

```
@if (Show)
{

@ChildContent

& times;

}
Listing 3-5
The Markup for Dismissible.razor
```

这里没有 `@code` 代码段，因为这部分将写在 .cs 文件中。

将 `Dismissible.razor.cs` 中的 C# 代码替换为代码清单 3-6 的内容。

```
using Microsoft.AspNetCore.Components;
namespace Components.Pages
{
public partial class Dismissible
{
[Parameter]
public bool Show { get; set; }
[Parameter]
public RenderFragment ChildContent { get; set; } = default!;
public void Dismiss()
=> Show = false;
}
}
Listing 3-6
The Code for Dismissible.razor.cs
```

请注意，这是一个与 Blazor 组件同名的**分部**类！也就是说，你可以将代码放在分部类中，而不是 razor 文件的 `@code` 代码段里。哪种模式最好？我认为没有绝对的优劣之分，更多是个人喜好。选择你喜欢的即可。我本人（个人观点）稍微偏爱代码分离模式，因为我觉得 C# 编辑器在保持代码整洁易维护方面有更好的功能。

## 理解父组件与子组件之间的通信

父组件和子组件通常通过数据绑定进行通信。例如，在代码清单 3-7 中，我们使用了 `Dismissible` 组件，它通过父组件的 `ShowAlert` 属性与父组件通信。点击切换按钮会隐藏和显示提示框。你可以将 `Index.razor` 的内容（只需把 `Alert` 替换为 `Dismissible`）替换为代码清单 3-7 来尝试一下。

```
@page "/"
Hello, world!

Blazor is so cool!

Toggle
@code {
public bool ShowAlert { get; set; } = true;
public void ToggleAlert() => ShowAlert = !ShowAlert;
}
Listing 3-7
Using Dismissible
```

## 添加计时器组件

首先，在 Pages 文件夹中添加一个名为 `Timer` 的新类，如代码清单 3-8 所示。这个计时器没有任何可视化部分，因此我们甚至不需要 `.razor` 文件来构建视图。Blazor 组件是一个继承自 `ComponentBase` 类的类。由于我们希望将 `Timer` 类用作 Blazor 组件，所以需要让它继承 `ComponentBase`。

这个 `Timer` 类会在指定的秒数（`TimeInSeconds`）过去后调用一个委托（`Tick`）。`Tick` 参数的类型是 `Action`，这是 .NET 内置的委托类型之一。`Action` 就是一个无参数且返回 `void` 的方法。还有其他泛型 `Action` 类型，例如 `Action<T>`，它表示一个带有一个 `T` 类型参数且返回 `void` 的方法。这样一来，父组件就可以设置这个 `Action`，子组件便会执行该 `Action`（在此示例中，是在 `TimeInSeconds` 指定的时间过去后执行）。

```
using Microsoft.AspNetCore.Components;
using System;
using System.Threading;
namespace Components.Pages
{
public class Timer : ComponentBase
{
[Parameter]
public double TimeInSeconds { get; set; }
[Parameter]
public Action Tick { get; set; } = default!;
protected override void OnInitialized()
{
var timer = new System.Threading.Timer(
callback: (_) => InvokeAsync(() => Tick?.Invoke()),
state: null,
dueTime: TimeSpan.FromSeconds(TimeInSeconds),
period: Timeout.InfiniteTimeSpan);
}
}
}
Listing 3-8
The Timer Class
```

现在将 `Timer` 组件添加到 Index 页面，如代码清单 3-9 所示。经过这样的修改，`Timer` 组件将在 5 秒后调用 `ToggleAlert` 方法。

```
@page "/"
Hello, world!

Blazor is so cool!

Toggle

@code {
public bool ShowAlert { get; set; } = true;
public void ToggleAlert()
{
Console.WriteLine("*** Toggle ***");
ShowAlert = !ShowAlert;
}
}
Listing 3-9
Adding the Timer Component to Dismiss the Alert
```

运行应用程序，等待至少 5 秒。提示框并没有隐藏！为什么？看看代码清单 3-9 中 `Dismissible` 的标记。它根据 `Show` 参数显示组件，而这个参数是通过数据绑定设置的。`ToggleAlert` 方法是否被调用了？再次运行 Blazor 网站，然后立即打开浏览器的调试器并切换到控制台选项卡。稍过一会儿，你应该会看到 `Console.WriteLine` 的输出。所以 `ToggleAlert` 方法确实被调用了。想一想这个问题。我们使用 `Timer` 以异步方式调用了一个方法。当计时器触发时，我们将 Index 组件的 `ShowAlert` 属性设置为 `false`。但是，我们还需要更新用户界面。你可以通过调用 `StateHasChanged` 方法来手动触发 UI 更新。这一点非常重要！Blazor 运行时会在事件触发时（例如按钮点击）自动更新 UI。Blazor 运行时也会为其自身的异步方法更新 UI，但不会为其他异步方法（如 `Timer`）更新 UI。

现在来修复我们的应用程序。在 `ToggleAlert` 方法中添加对 `StateHasChanged` 的调用，如代码清单 3-10 所示。

```
public void ToggleAlert()
{
ShowAlert = !ShowAlert;
StateHasChanged();
}
Listing 3-10
Adding StateHasChanged
```

再次运行并等待，5 秒后提示框消失了！老实说，我并不喜欢上面那个解决方案。因为子组件调用了 `ToggleAlert` 方法，我们就需要手动调用 `StateHasChanged`。难道没有更好的办法吗？而且我们甚至还没有解决另一个问题：当用户在计时器触发 `Tick` 方法之前就已经手动关闭了提示框，那么 5 秒后提示框又应该重新出现，因为它会将 `ShowAlert` 重新设为 `true`！这两个问题我们都会解决，但首先需要理解组件之间的双向数据绑定。


```markdown
在组件之间使用双向数据绑定

当用户点击 `Dismissible` 组件的关闭按钮时，它会按预期将自己的 `Show` 属性设置为 false。问题在于父组件 `Index` 的 `ShowAlert` 仍然为 true。更改 `Dismissible` 本地 `Show` 属性的值不会更新 `Index` 组件的 `ShowAlert` 属性。我们需要的是组件之间的双向数据绑定，而 Blazor 提供了这一功能。通过双向数据绑定，更改 `Show` 参数的值会同时更新父组件的 `ShowAlert` 属性，反之亦然。

你可以使用 `@bind-<<属性名>>` 语法（上一章中我们在 `InputTitle` 组件中已经使用过）来对子组件的任意属性进行数据绑定。这将实现双向数据绑定。因此，请更新 `Index` 页面以使用双向数据绑定，如清单 3-11 所示。

```
Blazor is so cool!

Listing 3-11
Using Two-Way Data Binding
```

运行网站。但你不会看到任何有效页面。Blazor 运行时遇到了问题。你可以通过打开浏览器的调试器来发现问题。查看控制台，你会看到一堆红色消息，其中一条显示：

```
Object of type 'Components.Pages.Dismissible' does not have a property matching the name 'ShowChanged'.
```

支持双向数据绑定的属性需要一种方式通知父组件该属性已更改。子组件为此使用一个委托，这样父组件通过 Blazor 运行时可以在属性更改时安装自己的更改处理程序（就像事件一样）。此更改处理程序随后会更新父组件的数据绑定属性。子组件负责在属性更改时调用 `Changed` 委托。

打开 `Dismissible` 类及其实现，使其与清单 3-12 匹配。这里有两处更改。首先，`Show` 属性现在使用了属性的“完整”实现，因为我们需要实现其 setter，以便在值更改时调用 `ShowChanged` 委托。

其次，我们添加一个额外参数，该参数应命名为 `<<你的属性>>Changed`，类型为 `Action<<你的属性的类型>>`。例如，属性名为 `Show`，类型为 `bool`，因此我们添加 `ShowChanged`，类型为 `Action<bool>`。

```
using Microsoft.AspNetCore.Components;
using System;
namespace Components.Pages
{
public partial class Dismissible
{
private bool show;
[Parameter]
public bool Show
{
get => show;
set
{
if (value != show)
{
show = value;
ShowChanged?.Invoke(show);
}
}
}
[Parameter]
public Action<bool>? ShowChanged { get; set; }
[Parameter]
public RenderFragment ChildContent { get; set; } = default!;
public void Dismiss()
=> Show = false;
}
}
清单 3-12
支持双向绑定的 Dismissible 类
```

每当有人或某物更改 `Show` 属性的值时，属性的 setter 会触发 `ShowChanged` 委托。这意味着父组件可以将一些代码（当你使用双向数据绑定时，它会自动为你注入）注入到 `ShowChanged` 委托属性中，该代码将在属性更改时（无论是内部还是外部触发）被调用。

> **注意**  
> 属性 setter 会检查值是否已更改。仅在发生实际更改时才触发 `Changed` 委托。这样可以避免可能的 `Changed` 处理无限循环。

现在，当 `Dismissible` 的 `Show` 属性更改时，由于我们使用了双向数据绑定，Blazor 将更新父组件的 `ShowAlert` 属性。我们仍需修复 `Timer` 触发时的问题。

清单 3-13 展示了一种方法（但还有更好的方法）。在此，每当 `ShowAlert` 属性获得新值时，我们调用 `StateHasChanged`。这样做更好，因为只要我们在任何地方更新 `ShowAlert` 属性，UI 就会更新。

```
@page "/"
Hello, world!

Blazor is so cool!

Toggle

@code {
private bool showAlert = true;
public bool ShowAlert
{
get => showAlert; set
{
if (value != showAlert)
{
showAlert = value;
StateHasChanged();
}
}
}
public void ToggleAlert()
{
ShowAlert = !ShowAlert;
}
}
清单 3-13
当 ShowAlert 更改值时更新 UI
```

运行。等待 5 秒。

提示框应自动隐藏，如图 3-5 和 3-6 所示。

![../images/469993_3_En_3_Chapter/469993_3_En_3_Fig6_HTML.jpg](img/469993_3_En_3_Fig6_HTML.jpg)

**图 3-6**  
5 秒后提示框自动隐藏

![../images/469993_3_En_3_Chapter/469993_3_En_3_Fig5_HTML.jpg](img/469993_3_En_3_Fig5_HTML.jpg)

**图 3-5**  
提示框正在显示

如果你的项目仍未更新，可以通过添加断点或一些 `Console.WriteLine` 语句来调试客户端 Blazor 项目。这些输出会显示在浏览器的控制台窗口中。你可以在本书的代码中看到示例，这些代码可从 Apress 网站下载。

## 使用 `EventCallback<T>`

现在，使用上一节的 `DismissibleAlert` 组件时，我们通过 `@bind-Show` 语法实现了组件间的双向数据绑定，并使用 `ShowChanged` 回调来通知父组件 `Show` 属性已更改。为了让父组件更新其 UI，我们还在父组件的 `ShowAlert` 属性被修改时添加了对 `StateHasChanged` 的调用。但还有更好的方法！

Blazor 为此提供了 `EventCallback` 类型，该类型在 .NET Core 3.0 Preview 3 中被添加到 Blazor（[`https://github.com/aspnet/AspNetCore/issues/6351`](https://github.com/aspnet/AspNetCore/issues/6351)）。`Action<T>` 与 `EventCallback<T>` 的最大区别在于，后者会自动为你调用 `StateHasChanged`！

按清单 3-14 更新 `DismissibleAlert` 组件的 `ShowChanged`。

```
using Microsoft.AspNetCore.Components;
using System;
namespace Components.Pages
{
public partial class DismissibleAlert
{
private bool show;
[Parameter]
public bool Show
{
get => show;
set
{
if (value != show)
{
show = value;
ShowChanged?.InvokeAsync(show);
}
}
}
[Parameter]
public EventCallback<bool>? ShowChanged { get; set; }
[Parameter]
public RenderFragment ChildContent { get; set; } = default!;
public void Dismiss()
=> Show = false;
}
}
清单 3-14
使用 EventCallback
```

因此，我们不再使用 `Action<T>` 委托，而是使用 `EventCallback<T>` 类型。首先，该类型是值类型，因此我们无需检查 `null`。其次，它没有 `Invoke` 方法，而是有 `InvokeAsync` 方法，该方法能解决一些目前不太重要的特殊问题。

如果你想深入了解这些问题，请在浏览器中打开 [`https://github.com/dotnet/aspnetcore/issues/6351`](https://github.com/dotnet/aspnetcore/issues/6351)。

你还应该更新 `Timer` 组件以使用 `EventCallback`，如清单 3-15 所示。

```
using Microsoft.AspNetCore.Components;
using System;
using System.Threading;
namespace Components.Pages
{
public class Timer : ComponentBase
{
[Parameter]
public double TimeInSeconds { get; set; }
[Parameter]
public EventCallback Tick { get; set; } = default!;
protected override void OnInitialized()
{
var timer = new System.Threading.Timer(
callback: (_) => InvokeAsync(() => Tick.InvokeAsync()),
state: null,
dueTime: TimeSpan.FromSeconds(TimeInSeconds),
period: Timeout.InfiniteTimeSpan);
}
}
}
清单 3-15
改进后的 Timer 组件
```

最后，更新 `Index` 组件的 `ShowAlert` 属性，移除对 `StateHasChanged` 的调用，如清单 3-16 所示（我们可以再次使用自动属性）。

```
@page "/"
Hello, world!

Blazor is so cool!

Toggle

@code {
public bool ShowAlert { get; set; } = true;
public void ToggleAlert()
{
ShowAlert = !ShowAlert;
}
}
清单 3-16
使用简单 ShowAlert 属性的 Index 组件
```


