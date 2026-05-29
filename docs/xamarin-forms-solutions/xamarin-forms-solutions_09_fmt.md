# 动画与自定义字体

## 动画参数

此名称与所有者结合，用于在整个应用中标识动画，例如当需要取消动画或检查动画当前是否正在运行时。

- 第三个参数是动画的速率，即动画构造函数中定义的回调方法每次调用之间的毫秒数。

- 第四个参数表示动画的持续时间，以毫秒为单位。

- 第五个参数是我们想要应用于动画的缓动函数。

- 第六个参数是动画完成时执行的回调。此回调的第一个参数表示我们正在动画的属性的最终值，而第二个参数是一个`boolean`值，指示动画是否被取消。此回调也可以在`Animation`构造函数中定义，但当两者都定义时，只会执行`Commit`方法中的回调。

- 第七个也是最后一个参数是一个回调，指示动画是否应重复。从此回调返回`true`意味着动画重复。

清单 2-28 中所示代码的最终结果是一个动画，它在 2000 毫秒（2 秒）内将图像缩放至原始大小的两倍。由于重复回调始终返回`true`，此动画会无限重复。

## 取消动画

在本章前面，我们创建了一个自定义动画，并了解到每个动画由其所有者和名称的组合唯一标识。要取消自定义动画，我们需要在其所有者上调用`AbortAnimation`方法，在本例中为当前页面（由`this`关键字表示）。我们还需要提供创建动画时指定的名称。清单 2-29 中显示的示例展示了如何取消我们在清单 2-28 中创建的自定义动画。

```csharp
public void CancelAnimation()
{
    this.AbortAnimation("ScaleIt");
}
```

**清单 2-29** 取消我们之前在本章中创建的自定义动画

## 使用子动画

`Animation`类也支持使用子动画。这意味着我们可以将多个动画添加到一个父动画中，以创建一系列可以视为单个单元的动画。清单 2-30 中显示了此类动画的示例。

```csharp
public void UseChildAnimations(Image image)
{
    var parentAnimation = new Animation();
    var increaseSize = new Animation(v => image.Scale = v, 1, 2);
    var decreaseSize = new Animation(v => image.Scale = v, 2, 1);
    var rotate = new Animation (v => image.Rotation = v, 0, 360);

    parentAnimation.Add(0, 0.5, increaseSize);
    parentAnimation.Add(0.5, 1, decreaseSize);
    parentAnimation.Add(0, 1, rotate);

    parentAnimation.Commit(this, "ChildAnimations", length: 2000);
}
```

**清单 2-30** 使用多个子动画创建自定义动画

在此示例中，我们创建一个空的父动画，它将作为所有子动画的容器。然后我们向其中添加三个动画——一个放大图像大小的缩放动画、一个缩小图像大小的缩放动画和一个旋转动画。`Add`方法的前两个参数表示该子动画在父动画中的相对位置，使用 0 到 1 之间的值。此处显示的示例包含一个动画，它在动画的前半部分放大图像，在后半部分缩小图像，并在整个动画期间将图像旋转 360 度。提交此动画时，我们将其总运行时间定义为 2000 毫秒（2 秒）。

使用子动画与直接使用`Animation`对象在以下几个方面有所不同：

- 子动画上的完成回调方法指示子动画是否完成。`Commit`方法的完成回调方法指示整个动画是否完成。

- 当我们使用子动画并且从重复回调方法返回`true`时，动画不会重复，但会继续运行而不更新其值。

- 当在父动画的`Commit`方法中包含缓动函数，并且缓动函数返回大于 1 的值时，动画将停止。当返回值小于 0 时，它将被更改为 0。当我们想要使用低于 0 或高于 1 的缓动函数时，我们需要在子动画中使用它，而不是在`Commit`方法中。

## 创建自定义动画扩展方法

在本节关于动画的开头，我们讨论了内置的动画扩展方法，例如`TranslateTo`和`ScaleTo`。这些都是`ViewExtensions`类中可用的扩展方法。我们还学习了使用`Animation`类创建自定义动画。将这两种技术结合起来，我们可以创建自己的扩展方法，其中包含我们能想到的任何自定义动画。清单 2-31 中显示的示例是一个扩展方法，我们可以用它来创建视图被翻转的视觉效果。

```csharp
public static class Extensions
{
    public static void Flip(this VisualElement self, uint length = 250, Easing easing = null)
    {
        var animation = new Animation();
        animation.WithConcurrent((f) => self.Opacity = f, 0.5, 1);
        animation.WithConcurrent((f) => self.RotationY = f, 90, 0, Xamarin.Forms.Easing.Linear);
        self.Animate("Flip", animation, 16, length, easing);
    }
}
```

**清单 2-31** 创建用于动画化`VisualElement`的扩展方法

在此示例中，我们使用了`Animate`方法，该方法存在于`AnimationExtensions`类中。此类提供的方法使开发人员能够更好地控制动画的发生方式，并使用回调来处理完成或重复动画。此处显示的翻转动画相当简单，但在创建更复杂的动画时，`Animate`扩展方法为您提供了大量控制。

# 使用自定义字体

排版是设计中最重要的方面之一。在移动应用中，我们无法使用世界上所有的字体，因此我们可能想要添加自己的自定义字体。或者，当所有内容都使用 Comic Sans MS 字体时，应用看起来可能会好得多。无论如何，在为应用打造品牌时，使用自定义字体可以大有裨益。

## 在 iOS 中添加自定义字体

要添加自定义字体，我们首先需要一个字体文件（通常`.TTF`格式效果良好）。将此字体文件添加到项目中`Resources`文件夹内新创建的`Fonts`文件夹中，并确保生成操作设置为`BundleResource`。同时确保“复制到输出目录”设置设置为“始终复制”。图 2-22 展示了在 Visual Studio for Mac 中执行这些操作后的结果。

![A469504_1_En_2_Fig22_HTML.jpg](img/A469504_1_En_2_Fig22_HTML.jpg)

**图 2-22** 将自定义字体文件添加到 iOS 项目

将字体添加到应用程序后，我们必须告诉 iOS 在哪里可以找到这些自定义字体。这是通过编辑`Info.plist`文件来完成的。在编辑器中打开它，并添加“应用程序提供的字体”键。我们将所有要使用的字体作为数组中的单独键添加。图 2-23 说明了在此示例中添加的字体文件的最终结果。

![A469504_1_En_2_Fig23_HTML.jpg](img/A469504_1_En_2_Fig23_HTML.jpg)

**图 2-23** 将自定义字体添加到 Info.plist

## 在 Android 中添加自定义字体

在 Android 中，我们将自定义字体文件添加到应用的 `Assets` 目录。作为生成操作，我们需要将这些文件设置为 `AndroidAsset`。与 iOS 不同，我们无需在应用的其他任何地方注册这些字体。图 2-24 展示了如何设置自定义字体。

![A469504_1_En_2_Fig24_HTML.jpg](img/A469504_1_En_2_Fig24_HTML.jpg)

**图 2-24** 将自定义字体文件添加到 Android 项目

## 查找字体的 PostScript 名称

我们添加到应用中的每个字体都有一个内部字体名称（PostScript 名称），该名称不一定与文件名相同。在 Xamarin.Forms 中使用该字体时，我们需要引用这个内部名称。要确定需要使用的名称，可以在 Mac 上使用以下方法：

1. 在 Mac 上安装该字体。

2. 打开 `FontBook` 应用。

3. 选择该字体并点击“信息”按钮。

4. 在出现的部分中，我们可以使用 PostScript 名称来引用该字体。

图 2-25 展示了此对话框的示例，其中所选字体的 PostScript 名称为 `Avenir-Black`。

![A469504_1_En_2_Fig25_HTML.jpg](img/A469504_1_En_2_Fig25_HTML.jpg)

**图 2-25** 在 Mac 上快速查看字体册以查找 PostScript 名称

如果你没有 Mac 但想查找字体的 PostScript 名称，则需要做一些额外的工作。在 Windows 上，找到所需名称并不容易。一种确定正确名称的方法是在 iOS 项目的 `AppDelegate.cs` 类中加入一小段代码。清单 2-32 中的代码展示了我们可以使用的代码。

```csharp
public override bool FinishedLaunching(UIApplication app, NSDictionary options) {
    // 便捷辅助方法，用于在控制台中获取所有带有正确名称的字体
    #if DEBUG
    var fontList = new StringBuilder();
    var familyNames = UIFont.FamilyNames;
    foreach (var familyName in familyNames) {
        fontList.Append(String.Format("Family: {0}\n", familyName));
        Console.WriteLine("Family: {0}\n", familyName);
        var fontNames = UIFont.FontNamesForFamilyName(familyName);
        foreach (var fontName in fontNames) {
            Console.WriteLine("\tFont: {0}\n", fontName);
            fontList.Append(String.Format("\tFont: {0}\n", fontName));
        }
    };
    #endif
    // ... 此处为其余初始化代码
}
```

清单 2-32 用于查找所需 PostScript 字体名称的快速代码片段

当我们将此代码添加到 iOS 启动类并运行应用时，会在“应用程序输出”窗口中看到应用包含或 iOS 平台上可用的所有字体列表。此处列出的字体名称都是 PostScript 名称，因此我们只需找到要使用的字体，并从输出窗口中复制其名称即可。请注意，要使此方法生效，我们需要先完成将实际字体添加到应用中的步骤。

### 在共享代码中整合所有内容

最后一步是告诉 Xamarin.Forms 我们要使用哪种字体。跨两个平台实现此目标的关键在于确保我们设置的 `FontFamily` 与每个平台所需的字体名称相匹配。为此，我们使用 `OnPlatform` 惯用语法为每个平台提供正确的值。清单 2-33 中的示例展示了如何在 XAML 中执行此操作。

```
清单 2-33 将自定义字体添加到 XAML 页面
```

在此示例中，我们为每个平台定义了 `FontFamily` 属性。在 iOS 上，我们只需提供字体的 PostScript 名称，自定义字体就会被加载。而在 Android 上使用自定义字体则需要采用不同的方法。

我们需要同时提供字体文件名和 PostScript 名称，两者之间用井号（`#`）分隔。添加完成后，我们可以运行应用并欣赏新字体。图 2-26 展示了清单 2-33 中的示例在 iOS 和 Android 上的效果。

![A469504_1_En_2_Fig26_HTML.jpg](img/A469504_1_En_2_Fig26_HTML.jpg)

图 2-26 在 iOS 和 Android 上使用自定义字体