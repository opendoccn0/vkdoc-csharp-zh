# 理解 XAML 标记扩展

如前所述，属性值通常使用简单字符串或通过属性元素语法来表示。然而，还有另一种指定 XAML 属性值的方法，即使用标记扩展。标记扩展允许 XAML 解析器从专用的外部类获取属性的值。由于某些属性值需要执行大量代码语句才能计算出结果，因此这种方法非常有用。

标记扩展提供了一种用新功能干净地扩展 XAML 语法的方式。标记扩展在内部表示为派生自 `MarkupExtension` 的类。请注意，您需要构建自定义标记扩展的可能性微乎其微。然而，一部分 XAML 关键字（例如 `x:Array`、`x:Null`、`x:Static` 和 `x:Type`）实际上是伪装成标记扩展的！

标记扩展被包裹在花括号中，如下所示：

```
{}
```

为了演示一些标记扩展的实际应用，请在 Kaxaml 中输入以下内容：

```
<Page xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:sys="clr-namespace:System;assembly=mscorlib"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel>
        <TextBlock Text="{x:Static sys:Environment.OSVersion}" />
        <TextBlock Text="{x:Static sys:Environment.ProcessorCount}" />
        <TextBlock Text="{x:Type Button}" />
        <TextBlock Text="{x:Type sys:Boolean}" />
        <ListBox ItemsSource="{x:Array Type=sys:String}">
            <sys:String>Sun Kil Moon</sys:String>
            <sys:String>Red House Painters</sys:String>
            <sys:String>Besnard Lakes</sys:String>
        </ListBox>
    </StackPanel>
</Page>
```

首先，请注意 `<Page>` 定义中有一个新的 XML 命名空间声明，它允许您访问 `mscorlib.dll` 的 `System` 命名空间。建立此 XML 命名空间后，您首先使用 `x:Static` 标记扩展，并从 `System.Environment` 类的 `OSVersion` 和 `ProcessorCount` 中获取值。

`x:Type` 标记扩展允许您访问指定项的元数据描述。在这里，您只是分配了 WPF `Button` 和 `System.Boolean` 类型的完全限定名称。

此标记中最有趣的部分是 `ListBox`。在这里，您将 `ItemsSource` 属性设置为完全在标记中声明的字符串数组！请注意，`x:Array` 标记扩展如何允许您在其作用域内指定一组子项：

```
Sun Kil Moon
Red House Painters
Besnard Lakes
```

> **注意**
> 前面的 XAML 示例仅用于说明标记扩展的实际应用。正如您将在第 25 章中看到的，有更简单的方法来填充 `ListBox` 控件！

图 24-3 显示了 Kaxaml 中此 `<Page>` 的标记。

![A340876_8_En_24_Fig3_HTML.jpg](img/A340876_8_En_24_Fig3_HTML.jpg)

**图 24-3.** 标记扩展允许您通过专用类的功能来设置值

现在您已经看到了许多示例，展示了 XAML 语法的每个核心方面。您可能会同意，XAML 的有趣之处在于它允许您以声明方式描述 .NET 对象的树。虽然这在配置图形用户界面时非常有用，但请记住，XAML 可以描述任何程序集中的任何类型，只要它是包含默认构造函数的非抽象类型。