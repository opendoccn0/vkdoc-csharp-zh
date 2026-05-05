# 6. 处理时间耦合

内聚与耦合是软件工程中的两个重要概念。维基百科（[`https://en.wikipedia.org/wiki/Cohesion_(computer_science)`](https://en.wikipedia.org/wiki/Cohesion_%2528computer_science%2529)）指出：

> *耦合与内聚的软件度量指标由拉里·康斯坦丁于 20 世纪 60 年代末提出，作为结构化设计的一部分，其基础是能够降低维护和修改成本的“良好”编程实践特征。*

什么是内聚？*内聚*的字典定义是“相互连接”或“统一性”。简单来说，它是衡量我们将特定模块元素联合起来以实现明确定义目的的程度。另一个概念是*耦合*，它衡量软件模块之间相互依赖的程度。在编码时，开发人员追求高内聚、低耦合。这是组件级设计的标准实践。

内聚和耦合有多个类别。如果感兴趣，你可以从任何软件工程书籍中了解更多。本章的目的不是深入探讨这些概念。相反，我们将讨论一种常见类型的耦合，称为*时间耦合*，它在日常编程中经常出现。这种耦合通常是必要的，但如果处理不当，就会产生不期望的结果。这种耦合的不良影响可以通过使用你在第 3 章学到的不可变性概念来消除（或减弱）。本章将讨论这种方法。此外，在本章末尾，你将找到一个将 I/O 与核心功能分离的巧妙策略。这种分离有助于减少代码中的依赖关系和副作用。

## 时间耦合概述

我们经常看到这样的程序：你按特定顺序调用多个函数，但没有任何关于正确调用顺序的提示。结果，代码依赖于人工解读，变得容易出错。

### 这是如何发生的？

假设有三个活动：A、B 和 C。你需要在开始活动 B 之前完成活动 A，并且只有在活动 B 完成后才能开始活动 C。如果你用函数来表示这些活动，可以说你是按顺序调用这些函数的（先 A，然后 B，最后 C）。假设你使用了一些共享状态，并且这些函数会更新这些状态。这种方法会导致问题。演示 1 将让你更清楚地理解这一点。

稍后你会明白，如果没有共享状态，时间耦合就不会发生。因此，为了消除（或减少）时间耦合的影响，你可以通过删除共享状态并提倡不可变性来重构代码。演示 2 将向你展示这种方法。

#### 问答环节

**6.1 你建议我删除共享状态。同时，你又说要提倡不可变性。你能详细说明一下吗？**

当你删除共享状态时，如何传递数据？你在函数参数和返回值中传递数据。换句话说，你让事物变得不可变。正如我之前所说，演示 2 会让你更清楚这一点。

## 识别问题

在治愈疾病之前，你必须先识别它。因此，在从代码中消除时间耦合或减少其不良影响之前，识别程序中的时间耦合及其影响非常重要。这就是为什么我将从一个运行成功但存在时间耦合问题的简单程序开始。

### 一个存在时间耦合问题的程序

这个程序展示了有牌照车辆的生产过程。假设整个过程分为三个不同的部分，如下所示：

*   安装发动机
*   完成车辆的其余部件
*   添加牌照

你将看到该程序中有四个参与类：`Engine`、`Vehicle`、`VehicleMaker`和`Output`。我们的重点将放在`VehicleMaker`类上，它包含一些有用的函数：`InstallEngine`、`CompleteBody`、`AddLicense`、`Display`和`Validate`。在查看完整程序之前，请注意以下几点：

*   首先，准备好发动机。在开始处理车身之前，你需要检查发动机是否已安装。请参见以下代码：

    ```
    void CompleteBody(BodyType bodyType)
    {
    // 在处理车身之前安装发动机。
    _engine.Install();
    _vehicle = new Vehicle(bodyType, _engine);
    }
    ```

*   一旦车辆的生产过程完成，你就可以为其添加牌照。请参见以下函数：

    ```
    void AddLicense()
    {
    _vehicle.AddLicence();
    }
    ```

*   现在你明白了，你通过安装发动机开始制造车辆。然后，完成车身的其余部分。最后，添加牌照。这就是为什么你将使用以下函数来验证车辆实例：

    ```
    public void Validate(EngineType engineType, BodyTypeg bodyType)
    {
    // 以下调用顺序是正确的
    InstallEngine(engineType);
    CompleteBody(bodyType);
    AddLicense();
    Display(_vehicle);
    // 其他代码（如果有）
    }
    ```

*   有两个`enum`类型，分别称为`EngineType`和`BodyType`。它们分别用于设置发动机类型和车身类型。

注意

为了使程序简单并专注于关键主题，我没有使用任何形式的输入验证。

其余部分很简单。你现在应该能够理解以下程序了。

#### 演示 1

以下是完整程序：

```
using static System.Console;
WriteLine("***实验时间耦合。***");
VehicleMaker maker = new();
maker.Validate(EngineType.Electric, BodyType.Sports);
enum EngineType
{
Electric,
InternalCombustion,
Hybrid
}
enum BodyType
{
Sports,
Standard
}
class Engine
{
private EngineType Type { get; }
public string Status { get; set; }
public Engine(
EngineType engineType,
string engineStatus = "not set")
{
Type = engineType;
Status = engineStatus;
}
public void Install()
{
Status = "installed";
}
public override string ToString()
{
return $"{Type} engine is {Status}";
}
}
class Vehicle
{
private BodyType Body { get; }
private Engine Engine { get; }
public bool LicenseStatus { get; set; }
public Vehicle(
BodyType body,
Engine engine,
bool licenseStatus = false)
{
Body = body;
Engine = engine;
LicenseStatus = licenseStatus;
}
public void AddLicence()
{
LicenseStatus = true;
}
public override string ToString()
{
return $"""
The vehicle's description:
Engine: {Engine}
Body: {Body}
License status: {LicenseStatus}
""";
}
}
class VehicleMaker
{
private Engine _engine;
private Vehicle _vehicle;
void InstallEngine(EngineType engineType)
{
_engine = new Engine(engineType);
}
void CompleteBody(BodyType bodyType)
{
// 在处理车身之前安装发动机。
_engine.Install();
_vehicle = new Vehicle(bodyType, _engine);
}
void AddLicense()
{
_vehicle.AddLicence();
}
void Display(Vehicle vehicle)
{
Output.ShowStatus(vehicle);
}
public void Validate(EngineType engineType, BodyType bodyType)
{
// 以下调用顺序是正确的
InstallEngine(engineType);
CompleteBody(bodyType);
AddLicense();
Display(_vehicle);
//其他代码（如果有）
}
}
class Output
{
public static void ShowStatus(Vehicle vehicle)
{
WriteLine(vehicle);
}
}
```

#### 输出

运行此程序后，你将看到以下输出：

```
***实验时间耦合。***
The vehicle's description:
Engine: Electric engine is installed
Body: Sports
The license status: True
```



#### 它是如何引发问题的？

让我们仔细看看以下函数：

```
public void Validate(EngineType engineType, BodyType bodyType)
{
// 以下调用顺序是正确的
InstallEngine(engineType);
CompleteBody(bodyType);
AddLicense();
Display(_vehicle);
// 其他代码（如果有）
}
```

可以看到，调用 `Validate` 函数会依次调用以下三个函数：`InstallEngine`、`CompleteBody` 和 `AddLicense`。根据我们最初的假设，你不应该改变调用顺序。**有趣的是，如果你重新排列它们，代码可以编译，但你会看到错误的输出。** 例如，以下调用序列可以成功编译，但你会看到 `System.NullReferenceException`：

```
// 以下调用序列会导致运行时错误
CompleteBody(bodyType);
InstallEngine(engineType);
AddLicense();
```

图 6-1 显示，由于程序中存在时间耦合，导致了运行时异常（注意 `_engine` 为 `null`）。

![](img/603789_1_En_6_Fig1_HTML.png)

一张截图。它显示了一个带有代码的背景屏幕，以及一个弹出异常对话框。对话框上的文字显示：System.NullReferenceException: Object reference not set to an instance of an object。_engine 为 null。它还显示了异常设置。

图 6-1

由于程序中存在时间耦合而导致的运行时异常

同样，尽管以下调用序列可以编译，但它们也会导致运行时异常：

```
// 以下调用序列也会导致运行时错误
AddLicense();
CompleteBody(bodyType);
InstallEngine(engineType);
```

图 6-2 显示了由于程序中存在时间耦合而导致的另一个运行时异常（注意 `_vehicle` 为 `null`）。

![](img/603789_1_En_6_Fig2_HTML.png)

一张截图。它显示了一个带有代码的背景屏幕，以及一个弹出异常对话框。对话框上的文字显示：System.NullReferenceException: Object reference not set to an instance of an object。_vehicle 为 null。它还显示了异常设置。

图 6-2

由于程序中存在时间耦合而导致的另一个运行时异常

#### 问答环节

**6.2 通过观察之前的异常，在我看来，你可以通过引入空值检查来阻止这些异常。例如，如果我将代码行** **_engine.InstallEngine();** **和** **_vehicle.CheckVehicleStatus();** **分别替换为** **_engine?.InstallEngine();** **和** **_vehicle?.CheckVehicleStatus();，我就不会看到任何运行时异常。我说得对吗？**

诚然，如果你使用这些建议的代码行，你不会看到运行时异常，但你应该记住，阻止 `NullReferenceException` 并不是这里唯一的目标。事实上，我们不想处理一个空的 vehicle 或空的 engine，并且我们希望错误出现时能够看到它。使用这些方法的真正目的是演示*错误的调用顺序会将不希望的状态传递到下游进行进一步处理*。例如，使用你建议的解决方案，调用序列

```
CompleteBody(bodyType);
InstallEngine(engineType);
AddLicense();
Display(_vehicle);
```

现在将产生以下输出：

```
***实验时间耦合。***
车辆描述：
引擎：
车身：运动型
许可证状态：True
```

你能看到空的引擎吗？同样，以下调用序列也有问题：

```
AddLicense();
CompleteBody(bodyType);
InstallEngine(engineType);
Display(_vehicle);
```

现在将产生以下输出：

```
***实验时间耦合。***
车辆描述：
引擎：
车身：运动型
许可证状态：False
```

你能看到没有许可证的车辆和空的引擎吗？

从这些输出片段中，你可以知道代码存在一些问题。

## 消除影响

编译时错误可以成为你的朋友，因为你可以立即采取必要步骤来纠正程序。相反，运行时错误是邪恶的！它们会导致正在运行的程序提前终止，并让我们措手不及。事实上，运行时异常是你最不想看到的事情之一。这就是为什么尽早捕获错误总是更好的主意。如果你能重写这个程序来防止运行时错误，你将提高代码质量。现在的问题是，第一步是什么？

你可以看到 `InstallEngine` 和 `CompleteBody` 函数产生了副作用：它们改变了 `VehicleMaker` 实例的状态。这是可能的，因为这些状态在这些函数之间是共享的。现在你得到了一个线索：没有共享状态，时间耦合就不会发生。你能做出一个更好的程序吗？是的，你可以。继续阅读。

### 一个更好的程序

作为制作更好程序的第一步，让我们从 `VehicleMaker` 类中移除这些状态。此外，为了进一步促进不可变性，我将在接下来的程序中使用 `record class` 和 `with 表达式`。你在第 3 章中见过它们。但你可能注意到，在接下来的程序中，`VehicleMaker` 和 `Output` 类不持有任何状态。这就是为什么我不将它们设为 `record` 类型。

另外，在重构版本中，我不需要 `Engine` 类中的 `Install()` 方法，因此我也从 `Engine` 类中移除了 `Status` 属性。

#### 演示 2

以下是重构版本，重要更改以粗体显示：

```
using static System.Console;
WriteLine("***演示 1 的重构版本。***");
VehicleMaker maker = new();
maker.Validate(EngineType.Electric, BodyType.Sports);
enum EngineType
{
Electric,
InternalCombustion,
Hybrid
}
enum BodyType
{
Sports,
Standard
}
record class Engine
{
private EngineType Type { get; }
public Engine(EngineType engineType)
{
Type = engineType;
}
public override string ToString()
{
return $"{Type} 引擎已安装";
}
}
record class Vehicle
{
private BodyType Body { get; }
private Engine Engine { get; }
public bool LicenseStatus { get; set; }
public Vehicle(
BodyType body,
Engine engine,
bool licenseStatus = false)
{
Body = body;
Engine = engine;
LicenseStatus = licenseStatus;
}
public void AddLicence()
{
LicenseStatus = true;
}
public override string ToString()
{
return $"""
车辆描述：
引擎：{Engine}
车身：{Body}
许可证状态：{LicenseStatus}
""";
}
}
class VehicleMaker
{
Engine InstallEngine(EngineType engineType)
{
return new Engine(engineType);
}
Vehicle CompleteBody(BodyType bodyType, Engine engine)
{
return new Vehicle(bodyType, engine);
}
Vehicle AddLicense(Vehicle vehicle)
{
return vehicle with { LicenseStatus = true };
}
void Display(Vehicle vehicle)
{
Output.ShowStatus(vehicle);
}
public void Validate(EngineType engineType, BodyType bodyType)
{
// 以下调用顺序是正确的
Engine engine = InstallEngine(engineType);
Vehicle vehicle = CompleteBody(bodyType, engine);
vehicle = AddLicense(vehicle);
Display(vehicle);
// 其他代码（如果有）
}
}
class Output
{
public static void ShowStatus(Vehicle vehicle)
{
WriteLine(vehicle);
}
}
```

#### 输出

该程序产生相同的输出，除了第一行，它表明我已经重构了代码。

```
***演示 1 的重构版本。***
车辆描述：
引擎：Electric 引擎已安装
车身：运动型
许可证状态：True
```



#### 分析

请注意，这次如果你在以下代码段中重新排列调用顺序：

```
// 以下调用顺序会导致编译时错误
Vehicle vehicle = CompleteBody(bodyType, engine);
Engine engine = InstallEngine(engineType);
vehicle = AddLicense(vehicle);
```

你将收到如下编译时错误：

```
Error CS0841 无法在声明局部变量“engine”之前使用它
```

同样，以下顺序也无法编译通过：

```
// 以下调用顺序也会导致编译时错误
vehicle = AddLicense(vehicle);
Vehicle vehicle = CompleteBody(bodyType, engine);
Engine engine = InstallEngine(engineType);
```

实际上，前一个代码段会导致两个编译时错误，提示如下：

```
Error CS0165 使用了未赋值的局部变量“vehicle”
Error CS0841 无法在声明局部变量“engine”之前使用它
```

#### 结论

通过创建一个函数链（其中每个函数为下一个函数生成结果），你已经暴露了时间耦合。现在没有人能够以错误的顺序调用它们了。干得漂亮！我们已经从代码中消除了时间耦合带来的不良影响！

**注意要点**

在演示 1 中，`CompleteBody` 作用于 `Engine` 实例（`_engine`）和 `Vehicle` 实例（`_vehicle`），但方法签名并未反映这一事实。同样，`InstallEngine` 作用于 `Engine` 实例（`_engine`），但从方法签名中你无法得知这一点。（这里你传入了一个 `EngineType` 参数。我将参数命名为 `engineType`，只是为了给你一个提示：我即将设置一个引擎类型。）因此，这些函数是不诚实的。

但在演示 2 中，`CompleteBody` 和 `InstallEngine` 是诚实的函数。函数式编程者喜欢使用诚实的函数，因为诚实的函数始终遵循其签名。因此，开发者无需记住应用程序不同部分之间的隐藏关系。



#### 问答环节

**6.3 演示 2 让我想到，如果没有共享状态，就不会出现时间耦合。这个理解正确吗？**

观察得很到位。没有共享状态，时间耦合确实不会发生。这正是我通过删除那些共享状态来开始重构版本的原因。

**6.4 在演示 1 中，**Validate**函数**的定义如下：

```
public void Validate(EngineType engineType, BodyType bodyType)
{
// 以下调用顺序是正确的
InstallEngine(engineType);
CompleteBody(bodyType);
AddLicense();
// 其他代码（如果有）
}
```

**在演示 2 中，这个函数被重构为：**

```
public void Validate(EngineType engineType, BodyType bodyType)
{
// 以下调用顺序是正确的
Engine engine = InstallEngine(engineType);
Vehicle vehicle = CompleteBody(bodyType, engine);
vehicle = AddLicense(vehicle);
// 其他代码（如果有）
}
```

**在我看来，演示 1 中的**Validate**函数**比演示 2 的更简洁。我的看法对吗？

是的。但你已经看到，它隐藏了方法之间的关系，并且你也看到了由此带来的问题。相反，重构后的版本不存在时间耦合问题，并且清晰地反映了工作流程。在演示 2 中，没有人能搞乱这些函数的调用顺序。否则，编译器会立即指出错误。

**6.5 你提到了诚实函数。我想了解更多关于它们的信息。**

如前所述，一个诚实函数总是遵守其签名。例如，考虑以下函数：

```
public static int Sum(int x, int y) => x + y;
public static string MakeDoubleAndConvert(int x)
{
// 省略了其他代码
return (x * 2).ToString();
}
```

`Sum`函数说：给我两个`int`参数，然后我会返回一个`int`。类似地，`MakeDoubleAndConvert`函数说：给我一个`int`，我会返回一个`string`。这些函数总是言行一致。换句话说，这些函数的行为就像数学函数一样。

相反，请看下面的函数：

```
public static int DivideBy(int x,int y)=> x / y;
```

这个函数说：给我两个`int`参数，我会返回一个`int`。但它并不总是遵守这个契约。你知道，如果 y 是 0，你会遇到 `System.DivideByZeroException` 异常。

**6.6 我的理解是，任何函数都可能因为各种原因失败，比如内存不足或硬件故障。在这些情况下，根本没有函数是诚实的。这个理解正确吗？**

在第 1 章讨论纯度和副作用时，我告诉过你以下内容：

*   “我们在某种程度上对纯度做了假设。这是因为任何函数都可能因某些我们无法控制的因素而失败。考虑一下“内存不足”错误的情况，你的代码并没有导致该错误，但它来自在并行环境中执行的其他人代码。或者，考虑操作系统（OS）本身崩溃的情况。如果你考虑这样的情况，没有函数是 100%纯的，这是可悲的事实！”

同样的评论也适用于诚实函数。你可以通过查看其签名来预测诚实函数的行为；它们不会通过抛出异常或返回 null 值来让你感到意外。

注意

在第 8 章中，你会看到我使用 `Either` 类型来处理两种可能的结果。我用这个类型来处理异常。在这个阶段，我们不需要通过考虑 `Either` 类型来使讨论复杂化。

**6.7 我看到在演示 1 中，存在以下函数：**

```
void Display(Vehicle vehicle)
{
Output.ShowStatus(vehicle);
}
```

**你在演示 2 中也保留了此函数。这样没问题吗？**

没问题。我使用这个方法在控制台窗口中打印车辆状态。由于这个函数除了在工作流程结束时产生一个副作用外，不会对我们的程序造成任何损害，我们可以容忍它在这个程序中的存在。事实上，让我告诉你，这是一个理想的副作用。并不总是可能移除程序中的所有副作用或状态变更，尤其是在分析输出时。但我们可以用更好的方式来处理它。这就是为什么你可以看到我将副作用推到了应用程序的边缘，但保持了核心函数的不可变性。

**6.8 你提到：“我将副作用推到了应用程序的边缘，但保持了核心函数的不可变性。” 能请你详细说明一下吗？**

有一种模式叫做“函数式核心，命令式外壳”。它建议将业务逻辑与 I/O 分离。你可以通过编写以下内容来实现这一点：

*   遵循函数式编程风格的业务逻辑（核心）
*   遵循命令式编程风格的外壳。

由于外壳处理外部世界，你可以对这些部分使用命令式编程，以允许状态变更和副作用。你可以将这种设计想象为图 6-3 所示。

![](img/603789_1_En_6_Fig3_HTML.jpg)

一个欧拉图展示了位于命令式外壳椭圆内部的函数式核心圆。

图 6-3

函数式核心，命令式外壳模式

这种模式的另一个重要特征是，你允许外壳与核心通信，但不允许相反的情况。遵循依赖规则，外壳（外圈）不能影响核心（内圈）。

我喜欢这种模式，并在演示 2 中使用了它。

注意

有一些关于“函数式核心，命令式外壳”模式的好文章。虽然它们并非专门针对 C#，但阅读它们会让你受益。其中一篇文章可以在 [`https://kennethlange.com/functional-core-imperative-shell/#:~:text=The%20key%20objectives%20in%20the,put%20it%20in%20the%20core`](https://kennethlange.com/functional-core-imperative-shell/%2523:%257E:text%253DThe%20key%20objectives%20in%20the,put%20it%20in%20the%20core) 找到。如果感兴趣，你也可以从 Robert C. Martin 的著名著作 *Clean Architecture*（ISBN 978-0134494166）中了解依赖规则。

本章到此结束。下一章讨论函数式模式，内容相当丰富。在你阅读那一章之前，我希望你喜欢这简短的一章。



## 练习题

**E6.1** 本章你学习了诚实函数。此前你已了解纯函数。你能区分它们吗？

**E6.2** 你能将时间耦合与一些现实场景联系起来吗？

**E6.3** 在 E6.4 中，你将看到如下函数：

```
public void Execute()
{
Initiate();
ExecutePartOne();
ExecutePartTwo();
PrintStatus();
}
```

你对这个函数设计有何看法？你认为这是一个好的设计吗？

**E6.4** 有一个复杂任务可以分成两部分：第 1 部分和第 2 部分。只有当第 1 部分完成后，才能开始执行第 2 部分。为了编程实现这一逻辑，假设有人编写了以下代码：

```
using static System.Console;
new JobService().Execute();
class ComplexJob
{
public bool partOneFinished, partTwoFinished;
public ComplexJob(
bool partOne = false,
bool partTwo = false)
{
partOneFinished = partOne;
partTwoFinished = partTwo;
}
}
class JobService
{
ComplexJob? _job;
void Initiate()
{
_job = new ComplexJob();
}
void ExecutePartOne()
{
// 完成第 1 部分的代码
_job.partOneFinished = true;
}
void ExecutePartTwo()
{
// 第 2 部分只能在第 1 部分完成后执行。
// 完成第 2 部分的代码
_job.partTwoFinished = _job.partOneFinished;
}
void PrintStatus()
{
string Status = _job.partOneFinished &&
_job.partTwoFinished
? "流程已成功完成。"
: "流程未完成。";
WriteLine(Status);
}
public void Execute()
{
Initiate();
ExecutePartOne();
ExecutePartTwo();
PrintStatus();
}
}
```

你能找出需要改进的地方并预测输出结果吗？

**E6.5** 判断正误？作为开发者，我们应该追求高内聚和低耦合。

## 总结

作为开发者，我们喜欢编写不受耦合影响的代码。耦合有多种形式，时间耦合就是其中之一。这种耦合并不总是容易发现，而且常常难以避免。但是，不可变性有助于你从代码中消除时间耦合带来的不良影响。本章通过示例解释了这一概念。简而言之，涵盖了以下主题：

*   如何在程序中检测时间耦合？

*   时间耦合会带来哪些问题？

*   不可变性如何帮助你消除时间耦合带来的不良影响？

*   在没有时间耦合的情况下，代码可靠性如何提升？

*   如何使用函数式核心、命令式外壳模式分离 I/O？

## 练习题解答

以下是本章练习题的解答。

### E6.1

如果你比较纯函数和诚实函数的概念，很容易发现纯函数比诚实函数更严格。对于诚实函数，没有人谈论副作用。诚实函数的标准很简单：它应该遵守其签名，这样你就可以提前了解可能的输出。

Enrico Buonanno 在其著作 *Functional Programming in C#* (ISBN 9781617293955) 中总结道，诚实函数的要求比纯函数宽松。他还指出，尽管“诚实”是一个非正式术语，不如“纯度”那么技术化和严格，但它们仍然很有用。

### E6.2

你可以将场景与以下现实世界的例子联系起来：

*   除非学生通过了五年级的期末考试，否则他们不能升入六年级。除非学生通过了六年级的期末考试，否则不能升入七年级，以此类推。

*   另一个例子可以在假日折扣中观察到，卖家根据购买金额提供一些折扣。例如，如果你的购买金额超过 2000 美元，卖家可能决定给你 15% 的折扣；否则，给你 10% 的折扣。你明白在这个例子中，折扣金额是在你完成购买过程后才计算的。

*   你必须收集食材，并将它们与其他材料适当混合，才能做出一道美味的菜肴。请注意，你不能改变这些活动的顺序；它们是顺序执行的。

### E6.3

这看起来简洁，但如果你隐藏了实际的工作流程（或者说，时间耦合），就不能认为这是一个好的设计。这是因为在这种情况下，你通过使用一些共享状态来抑制这些方法之间的关系。换句话说，你无法阻止其他开发者改变这个工作流程，并通过执行应用程序产生不期望的结果。

### E6.4

该程序产生以下输出：

```
流程已成功完成。
```

这是预期的输出，但如果你看过演示 2 并分析了演示 1 的问题，你可以轻松发现问题。例如，让我们仔细看看以下函数：

```
public void Execute()
{
Initiate();
ExecutePartOne();
ExecutePartTwo();
PrintStatus();
}
```

你可以看到，调用 `Execute` 函数会依次调用以下四个函数：`Initiate`、`ExecutePartOne`、`ExecutePartTwo` 和 `PrintStatus`。**有趣的是，如果你重新排列它们的顺序，代码可以编译，但你会看到不同的输出。** 例如，以下调用顺序

```
ExecutePartOne();
Initiate();
ExecutePartTwo();
PrintStatus();
```

将导致运行时异常，如图 6-4 所示。

![](img/603789_1_En_6_Fig4_HTML.png)

一张截图。它显示了一个带有代码的背景屏幕，以及一个弹出异常对话框。对话框上的文字为：System.NullReferenceException: Object reference not set to an instance of an object. _job 为 null。

图 6-4

在 Execute 函数内部更改调用顺序时发生的运行时异常

以下调用顺序也会导致运行时异常：

```
PrintStatus();
ExecutePartOne();
Initiate();
ExecutePartTwo();
```

我已经讨论过，当你想要顺序处理函数时，最好通过代码表达你的意图。因此，你需要重构程序。我把这个练习留给你。如果你理解了演示 2，这对你来说会很容易。否则，请从 Apress 网站下载 `Exercise6.4RefactoredVersion.cs`。

你会注意到，在重构版本中，你无法更改 `Execute` 函数内部的调用顺序，因为在这种情况下，你会看到编译时错误。

### E6.5

正确。



