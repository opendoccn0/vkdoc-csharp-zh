# 排版后的文档

通常，你会将第一个参数强制转换为包含该属性的控件类型，并将`DependencyPropertyChangedEventArgs`对象的`NewValue`属性强制转换为发生更改的`DependencyProperty`。然后，你可以根据依赖项属性值的变化执行所需的任何操作。

```csharp
public class MyCustomControl : Control
{
    public static readonly DependencyProperty
        ValuableProperty = DependencyProperty.Register(
            "Valuable",
            typeof(bool),
            typeof(MyCustomControl),
            new PropertyMetadata(new PropertyChangedCallback(
                MyCustomControl.OnValuablePropertyChanged)));
    public bool Valuable
    {
        get { return (bool)GetValue(ValuableProperty); }
        set { SetValue(ValuableProperty, value); }
    }
    private static void OnValuablePropertyChanged(
        DependencyObject d,
        DependencyPropertyChangedEventArgs e)
    {
        MyCustomControl control = d as MyCustomControl;
        bool b = (bool)e.NewValue;
    }
}
```

关键在于，当你绑定到某个属性时（无论是通过数据绑定还是元素绑定），该属性必须是依赖项属性。同样，如果你要使用动画（例如，根据值更改控件的透明度或样式），动画情节提要仅适用于依赖项属性。这通常不是问题，因为你倾向于动画化或绑定的属性（几乎总是）本身就是依赖项属性。通过查看任何 UI 元素的属性文档，你可以快速了解这一点。这些都将属于 UI 元素（或从`UIElement`派生的`FrameworkElement`），而`UIElement`派生自`DependencyObject`，后者为依赖项属性提供支持。

## 总结

Visual Studio 附带了大量可用于 Windows 10 UWP 应用的控件，此外，通过丰富的第三方生态系统还可以获得更多控件。每个页面都以一个`Panel`控件（最常见的是`Grid`）开始，然后添加其他控件以构建所需的 UI。

使用控件并处理这些控件的事件，与你在其他 XAML 环境（如 WPF 和 Silverlight）中遇到的情况非常相似。本章并未涵盖所有可用的控件类型，但提供了关于核心控件的信息。其余控件都是所述控件的概念性扩展。

## 脚注

有关更多信息，请参阅 Microsoft Developer Network 上的“探索观察者设计模式”：[`http://msdn.microsoft.com/en-us/library/Ee817669(pandp.10).aspx`](http://msdn.microsoft.com/en-us/library/Ee817669(pandp.10).aspx)。