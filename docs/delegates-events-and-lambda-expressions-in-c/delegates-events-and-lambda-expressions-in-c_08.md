# 4. 补充内容

在完成本书前三章后，我假设你对在 C# 编程中使用委托、事件和 lambda 表达式有了相当的了解。本章提供一些补充材料，并进一步探讨委托和事件。此外，还针对你之前看到的一些演示提供了深入的讨论和替代实现。让我们开始吧。

## 关于委托的更多内容

当委托实例指向一个方法时，委托类型的签名和目标方法的签名不必完全匹配。要理解委托的兼容性，了解其底层概念至关重要。在回答第一章的 Q1.​2 时，我提到了协变和逆变。让我们详细探讨它们。

### 协变

官方文档 [委托中的变体 - C# | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-delegates)^(²¹) 指出：

> *……你不仅可以向委托分配签名匹配的方法，还可以分配返回更多派生类型的方法……*

这就是协变。你可以看到它讨论的是**返回类型兼容性**。让我们通过一个简单的程序来检验协变。

在接下来的演示中，你将看到一个 `Vehicle` 类，它有一个名为 `GetVehicle` 的方法，如下所示：

```
class Vehicle
{
public Vehicle GetVehicle()
{
WriteLine("Returning a vehicle.");
return this;
}
}
```

由于 `GetVehicle` 方法的返回类型是 `Vehicle`，以下赋值不会引起任何问题：

```
Func vehicleDelegate = vehicle.GetVehicle;
```

**作者注**：在这行代码中，`vehicle` 是一个 `Vehicle` 对象。

现在，假设有另一个名为 `Bus` 的类，它派生自 `Vehicle` 类。其结构如下：

```
class Bus:Vehicle
{
public Bus GetBus()
{
WriteLine("Returning a bus.");
return this;
}
}
```

你可以看到 `GetBus` 方法的返回类型是 `Bus`，而不是 `Vehicle`。但是，由于 `Bus` 类派生自 `Vehicle` 类，协变允许你进行以下赋值：

```
vehicleDelegate = bus.GetBus;
```

**作者注：** 在这行代码中，`bus` 是一个 `Bus` 对象。

#### 演示 1

现在是时候看一个完整的程序了，如下所示：

```
using static System.Console;
Vehicle vehicle = new();
Bus bus = new();
// Assigning a method with a matching signature
Func vehicleDelegate = vehicle.GetVehicle;
_ = vehicleDelegate();
// Covariance allows the following assignment
vehicleDelegate = bus.GetBus;
_=vehicleDelegate();
// The vehicle class and the Bus class are placed here
// These are not shown to avoid repetitions.
```

**作者注：** 你可以下载 Ch4_Demo1_Covariance 项目来执行完整的程序。

#### 输出

执行此程序后，你将看到以下输出：

```
Returning a vehicle.
Returning a bus.
```

**作者注：** 我在本例中使用了内置的 `Func` 委托。你也可以使用自定义委托来检验协变。我已将替代代码注释在 Ch2_Demo1_Covariance 项目中，你可以从 Apress 网站下载。

#### 问答环节

**Q4.1 当我在 Visual Studio 中检查 Func<Vehicle> 时，我看到以下内容：**

```
public delegate TResult Func() where TResult : allows ref struct;
```

**这里的 "out" 参数起什么作用？**

`out` 关键字可以在两种不同的上下文中使用：

*   它可以作为参数修饰符使用。
*   它可以用于接口和委托的泛型类型参数声明中。这种情况确认了类型参数是协变的。

现在你明白了，在我们的示例中，返回类型是协变的。

**作者注：** 官方链接 [`https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/out`](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/out) 总结了 `out` 参数的有用场景和限制。



### 逆变

你已了解可以将签名匹配的方法分配给委托。你也学习了协变允许你分配返回更多派生类型的方法。现在你将学习逆变，它允许你分配接受更少派生类型参数的方法。让我们来探讨这一点。

在接下来的示例中，你将看到两个类，其中 `ElectricCar` 类派生自 `Car` 类。`Car` 类有一个名为 `Describe` 的方法，如下所示：

```
public void Describe(Car car)
{
WriteLine($"这辆 {car} 能以 100 英里/小时的速度行驶。");
}
```

`ElectricCar` 类有一个名为 `DisplayFeature` 的方法，如下所示：

```
public void DisplayFeature(ElectricCar ecar)
{
WriteLine($"这是一辆 {ecar}");
}
```

由于 `DisplayFeature` 方法的返回类型是 `void`，你可以毫无问题地执行以下赋值（`electricCar` 是一个 `ElectricCar` 实例）：

```
Action vehicleDelegate = electricCar.DisplayFeature;
```

然而，你能将 `Car` 类的 `Describe` 方法赋值给 `vehicleDelegate` 吗？**答案是肯定的。** 尽管 `Describe` 方法接受一个比 `ElectricCar` 派生程度更低的 `Car` 参数，但逆变允许这种赋值。因此，你会发现以下赋值没有问题（`car` 是一个 `Car` 实例）：

```
vehicleDelegate = car.Describe; // 正确
```

#### 演示 2

让我们看一个完整的程序，如下所示：

```
using static System.Console;
Car car = new();
ElectricCar electricCar = new();
// 分配一个签名匹配的方法
Action vehicleDelegate = electricCar.DisplayFeature;
vehicleDelegate(electricCar);
// 逆变允许以下赋值
vehicleDelegate = car.Describe; // 正确
class Car
{
public void Describe(Car car)
{
WriteLine($"这辆 {car} 能以 100 英里/小时的速度行驶。");
}
public override string ToString()
{
return "汽车";
}
}
class ElectricCar : Car
{
public void DisplayFeature(ElectricCar ecar)
{
WriteLine($"这是一辆 {ecar}");
}
public override string ToString()
{
return "电动汽车";
}
}
```

#### 输出

执行此程序后，你将看到以下输出：

```
这是一辆 电动汽车
这辆 电动汽车 能以 100 英里/小时的速度行驶。
```

#### 分析

请注意，在以下代码中：

```
// 逆变允许以下赋值
vehicleDelegate = car.Describe; // 正确
vehicleDelegate(electricCar);
```

`Action<ElectricCar>` 实例（`vehicleDelegate`）期望一个接受 `ElectricCar` 实例的方法。然而，它被分配了 `Describe` 方法，该方法接受一个更通用的 `Car` 类型（换句话说，`Describe` 方法接受一个基类型参数）。为什么编译器允许这样做？这是安全的。由于 `Describe` 可以处理任何 `Car` 实例，因此它处理 `ElectricCar` 实例时不会有任何困难。

你理解 `car.Describe(Car car)` 匹配 `Action<Car>`。但我们将其赋值给了 `Action<ElectricCar>`。然而，这段代码能够编译，**因为 Action<T> 在 T 上是逆变的（in T）**。

**注意事项**

如果你仔细分析委托中的协变和逆变，你会理解这些要点让你想起了普通的多态行为。例如，在面向接口编程时，你经常调用一个方法并返回一个比你预期更具体的类型。同样常见的是，在调用方法时，你可以提供比方法参数类型更具体的参数。因此，委托支持这一概念也就不足为奇了。

#### 问答环节

**Q4.2 当我在 Visual Studio 中检查 `Action<ElectricCar>` 时，我看到以下内容：**

```
public delegate void Action(T obj) where T : allows ref struct;
```

**这里的 "in" 参数起什么作用？**

`in` 关键字可以在许多不同的上下文中使用（例如作为参数修饰符、在 `foreach` 语句中、在 LINQ 查询中，以及作为泛型委托和接口中的泛型类型参数）。然而，在此示例中，`in` 关键字用于指示参数类型是逆变的。

**作者注：** 官方链接 [`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/in`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/in) 总结了 `in` 参数的用法。

**Q4.3 在检查协变和逆变时，你在两个演示中都使用了内置的 Func 和 Action 委托。这是有意为之吗？**

通过使用内置委托，我可以避免声明自定义委托并缩短代码。

**Q4.4 如果我将它们替换为自定义委托，会看到相同的结果吗？**

是的，使用自定义委托，你会看到相同的输出。我将这些替代代码保留在注释中。如果你下载项目——**Ch4_Demo1_Covariance** 和 **Ch2_Demo2_Contravariance**，你也可以看到替代实现。

**要点记忆**

C# 为引用类型提供变体支持，但不为值类型提供。这就是为什么当类型参数是引用类型时，泛型类型、委托和数组之间的隐式转换是可能的。

## 关于事件的更多内容

你已在第 2 章学习了事件处理。在第 3 章中，你还使用 lambda 表达式订阅了事件。现在你将学习更多关于它们的内容。



### 事件访问器

在第 2 章中，你已看到我在每个演示中声明事件。不妨以第 2 章的演示 2 为例，我在 Publisher 类中声明事件如下：

```
public event ValueChangedEventHandler? ValueChanged;
```

为了详细探究这行代码，让我们查看 IL 代码（注意以粗体显示的关键部分）。

**作者注：** 为了展示 IL 代码，我使用了在线工具 SharpLab（[`https://sharplab.io/`](https://sharplab.io/)）。

```
// 部分代码
internal class Publisher
{
private int flag;
[CompilerGenerated]
private ValueChangedEventHandler m_ValueChanged;
// 其他代码
public event ValueChangedEventHandler ValueChanged
{
[CompilerGenerated]
add
{
ValueChangedEventHandler valueChangedEventHandler = this.ValueChanged;
while (true)
{
ValueChangedEventHandler valueChangedEventHandler2 =
valueChangedEventHandler;
ValueChangedEventHandler value2 = (ValueChangedEventHandler)
Delegate.Combine(valueChangedEventHandler2, value);
valueChangedEventHandler = Interlocked.CompareExchange(ref
this.ValueChanged, value2, valueChangedEventHandler2);
if ((object)valueChangedEventHandler == valueChangedEventHandler2)
{
break;
}
}
}
[CompilerGenerated]
remove
{
ValueChangedEventHandler valueChangedEventHandler = this.ValueChanged;
while (true)
{
ValueChangedEventHandler valueChangedEventHandler2 =
valueChangedEventHandler;
ValueChangedEventHandler value2 = (ValueChangedEventHandler)
Delegate.Remove(valueChangedEventHandler2, value);
valueChangedEventHandler = Interlocked.CompareExchange(ref
this.ValueChanged, value2, valueChangedEventHandler2);
if ((object)valueChangedEventHandler == valueChangedEventHandler2)
{
break;
}
}
}
// 其他代码
```

这段 IL 代码表明，当你编写：

```
public event ValueChangedEventHandler? ValueChanged;
```

时，会发生以下情况：

*   编译器会创建一个私有委托字段和一对名为`add`和`remove`的公共事件访问器。

*   它确保你操作的是多播委托（参见`Combine`和`Remove`方法的存在）。

*   编译器确保线程安全（参见`Interlocked`类的使用）。

注意要点

使用属性时，你会用到`get`和`set`访问器。现在你可以看到，使用事件时，会用到`add`和`remove`访问器。

了解这些信息后，你可以通过显式实现事件访问器和锁定机制，为第 2 章的演示 2 编写替代实现。让我们在下面的演示中看看这段替代代码。

#### 演示 3

以下是第 2 章演示 2 的替代程序，关键更改以粗体显示（我将旧代码保留在注释中）：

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
// 以下行曾用于第 2 章的演示 2
// public event ValueChangedEventHandler? ValueChanged;
#region 使用显式访问器的替代代码
private readonly object _lockObject = new();
private event ValueChangedEventHandler? _valueChanged;
public event ValueChangedEventHandler? ValueChanged
{
add
{
lock (_lockObject)
{
_valueChanged += value;
}
}
remove
{
lock (_lockObject)
{
_valueChanged -= value;
}
}
}
#endregion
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
// if (ValueChanged != null)
// {
//    ValueChanged(this, e);
// }
// 简化形式：
// ValueChanged?.Invoke(this, e);
_valueChanged?.Invoke(this, e);
}
}
class Subscriber
{
internal static void HandleFlagValueChanged(object? sender, FlagChangedEventArgs e)
{
WriteLine($"The flag value in {sender} is changed to {e.Flag}");
}
}
```

#### 输出

再次运行此程序时，你将看到以下输出：

```
The flag value in Publisher is changed to 1
The flag value in Publisher is changed to 2
```

#### 问答环节

**问 4.5 使用用户定义事件访问器的主要好处是什么？**

在一些典型的边界情况中，例如提供自定义行为或实现显式接口事件时，你会发现它的用处。本章的演示 4 对此进行了典型案例分析。

### 接口事件

接口可以声明事件。让我给你看一个例子。在前一个演示中，我向你展示了第 2 章演示 2 的替代程序。这次，让我修改第 2 章的演示 3，并仅向你展示更改部分（以粗体显示）：

```
// 程序前面的部分没有变化
interface IPublisher
{
event EventHandler? ValueChanged;
}
class Publisher:IPublisher
{
int flag = 0;
// 声明事件
public event EventHandler? ValueChanged;
// 程序的其余部分没有变化
```

运行此修改后的程序后，你将看到相同的输出：

```
The flag value in Publisher is changed to 1
The flag value in Publisher is changed to 2
```

**作者注：** 你可以下载项目**Ch4_InterfaceEvents**来执行完整程序。

**有时你的类可能继承自多个接口。在典型情况下，每个接口可能包含同名的事件。在这种情况下，你可以显式实现这些接口。** 然而，在为事件编写显式接口实现时，你必须为`add`和`remove`访问器提供实现。让我们看看下面的演示。

**作者注：** 由于编译器通常会自动提供`add`和`remove`访问器，你无需自行定义。但是，如果你自行定义，编译器将不会生成它们。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


#### 演示 4

该程序具有以下特点：

*   有两个接口，分别名为 `IBefore` 和 `IAfter`。每个接口都声明了一个名为 `ValueChanged` 的事件。

*   这两个事件需要在不同的时间触发。一个事件应在更改值（名为 `flag`）之前触发，另一个事件应在 `Publisher` 类内部更改值之后触发。

*   `Publisher` 类同时实现了 `IBefore` 和 `IAfter` 接口。

*   如前所述，在这种情况下，你需要为**至少一个事件**提供显式接口实现。因此，我任意决定显式实现 `IBefore` 接口。

*   `Subscriber` 类中有两个方法来处理这些事件。

现在让我们看一下示例实现。

```
using System.Text;
using static System.Console;
Publisher publisher = new();
IBefore before = publisher;
IAfter after = publisher;
// 附加事件处理程序
before.ValueChanged += Subscriber.HandleFlagValueChangedBefore;
after.ValueChanged += Subscriber.HandleFlagValueChangedAfter;
publisher.Flag = 1;
publisher.Flag = 2;
// 分离事件处理程序
before.ValueChanged -= Subscriber.HandleFlagValueChangedBefore;
after.ValueChanged -= Subscriber.HandleFlagValueChangedAfter;
publisher.Flag = 3;
// 使用主构造函数特性（C#12 及更高版本）
class FlagChangedEventArgs(int flag) : EventArgs
{
public int Flag { get; } = flag;
}
interface IBefore
{
event EventHandler? ValueChanged;
}
interface IAfter
{
event EventHandler? ValueChanged;
}
class Publisher : IBefore, IAfter
{
int flag = 0;
private readonly object _lockObject = new();
// 需要处理每个接口的事件
// 在这种情况下，你需要为至少一个事件提供显式接口
// 实现。
// 我任意决定为 IBefore 接口执行此操作
private event EventHandler? _beforeValueChanged;
public event EventHandler? ValueChanged;
event EventHandler? IBefore.ValueChanged
{
add
{
lock (_lockObject)
{
_beforeValueChanged += value;
}
}
remove
{
lock (_lockObject)
{
_beforeValueChanged -= value;
}
}
}
public int Flag
{
get { return flag; }
set
{
OnBeforeValueChanged(new FlagChangedEventArgs(flag));
flag = value;
OnAfterValueChanged(new FlagChangedEventArgs(flag));
}
}
protected virtual void OnBeforeValueChanged(FlagChangedEventArgs e)
{
_beforeValueChanged?.Invoke(this, e);
}
protected virtual void OnAfterValueChanged(FlagChangedEventArgs e)
{
ValueChanged?.Invoke(this, e);
}
}
class Subscriber
{
internal static void HandleFlagValueChangedBefore(object? sender, FlagChangedEventArgs e)
{
WriteLine($"The flag value in {sender} is about to be changed from {e.Flag}");
}
internal static void HandleFlagValueChangedAfter(object? sender, FlagChangedEventArgs e)
{
WriteLine($"The flag value in {sender} is changed to {e.Flag}");
}
}
```

#### 输出

执行程序后，你应该会看到以下输出：

```
The flag value in Publisher is about to be changed from 0
The flag value in Publisher is changed to 1
The flag value in Publisher is about to be changed from 1
The flag value in Publisher is changed to 2
```

### GUI 应用程序中的事件

图形用户界面（GUI）易于交互。GUI 应用程序可以包含按钮、文本框、菜单和标签（以及更多项目）等图形元素，以简化用户体验。这些应用程序是高度事件驱动的。

有许多常见的框架可用于创建 GUI 应用程序，例如 Windows Forms (WinForms)、Windows Presentation Foundation (WPF) 和 Multi-platform App UI (MAUI)。你可能熟悉其中一种或多种。由于 GUI 应用程序是高度事件驱动的，让我们创建一个 WinForms 应用程序并分析其代码。

#### 演示 5

为简化讨论，我们假设应用程序将显示一个包含单个按钮的表单，当你单击该按钮时，将出现一个消息框，其中包含文本“Hello, reader!”。如果你是 WinForms 新手，以下是步骤的快速摘要（如果你已经熟悉，可以跳过此部分）：

![软件开发环境中按钮属性窗口的截图。该按钮名为“button1”，类型为“System.Windows.Forms.Button”。属性包括 DataBindings，名称设置为“button1”，AccessibleRole 设置为“Default”。Size 为“112, 34”，TabIndex 为“0”，TabStop 为“True”，Text 属性设置为“Test”，TextAlign 设置为“MiddleCenter”。](img/670469_1_En_4_Fig1_HTML.jpg)

图 4-1

添加到表单的按钮的 Name 和 Text 属性

*   使用“Windows Forms App”模板创建一个新项目。为项目命名，选择存储位置，并选择合适的框架。例如，我将项目命名为 **Ch4_Demo5_WinFormApp**，将其存储在与本章其他项目相同的位置，并在构建此应用程序时选择了 **.NET 10.0 (Preview)**。

*   从工具箱中，将一个按钮拖到表单上。将控件名称保留为 **button1**，但将其 Text 属性更改为 **“Test”**。为方便你快速参考，我从 Visual Studio 中截取了上述设置，并在下图中显示（图 4-1）：

![一个基本应用程序窗口的截图，标题为“Form1”，中心有一个包含单词“Test”的小文本框。窗口右上角有标准的最小化、最大化和关闭按钮。界面简单，背景为浅灰色。](img/670469_1_En_4_Fig2_HTML.jpg)

图 4-2

在 Form1 上放置“Test”按钮

*   现在表单可能看起来像下面这样（**参见** **图** **4-2**）：

![开发环境中 Windows Forms 应用程序的截图。左侧显示一个标有“Form1”的表单，上面有一个标有“Test”的按钮。右侧显示解决方案资源管理器和属性面板。解决方案资源管理器列出了项目和文件，突出显示了“Ch4_Demo4”。属性面板显示了“Button1”的详细信息，包括一个标有“TestBtnClickHandler”的操作。一个箭头从按钮指向处理程序名称，表示单击事件关联。](img/670469_1_En_4_Fig3_HTML.jpg)

图 4-3

将 Click 事件名称设置为 `TestBtnClickHandler`

*   选择此按钮，打开 **Properties** 窗口，然后单击 **Events** 按钮。将 Click 事件命名为 `TestBtnClickHandler`（按照下图中箭头提示操作）。**现在它可能看起来像下面这样（**参见 **图** **4-3**）：

*   双击 **‘Test’** 按钮，这将打开 **Form1.cs** 文件，你会看到方法模板已为你准备好。让我们为事件处理程序编写以下代码（以粗体显示）。

    ```
    private void TestBtnClickHandler(object sender, EventArgs e)
    {
    MessageBox.Show("Hello, reader!");
    }
    ```

*   保存更改。

#### 输出

现在运行应用程序时，如果你单击 **Test** 按钮，你将看到消息框中的消息：Hello, reader! 如图 **4-4** 所示。

![一个简单应用程序窗口的截图，标题为“Form1”，中心有一个标有“Test”的按钮。一个弹出消息框显示文本“Hello, reader!”，并带有一个“OK”按钮。背景显示了一个开发环境界面，带有“Call Stack”面板和“No issues found”消息。](img/670469_1_En_4_Fig4_HTML.jpg)

图 4-4

单击 Test 按钮时来自 Visual Studio 的输出快照



#### 分析

如果分析代码，你会发现声明了以下事件：

```
public event EventHandler? Click;
```

并且完成了事件注册：

```
button1.Click += TestBtnClickHandler;
```

可以看到，事件处理的基本步骤也在这个 GUI 应用程序中实现了。

本书到此结束。祝你编码愉快！

## 总结

本章讨论了以下内容：

*   C# 如何在委托中支持协变和逆变？

*   如何使用自定义事件访问器，以及它们在何时有用？

*   如何实现接口事件？

*   事件在 WinForms 应用程序中如何工作？

以及更多内容……

## 练习 4

让我们来解决以下练习。

提醒

你可以假设在每个代码片段之前都添加了以下代码行：**using static System.Console;**

**E4.1 你能编译以下代码吗？**

```
Func add = Sum;
WriteLine(add(12, 13));
string Sum(int a, int b) => $"{a} + {b} = {a+b}";
```

**E4.2 你能编译以下代码吗？**

```
Func display = PrintInfo;
WriteLine(display("Hi"));
string PrintInfo(object o)
{
return $"'{o}' is of type: {o.GetType().Name}";
}
```

**E4.3 你能编译以下代码吗？**

```
Func display = PrintInfo;
// 其他代码（如果有）
string PrintInfo(object o)
{
return $"'{o}' is of type: {o.GetType().Name}";
}
```

**E4.4 你能编译以下代码吗？**

```
using static System.Console;
Func display = PrintInfo1;
display += PrintInfo2;
WriteLine(display("hello"));
string PrintInfo1(string s)
{
return "This is a beautiful day";
}
string PrintInfo2(object o)
{
return $"{o} is of type: {o.GetType().Name}";
}
```

**E4.5** 通常，在执行长时间运行的方法时，我们希望监控其进度。你能实现这样一个应用程序吗？当然可以！要构建它，你可以同时使用委托和事件。既然你已经完成了本书的学习，我希望你使用**委托**来报告进度，并使用**事件**来发出完成信号。当执行完成时，应用程序应通过调用一个事件来向调用者表示祝贺。试试看！

以下是我示例实现的一个输出，你将在本章末尾看到：

```
20% of the work is done.
40% of the work is done.
60% of the work is done.
80% of the work is done.
100% of the work is done.
Congratulations on your success! You have completed 100% of the work.
```

**作者注：** 我选择在完成至少 20% 后报告进度。如果你愿意，可以改变百分比区间。

### 练习 4 答案

以下是本章练习的示例解答集。

#### E4.1

可以。在这段代码中，`Sum` 方法返回一个字符串，但委托期望返回一个对象。然而，`string` 类隐式继承自 `System.Object` 类，并且你知道 `object` 类型是 .NET 中 `System.Object` 的别名。因此，由于 C# 支持协变，以下赋值没有问题：

```
Func add = Sum;
```

因此，执行代码后，你将看到以下输出：

```
12 + 13 = 25
```

#### E4.2

可以。在这段代码中，`PrintInfo` 方法接受一个 `object` 作为参数，但 `Func<string, string>` 实例期望一个具有 `string` 参数的方法。然而，你知道 `string` 类隐式继承自 `object` 类。因此，由于 C# 支持逆变，以下赋值没有问题：

```
Func display = PrintInfo;
```

因此，执行代码后，你将看到以下输出：

```
'Hi' is of type: String
```

#### E4.3

不可以。在这段代码中，`PrintInfo` 方法接受一个 `object` 作为参数，但 `Func<int, string>` 实例期望一个具有 `int` 参数的方法。**尽管** **int** **类隐式继承自** **object** **类**，**但在此示例中你并未看到对逆变的支持**。**这是因为** **int** **是值类型而非引用类型。** 因此，以下赋值：

```
Func display = PrintInfo;
```

将引发编译时错误，提示：

```
CS0123 No overload for 'PrintInfo(object)' matches delegate 'Func'
```

#### E4.4

该程序将产生以下输出：

```
hello is of type: String
```

此示例演示了多播。但是，请注意目标方法具有非 void 返回类型。这就是为什么在此多播委托调用中，你看到的是调用列表中最后一个方法的返回值。尽管其他方法也被调用了，但它们的返回值在中间被丢弃了。

#### E4.5

以下是一个示例实现：

```
using static System.Console;
Publisher publisher = new();
EventHandler ProgressStatus = (sender, e) =>
{
WriteLine($"Congratulations on your success! You have completed
{e.CompletePercentage}% of the work.");
};
publisher.ProgressChanged += ProgressStatus;
try
{
Action progress = DisplayProgress;
publisher.PerformLengthyWork(progress);
static void DisplayProgress(int completePercentage)
{
WriteLine($"{completePercentage}% of the work is done.");
}
}
catch (Exception e)
{
WriteLine($"Error: {e}");
}
finally
{
// 分离事件
publisher.ProgressChanged -= ProgressStatus;
}
class PercentageCompleteEventArgs : EventArgs
{
public int CompletePercentage { get; }
public PercentageCompleteEventArgs(int completePercentage)
{
CompletePercentage = completePercentage;
}
}
class Publisher
{
public event EventHandler? ProgressChanged;
public void PerformLengthyWork(Action doWork)
{
for (int i = 1; i <= 5; i++)
{
// 模拟长时间工作
Thread.Sleep(100);
int percentage = i * 20;
// 调用委托
doWork(percentage);
// 你也可以引发事件来显示进度
// OnProgressChanged(new PercentageCompleteEventArgs
// (percentage));
if (i == 5)
{
// 工作完成。引发事件。
OnProgressChanged(new PercentageCompleteEventArgs(percentage));
}
}
}
protected virtual void OnProgressChanged(PercentageCompleteEventArgs e)
{
ProgressChanged?.Invoke(this, e);
}
}
```

脚注 1

