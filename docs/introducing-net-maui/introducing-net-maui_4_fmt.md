# 3. .NET MAUI 的基础

在本章中，您将解构第 2 章中创建的项目，并深入了解每个关键区域。重点是提供.NET MAUI 单项目外观的良好概述，每个关键组件的位置以及一些常见的增强方法。

## 项目结构

.NET MAUI 在单个项目中提供对多个平台的支持。重点是允许我们作为开发人员共享尽可能多的代码和资源。

在您使用.NET MAUI 的过程中，您可能会频繁听到`单个项目`这个词。它是.NET 世界中的新概念，作为.NET MAUI 的一部分。其关键特性是您可以从单个项目构建多个不同的目标。如果您曾经构建过旨在共享代码的.NET 应用程序，您会发现每个您想要构建和部署的应用程序都需要自己的项目。与 Xamarin.Forms 相同，您至少会有一个包含通用代码的项目，然后是每个平台的项目。现在，单个项目包含了共享代码和特定于平台的代码。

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

*   `AppShell.xaml`和`AppShell.xaml.cs`：这两个文件使您能够通过使用.NET MAUI 称为`Shell`的概念来定义应用程序的布局。我将在第 5 章中详细介绍 Shell。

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

如果您想手动执行此操作，可以在 Visual Studio 中右键单击文件，点击`属性`，然后在属性面板中将`构建操作`设置为`MauiFont`。

## 2. 配置字体

在启动应用程序时，您需要指定希望加载哪些字体。这通过`MauiProgram.cs`文件内的以下行执行：

```csharp
.ConfigureFonts(fonts =>
{
    fonts.AddFont("Lobster-Regular.ttf", "Lobster");
});
```

在上述示例中，您将字体文件`Lobster-Regular.ttf`添加到字体集合中，并为其分配别名`Lobster`。这意味着当您在应用程序中引用该文件时，只需使用`Lobster`的名称即可。

## 图片

你几乎构建的每个应用程序都会包含一些图片。你希望支持的每个平台都有自己的规则，规定你需要提供哪些图片尺寸，以确保图片在它们运行的众多设备上渲染得清晰锐利。以 iOS 为例。为了在你的应用程序中提供一个 24x24 像素的图片，你必须提供三种不同的图片尺寸：24x24、48x48 和 72x72。这是由于苹果构建的设备具有不同的 DPI（每英寸点数）。安卓设备遵循类似的模式，但 DPI 并不相同。Windows 也是类似的情况。

图 3-2 展示了一个示例图片，它将被渲染为 24x24 像素。请注意，虽然 Windows 显示了三种尺寸，但这只是基于尝试覆盖最常见设置的推荐。实际上，Windows 设备的 DPI 可以变化得更大。图 3-2 展示了所有支持平台所需的图片尺寸，以便渲染一个 24x24 像素的图片。

![图 3-2：跨各种平台的所需图片尺寸](img/530210_1_En_3_Fig2_HTML.png)

*一组在不同放大倍数下的图标，标题为 android、iOS 和 MacCatalyst 以及 Windows。在 android 和 Windows 下，图标范围从 1x 到 4x 放大；在 iOS 和 MacCatalyst 下，图标范围从 1x 到 3x。*

从上图可以看出，如果你的应用程序中有大量图片，每张图片至少需要维护五种不同的尺寸，那么很快就会变得非常痛苦。幸运的是，.NET MAUI 允许我们提供一个可缩放的矢量图形（SVG）图片，并在应用程序编译时为所有平台生成所需的图片。我无法告诉你我们所有 Xamarin.Forms 老兵对这项新功能有多么高兴！

目前，如果 SVG 图片的原始尺寸正确，你只需将其放入`/Resources/Images/`文件夹中，它就会在你的应用程序中开始工作。与字体自动拾取的方式类似，你可以在项目文件中查看内部，观察以下行`<MauiImage Include="Resources\Images\*" />`，了解图片是如何处理的。

.NET MAUI 不会直接渲染 SVG，而是在编译时从 SVG 生成 PNG 图片。这意味着当你引用图片时，它需要具有`.png`扩展名。例如，当在代码中嵌入名为`image.svg`的图片时，你引用它为`image.png`。

如果 SVG 的内容不是所需的尺寸，那么你可以添加一些配置来告诉工具如何设置图片的尺寸。为此，图片**不应**添加到`/Resources/Images/`文件夹中，因为工具最终会生成重复的图片，而无法确定哪个会胜出。相反，你可以只需将图片添加到`/Resources/`文件夹中，然后在项目文件中添加以下行：

```xml
<MauiImage Include="Resources\image.svg" BaseSize="24,24" />
```

上述代码会将`image.svg`文件的内容视为 24x24 像素，然后根据该尺寸为每个平台进行缩放。

## 原始资源

你最终要嵌入的资源类型是原始文件。这本质上意味着嵌入的内容可以在运行时加载。一个典型的例子是提供一些数据，在应用程序首次启动时预加载。

## 从哪里开始？

.NET MAUI 应用程序有一个跨所有平台的主入口点。这为我们提供了一种集中应用程序初始化过程的方法，因此只需编写一次。

你可能会注意到，在上一节中涵盖的每个平台特定的主入口点中都调用了`MauiProgram.CreateMauiApp()`。这是你的 .NET MAUI 和共享应用程序的主入口点。

`CreateMauiApp`方法允许你启动你的应用程序。启动（bootstrapping）是指一个自我启动的过程，它应该能够持续或增长而不需要外部输入（维基百科引用）。这意味着你在该方法中的实现负责配置应用程序，从设置日志记录、一般应用程序配置以及注册依赖注入的实现。这是 .NET MAUI 相比 Xamarin.Forms 的一大改进。这是通过通用主机构建器（Generic Host Builder）完成的。

## 通用主机构建器

我在第 1 章中提到过，随着 .NET MAUI 的发展，强大的依赖注入（Dependency Injection，DI）是其中的一项优势。通用主机构建器（Generic Host Builder）在其他 .NET 框架（如 ASP .NET Core）中经过验证，并且值得庆幸的是，现在所有应用程序类型都可以使用它。

在我们深入探讨通用主机构建器的工作原理之前，让我们先看看依赖注入（DI）到底是什么，以及为什么你应该使用它。

## 什么是依赖注入？

依赖注入（DI）是一种旨在减少软件应用程序中硬编码依赖项的软件设计模式。依赖项是另一个对象所依赖的对象。这种硬编码依赖项的方法被称为紧密耦合。让我们通过一个例子来说明它是如何以及为什么这样命名，以及如何你可以消除对硬编码依赖项的需求，从而使你的设计变得松散耦合。

所以，我的妻子是一位出色的烘焙师。她烘焙这些美丽美味的蛋糕，这也是我最近体重增加的主要原因。我将使用她烘焙蛋糕的过程来展示依赖项的概念。

```csharp
public class Baker
{
    public Cake Bake()
    {
    }
}
```

上面的代码看起来相对简单，对吧？她烘焙一个蛋糕。现在让我们考虑她是如何制作蛋糕的。她需要一个方法来获取原料、称重、混合，最后烘烤。我们最终得到类似以下代码：

```csharp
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

我们可以看到，为了完成工作，`Baker`需要知道所有这些不同的设备。现在想象一下，如果`WeighingScale`破坏了，并且提供了一个替换品。`Baker`仍然需要称重原料，但不会关心称重是如何进行的。想象一下新的`WeighingScale`是数字的，现在需要电池。我们希望从`Baker`示例中的硬编码依赖项中移除这些原因有几点。

*   如果我们用不同的实现替换了`WeighingScale`，我们必须修改`Baker`类。
*   如果`WeighingScale`有依赖项（例如我们新数字秤中的电池），它们也必须在`Baker`类中配置。
*   这使得单元测试更加困难，因为`Baker`在创建依赖项，因此单元测试会导致需要测试的内容远超单元测试设计的目的。

依赖注入可以通过实现*控制反转*（IoC）来帮助我们解决上述问题。控制反转本质上意味着我们将依赖项的知识从知道`Baker`依赖`WeighingScale`的`Baker`转变为知道可以称量配料但不是具体实现的东西。这是通过引入一个接口来完成的，我们将其称为`IWeighingScale`。

```csharp
public class Baker
{
    private readonly IWeighingScale weighingScale;
    private readonly Oven oven = new Oven();
    private readonly MixingMachine mixingMachine = new MixingMachine();
}
```

# 依赖注入与应用程序生命周期

## 依赖注入

```csharp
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
```

现在我们的`Baker`知道一个可以称量其配料的接口，但不知道实际执行称量的东西。这意味着在称重秤损坏并更换新秤的情况下，`Baker`类无需任何更改来处理新秤。相反，它会在应用程序启动或引导过程中注册。

当然，我们应该对其他依赖项采用相同的方法。我在这里引入的一个额外概念是使用构造函数注入。构造函数注入是在创建`Baker`实例时提供已注册的依赖项的过程。因此，当我们的`Baker`被创建时，它会接收一个`WeighingScale`的实例。如果你有 Xamarin.Forms 的背景，你可能会遇到`DependencyService`。它提供了一种在应用程序中管理依赖注入的机制；然而，它在过去因不支持构造函数注入而受到批评。这并不意味着在 Xamarin.Forms 应用程序中无法实现构造函数注入，但需要使用第三方包，现在有很多优秀的包！现在它已经全部集成到.NET MAUI 中了。

## 注册依赖项

在上一节中，我讨论了如何在代码库中尽量减少具体依赖项。现在让我们看看如何配置这些依赖项，以便依赖方获得正确的实现。

你在通用主机构建器中注册的实现被称为服务，而将实现提供给依赖方的过程被称为`ServiceProvider`。你可以使用以下方式注册你的服务。

### AddSingleton

单例注册意味着对象将只有一个实例。因此，根据我们的`Baker`需要使用`IWeighingScale`的示例，我们注册它如下：

```csharp
builder.Services.AddSingleton<IWeighingScale, WeighingScale>();
```

然后每次解析`IWeighingScale`时，我们将提供相同的实例。这适合称重秤的示例，因为我们整个烘焙过程中都使用同一个。

极不可能你需要将视图模型注册为单例。这样做可能会引入一些你很可能不期望的行为，而且你还有可能泄漏内存。

### AddTransient

瞬态注册与单例相反。每次解析实现时，都会创建一个新的实例并提供。因此，根据我们的`Baker`需要使用`IWeighingScale`的示例，我们注册它如下：

```csharp
builder.Services.AddTransient<IWeighingScale, WeighingScale>();
```

如前所述，每次解析`IWeighingScale`时，我们将提供一个新实例。这里更好的示例可能是蛋糕模具内衬的防油纸。它们用一次就被扔掉了。

### AddScoped

作用域注册介于单例和瞬态之间。将为一个“作用域”提供一个单个实例，然后当创建一个新的作用域时，将为该作用域的生命周期提供一个新实例。

```csharp
builder.Services.AddScoped<IWeighingScale, WeighingScale>();
```

这种注册类型似乎更适合 Web 应用程序，其中请求进来，一个作用域将代表一个单个请求。在移动和桌面世界中，你的应用程序通常只有一个状态，因此不太可能需要作用域注册。目前.NET MAUI 没有提供任何自动创建作用域的功能，但你可以使用`IServiceScopeFactory`接口并最终实现它来创建自己的作用域。

## 应用程序生命周期

不幸的是，没有两个平台提供相同的行为集或生命周期事件，例如应用程序启动、后台或关闭的时间。这就是跨平台框架为我们提供一套封装的事件来覆盖大多数场景的地方。在.NET MAUI 应用程序中有四个主要的应用程序状态。

### 应用程序状态

这些是应用程序状态：

*   **未运行**：这意味着应用程序尚未启动并且未加载到内存中。这通常是应用程序已安装、设备已开机、用户已关闭应用程序或操作系统终止应用程序以释放一些资源时的情况。
*   **运行**：这意味着应用程序是可见的并且是焦点。
*   **非激活**：这意味着应用程序不再是焦点，但可能仍然可见。在移动设备上，这可能意味着操作系统正在显示权限请求警报（例如，一个请求使用摄像头的应用程序）或类似的情况。
*   **停止**：这意味着应用程序不再可见。

你现在可以看到.NET MAUI 应用程序如何在上述四个状态之间移动以及触发到应用程序的事件。图 3-3 显示了.NET MAUI 应用程序在其生命周期中可能采取的可能状态以及它如何在这些状态之间转换。

![图 3-3](img/530210_1_En_3_Fig3_HTML.png)

从未运行到运行、然后到非激活和停止的流程图。它表示未运行状态为未加载到内存中，而其余 3 个状态表示已加载到内存中。

**图 3-3** 应用程序状态生命周期图

在我们深入探讨状态转换之间触发的每个事件的细节之前，我需要给你一些背景信息，了解如何访问这些事件以及为什么。为了访问这些事件，你必须访问`Window`类。在移动应用程序中有一个窗口确实不是常见的概念，但你必须认识到你正在处理一个跨平台框架，因此需要一个适合桌面和移动的方法。在我看来：移动应用程序是一个单窗口应用程序，而桌面可能是一个多窗口应用程序。

### 生命周期事件

现在让我们来看看移动应用程序状态之间的转换事件。

*   `Created`：此事件在平台窗口创建后触发。请注意，窗口可能尚未可见。
*   `Activated`：当窗口是焦点窗口时，此事件被触发。
*   `Deactivated`：当窗口不再是焦点窗口时，此事件被触发。请注意，窗口可能仍然可见。
*   `Stopped`：当窗口不再可见时，此事件被触发。应用程序可能从这种状态恢复，但不保证，因此建议你取消任何长时间运行的过程或任何可能在设备上消耗资源的东西。移动操作系统对后台可以发生的事情要严格得多。
*   `已恢复`：当应用程序从`已停止`状态恢复时，会触发此事件。建议重新准备应用程序以完全使用（例如，订阅事件或消息，刷新任何可见内容）。
*   `正在销毁`：当平台窗口正在被销毁并从内存中移除时，会触发此事件。建议您取消订阅事件或消息。

## 处理生命周期事件

默认情况下，.NET MAUI 应用程序不会为您提供对生命周期事件的访问权限；您必须主动选择加入。要选择加入，您必须修改您的`App`类。

打开 Visual Studio。您需要将一个新的类添加到您的项目中，并将其命名为`StateAwareWindow`。您的新类需要进行修改，使其看起来如下所示：

```csharp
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

```csharp
protected override Window CreateWindow(IActivationState activationState)
{
    return new StateAwareWindow(MainPage);
}
```

## 跨平台映射到平台生命周期事件

我坚信，尽管.NET MAUI 为我们提供了这些事件，但您应该了解它们如何映射到底层平台。如果您了解平台特定端正在调用什么，当出现问题时，它真的可以帮助您诊断问题，或者可能为您的情况指明更好的方法。

让我们分解.NET MAUI 生命周期事件如何映射到平台特定事件，然后展示如果您需要使用它们，哪些部分没有映射。参见表 3-1。

### 表 3-1：跨平台生命周期事件映射到平台特定事件

| 事件 | Android | iOS/MacCatalyst | Windows |
| :--- | :--- | :--- | :--- |
| `Created` | `OnPostCreate` | `FinishedLaunching` | `Created` |
| `Activated` | `OnResume` | `OnActivated` | `Activated(CodeActivated`和`PointerActivated)` |
| `Deactivated` | `OnPause` | `OnResignActivation` | `Activated(Deactivated)` |
| `Stopped` | `OnStop` | `DidEnterBackground` | `VisibilityChanged` |
| `Resumed` | `OnRestart` | `WillEnterForeground` | `Resumed` |
| `Destroying` | `OnDestroy` | `WillTerminate` | `Closed` |

此列表目前可能不会提供太多意义，我也不会担心您需要了解这些。这里的目的是为您提供快速查找，以便您能够研究任何生命周期事件是否出错，或者可能不适合您的解决方案。

## 平台特定生命周期事件

实际上，.NET MAUI 没有映射到许多平台特定的生命周期事件。.NET MAUI 提供的是一组跨所有平台一致映射的生命周期事件。本节中的其余部分确实是每个平台特有的。我不会涵盖每个单独事件的全部细节；但是，我将涵盖如何使用一个事件，以便您知道如何使用更适合您用例的事件。

在搜索有关平台特定事件的信息时，请不要局限于搜索.NET MAUI 特定文档。您有利用平台 API 的能力。您应该能够在 Android 或 iOS 的上下文中搜索信息，并且代码应该相对容易转换为 C#。

要注册平台特定事件，您需要使用`MauiAppBuilder`类的`ConfigureLifecycleEvents`方法。

让我们为每个平台看一个具体的示例。以下每个示例中的代码基本相同，但保留了重复以展示整体情况。我已用粗体突出显示差异，以显示关键差异。

### Android

要接收 Android 生命周期事件的通知，您调用`MauiAppBuilder`对象上的`ConfigureLifecycleEvents`方法。然后，您可以使用`AddAndroid`方法并指定您希望处理的事件以及如何处理它们。

```csharp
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
                events.AddAndroid(lifecycle =>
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

### iOS 和 MacCatalyst

要接收 iOS 生命周期事件的通知，您调用`MauiAppBuilder`对象上的`ConfigureLifecycleEvents`方法。然后，您可以使用`AddiOS`方法并指定您希望处理的事件以及如何处理它们。

```csharp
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

### Windows

要接收 Windows 生命周期事件的通知，您调用`MauiAppBuilder`对象上的`ConfigureLifecycleEvents`方法。然后，您可以使用`AddWindows`方法并指定您希望处理的事件以及如何处理它们。

```csharp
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

# 摘要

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

# 4. 适合你的架构

在本章中，你将了解一些可以用于构建 .NET MAUI 应用程序的可能的架构模式。目标是提供足够的细节来帮助你找到最适合你的架构。我想指出的是，关于选择哪种架构没有正确答案。最好的选择是选择一个你认为将使你和你团队受益的架构。

我旨在在本章的整个过程中消除以下误解：
“你被迫使用 XAML。”
“你被迫使用 MVVM。”
似乎存在一个普遍的误解，即 Xamarin.Forms 和 .NET MAUI 主要围绕仅使用 XAML 和 MVVM 构建。虽然这是开发者采取的最常见方法，但它并没有强加给我们。

## 一个衡量标准

你将使用每个选项构建相同的控件，以提供一种比较差异的方法。你将要构建的控件是一个 `ClockWidget`。
此控件的目的是执行以下操作：

*   在你的应用程序中显示当前时间。

*   每分钟更新时间。

图 4-1 显示了控件的一个非常粗略的布局，其中包含当前日期和时间。你将在第 5 章中通过能够格式化日期和时间信息的能力来整理这个布局，但目前让我们只关注一个有限的示例，以突出不同选项之间的差异。图 4-1 显示了当你完成本章时，`ClockWidget` 在你的应用程序中渲染的样子。

![img/530210_1_En_4_Fig1_HTML.jpg](img/530210_1_En_4_Fig1_HTML.jpg)

一个文本框表示时间和日期，读取为 24，斜杠 0 5，斜杠 2022\. 11，冒号，30。

图 4-1 `ClockWidget` 控件渲染的草图

## 先决条件

在开始本章中你要审查的每种架构之前，你需要做一些背景设置来准备。

你需要添加一个新类。此实现将允许你的小部件在特定时间段后安排执行一个操作。在你的 `ClockWidget` 情景中，你可以安排更新 UI。让我们将这个 `Scheduler` 类添加到你的项目中。

*   右键单击 *WidgetBoard* 项目。

*   选择 **添加** ➤ **类。**

*   给它命名为 *Scheduler*。

*   点击 **添加。**

你想要修改文件的内容，使其如下所示：

```csharp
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

## 模型视图视图模型 (MVVM)

模型视图视图模型 (MVVM) 是一种关注将用户界面 (View) 与业务逻辑 (Model) 分离的软件设计模式。它通过在中间使用一个层（ViewModel）来实现这一点。MVVM 允许干净的展示和业务逻辑分离。图 4-2 显示了 MVVM 架构组件之间的干净分离。

![img/530210_1_En_4_Fig2_HTML.png](img/530210_1_En_4_Fig2_HTML.png)

一个图表表示从左到右标记为视图、视图模型和模型的三个模块。它表示视图和视图模型之间的数据绑定，它们被分组为展示逻辑。模型表示业务逻辑。

图 4-2 MVVM 模式的概述

创建 UI 和业务逻辑之间的这种分离带来了几个好处：

*   使单元测试更容易

*   允许视图被替换甚至重写，而不会影响其他部分

*   鼓励代码重用

*   提供将 UI 开发与业务逻辑开发分离的能力

任何设计模式的关键部分都是知道在哪里定位你的代码部分，使其符合并遵守规则。让我们更深入地了解这个模式的三个关键部分。

### 模型

模型是你存储业务逻辑的地方。它通常从数据库/webservice 等多种事物中加载。
对于你的业务逻辑，你将依赖于在本章“先决条件”部分创建的 `Scheduler` 类。

### 视图

视图定义应用程序的布局和外观。它是用户将看到和与之交互的内容。在 .NET MAUI 中，视图通常使用 XAML 编写（如果可能），但有时需要编写代码隐藏中的逻辑。你将在本章后面学习这一点；你不必使用 XAML，所以如果你觉得 XAML 不适合你，不必担心。
在 .NET MAUI 中，视图通常是 `ContentPage` 或从 `ContentPage` 或 `ContentView` 继承的实现。如果你想要在应用程序中渲染一个完整页面（基本上是一个将填充应用程序的视图），则使用 `ContentPage`。对于较小的东西（比如小部件！），你使用 `ContentView`。对于你的实现，你将继承自 `ContentView`。
我在第 2 章中讨论过，大多数 XAML 文件都附带一个相关的 C# 文件。基于 XAML 的视图也不例外。考虑到这一点，让我们看看需要在每个文件中放置的内容。

#### XAML

#### C# (代码隐藏)

以下代码将由 .NET MAUI 模板为你创建。它包含供参考。

```csharp
namespace WidgetBoard;

public partial class ClockWidget : ContentView
{
    public ClockWidget()
    {
        InitializeComponent();
    }
}
```

上面调用的 `InitializeComponent` 方法是构建基于 XAML 的视图时必不可少的。它导致 XAML 被加载并解析为 XAML 文件中定义的控件的实例。

### ViewModel

ViewModel 作为视图（View）和模型（Model）之间的桥梁，负责暴露属性和命令供视图绑定。与仅使用代码隐藏（code-behind）构建应用程序相比，我们可以将属性视为控件引用的映射，而命令则是事件。绑定机制为视图和 ViewModel 都提供了发送和接收更新的方式。

为了让 ViewModel 通知视图某个属性已更改（因此视图需要刷新屏幕上显示的值），你需要使用 `INotifyPropertyChanged` 接口。该接口提供了一个 `PropertyChanged` 事件，你必须实现它，并在数据绑定值发生变化时触发该事件。这一切都由 XAML 绑定引擎处理，你将在下一章中更详细地了解它。让我们创建你的 ViewModel 类，然后分解其中的内容。

```csharp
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
*   实现了`INotifyPropertyChanged`接口
*   添加了一个属性，当`set`时会检查其值是否真的发生了变化，如果变化了，则触发`PropertyChanged`事件，并传递已更改属性的名称
*   添加了一个方法来设置`Time`属性，并使其每秒重复执行，以便小部件看起来像是一个正在计时的时钟

## 模型视图更新（MVU）

模型视图更新（Model View Update）是一种用于构建交互式应用程序的软件设计模式。该概念源自 Elm 编程语言。从名称上看，MVU 包含三个关键部分：

*   **模型（Model）**：这是你的应用程序的状态。
*   **视图（View）**：这是你状态的可视化表示。
*   **更新（Update）**：这是更新你状态的一种机制。

图 4-3 展示了这三个组件如何相互关联和交互。

![图 4-3 MVU 模式的概述](img/530210_1_En_4_Fig3_HTML.png)

一个从左到右表示三个标记为模型、视图和更新的模块的图表。从模型到视图的箭头表示状态，而从视图到更新的箭头表示绑定或命令。从更新回到模型的箭头表示状态变化。

这种模式提供了以下几项优势：

*   明确定义了状态允许更新的规则
*   易于测试

任何设计模式的关键部分都是知道如何定位代码的不同部分，使其符合并遵守规则。让我们更深入地了解这种模式的三個关键部分。

## 使用 Comet 入门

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

## 添加你的 MVU 实现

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
        });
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

## XAML 与 C#标记

XAML 已被证明是构建 Xamarin.Forms 应用程序 UI 的重要组成部分，并且很可能在.NET MAUI 中继续发挥作用，但我想明确的是，你不必使用它。因此，如果你像一些朋友和同事一样，觉得 XAML 的冗长让你感到不适，那么有一个解决方案！

你可以在 XAML 中创建的任何内容最终都可以在 C#中创建。此外，还有改进构建 UI 所需的 C#可读性的方法。

仅使用 C#构建用户界面的好处包括

*   视图的单个文件。无需配对`.xaml.cs`和`.xaml`文件。
*   更好的重构选项，因此重命名 XAML 中的属性或命令不会更新 C#。

让我们通过示例说明如何使用 C#构建你的`ClockWidget`，然后我将展示如何使用 C#标记简化它。（我必须补充的是，你需要引入一个开源包）。此外，这些示例仍然使用 MVVM 构建。

### 纯 C#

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

### C#标记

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

# 这段代码与纯 C# 示例执行相同的步骤；然而，代码的可读性要高得多。我确信你能想象到，当 UI 的复杂性增加时，这种流畅的方法确实能给你带来真正的益处。

## 本书选择的结构

在本书中，我们将使用基于 MVVM 的架构通过 XAML 构建 UI。

我选择 MVVM 的原因如下：

*   我在过去 10 多年里一直使用这种架构，所以它对我来说当然感觉很自然。
*   在过去十年中，它一直是构建应用程序的一种非常常见的方式，因此网上有大量的资源可以帮助你克服围绕它的问题。
*   它是所有微软产品中的一种常见模式，并且有经过验证的记录。

现在我已经涵盖了各种架构选项并决定使用 MVVM，让我们继续添加特定的 Views 和 ViewModels，以便它可以在应用程序中使用。然后我将展示如何开始简化实现，以便代码只需包含核心逻辑，避免添加大量样板代码。

## 添加 ViewModels

首先，在您的项目中添加一个新文件夹。

*   右键单击 `WidgetBoard` 项目。
*   选择 **添加** ➤ **新建文件夹。**
*   输入名称 `ViewModels`。
*   点击 **添加。**

这个文件夹将包含您应用程序的视图模型。让我们继续添加第一个。

### 添加 IWidgetViewModel

您需要添加的第一项是一个接口。它将表示您在应用程序中创建的所有小部件视图模型。

*   右键单击 `ViewModels` 文件夹。
*   选择 **添加** ➤ **新建项。**
*   选择 **接口** 类型。
*   输入名称 `IWidgetViewModel`。
*   点击 **添加。**

将此文件修改为以下内容：

```csharp
namespace WidgetBoard.ViewModels;

public interface IWidgetViewModel
{
    int Position { get; set; }
    string Type { get; }
}
```

### 添加 BaseViewModel

这将作为所有视图模型的基础类，以便您只需编写一次样板代码。别担心；您将看到如何进一步优化它！

*   右键单击 `ViewModels` 文件夹。
*   选择 **添加** ➤ **类。**
*   输入名称 `BaseViewModel`。
*   点击 **添加。**

您可以用以下代码替换类文件的内容：

```csharp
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

    protected bool SetProperty<TValue>(ref TValue backingField, TValue value, [CallerMemberName] string propertyName = "")
    {
        if (Comparer<TValue>.Default.Compare(backingField, value) == 0)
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

```csharp
public event PropertyChangedEventHandler PropertyChanged;
```

这是作为实现 `INotifyPropertyChanged` 接口的一部分必须添加的事件定义，它作为视图模型更新视图的机制。

下一个方法提供了一种轻松触发 `PropertyChanged` 事件的机制：

```csharp
protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

`OnPropertyChanged` 方法可以带或不带 `propertyName` 的值传递进行调用。通过传递值，您正在指示视图模型上已更改的属性名称。如果您不传递，那么 `[CallerMemberName]` 属性将使用调用者的名称。如果这有点不清楚，别担心；当您将属性添加到您的 `ClockWidgetViewModel` 时，它将变得非常清楚，请耐心等待。

最后一个方法增加了很多价值：

```csharp
protected bool SetProperty<TValue>(
    ref TValue backingField,
    TValue value,
    [CallerMemberName] string propertyName = "")
{
    if (Comparer<TValue>.Default.Compare(backingField, value) == 0)
    {
        return false;
    }

    backingField = value;
    OnPropertyChanged(propertyName);
    return true;
}
```

`SetProperty` 方法执行以下操作：

*   允许您从属性设置器中调用它，传递正在设置的字段和值
*   检查值是否与后备字段不同，基本上确定属性是否真的发生了变化
*   如果它发生了变化，它将使用新的 `OnPropertyChanged` 方法触发 `PropertyChanged` 事件
*   返回一个 `Boolean` 指示值是否真的发生了变化。这在需要更新其他属性或命令时真的很有用！

这完成了基础视图模型的实现。让我们继续将其作为 `ClockWidgetViewModel` 的基础，以真正体会它提供的价值。

### 添加 ClockWidgetViewModel

让我们像您为 `BaseViewModel.cs` 文件所做的那样，在 `ViewModels` 文件夹中添加一个新的类文件。将此文件命名为 `ClockWidgetViewModel`，并将内容修改为以下内容：

```csharp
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

# 添加 Views

首先，在您的项目中添加一个新文件夹。

*   右键单击 `WidgetBoard` 项目。

*   选择 **添加** ➤ **新建文件夹。**

*   输入名称 `Views`。

*   点击 **添加。**

这个文件夹将包含您应用程序的视图。让我们继续添加您的第一个。

## 添加 IWidgetView

您需要添加的第一项是一个接口，以表示您在应用程序中创建的所有小部件视图模型。

*   右键单击 `Views` 文件夹。

*   选择 **添加** ➤ **新建项。**

*   选择 **接口** 类型。

*   输入名称 `IWidgetView`。

*   点击 **添加。**

将此文件的内容修改为以下内容：

```csharp
using WidgetBoard.ViewModels;

namespace WidgetBoard.Views;

public interface IWidgetView
{
    int Position { get => WidgetViewModel.Position; set => WidgetViewModel.Position = value; }
    IWidgetViewModel WidgetViewModel { get; set; }
}
```

## 添加 ClockWidgetView

您需要添加的下一个项是一个 `ContentView`。这是您第一次这样做，因此请使用以下步骤：

*   右键单击 `Views` 文件夹。

*   选择 **添加** ➤ **新建项。**

*   选择 **.NET MAUI** 选项卡。

*   选择 **.NET MAUI ContentView (XAML)** 选项。

*   输入名称 `ClockWidgetView`。

*   点击 **添加。**

注意到你的项目中已经添加了两个新文件：`ClockWidgetView.xaml` 和 `ClockWidgetView.xaml.cs`。你可能已经注意到，`ClockWidgetView.xaml.cs` 文件在解决方案资源管理器面板中是隐藏的，你需要展开 `ClockWidgetView.xaml` 文件左侧的箭头来显示它。让我们更新这两个文件，使其与原始示例中的内容保持一致。

打开 `ClockWidgetView.xaml` 文件，并将内容修改为以下内容：

打开 `ClockWidgetView.xaml.cs` 文件，并将内容修改为以下内容：

```csharp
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

这样就完成了将 `ClockWidget` 添加到你的代码库的工作。现在你需要修改你的应用程序，以便能够看到这个组件的运行效果！

# 查看你的组件

为了在你的应用程序中查看你的组件，你需要对首次创建项目时生成的 `MainPage.xaml` 和 `MainPage.xaml.cs` 文件进行一些修改。

## 修改 MainPage.xaml

只需用以下内容替换文件的内容。

原始文件包含一个随.NET MAUI 模板一起提供的基本示例，但在当前应用程序中并不实用。

## 修改 MainPage.xaml.cs

你需要修改这个文件的内容，因为你已经从 `MainPage.xaml` 文件中删除了一些控件。如果你不更新这个文件，Visual Studio 将会报告编译错误。你可以用以下内容替换 `MainPage.xaml.cs` 文件的全部内容，以移除从 XAML 文件中删除的控件的引用：

```csharp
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

# 测试应用程序

如果你像在第 2 章中学习的那样构建并运行你的应用程序，你会发现它渲染的 `ClockWidget` 与我最初设计的样子完全一致。图 4-4 展示了在 macOS 上运行的应用程序中渲染的时钟组件。

![](img/530210_1_En_4_Fig4_HTML.jpg)

组件板显示的日期和时间如下所示：22，斜杠，12，斜杠，2022\. 21，冒号，23，冒号，55。

图 4-4 在 macOS 上运行的应用程序中渲染的时钟组件

你已经了解了在使用 MVVM 时如何优化你的代码库，但我还想提供一些关于如何利用社区的力量来进一步提升你开发体验的详细信息。

# MVVM 增强

我将涵盖两个关键部分，说明你如何利用现有包来减少需要编写的代码量。

## MVVM 框架

有几个 MVVM 框架可以在此基础上提供基础类实现，并提供不同级别的其他附加功能。列举几个如下，

*   `CommunityToolkit.Mvvm`

*   `MVVMLight`

*   `FreshMVVM`

*   `Prism`

*   `Refractored.MVVMHelpers`

*   `ReactiveUI`

这些包最终会为你提供一个与之前创建的 `BaseViewModel` 类非常相似的基础类。例如，`Prism` 库提供了 `BindableBase` 类，你可以使用它。它在代码编写和维护方面又提供了一种优化，减少了需要编写的代码量。你可以更进一步，但你需要相信……

## 魔法

是的，没错：魔法是真实存在的！这些方法涉及自动生成所需的模板代码，这样我们开发者就不需要手动编写。有两个主要的包提供这种功能。它们通过不同的机制提供这些功能，但效果同样出色。

*   `Fody`：IL 生成，[`https://github.com/Fody/Home`](https://github.com/Fody/Home)

*   `CommunityToolkit.Mvvm`：源生成器（是的，这再次被提及），[`https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/`](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/)

过去，我对使用这些包持怀疑态度。我觉得我在失去需要保留的部分控制权。现在我意识到我太天真了，这真的很令人印象深刻。

让我们看看这些包如何进一步减少代码量。这个示例使用了 `CommunityToolkit.Mvvm`，它提供了 `ObservableObject` 基础类，并提供了一种非常棒的方式来为希望触发 `PropertyChanged` 事件的字段添加属性（`[ObservableProperty]`）。这样就会生成一个与字段名称相同但首字母大写的属性，所以 `time` 变成 `Time`。

```csharp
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

你可能已经注意到，你仍然在代码中引用了 `Time` 属性，但你还没有提供这个属性的定义。这就是魔法发挥作用的地方！如果你右键点击 `Time` 属性并选择 *转到定义…*，它将打开以下源代码，你可以查看工具包为你创建了什么：

```csharp
// 
#pragma warning disable
#nullable enable

namespace WidgetBoard.ViewModels
{
    partial class ClockWidgetViewModel
    {
        /// 
```

# 摘要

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

## 源代码

本章产生的源代码可以在 GitHub 存储库中找到 [`github.com/Apress/Introducing-MAUI/tree/main/ch04`](https://github.com/Apress/Introducing-MAUI/tree/main/ch04)。

# 第二部分 用户界面

## 5. 用户界面基础

在本章中，你将研究构建 .NET MAUI 应用程序的基本部分。你将应用一个图标和启动画面，添加一些页面及其相关的视图模型，并配置页面和视图模型之间的一些绑定。你还将了解 XAML 是什么以及它在构建应用程序页面和 Shell 时能提供什么。你还将学习 Shell 如何允许你在应用程序页面之间进行导航。

### 先决条件

在你可以跳入使用 Shell 之前，需要做一些设置。如果 Shell 仍然感觉像是一个未知的概念，不必担心。我将在本章的“Shell”部分稍后对此进行介绍。
让我们继续将以下文件夹添加到你的项目中。

### 模型

这将包含你所有的 Model 类。如果你记得第四章，这些是你的一些业务逻辑所在的地方。在你的 `Models` 文件夹中，你需要创建三个类。

**BaseLayout.cs**

这将作为你提供的布局选项的基类。在本书中，你将只构建固定布局板，但我想要打下一些基础，所以如果你感到冒险，你可以去构建替代布局选项，而无需重新结构应用程序。事实上，我很想知道你会把它带到哪里！

```csharp
namespace WidgetBoard.Models;

public abstract class BaseLayout
{
}
```

**FixedLayout.cs**

这将表示我在上一节中提到的固定布局。你的固定布局将向应用程序用户提供选择一定数量的行和列的能力，然后在他们之间定位他们的组件。

```csharp
namespace WidgetBoard.Models;

public class FixedLayout : BaseLayout
{
    public int NumberOfColumns { get; init; }
    public int NumberOfRows { get; init; }
}
```

**Board.cs**

你的最终模型表示整个板。

```csharp
namespace WidgetBoard.Models;

public class Board
{
    public string Name { get; init; }
    public BaseLayout Layout { get; init; }
}
```

### 页面

这将包含你应用程序中的页面。我将页面和视图区分开来，因为它们在 .NET MAUI 中的行为不同。你可以将页面视为你正在看到的屏幕，而视图是一个较小的组件。页面可以包含多个视图。
让我们继续在 `Pages` 文件夹下创建以下文件。以下步骤显示了如何添加新页面。

*   右键单击 *Pages* 文件夹。
*   选择 **添加** ➤ **新建项。**
*   选择 **.NET MAUI** 选项卡。
*   选择 **.NET MAUI ContentPage (XAML)。**
*   点击 **添加。**

**BoardDetailsPage**

这是让你创建和编辑你的板的页面。目前，你不会触摸此文件的内容。请注意，你应该看到 `BoardDetailsPage.xaml` 和 `BoardDetailsPage.xaml.cs` 文件被创建。

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```csharp
builder.Services.AddTransient<BoardDetailsPage>();
```

**FixedBoardPage**

这是将你在上一页中创建的板渲染的页面。目前，你不会触摸此文件的内容。请注意，你应该看到 `FixedBoardPage.xaml` 和 `FixedBoardPage.xaml.cs` 文件被创建。

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```csharp
builder.Services.AddTransient<FixedBoardPage>();
```

### 视图模型

这将包含你的 ViewModels，它们是页面和视图的后端。你在上一章中创建了此文件夹，但你需要添加一些类。以下步骤显示了如何添加新的页面。

*   右键单击 *ViewModels* 文件夹。
*   选择 **添加** ➤ **新建类。**
*   点击 **添加。**

**AppShellViewModel**

这作为为你工具创建的 `AppShell` 文件的视图模型。

```csharp
namespace WidgetBoard.ViewModels;

public class AppShellViewModel : BaseViewModel
{
}
```

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```csharp
builder.Services.AddTransient<BoardDetailsPage>();
```

`BoardDetailsPageViewModel` 这作为你创建的 `BoardDetailsPage` 文件的视图模型。

```csharp
namespace WidgetBoard.ViewModels;

public class BoardDetailsPageViewModel : BaseViewModel
{
}
```

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```csharp
builder.Services.AddTransient<FixedBoardPage>();
```

`FixedBoardPageViewModel` 这作为你创建的 `FixedBoardPage` 文件的视图模型。

```csharp
namespace WidgetBoard.ViewModels;

public class FixedBoardPageViewModel : BaseViewModel
{
}
```

你还需要跳转到 `MauiProgram.cs` 文件，并在 `CreateMauiApp` 方法内的 Services 中注册此页面。

```csharp
builder.Services.AddTransient<FixedBoardPage>();
```

你应该注意到了创建这些文件和将它们添加到 `MauiProgram.cs` 文件中的常见模式。这是为了让你能够充分利用框架提供的依赖注入，你已在第三章中学习过。

## 应用图标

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

**图 5-1** 您的应用程序图标

如果您查看项目文件的内容，您将看到以下条目：

```xml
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

```xml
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

# XAML 文档结构说明

is effectively the same as writing

1.  XAML 在文件结构中表示视觉层次结构。您可以推断出 `ContentPage` 有一个 `VerticalStackLayout` 的子元素，并且它有一个 `Label` 的子元素。这特别有帮助。复杂的 XAML 文件将导致复杂的视觉树，并且您应尽可能避免这种情况。

2.  `xmlns` 标签类似于 C# 中的 `using` 语句。这允许您引用可能不自带的功能。例如，您可以添加 `using WidgetBoard.Views;`，它相当于在 C# 文件中添加 `using WidgetBoard.Views;`。这允许您引用代码库中的视图。

```csharp
new Label
{
    Text = "Welcome to .NET MAUI!"
};
```

# XAML页面与布局

您的 `ContentPage` 在 XAML 中的內容是一个 `VerticalStackLayout`。我将在本章稍后简要介绍布局，但作为简要概述，它们允许您有多个子视图作为内容，因此为创建您的 UI 打开了可能性。值得注意的是，`ContentPage` 只能有一个子元素，这使得布局在构建用户界面时非常重要。

现在，在了解了 XAML 的一些关键概念之后，让我们继续构建应用程序的第一个页面。

## 创建你的第一个 XAML 页面

我总是喜欢明确工作目标，所以让我们先定义页面需要实现的功能。它需要完成以下任务：

*   允许用户创建新看板。
*   适应多种屏幕尺寸。
*   允许用户为看板命名。
*   允许用户选择布局类型。
*   应用所选特定布局类型的任何有效属性。

现在你已经知道需要实现什么，让我们开始动手吧。你需要删除页面的现有内容，并用一个 `Border` 替换它们。`Border` 与 `ContentView` 类似，它只能有一个子元素，但它提供了一些额外的属性，可以让你创建美观的用户界面。特别是，你需要关注 `StrokeShape` 和 `Stroke` 属性。

你可能注意到，你实际上并没有在 XAML 中设置这些属性，这是正确的！原因主要有两个：

*   你在 `Resources/Styles/Styles.xaml` 文件中定义了合适的默认值，该文件是为你创建的。请注意，如果你想覆盖这些默认值，完全可以。我将在本章后面的“样式”部分稍作介绍。
*   好的实践是只定义你需要提供的属性，基本上是任何与默认值不同的属性。虽然 XAML 编译器在编译时生成 UI 方面做得相当不错，但有些部分可能仍在运行时解释，这会影响性能。

你正在设置的属性中，最重要的是 `HorizontalOptions` 和 `VerticalOptions`。它们允许你定义视图在父元素中的显示位置。默认情况下，视图会 `Fill` 父元素的内容，但你打算让它浮动在 `Center` 中。主要原因是无论它在什么屏幕尺寸上运行，它都会保持在原地。当然，处理不同屏幕尺寸有更深入的方法，你将在接下来的章节中探索它们。

虽然你还有更多内容要添加到这个 XAML 文件中，但你将在以下主题的上下文中进行。你的下一步是添加多个子视图。为此，你需要选择一个合适的布局。

# 布局

.NET MAUI 为你提供了一套预构建的布局类，允许你在应用程序中组合和排列视图。本节的目的是探索每个布局控件及其在应用程序中的可能用途。我强烈建议你尝试每个布局，看看哪个最适合每个特定的用例，并始终记住保持可视化树尽可能简单。

## AbsoluteLayout

顾名思义，`AbsoluteLayout` 允许其子元素使用绝对值进行定位。子元素的 x、y、宽度和高度通过 `LayoutBounds` 附加属性控制。这意味着你使用如下方式：`<AbsoluteLayout>`

图 5-2 展示了如何在 `AbsoluteLayout` 内定位控件。

![](img/530210_1_En_5_Fig2_HTML.png)

一个插图表示一个矩形形状，标示其高度和宽度。

图 5-2 绝对布局概述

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

## FlexLayout

`FlexLayout` 提供了大量的属性来配置其子元素的定位。如果你想让控件换行，这是你要使用的控件！使用 `FlexLayout` 的一个好例子是媒体库。

图 5-3 展示了如何在 `FlexLayout` 内定位控件。

![](img/530210_1_En_5_Fig3_HTML.png)

一个插图表示 4 个方形块。3 个块排成一行，而 1 个在底部。

图 5-3 FlexLayout 概述

以上布局可以通过以下代码示例实现：

每个你正在使用的属性都允许你在渲染过程中自定义每个项目的定位，以及如果应用程序被调整大小，它们将如何在应用程序中移动。有关配置 `FlexLayout` 的可能方法的更多信息，请阅读 Microsoft 文档 [`https://learn.microsoft.com/dotnet/maui/user-interface/layouts/flexlayout`](https://learn.microsoft.com/dotnet/maui/user-interface/layouts/flexlayout)。

你的 `BoardDetailsPage` 只需要垂直定位控件，因此 `FlexLayout` 对于此目的来说过于复杂。

## 网格

我喜欢网格。它们通常是我的首选布局选项，主要是因为我已经习惯了思考如何布置控件，而且它们往往能让你保持视觉树深度较浅。布局基本上是通过允许你定义一组行和列，然后定义哪个控件应该显示在哪个行列组合中。

图 5-4 展示了控件如何在 `Grid` 内部定位。

![](img/530210_1_En_5_Fig4_HTML.jpg)

一个插图表示 4 个不同大小和方向的矩形块。这些块位于虚线网格内。

图 5-4 网格布局概述

`Grid` 内的控件允许它们相互叠加，这可以在需要显示/隐藏控件时为开发者工具箱提供额外工具。`Grid` 中的控件通过首先定义 `ColumnDefinitions` 和 `RowDefinitions` 来排列。让我们看看如何使用 `Grid` 创建上述布局。

你可以看到你使用了多种不同的选项来创建列：

*   `250`: 这是一个宽度为 250 的固定宽度
*   `Auto:` 这意味着列的宽度将根据其内容增长。建议谨慎使用此选项，因为它会导致 Grid 控件必须测量其子元素并强制重新渲染自身和其它子元素
*   `*`: 这是按比例分配的，并将导致剩余空间被分配出去。在这个示例中，两列使用了 * 符号。这导致这两列分别被分配了 1/3 和 2/3 的剩余宽度。这是因为 * 实际上被视为 1*。

在你的场景中，你需要多个控件的组。为此，我认为网格会使事情稍微复杂一些。

## 水平堆叠布局

这个名字真的揭示了它的功能。它将子元素水平排列。`HorizontalStackLayout` 不负责向其子元素提供尺寸信息，因此子元素负责计算自己的尺寸。

图 5-5 展示了控件如何在 `HorizontalStackLayout` 内部定位。

![](img/530210_1_En_5_Fig5_HTML.jpg)

一个插图表示 3 个矩形列并排排列。

图 5-5 水平堆叠布局概述

上述布局可以通过以下代码示例实现：

你希望垂直排列你的控件，所以你可以猜到接下来会发生什么，尽管你实际上会使用一个来分组一些你的内部控件。

## 垂直堆叠布局

这个名字真的揭示了它的功能。它将子元素垂直排列。`VerticalStackLayout` 遵循与 `HorizontalStackLayout` 相同的尺寸规则，因此子元素负责计算自己的尺寸。

就这样：一个垂直排列其子元素的东西，这正好是你需要的！

图 5-6 展示了控件如何在 `VerticalStackLayout` 内部定位。

![](img/530210_1_En_5_Fig6_HTML.jpg)

一个插图表示 3 个矩形块垂直排列成一列。

图 5-6 垂直堆叠布局概述

上述布局可以通过以下代码示例实现：

让我们继续创建它。在之前添加的 `Border` 内，将以下内容添加到你的 `BoardDetailsPage.xaml` 文件中。

```

-->

是的，我知道！我之前提到了保持视觉树简单，而这里你嵌套了相当多的布局。我发现通常需要应用一定程度的实用主义。这个页面在屏幕上渲染的内容方面仍然相对简单，所以我将认为它是可以接受的。如果你要重复这个布局多次，你需要稍微严格一些，并找到最佳布局方式。通常你会发现，在定义某物以提供最佳性能与使其作为开发者更容易维护之间，往往需要权衡。

所以你现在已经构建了你的 UI，但你会注意到它除了允许用户在输入字段中输入之外什么也不做。你需要将视图绑定到你的视图模型。

这严格来说不是布局的一部分，但值得注意你如何将 `Keyboard` 属性应用于你的 `Entry` 控件。这允许你通知操作系统显示哪个软键盘，从而限制用户可以输入的数据类型。请注意，这仅适用于移动应用程序。

## 数据绑定

基于 UI 的应用程序，如其名称所示，涉及向用户展示界面。这个 UI 很少是静态的，因此需要更新，驱动应用程序更新，或者两者兼有。这个过程通常是事件驱动的，因为这一边的同步双方都需要在另一方发生变化时得到通知。.NET MAUI 通过称为 *数据绑定* 的概念将此过程封装起来。数据绑定提供了将两个对象中的属性链接起来的能力，以便一个属性的变化会自动更新到另一个属性。

### 绑定

你最常创建的绑定类型是源的一个值和目标的一个值之间的绑定。目标是可绑定属性的拥有者。我使用 *目标* 和 *源* 这两个术语，因为你不必仅绑定视图和视图模型。在某些情况下，你可能希望将一个控件绑定到另一个控件。

在你跳入创建第一个绑定之前，你需要首先创建一个可绑定的东西。打开你的 `BoardDetailsPageViewModel` 类，这是你的视图的视图模型，并添加以下内容：

```csharp
private string boardName;

public string BoardName
{
    get => boardName;
    set => SetProperty(ref boardName, value);
}
```

值得注意的是，一个 `Binding` 必须针对属性（例如，上面代码中的 `BoardName` 定义）创建。绑定到字段（例如，`boardName`）将不起作用。

### 绑定上下文

最后也是关键的一步是设置页面的 `BindingContext` 为这个视图模型。在第四章 4 中，你通过直接在 XAML 中设置它来完成这一操作，但由于你已经将视图模型注册到了依赖注入层，你可以充分利用这一点，让它为你创建视图模型及其所有依赖项。打开你的 `BoardDetailsPage.xaml.cs` 文件，并将构造函数修改为：

```csharp
public BoardDetailsPage(BoardDetailsPageViewModel boardDetailsPageViewModel)
{
    InitializeComponent();
    BindingContext = boardDetailsPageViewModel;
}
```

上述代码允许你依赖 .NET MAUI 和 Shell 提供的构造函数注入功能。

设置 `BindingContext` 属性的行为意味着页面/视图中创建的任何绑定以及任何子视图的绑定默认情况下都将针对此 `BindingContext`。

现在如果你跳转到 `BoardDetailsPage.xaml` 文件，你可以将绑定应用到你的新 `BoardName` 属性上。你想要修改你添加的第一个 Entry，使其看起来像：

```xml
<Entry Text="{Binding BoardName}" />
```

这是一个相对较小的更改，看起来会像你在第 4 章探索 MVVM 模式时创建的绑定。

这里没有太多细节，但有很多隐含的行为，我觉得必须强调一下。让我们先介绍它告诉你的内容，然后是它没有告诉你的。

你正在创建 `BoardName` 属性（存在于你的 `BoardDetailsPageViewModel` 上）和 `Entry` 控件的 `Text` 属性之间的绑定。

现在来说说这段代码没有告诉你的内容。

#### 路径

绑定也可以写成：

```xml
Text="{Binding Path=BoardName}"
```

绑定的 `Path` 元素如果未显式提供，则会被隐含，但仅作为绑定定义的第一部分。我为什么要告诉你这一点？有时你需要提供 `Path=` 部分。

#### 模式

我提到过绑定会同步两个属性。当你创建绑定时，你可以定义更新流动的方向。在你的示例中，你没有提供，因此依赖于你要绑定的可绑定属性的默认 `Mode`。在这种情况下，它是 `Entry` 的 `Text` 属性，其默认绑定模式为 `TwoWay`。我强烈建议你确保在创建绑定时了解这些默认值和你的预期。选择正确的 `Mode` 还可以提高性能。例如，`OneTime` 绑定模式意味着不需要监控任何更新。在你的场景中，你目前不需要允许视图模型更新 `Entry Text` 属性；但是随着你的进展，这个页面也将允许编辑看板，因此你暂时保留它。如果你不需要编辑，理论上你可以修改你的绑定，使其为 `Text="{Binding Path=BoardName, Mode=OneWay}"`。

绑定模式有多种变体：

*   **默认**：正如其名所示，它使用目标属性的默认值。
*   **双向**：它允许更新在源和目标之间双向流动。一个典型的例子是绑定到 `Entry` 的 `Text` 属性，你希望同时接收用户输入并更新 UI，例如你刚刚添加的 `Entry` 及其 `Text` 属性为 `Text="{Binding Path=BoardName}"` 的场景。
*   **单向**：它允许更新从源流向目标。这个例子是你的 ClockWidget，你只希望更新从你的源流向你的目标。
*   **单向到源**：它允许更新从目标流向源。这个例子是将 `ListView` 的 `SelectedItem` 属性绑定到你的视图模型中的值。
*   **一次性**：它仅在绑定上下文更改时更新目标一次。

#### 源

如前所述，绑定不必针对代码中定义的内容创建（例如，视图模型上的属性）。实际上，它可以针对另一个控件创建。如果你回顾为这个页面创建的 XAML，你会注意到你给其中一个 `RadioButton` 起了一个名为 `FixedRadioButton` 的名字。这实际上为你设置了这一刻：你现在可以将你最深层的 `VerticalStackLayout` 的可见性绑定到这个 `RadioButton` 的值。

如果你只是想允许用户在 UI 中可选地打开一个设置，你可以使用 `Switch` 控件。我选择了 `RadioButton`，因为这将与你本章末尾的附加作业非常契合。

```xml
<VerticalStackLayout IsVisible="{Binding IsChecked, Source={x:Reference FixedRadioButton}}">
```

绑定很快就会变得复杂起来，这是一个很好的例子，但如果你将其分解，它就会变得更容易理解。你正在将你的 `VerticalStackLayout` 的 `IsVisible` 属性绑定到来自源的 `IsChecked` 属性，该源是一个对名为 `FixedRadioButton` 的 `RadioButton` 的引用。

### 应用剩余的绑定

让我们将剩余的绑定应用到你的页面和视图模型上，以便所有字段现在都更新你的视图模型。

在你的 `BoardDetailsPageViewModel` 类中，你需要添加用于绑定的支撑字段和属性：

```csharp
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

然后在你的 `BoardDetailsPage.xaml` 文件中，你需要用以下粗体部分绑定到这些新属性。

将第一个 `RadioButton` 修改为：

```xml
<RadioButton x:Name="FixedRadioButton" Content="Fixed" IsChecked="{Binding IsFixed}" />
```

然后修改 `RadioButton` 之后的 `Entry` 为：

```xml
<Entry Keyboard="Numeric" Text="{Binding NumberOfColumns}" />
```

最后修改那个 `Entry` 之后的 `Entry` 为：

```xml
<Entry Keyboard="Numeric" Text="{Binding NumberOfRows}" />
```

# 多绑定

有时你可能希望将多个源属性绑定到视图中的单个目标属性。让我们稍微绕个弯，重新设计你的 `ClockWidgetViewModel`，让它有两个属性：一个用于日期，一个用于时间。你应该得到以下代码（高亮了新部分）：

```csharp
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

你将使用后一种方法。打开你的 `ClockWidgetView.xaml` 文件并做出你看到的更改。

下面是你在这里所做的事情，你

*   删除了 `Text="{Binding Time}"` 行
*   将上述功能移入 `MultiBinding` 部分

你应该注意到与单绑定方法略有不同的语法。事实上，你可以以类似的方式编写单个绑定，例如

然而，我确信您能理解原始的 `Text="{Binding Time}"` 表达式要简洁得多，也更容易阅读。您在“绑定”部分中涵盖的每个属性都适用于 `MultiBinding` 下的每个 `Binding` 元素。

您必须在 `MultiBinding` 中提供 `StringFormat` 或 `Converter`，否则将抛出异常。这样做的原因是允许将多个值映射到目标上的单个值。

# 命令

通常，您需要让应用程序响应用户交互。这可以通过点击按钮或从列表中选择某项来完成。这种交互记录在您的视图中，但您通常需要将处理此交互的逻辑在视图模型中执行。这体现在 `Command` 和可选的关联 `CommandParameter` 属性中。`Command` 属性本身可以从视图绑定到视图模型，允许视图模型不仅处理交互，还可以确定是否从一开始就能执行交互。您已经在 `BoardDetailsPage.xaml` 文件中添加了一个 `Button`，但没有将其连接起来，让我们现在就来做这个操作！

您只需要修改您的按钮，更改如下：

```xml
<Button Text="Save"
        Command="{Binding SaveCommand}"
        CommandParameter="{Binding Source={RelativeSource Self}, Path=BindingContext}" />
```

基于您已经探索过的绑定内容，您可以说这个 `Button` 的 `Command` 属性现在绑定到了您视图模型中的一个名为 `SaveCommand` 的属性。您还没有实际创建这个属性。如果您在想如果工具能知道这一点并报告给我，那该多好，那么下一节的内容正是为您准备的。“编译后的绑定”将向您展示如何告知工具如何报告它。首先，请打开您的 `BoardDetailsPageViewModel.cs` 文件并添加您的命令实现。

您的实现包含多个部分。

1.  您定义属性本身：

```csharp
public Command SaveCommand { get; }
```

通常，您将命令定义为一个只读属性，因为您很少希望它发生变化。您可能会遇到使用 `ICommand` 接口而不是 `Command` 类来定义命令的情况。您使用后者的原因是，这样您就可以使用特定的方法（见第 3 部分）来更新您的视图。

2.  您定义当命令被执行时会执行什么操作（基本上在当前场景中，当 `Button` 被点击时）。

```csharp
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

`Command` 类接受两个参数。第一个是当命令被执行时要执行的操作，第二个是可选的，用于定义命令是否可以执行。一个很好的用例是如果您希望确保用户已输入所有必需的信息。在您的场景中，您将确保用户为板输入了名称。

3.  您通知视图当命令是否可以执行的状态发生变化时。要明确，您不必知道状态是否已更改；您只需通知视图它应该重新查询状态。这就是 `Command` 类及其 `ChangeCanExecute` 方法的作用所在。为此，您需要将您的 `BoardName` 属性调整为以下内容：

```csharp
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

# 编译后的绑定

编译后的绑定是一个很棒的功能，在几乎所有情况下都应该启用它！它们可以通过帮助编译器知道绑定将被设置为什么来加速应用程序，并减少所需的反射量。反射对性能非常不利，因此尽可能避免使用它。绑定默认会使用一定量的反射来处理源和目标之间的值变化。正如刚才讨论的，编译后的绑定有助于减少这种反射，所以让我们学习如何启用它们。

编译后的绑定还提供设计时验证。如果您将绑定设置到视图模型上不存在的属性上（想象一下您输入了错误，而我经常这样做！），如果没有编译后的绑定，应用程序仍然可以构建，但您的绑定将不会做任何事情。使用编译后的绑定，应用程序将无法构建，并且工具将报告您输入错误的属性不存在。

```xml
<ContentPage ...
             xmlns:local="clr-namespace:WidgetBoard.ViewModels"
             x:DataType="local:BoardDetailsPageViewModel">
```

现在，您已经设置了 `BoardDetailsPage` 以允许用户输入，甚至在保存按钮交互时执行操作，您需要构建应用程序的结构，以便您可以看到这一切发生。

# Shell

Shell 在 .NET MAUI 中使您能够定义应用程序的布局方式，不是通过实际视觉效果，而是通过定义诸如是否希望以标签形式查看页面或一次只查看一个页面等事项。它还使您能够定义飞出菜单，即应用程序中的侧边菜单。您可以选择让它始终可见或切换它以滑入/滑出，并且这也可以根据您正在运行的设备类型而有所不同。通常，桌面有更多的视觉空间，因此您可能希望保持飞出菜单始终打开。

对于您的应用程序，您将使用飞出菜单来允许您定义多个可以配置和加载的板。我非常喜欢有一个板用于工作时，然后在工作于侧边项目或甚至用于游戏时切换到其他东西的想法。为了不必回到这个区域并更改一些内容，您将直接进入更深入的选择和功能丰富的结果。不过，不用担心；随着您发现每个新概念，您将深入了解其内容以及为什么使用它，然后将该概念应用到您的应用程序中。

## ShellContent

如果您查看您的 `AppShell.xaml` 文件，您应该会发现里面几乎没有什么内容。目前它有以下一行：

```xml
<ShellContent
    ContentTemplate="{DataTemplate local:MainPage}"
    Route="MainPage" />
```

此代码将应用程序的主要内容设置为 `MainPage` 的一个实例。实际上，您需要删除这一行并用以下内容替换它：

```xml
<ShellContent
    ContentTemplate="{DataTemplate local:BoardDetailsPage}"
    Route="BoardDetailsPage"
    Title="Board Details" />
```

这里没有太大的区别，但您应该探索它的含义。

您的应用程序的主要内容现在将是您最近创建的 `BoardDetailsPage` 的一个实例。您不再需要 `Title` 或 `Route` 选项，因为您将用不同的方式控制它们。`Title` 属性将根据显示的页面进行设置，您将在后面稍后了解这一点。`Route` 属性您将在下一节“导航”中控制。最后，您需要在文件顶部添加 `。`

## 导航

我个人喜欢简化我编写的代码，只要它能继续使其易于阅读。考虑到这一点，我想建议您改进对您的页面及其视图模型的注册。

### 注册页面以进行导航

因此，我建议您在您的 `MauiProgram.cs` 文件中创建一个新的方法。

```csharp
private static IServiceCollection AddPage<TPage, TViewModel>(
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

注意 `Routing.RegisterRoute(route, typeof(TPage));` 这一行。这是本主题中导航的一个非常重要的部分。它的意思是当你告诉 Shell 导航到特定路由时，它会创建你传递的 `TPage` 类型的实例并导航到它。当然，因为你已经将这些类型注册到了依赖注入层，这意味着任何定义为构造函数参数的依赖项都会被创建并为你传递。

那么，这意味着你不必编写

```csharp
services.AddTransient<BoardDetailsPage>();
services.AddTransient<BoardDetailsPageViewModel>();
Routing.RegisterRoute(route, typeof(BoardDetailsPage));
```

现在你可以编写

```csharp
AddPage<BoardDetailsPage, BoardDetailsPageViewModel>(builder.Services, "boarddetails");
```

并且现在你定义了这个 `route`。所以让我们去删除你的旧注册并替换为

```csharp
AddPage<BoardDetailsPage, BoardDetailsPageViewModel>(builder.Services, "boarddetails");
AddPage<FixedBoardPage, FixedBoardPageViewModel>(builder.Services, "fixedboard");
```

我还建议在你的代码库中的某个地方将路由定义为常量字符串，以避免在想要导航到它们时出现拼写错误。

这意味着你可以为每一页和视图模型对节省一行代码，以及注册导航路由的代码。

现在你已经注册了你的页面，让我们来看看你实际上如何执行导航。

### 执行导航

指定导航路由的方法有多种，但它们都使用 `Shell.Current.GoToAsync` 方法。

所以，例如，你可以使用以下方式导航到你的 `FixedBoardPage`：

```csharp
await Shell.Current.GoToAsync("fixedboard");
```

这将导致创建一个 `FixedBoardPage` 并将其推送到导航栈上。这正是你需要在 `BoardDetailsPagesViewModel` 类中 `SaveCommand` 执行结束时的行为。

### 向后导航

你也可以通过向后导航来弹出页面出导航栈。这可以通过以下方式实现：

```csharp
await Shell.Current.GoToAsync("..");
```

其中 `..` 组件告诉 Shell 它需要向后导航。事实上，向后和向前导航可以一起进行：

```csharp
await Shell.Current.GoToAsync("../board");
```

### 导航时传递数据

在创建你的板并导航到将渲染板的页面时，你需要做的一件关键事情是跨页面传递上下文，以便它知道要渲染什么。发送和接收数据的方法有多种。

让我们从发送开始。

*   你可以通过查询字符串本身传递基本数据，例如

```csharp
await Shell.Current.GoToAsync("fixedboard?boardid=1234");
```

通过提供 `boardid`，你将责任放在了接收页面的（或页面视图模型）身上，让它使用指定的 ID 来检索正确的板。

*   更复杂的数据可以作为 `IDictionary<string, object>` 参数传递给 `GoToAsync` 方法，例如

```csharp
await Shell.Current.GoToAsync(
    "fixedboard",
    new Dictionary<string, object>
    {
        { "Board", board}
    });
```

你也可以发送像上面这样的复杂对象，这意味着原始页面（或页面视图模型）负责检索或构建板，并将整个内容发送给接收页面。

然后，为了接收数据，你可以实现 .NET MAUI 提供的 `IQueryAttributable` 接口。Shell 会调用这个接口在你导航到的页面上，或者如果 `BindingContext`（你的视图模型）实现了该接口，它会在那里调用它。将这个添加到你的 `FixedBoardPageViewModel` 类中，因为你将要处理数据。你将选择复杂对象选项，因为你已经在你的 `AppShellViewModel` 类中加载了 Board。

```csharp
public void ApplyQueryAttributes(IDictionary<string, object> query)
{
    var board = query["Board"] as Board;
}
```

你目前不会对这个数据做任何操作，但它已经准备好在下一章开始构建你的板布局视图时使用。目前，你将继续以 Shell 为主题，并定义你的飞出菜单。

你还需要让你的 `FixedBoardPageViewModel` 实现 `IQueryAttributable` 接口。将类定义从

```csharp
public class FixedBoardPageViewModel : BaseViewModel
```

更改为以下（**粗体**中的更改）：

```csharp
public class FixedBoardPageViewModel : BaseViewModel, IQueryAttributable
```

## 飞出菜单

飞出菜单是 Shell 应用程序的一个菜单，可以通过图标访问或通过从屏幕侧面滑动访问。飞出菜单可以包含可选的标题、飞出项、可选的菜单项和可选的页脚。

对于你的应用程序，你将提供一个基本的标题，然后主要内容将是一个动态列表，列出用户创建的所有板。这意味着你将不得不覆盖主要内容，但幸运的是 Shell 使这项任务变得很容易。

在处理新的 XAML 文件时，我喜欢做的第一件事是启用编译绑定，我之前已经介绍过。如果你还记得，这是通过指定 `x:DataType` 属性来告诉编译器你的视图将绑定到的类型。现在就来做这个（**粗体**）：

这有助于你在构建视图时看到视图模型中不存在的内容。当然，如果你更喜欢先构建视图模型，这也很有帮助。

最后，你需要在文件的顶部添加 `。`

### FlyoutHeader

`FlyoutHeader` 可以被赋予任何控件或布局，因此您可以构建一个外观非常出色的标题选项。对于您的应用程序，您只需添加一个标题标签（`Label`）。

在您的 `ShellContent` 元素下方，您需要添加以下内容：

希望以上内容不言自明，但为了涵盖我尚未提及的部分，您可以在标签（`Label`）中指定不同的布局信息，以便使文本居中。通常建议您使用 `HorizontalOptions` 属性而不是 `HorizontalTextAlignment` 属性；但是，如果您在此处尝试这样做，您会发现它不会使 `Label` 居中。

现在，让我们添加菜单的主要部分。

### FlyoutContent

首先，如果您想在菜单中使用一组静态项目，您可以简单地将 `FlyoutItems` 添加到内容中。当您有一组固定的页面（如设置、主页等）时，这很有效。您将显示用户创建的看板，因此您需要一些动态的内容。为此，您需要提供 `FlyoutContent`。更重要的是，这是您首次接触 `CollectionView` 控件。

`CollectionView` 允许您定义项目的外观，然后为绑定到它的集合中的每个项目重复该外观。此外，`CollectionView` 还允许用户选择集合中的项目，并且您可以定义在选择发生时将执行的行为。让我们将以下内容添加到您的 Shell 中：

您还需要将 ` 添加到文件顶部。`

您的 `FlyoutContent` 将显示一个 `Label`，该 `Label` 设置为视图模型中 `Boards` 集合中每个 `Board` 实例的 `Name`。此外，当用户选择此集合中的某个 `Label` 时，视图模型上的 `CurrentBoard` 属性将被更新。

如果您已添加了我讨论的所有部分，您可能会注意到工具报告您尚未添加视图模型中要绑定的任何属性。让我们跳转到您的 `AppShellViewModel.cs` 文件并添加以下内容。

## 看板集合

```csharp
public ObservableCollection Boards { get; } = new ObservableCollection();
```

`ObservableCollection` 是一种特殊类型的集合，它实现了 `INotifyCollectionChanged`。这意味着任何绑定到它的内容都将监视集合的更改并更新其在屏幕上的内容。

此外，现在您将向此 `Boards` 集合中添加一个固定条目，以便能够与之交互。稍后您将保存到数据库并从数据库加载。

```csharp
public AppShellViewModel()
{
    Boards.Add(
        new Board
        {
            Name = "My first board",
            Layout = new FixedLayout
            {
                NumberOfColumns = 3,
                NumberOfRows = 2
            }
        });
}
```

## 选中的看板

您将 `CollectionView` 中的 `SelectedItem` 属性绑定到您的 `CurrentBoard` 属性。当您的属性更改时，您可以导航到选中的看板。

```csharp
private Board currentBoard;

public Board CurrentBoard
{
    get => currentBoard;
    set
    {
        if (SetProperty(ref currentBoard, value))
        {
            BoardSelected(value);
        }
    }
}
```

您可能还记得我在第 4 章中讨论过 `SetProperty` 返回 `Boolean` 值的潜在价值。您终于找到了它的用途！您只希望在 `CurrentBoard` 属性确实发生更改时才处理看板选择更改。

## 导航到选中的看板

继前面的“导航”部分之后，您将导航到您的 `FixedBoardPage` 配置的路由“fixedboard”。您还将传入选中的看板，以便它可以在屏幕上显示。

```csharp
private async void BoardSelected(Board board)
{
    await Shell.Current.GoToAsync(
        "fixedboard",
        new Dictionary<string, object>
        {
            { "Board", board }
        });
}
```

在您的绑定生效之前，您需要进行一些进一步的更改。

## 设置 AppShell 的 BindingContext

让我们更改 `AppShell.xaml.cs` 文件的构造函数以设置 `BindingContext`。

```csharp
public AppShell(AppShellViewModel appShellViewModel)
{
    InitializeComponent();
    BindingContext = appShellViewModel;
}
```

您应该记得您在 `MauiProgram.cs` 文件中将 `AppShellViewModel` 添加为瞬态服务，这意味着当您的 `AppShell` 类被创建时，您将获得一个新实例。

## 向 MAUI 应用构建器注册 AppShell

让我们在您的 `MauiProgram.cs` 文件中注册 `AppShell`。

```csharp
builder.Services.AddTransient<AppShell>();
```

## 解析 AppShell 而不是创建它

将 `App.xaml.cs` 文件中的构造函数更改为以下内容：

```markdown
# 6. 创建我们自己的布局

在上一章中，您学习了许多构建和绑定用户界面的基础知识。在本章中，您将创建自己的布局，在添加可绑定属性时使用各种选项，从您的布局提供命令支持，并在您的应用程序中使用您的布局。这将作为添加更多功能的基础，因为我们将在未来的章节中涵盖各种不同的主题。

让我们回顾一下您在上一章中取得的成就：您为用户提供了创建看板并提供列数和行数的能力。现在，您需要使用用户配置的列数和行数来布局您的看板，并将小部件填充到看板上。图 6-1 是您将在本章结束时达到的效果的模拟图。

![图 6-1 看板模拟图](img/530210_1_En_6_Fig1_HTML.jpg)

一个包含 6 张“点击添加小部件”卡片的盒子，排列成 2 行 3 列。盒子外部的花括号标记为行数和列数。

在上一章的结尾，我在“额外作业”部分讨论了拥有第二种布局类型的想法。为了延续这个主题，我设计了布局的架构以帮助实现这一目标。我喜欢采用这种方法，因为它允许您潜在地替换实现的一部分而不影响其他部分。
`BoardLayout` 将负责显示小部件。它将被分配一个 `ILayoutManager` 实现，该实现将决定将小部件放置在何处。您将添加一个 `FixedLayoutManager` 来决定这部分。

## 占位符

您需要创建的第一个项目是占位符，用于显示小部件将被放置的位置。这个控件没有太多内容，但创建它允许您将所有相关的部分组合在一起。图 6-2 显示了您的 `Placeholder` 控件在应用程序内渲染时的外观。

![图 6-2 占位符控件模拟图](img/530210_1_En_6_Fig2_HTML.png)

一个圆角矩形，上面写着“点击添加小部件”。

为了实现上述外观，您将使用 `Border` 控件。这是一个非常有用的控件。它允许您提供边框、自定义圆角半径、阴影和其他样式选项。它的行为很像 `ContentView`，因为它可以包含单个子控件。
在您的主项目中创建一个名为 `Controls` 的文件夹。它将存放 `Placeholder` 控件，并且在您构建应用程序时可能还会存放更多控件。

接下来，向该文件夹添加一个新类，并将其命名为 `Placeholder`。请注意，您选择完全使用 C# 创建控件，而不使用 XAML；主要原因是这样可以减少代码量。我总是发现构建事物从来没有单一的方法，即使您喜欢 XAML，有时它也不会增加任何价值，就像在这种情况下一样。当然，如果您更喜欢使用 XAML 构建 UI，您也可以这样做。

```csharp
namespace WidgetBoard.Controls;

public class Placeholder : Border
{
    public Placeholder()
    {
        Content = new Label
        {
            Text = "Tap to add widget",
            FontAttributes = FontAttributes.Italic,
            HorizontalOptions = LayoutOptions.Center,
            VerticalOptions = LayoutOptions.Center
        };
    }

    public int Position { get; set; }
}
```

正如所讨论的，这个实现没有太多内容，但让我们还是分解一下。在这里，您

*   创建了一个继承自 `Border` 的控件

*   将控件的内容设置为一个 `Label`，显示固定文本，字体为斜体，并且文本在水平和垂直方向上都居中

*   添加了一个 `Position` 属性，以了解它在布局中的位置

现在您可以开始构建将显示占位符并最终显示您的小部件的布局。

## ILayoutManager

这里有一个先有鸡还是先有蛋的问题。您需要创建一个看板和一个布局管理器，两者都需要知道对方的存在；因此，让我们先添加 LayoutManager 部分。

`ILayoutManager` 接口的目的是定义 `BoardLayout` 将如何与布局管理器实现交互。

---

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

![图 5-7 应用程序主页](img/530210_1_En_5_Fig7_HTML.png)

小部件看板应用程序的屏幕截图显示中心有一个表单，用于输入名称、布局、行数和列数。有一个按钮用于保存详细信息。

或者，您可以从左侧滑出菜单。图 5-8 显示了应用程序中的飞出菜单。

![图 5-8 应用程序飞出菜单](img/530210_1_En_5_Fig8_HTML.png)

小部件看板应用程序的屏幕截图显示在标题“我的第一个看板”下有一个表单。它提供了输入名称、布局、行数和列数的空间。有一个按钮用于保存详细信息。

通过选择看板或按保存，您将被导航到您的 `FixedBoardPage`。图 5-9 显示了您的 `FixedBoardPage` 显示默认内容。这是因为您尚未连接您正在接收的看板对象，但这证明了您的导航和 Shell 设置正在工作。

![图 5-9 导航后的固定看板页面](img/530210_1_En_5_Fig9_HTML.png)

小部件看板应用程序的屏幕截图显示了一个标题为“固定看板页面”的页面。底部有一段文字写着“欢迎使用 dot net M A U I”。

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
```

在您的主项目中创建一个名为 `Layouts` 的文件夹。它将存放 `ILayoutManager` 接口，并且在您构建应用程序时可能还会存放更多内容。

接下来，向该文件夹添加一个新类，并将其命名为 `ILayoutManager`。

```csharp
namespace WidgetBoard.Layouts;

public interface ILayoutManager
{
    object BindingContext { get; set; }
    BoardLayout Board { get; set; }
    void SetPosition(BindableObject bindableObject, int position);
}
```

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
*   输入名称 `BoardLayout`。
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

```csharp
namespace WidgetBoard.Layouts;

public partial class BoardLayout
{
    public BoardLayout()
    {
        InitializeComponent();
    }
}
```

#### 添加 LayoutManager 属性

您希望允许 `BoardLayout` 控件的使用者提供一个 `LayoutManager`，该管理器将控制小部件的放置位置。为此，您需要添加以下内容：

```csharp
private ILayoutManager layoutManager;

public ILayoutManager LayoutManager
{
    get => layoutManager;
    set
    {
        layoutManager = value;
        layoutManager.Board = this;
    }
}
```

此实现的关键细节在于它如何将 `LayoutManager` 上的 `Board` 属性分配给您的 `BoardLayout` 控件。这是为了允许管理器与布局进行交互。

需要考虑的一件非常重要的事情是，当您创建可以在 XAML 中设置的属性时，它们的设置器可能会在您的控件设置其 `BindingContext` 属性之前被调用。因此，当依赖这两个功能时，您通常需要处理这两种情况。举一个具体的例子，您已经添加了 `LayoutManager` 属性。它也将允许您在其上设置绑定，但它不会有 `BindingContext` 传递下来。为此，您需要在 `BoardLayout` 类中重写 `OnBindingContextChanged` 方法，并将值分配给您的 `LayoutManager`。

```csharp
protected override void OnBindingContextChanged()
{
    base.OnBindingContextChanged();
    layoutManager.BindingContext = this.BindingContext;
}
```

过去，我发现以这种方式构建控件时，即使您不需要在实际实现中使用此方法，它对于调试事情不如预期时的情况也非常有用。例如，您可以设置一个断点来确保您被分配了一个 `BindingContext`，并且它是正确的类型。

#### 添加 ItemsSource 属性

您的 `BoardLayout` 还需要接受一个最终将在屏幕上显示的小部件集合。对于支持显示多个项目的控件，此类属性的常用名称是 `ItemsSource`。因此，添加一个具有该名称的属性。您需要在文件顶部添加以下内容：

```csharp
using System.Collections;
```

这是为了允许您使用 `IEnumerable` 类型。

```csharp
public static readonly BindableProperty ItemsSourceProperty = BindableProperty.Create(
    nameof(ItemsSource),
    typeof(IEnumerable),
    typeof(BoardLayout));

public IEnumerable ItemsSource
{
    get => (IEnumerable)GetValue(ItemsSourceProperty);
    set => SetValue(ItemsSourceProperty, value);
}
```

在大多数情况下，您会将 `ObservableCollection` 绑定到 `ItemsSource` 属性，该属性的类型与 `IEnumerable` 不同。通过选择使用 `IEnumerable`，它允许您的布局的使用者提供任何支持容纳多个项目的类型。这意味着您可以提供 `ObservableCollection`，也可以提供 `List`。

最后，您需要在 `BoardLayout.xaml.cs` 文件的顶部添加 `using` 语句。

```markdown
# FixedLayoutManager

既然您有了要在屏幕上显示的项目集合，您需要知道如何显示它们。通常，具有 `ItemsSource` 属性的控件也具有 `ItemTemplate` 或 `ItemTemplateSelector`，甚至两者兼有。`ItemTemplate` 允许开发人员定义 `ItemsSource` 中的每个项目将如何在屏幕上呈现。您不使用此方法的原因是因为您只能为所有项目定义一个模板。您将把小部件视图模型绑定到 `ItemsSource` 属性，这意味着您将拥有几个您想要显示的不同视图。这就是 `ItemTemplateSelector` 属性的用武之地。

```csharp
public static readonly BindableProperty ItemTemplateSelectorProperty = BindableProperty.Create(
    nameof(ItemTemplateSelector),
    typeof(DataTemplateSelector),
    typeof(BoardLayout));

public DataTemplateSelector ItemTemplateSelector
{
    get => (DataTemplateSelector)GetValue(ItemTemplateSelectorProperty);
    set => SetValue(ItemTemplateSelectorProperty, value);
}
```

您在此处为您的属性使用了 `DataTemplateSelector` 类型。您将在本章稍后部分创建一个实现，但现在它允许您重写 `OnSelectTemplate` 方法并为传入的项目提供合适的模板。

## 处理 ChildAdded 事件

我之前讨论过 `BindableLayout` 功能如何允许您基于绑定用多个视图填充控件。您需要挂钩到 `ChildAdded` 事件，以便您的 `LayoutManager` 实现可以确定新子项应放置的位置。

```csharp
private void Widgets_ChildAdded(object sender, ElementEventArgs e)
{
    if (e.Element is IWidgetView widgetView)
    {
        LayoutManager.SetPosition(e.Element, widgetView.Position);
    }
}
```

此处理程序检查正在添加的新子项是否为 `IWidgetView` 类型，如果是，则委托给 `LayoutManager` 实现来设置小部件的位置。

## 添加剩余部分

您还需要添加一些将由 `FixedLayoutManager` 使用的额外方法和属性。让我们边添加边讨论它们的用途。

在文件顶部添加 `using` 语句。

```csharp
using WidgetBoard.Controls;
```

然后添加第一个新方法。

```csharp
public void AddPlaceholder(Placeholder placeholder) => PlaceholderGrid.Children.Add(placeholder);
```

此方法允许调用者传递一个占位符，该占位符将被添加到 `PlaceholderGrid`。这在首次加载看板或处理从特定位置移除小部件时非常有用。

```csharp
public void RemovePlaceholder(Placeholder placeholder) => PlaceholderGrid.Children.Remove(placeholder);
```

此方法允许调用者传递一个占位符，该占位符将从 `PlaceholderGrid` 中移除。这在处理将小部件添加到特定位置时非常有用。

```csharp
public void AddColumn(ColumnDefinition columnDefinition)
{
    PlaceholderGrid.ColumnDefinitions.Add(columnDefinition);
    WidgetGrid.ColumnDefinitions.Add(columnDefinition);
}
```

此方法允许在 `PlaceholderGrid` 和 `WidgetGrid` 上定义看板的列。

```csharp
public void AddRow(RowDefinition rowDefinition)
{
    PlaceholderGrid.RowDefinitions.Add(rowDefinition);
    WidgetGrid.RowDefinitions.Add(rowDefinition);
}
```

此方法允许在 `PlaceholderGrid` 和 `WidgetGrid` 上定义看板的行。

```csharp
public IReadOnlyList<Placeholder> Placeholders => PlaceholderGrid.Children.OfType<Placeholder>().ToList();
```

此属性提供来自 `PlaceholderGrid` 的所有类型为 `Placeholder` 的子项。这是为了允许确定在添加小部件时需要移除哪个占位符。

## FixedLayoutManager 类

您需要创建的最后一个部分是 `FixedLayoutManager` 类。这将提供以下逻辑：

*   接受看板的行数和列数。
*   通过命令提供点击/单击支持。
*   构建看板布局。
*   为每个小部件设置正确的行/列位置。

创建文件，然后您可以逐步添加上述每个功能。让我们添加一个新的类文件，并将其命名为 `FixedLayoutManager.cs`。添加以下内容：

```csharp
namespace WidgetBoard.Layouts;

public class FixedLayoutManager
{
}
```

首先，您需要添加以下 `using` 语句：

```csharp
using System.Windows.Input;
using WidgetBoard.Controls;
```

并且还要使您的类继承自 `BindableObject` 并实现您的 `ILayoutManager` 接口。您的类现在应如下所示：

```csharp
using System.Windows.Input;
using WidgetBoard.Controls;

namespace WidgetBoard.Layouts;

public class FixedLayoutManager : BindableObject, ILayoutManager
{
}
```

继承自 `BindableObject` 的原因是因为您需要在此类上添加一些可绑定属性，以便使用此实现的开发人员可以将值绑定到这些属性。

### 接受看板的行数和列数

您需要添加设置要在固定布局看板中显示的行数和列数的能力。为此，您将向 `FixedLayoutManager` 类添加两个可绑定属性。

#### 添加 NumberOfColumns 属性
```

```markdown
# FixedLayoutManager 实现详解

```csharp
public static readonly BindableProperty NumberOfColumnsProperty = BindableProperty.Create(
    nameof(NumberOfColumns), typeof(int), typeof(FixedLayoutManager),
    defaultBindingMode: BindingMode.OneWay, propertyChanged: OnNumberOfColumnsChanged);

public int NumberOfColumns
{
    get => (int)GetValue(NumberOfColumnsProperty);
    set => SetValue(NumberOfColumnsProperty, value);
}

static void OnNumberOfColumnsChanged(BindableObject bindable, object oldValue, object newValue)
{
    var manager = (FixedLayoutManager)bindable;
    manager.InitialiseGrid();
}
```

此实现与您之前创建的可绑定属性的主要区别在于使用了 `propertyChanged` 参数。它允许您定义一个方法（参见 `OnNumberOfColumnsChanged`），该方法将在属性值更改时被调用。

属性更改方法仅在值更改时被调用。这意味着如果值没有从默认值更改，它可能最初不会被调用。

### 添加 NumberOfRows 属性

```csharp
public static readonly BindableProperty NumberOfRowsProperty = BindableProperty.Create(
    nameof(NumberOfRows), typeof(int), typeof(FixedLayoutManager),
    defaultBindingMode: BindingMode.OneWay, propertyChanged: OnNumberOfRowsChanged);

public int NumberOfRows
{
    get => (int)GetValue(NumberOfRowsProperty);
    set => SetValue(NumberOfRowsProperty, value);
}

static void OnNumberOfRowsChanged(BindableObject bindable, object oldValue, object newValue)
{
    var manager = (FixedLayoutManager)bindable;
    manager.InitialiseGrid();
}
```

这与您刚刚添加的 `NumberOfColumns` 属性几乎相同，只是 `NumberOfRows` 值不同。

### 通过命令提供点击/单击支持

您列表中的下一项是提供处理点击/单击支持的能力。这是您第一次提供命令支持；您在绑定中使用过命令，但那是在源端，而不是像这里这样的目标端。

首先，您需要添加可绑定属性，这应该开始感觉相当熟悉了。

```csharp
public static readonly BindableProperty PlaceholderTappedCommandProperty = BindableProperty.Create(
    nameof(PlaceholderTappedCommand), typeof(ICommand), typeof(FixedLayoutManager));

public ICommand PlaceholderTappedCommand
{
    get => (ICommand)GetValue(PlaceholderTappedCommandProperty);
    set => SetValue(PlaceholderTappedCommandProperty, value);
}
```

接下来，您需要添加将执行命令的代码。您将依赖于使用 `TapGestureRecognizer`，方法是在您将在下一节中添加的 `InitialiseGrid` 方法内部向您的 `Placeholder` 控件添加一个。现在，您可以添加将要使用的方法，以便您可以专注于如何执行命令。让我们添加代码，然后查看详细信息。

```csharp
private void TapGestureRecognizer_Tapped(object sender, EventArgs e)
{
    if (sender is Placeholder placeholder)
    {
        if (PlaceholderTappedCommand?.CanExecute(placeholder.Position) == true)
        {
            PlaceholderTappedCommand.Execute(placeholder.Position);
        }
    }
}
```

从实现中可以看出，命令执行逻辑有三个主要部分：

*   首先，您确保命令有一个值。
*   其次，您检查是否可以执行该命令。如果您还记得第 5 章，您提供了一个方法来防止命令在用户尚未输入 `BoardName` 时执行。
*   最后，您执行命令并传入命令参数。对于此场景，您将传入占位符的当前位置，以便在添加小部件时，它可以被放置在同一位置。

### 构建看板布局

现在您可以专注于布局底层的 `Grid`，使它们按照用户输入的行和列值显示。

首先，添加一个属性来存储当前的 `Board`，因为在构建布局时需要用到它。您还需要记录是否已经构建了布局，以防止任何不必要的更新重建用户界面。

```csharp
private BoardLayout board;
private bool isInitialised;

public BoardLayout Board
{
    get => board;
    set
    {
        board = value;
        InitialiseGrid();
    }
}
```

构建网格布局的方法有几个部分，让我们边添加边讨论它们的价值。您首先需要确保 `Board`、`NumberOfRows` 和 `NumberOfColumns` 属性具有有效值，并且您尚未构建 UI。

```csharp
private void InitialiseGrid()
{
    if (Board is null || NumberOfColumns == 0 || NumberOfRows == 0 || isInitialised == true)
    {
        return;
    }
    isInitialised = true;
}
```

下一步是使用 `NumberOfColumns` 值并将它们添加到您的 `Board`。让我们将其添加到 `InitialiseGrid` 方法的末尾。

```csharp
for (int i = 0; i < NumberOfColumns; i++)
{
    Board.AddColumn(new ColumnDefinition(new GridLength(1, GridUnitType.Star)));
}
```

`GridUnitType.Star` 值意味着每列将均分网格的宽度。因此，如果 `Grid` 宽 300 像素，并且您有 3 列，那么每列的宽度为 100 像素。

下一步是使用 `NumberOfRows` 值并将它们添加到您的 `Board`。让我们将其添加到 `InitialiseGrid` 方法的末尾。

```csharp
for (int i = 0; i < NumberOfRows; i++)
{
    Board.AddRow(new RowDefinition(new GridLength(1, GridUnitType.Star)));
}
```

`InitialiseGrid` 方法的最后一步是使用 `Placeholder` 控件填充每个单元格（行和列）组合。
```

```markdown
# 使用您的布局

在您可以开始使用您创建的 `BoardLayout` 之前，还有一些工作要做。您需要

*   添加一个工厂，该工厂将创建您的小部件的实例。
*   添加我之前提到的 `DataTemplateSelector`。
*   更新您的 `FixedBoardPageViewModel`，以便您的绑定能够工作。

## 添加一个工厂，该工厂将创建您的小部件的实例

为此，您将在项目的根目录中创建一个名为 `WidgetFactory` 的新类。

```csharp
using WidgetBoard.ViewModels;
using WidgetBoard.Views;

namespace WidgetBoard;

public class WidgetFactory
{
}
```

此工厂有三个主要目的：

*   允许注册小部件视图和视图模型
*   创建小部件视图
*   创建小部件视图模型

那么，让我们来支持这三个需求。

### 允许注册小部件视图和视图模型

您需要添加以下代码：

```csharp
private static IDictionary<Type, Type> widgetRegistrations = new Dictionary<Type, Type>();
private static IDictionary<string, Type> widgetNameRegistrations = new Dictionary<string, Type>();

public static void RegisterWidget<TWidgetView, TWidgetViewModel>(string displayName)
    where TWidgetView : IWidgetView
    where TWidgetViewModel : IWidgetViewModel
{
    widgetRegistrations.Add(typeof(TWidgetViewModel), typeof(TWidgetView));
    widgetNameRegistrations.Add(displayName, typeof(TWidgetViewModel));
}

public IList<string> AvailableWidgets => widgetNameRegistrations.Keys.ToList();
```

上面的代码可能看起来有点复杂，但如果您分解它，希望它会变得清晰。您添加了两个字段，它们将存储创建小部件实例时所需的类型信息和名称信息。

`RegisterWidget` 方法接受一个显示名称参数和两个类型：

*   `TWidgetView`：这必须实现您的 `IWidgetView` 接口。
*   `TWidgetViewModel`：这必须实现您的 `IWidgetViewModel` 接口。

然后，您存储视图模型类型和视图类型之间的映射（`widgetRegistrations`）。这允许您在传入视图模型时创建视图。这确实有助于您在视图和视图模型之间保持清晰的分离。

您还存储了显示名称和视图模型类型之间的映射（`widgetNameRegistrations`）。这将允许您在屏幕上向用户呈现一个选项。一旦他们选择了要添加的小部件的名称，工厂将创建它的一个实例。

### 创建小部件视图

您首先需要向构造函数添加一个依赖项。

```csharp
private readonly IServiceProvider serviceProvider;

public WidgetFactory(IServiceProvider serviceProvider)
{
    this.serviceProvider = serviceProvider;
}
```

`IServiceProvider` 将允许您创建小部件的新实例，并确保它们获得所有依赖项。无需担心需要像处理其他所需依赖项那样向 `MauiAppBuilder` 注册 `IServiceProvider` 实现。这是由 .NET MAUI 自动提供的。

现在让我们添加创建小部件视图的能力。

```csharp
public IWidgetView CreateWidget(IWidgetViewModel widgetViewModel)
{
    if (widgetRegistrations.TryGetValue(widgetViewModel.GetType(), out var widgetViewType))
    {
        var widgetView = (IWidgetView)serviceProvider.GetRequiredService(widgetViewType);
        widgetView.WidgetViewModel = widgetViewModel;
        return widgetView;
    }
    return null;
}
```

分解一下，

*   您检查提供的 `widgetViewModel` 的类型是否已在工厂中注册。
*   如果是，您使用 `IServiceProvider` 来获取关联的小部件视图的实例。
*   您将 `widgetViewModel` 参数值分配给小部件视图上的 `WidgetViewModel` 属性。这是为了允许设置小部件的 `BindingContext` 属性。

### 创建小部件视图模型

您还需要提供创建小部件视图模型的能力，因为这在您的视图模型中是必需的。

## 为每个小部件设置正确的行/列位置

构建看板布局的最后一部分是提供 `FixedLayoutManager` 正在实现的 `ILayoutManager` 接口所需的方法。此方法将

*   根据传入的 `position` 参数计算列/行值。
*   将传入的 `bindableObject` 参数定位到计算出的列和行位置。
*   移除该位置上的任何现有 `Placeholder`。

```csharp
public void SetPosition(BindableObject bindableObject, int position)
{
    if (NumberOfColumns == 0)
    {
        return;
    }

    int column = position % NumberOfColumns;
    int row = position / NumberOfColumns;

    Grid.SetColumn(bindableObject, column);
    Grid.SetRow(bindableObject, row);

    var placeholder = Board.Placeholders.Where(p => p.Position == position).FirstOrDefault();
    if (placeholder is not null)
    {
        Board.RemovePlaceholder(placeholder);
    }
}
```

既然您已经完成了提供 `BoardLayout` 并使用 `FixedLayoutManager` 类管理其布局的工作，您应该继续在您的应用程序中使用它。

## 初始化布局

在上述代码中，您

*   循环遍历行/列的组合
*   创建了一个 `Placeholder` 控件
*   设置了其位置以供以后使用
*   添加了一个 `TapGestureRecognizer` 来处理用户交互
*   将 `Placeholder` 添加到了 `Board`
*   将 `Placeholder` 定位到正确的列和行位置

```csharp
for (int column = 0; column < NumberOfColumns; column++)
{
    for (int row = 0; row < NumberOfRows; row++)
    {
        var placeholder = new Placeholder();
        placeholder.Position = row * NumberOfColumns + column;

        var tapGestureRecognizer = new TapGestureRecognizer();
        tapGestureRecognizer.Tapped += TapGestureRecognizer_Tapped;
        placeholder.GestureRecognizers.Add(tapGestureRecognizer);

        Board.AddPlaceholder(placeholder);
        Grid.SetColumn(placeholder, column);
        Grid.SetRow(placeholder, row);
    }
}
```

## 创建和注册 Widget 工厂

```csharp
public IWidgetViewModel CreateWidgetViewModel(string displayname)
{
    if (widgetNameRegistrations.TryGetValue(displayname, out var widgetViewModelType))
    {
        return (IWidgetViewModel)serviceProvider.GetRequiredService(widgetViewModelType);
    }
    return null;
}
```

分解一下，
*   您检查提供的 `displayname` 是否已在工厂中注册。
*   如果是，您使用 `IServiceProvider` 来获取关联的小部件视图模型的实例。

### 向 MauiAppBuilder 注册工厂

在您的 `MauiProgram.cs` 文件中，您需要向 `MauiAppBuilder` 注册您的 `WidgetFactory`，以确保任何依赖项都能解析它。打开该文件，并将以下行添加到 `CreateMauiApp` 方法中：

```csharp
builder.Services.AddSingleton<WidgetFactory>();
```

### 向工厂注册您的 ClockWidget

既然您有了 `WidgetFactory`，您需要修改它，以便工厂可以为您创建小部件。这需要几个步骤，让我们逐步进行。

首先，打开 `ClockWidgetView.xaml.cs` 文件并将其更改为以下内容：

```csharp
using WidgetBoard.ViewModels;

namespace WidgetBoard.Views;

public partial class ClockWidgetView : Label, IWidgetView
{
    public ClockWidgetView(ClockWidgetViewModel clockWidgetViewModel)
    {
        InitializeComponent();
        WidgetViewModel = clockWidgetViewModel;
        BindingContext = clockWidgetViewModel;
    }

    public IWidgetViewModel WidgetViewModel { get; set; }
}
```

这导致您的 `ClockWidgetView` 依赖于 `ClockWidgetViewModel`。

接下来，您需要向工厂注册您的小部件。打开您的 `MauiProgram.cs` 文件，并将以下行添加到 `CreateMauiApp` 方法中：

```csharp
WidgetFactory.RegisterWidget("Clock");
builder.Services.AddTransient<ClockWidgetView>();
builder.Services.AddTransient<ClockWidgetViewModel>();
```

这将使 `WidgetFactory` 在您的覆盖层中呈现时，能够将时钟小部件作为一个选项返回。

## WidgetTemplateSelector

此实现的主要目的是在您将存储在 `FixedBoardPageViewModel` 上的小部件视图模型与实际可以在屏幕上渲染的内容之间提供转换。您将依赖于您刚刚创建的 `WidgetFactory`。在根项目文件夹下创建该类。

```csharp
using WidgetBoard.ViewModels;

namespace WidgetBoard.Views;

public class WidgetTemplateSelector : DataTemplateSelector
{
    private readonly WidgetFactory widgetFactory;

    public WidgetTemplateSelector(WidgetFactory widgetFactory)
    {
        this.widgetFactory = widgetFactory;
    }

    protected override DataTemplate OnSelectTemplate(object item, BindableObject container)
    {
        if (item is IWidgetViewModel widgetViewModel)
        {
            return new DataTemplate(() => widgetFactory.CreateWidget(widgetViewModel));
        }
        return null;
    }
}
```

您需要关注的主要部分是 `OnSelectTemplate` 方法。我之前简要讨论过此方法的目的；现在让我们更深入地研究一下。它的主要目的是提供一个 `DataTemplate` 和可以在屏幕上渲染的内容。这是保持视图和视图模型分离的好方法。

在您的实现中，您可以看到
*   您检查传入的项目是否实现了您的 `IWidgetViewModel` 接口。
*   如果是，那么您创建一个新的 `DataTemplate`，并依赖于 `WidgetFactory` 来返回映射到视图模型类型的小部件视图。

### 向 MauiAppBuilder 注册模板选择器

在您的 `MauiProgram.cs` 文件中，您需要向 `MauiAppBuilder` 注册您的 `WidgetTemplateSelector`，以确保任何依赖项都能解析它。打开该文件，并将以下行添加到 `CreateMauiApp` 方法中：

```csharp
builder.Services.AddSingleton<WidgetTemplateSelector>();
```

## 更新 FixedBoardPageViewModel

您需要添加可以在视图中绑定的属性。

```csharp
private string boardName;
private int numberOfColumns;
private int numberOfRows;

public string BoardName
{
    get => boardName;
    set => SetProperty(ref boardName, value);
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

public ObservableCollection<IWidgetViewModel> Widgets { get; }
public WidgetTemplateSelector WidgetTemplateSelector { get; }
```

请注意，`Widgets` 和 `WidgetTemplateSelector` 属性不会调用 `SetProperty` 方法来通知 UI 更改。这是一个完全有效的场景。您知道该值将在构造函数中设置，因此该值将在应用绑定之前设置。

您还需要将剩余的代码添加到您在上一章中添加的 `ApplyQueryAttributes` 方法中。它现在应如下所示：

```csharp
public void ApplyQueryAttributes(IDictionary<string, object> query)
{
    var board = query["Board"] as Board;
    BoardName = board.Name;
    NumberOfColumns = ((FixedLayout)board.Layout).NumberOfColumns;
    NumberOfRows = ((FixedLayout)board.Layout).NumberOfRows;
}
```

最后，您需要将 `WidgetTemplateSelector` 作为依赖项添加到构造函数中。它现在应如下所示：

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

```csharp
<Entry Placeholder="Enter board name"
       SemanticProperties.Description="Enter a name for your widget board." />
```

现在这将导致播报 *“输入看板名称，正在编辑，空白”*，这对用户来说有用得多。
您可以更进一步。您上面有一个标签，其文本仅为“名称”。如果您将其更改为使用新的描述性文本，那么您可以将其 `SemanticProperties.Description` 值设置为其文本。让我们现在就这样做；更改以**粗体**突出显示：

```xml
<Label Text="Name"
       SemanticProperties.Description="Board Name" />
```

生成的代码可能看起来不那么吸引人，但它提供了许多好处：
*   标签上的文本描述信息更丰富。
*   当您添加本地化支持时，您将只有一个文本字段需要更新。

macOS 屏幕阅读器确实在您一直在改进的播报之后提供了第二个播报。这个后续播报是 *“您当前在一个文本字段上。要在此字段中输入文本，请键入。”* 这不是信息最丰富的，所以让我们为用户提供更好的提示。设置 `SemanticProperties.Description` 属性的行为将自动使屏幕阅读器播报可视元素。默认情况下，`Image` 控件不会被播报，但通过设置此属性，当控件获得语义焦点时，文本将被播报。

#### SemanticProperties.Hint

`SemanticProperties.Hint` 属性允许您提供一个字符串，屏幕阅读器将向用户播报该字符串，以便他们更好地理解控件的用途。
让我们向 `Entry` 添加一个提示，添加部分以**粗体**显示：

```xml
<Entry Placeholder="Enter board name"
       SemanticProperties.Description="Enter a name for your widget board."
       SemanticProperties.Hint="Provide a name to identify your widget board. This is a required field." />
```

此更改导致播报 *“提供一个名称，用于标识您的小部件看板。这是一个必填字段。您当前在一个文本字段上。要在此字段中输入文本，请键入。”*
我想您会同意，这为用户增加了更多的上下文，这是一件好事。

#### SemanticProperties.HeadingLevel

`SemanticProperties.HeadingLevel` 属性允许您将元素标记为标题，以帮助组织 UI 并使其更易于用户导航。一些屏幕阅读器使用户能够快速在标题之间跳转，从而为那些依赖屏幕阅读器的用户提供更友好的导航。标题的级别从 1 到 9，由 `SemanticHeadingLevel` 枚举表示。

#### SemanticScreenReader

.NET MAUI 提供了 `SemanticScreenReader`，它使您能够指示屏幕阅读器向用户播报一些文本。如果您希望向用户呈现指令或在他们暂停交互时提示他们，这将特别有效。
`SemanticScreenReader` 提供了一个静态的 `Announce` 方法来执行播报，它还提供了一个 `Default` 实例。我个人喜欢利用 .NET MAUI 为您提供 `Current` 或 `Default` 实例的场景，并将其注册到应用程序构建器，以充分利用依赖注入支持。为此，请在您的 `MauiProgram.cs` 文件中编写以下代码行：

```csharp
builder.Services.AddSingleton(SemanticScreenReader.Default);
```

注册屏幕阅读器后，您可以在用户点击保存按钮后播报新看板已成功创建。您需要打开 `BoardDetailsPageViewModel.cs` 文件并进行以下更改。
添加只读字段。

```csharp
private readonly ISemanticScreenReader semanticScreenReader;
```

在构造函数中分配一个值，只需将**粗体代码**应用于您现有的内容。

```csharp
public BoardDetailsPageViewModel(ISemanticScreenReader semanticScreenReader)
{
    this.semanticScreenReader = semanticScreenReader;
    SaveCommand = new Command(
        () => Save(),
        () => !string.IsNullOrWhiteSpace(BoardName));
}
```

在您的 `Save` 方法中调用 `Announce`，只需将**粗体代码**应用于您现有的内容。

```csharp
private async void Save()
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
    semanticScreenReader.Announce($"A new board with the name {BoardName} was created successfully.");
    await Shell.Current.GoToAsync(
        "fixedboard",
        new Dictionary<string, object>
        {
            { "Board", board}
        });
}
```

如果您运行应用程序并保存一个名为“My work board”的新看板，您将观察到屏幕阅读器会播报 *“一个名为 My work board 的新看板已成功创建。”*
这为用户提供了有价值的听觉反馈。如果您预计保存过程需要一些时间，您还可以在过程开始时进行播报，以让用户了解情况。

#### AutomationProperties

`AutomationProperties` 是旧的 Xamarin.Forms 方式，用于向每个平台上的屏幕阅读器公开信息。我不会涵盖所有选项，因为有些已被您刚刚了解的 `SemanticProperties` 部分所取代。以下是提供不同功能集的重要选项。

##### AutomationProperties.ExcludedWithChildren

`AutomationProperties.ExcludeWithChildren` 属性允许开发人员从可访问性树中排除提供的元素及其所有子元素。将此属性设置为 `true` 将从可访问性树中排除该元素及其所有子元素。

##### AutomationProperties.IsInAccessibleTree

`AutomationProperties.IsInAccessibleTree` 属性允许开发人员决定该元素是否对屏幕阅读器可见。此功能的一个常见场景是隐藏纯粹用于装饰目的的控件，例如 `Label` 或 `Image` 控件（例如，背景图像）。将此属性设置为 `true` 将从可访问性树中排除该元素。

### 合适的对比度

WCAG 在指南 *1.4.3 对比度（最低）– AA 级* 中指出，文本和文本图像的视觉呈现具有至少 4.5:1 的对比度，但以下情况除外：
*   **大文本**：大文本和大文本图像的对比度至少为 3:1。
*   **偶然的**：作为非活动用户界面组件的一部分、纯粹是装饰、对任何人不可见或包含大量其他视觉内容的图片的一部分的文本或文本图像，没有对比度要求。
*   **标识**：作为徽标或品牌名称一部分的文本没有对比度要求。

这一切都归结为在显示文本时计算应用程序中较浅和较深颜色之间的差异。如果该对比度为 4.5:1 或更高，则合适。让我们看看这是如何计算的：

```
(L1 + 0.05) / (L2 + 0.05)
```

其中 `L1` 是较浅颜色的相对亮度，`L2` 是较深颜色的相对亮度。相对亮度定义为 *色彩空间中任何点的相对亮度，标准化为最暗黑色为 0，最亮白色为 1*。相对亮度可以进一步计算为

```
对于 sRGB 色彩空间，颜色的相对亮度定义为
L = 0.2126 * R + 0.7152 * G + 0.0722 * B
其中 R、G 和 B 定义为：
如果 RsRGB <= 0.03928，则 R = RsRGB/12.92，否则 R = ((RsRGB+0.055)/1.055) ^ 2.4
如果 GsRGB <= 0.03928，则 G = GsRGB/12.92，否则 G = ((GsRGB+0.055)/1.055) ^ 2.4
如果 BsRGB <= 0.03928，则 B = BsRGB/12.92，否则 B = ((BsRGB+0.055)/1.055) ^ 2.4
并且 RsRGB、GsRGB 和 BsRGB 定义为：
RsRGB = R8bit/255
GsRGB = G8bit/255
BsRGB = B8bit/255
“^” 字符是幂运算符。
```

这些公式取自 [`www.w3.org/TR/WCAG21/#dfn-relative-luminance`](http://www.w3.org/TR/WCAG21/%2523dfn-relative-luminance)。让我们将其转换为一些 C#，使其更容易理解，并且您可以用来测试您的颜色选择。

```csharp
private static double GetContrastRatio(Color lighterColor, Color darkerColor)
{
    var l1 = GetRelativeLuminance(lighterColor);
    var l2 = GetRelativeLuminance(darkerColor);
    return (l1 + 0.05) / (l2 + 0.05);
}

private static double GetRelativeLuminance(Color color)
{
    var r = GetRelativeComponent(color.Red);
    var g = GetRelativeComponent(color.Green);
    var b = GetRelativeComponent(color.Blue);
    return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}

private static double GetRelativeComponent(float component)
{
    if (component <= 0.03928)
    {
        return component / 12.92;
    }
    return Math.Pow(((component + 0.055) / 1.055), 2.4);
}
```

如果您查看一下用于文本控件和背景颜色的颜色，您可以计算出是否需要改进对比度。通过检查您的 `Styles.xaml` 文件，您可以看到您的 `Label` 控件使用 `Gray900` 作为文本颜色。检查 `Colors.xaml` 文件，您可以看到此 `Gray900` 颜色的值为 `#212121`。因此，您可以使用您的方法来计算对比度：

```csharp
GetContrastRatio(Colors.White, Color.FromArgb("#212121"));
```

这为您提供了 16.10:1 的对比度，这意味着这提供了非常好的对比度。最佳对比度是白底黑字，对比度为 21:1。因此，您无需对配色方案进行任何更改，这表明 .NET MAUI 附带了适合构建可访问应用程序的默认颜色选项。

### 动态文本大小

WCAG 在指南 *1.4.4 调整文本大小 – AA 级* 中指出，除了字幕和文本图像外，文本可以在没有辅助技术的情况下调整大小，最高可达 200%，而不会丢失内容或功能。此指南主要侧重于强调这样一个事实：仍有很大一部分用户不依赖可访问性功能（如屏幕阅读器或屏幕放大镜），而他们本可以从中受益。该指南进一步指出，作为开发人员，您应该提供将应用程序中的文本缩放到 200% 的能力，而无需依赖操作系统来执行缩放。在本节中，我不打算专注于添加该特定功能；但是，我将讨论一些有助于此功能以及使用辅助技术选项的方法。

#### 避免固定大小

尽可能避免为任何可以包含文本的控件设置 `WidthRequest` 和 `HeightRequest` 属性。
想象一下，您在 `BoardDetailsPage.xaml` 文件的 `Label` 控件上设置了 `WidthRequest="200"` 和 `HeightRequest="30"`。您最初会看到文本在使用标准字体缩放选项时很好地适应。图 7-1 显示了您的应用程序使用固定大小控件和小字体大小。

![img/530210_1_En_7_Fig1_HTML.png](img/530210_1_En_7_Fig1_HTML.png)
*图 7-1 您的应用程序使用固定大小和小字体大小*

但是，如果您将缩放比例提高到 200%，您将看到一个相当不愉快的屏幕。图 7-2 显示了您的应用程序使用固定大小控件和大字体大小，突出显示文本被裁剪且不可读。

![img/530210_1_En_7_Fig2_HTML.png](img/530210_1_En_7_Fig2_HTML.png)
*图 7-2 您的应用程序使用固定大小和大字体大小*

实际上，您最初在 `Label` 控件上没有设置 `WidthRequest` 和 `HeightRequest` 值的更改似乎提供了最佳体验。图 7-3 显示了当控件大小不固定时，您的应用程序对字体大小变化的响应。

![img/530210_1_En_7_Fig3_HTML.png](img/530210_1_En_7_Fig3_HTML.png)
*图 7-3 您的应用程序显示对字体缩放的响应能力*

#### 优先使用最小尺寸

在可能的情况下，您应该优先使用 `MinimumWidthRequest` 和 `MinimumHeightRequest`，而不是 `WidthRequest` 和 `HeightRequest`。这允许控件增长。在某些情况下，结合使用 Minimum 和 Maximum 属性值可以在引入缩放时提供良好的体验。

#### 字体自动缩放

默认情况下，.NET MAUI 应用程序中所有渲染文本的控件都将 `FontAutoScalingEnabled` 属性设置为 `true`。这意味着当操作系统的字体缩放设置更改时，控件会自动相应地缩放其字体大小。在某些情况下，禁用此功能可以提供更易于访问的体验。一个例子是我构建的一个单词搜索应用程序。该应用程序使字母尽可能大，因此操作系统任何额外的缩放都会导致部分文本被截断。我建议谨慎使用此选项。

### 测试应用程序的可访问性

.NET MAUI 支持的每个平台都有自己的一套关于测试可访问性的指南，甚至还有帮助实现这一目标的工具。在本节中，您将简要了解每个平台提供商提供了什么。

#### Android

与每个其他平台提供商一样，Google 确实建议您执行手动测试，例如打开 TalkBack 并验证用户体验是否如您所设计的那样。Google 还提供了一些分析工具来检测是否未满足任何可访问性指南。Google 提供了一个很好的列表，其中包含每个工具提供的功能的细分，网址为 [`https://developer.android.com/guide/topics/ui/accessibility/testing#analysis`](https://developer.android.com/guide/topics/ui/accessibility/testing%2523analysis)。

#### iOS

Apple 在这方面提供的功能不如 Google 多。有 Accessibility Inspector，但它只专注于允许您查看将提供给屏幕阅读器的信息。我觉得这不如在打开 VoiceOver 助手的情况下对您的应用程序进行试运行那么好。有关 Apple 提供的功能的更多信息，请访问 [`https://developer.apple.com/library/archive/technotes/TestingAccessibilityOfiOSApps/TestAccessibilityiniOSSimulatorwithAccessibilityInspector/TestAccessibilityiniOSSimulatorwithAccessibilityInspector.html`](https://developer.apple.com/library/archive/technotes/TestingAccessibilityOfiOSApps/TestAccessibilityiniOSSimulatorwithAccessibilityInspector/TestAccessibilityiniOSSimulatorwithAccessibilityInspector.html)。

#### macOS

Apple 在 macOS 上测试时提供了一些额外的功能。它确实像 iOS 一样提供了 Accessibility Inspector，以及 Accessibility Verifier。此工具允许您针对您的应用程序运行测试，以验证诸如可访问性描述是否已在所有必需元素上定义之类的项目。有关这些功能的更多信息，请访问 [`https://developer.apple.com/library/archive/documentation/Accessibility/Conceptual/AccessibilityMacOSX/OSXAXTestingApps.html`](https://developer.apple.com/library/archive/documentation/Accessibility/Conceptual/AccessibilityMacOSX/OSXAXTestingApps.html)。

#### Windows

Microsoft 在测试应用程序的可访问性方面提供了最多的选项。Windows 软件开发工具包 (SDK) 提供了多种工具，例如检查应用程序并查看所有相关属性的能力，以及验证可访问性状态的自动化测试。所有工具的详细信息可以在 [`https://docs.microsoft.com/windows/apps/design/accessibility/accessibility-testing`](https://docs.microsoft.com/windows/apps/design/accessibility/accessibility-testing) 找到。

### 可访问性清单

以下清单由 Microsoft 在其文档站点上提供，网址为 [`https://docs.microsoft.com/dotnet/maui/fundamentals/accessibility#accessibility-checklist`](https://docs.microsoft.com/dotnet/maui/fundamentals/accessibility%2523accessibility-checklist)。我没有添加或改写它，因为我相信它提供了可能提供可访问支持的方式的出色细分。

遵循以下提示，确保您的 .NET MAUI 应用程序对尽可能广泛的受众是可访问的：
*   通过遵循 Web 内容可访问性指南 (WCAG)，确保您的应用程序对所有人都是可感知、可操作、可理解和健壮的。WCAG 是 Web 和移动设备的全球可访问性标准和法律基准。有关更多信息，请参阅 Web 内容可访问性指南 (WCAG) 概述。
*   确保用户界面是自描述的。测试您用户界面的所有元素是否都可以通过屏幕阅读器访问。必要时添加描述性文本和提示。
*   确保图像和图标具有替代文本描述。
*   支持大字体和高对比度。避免硬编码控件尺寸，而是优先选择可以调整大小以适应更大字体大小的布局。在高对比度模式下测试配色方案，以确保它们可读。
*   在设计可视树时考虑导航。使用适当的布局控件，以便使用替代输入方法在控件之间导航遵循与使用触摸相同的逻辑流程。此外，从屏幕阅读器中排除不必要的元素（例如，装饰性图像或已可访问字段的标签）。
*   不要仅仅依赖音频或颜色提示。避免出现进度、完成或其他状态的唯一指示是声音或颜色变化的情况。要么设计包含清晰视觉提示的用户界面，仅将声音和颜色作为强化，要么添加特定的可访问性指示器。选择颜色时，尽量避免使用色盲用户难以区分的调色板。
*   为视频内容提供字幕，为音频内容提供可读的脚本。提供控制音频或视频内容速度的控件也很有帮助，并确保音量和传输控件易于找到和使用。
*   当应用程序支持多种语言时，本地化您的可访问性描述。
*   在应用程序针对的每个平台上测试其可访问性功能。有关更多信息，请参阅测试可访问性。

## 总结

在本章中，您
*   了解了什么是可访问性
*   学习了为什么构建包容性应用程序很重要
*   了解了如何利用 .NET MAUI 功能
*   考虑了其他场景以及如何支持它们
*   查看了一些测试选项，以支持您构建可访问应用程序的旅程

在下一章中，您将
*   向看板添加一个小部件。
*   探索显示覆盖层时可用的不同选项。
*   探索如何为您的应用程序定义样式信息。
*   学习如何处理在亮色和暗色模式下运行的设备。
*   学习如何应用触发器来增强您的 UI。
*   探索如何为您的应用程序部分制作动画。
*   探索将触发器和动画结合使用时会发生什么。

## 源代码

本章的源代码可以在 GitHub 仓库中找到：[`https://github.com/Apress/Introducing-MAUI/tree/main/ch07`](https://github.com/Apress/Introducing-MAUI/tree/main/ch07)。

## 额外作业

选择您最喜欢且完全熟悉的应用程序之一，因为您知道它的布局以及如何使用它。然后继续
*   在手机上打开屏幕阅读助手。
*   尝试在此应用程序中导航。
*   更好的是，尝试用眼罩遮住您的视力，或者如果您戴眼镜，请摘下眼镜。尝试完全依赖屏幕阅读器。
*   也许尝试同样的操作，但修改设备字体缩放，看看应用程序是否能够处理文本大小的增加，或者是否甚至允许此选项。

目标是了解视力有限的用户在使用相同应用程序时的体验。记录应用程序做得好和做得不好的地方。这对您所有人来说都是一个非常好的学习练习！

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

```