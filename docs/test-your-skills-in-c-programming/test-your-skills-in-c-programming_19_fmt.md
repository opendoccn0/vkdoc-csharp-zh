# 11. 事件

对事件的支持被认为是 C# 中最令人兴奋的特性之一。它很有用，因为你可以通过事件从一个代码段向另一个代码段发送通知。这在 GUI 应用程序中很常见，例如，当你填写在线表单或点击提交按钮，然后注意到 UI 中发生了一些有趣的变化（例如，你可能会看到一个弹出消息，提示数据已成功提交）。当你的代码处理事件时，Visual Studio IDE 提供了大量支持。由于这些概念是 C# 的核心，因此最好能学好它们。所以，在我们进入问答环节之前，我建议你阅读以下几点：

- 委托是事件的支柱。请参阅微软在线文档 `https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-implement-custom-event-accessors`，其中指出：“*事件是一种特殊的多播委托，只能从声明它的类内部调用。*” 因此，在学习事件之前，先了解委托对你会有帮助。

- 在事件驱动的程序中，你会注意到一种发布者-订阅者模型，其中一个对象引发一个通知（事件），一个或多个对象监听这些事件。引发事件的对象称为*发送者*（或发布者、广播者），接收事件的对象称为*接收者*（或订阅者）。

- 发送者不关心接收者如何解释事件。发送者也不关心谁在注册或注销以获取它们的事件或通知。

- 你可以将此模型与 Facebook 或 Twitter 联系起来。如果你关注某人，当该人更新其个人资料中的某些内容时，你可以收到通知。如果你不想收到通知，你随时可以取消订阅。简而言之，订阅者可以决定何时开始监听事件以及何时停止监听事件。（用编程术语来说，你可以指定何时注册事件以及何时注销事件。）

- 发布者是包含委托的类型。订阅者通过在发布者的委托上使用 `+=` 来注册自己，并通过在该委托上使用 `-=` 来注销自己。因此，当我们对事件应用 `+=` 或 `-=` 时，它具有特殊含义（换句话说，在这些上下文中，它们不是赋值的快捷方式）。

- 订阅者之间不相互通信。因此，你可以构建一个松散耦合的系统。这通常是事件驱动架构中的一个关键目标。

- 你经常会看到使用内置的 `EventHandler` 委托（或其泛型版本）。这是一个为简单事件预定义的委托。该委托的返回类型为 `void`，并有两个参数：一个可为 null 的对象，即事件的“发送者”，以及一个 `EventArgs` 对象。`EventArgs` 对象存储关于事件本身的一些基本信息。我在此展示其在 Visual Studio 中的定义，供你直接参考：

  `public delegate void EventHandler(object? sender, EventArgs e);`

- 同样有趣的是，为了支持向后兼容性，.NET Framework 中的许多事件都遵循非泛型自定义委托模式。

- 以下是事件声明的示例：

  `public event EventHandler FlagChanged;`

  这简单地表明 `FlagChanged` 是事件的名称，而 `EventHandler` 是对应的委托。

你可以注意到，修饰符不一定是 `public`。你可以为事件选择其他非公共修饰符，例如 `private`、`protected` 和 `internal`。在此上下文中，你还可以使用诸如 `static`、`virtual`、`override`、`abstract`、`sealed` 和 `new` 等关键字。

本章帮助你复习对事件的理解，并讨论以下内容：

- 事件的创建及其使用

- 如何在引发事件时传递数据

- 事件访问器的使用

- 接口事件的使用（隐式和显式）

- 使用事件简化编码

现在，让我们测试一下你对这些主题的理解。

## 理论概念

本节包含关于 C# 事件的理论问答。

### 理解事件

**11.T1 解释一个演示事件使用的简单程序。**

**答案：**

在查看完整程序之前，我希望你先回顾一下接下来的讨论和代码解释。

在声明事件之前，你需要一个委托。但在这个程序中你不会看到委托声明，这是因为我已经使用了预定义的委托 `EventHandler`。以下是事件声明的代码：

```csharp
public event EventHandler? FlagChanged;
```

现在让我们关注实现部分。这里你会看到两个类，`Sender` 和 `Receiver`，以及两个名为 `sender` 和 `receiver` 的对象。你很容易猜到 `sender` 是 `Sender` 类的对象，`receiver` 是 `Receiver` 类的对象。顾名思义，`Sender` 扮演广播者的角色，当你通过公共属性 `Flag` 修改实例值 `_flag` 时，它会引发 `FlagChanged` 事件，如下所示：

```csharp
sender.Flag = 1;
```

`Receiver` 类扮演消费者的角色。它有一个名为 `GetNotification` 的方法。为了从发送者那里获得通知，你会看到使用了以下代码并附有注释说明：

```csharp
// Receiver registers for a notification from the sender
sender.FlagChanged += receiver.GetNotification;
```

一段时间后，接收者不再对从发送者获取进一步通知感兴趣。因此，它使用以下代码取消订阅事件：

```csharp
// Unregistering now
sender.FlagChanged -= receiver.GetNotification;
```

现在的问题是：如何引发这个事件？在旧版代码中，你可能会看到以下引发事件的格式：

```csharp
if (FlagChanged != null)
{
    FlagChanged(this, EventArgs.Empty);
}
```

让我们分析这段代码。它检查事件是否为 null。如果是，则说明没有事件处理程序附加到此事件。这个检查很重要，因为引发没有事件处理程序的事件会导致 `NullReferenceException`（你可以在接下来的程序中注释掉 `if (FlagChanged != null)` 来验证这一点）。

一旦你知道事件有附加的事件处理程序，就可以通过调用该事件并传入委托所需的参数来引发它。例如，在这种情况下，你需要传递发送者的引用（`this`）和一个 `EventArgs` 对象（尽管这里使用了静态的 `EventArgs.Empty` 对象）。

以下是完整程序（请参考注释）：

```
Console.WriteLine("---10.T1---");
Sender sender = new();
Receiver receiver = new();
// Receiver registers for a notification from sender
sender.FlagChanged += receiver.GetNotification;
Console.WriteLine("Setting the flag to 1.");
sender.Flag = 1;
Console.WriteLine("Setting the flag to 2.");
sender.Flag = 2;
// Unregistering now
sender.FlagChanged -= receiver.GetNotification;
Console.WriteLine("Setting the flag to 3.");
// No notifications sent for the receiver now.
sender.Flag = 3;
Console.WriteLine("Setting the flag to 4.");
sender.Flag = 4;

class Sender
{
    private int _flag;
    public int Flag
    {
        get
        {
            return _flag;
        }
        set
        {
            _flag = value;
            OnFlagChanged();
        }
    }
    public event EventHandler? FlagChanged;
    public void OnFlagChanged()
    {
        if (FlagChanged != null)
        {
            FlagChanged(this, EventArgs.Empty);
        }
        // Simplified form:
        // FlagChanged?.Invoke(this, EventArgs.Empty);
    }
}

class Receiver
{
    public void GetNotification(object? sender,
        System.EventArgs e)
    {
        Console.WriteLine($"ALERT: The flag value is changed in the Sender.");
    }
}
```

编译并运行此程序后，你将看到以下输出：

```
Setting the flag to 1.
ALERT: The flag value is changed in the Sender.
Setting the flag to 2.
ALERT: The flag value is changed in the Sender.
Setting the flag to 3.
Setting the flag to 4.
```

**注意点**

从现在开始，为了避免 Visual Studio 提示 `IDE1005 Delegate invocation can be simplified` 的消息，你将看到这段代码的简化版本，如下所示：

```
// Simplified form.
FlagChanged?.Invoke(this, EventArgs.Empty);
```

## 11.T2 我可以为特定事件使用任意方法吗？

**答案：**

不可以。它必须匹配委托的签名。例如，假设 `Receiver` 类有另一个名为 `UnRelatedMethod` 的方法，如下所示：

```
public void UnRelatedMethod()
{
    Console.WriteLine(" An unrelated method. ");
}
```

现在，在之前的演示中，如果你想使用以下语句将此方法附加到 `FlagChanged`：

```
sender.FlagChanged += receiver.UnRelatedMethod; //Error
```

你将收到以下编译时错误：

```
CS0123   No overload for 'UnRelatedMethod' matches delegate 'EventHandler'
```

### 使用事件的不同方面

## 11.T3 使用用户定义的事件访问器有哪些主要好处？

**答案：**

你可以在 11.P3 中看到事件访问器的示例。我在那里写了以下内容：

> *这些事件访问器与属性访问器类似，只是它们被命名为* `add` *和* `remove` *。* *在正常情况下，你不需要提供自定义事件访问器。但当你定义它们时，你就是在指示 C# 编译器不要为你生成默认字段和访问器。*

当你仔细查看这些访问器时，你会明白，*通过*使用这些构造，你*创建*了一个类似属性的委托包装器。因此，你可以更好地控制代码。当你显式实现一个包含事件的接口时，这些访问器也很有用。11.P5 中讨论的程序为你展示了这样一个示例。

## 11.T4 当接口事件具有相同名称时，我的类如何实现多个接口？

**答案：**

是的，这种情况很有趣，你可以遵循显式接口实现技术。但对你来说有一个重要的限制。它规定在这种情况下你需要提供 `add` 和 `remove` 事件访问器。通常，编译器会为你提供这些访问器，但在这种情况下，它无法做到。

## 11.T5 我理解委托是事件的支柱，一般来说，当你编写事件代码并注册和注销这些事件时，你遵循的是观察者设计模式。这个理解正确吗？

**答案：**

设计模式是高级概念，你可以参考《C# 设计模式》（第 2 版）一书来了解更多。但如果你已经了解它们，那么这个问题的答案是肯定的。

## 11.T6 在一些事件驱动程序中，我看到了 `new` 关键字。这是做什么用的？

**答案：**

首先要理解的是，在本章中，我使用了注册事件的简写形式。例如，在 11.T1 中，当我注册事件时，你看到了以下代码行：

```
sender.FlagChanged += receiver.GetNotification;
```

现在，如果你回想起第 10 章中在委托上下文中使用的简写形式，你可以理解你可以编写等效的代码如下：

```
sender.FlagChanged += new EventHandler(receiver.GetNotification);
```

考虑另一种情况，你的发送者类包含一个密封事件。在这种情况下，你无法在派生类中修改该事件。相反，派生类可以使用 `new` 关键字来表明它没有重写基类事件。

## 11.T7 我理解 `EventHandler` 是一个预定义的委托。但在很多地方，我看到人们广泛使用术语 *事件处理程序*。它有什么特殊的含义吗？

**答案：**

简单来说，事件处理程序是一个过程，你决定当特定事件被触发时（例如，当用户在 GUI 应用程序中点击按钮时）要做什么。需要注意的是，你的事件可以有多个处理程序，同时，处理事件的方法也可以动态更改。在本章中，你会看到一些程序片段，它们会给你带来这种概念；它们展示了事件如何工作，特别是接收者类如何处理它们。但如果你使用像 Visual Studio 中的 Windows 窗体设计器这样的现成构造，你可以轻松地编写事件代码。

## 编程技能

使用以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提到命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 使用内置事件

## 11.P1 你能编译以下代码吗？

```
Sender sender = new();
// 从现在开始，Sender 将接收自己的通知。
sender.FlagChanged += sender.SelfNotification;
Console.WriteLine("将标志设置为 1。");
sender.Flag = 1;
Console.WriteLine("将标志设置为 2。");
sender.Flag = 2;
class Sender
{
private int _flag;
public int Flag
{
get
{
return _flag;
}
set
{
_flag = value;
OnFlagChanged();
}
}
public event EventHandler? FlagChanged;
public void OnFlagChanged()
{
FlagChanged?.Invoke(this, EventArgs.Empty);
}
public void SelfNotification(object? sender, System.EventArgs e)
{
Console.WriteLine($"个人提醒：标志变为 {_flag}。");
}
}
```

**答案：**

是的，这段代码可以成功编译和运行。你将得到以下输出：

```
将标志设置为 1。
个人提醒：标志变为 1。
将标志设置为 2。
个人提醒：标志变为 2。
```

**解释：**

这个程序演示了发送者也可以发送自我通知。

### 使用事件传递数据

**11.P2 预测以下代码段的输出：**

```
Sender sender = new();
Receiver receiver = new();
// 接收者从发送者注册通知
sender.FlagChanged += receiver.GetNotification;
Console.WriteLine("将标志设置为 1。");
sender.Flag = 1;
Console.WriteLine("将标志设置为 2。");
sender.Flag = 2;
// 使用此类传递事件参数。
class FlagEventArgs
{
int _currentFlag;
public int CurrentFlag
{
get { return _currentFlag; }
set { _currentFlag = value; }
}
}
class Sender
{
public delegate void FlagChangedEventHandler(object?
sender, FlagEventArgs eventArgs);
public event FlagChangedEventHandler? FlagChanged;
private int _flag;
public int Flag
{
get
{
return _flag;
}
set
{
_flag = value;
OnFlagChanged();
}
}
public void OnFlagChanged()
{
FlagEventArgs flagEventArgs = new ();
flagEventArgs.CurrentFlag = _flag;
FlagChanged?.Invoke(this, flagEventArgs);
}
}
class Receiver
{
public void GetNotification(object? sender, FlagEventArgs e)
{
Console.WriteLine($"提醒：标志值已更改为 {e.CurrentFlag}。");
}
}
```

**答案：**

这段代码可以成功编译和运行。你将得到以下输出：

```
将标志设置为 1。
提醒：标志值已更改为 1。
将标志设置为 2。
提醒：标志值已更改为 2。
```

**解释：**

这个程序使用了一个自定义委托，并向你展示了如何向事件传递数据。同样重要的是要注意，你通常从 `EventArgs` 类派生子类来实现这一点。

**附加说明：**

如果你想在程序中使用内置委托，你可以替换以下两行代码：

```
public delegate void FlagChangedEventHandler(object? sender,
FlagEventArgs eventArgs);
public event FlagChangedEventHandler? FlagChanged;
```

用这一行代码：

```
public event Action? FlagChanged;
```

来获得相同的输出。在这种情况下，内置的 `Action` 委托使你的编程变得简单。

但我最喜欢的方法是使用 `Event` 委托的泛型版本。这个委托有以下定义：

```
public delegate void EventHandler(object? sender,
TEventArgs e);
```

为什么这很有用？因为它很有用，因为使用这个泛型版本也可以帮助我获得相同的输出，并且这一行代码可以替换（注释中显示的）两行代码，如下所示：

```
//public delegate void FlagChangedEventHandler(object? sender,
FlagEventArgs eventArgs);
//public event FlagChangedEventHandler? FlagChanged;
public event EventHandler? FlagChanged;
```

### 事件访问器

**11.P3 预测以下代码段的输出：**

```
Sender sender = new();
Receiver receiver = new();
// Receiver 向 sender 注册通知
Console.WriteLine("正在注册通知事件。");
sender.FlagChanged += receiver.GetNotification;
Console.WriteLine("将标志设置为 1。");
sender.Flag = 1;
Console.WriteLine("正在注销事件。");
sender.FlagChanged -= receiver.GetNotification;
class FlagEventArgs
{
int _currentFlag;
public int CurrentFlag
{
get { return _currentFlag; }
set { _currentFlag = value; }
}
}
class Sender
{
public delegate void FlagChangedEventHandler(object?
sender, FlagEventArgs eventArgs);
private event FlagChangedEventHandler? InnerFlagChanged;
public event FlagChangedEventHandler? FlagChanged
{
add
{
Console.WriteLine("add 访问器的入口点。");
InnerFlagChanged += value;
}
remove
{
InnerFlagChanged -= value;
Console.WriteLine("remove 访问器的出口点。");
}
}
private int _flag;
public int Flag
{
get
{
return _flag;
}
set
{
_flag = value;
OnFlagChanged();
}
}
public void OnFlagChanged()
{
FlagEventArgs flagEventArgs = new();
flagEventArgs.CurrentFlag = _flag;
InnerFlagChanged?.Invoke(this, flagEventArgs);
}
}
class Receiver
{
public void GetNotification(object? sender, FlagEventArgs e)
{
Console.WriteLine($"\n 警报：标志值已更改为 {e.CurrentFlag}。");
}
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
正在注册通知事件。
add 访问器的入口点。
将标志设置为 1。
警报：标志值已更改为 1。
正在注销事件。
remove 访问器的出口点。
```

**附加说明：**

此程序向你展示了事件访问器在程序中的使用。我希望你注意此程序的其他一些典型要点。首先，注意以下行中私有事件的名称：

```
private event FlagChangedEventHandler? InnerFlagChanged;
```

Visual Studio IDE 建议你也使用 Pascal 命名法来命名私有事件。因此，我相应地对其进行了命名。

泛型编程爱好者可以使用内置的 `Action` 委托（而不是使用此程序中显示的自定义委托）来产生相同的输出。你可以参考以下代码段作为示例：

```
// public delegate void FlagChangedEventHandler(object?
sender, FlagEventArgs eventArgs);
// private event FlagChangedEventHandler? InnerFlagChanged;
// public event FlagChangedEventHandler? FlagChanged
private event Action? InnerFlagChanged;
public event Action? FlagChanged
{
add
{
// 其余代码已省略
```

这些事件访问器类似于属性访问器，只是它们被命名为 `add` 和 `remove`。之前我告诉过你，在正常情况下，你不需要提供自定义事件访问器。但你可以定义它们，以指示 C# 编译器不要为你的程序生成默认字段和访问器。

为了验证这一点，请考虑程序 11.P1，其中你没有指定这些访问器。但是，在 IL 代码中，你可以看到 `add_<EventName>` 和 `remove_<EventName>` 的存在。图 11-1 显示了一个部分快照。

![](img/527480_1_En_11_Fig1_HTML.jpg)

一个 20 行的代码。箭头指向第 15 行和第 17 行，它们分别以 `add` 和 `remove` 开头，后跟下划线、flag changed、冒号、void、左括号、class、左方括号、system、点、runtime、右方括号、system、点、event handler、右括号。

**图 11-1** 程序 11.P1 的 IL 代码部分快照

**记住要点**

[`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-implement-custom-event-accessors`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-implement-custom-event-accessors) 上的文档说明如下：

> 虽然你可以在访问器内替换任何代码，但我们建议你在添加或移除新的事件处理程序方法之前锁定该事件。

通常，锁定操作开销较大。为了使这些示例简单，我在本章中忽略了此建议。

### 接口事件

**11.P4 预测以下代码段的输出：**

```
Sender sender = new ();
Receiver receiver = new();
// Receiver 向 sender 注册通知
sender.FlagChanged += receiver.GetNotification;
Console.WriteLine("将标志设置为 1。");
sender.Flag = 1;
Console.WriteLine("将标志设置为 2。");
sender.Flag = 2;
// 现在注销
sender.FlagChanged -= receiver.GetNotification;
interface ISender
{
event EventHandler? FlagChanged;
}
class Sender:ISender
{
private int _flag;
public int Flag
{
get
{
return _flag;
}
set
{
_flag = value;
OnFlagChanged();
}
}
public event EventHandler? FlagChanged;
public void OnFlagChanged()
{
FlagChanged?.Invoke(this, EventArgs.Empty);
}
}
class Receiver
{
public void GetNotification(object? sender, System.EventArgs e)
{
Console.WriteLine($"警报：Sender 中的标志值已更改。");
}
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
将标志设置为 1。
警报：Sender 中的标志值已更改。
将标志设置为 2。
警报：Sender 中的标志值已更改。
```

**解释：**

与实现接口方法或属性类似，此程序实现了一个接口事件。

**11.P5 预测以下代码段的输出：**

```
Sender sender = new();
Receiver receiver = new();
// Receiver 向 sender 注册通知
((ISender)sender).FlagChanged += receiver.GetNotification;
Console.WriteLine("将标志设置为 1。");
sender.Flag = 1;
Console.WriteLine("将标志设置为 2。");
sender.Flag = 2;
// 现在注销
((ISender)sender).FlagChanged -= receiver.GetNotification;
interface ISender
{
event EventHandler? FlagChanged;
}
class Sender : ISender
{
private int _flag;
public int Flag
{
get
{
return _flag;
}
set
{
_flag = value;
OnFlagChanged();
}
}
private event EventHandler? FlagChanged;
event EventHandler? ISender.FlagChanged
{
add
{
Console.WriteLine(" add 访问器的入口点。");
FlagChanged += value;
}
remove
{
FlagChanged -= value;
Console.WriteLine(" remove 访问器的出口点。");
}
}
public void OnFlagChanged()
{
FlagChanged?.Invoke(this, EventArgs.Empty);
}
}
class Receiver
{
public void GetNotification(object? sender,
System.EventArgs e)
{
Console.WriteLine($"警报：Sender 中的标志值已更改。");
}
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
 add 访问器的入口点。
将标志设置为 1。
警报：Sender 中的标志值已更改。
将标志设置为 2。
警报：Sender 中的标志值已更改。
 remove 访问器的出口点。
```

**解释：**

这次你显式地实现了接口。

### 附加题

**11.P6 以下代码能否编译通过？**

```
Sender sender = new();
Receiver receiver = new();
// 接收者向发送者注册通知
sender.FlagChanged += receiver.GetNotification;
Console.WriteLine("将标志设置为 5。");
sender.Flag = 5;
Console.WriteLine("将标志设置为 7。");
sender.Flag = 7;
// 使用此类传递事件参数
class FlagEventArgs:System.EventArgs
{
int _currentFlag;
public int CurrentFlag
{
get { return _currentFlag; }
set { _currentFlag = value; }
}
}
class Sender
{
public event EventHandler? FlagChanged;
private int _flag;
public int Flag
{
get
{
return _flag;
}
set
{
_flag = value;
OnFlagChanged();
}
}
public void OnFlagChanged()
{
FlagEventArgs flagEventArgs = new();
flagEventArgs.CurrentFlag = _flag;
FlagChanged?.Invoke(this, flagEventArgs);
}
}
class Receiver
{
public void GetNotification(object? sender,FlagEventArgs e)
{
Console.WriteLine($"警报：标志值已更改为 {e.CurrentFlag}。");
}
}
```

**答案：**

可以，这段代码能够成功编译并运行。你将得到以下输出：

```
Setting the flag to 5.
ALERT: The flag value is changed to 5.
Setting the flag to 7.
ALERT: The flag value is changed to 7.
```

**补充说明：**

该程序展示了一种常见的事件驱动编程模式。请注意，`FlagEventArgs` 派生自 `System.EventArgs`，并且我使用了泛型版本的 `EventHandler` 委托来传递事件数据。

**11.P7 以下代码能否编译通过？**

```
class FlagEventArgs
{
    int _currentFlag;
    public int CurrentFlag
    {
        get { return _currentFlag; }
        set { _currentFlag = value; }
    }
}
abstract class ParentSender
{
    public abstract event EventHandler? FlagChanged;
}
class Sender : ParentSender
{
    public override event EventHandler? FlagChanged;
    // 其余代码省略
}
// 接收者类及其他代码省略
```

**答案：**

可以。我之前提到过，你可以使用不同的关键字来标记事件，例如 `static`、`virtual`、`override`、`abstract`、`sealed` 和 `new`。

**11.P8 预测以下代码段的输出结果：**

```
class FlagEventArgs : EventArgs
{
    int _currentFlag;
    public int CurrentFlag
    {
        get { return _currentFlag; }
        set { _currentFlag = value; }
    }
}
class ParentSender2
{
    public virtual event EventHandler? FlagChanged;
}
class ParentSender3 : ParentSender2
{
    public sealed event EventHandler? FlagChanged;
}
// 接收者类及其他代码省略
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0238   'ParentSender3.FlagChanged' 无法密封，因为它不是重写
```

**解释：**

该错误信息已不言自明。以下代码行可以消除此编译时错误：

```
public override sealed event EventHandler? FlagChanged;
```