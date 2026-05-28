# 第 2 章

## 图 2-5. `Sprite` 类

图 2-5 展示了`Sprite`类的图形化表示。

## 精灵：快速与透明

当然，你还可以想出许多其他属性和方法，例如速度和加速度属性，以及一个`move`方法（该方法利用方向、速度和加速度，将精灵从先前位置擦除，并在新位置绘制）。但我们现在先保持简单！这种定义类或程序的基本结构，然后（如有需要）重新定义以产生多种交互的方式，被最新的面向对象软件流程（如微软解决方案框架 MSF）公认为一种良好的方法。我们在此不深入细节，但你将有机会看到这种软件开发理念中一些简化概念的实际应用。

在开始编写`Sprite`类之前，你必须了解两件事：

- 如何尽可能快地绘制精灵。
- 如何绘制非矩形精灵。由于你的大多数游戏对象不会是矩形或正方形（例如在`.Nettrix`示例中），并且所有函数都绘制矩形图像，你必须学习如何绘制带有透明颜色的图像，以实现非矩形精灵的视觉效果。

关于第一点，`GDI+`的`Graphics`对象有一个名为`DrawImage`的方法，它可以在工作区的指定位置绘制图像。这个方法非常灵活，但开销很大，因为它包含一个内部方法来缩放图像，即使你不使用缩放参数也是如此。

幸运的是，还有第二个方法`DrawImageUnscaled`，它直接将源图像原样复制（将内存块直接拷贝到视频内存）到目标位置，开销非常低。你将使用这个函数，因为它能提供你所需的所有速度。

在`Graphics`命名空间中还有第三个更快的函数，名为`DrawCachedBitmap`，它将位图映射到当前视频内存设置，因此绘制只需将内存位置复制到视频内存。这种方法只有一个缺点：如果玩家在游戏运行时更改了显示器分辨率，你将得到不可预测的结果。

不幸的是，这个函数目前仅适用于`C++`程序。由于你将在后续章节中学习如何通过`DirectX`处理高速图形，因此如果你想创建快节奏的动作游戏，这个限制不会成为问题。

至于透明颜色，你有两种可行的方法：你可以在加载图像后，使用`MakeTransparent` Graphics 方法设置所谓的颜色键为透明，或者创建一个颜色映射数组，这种方法更加灵活，因为你可以为不同颜色设置不同的透明度。我们将在此演示第一种方法，因为它更简单，而且你目前只需要一种透明颜色，但我们也会向你展示如何使用颜色映射数组，这可以在其他情况下使用。

`Sprite`类是所有活动游戏对象的基类，由于它必须能够访问将管理游戏的类的某些属性（例如用于擦除的背景图像），一些程序员喜欢让它从该类派生。你将在此采用这种方法，从`GameEngine`类派生`Sprite`类（稍后在“游戏提案”一节中讨论）。

## 编写精灵属性

从编写属性开始。由于目前属性不需要特殊处理，你将把它们创建为公共变量和一些辅助枚举。

```
Public Class Sprite

Inherits GameEngine

' 图像路径和大小，供子类使用
Public Const IMAGE_PATH As String = "Images"
Public Const IMAGE_SIZE As Integer = 15

Protected [Source] As Bitmap
Public Direction As CompassDirections
Public Location As Point
Public Scale As ScaleSizes = ScaleSizes.Sprite

Public Enum ScaleSizes
    Pixel = 1
    Sprite = IMAGE_SIZE
End Enum

Public Enum CompassDirections
    North = 1
    NorthEast = 2
    East = 3
    SouthEast = 4
    South = 5
    SouthWest = 6
    West = 7
    NorthWest = 8
End Enum

End Class
```

## 精灵的构造函数方法

至于类的构造函数，你可以为其定义许多不同的重载函数：一个不接受参数的方法（供派生类在需要时实现），一个接收精灵图像名称的方法，以及另外两个分别接收精灵初始位置和用作透明颜色的颜色代码的方法。如果你需要更多重载，可以在项目演进过程中创建它们。请注意，为了简化构造函数代码，你创建了一个私有的`Load`方法，该方法可以根据创建对象时使用的构造函数，使用一个或多个参数进行调用。

```
Public Sub New()
    ' 此空构造函数供子类在希望从头实现所有内容时使用
End Sub

Public Sub New(ByVal StrImageName As String)
    [Source] = Load(StrImageName)
End Sub

Public Sub New(ByVal StrImageName As String, ByVal Point As Point)
    [Source] = Load(StrImageName)
    Location = Point
End Sub

Public Overloads Function Load(ByVal StrImageName As String) As Bitmap
    Dim Load_result As Bitmap
    Dim BackColor As Color
    Try
        Load_result = CType(Bitmap.FromFile(StrImageName), Bitmap)
        ' 未指定透明颜色；我们将使用第一个像素的颜色
        BackColor = Load_result.GetPixel(0, 0)
        Load_result.MakeTransparent(BackColor)
    Catch
    End Try
    Return Load_result
End Function

Public Overloads Function Load(ByVal StrImageName As String, _
    ByVal Keycolor As Color) As Bitmap
    Dim Load_result As Bitmap
    Try
        Load_result = CType(Bitmap.FromFile(StrImageName), Bitmap)
        Load_result.MakeTransparent(Keycolor)
    Catch
    End Try
    Return Load_result
End Function

Public Sub New(ByVal StrImageName As String, ByVal Keycolor As Color)
    Load(StrImageName, Keycolor)
End Sub
```

![Image 25](img/index-104_1.jpg)