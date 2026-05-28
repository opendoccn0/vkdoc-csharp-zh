# 使用 MOQ 实现存根和模拟

怎样才能少费功夫实现存根和模拟呢？其他人也问过同样的问题，其中有些人构建了能够实现这一点的库。这些库通常被称为`隔离框架`。隔离框架允许你快速为类和接口生成存根和模拟，只需实现测试所需的方法，并验证被测系统是否以特定参数调用了方法以及调用了多少次。这里，我们将介绍`MOQ`，它是当前测试社区中最流行的库之一。本文将涵盖`MOQ`的许多特性，如果你希望了解更多，可以访问[`https://documentation.help/Moq`](https://documentation.help/Moq)。

首先，将`MOQ` NuGet 包添加到测试项目。然后复制`UseWeatherServices`方法并将其重命名为`UseWeatherServicesMOQ`。按照代码清单 8-45 修改其实现。首先，我们创建`forecasts`数据，这是我们希望`IWeatherService`返回的数据。接着，创建`Mock<IWeatherService>`的实例，这是`MOQ`中的一个类。此类允许我们`Setup`接口中的方法，并`Returns`某个结果。提供存根实现就这么简单。但`MOQ`还能更进一步，例如，让方法根据参数返回不同的结果。

然后，配置 bUnit 的依赖注入，注入一个单例实例，传入`stub.Object`，它是一个实现了`IWeatherService`接口的实例。无需自己构建类来创建存根。

我们的`FetchData`组件还需要一个日志记录器，但这里我们不关心组件与日志记录器之间的交互，因此再创建另一个存根。测试的其余部分保持不变。

```
[Fact]
public void UseWeatherServiceMOQ()
{
    const int nrOfForecasts = 5;
    var forecasts = Enumerable.Repeat(new WeatherForecast(), nrOfForecasts);
    Mock stub = new Mock();
    stub.Setup(s => s.GetForecasts())
        .Returns(new ValueTask>(forecasts));
    Services.AddSingleton(stub.Object);
    Mock loggerStub = new Mock();
    Services.AddSingleton(loggerStub.Object);
    var cut = RenderComponent();
    var rows = cut.FindAll("tbody tr");
    rows.Count.Should().Be(nrOfForecasts);
}
```

代码清单 8-45 使用 MOQ 实现存根

运行测试，它应该通过。

现在实现一个模拟，验证`FetchData`组件是否会调用日志记录器。复制`UseProperLogging`方法，命名为`UseProperLoggingMOQ`，如代码清单 8-46 所示。这里应重点关注`Verify`方法。我们验证`Log`方法是否被调用，并且可以指定调用次数。你可以选择`Never`、`Once`、`AtLeast`、`AtMost`、`Exactly`等多种选项。`Log`方法接受多个参数，其工作方式有些特殊。第一个参数的类型是`LogLevel`，我们检查是否使用了`LogLevel.Information`值，方法如下：

```
It.Is(l => l == LogLevel.Information)
```

每个参数都通过参数值检查来表示。你也可以用`It.IsAny<T>`忽略参数的值，同时指定参数的类型。这种类型的参数参数用于消除重载歧义。其他参数也以类似方式工作，包括泛型参数。例如，如果参数类型为`List<T>`且你不知道`T`，则使用`It.Is<List<It.IsAnyType>>`。因为`ILogger`的具体实现细节，这里我们需要这样做。

```
[Fact]
public void UseProperLoggingMOQ()
{
    const int nrOfForecasts = 5;
    var forecasts = Enumerable.Repeat(new WeatherForecast(), nrOfForecasts);
    Mock stub = new Mock();
    stub.Setup(s => s.GetForecasts())
        .Returns(new ValueTask>(forecasts));
    Services.AddSingleton(stub.Object);
    Mock loggerMock = new Mock();
    Services.AddSingleton(loggerMock.Object);
    var cut = RenderComponent();
    loggerMock.Verify(
        l => l.Log(
            It.Is(l => l == LogLevel.Information),
            It.IsAny(),
            It.Is(
(current, t) => current.ToString()!.Contains("Fetching forecasts")),
It.IsAny(),
It.Is>(
(v, t) => true))
, Times.Once);
}
```

代码清单 8-46 使用 MOQ 实现模拟

运行测试，应该通过。

## 在 Razor 中编写 bUnit 测试

当你使用 bUnit 构建单元测试时，由于生成的大量标记，有时测试会变得很长。此外，`MarkupMatches`方法接受字符串，如果你的标记使用了 HTML 属性，需要用 `\` 转义引号。对于这类测试，我们也可以使用 razor 来编写测试。用 razor 编写单元测试需要两件事：项目需要引用 razor SDK，即测试项目应将 SDK 类型设置为 razor：

```
```

其次，应向测试项目添加一个`_Imports.razor`文件以便于引用，如代码清单 8-47 所示。

```
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.JSInterop
@using Microsoft.Extensions.DependencyInjection
@using AngleSharp.Dom
@using Bunit
@using Bunit.TestDoubles
@using Xunit
```

代码清单 8-47 测试项目的`_Imports.razor`文件

我建议也将项目的命名空间添加到这里。

### 第一个 Razor 测试

在测试项目中，添加一个名为`RCounterShould`的新 razor 组件，如代码清单 8-48 所示。这里，我会给 razor 单元测试加上`R`前缀，以避免与我们另一个`CounterShould`测试类产生名称冲突。我们将让测试继承自`TestContext`，就像用 C# 编写的测试类一样。然后添加一个`@code`节，在其中放入 xUnit 测试方法。因为是 razor 文件，我们可以在`Render`方法内部使用 razor 编写测试标记。在`MarkupMatches`方法内部，同样可以使用纯 razor 编写标记。这使得编写此类测试更简单、更舒服。

```
@inherits Bunit.TestContext
@code {
    [Fact]
    public void RenderCorrectlyWithInitialZero()
    {
        var cut = Render(@);
        cut.Find("p")
            .MarkupMatches(@Current count: 0);
    }
    [Fact]
    public void IncrementCounterWhenButtonIsClicked()
    {
        var cut = RenderComponent();
        cut.Find(cssSelector: "button")
            .Click();
        cut.Find(cssSelector: "p")
            .MarkupMatches(@"Current count: 1");
    }
}
```

代码清单 8-48 用 Razor 编写简单的单元测试

### 如何传递参数？

添加一个名为 `RTwoWayCounterShould` 的新组件，如代码清单 8-49 所示。因为我们可以使用纯 razor 渲染组件，所以可以在 razor 语法内部传递参数，如第一个测试方法所示！第二个测试方法演示了如何测试双向数据绑定，同样使用了熟悉的 razor 语法。

```
@inherits Bunit.TestContext
@code {
    [Fact]
    public void IncrementCounterWhenButtonIsClicked()
    {
        var cut = Render(@);
        cut.Find("button").Click();
        cut.Find("p")
            .MarkupMatches(@Current count: 3
);
    }
    [Fact]
    public void TriggerChangedEventForCurrentCounter2()
    {
        int currentCount = 1;
        var cut = Render(@
);
        cut.Find(cssSelector: "button")
            .Click();
        currentCount.Should().Be(3);
    }
}
```

代码清单 8-49 在 Razor 测试中传递参数

我们来看一个使用 `ChildContent` 的例子。

在测试项目中添加一个名为 `RAlertShould` 的新 Razor 组件，如清单 8-50 所示。`Alert` 组件使用了 `ChildContent`，我们可以通过将子内容嵌套在 `Alert` 标记中来实现传递。为了验证组件是否按预期渲染，我们可以在 `MarkupMatches` 方法中使用简单的 HTML 标记。

```
@inherits Bunit.TestContext
@code {
[Fact]
public void RenderSimpleChildContent()
{
var cut = Render(
@<Alert>
Hello world!
</Alert>
);
cut.MarkupMatches(
@<Alert>
Hello world!
</Alert>
);
}
}
```

清单 8-50 测试带有 `ChildContent` 的组件

再添加另一个 Razor 组件，命名为 `RTemplatedListShould`，来自清单 8-51。同样，我们要验证当 items 为 `null` 时，组件是否显示加载中的 `RenderFragment`。传递 `RenderFragment` 同样通过 Razor 实现。

```
@inherits Bunit.TestContext
@code {
[Fact]
public void RenderLoadingTemplateWhenItemsIsNull()
{
RenderFragment loading =
@<p>Loading...</p>;
Func<ValueTask<IEnumerable<string>?>> loader =
() => new ValueTask<IEnumerable<string>?>(result: null);
var cut = Render(
@<RTemplatedList Items="@null" ItemTemplate="ctx => @ctx" Loader="loader">
Loading...
</RTemplatedList>
);
cut.Find("div.loader")
.MarkupMatches(loading);
}
}
```

清单 8-51 针对模板化组件的 Razor 测试

#### 处理异步重新渲染

当构建一个重写了 `OnInitializedAsync` 或 `OnParametersSetAsync` 的组件时，该组件至少会渲染自身两次：第一次是在组件创建时，第二次是在 `OnInitializedAsync` 完成之后，以及在每次 `OnParametersSetAsync` 完成之后。在 bUnit 测试中，这可能会给你带来问题。我们来看一个例子。

将清单 8-52 中的以下单元测试添加到 `RTemplatedListShould` 类中。在这个测试中，我们使用 `TaskCompletionSource<T>` 类让加载器真正异步。该类的实例拥有一个 `Task<T>`，它会通过调用 `SetResult` 方法继续执行。在此之前，这个 `Task` 会阻塞任何等待者。这让我们可以先渲染组件，看到加载时的 UI，然后通过调用 `SetResult` 使 `Task` 完成，再验证 items 是否被渲染出来。

```
[Fact]
public void RenderItemsAftersItemsLoadedAsyncCorrectly()
{
const int count = 5;
var tcs = new TaskCompletionSource<IEnumerable<string>?>();
Func<ValueTask<IEnumerable<string>?>> loader =
() => new ValueTask<IEnumerable<string>?>>(tcs.Task);
var cut = Render(
@<RTemplatedList Items="@null" ItemTemplate="ctx => @ctx" Loader="loader">
Loading...
</RTemplatedList>
);
cut.Find("div.loader")
.MarkupMatches(@<p>Loading...</p>);
// 完成加载器任务，
// 这应导致组件异步重新渲染
tcs.SetResult(Enumerable.Repeat("A", count));
var ps = cut.FindAll("p");
ps.Should().NotBeEmpty();
foreach (var p in ps)
{
p.MarkupMatches(@<p>A</p>);
}
}
```

清单 8-52 测试异步重新渲染

运行测试。它会失败！为什么？因为我们的组件会在另一个线程上渲染 UI，而测试会在渲染完成之前就检查 UI。因此我们需要稍等片刻，直到 UI 渲染完成。我们该怎么做？在调用 `SetResult` 之后添加这行代码，完整方法见清单 8-53。

```
cut.WaitForState(() => cut.FindAll("p").Any());
```

`WaitForState` 方法会一直等待，直到条件返回 `true`。我们知道 UI 会渲染出一组段落，所以我们一直等到看到它们为止。`WaitForState` 还有一个参数（此处未显示）用于设置超时时间，默认值为 1 秒。如果在超时时间内 `cut` 没有满足条件，测试将失败并抛出 `WaitForFailedException`。

```
[Fact]
public void RenderItemsAftersItemsLoadedAsyncCorrectly()
{
const int count = 5;
var tcs = new TaskCompletionSource<IEnumerable<string>?>();
Func<ValueTask<IEnumerable<string>?>> loader =
() => new ValueTask<IEnumerable<string>?>>(tcs.Task);
var cut = Render(
@<RTemplatedList Items="@null" ItemTemplate="ctx => @ctx" Loader="loader">
Loading...
</RTemplatedList>
);
cut.Find("div.loader")
.MarkupMatches(@<p>Loading...</p>);
// 完成加载器任务，
// 这应导致组件异步重新渲染
tcs.SetResult(Enumerable.Repeat("A", count));
// 等待渲染完成
cut.WaitForState(() => cut.FindAll("p").Any());
var ps = cut.FindAll("p");
ps.Should().NotBeEmpty();
foreach (var p in ps)
{
p.MarkupMatches(@<p>A</p>);
}
}
```

清单 8-53 测试异步重新渲染

#### 配置语义比较

# 语义比较

bUnit 测试库使用 `AngleSharp Diffing 库` 在 `MarkupMatches` 方法中将生成的标记与预期标记进行比较。你可以在 GitHub 上找到 AngleSharp：[`https://github.com/AngleSharp/AngleSharp.Diffing`](https://github.com/AngleSharp/AngleSharp.Diffing)。为了使测试更健壮，你可以配置语义比较的工作方式；例如，我们可以让它忽略某些 HTML 属性和元素。

## 为什么需要语义比较？

使用字符串比较标记对于标记中的微小变化过于敏感。例如，格式化代码可能会添加一些空白字符，而由于字符串比较会逐个字符比较，原本正常的测试会突然失败。还有许多无害的更改也会破坏测试，例如改变属性的顺序、重新排列 `class` 属性中的类名、或者添加注释。语义比较会忽略所有这些变化，从而使得测试不会因为一个简单的改动而失败。

## 自定义语义比较

还记得我们之前的一个测试吗？在那个测试中，我们让 `MarkupMatches` 方法忽略某个属性（清单 8-16）。`AngleSharp Diffing` 库允许我们使用特殊的属性来忽略某些元素和属性；例如，`<div style:ignore>` 会忽略 `style` 属性的内容。我们还可以让它忽略某些 HTML 元素；例如，将清单 8-54 中的测试添加到 `AlertShould` 类中。

```csharp
[Fact]
public void RenderCorrectly()
{
    var cut = RenderComponent<Alert>(parameters =>
        parameters.AddChildContent("Hello world!"));
    cut.MarkupMatches(@"
<div>
    <span diff:ignore>
        Hello world!
    </span>
</div>");
}
```

清单 8-54  通过语义比较忽略元素

我们也可以用 Razor 测试做同样的事情，例如清单 8-55，该测试应添加到 `RAlertShould` Razor 文件中。

```csharp
[Fact]
public void RenderCorrectly()
{
    var cut = Render(
        @<Alert>
            Hello world!
        </Alert>
    );
    cut.MarkupMatches(
        @<Alert diff:ignoreElement>
            Hello world!
        </Alert>);
}
```

清单 8-55  通过 Razor 测试忽略元素

默认情况下，语义比较会忽略空白字符，但在某些情况下，你可能希望验证组件是否确实渲染了某些空白字符。可以通过 `diff:whitespace="preserve"` 来实现。你还可以让语义比较忽略大小写，或者使用正则表达式进行比较。

> **注意**
>
> 正则表达式允许你以简洁的语法测试字符串中的复杂模式。正则表达式发明于 1951 年，我们至今仍在使用它。还有什么发明于半个多世纪前且至今仍在 IT 领域使用？学习正则表达式是一项值得为你的 IT 未来进行的投资！

我们来测试一下清单 8-56 中简单的 `Card` 组件。

```csharp
<Card @Id>
@code {
    [Parameter]
    public int Id { get; set; }
}
```

清单 8-56  一个简单的 `Card` 组件

一个单元测试，用于检查 `id` 属性是否匹配 `card-` 后跟 1 到 4 位数字，并且内容是否匹配 `Card` 后跟 1 到 4 位数字，代码如清单 8-57 所示。我们还希望测试忽略卡片内容的大小写。

```csharp
using Bunit;
using Testing.Client.Pages;
using Xunit;

namespace Testing.ComponentTests
{
    public class CardShould : TestContext
    {
        [Fact]
        public void RenderCorrectlyWithProperId()
        {
            var cut = RenderComponent<Card>();
            cut.MarkupMatches(@"<Card id=""card-\d{1,4}"">Card \d{1,4}</Card>");
        }
    }
}
```

清单 8-57  忽略大小写并使用正则表达式

## 摘要

在本章中，我们了解了单元测试。通过单元测试，你可以验证代码和组件的行为是否符合预期，并且还能测试它们是否持续保持预期行为，从而尽快发现因微小改动而引入的错误。好的单元测试应具备快速、一致、可重复和自动化的特点。我们看到，使用 `bUnit` 后，测试 Blazor 组件变得非常实用，我们可以用 C# 或 Razor 编写测试。而借助 `MOQ`，我们可以快速生成存根和模拟对象，以替换测试中的依赖项。