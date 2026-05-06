# 创建可重用控件

作为使用 Xamarin.Forms 的开发人员，我们的主要目标之一是优化应用中的代码共享量，同时减少代码重复。在创建用户界面时，很容易在不经意间产生重复代码。将这些重复代码抽象为可重用控件，是迈向创建更易于维护的应用程序的第一步。

## 介绍一个简单的用例

为了解释创建可重用控件的概念，我们将创建一个用于输入数据的表单。通常，你可以使用 `TableView` 之类的控件来完成此任务，但如果必须实现自定义 UI 设计，创建自己的表单可能是更简单的解决方案。然而，我们希望所有输入字段的外观和感觉都保持一致，并且理想情况下，我们只想对这个控件进行一次修改。这就是自定义控件发挥作用的地方。让我们看看如何在 XAML 中创建一个简单的表单。

```
清单 2-34 不使用自定义控件的简单 XAML 表单
```

如清单 2-34 中的示例所示，我们在这段代码中大量重复了相同的内容。对于每个输入控件，我们都重复了相同的基本结构：在输入字段上方使用一个标签来指示字段名称，以及一个必填指示符星号（某些字段省略了该星号）。这个页面可以按预期工作，但远非最优。

## 创建自定义控件

要将我们的示例抽象为自定义控件，我们需要向项目添加一个 `ContentView`，这是创建新文件时的选项之一。这为我们提供了 XAML 和代码文件来操作。要添加自定义控件的 UI，我们可以简单地将之前示例的一部分粘贴到用户控件中。清单 2-35 对此进行了说明，其中展示了自定义控件的 XAML 文件。

```
清单 2-35 自定义表单输入控件的 XAML 文件
```

如示例所示，我们现在已经将用户界面中重复部分的外观和感觉抽象化了。但是，我们的控件现在只能与 `Username` 字段一起使用，这并没有使控件具有很好的可重用性。我们可以通过创建一些可绑定属性来解决这个问题。为了支持这一点，我们已经为自定义控件中所有在完成后将是动态的部分添加了 `x:Name` 属性。

## 创建可绑定属性

可绑定属性是由 `BindableProperty` 类型支持（而不是通常情况下的字段）的属性。这些类型的属性允许我们将值数据绑定到它们，从而允许我们用数据填充自定义控件。现有 Xamarin.Forms 控件（如 `Label`）上的 `Text` 等属性也是使用可绑定属性实现的。要创建可绑定属性，我们需要做两件事：

1. 创建一个 `BindableProperty` 的实例。
2. 为 `BindableProperty` 实例定义访问器。

需要考虑的一点是，所有 `BindableProperty` 实例都必须在 UI 线程上创建。只有在该线程上运行的代码才能获取或设置可绑定属性的值。你可以通过使用 `Device.BeginInvokeOnMainThread` 封送到 UI 线程，从而从其他线程访问它们。

让我们从为清单 2-35 所示示例中的输入字段标题创建一个可绑定属性开始。



由于所有属性都设置了`x:Name`属性，我们可以在自定义控件的代码隐藏中访问这些控件，这正是我们设置数据绑定的方式。

```csharp
public static readonly BindableProperty TitleProperty = BindableProperty.Create(nameof(Title), typeof(string), typeof(FormsEntry), default(string), Xamarin.Forms.BindingMode.OneWay);
public string Title
{
    get { return (string)GetValue(TitleProperty); }
    set { SetValue(TitleProperty, value); }
}
```

*清单 2-36 向自定义控件添加可绑定属性*

清单 2-36 中的示例展示了我们添加到自定义控件代码隐藏中的可绑定属性。让我们分解一下我们添加的内容：

- 我们使用静态的`Create`工厂方法来实例化一个`BindableProperty`。
- 我们提供的第一个参数是我们想要使其可绑定的属性名称，在本例中是`Title`属性。使用`nameof`方法，我们避免了使用魔术字符串来引用此属性。
- 第二个参数是我们想要绑定的属性的类型。使用`typeof`方法，我们可以获取`string`类型。
- 第三个参数是我们`bindable`属性的声明类型。在本例中，它是`FormsEntry`。
- 第四个参数是我们希望属性拥有的默认值。我们想使用`string`类型的默认值。
- 第五个参数是我们的属性应具有的绑定模式。在本例中，我们希望绑定是单向的，从绑定上下文到控件。关于不同绑定模式的更多信息将在第 3 章中解释。
- 一个`Title`属性，用于获取和设置可绑定属性的值。根据我们指定的绑定模式，当我们设置此属性时，它可以更改绑定上下文上的数据绑定属性。

现在我们有了一个可绑定属性，我们需要在`Title`属性更改时设置`Label`的`Text`属性。为此，我们可以重写`OnPropertyChanged`事件并处理`Title`属性被设置的情况。

```csharp
protected override void OnPropertyChanged(string propertyName = null)
{
    base.OnPropertyChanged(propertyName);
    if (propertyName == TitleProperty.PropertyName)
    {
        titleField.Text = Title;
    }
}
```

*清单 2-37 当可绑定属性更改时设置标签的文本属性*

清单 2-37 中的代码展示了如何在可绑定属性更改时设置控件上的属性。在此示例中，如果`titleField.Text`属性是已更改的属性，我们将其设置为`Title`属性。我们的示例还包含一个`Entry`字段和一个必填字段指示器，我们可以以类似的方式将它们更改为可绑定属性。清单 2-38 中的代码展示了添加这些附加属性后生成的自定义控件。

```csharp
public partial class FormsEntry : ContentView
{
    public static readonly BindableProperty TitleProperty = BindableProperty.Create(nameof(Title), typeof(string), typeof(FormsEntry), default(string), BindingMode.OneWay);
    public string Title
    {
        get { return (string)GetValue(TitleProperty); }
        set { SetValue(TitleProperty, value); }
    }

    public static readonly BindableProperty TextProperty = BindableProperty.Create(nameof(Text), typeof(string), typeof(FormsEntry), default(string), BindingMode.TwoWay);
    public string Text
    {
        get { return (string)GetValue(TextProperty); }
        set { SetValue(TextProperty, value); }
    }

    public static readonly BindableProperty IsRequiredProperty = BindableProperty.Create(nameof(IsRequired), typeof(bool), typeof(FormsEntry), default(bool), BindingMode.OneWay);
    public bool IsRequired
    {
        get { return (bool)GetValue(IsRequiredProperty); }
        set { SetValue(IsRequiredProperty, value); }
    }

    public bool IsValid => !IsRequired || (IsRequired && !string.IsNullOrEmpty(Text));

    public FormEntry()
    {
        InitializeComponent();
        titleField.Text = Title;
        entryField.Text = Text;
        required.IsVisible = IsRequired;
        entryField.TextChanged += OnTextChanged;
    }

    private void OnTextChanged(object sender, TextChangedEventArgs e)
    {
        Text = e.NewTextValue;
        OnPropertyChanged(nameof(IsValid));
    }

    protected override void OnPropertyChanged(string propertyName = null)
    {
        base.OnPropertyChanged(propertyName);
        if (propertyName == TitleProperty.PropertyName)
        {
            titleField.Text = Title;
        }
        else if (propertyName == TextProperty.PropertyName)
        {
            entryField.Text = Text;
        }
        else if (propertyName == IsRequiredProperty.PropertyName)
        {
            required.IsVisible = IsRequired;
        }
    }
}
```

*清单 2-38 带有可绑定属性的完整自定义控件*

为了完成我们的自定义控件，我们添加了一些内容：

- 为`Text`和`IsRequired`属性添加了可绑定属性。`Text`属性的绑定模式为`TwoWay`，因为我们希望在`Entry`字段中显示该值并且能够编辑它。
- 一个`TextChanged`事件，通过设置`Text`属性来处理`Entry`值的更改。
- 将两个属性添加到`OnPropertyChanged`方法中，以相应地设置我们的控件值。通过使用`IsVisible`属性，我们可以显示和隐藏红色星号必填字段指示器。
- 一个`IsValid`布尔值，我们将在下一节中更详细地介绍。

## 使用自定义控件

要使用自定义控件，我们首先需要向要添加控件的 XAML 页面添加一个命名空间。这是通过在根 XAML 元素中引用我们的控件所在的命名空间来完成的。接下来，我们只需将自定义控件添加到页面并设置所有适当的值，从而得到清单 2-39 中所示的代码。

```xml
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:MyApp.Controls"
             x:Class="MyApp.MainPage">
    <StackLayout>
        <local:FormsEntry Title="Full Name" />
        <local:FormsEntry Title="Email" IsRequired="True" />
        <Button x:Name="saveButton" Text="Save" />
    </StackLayout>
</ContentPage>
```

*清单 2-39 使用我们的自定义控件创建简单的数据输入表单*

由于全名字段不是必填项，我们可以省略`IsRequired`属性，这意味着它将默认为其默认值`false`。通过构建这个自定义控件，我们显著改进了代码，因为表单现在有了更少的重复代码。将来对输入字段的更改只需在一个集中位置进行，这使得我们的应用程序更易于维护。

我们还添加了一个保存表单的按钮，它使用了`MultiTrigger`选项。不知道什么是`MultiTrigger`？真丢脸，我们在本章前面已经介绍过了！回去阅读相关内容，然后再回来，我们会等你...

读完了？很好！`MultiTrigger`检查每个`FormsEntry`的`IsValid`属性，以查看在字段为必填时是否提供了值。如果每个必填字段都已填写，触发器将启用“保存”按钮，并为其赋予令人满意的绿色背景颜色，以指示可以保存对象。

## 探索手势

在当今触摸屏手机的时代，许多导航模式都依赖于手势的使用。手势，例如捏合缩放和左右滑动浏览图像列表，在现代应用程序用户界面中很常见。Xamarin.Forms 包含一些内置手势，我们可以使用它们让应用程序响应和做出反应。这是通过一个称为手势识别器的概念来完成的。你可以将这些添加到任何可视元素，并允许该元素响应以下三种手势：

- 点击
- 捏合
- 平移

### 添加 TapGestureRecognizer

通过添加`TapGestureRecognizer`，我们可以通过点击使任何可视元素变得可点击。此手势识别器支持`Tapped`方法来挂接事件处理程序，以及`Command`来绑定到视图模型中可用的操作。



### 同时添加两者

同时添加两者并非常见场景。清单 2-40 中的示例仅出于演示目的展示了这两个选项。在使用 MVVM 模式时，`Command` 参数尤其有用。我们甚至可以提供一个 `CommandParameter`，为命令提供可在视图模型中使用的上下文信息。清单 2-40 展示了添加 `TapGestureRecognizer` 及其所有可能属性的示例。

```
清单 2-40 向图像添加 TapGestureRecognizer 使其可点击
```

`NumberOfTapsRequired` 属性定义了触发事件或命令所需的点击次数。这些点击必须快速连续发生，如果后续点击未在该时间范围内发生，点击计数器将重置为零。此属性的最大值为 2（仅适用于 Android），这意味着任何超过双击的操作都需要您编写自定义逻辑来处理点击次数。

### 添加 PinchGestureRecognizer

通过添加 `PinchGestureRecognizer`，我们可以让任何视觉元素响应捏合手势。此手势识别器公开了 `PinchUpdated` 事件，该事件在捏合手势执行时触发。清单 2-41 展示了如何向视觉元素添加捏合手势识别器。

```
清单 2-41 向图像添加 PinchGestureRecognizer 使其可被捏合
```

我们还需要处理 `PinchUpdated` 事件，以根据捏合手势执行操作。在清单 2-42 所示的示例中，我们使用一种非常基本的方法，根据当前捏合因子缩放图像。

```
double currentScale = 1f;
public void Handle_PinchUpdated(object sender, PinchGestureUpdatedEventArgs e)
{
    if (e.Status == GestureStatus.Running)
    {
        // 计算要应用的缩放因子。
        currentScale += (e.Scale - 1);
        currentScale = Math.Max(1, currentScale);
        // 设置图像的缩放比例。
        myImage.Scale = currentScale;
    }
}
清单 2-42 处理捏合手势以在页面上缩放图像
```

在此示例中，我们定义了一个名为 `currentScale` 的全局变量，用于保存图像的当前缩放因子。当捏合手势处于活动状态时，我们获取当前缩放比例，相应地调整 `currentScale` 变量，然后将其赋值给图像的 `Scale` 属性。为此，我们使用传递给此事件的参数对象，该对象包含一个 `Scale` 属性。该属性保存的值表示用户执行的捏合手势的缩放因子。

### 添加 PanGestureRecognizer

通过添加 `PanGestureRecognizer`，我们可以让任何视觉元素响应平移手势，这意味着我们可以在屏幕上拖动该元素以定位它。此手势识别器公开了 `PanUpdated` 事件，该事件在平移手势执行时触发。清单 2-43 展示了如何向视觉元素添加平移手势识别器。

```
清单 2-43 向图像添加 PanGestureRecognizer 使其可被平移
```

我们还需要处理 `PanUpdated` 事件，以根据平移手势执行操作。在清单 2-44 所示的示例中，我们使用一种非常基本的方法，根据当前的平移 X 和 Y 坐标移动图像。

```
double x, y;
public void Handle_PanUpdated(object sender, PanUpdatedEventArgs e)
{
    if (e.StatusType == GestureStatus.Running)
    {
        myImage.TranslationX = Math.Max(Math.Min(0, x + e.TotalX), -Math.Abs(myImage.Width - DeviceDisplay.ScreenMetrics.Width));
        myImage.TranslationY = Math.Max(Math.Min(0, y + e.TotalY), -Math.Abs(myImage.Height - DeviceDisplay.ScreenMetrics.Height));
    }
    else if (e.StatusType == GestureStatus.Completed)
    {
        x = Content.TranslationX;
        y = Content.TranslationY;
    }
}
清单 2-44 处理平移手势以在页面上移动图像
```

在此示例中，我们定义了两个名为 `x` 和 `y` 的全局变量，用于保存图像的当前坐标。当平移手势处于活动状态时，我们获取当前坐标，并根据设备的屏幕宽度和高度进行调整。为此，我们使用传递给此事件的参数对象，该对象包含表示用户执行的平移手势的 X 和 Y 坐标的属性。

设备宽度和高度属性通过 `Xamarin.Essentials` NuGet 包中的 API 获取，该包包含许多有用的辅助方法。当平移手势完成时，我们存储当前的 X 和 Y 坐标。

**注意：** 您可以在其 GitHub 页面 [`https://github.com/xamarin/essentials`](https://github.com/xamarin/essentials) 上找到有关 `Xamarin.Essentials` 包及其包含的所有跨平台 API 的更多信息。

## 总结

本章涵盖了使用 Xamarin.Forms 创建美观用户界面的大部分基础知识。我们解释了作为用户界面构建块的基本布局控件，以及如何通过嵌套它们来创建复杂布局。特别提到了 `FlexLayout`，它通过提供多种不同的布局选项，为设计应用程序增加了极大的灵活性。我们了解到，可以使用触发器根据绑定到用户界面的实际数据来更改用户界面。动画也会显著影响应用程序的外观和感觉，我们学习了如何使用内置动画或创建自己的动画。通过使用自定义字体，我们可以设计应用程序以满足潜在的品牌指南要求，而开箱即用的字体可能无法满足这些要求。最后，我们介绍了如何使用直观的手势来改善用户与应用程序的交互方式。

## 3. 处理数据

在开发移动应用程序时，不可避免地需要处理数据。无论是检索数据还是在屏幕上显示数据，数据都是每个应用程序正常运行所必需的。本章将介绍在向用户呈现数据时可用的一些不同选项。

我们将了解 Xamarin.Forms 中的一些数据绑定功能，这些功能允许我们在数据更改时收到通知。我们还将了解 Xamarin.Forms 中的基本控件之一：`ListView`。

通过使用数据模板，我们可以将应用程序中不同屏幕使用的单元格整合到单个可重用模板中，从而提高代码的可重用性。我们还将研究 `ListView` 的默认缓存行为，以提升应用程序的性能。

## 将数据呈现到屏幕上

大多数 Xamarin.Forms 应用程序将由一个或多个页面组成。这些页面包含各种表示应用程序内数据的视图。应用程序会跟踪分配给这些视图的所有值，并通过向用户显示相应的新值来处理这些值的变化。

然而，手动为视图的属性赋值可能是一项繁琐且容易出错的工作，更不用说每次数据更改时都要更新这些值了。使用 XAML 作为 UI 标记语言的技术（例如 WPF）一直从数据绑定的概念中受益匪浅。数据绑定是一种负责在 UI 层和数据源之间移动数据，同时确保它们保持同步的技术。对我们来说幸运的是，在创建 Xamarin.Forms 时，其 UI 标记语言在很大程度上基于现有的 XAML 规范，并集成了一个功能完备的数据绑定引擎。

## 数据绑定基础

在应用程序中显示数据的视图通常从底层数据源获取数据。当这些数据发生变化时，我们希望将这些变化反映到用户界面中。



反向情况也是如此：当用户更改某个值时，我们也希望该值在数据源中同步更新。这就是数据绑定的作用。本质上，数据绑定是一种在值发生变化时触发事件的机制。数据源和视图可以处理此事件，以确保数据成功从一端传输到另一端，从而在用户界面中显示正确的当前值。数据绑定可以在`XAML`文件中构建，也可以在代码中构建，但将其放在`XAML`文件中是更简单、更常见的选择。

### Xamarin.Forms 中的数据绑定

`Xamarin.Forms`中的数据绑定在两个对象的属性对之间建立链接。这两个对象分别称为目标和源。

- **目标**：是设置数据绑定的对象和属性，通常是用户界面中的`View`对象。但也可以是任何类型的对象，只要它继承自`BindableObject`，并且我们设置的属性是`BindableProperty`。
- **源**：是通常包含我们要绑定到`View`对象的值的对象和属性。这是我们在数据绑定中引用的对象，可以是任何类型。该属性可以是普通属性，也可以是`BindableProperty`。

图 3-1 展示了这一概念，旨在阐明目标对象和源对象之间的关系，以及绑定在它们之间所起的作用。

![A469504_1_En_3_Fig1_HTML.jpg](img/A469504_1_En_3_Fig1_HTML.jpg)

**图 3-1** 数据绑定概念的可视化

清单 3-1 中所示的代码片段展示了通常在`XAML`中设置数据绑定的方式。

```
Listing 3-1 An Example of a Data Binding As It’s Defined in XAML
```

那么，这是做什么的呢？我们做的第一件事是告诉`Label`从哪里获取数据。这是通过设置`BindingContext`来完成的。通过使用内置的`x:Reference`标记扩展，我们可以指向页面上其他位置的视图，在本例中是指向`Slider`控件。为此，我们需要设置`Slider`的`x:Name`属性，该属性将在页面上唯一标识它。现在，我们可以在`x:Reference`标记扩展中使用此名称来引用此控件。然后，我们使用`Binding`标记扩展来指定要绑定到标签的滑块属性。在本例中，我们选择`Value`属性。请注意，我们使用`Path=`前缀来指定此属性。在这种特定情况下，可以省略此部分，因为绑定的默认属性是其`Path`属性。但是，如果通过设置绑定的多个属性来创建更复杂的绑定，建议为了清晰起见添加前缀。

由于我们通过数据绑定在这些控件之间建立了连接，更改会立即从一个对象传播到另一个对象。这意味着当我们移动`Slider`时，它会立即更新`Label`控件的值。

在清单 3-1 所示的示例中，我们使用数据绑定将两个控件相互绑定。这就是所谓的**视图到视图绑定**。通常情况下，您可能希望绑定到某种业务对象的属性。为此，只需将`BindingContext`设置为业务对象的实例即可。

但是，什么是绑定上下文？每个可绑定对象都有一个绑定上下文。由于`View`对象继承自`BindableObject`，因此`Xamarin.Forms`中的每个视图都有一个绑定上下文。绑定上下文是对象绑定的源，因此通过设置它，我们指定了对象应从哪里获取其值。设置绑定上下文时，每个子对象也会收到相同的绑定上下文，这意味着我们不需要在每个控件上单独设置它。

清单 3-2 展示了一个在代码中设置整个页面的`BindingContext`的示例。

```
...
public partial class BindingContextSamplePage: ContentPage
{
    public MyObject Source { get; set; }
    public BindingContextSamplePage ()
    {
        InitializeComponent();
        Source = new MyObject(){ Value1 = "A" };
        this.BindingContext = Source;
    }
}
Listing 3-2 An Example of Setting the BindingContext to a Business Object from Code-Behind
```

因为我们设置了页面的`BindingContext`，所以现在可以在页面上的数据绑定中使用`Value1`。运行此示例时，您会立即看到我们在代码中设置的值（“A”）显示在文本框中。每当我们更改此值时，它也会立即在对象的属性中反映这些更改。使用`MVVM`框架时，许多此类样板代码会自动完成，并且适当的视图模型会自动设置为页面的`BindingContext`。

### 不同的绑定模式

如前所述，数据通常从源流向目标，但并非总是如此。它也可以反向流动，甚至可以双向流动。此行为通过设置数据绑定的`Mode`属性来控制。不同的可能绑定模式在`BindingMode`枚举中定义。

- `Default`：以下值之一，由属性的创建者定义。
- `TwoWay`：数据在源和目标之间双向流动。
- `OneWay`：数据从源流向目标。
- `OneWayToSource`：数据从目标流向源。
- `OneTime`：数据从源流向目标，但仅在`BindingContext`更改时发生。数据绑定仅执行一次，即在`BindingContext`初始设置时。这使得它非常适合绑定到不会更改的值的标签。更新`OneTime`绑定的唯一方法是再次设置`BindingContext`。此选项是在`Xamarin.Forms 3.0`中引入的。

大多数可绑定属性的默认绑定模式是`OneWay`。支持用户输入的属性，例如`Entry`控件上的`Text`属性，通常具有`TwoWay`的默认绑定模式。这就是为什么清单 3-2 中所示的示例可以双向工作，即使我们从未明确将绑定定义为`TwoWay`绑定。

### 覆盖默认绑定模式

有时属性上的默认绑定模式不适合您的需求。在这种情况下，您可以通过指定自己的绑定模式来覆盖默认绑定模式。为此，将`Binding`标记扩展的`Mode`属性设置为`BindingMode`枚举中的一种绑定模式。清单 3-3 中显示了一个如何更改默认绑定模式的示例。

```
Listing 3-3 An Example of Overriding the Default Binding Mode of a Data Binding
```

在此示例中，我们将`Entry`的数据绑定更改为`OneWay`绑定。当我们移动滑块时，我们会看到条目字段中显示的值发生变化。但是，当手动编辑条目字段中的值时，滑块的位置不会更新。这是因为绑定仅单向流动。

由于`Entry`控件的默认绑定模式是`TwoWay`，因此我们可以省略绑定上的`Mode`属性。如果这样做，当我们更改滑块时，我们会看到条目值发生变化，但我们也可以在条目字段中输入一个值，这将使滑块的值更新。

将此绑定设置为`OneWayToSource`将确保我们仅在移动滑块时看到条目中的更改。使用`OneTime`模式，我们会看到`Entry`控件获得一个默认值，但移动滑块和手动输入值都不会改变任何内容。这是因为该值仅设置一次，将其设置为默认值，之后永远不会再次设置。



### 通知应用程序数据已更改

到目前为止，我们已经讨论了数据绑定以及数据如何通过它们流动，但我们还没有真正触及应用程序如何知道数据实际上已经发生了变化。必须存在某种机制来告知应用程序某个属性已被更改，对吗？当使用 MVVM 架构模式时，通常的做法是在视图模型上实现一个名为 `INotifyPropertyChanged` 的接口。这能让数据绑定引擎知道某个值已发生变化。

实现了 `INotifyPropertyChanged` 接口的视图模型会在其某个属性发生变化时触发一个 `PropertyChanged` 事件。为了让绑定引擎知道是哪个属性发生了变化，属性名称会被传递到该事件中。Xamarin.Forms 中的数据绑定机制会为此 `PropertyChanged` 事件附加一个处理程序，以便在属性发生变化时得到通知，并用新值更新目标。清单 3-4 展示了 `INotifyPropertyChanged` 事件处理程序的基本实现。

```
public class MyViewModel : INotifyPropertyChanged
{
    string _myProperty;
    public event PropertyChangedEventHandler PropertyChanged;

    public string MyProperty
    {
        get { return _myProperty; }
        set
        {
            if (_myProperty != value)
            {
                _myProperty = value;
                OnPropertyChanged();
            }
        }
    }

    protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = "")
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
清单 3-4 INotifyPropertyChanged 接口的基本实现
```

如清单 3-4 中的示例所示，我们添加了一个在 `INotifyPropertyChanged` 接口中定义的名为 `PropertyChanged` 的事件。当我们的属性发生变化时，我们会触发该事件并传入发生变化的属性名称。然后，绑定引擎会为我们处理其余部分，并相应地更新目标。

大多数人会在一个基础视图模型类上实现 `INotifyPropertyChanged` 接口，其他所有视图模型都继承自该类。或者，大多数 MVVM 框架都提供了该接口的自己的实现，你可以使用它来引发事件。另一种替代方案是 IL 织入，下一节将对此进行更详细的描述。

### 使用 Fody 实现 INotifyPropertyChanged

清单 3-4 中给出的示例展示了如何实现 `INotifyPropertyChanged` 接口，但如果必须在每个视图模型中实现这些样板代码，就会变得非常重复。我们可以将部分样板代码抽象到一个基础视图模型类中，但还有一种更简单的方法——使用 Fody！

Fody 是一个框架，它使我们能够在程序集构建时通过一个称为织入的过程来操作其中间语言。本质上，这意味着我们可以使用它在编译时自动改进我们的代码。

真正的魔法通常发生在旨在解决特定问题的 Fody 插件中。在这种情况下，我们使用 `PropertyChanged.Fody` 插件（可在 NuGet 上获取），它允许我们注入代码，在实现 `INotifyPropertyChanged` 的类的所有属性设置器中引发 `PropertyChanged` 事件。这意味着我们可以显著减少在属性中需要引发 `PropertyChanged` 事件的次数。清单 3-4 中显示的视图模型可以使用 `PropertyChanged.Fody` 进行简化，如清单 3-5 所示。

```
public class MyViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;
    public string MyProperty { get; set; }
}
清单 3-5 使用 PropertyChanged.Fody 简化后的视图模型版本
```

我们甚至可以通过添加一个实现 `INotifyPropertyChanged` 接口的基础视图模型来进一步改进清单 3-5 中显示的示例。最终的视图模型将只包含 `MyProperty` 属性，从代码行数来看，这是一个显著的改进。

我们可以在属性上使用一些额外的属性来影响 Fody 的行为：

- `AlsoNotifyFor`——通过添加此属性，我们可以定义其他属性，当添加了该属性的属性发生变化时，这些属性的 `PropertyChanged` 事件也应被调用。
- `DoNotNotify`——这意味着使用此属性修饰的属性不会自动引发其 `PropertyChanged` 事件。
- `DependsOn`——通过使用此属性修饰一个属性，我们定义它依赖于另一个属性，并注入此属性，以便在依赖属性被设置时得到通知。依赖属性的一个例子是全名属性，它依赖于名字和姓氏属性。

实现 `PropertyChanged.Fody` 并不能解决所有问题。还有其他同样有效的解决方案，这完全取决于个人偏好。我们在一些项目中使用了 `PropertyChanged.Fody`，并决定将其包含在内，因为它是一个相对不太为人所知的实现 `INotifyPropertyChanged` 的解决方案。

**注意：** 你可以在 GitHub 页面上找到有关设置 Fody 及其当前支持的插件的更多信息：[`https://github.com/Fody/Fody/`](https://github.com/Fody/Fody/)

## 处理集合

到目前为止，我们主要研究了绑定单个对象或值的数据绑定。当涉及到绑定值集合时，我们需要考虑一些例外情况。查看清单 3-6 中的示例，我们有一个 `List<string>` 类型的属性，在视图模型的构造函数中初始化。我们还有一个 `Add` 方法，每次调用时都会添加一个新项。假设我们为此属性设置了一个数据绑定，将其绑定到可以处理集合的视图，例如 `ListView`。

```
public class MyViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;
    public List<string> MyListProperty { get; set; }

    public MyViewModel()
    {
        MyListProperty = new List<string>() { "Item 1", "Item 2", "Item 3" };
    }

    public void Add()
    {
        MyListProperty.Add($"Item {MyListProperty.Count + 1}");
    }
}
清单 3-6 使用列表类型属性的 INotifyPropertyChanged 示例
```

当我们调用 `Add` 方法时，你认为用户界面会发生什么？我们会看到项目被添加吗？事实证明，什么也不会发生。但这是为什么呢？

如清单 3-4 所示，`INotifyPropertyChanged` 机制的工作原理是在调用属性的设置器时发送一个 `PropertyChanged` 事件。然而，通过对集合类型进行添加或删除操作来更改它实际上并不会调用属性设置器。由于从未调用设置器，因此不会向数据绑定发送通知，这就是为什么我们在屏幕上看不到任何变化。

为了确保我们的集合也能相应地触发数据绑定，我们可以使用一种称为 `ObservableCollection<T>` 的特殊集合类型。这是一个集合类的泛型实现，当添加或删除项目时，它会提供通知。要使用此集合类型，我们可以简单地将其放入代码中，替换我们的 `List<T>`，如清单 3-7 所示。

```
public class MyViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;
    public ObservableCollection<string> MyListProperty { get; set; }

    public MyViewModel()
    {
        MyListProperty = new ObservableCollection<string>() { "Item 1", "Item 2", "Item 3" };
    }

    public void Add()
    {
        MyListProperty.Add($"Item {MyListProperty.Count + 1}");
    }
}
```



### 使用 ObservableCollection 改进集合数据绑定

```
Count + 1}"); } }
```

清单 3-7 使用 ObservableCollection 改进集合数据绑定

之所以能实现此功能，是因为 `ObservableCollection` 包含一个通过 `INotifyCollectionChanged` 接口提供的名为 `CollectionChanged` 的事件。由于此行为是通过该接口定义的，我们也可以创建自己的自定义集合对象，并将其用于数据绑定。`CollectionChanged` 事件会像 `PropertyChanged` 事件处理属性变更那样，通知所有订阅者集合的变更情况。

## 转换数据绑定的值

当数据直接在对象之间进行双向绑定时，你可能会遇到这样的情况：希望以与对象中表示方式略有不同的形式来显示某个值。例如，你可能希望以特定格式显示日期，或者希望为某个值添加固定文本前缀。要处理这种情况，可以使用 `StringFormat` 标记扩展。

通常，你会使用静态的 `String.Format` 方法来格式化字符串。`StringFormat` 标记扩展正是基于此方法实现的，这意味着你可以使用通常使用的相同字符串格式规范。清单 3-8 展示了使用 `StringFormat` 的示例。

```
清单 3-8 使用内置的 StringFormat 标记扩展格式化字符串值
```

格式化字符串由单引号字符分隔，以确保 XAML 解析器不会将表达式中的花括号视为另一个标记扩展。在此示例中，由于在格式化字符串中添加了 `F2` 规范，滑块的值将显示为两位小数。

### 使用 ValueConverter 处理复杂场景

数据绑定将数据从源属性传输到目标属性。但如果这两个属性类型不同怎么办？例如，假设你想根据 `Enum` 类型属性的值来绑定一个 `Boolean` 类型属性。如果要绑定两个类型不兼容的属性，则需要一段中间代码来将值从源类型转换为目标类型，反之亦然。这就是所谓的 `ValueConverter`。在介绍 `StringFormat` 时，我们得出结论：它可用于将任何内容转换为字符串表示形式。而使用 `ValueConverter`，你可以将任何类型的对象进行相互转换。

可以通过实现 `IValueConverter` 接口来创建 `ValueConverter`。实现 `IValueConverter` 的类通常也被称为绑定转换器或绑定值转换器。清单 3-9 展示了一个简单的值转换器示例。在此示例中，我们将 `String` 值转换为 `Boolean` 值。

```
public class YesNoToBoolConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        switch (value?.ToString().ToLower())
        {
            case "yes":
                return true;
            case "no":
            default:
                return false;
        }
    }

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        if (value is bool)
        {
            if ((bool)value)
                return "yes";
            else
                return "no";
        }
        return "no";
    }
}
```

清单 3-9 一个将字符串转换为布尔值并反向转换的 ValueConverter 示例

`Convert()` 方法假定其接收一个字符串作为输入（由 `value` 参数表示）。它将该值转换为布尔值 true 或 false，如果值不是“yes”或“no”，则默认为 false。当数据在 `OneWay`、`OneTime` 或 `TwoWay` 绑定中从源移动到目标时，会调用此方法。

`ConvertBack()` 方法则执行完全相反的操作：它假定输入值是 `Boolean` 类型，然后返回单词“yes”或“no”。如果输入不是 `Boolean` 类型，则同样默认为“no”。当数据在 `TwoWay` 或 `OneWayToSource` 绑定中从目标移动到源时，会调用此方法。

定义好转换器后，现在需要指示数据绑定使用该转换器。这可以通过将该类的一个实例设置为 `Binding` 标记扩展的 `Converter` 属性来实现，如清单 3-10 所示。

```
清单 3-10 将值转换器添加到数据绑定中
```

首先，我们将值转换器的一个实例添加到页面的资源字典中。这意味着我们的值转换器现在在整个页面中可以通过名称 `yesNoToBool` 被识别。然后，我们可以使用 `Converter` 属性将值转换器添加到 `Binding` 中。我们通过使用 `StaticResource` 标记扩展来实现这一点，该扩展使用与资源字典中定义的完全相同的键值来指向资源字典中的转换器。根据 `MyBoolAsString` 属性的值，`Label` 应该变为可见或不可见。

这是一个关于值转换器功能的相对简单的场景。由于你可以将其用于任何类型的数据绑定和任何类型的对象，因此可以根据需要将其设计得简单或复杂。值转换器的另一个好处是它们可以重复使用。在清单 3-10 的示例中，我们将值转换器添加到了页面的资源字典中。或者，我们也可以将其添加到应用程序的资源字典中。这样，它就可以在整个应用程序中使用，这意味着我们无需在每个需要使用它的页面上都进行定义。

## 了解 ListView

在任何移动应用中，最常用的控件之一就是 `ListView`。此视图是呈现数据列表的理想解决方案，尤其是需要滚动的长列表。由于其多功能性，它拥有多种形状和大小。每个平台自带的 `ListView` 如图 3-2 所示。

![A469504_1_En_3_Fig2_HTML.jpg](img/A469504_1_En_3_Fig2_HTML.jpg)

图 3-2 iOS 和 Android 上默认状态的 ListView

`ListView` 可用于任何需要显示可滚动数据列表的场景。`ListView` 支持上下文操作和数据绑定，并且还有许多其他可用功能，例如下拉刷新、页眉和页脚、分组以及对自定义单元格的支持。

### 了解基础知识

`ListView` 用于显示项目列表，为此我们设置 `ItemsSource` 属性。此属性接受任何实现 `IEnumerable` 的集合。我们也可能会遇到这样的情况：希望使用数据绑定来绑定一个动态项目列表，以便从中添加和删除项目。为了允许数据绑定也显示这些对列表内容的更改，我们可以使用本章前面提到的 `ObservableCollection<T>`。

### 使用内置单元格类型

`ListView` 中的每个项目都由一个 `ViewCell` 表示。这些单元格可用于各种用途，例如显示文本和图像、指示真/假状态以及接收用户输入。它们定义了 `ListView` 中每个单元格的外观，你可以完全自定义它们，也可以使用 Xamarin.Forms 中内置的单元格类型之一：

- `TextCell` — 用于显示文本。
- `ImageCell` — 用于显示带有文本的图像。
- `SwitchCell` — 用于显示切换控件。
- `EntryCell` — 用于显示文本输入控件。

`TextCell` 是一种用于显示文本的单元格，可以选择性地显示第二行作为详细信息文本。我们可以用来设置这些内容的属性是 `Text` 和 `DetailText`。由于这些单元格在运行时会被渲染为原生控件，因此其性能已由平台优化。



它们的可定制性有限，仅允许你设置主文本、详细文本以及这两者的颜色。图 3-3 展示了`TextCell`在每个受支持平台上的外观示例。

![A469504_1_En_3_Fig3_HTML.jpg](img/A469504_1_En_3_Fig3_HTML.jpg)
图 3-3 `TextCell`在 iOS 和 Android 上的渲染效果

`ImageCell`是一种单元格，它具备与`TextCell`相同的文本支持，但额外允许你显示图像。这一额外的视觉元素非常适合为原本单调的文本列表增添趣味。我们可以用来设置文本和图像的属性分别是`Text`和`ImageSource`。该单元格也是原生渲染的，因此同样适用性能优化。图 3-4 展示了`ImageCell`的示例。

![A469504_1_En_3_Fig4_HTML.jpg](img/A469504_1_En_3_Fig4_HTML.jpg)
图 3-4 `ImageCell`在 iOS 和 Android 上的渲染效果

`SwitchCell`是一种显示开关和自定义标签文本的单元格。开关控件会根据我们运行平台的规范，渲染为原生开关控件。它有两个有趣的属性，即`Text`和`On`，可用于设置标签文本和开关状态。由于这是一个需要用户输入的控件，它采用`TwoWay`绑定，这意味着对开关的任何更新都会立即反映到我们的数据源中。图 3-5 展示了`SwitchCell`的示例。

![A469504_1_En_3_Fig5_HTML.jpg](img/A469504_1_En_3_Fig5_HTML.jpg)
图 3-5 `SwitchCell`在 iOS 和 Android 上的渲染效果

`EntryCell`是一种显示文本输入控件的单元格。在需要用户输入数据时，这是一个常用的控件。输入控件中的文本通过`Text`属性设置。该输入控件使用原生控件渲染，并且由于它是一个需要用户输入的控件，默认采用`TwoWay`绑定。因此，对文本值的任何更新都会立即反映到我们的数据源中。图 3-6 展示了`EntryCell`的示例。

![A469504_1_En_3_Fig6_HTML.jpg](img/A469504_1_En_3_Fig6_HTML.jpg)
图 3-6 `EntryCell`在 iOS 和 Android 上的渲染效果

将上述现有单元格类型之一添加到`ListView`中非常简单。你唯一需要做的就是在`ListView`的数据模板中指定要使用的单元格类型（见代码清单 3-11）。关于数据模板以及如何使用它们创建自定义单元格的更多信息，将在本章后面部分介绍。

```
代码清单 3-11 在 ListView 中使用 TextCell 并绑定值
```

在代码清单 3-11 所示的示例中，`MyItems`集合中的每个项目都将显示在各自的`TextCell`实例中，该实例绑定到该项目`MyText`属性的值。

### 定义分隔符和行高

在迄今为止本章展示的示例中，你可能已经注意到`ListView`中每个项目之间的细线。这条线是 iOS 和 Android 的默认功能，称为分隔线。我们可以通过将`ListView`上的`SeparatorVisibility`属性设置为以下两个值之一来控制是否显示这些分隔线：

*   Default——显示分隔线。
*   None——隐藏分隔线。

关于分隔线，我们还可以影响其颜色。要更改颜色，我们可以将`ListView`上的`SeparatorColor`属性设置为有效的预定义颜色对象或十六进制值。代码清单 3-12 展示了一个 XAML 示例。

![A469504_1_En_3_Fig7_HTML.jpg](img/A469504_1_En_3_Fig7_HTML.jpg)
图 3-7 设置`RowHeight`会改变`ListView`中所有行的高度

```
代码清单 3-12 在 ListView 上设置 SeparatorColor、HasUnevenRows 和 RowHeight
```

使用`ListView`的默认设置时，每个项目将具有相同的行高。我们可以通过设置`RowHeight`属性来调整，该属性为所有行设置高度，如图 3-7 所示。如果你需要各行具有不同的高度，可以将`HasUnevenRows`属性设置为 true。这将根据每行的内容计算其行高，因此你无需再手动设置`RowHeight`属性。图 3-8 展示了其效果。代码清单 3-12 说明了如何设置这些属性。

![A469504_1_En_3_Fig8_HTML.jpg](img/A469504_1_En_3_Fig8_HTML.jpg)
图 3-8 将`HasUnevenRows`设置为 true 意味着每行自行计算其高度

### 添加页眉和页脚

`ListView`能够在其上方或下方放置额外的内容，作为页眉或页脚。这可以是一段文本，也可以是一个更复杂的布局。要创建简单的页眉/页脚，只需将`Header`或`Footer`属性设置为你想要显示的文本即可。这可以在代码隐藏或 XAML 中完成。代码清单 3-13 所示的示例展示了如何在 XAML 中进行设置。

```
...
代码清单 3-13 简单方式在 ListView 上设置页眉和页脚
```

图 3-9 展示了这段示例代码的结果。

![A469504_1_En_3_Fig9_HTML.jpg](img/A469504_1_En_3_Fig9_HTML.jpg)
图 3-9 iOS 和 Android 上的简单页眉和页脚

如果需要更复杂的页眉或页脚，可以使用相同的属性，但需要以不同的方式设置。因为实际上我们需要添加多个嵌套视图来创建更复杂的页眉或页脚，所以我们可以使用这些属性的模板化版本，如代码清单 3-14 所示。

```
...
代码清单 3-14 将页眉和页脚设置为更复杂的视图集
```

图 3-10 展示了这段示例代码的结果。

![A469504_1_En_3_Fig10_HTML.jpg](img/A469504_1_En_3_Fig10_HTML.jpg)
图 3-10 iOS 和 Android 上的复杂页眉和页脚

### 选择项目和处理点击事件

默认情况下，`ListView`支持一次选择一个项目。点击`ListView`中的项目会触发两个不同的事件：

*   `ItemTapped`——每次点击项目时触发。
*   `ItemSelected`——对于你点击的每个项目仅触发一次。当项目被取消选择时也会触发。

代码清单 3-15 中的示例展示了如何实现`ItemSelected`事件。

```
void ItemSelected(object sender, SelectedItemChangedEventArgs e)
{
    if (e.SelectedItem == null) return;
    DisplayAlert("已选择！", e.SelectedItem.ToString(), "确定");
}
代码清单 3-15 在 ListView 上实现 ItemSelected 事件
```

利用从该事件传递过来的参数，我们可以检索被选中的项目并对其进行操作。我们还需要添加空值检查，因为当项目被取消选择时，该事件也会触发。在这种情况下，`SelectedItem`属性将为 null，这就是我们需要检查的原因。

你可能会遇到不希望能够选择项目的情况。要禁用项目选择，我们可以实现`ItemSelected`事件并手动将`SelectedItem`设置为 null。代码清单 3-16 展示了如何实现这一点。

```
void ItemSelected(object sender, SelectedItemChangedEventArgs e)
{
    ((ListView)sender).



`SelectedItem = null;`  
**代码清单 3-16** 通过将 `SelectedItem` 设置为 `Null` 来禁用项目选择

```
添加下拉刷新功能
```

在过去的几年里，通过下拉手势刷新列表在应用中变得越来越流行。用户期望这种交互行为，幸运的是，Xamarin.Forms 为此提供了开箱即用的简易实现方式，如代码清单 3-17 所示。

```
...
public class MyViewModel
{
    public Command RefreshCommand { get; set; }
    public ObservableCollection MyItems { get; set; } = new ObservableCollection();
    public bool IsRefreshing { get; set; }

    public MyViewModel()
    {
        RefreshCommand = new Command(AddItem);
    }

    public void AddItem()
    {
        IsRefreshing = true;
        MyItems.Add($"Item {MyItems.Count + 1}");
        IsRefreshing = false;
    }
}
```

**代码清单 3-17** 在 Xamarin.Forms 中实现下拉刷新机制

代码清单 3-17 中的示例展示了实现下拉刷新是多么简单。我们首先在 `ListView` 上将 `IsPullToRefreshEnabled` 变量设置为 `true`。为了将某些行为关联到此事件，我们指定一个 `Command`，当用户下拉列表时该命令将被触发。在这个例子中，我们只是在每次刷新时向列表添加一个新项目。`IsRefreshing` 属性也可以绑定到视图模型中的某个值，从而允许你显示或隐藏加载指示器。通过在我们开始加载时将此值设置为 `true`，并在加载完成时将其设置回 `false`，我们可以相应地显示和隐藏加载指示器。

### 使用上下文操作对列表项执行操作

有时，你希望用户能够对列表项执行操作。一个常见的例子是电子邮件应用，用户可以在邮件上向左或向右滑动以显示可执行的其他操作，例如删除或标记为已读。在 Android 上，可以通过长按某个项目来触发此操作，而在 UWP 上，则通过右键单击项目来显示。这些操作被称为上下文操作。

在 Xamarin.Forms 中，你可以通过使用 `MenuItem` 来创建上下文操作。由于点击事件是由 `MenuItem` 本身触发的，而不是由 `ListView` 触发的，因此我们无法直接获取被点击的是哪个项目。这意味着 `MenuItem` 无法知道它属于哪个单元格。幸运的是，我们可以使用 `MenuItem` 提供的 `CommandParameter` 属性来存储对象，例如 `MenuItem` 的 `ViewCell` 背后的数据对象。代码清单 3-18 展示了如何在 XAML 中实现上下文操作。

```
<ListView>
    <ListView.ItemTemplate>
        <DataTemplate>
            <ViewCell>
                <ViewCell.ContextActions>
                    <MenuItem Text="Delete"
                              Command="{Binding Source={x:Reference page}, Path=BindingContext.DeleteCommand}"
                              CommandParameter="{Binding .}"
                              IsDestructive="True" />
                </ViewCell.ContextActions>
                <StackLayout>
                    <Label Text="{Binding .}" />
                </StackLayout>
            </ViewCell>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>
```

**代码清单 3-18** 在 XAML 中为 `ListView` 实现的上下文操作

因为我们要为每个单元格添加一个上下文操作，所以需要在一个自定义数据模板中添加它。如果你不了解数据模板，可以稍后在本章中阅读相关内容。在这个例子中，我们定义了一个分配了 `ContextAction` 的 `ViewCell`。此上下文操作包含一个 `Command` 和一个 `CommandParameter`，我们可以用它们来触发一个操作并向该操作传递数据。你还可以定义要显示的文本，并确定该操作是否为破坏性操作，这会影响 iOS 上上下文操作的外观。

这里可能让你感到奇怪的一点是，我们显式地设置了数据绑定的源。我们在本章前面部分已经介绍过绑定上下文和源的使用，但为什么这里需要这样做呢？这是因为我们位于 `ListView` 内部，其中每个 `ViewCell` 的数据上下文就是绑定到它的那个项目。然而，我们在此引用的 `Command` 并不存在于每个 `ListView` 项目上，而是存在于页面级别的视图模型中。因此，我们需要显式地设置我们试图绑定到页面的 `Command` 的绑定上下文。

我们还将标签的 `Text` 属性和菜单项的 `CommandParameter` 都绑定到了一个点号。这意味着什么？

点号引用了当前视图所绑定的根对象，在这个例子中，就是列表中的项目。这意味着我们将整个列表项作为参数发送给了我们的命令。

与此 XAML 页面关联的视图模型如代码清单 3-19 所示。

```
public class MyViewModel
{
    public Command DeleteCommand { get; set; }
    public ObservableCollection MyItems { get; set; } = new ObservableCollection();

    public MyViewModel()
    {
        DeleteCommand = new Command(DeleteItem);
    }

    public void DeleteItem(string item)
    {
        MyItems.Remove(item);
    }
}
```

**代码清单 3-19** 与代码清单 3-18 中 XAML 关联的视图模型

如你所见，我们有一个表示项目的字符串 `ObservableCollection`。对此列表的更新（例如删除项目）会立即在 UI 中可见。`Delete` 命令是 `Command<string>` 的一个实例，其中尖括号内的部分表示我们的命令接受的参数类型。我们的 `DeleteItem` 方法接受一个字符串参数，该参数是它从 XAML 绑定接收到的值，并将其从项目列表中移除。

### 添加跳转列表以便于导航

当在 `ListView` 中展示大量项目时，用户难免会遇到在列表中查找项目变得困难的情况。通过对项目进行分组，你可以改善用户体验，因为内容以用户易于查找所需内容的方式组织。在 Xamarin.Forms 中，这是通过在 `ListView` 上启用分组来实现的。这会在每个组上方添加一个小标题，并且你还会得到一个跳转列表，以便轻松导航到每个组。图 3-11 展示了这种分组在不同平台上的外观示例。

![A469504_1_En_3_Fig11_HTML.jpg](img/A469504_1_En_3_Fig11_HTML.jpg)

**图 3-11** 为 `ListView` 添加分组以改善用户体验

要启用此分组功能，需要执行以下几个步骤：

- 将你的数据源更改为列表的列表（每个组都有一个项目列表，并且本身包含在一个列表中）。
- 将 `ListView` 的 `ItemsSource` 属性设置为此列表。
- 在 `ListView` 上将 `IsGroupingEnabled` 设置为 `true`。
- 设置 `GroupDisplayBinding` 属性，将其绑定到将用作该组标题文本的组属性。
- 可选地，你可以设置 `GroupShortNameBinding` 属性，将其绑定到将用作跳转列表文本的组属性。

首先，我们需要创建一个自定义类来表示我们的一个组。参见代码清单 3-20。

```
public List Items { get; set; }

public MyViewModel()
{
    Items = new List()
    {
        new MyGroup("Items starting with A", "A")
        {
            new MyItem("Aardvark"),
            new MyItem("Alpaca")
        },
        new MyGroup("Items starting with B", "B")
        {
            new MyItem("Barnacle"),
            new MyItem("Butterfly")
        },
        new MyGroup("Items starting with C", "C")
        {
            new MyItem("Chicken"),
            new MyItem("Coyote")
        }
    };
}

...

public class MyItem
{
    public string ItemTitle { get; set; }

    public MyItem(string title)
    {
        ItemTitle = title;
    }
}

public class MyGroup : List
{
    public string Title { get; set; }
    public string ShortName { get; set; }

    public MyGroup(string title, string shortName)
    {
        Title = title;
        ShortName = shortName;
    }
}
```

**代码清单 3-20** 一个简单的组类，可作为 `ListView` 的分组依据

在代码清单 3-20 中，我们创建了一个名为 `MyGroup` 的新类，它代表我们想要应用的分组。这个类本质上是一个项目列表，并额外添加了标题和用于跳转列表的短名称。我们将把 `ListView` 绑定到一个 `List<MyGroup>` 类型的对象。在视图模型的构造函数中，我们用一些值填充列表以完成基本设置。



### 设置 ListView 的分组

清单 3-21 展示了如何在 XAML 中设置 `ListView` 的分组。我们将 `GroupDisplayBinding` 和 `GroupShortNameBinding` 分别绑定到 `MyGroup` 对象中的对应属性，并启用分组。最终结果是一个分组的项目列表，以及一个可快速滚动到相关项目的跳转列表。

清单 3-21 中的示例还显示我们定义了一个自定义组头模板。目前我们只提供了一个简单的文本单元格，但在下一节关于数据模板的内容中，我们将看到可以创建包含完整视图层次结构的复杂数据模板，并将其用作组头。

```
Listing 3-21 Setting Up the Grouping on the ListView in XAML
```

## 使用数据模板

数据模板允许你定义数据的外观，通常使用数据绑定来显示数据。一个常见的场景是在使用 `ListView` 控件时。列表中的每个项目都使用定义的数据模板显示，这使你能够定义对象在列表中的表示方式。数据模板是可重用的，这意味着你只需定义一次对象的表示形式，就可以在任意数量的列表中使用它。

当用于显示对象的列表包含不同类型的对象，或者需要根据对象的属性以不同方式表示数据时，可以使用数据模板选择器。选择器根据你定义的条件，决定列表中每个对象应显示哪个模板。

### 创建数据模板

`DataTemplate` 的一个常见用途是在 `ListView` 中显示来自对象集合的数据。由于 `ListView` 中的每个项目都在一个单元格中表示，因此每个 `DataTemplate` 都包含一个继承自 `Cell` 数据类型的对象。要定义自定义外观，最佳选择是使用 `ViewCell`，因为它在定义控件时提供了最大的灵活性。让我们先看看如何创建数据模板。

数据模板可以在不同位置创建，这会影响其使用范围：

- 控件级别（也称为内联）
- 页面级别
- 应用级别

每个数据模板都有一个名为 `x:Key` 的属性，用于为其指定名称。在引用数据模板以及资源字典中的任何其他资源时，会使用此名称。可以创建多个具有相同 `x:Key` 值的数据模板；但是，在最低级别定义的模板将优先于其他模板。当模板在应用级别定义时，它将被页面级别的模板覆盖；当在控件级别定义时，它将覆盖页面级别的模板。

#### 创建内联数据模板

内联模板是作为适当控件属性的直接子级放置的模板，如果不需要在其他地方重用该数据模板，则应使用它。此类控件属性最著名的例子是 `ItemTemplate`、`HeaderTemplate` 和 `FooterTemplate`，它们都存在于 Xamarin.Forms 的 `ListView` 控件上，如清单 3-14 所示。当数据模板在控件本身中定义时，你只能在该控件内部使用它。清单 3-22 展示了这样一个示例。

```
Listing 3-22 A Basic Inline Data Template Containing a Label and an Image
```

#### 在资源字典中创建数据模板

数据模板可以在页面或应用的资源字典中定义。数据模板的可用性取决于你选择将其放入哪个资源字典，这意味着它可以在页面内或整个应用中重用。

清单 3-23 展示了页面资源字典中的数据模板示例。同时请注意，`ListView` 的 `ItemTemplate` 属性被设置为数据模板资源的 `x:Key`。

```
Listing 3-23 The Same Data Template Added as a Resource to the Page’s Resource Dictionary
```

#### 创建自定义单元格类型以在数据模板中使用

要创建自定义单元格类型，我们创建一个继承自 `ViewCell` 的控件。然后可以将此自定义控件直接放置在数据模板内部。这种方法的优点是，单元格类型定义的外观可以在整个应用中被多个数据模板重用。首先，我们需要创建自己的自定义类型，如清单 3-24 所示，该类型应继承自 `ViewCell`。

```
... public partial class MyCell : ViewCell { public MyCell() { InitializeComponent(); } }
Listing 3-24 The Data Template Created as a Custom Type
```

定义好自定义 `ViewCell` 后，我们可以将其添加到数据模板中。为此，我们需要在 XAML 文件中添加一个命名空间声明，指明自定义单元格类型的位置，就像使用自定义控件时一样。清单 3-25 展示了如何在数据模板中使用自定义 `ViewCell`。

```
Listing 3-25 The Same Data Template Added as a Custom Type to the ListView’s ItemTemplate
```

### 动态选择数据模板

到目前为止，我们讨论的数据模板本质上是硬编码到标记中的，导致每个列表项都使用相同的模板。但是，如果我们希望能够在运行时根据数据动态切换模板呢？这就是 `DataTemplateSelector` 发挥作用的地方。`DataTemplateSelector` 使我们能够根据绑定到 `ListView` 的对象的属性值，选择要显示的 `DataTemplate`。

那么什么时候应该使用数据模板选择器呢？由于它们会影响性能，因此只有在数据模板彼此差异显著时才应使用。如果可以通过更改控件的可见性、使用值转换器或数据触发器来实现所需结果，则无需使用数据模板选择器。如果单元格的内容需要完全不同（可能是因为列表包含不同类型的对象），我们可以考虑使用数据模板选择器。

清单 3-26 展示了一个 `DataTemplateSelector` 的示例。那么，这里发生了什么？通过重写 `OnSelectTemplate` 方法，我们可以为列表中的每个项目返回适当的 `DataTemplate`。`item` 参数包含绑定到 `ListView` 的项目，可用于创建决定返回哪个模板的条件。此方法为列表项目源中的每个项目调用，并将项目作为参数传入。该项目可用于检查属性值或其类型，以确定要使用哪个模板来渲染项目。在此示例中，有两个可能返回的数据模板，但你不限于两个。请记住，添加的数据模板越多，应用可能遭受的性能损失就越大。

```
public class MyCellDataTemplateSelector : DataTemplateSelector
{
    public DataTemplate TemplateA { get; set; }
    public DataTemplate TemplateB { get; set; }

    protected override DataTemplate OnSelectTemplate (object item, BindableObject container)
    {
        return ((MyItem)item).IsActive ? TemplateA : TemplateB;
    }
}
Listing 3-26 The DataTemplateSelector Determines Which Template Needs to Be Used
```

定义好 `DataTemplateSelector` 后，我们需要将其连接到 `ListView`。我们通过将 `DataTemplateSelector` 对象的实例添加到页面或应用的 `ResourceDictionary` 来实现这一点。



### 模板选择器的添加位置

添加位置取决于我们需要使用模板选择器的范围，正如本章前面所学的那样。在添加了`DataTemplateSelector`实例后，我们需要将清单 3-26 中定义的两个`DataTemplate`类型属性指向我们想要使用的`DataTemplate`对象。在清单 3-27 的示例中，这些属性也在页面的`ResourceDictionary`中定义。通过将自定义的`DataTemplateSelector`赋值给`ListView`的`ItemTemplate`属性，即可使其生效。在运行时，`ListView`会使用我们的自定义`DataTemplateSelector`来返回由`OnSelectTemplate`方法返回的正确`DataTemplate`对象实例。

```
清单 3-27 将 DataTemplateSelector 添加到 ListView
```

## 使用 ListView 缓存数据

`ListView`通常用于显示超出屏幕容量的数据。如果要显示大量项目，使用缓存机制可能有利于应用程序的性能，因为为每个项目创建新行会导致性能下降。

为了提高性能，每个平台的原生`ListView`等效控件都内置了可重用现有行的功能。启用单元格重用功能后，只有屏幕上可见的单元格才会加载到内存中，内容会被加载到这些现有单元格中。这可以防止应用程序为每个项目实例化新单元格，从而节省时间和内存。

Xamarin.Forms 允许你通过设置`ListView`的`CachingStrategy`属性来影响其使用的缓存策略。这是一个包含以下值的枚举：

- `RetainElement`——默认值。这将为每个项目生成一个新单元格。
- `RecycleElement`——此设置通过回收利用来减少内存使用，从而提高性能。当使用`DataTemplateSelector`选择`DataTemplate`时，此策略不会缓存`DataTemplate`。这意味着列表中的每个项目都会选择一个`DataTemplate`。
- `RecycleElementAndDataTemplate`——此设置建立在`RecycleElement`的基础上，同时还会重用通过`DataTemplateSelector`设置的任何`DataTemplate`。使用此策略时，每个项目类型选择一次`DataTemplate`，而不是每个项目选择一次。这意味着，只有当我们根据项目类型（而非项目内的某个值）来区分要使用的模板时，才能使用此策略。

还有一些额外的先决条件需要考虑：

- 从 Xamarin.Forms 2.4 开始，对`RecycleElement`缓存策略进行了更改。`DataTemplateSelector`中的每个`DataTemplate`类型属性应仅返回一种`ViewCell`类型。如果同一属性返回不同的`ViewCell`类型，Xamarin.Forms 将抛出异常。
- 使用`RecycleElementAndDataTemplate`缓存策略时，`DataTemplateSelector`返回的每个`DataTemplate`必须使用接受`Type`参数的`DataTemplate`构造函数。

## 总结

在显示和处理数据方面，Xamarin.Forms 提供了许多选项来帮助你让数据呈现在屏幕上。遵循 MVVM 框架将使你的工作轻松得多，因为它提供了开箱即用的便捷绑定支持。我们学习了`ListView`及其一些巧妙技巧，例如仅用几行代码即可显示跳转列表。我们还学习了数据模板，它们是标准化和重用数据显示方式的简便方法。最后，我们学习了如何通过使用数据模板选择器，根据数据动态显示不同的模板。

# 4. 网络与安全

在上一章中，我们了解了如何处理数据。这些数据大部分可能通过网络来自某种后端。在本章中，我们将了解如何通过多种方式将这些数据从后端传输到我们的应用程序。与发送和接收数据相关的是连接性。我们如何确保确实连接到网络，并对网络状态的变化做出反应？这些也是我们将在本章中探讨的内容。

此外，尤其是在移动设备上，考虑网络连接可能并非始终可用或稳定非常重要。为了解决这个问题，我们可以研究如何缓存数据，以便在无连接时用户不会完全迷失方向。所有这些，甚至更多内容，例如安全存储数据、网络弹性以及节省带宽，都是我们将在本章中学习的内容。

## 连接 REST API

大多数应用程序的很大一部分将基于发送到后端和从后端接收的数据。这可以通过多种方式完成，但一段时间以来最流行的是 REST。REST 代表表述性状态转移，基于 HTTP 的约束和属性。解释 HTTP 和 REST 本身就可以写成一本书，因此超出了本书的范围。我假设你已经掌握了 REST 的概念。如果需要帮助，这里有一个详尽的介绍：[`https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design`](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html)。

### 传统方式

由于我们可以在 Xamarin 应用程序中使用优秀的旧版 C#，因此可以直接使用`HttpClient`库来发出 HTTP 请求。假设我们正在构建一个发送和检索人员数据的应用程序。一个示例的`GET`和`POST`方法可能如清单 4-1 中的代码所示。

```
private HttpClient _httpClient = new HttpClient { BaseAddress = new Uri("https://www.example.com/api") };
public Person GetPersonById(int id)
{
    var personJson = _httpClient.GetStringAsync($"people/{id}");
    return JsonConvert.DeserializeObject(personJson);
}
public async Task AddPerson(Person person)
{
    var personJson = JsonConvert.SerializeObject (person);
    var content = new StringContent (personJson, Encoding.UTF8, "application/json");
    HttpResponseMessage response = await _httpClient.PostAsync ("people", content);
    if (!response.IsSuccessStatusCode)
    {
        throw new Exception("Something went wrong!");
    }
}
清单 4-1 与后端通信的传统 HttpClient 方式
```

如果你之前使用 C# 处理过 REST API，这段代码应该看起来很熟悉。我们只需创建一个`HttpClient`实例，并用它来实现所有需要的请求。对于基本应用程序来说，这没问题。你可能可以想出一些优化方法来减少重复代码量，并以优雅的方式处理错误。

然而，这里面有很多样板代码。可以想象，如果你有十几个或更多调用需要实现，你的 API 客户端类中会有大量非常相似的代码行。它们都会序列化或反序列化一个对象并发送一些请求。这可以用更好的方式来完成。

### 使用 Refit 进行 HTTP 请求

克服“传统”方式中冗余代码的一种方法是使用名为 Refit 的库。使用 Refit，你可以将与后端通信所需的代码简化为一个简单的接口。在该接口中，你只需用几个属性装饰方法签名，其余部分将在编译时为你生成。让我们看看这是如何工作的。

为了实现我们在清单 4-1 中看到的调用，我们现在可以简单地在接口中定义它们的签名。结果如清单 4-2 所示。


```csharp
public interface IBackendService
{
    [Get("/people/{id}")]
    Task GetPersonById(int id);

    [Post("/people")]
    Task AddPerson([Body]Person person);
}
```
*代码清单 4-2 使用 Refit 的新后端客户端*

根据这个接口，完整的实现将在编译时生成。它不会与代码清单 4-1 中的代码完全一致，但会非常相似。需要明确的是：这段代码位于你的客户端应用程序中，在你的应用内部。`Refit` 会根据你的接口定义生成代码，用于与后端通信。这省去了你反复编写（反）序列化或 HTTP 调用代码的麻烦。

对于每个方法签名，你可以看到我都为其添加了一个特性。特性的名称指明了该请求应使用的 HTTP 动词。在代码清单 4-2 的代码中有两个方法：一个使用 `GET` 动词，另一个使用 `POST` 动词。当然，其他动词也同样可用。

作为 `Get` 和 `Post` 特性的参数，你需要提供后端上的相对端点。稍后，我们将为客户端提供一个基础 URL。

> **提示**  
> 别忘了在端点前添加斜杠，否则你的代码会在运行时抛出异常！

`GetPersonById` 方法的端点定义中有一个很酷的地方。如你所见，端点中的“id”部分被花括号括起来了。`GetPersonById` 方法签名中的参数也名为“id”。通过这样构造特性，我们提供给 `id` 参数的值将自动映射到端点中同名的花括号之间的值上。

在使用 REST 时，通过 ID 检索对象是一种非常常见的操作。这个 ID 当然是动态的，如果我们必须预先指定端点，就会造成问题。通过使用这种带花括号的方法，我们克服了这个问题。

另一个有趣的地方是 `AddPerson` 方法。你可以看到参数列表中有一个 `[Body]` 特性。根据 HTTP 动词的不同，这意味着该值将被读取，或者将被放置在请求的正文中。由于在此示例中我们执行的是 `POST` 请求，序列化后的对象将因为其前面的 `[Body]` 特性而被放入正文中。

发送 HTTP 请求时另一个常用的操作是处理标头。添加静态标头非常简单，只需再添加一个特性即可。你可以在方法级别或类级别添加标头。在方法级别添加时，该标头仅针对该特定方法发送；在接口级别添加时，则会针对该接口中的所有方法发送。定义标头的方法如代码清单 4-3 所示。

```csharp
[Headers("User-Agent: My-Awesome-User-Agent")]
public interface IBackendService
{
    [Get("/people/{id}")]
    Task GetPersonById(int id);

    [Headers("Another: Header")]
    [Post("/people")]
    Task AddPerson([Body]Person person);
}
```
*代码清单 4-3 在接口和方法级别添加静态标头*

但很多时候，你会希望向标头添加一个可变值。这种方法与 `[Body]` 特性非常相似。只需向参数添加 `[Header]` 特性，其值就会被用作标头的值。示例如代码清单 4-4 所示。

```csharp
public interface IBackendService
{
    [Post("/people")]
    Task AddPerson([Body]Person person, [Header("Authorization")]string authorization);
}
```
*代码清单 4-4 动态标头值*

作为 `[Header]` 特性的参数，你需要提供标头的键；其后的参数将被用作值。

当然，HTTP 和 REST 还有更多选项可供使用。例如，查询字符串参数和文件上传。这些也都可以通过 `Refit` 实现，我鼓励你自己去探索。

> **注意**  
> 关于 `Refit` 及其功能的所有详细信息，请参见 GitHub 上的项目页面：[`https://github.com/reactiveui/refit`](https://github.com/reactiveui/refit)。

接口本身是无法被调用的，因此我们仍然需要某种方式来调用由 `Refit` 生成的方法。因此，我们仍然需要一个客户端类，作为我们定义的接口的包装器。为清晰起见，我们最终将得到三个组件：

-   描述后端端点的接口。
-   实现前述接口的生成类。基于接口定义和特性，`Refit` 将为我们生成这个类。
-   一个包装器类，它将使用生成的 `Refit` 类来检索数据。

要为此获取一个客户端，我们可以简单地调用：`RestService.For<IBackendService>("https://www.example.com");`。通过这行代码得到的客户端，我们可以调用在接口中定义的方法。你可能希望将其包装到某种你自己的客户端中，以便处理错误等。

可能值得了解的一点是，当 `Refit` 的调用返回的不是 HTTP 成功状态码时（即只要调用返回的不是 HTTP 200 OK），它会抛出一个异常。这本身可能就是将其包装到一个类中，从而避免在视图模型中重复大量错误处理代码的一个理由。

### 其他库

当然，还有其他库可以帮助你进行 HTTP 请求。其中一个叫做 `RestSharp`。这个库以及其他库当然有其自身的用途，但不如 `Refit` 那样功能全面。或者至少是以其自身的方式全面。`RestSharp` 不会为你生成实现；它只是为你提供 HTTP 调用的简写方法。它也会为你处理序列化和反序列化。因此，如果你不喜欢完全放弃对方法样式的控制，像 `RestSharp` 这样的库可能更适合你。

> **注意**  
> 有关 `RestSharp` 的信息，请查看项目网站：[`restsharp.org/`](http://restsharp.org/)。

## 网络连接

在移动设备上，并不总是能保证有网络或互联网连接。在开始一些网络密集型调用之前，检查是否已连接可能是个好主意。

Xamarin.Forms 本身并没有内置此功能，但幸运的是，一个名为 `Xamarin.Essentials` 的库解决了这个问题。这个 NuGet 包包含大量非常易于使用的 API，为你提供了一些急需的功能。最棒的是，它不仅仅适用于 Forms，你还可以在传统的 Xamarin 项目中使用这个库。你可能会在本书中多次看到对这个库的引用。

> **注意**  
> 如果你使用 Xamarin 已有一段时间，可能会觉得 `Essentials` 库很眼熟。`Xamarin.Essentials` 库是许多已经存在且被广泛使用的独立库的集合，其中大部分由 James Montemagno 开发。

`Essentials` 库支持以下平台和操作系统：

-   Android，版本 4.4（API 19）或更高
-   iOS，版本 10.0 或更高
-   UWP，版本 10.0.16299.0 或更高

安装只需通过 NuGet 进行，因此像平常一样添加包，并找到 `Xamarin.Essentials` 包。在撰写本文时，该包仍处于预览阶段，因此你可能需要启用复选框以包含预发布包。参见图 4-1。

![A469504_1_En_4_Fig1_HTML.jpg](img/A469504_1_En_4_Fig1_HTML.jpg)

*图 4-1 向项目添加 Xamarin.Essentials 包*

在 Android 上，`Essentials` 需要一点初始化。在你的 Android 项目的 `MainLauncher` 或任何启动的 `Activity` 中，你需要在 `OnCreate` 方法中添加这一行：`Xamarin.Essentials.Platform.Init(this, bundle);`。


### 在 Xamarin.Essentials 中处理运行时权限和网络连接

要在 Android 上处理运行时权限，你需要将此代码添加到项目中所有 `Activity` 类中。对于 Forms 项目，通常只有一个 Activity。你可以在代码清单 4-5 中看到具体实现。

```
public override void OnRequestPermissionsResult(int requestCode, string[] permissions, [GeneratedEnum] Android.Content.PM.Permission[] grantResults)
{
    Xamarin.Essentials.Platform.OnRequestPermissionsResult(requestCode, permissions, grantResults);
    base.OnRequestPermissionsResult(requestCode, permissions, grantResults);
}
```

**代码清单 4-5** Xamarin.Essentials 的运行时权限处理

同样，在 Android 上我们需要一些特殊设置才能使用此功能。这里需要 `AccessNetworkState` 权限。要添加该权限，请打开 `Properties` 文件夹中的 `AssemblyInfo.cs` 文件，并添加以下代码行：`[assembly: UsesPermission(Android.Manifest.Permission.AccessNetworkState)]`。或者，你也可以在同样位于 `Properties` 文件夹下的 `AndroidManifest.xml` 文件中添加。

在 `manifest` 节点下，添加以下代码行：`<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />`。还有最后一种方法，即通过权限的可视化编辑器。右键点击 Android 项目，进入属性。找到“所需权限”部分（一长串复选框），在其中找到 `AccessNetworkState` 并勾选。后一种方法如图 4-2 所示。

![A469504_1_En_4_Fig2_HTML.jpg](img/A469504_1_En_4_Fig2_HTML.jpg)

**图 4-2** 为 Android 应用设置所需权限

现在，一切准备就绪！

Essentials 库中的网络连接部分使用起来并不复杂。它提供了一些方法和事件，我们可以用它们来判断应用是否具有任何形式的网络连接。

要检查当前的网络访问状态，我们可以直接执行代码清单 4-6 中的代码。

```
using Xamarin.Essentials;
// ... 其余代码。命名空间、类声明等。
var current = Connectivity.NetworkAccess;
if (current == NetworkAccess.Internet)
{
    // 互联网连接可用
}
```

**代码清单 4-6** 检查当前网络访问状态

如你所见，我们有一个简单的静态类，可以用来查询网络连接相关问题。在代码清单 4-6 的代码中，我们正在检查应用是否具有互联网访问权限。`NetworkAccess` 枚举还包含其他一些选项，用于获取更精细的信息：

- **Internet** — 应用具有本地和互联网访问权限。请注意，互联网访问权限可能会被“误报”。由于各平台实现的局限性，只能保证存在连接。例如，设备可能已连接 WiFi，但如果路由器断开，则实际上没有可用的互联网连接，但 Essentials 仍会报告为有连接。
- **ConstrainedInternet** — 表示受限的互联网访问。通常意味着你可以连接到一个门户网站，在那里你必须接受协议和/或输入凭据才能访问互联网。
- **Local** — 应用仅具有本地网络访问权限。
- **None** — 应用完全没有可用的连接。
- **Unknown** — 应用无法确定是否存在连接。

除了知道是否有连接之外，了解你拥有哪种类型的连接也可能很有用。例如，如果你要同步大型图片，可能不希望通过蜂窝网络进行，因为这可能会给用户带来费用。

要检查连接类型，只需使用代码清单 4-7 中的代码。

```
var profiles = Connectivity.Profiles;
if (profiles.Contains(ConnectionProfile.WiFi))
{
    // 活跃的 Wi-Fi 连接。
}
```

**代码清单 4-7** 检查连接类型

`ConnectionProfile` 枚举中的其他选项包括：

- **Bluetooth**
- **Cellular**
- **Ethernet**
- **Other**
- **WiFi**
- **WiMAX**

最后，你可能会对网络状态的变化感兴趣。你可能希望向用户显示某个图标或其他视觉指示器，告知他们处于离线状态，或者在连接断开时开始访问缓存。

有一个事件可用于检测此变化。在代码清单 4-8 中，你可以看到一些示例代码，演示了此事件的用法。

```
public class SuperImportantConnections
{
    public SuperImportantConnections()
    {
        // 挂钩连接变化，完成后不要忘记取消订阅！
        Connectivity.ConnectivityChanged += Connectivity_ConnectivityChanged;
    }

    private void Connectivity_ConnectivityChanged(object sender, ConnectivityChangedEventArgs e)
    {
        // 使用新的信息
        var access = e.NetworkAccess;
        var profiles = e.Profiles;
    }
}
```

**代码清单 4-8** 用于检测网络状态变化的 `ConnectivityChanged` 事件

基本上，这就是全部内容了。实际实现方式可能因你的架构和需求而异。借助 Connectivity 插件，你可以非常轻松地获取用户连接的相关信息，并加以利用。例如，我们将在下一节中了解如何将其与缓存结合使用。

## 缓存

缓存是任何应用的重要组成部分。在带宽可能有限且昂贵的移动设备上尤其如此。但不仅如此，没有人喜欢看着空白的屏幕，对吧？当我们缓存一些数据时，至少可以在后台加载实际新数据并在完成后呈现给用户之前，向用户展示一些内容。

当然，你可以自己完成所有这些工作，但这可能工作量很大。幸运的是，已经有一些聪明的人为我们完成了这项艰巨的工作。在本节中，我们将介绍 Akavache 和 Monkey Cache。两者或多或少都做同样的事情，但方式略有不同。它们的共同点是都专注于缓存数据，帮助我们减少网络流量并创建响应更快的应用。

### Akavache

Akavache 库最初由 Paul Betts 开发，基于 SQLite3，为我们提供了一个异步且持久的键/值存储。它非常适合缓存有过期时间的数据，但也可用于保存用户设置或其他数据。

我一直在我的多个项目中使用这个插件，因为它稳定可靠，并且极大地提升了用户体验。在我了解 Akavache 之前，我的用户只能看到一个空的列表视图，上面可能有一个也可能没有加载指示器。虽然功能上没问题，但这可能不是当今用户所期望的。如果你看看大型厂商的其他流行应用，你会发现它们会立即向你展示数据，然后在你操作时加载并替换数据。这为用户带来了更好的体验。

在我们开始研究如何在代码中实现 Akavache 之前，让我告诉你，有几个可用的存储位置可以保存数据。这些存储可以通过一个名为 `BlobCache` 的静态对象访问。你也是通过这个对象调用方法来保存和检索缓存中的项目。我将它们及其特性总结如下：

- `BlobCache.LocalMachine` — 通用缓存数据。从服务器检索的对象，例如新闻条目、用户列表等。
- `BlobCache.UserAccount` — 用户在你的应用中所做的设置。某些平台会将其同步到云端。
- `BlobCache.Secure` — 如果你要保存敏感数据，这是你应该存放的地方。
- `BlobCache.InMemory` — 顾名思义；它将数据保存在内存中，一旦你的应用被终止，其中的数据也会随之消失。



安装`Akavache`非常简单，只需通过 NuGet 包即可完成。请进入为项目添加 NuGet 包的界面，找到`akavache`和`akavache.sqlite3`包。将这些包添加到你的共享项目以及所有平台项目中。如果未能这样做，可能会导致仅使用内存存储，而内存存储会在每次应用启动时重置。或者你的应用可能根本无法运行。图 4-3 展示了在 Visual Studio for Mac 中添加所需包的过程。

![A469504_1_En_4_Fig3_HTML.jpg](img/A469504_1_En_4_Fig3_HTML.jpg)

**图 4-3** 通过 NuGet 将 Akavache 包添加到项目

> **注意**：对于你的 iOS 项目，请确保创建了一个名为`AkavacheSqliteLinkerOverride.cs`的类。在某些情况下，Android 项目也可能需要它。这可以防止链接器删除一些非常需要的 DLL 文件，因为这些文件在你的平台特定项目中没有引用。该类的内容应类似于以下链接中的内容：[`https://github.com/reactiveui/Akavache#handling-xamarin-linker`](https://github.com/reactiveui/Akavache#handling-xamarin-linker)

安装 NuGet 包后，你需要添加一行初始化代码。通过这行代码，你可以设置应用程序名称，它将为你创建一个通用的缓存存储。对于 Xamarin.Forms 应用，一个合适的位置是在`App.xaml.cs`文件的`App`构造函数中。只需插入如下一行代码：

```csharp
Akavache.BlobCache.ApplicationName = "YourAppName";
```

为了向你展示如何在代码中使用`Akavache`，我们沿用“连接 REST API”一节中的人员示例。在此示例中，我们将检索所有人员的列表。假设我们已经使用`Refit`实现了 REST 客户端，并将其实例保存在`_restService`变量中。

基本上，我们要做的是将对远程数据检索的调用包装在另一个调用中，该调用会首先检查缓存。代码如代码清单 4-9 所示。

```csharp
public IObservable> GetPeople()
{
    return BlobCache.LocalMachine.GetAndFetchLatest("people",
        async () => await _restService.GetAllPeople(),
        (offset) =>
        {
            // 返回一个布尔值，指示缓存是否失效。
            // 当没有网络可用或缓存未过期时，返回 false 以仅从缓存检索数据
            if (Connectivity.NetworkAccess == NetworkAccess.None)
                return false;
            return (DateTimeOffset.Now - offset).Hours > 24;
        });
}
```

**代码清单 4-9** 通过 Akavache 缓存检索人员列表

这段代码中有几个值得注意的地方。让我们从上到下逐一分析。首先，注意我们现在返回的是一个`IObservable`对象。实现了`IObservable`接口的对象可以向订阅者发送基于推送的通知。

在我们的缓存场景中，将会发生以下情况：

1.  检查本地缓存。如果其中有数据，则将其返回并通知订阅者。
2.  评估缓存过期条件。
3.  异步地从远程源获取数据。
4.  当远程数据到达时，再次通知订阅者，这次使用的是更新后的数据。

然后，我们在`BlobCache.UserAccount`对象上调用`GetAndFetchLatest`方法。它接受三个参数：

*   `"people"`——一个标识此特定缓存的字符串。由于它在底层使用 SQLite，可以将其视为存储缓存记录的表名。每次从远程获取数据时，此表都会被刷新。
*   `async () => await _restService.GetAllPeople()`——这包含了用于获取远程数据的调用。在我们的例子中，它只是调用（Refit）REST 客户端，该客户端返回人员列表。你可以在此处提供自己的方法，以实现更复杂的逻辑。
*   `(offset) => { ... }`——此方法将决定缓存是否已过期。作为输入参数，你将收到上次缓存更新的`DateTimeOffset`。你可以用它来判断缓存是否已过期。在此示例中，我们将其与当前时间戳进行比较，如果间隔超过 24 小时，则使缓存过期。但你可以根据需要实现任何逻辑。该方法应返回一个布尔值：`true`表示缓存已过期，应获取远程数据；`false`表示当前缓存数据已足够。

还有一个参数可以指定缓存过期的绝对时间点，作为你可能在第三个参数中定义的过期逻辑的补充。

在过期逻辑中，你还可以看到我加入了`Connectivity`插件，以首先判断我们是否有网络连接。如果没有可用连接，我们将只使用缓存数据。

要使用检索到的数据，我们需要订阅此方法。你可以在代码清单 4-10 中看到这一过程。

```csharp
private void LoadPeople()
{
    _backendService.GetPeople().Subscribe((people) =>
    {
        People.Clear();
        foreach (var person in people)
        {
            People.Add(person);
        }
    });
}
```

**代码清单 4-10** 订阅我们的缓存方法

假设这段代码存在于一个视图模型中，并且我们有一个变量`_backendService`，它持有用于检索人员的类的实例。因为`GetPeople`返回一个`IObservable`，我们可以对其使用`Subscribe`方法。

`Subscribe`方法接受一个函数，该函数的输入参数类型与我们在`GetPeople`中指定的类型相同，在本例中是`Person`的集合。当此方法被调用时，我们会清空`People`（一个更全局的集合），然后开始重新填充该集合。这很可能是因为我们要在 UI 的某种列表中显示它。

如果我们只获取到缓存数据，那么只会经过这里一次，而且速度会非常快，因为我们是从本地加载数据。只要缓存中有数据，无论如何都会发生这种情况。因此，用户会看到已经存在于缓存中的数据集。当缓存过期并且我们能够从远程检索到新数据时，我们会再次经过此方法，但这次使用的是新数据。由于操作系统处理 UI 更新的方式，用户几乎不会注意到新数据正在加载。当然，你也可以让数据更新比简单地替换整个集合更智能一些。

`Subscribe`方法返回一个`IDisposable`对象。为避免内存泄漏，请确保在不再需要该可观察对象时将其释放。你可以通过将`Subscribe`方法的返回值捕获到一个变量中来实现，例如：`var subscription = _backendService.GetPeople().Subscribe(…);`，然后在之后释放它，例如：`subscription.Dispose();`。

> **提示**：关于`Akavache`的所有详细内容都可以在项目的 GitHub 页面上找到：[`https://github.com/reactiveui/Akavache`](https://github.com/reactiveui/Akavache)

`Akavache`还有一些其他方法，它们或多或少是用于缓存文件、图像和安全数据的简写形式。这些方法应该很容易理解。

关于`Akavache`缓存，你需要知道一件事：为了不丢失数据，你需要正确关闭缓存存储。虽然这听起来很简单，但在移动设备上可能有点困难，因为你并不总能控制应用的生命周期。解决这个问题的一种方法是将对缓存的访问包装在仓储模式中，并且每次写入缓存时都执行一次正确的关闭操作。关闭操作非常简单，只需一行代码：

```csharp
BlobCache.Shutdown().Wait();
```

**Monkey Cache**

另一个缓存提供程序是`Monkey Cache`。这个插件也非常好，但处理方式略有不同。首先，它有不同的持久化提供程序。你可以选择`SQLite`、`LiteDB`和`FileStore`，如果你愿意，也可以自己实现。



### 持久化提供者与网络弹性

所有这些提供者最终都做同样的事情——持久化数据——但其中一个相对于另一个有一些小优势，主要体现在性能方面。当处理少量数据（大约 50 条记录以下）时，差异可以忽略不计。超过这个数量，事情就开始变得重要了。图 4-4 展示了由 James Montemagno（该插件的作者）本人发布的测试结果截图。

![A469504_1_En_4_Fig4_HTML.jpg](img/A469504_1_En_4_Fig4_HTML.jpg)

**图 4-4** Monkey Cache 不同持久化提供者的测试结果

与`Akavache`不同，在`Monkey Cache`中，你不能选择数据持久化的位置。根据平台不同，数据会保存在特定位置。对于所有平台，这将是本地应用的文件夹。

安装`Monkey Cache`就像安装其他插件一样简单；你可以通过`NuGet`安装它。只需找到名为`MonkeyCache`的包并安装它，同时安装`MonkeyCache.SQLite`、`MonkeyCache.LiteDB`或`MonkeyCache.FileStore`。确保同时在共享项目和平台项目中安装它。

你只需要一行代码进行初始化，在其中声明你的应用程序名称。这可以是任何你自定义的名称，并将用作缓存容器的名称。只需在调用任何其他缓存方法之前调用`Barrel.ApplicationId = " YourAppName";`。

使用这个库相当简单，但正如我之前提到的，你需要比使用`Akavache`时做更多的手动工作。在代码清单 4-11 中，你可以看到一个使用`Monkey Cache`的调用，首先检查是否有可用的缓存数据且未过期。如果缓存数据有效，则返回该数据，否则将从远程获取数据。

```csharp
public async Task<IEnumerable<Person>> GetPeopleAsync() 
{
    if(!Connectivity.NetworkAccess == NetworkAccess.None) 
    {
        return Barrel.Current.Get<IEnumerable<Person>>(key: url);
    }
    if(!Barrel.Current.IsExpired(key: url)) 
    {
        return Barrel.Current.Get<IEnumerable<Person>>(key: url);
    }
    var people = _backendService.GetPeople();
    //Saves the cache and pass it a timespan for expiration
    Barrel.Current.Add(key: url, data: people, expireIn: TimeSpan.FromDays(1));
    return people;
}
```

**代码清单 4-11** 借助 Monkey Cache 检索 Person 数据

这里最大的区别是，`Monkey Cache`不会在需要时立即向用户展示缓存数据同时从远程获取数据。作为开发者，你负责决定数据如何缓存以及如何呈现给用户。

你现在应该能在代码清单 4-11 的代码中看到一些熟悉的内容。首先，我们检查是否有网络连接。如果设备离线，我们总是返回缓存数据。如果在线，则检查缓存数据是否仍然有效。如果有效，返回缓存数据。如果数据已过期，我们从远程获取数据，放入缓存，然后将刚获取的数据返回给用户。

为了方便起见，你当然可以为此创建一些可重用的通用方法。`Monkey Cache`还支持`ETag`以减少网络流量。具体含义我们将在本章稍后学习。

> **提示**  
> 要获取`Monkey Cache`的所有详细信息，请查看 GitHub 页面：[`https://github.com/jamesmontemagno/monkey-cache`](https://github.com/jamesmontemagno/monkey-cache)。

## 网络弹性

一个应用通常不仅仅是运行在设备上的软件。它几乎总是有某种后端来获取或发送数据。这个后端可能远在半个地球之外！由于服务器可以托管在任何地方，应用商店将我们的应用分发到全球各地，你的应用和后端之间可能真的隔着整个世界。

别忘了反过来：我们的用户可能在做最疯狂的事情。高速在空中或陆地上旅行，穿过隧道，甚至乘坐酷炫的电动车进入太空！

这些场景以及更多情况可能导致网络不稳定或完全不可达。作为开发者，我们需要考虑所有这些场景。如果你不这样做，用户可能会认为你的应用不好用。

当然，最简单的解决方案是检查连接是否可用，并根据结果决定做什么。但即使这样做也可能不是 100%准确的。下一个合乎逻辑的步骤是捕获异常，并在发生问题时让用户重试。这当然是一种相当可行且经过验证的方法，但对于大多数场景，作为开发者，你可能最清楚如何处理某些情况。

为了帮助你解决这个问题，有一个名为`Polly`的优秀`NuGet`包。使用这个包，你可以定义某些策略（因此得名），用于处理发生问题时的行为，而不是仅仅要求用户重试。

表 4-1 展示了`Polly`提供的不同策略及其简要描述。

**表 4-1** Polly 的不同策略

| 策略 | 前提 | 别名 | 缓解措施 |
| --- | --- | --- | --- |
| 重试 | 许多故障是暂时的，可能在短暂延迟后自行纠正。 | “也许只是个小故障” | 允许配置自动重试。 |
| 断路器 | 当系统严重故障时，快速失败比让用户/调用者等待更好。保护故障系统免受过载有助于其恢复。 | “如果疼就别做了”或“让系统休息一下” | 当故障超过预设阈值时，断开电路（阻止执行）一段时间。 |
| 超时 | 超过一定等待时间后，成功结果的可能性很小。 | “不要永远等待” | 保证调用者不必等待超过超时时间。 |
| 舱壁隔离 | 当进程故障时，多个失败的调用堆积起来很容易耗尽主机资源（例如线程/CPU）。故障的下游系统也可能导致上游“积压”失败的调用。两者都有风险，即故障进程拖垮更广泛的系统。 | “一个故障不应击沉整艘船” | 将受治理的操作限制在固定大小的资源池中，隔离它们影响其他操作的可能性。 |
| 缓存 | 一定比例的请求可能是相似的。 | “你之前问过这个” | 如果已知，则从缓存提供响应。首次检索时自动将响应存储在缓存中。 |
| 回退 | 事情仍然会失败——计划好当失败发生时你要做什么。 | “优雅降级” | 定义失败时要返回的替代值（或要执行的操作）。 |
| 策略包装 | 不同的故障需要不同的策略；弹性意味着组合使用多种策略。 | “纵深防御” | 允许灵活组合任何这些策略。 |

`Polly`涵盖的内容很多，我无法全部描述。但让我们看一些例子。

### 重试策略

重试策略是不言自明的：你可以根据条件重试请求。

观察代码清单 4-12 中的代码，了解使用`Polly`实现的重试策略示例。

```csharp
private async Task<IEnumerable<Person>> GetPeopleRemote() 
{
    return await Policy
        .Handle<HttpRequestException>(ex => ex.StatusCode != HttpStatusCode.NotFound)
        .WaitAndRetryAsync(
            retryCount: 3,
            sleepDurationProvider: retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)),
            onRetry: (ex, time) => 
            {
                Console.WriteLine($"Something went wrong: {ex.Message}, retrying...");
            })
        .ExecuteAsync(async () => 
        {
            Console.WriteLine($"Trying to fetch remote data...");
            return await _restService.GetPeople();
        });
}
```

**代码清单 4-12** 在重试策略中包装从远程后端获取 People

这段代码乍一看似乎很多，但当你看到所有不同的部分时，其实并不复杂。让我们逐步分析。



代码看起来很多，实际上是因为它是由几个方法链式调用组成的。仔细看，你会看到`Handle`、`WaitAndRetryAsync`和`ExecuteAsync`这几个方法。更令人困惑的是，所有方法都接受一个 lambda 表达式作为参数。所有方法都源自静态类`Policy`。通过`Handle`方法，我们指定此策略要处理哪些类型的异常。我们可以在这里实现一些逻辑，使其更加灵活。在这个例子中，重试仅针对`ApiException`类，并且仅当`ApiException.StatusCode`不是`NotFound`时才会发生。换句话说，所有返回非 404 错误的`ApiException`都会被重试。

这是一个非常强大的功能。试想一下：404 Not Found 错误在重试后恢复的可能性非常低。端点根本不存在，因此重试几次毫无意义。但例如，500 Internal Server Error 可能会在短时间内得到解决，你的代码会突然再次正常工作，而不会用后台发生的任何错误来打扰用户。根据你自己的需求，你可以实现自定义条件来满足你的要求。

然后，`WaitAndRetryAsync`方法告诉策略，它需要对所有出现的异常进行重试。通过参数，你可以指定重试尝试的频率——本例中为三次——以及重试之间的间隔时间。同样，你可以在这里实现自己的逻辑。在这一行——`retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt))`——你可以看到示例代码的逻辑。我们从策略中获取当前的重试尝试次数作为输入参数。利用这个值，我们计算以 2 为底的幂次方秒数。因此，每次尝试将是当前尝试次数的平方：在本例中为 1、4 和 9。你也可以选择在重试之间设置固定的时间间隔。这完全取决于你！

（可选）你可以在每次重试尝试完成时执行自己的逻辑。在清单 4-12 中，你会看到一行向控制台写入内容的代码，每当捕获到异常并调用重试时，就会执行该代码。

在`ExecuteAsync`中，我们编写了最初想要执行的逻辑。在这里，你将看到通过 REST 客户端进行的调用，试图从后端检索数据。我在这里又实现了一行写入控制台的代码。如果发生异常但代码恢复了，你会看到类似图 4-5 所示的内容。

![A469504_1_En_4_Fig5_HTML.jpg](img/A469504_1_En_4_Fig5_HTML.jpg)

**图 4-5** 控制台窗口中的重试输出

如果在指定的重试次数后调用仍然失败，异常仍会被抛出。请考虑到这一点。一种方法是使用`PolicyWrap`，我们稍后会看到。

### Timeout

超时策略顾名思义。你可以将代码包装在超时中，当你的代码在指定的超时时间内未完成时，就会抛出异常。查看清单 4-13 中的代码。

```
return await Policy.TimeoutAsync(30, onTimeoutAsync: (context, timespan, task) =>
{
    Console.WriteLine($"{context.PolicyKey} at {context.OperationKey}: execution timed out after {timespan.TotalSeconds} seconds.");
    return Task.CompletedTask;
})
.ExecuteAsync(async () => await _restService.GetPeople(id));
```

**清单 4-13** Polly 超时策略

在这段代码中，我们再次看到调用 REST 服务以获取人员数据。这次，它被包装在`TimeoutAsync`方法中。第一个参数指定我们最多等待 30 秒。第二个参数允许我们指定一个方法，该方法在方法超时、即将抛出异常之前运行。在本例中，我们向控制台写入一条消息。返回`Task.CompletedTask`是为了防止警告，因为 lambda 是一个异步方法，但我没有等待任何东西。

基本上，这就是它的全部内容。就像重试策略一样，你会看到一个`ExecuteAsync`调用，其中包含我们想要执行的实际代码。

使用超时策略时，还有更多选项可用。最大的特性是能够将其实现为悲观超时或乐观超时。默认策略是乐观策略。使用乐观策略时，你可以使用`CancellationToken`。实现后，你可以允许用户在超时之前取消操作。当然，你也可以通过编程方式实现触发取消操作的触发器。

使用悲观策略时，你可以为通常不支持超时的方法实现超时。此外，在超时之前无法取消。要实现乐观或悲观超时策略，只需将`TimeoutStrategy`枚举中的相应值传入`TimeoutAsync`方法即可。

### PolicyWrap

正如你可以想象的，将我们已经看到的一些策略组合起来可能会很有趣。使用`PolicyWrap`策略，你就可以做到这一点。`PolicyWrap`有几种不同的表示法，它们的作用相同。在清单 4-14 中，你可以看到三行执行相同操作的代码。

```
Policy.Wrap(fallback, waitAndRetry, breaker).Execute(action);
fallback.Wrap(waitAndRetry.Wrap(breaker)).Execute(action);
fallback.Wrap(waitAndRetry).Wrap(breaker).Execute(action);
```

**清单 4-14** PolicyWrap 的不同表示法

在这段代码中，像`waitAndRetry`、`breaker`和`fallback`这样的变量持有同名策略的实例。然后在`Execute`方法中，插入你实际想要运行的代码。你需要两个或更多策略才能使用`PolicyWrap`。

当使用多个策略时，问题就来了：执行和错误是如何处理的？使用`PolicyWrap`时，所有策略都像层一样工作。每个策略都被包装在下一个策略中，直到到达最后一个策略，该策略执行`Execute`方法中的实际逻辑。阅读代码时，策略是从左到右包装的。在清单 4-14 的示例中，`breaker`执行代码，并被包装在`waitAndRetry`中，而`waitAndRetry`又被包装在`fallback`中。当代码执行并失败时，它将执行策略规定的任何操作，如果策略耗尽，它将向上冒泡到包装它的策略。

对于这个例子，会发生以下情况：

*   `fallback`是外部策略，会将执行传递给`waitAndRetry`
    *   `waitAndRetry`会将其传递给`breaker`
        *   `breaker`是最内层的策略，除非断路器打开，否则会执行代码
        *   执行的代码成功，返回其结果，或抛出错误
        *   `breaker`会根据策略配置更新其状态
    *   `waitAndRetry`会在发生故障时等待并重试，在重试尝试耗尽时完全失败，或者在成功时返回
*   `fallback`会将结果替换为回退值，或者在成功时返回结果

如前所述，在这里处理所有策略及其选项可能太多了。我邀请你亲自尝试其余的策略，看看你能想出什么。

**提示** 像当今许多软件包一样，Polly 也可以在 GitHub 上找到。在此处查看有关此项目的所有详细信息：[`https://github.com/App-vNext/Polly`](https://github.com/App-vNext/Polly)



### 条件性 HTTP 请求

另一个值得注意的优化可以通过条件性 HTTP 请求来实现。条件性 HTTP 请求是一种根据特定标头值以不同方式执行的请求。

条件性 HTTP 请求主要分为两类：

- 对于安全方法（如通常用于检索数据的 `GET`），条件请求可用于仅在数据比先前检索到的版本更新时才发送回数据。这可以节省带宽，在移动设备上尤其有用。
- 对于非安全方法（如通常用于发送或更新数据的 `POST`），条件请求可用于检查所发送数据的完整性。

为了进一步说明安全方法和非安全方法——安全方法是指不会改变服务器状态的 HTTP 动词。它们仅检索数据供客户端使用。非安全方法则相反——它们会修改服务器上的数据。

在本节中，我们只关注安全方法，因为我们主要关心的是节省带宽。

涉及条件性 HTTP 请求的不同标头包括：

- `If-Match`——当请求和服务器上的 `ETag`（一种哈希值，稍后会详细介绍）匹配时，请求会产生结果。
- `If-None-Match`——当请求和服务器上的 `ETag` 不匹配时，请求会产生结果。
- `If-Modified-Since`——当服务器上的日期晚于请求中的值时，请求会产生结果。
- `If-Unmodified-Since`——当服务器上的日期早于或等于请求中的日期时，请求会产生结果。
- `If-Range`——类似于 `If-Match` 和 `If-Unmodified-Since`，但只能有一个 `ETag` 或一个日期（而其他标头可以有多个）。如果条件匹配，您将只检索到相关的部分结果。如果条件不匹配，您将检索到完整内容。

如果服务器返回结果，将返回 HTTP 200 OK 状态码。如果这些标头的条件满足，并且服务器决定无需传输数据，您将收到一个 HTTP 304 Not Modified 状态码，响应体为空，从而节省了检索已有结果的带宽。`If-Range` 是个例外，当条件满足时，它会返回 206 Partial Content，否则返回包含完整内容的 200 OK。

我已经多次提到 `ETag` 这个术语，现在让我解释一下它是什么。`ETag` 代表实体标签（Entity Tag）。基本上，它是一个唯一标识您所请求数据的哈希值。HTTP 规范没有规定它应该是什么类型的哈希值（MD5、SHA-1 等）或如何组成。这完全由您决定，只要生成的哈希值对于该数据是唯一的即可。

为了给您一个具体的例子，我将展示如何使用 `If-None-Match` 标头，这与移动应用最为相关。

缓存数据的流程如下：

- 应用首次向服务器发起请求。
- 服务器返回请求的数据以及一个 `ETag` 标头。
- 应用将 `ETag` 与数据来源的端点一起保存。
- 下次请求同一端点时，应用会在请求中添加一个 `If-None-Match` 标头，其中包含之前保存的 `ETag` 哈希值。
- 服务器将应用传入的哈希值与从请求数据计算出的哈希值进行比较。如果哈希值相等，则不会将数据发送回应用。而是返回一个 HTTP 304 Not Modified，响应体为空。如果哈希值不同，则说明某些内容已更改，并将完整数据返回给应用。

此解决方案的实现需要在客户端应用程序（我们的应用）和后端应用程序上进行。在客户端，我们必须创建某种键/值存储，其中键是我们请求数据的端点，值是服务器返回的 `ETag` 哈希值。

请看代码清单 4-15 中的代码，它展示了一个自定义 `HttpClient` 的实现，用于处理传入的 `ETag` 和传出的 `If-None-Match` 标头。在像 `HttpClient` 这样的中心位置执行此操作是合理的，这样它将自动适用于所有传入和传出的请求。

```
public class EtagHttpClientHandler : HttpClientHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
    {
        // 在调用基类之前的所有操作都是请求处理
        try
        {
            // 检查我们是否有此端点的 ETag，并将其添加到请求中
            var etag = await BlobCache.LocalMachine.GetObject<string>(request.RequestUri.ToString());
            if (!string.IsNullOrWhiteSpace(etag))
            {
                request.Headers.IfNoneMatch.Clear();
                request.Headers.IfNoneMatch.Add(new EntityTagHeaderValue(etag));
            }
        }
        catch
        {
            // 有意留空，如果找不到键，Akavache 会抛出异常
        }

        // 执行实际的网络调用
        var responseMessage = await base.SendAsync(request, cancellationToken).ConfigureAwait(false);

        // 在这里我们可以处理响应
        if (responseMessage.IsSuccessStatusCode)
        {
            // 如果响应中提供了 ETag，则将其缓存以供将来请求使用
            if (!string.IsNullOrWhiteSpace(responseMessage.Headers.ETag?.Tag))
                await BlobCache.LocalMachine.InsertObject(responseMessage.RequestMessage.RequestUri.ToString(), responseMessage.Headers.ETag?.Tag);
        }

        return responseMessage;
    }
}
```

*清单 4-15 从 HttpClient 处理 ETag 和 If-None-Match 标头*

所有繁重的工作都在 `SendAsync` 方法中完成。每当向服务器发送请求时，都会调用此方法。如代码注释中所述，在调用基类之前的所有操作都是在实际请求发送之前进行的。这是您可以丰富传出请求的地方。在我们的例子中，我们检查缓存（使用 Akavache 实现）以查看是否有可用的哈希值。如果有，则将其附加到 `If-None-Match` 标头中。

然后执行实际的网络调用，当我们得到（成功的）结果返回时，我们检查其中是否有 `ETag` 标头，并将其保存到缓存中。

> **提示**  
> 清单 4-15 和 4-16 中的代码是示例项目的一部分，可在以下网址获取：[`https://github.com/jfversluis/AirplaneModeProof/tree/master/AirplaneModeProof.Api/Middleware`](https://github.com/jfversluis/AirplaneModeProof/tree/master/AirplaneModeProof.Api/Middleware)。该仓库包含服务器和客户端应用程序的工作示例。为了全面理解所有部分如何协同工作，查看该仓库可能会有所帮助。它还包含了本章中我们看到的其他概念的示例。

在服务器端，实现方式取决于您为后端使用的技术。清单 4-16 中显示的代码展示了 ASP.NET Core 的所谓中间件。中间件是一段注册在请求/响应管道中的代码，可用于丰富请求和/或响应。要了解如何注册和使用这段中间件，请查看上一条提示中提到的仓库。

其概念与我们刚才看到的 `HttpClient` 非常相似。

```
public class ETagMiddleware
{
    private readonly RequestDelegate _next;

    public ETagMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var response = context.Response;
        var originalStream = response.Body;

        using (var ms = new MemoryStream())
        {
            response.Body = ms;

            await _next(context);

            // ...（中间件逻辑的其余部分）
        }
    }
}
```


```csharp
Body = ms; await _next(context); if (IsEtagSupported(response)) { string checksum = CalculateChecksum(ms); response.Headers[HeaderNames.ETag] = checksum; if (context.Request.Headers.TryGetValue(HeaderNames.IfNoneMatch, out var etag) && checksum == etag) { response.StatusCode = StatusCodes.Status304NotModified; return; } } ms.Position = 0; await ms.CopyToAsync(originalStream); } } private static bool IsEtagSupported(HttpResponse response) { if (response.StatusCode != StatusCodes.Status200OK) return false; // 20kb 长度限制并非基于科学依据，可随意更改 if (response.Body.Length > 20 * 1024) return false; if (response.Headers.ContainsKey(HeaderNames.ETag)) return false; return true; } private static string CalculateChecksum(MemoryStream ms) { string checksum = ""; using (var algo = SHA1.Create()) { ms.Position = 0; byte[] bytes = algo.ComputeHash(ms); checksum = $"\"{WebEncoders.Base64UrlEncode(bytes)}\""; } return checksum; } }
```

**清单 4-16** 从 ASP.NET Core 中间件计算 ETag 值

此处的魔法发生在 `InvokeAsync` 方法中。我们在此检查是否支持 `ETag` 标头。如果支持，则根据响应正文计算一个简单的 SHA1 哈希值。在类的底部有一个小辅助方法用于计算 SHA1 哈希值。

仅此而已。在图 4-6 中，您可以看到两个实现此功能的请求。在上方的屏幕中，发送的请求没有 `If-None-Match` 标头，您只会看到服务器以 `ETag` 标头响应。

在下方的屏幕中，客户端的 `If-None-Match` 标头与服务器的 `ETag` 相同，因此服务器以 HTTP 304 响应（屏幕截图中不可见）。

![A469504_1_En_4_Fig6_HTML.jpg](img/A469504_1_En_4_Fig6_HTML.jpg)

**图 4-6** 带有 ETag 和 If-None-Match 标头的两个请求

我们之前看到的 Monkey Cache 插件内置了对使用 `ETag` 值的支持。

另一个值得关注的事情是实现 GZip/Deflate。这基本上是对请求内容进行压缩，并在另一端解压缩。本书不涉及具体实现。

> **提示**  
> 如果您想更深入地了解条件 HTTP 请求，请查看 Mozilla 的文档：[`https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests)

### 敏感数据

除了传输数据和优化传输之外，还有敏感数据的问题。几乎每天都有某种数据泄露的新闻。作为开发者，了解什么是敏感数据以及如何正确存储和传输它正变得越来越重要。

在本节中，我们将学习如何正确保存敏感数据，以及安全传输数据所需了解的知识。安全数据可以是任何内容。最明显的是用户名、密码、OAuth 令牌和其他类型的凭据。但任何您认为敏感的数据都应安全保存。尤其是在 GDPR 等隐私法规下，可能值得仔细检查您所保存数据的安全性。

### 存储敏感数据

有几种解决方案可以安全地存储数据。每个平台——至少是 iOS、Android 和 UWP——都有一个专用的安全数据存储区。在 iOS 上，数据将保存在钥匙串中；在 Android 上，保存在密钥库中；在 UWP 上，则有 `DataProtectionProvider`。

多个插件已实现在 Xamarin.Forms 中将数据保存到各自安全存储区的功能。我们之前见过的 Akavache 实际上就是其中之一。但既然我们已经见识过它的实际应用，让我们看看另一种选择。这个替代插件我们之前也见过，它就是 `Xamarin.Essentials`！

要设置安全存储，iOS 需要进行一些特定于平台的设置。

您需要启用钥匙串授权，并为应用程序的捆绑标识符添加一个钥匙串访问组。为此，请打开 `Entitlements.plist` 文件，找到钥匙串授权并启用它。剩下的工作将由系统自动完成。然后进入您的 iOS 项目属性，在 iOS 捆绑包签名下将自定义授权设置为 `Entitlements.plist` 文件。

现在，只需在所有项目中安装 `Xamarin.Essentials` NuGet 包，我们就可以开始使用它了。在清单 4-17 的代码中，您可以看到 Essentials 库安全部分的所有方法。我添加了注释来解释每个方法的作用。

```csharp
// 向安全密钥库添加一个值。第一个参数是键，第二个参数是值。
await SecureStorage.SetAsync("oauth_token", "secret-oauth-token-value");

// 通过键从存储中检索值
var oauthToken = await SecureStorage.GetAsync("oauth_token");

// 通过键从密钥库中移除值
SecureStorage.Remove("oauth_token");

// 清除与您的应用关联的整个密钥库
SecureStorage.RemoveAll();
```

**清单 4-17** 在 Xamarin.Essentials 中处理安全数据的方法

> **提示**  
> 请在 Microsoft Docs 网站上阅读有关 `Xamarin.Essentials` 安全存储部分的所有详细信息：[`https://docs.microsoft.com/en-us/xamarin/essentials/secure-storage`](https://docs.microsoft.com/en-us/xamarin/essentials/secure-storage)

### 安全传输数据

这部分实际上非常简单：确保您只连接 HTTPS 资源。在 iOS 上，自 iOS 9 起，Apple 默认强制要求这样做。由于世界尚未完全跟上这一步伐，有一种变通方法，但我不建议使用。如果您同时控制应用和后端，请花些时间安装证书以确保连接安全。同时，请确保正确操作，不要以任何方式绕过证书的有效性或完整性。Android（目前）并未强制执行此类要求。

不久前，SSL 证书还相当昂贵，但现在借助 Let's Encrypt 服务，您可以免费且自动化地获取证书。这意味着没有理由不实施它并保护所有内容！

如果不使用安全连接，您的应用容易受到各种攻击。恶意人员可能能够更改您应用中的内容或窃取用户数据。如果发生这种情况并被曝光，人们不仅会停止使用您的应用并阻止其他用户安装它，您甚至可能根据当地法律面临刑事指控。我认为这足以成为您竭尽全力防止这种情况发生的理由。

如果您确实需要绕过 iOS 的安全连接要求，例如因为后端不在您自己的管理范围内，您可以在 `info.plist` 文件中使用一些键。

最好的做法是为单个域添加例外。您可以将一个（或多个）域从安全连接要求中排除。仅排除少数几个域是您能做的最佳选择，因为它能使您的应用尽可能安全。

在清单 4-18 中，您可以看到一个简洁的示例，其中允许 `example.com` 域在不使用安全连接的情况下加载数据。

```xml
NSAppTransportSecurity
  NSExceptionDomains
    example.com
      NSIncludesSubdomains
```

**清单 4-18** 允许 example.com 域不安全地加载数据

您可以通过添加清单 4-19 中的键来完全禁用加载安全数据的要求。

```xml
NSAppTransportSecurity
  NSAllowsArbitraryLoads
```

**清单 4-19** 允许所有数据不安全地加载

请注意，在实现清单 4-19 中的代码时，如果您没有充分的理由禁用此功能，Apple 可能会拒绝您的应用上架。


### 注意

要详细了解 `info.plist` 键的所有细节，请参阅 Apple 文档：[`https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW33`](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW33)

如前所述，Android 目前对此没有任何要求。目前尚不清楚 Google 是否会强制执行此类规定。不过，请务必尽可能确保安全。

## 融会贯通

你可能已经注意到，我在本章中穿插结合了一些概念。因为这一切都与网络和一点安全性有关，你可以将一些零散的知识点整合起来，让你的应用更加健壮。

例如，检查是否存在活跃网络连接的功能与缓存机制配合得很好。再加上 Polly 的介入，你可以预测某些错误并处理它们，而用户完全无需知晓。

每个应用都不同，因此这完全取决于你的需求以及你愿意在这些解决方案上投入的时间，但我建议你多尝试一下。看看哪些概念可以组合在一起，以及它们如何在你自己的项目结构中发挥作用。从小处着手，每次迭代增加一个概念。随着时间的推移，你自然会形成一套模式，优雅地处理网络调用，使你的应用更稳定、更健壮，用起来也更得心应手。

## 总结

在本章中，我们了解了与网络和一点安全性相关的所有内容。我们学习了如何连接 REST API，以及如何使用 Refit 和 RestSharp 等库以最少的代码量实现连接。

此外，节省带宽是移动端的一个重要因素。不仅如此，在节省带宽的同时，我们还能提升用户体验。通过实现缓存，我们只在认为需要时才检索数据，并有可能在后台更新数据的同时向用户展示数据。

设备会随用户去到任何地方，这意味着可能会穿越荒芜之地、乘坐穿越隧道的高速列车，甚至可能乘坐昂贵的太空跑车。这意味着网络连接可能并非始终可用，或者至少并非始终稳定。因此，我们需要像 `Xamarin.Essentials` 和 Polly 这样的库来检查我们是否有网络连接，并能够优雅地从某些网络错误中恢复。通过这样做，我们的用户可能永远不会注意到出了问题，并且会对我们应用的质量更加满意。

此外，我们还了解了如何将某些数据存储在安全存储中，我向你展示了一个小技巧，通过使用条件 HTTP 请求来节省更多带宽，以及所有这些如何在你自己的项目中协同工作。

在下一章中，我们将探讨一些常见的应用业务概念，例如扫描条形码、显示 PDF 等。

# 5. 业务应用概念

虽然本章中的许多解决方案适用于任何类型的应用，但这些是在业务环境中开发应用时会遇到的常见场景。这意味着在企业环境中开发应用，质量要求会更高一些。

在本章中，我们将了解如何显示 PDF 文件、扫描条形码，以及在通过 App Center 发布应用后如何掌握用户的行为。

此外，我们还将探讨应用版本控制的可能性及其重要性。最后，我们来看看本地化。翻译你的应用确实有助于提高其采用率。虽然英语可以让你的应用面向广泛的受众，但仍有许多国家不以英语为教学语言，或者人们只是更喜欢使用母语应用。

## 显示 PDF 文件

PDF 仍然是传输和显示文档最常用的格式之一。然而，这并非总能得到广泛支持，Xamarin.Forms 也是如此。

如果你有能力或愿意承担费用，可以使用第三方控件库，例如 Syncfusion 的库。它们提供了一个开箱即用的 PDF 查看器，非常易于实现，并提供了你可能需要的所有功能。

如果这不是一个选项，那么让我向你展示如何自己实现一个 PDF 查看器。为此，我们需要在共享项目以及平台项目中实现代码。我将描述如何在 Android 和 iOS 上实现，因为它们是我们的主要平台。你应该能够使用以下技术使其适用于 UWP 以及其他可能的平台。

### 共享项目

共享项目中的实现相当简单。为了显示 PDF 文件，我们将使用一个自定义控件。尽管这个自定义控件并不会非常“自定义”。它只是对默认的 Xamarin.Forms `WebView` 的继承。

这是必需的，这样我们就可以为其创建一个自定义渲染器，我们在不同平台上都需要这个渲染器。

要创建我们的“自定义”控件，只需使用代码清单 5-1 中的代码。

```
public class PdfWebView : WebView { }
```

*代码清单 5-1 自定义 PDF 控件*

定义控件后，你可以直接在代码中使用此控件，或者在 XAML 中使用，如代码清单 5-2 所示。

```
<local:PdfWebView />
```

*代码清单 5-2 在 XAML 中使用自定义 PDF 控件*

重要的是要知道，当我们在 Android 上实现检索 PDF 的代码时，我们会先将其下载到本地，然后显示给用户。在 iOS 上则不需要这样做。我将在接下来的 iOS 和 Android 部分向你解释原因。

为了能够将文件下载到本地，我们需要一个依赖服务。在共享代码中，我们必须定义一个接口。在代码清单 5-3 中，你可以看到我是如何定义它的。

```
public interface ILocalFileProvider
{
    Task SaveFileToDisk(Stream stream, string fileName);
}
```

*代码清单 5-3 下载 PDF 文件的接口*

此方法的实现会将 PDF 文件流保存到磁盘，并返回文件保存位置的本地路径。

目前，这就是共享代码中所需的所有内容。我们稍后需要回到这里来指定要使用哪个 PDF 文件。

### iOS 项目

在 iOS 上显示 PDF 实际上相当简单。iOS 上的 Web 控件支持 PDF 文件，因此你只需为其提供正确的路径或 PDF 的直接在线 URL，它就会很好地显示出来。

首先，让我们看看在 iOS 上渲染我们的自定义 `PdfWebView` 控件所需的自定义渲染器。代码见代码清单 5-4。

```
[assembly: ExportRenderer(typeof(PdfWebView), typeof(PdfWebViewRenderer))]
namespace pdfjs.iOS.CustomRenderers
{
    public class PdfWebViewRenderer : WebViewRenderer
    {
        protected override void OnElementChanged(VisualElementChangedEventArgs e)
        {
            base.OnElementChanged(e);
            if (NativeView != null && e.NewElement != null)
            {
                var pdfControl = NativeView as UIWebView;
                if (pdfControl == null) return;
                pdfControl.ScalesPageToFit = true;
            }
        }
    }
}
```

*代码清单 5-4 iOS 上 PdfWebView 的自定义渲染器*

实际上，这个渲染器存在的唯一原因是我们需要设置原生 Web 视图上的 `ScalesPageToFit` 属性。通过这样做，我们允许用户在 PDF 文件上进行缩放。

如果你希望先将 PDF 下载到本地，你还需要实现一个依赖服务。我们在第 1 章中学习了如何使用依赖服务。

正如我提到的，在 iOS 上这不是绝对必要的，但你可能有理由这样做。在服务中，你实现了我们之前在共享代码中看到的 `ILocalFileProvider`。

在代码清单 5-5 中，你可以看到



# 排版后的内容

在`html#PC5`中，你可以看到它在 iOS 项目中的实现方式。

```
[assembly: Dependency(typeof(LocalFileProvider))]
namespace pdfjs.iOS.PlatformSpecifics
{
    public class LocalFileProvider : ILocalFileProvider
    {
        private readonly string _rootDir = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Personal), "pdfjs");

        public async Task SaveFileToDisk(Stream stream, string fileName)
        {
            if (!Directory.Exists(_rootDir))
                Directory.CreateDirectory(_rootDir);

            var filePath = Path.Combine(_rootDir, fileName);

            using (var memoryStream = new MemoryStream())
            {
                await stream.CopyToAsync(memoryStream);
                File.WriteAllBytes(filePath, memoryStream.ToArray());
            }

            return filePath;
        }
    }
}
```

*清单 5-5 在 iOS 上实现用于下载 PDF 文件的依赖服务*

通过实现上述代码，iOS 部分就完成了。接下来我们看看如何在 Android 上实现相同的概念。

### Android 项目

对于 Android（以及其他可能的平台），显示 PDF 会稍微困难一些。在撰写本文时，它们没有内置的控件。由于不想自己编写完整的 PDF 解析器，我想出了一个不同的解决方案。

有一个名为`PDF.js`的库，它是由 Mozilla 创建的用于显示 PDF 文件的 JavaScript 框架。通过将其加载到 WebView 中并指向一个（本地）PDF 文件，我们可以轻松地向用户显示 PDF 文件。

> **提示**
> 你也可以将`PDF.js`用于你的 Web 应用程序或其他任何需要显示 PDF 文件且有 Web 浏览器可用的解决方案。所有信息请访问其网站：[`https://mozilla.github.io/pdf.js/`](https://mozilla.github.io/pdf.js/)。

首先，访问`PDF.js`的网站（[`https://mozilla.github.io/pdf.js/`](https://mozilla.github.io/pdf.js/)）并下载最新版本。将其添加到你的 Android 项目的`Assets`文件夹下。最终的文件夹结构应如图 5-1 所示。

![A469504_1_En_5_Fig1_HTML.jpg](img/A469504_1_En_5_Fig1_HTML.jpg)

*图 5-1 PDF.js 库的文件夹结构和生成操作*

在你的`Assets`文件夹下创建一个`pdfjs`文件夹，然后将你下载的`PDF.js`版本中的`build`和`web`文件夹放入其中。同样在图 5-1 中可以看到，需要将`pdfjs`文件夹下每个文件的“生成操作”设置为`AndroidAsset`。

完成此操作后，就该为 Android 实现依赖服务了。你可以在清单 5-6 中看到具体实现。

```
[assembly: Dependency(typeof(LocalFileProvider))]
namespace pdfjs.Droid.PlatformSpecifics
{
    public class LocalFileProvider : ILocalFileProvider
    {
        private readonly string _rootDir = Path.Combine(Android.OS.Environment.ExternalStorageDirectory.Path, "pdfjs");

        public async Task SaveFileToDisk(Stream pdfStream, string fileName)
        {
            if (!Directory.Exists(_rootDir))
                Directory.CreateDirectory(_rootDir);

            var filePath = Path.Combine(_rootDir, fileName);

            using (var memoryStream = new MemoryStream())
            {
                await pdfStream.CopyToAsync(memoryStream);
                File.WriteAllBytes(filePath, memoryStream.ToArray());
            }

            return filePath;
        }
    }
}
```

*清单 5-6 在 Android 上实现用于下载 PDF 文件的依赖服务*

你可能注意到这个实现与 iOS 非常相似。我们需要在 iOS 和 Android 上都实现它的原因是，确定磁盘上正确位置的调用会因平台而异。

为了能够从本地路径下载和读取文件，请确保已在 Android 应用中设置了`READ_EXTERNAL_STORAGE`和`WRITE_EXTERNAL_STORAGE`权限。

最后，让我们再回到共享项目一次。

## 显示 PDF 文件

回到我们的共享项目，现在我们需要设置自定义控件的`Source`属性来显示 PDF。

为了演示的目的，我将简单地从页面的代码隐藏中将 PDF 连接到我们的自定义控件。

在实际应用（尤其是企业级场景）中，你可能正在使用 MVVM 或类似的架构模式。概念保持不变，只是设置属性的方式会略有不同。

让我向你展示代码隐藏中的代码并逐步解释。如清单 5-7 所示。

```
public partial class pdfjsPage : ContentPage
{
    public pdfjsPage(string url)
    {
        InitializeComponent();

        var localPath = string.Empty;

        if (Device.RuntimePlatform == Device.Android)
        {
            var dependency = DependencyService.Get<ILocalFileProvider>();

            if (dependency == null)
            {
                DisplayAlert("Error loading PDF", "Computer says no", "OK");
                return;
            }

            var fileName = Guid.NewGuid().ToString();

            // Download PDF locally for viewing
            using (var httpClient = new HttpClient())
            {
                var pdfStream = Task.Run(() => httpClient.GetStreamAsync(url)).Result;
                localPath = Task.Run(() => dependency.SaveFileToDisk(pdfStream, $"{fileName}.pdf")).Result;
            }

            if (string.IsNullOrWhiteSpace(localPath))
            {
                DisplayAlert("Error loading PDF", "Computer says no", "OK");
                return;
            }
        }

        if (Device.RuntimePlatform == Device.Android)
            PdfView.Source = $"file:///android_asset/pdfjs/web/viewer.html?file={WebUtility.UrlEncode(localPath)}";
        else
            PdfView.Source = url;
    }
}
```

*清单 5-7 在自定义控件中加载 PDF 文件*

这里似乎发生了很多事情。从上到下依次是：我们检查应用是否在 Android 上运行。如果是，则使用我们实现的依赖服务将文件下载到本地。其中包含一些错误处理，但在正常路径下，PDF 文件会被下载并保存以供查看。

然后，在接近末尾处，我们再次检查当前运行应用的平台。对于 Android，你会看到我设置了一个特殊的 URL。通过该 URL，我指向`PDF.js`库并打开本地的`viewer.html`文件。对于那个 HTML 页面，我可以通过`file`查询参数提供下载的 PDF 文件的本地路径。

如果我们在 iOS 上运行，我们只需将控件的`Source`设置为 PDF 文件的 URL。在 iOS 上，你可以直接这样显示远程 PDF 文件。如果你选择也在 iOS 上本地下载 PDF 文件，只需移除`if`语句，让 Android 和 iOS 都指向本地的`PDF.js` URL 即可。

> **注意**
> 如果你需要一个显示 PDF 的工作示例，请查看我创建的示例项目。该示例仓库使用了与本章完全相同的代码。仓库地址：[`https://github.com/jfversluis/pdfjs`](https://github.com/jfversluis/pdfjs)。

## 扫描条形码

条形码仍然非常普遍地存在于我们的日常生活中。它是一种快速简便地存储和读取信息或在物体上显示唯一标识符的方式。因此，在应用中扫描条形码是一个经常被要求的功能，这并不令人惊讶。

虽然移动设备通常不专门用于扫描条形码，但由于其出色的摄像头，它们非常适合这项任务。在本节中，我们将探讨如何在自己的应用中实现条形码扫描器。

为了实现这一点，我将使用`ZXing`库，该库也有适用于 Xamarin 和 Xamarin.Forms 的绑定。`ZXing`（名称来源于 Zebra Crossing）是一个允许你扫描条形码以及生成条形码的库。作为替代方案，还有`Scandit`库，但本书不会对其进行介绍。其基本功能是相同的：扫描条形码。

对于这个示例，我们将使用 Xamarin.Forms 应用，但`ZXing`库也适用于传统的 Xamarin 应用。



### ZXing 条码格式与集成

### 支持的条码格式

ZXing 支持以下条码格式：

- `AZTEC`
- `CODABAR`
- `CODE_39`
- `CODE_93`
- `CODE_128`
- `DATA_MATRIX`
- `EAN_8`
- `EAN_13`
- `ITF`
- `MAXICODE`
- `PDF_417`
- `QR_CODE`
- `RSS_14`
- `RSS_EXPANDED`
- `UPC_A`
- `UPC_E`
- `UPC_EAN_EXTENSION`
- `MSI`
- `PLESSEY`
- `IMB`

### 安装 ZXing

将 ZXing 添加到你的应用就像在项目中安装 NuGet 包一样简单。请记住在所有项目中安装该包：共享代码项目以及平台项目。你要找的包是 `ZXing.Net.Mobile`。当为 Xamarin.Forms 开发时，你需要使用 `ZXing.Net.Mobile.Forms` 包。在撰写本文时，安装特定于 Forms 的包并不会在 Android 上安装所需的常规包。在你的 Android 项目中，请手动将 `ZXing.Net.Mobile` 包与 `ZXing.Net.Mobile.Forms` 包一起安装。

你还需要添加使用摄像头和手电筒的正确权限，以及一小段初始化代码。让我向你展示在不同平台上的操作方法。

### iOS

在你的 iOS 项目的 `AppDelegate.cs` 文件中，在 `FinishedLaunching` 方法中添加以下代码行：

```
ZXing.Net.Mobile.Forms.iOS.Platform.Init();
```

此外，你需要在 `info.plist` 文件中添加正确的键，以请求摄像头的相应权限。在撰写本文时，你需要在 `info.plist` 文件中添加清单 5-8 中的条目。

```
NSCameraUsageDescription 我们需要使用您的摄像头来扫描条码
清单 5-8 在 iOS 中获取摄像头权限的 Info.plist 键
```

现在，iOS 方面的设置应该已经完成了。

### Android

对于 Android，操作基本相同，但稍微复杂一些。在 `MainActivity.cs` 文件的 `OnCreate` 方法中，添加以下代码行：

```
ZXing.Net.Mobile.Forms.Android.Platform.Init();
```

为了适应较新 Android 版本中的新权限模型，你还需要添加清单 5-9 中的代码。这段代码也需要放在 `MainActivity.cs` 文件中。

```
public override void OnRequestPermissionsResult(int requestCode, string[] permissions, Permission[] grantResults)
{
    global::ZXing.Net.Mobile.Android.PermissionsHandler.OnRequestPermissionsResult (requestCode, permissions, grantResults);
}
清单 5-9 Android 的新权限模型
```

使用这段代码，摄像头权限将根据需要被请求。为了同时支持较旧的 Android 版本，你需要在 Android 清单文件中添加权限。安装 ZXing 库时，摄像头权限应该已经为你包含在内。如果你还想使用手电筒，你需要在 Android 项目的某个命名空间声明之上添加此属性。通常将其放在 `MainActivity.cs` 文件顶部是合理的。示例见清单 5-10。

```
[assembly: UsesPermission (Android.Manifest.Permission.Flashlight)]
namespace MyApp.Droid
{
    public class MainActivity : FormsAppCompatActivity
    {
        // 你的代码...
    }
}
清单 5-10 向你的 Android 应用添加手电筒权限
```

如果摄像头权限没有自动添加，你可以按照此处所示的方式添加，只需将 `flashlight` 替换为 `camera` 即可。

你也可以直接将权限添加到 `Properties` 文件夹下的 `AndroidManifest.xml` 文件中。你可以在清单 5-11 中看到一个示例 `AndroidManifest.xml` 文件，其中包含了摄像头和手电筒权限。

```
清单 5-11 向 AndroidManifest.xml 文件添加 Android 权限
```

程序集属性所做的唯一事情就是在编译时生成这些代码行。

你选择哪种方式添加权限并不重要，结果都是一样的。不过，不要同时添加两者，因为这会导致权限被多次声明的错误。还有一个用于 `AndroidManifest.xml` 文件的可视化编辑器，允许你简单地勾选摄像头和手电筒复选框。

对于 Android，这就是全部操作了。

#### UWP

在主页的构造函数中，只需添加以下代码行：

```
ZXing.Net.Mobile.Forms.WindowsUniversal.ZXingScannerViewRenderer.Init();
```

这应该位于 `MainPage.xaml.cs` 文件中。确保在 UWP 清单文件中启用 `webcam` 权限，以便能够使用摄像头。

**提示：** 适用于 Xamarin 的 ZXing 库的项目网站可以在这里找到：[`https://github.com/Redth/ZXing.Net.Mobile`](https://github.com/Redth/ZXing.Net.Mobile)。

现在我们已经知道如何在应用中安装和设置 ZXing 库，是时候看看如何开始使用它了。

### 实现条码扫描

扫描条码可以通过两种方式完成：单次扫描或连续扫描。使用第一种选项，你会显示一个打开摄像头的页面，扫描一个条码并对结果进行处理。在连续模式下，你可以一个接一个地持续扫描条码，并对传入的结果进行处理，例如将它们添加到后台的列表中。

所有功能既可以在代码中实现，也可以在支持数据绑定的 XAML 中实现。我将展示使用 XAML 的示例代码，因为我非常喜欢它。实现可扫描条码视图的最简单方法是使用 `ZXingScannerPage` 对象。通过创建该类型的页面并导航到它，你将获得一个全屏的条码扫描界面。该页面会显示一个覆盖层，使其看起来像条码扫描器。你可以在图 5-2 的截图中看到它。

![A469504_1_En_5_Fig2_HTML.jpg](img/A469504_1_En_5_Fig2_HTML.jpg)

**图 5-2** iOS 上 `ZXingScannerPage` 的示例

在清单 5-12 的代码中，你可以看到设置页面并开始扫描条码所需的所有代码。请注意，你的代码隐藏文件也需要继承自 `ZXingScannerPage`。`Handle_OnScanResult` 的实现我们稍后会看到。

```
清单 5-12 ZXingScannerPage 的代码
```

不过，你也可以自定义视图。你可以为此使用 `ZXingScannerView` 对象。这个类可以嵌套在任何其他布局元素中。这样，你就可以将条码扫描器集成到你可能想要创建的任何自定义视图中。为了演示这一点，请看清单 5-13 中的代码，它展示了一个由三个块组成的布局，其中只有中间块会显示摄像头图像并扫描条码。

```
清单 5-13 使用 ZXingScannerView 的自定义布局
```

虽然这个布局在视觉上并不吸引人，但它确实向你展示了如何将条码扫描器集成到你的设计中的任何位置。它的行为就像你习惯使用的任何其他视觉元素一样。

为了捕获条码扫描的结果，我在清单 5-12 和清单 5-13 的代码中使用了一个事件。每当你将摄像头对准条码时，该事件就会被触发，你将收到关于检测到的条码的数据。

如果你想使用像 MVVM 这样的设计模式，你可能希望避免使用事件。不用担心，使用 ZXing 库也可以做到这一点。有可绑定的属性和命令可供你从视图模型中使用。

为了完成条码扫描这一部分，让我向你展示示例代码中代码隐藏文件里的代码，用于处理条码扫描的结果。你可以在清单 5-14 中看到它。



```csharp
public void Handle_OnScanResult(Result result) { Device.BeginInvokeOnMainThread(async () => { await DisplayAlert("Scanned result", result.Text, "OK"); }); }
```

*列表 5-14 处理扫描结果*

你可以看到传入了一个 `Result` 对象，其中包含了条码扫描操作的所有详细信息。通过 `Text` 属性，你可以获取扫描到的值。还有其他属性可以告诉你有关方向和条码格式等信息。

当然，如果你使用像 MVVM 这样的架构模式，就不应该使用事件。为此，这里提供了可绑定的属性和命令。例如，如果你想通过 `ZXingScannerPage` 捕获扫描结果，可以绑定到 `Result` 属性；而对于 `ZXingScannerView`，则可以使用 `ScanResultCommand`。

**提示**  
一个展示扫描和生成条码的工作示例仓库可以在这里找到：[`https://github.com/jfversluis/ZXingSample`](https://github.com/jfversluis/ZXingSample)。

### 实现条码生成

你也可能会遇到需要生成条码的情况。这同样可以通过 ZXing 库来实现。为此，提供了 `ZXingBarcodeImageView` 元素。使用起来非常简单；你可以在列表 5-15 中看到一个示例。

```
列表 5-15 ZXingBarcodeImageView 的使用示例
```

这段示例代码在一个非常简单的页面上显示了一个值为 `"1337"` 的二维码。但你可以在布局中的任何位置使用这个图像组件。

你可能会好奇为什么 `EncodingOptions` 被单独声明在图像视图中。如果你不提供这些选项，生成的条码图像会显得模糊。

现在你已经了解了关于扫描和生成条码的所有知识。如前所述，市面上还有一些替代方案，它们可能具有不同的功能，更适合你的需求。但 ZXing 库似乎表现得相当不错。

## App Center 集成

当应用发布到实际环境中时，你需要掌握应用的运行情况。你的应用崩溃了吗？用户是如何使用它的？这是你可能想得到答案的两个非常重要的问题。

如果你之前创建并发布过应用，你可能知道用户并不是崩溃报告和分析数据最可靠的来源。市面上有一些优秀的服务可以为你提供这些：详细且有洞察力的报告。其中一项服务就是微软的 App Center。

### 什么是 App Center？

App Center 是微软提供的一项服务，它整合了与移动端相关的各种功能。它不仅仅适用于 Xamarin 应用；你也可以将其用于原生的 Java、Objective-C/Swift 或 Cordova 应用。

你可以使用 App Center 进行持续集成和持续部署（CI/CD），以及自动化 UI 测试、发送推送通知等等。虽然这些功能都很棒，但我们将重点介绍崩溃报告和分析功能。

大多数服务都是免费的，至少入门阶段是这样。你可以在 [`https://appcenter.ms/`](https://appcenter.ms/) 找到 App Center。你可以使用你的微软账户注册并开始使用这些功能。

创建账户后，你可以在账户中创建无限数量的应用。在每个应用中，你可以自由组合想要使用的服务。你想使用崩溃报告但不使用构建管道吗？可以。你想在 Azure DevOps 中构建应用但通过 App Center 分发吗？这也是可行的！

这些自由组合的功能我们不会在本书中详细讨论。相反，我们将描述哪些功能可以集成到你的应用中，以及如何利用它们为你带来优势。这也意味着我们不会详细讲解构建、测试和分发。

### 在 App Center 中创建应用

当你设置好账户并登录门户后，你会看到一个相当空白的屏幕。在屏幕左侧，你可以看到你的用户账户。你还可以在 App Center 账户中创建组织。这些组织也会显示在左侧。通过在这些账户和组织之间切换，可以筛选出该账户下包含的应用。

屏幕中央是大部分操作发生的地方。在这里你可以看到应用的概览，并且在浏览 App Center 门户时，所有配置选项等都会显示在这里。

顶部栏会提供一些上下文操作和/或过滤器，供你在当前查看的屏幕上使用。当你在登录页面时，可以直接从顶部栏添加新应用。找到右上角的蓝色按钮，点击**添加新应用**。

在下一个屏幕中，如图 5-3 所示，你需要提供一些关于要创建的应用的详细信息。你需要为其命名，指定目标操作系统（OS），并选择应用的构建平台，例如 Xamarin 或 React Native。你还可以选择输入描述并为该应用指定不同的所有者。别担心，你以后也可以更改所有者。

![A469504_1_En_5_Fig3_HTML.jpg](img/A469504_1_En_5_Fig3_HTML.jpg)

*图 5-3 向你的 App Center 账户添加新应用*

点击**提交**按钮，你的新应用定义就在 App Center 中创建完成了！现在你将被带到该特定应用的登录页面。你会注意到屏幕左侧的栏也发生了变化。现在它会显示 App Center 的不同功能。通过点击每个功能，你可以为你的应用配置该特定部分。

### 构建、测试和分发

虽然 App Center 的强大功能很大一部分在于自动化构建、测试和分发，但这超出了本书的范围。我确实想强调这些功能有多么出色。在几分钟内，你就可以建立一个完整的持续集成和持续部署管道，而且全部免费！

你不需要进行任何复杂的配置，只需最基本的设置就可以开始。由于你已经指定了应用的目标操作系统和构建语言，App Center 已经为你预配置了很多内容。从自动化构建开始，你只需勾选一个简单的复选框，就可以指定将构建结果分发给一组人。

此外，一个非常强大的功能是自动化 UI 测试。你可能之前就知道它叫 Xamarin Test Cloud。通过这个解决方案，你可以编写编码的测试场景，并将其与应用一起上传到云端。在那里，你的应用将在真实的物理设备上运行你设计的场景。这使得该服务非常独特，并且尽可能接近真实情况。你可以控制测试运行的设备。这样，你就能找出那个讨厌的 bug 是如何只在某个特定设备或操作系统版本上发生的。这省去了你自己寻找该设备的麻烦，而在现实世界中，为所有场景都做到这一点是不可能的。

当然，这一切都是有代价的。在撰写本文时，该服务的起价为每月 99 美元。这为你提供了一个并发构建和每月四个构建小时。这意味着你一次最多只能运行一个测试，并且当一个测试需要 10 分钟时，你可以在一个月内运行 240 次。月底会重置。还有更高级别的套餐，主要提供更多的并发设备。这意味着你可以同时在更多设备上运行测试。此外，还有企业计划，可以提供无限的测试分钟数。

总而言之，这是非常棒的东西，我鼓励你自己去了解一下！

### 崩溃报告

让我们看看如何在我们的应用中使用崩溃报告。实际上，最基本的实现相当简单。



# 排版后的内容

你只需将 NuGet 包添加到项目中，并添加一行初始化代码。这足以将未处理的异常报告发送到你的 App Center 门户。

在 Visual Studio 实例中，添加 `Microsoft.AppCenter.Crashes` NuGet 包。请确保在共享代码项目以及所有目标平台项目（如 iOS 和 Android）中都安装此包。

要启用崩溃报告，你需要在共享代码库中添加一行初始化代码。至少对于 Xamarin.Forms 是这样。在其他平台上，你可能需要在其他地方进行初始化。请参阅清单 5-16 中适用于 Xamarin.Forms 的代码。

```
// 将此行代码添加到 App.xaml.cs 文件的 OnStart 方法中
AppCenter.Start("android={你的 Android 应用密钥};" +
"uwp={你的 UWP 应用密钥};" +
"ios={你的 iOS 应用密钥}", typeof(Crashes));
清单 5-16 在 Xamarin.Forms 中初始化崩溃报告
```

应用密钥可以在 App Center 门户中找到。如果你希望此功能在所有三个平台上都能工作，你需要在 App Center 中创建三个独立的应用定义。如果你不需要某个平台，只需将其从初始化行中移除即可。你可以在应用的“入门”页面上找到 GUID 形式的应用密钥。在撰写本文时，你只能按应用定义（即每个平台每个应用）查看崩溃报告或分析数据。目前无法将同一应用在不同平台上的数据合并到单个视图中，但微软正在努力解决这个问题。

现在，当你的应用崩溃时，你已在代码中使用正确的应用密钥配置了 App Center，你将收到返回至 App Center 门户的详细报告。报告将包含完整的堆栈跟踪，如果调试符号可用，你还可以看到错误发生的精确行号。图 5-4 的屏幕截图中显示了一个示例崩溃报告。崩溃报告在 App Center 中归类于“诊断”下。“崩溃”指未处理的异常，而“错误”指已处理的异常，我们稍后会看到。

![A469504_1_En_5_Fig4_HTML.jpg](img/A469504_1_En_5_Fig4_HTML.jpg)

图 5-4 App Center 中的崩溃报告

这些是非常有价值的信息，通常你无法从用户那里获得。此外，这些信息几乎是实时提供的，因此你甚至可以在用户有机会向你报告之前就知道发生了崩溃。或者，如果错误导致应用终止，报告将在用户下次启动应用时发送。

**注意：** 请自行了解当地关于可以收集和不能收集哪些数据的法律法规。至少告知你的用户，甚至为他们提供禁用数据收集的选项，始终是一个好主意。这既适用于崩溃报告，也更适用于分析功能。

你还可以跟踪已处理的异常。在 `try/catch` 块中，你可以通过简单调用来向 App Center 门户报告异常，如清单 5-17 所示。

```
try {
    // 你的代码
} catch (Exception ex){
    Crashes.TrackError(ex);
}
清单 5-17 报告已处理的异常
```

每当发生异常时，它都会显示在 App Center 门户的“问题”下。信息级别相同，只是分类不同。

**注意：** 在撰写本文时，已处理的崩溃报告仅适用于 Xamarin 应用。这包括 Xamarin.Forms 应用。

你还可以在报告崩溃时收集一些额外的详细信息。`TrackError` 方法还有一个可选参数，该参数接受一个 `Dictionary<string, string>` 对象。这样，你就可以在键/值存储中随崩溃报告一起发送数据。请注意，存在一些限制。你最多可以发送 20 个额外属性，并且键和值的最大长度均为 125 个字符。

如果未满足这些要求中的任何一个，你可能无法在门户中看到你的崩溃报告。

在崩溃报告中，你可以看到各种统计数据，例如受影响的用户数量、他们使用的设备及其操作系统版本等。利用这些信息，你可以对崩溃进行优先级排序，甚至可以将其标记为“打开”或“关闭”。很可能你已经有了一个错误跟踪系统，在设置中，你可以在发生崩溃时创建一个问题。在撰写本文时，你可以与 Jira、GitHub 和 Azure DevOps 集成。

### 分析

App Center 分析功能可用于跟踪用户在应用内的行为。你可以在代码中定义事件，这些事件会在 App Center 门户中编织成一条可追踪的路径。这样，你就可以确定某个功能是否被使用以及如何使用。

启用分析功能的过程与崩溃报告非常相似。安装分析包 `Microsoft.AppCenter.Analytics` 并添加一行初始化代码。实际上，如果你已经在使用崩溃报告，你可以简单地将分析功能添加到现有的初始化行中。你可以在清单 5-18 中看到这一点。

```
// 此行代码在 App.xaml.cs 文件的 OnStart 方法中
AppCenter.Start("android={你的 Android 应用密钥};" +
"uwp={你的 UWP 应用密钥};" +
"ios={你的 iOS 应用密钥}", typeof(Crashes), typeof(Analytics));
清单 5-18 在 Xamarin.Forms 中初始化分析功能
```

注意 `typeof(Analytics)` 是如何添加的。如果你只想使用其中一个，请移除其中一个选项。在这两种情况下，应用密钥都是相同的。

当集成分析 NuGet 包时，你会像使用崩溃报告一样，免费获得大量信息。你可以看到一段时间内的活跃用户数、每日会话数、用户使用你的应用时使用的设备等等。但这还不止于此。

你现在可以在应用中的任何位置添加代码行来跟踪特定事件。只需添加 `Analytics.TrackEvent("我的自定义事件");` 并定义你自己的事件名称，它就会显示在你的 App Center 门户中。通过定义这些事件，你可以看到用户如何在你的应用程序中导航。

就像报告崩溃时一样，你也可以向正在跟踪的事件添加自定义信息。请查看清单 5-19 中的示例。

```
Analytics.TrackEvent("人员详情已打开", new Dictionary {
    { "类别", "员工" },
    { "是否为管理员", "是"}
});
清单 5-19 使用附加属性跟踪自定义事件
```

我无论如何强调都不为过：你必须小心处理收集的数据，并且需要告知你的用户。隐私是一个非常重要且当前非常热门的话题；你肯定不希望因为你的应用滥用敏感信息而上新闻。

你可以通过调用以下代码行在运行时启用或禁用分析功能：

```
Analytics.SetEnabledAsync(false);
```

参数值用于启用或禁用该功能。这允许你为最终用户提供选择加入或退出的选项。然后，你可以在运行时通过以下代码确定该功能是否已启用：

```
await Analytics.IsEnabledAsync();
```

结合崩溃报告，这些事件也会在崩溃发生前显示出来。在那里，这些事件被称为“面包屑”。这种组合信息使得更容易查明任何错误的原因。

使用分析功能时可用的最后一个功能是日志流。通过日志流，你可以近乎实时地跟踪传入的分析消息。这在测试你实现的事件或重现问题并跟踪日志时非常有用。

图 5-5 显示了一个示例日志流输出。

![A469504_1_En_5_Fig5_HTML.jpg](img/A469504_1_En_5_Fig5_HTML.jpg)



Figure 5-5 App Center 日志流中的示例输出

在截图 Figure 5-5 中，你可以看到两个会话正在启动，以及在该会话中触发了哪些事件。你还可以看到会话期间发生的崩溃，或者上次会话期间发生但在重新启动应用后才发送的崩溃。这一切几乎是实时发生的。这使得你可以轻松地与用户（当然也可以远程）坐在一起，让他们复现某个特定情况，同时你可以在复现过程中检查日志。

**提示**：关于 App Center 的文档可以在 Microsoft Docs 网站上找到。其中包含对所有功能的更详细说明，供你尝试。你可以在此处找到它：[`https://docs.microsoft.com/en-us/appcenter/`](https://docs.microsoft.com/en-us/appcenter/)。

至此，关于 App Center 的部分就结束了。如前所述，这里还有很多强大的功能，未来还会有更多内容。

## App 版本控制

在更企业化的环境中发布应用，或者当你向最终用户发布了一个版本时，版本控制就变得很重要。版本标识了某个时间点，并代表了代码库的某个特定状态。

当你的应用正在被用户使用时，你很可能想继续改进它。由此产生的潜在问题是，当你早已离开并处理着发生巨大变化的代码库时，用户会开始向你指出错误。当发布的应用版本种类更多时，这个问题只会变得更严重。因此，建立一个良好的版本控制机制，帮助你识别仓库的某个特定状态，是很有必要的。或者，在紧要关头，你可能需要在旧代码库上创建热修复，但又不想发布所有新的、未完成的功能。这就是版本控制重要的原因。

话虽如此，我们还是要明确一点：没有唯一的方法。基本上没有对错之分。这一切都取决于你的需求以及你如何组织仓库、代码、构建和发布。重要的是可追溯性。用户能够识别你的应用是某个特定版本，而你也能够将其追溯到代码库中的某个特定点。

一个典型的版本号看起来像三个由点分隔的整数。例如，`1.2.3` 或 `3.4.2`，这也被称为语义化版本控制。它代表：主版本号.次版本号.补丁号，即代码或功能变更的三个层级。补丁号通常也只是构建的计数器。因此，每次创建构建时，补丁号都会加一。另一个被越来越多项目使用的资产是用于创建此构建的 Git 提交哈希。

当你使用 Git 时，你可能见过这种（SHA-1）哈希值：`c26cf8af130955c5c67cfea96f9532680b963628`。由于 Git 的工作方式，它通常被缩写为 `c26cf8a`。Git 能够通过前七个字符唯一地标识一个提交。由于提交是代码在某个时间点的特定状态，这也可以非常有用，并作为你应用的版本号。它通常与“传统”版本号一起使用。这会产生类似 `1.2.3 (c26cf8a)` 的结果。作为开发者，你现在就知道该去哪里查找了。

为了让用户能够向你报告这个号码，请确保它在应用内的某个地方可见。当使用像 App Center 这样的解决方案时，与应用关联的版本号会自动包含并用于分类。

由于在生成应用二进制文件时有无数种工具和方法，在此无法一一描述。下面，我将告诉你如何在 iOS 和 Android 中组成和设置版本号，以及在使用 Azure Pipelines 作为构建服务器来设置这些版本号时需要注意什么。

**注意**：尽管我们在这里讨论的是 Xamarin.Forms 应用，但设置版本号仍然需要针对每个平台进行。这是因为每个平台都有设置版本号的特定方式。

### iOS

在 iOS 上，大多数元数据都保存在一个名为 `info.plist` 的文件中。你也会在这里找到版本号。实际上，是多个版本号。对于 iOS，Apple 有非常严格的版本号格式。有两个重要的字段：版本和构建。它们在 `info.plist` 文件中分别由 `CFBundleVersion` 和 `CFBundleShortVersionString` 表示。

根据 Apple 文档，`CFBundleVersion` 必须是一个由三个非负整数组成的字符串，用句点分隔。就像我们之前看到的例子一样。实际上，这个字段也可以包含其他值，甚至可以是日期时间戳。但是，我不建议这样做。

`CFBundleShortVersionString` 是在 App Store 中向最终用户显示的版本。每当你向 App Store 提供新版本时，都必须增加版本号，否则会被 Apple 拒绝。

我建议你将这两个字段保持同步，使用相同的值；这在 .NET 生态系统中是最简单、最常见的做法。

在图 5-6 中，你可以看到 Visual Studio for Mac 中的 `info.plist` 编辑器，你可以在其中设置这些字段。`Version` 字段等同于 `CFBundleShortVersionString` 字段，`Build` 等同于 `CFBundleVersion` 字段。

![A469504_1_En_5_Fig6_HTML.jpg](img/A469504_1_En_5_Fig6_HTML.jpg)

Figure 5-6 在 Visual Studio for Mac 的 info.plist 编辑器中设置版本号

**提示**：有关如何在 iOS 上使用版本号的更多信息，请查看 Apple 的文档：[`https://developer.apple.com/library/archive/technotes/tn2420/_index.html`](https://developer.apple.com/library/archive/technotes/tn2420/_index.html)。

### Android

为 Android 应用设置版本号是在 `AndroidManifest.xml` 文件中进行的。你可以在 Android 项目的 `Properties` 文件夹中找到它。

在 Android 上，也有两个重要的字段：版本代码和版本名称。

版本代码是实际重要的那个。它只是一个正整数，每次发布都会增加。它不需要以任何方式与版本名称相关联。版本代码是一个内部版本号，用于确定一个版本是否比上一个版本更新。你可以将其与 Android 自身使用的 API 级别进行比较。

版本名称是一个字符串值，显示给你的用户。它没有其他用途。尽管如此，我仍然建议将其用作唯一的版本号系统，但 Android 并没有限制你不能这样做。在 Visual Studio 中，也有一个可用于 `AndroidManifest.xml` 文件的编辑器；你可以在图 5-7 的截图中看到它。

![A469504_1_En_5_Fig7_HTML.jpg](img/A469504_1_En_5_Fig7_HTML.jpg)

Figure 5-7 在 Visual Studio for Mac 中编辑 AndroidManifest.xml

**提示**：所有关于 Android 版本控制的信息都可以在 Android 文档中找到：[`https://developer.android.com/studio/publish/versioning`](https://developer.android.com/studio/publish/versioning)。

### 使用 Azure Pipelines 设置版本号

根据你使用的构建系统，设置版本号的方法也不同。正如我们在前面章节中看到的，它们只是通过一些 XML 文件来设置的。这种文本转换应该很容易在任何 CI/CD 管道中实现。

当使用 Azure DevOps Pipelines 时，可能有一些内置任务可以实现这一点，但你也可以使用 Colin Dembovsky 的自定义构建任务。使用他的自定义版本程序集任务，你可以轻松地使用正则表达式（regex）模式替换版本号（或任何其他内容）。



### 版本程序集生成任务

在此生成任务中，你可以指定一个文件（或使用通配符指定多个文件），并将正则表达式匹配项替换为变量值或 Azure Pipelines 中当前生成定义的生成编号。在图 5-8 的截图中，你可以看到如何配置此特定生成任务。

![A469504_1_En_5_Fig8_HTML.jpg](img/A469504_1_En_5_Fig8_HTML.jpg)

**图 5-8** 版本程序集任务的配置

在图 5-8 的仓库中，我们在 iOS 文件夹中查找 `info.plist` 文件。在该特定文件中，我们查找类似 `1.0.0.0` 的模式，并将其替换为生成配置中的值。请注意，你必须确保提供有效的版本号。此管道中的版本号可以在栏中的“选项”选项卡上找到。它默认为一个包含当前生成日期和时间的版本号。这不会为 iOS 或 Android 生成有效的版本号。请确保输入正确的内容。

在 `info.plist` 和 `AndroidManifest.xml` 文件中，你可以简单地将版本号保留为类似 `1.0.0` 的值。这使得我们之前看到的生成任务易于查找，并且版本号仅在发布给其他人时才变得重要，而在开发过程中则无关紧要。此外，通过将版本号的递增作为生成管道的一部分，你无需在每次提交新版本代码时手动记住执行此操作。

> **提示**  
> 版本程序集任务是名为“Colin 的 ALM 角落生成与发布工具”的更大套件的一部分。你可以在此处找到所有信息并将其安装到你的 Azure DevOps 帐户中：[`https://marketplace.visualstudio.com/items?itemName=colinsalmcorner.colinsalmcorner-buildtasks`](https://marketplace.visualstudio.com/items?itemName=colinsalmcorner.colinsalmcorner-buildtasks)。

请记住，没有绝对正确或错误的方法。这主要取决于你的流程和要求。在发布版本时标记代码可能也是一个好做法。在 Git 中，你可以创建一个指向代码中某个状态的标签。通过在创建新版本时也为代码添加标签，你可以轻松识别该时间点代码库的状态。标签可以使用应用生成的版本号作为名称。现在，当你需要在已发布的应用中修复某些问题，但又不想同时发布各种半成品功能时，你可以回到该标签，创建一个包含修复的分支，并仅发布该修复。

版本控制可以成为实现可追溯性的强大工具，这在商业环境中开发应用时非常重要。希望在本节中，你学到了一些有助于实现这一目标的知识。

## 本地化

在企业环境中经常被要求的另一件事是本地化。即使在非企业环境中，对应用程序进行本地化也非常有用。虽然你在开发时可能习惯了英语，但并非所有人都能自然地使用英语。

反之亦然。如果你希望应用面向非母语用户，你可能还需要添加对其他语言的支持。通过这样做，你的目标受众可能会突然翻倍或翻三倍，从而使你的应用大获成功。

在本节中，我们将了解如何轻松地本地化我们的 Xamarin.Forms 应用，并讨论一些需要额外注意的事项。

### 使用资源文件进行本地化

据我所知，.NET Framework 从一开始就支持本地化。它基于所谓的资源文件（或按其扩展名称为 `resx` 文件）工作。你无需实现任何特殊操作即可使其工作。

尽管需要一些特殊处理，但既然支持从资源文件加载翻译，我们确实需要一些额外的代码来实际显示每个平台的翻译。

这一切都从向共享项目添加一个资源文件开始。通常，你会有一个没有区域设置指示符的文件。当找不到本地化文件时，此文件将作为回退。这意味着，如果设备设置为西班牙语，但你的应用不包含西班牙语翻译，它将默认使用未指定语言的资源文件。根据你的用例，此回退资源文件可能包含英语或你最初针对的语言。对于此示例，我们将文件命名为 `Language.resx`。

对于要添加的每种语言，你可以在扩展名之前添加一个包含 ISO 双字母语言代码的单独文件。操作系统将根据文件名约定选择正确的语言。

如果我们想为应用添加西班牙语，这将是 `Language.es.resx`，或者荷兰语将是 `Language.nl.resx`。你也可以添加完整的指示符，例如区分英式英语和美式英语。在这些情况下，你可以创建类似 `Language.en-US.resx` 和 `Language.en-UK.resx` 的文件。如果你只想支持英语而不单独处理英式或美式英语，你可以简单地创建一个名为 `Language.en.resx` 的文件。

可以在图 5-9 所示的解决方案资源管理器中看到一个示例设置。在 `Localizations` 文件夹中，你可以看到三个文件：不带任何语言代码的回退文件，以及两个分别包含英语 (`en`) 和荷兰语 (`nl`) 值的文件。

![A469504_1_En_5_Fig9_HTML.jpg](img/A469504_1_En_5_Fig9_HTML.jpg)

**图 5-9** 示例项目中的资源文件

资源文件是 XML 文件，保存时会生成一个等效的 C# 类。默认情况下，此类使用 `internal` 修饰符声明。虽然这对于在应用内部使用通常足够，但如果你想从 XAML 访问它们，则无法工作。在 Windows 上，Visual Studio 有一个用于资源文件的内置编辑器。进入该编辑器后，你可以设置访问级别。在撰写本文时，Mac 上的 Visual Studio 没有编辑器。要将生成的类标记为公共，你需要转到资源文件的属性，并将“自定义工具”的值设置为 `PublicResXFileCodeGenerator`。你可以在图 5-10 的截图中看到属性编辑器。

![A469504_1_En_5_Fig10_HTML.jpg](img/A469504_1_En_5_Fig10_HTML.jpg)

**图 5-10** 设置自定义工具以生成公共类

为了确保生成新类，请打开资源文件（本例中为 `Language.resx`），进行一个微不足道的更改（例如添加一个空格），然后保存文件。

> **注意**  
> 生成的类仅对通用资源文件重要。虽然会为特定语言的资源文件生成类，但如果需要，可以省略这些类。

现在，我们可以开始在资源文件中创建内容，并在应用中开始使用它们。同样，在 Windows 上有一个很好的资源文件编辑器可供使用。在 Visual Studio for Mac 上，此功能尚不可用。让我们看一个示例 XML 资源文件。你可以在清单 5-20 中看到它。

```
text/microsoft-resx
2.0
System.Resources.ResXResourceReader, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
System.Resources.ResXResourceWriter, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
欢迎使用 Xamarin.Forms！欢迎标签的文本
```

**清单 5-20** 英文示例资源文件

这里最重要的节点是 `data` 节点。其余节点默认应存在并保留，但 `data` 节点将包含你的翻译。



在`name`属性中，定义用于检索翻译的键。该键在所有已翻译的资源文件中必须保持一致。`xml:space`属性用于保留值中的空格。然后在封闭的`value`节点中，指定字符串的实际可读版本。通过`comment`节点，可以为翻译人员添加注释，说明该值的使用上下文。该注释将显示在生成的 C#类文件的 IntelliSense 中。`comment`节点是可选的。

**注意**：如果要使用 XML 格式中的特殊字符（如`<`、`>`或`&`），请记得分别使用其编码格式`&lt;`、`&gt;`和`&amp;`进行转义。

现在可以在 XAML 或代码中开始使用资源。请观察清单 5-21 中的代码，这是一个显示资源文件文本的简单示例页面。

```
Listing 5-21 Consuming the Resource File to Translate Our UI
```

通过静态标记扩展，可以轻松访问资源文件中的键。代码中的`Label`引用了资源文件中`Text`属性的键。为此，需要为资源文件导入正确的命名空间。在本例中，使用`i18n:`前缀声明。

现在所有准备工作就绪，可以处理翻译了。但翻译内容尚未显示，还需要额外操作使其可见。这包括使用依赖服务创建跨平台服务。

在项目的共享代码中，定义一个如清单 5-22 所示的接口。

```
public interface ILocalize
{
    CultureInfo GetCurrentCultureInfo ();
    void SetLocale (CultureInfo ci);
}
Listing 5-22 Interface in Our Shared Code for Use with the Dependency Service
```

如您所见，实现此接口的类需要实现返回当前区域性和设置区域性的方法。这主要是因为操作系统处理本地化的方式不同，甚至不同平台之间的本地化代码也存在差异。

同样在共享代码中，打开`App.xaml.cs`文件，并在应用加载序列中添加清单 5-23 中的代码。可以将其添加到`App`对象的构造函数中。

```
if (Device.RuntimePlatform == Device.iOS || Device.RuntimePlatform == Device.Android)
{
    var ci = DependencyService.Get<ILocalize>().GetCurrentCultureInfo();
    Resx.AppResources.Culture = ci;
    DependencyService.Get<ILocalize>().SetLocale(ci);
}
Listing 5-23 Setting the Right Culture on App Startup
```

请注意，此代码仅在 iOS 和 Android 上运行。对于 Windows 平台，语言会自动设置和获取，因此无需特殊处理。如果用户可以在运行时选择语言，可能需要重复调用此代码。同时，还需要实现某种机制在运行时重新加载标签上的绑定。

在查看特定平台所需的代码之前，需要实现一个用于`ILocalize`接口平台实现的小型辅助类。如清单 5-24 所示。

```
public class PlatformCulture
{
    public PlatformCulture (string platformCultureString)
    {
        if (String.IsNullOrEmpty(platformCultureString))
        {
            throw new ArgumentException("Expected culture identifier", nameof(platformCultureString));
        }
        PlatformString = platformCultureString.Replace("_", "-"); // .NET expects dash, not underscore
        var dashIndex = PlatformString.IndexOf("-", StringComparison.Ordinal);
        if (dashIndex > 0)
        {
            var parts = PlatformString.Split('-');
            LanguageCode = parts[0];
            LocaleCode = parts[1];
        }
        else
        {
            LanguageCode = PlatformString;
            LocaleCode = "";
        }
    }
    public string PlatformString { get; private set; }
    public string LanguageCode { get; private set; }
    public string LocaleCode { get; private set; }
    public override string ToString()
    {
        return PlatformString;
    }
}
Listing 5-24 Helper Class for Setting and Retrieving the Culture
```

首先，看看如何在 iOS 上实现。如清单 5-25 所示。iOS 使用下划线而不是.NET 使用的短划线作为区域性标识符，因此需要辅助类。

```
[assembly:Dependency(typeof(LocalizationSample.iOS.Localize))]
namespace LocalizationSample.iOS
{
    public class Localize : ILocalize
    {
        public void SetLocale (CultureInfo ci)
        {
            Thread.CurrentThread.CurrentCulture = ci;
            Thread.CurrentThread.CurrentUICulture = ci;
        }
        public CultureInfo GetCurrentCultureInfo ()
        {
            var netLanguage = "en";
            if (NSLocale.PreferredLanguages.Length > 0)
            {
                var pref = NSLocale.PreferredLanguages [0];
                netLanguage = iOSToDotnetLanguage(pref);
            }
            // this gets called a lot - try/catch can be expensive so consider caching or something
            System.Globalization.CultureInfo ci = null;
            try
            {
                ci = new System.Globalization.CultureInfo(netLanguage);
            }
            catch (CultureNotFoundException e1)
            {
                // iOS locale not valid .NET culture (eg. "en-ES" : English in Spain)
                // fallback to first characters, in this case "en"
                try
                {
                    var fallback = ToDotnetFallbackLanguage(new PlatformCulture(netLanguage));
                    ci = new System.Globalization.CultureInfo(fallback);
                }
                catch (CultureNotFoundException e2)
                {
                    // iOS language not valid .NET culture, falling back to English
                    ci = new System.Globalization.CultureInfo("en");
                }
            }
            return ci;
        }
        private string iOSToDotnetLanguage(string iOSLanguage)
        {
            var netLanguage = iOSLanguage;
            //certain languages need to be converted to CultureInfo equivalent
            switch (iOSLanguage)
            {
                case "ms-MY":   // "Malaysian (Malaysia)" not supported .NET culture
                case "ms-SG":    // "Malaysian (Singapore)" not supported .NET culture
                    netLanguage = "ms"; // closest supported
                    break;
                case "gsw-CH":  // "Schwiizertüütsch (Swiss German)" not supported .NET culture
                    netLanguage = "de-CH"; // closest supported
                    break;
                    // add more application-specific cases here (if required)
                    // ONLY use cultures that have been tested and known to work
            }
            return netLanguage;
        }
        private string ToDotnetFallbackLanguage (PlatformCulture platCulture)
        {
            var netLanguage = platCulture.LanguageCode; // use the first part of the identifier (two chars, usually);
            switch (platCulture.LanguageCode)
            {
                case "pt":
                    netLanguage = "pt-PT"; // fallback to Portuguese (Portugal)
                    break;
                case "gsw":
                    netLanguage = "de-CH"; // equivalent to German (Switzerland) for this app
                    break;
                    // add more application-specific cases here (if required)
                    // ONLY use cultures that have been tested and known to work
            }
            return netLanguage;
        }
    }
}
Listing 5-25 Implementation of ILocalize on iOS to Set and Retrieve the Culture
```

`SetLocale`方法非常简单：只需将当前线程的区域性引用设置为包含新区域性的新实例即可。`GetCurrentCultureInfo`方法则更复杂一些，可以看到其中进行了.NET 区域性名称的转换。此外，还有一些私有辅助方法来实现这一切。

为了同时翻译 iOS 应用的 OS 控件，需要在`info.plist`文件中添加支持的语言。OS 特定控件例如日期选择器上的“完成”按钮。在清单 5-26 中，可以看到需要添加到`info.plist`文件的示例键。

```
CFBundleLocalizations
<array>
    <string>de</string>
    <string>es</string>
    <string>nl</string>
</array>
Listing 5-26 The Info.plist keys to Translate the OS Controls
```

此键将使应用能够显示德语、西班牙语和荷兰语的本地化控件。英语默认始终包含在内。



在 Android 上，我们有一个类似的类实现了`ILocalize`接口。你可以在清单 5-27 中看到它。Android 也使用下划线代替 .NET 识别区域性所需的短划线。

```
[assembly:Dependency(typeof(LocalizationSample.Android.Localize))]
namespace LocalizationSample.Android
{
    public class Localize : ILocalize
    {
        public void SetLocale(CultureInfo ci)
        {
            Thread.CurrentThread.CurrentCulture = ci;
            Thread.CurrentThread.CurrentUICulture = ci;
        }

        public CultureInfo GetCurrentCultureInfo()
        {
            var netLanguage = "en";
            var androidLocale = Java.Util.Locale.Default;
            netLanguage = AndroidToDotnetLanguage(androidLocale.ToString().Replace("_", "-"));
            // 此方法被频繁调用 - try/catch 可能开销较大，因此请考虑缓存或其他方式
            System.Globalization.CultureInfo ci = null;
            try
            {
                ci = new System.Globalization.CultureInfo(netLanguage);
            }
            catch (CultureNotFoundException e1)
            {
                // iOS 区域设置不是有效的 .NET 区域性（例如 "en-ES"：西班牙的英语）
                // 回退到前几个字符，此处为 "en"
                try
                {
                    var fallback = ToDotnetFallbackLanguage(new PlatformCulture(netLanguage));
                    ci = new System.Globalization.CultureInfo(fallback);
                }
                catch (CultureNotFoundException e2)
                {
                    // iOS 语言不是有效的 .NET 区域性，回退到英语
                    ci = new System.Globalization.CultureInfo("en");
                }
            }
            return ci;
        }

        private string AndroidToDotnetLanguage(string androidLanguage)
        {
            var netLanguage = androidLanguage;
            // 某些语言需要转换为等效的 CultureInfo
            switch (androidLanguage)
            {
                case "ms-BN":   // "Malaysian (Brunei)" 不是 .NET 支持的区域性
                case "ms-MY":   // "Malaysian (Malaysia)" 不是 .NET 支持的区域性
                case "ms-SG":   // "Malaysian (Singapore)" 不是 .NET 支持的区域性
                    netLanguage = "ms"; // 最接近的支持项
                    break;
                case "in-ID":  // "Indonesian (Indonesia)" 在 .NET 中有不同的代码
                    netLanguage = "id-ID"; // .NET 的正确代码
                    break;
                case "gsw-CH":  // "Schwiizertüütsch (Swiss German)" 不是 .NET 支持的区域性
                    netLanguage = "de-CH"; // 最接近的支持项
                    break;
                    // 在此处添加更多特定于应用程序的案例（如果需要）
                    // 仅使用经过测试且已知可用的区域性
            }
            return netLanguage;
        }

        string ToDotnetFallbackLanguage(PlatformCulture platCulture)
        {
            var netLanguage = platCulture.LanguageCode; // 使用标识符的第一部分（通常为两个字符）；
            switch (platCulture.LanguageCode)
            {
                case "gsw":
                    netLanguage = "de-CH"; // 对于此应用，等效于德语（瑞士）
                    break;
                    // 在此处添加更多特定于应用程序的案例（如果需要）
                    // 仅使用经过测试且已知可用的区域性
            }
            return netLanguage;
        }
    }
}
```
**清单 5-27** 在 Android 上实现 `ILocalize` 以设置和检索区域性

这个类基本上与 iOS 上的实现相同。`SetLocale` 甚至与 iOS 上的完全相同。在 `GetCurrentCultureInfo` 方法中，也进行了一些到 .NET 生态系统的转换。

正如我所提到的，在 Windows 上这可以直接工作，因此不需要任何特定的实现。

这就是为你的应用添加翻译所需的一切。正如我所说——如果你没有专门实现任何在运行时重新加载语言的功能，那么你只会在新页面或重启整个应用时看到新设置的语言。稍后我们将看到如何更轻松地处理这个问题。

如果你想测试特定的区域性，而无需切换模拟器或设备的区域性，可以使用以下代码行：

```
AppResources.Culture = new CultureInfo("fr-FR");
```

这将区域设置设为法语。在加载应用时尽早设置此项。如果你选择为用户提供此类功能，这也可以用于独立于设备设置区域设置。

> **提示**  
> 有关本地化的所有内容，你还可以查看 Microsoft Docs 页面以获取更多信息：[`https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/localization/text`](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/localization/text)。

除了内置的资源加载机制，你还可以选择实现一个扩展。此扩展将适用于 XAML，并通过代码加载正确的扩展。你可以在清单 5-28 中看到此扩展的实现。

```
[ContentProperty("Text")]
public class TranslateExtension : IMarkupExtension
{
    private readonly CultureInfo ci = null;
    private const string ResourceId = "LocalizationSample.Localizations.Language";
    static readonly Lazy<ResourceManager> ResMgr = new Lazy<ResourceManager>(
        () => new ResourceManager(ResourceId, typeof(TranslateExtension).GetTypeInfo().Assembly));

    public string Text { get; set; }

    public TranslateExtension()
    {
        if (Device.RuntimePlatform == Device.iOS || Device.RuntimePlatform == Device.Android)
        {
            ci = DependencyService.Get<ILocalize>().GetCurrentCultureInfo();
        }
    }

    public object ProvideValue(IServiceProvider serviceProvider)
    {
        if (Text == null)
            return string.Empty;

        var translation = ResMgr.Value.GetString(Text, ci);
        if (translation == null)
        {
#if DEBUG
            throw new ArgumentException(
                string.Format("Key '{0}' was not found in resources '{1}' for culture '{2}'.", Text, ResourceId, ci.Name));
#else
            translation = Text; // HACK: 返回键，该键会显示给用户
#endif
        }
        return translation;
    }
}
```
**清单 5-28** 用于翻译文本的标记扩展的实现

此扩展的作用是接收在 XAML 中指定的键，并通过资源文件获取相应的值。这基本上就是 .NET Framework 通常为你做的事情。此扩展为你提供了许多优势。

首先，你可以扩展它。在某个项目的某个时候，设计人员希望某些标题以大写形式显示文本。这可以通过向此扩展添加一个属性并根据该属性值返回大写文本来轻松实现。

你可能注意到的另一件事是，当找不到翻译时，它会将键作为值返回。虽然这并不理想，但它有助于你识别某种语言中未翻译的文本。

最后，你可以在此处合并逻辑以动态重新加载扩展，从而无需在用户更改应用内语言后重启应用即可显示新语言。

> **提示**  
> 有关展示不同本地化方式的示例存储库，请查看 [`https://github.com/jfversluis/LocalizationSample`](https://github.com/jfversluis/LocalizationSample)。

### 使用 i18n Portable 进行本地化

还有一个非常好的扩展可以帮助你翻译 UI。这个插件叫做 I18N-Portable。它非常容易实现，并为你处理了一些事情。最值得注意的是，它提供了在运行时非常容易重新加载语言的选项。

通过 NuGet 进行安装。只需添加 `I18NPortable` 包。你只需要将其添加到你的共享代码中。安装完成后，我们需要几行代码来初始化插件。你可以以流畅的方式执行初始化，这允许你在初始化时配置一些设置。请查看清单 5-29 以获取初始化示例。

```
I18N.Current
    // 可选：当找不到键时，它将显示为 $key$
    .SetNotFoundSymbol("$")
    // 可选但推荐：当系统区域设置不受支持时加载的区域设置
    .SetFallbackLocale("en")
    // 可选：当找不到键时抛出异常（仅推荐用于调试）
    .SetThrowWhenKeyNotFound(true)
    // 用于输出跟踪的操作
    .SetLogger(text => Debug.WriteLine(text))
    // 可选：包含资源文件的目录（默认为 "Locales"）
    .SetResourcesFolder("I18NPortable")
    // 区域设置所在的程序集
    .Init(GetType().GetTypeInfo().
```



#### 程序集

**清单 5-29** 初始化 I18NPortable 插件

```
你应该将这段代码放在应用程序的早期位置，以加载正确的语言。一个合适的位置是在 `App.xaml.cs` 文件中实例化 `App` 对象时。最重要的一行是最后一行，以 `Init` 开头。通过这一行，你可以指定本地化文件所在的程序集。其他选项从上到下在注释中进行了说明。
```

使用清单 5-29 中的代码后，应该会有一个名为 `I18NPortable` 的文件夹，其中包含不同语言的文件。文件结构与我们之前看到的资源文件不同。默认情况下，它是一个纯文本文件，格式如下：`TranslationKey = Translated Text`。文件名指示区域设置，例如，英语的文件名是 `en.txt`，荷兰语的文件名是 `nl.txt`。支持多行——包括 `\n` 和换行符——字符串格式以及普通字符串。如果你希望区域设置文件采用 JSON 格式，也可以使用 JSON 读取器。如果你想要其他格式，也可以自行创建。不要忘记将文件的生成操作设置为“嵌入的资源”。

有几种方法可以翻译文本。在代码中，你可以这样操作：`"TranslationKey".Translate();`。这将根据当前区域设置将其翻译为正确的值。你甚至可以翻译枚举值。假设你有一个名为 `Animals` 的枚举，其中列出了一些动物类型。在你的区域设置文本文件中，定义翻译，如清单 5-30 所示。

```
#### 支持枚举
Animals.Dog = Perro
Animals.Cat = Gato
Animals.Rat = Rata
Animals.Tiger = Tigre
Animals.Monkey = Mono
```

**清单 5-30** 为 I18NPortable 定义枚举翻译

如你所见，你将定义枚举的每个值及其翻译值。在代码中，你可以像这样获取翻译后的值：

```
string dog = Animals.Dog.Translate();
```

当然，所有这些功能也可以从 XAML 中使用。因为 `I18N` 类实现了 `INotifyPropertyChanged` 接口，这使得它非常适合重新加载翻译。

最简单的方法是在基类中创建一个公共属性来公开当前的 `I18N` 实例。示例见清单 5-31。

```
public abstract class BaseViewModel
{
    public II18N Strings => I18N.Current;
}
```

**清单 5-31** 在视图模型中公开翻译的示例实现

现在，每个继承自 `BaseViewModel` 的类都将拥有一个 `Strings` 属性。通过该属性，你可以根据键检索翻译。要在运行时重新加载它们，你可能需要实现一些代码，以便在切换语言时让 UI 知道发生了“更改”。稍后会详细介绍。首先，让我们看看如何在 XAML 中定义翻译。要在标签控件中显示翻译后的值，你可以这样定义：`<Label Text="{Binding Strings[TranslationKey]}" />`。运行应用程序时，它将显示关联的翻译文本。

回到重新加载的问题。当我在一个项目中实现这一点时，我所做的是通过 Xamarin.Forms 的 `MessagingCenter` 添加一个处理程序。通过订阅一个事件，我重新加载了 `Strings` 属性。当在应用程序内设置新的区域设置时，我会发送一条触发该事件的消息。你可以在清单 5-32 中看到相关的代码片段。

```
// 在总线上发送一条消息，指示语言已更改
MessagingCenter.Send(this, "lang_changed");
// 对消息做出响应，并让当前视图模型知道重新加载区域设置
MessagingCenter.Subscribe(this, "lang_changed", (vm) =>
{
    OnPropertyChanged(nameof(Strings));
});
```

**清单 5-32** 在运行时重新加载语言

通过这样实现，所有翻译文本都将被重新加载。

> **注意**  
> 关于 I18N-Portable 插件的所有详细信息可以在项目网站上找到：[`https://github.com/xleon/I18N-Portable`](https://github.com/xleon/I18N-Portable)。它也在前面提到的示例仓库中。

至此，我将剩下的内容留给你自己去探索。还有一些细节需要发现，但这是使用 `I18NPortable` 时最重要的部分。

## 总结

在本章中，我们看到了几个可以通过 Xamarin.Forms 应用程序实现的业务用例。当然，我们可以想到的场景远不止这些，但我希望这能给你一个很好的概述。

PDF 文件仍然是发送文档的一种非常常见的文件格式，许多公司希望在其应用程序中显示发票或签名文档也就不足为奇了。我们已经了解了如何跨平台显示 PDF 文件。

另一种已经存在很长时间的技术是条形码。在仓库或其他产品处理场景中，条形码仍然被广泛使用。我们学习了如何将条形码扫描器集成到我们的应用程序中并从中提取数据。有了这些数据，你可以进行后续处理。此外，如果你想以条形码形式显示数据，我们现在也可以做到。

当你的应用程序发布到外界时，收集分析数据或崩溃报告可能是非常宝贵的。从用户那里获得的信息并不总是那么可靠。请记住，他们可能没有你那样的技术背景。在他们的世界里，应用程序就是无法工作。他们无法提供你所需的详细信息。通过将 App Center 集成到你的应用程序中，可以非常轻松地提取你需要的信息，并获得关于应用程序运行情况的宝贵见解。

当你确实发布了多个应用程序版本时，版本管理是一个重要话题。你希望能够识别特定版本中发生了什么，以及它如何与你的代码相关联。这有助于提高可追溯性和可维护性。

最后，我们了解了如何翻译应用程序的用户界面。如果我们希望更多用户参与使用我们的应用程序，我们必须使用他们的语言！确保翻译是应用程序的一部分，用户会感到更加亲切。

## 6. 高级主题

多年来在使用 Xamarin 的过程中，我们注意到在论坛或像我们钟爱的 StackOverflow 这样的网站上，有些主题会经常出现。这些主题显然给很多人带来了问题。本章汇集了其中几个主题，旨在澄清一些背景知识并提供解决方案。

这基本上就是我们在本书中一直在做的事情，但本章将涵盖一些更广泛的主题。我们将从将可移植类库（PCL）项目转换为 .NET Standard 开始。你可能有一些使用较旧 PCL 库的“遗留”项目。随着 .NET Standard 的引入，PCL 已经过时，并将从现在开始被 .NET Standard 取代。

Xamarin 应用程序的大小总是会比真正的原生应用程序稍大一些。这是因为我们必须包含 .NET 程序集。当使用 Android 或 iOS 运行时构建应用程序时，它们的库已经存在于设备上。在本章中，我们将向你展示如何通过使用链接器和其他一些技术来尽可能减小应用程序的大小。

另一个常见问题是应用程序的签名和分发。这可能是一个有点痛苦的过程。尤其是时机不太理想：你刚刚努力工作，克服了各种挑战，构建了一个漂亮的应用程序，以为大功告成，结果却发现还有最后一个障碍。不再如此！在本章中，我们将告诉你关于 iOS 和 Android 需要了解的一切。之后，发布你的应用程序将变得轻而易举。

几年来，Xamarin.Forms 一直是开源的。



## 从 PCL 迁移到 .NET Standard 并优化应用体积

这不仅意味着你可以深入了解内部机制，还意味着你可以开始动手修改。我们一直在为 Forms 做贡献，仅仅是因为我们缺少某些功能，或者我们想回馈我们喜欢使用的产品。因此，本章（也是本书）的最后一部分将向你介绍为 Xamarin.Forms 做贡献的过程。这不一定是你想要解决的问题，但希望读起来仍然有趣，并且可能会激励你也做出贡献！

### 将 PCL 转换为 .NET Standard

多年来，可移植类库（PCL）一直是托管共享代码的首选方案（让我们忽略共享项目）。这是 Xamarin 为我们提供的开箱即用的项目类型，因此你可能有一些这样的项目。然而，随着 .NET Standard 库的兴起，PCL 正迅速成为不太受欢迎的选择。在撰写本文时，没有理由不使用 .NET Standard 库，所以让我们看看如何升级我们现有的项目。

#### 为什么要升级？

.NET Standard 是一套 .NET API 规范，可用于所有 Xamarin 平台项目，如 iOS、Android 和 UWP。它类似于 PCL，但更易于使用，并且包含来自基类库（BCL）的通用类集。这意味着我们可以确保我们的库可以在任何支持 .NET Standard 的地方使用。与使用 PCL 相比，这有几个优点：

- **可互换**——.NET Standard 包含一组经过精心挑选且已知可互换的 API。
- **平台无关**——预定义的 PCL 配置文件只是不同平台的表示，而 .NET Standard 独立于任何平台。
- **版本化**——.NET Standard 是版本化的，并且完全向后兼容。

除了这些优点之外，它也被认为是未来的发展方向。它取代了 PCL 和共享项目。许多现有的 NuGet 包已经迁移到 .NET Standard，我们也应该这样做！

#### 升级到 .NET Standard

将我们的 PCL 项目升级到 .NET 的过程相对简单。我们需要执行几个简单的步骤：

1.  创建解决方案的备份，以防万一。
2.  在文本编辑器中打开共享项目的 `.csproj` 文件，并删除其中的所有内容。或者，你可以在 Visual Studio 中卸载项目，然后从那里编辑 `.csproj` 文件。
3.  将清单 6-1 中显示的代码复制到 `.csproj` 文件中。
4.  添加回 PCL 项目拥有的所有 NuGet 包。最简单的方法是打开 `packages.config` 文件并添加所有包引用。
5.  删除 `AssemblyInfo.cs` 和 `packages.config` 文件。
6.  添加回对其他项目的任何引用。

就是这样！我们现在已经成功地将 PCL 项目升级到了 .NET Standard。每当我们想要创建一个新的 Xamarin.Forms 应用程序时，.NET Standard 是首选，因为它是可移植类库的下一个演进。

在撰写本文时，我们可能遇到的唯一问题是当我们使用一个尚不支持 .NET Standard 的 NuGet 包时。反之亦然。有些库只支持 .NET Standard，因此你应该安装一个较旧的版本（并意识到随之而来的所有风险）或寻找替代包。

```
netstandard2.0
-->
清单 6-1 一个空的 .NET Standard 项目模板
```

## 减小应用体积

在创建应用时，我们还需要考虑最终二进制文件的大小。

向应用程序添加图像或其他媒体会迅速增加应用的文件大小，由于产生的额外费用，这会降低用户通过非 WiFi 连接下载的吸引力。如果用户需要等待很长时间才能开始使用应用，因为下载需要很长时间，他们可能会在打开应用之前就卸载它。用户设备上的磁盘空间也是有限的，因此我们需要确保不会占用大部分空间。本节将介绍一些有助于减小应用体积的技巧和窍门。

### Xamarin 已经为我们做了什么？

Xamarin 已经使用多种机制来为我们最小化包大小，同时保持高效的调试和发布部署过程。其中一种机制是链接器。链接器对我们的应用程序运行静态代码分析，并将删除未被我们的代码使用或引用的程序集、类型、成员和其他代码。这个过程通常被称为**链接**。链接器设置可以通过转到 iOS 或 Android 项目的选项，然后查看特定于平台的构建设置来找到。参见图 6-1。

![A469504_1_En_6_Fig1_HTML.jpg](img/A469504_1_En_6_Fig1_HTML.jpg)

**图 6-1** Android 构建选项中的链接器行为设置

图 6-1 展示了 Xamarin.Android 项目中链接器行为设置的位置。它在 Xamarin.iOS 中的位置类似。此设置具有三个可能的值之一：

- **不链接**——此选项完全关闭链接器，这对于排查运行时可能遇到的问题很有用，以查看是否是链接器导致的。所有 .NET 程序集、类型和成员都将包含在我们的应用包中，即使我们在代码中没有使用它们。不建议在生产构建中使用此设置。
- **仅链接 SDK 程序集**——三个选项中最安全的，应该是你的默认选择。此选项仅链接随平台（Xamarin.iOS 或 Xamarin.Android）一起提供的程序集。换句话说，只有这些 SDK 程序集中的代码会被链接器剥离。所有其他程序集（如我们自己的代码）都不会被剥离。
- **链接所有程序集**——此选项链接所有程序集，这意味着如果没有静态引用，我们的一些代码也可能会被删除。未经全面测试，请勿启用此选项。

在某些情况下，链接器可能过于激进，并剥离了本不应删除的代码。一个常见的例子是当对象仅通过反射引用时。发生这种情况时，你会遇到诸如 `MissingMethodException` 之类的错误。

### 修复由链接器引起的错误

要修复链接器剥离代码造成的任何错误，我们可以创建一个简单的类，其中包含对链接器正在删除的方法的方法调用。这是解决问题的最简单方法，因为它创建了对我们代码的引用，导致链接器忽略它。参见清单 6-2。

```
public class DontLinkThese
{
    public void Init(OurCustomClass arg)
    {
        arg.DontRemoveThisMethod();
    }
}
清单 6-2 创建一个假类来欺骗链接器，让它以为我们在使用它
```

清单 6-2 中显示的方法实际上永远不会被我们的代码调用。它的唯一功能是引用 `DontRemoveThisMethod` 方法，以便链接器无法删除它。我们可以使用的另一个技巧是将 `Preserve` 属性添加到类或方法中，这将指示链接器忽略它。清单 6-3 中的代码展示了如何应用此属性。



``` // 我们可以在程序集级别使用它
[assembly: Preserve(typeof(MyClass), AllMembers = true)]
// 或者将其添加在类或方法上方
[Preserve(AllMembers = true)]
public class MyClass { ... }
```

**清单 6-3** 使用 Preserve 特性指示链接器不要移除特定类

如果这还不能满足需求，我们还可以通过 XML 定义链接器配置。我们可以向链接器提供额外的定义，以确保某些类型、方法和/或字段不会从我们的应用程序中被剥离。为此，我们需要创建一个新的 XML 文件，将其添加到 iOS 和 Android 项目中，并将这些文件的生成操作设置为 `LinkDescription`。**清单 6-4** 展示了此类配置文件的一个示例。

```
**清单 6-4** 通过 XML 配置我们的链接器
```

我们定义了一个 XML 文件，其中顶层 `linker` 元素包含两个 `assembly` 节点，这些节点又包含 `type` 节点，而 `type` 节点则包含 `method` 和 `field` 节点。在此示例中，链接器将仅对 `mscorlib` 和 `Just.Another.Assembly` 这两个程序集应用链接。

在第一个示例中，我们告诉链接器不要触碰 `System.Environment` 程序集中的 `mono_corlib_version` 字段和 `get_StackTrace` 方法。这意味着即使链接器找不到对它们的任何引用，它们也不会从程序集中被剥离。请注意，这里使用的是 `StackTrace` 属性的 getter 方法，而不是属性名称。这是因为链接器处理的是中间语言（IL），它并不理解实际的属性。

第二个示例确保 `MyType` 类型中的所有字段及其所有构造函数都被保留。它还使用 `MySecondType` 声明来确保保留特定的构造函数和字段。此定义中的第三个条目确保保留整个 `Just.Another.Namespace` 及其包含的所有类型。最后，第四个条目定义任何包含 `Just.Another` 前缀的类型都将被保留。

## 使用图标字体替代图像

移动世界中有许多不同的设备和外形规格。所有这些设备都有不同的屏幕密度和分辨率需要考虑。当我们在应用程序中添加图像时，平台要求我们提供不同分辨率的图像，以便支持所有这些不同的设备。

假设我们正在创建一个包含大量图像资源（如图标）的应用程序。其中一些图标在应用程序的整个设计中甚至可能以不同的颜色出现。如果每个图标都必须以多种分辨率和不同颜色创建，那么图像文件的数量将呈指数级增长，这反过来又会膨胀我们应用程序的文件大小。如图 6-2 所示，我们至少需要九张图像才能支持 Android 和 iOS 上的全部屏幕密度范围。

![A469504_1_En_6_Fig2_HTML.jpg](img/A469504_1_En_6_Fig2_HTML.jpg)

**图 6-2** Android 和 iOS 所需的不同图像密度

### 用图标字体替换图像

一个非常简单的解决方案可以消除对大量此类图标式图像的需求，那就是用它们创建一种字体。市面上有一些现有的图标字体，例如 `FontAwesome`，可能满足我们的需求。但是，如果客户要求我们向应用程序添加自定义图标，将这些图标转换为字体还有一些额外的好处：

-   **文件大小显著减小**——一个包含大约 40 个图标的字体文件大小约为 10 KB。这比我们以前的一个 PNG 文件还要小！
-   **无限缩放**——因为图标是以矢量形式添加到图标字体中的，所以它们可以无限缩放。如果客户决定某个图标需要更大，只需增大字号即可，无需进入图像编辑工具并创建九个不同的新图标。
-   **丰富的颜色可能性**——由于我们使用的是字体，我们可以使用平台上所有可用的文本颜色来为图标着色。这意味着我们可以使用大约 1600 万种颜色，而无需接触任何图像编辑工具！

添加自定义字体已在本书第 2 章中进行了详细讨论。添加自定义字体后，我们可以使用所有可用的字形作为应用程序内标签、按钮和其他元素的文本！

## 其他文件大小优化

以下部分描述了一些可用于减小文件大小的其他技术。其中一些技术可能看起来很明显，例如删除不需要的资源，但你会惊讶地发现这项工作经常被忽略。

### 移除不必要的资源

这似乎是显而易见的事情，但移除不必要的资源是我们能做的、减小应用程序大小的最简单方法之一。在应用程序的生命周期中，每个应用都会经历很多变化，其中一些变化可能会使某些资源变得多余。如果我们不实际移除这些资源，它们仍然会增加文件大小。

### 拆分应用程序二进制文件

当支持多种架构时，拆分 Android APK 文件可能是有益的。这可以通过 Google Play 的多 APK 支持功能来实现，方法是在 Android 项目的选项中启用 `为每个选定的 ABI 生成一个包 (.apk)`。这会为我们支持的每种架构生成单独的 APK 文件，这意味着我们限制了在二进制文件中支持其他架构所带来的开销。

iOS 也有类似的功能，称为应用瘦身。这是 AppStore 提供的一项功能，它使 Apple 在下载应用时，只向用户发送其运行架构所需的必要代码。

### 压缩图像

除了可以提取到字体中的图标外，我们的应用程序还可能包含其他高质量的图像，例如全彩图片。如果这些图像捆绑在应用程序中，它们会增加二进制文件的大小。压缩这些图像可以显著减小文件大小。

## 签名和部署我们的代码

本书的大部分内容都在讨论如何开发应用程序。然而，在某些时候，我们必须将其部署到 AppStore 和/或 Play Store。为了成功地将我们的应用程序二进制文件提交到商店，我们首先需要对其进行签名。此过程确保代码在签名后未被更改或损坏，并确认签名方的身份。

### iOS 上的自动预配

在物理设备上进行调试对我们的应用程序开发总是有益的。我们可以了解应用程序在“真实环境”中的行为，而不是在模拟的本地环境（如 iOS 模拟器）中。然而，iOS 设备预配的过程是大多数 Xamarin 开发者对 iOS 最大的抱怨之一。预配过程包含许多活动部件，例如：

-   注册 Apple 开发者计划
-   创建用于签署应用程序的证书
-   创建应用程序 ID
-   向 Apple 注册我们的设备

当所有这些步骤都完成后，我们需要使用证书对应用程序构建进行签名，而设备已通过预配配置文件获得了对该证书的访问权限。此预配配置文件控制哪些设备允许安装特定版本的应用程序。手动设置所有这些是一个繁琐且不容出错的过程。幸运的是，为了减轻我们的负担，Xamarin 团队创建了一个自动预配功能。



> **注意** 由于 iOS 的手动配置过程非常繁琐，本书将不会深入介绍。目前，自动配置是首选方法。如果你想了解更多关于手动配置的信息，请查看微软文档中关于此主题的页面：[`https://docs.microsoft.com/en-us/xamarin/ios/get-started/installation/device-provisioning/manual-provisioning`](https://docs.microsoft.com/en-us/xamarin/ios/get-started/installation/device-provisioning/manual-provisioning)

### 介绍 Fastlane

自动配置是通过 `Fastlane` 完成的，这是一个旨在简化 Android 和 iOS 部署的开源平台。它可以通过多种方式使用，从手动输入终端命令到在自动构建中使用环境变量。Xamarin 在 Visual Studio 内部使用此工具来自动处理配置和签名过程。这意味着我们可以专注于创建出色的应用，而无需担心 iOS 配置和签名的所有复杂细节。

### 将 Apple 账户连接到 Visual Studio

要开始使用自动配置，我们首先需要将 Apple 账户连接到 Visual Studio。通过登录，我们使 Visual Studio 能够自动执行前面描述的所有步骤。要登录我们的 Apple 账户，我们导航到 Visual Studio for Mac 的偏好设置，并在“发布”部分查看“Apple 开发者账户”（见图 6-3）。

![A469504_1_En_6_Fig3_HTML.jpg](img/A469504_1_En_6_Fig3_HTML.jpg)

**图 6-3** Visual Studio for Mac 偏好设置中的 Apple 开发者账户部分

在这里，我们可以点击**添加**按钮，然后系统会要求我们使用 Apple ID 和密码登录我们的 Apple 账户。这些凭据会保存在一个安全的位置，并通过 `Fastlane` 安全地发送。

### 启用自动配置

一旦我们的 Apple 账户成功链接到 Visual Studio，我们就可以继续启用自动配置。这是在 Xamarin.iOS 项目的 `Info.plist` 文件中完成的，该文件位于“签名”部分。见图 6-4。

![A469504_1_En_6_Fig4_HTML.jpg](img/A469504_1_En_6_Fig4_HTML.jpg)

**图 6-4** 在 Visual Studio for Mac 中启用自动配置

启用自动配置功能后，系统会要求我们选择一个团队，该团队将用于创建所有必要的证书和配置文件。如果我们的 Apple 账户包含多个团队，我们可以在此处区分它们。选择一个团队将启动自动配置过程，创建应用 ID、生成配置文件以及创建签名标识，以便我们可以对构建进行签名。

在以下几种情况下，自动配置功能会在必要时更新我们的配置工件：

- 当新的 iOS 设备插入 Mac 构建主机时 — Visual Studio 会检查该设备是否已在所选团队的 Apple 开发者门户中注册。如果尚未注册，则会添加该设备，并生成并下载包含此设备的新配置文件。
- 当我们的应用的捆绑包 ID 更改时 — Visual Studio 会更改应用 ID 以匹配新的捆绑包 ID。然后会生成并下载包含此应用 ID 的新配置文件。
- 当在 `Entitlements.plist` 文件中启用受支持的功能时 — 新功能会添加到当前应用 ID，并生成并下载新的配置文件。但是，在撰写本文时，并非所有现有的 iOS 功能都受支持。

### 在 iOS 上签名和发布

上一节已经描述了在为物理 iOS 设备创建构建时会遇到的一些情况。

本章将假设所有必要的证书和配置文件都已就位。我们将描述从创建构建到将其发布到 AppStore 的过程。

#### 归档以进行发布

要创建可以部署到 AppStore 的有效应用二进制文件，我们首先需要以 Release 模式构建我们的应用程序。这会剥离所有调试代码并执行额外的优化。

要获得可用于发布的 IPA 文件，我们需要归档我们的发布构建。这可以通过选择**构建 ➤ 归档以进行发布**来完成。需要注意的是，你选择的设备不能是 iOS 模拟器。如果你没有要连接的物理设备，可以从设备列表中选择**通用设备**。见图 6-5。

![A469504_1_En_6_Fig5_HTML.jpg](img/A469504_1_En_6_Fig5_HTML.jpg)

**图 6-5** 归档我们的 iOS 发布构建以进行发布

生成的归档文件就是我们可以部署到 AppStore 的应用二进制文件。归档过程完成后，会显示“归档管理器”。它会列出我们之前创建的所有归档，我们可以删除或添加注释。我们也可以在不实际归档构建的情况下打开“归档管理器”，方法是选择**构建 ➤ 查看归档**。见图 6-6。

![A469504_1_En_6_Fig6_HTML.jpg](img/A469504_1_En_6_Fig6_HTML.jpg)

**图 6-6** 保存了我们 iOS 归档构建的归档管理器

#### 签名和发布

当我们成功创建了 iOS 归档后，就可以开始签名和发布了。要签名我们的应用程序，只需在“归档管理器”中点击**签名并分发**按钮。然后会弹出一个对话框，提供三个选项，如图 6-7 所示。

![A469504_1_En_6_Fig7_HTML.jpg](img/A469504_1_En_6_Fig7_HTML.jpg)

**图 6-7** 为我们的应用二进制文件选择正确的分发渠道

这三种不同类型的分发渠道都会创建截然不同的应用二进制文件。

- **Ad Hoc** — 这会创建一个应用构建，只能分发给其设备存在于用于签名应用的 Ad Hoc 配置文件中的人员。当我们想为测试人员创建构建时，会选择此选项。
- **App Store** — 这会创建一个适合通过 AppStore 分发的应用构建。当我们想将新版本推送到生产环境时，AppStore 是主要的分发渠道。
- **企业版** — 此渠道使我们能够在 AppStore 之外推送新的生产构建。要创建企业版构建，我们需要拥有有效的 Apple 开发者企业计划，这使我们能够为企业应用创建构建。

所有这些选项都会创建一个存储在磁盘上的 IPA 文件。然而，这些二进制文件可以部署到哪里取决于流程中的下一步。选择我们的分发渠道并点击**下一步**后，我们需要选择一个配置文件。见图 6-8。

![A469504_1_En_6_Fig8_HTML.jpg](img/A469504_1_En_6_Fig8_HTML.jpg)

**图 6-8** 选择发布 iOS 构建时要使用的配置文件

我们可以使用现有的标识和配置文件，即当前在活动项目中选择的那个。另一个选项是选择我们 Apple 开发者账户中存在的不同标识和配置文件。选择我们要使用的配置文件后，点击**下一步**，会看到一个关于我们要发布的应用的快速摘要。点击**发布**，发布过程就会开始。见图 6-9。

![A469504_1_En_6_Fig9_HTML.jpg](img/A469504_1_En_6_Fig9_HTML.jpg)

**图 6-9** 当我们准备好开始发布 iOS 应用时显示的屏幕

当我们的应用成功发布后，我们会看到一个屏幕，表明我们已正确完成所有操作。



我们可以直接从这里打开应用二进制文件存储的位置，从而轻松进入下一步。当选择 Ad Hoc 或 Enterprise 分发方式时，我们可以立即开始分发生成的 `IPA` 文件。由于这些构建版本不通过 `AppStore` 分发，因此我们需要自行负责分发。

### 发布到 AppStore

要将我们的应用部署到 `AppStore`，需要通过 `Application Loader` 提交应用。这是一个 Mac 应用程序，允许我们将应用上传到 `iTunesConnect`。`iTunesConnect` 门户用于将应用提交到 `AppStore`。启动 `Application Loader` 后，我们可以点击 `Deliver Your App` 按钮，系统会提示我们选择 `IPA` 文件。见图 6-10。

![A469504_1_En_6_Fig10_HTML.jpg](img/A469504_1_En_6_Fig10_HTML.jpg)

图 6-10 `Application Loader`，它使我们能够将应用上传到 `iTunesConnect`

经过几个确认对话框后，`Application Loader` 将开始上传过程。它还会执行大量检查，以确认你的二进制文件是否符合苹果的指导方针（见图 6-11）。如果此时出现任何问题，`Application Loader` 会通知你。

![A469504_1_En_6_Fig11_HTML.jpg](img/A469504_1_En_6_Fig11_HTML.jpg)

图 6-11 `Application Loader` 执行一些检查并上传我们的应用

当 `Application Loader` 完成后，我们的应用就成功上传到了 `iTunesConnect`。此时，我们可以使用 `iTunesConnect` 门户将上传的应用链接到 `AppStore` 中的新应用版本，并提交审核。一旦苹果批准，我们就成功将应用发布到了 `AppStore`！

### 在 Android 上签名和发布

本节将描述从创建构建版本到将其发布到 `Play Store` 的整个过程。这些步骤大多与 iOS 的步骤类似，但为了清晰起见，我们将描述完整的过程。在这些示例中，我们将使用 `Visual Studio for Mac`，但 `Visual Studio for Windows` 上也提供相同的体验。某些屏幕可能与 Windows 版本的截图略有不同。

#### 归档以发布

创建可部署到 `Play Store` 的应用二进制文件的第一步是以 `Release` 模式构建我们的应用程序。这可以确保所有调试代码从应用程序中剥离，并执行其他优化。然而，这一步还不会生成 `APK` 文件。

要获得可用于发布的 `APK` 文件，我们需要归档我们的发布构建。这可以通过选择 `Build ➤ Archive for Publishing` 来完成，如图 6-12 所示。

![A469504_1_En_6_Fig12_HTML.jpg](img/A469504_1_En_6_Fig12_HTML.jpg)

图 6-12 归档我们的 Android 发布构建以进行发布

此过程会构建我们的项目并将应用程序打包成一个归档文件。归档过程完成后，将显示 `Archive Manager`（见图 6-13）。在这里我们可以管理所有已创建的归档。我们可以为每个归档添加注释，以便识别应用的不同归档版本。

![A469504_1_En_6_Fig13_HTML.jpg](img/A469504_1_En_6_Fig13_HTML.jpg)

图 6-13 包含单个 Android 归档构建的 `Archive Manager`

#### 创建证书

成功创建归档后，我们就可以开始签名和发布。要对我们的应用程序进行签名，我们首先需要创建一个签名身份和一个签名证书。为此，我们需要点击 `Archive Manager` 中的 `Sign and Distribute` 按钮。然后会弹出一个对话框，提供两个选项，如图 6-14 所示。

![A469504_1_En_6_Fig14_HTML.jpg](img/A469504_1_En_6_Fig14_HTML.jpg)

图 6-14 想要签名和分发 Android 归档时可用的选项

这两种分发渠道的功能有显著差异。

- **AdHoc**——此选项将签名的 `APK` 保存到磁盘，然后我们可以将其侧载到 Android 设备上。这是一种创建 `APK` 用于测试和分发给测试人员的简单方法。
- **Google Play**——将签名的 `APK` 发布到 `Google Play`。这是主要的分发渠道，因此当你想分发新的生产版本时，请发布到那里。

为了快速创建证书，我们选择 `AdHoc` 选项。这将引导我们进入 `Signing Identity` 页面，如图 6-15 所示。签名密钥与证书是同一回事。在此屏幕上，我们可以导入现有的签名密钥或创建一个新的。让我们点击 `Create a New Key` 按钮继续。

![A469504_1_En_6_Fig15_HTML.jpg](img/A469504_1_En_6_Fig15_HTML.jpg)

图 6-15 `Signing Identity` 对话框，我们可以在其中创建或导入签名密钥

将弹出一个创建新证书的对话框，要求我们提供一些额外信息。图 6-16 显示了我们需要在此处提供的信息类型。填写完所有内容后，我们点击 `Create` 按钮。

![A469504_1_En_6_Fig16_HTML.jpg](img/A469504_1_En_6_Fig16_HTML.jpg)

图 6-16 填写必填字段以创建新的签名密钥

填写表单后，会生成一个密钥库文件。我们必须确保将此密钥库文件和密码备份到安全位置。此信息不会存储在解决方案中，因此如果我们丢失了密钥库文件，将无法使用与先前版本相同的证书对应用进行签名。使用不同的证书对应用进行签名意味着我们无法使用该 `APK` 文件更新 `Play Store` 中应用的现有版本。

#### 签名和发布 APK 文件

创建签名密钥后，它将显示在签名密钥概览中。选择它并点击 `Next` 按钮，会显示一个屏幕，表明我们已经准备好开始签名和发布过程。点击 `Publish` 按钮会在我们选择的位置创建一个签名的 `APK` 文件。见图 6-17。

![A469504_1_En_6_Fig17_HTML.jpg](img/A469504_1_En_6_Fig17_HTML.jpg)

图 6-17 告知我们已准备好开始发布 `APK` 文件的屏幕

在选择 `APK` 文件的位置时，我们还需要提供刚刚创建的证书的密码。如果过程成功完成，我们会看到一个屏幕，表明我们已经完成。这还为我们提供了快速导航到新创建的 `APK` 文件的选项。见图 6-18。

![A469504_1_En_6_Fig18_HTML.jpg](img/A469504_1_En_6_Fig18_HTML.jpg)

图 6-18 表明我们已成功创建签名 `APK` 文件的屏幕

#### 发布到 Google Play

要通过 `Google Play` 分发我们的应用程序，我们需要满足一些先决条件。完成这些先决条件不在本书的讨论范围内，但为了完整性，我们确实提供了在分发之前需要完成的任务指示：

- **注册开发者账户**——要通过 `Google Play` 发布应用程序，我们需要注册一个开发者账户。创建此账户需要一次性付费。
- **准备推广素材**——将应用程序发布到 `Play Store` 时，需要大量推广素材。这包括推广图片、应用截图以及应用描述文本。

我们已经在之前的章节中讨论了发布过程。要创建适合 `Google Play` 的分发版本，我们需要选择图 6-14 中所示的 `Google Play` 选项。



随后，我们会看到 Google Play API 账户对话框，提示我们提供 `Client ID` 和 `Client secret`。这些信息能让 Visual Studio 通过 API 访问我们的 Google Play 开发者账户。如图 6-19 所示。

![A469504_1_En_6_Fig19_HTML.jpg](img/A469504_1_En_6_Fig19_HTML.jpg)
图 6-19 将我们的 Google Play 账户连接到 Visual Studio for Mac

此对话框还提供了如何创建 `client ID` 和 `secret` 的说明（如果我们还没有的话）。因此，本书不再对此进行详细描述。填写有效的 `client ID` 和 `secret` 后，我们可以点击“下一步”，然后会看到 Google Play 账户对话框，如图 6-20 所示。

![A469504_1_En_6_Fig20_HTML.jpg](img/A469504_1_En_6_Fig20_HTML.jpg)
图 6-20 选择用于发布应用的 Google 账户和发布轨道

在此处，我们需要提供用于发布应用的 Google 账户。我们还可以从以下四个可用轨道中选择一个：

- **Alpha** — 当需要将非常早期的构建版本提供给一小部分测试人员时，使用此选项。
- **Beta** — 当需要将应用的早期版本分发给更多测试人员时，使用此选项。
- **分阶段发布** — 当我们希望将应用的新版本发布给特定比例的用户时，使用此选项。这使我们能够先向所有用户的 10% 发布，然后逐步增加接收新版本的用户比例。
- **正式版** — 当我们准备好向所有用户发布新版本的应用，使其能够从 Google Play 商店下载时，使用此选项。

选择好要发布的轨道后，我们可以点击“下一步”继续。选择轨道之后的步骤，与本小节前面描述的 Ad Hoc 分发步骤相同：创建签名密钥并对构建进行签名。

## 为 Xamarin.Forms 做贡献

为 Xamarin.Forms 这样的开源项目做贡献，涉及两个方面。一是要正视自己的专业能力，给自己一些信心，并意识到当前的贡献者和你一样都是普通人。然后，你就可以开始实际工作了，而这项工作始于创建你自己的项目分支，将其作为开发基地，用来创建和测试那些你希望回馈给项目的功能。

### 人的因素

我（Gerald）一直有点不太愿意为 Xamarin.Forms 这样的大型优秀项目做贡献。从事这类项目的人一定都是半神，对吧？他们做着所有了不起的事情，他们总是对的，比我聪明得多，我到底能贡献什么呢？

我不知道你怎么想，但这基本上就是我以前考虑为大型开源项目做贡献时的想法。结果发现，这并没有我想象的那么可怕。当然，我不能保证以下情况适用于所有项目，但至少对 Xamarin.Forms 来说是如此。

有一次，Xamarin 社区的一些人聚在一起，着手处理仓库中积压的大量小问题。这些问题被称为“F100”问题或 F100 项目。这个项目针对的是 100 个“小麻烦”问题。这些问题早就该成为 Forms 的功能了，每个人都对它们有点恼火，但现在它们终于要被实现了。为了启动这项工作，我前面提到的社区人士发起了一项倡议，后来被称为社区冲刺。

我们接手了许多这些 F100 问题，它们有的容易实现，有的不那么容易，然后我们就去实现了它们。我不知道确切数字，但很多这样的小问题现在都已经被接手并实现了。

为 `Entry` 和 `Editor` 控件添加最大长度是我做的第一个贡献。它很小，但让我学到了很多。

它帮助我熟悉了代码库。我仔细研究了类似属性是如何实现的，并以此为基础编写了自己的代码。在感觉足够自信并在不同平台上测试之后，我提交了一个 PR 并祈祷好运。幸运的是，Xamarin 的伙伴们非常友善和耐心。他们给出了一些提示和指导，但不久之后，PR 就获得了批准并合并了。

不要因为他们可能提出的任何评论而感到沮丧。他们并不是想显得比你高明，只是他们在这个产品上工作了很久，知道重点在哪里。而且，他们熟悉代码库，所以可能更了解如何以更好的方式实现某些功能。这基本上是我自己必须意识到的一点：把这看作一次学习经历。从某个地方开始，看看它会把你带向何方。第一次做得不对没关系，下次你会做得更好。

让我们来看一些更实际的内容，帮助你入门。

### 如何开始

你要做的第一件事是创建 Xamarin.Forms 仓库的一个分支，你可以在 [`https://github.com/xamarin/Xamarin.Forms`](https://github.com/xamarin/Xamarin.Forms) 找到它。让所有内容成功构建应该不难；如果你已经在使用 Xamarin，那么所有先决条件应该已经安装好了。然后，你就可以开始编码了！

对于 Xamarin.Forms 仓库，每个人都遵循 .NET Foundation 的编码风格。指南可以在以下文档页面找到：[`https://github.com/dotnet/corefx/blob/master/Documentation/coding-guidelines/coding-style.md`](https://github.com/dotnet/corefx/blob/master/Documentation/coding-guidelines/coding-style.md)。有两个例外：

- 我们不使用 `private` 关键字，因为它是 C# 中的默认访问级别。
- 我们使用硬制表符而不是空格。

请务必遵循这些指南，否则你的 PR 将不会被接受。当然，你需要找到一些要修复或实现的内容。这可以是你自己想出来的，也可以是 GitHub 上项目问题列表中的内容。

如果是前者，最好先创建一个 issue。让 Xamarin 的伙伴们知道你的计划，并让他们参与讨论。他们可能对此有不同的设想。如果你付出了很多努力，而团队却认为没有必要合并你精心编写的代码，那将非常可惜。

当从问题列表中选择一个问题时，请确保你理解预期是什么，并且没有其他人已经在处理它。此外，和之前一样，发表评论，要求澄清或详细说明你的计划。

当你找到了适合自己的任务，就开始实现吧！这是最有趣的部分：编写代码并思考如何让功能工作。仓库中有一个示例应用项目，你可以用它来测试你的新修复或功能。首先专注于 iOS 和 Android，如果你能使其也适用于（所有）其他平台，那就太好了！如果不能，也许其他人可以在以后进一步丰富你的代码或完成它。你可能会遇到仅对单个平台有意义的功能，这意味着没有必要为其他平台实现它。

为多个平台进行测试也可能存在问题。我主要使用 Mac 进行开发。这意味着 Android 和 iOS 完全没有问题，但 Tizen 或 UWP 处理起来就有点困难了。你可能缺少适当测试这些平台的工具或环境。例如，UWP 相对容易处理，只需使用一台 Windows 机器或虚拟机即可。Tizen 也可以在 Windows 上完成，但需要特殊的 SDK 和模拟器。虽然这可能是一个难啃的骨头，但值得一试。我发现能够在所有支持的平台上实现一个新功能是非常有成就感的。

当你完成所有编码后，别忘了测试！



## 为 Xamarin.Forms 做贡献

根据你所实现改动的大小，请确保编写单元测试和/或自动化 UI 测试来验证你的新代码能够正常工作。如果由于某些原因你跳过了这一步，请务必在你的 PR 中说明原因。

当你认为自己已经完成了所有艰巨的工作后，请前往 GitHub 并在 `Xamarin.Forms` 仓库中创建一个 PR。请确保你尽己所能地填写了 PR 模板并提交。之后，你需要等待团队的反馈。初步反馈通常来得很快，但在它真正被合并之前可能需要一些时间。虽然不清楚幕后具体发生了什么，但他们不会忘记你。

**提示：** Adam Pedley 对整个流程进行了非常出色的阐述。在这篇博文中，他描述了该流程中一些更深入的细节。你可以在他的网站上找到它：[`https://xamarinhelp.com/contributing-xamarin-forms/`](https://xamarinhelp.com/contributing-xamarin-forms/)。

如果你和我一样，不确定如何开始，那就直接开始吧。确保你理解对你的要求，拉取代码，看看你是否能让某些东西工作起来。如果你之后决定不能或不想做，那就不做。也许它不适合你，或者时机不对。但我可以告诉你，看到你的功能出现在发布说明中是非常酷的。

不要因为你的代码没有被直接合并或收到一些反馈而气馁。请记住，成千上万的人依赖这个框架正常工作，因此质量和性能必须始终保持高标准。

贡献不一定意味着添加代码。你也可以通过编写文档、提出包含好主意的 issue、进行本地化等方式做出贡献。基本上，任何能让其他人以某种方式受益的事情都可以。

## 总结

在本章中，我们旨在解决 `Xamarin.Forms` 开发者经常遇到的一些更高级的主题。我们研究了如何将我们的共享代码从可移植类库转换为 `.NET Standard`，以使我们的应用程序更具前瞻性。你所有的新项目都应该从一开始就使用 `.NET Standard`。我们还研究了如何为我们的图像使用图标字体，以及内置的链接器如何帮助我们减小二进制文件的大小。最后，我们研究了如何将我们的移动应用程序配置、签名并发布到物理设备以及 App Store 或 Google Play。

最后，我们为你提供了一些关于为 `Xamarin.Forms` 做贡献的见解。这不是一个非常技术性的故事，但希望它能激励你去亲自查看这个仓库，甚至开始做出贡献。

随着本章的结束，我们也到达了本书的终点。我们希望你能找到许多有用的内容，并能够开始自己创建令人惊叹的 `Xamarin.Forms` 应用程序。非常感谢你购买并阅读我们的书。如果你有任何问题或其他意见，请随时联系我们。

# 索引

## A
- `AbsoluteLayout` 方法
- `Akavache` 库
- `App.xaml.cs` 文件
  - 缓存方法
  - 特性
  - 数据检索
  - `GetAndFetchLatest` 方法
  - `IObservable` 接口
  - 包
  - `subscribe` 方法
- App Center 集成
  - 构建、测试和分发
  - CI/CD
  - 崩溃报告
  - 分析
  - 崩溃报告
  - 已处理的异常
  - `Xamarin.Forms`
  - 创建
  - 特性
  - 新应用程序
  - 操作系统
  - 概述
  - 物理设备
- `AppDelegate.cs` 文件
- 应用程序版本
  - Android
  - 程序集任务
  - Azure Pipelines
  - iOS
  - 众多工具
  - 语义化版本控制

## B
- 条码扫描
  - 格式
  - ZXing
    - Android
    - 实现
    - `info.plist` 文件
    - 安装
    - iOS
    - UWP
    - `ZXingBarcodeImageView`
- 基类库 (BCL)
- `BindingContext`

## C
- 缓存
  - `Akavache` (参见 Akavache 库)
  - Monkey Cache
    - GitHub 页面
    - 检索到的数据
    - 测试结果
    - 类型
- 条件 HTTP 请求
  - ASP.NET Core 中间件
  - 类别
  - 数据缓存
  - 不同的标头
  - ETag
  - `HttpClient`
  - `If-None-Match` 标头
  - Monkey Cache 插件
  - 已实现的请求
  - 安全和不安全的方法
  - `SendAsync` 方法
- 连接性（网络/互联网连接）
  - `ConnectionProfile` 枚举
  - 平台和操作系统
  - 类型
  - `Xamarin.Essentials`
    - `ConnectivityChanged` 事件
    - `ConstrainedInternet`
    - 处理运行时权限
    - `NetworkAccess` 枚举
    - NuGet 包
    - 包
    - 所需权限
- 持续集成和持续部署 (CI/CD)

## D
- 数据绑定
  - 绑定值
  - 内置的 `StringFormat` 扩展
  - `Convert()` 方法
  - `ConvertBack()` 方法
  - `StringFormat`
  - `ValueConverters`
  - 数据源
  - 特性
  - Fody 实现
  - `INotifyPropertyChanged`
  - `ListView` (参见 ListView)
  - `ObservableCollection`
  - 下拉刷新
  - 模板 (参见 数据模板)
  - 编织
  - `Xamarin.Forms`
    - `BindingContext`
    - 概念
    - 不同的绑定模式
    - 重写
    - 目标和源
    - 视图到视图绑定
    - XAML 代码
- 数据模板
  - 创建
  - 自定义单元格类型
  - `DataTemplateSelector`
  - 动态选择
  - 内联模板
  - `ItemTemplate`
  - 资源字典
  - 选择器
- `DependencyService`
  - `App.xaml.cs` 文件
  - 组件
  - `DependencyFetchTarget`
  - 接口定义
  - iOS 实现
  - 示意图概览
  - `Speak` 方法

## E
- 效果 vs. 呈现器
  - 实现
  - 背景颜色
  - `BackgroundEffect` 方法
  - 容器和控件属性
  - 动态颜色
  - `OnAttached` 方法
  - `OnDetached` 方法
  - `OnElementPropertyChanged` 方法
  - `PlatformEffect` 类
  - 属性
  - `RoutingEffect` 类
  - XAML 代码
  - 官方文档
- 实体标签 (ETag)
- 可扩展应用程序标记语言 (XAML)

## F, G, H
- `FlexLayout` 方法
  - `AlignContent`
  - `AlignItems`
  - `AlignSelf`
  - `Basis` 属性
  - `direction` 属性
  - `Grow` 属性
  - `JustifyContent`
  - `Order`
  - `Shrink`
  - `StackLayout`
  - `Wrap` 选项

## I, J, K
- `i18n Portable`
- `INotifyPropertyChanged` 方法

## L
- 库
- `ListView`
  - 内置单元格类型
    - `EntryCell`
    - `ImageCell`
    - `SwitchCell`
    - `TextCell`
  - `Xamarin.Forms`
    - `CachingStrategy` 方法
    - 上下文操作
    - 定义
    - 视图模型
    - XAML 代码
  - 页眉和页脚
  - iOS 和 Android
  - 项和处理点击事件
  - `ItemsSource` 属性
  - 跳转列表
  - 分隔符和行高
    - `HasUnevenRows`
    - `RowHeight`
    - `SeparatorColor` 属性
    - `SeparatorVisibility` 属性
  - 滚动数据
- 本地化
  - `i18n Portable`
  - 资源文件
    - `App.xaml.cs` 文件
    - 定义
    - 依赖服务
    - 扩展实现
    - `GetCurrentCultureInfo` 方法
    - 辅助类
    - `ILocalize` 实现
    - `Info.plist` 文件
    - 公共类
    - 示例项目
    - XAML 代码
    - XML 代码

## M
- `MessagingCenter`
  - 核心功能
  - 事件参数
  - 接收消息
  - 字符串消息
  - `unsubscribe` 方法
  - 工作流程

## N
- 网络弹性
  - 隔舱隔离
  - 缓存选项
  - 断路器
  - 回退
  - `PolicyWrap`
  - Polly 的不同策略
  - 重试策略
  - 超时

## O
- `ObservableCollection` 方法

## P, Q
- `PanGestureRecognizer`
- PCL。参见 可移植类库 (PCL) 项目
- `PinchGestureRecognizer`
- `PolicyWrap`
- 可移植类库 (PCL) 项目
  - 优势
  - 二进制
  - 代码开发
    - Apple 帐户 (Visual Studio)
    - 启用自动配置
    - Fastlane
    - 配置过程
    - 场景
  - 压缩图像
  - 减小文件大小
  - 图标字体
  - `.NET Standard`
  - 替换图像
  - 移除资源
  - 签名和发布 (参见 签名和发布设备)
  - 减小大小
    - Android 构建选项
    - 配置文件
    - 错误
    - 链接过程
    - Xamarin
  - 规范
  - 步骤
  - 模板
  - `Xamarin.Forms`
    - 异常
    - 人性化的一面
- 可移植文档格式 (PDF) 文件
  - Android 项目
  - 依赖服务
  - 文件夹结构和生成操作
  - PDF



# 排版后的内容

## J

### JS 概念

### 自定义控件

### iOS 项目

### 依赖服务

`PdfWebView`  
共享项目  
自定义控件  
接口  
XAML 代码  

## R

### Refit（HTTP 请求）

后端客户端  
组件  
动态标头值  
`GetPersonById` 方法  
接口与方法级别  
传统方式  

### `RelativeLayout` 方法

### 渲染器

Android 代码  
样板代码  
内置选项  
组件  
默认路径  
定义  
效果（参见效果与渲染器）  
实现  
iOS 自定义  
`MyEntry` 控件  
`OnElementChanged` 方法  
原理图概览  
步骤  

### 表述性状态转移（REST）

缓存  
Akavache  
Monkey Cache  
连接性（参见连接性（网络/互联网连接））  
约束条件  
GET 和 POST 方法  
`HttpClient` 通信  

### HTTP 请求（Refit）

后端客户端  
组件  
动态标头值  
`GetPersonById` 方法  
接口与方法级别  
传统方式  
库  

### RestSharp

## S

### `ScrollView`

### 签名与发布设备

**Android**  
归档  
证书创建  
管理器持有  
发布构建  
APK 文件  

**iOS**  
应用程序加载器  
归档选项  
分发渠道  
配置文件  
正确的分发渠道  
截图  

### 敏感数据

`example.com` 域名  
安全数据  
存储数据  
传输数据  

### `StackLayout` 方法

## T

### `TapGestureRecognizer`

## U, V, W

### 用户界面

对齐选项  
动画  
`AbortAnimation` 方法  
锚点  
取消  
子动画  
`Commit` 方法  
复合动画  
创建  
缓动值  
扩展方法  
`FadeTo` 方法  
旋转  
`ScaleTo` 和 `RotateTo` 方法  
缩放  
平移  

代码共享与复用  
扩展  
`FlexLayout`（参见 `FlexLayout` 方法）  

字体  
Android 项目  
自定义字体  
PostScript 名称  
共享代码  

手势  
`PanGestureRecognizer`  
`PinchGestureRecognizer`  
识别器  
`TapGestureRecognizer`  

`HorizontalOptions` 和 `VerticalOptions`  
边距与内边距  
属性  
厚度值  

可复用控件  
`BindableProperty`  
控件创建  
自定义控件  
XAML 代码  

正确的布局选项  
`AbsoluteLayout`  
网格布局  
`RelativeLayout`  
`ScrollView`  
`StackLayout`  
类型  

触发器  
数据  
`EnterActions` 和 `ExitActions`  
事件  
`FadeTriggerAction`  
多重触发器  
属性  
样式  
类型  

## X, Y

### Xamarin.Forms

行为  
附加行为  
可绑定属性  
样板代码  
事件  
数值验证  
类型  
XAML 代码  

数据绑定  
概念  
重写  
目标与源  

`DependencyService`  
`App.xaml.cs` 文件  
组件  
`DependencyFetchTarget`  
接口定义  
iOS 实现  
原理图概览  
`Speak` 方法  

效果  
异常  
基础  
人性化方面  

`MessagingCenter`  
接收消息  
发送消息  
字符串消息  
`Unsubscribe` 方法  
工作流程  

渲染器（参见渲染器）

## Z

### ZXing

Android  
`AndroidManifest.xml` 文件  
`info.plist` 文件  
安装  
iOS  
`MainActivity.cs` 文件  
UWP  

`ZXingScannerPage`  
自定义布局  
`Handle_OnScanResult`  
处理扫描结果  
截图  

`ZXingBarcodeImageView`
