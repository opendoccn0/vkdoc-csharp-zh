# 第 6 章

快速浏览你在 Spacewar3D 中将要使用的新概念和技术。

请记住，尽管这是一款 3D 游戏，但这里使用的技术仍然处于非常初级的水平。

## DirectX 基础：重温应用程序向导

就像你在 Spacewar 中所做的那样，你将通过使用 DirectX 应用程序向导创建的应用程序外壳来开始这款游戏。不过，这次你将创建一个 Direct3D 应用程序，而不是 DirectDraw 应用程序。

在开始这个 Spacewar3D 项目之前，我们将通过另一个巧妙命名为 `Direct3DTest` 的项目，帮助你理解 DirectX 向导的 Direct3D 方法。（本书中我们非常注重巧妙的命名方法。）向导的第一步是选择你要创建的 DirectX 项目类型。在本例中，它将是一个 Direct3D 项目。你还需要确保告诉向导你要包含 `DirectPlay`、`DirectInput` 和 `DirectAudio`。

图 6-2 展示了第一步的样子。

*图 6-2. Direct3D 应用程序设置*

下一步与你之前在 DirectDraw 向导中所做的不同。

在这里，向导要求你在生成代码之前选择一个模型。选择**茶壶**模型，然后点击**完成**，因为你不需要更改 `DirectPlay` 选项。图 6-3 展示了第二步。如果你想知道为什么茶壶是选项之一，请参阅侧边栏“茶壶情结”。

![Image 93](img/index-292_1.jpg)

![Image 94](img/index-292_2.jpg)

*Spacewar3D：网格、缓冲区和纹理，天哪！*

*图 6-3. 选择你的 3D 模型*

你会看到向导将为你的项目生成一组类文件，如图 6-4 所示，其中许多文件看起来应该与你在 Spacewar 游戏中的经验非常相似。事实上，许多类都是相同的，包括 `DirectPlay`、`DirectAudio` 和 `DirectInput` 类。

*图 6-4. 初始应用程序文件*

## 茶壶情结

1975 年，犹他大学的马丁·纽厄尔担心大学的新计算机实验室没有足够有趣的计算机模型。他的妻子建议对当时他们面前的那套茶具进行建模。他勾勒出茶壶、勺子、杯子和碟子的草图，并将它们手工输入到一台 Textronix 计算机中，作为贝塞尔曲线（一种由四个控制点定义的数学表达式，用于创建平滑曲线）。

茶壶之所以如此有趣，是因为它是一个复杂的形状，可以承受各种阴影、纹理、颜色等。更重要的是，在计算机模型要么非常昂贵、要么必须手工精心输入的时代，它很容易获得。

这个茶壶继续出现在各种计算机演示中，包括 DirectX，它在 `Direct3DX` 实用程序中内置了一个茶壶模型。原始的物理茶壶以及原始的计算机模型，仍然可以在加利福尼亚州山景城的计算机历史博物馆中看到。

你可以在史蒂夫·贝克的“犹他茶壶简史”（http://sjbaker.org/teapot/）中阅读更多关于茶壶历史的内容。

在深入探讨程序的实现之前，你需要回顾一些额外的概念。你会记得，在第 3 章中，我们介绍了一些关于顶点缓冲区的基础知识。然而，DirectX 还包含了索引缓冲区的概念，它在性能和内存消耗方面都提供了额外的效率。

还记得第 3 章代码的最后部分有一个带有移动纹理的旋转立方体吗？还记得 `OnVertexBufferCreate` 方法有多长吗？

嗯，你可能也注意到了代码中存在一种模式。许多顶点共享相同的 `x`、`y` 和 `z` 位置。索引缓冲区允许你存储常见的顶点位置，并通过创建使用索引缓冲区而不是长列表顶点来渲染的对象，一遍又一遍地重复使用它们。例如，第 3 章中的立方体有 36 个顶点条目，但一个立方体只有 8 个顶点，这意味着其中 24 个顶点条目是冗余的。索引缓冲区实际上允许你存储一组最小的顶点，然后使用索引号指向该顶点。仅在一个立方体上使用索引缓冲区，就可以节省超过一半的顶点缓冲区立方体所需的内存。现在考虑一下，复杂的图形模型有成千上万个顶点。你可以很快看出，对于较大的模型，索引缓冲区可以节省巨大的空间。

理解索引缓冲区的理论很重要，因为 DirectX 的计算机模型原生格式——网格，本质上是一个定义模型几何形状的顶点集合，包括索引缓冲区。网格代表了 DirectX 3D 能力的基本构建块，并在 Spacewar3D 中广泛使用。`Direct3DTest` 项目中的茶壶也是一个网格。

你可以在 DirectX SDK 目录层次结构中（在 `Samples\Media` 下查找）找到几个以 `.x` 文件扩展名结尾的示例网格文件。你可以使用 SDK 中提供的 `MeshView.exe` 实用程序查看这些文件，或者修改你的 `Direct3DTest` 代码，使其指向示例目录中的一个网格，而不是使用传统的茶壶。

现在，我们将把注意力转回到示例程序上。我们将专注于演示程序的 3D 方面，从 `Main` 类开始，并逐步引导你完成应用程序。

`Main` 类基本上是一个简单的外壳，它启动执行所有实际工作的类 `GraphicsClass`，该类继承自 `d3dapp.vb` 文件中的 `GraphicsSample` 类。从以下代码可以看出，`Main` 类所做的只是实例化一个新的 `GraphicsClass`，创建示例窗口，设置 Direct3D 设备和屏幕分辨率，然后启动 `GraphicsClass` 运行。

```vb
Public Class MainClass

    Private graphics As GraphicsClass = Nothing

    '/ <summary>
    ' 应用程序的主入口点。
    '/ </summary>

    Public Shared Sub Main()
        Dim M As New MainClass()
    End Sub

    Public Sub New()
        Try
            Graphics = New GraphicsClass()
            If Graphics.CreateGraphicsSample() Then
                Graphics.Run()
            End If
        Catch E As DirectXException
        End Try
    End Sub

End Class
```

`GraphicsClass` 的构造函数位于 `D3DMesh.vb` 文件中，同样简单。它所做的只是设置音频、输入和网络设备。但是，不要忘记，因为 `GraphicsClass` 继承自 `GraphicsSample`，所以 `GraphicsSample` 的默认构造函数会*首先*被调用。



