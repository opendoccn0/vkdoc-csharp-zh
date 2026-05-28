# 想象一个需要向用户展示数据，并捕获用户所做的更改以保存修改后数据的应用程序。构建此类应用的一种方法是：获取数据后，遍历每个数据项。例如，对于列表中的每个成员，你生成相同的重复元素，然后在元素内部生成文本框、下拉列表及其他展示数据的 UI 元素。之后，当用户做出一些更改后，你再遍历已生成的元素，对每个元素检查其子元素的数据是否被更改。如果已更改，则将数据复制回将用于保存数据的对象中。

如果要用 `jQuery`（`jQuery` 是一个非常流行的 JavaScript 框架，用于操作浏览器的`文档对象模型`（`DOM`））来实现这一过程，既容易出错又很繁琐。

像 `Angular` 和 `React` 这样的现代框架之所以流行，是因为它们通过`数据绑定`大大简化了这一过程。借助数据绑定，生成 UI 以及将数据复制回对象的大部分工作都由框架完成。

## Razor 速览

`Blazor` 是 `Browser`（浏览器）+ `Razor` 的组合（带有很大的艺术创作自由度）。因此，要理解 `Blazor`，我们需要了解浏览器和 Razor 语言。我假设你理解浏览器是什么，因为互联网已经流行了几十年。但 `Razor`（作为一种计算机语言）可能还不那么清楚。`Razor` 是一种允许你在模板中嵌入代码的标记语法。`Razor` 可用于动态生成 HTML，但你也可以用它生成代码及其他格式。例如，在我工作的公司，我们使用 `Razor` 生成电子邮件。

`Razor` 首次出现在 `ASP.NET MVC` 中。在 `ASP.NET Core MVC` 中，Razor 在服务器端执行，生成 HTML 并发送到浏览器。但在 `Blazor` 中，这段代码在你的浏览器内执行（借助 `Blazor WebAssembly`），并动态更新网页，而无需返回服务器。

还记得我们在前一章从模板生成的 `MyFirstBlazor` 解决方案吗？用 Visual Studio 或 Code 重新打开它，查看 `SurveyPrompt.razor`，如代码清单 [2-1] 所示。

```
@Title

Please take our
brief survey

and tell us what you think.

@code {
// 演示父组件如何提供参数
[Parameter]
public string Title { get; set; }
}
代码清单 2-1
检查 SurveyPrompt.razor
```

如你所见，Razor 主要由 HTML 标记构成。但如果你想使用一些 C# 属性或方法，可以将它们嵌入 razor 文件的 `@code` 部分中。这是因为 razor 文件用于生成 .NET 类，而 `@code` 中的所有内容都嵌入到该类中。

例如，`SurveyPrompt` 组件允许你设置 `Title` 属性，该属性在 `Index.razor` 中设置，如代码清单 [2-2] 所示。

```
代码清单 2-2
设置 SurveyPrompt 的 Title（摘自 Index.razor）
```

因为公共 `Title` 属性可以在另一个组件中设置，所以该属性成为一个参数，正因为如此，你需要应用 `[Parameter]` 特性，如代码清单 [2-1] 所示。然后 `SurveyPrompt` 可以使用 `@` 语法将其 `Title` 属性的内容嵌入到 HTML 标记中（代码清单 [2-1] 第三行）。该语法告诉 Razor 切换到 C#，将属性作为表达式获取，并将其值嵌入标记中。

## 单向数据绑定

单向数据绑定是指数据从组件流向 DOM 或从 DOM 流向组件，但仅限单一方向。从组件到 DOM 的数据绑定用于显示某些数据，如客户名称。从 DOM 到组件的数据绑定发生在 DOM 事件（如用户单击按钮）时，我们希望运行某些代码。

### 单向数据绑定语法

让我们看一个 razor 中单向数据绑定的示例。打开我们在第 [1] 章中构建的解决方案（`MyFirstBlazor.sln`），然后打开 `Counter.razor`，此处重复为代码清单 [2-3]。

```
@page "/counter"
Counter
Current count: @currentCount

Click me

@code {
private int currentCount = 0;
private void IncrementCount()
{
currentCount++;
}
}
代码清单 2-3
使用 Counter.razor 检查单向数据绑定
```

在此页面上，你会得到一个简单的计数器，你可以通过单击按钮来增加它，如图 [2-1] 所示。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig1_HTML.jpg](img/469993_3_En_2_Fig1_HTML.jpg)

图 2-1

计数器页面

让我们看看这个页面的工作原理。`currentCount` 字段在 `Counter.razor` 的 `@code` 部分中定义。这不是一个可以从外部设置的字段，因此不需要 `[Parameter]` 特性，并且我们可以将其保持为 `private`。

要在 razor 中显示计数器的值，我们使用 `@currentCount` razor 语法，如代码清单 [2-4] 所示。

```
Current count: @currentCount
代码清单 2-4
从组件到 DOM 的数据绑定
```

每次你单击按钮时，Blazor 运行时都会发现 `currentCount` 可能已更新，并且它会自动用 `currentCount` 的最新值更新 DOM。

## 特性绑定

你也可以使用相同的语法来绑定 HTML 特性的值。

打开 `wwwroot/css` 文件夹中的 `app.css`，并添加代码清单 [2-5] 中的这两个 CSS 类。

```
.red-background {
background: red;
color: white;
}
.yellow-background {
background: yellow;
color: black;
}
代码清单 2-5
一些简单的样式
```

将 `currentCount` 包装在一个 `<span>` 中，如代码清单 [2-6] 所示。每次你通过单击按钮更改 `currentCount` 的值时，它都会更改 `currentCount` 的背景颜色。

```
@page "/counter"
Counter
Current count: @currentCount
Click me
@code {
private int currentCount = 0;
private void IncrementCount()
{
currentCount++;
}
private string BackgroundColor
=> (currentCount % 2 == 0) ? "red-background" : "yellow-background";
}
代码清单 2-6
绑定 HTML 特性
```

## 条件特性

有时你可以通过向 DOM 元素添加一些特性来控制浏览器。例如，在代码清单 [2-7] 中，要禁用按钮，你可以直接使用 `disabled` 特性。

```
Disabled Button
代码清单 2-7
使用 disabled 特性禁用按钮
```

使用 Blazor，你可以将特性绑定到布尔表达式（例如，类型为 `bool` 的字段、属性或方法），如果表达式的计算结果为 `false`（或 `null`），Blazor 将隐藏该特性；如果计算结果为 `true`，则显示该特性。返回 `Counter.razor` 并添加代码清单 [2-8] 中的代码。

```
 10)"
@onclick="IncrementCount">
Click me

代码清单 2-8
禁用 Click me 按钮
```

试试看。反复单击按钮直到 `currentCount` 变为 `10`，这将通过向按钮添加 `disabled` 特性来禁用该按钮。一旦 `currentCount` 低于 `10`，按钮将再次启用（只是目前还没有办法做到这一点）。

## 事件处理与数据绑定

我们使用清单 2-3 中的 `IncrementCount()` 方法来更新 `currentCount`。该方法通过单击“Click Me”按钮来调用。这同样是一种单向数据绑定，只不过方向相反——从按钮到你的组件。Blazor 允许你以这种方式响应 DOM 事件（例如 DOM 的 `click` 事件），而无需使用 JavaScript。你还可以构建自己的带有事件的组件，并使用相同的语法来响应这些事件。这将在第 3 章中讨论。

### 事件绑定语法

请看清单 2-9。这里我们使用了 `@on<event>` 语法；在本例中，我们想绑定到按钮的 DOM `click` 事件，因此在按钮元素上使用 `@onclick` 属性，并将要调用的方法名称传递给它。

```
<button class="btn btn-primary" @onclick="IncrementCount">
    Click me
</button>
清单 2-9
从 DOM 到组件的数据绑定
```

单击按钮会触发 DOM 的 `click` 事件，进而调用 `IncrementCount()` 方法，导致 UI 使用 `currentCount` 字段的新值进行更新。每当用户与网站交互（例如单击按钮）时，Blazor 会假定该事件将产生某些副作用（因为调用了某个方法），因此它会使用最新值更新 UI。仅仅调用一个方法不会导致 Blazor 更新 UI。我们将在本章后面讨论这一点。

### 事件参数

在常规 .NET 中，类型为 `EventHandler` 的事件处理程序可以使用 `sender` 和 `EventArgs` 参数来获取关于事件的更多信息。在 Blazor 中，事件处理程序并不遵循 .NET 中严格的事件模式，但你可以将事件处理程序方法声明为接受某个派生自 `EventArgs` 类型的参数，例如 `MouseEventArgs`，如清单 2-10 所示。这里，我们使用 `MouseEventArgs` 实例来检查是否按下了 Ctrl 键，如果按下，则递减 `currentCount` 字段。

每个事件都使用特定类型的 `EventArgs`，因此请参阅在线文档 [`docs.microsoft.com/aspnet/core/blazor/components/event-handling`](https://docs.microsoft.com/aspnet/core/blazor/components/event-handling) 以获取有关特定事件的更多信息。

```
private void IncrementCount(MouseEventArgs e)
{
    if (e.CtrlKey)
    {
        currentCount--;
    }
    else
    {
        currentCount++;
    }
}
清单 2-10
带参数的 Blazor 事件处理程序
```

### 使用 C# Lambda 函数

绑定到事件并不总是需要你编写一个方法。你也可以使用 C# Lambda 函数语法，如清单 2-11 所示。

```
<button class="btn btn-primary" @onclick="@(() => currentCount++)">
    Click me
</button>
清单 2-11
使用 Lambda 语法的事件数据绑定
```

如果你想使用 Lambda 函数来处理事件，需要将其放在圆括号中。

### 双向数据绑定

有时你希望向用户显示一些数据，并允许用户对这些数据进行修改。这在数据输入表单中很常见。这里，我们将探讨 Blazor 的双向数据绑定语法。

#### 双向数据绑定语法

使用双向数据绑定时，每当组件发生变化，DOM 都会更新；同时由于 DOM 中的修改，组件也会更新。最简单的例子是使用 HTML `<input>` 元素。

让我们试一下。修改 `Counter.razor`，添加一个 `increment` 字段和一个使用 `@bind` 属性的 `<input>` 元素，如清单 2-12 所示。同时修改 `IncrementCount()` 方法，使其在单击按钮时使用 `increment`。

```
@page "/counter"
<h1>Counter</h1>
<p>Current count: @currentCount</p>
<input @bind="increment" />
<button class="btn btn-primary" @onclick="IncrementCount">
    Click me
</button>

@code {
    private int currentCount = 0;
    private int increment = 1;
    private void IncrementCount(MouseEventArgs e)
    {
        if (e.CtrlKey)
        {
            currentCount -= increment;
        }
        else
        {
            currentCount += increment;
        }
    }
    private string BackgroundColor
        => (currentCount % 2 == 0) ? "red-background" : "yellow-background";
}
清单 2-12
添加增量值和输入框
```

生成并运行。

更改输入框的值，例如改为 3。现在你应该可以使用其他值来递增 `currentCount`，如图 2-2 所示。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig2_HTML.jpg](img/469993_3_En_2_Fig2_HTML.jpg)

**图 2-2** 使用双向数据绑定添加增量

查看你刚刚添加的 `<input>` 元素，在此处清单 2-13 中重复。

```
<input @bind="increment" />
清单 2-13
使用 @bind 语法的双向数据绑定
```

这里，我们使用 `@bind` 语法，它等效于两个不同的单向绑定，如清单 2-14 所示。

这里，我们使用单向数据绑定（`value="@increment"`）将输入框的 `value` 属性设置为 `increment` 变量。当用户修改输入框的内容时，`change` 事件（`@onchange`）将触发，并将 `increment` 变量设置为输入框的值（`increment = int.Parse($"{e.Value}")`）。因此，当一侧发生变化时，另一侧也会被更新。

```
<input value="@increment" @onchange="@(e => increment = int.Parse($"{e.Value}"))" />
清单 2-14
双向数据绑定
```

这种替代语法非常冗长，使用起来不太方便。使用 `@bind` 要实用得多。然而，不要忘记这种技术；有时使用更冗长的语法可能是更优雅的解决方案！

#### 绑定到其他事件：@bind:{event}

Blazor 会在 DOM 的 `onchange` 事件发生时更新双向数据绑定中的值。这意味着当用户将焦点更改到另一个元素（例如按钮）时，`Counter` 组件的 `increment` 字段才会被更新。但这对你来说可能为时已晚。让我们看看如何更改触发数据绑定的事件。

复制清单 2-14 中的行来添加第二个输入框。运行此示例，并通过在其中一个输入框中键入数字来更改其值（不要使用浏览器为数字输入框添加的递增/递减按钮）。另一个输入框的值不会立即更新。单击另一个输入框会更新它。这是因为我们使用的是 `onchange` 事件，该事件在输入框失去焦点时触发！如果你希望数据绑定立即发生，可以使用显式的 `@bind:event` 语法绑定到 `oninput` 事件。`oninput` 事件会在输入框每次变化后触发。将第二个输入框元素更新为匹配清单 2-15。在第二个输入框中键入内容将会在每次按键后更新第一个输入框。

```
<input @bind="increment" @bind:event="oninput" />
清单 2-15
显式绑定到事件
```

#### 阻止默认行为

在 Blazor 中，你可以响应事件，而浏览器也会响应这些事件。例如，当焦点在 `<input>` 元素上时按下某个键，浏览器会通过将该按键添加到 `<input>` 来做出响应。

但是如果你不希望浏览器像往常一样行为呢？假设你想允许用户只需按“+”或“-”就能递增和递减输入框的值。将清单 2-12 中的 `<input>` 改为响应 `keypress` 事件，如清单 2-16 和 2-17 所示。

```
<input @bind="increment" @onkeypress="KeyHandler" />
清单 2-16
处理 keypress 事件
```

```
private void KeyHandler(KeyboardEventArgs e)
{
    if (e.Key == "+")
    {
        increment += 1;
    }
    else if (e.Key == "-")
    {
        increment -= 1;
    }
}
清单 2-17
KeyHandler 方法
```

## 构建并运行

按下“+”和“-”会增减输入框中的数值，但你也同样会看到刚按下的按键被添加到`<input>` HTML 元素中，因为这是输入框的默认行为。要阻止这种默认行为，我们可以像代码清单 [2-18] 那样添加`@{event}:preventDefault`。这里我们使用一个`bool`字段`shouldPreventDefault`（设为`true`）来阻止输入框的默认行为，不过你也可以使用任何`Boolean`表达式。

```
// 将这段代码添加到 KeyHandler 方法旁边
private bool shouldPreventDefault = true;
代码清单 2-18
阻止输入框的默认行为
```

再次构建并运行。现在按下“+”会如预期增加输入框的值。

你也可以省略`preventDefault`的值，这样它会始终阻止默认行为，如代码清单 [2-19] 所示。

```
代码清单 2-19
更简短的写法
```

## 停止事件传播

在浏览器中，事件会传播到父元素，然后再传播到父元素的父元素，依此类推。同样，通常这是所期望的行为，但并非总是如此。

让我们看一个例子。首先，在`Counter`组件中添加两个嵌套的`div`元素，每个元素都处理`@onmousemove`事件，如代码清单 [2-20] 所示。

```
@page "/counter"
Counter
当前计数：

@currentCount

@outerPos

@innerPos

10)"
@onclick="IncrementCount">
点击我

代码清单 2-20
事件传播示例
```

另外，添加代码清单 [2-21] 中的代码。这些事件处理程序仅显示元素中的鼠标位置。

```
private void KeyHandler(KeyboardEventArgs e)
{
    if (e.Key == "+")
    {
        increment += 1;
    }
    else if (e.Key == "-")
    {
        increment -= 1;
    }
}
private string outerPos = "尚无";
private void OuterMouseMove(MouseEventArgs e)
    => outerPos = $"鼠标位于 {e.ClientX}x{e.ClientY}";
private string innerPos = "尚无";
private void InnerMouseMove(MouseEventArgs e)
    => innerPos = $"鼠标位于 {e.ClientX}x{e.ClientY}";
代码清单 2-21
事件处理程序
```

构建并运行。

在黄色方块内移动鼠标指针。然后对绿色矩形做同样的操作。然而，在绿色方块内移动鼠标也会更新黄色方块！这是因为`mousemove`事件（以及其他事件）会被发送到事件发生的元素，同时也会一直向上发送到其父元素，直至根元素！如果你想避免这种情况，可以通过添加`{event}:stopPropagation`属性来停止传播。将其添加到内部方块中，如代码清单 [2-22] 所示。此后，在内部方块中移动鼠标就不会再更新外部方块。

```
@outerPos

@innerPos

代码清单 2-22
停止事件向父元素传播
```

如果你想从代码中控制是否启用此功能，可以给该属性赋一个`bool`表达式，就像`preventDefault`一样。

## 格式化日期

可以使用`@bind:format`属性对绑定到`DateTime`值的数据进行格式化，如代码清单 [2-23] 所示。如果你需要根据用户的语言和文化来格式化日期，请继续阅读。这将在第 [14] 章中讨论。

```
@code {
    private DateTime Today { get; set; } = DateTime.Now;
}
代码清单 2-23
格式化日期
```

目前，只有`DateTime`值支持`@bind:format`属性。

## 变更检测

当 Blazor 运行时认为数据发生了变化时，它会更新 DOM。一个例子是当事件执行了你的某些代码时，它会假定你修改了一些值作为副作用，并重新渲染 UI。然而，Blazor 并不总能检测到所有变更，在这种情况下，你需要告诉 Blazor 将变更应用到 DOM。一个典型的例子是后台线程，让我们来看一个示例。

打开`Counter.razor`，添加另一个按钮，按下时会自动增加计数器，如代码清单 [2-24] 所示。`AutoIncrement`方法使用一个 .NET `Timer`实例，每隔一秒增加`currentCount`。计时器实例会在后台线程上运行，按间隔执行回调委托（就像 JavaScript 中的`setInterval`一样）。

```
@page "/counter"
Counter
当前计数: @currentCount
 10)"
@onclick="IncrementCount">
点击我

自动递增

@code {
    private int currentCount = 0;
    private void IncrementCount()
    {
        currentCount += 1;
        Console.WriteLine("++");
    }
    private string BackgroundColor
        => (currentCount % 2 == 0) ? "red-background"
                                   : "yellow-background";
    private void AutoIncrement()
    {
        var timer = new System.Threading.Timer(
            callback: (_) => IncrementCount(),
            state: null,
            dueTime: TimeSpan.FromSeconds(1),
            period: TimeSpan.FromSeconds(1));
    }
}
代码清单 2-24
添加另一个按钮
```

你可能会觉得`Timer`构造函数中的 lambda 函数参数有点奇怪。当我需要为一个在 lambda 函数体中未使用的参数命名时，我会使用下划线。你可以随意命名，比如`ignore` —— 叫什么都可以。我只是喜欢用下划线，这样就不用费心给参数想个好名字了。C# 7 将其正式化，称为*弃元*，你可以在[`https://docs.microsoft.com/dotnet/csharp/discards`](https://docs.microsoft.com/dotnet/csharp/discards)找到更多信息。

运行此页面。点击“自动递增”按钮会启动计时器，但屏幕上的`currentCount`并不会更新。为什么？试着点击“递增”按钮。`currentCount`已经更新了，所以这是一个 UI 问题。如果你打开浏览器的调试器，会在控制台标签中看到每秒出现一个`++`，说明计时器在工作！这是因为我已经添加了`Console.WriteLine`，它会将输出发送到调试器的控制台。这有时是一种判断事情是否正常工作的简单方法。

每当事件发生时，Blazor 都会重新渲染页面。在异步操作的情况下，它也会重新渲染页面。然而，有些变更无法被自动检测到。在这种情况下，因为我们是在后台线程上进行某些变更，所以你需要通过调用`StateHasChanged`方法来告诉 Blazor 更新页面——每个 Blazor 组件都从其基类继承了该方法。

回到`AutoIncrement`方法，添加对`StateHasChanged`的调用，如代码清单 [2-25] 所示。`StateHasChanged`告诉 Blazor 某些状态已经发生了变化（谁会想到呢！），并且需要重新渲染页面。

```
private void AutoIncrement()
{
    var timer = new System.Threading.Timer(
        callback: (_) => { IncrementCount(); StateHasChanged(); },
        state: null,
        dueTime: TimeSpan.FromSeconds(1),
        period: TimeSpan.FromSeconds(1));
}
代码清单 2-25
添加 StateHasChanged
```

再次运行。现在按下“自动递增”就会生效了。

如你所见，有时我们需要手动告诉 Blazor 更新 DOM。通常，Blazor 运行时能够检测到何时应该更新 UI。当用户与你的应用程序交互时，事件会被触发，从而引发变更检测。当异步方法完成时，变更检测也会发生。只有当我们离开 Blazor 运行时（例如使用 .NET `Timer`）时，才需要自己触发变更检测。在接下来的两章中，我们将在构建组件时进一步讨论这个问题。

## PizzaPlace 单页应用程序

让我们运用这些新知识，构建一个漂亮的 Pizza 订购网站。在本书的其余部分，我们将用各种功能来增强这个网站。

## 创建 PizzaPlace 项目

使用 Visual Studio 或 `dotnet` CLI 创建一个新的 Blazor 托管项目。如果不记得如何创建，请参考第一章中的项目创建说明。将项目命名为 `PizzaPlace`。你会得到一个与 `MyFirstBlazor` 项目类似的项目。现在让我们做一些修改！

首先，为每个项目启用可为空的引用类型功能（你可能会发现 Blazor 模板已经启用了可为空的引用类型）：

```
net6.0
enable
```

使用 Visual Studio 时，你也可以像图 [2-3] 那样打开项目属性。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig3_HTML.jpg](img/469993_3_En_2_Fig3_HTML.jpg)

图 2-3 启用可为空的引用类型

开箱即用，Blazor 使用了流行的 Bootstrap 4 布局框架（[`https://getbootstrap.com/`](https://getbootstrap.com/)），包括 open-iconic 字体。在代码示例中会看到 bootstrap 和 open-iconic（`oi`）CSS 类。不过，你可以使用任何其他布局框架，因为 Blazor 使用的是标准 HTML 和 CSS。本书是关于 Blazor 的，而不是花哨的布局，所以我们不会花太多时间挑选漂亮的颜色和让网站看起来很棒。专注！

在服务器项目中，丢弃 `WeatherForecastController.cs`。我们不需要天气预报来点披萨。在共享项目中，删除 `WeatherForecast.cs`。同样。在客户端项目中，删除 `Pages` 文件夹中的 `Counter.razor` 和 `FetchData.razor` 文件，以及 `Shared` 文件夹中的 `SurveyPrompt.razor`。

### 添加共享类来表示数据

在 Blazor 中，最好将包含数据的类添加到 `Shared` 项目中（除非你正在构建一个没有后端服务器的 Blazor 应用程序）。这些类用于将数据从服务器发送到客户端，稍后还可以将数据发送回来。你可能知道这类类称为模型或数据传输对象（DTO）。我们需要什么？因为我们将构建一个关于披萨的网站，所以创建一个类来表示这一点是有意义的。

从表示 `Pizza` 及其辣度的类开始，如代码清单 [2-26] 和 [2-27] 所示。

```csharp
namespace PizzaPlace.Shared
{
    public class Pizza
    {
        public Pizza(int id, string name, decimal price,
            Spiciness spiciness)
        {
            this.Id = id;
            this.Name = name;
            this.Price = price;
            this.Spiciness = spiciness;
        }
        public int Id { get; }
        public string Name { get; }
        public decimal Price { get; }
        public Spiciness Spiciness { get; }
    }
}
```

代码清单 2-27 `Pizza` 类

```csharp
namespace PizzaPlace.Shared
{
    public enum Spiciness
    {
        None,
        Spicy,
        Hot
    }
}
```

代码清单 2-26 `Spiciness` 类

我们的应用程序目前还不涉及编辑披萨，因此我将此类设为不可变，即一旦创建了披萨对象，就不能更改任何内容。在 C# 中，只需创建只有 getter 的属性即可轻松实现。你仍然可以设置这些属性，但只能在构造函数中进行。

接下来，我们需要一个表示菜单的类。向 `Shared` 项目添加一个名为 `Menu` 的新类，实现来自代码清单 [2-28] 的代码。

```csharp
using System.Collections.Generic;
using System.Linq;

namespace PizzaPlace.Shared
{
    public class Menu
    {
        public List<Pizza> Pizzas { get; set; }
            = new List<Pizza>();

        public void Add(Pizza pizza)
            => Pizzas.Add(pizza);

        public Pizza? GetPizza(int id)
            => Pizzas.SingleOrDefault(pizza => pizza.Id == id);
    }
}
```

代码清单 2-28 `Menu` 类

就像现实生活中一样，餐厅的菜单是一系列餐点，这里指披萨餐。

我们还需要在 `Shared` 项目中添加一个 `Customer` 类，实现来自代码清单 [2-29] 的代码。在这个例子中，`Customer` 类是一个普通的可变类，与 `Pizza` 类不同。用户将输入一些信息，我们将这些信息存储在 `Customer` 的实例中。由于我们使用了可为空的引用类型，当不初始化属性时，我们需要消除编译器的警告。这可以通过给它们分配 `default!` 轻松完成。第 [1] 章对此有更多讨论。

```csharp
namespace PizzaPlace.Shared
{
    public class Customer
    {
        public int Id { get; set; }
        public string Name { get; set; } = default!;
        public string Street { get; set; } = default!;
        public string City { get; set; } = default!;
    }
}
```

代码清单 2-29 `Customer` 类

每个顾客都有一个购物篮，因此向 `Shared` 项目添加 `Basket` 类，如代码清单 [2-30] 所示。

```csharp
using System.Collections.Generic;

namespace PizzaPlace.Shared
{
    public class ShoppingBasket
    {
        public Customer Customer { get; set; } = new Customer();
        public List<Order> Orders { get; set; } = new List<Order>();
        public bool HasPaid { get; set; }
    }
}
```

代码清单 2-30 `Basket` 类，表示顾客的订单

请注意，我们只在 `Orders` 集合中保留了披萨的 id。稍后你会知道原因。

在将它们全部组合之前，还需要一个类。我们将使用一个 UI 类来跟踪一些 UI 选项，因此向 `Shared` 项目添加此类，如代码清单 [2-31] 所示。

```csharp
namespace PizzaPlace.Shared
{
    public class UI
    {
        public bool ShowBasket { get; set; } = true;
    }
}
```

代码清单 2-31 UI 选项类

最后，我们将所有这些类组合到一个 `State` 类中，同样在 `Shared` 项目中，实现来自代码清单 [2-32] 的代码。

```markdown
# 构建显示菜单的 UI

有了这些表示数据的类，下一步就是构建显示菜单的用户界面。我们将从向用户显示菜单开始，然后增强 UI 以允许用户订购一个或多个披萨。

显示菜单的问题有两个方面：首先，你需要显示一个数据列表。菜单可以被看作是一个列表，就像任何其他列表一样。其次，在我们的应用程序中，我们需要将辣度选项从其数值转换为指向用于指示不同辣度级别的图标的 URL。

## 代码清单 2-32 State 类

```csharp
namespace PizzaPlace.Shared
{
    public class State
    {
        public Menu Menu { get; } = new Menu();
        public ShoppingBasket Basket { get; } = new ShoppingBasket();
        public UI UI { get; set; } = new UI();
    }
}
```

还有一个很好的理由将所有类放在 `Shared` 项目中。Blazor 的调试能力有限。通过将这些类放入 `Shared` 项目，我们可以对共享类应用单元测试最佳实践，因为它是一个常规的 .NET 项目，甚至可以使用 Visual Studio 调试器检查奇怪的行为。`Shared` 项目也可以被其他项目使用，因为它是一个 .NET Standard 项目，例如 Windows 或 MAUI 客户端！

打开 `Index.razor`。删除 `<SurveyPrompt>` 元素。添加 `@code` 部分，通过初始化 `State` 实例来保存我们餐厅的（有限的）菜单，代码来自清单 2-33。我们还要重写 `OnInitialized` 方法，将菜单项添加到 `State.Menu` 中。此方法允许你在组件首次渲染之前对其进行一些更改。

## 代码清单 2-33 构建应用程序的菜单

```csharp
@page "/"

<h1>Hello, world!</h1>

<p>Welcome to your new app.</p>

@code {
    private State State { get; } = new State();

    protected override void OnInitialized()
    {
        State.Menu.Add(
            new Pizza(1, "Pepperoni", 8.99M, Spiciness.Spicy));
        State.Menu.Add(
            new Pizza(2, "Margarita", 7.99M, Spiciness.None));
        State.Menu.Add(
            new Pizza(3, "Diabolo", 9.99M, Spiciness.Hot));
    }
}
```

如果现在编译，你会看到一堆编译器错误。这些错误会告诉你编译器找不到 `State` 类。如果这是一个 C# 文件，你会怎么做？你会把 `using` 语句添加到文件顶部。在 razor 文件中我们也可以这样做，清单 2-34 展示了一个例子。

## 代码清单 2-34 向 Razor 组件添加 using 语句

```razor
@page "/"
@using PizzaPlace.Shared
Hello, world!
```

不过使用 razor 时，我们可以做得更好。我们可以一次性把这个 `using` 语句添加到所有组件中！

打开 `_Imports.razor` 文件，按照清单 2-35 添加 `@using`。现在 `_Imports.razor` 所在目录（以及子目录）中的所有 razor 文件都会自动识别 `PizzaPlace.Shared` 命名空间。

## 代码清单 2-35 向 _Imports.razor 添加 using 语句

```razor
@using System.Net.Http
@using System.Net.Http.Json
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.AspNetCore.Components.Web.Virtualization
@using Microsoft.AspNetCore.Components.WebAssembly.Http
@using Microsoft.JSInterop
@using PizzaPlace.Client
@using PizzaPlace.Client.Shared
@using PizzaPlace.Shared
```

PizzaPlace 的菜单和任何其他列表一样。你可以在 `Index.razor` 中添加一些 razor 标记，将菜单生成为 HTML，如清单 2-36 所示。我喜欢用注释来标记页面中每个部分的开始和结束，这样以后回来维护时更容易找到页面的特定部分。在下一章中，我们会把每个部分转换成独立的 Blazor 组件，让后续维护轻松得多。

我们在这里做的是遍历菜单中的每个披萨，生成一个包含四列的行：名称、价格、辣度，以及下单按钮。还有一些编译器错误，我们接下来会修复它们。

## 代码清单 2-36 使用 Razor 生成 HTML

```razor
@page "/"

<h1>Our selection of pizzas</h1>

<table>
    @foreach (var pizza in State.Menu.Pizzas)
    {
        <tr>
            <td>@pizza.Name</td>
            <td>@($"{pizza.Price:0.00}")</td>
            <td>
                <img src="@SpicinessImage(pizza.Spiciness)" />
            </td>
            <td>
                <button @onclick="@(() => AddToBasket(pizza))">
                    Add
                </button>
            </td>
        </tr>
    }
</table>

@code {
    private State State { get; } = new State();

    protected override void OnInitialized()
    {
        State.Menu.Add(
            new Pizza(1, "Pepperoni", 8.99M, Spiciness.Spicy));
        State.Menu.Add(
            new Pizza(2, "Margarita", 7.99M, Spiciness.None));
        State.Menu.Add(
            new Pizza(3, "Diabolo", 9.99M, Spiciness.Hot));
    }
}
```

# 转换值

我们还有一个小问题。我们需要将辣度值转换为一个 URL，这可以通过 `SpicinessImage` 方法实现，如清单 2-37 所示。把该方法添加到 `Index.razor` 文件的 `@code` 区域中。

## 代码清单 2-37 使用转换函数转换值

```csharp
private string SpicinessImage(Spiciness spiciness)
    => $"images/{spiciness.ToString().ToLower()}.png";
```

这个转换函数的作用很简单：将清单 2-26 中的枚举值名称转换为图片文件的 URL，该图片文件位于 Blazor 项目的 `images` 文件夹中，如图 2-4 所示。把这个文件夹（可从本书的下载文件中获得）添加到 `wwwroot` 文件夹中。

![Images 文件夹的内容](img/469993_3_En_2_Fig4_HTML.jpg)

图 2-4 Images 文件夹的内容

# 向购物篮添加披萨

菜单功能正常后，很自然地就可以向购物篮添加披萨了。当你点击 Add 按钮时，`AddToBasket` 方法会以选中的披萨作为参数执行。清单 2-38 展示了 `AddToBasket` 方法的实现，它是 `Index.razor` 的一部分。

## 代码清单 2-38 下单披萨

```csharp
@code {
    private State State { get; } = new State();

    protected override void OnInitialized()
    {
        State.Menu.Add(
            new Pizza(1, "Pepperoni", 8.99M, Spiciness.Spicy));
        State.Menu.Add(
            new Pizza(2, "Margarita", 7.99M, Spiciness.None));
        State.Menu.Add(
            new Pizza(3, "Diabolo", 9.99M, Spiciness.Hot));
    }

    private string SpicinessImage(Spiciness spiciness)
        => $"images/{spiciness.ToString().ToLower()}.png";

    private void AddToBasket(Pizza pizza)
        => State.Basket.Add(pizza.Id);
}
```

现在我们的 `ShoppingBasket` 类需要一个 `Add` 方法，如清单 2-39 所示。

```csharp
using System.Collections.Generic;
namespace PizzaPlace.Shared
{
    public class ShoppingBasket
    {
        public Customer Customer { get; set; } = new Customer();
        public List<int> Orders { get; set; } = new List<int>();
        public bool HasPaid { get; set; }
        public void Add(int pizzaId)
            => Orders.Add(pizzaId);
    }
}
```
清单 2-39
购物篮的 `Add` 方法

看一下来自清单 2-36 中按钮的 `@onclick` 事件处理器（`@onclick="@(() => AddToBasket(pizza))"`）。为什么这个事件处理器使用 lambda 表达式？当你下单一个披萨时，你当然希望选中的披萨被添加到购物篮。那么我们如何把披萨传递给清单 2-38 中的 `AddToBasket` 呢？通过使用 lambda 函数，我们可以简单地将 `@foreach` 循环中使用的 `pizza` 变量传递给它。使用普通方法是行不通的，因为不容易传递选中的披萨。这也被称为闭包（与 JavaScript 闭包非常相似），非常实用！

运行应用程序。你应该会看到图 2-5。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig5_HTML.jpg](img/469993_3_En_2_Fig5_HTML.jpg)

`图 2-5`
我们的 PizzaPlace 菜单

当你点击 `Add` 按钮时，你正在向购物篮添加一个披萨。但（因为我们还没有显示购物篮）我们如何确认呢？

我们可以使用调试器，就像任何其他 .NET 项目一样！在图 2-6 所示的 `AddToBasket` 方法中添加一个断点，然后用调试器运行你的项目。等待浏览器显示 PizzaPlace 页面，然后点击其中一个 `Add` 按钮。调试器应该会在断点处停下。现在你可以检查 `AddToBasket` 方法的参数，它应该就是选中的披萨。大多数常见的调试功能在 Blazor 中都是有效的！

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig6_HTML.jpg](img/469993_3_En_2_Fig6_HTML.jpg)

`图 2-6`
向组件添加断点

## 显示购物篮

菜单上的下一项（双关语）是显示购物篮。我们将使用 C# 中一个叫做*元组*的特性。稍后我会解释元组。

在清单 2-36 的菜单之后添加清单 2-40（通过注释应该很容易找到位置）。

```razor
@if (State.Basket.Orders.Any())
{
    <div>Your current order</div>
    @foreach (var (pizza, pos) in State.Basket.Orders.Select(
        (id, pos) => (State.Menu.GetPizza(id), pos)))
    {
        <div>@pizza.Name</div>
        <div>@($"{pizza.Price:0.00}")</div>
        <button @onclick="() => RemoveFromBasket(pos)">
            Remove
        </button>
    }
    <div>Total:</div>
    <div>@($"{State.TotalPrice:0.00}")</div>
}
```
清单 2-40
显示购物篮

大部分内容都很相似，但我们现在遍历的是一个元组列表（请继续阅读，这是 C# 中一个非常方便的新特性 [`https://docs.microsoft.com/dotnet/csharp/tuples`](https://docs.microsoft.com/dotnet/csharp/tuples)）。元组与 C# 中的匿名类型非常相似，它们让你能够存储和返回中间的多部分结果，而无需构建辅助类。

让我们更详细地看一下这段代码：

```razor
@foreach (var (pizza, pos) in State.Basket.Orders.Select(
    (id, pos) => (State.Menu.GetPizza(id), pos)))
```

我们正在使用 LINQ 的 `Select` 来遍历订单列表（其中包含披萨的 ID）。为了在购物篮中显示披萨，我们需要一个披萨对象，因此我们通过 `Menu` 中的 `GetPizza` 方法将 ID 转换为披萨。

我们来看一下在 `Select` 中使用的 lambda 表达式：

```csharp
(id, pos) => (State.Menu.GetPizza(id), pos))
```

LINQ 的 `Select` 方法有两个重载，这里我们使用的是接受集合中的元素（`id`）和集合中的位置（`pos`）的重载。我们利用它们来创建元组。每个元组代表购物篮中的一个披萨及其在购物篮中的位置！我们本可以创建一个包含披萨和位置的小型辅助类来实现同样的目的，但这里 .NET 已经为我们完成了！而且这种方式非常高效，因为它使用的是值类型，比类占用更少的内存！

披萨用于显示其名称和价格，而位置则用于删除按钮。该按钮调用清单 2-41 中的 `RemoveFromBasket` 方法。

```razor
@code {
    private State State { get; } = new State();

    protected override void OnInitialized()
    {
        State.Menu.Add(
            new Pizza(1, "Pepperoni", 8.99M, Spiciness.Spicy ));
        State.Menu.Add(
            new Pizza(2, "Margarita", 7.99M, Spiciness.None));
        State.Menu.Add(
            new Pizza(3, "Diabolo", 9.99M, Spiciness.Hot));
    }

    private string SpicinessImage(Spiciness spiciness)
        => $"images/{spiciness.ToString().ToLower()}.png";

    private void AddToBasket(Pizza pizza)
        => State.Basket.Add(pizza.Id);

    private void RemoveFromBasket(int pos)
        => State.Basket.RemoveAt(pos);
}
```
清单 2-41
从购物篮中移除商品

当然，我们需要像清单 2-42 这样，在 `ShoppingBasket` 类中添加 `RemoveAt` 方法。

```csharp
using System.Collections.Generic;

namespace PizzaPlace.Shared
{
    public class ShoppingBasket
    {
        public Customer Customer { get; set; } = new Customer();
        public List<int> Orders { get; set; } = new List<int>();
        public bool HasPaid { get; set; }
        public void Add(int pizzaId)
            => Orders.Add(pizzaId);
        public void RemoveAt(int pos)
            => Orders.RemoveAt(pos);
    }
}
```
清单 2-42
购物篮类的 `RemoveAt` 方法

在购物篮底部会显示订单总金额。这是由 `State` 类计算的。请将清单 2-43 中的 `TotalPrice` 方法添加到 `State` 类中。请注意使用了空条件运算符（`!`），因为我假定 `ShoppingBasket` 中总是包含有效的披萨 ID。

```csharp
using System.Linq;

namespace PizzaPlace.Shared
{
    public class State
    {
        public Menu Menu { get; } = new Menu();
        public ShoppingBasket Basket { get; } = new ShoppingBasket();
        public UI UI { get; set; } = new UI();
        public decimal TotalPrice
            => Basket.Orders.Sum(id => Menu.GetPizza(id)!.Price);
    }
}
```
清单 2-43
在 `State` 类中计算总价

运行应用程序并点一些披萨。您应该会看到当前订单，类似于图 2-7。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig7_HTML.jpg](img/469993_3_En_2_Fig7_HTML.jpg)

图 2-7 包含几个披萨的购物篮

## 输入客户信息

当然，要完成订单，我们需要了解客户的几项信息，尤其是姓名和地址，因为我们需要配送订单。

首先将以下 Razor 代码添加到您的 `Index.razor` 页面中，如清单 2-44 所示。

```html
<fieldset>
    <legend>请在下方填写您的详细信息</legend>
    <label>姓名：</label>
    <input @bind="State.Customer.Name" />
    <label>街道：</label>
    <input @bind="State.Customer.Street" />
    <label>城市：</label>
    <input @bind="State.Customer.City" />
    <button class="btn btn-success" @onclick="PlaceOrder">结账</button>
</fieldset>
```

清单 2-44 添加用于数据录入的表单元素

这会添加三个 `<label>` 及其对应的 `<input>`，分别用于姓名、街道和城市。

您还需要在 `@code` 块中添加 `PlaceOrder` 方法，如清单 2-45 所示。

```csharp
@code {
    private State State { get; } = new State();

    protected override void OnInitialized()
    {
        State.Menu.Add(
            new Pizza(1, "Pepperoni", 8.99M, Spiciness.Spicy));
        State.Menu.Add(
            new Pizza(2, "Margarita", 7.99M, Spiciness.None));
        State.Menu.Add(
            new Pizza(3, "Diabolo", 9.99M, Spiciness.Hot));
    }

    private string SpicinessImage(Spiciness spiciness)
        => $"images/{spiciness.ToString().ToLower()}.png";

    private void AddToBasket(Pizza pizza)
        => State.Basket.Add(pizza.Id);

    private void RemoveFromBasket(int pos)
        => State.Basket.RemoveAt(pos);

    private void PlaceOrder()
    {
        Console.WriteLine("正在下单");
    }
}
```

清单 2-45 `PlaceOrder` 方法

`PlaceOrder` 方法目前还没有任何实际功能；我们稍后会将其发送到服务器。不过这展示了 Blazor 中一种有效的调试技巧：放置 `Console.WriteLine` 语句来查看代码执行情况。

运行应用程序并填写您的详细信息，例如图 2-8 所示。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig8_HTML.jpg](img/469993_3_En_2_Fig8_HTML.jpg)

图 2-8 填写客户详细信息

## 调试技巧

即使有现代调试器，您可能仍想查看 `State` 对象，因为它在您与应用程序交互时包含客户的详细信息和订单。当我们按下“结账”按钮时，是否会向服务器发送正确的信息？为此，我们可以使用一个简单的技巧：在页面上显示 `State`，以便随时查看。

首先在您的 Blazor 客户端项目中添加一个新的静态类 `DebuggingExtensions`，如清单 2-46 所示。

```csharp
using System.Text.Json;

namespace PizzaPlace.Client
{
    public static class DebuggingExtensions
    {
        private static JsonSerializerOptions options = new JsonSerializerOptions { WriteIndented = true };

        public static string ToJson(this object obj)
            => JsonSerializer.Serialize(obj, options);
    }
}
```

清单 2-46 `DebuggingExtensions` 类

然后在 `Index.razor` 底部添加一个简单的 `<pre>` 段落，如清单 2-47 所示。

```html
<pre>@State.ToJson()</pre>

@code {
```

清单 2-47 显示 `State`

运行您的项目。当您与页面交互时，会看到 `State` 发生变化，如图 2-9 所示。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig9_HTML.jpg](img/469993_3_En_2_Fig9_HTML.jpg)

图 2-9 监视 `State` 的变化

显然，当页面就绪后我们应该移除这个调试功能 ![../images/469993_3_En_2_Chapter/469993_3_En_2_Figa_HTML.gif](img/469993_3_En_2_Figa_HTML.gif)。例如，您可以在 `ToJson` 方法中添加 `#if DEBUG`，使其仅在非发布版本中生效。

## Blazor 验证

但是请注意！即使没有客户姓名、地址或城市，点击“结账”按钮也能成功！我们需要进行一些验证！那么，让我们开始介绍 Blazor *验证*。

## 让实体自行验证

像 `Customer` 这样的类应该能够自行验证，因为它们最了解自己属性的有效性。.NET 有多种内置的验证机制，这里我们将使用标准的 `System.ComponentModel.DataAnnotations`。在第 3 章中，我们会介绍其他验证机制。使用数据注解，您可以将特性（Attributes）添加到实体的属性上，指明需要哪种类型的验证。首先，将 `System.ComponentModel.Annotations` 包添加到 `PizzaPlace.Shared` 项目中。

现在，如清单 2-48 所示，将 `[Required]` 特性添加到 `Customer` 类中。这些注释使 `Name`、`Street` 和 `City` 属性成为必填项。使用 `ErrorMessage` 属性设置验证错误消息。你还可以添加其他特性，如 `[CreditCard]`、`[EmailAddress]`、`[MaxLength]`、`[MinLength]`、`[Phone]`、`[Range]`、`[RegularExpression]`、`[StringLength]` 和 `[Url]`，以进行进一步验证。

```csharp
using System.ComponentModel.DataAnnotations;

namespace PizzaPlace.Shared
{
    public class Customer
    {
        public int Id { get; set; }

        [Required(ErrorMessage = "Please provide a name")]
        public string Name { get; set; } = default!;

        [Required(ErrorMessage = "Please provide a street with house number.")]
        public string Street { get; set; } = default!;

        [Required(ErrorMessage = "Please provide a city")]
        public string City { get; set; } = default!;
    }
}
```

清单 2-48 添加用于验证的注释

## 使用 FormField 和 InputText 启用验证

# Blazor 附带一些内置组件

Blazor 附带一些内置组件，可为你执行验证。用清单 2-49 替换客户输入 UI。这里我们将 `<input>` HTML 元素替换为内置编辑组件。`EditForm` 组件包装所有 `InputText` 组件，并将呈现为 HTML `<form>` 元素。`EditForm` 组件有一个 `Model` 属性，你将其设置为需要验证的实例。当用户单击提交按钮时，`EditForm` 组件执行验证；当没有验证错误时，它将调用 `OnValidSubmit` 事件。为每个字段使用 `InputText` 组件，使用 `@bind-Value` 特性将每个组件绑定到模型的一个属性。此语法用于告知组件在 `InputText` 组件的 `Value` 属性与模型的属性之间使用双向数据绑定。清单 2-49 中有三个这样的 `InputText` 组件，分别对应 `Name`、`Address` 和 `City`。

对于其他类型，也存在其他输入组件，例如 `InputTextArea`、`InputRadio`、`InputRadioGroup`、`InputDate`、`InputCheckbox`、`InputSelect` 和 `InputNumber`。你甚至可以构建自己的组件。

```
请在下方输入您的详细信息

姓名：

街道：

城市：

结算

清单 2-49
使用 EditForm 和 InputText
```

## 显示验证错误

如果你现在运行应用程序，你会看到尚未进行任何验证。为什么？因为 Blazor 允许你在不同的验证系统之间进行选择（甚至构建自己的系统），而我们并没有选择任何一个！在此，我们希望使用数据注释进行验证，因此将 `DataAnnotationsValidator` 组件添加到 `EditForm` 中，如清单 2-50 所示。

```
清单 2-50
添加 DataAnnotationsValidator
```

再次运行应用程序，并单击“结算”按钮。你会看到输入框现在出现红色边框，这是因为验证错误。作为用户，你现在会想知道自己做错了什么。因此，我们需要显示一些错误作为反馈。

要为每个输入显示验证消息，请添加一个 `ValidationMessage` 组件，并将 `For` 属性设置为一个委托，该委托返回要显示验证消息的字段，如清单 2-51 所示。

```
姓名：

街道：

城市：

结算

清单 2-51
显示验证消息
```

构建并运行 `PizzaPlace` 项目。单击“结算”按钮。你应该会看到如图 2-10 所示的验证错误。Blazor 验证还会添加一些样式，默认情况下，这会在有验证错误的输入框周围添加红色边框。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig10_HTML.jpg](img/469993_3_En_2_Fig10_HTML.jpg)

**图 2-10** 显示验证错误

请注意，如果存在验证错误，“结算”按钮不会调用 `PlaceOrder` 方法。现在输入姓名、街道和城市。你应该会看到验证错误消失。你还会看到出现绿色边框，因为输入现在已有效。

你还可以使用 `ValidationSummary` 组件，该组件将所有验证错误以无序列表的形式一起显示。例如，你可以将 `ValidationSummary` 组件添加到 `DataAnnotationsValidator` 下方，如清单 2-52 所示。这将显示所有验证错误，如图 2-11 所示。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig11_HTML.jpg](img/469993_3_En_2_Fig11_HTML.jpg)

**图 2-11** `ValidationSummary` 的输出

```
清单 2-52
使用 ValidationSummary 组件
```

## 自定义验证反馈

当你在 `InputText` 元素（或其他输入组件之一）中输入值时，Blazor 验证会通过添加某些 CSS 类来向你提供有关值有效性的反馈。让我们看看这是如何实现的。运行 `PizzaPlace` 项目，右键单击其中一个输入框，然后从浏览器的菜单中选择“检查”。

最初，未触碰的输入框将具有 `valid` 类，如清单 2-53 所示（其他类来自清单 2-51 中的 class 属性）。

```
清单 2-53
验证使用 Valid CSS 类
```

当对输入框进行有效更改时，会添加 `modified` 类，如清单 2-54 所示。

```
清单 2-54
验证在更改后添加 Modified 类
```

对于无效输入，你会得到 `invalid` 类，如清单 2-55 所示。

```
清单 2-55
错误输入使用 Invalid CSS 类
```

最后，验证消息获得 `validation-message` CSS 类，如清单 2-56 所示。

```
请提供一个名称
清单 2-56
验证消息使用 validation-message 类
```

开箱即用，Blazor 使用以下 CSS 样式进行验证，如清单 2-57 所示。你可以在 `wwwroot/css/app.css` 中找到这些 CSS 规则。简而言之，如果输入框有有效修改，则为其添加绿色轮廓；如果输入值无效，则添加红色轮廓。

```
.valid.modified:not([type=checkbox]) {
    outline: 1px solid #26b050;
}
.invalid {
    outline: 1px solid red;
}
.validation-message {
    color: red;
}
清单 2-57
Blazor 内置的 CSS 验证规则
```

因此，如果你想自定义反馈的外观，可以自定义这些 CSS 规则。例如，你可以使用清单 2-58 中的以下 CSS 将其添加到 `wwwroot/css/app.css` 中，使验证看起来像图 2-12 所示。

![../images/469993_3_En_2_Chapter/469993_3_En_2_Fig12_HTML.jpg](img/469993_3_En_2_Fig12_HTML.jpg)

**图 2-12** 自定义验证反馈

```
.valid.modified:not([type=checkbox]) {
    border-left: 5px solid #42A948; /* 绿色 */
}
.invalid {
    border-right: 5px solid #a94442; /* 红色 */
}
.validation-message {
    color: #a94442;
}
清单 2-58
一些用于更改验证反馈的自定义 CSS 规则
```

## 总结

在本章中，我们学习了 Blazor 中的数据绑定。我们从单向数据绑定开始，可以使用 `@SomeProperty` 语法将属性或字段的值嵌入到 UI 中。然后我们学习了事件绑定，使用 `on<event>="@SomeMethod"` 语法将元素的事件绑定到方法。Blazor 还支持双向数据绑定，我们可以使用 `@bind="SomeProperty"` 语法用属性的值更新 UI，反之亦然。最后，我们研究了验证，可以使用标准的 .NET 验证技术。