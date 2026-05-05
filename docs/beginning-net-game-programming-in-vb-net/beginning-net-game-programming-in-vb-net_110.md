# Windows CE 操作系统与 DirectX 支持

Windows CE 操作系统运行于从掌上电脑到汽车等多种不同设备上，因此设备制造商在创建其操作系统时，会内置对各种 DirectX 技术的支持。

根据设备的不同，可以支持不同的 DirectX 技术（如果有的话）。Windows CE 的 DirectX 技术无法像 Windows 桌面世界那样下载后添加到操作系统中：正如没有单一的 Windows CE 操作系统一样，也不存在单一的 DirectX 支持级别。

Windows CE .NET 是该操作系统的较新版本，能够根据设备支持 `DirectDraw`、`DirectSound` 和 `DirectShow`。

你可以在 `http://msdn.microsoft.com/mobility` 找到所有基于 Windows 的移动设备的更多详细信息。

由于 Windows CE 和 Pocket PC 存在不同版本的 DirectX，我们的 DirectX 程序无法通过简单的重新编译在这些平台间移植；而且移动设备上的 DirectX 没有 .NET 接口，因此我们需要使用 Visual C++ for mobile devices 直接访问 DirectX。

关于移动设备上的 DirectX，另一个重要点是：由于这些操作系统是为嵌入式系统的能力和限制而设计的，因此运行于其上的 DirectX 实现往往比桌面版本有所精简（`Direct3D` 尤其如此）。

所以，不要指望能为 Pocket PC 或 Windows CE 打造一个全速运行的《毁灭战士 IV》。

现在，让我们继续讨论本章示例游戏 `.Nettrix II` 的提案。

## 游戏提案

我们的主要目标是在保持新设备性能的同时，进行最少数量的更新。

![图片 122](img/index-375_1.jpg)

4010bonus.qxd 2004 年 8 月 20 日 下午 1:27 第 357 页

### 将 .Nettrix 移植到 Pocket PC

我们还将进行界面更新：在界面上添加导航按钮，以便玩家可以通过点击屏幕来玩游戏。

在下一节中，我们将讨论游戏项目中的一些额外细节。

## 游戏项目

这个游戏不需要完整的项目，因为我们在第 1 章已经做过一个了。因此，我们作为项目以及作为创建移动设备程序的入门，要做的就是创建一个新项目——`.Nettrix II`——并定义基本界面以满足我们游戏提案的需求。我们称这个界面为游戏的“视觉原型”。

图 7 展示了我们的视觉原型，包括所需的导航按钮。为简单起见，我们将每个按钮的文本设置为 `<`、`>`、`/\` 和 `\/`，分别对应左、右、上、下方向，顺序如此。

*图 7. 为 Pocket PC 更新的游戏界面*

现在，我们可以实现每个无组织程序员的梦想：在没有真正项目的情况下开始编码！简单说明一下：不久前，有个人告诉我们中的一位，这被称为“禅宗游戏编程”，指的是我们在无数电影中都听说过的禅宗哲学。（“不要计划达到目标，要成为目标，”以及诸如此类的话。）但请记住，我们在第 1 章已经做过一个项目了，这就是为什么这里不需要再做一个！

4010bonus.qxd 2004 年 8 月 20 日 下午 1:27 第 358 页

### 附加章节

在进入代码阶段之前，让我们看看图 8，它展示了我们在第 1 章中得出的 `.Nettrix` 类图。

*图 8. .Nettrix 类图*

为了唤起你的记忆，让我们快速浏览一下这个图表的细节。

`Square` 类在屏幕上绘制和擦除一个方块；`Block` 类绘制、擦除和移动四个方块，以形成具有不同形状的基本 `.Nettrix` 方块；`GameEngine` 类包含一些通用函数，例如碰撞检测支持数组以及处理该数组的基本函数。

除了这些类之外，我们直接在主要窗体事件中实现了游戏逻辑：游戏变量在 `Load` 事件中初始化，游戏循环在计时器的 `Tick` 事件中，输入处理例程在 `KeyPress` 事件中。

在编码阶段，我们将讨论必要的修改，以更新我们的代码使其能在 Pocket PC 上运行。

## 编码阶段

虽然这是我们第一个针对移动设备的游戏，但移植游戏非常简单，我们只需一个简单的步骤就能完成所有工作（因此，没有初稿、二稿等等）。

首先，我们将复制第 1 章的代码，进行构建，查看出现的错误并修复它们。然后，如果消除构建错误后游戏仍无法运行，我们将执行任何必要的更新使其运行，并包含新界面元素的代码。

![图片 123](img/index-377_1.jpg)

4010bonus.qxd 2004 年 8 月 20 日 下午 1:27 第 359 页

### 将 .Nettrix 移植到 Pocket PC

#### 调整代码以针对 Pocket PC 目标进行构建

将第 1 章的代码复制到我们的项目中并进行编译，会遇到一些兼容性问题，但这些问题应该很容易修复。

完成此操作后，可能会遇到更棘手的问题，即那些保持相同接口但行为不同的函数和方法。

首次构建只出现了三个错误：两个在构建程序时出现，一个在运行时出现。

第一个是 `MessageBox` 参数，在 Pocket PC 版本中有所不同。最后一个参数（默认按钮）是必需的，并且我们还必须修改图标名称，因为在 Pocket PC 中，`Stop` 图标对应的是 `Hand` 图标（桌面平台上使用的旧名称）。因此，我们需要按如下方式更改“游戏结束”消息框行：

```
MessageBox.Show("GAME OVER", ".NetTrix", MessageBoxButtons.OK, _
MessageBoxIcon.Hand, MessageBoxDefaultButton.Button1)
```

这个错误完美地说明了将游戏移植到移动设备时可能会遇到的第一类错误：某些函数接受的参数略有不同，并且某些重载（或调用同一函数的不同方式）缺失。这些是较容易解决的问题，因为我们只需进行简单的调整，例如补全额外的参数或更正参数值。

**注意**

*一个有趣的细节是，* `MessageBoxIcon.Hand` *在桌面 PC 上确实有效，因此之所以需要此更新，仅仅是因为我们在第 1 章项目开始时并未同时针对两个平台。*

在将游戏移植到移动设备时，我们会遇到第二类问题：某些函数、方法和事件缺失或对应不同的内容。这类错误可能有点难以修复，因为我们必须查找相关的方法、事件或函数，如果没有完全匹配的，有时必须重写部分程序。

我们将在 `Square` 类中遇到此类错误：Pocket PC 的 `Graphics` 对象比桌面计算机的简单得多，并且不支持用于绘制渐变方块的 `DrawPath` 方法。在这种情况下，我们需要重写该类的整个 `Draw` 方法，使其简单地绘制一个带有实心边框的方块。

此更新的代码将在本章后面的“更新 Square 类”一节中提供。

4010bonus.qxd 2004 年 8 月 20 日 下午 1:27 第 360 页

### 附加章节

修复这些编译错误后，我们的程序将在 Pocket PC 上运行，但一旦我们单击“开始”按钮，它就会因“空引用”错误而中止。

Visual Studio .NET 联机文档指出，在此版本的 .NET Compact Framework 中，我们需要在代码中为图片框显式创建位图。要解决此问题，我们需要在窗体初始化中添加两行额外的代码：

```
PicBackground.Image = New Bitmap(PicBackground.Width, PicBackground.Height)
PicNextBlock.Image = New Bitmap(PicNextBlock.Width, PicNextBlock.Height)
```

这很好地说明了将程序移植到其他平台（例如移动设备）时可能遇到的第三类错误：程序产生运行时错误，因为某些内容（函数、方法或事件）的行为不符合预期。



这类错误比之前提到的错误更难修复，因为错误发生的位置可能与产生错误的位置不同。在我们的示例中，第一次尝试创建`Graphics`对象以在屏幕上绘图时，`Square`类内部出现了错误；但该错误会沿着调用栈向上传播，直到`Start`按钮的`Click`事件。因此，在设置断点并逐步调试之前，我们可能会在调试代码时感到困惑。

一旦修复了这个错误，程序应该可以无错误运行。但当我们点击`Start`按钮时，会发现方块下落的速度比预期的要慢。

这个错误体现了移植程序时我们将遇到的最后一种也是最棘手的一类错误：一切运行正常，但某些行为不符合预期。换句话说，没有错误，但程序没有按计划工作。

有经验的程序员可能已经对程序中发生的情况有了很好的判断：程序运行正常，定时器没问题，碰撞检测代码没有遇到问题，游戏结束检测也按预期工作，但在 Pocket PC 上绘制屏幕的速度比在台式 PC 上慢。

那么，让我们尝试修复这个问题。

如果运行整个程序，我们会发现我们在`Square`类的`Show`和`Hide`方法中创建了`Graphics`对象。在台式 PC 上运行时这没什么大不了的，但在移动设备上运行时，我们需要改进这段代码以使其更快。可以通过在初始化游戏时为每个`pictureBox`创建一个`Graphics`对象，然后将该对象传递给绘图函数来实现。

在接下来的几节中，我们将查看每个游戏类和主窗体所需的更新，以提高游戏速度。

---

**移植 .Nettrix 到 Pocket PC**

**更新 GameEngine 类**

大部分更新将在`GameEngine`类中进行；我们需要添加一些额外的属性和方法，并对`Block`和`Square`类进行调整：

- 需要为窗体上的每个`pictureBox`包含一个`Graphics`对象。
- 需要一个方法来将这些新属性初始化为适当的值。
- 还需要创建一个`Clear`方法来擦除`pictureBox`。

实现这些修改后，我们需要调整游戏的主循环（请记住，在这个游戏中，“循环”是定时器`Tick`事件内的代码），以清除后台缓冲区并刷新它们，并对基类（`Block`和`Square`）进行调整以处理新的逻辑。

对`GameEngine`类的更新如下面的代码清单所示：

```
' Update to Pocket PC - Create rectangles to store the screen position
Public Shared rectBackground As Rectangle

Public Shared rectNextBlock As Rectangle

' Update to Pocket PC - New Global Graphics objects
Public Shared GraphBackground As Graphics

Public Shared GraphNextBlock As Graphics

' Update to Pocket PC : New method to clear the game field and the next block
' images, instead of using the Invalidate method of a pictureBox
Public Shared Sub Clear()
    ' Since we are working in a solid background, we can just draw a solid
    ' rectangle in order to "clear" the game field
    GraphBackground.FillRectangle(New SolidBrush(backcolor), rectBackground)

    ' Clear the “next block” image
    GraphNextBlock.FillRectangle(New SolidBrush(backcolor), rectNextBlock)
End Sub

' Update to Pocket PC : New method Create graphics objects that will
' be used throughout the application
Public Shared Sub Initialize(frmSource As Form, PicBackground As PictureBox, _
    PicNextBlock As PictureBox)

    ' Set the game field backcolor
    backcolor = Color.Black

    ' Update to Pocket PC - Create rectangles to help on drawing to screen
    rectBackground = New Rectangle(0, 0, _
        PicBackground.Width, PicBackground.Height)

    rectNextBlock = New Rectangle(0, 0, _
        PicNextBlock.Width, PicNextBlock.Height)
```



