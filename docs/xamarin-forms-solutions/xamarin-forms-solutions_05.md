# 1. 基础

在本章中，我们将探讨一些 Xamarin.Forms 的基础知识。本书后续内容将反复用到此处解释的概念，因此理解这些基础原理至关重要。如果你已经对 Forms 有一定了解，特别是自定义渲染器、`DependencyService`、`MessagingCenter`、行为和效果，那么跳过本章可能也无妨。若不然，请继续阅读。

## 自定义渲染器

Xamarin.Forms 的核心是渲染器。Xamarin.Forms 是一个允许你将用户界面（UI）定义为抽象层的库，而非为每个平台分别实现 UI。为了实现这一点，Xamarin 提供了一组所谓的渲染器，这些渲染器会将这些抽象控件转换为你所用平台的原生控件。

### 内置渲染器

例如，如果你在运行时定义了一个（Xamarin.Forms 的）`Button`，它会被分别转换为 iOS 和 Android 平台上的 `UIButton` 和 `Android.Widget.Button`。你在 Forms 按钮上设置的所有属性，渲染器都会将其映射到该属性的原生等效项。如果找不到类似的属性，则会注入代码来模拟预期的行为。

图 1-1 展示了这一过程的示意图。

![A469504_1_En_1_Fig1_HTML.jpg](img/A469504_1_En_1_Fig1_HTML.jpg)

**图 1-1** Xamarin.Forms 中渲染器的示意图

你可能会疑惑，为什么还需要自定义渲染器。Xamarin 团队主要专注于实现每个控件最基本的属性，更具体地说，是那些当时 Xamarin.Forms 所支持的所有平台都支持的属性。但平台特定的控件通常拥有更多你可能想用、但 Xamarin.Forms 目前尚不支持的属性和功能。为了让你能够使用这些平台特定的属性，你可以编写自己的渲染器，通常称为自定义渲染器。

因此，如果 Xamarin 实现的默认渲染器无法满足你的需求，你随时可以选择自行实现。我不建议从头开始编写，但如果你执意如此，也是可行的。从头创建完整的自定义渲染器可以通过继承 `ViewRenderer` 来实现。当你从头实现自己的渲染器时，你需要负责从零开始创建一个平台控件。这意味着要将抽象的 Xamarin.Forms 控件转换为目标平台所属的控件，包括设置所有必要的属性。

更常见的做法是，继承默认渲染器，仅调整与你相关的部分。这样，你可以正常使用 Xamarin 团队为你编写的 99% 的代码，只需设置那一个你想要更改的属性即可。为了解释基本原理，我们将在下一节看一个示例。



### 实现自定义渲染器

假设我们想要自定义一个 Xamarin.Forms 的 `Entry` 控件。在图 1-2 中，你可以看到当我们为 iOS、Android 和 Windows 创建应用时，该输入控件在每个特定平台上是如何渲染的。

在顶层，我们可以在 XAML 或代码中定义一个 `Entry`。每当这段代码被执行时，Xamarin.Forms 会通过反射查找与该控件关联的渲染器，并实例化一个新的控件。这个新创建的控件就是 `Entry` 在特定平台上的等效实现。

对于输入控件，其渲染器被命名为 `EntryRenderer`。这是典型的命名约定：`<控件名称>Renderer`。当然也存在一些例外情况。有关渲染器的完整列表以及何时使用哪个渲染器，请参考文档页面：[`https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/custom-renderer/renderers`](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/custom-renderer/renderers)。

![A469504_1_En_1_Fig2_HTML.jpg](img/A469504_1_En_1_Fig2_HTML.jpg)

图 1-2

渲染 `Entry` 的默认路径

假设我们想要更改 Forms 渲染器的默认行为。例如，我们想更改此控件的背景颜色。请注意，Forms 本身就可以实现这一点，但在此示例中，我们将使用自己的渲染器来完成。

创建自定义渲染器大致需要三个步骤：

1.  **创建自定义控件** — 这需要在共享的 Xamarin.Forms 项目中创建。通常，你需要为你想要创建渲染器的控件创建一个继承类。稍后我们将解释原因。
2.  **在应用中使用该控件** — 这一步同样在共享的 Forms 项目中完成。你可以通过 XAML 或代码使用你的控件，并将其放置在屏幕和布局的任何位置。
3.  **为你的控件创建自定义渲染器** — 最后，你需要在每个你想要添加自定义功能的平台上实现自定义渲染器。并非绝对需要在每个平台上都实现。我们稍后会讨论这一点。

第一步并非绝对必要，但我建议你这样做。如果你不创建自定义控件，那么渲染器将应用于所有默认控件。这可能是你想要的，但通常并非如此。想象一下，你想为你的 `Entry` 控件边框添加颜色。通过为 `Entry` 实现自定义渲染器，你项目中所有的输入框都将拥有彩色边框。而通过将 `Entry` 子类化为 `MyEntry`，并将渲染器应用于 `MyEntry`，你就可以仅对这些控件应用颜色。

让我们开始第一步，创建自定义控件。这并不难；它可以只是默认控件的继承类，无需添加任何新内容。至少，如果将来你的需求发生变化，你仍然有机会向自定义控件中添加内容。

此示例的输入控件如代码清单 1-1 所示，它被命名为 `MyEntry`。

```
public class MyEntry : Entry
{
}
代码清单 1-1
我们将应用自定义渲染器的自定义输入控件
```

现在，我们简单地创建了一个新类型，其唯一目的是不渲染所有输入控件，而只渲染 `MyEntry` 类型的控件。

对于第二步，我们需要在应用的某个地方实现这个控件。由于本书中没有统一的示例应用，请参考代码清单 1-2 中的示例代码片段。

```
代码清单 1-2
使用 MyEntry 控件的 XAML 基本页面
```

代码清单 1-2 中的代码是 XAML（可扩展应用程序标记语言）。通过这种类似 XML 的语法，你可以定义你的 UI 设计。本书假设你之前已经使用过 Xamarin.Forms，并且知道什么是 XAML。如果不了解，请参考此链接获取更多信息：[`https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/`](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/)。

**注意**

在本书的后续内容中，我们将使用 XAML 来定义 UI。所有能在 XAML 中完成的事情也都能通过代码完成。使用 XAML 还是代码主要取决于个人喜好。

代码清单 1-2 中的代码有两点值得注意。首先，确保你在页面的根元素中包含了一个新的命名空间声明。在代码清单 1-2 中，它是这一行：`xmlns:local="clr-namespace:CustomRenderer;assembly=CustomRenderer"`。这类似于在你的类中添加 `using` 语句。现在，`local` 前缀可用于声明与其关联的命名空间中的控件。在本书的后续部分，你会更频繁地看到这种标签前缀，现在你知道这是因为命名空间声明。这就是 `<local:MyEntry />` 标签的作用。它定义了一个新控件，即我们的自定义控件，并从我们缩写为 `local` 的命名空间中获取它。由于我们的 `MyEntry` 控件只是 `Entry` 控件的继承类，因此 `Entry` 的所有属性在我们的控件中同样可用。



现在我们有了自己的自定义控件，并在应用中使用了它，是时候进行最后一步了：为其创建自定义渲染器。需要为每个要支持的平台创建渲染器类。但请注意，如果你决定只为某个平台实现渲染器，则无需为每个平台都实现自定义渲染器。例如，如果你想实现特定于 iOS 的功能，可以只为 iOS 创建渲染器。在 Android（或任何其他平台）上，默认渲染器将继续生效，不会发生任何变化。

要创建自定义渲染器，请在目标平台项目中创建一个新类。在本例中，我将把它命名为`MyEntryRenderer`。让我们首先关注 iOS。完整的实现见清单 1-3。

```
public class MyEntryRenderer : EntryRenderer {
    protected override void OnElementChanged (ElementChangedEventArgs e) {
        base.OnElementChanged (e);
        if (Control != null) {
            // Platform native control is created here, have at it
            Control.BackgroundColor = UIColor.FromRGB (42, 42, 42);
            Control.BorderStyle = UITextBorderStyle.Line;
        }
    }
}
Listing 1-3 The Implemented iOS Custom Renderer
```

在第一行，你可以看到我们如何继承自默认渲染器`EntryRenderer`。这是由 Xamarin 团队实现的渲染器。从该渲染器，我们重写了`OnElementChanged`方法。你将看到的大多数自定义渲染器都遵循这种模式。

`ElementChangedEventArgs`包含一些属性，这些属性会告诉你有关所渲染控件生命周期的一些信息。在运行时，`OnElementChanged`方法可能会被调用多次。以下是一些重要属性及其含义的说明。

*   `OldElement`——当控件被创建时，此属性可能为`null`。当它不为`null`时，表示控件正在被销毁，你应该取消订阅事件并清理任何其他资源。
*   `NewElement`——当控件被销毁时，此属性也可能为`null`。当它不为`null`时，表示控件正在被创建，你应该根据需要对其进行初始化。

`OldElement`和`NewElement`都将包含对 Xamarin.Forms 版本控件的引用。在本例中，它将是一个`Entry`。

在渲染器内部，有几个值得注意的属性。接下来我将解释它们。

*   `Control`——此属性包含对原生控件的引用。在我们的示例中，当渲染器初始化时，它将包含一个对`UITextField`的类型化引用。
*   `Element`——这将持有对 Xamarin.Forms 控件的引用。因此，在我们的例子中，那就是`Entry`。

所有这些属性和对象应该能为你提供足够的信息来理解控件的生命周期。基本上，你可以使用如清单 1-4 所示的样板代码。

```
protected override void OnElementChanged (ElementChangedEventArgs e) {
    base.OnElementChanged (e);
    if (Control == null) {
        // Instantiate the native control and assign it to the Control property
    }
    if (e.OldElement != null) {
        // Unsubscribe from event handlers and clean up any resources
    }
    if (e.NewElement != null) {
        // Configure the control and subscribe to event handlers
    }
}
Listing 1-4 Boilerplate for Any Custom Renderer
```

通常，你可能只对`Control`属性不为`null`的情况感兴趣。也就是说，当平台控件被创建时，你可以施展你的自定义魔法。

要使这一切生效，还缺少一段非常重要的代码。我们必须将此渲染器注册为`MyEntry`控件的渲染器。这是通过命名空间级别的一个属性来完成的。为了匹配我们的示例，代码应如清单 1-5 所示。

```
[assembly: ExportRenderer (typeof(MyEntry), typeof(MyEntryRenderer))]
namespace CustomRenderer.iOS {
    public class MyEntryRenderer : EntryRenderer {
        // Code from Listing 1-3
    }
}
Listing 1-5 Register the Custom Renderer with the Runtime
```

重要的行在顶部。通过`ExportRenderer`属性，我们进行注册，告知 Xamarin 当需要渲染`MyEntry`类型的视图时，我们希望使用这种类型的渲染器。它接受两个参数——我们要渲染的控件类型以及我们要为其使用的渲染器类型。如果未能添加此属性，将导致默认渲染器接管，你的渲染器将完全不起作用。

当我们现在运行这段代码时，iOS 上的输入框将具有背景颜色。

目前，我们还没有为其他平台创建自定义渲染器。由于`MyEntry`继承自`Entry`，Xamarin 将使用默认的`EntryRenderer`在其他平台上渲染此控件。因此，不会有自定义背景或其他任何效果——原生控件将像标准`Entry`一样被渲染。

如果我们还想在 Android 上为这个控件设置背景颜色，我们需要在 Android 项目中创建一个自定义渲染器。清单 1-6 展示了我们需要在 Android 上实现的代码，以便为`MyEntry`对象设置红色背景。

```
[assembly: ExportRenderer(typeof(MyEntry), typeof(MyEntryRenderer))]
namespace CustomRenderer.Android {
    public class MyEntryRenderer : EntryRenderer {
        public MyEntryRenderer(Context context) : base(context) { }
        protected override void OnElementChanged(ElementChangedEventArgs e) {
            base.OnElementChanged(e);
            if (Control != null) {
                Control.SetBackgroundColor (global::Android.Graphics.Color.Red);
            }
        }
    }
}
Listing 1-6 Implementation of the Custom Renderer on Android
```

你可以看到概念基本相同。只有设置 Android 控件背景颜色的代码不同。正如我们之前所学，`Control`属性包含对原生控件的引用，在本例中是`EditText`类型。由于渲染器是在特定于平台的项目中实现的，我们可以直接访问原生 API 并在 Android 原生`EditText`上设置背景。这实际上就是 Xamarin.Forms 的工作方式——在这些渲染器内部（无论是你编写的还是 Xamarin 团队编写的），从 Forms 控件到其原生对应物的转换发生了。

图 1-3 展示了所有组件如何排列的示意图。

![A469504_1_En_1_Fig3_HTML.jpg](img/A469504_1_En_1_Fig3_HTML.jpg)

Figure 1-3  The situation after implementing a custom renderer on each platform

虽然 UWP 在图 1-3 中有所描绘，但我们不会在代码中向你展示这个示例。它与你之前看到的 Android 和 iOS 的其他示例基本相同。

提示

有关如何创建自定义渲染器的更多信息，请查看文档：[`https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/custom-renderer/`](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/custom-renderer/)。

## 效果

效果与自定义渲染器有些关联。使用效果，你不需要子类化整个渲染器，而是可以编写足够的代码来对控件进行一些自定义。

### 效果与自定义渲染器的对比

当然，问题就来了：什么时候使用效果，什么时候使用自定义渲染器？简短的回答是，这完全取决于你。然而，渲染器和效果之间有一些区别。虽然效果更容易重用，但自定义渲染器在你能实现的功能方面提供了更大的灵活性。

在官方文档中，可以找到以下关于何时选择效果而非自定义渲染器的列表：

*   当更改特定于平台的控件的属性即可达到预期结果时，建议使用效果。



## 自定义渲染器与效果

当需要重写平台特定控件的方法时，需要使用自定义渲染器。当需要替换实现 Xamarin.Forms 控件的平台特定控件时，也需要使用自定义渲染器。

所有关于效果的文档可以在[`https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/effects/introduction`](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/effects/introduction)找到。

### 实现效果

要创建我们自己的效果，需要创建`PlatformEffect`类的子类。每个平台都有自己的`PlatformEffect`类，并且具有三个重要属性：

- `Container`——保存对控件所添加到的父级的引用。
- `Control`——引用平台特定控件。
- `Element`——包含对 Xamarin.Forms 控件的引用。

这些属性没有类型化，将包含对高级对象的引用。您可以在每个平台上看到这些对象：

- iOS——`UIView`（适用于`Container`和`Control`）
- Android——`ViewGroup`（`Container`）或`View`（`Control`）
- UWP——`FrameworkElement`（适用于`Container`和`Control`）

`Container`和`Control`属性被实现为高级属性，以便它们可以应用于所有元素。您可以通过继承泛型`PlatformEffect<TContainer, TControl>`类来强类型化`Container`和`Control`属性。例如，在 iOS 上，如果您知道`Container`应该是`UIView`，而`Control`应该是`UILabel`，您可以这样声明效果：

```csharp
public class YourCustomEffect : PlatformEffect<UIView, UILabel>
```

因此，了解您正在为哪个控件创建效果非常重要，这样您就可以对其进行强类型化或自行转换为正确的类型。

除了这些属性之外，创建效果时还需要重写两个方法：

- `OnAttached`——当效果附加到 Forms 控件时调用此方法。在这里，您需要实现自定义样式、挂接事件等。您还需要考虑效果无法附加时的错误处理。
- `OnDetached`——基本上，这是附加方法的相反操作。您需要清理资源并取消挂接事件等。

`PlatformEffect`类还有一个可以重写的`OnElementPropertyChanged`方法。每当元素上的属性发生变化时，都会调用此方法。请注意，此方法可能会被多次调用。

为了实现效果，我们需要采取五个步骤：

1. 在平台项目中创建一个继承自`PlatformEffect`的新类。
2. 重写`OnAttached`方法以应用我们的新效果。
3. 重写`OnDetached`方法并实现代码以在效果之后进行清理（并非总是需要）。
4. 添加`ResolutionGroupName`属性作为此效果唯一标识符的一部分。可以将其视为类的命名空间。
5. 添加`ExportEffect`属性以向运行时注册效果，类似于注册自定义渲染器的方式。

如果我们想要实现与本章前面部分的自定义渲染器相同的结果，我们必须实现如清单 1-7 所示的效果。

```csharp
[assembly:ResolutionGroupName ("com.MyApp")]
[assembly:ExportEffect (typeof(BackgroundColorEffect), nameof(BackgroundColorEffect))]
namespace MyApp.iOS
{
    public class BackgroundColorEffect : PlatformEffect<UIView, UILabel>
    {
        protected override void OnAttached ()
        {
            try
            {
                Control.BackgroundColor = UIColor.FromRGB (42, 42, 42);
            }
            catch (Exception ex)
            {
                Console.WriteLine ("Cannot set property on attached control. Error: ", ex.Message);
            }
        }

        protected override void OnDetached ()
        {
            // No need to do anything in this example
        }
    }
}
```
*清单 1-7 实现设置背景颜色的效果*

这段代码向您展示了一个如何在 iOS 上实现此效果的示例。它显示了与自定义渲染器的一些相似之处。效果也需要在平台项目级别实现。此外，就像渲染器一样，您必须使用属性注册效果。在清单 1-7 的代码中，您可以看到它是通过命名空间声明上方的`ExportEffect`属性完成的。额外的`ResolutionGroupName`属性是必需的，以便能够唯一标识项目中的效果。`ResolutionGroupName`与类名一起将构成完全限定名称。我们稍后会看到这一点。此外，您只需为每个项目设置一次`ResolutionGroupName`。它将延续到项目中定义的所有其他效果。

为了完整性，我们在 Android 上实现相同的效果。您可以在清单 1-8 中看到它。

```csharp
[assembly:ResolutionGroupName ("com.MyApp")]
[assembly:ExportEffect (typeof(FocusEffect), "FocusEffect")]
namespace MyApp.Droid
{
    public class BackgroundColorEffect: PlatformEffect<ViewGroup, View>
    {
        protected override void OnAttached ()
        {
            try
            {
                Control.SetBackgroundColor (Android.Graphics.Color.Red);
            }
            catch (Exception ex)
            {
                Console.WriteLine ("Cannot set property on attached control. Error: ", ex.Message);
            }
        }

        protected override void OnDetached ()
        {
        }
    }
}
```
*清单 1-8 在 Android 上实现 BackgroundEffect*

您可以看到代码的要点是相同的，但在这里您也可以像使用渲染器一样使用平台特定的 API。这是因为我们在平台代码中实现效果。

### 使用效果

使用效果比使用自定义渲染器要困难一些。最大的区别在于，您必须记住每个控件都有自己的效果实例，而自定义渲染器将用于所有经过的控件。这也意味着您不需要创建自己的控件继承；您只需将效果附加到常规控件的一个实例即可。

为了能够在 XAML 中使用效果，您需要在共享库中创建`RoutingEffect`类的子类。该类本身除了指向平台上的正确实现之外，并没有做太多事情。清单 1-9 显示了我们的示例`BackgroundColorEffect`的`RoutingEffect`。

```csharp
public class BackgroundColorEffect : RoutingEffect
{
    public BackgroundColorEffect () : base ("com.MyApp.BackgroundColorEffect")
    {
    }
}
```
*清单 1-9 共享代码中的 RoutingEffect，以便在 XAML 中使用我们的效果*

请注意，我们共享代码中的效果与平台项目中的效果名称完全相同。虽然这不是绝对必要的，但它有助于轻松识别它们。效果的实际标识发生在这行代码中：

```csharp
public BackgroundColorEffect () : base ("com.MyApp.BackgroundColorEffect")
```

在基类调用中，您必须指定`ResolutionGroupName`的值和类名的组合。Xamarin.Forms 将据此知道要路由到哪个效果。

有了这个，我们现在准备好在 XAML 中使用效果。这如清单 1-10 所示。

```xml
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:MyApp;assembly=MyApp"
             x:Class="MyApp.MainPage">
    <StackLayout>
        <Label Text="Hello, World!"
               VerticalOptions="CenterAndExpand"
               HorizontalOptions="CenterAndExpand">
            <Label.Effects>
                <local:BackgroundColorEffect />
            </Label.Effects>
        </Label>
    </StackLayout>
</ContentPage>
```
*清单 1-10 在 XAML 中使用效果*

我们的示例效果非常简单。它只是在附加时更改背景颜色。之前，我告诉过您效果更适合可重用性。我们可以轻松地用接受颜色的属性扩展我们的效果，然后我们就可以将该颜色应用为背景颜色。因为每个控件都有自己的效果实例，我们也可以为每个控件指定不同的颜色。



为了实现这一点，我们可以在共享代码中的`RoutingEffect`上添加一个属性。在清单 1-11 中，您会看到与清单 1-9 相同的效果，但现在我们添加了一个额外的属性，用于接收`Xamarin.Forms.Color`。

```csharp
public class BackgroundColorEffect : RoutingEffect
{
    public Color BackgroundColor { get; set; }
    public BackgroundColorEffect() : base("com.MyApp.BackgroundColorEffect") { }
}
```
*清单 1-11 为效果添加颜色，以便设置不同的颜色*

在平台的实现中，您现在可以访问此属性。您需要做的一件事是将`Xamarin.Forms.Color`转换为该平台上的等效颜色。在清单 1-12 中，您会看到在 iOS 上的实现。这与我们在清单 1-7 中看到的实现基本相同，但现在使用了我们的`BackgroundColor`属性。

```csharp
[assembly: ResolutionGroupName("com.MyApp")]
[assembly: ExportEffect(typeof(BackgroundColorEffect), nameof(BackgroundColorEffect))]
namespace MyApp.iOS
{
    public class BackgroundColorEffect : PlatformEffect
    {
        protected override void OnAttached()
        {
            try
            {
                var effect = (BackgroundColorEffect)Element.Effects.FirstOrDefault(e => e is BackgroundColorEffect);
                if (effect != null)
                {
                    Control.BackgroundColor = effect.BackgroundColor.ToUIColor();
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine("Cannot set property on attached control. Error: ", ex.Message);
            }
        }

        protected override void OnDetached()
        {
            // 在此示例中无需执行任何操作
        }
    }
}
```
*清单 1-12 具有动态颜色的效果*

在这段代码中，您可以看到在赋值`effect`变量时发生了一些有趣的事情。一个控件可以有多个效果，因此我们需要找到正确的效果，将其强制转换，并提取背景颜色的值。完成此操作后，我们可以像之前一样分配此颜色。幸运的是，Xamarin 团队已经为我们提供了辅助扩展方法，用于将 Forms 颜色转换为平台颜色。为简洁起见，我将跳过 Android 对应的部分。从`RoutingEffect`中提取颜色的过程是相同的，只是颜色的转换将通过另一个扩展方法（`ToAndroid()`）进行。

要指定颜色，只需为其赋值即可。基于清单 1-10 中的代码，我们现在可以像这样更改 XAML 中的效果行：

```xml
<Entry Text="Welcome to Xamarin Forms!">
    <Entry.Effects>
        <local:BackgroundColorEffect BackgroundColor="Red" />
    </Entry.Effects>
</Entry>
```

在代码中，您现在也可以轻松地设置此属性。您可以在清单 1-13 的代码示例中看到这一点。

在代码中创建控件时使用效果要容易得多。它不需要您单独放置一个`RoutingEffect`。这是因为我们可以直接通过唯一标识符解析效果。在清单 1-13 中，您可以看到从 XAML 代码中创建的相同`Entry`正在代码中创建。

```csharp
public MainPage()
{
    var entry = new Entry
    {
        Text = "Welcome to Xamarin Forms!"
    };

    // 通过自行解析来添加效果...
    entry.Effects.Add(Effect.Resolve("com.MyApp.BackgroundColorEffect"));

    // ... 或者使用 RoutingEffect
    var effect = new BackgroundColorEffect();
    effect.BackgroundColor = Xamarin.Forms.Color.Red;
    entry.Effects.Add(effect);
}
```
*清单 1-13 从代码创建控件时使用效果*

至此，关于在 Xamarin.Forms 中创建和使用效果的介绍就结束了。

## MessagingCenter

Xamarin.Forms 的核心功能之一是`MessagingCenter`。虽然我建议将其作为最后的手段使用，但它确实有其用途。`MessagingCenter`帮助您保持代码的解耦。有时您会发现自己需要创建某些代码之间的引用，但这样做会损害可重用性、可维护性以及可能许多其他“-性”。

### MessagingCenter 的工作原理

为了克服这些情况，您可以使用`MessagingCenter`。`MessagingCenter`是一个简单的消息传递服务，允许您订阅特定消息。发送方和接收方除了一个简单的消息契约外，不需要相互了解。正如我所提到的，这也不是理想的做法，因为您的代码会变得可读性较差。

要实现`MessagingCenter`，您基本上需要做两件事：

*   **订阅**：在您希望基于接收到的消息执行逻辑的代码点，您需要订阅该消息。
*   **发送**：每当您需要触发逻辑时，您需要发送一条消息。任何订阅者都会收到该消息并相应地采取行动。发送消息时，您完全不知道订阅者的数量。这个数量可能为零。

要访问该服务，您可以调用一个名为`MessagingCenter`的静态类，它基本上有三个自描述的方法：`Subscribe`、`Unsubscribe`和`Send`。

### 使用 MessagingCenter

使用该服务非常简单。从您希望基于触发器执行逻辑的代码中的某个点，订阅一条消息，如清单 1-14 所示。

```csharp
MessagingCenter.Subscribe(this, "YourMessageName", (sender) =>
{
    // 每当收到 "YourMessageName" 消息时执行某些操作
    Console.WriteLine("YourMessageName was received!");
});
```
*清单 1-14 订阅一个简单的字符串消息*

当我们想要触发订阅内部的逻辑时，我们可以从代码中的其他地方发送此消息，如清单 1-15 所示。

```csharp
MessagingCenter.Send(this, "YourMessageName");
```
*清单 1-15 通过 MessagingCenter 发送消息*

此示例中的关键点是`"YourMessageName"`字符串。它将两者绑定在一起，并充当契约。如果您只想将此机制作为某种事件来使用，这将非常有用。

但是，您可能希望随消息发送一些额外的数据。可以将它们视为您的事件参数。这也是可行的。请查看清单 1-16，其中我们看到了一个更详细的示例。

```csharp
MessagingCenter.Subscribe(this, "YourMessageName", (sender, arg) =>
{
    // ... 您的逻辑代码
});
```
*清单 1-16 接收带参数的消息*

使用这段代码，我们再次订阅了名为`"YourMessageName"`的消息，但请注意我们在`Subscribe`之后的尖括号内也声明了一个`string`类型。这表明我们期望一个参数随消息一起传递。在处理程序中，您会注意到我添加了另一个参数`args`。因为我们指示这必须是`string`类型，所以它是强类型的。

当我们想要发送一条由此订阅者接收的消息时，我们也需要稍微不同地执行此操作。请查看清单 1-17 中的代码。

```csharp
MessagingCenter.Send(this, "YourMessageName", "Your parameter value");
```
*清单 1-17 发送带参数的消息*

您会注意到在这段代码中，我们也在尖括号之间添加了第二个类型。此外，在指定消息名称之后，我们现在还需要添加参数的值。在本例中，类型为`string`。

> **注意**：即使消息名称可以相同，`Send`和`Subscribe`调用的完整签名也必须匹配。例如，清单 1-14 中的`Subscribe`不会被清单 1-17 中的`Send`调用，反之亦然。

如果出于某种原因，您想停止监听消息，可以手动取消订阅。这是通过调用`Unsubscribe`方法完成的。就像`Send`和`Subscribe`消息一样，您需要匹配确切的签名。



```markdown
示例可见于清单 1-18。

```
MessagingCenter.Unsubscribe (this, "YourMessageName");
清单 1-18 取消订阅消息（如清单 1-16 所示）
```

Xamarin.Forms 包含的 `MessagingCenter` 可以轻松地在需要时减少代码中的耦合。如前所述，我将其作为最后的手段；通常有其他方法可以实现所需功能。虽然发送消息非常强大，但过度使用会严重影响代码的可读性。

一个实际案例是当您需要在应用的多个部分更新值时。您可以从多个位置订阅消息，从而在收到消息时在多个位置执行代码。另一个用例是，当某些后台进程完成时，它可以发送消息，然后您可以在 UI 中通知用户。

如果您想了解更多关于 `MessagingCenter` 的信息，请查看官方文档：[`https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/messaging-center`](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/messaging-center)。

## `DependencyService`

虽然 Xamarin.Forms 旨在帮助您避免为不同平台编写不同代码，但其实现的功能存在局限性。每个平台都有其独有的特性，无法在其他平台上利用。此外，Xamarin 团队已经实现了许多基本功能，但并非所有功能都已涵盖。

为了让开发者能够以共享方式编写原生代码，Xamarin.Forms 引入了 `DependencyService`。该组件本质上是一个依赖项解析器。要通过 `DependencyService` 实现平台特定代码，您基本上需要执行四个步骤：

1.  **创建接口**——在共享代码层，您需要定义一个接口，作为每个实现的约定。
2.  **实现**——为您支持的每个平台实现该接口。您必须为每个目标平台实现它。
3.  **注册实现**——与自定义渲染器和效果类似，您需要向运行时注册此实现。
4.  **调用 `DependencyService`**——从您的共享代码中使用新功能。

> **注意**：除了接口，您也可以使用抽象类。虽然接口在大多数情况下应该足够，但抽象类确实有其用途。例如，如果只有一个方法需要平台特定的实现，您可以通过抽象类实现它，并仅将该方法标记为抽象。然后，您可以继承抽象类，并根据需要仅实现抽象方法。在本节中，我们坚持使用接口，但请记住，您可以用抽象类替代它。

图 1-4 展示了所有元素如何协同工作。

![A469504_1_En_1_Fig4_HTML.jpg](img/A469504_1_En_1_Fig4_HTML.jpg)

**图 1-4** `DependencyService` 工作原理的示意图

### 使用 `DependencyService`

现在我们将研究如何在代码中实现这一点。正如我们刚刚学到的，一个好的起点是创建一个接口。在清单 1-19 中，您可以看到一个接口定义，我们将用它来实现文本转语音功能。

文本转语音是所有平台都支持的功能，但 Xamarin.Forms 并未将其作为抽象实现。通过 `DependencyService`，我们将自行实现。

```
public interface ITextToSpeech
{
    void Speak (string text);
}
清单 1-19 文本转语音的接口定义
```

此接口应在共享项目中定义。实现将放在特定于平台的平台中。

让我们看看 iOS 的实现。完整代码见清单 1-20。

```
[assembly: Dependency (typeof (TextToSpeech_iOS))]
namespace SolutionsSampleApp.iOS
{
    public class TextToSpeech_iOS : ITextToSpeech
    {
        public void Speak (string text)
        {
            var speechSynthesizer = new AVSpeechSynthesizer ();
            var speechUtterance = new AVSpeechUtterance (text)
            {
                Rate = AVSpeechUtterance.MaximumSpeechRate/4,
                Voice = AVSpeechSynthesisVoice.FromLanguage ("en-US"),
                Volume = 0.5f,
                PitchMultiplier = 1.0f
            };
            speechSynthesizer.SpeakUtterance (speechUtterance);
        }
    }
}
清单 1-20 文本转语音功能的 iOS 实现
```

请注意，该实现有一个属性用于向运行时注册，即 `Xamarin.Forms.DependencyAttribute`。.NET 中也有另一个 `Dependency` 属性，因此请确保选择正确的属性。此属性有一个必需的参数，该参数接受一个类型。这应该是此类平台特定实现的类型。您只需指定平台特定的类，因为它总是实现接口或继承自抽象类，当您需要解析它时，可以推断出该类。

实际的代码目前并不重要，这里需要提及的是，您应该看到一些 iOS 特定的类型，表明我们正在处理一个特定于平台的项目。

为简洁起见，我将跳过其他平台的实际实现。它们看起来非常相似，唯一不同的是 `Speak` 方法的实现。

> **注意**：在 UWP 上使用通用 Windows 平台 .NET Native 编译时，注册需要以不同方式进行。在 `App.xaml.cs` 文件中，您需要通过单独的代码行在 `DependencyService` 中注册每个类，而不是通过属性。在我们的示例中，它看起来像这样：
>
> `Xamarin.Forms.Forms.Init(e, assembliesToInclude);`
> `// 注册您的 DependencyService`
> `Xamarin.Forms.DependencyService.Register<TextToSpeechImplementation>();`

最后一步是调用 `DependencyService` 并执行我们刚刚实现的功能。当然，这是通过我们的共享代码完成的。Xamarin.Forms 包含一个名为 `DependencyService` 的静态类，可用于定位我们的文本转语音平台特定实现。

要让我们的应用说话，我们可以简单地这样做：

```
DependencyService.Get<ITextToSpeech>().Speak("Hello from Xamarin.Forms");
```

此调用将定位正确的实现并调用其上的 `Speak` 方法。如果找不到实现，`Get<T>` 方法将返回 `null`，因此您可能还需要实现对此的检查。

> **注意**：您需要为您想要支持的每个平台实现平台特定的代码。如果由于某种原因，您只应为一个平台实现它，您可以将其包装在检查中，以查看应用正在哪个平台上运行。
>
> 这将看起来像：
>
> `if (Device.RuntimePlatform == Device.iOS)`
> `DependencyService.Get<ITextToSpeech>().Speak("Hello from Xamarin.Forms");`
>
> 这将导致代码仅在 iOS 上执行。

### `DependencyFetchTarget`

在通过 `DependencyService` 检索类的实现时，您可以选择获取全局副本或新实例。这里的全局副本意味着单例实例。您可以通过向 `Get` 方法提供一个额外的 `DependencyFetchTarget` 枚举类型的参数来实现。`Get` 方法有一个默认参数值，默认为 `DependencyFetchTarget.GlobalInstance`。因此，默认情况下，在 `DependencyService` 中注册的类将作为单例检索。

通过指定 `DependencyFetchTarget.NewInstance` 作为值，您将检索该类的新实例。

有关 `DependencyService` 的更多信息，请参阅完整文档：[`https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/dependency-service`](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/dependency-service)。
```


`/en-us/xamarin/xamarin-forms/app-fundamentals/dependency-service/introduction`](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/dependency-service/introduction) .

## 行为

借助行为，您无需创建子类即可丰富用户控件的功能。当您只想添加或修改一小部分功能时，这会非常有用。您无需为目标控件创建子类，只需编写一个行为并将其附加到该控件上即可。在 Xamarin.Forms 中，有两种类型的行为：

- Xamarin.Forms 行为
- 附加行为

两者功能基本相同，但实现方式不同。此外，两者都可以设置为可重用，甚至可以在不同的应用程序中重用。

一个常用的行为示例是用于命令。有许多控件会公开事件。通过事件，您可以对用户在控件上触发的某些操作做出响应。例如，按钮的点击事件，以及选择器中选中某个项时触发的后备事件。事件的缺点在于它们总是在页面的代码隐藏文件中使用。如果您想使用像 MVVM 这样的架构模式（这在 Xamarin.Forms 应用中非常常见），通常需要避免使用事件。要将事件转换为命令，您可以使用行为。请注意，市面上有多种插件可以实现此功能。除非您有特殊需求，否则我建议使用一个能为您完成繁重工作的插件。不过，为了了解其内部原理，了解一下它是如何工作的也不错。您可以查看 Xamarin 提供的这个示例仓库中的特定事件到命令的行为：[`https://github.com/xamarin/xamarin-forms-samples/tree/master/Behaviors/EventToCommandBehavior`](https://github.com/xamarin/xamarin-forms-samples/tree/master/Behaviors/EventToCommandBehavior) 。

如果您更愿意像我提到的那样使用插件，可以查看 Xamarin.Forms Community Toolkit 插件。您可以在其项目页面找到所有信息：[`https://github.com/xamarin/XamarinCommunityToolkit`](https://github.com/xamarin/XamarinCommunityToolkit) 。

行为的其他示例包括输入验证、限制输入长度、限制字符使用或控制动画。

通过一个简单的示例，我将向您展示如何实现一个 Xamarin.Forms 行为和一个附加行为。

## Xamarin.Forms 行为

实现 Xamarin.Forms 行为需要继承 `Behavior` 类。它可以通过继承 `Behavior<T>` 类来实现强类型化，其中 `T` 是您希望行为应用到的控件类型。

Xamarin.Forms 行为的生命周期与我们之前看到的 `Effect` 非常相似。对于行为，我们需要重写 `OnAttachedTo` 和 `OnDetachingFrom` 事件来实例化和销毁我们的行为。行为的基础代码如清单 1-21 所示。

```
public class CustomBehavior : Behavior {
    protected override void OnAttachedTo (View bindable) {
        base.OnAttachedTo (bindable);
        // 执行设置
    }
    protected override void OnDetachingFrom (View bindable) {
        base.OnDetachingFrom (bindable);
        // 执行清理
    }
    // 行为实现
}
清单 1-21 Xamarin.Forms 行为的基础代码
```

为了保持示例简单，让我们看看如何使用 Xamarin.Forms 行为创建一个只接受数值的 `Entry`。为此，我们挂接到 Entry 的 `TextChanged` 事件。当此事件触发时，我们评估新值是否为数值，如果不是，我们将使 Entry 中的文本颜色变为红色。实现代码见清单 1-22。

```
public class NumericValidationBehavior : Behavior {
    protected override void OnAttachedTo(Entry entry) {
        entry.TextChanged += OnEntryTextChanged;
        base.OnAttachedTo(entry);
    }
    protected override void OnDetachingFrom(Entry entry) {
        entry.TextChanged -= OnEntryTextChanged;
        base.OnDetachingFrom(entry);
    }
    private void OnEntryTextChanged(object sender, TextChangedEventArgs args) {
        bool isValid = double.TryParse (args.NewTextValue, out double result);
        ((Entry)sender).TextColor = isValid ? Color.Default : Color.Red;
    }
}
清单 1-22 使用 Xamarin.Forms 行为实现数值验证
```

要将此行为附加到实际的 `Entry`，我们只需将其添加到该 Entry 的 `Behaviors` 属性中。在清单 1-23 中，您可以看到如何通过 XAML 和代码两种方式实现。

```
var entry = new Entry { Placeholder = "输入一个数字" };
entry.Behaviors.Add (new NumericValidationBehavior ());
清单 1-23 向控件添加行为
```

请注意，当您编写强类型行为时，只能将其附加到特定类型的控件。否则将导致运行时异常。

您可以通过将此行为应用于多个 Entry 来重用，甚至可以通过默认附加此行为来创建 Entry 控件的自定义继承。通过为更高级别的控件实现行为或不使用强类型化，您可以使其适用于共享某个属性或事件的各种控件。

**提示**  
由于许多行为都专注于相当常见的概念，社区中的一群人已将其中许多行为收集到一个方便的 NuGet 包中。他们以 Xamarin Community Toolkit 的名义将该项目托管在 GitHub 上：[`https://github.com/xamarin/XamarinCommunityToolkit`](https://github.com/xamarin/XamarinCommunityToolkit) 。它包含了用于验证和命令的行为（以及效果、动画和转换器）。

## 附加行为

所谓的附加行为是包含一个或多个可附加到控件的属性的静态类。附加属性是可绑定属性的一种特殊实现。因此，最好先解释一下可绑定属性。可绑定属性是您可以绑定到的属性。这意味着它没有硬编码的值，而是将其绑定到代码隐藏文件或视图模型中的属性。这样，您就可以更新控件，而无需实际引用控件本身。您只需要更新视图模型上的属性。Xamarin 绑定引擎将更新控件上 `BindableProperty` 的值，该控件绑定到视图模型上的属性。根据绑定模式，这也可以反向工作。第 3 章有更多关于数据绑定的内容。

既然我们知道了什么是可绑定属性，让我们回到附加属性。基本上，这些属性在一个（静态）类中定义，并附加到另一个类（即控件）上。

这听起来可能有点抽象，但如果您使用过 `Grid`，您至少已经知道两个附加属性。在放入网格的所有控件上，都可以指定 `Grid.Row` 和 `Grid.Column` 属性。Xamarin 团队本可以选择为每个可以放入网格的控件添加 `Row` 和 `Column` 属性。当然，这远非理想，因为大多数时候它们可能不在网格中，您就会得到一些无用的属性。相反，Xamarin 的人员所做的是将附加属性添加到 `BindableObject` 类。然后，`Grid` 可以读取其每个子元素的这些附加属性的值，并决定如何以及在哪里显示它们。

那么，为什么不将其作为 `BindableObject` 上的“常规”可绑定属性呢？



