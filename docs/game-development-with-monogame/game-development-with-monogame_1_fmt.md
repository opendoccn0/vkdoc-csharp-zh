# 2. 内容管道工具

有时改进游戏概念意味着改进游戏的一些结构组件，这可能不会带来任何视觉上的提升。例如，如果你希望艺术家为游戏做贡献并创建 2D 动画来装饰游戏，那么如果艺术家能够定义每个动画帧在精灵表单上的位置和尺寸，将为每个人节省时间。目前，这些信息是在代码中定义的，因此修改精灵表单可能需要更改代码。如果你将动画细节移到内容管道工具中，艺术家就可以在不更改任何代码的情况下更改动画。

注意：如第 [1] 章所述，你将继续改进《MonoGame Mastery》一书中开发的游戏。

在本章中，你将学习：
*   如何扩展内容管道工具以处理自定义资源
*   如何将玩家的动画迁移为由管道工具管理的资源
*   如何为游戏添加文本翻译

## 内容管道工具

首先，我们先快速回顾一下内容管道工具为我们做了什么。它对 MonoGame 开发者的主要作用是预处理资源，使其能够在游戏中使用。它接收由图形艺术家、音乐家、关卡设计师甚至程序员产出的资源，并对其进行转换，以便游戏代码能够直接使用，无需在代码更改和重新编译时再次处理。一旦转换完成，资源就不需要再次转换，并以转换后的新状态保存为 `.xnb` 文件。额外的好处是，它还会被压缩以占用更少的空间。

内容管道通过四个独立的步骤完成其工作。首先，它调用一个导入器对象，该对象将资源从磁盘加载到内存中。然后调用一个处理器，将内存中的数据转换为游戏可用的数据结构。最后，由于你不希望在游戏运行时重新处理资源，管道会使用一个写入器对象将数据结构存回磁盘，保存为 `.xnb` 文件。当游戏启动并需要该资源时，MonoGame 会在内部调用一个读取器对象，直接按原样加载数据结构，从而无需进一步转换即可立即使用。图 2-1 展示了 `.png` 图片资源的这一过程，它可以通过管道转换为 `Texture2D` 对象。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig1_HTML.png](img/508651_1_En_2_Fig1_HTML.png)
图 2-1 内容管道工具的工作原理

有两种方式可以启动内容管道工具。一种是通过其图形用户界面。另一种是在构建项目时通过 Visual Studio 启动。当使用可用的 Visual Studio 模板创建新的 MonoGame 项目时，会生成一个 `Content.mgcb` 文件，并将其包含在项目的 `Content` 目录中。右键单击该文件并选择属性时，你会看到如图 2-2 所示的内容。`Content.mgcb` 有一个名为 `MonoGameContentReference` 的自定义生成操作，它会在编译代码时调用内容管道工具来处理所有资源。该生成操作定义在已安装的 MonoGame NuGet 包中，位于你主目录下的 `.nuget` 文件夹内。例如，我的路径是 `C:\Users\LouisSalin\.nuget\packages\monogame.content.builder.task\3.8.0.1641\build\MonoGame.Content.Builder.Task.targets`。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig2_HTML.png](img/508651_1_En_2_Fig2_HTML.png)
图 2-2 `Content.mgcb` 的生成操作

让我们分别看看内容管道所需的四种对象类型，并了解管道是如何将图像导入并处理为 `Texture2D` 对象的。

### 内容导入器

内容导入器是一个用于从磁盘加载资源的类。该类必须继承自 `ContentImporter<T>`，并使用 `ContentImporter` 特性进行标记。这将允许内容管道工具发现该导入器，并将其作为导入器下拉列表中的一个选项。图 2-3 显示了内容管道工具中可用的导入器列表，其中纹理导入器已被选中。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig3_HTML.png](img/508651_1_En_2_Fig3_HTML.png)
图 2-3 内容管道工具中可用的导入器列表

在 MonoGame 框架中，纹理导入器的定义如下：

```
[ContentImporter(
".bmp", // Bitmap Image File
// ... there are a lot of image file types defined, most of which
// ... was edited out for reading purposes
".jng", ".jpg", ".jpeg", ".jpe", ".jif", ".jfif", ".jfi", // JPEG
".png", //Portable Network Graphics
DisplayName = "Texture Importer - MonoGame",
DefaultProcessor = "TextureProcessor")]
public class TextureImporter : ContentImporter
```

上述代码声明了一个 `TextureImporter` 类，它继承自泛型类型为 `TextureContent` 的 `ContentImporter`，`TextureContent` 是一个类类型，用于在资源加载后保存图像数据。`TextureImporter` 使用了 `ContentImporter` 类特性进行标记，该特性定义了这个代码可以导入哪些文件类型、在内容管道工具的下拉选择中显示什么名称，以及加载后处理该资源所需的内容处理器类。

导入器的工作很简单：打开文件流，读取文件内容，并将数据存储到一个专门用于保存这些数据的对象实例中。这项工作在导入器的 `Import()` 函数中完成。加载完成后，内容管道会获取数据并将其传递到管道的下一阶段，在那里进行数据处理。

在本节中，你将继续了解内容管道如何处理纹理，因此需要特别注意：`TextureImporter` 在加载图像时实际上创建了一个 `Texture2DContent` 的实例，这是可行的，因为 `Texture2DContent` 继承自 `TextureContent`，而后者正是导入器所使用的泛型类型。这一点在后续理解中很重要。

### 内容处理器

与上文提到的导入器类似，内容处理器同样可以通过内容管道工具（Content Pipeline Tool）中的下拉列表进行选择，如图 2-4 所示。管道工具可用的处理器必须继承自 `ContentProcessor<TInput, TOutput>` 抽象类，并使用 `ContentProcessor` 特性进行标记，该特性用于指定处理器在下拉列表中显示的名称。处理器的设计思路是：接收一个 `TInput` 类型的对象，将其转换为 `TOutput` 类型的对象，然后再传递到管道的下一个阶段。

我们继续来看图像是如何被处理为纹理的。`TextureProcessor` 的定义如下：

```
[ContentProcessor(DisplayName="Texture - MonoGame")]
public class TextureProcessor : ContentProcessor
```

此处，`TextureProcessor` 类的设计目的是将 `TextureContent` 类型的对象转换为同类型的新对象。由于上文看到的导入器会创建 `Texture2DContent` 对象（它继承自 `TextureContent`），因此 `TextureProcessor` 的输出也是一个 `Texture2DContent` 实例。处理器执行的操作之一就是生成 mipmap（如果需要的话）。

内容处理器可以拥有参数，这些参数会显示在内容管道工具属性面板的“处理器参数”（Processor Parameters）区域。这些参数从内容处理器类中读取。内容处理器类中任何具有公共 getter 和 setter 的类属性，都会被内容管道工具显示出来，用户可以修改它们的值。图 2-4 恰好展示了 `TextureProcessor` 提供的处理器参数：
*   `ColorKeyColor`
*   `ColorKeyEnabled`
*   `GenerateMipmaps`
*   `PremultiplyAlpha`
*   `MakeSquare`
*   `ResizeToPowerOfTwo`
*   `TextureFormat`

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig4_HTML.png](img/508651_1_En_2_Fig4_HTML.png)
图 2-4 内容管道工具中可用的处理器列表及可用的处理器参数

如果你希望更改处理器参数的默认值（默认值基于参数的类型），可以使用 `DefaultValueAttribute` 对这些参数进行标记。

让我们看看 `TextureProcessor` 是如何定义所有这些参数的：

```
[DefaultValueAttribute(typeof(Color), "255,0,255,255")]
public virtual Color ColorKeyColor { get; set; }
[DefaultValueAttribute(true)]
public virtual bool ColorKeyEnabled { get; set; }
public virtual bool GenerateMipmaps { get; set; }
[DefaultValueAttribute(true)]
public virtual bool PremultiplyAlpha { get; set; }
public virtual bool ResizeToPowerOfTwo { get; set; }
public virtual bool MakeSquare { get; set; }
public virtual TextureProcessorOutputFormat TextureFormat { get; set; }
```

现在，你已经导入并处理好了纹理，接下来需要将它们保存回磁盘。

### 内容写入器

将处理后的资源以 `.xnb` 格式保存回磁盘是内容写入器的职责。当内容管道工具需要保存某种特定类型的已处理数据时，它会在运行时发现内容写入器。因此，要保存类型为 `T` 的数据，代码库中必须有一个继承自 `ContentTypeWriter<T>` 并使用 `ContentTypeWriter` 特性标记的类。否则，将找不到任何写入器类，管道工具也就无法成功生成 `.xnb` 文件。

我们来看看管道是如何将 `Texture2DContent` 类的实例保存为 `.xnb` 文件的。在框架内部，定义了一个满足有效内容写入器条件的类：

```
[ContentTypeWriter]
class Texture2DWriter : BuiltInContentWriter
```

注意，`BuiltInContentWriter<T>` 继承自 `ContentTypeWriter<T>`，因此这是可行的。`BuiltInContentWriter` 类是内部类，仅用于框架内置的内容类型。

管道工具会调用指定内容写入器的 `Write()` 方法，并传入两个参数：一个输出对象（其接口允许使用者将多种不同类型的值以二进制数据形式写入磁盘），以及需要保存的内容对象。

内容写入器的次要职责是：指明需要哪个内容读取器来将 `.xnb` 文件重新加载回内存。内容对象序列化完成后，管道会调用输出对象的 `Flush()` 方法。这会导致在 `.xnb` 文件的起始位置附近写入一个头部，而头部中的元素之一就是内容读取器的完整类名——该读取器将被实例化以从磁盘加载数据。这个类名通过调用内容读取器的 `GetRuntimeReader()` 函数获得。在 `Texture2DWriter` 中你不会看到这个函数，因为它在其基类 `BuiltInContentWriter` 中被重写了，基类将内容读取器的类名设置为与内容写入器相同的名称（此处为 `Texture2DWriter`），只是将“Writer”替换为“Reader”。按照此逻辑，加载 `Texture2DContent` 对象将需要 `Texture2DReader` 的实例，我们接下来就会讨论它。

### 内容读取器

内容读取器是一个必须继承自 `ContentTypeReader<T>` 的类。与内容管道工具使用的其他三个类不同，这个类不需要用特性进行标记。这是因为 MonoGame 框架不会自动发现这个类。相反，当从磁盘加载 `.xnb` 文件时，文件头部之一包含了加载该文件所需的完整类名。一旦从文件头部读取出类名，MonoGame 就会创建该类的实例，并调用其 `Read()` 函数，该函数会加载与内容写入器写入磁盘相同的二进制数据。这一切都发生在调用内容管理器的 `Load<T>()` 函数将资源加载到游戏中的时候。

以下是框架中 `Texture2DReader` 的定义：

```
internal class Texture2DReader : ContentTypeReader
```

至此，你终于走完了一个完整的循环。`Texture2DReader` 继承自类型为 `Texture2D` 的 `ContentTypeReader`，而这正是你在游戏引擎中调用 `LoadTexture` 时所需要的：

```
protected Texture2D LoadTexture(string textureName)
{
    return _contentManager.Load(textureName);
}
```

总结一下，一张图像被处理为纹理需要经过以下步骤：

*   `TextureImporter` 加载一个 `.png` 文件（或其他支持的文件格式），并创建一个 `Texture2DContent` 对象。
*   `TextureProcessor` 对 `Texture2DContent` 对象进行处理和丰富。
*   然后，`Texture2DWriter` 将丰富后的 `Texture2DContent` 对象保存为 `.xnb` 文件，并将 `.xnb` 文件的某个头部设置为 `Texture2DReader` 类的完整类名，以便从磁盘读取。
*   最后，MonoGame 读取 `.xnb` 文件，确定需要一个 `Texture2DReader` 实例，并使用它将该文件读取为游戏可用的 `Texture2D` 对象。

我们在这里介绍了不少内部细节，但如果你希望开发自己的导入器、处理器、写入器和读取器，这些知识将非常重要。扩展内容管道工具以处理自定义数据类型并不罕见，你现在就可以做到。

## 扩展内容管道工具

你可以对游戏做的一项改进是：将关卡文本文件从解决方案中提取出来（目前 `Levels\LevelData\level1.txt` 被设置为嵌入资源），改为将其作为游戏资源处理。这样关卡设计师就可以为游戏做贡献，而无需在每次修改时都打开代码并重新编译。他们只需在自己喜欢的文本编辑器中打开文本文件，编辑关卡，然后运行内容管道工具即可。

但由于内容管道不知道如何将关卡文本文件转换为游戏可用的 `Level` 对象，你需要告诉它如何使用 `LevelReader` 来创建 `Level` 对象的实例。

快速回顾一下游戏中关卡是如何加载的：`LevelReader` 读取文本文件，该文件是由逗号分隔的数字组成的网格，其中 `0` 表示空格，`1` 表示存在一个射击炮塔。每行末尾的最后一个元素表示一个事件。下划线表示无事件，而字母 `g` 后跟一个数字则告诉游戏生成相应数量的直升机。这个机制非常简单，将在第 [4]（#508651_1_En_4_Chapter.xhtml）章中加以改进。现在，你将专注于让关卡文本文件成为由管道管理的资源。

如前所述，要创建你自己的管道扩展，你需要创建一个关卡导入器、一个关卡处理器、一个关卡写入器和一个关卡读取器。一旦它们编译成库 DLL，你就告诉内容管道工具引用该 DLL，它就能扫描该 DLL 并为你提供新的导入器和处理器。

### 创建管道扩展

MonoGame 提供了一个用于创建管道扩展的模板。在 Visual Studio 中，新建一个项目，选择 MonoGame 管道扩展模板，如图 2-5 所示。将项目命名为 `PipelineExtensions`。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig5_HTML.png](img/508651_1_En_2_Fig5_HTML.png)

图 2-5 MonoGame 管道扩展模板

这将在你的解决方案中创建一个 .Net 2.0 C# 库项目，其中包含两个初始文件：`Importer1.cs` 和 `Processor1.cs`。编译项目之前，在解决方案中将其设置为以 Release 模式编译，如图 2-6 所示。要配置解决方案属性，请右键单击解决方案并选择“属性”。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig6_HTML.png](img/508651_1_En_2_Fig6_HTML.png)

图 2-6 将你的管道扩展项目设置为以 Release 模式生成

编译解决方案，然后打开内容管道工具应用程序。在资产树视图中单击顶层的 Content 项以查看其属性。其中一项位于最底部，即导入到工具中的引用列表。它应该如图 2-7 所示。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig7_HTML.png](img/508651_1_En_2_Fig7_HTML.png)

图 2-7 Content 根项的属性
```

单击 `References` 属性，将弹出一个窗口，如图 2-8 所示。单击 `Add` 按钮，导航到你的管道扩展项目 DLL 的生成位置。它应该在 `PipelineExtensions\bin\Release\netstandard2.0\` 文件夹中。选择 `PipelineeExtensions.DLL` 文件，单击 `OK` 关闭弹出窗口。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig8_HTML.png](img/508651_1_En_2_Fig8_HTML.png)

图 2-8 向内容管道工具添加引用

现在，在为资产选择处理器和导入器时，你应该能在下拉选项中看到 `Importer1` 和 `Processor1`。示例见图 2-9。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig9_HTML.png](img/508651_1_En_2_Fig9_HTML.png)

图 2-9 `Importer1` 现在是一个可选项

请注意，从此刻起，当你对 `PipelineExtensions` 项目进行更改时，需要关闭内容管道工具应用程序，因为它正在使用该 DLL 文件，Visual Studio 将无法覆盖它。现在关闭它，因为你即将进行更改。

## 为扩展添加逻辑

让我们创建四个管道构建块。首先，删除 `Importer1.cs` 和 `Processor1.cs`。这两个文件不再需要。然后，创建以下四个类：

*   `LevelImporter`
*   `LevelProcessor`
*   `LevelWriter`
*   `LevelReader`

你的关卡导入器将读取关卡文本文件并将其转换为单个字符串。然后你的关卡处理器接收该字符串并输出一个 `Level` 对象，该对象将由关卡写入器保存为 `.xnb` 文件。最后，关卡读取器负责读取 `.xnb` 关卡文件，并为你的游戏提供一个可用的 `Level` 对象。

这将改变游戏代码访问和交互关卡资源的方式。虽然本章不会涉及这部分代码，但请参阅本书的源代码，了解游戏代码如何修改以适应新的管道扩展的完整细节。本章只介绍扩展的代码。可以说，将关卡文本文件作为字符串读入并转换为关卡事件列表的职责已经移到了管道扩展项目的 `Level.cs` 文件中。

### 加载与保存资产

说到这里，我们来看看你的 `LevelImporter` 类：

```csharp
[ContentImporter(".txt", DisplayName = "LevelImporter",
DefaultProcessor = "LevelProcessor")]
public class LevelImporter : ContentImporter<string>
{
    public override string Import(string filename, ContentImporterContext context)
    {
        return File.ReadAllText(filename);
    }
}
```

该类继承自 `ContentImporter<string>`，意味着它将加载资产文件并输出一个字符串。它还标记有 `ContentImporter` 特性，该特性指定关卡资产文件将是 `.txt` 文件，内容管道工具应用程序将在下拉选项中使用名称 `LevelImporter`，并且管道会将输出字符串传递给 `LevelProcessor` 类。

然后你重写 `Import()` 函数，并使用基础的 `IO.File.ReadAllText()` 函数将整个 `.txt` 文件（由内容管道在调用扩展时提供的 `filename` 参数所引用）作为字符串读取。

虽然这里没有使用 `context` 参数，但它对调试很有用。它的属性可用于检查当前处理器的中间目录和输出目录，而 `Logger` 属性则提供了一个记录器，你可以在运行内容管道工具时使用它输出消息。

接下来，你的 `LevelProcessor` 将如下所示：

```csharp
[ContentProcessor(DisplayName = "LevelProcessor")]
public class LevelProcessor : ContentProcessor<string, Level>
{
    public override Level Process(string input, ContentProcessorContext context)
    {
        return new Level(input);
    }
}
```

`LevelProcessor` 继承自 `ContentProcessor<string, Level>`，这意味着其重写的 `Process()` 函数接受一个字符串作为输入，并输出一个 `Level` 对象。它还标记有 `ContentProcessor` 特性，其 `DisplayName` 为 `LevelProcessor`。请注意，在本书的源代码中，`PipelineExtensions` 项目中有一个 `Level` 类，这里代码所指的正是这个类，而不是游戏项目的 `Level` 类。将字符串转换为 `Level` 的过程在 `MonoGame Mastery` 一书中有详细描述，其代码已迁移到扩展的 `Level` 类中。

现在来看看你的 `LevelWriter`，以便创建 `.xnb` 文件，该文件将简单地把关卡输出为一个字符串，即从原始资产文件读取的相同字符串。本可以更精确地输出关卡网格的尺寸，然后输出每行的每个值，但考虑到你将在第[4]章(#508651_1_En_4_Chapter.xhtml)中修改关卡资产，此时保存字符串本身更灵活。

```csharp
[ContentTypeWriter]
public class LevelWriter : ContentTypeWriter<Level>
{
    public override string GetRuntimeReader(TargetPlatform targetPlatform)
    {
        return "PipelineExtensions.LevelReader, PipelineExtensions";
    }
    protected override void Write(ContentWriter output, Level value)
    {
        output.Write(value.LevelStringEncoding);
    }
}
```

当需要将处理后的输出保存到 `.xnb` 文件时，内容管道会发现 `LevelWriter`，因为它标记有 `ContentTypeWriter` 特性。此时框架为你完成了大量工作，比如创建 `.xnb` 文件并写入其头信息。你在这里需要提供的只是一个重写的 `GetRuntimeReader()` 函数，该函数返回用于读回 `.xnb` 文件的 `LevelReader` 类的完整类名，以及一个重写的 `Write()` 方法，用以将 `Level` 值作为二进制文件写入磁盘。

最后，这里是你的 `LevelReader` 类：

```csharp
public class LevelReader : ContentTypeReader<Level>
{
    protected override Level Read(ContentReader input, Level existingInstance)
    {
        return new Level(input.ReadString());
    }
}
```

`LevelReader` 继承自 `ContentTypeReader<Level>`，这表明其 `Read()` 函数将返回 `Level` 类的一个实例。`Read()` 接受两个参数：一个 `ContentReader` 对象（它知道如何读取不同的二进制值并将其转换为基本类型），以及一个你要创建的对象的 `existingInstance`（这可能会让人困惑）。在调用 `Read()` 函数之前，管道会创建一个所需对象的默认实例，并将其作为 `existingInstance` 传入。这里，你忽略了该参数，并自行创建了一个新的关卡实例。

现在各个部分都已就位，你可以将关卡文件移出代码库，并像处理其他资产一样对待它们。在本书的源代码中，`level1.txt` 文件被移到了 `assets\levels\level1.txt`，与音效、音乐和纹理资产放在一起。然后它被添加到内容管道工具的 `Levels` 文件夹中，如图 2-10 所示。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig10_HTML.png](img/508651_1_En_2_Fig10_HTML.png)

图 2-10 `level1.txt` 现在是一个资产

## 将动画添加到内容管道

# 动画数据管理与内容管道集成

动画是另一项可以移出代码并交给内容管道工具管理的功能。游戏已经将动画精灵表单作为资产进行管理，但动画的具体细节（如每个动画帧的位置、尺寸和持续时间）仍写在代码中。在原版游戏中，`PlayerSprite` 的动画是通过以下代码定义的：

```
Animation _turnRightAnimation = new Animation(false);
_turnLeftAnimation.AddFrame(
new Rectangle(348, 0, AnimationCellWidth, AnimationCellHeight),
AnimationSpeed);
_turnLeftAnimation.AddFrame(
new Rectangle(232, 0, AnimationCellWidth, AnimationCellHeight),
AnimationSpeed);
_turnLeftAnimation.AddFrame(
new Rectangle(116, 0, AnimationCellWidth, AnimationCellHeight),
AnimationSpeed);
_turnLeftAnimation.AddFrame(
new Rectangle(0, 0, AnimationCellWidth, AnimationCellHeight),
AnimationSpeed);
```

每个动画只需定义四个帧，但对于更复杂的动画（包含更多帧），在代码中逐一指定会很快变得繁琐。更好的做法是将所有这些信息移到一个 XML 文件中，并将其作为资产与对应的精灵表单资产放在一起。虽然你也可以将信息存储为 JSON 或 YAML 等其他格式，但内容管道工具自带了内置的 XML 导入器，可以直接使用，从而避免再构建额外的扩展。

不过，在构建 XML 资产之前，你需要先在代码中定义用于存储动画数据的数据结构，然后基于它创建 XML 文件。这个数据结构必须被内容管道工具引用，以便工具能够访问它。当工具解析 XML 文件时，会自动实例化该数据结构并填充其公共属性。这意味着该数据结构必须位于一个库中，且该库的 DLL 需要被内容管道工具引用，就像你之前做的那样。

你可以直接在 `PipelineExtensions` 项目中添加一个新类，因为它已经被引用了，但这样就会错过改进游戏引擎的机会。动画本来就是引擎的一部分，定义动画帧的位置、尺寸和持续时间理应属于引擎的职责。因此，引擎也需要引用你的数据结构。优雅处理这种情况的唯一方法是在解决方案中新建一个 MonoGame `PipelineExtension` 项目，专门供引擎使用，而不是供游戏使用。像上一节那样创建项目，并将其命名为 `Engine2DPipelineExtensions`。将来，当引擎准备从游戏中分离出来成为独立库时，它会自带自己的一套管道扩展，其中就包括从 XML 文件读取动画数据的能力。

在新项目中，创建一个名为 `AnimationData.cs` 的类：

```
public class AnimationData
{
    public int AnimationSpeed;
    public bool IsLooping;
    public List<AnimationFrameData> Frames;
}
public class AnimationFrameData
{
    public int X;
    public int Y;
    public int CellWidth;
    public int CellHeight;
}
```

上面的数据结构模仿了代码中的内容。首先，创建一个动画，并用一个标志指示它是否为循环动画。另外，你将动画速度放在动画层级而非每一帧中，因为动画的所有帧通常使用相同的速度。然后，你有一个动画帧数据的列表，包含帧在精灵表单上的位置及其尺寸。

当读取 XML 资产时，会创建一个 `AnimationData` 对象，其中包含执行动画所需的所有帧。但这个 XML 长什么样？又该如何创建它？一个快速技巧是：编写一段代码，创建一个 `AnimationData` 对象并将其保存为 XML，然后用生成的 XML 文件作为模板来构建资产。

## 实现步骤

### 创建 XML 模板

`Program.cs` 是启动游戏的代码入口，我们暂时在那里生成 XML 模板。首先，将 `MonoGame.Framework.Content.Pipeline` 安装到 Game 项目中，它将用于将 `AnimationData` 对象序列化为 XML 文件。然后，打开 `Program.cs`，在 `Main()` 方法的开头添加以下代码。请记住，这全是临时性的。一旦你获得了 XML 模板，就需要撤销所有这些代码。

```
// using Microsoft.Xna.Framework.Content.Pipeline.Serialization.Intermediate;
// using System.Xml;
AnimationData data = new AnimationData();
AnimationFrameData frame1 = new AnimationFrameData();
AnimationFrameData frame2 = new AnimationFrameData();
frame1.X = 1;
frame1.Y = 1;
frame1.CellHeight = 1;
frame1.CellWidth = 1;
frame2.X = 2;
frame2.Y = 2;
frame2.CellHeight = 2;
frame2.CellWidth = 2;
data.AnimationSpeed = 1;
data.IsLooping = true;
data.Frames = new System.Collections.Generic.List<AnimationFrameData> {
    frame1, frame2 };
XmlWriterSettings settings = new XmlWriterSettings();
settings.Indent = true;
using (XmlWriter writer = XmlWriter.Create("animation.xml", settings))
{
    IntermediateSerializer.Serialize(writer, data, null);
}
```

这段代码开头有两行注释，指明了需要导入的命名空间（如果你不依赖 Visual Studio 自动发现的话）。

这里先创建一个包含虚拟数据的简单 `AnimationData` 对象，然后使用 `XmlWriter` 和内容管道的序列化器，将该数据转换为 XML 文件。当你运行游戏时，它会在加载游戏之前为你生成模板 XML 文件。你现在需要做的就是找到那个 XML 文件，并删除刚刚写的所有代码。该文件位于 `Game\bin\Debug\net5.0`（或类似路径，具体取决于你使用的 .Net 版本），内容如下：

```
<XnaContent>
  <Asset Type="Engine2DPipelineExtensions.AnimationData">
    <AnimationSpeed>1</AnimationSpeed>
    <IsLooping>true</IsLooping>
    <Frames>
      <Item>
        <X>1</X>
        <Y>1</Y>
        <CellWidth>1</CellWidth>
        <CellHeight>1</CellHeight>
      </Item>
      <Item>
        <X>2</X>
        <Y>2</Y>
        <CellWidth>2</CellWidth>
        <CellHeight>2</CellHeight>
      </Item>
    </Frames>
  </Asset>
</XnaContent>
```

XML 文件以 `XnaContent` 标签开头，指明包含要写入数据的类的程序集。接着是 `Asset` 标签，用于将下面的数据映射到接收它的具体类。此后的每个标签对应类中的一个公共变量，而像 `Frames` 这样的列表则包含一系列 `Item` 标签，用于填充列表中的每一帧。有了这些信息，你就可以将 `PlayerSprite` 的动画数据迁移到一个资产中。

### 创建 TurnLeft 动画资源

在 `assets\animations\Player` 文件夹中新建一个名为 `turn_left.xml` 的文件：

```
<XnaContent>
  <Asset Type="Engine2DPipelineExtensions.AnimationData">
    <AnimationSpeed>1</AnimationSpeed>
    <IsLooping>false</IsLooping>
    <Frames>
      <Item>
        <X>348</X>
        <Y>0</Y>
        <CellWidth>AnimationCellWidth</CellWidth>
        <CellHeight>AnimationCellHeight</CellHeight>
      </Item>
      <Item>
        <X>232</X>
        <Y>0</Y>
        <CellWidth>AnimationCellWidth</CellWidth>
        <CellHeight>AnimationCellHeight</CellHeight>
      </Item>
      <Item>
        <X>116</X>
        <Y>0</Y>
        <CellWidth>AnimationCellWidth</CellWidth>
        <CellHeight>AnimationCellHeight</CellHeight>
      </Item>
      <Item>
        <X>0</X>
        <Y>0</Y>
        <CellWidth>AnimationCellWidth</CellWidth>
        <CellHeight>AnimationCellHeight</CellHeight>
      </Item>
    </Frames>
  </Asset>
</XnaContent>
```

该文件遵循与模板相同的格式，但填充了原始游戏代码中用于创建 `_turnLeftAnimation` 动画所使用的数据。现在将此文件添加到内容管道工具中，将导入器设置为 `Xml Importer – MonoGame`，处理器设置为 `No Processing Required`，然后生成资源，此时应为动画生成对应的 `.xnb` 文件。接下来你只需要将其作为游戏内容加载，并通过 `AnimationData` 对象构建动画即可。

在 `BaseGameState` 类中添加一个新函数以加载你的 `AnimationData`：

```
protected AnimationData LoadAnimation(string animationName)
{
    return _contentManager.Load<AnimationData>(animationName);
}
```

在 `GameplayState` 类中添加以下私有常量：

```
private const string PlayerAnimationTurnLeft = "Sprites/Animations/FighterSpriteTurnLeft";
```

然后通过调用来加载动画，并通过一个新的构造函数参数将其传递给 `PlayerSprite` 对象：

```
var turnLeftAnimation = _contentManager.Load<AnimationData>(animationName);
```

## 游戏文本国际化

本章中你将处理的最后一件事是如何使用内容管道工具自动生成 `SpriteFonts`，以便能够绘制任何语言的文本。你所改进的游戏原本没有任何国际化支持，屏幕上显示的文本只有英文。你将通过以下两个步骤来改进它：

* 为游戏将要支持的每种语言使用字符串资源，并让 .Net Framework 适当地本地化你的游戏。
* 使用 `Localized Font Processor` 生成 Unicode 的 `SpriteFonts`。

原始游戏的内容管道工具在构建资源时只会为所有英文字符生成 `SpriteFonts`。对于英文中的每个字符，内容管道会生成一个用于在屏幕上绘制该字符的纹理。但为什么不针对所有现有的 Unicode 字符都创建纹理呢？因为这会耗费非常长的时间。因此，你需要一种不同的策略：仅针对游戏中实际使用的字符构建 Unicode 纹理。这可以通过为你的字体使用 `Localized Font Processor` 来实现，如图 2-11 所示。该处理器的作用是查找 `SpriteFont` XML 文件中的 `ResourceFiles` 标签，该标签列出了项目中所有的 .Net 资源文件。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig11_HTML.png](img/508651_1_En_2_Fig11_HTML.png)

图 2-11 选择 `Localized Font Processor`

对于每个资源文件，它会查看文件中的所有字符串，并仅为这些字符串中的字符创建纹理。

那么，让我们从创建资源文件并引入 .Net 本地化系统开始。如图 2-12 所示，在游戏项目的 `Content` 文件夹上右键单击，添加一个名为 `Strings.resx1` 的新资源项。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig12_HTML.png](img/508651_1_En_2_Fig12_HTML.png)

图 2-12 添加你的第一个资源

添加资源后，双击它并编辑该资源文件，使其内容如图 2-13 所示。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig13_HTML.png](img/508651_1_En_2_Fig13_HTML.png)

图 2-13 英文文本

你可以看到这里包含了游戏目前为止所需的所有文本。现在修改代码，使用该资源文件，而不是代码中硬编码的字符串。将资源文件中的文本实例替换为对应的资源。例如，将 `GameplayState.cs` 中的这行：

```
_levelStartEndText.Text = "Good Luck, Player 1!";
```

改为：

```
_levelStartEndText.Text = Strings.GoodLuckPlayer1;
```

然后，编辑 `Program.cs`，在 `Main()` 方法的开头添加以下代码：

```
Strings.Culture = CultureInfo.CurrentCulture;
```

这将把应用程序的区域性设置为运行该游戏的机器的当前区域性。

现在你需要添加一些文本翻译。在 `Content` 文件夹中创建两个新的资源文件：

* `Strings.fr.resx`
* `Strings.ja.resx`

通过使用这种命名格式，.Net Framework 会根据为游戏设置的区域性自动选择正确的 `Strings` 资源文件。法语和日语区域性分别由代码 `fr` 和 `ja` 表示，因此如果你将游戏设置为这些区域性，.Net 将使用这些代码找到正确的资源文件。如果某个代码对应的资源文件未找到，.Net 会默认使用 `Strings.resx` 文件（即英文文本）。

法语和日语资源文件的内容分别参见图 2-14 和图 2-15。请注意，我不会说日语，因此我使用了谷歌翻译来获取日语字符串。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig15_HTML.png](img/508651_1_En_2_Fig15_HTML.png)

图 2-15 日文文本

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig14_HTML.png](img/508651_1_En_2_Fig14_HTML.png)

图 2-14 法文文本

现在回到 `Program.cs`，你可以通过将游戏区域强制设置为这些语言来让游戏使用法语或日语。例如，将设置当前区域的那行代码替换为以下代码：

```
Strings.Culture = CultureInfo.GetCultureInfo(JAPANESE);
```

生成并运行游戏，你会发现多了一个问题：日文字符变成了空框，如图 2-16 所示。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig16_HTML.png](img/508651_1_En_2_Fig16_HTML.png)

图 2-16 空白字体

这是因为你使用的是 `Arial` 字体，而我的 Windows 机器上安装的 `Arial` 字体不包含日文字符。当内容管道工具构建字体纹理时，它会在构建机上将找到的字体光栅化为纹理。但如果该字体没有所需的字符，纹理中就会渲染出一个空框。

最简单的解决方法是在 `SpriteFont` 文件中将字体从 `Arial` 改成 `MS Gothic`，后者包含日文字符。不过遗憾的是，它的英文字符不太美观。更好的方法是从网上下载一款更合适的字体。`Noto Serif JP` 字体可以在此处免费获取：[`https://fonts.google.com/specimen/Noto+Serif+JP`](https://fonts.google.com/specimen/Noto%252BSerif%252BJP)。下载并安装后，将 `Game\Content\Fonts` 下所有 `SpriteFonts` 中的 `Arial` 字体更改为这个新字体：

```
Noto Serif JP
```

重新生成项目，你应该就能看到日文文本了，如图 2-17 所示。

![../images/508651_1_En_2_Chapter/508651_1_En_2_Fig17_HTML.png](img/508651_1_En_2_Fig17_HTML.png)

图 2-17 屏幕上正确渲染的日文文本

## 小结

在本章中，你深入了解了内容管道工具以及它的四个构建块（`内容导入器`、`内容处理器`、`内容编写器` 和 `内容读取器`）如何协同工作，将资源文件转换为可复用的游戏资产。然后你扩展了内容管道工具，使其能够将关卡文件和动画细节作为正确的游戏资产进行处理。最后，你使用 `本地化字体处理器` 和资源字符串将游戏设置为可翻译成多种不同语言。

# 3. 摄像机与图层

在将游戏对象组织进游戏世界方面，你可以对游戏进行一些改进。目前游戏直接使用屏幕坐标将对象放置到屏幕上，然后简单地在原地渲染对象，除了某些精灵对象过大时应用简单的缩放效果外，无需进一步的变换。虽然这对于简单游戏来说足够合理，但随着游戏的演进，将对象带入屏幕会变得复杂。例如，直升机和炮塔必须在屏幕外生成，然后移动到指定位置，以模拟玩家不断向上移动关卡的错觉。此外，如果你增加了更改游戏渲染分辨率的能力，在屏幕外生成对象会变得更加困难：当屏幕分辨率为 1280×720 时，x=1500 的轴线可能在屏幕外，但若分辨率为 1920×1080，则可能位于屏幕内。

在改进游戏的过程中，你也会彻底把它弄坏。

在本章中，你将：

*   了解摄像机的工作原理及其带来的可能性。
*   向游戏中添加摄像机。
*   创建一个新的游戏状态，让玩家和摄像机持续向上移动。

## 摄像机

为游戏添加摄像机作为从不同角度和位置观察游戏世界的方式，是最具冲击力的改动之一。想象你是一位电影导演，正在室外拍摄一条繁忙的街道，人们来来往往，而摄像机沿着街道中间缓缓推进，营造出有趣的视觉冲击。在电子游戏中，摄像机的工作原理与此相同。游戏对象被放置在世界中，摄像机的任务是在游戏世界中移动，并将其“看到”的内容捕捉到屏幕上。炮塔不再是通过人为向下移动来制造移动的假象，而是固定在世界中的某个位置，摄像机随玩家一起移动。

当然，你的摄像机是一种抽象概念。它们并不会真正“看到”世界。相反，它们抽象了一系列变换，这些变换会在所有游戏对象渲染到屏幕时应用。这些变换会获取游戏对象在世界中的坐标和尺寸，并将它们转换为最终绘制对象所用的屏幕坐标。图 3-1 展示了同一游戏世界被两个不同位置的摄像机“看到”的效果，以及这如何影响世界中的对象在屏幕上的位置。如你所见，在游戏世界中移动摄像机会导致世界的不同部分被绘制到屏幕上。使用摄像机 A 时，只绘制了房子的左下部分，而树木被完全忽略；而使用位于后方并向右移动了一点的摄像机 B，则可以将整个场景绘制到屏幕上。这一切都无需移动任何游戏对象。

![../images/508651_1_En_3_Chapter/508651_1_En_3_Fig1_HTML.png](img/508651_1_En_3_Fig1_HTML.png)

图 3-1 不同的摄像机位置展示不同的世界

在游戏中使用摄像机将带来一些新的可能性，并简化事情。你将在后续章节中做的一件事是构建一个关卡编辑器，让你可以将炮塔放置在远离屏幕的地方，并使用摄像机来模拟游戏过程。如果没有摄像机，在关卡设计器中放置炮塔就必须转换为当玩家到达合适位置时生成炮塔，这样更复杂且容易出错。

### 相机的工作原理

游戏开发中有两种类型的相机：透视相机和正交相机。我们都熟悉透视相机的工作原理：物体离相机或眼睛越远，看起来就越小。这对于 3D 游戏非常有用，因为场景会被真实地渲染出来。然而，透视相机对于 2D 游戏就不那么有用了，因为除了偶尔的缩放之外，实际上并不需要透视效果——而且缩放也并不常见。相反，你应该使用正交相机，它的工作方式与透视相机完全相同，只是它不关心物体离相机的距离。无论物体就在相机正前方还是在一千英里之外，它们都会以相同的尺寸被绘制在屏幕上。

如图 3-2 所示，物体在游戏中使用世界坐标放置，并且可能具有不同的坐标系，其原点和坐标轴方向与 MonoGame 2D 渲染目标不同。相机的工作是接收世界坐标并将其转换为屏幕坐标，它通过不同的变换来实现这一点，即平移、旋转和缩放。

![../images/508651_1_En_3_Chapter/508651_1_En_3_Fig2_HTML.png](img/508651_1_En_3_Fig2_HTML.png)

图 3-2 将世界坐标转换为屏幕坐标

不过，在你的游戏中，你会保持简单，使用与 MonoGame 相同的 X 轴和 Y 轴，因此不需要任何变换。另外，由于你没有使用任何透视效果，你也不需要创建所谓的投影（即离相机更近的物体投影到屏幕上时，看起来比远处的物体更大）。然而，你的相机将直接位于视口的正中央，也就是游戏屏幕的正中心。你的相机还能够旋转和缩放，因此在将世界物体转换为屏幕物体时，你需要考虑到这一点。

首先，你需要处理这样一个事实：你拥有两个不同原点的坐标系：世界原点和相机原点。为了营造相机放大、缩小或旋转的错觉，你需要基于相机的原点（而不是世界原点）来变换物体。

在 MonoGame 中，如果你想围绕一个物体的中心点旋转它，你必须先将该物体的中心点（即物体的原点）移动到世界原点，执行旋转，再将该物体移回它原本的位置。否则，物体会围绕世界原点而不是自身原点旋转，很可能会飞出屏幕。

类似地，为了营造相机在旋转的错觉，你需要将相机的原点连同世界中的所有物体一起移动到世界原点，然后旋转世界中的所有物体，最后将所有物体移回原位。要营造相机在放大和缩小的错觉，你也可以采用类似的操作：相机的原点必须与世界原点重合，然后缩放物体，再将所有物体移回原位。幸运的是，你可以同时进行旋转和缩放。

处理好相机的旋转和缩放之后，你只需要根据物体相对于相机原点的位置，将它们放置在屏幕上即可。要做到这一点，你只需将世界原点移动到相机原点，在此过程中平移所有世界物体。

因此，对于每个游戏物体，你需要执行以下步骤：

1.  通过从相机原点到世界原点的平移，从相机空间移动到世界空间。
2.  缩放并旋转物体。
3.  通过平移与第 1 步中的向量相反的向量，将物体移回它原本在世界中的位置。
4.  通过一个由相机位置表示的向量进行平移，将物体移动到相机的坐标系中。

图 3-3 展示了这一过程。

![../images/508651_1_En_3_Chapter/508651_1_En_3_Fig3_HTML.png](img/508651_1_En_3_Fig3_HTML.png)

图 3-3 使用相机生成图像所需的所有步骤

### 为你的游戏添加相机

有了正确的线性代数知识，再加上互联网上关于这个主题的各种教程，实现一个相机系统并不太难。不过，MonoGame 已经有现成的库，其中包含了很好的相机实现。在本节中，你将了解 [`MonoGame.Extended`](https://www.monogameextended.net/) NuGet 库，并使用它提供的正交相机类。

首先，打开解决方案的 NuGet 包管理器（位于“工具 ➤ NuGet 包管理器 ➤ 管理解决方案的 NuGet 包”），搜索 `MonoGame.Extended`，然后选择该包，如图 3-4 所示。

![../images/508651_1_En_3_Chapter/508651_1_En_3_Fig4_HTML.jpg](img/508651_1_En_3_Fig4_HTML.jpg)

图 3-4 MonoGame.Extended NuGet 包

将该库安装到解决方案中的 Game 项目中。

接下来，我们为游戏创建一个新的 `GameState`。你正在改进的这个游戏使用一个自定义引擎，该引擎会加载 `GameState` 类的实例来运行游戏。每个游戏状态对象拥有自己的输入处理器和游戏命令。这允许你创建测试用的游戏状态，以便试验引擎并尝试新功能。在这里，你在 `Game\States\Dev` 文件夹中创建一个新的 `TestCameraState.cs` 文件。

```
public class TestCameraState : BaseGameState
{
    private const string PlayerAnimationTurnLeft = "Sprites/Animations/FighterSpriteTurnLeft";
    private const string PlayerAnimationTurnRight = "Sprites/Animations/FighterSpriteTurnRight";
    private const string PlayerFighter = "Sprites/Animations/FighterSpriteSheet";
    private PlayerSprite _playerSprite;
    private OrthographicCamera _camera;

    public override void LoadContent()
    {
        var viewportAdapter = new DefaultViewportAdapter(_graphicsDevice);
        _camera = new OrthographicCamera(viewportAdapter);
        _playerSprite = new PlayerSprite(LoadTexture(PlayerFighter),
            LoadAnimation(PlayerAnimationTurnLeft),
            LoadAnimation(PlayerAnimationTurnRight));
        _playerSprite.Position = new Vector2(0, 0);
    }
}
```

这个`TestCameraState`的目标是测试相机，因此你至少需要一个游戏物体显示在屏幕上，而`PlayerSprite`对象是一个理想的测试对象。初始化`PlayerSprite`需要我们在第 2 章中讨论过的两个动画定义。

该类还包含一个来自`MonoGame.Extended`的`OrthographicCamera`，通过以下两条 import 语句导入：

```
using MonoGame.Extended;
using MonoGame.Extended.ViewportAdapters;
```

相机在`LoadContent()`方法中实例化，当需要加载特定游戏状态类所需的资源时，引擎和 MonoGame 会调用该方法。`PlayerSprite`的创建方式与`GamePlayState`类中的相同。相机通过传入一个视口适配器来实例化，但这是可选的。在底层，`MonoGame.Extended`会在未指定适配器时创建一个默认的视口适配器。

视口适配器是对视口概念的一个简单包装，视口基本上就是你屏幕上看到的内容。它有一个边界矩形、高度和宽度。`DefaultViewportAdapter`会查看所提供图形设备的视口，以设置其内部的宽度和高度。从这个意义上说，它与游戏自身的视口是一样的。

然后实例化正交相机。在内部，`MonoGame.Extended`使用以下构造函数：

```
public OrthographicCamera(ViewportAdapter viewportAdapter)
{
    _viewportAdapter = viewportAdapter;
    Rotation = 0;
    Zoom = 1;
    Origin = new Vector2(viewportAdapter.VirtualWidth / 2f,
        viewportAdapter.VirtualHeight / 2f);
    Position = Vector2.Zero;
}
```

您的摄像机创建时的旋转角度为零，缩放值为`1`。但有趣的是，摄像机的原点位于视口中心。另一方面，摄像机的位置被设置为`(0, 0)`。需要注意的是，这两者是相互独立的，并在将世界坐标转换为屏幕坐标的两个不同步骤中使用。摄像机的原点位于屏幕坐标系中，用于围绕自身旋转和缩放游戏对象，而不是使用默认的 MonoGame 原点`(0, 0)`。摄像机的位置是其游戏世界中的位置，因此它位于世界坐标系中。根据摄像机在世界中的实际位置，它被用来将游戏对象移入或移出视口。

`Camera`类提供了一些额外的功能供您使用。它可以移动、重新定位、缩放和旋转。它还允许您指定最小和最大缩放级别，以防止用户超出设定的边界。此外，它还有一个边界矩形和一些实用函数，允许您查询摄像机以判断其边界矩形内是否包含某个`Point`、`Vector`或`Rectangle`。这对于后续判断对象是否在屏幕上可见非常有用。最后，它还提供了将屏幕坐标转换为世界坐标以及反向转换的函数。在第 4 章中创建关卡编辑器并需要确定鼠标点击处的世界坐标时，您将使用`ScreenToWorld()`函数。

现在您可以重写`BaseStateClass`的`Render()`方法：

```
public override void Render(SpriteBatch spriteBatch)
{
    var transformMatrix = _camera.GetViewMatrix();
    spriteBatch.Begin(transformMatrix: transformMatrix);
    _playerSprite.Render(spriteBatch);
    spriteBatch.End();
}
```

您的`Render()`方法仅将玩家精灵渲染到屏幕上。该方法与基类的不同之处在于，您现在向`spriteBatch.Begin()`方法提供了一个变换矩阵，MonoGame 将根据摄像机在游戏中的位置使用该矩阵来变换您的游戏对象。该变换矩阵可通过调用`_camera.GetViewMatrix()`获得。`Render()`行之前的缩进是我们的一个老习惯，目的是为了更直观地看出`Begin()`和`End()`调用之间的代码，这纯粹是出于美观考虑。

最后，必须重写`SetInputManager()`和`HandleInput()`方法，以将游戏命令转换为可操作的事件。游戏状态类需要定义输入管理器，这些管理器知道如何将从鼠标、键盘或游戏手柄捕获的输入转换为预定义的输入命令（在`DevInputCommand.cs`中定义）。输入管理器会获得一个映射器类（在`DevInputMapper.cs`中定义）。映射器和命令使得游戏状态中的`HandleInput()`能够接收到一系列需要处理的命令，例如移动摄像机、移动玩家、退出游戏等。

### 让摄像机随玩家一同向上移动

现在，您将在`TestCameraState`中重现游戏的一部分：玩家持续向上移动，但摄像机需要跟随玩家。在原始游戏中，玩家实际上并没有移动；相反，游戏对象向下移动以营造玩家向上飞行的错觉。但现在，您将让玩家向上移动，而摄像机将跟随其一同移动。

首先，将注意力转向玩家精灵对象。在新的范例中，您希望玩家持续向游戏世界上方移动，而摄像机将以相同的速度跟随。玩家游戏对象已经有一个默认速度，因此您可以重用该速度。此外，您希望保留玩家在屏幕上移动战斗机的功能。为此，您需要在玩家按下向上移动的键盘键时提高战斗机的速度。然后，当按键松开时，您将引入一个新行为，使玩家缓慢地向屏幕底部向下移动。最后，当玩家按下向下移动的键时，玩家将加速向屏幕底部移动。

实现此行为的策略如下：当没有按键被按下时，玩家的移动速度会比摄像机稍慢。这将导致战斗机精灵向下移动，因为摄像机的向上移动速度稍快。但为了防止玩家移出屏幕，您需要将精灵保持在屏幕边界内。为此，游戏状态会在玩家到达屏幕底部时将其向上推。接下来，玩家精灵将拥有向上加速和向下加速的速度，用于处理按下向上和向下键的情况。让我们看看`PlayerSprite`类所做的更改：

```
private Vector2 _playerNormalUpSpeed = new Vector2(0, -8.0f);
private Vector2 _playerBoostUpSpeed = new Vector2(0, -15.0f);
private Vector2 _playerBoostDownSpeed = new Vector2(0, -6.0f);
public Vector2 CurrentUpSpeed { get; private set; }
```

已知摄像机速度为`10.0`，您将玩家的三个不同速度设置为指向向上的向量。正常速度将为`8.0`，这确实比摄像机的`10.0`速度稍慢。但当向上加速时，玩家将以`15.0`的速度在屏幕上向上移动，而向后加速时仅以`6.0`的速度移动。您还拥有`CurrentUpSpeed`属性，允许游戏状态根据键盘输入设置玩家的速度。当玩家精灵被实例化时，它默认为`_playerNormalUpSpeed`速度。

您还需要一个公共方法来重置玩家速度（当没有按下向上或向下键时）：

```csharp
public void StopVerticalMoving()
{
    CurrentUpSpeed = _playerNormalUpSpeed;
}
```

现在您可以更改玩家的移动方式。您不再在调用 `MoveUp()` 或 `MoveDown()` 时更改对象在世界中的位置，而是更改玩家的当前速度：

```csharp
public void MoveUp()
{
    CurrentUpSpeed = _playerBoostUpSpeed;
}

public void MoveDown()
{
    CurrentUpSpeed = _playerBoostDownSpeed;
}
```

最后，您在 `Update()` 方法中更改玩家的位置，只需将当前速度向量加到当前位置上：

```csharp
public void Update(GameTime gametime)
{
    Position += CurrentUpSpeed;
    if (_currentAnimation != null)
    {
        _currentAnimation.Update(gametime);
    }
}
```

现在您可以将注意力转回 `TestCameraState` 类。首先，将默认摄像机速度设置为 `10.0`：

```csharp
private const float CAMERA_SPEED = 10.0f;
```

然后，在每次 `Update()` 调用期间，更新 `PlayerSprite` 对象并使摄像机向上移动：

```csharp
public override void UpdateGameState(GameTime gameTime)
{
    _playerSprite.Update(gameTime);
    _camera.Position += new Vector2(0, -CAMERA_SPEED);
}
```

最后，为了让玩家保持在边界内，你需要添加一个 `KeepPlayerInBounds()` 方法，该方法将在每次更新时被调用。该方法通过比较玩家边界与摄像机边界矩形的每条边，来验证玩家精灵是否位于摄像机的边界矩形内，并校正玩家的位置以使其保持在边界内。这就是当玩家掉落到屏幕底部边缘以下时，摄像机会将玩家向上推的位置。

```csharp
private void KeepPlayerInBounds()
{
    if (_playerSprite.Position.X < _camera.BoundingRectangle.Left)
    {
        _playerSprite.Position = new Vector2(
            _camera.BoundingRectangle.Left,
            _playerSprite.Position.Y);
    }
    if (_playerSprite.Position.X + _playerSprite.Width > _camera.BoundingRectangle.Right)
    {
        _playerSprite.Position = new Vector2(
            _camera.BoundingRectangle.Right - _playerSprite.Width,
            _playerSprite.Position.Y);
    }
    if (_playerSprite.Position.Y < _camera.BoundingRectangle.Top)
    {
        _playerSprite.Position = new Vector2(
            _playerSprite.Position.X,
            _camera.BoundingRectangle.Top);
    }
    if (_playerSprite.Position.Y + _playerSprite.Height > _camera.BoundingRectangle.Bottom)
    {
        _playerSprite.Position = new Vector2(
            _playerSprite.Position.X,
            _camera.BoundingRectangle.Bottom - _playerSprite.Height);
    }
}
```

最后，你映射输入命令以使玩家移动，并确保在最后调用 `KeepPlayerInBounds()` 方法。请注意，`HandleInput()` 方法由你的引擎在每一帧的更新阶段调用。

```csharp
public override void HandleInput(GameTime gameTime)
{
    InputManager.GetCommands(cmd =>
    {
        if (cmd is DevInputCommand.DevQuit)
        {
            NotifyEvent(new BaseGameStateEvent.GameQuit());
        }
        if (cmd is DevInputCommand.DevPlayerUp)
        {
            _playerSprite.MoveUp();
        }
        if (cmd is DevInputCommand.DevPlayerDown)
        {
            _playerSprite.MoveDown();
        }
        if (cmd is DevInputCommand.DevPlayerRight)
        {
            _playerSprite.MoveRight();
        }
        if (cmd is DevInputCommand.DevPlayerLeft)
        {
            _playerSprite.MoveLeft();
        }
        if (cmd is DevInputCommand.DevPlayerStopsMovingHorizontal)
        {
            _playerSprite.StopMoving();
        }
        if (cmd is DevInputCommand.DevPlayerStopsMovingVertical)
        {
            _playerSprite.StopVerticalMoving();
        }
        KeepPlayerInBounds();
    });
}
```

现在，你可以在游戏启动时调用新的 `TestCameraState` 来体验新的摄像机系统。在 `Program.cs` 中，将 `MainGame()` 构造函数调用中的 `SplashState` 替换为 `TestCameraState`：

```csharp
using (var game = new MainGame(WIDTH, HEIGHT, new TestCameraState(), DEBUG))
```

现在，运行游戏将运行你的测试状态，你可以操控玩家精灵和摄像机，让它们在游戏世界中不断向上移动。

## 小结

在本章中，我们介绍了摄像机的概念，解释了正交摄像机的工作原理以及如何将世界坐标转换为屏幕坐标，从而开启了操控由摄像机观察的游戏世界而非屏幕上的对象的可能性。接着你安装了 `MonoGame.Extended` 库，并在游戏中使用其正交摄像机，同时使用一个新的游戏状态类以避免破坏实际的 `GamePlayState` 类。