# 排版后的文本

如果未来推出一种新的容器控件（相当于网格），则无需更新 `BindableObject` 类；新控件只需引入可供其查询的新附加属性即可。这样一来，既不会影响现有的基对象，也不会在基对象上堆砌大量（布局）属性，而其中只有少数属性会在特定场景中被使用。

我们通过 `propertyChanged` 事件处理程序与控件及其行为进行交互。每当此行为所附加的控件上的某个属性发生变化时，附加行为就会收到通知。一个示例胜过千言万语，接下来让我们看看如何实现与 Xamarin.Forms 行为相同的数字验证，但这次使用附加行为。请观察清单 1-24 中重写为附加行为的代码。

```csharp
public static class NumericValidationBehavior
{
    public static readonly BindableProperty AttachBehaviorProperty =
        BindableProperty.CreateAttached(
            "AttachBehavior",
            typeof(bool),
            typeof(NumericValidationBehavior),
            false,
            propertyChanged: OnAttachBehaviorChanged);

    public static bool GetAttachBehavior(BindableObject view)
    {
        return (bool)view.GetValue(AttachBehaviorProperty);
    }

    public static void SetAttachBehavior(BindableObject view, bool value)
    {
        view.SetValue(AttachBehaviorProperty, value);
    }

    private static void OnAttachBehaviorChanged(BindableObject view, object oldValue, object newValue)
    {
        var entry = view as Entry;
        if (entry == null)
        {
            return;
        }

        bool attachBehavior = (bool)newValue;
        if (attachBehavior)
        {
            entry.TextChanged += OnEntryTextChanged;
        }
        else
        {
            entry.TextChanged -= OnEntryTextChanged;
        }
    }

    private static void OnEntryTextChanged(object sender, TextChangedEventArgs args)
    {
        double result;
        bool isValid = double.TryParse(args.NewTextValue, out result);
        ((Entry)sender).TextColor = isValid ? Color.Default : Color.Red;
    }
}
```

*清单 1-24 使用附加行为进行数字验证*

在这段代码中，请注意 `GetAttachBehavior` 和 `SetAttachBehavior` 的名称可以变化。这些方法应遵循特定的命名约定。注意，在上方的 `BindableProperty.CreateAttached` 方法中，我们为行为指定了一个名称作为第一个参数，这对方法的命名至关重要。约定要求使用 `Get` 或 `Set` 开头，后跟行为名称。在本例中，行为名称为 `AttachBehavior`，因此方法命名为 `GetAttachBehavior` 和 `SetAttachBehavior`。如果行为名称为 `MyAwesomeBehavior`，则方法应命名为 `GetMyAwesomeBehavior` 和 `SetMyAwesomeBehavior`。另外，虽然可能有些多余，但 `BindableProperty.CreateAttached` 方法中指定的返回值必须与 getter 和 setter 的返回类型一致。

最不重要的逻辑在底部。此验证逻辑与我们之前在 Xamarin.Forms 行为中使用的逻辑完全相同。实际上，最重要的部分在最顶部。这个 `public static readonly BindableProperty AttachBehaviorProperty` 属性定义了我们可以附加到控件上的属性名称，并用于将其与要执行的逻辑关联起来。

当我们查看如何通过 `BindableProperty.CreateAttached` 定义 `AttachBehaviorProperty` 时，你会注意到我们需要指定属性的类型（本例中为 `bool`）。通过这段代码 `propertyChanged: OnAttachBehaviorChanged` 来挂接属性更改事件。通过它，我们引用了 `OnAttachBehaviorChanged` 方法，并标记该方法在属性值发生变化时被调用。当然，`OnAttachBehaviorChanged` 方法的实现需要遵循特定的签名。因此，我们可以获取调用此事件的控件信息，以及旧值和新值的信息。

由于这些行为不是强类型的，作为开发人员，你需要验证正确的类型并处理错误。

附加行为也可以在 XAML 和代码中使用。在清单 1-25 中，你可以看到如何在两者中使用。

```csharp
var entry = new Entry { Placeholder = "Enter a number" };
NumericValidationBehavior.SetAttachBehavior(entry, true);
```

*清单 1-25 在 XAML 和代码中使用附加行为*

我们刚刚创建的附加行为仅接受一个布尔值来启用或禁用它。当然，你也可以采用另一种方法，即在附加行为时直接启用它。然后，你可以使用附加属性来影响行为的工作方式。例如，为输入框设置一个最大值，从而设定最大数值。此外，你不仅限于一个属性，可以按需添加任意多个属性。因此，你既可以像本例一样使用布尔值，也可以添加一个数值属性来指定最大值。

现在显而易见的问题是：何时使用 Xamarin.Forms 行为，何时使用附加行为？由于两种方式都能实现几乎相同的功能，答案主要是取决于你自己。这在一定程度上是个人喜好问题。Forms 行为可以是强类型的，在我看来这是一个优势，所以我倾向于使用它们。此外，Forms 行为的开销稍小一些，因为它不会在每次属性更改时都被调用。但最终，选择权在你手中！

## 总结

在本章中，我们了解了使用 Xamarin.Forms 的一些基础知识。对这些概念有基本的理解很重要，因为它们可能会在本书的其余部分中被使用或引用。

通过自定义渲染器，你可以创建自己的渲染器实现，这些渲染器通常由 Xamarin 团队定义。如果你想利用默认 Xamarin.Forms 工具包中（尚）未提供的功能，可以通过渲染器来访问。不喜欢某个控件或页面的外观？那就按自己的方式渲染它！

比自定义渲染器稍轻量级的是效果。通过效果，你可以对控件进行微调。归根结底，渲染器和效果可以实现相同的功能，效果只是感觉更轻量级，因为你无需继承整个类。

本章我们学到的另一件事是如何使用 `DependencyService` 和 `MessagingCenter`。`DependencyService` 是一个服务定位器，可用于访问 Xamarin.Forms 抽象中不可用的平台特定功能。通过接口形式的简单契约或使用抽象类，我们仍然可以在实现这些契约的平台项目中调用平台特定代码。

`MessagingCenter` 可用于保持代码的松散耦合。你可能会遇到这样的情况：必须创建对某段代码的引用，但感觉这样做不太合适。为了仍然能够访问那段代码，你可以使用 `MessagingCenter` 这个简单的消息总线。

最后，我们研究了行为。通过 Xamarin.Forms 行为和附加行为，我们可以实现相同的功能，尽管实现方式略有不同。通过这两种方式，我们都可以在事件触发时调用逻辑来影响控件的功能。这样，我们可以实现命令化，使控件更适合 MVVM 模式，或者实现诸如输入验证之类的功能。

在接下来的章节中，你将找到针对 Xamarin.Forms 中常见场景的各种解决方案。通过我们作者们超过十年的经验积累，我们希望你能从中受益。当我们可能不得不花费宝贵时间寻找这些问题的答案时，我们想为你提供这本手册，这样你就不必再费周折。本章中的概念是 Xamarin 的一部分。