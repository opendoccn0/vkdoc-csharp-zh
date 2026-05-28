# 你是否曾遇到过某段代码的行为与预期完全不符？

说实话，我会开始怀疑自己的理智，比如“我是不是疯了？”或者你是否用过别人写的、文档糟糕且行为不正常的某个方法？借助单元测试，你可以设置检查机制，来验证某个方法的行为是否符合你的预期。如果不符合，或许你需要和作者沟通，看看怎样更合理。当你有了单元测试，可以将其附在缺陷报告上，让作者轻松复现该缺陷。

我们再来看一个例子。现在，我想验证当传入一个大整数时（而且由于取值范围有限，并非每个整数的平方都能用整数表示），`Square` 方法是否会抛出错误。添加另一个测试方法，如代码清单 [8-7] 所示。这里我们使用最大的 `int` 值来调用 `Square`。结果必然无法放入 `int` 中，因此我们期望它会抛出 `OverflowException`。

```csharp
[Fact]
public void ThrowOverflowForBigNumbers()
{
    // Arrange
    var sut = new Utils();
    // Act & Assert
    Assert.Throws(() =>
    {
        int result = sut.Square(int.MaxValue);
    });
}
```

代码清单 8-7 测试异常情况

但运行测试时，它会失败，如图 [8-12] 所示。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig12_HTML.png](img/469993_3_En_8_Fig12_HTML.png)

图 8-12 理智检查一下？

为什么会失败？我们在 `Square` 方法上设置一个断点。也许我们哪里做错了？在调试器下运行测试。当调试器停止时，查看参数的值：2147483647。这是最大的有符号 `int`。然后逐步执行，直到结果被赋值。它的值是多少？是 1。然而 2147483647*2147483647 不等于 1！所以，到底是怎么回事？原来 C# 的行为与 C++ 和 C 相同。这些编程语言在计算溢出时默认不会抛出异常！它们甚至利用这一特性来创建哈希和加密算法。那么如何修复呢？可以使用 C# 的 `checked` 关键字来开启溢出检查，如代码清单 [8-8] 所示。

```csharp
namespace Testing.Shared
{
    public class Utils
    {
        public int Square(int i)
        {
            checked
            {
                return i * i;
            }
        }
    }
}
```

代码清单 8-8 启用溢出检查

再次运行测试。现在它通过了。呼！原来这是正常行为。单元测试非常适合发现这种奇怪的行为，并能让你捕获那些日后导致缺陷的修改。

## 使用 bUnit 编写 C# 测试

我们已经了解了如何为 .NET 类及其方法编写单元测试。这里，我们将探讨如何在 xUnit 之上为 Blazor 组件编写测试。

**注意**：这里编写的所有测试都使用 xUnit，但你也可以使用 NUnit 或 MSTest。所有这些测试框架都遵循相同的原则。你甚至可以混合使用这些框架，这样在迁移到另一个测试框架时，无需重写旧的测试。

### 理解 bUnit？

`bUnit` 是一个用于 Blazor 组件的测试库，由 Egil Hansen 编写，源代码可以在 GitHub 上找到：[`https://github.com/bUnit-dev/bUnit`](https://github.com/bUnit-dev/bUnit)。借助 `bUnit`，你可以轻松地为 Blazor 组件编写单元测试。为什么我们需要为 Blazor 组件编写单元测试？原因与为普通类编写单元测试相同：确保它们按预期工作，并且在某些依赖项更新后仍能继续正常工作。当然，大部分测试应该放在实现业务逻辑的服务类上。例如，你希望确保当用户与 Blazor 组件交互时，该组件会调用服务上的某个方法。利用 `bUnit`，我们可以实现自动化，这样就不需要用户实际点击按钮了！并且我们可以持续运行这些测试，这样在改动几分钟后就能知道何时破坏了某个组件。测试 Blazor 组件的一部分工作是渲染并检查组件的输出。但其功能远不止于此。你可以与组件交互并查看变化、替换依赖项等等。

让我们从 `Counter` 组件开始，如代码清单 [8-9] 所示。这个熟悉的组件显示一个 `currentCount` 字段，初始值为 `0`。因此一个非常简单的单元测试就是检查组件的输出是否符合预期输出。

```csharp
@page "/counter"
Counter

Current count: @currentCount

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
    private int currentCount = 0;
    private void IncrementCount()
    {
        currentCount++;
    }
}
```

代码清单 8-9 Counter 组件

在单元测试项目中添加一个名为 `CounterShould` 的新类。你可以随意命名这个类，但我喜欢使用“组件名或方法名 + Should”的命名惯例。让这个类派生自 `TestContext` 基类，这样你就可以访问 `bUnit` 中所有便捷的方法。随着我们逐步深入，我们会用到这些方法，并且通过从 `TestContext` 派生测试类，这些方法会通过继承变得可用。实现第一个单元测试 `RenderCorrectlyWithInitialZero`，如代码清单 [8-10] 所示。

```csharp
using Bunit;
using Testing.Client.Pages;
using Xunit;

namespace Testing.ComponentTests
{
    public class CounterShould : TestContext
    {
        [Fact]
        public void RenderCorrectlyWithInitialZero()
        {
            var cut = RenderComponent<Counter>();
            Assert.Equal(@"
Counter

Current count: 0

<button class=""btn btn-primary"" @onclick=""IncrementCount"">Click me</button>

", cut.Markup);
        }
    }
}
```

代码清单 8-10 `CounterShould` 类

这里，我们结合使用 xUnit 和 `bUnit`，因此我们的单元测试带有 `[Fact]` 特性。首先进行 Arrange 阶段，通过调用 `RenderComponent<Counter>` 方法来创建*被测组件*（我将其命名为 `cut`，类似于 `sut`）。这会一次性创建并渲染该组件。所以这也完成了 Act 阶段。接下来进行 Assert 阶段，我们要验证组件是否生成了正确的输出。

这个测试会失败。为什么？只需运行测试，然后查看测试输出，如图 [8-13] 所示。再看一下代码清单 [8-10] 中的 `Assert` 语句。这里，我们期望组件的标记与字面字符串匹配。除了空白字符和换行符之外，在一定程度上是匹配的。我们可以去更新字符串使其与真实输出一致，但这对于我们稍后可能对组件做的小改动来说太敏感了。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig13_HTML.jpg](img/469993_3_En_8_Fig13_HTML.jpg)

图 8-13 我们的测试失败了

让我们像代码清单 [8-11] 那样改进测试。现在我们使用 `MarkupMatches` 方法，它会对组件的标记与我们的字符串进行*语义比较*。比较时会忽略空格、换行、注释及其他无关内容，现在测试应该可以通过了！当我们在组件中添加换行或注释（从而改变标记格式）时，测试也不会再失败。

# 使用 bUnit 进行组件测试

我们还可以做得更好，只关注组件的相关部分。我们知道 `Counter` 组件使用 `<p>` 元素来渲染 `currentCount` 变量，但如何访问渲染树中的这一部分呢？bUnit 库提供了一个 `Find` 方法，它接受 *CSS 选择器* 并返回查询结果。在 `ShouldRender` 类中添加另一个测试方法，如代码清单 [8-12] 所示。我们 `Find` `<p>` 元素，然后使用 `MarkupMatches` 方法（它会忽略空白）检查它是否与预期输出匹配。

### 代码清单 8-12 使用 Find 方法

```csharp
[Fact]
public void RenderParagraphCorrectlyWithInitialZero()
{
    var cut = RenderComponent();
    cut.Find(cssSelector: "p")
        .MarkupMatches("Current count: 0");
}
```

运行测试，看是否通过（应该会通过）。如果测试失败会发生什么？

在 `RenderParagraphCorrectlyWithInitialZero` 方法中，把 `0` 替换成 `1`，然后运行测试。它会失败！选中该测试，你应该会看到如图 [8-14] 所示的输出。该输出告诉我们哪里出错了，现在我们可以修改组件（或测试）直到测试通过。修复测试。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig14_HTML.jpg](img/469993_3_En_8_Fig14_HTML.jpg)

图 8-14 我们的 bUnit 测试失败

## 测试组件交互

我们的 `Counter` 组件有一个按钮，当点击按钮时，它应该将 `currentCount` 增加 1 并渲染新值。让我们看看如何通过与 Blazor 组件交互来执行测试，并验证组件是否正确更新。在 `ShouldRender` 类中添加一个新的单元测试，如代码清单 [8-13] 所示。测试中的第二行使用 `Find` 方法获取按钮，然后使用 `Click` 方法触发其上的 `@onclick` 事件。这会产生预期的副作用，下一行我们测试该副作用，看看组件是否以预期值重新渲染。运行测试，应该通过。嘿，这很容易！

### 代码清单 8-13 与 Counter 组件交互

```csharp
[Fact]
public void IncrementCounterWhenButtonIsClicked()
{
    var cut = RenderComponent();
    cut.Find(cssSelector: "button")
        .Click();
    cut.Find(cssSelector: "p")
        .MarkupMatches(@"Current count: 1");
}
```

bUnit 库提供了许多分发方法，可以触发组件上的事件。使用 `Find` 方法获取组件中的元素，然后调用其上的适当分发方法，例如 `Click`。这些分发方法还允许你传递事件参数。我们来看一个示例。

首先在 Blazor 项目中添加一个名为 `MouseTracker` 的新组件，其标记如代码清单 [8-14] 所示。

### 代码清单 8-14 MouseTracker 组件的标记

```razor
@pos
```

该组件有一个 `MouseMove` 事件处理程序，如代码清单 [8-15] 所示。

### 代码清单 8-15 MouseTracker 组件的代码

```csharp
using Microsoft.AspNetCore.Components.Web;
namespace Testing.Client.Pages
{
    public partial class MouseTracker
    {
        private string pos = "";
        private void MouseMove(MouseEventArgs e)
            => pos = $"Mouse at {e.ClientX}x{e.ClientY}";
    }
}
```

在单元测试项目中，添加一个名为 `MouseTrackerShould` 的新类，其中包含一个单元测试，如代码清单 [8-16] 所示。在 bUnit 测试的“准备”阶段，我们创建一个 `MouseEventArgs` 实例，并设置 `ClientX` 和 `ClientY` 的值。然后使用 `TestContext` 的 `RenderComponent` 方法创建 `MouseTracker` 组件的实例。接着，我们从组件中 `Find` 出 `div`，并将其存储在 `theDiv` 引用中。

现在，通过触发 `MouseMove` 事件并传入之前创建的 `MouseMoveEventArgs` 实例，执行测试的“操作”阶段。这会使组件重新渲染，因此我们进入“断言”阶段，使用 `MarkupMatches` 方法检查 `theDiv` 是否包含预期内容。注意我们再次使用了语义比较，这里还可以通过 `style:ignore` 属性让比较时忽略 `style` 属性。本章后面会更详细地讨论这一点。

### 代码清单 8-16 MouseTrackerShould 单元测试

```csharp
using Bunit;
using Microsoft.AspNetCore.Components.Web;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Testing.Client.Pages;
using Xunit;
namespace Testing.ComponentTests
{
    public class MouseTrackerShould : TestContext
    {
        [Fact]
        public void ShowCorrectMousePosition()
        {
            var eventArgs = new MouseEventArgs()
            {
                ClientX = 100,
                ClientY = 200
            };
            var cut = RenderComponent<MouseTracker>();
            var theDiv = cut.Find(cssSelector: "div");
            theDiv.MouseMove(eventArgs);
            theDiv.MarkupMatches($"Mouse at {eventArgs.ClientX}x{eventArgs.ClientY}");
        }
    }
}
```

运行测试，应该通过。

## 向组件传递参数

借助数据绑定，我们可以将参数从父组件传递给子组件。如何使用 bUnit 传递参数？首先复制 Blazor 项目中的 `Counter` 组件，将其重命名为 `TwoWayCounter`，并按代码清单 [8-17] 修改它。这个 `TwoWayCounter` 组件包含多个参数，包括 `CurrentCount` 和 `Increment`。

# Counter组件与双向数据绑定测试

## 代码清单 8-17 TwoWayCounter组件

```csharp
Counter
Current count: @CurrentCount
Click me
@code {
private int currentCount = 0;
[Parameter]
public int CurrentCount
{
get => currentCount;
set
{
if (value != currentCount)
{
currentCount = value;
CurrentCountChanged.InvokeAsync(currentCount);
}
}
}
private int increment = 1;
[Parameter]
public int Increment {
get => increment;
set
{
if( value != increment)
{
increment = value;
IncrementChanged.InvokeAsync(increment);
}
}
}
[Parameter]
public EventCallback CurrentCountChanged { get; set; }
[Parameter]
public EventCallback IncrementChanged { get; set; }
private void IncrementCount()
{
CurrentCount+=Increment;
}
}
```

在测试项目中添加另一个单元测试类 `TwoWayCounterShould`，并添加第一个 bUnit 测试，如代码清单 8-18 所示。我们希望向该组件传递两个参数，可以通过使用 `RenderComponent` 方法的重载来实现，如代码清单 8-18 所示。该重载接受一个委托，其 `parameters` 参数的类型为 `ComponentParameterCollectionBuilder<TComponent>`。这个类有一个 `Add` 方法，接受两个参数：一个表达式，用于传递参数名称；以及参数的值。

### 清单 8-18 `TwoWayCounterShould` 测试类

```csharp
using Bunit;
using Testing.Client.Pages;
using Xunit;

namespace Testing.ComponentTests
{
    public class TwoWayCounterShould : TestContext
    {
        [Fact]
        public void IncrementCounterWhenClicked()
        {
            var cut = RenderComponent<TwoWayCounter>(
                parameters =>
                    parameters.Add(counter => counter.CurrentCount, 0)
                              .Add(counter => counter.Increment, 1)
            );
            cut.Find("button").Click();
            cut.Find("p")
               .MarkupMatches("Current count: 1");
        }
    }
}
```

这种向组件传递参数的方式非常方便，因为我们可以使用 `IntelliSense` 来选择参数名。还有其他传递参数的方式，如清单 8-19 所示。这里我们使用 xUnit 的 `Theory` 向组件传递不同的参数，每个参数都作为 `ValueTuple` 传递，其中包含每个参数的名称和值（这就是为什么它们被包裹在一对括号中）。

不过，我个人不太喜欢这种方式，因为现在参数名称是以 `string` 形式传递的。编译器不会检查字符串的内容是否为实际的参数名。如果你犯了错误（或者后来决定重命名参数），会发生什么？编译器不会报错，你会得到一个失败的测试，并显示以下消息：

```
Message:
System.InvalidOperationException : Object of type 'Testing.Client.Pages.TwoWayCounter' does not have a property matching the name 'CurrentCuont'.
```

在代码中使用包含类名、属性名和其他代码结构的硬编码字符串是一种反模式，我称之为“基于字符串的编程”，应当避免。

### 清单 8-19 使用 `Theory` 测试不同情况

```csharp
[Theory]
[InlineData(3)]
[InlineData(-3)]
public void IncrementCounterWithIncrementWhenClicked(int increment)
{
    var cut = RenderComponent<TwoWayCounter>(
        ("CurrentCount", 0),
        ("Increment", increment)
    );
    cut.Find("button").Click();
    cut.Find("p")
       .MarkupMatches($"Current count: {increment}");
}
```

当然，借助现代 C#，我们可以解决这个问题，同时仍然使用这种风格，如清单 8-20 所示。这里我们使用 `nameof` 运算符，它接受属性的名称并返回该属性的字符串表示形式。你也可以对类、方法等其他成员使用 `nameof`。

### 清单 8-20 使用 `nameof` 传递属性名称

```csharp
[Theory]
[InlineData(3)]
[InlineData(-3)]
public void IncrementCounterWithIncrementWhenClickedWithNameOf(
    int increment)
{
    var cut = RenderComponent<TwoWayCounter>(
        (nameof(TwoWayCounter.CurrentCount), 0),
        (nameof(TwoWayCounter.Increment), increment)
    );
    cut.Find("button").Click();
    cut.Find("p")
       .MarkupMatches($"Current count: {increment}");
}
```

## 测试双向数据绑定和事件

我们的 `TwoWayCounter` 具有实现双向数据绑定的参数。让我们检查这个组件是否正确实现了这一点。我们可以使用与之前相同的技术，向 `CurrentCountChanged` 和 `IncrementChanged` 参数传递处理程序。但在开始之前，请将 `FluentAssertions` 包添加到你的测试项目中。`FluentAssertions` 允许你以更可读、更简洁的方式编写断言语句，我们将在本文中使用它（尽管这不是必须的）。你可以在 [`https://fluentassertions.com`](https://fluentassertions.com) 上了解更多关于流畅断言的信息。

看看清单 8-21 中的 bUnit 测试。我们添加了四个参数，其中两个是 `EventCallback<int>` 类型。我们使用委托为 `EventCallback<int>` 赋值，该委托递增一个局部变量。这样，我们就可以统计 `CurrentCountChanged` 和 `IncrementChanged` 事件回调被调用的次数。

> **注意**
> 你也可以使用这种技术来测试普通的委托，如 `Action` 和 `Func`。

点击按钮后，我们期望 `CurrentCountChanged` 被调用，并使用 `FluentAssertions Should().Be(1)` 方法调用进行测试。但我们也想测试 `Increment` 属性的更改处理程序，可以通过 `cut.Instance` 属性访问组件并直接给 `Increment` 赋新值来实现。如果你的编译器对此语句发出警告，这是正常的，因为通常不允许直接从代码访问组件的参数。

## 测试双向更改处理程序

```csharp
[Fact]
public void TriggerChangedEventForCurrentCounter()
{
    int nrOfCurrentCountChanged = 0;
    int nrOfIncrementChanged = 0;
    var cut = RenderComponent<TwoWayCounter>(parameters =>
        parameters.Add(counter => counter.CurrentCount, 0)
                  .Add(counter => counter.Increment, 1)
                  .Add(counter => counter.CurrentCountChanged,
                      () => nrOfCurrentCountChanged++)
                  .Add(counter => counter.IncrementChanged,
                      () => nrOfIncrementChanged++)
    );
    cut.Find("button").Click();
    cut.Instance.Increment = 2;
    nrOfCurrentCountChanged.Should().Be(1);
    nrOfIncrementChanged.Should().Be(1);
}
```

你也可以在组件首次渲染后更改参数值。参见清单 8-22 中的示例，我们使用 `SetParametersAndRender` 方法修改 `Increment` 参数的值。

```csharp
[Fact]
public void TriggerChangedEventForCurrentCounter2()
{
    int nrOfIncrementChanged = 0;
    var cut = RenderComponent<TwoWayCounter>(parameters =>
        parameters.Add(counter => counter.CurrentCount, 0)
                  .Add(counter => counter.Increment, 1)
                  .Add(counter => counter.IncrementChanged,
                      () => nrOfIncrementChanged++)
    );
    cut.SetParametersAndRender(parameters =>
        parameters.Add(counter => counter.Increment, 2));
    nrOfIncrementChanged.Should().Be(1);
}
```

## 修改参数的值

## 测试使用 `RenderFragment` 的组件

那么使用 `RenderFragment`（如 `ChildContent` 和模板化组件）的组件呢？`RenderFragment` 是一种特殊的 Blazor 类型，因此需要特别处理。首先在你的 Blazor 项目中添加一个 `Alert` 组件，如清单 8-23 所示。

```razor
@ChildContent

@code {
    [Parameter]
    public RenderFragment ChildContent { get; set; } = default!;
}
```

现在将清单 8-24 中的 `AlertShould` 类添加到你的测试项目中。如你所见，`ChildContent` 只是另一个参数，但附带了一些便捷方法，使其易于添加。

```csharp
using Bunit;
using Testing.Client.Pages;
using Xunit;

namespace Testing.ComponentTests
{
    public class AlertShould : TestContext
    {
        [Fact]
        public void RenderSimpleChildContent()
        {
            var cut = RenderComponent<Alert>(parameters =>
                parameters.AddChildContent("Hello world!"));
            cut.MarkupMatches(@"

<div>Hello world!</div>

");
        }
    }
}
```

如果 `Alert` 组件有额外的参数，我们可以像清单 8-18 那样传递它们。

在清单 8-24 中，我们传递了一些简单的 HTML 作为 `ChildContent`，但我们可以做更复杂的事情。例如，在清单 8-25 中，我们将 `Counter` 作为 `ChildContent` 传递。

```csharp
[Fact]
public void RenderCounterAsChildContent()
{
    var cut = RenderComponent<Alert>(parameters =>
        parameters.AddChildContent<Counter>());
    var p = cut.Find("p");
    p.MarkupMatches("Current count: 0");
}
```

我们甚至可以给 `ChildContent` 传递参数，例如在清单 8-26 中使用 `TwoWayCounter` 时。

```csharp
[Fact]
public void RenderTwoWayCounterWithParametersAsChildContent()
{
    var cut = RenderComponent(parameters =>
        parameters.AddChildContent(parameters =>
            parameters.Add(counter => counter.CurrentCount, 3)));
    var p = cut.Find("p");
    p.MarkupMatches("Current count: 3");
}
```

你甚至可以多次调用 `AddChildContent` 来添加多个片段。清单 8-27 演示了这一点，我们同时添加了一个 HTML 字符串和一个 `Counter`。另请注意，此处使用了 `const string`，这样我们就不需要在 `AddChildContent` 和 `MarkupMatches` 方法中同步内容（*不要重复自己原则*（DRY））。

```csharp
[Fact]
public void RenderTitleAndCounterAsChildContent()
{
    const string header = "This is a counter";
    var cut = RenderComponent(parameters =>
        parameters.AddChildContent(header)
            .AddChildContent());
    var h1 = cut.Find("h1");
    h1.MarkupMatches(header);
    var p = cut.Find("p");
    p.MarkupMatches("Current count: 0");
}
```

那么模板化组件呢？首先添加（或从本书附带的代码下载中复制）清单 8-28 和 8-29 中的模板化组件（标记和代码）。该模板化组件使用了两个 `RenderFragment` 和一个 `RenderFragment<TItem>`。它还有一个参数用于传递 `Loader`，这是一个获取此组件项的函数。首先，我们将查看 `RenderFragment`，然后是 `RenderFragment<TItem>`。

```markdown
```csharp
using Microsoft.AspNetCore.Components;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;

namespace Testing.Client.Pages
{
    public partial class TemplatedList
    {
        IEnumerable? items;

        [Parameter]
        public Func<Task<IEnumerable?>>? Loader { get; set; }

        [Parameter]
        public RenderFragment LoadingContent { get; set; } = default!;

        [Parameter]
        public RenderFragment? EmptyContent { get; set; } = default!;

        [Parameter]
        public RenderFragment ItemContent { get; set; } = default!;

        [Parameter]
        public string ListGroupClass { get; set; } = string.Empty;

        protected override async Task OnParametersSetAsync()
        {
            if (Loader is not null)
            {
                items = await Loader();
            }
        }
    }
}
```

清单 8-29

`TemplatedList` 组件的代码

```razor
@typeparam TItem

@if (items is null)
{
    @LoadingContent
}
else if (items.Count() == 0)
{
    @EmptyContent
}
else
{
    <ul class="@ListGroupClass">
        @foreach (var item in items)
        {
            <li>
                @ItemContent(item)
            </li>
        }
    </ul>
}
```

清单 8-28

`TemplatedList` 组件的标记

现在，从清单 8-30 中将 `TemplatedListShould` 类添加到你的测试项目中。这里我们添加两个参数：一个用于 `Loader` 参数，另一个用于 `LoadingContent` 模板。如你所见，我们可以像普通参数一样使用相同的 `Add` 方法。

```csharp
using Bunit;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Testing.Client.Pages;
using Xunit;

namespace Testing.ComponentTests
{
    public class TemplatedListShould : TestContext
    {
        [Fact]
        public void RenderLoadingTemplateWhenItemsIsNull()
        {
            const string loading = "Loading...";
            Func<ValueTask<IEnumerable<string?>>>? loader =
                () => new ValueTask<IEnumerable<string?>>(result: null);

            var cut = RenderComponent<TemplatedList<string>>(
                parameters =>
                    parameters.Add(tl => tl.Loader, loader)
                        .Add(tl => tl.LoadingContent, loading)
            );

            cut.Find("div.loader")
                .MarkupMatches(loading);
        }
    }
}
```

清单 8-30

在测试中使用 `RenderFragment`

但是，使用更复杂的 `RenderFragment<TItem>` 的 `ItemContent` 参数呢？按清单 8-31 添加一个新的单元测试。这里我们将使用加载器 `Func<ValueTask<IEnumerable<string>>>` 传递五个字符串。请注意使用了 `Enumerable.Repeat` 方法来创建元素集合。我们将 `loader` 作为参数传递给 `TemplatedList<string>` 组件，同时也传递 `ItemContent`，它是一个 `RenderFragment<string>`。由于这需要接收一个参数，我们使用一个 `Func<string, string>` 委托，它会返回一个 `RenderFragment<string>`（因为 `Add` 方法会处理这一点）。

现在我们要检查它是否对集合中的每一项（五个 “A” 字符串）都使用了 `ItemContent`。有一个 `FindAll` 方法接受 CSS 选择器，它会返回所有匹配该选择器的元素。这里的 `ItemContent` `RenderFragment` 使用了 `p`，所以我们用 `p` 作为 CSS 选择器。首先，检查段落数量是否与项数量匹配，然后遍历每一个段落，检查其标记是否与预期输出匹配。

```csharp
[Fact]
public void RenderItemsCorrectly()
{
    const int count = 5;
    Func<ValueTask<IEnumerable<string>>> loader =
        () => new ValueTask<IEnumerable<string>>(
            Enumerable.Repeat("A", count));

    var cut = RenderComponent<TemplatedList<string>>(
        parameters =>
            parameters.Add(tl => tl.Loader, loader)
                .Add(tl => tl.ItemContent,
                    (context) => $"<p>{context}</p>"));

    var ps = cut.FindAll("p");
    ps.Should().NotBeEmpty();

    foreach (var p in ps)
    {
        p.MarkupMatches("A");
    }
}
```

清单 8-31

传递 `RenderFragment`

运行这个测试；它通常应该能通过。如果没能通过，我们将在“处理异步重渲染”一节中讨论这个问题，请继续阅读。

最后一个例子。让我们使用另一个组件作为 `ItemContent`，并将上下文作为参数传递。从清单 8-32 添加一个名为 `ListItem` 的新组件（它直接复制自清单 8-31 中的 `ItemContent`）。

```razor
@Item

@code {
    [Parameter]
    public string Item { get; set; } = default!;
}
```

清单 8-32

`ListItem` 组件
```

现在复制并粘贴 `RenderItemsCorrectly` 方法，并按清单 8-33 重命名。这个清单中唯一需要修改的其他部分是我们传递 `ItemContent` 参数的地方。如果你想使用一个组件作为 `RenderFragment<TItem>` 传递，你需要使用 `Add<ComponentType, TItem>` 重载，其中第一个泛型参数是要使用的组件类型，第二个是 `RenderFragment<TItem>` 的泛型参数类型。因此在当前这个具体场景中，`ComponentType` 是 `ListItem`，`TItem` 是 `string`（因为我们向 `TemplatedList` 传递了一个 `IEnumerable<string>`）。

```csharp
[Fact]
public void RenderItemsWithListItemCorrectly()
{
    const int count = 5;
    Func<ValueTask<IEnumerable<string>>>? loader =
        () => new ValueTask<IEnumerable<string>>(
            Enumerable.Repeat("A", count));

    var cut = RenderComponent<TemplatedList<string>>(
        parameters =>
            parameters.Add(tl => tl.Loader, loader)
                /*component*//*TItem*/
                .Add<ListItem, string>(tl => tl.ItemContent,
                    context => itemParams
                        => itemParams.Add(p => p.Item, context)
                ));

    var ps = cut.FindAll("p");
    ps.Should().NotBeEmpty();

    foreach (var p in ps)
    {
        p.MarkupMatches("A");
    }
}
```

清单 8-33

将组件作为 `RenderFragment` 传递

这个 `Add<ListItem, string>` 重载接受两个表达式：第一个用于指定要设置的参数（`ItemContent`），第二个表达式需要更深入的解释。让我们看看这段有点难以阅读的代码：

```
Add(
    tl => tl.ItemContent,
    context => itemParams
        => itemParams.Add(p => p.Item, context)
));
```

## 使用级联参数

有些组件会使用一个或多个级联参数，因此要测试这些组件，我们需要为级联参数传递一个值。首先，复制一份 `Counter` 组件，并将其重命名为 `CounterWithCV`。然后按照清单 8-34 所示，添加一个 `Increment` 级联参数。

```razor
@page "/counter"
<h1>Counter</h1>
<p>Current count: @currentCount</p>
<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>
@code {
    [CascadingParameter]
    public int Increment { get; set; }
    private int currentCount = 0;
    private void IncrementCount()
    {
        currentCount += Increment;
    }
}
```

清单 8-34
`CounterWithVC` 组件

新建一个名为 `CounterWithCVShould` 的测试类，并按照清单 8-35 实现测试。可以看到，由于级联属性是通过其类型来识别的，你只需要传递值即可。

```csharp
using Bunit;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Testing.Client.Pages;
using Xunit;
namespace Testing.ComponentTests
{
    public class CounterWithVCShould : TestContext
    {
        [Fact]
        public void ShouldUseCascadingIncrement()
        {
            var cut = RenderComponent<CounterWithCV>(parameters =>
                parameters.AddCascadingValue(3));
            cut.Find(cssSelector: "button")
                .Click();
            cut.Find(cssSelector: "p")
                .MarkupMatches(@"Current count: 3");
        }
    }
}
```

清单 8-35
测试带有级联参数的组件

你也可以使用带名称的级联值，请尝试以下步骤：首先，按照清单 8-36 为 `Increment` 级联参数命名，然后按照清单 8-37 更新测试。

```csharp
var cut = RenderComponent<CounterWithCV>(parameters =>
    parameters.AddCascadingValue("Increment", 3));
```

清单 8-37
传递带名称的级联参数

```csharp
[CascadingParameter(Name = "Increment")]
public int Increment { get; set; }
```

清单 8-36
使用带名称的级联参数

## 使用 MOQ 创建假实现

我们已经了解，组件应当专注于做好一件事（单一职责原则），并且应该使用服务来实现逻辑，例如通过 REST 获取数据或实现业务逻辑。我们通过依赖注入将这些服务传递给组件。这里，我们将探讨如何使用 `bUnit` 向组件传递依赖，以及如何用假实现替换真实服务，以便更好地驱动单元测试。

### 使用 bUnit 注入依赖

我们先来回顾一下清单 8-38 中的 `FetchData` 组件。该组件有一个依赖项，即 `IWeatherService`。

## Blazor 组件与依赖注入

```razor
@page "/fetchdata"
@using Testing.Shared
@inject IWeatherService WeatherService
<h1>Weather forecast</h1>
<p>This component demonstrates fetching data from the server.</p>
@if (forecasts == null)
{
    <p><em>Loading...</em></p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>Date</th>
                <th>Temp. (C)</th>
                <th>Temp. (F)</th>
                <th>Summary</th>
            </tr>
        </thead>
        <tbody>
            @foreach (var forecast in forecasts)
            {
                <tr>
                    <td>@forecast.Date.ToShortDateString()</td>
                    <td>@forecast.TemperatureC</td>
                    <td>@forecast.TemperatureF</td>
                    <td>@forecast.Summary</td>
                </tr>
            }
        </tbody>
    </table>
}
@code {
    private IEnumerable<WeatherForecast>? forecasts;
    protected override async Task OnInitializedAsync()
    {
        forecasts = await WeatherService.GetForecasts();
    }
}
```
清单 8-38 `FetchData` 组件

当你在 Blazor 应用中使用该组件时，Blazor 运行时会负责注入这个依赖。当你在 bUnit 测试中使用该组件时，bUnit 运行时会负责注入依赖。我们唯一需要指定的是：使用哪个类来实例化该依赖。

在测试项目中添加一个新的测试类，命名为 `FetchDataShould`，并按清单 8-39 完成它。要在 bUnit 测试中配置依赖注入，你可以像常规依赖注入一样，使用 `AddSingleton`、`AddTransient` 和 `AddScoped` 等方法，将依赖添加到 `Services` 属性中。

```csharp
using Bunit;
using FluentAssertions;
using Microsoft.Extensions.DependencyInjection;
using Testing.Client.Pages;
using Testing.Shared;
using Xunit;
namespace Testing.ComponentTests
{
    public class FetchDataShould : TestContext
    {
        [Fact]
        public void UseWeatherService()
        {
            // 使用 Services 进行依赖注入
            Services.AddSingleton<IWeatherService, WeatherService>();
            var cut = RenderComponent<FetchData>();
            var rows = cut.FindAll("tbody tr");
            rows.Count.Should().Be(5);
        }
    }
}
```
清单 8-39 测试 `FetchData` 组件

试着运行这个测试。它会失败吗？查看失败测试的输出。结果显示，共享项目中的 `WeatherService` 本身有一个依赖项，即 `ILogger`。我们是否应该再添加一个依赖？在这种情况下，我们应该构建一个实现 `ILogger` 接口的类，或者找一个现成的类。我们不会这样做。下面来讨论一下假对象。

```
Message:
System.InvalidOperationException : Unable to resolve service for type 'Microsoft.Extensions.Logging.ILogger`1[Testing.Shared.WeatherService]' while attempting to activate 'Testing.Shared.WeatherService'.
```

### 使用假对象替换依赖

测试组件时，你需要完全控制依赖项。这意味着在许多情况下，你不能使用真实的依赖。首先，还记得测试应该是快速且自动化的吗？如果真实依赖使用数据库或 REST 调用来获取数据，这会使测试变慢。网络、磁盘和数据库比从内存中访问数据要慢几个数量级。所以我们要避免这些。此外，数据库和磁盘具有记忆性，当某个测试修改了数据后，下一次测试运行时，使用的数据已经不同，测试很可能会失败。因此我们不想使用真实依赖（我们测试的是组件，而不是依赖！）。所以我们会使用依赖的*假*实现，这就是让依赖实现接口如此重要的原因。用相同的接口构建另一个类既简单又实用。

假对象也有不同的种类。我们来讨论一下存根（stub）和模拟（mock），如图 8-15 所示。可以看到，存根和模拟都是假对象的特例。遗憾的是，测试社区中使用的术语（存根、模拟、假对象）并不统一。有些人用不同的名称来分类假对象，有些人甚至使用包含七种不同存根的分类法！

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig15_HTML.jpg](img/469993_3_En_8_Fig15_HTML.jpg)

图 8-15 用于测试的假对象、存根和模拟对象

### 使用存根

让我们从桩（stub）开始。桩是依赖项的一个假实现，它仅用于辅助测试。我们的 `FetchData` 组件会从 `IWeatherService` 依赖项中获取若干预测数据。但具体会返回多少个预测结果呢？如果使用真实服务，这个数量可能取决于许多我们无法控制的因素。因此，我们使用一个完全可控的 `IWeatherService` 的桩实现。桩仅仅是为了辅助测试，我们将在被测对象上执行断言阶段（Assert phase），而不是在桩上。我再举一个例子。假设你在一家汽车公司工作，想要测试一款新型汽车的安全性。你想让这辆车撞上一堵墙，看看它是否会爆炸（就像电影里那样）。你会让车撞上真正的墙吗？撞到别人家的房子？不会。你会让某人在受控环境中建造一堵假墙，这样就不会有人冒受伤的风险。你开车撞向墙壁，墙壁就此完成了它的使命。你将检查汽车以查看测试结果；墙壁已经不再重要。图 8-16 展示了这一过程。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig16_HTML.jpg](img/469993_3_En_8_Fig16_HTML.jpg)

图 8-16 在测试中使用桩（Stub）

使用桩的测试也称为状态验证测试。让我们为 `IWeatherService` 构建一个桩。首先在测试项目中添加一个名为 `WeatherServiceStub` 的新类。

像代码清单 8-40 那样实现该接口。我们的桩拥有一个属性，用于保存将从服务返回的数据。

```csharp
private class WeatherServiceStub : IWeatherService
{
    public IEnumerable<WeatherForecast> FakeForecasts { get; set; }
        = default!;
    public ValueTask<IEnumerable<WeatherForecast>> GetForecasts()
        => new ValueTask<IEnumerable<WeatherForecast>>(
            FakeForecasts);
}
```
代码清单 8-40 实现 `IWeatherService` 桩

现在像代码清单 8-41 那样更新 `UseWeatherService` 测试。我们创建桩的一个实例，用所需数据初始化它，然后将其作为单例传递给依赖项注入。当 `FetchData` 组件被初始化时，我们将使用这个桩，并且可以确保我们的服务返回五行数据（或者不同的数量；这就是为什么我使用 `const` 以便于更新）。

# 使用桩测试 FetchData 组件

```csharp
[Fact]
public void UseWeatherService()
{
    const int nrOfForecasts = 5;
    var stub = new WeatherServiceStub
    {
        FakeForecasts = Enumerable.Repeat(new WeatherForecast(),
            nrOfForecasts)
    };
    Services.AddSingleton<IWeatherService>(stub);
    var cut = RenderComponent<FetchData>();
    var rows = cut.FindAll("tbody tr");
    rows.Count.Should().Be(nrOfForecasts);
}
```

代码清单 8-41

运行测试。它应该能通过。

## 使用模拟对象（Mock）

那么什么是模拟对象？模拟对象是一个假实现，我们希望验证被测对象是否调用了模拟对象上的某些方法和属性。因此模拟对象的工作方式有点像数据记录器，它会记录哪些方法被调用，甚至记录方法调用中的参数值。毫不意外，构建模拟对象的工作量要大得多！当你在测试中使用模拟对象时，你将通过模拟对象执行断言阶段，比如问：“被测对象是否调用了这个方法？”我们再以汽车为例。现在我们想看看汽车驾驶员在正面撞墙时是否会受伤。我们已经有了墙，但现在需要一个驾驶员。有志愿者吗？没有？当然没有。我们会用一个碰撞测试假人（模拟对象）来模拟驾驶员。这些假人看起来很像人类（如果你是霍默·辛普森的话），并且塞满了传感器。你让汽车撞上墙。碰撞之后，你对墙和汽车都不再感兴趣。你会问假人（也就是模拟对象，它记得发生了什么）哪里受了伤。图 8-17 再次展示了这一过程。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig17_HTML.jpg](img/469993_3_En_8_Fig17_HTML.jpg)

图 8-17 在测试中使用模拟对象（Mock）

这类测试被称为对象交互测试。

让我们更新 `FetchData` 组件来执行一些日志记录，因此添加一个 `ILogger` 的 `@inject`，并在 `OnInitializedAsync` 中使用它，如代码清单 8-42 所示。

```razor
@page "/fetchdata"
@using Microsoft.Extensions.Logging
@using Testing.Shared
@inject IWeatherService WeatherService
@inject ILogger<FetchData> logger
...
protected override async Task OnInitializedAsync()
{
    logger.LogInformation("Fetching forecasts");
    forecasts = await WeatherService.GetForecasts();
}
}
```

代码清单 8-42 更新 `FetchData` 组件以使用日志记录

我们想测试在 `OnInitializedAsync` 期间 `ILogger` 是否被使用。我们需要一个模拟实现，因为我们不想解析日志文件。在测试项目中添加一个名为 `LoggerMock` 的新类，如代码清单 8-43 所示。仅实现这个类就需要一些工作！接下来我们将看看如何让它变得更简单。我们的模拟日志记录器只是将一些参数记录在 `Journal` 列表中。

```csharp
private class LoggerMock : ILogger<FetchData>
{
    public List<(LogLevel Level, object? State)> Journal
        { get; set; } = new();
    public IDisposable BeginScope<TState>(TState state)
        => throw new NotImplementedException();
    public bool IsEnabled(LogLevel logLevel)
        => true;
    public void Log<TState>(LogLevel logLevel, EventId eventId,
        TState state, Exception? exception,
        Func<TState, Exception?, string> formatter)
    {
        Journal.Add((logLevel, state));
    }
}
```

代码清单 8-43 实现 `ILogger` 模拟对象

在 `FetchDataShould` 类中添加一个新的单元测试，如代码清单 8-44 所示。

```csharp
[Fact]
public void UseProperLogging()
{
    const int nrOfForecasts = 5;
    var stub = new WeatherServiceStub
    {
        FakeForecasts = Enumerable.Repeat(new WeatherForecast(),
            nrOfForecasts)
    };
    Services.AddSingleton<IWeatherService>(stub);
    LoggerMock logger = new LoggerMock();
    Services.AddSingleton<ILogger<FetchData>>(logger);
    var cut = RenderComponent<FetchData>();
    logger.Journal.Count.Should().Be(1);
    logger.Journal.First().State.Should().NotBeNull();
    logger.Journal.First().State!.ToString().Should().Contain("Fetching forecasts");
}
```

代码清单 8-44 使用模拟对象测试 `FetchData` 组件

因此，我们为 `IWeatherService` 创建了一个桩，为 `ILogger` 创建了一个模拟对象，然后渲染了组件。现在我们要检查 `LoggerMock` 的 `Journal`。应该有一次对日志记录器的调用，所以我们检查 `Journal` 的长度。然后检查条目的 `State` 是否包含预期的消息。所有这些都很直接，但工作量不小！运行所有测试。`UseWeatherService` 测试失败了！为什么？因为我们引入了另一个依赖项，所以在这个测试中也需要依赖注入一个日志记录器。我把修复工作留给你这位能干的开发者。