# 第 2 章

```vb
Public Sub New(ByVal BranchDirection As CompassDirections, ByVal InitialSize As Integer)
    BranchMiddle = New Bitmap(InitialSize - 2)
    Dim ImagePrefix As String
    BranchSize = InitialSize
    Direction = BranchDirection
    ' 为分支选择前缀 - 水平还是垂直？
    ImagePrefix = "Hor" ' 默认方向为东西向（水平）
    If Direction = Sprite.CompassDirections.North Or _
       Direction = Sprite.CompassDirections.South Then
        ImagePrefix = "Vert"
    End If
    ' 加载分支的顶部、中间部分和末端
    ' 品红色是 Load 方法的透明色键
    BranchStart = Load(Application.StartupPath + "\" + _
                       IMAGE_PATH + "\" + ImagePrefix + "BranchStart.Gif", _
                       Color.FromArgb(255, 255, 0, 204))
    Dim I As Integer
    For I = 0 To BranchSize - 3
        BranchMiddle(I) = Load(Application.StartupPath + "\" + _
                               IMAGE_PATH + "\" + ImagePrefix + "BranchMiddle.Gif", _
                               Color.FromArgb(255, 255, 0, 204))
    Next I
    BranchEnd = Load(Application.StartupPath + "\" + _
                     IMAGE_PATH + "\" + ImagePrefix + "BranchEnd.Gif", _
                     Color.FromArgb(255, 255, 0, 204))
End Sub
```

关于上述代码，有几点需要注意：

-   你使用之前提到的命名约定来加载相应的图像，包括水平图像的前缀 `"Hor"` 和垂直图像的前缀 `"Vert"`。你使用 `CompassDirections` 枚举（在基类 `Sprite` 中定义）的 `branchDirection` 参数来选择分支是垂直（北向和南向）还是水平（西向和东向）。
-   图像文件在需要创建透明区域的地方使用了品红色绘制，这就是为什么你使用 `Color.fromARGB(255, 255, 0, 204)` 作为 `Load` 函数（在 `Sprite` 基类中定义）的 `keycolor` 参数。
-   `BranchMiddle` 数组的维度定义为 `initialSize-2`，因为分支的大小会考虑分支的起点和终点，所以你需要一个大小为定义尺寸减二的数组。

`Draw` 方法与基类中同名的方法非常相似。实际上，你将调用基类方法来绘制分支的每个部分，因此在此方法中不会有任何实际的绘制代码。

```vb
Public Overloads Sub Draw(ByVal WinHandle As System.IntPtr, _
                          ByVal X As Integer, ByVal Y As Integer)
    ' 设置位置并绘制分支起点
    Location = New Point(X, Y)
    MyBase.Draw(BranchStart, WinHandle)
    ' 设置位置并绘制每个分支中间部分
    If Direction = Sprite.CompassDirections.North Or _
       Direction = Sprite.CompassDirections.South Then
        ' 这是一个水平分支
        Dim I As Integer
        For I = 0 To BranchSize - 3
            Y += 1
            Location = New Point(X, Y)
            MyBase.Draw(BranchMiddle(I), WinHandle)
        Next I
        Y += 1
    Else
        ' 这是一个垂直分支
        Dim I As Integer
        For I = 0 To BranchSize - 3
            X += 1
            Location = New Point(X, Y)
            MyBase.Draw(BranchMiddle(I), WinHandle)
        Next I
        X += 1
    End If
    ' 设置位置并绘制分支起点
    Location = New Point(X, Y)
    MyBase.Draw(BranchEnd, WinHandle)
End Sub
```

## 主程序和 GameEngine 类

既然你已经有了两个基类，是时候做一些测试来检查到目前为止一切是否正常了。与其做一个简单的测试程序，不如更进一步，开始实现游戏的 `Main` 过程和 `GameEngine` 类，这样你就可以开始理解游戏逻辑，并在新功能可用时向其中添加。

查看类图，你可以挑选一些属性和方法来帮助你创建最终 `GameEngine` 类的一个子集，这将允许你测试已创建的类。你需要编写与蘑菇和分支相关的属性、构造函数（用于初始化对象）、`Redraw` 方法（用于绘制对象）以及一个 `Render` 对象，该方法将执行所有游戏物理逻辑（目前仅调用 `Redraw` 方法）。

你的存根类如下所示：

```vb
Public Class GameEngine
    Public Width As Integer = 25
    Public Height As Integer = 25
    Public Shared BackgroundImage As Image
    Private ScreenWinHandle As System.IntPtr
    ' 游戏对象
    Private ObjBranches() As Branch
    Private ObjMushrooms As Mushroom
    Private MushroomNumber As Integer = 75
    ' 控制游戏结束
    Public GameOver As Boolean
    Public Sub Render()
    Public Sub Redraw()
End Class
```

在构造函数中，你所做的就是创建对象数组和每个对象。你还会将函数中接收到的窗口句柄存储起来，供 `Redraw` 过程使用。

```vb
Private Shared Rand As New Random
Public Sub GameEngine(WinHandle As System.IntPtr)
    Dim X As Integer
    Dim Y As Integer
    Branches = New Branch(5)
    ' 重置 mushroomNumber，强制调用属性过程。
    Mushrooms = Mushrooms
    ScreenWinHandle = WinHandle
    ' 创建分支。
    Branches(0) = New Branch(Sprite.CompassDirections.North, Me.Height)
    Branches(1) = New Branch(Sprite.CompassDirections.North, Me.Height)
    Branches(2) = New Branch(Sprite.CompassDirections.East, Me.Width - 2)
    Branches(3) = New Branch(Sprite.CompassDirections.East, Me.Width - 2)
    ' 创建蘑菇。
    ObjMushrooms = New Mushroom()
    Dim I As Integer
    For I = 0 To MushroomNumber - 1
        X = rand.Next(0, Me.Width - 2) + 1
        Y = rand.Next(0, Me.Height - 2) + 1
    Next i
End Sub
```

目前，`Render` 方法仅调用 `Redraw` 方法；在未来的版本中，它将调用实现游戏物理逻辑的函数。

```vb
Public Sub Render()
    Redraw()
End Sub
```

至于你的 `Redraw` 方法，你只需要调用每个游戏对象的 `Draw` 方法。

```
Public Sub Redraw()

Dim X As Integer
For X = 0 To Width - 1
Dim Y As Integer
For Y = 0 To Height - 1
If ArrGameField(X, Y) = GameObjects.Mushroom Then
ObjMushrooms.Location = New Point(X, Y)
ObjMushrooms.Draw(ScreenWinHandle)
End If
Next Y
Next X

Branches(0).Draw(ScreenWinHandle, 0, 0)
Branches(1).Draw(ScreenWinHandle, Me.Width - 1, 0)
Branches(2).Draw(ScreenWinHandle, 1, 0)
Branches(3).Draw(ScreenWinHandle, 1, Me.Height - 1)

End Sub
```