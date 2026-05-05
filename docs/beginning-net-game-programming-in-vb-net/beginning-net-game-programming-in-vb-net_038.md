# 第 2 章

## 初稿：编写静态对象的代码

在接下来的章节中，我们将展示代码并讨论静态对象、蘑菇和树枝的类的细节，并创建主程序和`GameEngine`类的早期版本，以便您可以测试这些类。

### Sprite 类

您将只在此类中添加一个新属性，即`IMAGE_PATH`常量，它将由所有子类用于组成应加载图像的完整路径。

### Mushroom 类

关于`Mushroom`类，没有太多可说的。它只有一个重载的构造函数，用于创建带有蘑菇图形的精灵，以替代带有参数的原始精灵构造函数。这将使创建蘑菇时代码更简洁。

```
Public Class Mushroom
    Inherits Sprite
End Class
```

构造函数的代码如下：

```
Public Sub New()
    MyBase.New(Application.StartupPath + "\" + IMAGE_PATH + "\Mushroom.Gif")
End Sub
```

请注意，您所做的只是调用基类的`New`方法，并传递适当的参数。

**注意**

*当子类定义了一个在基类中已经存在的方法时，从子类创建的任何对象都将调用此类方法中的代码，除非您显式调用基类方法，如前面的代码示例所示（在冒号后使用`base()`，加上任何必要的参数）。*

![Image 31](img/index-123_1.png)

![Image 32](img/index-123_2.png)

![Image 33](img/index-123_3.png)

![Image 34](img/index-123_4.png)

![Image 35](img/index-123_5.png)

![Image 36](img/index-123_6.png)

4010ch02.qxd 8/20/04 2:25 PM 第 101 页

### Branch 类

`Branch`类也将派生自`Sprite`基类，但由于树枝可以有不同的大小，您需要添加额外的变量来保存树枝位图，并创建一个新的`Draw`方法和构造函数来执行树枝的创建和绘制。下一个代码示例展示了`Branch`类的接口：

```
Public Class Branch
    Inherits Sprite

    Private BranchStart As Bitmap
    Private BranchMiddle() As Bitmap
    Private BranchEnd As Bitmap
    Public BranchSize As Integer

    Public Sub New(ByVal BranchDirection As CompassDirections, ByVal InitialSize As Integer)
    Public Overloads Sub Draw(ByVal WinHandle As System.IntPtr, _
        ByVal X As Integer, ByVal Y As Integer)
End Class
```

如前所述，您的`Branch`类将用于通过在游戏场地周围放置树枝来改善视觉界面。此类将只有两个方法：构造函数（用于从磁盘加载位图）和`Draw`方法（用于在屏幕上绘制树枝）。由于树枝在游戏过程中不会移动或消失，您无需编写`Erase`方法。

每个树枝将由至少三张图像组成：一个“树枝起点”、一个“树枝终点”和一个或多个“树枝中间段”。由于您需要水平和垂直的树枝，您将需要六张不同的图像，这些图像按照特定的命名约定创建以帮助您，如图 2-13 所示。

*图 2-13. 树枝图像*

构造函数将使用`Sprite`类的`Load`方法中解释的概念，扩展代码以将图像存储在`Branch`类的特定属性中——`BranchStart`、`BranchMiddle`数组和`BranchEnd`。

4010ch02.qxd 8/20/04 2:25 PM 第 102 页



