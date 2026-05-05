# 8. 单元测试

在前面的章节中，我们一直在构建一个 PizzaPlace 应用程序，其中包含许多组件。我们通过运行应用程序并与之交互来测试这些组件。这里，我们将学习如何使用 `bUnit` 和 `MOQ` 为 Blazor 组件编写单元测试。

## 哪里可能藏有 Bug？

在构建软件时，Bug 的成因是什么？事实证明，在软件构建的每一个步骤中，都可能引入 Bug。因此，让我们回顾一下软件项目的生命周期，如图 8-1 所示。图 8-1 还说明了另一个显而易见的事实：越早发现 Bug，修复成本就越低。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig1_HTML.jpg](img/469993_3_En_8_Fig1_HTML.jpg)

**图 8-1**  
修复 Bug 的成本

## 需求

有时，Bug 甚至在编写第一行代码之前就被引入了。编写好的需求很困难，因为这些需求需要向通常不熟悉该领域的开发人员解释业务概念。对于高级工程概念（如火箭建造）也是如此。来看一个例子。NASA 损失了其价值 1.25 亿美元的火星气候轨道器，原因仅仅是需求中遗漏了一条简单信息：使用什么单位。一个团队使用公制单位（米、千克），而另一个团队使用英制单位（英寸、磅），并且没有进行任何单位转换，因为每个团队都认为对方使用相同的单位！你可以在以下链接中了解更多：[`www.latimes.com/archives/la-xpm-1999-oct-01-mn-17288-story.html`](http://www.latimes.com/archives/la-xpm-1999-oct-01-mn-17288-story.html)。这个 Bug 本来很容易避免！由于规范从未提及单位，如果当时有人询问应该使用什么单位并将其添加到规范中，这颗火星气候轨道器可能现在还在火星周围旋转！因此，作为开发人员，如果你觉得某些内容令人困惑或有歧义，请提问！永远不要假设任何事情！

## 编码

在编码过程中很容易引入 Bug。这是软件开发的一部分。原本运行良好的代码可能因为一个看似无害的改动而变得充满 Bug。那么如何才能发现这些 Bug 呢？我们应该实现测试自动化。通过编写一段代码（单元测试）来检查另一段代码的行为是否符合预期，我们可以每天运行该测试，在 Bug 产生几小时后就能发现它。你是否曾收到过关于自己三个月前编写的某个功能的问题报告？你可能会挠头思考当时到底想做什么（而且这还是你自己写的代码！）。在花点时间研究你的代码之后，你会理解并修复这个 Bug（假设是一个简单的“差一”错误）。现在想象一下，这个 Bug 在你修改代码后一小时就被发现了。你还需要去理解代码当初在做什么吗？不需要，因为它还清晰地留在你的记忆中。这就是单元测试如此高效的原因。当你完成代码调试，所有单元测试都变绿（表示通过）时，你就可以安心回家睡大觉了！重构代码时也是如此。我的意思是，清理代码并保持功能不变。在没有单元测试的情况下，你如何知道重构时是否引入了 Bug？如果存在单元测试并且它们在重构前全部通过，那么重构后很容易看出是否破坏了什么。只需运行单元测试，如果全部通过，你就没有破坏任何已知的正常功能！再次强调，你可以放心回家睡觉，因为你知道自己的代码更易于维护，并且没有引入任何新的 Bug！

## 集成

你的代码在你的机器上能运行。你同事的代码在他们的机器上也能运行。但你的代码能和你同事的代码一起工作吗？这就是集成要解决的问题。很久以前，团队会在项目最后阶段才集成不同团队的代码。猜猜结果如何？从来没有顺利过，导致项目延期，有时甚至长达数月。因此开发团队开始在每个月底集成，然后变为每周末集成。集成开始使用构建系统实现自动化。现在我们可以进行持续集成，即在源代码每次提交后集成代码变更。当我们有单元测试时，可以在编译结束后运行它们，以此来捕获破坏性的变更。再次说明，这体现了优秀单元测试的角色：用它们来验证你的代码是否工作，也用来验证大家的代码是否持续工作。


## Beta 测试

在某个时间点，你应该让最终用户接触你的应用程序。为什么？因为开发者不是普通人。最终用户希望事情越简单越好。例如，看看 google.com。这个网站只有一个文本框让你输入问题，以及一个用于搜索的按钮。这种简洁性让谷歌成为使用最广泛的搜索引擎（抱歉了，微软）。开发者是控制狂，他们想要的是强大的功能，而非简洁！只要打开 Visual Studio 的选项界面，你几乎可以调整一切！而大多数最终用户并不像开发者那样精通电脑，有时会带来一些意想不到的问题。让我讲一次亲身经历。我们曾为一家工厂开发软件，某个周日（工厂是连续运转的），我接到一个最终用户的电话。他告诉我：“那个按钮不起作用！” 打了半小时电话后，我决定开车去现场看看。到了之后我点击按钮，它居然正常工作！那问题出在哪？按钮很小，因为屏幕上需要塞下很多内容，而那位最终用户手有点发抖，点击时鼠标移动了，导致点击落在了按钮外部。于是我们把按钮做大，修复了这个 bug。这是一个很好的可用性问题例子，而我们开发者并非总能意识到这类问题。所以，要经常让用户接触你的软件，收集他们的反馈。我们是为最终用户构建软件的，对吧？

## 发布之后

完美的软件并不存在。你有没有写过毫无 bug 的应用程序？没有吧？我写过！那个程序叫“Hello World!”。除此之外的任何东西都不可能完美。但让最终用户发现 bug 可不是好消息——这会降低对开发团队和软件质量的信任。那么如何阻止 bug 进入生产环境？你做不到！你唯一能做的就是尽可能多测试，并提醒用户可能会遇到 bug，尤其是在发布初期。

## 为什么要用单元测试？

那么，你如何测试你的 Blazor 应用程序？点击运行然后与 UI 交互？这没问题，只是每次对应用程序做出修改后，你都需要重新测试所有内容。谁有那个时间？能不能让别人来做？能，你面前那台机器就可以！通过**单元测试**，我们可以将这一测试过程自动化。

## 好的单元测试具备哪些特点？

当你实践单元测试时，你的开发生命周期是这样的：修改代码、生成、修复编译错误、再次生成、然后运行所有测试。接着修复测试发现的 bug，然后重新开始。你的应用程序生成需要多长时间？几秒钟？现在设想你的单元测试需要 5 分钟。你愿意等那么久吗？你会不会想禁用单元测试？**好的单元测试应该运行快速**，这样我们不用等太久。什么会让单元测试变慢？通常是访问数据库、磁盘和网络等慢速资源。因此，在单元测试中我们会避免使用慢速资源。如果你的单元测试需要一些准备工作呢？每次运行测试前你都得手动准备一些东西，我们同样没那个时间。**好的单元测试还应该是自动化和可重复的**，也就是说测试应该报告成功或失败，并且要避免需要手动准备的事情。那可能是什么？还是数据库、磁盘上的文件和网络！好的单元测试的另一个方面是**一致性**。如果你的单元测试失败，原因应该是你的代码有 bug，而不是因为有人绊到网线导致数据库或网络不可访问！所以同样，我们应该避免依赖数据库、文件共享和网络等。

确实存在不具备上述所有特征的测试。你会需要编写与数据库交互的测试（但不要测试访问数据库所使用的框架本身——那是框架作者的工作）。这类测试称为**集成测试**，因为我们会在构建期间运行它们，而不是在开发生命周期中。

## 测试 Blazor 组件

让我们为 Blazor 应用程序创建一些测试。在本章的代码下载中，你可以找到 `testing` 解决方案。用你喜欢的编辑器打开它。项目中的所有内容应该都很熟悉：有 `Counter` 组件和 `FetchData` 组件，后者使用 `IWeatherService` 从服务器获取天气预报。

## 添加单元测试项目

我们来看一个使用 `xUnit` 的例子，这是一个流行的 .NET 测试库，我们也会用它来测试我们的 Blazor 组件。

如果你使用 Visual Studio，请右键单击 test 文件夹，选择“添加新项目”。在“添加新项目”对话框中，搜索 `xUnit Test Project` 模板。然后点击“下一步”。将“位置”设为 test 文件夹，并命名为 `Testing.ComponentTests`。

如果你使用 Code，请在 test 文件夹打开命令提示符，执行以下命令：

```
dotnet new xunit -n Testing.ComponentTests
```

然后切换回上级目录，执行

```
dotnet sln add .\test\Testing.ComponentTests
```

无论使用哪种工具，请添加对客户端项目和共享项目的项目引用。测试项目文件应如代码清单 [8-1] 所示，这里我还启用了可为空的引用类型。由于我将测试启用了可为空引用类型的组件，我认为单元测试项目也应该启用。

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <Nullable>enable</Nullable>
    <IsPackable>false</IsPackable>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.0.0" />
    <PackageReference Include="xunit" Version="2.4.1" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.4.3">
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
      <PrivateAssets>all</PrivateAssets>
    </PackageReference>
    <PackageReference Include="coverlet.collector" Version="3.1.0">
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
      <PrivateAssets>all</PrivateAssets>
    </PackageReference>
  </ItemGroup>
</Project>
```

代码清单 8-1 `Testing.ComponentTests` 项目

## 向测试项目添加 bUnit

使用当前的单元测试项目，我们可以测试服务以及其他非 Blazor 的类。为了测试 Blazor 组件，我们需要添加 `bUnit`。因此，请使用你偏爱的方法添加 `bUnit` 包（选择最新的稳定版本）。

你还需要修改项目的 SDK，如代码清单 [8-2] 所示。这样做是因为我们将使用 razor 语法为 Blazor 组件编写单元测试。

```xml
<Project Sdk="Microsoft.NET.Sdk.Razor">
  ...
</Project>
```

代码清单 8-2 `bUnit` 项目

## 编写你的第一个单元测试

现在一切就绪，我们可以编写第一个单元测试了。我们将从一个简单的单元测试开始，看看它在 Visual Studio 和 Code 中如何工作。

### 编写良好的单元测试方法

每个单元测试都包含三个阶段：*Arrange*（准备）、*Act*（执行）和*Assert*（断言），也称为*单元测试的三重 A*。准备阶段会创建*被测对象*（SUT）——也就是我们要测试的类及其依赖项，以此来搭建单元测试。执行阶段会调用我们要测试的方法上的方法调用，断言阶段则验证结果是否成功。

在共享项目中添加一个名为 `Utils` 的新类，如代码清单 [8-3] 所示。`Square` 方法应返回一个数的平方（但它有一个 bug）。

```csharp
namespace Testing.Shared
{
    public class Utils
    {
        public int Square(int i)
        {
            return i;
        }
    }
}
```

代码清单 8-3 一个简单的 Utils 类

让我们为这个方法编写一个简单的单元测试，如代码清单 [8-4] 所示。在 xUnit 中，单元测试是一个带有 `[Fact]` 特性的 *public* 方法。正如该特性所说，测试的结果应该是一个事实！在准备阶段，我们设置被测对象，我喜欢将其命名为 `sut`。这样我就能很容易地识别出要测试的实例（这只是个约定，你可以随意命名）。然后在执行阶段，我们调用 `Square` 方法，将结果存储在 `actual` 变量中。接下来是断言阶段，这里我使用 xUnit 提供的 `Assert` 类，来验证结果是否与预期结果匹配。`Assert` 类有一整套方法，用于检查测试结果是否为预期结果。这里我们使用 `Equals` 方法来检查结果是否等于 9——而 9 应该是 3 的平方。

```csharp
using Testing.Shared;
using Xunit;

namespace Testing.ComponentTests
{
    public class SquareShould
    {
        [Fact]
        public void Return9For3()
        {
            // Arrange（准备）
            var sut = new Utils();
            // Act（执行）
            var actual = sut.Square(3);
            // Assert（断言）
            Assert.Equal(expected: 9, actual: actual);
        }
    }
}
```

代码清单 8-4 测试 Square 方法

### 运行测试

在 Visual Studio 中，打开测试资源管理器窗口（测试 ➤ 测试资源管理器），如图 [8-2] 所示。在 Visual Studio 中，测试资源管理器是运行单元测试和查看结果的地方。打开测试资源管理器后，它会扫描解决方案中的单元测试并列出它们。现在单击此窗口左侧的绿色箭头，即可运行所有测试。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig2_HTML.jpg](img/469993_3_En_8_Fig2_HTML.jpg)

图 8-2 测试资源管理器

测试将运行并失败，如图 [8-3] 所示。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig3_HTML.jpg](img/469993_3_En_8_Fig3_HTML.jpg)

图 8-3 测试失败

你也可以从 Visual Studio Code 运行单元测试，但需要安装 .NET Core Test Explorer 扩展，如图 [8-4] 所示。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig4_HTML.jpg](img/469993_3_En_8_Fig4_HTML.jpg)

图 8-4 .NET Core Test Explorer 扩展

现在，你可以单击 VSC 左侧的测试资源管理器图标来运行测试，如图 [8-5] 所示。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig5_HTML.jpg](img/469993_3_En_8_Fig5_HTML.jpg)

图 8-5 VSC 中的测试资源管理器

VSC 测试资源管理器会显示几个按钮，如图 [8-6] 所示。从左到右依次是：运行测试、刷新可用测试列表、停止测试执行、以及显示测试结果日志的按钮。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig6_HTML.jpg](img/469993_3_En_8_Fig6_HTML.jpg)

图 8-6 VSC 测试资源管理器控件

单击刷新按钮，它会扫描项目以查找可用的测试。如果测试资源管理器找不到任何测试，你可以设置 `dotnet-test-explorer.testProjectPath` 配置，例如：

```json
"dotnet-test-explorer.testProjectPath": "**/*Tests.csproj"
```

单击播放图标运行测试。测试将运行并失败。要查看测试结果，请单击日志按钮，然后查看“问题”选项卡，如图 [8-7] 所示。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig7_HTML.jpg](img/469993_3_En_8_Fig7_HTML.jpg)

图 8-7 查看失败的测试

### 让测试通过

为什么测试会失败？如果你在 `Square` 方法中设置一个断点，然后再次单击测试资源管理器中的箭头，你会发现 Visual Studio 并未在断点处停止。VSC 也是同样的情况。为什么？调试需要一些特殊设置，而且这很耗时。还记得我们希望测试尽可能快地完成吗？在 Visual Studio 中，你可以通过以下方式启用调试器：在测试资源管理器窗口中右键单击测试，然后选择“调试”（VSC 中类似）。现在调试器将停在你的断点处。当你单步进入 `Square` 方法后，就会看到那个 bug（显而易见！）。按代码清单 [8-5] 所示修复它。

```csharp
namespace Testing.Shared
{
    public class Utils
    {
        public int Square(int i)
        {
            return i*i;
        }
    }
}
```

代码清单 8-5 修正后的 Square 方法

现在再次运行测试（带或不带调试器均可）。此时测试应该通过，如图 [8-8] 和 [8-9] 所示。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig9_HTML.jpg](img/469993_3_En_8_Fig9_HTML.jpg)

图 8-9 VSC 中测试通过

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig8_HTML.png](img/469993_3_En_8_Fig8_HTML.png)

图 8-8 VS 中测试通过

### 使用 Fact 和 Theory

但其他数值呢？使用 xUnit，我们可以编写一整套测试，而无需复制粘贴大量代码（复制粘贴重复代码通常是不好的，这也被称为*不要重复自己*（DRY））。向 `SquareShould` 类中添加另一个单元测试，如代码清单 [8-6] 所示。这里我们使用 `[Theory]` 特性告诉 xUnit 使用不同的参数运行这个测试。并使用 `[InlineData]` 特性将参数传递给测试方法。

```csharp
[Theory]
[InlineData(1,1)]
[InlineData(2,4)]
[InlineData(-1,1)]
public void ReturnSquareOfNumber(int number, int square)
{
    // Arrange（准备）
    var sut = new Utils();
    // Act（执行）
    var actual = sut.Square(number);
    // Assert（断言）
    Assert.Equal(expected: square, actual: actual);
}
```

代码清单 8-6 使用 Theory

现在当我们运行测试时，你会从图 [8-10] 和 [8-11] 中看到 xUnit 运行了三个测试，每个 `[InlineData]` 特性对应一个。

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig11_HTML.jpg](img/469993_3_En_8_Fig11_HTML.jpg)

图 8-11 VSC 中使用 Theory 的测试结果

![../images/469993_3_En_8_Chapter/469993_3_En_8_Fig10_HTML.png](img/469993_3_En_8_Fig10_HTML.png)

图 8-10 VS 中使用 Theory 的测试结果

### 检查你的理解


