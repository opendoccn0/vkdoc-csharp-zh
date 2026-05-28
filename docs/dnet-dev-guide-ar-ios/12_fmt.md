# 十二、触摸手势和交互

到目前为止，我们已经研究了向我们的增强现实场景添加虚拟对象的不同方法。如果你也能和他们互动，那不是很好吗？哦，等等。你可以，这就是我们将在本章中探讨的内容。

## 手势识别器

有许多预定义的触摸设备屏幕的方式可以自动转换为所谓的手势，并触发一个等效的`UIGestureRecognizer`。然后根据手势的类型，如果场景中的任何虚拟物品被触摸，它们可以被相应地操纵。

我们能够识别设备屏幕上的许多不同手势，在这一章中，我们将看看如何对它们做出反应。

*   龙头
*   辐状的
*   少量
*   偷窃
*   商标出版社

我们还将看看如何改变这些手势的默认行为并扩展它们。例如，轻松地将轻击手势更改为双击手势，或者更改长按手势所需的按下时间。

你必须记住，设备屏幕是二维的，因此我们的手势是在 2D，所以有时有必要在代码中定义你想要在哪个轴上操作你的虚拟物品。例如，当使用向上或向下或向左或向右的平移手势时，在 3D 空间中沿着 Y 和 X 轴移动对象是有意义的，但是如何使用户能够沿着 Z 轴移动对象以使其更近或更远呢？您可能希望使用多个手势识别器来实现您想要的体验。

## 连接手势识别器

为了让我们的应用响应不同类型的触摸，我们需要告诉我们的`SceneView`监听我们希望它识别的手势，如清单 12-1 所示。

然后在本章后面的清单中，我们可以看看为这些类型的手势运行的示例代码。

```cs
public override void ViewDidAppear(bool animated)
{
    base.ViewDidAppear(animated);

    ...

    var panGesture = new UIPanGestureRecognizer(HandlePanGesture);
    this.sceneView.AddGestureRecognizer(panGesture);

    var rotateGesture = new UIRotationGestureRecognizer(HandleRotateGesture);
    this.sceneView.AddGestureRecognizer(rotateGesture);

    var pinchGesture = new UIPinchGestureRecognizer(HandlePinchGesture);
    this.sceneView.AddGestureRecognizer(pinchGesture);

    var tapGesture = new UITapGestureRecognizer(HandleTapGesture);
    this.sceneView.AddGestureRecognizer(tapGesture);

    var swipeGesture = new UISwipeGestureRecognizer(HandleSwipeGesture);
    this.sceneView.AddGestureRecognizer(swipeGesture);

    var longPressGesture = new UILongPressGestureRecognizer(HandleLongPressGesture);
    this.sceneView.AddGestureRecognizer(longPressGesture);

    ...
}
```

Listing 12-1 我们可以告诉我们的应用响应多种不同的手势

## 开孔

我们可以检测屏幕上的点击是否触摸了场景中的虚拟对象，并做出相应的反应。例如，如果我们想让它成为双击手势识别器，我们还可以坚持最少的点击次数。在清单 12-2 中，当点击一个节点时，我们将它的颜色改为黑色。

```cs
private void HandleTapGesture(UITapGestureRecognizer sender)
{
    var areaTapped = sender.View as SCNView;
    var location = sender.LocationInView(areaTapped);
    var hitTestResults = areaTapped.HitTest(
       location, new SCNHitTestOptions());

    var hitTest = hitTestResults.FirstOrDefault();

    if (hitTest == null)
        return;

    var node = hitTest.Node;

    var material = new SCNMaterial();
    material.Diffuse.Contents = UIColor.Black;
    node.Geometry.FirstMaterial = material;
}
```

Listing 12-2 `Tap` `UIGestureRecognizer`

如果您使用点击手势来“选择”场景中的虚拟对象，您可能想要做其他事情来表示它是“被选择的”，例如更改它的颜色或比例，例如，帮助表示被点击的对象具有焦点，并且您希望您的用户知道什么被点击/选择。

## 吝啬的

通过将两个手指放在屏幕上，将它们捏在一起或松开，我们可以放大或缩小你捏的虚拟物品。这可以通过使用清单 12-3 中所示的代码来实现。

**Note**

当处理如清单 12-2 所示的收缩手势和缩放节点时，有必要将发送者比例重置为 1，以避免异常行为。

```cs
private void HandlePinchGesture(UIPinchGestureRecognizer sender)
{
    var areaPinched = sender.View as SCNView;
    var location = sender.LocationInView(areaPinched);
    var hitTestResults = areaPinched.HitTest(
       location, new SCNHitTestOptions());

    var hitTest = hitTestResults.FirstOrDefault();

    if (hitTest == null)

        return;

    var node = hitTest.Node;

    var scaleX = (float)sender.Scale * node.Scale.X;
    var scaleY = (float)sender.Scale * node.Scale.Y;
    var scaleZ = (float)sender.Scale * node.Scale.Z;

    node.Scale = new SCNVector3(scaleX, scaleY, scaleZ);
    sender.Scale = 1;
}
```

Listing 12-3 `Pinch` `UIGestureRecognizer`

收缩是缩放场景中项目的一种很好的方式。它通常用于在其他流行的应用中缩放项目或放大/缩小，因此用户以这种方式使用挤压会感觉很自然。

## 轮流

通过将两个手指放在屏幕上的虚拟物体上，顺时针或逆时针旋转它们的位置，我们可以在给定的轴上旋转虚拟物体。

在清单 12-4 中，当我们检测到这个手势时，我们在 Z 轴上旋转被触摸对象的方向。

```cs
private void HandleRotateGesture(UIRotationGestureRecognizer sender)
{
    var areaTouched = sender.View as SCNView;
    var location = sender.LocationInView(areaTouched);
    var hitTestResults = areaTouched.HitTest(
       location, new SCNHitTestOptions());

    var hitTest = hitTestResults.FirstOrDefault();

    if (hitTest == null)
        return;

    var node = hitTest.Node;

    newAngleZ = (float)(-sender.Rotation);
    newAngleZ += currentAngleZ;
    node.EulerAngles = new SCNVector3(node.EulerAngles.X,
       node.EulerAngles.Y, newAngleZ);
}
```

Listing 12-4 `Rotate` `UIGestureRecognizer`

您可能需要尝试平移旋转手势来更改对象在不同轴上的方向，以获得正确的结果。

## 装鱼箱

通过将手指放在屏幕上的虚拟对象上，并在屏幕上向任意方向拖动它，然后释放，我们可以将一个项目从其原始位置沿给定的轴移动到新的位置。清单 12-5 展示了如何响应平移手势。

```cs
private void HandlePanGesture(UIPanGestureRecognizer sender)
{
    var areaPanned = sender.View as SCNView;
    var location = sender.LocationInView(areaPanned);
    var hitTestResults = areaPanned.HitTest(location,
       new SCNHitTestOptions());

    var hitTest = hitTestResults.FirstOrDefault();

    if (hitTest == null)
        return;

    var node = hitTest.Node;

    if (sender.State == UIGestureRecognizerState.Changed)
    {
        var translate = sender.TranslationInView(areaPanned);

        // Only allow movement vertically or horizontally
        // High values are used so that the movement is smooth
        node.LocalTranslate(
           new SCNVector3((float)translate.X / 10000f,
              (float)-translate.Y / 10000, 0.0f));
    }
}

Listing 12-5Pan UIGestureRecognizer
```

正如简介中提到的，我们只能使用触摸手势在二维空间(垂直和水平)与设备屏幕进行交互，因此当识别出平移手势时，我们需要选择要将对象移动到两个轴中的哪一个。

无论你是从侧面还是从上面看一个物体，都可以决定你想沿着哪个轴移动它们。

## 偷窃

通过将你的手指放在屏幕上的虚拟物体上，并在屏幕上垂直或水平滑动，我们可以让我们的虚拟物体对滑动做出反应。在清单 12-6 中，当在一个节点上检测到滑动手势时，它会将它变成粉红色。

```cs
private void HandleSwipeGesture(UISwipeGestureRecognizer sender)
{
    var areaSwiped = sender.View as SCNView;
    var location = sender.LocationInView(areaSwiped);
    var hitTestResults = areaSwiped.HitTest(
       location, new SCNHitTestOptions());

    var hitTest = hitTestResults.FirstOrDefault();

    if (hitTest == null)
        return;

    var node = hitTest.Node;

    var material = new SCNMaterial();
    material.Diffuse.Contents = UIColor.SystemPinkColor;
    node.Geometry.FirstMaterial = material;
}

Listing 12-6Swipe UIGestureRecognizer
```

滑动手势类似于快速平移手势，通常用于移除或消除其他应用中的内容，所以如果你愿意，你可以对你的应用执行相同的操作。

## 商标出版社

通过将你的手指放在屏幕上的一个虚拟物体上并保持在那里，我们可以让我们的虚拟物体对长按手势做出响应。在清单 12-7 中，当在一个节点上检测到长按手势时，它会把它变成橙色。

```cs
private void HandleLongPressGesture(UILongPressGestureRecognizer sender)
{
    var areaPressed = sender.View as SCNView;
    var location = sender.LocationInView(areaPressed);
    var hitTestResults = areaPressed.HitTest(
       location, new SCNHitTestOptions());

    var hitTest = hitTestResults.FirstOrDefault();

    if (hitTest == null)
        return;

    var node = hitTest.Node;

    var material = new SCNMaterial();
    material.Diffuse.Contents = UIColor.Orange;
    node.Geometry.FirstMaterial = material;
}

Listing 12-7Long Press UIGestureRecognizer
```

你可以使用长按作为一种“特殊选择”的方式，以区别于简单的“点击”手势。

可以更改`MinimumPressDuration`，这是被认为是长时间按下并发射所需要的秒数，默认为 0.5。

## 要尝试的事情

触摸互动是我们在增强现实体验中更多的触觉互动。你可以根据自己的需要对它们进行微调。

将触摸手势识别器添加到您的应用中。

尝试将点击、旋转、平移、滑动和长按触摸手势识别器添加到您的应用中，并让它们以不同的方式操纵场景中的对象。

### 更改长按手势的`MinimumPressDuration`

尝试将触发长按手势所需的`MinimumPressDuration`从默认的 0.5 秒更改为 2 秒。

### 更改手势所需的最少手指数

尝试使用`NumberOfTouchesRequired`属性强制两个或更多手指参与到手势中。默认情况下，它是 1。

### 需要双击条件才能激活点击手势

您可以将点击手势识别器上的`NumberOfTapsRequired`属性更改为 2，以将点击手势识别器更改为双击识别器。你不需要太多的想象力就能知道如何实现三击手势识别器。

## 摘要

您现在应该知道如何以几种不同的方式与您放入 AR 体验中的任何项目进行交互，包括在 3D 空间中移动它们。诀窍是让你的交互变得直观，并以用户期望的方式表现。

到目前为止，我们一直在场景中放置简单的形状和图像；在下一章，我们将看看如何在我们的场景中放置更多有趣的物体，3D 模型。