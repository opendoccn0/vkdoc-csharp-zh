# 2. 事件

C# 有一个令人兴奋的特性叫做事件。有趣的是，事件的核心是委托。既然你已经学习了委托，那么就可以开始使用事件了。本章通过易于理解的示例来简化这一概念。

## 概念

我假设你已经熟悉各种在线表单。考虑这样一种情况：你开始填写在线税务表格，或者从组织者的网站上检索考生在竞争性考试中的表现详情。在这些情况下，当你点击一个按钮或选择一个单选按钮时，你可能会注意到 UI 布局发生了有意义的变化。这种功能可以通过事件来实现。

**事件是如何工作的？** 这里，你会注意到一种发布者-订阅者模型，其中一个类（或对象）引发一个通知（事件），一个或多个类（或对象）监听该通知。引发事件的对象称为**发布者**（或发送者、广播者），接收事件的对象称为**订阅者**（或接收者）。

发布者可能不关心接收者如何解释事件（或通知）。订阅者也可以决定何时开始监听事件，或何时停止监听事件。（用编程术语来说，你可以说何时注册事件，以及何时注销事件）。

注意点

你可以将此与 Facebook 或 Twitter 联系起来。如果你关注某人，当那个人发布更新时，你可以收到通知。如果你不想收到通知，随时可以取消订阅。

**作者注：** 在事件驱动架构中，你不允许订阅者之间相互通信。通过这样做，你可以构建一个松散耦合的系统。

### 设计发布者-订阅者模型

让我们设计一个发布者-订阅者模型并处理事件。在开始之前，我先说明，Visual Studio IDE 可以让你在处理事件时更加轻松。不过，最好还是从基础学起。

让我们从一个简单的程序开始。我列出了步骤以便于理解：

*   步骤 1：创建一个委托。按照惯例，选择一个名称带有后缀 `EventHandler` 的委托，如下所示：

    ```
    delegate void ValueChangedEventHandler(int x);
    ```

注意点

通常，用于事件的委托都具有 `void` 返回类型。你可以通过检查专门为处理事件而设计的内置委托 `EventHandler` 或 `EventHandler<TEventArgs>` 来验证这一点。你还可以在 [c# - 为什么事件处理程序的返回类型总是 void？​ - Stack Overflow](https://stackoverflow.com/questions/3325396/why-do-event-handlers-always-have-a-return-type-of-void)^(¹² 上看到关于此主题的有趣讨论。

*   步骤 2：按照惯例，你可以从委托名称中删除后缀 `EventHandler`，并按如下方式设置事件名称（你可能注意到我没有将委托设为 `public`。因此，其他类只能通过事件本身来订阅该事件，而不能直接通过委托类型来订阅）。

    ```
    public event ValueChangedEventHandler ValueChanged;
    ```

*   步骤 3：声明一个包含事件的类。这个类还包含引发事件的代码。**有趣的是，要触发事件，你可以像调用任何其他函数一样调用该事件**。以下是即将展示的程序中的示例代码：

    ```
    class Publisher
    {
    int flag = 0;
    // 声明事件
    public event ValueChangedEventHandler ValueChanged;
    public int Flag
    {
    get { return flag; }
    set
    {
    flag = value;
    // 引发事件
    if (ValueChanged != null)
    {
    ValueChanged(flag);
    }
    }
    }
    }
    ```

    **作者注：** 你可以看到我在引发事件之前执行了空值检查。稍后，你将看到关于此主题的讨论。

*   步骤 4：你可以使用匿名方法或 lambda 表达式来处理事件。不过，让我们遵循常见的方法：创建一个名为 `Subscriber` 的类，其中包含一个处理事件的方法。此方法应与事件的委托签名匹配。示例如下：

    ```
    class Subscriber
    {
    internal static void HandleFlagValueChanged(int value)
    {
    WriteLine($"标志值已更改为 {value}");
    }
    }
    ```

*   步骤 5：现在，你可以按如下方式将事件处理程序附加到发布者的事件上：

    ```
    publisher.ValueChanged += Subscriber.HandleFlagValueChanged;
    ```

    **作者注：** 如果处理程序的签名与事件的委托签名不匹配，你将收到编译时错误。

*   步骤 6：类似地，你可以按如下方式从发布者的事件中分离事件处理程序：

    ```
    publisher.ValueChanged -= Subscriber.HandleFlagValueChanged;
    ```

需要记住的要点

发布者是包含委托的类型。订阅者通过使用 += 在发布者的委托上注册自己，并通过使用 -= 在该委托上注销自己。对于事件，这些运算符会调用事件的 `add` 和 `remove` 访问器（关于事件访问器的讨论将在第 4 章中添加）。外部代码不能直接读取或赋值事件；只有发布者才能引发它。因此，当我们对事件应用 += 或 -= 时，它们具有特殊含义（换句话说，在这些上下文中，它们不是简单赋值的快捷方式）。

#### 演示 1

让我们在以下演示中验证所有讨论的步骤：

```
using static System.Console;
Publisher publisher = new();
// 附加事件处理程序
publisher.ValueChanged += Subscriber.HandleFlagValueChanged;
publisher.Flag = 1;
publisher.Flag = 2;
// 分离事件处理程序
publisher.ValueChanged -= Subscriber.HandleFlagValueChanged;
publisher.Flag = 3;
delegate void ValueChangedEventHandler(int x);
class Publisher
{
int flag = 0;
// 声明事件
public event ValueChangedEventHandler? ValueChanged;
public int Flag
{
get { return flag; }
set
{
flag = value;
// 引发事件
if (ValueChanged != null)
{
ValueChanged(flag);
}
// 简化形式：
// ValueChanged?.Invoke(flag);
}
}
}
class Subscriber
{
internal static void HandleFlagValueChanged(int value)
{
WriteLine($"标志值已更改为 {value}");
}
}
```

#### 输出

运行此程序时，你将收到以下输出：

```
标志值已更改为 1
标志值已更改为 2
```

#### 分析

当 `Publisher` 类中的值更改为 1 或 2 时，订阅者收到了通知，因为它订阅了该事件。但是，订阅者在将标志值重置为 3 之前取消注册了自己。因此，当标志值更改为 3 时，没有收到通知。



#### 问答环节

**问 2.1 为什么在触发事件之前要进行空值检查？**

这是必要的，因为在没有处理程序的情况下触发事件会导致 `NullReferenceException`。

**问 2.2 你可以编写简洁的代码来简化空值检查，不是吗？**

说得好。实际上，如果你像这样进行多次空值检查，会使代码变得笨拙。因此，你可以使用以下代码来避免使用 **if** 块，从而使程序更简洁：

```
ValueChanged?.Invoke(flag);
```

**问 2.3 为什么一开始没有使用这种简洁的代码？**

空条件运算符在早期版本中不可用，它是在 C# 6 中引入的。因此，你可能需要处理没有此功能的旧代码。其次，在解释演示 1 中的步骤时，我告诉过你，触发事件就像调用其他函数一样。为了演示这一点，我使用了代码 `ValueChanged(flag);`。然而，如果你不熟悉 `Invoke` 函数，代码 `ValueChanged?.Invoke(flag);` 可能会在讨论时让你感到困惑。

**问 2.4 发布者可以发送自我通知吗？**

可以。从技术上讲，你可以使用任何与委托签名匹配的方法作为事件处理程序。为了说明这一点，让我在演示 1 的 `Publisher` 类中添加两个方法，如下所示：

```
class Publisher
{
// 之前的/现有代码没有变化
// 用于问答环节
public void NotifySelf(int newFlag)
{
WriteLine($"自我通知：新的标志值为：{newFlag}");
}
public void NotifySelfAgain()
{
WriteLine($"自我通知：标志值已更改。");
}
}
```

由于 `NotifySelf` 方法的签名与委托（`ValueChangedEventHandler`）的签名匹配，你可以编写以下代码：

```
publisher.ValueChanged += publisher.NotifySelf; // 正确
```

然而，`NotifySelfAgain` 方法的签名与委托签名不匹配。因此，以下代码行：

```
publisher.ValueChanged += publisher.NotifySelfAgain; // 错误
```

将引发以下编译时错误：

```
CS0123 “NotifySelfAgain”的重载与委托“ValueChangedEventHandler”不匹配
```

**作者注：** 你可以下载项目 **Ch2_Q2.4** 来验证所讨论的代码段。

## 标准事件指南

你确实可以编写任何你希望的事件。开发者遵循各自的编码风格。如果代码简单明了，就不会产生混淆。然而，在某些方面，个人编码风格可能会造成混淆。有趣的是，事件正是属于这样一个领域，因此，理解事件编程对许多人来说可能很困难（我也曾面临这个挑战）。**这就是为什么我将遵循标准指南，逐步改进之前的实现（演示** 1**），并解释特定实现中的更改**。我相信，一旦你通读这些实现，许多困惑将会消除，你会发现事件编程真的很有趣。让我们开始吧。

官方链接 [处理和引发事件 - .​NET | Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/standard/events/)^(¹³) 指出：

*   通常，要引发事件，你需要添加一个标记为 `protected` 和 `virtual`（在 C# 中）或 `Protected` 和 `Overridable`（在 Visual Basic 中）的方法。该方法的命名约定为 On<事件名称>，例如 `OnDataReceived`。</事件名称>
*   该方法应接受一个参数，该参数指定一个事件数据对象，该对象是 [`EventArgs`](https://learn.microsoft.com/en-us/dotnet/api/system.eventargs) 类型或其派生类型的对象。

### 第一次更新

让我们遵循官方指南对之前的演示进行修改。由于我还没有讨论 `EventArgs`，现在让我们先关注第一点。作为第一步，让我们按如下方式更新 `Publisher` 类：

```
class Publisher
{
int flag = 0;
// 声明事件
public event ValueChangedEventHandler? ValueChanged;
public int Flag
{
get { return flag; }
set
{
flag = value;
OnValueChanged(flag);
}
}
protected virtual void OnValueChanged(int currentValue)
{
if (ValueChanged != null)
{
ValueChanged(currentValue);
}
//// 简化形式
// ValueChanged?.Invoke(currentValue);
}
}
```

**作者注：** 如果你使用此更新版本的 `Publisher` 类运行应用程序，你将看到相同的输出。你可以下载项目 **Ch2_Demo1_FirstUpdate** 来测试此版本的代码。

### 第二次更新

通过遵循微软的一项指南，你已经在 `Publisher` 类中引入了一些更改。如果你希望组件与 .NET 兼容，你还需要遵循另一项建议。在之前的实现中，`OnValueChanged` 方法有一个 `int` 参数。**根据官方指南，此方法应接受一个** [**EventArgs**](https://learn.microsoft.com/en-us/dotnet/api/system.eventargs) **类型或其派生类型的参数。**

如果你在 Visual Studio 中查看 `EventArgs`，你会看到以下内容：

```
using System.Runtime.CompilerServices;
namespace System
{
// 所有事件类的基类。
[Serializable]
[TypeForwardedFrom("mscorlib, Version=4.0.0.0,
Culture=neutral, PublicKeyToken=b77a5c561934e089")]
public class EventArgs
{
public static readonly EventArgs Empty = new EventArgs();
public EventArgs()
{
}
}
}
```

你可以看到它是一个包含名为 `Empty` 的 `static readonly` 字段的类。如果你不希望传递任何数据，可以传递 **EventArgs.Empty**。然而，在之前的示例中，当事件被触发时，你看到了 `flag` 变量的更改值。因此，在此实现中我们不能传递 `EventArg.Empty`。为了传递数据，让我们创建一个 `EventArgs` 的派生类，名为 `FlagChangedEventArgs`，如下所示：

```
class FlagChangedEventArgs : EventArgs
{
public int Flag { get; }
public FlagChangedEventArgs(int flag)
{
Flag = flag;
}
}
```

使代码更简洁

如果你想使用**主构造函数特性**（C# 12 及更高版本），你可以将之前的代码编写如下：

```
class FlagChangedEventArgs(int flag) : EventArgs
{
public int Flag { get; } = flag;
}
```

**作者注：** `EventArgs` 的子类通常根据其提供的信息命名（而不是根据为其创建的事件）。因此，如果你将来重用此类，就不会对其用途产生混淆。此外，请注意在此代码段中 `Flag` 属性没有 setter，即它是只读的。这是因为这类数据通常作为属性或只读字段公开。

现在是时候看看引入更改后的 `Publisher` 类了：

```
class Publisher
{
int flag = 0;
// 声明事件
public event ValueChangedEventHandler ValueChanged;
public int Flag
{
get { return flag; }
set
{
flag = value;
OnValueChanged(new FlagChangedEventArgs(flag));
}
}
protected virtual void OnValueChanged(FlagChangedEventArgs e)
{
if (ValueChanged != null)
{
ValueChanged(e.Flag);
}
// 简化形式：
// ValueChanged?.Invoke(e.Flag);
}
}
```

**作者注：** 你可以下载项目 **Ch2_Demo1_SecondUpdate** 来测试此版本的代码。



### 第三次更新

.NET 事件处理程序具有特定的形式。大多数情况下，你会看到使用 `EventHandler` 和 `EventHandler<TEventArgs>` 来覆盖事件场景。让我们从 Visual Studio 中研究内置泛型委托 `EventHandler<TEventArgs>` 的细节：

```
namespace System
{
//
// 摘要:
//     表示当事件提供数据时将处理该事件的方法。
//
//
// 参数:
//   sender:
//     事件源。
//
//   e:
//     包含事件数据的对象。
//
// 类型参数:
//   TEventArgs:
//     事件生成的事件数据的类型。
public delegate void EventHandler(object? sender, TEventArgs e);
}
```

该方法的摘要不言自明。看到这个委托签名，你可以了解到 .NET 中的事件处理程序具有以下形式：

```
void EventHandlerMethod (object? sender, TEventArgs e) {
// 一些代码
}
```

**注意要点**

在前面的方法中，**第一个参数用于标识事件源，并且它始终是 object 类型。** 通常，调用代码会为 `sender` 参数传递 `this`。你已经了解到**第二个参数用于传递事件数据。** 如果你不希望传递任何数据，可以传递 **EventArgs.Empty**。

为了制作该程序的 .NET 兼容版本，让我们改进之前的实现。

#### 演示 2

到目前为止，我一直在修改最初的实现。因此，之前的程序只显示更改后的值。从这次开始，让我们也打印通知的来源。以下是之前演示的更新实现：

```
using static System.Console;
Publisher publisher = new();
// 附加事件处理程序
publisher.ValueChanged += Subscriber.HandleFlagValueChanged;
publisher.Flag = 1;
publisher.Flag = 2;
// 分离事件处理程序
publisher.ValueChanged -= Subscriber.HandleFlagValueChanged;
publisher.Flag = 3;
delegate void ValueChangedEventHandler(object? sender, FlagChangedEventArgs e);
class FlagChangedEventArgs : EventArgs
{
public int Flag { get; }
public FlagChangedEventArgs(int flag)
{
Flag = flag;
}
}
class Publisher
{
int flag = 0;
// 声明事件
public event ValueChangedEventHandler? ValueChanged;
public int Flag
{
get { return flag; }
set
{
flag = value;
OnValueChanged(new FlagChangedEventArgs(flag));
}
}
protected virtual void OnValueChanged(FlagChangedEventArgs e)
{
if (ValueChanged != null)
{
ValueChanged(this, e);
}
//// 简化形式：
// ValueChanged?.Invoke(this, e);
}
}
class Subscriber
{
internal static void HandleFlagValueChanged(object? sender, FlagChangedEventArgs e)
{
// WriteLine($"标志值已更改为 {value}");
// 同时打印通知来源
WriteLine($"标志值在 {sender} 中已更改为 {e.Flag}");
}
}
```

#### 输出

运行此程序时，你将看到以下输出，这并不意外：

```
标志值在 Publisher 中已更改为 1
标志值在 Publisher 中已更改为 2
```

**作者注：** 我提醒你，由于订阅者在将标志值重置为 3 之前已取消注册，因此当标志值更改为 3 时没有收到通知。

### 最终更新

.NET Framework 中的许多事件确实遵循非泛型自定义委托模式以支持向后兼容性。然而，官方文档 [处理和引发事件 - .​NET | Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/standard/events/)^(¹⁴) 现在建议如下：

> *对于所有不包含事件数据的事件，请使用* [*EventHandler*](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler) *委托。对于包含事件数据的事件，请使用* [*EventHandler<TEventArgs>*](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1) *委托。*

#### 演示 3

如果你想遵循此建议，则需要将之前程序中的自定义事件委托替换为名为 `EventHandler<TEventArgs>` 的内置泛型委托。要实现这个想法，你只需要对 `Publisher` 类进行更改。让我们看看以下程序，关键更改已用粗体标出：

```
using static System.Console;
Publisher publisher = new();
// 附加事件处理程序
publisher.ValueChanged += Subscriber.HandleFlagValueChanged;
publisher.Flag = 1;
publisher.Flag = 2;
// 分离事件处理程序
publisher.ValueChanged -= Subscriber.HandleFlagValueChanged;
publisher.Flag = 3;
// 不再需要自定义委托
// FlagChangedEventArgs 类也没有变化
class Publisher
{
int flag = 0;
// 声明事件
// public event ValueChangedEventHandler? ValueChanged;
public event EventHandler? ValueChanged;
public int Flag
{
get { return flag; }
set
{
flag = value;
OnValueChanged(new FlagChangedEventArgs(flag));
}
}
protected virtual void OnValueChanged(FlagChangedEventArgs e)
{
if (ValueChanged != null)
{
ValueChanged(this, e);
}
//// 简化形式：
// ValueChanged?.Invoke(this, e);
}
}
// 你在之前的演示（演示 2）中看到的 Subscriber 类没有变化。
```

**作者注：** 要执行完整程序，你可以从 Apress 网站下载项目 **Ch2_Demo3_UsingEventHandler**。

#### 输出

再次执行程序时，你将看到与演示 2 中相同的输出。因此，我在此不再重复。

**注意要点**

在引发事件时，你可能不需要传递任何额外信息。在这种情况下，你可以使用非泛型委托 `EventHandler`。练习 2 的 E2.3 将演示其用法。

#### 问答环节

**Q2.5 我看到你总是在关闭程序之前分离事件处理程序。这是必要的吗？**

如果你订阅了一个事件，你也应该在关闭应用程序之前取消订阅它，以避免内存泄漏。在简单的应用程序中，你可能看不到影响。然而，在企业级应用程序中，内存泄漏是最大的问题之一。

## 链接事件

多个对象可能响应一个事件通知。这意味着你可能需要处理多播事件。与委托类似，你可以使用 += 运算符链接事件。

### 添加更多处理程序

为了验证这一点，让我们在之前的程序中添加两个处理程序。其中一个处理程序添加到 `Subscriber` 类中，另一个作为**匿名委托**添加。

**作者注：** 在添加第三个处理程序作为匿名委托时，我将两个代码段标记为“推荐做法”和“不良做法”。目前，标记为“推荐部分”的代码段被有意注释掉了。稍后，你将看到关于这些代码段的深入讨论。



#### 演示 4

让我们看看以下程序，关键更改已用粗体标出：

```
using static System.Console;
Publisher publisher = new();
// 附加一个事件处理程序
publisher.ValueChanged += Subscriber.HandleFlagValueChanged;
// 附加第二个事件处理程序
publisher.ValueChanged += Subscriber.SecondHandlerForFlagValueChanged;
#region 不良实践
// 附加第三个事件处理程序
publisher.ValueChanged += delegate (object? sender, FlagChangedEventArgs e)
{
WriteLine($"收到通知：{sender} 的标志值已更改为 {e.Flag}");
};
#endregion
#region 推荐实践
//// 附加第三个事件处理程序
// EventHandler temp = delegate (object?
// sender, FlagChangedEventArgs e)
// {
//    WriteLine($"收到通知：{sender} 的标志值已更改为 {e.Flag}");
// };
// publisher.ValueChanged += temp;
#endregion
publisher.Flag = 1;
publisher.Flag = 2;
// 分离事件处理程序
publisher.ValueChanged -= Subscriber.HandleFlagValueChanged;
publisher.ValueChanged -= Subscriber.SecondHandlerForFlagValueChanged;
publisher.Flag = 3;
class FlagChangedEventArgs : EventArgs
{
public int Flag { get; }
public FlagChangedEventArgs(int flag)
{
Flag = flag;
}
}
class Publisher
{
int flag = 0;
// 声明事件
public event EventHandler? ValueChanged;
public int Flag
{
get { return flag; }
set
{
flag = value;
OnValueChanged(new FlagChangedEventArgs(flag));
}
}
protected virtual void OnValueChanged(FlagChangedEventArgs e)
{
if (ValueChanged != null)
{
ValueChanged(this, e);
}
}
}
class Subscriber
{
internal static void HandleFlagValueChanged(object? sender, FlagChangedEventArgs e)
{
// 同时打印通知来源
WriteLine($"在 {sender} 中的标志值已更改为 {e.Flag}");
}
internal static void SecondHandlerForFlagValueChanged(object? sender, FlagChangedEventArgs e)
{
WriteLine($"第二个处理程序：在 {sender} 中的标志值已更改为 { e.Flag} ");
}
}
```

#### 输出

执行该程序后，您将看到以下输出：

```
The flag value in Publisher is changed to 1
Second Handler: the flag value in Publisher is changed to 1
Got notification: Publisher's flag value is changed to 1
The flag value in Publisher is changed to 2
Second Handler: the flag value in Publisher is changed to 2
Got notification: Publisher's flag value is changed to 2
Got notification: Publisher's flag value is changed to 3
```

#### 分析

您可以看到，当标志值更改为 1 或 2 时，所有处理程序都收到了通知。然而，在将标志值更改为 3 之前，有两个订阅者取消了自己的注册。因此，当标志值更改为 3 时，只有第三个处理程序（参见匿名委托）收到了通知。

#### 问答环节

**问 2.6 我发现委托和事件之间有很多相似之处。例如，两者都具有单播和多播能力，并且使用相似的语法来添加和移除处理程序。最重要的是，调用委托和引发事件非常相似。我说得对吗？**

感谢您的观察。您说得对。

委托与事件

委托和事件之间有很多相似之处。这就是为什么在设计应用程序时，新开发人员常常难以决定是选择基于委托的设计还是基于事件的设计。如果您也有同样的疑问，我建议您通过以下链接阅读官方文档：[委托与事件 - C# | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/csharp/distinguish-delegates-events)^(¹⁵)。微软承认这些并非硬性规定，但它们会为您提供一些有意义的见解。

## 实用说明

在结束本章之前，我希望您记住以下几点。

### 使用匿名方法前请谨慎

前一个程序的输出并不令人意外。让我提醒您，为了避免内存泄漏，一旦您订阅了某个事件，在关闭应用程序之前也应该取消订阅该事件。因此，在演示 4 中也移除第三个事件处理程序是合理的。现在的问题是：如何做到这一点？

假设您在之前的演示中将标志值设置为 3 之前，引入了以下代码（以粗体显示）：

```
// 之前的代码没有变化
// 分离事件处理程序
publisher.ValueChanged -= Subscriber.HandleFlagValueChanged;
publisher.ValueChanged -= Subscriber.SecondHandlerForFlagValueChanged;
// 无法保证以下代码会分离该处理程序
publisher.ValueChanged -= delegate (object? sender, FlagChangedEventArgs e)
{
WriteLine($"正在取消订阅事件");
};
publisher.Flag = 3;
// 其余代码没有变化
```

**然而，无法保证编译器会取消订阅此处理程序**。例如，在我的计算机上执行此修改后的程序时，我仍然可以看到以下输出，**其中最后一行本应不存在**：

```
The flag value is changed to 1
The second handler notices that the flag value is changed to 1
Got notification: Publisher's flag value is changed to 1
The flag value is changed to 2
The second handler notices that the flag value is changed to 2
Got notification: Publisher's flag value is changed to 2
Got notification: Publisher's flag value is changed to 3
```

为了避免这种情况，您可以将匿名方法存储在一个委托变量中。这样，在附加（或分离）事件处理程序时，您可以对其进行跟踪。以下是附加处理程序的示例代码：

```
#region 推荐实践
// 附加第三个事件处理程序
EventHandler temp = delegate (object? sender, FlagChangedEventArgs e)
{
WriteLine($"收到通知：{sender} 的标志值已更改为 {e.Flag}");
};
publisher.ValueChanged += temp;
#endregion
```

现在您可以按照常规流程将其分离：

```
publisher.ValueChanged -= temp;
```

如果您执行这些代码段，一切似乎又恢复正常了。现在您明白为什么我在演示 4 中将此代码区域标记为“推荐实践”了吧。

### 事件修饰符

官方链接 [`event` 关键字 - C# 参考 | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/event)^(¹⁶) 确认您可以将 `public`、`private`、`protected`、`internal`、`protected internal` 或 `private protected` 修饰符应用于事件。同样值得注意的是，事件也可以是 `virtual`、`abstract`、`sealed` 或 `static` 的。

注意

您将在第 4 章中找到关于事件的更多讨论。

## 总结

事件是高级 C# 中令人兴奋的特性之一。使用事件，您可以将通知从代码的一部分发送到另一部分。本章向您展示了多种实现方式，并讨论了事件编程的标准指南。简而言之，本章讨论了以下内容：

*   什么是事件？如何在程序中使用它？
*   如何在程序中使用内置的 `EventHandler` 和 `EventHandler<TEventArgs>`？
*   如何在发送事件时传递数据？
*   如何链接事件？
*   如何将匿名方法用作事件处理程序？

以及更多……



## 练习 2

让我们来解决以下练习。

**E2.1 在演示** 1 **中，你看到了自定义委托的使用。你能使用内置委托编写一个等效的程序吗？**

**E2.2 在演示** 3 **中，你按如下方式声明了事件：**

```
public event EventHandler? ValueChanged;
```

**你能使用 `Action` 委托编写等效的代码吗？**

**E2.3 你能预测以下代码的输出吗？**

```
using static System.Console;
Publisher publisher = new();
// 附加一个事件处理程序
publisher.ValueChanged += delegate (object? sender, EventArgs e)
{
WriteLine($"The flag value is changed in {sender}");
};
publisher.Flag = 1;
class Publisher
{
int flag = 0;
// 声明事件
public event EventHandler? ValueChanged;
public int Flag
{
get { return flag; }
set
{
flag = value;
OnValueChanged();
}
}
protected virtual void OnValueChanged()
{
if (ValueChanged != null)
{
ValueChanged(this, EventArgs.Empty);
}
}
}
```

**E2.4 判断正误：**

**i) 事件依赖委托来完成任务。**

**ii) 你可以将任何方法附加到特定事件上。**

**E2.5 许多私营银行为其精英客户提供特殊服务。然而，客户必须保持健康的余额才能成为精英客户。让我们用一个玩具应用程序来模拟这个场景，该银行仅将 500 美元视为标记某人成为精英客户的最低余额。你知道任何客户都可以进行任意次数的存款（或取款）。假设每次金融交易后，如果账户余额达到 500 美元或以上，银行将通知客户他/她是否是精英客户。**

**以下是一个示例输出，供你参考：**

```
Enter amount (Type exit to quit application):
235.5
Current balance is 235.5
Enter amount (Type exit to quit application):

Current balance is 360.5
Enter amount (Type exit to quit application):
303.7
Current balance is 664.2
Currently, you are an elite customer for us.
Enter amount (Type exit to quit application):

Current balance is 430.2
Enter amount (Type exit to quit application):
120.35
Current balance is 550.55
Currently, you are an elite customer for us.
Enter amount (Type exit to quit application):
exit
```

**你能制作这样一个应用程序吗？**

**作者注：** 为简单起见，你无需过多强调异常处理场景。此外，你可以使用单个方法（例如 `UpdateBalance`）来代替为存款和取款分别使用不同的方法，在取款时传入一个负值即可。不过，这两个假设对你来说都是可选的。

### 练习 2 答案

以下是本章练习的示例解答集。

#### E2.1

通过查看自定义委托的签名，你会发现使用 `Action<int>` 替换其用法很容易。让我展示代码片段（注意旧代码已被注释掉，新代码以粗体显示）：

```
// 前面的代码没有变化
publisher.Flag = 3;
// delegate void ValueChangedEventHandler(int x);
class Publisher
{
int flag = 0;
// 声明事件
// public event ValueChangedEventHandler ValueChanged;
public event Action? ValueChanged;
// 其余代码没有变化
```

**作者注：** 下载项目 Ch3_Ex1.1_UsingGenericActionDelegate 以查看/执行完整程序。

#### E2.2

以下是等效的一行代码：

```
public event Action? ValueChanged;
```

#### E2.3

以下是输出结果：

```
The flag value is changed in Publisher
```

**作者注：** 此代码示例展示了非泛型 `EventHandler` 的用法。注意在调用事件时，你传递了 `EventArgs.Empty`。

#### E2.4

请查看内联答案。

i) 事件依赖委托来完成任务。[**正确**]

ii) 你可以将任何方法附加到特定事件上。[**错误**]

#### E2.5

以下是一个示例应用程序：

```
using static System.Console;
Bank bank = new();
bank.BalanceChanged += BalanceChecker.MarkElite;
string input;
#region 用户输入
try
{
do
{
WriteLine("Enter amount (Type exit to quit application):");
input = ReadLine();
if (input != "exit")
{
bank.UpdateBalance(decimal.Parse(input));
}
} while (input != "exit");
}
catch(Exception e)
{
WriteLine($"Error: {e}");
}
finally
{
// 分离事件
bank.BalanceChanged -= BalanceChecker.MarkElite;
}
#endregion
class BalanceChecker
{
public static void MarkElite(object? sender, BalanceChangedEventArgs e)
{
WriteLine($"Current balance is {e.CurrentBalance}");
if (e.CurrentBalance >= 500.0m)
{
Write($"Currently, you are an elite customer for us.\n");
}
}
}
class BalanceChangedEventArgs : EventArgs
{
public decimal CurrentBalance;
}
class Bank
{
private decimal _balance = 0.0m;
public event EventHandler? BalanceChanged;
// 对于取款，传入负值
public void UpdateBalance(decimal amount)
{
_balance += amount;
OnBalanceChanged(_balance);
}
protected virtual void OnBalanceChanged(decimal currentBalance)
{
BalanceChangedEventArgs data = new()
{
CurrentBalance = currentBalance
};
BalanceChanged?.Invoke(this, data);
}
}
```

脚注 1   2   3   4   5

