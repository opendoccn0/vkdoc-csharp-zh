# 第 2 章 认识 MonoGame 框架

完成本章后，你将能够：

- 使用`Microsoft Visual Studio`集成开发环境（IDE）最重要的功能
- 使用最合适的`MonoGame`项目开发模板
- 描述`MonoGame`项目中所有相关文件的功能
- 处理`MonoGame`项目和应用程序结构
- 使用`Draw/Update`循环的功能和操作

在全身心投入游戏创作之前，最好先熟悉你将使用的开发环境。贯穿本书的主要工具是`Visual Studio Express`和`MonoGame`。

编程游戏背后的基本概念独立于任何特定的操作系统或移动设备。出于本书和学习 2D 游戏开发通用构建块的目的，我们将使用`Windows Desktop`模板构建示例，任何使用安装了`Visual Studio`和`MonoGame`的 Windows 机器的用户都可以使用该模板。

`MonoGame`旨在实现最大程度的代码复用和跨平台移植的便捷性，因此一旦你对构建 2D 游戏充满信心，你就可以选择为所有流行的操作系统（包括 Windows、Mac OS 和 Linux）以及大多数流行的移动平台（包括 Windows Phone、iOS 和 Android）开发游戏。

`MonoGame`甚至兼容为 Playstation Mobile 和 OUYA 主机构建游戏，并且跨平台支持正在不断改进。

**注意** `MonoGame`是免费的，但你最终可能针对的某些平台可能还有其他要求或成本。例如，要针对 Mac OS 或 iOS，你需要一台 Mac；某些移动平台需要付费的开发者许可证才能销售或分发你的游戏。有关当前要求的更多信息，请参见 [`monogame.net/price`](http://monogame.net/price)。

![](img/index-19_1.jpg)

## Visual Studio 开发环境

要跟上进度，你需要下载并安装`Visual Studio`和`MonoGame`。如果你尚未安装这些软件包，可以在继续之前参考第 1 章中“下载和安装开发工具”一节的下载和安装说明。

安装好所需工具后，你就可以开始创建第一个项目了。幸运的是，带有`MonoGame`的`Visual Studio Express`让你可以轻松创建新项目。

**在 Visual Studio 中创建 MonoGame 项目**

1. 打开`Visual Studio`。按键盘上的`Ctrl+Shift+N`，或者选择“文件”➤“新建项目”，如下图所示。“新建项目”窗口将会出现。

![](img/index-20_1.jpg)

2. 在“已安装的模板”部分下，展开`Visual C#`部分，然后选择`MonoGame`。将显示适用于 Windows 和各种移动设备的模板列表。你可以参考下图中的示例：

3. 从“已安装的模板”中选择`MonoGame Windows OpenGL Project`。模板的简短描述将显示在右侧。

4. 将项目命名为`SimpleMono`。

**注意** 你也可以指定项目的解决方案名称。（默认情况下，解决方案名称将与项目名称相同。）

5. 如果需要，你可以在文件系统中指定项目的位置（默认位置是`C:\你的用户名\Documents\Visual Studio 2012\Projects`下的`Projects`文件夹）。

6. 单击“确定”按钮。

![](img/index-21_1.jpg)

`Visual Studio`会为你生成一个名为`SimpleMono`的`MonoGame`项目。该项目包含几个默认文件，这些文件又包含项目编译和运行所需的最小代码框架。

## 现在就可以启动程序了：选择 `Debug ➤ Start Debugging`，或按键盘上的 `F5` 键。随后会弹出一个新窗口，显示一个空荡的矢车菊蓝色游戏世界。图 2-1 展示了运行默认项目（尚未包含实际内容）时的样子。

*图 2-1：运行默认游戏项目*

> ■ **注意** 如果在编译或运行你的 `SimpleMono` 游戏项目时遇到任何问题，请参考下面的故障排除建议。

要停止程序，可以关闭游戏世界窗口，也可以在 Visual Studio 中选择 `Debug ➤ Stop Debugging`。

你已经成功运行了第一个 MonoGame 项目。既然项目能够正常工作，接下来就借助它来熟悉 IDE 的界面。

如果在编译或运行 `SimpleMono` 项目时遇到任何问题，请参考下面的故障排除建议。如果没有遇到问题，可以直接跳过这些部分。

![](img/index-22_1.jpg)

## 第 2 章 ■ 熟悉 MonoGame 框架

## 故障排除：仅限 Windows 8 系统

如果你使用的是 Microsoft Windows 8 操作系统的计算机，可能会遇到这样的错误：在点击编译并运行时，IDE 提示找不到 `SDL.dll` 文件，如图 2-2 所示。

*图 2-2：Windows 8 下的错误界面*

幸运的是，这个错误很容易修复：移除错误的引用，然后重新建立对 `SDL.dll` 文件的正确引用。操作步骤如下。

![](img/index-23_1.jpg)

![](img/index-23_2.jpg)

1. 移除错误引用：右键单击 `SDL.dll` 文件，然后按图示将其移除。

2. 添加对正确 `SDL.dll` 文件位置的新引用：右键单击 `SimpleMono` 项目，选择 `Add ➤ Existing Item`，如图所示。

![](img/index-24_1.jpg)

![](img/index-24_2.jpg)

3. 在文件对话框中，确保将筛选器设为 `All Files (*.*)`，然后导航到：  
   `C:\Program Files (x86)\MonoGame\v3.0\Assemblies\WindowsGL`  
   选中 `SDL.dll`，点击 `Add`，如图所示。

现在，你的 MonoGame 项目应该可以正常编译和运行了。

## 故障排除：OpenGL 错误

尝试运行 `SimpleMono` 项目时，你可能会遇到如图 2-3 所示的错误。

*图 2-3：Visual Studio 中的错误界面*

![](img/index-25_1.jpg)

这意味着你的显卡设备驱动程序与 OpenGL 3 不兼容。你需要更新显卡驱动程序，或者换用合适的显卡，才能继续学习本书后面的示例。

## Visual Studio 布局与解决方案资源管理器

初次查看图 2-4 所示的 Visual Studio 开发环境时，你会发现它主要分为四个区域：

- **主窗口：** 显示当前所选文件的源代码或信息
- **错误列表窗口：** 显示代码中的语法错误
- **解决方案资源管理器窗口：** 显示当前解决方案中的项目和文件
- **属性窗口：** 显示当前所选对象的属性

*图 2-4：Visual Studio 的主窗口、错误列表、解决方案资源管理器和属性窗口* 18

![](img/index-26_1.jpg)

> ■ **注意** 如果你的 IDE 中没有看到“错误列表”、“解决方案资源管理器”或“属性”窗口，请单击“视图”菜单，然后选择缺失窗口的名称，即可在 IDE 中显示它。

由于解决方案资源管理器是这几个窗口中最不太直观的一个，因此值得更详细地了解。在图 2-5 中可以看到，`SimpleMono` 解决方案包含一个项目：`SimpleMono`。这个项目就是游戏项目本身。项目内有一个 `Content` 文件夹，用于存放游戏的资源，如图像和声音。图 2-5 中可以看到对 `Content` 文件夹的引用。

*图 2-5：解决方案资源管理器窗口*

*表 2-1：各文件的用途*

| 文件/文件夹 | 用途 |
|-------------|------|
| `Icon.ico` | 应用程序窗口左上角的图标 |
| `Properties/AssemblyInfo.cs` | 游戏的配置和信息——例如窗口标题和全局唯一标识符 (GUID)，用于给游戏一个唯一的名称。后续会进一步介绍该文件的内容。 |
| `Program.cs` | 包含 `main()` 函数。后续会介绍该文件的内容。 |
| `Game1.cs` | 游戏的源代码。后续会介绍该文件的内容。 |
| `References` | 对所有必需系统库（包括 MonoGame 库）的引用 |
| `SDL.dll` | 这是 Simple DirectMedia Layer 运行时库。该库应安装在 `C:\Program Files (x86)\MonoGame\v3.0\Assemblies\WindowsGL` 目录下，并在编译本项目时被复制到包含游戏程序的文件夹中。 |

在开发游戏的过程中，你需要修改其中大部分文件以适应游戏的需求，尤其是 `Game1.cs`。除了你自己创建的源代码文件外，`Game1.cs` 是存放游戏逻辑的地方。不过，在更详细地研究源代码之前，先来看看文件系统中你创建的项目，以便理解它与解决方案资源管理器之间的关系。

## 文件系统与解决方案资源管理器的关系

打开文件系统中 `SimpleMono` 项目所在的位置。文件夹内容应与图 2-6 类似。让我们更仔细地检查这些文件。当你创建项目时，Visual Studio 会生成 `SimpleMono.sln` 和 `SimpleMono.suo` 文件。`SimpleMono.sln` 是项目解决方案描述文件，而 `SimpleMono.suo` 记录了与当前解决方案相关的各种 Visual Studio 设置。

*图 2-6：SimpleMono 项目文件夹的内容*

打开 `SimpleMono\SimpleMono` 子文件夹（图 2-7），你会看到其中包含你在 Visual Studio 解决方案资源管理器中看到的文件和文件夹——此外还多出了几个。`bin` 和 `obj` 文件夹在解决方案资源管理器中默认是隐藏的。它们分别包含项目的可执行文件和编译后的文件。`SimpleMono.csproj` 文件包含项目描述，同样被解决方案资源管理器隐藏。最后一个额外的文件是 `OpenTK.dll`，即 Open Toolkit 运行时库。默认情况下，`OpenTK.dll` 也安装在 `C:\Program Files (x86)\MonoGame\v3.0\Assemblies\WindowsGL` 目录下。与 `SDL.dll` 一起，这些运行时库允许你的 MonoGame 项目访问底层图形和媒体功能。其余文件都在解决方案资源管理器中显示，并在表 2-1 中进行了描述。

![](img/index-28_1.jpg)

*图 2-7：SimpleMono\SimpleMono 项目文件夹的内容*

> ■ **注意** 要在解决方案资源管理器中显示隐藏文件，请单击解决方案资源管理器窗口左上角的“显示/隐藏”按钮。

## 理解 MonoGame 框架



你应该了解的第一个文件是 `AssemblyInfo.cs`。你可以在 `解决方案资源管理器` 的 `Properties` 文件夹中找到它。总的来说，`AssemblyInfo.cs` 并不是最有趣的源文件，但仍有几个重要的方面值得探讨，首先是游戏窗口的标题。下面的代码展示了该文件的内容。第一行是 `[assembly: AssemblyTitle("SimpleMono")]`。这行自动生成的代码会在项目执行时将游戏窗口的标题设置为 `SimpleMono`。在这一行之后，还有许多关于项目的其他描述信息，包括公司名称和商标。另外，请注意 `[assembly: Guid("64ac7fb4-d5bf-45ed-b760-92ca9bfc3905")]` 这行代码，它表示为此项目生成的唯一 ID。

```csharp
// General Information about an assembly is controlled through the following
// set of attributes. Change these attribute values to modify the information
// associated with an assembly.

[assembly: AssemblyTitle("SimpleMono")]
[assembly: AssemblyProduct("SimpleMono")]
[assembly: AssemblyDescription("")]
[assembly: AssemblyCompany("")]
[assembly: AssemblyCopyright("Copyright © 2013")]
[assembly: AssemblyTrademark("")]
[assembly: AssemblyCulture("")]

// Setting ComVisible to false makes the types in this assembly not visible
// to COM components. If you need to access a type in this assembly from
// COM, set the ComVisible attribute to true on that type.
[assembly: ComVisible(false)]

// The following GUID is for the ID of the typelib if this project is exposed to COM
[assembly: Guid("64ac7fb4-d5bf-45ed-b760-92ca9bfc3905")]
```

## 第 2 章 ■ 了解 MonoGame 框架

下一个值得关注的文件是 `Program.cs`。这个源文件负责运行你的游戏。换句话说，它包含了 `main()` 函数，即代码执行的入口点。首先，在下面代码的顶部是 `using System;` 语句。对于有其他语言经验的开发者来说，这一行的 `using` 关键字类似于 C++ 的 `include` 和 Java 的 `import`。查看 `main()` 内部，你会看到代码实例化了一个 `Game1` 对象，并调用了它的 `Run()` 方法。

> **注意：** 刚开始时，最好不要修改此文件。尽量将所有游戏代码放在 `Game1` 对象和你创建的其他文件中。

```csharp
#region Using Statements
using System;
using System.Collections.Generic;
using System.Linq;
#endregion

namespace BookExample
{
#if WINDOWS || LINUX
    /// <summary>
    /// The main class.
    /// </summary>
    public static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            using (var game = new Game1())
                game.Run();
        }
    }
#endif
}
```

项目生成的最后一个需要查看的源文件是 `Game1.cs`。下面的代码展示了一个简化的 `Game1.cs` 示例。首先请注意，该文件继承自 MonoGame 的 `Game` 类。这使 `Game1` 类能够访问那些旨在协助常见游戏任务（如初始化、渲染、加载和更新）的代码。你可以从为你生成的这些重写函数（如下所示）中看到这一点。这些函数由 MonoGame 的 `Game` 库按固定顺序调用，以支持正确的初始化和运行时功能。由于你会频繁使用这些 `Game` 函数，后续章节将更深入地探讨它们。

```csharp
namespace BookExample
{
    public class Game1 : Game
    {
        GraphicsDeviceManager graphics;
        SpriteBatch spriteBatch;

        public Game1()
        {
            ...
        }

        protected override void Initialize()
        {
            ...
        }

        protected override void LoadContent()
        {
            ...
        }

        protected override void UnloadContent()
        {
            ...
        }

        protected override void Update(GameTime gameTime)
        {
            ...
        }

        protected override void Draw(GameTime gameTime)
        {
            ...
        }
    }
}
```


## 第 2 章 ■ 认识 MonoGame 框架

**注意** 我们继承的 `Game` 类的完整名称实际上是 `Microsoft.Xna.Framework.Game`。因此，你有时可能会看到 `Game1` 类定义如下：

```
public class Game1 : Micrrosoft.Xna.Framework.Game { ... }
```

其中写出了 `Game` 类的完整名称。两种写法结果相同：无论是否使用 `Game` 类的完整名称，我们都是在定义 `Microsoft.Xna.Framework.Game` 的子类。在接下来的讨论中，我们选择使用完整名称，以避免 `Game` 和 `Game1` 类之间产生混淆。

### `Microsoft.Xna.Framework.Game` 类

与大多数类一样，`Microsoft.Xna.Framework.Game` 的子类以构造函数开始。构造函数负责分配和初始化游戏的内部内存，同时通过创建并初始化图形硬件来处理 MonoGame 的内部初始化。如下代码体现了这一点，其中 `Game1` 类的构造函数包含一行 `graphics = new GraphicsDeviceManager(this)`。这行代码使 MonoGame 能够获取并准备你机器上的图形设备，以便你将其用于游戏。

```
namespace Book_Example
{
    /// <summary>
    /// 这是你的游戏主类型
    /// </summary>
    public class Game1 : Game
    {
        GraphicsDeviceManager graphics;
        SpriteBatch spriteBatch;

        public Game1()
        {
            graphics = new GraphicsDeviceManager(this);
            Content.RootDirectory = "Content";
        }
        ...
    }
}
```

接下来会调用 `Initialize()` 函数。该函数负责初始化游戏的图形需求，例如窗口大小。不过，默认情况下，`Initialize()` 函数中只包含对其基类函数的调用 `base.Initialize()`，如下例所示。正如你在本书后续许多示例中会看到的，你通常会在这个函数中添加自定义的非默认初始化代码。

```
protected override void Initialize()
{
    // TODO: 在此添加你的初始化逻辑
    base.Initialize();
}
```

在 `Initialize()` 函数之后，MonoGame 会调用下面的 `LoadContent()` 函数。这个函数顾名思义：它加载项目中的所有内容或资源，例如游戏美术和音频。需要注意的是，该函数在每次执行中只调用一次。类似地，`UnloadContent()` 也是每次执行只调用一次。不过你可能已经猜到，`UnloadContent()` 是在游戏结束时调用的。它应当卸载由 `LoadContent()` 加载的所有内容。

```
/// <summary>
/// LoadContent 在每个游戏中只调用一次，用于加载所有内容。
/// </summary>
protected override void LoadContent()
{
    // 创建一个新的 SpriteBatch，可用于绘制纹理。
    spriteBatch = new SpriteBatch(GraphicsDevice);
    // TODO: 在此使用 this.Content 加载你的游戏内容
}
```

```
/// <summary>
/// UnloadContent 在每个游戏中只调用一次，用于卸载所有内容。
/// </summary>
protected override void UnloadContent()
{
    // TODO: 在此卸载所有非 ContentManager 内容
}
```

接下来两个函数 `Update()` 和 `Draw()` 与 `LoadContent()`、`UnloadContent()` 的行为有根本不同：它们在游戏执行期间每秒会被调用多次。例如，`Draw()` 每秒调用 60 次，而 `Update()` 调用频率甚至更高，这很常见。

`Update()` 函数处理游戏状态的任何变化，还负责轮询输入设备。这意味着，每当游戏世界中游戏对象的位置被修改，或者需要检查输入设备（如控制器）的状态时，这种变化都会通过 `Update()` 函数传递。下面的代码展示了 `Update()` 函数轮询游戏手柄的状态以确定是否应退出游戏。

```
protected override void Update(GameTime gameTime)
{
    // 允许游戏退出
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
        this.Exit();
}
```

```csharp
// TODO: 在此处添加你的更新逻辑

base.Update(gameTime);

}
```

每次调用 `Draw()` 函数时，它都会将游戏世界绘制到屏幕上，调用频率通常约为每秒 60 次。`Draw()` 在每个周期内清除屏幕，并重新绘制所有渲染的游戏对象。在本游戏的示例代码中，每个绘制周期都会用矢车菊蓝清除屏幕。

■ **注意** 通常情况下，`Draw()` 函数的调用频率与显示器的刷新频率相近，但这两种频率彼此完全独立。例如，更改显示器的刷新率不会影响 `Draw()` 函数的调用频率。

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);
    // TODO: 在此处添加你的绘制代码
    base.Draw(gameTime);
}
```

需要注意的是，`Update()` 和 `Draw()` 的目的和操作是明确且不同的。

`Update()` 函数应更新游戏状态（通常通过修改实例变量），并且绝不应进行任何绘制；而 `Draw()` 函数应仅显示游戏状态（通常通过渲染相关的实例变量），并且绝不应改变游戏状态。将这两个功能混淆会引发许多问题。

![](img/index-33_1.jpg)

## 第 2 章 ■ 熟悉 MonoGame 框架

## 添加、绘制和控制内容

现在你已经对 MonoGame 的 `Game` 类提供的部分功能有了基本了解，接下来我们将逐步完成在屏幕上绘制和控制内容的过程。

■ **注意** 你可以使用游戏控制器或计算机键盘来开发和测试 MonoGame 项目。对于本书中的每个项目，我们列出了两种操作方式。在编写本书项目时，我们使用了 Xbox 360 控制器。你可以使用兼容 Xbox 360 的控制器，也可以直接使用计算机键盘。本章后面的输入包装器项目将向你展示如何简化输入选项，这样你就不必担心使用哪种输入类型了。

### 绘制与控制项目

本项目演示如何将图像加载到 MonoGame 项目中，将这些图像文件作为纹理进行绘制，并控制它们的位置。图 2-8 展示了项目运行时的示例效果。

***图 2-8.** 运行中的绘制与控制项目*

![](img/index-34_1.jpg)

第 2 章 ■ 熟悉 MonoGame 框架

项目的控制方式如下：

- **控制器上的返回按钮 或 键盘上的 F1 键：** 退出程序
- **左摇杆 或 键盘上的 WSAD 键：** 移动白色背景的图像
- **右摇杆 或 键盘上的方向键：** 移动透明背景的图像

项目的目标如下：

- 理解并体验使用 `Content` 文件夹和外部图像
- 理解 `.jpg` 与 `.png` 图像之间的差异（透明度）
- 处理简单的游戏状态（图像的位置）
- 体验基本的绘制坐标系以及 `Update`/`Draw` 循环

### 创建绘制与控制项目

1. 首先，创建一个新项目并将其命名为 `DrawAndControl`。回顾一下，本书使用的是 MonoGame Windows OpenGL 项目模板；如果需要，你可以参考“Visual Studio 开发环境”一节，其中提供了更详细的操作步骤。

2. 接下来，将图像添加到游戏的内容项目中。将一个 `.jpg` 文件和一个 `.png` 文件添加到项目中。本示例使用 `UWB.jpg` 和 `UWB.png`，你可以在示例代码的 `Chapter02\ImagesUsed` 文件夹中找到它们。

要添加图像，请右键单击 `Content` 文件夹，然后选择“添加”➤“现有项”，如下图所示。添加到项目中的图像在项目生成时会被复制到 bin 文件夹。这些图像必须存在于 bin 文件夹中，以便作为游戏的一部分进行部署。

![](img/index-35_1.jpg)
```


# 第 2 章 ■ 了解 MonoGame 框架

**请注意**，.png 格式支持透明度（即 alpha 通道），而 .jpg 格式不支持。图片格式支持透明度意味着图像的某些区域可以完全透明或部分透明。当图像含有透明区域时，这些区域会由背景填充。如图 2-7 所示，在运行 Draw and Control 项目时，具备透明支持与不具备透明支持的区别一目了然。

另一种向 `Content` 文件夹添加图片的方式是：从文件系统中将图片直接拖放到 `Content` 文件夹中。不过，采用这种方式时，你必须手动为所添加的图片设置 `Content` 的生成属性。以下步骤展示了具体操作流程。

a. 右键点击你刚刚拖入 `Content` 文件夹的图片，选择“属性”，如下图所示。

b. 在对应的属性窗口中，确保“生成操作”设置为“内容”，如下图所示。

![](img/index-36_1.png)

![](img/index-36_2.jpg)

# 第 2 章 ■ 了解 MonoGame 框架

c. 此外，仍在属性窗口中，确保“复制到输出目录”选项设置为“如果较新则复制”，如下图所示。

3.  将图片放入项目后，现在可以定义游戏状态了。在 `Game1` 类中插入以下代码行即可。

a. 声明下列实例变量：`Texture2D` 类型的 `mJPGImage`、`Vector2` 类型的 `mJPGPosition`、`Texture2D` 类型的 `mPNGImage` 和 `Vector2` 类型的 `mPNGPosition`，如以下代码所示：

```
public class Game1 : Game
{
    GraphicsDeviceManager mGraphics;
    SpriteBatch mSpriteBatch;

    // Support for loading and drawing the JPG image
    Texture2D mJPGImage; // The UWB-JPG.jpg image to be loaded
    Vector2 mJPGPosition; // Top-Left pixel position of UWB-JPG.jpg

    // Support for loading and drawing of the PNG image
    Texture2D mPNGImage; // The UWB-PNG.png image to be loaded
    Vector2 mPNGPosition; // Top-Left pixel position of UWB-PNG.png

    ...
}
```

■ **注意** 本书遵循如下命名约定：所有实例变量均以小写字母“m”开头。请注意，在上面的代码清单中，我们已经相应重命名了模板中的 `SpriteBatch` 和 `Graphics` 变量。

d. 接下来，在 `Initialize()` 函数中设置图片的起始位置，并在 `LoadContent()` 函数中加载外部图片，从而初始化游戏状态：

```
protected override void Initialize()
{
    // Initialize the initial image positions.
    mJPGPosition = new Vector2(10f, 10f);
    mPNGPosition = new Vector2(100f, 100f);

    // Important to let the base class perform its initialization
    base.Initialize();
}

protected override void LoadContent()
{
    // Create a new SpriteBatch, which can be used to draw textures.
    mSpriteBatch = new SpriteBatch(GraphicsDevice);

    // Load the images.
    mJPGImage = Content.Load<Texture2D>("UWB-JPG");
    mPNGImage = Content.Load<Texture2D>("UWB-PNG");
}
```

4.  图片已加载就绪，现在可以将它们绘制到游戏世界中了。你可以使用提供的 `SpriteBatch` 对象来完成。如下方代码所示，调用 `SpriteBatch.Begin()` 可初始化绘制过程，而两次 `SpriteBatch.Draw()` 调用则将图片添加到待渲染的批次中。当所有需要的绘制完成后，通过调用 `SpriteBatch.End()` 函数来刷新并显示已绘制的图片。请注意，在 `SpriteBatch.End()` 函数中，你只需将图片渲染在对应位置即可绘制出游戏状态。应避免在 `Draw()` 函数中修改游戏状态信息。

■ **重要** 除了少数例外情况，对游戏状态的修改应放在 `Update()` 函数中。混用这两个函数会引发问题，因为它们的调用频率彼此独立。

```
protected override void Draw(GameTime gameTime)
{
    // Clear to background color
```



```csharp
GraphicsDevice.Clear(Color.CornflowerBlue);

mSpriteBatch.Begin(); // Initialize drawing support

// Draw the JPGImage
mSpriteBatch.Draw(mJPGImage, mJPGPosition, Color.White);

// Draw the PNGImage
mSpriteBatch.Draw(mPNGImage, mPNGPosition, Color.White);

mSpriteBatch.End(); // Inform graphics system we are done drawing

base.Draw(gameTime);

}
```

5. 最后一步是根据用户输入更新图像的位置。如下面的代码所示，每次更新时，通过游戏手柄的拇指摇杆位移值来增加图像的当前位置。这里请注意，`Update()` 函数仅通过更改各种实例变量来更新游戏状态。应避免在 `Update()` 函数中绘制任何游戏对象。此外，如果你更喜欢使用鼠标和键盘，也提供了相应的代码。键盘和鼠标都是通过轮询当前状态以获取感兴趣的按键或按钮，并修改相应的值。从此时起，项目将仅使用游戏控制器进行输入。如果你希望使用键盘和鼠标，则需要将代码添加到你的项目中。

```csharp
protected override void Update(GameTime gameTime)
{
    #region Game Controller
    // Allows the game to exit
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
        this.Exit();

    // Update the image positions with left/right thumbsticks
    mJPGPosition += GamePad.GetState(PlayerIndex.One).ThumbSticks.Left;
    mPNGPosition += GamePad.GetState(PlayerIndex.One).ThumbSticks.Right;
    #endregion

    #region Keyboard
    // Allows the game to exit
    if (Keyboard.GetState().IsKeyDown(Keys.Escape))
        this.Exit();

    // Update the image positions with Arrow keys
    if (Keyboard.GetState().IsKeyDown(Keys.Left))
        mJPGPosition.X--;
    if (Keyboard.GetState().IsKeyDown(Keys.Right))
        mJPGPosition.X++;
    if (Keyboard.GetState().IsKeyDown(Keys.Up))
        mJPGPosition.Y--;
    if (Keyboard.GetState().IsKeyDown(Keys.Down))
        mJPGPosition.Y++;

    // Update the image positions with AWSD
    if (Keyboard.GetState().IsKeyDown(Keys.A))
        mPNGPosition.X--;
    if (Keyboard.GetState().IsKeyDown(Keys.D))
        mPNGPosition.X++;
    if (Keyboard.GetState().IsKeyDown(Keys.W))
        mPNGPosition.Y--;
    if (Keyboard.GetState().IsKeyDown(Keys.S))
        mPNGPosition.Y++;
    #endregion

    #region Mouse
    // Poll mouse state
    MouseState mMouseState = Mouse.GetState();

    // If left mouse button is pressed
    if (mMouseState.LeftButton == ButtonState.Pressed)
        mJPGPosition = new Vector2(mMouseState.X, mMouseState.Y);

    // If right mouse button is pressed
    if (mMouseState.RightButton == ButtonState.Pressed)
        mPNGPosition = new Vector2(mMouseState.X, mMouseState.Y);
    #endregion

    base.Update(gameTime);
}
```

项目现已准备就绪。生成项目以检查是否出现错误。如果没有，则运行项目并移动图像来探索程序。

■ 注意：如果你使用游戏手柄，请记得在执行程序之前将其连接好。

![](img/index-40_1.jpg)

第 2 章 ■ 了解 MonoGame 框架

用键盘封装游戏手柄

如前例所示，MonoGame 支持游戏手柄、键盘和鼠标。然而，要同时支持这三种输入设备，可能需要大量代码，并且会使新概念的解释和学习变得复杂。在本示例中，我们引入了 `InputWrapper` 类，用键盘来封装游戏手柄的功能。这样一来，你可以继续阅读并动手尝试本书中的示例，既可以使用游戏手柄，也可以使用键盘，而无需关心它们各自的细节。

Input Wrapper 项目

本项目演示了如何统一与游戏手柄和键盘输入设备的交互。图 2-9 展示了项目运行时的示例。请注意，本项目看起来与上一个项目完全相同，唯一的区别在于处理用户输入的代码。


***图 2-9.** *正在运行的输入封装项目*

项目的控制方式如下：

- **返回按钮（控制器上）或键盘上的`F1`键：** 退出程序
- **左摇杆或键盘上的`WSAD`键：** 移动带有白色背景的图像
- **右摇杆或键盘上的方向键：** 移动带有透明背景的图像

![](img/index-41_1.jpg)

![](img/index-41_2.jpg)

第 2 章 ■ 了解 MonoGame 框架

项目的目标如下：

- 了解如何设计一个封装类来统一游戏手柄和键盘输入

## 创建 Input Wrapper 项目

1. 首先创建一个新项目，并将其命名为`InputWrapper`。
2. 在项目名称上右键单击，选择“添加 ➤ 新项”，将新的源文件添加到项目中，如下图所示。
3. 选择新的 C# 类，并将文件命名为`InputWrapper.cs`，如下图所示。

第 2 章 ■ 了解 MonoGame 框架

4. 双击新创建的`InputWrapper.cs`文件，将其打开进行编辑。

   a. 使用以下 using 语句，包含用于处理键盘输入的必要库的引用。

   ```csharp
   using Microsoft.Xna.Framework;
   using Microsoft.Xna.Framework.Input;
   using Microsoft.Xna.Framework.Graphics;
   ```

   b. 在`InputWrapper`类外部定义`AllInputButtons`，这是一个内部结构体，用于捕获游戏手柄的按钮功能。`internal`关键字确保`AllInputButtons`结构体只能在此库内部访问。

   ```csharp
   internal struct AllInputButtons
   {
       ...
   }
   ```

   c. 在`AllInputButtons`结构体内部，定义我们将使用的所有按钮对应的按键。如下所示，我们为游戏手柄的`A`按钮定义`K`键，为`B`按钮定义`L`键，依此类推。

   ```csharp
   private const Keys kA_ButtonKey = Keys.K;
   private const Keys kB_ButtonKey = Keys.L;
   private const Keys kX_ButtonKey = Keys.J;
   private const Keys kY_ButtonKey = Keys.I;
   private const Keys kBack_ButtonKey = Keys.F1;
   private const Keys kStart_ButtonKey = Keys.F2;
   ```

   **注意：** 以字母`k`开头的变量表示常量。

   d. 继续在`AllInputButtons`结构体中工作，定义一个`GetState()`函数，用于轮询对应的键盘按键或已连接的游戏手柄按钮的状态。注意轮询状态的顺序：键盘优先于游戏手柄。这个顺序意味着当游戏手柄和键盘同时存在时，如果玩家同时按下键盘按键和对应的游戏手柄按钮，我们将处理键盘输入。

   ```csharp
   private ButtonState GetState(ButtonState gamePadButtonState, Keys key)
   {
       if (Keyboard.GetState().IsKeyDown(key))
           return ButtonState.Pressed;
       if ((GamePad.GetState(PlayerIndex.One).IsConnected))
           return gamePadButtonState;
       return ButtonState.Released;
   }
   ```

   e. 在`AllInputButtons`结构体中的最后任务是定义具有相应按钮名称的访问器，这些访问器将调用`GetState()`函数。以下展示了`A`、`B`、`Back`、`Start`、`X`和`Y`按钮的访问器。

   ```csharp
   public ButtonState A {
       get { return GetState(GamePad.GetState(PlayerIndex.One).Buttons.A,
           kA_ButtonKey); } }
   public ButtonState B {
       get { return GetState(GamePad.GetState(PlayerIndex.One).Buttons.B,
           kB_ButtonKey); } }
   public ButtonState Back {
       get { return GetState(GamePad.GetState(PlayerIndex.One).Buttons.Back,
           kBack_ButtonKey); } }
   public ButtonState Start {
       get { return GetState(GamePad.GetState(PlayerIndex.One).Buttons.Start,
           kStart_ButtonKey); } }
   public ButtonState X {
       get { return GetState(GamePad.GetState(PlayerIndex.One).Buttons.X,
           kX_ButtonKey); } }
   public ButtonState Y {
       get { return GetState(GamePad.GetState(PlayerIndex.One).Buttons.Y,
           kY_ButtonKey); } }
   ```

   f. 我们必须重复前面的步骤 b 到 e，以定义用于封装游戏手柄扳机和摇杆的内部结构体`AllInputTriggers`和`AllThumbSticks`。

根据您提供的文件内容，需要翻译的文本实际上已经是中文，因此无需再进行翻译。以下是与原文相同的中文内容（已核验格式与注意事项）：


## `AllInputTriggers`示例

对于`AllInputTriggers`，左右扳机被定义为`N`和`M`键，键盘扳机将返回浮点值`0.75`。函数`GetTriggerState()`实现了类似的优先级：在检查游戏手柄之前先检查键盘。

```csharp
internal struct AllInputTriggers
{
    private const Keys kLeftTrigger = Keys.N;
    private const Keys kRightTrigger = Keys.M;
    const float kKeyTriggerValue = 0.75f;

    private float GetTriggerState(float gamePadTrigger, Keys key)
    {
        if (Keyboard.GetState().IsKeyDown(key))
            return kKeyTriggerValue;
        if ((GamePad.GetState(PlayerIndex.One).IsConnected))
            return gamePadTrigger;
        return 0f;
    }

    public float Left
    {
        get { return GetTriggerState(
            GamePad.GetState(PlayerIndex.One).Triggers.Left,
            kLeftTrigger); }
    }

    public float Right
    {
        get { return GetTriggerState(
            GamePad.GetState(PlayerIndex.One).Triggers.Right,
            kRightTrigger); }
    }
}
```

## `AllThumbSticks`示例

对于`AllThumbSticks`，左摇杆的正负 X 轴移动映射到`A`和`D`键，对应的 Y 轴移动映射到`W`和`S`键。右摇杆的移动映射到对应的箭头键。定义的`ThumbStickState()`函数会同时轮询游戏手柄和键盘，累加返回的移动值。

```csharp
internal struct AllThumbSticks
{
    const Keys kLeftThumbStickUp = Keys.W;
    const Keys kLeftThumbStickDown = Keys.S;
    const Keys kLeftThumbStickLeft = Keys.A;
    const Keys kLeftThumbStickRight = Keys.D;
    const Keys kRightThumbStickUp = Keys.Up;
    const Keys kRightThumbStickDown = Keys.Down;
    const Keys kRightThumbStickLeft = Keys.Left;
    const Keys kRightThumbStickRight = Keys.Right;
    const float kKeyDownValue = 0.75f;

    private Vector2 ThumbStickState(Vector2 thumbStickValue,
        Keys up, Keys down, Keys left, Keys right)
    {
        Vector2 r = new Vector2(0f, 0f);
        if ((GamePad.GetState(PlayerIndex.One).IsConnected))
        {
            r = thumbStickValue;
        }
        if (Keyboard.GetState().IsKeyDown(up))
            r.Y += kKeyDownValue;
        if (Keyboard.GetState().IsKeyDown(down))
            r.Y -= kKeyDownValue;
        if (Keyboard.GetState().IsKeyDown(left))
            r.X -= kKeyDownValue;
        if (Keyboard.GetState().IsKeyDown(right))
            r.X += kKeyDownValue;
        return r;
    }

    public Vector2 Left
    {
        get {
            return ThumbStickState(GamePad.GetState(PlayerIndex.One).ThumbSticks.Left,
                kLeftThumbStickUp, kLeftThumbStickDown,
                kLeftThumbStickLeft, kLeftThumbStickRight); }
    }

    public Vector2 Right {
        get {
            return ThumbStickState(GamePad.GetState(PlayerIndex.One).ThumbSticks.Right,
                kRightThumbStickUp, kRightThumbStickDown,
                kRightThumbStickLeft, kRightThumbStickRight); }
    }
}
```

## 封装到`InputWrapper`类

有了以上所有辅助结构，`InputWrapper`类可以简单地定义与`GamePad`类中名称相同的对应结构实例。

```csharp
static class InputWrapper
{
    static public AllInputButtons Buttons = new AllInputButtons();
    static public AllThumbSticks ThumbSticks = new AllThumbSticks();
    static public AllInputTriggers Triggers = new AllInputTriggers();
}
```

## 使用自定义输入封装

最后，我们可以通过调用新定义的`InputWrapper`设施来轮询输入状态，而不是直接检查系统的`GamePad`和`Keyboard`类。这通过替换`Game1`类（位于`Game1.cs`）的`Update()`函数中的对应代码来实现。

```csharp
protected override void Update(GameTime gameTime)
{
    // Allows the game to exit
    if (InputWrapper.Buttons.Back == ButtonState.Pressed)
        this.Exit();

    // Update the image positions with left/right thumbsticks
    mJPGPosition += InputWrapper.ThumbSticks.Left;
    mPNGPosition += InputWrapper.ThumbSticks.Right;
}
```

在本书的其余示例中，我们将始终使用`InputWrapper`类来轮询输入设备。这样，所有示例无论是否连接兼容的游戏手柄都能正常运行。

## 小结

本章展示了如何创建和探索一个默认生成的 MonoGame 项目。你了解了如何通过使用框架提供的`Initialize()`、`Load()`、`Draw()`和`Update()`函数来自定义该 MonoGame 项目。利用这四个函数，你创建了一个简单的项目，允许你与自己的图形对象进行交互。

通常，`Initialize()`、`Load()`、`Draw()`和`Update()`函数为你构建大多数游戏提供了核心功能。这四个函数让你能够创建无限多样性和复杂度的游戏，同时允许你在提供的框架内工作。

最后，你应该特别注意`Draw/Update`循环概念，因为这一概念几乎跨越了每一种技术和编程语言，作为一种实用且可靠的方式来构建游戏。正如你将在下一章中看到的，随着项目变得越来越复杂，你将越来越多地以各种方式使用这些函数。

## 快速参考

| 目标 | 操作 |
|------|------|
| 创建新的 MonoGame 项目 | 在 Visual Studio 中，选择“文件 ➤ 新建项目”，然后选择“MonoGame Windows OpenGL 项目”。在点击“确定”之前记得命名项目。 |
| 打开解决方案资源管理器选项卡 | 在 Visual Studio 中，选择“视图 ➤ 解决方案资源管理器”。 |
| 更改游戏窗口标题 | 在解决方案资源管理器中，打开“属性”选项卡，在`AssemblyInfo.cs`中修改`[assembly: AssemblyTitle("YourTitle")]`。 |
| 更改项目的唯一名称 | 在解决方案资源管理器中，打开“属性”选项卡，在`AssemblyInfo.cs`中修改`[assembly: Guid("Your new GUID")]`。 |
| 向游戏添加源代码 | 修改`Game1.cs`源代码文件。 |
| 在项目中包含图像 | 在解决方案资源管理器中，右键点击“Content”文件夹，选择“添加 ➤ 现有项”，然后浏览找到你的图像。 |
| 通过拖放将图像直接包含到`Content`文件夹中 | 确保更新图像的属性：`Build Action`设置为`Content`，`Copy to Output Directory`设置为`Copy if newer`。 |
| 将图像加载到游戏中 | 在`Game1.cs`源代码文件中，定义一个实例变量来引用图像，例如：<br>`Texture2D mTheImage;`<br>在`LoadContent()`函数中将图像加载到变量中，如下所示：<br>`mTheImage = Content.Load<Texture2D>("TheImageFileName");`<br>在`Game1.cs`源代码文件中，定义一个变量来保存图像位置，例如：<br>`Vector2 mTheImagePosition;` |
| 在指定位置绘制已加载的图像 | 在`Draw()`函数中绘制图像，如下所示：<br>`mSpriteBatch.Draw(mTheImage, mTheImagePosition, Color.White);` |
| 在游戏中移动图像 | 在`Update()`函数中用游戏手柄摇杆移动更新图像位置，例如：<br>`mTheImagePosition += GamePad.GetState(PlayerIndex.One).ThumbSticks.Left;` |
| 绘制图像 | 如前所述，在`Draw()`函数中：<br>`mSpriteBatch.Draw(mTheImage, mTheImagePosition, Color.White);` |

> **注意**：不要在`Update()`中尝试绘制，也不要在`Draw()`中更改任何实例变量。

---

## 第 3 章：2D 图形、坐标与游戏状态

完成本章后，你将能够：

- 控制游戏窗口大小
- 创建并使用自定义 C#类来支持纹理的绘制和简单行为
- 区分像素坐标系和用户自定义坐标系
- 设计并创建最适合你游戏的自定义坐标系
- 创建简单的游戏对象
- 创建简单的游戏状态

## 引言

如今大多数游戏都以某种形式使用图形来表示或传达其状态，2D 游戏也不例外。无论是用一个纹理来代表英雄角色，还是用粒子来表现爆炸，2D 游戏同样依赖图形和特效来让游戏世界栩栩如生。本章将介绍实现你游戏所需图形和特效的一些基本构建块。



与本书其他部分一样，你可以使用 `Chapter03\SourceCode` 文件夹中的示例项目来跟随各章节进行学习。更好的方法是创建自己的项目，在逐步操作过程中根据需要插入代码来跟进。自己动手构建项目不仅能让你获得实际的开发经验，还能更深入地理解所涉及的概念。另外需要注意，大多数项目都是相互构建的，因此经常会复用之前章节的代码。

## 游戏窗口

首先要处理的是游戏窗口。游戏窗口通常以两种模式之一显示：窗口模式或全屏模式。在*窗口*模式下，你可以指定游戏窗口所需的分辨率，它将位于操作系统（Windows）的默认窗口中。*全屏*模式会将游戏画面适配到整个屏幕——即使窗口大小不匹配，除非你仔细规划并处理全屏情况，否则可能导致游戏画面被拉伸或出现像素化。

![](img/index-49_1.jpg)

第 3 章 ■ 2D 图形、坐标与游戏状态

## Game Window Size 项目

此项目演示了如何在全屏模式与窗口模式之间切换。图 3-1 展示了该项目在窗口模式下运行的示例。

***图 3-1.** 以窗口模式运行 Game Window Size 项目*

项目的控制方式如下：

- 返回按钮（`F1 键`）– 退出程序
- A 按钮（`K 键`）– 切换至全屏模式
- B 按钮（`L 键`）– 切换至窗口模式

项目的目标如下：

- 理解如何使用代码控制应用程序游戏窗口的大小
- 能够在全屏模式与窗口模式之间切换
- 认识到对图形对象的需求

第 3 章 ■ 2D 图形、坐标与游戏状态

### 修改游戏窗口

1. 创建一个名为 `GameWindowSize` 的新项目，或者使用 `Chapter03\SourceCode\1.GameWindowSize` 文件夹中的示例项目来跟进。如果需要回顾如何使用 Visual Studio 和 MonoGame 创建新项目，请参考第 2 章“了解 MonoGame 框架”中的示例。

2. 在 `Game1` 类中，声明变量 `kWindowWidth` 和 `kWindowHeight` 来保存你期望的窗口大小，如下代码所示：

   ```csharp
   public class Game1 : Game
   {
       GraphicsDeviceManager mGraphics;
       SpriteBatch mSpriteBatch;
   
       // 首选窗口大小
       const int kWindowWidth = 1000;
       const int kWindowHeight = 700;
       ...
   }
   ```

3. 接下来，如下代码所示，通过创建图形设备管理器并在构造函数中设置其 `PreferredBackBufferWidth` 和 `PreferredBackBufferHeight` 来设置窗口大小。这就是指定初始窗口大小所需的全部操作！

   ```csharp
   public Game1()
   {
       mGraphics = new GraphicsDeviceManager(this);
       Content.RootDirectory = "Content";
   
       // 设置首选窗口大小
       mGraphics.PreferredBackBufferWidth = kWindowWidth;
       mGraphics.PreferredBackBufferHeight = kWindowHeight;
       ...
   }
   ```

4. 现在，通过在 `Update()` 函数中插入如下代码，添加对进入和退出全屏模式的支持。这段代码添加了一个允许游戏退出的 `if` 语句，以及另外两个支持全屏模式切换的 `if` 语句。后两个 `if` 语句中的第一个负责切换到全屏模式。代码在每个更新周期检查 A 按钮的状态（即按钮是否被按下）。如果按钮被按下，代码检查游戏是否已经处于全屏模式。如果不是，代码通过图形设备管理器将 `IsFullScreen` 设置为 `true`，然后调用 `ApplyChanges()` 立即应用更改，因为这是在运行时修改窗口状态。第二个 `if` 语句类似，但检查的是 B 按钮是否被按下。如果是，则检查游戏当前是否处于全屏模式，如果是，则退出全屏模式并立即应用更改。


## 第 3 章 ■ 二维图形、坐标与游戏状态

```csharp
protected override void Update(GameTime gameTime)
{
    // 允许退出游戏
    if (InputWrapper.Buttons.Back == ButtonState.Pressed)
        this.Exit();
    // 按“A”切换到全屏模式
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
    {
        if (!mGraphics.IsFullScreen)
        {
            mGraphics.IsFullScreen = true;
            mGraphics.ApplyChanges();
        }
    }
    // 按“B”切换回窗口模式
    if (InputWrapper.Buttons.B == ButtonState.Pressed)
    {
        if (mGraphics.IsFullScreen)
        {
            mGraphics.IsFullScreen = false;
            mGraphics.ApplyChanges();
        }
    }
}
```

虽然调整窗口大小和状态很有用，但游戏中如果没有图形对象来展示这些变化，就显得不够有趣。接下来，你将了解如何在游戏中添加一些图形对象。

## 带纹理的图元

大多数游戏使用图像或纹理来表现角色或对象。在恰当的支持下，图像或纹理为将素材或美术资源导入游戏提供了直接的方式。通常，你可以在游戏中将纹理用于各种目的，包括背景表现和 UI 布局。本节将指导你完成一个旨在支持纹理的项目实现过程。

### 带纹理的图元项目

本项目演示了如何导入纹理以及操控它们的位置和大小，还演示了如何选择你要控制的纹理。图 [3-2] 展示了项目运行时的界面。

![](img/index-52_1.jpg)

*图 3-2. 运行带纹理的图元项目*

项目的控制方式如下：

- **返回按钮（F1 键）** 退出程序
- **A 按钮（K 键）** 切换到全屏模式
- **B 按钮（L 键）** 切换回窗口模式
- **左摇杆（WSAD 键）** 移动当前选中的纹理
- **右摇杆（方向键）** 改变当前选中纹理的大小
- **X 按钮（J 键）** 切换当前选中的纹理

项目的目标如下：

- 理解图形图元（`TexturedPrimitive`）的抽象
- 理解如何创建和使用 `TexturedPrimitive`
- 观察在默认像素空间下工作的局限性

创建项目的步骤如下：

1. 为项目创建一个新的 C# 类。
2. 定义该类的行为。
3. 使用这个新类。

将 `TexturedPrimitive` 抽象为一个类，可以让你在未来轻松地复用、修改和扩展该对象，这正是面向对象编程的目的所在。

### 创建 `TexturedPrimitive` 类

1. 继续之前，你应该使用之前的项目，或者跟随示例项目（位于 `Chapter03\SourceCode\2.TexturedPrimitive` 文件夹）进行操作。

2. 修改 `Game1` 类以支持 `SpriteBatch`、`ContentManager` 和 `GraphicsDeviceManager` 的静态变量，如下代码所示。将这些变量设为静态，可以在全局范围内访问它们，方便绘制以及加载纹理和字体。

```csharp
public class Game1 : Game
{
    static public SpriteBatch sSpriteBatch; // 绘图支持
    static public ContentManager sContent; // 加载纹理
    static public GraphicsDeviceManager sGraphics; // 当前显示尺寸
    ...
}
```

> **注意：** 以字母 `s` 开头的变量（例如 `sStaticVariable`）表示它们是静态变量。

3. 下一步是创建一个新的 C# 类来显示纹理。你可能已经知道，设计一个专门支持纹理的类可以让你复用相同的代码，而无需重复编写。例如，当你的游戏需要多个纹理时，你可以直接实例化该对象的多个实例。

   a. 不过，在创建类本身之前，你应该先创建一个文件夹以保持项目结构清晰。要创建文件夹，请在“解决方案资源管理器”中右键单击项目名称，然后选择“添加” ➤ “新建文件夹”，如下图所示。将文件夹命名为 `GraphicsSupport`。

![](img/index-54_1.jpg)


![](img/index-54_2.jpg)

## 第 3 章 ■ 二维图形、坐标与游戏状态

b. 既然你已经创建了用于组织类的`GraphicsSupport`文件夹，就可以创建新类了。要创建新的 C#类，请右键单击`GraphicsSupport`文件夹并选择“添加”➤“新建项”，如下所示。随后将出现一个新模板窗口。

![](img/index-55_1.jpg)

c. 如下所示选择“类”模板并将其命名为`TexturedPrimitive`。单击“添加”按钮，新类将出现在 Visual Studio 中的`GraphicsSupport`文件夹下。

d. 下图显示了`GraphicsSupport`文件夹内的新类文件。只要该文件与其余源代码文件共享相同的命名空间，就可以从当前项目中访问它。

![](img/index-56_1.jpg)

您已成功在项目中创建了一个新的 C#类文件。接下来，您将为这个新类定义功能和行为。

### 添加`TexturedPrimitive`的功能和行为

1. 现在可以在`TexturedPrimitive.cs`源文件中添加支持纹理所需的代码。首先声明三个实例变量：一个用于保存图像的`Texture2D`变量，以及两个用于表示图像或纹理位置和大小的`Vector2`变量。

```csharp
protected Texture2D mImage; // The UWB-JPG.jpg image to be loaded
protected Vector2 mPosition; // Center position of image
protected Vector2 mSize; // Size of the image to be drawn
```

- **注意：** 以字母 m 开头的变量是实例变量。这些变量在类的作用域内可访问。

2. 接下来，在构造函数中使用相应的参数初始化这些变量。你可以在下面的代码中看到一个示例。注意如何访问`Game1`的静态`sContent`变量来加载纹理。

```csharp
public TexturedPrimitive(String imageName, Vector2 position, Vector2 size)
{
    mImage = Game1.sContent.Load<Texture2D>(imageName);
    mPosition = position;
    mSize = size;
}
```

3. 下一步是创建一个`Update()`函数。该函数在被调用时，通过应用其参数传入的量来改变纹理的位置和大小。

你可以在下面的代码中看到这一点，其中`deltaTranslate`和`deltaScale`被加到当前位置和大小上。如果`deltaTranslate`和`deltaScale`没有变化，那么纹理将保持相同的大小和静止状态。

```csharp
public void Update(Vector2 deltaTranslate, Vector2 deltaScale)
{
    mPosition += deltaTranslate;
    mSize += deltaScale;
}
```

4. 你需要的最后一个函数是`Draw()`函数。该函数负责将纹理绘制到屏幕上。你可以通过为纹理的大小和位置创建一个矩形对象，并调用`Game1.sSpriteBatch.Draw`来实现，该调用接受一个纹理对象、一个图元（矩形）对象和一个颜色。

```csharp
public void Draw()
{
    // Defines where and size of the texture to show
    Rectangle destRect = new Rectangle((int)mPosition.X, (int)mPosition.Y,
        (int)mSize.X, (int)mSize.Y);
    Game1.sSpriteBatch.Draw(mImage, destRect, Color.White);
}
```

现在你已经完成了`TexturedPrimitive`类，它可以在`Game1`类中使用。

### 使用`TexturedPrimitive`类

1. 打开`Game1`类（在解决方案资源管理器中双击`Game1.cs`文件）并声明变量`kNumObjects`、`mGraphicsObjects`和`mCurrentIndex`，如下所示。整数`kNumObjects`表示你将处理的对象数量，`TexturedPrimitive`数组`mGraphicsObjects`保存纹理对象，整数`mCurrentIndex`保存当前选中纹理的索引。以下代码显示了`Game1.cs`文件中的更改：

```csharp
public class Game1 : Game
{
```


## 第 3 章 ■ 2D 图形、坐标与游戏状态

```
static public SpriteBatch sSpriteBatch; // Drawing support

static public ContentManager sContent; // Loading textures

static public GraphicsDeviceManager sGraphics; // Current display size

// Preferred window size
const int kWindowWidth = 1000;
const int kWindowHeight = 700;
const int kNumObjects = 4;

// Work with the TexturedPrimitive class
TexturedPrimitive[] mGraphicsObjects; // An array of objects
int mCurrentIndex = 0;

...
}
```

2.  下一步是在 `LoadContent()` 中加载纹理。将以下代码行添加到 `Game1` 的 `LoadContent()` 函数中，以创建纹理数组并设置其初始图像、位置和大小。请记住第 2 章的内容：图像等资源在使用前应加载到内容项目中（此处为 `TexturedPrimitiveContent`）。为此，右键单击内容项目，选择“添加”➤“现有项”。将 `UWB-JPG.jpg` 和 `UWB-PNG.png` 都添加到 `TexturedPrimitiveContent` 中。这些文件可以在本章的 `Book_Img` 文件夹中找到。

```
protected override void LoadContent()
{
    // Create a new SpriteBatch, which can be used to draw textures.
    Game1.sSpriteBatch = new SpriteBatch(GraphicsDevice);
    // Create the primitives.
    mGraphicsObjects = new TexturedPrimitive[kNumObjects];
    mGraphicsObjects[0] = new TexturedPrimitive("UWB-JPG", // Image file name new Vector2(10, 10), // Position to draw
    new Vector2(30, 30)); // Size to draw
    mGraphicsObjects[1] = new TexturedPrimitive("UWB-JPG",
    new Vector2(200, 200), new Vector2(100, 100));
    mGraphicsObjects[2] = new TexturedPrimitive("UWB-PNG",
    new Vector2(50, 10), new Vector2(30, 30));
    mGraphicsObjects[3] = new TexturedPrimitive("UWB-PNG",
    new Vector2(50, 200), new Vector2(100, 100));
}
```

3.  现在你已经正确准备了 `LoadContent()` 函数，下一步是将纹理绘制到屏幕上。正如你可能已经猜到的，这是在 `Game1` 的 `Draw()` 函数中完成的。添加如下代码，该代码会遍历每个 `TexturedPrimitive` 并调用其 `Draw()` 函数：

```
protected override void Draw(GameTime gameTime)
{
    // Clear to background color
    GraphicsDevice.Clear(Color.CornflowerBlue);
    Game1.sSpriteBatch.Begin(); // Initialize drawing support
    // Loop over and draw each primitive
    foreach (TexturedPrimitive p in mGraphicsObjects)
    {
        p.Draw();
    }
    Game1.sSpriteBatch.End(); // Inform graphics system we are done drawing
    base.Draw(gameTime);
}
```

4.  所需代码的最后一部分位于 `Update()` 函数中。首先，为了支持切换所选纹理，使用游戏手柄的 X 按钮修改当前索引变量（`mCurrentIndex`）。接着，结合游戏手柄的左、右拇指摇杆，使用 `TexturedPrimitive` 的 `Update()` 函数来更新当前所选纹理的大小和位置。如下代码所示：

```
protected override void Update(GameTime gameTime)
{
    // Allows the game to exit
    ...
    // "A" to toggle to full screen
    ...
    // "B" toggles back to window
    ...
    // Button X to select the next object to work with
    if (InputWrapper.Buttons.X == ButtonState.Pressed)
        mCurrentIndex = (mCurrentIndex + 1) % kNumObjects;
    // Update currently working object with thumb sticks.
    mGraphicsObjects[mCurrentIndex].Update(
        InputWrapper.ThumbSticks.Left,
        InputWrapper.ThumbSticks.Right);
    base.Update(gameTime);
}
```

### 观察

-   注意 y 轴方向是反转的。当向上移动游戏手柄的左拇指摇杆时，所选图像会向下移动。这种行为对大多数用户来说并不直观。


# 第 3 章 ■ 二维图形、坐标与游戏状态

- 移动右摇杆时，图像并非相对于各自的中心进行缩放，而是相对于左上角进行缩放。你可以通过观察缩放操作期间左上角位置保持不变来识别这一行为。

- 注意窗口模式与全屏模式下图像的相对大小。你会发现，图像大小在窗口模式和全屏模式之间并不会发生变化。

这对开发者来说是个麻烦，因为你无法知道对象相对于游戏窗口大小的尺寸。我们将在下一节进一步探讨这一概念。

在接下来的项目中，你将学会必要的概念来解决并纠正这些问题，从而为用户提供更直观的体验，同时为你自己打造一个更易于开发的游戏世界。

## 坐标系与摄像机

如上一节末尾所示，`TexturedPrimitive` 项目成功地向游戏世界添加了多个图像，并支持对图像进行直接交互。但该项目也揭示了使用默认像素空间时出现的若干问题。通过创建自定义的用户坐标系，可以解决这些问题以及使用默认像素空间可能引发的许多其他问题。

就本节讨论而言，*像素空间* 描述的是游戏窗口以像素为单位占据的区域。游戏窗口中的每个像素代表离散坐标系中的一个点，该坐标系的原点位于窗口左上角，x 轴向右，y 轴向*下*。而*用户自定义坐标系* 则是你根据项目需求创建的笛卡尔坐标系。用户自定义坐标系与像素空间有两处不同：第一，用户坐标系的单位与像素无关；第二，用户坐标系的 y 轴向*上*。用户自定义坐标系充当了默认像素空间与你（开发者）之间的一个抽象层，以便在不同窗口尺寸和视图下标准化游戏世界。

> **注意**：下文将交替使用术语“用户自定义坐标系”和“用户自定义坐标空间”。

创建用户自定义坐标系，无论从技术角度还是设计角度，都能让你的开发工作更加轻松。例如，假设你正在创建一个使用真人比例角色的游戏。在用户自定义坐标系下，你可以使用“米”作为基本单位，并将角色设计为 2 个单位高。然而在像素空间系统中，角色的高度将是一个任意的像素值。当考虑摄像机缩放等效果时，问题会变得更糟，因为角色的像素高度已经固定。用户自定义坐标系在保持标准化游戏外观所需的核心功能的同时，还能灵活地添加新功能。

### 用户自定义坐标系项目

本项目构建了对用户自定义坐标系的底层支持，使你能够摆脱像素空间。这一底层支持包括定义一个新的 `Camera` 类，以及在 `TexturedPrimitive` 类中构建新功能。项目的功能与“纹理图元”项目相同。但作为开发者，你将能够独立于像素分辨率来指定对象的位置和大小。图 3-3 展示了项目的运行效果。

![](img/index-61_1.jpg)

第 3 章 ■ 二维图形、坐标与游戏状态

***图 3-3.** 运行用户自定义坐标系项目*

项目的控制方式如下：

- **返回按钮（F1 键）** 退出程序
- **A 按钮（K 键）** 切换至全屏模式
- **B 按钮（L 键）** 切换至窗口模式


# 第 3 章 ■ 二维图形、坐标与游戏状态

- **左摇杆（`WSAD` 键）** – 移动当前选中的纹理  
- **右摇杆（`箭头` 键）** – 改变当前选中纹理的大小  
- **X 按钮（`J` 键）** – 切换当前选中的纹理  

项目的目标如下：

- 理解坐标系的细节与要求  
- 掌握如何创建一个坐标系  
- 在用户自定义的坐标系中定义并使用摄像机窗口  

![](img/index-62_1.png)

## 第 3 章 ■ 二维图形、坐标与游戏状态

创建项目的步骤如下：

1. 创建一个用户自定义的坐标系。通过新建一个 `Camera` 类并修改 `TexturedPrimitive` 类来实现。  
2. 使用 `Camera` 类。这允许在用户自定义的坐标系中进行导航。

### 理解像素空间与用户自定义空间

在深入创建用户自定义坐标系的细节之前，我们先讨论默认的像素空间，如图 3-4 所示。仔细观察可以发现，原点位于游戏窗口的左上角而不是左下角。此外，y 轴的值向下增加，而不是通常预期的向上增加。还需要注意的是，我们用 `W` 表示游戏窗口的宽度，用 `H` 表示游戏窗口的高度。

***图 3-4.** 默认像素空间*

![](img/index-63_1.png)

## 第 3 章 ■ 二维图形、坐标与游戏状态

现在你已经了解了默认像素空间的布局，可以开始设计用户自定义的坐标系，使其反映更直观的布局。首先，最好明确期望的用户自定义空间。通常的做法是创建一个摄像机区域，用于观察游戏世界的指定部分。在图 3-5 中，你可以看到一个用户自定义空间的示例，其中浅蓝色矩形表示应该在游戏窗口中显示的摄像机区域（或摄像机窗口）。在摄像机窗口之外可以看到，期望的用户自定义空间的原点位于左下角，y 轴向上增加。

摄像机窗口本身由其左下角（`X_c` 和 `Y_c`）、宽度（`W_c`）和高度（`H_c`）来定义。

***图 3-5.** 用户自定义坐标系*

定义了像素空间和期望的用户空间之后，现在可以开始处理从用户空间转换到像素空间的任务。要转换到像素空间，首先需要将摄像机窗口平移（或称为移动）到原点，如图 3-6 所示。这可以通过从摄像机窗口的位置中减去 `X_c` 和 `Y_c` 来实现。

![](img/index-64_1.png)

## 第 3 章 ■ 二维图形、坐标与游戏状态

***图 3-6.** 平移原点后的用户自定义坐标系*

接下来，需要调整（或缩放）用户自定义空间的大小，以匹配像素空间的宽度和高度。这可以通过将宽度 `W_c` 乘以 `W_p / W_c`，以及将高度 `H_c` 乘以 `H_p / H_c` 来实现，最终你会得到宽度 `W_p` 和高度 `H_p`。如图 3-7 所示。

![](img/index-65_1.png)

## 第 3 章 ■ 二维图形、坐标与游戏状态

***图 3-7.** 应用缩放后的用户自定义坐标系*

转换到像素空间的最后一步是翻转 y 轴，使原点位于左上角。这可以通过取像素空间的高度并从中减去 y 值来实现。这样窗口的原点就位于左上角，如图 3-8 所示。

![](img/index-66_1.png)

## 第 3 章 ■ 二维图形、坐标与游戏状态

***图 3-8.** y 轴翻转后的用户自定义坐标系*

现在你已经了解了转换到像素空间的过程，来看看下面的公式。其中，用户定义空间中的摄像机位置用（`C`，`C`）表示，对应的像素空间位置 `x`、`y` 则表示为（`P`，`P`）：

`x` `y` `W` `P` (`C` `X`)   = − ∗  `p` `x` `c`   `c` `W` 

`H` `y` `P` `H` (`C` `Y`)   = − − ∗  `p` `p` `y` `c`   `Hc` 

如果你按照 y 值的公式来推导，就能依次看到转换过程中的每一步。

首先，通过从 `C` 中减去 `Y` 来平移到原点。然后，通过将 `c` `y` 乘以 (`H` / `H`) 来缩放以匹配像素空间的大小。最后，通过减去 `H` 来翻转 y 轴。x 轴值的公式类似，只不过 `p` `c` `p` 不需要翻转水平轴。

现在你已经了解了从用户定义空间转换到像素空间的过程和数学原理，接下来将看看如何创建 `Camera` 类来支持这种转换。要进行后续操作，可以继续使用本章前面添加摄像机支持时的 Textured Primitive 项目，或者参照 `Chapter03\SourceCode` 文件夹中提供的 `3.UserDefinedCoordinateSystem` 示例。

第 3 章 ■ 2D 图形、坐标与游戏状态

创建用户定义坐标系

1. 首先，在项目的 `GraphicsSupport` 文件夹中创建一个新类，命名为 `Camera`。

2. 将该类设为静态类，因为要避免 `Camera` 类的多次实例化。

```
namespace Book_Example
{
    static public class Camera
    {
        ...
    }
}
```

3. 接下来，添加以下变量来表示原点、宽度以及摄像机窗口与像素窗口之间的比率：

```
static private Vector2 sOrigin = Vector2.Zero;  // 世界原点
static private float sWidth = 100f;            // 世界宽度
static private float sRatio = -1f;             // 摄像机窗口与像素窗口的比率
```

4. 现在创建一个私有函数，返回两个窗口之间的比率，如下列代码所示。如果你追踪代码，可以看到 `Game1.sGraphics.PreferredBackBufferWidth / sWidth` 代表之前推导公式中的 (`W` *`p`* / `W` *`c`*)。

```
static private float cameraWindowToPixelRatio()
{
    if (sRatio < 0f)
        sRatio = (float) Game1.sGraphics.PreferredBackBufferWidth / sWidth;
    return sRatio;
}
```

5. 现在需要一个函数来设置摄像机窗口的位置和大小。这可以通过创建一个如下所示的 set 函数轻松实现：

```
static public void SetCameraWindow(Vector2 origin, float width)
{
    sOrigin = origin;
    sWidth = width;
}
```

> **注意** 请注意，只能指定摄像机窗口的宽度。这是因为一旦定义了宽度，摄像机窗口的高度就取决于游戏窗口的实际高度。只允许修改宽度可以保证摄像机能够以合适的宽高比绘制到整个游戏窗口。

第 3 章 ■ 2D 图形、坐标与游戏状态

6. 接下来，需要实现将一个位置从用户定义空间转换到像素空间以进行绘制。这可以通过实现本节前面展示的 `P` 和 `P` 方程 `x` `y` 来完成。再次注意，只有 y 轴被翻转。

```
static public void ComputePixelPosition(Vector2 cameraPosition, out int x, out int y)
{
    float ratio = cameraWindowToPixelRatio();
    // 将位置转换到像素空间
    x = (int)(((cameraPosition.X - sOrigin.X) * ratio) + 0.5f);
    y = (int)(((cameraPosition.Y - sOrigin.Y) * ratio) + 0.5f);
    y = Game1.sGraphics.PreferredBackBufferHeight - y;
}
```

7. `Camera` 类的最后一个函数需要将矩形区域从用户定义坐标空间转换到像素空间。这通过将摄像机窗口的位置和大小转换到对应的像素空间来实现。如下代码所示：

```
static public Rectangle ComputePixelRectangle(Vector2 position, Vector2 size)
{
    float ratio = cameraWindowToPixelRatio();
    // 将大小从摄像机窗口空间转换到像素空间。
```


```csharp
int width = (int)((size.X * ratio) + 0.5f);
int height = (int)((size.Y * ratio) + 0.5f);

// Convert the position to pixel space
int x, y;
ComputePixelPosition(position, out x, out y);

// Reference position is the center
y -= height / 2;
x -= width / 2;

return new Rectangle(x, y, width, height);
```

使用 `Camera` 类

1. 使用 `Camera` 类的方法：在 `Game1` 的 `LoadContent()` 函数中调用 `SetCameraWindow()` 来定义摄像机窗口。将其原点设为 (10, 20)，宽度设为 100。

注意，该宽度与游戏窗口在像素空间中所覆盖的像素数量无关。

第 3 章 ■ 二维图形、坐标与游戏状态

```csharp
protected override void LoadContent()
{
    // Create a new SpriteBatch, which can be used to draw textures.
    Game1.sSpriteBatch = new SpriteBatch(GraphicsDevice);

    // Define camera window bounds
    Camera.SetCameraWindow(new Vector2(10f, 20f), 100f);

    // Create the primitives
    mGraphicsObjects = new TexturedPrimitive[kNumObjects];
    mGraphicsObjects[0] = new TexturedPrimitive("UWB-JPG",
        new Vector2(15f, 25f), new Vector2(10f, 10f));
    mGraphicsObjects[1] = new TexturedPrimitive("UWB-JPG",
        new Vector2(35f, 60f), new Vector2(50f, 50f));
    mGraphicsObjects[2] = new TexturedPrimitive("UWB-PNG",
        new Vector2(105f, 25f), new Vector2(10f, 10f));
    mGraphicsObjects[3] = new TexturedPrimitive("UWB-PNG",
        new Vector2(90f, 60f), new Vector2(35f, 35f));

    // NOTE: Since the creation of TexturedPrimitive involves loading of textures,
    // the creation should occur in or after LoadContent()
}
```

2. 最后，每次绘制前必须将所有位置和尺寸从用户自定义坐标系转换到像素空间。如以下 `TexturedPrimitive.cs` 文件中 `Draw()` 函数的代码所示，调用 `Camera.ComputePixelRectangle()` 来执行正确的转换：

```csharp
public void Draw()
{
    // Defines where and size of the texture to show
    Rectangle destRect = Camera.ComputePixelRectangle(Position, Size);
    Game1.sSpriteBatch.Draw(mImage, destRect, Color.White);
}
```

构建并运行项目。结果应与之前图 3-3 在像素空间中显示的效果相同。

现在我们来看用户自定义空间。图 3-9 显示了用户自定义空间中的游戏世界。

![](img/index-70_1.png)

第 3 章 ■ 二维图形、坐标与游戏状态

**图 3-9.** 像素空间内的用户自定义坐标系

现在尝试切换按钮 A 和 B，在窗口模式和全屏模式之间切换。注意物体的相对大小保持不变——占据游戏窗口一半的物体在全屏模式下仍然会占据一半。作为游戏开发者，你现在可以专注于设计游戏对象的相对大小和位置，而无需担心游戏窗口的最终像素分辨率。

认识到摄像机在坐标空间之间的宽度和位置差异很重要。摄像机在用户自定义坐标空间中仅覆盖 100 单位宽度，而在像素空间中覆盖 1000 像素。

同样，摄像机的原点位于左下角 (10, 20)，而游戏窗口的原点位于左上角 (0, 0)。这表明你已经成功地将用户自定义坐标系与游戏窗口的像素空间解耦。

## 字体输出

许多游戏用于各种任务的一个实用工具是文本输出。这是因为文本提供了一种向用户以及你（开发者）传达信息的有效方式。例如，它可以用于传达游戏的故事、玩家的分数或开发过程中的调试信息。然而，与控制台编程不同，MonoGame 提供的游戏窗口并不直接支持文本输出。幸运的是，这可以通过使用 `SpriteFont` 类创建自定义类来轻松解决，从而在游戏窗口中输出文本。

第 3 章 ■ 二维图形、坐标与游戏状态



## SpriteFont 类

`SpriteFont` 类会获取你指定的字体，并在构建期间将字符转换为纹理。要使用 `SpriteFont` 类，必须创建一个字体文件（例如 `Arial.spritefont`），然后将该文件转换为 `xnb` 格式，最后添加到项目中。与图像类似，字体在使用前应添加到内容文件夹中。这是因为，和图像一样，字体文件是外部资源。

■ **注意** SpriteFont 是 XML 文件，可以从你 PC 上的现有字体生成。要创建或自定义自己的 SpriteFont，请参阅 [`msdn.microsoft.com/library/bb447673.aspx`](http://msdn.microsoft.com/library/bb447673.aspx)。关于 `SpriteFont` 类及其属性的更多信息，请参阅 [`msdn.microsoft.com/library/bb447759.aspx`](http://msdn.microsoft.com/library/bb447759.aspx)。另请注意，虽然你可以从 PC 上的现有字体创建 SpriteFont，但你可能需要获得在游戏中使用这些字体的许可。

在创建支持字体的类之前，你应该先在 `Chapter03\SourceCode\ImagesAndFontUsed` 文件夹中找到 `Arial.spritefont` 字体描述资源文件，并将此文件转换为 `Arial.xnb`。可以通过调用 `XNAFormatter` 程序来完成转换，该程序来自你在第 1 章“下载与安装”操作中下载并解压的 `XNB Builder` 工具。转换完成后，你可以像处理图像文件一样将 `Arial.xnb` 文件包含到 MonoGame 项目中：要么右键单击 Content 文件夹，选择“添加 ➤ 现有项”，要么将文件拖放到 Content 文件夹中。

■ **注意** 与图像类似，如果选择将 `Arial.xnb` 文件拖放到 Content 文件夹中，必须记得打开属性窗口，将“生成操作”字段改为“Content”，并将“复制到输出目录”改为“如果较新则复制”。

## Font Output 项目

本项目演示了如何使用 `FontSprite` 资源将文本绘制到游戏屏幕上。支持两种打印函数：一种将文本打印到屏幕左上角，另一种将消息打印到用户自定义坐标空间中的任何指定位置。在需要在对象上打印文本时，打印到指定位置非常有用；请注意，图 3-10 中当前选中的纹理已被标识出来。

![](img/index-72_1.jpg)

第 3 章 ■ 2D 图形、坐标与游戏状态

***图 3-10.** 运行 Font Output 项目*

项目的控制方式如下：

- **返回按钮（F1 键）** 退出程序
- **A 按钮（K 键）** 切换至全屏模式
- **B 按钮（L 键）** 切换至窗口模式
- **左摇杆（WSAD 键）** 移动当前选中的纹理
- **右摇杆（方向键）** 改变当前选中纹理的大小
- **X 按钮（J 键）** 切换当前选中的纹理

项目的目标如下：

- 理解如何将文本输出到屏幕
- 理解如何使用 `FontSprite` 资源
- 创建并使用 `FontSupport` 类

第 3 章 ■ 2D 图形、坐标与游戏状态

创建项目的步骤如下：

1. 为项目创建一个新的 `FontSupport` 类。
2. 使用并观察 `FontSupport` 类。

### 创建 `FontSupport` 类

1. 在 `GraphicsSupport` 文件夹中创建一个名为 `FontSupport` 的类，并将该类设为静态。

2. 在 `FontSupport.cs` 文件中声明三个静态变量——精灵字体、颜色和位置——如下代码所示：

```csharp
static private SpriteFont sTheFont = null;
static private Color sDefaultDrawColor = Color.Black;
static private Vector2 sStatusLocation = new Vector2(5, 5);
```

3. 现在创建一个名为 `LoadFont()` 的函数，通过加载添加到内容项目中的字体资源（本例中为 `Arial.spritefont`）来初始化 `SpriteFont` 变量。

```csharp
static private void LoadFont()
{
```


```csharp
// For demo purposes, loads Arial.spritefont

if (null == sTheFont)
    sTheFont = Game1.sContent.Load<SpriteFont>("Arial");
}
```

**注意：** 请注意，`Load()` 函数未指定扩展名（`.spritefont`），仅指定了字体名称（`Arial`）。

4. 接下来，添加一个名为 `ColorToUse()` 的简单函数，该函数允许将颜色从默认（黑色）更改为任意指定的颜色。在下面的代码中，可以看到如果传入的颜色为 null，则返回默认颜色；否则返回指定的颜色。

```csharp
static private Color ColorToUse(Nullable<Color> c)
{
    return (null == c) ? sDefaultDrawColor : (Color)c;
}
```

5. 为了完成该类，添加两个函数以支持向游戏窗口打印文本。

   a. 第一个函数命名为 `PrintStatus`，并为其提供两个参数：一个用于将要打印的消息，另一个用于字体颜色。该函数会将消息放置在游戏窗口的左上角。你可以在下面的代码中看到如何实现这一点。再次注意，静态 `SpriteBatch` 变量用于绘制到屏幕。

## 第 3 章 ■ 二维图形、坐标与游戏状态

```csharp
static public void PrintStatus(String msg, Nullable<Color> drawColor)
{
    LoadFont();
    Color useColor = ColorToUse(drawColor);
    // Compute top-left corner as the reference for output status
    Game1.sSpriteBatch.DrawString(sTheFont, msg, sStatusLocation, useColor);
}
```

   b. 第二个函数命名为 `PrintStatusAt`。该函数与 `PrintStatus` 函数类似，但它通过接受一个位置参数，并利用 `Camera` 类的 `ComputePixelPosition()` 函数将该位置转换为用户定义的坐标空间，从而支持打印到指定位置。你可以在下面的代码中看到这一点：

```csharp
static public void PrintStatusAt(Vector2 pos, String msg, Nullable<Color> drawColor)
{
    LoadFont();
    Color useColor = ColorToUse(drawColor);
    int pixelX, pixelY;
    Camera.ComputePixelPosition(pos, out pixelX, out pixelY);
    Game1.sSpriteBatch.DrawString(sTheFont, msg,
        new Vector2(pixelX, pixelY), useColor);
}
```

`FontSupport` 类的完整代码如清单 3-1 所示。

### 清单 3-1. 完整的 `FontSupport` 类

```csharp
static public class FontSupport
{
    static private SpriteFont sTheFont = null;
    static private Color sDefaultDrawColor = Color.Black;
    static private Vector2 sStatusLocation = new Vector2(5, 5);

    static private void LoadFont()
    {
        // for demo purposes, loads Arial.spritefont
        if (null == sTheFont)
            sTheFont = Game1.sContent.Load<SpriteFont>("Arial");
    }

    static private Color ColorToUse(Nullable<Color> c)
    {
        return (null == c) ? sDefaultDrawColor : (Color)c;
    }

    static public void PrintStatusAt(Vector2 pos, String msg, Nullable<Color> drawColor)
    {
        LoadFont();
        Chapter 3 ■ 2D Graphics, Coordinates, and Game State
        Color useColor = ColorToUse(drawColor);
        int pixelX, pixelY;
        Camera.ComputePixelPosition(pos, out pixelX, out pixelY);
        Game1.sSpriteBatch.DrawString(sTheFont, msg,
            new Vector2(pixelX, pixelY), useColor);
    }

    static public void PrintStatus(String msg, Nullable<Color> drawColor)
    {
        LoadFont();
        Color useColor = ColorToUse(drawColor);
        // compute top-left corner as the reference for output status
        Game1.sSpriteBatch.DrawString(sTheFont, msg, sStatusLocation, useColor);
    }
}
```

### 使用与观察 `FontSupport` 类

要使用 `FontSupport` 类，只需在 `Game1` 的 `Draw()` 函数中调用 `PrintStatus` 和 `PrintStatusAt` 函数即可。`PrintStatus` 会将消息打印到游戏窗口的左上角，而 `PrintStatusAt` 会在你指定的位置打印消息。就是这么简单。

```csharp
protected override void Draw(GameTime gameTime)
{
    // Clear to background color
    ...
    // Loop over and draw each primitive
    ...
    // Print out text message to echo status
    FontSupport.PrintStatus("Selected object is:" + mCurrentIndex +
        " Location=" + mGraphicsObjects[mCurrentIndex].Position, null);
    FontSupport.PrintStatusAt(mGraphicsObjects[mCurrentIndex].Position, "Selected", Color.Red);
    ...
}
```

# 如果你构建并运行该程序，你会看到它按预期运行（如前文图 [3-10]（#index_split_000.html#p72）所示）。

需要理解的是，`PrintStatus()` 函数从未将其消息的位置转换到用户定义的坐标空间中。这意味着即使相机重新定位，它也将始终位于游戏窗口的左上角。

## 一个简单的游戏对象

现在你已经了解了用户定义的坐标系是如何通过 `Camera` 类运作的，并且能够向游戏窗口输出文本，接下来是时候创建你的第一个游戏对象了。先从简单的开始，创建一个具备基本功能的球，例如多重实例化、移动控制和边界碰撞检测。

![](img/index-76_1.jpg)

第 3 章 ■ 2D 图形、坐标与游戏状态

### 简单游戏对象项目

该项目演示了如何创建会与屏幕边缘碰撞的足球。图 [3-11]（#index_split_001.html#p76）展示了该项目的运行效果。

**图 3-11.** 运行简单游戏对象项目

项目的控制方式如下：

- **返回按钮（F1 键）** 退出程序
- **A 按钮（K 键）** 生成一个新足球
- **右摇杆（方向键）** 移动新生成的足球

项目的目标如下：

- 理解如何创建具有简单行为的对象及其原因
- 处理对象与相机窗口边界的交互
- 体验处理对象的边界

![](img/index-77_1.jpg)

第 3 章 ■ 2D 图形、坐标与游戏状态

创建项目的步骤如下：

1. 修改现有类以支持边界。
2. 添加碰撞检测支持。
3. 创建一个名为 `SoccerBall` 的球类。
4. 使用 `SoccerBall` 类。

在实现边界支持之前，你需要理解对象的边界含义。

请看图 [3-12]（#index_split_001.html#p77）。它展示了一个纹理的边界，分别表示为 `MinBound` 和 `MaxBound`。`MinBound` 位于纹理的左下角，`MaxBound` 位于纹理的右上角。这是一种相当常见的表示矩形对象边界的方式，因为它仅使用两个点。定义了对象的边界后，你就可以添加碰撞等行为。

**图 3-12.** 纹理的边界与中心位置

你可以利用已知的纹理位置和大小来计算这些边界的值。让我们试一下。

### 修改类以支持边界

1. 在你的 `TexturedPrimitive` 类中添加 `MinBound` 和 `MaxBound` 变量。如下代码所示。通过同时使用纹理的位置和大小，可以计算并返回边界。注意这两个边界都不能被设置。这是因为只有当纹理的位置或大小发生变化时，纹理的边界才会改变。在计算中同时使用位置和大小可以确保边界的准确性。

```csharp
public Vector2 MinBound { get { return mPosition - (0.5f * mSize); } }
public Vector2 MaxBound { get { return mPosition + (0.5f * mSize); } }
```

第 3 章 ■ 2D 图形、坐标与游戏状态

2. 现在为相机添加类似的边界。通过使用相机的位置（`sOrigin`）和大小（`sWidth`、`sHeight`）来实现。但请记住，`sOrigin` 位于相机的左下角，因此就是相机的 `MinBound`。你可以通过将 `sWidth` 和 `sHeight` 加到 `sOrigin` 上来轻松计算 `MaxBound`。如下代码所示：

```csharp
/// 相机窗口边界的访问器
static public Vector2 CameraWindowLowerLeftPosition
{ get { return sOrigin; } }
static public Vector2 CameraWindowUpperRightPosition
{ get { return sOrigin + new Vector2(sWidth, sHeight); } }
```

### 添加碰撞检测支持

1. 首先，在 `Camera` 类中创建一个名为 `enum`（枚举类型）

```csharp
// 支持与摄像机边界的碰撞检测
public enum CameraWindowCollisionStatus {
    CollideTop = 0,
    CollideBottom = 1,
    CollideLeft = 2,
    CollideRight = 3,
    InsideWindow = 4
};
```

2. 接下来，你需要为摄像机添加一个碰撞检测函数。下面的代码展示了 `CollidedWithCameraWindow()` 函数，该函数接受一个 `TexturedPrimitive` 对象，测试其与摄像机边界的碰撞，并返回碰撞状态：

```csharp
static public CameraWindowCollisionStatus CollidedWithCameraWindow(TexturedPrimitive prim)
{
    Vector2 min = CameraWindowLowerLeftPosition;
    Vector2 max = CameraWindowUpperRightPosition;
    if (prim.MaxBound.Y > max.Y)
        return CameraWindowCollisionStatus.CollideTop;
    if (prim.MinBound.X < min.X)
        return CameraWindowCollisionStatus.CollideLeft;
    if (prim.MaxBound.X > max.X)
        return CameraWindowCollisionStatus.CollideRight;
    if (prim.MinBound.Y < min.Y)
        return CameraWindowCollisionStatus.CollideBottom;
    return CameraWindowCollisionStatus.InsideWindow;
}
```

## 第 3 章 ■ 二维图形、坐标与游戏状态

3. 最后，在 `Game1` 类中添加一个简单的随机数生成器：创建一个 `Random` 类型的变量，并在构造函数中对其进行初始化：

```csharp
static public Random sRan; // 用于生成随机数
public Game1()
{
    ...
    Game1.sRan = new Random();
}
```

由于所有必要的支持代码现已完成，接下来可以创建 `SoccerBall` 类了。

### 创建 SoccerBall 类

1. 首先，将图片 `Soccer.png` 添加到你的内容项目中。该图片位于 `Chapter03\SourceCode\ImagesAndFontUsed` 文件夹内。

2. 创建一个新类，命名为 `SoccerBall`，并让它继承自 `TexturedPrimitive`。这将使你在 `SoccerBall` 类中能够利用 `TexturedPrimitive` 的所有功能，同时也可以定义专属的行为。

```csharp
public class SoccerBall : TexturedPrimitive
{
    ...
}
```

3. 添加一个名为 `mDeltaPosition` 的变量，用于表示对象位置的变化量。该变量将在更新过程中用于移动球。

```csharp
private Vector2 mDeltaPosition; // 按此量改变当前位置
```

4. 按照以下代码创建构造函数。首先初始化 `SoccerBall` 的位置和大小，并将这些值传递给基类（`TexturedPrimitive`）。然后，利用 `Game1` 类中的随机数支持来定义 `mDeltaPosition` 的变化量。

```csharp
public SoccerBall(Vector2 position, float diameter) :
    base("Soccer", position, new Vector2(diameter, diameter))
{
    mDeltaPosition.X = (float)(Game1.sRan.NextDouble()) * 2f - 1f;
    mDeltaPosition.Y = (float)(Game1.sRan.NextDouble()) * 2f - 1f;
}
```

![](img/index-80_1.png)

![](img/index-80_2.png)

## 第 3 章 ■ 二维图形、坐标与游戏状态

5. 添加一个用于修改和获取球半径的变量。请记住，`SoccerBall` 类是一个矩形；因此，改变它的半径意味着改变矩形宽度和高度的大小。如下图所示：

```csharp
public float Radius {
    get { return mSize.X * 0.5f; }
    set { mSize.X = 2f * value; mSize.Y = mSize.X; }
}
```

6. 接下来，定义足球碰撞时的行为。你可以在 `SoccerBall` 类的 `Update()` 函数中完成。按照下面的代码添加 `Update()` 函数。请注意，`mDeltaPosition` 的 x 或 y 方向如何根据球与摄像机边界碰撞的位置而反转。`Update()` 函数中的最后一行会根据 `mDeltaPosition` 的值改变球的位置。现在，球应该能够在摄像机的边界上反弹了。下图展示了碰撞案例：

```csharp
public void Update()
{
    Camera.CameraWindowCollisionStatus status = Camera.CollidedWithCameraWindow(this);
    switch (status) {
        case Camera.CameraWindowCollisionStatus.CollideBottom:
        case Camera.CameraWindowCollisionStatus.CollideTop:
            mDeltaPosition.Y *= -1;
            break;
        case Camera.CameraWindowCollisionStatus.CollideLeft:
        case Camera.CameraWindowCollisionStatus.CollideRight:
            mDeltaPosition.X *= -1;
            break;
    }
    Position += mDeltaPosition;
}
```

以上就是 `SoccerBall` 类当前所需的所有内容。现在它可以被使用了。代码清单 3-2 展示了 `SoccerBall.cs` 的完整代码。

#### 代码清单 3-2. 完整的 SoccerBall 类

```csharp
public class SoccerBall : TexturedPrimitive
{
    private Vector2 mDeltaPosition; // 按此量改变当前位置

    /// <summary>
    /// SoccerBall 的构造函数
    /// </summary>
    /// <param name="position">球的中心位置</param>
    /// <param name="diameter">球的直径</param>
    public SoccerBall(Vector2 position, float diameter) :
        base("Soccer", position, new Vector2(diameter, diameter))
    {
        mDeltaPosition.X = (float)(Game1.sRan.NextDouble()) * 2f - 1f;
        mDeltaPosition.Y = (float)(Game1.sRan.NextDouble()) * 2f - 1f;
    }

    // 访问器
    public float Radius
    {
        get { return mSize.X * 0.5f; }
        set { mSize.X = 2f * value; mSize.Y = mSize.X; }
    }

    /// <summary>
    /// 计算足球在摄像机窗口中的运动
    /// </summary>
    public void Update()
    {
        Camera.CameraWindowCollisionStatus status =
            Camera.CollidedWithCameraWindow(this);
        switch (status) {
            case Camera.CameraWindowCollisionStatus.CollideBottom:
            case Camera.CameraWindowCollisionStatus.CollideTop:
                mDeltaPosition.Y *= -1;
                break;
            case Camera.CameraWindowCollisionStatus.CollideLeft:
            case Camera.CameraWindowCollisionStatus.CollideRight:
                mDeltaPosition.X *= -1;
                break;
        }
        Position += mDeltaPosition;
    }
}
```

接下来，只需在你的游戏中使用 `SoccerBall` 即可。你可以在 `Game1` 类中完成。

### 使用 SoccerBall 类

1. 首先，在 `Game1` 类中声明一个名为 `mBall` 的 `SoccerBall` 变量和一个名为 `mUWBLogo` 的 `TexturedPrimitive` 变量：

```csharp
TexturedPrimitive mUWBLogo;
SoccerBall mBall;
Vector2 mSoccerPosition = new Vector2(50, 50);
float mSoccerBallRadius = 3f;
```

2. 接下来，通过在 `LoadContent()` 函数中实例化 `mBall` 和 `mUWBLogo` 来将球加载到游戏中，如下所示：

```csharp
protected override void LoadContent()
{
    ...
    // 创建图元
    mUWBLogo = new TexturedPrimitive("UWB-PNG", new Vector2(30, 30), new Vector2(20, 20));
    mBall = new SoccerBall(mSoccerPosition, mSoccerBallRadius * 2f);
}
```

3. 现在，在 `Update()` 函数中调用球的 `Update()` 函数来更新球；记得将控制输入（右摇杆）作为参数传递。此外，添加支持：当游戏手柄的 A 按钮被按下时，实例化一个新的球。

```csharp
protected override void Update(GameTime gameTime)
{
    ...
    mUWBLogo.Update(InputWrapper.ThumbSticks.Left, Vector2.Zero);
    mBall.Update();
    mBall.Update(Vector2.Zero, InputWrapper.ThumbSticks.Right);
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
        mBall = new SoccerBall(mSoccerPosition, mSoccerBallRadius * 2f);
    ...
}
```

## 第 3 章 ■ 二维图形、坐标与游戏状态

4. 最后，记得在 `Game1` 的 `Draw()` 函数中调用球的 `Draw()` 函数来绘制球。

```csharp
protected override void Draw(GameTime gameTime)
{
    // 清除背景色
    ...
    mUWBLogo.Draw();
    mBall.Draw();
    // 输出文本消息以回显状态
    FontSupport.PrintStatus("Ball Position:" + mBall.Position, null);
    FontSupport.PrintStatusAt(mUWBLogo.Position,
        mUWBLogo.Position.ToString(), Color.White);
    FontSupport.PrintStatusAt(mBall.Position, "Radius" + mBall.Radius, Color.Red);
    ...
}
```

构建并运行程序。输出应类似于图 3-11。尽管程序能够运行，但使用时你会发现许多意外的怪异行为。例如，如果在靠近窗口边界时改变球的大小，球会卡在边界上。此外，有时球会移动到窗口边界之外并基本消失。你可以通过按下 A 键时创建一个新球来规避此问题；然而，这并不理想。要理解并解决这些问题，你需要深入研究一些数学和物理知识（我们将在下一章讨论）。

简单的游戏状态

现在你已经成功地为 `TexturedPrimitive` 类添加了简单行为，是时候探索如何支持简单的类游戏交互，即*游戏状态*了。不过在深入创建带有游戏状态的项目细节之前，我们先帮你整理一下思路。

到目前为止，你一直在修改 `Game1.cs` 来处理项目的初始化、加载、更新和绘制。理想情况下，避免直接使用 `Game1.cs` 是一种良好的实践，以防止初始化或绘制等函数变得复杂，从而在后续调试中浪费大量时间。此外，还需要一个新类来辅助管理游戏状态。

你可以通过创建一个独立的类作为你与 `Game1.cs` 之间的接口，来隔离与 `Game1.cs` 的交互并处理游戏状态的管理。我们将这个类称为 `MyGame`。`MyGame` 游戏状态类将包含 `Update()` 和 `Draw()` 函数，用于处理游戏中每个对象的更新和绘制。这两个函数为你提供了从 `Game1.cs` 中所需的功能。之前项目（简单游戏对象）中另一个值得注意的方面是子类化的实践。

在那个项目中，你从 `TexturedPrimitive` 派生了 `SoccerBall` 类，以利用预定义的行为。这样做既让你拥有了 `TexturedPrimitive` 类的功能，又能为 `SoccerBall` 添加新的或专门的行为。子类化不仅避免了不必要的代码，还减少了未来出现 bug 和需要重构代码的可能性。理解这个概念非常重要，因为在你作为开发者的剩余职业生涯中，以及本书剩余的部分中，你会多次遇到它。

![](img/index-84_1.jpg)

第 3 章 ■ 2D 图形、坐标与游戏状态

简单的游戏状态项目

本项目演示了如何在屏幕上移动角色（或英雄）来收集（或捕获）篮球。篮球会随机生成，并随时间不断增大。一旦篮球达到某个尺寸，它们就会爆炸。在篮球爆炸前捕获足够多的篮球即可获胜，而让太多篮球爆炸则会导致失败。图 3-13 显示了项目运行时的样子。

***图 3-13.** 运行简单的游戏状态项目*

项目的控制方式如下：

• **返回按钮（F1 键）** 退出程序
• **A 按钮（K 键）** 开始新游戏
• **右摇杆（方向键）** 控制英雄移动

项目的目标如下：

• 理解游戏状态组织的需求
• 实现 `GameState` 类来承载游戏逻辑和控制

第 3 章 ■ 2D 图形、坐标与游戏状态

创建项目的步骤如下：

1. 为 `TexturedPrimitive` 添加碰撞检测支持。
2. 创建 `BasketBall` 类。
3. 创建 `GameState` 类。
4. 修改 `Game1.cs` 以支持游戏状态。

在开始之前，请将以下资源（位于 `Chapter03\SourceCode\ImagesAndFontsUsed` 文件夹中）添加到你的内容项目中：

• `BasketBall.png`
• `Loser.jpg`
• `Winner.jpg`
• `Me.png`

为 `TexturedPrimitive` 添加碰撞检测支持


在创建新对象和定义游戏状态之前，请打开 `TexturedPrimitive` 类并添加以下代码。`PrimitivesTouches()` 函数用于检测两个 `TexturedPrimitive` 对象在空间上是否重叠。这是通过比较两个对象位置之间的距离与两者宽度之和的一半来实现的。理解这个函数的一个简单方式是，它通过比较对象之间的距离，并考虑对象的大小，来判断两个对象是否重叠。

```
public bool PrimitivesTouches(TexturedPrimitive otherPrim)
{
    Vector2 v = mPosition - otherPrim.Position;
    float dist = v.Length();
    return (dist < ((mSize.X / 2f) + (otherPrim.mSize.X / 2f)));
}
```

第 3 章 ■ 2D 图形、坐标与游戏状态

### 创建 `BasketBall` 类

1. 首先创建一个名为 `BasketBall` 的类，使其继承自 `TexturedPrimitive`。然后，添加三个变量 `kIncreaseRate`、`kInitSize` 和 `kFinalSize`，如下代码所示。

   • `kIncreaseRate` 是篮球尺寸增大的速率。
   • `kInitSize` 是篮球的初始尺寸。
   • `kFinalSize` 是篮球爆炸时的尺寸。

   ```
   private const float kIncreaseRate = 1.001f;
   private Vector2 kInitSize = new Vector2(5, 5);
   Private const float kFinalSize = 15f;
   ```

2. 现在为该类添加构造函数，将篮球的位置初始化为随机点，并设置其初始大小。记得使用 `TexturedPrimitive` 提供的基函数。

   ```
   public BasketBall() : base("BasketBall")
   {
       mPosition = Camera.RandomPosition();
       mSize = kInitSize;
   }
   ```

3. `BasketBall` 类所需的最后一个函数为该对象提供一些特定行为。创建一个 `UpdateAndExplode()` 函数，该函数将增大篮球尺寸，并检查当达到最终尺寸时篮球是否应爆炸或消失。

   ```
   public bool UpdateAndExplode()
   {
       mSize *= kIncreaseRate;
       return mSize.X > kFinalSize;
   }
   ```

以上就是 `BasketBall` 类所需的全部内容。清单 3-3 展示了 `BasketBall` 类的完整代码。

清单 3-3. 完整的 `BasketBall` 类

```
public class BasketBall : TexturedPrimitive
{
    // Change current position by this amount
    private const float kIncreaseRate = 1.001f;
    private Vector2 kInitSize = new Vector2(5, 5);
    private const float kFinalSize = 15f;

    public BasketBall() : base("BasketBall")
    {
        mPosition = Camera.RandomPosition();
        mSize = kInitSize;
    }

    public bool UpdateAndExplode()
    {
        mSize *= kIncreaseRate;
        return mSize.X > kFinalSize;
    }
}
```

第 3 章 ■ 2D 图形、坐标与游戏状态

### 创建游戏状态对象

1. 首先创建一个名为 `MyGame` 的新类。

2. 接下来，声明游戏所需的变量。这包括英雄、篮球以及游戏状态所需的变量。

   a. 对于英雄，声明一个 `TexturedPrimitive`，并声明两个 `Vector2`——一个用于英雄尺寸，一个用于位置：

   ```csharp
   // Hero stuff ...
   TexturedPrimitive mHero;
   Vector2 kHeroSize = new Vector2(15, 15);
   Vector2 kHeroPosition = Vector2.Zero;
   ```

   b. 对于篮球，需要一个 `BasketBall` 对象的列表，因为在游戏过程中会创建许多新的篮球。此外，还需要一个 `TimeSpan` 和一个整数来记录何时生成下一个 `BasketBall` 对象并将其添加到列表中。最后，再用一个整数来存储已创建的篮球总数。

   ```csharp
   // Basketballs ...
   List<BasketBall> mBBallList;
   TimeSpan mCreationTimeStamp;
   int mTotalBBallCreated = 0;
   // this is 0.5 seconds
   const int kBballMSecInterval = 500;
   ```

   c. 最后需要声明的变量与游戏状态相关。以下代码展示了记录游戏分数所需的变量，以及用于在玩家获胜或失败时显示的 `TexturedPrimitive` 对象。

   ```csharp
   // Game state
   int mScore = 0;
   int mBBallMissed=0, mBBallHit=0;
   const int kBballTouchScore = 1;
   const int kBballMissedScore = -2;
   const int kWinScore = 10;
   const int kLossScore = -10;
   TexturedPrimitive mFinal = null;
   ```



现在可以添加构造函数、更新函数和绘制函数了。

3. 首先，用指定的纹理、位置和大小初始化你的英雄对象。同时初始化篮球列表和 `mCreationTimeStamp`：

```
public MyGame()
{
    // 英雄……
    mHero = new TexturedPrimitive("Me", kHeroPosition, kHeroSize);
    // 篮球
    mCreationTimeStamp = new TimeSpan(0);
    mBBallList = new List<BasketBall>();
}
```

### 第 3 章 ■ 2D 图形、坐标与游戏状态

4. 接下来，你需要创建更新函数。这一步稍微复杂一些，具体步骤如下：

a. 检查是否需要更新。首先需要检查胜负条件。这通过判断 `mFinal` 是否等于 null 来实现。如果 `mFinal` 不等于 null，则表示已满足胜负条件，游戏无需再更新。

```
public void UpdateGame(GameTime gameTime)
{
    #region 步骤 a.
    if (null != mFinal) // 已完成！！
        return;
    #endregion 步骤 a.
    ...
}
```

b. 更新所有对象。接着，调用每个游戏对象的更新函数来更新它们。在英雄的更新函数中，传入游戏手柄的右摇杆以实现控制。在 `BasketBall` 对象列表中，调用 `UpdateAndExplode()` 函数，如果返回值为 true（表示篮球确实爆炸了），则从列表中移除对应对象并更新分数。

```
public void UpdateGame(GameTime gameTime)
{
    ...
    #region 步骤 b.
    // 英雄移动：右摇杆
    mHero.Update(InputWrapper.ThumbSticks.Right);
    // 篮球……
    for (int b = mBBallList.Count-1; b >= 0; b--)
    {
        if (mBBallList[b].UpdateAndExplode())
        {
            mBBallList.RemoveAt(b);
            mBBallMissed++;
            mScore += kBballMissedScore;
        }
    }
    #endregion 步骤 b.
    ...
}
```

c. 处理所有对象之间的交互。现在需要处理游戏对象之间的任何交互。具体来说，需要遍历篮球列表，使用 `PrimitivesTouches()` 函数检查英雄是否与篮球发生了碰撞。如果发生了碰撞，则从列表中移除该 `BasketBall` 对象并更新分数。

### 第 3 章 ■ 2D 图形、坐标与游戏状态

```
public void UpdateGame(GameTime gameTime)
{
    ...
    #region 步骤 c.
    for (int b = mBBallList.Count - 1; b >= 0; b--)
    {
        if (mHero.PrimitivesTouches(mBBallList[b]))
        {
            mBBallList.RemoveAt(b);
            mBBallHit++;
            mScore += kBballTouchScore;
        }
    }
    #endregion 步骤 c.
    ...
}
```

d. 生成新敌人。接下来，你需要检查是否需要创建新的 `BasketBall` 对象。通过记录当前时间和上一次创建篮球的时间，然后判断这两个时间的差值是否大于创建时间间隔（`kBballMSecInterval`）。如果大于，就创建一个新的 `BasketBall` 对象，将其添加到列表中，并增加篮球总数。

```
public void UpdateGame(GameTime gameTime)
{
    ...
    #region 步骤 d.
    // 检查创建新篮球的条件
    TimeSpan timePassed = gameTime.TotalGameTime;
    timePassed = timePassed.Subtract(mCreationTimeStamp);
    if (timePassed.TotalMilliseconds > kBballMSecInterval)
    {
        mCreationTimeStamp = gameTime.TotalGameTime;
        BasketBall b = new BasketBall();
        mTotalBBallCreated++;
        mBBallList.Add(b);
    }
    #endregion 步骤 d.
    ...
}
```

e. 检查胜负条件。在更新函数中需要检查的最后一件事情是是否满足了胜负条件。对于这个游戏，你可以简单地通过判断当前分数（`mScore`）是否大于胜利分数或小于失败分数来实现。如果满足其中任一条件，就可以将对应的纹理赋值给 `mFinal` `TexturedPrimitive` 对象。

### 第 3 章 ■ 2D 图形、坐标与游戏状态

```
public void UpdateGame(GameTime gameTime)
{
    ...
    #region 步骤 e.
    // 检查胜利条件……
    if (mScore > kWinScore)
        mFinal = new TexturedPrimitive("Winner",
            new Vector2(75, 50), new Vector2(30, 20));
    else if (mScore < kLossScore)
        mFinal = new TexturedPrimitive("Looser",
            new Vector2(75, 50), new Vector2(30, 20));
    #endregion 步骤 e.
}
```



虽然并不简单，但你通常可以根据游戏规则，将游戏状态的更新函数划分为不同的逻辑步骤。刚才描述的五个步骤是：(1) 检查是否需要更新，(2) 更新所有游戏对象，(3) 处理所有游戏对象之间的交互，(4) 生成新敌人，(5) 检查输赢条件。这些步骤可以作为许多简单游戏的模板。

5. 最后一个需要的函数是 `draw` 函数。该函数通过调用英雄、篮球对象以及输赢图片各自的绘制函数来完成绘制。此外，还会输出状态信息以显示游戏分数和统计数据。

```csharp
public void DrawGame()
{
    mHero.Draw();
    foreach (BasketBall b in mBBallList)
        b.Draw();
    if (null != mFinal)
        mFinal.Draw();
    // 最后绘制，以便始终显示在最上层
    FontSupport.PrintStatus("Status: " +
        "Score=" + mScore +
        " Basketball: Generated( " + mTotalBBallCreated +
        ") Collected(" + mBBallHit + ") Missed(" + mBBallMissed + ")", null);
}
```

### 修改 `Game1` 以支持游戏状态

你需要完成的最后一项任务是在 `Game1.cs` 中初始化并连接游戏状态（`MyGame`）。如下代码所示，你可以轻松实现：声明一个新的 `MyGame` 对象，在 `LoadContent` 函数中初始化它，在 `Game1` 的 `Update` 函数中更新它，在 `Draw` 函数中绘制它。另外请注意，我们添加了按 A 按钮时实例化新 `MyGame` 对象以开始新游戏的功能。

```csharp
public class Game1 : Game
{
    ...
    MyGame mTheGame;

    public Game1()
    {
        ...
    }

    protected override void LoadContent()
    {
        ...
        mTheGame = new MyGame();
    }

    protected override void Update(GameTime gameTime)
    {
        ...
        mTheGame.UpdateGame(gameTime);
        if (InputWrapper.Buttons.A == ButtonState.Pressed)
            mTheGame = new MyGame();
        ...
    }

    protected override void Draw(GameTime gameTime)
    {
        ...
        mTheGame.DrawGame();
        ...
    }
}
```

现在你的游戏状态项目已完成。尝试构建并运行程序。它应该与之前图 3-13 所示的类似。记得通过获胜、失败和开始新游戏来测试程序，以验证游戏的行为。

## 总结

在本章中，你学习了创建自定义游戏所需的基本图形和特效原理。这包括修改游戏窗口、创建带纹理的图元以及向游戏窗口输出文字。

另一个涉及的重要概念是用户自定义坐标系。用户自定义坐标系提供了必要的灵活性和功能，以便正确控制用户看到的游戏世界。它还为各种类型的游戏提供了所需的定制能力。

最后，你了解了为对象提供简单行为以及为游戏提供简单游戏状态所需的内容。从技术和设计角度来看，游戏状态和对象行为是创建游戏的关键部分。对象在游戏世界中的行为方式以及它如何与用户和游戏状态交互，通常被称为游戏性。在接下来的章节中，你将学习如何创建更高级的对象行为和游戏状态。

## 第 3 章 ■ 2D 图形、坐标和游戏状态

## 快速参考

- **更改游戏窗口大小**  
  修改 `mGraphics.PreferredBackBufferWidth` 和 `mGraphics.PreferredBackBufferHeight`。记得调用 `mGraphics.ApplyChanges()` 函数以激活窗口大小的更改。

- **将窗口更改为全屏显示**  
  将 `mGraphics.IsFullScreen` 设置为 `true` 或 `false`。同样，记得调用 `mGraphics.ApplyChanges()` 函数以激活更改。

- **绘制并交互同一图形对象的多个副本**  
  定义一个类来抽象所需的行为——例如 `TexturedPrimitive` 类。记得为你的类同时定义 `Update()` 和 `Draw()` 函数会很方便。这些函数可以从 `Update()` 和 `Draw()` 函数中调用，用于更新和绘制对象。

- **使用你自己的游戏对象类**  
  1. 定义实例变量来表示你的游戏对象。  
  2. 在 `LoadContent()` 中实例化并初始化游戏对象。  
  3. 在 `Update()` 中轮询用户并更改游戏对象。  
  4. 在 `Draw()` 中绘制游戏对象。

- **使用用户自定义坐标系**  
  通过指定游戏窗口左下角的位置以及窗口代表的宽度，让用户定义所需的坐标空间。定义函数，通过平移、缩放和翻转 Y 轴，将用户自定义坐标空间转换为像素坐标空间。  
  在本章中，该功能定义在 `Camera` 类中。`SetCameraWindow()` 函数允许用户定义坐标系。  
  `ComputePixelPosition()` 和 `ComputePixelRectangle()` 函数实现了从用户自定义坐标空间到像素坐标空间的位置和矩形变换。

- **在用户自定义坐标系中绘制**  
  1. 调用 `Camera.SetCameraWindow()` 函数定义坐标空间。  
  2. 在定义的坐标空间中定义所有游戏对象。  
  3. 在绘制游戏对象之前，记得调用 `Camera.ComputePixelRectangle()` 函数，从用户自定义空间转换到像素空间。

- **将字体加载到项目中**  
  遵循与加载图像相同的步骤：右键单击 ContentProject 并找到字体文件。通常，这是将任何外部文件或资源加载到项目中需要遵循的步骤。

- **在游戏中绘制字体**  
  你可以使用 `FontSupport` 类，调用 `PrintStatus()` 函数将文本输出到游戏窗口的左上角，或者调用 `PrintStatusAt()` 函数将文本输出到用户自定义坐标系中的某个位置。

- **为游戏对象定义特定行为**  
  一种便捷的方法是从 `TexturedPrimitive` 类派生子类：  
  1. 向项目中添加一个新文件。  
  2. 实现行为（例如，修改 `Update()` 函数）。  
  3. 如果可能，重用 `Draw()` 函数。  
  4. 使用你的新类。

- **避免在 `Game1.cs` 文件中编写复杂代码**  
  创建一个单独的 `GameState` 对象来创建、维护和控制你自己的游戏状态。

- **实现你的 `GameState` 对象的 `Update()` 函数**  
  遵循以下简单步骤：  
  1. 检查是否需要更新（例如，游戏暂停或结束）。  
  2. 调用所有游戏对象的 `Update()` 函数。  
  3. 处理所有相关游戏对象之间的交互。  
  4. 必要时生成新敌人。  
  5. 检查输赢条件。

## 第 4 章  
## 让物体动起来

完成本章后，你将能够：

- 高效地编写带旋转纹理对象的程序  
- 理解旋转参考点的概念  
- 实现自主控制的渐进转向和锁定目标的追逐行为

正如你在第 3 章“2D 图形、坐标和游戏状态”末尾所看到的，游戏对象的行为变得更加复杂。你可能在“简单游戏对象”和“简单游戏状态”项目中已经注意到这一点，在那些项目中你创建了足球和篮球游戏对象。赋予这些对象的行为使它们能够在游戏窗口中移动，检测并响应与窗口边缘的碰撞。

本章介绍了一些基础数学知识，你需要这些知识来实现许多游戏中常用的行为和概念，包括弹丸、速度以及更高级的基于碰撞的行为。

旋转纹理



了解纹理的旋转方法是很好的起点，因为纹理旋转可用于多种任务，包括在游戏世界中定向物体、为物体添加滚动支持、修改物体的朝向以及产生更自然的碰撞反应。不过，在实现此类行为之前，有必要先探索旋转的基本概念——这将在下一个项目中进行。

## 旋转带纹理的图元项目

本项目演示如何在游戏窗口中移动物体并使其旋转（顺时针或逆时针），还演示如何选择球体对象（`TexturedPrimitive` 的实例）或标志对象（另一个 `TexturedPrimitive` 的实例）并对其进行缩放。图 [4-1] 展示了该项目运行时的示例。

![](img/index-95_1.jpg)

第 4 章 ■ 让物体动起来

**图 4-1**  运行旋转带纹理的图元项目

项目的控制方式如下：

- **左摇杆（WSAD 键）**：移动选中的图像
- **右摇杆（方向键）**：缩放选中的图像
- **按钮 A（K 键）**：选择球体
- **按钮 B（L 键）**：选择标志
- **按钮 Y（I 键）**：顺时针旋转选中的图像
- **按钮 X（J 键）**：逆时针旋转选中的图像

项目目标如下：

- 理解如何旋转纹理
- 理解旋转的参考位置

![](img/index-96_1.png)

第 4 章 ■ 让物体动起来

创建项目的步骤如下：

1. 修改 `TexturedPrimitive` 类以支持旋转。
2. 修改 `GameState` 类以旋转纹理。
3. 观察并测试结果。

### 修改 `TexturedPrimitive` 类

1. 修改 `TexturedPrimitive` 类，添加变量 `mRotateAngle`。该变量以*弧度*为单位保存纹理的顺时针旋转角度。弧度是描述角度的另一种单位；例如，一个圆周对应 360 度，或 2π 弧度。

MonoGame 以及其他游戏和图形 API 之所以使用弧度，是因为它与三角函数的关系。由于三角函数在这些 API 的许多领域中被广泛使用，弧度自然成为了描述角度的行业标准。

> **注意：** 如果需要复习或回顾弧度的概念，请参考 [`reference.wolfram.com/legacy/teachersedition/Teacher/AlgebraTrigMathematica24.Radiansanddegrees.html`](http://reference.wolfram.com/legacy/teachersedition/Teacher/AlgebraTrigMathematica24.Radiansanddegrees.html)。如果从度到弧度的认知转换比较困难，该库提供了便捷的辅助方法：`MathHelper.ToRadians()` 和 `MathHelper.ToDegrees()`。

```csharp
public class TexturedPrimitive
{
    ...
    protected float mRotateAngle; // In radians, clockwise rotation
    ...
}
```

第 4 章 ■ 让物体动起来

2. 既然已经声明了旋转角度变量，务必记得在其构造函数中进行初始化。`TexturedPrimitive` 类包含两个构造函数，因此旋转角度在两个构造函数中都进行初始化。两个构造函数都将该变量初始化为零，这意味着创建 `TexturedPrimitive` 对象时其旋转角度为零。

```csharp
public TexturedPrimitive(String imageName, Vector2 position, Vector2 size)
{
    ...
    mRotateAngle = 0f;
}
```

```csharp
public TexturedPrimitive(String imageName)
{
    ...
    mRotateAngle = 0f;
}
```

3. 接下来，既然需要修改旋转角度，应提供一个访问器。该访问器只需允许获取或设置旋转变量，如下所示：

```csharp
public float RotateAngleInRadian
{
    get { return mRotateAngle; }
    set { mRotateAngle = value; }
}
```


```
`4.` 你还需要修改 `TexturedPrimitive` 的 `update` 函数，以支持旋转角度的更新——这很容易做到，只需添加一个参数来指定旋转角度。在以下代码中，角度的变化会被累加到当前旋转角度上：

```
public void Update(Vector2 deltaTranslate, Vector2 deltaScale, float deltaAngleInRadian)
{
    mPosition += deltaTranslate;
    mSize += deltaScale;
    mRotateAngle += deltaAngleInRadian;
}
```

**注意**：你可能已经知道，在数学中，`delta` 一词用作“变化量”的同义词。因此，当参数名为 `deltaAngleInRadian` 时，你可以将其理解为“以弧度为单位的角度变化量”。

![](img/index-98_1.png)

## 第 4 章 ■ 让物体动起来

`5.` 最后一个需要修改的函数是 `TexturedPrimitive` 的 `Draw()` 函数。该函数包含三个主要步骤：将 `TexturedPrimitive` 的位置和大小转换为用于绘制的像素空间；计算旋转原点（即枢轴点）；以及使用 `SpriteBatch` 将纹理绘制到屏幕上。

a. 要将用户自定义的坐标空间转换为像素空间，可以使用你在第 3 章 `Camera` 类中创建的 `ComputePixelRectangle()` 函数。只需传入纹理的位置和大小，然后将结果存储在一个名为 `destRect` 的局部 `Rectangle` 变量中，后续绘制将使用该变量。

b. 接下来，通过将图像的宽度和高度分别除以二，计算出旋转原点 `org`。将旋转原点理解为纹理围绕旋转的枢轴点会很有帮助。

c. 最后，`SpriteBatch.Draw()` 函数将使用转换后的像素空间矩形 (`destRect`)、旋转角度 (`mRotationAngle`) 以及旋转原点（即图像参考位置 `org`）。

```
virtual public void Draw()
{
    // 定义纹理的位置和大小
    Rectangle destRect = Camera.ComputePixelRectangle(Position, Size);
    // 定义旋转原点
    Vector2 org = new Vector2(mImage.Width / 2, mImage.Height / 2);
    // 绘制纹理
    Game1.sSpriteBatch.Draw(
        mImage,
        destRect,                 // 在像素空间中绘制的区域
        null,
        Color.White,
        mRotateAngle,             // 旋转角度（顺时针）
        org,                      // 图像参考位置
        SpriteEffects.None, 0f);
}
```

## 第 4 章 ■ 让物体动起来

## 修改 `GameState` 类

`1.` 既然 `TexturedPrimitive` 类已经支持旋转，你可以在 `GameState` 类中使用它来验证功能是否正确。首先，添加以下 `TexturedPrimitive` 变量，并在构造函数中对它们进行初始化：

```
// 使用 TexturedPrimitive
TexturedPrimitive mBall, mUWBLogo;
TexturedPrimitive mWorkPrim;

public GameState()
{
    // 创建基本图元
    mBall = new TexturedPrimitive("Soccer",
        new Vector2(30, 30), new Vector2(10, 15));
    mUWBLogo = new TexturedPrimitive("UWB-JPG",
        new Vector2(60, 30), new Vector2(20, 20));
    mWorkPrim = mBall;
}
```

`2.` 接下来，修改 `update` 函数，使其支持选择当前操作的图元，并在按下 X 或 Y 按钮时对图元进行旋转：

```
public void UpdateGame()
{
    #region 选择要操作的图元
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
        mWorkPrim = mBall;
    else if (InputWrapper.Buttons.B == ButtonState.Pressed)
        mWorkPrim = mUWBLogo;
    #endregion

    #region 更新操作图元
    float rotation = 0;
    if (InputWrapper.Buttons.X == ButtonState.Pressed)
        rotation = MathHelper.ToRadians(1f);   // 每按一次旋转 1 度
    else if (InputWrapper.Buttons.Y == ButtonState.Pressed)
        rotation = MathHelper.ToRadians(-1f);  // 每按一次旋转-1 度

    mWorkPrim.Update(
        InputWrapper.ThumbSticks.Left,
        InputWrapper.ThumbSticks.Right,
        rotation);
    #endregion
}
```

`3.` 最后，修改 `DrawGame()` 函数，绘制两个 `TexturedPrimitive` 对象，并通过 `FontSupport` 类输出它们的旋转角度：

```
public void DrawGame()
{
    mBall.Draw();
    FontSupport.PrintStatusAt(
        mBall.Position,
        mBall.RoateAngleInRadian.ToString(),
        Color.Red);
    mUWBLogo.Draw();
    FontSupport.PrintStatusAt(
        mUWBLogo.Position,
        mUWBLogo.Position.ToString(),
        Color.Red);
}
``` 
```

以下是给定英文文本的中文翻译：


`Color.Black);`

`FontSupport.PrintStatus("A-Soccer B-Logo LeftThumb:Move RightThumb:Scale X/Y:Rotate", null);`

}

## 观察和测试结果

构建并运行项目。它的表现是否符合预期？如果是，尝试顺时针和逆时针旋转纹理。注意，它们会围绕图像中心旋转，这是因为我们定义了图像的原点或参考位置。本书后面会详细介绍这个重要概念。

## 向量

接下来要介绍的概念是*向量*。欧几里得向量被应用于许多研究领域，包括数学、物理学、计算机科学和工程学。它们在游戏中尤其重要：几乎每个游戏都会以某种方式使用向量。由于使用如此广泛，本节将专门讲解如何在游戏中理解和运用向量。

向量最常见的用途之一是表示物体的位移和方向。这很容易实现，因为向量由其大小和方向定义。仅利用这些少量信息，你就可以表示物体的速度或加速度等属性。如果你知道物体的位置、方向及其速度，就足以在没有用户输入的情况下在窗口中移动它。

> **注意** 向量的大小通常被称为其长度，或称*模长*。

### 向量回顾

在进一步深入之前，有必要回顾向量的概念，首先从如何定义向量开始。

向量可以通过两个点来指定。例如，给定任意位置 `P_a = (X_a, Y_a)` 和任意位置 `P_b = (X_b, Y_b)`，你可以将从 `P_a` 到 `P_b` 的向量（或 `V_ab`）定义为 `P_b – P_a`。下图和公式展示了这一表示：

`P_a = (X_a, Y_a)`

`P_b = (X_b, Y_b)`

`V_ab = P_b − P_a = (X_b − X_a, Y_b − Y_a)`

![](img/index-101_1.png)

![](img/index-101_2.png)

**图 4-2.** 由两个点定义的向量

现在有了向量 `V_ab`，你可以轻松确定它的长度（或大小）和方向。向量的长度等于创建它的两点之间的距离。在这个例子中，`V_ab` 的长度等于 `P_a` 与 `P_b` 之间的距离，而 `V_ab` 的方向是从 `P_a` 指向 `P_b`。

在 MonoGame 中，`Vector2` 类实现了二维向量的功能。方便的是，你也可以使用 `Vector2` 类来表示二维空间中的位置（例如点）。在前面的例子中，`P_a`、`P_b` 和 `V_ab` 都可以作为 `Vector2` 类的实例来实现；但只有 `V_ab` 是数学上定义的向量。`P_a` 和 `P_b` 表示的是位置，即用来创建向量的点。

回顾一下，向量也可以被归一化。*归一化向量*（也称为*单位向量*）的大小始终为 1。下面的公式和图展示了一个归一化向量：

`V_a = Vector2.Normalized(V) = (X_v, Y_v)`

**图 4-3.** 向量归一化

![](img/index-102_1.png)

![](img/index-102_2.png)

向量还可以旋转。例如，如果你有向量 `V_r = (X_r, Y_r)` 并希望将其旋转 θ（弧度），则可以使用下面的公式推导出 `X_r` 和 `Y_r`。图 4-4 展示了向量的旋转过程。

`X_r = X_v * cosθ + Y_v * sinθ`

`Y_r = -X_v * sinθ + Y_v * cosθ`

**图 4-4.** 向量按角度 theta（弧度）旋转

最后，务必记住：向量由其方向和大小定义；换句话说，两个向量可以彼此相等，而与它们的位置无关。图 4-5 显示了两个位于不同位置但具有相同方向和模长的向量（`V_a` 和 `V_bc`）。因为它们的方向和模长相同，所以这两个向量彼此相等。相比之下，向量 `V_d` 则不同，因为它的方向和模长与其他向量不同。

**图 4-5.** 二维空间中三个有效向量，其中两个向量彼此相等

![](img/index-103_1.jpg)

### 显示向量项目

该项目演示了如何在游戏窗口中表示和操作向量。你可以通过改变每个向量的属性（例如方向和大小）来选择和操控它们。该项目展示了三种不同的向量表示方式。图 4-6 是该项目运行时的示例。

**图 4-6.** 运行“显示向量”项目

项目的控制方式如下：

- **左摇杆 x 轴（AD 键）** 旋转位于 `Py` 的向量
- **左摇杆 y 轴（WS 键）** 增加和减小位于 `Py` 的向量的长度
- **右摇杆（方向键）** 更改当前选中的定位点位置（`P_a`、`P_b`、`P_x` 或 `P_y`）
- **按钮 A（K 键）** 选中 `Pa`
- **按钮 B（L 键）** 选中 `Pb`
- **按钮 X（J 键）** 选中 `Px`
- **按钮 Y（I 键）** 选中 `Py`

项目的目标如下：

- 了解向量的一些用途
- 理解如何定义向量
- 能够在指定位置定义一个向量

创建项目的步骤如下：

1. 创建 `ShowVector` 类。
2. 修改项目的 `GameState` 类。

在开始之前，将以下资源（位于 `Chapter04\SourceCode\ImagesAndFontsUsed` 文件夹中）添加到你的内容项目中：

- `Position.png`

#### 创建 `ShowVector` 类

1. 首先在 `GraphicsSupport` 文件夹中新建一个类，命名为 `ShowVector.cs`。

2. 添加以下两个静态变量，用于支持绘制 `ShowVector` 对象。你可以使用简单的 `Texture2D` 类型作为图像，并使用 `float` 类型表示图像的长宽比。

```csharp
protected static Texture2D sImage = null; // 类的单例
private static float kLenToWidthRatio = 0.2f;
```

3. 现在添加一个简单的静态函数，用所需的纹理加载图像变量。回想一下，本章使用的图像位于 `Chapter04/ImagesAndFontsUsed` 中。

```csharp
static private void LoadImage()
{
    if (null == sImage)
        ShowVector.sImage = Game1.sContent.Load<Texture2D>("RightArrow");
}
```

4. 你需要添加一个能够正确地将向量绘制到游戏窗口的函数。为此，添加一个 `DrawPointVector()` 函数，该函数接受两个参数：第一个是起始位置，第二个是方向。这两个参数都应为 `Vector2` 类型。

```csharp
static public void DrawPointVector(Vector2 from, Vector2 dir)
{
    ...
}
```

因为这个函数稍长，我们分部分来看：

a. 首先要加载向量图像，为绘制做准备。你可以使用之前创建的 `LoadImage()` 函数：

```csharp
LoadImage();
```

b. 接下来，你需要计算图像的正确旋转角度。可以通过计算向量方向（`Vector2 dir`）与 x 轴之间的夹角（theta）来实现，如下图所示。

> **注意** 当旋转为逆时针时，角度的符号为正。

为此，首先将给定向量除以其长度进行归一化。对于归一化向量，其长度就是斜边的大小，其值为



在单位向量中，`X` 分量的值为邻边长度，`Y` 分量的值为对边长度。这样一来，对归一化向量的 `X` 值取反余弦，即可得到相对于水平方向的旋转角度，如下图所示。

`Y` 值的符号表示旋转方向：正值为逆时针，负值为顺时针。在接下来的代码中，可以看到如何计算该角度：

```
#region Step 4b. Compute the angle to rotate

float length = dir.Length();
float theta = 0f;
if (length > 0.001f)
{
    dir /= length;
    theta = (float)Math.Acos((double)dir.X);
    if (dir.X < 0.0f)
    {
        if (dir.Y > 0.0f)
            theta = -theta;
    }
    else
    {
        if (dir.Y > 0.0f)
            theta = -theta;
    }
}
#endregion
```

![](img/index-106_1.png)

## 第 4 章 ■ 让物体动起来

**注意：** 此处使用 `x 轴` 是因为需要考虑所用图片的朝向。本项目使用的图片指向水平 `y` 方向。如果图片指向垂直 `y` 方向，则上述计算需要改用 `y 轴` 作为参考。或者，你也可以在将垂直指向的图片纳入项目之前，先将其旋转 90 度。

c. 现在你已经知道了图片的正确旋转角度，就可以绘制它了。通过调用 `Game1.sSpriteBatch.Draw()` 函数，并传入正确的旋转角度、图片以及目标矩形（可根据向量的位置 `from` 和长度 `length` 计算得出）来完成。不过，需要特别注意图片的旋转参考点。为了正确反映向量的位置和大小，需要围绕中间偏左的位置（箭头的起点）旋转图片。如下图所示：

```
#region Step 4c. Draw Arrow
// Define location and size of the texture to show
Vector2 size = new Vector2(length, kLenToWidthRatio * length);
Rectangle destRect = Camera.ComputePixelRectangle(from, size);
// destRect is computed with respect to the "from" position
// on the left side of the texture.
// We only need to offset the reference
// in the y from top left to middle left.
Vector2 org = new Vector2(0f, ShowVector.sImage.Height/2f);
Game1.sSpriteBatch.Draw(ShowVector.sImage, destRect, null, Color.White,
theta, org, SpriteEffects.None, 0f);
#endregion
```

d. 该函数的最后一部分是输出向量的方向和大小。可以使用之前创建的字体支持类中的 `PrintStatusAt()` 函数来实现：

```
#region Step 4d. Print status message
String msg;
msg = "Direction=" + dir + "\nSize=" + length;
FontSupport.PrintStatusAt(from + new Vector2(2, 5), msg, Color.Black);
#endregion
```

5. 现在，`DrawPointVector()` 函数（基于位置和方向绘制向量）已完成，接下来需要添加另一个函数来绘制两点之间的向量。利用刚刚创建的 `DrawPointVector()` 函数很容易实现。`DrawFromTo()` 函数用于绘制向量：

```
static public void DrawFromTo(Vector2 from, Vector2 to)
{
    DrawPointVector(from, to - from);
}
```

6. `ShowVector` 类中需要的最后一个函数是旋转函数。添加一个名为 `RotateVectorByAngle()` 的函数，该函数接受一个向量和期望的旋转角度。利用旋转角度，通过前面定义的向量旋转方程来实现向量的旋转。计算旋转后，函数应返回新的向量。如下代码所示：

```
static public Vector2 RotateVectorByAngle(Vector2 v, float angleInRadian)
{
    float sinTheta = (float)(Math.Sin((double)angleInRadian));
    float cosTheta = (float)(Math.Cos((double)angleInRadian));
    float x, y;
    x = cosTheta * v.X + sinTheta * v.Y;
    y = -sinTheta * v.X + cosTheta * v.Y;
    return new Vector2(x, y);
}
```

至此，你已经实现了 `ShowVector` 类，接下来可以修改 `GameState` 类以支持所需的向量。

## 修改 `GameState` 类



## 第 4 章 ■ 让物体动起来

### 1. 向 `GameState` 类中添加以下变量。这些变量将作为点或定位器来创建你所需的向量。记住，向量可以由两个点来定义。

```
// Size of all the positions
Vector2 kPointSize = new Vector2(5f, 5f);

// Work with TexturedPrimitive
TexturedPrimitive mPa, mPb; // The locators for showing Point A and Point B
TexturedPrimitive mPx; // to show same displacement can be applied to any position TexturedPrimitive mPy; // To show we can rotate/manipulate vectors independently Vector2 mVectorAtPy = new Vector2(10, 0); // Start with vector in the X direction;
TexturedPrimitive mCurrentLocator;
```

### 2. 修改 `GameState` 类的构造函数，使用图像、位置、大小和名称来初始化定位器或点。同时将当前定位器（当前选中的）设置为定位器 `mPa`。如下代码所示：

```
public GameState()
{
    // Create the primitives
    mPa = new TexturedPrimitive("Position",
        new Vector2(30, 30), kPointSize, "Pa");
    mPb = new TexturedPrimitive("Position",
        new Vector2(60, 30), kPointSize, "Pb");
    mPx = new TexturedPrimitive("Position",
        new Vector2(20, 10), kPointSize, "Px");
    mPy = new TexturedPrimitive("Position",
        new Vector2(20, 50), kPointSize, "Py");
    mCurrentLocator = mPa;
}
```

### 3. 声明并初始化所需变量后，现在可以在更新函数中添加代码来改变它们的状态。修改 `UpdateGame()` 函数以支持以下功能：

#### a. 允许用户通过轮询游戏手柄的 A、B、X、Y 按钮来更改当前选中的向量，并将 `mCurrentLocator` 改为相应的定位器：

```
#region Step 3a. Change current selected vector
if (InputWrapper.Buttons.A == ButtonState.Pressed)
    mCurrentLocator = mPa;
else if (InputWrapper.Buttons.B == ButtonState.Pressed)
    mCurrentLocator = mPb;
else if (InputWrapper.Buttons.X == ButtonState.Pressed)
    mCurrentLocator = mPx;
else if (InputWrapper.Buttons.Y == ButtonState.Pressed)
    mCurrentLocator = mPy;
#endregion
```

第 4 章 ■ 让物体动起来

#### b. 支持通过游戏手柄的右摇杆移动当前选中的向量，即改变 `mCurrentLocator`：

```
#region Step 3b. Move Vector
// Change the current locator position
mCurrentLocator.Position +=
    InputWrapper.ThumbSticks.Right;
#endregion
```

#### c. 允许用户通过左摇杆的 X 轴旋转 Py 向量：

```
#region Step 3c. Rotate Vector
// Left thumbstick-X rotates the vector at Py
float rotateYByRadian = MathHelper.ToRadians(
    InputWrapper.ThumbSticks.Left.X);
#endregion
```

#### d. 允许用户通过左摇杆的 Y 轴改变 Py 向量的长度：

```
#region Step 3d. Increase/Decrease the length of vector
// Left thumbstick-Y increase/decrease the length of vector at Py
float vecYLen = mVectorAtPy.Length();
vecYLen += InputWrapper.ThumbSticks.Left.Y;
#endregion
```

#### e. 将计算得到的更改应用到向量 Py 上：使用 `ShowVector` 类的 `RotateVectorByAngle()` 函数处理修改后的旋转角度，然后将 Py 归一化，以便使用新的缩放：

```
#region Step 3e. Compute vector changes
// Compute the rotated direction of vector at Py
mVectorAtPy = ShowVector.RotateVectorByAngle(mVectorAtPy, rotateYByRadian);
mVectorAtPy.Normalize(); // Normalize vectorAtPy to size of 1f
mVectorAtPy *= vecYLen; // Scale the vector to the new size
#endregion
```

### 4. 你可能已经猜到，最后需要在 `GameState` 类中修改的函数是 `DrawGame()`。你可以通过以下代码完成。如你所见，向量通过 `ShowVector` 类绘制，定位器则使用 `TexturedPrimitive` 的 `Draw()` 函数绘制。

```
public void DrawGame()
{
    // Drawing the vectors
    Vector2 v = mPb.Position - mPa.Position; // Vector V is from Pa to Pb
    // Draw Vector-V at Pa, and Px
    ShowVector.DrawFromTo(mPa.Position, mPb.Position);
    ShowVector.DrawPointVector(mPx.Position, v);

    Chapter 4 ■ GettinG thinGs MovinG

    // Draw vectorAtPy at Py
    ShowVector.DrawPointVector(mPy.Position, mVectorAtPy);
    mPa.Draw();
    mPb.Draw();
```


```csharp
mPx.Draw();

mPy.Draw();

// 向回显状态输出文本消息
FontSupport.PrintStatus(

    "定位点位置：A=" + mPa.Position +

    " B=" + mPb.Position,

    null);

}
```

## 前方方向

掌握了向量基础之后，我们现在可以讨论更多基于向量的游戏特定概念，首先从*前方方向*这一概念开始。这个简单的概念源于需要了解游戏对象面向哪个方向。例如，在平台类游戏中，前方方向决定英雄角色或敌人角色面向何方。

前方方向可用于影响游戏玩法，或者在方向改变时简单地翻转角色的纹理。加入对前方方向的支持，为你提供了一个方便的工具来实现许多类似游戏的动作。

### 前方方向项目

本项目通过控制火箭、火箭面向的方向以及由此发射抛射物的方向来演示如何使用前方方向概念。火箭可以移动、旋转和开火。用户的目标是用发射的抛射物击中一只蜜蜂。如果抛射物碰到蜜蜂，蜜蜂会在随机位置重生。

图 4-7 展示了本项目的运行示例。

![](img/index-111_1.jpg)

第 4 章 ■ 让物体动起来

***图 4-7.** 运行前方方向项目*

项目控制方式如下：

• **左摇杆（WSAD 键）** 改变火箭的位置

• **右摇杆的 x 轴（左/右箭头键）** 通过旋转火箭改变其前方方向

• **按钮 A（K 键）** 发射网兜

项目目标如下：

• 体验前方方向

• 练习沿预定义方向移动

创建项目的步骤如下：

1. 修改项目中的 `GameState` 类。
2. 观察结果。

第 4 章 ■ 让物体动起来

开始之前，请将以下资源（可在 `Chapter04\SourceCode\ImagesAndFontsUsed` 文件夹中找到）添加到你的内容项目中：

• `Insect.png`

• `Net.png`

• `Rocket.png`

## 修改 `GameState` 类

1. 添加支持所需游戏状态的以下变量。对于火箭，只需要一个 `TexturedPrimitive` 及其初始方向向量。对于抛射物（网兜），需要 `TexturedPrimitive`、表示飞行状态的 `bool`、速度向量以及表示速度的 `float`。蜜蜂只需要一个 `TexturedPrimitive` 及其状态的 `bool`。最后，还需要几个用于游戏统计的变量。

```csharp
// 火箭支持
Vector2 mRocketInitDirection = Vector2.UnitY; // 该值不变
TexturedPrimitive mRocket;

// 支持飞行中的网兜
TexturedPrimitive mNet;
bool mNetInFlight = false;
Vector2 mNetVelocity = Vector2.Zero;
float mNetSpeed = 0.5f;

// 昆虫支持
TexturedPrimitive mInsect;
bool mInsectPreset = true;

// 简单游戏状态
int mNumInsectShot;
int mNumMissed;
```

2. 接下来，将变量初始化为以下代码所示的值。这表示项目初始加载时的游戏状态。

```csharp
public GameState()
{
    // 创建并设置基本图元
    mRocket = new TexturedPrimitive("Rocket", new Vector2(5, 5), new Vector2(3, 10));
    // 初始时火箭指向正 y 方向
    mRocketInitDirection = Vector2.UnitY;
    mNet = new TexturedPrimitive("Net", new Vector2(0, 0), new Vector2(2, 5));
    mNetInFlight = false; // 直到用户按下 "A"，网兜不飞行
    mNetVelocity = Vector2.Zero;
    mNetSpeed = 0.5f;

    // 初始化一只新昆虫
    mInsect = new TexturedPrimitive("Insect", Vector2.Zero, new Vector2(5, 5));
    mInsectPreset = false;

    // 初始化游戏状态
    mNumInsectShot = 0;
    mNumMissed = 0;
}
```

3. 现在，更新函数需要更新每个游戏对象。这可以通过将对象及其行为分解为不同步骤来完成。

    a. 首先，从更新火箭的行为开始。你可以通过右摇杆的 x 轴旋转火箭，并通过左摇杆移动火箭。如下代码所示：

```csharp
mRocket.RotateAngleInRadian += MathHelper.ToRadians(InputWrapper.ThumbSticks.Right.X);
mRocket.Position += InputWrapper.ThumbSticks.Left;
```

    b. 其次，在按下 A 按钮时修改抛射物（网兜）的行为变量来更新它。如下代码所示。注意网兜发射时如何利用火箭的旋转和位置。

```csharp
/// 设置网兜进入飞行状态
if (InputWrapper.Buttons.A == ButtonState.Pressed)
{
    mNetInFlight = true;
    mNet.RotateAngleInRadian = mRocket.RotateAngleInRadian;
    mNet.Position = mRocket.Position;
    mNetVelocity = ShowVector.RotateVectorByAngle(
        mRocketInitDirection,
        mNet.RotateAngleInRadian) * mNetSpeed;
}
```

    c. 最后需要更新的是蜜蜂。通过检查其存活状态可以轻松完成。如果蜜蜂当前不存在，则应在随机位置重新创建。

```csharp
if (!mInsectPreset)
{
    float x = 15f + ((float)Game1.sRan.NextDouble() * 30f);
    float y = 15f + ((float)Game1.sRan.NextDouble() * 30f);
    mInsect.Position = new Vector2(x, y);
    mInsectPreset = true;
}
```

4. 更新函数的剩余部分需要处理对象间的碰撞或交互。对于本项目，你需要关心的是涉及网兜的碰撞。

因此，你可以检查网兜的飞行状态，如果网兜在飞行中，则更新其位置（基于其速度）及其碰撞检测。如果网兜碰到昆虫，重置状态并修改游戏统计。如果网兜与游戏窗口边界碰撞，则视为未命中。

```csharp
if (mNetInFlight)
{
    mNet.Position += mNetVelocity;
    if (mNet.PrimitivesTouches(mInsect))
    {
        mInsectPreset = false;
        mNetInFlight = false;
        mNumInsectShot++;
    }
    if ((Camera.CollidedWithCameraWindow(mNet) !=
         Camera.CameraWindowCollisionStatus.InsideWindow))
    {
        mNetInFlight = false;
        mNumMissed++;
    }
}
```

5. 你需要在 `GameState` 类中修改的最后一个函数是绘制函数。通过调用对象的绘制函数（如果其状态为 true）可以非常简单地完成。例如，网兜仅在飞行时才应绘制。此外，记得通过 `FontSupport` 类打印游戏状态。

```csharp
public void DrawGame()
{
    mRocket.Draw();
    if (mNetInFlight)
        mNet.Draw();
    if (mInsectPreset)
        mInsect.Draw();

    // 向回显状态输出文本消息
    FontSupport.PrintStatus(
        "捕获昆虫数量 = " + mNumInsectShot +
        " 未命中数量 = " + mNumMissed, null);
}
```

#### 观察结果

现在你已经实现了必要的代码，请构建并运行程序。测试程序，看其行为是否符合预期。注意当用户使用右摇杆时，火箭指向预期的方向。

这是因为前方方向正确地对齐了图像。

在编码本项目时你可能已经注意到，`GameState` 类包含了大量属于游戏状态内其他对象的变量，例如火箭对象（`TexturedPrimitive`）及其初始方向向量。这用于演示前方方向概念是可行的；但在真正的游戏中，将对象变量组织在游戏状态内被认为是糟糕的做法。你将在下一个项目中通过创建 `GameObject` 类来解决这个问题。

![](img/index-115_1.jpg)

第 4 章 ■ 让物体动起来

## 游戏对象
```


正如你在上一节末尾所见，使用 `GameState` 类进行原型设计和学习新概念，可以快速有效地启动项目。然而，作为开发者，设计游戏的架构是你的职责，通常应力求使其尽可能简洁清晰，同时保持可修改和可扩展的能力。当你在 `GameState` 类中包含一组相关变量时，随着游戏规模和多样性的增长，游戏架构可能会变得复杂和混乱。此外，创建相似对象会变得繁琐，因为每个对象的属性也需要声明。如你所知，解决这些问题的最简单方法是创建一个具有所需行为和属性的新类。

本节将上一个项目的 `GameState` 类中声明的一些属性和行为合并到一个名为 `GameObject` 的新类中。这些属性包括前方向、速度矢量（velocity）和速率（speed），使你能更好地控制游戏对象的移动。

■ **注意**：`velocity` 可以理解为物体位置的变化率。`velocity` 由方向（direction）和速率（speed，即大小）共同构成。如果你觉得熟悉，那是因为 `velocity` 非常适合用向量（vector）来表示，而向量同样具有方向和大小。

### 游戏对象项目

本项目演示如何通过移动游戏对象来控制在游戏窗口中的移动。你可以通过调整火箭的速率和前方向来移动它。图 [4-8] 展示了本项目运行时的示例。

*图 4-8. 运行游戏对象项目*

第 4 章 ■ 让物体动起来

项目的控制方式如下：

• **左摇杆的 Y 轴（A/D 键）** 控制火箭的飞行速率

• **右摇杆的 X 轴（左/右方向键）** 改变火箭的前方向

项目的目标如下：

• 将速度矢量（velocity）和前方向（front direction）抽象到一个新类中

创建项目的步骤如下：

1. 创建并理解 `GameObject` 类。
2. 修改游戏状态以支持新的 `GameObject` 类。
3. 观察并测试结果。

开始之前，请将以下资源（位于 `Chapter04\SourceCode\ImagesAndFontsUsed` 文件夹中）添加到你的内容项目中：

• `Arrow.png`

### 创建 `GameObject` 类

1. 创建一个名为 `GameObject` 的新类。`GameObject` 类应派生自 `TexturedPrimitive` 类，以便利用其先前定义的行为和属性。

```csharp
public class GameObject : TexturedPrimitive
{
    ...
}
```

2. 声明以下变量，以支持初始前方向、速度矢量方向和速率：

```csharp
// 初始前方向（当 RotateAngle 为 0 时）
protected Vector2 mInitFrontDir = Vector2.UnitY;
// GameObject 的行为：速度矢量
protected Vector2 mVelocityDir; // 若非零，则始终为单位向量
protected float mSpeed;
```

3. 为支持 `GameObject` 类的初始化，创建一个构造函数，该函数接受对象的名称、位置、大小和标签作为参数，并将其传递给基类。此外，将对象的速率和速度矢量变量设为其初始值。

```csharp
protected void InitGameObject()
{
    mVelocityDir = Vector2.Zero;
    mSpeed = 0f;
}
```

```csharp
public GameObject(String imageName, Vector2 position,
    Vector2 size, String label = null)
    : base(imageName, position, size, label)
{
    InitGameObject();
}
```

4. 为游戏对象创建一个简单的更新函数，根据其速率和速度矢量方向修改其位置。注意这是一个虚函数，子类可以重写它。

```csharp
virtual public void Update()
{
    mPosition += (mVelocityDir * mSpeed);
}
```

第 4 章 ■ 让物体动起来


5. 为 `GameObject` 的属性添加 get 和 set 访问器。这样一来，你就可以从其他类（例如 `GameState` 类）更改游戏对象的方向和速度。总共需要实现五个函数，具体说明如下：

a. 你创建的第一个访问器是 `InitialFrontDirection`。该函数允许你获取初始的前向方向，同时，如果传入的向量长度不为零，还可以设置初始前向方向。

```csharp
public Vector2 InitialFrontDirection
{
    get { return mInitFrontDir; }
    set
    {
        float len = value.Length();
        // 如果输入向量是有效的
        if (len > float.Epsilon)
            mInitFrontDir = value / len;
        else
            mInitFrontDir = Vector2.UnitY;
    }
}
```

b. 下一个访问器是 `FrontDirection`。它与上一个访问器类似，不同之处在于它返回一个 `ShowVector` 类型，并将传入的值应用到旋转角度上。你可以通过以下代码和图片了解实现该功能所需的数学运算：

```csharp
public Vector2 FrontDirection
{
    get
    {
        return ShowVector.RotateVectorByAngle(mInitFrontDir, RotateAngleInRadian);
    }
    set
    {
        float len = value.Length();
        if (len > float.Epsilon)
        {
            value *= (1f / len);
            double theta = Math.Atan2(value.Y, value.X);
            mRotateAngle = -(float)(theta - Math.Atan2(mInitFrontDir.Y, mInitFrontDir.X));
        }
    }
}
```

![](img/index-118_1.png)

c. 现在为速度创建访问器。你可以使用下面的代码轻松实现。注意它是如何通过将方向与速度相乘来获得速度的。

```csharp
public Vector2 Velocity
{
    get { return mVelocityDir * Speed; }
    set
    {
        mSpeed = value.Length();
        if (mSpeed > float.Epsilon)
            mVelocityDir = value / mSpeed;
        else
            mVelocityDir = Vector2.Zero;
    }
}
```

d. 添加一个简单的访问器来支持 `Speed`：

```csharp
public float Speed
{
    get { return mSpeed; }
    set { mSpeed = value; }
}
```

e. 最后，为 `VelocityDirection` 创建访问器：

```csharp
public Vector2 VelocityDirection
{
    get { return mVelocityDir; }
    set
    {
        float s = value.Length();
        if (s > float.Epsilon)
        {
            mVelocityDir = value / s;
        }
        else
            mVelocityDir = Vector2.Zero;
    }
}
```

现在 `GameObject` 类已经完成，并提供了必要的属性和行为，你可以修改 `GameState` 类以便在游戏中使用它们。

## 修改 `GameState` 类

1. 首先创建用于火箭初始位置、火箭游戏对象和箭头游戏对象的变量：

```csharp
Vector2 kInitRocketPosition = new Vector2(10, 10);
// 火箭支持
GameObject mRocket;
// 箭头
GameObject mArrow;
```

2. 在构造函数中使用如下所示的默认值初始化这些变量：

```csharp
public GameState()
{
    mRocket = new GameObject("Rocket", kInitRocketPosition, new Vector2(3, 10));
    mArrow = new GameObject("RightArrow", new Vector2(50, 30), new Vector2(10, 4));
    // 初始指向 x 方向
    mArrow.InitialFrontDirection = Vector2.UnitX;
}
```

3. 修改 `UpdateGame()` 函数，以便你可以控制和驾驶火箭，同时让箭头指向火箭的方向。

a. 要控制火箭，请使用游戏手柄的左、右拇指摇杆。右拇指摇杆控制火箭的角度或前向方向，而左拇指摇杆的 y 轴控制火箭的速度。此外，每当火箭与窗口边界碰撞时，检查并重置其位置。最后，记得调用火箭的更新函数。以下是实现此功能的代码：

```csharp
#region 步骤 3a. 控制和驾驶火箭
mRocket.RotateAngleInRadian += MathHelper.ToRadians(InputWrapper.ThumbSticks.Right.X);
mRocket.Speed += InputWrapper.ThumbSticks.Left.Y * 0.1f;
mRocket.VelocityDirection = mRocket.FrontDirection;
if (Camera.CollidedWithCameraWindow(mRocket) != Camera.CameraWindowCollisionStatus.InsideWindow)
{
    mRocket.Speed = 0f;
    mRocket.Position = kInitRocketPosition;
}
mRocket.Update();
#endregion
```

b. 通过计算火箭位置与箭头位置之间的向量，将该向量赋给箭头的前向方向属性，从而使箭头的前向方向指向火箭：

```csharp
#region 步骤 3b. 设置箭头指向火箭

Vector2 toRocket = mRocket.Position - mArrow.Position;
mArrow.FrontDirection = toRocket;

#endregion
```

4. 最后，只需在 `DrawGame` 中调用火箭和箭头游戏对象的绘制函数即可。同时记得更新状态输出，包含必要信息。

```csharp
public void DrawGame()
{
    mRocket.Draw();
    mArrow.Draw();
    // 输出文本消息以显示状态
    FontSupport.PrintStatus(
        "火箭速度(左摇杆-Y)=" + mRocket.Speed +
        " 速度方向(右摇杆-X):" +
        mRocket.VelocityDirection, null);
    FontSupport.PrintStatusAt(mRocket.Position, mRocket.Position.ToString(), Color.White);
}
```

#### 观察结果

通过将行为分组到一个新类中，而不是在游戏状态内声明多个变量，你创建了一个定义更清晰的对象，并通过将项目拆分为更易管理的部分来简化它。现在你可以实例化多个这样的对象，而不会显著增加代码的复杂度。在接下来的示例中，你会看到游戏对象也可能变得相当复杂；然而，通过将它们隔离在一个类中，你可以有效地隐藏大部分复杂性。这使得你在游戏中使用该对象以及修改对象整体行为变得更加容易。

![](img/index-121_1.jpg)

## 第 4 章 ■ 让物体动起来

## 追逐者

现在游戏对象可以在屏幕上移动，接下来可以研究一种更具体的行为——追逐。

追逐行为在游戏中的许多任务中都非常有用。最常见的包括基于投射物或子弹的行为，以及简单的敌人人工智能（AI）。

追逐对象的目标通常是捕捉它所瞄准的游戏对象。这需要通过程序来控制追逐者的前方方向和速度，以便它能够追踪目标。然而，通常要避免实现一个瞄准完美、总能击中目标的追逐者——因为如果投射物总能击中目标，而角色又无法躲避，游戏就会失去挑战性。不过，如果你的游戏设计需要，也并不意味着不应该实现完美的追逐者。在下一个项目中你将实现一个追逐者。

### 追逐者对象项目

本项目演示如何使用两个摇杆控制火箭游戏对象的移动速度和方向。按下 A 按钮会发射一条蛇来追逐火箭。你可以操控火箭并尝试躲避被击中。图 [4-9] 展示了该项目运行的示例。

*图 4-9. 运行追逐者对象项目*

第 4 章 ■ 让物体动起来

项目的控制方式如下：

- **左摇杆的 Y 轴（WS 键）** 控制火箭的飞行速度
- **右摇杆的 X 轴（左右方向键）** 改变火箭的前方方向
- **A 按钮（K 键）** 发射一条追逐火箭的蛇

项目的目标如下：

- 回顾向量的点积和叉积
- 研究并实现追逐行为

创建项目的步骤如下：

1. 回顾点积和叉积的概念。
2. 创建并实现 `ChaserGameObject` 类。
3. 修改 `GameState` 类以支持新的追逐者类。
4. 观察并测试结果。

在深入实现追逐行为之前，我们先回顾一下在追逐过程中正确旋转或转向游戏对象所需的数学知识。理解此操作需要两个概念：*点积*和*叉积*。

#### 点积

两个归一化向量的点积可以求出这两个向量之间的夹角。例如，请看以下语句。

已知：

`V1` = ( `X1`, `Y1` ) 和 `V2` = ( `X2`, `Y2` )

则有：

`V1` ⋅ `V2` = `X1` * `X2` + `Y1` * `Y2`


