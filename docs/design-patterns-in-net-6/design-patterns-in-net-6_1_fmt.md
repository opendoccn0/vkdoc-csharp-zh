# 第 23 章 状态

如果我们到达的状态是退出状态，就直接跳出循环。以下是程序的一个交互示例：

手机当前处于挂机状态

选择一个触发器：

0\. 拨号

手机当前处于连接中

选择一个触发器：

0\. 挂断

1\. 通话已连接

手机当前处于已连接状态

选择一个触发器：

0\. 留言

1\. 挂断

2\. 保持通话

手机当前处于保持通话状态

选择一个触发器：

0\. 取消保持

1\. 挂断

我们已结束使用手机。

这种手动构建的状态机的主要优点是它非常容易理解：状态和转换是普通的枚举，转换集在字典中定义，起始和结束状态是简单的变量。我相信你会同意，这比我们在本章开头给出的示例更容易理解。

## 基于 Switch 的状态机

在我们对状态机的探索中，我们已经从用类表示状态的不必要复杂的经典示例，进展到用枚举成员表示状态的手工示例，现在我们即将体验最后一步退化——我们不再为转换使用专门的数据类型。

但我们的简化不会止步于此：我们不会从一个方法调用跳转到另一个，而是将自己限制在一个无限重复的 `switch` 语句中，在该语句中检查状态，并通过状态的改变来实现转换。

我希望你考虑的场景是一个密码锁。该锁有一个四位数的密码（例如 1234），你一次输入一位数字。在输入密码时，如果输错，你会得到“FAILED”输出，但如果所有数字都输入正确，你会得到“UNLOCKED”输出，然后退出状态机。

我们仍然使用枚举来编码状态：

```csharp
enum State
{
    Locked,
    Failed,
    Unlocked
}
```

我们想要运行的整个场景可以放在一个清单中：

```csharp
string code = "1234";
var state = State.Locked;
var entry = new StringBuilder();

while (true)
{
    switch (state)
    {
        case State.Locked:
            entry.Append(Console.ReadKey().KeyChar);
            if (entry.ToString() == code)
            {
                state = State.Unlocked;
                break;
            }
            if (!code.StartsWith(entry.ToString()))
            {
                // 密码明显错误
                state = State.Failed;
            }
            break;
        case State.Failed:
            Console.CursorLeft = 0;
            Console.WriteLine("FAILED");
            entry.Clear();
            state = State.Locked;
            break;
        case State.Unlocked:
            Console.CursorLeft = 0;
            Console.WriteLine("UNLOCKED");
            return;
    }
}
```

如你所见，这非常像一个状态机，尽管它缺乏任何结构。

你无法从顶层审视它并判断所有可能的状态和转换是什么。除非你仔细检查代码，否则不清楚转换是如何发生的——而且我们很幸运这里没有 `goto` 语句在 `case` 之间跳转！

这种基于 Switch 的状态机方法适用于状态和转换数量非常少的场景。它在结构、可读性和可维护性方面有所欠缺，但如果你需要快速实现一个状态机，并且懒得创建枚举 `case`，它可以作为一个快速补丁。

总的来说，这种方法不可扩展且难以管理，因此我不建议在生产代码中使用它。唯一的例外是，如果这样的机器是基于某些外部模型通过代码生成创建的。

## 使用 Switch 表达式编码转换

基于 switch 的状态机可能很笨拙，但这部分是由于状态和转换信息的组织方式（因为它根本没有组织）。但还有一种不同类型的 switch——switch *表达式*（相对于*语句*），借助模式匹配，它允许我们清晰地定义状态转换。

好的，是时候看一个简单的例子了。你在寻宝，发现了一个宝箱，你可以打开或关闭它……除非它被锁上了，在这种情况下情况会稍微复杂一些（你需要有钥匙才能锁上或打开宝箱）。因此，我们可以将状态和可能的转换编码如下：

```csharp
enum Chest { Open, Closed, Locked }
enum Action { Open, Close }
```

有了这个定义，我们可以编写一个名为 `Manipulate` 的方法，它将我们从一个状态带到另一个状态。宝箱操作的一般规则如下：

• 如果宝箱被锁住，你只有拥有钥匙才能打开它。
• 如果宝箱是打开的，并且你在拥有钥匙的情况下关闭它，你会锁上它。
• 如果宝箱是打开的，并且你没有钥匙，你只是关闭它。
• 一个关闭（但未锁定）的宝箱，无论你是否拥有钥匙都可以打开。

可能的转换集可以直接编码在模式匹配表达式的结构中。闲话少说，代码如下：

```csharp
static Chest Manipulate(Chest chest, Action action, bool haveKey) =>
    (chest, action, haveKey) switch
    {
        (Chest.Closed, Action.Open, _) => Chest.Open,
        (Chest.Locked, Action.Open, true) => Chest.Open,
        (Chest.Open, Action.Close, true) => Chest.Locked,
        (Chest.Open, Action.Close, false) => Chest.Closed,
        _ => chest
    };
```

这种方法有一些优点和缺点。优点是：

• 这个状态机易于阅读。
• 像 `haveKey` 这样的守卫条件很容易整合，并且很好地适应模式匹配。

缺点也有：

• 这个状态机的正式规则集是以一种无法提取的方式定义的。没有存储规则的数据存储，因此你无法生成报告或图表，也无法运行除编译器所做的检查之外的任何验证检查（它只检查穷尽性）。
• 如果你需要任何行为，例如状态进入或退出行为，这在 switch 表达式中不容易实现——你需要定义一个带有 switch 语句的老式方法。

总结一下，这种方法对于简单的状态机来说很棒，因为它能产生非常易读的代码。但它并不是一个真正的“企业级”解决方案。

## 使用 Stateless 的状态机

虽然手动构建状态机适用于最简单的情况，但你很可能希望利用一个工业级的状态机框架。这样，你就能得到一个经过测试、功能更丰富的库。这也很合适，因为我们需要讨论额外的状态机相关概念，而手动实现它们相当繁琐。

在我们继续讨论我想探讨的概念之前，让我们首先使用 Stateless 重新构建之前的电话示例。假设存在与之前相同的枚举 `State` 和 `Trigger`，状态机的定义非常简单：

```csharp
var call = new StateMachine<State, Trigger>(State.OffHook);
phoneCall.Configure(State.OffHook)
    .Permit(Trigger.CallDialed, State.CallConnected);
// 以此类推，然后，要触发转换，我们执行
call.Fire(Trigger.CallDialed); // call.State 现在是 State.CallConnected
```

1 Stateless 可以在 https://github.com/dotnet-state-machine/stateless 找到。值得注意的是，电话示例实际上来自 SimpleStateMachine 的作者，Stateless 正是基于该项目。

如你所见，`Stateless` 的 `StateMachine` 类是一个具有流畅接口的构建器。

这种 API 设计背后的动机将在我们讨论 Stateless 的不同细节时变得清晰。

### 类型、动作和忽略转换

让我们谈谈 Stateless 以及一般状态机的许多特性。

首先，`Stateless` 支持*任意* .NET 类型的状态和触发器——它并不局限于枚举。你可以使用字符串、数字，任何你想要的类型。例如，一个电灯开关可以使用布尔值作为状态（`false` = 关，`true` = 开）；我们将继续使用枚举作为触发器。以下是实现 `LightSwitch` 示例的方法：

```csharp
enum Trigger { On, Off }

var light = new StateMachine<bool, Trigger>(false);
light.Configure(false) // 如果灯是关的...
    .Permit(Trigger.On, true) // 我们可以把它打开
    .Ignore(Trigger.Off); // 但如果它已经是关的，我们什么也不做
// 灯亮时同理
```

# 第 23 章 状态

`light.Configure(true)`
`.Permit(Trigger.Off, false)`
`.Ignore(Trigger.On)`
`.OnEntry(() => timer.Start())`
`.OnExit(() => timer.Stop());` *// 计算在此状态停留的时间*
`light.Fire(Trigger.On);` *// 开灯*

`light.Fire(Trigger.Off);` *// 关灯*
`light.Fire(Trigger.Off);` *// 灯已经关了！*

这里有几个值得讨论的有趣点。首先，这个状态机有*动作*——即当我们进入特定状态时发生的事情。这些动作在 `OnEntry()` 中定义，你可以提供一个执行某些操作的 lambda；类似地，你也可以在退出状态时使用 `OnExit()` 调用某些操作。这种转换动作的一个用途是在进入转换时启动计时器，并在退出时停止它，这可用于跟踪在每个状态上花费的时间。例如，你可能想测量灯亮的时间，以验证电费成本。

另一个值得注意的点是 `Ignore()` 构建方法的使用。这基本上告诉状态机完全忽略该转换：如果灯已经关了，而我们试图再次关闭它（如前面代码清单的最后一行所示），我们指示状态机简单地忽略它，因此在这种情况下不会产生任何输出。

为什么这很重要？因为，如果你忘记使用 `Ignore()` 忽略此转换，或者未能明确指定它，`Stateless` 将抛出一个 `InvalidOperationException`：

“从状态 ‘False’ 出发，不允许对触发器 ‘False’ 进行有效的离开转换。请考虑忽略该触发器。”

## 再次讨论重入

针对“冗余开关”难题的另一种替代方案是 `Stateless` 对重入状态的支持。为了复现本章开头的电灯开关示例，我们可以配置状态机，使得在重入某个状态时（即我们从 `false` 转换到 `false`），会调用一个动作。以下是配置方法：

```csharp
var light = new StateMachine<bool, Trigger>(false);
light.Configure(false) // 如果灯是关的...
    .Permit(Trigger.On, true) // 我们可以把它打开
    .OnEntry(transition =>
    {
        if (transition.IsReentry)
            WriteLine("灯已经关了！");
        else
            WriteLine("关灯");
    })
    .PermitReentry(Trigger.Off);

// 灯亮时同理
light.Fire(Trigger.On); // 开灯
light.Fire(Trigger.Off); // 关灯
light.Fire(Trigger.Off); // 灯已经关了！
```

在配置代码的最后一行，`PermitReentry()` 允许我们在 `Trigger.Off` 触发器触发时返回到 `false`（关）状态。请注意，为了向控制台输出相应的消息，我们使用了一个不同的 lambda：一个带有 `Transition` 类型参数的 lambda。该参数具有完全描述转换的公共成员。这包括 `Source`（我们正在离开的状态）、`Destination`（我们将要进入的状态）、`Trigger`（导致转换的触发器）以及 `IsReentry`，一个布尔标志，用于判断这是否是一个重入转换。

## 层次化状态

在电话通话的上下文中，可以认为 `OnHold` 状态是 `Connected` 状态的一个子状态，这意味着当我们处于保持状态时，我们仍然处于连接状态。`Stateless` 允许我们像这样配置状态机：

```csharp
phoneCall.Configure(State.OnHold)
    .SubstateOf(State.Connected)
    // 等等
```

现在，如果我们处于 `OnHold` 状态，`phoneCall.State` 将返回 `OnHold`，但还有一个 `phoneCall.IsInState(State)` 方法，当使用 `State.Connected` 或 `State.OnHold` 调用时，它将返回 `true`。

## 更多特性

让我们谈谈 `Stateless` 中实现的与状态机相关的更多特性。

**守卫子句** 允许你通过调用 `PermitIf()` 并提供返回布尔值的 lambda 函数来随意启用和禁用转换，例如：

```csharp
phoneCall.Configure(State.OffHook)
    .PermitIf(Trigger.CallDialled, State.Connecting, () => IsValidNumber)
    .PermitIf(Trigger.CallDialled, State.Beeping, () => !IsValidNumber);
```

**参数化触发器** 是一个有趣的概念。本质上，你可以将参数附加到触发器上，这样除了触发器本身之外，还可以传递额外的信息。例如，如果状态机需要通知某个特定员工，你可以指定一个用于通知的电子邮件地址：

```csharp
var notifyTrigger = workflow.SetTriggerParameters<string>(Trigger.Notify);
workflow.Configure(State.Notified)
    .OnEntryFrom(assignTrigger, email => SendEmail(email));

workflow.Fire(notifyTrigger, "foo@bar.com");
```

**外部存储** 是 `Stateless` 的一个特性，它允许你将状态机的内部状态存储在外部（例如，数据库中），而不是使用 `StateMachine` 类本身。要使用它，你只需在 `StateMachine` 构造函数中定义 getter 和 setter 方法：

```csharp
var stateMachine = new StateMachine<State, Trigger>(
    () => database.ReadState(),
    s => database.WriteState(s));
```

**内省** 允许我们通过 `PermittedTriggers` 属性查看可以从当前状态触发的触发器表。

这远非 `Stateless` 提供的全部特性，但它涵盖了所有重要的部分。

## 并发状态机

由于我们示例的简洁性，可能会给人留下这样的印象：任何给定的系统只有一个相当易于管理的状态机来支配系统的整体行为。这并不总是正确的：有时系统的运行由几个独立的状态共同支配。一旦出现这种情况，复杂性就会急剧增加，因为两个或多个状态机之间的交互可能会引入必须整合的额外逻辑。

例如，考虑一个交易加密货币的自动化交易系统。我们可以有一个状态机用于我们与系统的连接状态（已连接、已断开、故障等），另一个状态机指示我们的交易策略（未入市、高频交易、持有长期头寸）。

现在想象一下我们对意外断开的反应。如果我们没有开仓，断开连接可能不是什么大问题。持有长期头寸时的断开也是可控的，尽管我们肯定需要通知系统所有者以防万一。但在交易会话中间，持有许多未平仓头寸时（尤其是当不受服务器端止损规则约束时）发生断开，可能是一场灾难，因此我们需要尽力挽救局面——尽快重新连接以恢复情况；立即通知所有者；如果在 X 次尝试后重新连接失败，让所有者知道，以便他们可以尝试其他方式来平仓（要么使用不同的终端/客户端，要么直接致电经纪商或交易所）。

## 隐式状态机

C# 编程语言有两种语言构造会在后台转变为状态机。

第一种构造是 `yield`，它通过在后台构建一个状态机来实现可恢复的迭代。查看 `MoveNext()` 的反编译版本，可以看到内部的实现细节。

第二种构造方式自然是 `async/await`。在 C# 引入此功能之前，这种异步处理实际上是使用 `yield` 来模拟的，正如 Jeffrey Richter 的 PowerThreading 库中的 `AsyncEnumerator` 所展示的那样²

## 总结

状态机的运作远不止简单的状态转换：它能够处理大量复杂逻辑，以应对最苛刻的业务场景。让我们回顾一下我们讨论过的一些状态机特性：

• 状态机包含两个集合：状态和触发器。状态用于建模系统可能处于的状态，而触发器则负责将我们从一个状态转换到另一个状态。你并不局限于枚举类型：你可以使用普通的数据类型。

• 尝试执行一个未配置的转换将导致异常。

• 可以为每个状态显式配置进入和退出动作。

• 可以在 API 中显式允许重入，此外，你还可以在进入/退出动作中确定是否发生了重入。

• 可以通过守卫条件来启用或禁用转换。它们也可以被参数化。

• 状态可以是分层的，也就是说，它们可以是其他状态的子状态。此时需要额外的方法来确定你是否处于某个特定的（父）状态。

² [`github.com/Wintellect/PowerThreading`](https://github.com/Wintellect/PowerThreading)

# 第 24 章 策略

虽然上述大多数特性看起来可能有些过度设计，但这些特性为定义真实世界中的状态机提供了极大的灵活性。

假设你决定获取一个包含多个字符串的数组或向量，并将其输出为一个列表：

• just

• like

• this

如果你思考一下不同的输出格式，你可能会知道你需要获取每个元素，并为其添加一些额外的标记来输出。但对于 HTML 或 LaTeX 这类语言，列表还需要起始和结束标签或标记。

我们可以为渲染列表制定一个策略：

• 渲染开始标签/元素。

• 对于每个列表项，渲染该项。

• 渲染结束标签/元素。

可以为不同的输出格式制定不同的策略，然后可以将这些策略输入到一个通用的、不变的算法中来生成文本。

这是另一种模式，它同时存在于动态（运行时可替换）和静态（基于泛型、固定）的实现中。让我们来看看这两种实现。

## 动态策略

我们的目标是以以下格式打印一个简单的文本项列表：

```csharp
public enum OutputFormat
{
    Markdown,
    Html
}
```

我们策略的骨架将在以下基类中定义：

```csharp
public interface IListStrategy
{
    void Start(StringBuilder sb);
    void AddListItem(StringBuilder sb, string item);
    void End(StringBuilder sb);
}
```

现在让我们跳到我们的文本处理组件。这个组件会有一个特定于列表的方法，比如叫做 `AppendList()`：

```csharp
public class TextProcessor
{
    private StringBuilder sb = new StringBuilder();
    private IListStrategy listStrategy;

    public void AppendList(IEnumerable<string> items)
    {
        listStrategy.Start(sb);
        foreach (var item in items)
            listStrategy.AddListItem(sb, item);
        listStrategy.End(sb);
    }

    public override string ToString() => sb.ToString();
}
```

所以我们有一个名为 `sb` 的缓冲区，所有输出都写入其中，还有我们用于渲染列表的 `listStrategy`，当然还有 `AppendList()` 方法，它指定了使用给定策略实际渲染一个列表所需执行的一系列步骤。

现在，请注意这里。如前所述，组合是允许骨架算法的具体实现得以实现的两种可能选项之一。

相反，我们可以将 `AddListItem()` 等函数作为抽象或虚成员添加到类中，供派生类重写：这就是模板方法模式的做法。

无论如何，回到我们的讨论。现在我们可以继续为列表实现不同的策略，例如 `HtmlListStrategy`：

```csharp
public class HtmlListStrategy : IListStrategy
{
    public void Start(StringBuilder sb) => sb.AppendLine("<ul>");
    public void End(StringBuilder sb) => sb.AppendLine("</ul>");
    public void AddListItem(StringBuilder sb, string item)
    {
        sb.AppendLine($"  <li>{item}</li>");
    }
}
```

通过实现这些重写，我们填补了指定如何处理列表的空白。

我们以类似的方式实现 `MarkdownListStrategy`，但由于 Markdown 不需要开始/结束标签，我们只在 `AddListItem()` 方法中执行操作：

```csharp
public class MarkdownListStrategy : IListStrategy
{
    // markdown 不需要列表开始/结束标签
    public void Start(StringBuilder sb) {}
    public void End(StringBuilder sb) {}
    public void AddListItem(StringBuilder sb, string item)
    {
        sb.AppendLine($" * {item}");
    }
}
```

现在我们可以开始使用 `TextProcessor`，为其提供不同的策略并获得不同的结果，例如：

```csharp
var tp = new TextProcessor();
tp.SetOutputFormat(OutputFormat.Markdown);
tp.AppendList(new []{"foo", "bar", "baz"});
WriteLine(tp);

// 输出：
// * foo
// * bar
// * baz
```

我们可以规定策略在运行时是可切换的——这正是我们称此实现为*动态*策略的原因。这是在 `SetOutputFormat()` 方法中完成的，其实现很简单：

```csharp
public void SetOutputFormat(OutputFormat format)
{
    switch (format) {
        case OutputFormat.Markdown:
            listStrategy = new MarkdownListStrategy();
            break;
        case OutputFormat.Html:
            listStrategy = new HtmlListStrategy();
            break;
        default:
            throw new ArgumentOutOfRangeException(nameof(format), format, null);
    }
}
```

现在，从一个策略切换到另一个策略很简单，你可以立即看到结果：

```csharp
tp.Clear(); // 清除底层缓冲区
tp.SetOutputFormat(OutputFormat.Html);
tp.AppendList(new[] { "foo", "bar", "baz" });
WriteLine(tp);

// 输出：
// <ul>
// <li>foo</li>
// <li>bar</li>
// <li>baz</li>
// </ul>
```

## 静态策略

借助泛型的神奇力量，你可以将任何策略直接嵌入到类型中。只需要对 `TextStrategy` 类进行最少的修改：

```csharp
public class TextProcessor<LS>
    where LS : IListStrategy, new()
{
    private StringBuilder sb = new StringBuilder();
    private IListStrategy listStrategy = new LS();

    public void AppendList(IEnumerable<string> items)
    {
        listStrategy.Start(sb);
        foreach (var item in items)
            listStrategy.AddListItem(sb, item);
        listStrategy.End(sb);
    }

    public override string ToString() => sb.ToString();
}
```

与动态实现相比，变化如下：我们添加了泛型参数 `LS`，创建了一个此类型的 `listStrategy` 成员，并开始使用它来代替我们之前拥有的引用。调用调整后的 `AppendList()` 的结果与我们之前的结果相同：

© Dmitri Nesteruk 2022

D. Nesteruk, *Design Patterns in .NET 6*[, https://doi.org/10.1007/978-1-4842-8245-8_24](https://doi.org/10.1007/978-1-4842-8245-8_24#DOI)

# 第 24 章 策略模式

```csharp
var tp = new TextProcessor<MarkdownListStrategy>();
tp.AppendList(new []{"foo", "bar", "baz"});
WriteLine(tp);

var tp2 = new TextProcessor<HtmlListStrategy>();
tp2.AppendList(new[] { "foo", "bar", "baz" });
WriteLine(tp2);
```

此示例的文本输出与动态策略完全相同。

请注意，我们必须创建两个 `TextProcessor` 实例，每个实例使用不同的列表处理策略，因为无法在运行中途切换类型的策略：它已嵌入到类型中。

## 相等性与比较策略

在 .NET 内部，策略模式最著名的用途当然是相等性和比较策略的使用。

考虑一个像下面这样的简单类：

```csharp
class Person
{
    public int Id;
    public string Name;
    public int Age;
}
```

就目前而言，你可以将多个 `Person` 实例放入一个 `List` 中，但对此列表调用 `Sort()` 是没有意义的：

```csharp
var people = new List<Person>();
people.Sort(); // 不会执行你想要的操作
```

使用 `==` 和 `!=` 运算符进行比较也是如此：目前，所有这些都涉及基于引用的比较。

我们需要清楚地区分两种类型的操作：

*   *相等性* 检查两个对象实例是否相等，根据你定义的规则。这由 `IEquatable<T>` 接口（`Equals()` 方法）以及 `==` 和 `!=` 运算符涵盖，这些运算符通常在内部使用 `Equals()` 方法。

*   *比较* 允许你比较两个对象，并找出哪个小于、等于或大于另一个。这由 `IComparable<T>` 接口涵盖，并且是排序等操作所必需的。

通过实现 `IEquatable<T>` 和 `IComparable<T>`，每个对象都可以公开自己的比较和相等性策略。例如，如果我们假设人员具有唯一的 Id，我们可以使用此值进行比较：

```csharp
public int CompareTo(Person other)
{
    if (ReferenceEquals(this, other)) return 0;
    if (ReferenceEquals(null, other)) return 1;
    return Id.CompareTo(other.Id);
}
```

所以现在，调用 `people.Sort()` 是有意义的——它将使用我们编写的内置 `CompareTo()` 方法。但有一个问题：一个典型的类只能有一个默认的 `CompareTo()` 实现来将类与自身进行比较。相等性也是如此。那么，如果你的比较策略在运行时发生变化怎么办？

幸运的是，BCL 的设计者也考虑到了这一点。我们可以在调用点直接指定比较策略，只需传入一个 lambda 表达式：

```csharp
people.Sort((x, y) => x.Name.CompareTo(y.Name));
```

这样，即使 `Person` 的默认比较行为是按 id 比较，我们也可以在需要时按名称进行比较。

但这还不是全部！还有第三种定义比较策略的方式。

如果某些策略很常见，并且你想将它们保留在类本身内部，这种方式会很有用。

思路是这样的：你定义一个实现 `IComparer<T>` 接口的嵌套类。然后将此类作为静态变量公开：

```csharp
public class Person
{
    // ... 其他成员在此处

    private sealed class NameRelationalComparer : IComparer<Person>
    {
        public int Compare(Person x, Person y)
        {
            if (ReferenceEquals(x, y)) return 0;
            if (ReferenceEquals(null, y)) return 1;
            if (ReferenceEquals(null, x)) return -1;
            return string.Compare(x.Name, y.Name,
                StringComparison.Ordinal);
        }
    }

    public static IComparer<Person> NameComparer { get; }
        = new NameRelationalComparer();
}
```

如你所见，这个类（也可以很容易地是一个结构体）定义了一个独立的策略，用于使用名称比较两个 `Person` 实例。我们现在可以简单地获取此类的静态实例，并将其传递给 `Sort()` 方法：

```csharp
people.Sort(Person.NameComparer);
```

你可能已经猜到，相等性比较的情况非常相似：你可以使用 `IEquatable<T>`，传入一个 lambda 表达式，或者生成一个实现 `IEqualityComparer<T>` 的类。任你选择！

## 函数式策略

策略模式的函数式变体很简单：所有面向对象的结构都被简单地替换为函数。首先，`TextProcessor` 从一个类降级为一个函数。这实际上是惯用的做法（即正确做法），因为 `TextProcessor` 只有一个操作：

```fsharp
let processList items startToken itemAction endToken =
    let mid = items |> (Seq.map itemAction) |> (String.concat "\n")
    [startToken; mid; endToken] |> String.concat "\n"
```

在函数式编程术语中，任何接受一个或多个函数作为参数的函数都被称为*高阶函数*。`processList()` 正是这类函数，因为它接受四个参数：一个项目序列、起始标记（注意：这是一个标记，而非函数）、一个用于处理每个元素的函数，以及结束标记。

由于这是一个函数，该方法假设 `processList` 是无状态的，也就是说，它在调用期间不会保持任何状态。

此处呈现的算法与之前相同，但由于它采用函数式形式，我们来讨论一下它的实现方式：

• 首先使用提供的 `itemAction`，通过 `Seq.map`（这相当于 LINQ 的 `Select()`）对项目集合进行“映射”。

• 所有项目通过换行符连接在一起。

• 起始标记、中间部分（来自上一步）和结束标记通过换行符连接在一起。

我们的策略并非一个单一、整洁且自包含的元素，而是三个不同部分的组合：起始标记、结束标记，以及一个作用于序列中每个元素的函数。现在，我们可以像之前一样特化 `processList` 来实现 HTML 和 Markdown 处理：

```fsharp
let processListHtml items =
    processList items "<ul>" (fun i -> " <li>" + i + "</li>") "</ul>"

let processListMarkdown items =
    processList items "" (fun i -> " * " + i) ""
```

以下是使用这些特化版本的方法，结果可预测：

```fsharp
let items = ["hello"; "world"]

printfn "%s" (processListHtml items)

printfn "%s" (processListMarkdown items)
```

诚然，这种方法在可用性上有所欠缺，因为 `processList` 的接口完全没有提示客户端应该提供什么样的 `itemAction`。他们只知道这是一个 `'a -> string` 类型的函数，因此我们只能依赖他们正确猜测其实际用途。

## 声明式策略

我们已经研究了两种指定策略的方式：要么作为直接提供给类构造函数的引用，要么作为泛型类中的类型参数。另一种非常常见的指定策略的方式是声明式的，例如，通过使用特性。

并没有*唯一正确的方法*来以声明式方式指定策略，因为不同的框架实现方式不同。以下是一些使用特性作为策略的例子：

• 使用诸如 JetBrains 等包进行的编译时装饰。

   注解用于指定静态分析工具（如 JetBrains ReSharper 或 Rider）需要采用的分析策略。

• 应用于类型的特性可以被 IoC 容器解析，并在对象构造期间被整合。这在第 22 章中有所提及，我们在那里自动连接了事件订阅。

• 应用于属性、指定验证规则的特性，由 ASP.NET 等框架定位并使用。

• 其他策略，通常影响大面积的代码，可以通过特性指定，然后使用 IL 织入器（如 Fody 或 PostSharp）来应用。

与静态策略方法一样，声明式方法在编译时或多或少是固定不变的。当然，如果你在运行时使用反射来检测特性，那么你可以影响最终的行为。

## 总结

策略设计模式允许你定义算法的骨架，然后使用组合来提供与特定策略相关的缺失实现细节。这种方法有两种表现形式：

*   *动态策略* 简单地保留对当前正在使用的策略的引用。想换成不同的策略？只需更改引用即可。简单！

*   *静态策略* 要求你在编译时选择策略并坚持使用它——之后没有改变主意的余地。

• *函数式策略*接收一个函数或函数包装器，并在需要时调用它。这种引用通常不会保留到高阶函数执行结束之后。

应该使用动态策略还是静态策略？嗯，动态策略允许你在对象构造完成后重新配置它们。想象一个控制文本输出形式的 UI 设置：你更愿意拥有一个可切换的 `TextProcessor`，还是两个类型分别为 `TextProcessor<MarkdownStrategy>` 和 `TextProcessor<HtmlStrategy>` 的变量？这完全取决于你。

## 第 25 章 模板方法

策略模式和模板方法模式非常相似，以至于就像工厂模式一样，我非常想把它们合并成某种“骨架方法”设计模式。但我还是克制住了这种冲动。

策略模式和模板方法模式的区别在于：策略模式使用组合（无论是静态还是动态），而模板方法模式使用继承。

但是，在一个地方定义算法的骨架，在其它地方定义其实现细节这一核心原则仍然保持不变，这再次遵循了开闭原则（我们只是*扩展*系统）。

### 游戏模拟

大多数棋盘游戏都非常相似：游戏开始（进行某种初始化设置），玩家轮流行动直到决出胜负，然后宣布获胜者。游戏是什么并不重要——国际象棋、跳棋或其他游戏。我们可以将算法定义如下：

```csharp
public abstract class Game
{
    public void Run()
    {
        Start();
        while (!HaveWinner)
            TakeTurn();
        WriteLine($"玩家 {WinningPlayer} 获胜。");
    }
}
```

© Dmitri Nesteruk 2022

D. Nesteruk, *Design Patterns in .NET 6*[, https://doi.org/10.1007/978-1-4842-8245-8_25](https://doi.org/10.1007/978-1-4842-8245-8_25#DOI)

如你所见，运行游戏的 `Run()` 方法只是使用了一组其他的方法和属性。这些方法是抽象的，并且具有受保护的可见性，因此它们不会被外部调用：

```csharp
protected abstract void Start();
protected abstract bool HaveWinner { get; }
protected abstract void TakeTurn();
protected abstract int WinningPlayer { get; }
```

公平地说，上述某些成员，特别是返回类型为 `void` 的成员，不一定是抽象的。例如，如果某些游戏没有显式的 `Start()` 过程，那么将 `Start()` 设为抽象就违反了接口隔离原则，因为不需要它的成员仍然必须实现它。在第 24 章中，我们特意制作了一个接口，但对于模板方法，情况并非如此明确。

现在，除了上述成员之外，我们可以拥有一些与所有游戏相关的受保护字段——玩家数量和当前玩家的索引：

```csharp
public abstract class Game
{
    public Game(int numberOfPlayers)
    {
        this.numberOfPlayers = numberOfPlayers;
    }

    protected int currentPlayer;
    protected readonly int numberOfPlayers;

    // 其他成员已省略
}
```

从这里开始，`Game` 类可以被扩展以实现一个国际象棋游戏：

```csharp
public class Chess : Game
{
    public Chess() : base(2) { /* 2 名玩家 */ }

    protected override void Start()
    {
        WriteLine($"开始一场有{numberOfPlayers}名玩家的国际象棋游戏。");
    }

    protected override bool HaveWinner => turn == maxTurns;

    protected override void TakeTurn()
    {
        WriteLine($"回合 {turn++} 由玩家 {currentPlayer} 执行。");
        currentPlayer = (currentPlayer + 1) % numberOfPlayers;
    }

    protected override int WinningPlayer => currentPlayer;

    private int maxTurns = 10;
    private int turn = 1;
}
```

国际象棋游戏涉及两名玩家，因此这就是传递给基类构造函数的值。然后我们继续重写所有必要的方法，实现一个非常简单的模拟逻辑，让游戏在十回合后结束。现在我们可以使用 `new Chess().Run()` 来使用这个类——以下是输出结果：

```
开始一场有 2 名玩家的国际象棋游戏。
玩家 1 执行了第 9 回合
玩家 0 获胜。
```

整个过程大致就是这样！

### 模板方法混入

到目前为止，我们看到的场景中，一个类只有一个*单一*的模板方法，其预设实现是通过子类化完成的。但是，得益于默认接口方法，存在另一种实现方式，我们称之为*模板方法混入*。其思想是在接口中构建一个功能上等同于基类的东西！例如，与其创建一个抽象的 `Game` 类，不如创建一个 `IGame` 接口：

```csharp
interface IGame
{
    public void Run()
    {
        Start();
        while (!HaveWinner)
            TakeTurn();
        WriteLine($"玩家 {WinningPlayer} 获胜。");
    }

    void Start();
    bool HaveWinner { get; }
    void TakeTurn();
    int WinningPlayer { get; }
}
```

当然，接口没有构造函数，但除此之外，这可以混入（因此得名*混入*）到任何类中，包括那些已经有继承者的类。因此，一个类可以不直接使用其继承特性，而是通过接口来实现模板方法。

在 `Chess` 及类似类中实现 `IGame` 接口，与之前继承 `Game` 的方式几乎相同，但存在细微差别。接口成员很可能是公开的；这有点烦人，因为你可能希望隐藏细节，不让任何人使用它们。

空方法的实现与抽象类相同：要么只留下一个没有方法体的方法签名，要么给它一个空方法体。如果你没有在相关类中实现它（注意没有 `override` 关键字），你会得到一个空操作，一切都会正常运行，并且不会有任何警告。

调用方式也有所不同；你需要确保在使用变量之前，该变量是接口类型，即：

```csharp
IGame chess = new Chess();
chess.Run();
```

这种方法在灵活性方面非常出色。你现在可以向一个类添加模板方法，而无需修改其父类，或者即使父类已经存在也可以。此外，一个类现在可以拥有两个或更多的模板方法，而不会在继承上产生任何冲突。总的来说，只要你满意 C# 中默认接口方法的工作方式，这是一个非常灵活的机制。

### 函数式模板方法

你可能已经猜到，模板方法的函数式方法就是简单地定义一个独立的函数 `runGame()`，该函数将模板化的部分作为参数。

唯一的问题是，游戏是一个*本质上可变*的场景，这意味着我们必须有某种容器来表示游戏的状态。我们可以尝试使用记录类型：

```typescript
type GameState = {
    CurrentPlayer: int;
    NumberOfPlayers: int;
    WinningPlayer: int;
}
```

通过这种设置，我们最终不得不将 `GameState` 的一个实例传递给作为模板方法一部分的每个函数。请注意，该方法本身相当简单：

## 第 25 章 模板方法

```fsharp
let runGame initialState startAction takeTurnAction haveWinnerAction =
    let state = initialState
    startAction state
    while not (haveWinnerAction state) do
        takeTurnAction state
    printfn "玩家 %i 获胜。" state.WinningPlayer
```

实现一个国际象棋游戏也不是特别困难的事情，唯一真正的问题是内部状态的初始化和修改：

```fsharp
let chess() =
    let mutable turn = 0
    let mutable maxTurns = 10
    let state = {
        NumberOfPlayers = 2;
        CurrentPlayer = 0;
        WinningPlayer = -1;
    }
    let start state =
        printfn "开始一场有 %i 名玩家的国际象棋游戏" state.NumberOfPlayers
    let takeTurn state =
        printfn "玩家 %i 执行了第 %i 回合。" state.CurrentPlayer turn
        state.CurrentPlayer <- (state.CurrentPlayer+1) % state.NumberOfPlayers
        turn <- turn + 1
        state.WinningPlayer <- state.CurrentPlayer
    let haveWinner state =
        turn = maxTurns
    runGame state start takeTurn haveWinner
```

那么，简单总结一下，我们在这里所做的是，在外部函数内部初始化该方法/函数所需的所有函数（这在 C# 和 F# 中是完全合法的），然后将这些函数中的每一个传递给 `runGame`。还要注意，我们有一些在子函数调用中使用的可变状态。

总的来说，如果你准备在代码中引入记录类型和可变性，那么使用函数而非对象来实现模板方法是完全可行的。当然，从理论上讲，你可以重写这个示例，通过存储每个游戏状态的快照并在递归设置中传递它来消除可变状态——这实际上会将模板方法转变为一种模板化的状态模式。试试看！

### 总结

与策略模式不同，策略模式使用组合，因此会分支为静态和动态变体；而模板方法使用继承，因此它只能是静态的，因为一旦对象被构造，就无法再操作其继承特性。

模板方法中唯一的设计决策是，你希望模板方法使用的方法是抽象的，还是实际上有一个方法体，即使这个方法是空的。如果你预见到某些方法对于所有继承者来说都不是必需的，那么就让它们为空/非抽象，以符合接口隔离原则（ISP）。

## 第 26 章 访问者模式

为了解释这种模式，我将先直接进入一个示例，然后再讨论该模式本身。希望你不介意！假设你已经解析了一个由双精度值和加法运算符组成的数学表达式（当然，是使用解释器模式！），例如：

```
(1.0 + (2.0 + 3.0))
```

这个表达式可以使用类似于以下的对象层次结构来表示：

```csharp
public abstract class Expression { /* 这里什么都没有（暂时） */ }

public class DoubleExpression : Expression
{
    private double value;
    public DoubleExpression(double value) { this.value = value; }
}

public class AdditionExpression : Expression
{
    private Expression left, right;
    public AdditionExpression(Expression left, Expression right)
    {
        this.left = left;
        this.right = right;
    }
}
```

基于这个设置，你对两件事感兴趣：

• 将面向对象编程表达式打印为文本

• 计算表达式的值

你还希望尽可能统一且简洁地完成这两件事（以及对这些树进行的许多其他可能的操作）。你会怎么做呢？嗯，有很多方法，我们将逐一探讨，从打印操作的实现开始。

### 侵入式访问者

最简单的解决方案是获取基类 `Expression` 并向其添加一个抽象成员：

```csharp
public abstract class Expression
{
    // 添加一个新操作
    public abstract void Print(StringBuilder sb);
}
```

除了违反开闭原则（OCP）之外，这种修改还依赖于一个假设，即你确实有权访问层次结构的源代码——这并非总是有保证的。但总得有个开始，对吧？因此，通过此更改，我们需要在 `DoubleExpression`（这很简单，所以我在此省略）以及 `AdditionExpression` 中实现 `Print()`：

```csharp
public class AdditionExpression : Expression
{
    ...
    public override void Print(StringBuilder sb)
    {
        sb.Append(value: "(");
        left.Print(sb);
        sb.Append(value: "+");
        right.Print(sb);
        sb.Append(value: ")");
    }
}
```

哦，这很有趣！我们正在多态地、递归地在子表达式上调用 `Print()`。太棒了，让我们测试一下：

```csharp
var e = new AdditionExpression(
    new DoubleExpression(1),
    new AdditionExpression(
        new DoubleExpression(2),
        new DoubleExpression(3)));

var sb = new StringBuilder();
e.Print(sb);
WriteLine(sb); // (1.0 + (2.0 + 3.0))
```

嗯，这很简单。但现在想象一下，你在层次结构中有十个继承者（顺便说一句，在现实场景中这并不罕见），并且你需要添加一些新的 `Eval()` 操作。那就需要在十个不同的类中进行十次修改。但开闭原则并不是真正的问题。

真正的问题是单一职责原则（SRP）。你看，像打印这样的问题是一个特殊关注点。与其声明每个表达式都应该打印自身，为什么不引入一个知道如何打印表达式的 `ExpressionPrinter` 呢？并且，稍后，你可以引入一个知道如何执行实际计算的 `ExpressionEvaluator`。

所有这些都不会以任何方式影响 `Expression` 层次结构。

### 反射式访问者

既然我们已经决定创建一个独立的打印机组件，那么让我们去掉 `Print()` 成员函数（但当然保留基类）：

```csharp
abstract class Expression
{
    // 这里什么都没有！
};
```

现在让我们尝试实现一个 `ExpressionPrinter`。我的第一反应是编写如下代码：

```csharp
public static class ExpressionPrinter
{
    public static void Print(DoubleExpression e, StringBuilder sb)
    {
        sb.Append(de.Value);
    }

    public static void Print(AdditionExpression ae, StringBuilder sb)
    {
        sb.Append("(");
        Print(ae.Left, sb); // 无法编译！！！
        sb.Append("+");
        Print(ae.Right, sb); // 无法编译！！！
        sb.Append(")");
    }
}
```

这段代码无法编译。C# 知道，例如，`ae.Left` 是一个 `Expression`，但由于它不会在运行时检查类型（与各种动态类型语言不同），它不知道要调用哪个重载。太糟糕了！

这里能做什么呢？嗯，只有一件事——移除重载并在运行时检查类型：

```csharp
public static class ExpressionPrinter
{
```

# 第 26 章 访问者模式

```csharp
public static void Print(Expression e, StringBuilder sb)
{
    switch (e)
    {
        case DoubleExpression de:
            sb.Append(de.Value);
            break;
        case AdditionExpression ae:
            sb.Append("(");
            Print(ae.Left, sb);
            sb.Append("+");
            Print(ae.Right, sb);
            sb.Append(")");
            break;
        default:
            // 你可以选择在这里做什么
            throw new Exception("不支持的表达式类型");
    }
}
```

1 请注意，在此示例以及本书后续所有示例中，我们通过将可访问类的成员公开为公共和可变的，破坏了封装。

使用一个花哨的 `switch` 语句，我们尝试将每个已知的表达式类型进行类型转换，并相应地处理事情。在默认情况下做什么的选择权在你手中，两个最明显的选择如下：

• 什么都不做。如果你不知道某个类型，就跳过它。

• 抛出一个异常。

综上所述，我们实际上已经找到了一个可行的解决方案，我们可以使用它：

```csharp
var e = new AdditionExpression(
    left: new DoubleExpression(1),
    right: new AdditionExpression(
        left: new DoubleExpression(2),
        right: new DoubleExpression(3)));

var sb = new StringBuilder();
ExpressionPrinter.Print(e, sb);
WriteLine(sb);
```

这种方法很简单，但有几个缺点。

首先，没有编译器检查你*是否*确实为层次结构中的每个元素实现了打印功能。当添加一个新元素时，你可以继续使用 `ExpressionPrinter` 而无需修改，它只会回退到默认情况定义的任何行为，最终你会得到一个空操作或运行时异常——这两者都不是理想的。

其次，`case` 语句对顺序敏感，并且依赖于类型的层次结构。如果你有 `Parent` 和 `Child` 类型，那么对 `Child` 的检查必须放在 `Parent` 之前。如果放在后面，`Child` 节点将永远不会被处理。在简单的层次结构中，这可能很容易处理，但在复杂的层次结构中，正确管理这个列表可能是一个挑战。

尽管如此，这仍是一个可行的解决方案。说真的，完全可以就此打住，不再深入探究访问者模式：`is` 运算符的代价并*没有*那么高，而且我认为许多开发者会记得在 `if` 语句中覆盖每一种对象类型。

## 扩展方法？

你可能会认为，在不使用类型检查的情况下，分离出 `ExpressionPrinter` 的问题能以某种方式解决，这种想法情有可原。遗憾的是，这种方案最终也会退化为使用反射式访问者。

诚然，你可以同时为 `DoubleExpression` 和 `AdditionExpression` 添加 `Print()` 扩展方法，使其可以直接在对象上调用，同时这些方法又定义在其他地方。然而，你的 `AdditionExpression.Print()` 实现仍然会存在几个问题：

```csharp
public static void Print(this AdditionExpression ae, StringBuilder sb)
{
    sb.Append("(");
    ae.Left.Print(sb); // 哎呀
    sb.Append("+");
    ae.Right.Print(sb);
    sb.Append(")");
}
```

第一个问题是，由于这是一个扩展方法，我们需要将 `Left` 和 `Right` 成员设为 `public`，以便扩展方法能够访问它们。

但这还不是真正的问题。这里的主要问题是，无法调用 `ae.Left.Print()`，因为 `ae.Left` 是一个通用的 `Expression`。你会如何支持它呢？嗯，这时你就会退化为使用反射式打印机，方法是在层次结构的根元素上实现一个扩展方法，并执行类型检查：

```csharp
public static void Print(this Expression e, StringBuilder sb)
{
    switch (e)
    {
        case DoubleExpression de:
            de.Print(sb);
            break;
        case AdditionExpression ae:
            ae.Print(sb);
            break;
        // 等等
    }
}
```

这个解决方案与最初的问题相同，即无法验证 `switch` 语句是否覆盖了 `Expression` 的*每一个*继承者。诚然，这实际上是我们能够强制实现的，从而通过使用……反射来赋予反射式打印机名副其实的称号！

扩展方法类是静态的，可以同时拥有静态字段和构造函数，因此我们可以映射出所有继承者，并尝试找到处理它们的方法：

```csharp
public static class ExpressionPrinter
{
    private static Dictionary<Type, MethodInfo> methods
        = new Dictionary<Type, MethodInfo>();

    static ExpressionPrinter()
    {
        var a = typeof(Expression).Assembly;
        var classes = a.GetTypes()
            .Where(t => t.IsSubclassOf(typeof(Expression)));
        var printMethods = typeof(ExpressionPrinter).GetMethods();
        foreach (var c in classes)
        {
            // 查找接受此类的扩展方法
            var pm = printMethods.FirstOrDefault(m =>
                m.Name.Equals(nameof(Print)) &&
                m.GetParameters()?[0]?.ParameterType == c);
            methods.Add(c, pm);
        }
    }
}
```

通过这种设置，为基类型 `Expression` 实现的扩展方法 `Print()` 现在退化为：

```csharp
public static void Print(this Expression e, StringBuilder sb)
{
    methods[e.GetType()].Invoke(null, new object[] {e, sb});
}
```

自然，这种方法有显著的性能开销。有一些方法可以抵消这些开销，例如使用 `Delegate.CreateDelegate()` 来避免存储那些 `MethodInfo` 对象，而是在需要时拥有随时可调用的委托。

最后，总还有“核选项”：在运行时生成代码来创建这些调用。当然，这也有其自身的一系列问题：你要么基于反射生成代码（这意味着你几乎总是慢一步，因为你需要一个二进制文件来提取类型信息），要么使用 Roslyn、ReSharper、Rider 或类似机制提供的解析器框架来检查实际编写的代码。

## 函数式反射访问者 (C#)

在我们对反射式访问者变体的讨论中，我们看到，通过大量的类型转换，我们可以将所有访问者逻辑限制在访问者自身内部，代价是访问者必须了解其所处理的层次结构。这种方法的弱点是，任何其他访问者实际上都必须复制这一点，因为如何处理特定层次结构的知识并没有集中保存在一个地方。

由于这些知识是必需的，我们可以将其委托给层次结构的根。

这并不比反射式访问者所隐含的 OCP 违反更严重，实际上，它直接支持了 SRP，因为只需要修改一个地方就能引入新类型。是的，根节点了解其后代并不是最优雅的事情，但假设层次结构是稳定的，你只需要定义一次。

我建议用如下方法对层次结构的根进行修饰：

```csharp
public void Match(
    Action<DoubleExpression> visitDoubleExpression,
    Action<AdditionExpression> visitAdditionExpression,
    Action<Expression> visitUnknownExpression = null)
{
    switch (this)
    {
        case DoubleExpression e:
            visitDoubleExpression(e);
            break;
        case AdditionExpression e:
```

# 第 26 章 访问者

```csharp
visitAdditionExpression(e);

break;

default:

visitUnknownExpression?.Invoke(this);

break;

}

}
```

这个方法接受一组与层次结构中不同类型对应的 `Action`。然后，它执行一个等同于反射式访问者的类型转换，以确定我们接收到的类型，并调用相应的函数。这些函数由外部提供。我还为未知的层次结构类型包含了一个可选的处理程序，以便调用方在需要时可以提供处理该类型的操作。

和往常一样，这个方法对顺序敏感：任何子类`必须`出现在其父类`之前`，才能保持正确运行。

通过这种方法，我们的访问者能够提供一个单一的入口点，并调用一个单一的方法来完成其工作：

```csharp
public class ExpressionPrinter
{
    private readonly StringBuilder sb = new();

    public string Print(Expression e)
    {
        e.Match(VisitDoubleExpression, VisitAdditionExpression);
        return sb.ToString();
    }

    private void VisitAdditionExpression(AdditionExpression ae) { ... }
    private void VisitDoubleExpression(DoubleExpression de) { ... }
}
```

现在，`ExpressionPrinter` 只需在任何 `Expression` 上调用 `Print()` 就能得到有意义的输出。虽然这种方法不检查穷尽性，但它在某种意义上很健壮，即如果某个类型未被处理，也不会导致崩溃。

这里一个有趣的点是，`VisitXxx` 方法的命名是多余的。

我们可以重载一个单一的 `Visit()` 方法，并调用 `e.Match(Visit, Visit)`，而不会丧失通用性，因为 C# 足够智能，能够为每个参数确定要使用哪个重载。即使层次结构中的某些类继承自其他类，它也能正常工作；如果你希望一个父处理程序处理多个子类，那也不是问题——你只需要在所有期望特定类型的地方提供相同的参数即可。

这种方法的一个可能变体是修改 `Match()` 方法，将其变成一个泛型 `Match<T>(...)`，接受一组 `Func<T, Expression>` 委托。这样的方法可以传播返回值而无需临时变量（允许访问者变成静态/单例风格），并处理本章“归约与变换”部分中描述的 map-reduce 行为。

## 函数式反射访问者 (`F#`)

值得注意的是，反射式访问者实现中采用的方法`恰恰`是你在 `F#` 这类语言中会采用的方法，唯一的区别是，你主要处理的是函数，而不是继承层次结构。

如果你没有使用层次结构，而是在一个可区分的联合中定义你的表达式类型，例如……

```fsharp
type Expression =
    | Add of Expression * Expression
    | Mul of Expression * Expression
    ...
```

……那么，你实现的任何访问者，其结构很可能与以下代码类似：

```fsharp
let rec process expr =
    match expr with
    | And(lhs, rhs) -> ...
    | Mul(lhs, rhs) -> ...
    ...
```

这种方法与我们 C# 实现中的方法完全等价。`match` 表达式中的每个分支实际上都会被转换为 `is` 检查。然而，两者存在重大差异。首先，`F#` 中的具体分支筛选器和守卫条件比 C# 中嵌套的 `if` 语句更易读。整个过程的递归可能性更具表现力，尤其是在使用部分模式时（如果需要的话）。另请注意，可区分联合无法利用传统的继承/多态性，因此除非你引入额外的可区分联合，否则无法按功能对多个分支进行分组。

## 改进

虽然在前面的示例中无法静态强制要求进行每一个必要的类型检查，但如果缺少适当的实现，`可以`生成异常。为此，只需创建一个字典，将支持的类型映射到处理这些类型的 lambda 函数，即：

```csharp
private static DictType actions = new DictType
{
    [typeof(DoubleExpression)] = (e, sb) =>
    {
        var de = (DoubleExpression) e;
        sb.Append(de.Value);
    },
    [typeof(AdditionExpression)] = (e, sb) =>
    {
        var ae = (AdditionExpression) e;
        sb.Append("(");
        Print(ae.Left, sb);
        sb.Append("+");
        Print(ae.Right, sb);
        sb.Append(")");
    }
};
```

现在，你可以以更简单的方式实现一个顶层 `Print()` 方法。

事实上，为了获得额外加分，你可以使用 C# 扩展方法机制，将 `Print()` 添加为任何 `Expression` 的方法：

```csharp
public static void Print(this Expression e, StringBuilder sb)
{
    actions[e.GetType()](e, sb);
}

// 使用示例：
myExpression.Print(sb);
```

无论你是在 `Printer` 上使用扩展方法，还是仅使用普通的静态方法或实例方法，对于单一职责原则（SRP）而言都完全无关紧要。普通类和扩展方法类都用于将打印功能与数据结构本身分离，唯一的区别在于你是否将打印视为 `Expression` API 的一部分，我个人认为这是合理的：我喜欢 `expression.Print()`、`expression.Eval()` 等这样的写法。然而，如果你是一个面向对象编程（OOP）纯粹主义者，你可能会讨厌这种方法。

## 什么是分派？

每当人们谈论访问者时，总会提到“`分派`”这个词。它是什么？简单来说，“分派”是一个确定调用哪个方法的问题——具体来说，就是进行调用需要多少条信息。

这里有一个简单的例子：

```csharp
interface IStuff { }
class Foo : IStuff { }
class Bar : IStuff { }

public class Something
{
    static void func(Foo foo) { }
    static void func(Bar bar) { }
}
```

现在，如果我创建一个普通的 `Foo` 对象，用它调用 `func()` 不会有任何问题：`Foo foo = new Foo(); func(foo); // 这没问题`

但如果我决定将其转换为基类型（接口或类），编译器将不知道调用哪个重载：

`Stuff stuff = new Foo; func(stuff); // 哎呀！`

现在，让我们从多态的角度思考这个问题：有没有`任何`方法可以强制系统在不进行任何运行时检查（如 `is`、`as` 等）的情况下调用正确的重载？

事实证明是有的。

你看，当你在一个 `IStuff` 上调用某个方法时，该调用`可以`是多态的，并且可以被分派到正确的组件。然后，这个组件又可以调用必要的重载。这被称为`双重分派`，因为：

1.  首先，你在实际对象上进行一次多态调用。
2.  在多态调用内部，你调用重载。由于在对象内部，`this` 具有精确的类型（例如，`Foo` 或 `Bar`），因此会触发正确的重载。

我的意思是：

```csharp
interface Stuff {
    void call();
}

class Foo : Stuff {
    void call() { func(this); }
}

class Bar : Stuff {
    void call() { func(this); }
}

void func(Foo foo) {}
void func(Bar bar) {}
```

你能看出这里发生了什么吗？我们不能简单地将一个通用的 `call()` 实现塞进 `Stuff` 中：不同的实现`必须`位于各自的类中，这样才能让 `this` 指针具有合适的类型。

这种实现方式允许你编写以下代码：

```csharp
Stuff foo = new Foo;
foo.call();
```

下面是一个示意图，展示了实际发生的过程：

```
this = Foo
foo.call() ------------> func(foo)
```

## 动态访问者

让我们回到 `ExpressionPrinter` 的例子，我之前声称它完全没有可能正常工作：

# 第 26 章 访问者

## 经典访问者

```csharp
public class ExpressionPrinter
{
    public void Print(AdditionExpression ae, StringBuilder sb)
    {
        sb.Append("(");
        Print(ae.Left, sb);
        sb.Append("+");
        Print(ae.Right, sb);
        sb.Append(")");
    }

    public void Print(DoubleExpression de, StringBuilder sb)
    {
        sb.Append(de.Value);
    }
}
```

如果我告诉你，只需添加两个关键字并提高 `Print(ae,sb)` 方法的计算开销，就能让它按原样工作，你会怎么想？我相信你已经猜到我在说什么了。没错，我说的是动态调度：

```csharp
public void Print(AdditionExpression ae, StringBuilder sb)
{
    sb.Append("(");
    Print((dynamic)ae.Left, sb); // <-- 仔细看这里
    sb.Append("+");
    Print((dynamic)ae.Right, sb); // <-- 还有这里
    sb.Append(")");
}
```

整个动态机制被添加到 C# 中，是为了支持动态类型语言。这些语言的一个特点就是能够进行动态调度，即在运行时而非编译时做出调用决策。而这正是我们在这里所做的！

以下是你调用它的方式：

```csharp
var e = ...; // 和之前一样
var ep = new ExpressionPrinter();
var sb = new StringBuilder();
ep.Print((dynamic)e, sb); // <-- 注意这里的类型转换
WriteLine(sb);
```

通过将变量转换为 `dynamic` 类型，我们将调度决策推迟到运行时。这样，我们就能得到正确的调用结果；但这里存在几个问题，即：

- 这种调度方式会带来相当显著的性能开销。
- 如果缺少所需的方法，你将遇到运行时错误。

如果你预期要访问的对象图很小且调用频率不高，那么动态访问者是一个不错的解决方案。否则，性能开销可能会使整个方案变得不可行。

访问者设计模式的“经典”实现使用了*双重分发*。

关于访问者成员函数的命名，有一些约定俗成的规则：

- 访问者的方法通常被称为 `Visit()`。
- 在整个层次结构中实现的方法通常被称为 `Accept()`。

所以现在，我们再次需要向基类 `Expression` 中添加一些内容——即 `Accept()` 方法：

```csharp
public abstract class Expression
{
    public abstract void Accept(IExpressionVisitor visitor);
}
```

如你所见，上述代码引用了一个名为 `IExpressionVisitor` 的接口类型，它可以作为各种访问者（如 `ExpressionPrinter`、`ExpressionEvaluator` 等）的基类型。现在，`Expression` 的每一个实现者都*必须*以相同的方式实现 `Accept()`，具体如下：

```csharp
public override void Accept(IExpressionVisitor visitor)
{
    visitor.Visit(this);
}
```

从表面上看，这似乎违反了 DRY（不要重复自己）原则，这是另一个不言自明的原则。然而，仔细想想，每个实现者都会拥有类型不同的 `this` 引用，因此这并非静态分析工具喜欢抱怨的那种复制粘贴编程。

现在，在另一边，我们可以如下定义 `IExpressionVisitor` 接口：

```csharp
public interface IExpressionVisitor
{
    void Visit(DoubleExpression de);
    void Visit(AdditionExpression ae);
}
```

请注意，我们*必须*为所有表达式对象定义重载；否则，在实现相应的 `Accept()` 方法时会出现编译错误。

现在我们可以实现这个接口来定义我们的 `ExpressionPrinter`：

```csharp
public class ExpressionPrinter : IExpressionVisitor
{
    StringBuilder sb = new();

    public void Visit(DoubleExpression de)
    {
        sb.Append(de.Value);
    }

    public void Visit(AdditionExpression ae)
    {
        // 稍等！
    }

    public override string ToString() => sb.ToString();
}
```

`DoubleExpression` 的实现相当直观，但下面是 `AdditionExpression` 的实现：

```csharp
public void Visit(AdditionExpression ae)
{
    sb.Append("(");
    ae.Left.Accept(this);
    sb.Append("+");
    ae.Right.Accept(this);
    sb.Append(")");
}
```

请注意，调用现在*在*子表达式本身上进行，再次利用了双重分派。至于新的双重分派访问者的用法，如下所示：

```csharp
var e = new AdditionExpression(
    new DoubleExpression(1),
    new AdditionExpression(
        new DoubleExpression(2),
        new DoubleExpression(3)));

var ep = new ExpressionPrinter();
ep.Visit(e);
WriteLine(ep.ToString()); // (1 + (2 + 3))
```

遗憾的是，无法为上述实现构造扩展方法，因为扩展方法是静态的，无法实现接口。

如果你想将表达式打印机隐藏在更友好的 API 后面，可以采用以下方式：

```csharp
public static class ExtensionMethods
{
    public static string Print(this DoubleExpression e)
    {
        var ep = new ExpressionPrinter();
        ep.Visit(e);
        return ep.ToString();
    }
}
```

这允许你编写 `e.Print()` 来获取表达式的字符串表示；遗憾的是，无法使用 `ToString()`，因为扩展方法不能重写它。

当然，你需要自行实现所有正确的重载，因此这种方法并没有太大帮助，也无法提供安全检查来确保你为每个 `Expression` 继承者都进行了重载。

## 抽象类与虚方法

一个非常重要的讨论是：访问者模式是使用接口更好，还是使用抽象类更好。毕竟，如果层次结构的根节点不需要包含任何内容，为什么不将其设为接口呢？

这主要取决于我们想要创建什么样的可访问对象层次结构。

如果我们有一个包含单个根节点和多个继承者的层次结构，其中根节点作为一种标记接口胶水，将具有相似功能的对象连接在一起，那么一切都没问题：我们可以继续使用接口，或者如果需要，也可以使用带有抽象 `Accept()` 成员的抽象类。

然而，如果我们确实计划进行继承，我认为将层次结构的基类设为抽象类具有明显的优势。这个优势与我们如何在类层次结构中定义 `Accept()` 有关。

你看，为了遵循 LSP（里氏替换原则），层次结构中节点的任何继承者在替换原始节点时都必须正确运行。因此，如果我定义类似这样的内容……

```csharp
public class AbsoluteDoubleExpression : DoubleExpression
{
    public AbsoluteDoubleExpression(double value) : base(value) {}
}
```

……那么不幸的是，对此进行的任何 `Accept()` 调用都将调用 `Visitor.VisitDoubleExpression`，因为实现将从基类继承。

就目前而言，如果 `Accept()` 在接口中定义，则*不可能*重写它。

现在考虑当层次结构的根节点是一个提供默认无操作 `Accept()` 实现的抽象类时。此时，`IExpressionVisitor.Visit(AbsoluteDoubleExpression)` 就变得有意义了，因为我们可以调用它：

# 第 26 章 访问者模式

## 减少样板代码

我们可访问层次结构中的每一个类都实现了完全相同的 `Accept()` 方法，该方法只是调用 `visitor.Visit(this)`。我们很自然地想减少这行代码重复出现的地方，也许可以通过定义类似这样的内容：

```csharp
interface IVisitable<T>
{
    public void Accept(IExpressionVisitor v)
    {
        v.Visit((T)this);
    }
}
```

不幸的是，与 C++ 不同，C# 无法在编译时确定类型 `T` 的重载是否实际存在。当然，我们*可以*将 `v` 转换为 `dynamic`，但这只会将其变成一个带有不必要额外步骤的反射式访问者。

另一种解决方法是使用源代码生成器。我们需要将每个可访问类声明为 `partial`，并在代码中找到一个位置来指示源代码生成器执行其工作——这里有很多选项，例如，我们可以用 `[Visitable]` 装饰每个类。然后，我们会使用源代码生成器在幕后为每个类生成一个 `Accept()` 方法。

## 实现一个额外的访问者

那么，双重分派方法的优势是什么呢？优势在于你只需在层次结构中*一次性*实现 `Accept()` 成员。你永远不需要再触碰层次结构中的任何成员。例如，假设你现在想要一种评估表达式结果的方法。这很容易……

```csharp
public class ExpressionCalculator : IExpressionVisitor
{
    public double Result;

    public void Visit(DoubleExpression de)
    {
        Result = de.Value;
    }

    public void Visit(AdditionExpression ae)
    {
        // 稍后再说！
    }
}
```

…但需要记住的是，`Visit()` 目前被声明为一个 void 方法，因此 `AdditionExpression` 的实现可能看起来有点奇怪：

```csharp
public void Visit(AdditionExpression ae)
{
    ae.Left.Accept(this);
    var a = Result;
    ae.Right.Accept(this);
    var b = Result;
    Result = a + b;
}
```

上述代码是由于无法从 `Accept()` 返回值而产生的副产品，因此我们将结果缓存到变量 `a` 和 `b` 中，然后返回它们的和。它运行得很好：

```csharp
var calc = new ExpressionCalculator();
calc.Visit(e);
WriteLine($"{ep} = {calc.Result}");
// 打印 "(1+(2+3)) = 6"
```

这种方法的有趣之处在于，即使你无法访问层次结构本身的源代码，你也可以在单独的类中编写新的访问者。这让你既能遵循单一职责原则（SRP）和开闭原则（OCP），又能使代码更易于理解。图 26-1 展示了我们访问者构造中涉及的所有类。

![图 26-1. 经典访问者实现](img/index-440_1.png)

## 类型检查不可避免

在实践中，无论你采用哪种访问者实现，类型检查往往是不可避免的。例如，在我们的演示中，我们将表达式 `1+2+3` 打印为 `((1+2)+3)`，而这里的括号是完全不必要的。只有当层次结构中同时包含 `MultiplicationExpression` 时，括号才是真正必要的。此时，`(1+2)*3` 和 `1+2*3` 会得到不同的结果，因此需要括号。

那么，假设我们已经创建了一个 `MultiplicationExpression` 类（这并不难），我们如何制作一个只在必要时才添加括号的打印机呢？

这首先需要修改基类 `Expression`：

```csharp
public abstract class Expression
{
    public Expression Parent;
    public abstract void Accept(IExpressionVisitor visitor);
}
```

然后需要修改 `AdditionExpression` 的构造方法：

```csharp
public AdditionExpression(Expression left, Expression right)
{
    Left = left;
    Right = right;
    Left.Parent = Right.Parent = this;
}
```

`MultiplicationExpression` 自然也是如此。现在，我们假设只有在以下情况下才需要括号：

• 当前表达式是 `AdditionExpression`。
• 父表达式是 `MultiplicationExpression` 类型。

这意味着 `AdditionExpression` 的打印访问者需要执行类型检查，即：

```csharp
public void Visit(AdditionExpression ae)
{
    bool needBraces = ae.Parent is MultiplicationExpression;
    if (needBraces) sb.Append("(");
    ae.Left.Accept(this);
    sb.Append("+");
    ae.Right.Accept(this);
    if (needBraces) sb.Append(")");
}
```

现在这给了我们正确的括号集：

```csharp
var e2 = new MultiplicationExpression(
    new DoubleExpression(1),
    new AdditionExpression(
        new DoubleExpression(2),
        new DoubleExpression(3)));
```

# 第 26 章 访问者模式

看到了吗？类型检查往往是不可避免的。在这个特定案例中，我们只考虑了查看父节点这一非常简单的场景。现在想象一下，如果我们必须以任意方式开始遍历树，比如使用模式匹配。

## 无环访问者

现在是时候提一下，访问者设计模式实际上有两种变体。它们是：

• *循环访问者*，基于函数重载。由于层次结构（必须知道访问者的类型）和访问者（必须知道层次结构中的*每一个*类）之间存在循环依赖，这种方法仅限于更新不频繁的稳定层次结构。

• *无环访问者*，也基于类型转换。其优点是对被访问的层次结构没有限制，但你可能已经猜到，这会带来性能上的影响。

无环访问者模式实现的第一步是定义实际的访问者接口。我们不为层级结构中的每个类型都定义重载的 `Visit()` 方法，而是尽可能让接口保持通用：

```csharp
public interface IVisitor<in TVisitable>
{
    void Visit(TVisitable obj);
}
```

我们需要领域模型中的每个元素都能接受这样的访问者，但由于每个特化类型都是唯一的，我们引入了一个*标记接口*——一个完全空白的接口：

```csharp
public interface IVisitor {} // 标记接口
```

这个接口没有成员，但我们将把它作为参数传递给任何需要实际访问的对象的 `Accept()` 方法。现在，我们可以像下面这样重新定义之前的 `Expression` 类：

```csharp
public abstract class Expression
{
    public virtual void Accept(IVisitor visitor)
    {
        if (visitor is IVisitor<Expression> typed)
            typed.Visit(this);
    }
}
```

新的 `Accept()` 方法的工作原理如下：我们接收一个 `IVisitor` 参数，然后尝试将其转换为 `IVisitor<T>`，其中 `T` 是当前所在的类型。如果转换成功，说明该访问者知道如何访问我们的类型，于是我们调用它的 `Visit()` 方法。如果转换失败，则不做任何操作。关键在于要理解 `typed` 本身并没有可供我们调用的 `Visit()` 方法。如果有的话，它就需要为每个可能调用它的类型提供重载，而这正是引入循环依赖的原因。

在模型的其他部分实现 `Accept()` 方法后（再次强调，每个 `Expression` 类中的实现都是相同的），我们可以通过再次定义 `ExpressionPrinter` 将所有内容整合起来，不过这次它的定义如下：

```csharp
public class ExpressionPrinter : IVisitor,
    IVisitor<Expression>,
    IVisitor<DoubleExpression>,
    IVisitor<AdditionExpression>
{
    StringBuilder sb = new StringBuilder();

    public void Visit(DoubleExpression de) { ... }
    public void Visit(AdditionExpression ae) { ... }
    public void Visit(Expression obj)
    {
        // 默认处理程序？
    }

    public override string ToString() => sb.ToString();
}
```

![](img/index-444_1.png)

如你所见，我们实现了 `IVisitor` 标记接口，以及针对每个想要访问的类型 `T` 的 `Visitor<T>`。如果我们省略某个特定类型 `T`（例如，假设我注释掉 `Visitor<DoubleExpression>`），程序仍然可以编译，相应的 `Accept()` 调用（如果发生）将简单地作为空操作执行。

在上述代码中，`Visit()` 方法的实现与经典访问者模式中的实现完全相同，结果也是如此。

然而，这个示例与经典访问者模式之间存在一个根本区别。经典访问者模式使用接口，而我们的无环访问者模式使用抽象类作为层级结构的根。这意味着什么？这意味着抽象类可以包含一个实现，作为“回退”方案使用，这就是为什么在 `ExpressionPrinter` 的定义中，我可以实现 `IVisitor<Expression>` 并提供一个 `Visit(Expression obj)` 方法，用于处理缺失的 `Visit()` 重载。

例如，你可以在其中添加日志记录或抛出异常。

图 26-2 直观地展示了用于构建无环访问者模式的类。

***图 26-2.** 无环访问者类图*

## 可访问的空对象

空对象模式有时会与访问者设计模式相互作用。让我们构建一个非常简单的示例，其中需要空对象才能让功能正常运行。

考虑诸如 `1+2-3` 之类的数学表达式。假设每个数学表达式要么由表示值的 `Literal` 表示，要么由表示加法或减法的 `BinaryExpression` 表示：

```csharp
public interface INode {}
public record Literal(double Value) : INode;
public record BinaryExpression(INode Left, INode Right, char Op) : INode;
```

因此，表达式 `1+2-3` 在代码中将被定义为：

```csharp
var exp = new BinaryExpression(
    new BinaryExpression(new Literal(1), new Literal(2), '+'),
    new Literal(3), '-'
);
```

假设我们为了安全起见，希望为每个二元表达式加上括号，那么一个定义为动态访问者的打印访问者将遍历此表达式并打印出 `((1+2)-3)`。我们可以扩展模型以支持命名变量，例如：

```csharp
public record Variable(string Name) : INode;
```

但现在考虑一个更复杂的例子。假设我们决定支持一元表达式。像 `-5` 这样的一元表达式很容易处理，因为它本质上就是 `Literal(-5)`，因为数值本身携带了符号。但表达式 `-X` 呢？我们*可以*尝试将其表示为 `BinaryExpression(Literal(0), Variable("X"), '-')`。

并且，如果我们使用求值访问者，我们会得到正确的值，因为实际上 `0 - X == -X`。但如果我们将其输入到打印访问者，输出将是 `0-X`，这不是我们想要的！

那么如何解决这个问题呢？有几种处理方式：

1. 引入一个名为 `UnaryExpression` 的新类型，它知道如何正确地打印自身。请注意，任何新类型都自动要求所有处理类型层次结构的访问者进行修改以处理此新类型。

2. 重用 `BinaryExpression` 类型，但在打印器的左侧使用 `null` 而不是 `Literal(0)`。这是一种非常昂贵的做法，因为它要求应用程序中的每个访问者都被修改，以便对每个被访问的节点执行空值检查。

3. 重用 `BinaryExpression` 类型，但在左侧使用一个空对象，打印器和其他访问者只需忽略它。这意味着所有访问者都需要被修改。

虽然在许多情况下第一个选项相当合理，但我们这里将考虑第三个选项——创建一个可重用的空对象，它在表达式处理方面不执行任何操作：

```csharp
public sealed class Null : INode {}
```

现在，我们的表达式可以这样定义：

```csharp
var exp = new BinaryExpression(new Null(), new Variable("X"), '-');
```

现在，最后的问题是如何让任何访问者成功忽略它遇到的任何 `Null` 对象。这在很大程度上取决于你选择使用的访问者实现类型，因为有很多种。如果你决定采用动态变体，你的表达式打印器可以如下所示：

```csharp
public class ExpressionPrinter
{
    private readonly StringBuilder sb = new();

    public void Visit(INode node) {}

    public void Visit(BinaryExpression exp)
    {
        sb.Append("(");
        Visit((dynamic)exp.Left);
        sb.Append(exp.Op);
        Visit((dynamic)exp.Right);
        sb.Append(")");
    }

    // 其他 Visit() 成员已省略
}
```

# 第 26 章 访问者模式

上述实现中一个有趣的地方是接受 `INode` 参数的 `Visit()` 方法。这个方法恰好是一个兜底方法，用于处理所有在转换为 `dynamic` 后找不到重载的参数。因此，在这里提供一个 `Null` 对象会导致空操作。将所有内容整合在一起，我们最终可以得到期望的输出：

```csharp
var exp = new BinaryExpression(new Null(), new Variable("X"), '-');
var printer = new ExpressionPrinter();
printer.Visit(exp);
Console.WriteLine(printer); // (-X)
```

关于动态访问者变体的一个令人失望之处是，我们必须手动将这个兜底的 `Visit()` 方法放入我们需要的每一个访问者类中。我们无法将其放入基类然后重用，因为我们正在进行动态调用，这将会失败，并且如前所述，动态调用不会发生在继承的成员上。

现在，考虑一个你正在使用双重分派的场景。是否有可能简单地定义这样一个 `Null` 类，使其能够以非侵入的方式与现有结构协同工作？

遗憾的是，答案是*不*。我们理想中的方案是类似这样的：

```csharp
public sealed record NullLiteral() : Literal(0)
{
    public override void Accept(IVisitor visitor)
    {
        if (visitor is not ExpressionPrinter)
            base.Accept(visitor);
    }
}
```

这看起来像是万不得已的空访问方案，因为它与所接受的访问者类型紧密耦合。但它之所以无法存在，是因为 `override` 关键字。诚然，继承 `Literal` 是将此类潜入层级结构的绝佳思路，但 `Literal` 的作者极不可能特意将 `Accept()` 方法设为虚方法（除非他们采纳了我的建议）。如果他们确实这样做了，那很好，我们可以在自己的类中重写它，一切都能正常工作。如果没有，我们就无法影响访问行为。

## 第 26 章 访问者

有趣的是，如果我们决定在访问者一侧保留开闭原则（OCP），就会遇到一个对称的问题。假设我们决定通过继承引入一个 `ExpressionAwarePrinter`。但默认情况下，原始打印机没有任何虚成员，因此我们无法按需重写任何内容——我们所能做的只是重新实现每一个 `Visit()` 方法，既然如此，我们还需要继承吗？

### 访问者适配器

我们所有的访问者示例都基于强类型：层级结构中的每个元素都有具体类型，当需要处理新内容时，就引入一个新类型。这最大限度地提高了灵活性（例如，在添加新访问者方面），但也引发了其他问题。例如，我们的可访问对象或访问者是否应该拥有虚方法？继承是否有意义？我们是否应该以防万一，用抽象类替换接口？

如果我们对层级结构的全部需求只是通过访问者进行遍历，且情况足够简单，那么我们可以不构建层级结构，而只使用一个足够通用的单一类型。假设我们使用一个返回逻辑表达式 JSON 的网络服务：

```json
{
  "Name": "Operator",
  "Value": "And",
  "Children": [
    {
      "Name": "Operator",
      "Value": "Greater",
      "Children": [
        {
          "Name": "Age",
          "Value": "16",
          "Children": []
        }
      ]
    },
    {
      "Name": "Operator",
      "Value": "Equal",
      "Children": [
        {
          "Name": "Citizen",
          "Value": "True",
          "Children": []
        }
      ]
    }
  ]
} // 为节省空间压缩了括号
```

现在，为了处理这个 JSON，我们可以创建诸如 `AndOperator`、`EqualOperator` 等类型。但请记住，这些类型的构建必然涉及反射（按名称查找类型），如果你只关心将这个 JSON 转换成其他文本表达式，那么构建一个面向对象繁重的解决方案意义不大。也许像下面这样简单的东西就足够了：

```csharp
public sealed record Node(string Name, string Value, List<Node> Children);
```

我们的节点是一个简单的记录，我们不想给它添加额外的行为。

它工作得很好——我们可以轻松地将上述 JSON 片段序列化到其中。

现在我们需要的是能够使用访问者将其转换为其他格式。

和往常一样，这里有很多可能性，但我们假设仍然希望访问者组织有序，并在不同的方法中处理每个运算符。

为了适应这一点，我们可以引入以下类型：

```csharp
public interface IVisitable
{
    void Accept(IVisitor visitor);
}

public interface IVisitor
{
    void VisitAnd(IVisitable visitable);
    void VisitEquals(IVisitable visitable);
    void VisitGreater(IVisitable visitable);
}
```

只剩下一个问题：`Node` 没有实现 `IVisitable`，并且在其上调用 `Accept()` 的过程并不特别直接。毕竟，我们需要先检查其内部结构，然后分派到相应的 `VisitXxx()` 方法。

在哪里做这件事呢？

## 第 26 章 访问者

答案是：我们必须构造一个额外的对象：访问者适配器。

此适配器将实现 `IVisitable` 并为我们处理分发逻辑：

```csharp
public class VisitableNode : IVisitable
{
    private readonly Node node;
    public VisitableNode(Node node) => this.node = node;
    public void Accept(IVisitor visitor)
    {
        if (node.Name == "Operator")
        {
            switch (node.Value)
            {
                case "And": visitor.VisitAnd(node); break;
                case "Greater": visitor.VisitGreater(node); break;
                case "Equal": visitor.VisitEquals(node); break;
            }
        }
    }
}
```

此类适配器可以*就地*构造，或借助扩展方法构建：

```csharp
public static class NodeExtensions
{
    public static IVisitable ToVisitable(this Node node)
    {
        return new VisitableNode(node);
    }
}
```

其余实现与普通访问者实现基本相同。唯一的区别在于，当我们递归访问节点时，需要使用适配器，即：

```csharp
public class NodePrinter : IVisitor
{
    ...
    public void VisitBinaryOp(Node node, string op)
    {
        sb.Append("(");
        node.Children[0].ToVisitable().Accept(this); // 此处
        sb.Append($" {op} ");
        node.Children[1].ToVisitable().Accept(this); // 此处
        sb.Append(")");
    }
}
```

就是这样。现在我们可以反序列化到记录类，创建访问者，将顶层节点转换为可访问对象，然后使用它：

```csharp
var node = JsonConvert.DeserializeObject<Node>(
    File.ReadAllText("input.json"));
NodePrinter p = new();
node.ToVisitable().Accept(p);
Console.WriteLine(p);
// ((Age > 16) && (Citizen == True))
```

这个示例与其他几个示例一样，本质上探讨了事后引入访问者模式某些部分的猫鼠游戏。当然，如果从一开始就做好规划会更好，但有时这并不可行，因此你最终不得不绕过 C# 的各种限制。

### 归约与变换

# 第 26 章 访问者模式

当我们在 `ExpressionEvaluator` 中计算最终数值时，我们依赖该值作为临时变量存储在访问者内部。这导致了一些看起来相当奇怪的代码，有时我们不得不缓存结果，因为它即将被下一步计算覆盖。这是因为我们汇总遍历结果的唯一方法是利用其副作用。

另一种方法是实现一个变换器。该接口与普通访问者类似，不同之处在于它试图执行本质上属于归约的操作。归约操作可以以泛型方式定义，例如：

```csharp
public abstract class Expression
{
    public abstract T Reduce<T>(ITransformer<T> transformer);
}
```

这意味着我们可以根据归约层次结构的需求选择不同的数据类型：

• 对于求值，整个表达式将归约为 `double` 类型。
• 对于打印，表达式将归约为 `string` 类型。
• 对于计算表达式树的深度或其中元素的数量，表达式将归约为 `uint` 类型。

与之前的实现一样，我们将采用双重分发的双接口方案，使得：

• 可访问成员将实现 `Reduce<T>(ITransformer<T>)`。
• 访问者将为不同的节点类型实现 `Transform` 的重载版本。

我们将访问者接口定义为：

```csharp
public interface ITransformer<T>
{
    T Transform(DoubleExpression de);
    T Transform(AdditionExpression ae, T left, T right);
}
```

请注意，由于 `AdditionExpression` 是一个组合体，在其 `Left` 和 `Right` 归约中确定性地生成 `T` 类型的值，我们可以直接将它们纳入接口。

通过此设置，`AdditionExpression` 可以实现如下：

```csharp
public class AdditionExpression : Expression
{
    public Expression Left, Right;

    public AdditionExpression(Expression left, Expression right)
    {
        Left = left;
        Right = right;
    }

    public override T Reduce<T>(ITransformer<T> transformer)
    {
        var left = Left.Reduce(transformer);
        var right = Right.Reduce(transformer);
        return transformer.Transform(this, left, right);
    }
}
```

这里的关键区别在于，该方法返回了某个值，而这个值是一个将在后续定义的泛型。3

现在，我们的求值访问器拥有了更合理的代码：

```csharp
public class EvaluationTransformer : ITransformer<double>
{
    public double Transform(DoubleExpression de) => de.Value;
    public double Transform(AdditionExpression ae, double left, double right)
    {
        return left + right;
    }
}
```

这个求值器是针对 `double` 类型的特化。下面是一个针对 `string` 类型的打印机特化：

```csharp
public class PrintTransformer : ITransformer<string>
{
    public string Transform(DoubleExpression de)
    {
        return de.Value.ToString();
    }

    public string Transform(AdditionExpression ae, string left, string right)
    {
        return $"({left} + {right})";
    }
}
```

我们可以像之前一样使用这两个转换器，即：

```csharp
var expr = new AdditionExpression(
    new DoubleExpression(1), new DoubleExpression(2));
var et = new EvaluationTransformer();
var result = expr.Reduce(et);
var pt = new PrintTransformer();
var text = expr.Reduce(pt);
Console.WriteLine($"{text} = {result}"); // (1 + 2) = 3
```

但有一个关键问题：为什么我们称这些访问器为转换器？它们看起来只是在求值，并没有真正将任何东西转换成其他形式。答案是，在这种范式下，我们使得在需要时用一棵树替换另一棵经过修改的树变得非常容易。在这种情况下，我们只需将 `T` 设置为 `Expression`，一切就绪。

下面是一个简单的例子：我们将树中的每个 `double` 值进行平方运算——不是通过修改原始节点的 `Value`，而是完全替换该节点。实现方式如下：

```csharp
public class SquareTransformer : ITransformer<Expression>
{
    public Expression Transform(DoubleExpression de)
    {
        // 对值进行平方并返回一个新对象
        return new DoubleExpression(de.Value * de.Value);
    }

    public Expression Transform(AdditionExpression ae)
    {
        return new AdditionExpression(
            ae.Left.Reduce(this),
            ae.Right.Reduce(this));
    }
}
```

这与我们之前看到的实现截然不同，因为这次我们利用了多态性！因此，在表达式树上运行此转换器会生成一棵全新的树：

```csharp
var expr = new AdditionExpression(
    new DoubleExpression(2), new DoubleExpression(3));
var st = new SquareTransformer();
var newExpr = expr.Reduce(st);
var text = newExpr.Reduce(pt);
Console.WriteLine(text); // (4 + 9)
```

大规模的树转换在现实世界中非常常见。例如，如果你希望计算 *ax*² + *bx*，编译器可能会将表达式 `a*x*x + b*x` 转换为 `(a*x + b)*x`，以减少乘法运算的次数。

你会注意到，我们将术语从 `Visitor`/`Visit`/`Accept` 改为了 `Transformer`/`Transform`/`Reduce`。这是一种风格上的选择：如果你的所有访问器用例都涉及 reduce 风格的操作，你可以继续使用之前的术语。然而，如果你预见到会有不执行任何转换的访问者，你可以适配一个支持两种模式的双接口。

## F# 中的函数式访问器

在讨论解释器设计模式时，我们已经探讨过如何在 F# 中实现访问器，因此这里不再重复。总体方法归结为：使用基于类型的模式匹配，结合列表推导式等其他有用特性（当然，前提是你正在使用列表），来遍历递归的判别联合体。

函数式范式中的访问者与面向对象编程中的访问者有根本性的不同。在面向对象编程中，访问者是一种机制，用于“从旁”为一组相关类添加额外功能，同时理想情况下能够：

• 将功能组合在一起。
• 避免类型检查，转而依赖接口。

对可区分联合进行模式匹配，相当于使用 C# 的 `is` 关键字（即 IL 指令 `isinst`）来检查每个类型。然而，与 C# 不同的是，F# 会提示你缺少哪些情况，因此它提供了更高的编译时安全性。

因此，与面向对象实现相比，规范的 F# 访问者会实现一种*反射式访问者*方法。

---
3 我们必须停下来感谢 C# 设计者提供了虚拟泛型方法。在 C# 或 Java 这类语言中，我们视这些方法为理所当然，但在 C++ 这类不支持它们的语言中，由于缺乏此特性，不得不创建额外的与 `IVisitable<T>` 相关的接口——幸运的是，我们无需为此烦恼。

在 F# 中实现访问者模式存在诸多问题。首先，正如我们之前提到的，可区分联合本身就违反了开闭原则（`OCP`），因为除了修改其定义之外，无法对其进行扩展。而访问者模式的实现则进一步加剧了这个问题：由于我们的函数式访问者本质上是一个巨大的 `switch` 语句，因此添加对特定类型的支持的唯一方法也是在访问者中违反开闭原则！

## 总结

访问者设计模式允许我们向对象层次结构中的每个元素添加一些独特的行为。我们介绍过的方法包括：

• *侵入式*：向层次结构中的每个对象添加一个方法。
  可能（假设你有源代码访问权限），但违反了开闭原则。

• *反射式*：添加一个独立的访问者，无需修改对象；在需要运行时调度时使用 `is`/`as`。

• *动态式*：通过将层次结构对象强制转换为 `dynamic`，借助 DLR 强制进行运行时调度。这提供了最简洁的接口，但计算成本非常高。

• *经典式*（双重分发）：整个层次结构*确实*被修改了，但只修改一次，并且以一种非常通用的方式进行。层次结构中的每个元素都学会 `Accept()` 一个访问者。然后，我们通过继承访问者来从各个方向增强层次结构的功能。这种方法还有一种转换变体，其中访问者方法会返回值。

第 26 章 访问者模式

• *无环式*：与反射式变体类似，它通过强制转换来正确分发。然而，它打破了访问者与被访问者之间的循环依赖，并允许更灵活地组合访问者。

访问者模式经常与解释器模式一起出现：在解释了一些文本输入并将其转换为面向对象结构后，我们需要，例如，以特定方式渲染抽象语法树。访问者有助于将 `StringBuilder`（或类似的累加器对象）传播到整个层次结构中，并将数据整理在一起。

## 索引

### A

双向绑定，363–366

双向迭代器，305, 314

`AbsorbCyclePolicy`，194, 196, 199

二进制序列化，107, 108

抽象工厂，73, 79–82, 91, 216

`Bitmap` 类，134, 237–239

`Accept()` 方法，432, 433, 436, 437, 442, 446

`Bridge` 类图，163

`ActLike()` 方法，244, 350

桥接模式，159

无环访问者，441–443

`Broker` 链，265–269

适配器

`Build()` 方法，44, 49, 63

装饰器，185

生成器

定义，135

传达意图，42, 44

依赖注入，152–155

组件，渲染网页，37–39

哈希问题，140–142

装饰器，65–67

迭代器，315, 316

F# 中的 DSL 构建，69, 70

.NET 框架，156, 157

通过递归泛型进行扩展，58–62

场景，133, 134

标记接口，49

临时变量，136–140

参数，56, 58

`Add()` 方法，5, 25, 28, 263

逐步构建，40, 41

`AddChild()` 方法，40, 41

静态初始化，41

`AddListItem()`，402, 403

生成器接口，50, 51

`AddRoom()` 方法，318

生成器标记接口，49–51

聚合，53, 131, 180

生成器模式

环境上下文模式，122–126

标记接口，51

匿名函数，27, 28

批量修改，87, 88, 90

数组支持的属性，235–237, 306–309

`AsString()` 方法，191–193, 199, 200

异步工厂方法，76, 77

### C

Azure 服务总线，333

`Capitalize()` 方法，223, 224

`CatchACold()` 方法，354, 355, 360

### B

责任链（`CoR`）

中介链，265–269

行为子类型，13

函数式，270–271

`BetterFormattedText` 类，224, 225

方法链，262–265

双向适配器，155, 156

场景，261

© 德米特里·内斯特鲁克 2022

D. 内斯特鲁克，*《.NET 6 设计模式》*[, https://doi.org/10.1007/978-1-4842-8245-8](https://doi.org/10.1007/978-1-4842-8245-8#DOI)

索引

聊天室，321–326, 332

拷贝构造，96, 97

经典访问者

`CopyTo()` 方法，100, 101

抽象类与虚方法

`Covers()` 方法，225

方法，435–436

`Create()` 方法，43, 44, 53

实现，437, 439

`CreatureModifier`，261–263, 268

减少样板代码，437

`CreatureModifier.Handle()` 方法，268

`Clone()` 方法，94, 95, 98, 103, 105, 106

`Creatures` 集合，233

集合类型，97, 104, 105

`Creatures` 容器，233, 234

组合子，10, 176

`CyclesAllowedPolicy`，194, 195

命令设计模式

循环访问者，441

组合命令，279–283

实现，274–276

### D

查询，285

场景，273

声明式策略，409, 410

撤销操作，276–279

声明式订阅

命令-查询分离（`CQS`），

在 Autofac 中，378–382

266, 285

装饰器设计模式

通信代理，240–242, 249

适配器，185

复杂对象，37

循环策略，194–199

组合

多重继承

分组图形对象，167–170

通过默认接口成员

收缩包装，173, 175

实现，189, 190

规约，175, 177, 178

通过接口实现，186–189

组合构建器，45–49

点和线，182–184

组合命令（又称宏），279–283

`DeepCopy()` 方法，96, 98–101, 110

组合迭代，317–319

深拷贝

组合代理

拷贝构造，96, 97

数组支持的属性，235–237

指南

优先级，248

数组，103

`sb` 字段，246

常见集合类型，104, 105

`SoA/AoS`，232–235

`MemberwiseClone`，105, 106

`StringBuilder`，245

可平凡拷贝类型，103

`ToString()`，247

与继承，98, 100–102

并发状态机，398, 399

对象，106

`ConnectTo()` 方法，172, 175

*对比* 浅拷贝，93, 94

`Console` 构造函数，216

特殊接口，97, 98

`Conventional` 桥接，159–163

`Delegate.CreateDelegate()`，424

委托工厂，83, 84, 163

索引

委托类型，28, 30

### F

委托，18, 180–181

外观设计模式

依赖注入（`DI`），24, 35, 83,

高级终端，212–214

127, 152–155, 162, 229

幻方，206–210

依赖倒置原则（`DIP`），

参数，215

3, 21–24, 130, 163

设置控制台，214, 216

可区分联合，12, 33, 296–298,

交易终端，211

300, 426, 427, 454, 455

工厂，77

调度，332, 428, 429, 431, 449

工厂方法，15, 43, 73, 75–77, 79, 85,

`Dispose()` 方法，36, 124, 226, 357

89, 91, 148, 151, 316–317

领域特定语言（`DSL`），

流畅构建器，41, 57, 58

69, 70, 287

流畅接口，41, 48, 58, 60, 63, 67, 77,

`DoubleAttackModifier`，269

181, 246

双重分发，429, 432, 434, 437, 446, 451

享元模式

`DoubleExpression`，418, 422, 433

互操作，225, 226

`Draw()` 方法，161, 162, 238, 239, 273, 276

节省空间技术，226

`DrawPoint()` 方法，135, 136

文本格式化，222–225

`DummyDatabase`，120

用户名，219–222

动态装饰器组合，191–193

前向迭代器，314

动态语言运行时，351

`FSharpFunc`，30–32

动态空对象，349–351

函数

动态原型桥接，163–166, 381

基础，25–27

动态日志代理，242–245

组合，33

动态策略，401–404, 410

在 C# 中存储，28–30

动态访问者，430, 432, 444, 446

函数式责任链，270–271

函数式命令，283–285

### E

函数式装饰器，201, 202

函数式工厂，90, 91

`EmailBuilder`，57, 58

函数式列表，33

## G

使用`switch`表达式编码状态转换，392–394

函数式字面量

基于枚举的状态机，387–390

`C#`，27, 28

相等性与比较策略，406–408

`F#`，30–32

相等性操作，252

函数式相关语言特性，33

事件中介，265, 266

函数式策略，408–410

事件，266, 325, 353–355, 359, 377, 378

函数式模板方法，415–416

事件流，357–361

函数式访问者，454, 455

事件订阅，358, 378

外部存储，398

索引

## H

`OldFashionedPrinter.Scan()`，17

参数对象，20, 21

垃圾回收器（GC），35，88，219，257

`Scan()` 方法，17

泛型值适配器，144–152

解释器设计模式

`GetEnumerator()`，174，175，234，305，312

函数式范式，296–300

`GetFactory()` 方法，82

整数解析，288，289

`GetPopulation()` 方法，118，138，139

转译，300–302

上帝对象，5，6

内省，398

`GraphicObject`，168

侵入式方法，345–347

图形处理单元（GPU），7，211，

侵入式访问者，418，419

212，225，300

控制反转（IoC）容器，

图形对象分组，167–170

82–84，114，127，131，187，216–217，

229，330，378，380，410

## I, J, K

`IObservable` 接口，373

`Handle()` 方法，263，269，331

`IRelationshipBrowser`，24

高阶函数，270，408

`IRenderer`，160，162

`HtmlElement`，38–40，43，44

迭代器

适配器，315，316

基于数组的属性，306–309

`BinaryTree` 类，312

`ICloneable`，94，95，97，98，103，105

组合，317–319

`ICommand` 接口，279，283，284

`foreach` 结果，314

`IDeepCopyable` 接口，96，100

排序层次结构，314

`IEnumerator<T>` 接口，305，310

`IEnumerable`，312

`IExpressionVisitor` 接口，432

`IEnumerator<T>` 接口，305

隐式状态机，399

中序实现，313，314

`Init()` 方法，42

`InOrderIterator`，310

内部工厂，78–79，91，110

二叉树节点，309

`InOrderIterator`，310

遍历方案，310

`INotifyPropertyChanged`，361–363，365，

遍历树，310

368，371，374

`IUser` 接口，220

整数解析，288，289

`IValueConverter` 接口，155–157

接口隔离原则（ISP）

定义，15

## L

说明，19

`IMachine` 接口，16

惰性函数式构建器，62–65

接口，16

惰性加载方法，137

`IPrinter` 和 `IScanner` 接口，18

词法分析，290–292

索引

`LineToPointAdapter`，136

空对象，343–351

`LineToPointCachingAdapter`，138

空对象单例，348，349

`LINQ` 的 `Select()` 运算符，105，408

数值表达式求值器

里氏替换原则（LSP），

词法分析，290–292

3，13–15，435

解析，292–295

数值字面量，287

## M

机器学习，170

## O

幻方，206–210

对象追踪，85–87

度量单位，255，256

可观察集合

中介者

`CollectionChanged` 事件，377

聊天室，321–325

可观察的 LINQ，378

使用事件，325–329

`OnCollectionChanged()` 方法，377

服务总线，332，333

观察者模式

`MediatR`，330–332

事件，353–355

`MemberwiseClone()`，95，105–107

事件流，357–361

备忘录

属性（*参见* 属性观察者）

银行账户，335–337

弱事件模式，355–357

与命令，340，341

`OnCollectionChanged()` 方法，377

撤销与重做，337–340

`OnPropertyChanged()` 方法，363，369

方法链，262–265

开闭原则（OCP），6–12，175，

`MethodInfo` 对象，424

179，300，345

`Microsoft` 消息队列（`MSMQ`），333

模型状态，383

单态模式，128，129

## P

`MoveNext()` 方法，305，310，312，399

参数化触发器，397

多例模式，129–130

解析，259，288，289，291–297，300，370

模式匹配，33，296，299，300，392，

393，441，454，455

## N

百分比值，253–255

嵌套类型声明，28

`PersonAddressBuilder`，48，49

嵌套构建器与不可变性，44–45

`PersonJobBuilder`，48，49，60，61

`.NET` 基类库（`BCL`），29，95，97，

每线程单例，121，122

126，289，315，407

乒乓服务，240

神经网络，170–173

`Point` 构造函数，74，78

`NewEmployee()` 方法，110

点创建函数，77

可空虚拟代理，346

点与线，182–184

索引

原始值，253

`RoundedModule`，217

`property()` 方法，369

`RoundedShapeFactory`，81，82

属性适配器（代理），142–144

`Run()` 方法，412

属性依赖，366–372，374

属性观察者

## S

双向绑定，363–366

`.NET` 中的变更通知，361，363

作用域构建器方法，68–69

循环重新计算的限制，376

`SendEmail()` 方法，58

属性依赖，366–372

序列化，107–108，110，111，143，

二次方程求解器，374–376

144，341

视图，372–374

`SetOutputFormat()` 方法，404

属性代理，229–232，372

浅拷贝，93–94，97，103，104，107

保护代理，227–229

`ShapeDecorator`，196，197

原型工厂，85，109，110

`ShapeDecoratorCyclePolicy`，198

`Publish()` 方法，332

`SingletInstance()`，127

单一职责原则（SRP），3–6，

45，50，109，228，386，419，424，

## Q

428，438

二次方程求解器，374–376

单例

查询，156，265–269，285，308，378

经典实现，114–116

按约定，113

与控制反转，127

## R

惰性加载与线程安全，115

随机访问迭代器，314，315

可重用基类，116

记录类，38，97，450

问题，117–121

`RecordFinder` 类型，127

`SingletonDatabase`，117，119

递归泛型，58–62，64，102，147，

`SingletonRecordFinder`，118，119

150，152

`SOLID` 原则，3，144

反射式访问者

源代码生成器，110，308，318，437

扩展方法，422–424

规约模式类图，12

函数式反射访问者（`C#`），424–426

`StackOverflowException`，364

函数式反射访问者（`F#`），426，427

状态驱动的状态转换，384–386

改进，427，428

使用无状态库的状态机

花哨的 `switch` 语句，421

特性，397，398

独立的打印组件，419

层次化状态，397

`RegisterModule()`，217

冗余的切换，396，397

正则表达式，287

类型、动作与忽略

`Reverse()` 方法，280，314

转换，395–396

索引

状态空间爆炸，159

## U

静态装饰器

撤销操作，276–279，340

组合，200–201

`UniqueGenerator`，210

静态策略，404，405，410

单元测试，119，126

逐步构建器（向导），51–56

在 `C#` 中存储函数，28–30

`StringBuilder`，37，38，41，65–67，157，181，

## V

240，245–247，301，456

值对象

# T

## Subscribe() 方法
357，359–361

## 百分比值
253–255

## SumOfStats 属性
308

## 二维点
252，253

## 基于 switch 的状态
- 类型，251
- 机，390–392
- 度量单位，255–257

## Switch 表达式
392–394

## VectorRenderer 实例
163

## 视口
211，214

## 虚拟代理
237–239，346

## Visit() 方法
426，432，436，438，441–443，446，447

## 尾递归
33

## 模板方法混入
413–415

## 可访问的空对象
436，443–447

## 文本格式化
222–225

## 访问者
- TextRange，224，226
- 归约与变换，450，452–454

## ThrowOnCyclePolicy
194，195

## 类型检查
439，441

## LINQ ToDictionary() 方法
104

## 访问者适配器
447–450

## Token
226，290–296，331，335，408，409

## ToString()
38，182，191，224，245，247，252，254，257，434

# W, X, Y

## 交易终端
211–213

## WeakEventManager 类
357

## 转译
300–302

## 弱事件模式
355–357

## 旅行适配器
133

## 平凡可复制类型
98，103，105，106

## 孪生设计模式
191

# Z

## 类型检查
197，315，422，427，439–441

## 零成本方法
289