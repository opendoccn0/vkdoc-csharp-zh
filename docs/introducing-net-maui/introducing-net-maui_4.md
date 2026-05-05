# 3. .NET MAUI 的基础

在本章中，您将解构第 2 章中创建的项目，并深入了解每个关键区域。重点是提供.NET MAUI 单项目外观的良好概述，每个关键组件的位置以及一些常见的增强方法。

## 项目结构

.NET MAUI 在单个项目中提供对多个平台的支持。重点是允许我们作为开发人员共享尽可能多的代码和资源。

在您使用.NET MAUI 的过程中，您可能会频繁听到*单个项目*这个词。它是.NET 世界中的新概念，作为.NET MAUI 的一部分。其关键特性是您可以从单个项目构建多个不同的目标。如果您曾经构建过旨在共享代码的.NET 应用程序，您会发现每个您想要构建和部署的应用程序都需要自己的项目。与 Xamarin.Forms 相同，您至少会有一个包含通用代码的项目，然后是每个平台的项目。现在，单个项目包含了共享代码和特定于平台的代码。

图 3-1 展示了 Xamarin.Forms 中旧的分离项目方法与新的.NET MAUI 项目格式之间的比较。

![](img/530210_1_En_3_Fig1_HTML.png)

Xamarin dot forms 和 dot net M A U I 下的一组项目的插图。Xamarin dot forms 下的 widget board、widget board dot android 和 widget board dot ios 指向文件夹，dot net M A U I 下的 widget board、android 和 i O S。

图 3-1

Xamarin.Forms 项目与.NET MAUI 项目的比较

让我们检查第 2 章中创建的项目，以便您开始了解.NET MAUI 如何支持多个平台以及它们如何与共享代码相关联。

新项目具有以下结构：

*   `Platforms/`：此文件夹包含所有特定于平台的代码。在此文件夹内是一组文件夹，每个文件夹的名称都与它支持的平台相关。因此，`Platforms/Android`支持 Android 平台。

*   `Resources/`：此文件夹用于存储应用程序的所有资源。资源通常是您希望嵌入应用程序但并非严格代码的内容，例如图像、字体文件，甚至音频或视频文件。

在过去，资源管理在构建跨平台应用程序时始终是一个痛点。例如，使用 Xamarin.Forms 为 Android 和 iOS 构建应用程序可能会导致应用程序中需要四种或五种不同尺寸的每种图像。

*   `MauiProgram.cs`：此类用于初始化.NET MAUI 应用程序。它使用通用主机构建器，这是 Microsoft 封装应用程序需求的方法。这些需求包括但不限于依赖注入、日志记录和配置。

*   `App.xaml.cs`：这是跨平台应用程序的主要入口点。请注意，来自`MauiProgram.cs`文件的此行代码包含我们的`App`类：

`builder.UseMauiApp<App>();`

*   `App.xaml`：此文件包含应用程序中可以使用的通用 UI 资源。我将更详细地介绍这些类型的资源，在第 5 章和第 8 章中。

*   `MainPage.xaml`和`MainPage.xaml.cs`：这两个文件共同构成了应用程序的第一个页面。

*   `AppShell.xaml`和`AppShell.xaml.cs`：这两个文件使您能够通过使用.NET MAUI 称为*Shell*的概念来定义应用程序的布局。我将在第 5 章中详细介绍 Shell。

请注意，无论您在哪里看到`.xaml`文件，通常都会有一个相关的`.xaml.cs`文件。这是由于 XAML 的限制；它需要关联的 C#文件来支持 XAML 不支持的部分。我将在第 5 章中更详细地介绍 XAML。

还值得注意的是，您不必编写任何 XAML。当然，.NET MAUI 及其前身 Xamarin.Forms 与 XAML 有着深厚的联系，但由于 XAML 最终会被编译为 C#，因此 XAML 中可以实现任何内容，C#中也可以实现。您将在下一章（第 4 章）中查看构建应用程序的不同架构可能性。

### /Platforms/ 文件夹

我提到特定于平台的代码位于`Platforms`文件夹中。虽然跨平台应用程序为我们希望支持的平台提供了良好的抽象，但我仍然认为了解这些平台的行为非常重要。让我们深入探讨每个平台文件夹，以了解正在发生的事情。

#### Android

在 Android 平台文件夹中，您将看到以下文件：

*   `MainApplication.cs`：这是 Android 平台的主要入口点。最初您应该注意它几乎什么也不做。它所做的是相当重要的；它负责使用`MauiProgram`类创建`MauiApp`。这是 Android 应用程序与您的跨平台.NET MAUI 代码之间的桥梁。

*   `MainActivity.cs`：在 Android 开发中，活动是一种提供用户界面的应用程序组件。`MainActivity`在您的应用程序加载时启动。这通常是通过点击应用程序图标完成的；但是，它也可以由通知或其他来源触发。

*   `AndroidManifest.xml`：此文件非常重要。它是您定义应用程序组件、任何所需权限、应用程序版本信息、最低和目标 SDK 版本以及任何所需硬件或软件功能的方法。


#### iOS

在 iOS 平台文件夹内，您将看到以下文件：

*   `AppDelegate.cs`：此类允许您响应应用程序生命周期中所有与平台相关的部分。

*   `Info.plist`：此文件包含有关应用程序的配置信息。它类似于 Android 部分中讨论的 `AndroidManifest.xml` 文件。您可以更改应用程序的版本，并包含应用程序需要权限使用某些功能的原因。

*   `Program.cs`：这是主入口点。

#### MacCatalyst

在 MacCatalyst 平台文件夹内，您将看到以下文件。值得注意的是，本节与前面的 iOS 部分几乎完全相同。将其分开是为了方便参考 MacCatalyst 平台文件夹包含的内容。

*   `AppDelegate.cs`：此类允许您响应应用程序生命周期中所有与平台相关的部分。

*   `Info.plist`：此文件包含有关应用程序的配置信息。它类似于 Android 部分中讨论的 `AndroidManifest.xml` 文件：您可以更改应用程序版本，并包含应用程序需要权限使用某些功能的原因。

*   `Program.cs`：这是主入口点。

#### Tizen

在 Tizen 平台文件夹内，您将看到以下文件：

*   `Main.cs`：这是您的 Tizen 应用程序的主入口点。

*   `tizen-manifest.xml`：此文件与 `AndroidManifest.xml` 文件非常相似。它是您定义构成应用程序的组件、任何所需的权限、应用程序版本信息、Tizen API 版本以及任何所需硬件或软件功能的方式。

#### Windows

在 Windows 平台文件夹内，您将看到以下文件：

*   `app.manifest`：包清单是一个包含系统部署、显示或更新 Windows 应用所需信息的 XML 文档。这些信息包括包标识符、包依赖项、所需功能、视觉元素和扩展点。每个应用包都必须包含一个包清单。

*   `App.xaml` 和 `App.xaml.cs`：Windows 应用程序的主入口点

*   `Package.appxmanifest`：应用程序清单是一个 XML 文件，它描述并标识应用程序应在运行时绑定到的共享和私有侧边栏程序集。它们应与用于测试应用程序的相同程序集版本相同。应用程序清单还可以描述应用程序专有的文件的元数据。

#### 总结

哇！这感觉像是要处理很多信息！我想我需要休息一下喝杯茶！不过别担心；虽然这概述了每个文件负责的内容，但在本书中，您将通过一些实际示例修改大多数文件。如果任何点不清晰，或者您觉得需要重新回顾，您当然会。

### /Resources/ 文件夹

`Resources` 文件夹用于存储您希望包含在应用程序中但并非严格代码的任何内容。让我们查看每个子文件夹和关键资源类型。

#### 字体

.NET MAUI 允许您嵌入自己的自定义字体。如果您正在为特定品牌构建应用程序，或者您希望确保在所有平台上渲染相同的字体，这将特别方便。您可以嵌入 TrueType 字体 `(.ttf` 文件) 或 OpenType 字体（`.otf` 文件）。

关于字体的一个警告。我强烈建议您在将字体包含在应用程序之前检查字体的许可规则。虽然有一些网站允许免费下载字体，但其中很大一部分字体通常需要付费才能使用。

嵌入字体以便在应用程序中使用有两个部分。

1.  字体文件应放置在此文件夹中 (`Resources/Fonts`)。

    默认情况下，根据项目文件 (`WidgetBoard.csproj`) 内可以找到的以下行，字体将自动作为字体文件包含：

    `<MauiFont Include="Resources\Fonts\*" />`

    上述行的作用是将您刚刚包含的文件的**构建操作**设置为类型 `MauiFont`。

    如果您想手动执行此操作，可以在 Visual Studio 中右键单击文件，点击 **属性**，然后在属性面板中将**构建操作**设置为 **MauiFont**。

2.  配置字体。

    在启动应用程序时，您需要指定希望加载哪些字体。这通过 `MauiProgram.cs` 文件内的以下行执行：

    ```
    .ConfigureFonts(fonts =>
    {
    fonts.AddFont("Lobster-Regular.ttf", "Lobster");
    });
    ```

    在上述示例中，您将字体文件 `Lobster-Regular.ttf` 添加到字体集合中，并为其分配别名 **Lobster**。这意味着当您在应用程序中引用该文件时，只需使用 Lobster 的名称即可。



#### 图片

你几乎构建的每个应用程序都会包含一些图片。你希望支持的每个平台都有自己的规则，规定你需要提供哪些图片尺寸，以确保图片在它们运行的众多设备上渲染得清晰锐利。以 iOS 为例。为了在你的应用程序中提供一个 24x24 像素的图片，你必须提供三种不同的图片尺寸：24x24、48x48 和 72x72。这是由于苹果构建的设备具有不同的 DPI（每英寸点数）。安卓设备遵循类似的模式，但 DPI 并不相同。Windows 也是类似的情况。

图 3-2 展示了一个示例图片，它将被渲染为 24x24 像素。请注意，虽然 Windows 显示了三种尺寸，但这只是基于尝试覆盖最常见设置的推荐。实际上，Windows 设备的 DPI 可以变化得更大。图 3-2 展示了所有支持平台所需的图片尺寸，以便渲染一个 24x24 像素的图片。

![](img/530210_1_En_3_Fig2_HTML.png)

一组在不同放大倍数下的图标，标题为 android、iOS 和 MacCatalyst 以及 Windows。在 android 和 Windows 下，图标范围从 1x 到 4x 放大；在 iOS 和 MacCatalyst 下，图标范围从 1x 到 3x。

图 3-2

跨各种平台的所需图片尺寸

从上图可以看出，如果你的应用程序中有大量图片，每张图片至少需要维护五种不同的尺寸，那么很快就会变得非常痛苦。幸运的是，.NET MAUI 允许我们提供一个可缩放的矢量图形（SVG）图片，并在应用程序编译时为所有平台生成所需的图片。我无法告诉你我们所有 Xamarin.Forms 老兵对这项新功能有多么高兴！

目前，如果 SVG 图片的原始尺寸正确，你只需将其放入 `/Resources/Images/` 文件夹中，它就会在你的应用程序中开始工作。与字体自动拾取的方式类似，你可以在项目文件中查看内部，观察以下行 `<MauiImage Include="Resources\Images\*" />`，了解图片是如何处理的。

.NET MAUI 不会直接渲染 SVG，而是在编译时从 SVG 生成 PNG 图片。这意味着当你引用图片时，它需要具有 `.png` 扩展名。例如，当在代码中嵌入名为 `image.svg` 的图片时，你引用它为 `image.png`。

如果 SVG 的内容不是所需的尺寸，那么你可以添加一些配置来告诉工具如何设置图片的尺寸。为此，图片**不应**添加到 `/Resources/Images/` 文件夹中，因为工具最终会生成重复的图片，而无法确定哪个会胜出。相反，你可以只需将图片添加到 `/Resources/` 文件夹中，然后在项目文件中添加以下行：

```
The above code will treat the contents of the `image.svg` file as
being 24x24 pixels and then scale for each platform based on that
size.

Raw
Your final type
of resource to embed is raw files. This essentially means that what is
embedded can be loaded at runtime. A typical example of this is to
provide some data to preload into the application when first
starting.

Where To Begin?
.NET MAUI 应用程序有一个跨所有平台的主入口点。这为我们提供了一种集中应用程序初始化过程的方法，因此只需编写一次。
你可能会注意到，在上一节中涵盖的每个平台特定的主入口点中都调用了 `MauiProgram.CreateMauiApp()`。这是你的 .NET MAUI 和共享应用程序的主入口点。
`CreateMauiApp` 方法允许你启动你的应用程序。启动（bootstrapping）是指一个自我启动的过程，它应该能够持续或增长而不需要外部输入（维基百科引用）。这意味着你在该方法中的实现负责配置应用程序，从设置日志记录、一般应用程序配置以及注册依赖注入的实现。这是 .NET MAUI 相比 Xamarin.Forms 的一大改进。这是通过通用主机构建器（Generic Host Builder）完成的。

通用主机构建器
我在第 1 章中提到过，随着 .NET MAUI 的发展，强大的依赖注入（**Dependency Injection**，DI）是其中的一项优势。通用主机构建器（Generic Host Builder）在其他 .NET 框架（如 ASP .NET Core）中经过验证，并且值得庆幸的是，现在所有应用程序类型都可以使用它。
在我们深入探讨通用主机构建器的工作原理之前，让我们先看看依赖注入（DI）到底是什么，以及为什么你应该使用它。

什么是依赖注入？
**依赖注入**（DI）是一种旨在减少软件应用程序中硬编码依赖项的软件设计模式。依赖项是另一个对象所依赖的对象。这种硬编码依赖项的方法被称为紧密耦合。让我们通过一个例子来说明它是如何以及为什么这样命名，以及如何你可以消除对硬编码依赖项的需求，从而使你的设计变得松散耦合。

所以，我的妻子是一位出色的烘焙师。她烘焙这些美丽美味的蛋糕，这也是我最近体重增加的主要原因。我将使用她烘焙蛋糕的过程来展示依赖项的概念。

```
public class Baker
{
public Cake Bake()
{
}
}
```

上面的代码看起来相对简单，对吧？她烘焙一个蛋糕。现在让我们考虑她是如何制作蛋糕的。她需要一个方法来获取原料、称重、混合，最后烘烤。我们最终得到类似以下代码：

```
public class Baker
{
private readonly WeighingScale weighingScale = new WeighingScale();
private readonly Oven oven = new Oven();
private readonly MixingMachine mixingMachine = new MixingMachine();
private readonly IngredientsProvider ingredientsProvider = new IngredientsProvider();
public Cake Bake()
{
Ingredient ingredient = ingredientsProvider.Provide();
weighingScale.Weigh(ingredient);
}
}
```

我们可以看到，为了完成工作，`Baker` 需要知道所有这些不同的设备。现在想象一下，如果 `WeighingScale` 破坏了，并且提供了一个替换品。`Baker` 仍然需要称重原料，但不会关心称重是如何进行的。想象一下新的 `WeighingScale` 是数字的，现在需要电池。我们希望从 `Baker` 示例中的硬编码依赖项中移除这些原因有几点。

*   如果我们用不同的实现替换了 `WeighingScale`，我们必须修改 `Baker` 类。

*   如果 `WeighingScale` 有依赖项（例如我们新数字秤中的电池），它们也必须在 `Baker` 类中配置。

*   这使得单元测试更加困难，因为 `Baker` 在创建依赖项，因此单元测试会导致需要测试的内容远超单元测试设计的目的。



依赖注入可以通过实现*控制反转*（IoC）来帮助我们解决上述问题。控制反转本质上意味着我们将依赖项的知识从知道`Baker`依赖`WeighingScale`的`Baker`转变为知道可以称量配料但不是具体实现的东西。这是通过引入一个接口来完成的，我们将其称为`IWeighingScale`。

```
public class Baker
{
private readonly IWeighingScale weighingScale;
private readonly Oven oven = new Oven();
private readonly MixingMachine mixingMachine = new MixingMachine();
private readonly IngredientsProvider ingredientsProvider = new IngredientsProvider();
public Baker(
IWeighingScale weighingScale)
{
this.weighingScale = weighingScale;
}
public Cake Bake()
{
Ingredient ingredient = ingredientsProvider.Provide();
this.weighingScale.Weigh(ingredient);
}
}
```

现在我们的`Baker`知道一个可以称量其配料的接口，但不知道实际执行称量的东西。这意味着在称重秤损坏并更换新秤的情况下，`Baker`类无需任何更改来处理新秤。相反，它会在应用程序启动或引导过程中注册。

当然，我们应该对其他依赖项采用相同的方法。我在这里引入的一个额外概念是使用*构造函数注入*。构造函数注入是在创建`Baker`实例时提供已注册的依赖项的过程。因此，当我们的`Baker`被创建时，它会接收一个`WeighingScale`的实例。如果你有 Xamarin.Forms 的背景，你可能会遇到`DependencyService`。它提供了一种在应用程序中管理依赖注入的机制；然而，它在过去因不支持构造函数注入而受到批评。这并不意味着在 Xamarin.Forms 应用程序中无法实现构造函数注入，但需要使用第三方包，现在有很多优秀的包！现在它已经全部集成到.NET MAUI 中了。

注册依赖项
在上一节中，我讨论了如何在代码库中尽量减少具体依赖项。现在让我们看看如何配置这些依赖项，以便依赖方获得正确的实现。
你在通用主机构建器中注册的实现被称为服务，而将实现提供给依赖方的过程被称为`ServiceProvider`。你可以使用以下方式注册你的服务。

AddSingleton

单例注册意味着对象将只有一个实例。因此，根据我们的`Baker`需要使用`IWeighingScale`的示例，我们注册它如下：

```
builder.Services.AddSingleton();
```

然后每次解析`IWeighingScale`时，我们将提供相同的实例。这适合称重秤的示例，因为我们整个烘焙过程中都使用同一个。

极不可能你需要将视图模型注册为单例。这样做可能会引入一些你很可能不期望的行为，而且你还有可能泄漏内存。

AddTransient

瞬态注册与单例相反。每次解析实现时，都会创建一个新的实例并提供。因此，根据我们的`Baker`需要使用`IWeighingScale`的示例，我们注册它如下：

```
builder.Services.AddTransient();
```

如前所述，每次解析`IWeighingScale`时，我们将提供一个新实例。这里更好的示例可能是蛋糕模具内衬的防油纸。它们用一次就被扔掉了。

AddScoped

作用域注册介于单例和瞬态之间。将为一个“作用域”提供一个单个实例，然后当创建一个新的作用域时，将为该作用域的生命周期提供一个新实例。

```
builder.Services.AddScoped();
```

这种注册类型似乎更适合 Web 应用程序，其中请求进来，一个作用域将代表一个单个请求。在移动和桌面世界中，你的应用程序通常只有一个状态，因此不太可能需要作用域注册。目前.NET MAUI 没有提供任何自动创建作用域的功能，但你可以使用`IServiceScopeFactory`接口并最终实现它来创建自己的作用域。

应用程序生命周期
不幸的是，没有两个平台提供相同的行为集或生命周期事件，例如应用程序启动、后台或关闭的时间。这就是跨平台框架为我们提供一套封装的事件来覆盖大多数场景的地方。在.NET MAUI 应用程序中有四个主要的应用程序状态。

应用程序状态

这些是应用程序状态：

*   **未运行**：这意味着应用程序尚未启动并且未加载到内存中。这通常是应用程序已安装、设备已开机、用户已关闭应用程序或操作系统终止应用程序以释放一些资源时的情况。

*   **运行**：这意味着应用程序是可见的并且是焦点。

*   **非激活**：这意味着应用程序不再是焦点，但可能仍然可见。在移动设备上，这可能意味着操作系统正在显示权限请求警报（例如，一个请求使用摄像头的应用程序）或类似的情况。

*   **停止**：这意味着应用程序不再可见。

你现在可以看到.NET MAUI 应用程序如何在上述四个状态之间移动以及触发到应用程序的事件。图 3-3 显示了.NET MAUI 应用程序在其生命周期中可能采取的可能状态以及它如何在这些状态之间转换。

![](img/530210_1_En_3_Fig3_HTML.png)

从未运行到运行、然后到非激活和停止的流程图。它表示未运行状态为未加载到内存中，而其余 3 个状态表示已加载到内存中。

图 3-3
应用程序状态生命周期图

在我们深入探讨状态转换之间触发的每个事件的细节之前，我需要给你一些背景信息，了解如何访问这些事件以及为什么。为了访问这些事件，你必须访问`Window`类。在移动应用程序中有一个窗口确实不是常见的概念，但你必须认识到你正在处理一个跨平台框架，因此需要一个适合桌面和移动的方法。在我看来：移动应用程序是一个单窗口应用程序，而桌面可能是一个多窗口应用程序。

生命周期事件

现在让我们来看看移动应用程序状态之间的转换事件。

*   `Created`：
    此事件在平台窗口创建后触发。请注意，窗口可能尚未可见。

*   `Activated`：当窗口是焦点窗口时，此事件被触发。

*   `Deactivated`：当窗口不再是焦点窗口时，此事件被触发。请注意，窗口可能仍然可见。

*   `Stopped`：
    当窗口不再可见时，此事件被触发。应用程序可能从这种状态恢复，但不保证，因此建议你取消任何长时间运行的过程或任何可能在设备上消耗资源的东西。移动操作系统对后台可以发生的事情要严格得多。



*   `已恢复`:
    当应用程序从`已停止`状态恢复时，会触发此事件。建议重新准备应用程序以完全使用（例如，订阅事件或消息，刷新任何可见内容）。

*   `正在销毁`: 当平台窗口正在被销毁并从内存中移除时，会触发此事件。建议您取消订阅事件或消息。

处理生命周期事件
默认情况下，.NET MAUI 应用程序不会为您提供对生命周期事件的访问权限；您必须主动选择加入。要选择加入，您必须修改您的`App`类。

打开 Visual Studio。您需要将一个新的类添加到您的项目中，并将其命名为`StateAwareWindow`。您的新类需要进行修改，使其看起来如下所示：

```
public class StateAwareWindow: Window
{
public StateAwareWindow() : base()
{
}
public StateAwareWindow(Page page) : base(page)
{
}
protected override void OnCreated()
{
// 初始化我们的应用程序
}
}
```

在您的应用程序中，您可以覆盖所有在特定事件发生时将执行的函数。每个覆盖函数都遵循前面描述的事件命名规则，并带有`On`前缀。因此，要处理`Activated`事件，您需要覆盖`OnActivated`方法。

最后一步是使用新的类，因此，在您的`App.xaml.cs`文件中，添加以下内容：

```
protected override Window CreateWindow(IActivationState activationState)
{
return new StateAwareWindow(MainPage);
}
```

这将创建一个新的`StateAwareWindow`实例，并将其传递给应用程序的`MainPage`引用。如果您没有将`Page`引用传递给`Window`实现，您将遇到异常。

跨平台映射到平台生命周期事件
我坚信，尽管.NET MAUI 为我们提供了这些事件，但您应该了解它们如何映射到底层平台。如果您了解平台特定端正在调用什么，当出现问题时，它真的可以帮助您诊断问题，或者可能为您的情况指明更好的方法。

让我们分解.NET MAUI 生命周期事件如何映射到平台特定事件，然后展示如果您需要使用它们，哪些部分没有映射。参见表 3-1。

表 3-1
跨平台生命周期事件映射到平台特定事件

事件 |
 Android |
 iOS/MacCatalyst |
 Windows |

| --- | --- | --- | --- | --- | --- | --- | --- | --- |

`Created` |
 `OnPostCreate` |
 `FinishedLaunching` |
 `Created` |

`Activated` |
 `OnResume` |
 `OnActivated` |
 `Activated(CodeActivated`和`PointerActivated)` |

`Deactivated` |
 `OnPause` |
 `OnResignActivation` |
 `Activated(Deactivated)` |

`Stopped` |
 `OnStop` |
 `DidEnterBackground` |
 `VisibilityChanged` |

`Resumed` |
 `OnRestart` |
 `WillEnterForeground` |
 `Resumed` |

`Destroying` |
 `OnDestroy` |
 `WillTerminate` |
 `Closed` |

此列表目前可能不会提供太多意义，我也不会担心您需要了解这些。这里的目的是为您提供快速查找，以便您能够研究任何生命周期事件是否出错，或者可能不适合您的解决方案。

平台特定生命周期事件
实际上，.NET MAUI 没有映射到许多平台特定的生命周期事件。.NET MAUI 提供的是一组跨所有平台一致映射的生命周期事件。本节中的其余部分确实是每个平台特有的。我不会涵盖每个单独事件的全部细节；但是，我将涵盖如何使用一个事件，以便您知道如何使用更适合您用例的事件。

在搜索有关平台特定事件的信息时，请不要局限于搜索.NET MAUI 特定文档。您有利用平台 API 的能力。您应该能够在 Android 或 iOS 的上下文中搜索信息，并且代码应该相对容易转换为 C#。

要注册平台特定事件，您需要使用`MauiAppBuilder`类的`ConfigureLifecycleEvents`方法。

让我们为每个平台看一个具体的示例。以下每个示例中的代码基本相同，但保留了重复以展示整体情况。我已用**粗体**突出显示差异，以显示关键差异。

Android

要接收 Android 生命周期事件的通知，您调用`MauiAppBuilder`对象上的`ConfigureLifecycleEvents`方法。然后，您可以使用`AddAndroid`方法并指定您希望处理的事件以及如何处理它们。

```
using Microsoft.Maui.LifecycleEvents;
namespace WidgetBoard;
public static class MauiProgram
{
public static MauiApp CreateMauiApp()
{
var builder = MauiApp.CreateBuilder();
builder
.UseMauiApp()
.ConfigureLifecycleEvents(events =>
{
#if ANDROID
events.AddAndroid(lifecycle=>
lifecycle.OnStart((activity) => OnStart(activity)));
static void OnStart(Activity activity)
{
// 执行您的 OnStart 逻辑
}
#endif
});
return builder.Build();
}
}
```

有关可用生命周期事件的更多信息，我建议您查看以下文档页面：
Microsoft: [`https://learn.microsoft.com/dotnet/maui/fundamentals/app-lifecycle#android`](https://learn.microsoft.com/dotnet/maui/fundamentals/app-lifecycle%2523android)
Android: [`https://developer.android.com/guide/components/activities/activity-lifecycle`](https://developer.android.com/guide/components/activities/activity-lifecycle)

iOS 和 MacCatalyst

要接收 iOS 生命周期事件的通知，您调用`MauiAppBuilder`对象上的`ConfigureLifecycleEvents`方法。然后，您可以使用`AddiOS`方法并指定您希望处理的事件以及如何处理它们。

```
using Microsoft.Maui.LifecycleEvents;
namespace WidgetBoard;
public static class MauiProgram
{
public static MauiApp CreateMauiApp()
{
var builder = MauiApp.CreateBuilder();
builder
.UseMauiApp()
.ConfigureLifecycleEvents(events =>
{
#if IOS || MACCATALYST
events.AddiOS(lifecycle =>
lifecycle.OnActivated((app) => OnActivated(app)));
static void OnActivated(UIKit.UIApplication application)
{
// 执行您的 OnActivated 逻辑
}
#endif
});
return builder.Build();
}
}
```

有关可用生命周期事件的更多信息，我建议您查看以下文档页面：
Microsoft: [`https://learn.microsoft.com/dotnet/maui/fundamentals/app-lifecycle#ios`](https://learn.microsoft.com/dotnet/maui/fundamentals/app-lifecycle%2523ios)
iOS: [`https://developer.apple.com/documentation/uikit/app_and_environment/managing_your_app_s_life_cycle?language=objc`](https://developer.apple.com/documentation/uikit/app_and_environment/managing_your_app_s_life_cycle%253Flanguage%253Dobjc)

Windows

要接收 Windows 生命周期事件的通知，您调用`MauiAppBuilder`对象上的`ConfigureLifecycleEvents`方法。然后，您可以使用`AddWindows`方法并指定您希望处理的事件以及如何处理它们。



```
using Microsoft.Maui.LifecycleEvents;
namespace WidgetBoard;
public static class MauiProgram
{
public static MauiApp CreateMauiApp()
{
var builder = MauiApp.CreateBuilder();
builder
.UseMauiApp()
.ConfigureLifecycleEvents(events =>
{
#if WINDOWS
events.AddWindows(lifecycle =>
lifecycle.OnActivated((window, args) => OnActivated(window, args)));
static void OnActivated(Microsoft.UI.Xaml.Window window, Microsoft.UI.Xaml.WindowActivatedEventArgs args)
{
// 执行你的 OnActivated 逻辑
}
#endif
});
return builder.Build();
}
}
```

关于可用的生命周期事件，我推荐你查阅以下文档页面：
Microsoft: [`https://learn.microsoft.com/dotnet/maui/fundamentals/app-lifecycle#windows`](https://learn.microsoft.com/dotnet/maui/fundamentals/app-lifecycle)
你可能已经注意到 `#if` 语句的使用。由于在单个项目中为多个平台编译的性质，你需要编写平台特定的代码。如果你像我一样不喜欢 `#if`
语句，或者希望将其使用降到最低，那么不必担心：我们将在第 13 章中更深入地探讨如何减少其使用。

摘要

在本章中，你学习了

*   .NET MAUI 应用程序的主要组件

*   获得了一次茶歇时间

*   学习了启动过程

*   学习了 .NET MAUI 应用程序的生命周期

在下一章中，你将学习

*   架构应用程序的不同可能性

*   选择要使用的架构

*   通过创建你的 `ClockWidget` 来查看一个具体的示例

*   学习如何使用 NuGet 包进一步优化你的实现

4. 适合你的架构

在本章中，你将了解一些可以用于构建 .NET MAUI 应用程序的可能的架构模式。目标是提供足够的细节来帮助你找到最适合你的架构。我想指出的是，关于选择哪种架构没有正确答案。最好的选择是选择一个你认为将使你和你团队受益的架构。
我旨在在本章的整个过程中消除以下误解：
“你被迫使用 XAML。”
“你被迫使用 MVVM。”
似乎存在一个普遍的误解，即 Xamarin.Forms 和 .NET MAUI 主要围绕仅使用 XAML 和 MVVM 构建。虽然这是开发者采取的最常见方法，但它并没有强加给我们。

一个衡量标准

你将使用每个选项构建相同的控件，以提供一种比较差异的方法。你将要构建的控件是一个 `ClockWidget`。
此控件的目的是执行以下操作：

*   在你的应用程序中显示当前时间。

*   每分钟更新时间。

图 4-1 显示了控件的一个非常粗略的布局，其中包含当前日期和时间。你将在第 5 章中通过能够格式化日期和时间信息的能力来整理这个布局，但目前让我们只关注一个有限的示例，以突出不同选项之间的差异。图 4-1 显示了当你完成本章时，`ClockWidget`
在你的应用程序中渲染的样子。

![](img/530210_1_En_4_Fig1_HTML.jpg)

一个文本框表示时间和日期，读取为 24，斜杠 0 5，斜杠 2022\. 11，冒号，30。

图 4-1
`ClockWidget` 控件渲染的草图

先决条件
在开始本章中你要审查的每种架构之前，你需要做一些背景设置来准备。

你需要添加一个新类。此实现将允许你的小部件在特定时间段后安排执行一个操作。在你的 `ClockWidget` 情景中，你可以安排更新 UI。让我们将这个 `Scheduler` 类添加到你的项目中。

*   右键单击 *WidgetBoard* 项目。

*   选择 **添加** ➤ **类。**

*   给它命名为 *Scheduler*。

*   点击 **添加。**

你想要修改文件的内容，使其如下所示：

```
using System.Threading.Tasks;
public class Scheduler
{
public void ScheduleAction(TimeSpan timeSpan, Action action)
{
Task.Run(async () =>
{
await Task.Delay(timeSpan);
action.Invoke();
});
}
}
```

在接下来的几节中，你将查看代码示例，而不是直接实现它们。这是为了提供一些比较，以便你在构建应用程序和成长为跨平台开发者时，能够找出什么最适合你。在本章结束时，你将采用你选择的方案并将其添加到你的应用程序中，以便你可以看到你的 `ClockWidget` 的最终结果。

模型视图视图模型 (MVVM)

模型视图视图模型 (MVVM) 是一种关注将用户界面 (View) 与业务逻辑 (Model) 分离的软件设计模式。它通过在中间使用一个层（ViewModel）来实现这一点。MVVM 允许干净的展示和业务逻辑分离。图 4-2 显示了 MVVM 架构组件之间的干净分离。

![](img/530210_1_En_4_Fig2_HTML.png)

一个图表表示从左到右标记为视图、视图模型和模型的三个模块。它表示视图和视图模型之间的数据绑定，它们被分组为展示逻辑。模型表示业务逻辑。

图 4-2
MVVM 模式的概述

创建 UI 和业务逻辑之间的这种分离带来了几个好处：

*   使单元测试更容易

*   允许视图被替换甚至重写，而不会影响其他部分

*   鼓励代码重用

*   提供将 UI 开发与业务逻辑开发分离的能力

任何设计模式的关键部分都是知道在哪里定位你的代码部分，使其符合并遵守规则。让我们更深入地了解这个模式的三个关键部分。

模型
模型是你存储业务逻辑的地方。它通常从数据库/webservice 等多种事物中加载。
对于你的业务逻辑，你将依赖于在本章“先决条件”部分创建的 `Scheduler` 类。

视图
视图定义应用程序的布局和外观。它是用户将看到和与之交互的内容。在 .NET MAUI 中，视图通常使用 XAML 编写（如果可能），但有时需要编写代码隐藏中的逻辑。你将在本章后面学习这一点；你不必使用 XAML，所以如果你觉得 XAML 不适合你，不必担心。
在 .NET MAUI 中，视图通常是 `ContentPage` 或从 `ContentPage` 或 `ContentView` 继承的实现。如果你想要在应用程序中渲染一个完整页面（基本上是一个将填充应用程序的视图），则使用 `ContentPage`。对于较小的东西（比如小部件！），你使用 `ContentView`。对于你的实现，你将继承自 `ContentView`。
我在第 2 章中讨论过，大多数 XAML 文件都附带一个相关的 C# 文件。基于 XAML 的视图也不例外。考虑到这一点，让我们看看需要在每个文件中放置的内容。

XAML

C# (代码隐藏)

以下代码将由 .NET MAUI 模板为你创建。它包含供参考。

```
namespace WidgetBoard;
public partial class ClockWidget : ContentView
{
public ClockWidget()
{
InitializeComponent();
}
}
```

上面调用的 `InitializeComponent`
方法是构建基于 XAML 的视图时必不可少的。它导致 XAML 被加载并解析为 XAML 文件中定义的控件的实例。



ViewModel
ViewModel
作为视图（View）和模型（Model）之间的桥梁，负责暴露属性和命令供视图绑定。与仅使用代码隐藏（code-behind）构建应用程序相比，我们可以将属性视为控件引用的映射，而命令则是事件。绑定机制为视图和 ViewModel 都提供了发送和接收更新的方式。

为了让 ViewModel 通知视图某个属性已更改（因此视图需要刷新屏幕上显示的值），你需要使用`INotifyPropertyChanged`接口。该接口提供了一个`PropertyChanged`事件，你必须实现它，并在数据绑定值发生变化时触发该事件。这一切都由 XAML 绑定引擎处理，你将在下一章中更详细地了解它。让我们创建你的 ViewModel 类，然后分解其中的内容。

```
public class ClockWidgetViewModel : INotifyPropertyChanged
{
public event PropertyChangedEventHandler PropertyChanged;
private readonly Scheduler scheduler = new();
private DateTime time;
public DateTime Time
{
get
{
return time;
}
set
{
if (time != value)
{
time = value;
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Time)));
}
}
}
public ClockWigetViewModel()
{
SetTime(DateTime.Now);
}
public void SetTime(DateTime dateTime)
{
Time = dateTime;
scheduler.ScheduleAction(
TimeSpan.FromSeconds(1),
() => SetTime(DateTime.Now));
}
}
```

你完成了以下工作：

*   创建了一个名为`ClockWidgetViewModel`的类

*   实现了`INotifyPropertyChanged`
    接口

*   添加了一个属性，当`set`时会检查其值是否真的发生了变化，如果变化了，则触发`PropertyChanged`事件，并传递已更改属性的名称

*   添加了一个方法来设置`Time`属性，并使其每秒重复执行，以便小部件看起来像是一个正在计时的时钟

模型视图更新（MVU）

模型视图更新（Model View Update）
是一种用于构建交互式应用程序的软件设计模式。该概念源自 Elm 编程语言。从名称上看，MVU 包含三个关键部分：

*   **模型（Model）**：这是你的应用程序的状态。

*   **视图（View）**：这是你状态的可视化表示。

*   **更新（Update）**：这是更新你状态的一种机制。

图 4-3 展示了这三个组件如何相互关联和交互。

![](img/530210_1_En_4_Fig3_HTML.png)

一个从左到右表示三个标记为模型、视图和更新的模块的图表。从模型到视图的箭头表示状态，而从视图到更新的箭头表示绑定或命令。从更新回到模型的箭头表示状态变化。

图 4-3
MVU 模式的概述

这种模式提供了以下几项优势：

*   明确定义了状态允许更新的规则

*   易于测试

任何设计模式的关键部分都是知道如何定位代码的不同部分，使其符合并遵守规则。让我们更深入地了解这种模式的三個关键部分。

使用 Comet 入门

首先，你必须安装 Comet 项目模板。为此，请打开一个终端窗口并运行以下命令：

```
dotnet new –install Clancey.Comet.Templates.Multiplatform
```

这将安装模板，以便你可以创建一个新项目。不幸的是，这与你到目前为止一直在处理的 WidgetBoard 项目有所不同。

接下来，你需要创建项目。这仍然是通过终端完成的：

```
dotnet new comet -–name WidgetBoard.Mvu
```

这将创建一个你可以开始修改的新项目。

添加你的 MVU 实现

继续打开你刚刚创建的项目。

你需要做的第一件事是使用你在 MVVM 模型示例中创建的相同`Scheduler`类来实现你的 MVU。这里再次提供它以方便使用：

```
public class Scheduler
{
public void ScheduleAction(TimeSpan timeSpan, Action action)
{
Task.Run(async () =>
{
await Task.Delay(timeSpan);
action.Invoke();
}
}
}
```

最后，继续创建你的`ClockWidget`类：

```
public class ClockWidget : View
{
[State]
readonly Clock clock = new();
[Body]
View body()
=> new Text(() => $"{clock.Time}")
.FontSize(80)
.HorizontalLayoutAlignment(LayoutAlignment.Center)
.VerticalLayoutAlignment(LayoutAlignment.Center);
public class Clock : BindingObject
{
readonly Scheduler scheduler = new();
public DateTime Time
{
get => GetProperty();
set => SetProperty(value);
}
public Clock()
{
SetTime(DateTime.Now);
}
void SetTime(DateTime dateTime)
{
Time = dateTime;
scheduler.ScheduleAction(
TimeSpan.FromSeconds(1),
() =>
{
SetTime(DateTime.Now);
});
}
}
}
```

现在你已经添加了大量代码，让我们总结一下你做了什么。

*   你创建了一个名为`ClockWidget`的新类。

*   你将你的状态类型定义为`Clock`。

*   你初始化了（在 MVU 模式中称为`init`）你的**模型**字段`clock`。

*   你使用`body()`函数定义了你的**视图**。

*   你以`SetTime`方法的形式定义了你的**更新**函数。

请注意，调用更新时有两种常见场景：用户交互（例如按钮的点击/轻点）和异步后台工作。你这里的示例适用于第二种场景。

XAML 与 C#标记

XAML 已被证明是构建 Xamarin.Forms 应用程序 UI 的重要组成部分，并且很可能在.NET MAUI 中继续发挥作用，但我想明确的是，你不必使用它。因此，如果你像一些朋友和同事一样，觉得 XAML 的冗长让你感到不适，那么有一个解决方案！

你可以在 XAML 中创建的任何内容最终都可以在 C#中创建。此外，还有改进构建 UI 所需的 C#可读性的方法。

仅使用 C#构建用户界面的好处包括

*   视图的单个文件。无需配对`.xaml.cs`和`.xaml`文件。

*   更好的重构选项，因此重命名 XAML 中的属性或命令不会更新 C#。

让我们通过示例说明如何使用 C#构建你的`ClockWidget`，然后我将展示如何使用 C#标记简化它。（我必须补充的是，你需要引入一个开源包）。此外，这些示例仍然使用 MVVM 构建。

纯 C#

如前所述，你可以在 XAML 中构建的任何内容也可以在 C#中构建。以下代码展示了如何使用 C#构建与你的`ClockWidget`完全相同的 XAML 定义：

```
using WidgetBoard.ViewModels;
namespace WidgetBoard.Views;
public class ClockWidget : ContentView
{
public ClockWidget()
{
BindingContext = new ClockWidgetViewModel();
var label = new Label
{
FontSize = 80,
HorizontalOptions = LayoutOptions.Center,
VerticalOptions = LayoutOptions.Center
};
label.SetBinding(
Label.TextProperty,
nameof(ClockWidgetViewModel.Time));
Content = label;
}
}
```

上述代码执行以下操作：

*   创建一个表示你的`ClockWidget`的单个文件

*   将你的小部件的`BindingContext`指向`ClockWidgetViewModel`

*   创建一个标签，并将其`Text`属性绑定到视图模型的`Time`属性

*   将标签分配给视图的内容

C#标记

我最近开始认识到能够流畅构建 UI 的价值。我通常不这么做，因为我个人觉得用 XAML 构建很舒服，或者可能是斯德哥尔摩综合症在作祟☺（我现在已经使用 XAML 超过 10 年了）。当我这样做时，它需要尽可能容易阅读和构建，因为我不经常这样做。

作为.NET MAUI 社区工具包的维护者之一，我们提供的包之一是 CommunityToolkit.Maui.Markup。它提供了一套扩展方法和辅助工具，用于流畅地构建 UI。



```
using CommunityToolkit.Maui.Markup;
using WidgetBoard.ViewModels;
namespace WidgetBoard.Views;
public class ClockWidget : ContentView
{
public ClockWidget()
{
BindingContext = new ClockWidgetViewModel();
Content = new Label()
.Font(size: 80)
.CenterHorizontal()
.CenterVertical()
.Bind(Label.TextProperty, nameof(ClockWidgetViewModel.Time));
}
}
```

这段代码与纯 C# 示例执行相同的步骤；然而，
代码的可读性要高得多。我确信你能想象到，当 UI 的复杂性增加时，这种流畅的方法确实能给你带来真正的益处。

本书选择的结构
在本书中，我们将使用基于 MVVM 的架构
通过 XAML 构建 UI。

我选择 MVVM 的原因如下：

*   我在过去 10 多年里一直使用这种架构，所以它对我来说
    当然感觉很自然。

*   在过去十年中，它一直是构建应用程序的一种非常常见的方式，因此网上有大量的资源可以帮助你克服围绕它的问题。

*   它是所有微软产品中的一种常见模式，并且有经过验证的记录。

现在我已经涵盖了各种架构选项并决定使用 MVVM，让我们继续添加特定的 Views 和 ViewModels，以便它可以在应用程序中使用。然后我将展示如何开始简化实现，以便代码只需包含核心逻辑，避免添加大量样板代码。

添加 ViewModels

首先，在您的项目中添加一个新文件夹。

*   右键单击 *WidgetBoard* 项目。

*   选择 **添加** ➤ **新建
    文件夹。**

*   输入名称 *ViewModels*。

*   点击 **添加。**

这个文件夹将包含您应用程序的视图模型。让我们继续添加第一个。

添加 IWidgetViewModel

您需要添加的第一项是一个接口。它将表示您在应用程序中创建的所有小部件视图模型。

*   右键单击 `ViewModels`
    文件夹。

*   选择 **添加** ➤ **新建项。**

*   选择 **接口** 类型。

*   输入名称 *IWidgetViewModel*。

*   点击 **添加。**

将此文件修改为以下内容：

```
namespace WidgetBoard.ViewModels;
public interface IWidgetViewModel
{
int Position { get; set; }
string Type { get; }
}
```

添加 BaseViewModel

这将作为所有视图模型的基础类，以便您只需编写一次样板代码。别担心；您将看到如何进一步优化它！

*   右键单击 `ViewModels`
    文件夹。

*   选择 **添加** ➤ **类。**

*   输入名称 *BaseViewModel*。

*   点击 **添加。**

您可以用以下代码替换类文件的 内容：

```
using System.ComponentModel;
using System.Runtime.CompilerServices;
namespace WidgetBoard.ViewModels;
public abstract class BaseViewModel : INotifyPropertyChanged
{
public event PropertyChangedEventHandler PropertyChanged;
protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
protected bool SetProperty(ref TValue backingField, TValue value, [CallerMemberName] string propertyName = "")
{
if (Comparer.Default.Compare(backingField, value) == 0)
{
return false;
}
backingField = value;
OnPropertyChanged(propertyName);
return true;
}
}
```

您应该熟悉类中第一行的内容：

```
public event PropertyChangedEventHandler PropertyChanged;
```

这是作为实现 `INotifyPropertyChanged`
接口的一部分必须添加的事件定义，它作为视图模型更新视图的机制。

下一个方法提供了一种轻松触发 `PropertyChanged`
事件的机制：

```
protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

`OnPropertyChanged`
方法可以带或不带 `propertyName` 的值传递进行调用。通过传递值，您正在指示视图模型上已更改的属性名称。如果您不传递，那么 `[CallerMemberName]`
属性将使用调用者的名称。如果这有点不清楚，别担心；当您将属性添加到您的 `ClockWidgetViewModel`
时，它将变得非常清楚，请耐心等待。

最后一个方法增加了很多价值：

```
protected bool SetProperty(
ref TValue backingField,
TValue value,
[CallerMemberName] string propertyName = "")
{
if (Comparer.Default.Compare(backingField, value) == 0)
{
return false;
}
backingField = value;
OnPropertyChanged(propertyName);
return true;
}
```

`SetProperty`
方法执行以下操作：

*   允许您从属性设置器中调用它，传递正在设置的字段和值

*   检查值是否与后备字段不同，基本上确定属性是否真的发生了变化

*   如果它发生了变化，它将使用新的 `OnPropertyChanged`
    方法触发 `PropertyChanged` 事件

*   返回一个 `Boolean` 指示
    值是否真的发生了变化。这在需要更新其他属性或命令时真的很有用！

这完成了基础视图模型的实现。让我们继续将其作为 `ClockWidgetViewModel`
的基础，以真正体会它提供的价值。

添加 ClockWidgetViewModel

让我们像您为 `BaseViewModel.cs`
文件所做的那样，在 `ViewModels`
文件夹中添加一个新的类文件。将此文件命名为 `ClockWidgetViewModel`
，并将内容修改为以下内容：

```
using System;
using System.ComponentModel;
namespace WidgetBoard.ViewModels;
public class ClockWidgetViewModel : BaseViewModel, IWidgetViewModel
{
private readonly Scheduler scheduler = new();
private DateTime time;
public DateTime Time
{
get => time;
set => SetProperty(ref time, value);
}
public int Position { get; set; }
public string Type => "Clock";
public ClockWidgetViewModel()
{
SetTime(DateTime.Now);
}
public void SetTime(DateTime dateTime)
{
Time = dateTime;
scheduler.ScheduleAction(
TimeSpan.FromSeconds(1),
() => SetTime(DateTime.Now));
}
}
```

上面的代码应该很熟悉。您在回顾 MVVM 时看到了它。
这里的优化是将 `Time` 属性的大小减少到
仅 5 行，而原始示例是 16 行代码。

添加 Views

首先，在您的项目中添加一个新文件夹。

*   右键单击 *WidgetBoard* 项目。

*   选择 **添加** ➤ **新建
    文件夹。**

*   输入名称 *Views*。

*   点击 **添加。**

这个文件夹将包含您应用程序的视图。让我们继续添加您的第一个。

添加 IWidgetView

您需要添加的第一项是一个接口，以表示您在应用程序中创建的所有小部件视图模型。

*   右键单击 `Views`
    文件夹。

*   选择 **添加** ➤ **新建项。**

*   选择 **接口** 类型。

*   输入名称 *IWidgetView*。

*   点击 **添加。**

将此文件的内容修改为以下内容：

```
using WidgetBoard.ViewModels;
namespace WidgetBoard.Views;
public interface IWidgetView
{
int Position { get => WidgetViewModel.Position; set => WidgetViewModel.Position = value; }
IWidgetViewModel WidgetViewModel { get; set; }
}
```

添加 ClockWidgetView

您需要添加的下一个项是一个 `ContentView`。这是您第一次这样做，因此请使用以下步骤：

*   右键单击 `Views`
    文件夹。

*   选择 **添加** ➤ **新建项。**

*   选择 **.NET MAUI** 选项卡。

*   选择 **.NET MAUI ContentView (XAML)**
    选项。

*   输入名称 *ClockWidgetView*。

*   点击 **添加。**



注意到你的项目中已经添加了两个新文件：`ClockWidgetView.xaml`
和`ClockWidgetView.xaml.cs`。
你可能已经注意到，`ClockWidgetView.xaml.cs`
文件在解决方案资源管理器面板中是隐藏的，你需要展开`ClockWidgetView.xaml`
文件左侧的箭头来显示它。
让我们更新这两个文件，使其与原始示例中的内容保持一致。

打开`ClockWidgetView.xaml`
文件，并将内容修改为以下内容：

打开`ClockWidgetView.xaml.cs`
文件，并将内容修改为以下内容：

```
using WidgetBoard.ViewModels;
namespace WidgetBoard.Views;
public partial class ClockWidgetView : Label, IWidgetView
{
public ClockWidgetView()
{
InitializeComponent();
WidgetViewModel = new ClockWidgetViewModel();
BindingContext = WidgetViewModel;
}
public IWidgetViewModel WidgetViewModel { get; set; }
}
```

这样就完成了将`ClockWidget`添加到你的代码库的工作。现在你需要修改你的应用程序，以便能够看到这个组件的运行效果！

查看你的组件
为了在你的应用程序中查看你的组件，你需要对首次创建项目时生成的`MainPage.xaml`
和
`MainPage.xaml.cs`
文件进行一些修改。

修改 MainPage.xaml

只需用以下内容替换文件的内容。

原始文件包含一个随.NET MAUI 模板一起提供的基本示例，但在当前应用程序中并不实用。

修改 MainPage.xaml.cs

你需要修改这个文件的内容，因为你已经从`MainPage.xaml`文件中删除了一些控件。
如果你不更新这个文件，Visual Studio 将会报告编译错误。你可以用以下内容替换`MainPage.xaml.cs`文件的全部内容，以移除从 XAML 文件中删除的控件的引用：

```
namespace WidgetBoard;
public partial class MainPage : ContentPage
{
public MainPage()
{
InitializeComponent();
}
}
```

这样就完成了你需要在应用程序中进行的所有修改。让我们看看你的应用程序现在的样子！

测试应用程序

如果你像在第 2 章中学习的那样构建并运行你的应用程序，你会发现它渲染的`ClockWidget`
与我最初设计的样子完全一致。图 4-4 展示了在 macOS 上运行的应用程序中渲染的时钟组件。

![](img/530210_1_En_4_Fig4_HTML.jpg)

组件板显示的日期和时间如下所示：22，斜杠，12，斜杠，2022\. 21，冒号，23，冒号，55。

图 4-4
在 macOS 上运行的应用程序中渲染的时钟组件

你已经了解了在使用 MVVM 时如何优化你的代码库，但我还想提供一些关于如何利用社区的力量来进一步提升你开发体验的详细信息。

MVVM 增强
我将涵盖两个关键部分，说明你如何利用现有包来减少需要编写的代码量。

MVVM 框架

有几个 MVVM 框架可以在此基础上提供基础类实现，并提供不同级别的其他附加功能。列举几个如下，

*   CommunityToolkit.Mvvm

*   MVVMLight

*   FreshMVVM

*   Prism

*   Refractored.MVVMHelpers

*   ReactiveUI

这些包最终会为你提供一个与之前创建的`BaseViewModel`类非常相似的基础类。例如，Prism 库提供了`BindableBase`
类，你可以使用它。它在代码编写和维护方面又提供了一种优化，减少了需要编写的代码量。
你可以更进一步，但你需要相信……

魔法

是的，没错：魔法是真实存在的！这些方法涉及自动生成所需的模板代码，这样我们开发者就不需要手动编写。有两个主要的包提供这种功能。它们通过不同的机制提供这些功能，但效果同样出色。

*   Fody：IL 生成，[`https://github.com/Fody/Home`](https://github.com/Fody/Home)

*   CommunityToolkit.Mvvm：源生成器（是的，这再次被提及），[`https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/`](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/)

过去，我对使用这些包持怀疑态度。我觉得我在失去需要保留的部分控制权。现在我意识到我太天真了，这真的很令人印象深刻。

让我们看看这些包如何进一步减少代码量。这个示例使用了 CommunityToolkit.Mvvm，
它提供了`ObservableObject`基础类，并提供了一种非常棒的方式来为希望触发`PropertyChanged`
事件的字段添加属性（`[ObservableProperty]`）。这样就会生成一个与字段名称相同但首字母大写的属性，所以`time`变成`Time`。

```
public partial class ClockWidgetViewModel : ObservableObject
{
[ObservableProperty]
private DateTime time;
public ClockWigetViewModel()
{
SetTime(DateTime.Now);
}
public void SetTime(DateTime dateTime)
{
Time = dateTime;
scheduler.ScheduleAction(
TimeSpan.FromSeconds(1),
() => SetTime(DateTime.Now));
}
}
```

与原始示例相比，这从 17 行减少到了 2 行！我特别喜欢的是它减少了模板代码的噪音，从而更侧重于我们开发者需要编写的代码。

你可能已经注意到，你仍然在代码中引用了`Time`属性，但你还没有提供这个属性的定义。这就是魔法发挥作用的地方！如果你右键点击`Time`属性并选择*转到定义…*，它将打开以下源代码，你可以查看工具包为你创建了什么：

```
// 
#pragma warning disable
#nullable enable
namespace WidgetBoard.ViewModels
{
partial class ClockWidgetViewModel
{
/// 
[global::System.CodeDom.Compiler.GeneratedCode("CommunityToolkit.Mvvm.SourceGenerators.ObservablePropertyGenerator", "8.0.0.0")]
[global::System.Diagnostics.CodeAnalysis.ExcludeFromCodeCoverage]
public global::System.DateTime Time
{
get => time;
set
{
if (!global::System.Collections.Generic.EqualityComparer.Default.Equals(time, value))
{
OnTimeChanging(value);
OnPropertyChanging(global::CommunityToolkit.Mvvm.ComponentModel.__Internals.__KnownINotifyPropertyChangingArgs.Time);
time = value;
OnTimeChanged(value);
OnPropertyChanged(global::CommunityToolkit.Mvvm.ComponentModel.__Internals.__KnownINotifyPropertyChangedArgs.Time);
}
}
}
/// Executes the logic for when  is changing.
[global::System.CodeDom.Compiler.GeneratedCode("CommunityToolkit.Mvvm.SourceGenerators.ObservablePropertyGenerator", "8.0.0.0")]
partial void OnTimeChanging(global::System.DateTime value);
/// Executes the logic for when  just changed.
[global::System.CodeDom.Compiler.GeneratedCode("CommunityToolkit.Mvvm.SourceGenerators.ObservablePropertyGenerator", "8.0.0.0")]
partial void OnTimeChanged(global::System.DateTime value);
}
}
```

你可以看到生成的源代码看起来有点杂乱，但它确实生成了你需要的属性。查看上面加粗的部分。
关于 CommunityToolkit.Mvvm
提供的功能，我仅仅触及了表面。我强烈建议你参考 [`https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/`](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/) 上的文档，了解它如何进一步帮助你进行应用程序开发。



摘要
我希望我已经清楚地说明，做事情或构建应用程序没有唯一正确的方法。你应该选择和挑选最适合你环境的方法。鉴于这一点，本章的目标是为你提供关于应用程序架构的几种不同方法的良好概述。总会有很多观点在流传，表明人们更喜欢哪种架构，但我强烈建议你评估哪种架构最能帮助你实现目标。

在本章中，你将

*   学习到架构应用程序的不同可能性

*   确定要使用哪种架构

*   通过创建`ClockWidget`来通过具体示例进行演练

*   学习如何使用 NuGet 包进一步优化你的实现

在下一章中，你将

*   在你的应用程序中创建和应用一个图标

*   添加一些占位符页面和视图模型

*   用一些 UI 填充你的第一个页面，并设置绑定到视图模型

*   探索数据绑定及其许多用途

*   了解 XAML

*   学习你可以用来组合其他控件的可能的布局

*   了解 Shell 并将其应用于构建应用程序的结构

*   应用 Shell 导航以允许你进行导航

*   构建你的飞出菜单

源代码
本章产生的源代码可以在 GitHub 存储库中找到
[`github.com/Apress/Introducing-MAUI/tree/main/ch04`](https://github.com/Apress/Introducing-MAUI/tree/main/ch04)。

第二部分用户界面

5. 用户界面基础

在本章中，你将研究构建 .NET MAUI 应用程序的基本部分。你将应用一个图标和启动画面，添加一些页面及其相关的视图模型，并配置页面和视图模型之间的一些绑定。你还将了解 XAML 是什么以及它在构建应用程序页面和 Shell 时能提供什么。你还将学习 Shell 如何允许你在应用程序页面之间进行导航。

先决条件
在你可以跳入使用 Shell 之前，需要做一些设置。如果 Shell 仍然感觉像是一个未知的概念，不必担心。我将在本章的“Shell”部分稍后对此进行介绍。
让我们继续将以下文件夹添加到你的项目中。

模型
这将包含你所有的 Model 类。如果你记得第四章，这些是你的一些业务逻辑所在的地方。在你的 `Models` 文件夹中，你需要创建三个类。

BaseLayout.cs

这将作为你提供的布局选项的基类。在本书中，你将只构建固定布局板，但我想要打下一些基础，所以如果你感到冒险，你可以去构建替代布局选项，而无需重新结构应用程序。事实上，我很想知道你会把它带到哪里！

```
namespace WidgetBoard.Models;
public abstract class BaseLayout
{
}
```

FixedLayout.cs

这将表示我在上一节中提到的固定布局。你的固定布局将向应用程序用户提供选择一定数量的行和列的能力，然后在他们之间定位他们的组件。

```
namespace WidgetBoard.Models;
public class FixedLayout : BaseLayout
{
public int NumberOfColumns { get; init; }
public int NumberOfRows { get; init; }
}
```

Board.cs

你的最终模型表示整个板。

```
namespace WidgetBoard.Models;
public class Board
{
public string Name { get; init; }
public BaseLayout Layout { get; init; }
}
```

页面
这将包含你应用程序中的页面。我将页面和视图区分开来，因为它们在 .NET MAUI 中的行为不同。你可以将页面视为你正在看到的屏幕，而视图是一个较小的组件。页面可以包含多个视图。
让我们继续在 `Pages` 文件夹下创建以下文件。以下步骤显示了如何添加新页面。

*   右键单击 *Pages* 文件夹。

*   选择 **添加** ➤ **新建项。**

*   选择 **.NET MAUI** 选项卡。

*   选择 **.NET MAUI ContentPage (XAML)。**

*   点击 **添加。**

BoardDetailsPage
这是让你创建和编辑你的板的页面。目前，你不会触摸此文件的内容。请注意，你应该看到 `BoardDetailsPage.xaml`
和 `BoardDetailsPage.xaml.cs`
文件被创建。

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```
builder.Services.AddTransient();
```

FixedBoardPage
这是将你在上一页中创建的板渲染的页面。目前，你不会触摸此文件的内容。请注意，你应该看到 `FixedBoardPage.xaml`
和 `FixedBoardPage.xaml.cs`
文件被创建。

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```
builder.Services.AddTransient();
```

视图模型

这将包含你的 ViewModels，它们是页面和视图的后端。你在上一章中创建了此文件夹，但你需要添加一些类。以下步骤显示了如何添加新的页面。

*   右键单击 *ViewModels* 文件夹。

*   选择 **添加** ➤ **新建类。**

*   点击 **添加。**

AppShellViewModel

这作为为你工具创建的 `AppShell` 文件的视图模型。

```
namespace WidgetBoard.ViewModels;
public class AppShellViewModel : BaseViewModel
{
}
```

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```
builder.Services.AddTransient();
```

BoardDetailsPageViewModel

这作为你创建的 `BoardDetailsPage` 文件的视图模型。

```
namespace WidgetBoard.ViewModels;
public class BoardDetailsPageViewModel : BaseViewModel
{
}
```

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```
builder.Services.AddTransient();
```

FixedBoardPageViewModel

这作为你创建的 `FixedBoardPage` 文件的视图模型。

```
namespace WidgetBoard.ViewModels;
public class FixedBoardPageViewModel : BaseViewModel
{
}
```

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```
builder.Services.AddTransient();
```

你应该注意到了创建这些文件和将它们添加到 `MauiProgram.cs` 文件中的常见模式。这是为了让你能够充分利用框架提供的依赖注入，你已在第三章中学习过。

应用图标
每个应用程序都需要一个图标，对于许多人来说，这将是他们获得的第一个印象。幸运的是，如今设备屏幕允许更大的图标尺寸，因此可以包含更多细节。

与一般图像资源一样，每个平台都需要不同的尺寸和更多的组合。例如，iOS 期望以下内容：

*   五种不同尺寸的应用图标

*   三种不同尺寸的 Spotlight 功能

*   三种不同尺寸的通知

*   三种不同尺寸的设置



在 iOS 上，仅应用程序图标就需要多达 14 种不同的图像尺寸。请参阅 [`https://developer.apple.com/design/human-interface-guidelines/ios/icons-and-images/app-icon/`](https://developer.apple.com/design/human-interface-guidelines/ios/icons-and-images/app-icon/)。

.NET MAUI 会自动处理生成所有所需图像的过程。您只需提供一个 SVG 图像文件即可。由于 SVG 是基于矢量的，因此它们可以缩放到每个所需的尺寸。

### 添加自定义图标

图 5-1 展示了您将用于应用程序的图标。您可以从 [`https://github.com/bijington/introducing-dotnet-maui/tree/main/chapter05`](https://github.com/bijington/introducing-dotnet-maui/tree/main/chapter05) 复制您将使用的文件，并将它们放置在 `Resources/AppIcon` 文件夹中。您应该注意到它们替换了两个现有文件。

![](img/530210_1_En_5_Fig1_HTML.png)

该插图表示一个方形块，内部有 4 个小方块。其中两个方块没有颜色，而另外两个方块填充了不同的颜色。

**图 5-1**
您的应用程序图标

如果您查看项目文件的内容，您将看到以下条目：

```
This tells the tooling to use the file
`appicon.svg` and
convert it into all the required sizes for each platform when building.
Note you only want one `MauiIcon` in your
project file. If you have multiple, the first one will be used.
You do not need to replace the above entry as the file you should
have downloaded should have the name `appicon.svg`. If the
file name is different, either rename it or update the name in the
project file.
```

### 平台差异

值得注意的是，某些平台对应用程序图标应用不同的规则，并且可能提供相当不同的输出。

#### Android

由于不同的设备制造商及其对 Android 操作系统的独特版本，Android 上的应用程序图标可以有多种不同的形状。为了适应这一点，Google 引入了 *自适应图标*。这允许开发者在他们的图标中定义两个图层：

*   背景：这通常是单一颜色或一致的图案。

*   前景：这包括主要细节。

.NET MAUI 允许您使用 `IncludeFile` 和 `ForegroundFile` 属性在 `MauiIcon` 元素上支持自适应图标。您可以看到 `IncludeFile` 已经在您的项目中定义，它代表背景。您可以将要应用程序图标分成两部分，然后将细节提供给 `ForegroundFile`。请注意，这可以应用于所有平台，并且是我推荐的应用程序图标发布方式。

#### iOS 和 macOS

Apple 不允许应用程序图标有任何透明度。您可以选择确保您提供的是一个没有任何透明像素的图像，或者您可以使用 `MauiIcon` 元素的 `Color` 属性，该属性会用定义的颜色填充任何透明像素。

### 启动画面

启动画面是用户启动应用程序时首先看到的东西。它为开发者提供了一种在应用程序启动时向用户展示内容的方式。一旦所有内容都加载完成，启动画面将被隐藏，并将显示主页面。

与应用程序图标的管理方式类似，启动画面也在项目文件中有一个条目，并且可以根据 SVG 文件生成屏幕。实际上，您将使用相同的图像以节省精力。

```
Note that splash screens built in this manner must be static. You
can’t have any animations running to show progress.
The `Color`
property enables you to define a background color for the splash
screen.
```

### XAML

作为 .NET MAUI 开发者，您将多次听到 XAML 被提及，XAML 代表 *可扩展应用程序标记语言*。它是一种基于 XML 的语言，用于定义用户界面。它起源于 WPF 和 Silverlight，但 .NET MAUI 版本有其不同之处。

在构建应用程序时，您将遇到两种不同类型的 XAML 文件：

*   `ResourceDictionary`：这是一个包含资源且易于在整个应用程序中使用的单个文件。`Resources/Styles/Styles.xaml` 是一个很好的例子。`Styles.xaml` 文件是创建新的 .NET MAUI 应用程序时提供的默认样式集。如果您希望修改一些内置样式，这是一个非常好的地方。

*   基于视图的文件：这包含一个 `.xaml` 和 `.xaml.cs` 文件。它们使用 `partial` 类关键字配对在一起。

在处理第二种情况时，您必须确保在构造函数中调用 `InitializeComponent`；否则 XAML 将不会被正确解释，并且您会看到异常被抛出。

值得注意的是，XAML 并不提供像 C# 那样丰富的功能集，因此几乎总是有一个 `xaml.cs` 文件与 XAML 文件一起使用。此 C# 文件提供了在 XAML 无法使用时使用 C# 语言丰富功能集的能力。例如，处理按钮交互事件必须在 C# 代码文件中完成。

### 解析 XAML 文件

在本章的先决条件部分，您创建了 `BoardDetailsPage.xaml` 文件。现在您将修改它并添加一些有意义的內容，以便开始看到您的应用程序成型。此文件中应看到的代码如下所示。

如果您将其分解为小块，您不仅可以开始理解构成您应用程序 UI 的内容，还可以了解 XAML 如何表示它的一些基础知识。

根元素是一个 `ContentPage`。如您所见，.NET MAUI 中的典型视图要么是 `ContentPage`，要么是 `ContentView`。顾名思义，它是一个展示其内容的页面，并且这将是一个单视图作为其内容。

如前所述，XAML 是一种基于 XML 的语言，并且理解 XAML 的以下关键部分非常重要：

1.  属性通过元素上的属性设置，因此

```

is effectively the same as writing

1.  XAML 在文件结构中表示视觉层次结构。您可以推断出 `ContentPage` 有一个 `VerticalStackLayout` 的子元素，并且它有一个 `Label` 的子元素。这特别有帮助。复杂的 XAML 文件将导致复杂的视觉树，并且您应尽可能避免这种情况。

2.  `xmlns`
    标签类似于 C# 中的 `using` 语句。这允许您引用可能不自带的功能。例如，您可以添加 ```，它相当于在 C# 文件中添加 `using WidgetBoard.Views;`。这允许您引用代码库中的视图。

```
new Label
{
Text ="Welcome to .NET MAUI!"
};
```

您的 `ContentPage` 在 XAML 中的內容是一个 `VerticalStackLayout`。我将在本章稍后简要介绍布局，但作为简要概述，它们允许您有多个子视图作为内容，因此为创建您的 UI 打开了可能性。值得注意的是，`ContentPage` 只能有一个子元素，这使得布局在构建用户界面时非常重要。

现在，在了解了 XAML 的一些关键概念之后，让我们继续构建应用程序的第一个页面。



### 创建你的第一个 XAML 页面

我总是喜欢明确工作目标，所以让我们先定义页面需要实现的功能。它需要完成以下任务：

*   允许用户创建新看板。

*   适应多种屏幕尺寸。

*   允许用户为看板命名。

*   允许用户选择布局类型。

*   应用所选特定布局类型的任何有效属性。

现在你已经知道需要实现什么，让我们开始动手吧。你需要删除页面的现有内容，并用一个 `Border` 替换它们。
`Border` 与 `ContentView` 类似，它只能有一个子元素，但它提供了一些额外的属性，可以让你创建美观的用户界面。特别是，你需要关注 `StrokeShape` 和 `Stroke` 属性。
你可能注意到，你实际上并没有在 XAML 中设置这些属性，这是正确的！原因主要有两个：

*   你在 `Resources/Styles/Styles.xaml` 文件中定义了合适的默认值，该文件是为你创建的。请注意，如果你想覆盖这些默认值，完全可以。我将在本章后面的“样式”部分稍作介绍。

*   好的实践是只定义你需要提供的属性，基本上是任何与默认值不同的属性。虽然 XAML 编译器在编译时生成 UI 方面做得相当不错，但有些部分可能仍在运行时解释，这会影响性能。

你正在设置的属性中，最重要的是 `HorizontalOptions` 和 `VerticalOptions`。它们允许你定义视图在父元素中的显示位置。默认情况下，视图会 `Fill` 父元素的内容，但你打算让它浮动在 `Center` 中。主要原因是无论它在什么屏幕尺寸上运行，它都会保持在原地。当然，处理不同屏幕尺寸有更深入的方法，你将在接下来的章节中探索它们。

虽然你还有更多内容要添加到这个 XAML 文件中，但你将在以下主题的上下文中进行。你的下一步是添加多个子视图。为此，你需要选择一个合适的布局。

## 布局

.NET MAUI 为你提供了一套预构建的布局类，允许你在应用程序中组合和排列视图。本节的目的是探索每个布局控件及其在应用程序中的可能用途。我强烈建议你尝试每个布局，看看哪个最适合每个特定的用例，并始终记住保持可视化树尽可能简单。

### AbsoluteLayout

顾名思义，`AbsoluteLayout` 允许其子元素使用绝对值进行定位。子元素的 x、y、宽度和高度通过 `LayoutBounds` 附加属性控制。这意味着你使用如下方式：`<AbsoluteLayout>`

图 5-2 展示了如何在 `AbsoluteLayout` 内定位控件。

![](img/530210_1_En_5_Fig2_HTML.png)

一个插图表示一个矩形形状，标示其高度和宽度。

图 5-2

绝对布局概述

还有一个选项可以定义与 `AbsoluteLayout` 本身成比例的布局边界。你可以通过 `AbsoluteLayout.LayoutFlags` 附加属性控制这一点。

这将导致 `Label` 被定位在 0,0，但宽度将是 `AbsoluteLayout` 的 50%，高度将是 20%。这为定义可以随着设备尺寸增加而扩展的用户界面提供了很大的灵活性。

`LayoutFlags` 选项为你提供了很大的灵活性。你可以选择哪些部分 của `LayoutBounds` 是绝对应用，哪些是成比例应用。以下是 `LayoutFlags` 的可能值及其影响：

| 值 | 描述 |
|---|---|
| `None` | 所有值都是绝对值。 |
| `XProportional` | `X` 属性相对于 `AbsoluteLayout` 尺寸成比例。 |
| `YProportional` | `Y` 属性相对于 `AbsoluteLayout` 尺寸成比例。 |
| `WidthProportional` | `Width` 属性相对于 `AbsoluteLayout` 尺寸成比例。 |
| `HeightProportional` | `Height` 属性相对于 `AbsoluteLayout` 尺寸成比例。 |
| `PositionProportional` | `X` 和 `Y` 属性相对于 `AbsoluteLayout` 尺寸成比例。 |
| `SizeProportional` | `Width` 和 `Height` 属性相对于 `AbsoluteLayout` 尺寸成比例。 |
| `All` | 所有属性相对于 `AbsoluteLayout` 尺寸成比例。 |

`AbsoluteLayout` 在正确场景下可以是一个非常强大的布局。对于你的场景，它提供了比你实际需要的更复杂的复杂性。

### FlexLayout

`FlexLayout` 提供了大量的属性来配置其子元素的定位。如果你想让控件换行，这是你要使用的控件！使用 `FlexLayout` 的一个好例子是媒体库。

图 5-3 展示了如何在 `FlexLayout` 内定位控件。

![](img/530210_1_En_5_Fig3_HTML.png)

一个插图表示 4 个方形块。3 个块排成一行，而 1 个在底部。

图 5-3

FlexLayout 概述

以上布局可以通过以下代码示例实现：

每个你正在使用的属性都允许你在渲染过程中自定义每个项目的定位，以及如果应用程序被调整大小，它们将如何在应用程序中移动。有关配置 `FlexLayout` 的可能方法的更多信息，请阅读 Microsoft 文档 [`https://learn.microsoft.com/dotnet/maui/user-interface/layouts/flexlayout`](https://learn.microsoft.com/dotnet/maui/user-interface/layouts/flexlayout)。

你的 `BoardDetailsPage` 只需要垂直定位控件，因此 `FlexLayout` 对于此目的来说过于复杂。



### 网格

我喜欢网格。它们通常是我的首选布局选项，主要是因为
我已经习惯了思考如何布置控件，而且它们往往能让你保持视觉树深度较浅。
布局基本上是通过允许你定义一组行和列，然后定义哪个控件应该显示在哪个行列组合中。

图 5-4 展示了
控件如何在 `Grid` 内部定位。

![](img/530210_1_En_5_Fig4_HTML.jpg)

一个插图表示 4 个不同大小和方向的矩形块。这些块位于虚线网格内。

图 5-4

网格布局概述

`Grid` 内的控件允许它们
相互叠加，这可以在需要显示/隐藏控件时为开发者工具箱提供额外工具。`Grid` 中的控件通过首先定义 `ColumnDefinitions` 和
`RowDefinitions` 来排列。
让我们看看如何使用 `Grid` 创建上述布局。

你可以看到你使用了多种不同的选项来创建列：

*   `250`:
    这是一个宽度为 250 的固定宽度

*   `Auto:`
    这意味着列的宽度将根据其内容增长。建议谨慎使用此选项，因为它会导致 Grid 控件必须测量其子元素并强制重新渲染自身和其它子元素

*   `*`: 这
    是按比例分配的，并将导致剩余空间被分配出去。在这个示例中，两列使用了 * 符号。这导致这两列分别被分配了 1/3 和 2/3 的剩余宽度。这是因为 * 实际上被视为 1*。

在你的场景中，你需要多个控件的组。为此，我认为网格会使事情稍微复杂一些。

### 水平堆叠布局

这个名字真的揭示了它的功能。它将子元素水平排列。`HorizontalStackLayout`
不负责向其子元素提供尺寸信息，因此子元素负责计算自己的尺寸。

图 5-5 展示了
控件如何在 `HorizontalStackLayout` 内部定位。

![](img/530210_1_En_5_Fig5_HTML.jpg)

一个插图表示 3 个矩形列并排排列。

图 5-5

水平堆叠布局概述

上述布局可以通过以下代码示例实现：

你希望垂直排列你的控件，所以你可以猜到接下来会发生什么，尽管你实际上会使用一个来分组一些你的内部控件。

### 垂直堆叠布局

这个名字真的揭示了它的功能。它将子元素垂直排列。`VerticalStackLayout`
遵循与 `HorizontalStackLayout` 相同的尺寸规则，因此子元素负责计算自己的尺寸。

就这样：一个垂直排列其子元素的东西，这正好是你需要的！

图 5-6 展示了
控件如何在 `VerticalStackLayout` 内部定位。

![](img/530210_1_En_5_Fig6_HTML.jpg)

一个插图表示 3 个矩形块垂直排列成一列。

图 5-6

垂直堆叠布局概述

上述布局可以通过以下代码示例实现：

让我们继续创建它。在之前添加的 `Border` 内，将以下内容添加到你的 `BoardDetailsPage.xaml`
文件中。

```

 -->

```

是的，我知道！我之前提到了保持视觉树简单，而这里你嵌套了相当多的布局。我发现通常需要应用一定程度的实用主义。这个页面在屏幕上渲染的内容方面仍然相对简单，所以我将认为它是可以接受的。如果你要重复这个布局多次，你需要稍微严格一些，并找到最佳布局方式。通常你会发现，在定义某物以提供最佳性能与使其作为开发者更容易维护之间，往往需要权衡。

所以你现在已经构建了你的 UI，但你会注意到它除了允许用户在输入字段中输入之外什么也不做。你需要将视图绑定到你的视图模型。

这严格来说不是布局的一部分，但值得注意你如何将 `Keyboard` 属性应用于
你的 `Entry`
控件。这允许你通知操作系统显示哪个软键盘，从而限制用户可以输入的数据类型。请注意，这仅适用于移动应用程序。

## 数据绑定

基于 UI 的应用程序，如其名称所示，涉及向用户展示界面。这个 UI 很少是静态的，因此需要更新，驱动应用程序更新，或者两者兼有。这个过程通常是事件驱动的，因为这一边的同步双方都需要在另一方发生变化时得到通知。.NET MAUI 通过称为 *数据绑定* 的概念将此过程封装起来。数据绑定提供了将两个对象中的属性链接起来的能力，以便一个属性的变化会自动更新到另一个属性。

### 绑定

你最常创建的绑定类型是源的一个值和目标的一个值之间的绑定。目标是可绑定属性的拥有者。我使用 *目标* 和 *源*
这两个术语，因为你不必仅绑定视图和视图模型。在某些情况下，你可能希望将一个控件绑定到另一个控件。

在你跳入创建第一个绑定之前，你需要首先创建一个可绑定的东西。打开你的 `BoardDetailsPageViewModel`
类，这是你的视图的视图模型，并添加以下内容：

```
private string boardName;
public string BoardName
{
get => boardName;
set => SetProperty(ref boardName, value);
}
```

值得注意的是，一个 `Binding` 必须针对属性（例如，上面代码中的 `BoardName` 定义）创建。绑定到字段（例如，`boardName`）将不起作用。



#### 绑定上下文

最后也是关键的一步是设置页面的 `BindingContext` 为这个视图模型。在第四章 4 中，你通过直接在 XAML 中设置它来完成这一操作，但由于你已经将视图模型注册到了依赖注入层，你可以充分利用这一点，让它为你创建视图模型及其所有依赖项。打开你的 `BoardDetailsPage.xaml.cs` 文件，并将构造函数修改为

```
public BoardDetailsPage(BoardDetailsPageViewModel boardDetailsPageViewModel)
{
InitializeComponent();
BindingContext = boardDetailsPageViewModel;
}
```

上述代码允许你依赖 .NET MAUI 和 Shell 提供的构造函数注入功能。

设置 `BindingContext` 属性的行为意味着页面/视图中创建的任何绑定以及任何子视图的绑定默认情况下都将针对此 `BindingContext`。

现在如果你跳转到 `BoardDetailsPage.xaml` 文件，你可以将绑定应用到你的新 `BoardName` 属性上。你想要修改你添加的第一个 Entry，使其看起来像

```
This is a relatively small change and will look like the bindings you
created back in Chapter 4 when exploring the MVVM pattern.
There isn’t much detail to this but there is a fair amount of implicit
behavior that I feel I must highlight. Let’s cover what it tells you
first and then what it doesn’t.
You are creating a binding between the `BoardName` property (which exists
on your `BoardDetailsPageViewModel`)
and the `Text`
property on the `Entry` control.
Now on to what this code doesn’t tell you。

路径

绑定也可以写成

```
Text="{Binding Path=BoardName}"
```

绑定的 `Path`
元素如果未显式提供，则会被隐含，但仅作为绑定定义的第一部分。我为什么要告诉你这一点？有时你需要提供 `Path=` 部分。

模式

我提到过绑定会同步两个属性。当你创建绑定时，你可以定义更新流动的方向。在你的示例中，你没有提供，因此依赖于你要绑定的可绑定属性的默认 `Mode`。在这种情况下，它是 `Entry` 的 `Text` 属性，其默认绑定模式为 `TwoWay`。我强烈建议你确保在创建绑定时了解这些默认值和你的预期。选择正确的 `Mode` 还可以提高性能。例如，`OneTime` 绑定模式意味着不需要监控任何更新。在你的场景中，你目前不需要允许视图模型更新 `Entry Text` 属性；但是随着你的进展，这个页面也将允许编辑看板，因此你暂时保留它。如果你不需要编辑，理论上你可以修改你的绑定，使其为 `Text="{Binding Path=BoardName, Mode=OneWay}"`。

绑定模式有多种变体：

*   **默认**：正如其名所示，它使用目标属性的默认值。

*   **双向**：它允许更新在源和目标之间双向流动。一个典型的例子是绑定到 `Entry` 的 `Text` 属性，你希望同时接收用户输入并更新 UI，例如你刚刚添加的 `Entry` 及其 `Text` 属性为 `Text="{Binding Path=BoardName}"` 的场景。

*   **单向**：它允许更新从源流向目标。这个例子是你的 ClockWidget，你只希望更新从你的源流向你的目标。

*   **单向到源**：它允许更新从目标流向源。这个例子是将 `ListView` 的 `SelectedItem` 属性绑定到你的视图模型中的值。

*   **一次性**：它仅在绑定上下文更改时更新目标一次。

源

如前所述，绑定不必针对代码中定义的内容创建（例如，视图模型上的属性）。实际上，它可以针对另一个控件创建。如果你回顾为这个页面创建的 XAML，你会注意到你给其中一个 `RadioButton` 起了一个名为 `FixedRadioButton` 的名字。这实际上为你设置了这一刻：你现在可以将你最深层的 `VerticalStackLayout` 的可见性绑定到这个 `RadioButton` 的值。

如果你只是想允许用户在 UI 中可选地打开一个设置，你可以使用 `Switch` 控件。我选择了 `RadioButton`，因为这将与你本章末尾的附加作业非常契合。

```
绑定很快就会变得复杂起来，这是一个很好的例子，但如果你将其分解，它就会变得更容易理解。你正在将你的 `VerticalStackLayout` 的 `IsVisible` 属性绑定到来自源的 `IsChecked` 属性，该源是一个对名为 `FixedRadioButton` 的 RadioButton 的**引用**。**

应用剩余的绑定
让我们将剩余的绑定应用到你的页面和视图模型上，以便所有字段现在都更新你的视图模型。

在你的 `BoardDetailsPageViewModel`
类中，你需要添加用于绑定的支撑字段和属性

```
private bool isFixed = true;
private int numberOfColumns = 3;
private int numberOfRows = 2;
public bool IsFixed
{
get => isFixed;
set => SetProperty(ref isFixed, value);
}
public int NumberOfColumns
{
get => numberOfColumns;
set => SetProperty(ref numberOfColumns, value);
}
public int NumberOfRows
{
get => numberOfRows;
set => SetProperty(ref numberOfRows, value);
}
```

然后在你的 `BoardDetailsPage.xaml`
文件中，你需要用以下粗体部分绑定到这些新属性。

将第一个 `RadioButton` 修改为

```

然后修改 `RadioButton` 之后的 `Entry` 为

```

最后修改那个 `Entry` 之后的 `Entry` 为

```

多绑定

有时你可能希望将多个源属性绑定到视图中的单个目标属性。让我们稍微绕个弯，重新设计你的 `ClockWidgetViewModel`，让它有两个属性：一个用于日期，一个用于时间。你应该得到以下代码（**粗体**高亮了新部分）：

```
namespace WidgetBoard.ViewModels;
public class ClockWidgetViewModel : ViewModelBase
{
private readonly Scheduler scheduler = new();
private DateOnly date;
private TimeOnly time;
public ClockWidgetViewModel()
{
SetTime(DateTime.Now);
}
public DateOnly Date
{
get => date;
set => SetProperty(ref date, value);
}
public TimeOnly Time
{
get => time;
set => SetProperty(ref time, value);
}
private void SetTime(DateTime dateTime)
{
Date = DateOnly.FromDateTime(dateTime);
Time = TimeOnly.FromDateTime(dateTime);
scheduler.ScheduleAction(
TimeSpan.FromSeconds(1),
() =>
{
SetTime(DateTime.Now);
});
}
}
```

视图模型中的更改实际上为你打开了许多可能性。你可以

*   添加单独的 `Label` 来在不同的位置渲染信息。

*   使用 `MultiBinding` 并在单个 `Label` 中渲染这两部分信息。

你将使用后一种方法。打开你的 `ClockWidgetView.xaml`
文件并做出你看到的**粗体**更改。

下面是你在这里所做的事情，你

*   删除了 `Text="{Binding Time}"`
    行

*   将上述功能移入 `MultiBinding` 部分

你应该注意到与单绑定方法略有不同的语法。事实上，你可以以类似的方式编写单个绑定，例如



然而，我确信您能理解原始的 `Text="{Binding Time}"`
表达式要简洁得多，也更容易阅读。您在“绑定”部分中涵盖的每个属性都适用于 `MultiBinding` 下的每个 `Binding` 元素。
您必须在 `MultiBinding` 中提供 `StringFormat` 或 `Converter`，否则将抛出异常。这样做的原因是允许将多个值映射到目标上的单个值。
命令
通常，您需要让应用程序响应用户交互。这可以通过点击按钮或从列表中选择某项来完成。这种交互记录在您的视图中，但您通常需要将处理此交互的逻辑在视图模型中执行。这体现在 `Command` 和可选的关联 `CommandParameter` 属性中。`Command` 属性本身可以从视图绑定到视图模型，允许视图模型不仅处理交互，还可以确定是否从一开始就能执行交互。您已经在 `BoardDetailsPage.xaml`
文件中添加了一个 `Button`，但没有将其连接起来，让我们现在就来做这个操作！

您只需要修改您的按钮，**更改如下**：

```
Based on the binding content that you have explored, you can 说
这个 `Button`s
`Command`
属性现在绑定到了您视图模型中的一个名为 `SaveCommand` 的属性。您还没有实际创建这个属性。如果您在想如果工具能知道这一点并报告给我，那该多好，那么下一节的内容正是为您准备的。“编译后的绑定”将向您展示如何告知工具如何报告它。首先，请打开您的 `BoardDetailsPageViewModel.cs`
文件并添加您的命令实现。

您的实现包含多个部分。

1.  您定义属性本身：

```
public Command SaveCommand { get; }
```

通常，您将命令定义为一个只读属性，因为您很少希望它发生变化。您可能会遇到使用 `ICommand` 接口而不是 `Command` 类来定义命令的情况。您使用后者的原因是，这样您就可以使用特定的方法（见第 3 部分）来更新您的视图。

1.  您定义当命令被执行时会执行什么操作（基本上在当前场景中，当 `Button` 被点击时）。

```
    public BoardDetailsPageViewModel()
    {
    SaveCommand = new Command(
    () => Save(),
    () => !string.IsNullOrWhiteSpace(BoardName));
    }
    private void Save()
    {
    var board = new Board
    {
    Name = BoardName,
    Layout = new FixedLayout
    {
    NumberOfColumns = NumberOfColumns,
    NumberOfRows = NumberOfRows
    }
    };
    }
    ```

`Command`
类接受两个参数。第一个是当命令被执行时要执行的操作，第二个是可选的，用于定义命令是否可以执行。一个很好的用例是如果您希望确保用户已输入所有必需的信息。在您的场景中，您将确保用户为板输入了名称。

2.  您通知视图当命令是否可以执行的状态发生变化时。要明确，您不必知道状态是否已更改；您只需通知视图它应该重新查询状态。这就是 `Command` 类及其 `ChangeCanExecute`
方法的作用所在。为此，您需要将您的 `BoardName` 属性调整为以下内容：

```
    public string BoardName
    {
    get => boardName;
    set
    {
    SetProperty(ref boardName, value);
    SaveCommand.ChangeCanExecute();
    }
    }
    ```

此更改意味着每当 `BoardName` 属性发生变化（并且这将通过从视图进行的绑定来完成），绑定到 `SaveCommand` 的 `Button` 将重新查询以检查命令是否可以执行。如果可以，`Button` 将被启用，用户可以与之交互；如果不行，它将被禁用。

编译后的绑定
编译后的绑定是一个很棒的功能，在几乎所有情况下都应该启用它！它们可以通过帮助编译器知道绑定将被设置为什么来加速应用程序，并减少所需的反射量。反射对性能非常不利，因此尽可能避免使用它。绑定默认会使用一定量的反射来处理源和目标之间的值变化。正如刚才讨论的，编译后的绑定有助于减少这种反射，所以让我们学习如何启用它们。

编译后的绑定还提供设计时验证。如果您将绑定设置到视图模型上不存在的属性上（想象一下您输入了错误，而我经常这样做！），如果没有编译后的绑定，应用程序仍然可以构建，但您的绑定将不会做任何事情。使用编译后的绑定，应用程序将无法构建，并且工具将报告您输入错误的属性不存在。

```
现在，您已经设置了 `BoardDetailsPage` 以允许用户输入，甚至在保存按钮交互时执行操作，您需要构建应用程序的结构，以便您可以看到这一切发生。

Shell
Shell 在 .NET MAUI 中使您能够定义应用程序的布局方式，不是通过实际视觉效果，而是通过定义诸如是否希望以标签形式查看页面或一次只查看一个页面等事项。它还使您能够定义飞出菜单，即应用程序中的侧边菜单。您可以选择让它始终可见或切换它以滑入/滑出，并且这也可以根据您正在运行的设备类型而有所不同。通常，桌面有更多的视觉空间，因此您可能希望保持飞出菜单始终打开。

对于您的应用程序，您将使用飞出菜单来允许您定义多个可以配置和加载的板。我非常喜欢有一个板用于工作时，然后在工作于侧边项目或甚至用于游戏时切换到其他东西的想法。为了不必回到这个区域并更改一些内容，您将直接进入更深入的选择和功能丰富的结果。不过，不用担心；随着您发现每个新概念，您将深入了解其内容以及为什么使用它，然后将该概念应用到您的应用程序中。

ShellContent

如果您查看您的 `AppShell.xaml` 文件，您应该会发现里面几乎没有什么内容。目前它有以下一行：

```

此代码将应用程序的主要内容设置为 `MainPage` 的一个实例。实际上，您需要删除这一行并用以下内容替换它：

```
There isn’t too much difference here but you should explore what it
means.
您的应用程序的主要内容现在将是您最近创建的 `BoardDetailsPage` 的一个实例。您不再需要 `Title` 或 `Route` 选项，因为您将用不同的方式控制它们。`Title`
属性将根据显示的页面进行设置，您将在后面稍后了解这一点。`Route`
属性您将在下一节“导航”中控制。最后，您需要在文件顶部添加 `。 ### 导航

我个人喜欢简化我编写的代码，只要它能继续使其易于阅读。考虑到这一点，我想建议您改进对您的页面及其视图模型的注册。

#### 注册页面以进行导航

因此，我建议您在您的 `MauiProgram.cs` 文件中创建一个新的方法。



```
private static IServiceCollection AddPage(
IServiceCollection services,
string route)
where TPage : Page
where TViewModel : BaseViewModel
{
services
.AddTransient(typeof(TPage))
.AddTransient(typeof(TViewModel));
Routing.RegisterRoute(route, typeof(TPage));
return services;
}
```

注意 `Routing.RegisterRoute``(route, typeof(TView));` 这一行。这是本主题中导航的一个非常重要的部分。它的意思是当你告诉 Shell 导航到特定路由时，它会创建你传递的 `TPage` 类型的实例并导航到它。当然，因为你已经将这些类型注册到了依赖注入层，这意味着任何定义为构造函数参数的依赖项都会被创建并为你传递。

那么，这意味着你不必编写

```
services.AddTransient()
services.AddTransient()
Routing.RegisterRoute(route, typeof(TPage));
```

现在你可以编写

```
AddPage(builder.Services, "boarddetails");
```

并且现在你定义了这个 `route`。所以让我们去删除你的旧注册并替换为

```
AddPage(builder.Services, "boarddetails");
AddPage(builder.Services, "fixedboard");
```

我还建议在你的代码库中的某个地方将路由定义为常量字符串，以避免在想要导航到它们时出现拼写错误。

这意味着你可以为每一页和视图模型对节省一行代码，以及注册导航路由的代码。

现在你已经注册了你的页面，让我们来看看你实际上如何执行导航。

#### 执行导航

指定导航路由的方法有多种，但它们都使用 `Shell.Current.GoToAsync`
方法。

所以，例如，你可以使用以下方式导航到你的 `FixedBoardPage`：

```
await Shell.Current.GoToAsync(“fixedboard”);
```

这将导致创建一个 `FixedBoardPage` 并将其推送到导航栈上。这正是你需要在 `BoardDetailsPagesViewModel`
类中 `SaveCommand` 执行结束时的行为。

#### 向后导航

你也可以通过向后导航来弹出页面出导航栈。这可以通过以下方式实现：

```
await Shell.Current.GoToAsync("..");
```

其中 .. 组件告诉 Shell 它需要向后导航。事实上，向后和向前导航可以一起进行：

```
await Shell.Current.GoToAsync("../board");
```

#### 导航时传递数据

在创建你的板并导航到将渲染板的页面时，你需要做的一件关键事情是跨页面传递上下文，以便它知道要渲染什么。发送和接收数据的方法有多种。

让我们从发送开始。

*   你可以通过查询字符串本身传递基本数据，例如

```
await Shell.Current.GoToAsync("fixedboard?boardid=1234");
```

通过提供 `boardid`，你将责任放在了接收页面的（或页面视图模型）身上，让它使用指定的 ID 来检索正确的板。

*   更复杂的数据可以作为 `IDictionary<string, object>` 参数传递给 `GoToAsync` 方法，例如

```
await Shell.Current.GoToAsync(
"fixedboard",
new Dictionary
{
{ "Board", board}
});
```

你也可以发送像上面这样的复杂对象，这意味着原始页面（或页面视图模型）负责检索或构建板，并将整个内容发送给接收页面。

然后，为了接收数据，你可以实现 .NET MAUI 提供的 `IQueryAttributable`
接口。Shell 会调用这个接口在你导航到的页面上，或者如果 `BindingContext`（你的视图模型）实现了该接口，它会在那里调用它。将这个添加到你的 `FixedBoardPageViewModel`
类中，因为你将要处理数据。你将选择复杂对象选项，因为你已经在你的 `AppShellViewModel`
类中加载了 Board。

```
public void ApplyQueryAttributes(IDictionary query)
{
var board = query["Board"] as Board;
}
```

你目前不会对这个数据做任何操作，但它已经准备好在下一章开始构建你的板布局视图时使用。目前，你将继续以 Shell 为主题，并定义你的飞出菜单。

你还需要让你的 `FixedBoardPageViewModel`
实现 `IQueryAttributable`
接口。将类定义从

```
public class FixedBoardPageViewModel : BaseViewModel
```

更改为以下（**粗体**中的更改）：

```
public class FixedBoardPageViewModel : BaseViewModel, IQueryAttributable
```

### 飞出菜单

飞出菜单是 Shell 应用程序的一个菜单，可以通过图标访问或通过从屏幕侧面滑动访问。飞出菜单可以包含可选的标题、飞出项、可选的菜单项和可选的页脚。

对于你的应用程序，你将提供一个基本的标题，然后主要内容将是一个动态列表，列出用户创建的所有板。这意味着你将不得不覆盖主要内容，但幸运的是 Shell 使这项任务变得很容易。

在处理新的 XAML 文件时，我喜欢做的第一件事是启用编译绑定，我之前已经介绍过。如果你还记得，这是通过指定 `x:DataType` 属性来告诉编译器你的视图将绑定到的类型。现在就来做这个（**粗体**）：

这有助于你在构建视图时看到视图模型中不存在的内容。当然，如果你更喜欢先构建视图模型，这也很有帮助。

最后，你需要在文件的顶部添加 `。`


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


````` #### FlyoutHeader
    `FlyoutHeader` 可以被赋予任何控件或布局，因此您可以构建一个外观非常出色的标题选项。对于您的应用程序，您只需添加一个标题标签（Label）。

    在您的 `ShellContent` 元素下方，您需要添加以下内容：

    希望以上内容不言自明，但为了涵盖我尚未提及的部分，您可以在标签（Label）中指定不同的布局信息，以便使文本居中。通常建议您使用 `HorizontrolOptions` 属性而不是 `HorizontalTextAlignment` 属性；但是，如果您在此处尝试这样做，您会发现它不会使 `Label` 居中。

    现在，让我们添加菜单的主要部分。

    #### FlyoutContent
    首先，如果您想在菜单中使用一组静态项目，您可以简单地将 `FlyoutItems` 添加到内容中。当您有一组固定的页面（如设置、主页等）时，这很有效。您将显示用户创建的看板，因此您需要一些动态的内容。为此，您需要提供 `FlyoutContent`。更重要的是，这是您首次接触 `CollectionView` 控件。

    `CollectionView` 允许您定义项目的外观，然后为绑定到它的集合中的每个项目重复该外观。此外，`CollectionView` 还允许用户选择集合中的项目，并且您可以定义在选择发生时将执行的行为。让我们将以下内容添加到您的 Shell 中：

    您还需要将 ` 添加到文件顶部。` ```` 您的 `FlyoutContent` 将显示一个 `Label`，该 `Label` 设置为视图模型中 `Boards` 集合中每个 `Board` 实例的 `Name`。此外，当用户选择此集合中的某个 `Label` 时，视图模型上的 `CurrentBoard` 属性将被更新。

    如果您已添加了我讨论的所有部分，您可能会注意到工具报告您尚未添加视图模型中要绑定的任何属性。让我们跳转到您的 `AppShellViewModel.cs` 文件并添加以下内容

    #### 看板集合

    ``` public ObservableCollection Boards { get; } = new ObservableCollection(); ```

    `ObservableCollection` 是一种特殊类型的集合，它实现了 `INotifyCollectionChanged`。这意味着任何绑定到它的内容都将监视集合的更改并更新其在屏幕上的内容。

    此外，现在您将向此 Boards 集合中添加一个固定条目，以便能够与之交互。稍后您将保存到数据库并从数据库加载。

    ``` public AppShellViewModel() { Boards.Add( new Board { Name = "My first board", Layout = new FixedLayout { NumberOfColumns = 3, NumberOfRows = 2 } }); } ```

    #### 选中的看板

    您将 `CollectionView` 中的 `SelectedItem` 属性绑定到您的 `CurrentBoard` 属性。当您的属性更改时，您可以导航到选中的看板。

    ``` private Board currentBoard; public Board CurrentBoard { get => currentBoard; set { if (SetProperty(ref currentBoard, value)) { BoardSelected(value); } } } ```

    您可能还记得我在第 4 章中讨论过 `SetProperty` 返回 `Boolean` 值的潜在价值。您终于找到了它的用途！您只希望在 `CurrentBoard` 属性确实发生更改时才处理看板选择更改。

    #### 导航到选中的看板

    继前面的“导航”部分之后，您将导航到您的 `FixedBoardPage` 配置的路由“fixedboard”。您还将传入选中的看板，以便它可以在屏幕上显示。

    ``` private async void BoardSelected(Board board) { await Shell.Current.GoToAsync( "fixedboard", new Dictionary { { "Board", board} }); } ```

    在您的绑定生效之前，您需要进行一些进一步的更改。

    #### 设置 AppShell 的 BindingContext

    让我们更改 `AppShell.xaml.cs` 文件的构造函数以设置 `BindingContext`。

    ``` public AppShell(AppShellViewModel appShellViewModel) { InitializeComponent(); BindingContext = appShellViewModel; } ```

    您应该记得您在 `MauiProgram.cs` 文件中将 `AppShellViewModel` 添加为瞬态服务，这意味着当您的 `AppShell` 类被创建时，您将获得一个新实例。

    #### 向 MAUI 应用构建器注册 AppShell

    让我们在您的 `MauiProgram.cs` 文件中注册 `AppShell`。

    ``` builder.Services.AddTransient(); ```

    #### 解析 AppShell 而不是创建它

    将 `App.xaml.cs` 文件中的构造函数更改为以下内容：

    ``` public App(AppShell appShell) { InitializeComponent(); MainPage = appShell; } ```

    以上所有更改都允许您像使用任何其他页面一样使用 `AppShell`，而无需手动创建实例。

    ### 标签页

    值得注意的是，Shell 提供的功能超出了您构建此应用程序实际所需的功能。

    Shell 允许您在应用程序中设计标签栏。您可以拥有底部、顶部或两者兼有，以便灵活地布局内容。您还可以控制每个标签页内的样式和导航。

    我不会介绍标签页，但我强烈建议您查看 Microsoft 提供的文档：[`https://learn.microsoft.com/dotnet/maui/fundamentals/shell/tabs`](https://learn.microsoft.com/dotnet/maui/fundamentals/shell/tabs)。

    ### 搜索

    搜索是 Shell 提供的另一个有用功能，但同样，这不是您在此应用程序中需要的功能。Shell 允许您创建自己的 `SearchHandler`，这意味着您可以定义如何将结果与自动提供的搜索框中输入的值匹配。您甚至可以定义搜索结果的布局以及选择搜索结果中的项目时的行为。

    我不会介绍搜索，但我强烈建议您查看 Microsoft 提供的文档：[`https://learn.microsoft.com/dotnet/maui/fundamentals/shell/search`](https://learn.microsoft.com/dotnet/maui/fundamentals/shell/search)。

    ## 运行您的应用程序

    如果您运行该应用程序，您将看到首先呈现给您的是创建新看板的屏幕。您可以输入详细信息并按保存。

    图 5-7 显示了您的应用程序首次加载时的外观。

    ![](img/530210_1_En_5_Fig7_HTML.png)

    小部件看板应用程序的屏幕截图显示中心有一个表单，用于输入名称、布局、行数和列数。有一个按钮用于保存详细信息。

    图 5-7 应用程序主页

    或者，您可以从左侧滑出菜单。图 5-8 显示了应用程序中的飞出菜单。

    ![](img/530210_1_En_5_Fig8_HTML.png)

    小部件看板应用程序的屏幕截图显示在标题“我的第一个看板”下有一个表单。它提供了输入名称、布局、行数和列数的空间。有一个按钮用于保存详细信息。

    图 5-8 应用程序飞出菜单

    通过选择看板或按保存，您将被导航到您的 `FixedBoardPage`。图 5-9 显示了您的 `FixedBoardPage` 显示默认内容。这是因为您尚未连接您正在接收的看板对象，但这证明了您的导航和 Shell 设置正在工作。

    ![](img/530210_1_En_5_Fig9_HTML.png)

    小部件看板应用程序的屏幕截图显示了一个标题为“固定看板页面”的页面。底部有一段文字写着“欢迎使用 dot net M A U I”。

    图 5-9 导航后的固定看板页面

    ## 总结

    在本章中，您

    *   为您的应用程序创建并应用了一个图标
    *   添加了一些占位页面和视图模型
    *   用一些 UI 填充了您的第一个页面，并设置了到视图模型的绑定
    *   介绍了数据绑定及其多种用途
    *   了解了 XAML
    *   了解了可用于分组其他控件的可能布局
    *   了解了 Shell 并将其应用于构建您的应用程序结构
    *   应用了 Shell 导航，使您能够导航到下一页和下一章
    *   使用本章学到的所有知识构建了您的飞出菜单

    在下一章中，您将

    *   创建您自己的布局。
    *   在添加可绑定属性时使用各种选项。
    *   从您的布局提供命令支持。
    *   在您的应用程序中使用您的布局。

    ### 源代码

    本章的源代码可以在 GitHub 仓库中找到：[`https://github.com/Apress/Introducing-MAUI/tree/main/ch05`](https://github.com/Apress/Introducing-MAUI/tree/main/ch05)。

    ## 额外作业

    作为一项额外作业，我希望您考虑如何添加第二种布局类型，因为您

    *   在 `BoardDetailsPage` 上有一个单一的布局类型
    *   在选择此类型时显示选项
    *   将 `FixedLayout` 实例作为数据传递给您的 `FixedBoardPage`

    我很想看看您能想出什么概念。

    # 6. 创建我们自己的布局

    在上一章中，您学习了许多构建和绑定用户界面的基础知识。在本章中，您将创建自己的布局，在添加可绑定属性时使用各种选项，从您的布局提供命令支持，并在您的应用程序中使用您的布局。这将作为添加更多功能的基础，因为我们将在未来的章节中涵盖各种不同的主题。

    让我们回顾一下您在上一章中取得的成就：您为用户提供了创建看板并提供列数和行数的能力。现在，您需要使用用户配置的列数和行数来布局您的看板，并将小部件填充到看板上。图 6-1 是您将在本章结束时达到的效果的模拟图。

    ![](img/530210_1_En_6_Fig1_HTML.jpg)

    一个包含 6 张“点击添加小部件”卡片的盒子，排列成 2 行 3 列。盒子外部的花括号标记为行数和列数。

    图 6-1 看板模拟图

    在上一章的结尾，我在“额外作业”部分讨论了拥有第二种布局类型的想法。为了延续这个主题，我设计了布局的架构以帮助实现这一目标。我喜欢采用这种方法，因为它允许您潜在地替换实现的一部分而不影响其他部分。
    `BoardLayout` 将负责显示小部件。它将被分配一个 `ILayoutManager` 实现，该实现将决定将小部件放置在何处。您将添加一个 `FixedLayoutManager` 来决定这部分。

    ## 占位符

    您需要创建的第一个项目是占位符，用于显示小部件将被放置的位置。这个控件没有太多内容，但创建它允许您将所有相关的部分组合在一起。图 6-2 显示了您的 `Placeholder` 控件在应用程序内渲染时的外观。

    ![](img/530210_1_En_6_Fig2_HTML.png)

    一个圆角矩形，上面写着“点击添加小部件”。

    图 6-2 占位符控件模拟图

    为了实现上述外观，您将使用 `Border` 控件。这是一个非常有用的控件。它允许您提供边框、自定义圆角半径、阴影和其他样式选项。它的行为很像 `ContentView`，因为它可以包含单个子控件。
    在您的主项目中创建一个名为 `Controls` 的文件夹。它将存放 `Placeholder` 控件，并且在您构建应用程序时可能还会存放更多控件。

    接下来，向该文件夹添加一个新类，并将其命名为 `Placeholder`。请注意，您选择完全使用 C# 创建控件，而不使用 XAML；主要原因是这样可以减少代码量。我总是发现构建事物从来没有单一的方法，即使您喜欢 XAML，有时它也不会增加任何价值，就像在这种情况下一样。当然，如果您更喜欢使用 XAML 构建 UI，您也可以这样做。

    ``` namespace WidgetBoard.Controls; public class Placeholder : Border { public Placeholder() { Content = new Label { Text = "Tap to add widget", FontAttributes = FontAttributes.Italic, HorizontalOptions = LayoutOptions.Center, VerticalOptions = LayoutOptions.Center }; } public int Position { get; set; } } ```

    正如所讨论的，这个实现没有太多内容，但让我们还是分解一下。在这里，您

    *   创建了一个继承自 `Border` 的控件
    *   将控件的内容设置为一个 `Label`，显示固定文本，字体为斜体，并且文本在水平和垂直方向上都居中
    *   添加了一个 `Position` 属性，以了解它在布局中的位置

    现在您可以开始构建将显示占位符并最终显示您的小部件的布局。

    ## ILayoutManager

    这里有一个先有鸡还是先有蛋的问题。您需要创建一个看板和一个布局管理器，两者都需要知道对方的存在；因此，让我们先添加 LayoutManager 部分。
    `ILayoutManager` 接口的目的是定义 `BoardLayout` 将如何与布局管理器实现交互。

    在您的主项目中创建一个名为 `Layouts` 的文件夹。它将存放 `ILayoutManager` 接口，并且在您构建应用程序时可能还会存放更多内容。

    接下来，向该文件夹添加一个新类，并将其命名为 `ILayoutManager`。

    ``` namespace WidgetBoard.Layouts; public interface ILayoutManager { object BindingContext { get; set; } BoardLayout Board { get; set; } void SetPosition(BindableObject bindableObject, int position); } ```

    让我们分解一下，以便您对刚刚创建的内容有一个清晰的定义：

    *   `BindingContext` 属性允许您稍后将上下文从 `BoardLayout` 传递下去。这对于允许在布局管理器上进行绑定很重要。
    *   `Board` 属性允许管理器直接与其旨在协助的看板进行交互。
    *   `SetPosition` 方法允许管理器使用位置参数并在小部件/占位符上设置适当的布局设置。

    ## BoardLayout

    您的 `BoardLayout` 将是您小部件的父级。在您的 `Layouts` 文件夹中创建布局。

    *   右键单击 `Layouts` 文件夹。
    *   选择 **添加 ➤ 新建项**。
    *   选择 **.NET MAUI** 选项卡。
    *   选择 **.NET MAUI ContentView (XAML)** 选项。
    *   输入名称 *BoardLayout*。
    *   单击 **添加**。

    这将为您提供两个文件。您将分别修改每个文件。

    ### BoardLayout.xaml

    将现有内容修改为以下内容：

    您添加了很多可能不太熟悉的内容，所以让我们再次分解一下。
    您的主布局是一个 `Grid`，里面还有两个 `Grid`。
    第一个内部 `Grid` (`PlaceholderGrid`) 是您添加本章前面创建的 `Placeholder` 控件的地方。
    第二个内部 `Grid` (`WidgetGrid`) 是您添加小部件的地方。您这样构建控件的原因主要是为了能够利用一个非常强大的功能，该功能可以极大地减少您必须编写的代码量：`BindableLayout`。
    您没有为任何一个内部 `Grid` 提供 `Grid.Row` 或 `Grid.Column`。这导致两个控件都填充父 `Grid` 的空间，并且第二个控件覆盖在第一个之上。在构建相当复杂的 UI 时，这种行为可以提供真正的力量。

    #### BindableLayout

    `BindableLayout` 允许您将布局控件转换为可以由数据集合填充的控件。`BindableLayout` 本身不是一个控件，但它通过添加用于绑定的 `ItemsSource` 属性来提供增强布局控件的能力。这意味着您在上一章中学到的所有布局（例如 `Grid`、`AbsoluteLayout`、`FlexLayout`、`HorizontalStackLayout`、`VerticalStackLayout`）都可以转换为一个布局，该布局可以为提供的每个项目显示一组特定的控件。为此，您需要设置两个属性：

    *   `BindableLayout.ItemsSource`：这是您希望在 UI 中表示的项目的集合。
    *   `BindableLayout.ItemTemplate` 或 `BindableLayout.ItemTemplateSelector`：这允许您定义项目将如何表示。在大多数情况下，`ItemTemplate` 就足够了，但这仅在您的集合中只有一种类型的项目要显示时才有效。如果您有多种类型，每个小部件在您的应用程序中都将是一个单独的类型，因此您需要使用 `ItemTemplateSelector`。

    我现在实际上不会提供这些绑定的源；这将在第 8 章中完成。现在，您只需要使它们能够被绑定。

    ### BoardLayout.xaml.cs

    既然您已经创建了 XAML 表示，您需要添加代码隐藏文件，它将与之配合使用。对于本节和下一节，我们将采用一种略有不同的方法；您现在需要添加大量代码，因此我们将分阶段添加，并讨论您添加的内容。

    初始代码应如下所示：

    ``` namespace WidgetBoard.Layouts; public partial class BoardLayout { public BoardLayout() { InitializeComponent(); } } ```

    #### 添加 LayoutManager 属性

    您希望允许 `BoardLayout` 控件的使用者提供一个 `LayoutManager`，该管理器将控制小部件的放置位置。为此，您需要添加以下内容：

    ``` private ILayoutManager layoutManager; public ILayoutManager LayoutManager { get => layoutManager; set { layoutManager = value; layoutManager.Board = this; } } ```

    此实现的关键细节在于它如何将 `LayoutManager` 上的 `Board` 属性分配给您的 `BoardLayout` 控件。这是为了允许管理器与布局进行交互。

    需要考虑的一件非常重要的事情是，当您创建可以在 XAML 中设置的属性时，它们的设置器可能会在您的控件设置其 `BindingContext` 属性之前被调用。因此，当依赖这两个功能时，您通常需要处理这两种情况。举一个具体的例子，您已经添加了 `LayoutManager` 属性。它也将允许您在其上设置绑定，但它不会有 `BindingContext` 传递下来。为此，您需要在 `BoardLayout` 类中重写 `OnBindingContextChanged` 方法，并将值分配给您的 `LayoutManager`。

    ``` protected override void OnBindingContextChanged() { base.OnBindingContextChanged(); layoutManager.BindingContext = this.BindingContext; } ```

    过去，我发现以这种方式构建控件时，即使您不需要在实际实现中使用此方法，它对于调试事情不如预期时的情况也非常有用。例如，您可以设置一个断点来确保您被分配了一个 `BindingContext`，并且它是正确的类型。

    #### 添加 ItemsSource 属性

    您的 `BoardLayout` 还需要接受一个最终将在屏幕上显示的小部件集合。对于支持显示多个项目的控件，此类属性的常用名称是 `ItemsSource`。因此，添加一个具有该名称的属性。您需要在文件顶部添加以下内容：

    ``` using System.Collections; ```

    这是为了允许您使用 `IEnumerable` 类型。

    ``` public static readonly BindableProperty ItemsSourceProperty = BindableProperty.Create( nameof(ItemsSource), typeof(IEnumerable), typeof(BoardLayout)); public IEnumerable ItemsSource { get => (IEnumerable)GetValue(ItemsSourceProperty); set => SetValue(ItemsSourceProperty, value); } ```

    在大多数情况下，您会将 `ObservableCollection` 绑定到 `ItemsSource` 属性，该属性的类型与 `IEnumerable` 不同。通过选择使用 `IEnumerable`，它允许您的布局的使用者提供任何支持容纳多个项目的类型。这意味着您可以提供 `ObservableCollection`，也可以提供 `List`。

    最后，您需要在 `BoardLayout.xaml.cs` 文件的顶部添加 `using` 语句。

    ``` using System.Collections; ```

    #### 添加 ItemTemplateSelector 属性

    既然您有了要在屏幕上显示的项目集合，您需要知道如何显示它们。通常，具有 `ItemsSource` 属性的控件也具有 `ItemTemplate` 或 `ItemTemplateSelector`，甚至两者兼有。`ItemTemplate` 允许开发人员定义 `ItemsSource` 中的每个项目将如何在屏幕上呈现。您不使用此方法的原因是因为您只能为所有项目定义一个模板。您将把小部件视图模型绑定到 `ItemsSource` 属性，这意味着您将拥有几个您想要显示的不同视图。这就是 `ItemTemplateSelector` 属性的用武之地。

    ``` public static readonly BindableProperty ItemTemplateSelectorProperty = BindableProperty.Create( nameof(ItemTemplateSelector), typeof(DataTemplateSelector), typeof(BoardLayout)); public DataTemplateSelector ItemTemplateSelector { get => (DataTemplateSelector)GetValue(ItemTemplateSelectorProperty); set => SetValue(ItemTemplateSelectorProperty, value); } ```

    您在此处为您的属性使用了 `DataTemplateSelector` 类型。您将在本章稍后部分创建一个实现，但现在它允许您重写 `OnSelectTemplate` 方法并为传入的项目提供合适的模板。

    #### 处理 ChildAdded 事件

    我之前讨论过 `BindableLayout` 功能如何允许您基于绑定用多个视图填充控件。您需要挂钩到 `ChildAdded` 事件，以便您的 `LayoutManager` 实现可以确定新子项应放置的位置。

    ``` private void Widgets_ChildAdded(object sender, ElementEventArgs e) { if (e.Element is IWidgetView widgetView) { LayoutManager.SetPosition(e.Element, widgetView.Position); } } ```

    此处理程序检查正在添加的新子项是否为 `IWidgetView` 类型，如果是，则委托给 `LayoutManager` 实现来设置小部件的位置。

    #### 添加剩余部分

    您还需要添加一些将由 `FixedLayoutManager` 使用的额外方法和属性。让我们边添加边讨论它们的用途。

    在文件顶部添加 `using` 语句。

    ``` using WidgetBoard.Controls; ```

    然后添加第一个新方法。

    ``` public void AddPlaceholder(Placeholder placeholder) => PlaceholderGrid.Children.Add(placeholder); ```

    此方法允许调用者传递一个占位符，该占位符将被添加到 `PlaceholderGrid`。这在首次加载看板或处理从特定位置移除小部件时非常有用。

    ``` public void RemovePlaceholder(Placeholder placeholder) => PlaceholderGrid.Children.Remove(placeholder); ```

    此方法允许调用者传递一个占位符，该占位符将从 `PlaceholderGrid` 中移除。这在处理将小部件添加到特定位置时非常有用。

    ``` public void AddColumn(ColumnDefinition columnDefinition) { PlaceholderGrid.ColumnDefinitions.Add(columnDefinition); WidgetGrid.ColumnDefinitions.Add(columnDefinition); } ```

    此方法允许在 `PlaceholderGrid` 和 `WidgetGrid` 上定义看板的列。

    ``` public void AddRow(RowDefinition rowDefinition) { PlaceholderGrid.RowDefinitions.Add(rowDefinition); WidgetGrid.RowDefinitions.Add(rowDefinition); } ```

    此方法允许在 `PlaceholderGrid` 和 `WidgetGrid` 上定义看板的行。

    ``` public IReadOnlyList Placeholders => PlaceholderGrid.Children.OfType().ToList(); ```

    此属性提供来自 `PlaceholderGrid` 的所有类型为 `Placeholder` 的子项。这是为了允许确定在添加小部件时需要移除哪个占位符。

    ## FixedLayoutManager

    您需要创建的最后一个部分是 `FixedLayoutManager` 类。这将提供以下逻辑：

    *   接受看板的行数和列数。
    *   通过命令提供点击/单击支持。
    *   构建看板布局。
    *   为每个小部件设置正确的行/列位置。

    创建文件，然后您可以逐步添加上述每个功能。让我们添加一个新的类文件，并将其命名为 `FixedLayoutManager.cs`。添加以下内容：

    ``` namespace WidgetBoard.Layouts; public class FixedLayoutManager { } ```

    首先，您需要添加以下 `using` 语句：

    ``` using System.Windows.Input; using WidgetBoard.Controls; ```

    并且还要使您的类继承自 `BindableObject` 并实现您的 `ILayoutManager` 接口。您的类现在应如下所示：

    ``` using System.Windows.Input; using WidgetBoard.Controls; namespace WidgetBoard.Layouts; public class FixedLayoutManager : BindableObject, ILayoutManager { } ```

    继承自 `BindableObject` 的原因是因为您需要在此类上添加一些可绑定属性，以便使用此实现的开发人员可以将值绑定到这些属性。

    ### 接受看板的行数和列数

    您需要添加设置要在固定布局看板中显示的行数和列数的能力。为此，您将向 `FixedLayoutManager` 类添加两个可绑定属性。

    #### 添加 NumberOfColumns 属性

    ``` public static readonly BindableProperty NumberOfColumnsProperty = BindableProperty.Create( nameof(NumberOfColumns), typeof(int), typeof(FixedLayoutManager), defaultBindingMode: BindingMode.OneWay, propertyChanged: OnNumberOfColumnsChanged); public int NumberOfColumns { get => (int)GetValue(NumberOfColumnsProperty); set => SetValue(NumberOfColumnsProperty, value); } static void OnNumberOfColumnsChanged(BindableObject bindable, object oldValue, object newValue) { var manager = (FixedLayoutManager)bindable; manager.InitialiseGrid(); } ```

    此实现与您之前创建的可绑定属性的主要区别在于使用了 `propertyChanged` 参数。它允许您定义一个方法（参见 `OnNumberOfColumnsChanged`），该方法将在属性值更改时被调用。

    属性更改方法仅在值更改时被调用。这意味着如果值没有从默认值更改，它可能最初不会被调用。

    #### 添加 NumberOfRows 属性

    ``` public static readonly BindableProperty NumberOfRowsProperty = BindableProperty.Create( nameof(NumberOfRows), typeof(int), typeof(FixedLayoutManager), defaultBindingMode: BindingMode.OneWay, propertyChanged: OnNumberOfRowsChanged); public int NumberOfRows { get => (int)GetValue(NumberOfRowsProperty); set => SetValue(NumberOfRowsProperty, value); } static void OnNumberOfRowsChanged(BindableObject bindable, object oldValue, object newValue) { var manager = (FixedLayoutManager)bindable; manager.InitialiseGrid(); } ```

    这与您刚刚添加的 `NumberOfColumns` 属性几乎相同，只是 `NumberOfRows` 值不同。

    ### 通过命令提供点击/单击支持

    您列表中的下一项是提供处理点击/单击支持的能力。这是您第一次提供命令支持；您在绑定中使用过命令，但那是在源端，而不是像这里这样的目标端。

    首先，您需要添加可绑定属性，这应该开始感觉相当熟悉了。

    ``` public static readonly BindableProperty PlaceholderTappedCommandProperty = BindableProperty.Create( nameof(PlaceholderTappedCommand), typeof(ICommand), typeof(FixedLayoutManager)); public ICommand PlaceholderTappedCommand { get => (ICommand)GetValue(PlaceholderTappedCommandProperty); set => SetValue(PlaceholderTappedCommandProperty, value); } ```

    接下来，您需要添加将执行命令的代码。您将依赖于使用 `TapGestureRecognizer`，方法是在您将在下一节中添加的 `InitialiseGrid` 方法内部向您的 `Placeholder` 控件添加一个。现在，您可以添加将要使用的方法，以便您可以专注于如何执行命令。让我们添加代码，然后查看详细信息。

    ``` private void TapGestureRecognizer_Tapped(object sender, EventArgs e) { if (sender is Placeholder placeholder) { if (PlaceholderTappedCommand?.CanExecute(placeholder.Position) == true) { PlaceholderTappedCommand.Execute(placeholder.Position); } } } ```

    从实现中可以看出，命令执行逻辑有三个主要部分：

    *   首先，您确保命令有一个值。
    *   其次，您检查是否可以执行该命令。如果您还记得第 5 章，您提供了一个方法来防止命令在用户尚未输入 `BoardName` 时执行。
    *   最后，您执行命令并传入命令参数。对于此场景，您将传入占位符的当前位置，以便在添加小部件时，它可以被放置在同一位置。

    ### 构建看板布局

    现在您可以专注于布局底层的 `Grid`，使它们按照用户输入的行和列值显示。

    首先，添加一个属性来存储当前的 `Board`，因为在构建布局时需要用到它。您还需要记录是否已经构建了布局，以防止任何不必要的更新重建用户界面。

    ``` private BoardLayout board; private bool isInitialised; public BoardLayout Board { get => board; set { board = value; InitialiseGrid(); } } ```

    构建网格布局的方法有几个部分，让我们边添加边讨论它们的价值。您首先需要确保 `Board`、`NumberOfRows` 和 `NumberOfColumns` 属性具有有效值，并且您尚未构建 UI。

    ``` private void InitialiseGrid() { if (Board is null || NumberOfColumns == 0 || NumberOfRows == 0 || isInitialised == true) { return; } isInitialised = true; } ```

    下一步是使用 `NumberOfColumns` 值并将它们添加到您的 `Board`。让我们将其添加到 `InitialiseGrid` 方法的末尾。

    ``` for (int i = 0; i < NumberOfColumns; i++) { Board.AddColumn(new ColumnDefinition(new GridLength(1, GridUnitType.Star))); } ```

    `GridUnitType.Star` 值意味着每列将均分网格的宽度。因此，如果 `Grid` 宽 300 像素，并且您有 3 列，那么每列的宽度为 100 像素。

    下一步是使用 `NumberOfRows` 值并将它们添加到您的 `Board`。让我们将其添加到 `InitialiseGrid` 方法的末尾。

    ``` for (int i = 0; i < NumberOfRows; i++) { Board.AddRow(new RowDefinition(new GridLength(1, GridUnitType.Star))); } ```

    `InitialiseGrid` 方法的最后一步是使用 `Placeholder` 控件填充每个单元格（行和列）组合。

    ``` for (int column = 0; column < NumberOfColumns; column++) { for (int row = 0; row < NumberOfRows; row++) { var placeholder = new Placeholder(); placeholder.Position = row * NumberOfColumns + column; var tapGestureRecognizer = new TapGestureRecognizer(); tapGestureRecognizer.Tapped += TapGestureRecognizer_Tapped; placeholder.GestureRecognizers.Add(tapGestureRecognizer); Board.AddPlaceholder(placeholder); Grid.SetColumn(placeholder, column); Grid.SetRow(placeholder, row); } } ```

    在上述代码中，您

    *   循环遍历行/列的组合
    *   创建了一个 `Placeholder` 控件
    *   设置了其位置以供以后使用
    *   添加了一个 `TapGestureRecognizer` 来处理用户交互
    *   将 `Placeholder` 添加到了 `Board`
    *   将 `Placeholder` 定位到正确的列和行位置

    ### 为每个小部件设置正确的行/列位置

    构建看板布局的最后一部分是提供 `FixedLayoutManager` 正在实现的 `ILayoutManager` 接口所需的方法。此方法将

    *   根据传入的 `position` 参数计算列/行值。
    *   将传入的 `bindableObject` 参数定位到计算出的列和行位置。
    *   移除该位置上的任何现有 `Placeholder`。

    ``` public void SetPosition(BindableObject bindableObject, int position) { if (NumberOfColumns == 0) { return; } int column = position % NumberOfColumns; int row = position / NumberOfColumns; Grid.SetColumn(bindableObject, column); Grid.SetRow(bindableObject, row); var placeholder = Board.Placeholders.Where(p => p.Position == position).FirstOrDefault(); if (placeholder is not null) { Board.RemovePlaceholder(placeholder); } } ```

    既然您已经完成了提供 `BoardLayout` 并使用 `FixedLayoutManager` 类管理其布局的工作，您应该继续在您的应用程序中使用它。

    ## 使用您的布局

    在您可以开始使用您创建的 `BoardLayout` 之前，还有一些工作要做。您需要

    *   添加一个工厂，该工厂将创建您的小部件的实例。
    *   添加我之前提到的 `DataTemplateSelector`。
    *   更新您的 `FixedBoardPageViewModel`，以便您的绑定能够工作。

    ### 添加一个工厂，该工厂将创建您的小部件的实例

    为此，您将在项目的根目录中创建一个名为 `WidgetFactory` 的新类。

    ``` using WidgetBoard.ViewModels; using WidgetBoard.Views; namespace WidgetBoard; public class WidgetFactory { } ```

    此工厂有三个主要目的：

    *   允许注册小部件视图和视图模型
    *   创建小部件视图
    *   创建小部件视图模型

    那么，让我们来支持这三个需求。

    #### 允许注册小部件视图和视图模型

    您需要添加以下代码：

    ``` private static IDictionary widgetRegistrations = new Dictionary(); private static IDictionary widgetNameRegistrations = new Dictionary(); public static void RegisterWidget(string displayName) where TWidgetView : IWidgetView where TWidgetViewModel : IWidgetViewModel { widgetRegistrations.Add(typeof(TWidgetViewModel), typeof(TWidgetView)); widgetNameRegistrations.Add(displayName, typeof(TWidgetViewModel)); } public IList AvailableWidgets => widgetNameRegistrations.Keys.ToList(); ```

    上面的代码可能看起来有点复杂，但如果您分解它，希望它会变得清晰。您添加了两个字段，它们将存储创建小部件实例时所需的类型信息和名称信息。

    `RegisterWidget` 方法接受一个显示名称参数和两个类型：

    *   `TWidgetView`：这必须实现您的 `IWidgetView` 接口。
    *   `TWidgetViewModel`：这必须实现您的 `IWidgetViewModel` 接口。

    然后，您存储视图模型类型和视图类型之间的映射（`widgetRegistrations`）。这允许您在传入视图模型时创建视图。这确实有助于您在视图和视图模型之间保持清晰的分离。
    您还存储了显示名称和视图模型类型之间的映射（`widgetNameRegistrations`）。这将允许您在屏幕上向用户呈现一个选项。一旦他们选择了要添加的小部件的名称，工厂将创建它的一个实例。

    #### 创建小部件视图

    您首先需要向构造函数添加一个依赖项。

    ``` private readonly IServiceProvider serviceProvider; public WidgetFactory(IServiceProvider serviceProvider) { this.serviceProvider = serviceProvider; } ```

    `IServiceProvider` 将允许您创建小部件的新实例，并确保它们获得所有依赖项。无需担心需要像处理其他所需依赖项那样向 `MauiAppBuilder` 注册 `IServiceProvider` 实现。这是由 .NET MAUI 自动提供的。

    现在让我们添加创建小部件视图的能力。

    ``` public IWidgetView CreateWidget(IWidgetViewModel widgetViewModel) { if (widgetRegistrations.TryGetValue(widgetViewModel.GetType(), out var widgetViewType)) { var widgetView = (IWidgetView)serviceProvider.GetRequiredService(widgetViewType); widgetView.WidgetViewModel = widgetViewModel; return widgetView; } return null; } ```

    分解一下，

    *   您检查提供的 `widgetViewModel` 的类型是否已在工厂中注册。
    *   如果是，您使用 `IServiceProvider` 来获取关联的小部件视图的实例。
    *   您将 `widgetViewModel` 参数值分配给小部件视图上的 `WidgetViewModel` 属性。这是为了允许设置小部件的 `BindingContext` 属性。

    #### 创建小部件视图模型

    您还需要提供创建小部件视图模型的能力，因为这在您的视图模型中是必需的。

    ``` public IWidgetViewModel CreateWidgetViewModel(string displayname) { if (widgetNameRegistrations.TryGetValue(displayname, out var widgetViewModelType)) { return (IWidgetViewModel)serviceProvider.GetRequiredService(widgetViewModelType); } return null; } ```

    分解一下，

    *   您检查提供的 `displayname` 是否已在工厂中注册。
    *   如果是，您使用 `IServiceProvider` 来获取关联的小部件视图模型的实例。

    #### 向 MauiAppBuilder 注册工厂

    在您的 `MauiProgram.cs` 文件中，您需要向 `MauiAppBuilder` 注册您的 `WidgetFactory`，以确保任何依赖项都能解析它。打开该文件，并将以下行添加到 `CreateMauiApp` 方法中：

    ``` builder.Services.AddSingleton(); ```

    #### 向工厂注册您的 ClockWidget

    既然您有了 WidgetFactory，您需要修改它，以便工厂可以为您创建小部件。这需要几个步骤，让我们逐步进行。

    首先，打开 `ClockWidgetView.xaml.cs` 文件并将其更改为以下内容：

    ``` using WidgetBoard.ViewModels; namespace WidgetBoard.Views; public partial class ClockWidgetView : Label, IWidgetView { public ClockWidgetView(ClockWidgetViewModel clockWidgetViewModel) { InitializeComponent(); WidgetViewModel = clockWidgetViewModel; BindingContext = clockWidgetViewModel; } public IWidgetViewModel WidgetViewModel { get; set; } } ```

    这导致您的 `ClockWidgetView` 依赖于 `ClockWidgetViewModel`。

    接下来，您需要向工厂注册您的小部件。打开您的 `MauiProgram.cs` 文件，并将以下行添加到 `CreateMauiApp` 方法中：

    ``` WidgetFactory.RegisterWidget("Clock"); builder.Services.AddTransient(); builder.Services.AddTransient(); ```

    这将使 `WidgetFactory` 在您的覆盖层中呈现时，能够将时钟小部件作为一个选项返回。

    ### WidgetTemplateSelector

    此实现的主要目的是在您将存储在 `FixedBoardPageViewModel` 上的小部件视图模型与实际可以在屏幕上渲染的内容之间提供转换。您将依赖于您刚刚创建的 `WidgetFactory`。在根项目文件夹下创建该类。

    ``` using WidgetBoard.ViewModels; namespace WidgetBoard.Views; public class WidgetTemplateSelector : DataTemplateSelector { private readonly WidgetFactory widgetFactory; public WidgetTemplateSelector(WidgetFactory widgetFactory) { this.widgetFactory = widgetFactory; } protected override DataTemplate OnSelectTemplate(object item, BindableObject container) { if (item is IWidgetViewModel widgetViewModel) { return new DataTemplate(() => widgetFactory.CreateWidget(widgetViewModel)); } return null; } } ```

    您需要关注的主要部分是 `OnSelectTemplate` 方法。我之前简要讨论过此方法的目的；现在让我们更深入地研究一下。它的主要目的是提供一个 `DataTemplate` 和可以在屏幕上渲染的内容。这是保持视图和视图模型分离的好方法。

    在您的实现中，您可以看到

    *   您检查传入的项目是否实现了您的 `IWidgetViewModel` 接口。
    *   如果是，那么您创建一个新的 `DataTemplate`，并依赖于 `WidgetFactory` 来返回映射到视图模型类型的小部件视图。

    #### 向 MauiAppBuilder 注册模板选择器

    在您的 `MauiProgram.cs` 文件中，您需要向 `MauiAppBuilder` 注册您的 `WidgetTemplateSelector`，以确保任何依赖项都能解析它。打开该文件，并将以下行添加到 `CreateMauiApp` 方法中：

    ``` builder.Services.AddSingleton(); ```

    ### 更新 FixedBoardPageViewModel

    您需要添加可以在视图中绑定的属性。

    ``` private string boardName; private int numberOfColumns; private int numberOfRows; public string BoardName { get => boardName; set => SetProperty(ref boardName, value); } public int NumberOfColumns { get => numberOfColumns; set => SetProperty(ref numberOfColumns, value); } public int NumberOfRows { get => numberOfRows; set => SetProperty(ref numberOfRows, value); } public ObservableCollection Widgets { get; } public WidgetTemplateSelector WidgetTemplateSelector { get; } ```

    请注意，`Widgets` 和 `WidgetTemplateSelector` 属性不会调用 `SetProperty` 方法来通知 UI 更改。这是一个完全有效的场景。您知道该值将在构造函数中设置，因此该值将在应用绑定之前设置。

    您还需要将剩余的代码添加到您在上一章中添加的 `ApplyQueryAttributes` 方法中。它现在应如下所示：

    ``` public void ApplyQueryAttributes(IDictionary query) { var board = query["Board"] as Board; BoardName = board.Name; NumberOfColumns = ((FixedLayout)board.Layout).NumberOfColumns; NumberOfRows = ((FixedLayout)board.Layout).NumberOfRows; } ```

    最后，您需要将 `WidgetTemplateSelector` 作为依赖项添加到构造函数中。它现在应如下所示：

    ``` public FixedBoardPageViewModel( WidgetTemplateSelector widgetTemplateSelector ) { WidgetTemplateSelector = widgetTemplateSelector; Widgets = new ObservableCollection(); } ```

    您现在已准备好将布局添加到您的页面。

    ### 最终使用布局

    既然您已经构建了布局，您应该继续使用它。您之前添加了 `FixedBoardPage`，因此您可以继续将其更改为以下内容：

    现在，这包含了您闪亮的新 `BoardLayout`，以及您为使它功能齐全而创建的所有绑定。

    ## 总结

    在本章中，您

    *   创建了您自己的布局
    *   在添加可绑定属性时使用了各种选项
    *   从您的布局提供了命令支持
    *   在您的应用程序中使用了您的布局

    在下一章中，您将

    *   了解什么是可访问性
    *   学习为什么构建包容性应用程序很重要
    *   了解如何利用 .NET MAUI 功能
    *   考虑其他场景以及如何支持它们
    *   查看一些测试选项，以支持您构建可访问应用程序的旅程

    ### 源代码

    本章的源代码可以在 GitHub 仓库中找到：[`https://github.com/Apress/Introducing-MAUI/tree/main/ch06`](https://github.com/Apress/Introducing-MAUI/tree/main/ch06)。

    ## 额外作业

    您会注意到很多命名都包含单词 Fixed。让我们继续上一章的额外作业，构建一个与此方法略有不同的看板。我非常喜欢自由形式看板的想法，用户可以将他们的小部件放置在任何他们喜欢的位置。这稍微复杂一些，但如果您考虑 `BoardLayout` 如何使用 `AbsoluteLayout` 而不是 `Grid`，那么新的 `ILayoutManager` 实现应该就是需要应用替代逻辑的地方。如果您确实开始了这段旅程，请随时分享您的经验和发现。

    # 7. 可访问性

    在本章中，您将暂时停止向用户界面添加新部分，以便了解什么是可访问性、为什么应该使您的应用程序可访问，以及 .NET MAUI 如何使这变得更容易。您还将介绍一些测试选项，以支持您构建可访问应用程序的旅程。
    我希望本章能更早地出现在本书中。我觉得这是一个非常重要的话题，也是您在项目早期确实需要考虑的话题。现在它很好地安放在本书的中间部分，因为您需要一些 UI 来应用这些概念。

    ## 什么是可访问性？

    根据剑桥词典 ([`https://dictionary.cambridge.org/dictionary/english/accessibility`](https://dictionary.cambridge.org/dictionary/english/accessibility)) 的定义，可访问性是
    > *“易于理解的质量。”*

    通过考虑您的应用程序对于世界上很大一部分有某种残疾的人来说可能不太容易理解的场景，您可以学会提供方法来分解理解内容的复杂性。这可能通过使用辅助技术（如语音助手或屏幕阅读器）来实现，甚至提供增加字体大小以使内容更易于阅读的能力。
    所有这些都可以帮助您作为开发人员学习如何构建对全世界所有人更具包容性的应用程序。

    ## 为什么使您的应用程序可访问？

    我最近听到一句很棒的引述，但遗憾的是我无法找到引述的原始作者，那就是 *“如果您不知道您的应用程序是否可访问，那么您可以肯定地说它不可访问。”* 本质上，如果您没有付出任何努力使其可访问，那么您几乎可以保证它不可访问。
    根据世界卫生组织的数据，*全球至少有 22 亿人患有近视力或远视力障碍* ([`www.who.int/news-room/fact-sheets/detail/blindness-and-visual-impairment`](http://www.who.int/news-room/fact-sheets/detail/blindness-and-visual-impairment))。
    您希望构建您的应用程序并使其尽可能成功。想象一下，仅仅因为不让您的应用程序对该人群更具包容性，就立即排除了高达 27% 的潜在市场。

    ## 使应用程序可访问时需要考虑什么

    您可以做很多事情来使您的应用程序更具包容性。为了帮助您构建可访问的应用程序，有一套很棒的指南，称为 *Web 内容可访问性指南 (WCAG)*。有四个主要原则需要考虑：

    *   **可感知**：确保您提供用户能够感知的信息。这可以通过为图像提供基于文本的替代方案、合适的对比度、自适应文本大小等来实现。
    *   **可操作**：确保您为用户提供使用应用程序的能力。这可以通过提供键盘导航、确保他们有足够的时间阅读和使用内容等来实现。
    *   **可理解**：确保您提供一个用户能够理解的用户界面。这可以是确保内容可读、可预测（按预期出现和行为）并帮助用户避免犯错。
    *   **健壮性**：确保内容足够健壮，可以被各种用户代理（包括辅助技术）解释。这可以通过为辅助技术提供合适的支持来实现。

    要阅读更多关于这些指南的信息，我强烈建议查看快速参考指南：[`www.w3.org/WAI/WCAG21/quickref/`](http://www.w3.org/WAI/WCAG21/quickref/)。

    ## 如何使您的应用程序可访问

    在构建包容性应用程序时，需要考虑几件事。本节不会提供一套完整的工具来构建对所有用户都包容的应用程序。但是，它将提供一些关于 .NET MAUI 提供了什么以及需要考虑的其他概念的见解，以开启您构建更易于访问的应用程序的发现之旅。

    ### 屏幕阅读器支持

    .NET MAUI 提供了很好的工具来为每个受支持平台上的屏幕阅读器提供显式支持。我觉得值得再次强调这一点：**.NET MAUI 利用每个平台上的屏幕阅读器**。这意味着用户需要启用它们，设置才能生效。您将深入了解每个概念以及它如何使您能够向这些屏幕阅读器公开信息，以便您可以为用户提供信息更丰富的体验。
    作为入门练习，拿起您的手机并打开屏幕阅读器助手。尝试导航以了解体验是什么样的，最重要的是，尝试您构建的应用程序。它是否提供了良好的体验？

    让我们看看如何使用可用的屏幕阅读器使 WidgetBoard 应用程序更易于访问。幸运的是，您还没有构建太多 UI，因此您处于一个很好的起点。我敦促您考虑在开发阶段尽早应用这样的概念。

    #### SemanticProperties

    `SemanticProperties` 类提供了一组附加属性，可以应用于任何可视元素。.NET MAUI 在提供可访问性的平台特定 API 上应用这些属性值。
    让我们逐一查看每个属性，并将它们应用到您的 `BoardDetailsPage`。

    #### SemanticProperties.Description

    `SemanticProperties.Description` 属性允许您定义一个短字符串，屏幕阅读器将在元素获得焦点时使用它向用户播报该元素。
    在我输入本章时，我正在测试该应用程序。在 `BoardDetailsPage` 上添加的第一个 `Entry` 当前导致 macOS VoiceOver 助手播报 *“编辑文本，正在编辑，空白。”*

    您可以将 `Entry` 更改为以下内容：

    ``` 现在这将导致播报 *“输入看板名称，正在编辑，空白”*，这对用户来说有用得多。 您可以更进一步。您上面有一个标签，其文本仅为“名称”。如果您将其更改为使用新的描述性文本，那么您可以将其 `SemanticProperties.Description` 值设置为其文本。让我们现在就这样做；更改以**粗体**突出显示： 生成的代码可能看起来不那么吸引人，但它提供了许多好处： *   标签上的文本描述信息更丰富。 *   当您添加本地化支持时，您将只有一个文本字段需要更新。 macOS 屏幕阅读器确实在您一直在改进的播报之后提供了第二个播报。这个后续播报是 *“您当前在一个文本字段上。要在此字段中输入文本，请键入。”* 这不是信息最丰富的，所以让我们为用户提供更好的提示。设置 `SemanticProperties.Description` 属性的行为将自动使屏幕阅读器播报可视元素。默认情况下，`Image` 控件不会被播报，但通过设置此属性，当控件获得语义焦点时，文本将被播报。 SemanticProperties.Hint `SemanticProperties.Hint` 属性允许您提供一个字符串，屏幕阅读器将向用户播报该字符串，以便他们更好地理解控件的用途。 让我们向 `Entry` 添加一个提示，添加部分以**粗体**显示： ``` 此更改导致播报 *“提供一个名称，用于标识您的小部件看板。这是一个必填字段。您当前在一个文本字段上。要在此字段中输入文本，请键入。”* 我想您会同意，这为用户增加了更多的上下文，这是一件好事。 SemanticProperties.HeadingLevel `SemanticProperties.HeadingLevel` 属性允许您将元素标记为标题，以帮助组织 UI 并使其更易于用户导航。一些屏幕阅读器使用户能够快速在标题之间跳转，从而为那些依赖屏幕阅读器的用户提供更友好的导航。标题的级别从 1 到 9，由 `SemanticHeadingLevel` 枚举表示。 SemanticScreenReader .NET MAUI 提供了 `SemanticScreenReader`，它使您能够指示屏幕阅读器向用户播报一些文本。如果您希望向用户呈现指令或在他们暂停交互时提示他们，这将特别有效。 `SemanticScreenReader` 提供了一个静态的 `Announce` 方法来执行播报，它还提供了一个 `Default` 实例。我个人喜欢利用 .NET MAUI 为您提供 `Current` 或 `Default` 实例的场景，并将其注册到应用程序构建器，以充分利用依赖注入支持。为此，请在您的 `MauiProgram.cs` 文件中编写以下代码行： ``` builder.Services.AddSingleton(SemanticScreenReader.Default); ``` 注册屏幕阅读器后，您可以在用户点击保存按钮后播报新看板已成功创建。您需要打开 `BoardDetailsPageViewModel.cs` 文件并进行以下更改。 添加只读字段。 ``` private readonly ISemanticScreenReader semanticScreenReader; ``` 在构造函数中分配一个值，只需将**粗体代码**应用于您现有的内容。 ``` public BoardDetailsPageViewModel(ISemanticScreenReader semanticScreenReader) { this.semanticScreenReader = semanticScreenReader; SaveCommand = new Command( () => Save(), () => !string.IsNullOrWhiteSpace(BoardName)); } ``` 在您的 `Save` 方法中调用 `Announce`，只需将**粗体代码**应用于您现有的内容。 ``` private async void Save() { var board = new Board { Name = BoardName, Layout = new FixedLayout { NumberOfColumns = NumberOfColumns, NumberOfRows = NumberOfRows } }; semanticScreenReader.Announce($"A new board with the name {BoardName} was created successfully."); await Shell.Current.GoToAsync( "fixedboard", new Dictionary { { "Board", board} }); } ``` 如果您运行应用程序并保存一个名为“My work board”的新看板，您将观察到屏幕阅读器会播报 *“一个名为 My work board 的新看板已成功创建。”* 这为用户提供了有价值的听觉反馈。如果您预计保存过程需要一些时间，您还可以在过程开始时进行播报，以让用户了解情况。 AutomationProperties AutomationProperties 是旧的 Xamarin.Forms 方式，用于向每个平台上的屏幕阅读器公开信息。我不会涵盖所有选项，因为有些已被您刚刚了解的 `SemanticProperties` 部分所取代。以下是提供不同功能集的重要选项。 AutomationProperties.ExcludedWithChildren `AutomationProperties.ExcludeWithChildren` 属性允许开发人员从可访问性树中排除提供的元素及其所有子元素。将此属性设置为 `true` 将从可访问性树中排除该元素及其所有子元素。 AutomationProperties.IsInAccessibleTree `AutomationProperties.IsInAccessibleTree` 属性允许开发人员决定该元素是否对屏幕阅读器可见。此功能的一个常见场景是隐藏纯粹用于装饰目的的控件，例如 `Label` 或 `Image` 控件（例如，背景图像）。将此属性设置为 `true` 将从可访问性树中排除该元素。 合适的对比度 WCAG 在指南 *1.4.3 对比度（最低）– AA 级* 中指出，文本和文本图像的视觉呈现具有至少 4.5:1 的对比度，但以下情况除外： *   **大文本**：大文本和大文本图像的对比度至少为 3:1。 *   **偶然的**：作为非活动用户界面组件的一部分、纯粹是装饰、对任何人不可见或包含大量其他视觉内容的图片的一部分的文本或文本图像，没有对比度要求。 *   **标识**：作为徽标或品牌名称一部分的文本没有对比度要求。 这一切都归结为在显示文本时计算应用程序中较浅和较深颜色之间的差异。如果该对比度为 4.5:1 或更高，则合适。让我们看看这是如何计算的： ``` (L1 + 0.05) / (L2 + 0.05) ``` 其中 L1 是较浅颜色的相对亮度，L2 是较深颜色的相对亮度。相对亮度定义为 *色彩空间中任何点的相对亮度，标准化为最暗黑色为 0，最亮白色为 1*。相对亮度可以进一步计算为 ``` 对于 sRGB 色彩空间，颜色的相对亮度定义为 L = 0.2126 * R + 0.7152 * G + 0.0722 * B 其中 R、G 和 B 定义为： 如果 RsRGB <= 0.03928，则 R = RsRGB/12.92，否则 R = ((RsRGB+0.055)/1.055) ^ 2.4 如果 GsRGB <= 0.03928，则 G = GsRGB/12.92，否则 G = ((GsRGB+0.055)/1.055) ^ 2.4 如果 BsRGB <= 0.03928，则 B = BsRGB/12.92，否则 B = ((BsRGB+0.055)/1.055) ^ 2.4 并且 RsRGB、GsRGB 和 BsRGB 定义为： RsRGB = R8bit/255 GsRGB = G8bit/255 BsRGB = B8bit/255 “^” 字符是幂运算符。 ``` 这些公式取自 [`www.w3.org/TR/WCAG21/#dfn-relative-luminance`](http://www.w3.org/TR/WCAG21/%2523dfn-relative-luminance)。让我们将其转换为一些 C#，使其更容易理解，并且您可以用来测试您的颜色选择。 ``` private static double GetContrastRatio(Color lighterColor, Color darkerColor) { var l1 = GetRelativeLuminance(lighterColor); var l2 = GetRelativeLuminance(darkerColor); return (l1 + 0.05) / (l2 + 0.05); } private static double GetRelativeLuminance(Color color) { var r = GetRelativeComponent(color.Red); var g = GetRelativeComponent(color.Green); var b = GetRelativeComponent(color.Blue); return 0.2126 * r + 0.7152 * g + 0.0722 * b; } private static double GetRelativeComponent(float component) { if (component <= 0.03928) { return component / 12.92; } return Math.Pow(((component + 0.055) / 1.055), 2.4); } ``` 如果您查看一下用于文本控件和背景颜色的颜色，您可以计算出是否需要改进对比度。通过检查您的 `Styles.xaml` 文件，您可以看到您的 Label 控件使用 `Gray900` 作为文本颜色。检查 `Colors.xaml` 文件，您可以看到此 `Gray900` 颜色的值为 `#212121`。因此，您可以使用您的方法来计算对比度： ``` GetContrastRatio(Colors.White, Color.FromArgb("#212121"); ``` 这为您提供了 16.10:1 的对比度，这意味着这提供了非常好的对比度。最佳对比度是白底黑字，对比度为 21:1。因此，您无需对配色方案进行任何更改，这表明 .NET MAUI 附带了适合构建可访问应用程序的默认颜色选项。 动态文本大小 WCAG 在指南 *1.4.4 调整文本大小 – AA 级* 中指出，除了字幕和文本图像外，文本可以在没有辅助技术的情况下调整大小，最高可达 200%，而不会丢失内容或功能。此指南主要侧重于强调这样一个事实：仍有很大一部分用户不依赖可访问性功能（如屏幕阅读器或屏幕放大镜），而他们本可以从中受益。该指南进一步指出，作为开发人员，您应该提供将应用程序中的文本缩放到 200% 的能力，而无需依赖操作系统来执行缩放。在本节中，我不打算专注于添加该特定功能；但是，我将讨论一些有助于此功能以及使用辅助技术选项的方法。 避免固定大小 尽可能避免为任何可以包含文本的控件设置 `WidthRequest` 和 `HeightRequest` 属性。 想象一下，您在 `BoardDetailsPage.xaml` 文件的 `Label` 控件上设置了 `WidthRequest="200"` 和 `HeightRequest="30"`。您最初会看到文本在使用标准字体缩放选项时很好地适应。图 7-1 显示了您的应用程序使用固定大小控件和小字体大小。 ![](img/530210_1_En_7_Fig1_HTML.png) 一个小部件看板的屏幕截图。它有输入看板名称、列数和行数的字段。布局被选为固定。底部有一个保存按钮。输入了列数为 3，行数为 2。 图 7-1 您的应用程序使用固定大小和小字体大小 但是，如果您将缩放比例提高到 200%，您将看到一个相当不愉快的屏幕。图 7-2 显示了您的应用程序使用固定大小控件和大字体大小，突出显示文本被裁剪且不可读。 ![](img/530210_1_En_7_Fig2_HTML.png) 一个小部件看板的屏幕截图。它有输入看板名称、列数和行数的字段，文本以大字体显示，写着“输入”。底部有一个保存按钮。 图 7-2 您的应用程序使用固定大小和大字体大小 实际上，您最初在 `Label` 控件上没有设置 `WidthRequest` 和 `HeightRequest` 值的更改似乎提供了最佳体验。图 7-3 显示了当控件大小不固定时，您的应用程序对字体大小变化的响应。 ![](img/530210_1_En_7_Fig3_HTML.png) 一个小部件看板的屏幕截图。它有输入看板名称、列数和行数的字段。布局被选为固定。底部有一个保存按钮。列数字段输入了 3，行数字段输入了 2。 图 7-3 您的应用程序显示对字体缩放的响应能力 优先使用最小尺寸 在可能的情况下，您应该优先使用 `MinimumWidthRequest` 和 `MinimumHeightRequest`，而不是 `WidthRequest` 和 `HeightRequest`。这允许控件增长。在某些情况下，结合使用 Minimum 和 Maximum 属性值可以在引入缩放时提供良好的体验。 字体自动缩放 默认情况下，.NET MAUI 应用程序中所有渲染文本的控件都将 `FontAutoScalingEnabled` 属性设置为 true。这意味着当操作系统的字体缩放设置更改时，控件会自动相应地缩放其字体大小。在某些情况下，禁用此功能可以提供更易于访问的体验。一个例子是我构建的一个单词搜索应用程序。该应用程序使字母尽可能大，因此操作系统任何额外的缩放都会导致部分文本被截断。我建议谨慎使用此选项。 测试应用程序的可访问性 .NET MAUI 支持的每个平台都有自己的一套关于测试可访问性的指南，甚至还有帮助实现这一目标的工具。在本节中，您将简要了解每个平台提供商提供了什么。 Android 与每个其他平台提供商一样，Google 确实建议您执行手动测试，例如打开 TalkBack 并验证用户体验是否如您所设计的那样。Google 还提供了一些分析工具来检测是否未满足任何可访问性指南。Google 提供了一个很好的列表，其中包含每个工具提供的功能的细分，网址为 [`https://developer.android.com/guide/topics/ui/accessibility/testing#analysis`](https://developer.android.com/guide/topics/ui/accessibility/testing%2523analysis)。 iOS Apple 在这方面提供的功能不如 Google 多。有 Accessibility Inspector，但它只专注于允许您查看将提供给屏幕阅读器的信息。我觉得这不如在打开 VoiceOver 助手的情况下对您的应用程序进行试运行那么好。有关 Apple 提供的功能的更多信息，请访问 [`https://developer.apple.com/library/archive/technotes/TestingAccessibilityOfiOSApps/TestAccessibilityiniOSSimulatorwithAccessibilityInspector/TestAccessibilityiniOSSimulatorwithAccessibilityInspector.html`](https://developer.apple.com/library/archive/technotes/TestingAccessibilityOfiOSApps/TestAccessibilityiniOSSimulatorwithAccessibilityInspector/TestAccessibilityiniOSSimulatorwithAccessibilityInspector.html)。 macOS Apple 在 macOS 上测试时提供了一些额外的功能。它确实像 iOS 一样提供了 Accessibility Inspector，以及 Accessibility Verifier。此工具允许您针对您的应用程序运行测试，以验证诸如可访问性描述是否已在所有必需元素上定义之类的项目。有关这些功能的更多信息，请访问 [`https://developer.apple.com/library/archive/documentation/Accessibility/Conceptual/AccessibilityMacOSX/OSXAXTestingApps.html`](https://developer.apple.com/library/archive/documentation/Accessibility/Conceptual/AccessibilityMacOSX/OSXAXTestingApps.html)。 Windows Microsoft 在测试应用程序的可访问性方面提供了最多的选项。Windows 软件开发工具包 (SDK) 提供了多种工具，例如检查应用程序并查看所有相关属性的能力，以及验证可访问性状态的自动化测试。所有工具的详细信息可以在 [`https://docs.microsoft.com/windows/apps/design/accessibility/accessibility-testing`](https://docs.microsoft.com/windows/apps/design/accessibility/accessibility-testing) 找到。 可访问性清单 以下清单由 Microsoft 在其文档站点上提供，网址为 [`https://docs.microsoft.com/dotnet/maui/fundamentals/accessibility#accessibility-checklist`](https://docs.microsoft.com/dotnet/maui/fundamentals/accessibility%2523accessibility-checklist)。我没有添加或改写它，因为我相信它提供了可能提供可访问支持的方式的出色细分。 遵循以下提示，确保您的 .NET MAUI 应用程序对尽可能广泛的受众是可访问的： *   通过遵循 Web 内容可访问性指南 (WCAG)，确保您的应用程序对所有人都是可感知、可操作、可理解和健壮的。WCAG 是 Web 和移动设备的全球可访问性标准和法律基准。有关更多信息，请参阅 Web 内容可访问性指南 (WCAG) 概述。 *   确保用户界面是自描述的。测试您用户界面的所有元素是否都可以通过屏幕阅读器访问。必要时添加描述性文本和提示。 *   确保图像和图标具有替代文本描述。 *   支持大字体和高对比度。避免硬编码控件尺寸，而是优先选择可以调整大小以适应更大字体大小的布局。在高对比度模式下测试配色方案，以确保它们可读。 *   在设计可视树时考虑导航。使用适当的布局控件，以便使用替代输入方法在控件之间导航遵循与使用触摸相同的逻辑流程。此外，从屏幕阅读器中排除不必要的元素（例如，装饰性图像或已可访问字段的标签）。 *   不要仅仅依赖音频或颜色提示。避免出现进度、完成或其他状态的唯一指示是声音或颜色变化的情况。要么设计包含清晰视觉提示的用户界面，仅将声音和颜色作为强化，要么添加特定的可访问性指示器。选择颜色时，尽量避免使用色盲用户难以区分的调色板。 *   为视频内容提供字幕，为音频内容提供可读的脚本。提供控制音频或视频内容速度的控件也很有帮助，并确保音量和传输控件易于找到和使用。 *   当应用程序支持多种语言时，本地化您的可访问性描述。 *   在应用程序针对的每个平台上测试其可访问性功能。有关更多信息，请参阅测试可访问性。 总结 在本章中，您 *   了解了什么是可访问性 *   学习了为什么构建包容性应用程序很重要 *   了解了如何利用 .NET MAUI 功能 *   考虑了其他场景以及如何支持它们 *   查看了一些测试选项，以支持您构建可访问应用程序的旅程 在下一章中，您将 *   向看板添加一个小部件。 *   探索显示覆盖层时可用的不同选项。 *   探索如何为您的应用程序定义样式信息。 *   学习如何处理在亮色和暗色模式下运行的设备。 *   学习如何应用触发器来增强您的 UI。 *   探索如何为您的应用程序部分制作动画。 *   探索将触发器和动画结合使用时会发生什么。 源代码 本章的源代码可以在 GitHub 仓库中找到：[`https://github.com/Apress/Introducing-MAUI/tree/main/ch07`](https://github.com/Apress/Introducing-MAUI/tree/main/ch07)。 额外作业 选择您最喜欢且完全熟悉的应用程序之一，因为您知道它的布局以及如何使用它。然后继续 *   在手机上打开屏幕阅读助手。 *   尝试在此应用程序中导航。 *   更好的是，尝试用眼罩遮住您的视力，或者如果您戴眼镜，请摘下眼镜。尝试完全依赖屏幕阅读器。 *   也许尝试同样的操作，但修改设备字体缩放，看看应用程序是否能够处理文本大小的增加，或者是否甚至允许此选项。 目标是了解视力有限的用户在使用相同应用程序时的体验。记录应用程序做得好和做得不好的地方。这对您所有人来说都是一个非常好的学习练习！ 8. 高级 UI 概念 在本章中，您将为应用程序的用户提供通过使用覆盖层向创建的看板添加小部件的能力。您将通过定义常见的样式技术并处理亮色和暗色模式设备之间的差异来进一步增强此覆盖层。然后，您将踏上一段旅程，探索如何构建一个对用户来说感觉自然和有机的应用程序。最后，您将研究如何保持驱动有机外观和感觉的动画与您的业务逻辑代码清晰分离。 添加向看板添加小部件的能力 在第 6 章中，您创建了自己的 `BoardLayout` 和相关的 `FixedLayoutManager`，使您能够显示看板并添加了处理用户交互事件的能力。在本节中，您将在此基础上扩展，处理用户点击小部件 `Placeholder` 并让用户选择要添加到看板的小部件。 实现目标可能的方法 有几种方法可以实现此功能。有些更适合不同的场景，有些则纯粹是个人偏好。我鼓励您在开始这段旅程之前先了解您的目标，然后再确定哪种选项最适合您的需求。如果您只想向用户报告消息、捕获选择或甚至单个输入，那么您可以利用 .NET MAUI 提供的一些底层功能。`Page` 类提供了执行所讨论的三项功能的能力；它不能解决您的需求，但在许多应用程序中确实很有价值。Microsoft 文档提供了一组很好的参考示例，说明如何使用这些选项，网址为 [`https://learn.microsoft.com/dotnet/maui/user-interface/pop-ups`](https://learn.microsoft.com/dotnet/maui/user-interface/pop-ups)。让我们讨论一些确实能解决您需求的选项，然后决定您认为哪个最适合您的应用程序。 显示模态页面 到目前为止，在本书中，您只考虑了 `Shell` 如何在 `ContentPage` 之间提供导航。这是默认且最常见的场景。有时您可能希望显示一个阻塞页面，并且需要用户与其交互才能返回上一页。这种类型的页面或显示称为 *模态*。向用户显示某些内容并要求他们与之交互的场景可能是一个完美的场景。 为了在 .NET MAUI 中启用此功能，您需要在要显示的 `ContentPage` 上设置 `Shell.PresentationMode` 属性。例如， ``` ... ``` 然后，您可以使用为此页面配置的路由选项调用 `Shell.Current.GoToAsync` 方法，它将以模态方式呈现，而不是导航到它。 优点 *   将特定代码包含在内 缺点 *   处理返回结果时使代码流程复杂化 覆盖视图 有时实现此方法最直接的方法是向页面添加另一个视图，并通过编程方式更改其可见性，以给人一种显示模态页面的印象。 优点 *   减少页面创建的工作量 缺点 *   需要在调用视图/视图模型中编写特定代码 显示弹出窗口 .NET MAUI 目前没有对显示弹出窗口的显式支持；但是，.NET MAUI 运行的每个平台上都存在此功能。您可以自行实现显示弹出窗口的功能，但这会相当复杂。相反，.NET MAUI 社区工具包提供了一个 `Popup` 类，使您能够轻松地在应用程序中显示弹出窗口。 优点 *   将特定代码包含在内 *   提供简单的返回结果处理 有关如何使用工具包及其 `Popup` 类的进一步阅读，请参阅文档：[`https://learn.microsoft.com/dotnet/communitytoolkit/maui/views/popup`](https://learn.microsoft.com/dotnet/communitytoolkit/maui/views/popup)。 选择的方法 鉴于上述优缺点，您可能会猜测您将使用 `Popup` 类。不。让我们使用覆盖视图的方法。这主要是因为这将有助于向您介绍更多 .NET MAUI 特定的概念，我相信这些概念对于构建应用程序非常有价值。但是，对于您自己的工作，请使用最适合您场景的方法。我想强调的是，上述每个选项都能达到所需的结果。事实上，可能还有更多我没有涵盖的选项，如果您找到了，我很想听听。 添加您的覆盖视图 您需要向 `FixedBoardPage.xaml` 文件添加一个视图，该视图将向用户呈现向看板添加新小部件的选项。让我们打开该文件，并在 `Grid` 内部、`</layouts:BoardLayout>` 行下方添加以下代码： 代码添加导致两个新控件被添加到父 `Grid` 的子集合中：一个 `BoxView` 和一个 `Border`。添加 `BoxView` 是为了在应用程序的其余部分之上提供一个半透明覆盖层，而 `Border` 则呈现用于选择新小部件的内容。在 `BoardLayout` 之后添加它们意味着它将被渲染在 `BoardLayout` 之上。这种顺序称为 Z 索引，在大多数 .NET MAUI 应用程序中，布局由子项添加到其父项的顺序决定。这意味着控件添加得越晚，它们在视觉上出现的位置就越高。您可以通过使用 `ZIndex` 属性来修改此默认行为，该值越高，它们在视觉上出现的位置就越高。有了这些知识，您可以在新控件的 `IsVisible` 属性和视图模型上的属性之间添加绑定，以便您的视图模型可以控制您是否正在向看板添加小部件。让我们更新您的视图模型。 更新您的视图模型 由于您在上一章中打开了编译绑定，您现在会看到您的代码将无法编译，因为您尚未定义要绑定的属性。因此，打开 `FixedBoardPageViewModel.cs` 文件并进行以下添加。 将新属性和相关的支持字段添加到您的 `FixedBoardPageViewModel` 类中。 ``` private int addingPosition; private string selectedWidget; private bool isAddingWidget; private readonly WidgetFactory widgetFactory; public IList AvailableWidgets => widgetFactory.AvailableWidgets; public ICommand AddWidgetCommand { get; } public ICommand AddNewWidgetCommand { get; } public bool IsAddingWidget { get => isAddingWidget; set => SetProperty(ref isAddingWidget, value); } public string SelectedWidget { get => selectedWidget; set => SetProperty(ref selectedWidget, value); } ``` 使用新的 `WidgetFactory` 依赖项更新构造函数，并设置您已添加的新命令；更改以**粗体**显示。 ``` public FixedBoardPageViewModel( WidgetTemplateSelector widgetTemplateSelector, WidgetFactory widgetFactory) { WidgetTemplateSelector = widgetTemplateSelector; this.widgetFactory = widgetFactory; Widgets = new ObservableCollection(); AddWidgetCommand = new Command(OnAddWidget); AddNewWidgetCommand = new Command(index => { IsAddingWidget = true; addingPosition = index; }); } ``` 在前面的代码部分中，您将 `IsAddingWidget` 属性设置为 `true` 以显示覆盖视图，并且您还记录了索引变量，该变量是来自被点击的 `Placeholder` 的 `Position` 属性。 为 `AddWidgetCommand` 提供方法实现。 ``` private void OnAddWidget() { if (SelectedWidget is null) { return; } var widgetViewModel = widgetFactory.CreateWidgetViewModel(SelectedWidget); widgetViewModel.Position = addingPosition; Widgets.Add(widgetViewModel); IsAddingWidget = false; } ``` 希望您刚刚添加的大部分内容都感觉熟悉。最可能不熟悉的部分是最后的 `OnAddWidget` 方法。让我们更深入地研究一下这个实现。`SelectedWidget` 属性绑定到视图中的 `Picker`。您进行一些初始输入验证，以确保用户选择了要添加的小部件类型；否则，您将退出该方法。接下来，您使用新的依赖项（`widgetFactory`）为您创建一个视图模型。然后，您根据最初点击的占位符设置其 `Position`。然后，您将新创建的 `widgetViewModel` 添加到 `Widgets` 集合中，以便它可以更新 UI。最后，您将 `IsAddingWidget` 属性设置为 false，以便再次隐藏覆盖视图。 显示覆盖视图 现在您可以添加以编程方式显示 `Border` 的能力，该 `Border` 允许您的用户选择一个小部件并将其添加到看板。您已经在 `Placeholder` 和 `FixedLayoutManager` 类中提供了此功能的大部分内容，因此您只需将视图模型连接到这个功能即可。您也刚刚在视图模型中奠定了基础，所以让我们连接这些组件。再次打开 `FixedBoardPage.xaml` 文件，并添加以下**粗体**行： 如果您构建并运行您的应用程序，您可以看到一旦您创建了一个看板，您现在可以点击或单击 `Placeholder`，并观察到您的覆盖层显示。但是，您会注意到您的覆盖层没有背景，因此用户很难理解该做什么。您可以只设置 `Border` 控件的 `BackgroundColor`；但是，这可能会导致许多问题。例如，如果您将 `BackgroundColor` 固定为白色，而用户在其设备上切换到暗色模式，他们将获得相当不愉快的体验。图 8-1 显示了应用程序当前的外观并突出了这个问题。 ![](img/530210_1_En_8_Fig1_HTML.png) 一个小部件看板的屏幕截图。页面上有一个添加小部件框，带有“选择小部件”字段和一个预览部分。下面有一个添加小部件按钮。框周围有 6 处写着“点击添加小部件”的文本。整个面板被阴影覆盖。 图 8-1 应用程序显示覆盖层，用户体验不佳 让我们看看 .NET MAUI 如何提供样式化应用程序的能力，其中包括支持亮色和暗色模式。 样式化 .NET MAUI 提供了样式化应用程序的能力。.NET MAUI 中的样式化提供了许多优点： *   外观和感觉的集中定义 *   减少 XAML/代码中的冗长 *   样式继承 .NET MAUI 中的样式可以在许多不同级别定义，它们定义的位置对于理解它们将产生什么影响至关重要。它们定义的位置之间的两个关键区别可以被认为是 *   **全局**：这些样式被添加到应用程序的资源中。如果您打开 `App.xaml` 文件，您可以看到一个示例。以粗体显示的行显示包含样式的另一个文件 (`Styles.xaml`) 被加载到 `Application.Resources` 属性中。除非另有明确覆盖，否则这些样式适用于应用程序中的所有控件。 `<Application xmlns:="`[`http://schemas.microsoft.com/dotnet/2021/maui`](http://schemas.microsoft.com/dotnet/2021/maui)`"` ``` x:Class="WidgetBoard.App"> ``` *   **局部**：这些样式被添加到视图或页面资源属性中。以这种方式定义的样式将应用于定义它们的视图或页面的所有子控件。 您的全局示例引用了 `Styles.xaml` 文件。这是一个随新 .NET MAUI 项目一起提供的文件。 检查默认样式 您可以在 `Resources/styles.xaml` 下查看此文件。让我们看看此文件中 `Border` 的样式： 用于定义样式的 XAML 语法看起来与您到目前为止编写的 XAML 相当不同。让我们分解它以更好地理解它的含义。 TargetType 首先，在定义 `Style` 时，您必须定义 `TargetType`。此属性定义样式定义针对哪种类型的控件，因此适用于哪种类型的控件。仅设置 `TargetType` 属性来定义 `Style` 将应用于其定义范围内该类型的所有控件。这称为 *隐式样式*。如果您希望显式样式化控件，您还可以添加 `x:Key` 属性。这称为 *显式样式*。然后，您需要在任何希望使用您创建的此显式样式的控件上设置 `Style` 属性。您将在稍后的“创建样式”部分中创建一个显式样式。 ApplyToDerivedTypes 默认情况下，显式创建的样式适用于我刚刚介绍的 `TargetType` 属性中定义的类型。如果您希望允许派生类也继承此样式，您需要将 `ApplyToDerivedTypes` 属性设置为 `true`。 Setter 这是看起来和感觉与您之前编写的 XAML 相当不同的部分。由于您不是在创建控件，而是在定义它们的外观，因此您必须遵循此语法。让我们看下面的例子： 以上不是您会包含在应用程序中的样式，但是，作为一个例子，它允许您说 `Label` 控件的 `Style` 将把 `TextColor` 属性设置为 `Black`。既然您已经了解了 .NET MAUI 中构成样式的一些关键概念，那么让我们为您的覆盖层创建您自己的样式。 创建样式 让我们通过将以下内容添加到 `Styles.xaml` 文件中来查看实际操作。将其添加到现有 `<Style TargetType=="Border">` 条目下方。 以上看起来与已定义的默认 `Border` 样式非常相似，只是添加了 `BackgroundColor` 设置器。 同样值得注意的是，您只需要设置您希望从隐式样式更改的值。因此，您的显式样式可以简化为 `Stroke`、`StrokeShape` 和 `StrokeThickness` 属性都将从隐式全局样式中继承。这提供了另一种减少需要编写的代码量的好方法。 现在您可以在您的应用程序中使用此样式。打开 `FixedBoardPage.xaml` 文件，并将以下行添加到您的 `Border` 元素中（更改以**粗体**显示）： ``` 这将使您的覆盖层现在看起来好多了，因为它不再是透明的。另外，考虑将 `HorizontalOptions`、`VerticalOptions` 和 `Padding` 属性移到样式定义中。图 8-2 显示了覆盖层现在看起来好多了。 ![](img/530210_1_En_8_Fig2_HTML.png) 一个小部件看板的屏幕截图。页面上有一个添加小部件框，带有“选择小部件”字段和一个预览部分。下面有一个添加小部件按钮。添加小部件框处于活动状态，背景较亮，而屏幕的其他元素处于非活动状态。框周围有 6 处写着“点击添加小部件”的文本。 图 8-2 背景清晰得多的覆盖层 但是，您在这里所做的是被认为是糟糕的实践！您在样式定义中硬编码了 `Border` 控件的 `BackgroundColor`，因此您的应用程序在亮色模式下运行的设备上看起来很棒。但是，一旦用户切换到暗色模式，他们将看到一个刺眼的白色边框。使用固定值的后果可能包括文本或内容完全从应用程序中消失。想象一下，文本颜色在暗色模式下切换为白色，而您将覆盖视图的背景硬编码为白色，因此用户将在屏幕上看不到任何文本。这将导致糟糕的用户体验。.NET MAUI 提供了处理设备可以运行的不同模式的能力。 AppThemeBinding 这是一个非常有价值的概念。它允许您根据应用程序运行的设备是设置为亮色还是暗色模式来定义不同的值。以您之前创建的 `OverlayBorderStyle` 为例，您可以修改 `BackgroundColor` 的 `Setter` 为 ``` 现在，如果用户在暗色模式下运行，边框覆盖层将是黑色的，文本将是可见的。您只需要将 `AppThemeBinding` 应用于需要在亮色和暗色模式之间进行视觉区分的属性。这通常适用于所有 `Brush`/`Color` 属性；但是，您可以决定更改 `Border` 控件的 `StrokeThickness`，例如。 进一步阅读 值得注意的是，本书仅限于介绍 XAML 中的样式选项。但是，.NET MAUI 确实支持基于 CSS 的样式表。请访问 [`https://docs.microsoft.com/dotnet/maui/user-interface/styles/css`](https://docs.microsoft.com/dotnet/maui/user-interface/styles/css)。 触发器 .NET MAUI 提供了一个称为触发器的概念。它们使您能够进一步增强视图对视图模型更改的响应方式。您被赋予定义操作的能力，这些操作可以根据事件或数据更改来修改 UI 的外观。触发器为我们提供了另一种更改用于添加新小部件的边框覆盖层可见性的方法。初始工作短期内看起来会更冗长，但请耐心等待——它将带来更好的结果！ 有几种不同类型的触发器可以附加到控件上，每种都有不同的功能级别。您将简要了解它们，然后深入研究您的场景所需的那个。 *   `Trigger`：`Trigger` 表示一个触发器，当指定的属性满足指定的条件时，它会应用属性值或执行操作。 *   `DataTrigger`：`DataTrigger` 表示一个触发器，当绑定的数据满足指定的条件时，它会应用属性值或执行操作。Binding 标记扩展用于监视指定的条件。 *   `EventTrigger`：`EventTrigger` 表示一个触发器，它响应事件应用一组操作。与 `Trigger` 不同，`EventTrigger` 没有状态终止的概念，因此一旦触发事件的条件不再为真，操作将不会被撤消。 *   `MultiTrigger`：`MultiTrigger` 表示一个触发器，当满足一组条件时，它会应用属性值或执行操作。在应用 Setter 对象之前，所有条件都必须为真。 创建 DataTrigger 在本章中，您添加了覆盖层 `Border` 控件，并且目前通过直接绑定到 `IsVisible` 属性来更改其可见性。您可以使用 `DataTrigger` 以不同的方式编写此代码。让我们打开 `FixedBoardPage.xaml` 文件，并将 `Border` 控件修改为以下内容： 请注意，`Trigger` 的语法与 `Style` 非常相似。您还会注意到，它看起来比您原来的简单绑定方法冗长得多。如果您只是想控制控件的 `IsVisible` 属性，在我看来，触发器是多余的。但是，您不会就此止步，所以请耐心等待。首先，让我们分解您添加的内容，然后看看如何增强它。 首先，您将 `IsVisible` 属性绑定修改为 `false`。这是您视图可见性的初始状态。 ``` IsVisible="False" ``` 接下来，您将 `DataTrigger` 添加到 `Border.Triggers` 属性。 ``` 与样式非常相似，您定义了 `DataTrigger` 适用的控件类型。您还将 `Binding` 属性设置为绑定到视图模型上的 `IsAddingWidget` 属性。最后，您将 `Value` 属性设置为 `true`。这一切意味着，当 `IsAddingWidget` 属性值设置为 `true` 时，`DataTrigger` 的内容将被应用。 这将您引向最终的更改，即设置器。 ``` 重复一遍，所有这一切都相当冗长，直到您考虑到您可以定义在进入/退出状态时可以执行的操作。 EnterActions 和 ExitActions 作为简单地定义在 `IsAddingWidget` 属性值变为 true 时要设置的属性值的替代方法，就像您之前的示例一样，您可以定义当值进入或退出特定状态时将执行的操作。这到底意味着什么？让我们看一个例子。您可以将前面示例中的触发器用法重写为 鉴于上述情况，您可以说明以下内容：当 `Binding` 中的属性 (`IsAddingWidget`) 进入 `Value` 中定义的状态 (`True`) 时，将执行 `EnterActions`。当 `Binding` 中的属性 (`IsAddingWidget`) 退出 `Value` 中定义的状态 (`False`) 时，将执行 `ExitActions`。您现在需要为这些场景定义一个要执行的操作。 创建 TriggerAction .NET MAUI 提供了 `TriggerAction<T>` 基类，它允许您定义将在进入或退出场景中执行的操作。这使您能够构建更复杂的行为，可以在值更改时执行。创建触发器操作时，您可以使用 .NET MAUI 提供的基类 `TriggerAction<T>`，然后您需要重写 `Invoke` 方法。正是这个方法定义了当值更改时将执行什么操作。让我们创建您自己的可以使用的操作。 创建 ShowOverlayTriggerAction 首先，您需要找到一个位置来放置此操作。在根项目中创建一个名为 `Triggers` 的新文件夹，然后添加一个名为 `ShowOverlayTriggerAction``.cs` 的新类文件。然后您可以添加以下代码： ``` public class ShowOverlayTriggerAction : TriggerAction { public bool ShowOverlay { get; set; } protected override void Invoke(VisualElement sender) { sender.IsVisible = ShowOverlay; } } ``` 这段代码现在做不了太多事情。它只会在值更改时更改它所附加的控件的 `IsVisible` 属性。现在您需要将其附加到您的 `AddWidgetFrame` 控件。 使用 ShowOverlayTriggerAction 您现在可以添加在首次向控件添加 `DataTrigger` 时留下的要执行的操作部分。修改 `FixedBoardPage.xaml` 文件中的代码，更改以**粗体**显示。 现在可以这样解释：当 `IsAddingWidget` 属性值更改为 `true` 时，将调用一个 `ShowOverlayTriggerAction`，其 `ShowOverlay` 设置为 `true`。这将导致 `AddWidgetFrame` 控件变为可见。然后，当 `IsAddingWidget` 属性值更改为 `false` 时，将调用一个 `ShowOverlayTriggerAction`，其 `ShowOverlay` 设置为 `false`。这将导致 `AddWidgetFrame` 控件变为不可见。同样值得注意的是，您可以在样式中定义触发器，这意味着这种类型的功能可以多次重用，而无需复制代码。让我们暂时暂停触发器的学习，看看如何在 .NET MAUI 中为控件制作动画。然后，您将返回并将触发器和动画结合起来，真正展示您刚刚创建的操作的强大功能。 进一步阅读 您只是触及了触发器可以实现的功能的表面。我建议查看 Microsoft 文档，以了解触发器的更多有用方式：[`https://learn.microsoft.com/dotnet/maui/fundamentals/triggers`](https://learn.microsoft.com/dotnet/maui/fundamentals/triggers)。 动画 考虑到动画的动态特性，这感觉像是一个在印刷品中很难展示的话题，但这是我最喜欢的话题之一，所以我会尽力展示它。动画为您提供了构建块，使您的应用程序感觉更自然和有机。.NET MAUI 提供了两种主要方式来对任何 `VisualElement` 执行动画。您将了解每种方法以及如何使用它们构建一些动画。 基本动画 .NET MAUI 附带了一组通过扩展方法可用的预构建动画。这些方法提供了在一段时间内旋转、平移、缩放和淡入淡出 `VisualElement` 的能力。这些方法中的每一个都有一个 *To* 后缀，例如 `ScaleTo`。值得注意的是，每个动画方法都是异步的，因此如果您想知道它们何时完成，则需要等待它们。动画方法的完整列表如下： 方法 | 描述 | | --- | --- | --- | --- | --- | `FadeTo` | 动画化 `VisualElement` 的 `Opacity` 属性 | `RelScaleTo` | 对 `VisualElement` 的 `Scale` 属性应用动画增量增加或减少 | `RotateTo` | 动画化 `VisualElement` 的 `Rotation` 属性 | `RelRotateTo` | 对 `VisualElement` 的 `Rotation` 属性应用动画增量增加或减少 | `RotateXTo` | 动画化 `VisualElement` 的 `RotationX` 属性 | `RotateYTo` | 动画化 `VisualElement` 的 `RotationY` 属性 | `ScaleTo` | 动画化 `VisualElement` 的 `Scale` 属性 | `ScaleXTo` | 动画化 `VisualElement` 的 `ScaleX` 属性 | `ScaleYTo` | 动画化 `VisualElement` 的 `ScaleY` 属性 | `TranslateTo` | 动画化 `VisualElement` 的 `TranslationX` 和 `TranslationY` 属性 | 您在上一节中添加的覆盖视图只是根据您创建的 `IsVisible` 绑定立即显示和立即消失。如果您将覆盖层从无到有动画化到所需大小会怎样？现在不用担心将此代码添加到您的应用程序中。您将在“结合触发器和动画”部分中查看一些示例，然后将其添加到 Visual Studio 中。不立即添加的主要原因是因为动画 API 依赖于直接访问视图相关信息，这打破了 MVVM 模式。但是，一旦您了解了如何制作动画，您可以将此学习成果添加到您的 `ShowOverlayTriggerAction` 实现中。 动画化 `VisualElement` 的代码出奇地少，如下例所示： ``` AddWidgetFrame.Scale = 0; await AddWidgetFrame.ScaleTo(1, 500); ``` 首先，您确保 `AddWidgetFrame` 的 `Scale` 为 0，然后您调用 `ScaleTo`，告诉它在 500 毫秒内增长到 `Scale` 为 1（即 100%）。除了以 *Rel* 开头的方法之外，所有预构建的动画方法都针对 `VisualElement` 的现有值执行动画（例如，对于 `ScaleTo`，它将从现有的 `Scale` 属性值开始更改）。这意味着如果现有属性和提供给该方法的值相同，则完全可能不会发生动画。 组合基本动画 完全可以将基本动画组合起来以提供更复杂的动画。有两种主要方法可以实现这一点。 链式动画 您可以将动画链接成一个序列。这里一个常见的例子是提供瓷砖被翻转并给用户 3D 效果的外观。链接动画时的关键细节是您需要等待每个动画方法调用，以确保一个动画在下一个开始之前完成。 ``` await frame.RotateXTo(90, 100); frame.Content.IsVisible = tileViewModel.IsSelected; await frame.RotateXTo(0, 100); ``` 并发动画 与链接类似，您可以通过简单地不等待每个方法调用或等待所有调用来并发执行多个动画。 ``` AddWidgetFrame.Scale = 0; AddWidgetFrame.IsVisible = true; AddWidgetFrame.Opacity = 0; await Task.WhenAll( AddWidgetFrame.FadeTo(1), AddWidgetFrame.ScaleTo(1, 500)); ``` 事实上，这个动画看起来非常适合您在 `ShowOverlayTriggerAction` 实现中的实际实现。 取消动画 为用户提供取消动画的能力可能是一个非常有价值的功能。通常在应用程序中，主要是游戏中，动画会在操作完成时显示。如果阻塞，这样的动画可能会让用户感到厌烦，尤其是当相同的动画频繁重复时。因此，一种常见的模式是当用户点击正在动画化的控件时，它会取消动画。 如果您想取消动画，您可以在正在动画化的 `VisualElement` 上调用 `CancelAnimations` 扩展方法。 ``` AddWidgetFrame.CancelAnimations(); ``` 缓动函数 动画通常会随着计算机随时间改变值而机械地移动。缓动函数允许您摆脱这些值的线性更新，以提供更有机和自然的运动。.NET MAUI 提供了大量预构建的缓动函数，如果您真的愿意，甚至可以构建自己的缓动函数。让我们看看 .NET MAUI 开箱即用提供的选项： 缓动函数 | 描述 | | --- | --- | --- | --- | --- | `BounceIn` | 在动画开始时弹跳 | `BounceOut` | 在动画结束时弹跳 | `CubicIn` | 缓慢加速动画 | `CubicInOut` | 在动画开始时加速，在动画结束时减速 | `CubicOut` | 快速减速动画 | `Linear` | 使用恒定速度，是默认的缓动函数 | `SinIn` | 平滑加速动画 | `SinInOut` | 在动画开始时平滑加速，在动画结束时平滑减速 | `SinOut` | 平滑减速动画 | `SpringIn` | 导致动画在接近结束时非常快速地加速 | `SpringOut` | 导致动画在接近结束时快速减速 | 作为一般指南，以 *In* 后缀结尾的缓动函数将缓慢启动动画，并在接近完成时加速。以 *Out* 后缀结尾的缓动函数将快速启动，并在接近结束时减速。 复杂动画 .NET MAUI 提供了 `Animation` 类。这使您能够定义复杂的动画序列。事实上，您在“基本动画”部分中介绍的预构建动画是使用 .NET MAUI 代码中的此类构建的。使用此类，可以动画化 `VisualElement` 的任何视觉属性；例如，您可以动画化 `BackgroundColor` 或 `TextColor` 的变化。`Animation` 类提供了定义简单动画到真正复杂动画的能力。快速了解一下如何实现 `ScaleTo` 动画，以了解该类提供了什么。 重新创建 ScaleTo 动画 您还可以使用以下代码为您的 `AddWidgetFrame` 控件制作缩放动画： ``` public void ScaleTo() { var animation = new Animation(v => AddWidgetFrame.Scale = v, 0, 1); animation.Commit(AddWidgetFrame, "ScaleTo"); } ``` 创建 `Animation` 类的实例时，您提供以下参数： ``` v => AddWidgetFrame.Scale = v ``` 这是 `callback` 参数，它允许您定义在动画期间设置哪个属性。下一个参数是 `start`。这是将传递给您在第一个参数中定义的回调 lambda 的起始值。在您的示例中，您将其设置为 0，这意味着 `AddWidgetFrame` 控件将不可见，因为它的缩放比例为 0。您传入的最后一个参数是 `end`。这是将传递给回调 lambda 的结果值。 只有在调用 `Commit` 方法时，动画才会开始。此方法还允许您定义动画应该持续多长时间以及多久调用一次您定义的回调参数。 ``` animation.Commit(AddWidgetFrame, "ScaleTo", length: 2000); ``` 此代码显示了您可以在 .NET MAUI 中创建的最简单的动画类型。完全有可能创建更复杂的动画。为此，您需要创建一个动画，然后添加子动画以定义每个属性的更改以及动画中的不同序列。 创建橡皮筋动画 作为如何构建复杂动画的示例，我想向您展示我最喜欢的动画之一，橡皮筋动画。此动画模拟 `VisualElement` 被水平拉动，然后松开，然后像橡皮筋一样弹回其原始形状。图 8-3 显示了它的外观，尽管是动态的。 ![](img/530210_1_En_8_Fig3_HTML.png) 一个包含 7 帧文本的屏幕截图，每行文本的字体大小不同，文本内容为“Widget Board”。 图 8-3 您将要构建的动画中的不同帧 让我们使用您在上一节中获得的理解，用 `Animation` 类构建动画。 ``` public void Rubberband(VisualElement view) { var animation = new Animation(); animation.Add(0.00, 0.30, new Animation(v => view.ScaleX = v, 1.00, 1.25)); animation.Add(0.00, 0.30, new Animation(v => view.ScaleY = v, 1.00, 0.75)); animation.Add(0.30, 0.40, new Animation(v => view.ScaleX = v, 1.25, 0.75)); animation.Add(0.30, 0.40, new Animation(v => view.ScaleY = v, 0.75, 1.25)); animation.Add(0.40, 0.50, new Animation(v => view.ScaleX = v, 0.75, 1.15)); animation.Add(0.40, 0.50, new Animation(v => view.ScaleY = v, 1.25, 0.85)); animation.Add(0.50, 0.65, new Animation(v => view.ScaleX = v, 1.15, 0.95)); animation.Add(0.50, 0.65, new Animation(v => view.ScaleY = v, 0.85, 1.05)); animation.Add(0.65, 0.75, new Animation(v => view.ScaleX = v, 0.95, 1.05)); animation.Add(0.65, 0.75, new Animation(v => view.ScaleY = v, 1.05, 0.95)); animation.Add(0.75, 1.00, new Animation(v => view.ScaleX = v, 1.05, 1.00)); animation.Add(0.75, 1.00, new Animation(v => view.ScaleY = v, 0.95, 1.00)); animation.Commit(view, "RubberbandAnimation", length: 2000); } ``` 是的，我知道这看起来与您之前构建的动画非常不同。让我们解构那些感觉陌生的部分。 ``` animation.Add(0.00, 0.30, new Animation(v => view.ScaleX = v, 1.00, 1.25)); animation.Add(0.00, 0.30, new Animation(v => view.ScaleY = v, 1.00, 0.75)); ``` 上面的两行定义了动画中的第一个过渡。您看到 `ScaleX` 属性将从 1.00 (100%) 变为 1.25 (125%)，而 `ScaleY` 属性将从 1.00 (100%) 变为控件当前大小的 0.75% (75%)。这提供了视图被拉伸的外观。对您来说，关键的新部分是使用了 `Add` 方法以及前两个参数。这允许您将第三个参数中定义的动画作为子动画添加到它被添加到的动画中。结果是，当您 `Commit` 主动画时，所有子动画将根据您在这两个第一个参数中定义的顺序执行。让我们介绍这些参数的含义。第一个参数是 `beginAt` 参数。这决定了在整体动画序列中，正在添加的子动画何时开始。因此，在您的第一行示例中，您定义了 0.00，这意味着它将在动画开始时立即开始。第二个参数是 `finishAt` 参数。这决定了在整体动画序列中，正在添加的子动画何时结束。因此，在您的第一行示例中，您定义了 0.30，这意味着它将在动画序列的 30% 处结束。`beginAt` 和 `finishAt` 参数都应作为 0 到 1 之间的值提供，并被视为整体动画序列中的百分比。您还会注意到，我倾向于即使它们是 0 也包含小数位；这确实使阅读动画序列更容易，因为它确保所有代码都以相同的方式缩进。最后，您像以前一样调用 `Commit` 方法来开始动画序列。既然您已经介绍了构建动画以及使用它们的一些可能示例，那么让我们将它们与您的触发器知识结合起来，真正使您的 `AddWidgetFrame` 在可见时看起来很棒。 结合触发器和动画 动画是一个非常强大的工具，但它们需要视图知识。这就是拥有从触发器触发它们的能力使您能够坚持 MVVM 方法并保持视图和视图模型清晰分离的地方。既然您已经介绍了如何将动画应用于您的覆盖视图，并研究了通过使用触发器将视图与视图模型分离，那么您可以将两者结合起来以触发动画并保持分离。 让我们回到 `ShowOverlayTriggerAction.cs` 文件，并从“并发动画”部分添加动画（更改以**粗体**显示）。 ``` namespace WidgetBoard.Triggers; public class ShowOverlayTriggerAction : TriggerAction { public bool ShowOverlay { get; set; } protected async override void Invoke(VisualElement sender) { if (ShowOverlay) { sender.Scale = 0; sender.IsVisible = true; sender.Opacity = 0; await Task.WhenAll( sender.FadeTo(1), sender.ScaleTo(1, 500, Easing.SpringOut)); } else { await sender.ScaleTo(0, 500, Easing.SpringIn); sender.Opacity = 0; sender.IsVisible = false; } } } ``` 现在，当 `ShowOverlay` 属性值更改时，触发器操作提供了两个关键的视觉变化。当属性变为 `true` 时，`AddWidgetFrame` 控件将在 250 毫秒内淡入，并在 500 毫秒内从 0 缩放到 1。您还使用了 `Easing.SpringOut` 选项，为动画中的变化提供了稍微更流畅的感觉。当 `ShowOverlay` 变为 `false` 时，您只需反转缩放动画以显示它缩小。一旦动画完成，您就确保该控件不再可见。这就结束了关于触发器和动画的章节。您已经看到了它们如何帮助简化您创建的视图和视图模型，同时提供一些非常棒的功能，使您的应用程序充满活力。我建议您运行一下应用程序，观察动画的实际效果，遗憾的是我们无法在印刷品中展示这一功能。 总结 在本章中，您 *   提供了向看板添加小部件的能力 *   介绍了显示覆盖层时可用的不同选项 *   探索了如何为您的应用程序定义样式信息 *   学习了如何处理在亮色和暗色模式下运行的设备 *   学习了如何应用触发器来增强您的 UI *   介绍了如何为您的应用程序部分制作动画 *   探索了将触发器和动画结合使用时会发生什么 在下一章中，您将 *   了解不同类型的本地数据。 *   发现 .NET MAUI 在本地文件存储位置方面提供了什么，以及何时使用每个位置。 *   了解数据库技术并应用两种不同的选项。 *   修改您的应用程序以保存和加载用户创建的看板。 *   了解用于存储少量数据或偏好的选项。 *   添加记录最后打开的看板的能力。 *   了解用于安全存储少量数据或 SecureStorage 的选项。 源代码 本章的源代码可以在 GitHub 仓库中找到：[`https://github.com/Apress/Introducing-MAUI/tree/main/ch08`](https://github.com/Apress/Introducing-MAUI/tree/main/ch08)。 额外作业 我认为您可以将这些动画提升到另一个水平，真正让您的应用程序充满活力！尝试以下可能的扩展！ 为 BoxView 覆盖层制作动画 您已经添加了一个动画来呈现您的 `Border` 以及其中的小部件选择详细信息。一个很好的进一步增强是也为您用作半透明覆盖层的 `BoxView` 制作动画。我个人认为一个漂亮的 `FadeTo` 动画会效果很好，但我很想知道什么对您最有效。 为新小部件制作动画 为了真正让应用程序充满活力，您可以考虑在将每个小部件添加到看板时为其制作动画。您在 `BoardLayout.xaml.cs` 文件中有 `Widgets_ChildAdded` 方法，您在其中设置了 `Position`。您可以考虑扩展此方法实现，也为新小部件制作动画。也许您可以使新小部件像您的 `Border` 呈现方式一样放大。 第三部分 幕后 9. 本地数据 在本章中，您将了解不同类型的本地数据，它们最适合用于什么，以及如何在您的应用程序中应用它们。这些选项将包括理解何时何地存储需要保密的数据。您将修改您的应用程序以存储用户创建的看板，以便它们可以显示在滑出菜单中并且也可以被打开。您还将记录最后打开的看板，以便在返回应用程序时将此看板呈现给用户。 什么是本地数据？ 在构建应用程序时，无论它是针对单个平台还是多个平台，您很可能需要存储一些关于应用程序状态的数据。您需要存储的数据类型可能不同，从存储“简单”设置、缓存文件/数据，甚至在本地数据库中存储完整的数据集。这些类型的数据称为 *本地数据*，因为它们存在于您的应用程序运行的设备上。来自远程端点的数据称为 *远程数据*，这将在第 10 章中介绍。 .NET MAUI 在您想要在设备上本地存储数据时提供了多种选项。每个选项都更适合特定的目的和数据大小。以下是这些选项的简要概述： *   **文件系统**：通过文件系统访问将松散的文件直接存储在设备上 *   **数据库**：将数据存储在针对访问进行了优化的文件中 *   **偏好设置**：以键值对的形式存储数据 *   **安全存储**：像偏好设置一样以键值对的形式存储数据，但将它们存储在设备上的安全位置 文件系统 .NET MAUI 为其支持的多个平台提供了一些有用的抽象。其中一个抽象是 `FileSystem` 帮助类。它来自旧的 Xamarin.Essentials 库，现在已成为 .NET MAUI 的核心部分。它允许您获取有用的信息位，以帮助处理涉及文件系统的常见任务。让我们看看 `FileSystem` 类为您提供的属性，因为它有助于了解何时应该使用它们以及用于什么类型的数据。 缓存目录 您不需要缓存本书中构建的应用程序的任何部分；但是，我觉得这是一个值得提及的有价值的信息。此属性使您能够获得存储缓存数据的最合适位置。您可以在此目录中存储任何类型的数据。通常，当您希望将数据持久化比仅将其保存在内存中更长时间时，您会存储它。您的应用程序不应依赖这些数据来运行，因为操作系统可以并且将会清除此存储。 应用程序数据目录 `AppDataDirectory` 属性提供应用程序的顶级目录，用于存储任何文件。这些文件会随着操作系统同步框架进行备份。此属性正是您在下一节中创建和打开数据库文件时需要使用的。那么，让我们设置您需要的部分。 `FileSystem` 帮助类提供了一组静态属性，这意味着您可以简单地编写 ``` var appDataDirectory = FileSystem.AppDataDirectory; ``` 但是，正如您在本书中已经发现的，它不太适合单元测试。相反，您可以依赖 `IFileSystem` 接口，并将 .NET MAUI 实现注册到您的应用程序构建器。让我们打开您的 `MauiProgram.cs` 文件，并将以下行添加到 `CreateMauiApp` 方法中： ``` builder.Services.AddSingleton(FileSystem.Current); ``` 这将把 `FileSystem.Current` 属性注册为 `IFileSystem` 接口，因此无论何时您声明您的类依赖于 `IFileSystem`，它们都将获得 `FileSystem.Current` 实例。既然您已经介绍了 `FileSystem` 并准备好创建您的数据库文件，您可以了解 .NET MAUI 中的数据库访问。 数据库 数据库是组织起来的数据集合。在数据库中，数据被组织或结构化为由行和列组成的表。数据库比将数据存储在文件中要好得多。索引数据的能力使其更易于查询和操作。有不同类型的数据库，从关系数据库到分布式数据库、云数据库和 NoSQL 数据库。在本章中，您将重点介绍关系数据库和 NoSQL 数据库。我构建的每个应用程序都需要某种形式的数据库，我怀疑您将要构建的大多数应用程序也需要一个。当您需要将数据链接在一起或以有效的方式过滤和排序数据时，数据库确实提供了价值。 在您的应用程序中，您将提供保存看板并返回用户创建的看板列表的能力。为了稍微抽象一下，您将使用存储库模式。您还将提供存储小部件放置位置的能力，以便用户在重新加载看板时能够记住它们。图 9-1 显示了您将要创建的数据库的实体关系图。 ![](img/530210_1_En_9_Fig1_HTML.jpg) 看板和看板小部件两个块之间关系的图示。1. 看板块包括 ID、列数和行数（int 数据类型）以及名称（string 数据类型）。2. 看板小部件块包括 ID、位置和看板 ID（int 数据类型）以及小部件类型（string 数据类型）。 图 9-1 数据库模型的实体关系图 存储库模式 存储库模式允许您隐藏应用程序中处理创建、读取、更新和删除（也称为 CRUD）实体的所有逻辑。通过使用此模式，您可以将有关如何加载、保存实体等的所有知识保存在一个地方。这样做的好处是，如果您想完全更改数据的加载位置，您只需要更改存储库内部的实现。它还允许您在想要执行诸如单元测试之类的事情时提供模拟实现，并且您不想依赖实际存在的数据库。 让我们添加一个名为 `Data` 的新文件夹，然后为您的存储库添加一个接口到该文件夹，命名为 `IBoardRepository`。将代码更改为如下所示： ``` using WidgetBoard.Models; namespace WidgetBoard.Data; public interface IBoardRepository { void CreateBoard(Board board); void CreateBoardWidget(BoardWidget boardWidget); void DeleteBoard(Board board); IReadOnlyList ListBoards(); Board LoadBoard(int boardId); void UpdateBoard(Board board); } ``` 既然您已经定义了接口，您可以更新您的应用程序代码库，以便在加载和保存看板时使用此接口。 创建看板 第一个要更新的地方是您的 `BoardDetailsPageViewModel` 类，它提供了创建新看板的支持。打开该类并进行以下修改。 添加一个新的 `IBoardRepository` 字段。 ``` private readonly IBoardRepository boardRepository; ``` 为 `boardRepository` 字段分配一个有效实例；修改以**粗体**显示。 ``` public BoardDetailsPageViewModel( ISemanticScreenReader semanticScreenReader, IBoardRepository boardRepository) { this.semanticScreenReader = semanticScreenReader; this.boardRepository = boardRepository; SaveCommand = new Command( () => Save(), () => !string.IsNullOrWhiteSpace(BoardName)); } ``` 在保存时使用 `boardRepository` 字段；修改以**粗体**显示。 ``` private async void Save() { var board = new Board { Name = BoardName, NumberOfColumns = NumberOfColumns, NumberOfRows = NumberOfRows }; this.boardRepository.CreateBoard(board); semanticScreenReader.Announce($"A new board with the name {BoardName} was created successfully."); await Shell.Current.GoToAsync( "fixedboard", new Dictionary { { "Board", board} }); } ``` 列出您的看板 在前面的章节中，您只是添加了一个固定看板，并将其添加到 `AppShellViewModel` 类中的 Boards 集合中。现在您将修改它，以便它能够由用户创建并存储在数据库中的看板填充。打开 `AppShellViewModel.cs` 文件并进行以下更改。 为您的 `IBoardRepository` 添加一个字段。 ``` private readonly IBoardRepository boardRepository; ``` 修改您的构造函数以使用 `IBoardRepository` 作为依赖项。 ``` public AppShellViewModel( IBoardRepository boardRepository) { this.boardRepository = boardRepository; } ``` 加载看板列表并填充您的集合。 ``` public void LoadBoards() { var boards = this.boardRepository.ListBoards(); foreach (var board in boards) { Boards.Add(board); } } ``` 您还需要进行一项更改，以允许您的 `AppShellViewModel` 类实际加载看板。您需要挂钩到 .NET MAUI 中适用于页面的一些生命周期事件。`AppShell` 继承自 `Page`，这意味着您可以完全访问这些生命周期事件。您现在关心的特定事件是 `OnAppearing` 事件。当您的页面显示在屏幕上时，会调用它。`OnAppearing` 方法可以在页面的生命周期内被多次调用，因此建议使您的方法具有幂等性，或者检查它是否之前被调用过，以防止在第二次调用时出现奇怪的行为。`OnAppearing` 是您场景的一个很好的选择，因为它会导致您的代码在每次视图出现时执行；这可以是每次您的飞出菜单打开时。这为您提供了每次用户打开飞出菜单时刷新看板列表的能力。它适合您的场景的主要原因是您将从本地数据库加载数据，并且要加载的看板数量有限，因此速度会很快。在从外部 Web 服务加载的场景中，执行它可能需要更多时间，因此您可能希望保持一定级别的缓存，并防止每次视图出现时都调用 Web 服务。在这种情况下，以及可能在 .NET MAUI 应用程序中最典型的场景中，更好的选择是使用 `OnNavigatedTo` 方法。 让我们打开您的 `AppShell.xaml.cs` 文件并使用此生命周期方法。 ``` protected override void OnAppearing() { base.OnAppearing(); ((AppShellViewModel)BindingContext).LoadBoards(); } ``` 当方法被调用时，您使用视图模型上新添加的 `LoadBoards` 方法。您挂钩到此生命周期事件的主要原因是在您最终尝试在 `LoadBoards` 方法中导航到最后使用的看板时，您需要确保应用程序已开始渲染；否则导航将失败。 加载看板 到目前为止，您一直依赖于将 `Board` 传递给 `FixedBoardPageViewModel` 并显示其详细信息。如果您要在系统中列出所有看板时加载所有看板及其关联的 `BoardWidgets`，加载过程将变得相当低效，因此您需要分两步完成：首先，像上一节那样列出看板；其次，在视图模型中加载看板。这将是一个稍微复杂的过程，所以让我们逐步进行。打开 `FixedBoardPageViewModel.cs` 文件并进行以下更改 添加以下字段来存储加载的看板和执行加载的存储库： ``` private Board board; private readonly IBoardRepository boardRepository; ``` 在您的构造函数中，添加看板存储库依赖项并分配给新创建的字段。更改以**粗体**显示。 ``` public FixedBoardPageViewModel( WidgetTemplateSelector widgetTemplateSelector, WidgetFactory widgetFactory, IBoardRepository boardRepository) { WidgetTemplateSelector = widgetTemplateSelector; this.widgetFactory = widgetFactory; this.boardRepository = boardRepository; Widgets = new ObservableCollection(); AddWidgetCommand = new Command(OnAddWidget); AddNewWidgetCommand = new Command(index => { IsAddingWidget = true; addingPosition = index; }); } ``` 现在让我们在您的 `ApplyQueryAttributes` 方法中加载 `Board`。更改以**粗体**显示。 ``` public void ApplyQueryAttributes(IDictionary query) { var boardParameter = query["Board"] as Board; board = boardRepository.LoadBoard(boardParameter.Id); BoardName = board.Name; NumberOfColumns = board.NumberOfColumns; NumberOfRows = board.NumberOfRows; foreach (var boardWidget in board.BoardWidgets) { var widgetViewModel = widgetFactory.CreateWidgetViewModel(boardWidget.WidgetType); widgetViewModel.Position = boardWidget.Position; Widgets.Add(widgetViewModel); } } ``` 接下来，添加保存小部件在看板上的位置的能力。 ``` private void SaveWidget(IWidgetViewModel widgetViewModel) { var boardWidget = new BoardWidget { BoardId = board.Id, Position = widgetViewModel.Position, WidgetType = widgetViewModel.Type }; boardRepository.CreateBoardWidget(boardWidget); } ``` 上述方法将创建一个新的 `BoardWidget` 模型类，并将其保存到数据库中。 最后，您需要调用 `SaveWidget` 方法。出于您的应用程序的目的，您将提供一个自动保存功能，因此每次将小部件添加到看板时，您都会立即将其保存到数据库。为了实现这一点，您只需将**粗体**行添加到您的 `AddWidget` 方法中。 ``` private void OnAddWidget() { if (SelectedWidget is null) { return; } var widgetViewModel = widgetFactory.CreateWidgetViewModel(SelectedWidget); widgetViewModel.Position = addingPosition; Widgets.Add(widgetViewModel); SaveWidget(widgetViewModel); IsAddingWidget = false; } ``` 您还不能运行您的代码，因为您还没有 `IBoardRepository` 接口的实现，所以让我们看看两种不同的数据库选项，它们将允许您为 `IBoardRepository` 提供实现。 SQLite SQLite 是一个轻量级的跨平台数据库，已成为在移动应用程序中提供数据库支持的首选方案。数据库本地存储在设备文件系统上的单个文件中。Android 和 iOS 原生支持 SQLite；但是，它们需要通过 C++ 进行访问。有几个围绕原生 SQLite 引擎的 C# 包装器，.NET 开发人员可以使用。最流行的选择是名为 SQLite-net 的 C# 包装器。 安装 SQLite-net 为了安装和使用 Sqlite-net，您需要安装名为 *Sqlite-net-pcl* 的 NuGet 包。您可能会注意到 NuGet 包名称中额外的 *-pcl* 后缀，并感到困惑。这是 Xamarin.Forms 应用程序中使用的旧技术的产物。该名称已被保留，但不用担心；这是添加到 .NET MAUI 项目的正确包。 您可以通过以下步骤完成此操作。 1. 右键单击 WidgetBoard 项目。 2. 单击 **管理 NuGet 包**。 3. 在搜索字段中，输入 *Sqlite-net-pcl*。 4. 选择 **Sqlite-net-pcl 包**，然后选择 **添加包**。 5. 将显示一个确认对话框。如果您同意，请查看并接受许可详细信息。 6. 对以下包重复上述步骤： 1. SQLitePCLRaw.bundle_green 2. SQLitePCLRaw.provider.dynamic_cdecl 3. SQLitePCLRaw.provider.sqlite3 使用 Sqlite-net 第一步是创建您的 `IBoardRepository` 实现。在您的 `Data` 文件夹中添加一个名为 `SqliteBoardRepository` 的新类文件，并使其实现您的 `IBoardRepository` 接口。 ``` using SQLite; using WidgetBoard.Models; namespace WidgetBoard.Data; public class SqliteBoardRepository : IBoardRepository { public void CreateBoard(Board board) { throw new NotImplementedException(); } public void CreateBoardWidget(BoardWidget boardWidget) { throw new NotImplementedException(); } public void DeleteBoard(Board board) { throw new NotImplementedException(); } public IReadOnlyList ListBoards() { throw new NotImplementedException(); } public Board LoadBoard(int boardId) { throw new NotImplementedException(); } public void UpdateBoard(Board board) { throw new NotImplementedException(); } } ``` 您还需要在 `MauiProgram.cs` 中向应用程序构建器注册您的实现。您可以添加以下行 ``` builder.Services.AddTransient(); ``` 连接到 SQLite 数据库 如前所述，SQLite 数据库包含在一个文件中，因此在连接到数据库时，您需要提供该文件的路径。您可以通过 `SqliteConnection` 类来执行此操作。请注意，如果您希望使用 async/await，您可以使用 `SqliteAsyncConnection` 类。让我们编辑您的存储库类以支持打开与数据库的连接。 添加一个用于数据库连接的字段。 ``` private readonly SQLiteConnection database; ``` 添加一个构造函数来打开连接。 ``` public SqliteBoardRepository(IFileSystem fileSystem) { var dbPath = Path.Combine(fileSystem.AppDataDirectory, "widgetboard_sqlite.db"); database = new SQLiteConnection(dbPath); } ``` 在这里，您使用了上一节中注册的 `IFileSystem` 实现。然后，您使用它来确定存储数据库文件的位置。最后，您使用数据库文件的路径打开一个连接。请注意，如果该文件不存在，将为您创建一个。 映射您的模型 Sqlite-net 提供了在模型类中定义映射信息的能力，这些信息最终将用于自动为您创建表定义。有一系列丰富的选项，从设置 `PrimaryKey` 到定义列是否具有 `MaxLength`，甚至是否需要是 `Unique`。打开您的 `Board.cs` 文件，并进行以下以**粗体**显示的修改： ``` using SQLite; namespace WidgetBoard.Models; public class Board { [PrimaryKey, AutoIncrement] public int Id { get; set; } public string Name { get; init; } public int NumberOfColumns { get; init; } public int NumberOfRows { get; init; } } ``` 您添加了一个新的 `Id` 列，将其标记为 `PrimaryKey`，并声明它将 `AutoIncrement`，这意味着 Sqlite 将为您管理 id 生成。 您的第二个模型类在 `BoardWidget.cs` 文件中。这表示放置在看板上的每个小部件及其位置。 ``` using SQLite; namespace WidgetBoard.Models; public class BoardWidget { [PrimaryKey, AutoIncrement] public int Id { get; set; } public int BoardId { get; set; } public int Position { get; set; } public string WidgetType { get; set; } } ``` 创建您的表 您可以通知 Sqlite-net 连接为您创建一个表。这可以通过调用 `CreateTable<T>` 方法并传递适当的模型类型来完成。请注意，`CreateTable` 是幂等的，因此除非您更改模型，否则第二次调用 `CreateTable` 将不会产生任何影响。您可以修改您的 `SqliteBoardRepository`，在其构造函数中调用 `CreateTable` 方法，如下所示；更改以**粗体**显示。 ``` public SqliteBoardRepository(IFileSystem fileSystem) { var dbPath = Path.Combine(fileSystem.AppDataDirectory, "widgetboard_sqlite.db"); connection = new SQLiteConnection(dbPath); connection.CreateTable(); connection.CreateTable(); } ``` 插入到 SQLite 数据库 您现在可以通过将以下实现添加到 `CreateBoard` 方法来添加将看板插入数据库的能力： ``` public void CreateBoard(Board board) { connection.Insert(board); } ``` 从 SQLite 数据库读取集合 您只需要返回用户在应用程序中创建的看板列表。 ``` public IReadOnlyList ListBoards() { return connection.Table() .ToList(); } ``` 也许您应该考虑按字母顺序对这些看板进行排序。Sqlite-net 在查询数据库中的数据时提供了一组丰富的功能。您可以使用基于 LINQ 的表达式，这为您提供了以下内容（添加部分以**粗体**显示）： ``` public IReadOnlyList ListBoards() { return connection.Table() .OrderBy(b => b.Name) .ToList(); } ``` 从 SQLite 数据库读取单个实体 从数据库读取 `Board` 时，您还需要加载与其相关的任何 `BoardWidgets`。为此，您可以编写以下内容： ``` public Board LoadBoard(int boardId) { var board = connection.Find(boardId); if (board is null) { return null; } var widgets = connection.Table().Where(w => w.BoardId == boardId).ToList(); board.BoardWidgets = widgets; return board; } ``` 第一行调用 `Find` 允许您使用提供的主键值查找实体。这将检索 `Board`。接下来，您需要检索 `BoardWidgets` 的集合。这以与加载 `Boards` 集合非常相似的方式执行。最后，在将看板返回给调用者之前，您将加载的小部件分配给看板。 值得注意的是，*sqlite-net-pcl* 包不提供更复杂的查询操作，例如连接。如果您仍然需要这个，可以直接编写 SQL 并针对连接执行。如果您希望将 `Board` 和 `BoardWidget` 表连接在一起，您可以按如下方式实现： ``` var board = connection.Query("SELECT B.* FROM Board B JOIN BoardWidget BW ON BW.BoardId = B.BoardId WHERE B.BoardId = ?", boardId); ``` 请注意，上述查询纯粹是为了展示连接如何工作，它在您的应用程序上下文中并没有为您提供任何特别有用的信息。 从 SQLite 数据库删除 虽然我还没有专注于提供此功能，但这是一个非常常见的用例。 ``` public void DeleteBoard(Board board) { connection.Delete(board); } ``` 在 SQLite 数据库中更新实体 虽然我还没有专注于提供此功能，但这是一个非常常见的用例。 ``` public void UpdateBoard(Board board) { connection.Update(board); } ``` LiteDB LiteDB 是一个简单、快速、轻量级的嵌入式 .NET 文档数据库。LiteDB 的灵感来自 MongoDB 数据库，其 API 与官方 MongoDB .NET API 非常相似。 安装 LiteDB 为了安装和使用 LiteDB，您需要安装名为 *LiteDB* 的 NuGet 包。不用担心，将 LiteDB 和 SQLite 包并排安装到您的项目中是完全没问题的。事实上，这正是您在这里要做的。 您可以通过以下步骤完成此操作。 1. 右键单击 WidgetBoard 项目。 2. 单击 **管理 NuGet 包**。 3. 在搜索字段中，输入 *LiteDB*。 4. 选择 **LiteDB 包**，然后选择 **添加包**。 5. 将显示一个确认对话框。如果您同意，请查看并接受许可详细信息。 使用 LiteDB 第一步是创建您的 `IBoardRepository` 实现。在您的 `Data` 文件夹中添加一个名为 `LiteDBBoardRepository` 的新类文件，并使其实现您的 `IBoardRepository` 接口。 ``` using LiteDB; using WidgetBoard.Models; namespace WidgetBoard.Data; public class LiteDBBoardRepository : IBoardRepository { public void CreateBoard(Board board) { throw new NotImplementedException(); } public void CreateBoardWidget(BoardWidget boardWidget) { throw new NotImplementedException(); } public void DeleteBoard(Board board) { throw new NotImplementedException(); } public IReadOnlyList ListBoards() { throw new NotImplementedException(); } public Board LoadBoard(int boardId) { throw new NotImplementedException(); } public void UpdateBoard(Board board) { throw new NotImplementedException(); } } ``` 您还需要在 `MauiProgram.cs` 中向应用程序构建器注册您的实现。您可以添加以下行。只需确保您已删除或注释掉注册 `SqliteBoardRepository` 实现的行。 ``` builder.Services.AddTransient(); ``` 连接到 LiteDB 数据库 LiteDB 将其所有数据存储在磁盘上的单个文件中，因此您的第一个任务是指定此文件存在的位置，以便您可以为应用程序中的用户创建和打开该文件。对于这一部分，您将借用本章稍后部分（“文件系统”部分）的一个概念。编辑您的存储库类以支持打开与数据库的连接。 添加一个字段来保存数据库访问详细信息。 ``` private readonly LiteDatabase database; ``` 添加一个构造函数来打开连接。 ``` public LiteDBBoardRepository(IFileSystem fileSystem) { var dbPath = Path.Combine(fileSystem.AppDataDirectory, "widgetboard_litedb.db"); database = new LiteDatabase(dbPath); } ``` 以上内容看起来应该与 Sqlite 访问数据库的方式非常相似。在这里，您使用了上一节中注册的 `IFileSystem` 实现。然后，您使用它来确定存储数据库文件的位置。最后，您使用数据库文件的路径打开一个连接。请注意，如果该文件不存在，将为您创建一个。 映射您的模型 首先，您需要添加一个字段来保存看板集合，以及一个用于看板小部件集合的字段 ``` private readonly ILiteCollection boardCollection; private readonly ILiteCollection boardWidgetCollection; ``` 然后，您需要访问该集合，以便能够对其执行操作。 ``` boardCollection = database.GetCollection("Boards"); boardCollection = database.GetCollection("BoardWidgets"); ``` 映射设置的最后一部分是定义关于您的模型的索引信息。为此，您使用 `EnsureIndex` 方法。 ``` boardCollection.EnsureIndex(b => b.Id, true); ``` 在 LiteDB 中，任何您希望是唯一的或想要查询的属性都需要通过 `EnsureIndex` 方法提供定义。 创建您的表 您实际上不需要做任何事情来在此处创建您的表。LiteDB 与您可能使用的其他数据库之间的主要区别在于，数据的模式与数据一起保存。 插入到 LiteDB 数据库 您现在可以通过将以下实现添加到 `CreateBoard` 方法来添加将看板插入数据库的能力： ``` public void CreateBoard(Board board) { boardCollection.Insert(board); } ``` 从 LiteDB 数据库读取集合 您只需要返回用户在应用程序中创建的看板列表。 ``` public IReadOnlyList ListBoards() { return boardCollection.Query() .ToList(); } ``` 也许您应该考虑按字母顺序对这些看板进行排序。LiteDB 提供了一组与您在使用 Sqlite-net 时看到的类似的功能。可以使用基于 LINQ 的表达式来排序您的看板，这为您提供了以下内容（添加部分以**粗体**显示）： ``` public IReadOnlyList ListBoards() { return connection.Table() .OrderBy(b => b.Name) .ToList(); } ``` 您还需要将以下行添加到您的构造函数中，以确保可以进行查询： ``` boardCollection.EnsureIndex(b => b.Name, false); ``` 从 LiteDB 数据库读取单个实体 从数据库读取 `Board` 时，您还需要加载与其相关的任何 `BoardWidgets`。为此，您可以编写以下内容： ``` public Board LoadBoard(int boardId) { var board = boardCollection.FindById(boardId); var boardWidgets = boardWidgetCollection.Find(w => w.BoardId == boardId).ToList(); board.BoardWidgets = boardWidgets; return board; } ``` 第一行调用 `FindById`，允许您使用提供的主键值查找实体。这将检索 `Board`。接下来，您需要检索 `BoardWidgets` 的集合。这以与加载 `Boards` 集合非常相似的方式执行。最后，在将看板返回给调用者之前，您将加载的小部件分配给看板。 从 LiteDB 数据库删除 虽然我还没有专注于提供此功能，但这是一个非常常见的用例。 ``` public void DeleteBoard(Board board) { boardCollection.Delete(board.Id); } ``` 在 LiteDB 数据库中更新实体 虽然我还没有专注于提供此功能，但这是一个非常常见的用例。 ``` public void UpdateBoard(Board board) { boardCollection.Update(board); } ``` 数据库总结 在选择不仅使用哪个数据库，而且选择其上的 ORM 层时，有大量的选项。本节的目标是让您了解一些选项提供了什么，并鼓励您决定哪个将对您的应用程序和团队最有利。我介绍的两种选项都支持加密。我强烈建议您评估哪个数据库将为您提供最佳的开发体验，并为您的应用程序用户提供最佳的用户体验。一些数据库在不同的场景中表现更好。在继续使用此应用程序时，您将继续使用 LiteDB。 应用程序设置（偏好设置） 很多时候，您会希望持久化关于您的应用程序的数据，而这些数据您确实不需要数据库。我喜欢将这些数据称为应用程序设置。如果您以前有构建 .NET 应用程序的经验，这类似于 `app.config` 或 `appsettings.json` 文件。不过，.NET MAUI 的术语是 *Preferences*，这就是您将要访问的 API。Preferences 中的项目存储为键值对。键是一个字符串，建议保持名称简短。 与 .NET MAUI 提供的所有其他 API 一样，您在 `MauiProgram.cs` 文件中向应用程序构建器注册 Preferences 实现。您可以将以下行添加到 `CreateMauiApp` 方法中： ``` builder.Services.AddSingleton(Preferences.Default); ``` 可以在 Preferences 中存储什么？ 可以存储在 Preferences 中的数据类型是有限制的。该 API 提供了存储以下 .NET 类型的能力： *   `Boolean` *   `Double` *   `Int32` *   `Single` *   `Int64` *   `String` *   `DateTime` 拥有提供 `String` 值的能力肯定意味着理论上您可以在其中存储任何内容，对吗？虽然这在技术上是可行的，但强烈建议您只存储少量的文本。否则，可能会影响应用程序中存储和检索的性能。 在 Preferences 中设置值 您可以通过使用 `Set` 方法在 Preferences 中存储一个值。您可以提供一个键、值，以及一个可选的 `sharedName`。存储在您的应用程序中的 Preferences 仅对该应用程序可见。您还可以创建一个共享的偏好设置，可以由其他扩展或手表应用程序使用。对于您的应用程序，一个完美的用例是存储最后访问的看板的 id，并在下次应用程序加载时打开它。让我们先存储 id。在您的 `FixedBoardPageViewModel` 类中，您可以进行以下更改。 添加偏好设置字段。 ``` private readonly IPreferences preferences; ``` 更新构造函数以设置偏好设置字段；更改以**粗体**显示。 ``` public FixedBoardPageViewModel( WidgetTemplateSelector widgetTemplateSelector, IPreferences preferences) { WidgetTemplateSelector = widgetTemplateSelector; this.preferences = preferences; Widgets = new ObservableCollection(); } ``` 最后，记录导航到页面时提供的看板的 id。您可以通过将**粗体**行添加到您的 `ApplyQueryAttributes` 方法来实现： ``` public void ApplyQueryAttributes(IDictionary query) { var board = query["Board"] as Board; preferences.Set("LastUsedBoardId", board.Id); BoardName = board.Name; NumberOfColumns = board.NumberOfColumns; NumberOfRows = board.NumberOfRows; } ``` 这意味着每次用户打开看板查看时，id 都会在 Preferences 中被记住。当将来再次打开应用程序时，它将使用该 id 打开最后查看的看板。实现此类功能的另一种可能方法是在数据库中维护一个最后打开的列，并始终找到该集合中的最新记录。 在 Preferences 中获取值 您可以使用 `Get` 方法从 Preferences 中检索值。您需要提供标识该设置的键，以及如果该键不存在则返回的默认值。您可以像上一节介绍的 `Set` 方法一样，可选地提供一个 `sharedName`。您已经编写了将 `LastUsedBoardId` 存储在 Preferences 中的代码，所以让我们在加载看板以显示时将其读回。打开您的 `AppShellViewModel.cs` 文件并进行以下更改 添加偏好设置字段。 ``` private readonly IPreferences preferences; ``` 在构造函数中设置偏好设置字段；更改以**粗体**显示。 ``` public AppShellViewModel( IBoardRepository boardRepository, IPreferences preferences) { this.boardRepository = boardRepository; this.preferences = preferences; } ``` 更新您的 `LoadBoards` 方法以支持导航到最后使用的看板；更改以**粗体**显示。 ``` public void LoadBoards() { var boards = this.boardRepository.ListBoards(); var lastUsedBoardId = preferences.Get("LastUsedBoardId", -1); Board lastUsedBoard = null; foreach (var board in boards) { Boards.Add(board); if (lastUsedBoardId == board.Id) { lastUsedBoard = board; } } if (lastUsedBoard is not null) { Dispatcher.GetForCurrentThread().Dispatch(() => { BoardSelected(lastUsedBoard); }); } } ``` 这里有几个新概念，所以让我们将它们分解成易于理解的部分。使用 `preferences.Get` 方法，就像您在编写上述代码之前学到的那样。您提供键名和如果键不存在则返回的默认值。您使用 -1 作为默认值，因为它不是数据库键的有效 id。最后一个新概念是使用 `Dispatcher`。这允许您触发一个延迟操作，并确保它被分派到 UI 线程。您的方法将在 UI 线程上被调用，但是您希望 `OnAppearing` 逻辑在您尝试导航到某个地方之前完成，通过调用 `Dispatcher.GetForCurrentThread()``.Dispatch`，您正在排队一个操作，以便在 UI 线程不再繁忙时执行。当您在绑定中触发更新时，.NET MAUI 确实为您处理了许多分派，但有时您需要确保您在 UI 线程上更新内容。如果您现在运行您的代码，您可以创建一个新看板，并在保存后查看它。如果您随后关闭并重新打开应用程序，您将看到您创建的看板现在为您显示。提供这样的体验可以大大有助于获得愉快的用户体验 (UX)，因为他们会回到他们之前所在的位置。 检查 Preferences 中是否存在键 有时您无法为 `Get` 方法提供合适的默认值来判断是否已设置值，例如使用 Boolean。false 是一个有效值，因此默认值将无法区分它是被设置为 false 还是默认值 false。在这种情况下，您可以使用 `ContainsKey` 方法。因此，与其编写 ``` var lastUsedBoardId = preferences.Get("LastUsedBoardId", -1); ``` 您可以先检查键是否存在，例如 ``` if (preferences.ContainsKey("LastUsedBoardId")) { // 执行您的逻辑 } ``` 移除偏好设置 有时您可能需要从 Preferences 存储中移除一个选项，甚至移除所有选项。如果您想移除您的 `LastUsedBoardId` 偏好设置，您可以编写 ``` Preferences.Remove("LastUsedBoardId"); ``` 如果您想移除所有选项，您可以编写 ``` Preferences.Clear(); ``` 安全存储 在构建应用程序时，经常会遇到需要存储 API 令牌或某种需要安全保存的数据的情况。.NET MAUI 提供了另一个 API，确保您提供的值在每个平台的安全存储位置上安全保存。 与 .NET MAUI 提供的新 API 一样，您必须在 `MauiProgram.cs` 文件中向 `MauiAppBuilder` 注册它，所以让我们打开该文件，并将以下行添加到 `CreateMauiApp` 方法中： ``` builder.Services.AddSingleton(SecureStorage.Default); ``` 这将允许您在类构造函数中声明对 `ISecureStorage` 的依赖，并为您提供它。 安全地存储值 您现在还没有需要写入安全值的需求。它将在下一章中介绍，但为了简要说明这种类型的本地数据，您可以看一个示例。 要将值安全地存储在安全存储中，键为 `apiToken`，值为 `1234567890`，您可以编写以下内容： ``` await SecureStorage.Default.SetAsync("apiToken", "1234567890"); ``` 读取安全值 您还可以通过使用 `GetAsync` 方法并传入键来检索您安全存储的值。值得注意的是，如果键不存在，该方法将返回 `null`。 要检索安全存储中键为 `apiToken` 的值，您可以编写以下内容： ``` string apiToken = await SecureStorage.Default.GetAsync("apiToken"); if (apiToken is not null) { } ``` 移除安全值 与 Preferences 一样，您可以移除和移除所有安全值。 要移除特定值，请移除键： ``` bool success = SecureStorage.Default.Remove("apiToken"); ``` 要移除所有值，请使用 `RemoveAll` 方法： ``` SecureStorage.Default.RemoveAll(); ``` 平台特定细节 如前所述，`SecureStorage` API 利用每个平台特定的 API 来处理您传入的数据的实际存储。值得注意的是，每个单独平台的实现是不同的，并且可能在操作系统中发生变化，但 `SecureStorage` 将利用操作系统中的任何内容，因此将始终是最安全的选择。本节将解释如何实现。 Android 您传入的数据使用 Android `EncryptedSharedPreferences` 类进行加密，该类来自 Android 安全库，它使用两种方案自动加密键和值： 1. 键被确定性加密，以便键可以被加密并正确查找。 2. 值使用 AES-256 GCM 进行非确定性加密。 Android 安全库提供了与读取和写入静态数据以及密钥创建和验证相关的安全最佳实践的实现。自从 Google 引入 Android 6.0（API 级别 23）以来，操作系统提供了备份用户数据的能力。这包括 `Preferences` 以及 .NET MAUI 提供的 `SecureStorage`。在使用 `SecureStorage` 时，完全有可能（实际上我建议）禁用此备份功能。 为了禁用自动备份功能，您需要在 `Platforms/Android` 文件夹下的 `AndroidManifest.xml` 文件中将 `android:allowBackup` 设置为 `false`。结果更改应如下所示： ``` ... ... ``` iOS 和 macOS 在 iOS 和 macOS 上传递给 `SecureStorage` 的数据通过 Keychain API 进行加密。引用 Apple 的话， *钥匙串是存储小秘密（如密码和加密密钥）的最佳位置。您使用钥匙串服务 API 的功能来添加、检索、删除或修改钥匙串项目。* 有关进一步阅读，请参阅 Apple 文档：[`https://developer.apple.com/documentation/security/certificate_key_and_trust_services/keys/storing_keys_in_the_keychain`](https://developer.apple.com/documentation/security/certificate_key_and_trust_services/keys/storing_keys_in_the_keychain)。在某些情况下，钥匙串数据会与 iCloud 同步，卸载应用程序可能不会从用户设备中移除安全值。我确实在我构建的一些应用程序中观察到了这一点，因此最好针对这种可能性进行规划。 Windows Windows 上的 `SecureStorage` 使用 `DataProtectionProvider` 类来安全地加密值。.NET MAUI 实现允许针对本地用户或计算机帐户保护数据。有关进一步阅读，请参阅 Microsoft 文档：[`https://docs.microsoft.com/uwp/api/windows.security.cryptography.dataprotection.dataprotectionprovider?view=winrt-22621`](https://docs.microsoft.com/uwp/api/windows.security.cryptography.dataprotection.dataprotectionprovider%253Fview%253Dwinrt-22621)。 查看结果 现在，当您运行应用程序时，您将看到不仅您创建的最后一个看板被重新加载，而且它还显示了您之前添加的小部件。图 9-2 显示了结果示例。 ![](img/530210_1_En_9_Fig2_HTML.png) 小部件看板的屏幕截图。工作屏幕显示日期和时间，内容为“08 斜杠 25 斜杠 2022, 21 冒号 11 冒号 28”。周围的文本写着“点击添加小部件”。 图 9-2 应用程序重新加载并显示之前添加的小部件 总结 在本章中，您 *   了解了不同类型的本地数据 *   发现了 .NET MAUI 在本地文件存储位置方面提供了什么，以及何时使用每个位置 *   了解了数据库技术并应用了两种不同的选项 *   修改了您的应用程序以保存和加载用户创建的看板 *   了解了用于存储少量数据或 Preferences 的选项 *   添加了记录最后打开的看板的能力 *   了解了用于安全存储少量数据或 SecureStorage 的选项 在下一章中，您将 *   了解远程数据。 *   学习如何与之交互。 *   介绍常见的注意事项。 *   通过 Open Weather API 查看一个具体示例。 *   构建您自己的实现来使用 Open Weather API。 *   介绍如何使用返回的数据。 *   讨论可能出错的情况。 *   提供处理这些情况的实现。 *   了解如何使用 Refit 降低实现的复杂性。 *   添加您的天气小部件。 源代码 本章的源代码可以在 GitHub 仓库中找到：[`https://github.com/Apress/Introducing-MAUI/tree/main/ch09`](https://github.com/Apress/Introducing-MAUI/tree/main/ch09)。 额外作业 您已经为用户提供了向看板添加小部件并自动保存的能力，这样当他们下次加载看板时，它会被记住。我想看看您是否可以添加从看板和数据库中移除小部件的能力。 10. 远程数据 在本章中，您将探索远程数据的主题，了解它到底是什么、它的类型、如何与之交互，以及这样做时需要考虑什么。然后，您将在此基础上构建一个新的小部件：天气小部件，以显示当前天气。这将通过直接与 Open Weather API 交互来完成。您将接触到如何使用 API 处理 HTTP 请求和响应，如何处理 JSON 格式的响应，以及映射到 JSON 数据时的不同灵活性级别。最后，您将通过一个出色的 NuGet 包来简化实现，该包仅根据您定义的表示 Web 服务的接口为您生成源代码。 什么是远程数据？ 远程数据是来自您的应用程序运行设备外部的任何数据。这可以包括查询 Web API 以获取数据、利用基于云的数据库提供商、在线托管的图像、流式传输视频或音频数据等等。绝大多数应用程序都会与某种形式的远程端点交互以获取数据。在这个数据不断变化的世界里，这已成为几乎所有应用程序必不可少的一部分。 处理远程数据时的注意事项 与远程数据交互时，需要考虑很多概念。在您构建新小部件时，您将明确地解决这些问题，但我想在您开始之前提请您注意它们。 加载时间 对于用户来说，最糟糕的体验之一是点击按钮或打开新页面/应用程序，然后看到应用程序在加载数据时锁定。用户会认为应用程序已崩溃，事实上，像 Android 和 Windows 这样的平台可能会在加载时间过长时指示应用程序已崩溃/锁定。幸运的是，.NET 为您提供了 `async` 和 `await` 关键字。它们不是必需的，但它们确实让您的生活更轻松。这个主题可能有一整章甚至一本书来介绍；然而，我的好朋友 Brandon Minnick 已经在 GitHub 上的 AsyncAwaitBestPractices 仓库中介绍了其中的很多内容。如果您以前没有查看过，如果您想深入了解，我强烈建议您查看；[`https://github.com/brminnick/AsyncAwaitBestPractices`](https://github.com/brminnick/AsyncAwaitBestPractices)。一个常见的用例是向用户显示应用程序正在忙于加载。这可以通过一个简单的 `ActivityIndicator` 来实现，它会加载平台特定的旋转/加载图标，用户应该对此很熟悉，或者您可以使用我介绍的动画功能来显示更复杂的内容。有了这个加载显示，您就可以发起您的 Web 服务调用。如果您得到响应，您将在您的应用程序中显示该响应的结果（例如，购物清单中的项目，或者在您的场景中，用户的当前天气）。 失败 在最近构建一个应用程序的过程中，我做过的最有价值的测试之一是安装该应用程序，然后乘坐伦敦地铁，观察手机的数据连接究竟有多不稳定。 处理网络连接问题时，有两个关键问题需要考虑： 1. 用户需要知道什么？ 2. 应用程序需要如何恢复？ 安全性 作为应用程序的开发人员，保持用户对您保护其数据安全的信任至关重要。考虑到这一点，您应该始终选择 HTTPS 而不是 HTTP。事实上，大多数平台默认不允许 HTTP 流量，以避免意外使用。有一些方法可以禁用对 HTTP 流量的阻止；但是，我强烈建议不要这样做，因此我不会在本书中介绍如何做到这一点。我强烈建议您在构建应用程序时，将安全性视为重中之重。开放 Web 应用程序安全项目 (OWASP) 是一个非营利性基金会，致力于提高软件的安全性，它提供了一些非常棒的资源和指南，说明您在构建网站和移动应用程序时真正应该考虑什么。作为一个好的起点，请查看他们在 GitHub 上的移动应用程序安全测试指南仓库：[`https://github.com/OWASP/owasp-mastg/`](https://github.com/OWASP/owasp-mastg/)。 通常，API 会要求一定级别的身份验证，这会使从中获取数据的流程复杂化。当您的应用程序需要使用特定于用户的数据而不仅仅是 API 本身时，通常会发生这种情况。我不会在本书中介绍这种场景，但我建议您阅读 OAuth2.0，一个好的初始资源是 [`www.oauth.com/oauth2-servers/mobile-and-native-apps/`](http://www.oauth.com/oauth2-servers/mobile-and-native-apps/)。此外，特定的 API（如 GitHub API）可能会提供关于如何使用其特定身份验证机制的良好文档。因此，考虑到这一点，我建议您参考您希望集成的 API 的文档。 Web 服务 Web 服务充当从远程服务器查询或获取数据的机制。它们通常为构建它们的开发人员提供了许多优势，因为它们提供了按使用收费的能力、保护开发人员的知识产权以及其他原因。 Open Weather API 您将调用 Open Weather API，特别是 2.5 版本的 OneCall API。该 API 可以免费使用，但有一些使用限制。您每分钟最多可以调用 60 次，每月最多 1,000,000 次，这对于此场景来说当然没问题。对于初始工作，您将使用固定的纬度和经度，分别为 `20.7984` 和 `-156.3319`，如果您查一下，这代表夏威夷的毛伊岛。您将在下一章中使应用程序能够使用设备的当前位置信息。 创建 Open Weather 帐户 您需要创建一个帐户。为此，请导航到网站 [`https://home.openweathermap.org/users/sign_up`](https://home.openweathermap.org/users/sign_up) 并创建帐户。请注意，您无需输入任何账单信息。您可以完全免费使用它。如果您超出了调用限制，API 将简单地失败，而不是产生意外费用。 创建 Open Weather API 密钥 接下来，您需要创建一个 API 密钥，可以在以下页面完成：[`https://home.openweathermap.org/api_keys`](https://home.openweathermap.org/api_keys)。请保留此 API 密钥的副本，以备您在本章稍后最终使用它时使用。现在不要太担心，因为您可以返回上述网页并访问该密钥。 检查数据 在您深入编写代码之前，您应该查看一下 API 及其返回的数据。事实上，该 API 提供的详细信息比您实际需要的多得多。您可以消费这些详细信息，以防将来需要使用它们；但是，这确实带来了一些潜在的缺点。如果您需要调试问题，它会增加阅读数据的复杂性，并且还会增加您的应用程序需要检索的数据量。在移动世界中，这可能代价高昂！ 鉴于上述情况，您可以进行以下 Web 服务调用，其中包括以下详细信息： *   调用 OneCall API 的 2.5 版本 *   提供纬度 `20.7984` *   提供经度 `-156.3319` *   提供单位 `metric`，意味着您将接收摄氏度 *   提供排除项 `minutely`、`hourly`、`daily`、`alerts`，意味着您将只接收当前天气数据 *   提供您在上一节中创建的 api 密钥 您需要调用的完整 URL 如下所示：[`https://api.openweathermap.org/data/2.5/onecall?lat=20.7984&lon=-156.3319&units=metric&exclude=minutely,hourly,daily,alerts&appid=APIKEY`](https://api.openweathermap.org/data/2.5/onecall%253Flat%253D20.7984%2526lon%253D-156.3319%2526units%253Dmetric%2526exclude%253Dminutely,hourly,daily,alerts%2526appid%253DAPIKEY) 您可以在任何 Web 浏览器中打开它，以查看以下返回的响应。您可以看到您的应用程序所需的关键详细信息，以**粗体**突出显示。 ``` { "lat": 20.7984, "lon": -156.3319, "timezone": "Pacific/Honolulu", "timezone_offset": -36000, "current": { "dt": 1663101650, "sunrise": 1663085531, "sunset": 1663129825, "temp": 20.77, "feels_like": 21.15, "pressure": 1017, "humidity": 86, "dew_point": 18.34, "uvi": 7.89, "clouds": 75, "visibility": 10000, "wind_speed": 5.66, "wind_deg": 70, "weather": [ { "id": 501, "main": "Rain", "description": "moderate rain", "icon": "10d" } ], "rain": { "1h": 1.78 } } } ``` 使用 System.Text.Json 为了消费和反序列化返回给您的 JSON 内容，您需要使用以下两个选项之一： *   Newtonsoft.Json（需要 NuGet 包） *   System.Text.Json Newtonsoft 已经存在多年，是许多开发人员的首选。System.Text.Json 已成为它的继任者，是我对此场景的推荐，特别是因为它由 Microsoft 和 James Newton-King（Newtonsoft 的作者，现在为 Microsoft 工作）支持。让我们继续使用 *System.Text.Json*，因为它是推荐的方式，并且 .NET MAUI 开箱即用。既然您已经看到了数据的样子，您可以开始构建模型类，这些类将允许您反序列化从 API 返回的响应。 创建您的模型 我强调过，您实际上并不需要 API 返回的所有信息。幸运的是，您只需要构建您的模型来覆盖您需要的细节，并允许其余部分在反序列化过程中被忽略。让我们创建您需要的模型类。您按照它们在 JSON 中出现的相反顺序执行此操作，因为外部元素需要引用内部元素。首先，添加一个新文件夹以保持一切井井有条，并将其命名为 `Communications`。 现在，添加一个新的类文件，并将其命名为 `Weather.cs`。 ``` namespace WidgetBoard.Communications; public class Weather { public string Main { get; set; } public string Icon { get; set; } public string IconUrl => $"https://openweathermap.org/img/wn/{Icon}@2x.png"; } ``` 您的 `Weather` 类映射到从 API 返回的 JSON 中的 `weather` 元素。您可以看到您正在映射到 `main` 和 `icon` 元素，并且您添加了一个计算属性，该属性返回一个指向 Open Weather API 提供的图标的 URL。您映射的最后一个属性 `IconUrl` 是远程数据的又一个很好的例子。该 API 为您提供了一个图标，可以在您的应用程序内渲染，代表该位置的当前天气。根据您原始 JSON 中的示例，您看到 `icon` 值为 `10d`。这代表雨。您会注意到您的属性名称的大小写与 JSON 中的元素名称不匹配。这实际上会导致反序列化过程按您的要求进行映射。当您进行反序列化部分时，您将看到如何处理这种情况。 您要添加的下一个模型类应称为 `Current`，并且与 `Weather` 类类似，它将映射到与其名称匹配的元素：`current`。您的 `Current` 类文件应包含以下内容： ``` using System.Text.Json.Serialization; namespace WidgetBoard.Communications; public class Current { [JsonPropertyName("temp")] public double Temperature { get; set; } public int Sunrise { get; set; } public int Sunset { get; set; } public Weather[] Weather { get; set; } } ``` 此类将包含一个 `Weather` 数组、`Sunset` 和 `Sunrise` 时间以及当前 `Temperature`。通过 `Temperature` 属性映射，您可以看到如何从模型中的属性映射到 JSON 中具有不同名称的元素。在构建自己的模型时，此功能非常有价值，因为它允许您命名属性以提供更好的上下文。我个人更喜欢避免缩写，并使用明确的名称来使代码的意图清晰。 您要添加的最后一个模型类应称为 `Forecast.cs`，并将包含以下内容： ``` namespace WidgetBoard.Communications; public class Forecast { public string Timezone { get; set; } public Current Current { get; set; } } ``` 此类映射到返回的 JSON 中的顶级元素。您正在映射到 `Timezone` 元素以及 `Current`，它将包含您之前映射的值。既然您已经创建了可以映射到从 Open Weather API 返回的 JSON 的模型类，您可以继续调用 API 以检索该 JSON。 连接到 Open Weather API 在您开始构建用于访问 API 的实现之前，您将创建一个接口来定义它应该做什么。这样做的好处是，当您希望单元测试任何依赖于 `IWeatherForecastService` 的类时，您可以提供一个模拟实现，而不是要求单元测试访问真实的 API。我将在第 14 章中介绍为什么这是一个坏主意，但这里简单的答案是，您免费允许的调用次数有限，并且您不希望单元测试消耗掉这些配额。 ``` namespace WidgetBoard.Communications; public interface IWeatherForecastService { Task GetForecast(double latitude, double longitude); } ``` 与 API 交互的类的一种常见命名方法是添加后缀 *Service*，以表明它为用户提供服务。因此，让我们通过添加一个新的类文件并将其命名为 `WeatherForecastService.cs` 来创建您的服务。添加以下内容： ``` using System.Text.Json; namespace WidgetBoard.Communications; public class WeatherForecastService : IWeatherForecastService { private readonly HttpClient httpClient; private const string ApiKey = "ENTER YOUR KEY"; private const string ServerUrl = "https://api.openweathermap.org/data/2.5/onecall?"; public WeatherForecastService(HttpClient httpClient) { this.httpClient = httpClient; } public async Task GetForecast(double latitude, double longitude) { var response = await httpClient .GetAsync($"{ServerUrl}lat={latitude}&lon={longitude}&units=metric&exclude=minutely,hourly,daily,alerts&appid={ApiKey}") .ConfigureAwait(false); response.EnsureSuccessStatusCode(); var stringContent = await response.Content .ReadAsStringAsync() .ConfigureAwait(false); var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true }; return JsonSerializer.Deserialize(stringContent, options); } } ``` 您在此类文件中添加了相当多的内容，所以让我们一步一步地介绍它，并介绍它的作用。首先是 `HttpClient` 支持字段，它在构造函数中设置，并由依赖注入层提供。您还有表示 API URL 和您在前面部分中生成的 API 密钥的常量。 接下来是 `GetForecast` 方法中的主要功能。此方法中的第一行处理连接到 Open Weather API 并传递您的纬度、经度和 API 密钥值。您还确保设置了 `ConfigureAwait(false)`，因为您不需要在初始调用线程上被回调。这有助于稍微提高性能，因为它避免了必须等待调用线程空闲。 ``` var response = await httpClient .GetAsync($"{ServerUrl}lat={latitude}&lon={longitude}&units=metric&exclude=minutely,hourly,daily,alerts&appid={ApiKey}") .ConfigureAwait(false); ``` 然后，您通过调用以下内容确保请求已成功处理： ``` response.EnsureSuccessStatusCode(); ``` 请注意，如果收到的状态码不是 200（成功 ok），上述代码将抛出异常。 然后，您从响应中提取字符串内容。 ``` var stringContent = await response.Content .ReadAsStringAsync() .ConfigureAwait(false); ``` 最后，您利用您之前安装的 *System.Text.Json* NuGet 包将字符串内容反序列化为您创建的模型类。 ``` var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true }; return JsonSerializer.Deserialize(stringContent, options); ``` 我之前提到过，您必须明确选择将您的属性名称与 JSON 元素进行不区分大小写的匹配。从上面的代码中，您可以看到您可以通过使用 `JsonSerializerOptions` 类，特别是 `PropertyNameCaseInsensitive` 属性来实现这一点。既然您已经创建了服务，您应该添加您的天气小部件并使用该服务。 创建 WeatherWidgetView 为了创建您的小部件，您需要添加一个新视图。在您的 `Views` 文件夹中添加一个新的 `.NET MAUI ContentView (XAML)`，并将其命名为 `WeatherWidgetView`。这将创建两个文件：`WeatherWidgetView.xaml` 和 `WeatherWidgetView.xaml.cs`。您需要更新这两个文件。 ``` WeatherWidgetView.xaml ``` 上面的一些 XAML 应该基于您之前编写的代码感到熟悉。有些部分是新的，所以让我们介绍一下它们。`Label.FormattedText` 使您能够在单个 `Label` 控件内定义不同格式的文本。这特别有用，尤其是当文本部分动态变化长度时，因此会导致内容移动。在您的示例中，您添加了一个 `Span`，其文本绑定到视图模型中的 `Temperature` 属性，以及第二个 `Span`，带有摄氏度符号。第二个新概念是使用 `Image` 控件。`Source` 属性上的绑定看起来相对简单；然而，值得注意的是，.NET MAUI 在这里为您施展了一些魔法。您将一个字符串绑定到该属性。在底层，.NET MAUI 将字符串转换为可以表示图像源的东西。实际上，底层类型称为 `ImageSource`。此外，它将检查您的字符串，如果它包含有效的 URL（例如，以 https:// 开头），那么它将尝试将其作为远程图像加载，而不是在应用程序的已编译资源集中查找。.NET MAUI 还将可能为您处理图像缓存，以帮助减少为从远程源加载图像而发送的请求数量。为了利用此功能，您需要在视图模型上提供一个 `UriImageSource` 属性，而不是 `string` 属性。从一种类型转换为另一种类型的过程称为 TypeConverters，在 .NET MAUI 中可能相当常见。我不会详细介绍它们的工作原理，所以请访问 Microsoft 文档站点：[`https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter`](https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter)。 ***WeatherWidgetView.xaml.cs*** 您还需要对 `WeatherWidgetView.xaml.cs` 文件进行以下调整。这部分是必需的，因为您还没有为小部件视图创建一个公共基类。有时有充分的理由创建它们；但是，因为您希望尽可能保持可视树的简单，所以没有可用的公共可视基类。 ``` using WidgetBoard.ViewModels; namespace WidgetBoard.Views; public partial class WeatherWidgetView : ContentView, IWidgetView { public WeatherWidgetView() { InitializeComponent(); } public IWidgetViewModel WidgetViewModel { get => BindingContext as IWidgetViewModel; set => BindingContext = value; } } ``` 既然您已经创建了小部件视图，您应该创建将与之配对的视图模型。 创建 WeatherWidgetViewModel 您需要创建的用于表示可以绑定到 UI 的天气相关数据的视图模型需要一些您熟悉的工作和一些您不太熟悉的工作。让我们继续添加熟悉的部分，然后逐步介绍较新的概念。首先，在 `ViewModels` 文件夹中添加一个新的类文件，并将其命名为 `WeatherWidgetViewModel.cs`。初始内容应修改为如下所示： ``` using WidgetBoard.Communications; namespace WidgetBoard.ViewModels; public class WeatherWidgetViewModel : BaseViewModel, IWidgetViewModel { public const string DisplayName = "Weather"; public int Position { get; set; } public string Type => DisplayName; } ``` 以上内容应该看起来很熟悉，因为它与您之前在本书中创建的 `ClockWidgetViewModel` 非常相似。现在您需要添加天气特定的部分。 首先，添加对您不久前创建的 `IWeatherForecastService` 的依赖。 ``` private readonly IWeatherForecastService weatherForecastService; public WeatherWidgetViewModel(IWeatherForecastService weatherForecastService) { this.weatherForecastService = weatherForecastService; Task.Run(async () => await LoadWeatherForecast()); } private async Task LoadWeatherForecast() { var forecast = await weatherForecastService.GetForecast(20.798363, -156.331924); Temperature = forecast.Current.Temperature; Weather = forecast.Current.Weather.First().Main; IconUrl = forecast.Current.Weather.First().IconUrl; } ``` 在您的构造函数中，您保留了服务的副本，并且还启动了一个后台任务来获取预报信息。通常，您不会在构造函数中启动这样的操作；但是，鉴于您知道您的视图模型只有在被添加到 UI 时才会被创建，这是完全可以接受的。 最后，您需要添加您的视图想要绑定的属性。 ``` private string iconUrl; private double temperature; private string weather; ``` `public string IconUrl` ``` { get => iconUrl; set => SetProperty(ref iconUrl, value); } public double Temperature { get => temperature; set => SetProperty(ref temperature, value); } public string Weather { get => weather; set => SetProperty(ref weather, value); } ``` 这就是您现在在视图模型中需要的全部内容。您现在可以注册小部件并准备进行首次测试运行。 注册您的小部件 您首先需要使用一个 NuGet 包，以便遵循一些关于注册和使用 `HttpClient` 类的推荐实践。继续添加 *Microsoft.Extensions.Http* NuGet 包，然后看看如何使用它。 *   右键单击 *WidgetBoard* 解决方案。 *   选择 **管理 NuGet 包**。 *   搜索 *Microsoft.Extensions.Http*。 *   选择正确的包。 *   单击 **添加包**。 在您的 `MauiProgram.cs` 文件中，您需要将以下行添加到 `CreateMauiApp` 方法中： ``` builder.Services.AddHttpClient(); builder.Services.AddSingleton(); WidgetFactory.RegisterWidget(WeatherWidgetViewModel.DisplayName); builder.Services.AddTransient(); builder.Services.AddTransient(); ``` 上面的代码将您的小部件的视图和视图模型注册到依赖注入层，并且还将其注册到您的 `WidgetFactory`，这意味着它可以从您的添加小部件覆盖层中创建。 测试您的小部件 如果您运行您的应用程序并添加一个天气小部件，您可以在图 10-1 中看到结果。 ![](img/530210_1_En_10_Fig1_HTML.png) 小部件看板的屏幕截图显示温度为 20.8 摄氏度。天气指示为雨。 图 10-1 应用程序运行并显示您的天气小部件正确渲染 只要您有良好的网络连接，这就可以正常工作。一旦您遇到慢速连接甚至没有连接，您会注意到事情不会按预期加载。事实上，您很可能会观察到崩溃。根据您之前对处理远程数据时需要考虑的事项的调查，您知道这可能会发生。现在让我们应用一些技术来处理这些情况。 添加一些状态 您要做的第一件事是考虑您的流程可能处于的不同状态。您需要处理并向用户提供视觉反馈的关键场景有三个： 1. 小部件正在加载数据。 2. 小部件已拥有数据。 3. 小部件在加载数据时遇到问题。 让我们处理这三个场景。 首先，创建一个枚举来表示上述场景。 ``` public enum State { None = 0, Loading = 1, Loaded = 2, Error = 3 } ``` 您还希望修改视图模型中的加载代码，以使用这个新的 `State`。 ``` private async Task LoadWeatherForecast() { try { State = State.Loading; var forecast = await weatherForecastService.GetForecast(20.798363, -156.331924); Temperature = forecast.Current.Temperature; Weather = forecast.Current.Weather.First().Main; IconUrl = forecast.Current.Weather.First().IconUrl; State = State.Loaded; } catch (Exception ex) { State = State.Error; } } ``` 并且您还需要添加 `State` 属性和支持字段。 ``` private State state; public State State { get => state; set => SetProperty(ref state, value); } ``` 将状态转换为 UI 本节可能值得更突出的设置；然而，为了让内容在本书中流畅地展开，我选择只根据您在构建应用程序时学习的主题上下文来公开部分内容。在 .NET MAUI 中，经常会出现您希望将一段数据绑定到 UI，但该数据类型与 UI 中所需的类型不匹配的情况。为了避免添加额外的属性并可能将视图相关信息添加到您的视图模型中，您可以使用一个称为 *转换器* 的概念。转换器使您能够定义特定数据类型如何从其类型转换为另一种类型。我总是发现介绍这类内容的最佳方式是看到它的实际应用，所以让我们创建一个转换器，将您的新 `State` 枚举转换为 `bool` 值，以便绑定到视图中的 `IsVisible` 属性。 添加一个新文件夹，并将其命名为 `Converters`，然后添加一个新的类文件，并将其命名为 `IsEqualToStateConverter.cs`，然后您可以添加以下内容： ``` using System.Globalization; using WidgetBoard.ViewModels; namespace WidgetBoard.Converters; public class IsEqualToStateConverter : IValueConverter { public State State { get; set; } public object Convert(object value, Type targetType, object parameter, CultureInfo culture) { if (value is State state) { return state == State; } return value; } public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture) { throw new NotImplementedException(); } } ``` `IValueConverter` 接口允许您定义如何转换传入的值。此接口的实现用于使用 `Converter` 属性的绑定中。 显示加载状态 值得注意的是，有时数据可以非常快速地加载，而显示旋转器的行为如果闪烁得非常快，可能会提供负面体验。当然，由于有太多因素会影响网络，因此无法知道哪些调用会比其他的花费更长时间。在这种情况下，我喜欢确保始终显示旋转器的最短时间，这样就不会给用户带来这种奇怪的闪烁。 显示已加载状态 为了处理错误状态，您需要添加另一个 `IsEqualToStateConverter` 实例，这次将 `State` 属性设置为 `Loaded`。 ``` 然后，您可以在绑定中使用此转换器来显示/隐藏以下 UI： 显示错误状态 为了处理错误状态，您需要添加另一个 `IsEqualToStateConverter` 实例，这次将 `State` 属性设置为 `Error`。 ``` 然后，您可以在绑定中使用此转换器来显示/隐藏以下 UI： 您可能已经注意到，您添加了一个 `Button` 并将其命令绑定到视图模型。如果您希望编译并运行应用程序，您需要将其添加到您的视图模型中。`Button` 的目的是允许用户在显示 `Error` 状态时请求重试加载天气信息。 在您的 `WeatherWidgetViewModel.cs` 文件中，您需要进行以下更改： ``` public ICommand LoadWeatherCommand { get; } ``` 然后，您需要使用以**粗体**显示的更改来更新构造函数： ``` public WeatherWidgetViewModel(WeatherForecastService weatherForecastService) { this.weatherForecastService = weatherForecastService; LoadWeatherCommand = new Command(async () => await LoadWeatherForecast()); Task.Run(async () => await LoadWeatherForecast()); } ``` 这意味着当加载因任何原因失败时，用户将可以选择按下重试按钮，小部件将尝试再次加载天气详细信息。它将遍历您添加的状态，因此 UI 将在此过程中向用户显示不同的 UI 选项。这种类型的失败处理被认为是手动的。有一种方法可以通过一个名为 Polly 的包来自动处理重试。 简化 Web 服务访问 前面的部分介绍了如何以最基本的级别直接与 Web 服务交互。它需要一些设置，但幸运的是，在您的场景中，这并不太复杂。一些 Web 服务可能需要更多的设置，甚至返回更多的数据。在构建应用程序时，目标是编写尽可能少的代码，因为它减少了您需要维护的代码量。这个声明并不是提倡编写难以让人理解的缩短代码，而是说明您希望专注于构建应用程序的核心细节，而不是像消费 Web 服务这样的事情。当然，您想知道这一点，但必须通过使用 `HttpClient` 来编写底层代码可能会变得繁琐。幸运的是，有一些包可以帮助您！ 预构建库 我首先建议您调查 Web 服务提供商是否也提供了客户端库以使消费更容易。通常，提供商会提供一个库，尤其是在需要身份验证层时。Open Weather API 没有官方的客户端库；但是，有许多 NuGet 包提供了一些使用该 API 的支持。 代码生成库 如果没有可用的客户端库，您可以考虑使用自动生成包来减少需要编写的代码量。Refit 是一个非常适合此目的的包。它允许您定义一个表示 Web 服务调用的接口，然后 Refit 会完成其余工作。那么，为什么我不直接从这里开始呢？在一个新项目中，您可能会这样做，但我始终强烈认为，在您真正开始使用像 Refit 这样的包之前，您需要了解它们在做什么。当事情出错并且您必须调试到底是什么以及为什么出错时，这可能非常宝贵！ 添加 Refit NuGet 包 让我们继续添加 *Refit.HttpClientFactory* NuGet 包，然后看看如何使用它。 *   右键单击 *WidgetBoard* 解决方案。 *   选择 **管理 NuGet 包**。 *   搜索 *Refit.HttpClientFactory*。 *   选择正确的包。 *   单击 **添加包**。 既然您已经安装了 NuGet 包，您就可以使用它了。打开您的 `IWeatherForecastService.cs` 文件，并进行以下以**粗体**显示的修改： ``` using Refit; namespace WidgetBoard.Communications; public interface IWeatherForecastService { [Get("/onecall?lat={latitude}&lon={longitude}&units=metric&exclude=minutely,hourly,daily,alerts&appid=APIKEY")] Task GetForecast(double latitude, double longitude); } ``` 上述代码的奇妙之处在于您不需要编写实现。Refit 使用源代码生成器为您完成！事实上，这意味着您可以删除您的 `WeatherForecastService` 类，因为它不再需要了。您需要做的最后一项更改是更改您在 `MauiProgram.cs` 文件中向 `MauiAppBuilder` 注册 `IWeatherForecastService` 的方式。打开它并进行以下更改。 首先，添加 `using` 语句。 ``` using Refit; ``` 然后，将 ``` builder.Services.AddSingleton(); ``` 替换为 ``` builder.Services .AddRefitClient() .ConfigureHttpClient(c => c.BaseAddress = new Uri("https://api.openweathermap.org/data/2.5")); ``` 这行新代码利用了 Refit 扩展方法，使您能够在注册对该接口的依赖时消费 `IWeatherForecastService` 的实现。值得重申的是，`IWeatherForecastService` 的实现是通过 Refit 包自动为您生成的。有关此包的进一步阅读，我强烈推荐他们的网站：[`https://reactiveui.github.io/refit/`](https://reactiveui.github.io/refit/)。 进一步阅读 您已经在应用程序中添加了一些复杂性，以处理 Web 服务访问未按预期加载的情况。有两个非常棒的库可以真正帮助减少您在这些部分需要编写的代码量。 Polly 引用 GitHub 仓库的关于部分， *Polly* *是一个 .NET 弹性和瞬态故障处理库，允许开发人员以流畅和线程安全的方式表达诸如重试、断路器、超时、舱壁隔离和回退等策略。* Polly 确实可以帮助减少围绕 Web 服务访问失败场景编写复杂代码的工作。我强烈建议查看 GitHub 仓库：[`https://github.com/App-vNext/Polly`](https://github.com/App-vNext/Polly)。 CommunityToolkit.Maui 的 StateContainer 您必须构建转换器并应用 `IsVisible` 绑定来控制当您的小部件处于特定状态时显示哪个视图。`StateContainer` 减少了这种开销，因此您“只需”定义状态和这些状态的视图。如果您喜欢编写更少的代码，我建议查看 Microsoft 文档：[`https://learn.microsoft.com/dotnet/communitytoolkit/maui/layouts/statecontainer`](https://learn.microsoft.com/dotnet/communitytoolkit/maui/layouts/statecontainer)。 总结 在本章中，您 *   了解了远程数据 *   学习了如何与之交互 *   介绍了常见的注意事项 *   通过 Open Weather API 查看了一个具体示例 *   构建了您自己的实现来使用 Open Weather API *   介绍了如何使用返回的数据 *   讨论了可能出错的情况 *   提供了处理这些情况的实现 *   了解了如何使用 Refit 降低实现的复杂性 *   添加了您的天气小部件 在下一章中，您将 *   了解各种平台上的权限以及如何请求它们。 *   学习如何使用 Geolocation API。 *   介绍如何在必要时编写自己的平台特定交互。 *   发现如何根据应用程序运行的平台调整 UI。 *   学习通过处理程序架构调整 UI。 源代码 本章的源代码可以在 GitHub 仓库中找到：[`https://github.com/Apress/Introducing-MAUI/tree/main/ch10`](https://github.com/Apress/Introducing-MAUI/tree/main/ch10)。 额外作业 在您的应用程序中访问远程数据有如此多的可能性！以下是一些我希望您考虑创建的额外小部件。 TODO 小部件 教程中构建的典型示例应用程序是一个 TODO 应用程序。我希望您扩展这个想法，并在您的应用程序中添加一个 TodoWidget。有几个 TODO API 可以用来实现这一点。您有喜欢使用的 TODO 服务吗？我个人喜欢 Microsoft TODO 选项。Microsoft 页面上有一些很好的文档可以帮助您入门：[`https://learn.microsoft.com/graph/todo-concept-overview`](https://learn.microsoft.com/en-us/graph/todo-concept-overview) 每日名言小部件 我知道我肯定喜欢受到一句让人感觉良好的名言的启发。您为什么不考虑构建一个小部件，每天刷新并向您展示一句每日名言呢？*They Said So Quotes API* 提供了一个很好的 API 来完成这项工作，文档托管在 [`https://quotes.rest/`](https://quotes.rest/)。您需要考虑的另一个概念是如何触发您的 `Scheduler` 类在午夜触发刷新。 NASA 太空每日一图小部件 我喜欢 NASA 的一些图像。能够看到太空深处真是太酷了！非常方便的是，他们有一套不错的 API，可以使您能够构建一个小部件并展示这些图像！NASA 网站上的文档确实很棒，应该能够指导您完成访问所需数据的过程。NASA API 文档可以在 [`https://api.nasa.gov/`](https://api.nasa.gov/) 找到。我真的很期待看到这些小部件的实际应用！ 第四部分 利用平台 11. 变得具体 在本章中，您将学习 .NET MAUI Essentials 以及它如何使您能够访问平台特定的 API，而无需担心任何平台特定的复杂性。两个具体的例子是在每个平台上请求权限和访问设备的地理位置信息。如果您确实需要与尚未为您抽象的特定平台 API 进行交互，您将探索需要什么。最后，您将介绍多种技术、概念和架构，使您能够根据应用程序运行的平台来调整 UI 和行为。 .NET MAUI Essentials 在上一章中，您创建了一个天气小部件。但是，您没有完成工作，因为它目前只加载夏威夷毛伊岛的天气。我不知道您怎么样，但我没有那么幸运能住在那里！在本节中，您将发现当前设备在经度和纬度方面的位置，然后将该信息发送到 Open Weather API，以获得用户当前位置的更准确的天气摘要。为了实现这一点，您需要理解两个关键概念：每个操作系统的权限系统，以及如何访问特定于 GPS 坐标的 API。幸运的是，.NET MAUI 涵盖了这两种情况，但您需要了解它们的工作原理以及任何平台特定的差异。让我们逐一了解一下。 权限 我在本书中一直在讨论的一个共同主题是，.NET MAUI 在处理每个受支持平台时承担了大量的繁重工作。权限也是如此，因为 .NET MAUI 抽象了大量的权限。值得注意的是，每个操作系统都是不同的。并非所有操作系统都需要某些功能的权限。请参阅 Microsoft 文档，了解 .NET MAUI 支持什么以及每个平台需要什么：[`https://learn.microsoft.com/dotnet/maui/platform-integration/appmodel/permissions-available-permissions`](https://learn.microsoft.com/dotnet/maui/platform-integration/appmodel/permissions-available-permissions)。 有两个关键方法使您能够与 .NET MAUI 中的权限系统进行交互。 检查权限状态 为了检查用户是否已经授予您的应用程序权限，您可以在类上使用 `CheckStatusAsync` 方法。对于您的天气小部件，您需要访问设备的地理位置信息。您有两个权限选项可供使用： *   `LocationWhenInUse`：这仅允许应用程序在前台打开时访问地理位置信息。 *   `LocationAlways`：这允许应用程序即使在后台时也能访问地理位置信息。这对于需要监控用户运动的锻炼跟踪应用程序特别有用。 您的应用程序只需要 `LocationWhenInUse` 选项。 ``` PermissionStatus status = await Permissions.CheckStatusAsync(); ``` 建议在请求权限之前检查其状态，以了解用户是否之前被询问过。在 iOS 上，您只被允许询问一次，然后您需要提示用户前往“设置”应用程序并启用权限，如果他们想改变主意的话。遗憾的是，Android 提供了一种不同的方法，即使之前没有提示过用户，也会返回 `Denied` 状态。在这种情况下，建议您调用 `ShouldShowRationale` 来检查用户是否真的被提示过。 `PermissionStatus` 的可能值如下： *   `Unknown`：权限处于未知状态，或者在 iOS 上，用户从未被提示过。 *   `Denied`：用户拒绝了权限请求。 *   `Disabled`：该功能在设备上被禁用。 *   `Granted`：用户已授予权限，或者它是自动授予的。 *   `Restricted`：处于受限状态。 请求权限 一旦您确认用户尚未被提示权限请求，您就可以继续使用 `Permissions.RequestAsync` 方法以及要请求的特定权限来提示他们。在您的示例中，这将是 `LocationWhenInUse` 权限。 ``` PermissionStatus status = await Permissions.RequestAsync(); ``` 值得注意的是，`RequestAsync` 方法需要在主线程或 UI 线程上运行。这是必需的，因为它可能导致呈现内置系统 UI，以询问用户是否希望授予权限。因此，无论何时您调用 `Permissions.RequestAsync`，您都必须确保您的代码已经在主线程上运行，使用 `MainThread.IsMainThread` 属性，或者您可以使用 `MainThread.InvokeOnMainThreadAsync` 方法分派到主线程。 最佳实践是仅在用户首次尝试使用特定功能时才提示他们授予权限。这有助于为用户提供关于为什么请求该权限的上下文。您还可能会发现不同的平台提供商（例如 Apple、Google 和 Microsoft）在审查和批准您提交到其商店的应用程序时应用不同的规则。为此，我建议使用最严格的规则，以节省您的精力和努力。 在您的应用程序中处理权限 以下代码部分来自 Microsoft 文档站点的推荐：[`https://learn.microsoft.com/dotnet/maui/platform-integration/appmodel/permissions?#example`](https://learn.microsoft.com/dotnet/maui/platform-integration/appmodel/permissions%253F%2523example)。它已被包含在内且未做更改，因为它确实有助于突出平台之间的差异。 首先，为此新功能创建新文件夹和类。将文件夹命名为 `Services`。在 `Services` 文件夹下添加一个新的接口文件，并将其命名为 `ILocationService.cs`。此新接口的内容应更新为以下内容： ``` namespace WidgetBoard.Services; public interface ILocationService { Task GetLocationAsync(); } ``` 这提供了一个位置服务实现将提供什么的定义：一个最终将返回 `Location` 对象的异步方法。 接下来，创建一个实现。在 `Services` 文件夹下添加一个新的类文件，并将其命名为 `LocationService.cs`。将初始内容修改为以下内容： ``` namespace WidgetBoard.Services; public class LocationService : ILocationService { } ``` 既然您有了一个空白类，您可以添加用于处理权限请求的方法，以备使用。 ``` private async Task CheckAndRequestLocationPermission() { PermissionStatus status = await Permissions.CheckStatusAsync(); if (status == PermissionStatus.Granted) { return status; } if (status == PermissionStatus.Denied && DeviceInfo.Platform == DevicePlatform.iOS) { // 提示用户在设置中打开 // 在 iOS 上，一旦权限被拒绝，可能无法再次从应用程序请求 return status; } if (Permissions.ShouldShowRationale()) { // 向用户提示关于为什么需要该权限的附加信息 } status = await Permissions.RequestAsync(); return status; } ``` 既然您已经添加了请求用户权限以使用设备上的地理位置 API 的能力，您可以继续使用它。 使用 Geolocation API .NET MAUI 提供了访问每个平台的地理位置 API 的能力，以检索表示运行应用程序的设备当前在世界中位置的经度和纬度。该 API 提供的完整详细信息可以在 [`https://learn.microsoft.com/dotnet/maui/platform-integration/device/geolocation`](https://learn.microsoft.com/dotnet/maui/platform-integration/device/geolocation) 找到。 注册地理位置服务 打开 `MauiProgram.cs` 文件并注册地理位置实现，以便您可以通过依赖注入层使用它。您需要将以下行添加到 `CreateMauiApp` 方法中： ``` builder.Services.AddSingleton(Geolocation.Default); ``` 使用地理位置服务 这意味着您现在可以在 `IGeolocation` 接口上添加依赖项，并且 .NET MAUI 会在任何地方为您提供一个实例。让我们在您的 `LocationService.cs` 文件中使用 `IGeolocation` 实现。您需要进行一些修改，因此我将逐一介绍。 在类的根目录中添加一个 `IGeolocation` 实现的字段。 ``` private readonly IGeolocation geolocation; ``` 在构造函数中分配 `IGeolocation` 实现。 ``` public LocationService(IGeolocation geolocation) { this.geolocation = geolocation; } ``` 提供返回 `Location` 对象的方法。 ``` public async Task GetLocationAsync() { return await MainThread.InvokeOnMainThreadAsync(async () => { var status = await CheckAndRequestLocationPermission(); if (status != PermissionStatus.Granted) { return null; } return await this.geolocation.GetLocationAsync(); }); } ``` 此实现首先确保您在主线程上运行，这是基于位置的访问所必需的。然后，它调用您的权限处理方法，如果应用程序有权限，则调用 `IGeolocation` 实现并返回结果 `Location` 对象。现在您已准备好使用 `LocationService`。 注册 LocationService 打开 `MauiProgram.cs` 文件并注册 `LocationService` 实现，以便您可以通过依赖注入层使用它。您需要将以下行添加到 `CreateMauiApp` 方法中： ``` builder.Services.AddSingleton(); ``` 使用 ILocationService 让我们在您的 `WeatherWidgetViewModel.cs` 文件中使用 `ILocationService` 实现。您需要进行一些修改，因此我将逐一介绍 在类的根目录中添加一个 `ILocationService` 实现的字段。 ``` private readonly ILocationService locationService; ``` 在构造函数中分配 `ILocationService` 实现；更改以**粗体**显示。 ``` public WeatherWidgetViewModel( IWeatherForecastService weatherForecastService, ILocationService locationService) { this.weatherForecastService = weatherForecastService; this.locationService = locationService; LoadWeatherCommand = new Command(async () => await LoadWeatherForecast()); } ``` 修改您的 `State` 枚举以包含一个新值，以便您可以处理权限访问出错的情况。添加一个 `PermissionError` 值，如下面以**粗体**所示。 ``` public enum State { None = 0, Loading = 1, Loaded = 2, Error = 3, PermissionError = 4 } ``` 修改您的 `LoadWeatherForecast` 方法，以调用您的新 `ILocationService` 实现来查找设备的位置，然后使用该位置调用 Open Weather API 来查找设备位置的天气。 ``` private async Task LoadWeatherForecast() { State = State.Loading; try { var location = await this.locationService.GetLocationAsync(); if (location is null) { State = State.PermissionError; return; } var forecast = await weatherForecastService.GetForecast(location.Latitude, location.Longitude); Temperature = forecast.Current.Temperature; Weather = forecast.Current.Weather.First().Main; IconUrl = forecast.Current.Weather.First().IconUrl; State = State.Loaded; } catch (Exception ex) { State = State.Error; } } ``` 您在这里引入了一些更改，所以让我们分解它们。首先，您调用 `locationService` 来获取设备的位置。如果它返回 null，则意味着应用程序没有权限，您将 `State` 设置为 `PermissionError`。如果您有权限，您将设备的当前位置传递给 `weatherForecastService.GetForecast` 方法。 向用户显示权限错误 您已经添加了新的状态值，并且在您无法检索权限设置或用户拒绝了对 `LocationWhenInUse` 功能的权限时，在视图模型中分配了它。现在，您可以在 UI 中添加支持以响应此值，并向用户显示适当的内容。打开 `WeatherWidgetView.xaml` 文件并进行以下修改。 在 `<ContentView.Resources>` 标签内添加转换器实例。 ``` 然后，您可以添加一个部分，当 `State` 属性等于 `PermissionError` 时，该部分将渲染。您应该将其添加到 `WeatherWidgetView.xaml` 文件中，位于以下部分之后： ``` ... ``` 您要添加的部分如下： 既然您已经添加了所有必需的代码片段来调用 Permissions 和 Geolocation API，您需要配置每个受支持的平台以启用位置权限。 配置平台特定组件 这就是 .NET MAUI 停止手把手指导您的地方，并要求您在平台特定文件夹中做一些工作。.NET MAUI 提供的许多 API，如文档站点此部分所述：[`https://learn.microsoft.com/dotnet/maui/platform-integration/`](https://learn.microsoft.com/dotnet/maui/platform-integration/)，都可能需要一定程度的平台特定设置。这将因平台而异。例如，对于触觉支持，只有 Android 需要一些设置，而对于 Geolocation API，所有平台都需要一些设置。幸运的是，如果您遗漏了任何平台特定的设置，.NET MAUI 会提供有用的异常和错误消息，并且它们通常指示修复问题所需的操作。像这样的主题确实使得您必须在您希望支持的每个平台上测试您的应用程序，以验证其行为是否符合预期。让我们设置每个平台，以便您的应用程序可以完全支持访问设备的当前位置。 Android Android 需要配置几个权限和功能，以便您的应用程序使用 `LocationWhenInUse` 权限。您可以在 `Platforms/Android/MainApplication.cs` 文件中配置它们，因此打开它并进行以下以**粗体**显示的添加： ``` using Android.App; using Android.Runtime; [assembly: UsesPermission(Android.Manifest.Permission.AccessCoarseLocation)] [assembly: UsesPermission(Android.Manifest.Permission.AccessFineLocation)] [assembly: UsesFeature("android.hardware.location", Required = false)] [assembly: UsesFeature("android.hardware.location.gps", Required = false)] [assembly: UsesFeature("android.hardware.location.network", Required = false)] namespace WidgetBoard; ``` 请注意，使用 `assembly` 关键字要求属性应用于程序集级别，而不是像当前 `[Application]` 属性用法那样应用于类。有关如何开始使用地理位置的更多参考，请参阅 Microsoft 文档：[`https://learn.microsoft.com/dotnet/maui/platform-integration/device/geolocation?tabs=android-get-started`](https://learn.microsoft.com/dotnet/maui/platform-integration/device/geolocation%253Ftabs%253Dandroid-get-started)。 如果您现在在 Android 上运行该应用程序，您将看到当您第一次将天气小部件添加到看板时，系统会向用户显示以下弹出窗口，询问他们是否允许您的应用程序使用位置功能。图 11-1 显示了在 Android 上运行应用程序的结果。 ![](img/530210_1_En_11_Fig1_HTML.png) 移动屏幕上应用程序的屏幕截图。它显示一个对话框，询问是否允许小部件看板访问精确或近似设备位置。 图 11-1 在 Android 上运行的应用程序，在首次将天气小部件添加到看板时显示权限提示 iOS/Mac Apple 要求您在定义应用程序使用该功能的过程中，指定您的应用程序想要使用地理位置功能的原因。您可以通过分别修改 `Platforms/iOS/Info.plist` 和 `Platforms/MacCatalyst/Info.plist` 文件来为 iOS 和 Mac Catalyst 配置此设置。两个文件都需要相同的更改，所以让我们打开它们并添加以下行。请注意，我选择在 Visual Studio Code 中编辑文件，因为我发现它提供了更好的编辑体验。Visual Studio 中有一个内置编辑器，但我个人更喜欢直接编辑 XML。在 `<dict>` 元素内添加以下行： ``` NSLocationWhenInUseUsageDescription 为了提供准确的天气信息。 ``` 有关如何开始使用地理位置的更多参考，请参阅 Microsoft 文档：[`https://learn.microsoft.com/dotnet/maui/platform-integration/device/geolocation?tabs=ios - get-started`](https://learn.microsoft.com/dotnet/maui/platform-integration/device/geolocation?tabs=ios%2520-%2520get-started) 如果您现在在 iOS 和 macOS 上运行该应用程序，您将看到当您第一次将天气小部件添加到看板时，系统会向用户显示以下弹出窗口，询问他们是否允许您的应用程序使用位置功能。图 11-2 显示了在 iOS 上运行应用程序的结果。 ![](img/530210_1_En_11_Fig2_HTML.jpg) 移动屏幕上应用程序的屏幕截图。它显示一个对话框，询问是否允许小部件看板使用精确设备位置。右侧的文本框显示“小部件框想要使用您当前的位置”。有“不允许”和“确定”按钮。 图 11-2 在 iOS（左）和 macOS（右）上运行的应用程序，在首次将天气小部件添加到看板时显示权限提示 Windows Windows 应用程序具有功能的概念，开发人员需要声明其应用程序中需要哪些功能。为了为您的应用程序执行此操作，您需要修改 `Platforms/Windows/Package.appxmanifest` 文件。请注意，我选择在 Visual Studio Code 中编辑文件，因为我发现它提供了更好的编辑体验。在 `<Capabilities>` 元素内添加以下行： ``` 有关如何开始使用地理位置的更多参考，请参阅 Microsoft 文档：[`https://learn.microsoft.com/dotnet/maui/platform-integration/device/geolocation?tabs=windows-get-started`](https://learn.microsoft.com/dotnet/maui/platform-integration/device/geolocation?tabs=windows-get-started)。 如果您现在在 Windows 上运行该应用程序，您不会看到权限请求弹出窗口。图 11-3 显示了在 Windows 上运行应用程序的结果。 ![](img/530210_1_En_11_Fig3_HTML.jpg) 天气应用程序的屏幕截图显示温度为 16.8 摄氏度。天气指示为多云。屏幕上有 5 个位置显示“点击添加小部件”。 图 11-3 在 Windows 上运行的应用程序，在首次将天气小部件添加到看板时显示权限提示 平台特定 API 访问 虽然 .NET MAUI 确实为您提供了许多开箱即用的功能，但有时您可能需要编写自己的与平台特定层的交互来实现您的目标。在特定平台上可以实现的任何功能也可以在 .NET MAUI 应用程序中实现。您可能只需要自己完成繁重的工作。如果您的实现被认为对其他开发人员足够有用，您应该向 .NET MAUI 团队提出更改建议。在 .NET MAUI 中构建平台特定代码时，您可以使用两个主要概念。让我们通过一个简单的示例来了解每个概念，该示例构建一个 `LocationService`，返回每个平台提供商（例如 Google、Apple 和 Microsoft）总部的经度和纬度。 使用编译器指令的平台特定代码 在 .NET MAUI 应用程序上工作时，您很可能会遇到 `#if` 编译器指令的用法。我不是它们的忠实粉丝，但我承认在某些情况下它们确实提供了价值。 ``` namespace WidgetBoard.Services; public class PlatformLocationService : ILocationService { public Task GetLocationAsync() { Location location; #if ANDROID location = new Location(37.419857, -122.078827); #elif WINDOWS location = new Location(47.639722, -122.128333); #else location = new Location(37.334722, -122.008889); #endif return Task.FromResult(location); } } ``` 上面的代码将根据目标平台以不同的方式编译。Android 平台的结果编译代码如下所示： ``` namespace WidgetBoard.Services; public class PlatformLocationService : ILocationService { public Task GetLocationAsync() { Location location; location = new Location(37.419857, -122.078827); return Task.FromResult(location); } } ``` 这意味着只有特定于平台的代码才会被编译并交付到该平台。这种方法在这种场景下效果很好，但是一旦您需要使用多个类或其他平台特定的库，代码很快就会变得复杂。在更复杂的场景中，您可以使用为您创建的项目中的平台特定文件夹。 平台文件夹中的平台特定代码 我在第 2 章中简要介绍了这些文件夹。每个平台都有一个文件夹，每个文件夹中的文件（例如 `/Platforms/Android/`）只有在您针对该平台时才会被编译。为了从上一节创建相同的 `PlatformLocationService`，您首先需要在 `Services` 文件夹下创建一个分部类，内容如下： ``` namespace WidgetBoard.Services; public partial class MultiPlatformLocationService : ILocationService { } ``` 上面的代码现在无法编译，因为您还没有实现 `ILocationService`。这是预期的，直到您添加平台特定的实现，所以不用担心。您添加了 `partial` 关键字，因为这只是一个部分实现。您稍后将添加的平台特定文件和类将完成此部分实现。 接下来，您需要创建您的 Android 平台特定实现。为此，您在 `/Platforms/Android/` 文件夹下添加一个新的类文件，并将其命名为 `PlatformLocationService.cs`，就像上面一样。您希望将其内容修改为以下内容： ``` namespace WidgetBoard.Services; public partial class MultiPlatformLocationService { public Task GetLocationAsync() { return Task.FromResult(new Location(37.419857, -122.078827)); } } ``` 此类仅在针对 Android 平台时才会被编译，因此您会得到与“使用编译器指令的平台特定代码”部分中非常相似的编译输出。关键区别在于您不需要添加任何那些令人不快的 `#if` 指令。以这种方式构建平台特定实现时，您的分部类的 `namespace` 必须匹配！否则，编译器将无法构建单个类。 覆盖平台特定 UI .NET MAUI 的一个基本部分是它利用底层平台控件来处理我们应用程序的渲染。这将导致我们的应用程序在每个平台上看起来不同。在大多数情况下，这被认为是一件好事，因为应用程序与平台的外观和感觉保持一致。但是，有时您需要覆盖一些平台特定的渲染，或者甚至只是调整控件在特定平台上的应用程序中的渲染方式。 OnPlatform 需要更改控件属性的一个常见示例是文本大小或控件周围间距（`Margin` 或 `Padding`）的调整。我总是发现，要让应用程序感觉非常流畅和精致，最终的润色可能会导致需要针对每个平台调整这样的细节。有两种主要方法可以实现这一点，它们取决于您是 XAML 还是 C# 导向的 UI 构建者。让我们通过一个示例来了解两者。 OnPlatform 标记扩展 如前所述，XAML 在可以编写和实现的内容方面功能不那么丰富。因此，.NET MAUI 提供了额外的功能来克服这些限制。其中一个例子是 OnPlatform 标记扩展。XAML 标记扩展通过允许从各种来源设置元素属性来帮助增强 XAML 的能力和灵活性。 您可能会决定在您的 `ClockWidgetView.xaml` 文件中，`FontSize` 属性对于 iOS 和 Android 来说太大，并选择仅为这些平台更改它。让我们看看代码，以及如何根据应用程序运行的平台修改属性。 上面的代码显示 `FontSize` 属性当前固定为值 `60`。使用 `OnPlatform` 标记扩展，您可以根据应用程序运行的平台更改此值。以下代码示例显示了如何保留默认值 60，然后为您希望的平台覆盖它： ``` FontSize="{OnPlatform Default=60, Android=25, iOS=30}" ``` 上面的代码示例说明，所有平台默认使用 `FontSize` 为 `60`，除非应用程序在 Android 上运行，将使用值 `25`，或者如果应用程序在 iOS 上运行，将使用值 `30`。 条件语句 如果您用 C# 构建了 UI，或者至少想以类似的方式修改 `Label` 控件的 `FontSize` 属性，您可以编写以下条件 C# 语句： ``` public ClockWidgetView() { if (DeviceInfo.Platform == DevicePlatform.Android) { FontSize = 25; } else if (DeviceInfo.Platform == DevicePlatform.iOS) { FontSize = 30; } else { FontSize = 60; } } ``` 有关使用 `OnPlatform` 标记扩展以及其他可能使您能够自定义应用程序的标记扩展的更多信息，请参阅 Microsoft 文档：[`https://learn.microsoft.com/dotnet/maui/xaml/markup-extensions/consume#onplatform-markup-extension`](https://learn.microsoft.com/dotnet/maui/xaml/markup-extensions/consume%2523onplatform-markup-extension)。 有时，仅仅像这样覆盖值是不够的。对于更复杂的场景，您需要考虑一个对 .NET MAUI 来说全新的架构，那就是处理程序架构。 处理程序 处理程序是 .NET MAUI 真正闪耀的领域！如果您来自 Xamarin.Forms 背景，您会欣赏自定义渲染器带来的痛苦。如果您没有任何 Xamarin.Forms 经验，您非常幸运！我不会深入探讨旧方法的细节，因为这是一本关于 .NET MAUI 的书，而不是过去；但是，我认为讨论旧问题以及新的处理程序架构如何克服它们是有价值的。在 Xamarin.Forms 和 .NET MAUI 中，我们主要使用抽象控件构建用户界面：在 Microsoft 命名空间中定义的控件，而不是任何特定的平台控件。这些控件最终需要映射到平台特定层。在 Xamarin.Forms 时代，您会有一个自定义渲染器。渲染器负责了解抽象控件以及平台特定控件，并在两者之间映射属性值和事件处理程序等。这被认为是一种紧密耦合的设计，这意味着增强控件及其渲染变得非常困难。如果您想覆盖一小部分行为，您必须实现一个完整的渲染器，负责映射所有属性/事件。这非常痛苦！ 在 .NET MAUI 中，渲染器的概念已被完全替换为处理程序。这种新架构在 .NET MAUI 命名空间中的抽象控件和在我们的应用程序中渲染的底层平台特定控件之间提供了一些额外的层。这被认为是更加松散耦合的，主要是因为每个控件将实现多个接口，处理程序负责与接口交互，而不是与特定控件交互。这有许多好处，包括多个控件可以实现相同的接口，并最终依赖于同一个处理程序。它还提供了定义更小的通用功能块的能力，并且众所周知，更小的类和文件更容易阅读、跟踪，最终也更容易维护。图 11-4 显示了 .NET MAUI 中的抽象 `Button` 类如何映射到每个平台上的特定控件。 ![](img/530210_1_En_11_Fig4_HTML.png) 从上到下的跨平台控件、处理程序和平台视图层的图示。顶层由按钮组成，中间层由不同平台中的按钮处理程序组成，底层由 UI 按钮和 Appcompat 按钮组成。 图 11-4 .NET MAUI 中的处理程序架构 如果您想创建一个需要映射到平台特定实现的新控件，您应该遵循图 11-4 中显示的模式。例如，如果您以这种方式将您的 `FixedWidgetBoard` 作为一个控件，您还需要创建一个 `IFixedWidgetBoard` 接口，然后创建一个 `FixedWidgetBoardHandler`，然后从虚拟视图映射到平台视图。您在您的场景中没有采用这种方法，因为没有好处。事实上，它会导致更多的代码，因为您需要单独映射到每个平台。这个概念听起来总是会导致更多的努力；然而，在 `Button` 的情况下，这是有道理的，因为每个平台已经定义了按钮是什么以及它的行为方式。通常，作为应用程序开发人员，您将使用现有控件，而不是构建自己的控件，因此您不需要构建图 11-4 中看到的所有内容，您可以通过使用处理程序来自定义控件。 使用映射器自定义控件 *映射器* 是处理程序架构的关键。它们定义了当属性更改或命令在跨平台控件和平台特定视图之间发送时将执行的操作。这个信息本身可能不是很有帮助，但是一旦您了解了如何修改这些操作或提供新的操作，您就可以开始理解这有多么强大。大多数 .NET MAUI 处理程序都在 `Microsoft.Maui.Handlers` 命名空间中，这使得它们相对容易发现。这条规则有几个例外，这些例外在其文档中定义：[`https://learn.microsoft.com/dotnet/maui/user-interface/handlers/#handler-based-views`](https://learn.microsoft.com/dotnet/maui/user-interface/handlers/%2523handler-based-views)。重要的是要注意，通过修改处理程序的映射器，您将覆盖它处理的所有控件实现的行为。您可以通过创建一个继承自您希望增强的控件（例如 `Button`）的类（例如 `MyButton`），然后让您的处理程序针对新类（`MyButton`）来克服这一点。 映射器自定义的范围 .NET MAUI 中所有利用处理程序架构的控件也提供 `HandlerChanging` 和 `HandlerChanged` 事件，或者 `OnHandlerChanging` 和 `OnHandlerChanged` 方法，这意味着您可以订阅它们并自定义特定控件实例的外观和感觉。 进一步阅读 以这种方式覆盖控件的一个很好的例子是 Telerik 开发人员 Peter Marchev 的演讲，展示了如何使用非常有限的代码量自定义其图表控件中的各个组件。该演讲可以在 [`www.youtube.com/watch?v=s7WfTT-MVSg`](http://www.youtube.com/watch%253Fv%253Ds7WfTT-MVSg) 观看。 总结 在本章中，您 *   了解了各种平台上的权限以及如何请求它们 *   学习了如何使用 Geolocation API *   在必要时编写了您自己的平台特定交互 *   发现了如何根据应用程序运行的平台调整 UI *   通过使用处理程序架构进一步调整了 UI 在下一章中，您将 *   了解什么是测试以及为什么它很重要。 *   介绍什么是单元测试以及如何将其应用于 .NET MAUI 应用程序。 *   了解什么是快照测试以及如何实现它。 *   了解设备测试以及如何将它们应用于您的应用程序。 *   展望未来，获得更多测试的好处。 源代码 本章的源代码可以在 GitHub 仓库中找到：[`https://github.com/Apress/Introducing-MAUI/tree/main/ch11`](https://github.com/Apress/Introducing-MAUI/tree/main/ch11)。 额外作业 您只是触及了 .NET MAUI 为您提供的平台集成 API 的表面。我希望您查看其他可能的 API，并构建您自己的能够从中受益的小部件。平台集成 API 的文档可以在 [`https://learn.microsoft.com/dotnet/maui/platform-integration/`](https://learn.microsoft.com/dotnet/maui/platform-integration/) 找到。 气压计小部件 您可以使用 Barometer API 来向用户报告环境气压。事实上，这可能是对天气小部件的一个很好的补充，而不是一个全新的小部件。此 API 的文档可以在 [`https://learn.microsoft.com/dotnet/maui/platform-integration/device/sensors?#barometer`](https://learn.microsoft.com/dotnet/maui/platform-integration/device/sensors?#barometer) 找到。 地理编码查找 我不愿意为我并不真正需要的位置访问权限启用权限。也许您可以增强您的天气小部件，允许用户提供他们最近的城市、城镇或邮政编码，然后使用 Geocoding API 反向查找 Open Weather API 所需的经度和纬度信息。Geocoding API 的文档可以在 [`https://learn.microsoft.com/dotnet/maui/platform-integration/device/geocoding`](https://learn.microsoft.com/dotnet/maui/platform-integration/device/geocoding) 找到。 12. 测试 测试是软件开发过程中如此重要的一部分；它使您能够验证您交付的内容是否符合要求，并验证软件的行为是否正确。它还提供了在您构建的产品中捕获回归的安全网。有许多不同的方法来设计和编写测试，以及它们在软件开发过程中的位置。本章的目的不是提供对这些方法的全面了解，但它将向您介绍测试 .NET MAUI 应用程序的各种方法，为什么它们可能有益，并激发您深入学习使用它们的兴趣。 单元测试 单元测试是确保应用程序的小单元（通常是方法或类）满足其设计并按预期运行的过程。测试如此小的代码单元的一个主要好处是，它使您更容易识别问题可能在哪里，或者作为回归的一部分潜入。在我的职业生涯中，我在许多遗留系统上工作过，这些团队的团队忽略了应用单元测试，在大型系统中试图识别错误原因的经历在时间和金钱上确实可能代价高昂。尽管单元测试出现在本书的末尾，但它是一个应该在开发过程中早期采用的概念。单元测试可以帮助设计和构建更易于阅读和维护的代码，因为它迫使您公开这些小功能单元，并最终遵循 SOLID 原则。单元测试本身不会捕获系统中的所有错误，不应作为测试应用程序的唯一手段。当与其他形式的测试（如集成测试、功能测试或端到端测试）结合使用时，您可以建立对应用程序稳定并交付所需内容的信心。让我们看看如何用 .NET MAUI 实现单元测试。 .NET MAUI 中的单元测试 顾名思义，.NET MAUI 应用程序是基于 .NET 的项目，这意味着可以使用任何现有的基于 .NET 的单元测试框架。就目前而言，默认的 .NET MAUI 项目与单元测试项目不兼容。我将在“向解决方案添加单元测试项目”部分介绍如何解决这个问题。有三个众所周知的框架在 Visual Studio 中带有模板支持，这意味着您可以通过“文件 ➤ 添加新项目”选项创建它们。下面列出了这三个框架。 xUnit xUnit 似乎是 .NET MAUI 团队的选择。一个主要原因可能是支持在实际设备上运行基于 xUnit 的单元测试，这意味着您可以测试特定于设备的实现。[`https://xunit.net`](https://xunit.net) NUnit NUnit 是我的老爱好了。过去我在很多项目上都使用过它！它有一些很棒的功能，比如能够使用多组数据运行相同的测试用例，以减少您需要编写并最终维护的测试代码量。[`https://nunit.org`](https://nunit.org) MSTest MSTest 是一个由 Microsoft 构建和提供的测试框架。它看起来不像 NUnit 或 xUnit 那样功能丰富，但它仍然做得很好。[`https://learn.microsoft.com/dotnet/core/testing/unit-testing-with-mstest`](https://learn.microsoft.com/dotnet/core/testing/unit-testing-with-mstest) 您选择的测试框架 本书将使用 xUnit，主要是因为它带来的好处，即能够在设备上运行单元测试。xUnit 中的测试使用 `[Fact]` 属性进行装饰，期望作为测试方法的作者，您将以定义测试将证明为真的事实的方命名它们。大多数测试框架都非常相似，并且在识别测试的关键词方面往往有所不同。使用您最熟悉的任何测试框架。如果您对任何一个都没有太多经验，也许可以尝试每个，看看哪个给您带来最佳体验。归根结底，您将构建和维护这些测试，因此它需要使您和您的团队受益。 添加您自己的单元测试 您需要遵循一些步骤来确保您可以对 .NET MAUI 应用程序进行单元测试。让我们向解决方案添加一个测试项目，然后进行必要的更改。 向解决方案添加单元测试项目 ![](img/530210_1_En_12_Fig1_HTML.jpg) 一个屏幕截图，表示添加新项目的仪表板。它表示左侧面板上的最近项目模板。在右侧，它从项目选项列表中突出显示了 x-unit 测试项目。底部有一个“下一步”按钮。 图 12-1 Visual Studio 中的“添加新项目”对话框 1. 单击 **文件** 菜单。 2. 单击 **添加**。 3. 单击 **新建项目**。 4. 在 **搜索模板** 框中输入 *Test*。图 12-1 显示了 Visual Studio 中的“添加新项目”对话框。 1. 选择 **xUnit 测试项目**。 2. 单击 **下一步**。 3. 输入项目名称。我选择了 *WidgetBoard.Tests*，并发现附加 .Tests 或 .UnitTests 提供了一种区分应用程序和测试项目的常用方法。这也是一种常见的命名约定，可以在 CI 管道中运行时简化对所有单元测试项目的搜索。我将在第 14 章中更详细地介绍这一点。 4. 单击 **下一步**。 5. 选择框架。默认值应该没问题；只需确保它与 .NET MAUI 应用程序项目的目标版本匹配。 6. 单击 **创建**。 修改您的应用程序项目以针对 net7.0 遗憾的是，当前的 .NET MAUI 项目模板不包含 net7.0 目标框架，这意味着它最初与标准单元测试项目不兼容。为了纠正这一点，您可以手动添加 net7.0 目标框架。在 Visual Studio Code 或您喜欢的文本编辑器中打开 `WidgetBoard/WidgetBoard.csproj` 文件，并进行以下更改。 修改第一个 `TargetFrameworks` 元素以包含 `net7.0`；更改以**粗体**显示： ``` net7.0;net7.0-android;net7.0-ios;net7.0-maccatalyst ``` 向 `OutputType` 元素添加一个 `Condition` 属性；更改以**粗体**显示： ``` Exe ``` 没有这第二个更改，您将看到一个编译错误，报告 *error CS5001: Program does not contain a static 'Main' method suitable for an entry point*。这是因为您正在构建一个应用程序，而 .NET 应用程序期望有一个静态的 `Main` 方法作为应用程序的入口点。.NET MAUI 应用程序的 `OutputType` **必须**是 `Exe`，这可能会让人感到有些困惑，因为您最终很少会得到一个将要交付的 exe 文件。如果您正在针对更新版本的 .NET MAUI 进行构建，您可以将 `net7.0` 替换为您正在使用的版本，例如 `net8.0`。 添加对要测试的项目的引用 现在您需要从您的测试项目向主应用程序项目添加一个引用。 ![](img/530210_1_En_12_Fig2_HTML.jpg) 一个屏幕截图，标题为“引用管理器，widget board dot tests”，突出显示了 widget board 的名称和路径。在左侧面板上，它突出显示了“项目”下拉选项。 图 12-2 Visual Studio 中的引用管理器 1. 右键单击 **WidgetBoard.Tests**。 2. 单击 **添加**。 3. 单击 **项目引用**。 4. 从列表中选择 **WidgetBoard**。图 12-2 显示了 Visual Studio 中的“引用管理器”对话框。 1. 单击 **确定**。 修改您的测试项目以使用 MAUI 依赖项 最后一步是让您的测试项目像主应用程序项目一样引入 .NET MAUI 依赖项。在 Visual Studio Code 或您喜欢的文本编辑器中打开 `WidgetBoard.Tests/WidgetBoard.Tests.csproj` 文件，并进行以下更改 将 `<UseMaui>true</UseMaui>` 添加到顶层的 `PropertyGroup` 元素中，现在应如下所示；更改以**粗体**显示： ``` net7.0 enable enable true false ``` 现在您已经设置好了一切，可以开始编写和运行您的单元测试了。 测试您的视图模型 MVVM 架构非常适合对每个单独的组件进行单元测试。首先，您需要在 *WidgetBoard.Tests* 项目中创建一个 `ViewModels` 文件夹，然后添加一个名为 `BoardDetailsPageViewModelTests.cs` 的新类文件。保持文件夹和测试的名称与它们正在测试的代码相似是一种很好的做法，以便于组织和定位。现在您可以添加您的第一组测试。 测试 BoardDetailsPageViewModel 在您刚刚创建的类文件中，添加以下内容： ``` [Fact] public void SaveCommandCannotExecuteWithoutBoardName() { var viewModel = new BoardDetailsPageViewModel(null, null); Assert.Null(viewModel.BoardName); Assert.False(viewModel.SaveCommand.CanExecute(null)); } [Fact] public void SaveCommandCanExecuteWithBoardName() { var viewModel = new BoardDetailsPageViewModel(null, null); viewModel.BoardName = "Work"; Assert.True(viewModel.SaveCommand.CanExecute(null)); } ``` 测试 INotifyPropertyChanged 我在第 4 章中介绍过，`INotifyPropertyChanged` 是保持视图和视图模型同步的机制；因此，通过确保视图模型在应该触发 `PropertyChanged` 事件时触发它，来验证它们是否正确实现了 `INotifyPropertyChanged` 是非常有用的。 以下测试显示了如何创建 `BoardDetailsPageViewModel` 的实例，订阅 `PropertyChanged` 事件，修改您期望触发 `PropertyChanged` 事件的属性，然后 `Assert` 该事件已被调用： ``` [Fact] public void SettingBoardNameShouldRaisePropertyChanged() { var invoked = false; var viewModel = new BoardDetailsPageViewModel(null, null); viewModel.PropertyChanged += (sender, e) => { if (e.PropertyName.Equals(nameof(BoardDetailsPageViewModel.BoardName))) { invoked = true; } }; viewModel.BoardName = "Work"; Assert.True(invoked); } ``` 这为您提供了信心，知道如果 `BoardName` 没有在您的用户界面中显示，那么问题可能不在视图模型内部。 测试异步操作 许多现代应用程序都涉及某种级别的异步操作，一个完美的例子是您使用 Open Weather API 来加载当前位置的天气。`WeatherWidgetViewModel` 依赖于您在 10 章中创建的 `IWeatherForecastService` 接口的实现。针对像这样的特定实现的单元测试可能被认为是不可靠的。不可靠的测试是提供不一致结果的测试。Web 服务访问在单元测试时可能会表现出这种行为，因为 API 有访问限制或其他可能影响可靠测试运行的潜在问题。为了消除测试的不可靠性，您可以创建一个模拟实现，提供一组一致的行为。 创建您的 ILocationService 模拟 在您的 *WidgetBoard.Tests* 项目中创建一个新文件夹，并将其命名为 `Mocks`。我之前介绍过这一点，但以这种方式组织您的代码确实可以使其更易于维护。有了这个新文件夹，您可以在其中创建一个新的类文件，并将其命名为 `MockLocationService.cs`。将内容修改为以下内容： ``` using WidgetBoard.Services; namespace WidgetBoard.Tests.Mocks; internal class MockLocationService : ILocationService { private readonly Location? location; private readonly TimeSpan delay; private MockLocationService(Location? mockLocation, TimeSpan delay) { location = mockLocation; this.delay = delay; } internal static ILocationService ThatReturns(Location? location, TimeSpan after) => new MockLocationService(location, after); internal static ILocationService ThatReturnsNoLocation(TimeSpan after) => new MockLocationService(null, after); public async Task GetLocationAsync() { await Task.Delay(this.delay); return this.location; } } ``` 您为 `GetLocationAsync` 方法提供的实现强制延迟，基于构造函数中提供的 `TimeSpan` 参数，以模拟网络延迟，然后返回构造函数中提供的位置。 在构建模拟时，我非常喜欢使用的一个关键细节是，使它们在测试中的使用尽可能易于阅读。您可以看到 `MockLocationService` 不能被实例化，因为它有一个私有构造函数。这意味着要使用它，您必须使用 `ThatReturns` 或 `ThatReturnsNoLocation` 方法。看看这个，看看它有多易读： ``` MockLocationService.ThatReturns(new Location(0.0, 0.0), after: TimeSpan.FromSeconds(2)); ``` 上面的代码比下面的代码易读得多，因为它包含了意图： ``` new MockLocationService(new Location(0.0, 0.0), TimeSpan.FromSeconds(2)); ``` 创建您的 WeatherForecastService 模拟 您可以将第二个文件添加到 `Mocks` 文件夹中，并将此类文件命名为 `MockWeatherForecastService.cs`。将内容修改为以下内容： ``` using WidgetBoard.Communications; namespace WidgetBoard.Tests.Mocks; internal class MockWeatherForecastService : IWeatherForecastService { private readonly Forecast? forecast; private readonly TimeSpan delay; private MockWeatherForecastService(Forecast? forecast, TimeSpan delay) { this.forecast = forecast; this.delay = delay; } internal static IWeatherForecastService ThatReturns(Forecast? forecast, TimeSpan after) => new MockWeatherForecastService(forecast, after); internal static IWeatherForecastService ThatReturnsNoForecast(TimeSpan after) => new MockWeatherForecastService(null, after); public async Task GetForecast(double latitude, double longitude) { await Task.Delay(this.delay); return forecast; } } ``` 您为 `GetForecast` 方法提供的实现强制延迟，基于构造函数中提供的 `TimeSpan` 参数，以模拟网络延迟，然后返回构造函数中提供的预报。 创建您的异步测试 有了模拟，您可以编写测试来验证您的应用程序在调用异步和潜在长时间运行操作时的行为。您需要在 `WidgetBoard.Tests` 项目的 `ViewModels` 文件夹中添加一个新的类文件，并将其命名为 `WeatherWidgetViewModelTests.cs`，然后将内容修改为以下内容： ``` using WidgetBoard.Tests.Mocks; using WidgetBoard.ViewModels; namespace WidgetBoard.Tests.ViewModels; public class WeatherWidgetViewModelTests { } ``` 现在您可以继续添加三个测试来覆盖各种不同的场景。 ``` [Fact] public async Task NullLocationResultsInPermissionErrorState() { var viewModel = new WeatherWidgetViewModel( MockWeatherForecastService.ThatReturnsNoForecast(after: TimeSpan.FromSeconds(5)), MockLocationService.ThatReturnsNoLocation(after: TimeSpan.FromSeconds(2))); await viewModel.InitializeAsync(); Assert.Equal(State.PermissionError, viewModel.State); Assert.Null(viewModel.Weather); } ``` 正如其名称所示，第一个测试验证如果从 `ILocationService` 实现返回 `null` 位置，视图模型 `State` 将被设置为 `PermissionError`，并且不会设置 `Weather`。 ``` [Fact] public async Task NullForecastResultsInErrorState() { var viewModel = new WeatherWidgetViewModel( MockWeatherForecastService.ThatReturnsNoForecast(after: TimeSpan.FromSeconds(5)), MockLocationService.ThatReturns(new Location(0.0, 0.0), after: TimeSpan.FromSeconds(2))); await viewModel.InitializeAsync(); Assert.Equal(State.Error, viewModel.State); Assert.Null(viewModel.Weather); } ``` 正如其名称所示，第二个测试验证如果从 `IWeatherForecastService` 实现返回 `null` 预报，视图模型 `State` 将被设置为 `Error`，并且不会设置 `Weather`。 ``` [Fact] public async Task ValidForecastResultsInSuccessfulLoad() { var weatherForecastService = MockWeatherForecastService.ThatReturns( new Communications.Forecast { Current = new Communications.Current { Temperature = 18.0, Weather = new Communications.Weather[] { new Communications.Weather { Icon = "abc.png", Main = "Sunshine" } } } }, after: TimeSpan.FromSeconds(5)); var locationService = MockLocationService.ThatReturns( new Location(0.0, 0.0), after: TimeSpan.FromSeconds(2)); var viewModel = new WeatherWidgetViewModel( weatherForecastService, locationService); await viewModel.InitializeAsync(); Assert.Equal(State.Loaded, viewModel.State); Assert.Equal("Sunshine", viewModel.Weather); } ``` 正如其名称所示，最后一个测试验证如果从 `IWeatherForecastService` 实现返回有效的预报，视图模型 `State` 将被设置为 `Loaded`，并且 `Weather` 将被正确设置。 测试您的视图 编写单元测试来验证视图的行为是可能的。 创建您的 ClockWidgetViewModel 模拟 为了验证您的 `ClockWidgetView`，您需要为其提供一个视图模型。您的 `ClockWidgetViewModel` 目前有一些复杂性，这将使其难以在测试中使用。它显示当前日期/时间。让我们创建一个模拟来消除这个潜在的困难。在您的 `Mocks` 文件夹中，添加一个名为 `MockClockWidgetViewModel.cs` 的新类文件，并将内容修改为匹配以下内容： ``` using WidgetBoard.ViewModels; namespace WidgetBoard.Tests.Mocks; public class MockClockWidgetViewModel : IWidgetViewModel { public int Position { get; set; } public string Type => "Mock"; public MockClockWidgetViewModel(DateTime time) { Time = time; } public DateTime Time { get; } public Task InitializeAsync() => Task.CompletedTask; } ``` 现在您可以在您的单元测试中使用它来验证您的 `ClockWidgetView` 是否正确绑定到其视图模型。 创建您的视图测试 首先，在您的 *WidgetBoard.Tests* 项目中创建一个 `Views` 文件夹，然后添加一个名为 `ClockWidgetView.cs` 的新类文件。 ``` using WidgetBoard.Tests.Mocks; using WidgetBoard.Views; namespace WidgetBoard.Tests.Views; public class ClockWidgetViewTests { [Fact] public void TextIsUpdatedByTimeProperty() { var time = new DateTime(2022, 01, 01); var clockWidget = new ClockWidgetView(); Assert.Null(clockWidget.Text); clockWidget.WidgetViewModel = new MockClockWidgetViewModel(time); Assert.Equal(time.ToString(), clockWidget.Text); } } ``` 测试 `TextIsUpdatedByTimeProperty` 创建一个新的 `ClockWidgetView`，分配您的新 `MockClockWidgetViewModel`，然后验证小部件的 Text 属性是否通过其绑定正确更新以反映视图模型上 Time 属性的值。 设备测试 设备测试实际上是一种单元测试的形式；然而，它提供了一些独特的能力，因此它值得拥有自己的顶级部分。它本质上使您能够编写可以在设备上运行的单元测试，从而真正测试任何平台特定的功能。一个完美的例子是测试您在上一章中实现的 `PlatformLocationService`，以返回每个平台提供商总部的经度和纬度坐标。 创建设备测试项目 您需要创建另一个项目来处理设备测试的运行。GitHub 仓库上的文档涵盖了所有需要的内容，因此请访问 [`https://github.com/shinyorg/xunit-maui`](https://github.com/shinyorg/xunit-maui)。如果您遇到困难，请查看名为 *WidgetBoard.DeviceTests* 的代码仓库；那里有一个已经创建好的项目可以用作模板。 添加设备特定测试 ``` using WidgetBoard.Services; using Xunit; namespace WidgetBoard.DeviceTests.Services; public class PlatformLocationServiceTests { [Fact] public async Task GetLocationAsyncWillReturnPlatformSpecificLocation() { var locationService = new PlatformLocationService(); var location = await locationService.GetLocationAsync(); #if ANDROID Assert.Equal(37.419857, location.Latitude); Assert.Equal(-122.078827, location.Longitude); #elif WINDOWS Assert.Equal(47.639722, location.Latitude); Assert.Equal(-122.128333, location.Longitude); #else Assert.Equal(37.334722, location.Latitude); Assert.Equal(-122.008889, location.Longitude); #endif } } ``` 既然您已经编写了测试，您可以在您的设备上运行它们。 运行设备特定测试 为了在设备上运行您的测试，您首先需要将您的 *WidgetBoard.DeviceTests* 项目设置为启动项目。您可以按如下方式执行此操作： *   在解决方案资源管理器中右键单击 *WidgetBoard.DeviceTests* 项目。 *   选择 **设置为启动项目**。 现在从 Visual Studio 启动应用程序。图 12-3 显示了在 Windows 上运行的设备测试运行器屏幕。 ![](img/530210_1_En_12_Fig3_HTML.jpg) 一个标题为“测试运行器”的屏幕截图，表示名为“widget board dot device tests”的测试程序集。有“运行所有测试”和“致谢”按钮。 图 12-3 Windows 平台上的设备测试运行器 您可以单击特定测试并选择运行它，或者您可以简单地 **运行所有测试**。这部分完全是手动的，因此需要人工来执行这些任务，但它可以根据测试的需要运行任意长时间。 最后，您将看到测试运行的结果，您可以单击它们以查看更多信息。图 12-4 显示了设备测试运行器和一组测试结果。 ![](img/530210_1_En_12_Fig4_HTML.jpg) 一个标题为“widget board dot device tests”的屏幕截图，表示位置服务测试结果的状态为成功。 图 12-4 GetLocationAsyncWillReturnPlatformSpecificLocation 设备测试的测试运行结果 您可以在您支持的所有平台上运行这些测试，以确保代码按预期工作。 快照测试 快照测试类似于单元测试，但它避免了需要编写 Assert 语句来手动定义测试中的每个期望。相反，测试的结果与一个 *黄金主副本* 进行比较。黄金主副本是您作为测试作者接受的先前测试运行的快照，作为后续测试运行的预期结果。快照可以是任何东西，从应用程序的屏幕截图到内存中对象的序列化。如果您查看一下您在上一节中进行单元测试的 `WeatherWidgetViewModel`，您可以看到 `ValidForecastResultsInSuccessfulLoad` 测试状态的序列化将导致创建以下黄金主副本： ``` { LoadWeatherCommand: {}, IconUrl: https://openweathermap.org/img/wn/abc.png@2x.png, State: Loaded, Temperature: 18.0, Weather: Sunshine, Type: Weather } ``` 当运行此测试时，每次都会将 `WeatherWidgetViewModel` 的序列化输出与上述黄金主副本进行比较。如果任何值与黄金主副本中的值不同，测试将失败。 对您的应用程序进行快照测试 为了对您的应用程序进行快照测试，您将使用一个名为 *VerifyTests* 的优秀库。VerifyTests 有一些非常棒的文档和示例，可以帮助您入门，网址为 [`https://github.com/VerifyTests/Verify`](https://github.com/VerifyTests/Verify)。您还需要使用 `Verify.Xunit` NuGet 包。我选择创建一个单独的项目，只是为了在此示例中保持清晰的分离。您可以重复“向解决方案添加单元测试项目”和“添加对要测试的项目的引用”部分中的步骤，只是您将


```

```

```

```

```

```

```

``` 
```

```

```

```
