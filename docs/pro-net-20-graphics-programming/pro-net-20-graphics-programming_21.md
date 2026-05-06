# 说明

我们在此处创建的新 `Bitmap` 对象基于指定的 JPEG 文件 `rama.jpg`。如果系统上有相应的编码器/解码器，你也可以使用其他类型的文件。我们将在本章后面的“编码器与解码器”一节中讨论编码器和解码器。

运行此代码时，它会将图像绘制到你的窗体上，图像的左上角位于客户端窗口的像素点 `(0, 0)` 处，正如 `DrawImage` 方法调用中所指定的那样。

图 5-1 显示了结果。（图像中是一只非常温顺、听话的狗，它是在印度从水沟里被救出来的。它的名字叫拉玛。）

![Image 65](img/index-123_1.png)

**104**

第 5 章 ■ 图像

**图 5-1.** *窗体中的图像*

这是你可以用来读取和显示图像的最简单的应用程序。正如你所期望的，你可以对图像的显示进行比此示例更多的控制，你将在本章后面的“显示图像”一节中看到这一点。

#### Metafile 类

`Metafile` 类提供了处理*矢量图像*的功能。这个类的作用更像是一个记录器。当你使用 `Metafile` 对象执行绘图操作时，该对象会将这些操作记录在一个队列中。当你将 `Metafile` 对象绘制到绘图表面时，它会重放这些绘图操作，并逐一将其应用到绘图表面。如果对绘图表面应用了任何活动变换（例如旋转、缩放或平移），这些变换将分别应用于每个单独的绘图操作。

未来，在实现高分辨率显示器的可缩放图标时，图元文件将变得非常重要。例如，目前 Windows 操作系统中的某些图形项是以硬编码方式用固定数量的像素绘制的，但在高分辨率 LCD 屏幕上观看时却显得太小而不够舒适。解决这个问题的方法是用图元文件图标替换现有的基于光栅的图标，这些图标使用以矢量表达的图形操作来描述，并且可以任意缩放大小。

然而，在本书中，我们主要关注光栅图像，因此我们将几乎只专注于 `Image` 类和 `Bitmap` 类。

### 位图的类型

GDI+ 支持表 5-1 中列出的位图文件格式。该表还列出了可能的每像素位数存储格式以及每种格式支持的压缩类型。这些特性将在以下各节中描述。

第 5 章 ■ 图像

**105**

**表 5-1.** *GDI+ 支持的位图类型*

| 格式 | 描述 | 每像素位数 | 压缩 |
|--------|-------------|----------------|-------------|
| BMP | Windows 位图是 Windows 使用的标准格式。 | 1, 4, 8, 15, 24, 32, 64 | 无 |
| EXIF | 可交换图像文件是许多数码相机使用的 JPEG 文件格式的一种变体。它包含有关图像（例如拍摄日期和快门速度）以及相机（例如制造商和型号）的附加信息。 | | 有损 |
| GIF | 图形交换格式是网页的常见格式。它适用于屏幕截图和线条图。此外，GIF 可以包含多个图像，这些图像可以像动画一样播放。 | 1, 2, 4, 8 | 无损 |
| JPEG | 联合图像专家组是网页的另一种常见格式。它最适合用于照片。 | | 有损 |
| PNG | 便携式网络图形格式类似于 GIF，但具有更多功能。它支持更高的颜色深度，并支持渐进式图像显示，这在通过慢速网络连接传输图像时可能会用到。 | 彩色：8, 24, 48；灰度：1, 2, 4, 8 | 无损 |
| TIFF | 标签图像文件格式是一种较旧的格式。它支持多种颜色深度和压缩。TIFF 文件通常用于桌面出版、传真、3D 应用程序和医学成像。 | 多种 | |

#### 颜色深度

当你将位图存储到持久性存储介质（例如磁盘上的文件）中时，通常可以选择指定图像的颜色深度，即每像素的位数。如第 2 章所述，如果颜色以 RGB 格式指定，并且你需要 8 位来指定颜色的红、绿、蓝各分量的强度级别，那么你需要 24 位的磁盘空间来存储单个像素的颜色信息。如果图像包含 Alpha 信息，则每像素还需要另外 8 位。

有时为了节省空间，图像的颜色信息会采用*颜色映射表*的形式（有时也称为*颜色表*或*调色板*）。在这种情况下，位图不为每个像素存储红、绿、蓝值，而是为每个像素存储一个整数。该整数是颜色映射表的索引（因此代表一种颜色）。如果图像中的颜色总数少于 256 种，则颜色表最多需要 256 种颜色，因此每个像素的索引可以包含在一个字节（8 位）中。因此，与每像素存储 24 位或 32 位的位图相比，你可以显著减小文件大小。如果位图是单色位图，仅使用两种颜色，则可以为颜色使用每像素 1 位。

如今，决定是否对位图实现颜色映射表（从而限制颜色数量和文件大小）更多地是受需要保持图像足够小以便在互联网上高效传输的影响，而不是受存储图像所需内存量的影响。JPEG 文件不使用颜色映射表，但 GIF 文件可以使用。颜色映射表最适合用于不使用大量颜色的简单图像，例如图表和其他线条图。

#### 压缩格式

GDI+ 支持许多用于存储位图的标准文件格式。其中许多文件格式支持有损或无损压缩。

使用*有损*压缩时，压缩过程中可能会丢失一些信息，但对于某些类型的图像，这些丢失的信息是难以察觉的。照片适合使用有损压缩。有损压缩有多个级别。压缩率越高，丢失的信息越多，压缩后的图像与原始图像的偏差就越大。

如果你对具有规则矩形图案的图像使用有损压缩，你会看到线条周围出现一种称为*像素化*的效果。线条看起来不会那么整齐，你可能会看到类似线条阴影的东西，这就是像素化效果。

*无损*压缩利用了图像内矩形图案的规律性。单一颜色的长水平或垂直行程可以用参数化方式表示，从而显著减小文件大小。传统上，屏幕截图和计算机生成的图形使用无损压缩可以有效地压缩。然而，随着更花哨的用户界面（例如 Windows XP 中带有渐变标题栏和渐变控件的界面）的出现，无损压缩的效果变得越来越差。

### 编码器与解码器

当你使用 `Bitmap` 对象处理图像时，你实际上并不关心 GDI+ 内部使用的格式。你只需通过 `Bitmap` 对象与图像交互，并让 GDI+ 处理存储细节。然而，在保存和加载图像时，你非常关心图像的格式。例如，如果你要保存图像以供另一个程序使用，或者需要满足特定的存储要求，你需要控制图像的保存方式。

在 GDI+ 中，你使用*编码器*将图像保存到文件，并使用*解码器*从文件加载图像。有时，在讨论编码器和解码器时，我们会使用术语 *codecs*，这是编码器和解码器*两者*的通用术语。



`Encoder`和`Decoder`类使您能够扩展 GDI+ 以支持任何图像格式。

.NET Framework 为不同的图像格式提供了一系列编码器和解码器。如果您需要 .NET Framework *未*提供的编码器或解码器，您可以自行编写。

那么，如何找出系统上可用的编解码器呢？您可以使用`ImageCodecInfo`类，如下列代码所示。

> **注意** `ImageCodecInfo`位于`System.Drawing.Imaging`命名空间中，因此要运行此示例，您需要在文件顶部添加一条`using`语句。如果这是一个控制台应用程序，您首先需要添加对`System.Drawing.dll`和`System.Drawing.Design.dll`的引用。

```
// Get an array of available codecs
ImageCodecInfo[] availableCodecs;
availableCodecs = ImageCodecInfo.GetImageEncoders();
int numCodecs = availableCodecs.Length;
for (int i = 0; i < numCodecs; i++)
{
    Console.WriteLine("Codec Name = " + availableCodecs[i].CodecName);
    Console.WriteLine("Class ID = " + availableCodecs[i].Clsid.ToString());
    Console.WriteLine("Filename Extension = " + availableCodecs[i].FilenameExtension);
    Console.WriteLine("Flags = " + availableCodecs[i].Flags.ToString());
    Console.WriteLine("Format Description = " + availableCodecs[i].FormatDescription);
    Console.WriteLine("Format ID = " + availableCodecs[i].FormatID.ToString());
    Console.WriteLine("MimeType = " + availableCodecs[i].MimeType);
    Console.WriteLine("Version = " + availableCodecs[i].Version.ToString());
    Console.WriteLine();
}
```

以下是我在机器上运行此代码时得到的输出。当您运行代码时，应该会得到类似的结果（别忘了将输出类型更改为控制台应用程序）。

```
Codec Name = Built-in BMP Codec
Class ID = 557cf400-1a04-11d3-9a73-0000f81ef32e
Filename Extension = *.BMP;*.DIB;*.RLE
Flags = Encoder, Decoder, SupportBitmap, Builtin
Format Description = BMP
Format ID = b96b3cab-0728-11d3-9d7b-0000f81ef32e
MimeType = image/bmp
Version = 1

Codec Name = Built-in JPEG Codec
Class ID = 557cf401-1a04-11d3-9a73-0000f81ef32e
Filename Extension = *.JPG;*.JPEG;*.JPE;*.JFIF
Flags = Encoder, Decoder, SupportBitmap, Builtin
Format Description = JPEG
Format ID = b96b3cae-0728-11d3-9d7b-0000f81ef32e
MimeType = image/jpeg
Version = 1

Codec Name = Built-in GIF Codec
Class ID = 557cf402-1a04-11d3-9a73-0000f81ef32e
Filename Extension = *.GIF
Flags = Encoder, Decoder, SupportBitmap, Builtin
Format Description = GIF
Format ID = b96b3cb0-0728-11d3-9d7b-0000f81ef32e
MimeType = image/gif
Version = 1

Codec Name = Built-in TIFF Codec
Class ID = 557cf405-1a04-11d3-9a73-0000f81ef32e
Filename Extension = *.TIF;*.TIFF
Flags = Encoder, Decoder, SupportBitmap, Builtin
Format Description = TIFF
Format ID = b96b3cb1-0728-11d3-9d7b-0000f81ef32e
MimeType = image/tiff
Version = 1

Codec Name = Built-in PNG Codec
Class ID = 557cf406-1a04-11d3-9a73-0000f81ef32e
Filename Extension = *.PNG
Flags = Encoder, Decoder, SupportBitmap, Builtin
Format Description = PNG
Format ID = b96b3caf-0728-11d3-9d7b-0000f81ef32e
MimeType = image/png
Version = 1
```

从该输出可以看出，在我的机器上，我有 BMP、JPEG、GIF、TIFF 和 PNG 文件类型的编解码器。

#### 像素格式

每个图像都有一个关联的*像素格式*。图像的像素格式指定了图像的色深、颜色是否通过颜色映射表索引，以及图像是否包含 Alpha 信息。

当您从文件读取图像时，文件中包含图像的像素格式。当图像保存在内存中时，像素格式也保存在内存中。它是图像构成的一个组成部分。

要了解图像的像素格式，您可以使用`PixelFormat`属性（这是`Image`类的一个属性，因此被`Bitmap`和`Metafile`类继承）。

当您创建图像时，可以指定所需的像素格式，或者使用一个构造函数，该构造函数返回与指定绘图表面像素格式匹配的图像。当您克隆图像时（即使用现有图像创建新图像），可以显式指定新克隆图像的像素格式，这意味着您可以根据需要更改它。

`PixelFormat`属性包含一个属于`PixelFormat`枚举（属于`System.Drawing.Imaging`命名空间）的值。`PixelFormat`枚举包含三种不同类型的成员，我们将在此逐一介绍。

#### 可用的像素格式

表 5-2 中显示的 14 个成员定义了像素格式的受支持值。

成员名称的设计旨在概括它们所代表的像素格式。首先，所有名称都以单词`Format`为前缀。名称的下一部分表示每像素的位数（即该格式用于存储单个像素颜色信息的内存量）——例如`8bpp`或`32bpp`。下一部分描述了这些位所代表的信息类型：

- `Rgb` 表示每像素的存储被分解为红色、绿色和蓝色分量。
- `Argb` 表示每个像素还有一个 Alpha 分量。
- `PArgb` 表示红色、绿色和蓝色分量已根据 Alpha 分量进行了预乘。
- `Indexed` 表示使用了颜色表。
- `Grayscale` 表示没有颜色，而是指定数量的灰度级。

> **注意** 根据 Alpha 分量进行预乘是一种技术，涉及在存储颜色分量值之前，将三个颜色分量按 Alpha 分量进行缩放。如果您打算使用 Alpha 混合（即显示两个重叠的图像，利用两个图像的 Alpha 分量创建一种效果，使它们都半透明，从而在重叠处“混合”），预乘可以节省大量处理时间。否则，不需要预乘。请注意，如果图像以预乘方式存储且 Alpha 值较低，则随后以完全不透明度显示时，颜色可能无法真实呈现。

最后，如果成员名称末尾有一串整数（`555`、`565` 或 `1555`），它表示在可用位数不均分的情况下，红-绿-蓝（或 Alpha-红-绿-蓝）分量的分解方式。

**表 5-2.** *像素格式*

| PixelFormat 成员 | 色深描述 |
| :--- | :--- |
| `Format24bppRgb` | 8 位红色，8 位绿色，8 位蓝色 |
| `Format32bppRgb` | 8 位红色，8 位绿色，8 位蓝色，8 位未使用 |
| `Format48bppRgb` | 16 位红色，16 位绿色，16 位蓝色 |
| `Format32bppArgb` | 8 位红色，8 位绿色，8 位蓝色，8 位 Alpha |
| `Format64bppArgb` | 16 位红色，16 位绿色，16 位蓝色，16 位 Alpha |
| `Format32bppPArgb` | 8 位红色，8 位绿色，8 位蓝色，8 位 Alpha（红色、绿色和蓝色分量已根据 Alpha 分量预乘） |
| `Format64bppPArgb` | 16 位红色，16 位绿色，16 位蓝色，16 位 Alpha（红色、绿色和蓝色分量已根据 Alpha 分量预乘） |
| `Format16bppRgb555` | 32,768 种颜色（5 位红色，5 位绿色，5 位蓝色，1 位未使用） |
| `Format16bppRgb565` | 65,536 种颜色（5 位红色，6 位绿色，5 位蓝色） |
| `Format16bppArgb1555` | 32,768 种颜色（5 位红色，5 位绿色，5 位蓝色，1 位 Alpha） |
| `Format1bppIndexed` | 使用颜色表的两种颜色 |
| `Format4bppIndexed` | 使用颜色表的 16 种颜色 |
| `Format8bppIndexed` | 使用颜色表的 256 种颜色 |
| `Format16bppGrayScale` | 65,536 级灰度 |

### 图像的能力



#### 测试图像能力

若要测试图像是否具有特定能力，可以检测 `PixelFormat` 属性中的 `PixelFormat` 枚举成员：

- `Alpha`：用于判断图像是否包含 Alpha 通道信息。
- `PAlpha`：用于判断图像是否包含 Alpha 通道信息，若包含，则进一步判断颜色分量是否已根据 Alpha 分量进行预乘。
- `Indexed`：用于判断图像是否具有颜色表。某些操作（如使用渐变画笔绘制）不允许在具有颜色表的图像上执行。

要实现这些测试，你需要将图像的像素格式与上述成员之一进行“按位与”运算。如果结果非零，则视为肯定。在以下代码中，我们创建了两个新图像：一个包含 Alpha 分量，另一个不包含。然后对这两个图像进行测试。

```
// 创建两个新的位图图像
Bitmap bmp1 = new Bitmap(100, 100, PixelFormat.Format32bppArgb);
Bitmap bmp2 = new Bitmap(100, 100, PixelFormat.Format24bppRgb);

// 测试 Alpha 通道
bool b1 = ((bmp1.PixelFormat & PixelFormat.Alpha) != 0);
bool b2 = ((bmp2.PixelFormat & PixelFormat.Alpha) != 0);

// 将结果输出到控制台窗口
Console.WriteLine("bmp1 has alpha?: " + b1);
Console.WriteLine("bmp2 has alpha?: " + b2);

// 清理资源
bmp1.Dispose();
bmp2.Dispose();
```

此代码的输出如下：

```
bmp1 has alpha?: True
bmp2 has alpha?: False
```

#### 简便选项

最后，`PixelFormat` 枚举中有一个成员允许你在创建图像时指定不关心像素格式：

- `DontCare`：表示你不关心图像采用何种像素格式。

在本章后面的“克隆图像”部分，我们将在克隆图像时使用此成员。实际上，这意味着你允许 GDI+ 为新克隆的图像选择像素格式。如果你没有特定的存储或图像转换需求，并且希望获得无损未压缩的图像，则可以使用此成员。

### 显示图像

在本章中，你已经看到了一个简单示例：将图像从磁盘加载到内存（使用 `Bitmap` 对象），然后将该图像绘制到绘图图面上。整个示例只有几行代码，因此你可以直观地看到这个简单概念的实际应用。

通过添加额外代码来影响绘图图面上显示的图像的大小、缩放比例、分辨率和插值方式，你可以对图像的显示方式拥有更大的控制权。在本节中，我们将探讨这些问题及其对图像显示的影响。

### 检查大小和分辨率

在本章的第一个示例中，我们只是加载并显示图像，将所有复杂工作都交给了 GDI+。以下是使用的代码：

```
Bitmap bmp = new Bitmap("rama.jpg");
g.DrawImage(bmp, 0, 0);
```

为了在内存中处理图像并将其绘制到绘图图面，GDI+ 需要考虑多个因素：图像的（水平和垂直）大小、图像的分辨率以及绘图图面的分辨率。所有这些都在后台完成。

现在，让我们更主动地关注 GDI+ 在此处所做的工作。位图图像的大小（宽度和高度）可以通过 `Bitmap` 对象的 `Width` 和 `Height` 属性获取。图像基于光栅，这些值以像素为单位给出。

图像还以特定分辨率存储；也就是说，它具有关联的 DPI 值。实际上，图像在水平方向和垂直方向上必须具有特定数量的点。因此，`Bitmap` 类通过 `HorizontalResolution` 和 `VerticalResolution` 属性提供这些值。如果像素是正方形的（通常情况如此），则这两个值相同，我们通常只讨论图像的分辨率。

此外，绘图图面（在我们的示例中为屏幕）也具有分辨率。正如我们在前面章节中讨论的，屏幕的图像分辨率假定为 96 DPI。无论绘图图面是什么，你都可以通过 `Graphics` 类的 `DpiX` 和 `DpiY` 属性获取绘图图面的水平和垂直分辨率。

GDI+ 会根据图像大小、图像分辨率和屏幕分辨率自动计算图像在屏幕上的显示大小。默认行为使用以下公式：

```
显示图像宽度 = 实际图像宽度 × 显示分辨率 / 图像分辨率
显示图像高度 = 实际图像高度 × 显示分辨率 / 图像分辨率
```

这些公式源于以下事实：默认情况下，显示图像大小与实际图像大小的比率等于显示分辨率与图像分辨率的比率。换句话说：

```
显示图像宽度 / 实际图像宽度 = 显示分辨率 / 图像分辨率
显示图像高度 / 实际图像高度 = 显示分辨率 / 图像分辨率
```

为了观察其实际效果，让我们向示例中添加一些代码。加粗的代码会告诉你屏幕分辨率和图像分辨率，以及 `Bitmap` 对象中内存中图像的宽度和高度。然后，我们使用 `Size` 对象计算图像在屏幕上的显示宽度和高度。

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    g.DrawImage(bmp, 0, 0);

    Console.WriteLine("Screen resolution: " + g.DpiX + "DPI");
    Console.WriteLine("Image resolution: " +
        bmp.HorizontalResolution + "DPI");
    Console.WriteLine("Image Width: " + bmp.Width);
    Console.WriteLine("Image Height: " + bmp.Height);
    SizeF s = new SizeF(bmp.Width * (g.DpiX / bmp.HorizontalResolution),
        bmp.Height * (g.DpiY / bmp.VerticalResolution));
    Console.WriteLine("Display size of image: " + s);
}
```

运行此代码时，它将显示图像，并将输出写入控制台窗口：

```
Screen resolution: 96DPI
Image resolution: 300DPI
Image Width: 1000
Image Height: 1100
Display size of image: {Width=320, Height=352}
```

当然，具体输出将取决于你使用的图像的大小和分辨率。此输出告诉我们，名为 Rama 的狗的图像为 300 DPI，尺寸为 1000 × 1100 像素。

此练习的主要目的是说明，默认情况下，GDI+ 使用显示分辨率与屏幕分辨率的比率来精确计算如何在屏幕上显示图像。

#### 控制图像的缩放

如前所述，非计划内的自动缩放会带来性能开销，因此你可能希望避免这种情况。一种替代方案是提前创建位图的缩放副本（无论是在内存中还是在磁盘上），以便随后无需缩放即可绘制。此技术不会改变位图的最终外观；它只是改善了性能表现。如果你的应用程序编写方式导致经常进行非计划内的自动缩放，则重构代码可能会消除性能开销。例如，如果你有一个包含许多缩略图的窗口，并且每个缩略图都通过非计划内的自动缩放绘制，那么当此应用程序的窗口暴露时，你可能会看到明显的性能下降。保留调整大小后的缩略图将解决此问题。



##### 真实场景中的图像缩放

在实际应用中，你可能会遇到这样的情况：一个窗口中需要显示多张尺寸各异的图片，而作为图片来源的图像文件本身也可能大小不一。不过，这并非难题。你可以在显示图像时显式控制缩放比例。`DrawImage` 方法有 16 个重载版本，其中一些重载方法允许你同时指定源矩形和目标矩形。

-   *源矩形* 指向图像本身，它允许你指定要绘制的源图像子区域。如果你指定的矩形尺寸与图像本身相同，`DrawImage` 将绘制整张图像。
-   *目标矩形* 指向绘图表面。如果你指定的目标矩形与源矩形尺寸（以像素为单位）完全相同，`DrawImage` 将完全不对图像进行缩放。如果你指定的目标矩形小于或大于图像尺寸，`DrawImage` 会在绘制图像前执行相应的缩放操作（使源图像适应目标矩形）。如果你未指定目标矩形，GDI+ 会比较图像与绘图表面的分辨率，并自行决定是否对图像进行缩放。

##### 不缩放显示图像

在以下示例中，GDI+ 将图像逐像素绘制到窗体上。我们创建一个与图像尺寸相同的矩形，并将其同时用作源矩形和目标矩形。由于目标矩形的尺寸与图像本身相同，此方法会忽略图像和窗口的分辨率，直接原样绘制图像：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    Rectangle r = new Rectangle(0, 0, bmp.Width, bmp.Height);
    g.DrawImage(bmp, r, r, GraphicsUnit.Pixel);
}
```

![图 66](img/index-133_1.png)

![图 67](img/index-133_2.png)

##### 缩放图像以填充客户区

另一种常见操作是绘制图像，使其填满窗体或自定义控件的客户区域。你可以使用 `DrawImage` 方法的另一个重载来实现：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    Rectangle r = new Rectangle(0, 0, bmp.Width, bmp.Height);
    g.DrawImage(bmp, this.ClientRectangle);
}
```

现在，当你调整窗口大小时，会看到图像随之缩放以填充窗口的客户区域，如图 5-2 所示。

**图 5-2.** *拉伸后的位图*

> **注意：** 本书编写过程中未伤害任何动物。

#### 更改位图的分辨率

你可以通过调用 `Bitmap` 对象的 `SetResolution` 方法来更改位图的分辨率。更改位图分辨率会影响 GDI+ 在绘制时对其进行的缩放操作。为了演示这一点，请按如下方式修改上一个示例中的 `Paint` 事件：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    bmp.SetResolution(600f, 600f);
    g.DrawImage(bmp, 0, 0);
    bmp.SetResolution(1200f, 1200f);
    g.DrawImage(bmp, 180, 0);
}
```

运行此代码后，你将看到如图 5-3 所示的结果。

**图 5-3.** *更改分辨率的效果*

名为 Rama 的狗的原图（`rama.jpg`）分辨率为 300 DPI，图像尺寸为 1000 × 1100 像素。因此，图像在内存中的宽度为 1000/300 = 3.333 英寸，高度为 1100/300 = 3.667 英寸。

我们通过将*内存中图像*的分辨率更改为 600 DPI，然后在绘图表面上显示结果，得到了左侧的图像。分辨率的更改改变了位图在内存中的“物理尺寸”。此时宽度为 1000/600 = 1.667 英寸，高度为 1100/600 = 1.833 英寸。

右侧的图像采用相同方式获得。这次，我们将内存中图像的分辨率更改为 1200 DPI，这使位图在内存中的物理尺寸变为宽度 1000/1200 = 0.833 英寸，高度 1100/1200 = 0.916 英寸。

关键在于，GDI+ 会关注位图的分辨率。如果你没有进行任何显式缩放，GDI+ 将使用位图的分辨率来缩放图像。

## 缩放与插值

如你所见，有时你会显式缩放图像，有时 GDI+ 会因你请求的绘图操作而隐式缩放图像。无论哪种方式，每当图像被调整大小时，GDI+ 都会使用多种算法之一来执行缩放。当 GDI+ 需要将图像放大（即增加像素数量）时，它会使用图像处理算法来确定新像素的颜色。这个过程称为*插值*。

插值是利用两个已知点的值来估计或计算它们之间其他点值的过程。一位人口统计学家如果知道某个城镇在 1960 年和 1965 年的人口数量，就可以利用这些值合理估算该城镇在 1962 年的人口数量。当我们提高图像分辨率时，新图像中的某些像素点与原图像中的像素点相对应，因此我们可以认为已知这些像素点的颜色。但新图像更大，其中包含颜色未知的*新*像素点。因此，GDI+ 会利用附近像素的颜色值，并应用类似的插值技术来确定这些新像素的颜色。

在调整图像大小（尤其是放大图像）时，处理时间和图像质量之间总是存在权衡。能够精确插值新像素值的算法会生成更高质量的图像，但耗时更长。在使用 Windows 窗体并调整少量图像大小时，你可能完全无需担心 CPU 时间的消耗。

然而，当在繁忙的 Web 服务器上使用 GDI+ 动态生成图像时，你就需要考虑处理时间与图像质量之间的权衡。

因此，GDI+ 允许你通过为 `Graphics.InterpolationMode` 属性赋值，以编程方式控制图像缩放质量。此属性接受 `InterpolationMode` 枚举（属于 `System.Drawing.Drawing2D` 命名空间）中的一个值。该枚举包含五个值，分别代表特定的质量级别。按质量升序排列如下：

- `NearestNeighbor`
- `Bilinear`（默认值）
- `HighQualityBilinear`
- `Bicubic`
- `HighQualityBicubic`

此外，你还可以使用 `InterpolationMode` 枚举中的另外三个值：

- `Default`
- `High`
- `Low`

为了演示 `Graphics.InterpolationMode` 属性的实际效果，让我们按如下方式修改之前的示例：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    int width = bmp.Width;
    int height = bmp.Height;

    // 使用最低质量的插值模式调整图像大小
    g.InterpolationMode = InterpolationMode.NearestNeighbor;
    g.DrawImage(
        bmp,
        new Rectangle(10, 10, 120, 120), // 源矩形
        new Rectangle(0, 0, width, height), // 目标矩形
        GraphicsUnit.Pixel);
}
```


```csharp
// 使用最高质量插值模式调整图像大小
g.InterpolationMode = InterpolationMode.HighQualityBicubic;
g.DrawImage(
    bmp,
    new Rectangle(130, 10, 120, 120), // 源矩形
    new Rectangle(0, 0, width, height), // 目标矩形
    GraphicsUnit.Pixel);
```

运行示例时，您应该会看到类似图 5-4 的效果。虽然此图中质量差异可能不太明显，但在您的屏幕上应该能看出右侧图像的质量远高于左侧。

**图 5-4.** *不同质量的图像*

### 操作图像

当您使用 GDI+ 的 `Bitmap` 对象表示内存中存储的位图图像时，可以执行大量操作来操作该位图。例如，您可以裁剪、扭曲、翻转和克隆它。您甚至可以从其中检索缩略图信息。本节将展示所有这些操作的示例。

#### 裁剪图像

裁剪图像是图像处理中的常用工具。简单来说，*裁剪*就是选择图像的一个矩形区域，并修剪（丢弃）该矩形之外的图像部分。裁剪后得到的图像尺寸自然比原图小——其大小与您用于定义裁剪的矩形相同。

以下代码绘制了一个裁剪后的图像：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    Rectangle sr = new Rectangle(80, 60, 400, 400);
    Rectangle dr = new Rectangle(0, 0, 200, 200);
    g.DrawImage(bmp, dr, sr, GraphicsUnit.Pixel);
}
```

源矩形 `sr` 是一个左上角位于 (80, 60)、尺寸为 400 × 400 像素的矩形。该矩形定义了裁剪后我们希望保留的原图部分。如图 5-5 所示，它包含了拉玛的右耳。目标矩形 `dr` 描述了绘制结果在绘图表面上的位置以及我们期望的大小。

**图 5-5.** *裁剪后的图像*

### 扭曲、翻转和旋转图像

`DrawImage` 方法的一个重载允许您传递一个包含三个点的数组作为参数。这三个点在绘制图像时执行以下功能：

- 第一个点指定原始位图左上角点的目标位置。
- 第二个点指定原始位图右上角点的目标位置。
- 第三个点指定原始位图左下角点的目标位置。

您只需为这三个目标点选择合适的值，就可以*缩放*或*扭曲*图像，*水平或垂直翻转*图像，或者*旋转*图像。实际上，如果您愿意，可以基于这三个点的值，通过一次操作同时对图像实现这些操作的任意组合。为简单起见，我们将在示例中逐一处理它们。

##### 扭曲图像

首先，让我们尝试扭曲拉玛狗的图像。以下是实现此功能的代码：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    Point[] destinationPoints = {
        new Point(0, 0), // 原始图像左上角点的目标位置
        new Point(100, 0), // 原始图像右上角点的目标位置
        new Point(50, 100) // 原始图像左下角点的目标位置
    };
    g.DrawImage(bmp, destinationPoints);
}
```

运行后，效果见图 5-6。如您所见，我们设置了图像三个角的目标点，使得 GDI+ 必须将图像扭曲成平行四边形形状。

**图 5-6.** *扭曲后的图像*

##### 翻转图像

现在，让我们修改点数组，以创建水平镜像翻转的效果。为此，我们告诉 GDI+，左上角的目标位置在绘图表面上*低于*左下角的目标位置：

```csharp
Point[] destinationPoints = {
    new Point(0, 100), // 原始图像左上角点的目标位置
    new Point(100, 100), // 原始图像右上角点的目标位置
    new Point(0, 0) // 原始图像左下角点的目标位置
};
g.DrawImage(bmp, destinationPoints);
```

结果我们看到拉玛在水洼中的倒影，如图 5-7 所示。

**图 5-7.** *翻转后的图像*

##### 旋转图像

要将图像向右旋转 90 度，请按如下方式设置数组：

```csharp
Point[] destinationPoints = {
    new Point(100, 0), // 原始图像左上角点的目标位置
    new Point(100, 100), // 原始图像右上角点的目标位置
    new Point(0, 0) // 原始图像左下角点的目标位置
};
g.DrawImage(bmp, destinationPoints);
```

这简单地将源图像的左上角放置在目标图像的右上角，源图像的左下角放置在目标图像的左上角，依此类推。图 5-8 显示了旋转后的图像。

**图 5-8.** *旋转后的图像*

结果类似于使用 `Bitmap.RotateFlip` 方法获得的效果。但是，这里您是在*将图像绘制到绘图表面时*使用 `DrawImage` 方法操作图像，因此它*不会*影响内存中存储的图像。相比之下，`Bitmap.RotateFlip` 方法是对内存中存储的图像本身进行的操作。

#### 克隆图像

抽象类 `Image` 提供了一个 `Clone` 方法，允许您复制现有的 `Image`、`Metafile` 或 `Bitmap` 对象。实际上，`Clone` 方法有多个重载，因此您可以通过多种方式使用它。我们不会在此全部介绍。它们都列在 `http://msdn.microsoft.com/library` 的 GDI+ 文档中。

让我们看一个示例。`Clone` 方法有一个重载，允许您指定一个源矩形，从而指定源图像的部分区域。在这种情况下，`Clone` 方法会生成指定部分的克隆。

以下代码演示了如何克隆现有 `Bitmap` 对象的一部分以创建新的 `Bitmap` 对象：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    Rectangle r = new Rectangle(120, 120, 400, 400);
    Bitmap bmp2 = bmp.Clone(r, System.Drawing.Imaging.PixelFormat.DontCare);
    g.DrawImage(bmp, new Rectangle(0, 0, 200, 200));
    g.DrawImage(bmp2, new Rectangle(210, 0, 200, 200));
    bmp2.Dispose();
}
```

> **注意** 指定源矩形时，需要确保该矩形在源图像的边界内。否则，您将收到 `System.OutOfMemoryException` 异常。

运行此示例时，您会看到两个图像，如图 5-9 所示。左侧图像显示的是原始图像；右侧图像显示的是克隆图像。

**图 5-9.** *克隆后的图像*

#### 获取图像的缩略图

某些图像格式能够包含除图像本身之外的更多信息。图像源可能包含多个图像的信息，特别是缩略图。`Image` 类提供了一个名为 `GetThumbnailImage` 的方法，允许您获取图像的缩略图。如果图像源包含缩略图数据，此方法会获取它。如果没有，则该方法会缩放图像以*创建*一个缩略图。
```


如果源图像包含缩略图，且请求时无需创建该缩略图，你将获得性能上的提升。如果你正在创建一个允许用户通过浏览缩略图来查看的图像目录程序，你可能希望确保缩略图存储在图像中，以消除在切换图像组时不必要的处理。

在演示此方法之前，我需要简要说明该方法期望的参数。以下是 `GetThumbnailImage` 方法的签名：

```
public Image GetThumbnailImage(
    int thumbWidth,
    int thumbHeight,
    Image.GetThumbnailImageAbort callback,
    IntPtr callbackData
);
```

该方法的最后两个参数（`callback` 和 `callbackData`）在 GDI+ 1.0 版本中未被使用。尽管它们未被使用，但并非可选参数，因此你仍需为回调方法声明一个委托，该委托除了返回 `false` 外不做任何操作，并将该委托传递给此方法。

因此，我们首先声明 `ThumbnailCallback` 方法，如下所示：

```
public bool ThumbnailCallback()
{
    return false;
}
```

现在，我们可以在 `Paint` 事件处理程序中编写一个简短的示例：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    Image.GetThumbnailImageAbort thumbnailCallback =
        new Image.GetThumbnailImageAbort(ThumbnailCallback);
    Image tn = bmp.GetThumbnailImage(
        40, 40, thumbnailCallback, IntPtr.Zero);
    g.DrawImage(tn, 0, 0, tn.Width, tn.Height);
    tn.Dispose();
}
```

在这段代码中，我们按如下方式声明委托：

```
Image.GetThumbnailImageAbort thumbnailCallback =
    new Image.GetThumbnailImageAbort(ThumbnailCallback);
```

然后，在调用 `GetThumbnailImage` 方法时使用此委托。获取缩略图后，我们将其绘制出来，如图 5-10 所示。

**图 5-10.** *缩略图*

## 创建并绘制图像

当然，你并不总是需要处理从磁盘加载的图像。有时你可能希望绘制自己的图像。在这种情况下，你需要创建一个全新的空图像对象，然后执行一系列操作，在内存中构建新图像的元素。你甚至可能希望组合图像以创建不同且令人兴奋的效果。在本节中，你将了解 GDI+ 如何让你实现所有这些功能。

#### 创建新位图

当你想创建一个新的位图对象用于绘制时，可以使用 `Bitmap` 类的构造函数之一。虽然有多种选项可用，但我们这里关注三个构造函数：

```
Bitmap bmp = new Bitmap(width, height);
Bitmap bmp = new Bitmap(width, height, pixelFormat);
Bitmap bmp = new Bitmap(width, height, g);
```

在所有这三个构造函数中，`width` 和 `height` 表示新图像的宽度和高度（以像素为单位），且必须为整数。这些构造函数的工作方式如下：

- 如果使用第一个构造函数，你将获得一个新的 `Bitmap` 对象，该对象表示内存中一个 `PixelFormat` 为 `Format32bppARGB` 的位图。
- 如果使用第二个构造函数，你可以指定自己选择的 `PixelFormat`。这里的 `pixelFormat` 是取自 `PixelFormat` 枚举的一个值，我们之前在本章中讨论过该枚举。
- 如果使用第三个构造函数，你将获得一个新的 `Bitmap` 对象，该对象表示内存中一个位图，其分辨率和颜色深度与指定的绘图表面相同（此处 `g` 是表示绘图表面的 `Graphics` 对象）。

创建 `Bitmap` 对象后，你可以获取一个封装了该位图绘图表面的 `Graphics` 类实例。使用此 `Graphics` 对象，你可以在位图中进行绘制。然后，在 `Paint` 事件期间，你可以使用表示*屏幕*绘图表面的 `Graphics` 对象将图像绘制到屏幕上。

为了更清晰，我们可以将所有内容放入 `Paint` 方法处理程序中，如下所示：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Bitmap bmp = new Bitmap(100, 100);
    Graphics gImage = Graphics.FromImage(bmp);
    gImage.FillRectangle(Brushes.Red, 0, 0, bmp.Width, bmp.Height);
    gImage.DrawRectangle(Pens.Black, 10, 10, bmp.Width-20, bmp.Height-20);
    Graphics gScreen = e.Graphics;
    gScreen.FillRectangle(Brushes.White, this.ClientRectangle);
    gScreen.DrawImage(bmp, new Rectangle(10, 10, bmp.Width, bmp.Height));
}
```

特别注意，我们在这里使用了*两个* `Graphics` 类的实例。第一个 `gImage` 表示图像的绘图表面。第二个 `gScreen` 更为熟悉；它表示窗体的绘图表面，即我们图像的最终目的地。图 5-11 显示了结果。

**图 5-11.** *绘制图像*

##### 关于作用域的说明

在前面的示例中，为了简单起见，我们将所有代码都放在了 `Paint` 事件处理程序中。在更实际的应用程序中，通常更合理的做法是赋予 `Bitmap` 对象更大的作用域，因为你可能希望在包含类的多个方法中使用它。你可以在窗体级别创建 `Bitmap` 对象，如下所示：

```
public class Form1 : System.Windows.Forms.Form
{
    private Bitmap bmp;
    ...
}
```

然后，如果你想在加载控件时创建并绘制新图像，可以使用 `Load` 事件处理程序来完成，如下所示：

```
private void Form1_Load(object sender, System.EventArgs e)
{
    bmp = new Bitmap(100, 100);
    Graphics g = Graphics.FromImage(bmp);
    g.FillRectangle(Brushes.Red, 0, 0, bmp.Width, bmp.Height);
    g.DrawRectangle(Pens.Black, 10, 10, bmp.Width-20, bmp.Height-20);
}
```

最后，通过 `Paint` 事件处理程序将生成的位图绘制到绘图表面：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    g.DrawImage(bmp, new Rectangle(10, 10, bmp.Width, bmp.Height));
}
```

##### 绘制到位图对象的优势

在某些情况下，选择创建并绘制到位图，然后将位图绘制到窗体（而不是直接绘制到窗体）会带来许多好处：

- **性能：** 你可能希望提前绘制图像，然后在需要时在 `Paint` 事件中绘制该图像。这意味着你只需绘制一次图形，而不是每次收到 `Paint` 事件时都进行绘制。如果绘制过程耗时较长，这将带来明显的性能提升。
- **动态图像生成：** 有时你希望在网页中包含动态生成的图形。为此，你可以在 Web 服务器上绘制图像，然后在网页中包含对动态生成图像的引用。
- **复杂三维图形准备：** 如果你的图形包含多个图层，需要先绘制背景，然后是中间层，最后是前景，那么在屏幕外绘制图像可以让你在渲染到屏幕之前完全准备好图像。这可以防止在屏幕上逐层绘制时出现难看的闪烁效果。此外，某些图像处理（如模糊和锐化）只能通过在渲染前直接操作图像来实现。当你提前绘制图像时，这些功能就可以使用了。

## 双缓冲

如果你需要创建并呈现复杂的分层图形，那么你一定需要关注代码的性能。为了更高效地创建此类图形，你可以使用一种称为*双缓冲*的技术。



##### Windows 窗体中的双缓冲与 Alpha 混合

##### 理解双缓冲

简而言之，双缓冲就是先绘制到一张图像上，然后将绘制完成的图像绘制到窗体上。实际上，你是将图像绘制表面用作离屏缓冲区，这样就能在将图像绘制到屏幕之前，完全准备好图像。

当绘制的图形涉及在同一绘制位置的多个不同元素相互*层叠*以构建三维效果时，双缓冲尤其有用。问题在于，在单个图像中创建此类效果往往需要大量的处理时间。双缓冲允许你提前准备好图形，然后通过一次操作将其绘制到屏幕上。这将为用户带来更流畅的视觉体验。

例如，考虑需要绘制一张包含许多元素的复杂地图的情况：乡村和城市背景、高速公路、河流、符号、道路名称和区域名称。

你希望避免将每个元素单独绘制到单个图像上的工作，因为要精确调整每个元素的相对层次需要付出大量额外努力，而且对处理器来说也是繁重的工作。在较慢的处理器上，你可能会看到这些图形操作一个接一个地单独执行。这可能会导致闪烁效果，因为用户在绘制背景之后、绘制前景之前，会看到图形极短时间的显示。解决方案是使用双缓冲来分层构建图像。你先绘制背景；然后在背景之上用不同颜色添加地理区域；接着在地理区域之上绘制河流、城市、高速公路、铁路轨道和其他元素。最后，你可能需要为其中许多点添加文本标签。当所有元素就位后，你一次性将整个图像绘制到屏幕上。

##### 在 Windows 窗体中启用双缓冲

Windows 窗体和 GDI+ 无缝支持双缓冲。你可以设置三个标志，然后 GDI+ 将为你处理双缓冲的所有细节。要启用双缓冲，你需要使用 `Form` 类的 `SetStyle` 方法。将以下代码放置在窗体的构造函数或窗体的 `Load` 事件中，即可启用双缓冲：

```
SetStyle(ControlStyles.DoubleBuffer, true);
SetStyle(ControlStyles.AllPaintingInWmPaint, true);
SetStyle(ControlStyles.UserPaint, true);
```

`ControlStyles` 枚举成员的定义如下：

- `DoubleBuffer`：指示所有绘制操作都在缓冲区（图像）中执行，并且绘制操作完成后，将结果绘制到屏幕。
- `AllPaintingInWmPaint`：指示不应在单独的绘制操作中绘制窗口背景。仅当将 `UserPaint` 设置为 `true` 时，才应设置此样式。
- `UserPaint`：指示控件（而非 Windows 窗体框架）应自行绘制。

当控件绘制其整个表面时，将 `AllPaintingInWmPaint` 和 `UserPaint` 设置为 `true`。.NET Framework 不会绘制控件的任何部分，包括控件的背景。

设置这些样式后，当 GDI+ 引发 `Paint` 事件时，它不会将绘制表面设置为窗口。相反，它会在内存中创建一个图像和一个 `Graphics` 对象，该对象允许你将该图像用作绘制表面。然后，它将那个 `Graphics` 对象作为参数的一部分传递给 `Paint` 事件。这一切都在幕后进行。你的绘制代码无需知道它是在绘制到图像而不是直接绘制到屏幕。

在 `Paint` 事件返回后，.NET Framework 会将准备好的图像绘制到窗体或窗口。

在当今快速处理器和 3D 图形加速器的世界中，很难想出一个能展示双缓冲优势的人为示例。毕竟，如果 CPU 和图形加速器能够运行《毁灭战士 III》，你需要向它们抛出大量图形操作，它们才会稍有反应！因此，我选择不包含双缓冲示例。不过，上一节中的示例演示了双缓冲的*原理*：我们在屏幕外的一个 `Bitmap` 对象中准备了红色矩形，并且仅在完全完成后才将其显示到屏幕上。

## 处理图像中的 Alpha

如第 2 章所述，你可以使用 alpha 分量来控制颜色的透明度级别。你了解了如何创建由 alpha、红色、绿色和蓝色分量组成的自定义 `Color` 对象（因此具有颜色和透明度级别），然后将该 `Color` 分配给画笔或钢笔。然后，你可以使用它来绘制具有半透明效果的线条、弧线、矩形、文本等。

无论绘制表面是窗体还是内存中的图像，这些功能的工作方式都大致相同。你将元素绘制到绘制表面，因此绘制表面的各个像素被分配了颜色和透明度级别。此外，你可以在图像中使用 alpha 来实现进一步的特殊效果。例如，你可以使整个图像半透明，并且当你在现有图像中绘制新元素时，可以半透明地绘制，从而使你的绘制操作与图像的现有内容混合。

当你使用半透明颜色（包含 alpha 信息的颜色）绘制到已包含 alpha 信息的图像时，你需要考虑 GDI+ 如何计算结果图像中各个像素的颜色和 alpha。对于每个受影响的像素，GDI+ 需要将现有颜色和 alpha 与你的绘制颜色的颜色和 alpha 相结合，以产生具有你所需效果的结果颜色和 alpha。

GDI+ 将通过以下两种方式之一计算受影响像素的新颜色：

- 绘制颜色和 alpha 可能与现有颜色和 alpha *混合*，从而产生依赖于两者颜色和 alpha 的结果。
- 绘制颜色和 alpha 可能简单地*覆盖*像素中的现有颜色和 alpha。

你可以通过 `Graphics` 类的 `CompositingMode` 属性来控制绘制操作是与图像*混合*还是将其 alpha 信息*覆盖*到图像上。此属性有两个可能的值，它们属于 `CompositingMode` 枚举（属于 `System.Drawing.Drawing2D` 命名空间）：

- `SourceOver`：绘制操作与图像的现有像素混合。混合由所绘制颜色的 alpha 分量决定。这是默认行为。
- `SourceCopy`：绘制颜色和 alpha 覆盖图像中的现有位。

我们可以构建一个小示例来直观地演示这一点。首先，让我们在窗口中绘制一些垂直条：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics gForm = e.Graphics;
    gForm.FillRectangle(Brushes.White, this.ClientRectangle);
    for (int i = 1; i <= 7; ++i)
    {
        Rectangle r = new Rectangle(i*40-15, 0, 15,
            this.ClientRectangle.Height);
        gForm.FillRectangle(Brushes.Orange, r);
    }
}
```

当你运行此示例而不绘制任何带有 alpha 的图像时，这些条会绘制到窗口中，如图 5-12 所示。

![图 77](img/index-147_1.png)

**图 5-12.** *窗口中绘制的条*

现在，我们将在内存中创建一个位图，并将其绘制在垂直条之上。为此，我们将按如下方式修改 `Paint` 事件：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics gForm = e.Graphics;
```

```csharp
gForm.FillRectangle(Brushes.White, this.ClientRectangle);
for (int i = 1; i <= 7; ++i)
{
    Rectangle r = new Rectangle(i * 40 - 15, 0, 15, this.ClientRectangle.Height);
    gForm.FillRectangle(Brushes.Orange, r);
}

// 在内存中创建一个位图图像并设置其 CompositingMode
Bitmap bmp = new Bitmap(260, 260, System.Drawing.Imaging.PixelFormat.Format32bppArgb);
Graphics gBmp = Graphics.FromImage(bmp);
gBmp.CompositingMode = System.Drawing.Drawing2D.CompositingMode.SourceCopy;

// 创建一个带有 alpha 分量的红色
// 然后在内存中的位图上绘制一个红色圆形
Color red = Color.FromArgb(0x60, 0xff, 0, 0);
Brush redBrush = new SolidBrush(red);
gBmp.FillEllipse(redBrush, 70, 70, 160, 160);

// 创建一个带有 alpha 分量的绿色
// 然后在内存中的位图上绘制一个绿色矩形
Color green = Color.FromArgb(0x40, 0, 0xff, 0);
Brush greenBrush = new SolidBrush(green);
gBmp.FillRectangle(greenBrush, 10, 10, 140, 140);

// 现在将位图绘制到我们的窗口上
gForm.DrawImage(bmp, 20, 20, bmp.Width, bmp.Height);

// 释放所有占用资源的对象
bmp.Dispose();
gBmp.Dispose();
redBrush.Dispose();
greenBrush.Dispose();
```

请注意以下关于此示例的要点：

- 这里有两个 `Graphics` 对象：`gForm` 代表窗体绘图表面，`gBmp` 代表内存中的位图。
- 我们将位图的 `CompositingMode` 属性设置为 `SourceCopy`，因此我们应预期绿色方块（后绘制）会*覆盖*位图内的红色圆形。
- 我们没有为窗体绘图表面 `gForm` 的 `CompositingMode` 属性指定值。因此，它将采用默认值 `SourceOver`，并且我们应预期当我们将位图图像绘制到橙色条上时，圆形和方块会与条*混合*。

为了验证我们的预期，让我们运行该示例。结果如图 5-13 所示。正如预期，在像素重叠处，方块*覆盖*了圆形，而方块和圆形的组合与条*混合*在一起。

**图 5-13.** *Alpha 混合的实际效果*

##### 获取和设置像素

在前面的章节中，我们讨论了控制绘图表面上单个像素的颜色和 Alpha 值的重要性。例如，在创建 3D 效果时，仅仅一个像素的位置错误就可能破坏效果。

在 GDI+ 中，`Bitmap` 类提供了检索和设置单个像素颜色（包括 Alpha 值）的方法。以下示例通过创建一个小图像、在图像中绘制，然后打印出图像中每个像素的颜色值来演示该技术：

```csharp
private void Form1_Paint(object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics gForm = e.Graphics;
    gForm.FillRectangle(Brushes.White, this.ClientRectangle);

    // 在内存中创建一个位图
    Bitmap bmp = new Bitmap(6, 6);
    Graphics gBmp = Graphics.FromImage(bmp);

    // 给位图设置白色背景
    gBmp.FillRectangle(Brushes.White, 0, 0, bmp.Width, bmp.Height);

    // 在位图中绘制一条红色对角线
    gBmp.DrawLine(Pens.Red, 0, 0, 5, 5);

    // 现在将位图绘制到我们的窗口上
    gForm.DrawImage(bmp, 20, 20, bmp.Width, bmp.Height);

    // 最后，将像素信息写入控制台窗口
    for (int y = 0; y < bmp.Height; ++y)
    {
        for (int x = 0; x < bmp.Width; ++x)
        {
            Color c = bmp.GetPixel(x, y);
            Console.Write("{0,2:x}{1,2:x}{2,2:x}{3,2:x} ", c.A, c.R, c.G, c.G);
        }
        Console.WriteLine();
    }

    bmp.Dispose();
}
```

当高度放大时，图像看起来像图 5-14。

**图 5-14.** *一条对角线*

控制台的输出如下：

```
ffff 0 0 ffffffff ffffffff ffffffff ffffffff ffffffff ffffffff ffff 0 0 ffffffff ffffffff ffffffff ffffffff ffffffff ffffffff ffff 0 0 ffffffff ffffffff ffffffff ffffffff ffffffff ffffffff ffff 0 0 ffffffff ffffffff ffffffff ffffffff ffffffff ffffffff ffff 0 0 ffffffff ffffffff ffffffff ffffffff ffffffff ffffffff ffff 0 0
```

此输出由图像中 36 个像素中每个像素的 Alpha-红-绿-蓝十六进制值组成。这些值由 `Bitmap` 对象的 `GetPixel` 方法返回。您可以看到大多数像素是纯白色——它们的值为 `ffffffff`（alpha=255, R=255, G=255, B=255）。对角线上的像素则不同——它们的值为 `ffff 0 0`（alpha=255, R=255, G=0, B=0），这些像素是红色的。您可以看到图 5-14 中的位图与十六进制输出之间的直接关系。

现在尝试添加以下行，将其中一些像素的值更改为绿色：

```csharp
// 创建一个绿色并使用它来更改一些像素
Color green = Color.FromArgb(0x40, 0, 0xff, 0);
for (int x = 0; x < bmp.Height; ++x)
{
    bmp.SetPixel(x, x, green);
}
```

**用于数字图像处理的像素控制**

在执行某些类型的数字图像处理时，像素控制也很有用。例如，考虑我最近承担的一个项目，我需要去除非常老旧黑白照片中的颗粒感，同时避免过度模糊图像。我使用了以下技术：

1. 使用非常高分辨率的扫描仪扫描底片，分辨率足够高，以便在高度放大查看图像时能看到底片的单个颗粒。
2. 应用一种算法来定位底片每个摄影颗粒的位置和大小。
3. 在定位相邻颗粒后，计算颗粒之间边界的几何描述。
4. 对包含一个摄影颗粒的几何形状内的像素亮度进行平均。

在此过程的后期阶段，对单个像素的控制是一个重要因素。

#### 通过应用颜色变换创建半透明图像

GDI+ 支持应用*颜色变换*（包括颜色的 Alpha 分量）的功能。颜色变换允许您创建一些令人印象深刻的效果。例如，您可能希望使图像所有颜色的红色分量更亮，或者使图像中凡是出现蓝色的地方都变得透明。

> **注意：** 使图像中凡是出现蓝色的地方都变得透明，类似于电视天气预报员多年来一直使用的技术。我们看到他们在地图上挥手，显示高压、低压等位置，但实际上他们正站在电视演播室的蓝色墙壁前，而视觉效果将他们的图像叠加到计算机生成的天气图上。事实上，如今许多看似精心制作的电视新闻演播室实际上只存在于虚拟世界中。新闻主播坐在蓝色房间的桌子旁，设计师使用软件来营造一个装饰精美、忙碌的新闻编辑室的错觉，其中有电脑显示器，背景中还有人在工作。该软件甚至可以模拟电视摄像机的光学景深，使背景中的物品和人具有适当的模糊程度。这使得重新装饰新闻编辑室变得非常容易！

构建自定义控件通常不涉及颜色变换。然而，一个有用的操作是使图像半透明。要实现此效果，您可以使用 `ImageAttributes` 类，它允许您修改 GDI+ 的功能，并更改在渲染过程中操作图像颜色的方式。


您也在此处使用了`ColorMatrix`类。该类利用*矩阵代数*来帮助实现所需效果。GDI+将位图中每个像素的颜色表示为一个包含四个元素（alpha、红色、绿色、蓝色）的颜色向量，并且我们可以使用一个 4×4 的数字矩阵对图像应用*线性变换*（例如颜色旋转和颜色缩放）。

然而，4×4 矩阵无法提供应用颜色平移的功能。如果我们添加一个“虚拟”的第五列和第五行，就可以在进行线性变换后使用第五列进行平移。

最简单的颜色矩阵是*单位矩阵*。如果通过应用单位矩阵执行变换，得到的结果与原始图像相同。换句话说，单位矩阵不会改变任何内容。出于此处不深入探讨的数学原因，单位矩阵始终是一个方阵，其主对角线上的元素为 1，其余元素为 0，如图 5-15 所示。尝试颜色变换时，一个好的方法是从单位矩阵开始，然后进行微调，直到获得所需的变换。

**图 5-15.** *单位矩阵*

执行变换以设置整个图像的 alpha 分量很简单。如果保持所有其他条目不变，可以更改矩阵中位置`[4][4]`的条目来缩放颜色的 alpha 分量。矩阵中的每个条目都是一个单精度浮点值，因此要将 alpha 分量设置为 60%，请使用图 5-16 所示的矩阵。

**图 5-16.** *Alpha 缩放矩阵*

让我们看一个使用此技术的示例。`ColorMatrix`和`ImageAttributes`类位于`System.Drawing.Imaging`命名空间中，因此请包含相应的`using`语句。

我们将在绘图表面上绘制一组灰色的垂直线，使用的代码类似于本章前面看到的代码：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("rama.jpg");
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    // Draw a set of gray vertical bars on the form
    for (int i = 1; i <= 7; ++i)
    {
        Rectangle r = new Rectangle(i * 40 - 15, 0, 15,
            this.ClientRectangle.Height);
        g.FillRectangle(Brushes.Gray, r);
    }
```

接下来，我们将定义颜色矩阵。它就是图 5-16 中所示的矩阵，该矩阵仅将 alpha 级别更改为 60%：

```csharp
    // Create a color matrix
    // The value 0.6 in row 4, column 4 specifies the alpha value
    float[][] matrixItems = {
        new float[] {1, 0, 0, 0, 0},
        new float[] {0, 1, 0, 0, 0},
        new float[] {0, 0, 1, 0, 0},
        new float[] {0, 0, 0, 0.6f, 0},
        new float[] {0, 0, 0, 0, 1}};
    ColorMatrix colorMatrix = new ColorMatrix(matrixItems);
```

现在我们将使用一个`ImageAttributes`对象。我们将颜色矩阵作为`ImageAttributes`对象的属性进行赋值：

```csharp
    // Create an ImageAttributes object and set its color matrix
    ImageAttributes imageAtt = new ImageAttributes();
    imageAtt.SetColorMatrix(
        colorMatrix,
        ColorMatrixFlag.Default,
        ColorAdjustType.Bitmap);
```

最后，我们使用`ImageAttributes`对象绘制小狗 Rama 的图像：

```csharp
    // Now draw the semitransparent bitmap image.
    g.DrawImage(
        bmp,
        this.ClientRectangle, // destination rectangle
        0.0f, // source rectangle x
        0.0f, // source rectangle y
        bmp.Width, // source rectangle width
        bmp.Height, // source rectangle height
        GraphicsUnit.Pixel,
        imageAtt);
    imageAtt.Dispose();
}
```

在此示例中，背景中的灰色条有助于显示图像的透明度。运行该示例时，显示效果将如图 5-17 所示。

**图 5-17.** *半透明图像*

通常，在将图像绘制到绘图表面时会进行此缩放。但是，通过创建一个新的位图，并在进行颜色或 alpha 缩放时将源位图绘制到新位图中，您也可以使用此功能来转换图像，而无需将其绘制到窗口或打印机。

**播放动画**

我们已经讨论了在自定义控件中显示静态图像。GDI+还提供了一种技术，允许您在自定义控件中显示*动画图像*。除了（有争议的）拥有动态图像的好处之外，这也有实际用途。例如，如果您的自定义控件需要执行一些需要相当长时间的操作，您可以显示一个简单的动画，让用户知道操作正在正常进行。

在此示例中，我们使用一个动画 GIF 来演示此工具。这只是一个 GIF 文件，其中包含多个以预定义格式排列的图像，这些图像会依次显示，从而产生动画效果。每个图像对应动画的一帧。许多免费软件、共享软件和商业工具都允许您创建包含动画的 GIF 文件。`ImageAttribute`类包含播放 GIF 文件动画的功能。

> **注意** 要使此示例正常工作，您加载的文件必须是 GIF 动画。本书可下载代码（可从 Apress 网站 www.apress.com 的“下载”部分获取）中提供了一个名为`arrow.gif`的 GIF 动画。如果您在调试模式下运行，请将`arrow.gif`放置在应用程序目录的`/bin/debug`子目录中。

此示例比本章中的其他示例稍微复杂一些。首先，我们需要创建一个窗体级别的变量来表示我们的动画：

```csharp
public class Form1 : System.Windows.Forms.Form
{
    private Bitmap bmp;
    ...
```

接下来，我们需要向窗体添加一个`Load`事件处理程序。按如下方式修改它：

```csharp
private void Form1_Load(object sender, System.EventArgs e)
{
    bmp = new Bitmap("arrow.gif");
    ImageAnimator.Animate(bmp, new EventHandler(this.OnFrameChanged));
}
```

请注意，如果您手动执行此操作，则需要将以下行添加到`InitializeComponent`中：

```csharp
private void InitializeComponent()
{
    ...
    this.Load += new System.EventHandler(this.Form1_Load);
}
```

接下来，我们需要一个`Paint`事件处理程序：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    //Get the next frame ready for rendering
    ImageAnimator.UpdateFrames();
    //Draw the next frame in the animation
    e.Graphics.DrawImage(this.bmp, new Point(0, 0));
}
```

最后，添加此私有成员方法，该方法在`Paint`事件处理程序中使用：

```csharp
private void OnFrameChanged(object o, EventArgs e)
{
    // Invalidate the window to force a call to the Paint event handler.
    // If we had more items in the window than just the animation, we could
    // invalidate just the area occupied by the animation.
    this.Invalidate();
}
```

运行该示例时，动画将播放，如图 5-18 所示。

**图 5-18.** *播放动画*

**将 BMP 转换为 JPEG**

某些文件格式比其他格式更适合特定用途。例如，JPEG 格式是压缩照片时的好选择。GIF 格式适用于具有均匀颜色矩形区域的计算机生成图像。BMP 格式被一些旧版软件程序使用，并且可能用于兼容性目的。如果您有一个包含照片的 BMP 文件，其占用空间（消耗的磁盘空间）将比存储为 JPEG 的同一照片大得多。因此，您可能希望将 BMP 文件转换为 JPEG 格式。

GDI+允许您以编程方式执行此类文件转换。如果您想进行简单的 BMP 到 JPEG 文件转换，可以按如下方式操作：

```csharp
Bitmap bmp = new Bitmap("GrapeBunch.bmp");
```



`bmp.Save("GrapeBunch.jpg", System.Drawing.Imaging.ImageFormat.Jpeg);` 这段代码假设生成的 JPEG 文件使用默认的压缩级别和图像质量。通过添加少量代码，您可以在应用程序中控制这些因素。这需要一些额外的工作。在开始之前，您需要能够获取目标图像类型的图像编码器/解码器信息。为此，您可以创建一个实用方法 `GetEncoderInfo` 来获取编码器：

```csharp
private static ImageCodecInfo GetEncoderInfo(String mimeType)
{
    int j;
    ImageCodecInfo[] encoders;
    encoders = ImageCodecInfo.GetImageEncoders();
    for(j = 0; j < encoders.Length; ++j)
        if(encoders[j].MimeType == mimeType)
            return encoders[j];
    return null;
}
```

该方法使用了 `GetImageEncoders` 方法（本章前面已介绍过）来获取所有编码器的列表，然后遍历该列表以查找匹配的编码器。

有了这些信息，您就可以开始转换过程了。您需要为 `System.Drawing.Imaging` 命名空间添加 `using` 语句：

```csharp
using System.Drawing.Imaging;
```

使用实用方法 `GetEncoderInfo` 获取正确的编码器并将其赋值给变量 `ici`。然后声明一个类型为 `Encoder` 的变量 `enc`，并将其设置为 `Encoder.Quality`。

同时声明一个类型为 `EncoderParameter` 的变量 `ep`，并使用所需的压缩级别对其进行初始化：

```csharp
ImageCodecInfo ici;
Encoder enc;
EncoderParameter ep;
EncoderParameters epa;

// 初始化必要的对象
ici = GetEncoderInfo("image/jpeg");
enc = Encoder.Quality;
epa = new EncoderParameters(1);
```

在执行 `Save` 操作时，您需要传递一个 `EncoderParameter` 对象数组。因此，声明一个长度为 1 的数组，并将数组的第一个元素初始化为您已初始化的 `EncoderParameter` 对象：

```csharp
// 设置压缩级别
ep = new EncoderParameter(enc, 25L);
epa.Param[0] = ep;
```

`EncoderParameter` 构造函数的第二个参数表示质量级别。该参数必须是一个介于 0 到 100 之间的值。压缩级别随着质量级别的降低而增加。此示例指定了 25% 的质量级别。

最后，您可以加载 BMP 文件并调用 `Bitmap.Save` 方法，将 `ImageCodecInfo` 和 `EncoderParameter` 对象数组作为参数传递：

```csharp
// 从 BMP 文件创建 Bitmap 对象
Bitmap bmp = new Bitmap("GrapeBunch.bmp");

// 转换为 JPEG 并保存
bmp.Save("GrapeBunch.jpg", ici, epa);
```

这段代码提供了一个示例，展示了在 GDI+ 中执行需要编解码器和编码器参数的高级操作时所需完成的工作。某些操作可能需要多个编码器参数。在这种情况下，您可以构造 `EncoderParameters` 并传入所需的编码器参数数量，然后相应地设置 `Param` 属性。

### 总结

无论您是在编写一个以图像为核心的应用程序，还是仅仅在构建一个希望通过少量图像来增强效果的简单应用程序，GDI+ 都能让您控制应用程序中图像的使用。在处理图像时，您通常需要完成以下四件事之一：加载或创建图像、显示或渲染图像、操作图像、或保存图像。在本章中，您了解了 GDI+ 的 `Image` 类及其派生类 `Bitmap` 和 `Metafile` 如何为您提供这些功能。

您了解到 GDI+ 支持多种不同的图像格式。我们探讨了这些格式如何存储信息（特别是与颜色深度、压缩格式和像素格式相关的内容）。您有多种不同的格式可供选择，您的选择会影响存储或显示图像的质量。

我们重点介绍了 `Bitmap` 类，它用于在内存中表示基于光栅的图像，因此具有特别的相关性。您了解了如何使用 `Bitmap` 类构造函数从磁盘上的文件（例如 BMP、JPEG、GIF 或 PNG 文件）加载图像，从而创建一个表示内存中图像副本的 `Bitmap` 对象。您还了解了如何使用其他 `Bitmap` 类构造函数在内存中创建一个全新的空白图像，就像一块空白画布，您可以在其上执行绘图操作并导入其他图像的部分内容。

要在绘图表面上显示图像，您可以使用 `Graphics.DrawImage` 方法。如您所见，在决定图像在绘图表面上显示的大小时，考虑检查图像的大小和分辨率以及绘图表面的分辨率是值得的。您也可以通过声明一个明确的矩形（或客户区矩形）来覆盖所有这些设置，以便在其中绘制图像。您了解了如何缩放图像、更改其大小或更改其分辨率。所有这些因素都会影响显示图像的质量。

本章仅介绍了您可能希望操作图像的众多不同方式中的几种：裁剪、倾斜、反射、旋转或克隆。您还了解了如何从图像中获取缩略图信息。

接下来，您了解了如何使用一种称为双缓冲的技术来提高性能，特别是在运行时绘制复杂图像的情况下。双缓冲利用分层效果来减少需要完成的工作量，并使整个绘图任务更易于管理（通过将图像分解为相关的元素组），从而也改善了渲染效果（尤其是在性能较低的机器上）。我们还在此重新讨论了 Alpha 混合的主题，特别是它与将一幅图像叠加到另一幅图像上的关系。

您还学习了一些其他有用的技术。您使用了 `Graphics` 对象的 `Draw` 方法来控制图像中单个像素的颜色和 Alpha 值，并了解了一种处理动画图像（例如动画 GIF）的便捷技术。您使用了 `Bitmap.Save` 方法将文件保存为指定的图像格式（并在此过程中了解了它如何允许您将图像从一种格式转换为另一种格式）。您还了解了如何通过使用 `ImageCodecInfo` 类来检查系统上是否存在相应的编解码器，从而确认对某些图像格式的支持。

我们已经涵盖了在创建自定义控件时可能需要的大部分与图像相关的功能。在下一章中，我们将把注意力转向图形路径和区域的主题。

# 第 6 章 图形路径和区域

在本书前面的章节中，您学习了如何使用画笔和画刷（结合 `Graphics` 类的 `Draw...` 和 `Fill...` 方法）在页面上创建抽象的规则形状。在示例中，我们绘制并填充了线条、矩形、规则曲线和椭圆。在本章中，我们将介绍两个类，它们将这种类型的绘图向前推进了重要一步：`GraphicsPath` 和 `Region`。这些类使您能够处理更不规则的形状，并将形状集组合在一起以实现更高效的处理。

例如，`GraphicsPath` 类对于创建计算机辅助设计（CAD）应用程序非常有用。如果您正在编写一个用于创建建筑物电气蓝图的应用程序，您可能有一些特定类型的项目需要重复放置在绘图中，例如电灯开关、灯具、开关设备或取芯钻。每个项目都可以用一个小的绘图来表示。通过将每个小绘图封装在一个 `GraphicsPath` 对象中，您随后可以通过一次对 GDI+ 的调用来在任何位置绘制每一个项目。



### GraphicsPath 与 Region 类概述

最近，我需要实现一个自定义控件，其中实际使用了 `Region` 类。在这个自定义控件中，我需要允许用户编辑文本。为此，我发现有必要编写自己的编辑控件来处理文本编辑。该编辑控件的行为与其他 Windows 编辑控件相同，允许用户选择文本，并执行删除、剪切、粘贴或替换操作。实现选中文本的最佳方法是：设置一个裁剪区域，排除包含选中文本的矩形，然后绘制正常文本（默认情况下为白底黑字）。

接着设置另一个裁剪区域，与包含选中文本的矩形相交，然后以黑底白字绘制文本。使用这些更精细的裁剪区域，可以轻松地在编辑控件中绘制选中文本。

本章将介绍 `GraphicsPath` 和 `Region` 对象的基本特性。具体来说，我们将重点讨论如何使用这些类来组合轮廓和形状，并对它们执行一些简单操作。在下一章中，你将看到这些类如何应用于裁剪、失效以及创建自定义渐变画刷等操作。

`GraphicsPath` 和 `Region` 是两个极大地增强了 GDI+ 作为图形编程接口能力的类。它们共同允许你构建更高层次的抽象，从而创建更简单、更清晰的代码。这两个类密切相关，但在用途和能力上却截然不同。

`GraphicsPath` 类表示一组子路径，即*图形*。每个图形是一条连接的路径，由一系列直线段、曲线段和几何图形组成。这些线段和几何图形可以用本书迄今为止介绍的任何标准方式描述：例如弧线、贝塞尔曲线、椭圆、矩形等。要创建一个图形，你只需按正确顺序列出该图形的组成部分。`GraphicsPath` 类会将这些组成部分的轮廓按指定顺序连接起来，计算出最终的轮廓图形。（你将在下一节中看到一些示例。）`GraphicsPath` 本身是由有序图形集组成的路径。由于图形集是有序的，并且每个图形由有序的直线和曲线集组成，因此 `GraphicsPath` 是一条有起点和终点的路径。`GraphicsPath` 对象中的图形不需要相互连接。这意味着这些图形在绘图表面上不必首尾相接。事实上，它们通常*不是*首尾相接的，因此 `GraphicsPath` 对象描述的路径是不连续的。要沿着这样的路径从一端走到另一端，你需要从一个图形的末端“跳跃”到下一个图形的起点。

`Region` 类与 `GraphicsPath` 类类似，但它涉及的是区域，而非路径。因此，你可以使用 `Region` 对象来表示一个形状或一组形状。一个区域可以由几何形状（如矩形和椭圆）组成，也可以由自定义形状组成，这些形状的轮廓由你指定的任意直线和曲线构成。与 `GraphicsPath` 一样，构成 `Region` 的形状不一定需要连接。（你将在本章后面的“使用 Region 类”一节中看到一些示例。）一旦创建并定义了 `GraphicsPath` 对象，你就可以使用 `Pen` 对象将其绘制到绘图表面上。这只会将 `GraphicsPath` 的轮廓绘制到绘图表面上。构建 `Region` 对象后，你可以使用 `Brush` 对象填充该区域。在这两种情况下，你都可以使用 `GraphicsPath` 和 `Region` 类来组合复杂的路径和形状，但将完成的路径或形状渲染到屏幕的任务*只需一次方法调用*即可完成。这使得渲染过程更加整洁，也允许你更高效地组织代码。

让我们开始看一些实际的 `GraphicsPath` 和 `Region` 示例，以便更好地理解它们的工作原理。

### 使用 GraphicsPath 类

`GraphicsPath` 类封装了一系列连接的直线和曲线。你可能还记得，我们在第 3 章中使用过 `GraphicsPath` 对象来演示 `PathGradientBrush` 产生的效果。

本质上，当你想要描述一个轮廓时，就会使用 `GraphicsPath` 对象。一旦描述了轮廓，你就可以用它做很多事情：使用画笔绘制它，使用画刷填充其内部，或者用它来创建裁剪区域。你将在本章和下一章中看到所有这些应用。但首先，让我们从一些更简单的示例开始，介绍基础知识。

#### 组合 GraphicsPath

在对 `GraphicsPath` 路径执行任何操作之前，你需要先组合它。实例化一个新的 `GraphicsPath` 对象后，你需要逐段、逐图形地组合 `GraphicsPath` 路径。指定线段和图形的顺序定义了路径的顺序和方向，从而也定义了路径的起点和终点。让我们看一个创建并绘制 `GraphicsPath` 对象的示例。

> **注意** 如果你正在尝试这些示例，请记住 `GraphicsPath` 类是 `System.Drawing.Drawing2D` 命名空间的一部分，因此你需要一个 `using` 指令来包含它。

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 创建一个新的 GraphicsPath 对象
    GraphicsPath gp = new GraphicsPath();

    // 创建一个图形
    gp.AddLine(10, 10, 10, 50);
    gp.AddBezier(10, 50, 10, 55, 25, 70, 30, 70);
    gp.AddLine(30, 70, 60, 70);
    gp.AddBezier(60, 70, 85, 70, 90, 55, 90, 50);
    gp.AddLine(90, 50, 90, 30);
    gp.AddLine(90, 30, 120, 10);
    gp.AddLine(120, 10, 150, 10);
    gp.AddLine(150, 10, 170, 30);
    gp.AddLine(170, 30, 170, 70);

    // 创建另一个图形
    gp.StartFigure();
    gp.AddLine(60, 110, 40, 160);
    gp.AddLine(40, 160, 60, 180);
    gp.AddLine(60, 180, 140, 150);
    gp.AddLine(140, 150, 120, 110);

    // 绘制路径
    g.DrawPath(Pens.Black, gp);

    // 清理资源
    gp.Dispose();
}
```

如图 6-1 所示，我们创建了一个包含两个图形的路径。我们通过使用 `AddLine` 和 `AddBezier` 方法向 `GraphicsPath` 对象添加一系列直线段和贝塞尔曲线段来组合第一个图形。它从点 (10, 10) 到 (10, 50) 的线段开始，然后是一条贝塞尔曲线延伸到 (30, 70)，接着是另一条线段、另一条贝塞尔曲线，然后是五条线段，最后结束于点 (170, 70)。

![图片 82](img/index-161_1.png)

**图 6-1.** *一个 GraphicsPath 路径*



当你调用 `StartFigure` 方法时，你就开始了第二个图形。根据定义，这意味着你已经完成了第一个图形的绘制。如你所见，第二个图形由四条线组成，起点为 `(60, 110)`，终点为 `(120, 110)`。

整个路径从点 `(10, 10)` 开始，到点 `(120, 110)` 结束。它并非一条连续的线。为了从一端追踪到另一端，你必须从第一个图形的末端跳转到第二个图形的起点。

请注意我们在这个示例中是如何组合这两个图形的。为了开始描述第一个图形，我们直接启动了一系列 `Add...` 方法，这些方法依次构建了第一个图形。在开始描述第二个图形之前，我们必须先完成对第一个图形的描述。

这是因为一旦你调用 `StartFigure` 开始描述第二个图形，GDI+ 就会假定你已经*完成*了对第一个图形的描述。无法再回头修改它！你可以根据需要多次调用 `StartFigure`。每次调用它，你都会结束当前图形并开始一个新图形。

`GraphicsPath` 类本身不提供任何用于*渲染*你所创建路径的功能。如果你想渲染包含在 `GraphicsPath` 对象中的路径，你需要调用 `Graphics` 类中的一个方法，并将 `GraphicsPath` 对象作为参数传递。（稍后你会看到，`Region` 对象在这方面非常相似。）

#### 开放图形与闭合图形

如果一个图形的起点和终点相同，则该图形是*闭合*的。如果一个图形不是闭合的，那么我们就说它是*开放*的。（这就像一个畜栏——如果你不关上畜栏，羊就会跑出去。）在前面的示例中，第一个图形从 `(10, 10)` 开始，到 `(170, 70)` 结束，因此它是开放的。第二个图形从 `(60, 110)` 开始，到 `(120, 110)` 结束，因此它也是开放的。

你可以通过多种方式闭合图形。最明显的方法是在图形末尾显式添加一条线段或曲线段，使其终点与图形的起点相同。

一种更简单的方法是在完成图形描述后使用 `CloseFigure` 方法，如下所示：

```
// 创建一个新的 GraphicsPath 对象
GraphicsPath gp = new GraphicsPath();

// 创建一个图形
gp.AddLine(10, 10, 10, 50);
gp.AddBezier(10, 50, 10, 55, 25, 70, 30, 70);
gp.AddLine(30, 70, 60, 70);

// 闭合此图形
gp.CloseFigure();

// 创建另一个图形
gp.StartFigure();
gp.AddLine(60, 110, 40, 160);
gp.AddLine(40, 160, 60, 180);
gp.AddLine(60, 180, 140, 150);
gp.AddLine(140, 150, 120, 110);

// 绘制路径
g.DrawPath(Pens.Black, gp);

// 清理资源
gp.Dispose();
```

图 6-2 显示了结果。现在，第一个图形由一条从 `(10, 10)` 到 `(10, 50)` 的线、一条到 `(30, 70)` 的贝塞尔曲线、一条到 `(60, 70)` 的线，以及一条通过将最后一个点连接回第一个点来*闭合*图形的线组成。实际上，`CloseFigure` 方法不仅闭合了当前图形，还会自动开始下一个图形，因此这里对 `StartFigure` 的调用（针对第二个图形）实际上是多余的。

**图 6-2.** *一个闭合图形*

或者，你可以调用 `CloseAllFigures` 方法，该方法会闭合路径中所有图形，包括当前图形及其之前的所有图形。

```
// 创建一个新的 GraphicsPath 对象
GraphicsPath gp = new GraphicsPath();

// 创建一个图形
gp.AddLine(10, 10, 10, 50);
gp.AddBezier(10, 50, 10, 55, 25, 70, 30, 70);
gp.AddLine(30, 70, 60, 70);

// 创建另一个图形
gp.StartFigure();
gp.AddLine(60, 110, 40, 160);
gp.AddLine(40, 160, 60, 180);
gp.AddLine(60, 180, 140, 150);
gp.AddLine(140, 150, 120, 110);

// 闭合所有图形
gp.CloseAllFigures();

// 绘制路径
g.DrawPath(Pens.Black, gp);

// 清理资源
gp.Dispose();
```

这段代码创建了两个开放图形，然后同时将它们闭合。最后，它将这两个闭合图形绘制到绘图表面上，如图 6-3 所示。

**图 6-3.** *两个闭合图形*



您还可以向路径中添加几何图形。这些图形本质上是闭合的，因此 `CloseFigure` 和 `CloseAllFigures` 方法对这些图形没有影响。示例如下：

```
// 创建一个新的 GraphicsPath 对象
GraphicsPath gp = new GraphicsPath();

// 创建一个图形
gp.AddRectangle(new Rectangle(10, 50, 80, 20));

// 创建另一个图形
gp.AddEllipse(50, 10, 20, 80);

// 绘制路径
g.DrawPath(Pens.Black, gp);

// 清理资源
gp.Dispose();
```

![图片 85](img/index-164_1.png)

第 6 章 ■ GRAPHICSPATHS 和 REGIONS

**145**

在此示例中，第一个图形是矩形，第二个是椭圆，如图 6-4 所示。请注意，您无需使用 `StartFigure` 来结束第一个图形并开始第二个图形，因为第一个图形已经闭合（因此是完整的）。

**图 6-4.** *几何图形路径*

简而言之，如果一个图形的起点和终点不同，并且您没有调用 `CloseFigure` 或 `CloseAllFigures` 方法，那么该图形将是开放的。

#### 绝对坐标与直线图形的简写

请注意，`GraphicsPath.AddLine` 方法（以及其他 `Add...` 方法）的参数不是相对的。它们表示起点和终点的*绝对*坐标。

因此，操作 `gp.AddLine(50, 0, 0, 20)` 将添加一条连接点 `(50, 0)` 和 `(0, 20)` 的直线，无论您之前向该图形添加了什么内容。

这就引出了一个有趣的问题：当连续的 `Add...` 方法调用描述的直线或曲线片段彼此不连接时会发生什么？例如，在第一个示例中，我们创建了一个九段图形，如下所示：

```
// 创建一个图形
gp.AddLine(10, 10, 10, 50);
gp.AddBezier(10, 50, 10, 55, 25, 70, 30, 70);
gp.AddLine(30, 70, 60, 70);
gp.AddBezier(60, 70, 85, 70, 90, 55, 90, 50);
gp.AddLine(90, 50, 90, 30);
gp.AddLine(90, 30, 120, 10);
gp.AddLine(120, 10, 150, 10);
gp.AddLine(150, 10, 170, 30);
gp.AddLine(170, 30, 170, 70);
```

在这里，我们仔细指定了这些 `Add...` 方法的参数，使得每个片段都从前一个片段延续——片段 *n* 和 *n*+1 在 `(10, 50)`、`(30, 70)`、`(60, 70)`、`(90, 50)`、`(90, 30)`、`(120, 10)` 等处连接。如果您不那么仔细会发生什么？

实际上，如果一个片段的终点与下一个片段的起点不同，GDI+ 会假定您希望用一条直线段将它们连接起来。这意味着，如果您愿意，可以通过省略一些 `AddLine` 操作来指定包含直线段的图形（只要您不省略任何坐标信息即可）。例如，您可以用少三个 `AddLine` 操作来描述示例中的九段图形，如下所示：

**146**

第 6 章 ■ GRAPHICSPATHS 和 REGIONS

```
// 创建一个图形
gp.AddLine(10, 10, 10, 50);
gp.AddBezier(10, 50, 10, 55, 25, 70, 30, 70);
// gp.AddLine(30, 70, 60, 70);
gp.AddBezier(60, 70, 85, 70, 90, 55, 90, 50);
gp.AddLine(90, 50, 90, 30);
// gp.AddLine(90, 30, 120, 10);
gp.AddLine(120, 10, 150, 10);
// gp.AddLine(150, 10, 170, 30);
gp.AddLine(170, 30, 170, 70);
```

#### 填充 GraphicsPath 所界定的区域

正如您将在本章稍后部分看到的，您可以将 `GraphicsPath` 用作 `Region` 的边界，但前提是 `GraphicsPath` 中的所有图形都已闭合。此外，您可以应用 `Brush` 对象来填充 `GraphicsPath` 对象所界定的区域，如下所示：

```
GraphicsPath gp = new GraphicsPath();

// 创建一个开放图形
gp.AddLine(10, 10, 10, 50);
gp.AddLine(10, 50, 50, 50);
gp.AddLine(50, 50, 50, 10);

// 开始一个新图形
gp.StartFigure();
gp.AddLine(60, 10, 60, 50);
gp.AddLine(60, 50, 100, 50);
gp.AddLine(100, 50, 100, 10);
gp.CloseFigure();

// 向路径添加一个几何形状（矩形）
Rectangle r = new Rectangle(110, 10, 40, 40);
gp.AddEllipse(r);

// 填充路径所'界定'的区域
g.FillPath(Brushes.Orange, gp);

// 绘制路径
g.DrawPath(Pens.Black, gp);

// 清理资源
gp.Dispose();
```



当然，这听起来不太合理，因为在一个开放的区域（比如我们刚刚创建的那个）中进行填充是没有意义的。在这种情况下，`FillPath`方法会计算出如果你在`GraphicsPath`上调用`CloseAllFigures`所得到的闭合路径。然后，它会使用指定的`Brush`来填充该闭合路径所界定的区域，如图 6-5 所示。

![Image 86](img/index-166_1.png)

**图 6-5.** *填充的路径*

GDI+实际上并不会在`GraphicsPath`本身上调用`CloseAllFigures`。它首先会创建`GraphicsPath`的一个副本。然后，它会在该副本上调用`CloseAllFigures`，并使用*那个*路径来执行填充操作。

**指定`GraphicsPath`的属性和方法**

GDI+提供了许多方法和属性，让你在处理路径时拥有相当大的能力。表 6-1 描述了`GraphicsPath`类的五个公共属性。

**表 6-1.** *`GraphicsPath`属性*

| 属性 | 描述 |
| :--- | :--- |
| `FillMode` | 如果你正在填充路径的内部，此属性决定了填充的方式。该模式值（来自`FillMode`枚举）可以是`Alternate`和`Winding`。你可以获取或设置此属性的值。这些填充模式填充路径内部的具体方式可能取决于路径的方向（路径的起点和终点，以及由此产生的路径方向）。因此，某些画笔的填充行为可能取决于路径的方向，进而取决于你描述各个线段、曲线段以及各个图形的顺序。这仅在路径自相交时才有意义。如果路径不自相交，`FillMode`属性则无关紧要。在构建自定义控件时，大多数情况下，你不需要创建自相交的路径。 |
| `PathPoints` | 此属性以数组形式获取路径中的点。 |
| `PathTypes` | `GraphicsPath`中的每个点都有一个类型（例如，`Start`、`Line`、`Bezier`或`CloseSubpath`）。此属性以数组形式获取路径中点的类型。请注意，所有可能的点类型都列在`PathPointType`枚举中，该枚举属于`System.Drawing.Drawing2D`命名空间。 |
| `PointCount` | 此属性获取由`PathPoints`或`PathTypes`属性返回的数组中的元素数量。 |
| `PathData` | 此属性获取一个`PathData`对象，该对象包含有关路径如何构建的信息。`PathData`对象有两个属性——`Points`和`Types`——它们提供的数组与`PathPoints`和`PathTypes`属性描述的数组相同。 |

`GraphicsPath`类中的大多数方法都便于构建你的路径。这些方法都以单词`Add`为前缀，允许你向路径中添加诸如线条、曲线和几何图形等内容。你在前面的示例中已经看到了它们的作用。以下是所有`Add...`方法的完整列表：

`AddArc` `AddClosedCurve` `AddLine` `AddPie` `AddRectangles`
`AddBezier` `AddCurve` `AddLines` `AddPolygon` `AddString`
`AddBeziers` `AddEllipse` `AddPath` `AddRectangle`

表 6-2 列出了`GraphicsPath`类的一些其他方法。此表并非旨在作为完整参考，而是作为构建路径的不同方法的指南。

**表 6-2.** *一些`GraphicsPath`方法*

| 方法 | 描述 |
| :--- | :--- |
| `Clone` | 创建一个包含当前路径副本的`GraphicsPath`对象。 |
| `CloseFigure` | 通过在上一个线段的终点和第一个线段的起点之间添加一条线来闭合当前图形。自动在路径中开始一个新图形。 |
| `CloseAllFigures` | 通过在每个图形的终点和起点之间添加线条来闭合到目前为止绘制的所有图形。自动在路径中开始一个新图形。 |
| `Flatten` | 将曲线转换为一系列连接的线段。 |
| `GetBounds` | 返回一个包围路径的矩形。 |
| `IsOutlineVisible` | 确定特定点是否包含在路径的轮廓中。可用于命中测试。 |
| `IsVisible` | |



`Determines whether a particular point is contained in the interior of the path.`

`Reset`

清除路径。

`Reverse`

反转路径中点的顺序。

`SetMarkers` 和 `ClearMarkers`

设置和清除*标记*，这些标记用于分隔子路径组。你可以在构建路径时使用 `SetMarkers` 在路径的特定点插入一个标记。之后，你可以创建一个新路径，该路径由原始路径中位于两个标记之间的*子集*组成。你可以使用 `ClearMarkers` 清除现有路径中的所有标记。

`StartFigure`

在路径中开始一个新图形。保持上一个图形处于打开状态。

`Transform`

对路径应用变换矩阵。

`Warp`

对路径应用扭曲变换。扭曲变换由一个矩形和一个平行四边形定义。

另请注意，`GraphicsPath` 构造函数被重载，可以接受点数组、点类型数组或填充模式。如果你的 `GraphicsPath` 不太复杂，这种方法效果很好。有关更多信息，请参阅 http://msdn.microsoft.com/library 上的文档。

### 使用 Region 类

你可以使用 `Region` 对象来描述一个区域——即你的绘图表面上的一个或多个区域。

实际上，一个 `Region` 对象甚至不需要包含一个区域；它可能不包含任何区域。没有区域类似于（集合论中的）空集。

当你使用 `Region` 对象时，通常首先定义 `Region` 覆盖的区域，然后执行使用该定义区域的操作。在这方面，你使用 `Region` 对象的方式与使用 `GraphicsPath` 对象非常相似。一旦定义了 `Region`，你就可以执行许多操作：使用 `Brush` 对象填充它，将其用于命中测试，或将其用作裁剪区域（如下一章所述）。

第 6 章 ■ GRAPHICSPATHS 和 REGIONS

**149**

首先了解如何定义 `Region` 是很有意义的。与 `GraphicsPath` 类不同，`Region` 类没有大量的 `Add. . .` 方法。事实上，虽然 `GraphicsPath` 对象有其图形，但在 `Region` 对象中没有等价的概念。尽管 `Region` 对象通常由多个不连续的封闭区域组成，但它们的创建方式非常不同。你通常通过使用 `Region` 类的重载构造函数之一来创建 `Region`。我们将在这里介绍一些创建 `Region` 对象的方法。

#### 从 GraphicsPath 创建 Region

创建 `Region` 的一种方法是使用 `GraphicsPath` 定义一个路径，然后将此路径用作新 `Region` 对象的轮廓。在以下示例中，我们使用一个熟悉的 `GraphicsPath` 对象（本章前面部分的一个）来创建一个区域，然后使用 `Brush` 填充生成的区域。

```
// 创建一个 GraphicsPath
GraphicsPath gp = new GraphicsPath();

// 创建一个开放图形
gp.AddLine(10, 10, 10, 50);
gp.AddLine(10, 50, 50, 50);
gp.AddLine(50, 50, 50, 10);

// 开始一个新图形
gp.StartFigure();
gp.AddLine(60, 10, 60, 50);
gp.AddLine(60, 50, 100, 50);
gp.AddLine(100, 50, 100, 10);
gp.CloseFigure();

// 向路径添加一个几何形状（矩形）
Rectangle r = new Rectangle(110, 10, 40, 40);
gp.AddEllipse(r);

// 创建一个边界为上述 GraphicsPath 的 Region
Region reg = new Region(gp);

// 填充 Region
g.FillRegion(Brushes.Green, reg);

// 清理
reg.Dispose();
gp.Dispose();
```

图 6-6 显示了结果。你看到的形状很熟悉，但填充它们的方式不同。我们使用的 `Region` 类构造函数接受一个 `GraphicsPath` 对象。它会获取路径的副本，将其闭合，然后使用它来创建一个 `Region`。如你所见，这个区域由三个不连续的区域组成：两个四边形和一个圆形椭圆。

![图片 87](img/index-169_1.png)

**150**

第 6 章 ■ GRAPHICSPATHS 和 REGIONS

**图 6-6.** *填充的区域*

因此，`Region` 对象（像 `GraphicsPath` 对象一样）不需要是连接或连续的。



`GraphicsPath`对象提供了一种描述边界不规则区域的方法。

以下是另一个使用`GraphicsPath`的示例：

```
// Create a GraphicsPath
GraphicsPath gp = new GraphicsPath();

// Create a figure
gp.AddLine(10, 10, 10, 50);
gp.AddBezier(10, 50, 10, 55, 25, 70, 30, 70);
gp.AddLine(30, 70, 60, 70);
gp.AddBezier(60, 70, 85, 70, 90, 55, 90, 50);
gp.AddLine(90, 50, 90, 30);
gp.AddLine(90, 30, 120, 10);
gp.AddLine(120, 10, 150, 10);
gp.AddLine(150, 10, 170, 30);
gp.AddLine(170, 30, 170, 70);

// Create another figure
gp.StartFigure();
gp.AddLine(60, 110, 40, 160);
gp.AddLine(40, 160, 60, 180);
gp.AddLine(60, 180, 140, 150);
gp.AddLine(140, 150, 120, 110);

// Create a Region whose boundary is the above GraphicsPath
Region reg = new Region(gp);

// Fill the Region
g.FillRegion(Brushes.Green, reg);

// Clean up
reg.Dispose();
gp.Dispose();
```

如图 6-7 所示，该`Region`的轮廓是一个熟悉的形状——其轮廓正是我们在本章开头绘制的`GraphicsPath`。这一次，顶部图形并非完全凹陷，因此当 GDI+ 闭合图形以创建`Region`时，生成的内部区域被分为两部分。

![Image 88](img/index-170_1.png)
![Image 89](img/index-170_2.png)

**图 6-7.** 另一个填充的`Region`

### 从`Rectangle`创建`Region`

你可以像从`GraphicsPath`创建`Region`一样，从`Rectangle`对象创建`Region`。示例如下：

```
// Create a Region whose boundary is the above Rectangle
Region reg = new Region(new Rectangle(10, 10, 80, 20));

// Fill the Region
g.FillRegion(Brushes.Green, reg);

// Clean up
reg.Dispose();
```

如图 6-8 所示，结果并不令人意外。然而，能够轻松组合出一个矩形`Region`非常方便，因为你可能创建的许多`Region`对象都将是矩形的。

**图 6-8.** 矩形`Region`

### 从另一个`Region`创建`Region`

要从现有`Region`创建`Region`，构造函数并不直接接受现有的`Region`对象本身；相反，它期望一个关于该`Region`的数据数组。你可以通过`GetRegionData`方法获取所需数据，该方法以`RegionData`对象的形式返回所需数据。然后，你可以将此对象传递给`Region`构造函数，从而创建一个与现有`Region`完全相同的新`Region`对象，如下所示：

```
Region r1 = new Region(new Rectangle(10, 10, 80, 20));
RegionData r1Data = r1.GetRegionData();
Region r2 = new Region(r1Data);
```

或者，更简单的方法是直接使用`Clone`方法，如下所示：

```
Region r1 = new Region(new Rectangle(10, 10, 80, 20));
Region r2 = r1.Clone();
```

### 对`Region`执行并集和交集操作

一旦构建了一个区域，你就可以修改它。`Region`对象提供了五种方法，允许你对区域执行*集合代数*运算。这涉及指定第二个区域（以`Rectangle`、`RectangleF`、另一个`Region`或`GraphicsPath`的内部形式），然后执行一个操作。这将生成一个新的`Region`，它是这两个区域的子集。

示例如下：

```
// Create two rectangles
Rectangle rect1 = new Rectangle(50, 10, 50, 130);
Rectangle rect2 = new Rectangle(10, 50, 130, 50);

// Set Region using first rectangle
Region reg = new Region(rect1);

// Modify Region to be intersection of itself with second rectangle
reg.Intersect(rect2);

// Draw the result so we can see it
g.FillRegion(Brushes.Orange, reg);
g.DrawRectangle(Pens.Black, rect1);
g.DrawRectangle(Pens.Black, rect2);
```

在此示例中，我们首先将`Region`对象设置为表示高矩形内部的区域。然后我们修改它——通过仅取该`Region`与`rect2`所描述`Region`的交集来缩小其大小。生成的`Region`如图 6-9 中的阴影区域所示。该图还显示了这两个矩形。

**图 6-9.** 相交的`Region`



##### 五种集合方法

表 6-3 中列出的五种集合方法代表了五种不同的集合代数运算。它们的工作方式类似。

![图 91](img/index-172_1.png)

**表 6-3.** *区域集合代数运算*

| 操作 | 描述 |
|-----------|-------------|
| `r1.Intersect(r2);` | 将 `r1` 更新为 `r1` 和 `r2` 的交集（即同时位于 `r1` 和 `r2` 中的部分） |
| `r1.Union(r2);` | 将 `r1` 更新为 `r1` 和 `r2` 的并集（即位于 `r1` 或 `r2` 或两者中的部分） |
| `r1.Xor(r2);` | 将 `r1` 更新为 `r1` 和 `r2` 的异或并集（即位于 `r1` 或 `r2` 中，但不同时位于两者中的部分） |
| `r1.Complement(r2);` | 更新 `r1`，使其*包含*位于 `r2` 内的区域，但*排除*原本包含在 `r1` 中的任何部分 |
| `r1.Exclude(r2);` | 更新 `r1`，以*排除*同时包含在 `r2` 中的任何部分 |

图 6-10 演示了全部五种集合运算。在每种运算中，`r1` 是又高又窄的矩形，`r2` 是又矮又宽的矩形。

> **注意** 创建图 6-10 的代码包含在本书的可下载代码中，可从 Apress 网站（www.apress.com）的“下载”部分获取。该代码与用于创建图 6-9 的代码非常相似。

**图 6-10.** *集合运算的结果*

## 使用其他区域方法

你可以使用许多其他方法来操作和查询 `Region` 对象（并返回关于它们的信息）。其中一些方法列在表 6-4 中。有关完整列表，请参阅 http://msdn.microsoft.com/library 上的文档。

**表 6-4.** *部分区域方法*

| 方法 | 描述 |
|--------|-------------|
| `Clone` | 返回一个 `Region` 对象，该对象是现有对象的副本。 |
| `GetBounds` | 获取一个 `Rectangle` 对象，该对象在指定的绘图表面上限定此 `Region` 对象的边界。 |
| `GetRegionData` | 获取一个 `RegionData` 对象，该对象包含定义该区域的数据。你可以使用 `RegionData` 对象创建一个新的 `Region`。 |
| `GetRegionScans` | 获取一个 `RectangleF` 对象数组，这些对象近似于该 `Region`。 |
| `IsEmpty` | 返回一个 `Boolean`：如果 `Region` 在指定的绘图表面上为空，则为 `true`；否则为 `false`。 |
| `IsInfinite` | 返回一个 `Boolean`：如果 `Region` 具有无限内部，则为 `true`；否则为 `false`。 |
| `IsVisible` | 返回一个 `Boolean`：如果在指定 `Graphics` 对象的绘图表面上绘制 `Region` 时，该 `Region` 的任何部分可见，则为 `true`；否则为 `false`。此方法有多个重载，用于测试 `Region` 与给定绘图表面上的指定点或矩形的交集是否可见。 |
| `MakeEmpty` | 初始化此 `Region`，使其内部为空。 |
| `MakeInfinite` | 初始化此 `Region`，使其内部为无限。 |
| `Transform` | 将变换矩阵应用于 `Region`。 |
| `Translate` | 按 X 和 Y 偏移量平移 `Region`。 |

在这里，我们将看一些使用这些方法获取信息以及处理无限区域的示例。你将在后续章节中看到其他一些方法的使用。

##### 区域信息

以下示例演示了返回 `Boolean` 值的方法：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 创建一个 Region 对象，在其中切出一个矩形孔，然后填充它
    Region r = new Region(new Rectangle(30, 30, 30, 60));
    r.Exclude(new Rectangle(40, 40, 10, 10));
    g.FillRegion(Brushes.Orange, r);

    // 告诉我们关于 Region 的信息
    Console.WriteLine("此 Region: ");
    Console.WriteLine(r.IsInfinite(g) ? " - 是无限的"
        : " - 是有限的");
    Console.WriteLine(r.IsEmpty(g) ? " - 是空的"
        : " - 是非空的");

    PointF pf = new PointF(35.0f, 30.0f);
    Console.WriteLine((r.IsVisible(pf) ? " - 包含"
        : " - 排除")
        + " 点 (35.0, 50.0)" );
```

![图 92](img/index-174_1.png)

```csharp
    Rectangle rect = new Rectangle(25, 65, 15, 15);
    g.DrawRectangle(Pens.Black, rect);
    Console.WriteLine((r.IsVisible(rect) ? " - 在所示矩形中可见"
        : " - 在所示矩形中不可见") );

    r.Dispose();
}
```

运行此代码时，你会在控制台窗口中看到输出列表：

```
此 Region:
 - 是有限的
 - 是非空的
 - 包含点 (35.0, 50.0)
 - 在所示矩形中可见
```

你还会在客户端窗口中看到该 `Region`，如图 6-11 所示。

**图 6-11.** *带矩形孔的填充区域*

如你所见，填充的 `Region` 是有限的，因为它不会像在绘图表面上看到的那样向所有方向延伸。它也是非空的——它至少包含一个点。我们选择了点 (35, 50) 来查看它是否包含在 `Region` 内，输出告诉我们它确实包含在内。最后，输出确认该 `Region` 在所示矩形中可见，因为矩形的内部包含了 `Region` 的一部分。

##### 无限区域

有时将 `Region` 设置为等于整个绘图表面（在两个方向上无限延伸）是很有用的。即使你放大了绘图表面，`Region` 也会继续包含它的全部。然后你可以使用集合代数运算（`Intersect`、`Union`、`Xor`、`Complement` 和 `Exclude`）来切出无限 `Region` 的部分，从而得到你想要的 `Region`。

例如，当你想要在整个自定义控件上绘制背景，但某些矩形或区域中要绘制其他元素时，可以使用此技术。在这种情况下，使用 `MakeInfinite` 方法创建一个无限 `Region`，然后从中切出矩形是一种非常方便的方法。以下是一个示例：

```csharp
// 创建一个 Region 对象并将其设置为无限
Region r = new Region();
r.MakeInfinite();
```

![图 93](img/index-175_1.png)

```csharp
// 现在在其中切出一个矩形孔并绘制结果
r.Exclude(new Rectangle(30, 30, 50, 20));
r.Exclude(new Rectangle(30, 60, 50, 20));
g.FillRegion(Brushes.Orange, r);
r.Dispose();
```

在这里，我们将 `Region` 对象设置为无限空间，然后切出几个矩形并填充剩余部分。图 6-12 显示了结果。

**图 6-12.** *切出部分的区域*

### 总结

本章涵盖了 `GraphicsPath` 和 `Region` 类。`GraphicsPath` 对象用于表示路径。此路径由一组有序的图形组成，每个图形由一组有序的线段、曲线段和几何图形组成。要定义 `GraphicsPath` 对象，你需要逐段构建路径。相比之下，`Region` 对象表示一个区域。你不能逐段定义 `Region`。更常见的是，你通过使用集合代数运算（`Intersect`、`Union`、`Xor`、`Complement` 和 `Exclude`）来描述一个 `Region`。`GraphicsPath` 和 `Region` 对象都可以处理不连续或间断的情况，并且 `Region` 可以是无限的。

你了解了 `GraphicsPath` 中的每个图形是如何要么开放要么闭合的，并且你可以调用 `CloseFigure` 方法或 `CloseAllFigures` 方法来闭合开放的图形。你可以将 `GraphicsPath` 用作 `Region` 的轮廓。如果 `GraphicsPath` 包含任何开放的图形，GDI+ 会计算出闭合路径的外观，然后据此构建 `Region`。

你可以使用 `Pen` 对象绘制 `GraphicsPath` 的路径，并使用 `Brush` 对象填充 `Region`。（作为一种简写，你也可以通过将 `GraphicsPath` 和 `Brush` 传递给 `Graphics.FillPath` 方法，直接填充边界为给定 `GraphicsPath` 的 `Region`。）`GraphicsPath` 和 `Region` 类都有许多实用方法和属性，为你提供了强大的功能和灵活性。

在下一章中，你将看到 `GraphicsPath` 和 `Region` 类在裁剪上下文中如何非常有用。我们还将讨论无效化。

# 第 7 章：裁剪与无效化



# 裁剪与失效

在上一章中，我们探讨了如何使用 `Region` 对象来描述图形的一部分。这个部分或区域可能由单个“隔离”区域或多个不相连区域的并集组成。你已经了解到，可以直接使用 `Region` 对象定义区域，也可以通过 `GraphicsPath` 对象间接定义区域的轮廓。

区域功能非常灵活，应用方式也多种多样。例如，你可以将区域用于裁剪，从而限制绘图操作可应用的绘图表面区域（进而确保表面的其余部分不受影响）。这种技术允许你一次只绘制图形的一个区域，并能精确控制该区域中的内容。

你还可以使用区域来控制（并可能减少）操作系统将图形渲染到屏幕时所需的工作量。如果图形尺寸远大于客户端窗口，你可以利用两者的相对大小，使操作系统仅绘制图形的可见部分。此外，当窗口大小改变且需要重绘图形时，*重绘量*也可以得到限制。

当已渲染到屏幕的自定义控件随后被另一个窗口部分或完全遮挡时，区域也很有帮助。如果第二个窗口随后被移开，你的控件将需要在屏幕上部分或完全重绘。操作系统可以通过计算控件中被第二个窗口“失效”的区域来限制其必须执行的重新渲染工作量，因为只有该部分需要重绘。

另一种显式的失效形式也会发挥作用：当你编写一个外观取决于控件状态（即与控件关联的数据值）的控件时。有时，控件还允许用户执行更改控件状态的操作。每当用户执行此类操作时，结果就是显示内容不再反映控件的实际状态，因此必须更新。在这种情况下，你可以编写代码来识别因用户操作而失效的区域，从而强制触发一个 `Paint` 事件来重新绘制失效区域。

在本章中，我们将探讨区域的这些特定应用，重点介绍裁剪区域的使用。我们还将深入探讨失效的概念。本章涵盖以下主题：

- 指定裁剪区域的大小和形状，以描述要修改的绘图表面的哪一部分
- 检测 `Paint` 事件中指定的裁剪区域，从而将渲染工作量最小化到客户端矩形（或更小）的尺寸
- 理解当窗体需要完全或部分重绘，且操作系统引发 `Paint` 事件时会发生什么
- 使用失效从应用程序内部强制触发 `Paint` 事件

我们将从讨论裁剪区域（本章的核心工具）及其在 GDI+ 中的实现方式开始。

### 裁剪区域的用途

我们可以将*裁剪区域*定义为绘图表面上实际能看到绘图操作效果的区域。但为了真正理解这一定义，请考虑使用裁剪区域的两种不同场景：

- 有时，你希望在代码中显式控制裁剪区域，从而用它来指定并限制你正在绘制的绘图表面区域。
- 其他时候，当 .NET Framework 需要重新绘制窗体的部分或全部区域时，它需要控制裁剪区域。

让我们结合这两种不同的上下文来审视我们的定义，以理解实际发生的情况。首先，你将了解如何使用裁剪区域进行裁剪。



### 使用裁剪区域进行裁剪

在 GDI+ 对象模型中，*裁剪区域*是 `Graphics` 对象的一个属性。这是因为当你在代码中指定裁剪区域时，它关系到绘图操作在绘图表面上的呈现方式。你可以通过编程方式利用它来控制裁剪区域，从而*精确*控制绘图操作影响绘图表面的哪个区域。

将其与一张纸和一个模板进行类比会很有帮助。把绘图表面想象成一张纸，裁剪区域就是模板。将纸平铺在桌子上，然后把模板覆盖在纸上并固定好。一旦模板就位，你只能画到纸上的特定区域：即模板镂空处暴露出来的区域。类似地，在 GDI+ 中，当你对绘图表面应用裁剪区域时，后续的绘图操作只会应用到裁剪区域所暴露出来的绘图表面区域。

让我们从一个展示这种模板效果的简单示例开始。

#### 设置裁剪区域

GDI+ 的 `Graphics` 对象提供了许多方法和属性，你可以用它们来操作裁剪区域。在这些方法和属性的名称中，它们通常将裁剪区域简称为 *clip*。

![图 94](img/index-178_1.png)

我们将使用其中一种方法 `SetClip`，将裁剪区域设置为一个矩形区域。

为了方便起见，我们先绘制这个矩形，以便能够看到它。然后我们应用矩形裁剪区域，再执行一些其他绘图操作，以观察裁剪区域如何影响结果。

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 定义用于设置裁剪区域的矩形
    Rectangle rect = new Rectangle(10, 10, 80, 50);

    // 绘制裁剪区域
    g.DrawRectangle(Pens.Black, rect);

    // 现在应用裁剪区域
    g.SetClip(rect);

    // 现在在绘图表面上绘制一些内容
    // （已应用裁剪区域）
    g.FillEllipse(Brushes.Blue, 20, 20, 100, 100);
}
```

这里有几个重要的点需要考虑，让我们逐步分析这个示例。当 `Paint` 事件被触发时，裁剪区域会自动设置为客户区矩形的形状和大小（我们将在本章后面的“观察 `ClipRectangle`”一节中讨论 `ClipRectangle` 属性时再回到这一点）。

因此，当我们调用 `DrawRectangle` 方法时，就像在没有模板的纸上绘图。整个绘图表面都是暴露的，所以黑色矩形轮廓被绘制到绘图表面上，如图 7-1 所示。

**图 7-1.** *裁剪区域轮廓*

接下来，我们使用 `SetClip` 方法将裁剪区域设置为由我们的 `Rectangle` 对象定义的区域。这就像在绘图区域上应用了一个矩形模板。后续的绘图操作将*只*影响裁剪区域模板所暴露出来的绘图表面区域。因此，当我们绘制蓝色圆形椭圆时，绘图表面只能看到椭圆位于裁剪区域内的*那部分*，如图 7-2 所示。

![图 95](img/index-179_1.png)

**图 7-2.** *裁剪后的椭圆*

在这种情况下，我们实际上是在利用裁剪区域来*裁剪*一系列绘图操作，使它们在裁剪区域之外不产生任何效果。这通常是绘制部分图形的唯一方法。

##### 不规则形状的裁剪区域

在前面的示例中，我们选择的裁剪区域是矩形的。实际上，当你像这样通过 `Graphics` 对象使用裁剪区域时，你可以将其设置为任何你喜欢的 `Region` 对象。



例如，让我们创建一个形状非常不规则的区域，用它来设置裁剪区域，然后执行绘制操作。

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 创建一个 Region 对象并确保其为空
    Region reg = new Region();
    reg.MakeEmpty();

    // 创建一个不规则区域
    // ... 向区域中添加一个圆形
    GraphicsPath gp = new GraphicsPath();
    gp.AddEllipse(10, 10, 50, 50);
    reg.Union(gp);

    // ... 向区域中添加一个三角形
    gp.Reset();
    gp.AddLine(40, 40, 70, 10);
    gp.AddLine(70, 10, 100, 40);
    gp.CloseFigure();
    reg.Union(gp);

    // ... 向区域中添加一个矩形
    reg.Union(new Rectangle(40, 50, 60, 60));

    // 设置裁剪区域
    g.SetClip(reg, CombineMode.Replace);

    // 将客户端矩形绘制为绿色。
    // 只有裁剪区域内的部分会受到影响
    g.FillRectangle(Brushes.Green, this.ClientRectangle);

    gp.Dispose();
    reg.Dispose();
}
```

在这个例子中，我们通过使用 `Union` 方法创建了一个相当复杂的 `Region` 对象，然后将这个形状怪异的区域分配给裁剪区域（使用 `SetClip`）。这里的并集用法与集合论中的用法相同。（如果你穿越回大约 12 岁时的数学课堂，你会回忆起应用于集合的术语，如*并集*和*交集*。）

> **注意** 我们在示例开头调用了 `Region` 对象的 `MakeEmpty` 方法，因为我们使用的重载 `Region` 构造函数（无参数）会生成一个代表整个无限绘图表面的 `Region` 对象。然而，我们这里想要做的是从一个空的 `Region` 开始，然后向其中添加内容。因此，为了创建空的 `Region`，我们使用了 `MakeEmpty`。

最后，我们将整个客户端矩形绘制为绿色。但是，只有裁剪区域暴露出来的部分被绘制成了绿色。再次强调，裁剪区域起到了模板的作用。结果如图 7-3 所示。

**图 7-3.** *一个更复杂的裁剪区域*

##### 用于裁剪区域的文本

你可以通过创建一个 `GraphicsPath` 对象并使用其 `AddString` 方法，使其呈现字符串中字形轮廓的形状，从而创建一种特殊效果。然后，你可以使用该 `GraphicsPath` 作为裁剪区域的轮廓，最后用你选择的任何画笔或图像来绘制裁剪后的绘图表面。示例如下：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 准备文本字符串
    GraphicsPath gp = new GraphicsPath();
    gp.AddString("Swirly", new FontFamily("Times New Roman"), (int)(FontStyle.Bold | FontStyle.Italic),
        144, new Point(5, 5), StringFormat.GenericTypographic);

    // 设置裁剪区域
    g.SetClip(gp);

    // 使用图像绘制客户端矩形。
    // 只有裁剪区域内的部分会受到影响
    g.DrawImage(new Bitmap("swirly.jpg"), this.ClientRectangle);
    gp.Dispose();
}
```

图 7-4 显示了结果。如果你尝试一下，会发现它在彩色显示下比这里的灰度图效果更佳。

**图 7-4.** *作为裁剪区域的文本*

##### SetClip 方法的重载

在到目前为止的三个示例中，我们使用了 `SetClip` 方法的三种不同重载。在第一个示例中，我们这样做了：

```
Rectangle rect = new Rectangle(10, 10, 80, 50);
g.SetClip(rect);
```

在这种情况下，我们将一个 `Rectangle` 对象传递给 `SetClip` 方法。在幕后，该方法会从中创建一个矩形的 `Region` 对象，并将其分配给裁剪区域。

在另一个示例中，我们创建并构建了一个 `GraphicsPath` 对象。然后，我们将 `GraphicsPath` 轮廓传递给 `SetClip` 方法，该方法（在幕后）使用它来创建一个 `Region` 对象，并将裁剪区域设置为该对象：

```
GraphicsPath gp = new GraphicsPath();
...构建 GraphicsPath...
g.SetClip(gp);
```



# 裁剪与失效

实际上，`SetClip` 方法共有九个重载。你可以传入 `Rectangle`、`RectangleF`、`Graphics`、`GraphicsPath` 或 `Region` 对象。

你还可以传入第二个参数：一个来自 `CombineMode` 枚举的值。如果传入此参数，它用于指定如何将给定区域与现有裁剪区域进行组合。`CombineMode` 枚举包含六个值：

- `CombineMode.Replace`
- `CombineMode.Complement`
- `CombineMode.Exclude`
- `CombineMode.Intersect`
- `CombineMode.Union`
- `CombineMode.Xor`

如果其中一些值看起来眼熟，那是因为它们与 `Region` 对象的五个“集合代数”方法使用了相同的名称（并具有类似的效果），这些方法将在第 6 章中介绍。

让我们快速回顾一下使用以下 `SetClip` 方法重载的示例：

```
Region reg = new Region();
...构建区域...
g.SetClip(reg, CombineMode.Replace);
```

在这里，`SetClip` 方法用第一个参数指定的区域替换现有的裁剪区域。例如，如果我们想使用现有裁剪区域与指定区域的交集，我们会这样写：`g.SetClip(reg, CombineMode.Intersect);`

**注意：** 当你向 `SetClip` 方法传递 `Region` 对象时，还必须传递一个 `CombineMode` 枚举的值。如果你传递的是 `Rectangle`、`RectangleF`、`Graphics` 或 `GraphicsPath` 对象，则 `CombineMode` 值是可选的。有关 `SetClip` 方法重载的更多信息，请参阅 [`msdn.microsoft.com/library`](http://msdn.microsoft.com/library) 上的文档。

## 使用其他裁剪区域方法和属性

除了 `SetClip` 方法之外，你还可以使用 `Graphics` 类中的其他四种方法来配置绘图表面的裁剪区域。裁剪区域方法列于表 7-1 中。

**表 7-1.** *裁剪区域方法*

| 方法 | 描述 |
| --- | --- |
| `ExcludeClip` | 从现有裁剪区域中排除一个区域。 |
| `IntersectClip` | 将一个区域与现有裁剪区域相交。 |
| `ResetClip` | 将裁剪区域设置为无限表面，实际上相当于“清除”裁剪区域。当你完成自定义裁剪区域的使用，并希望恢复到绘图操作适用于整个绘图表面的状态时，此方法非常有用。 |
| `SetClip` | 将裁剪区域设置为由 `Rectangle`、`RectangleF`、`Graphics`、`GraphicsPath` 或 `Region` 对象定义的区域。 |
| `TranslateClip` | 按 X 和 Y 的偏移量平移裁剪区域。如果你希望将裁剪与平移变换（我们将在第 8 章中探讨）结合使用，可以使用此方法。 |

此外，`Graphics` 类的几个属性也有助于裁剪操作。这些属性列于表 7-2 中。

**表 7-2.** *Graphics 类裁剪属性*

| 属性 | 描述 |
| --- | --- |
| `Clip` | 设置或获取裁剪区域。使用此属性时，只能通过 `Region` 类来设置裁剪区域，而使用 `SetClip` 方法时则可以使用多种其他结构和类。除非显式设置，否则它默认为无限绘图表面。 |
| `ClipBounds` | 获取一个 `RectangleF`，它限定了绘图表面的裁剪区域边界。 |
| `IsClipEmpty` | 如果绘图表面的裁剪区域为空，则返回 `true`；否则返回 `false`。 |
| `VisibleClipBounds` | 获取一个 `RectangleF`，它限定了可见裁剪区域的边界。 |
| `IsVisibleClipEmpty` | 如果你设置的裁剪区域与窗口的裁剪区域之间的交集为空，则返回 `true`；否则返回 `false`。 |

如你所见，*可见性* 的概念被认为非常重要，以至于你可以对其进行测试。如果裁剪区域与窗口可见区域的交集非空，则该裁剪区域是可见的。

到目前为止，我们已经探讨了关于使用裁剪区域创建裁剪效果的一些问题。现在，让我们来看第二个场景，即裁剪区域用于与窗口绘制和重绘相关的操作。



### 使用裁剪区域进行选择性重绘

为了响应 `Paint` 事件，你需要一个事件处理程序。如你所见，该事件处理程序需要两个参数。示例如下：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    ...
}
```

第二个参数是一个 `PaintEventArgs` 对象，它包含了触发 `Paint` 事件时的相关信息。具体来说，你可以使用 `PaintEventArgs` 对象获取对 `Graphics` 对象的引用，该对象代表了与 `Paint` 事件对应的绘图表面：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.Red, this.ClientRectangle);
    ...
}
```

这些都是你在本书前面章节中已经了解的内容。这里的关键点是，传递给 `Paint` 事件处理程序的 `PaintEventArgs` 对象*还*包含了需要由该事件处理程序绘制的裁剪区域的信息。

因此，当你的应用程序收到一个 `Paint` 事件时，它不仅被告知要绘制*哪个*绘图表面，还被告知该绘图表面的*哪个区域*需要重绘。如果能够避免重绘*整个*窗口，那就太好了，因为这意味着应用程序需要做的工作更少。

## 观察 `ClipRectangle`

让我们看一个示例，演示获取裁剪区域信息的有用性。以下 `Paint` 事件处理程序每次运行时都会做两件事。首先，它定位指定绘图表面（两者均由 `PaintEventArgs` 参数提供）的指定裁剪区域，并使用 `DrawString` 方法绘制指定的文本。

其次，它向控制台窗口写入一行信息，指示刚刚绘制的矩形区域的尺寸。

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 创建绘制文本字符串所需的对象
    String s = "编写 GDI+ 代码时，有三个基本目标 ";
    s += < *更多文本...* >
    s += "能够生成精确且高效的图形。";
    Font f = new Font("Times New Roman", 12);
    SizeF sf = g.MeasureString(s, f, 400);
    RectangleF rf = new RectangleF(10, 10, sf.Width, sf.Height);

    // 绘制文本字符串
    g.DrawString(s, f, Brushes.Black, rf);
    f.Dispose();

    // 将裁剪矩形的信息写入控制台窗口
    Console.WriteLine("已绘制的裁剪区域: " + e.ClipRectangle);
}
```

在我们进一步讨论之前，先试试这个示例。当你首次运行该示例时，应该会看到类似图 7-5 的内容。

**图 7-5.** *包含文本的窗口*

屏幕上的结果不如控制台的输出有趣，控制台输出显示了应用程序为生成该窗口而需要绘制的裁剪区域的尺寸（以像素为单位）。你应该会看到类似这样的内容：

```
已绘制的裁剪区域: <X=0, Y=0, Width=250, Height=200>
```

每当你在屏幕上做出需要重绘此窗口的更改时，它都会触发一个 `Paint` 事件，你会在控制台窗口中看到另一行输出。例如，选择另一个窗口并将其拖动，使其部分遮挡 `Form1` 窗口，如图 7-6 所示。

**图 7-6.** *部分被遮挡的窗口*

现在移开第二个窗口，使 `Form1` 窗口再次完全可见。操作系统无法记住右下角之前的样子，因此它必须通过触发 `Paint` 事件来询问应用程序。因此，你应该会在控制台窗口中看到另一行输出。以下是我移开浏览器窗口时得到的结果（稍后我会解释具体的尺寸）：

```
已绘制的裁剪区域: <X=139, Y=26, Width=111, Height=174>
```

现在，尝试用鼠标拖动窗口的右下角来调整其大小。当你这样做时，会发生什么取决于你是将窗口变大还是变小。

如果你将窗口拉长和/或拉宽，操作系统会处理你的请求，并判断出窗口需要重绘，因此它会调用应用程序的 `Paint` 事件。我们稍后会进一步讨论这一点。否则，操作系统会处理你的请求，并判断出它拥有足够关于窗口的信息来*无需*调用应用程序的 `Paint` 事件即可重绘窗口。在这种情况下，它仅使用现有客户矩形的左上部分，并将其绘制到调整大小后的窗口的客户矩形中。

关于此示例最有趣的一点之一与裁剪矩形尺寸的计算方式有关。接下来我们看看这是如何完成的。

## `ClipRectangle` 的形状

如果你运行了前面的示例并做了一些实验，你可能会注意到几件事。首先，传递给 `Paint` 事件的裁剪区域始终是一个*矩形*。但在第 6 章中，我说过 `Region` 对象几乎可以表示你喜欢的任何形状！这里是否存在矛盾？

事实上，并没有矛盾。通常，`Region` 对象不必是矩形的；它可以采用第 6 章中描述的任何形状。如果你使用裁剪区域进行裁剪（如本章前面所述），你可以使用 `SetClip` 方法将裁剪区域设置为你喜欢的任何 `Region` 对象。

然而，在绘制和重绘窗口时，我们使用的是*矩形*。这是因为，通常操作系统喜欢使用矩形，并且在基于光栅的环境中，矩形易于处理。因此，当调用 `Paint` 事件处理程序时，裁剪区域始终被设置为操作系统声明需要重绘的矩形。

## `ClipRectangle` 的尺寸

那么，当触发 `Paint` 事件时，裁剪区域将始终是一个矩形。下一个问题是：裁剪矩形的尺寸是如何决定的？

实际上，裁剪矩形的尺寸由需要将图形的可见部分渲染到绘图表面的操作系统决定。通常，操作系统会请求*尽可能小的矩形*，该矩形包含执行渲染操作所需的所有信息。这样做有两个原因：它最大限度地减少了需要在应用程序和操作系统之间传递的数据量，并且还最大限度地减少了操作系统为重新渲染窗口而必须执行的渲染工作量。

因此，当你首次运行应用程序时，需要渲染整个窗口。在这种情况下，裁剪矩形的大小等于客户矩形的大小。所以，假设你的应用程序将客户矩形定义为 250×200 像素：

```
private void InitializeComponent()
{
    ...
    this.ClientSize = new System.Drawing.Size(250, 200);
    ...
}
```

那么控制台窗口的输出应该确认裁剪矩形是一个 250×200 像素的矩形，其左上角位于 (0, 0)：

```
已绘制的裁剪区域: <X=0, Y=0, Width=250, Height=200>
```

如果你将窗口变得更短更宽，操作系统会忘记它不再需要的图形左下部分。但它必须触发一个 `Paint` 事件来请求关于右上角额外矩形区域的信息，如图 7-7 所示。



**图 7-7.** *将窗口变矮变宽*

在`图 7-7`中，客户端窗口尺寸从`250×200`变更为`400×150`。因此，控制台窗口应确认裁剪矩形为新的右上区域：`裁剪区域已绘制：<X=250, Y=0, Width=150, Height=150>`

如果你将窗口变高变窄，操作系统会遗忘图形中不再需要的右上部分，但会触发一个`Paint`事件，以请求左下角额外矩形区域的信息。在`图 7-8`所示的示例中，客户端窗口尺寸从`250×200`变更为`150×250`，因此控制台窗口应显示裁剪矩形为新的左下区域：`裁剪区域已绘制：<X=0, Y=200, Width=150, Height=50>`

![Image 101](img/index-188_1.png)

![Image 102](img/index-188_2.png)

**图 7-8.** *将窗口变高变窄*

如果你将窗口变高变宽，情况则略有不同。虽然实际新增区域是 L 形的，但`Paint`事件只允许操作系统请求一个*矩形*裁剪区域的信息。能够覆盖图形缺失部分的最小可能矩形就是整个客户区矩形。在`图 7-9`所示的示例中，我将客户端窗口尺寸从`250×200`变更为`350×300`。裁剪矩形与客户区矩形相同：`裁剪区域已绘制：<X=0, Y=0, Width=350, Height=300>`

**图 7-9.** *将窗口变高变宽*

如果你隐藏部分窗口后又将其重新显示，操作系统会请求替换被遮挡图形部分所需的最小矩形。因此，在之前展示的示例（`图 7-6`）中，我们需要一个位于`(139, 26)`、尺寸为`111×174`的裁剪矩形来替换图形缺失的部分：`裁剪区域已绘制：<X=129, Y=127, Width=167, Height=169>`

![Image 103](img/index-189_1.png)

## 使用 ClipRectangle 最小化绘图工作量

前文的讨论表明，当你的窗体被绘制（或重绘）到屏幕时，操作系统扮演着重要角色。它承担了大量责任来决定需要从应用程序获取多少信息才能在屏幕上渲染窗口，如果需要任何信息，它会触发一个`Paint`事件。

根据图形的性质，有时你可以利用`ClipRectangle`属性中的信息来最小化`Paint`事件处理程序必须完成的工作量。例如，假设你有一个创建二维网格效果的应用程序。实现这种效果的方法有很多。一种好方法是编写`Paint`事件处理程序，使得重绘时事件处理程序内部的工作量最小。

让我们看一个例子来说明这一点。我们将编写一些代码来创建`图 7-10`中所示的图形。我们还会向控制台窗口写入一些日志信息，以便跟踪事件处理程序的工作量。

**图 7-10.** *网格*

我们将通过使用嵌套循环来绘制矩形行和列以及其中的文本字符串来构建网格效果。在下面的代码中，嵌套循环被突出显示。

```csharp
private void Form1_Paint (object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 创建用于绘制文本字符串的基本对象
    SizeF sizeF = g.MeasureString("Test", this.Font);
    StringFormat sf = new StringFormat();
    sf.LineAlignment = StringAlignment.Center;

    // 设置网格属性
    int cellHeight = (int)sizeF.Height + 4;
    int cellWidth = 80;
    int nbrColumns = 50;
    int nbrRows = 50;

    // 向控制台输出常规信息
}
```



```csharp
Console.WriteLine("-------------------------------------------"); 
Console.WriteLine("e.ClipRectangle = " + e.ClipRectangle); 
Console.WriteLine("需要重绘的单元格如下（全部或部分）：");

// 绘制单元格并将结果输出到控制台
for (int row = 0; row < nbrRows; ++row)
{
    for (int col = 0; col < nbrColumns; ++col)
    {
        Point cellLocation = new Point(col * cellWidth,
            row * cellHeight);
        Rectangle cellRect = new Rectangle(cellLocation.X,
            cellLocation.Y,
            cellWidth, cellHeight);
        if (cellRect.IntersectsWith(e.ClipRectangle))
        {
            Console.WriteLine("行:{0} 列:{1}", row, col);
            g.FillRectangle(Brushes.LightGray, cellRect);
            g.DrawRectangle(Pens.Black, cellRect);
            String s = String.Format("{0},{1}", col, row);
            g.DrawString(s, this.Font, Brushes.Black, cellRect, sf);
        }
        else
        {
            // 不执行任何操作...
        }
    }
}
```

此处，外层循环每次构建一行。对于每一行，内层循环并排构建多个矩形。但这里的关键在于内层循环中的 `if...else` 子句：

```csharp
if (cellRect.IntersectsWith(e.ClipRectangle))
{
    ...
}
else
{
    // 不执行任何操作...
}
```

该子句表明：事件处理器*仅*在矩形与 `ClipRectangle` 的交集非空时才会构建该矩形。换句话说，如果操作系统不会将该矩形的至少一部分渲染到绘图表面，则不会构建该矩形。

![图片 104](img/index-191_1.png)

**172**

第 7 章 ■ 裁剪与失效

要查看此效果，只需运行示例。如果没有 `if...else` 子句，事件处理器需要生成 50 行 50 列——即 2500 个矩形！但由于 `if...else` 子句将每个矩形的预期位置与 `ClipRectangle` 进行比较，代码生成的矩形仅限于那些实际会绘制到可见绘图表面的矩形。控制台窗口中的输出清晰地展示了这一点：

```
e.ClipRectangle = {X=0,Y=0,Width=350,Height=200}
需要重绘的单元格如下（全部或部分）：
行:0 列:0
行:0 列:1
行:0 列:2
行:0 列:3
行:0 列:4
行:1 列:0
行:1 列:1
行:1 列:2
行:1 列:3
行:1 列:4
*<省略...>*
行:11 列:0
行:11 列:1
行:11 列:2
行:11 列:3
行:11 列:4
```

当 `ClipRectangle` 为 350×200 像素时，事件处理器只需绘制前 11 行和前 4 列。这些矩形与 `ClipRectangle` 的（非空）交集即为返回给操作系统进行渲染的图形。如果你调整窗口大小，也会出现同样的情况，你可以亲自尝试一下。

#### 强制重绘整个窗口

有时，窗口的内容决定了当窗口大小改变时，你*希望*重绘*整个*窗口。例如，假设你的窗口包含一个已拉伸以填充客户矩形的位图。这正是我们在第 5 章示例中所做的，如图 7-11 所示（还记得小狗拉玛吗？）。

**图 7-11.** *拉伸的位图*

第 7 章 ■ 裁剪与失效

**173**

在这种情况下，仅靠 `Paint` 事件提供包含部分图形的区域是不够的，因为窗口的任何大小调整都会影响整个客户矩形。相比之下，如果你绘制的不是拉伸图像，那么通过放大窗口来调整大小意味着你只需要绘制新增的区域。相反，你需要能够强制调整大小，从而触发*整个*客户矩形的重绘。

你不能覆盖 `PaintEventArgs.ClipRectangle` 属性，因为它是只读属性。不过，你可以通过将 `Form` 的 `ResizeRedraw` 属性设置为 `true` 来强制完全重绘。为窗体添加一个 `Load` 事件，并在其中设置 `ResizeRedraw` 属性：

```csharp
private void Form1_Load(object sender, System.EventArgs e)
{
    this.ResizeRedraw = true;
}
```

这会导致每次窗口重绘时，`ClipRectangle` 都与客户矩形相同。



`Clipping region painted: {X=0,Y=0,Width=250,Height=200}`

`Clipping region painted: {X=0,Y=0,Width=311,Height=328}`

`Clipping region painted: {X=0,Y=0,Width=433,Height=113}`

`Clipping region painted: {X=0,Y=0,Width=313,Height=303}`

. . .

## 像素级别的裁剪

如你所见，GDI+（以及其他绘图包）实现的裁剪算法的主要目的之一，是支持计算机屏幕上重叠窗口的行为。这一事实强烈影响了裁剪在像素级别的行为方式。

其原因在于，在基于光栅的计算机屏幕上，每个窗口都由一个*完整*像素的阵列组成。每个窗口的每条边都与一行或一列像素的边缘重合，客户矩形的每条边也与一行或一列像素的边缘重合。在窗口边缘或客户矩形边缘处不存在抗锯齿（如第 2 章所述）。

这意味着，在像素级别，你的裁剪区域也由*完整*像素组成。从任何意义上说，它都不是由半像素组成的。换句话说，裁剪区域的边缘不包含部分像素。它也不包含颜色同时受区域颜色和区域外相邻事物颜色影响的像素。

为了说明这一点，我们可以比较几个示例的放大结果。在这两个示例中，我们都将应用抗锯齿。在第一个示例中，我们将从像素级别观察绘制到绘图表面上的裁剪区域：

```
Graphics g = e.Graphics;
g.FillRectangle(Brushes.White, this.ClientRectangle);
g.SmoothingMode = SmoothingMode.AntiAlias;
Rectangle rect = new Rectangle(2, 2, 4, 4);
g.SetClip(rect);
g.FillRectangle(Brushes.Black, this.ClientRectangle);
```

![图 105](img/index-193_1.png)

![图 106](img/index-193_2.png)

**174** 第 7 章 ■ 裁剪与失效

图 7-12 显示了结果。

**图 7-12.** *裁剪矩形：2, 2, 4, 4（带抗锯齿）*

在下一个示例中，我们将查看在开启抗锯齿的情况下绘制到绘图表面上的一个矩形：

```
Graphics g = e.Graphics;
g.FillRectangle(Brushes.White, this.ClientRectangle);
g.SmoothingMode = SmoothingMode.AntiAlias;
Rectangle rect = new Rectangle(2, 2, 4, 4);
g.FillRectangle(Brushes.Black, rect);
```

此示例的结果如图 7-13 所示。

**图 7-13.** *绘制的矩形：2, 2, 4, 4（带抗锯齿）*

第二个示例中抗锯齿的效果很明显，并且与你第 2 章中看到的效果类似。更重要的是，绘制的矩形在矩形边缘处由部分着色的像素组成（如第 2 章所述）。然而，在第一个示例中，抗锯齿设置被忽略了，区域仅由*完整*像素组成。

## 使用失效

广义上讲，有两类情况可能导致你的绘图表面需要重绘：外部影响和内部影响。我们已经讨论了一些外部影响。

**175** 第 7 章 ■ 裁剪与失效

例如，如果用户调整了窗口大小，这是一个应用程序无法控制的操作——用户可以随时更改窗口大小。当这种情况发生时，操作系统会检测到用户的操作并引发一个 `Paint` 事件，然后由应用程序处理该事件。

另一方面，应用程序*内部*也可能发生一些事情，导致你想要重绘图形。例如，如果用户在控件上执行了改变控件状态的操作，比如选中控件内的复选框，你将希望能够重绘控件以反映用户的操作。

在这种情况下，你需要能够从应用程序内部*强制*触发一个 `Paint` 事件。*失效*是一种机制，允许你通过编程方式强制 .NET Framework 引发一个 `Paint` 事件。实际上，你使用失效来告诉 GDI+，窗口或自定义控件的指定部分不再有效，需要重新绘制。

#### 在控件中使用状态

大多数自定义控件都涉及一定量的*状态*——与控件相关的内部数据。例如，带有复选框的控件可能需要能够记录复选框的当前值。它可以通过将值存储在控件内部的成员变量中来实现这一点。当用户选中或取消选中复选框时，控件需要更新内部变量（即更新状态）以反映此更改。

你可以通过多种方式维护控件的状态。你可以将其保存在内部成员变量中、专门设计的数据结构中，甚至保存在一个特殊的状态对象中。

无论你如何在内部存储控件的状态，事实仍然是，状态可能对控件的外观产生重大影响。因此，如果用户执行了改变控件状态的操作，你可能需要考虑这些变化并相应地重绘控件。如前所述，这意味着你必须能够从应用程序内部强制触发一个 `Paint` 事件，而这正是失效的目的。

响应此类操作的最佳方式如下：

1. *更改状态。* 对于复选框，你可能有一个布尔成员变量，其值设置为 `true` 或 `false`，并且在单击复选框时需要更改。
2. *识别*绘图表面上*受状态更改影响*的区域。例如，如果用户单击了复选框，那么你将需要更改复选框的外观。根据控件的具体功能，你可能还需要更新文本或绘图表面的其他区域。
3. 如果步骤 2 中识别的区域当前可见，则*使其失效。* 为此，请使用 `Invalidate` 方法。`Invalidate` 是 `Control` 类的一个方法。由于自定义控件派生自 `Control` 类，因此自定义控件也具有 `Invalidate` 方法。失效区域作为参数传递给此方法。
4. *等待* `Paint` *事件*到达你的自定义控件。裁剪区域将被适当地设置。或者，使用 `Update` 方法强制触发一个 `Paint` 事件。

这种方法有几个优点值得推荐：

**176** 第 7 章 ■ 裁剪与失效

- 它将复选框的*几乎所有*绘制代码整合到一个方法中：`Paint` 事件处理程序。因此，你的代码更简洁、更具模块化，因此更易于维护。这可以说是最重要的优点。
- 在一个复杂的自定义控件中，你可能有许多事件处理程序，它们都需要能够响应用户操作和操作系统操作（包括鼠标、键盘、定时器和其他事件处理程序）来更改控件的状态。这种方法允许你标准化这些事件处理程序更改自定义控件外观的方式。它们都使用相同的方法：更改状态并使其失效。
- 这是开发人员在构建自定义控件时遵循的标准方法。通过遵循此模式，你将确保你的自定义控件更易于维护开发人员理解。你的控件结构不会让他们感到意外。



■**注意** 此处介绍的方法适用于几乎所有事件。唯一的例外是当您实现涉及鼠标拖拽的操作时。在这种情况下，拖拽效果可能会以半透明方式显示在屏幕上。拖拽事件的性质与大多数其他事件不同，因为它不是一个离散事件。如果您在每次鼠标移动时都经历状态更改、失效并等待`Paint`事件的过程，拖拽操作很可能会显得生涩且业余。解决此问题的方法是将绘图代码包含在鼠标移动事件中。通过使用位块传输（`BitBlt`），您可以为拖放操作创建非常精致的外观，类似于 Windows XP 下的文件管理器。您将在第 14 章中了解此技术。

## 失效机制的工作原理

您可以通过调用`Invalidate`方法使窗口失效，该方法由`Control`类实现，因此可通过`Form`类使用（因为`Form`类派生自`Control`类）。

当然，失效仅适用于渲染到屏幕的绘图表面。

其他两种主要的绘图表面——打印机和图像——不需要使用失效机制。打印预览绘图表面虽然渲染到屏幕，但其行为实际上与打印机相同，因此也不使用失效机制。

失效机制的工作原理如下：

- 在应用程序的某个位置，您的代码决定需要更改窗口或自定义控件的内容。然后您调用重载的`Invalidate`方法。如果不带参数调用该方法，则整个控件或窗口都将失效。或者，您可以将矩形或区域传递给`Invalidate`方法，该方法将仅使您指定的区域失效。

- 在您调用`Invalidate`方法后的某个时间点，GDI+ 将向您的窗口或自定义控件发送一个`Paint`事件。您无法保证此`Paint`事件何时会被触发。`Paint`事件可能不会立即触发。如果在失效后您继续执行自己的处理，`Paint`事件将不会触发，直到您通过从当前正在执行的事件中返回来释放控制权。此外，如果您使多个窗口和控件失效，您无法指定`Paint`事件的触发顺序。

- 当`Paint`事件被触发时，GDI+ 会将裁剪区域设置为您失效的区域或区域。如果您同时使多个矩形或区域失效，GDI+ 可能会将它们合并为一个区域，并触发单个`Paint`事件。

- 如果您想*强制*为您的失效触发`Paint`事件，可以通过调用`Form.Update`方法来实现，该方法同样继承自`Control`类。如果您调用`Update`方法，则在`Update`方法返回到调用它的方法之前，将会触发一个`Paint`事件。

- 在许多情况下，与`Paint`事件一起提供的裁剪区域与传递给`Invalidate`方法的矩形或区域相同，除非 GDI+ 将多个失效合并为一个。

请注意，失效使用与裁剪相同的坐标系行为，因此失效发生在像素粒度级别，而非子像素级别。这并不令人惊讶，因为失效依赖于裁剪能力。

#### 更改控件的状态

让我们看一个使用失效的示例。在此示例中，“状态”将由单个变量`strColor`的值组成。为了使该值能够被各种事件处理程序访问，但又不暴露给类外部，我们将其声明为私有成员变量：

```
public partial class Form1 : Form
{
    private string strColor;
```



应用程序的状态需要进行初始化。为此，我们在窗体的 `InitializeComponent` 例程（该方法位于分部类 `Form1` 中）中将值 `red` 赋给字符串 `strColor`：

```
private void InitializeComponent()
{
    ...
    strColor = "red";
}
```

现在，我们的应用程序需要两个事件处理程序。首先，我们需要一个 `Paint` 事件处理程序来在绘图表面上绘制图形。我们还将编写一个 `Click` 事件处理程序。

#### Paint 事件处理程序

我们先编写 `Paint` 事件处理程序。我们将用它来绘制一个交通控制类型的图形，该图形根据 `strColor` 的值显示三个彩色“灯”之一——红色、黄色或绿色。

当我们首次启动应用程序时，红灯将亮起。

`Paint` 事件处理程序中的代码本身并无特别之处。我们使用 C# 的 `switch` 语句来检测 `strColor` 的值并绘制正确的灯。我们还将 `ClipRectangle` 的尺寸输出到控制台窗口，因为稍后我们会用到这个信息：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 将裁剪矩形的尺寸报告到控制台
    Console.WriteLine("e.ClipRectangle = " + e.ClipRectangle);

    // 绘制轮廓
    g.FillRectangle(Brushes.Black, 10, 10, 50, 150);
    g.DrawEllipse(Pens.White, 15, 15, 40, 40);
    g.DrawEllipse(Pens.White, 15, 60, 40, 40);
    g.DrawEllipse(Pens.White, 15, 105, 40, 40);

    // 使用应用程序状态 (strColor) 来绘制
    // 三个灯中的恰好一个
    switch(strColor)
    {
        case "red":
            g.FillEllipse(Brushes.Red, 15, 15, 40, 40);
            break;
        case "yellow":
            g.FillEllipse(Brushes.Yellow, 15, 60, 40, 40);
            break;
        case "green":
            g.FillEllipse(Brushes.Green, 15, 105, 40, 40);
            break;
        default:
            g.FillEllipse(Brushes.Red, 15, 15, 40, 40);
            break;
    }
}
```

图 7-14 显示了启动应用程序时的效果。顶部的灯显示为红色。

![Image 107](img/index-198_1.png)

**图 7-14.** *一个交通灯控件*

#### Click 事件处理程序

现在，`Click` 事件将强制改变应用程序的状态。`Click` 事件处理程序将检查 `strColor` 的当前值，并将其更改为不同的值。

```
private void Form1_Click(object sender, System.EventArgs e)
{
    // 通过改变 strColor 的值来更改应用程序状态
    switch(strColor)
    {
        case "red":
            strColor="yellow";
            break;
        case "yellow":
            strColor="green";
            break;
        default:
            strColor="red";
            break;
    }
```

当然，一旦我们更改了状态（通过改变 `strColor` 的值），绘图表面上显示的图形就不再与应用程序的状态对应。例如，当 `Click` 事件导致 `strColor` 的值从红色变为黄色时，绘图表面本身需要重绘以反映这一变化：我们需要显示黄灯而不是红灯。

为此，我们使需要重绘的绘图表面区域失效。之后某个时刻会触发一个 `Paint` 事件，但为了强制触发 `Paint` 事件，我们在调用 `Invalidate` 方法之后紧接着调用 `Update` 方法：

```
    // 使包含交通灯的区域失效
    this.Invalidate(new Rectangle(10, 10, 50, 150));
}
```

每次我们点击窗口，状态都会改变。矩形区域被标记为无效，`Paint` 事件被触发，窗口被重新绘制以反映控件的状态。图 7-15 显示了交通灯的三种状态。

![Image 108](img/index-199_1.png)
![Image 109](img/index-199_2.png)
![Image 110](img/index-199_3.png)

**图 7-15.** *交通灯的三种状态*

#### 裁剪矩形

这里需要注意的最终行为是，当窗口首次绘制时，裁剪矩形与客户区矩形大小相同。但每当我们更改状态时，我们只使包含交通灯图形的小矩形失效：`this.Invalidate(new Rectangle(10, 10, 50, 150));`

因此，当 `Paint` 事件运行时，裁剪矩形被设置为失效的区域，并且这是窗口中*唯一*被重绘的部分。你可以在控制台窗口的输出中看到这一点：

```
e.ClipRectangle = {X=0,Y=0,Width=120,Height=180}
e.ClipRectangle = {X=10,Y=10,Width=50,Height=150}
e.ClipRectangle = {X=10,Y=10,Width=50,Height=150}
e.ClipRectangle = {X=10,Y=10,Width=50,Height=150}
```

### 一些裁剪技巧

有些应用程序的裁剪算法非常简单。它们可能只需要偶尔设置一个或两个裁剪矩形。其他应用程序则要复杂得多。根据我的经验，如果正在开发的应用程序或自定义控件需要更复杂的裁剪方案，使用以下技术将有助于构建更易于维护的应用程序：

-   将裁剪区域作为窗口状态的一部分进行存储，例如存储在私有成员变量中，而不是存储在 `Paint` 事件中。这使得任何事件处理程序或辅助函数在必要时都能访问和更改裁剪区域。这也有助于未来的维护程序员识别裁剪算法。这种技术意味着你倾向于只使用 `CombineMode` 枚举中的 `Replace` 成员。
-   当你需要修改裁剪区域时，修改状态变量，然后在绘制之前显式地替换裁剪区域。
-   当你创建一个复杂的控件，其绘图操作分布在许多方法中时，让每个方法在开始绘制之前设置其裁剪区域。换句话说，不要让方法对存储在状态中的裁剪区域值做出假设。设置裁剪区域是一项廉价的操作；它只需要很少的处理时间。即使你不必要地多次设置相同的裁剪区域，由此带来的代码清晰度也足以弥补处理时间的轻微增加。

### 总结

第 6 章阐述了区域的概念。在本章中，我们重点讨论了裁剪区域，即绘图表面上绘图操作的效果实际可见的区域。我们探讨了裁剪区域的两个重要应用。

首先，我们研究了如何像使用模板一样应用裁剪区域，从而创建裁剪效果。在这种应用中，你通过编程方式控制裁剪区域，使用 `Graphics` 对象的方法和属性（例如 `Clip` 属性和 `SetClip` 方法）。

你可以使用 `Rectangle`、`RectangleF`、`Graphics`、`GraphicsPath` 或 `Region` 对象来设置裁剪区域。你还可以使用标准的集合代数运算来组合裁剪区域：`Complement`、`Exclude`、`Intersect`、`Union` 或 `Xor`。

其次，你了解到当触发 `Paint` 事件时，事件处理程序并*不总是*需要重新生成整个绘图表面。事件处理程序会以 `PaintEventArgs.ClipRectangle` 的形式接收到关于需要重绘多少绘图表面的信息。

在事件处理程序内部，你可以选择忽略此信息；但有时，可以利用 `ClipRectangle` 信息来最小化事件处理程序需要完成的工作量，从而提高事件处理程序的效率。

`ClipRectangle` 是一个重要的工具。我们研究了在不同情况下请求的 `ClipRectangle` 的尺寸，特别是在控件被渲染到屏幕上的窗口时：

-   有时，`ClipRectangle` 与客户区矩形相同。例如，当应用程序首次绘制绘图表面时就会发生这种情况。它必须生成足够的图形来填充客户区矩形。



# 裁剪与失效

- 如果用户调整窗口大小，操作系统会比较旧窗口大小和新窗口大小。如果新尺寸比旧尺寸更长和/或更宽，生成的客户区矩形将暴露绘图表面上之前未暴露的区域。由于操作系统不知道在这些区域中渲染什么，它会在应用程序上触发一个`Paint`事件。它传递一个`ClipRectangle`，告诉事件处理程序绘图表面的哪个区域需要重新生成。`ClipRectangle`将是包含缺失信息的最小可能矩形。

- 如果用户用另一个窗口遮挡了窗口的一部分，然后再次显示它，操作系统需要重绘被遮挡的部分。同样，它会触发一个`Paint`事件，传递一个`ClipRectangle`，该矩形对应于绘图表面上被遮挡的部分（这是唯一需要重绘的部分）。

- 如果应用程序的状态发生变化（例如，由于用户的鼠标或键盘事件），并且这需要在控件的外观中反映出来，你需要一种方法来让控件重绘。你可以通过使用失效（`invalidation`）从应用程序内部以编程方式强制触发`Paint`事件。你可以使整个绘图表面失效，或者仅使受状态变化影响的区域失效。失效区域的尺寸通过`ClipRectangle`传回`Paint`事件，因此只有失效区域被重绘。

---

**182**

# 第 7 章 ■ 裁剪与失效

我们还简要了解了如何在控件中使用状态。最好将状态保存在类的成员变量中。这样可以使应用程序代码更加模块化，绘图代码被隔离在`Paint`事件处理程序中（有一个例外：`mousemove`事件），因此代码更易于维护。

在下一章中，我们将离开区域的主题，转而讨论另一个重要工具：变换。

---

# 第 8 章 ■ 变换

在本章中，我们将探讨 GDI+如何实现一个高级且重要的图形工具：变换。变换是一种工具，你可以使用它将一个转换（或一组转换）应用于所有绘图操作。当某个变换生效时，它会影响所有绘图操作——绘制文本、绘制线条、绘制和填充形状。变换也应用于图形路径和区域。

例如，你可以在一个需要用户放大和缩小技术绘图的应用程序中使用变换。你可以通过在绘图前应用缩放变换来实现这种效果。当用户放大和缩小时，你可以更改在设置变换时应用的缩放因子。

虽然在自定义控件开发中不常使用变换，但在某些情况下它们非常有用。事实上，在第 13 章中，你将看到如何将变换与其他技术结合使用，来构建一个比标准.NET Windows Forms 滚动控件功能更强大的滚动控件。

本章涵盖以下主题：

- 坐标系和转换
- 如何使用 GDI+中可用的方法实现缩放、平移、旋转和倾斜变换
- 自定义控件开发者何时会发现变换有用

首先，让我们识别不同类型的变换及其实际效果。

## GDI+中的变换类型

在 GDI+中，当你对绘图表面应用变换时，它会应用于所有后续的绘图操作。当每个绘图操作执行时，GDI+通过将当前变换应用于该操作来改变绘图操作的结果。

为了理解 GDI+变换的类型，我们从窗口中绘制的正常（未变换）字母*A*开始，如图 8-1 所示。

**183**

![Image 111](img/index-203_1.png)

![Image 112](img/index-203_2.png)

![Image 113](img/index-203_3.png)

**184**

第 8 章 ■ 变换

**图 8-1.** *未变换的字母 A*

在 GDI+中，有四种基本的变换类型：

- **缩放变换：** 这种变换类型会改变结果的大小。因此，如果你应用一个增大后续绘图操作尺寸的缩放变换，那么绘制字母*A*的结果看起来会更大，如图 8-2 所示。

**图 8-2.** *缩放变换*

- **平移变换：** 这种变换类型的效果是将后续操作的结果向左或向右、向上或向下移动指定的距离。因此，如果你对绘图表面应用一个向下和向右平移的变换，然后绘制字母*A*，结果可能如图 8-3 所示。

**图 8-3.** *平移变换*

- **旋转变换：** 这种变换类型的效果是围绕指定点将元素旋转指定的角度。图 8-4 显示了一个示例（尽管，正如你稍后将看到的，这个示例并不像看起来那么简单）。

![Image 114](img/index-204_1.png)

![Image 115](img/index-204_2.png)

第 8 章 ■ 变换

**185**

**图 8-4.** *旋转变换*

- **倾斜变换：** 这种变换类型让我想起漫画家如何通过绘制向后倾斜的汽车来传达汽车快速行驶的图像。在数学上，倾斜是一种将矩形变成平行四边形的变换。图 8-5 显示了与字母*A*相同的示例。

**图 8-5.** *倾斜变换*

这些是我们在本章中将使用的四种基本变换类型。稍后，我们将深入探讨每种操作的具体细节，但首先，我们需要回到坐标的主题，以理解 GDI+中的不同坐标系。

### 坐标系与变换

我们在第 2 章中首次讨论绘图表面时，已经详细讨论过坐标系。你已经看到了坐标系在文本、字体和图像处理中的影响，并且在打印时它也非常重要，正如你将在第 9 章中学到的。

实际上，GDI+有三种你必须了解的坐标系：

- **世界坐标系：** 世界坐标系是你在应用程序中引用的坐标系。每当你向任何绘图函数传递坐标时，你都是以世界坐标系来表达这些坐标。你应用的任何变换都会将你的坐标从世界坐标转换为页面坐标。

- **页面坐标系：** 页面坐标系的配置决定了你绘图的单位。它的原点位于客户区的左上角。默认情况下，你以像素为单位表达页面坐标。如果你将页面的度量单位从像素改为，例如，英寸，则会进行此转换以得到设备坐标。

- **设备坐标系：** 设备坐标系基于像素坐标，与页面坐标一样，这些坐标相对于客户区的左上角（或页面的可打印区域的左上角）。

因此，当 GDI+输出到设备（如屏幕）时，会发生两次坐标转换：一次是*世界变换*，它将世界坐标转换为页面坐标；另一次是*页面变换*，它将页面坐标转换为设备坐标。

**186**

第 8 章 ■ 变换

你可能正在绘制一个非常复杂的图表，你希望它在绘制得非常小的时候看起来可以接受（也许使用抗锯齿），并且你也希望当放大绘图以填满一个大窗口时，它看起来也很好。为了促进这两种情况，坐标通常在世界坐标系中以浮点精度表示。



默认情况下，页面坐标系的度量单位是 `Pixel`（像素），如第 2 章所述，这是制作自定义控件最实用的单位。然而，对于其他应用场景，例如编写绘制工程图的代码，你可能希望使用像素以外的单位来表达坐标。如果将页面坐标系设置为其他值——例如 `Inch`（英寸）、`Millimeter`（毫米）或 `Document`（文档）——那么你的坐标将分别以相应的度量单位（英寸、毫米或 1/300 英寸）来表示。

*设备坐标*系统始终基于像素。这与 GDI+ 中所有绘图表面都基于光栅这一事实相关。

本章将重点介绍世界变换，这是一种可以执行平移、缩放、旋转和错切操作的机制。

> **注意** 页面变换通过 `Graphics` 类的 `PageUnit` 和 `PageScale` 属性来指定。`PageUnit` 属性在我们讨论文本和字体时已经介绍过，并将在第 9 章中再次详细讨论。

### 世界变换

当设置了世界变换后，它将应用于随后在绘图表面上绘制的所有项目。在本章的大部分内容中，我们将使用 `Graphics` 类提供的某些便捷方法，这些方法能帮助你执行最常见的变换。不过，值得牢记的是，在底层，你实际上是在操作一个 `Matrix` 对象。当你调用设置变换的方法时，这些方法会创建并初始化一个 `Matrix` 对象，该对象驱动实际的变换。这些方法被称为*便捷方法*，因为调用它们比直接设置 `Matrix` 对象要容易得多。

表 8-1 展示了我们将在本章中使用的便捷方法。

**表 8-1.** *变换方法*

| 方法 | 描述 |
| --- | --- |
| `ScaleTransform` | 对世界变换应用缩放。 |
| `TranslateTransform` | 对世界变换应用平移（水平和/或垂直位移）。 |
| `RotateTransform` | 对世界变换应用绕点 (0, 0) 的旋转，旋转角度以度为单位指定。 |
| `MultiplyTransform` | 将一个变换 `Matrix` 对象追加到世界变换中。这意味着，如果已存在一个变换，使用 `MultiplyTransform` 方法会将指定的变换追加到现有变换之后。 |
| `ResetTransform` | 将变换重置为单位矩阵。这意味着没有任何变换生效。这基本上会清除所有现有的世界变换。 |

![Image 116](img/index-206_1.png)

第 8 章 ■ 变换

**187**

`Matrix` 对象定义了一种称为*仿射*变换的变换，这种变换能保持共线性，即平行线在变换后始终保持平行。在 GDI+ 中，无论你设置哪种类型的变换——缩放、平移、错切等——它都是仿射变换。我们没有任何方法来进行其他类型的变换。

#### 缩放变换

缩放变换允许你应用一个水平缩放因子和一个垂直缩放因子。例如，如果应用的缩放因子是 1.0，则不进行缩放。如果缩放因子是 0.5，则后续元素将缩放为原来的一半大小。如果缩放因子是 2.0，则元素将以两倍大小绘制。

下面是一个简单的 `Paint` 事件处理程序，其中包含演示缩放变换的代码：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 首先，绘制一个未缩放的矩形和圆形
    g.DrawRectangle(Pens.Black, 10, 10, 50, 50);
    g.DrawEllipse(Pens.Black, 10, 10, 10, 10);

    // 现在应用缩放变换
    // 这将使后续操作在水平方向上缩放 2 倍
    // 在垂直方向上缩放 3 倍
    g.ScaleTransform(2.0f, 3.0f);

    // 现在绘制相同的矩形和圆形，
```


```csharp
// 但应用了缩放变换
g.DrawRectangle(Pens.Black, 10, 10, 50, 50);
g.DrawEllipse(Pens.Black, 10, 10, 10, 10);
```

运行此示例时，结果如图 8-6 所示。

**图 8-6.** *使用 ScaleTransform*

此示例包含四个绘图操作，它们之间由一个变换方法调用分隔。前两个绘图操作在绘图表面上绘制一个正方形和一个圆形。调用这两个绘图操作时，未指定任何变换，因此 GDI+ 采用默认的世界变换。换句话说，它将世界坐标系直接映射到页面坐标系，将世界坐标系中的 `(0, 0)` 映射到页面坐标系中的 `(0, 0)`，并且不应用任何缩放、平移或剪切变换效果。结果就是你在图 8-6 中看到的“自然”正方形和圆形。

然后我们应用 `ScaleTransform` 方法并再次绘制相同的对象。这次，变换的效果是缩放矩形和圆形的尺寸（X 方向加倍，Y 方向增加两倍）。圆形在变换后变成了椭圆。请注意，它还缩放了用于绘制形状的笔的宽度。

你也可以使用 `ScaleTransform` 方法产生镜像效果。你将在本章后面的“变换与矩阵”部分了解其工作原理。

#### 平移变换

在自定义控件的开发中，平移变换可能是最常见的类型。编辑控件、网格控件、虚拟空间以及许多其他类型的自定义控件都有可能使用它。

通过平移变换，你可以沿 X 和/或 Y 方向应用偏移。正值会将后续的图形操作向下和向右移动。例如，如果你从点 `(10, 10)` 开始绘制一条线，并应用了 `X = 5`、`Y = 10` 的平移变换，那么这条线实际上会在像素 `(15, 20)` 处绘制。

考虑以下代码：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Font f = new Font("Times New Roman", 24);
    // 在表面上绘制文本
    g.DrawString("Translation", f, Brushes.Black, 0, 0);
    // 将文本水平平移 150 像素，垂直平移 75 像素
    g.TranslateTransform(150, 75);
    // 绘制平移后的文本
    g.DrawString("Translation", f, Brushes.Black, 0, 0);
}
```

这会产生一个窗口，其中单词 *Translation* 在不同位置被写了两次，如图 8-7 所示，图中还添加了一些注释来说明平移的工作原理。

![Image 117](img/index-208_1.png)

**图 8-7.** *使用 TranslateTransform*

从数学上讲，平移移动了绘图操作所关联的原点。实际上，应用平移变换意味着绘图表面的原点 `(0, 0)` 已从客户矩形的左上角移动，向右移动了 `delta X = 150` 像素，向下移动了 `delta Y = 75` 像素。绘图操作沿平行于原始坐标轴的轴进行定向（因为我们只应用了平移，没有应用旋转或剪切）。

请记住，GDI+ 会依次将当前世界变换应用于每个绘图操作，将世界坐标转换为页面坐标。因此，对于这里的*第一个*绘图操作（没有显式定义世界变换），GDI+ 采用默认行为——将世界坐标系直接映射到页面坐标系——从而将单词 *Translation* 如实地放置在客户区域左上角附近。

然后，接下来的调用应用了一个平移的世界变换（水平方向 150 像素，垂直方向 75 像素）：

```csharp
g.TranslateTransform(150, 75);
```

因此，第二个绘图操作的页面坐标（相对于客户区域左上角的原点）被修改了此偏移量，第二次 `DrawString` 调用产生的文本远离了角落。换句话说，我们可以说：

`X(页面坐标) = X(世界坐标) + delta X`

`Y(页面坐标) = Y(世界坐标) + delta Y`

使用平移变换的主要原因是你想要创建一个虚拟空间。通过以适当的方式应用平移变换，你的绘图代码无需知道它正在虚拟空间中绘图。这简化了你的绘图代码。

#### 累积变换与非累积变换

如果你应用多个变换，它们会产生累积效果。将 `Paint` 事件中的代码替换如下：

![Image 118](img/index-209_1.png)

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    for (int i = 1; i <= 5; ++i)
    {
        // 首先，使用当前平移绘制一个矩形
        g.DrawRectangle(Pens.Black, 10, 10, 30, 50);
        // 向现有变换添加一个平移
        g.TranslateTransform(2, 10);
    }
}
```

运行此示例时，它会生成一系列大小相同但位置不同的矩形，如图 8-8 所示。

**图 8-8.** *累积变换*

如果你希望以非累积的方式应用变换，可以调用 `ResetTransform` 方法：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, ClientRectangle);
    // 首先，在不平移的情况下绘制一个椭圆
    g.DrawEllipse(Pens.Black, 20, 20, 30, 50);
    // 水平方向平移 -15 像素
    g.TranslateTransform(-15, 0);
    g.DrawEllipse(Pens.Black, 20, 20, 30, 50);
    // 重置变换
    // 垂直方向平移 30 像素
    g.ResetTransform();
    g.TranslateTransform(0, 30);
    g.DrawEllipse(Pens.Black, 20, 20, 30, 50);
}
```

这会得到你所期望的结果，如图 8-9 所示。

![Image 119](img/index-210_1.png)

**图 8-9.** *使用 ResetTransform*

第一个椭圆如实地绘制在 `(20, 20)` 处，而第二个椭圆向左平移了 15 像素。然后，在应用向下平移之前，我们将世界变换重置为默认值。因此，此示例中的两个变换不是累积的。

#### 旋转变换

通过旋转变换，你可以按顺时针方向应用旋转，角度以度为单位。*旋转中心*是坐标系的*当前*原点。

要查看这一点，请运行以下代码：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Font f = new Font("Times New Roman", 24);
    // 在表面上绘制文本
    g.DrawString("Rotation", f, Brushes.Black, 0, 0);
    // 将文本旋转 45 度
    g.RotateTransform(45);
    // 绘制旋转后的文本
    g.DrawString("Rotation", f, Brushes.Black, 0, 0);
}
```

图 8-10 显示了结果，并添加了一些注释来说明旋转的工作原理。

![Image 120](img/index-211_1.png)

**图 8-10.** *使用 RotateTransform*

在这里，变换的效果是旋转绘图操作所参照的绘图表面（包括坐标轴和所有内容）。


##### 旋转与复合变换

由于旋转变换是围绕*当前*原点（默认情况下为左上角）进行的，因此在本示例中，旋转后的`DrawString`方法绘制的文本字符串在客户矩形中仅部分可见。然而，在图 8-4 前面展示的旋转示例中，字母*A*是围绕原点以外的点旋转的，这样它就不会被旋转出窗口。为了实现这一点，我稍微取巧了一下。实际上，图 8-4 中的字母*A*既进行了平移*又*进行了旋转。这正好引出了组合不同变换的主题。

#### 复合变换

正如您所料，连续执行任意数量的变换，使它们累积成一个（可能非常复杂的）世界变换，在技术上没有任何问题。然而，需要注意的一点是，变换是不可交换的（用数学术语来说）。这意味着应用两个变换的顺序很重要。例如，如果您先应用平移再应用旋转，其结果将与先应用旋转再应用平移的结果不同。

为了了解其工作原理，让我们从一个 X 轴平移后接顺时针 45 度旋转开始：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Font f = new Font("Times New Roman", 24);

    // Draw text to the surface
    g.DrawString("Translate then Rotate", f, Brushes.Black, 0, 0);

    // Translate the text 150 pixels horizontally
    g.TranslateTransform(150, 0);

    // Rotate the text 45 degrees clockwise
    g.RotateTransform(45);

    // Draw the transformed text
    g.DrawString("Translate then Rotate ", f, Brushes.Black, 0, 0);
}
```

绘图表面的原点被水平移动，然后操作所依据的坐标轴被旋转，如图 8-11 所示。

**图 8-11.** *先平移，再旋转*

现在，让我们以相反的顺序执行相同的变换，即颠倒变换调用的顺序：

```csharp
// Draw text to the surface
g.DrawString("Rotate then Translate", f, Brushes.Black, 0, 0);

// Rotate the text 45 degrees clockwise
g.RotateTransform(45);

// Translate the text 150 pixels horizontally
g.TranslateTransform(150, 0);

// Draw the transformed text
g.DrawString("Rotate then Translate ", f, Brushes.Black, 0, 0);
```

如图 8-12 所示，这次平移是沿着旋转后的坐标轴进行的。

**图 8-12.** *先旋转，再平移*

结果明显不同，这表明在累积变换时，您需要注意应用变换的顺序。

为了结束本节，让我们编写一个小示例，它可能会引发您对自定义控件的一些思考。按如下方式修改项目的`Load`事件：

```csharp
private void Form1_Load(object sender, System.EventArgs e)
{
    this.ResizeRedraw = true;
}
```

添加一个`Paint`事件，并按如下方式修改它：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Font f = new Font("Times New Roman", 16);

    for (float angle = 0; angle < 360; angle += 45)
    {
        g.ResetTransform();
        g.TranslateTransform(ClientRectangle.Width/2,
            ClientRectangle.Height/2);
        g.RotateTransform(angle);
        g.DrawString("Hello, World", f, Brushes.Black, 50, 0);
    }
}
```

每次执行循环中的代码时，变换都会被重置，然后执行水平和垂直平移，接着进行旋转。运行该示例时，您应该会看到如图 8-13 所示的结果。

**图 8-13.** *旋转的文本*

#### 变换与矩阵

正如本章前面所述，我们刚刚使用的便捷方法掩盖了`Matrix`类的使用。值得花点时间详细说明矩阵如何用于实现变换。当然，如果您乐于使用便捷方法，或者今天不想进行数学探索，可以随意跳过本节。但是，一如既往，最好对幕后发生的事情有所了解。此外，这将有助于您理解下一节讨论的反射和剪切变换。

如您之前所见，在 X 轴的平移下，世界变换为：
`X(页面坐标) = X(世界坐标) + delta X`

类似地，缩放操作可以这样理解：
`X(页面坐标) = X(世界坐标) × 缩放因子`

旋转则更为复杂：
`X(页面坐标) = X(世界坐标) × cosine(角度) + Y(世界坐标) × sine(角度)`
`Y(页面坐标) = –X(世界坐标) × sine(角度) + Y(世界坐标) × cosine(角度)`

累积变换显然涉及通过这些公式进行计算并合并项。很明显，这很快就会变得非常复杂，而矩阵代数是处理这种情况的最简单方法。

省略矩阵形成的数学推导，我们可以使用以下表达式来表示这种情况。它展示了如何通过应用矩阵乘法，根据点的原始坐标计算其最终（变换后的）X 和 Y 坐标：

这里，`X`和`Y`代表原始坐标，3×3 矩阵包含了执行世界变换所需的所有信息，而`X`和`Y`是变换后的页面坐标。

> **注意** 这里我使用了矩阵乘法。在矩阵乘法中，计算此表达式中`X`的公式是`X = (X × L) + (X × L) + (X × T)`。`Y`使用涉及矩阵第二列的类似公式计算，结果中的第三个坐标 1 使用矩阵的第三列计算。

在矩阵内部，`L`变量代表变换的线性部分（包含缩放和旋转所需的信息），而`T`变量包含平移所需的任何信息。请注意，3×1 矩阵中的 1 是一个虚拟坐标，它使得平移分量可以包含在一个矩阵中。由于在 GDI+中，我们只关心仿射变换，因此第三列包含数字[0 0 1]。

如您在第五章中所见，单位矩阵（表示没有效果的变换）的主对角线为 1，其他位置为 0，如图 8-14 所示。

**图 8-14.** *单位矩阵*

现在，当使用一个新的`Graphics`类时，世界变换实际上应用了使用单位矩阵的变换。换句话说，页面坐标与世界坐标相匹配。此外，`ResetTransform`方法将变换重置为单位矩阵，从而清除所有生效的世界变换。

实际上，`Graphics`类的`Transform`属性是一个`Matrix`对象，并通过使用我们讨论过的便捷方法来设置。

> **注意** 您可以直接设置`Graphics`类的`Transform`属性。如果您感兴趣，请参阅`Graphics`类的文档。

继续我们对矩阵主题的探讨，让我们考虑在缩放操作中使用负值会发生什么。下一节的标题可能会给您一些提示。

#### 反射变换

正如本章前面所述，`ScaleTransform`方法也可用于反射。



例如，如果你正在使用 GDI+ 构建一个儿童绘图程序，你可能希望具备向前和向后绘制花朵的能力，以增加多样性。反射变换正好可以满足你的需求。

请考虑以下代码：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Font f = new Font("Times New Roman", 24);
    // 将文本水平平移 175 像素，垂直平移 50 像素
    // 并在绘图表面上绘制文本
    g.TranslateTransform(175, 50);
    g.DrawString("Reflection", f, Brushes.Black, 0, 0);
    // 使用负值缩放文本
    g.ScaleTransform(-1, 1);
    // 绘制平移后的文本
    g.DrawString("Reflection", f, Brushes.Black, 0, 0);
}
```

![Image 125](img/index-217_1.png)
![Image 126](img/index-217_2.png)

**198** 第 8 章 ■ 变换

此处进行平移是为了方便，它将原点移动到点 (175, 50)。特别要注意，平移操作将 Y 轴从其原始位置向右移动了 175 像素。

*缩放*的变换矩阵如图 8-15 所示。

**图 8-15.** *反射变换矩阵*

因此，我们的变换可以用以下公式表示：所以，当 Y 轴位置保持不变时，X 轴的值被取反，因此变换后的文本从右向左书写。其效果是在 Y 轴上进行反射，如图 8-16 所示。

**图 8-16.** *反射后的文本*

#### 剪切变换

当飞机遇到风切变时，它正在穿过一个高度层，在该高度层上，飞机上方的风速与下方的风速不同。在这种情况下，飞机会经历升力的急剧增加或减少，从而产生剧烈的颠簸或下沉。

![Image 127](img/index-218_1.png)

**199** 第 8 章 ■ 变换

剪切变换是指绘图表面顶部的“风”以与底部“风”不同的速率吹动像素。你会得到一种效果，即绘制的图形看起来向前或向后倾斜。

这种变换并不常见，因此 `Graphics` 类中没有便捷的方法来轻松应用它。但是，`Matrix` 类中有一个便捷方法。该类位于 `System.Drawing.Drawing2D` 命名空间中，因此在尝试此示例时，首先要做的是将其添加到你的文件中：

```
using System.Drawing.Drawing2D;
```

然后，按如下方式修改 `Paint` 事件：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, ClientRectangle);
    Matrix m = new Matrix();
    // 以下方法调用在矩阵中设置剪切。
    // 第一个参数是 X 方向的剪切因子。
    // 第二个参数是 Y 方向的剪切因子。
    m.Shear(.6f, 0);
    g.DrawRectangle(Pens.Black, 10, 10, 50, 50);
    g.MultiplyTransform(m);
    g.DrawRectangle(Pens.Black, 70, 10, 50, 50);
}
```

> **注意** 示例中最后的 `DrawRectangle` 调用只是为了方便将矩形绘制在不同的位置。

运行此示例时，输出结果如图 8-17 所示。

**图 8-17.** *剪切变换*

`Shear` 方法有效地设置了一个如图 8-18 所示的矩阵。

![Image 128](img/index-219_1.png)

**200** 第 8 章 ■ 变换

**图 8-18.** *剪切变换矩阵*

这给出了如下形式的变换：

因此，经过剪切变换后，点的 X 坐标取决于其原始 X 坐标以及其与 Y 轴的原始距离——距离越大，X 方向的偏移就越大。

这段小代码引入了出色的 `MultiplyTransform` 方法。此方法将一个变换 `Matrix` 对象附加到世界变换中。在这种情况下，现有的变换是单位矩阵，因此此方法是一种便捷的方式，允许创建的 `Matrix` 对象提供世界变换。

### 为什么变换不应用于无效化和裁剪操作

变换不应用于无效化或裁剪操作。这些操作始终基于设备坐标，而不是页面坐标或世界坐标。另一种解释这种动态的方式如下：

-   作为绘图表面的 `Graphics` 对象在每次引发 `Paint` 事件时都会重新创建。你通过调用 `Graphics` 对象上的方法来设置变换，如果你想在多个 `Paint` 事件中应用特定的变换，则必须将该变换作为窗口或控件状态的一部分保留下来，并在每次执行 `Paint` 事件处理程序时重新应用它。变换状态不会在 `Paint` 事件之间保留。

-   你经常需要在 `Paint` 事件处理程序之外的其他事件处理程序（例如鼠标事件处理程序）中使矩形和区域无效。在这种情况下，作为绘图表面的 `Graphics` 对象甚至尚未实例化。

-   使部分像素无效或对其进行裁剪实际上没有意义，而如果你使用世界坐标进行无效化或裁剪，你经常会遇到这种情况。

在调用 `Invalidate` 方法时指定的矩形或区域不会被变换，也无法对其进行变换。无效化后，你将收到一个 `Paint` 事件以及一个 `Graphics` 对象。你可以对绘图表面应用变换，但无效区域不会随着你应用变换而改变。

**201** 第 8 章 ■ 变换

### 变换与自定义控件

在第 13 章中，我们将在构建滚动控件的背景下重新讨论变换的主题。然而，可以公平地说，在构建网格控件、文本框控件、按钮控件、滑块控件、条形图、折线图等时，变换并不常用。

话虽如此，以下是一些你可能需要使用变换的场景：

-   如果你正在构建一个具有任意方向平移功能的图表控件，你可以使用平移变换，这样就不需要更改绘制图表元素的位置坐标。

-   如果你正在构建一个允许用户放大或缩小的绘图自定义控件，你可以使用缩放变换来更改自定义控件的视图。

-   在许多情况下，.NET Framework 自带的打印预览功能足以满足你的需求。但是，如果你有一些额外的需求，需要构建自己的打印预览对话框，你可以使用变换来实现平移和缩放功能。

-   如果你正在构建一个自定义时钟控件，或者一个自定义温度刻度盘控件，你可能会使用旋转变换。

### 总结

在本章中，你了解了如何应用全局变换，该变换将世界坐标转换为页面坐标。在幕后，全局变换通过矩阵应用，但出于构建自定义控件的目的，你无需过多关注矩阵。相反，你可以使用一些便捷方法来轻松设置你的变换。



# 绘图操作与变换总结

总而言之，当你执行绘图操作时，传递给绘图操作的坐标是浮点数，并以世界坐标系表示。`GDI+` 随后会对该绘图操作应用任何世界变换。接着，如果页面坐标系设置为 `Pixel` 以外的度量单位，`GDI+` 会将其转换为像素。这是一个基于页面坐标系度量单位和绘图表面分辨率（`DPI`）的缩放操作。

需要注意的是，变换不适用于裁剪失效区域。当你使一个矩形（或区域）失效时，你指定的是底层绘图表面上的像素坐标。这些坐标以设备坐标系表示。

具体来说，在本章中，你了解了如何执行允许缩放、平移和旋转的变换。此外，我们还探讨了如何（谨慎地并按适当顺序）使用这些操作来产生累积效果。我们还涉及了变换背后的矩阵乘法原理，并利用这些知识来帮助理解反射和剪切变换。

最后，我提出了一些在自定义控件开发中可能用到变换的领域。

在下一章中，我们将继续讨论打印这一主题。你将看到将图形发送到打印机与发送到屏幕时遇到的异同之处。

## 第 9 章：打印

应用程序提供某种将数据或结果打印到打印机的功能非常普遍；在许多情况下，这是应用程序的关键部分。例如，想象一下，试图推销一款没有打印功能的文字处理器或电子表格。你认为能卖出多少份？

到目前为止，本书中的示例都集中在屏幕绘图上。事实证明，在某种程度上，打印绘图的一般原则是相同的。你仍然使用 `Graphics` 对象来表示绘图表面，并使用其方法和属性来执行绘图操作。但当然，屏幕和打印机之间有许多差异。

当你绘制要在屏幕上显示的自定义控件时，你需要确保像素的颜色完全符合你的要求。这对于包含水平线和垂直线的控件尤其重要，因为你不想造成一条线超出或刚好未达到与其垂直的线的情况。在打印时，你对此的关注度会稍低一些，因为打印机的分辨率通常高于屏幕。

因此，本章将较少关注如何绘制单个项目的细节，而更多地关注如何操作和编写各种打印相关事件的处理程序。

Windows 提供了许多与打印相关的功能，这些功能与 `GDI+` 关系不大（例如用户如何选择要打印的页面范围、设置纸盒或纸槽、在打印时显示状态栏等）。本章将主要关注 API 中与将打印机用作绘图表面相关的部分。这包括更改其尺寸、方向或分辨率；以及获取绘图表面的可打印区域。此外，你将了解如何编写一套*单一*的代码，在*屏幕和*打印页面上绘制你想要的内容，以及如何在屏幕上创建打印预览所涉及的内容。

我们的第一个示例可能是最简单的打印程序。它只显示一个字符串和一个矩形，并允许用户将它们打印在一页上。然后，我们将扩展该示例，使其打印输出分布在两页上。接下来，我们将研究图形单位，并开发一个使用图形单位在纸上绘制正确尺寸标尺的应用程序。



最后，我们将考察打印机和打印预览对话框的绘图表面度量指标。在此过程中，你还会看到如何通过编程方式操控打印对话框的基本功能，从而了解如何弹出一个允许用户选择打印机、选择打印页面等的对话框。

## 第 9 章：打印

本章涵盖以下主题：

- 如何处理打印机的分辨率、色彩及页面物理设置等能力
- 如何让应用程序用户像打印文字处理文档或电子表格时一样，选择各种打印机和页面选项
- 如何控制多页打印

我们首先回顾用户在选择打印文档时通常期望发生的情况。

### 打印流程

在探讨如何通过编程控制打印功能之前，有必要回顾一下用户通常期望看到的功能。通常，在支持打印的应用程序中，用户可以选择三个菜单项：

- **页面设置：** 当用户选择此选项时，应用程序会显示一个页面设置对话框。该对话框允许用户选择各种选项（如页边距大小、横向或纵向打印模式等）。弹出页面设置对话框的模块会将对话框的结果保存在一个`PageSettings`对象中。
- **打印：** 当用户选择此选项时，应用程序会显示一个打印机选择对话框。用户选择所需的打印机并单击“确定”。然后，应用程序会使用页面设置开始打印过程。
- **打印预览：** 当用户选择此选项时，应用程序会使用已应用的默认或自定义页面设置打开打印预览对话框。

如果你的应用程序支持打印，通常需要符合用户的预期，因此你需要提供这三个菜单选项。幸运的是，微软通过提供多个.NET Framework 类简化了这一任务，这些类实现了与这些任务相关的大部分样板代码。这些类能够存储打印机设置、显示标准的页面设置和打印对话框，以及显示打印预览。

通常，使用这些类时，你唯一需要自行实现的功能是告诉计算机具体要打印什么的代码。

### GDI+ 中的打印相关类

大多数 GDI+ 打印相关类位于 `System.Drawing.Printing` 命名空间中，并在 `System.Drawing.dll` 程序集中实现。然而，一些表示对话框或窗体的类位于 `System.Windows.Forms` 命名空间和 `System.Windows.Forms.dll` 程序集中。

在编写打印代码时，你会用到许多类。这里，我们将简要回顾 GDI+ 中六个特别重要的主要类：其中三个是对话框，另外三个控制打印过程本身。表 9-1 列出了这些类及其简要描述。

**表 9-1.** *打印相关类*

| 命名空间 | 类 | 描述 |
| --- | --- | --- |
| `System.Windows.Forms` | `PageSetupDialog` | 表示页面设置对话框。包含允许你通过编程控制页边距、页面方向、各种页面设置以及打印机设置的属性（参见 `PageSettings` 和 `PrinterSettings` 类）。 |
| `System.Windows.Forms` | `PrintDialog` | 表示打印对话框，在打印前立即显示。包含允许你通过编程控制打印机设置（参见 `PrinterSettings` 类）以及其他各种打印功能的属性。 |
| `System.Windows.Forms` | `PrintPreviewDialog` | 表示打印预览对话框。允许你通过编程控制打印预览功能，例如放大缩小、滚动等。 |
| `System.Drawing.Printing` | `PageSettings` | |



##### 封装与单个打印页面相关的特性

`PageSetupDialog` 封装了与单个打印页面相关的特性，这些特性可能因页面而异。它是 `PageSetupDialog` 类的子级，因为我们通常使用该对话框来控制页面属性。

`System.Drawing.Printing`

## `PrinterSettings`

`PrinterSettings` 封装了指定打印机的某些特性，例如打印机是否为彩色打印机、是否支持横向模式等。它是 `PageSetupDialog` 和 `PrintDialog` 类的子级，因为我们通常使用这些对话框来控制页面属性。除非你正在执行特殊的打印实现（例如强制输出到特定打印机），否则你不需要使用此类。

`System.Drawing.Printing`

## `PrintDocument`

`PrintDocument` 在内存中封装了一个打印文档。你可以使用此对象将输出发送到“打印”或“打印预览”对话框。

# 文档如何被打印或打印预览

在本节中，我们将回顾当用户选择打印或打印预览时，从程序的角度来看实际发生的情况。我们将首先介绍打印。

##### 用户选择打印时会发生什么

打印过程本身通常由 `PrintDocument` 类控制。在你的代码中，你可以通过调用 `PrintDocument.Print` 方法来调用打印过程（即将文档发送到打印机进行打印）。这就是用户在“打印”对话框中单击“确定”后你要执行的操作。`Print` 方法通过引发一系列事件来控制打印。

你的应用程序需要为其中部分或全部事件提供事件处理程序。事件顺序如下：

1.  引发 `BeginPrint` 事件。你的应用程序的 `BeginPrint` 事件处理程序应执行打印开始时所需的任何特殊处理。

2.  引发 `QueryPageSettings` 事件。此事件的事件处理程序应对仅与该页面相关的打印机设置进行任何必要的更改。

3.  调用 `PrintPage` 事件。这可以说是所有这些事件中最重要的一个。此事件的处理程序应执行页面的实际打印。`PrintPage` 事件类似于 `Paint` 事件，但有两个重要区别。首先，`Paint` 事件处理程序接收类型为 `PaintEventArgs` 的参数，而 `PrintPage` 事件处理程序期望接收类型为 `PrintPageEventArgs` 的参数。此 `PrintPageEventArgs` 对象包含有关要打印页面的额外信息。其次，与 `PrintPageEventArgs` 对象关联的 `Graphics` 对象将被初始化为指向打印机。因此，`Graphics` 对象代表的是*打印机*绘图表面，而不是屏幕绘图表面。除了打印之外，`PrintPage` 事件处理程序还应根据是否还有页面需要打印，将 `PrintPageEventArgs.HasMorePages` 属性设置为 `true` 或 `false`。

4.  如果 `PrintPageEventArgs.HasMorePages` 被设置为 `true`（从 `PrintPage` 事件处理程序返回时），`PrintDocument` 类将返回去引发 `QueryPageSettings` 事件（步骤 2），然后是 `PrintPage` 事件（步骤 3）。此循环将持续进行，直到 `HasMorePages` 被设置为 `false`。显然，这意味着你的代码需要独立跟踪 `PrintPage` 被调用的次数，以确定正在打印的是哪一页，并相应地自定义你的打印代码。

5.  最后，调用 `EndPrint` 事件以在打印完成时执行任何必要的清理工作。

在本章中，我们将主要使用 `PrintPage` 事件。在本章后面，我们将通过一个涉及 `QueryPageSettings` 事件处理程序的示例进行练习，但我们不会使用 `BeginPrint` 或 `EndPrint`。尽管如此，了解这些事件的存在，以便在需要时使用它们，还是很有用的。

##### 用户选择打印预览时会发生什么

打印预览的过程与打印过程非常相似，但有一两个不同之处。

`PrintPreviewDialog` 有一个 `Document` 属性，你可以将其设置为引用控制应用程序中打印的 `PrintDocument` 对象。

在打印预览的情况下，该过程通过调用 `PrintPreviewDialog` 对象的 `ShowDialog` 方法来启动，这将导致显示“打印预览”对话框。相比之下，在打印的情况下，你使用 `PrintDialog` 对象的 `ShowDialog` 方法来显示“打印”对话框，然后当用户在此对话框中单击“确定”以调用 `PrintDocument.Print` 方法时，打印过程*本身*才开始。

在内部，`PrintPreviewDialog.ShowDialog` 方法将导致针对所包含的 `PrintDocument` 对象引发相同的事件序列。但是，它将确保 `Graphics` 对象被初始化为将输出发送到*打印预览*窗口，而不是打印机。这意味着你通常可以完全重用*相同*的绘图代码来打印和打印预览文档。

# 如何使用打印类

既然我们已经从程序的角度回顾了打印过程，让我们看看主要的打印类通常是如何使用的。

在实现菜单项事件处理程序的类（通常是主 `Form` 类）中，你声明一个 `PageSettings` 成员变量。此变量将存储应用程序的当前页面设置。

“页面设置”菜单项的事件处理程序首先创建一个 `PageSetupDialog` 对象来表示该对话框。你将对象的 `PageSettings` 属性分配给你的 `PageSettings` 成员变量，并在对话框中使用存储的页面设置。你通过调用其 `ShowDialog` 方法来显示该对话框。

“打印”菜单项的事件处理程序首先创建一个 `PrintDocument` 对象来表示该对话框。然后，它向该对象注册一个或多个事件处理程序（至少，必须为 `PrintPage` 事件注册一个事件处理程序）。你将 `PrintDocument` 对象的 `DefaultPageSettings` 属性分配给你的 `PageSettings` 成员变量，以便（开始时）对话框使用存储在状态中的页面设置。然后，`PrintPage` 事件处理程序使用 `PrintDialog.ShowDialog` 方法弹出一个“打印”对话框，如果用户在该对话框中单击“确定”，则启动打印过程。在本章中，我们将详细探讨 `PrintDialog` 类。

以类似的方式，“打印预览”菜单项的事件处理程序创建一个 `PrintDocument` 类的实例，并向该对象注册一个或多个事件处理程序（同样，至少必须为 `PrintPage` 事件注册一个事件处理程序）。同样，你将 `PrintDocument` 对象的 `DefaultPageSettings` 属性分配给你的 `PageSettings` 成员变量，以便（开始时）对话框使用存储在状态中的页面设置。然后，`PrintPage` 事件处理程序使用 `PrintPreviewDialog.ShowDialog` 方法弹出一个“打印预览”对话框。

正如我们讨论过的，`PrintPage` 事件处理程序将获得一个 `Graphics` 对象作为方法的参数，并且它可以使用此对象在绘图表面上进行绘制。当 .NET Framework 准备好让事件在打印页面上绘制时，它将引发此事件。在返回之前，此事件处理程序可以确定是否还有更多页面需要打印，并向其调用者指示这一点。应用程序必须使用自己的算法以及对其打印内容的了解来确定是否需要打印更多内容。如果应用程序指示还有更多页面，则会再次引发 `PrintPage` 事件。如果它指示没有更多页面，则打印过程终止，并且不会再次引发 `PrintPage`。

打印预览过程使用与打印过程相同的事件。如果你编写应用程序时使代码行为正确，无论绘图表面的分辨率如何，你的打印代码也将服务于打印预览功能。

![图片 129](img/index-226_1.png)



### 一个简单的打印示例

现在你已经了解了 GDI+ 中提供打印功能集的六个类，我们将构建一个小型应用程序来实际体验它们。我们的应用程序名为 `SimplePrintingExample`，它将简单地显示一些文本和一个方框，如图 9-1 所示。不过，新增的功能是，该应用程序还允许用户将窗体的内容打印到打印机，并在打印预览对话框中查看。

**图 9-1.** *简单打印应用程序*

#### 设置 Windows 应用程序

首先，我们在 Visual Studio .NET 中创建一个 C# Windows 应用程序。在 `InitializeComponent` 例程中（或者如果你愿意，也可以在 Design 视图中），将窗体的背景色设置为 `SystemColors.Window` 颜色。在大多数机器上，这看起来是白色（不过如果你设置了非默认的颜色方案，可能会有所不同）。你也可以在此处设置窗口文本：

```
private void InitializeComponent()
{
    ...
    this.BackColor = System.Drawing.SystemColors.Window;
    this.Text = "SimplePrintingExample";
}
```

现在为窗体的 `Paint` 事件添加一个事件处理程序，并添加以下代码：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    PaintDocument(g);
}
```

第 9 章 ■ 打印

**209**

绘制操作本身是在一个名为 `PaintDocument` 的新辅助方法中完成的，我们接下来将定义它。将这段代码提取到另一个方法中的原因是，我们可以在打印*和*绘制到屏幕时都调用它：

```
private void PaintDocument(Graphics g)
{
    g.PageUnit = GraphicsUnit.Point;

    // 在绘图表面上绘制一些项目
    g.DrawString("Simple Printing Sample",
        this.mainTextFont,
        Brushes.Black,
        new Rectangle(10, 20, 180, 30));

    g.DrawString("This text and the box appear on the screen " +
        "and can be printed too!",
        this.subTextFont,
        Brushes.Black,
        new Rectangle(30, 50, 150, 50));

    g.DrawRectangle(Pens.Blue,
        new Rectangle(new Point(10, 100), new Size(100, 50)));
}
```

如你所见，这段代码只是绘制了两个文本字符串和矩形。它需要 `Form` 类的两个 `Font` 成员变量，我们也将定义它们：

```
public partial class Form1 : Form
{
    private Font mainTextFont = new Font("Times New Roman", 14);
    private Font subTextFont = new Font("Times New Roman", 12);
```

唯一值得注意的另一点是，我们在上面的 `PaintDocument` 例程中更改了页面单位：

```
g.PageUnit = GraphicsUnit.Point;
```

将此属性设置为 `GraphicsUnit.Point` 意味着测量将以打印点（1/72 英寸）为单位。默认情况下，所有测量都以像素为单位，但如果我们这样做，矩形在打印时几乎肯定会显得太小，因为打印机上的一个像素占据的面积远小于屏幕上的一个像素。通过将页面单位设置为 `Point`，我们将确保在从屏幕切换到打印机时，测量单位保持相似。现在不必过于担心这个问题；我们将在本章后面的“测量单位”部分更详细地探讨页面单位。

通过这些代码更改，`SimplePrintingExample` 程序将能够运行并正确显示在屏幕上。但是，它还没有任何打印功能，因此我们接下来需要添加它。

#### 添加打印事件和菜单处理程序

首先，我们需要在代码中引用适当的命名空间。

![Image 130](img/index-228_1.png)

**210**

第 9 章 ■ 打印

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
using System.Drawing.Printing;
```

接下来，使用 Visual Studio .NET 的 Design 视图编辑器添加一个包含页面设置、打印预览和打印菜单选项的文件菜单，如图 9-2 所示。

**图 9-2.** *设置菜单*

使用这些项目的属性窗口，将它们分别命名为 `menuFilePageSetup`、`menuFilePrintPreview` 和 `menuFilePrint`。

同时为这些菜单项添加事件处理程序。我们将这些处理程序分别命名为 `menuFilePageSetup_Click`、`menuFilePrintPreview_Click` 和 `menuFilePrint_Click`。

现在让我们为这三个事件处理程序构建代码。

##### 页面设置菜单事件处理程序

让我们从查看页面设置事件处理程序开始。回想一下，这需要显示一个标准的页面设置对话框，并保存用户选择的任何首选项。首先，我们需要在 `Form1` 类中有一个新的成员变量（一个 `PageSettings` 对象）来保存已保存的设置。

```
public partial class Form1 : Form
{
    private Font mainTextFont = new Font("Times New Roman", 14);
    private Font subTextFont = new Font("Times New Roman", 12);
    private PageSettings storedPageSettings;
```

现在，让我们继续编写事件处理程序的代码。

```
private void menuFilePageSetup_Click(object sender, System.EventArgs e)
{
    try
    {
```

![Image 131](img/index-229_1.png)

第 9 章 ■ 打印

**211**

```
        PageSetupDialog psDlg = new PageSetupDialog();

        // 如果从未创建过 PageSettings 对象，则创建一个
        if ( this.storedPageSettings == null )
            this.storedPageSettings = new PageSettings();

        // 显示对话框
        psDlg.PageSettings = this.storedPageSettings;
        psDlg.ShowDialog();
    }
    catch(Exception ex)
    {
        MessageBox.Show( ex.Message );
    }
}
```

这段代码应该相当不言自明。我们实例化一个 `PageSetupDialog` 对象，并将其 `PageSettings` 属性设置为引用已存储的设置。然后我们调用其 `ShowDialog` 方法将对话框显示在屏幕上。这就是我们需要做的全部工作。

在此阶段，你可以运行程序并检查其是否正常工作。选择菜单中的页面设置选项，你应该会看到页面设置对话框，如图 9-3 所示，其中显示了默认设置。（对话框中显示的示例页面是 Microsoft 提供的固定示意图；它不是使用你的任何代码绘制的。）

**图 9-3.** *页面设置对话框*

**212**

第 9 章 ■ 打印

##### 打印事件处理程序

接下来，我们将实现打印菜单处理程序。

```
private void menuFilePrint_Click(object sender, System.EventArgs e)
{
    try
    {
        PrintDocument pd = new PrintDocument();
        pd.PrintPage +=
            new PrintPageEventHandler( this.PrintPageEventHandler );

        // 如果用户设置了页面设置，则在打印文档中设置该属性
        if ( this.storedPageSettings != null )
            pd.DefaultPageSettings = this.storedPageSettings;

        PrintDialog dlg = new PrintDialog();
        dlg.Document = pd;
        DialogResult result = dlg.ShowDialog();

        if (result == System.Windows.Forms.DialogResult.OK)
            pd.Print();
    }
    catch ( Exception ex )
    {
        MessageBox.Show( ex.Message );
    }
}
```

在这个事件处理程序中，首先我们实例化一个将控制打印的 `PrintDocument` 对象。我们将负责打印每一页的处理程序附加到 `PrintDocument` 的 `PrintPage` 事件上。在本例中，该处理程序也称为 `PrintPageEventHandler`。（我们还没有构建它，但马上就会构建。）

接下来，我们将 `PrintDocument` 的 `DefaultPageSettings` 属性设置为引用我们的 `storedPageSettings` 成员对象，该对象保存了用户已存储的任何设置。然后我们实例化一个 `PrintDialog` 对象，将其设置为引用新创建的 `PrintDocument`，并调用其 `ShowDialog` 方法。这将导致显示标准的打印对话框。

当用户在打印对话框中单击“确定”时，文档将被打印。在打印过程中，系统会重复引发 `PrintPage` 事件，因此我们需要编写相应的事件处理程序（我们的 `PrintPageEventHandler` 例程）。代码如下所示：

```
protected void PrintPageEventHandler( Object obj, PrintPageEventArgs ev )
{
    Graphics g = ev.Graphics;
    PaintDocument(g);
    ev.HasMorePages = false;
}
```

![Image 132](img/index-231_1.png)

第 9 章 ■ 打印

**213**



# 注意此事件处理程序将`PrintPageEventArgs`作为参数。如前所述，该类与`PaintEventArgs`类似，但包含与打印相关的额外信息。

我们最关心的是布尔属性`HasMorePages`，它用于确定是否再次触发`PrintPage`事件。对于此特定文档，只需打印一页，因此我们将此属性设置为`false`。

除此之外，此事件处理程序看起来与原始的`Paint`事件处理程序非常相似：它调用`PaintDocument`方法来显示文本和矩形。其真正巧妙之处在于，系统会确保提供给事件处理程序的`Graphics`对象已设置为将所有绘制操作定向到*打印机*而非屏幕。因此，我们只需调用`PaintDocument`方法，无需担心绘制操作的结果将去向何处。

**注意** 在此简单示例中，我们使用同一例程`PaintDocument`进行打印和绘制。之所以能够这样做，是因为我们的应用程序非常简单。它只有一页，并且我们希望打印的文档与屏幕上的窗体看起来相同。然而，在实践中，打印和绘制之间会存在差异。特别是对于较长的文档，在绘制到屏幕时，您使用滚动条仅打印适当的部分；而在打印时，您只需一次打印一页。这些差异可能意味着您需要编写单独的方法来绘制到屏幕和打印。

#### 打印对话框

图 9-4 显示了我们的应用程序显示的打印对话框。它应该看起来非常熟悉。

**图 9-4.** *打印对话框*

请注意，默认情况下，用户仅打印文档中选定内容的选项是禁用的。对于我们的示例，保持这种状态是合理的，因为无论如何只有一页，并且没有供用户选择屏幕区域的机制。如果您愿意，可以通过在显示对话框之前分别将`PrintDialog.AllowSomePages`和`PrintDialog.AllowSelection`属性设置为`true`来启用这些控件。

##### 打印预览事件处理程序

现在，让我们来看一下打印预览事件处理程序。此事件处理程序与打印事件处理程序非常相似。两个差异在以下代码中突出显示。

```
private void menuFilePrintPreview_Click(object sender, System.EventArgs e)
{
    try
    {
        PrintDocument pd = new PrintDocument();
        pd.PrintPage +=
            new PrintPageEventHandler( this.PrintPageEventHandler );
        // 如果用户设置了页面设置，则在打印文档中设置该属性
        if ( this.storedPageSettings != null )
            pd.DefaultPageSettings = this.storedPageSettings;
        PrintPreviewDialog dlg = new PrintPreviewDialog();
        dlg.Document = pd;
        dlg.ShowDialog();
        // 没有单独的打印命令。
        // 预览对话框显示打印预览
    }
    catch ( Exception ex )
    {
        MessageBox.Show( ex.Message );
    }
}
```

我们实例化一个`PrintPreviewDialog`对象，而不是`PrintDialog`对象。此外，我们通过其`ShowDialog`方法将文档直接发送到打印预览对话框，而不是等待打印对话框的结果，然后将文档发送到打印机。

##### 打印预览对话框

当我们打开打印预览对话框时，会看到文档的预览，如图 9-5 所示。Microsoft 提供的`PrintPreviewDialog`类非常复杂。我们无需自行进行任何编程；它为用户提供了执行多种操作的能力，包括以下内容：

- 直接从打印预览对话框打印到打印机。
- 放大或缩小文档。
- 如果放大到足够近，可以在文档中平移。



# 打印与多页打印

##### 选择显示页数

- 选择同时显示的页数（1、2、3、4 或 6）。对话框顶部有五个按钮用于此操作，如图 9-5 所示。（如果选择显示的页数超过文档实际页数，对话框将仅显示可用页面。）
- 直接跳转到特定页面。

**图 9-5.** *打印预览对话框*

#### 打印到多页

`SimplePrintingExample`程序演示了如何触发与打印相关的事件，以及如何通过为`PrintPage`事件提供事件处理程序来执行打印和打印预览。然而，它有一个过于简化的方面：它只打印到一页。

在现实世界中，应用程序的打印输出更可能占用多页。

因此，在本节中，我们将进一步开发`SimplePrintingExample`，使其输出分布在两页上，从而说明如何控制*多页打印*。我们将其重命名为`MultiPagePrintingExample`并进行一些修改。

### `currentPage`变量

首先，我们在`Form1`类中添加一个成员变量。该变量将存储在任何打印作业中当前打印到哪一页的计数。

```csharp
public partial class Form1 : Form
{
    private Font mainTextFont = new Font("Times New Roman", 14);
    private Font subTextFont = new Font("Times New Roman", 12);
    private PageSettings storedPageSettings;
    uint currentPage;
}
```

**216**

第 9 章 ■ 打印

##### 修订后的打印和打印预览事件处理程序

在“文件 ➤ 打印”菜单选项点击事件的事件处理程序中，我们初始化该变量以指示第 1 页：

```csharp
private void menuFilePrint_Click(object sender, System.EventArgs e)
{
    try
    {
        this.currentPage = 1;
        PrintDocument pd = new PrintDocument();
        pd.PrintPage +=
            new PrintPageEventHandler( this.PrintPageEventHandler );

        // 如果用户设置了页面设置，则在打印文档中设置该属性
        if ( this.storedPageSettings != null )
            pd.DefaultPageSettings = this.storedPageSettings;

        PrintDialog dlg = new PrintDialog();
        dlg.AllowSomePages = true;
        dlg.Document = pd;
        DialogResult result = dlg.ShowDialog();
        if (result == System.Windows.Forms.DialogResult.OK)
            pd.Print();
    }
    catch ( Exception ex )
    {
        MessageBox.Show( ex.Message );
    }
}
```

请注意，我们还将`PrintDialog`对象的`AllowSomePages`属性设置为`true`，以允许用户选择仅打印部分页面。

我们还需要在打印预览事件处理程序中初始化页面，如下所示：

```csharp
private void menuFilePrintPreview_Click(object sender, System.EventArgs e)
{
    try
    {
        this.currentPage = 1;
        PrintDocument pd = new PrintDocument();
        // ... 其余代码
    }
}
```

### 修订后的`PrintPage`事件处理程序

打印的内容不再与屏幕上显示的内容完全相同：屏幕同时显示文本和矩形，但在打印时，它们出现在不同的页面上。因此，我们无法再将两种场景的绘制代码合并。相反，我们需要在`PrintPage`事件处理程序中编写单独的绘制代码，以检测当前页面并做出相应响应。具体做法如下：

第 9 章 ■ 打印

**217**

```csharp
protected void PrintPageEventHandler( Object obj, PrintPageEventArgs ev )
{
    Graphics g = ev.Graphics;
    g.PageUnit = GraphicsUnit.Point;

    switch (currentPage)
    {
        case 1:
            g.DrawString("Simple Printing Example",
                this.mainTextFont,
                Brushes.Black,
                new Rectangle(10, 10, 180, 30));
            g.DrawString("This text and the box appear on the screen " +
                "and can be printed too!",
                this.subTextFont,
                Brushes.Black,
                new Rectangle(30, 40, 150, 50));
            ev.HasMorePages = true;
            ++currentPage;
            break;
        case 2:
            g.DrawRectangle(Pens.Blue,
                new Rectangle(new Point(10, 90), new Size(100, 50)));
            ev.HasMorePages = false;
            break;
        default:
            Debug.Assert(false);
            break;
    }
}
```

请注意，对于`Debug.Assert`方法，您需要添加对`System.Diagnostics`命名空间的引用：

```csharp
using System;
using System.Drawing;
using System.Drawing.Printing;
using System.Diagnostics;
```

要理解我们在这里所做的工作，值得将此代码与`SimplePrintingExample`应用程序中的`PaintDocument`和`PrintPageEventHandler`方法进行比较。此例程包含这两个方法中的部分代码，以及一些新代码。

我们检索用于打印或打印预览的`Graphics`对象，并将页面单位设置为`Point`。接下来根据正在打印的页面执行不同操作：

- 如果`currentPage`为 1，我们绘制文本，然后递增`currentPage`，以便下次调用`PrintPageEventHandler`时它具有正确的值。
- 如果`currentPage`为 2，我们绘制矩形，并将`PrintPageEventArgs`的`HasMorePages`属性设置为`false`，以确保不再触发`PrintPage`事件。

![Image 134](img/index-236_1.png)

**218**

第 9 章 ■ 打印

请注意，`PrintPageEventArgs`对象本身不存储任何关于要打印页面的记录。（如果它能存储，那就太好了，因为这样我们就不需要在代码中单独维护这个记录。）`PrintPageEventArgs`对象只能指示是否还有更多页面需要打印。

另外请注意，此`PrintPageEventHandler`例程仍然相当不灵活，因为我们确定恰好有两页。在更复杂的应用程序中，您需要编写在运行时*检查*正在打印的数据的代码，以确定应打印多少页以及每页应打印什么内容。这取决于每页可以打印多少数据，而这又取决于打印机设置（页面大小、边距等）。您将在本章后面的“打印度量”部分看到如何访问这些数据。通过稍微修改示例，您可以使应用程序打印任意数量的页面。

图 9-6 显示了`MultiPagePrintingExample`应用程序显示的“打印预览”对话框示例。在此图中，我选择了显示四页，但程序已正确检测到（通过重复触发`PrintPage`事件）只有两页需要打印。

**图 9-6.** *两页的打印预览*

### 度量单位

在本节中，我们将更深入地研究度量单位。这实际上是页面变换和世界坐标系这一更大主题的一部分，该主题在第 8 章中介绍过。这里，我们将结合打印来研究度量单位。

第 9 章 ■ 打印

**219**

### 绘制与打印度量

默认情况下，在响应`Paint`事件进行绘制时，图形单位设置为确保形状和图像的绘制度量以像素为单位（尽管对于文本字体并非如此，您将在本节中看到）。例如，以下代码将显示一个 100 像素 x 100 像素的正方形：

```csharp
private void PaintDocument(Graphics g)
{
    // ...
    g.PageUnit = GraphicsUnit.Pixel; // 可以省略此行，因为 Pixel 是默认值
    Rectangle cr = new Rectangle(new Point(10, 90), new Size(100, 100));
    g.DrawRectangle(Pens.Blue, cr);
}
```

使用像素作为度量单位对于在*屏幕*上显示通常非常方便，因为像素是可以在屏幕上绘制的最小单位。例如，通过将水平或垂直线的线宽指定为整数像素，您知道您指定的线宽可以精确绘制，从而在屏幕上产生清晰的图像，且无需抗锯齿。



# 打印与测量单位

不幸的是，在*打印*时，使用像素作为尺寸度量单位会引发问题，因为打印机上的一个像素比屏幕上的像素小得多。在屏幕上，根据显示器分辨率的不同，上述代码会绘制出一个边长约为 1 英寸的正方形。但许多打印机的分辨率超过 1000 DPI（每英寸点数，即每英寸的像素数量）。如果使用上述代码在打印机上打印一个正方形，该正方形的边长仍然是 100 像素，但在分辨率为 1200 DPI 的打印机上，这个边长将小于 0.1 英寸！因此，如果使用像素作为度量单位，编写一个打印输出与屏幕显示图形完全一致的应用程序会变得非常困难。

幸运的是，我们可以通过设置`Graphics.PageUnit`属性来解决这个问题。

#### 设置 `Graphics` 对象的 `PageUnit` 属性

`Graphics.PageUnit` 属性允许你使用在屏幕和打印机上大致保持不变的度量单位。你可以将其设置为 `GraphicsUnit` 枚举（属于 `System.Drawing` 命名空间）中表 9-2 列出的任何值。

**表 9-2.** *`Graphics.PageUnit` 值*

| 值          | 含义                                                                 |
|-------------|----------------------------------------------------------------------|
| `Pixel`     | 图像可分解的最小单位；在显示设备上通常为 1/96 英寸，在打印机上为 1/300 到 1/1000 英寸或更小 |
| `Inch`      | 一英寸                                                                |
| `Display`   | 1/96 英寸                                                              |
| `Point`     | 打印机传统使用的标准点，等于 1/72 英寸                                   |
| `Document`  | 1/300 英寸                                                             |
| `World`     | 由 `Graphics` 对象的全局变换确定的单位                                  |

以下代码将绘制一个边长约为 1 英寸的正方形，无论它是绘制到屏幕还是打印机：

```csharp
private void PaintDocument(Graphics g)
{
    ...
    g.PageUnit = GraphicsUnit.Inch;
    RectangleF cr = new RectangleF(new Point(0.4f, 0.9f), new Size(1.0f,1.0f));
    g.DrawRectangle(Pens.Blue, cr);
}
```

该矩形将位于距左上角水平约 0.4 英寸、垂直约 0.9 英寸的位置。请注意，由于我们使用的是英寸，因此需要以小数形式表示度量值，从而需要使用 `RectangleF` 对象而非 `Rectangle` 对象。

一个令人遗憾的异常情况是，屏幕测量并不总是精确无误。默认情况下，所有屏幕分辨率都被定义为 96 DPI（你可以在 Windows 桌面“属性”对话框的“设置”选项卡中，通过单击“高级”按钮进行确认）。然而，不同显示器的尺寸各异，因此它们并不总是能精确显示每英寸 96 像素。

因此，这种测量只是近似值。另一方面，计算机能够查询打印机的精确 DPI，因此打印页面上的测量值通常能与指定值完全一致。

在三个独立的应用场景中，你需要特别关注 `Graphics` 对象的 `PageUnit` 属性：绘制线条和填充形状时、绘制文本时以及绘制图像时。

#### 绘制线条和填充形状的单位

传递给绘制方法的坐标以 `PageUnit` 属性的单位为准。如前所述，`PageUnit` 的默认设置为 `GraphicsUnit.Display`。默认情况下，所有坐标都以 1/96 英寸为单位表示。

一个可能不那么显而易见的问题是：笔的宽度也以相同的单位表示。如果使用笔宽为 1，则意味着笔宽为 1/96 英寸。如果你的打印机分辨率为 300 DPI，那么笔的宽度大约为 3 个像素。

#### 绘制文本的单位

对于 `Font` 对象，`Font.Unit` 属性是使用该字体绘制文本时的 `GraphicsUnit`。

这意味着你可以使用一种比例尺来绘制线条和填充形状，而使用另一种比例尺来绘制文本。因此，你可以设想一种方法，在由 `Graphics.PageUnit` 存储的单位所表示的位置上绘制一些文本，尽管所绘制文本的实际大小是基于 `Font.Unit` 中存储的单位。

`Font.Unit` 的默认值是 `GraphicsUnit.Point`，定义为 1/72 英寸。如果你将 `Graphics.PageUnit` 属性保持为 `GraphicsUnit.Display`，并将 `Font.Unit` 属性保持为 `GraphicsUnit.Point`，那么你就可以准确预测绘图操作对绘图表面的影响。

或者，你也可以将 `Graphics.PageUnit` 属性设置为 `GraphicsUnit.Inch`，同时将 `Font.Unit` 属性也设置为 `GraphicsUnit.Inch`。在这种情况下，所有操作都使用相同的度量单位，这可能会简化你的绘图代码。如果使用这种技术，有一点需要记住：笔的宽度也将以英寸为单位表示。如果你创建一支宽度为 1 的笔，这意味着你的笔将有 1 英寸宽！不过，这很容易纠正，因为你可以将笔宽表示为浮点数。如果将笔宽设置为 1/96，你将得到与将 `Graphics.PageUnit` 保持为 `GraphicsUnit.Display` 时相同的结果。

#### 绘制图像的单位

绘制图像时，你需要根据 `Graphics.PageUnit` 来指定目标矩形。这意味着 GDI+ 几乎肯定需要对图像进行缩放。

#### 使用英寸进行绘制

在本节中，我们将开发一个名为 `RulerPrintingExample` 的示例应用程序，该程序演示了如何使用 `Inch` 作为图形度量单位。以下是使用此技术时需要执行的操作。

- 将 `Graphics.PageUnit` 属性设置为 `GraphicsUnit.Inch`。我们在打印和绘制到屏幕时都进行此设置。
- 将笔宽设置为 1/96 英寸。如前所述，在打印时，这与将 `Graphics.PageUnit` 属性设置为 `GraphicsUnit.Device` 时使用笔宽为 1 的效果几乎相同。但是，由于屏幕被定义为具有 96 DPI 的分辨率，因此这会创建一支宽度恰好为 1 像素的笔。这消除了任何锯齿的可能性；或者，如果开启了抗锯齿功能，这也消除了抗锯齿伪影的可能性。

此示例实际上绘制了一把标尺，它在窗口中绘制或打印到页面时看起来大致相同。我说“大致”是因为，如前所述，取决于你的显示器，屏幕上的测量值可能不完全准确，尽管打印副本上的测量值是准确的。

此示例的代码与之前的 `SimplePrintingExample` 几乎相同。实际上，唯一的区别在于 `PaintDocument` 方法的实现：

```csharp
private void PaintDocument( Graphics g )
{
    g.PageUnit = GraphicsUnit.Inch;
    g.SmoothingMode = System.Drawing.Drawing2D.SmoothingMode.AntiAlias;
    float offset = .75f;
    Pen p = new Pen(Color.Black, 1.0f / 96.0f);
    for (float rule = 0; rule <= 5.0f; rule += .25f)
    {
        float x = offset + rule;
        float len;
        if (rule == (int)rule)
        {
            String s = ((int)rule).ToString();
            len = 0.5f;
            System.Drawing.Font f =
                new Font( "Times New Roman", 0.25f, GraphicsUnit.Inch );
            StringFormat sf = new StringFormat();
            sf.Alignment = StringAlignment.Center;
            RectangleF mr = new RectangleF(x - .25f, 1.5f, .5f, f.Height);
            g.DrawString( s, f, Brushes.Black, mr, sf );
        }
        else if (rule * 2 == (int)(rule * 2))
            len = 0.375f;
        else
            len = 0.25f;
        g.DrawLine(p, x, .75f, x, .75f + len);
    }
}
```

运行 `RulerPrintingExample` 应用程序后，标尺将显示在窗口中，如图 9-7 所示。

**图 9-7.** *屏幕上的可打印标尺*

打印预览结果如图 9-8 所示。

**图 9-8.** *标尺的打印预览*

## 打印度量

我们使用术语*打印度量*来描述决定打印机实际打印文档方式的数据。它包括诸如*打印机分辨率*（我们讨论过的 DPI 值）、*纸张尺寸*和页面*方向*等度量值。



有时在准备文档进行打印或打印预览的代码中，能够读取某些度量值是很重要的。你可以使用这些度量值来决定如何打印页面内容。例如，如果你正在编写用于打印大型电子表格或文档的代码，就需要使用纸张尺寸来精确计算一页能容纳多少文本，从而确定分页位置以及需要打印的页数。

某些度量值可以在“页面设置”对话框中更改，这些值通过`PageSettings`对象获取。其他度量值则传递给`PrintPage`事件处理程序，并通过`PrintPageEventArgs`对象获取。还有一些度量值直接从提供的`Graphics`对象本身获得。

我们将这些度量值分为两组：与**打印机**相关的度量值，以及与**打印页面**相关的度量值。表 9-3 显示了打印机度量值，表 9-4 显示了打印页面度量值。

**表 9-3.** *打印机度量值*

| 度量值 | 描述 |
| --- | --- |
| `PageSettings.PaperSize` | 此属性返回一个`PaperSize`对象，其属性（`Height`、`Width`、`Kind`和`PaperName`）告诉我们打印机声称将打印的纸张类型。尺寸（`Height`和`Width`）的单位是 1/100 英寸。`Height`属性指的是纸张的长边（因此，这些尺寸不受页面方向在纵向和横向之间切换的影响）。 |
| `PageSettings.PrinterResolution` | 此属性返回一个`PrinterResolution`对象，其属性（`Kind`、`X`和`Y`）描述了打印机的分辨率。`Kind`属性返回`PrinterResolutionKind`枚举（`High`、`Medium`、`Low`、`Custom`或`Draft`）中的一个值，而`X`和`Y`属性是整数。 |
| `PageSettings.PrinterSettings.LandscapeAngle` | 如果打印机支持横向打印，此值表示纵向方向旋转以获得横向方向的角度。在这种情况下，该值为 90 或 270（度）。（请注意，除非`PageSettings.Landscape`属性设置为`true`，否则打印机将以纵向模式打印。）如果打印机不支持横向打印，则此值为 0。 |

**224**

第 9 章 ■ 打印

**表 9-4.** *打印机页面度量值*

| 度量值 | 描述 |
| --- | --- |
| `PageSettings.Bounds` | 这是一个`Rectangle`对象，反映了绘图表面的尺寸。这些尺寸始终以 1/100 英寸为单位指定，与`Graphics`对象的`PageUnit`属性无关。这些尺寸*会*受到页面方向变化的影响。 |
| `PrintPageEventArgs.PageBounds` | 此度量值与`PageSettings.Bounds`相同，仅为方便而提供。 |
| `PageSettings.Margins` | 此属性返回一个`Margins`对象，其属性（`Top`、`Bottom`、`Left`和`Right`）报告用户在“页面设置”对话框中指定的边距（以 1/100 英寸为单位）。如果可能，你应该遵循此设置。 |
| `PrintPageEventArgs.MarginBounds` | 这是一个`Rectangle`对象，表示页面边距内的区域。它是为了方便而预先计算的，通过取`PageSettings.Bounds`的值并减去`PageSettings.Margins`中的值得到。 |
| `Graphics.DpiX` | 此属性报告绘图表面的物理水平分辨率。 |
| `Graphics.DpiY` | 此属性报告绘图表面的物理垂直分辨率。 |
| `Graphics.VisibleClipBounds` | 这是一个`RectangleF`对象，报告绘图表面的可绘制区域。由于打印机的物理限制，某些打印机不允许你一直绘制到绘图表面的边缘。在某些情况下，如果之前未设置裁剪区域，此属性可能不包含有效值。请参阅下一节了解解决方法。 |

**显示打印度量值**



我们现在将编写一个名为 `PrintingMetricsExample` 的示例，它会将主要的打印指标输出到控制台窗口。访问打印指标最便捷的位置是在 `PrintPage` 事件处理程序内部。该事件处理程序可以访问 `PrintPageEventArgs` 对象，而该对象又直接或通过 `Graphics` 或 `PageSettings` 对象（作为 `PrintPageEventArgs` 对象的属性提供）持有所有打印机设置。

此示例中的代码与 `SimplePrintingExample` 应用程序中的代码相同，但有两处不同。首先，我们修改 `PrintPageEventHandler`，如下所示：

```
protected void PrintPageEventHandler( Object obj, PrintPageEventArgs ev )
{
    WriteMetricsToConsole(ev);
    Graphics g = ev.Graphics;
    PaintDocument(g);
    ev.HasMorePages = false;
}
```

其次，我们添加此处调用的 `WriteMetricsToConsole` 方法的代码。该方法负责将输出写入控制台窗口。该方法本身如下所示：

```
private void WriteMetricsToConsole(PrintPageEventArgs ev)
{
    Graphics g = ev.Graphics;
    Console.WriteLine("Information about the printer:");
    Console.WriteLine("ev.PageSettings.PaperSize: " + ev.PageSettings.PaperSize);
    Console.WriteLine("ev.PageSettings.PrinterResolution: " + ev.PageSettings.PrinterResolution);
    Console.WriteLine("ev.PageSettings.PrinterSettings.LandscapeAngle: " + ev.PageSettings.PrinterSettings.LandscapeAngle);
    Console.WriteLine("");
    Console.WriteLine("Information about the page: ");
    Console.WriteLine("ev.PageSettings.Bounds: " + ev.PageSettings.Bounds);
    Console.WriteLine("ev.PageBounds: " + ev.PageBounds);
    Console.WriteLine("ev.PageSettings.Margins: " + ev.PageSettings.Margins);
    Console.WriteLine("ev.MarginBounds: " + ev.MarginBounds);
    Console.WriteLine("Horizontal resolution: " + g.DpiX);
    Console.WriteLine("Vertical resolution: " + g.DpiY);
    g.SetClip(ev.PageBounds);
    Console.WriteLine("g.VisibleClipBounds: " + g.VisibleClipBounds);
    SizeF drawingSurfaceSize = new SizeF(
        g.VisibleClipBounds.Width * g.DpiX / 100,
        g.VisibleClipBounds.Height * g.DpiY / 100);
    Console.WriteLine("Drawing Surface Size in Pixels: " + drawingSurfaceSize);
}
```

> **注意** 请记住，在此示例中，我们仅在 `PrintPage` 事件处理程序内访问设置，仅仅是为了演示方便。如果您使用此示例打印一份 20 页的文档，此事件处理程序会将相同的信息写入控制台 20 次！如果您正在编写生产代码，您可能会从其他位置访问有关指标的信息；例如，在 `Print` 或 `Print Preview` 菜单事件处理程序中，使用 `PrintDocument` 的 `DefaultPageSettings` 和 `PrinterSettings` 属性。

请注意，`Graphics` 类的 `VisibleClipBounds` 属性存在一个问题。此属性是绘图表面的裁剪区域与打印机可打印区域之间的交集。对于某些打印机，如果之前未设置裁剪区域，此属性将不包含有效值。如果您遇到此问题，可以通过在访问此属性之前将裁剪区域设置为 `PageBounds` 来解决，如下所示：

```
g.SetClip(ev.PageBounds);
Console.WriteLine("g.VisibleClipBounds:" + g.VisibleClipBounds);
```

要查看输出，请运行示例并选择 `Print` 或 `Print Preview`。然后检查控制台窗口，其中会显示以下文件内容：

```
Information about the printer:
ev.PageSettings.PaperSize: [PaperSize A4 Kind=A4 Height=1169 Width=827]
ev.PageSettings.PrinterResolution: [PrinterResolution X=600 Y=600]
ev.PageSettings.PrinterSettings.LandscapeAngle: 90
Information about the page:
ev.PageSettings.Bounds: {X=0,Y=0,Width=827,Height=1169}
ev.PageBounds: {X=0,Y=0,Width=827,Height=1169}
ev.PageSettings.Margins: [Margins Left=100 Right=100 Top=100 Bottom=100]
ev.MarginBounds: {X=100,Y=100,Width=627,Height=969}
Horizontal resolution: 600
Vertical resolution: 600
g.VisibleClipBounds: {X=0,Y=0,Width=827,Height=1169}
Drawing Surface Size in Pixels: {Width=4962, Height=7014}
```

您可能会发现您的打印机和设置会生成不同的结果。使用 `Page Setup` 对话框更改一些设置，然后再次检查打印预览以查看输出如何变化，这很有启发性。例如，尝试将打印机方向从纵向更改为横向模式，并查看 `ev.PageSettings.Bounds` 值的变化。另外，尝试更改边距，并观察 `ev.PageSettings.Margins` 和 `ev.MarginBounds` 值的效果。

#### 控制打印机绘图表面

在本节中，我们将研究应用程序如何通过某些打印指标的值以编程方式控制绘图表面的特性。例如，您可以以编程方式执行以下任何操作：

- 更改打印机的分辨率。
- 将打印质量设置为草稿模式。
- 强制打印机以横向打印。
- 强制打印机以黑白打印。

所有这些更改指标的活动都涉及为 `QueryPageSettings` 事件编写事件处理程序。`QueryPageSettings` 事件在每个 `PrintPage` 事件引发之前引发。

`QueryPageSettings` 事件处理程序需要两个参数。一个是 `QueryPageSettingsEventArgs` 对象，它包含（作为其属性之一）一个 `PageSettings` 对象。

您可以在 `QueryPageSettings` 事件处理程序中更改此对象的属性。当您这样做时，这些值将反映在随后的 `PrintPage` 事件中，既体现在其 `PrintPageEventArgs.PageSettings` 属性的值中，也体现在它打印的页面中。

请注意，您不能简单地在 `PrintPage` 事件中更改 `PageSettings`。到那时已经太晚了——在 `PrintPage` 事件中所做的任何更改都不会对打印的页面产生影响。

虽然这听起来有限制性，但确实有道理。引发这些事件的模块需要在引发 `PrintPage` 事件之前构造适当的 `Graphics` 对象，并设置适当的分辨率、页面边界等。这就是为什么 `QueryPageSettings` 事件在 `PrintPage` 事件*之前*引发，为您提供机会让 .NET Framework 为 `PrintPage` 事件做准备。

您在 `QueryPageSettings` 事件中对 `PageSettings` 所做的任何更改仅对要打印的*下一单页*有效。如果您希望更改适用于后续页面，则需要在后续的 `QueryPageSettings` 事件中再次应用这些更改。或者，您可以进行适用于整个打印作业的更改，正如您将在本章后面的“更改整个打印作业的指标”部分中看到的那样。

##### 打印设置优先级和用户期望

通常，打印指标和打印机设置通过以下三种方式之一确定：

- 用户设置的值
- 以编程方式设置的值
- 系统默认值

此列表的顺序很重要，因为它显示了影响这些值的不同“方”的预期优先级顺序。换句话说，在正常情况下，应用程序以编程方式设置的任何值都将优先于系统默认值。但是，用户设置的任何值（使用 `Page Setup` 对话框或 `Print` 对话框）优先于两者。

在您的应用程序中，如果您知道默认值不适合您的应用程序，您可以选择设置某些指标。例如，如果您知道您的打印输出在纵向模式下看起来会很奇怪，您可以通过设置横向模式以编程方式覆盖系统的纵向默认值。随后，一旦您的应用程序显示了 `Page Setup` 对话框，用户就有机会覆盖应用程序启动时存在的默认设置和编程设置。



##### 更改打印机分辨率和页面设置

当用户在`页面设置`对话框中点击"确定"时，用户指定的设置和度量值会存储在`PageSettings`对象中。即使如此，您仍然可以在代码中覆盖这些用户指定的设置（稍后将在示例中看到）。不过，覆盖用户的自定义设置通常并非明智之举，因为这会导致应用程序的行为与用户的预期相悖，很可能引起用户不满。如果您认为用户可能选择的某些选项不适合您的应用程序，更好的做法是编写代码显示警告信息，邀请用户更改其偏好设置，但最终仍按用户意愿执行。

这类设计决策归根结底取决于对用户期望和应用程序需求的理解。

##### 更改打印机分辨率

假设我们正在编写一个应用程序，出于某种原因，必须强制将打印质量设置为最低级别，无论用户指定了何种打印质量。每台打印机都有一个对该打印机有效的分辨率列表，当我们设置`PageSettings`对象的`PrinterResolution`属性时，只能将其设置为列表中的某个值。

首先，让我们查看特定打印机的可用分辨率。您可以通过查询`QueryPageSettingsEventArgs`对象的`PageSettings.PrinterSettings.PrinterResolutions`集合来获取可用的打印机分辨率。使用简单的`foreach`循环即可实现。要了解其工作原理，可以尝试以下示例代码，该代码将输出显示到控制台窗口：

```
protected void QueryPageSettingsEventHandler( Object obj, QueryPageSettingsEventArgs e )
{
    ...
    foreach (PrinterResolution pr in
        e.PageSettings.PrinterSettings.PrinterResolutions)
    {
        Console.WriteLine(pr);
    }
}
```

如果针对特定打印机运行这段代码片段，控制台窗口将显示类似如下的输出：

```
[PrinterResolution High]
[PrinterResolution Medium]
[PrinterResolution Low]
[PrinterResolution Draft]
[PrinterResolution X=200 Y=200]
[PrinterResolution X=300 Y=300]
[PrinterResolution X=600 Y=600]
```

要更改打印机分辨率，我们需要遍历可能的设置集合，找到所需的分辨率，然后将`PageSettings.PrinterResolution`属性设置为我们想要的分辨率。如前所述，`PrinterResolution`类有一个名为`Kind`的属性，它表示打印机的分辨率，其值设置为`PrinterResolutionKind`枚举中的某个值（枚举名称自解释）：`Custom`、`Draft`、`High`、`Low`或`Medium`。

在遍历可用打印机分辨率时，我们将在`QueryPageSettings`事件处理程序中测试`Kind`属性与枚举中相应成员的匹配情况，从而将打印机分辨率设置为所需选项。

为了进行测试，我们将构建`PrintingMetricsExample2`应用程序。该应用程序与`PrintingMetricsExample`应用程序基本相同，但做了几处修改。首先，我们需要一个如下所示的`QueryPageSettings`事件处理程序：

```
protected void QueryPageSettingsEventHandler( Object obj, QueryPageSettingsEventArgs e )
{
    foreach (PrinterResolution pr in
        e.PageSettings.PrinterSettings.PrinterResolutions)
    {
        if (pr.Kind == PrinterResolutionKind.Low)
            e.PageSettings.PrinterResolution = pr;
        break;
    }
}
```

此事件处理程序遍历不同的打印机分辨率，直到找到被归类为低分辨率设置的选项，然后将分辨率设置为该值。

当然，我们还需要修改打印和预览菜单项的事件处理程序，以便在`PrintDocument`对象中注册`QueryPageSettings`事件处理程序：

```
private void menuFilePrint_Click(object sender, System.EventArgs e)
{
    try
    {
        PrintDocument pd = new PrintDocument();
        pd.QueryPageSettings += new QueryPageSettingsEventHandler(
            this.QueryPageSettingsEventHandler );
        pd.PrintPage +=
            new PrintPageEventHandler( this.PrintPageEventHandler );
```

我们还需要对`menuFilePreview_Click`事件处理程序进行同样的修改。

编译并运行应用程序，您应该能看到打印机分辨率的变化。此外，您可以检查发送到控制台窗口的打印机度量输出。您会看到从`Graphics`对象检索到的 DPI 设置中反映了这一变化。在我的机器上，执行此操作后得到以下结果，其中变化部分已突出显示：

```
Information about the printer:
ev.PageSettings.PaperSize: [PaperSize A4 Kind=A4 Height=1169 Width=827]
ev.PageSettings.PrinterResolution:[PrinterResolution X=200 Y=200]
ev.PageSettings.PrinterSettings.LandscapeAngle: 90

Information about the page:
ev.PageSettings.Bounds: {X=0,Y=0,Width=827,Height=1169}
ev.PageBounds: {X=0,Y=0,Width=827,Height=1169}
ev.PageSettings.Margins: [Margins Left=100 Right=100 Top=100 Bottom=100]
ev.MarginBounds: {X=100,Y=100,Width=627,Height=969}

Horizontal resolution:200
Vertical resolution:200

g.VisibleClipBounds: {X=0,Y=0,Width=827,Height=1169}
Drawing Surface Size in Pixels: {Width=4962, Height=7014}
```

##### 强制页面方向

您可以通过在`QueryPageSettings`事件处理程序中使用以下代码，将页面方向强制设置为横向或纵向模式：

```
protected void QueryPageSettingsEventHandler( Object obj, QueryPageSettingsEventArgs e )
{
    ...
    e.PageSettings.Landscape = true;
}
```

##### 强制颜色深度

您可以使用`PageSettings.Color`属性来测试颜色深度。在许多情况下，`PageSettings.Color`设置都值得研究。例如，如果您的应用程序是绘制使用颜色的条形图，那么检查`PageSettings.Color`属性以确认打印机是否支持彩色是一个好主意。如果不支持，您可以通过使用阴影画刷代替彩色画刷来绘制条形图，从而解决这个问题。

在以下代码中，我们使用`QueryPageSettings`事件处理程序来*强制*输出为黑白模式：

```
protected void QueryPageSettingsEventHandler( Object obj, QueryPageSettingsEventArgs e )
{
    ...
    e.PageSettings.Color = false;
}
```

##### 更改整个打印作业的度量值

如前所述，在`QueryPageSettings`事件处理程序中所做的更改是基于逐页的。换句话说，我们在上一个示例中所做的更改*仅*影响紧随该`QueryPageSettings`事件之后打印的页面。

也可以进行影响*整个*打印作业的更改。您可以在打印或打印预览菜单项的`Click`事件处理程序中，在创建`PrintDocument`对象之后进行属性赋值来实现这一点。例如，在`menuFilePrint_Click`事件处理程序中，您可以按如下方式修改`DefaultPageSettings`属性：

```
private void menuFilePrint_Click(object sender, System.EventArgs e)
{
    try
    {
        PrintDocument pd = new PrintDocument();
        pd.PrintPage +=
            new PrintPageEventHandler( this.PrintPageEventHandler );

        // 如果用户已设置页面设置，则在打印文档中设置该属性
        if ( this.storedPageSettings != null )
            pd.DefaultPageSettings = this.storedPageSettings;

        // 在此处放置文档级别的设置
        pd.DefaultPageSettings.Landscape = true;

        PrintDialog dlg = new PrintDialog();
        ...
```

这将导致整个文档以横向模式打印。

请注意，对`DefaultPageSettings`属性所做的任何更改*仅*影响当前正在打印的文档。这些更改*不会*对打印机的默认设置产生任何影响。

##### 用户更改度量设置的位置



如前所述，各种打印指标可以存储在多个位置。这在某种程度上反映了这样一个事实：传统上，用户可以在不同位置设置不同的指标——有些在“页面设置”对话框中，有些在“打印”对话框中。在本节中，我们将快速回顾使用 Microsoft 提供的对话框时，哪些设置可以在哪里进行配置。

###### 页面设置对话框中的设置

如您所见，“页面设置”菜单项的`Click`事件处理程序会弹出“页面设置”对话框。该对话框本身由一个`PageSetupDialog`对象表示：

```
PageSetupDialog psDlg = new PageSetupDialog();

// 如果之前从未创建过 PageSettings 对象，则创建一个
if ( this.storedPageSettings == null )
    this.storedPageSettings = new PageSettings();

// 弹出对话框
psDlg.PageSettings = this.storedPageSettings;
psDlg.ShowDialog();
```

在此对话框中，用户可以设置纸张大小、纸张来源、打印方向和页边距。对这些设置的任何更改都会反映在`PageSettings`对象中。更改会应用于`QueryPageSettings`事件处理程序可以访问的`PageSettings`对象，您可以在其中对其进行额外修改。此外，这些更改也会反映在`PrintPage`事件处理程序可以访问的`PageSettings`对象中。

###### 打印对话框中的设置

“打印”菜单项的`Click`事件处理程序会弹出“打印”对话框。该对话框由一个`PrintDialog`对象表示：

```
PrintDialog dlg = new PrintDialog();
dlg.Document = pd;
DialogResult result = dlg.ShowDialog();
if (result == System.Windows.Forms.DialogResult.OK)
    pd.Print();
```

如果用户单击打印机的“属性”按钮，则可以设置纸张大小、图形分辨率和打印方向。同样，对这些设置的更改也会反映在`PageSettings`对象中。

### 总结

本章介绍了如何使 Windows 窗体应用程序支持打印功能的基础知识。通常，用户期望三种主要活动：页面设置、打印和打印预览。在许多应用程序中，我们以三个标准对话框的形式来呈现这三种活动。GDI+ 提供了表示这三个对话框的对象（`PageSetupDialog`、`PrintDialog`和`PrintPreviewDialog`），以及一个事件和事件处理程序系统，您可以使用它们在用户从应用程序菜单中选择这些对话框时做出响应。

您已经看到，绘制到打印机或打印预览的一般原则与绘制到屏幕相同，因为您可以通过调用`Graphics`对象上的适当方法来控制打印内容，并且这些方法保持不变。您仍然可以使用诸如`Graphics.DrawString`和`Graphics.DrawRectangle`之类的常用方法。但在更深层次上，屏幕和打印机之间存在许多差异。最值得注意的是，对于屏幕，您可以通过结合使用滚动条和`Graphics.TranslateTransform`来控制文档的显示部分。打印机没有滚动条；相反，您需要逐页打印。此外，当操作系统检测到需要重绘某些内容时会引发`Paint`事件，而打印则是在用户特定请求（通常在显示“打印”对话框之后）的响应中进行的。因此，打印时的事件顺序略有不同。

在绘制到打印页面的绘图表面时，还有一些其他特殊注意事项。

例如，您必须处理诸如打印机功能（在分辨率和颜色方面）以及要打印页面的物理设置等问题。可以通过两种方式覆盖默认系统设置：要么在应用程序中以编程方式（使用表示打印指标的`PageSettings`和`PrinterSettings`对象的属性），要么通过用户的自定义设置（通过“打印”和“页面设置”对话框调用）。您可以设计应用程序，使编程设置（在设计时选择）覆盖用户设置（在运行时选择），但这往往与用户的期望相悖。归根结底，这是一个应用程序设计问题。

另一个区别与分辨率有关。打印机的分辨率通常远高于屏幕，这意味着您需要仔细考虑测量单位。

在 96 DPI 的屏幕上，一条 100 像素的线长约 1 英寸；在 600 DPI 的打印机上，同一条线不到 1/6 英寸！解决此问题的一种方法是将`Graphics.PageUnit`属性设置为`GraphicsUnit.Inch`，然后以英寸为单位绘制所有图形。这有助于确保屏幕和打印机之间外观的一致性，并使您更接近实现这样一种情况：您拥有一套代码，可以在屏幕和打印页面上绘制所需的内容。

我们详细介绍了打印编程接口，包括如何创建`PrintDocument`对象以及为其实现`PrintPage`事件处理程序。当您想要修改整个打印文档的特性时，可以更改`PrintDocument`对象的`DefaultPageSettings`属性。当您想要更改单个页面的绘图表面特性时，可以实现`QueryPageSettings`事件。

您可以获取关于打印机和每个打印页面的大量指标。您已经了解了如何获取这些指标。这使您可以编写考虑页面方向、颜色深度和其他指标的图形代码。

在下一章中，我们将暂时偏离对 GDI+ 机制的讨论，探索一种使编写图形代码更容易的技术。

---

## 第十章：另一种坐标系

第二章描述了绘图表面如何以像素的行和列的方式工作。

您用一组编号的网格线来描述单个像素，这些网格线水平和垂直地穿过像素的中心。因此，如果您选择任意一条垂直网格线和任意一条水平网格线，它们恰好相交于一点，而该点就是一个像素的中心。

建立了这个网格坐标系之后，我们研究了各种绘制和填充操作，并看到了 GDI+ 如何根据这个坐标系（并考虑其他因素，如笔宽）来解释这些绘制操作。

在第三章中，我们遇到了几个与这个坐标系相关的有趣效果。

例如，在像素级别，您必须将*绘制*和*填充*操作视为截然不同的操作。当您使用`DrawRectangle`绘制一个边长（例如）为 100 像素的正方形时，绘图表面上绘制的正方形的边长为 100 像素*加上*笔的宽度。然而，如果您使用`FillRectangle`填充同一个正方形，结果正好是 100 像素见方。

此外，当您使用整数像素坐标填充一个正方形矩形，并启用抗锯齿功能时，GDI+ 不会将其解释为整数个像素，而是解释为边缘处有半阴影像素。这与您在第六章和第七章中看到的处理区域、裁剪和无效化时的行为形成直接对比。一个区域由*整个*像素组成。就好像该区域是用一个网格线*分隔*相邻行和列的像素（而不是穿过像素*中心*）的网格绘制的一样。



当你在同一图形中同时使用这两种函数，并希望在像素级别精确控制图像时，这种不一致的行为会使你的工作变得困难得多。

当你在约 96 DPI 的屏幕分辨率下工作时，你希望能够尽可能精确地控制每个像素的确切颜色。但相同的尺寸可能会产生略有不同的大小和效果，具体取决于你是绘制它、用抗锯齿填充它、不用抗锯齿填充它，还是用它创建一个区域——这使得在像素级别保持控制变得更加困难。

我曾为各种平台编写过自定义控件：从 2.0 版开始的 Microsoft Windows 各版本、Macintosh、OS/2、X/Motif（甚至 OpenLook），以及其他一些过于冷门而不值一提的窗口系统。这些窗口系统大多为绘图操作的行为定义了各自的语义，有些甚至在不同版本间改变了行为。在某些情况下，我编写了一些可在上述所有窗口系统之间移植的自定义控件，并将绘图操作抽象出来，这样大部分代码在各个平台上都是相同的。

**233**

**234**

第 10 章 ■ 另一种坐标系统

然而，不同平台之间绘图操作行为的多样性带来了问题。出于绝对的必要性，我设计了一种替代坐标系统模型。我用这种替代坐标系统模型封装了所有平台上的所有绘图操作，这使我能够编写许多可在*所有*平台之间移植的自定义控件。在此过程中，我发现使用我的新坐标系统模型编程要容易得多。我将我的坐标系统模型分享给了许多其他程序员，并获得了一些积极反馈。现在，即使我不打算将某个自定义控件移植到其他平台，我仍然会封装图形操作，以便使用这个坐标系统，仅仅是因为它编程更简单。

我将这个坐标系统称为*轮廓模型坐标系统*。它在一个名为 `GraphicsOM` 的单一类中实现。它易于使用，并且在编写希望精确控制哪些像素被绘制的自定义控件时特别有用。几乎所有屏幕的分辨率都低于 123 DPI，大多数约为 96 DPI。在这种分辨率的屏幕上，对单个像素的控制对于你想要实现的整体效果至关重要。

本章介绍如何使用这种替代坐标系统来克服默认 GDI+ 坐标系统的问题。它涵盖以下主题：

- GDI+ 中默认坐标系统的问题
- 轮廓模型坐标系统——如何使用它以及它如何解决问题
- `GraphicsOM` 类库中包含的一些 3D 凸起和凹陷效果

### 定义问题

问题如下：当你在代码中定义一个特定像素大小的形状或线条时，该形状或线条在绘图表面上的*实际*像素大小取决于你所应用的操作。直接后果是，在像素级别控制图形的颜色变得更加困难。因此，很难将形状和轮廓安排得恰到好处，既不会超出也不会不足。这最终意味着（最好的情况）你的图形看起来不整洁，（最坏的情况）3D 效果和其他视觉效果会被破坏。

让我们回顾一下最近几章中的一些例子。图 10-1 展示了一些尝试绘制和填充涉及 3 像素长度的线条和正方形的操作。以下是图 10-1 左侧图表的情况，它们都是用宽度为 1 像素的画笔绘制的：

- 水平线被定义为从 (0, 0) 的中心开始，到 (3, 0) 的中心结束。因此，根据定义，它的长度是 3 像素。然而，画笔宽度正好是 1 像素，所以通过操作，(0, 0) 到 (3, 0) 之间（包括端点）的四个像素都被涂成了黑色。结果是一条从头到尾测量为 4 像素的线。
- 对角线从 (0, 0) 延伸到 (3, 3)。通过类似的论证，它贯穿了整整四个像素，而不是三个。
- 图 10-1 左下角的图表是一个高度和宽度为 3 像素的正方形轮廓。通过类似的论证，它的每条边都由一个*四*像素块表示。

![Image 137](img/index-253_1.png)

![Image 138](img/index-253_2.png)

第 10 章 ■ 另一种坐标系统

**235**

**图 10-1.** *行为的多样性*

**236**

第 10 章 ■ 另一种坐标系统

现在将左侧图表的行为与图 10-1 右侧示例展示的可变行为进行比较：

- 第一个是另一个高度和宽度为 3 像素的正方形，但这次是填充的（无抗锯齿）。根据 `FillRectangle` 请求，正方形的左上角应该在 (0, 0)。然而，在禁用抗锯齿的情况下，GDI+ 只允许绘制整个像素，所以这是不可能的。结果是一个大小相同，但向上和向左偏移了半个像素的正方形（因为“无抗锯齿”算法会填充超出左边缘和上边缘的像素，但不会填充超出下边缘和右边缘的像素）。因此，结果是一个在每个方向上*恰好*为三个像素的填充正方形。
- 第二个是*另一个*高度和宽度为 3 像素的填充正方形，但这次开启了抗锯齿。这个正方形的大小与上面那个相同，实际上，它代表了 `FillRectangle` 请求，即试图将正方形的左上角放在 (0, 0)。为了实现这种效果，正方形的边缘像素被半着色，如第 2 章所述。
- 图 10-1 右下角的图表显示绘图表面被裁剪到一个 3×3 的裁剪区域，然后被填充。裁剪矩形每边有三个像素，因此总共影响了九个像素。实际上，它类似于没有抗锯齿的填充正方形。

图 10-1 中展示的六种不同操作导致了三种不同类型的行为。在三种 `Draw...` 操作（左侧）中，画笔宽度产生了影响，因此你实际得到的是基于四个像素宽度（而非三个）的线条。其余三种操作中的两种影响了完全相同的像素（无抗锯齿的填充正方形和裁剪区域）。*有*抗锯齿的填充正方形与*无*抗锯齿的填充正方形相比，产生了明显的半像素偏移，并且边缘像素有抗锯齿伪影（即它们被着色了）。实际上，这种不一致性可以分解为两个不同的问题。

首先，当你请求一个 `Draw...` 操作时，GDI+ 对该操作的解释会导致图形比你指定的尺寸更大。这是因为画笔宽度非零，因此会影响所绘制线条的长度（以及宽度）。因此，用 1 像素画笔绘制的 3 像素线条会产生长度为 3+1=4 像素的线条；用 5 像素画笔绘制的 10 像素线条会产生长度为 10+5=15 像素的线条。也许更可取的是有一个系统，将画笔宽度体现在图形的宽度中，而不是长度中。

其次，其中一些操作可以通过考虑穿过像素中心的网格线来自然地描述（对于带抗锯齿的 `Fill...` 操作尤其如此）。



### 引入轮廓模型坐标系

现在我们已经确定了问题，接下来描述如何解决它。

### 引入轮廓模型坐标系

让我们看看一种解决这些问题的替代方法。我们对绘图思路采取双管齐下的策略。

首先，我们对坐标系的思考方式做一个微妙的改变。具体来说，我们将移动用于描述像素位置的网格线。因此，网格线不再穿过像素行和列的*中心*，而是运行在像素*之间*，如图 10-2 所示。

**图 10-2.** *运行在像素之间的网格线*

在这个系统中，表达式`(x, y)`描述的是位于第`x`条垂直网格线*右侧*、第`y`条水平网格线*下方*的像素。相比之下，在默认系统中，`(x, y)`描述的是*居中*于第`x`条垂直网格线和第`y`条水平网格线的像素。

我们将使用这个略微修改的坐标系来描述单个像素的位置以及我们想要绘制的像素集合。当使用这个新坐标系执行绘图和填充操作时，我们需要`GDI+`以略微不同的方式解释我们的指令。为此，我们将使用一个名为`GraphicsOM`的自定义类，它在我们新坐标系和默认坐标系之间执行必要的解释，然后使用标准的`GDI+ Graphics`类将翻译后的指令绘制到绘图表面。

其次，我们的`GraphicsOM`类的`Draw`方法还将允许我们绘制线条和形状，其实际尺寸仅取决于给定的线条和形状的尺寸。它们将*独立于*笔宽。我们通过让笔落在形状*内部*而不是跨越轮廓来实现这一点。

`GraphicsOM`类是一个简单的自定义类，它替代了`GDI+`的`Graphics`类的部分功能。`GraphicsOM`类包含许多方法（例如`DrawRectangle`、`DrawLine`等），你可以使用它们的方式与`Graphics`类中同名方法非常相似。然而，它们对你的绘图操作的解释略有不同，因为它们考虑了坐标系的变化，并且绘制的线条长度与笔宽无关。

`GraphicsOM`类包含绘制水平线、垂直线、对角线、填充矩形以及所有绘制凸起和凹陷矩形和线条的方法的代码。这些方法大多不做太多工作；它们只是改变坐标，然后调用`Graphics`类中相应的方法。

我们不会在这里介绍`GraphicsOM`类的源代码。如果你希望在自己的自定义控件和应用程序中检查或使用它，可以从 Apress 网站（www.apress.com）的下载部分获取（以及本书中介绍的其他代码）。但是，我将解释如何将类编译成可用的类库，以及如何在代码中使用它。

## 构建`GraphicsOM` DLL

你不需要构建`GraphicsOM`类库。如果你愿意，可以直接使用已经编译好并准备使用的`Apress.GraphicsOM.dll`文件（可从 Apress 网站获取）。

但是，如果你更愿意自己编译类库，以下是在 Visual Studio .NET 中的操作方法：

1. 创建一个新的 Visual C#类库项目，并为其命名（例如`Apress.GraphicsOutlineModel`）。将`GraphicsOM.cs`文件（作为本书源代码的一部分提供）的副本放在新项目的目录中。

2. 在解决方案资源管理器窗口中，删除现有的`Class1.cs`文件。然后右键单击解决方案资源管理器中的项目，选择**添加** ➤ **添加现有项**。在对话框中选择`GraphicsOM.cs`文件，并将其添加到项目中。

3. 在解决方案资源管理器窗口中，右键单击**引用**并选择**添加引用**。在列表框中选择`System.Drawing.dll`。单击**选择**按钮，然后单击**确定**按钮。重复该过程并添加对`System.Windows.Forms.dll`的引用。

4. 通过选择**生成** ➤ **生成解决方案**来生成 DLL。现在查看项目的`/bin/debug`目录。你将看到通过编译代码刚刚创建的`Apress.GraphicsOutlineModel.dll`文件。就这样。你可以关闭此项目。

现在你已经准备好通过在一些示例代码中使用`GraphicsOM`类来测试它。

## 使用`GraphicsOM`类

`GraphicsOM`类的方法的工作方式与`Graphics`类中同名方法完全相同。使用这些方法相当容易。

为了在绘图代码中使用`GraphicsOM`类，首先需要添加对`Apress.GraphicsOutlineModel.dll`类库文件的引用（在解决方案资源管理器窗口中，右键单击**引用**节点，选择**添加引用**，单击**浏览**按钮，导航到`Apress.GraphicsOutlineModel.dll`文件并选择它）。

该类属于名为`Apress.GraphicsOutlineModel`的命名空间。你需要添加一条`using`语句来指示你正在使用该命名空间中的代码：`using Apress.GraphicsOutlineModel;`

现在你可以在绘图代码中使用`GraphicsOM`类。你以正常方式编写`Paint`事件处理程序。在事件处理程序内部，声明并实例化`GraphicsOM`类的一个实例，将`Graphics`对象传递给构造函数：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    GraphicsOM gOM = new GraphicsOM(g);
    ...
}
```

你可以使用`Graphics`类设置裁剪和平滑模式等属性，但使用`GraphicsOM`类调用绘图和填充操作。`GraphicsOM`对象将解释你的指令并在屏幕上正确绘制它们。让我们看一些示例。

#### 区域和裁剪操作

`GraphicsOM`类在区域和裁剪方面使用与`Graphics`类相同的语义，因此其行为不会改变。因此，使用`GraphicsOM`类裁剪的区域看起来与使用`Graphics`类裁剪的区域完全相同，如图 10-3 所示。

**图 10-3.** *使用`GraphicsOM`填充的正方形*

#### 绘图操作

现在让我们重新审视本章前面讨论的`DrawLine`和`DrawRectangle`示例（见图 10-1）。图 10-4 中显示的三个示例使用了与之前相同尺寸的`DrawLine`和`DrawRectangle`方法调用，但现在这些操作是通过`GraphicsOM`类请求的，而不是`Graphics`类。因此，生成的线条和形状更准确地反映了预期的长度：

- 当绘制宽度为 1 像素的水平线时，你定义绘制的像素正好落在网格线*下方*。在图 10-4 的示例中，从点`(0, 0)`到点`(3, 0)`绘制的线条在第 0 条水平网格线下方绘制了三个像素。类似地，从`(10, 10)`到`(10, 15)`绘制的垂直线将由五个（而不是六个）紧邻第 10 条垂直网格线右侧的像素组成。



• 当绘制对角线时，你使用一个矩形，其对角顶点是线条的起点和终点。矩形这些角*紧靠内侧*的两个像素会受到绘制操作的影响，一条直线（或尽可能直的线）会在那两个像素之间绘制。图 10-4 中的示例展示了一条从像素`(0, 0)`到像素`(3, 3)`的对角线。该线条包含在每个方向的第 0 条和第 3 条网格线*之间*。

• 当绘制任意像素宽度的矩形时，根据`GraphicsOM`的定义，所绘制的像素将恰好落在构成矩形的网格线内侧。例如，如果你使用 1 像素宽的笔绘制一个左上角位于`(1, 1)`、宽度和高度均定义为 3 像素的矩形，`GraphicsOM`会绘制出图 10-4 底部所示的矩形。

**240**

第 10 章 ■ 另一种坐标系

因此，在上述每种情况下，如果你将绘图表面的裁剪区域设置为一个给定矩形，然后使用相同的尺寸通过`GraphicsOM.DrawRectangle`或`GraphicsOM.DrawLine`绘制一个矩形或对角线，所绘制的线条或矩形将恰好落在裁剪矩形内侧。这是`GraphicsOM`相对于`Graphics`类的一个优势：`Draw...`操作与区域操作的关系更为紧密。

**图 10-4.** *`GraphicsOM`绘图操作*

第 10 章 ■ 另一种坐标系

**241**

**填充操作**

接下来，让我们看看带抗锯齿和不带抗锯齿的`Fill...`操作。事实上，当你使用`GraphicsOM.FillRectangle`填充一个整数尺寸的矩形时，是否使用抗锯齿并不重要，结果是一样的。例如，图 10-5 展示了填充一个左上角位于`(0, 0)`、宽度和高度均定义为 3 像素的矩形时的情况。右侧的矩形是经过抗锯齿处理的。

**图 10-5.** *使用`GraphicsOM`绘制的填充矩形*

图 10-5 中显示的两个矩形，与在关闭抗锯齿的情况下使用`Graphics.FillRectangle`填充相同矩形得到的结果完全相同。然而，这并不意味着`GraphicsOM`完全禁用了抗锯齿！请看图 10-6 中的两个示例。它们展示了在开启抗锯齿的情况下绘制一个 3.5 像素正方形（使用`RectangleF`）的结果。左侧示例使用`Graphics.DrawRectangle`绘制，右侧示例使用`GraphicsOM.DrawRectangle`绘制。

**图 10-6.** *使用`GraphicsOM`进行抗锯齿处理*

**242**

第 10 章 ■ 另一种坐标系

在图 10-6 的每个示例中，结果都符合预期。抗锯齿效果处理了正方形具有非整数尺寸这一事实。在两个示例中，点`(0, 0)`都是矩形的左上角。在左侧的坐标系中，GDI+通过将`(0, 0)`像素抗锯齿为 25%的灰度阴影来表示这一点。在右侧的坐标系中，`(0, 0)`像素被填充为黑色，而最右侧和最下方的像素则经过了抗锯齿处理。

更重要的是，右侧的系统与裁剪区域定义系统更加兼容。

**设计模式与图形轮廓模型**

正如我所说，我建立`GraphicsOM`类的动机源于两个问题：`Draw...`操作倾向于使用笔的长度来确定线条或形状的最终长度，以及对于相似形状，`Fill...`操作的工作方式与区域操作不同。

理想情况下，这个解决方案应该在`Graphics`类本身内部实现。你可以通过设置`Graphics`类的`PageUnit`属性来指定你选择的坐标系。如果可能的话，我本会通过从`Graphics`类派生来实现这个模型。不幸的是，这是不可能的，因为`Graphics`类是密封的。

相反，我使用了一种称为装饰器模式的设计模式变体来创建具有此功能的类。你可能不知道，设计模式基于这样一种理念：经验丰富的程序员会反复遇到相似类型的问题，而相似类型的问题可以用相似的解决方案来解决。这在面向对象设计和编程中也是如此。程序员会遇到具有相似特征的不同问题，并发现他们可以对每一个相似问题应用单一的解决方案。设计模式的主题是关于识别重复出现的问题并命名模式解决方案。因此，它标准化了你解决给定类型问题所采用的方法。它为程序员提供了应用问题最优解决方案的更好机会，并为程序员提供了一套词汇表，使他们能够更快速地沟通关于类层次结构的设计。

装饰器模式允许你在不创建子类的情况下向类添加功能。这里的思路是，你创建一组方法，这些方法与你要修改其行为的方法具有相同的签名。

当你实例化`GraphicsOM`类时，你将一个`Graphics`类的实例传递给构造函数，该实例被保存在`GraphicsOM`对象的私有成员变量中。当你调用一个方法执行图形操作时，它会收集作为参数传入的值，并修改它们以根据`Graphics`类使用的系统来表达你期望的行为，然后调用`Graphics`类中相应的方法来完成工作。

如果你想了解更多关于设计模式的概念，一本不错的参考书是《设计模式：可复用面向对象软件的基础》（Addison-Wesley，ISBN 0-201-63361-2）。

第 10 章 ■ 另一种坐标系

**243**

**使用`GraphicsOM`的优缺点**

轮廓模型坐标系相对于 GDI+中的默认坐标系有许多优点：

• 在制作复杂的自定义控件时，将控件划分为矩形很方便，并编写负责绘制矩形内所有像素但不负责（也不应影响）矩形外任何像素的方法。
• 你可以向方法传递整数坐标，但无需担心抗锯齿是开启还是关闭。
• 网格线与受任何绘图操作影响的像素数量之间存在简单、直接的关系。例如，如果你绘制一个左边缘在`X=25`、右边缘在`X=60`的矩形，生成的矩形宽度将为`60 - 25 = 35`像素。
• 裁剪矩形的计算变得显著容易，因为它们以与绘图操作完全相同的术语表示。正如我提到的，裁剪在默认的 GDI+坐标系中效果并不特别好。

然而，该模型也有几个缺点：

• 它不是标准。维护程序员需要接受这种替代坐标系的培训。
• 如果编程组中的部分成员使用它而其他成员不使用，可能会引起冲突。在一个组或项目中进行标准化可能是可取的，以便所有开发人员都使用它，或者都不使用。

仅当你绘制大量线条和矩形，并且这些线条和矩形必须在窗体或窗口的特定区域上提供非常精确的覆盖时，才需要使用轮廓模型坐标系。如果你正在进行会使用抗锯齿的绘图，它可能不合适。在绘制文本时，你不需要使用它。

使用`GraphicsOM`类没有显著的性能损失。

相对于实现实际图形操作和写入显卡或显示设备的成本，创建和使用`GraphicsOM`类的成本是微不足道的。



### 个人经验

就个人而言，我发现这种方法是一种方便且实用的编程模型，经得起时间的考验。它能生成可维护的程序。

### 创建 3D 效果

由于本章涉及精确像素级绘图的主题，因此有必要讨论如何创建自定义控件中具有三维（凸起或凹陷）外观的部分。这种效果在自定义控件中很常见，而且实现起来并不困难。

`GraphicsOM`类包含多种凸起和凹陷效果。凸起效果称为`Ridge`和`Raised`，凹陷效果称为`Groove`和`Inset`。每种样式有两种深度，如表 10-1 所示。

![Image 139](img/index-262_1.png)

![Image 140](img/index-262_2.png)

![Image 141](img/index-262_3.png)

![Image 142](img/index-262_4.png)

![Image 143](img/index-262_5.png)

![Image 144](img/index-262_6.png)

![Image 145](img/index-262_7.png)

![Image 146](img/index-262_8.png)

**244**

第 10 章 ■ 另一种坐标系

**表 10-1.** `GraphicsOM`凸起和凹陷效果

| 样式 | 深度 1 | 深度 2 |
|------|-------|-------|
| Ridge | | |
| Groove | | |
| Raised | | |
| Inset | | |

如您所见，`Ridge`和`Groove`在视觉上互为反转，`Raised`和`Inset`在视觉上也互为反转。在每种情况下，亮色和暗色共同创造出 3D 效果。

较亮的颜色区域产生强光照射在倾斜表面上的效果，而较暗的色调则呈现出表面远离光线因而处于阴影中的外观。只要您正确把握色调和线条，强光照射的表面和阴影表面相结合，就能产生所需的 3D 效果！

请注意，在这些效果中，光源始终位于左上角。我之所以采用这个方向，是因为 Microsoft Windows 将其光源置于相同位置，并且这些控件将在 Windows 环境中使用。如果光源位于其他位置（例如右上角），那么您的控件在 Windows 中查看时会显得非常奇怪，因为 Windows 中所有其他控件的光源都在左上角。

理想情况下，您应该使用自定义画笔和画刷来实现此功能。然而，这在.NET Framework 中并不可行。`GDI+`的设计方式使得您无法从`Pen`和`Brush`类派生以添加自己的功能。相反，您可以在`GraphicsOM`类中找到此功能。

### 使用系统颜色

在使用 3D 效果绘图时，最好使用系统中其他类似控件所使用的颜色。这样，如果用户更改其系统颜色方案，您的控件将反映该方案。您可以从`System.Drawing.SystemColors`类获取这些颜色。

该类中有五个属性专门用于在图形中呈现 3D 外观，如表 10-2 所述。

**表 10-2.** 用于 3D 效果的`SystemColors`类属性

| 属性 | 用途 |
|------|------|
| `Control` | 表面颜色 |
| `ControlLight` | 3D 元素的亮色 |
| `ControlLightLight` | 3D 元素的高亮色 |
| `ControlDark` | 3D 元素的阴影色 |
| `ControlDarkDark` | 3D 元素的最暗色 |

图 10-7 展示了这五种颜色在`Raised`3D 图形中的使用方式。

![Image 147](img/index-263_1.png)

第 10 章 ■ 另一种坐标系

**245**

**图 10-7.** `SystemColors`属性的使用

### 绘制 3D 线条和矩形

`GraphicsOM`类包含两个重载方法，用于创建这些 3D 效果：`Draw3DLine`和`Draw3DRectangle`。这些方法的使用方式与`Graphics`类的`DrawLine`和`DrawRectangle`方法类似（但不完全相同）。不同之处在于，您无需向这些函数传递`Pen`对象，但需要指定线条或矩形应具有`Groove`还是`Ridge`效果。

由于这些方法是`GraphicsOM`类的一部分，它们的行为与该类中的其他绘图方法保持一致。



- 当绘制水平 3D 线时，它直接绘制在指定网格线的下方。
- 当绘制垂直 3D 线时，它直接绘制在指定网格线的右侧。
- 当绘制 3D 矩形时，无论其样式或深度如何，矩形都绘制在定义其边界的网格线内侧。

这里我们将简要介绍一些结构，但不会涵盖所有代码。欢迎您查看`GraphicsOM`类的源代码，该类作为本书可下载代码的一部分提供（可从`www.apress.com`的“下载”部分获取）。

在`GraphicsOM`源代码中，有一个枚举（名为`ThreeDStyle`），允许您指定线条和矩形的样式：

```csharp
public enum ThreeDStyle
{
    Groove,
    Inset,
    Raised,
    Ridge
}
```

`Draw3DLine`方法有两个重载：

```csharp
public void Draw3DLine(p1, p2, style, depth);
public void Draw3DLine(x1, y1, x2, y2, style, depth);
```

其中，`p1`和`p2`是`Point`类型。`x1`、`y1`、`x2`、`y2`是整数；`style`是`ThreeDStyle`枚举值之一；`depth`为 1 或 2。

![Image 148](img/index-264_1.png)

**246**

第 10 章 ■ 另一种坐标系统

以下是绘制 3D 线的示例：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    GraphicsOM gOM = new GraphicsOM(g);

    gOM.Draw3DLine(0, 10, 500, 10, ThreeDStyle.Ridge, 1);
    gOM.Draw3DLine(0, 20, 500, 20, ThreeDStyle.Groove, 1);
    gOM.Draw3DLine(0, 30, 500, 30, ThreeDStyle.Ridge, 2);
    gOM.Draw3DLine(0, 40, 500, 40, ThreeDStyle.Groove, 2);
    gOM.Draw3DLine(0, 50, 500, 50, ThreeDStyle.Raised, 1);
    gOM.Draw3DLine(0, 60, 500, 60, ThreeDStyle.Inset, 1);
    gOM.Draw3DLine(0, 70, 500, 70, ThreeDStyle.Raised, 2);
    gOM.Draw3DLine(0, 80, 500, 80, ThreeDStyle.Inset, 2);
}
```

**图 10-8.** *各种样式的 3D 线*

这段代码生成了多条线条，呈现出各种水平 3D 效果，如图 10-8 所示。

`Draw3DRectangle`方法也有两个重载：

```csharp
public void Draw3DRectangle(r, style, depth);
public void Draw3DRectangle(left, top, width, height, style, depth);
```

其中，`r`是`Rectangle`类型。`left`、`top`、`width`、`height`是表示矩形位置的整数；`style`是`ThreeDStyle`枚举值之一；`depth`为 1 或 2。

以下是绘制 3D 矩形的示例：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    GraphicsOM gOM = new GraphicsOM(g);

    gOM.Draw3DRectangle(10, 10, 50, 20, ThreeDStyle.Ridge, 1);
    gOM.Draw3DRectangle(80, 10, 50, 20, ThreeDStyle.Groove, 1);
    gOM.Draw3DRectangle(10, 50, 50, 20, ThreeDStyle.Ridge, 2);
```

![Image 149](img/index-265_1.png)

第 10 章 ■ 另一种坐标系统

**247**

```csharp
    gOM.Draw3DRectangle(80, 50, 50, 20, ThreeDStyle.Groove, 2);
    gOM.Draw3DRectangle(10, 90, 50, 20, ThreeDStyle.Raised, 1);
    gOM.Draw3DRectangle(80, 90, 50, 20, ThreeDStyle.Inset, 1);
    gOM.Draw3DRectangle(10, 130, 50, 20, ThreeDStyle.Raised, 2);
    gOM.Draw3DRectangle(80, 130, 50, 20, ThreeDStyle.Inset, 2);
}
```

这段代码生成了多个 3D 矩形，如图 10-9 所示，这应该能让您了解它们的工作原理。

**图 10-9.** *各种样式的 3D 矩形*

**总结**

在本章中，我们讨论了用于绘制和裁剪的坐标系统在自然协作方面存在的各种问题。您看到了几个使用 GDI+进行绘制操作的示例——具体来说，是`Draw...`和`Fill...`操作以及涉及区域的操作。我指出了即使这些操作具有相似的坐标，受这些操作影响的绘图表面部分在像素级别上却大相径庭。

当您在分辨率约为 96 DPI 的绘图表面上绘制时（大多数屏幕如此），这种细节程度足以破坏 3D 和其他效果，或者仅仅使您的控件看起来不整洁。

我们研究了`GraphicsOM`类，它实现了一种称为“轮廓模型”坐标系统的替代坐标系统。这种坐标系统的一个优点是，如果您将相同的坐标传递给用于绘制矩形、填充矩形、裁剪、失效和绘制线条的方法，那么在每种情况下都会影响相同的像素集。

最后，我们研究了`GraphicsOM`类如何使用这些技术来绘制具有凸起或凹陷外观的矩形和线条，以及这些操作如何与`GraphicsOM`的其他绘制方法具有几乎相同的行为。我们在此没有讨论`GraphicsOM`类的源代码，但它作为本书附带的源代码的一部分提供，可从 Apress 网站（`www.apress.com`）的“下载”部分获取。

第 11 章

■ ■ ■

Windows Forms 自定义控件的架构与设计

**本**章介绍自定义控件的概念——这是本书的真正目标。如果您正在阅读本书，无需提醒您创建能够提供 Microsoft 预定义 Windows Forms 控件所不具备功能的自定义控件的重要性。

无论您是在构建 Windows Forms 富客户端应用程序还是 ASP.NET Web 应用程序，构建组件的技术都是相同的。然而，构建自定义控件的技术则大不相同。本章重点介绍为 Windows Forms 构建自定义控件。

我们将首先详细回顾自定义控件和组件的一些特性。然后，我们将转向实践方面，开发一些自定义控件。

我们将考虑自定义控件的几个方面：

- 如何向自定义控件添加属性，并告知 Visual Studio .NET 默认属性值，以便 IDE 能够以方便其他开发人员重用您的控件的方式显示属性
- 控件在参与窗体的 Tab 键顺序并接收或失去焦点时应如何表现，包括如何正确显示键盘 UI 提示
- 如何为控件生成自己的事件
- 如何从现有的 Windows Forms 控件派生自定义控件，从而轻松地向标准控件添加自定义功能
- 如何从多个组成控件构建自定义控件，提供可在应用程序中重用的复杂功能

完成所有这些之后，我们将最后讨论一些控制设计的理论性考虑，您在开发自己的商业控件时可能需要考虑这些。

**249**

**250**

第 11 章 ■ Windows Forms 自定义控件的架构与设计

**.NET 控件基础**

阅读本书的大多数开发人员应该已经对组件和自定义控件有很好的理解，它们以某种形式存在已有一段时间。然而，.NET Framework 为组件和自定义控件增加了一些值得讨论的特性。

组件技术与面向对象技术非常相似。在.NET Framework 中，两者比以往任何时候都更接近。然而，正如您将在本节中学到的，组件技术有一些传统面向对象编程（OOP）所不具备的方面。

您可能知道，组件和自定义控件提供了几个优点。

组件通常被用作将应用程序概念上分解为更小部分的手段。它们使软件系统更加模块化，并实现更高水平的代码重用。



### 组件

组件可以是一种便捷的方式，将大型应用程序划分给多个编程小组，每个编程小组负责交付一个特定的组件或一组组件。购买现成的组件和自定义控件，使开发者能够将时间用于创建应用程序的自定义部分，而不是处理更通用的问题。

此外，由于 .NET 组件拥有非常出色的属性实现机制，开发者可以使用组件和控件来实现一种*声明式风格*的编程。这是一种特定的编程风格，能够提高程序员的生产力和系统的健壮性，并减少维护时间。简而言之，声明式编程风格是一种专注于非过程式编程，而非编写过程式代码的风格。当然，你仍然会编写过程式代码，但你会密切关注应用程序中的非过程式部分。

声明式编程风格相比其他方式具有显著优势，以至于对许多开发者来说，使用一个组件却无法调出“属性”窗口进行配置，这种想法根本不会出现。在本章末尾，我将解释声明式编程的泛化概念。这是一种分析和开发大型软件系统的非常有价值的方法。

#### 什么是组件？

组件是某些抽象概念的具体实现，理解这些概念很有帮助。理解其意图有助于你设计出更好的组件。

在软件行业中，关于组件*是*什么以及*不是*什么，存在着相当多的争论。某些技术并未包含此处列出的所有特性，而这些技术的支持者认为，这些特性不应成为组件技术的必要组成部分。然而，我认为所有这些特性在组件的定义中都很重要。

组件的某些方面与面向对象编程（OOP）的方面有所重叠，但也存在差异。在以往的组件技术实现中，OOP 的某些部分（如继承）显然不属于组件技术，而组件技术的某些部分（如可分布性）也不属于 OOP。然而，.NET 中的组件技术现在已具备 OOP 的所有特性。那么，如果组件包含了 OOP 的所有优点，我们为什么不总是构建组件呢？组件技术在设计和实现上都增加了相当多的开销。如果你不需要组件技术带来的好处，那么采用这种方法并非明智之举。

> **注意** 在 .NET Framework 中，你构建的任何组件都必须实现 `System.ComponentModel.IComponent` 接口，或者派生自实现了该接口的类。通常，你不会自己实现 `IComponent` 接口，而是直接或间接地从 `Component` 类派生。请注意，`System.Windows.Forms.Form` 间接派生自 `Component`。

##### 封装

组件封装了一个抽象概念或一组相关的功能。与 OOP 类似，组件将数据和过程封装在其内部，隐藏了实现细节。

##### 接口

组件拥有清晰且特定的编程接口（有时称为*契约式指定*接口）。组件仅允许通过其编程接口访问其数据和行为。这与用户界面不同，用户界面是控件的一个特性。

使用大型类层次结构的面向对象开发者常常发现自己需要频繁地修改类。能够轻松做到这一点而不破坏现有代码，是 OOP 的优势之一。相比之下，组件实现的是特定的接口，如果与组件使用者之间的契约发生变更，你需要定义一个新的接口。换句话说，你不会轻易更改组件的外部接口。

组件的接口由以下部分组成：

- **属性：** 属性使组件的使用者能够以声明方式对其进行配置（有关详细信息，请参阅本章后面的“设计组件和自定义控件”部分）。
- **方法：** 所有组件技术都包含方法。
- **事件：** 在当今事件驱动的世界中，组件需要既能实现事件处理程序来接收事件，也能生成事件并将其发送到使用该组件的模块。

某些组件技术并未包含所有这些部分，但我认为这三者都至关重要。

##### 继承

.NET 之前的大多数组件技术并未将继承作为一项特性。然而，能够声明一个以组件为基类的类是非常有价值的。这使你能够做一些有趣的事情，例如从现有控件派生，并修改其部分行为，同时继承其余的行为。

##### 内省

内省是一种机制，组件的使用者可以通过编程方式发现组件的接口。这对于像 Visual Studio .NET 这样的集成开发环境（IDE）至关重要，因为它允许开发者布置控件、设置属性和实现事件处理程序。

内省还可用于让程序发现新组件并集成这些组件在程序中的行为。一个例子可能是允许自定义插件的图像编辑程序。然而，内省绝大多数用途是用于集成到 IDE 中。

##### 状态

当你实例化一个组件时，它会为你的实例保持状态，并且你可以通过接口来操作该状态。你可以实现无状态组件，并且这样做通常是可取的，但一个好的组件技术应该允许组件既有状态也可以无状态。

##### 持久化

当组件在 IDE 中使用，并且用户以某种方式对其进行了配置时，需要有一种机制来保存组件的状态。在某些技术中，这是通过对象序列化实现的。在其他技术中，持久化是通过自动化的过程式代码解析和生成技术来完成的。

##### 可插拔性

将接口与实现分离，允许你在运行时插入多个组件中的一个，以实现所需的功能。可插拔性的一个应用实例是实现数据库无关性。你可以定义一个组件接口，只要使用符合该接口定义的组件，你就可以将各种数据库引擎插入到你的应用程序中。

在 .NET 中，你可以通过组件实现可插拔性。

##### IDE 兼容性

虽然这可能不属于组件的理论定义范畴，但所有成功的组件技术实现都可以在 IDE 中使用。开发者可以将组件拖放到他们的应用程序中，配置他们的组件，并且通常可以看到组件的设计时表示。

在 .NET 中，IDE 对组件和类的支持是不同的。组件与设计窗口有交互，而纯类则没有。

##### 打包与分发

组件通常由类、图标、位图等组成。组件技术必须拥有一个全面的基础设施，用于打包完成的组件并将其分发给其他开发者（他们将编写代码来使用该组件）以及最终用户（他们将使用使用了该组件的应用程序）。



### .NET 组件与自定义控件

#### 组件技术的关键问题

微软通过 `.NET` 解决的一个问题是：在同一台机器上部署和使用同一组件的多个版本。

在 `.NET` 中，打包和分发类的方式是将其制作为组件。

##### 许可

要使组件技术成功，需要某种许可机制。

有时，组件的开发者希望将组件许可给其他开发者，但允许应用程序的最终用户自由使用该组件。许可是控制知识产权的一种技术。

在 `.NET` 中，你无法像控制组件那样控制类的许可。

##### 可分发性

使用组件的主要优势之一是：你可以决定组件是在进程内运行、在同一台机器的独立进程中运行，还是在远程机器上运行。改变组件分发方式的便捷性是构建可扩展解决方案的关键要素。分布式计算是在托管环境（如 `.NET`）中构建应用程序的根本优势之一。

当构建分布式系统时，你需要编写创建远程对象的代码。**封送**（`Marshaling`）是跨边界发送对象的过程。

你可以构建一个按引用或按值封送的可远程处理组件。

- 当对象按引用封送时，代理通过远程调用访问该对象。
- 当对象按值封送时，对象的序列化副本会被发送到目标位置。

如果不将类制作为组件，就无法决定该类是在进程内、进程外还是远程机器上运行。

##### 安全性

需要有某种方法来验证组件是否有权执行其操作。这只有在具有运行时的托管环境中才可能实现。

如果要控制安全的某些方面，则需要使用组件。公共语言运行时（`CLR`）的安全系统在程序集级别应用代码访问安全权限。这意味着你可以控制程序集的安全性，但无法控制程序集中单个类的安全性。

### 什么是自定义控件？

**自定义控件**是具有视觉外观的组件，它们将成为用户界面的一部分，并在设计窗口中进行配置。实际上，自定义控件是具有额外职责的组件。所有自定义控件都是组件，但反之则不成立。

你可以创建三种基本类型的自定义控件：
1. 从头构建的控件
2. 从现有控件派生的控件
3. 由现有控件组合而成的复合控件

#### 从头构建的控件

你可以从头构建自定义控件。在实践中，这通常意味着从 `System.Windows.Forms.Control` 派生控件。

从头构建自定义控件是最灵活的方法，但需要最多的工作量。当你从头构建控件时，需要负责控件的绘制。此外，还需要处理某些事件，例如鼠标和键盘事件。你可能还需要向自定义控件的使用者发送事件。

#### 从现有控件派生的控件

你可以通过从现有 Windows 窗体控件派生来构建自定义控件；例如，你可以从 `System.Windows.Forms.TreeView` 派生一个专门的 `TreeView` 控件。

当通过从现有控件派生来创建自定义控件时，通常不需要处理任何绘制工作，因为基类会处理这些。基类还会处理大多数事件，包括键盘和鼠标事件。此类自定义控件的基类就是现有的控件类。

当存在一个包含大部分所需功能的现有 Windows 窗体控件时，你可以采用这种方法。在自定义控件中，你可以处理基类的事件，添加可能由你在自定义控件中定义的属性驱动的功能，并为控件的使用者引发新事件。

#### 作为控件组合构建的控件：用户控件

你可以将自定义控件构建为两个或多个 Windows 窗体控件的组合。在 `.NET` 中，这种控件称为**用户控件**，通常派生自 `System.Windows.Forms.UserControl`。

对于用户控件，你可以使用两个或多个现有控件（称为**组成控件**）来构建自定义控件。你可以将组成控件相对于彼此定位。然后，当将复合控件放置在窗体上时，组成控件会相对于复合控件的位置进行定位。你可以处理组成控件的任何事件，实现可能由添加到自定义控件中的属性驱动的额外功能，并引发事件。

使用这种类型的自定义控件，你可以构建更高级别的抽象。这种方法有两个优点：

- 更高级别的抽象减少了使用该控件的开发人员所需的工作量。
- 通过构建将在整个应用程序或一组应用程序中使用的复合控件，可以强制执行一定的一致性。

### 构建 Windows 窗体自定义控件

我们将从构建一个非常简单的控件开始。但首先，让我们回顾一下涉及的基本步骤：

- **生成 DLL，而不是 EXE。** 当启动新的自定义控件项目时，首先需要创建一个输出类型为类库（而非 Windows 应用程序）的项目。编译时，编译器将生成 DLL，而不是 EXE。通常的做法是在“新建项目”对话框中指定使用“Windows 控件库”模板。默认情况下，“Windows 控件库”模板将基类设置为 `UserControl`。如果要构建不同类型的控件，则需要更改基类。

- **编写属性。** 你需要编写任何公共属性。属性是组件和控件编程接口的重要组成部分。你需要仔细考虑它们的设计。

- **编写方法。** 编写任何公共（和私有）方法。

- **编写事件处理程序。** 处理基类的任何事件。如果正在构建复合自定义控件，则需要处理组成控件的任何必要事件。通常，你可以使用 Visual Studio .NET 创建空的事件处理程序，并将事件处理程序连接到事件。

- **声明并引发事件。** 如果需要引发任何事件，可以这样做。你可以使用现有事件，也可以创建带有自己参数的新事件。

- **实现设计时功能。** 虽然实现设计时功能对于简单的自定义控件并非必需，但对于更复杂的自定义控件，此步骤将使其更易于使用。

- **自定义工具箱窗口。** 此步骤将自定义控件放入工具箱窗口，以便你可以将其拖放到窗体上。在执行此步骤之前，需要先编译控件。



#### 重要说明

如果您希望您的组件或自定义控件能够被其他 .NET 编程语言使用，则必须确保控件的所有公共和受保护成员都符合公共语言规范（CLS）。C# 语言是一种符合 CLS 的语言，但 C# 中存在一些不符合 CLS 的功能（例如无符号整数）。如果您在控件的外部接口中使用这些功能，其他开发者可能无法从其他语言使用该控件。您当然可以在控件内部自由使用这些功能，但外部接口不应使用它们。

#### 创建简单的自定义控件

在第一个示例中，我们将构建一个非常简单的自定义控件，以了解其工作流程。

该控件所做的只是将自身绘制为黄色，并在其上绘制“Hello, World”。

##### 步骤 1

启动 Visual Studio .NET，然后选择 **文件 ➤ 新建 ➤ 项目**。您需要创建一个新的 C# Windows 控件库，因此将模板设置为 **Windows 控件库**。同时建议勾选 **为解决方案创建目录** 复选框。您最终将向解决方案中添加另一个项目来测试该控件，如果解决方案具有适当的目录结构，则会更加整洁。将项目命名为 `SimpleCustomControl`，然后单击 **确定** 按钮。这将为您提供一个将构建为 DLL 的项目，以及一些定义控件类的样板代码。但是，请勿立即构建该控件。

首先需要对 IDE 生成的代码进行一些修改。

##### 步骤 2

在解决方案资源管理器中，右键单击 `UserControl1.cs` 并将其重命名为 `SimpleCustomControl.cs`。重命名文件后，您将看到一个对话框，其中显示：

“您正在重命名文件。是否还要在此项目中执行对所有代码元素‘UserControl1’引用的重命名？”单击 **是**。设计窗口将类似于图 11-1。

**图 11-1.** *用户控件的设计窗口*

![Image 151](img/index-273_1.png)

**256**

第 11 章 ■ Windows Forms 自定义控件的架构与设计

> **注意** 在 Visual Studio .NET 2005 中，当您重命名文件时，系统会提供重命名所有同名的代码元素引用的选项。这会更改类的名称以及自定义控件的 `Name` 属性。在此版本的 Visual Studio .NET 之前，重命名文件只是第一步。您还需要在属性窗口中更改类名和 `Name` 属性。

##### 步骤 3

更改控件的基类。默认基类 `UserControl` 专门用于充当其他标准控件容器的控件。您将在本章后面的“构建复合自定义控件”部分中看到一个示例。在大多数情况下，您将构建自定义控件；即派生自 `System.Windows.Forms.Control` 或其他控件类的控件。本示例就是这种情况，因此将基类更改为 `System.Windows.Forms.Control` 类：

```
public partial class SimpleCustomControl : System.Windows.Forms.Control
{
```

将基类更改为 `Control` 类后，设计窗口将类似于图 11-2。请注意，没有可以拖放其他控件的网格。

Visual Studio .NET 仅在控件派生自 `UserControl` 时提供网格，原因很明显：`UserControl` 是用于布局其他包含控件的类。但是，即使没有网格，设计窗口仍然有用，因为它允许访问属性窗口来更改控件的事件和属性。

> **注意** 有时，即使您可以看到设计窗口，它也没有获得焦点。您需要单击它以使其获得焦点，以便属性窗口将填充自定义控件的信息。

**图 11-2.** *更改基类后的设计窗口*

第 11 章 ■ Windows Forms 自定义控件的架构与设计

**257**



**4.** 接下来，添加一个 `Paint` 事件。按 `F4` 打开“属性”窗口，然后点击工具栏中的“事件”按钮（黄色闪电图标）。你将看到可以为其编写事件处理程序的基类事件。使用“属性”窗口的“事件”窗格可以省去编写空事件处理程序以及将事件处理程序连接到事件的工作。双击 `Paint` 事件为其创建一个事件处理程序，并按如下方式修改：

```
private void SimpleCustomControl_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.Yellow, ClientRectangle);
    g.DrawString("Hello, world", Font, Brushes.Black, 0, 0);
}
```

在 `FillRectangle()` 方法的调用中引用的 `ClientRectangle` 是 `Control` 类的一个属性，因此它返回的是自定义控件的客户区矩形，而不是包含该自定义控件的窗体的 `ClientRectangle`。

**5.** 现在通过选择 `生成` ➤ `生成解决方案` 来生成控件。

虽然你已经生成了控件，但如果尝试运行它，只会收到一条错误消息，提示无法运行 DLL，因为它没有入口点。要运行它，你需要创建一个 EXE 项目来承载该控件。自定义控件不是一个完整的应用程序。你不能以独立的方式运行它，但可以编写一个小的测试应用程序来测试你的自定义控件。

#### 测试简单自定义控件

测试自定义控件的一般步骤是首先编译该控件。然后在同一解决方案中创建一个 Windows 窗体项目，并将此项目设置为启动项目。

接着将你的控件拖放到新窗体上，并在新项目中编写任何适当的测试代码。

在开发控件时，允许一个解决方案中包含多个项目非常方便。它允许你在同一个 Visual Studio .NET 实例中开发自定义控件和测试该控件的程序。如果你修改了自定义控件或测试应用程序，Visual Studio .NET 会在运行应用程序之前自动编译所有需要编译的内容。如果你将自定义控件放在不同的解决方案中，则需要手动切换到另一个 Visual Studio .NET 实例，编译自定义控件，再切换回测试应用程序的 Visual Studio .NET，编译应用程序，然后运行它。之后，当你的自定义控件完全开发完成后，你可以在应用程序中使用它，而无需将整个项目添加到解决方案中；只需添加对它的引用即可。

以下是测试 `SimpleCustomControl` 控件的步骤：

**1.** 选择 `文件` ➤ `添加项目` ➤ `新建项目`，然后选择创建一个新的 C# Windows 应用程序。将其命名为 `TestSimpleCustomControl`，然后点击 `确定`。

**2.** 在“解决方案资源管理器”窗口中，右键单击 `TestSimpleCustomControl` 项目，然后选择 `设为启动项目`。解决方案资源管理器现在将以粗体显示项目名称，表明它是启动项目。

![图 152](img/index-275_1.png)

![图 153](img/index-275_2.png)

**3.** 确保测试应用程序中窗体的设计窗口具有焦点（点击它）。打开“工具箱”窗口，你将看到 `SimpleCustomControl` 条目。双击它，你会看到它被放置在你的窗体上。如果需要，你可以在窗体上移动它或更改其大小。

**4.** 现在可以运行应用程序，你将在窗口中看到你的自定义控件，如图 11-3 所示。它功能不多，但确实存在。这个自定义控件可以说是最简单不过的了。

**图 11-3.** *最简单的自定义控件*

#### 自定义工具箱

Visual Studio .NET 的一个不错的功能是，如果你在与控件相同的解决方案中处理其他项目，IDE 会自动将你新生成的控件放入工具箱。从那里，你可以像放置 `Button`、`TextBox` 或任何其他标准 Windows 窗体控件一样，将其拖放到窗体上。图 11-4 显示了我们的 `SimpleCustomControl` 可供从工具箱中使用。

**图 11-4.** *包含 SimpleCustomControl 控件的工具箱*

但是，你可能会发现控件不在那里。如果你在生产项目中使用自定义控件，而不是仅仅测试它，很可能就会出现这种情况。这是因为对于生产项目，控件项目很可能与 Windows 窗体项目不在同一个解决方案中。如果你在重命名控件之前就生成了它，也可能会遇到问题，因为 Visual Studio .NET 可能已经使用旧名称将控件放入了工具箱，然后在名称更改后将无法找到它（这就是为什么我在前面“创建简单自定义控件”部分的步骤 1 中告诉你不要立即生成控件的原因）。如果出于任何原因，当你想要将控件添加到另一个项目时，它还没有出现在工具箱中，你可以通过自定义工具箱来将其添加进去。

要将自定义控件添加到工具箱，请遵循以下步骤：

**1.** 打开工具箱（如果尚未打开，一种简单的方法是按 `Ctrl+W`，然后按 `X`）。你必须打开设计窗口才能在工具箱中看到“Windows 窗体”选项卡。

**2.** 在“解决方案资源管理器”中，右键单击控件（本例中为 `SimpleCustomControl`），然后在上下文菜单中选择 `查看设计器`。

**3.** 在工具箱中，右键单击“Windows 窗体”选项卡，然后选择 `选择项`。

**4.** 点击 `.NET Framework 组件` 选项卡，点击 `浏览` 按钮，然后导航到包含 `SimpleCustomControl` 的文件夹中的 `bin\debug` 子目录。

> **注意：** 显然，如果你在生产环境中将已完成并调试好的控件添加到工具箱，你应该导航到控件的发布版本所在的位置，而不是调试版本。

**5.** 然后你可以看到 `SimpleCustomControl.dll`，这是你在编译自定义控件时生成的。双击它将其添加到工具箱。请注意刚添加的控件旁边的复选框。默认情况下，此复选框处于选中状态，这意味着该控件现在出现在工具箱中。如果你想将其从工具箱中移除，只需取消选中此复选框即可。

**6.** 点击 `确定` 关闭 `选择工具箱项` 对话框。该控件现在将出现在工具箱中。

另请注意，如果你的控件是在不同的解决方案中生成的，你将需要在包含应用程序中添加对定义该自定义控件的程序集的引用。你可以通过右键单击“解决方案资源管理器”中的项目并选择 `添加引用` 来调出 `添加引用` 对话框，从而添加此引用。

默认情况下，当你最初为自定义控件创建项目时，你会在输出文件中包含调试信息进行编译。在部署自定义控件之前，你应该生成一个发布版本。如果需要，你还需要实现许可。如果你正在构建商业自定义控件，这一步可能是必要的。

至此，你已经了解了构建和测试基本自定义控件所需的所有步骤。在接下来的部分中，我们将开发更复杂的控件，以演示编写它们的一些原则。

![图 154](img/index-277_1.png)

#### 组件与自定义控件

值得注意的一点是，在 Visual Studio .NET 中，使用组件和使用自定义控件的方式存在差异。



##### 使用自定义控件和组件时

使用自定义控件时，您需要将其从`工具箱`窗口拖放到`设计`窗口的网格中（可通过窗体或复合自定义控件打开该窗口）。随后网格上会显示自定义控件的可视化表示。您可以单击自定义控件的实例，调出其`属性`窗口。

相比之下，当您将组件从`工具箱`窗口拖放到窗体时，该组件会以可视化方式添加到`组件设计器`中——这是`设计`窗口网格下方专为非可视化组件预留的特殊区域，如下例所示。操作组件的方式与操作控件基本相同。例如，您可以单击组件来修改其属性。

#### 为自定义控件添加属性

C# 及其他 .NET 语言将属性作为语言的一等公民提供支持。关于是否应如此支持属性，一直存在争议。Java 和其他一些语言中的属性是通过方法实现的。然而，将属性作为语言的基础组成部分来支持具有两大优势：

- 属性使反射能够轻松返回类的属性。开发者无需依赖特殊的命名技巧（有时称为*魔法命名约定*）。

正如为变量设置魔法值属于不良设计，我认为魔法命名约定同样属于不良设计。此外，交互式设计环境能让使用控件的程序员更轻松地编辑其属性。

- 编写代码时，您可以像设置和获取类的成员变量一样获取和设置属性。这种语法更准确地反映了属性的本质。

![图 155](img/index-278_1.png)

第 11 章 ■ WINDOWS FORMS 自定义控件的架构与设计

**261**

#### 创建带属性的自定义控件

在本节中，我们将创建一个自定义控件，该控件实现多个决定显示方式的属性。运行时，该控件的外观将类似于图 11-5。

**图 11-5.** *带属性的自定义控件*

该控件本质上是一个面板，能够以垂直或水平方向将某些文本重复显示指定次数。我们将添加的属性如表 11-1 所示。

**表 11-1.** *自定义控件的属性*

| 属性 | 描述 |
| --- | --- |
| `string DisplayText` | 要显示的文本 |
| `int DisplayCount` | 文本显示的次数 |
| `Color TextColor` | 文本显示的颜色 |
| `Font TextFont` | 用于显示文本的字体 |
| `TextDirection TextDirection` | 文本水平或垂直显示的方向 |
| `Point StartingDisplayPoint` | 控件内第一行文本起始的坐标 |

要创建项目，请新建一个 C# Windows 控件库项目，并将其命名为 `CustomControlWithProperties`。在`解决方案资源管理器`中，右键单击 `UserControl1.cs` 并将其重命名为 `CustomControlWithProperties.cs`。当 Visual Studio .NET 询问是否要重命名所有对 `UserControl1` 的引用时，单击“是”。此外，与之前一样，使用代码编辑器将基类更改为 `System.Windows.Forms.Control` 类。

首先，我们需要一个枚举来描述文本方向，因此请将以下枚举添加到 `CustomControlWithProperties` 类中。只要不在方法内部，您可以将其添加到类中的任何位置。

```csharp
public enum Orientation
{
    Vertical,
    Horizontal
};
```

现在，将以下私有成员变量添加到 `CustomControlWithProperties` 类中。这些字段将包含表 11-1 中列出的属性的内部值。

```csharp
private string displayText;
private int displayCount;
private Color textColor;
private Font textFont;
private Orientation textOrientation;
private Point startingDisplayPoint;
```



让我们来看看这些属性的实现方式。它们将被实现为对字段的简单封装，但增加了一个额外特性：当其中任何一个属性被设置时，我们需要重绘控件以显示其更新后的外观。我们可以通过在属性设置访问器中调用 `Control.Invalidate()` 方法来实现这一点。对于 `DisplayText` 属性，代码将如下所示：

```
public string DisplayText
{
    get
    {
        return displayText;
    }
    set
    {
        displayText = value;
        Invalidate();
    }
}
```

其余属性以类似方式实现：

```
public int DisplayCount
{
    get
    {
        return displayCount;
    }
    set
    {
        displayCount = value;
        Invalidate();
    }
}

public Color TextColor
{
    get
    {
        return textColor;
    }
    set
    {
        textColor = value;
        Invalidate();
    }
}

public Font TextFont
{
    get
    {
        return textFont;
    }
    set
    {
        textFont = value;
        Invalidate();
    }
}

public Orientation TextOrientation
{
    get
    {
        return textOrientation;
    }
    set
    {
        textOrientation = value;
        Invalidate();
    }
}

public Point StartingDisplayPoint
{
    get
    {
        return startingDisplayPoint;
    }
    set
    {
        startingDisplayPoint = value;
        Invalidate();
    }
}
```

请注意，如果更改属性会改变自定义控件的外观，那么调用 `Invalidate()` 方法就非常重要。在设计模式下运行时，这也会使 Visual Studio .NET 在属性更改时重绘控件。

接下来，我们需要为自定义控件添加一个 `Paint` 事件处理程序，并按如下方式修改代码：

```
private void CustomControlWithProperties_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, ClientRectangle);
    PointF point = StartingDisplayPoint;
    Brush brush = new SolidBrush(TextColor);
    StringFormat sf = new StringFormat();
    if (TextFont == null)
        TextFont = new Font("Times New Roman", 12);
    if (textOrientation == Orientation.Vertical)
        sf.FormatFlags = StringFormatFlags.DirectionVertical;
    for (int count = 0; count < DisplayCount; ++count)
    {
        g.DrawString(DisplayText, TextFont, brush, point.X, point.Y, sf);
        if (textOrientation == Orientation.Vertical)
            point.X += TextFont.GetHeight();
        else
            point.Y += TextFont.GetHeight();
    }
}
```

此处理程序的代码应该相当容易理解。它使用指定的颜色、文字方向和字体在适当位置绘制文本。请注意 `StringFormat` 类的使用，正如你在第 4 章中看到的，它定义在 `System.Drawing` 命名空间中。该类包含有关如何绘制字符串的信息，并可作为参数传递给 `Graphics.DrawString()` 方法。在这里，我们使用 `StringFormat` 来指示文本是否应垂直显示。

现在我们需要生成自定义控件（按 `Ctrl+Shift+B`），并在必要时自定义工具箱，使其包含该控件。（有关生成自定义控件的详细说明，请参阅本章前面的“创建简单自定义控件”部分。）

#### 测试带属性的自定义控件

要创建测试应用程序，请向解决方案中添加一个新的 Windows 应用程序项目，并将其命名为 `TestCustomControlWithProperties`。通过在解决方案资源管理器中右键单击该项目并单击“设为启动项目”，将其设置为启动项目。

在工具箱中，双击 `CustomControlWithProperties` 条目。这会将控件添加到你的窗体中。调整控件大小，使其明显大于 Visual Studio .NET 提供的默认大小。

在该控件的属性窗口底部，找到我们添加到该自定义控件的所有属性的条目。如果按类别对属性进行排序，你会在“杂项”类别下找到所有新属性。将属性设置为表 11-2 中所示的值。

**表 11-2.** *自定义控件的属性值*

| 属性 | 值 |
|----------|-------|
| `DisplayCount` | |
| `DisplayText` | Hello, World |



##### StartingDisplayPoint

`6, 6`

##### TextColor

`Red`

##### TextFont

`Times New Roman, 12 point`

##### TextOrientation

`Vertical`

你应该注意到 Visual Studio .NET 显示属性方式的几个特点。

在上述所有情况中，Visual Studio .NET 都能够自定义编辑属性的方式，因为它能识别属性的数据类型。

`StartingDisplayPoint` 属性是一个“复合”属性，由子属性组成。

你可以通过输入以逗号分隔的 X 和 Y 值来更改点的值，或者通过点击属性左侧的 + 号展开属性，然后分别输入 X 和 Y 值。这种行为对于 `Point` 数据类型是自动实现的。在下一章中，当我们详细探讨设计时支持时，你将看到如何为你自己的复合属性实现这一功能。

`TextOrientation` 属性通过下拉列表实现。Visual Studio .NET 默认会对枚举类型执行此操作。

`TextColor` 和 `TextFont` 属性都拥有自定义的 UI 编辑器。这意味着你可以在属性窗口中点击一个按钮，并在更详细的对话框中对属性进行编辑。这可以是一个下拉窗口，也可以是一个显示在屏幕中央的模态对话框。`TextColor` 属性提供一个下拉窗口。`TextFont` 属性的对话框是模态样式的。在下一章中，你将看到如何为属性窗口实现你自己的自定义 UI 编辑器。

#### 使用默认属性值构建自定义控件

在 `CustomControlWithProperties` 示例中，所有属性都使用变量的常规默认值进行了初始化——空字符串、零、空字体或空颜色。在大多数情况下，最好将属性初始化为一些有意义的默认值。这会使你的控件易于其他开发者使用。

使用默认属性值涉及两个方面。你需要确保在控件的代码中初始化了属性，并且 Visual Studio .NET 能够理解这些默认值。后一点很重要，因为当 Visual Studio .NET 知道默认值时，它能够采取几个步骤来使属性编辑更加容易：

- 如果属性的值不是默认值，Visual Studio .NET 将以粗体显示该属性的值。例如，窗体或控件的 `Text` 属性的默认值是空字符串。如果你将此属性设置为其他任何值，它将以粗体显示。
- Visual Studio .NET 将为该属性提供一个上下文菜单，允许使用该控件的程序员将值重置为默认值。程序员可以右键单击属性值，然后从上下文菜单中选择“重置值”。
- Visual Studio .NET 可以生成稍微更高效的代码。

你可以在 Windows 窗体框架中的窗体和控件的属性上看到这种行为。

你必须采取两个步骤来将属性初始化为默认值，并让 Visual Studio .NET 正确处理这些值：初始化成员变量并在属性上设置一个特性。你将在下一个示例中看到这是如何工作的。

#### 创建具有默认属性值的自定义控件

我们将对上一节中构建的 `CustomControlWithProperties` 控件进行扩展，使其支持默认属性。首先重新创建 `CustomControlWithProperties` 控件，但这次将其（以及代表该控件的类）命名为 `CustomControlDefaultPropValues`。现在我们可以对其进行必要的更改。

当你声明包含属性值的私有成员变量时，将它们初始化为默认值。按如下方式更改 `CustomControlDefaultPropValues` 类中的成员变量声明：

```
private string displayText = "Hello, World";
private int displayCount = 3;
private Color textColor = Color.Red;
```



`private Font textFont = new Font("Times New Roman", 12); private Orientation textOrientation = Orientation.Vertical; private Point startingDisplayPoint = new Point(6, 6);`

接下来，我们需要使用一种机制来告知 Visual Studio .NET 我们的默认值。你可以使用两种机制来实现这一点。

告知 Visual Studio .NET 属性默认值的一种方法是在属性声明之前设置一个特性。为 `DisplayText`、`DisplayCount` 和 `TextDirection` 属性添加以下特性：

```
[DefaultValue("Hello, World")]
public string DisplayText
{
    get
    {
        return displayText;
    }
    set
    {
        displayText = value;
        Invalidate();
    }
}
```

```
[DefaultValue(3)]
public int DisplayCount
{
    get
    {
        return displayCount;
    }
    set
    {
        displayCount = value;
        Invalidate();
    }
}
```

```
[DefaultValue(Orientation.Vertical)]
public Orientation TextOrientation
{
    get
    {
        return textOrientation;
    }
    set
    {
        textOrientation = value;
        Invalidate();
    }
}
```

当属性的类型是其值可以作为参数列在特性中时（例如字符串、数字或枚举），这种方法效果很好。然而，当属性返回其他类型时，你需要使用另一种方法。

例如，`DefaultValue` 对 `Color` 不起作用，因为在 .NET 中根本无法将颜色指定为参数特性。在指定特性时，没有任何语法可以指定特性应运行构造函数，因此当属性包含在结构或对象中时，你必须编写一些代码。

对于属性返回字符串、数字或枚举以外的类型的情况，你可以使用基于 `Reset<PropertyName>()` 和 `ShouldSerialize<PropertyName>()` 方法的技术。使用这种技术，你可以为类提供方法，这些方法可以将属性重置为其默认值，并将给定属性与默认值进行比较。Visual Studio .NET 能够通过方法名称识别这些方法。更具体地说，你需要定义一个方法 `Reset<PropertyName>()`，用于将属性重置为其默认值，以及一个方法 `ShouldSerialize<PropertyName>()`，用于检查属性是否为其默认值。

对于 `TextColor` 属性，这些方法如下所示：

```
public void ResetTextColor()
{
    TextColor = Color.Red;
}

public bool ShouldSerializeTextColor()
{
    return TextColor != Color.Red;
}
```

对于其余属性，`Reset...()` 和 `ShouldSerialize...()` 方法如下：

```
public void ResetTextFont()
{
    TextFont = new Font("Times New Roman", 12);
}

public bool ShouldSerializeTextFont()
{
    return ! TextFont.Equals(new Font("Times New Roman", 12));
}

public void ResetStartingDisplayPoint()
{
    StartingDisplayPoint = new Point(6, 6);
}

public bool ShouldSerializeStartingDisplayPoint()
{
    return StartingDisplayPoint != new Point(6, 6);
}
```

将这些方法添加到 `CustomControlDefaultPropValues` 类中，并编译该自定义控件。

> **注意** 如果你非常细心，可能会注意到这种技术让人联想到旧的魔法命名技术，而如今这些技术通常被认为是不良的编程实践。可以说这是一种不幸的设计，但在这个案例中，Visual Studio .NET 就是这样设计的，所以我们只能接受它。

#### 测试具有默认属性值的自定义控件

现在我们可以添加一个测试应用程序了。和之前一样，创建一个 Windows 窗体应用程序，并使用工具箱将自定义控件添加到窗体中。完成此操作后，你会立即看到这些值没有以粗体显示，因为当前值就是默认值。更改一些值后，Visual Studio .NET 会以粗体显示属性值，表明这些值不再是默认值。右键单击已更改的值，可以看到允许你重置属性值的上下文菜单。

当然，这并不会改变控件的运行时行为。然而，它确实让开发人员在使用 Visual Studio .NET 编写代码时，使用该控件变得更加方便。

> **注意** 对于每个属性，你应该要么使用 `DefaultValue` 特性，要么使用 `Reset<PropertyName>()` 和 `ShouldSerialize<PropertyName>()` 方法，但不能两者都使用。

#### 检查由更改的属性值生成的代码

我之前提到过，告知 Visual Studio .NET 默认属性值可以让它生成稍微高效一些的代码。在本节中，你将通过检查更改值后生成的代码来了解其工作原理。

在 `CustomControlDefaultPropValues` 示例中，将某些属性更改为非默认值。按表 11-3 所示更改属性值。

**表 11-3.** *自定义控件的新属性值*

| 属性 | 值 |
|----------|-------|
| DisplayCount | 5 |
| DisplayText | Goodbye, World |
| TextColor | Lime |

现在，打开包含自定义控件的窗体的代码编辑器，查看 IDE 添加了哪些代码来实现这些新值。单击解决方案资源管理器窗口顶部工具栏中的“显示所有文件”按钮。然后点击 `Form1.cs` 左侧的 + 号。这将允许你看到 `Form1.Designer.cs` 文件，其中包含 Visual Studio 为使用此自定义控件而生成的代码。打开 `Form1.Designer.cs`。在代码编辑器中，点击 Windows 窗体设计器生成的代码左侧的 + 号来展开代码。

找到将属性初始化为其默认值的代码。它应该类似于这样：

```
//
// customControlDefaultPropValues1
//
this.customControlDefaultPropValues1.DisplayCount = 5;
this.customControlDefaultPropValues1.DisplayText = "Goodbye, World";
...
...
...
this.customControlDefaultPropValues1.TextColor = System.Drawing.Color.Lime;
...
```

你可以看到这三行代码负责设置你从默认值更改过的属性。由于其他两个属性被设置为其默认值，Visual Studio .NET 知道不需要生成设置它们的代码。它们将在自定义控件构造时被设置为其默认值。这就是节省之处：如果 Visual Studio .NET 不知道这些是默认值，它会提供冗余代码来再次初始化这些值。对于像这样一个简单的控件，效率提升不大，但对于一个包含许多组成控件的非常复杂的控件，这种节省可能会变得非常显著。

请注意，将成员变量初始化为你在 `DefaultValue` 特性或 `Reset<PropertyName>()` 和 `ShouldSerialize<PropertyName>()` 方法中指定的相同值非常重要。这是一个手动过程，没有自动化的方法可以确保自定义控件开发者正确完成。如果你操作不当，使用该自定义控件的程序员将会遇到一些令人困惑的行为。

#### 构建可聚焦的控件

在本节中，我们将探讨确保控件行为正确的另一个方面。我们将研究控件获得或失去焦点时会发生什么。

你可能会希望大多数自定义控件能够参与 Windows 窗体的焦点机制。这涉及以下几点：

- 允许用户通过 Tab 键将焦点移到控件上，以及从控件移开并移到其他控件上。
- 当用户通过 Tab 键将焦点移到控件上时，给用户一些视觉提示，表明控件已获得焦点。
- 如果需要，允许通过助记键（快捷键）将焦点转移到控件上。



如果焦点当前未被其他可以接收文本输入的控件（例如`TextBox`）持有，用户可以通过按下热键（或`Alt`加该键）将焦点移动到该控件，并在某些情况下触发该控件的操作（例如，`CheckBox`控件会切换其选中或未选中状态）。

- 如果控件被禁用，其外观应反映此状态。

在讨论可聚焦控件的实现时，有一个重要的概念：*焦点提示*。

#### 理解焦点提示

许多开发者可能没有意识到，Windows 用户界面的一个方面是，许多控件（包括`Button`控件）有两种独立的焦点指示。考虑一个没有焦点的按钮：

现在看一个具有焦点的 Windows 按钮。注意这里的细微差别——按钮周围有一个黑色轮廓。

![Image 158](img/index-288_1.png)

第 11 章 ■ Windows Forms 自定义控件的架构与设计

**271**

最后，这是一个具有焦点的 Windows 按钮，但这次文本周围还有一个虚线框，并且助记字符（热键），本例中的*O*，带有下划线：这两个具有焦点的“确定”按钮之间的区别在于，对于第一个按钮，用户仅在包含该控件的容器中使用了鼠标。第二个按钮则显示了用户还使用键盘在控件之间导航（例如，通过按`Tab`键）的情况。

用更专业的术语来说，在第二个具有焦点的“确定”按钮示例中，*键盘焦点提示*已被激活。在 Windows 2000 及更高版本中，存在一种行为，即隐藏键盘焦点提示，直到用户执行键盘操作（如按`Tab`键）。这样做的理念是，如果用户仅使用鼠标操作用户界面，隐藏键盘焦点提示可以使界面看起来更简洁，视觉噪音更少。请注意，当用户按`Tab`键在控件之间切换时，会出现虚线框，而当用户按下`Alt`键时，热键的下划线会出现。

要确定控件是否具有焦点，请使用`ContainsFocus`属性。要确定是否应显示键盘焦点提示，请使用`ShowFocusCues`属性。为了使控件行为正确，您的绘制例程应反映这两个属性的使用情况。

要查看此行为，您需要确保 Windows 2000 或 Windows XP 配置正确。您可以在“显示属性”对话框（通过“控制面板”打开，或右键单击桌面）的“效果”选项卡下找到相应的设置。在 Windows 2000 中，确保选中“隐藏键盘导航指示符，直到我使用`Alt`键”复选框。在 Windows XP 中，在“显示属性”对话框的“外观”选项卡下，单击“效果”按钮。在“效果”对话框中，确保选中“隐藏为键盘导航而带下划线的字母，直到我按`Alt`键”复选框。

#### 实现可聚焦控件

构建一个正确实现聚焦功能的简单自定义控件的一般步骤如下：

- 编写一个通用的绘制例程，该例程在适当时显示焦点提示（即那些无论用户是否使用键盘都始终存在的焦点提示），并在适当时显示键盘焦点提示，并根据控件是启用还是禁用状态正确绘制控件。
- 编写一个调用该绘制例程的`Paint`事件。
- 为`ChangeUICues`事件编写事件处理程序。当 Windows 检测到焦点或焦点提示的某些方面可能已更改时，会引发此事件。
- 当收到指示控件刚刚获得焦点的`GotFocus`事件时，重新绘制控件。
- 当收到控件失去焦点时引发的`LostFocus`事件时，重新绘制控件。

![Image 159](img/index-289_1.png)

![Image 160](img/index-289_2.png)

**272**

第 11 章 ■ Windows Forms 自定义控件的架构与设计

- 重写`ProcessMnemonic()`方法。此方法在`Control`类中定义。它应用于检查用户按下的键是否是控件的助记键，如果是，则执行相应的操作。`Control`中的默认实现不执行任何操作。
- 处理`Click`事件，或任何所需的鼠标事件。
- 编写任何所需的`KeyDown`或`KeyUp`事件处理程序，以便用户可以使用键盘操作控件。

在下一节中，您将执行这些活动来构建一个简单的可聚焦自定义控件。

#### 创建可聚焦控件

在本节中，我们将构建一个展示正确聚焦行为的控件。该控件的功能类似于按钮，但我们将不使用`Button`类，而是自行编写所有绘制和响应用户事件的代码，以便您了解如何实现。

由于我们不想陷入绘制按钮凸起或凹陷外观的代码细节中，该控件看起来将像一个面板，但当它获得焦点时，会以选定的背景色（默认为`Color.LightBlue`）显示（尽管我们将构建以编程方式更改此颜色的能力）。图 11-6 显示了该控件。

**图 11-6.** *可聚焦控件*

在图 11-6 中，控件的文本已设置为字符串`&Focus`，正如示例中所做的那样。此文本内置于控件中，但可以在创建控件实例时设置。`&`本身不显示，但表示其后的字符*F*将是此控件实例的热键。

如果要显示键盘提示，控件将带有虚线边框，就像真正的按钮一样（当然，热键将带有下划线），如图 11-7 所示。

**图 11-7.** *具有焦点的`FocusableControl`*

![Image 161](img/index-290_1.png)

![Image 162](img/index-290_2.png)

第 11 章 ■ Windows Forms 自定义控件的架构与设计

**273**

如果控件没有焦点，它不会以浅蓝色显示其背景，而只会使用默认的控件背景色。

单击该按钮将弹出一个对话框，提示控件已被单击，如图 11-8 所示。

**图 11-8.** *单击可聚焦按钮*

如果在控件具有焦点时按下`Enter`键或空格键，您将看到一个类似的对话框，提示已按下其中一个键。

如果控件被禁用，它也可以显示为灰色，如图 11-9 所示。

**图 11-9.** *禁用的可聚焦控件*

##### 创建控件

像往常一样，第一步是创建一个新的 Windows 控件库项目，这次将其命名为`FocusableControl`。将`UserControl1.cs`文件重命名为`FocusableControl.cs`，并将基类更改为`System.Windows.Forms.Control`。

在`FocusableControl.cs`模块的顶部，为`System.Drawing.Drawing2D`命名空间和`System.Drawing.Text`命名空间添加`using`语句，因为我们将使用这些命名空间中的类：

```
using System;
using System.Collections;
using System.ComponentModel;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Drawing.Text;
using System.Data;
using System.Windows.Forms;
```

**274**

第 11 章 ■ Windows Forms 自定义控件的架构与设计

向`FocusableControl`类添加以下私有成员变量：

```
private Color focusColor = Color.LightBlue;
```

此字段将包含控件获得焦点时用作背景色的颜色。我们将允许更改此颜色，并且显然，如果更改，控件需要重新绘制，因此我们添加以下公共属性：

```
public Color FocusColor
{
    get
    {
        return focusColor;
    }
    set
    {
        focusColor = value;
        Invalidate();
    }
}
```



我们还希望 `FocusColor` 属性在属性窗口中正确显示：如果未使用默认值，则以粗体显示。这次我们将使用上一示例中演示的 `Reset`/`ShouldSerialize` 技术。添加以下代码：

```
public void ResetFocusColor()
{
    FocusColor = Color.LightBlue;
}

public bool ShouldSerializeFocusColor()
{
    return FocusColor != Color.LightBlue;
}
```

#### 绘制控件

让我们检查绘制控件所需的代码。在编写此类自定义控件时，有许多情况需要根据状态变化重新绘制控件。例如，如果某个属性更改了自定义控件的颜色，更改该属性将需要重新绘制控件。最有效的方法是编写一个基于当前状态绘制控件的例程，并在控件外观可能发生变化或引发 `Paint` 事件时调用该例程。

将以下私有方法添加到类中：

```
private void drawButton(Graphics g)
{
    if (ContainsFocus)
    {
        // 使用焦点颜色绘制
        Brush b = new SolidBrush(FocusColor);
        g.FillRectangle(b, ClientRectangle);
        b.Dispose();
    }
    else
    {
        // 使用 BackColor 绘制
        Brush b = new SolidBrush(BackColor);
        g.FillRectangle(b, ClientRectangle);
        b.Dispose();
    }

    // StringFormat 类用于在自定义控件中居中显示文本。
    // 此外，它还负责正确处理助记符的绘制。
    StringFormat sf = new StringFormat();
    sf.Alignment = StringAlignment.Center;
    sf.LineAlignment = StringAlignment.Center;

    if (ShowKeyboardCues)
        sf.HotkeyPrefix = HotkeyPrefix.Show;
    else
        sf.HotkeyPrefix = HotkeyPrefix.Hide;

    if (Enabled)
    {
        // 如果控件已启用，文本颜色为 ForeColor
        Brush fb = new SolidBrush(ForeColor);
        g.DrawString(Text, Font, fb, ClientRectangle, sf);
        fb.Dispose();
    }
    else
    {
        // 如果控件未启用，首先以白色绘制文本，偏移
        // 一个像素向上和向左，然后以 DarkGray 绘制文本
        g.TranslateTransform(-1, -1);
        g.DrawString(Text, Font, Brushes.White, ClientRectangle, sf);
        g.ResetTransform();
        g.DrawString(Text, Font, Brushes.DarkGray, ClientRectangle, sf);
    }

    // 在客户端矩形内部绘制虚线
    if (ShowFocusCues && ContainsFocus)
    {
        Rectangle r = ClientRectangle;
        r.Inflate(-4, -4);
        r.Width--;
        r.Height--;
        Pen p = new Pen(Color.Black, 1);
        p.DashStyle = DashStyle.Dot;
        g.DrawRectangle(p, r);
    }
}
```

这个方法中涉及的内容相当多。我们首先测试控件是否具有焦点，如果是，则填充背景色：

```
if (ContainsFocus)
{
    .
    .
    .
}
```

`ContainsFocus` 是一个布尔属性，我们的类从 `Control` 类继承而来。如果控件具有焦点，则返回 `true`。

代码的下一部分涉及显示控件的文本。为此，我们再次使用辅助类 `System.Drawing.StringFormat`。我们设置 `StringFormat` 对象的 `LineAlignment` 属性，以指示 `DrawString()` 在水平和垂直方向上居中文本。更有趣的是控制热键下划线的代码：

```
if (ShowKeyboardCues)
    sf.HotkeyPrefix = HotkeyPrefix.Show;
else
    sf.HotkeyPrefix = HotkeyPrefix.Hide;
```

`ShowKeyboardCues` 是 `Control` 类中实现的另一个布尔属性。如果系统检测到我们应该显示键盘提示（换句话说，如果用户已经开始使用按键在窗体中导航），则返回 `true`。如果要显示键盘提示，我们希望为此控件添加热键（或助记键）的下划线，我们可以通过将 `StringFormat.HotkeyPrefix` 属性设置为枚举值 `HotkeyPrefix.Show` 来让 `Graphics.DrawString()` 实现这一点。（`HotkeyPrefix` 枚举定义在 `System.Drawing.Text` 命名空间中。）`Graphics.DrawString()` 会将文本中第一个前面带有 `&` 的字符识别为热键。

设置好 `StringFormat` 对象后，我们绘制字符串：如果控件已启用，则使用正常的前景色；如果已禁用，则使用灰色。

最后，如果启用了键盘提示，我们需要在控件周围绘制虚线。这就是 `drawButton()` 方法中最后一个 `if` 块的目的：

```
// 在客户端矩形内部绘制虚线
if (ShowFocusCues && ContainsFocus)
{
    .
    .
    .
}
```

如果在此例程绘制自定义控件的背景色时控件具有焦点，则无论是否应显示键盘焦点提示，它都会以 `FocusColor` 绘制控件。但是，仅当 `ShowFocusCues` 和 `ContainsFocus` 都为 `true` 时，我们才在客户端矩形内部绘制虚线。

#### 调用绘制控件的方法

现在我们已经定义了 `drawButton()` 方法，需要确保在适当的时候调用它。最明显的情况是引发 `Paint` 事件时。因此，我们将添加一个 `Paint` 事件处理程序。按常规方式执行此操作：在设计器视图的属性窗口中单击事件按钮，然后双击 `Paint` 事件。我们需要添加到处理程序中的代码如下：

```
private void FocusableControl_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    drawButton(e.Graphics);
}
```

我们还需要为控件外观发生变化的情况添加处理程序。这可能在以下情况下发生：

- 用户界面提示发生变化。
- 控件获得或失去焦点。
- 控件被启用或禁用。
- 按下助记键。（我们将在下一节中处理这种情况。）

这些是我们必须在代码中处理的情况。还有其他情况，例如控件显示或隐藏，但这些已由 `Control` 类处理。

首先，让我们介绍用户界面提示发生变化的情况。Windows 窗体会在不同时间确定应更改用户界面提示。例如，如果当前未显示键盘焦点提示，并且用户按下一个键，Windows 窗体可能会决定现在应显示键盘提示。发生这种情况时，Windows 会引发 `ChangeUICues` 事件。我们按如下方式实现此事件的处理程序：

```
private void FocusableControl_ChangeUICues(
    object sender, System.Windows.Forms.UICuesEventArgs e)
{
    if (e.ChangeFocus || e.ChangeKeyboard)
    {
        Graphics g = CreateGraphics();
        drawButton(g);
        g.Dispose();
    }
}
```

请注意，此示例通过直接调用 `drawButton()` 来实现处理程序。如果你愿意，可以简单地调用 `Control.Invalidate()` 来引发 `Paint` 事件，这将产生相同的效果。

现在让我们考虑控件获得或失去焦点的情况。对于简单情况，`Control` 类提供了 `Enter` 和 `Leave` 事件。但是，我们不会使用这些事件。相反，我们将为 `GotFocus` 和 `LostFocus` 事件提供事件处理程序。这些事件与 `Enter` 和 `Leave` 类似，但在更低的级别上工作。当您像我们这里一样手动处理 UI 提示绘制事件等任务时，建议使用它们。



通常，在为自定义控件实现事件时，可以让 Visual Studio .NET 完成大部分内务处理。你可以打开自定义控件的设计窗口，然后打开属性窗口。点击事件按钮（黄色小闪电图标）即可查看事件列表。接着双击需要实现的事件，IDE 会自动创建一个空的事件处理程序，并自动在控件的 `InitializeComponent()` 方法中注册该事件处理程序，该方法位于代码编辑器中控件对应的组件设计器生成的代码段内。

然而，处理 `GotFocus` 和 `LostFocus` 事件则有所不同。这些事件的 `Browsable` 属性被设置为 `false`，因此你无法在属性窗口中看到它们，这反映了这些事件是相对底层的事件，只有在处理相当高级的任务时才应为其提供处理程序。事实上，如果不小心处理这些事件的代码，可能会导致应用程序停止响应。在这两个事件中，你只应做一件事，且仅此一件，那就是修改自定义控件的外观。

由于 `Browsable` 属性被设置为 `false`，我们需要手动注册事件处理程序，这意味着要修改控件的构造函数中的代码。

```
public FocusableControl()
{
    InitializeComponent();
    this.GotFocus += new EventHandler(FocusableControl_GotFocus);
    this.LostFocus += new EventHandler(FocusableControl_LostFocus);
}
```

现在我们可以实现事件处理程序：

```
private void FocusableControl_GotFocus(
    object sender, System.EventArgs e)
{
    Graphics g = CreateGraphics();
    drawButton(g);
    g.Dispose();
}

private void FocusableControl_LostFocus(
    object sender, System.EventArgs e)
{
    Graphics g = CreateGraphics();
    drawButton(g);
    g.Dispose();
}
```

#### 启用助记键

当用户按下某个键时，Windows Forms 会给每个控件一个机会来检查该键是否为该控件的助记键，如果是，则处理该按键。Windows 通过针对每个控件调用虚方法 `Control.ProcessMnemonic()` 来实现这一点，并将按下的字符作为参数传递。如果所有控件都拒绝处理，则该事件会向上冒泡到容器控件和窗体，直到某个控件通过从 `ProcessMnemonic()` 返回 `true` 来表示它已接受该按键。`Control` 的默认 `ProcessMnemonic()` 实现不执行任何操作，并且始终返回 `false`。

要处理助记键按键，你需要重写控件的 `ProcessMnemonic()` 方法。如果你的控件既已启用又可见，并且按下的字符是控件的助记字符，那么你的方法应执行相应的操作并返回 `true`。否则，你的方法应返回 `false`。

将 `ProcessMnemonic()` 方法添加到我们的类中，如下所示：

```
protected override bool ProcessMnemonic(char charCode)
{
    if (Enabled && Visible && IsMnemonic(charCode, this.Text))
    {
        // 执行与助记键关联的操作
        // 将焦点移到我们的控件
        Focus();
        Graphics g = this.CreateGraphics();
        drawButton(g);
        g.Dispose();
        MessageBox.Show("助记键已按下");
        return true;
    }
    return false;
}
```

需要注意的一点是 `IsMnemonic()` 方法的使用。这是 `Control` 中定义的一个静态方法，它比较传入的字符和字符串，以确定该字符是否为该字符串的热键（即，前面带有 `&` 的第一个字符）。如果是，则 `IsMnemonic()` 返回 `true`；否则返回 `false`。我们可以将字符代码和控件的文本传递给此方法。这确实依赖于将控件的文本设置为能够标识热键的内容，但我们将在代码中这样做，因为我们会将控件的文本设置为 `&Focus`。`IsMnemonic()` 方法，以及 `StringFormat` 类中的特殊助记键功能，使得实现助记键功能变得容易。

请注意，由于当用户按下某个键时，系统会自动对窗体上的控件调用 `ProcessMnemonic()`，因此我们无需显式编写任何代码来调用该方法。

#### 响应用户事件

我们不会使用鼠标事件来实现完整的按钮式功能（即按下、释放、捕获鼠标等），但我们会为 `Click` 事件添加一个事件处理程序。`Click` 事件是可浏览的，因此你可以通过自动方式添加事件处理程序。

以下是 `Click` 事件处理程序：

```
private void FocusableControl_Click(
    object sender, System.EventArgs e)
{
    Focus();
    MessageBox.Show("控件已点击");
}
```

此方法在收到此事件时所做的第一件事就是将焦点移到我们的控件。然后，它执行控件被点击时应执行的任何操作。目前，该方法会弹出一个对话框。

让我们也为键盘事件添加一个事件处理程序，这样当控件获得焦点时，用户可以按下空格键或回车键。共有三个键盘事件，每个事件用于不同的目的，如表 11-4 所述。

**表 11-4.** *键盘事件*

| 事件      | 目的                                                         |
| --------- | ------------------------------------------------------------ |
| KeyDown   | 按键按下时发生一次。此事件用于操作不用于编辑文本的控件，例如按钮、树控件等。 |
| KeyPress  | 按键按下时发生。如果用户按住该键，该事件会以“键盘属性”对话框（从控制面板打开）中指定的速率重复触发。此事件用于编辑文本的控件。 |
| KeyUp     | 按键释放时发生一次。此事件可与 `KeyDown` 事件结合使用，以便在用户按下和释放按键时提供某种类型的视觉反馈。例如，如果你在对话框中按 Tab 键切换到某个按钮并按下空格键，该按钮在视觉上会被按下。当你释放空格键时，该按钮在视觉上会弹起。 |

出于此控件的考虑，我们想要为 `KeyDown` 事件实现一个处理程序：

```
private void FocusableControl_KeyDown(
    object sender, System.Windows.Forms.KeyEventArgs e)
{
    if (e.Alt == false &&
        e.Control == false &&
        e.Shift == false &&
        (e.KeyCode == Keys.Space ||
         e.KeyCode == Keys.Enter))
    {
        MessageBox.Show("空格键或回车键已按下");
        e.Handled = true;
        return;
    }
}
```

在此事件处理程序中，我们需要确保 Alt 键、Ctrl 键或 Shift 键未被按下。如果满足此条件，并且用户按下了空格键或回车键，我们就执行相应的操作。

#### 测试可聚焦控件

我们的 `FocusableControl` 控件现已准备就绪，因此我们需要编写一个容器窗体来测试它。在现有项目中，添加一个名为 `TestFocusableControl` 的新 Windows 应用程序，并使用常规过程将其设置为启动项目。

我们的测试工具将是一个 Windows 窗体应用程序，其中包含一个 `FocusableControl` 实例以及两个真实的按钮。其中一个按钮用于显示或隐藏



# 排版后的内容

一个用于控制；另一个用于启用或禁用。运行时，应用程序的外观将类似于图 11-10（当键盘提示处于使用状态时）。

**图 11-10.** *在测试应用程序中使用 FocusableControl*

创建项目后，应使用 Visual Studio .NET 的设计视图，从工具箱中将一个 `FocusableControl` 对象添加到窗体中。调整其大小至合适尺寸，并将控件的 `Text` 属性设置为 `&Focus`。然后，向窗体添加两个 `Button` 控件。

将第一个按钮的 `Name` 属性设置为 `btnEnableDisable`，并将其 `Text` 属性设置为 `&Disable`。

将第二个按钮的 `Name` 属性设置为 `btnShowHide`，并将其 `Text` 属性设置为 `&Hide`。

双击 `btnEnableDisable` 按钮，并按如下方式修改 `Click` 事件：

```
private void btnEnableDisable_Click(object sender, System.EventArgs e)
{
    btnEnableDisable.Text = focusableControl1.Enabled ? "&Enable" : "&Disable";
    focusableControl1.Enabled = !focusableControl1.Enabled;
}
```

双击 `btnShowHide` 按钮，并按如下方式修改 `Click` 事件：

```
private void btnShowHide_Click(object sender, System.EventArgs e)
{
    btnShowHide.Text = focusableControl1.Visible ? "&Show" : "&Hide";
    focusableControl1.Visible = !focusableControl1.Visible;
}
```

现在，您可以编译并运行测试应用程序，观察我们已实现的行为：

- 启动测试应用程序时，可以看到我们的控件获得了焦点。它首先获得焦点，因为它是您添加到应用程序中的第一个控件。
- 如果您按 Tab 键，可以看到控件失去和获得焦点；并且由于您使用键盘在控件之间移动，您将看到键盘提示出现在我们的控件和真实按钮上。
- 如果您禁用该控件，可以看到其禁用状态的外观。
- 在禁用状态下，您还可以看到该控件不再参与 Tab 键顺序。
- 您可以单击该控件，这会将焦点移至其上并显示一个消息框。
- 您可以隐藏或显示该控件。
- 当控件获得焦点时，您可以按空格键或 Enter 键，将会看到一个消息框。
- 如果控件已启用且可见，您可以按键盘上的 F 键，将会看到一个消息框。如果控件被禁用或不可见，则快捷键不再生效。

另请注意，如果您使用键盘从 Visual Studio .NET 启动测试应用程序，它将以键盘焦点提示可见的状态启动。如果您希望在没有键盘焦点提示的情况下查看测试应用程序，请使用鼠标启动它。从菜单栏中选择**调试** ➤ **启动**。

应用程序启动，键盘焦点提示被隐藏。现在，按 Tab 键，您可以看到键盘焦点提示出现。您可以看到此自定义控件具有与本机 Windows 按钮相同的焦点行为。

### 生成事件

正如我之前提到的，事件是 Windows 窗体架构的重要组成部分。在您目前看到的示例中，您一直在自由使用 Microsoft 定义的一些基本事件，例如 `Paint`。然而，您可能还会发现需要定义并引发与您的自定义控件相关的自定义事件。

事件是通过委托实现的，因此，首先我们将快速回顾一下委托。

#### 回顾委托

*委托*是一种引用类型，它引用类的静态方法或实例方法。委托的定义包括方法签名的规范。此签名必须与用于声明委托的方法的签名相匹配。

委托类似于*函数指针*，但比它们有一些优势。函数指针只能引用静态方法或未包含在类中的方法，而委托也可以引用实例方法。委托是类型安全的，并且在面向对象的语言中运行良好。

当您实例化一个委托时，您可以使用对对象和方法的引用来实例化它。然后，该委托将在该对象的上下文中执行。委托所引用的方法中的代码可以引用 `this` 对象，而 `this` 对象就是您用来实例化委托的那个对象。

函数指针和委托之间的另一个重要区别是，您可以将委托组合成包含多个方法。这被称为*多播委托*。当您调用委托时，它将调用多个方法，这意味着对于给定的事件，您可以有多个事件处理程序。这有时很有用。

声明一个返回值类型的多播委托是无效的。如果委托中的每个方法都返回一个值，那么对委托的调用应该返回什么值呢？

定义、声明和使用委托是一个三步过程：

- 编写委托定义。
- 声明并实例化一个我们委托定义类型的对象。
- 调用委托所引用的方法。

委托定义如下：

```
public delegate void MyDelegate(Object obj, EventArgs e);
```

您可以将委托声明为类的成员变量，如下所示：

```
public MyDelegate MyEvent;
```

如果您有一个这样声明的事件处理程序：

```
private void MyEventHandler(Object obj, EventArgs e)
{
    /*
    处理事件的代码放在此方法中。
    */
    Console.WriteLine("in MyEventHandler");
}
```

那么您可以像这样初始化您的委托变量：

```
this.MyEvent += new MyDelegate(this.MyEventHandler);
```

声明委托后，您现在可以调用它：

```
Object obj = this; // 此代码在将要引发事件的对象上下文中运行。
EventArgs args = new EventArgs(); // 在构造 args 后，根据需要进行初始化。
MyEvent(obj, args); // 调用委托。
```

*事件*是一种特殊类型的多播委托。它与多播委托略有不同，体现在两个方面：事件处理程序的签名存在某些限制，并且 C# 有一些额外的语法结构，使得使用事件更加容易。

声明事件和声明委托之间的唯一区别是在成员变量声明中使用了 `event` 关键字：

```
public event MyDelegate MyEvent;
```

使用 `event` 关键字使得 Visual Studio .NET 能够将 `MyEvent` 放入属性窗口的“事件”窗格中。

#### 向控件添加自定义事件

现在我们已经回顾了委托和事件，让我们向 `FocusableControl` 示例添加一个事件。目前，事件处理程序仅在单击控件或按下空格键、热键或 Enter 键时显示消息框。我们将修改这些处理程序，使它们引发我们定义的事件。然后由包含的窗体（或任何其他感兴趣的方）自行决定如何处理此事件，在我们的示例中，将再次通过显示消息框来处理。

我们将添加大量代码，但在此示例中，应用程序的功能不会有太大改变。然而，真正的意义在于，将这些操作链接到事件架构中，允许其他控件或类在需要时处理该事件。使用事件通常还意味着，在多线程应用程序中，事件处理程序将始终在用户界面线程上运行。

我们将修改我们的控件，使其生成一个名为 `FocusableControlEvent` 的自定义事件。这将允许我们随事件发送附加信息，例如事件是由鼠标、空格键、Enter 键还是快捷键生成的。



# 排版后的内容

首先，重新创建`FocusableControl`项目，并将类命名为`FocusableControlWithEvents`。首先，我们需要一个派生自`EventArgs`的类，它可以为事件的事件处理程序提供自定义信息。我们将这个类命名为`FocusableControlEventArgs`。

以下是其定义：

```csharp
public class FocusableControlEventArgs : EventArgs
{
    public enum FocusableControlEventType
    {
        Mouse,
        SpaceBar,
        Enter,
        Mnemonic
    }

    private FocusableControlEventType eventType;

    public FocusableControlEventType EventType
    {
        get
        {
            return eventType;
        }
        set
        {
            eventType = value;
        }
    }

    public FocusableControlEventArgs(FocusableControlEventType et)
    {
        eventType = et;
    }
}
```

在这段代码中，我们定义了一个枚举，描述了事件可能被引发的可能原因，并在`FocusableControlEventArgs`类中定义了一个属性，该属性设置或检索此枚举的实例作为`EventType`。

接下来，我们定义将表示事件的委托类型。将此委托定义添加到命名空间中：

```csharp
public delegate void FocusableControlEventHandler(
    object sender, FocusableControlEventArgs e);
```

重要的是，您必须将此类和委托添加到`FocusableControlWithEvents`类之后的命名空间中。如果您在`FocusableControlWithEvents`类之前将代码添加到命名空间中，Visual Studio .NET 会感到困惑，并且将无法再显示设计窗口。我们需要设计窗口才能使用属性窗口创建事件处理程序。

接下来，修改`FocusableControl`类的声明，以包含事件类型`FocusableControlEventHandler`，一个名为`FocusableControlClick`的公共成员变量：

```csharp
public class FocusableControlWithEvents : System.Windows.Forms.Control
{
    private Color focusColor = Color.LightBlue;

    public event FocusableControlEventHandler FocusableControlClick;
}
```

您刚刚看到了生成事件所需的整个基础结构。现在，让我们修改控件，在适当的位置引发事件，而不是弹出对话框。

通过添加以下代码修改`ProcessMnemonic()`方法：

```csharp
protected override bool ProcessMnemonic(char charCode)
{
    if (Enabled && Visible && IsMnemonic(charCode, this.Text))
    {
        // Perform action associated with mnemonic.
        // Moves focus to our control.
        Focus();
        Graphics g = this.CreateGraphics();
        drawButton(g);
        g.Dispose();

        // Raise the event
        FocusableControlEventArgs args = new FocusableControlEventArgs(
            FocusableControlEventArgs.FocusableControlEventType.Mnemonic);
        if (FocusableControlClick != null)
            FocusableControlClick(this, args);

        return true;
    }
    return false;
}
```

请注意，此代码会引发事件。是否运行任何代码来响应此事件，取决于是否有控件选择处理该事件。我们不会在`FocusableControlWithEvents`类本身中编写事件处理程序，但是当我们将控件放置在测试窗体中时，我们将让测试窗体实现一个处理程序。

测试`FocusableControlClick`并确保它不为`null`非常重要。在向它添加事件处理程序之前，它将为`null`。这将防止我们的控件在以下情况下生成异常：使用该控件的开发人员将控件放在窗体上，没有为控件编写事件处理程序，运行测试应用程序，并单击控件。

> **注意**：在实现其他事件时，验证委托不为`null`更为重要。如果您实现一个在自定义控件的`Paint`事件期间触发的事件，除非您在调用委托之前验证它不为`null`，否则您甚至无法显示设计窗口。

现在按如下方式修改`Click`事件：

```csharp
private void FocusableControl_Click(object sender, System.EventArgs e)
{
    Focus();

    // Generate the event
    FocusableControlEventArgs args = new FocusableControlEventArgs(
        FocusableControlEventArgs.FocusableControlEventType.Mouse);
    if (FocusableControlClick != null)
        FocusableControlClick(this, args);
}
```

`KeyDown`事件包含生成最后两种类型事件（`SpaceBar`和`Enter`）的代码：

```csharp
private void FocusableControl_KeyDown(
    object sender,
    System.Windows.Forms.KeyEventArgs e)
{
    if (e.Alt == false &&
        e.Control == false &&
        e.Shift == false &&
        (e.KeyCode == Keys.Space ||
         e.KeyCode == Keys.Enter))
    {
        // Generate the event
        FocusableControlEventArgs args;
        if (e.KeyCode == Keys.Space)
            args = new FocusableControlEventArgs(
                FocusableControlEventArgs.FocusableControlEventType.SpaceBar);
        else
            args = new FocusableControlEventArgs(
                FocusableControlEventArgs.FocusableControlEventType.Enter);
        if (FocusableControlClick != null)
            FocusableControlClick(this, args);

        e.Handled = true;
        return;
    }
}
```

接下来，编译自定义控件。我们需要修改测试应用程序以处理我们的新事件，但在属性窗口中可用该事件之前，您需要编译自定义控件。

### 使用自定义事件测试控件

对于测试应用程序，像之前一样创建一个 Windows 窗体应用程序，并将与之前示例中为`TestFocusableControl`应用程序创建的相同代码插入其中，但有一个例外：不要向窗体添加`FocusableControl`控件，而是添加一个`FocusableControlWithEvents`控件。

然后为`FocusableControlClick`事件添加一个处理程序。像往常一样，在设计视图中选择控件，然后在属性窗口中双击`FocusableControlClick`事件。

Visual Studio .NET 将创建一个空的事件处理程序，并在`InitializeComponent()`方法中设置事件处理程序的连接。按如下方式修改事件处理程序：

```csharp
private void focusableControlWithEvents1_FocusableControlClick(
    object sender, FocusableControl.FocusableControlEventArgs e)
{
    MessageBox.Show("Source of event is: " + e.EventType);
}
```

编译并运行应用程序。您现在可以操作控件，使其以四种可能的方式生成其事件。

### 从现有控件派生

构建自定义控件的另一种方法是从现有的 Windows 窗体控件派生。这种方法允许您执行以下操作：

- 利用控件的现有功能。
- 通过添加新属性来扩展控件。
- 通过处理控件的某些事件来更改功能。
- 通过生成新事件来扩展控件。

有几种场景下这种方法效果很好。例如，您可以对应用程序中所需的验证进行领域分析。确定可能的验证集后，您可以编写一个从`TextBox`控件派生的单一参数化自定义控件。您可以通过属性指定要应用于自定义`TextBox`控件每个实例的数据验证。

另一个例子是，您可以从`DataGrid`控件派生，并制作一个类似于电子表格的复杂控件。也许数据来自`DataSet`，并添加一些计算来计算附加值。这些计算可以通过属性来指定。

一个更特定于领域的应用可能是，您有大量的列表框或组合框，它们都显示同一值列表的一个或另一个子集。您可以从`ListBox`控件派生，并添加一个或两个属性，允许控件的用户指示应填充`ListBox`的哪个子集。类似地，您可以从`TreeView`和`TreeNode`控件派生类，以实现特殊的树视图，例如用于浏览文件系统的树视图。



#### 创建派生自 `TextBox` 控件的自定义控件

作为示例，我们将从 `TextBox` 控件派生，并添加一个允许指定简单验证的属性。我们将设计一个用于保存数值的文本框，并执行数据验证以确保其内容在给定范围内。该范围的上限和下限由属性定义，并可由客户端代码设置。如果客户端代码将上限设置为小于下限，则控件将检查其内容是否*位于*范围之外。表 11-5 列出了我们将在测试应用程序中使用的实际限制。

![Image 164](img/index-305_1.png)

**288** 第 11 章 ■ Windows Forms 自定义控件的架构与设计

**表 11-5.** *NumberTextBox 属性*

| **下限** | **上限** | **含义** |
|-----------|-----------|----------|
| 0.0       | 100.0     | `TextBox` 中的文本必须是介于 0.0 和 100.0 之间的数字 |
| 200.0     | 0.0       | `TextBox` 中的文本必须是小于 0 或大于 200.0 的数字 |

如果在验证过程中，控件检测到其内容超出范围（或根本不是数字），它会将自身的背景颜色更改为黄色。该控件还将提供一个布尔属性 `ContentsInRange`，用于指示其是否包含有效数据，客户端代码可使用该属性来决定是否执行其他操作。

在示例中，我们将在窗体上放置几个此类控件，如果文本框的内容超出范围，窗体将显示一个错误符号。将鼠标悬停在此错误符号上会弹出一个工具提示，显示错误消息。错误符号和关联的工具提示并非由我们的 `NumberTextBox` 类提供，而是由 .NET Framework 类库中提供的 `System.Windows.Forms.ErrorProvider` 类提供。

完整的运行代码将如图 11-11 所示。

**图 11-11.** *使用 `NumberTextBox` 控件*

在图 11-11 中，第一个 `TextBox` 包含有效内容（根据表 11-5，它接受 0 到 100 之间的数字），而第二个 `TextBox` 包含无效数字。当每个 `NumberTextBox` 控件引发 `Validating` 事件时，会执行验证。当控件失去焦点时，会引发 `Validating` 事件。

> **注意** 这是一个非常简单的示例，旨在演示从现有控件派生的原理。显然，在商业应用程序中，除非你要向控件添加一些更重要的功能，否则你可能不会费心编写代码从现有控件派生。对于次要功能，通常更容易直接使用现有控件，并通过包含窗体或控件中的方法对其进行操作。此外，如果你确实需要一个只允许用户输入数字的控件，你可能会发现现有的 `System.Windows.Forms.NumericUpDown` 控件更适合你的需求。

首先，在 Visual Studio .NET 中创建一个新的 Windows 控件库，并将其命名为 `NumberTextBox`。在解决方案资源管理器中，右键单击 `UserControl1.cs` 并将其重命名为 `NumberTextBox.cs`。然后，将 `NumberTextBox` 类的基类更改为 `System.Windows.Forms.TextBox` 类。

第 11 章 ■ Windows Forms 自定义控件的架构与设计

**289**

我们将向 `TextBox` 控件添加两个字符串属性：`RangeText` 和 `ValidationErrorMessage`。`RangeText` 属性包含允许的数字范围的下限和上限，以逗号分隔。我们选择将此属性作为单个字符串提供，而不是作为两个独立的数字属性，因为我们希望将范围的两个限制设置为一个单一属性。这在目前并不特别重要，但在下一章中，当我们进一步开发此示例以添加更多设计时支持时，它将变得重要。如果控件中的文本超出范围，`ValidationErrorMessage` 属性将返回一个描述问题的字符串。此属性是只读的。

然而，在我们开始编辑控件的代码之前，我们将定义一个类，该类表示如果任何客户端代码尝试为 `RangeText` 设置无效值（例如，非数字字符串）时将引发的异常。因此，在命名空间的底部，将此类添加到文件中：

```csharp
public class InvalidRangeTextException : ApplicationException
{
    public InvalidRangeTextException(string s) : base(s)
    {
    }
}
```

重要的是，此类必须添加到命名空间的*底部*。Visual Studio .NET 要求设计器使用文件中的第一个类。如果你将此添加到命名空间的开头，Visual Studio .NET 将无法为你的自定义控件打开设计窗口。

现在我们将编辑控件本身。首先，向 `NumberTextBox` 类添加三个私有成员变量。这些变量以文本和数字形式定义范围，并设置默认值：

```csharp
private string rangeText = "0,100";
private double low = 0, high = 100;
```

接下来，我们将定义允许设置或检查范围的属性。请注意，我们使用 `DefaultValue` 属性来告知 Visual Studio .NET 默认值：

```csharp
[DefaultValue("0,100")]
public string RangeText
{
    get
    {
        return rangeText;
    }
    set
    {
        if (value == null)
            throw new InvalidRangeTextException("Range text cannot be null");
        string[] v = ((string)value).Split(new char[] {','});
        if (v.Length != 2)
            throw new InvalidRangeTextException(
                "Range text should have format <f>,<f> where <f>=floating-point number");
```

**290** 第 11 章 ■ Windows Forms 自定义控件的架构与设计

```csharp
        try
        {
            low = double.Parse(v[0]);
            high = double.Parse(v[1]);
        }
        catch (FormatException)
        {
            throw new InvalidRangeTextException(
                "Validation parameters should have form <f>,<f> where <f>=floating point number");
        }
        rangeText = value;
    }
}
```

此属性的 `get` 访问器相当简单。`set` 访问器更复杂，因为我们需要验证要设置范围的文本是否为 `<数字>,<数字>` 格式，如果不是，则抛出异常。代码执行此操作，并将限制存储在字段 `low` 和 `high` 中，以便我们稍后可以轻松验证数据。

> **注意** 你可能想知道如果在“属性”窗口中尝试将字符串设置为无效值会发生什么。实际上，在设置属性时，Visual Studio .NET 实际上会针对控件调用 `set` 访问器。正如你在完成示例后能够验证的那样，Visual Studio .NET 将自动捕获任何异常并显示一个对话框，告诉你该值无效。

接下来，我们需要添加一个属性，该属性告诉我们输入到 `TextBox` 中的文本是否在范围内：

```csharp
[Browsable(false)]
public bool ContentsInRange
{
    get
    {
        double textBoxValue;
        // 检查值是否为数字
        try
        {
            textBoxValue = Double.Parse(this.Text);
        }
        catch (FormatException)
        {
            return false;
        }
```

第 11 章 ■ Windows Forms 自定义控件的架构与设计

**291**

```csharp
        // 如果 high < low，则检查数字是否在范围之外
        if (high < low)
        {
            if(textBoxValue < low && textBoxValue > high) return false;
            else
                return true;
        }
        // 如果 high >= low，则检查数字是否在范围内
        if (textBoxValue < low || textBoxValue > high)
            return false;
        return true;
    }
}
```

此代码中第一个值得注意的地方是，我们对其应用了一个新属性 `Browsable`。我在本章前面提到过，应用此属性并将其设置为 `false` 将阻止 Visual Studio .NET 在“属性”窗口中显示此属性，但这是你第一次看到此属性实际起作用。显然，测试内容是否在范围内是一个纯粹的运行时操作，因此在设计时在“属性”窗口中显示此属性毫无意义。如果我们不应用此属性，该属性将会显示，尽管它会变灰，因为它是一个只读属性。




就这一属性的实现而言，我们首先尝试将 `TextBox` 值的内容转换为 `double` 类型。如果 `TextBox` 包含像“hello”这样的字符串，则会抛出异常，我们必须捕获该异常。否则，我们可以检查该数字是否在所需范围内，如果是则返回 `true`。

我们需要编写的最后一个属性是当内容超出范围时要返回的错误消息：

```
[Browsable(false)]
public string ValidationErrorMessage
{
    get
    {
        if (ContentsInRange)
            return "";
        if (high >= low)
            return "值必须介于 " + low.ToString() +
                " 和 " + high.ToString() + " 之间";
        else
            return "值不得介于 " + high.ToString() +
                " 和 " + low.ToString() + " 之间";
    }
}
```

请注意，如果内容有效，此属性会返回空字符串，因为显然在这种情况下没有需要显示的错误消息。我们还将 `Browsable` 属性设置为 `false`，以防止该属性在属性窗口中显示。

我们需要添加的最后一段代码是一个 `Validating` 事件处理程序，当内容无效时将 `TextBox` 的背景变为黄色（如果内容正确则恢复为白色）。

单击设计窗口，按 `F4` 打开属性窗口，然后单击工具栏中的事件按钮。找到 `Validating` 事件并双击它，为其创建一个空的事件处理程序。

修改事件处理程序，添加执行验证的代码，如下所示：

```
private void NumberTextBox_Validating(
    object sender, System.ComponentModel.CancelEventArgs e)
{
    if (ContentsInRange)
    {
        this.BackColor = Color.White;
    }
    else
    {
        this.BackColor = Color.Yellow;
    }
    e.Cancel = false;
}
```

请注意，此事件处理程序接收一个 `CancelEventArgs` 实例。`CancelEventArgs` 是 .NET 允许处理程序通过将 `CancelEventArgs.Cancel` 属性设置为 `true` 来取消事件的方式。例如，此机制用于在存在未保存数据时阻止应用程序关闭。在验证的情况下，如果验证失败，你可能会选择取消事件。不过，我们在这里不会这样做。原因是取消 `Validating` 事件会阻止焦点离开控件，直到用户更正文本框的内容。这对于某些应用程序可能是合适的，但在这里，我们希望应用程序显示错误符号，同时仍允许用户在表单中导航。因此，即使验证失败，我们也始终将 `e.Cancel` 设置为 `false`。

这就是我们自定义控件的全部内容。编译它并将其添加到工具箱窗口中。我们剩下要做的就是构建一个应用程序来测试该控件。

#### 测试派生的自定义控件

向项目添加一个 Windows 应用程序，将其命名为 `TestNumberTextBox`，并将其设置为启动项目。

在设计窗口中，将两个 `NumberTextBox` 控件放置在测试应用程序的表单上，同时放置两个 `Label` 控件来标记文本框。使用属性窗口为两个 `NumberTextBox` 控件设置 `RangeText` 属性。对于第一个控件，将 `RangeText` 属性保留为默认值 `0,100`。对于第二个控件，将其设置为 `200,0`。

接下来，使用工具箱向表单添加一个 `ErrorProvider` 控件。由于 `ErrorProvider` 控件默认没有外观，因此在设计视图中它将由表单下方的一个图标表示。我们将使用这个 `ErrorProvider` 控件，在必要时从我们为两个 `NumberTextBox` 控件的 `Validation` 事件编写的事件处理程序中显示错误图标。在这种情况下，我们将为两个控件使用相同的事件处理程序，通过传递给处理程序的 `sender` 参数来区分是哪个控件触发了事件。

因此，在代码视图中，在 `Form1` 类中键入以下代码：

```
private void validationTextBox_Validating(
    object sender, System.ComponentModel.CancelEventArgs e)
{
```



```csharp
NumberTextBox.NumberTextBox tbSender = (NumberTextBox.NumberTextBox)sender; 
if (!tbSender.ContentsInRange)
{
    this.errorProvider1.SetError(tbSender, tbSender.ValidationErrorMessage);
}
else
{
    this.errorProvider1.SetError(tbSender, "");
}
```

这段代码使用了 `ErrorProvider.SetError()` 方法，该方法接受一个控件引用和一个字符串作为参数。如果字符串不为空，此方法会在控件旁放置那个红色错误图标，并添加一个包含给定错误消息的工具提示。如果字符串为空，`SetError()` 会从控件上移除任何现有的错误图标。请注意我们是如何从 `NumberTextBox` 自身检索错误消息的。

要将此代码附加到 `Validating` 事件，请使用“属性”窗口依次定位每个 `NumberTextBox` 的 `Validating` 事件。不要双击添加新的事件处理方法，而是单击箭头打开下拉列表框，然后选择您刚刚键入的方法名称，如图 11-12 所示。

**图 11-12.** *设置 Validating 事件处理程序*

请注意，每个控件的 `Validating` 事件现在都有两个事件处理程序：一个在 `NumberTextBox` 类自身内部，用于在出现错误时将控件涂成黄色；另一个在包含该控件的窗体中，用于添加错误图标。这展示了基于事件的架构如何允许不同的类为任何事件添加自己的处理逻辑。

现在应用程序已准备好编译和运行。通过输入各种值来测试 `NumberTextBox` 控件。

在下一章中，我们将从几个方面增强此控件，使其在设计时更方便地指定验证参数。

### 构建复合自定义控件

构建自定义控件的另一种方法是将其由任意数量的组成控件组合而成。

这种方法在多种情况下都很有用。例如，如果您正在构建一个会计应用程序，您可能希望为输入交易分配实现一些标准行为。或者您可能希望实现一个过滤列表框。您可以实现一个自定义控件，该控件具有与标准列表框相同的用户界面，并增加一个允许您输入过滤信息的文本框。当您在文本框中输入过滤信息时，您会更新列表框的内容以反映过滤条件。如果您正在构建一个数据库应用程序，您可能希望所有窗口的导航和数据库操作控件都相同。这可以成为在整个开发团队或整个公司内强制执行一致性的机制。

您可以为复合控件声明属性，这允许您在更高的抽象级别上进行参数化。例如，假设您有几个用于导航和操作数据库的按钮。您可以定义一个属性，允许您定义以下选项之一：

- 此窗口允许添加、更改、删除和搜索记录。
- 此窗口仅允许更改和搜索记录。
- 此窗口仅允许搜索记录。

基于此属性的值，您可以隐藏控件、移动它们、更改它们的文本等。大量功能将被封装在单个属性中。

您可以添加自己的高级事件。您可以处理组成控件的事件，如果需要，还可以将它们冒泡到复合自定义控件的使用者。

#### 创建复合控件

为了演示此技术，我们将构建一个包含四个按钮的自定义控件。我们将拥有一个包含数据库表名的属性，并根据此属性更改按钮的文本。我们将定义一个事件，指示用户是请求添加、更改、删除还是搜索。

创建一个名为 `DataButtons` 的新 Windows 控件库，并将 `UserControl1.cs` 重命名为 `DataButtons.cs`。在下一个对话框中单击“是”以将类名更改为 `DataButtons`。



![Image 166](img/index-312_1.png)

# 第 11 章 ■ Windows Forms 自定义控件的架构与设计

一如既往，当 Visual Studio .NET 基于 Windows 控件库模板创建新项目时，它会以 `UserControl` 作为基类来定义自定义控件。在本例中，这正是我们所需要的。

切换到设计视图并调整自定义控件的大小，使其变得更短更宽，以便能够水平容纳四个 `Button` 控件。将四个 `Button` 控件拖放到自定义控件上，并按图 11-13 所示进行定位。

**图 11-13.** *DataButtons 控件的布局*

按表 11-6 所示设置 `Button` 控件的属性。

**表 11-6.** *DataButtons 控件的属性值*

| **属性** | **Button 1** | **Button 2** | **Button 3** | **Button 4** |
| --- | --- | --- | --- | --- |
| `Text` | 添加 | 修改 | 删除 | 搜索 |
| `Name` | `btnAdd` | `btnChange` | `btnDelete` | `btnSearch` |

在 `DataButtons` 命名空间内，为我们的控件将要生成的事件声明以下类和委托。如前所述，在 Visual Studio .NET 2005 中，你必须在 `DataButtons` 类声明*之后*，在命名空间中声明此类。如果你在 `DataButtons` 类之前声明它，Visual Studio .NET 将不再识别该控件继承自 `UserControl`，并且不允许你在设计窗口中操作该控件。

```csharp
public class DataButtonsEventArgs : EventArgs
{
    public enum DataButtonsEventType
    {
        Add,
        Change,
        Delete,
        Search
    }

    private DataButtonsEventType eventType;

    public DataButtonsEventType EventType
    {
        get
        {
            return eventType;
        }
        set
        {
            eventType = value;
        }
    }

    public DataButtonsEventArgs(DataButtonsEventType et)
    {
        eventType = et;
    }
}

public delegate void DataButtonsEventHandler(
    object sender, DataButtonsEventArgs e);
```

向 `DataButtons` 类添加以下成员变量：

```csharp
private string tableName;
public event DataButtonsEventHandler DataButtonsEvent;
```

向 `DataButtons` 类添加以下公共属性：

```csharp
public string TableName
{
    get
    {
        return tableName;
    }
    set
    {
        tableName = value;
        btnAdd.Text = "添加 " + tableName;
        btnChange.Text = "修改 " + tableName;
        btnDelete.Text = "删除 " + tableName;
        btnSearch.Text = "搜索 " + tableName;
    }
}
```

在设计窗口中，双击“添加”按钮并添加以下事件处理程序：

```csharp
private void btnAdd_Click(object sender, System.EventArgs e)
{
    // 生成事件
    DataButtonsEventArgs args = new DataButtonsEventArgs(
        DataButtonsEventArgs.DataButtonsEventType.Add);
    if (DataButtonsEvent != null)
        DataButtonsEvent(this, args);
}
```

类似地，双击“修改”按钮并修改事件处理程序：

```csharp
private void btnChange_Click(object sender, System.EventArgs e)
{
    // 生成事件
    DataButtonsEventArgs args = new DataButtonsEventArgs(
        DataButtonsEventArgs.DataButtonsEventType.Change);
    if (DataButtonsEvent != null)
        DataButtonsEvent(this, args);
}
```

同样，对于“删除”按钮，添加以下代码：

```csharp
private void btnDelete_Click(object sender, System.EventArgs e)
{
    // 生成事件
    DataButtonsEventArgs args = new DataButtonsEventArgs(
        DataButtonsEventArgs.DataButtonsEventType.Delete);
    if (DataButtonsEvent != null)
        DataButtonsEvent(this, args);
}
```

最后，为“搜索”按钮添加以下代码：

```csharp
private void btnSearch_Click(object sender, System.EventArgs e)
{
    // 生成事件
    DataButtonsEventArgs args = new DataButtonsEventArgs(
        DataButtonsEventArgs.DataButtonsEventType.Search);
    if (DataButtonsEvent != null)
        DataButtonsEvent(this, args);
}
```

编译该控件。

#### 测试复合控件

向当前解决方案添加一个新的 Windows 应用程序，并将其命名为 `TestDataButtons`。按照常规步骤，将其设置为启动项目。

将 `DataButton` 控件从工具箱拖放到窗体上，调整其大小以便能看到所有按钮，并将 `TableName` 属性设置为 `Customers`。注意按钮文本的变化。

向窗体添加几个 `TextBox` 控件，以便有控件可以从我们的按钮通过 Tab 键切换焦点。在窗体中选择 `DataButtons` 控件，并打开“属性”窗口。

单击工具栏中的“事件”按钮。滚动找到 `DataButtonsEvent` 并双击它以创建一个空的事件处理程序。按如下方式修改事件处理程序：

```csharp
private void dataButtons1_DataButtonsEvent(
    object sender, DataButtons.DataButtonsEventArgs e)
{
    MessageBox.Show(e.EventType.ToString());
}
```

编译并运行应用程序。你将看到可以在控件之间通过 Tab 键切换焦点、点击按钮等操作。

至此，我们已经完成了不同自定义控件的示例。在本章的最后一节，我们将探讨设计良好控件的一些原则。

### 设计组件和自定义控件

当需要对计划中的组件和控件进行架构设计时，有两个问题需要思考：

- 应该构建哪些组件和控件？
- 组件和控件的编程接口应该是什么样的？

关于编程接口的问题可以进一步细分为三个问题：

- 需要哪些属性？
- 需要哪些方法？
- 应该引发哪些事件？

在本节中，我将介绍一种有助于回答这些问题的系统方法。

#### 使用非过程化构造

所有程序员都熟悉在构建应用程序时同时使用过程化代码和非过程化资源。定义对话框、菜单和字符串的 Windows 资源就是非过程化构造的典型例子。

你是否曾经构建过一个应用程序，在其中初始化了一个结构数组，然后使用该初始化数组来驱动程序？如果设计得当，这种技术允许你通过更改数组中的数据来改变程序的行为，而无需触及过程化代码。这是使用非过程化构造的另一个例子。许多程序员在使用 Microsoft 工具时都运用过这种非过程化编程方式。Visual Basic 和 Visual C++ 多年来一直提供此功能。

在对软件系统进行系统分析时，有许多方法可以对应用程序进行切分和剖析。你可以创建 UML 类图，可以构建 UML 序列图，可以创建数据流图，还可以使用用例（无论是文本形式还是图表形式）来记录整个系统。这种过程化与非过程化构造的划分，只是审视系统设计并从中获得洞见的另一种方式。它可以引导出更易于构建且更易于维护的应用程序。

这种技术并不能取代经典的面向对象设计。软件系统的某些方面必须通过经典方式进行分析。它是一种需要与其他设计方法结合使用的分析技术。然而，这种设计方法论对于设计组件和自定义控件尤其贴切。

当你带着分析哪些应该以非过程化方式实现、哪些应该以过程化方式实现的目光来审视问题时，需要关注一个特定的理念：应用程序的哪些部分具有非过程化性质，哪些部分具有过程化性质？如果你用过程化代码来实现本质上非过程化的东西，那么过程化代码往往会混淆对非过程化内容的描述。



# 架构与设计：Windows Forms 自定义控件

#### 非过程化构造

我们都有过这样的经历：看到一大段创建用户界面的代码。虽然我们可以阅读代码并辨别出用户界面是什么，但这并不直观。然而，当我们在设计窗口中查看用户界面，并在属性窗口中看到每个控件的属性时，用户界面就变得非常容易理解。

本质上是过程化的内容应该用过程化的方式描述，而本质上是非过程化的内容应该用非过程化的方式描述。当你的工具（此处指`Visual Studio .NET`和`.NET Framework`）没有提供与应用程序中的抽象相匹配的非过程化构造时，更好的做法是先构建实现这些非过程化构造的组件。

粗略估计，典型的程序员大约使用 25%的非过程化构造和 75%的过程化构造。（当然，你的情况可能有所不同。）我曾开发过非过程化构造占比超过 80%的应用程序，效果非常好。当然，在开发应用程序之前，我需要先构建实现非过程化构造的自定义控件，而这些自定义控件内部包含了大量的过程化代码。

> **注意** 有趣的是，`Visual Studio .NET`会将你的非过程化构造（组件的属性）存储为默认隐藏的过程化代码。不过，你无需过多关注 IDE 存储组件属性的具体方法。更重要的是，你查看和修改属性的方式应该是适当的，即属性窗口中的表格视图。

你越是将开发方向推向非过程化代码，构建和维护应用程序就越容易。以下是使用非过程化构造的主要好处：

- **更高的生产力：** 在开发系统时，如果你先使用非过程化构造构建更好的抽象，然后就可以“组装”系统。规格变更通常不需要修改过程化代码。
- **更高的可靠性：** 一旦你调试好某个非过程化构造，就可以在系统中使用该构造，且只需极少的调试。覆盖测试是验证每一行过程化代码是否已被执行的过程，如果未执行，则需要记录原因。你不需要对非过程化构造的使用进行覆盖测试。
- **更好的可维护性：** 记录属性及其用法比记录方法及其用法要容易得多。这使得向维护程序员传递知识变得更加容易。

应用程序设计者几乎不可能在编写应用程序规格时不出任何错误。然而，通过使用设计良好的组件和自定义控件，在许多情况下，开发后期发生的规格变更可以轻松适应，而且往往无需修改任何过程化代码。

**300**

第 11 章 ■ Windows Forms 自定义控件的架构与设计

在构建应用程序时，即使你只打算使用某个组件或自定义控件的单个实例，构建它也是有用的。原因在于，这允许你设计程序中数据驱动的部分。通过一个设计良好的组件，你只需更改组件的属性，就能改变应用程序的行为，而无需触碰代码。

#### 在组件设计中实现非过程化构造

那么，这种非过程化哲学如何应用于制作组件和控件的过程呢？这有一个五步流程：

1.  **审视应用程序，确定适合用非过程化构造实现的抽象。** 以用户界面为例，是否存在在整个应用程序中重复出现的特定验证？是否存在在多个窗口中重复出现的控件模式？然后，记录每个抽象及其功能。
2.  **既然知道了抽象的功能，就需要弄清楚为了完成所需工作，你需要知道什么。**
3.  **设计包含所需信息的属性。**
4.  **实现具有适当属性的控件。**
5.  **使用这些组件来组装你的应用程序。**

我倾向于定义比实际可能需要的更多的属性。我从未因为定义了更多属性而后悔，即使我从未使用某个特定属性来改变应用程序的行为。然而，我确实后悔过没有将组件的某个特定特性抽象出来并使其成为一个属性。

> **提示** 如果你创建了一个可能不会被使用的属性，你总是可以配置该属性，使其不会显示在`Visual Studio .NET`的属性窗口中。我们将在下一章讨论组件和自定义控件的设计时配置时，了解如何做到这一点。

描述这种哲学的一个稍微简单的方式是：

- **制作更多的自定义控件，并赋予它们更多的属性。**

如果为了实现某个特定功能，你可以在编写方法或创建属性之间选择，那么应该优先选择创建属性。

不要编写代码来验证文本框。相反，设计一个具有特殊属性（非过程化构造）的自定义控件，允许你以非过程化的方式指定验证。不要编写代码从远程源导入数据或向远程源导出数据。相反，构建一个允许你以非过程化方式指定导入/导出的组件。当你的组件成熟后，你会发现你会在一个又一个项目中反复使用这些组件，而无需修改。

第 11 章 ■ Windows Forms 自定义控件的架构与设计

**301**

任何时候，当你发现自己一遍又一遍地编写相同的代码时，这就是一个线索，表明存在一个可以泛化的抽象。不仅如此，你还应该分析你的应用程序，并提前确定你的抽象。

当然，你不可能以非过程化的方式指定所有内容。用户点击按钮时发生的事情，其本质就是过程化的。不过，这些过程应该简短而精炼。短事件处理程序比长事件处理程序更容易调试。

#### 设计事件

在设计事件时，你需要实现的事件通常非常明显。

一个`Button`控件需要一个`Click`事件。一个`TextBox`控件需要一个在文本更改时通知你的事件。

在设计事件时，有一个领域是开发人员应该注意的，并且有一些指导原则应该应用于设计这些类型的事件：

- **在事件发生之前，通知使用该控件的模块即将发生什么。** 换句话说，拥有一个指示焦点即将移动的事件。
- **让使用该控件的模块对即将发生的事情有一定的选择权。** 这就是可拒绝事件的概念。在`.NET Framework`中，这是通过`CancelEventHandler`委托实现的。
- **然后，在使用该控件的模块批准后，你才能执行操作。**

并非每个事件都符合此模型，你可能有一对事件，其中第一个事件告知某事即将发生并且是可拒绝的。第二个事件告知某事已经发生并且是不可拒绝的。`Control`类的`Validating`和`Validated`事件就是这种情况。

### 总结



# Windows 窗体自定义控件的体系结构与设计

在本章中，我们逐步构建了越来越复杂的自定义控件。基于此基础，您现在已掌握构建各种自定义控件所需的技能。

您了解到，自定义控件是具有可视化外观的组件。它们是承担额外职责的组件，例如自行绘制、处理事件和生成事件。您还了解到，可以构建三种主要类型的自定义控件：

- 从头开始构建
- 从现有控件派生
- 由多个现有控件组合而成

您学习了将控件添加到工具箱的机制，以及在构建使用自定义控件的应用程序时，如何添加对自定义控件的引用。

接下来，您学习了向控件添加属性，并了解到有两种方法可以告知 Visual Studio .NET 默认值：通过属性前的特性，或通过添加两个方法，Visual Studio .NET 将调用这两个方法来获取默认值并将属性重置为默认值。

导航是一个重要主题。您的自定义控件应行为正确，并具有与本机控件相同的用户界面提示。我们介绍了允许控件获得焦点并具有正确焦点提示的机制。

然后，我们快速回顾了委托和事件，并编写了几个生成自定义事件的控件。

从现有的 Windows 窗体控件派生自定义控件是一种开发更高级别抽象的强大技术。正如您在本章中所学，将此技术与构建复合自定义控件的技术结合使用，可以为您带来巨大的优势。

最后，我阐述了一种特定的组件设计理念：声明式编程。您看到了创建主要由数据驱动的组件和控件的一些好处。运用这种理念有时可以帮助您决定创建哪些组件和控件，并为它们设计属性和方法。

关于开发自定义控件的主题还有很多。具体来说，您可以增强使用您自定义控件的开发人员的**设计时体验**。在下一章中，我们将深入探讨设计时功能。

# 设计时支持

在本章中，我们将探讨一些方法，使您的控件能更好地与 Visual Studio .NET 集成，从而让其他开发人员更容易在他们的代码中使用您的控件。

您将学习如何通过以下几种方式提供设计时支持：

- 增强控件属性在“属性”窗口中的编辑方式。
- 允许 Visual Studio .NET 弹出一个模态对话框或下拉控件来编辑控件属性的值。
- 增强控件在“设计”视图中的显示方式。

顺便提一下，这意味着我们在本章中开发的任何代码都不会影响自定义控件在运行时的行为。相反，它将改善其他开发人员在设计时（当他们将您的控件构建到其他应用程序中时）使用您控件的方式。尽管如此，我们将要开发的概念仍然极其重要。作为使用 Visual Studio .NET 的开发人员，您期望能够轻松操作放置在窗体中的任何控件。那么，其他开发人员在操作您编写的控件时也会有类似的期望。在本章中，您将学习如何满足这些期望。

### 增强设计时支持

在大多数以前的组件技术中，某些增强的设计时支持是嵌入在设计工具中，而不是组件中。这意味着，即使您拥有一个非常复杂的自定义控件，您影响设计工具如何可视化表示该控件的能力也非常有限。只有某些控件——例如编辑控件、按钮等——其增强的设计时支持内置于 IDE 中，才具有代表实际控件的图形表示，或者允许直接操作其特性。相比之下，来自第三方的复杂自定义控件在 IDE 中可能仅显示为一个方框。

随着 .NET Framework 和 Visual Studio .NET 的出现，这一切都改变了。现在，控件设计时表示的所有方面都嵌入在控件本身中，而不是开发环境中。这对于所有控件都是如此，包括 Windows 窗体命名空间中的控件。您可以根据需要，将设计时表示做得尽可能复杂。

基本上，您可以改进属性在“属性”窗口中的操作方式，并改进控件整体在“设计”视图中的显示方式。

#### 在“属性”窗口中编辑属性

在大多数情况下，当您构建自定义组件和控件时，您可以在诸如 Visual Studio .NET 这样的 IDE 中使用它们。您可以将控件添加到“工具箱”窗口，并将它们从“工具箱”拖放到窗体的“设计”窗口。您可以选择窗体上的控件并编辑其属性。

但是，如果您的某个属性是一个类或结构，除非做出某些规定，否则您无法编辑该属性。对于这种类型的属性，您至少需要允许从结构创建字符串，以及从字符串创建结构。例如，如果您声明一个类型为 `Point` 的属性，您可以通过输入 `Point` 的两个分量（宽度和高度），用逗号分隔，以字符串形式编辑该属性。此外，对于 `Point` 结构，您可以将其视为一个*复合属性*，展开该属性并分别编辑宽度和高度。

此外，您还可以进行许多增强，以便更便捷地编辑复杂属性。您可以为您的属性设计一个自定义 GUI，以便使用该属性的开发人员可以通过某种直接操作方式来编辑该属性。您可以弹出一个包含多个字段、复选框、单选按钮等的模态对话框，以更直观的形式编辑复杂属性。

以下是从最简单到最复杂，您可以增强属性设计时支持的方式列表：

- 为属性分配默认值。
- 隐藏设计时不相关的属性，使其不显示在“属性”窗口中。
- 将属性分配到类别。
- 使用 `TypeConverter` 在属性和字符串之间进行转换。
- 创建可以使用 `TypeConverter` 展开和折叠的复合属性。
- 创建一个模态对话框，您可以在其中编辑属性。
- 创建一个下拉窗口，您可以在其中编辑属性。

在上一章中，您学习了如何为属性分配默认值和隐藏属性。通过使用 `Browsable` 特性，您可以阻止属性完全显示。`DefaultValue` 特性会使非默认值的属性值以粗体显示。

让我们在这里快速回顾一下设计时支持列表的其余部分。

![图 167](img/index-322_1.png)

#### 对属性进行分类

当您定义属性时，您也可以为其定义一个类别。当您在 Visual Studio .NET 中打开“属性”窗口时，您有两种查看选项：按类别查看属性，或按字母顺序排序查看。您可以通过“属性”窗口顶部的工具栏在这两个选项之间切换。



##### 属性分类时

当属性被分类后，你可以在“属性”窗口中折叠和展开类别。图 12-1 显示了按类别排序的属性，其中“布局”类别已折叠。

**图 12-1.** *按类别排序的属性*

#### 展开复合属性并转换为字符串

在“属性”窗口的层次视图中增加一个层级，你可以设计可展开和折叠的*复合*属性，同时这些属性也可以通过*字符串表示形式*直接编辑。这让你能进一步组织属性以便于编辑。在图 12-2 中，`StartingDisplayPoint`属性是一个可展开的复合属性。这样，开发者既可以独立编辑其 X 和 Y 分量，也可以编辑字符串表示形式（示例中的`6,6`）。

![图片 168](img/index-323_1.png)

**图 12-2.** *展开的复合属性*

你将在本章后面的“改进属性窗口中的编辑”部分学习如何创建诸如`StartingDisplayPoint`之类的属性。

#### 使用自定义属性编辑器

.NET Framework 中已为某些类型定义了多种自定义属性编辑器：

- 字体类型通过字体选择对话框进行编辑。
- 颜色通过颜色选择器进行编辑。
- `Anchor`属性允许你交互式地选择控件如何锚定到其容器控件的边缘。
- `bool`和`enum`属性通过下拉列表进行编辑，这与自定义属性编辑器类似。

这些自定义编辑器可以放在下拉位置，也可以作为模态对话框打开。

#### 在设计视图中编辑控件

对于复杂的自定义控件，你可以增强控件在设计图面上的显示方式。例如，如果你构建了一个复杂的电子表格控件，你可以更改其表示形式，以便使用该控件的开发者能够通过鼠标直接操作来更改列宽。

再举一个例子，某些控件（例如将其他控件组合在一起的控件）可能会占用屏幕空间，但默认情况下没有任何外观。在这种情况下，你至少需要绘制一条代表该控件的虚线，以便使用该控件的开发者能够操作它。

你将在本章末尾的“实现自定义设计器”部分了解更多关于改进控件这一方面的内容。

#### 对属性和事件进行分类

在上一章的示例中，当我们向自定义控件添加属性和事件时，它们默认被添加到“属性”窗口的“杂项”类别中。`Category`属性将使属性归入指定的命名类别下。

例如，考虑第 11 章中的`CustomControlDefaultPropValues`示例。该控件有几个与控件外观相关的属性，例如`DisplayText`和`DisplayCount`，因此它们应该位于“属性”窗口的“外观”类别中。你可以通过添加`Category`属性让它们出现在那里。此处显示的代码是针对`DisplayText`属性的。其他属性的代码相同。

```
[DefaultValue("Hello, World"), Category("Appearance")]
public string DisplayText
{
    get
    {
        return displayText;
    }
    set
    {
        displayText = value;
        Invalidate();
    }
}
```

该代码也可以写成如下形式：

```
[DefaultValue("Hello, World")]
[Category("Appearance")]
public string DisplayText
{
    ...
    ...
    ...
}
```

现在，当你打开“属性”窗口时，你会看到属性位于“外观”类别中，如图 12-3 所示。

![图片 169](img/index-325_1.png)

**图 12-3.** *分配到某个类别的属性*

在每个类别中，属性按属性名称排序。如果需要，你可以通过添加`ParenthesizePropertyName`属性来更改此排序，该属性会强制属性排到该类别的顶部，同时将其名称放在括号中。

请注意，在此示例中，所有属性都已应用了另一个类别`DefaultValue`。这不是必需的；这两个属性是独立的，因此你可以单独使用`Category`属性。但是，为所有可浏览的控件同时提供`DefaultValue`和`Category`是一种良好的编程实践，以便开发者更容易使用它们。

使用`Category`属性，你可以将每个属性放置到你希望的任何类别中。你可以使用现有的类别（例如“外观”），也可以通过选择提供给`Category`属性的字符串来创建自己的类别。

#### 改进属性窗口中的编辑

现在我们将回到上一章介绍的`NumberTextBox`自定义控件，并为其添加改进的设计时支持。在本节中，我们将重点介绍如何在“属性”窗口中编辑控件的属性。

在控件的当前形式中，可能的数字范围以字符串形式输入，例如`0,100`，因此开发者（或任何客户端代码）可以同时修改这两个值。一个改进是允许这些值一起编辑或单独编辑。这就是我们将在本节中实现的目标。该自定义控件的外观和行为将与`NumberTextBox`示例完全相同，但它将在“属性”窗口中具有增强的编辑功能，如图 12-4 所示。

![图片 170](img/index-326_1.png)

**图 12-4.** *NumberRange 复合属性*

如你所见，`NumberRange`属性是可展开的，因此你可以通过以字符串形式输入逗号分隔的值，或通过输入单独的 Low 和 High 分量来编辑它。

此外，此示例将演示如何允许对默认情况下不可用的属性进行 IDE 编辑。到目前为止，你只能在“属性”窗口中编辑某些数据类型的属性，例如字符串或点。如果你的某个自定义控件实现了一个你定义类型的属性，默认情况下，Visual Studio .NET 将不允许你在“属性”窗口中编辑该属性。这是因为 IDE 无法知道你对开发者应如何编辑该类型的意图。

使用你将在本节中学到的技术，你可以使你的属性在“属性”窗口中可编辑。事实上，在此示例中，`NumberRange`是我们将定义的一个结构体（也名为`NumberRange`）的实例。如图 12-4 所示，Visual Studio .NET 为该结构体的可能值提供了完整的编辑功能。正如你在编写示例代码时将看到的，添加此功能需要两个角色：

- 表示该属性的结构体（或类）
- 一个类型转换器类，它派生自`System.ComponentModel.TypeConverter`，并控制属性类型与已知类型（如字符串）之间的转换

此自定义控件与先前版本的`NumberTextBox`不会有太多公共代码，因此让我们从头开始创建一个新项目。创建一个新的 Windows 控件库项目，并将其命名为`DesignNumberTextBox`。

> **注意：** 对于此示例，我们将为解决方案和项目使用名称`DesignNumberTextBox`，但控件本身将命名为`NumberTextBoxA`，以区别于我们在第 11 章中创建的控件的`NumberTextBox`类。因此，如果你在阅读时创建此项目，则应对 C#文件进行相应的更改。或者，与本书中的所有示例一样，你可以直接从 Apress 网站`www.apress.com`的“下载”部分下载完整示例。

#### 定义 NumberRange 结构体



我们的新结构体`NumberRange`将执行数据验证。该结构体保存了上下限，并执行数据验证。它取代了之前版本`NumberTextBox`控件中使用的字符串。在实际应用中，你可以让这个结构体变得相当复杂，包含多种类型的数据验证。你会有一个用于所有验证类型的枚举，以及每种验证类型所需的一系列参数。不过在我们的示例中，验证只是简单地测试给定数字是否在指定范围内。

`NumberRange`结构体的定义如下所示。我们定义了几个成员字段来指定范围的上下限，以及相应的属性。

将此结构体添加到`DesignNumberTextBox`命名空间中，但要放在`NumberTextBoxA`类*之后*：

```
public struct NumberRange
{
    private double low;
    private double high;

    public NumberRange(double low, double high)
    {
        this.low = low;
        this.high = high;
    }

    public double Low
    {
        get { return low; }
        set { low = value; }
    }

    public double High
    {
        get { return high; }
        set { high = value; }
    }
}
```

由于此结构体将负责验证数据，我们还需要添加以下方法：

```
public bool Validate(string s)
{
    double val;

    // 检查值是否为数字
    try
    {
        val = Double.Parse(s);
    }
    catch (FormatException)
    {
        return false;
    }

    // 如果 high < low，则检查数字是否在范围之外
    if (high < low)
    {
        if (val < low && val > high)
            return false;
        else
            return true;
    }

    // 如果 high >= low，则检查数字是否在范围之内
    if (val < low || val > high)
        return false;
    return true;
}
```

此方法执行的操作与上一章示例中`NumberTextBox`类的`ContentsInRange`属性完全相同，区别在于由于需要将字符串作为参数传入，它现在是一个方法而非属性。回顾上一章的内容，如果上限低于下限，我们将其解释为要求数字应位于指定范围之外，而非之内。

至此，我们有了一个完整的数据验证结构体。但我们还没有让 Visual Studio .NET 能够编辑此类型的值，而这正是本示例的核心目的。要实现这一点，需要为结构体添加以下特性：

```
[TypeConverter(typeof(NumberRangeConverter))]
public struct NumberRange
{
    ...
    ...
    ...
}
```

到目前为止，我们还没有涉及太多新领域。接下来才是有趣的部分。

**创建 TypeConverter 派生类**

为了让使用我们控件的开发者能够编辑这个新属性，我们需要为这个类创建一个`TypeConverter`。`TypeConverter`类为我们做两件事。首先，它允许开发者以字符串形式编辑属性。开发者编辑字符串的方式将与之前版本的自定义控件相同。换句话说，上下限参数将以逗号分隔的字符串形式查看和输入。然而，我们的参数将存储在我们自己的类中。`TypeConverter`还使我们的属性成为一个复合属性，我们可以在“属性”窗口中展开和折叠它。

`TypeConverter`提供的这两个功能都很重要。一些开发者更倾向于以字符串形式编辑属性，而不是展开属性；即使开发者更喜欢展开属性进行编辑，转换为字符串数据类型也很重要，因为当属性未展开时，字符串转换用于在“属性”窗口的右列中提供属性值。

`NumberRangeConverter`类派生自`TypeConverter`类，该类实现了四个主要功能领域：

*   在属性数据类型和字符串数据类型之间进行类型转换
*   从属性数据类型到`InstanceDescriptor`对象的类型转换



##### NumberRangeConverter 类与类型转换

##### 类型转换功能概述

`NumberRangeConverter` 类提供了两个主要功能领域：

- **子属性（Subproperties）**：使开发者能够展开/收缩属性
- **不可变数据类型的重新创建**：当数据类型不可变时重新创建

第一个功能领域是 `NumberRange` 结构与字符串之间的类型转换。我们与字符串数据类型之间进行转换，以便属性窗口可以在复合属性本身的右侧列中显示字符串。转换为字符串允许显示属性，而从字符串转换则允许开发者编辑复合属性（例如，在本示例中实现为逗号分隔的字符串）。

`NumberRangeConverter` 类的第二个功能领域是将属性数据类型转换为 `InstanceDescriptor` 类的实例。Visual Studio .NET 使用 `InstanceDescriptor` 对象生成修改 `NumberRange` 属性的代码。`InstanceDescriptor` 对象描述了 `NumberRange` 类的构造函数签名，代码生成器可以根据构造函数签名在 C# 中编写实例化代码。请注意，只需要进行单向类型转换：从 `NumberRange` 到 `InstanceDescriptor`。

尽管这些功能领域有不同的用途，但它们是在相同的方法中实现的，因此我们将从代码角度一起考虑它们。

##### 使用类型转换方法

要实现类型转换，必须实现四个方法：

- `CanConvertFrom()`：根据 `Type` 参数进行测试，并基于类型返回 `true` 或 `false`。
- `CanConvertTo()`：根据 `Type` 参数进行测试，并基于类型返回 `true` 或 `false`。
- `ConvertFrom()`：转换 `value` 参数（类型为 `object`），并返回参数类型（此处为 `NumberRange`）的对象。
- `ConvertTo()`：转换 `value` 参数（声明为 `object` 类型，但实际为 `NumberRange` 类型），并返回目标类型的对象，该目标类型可以是 `string` 类型或 `InstanceDescriptor` 类型。由于我们在 `CanConvertTo()` 方法中指定了这两种类型，因此它只会是这两种类型之一。

这些方法都定义在 `System.ComponentModel.TypeConvertor` 类中，您需要重写这些方法以提供自己的类型转换能力。

这四个方法都将 `ITypeDescriptorContext` 作为参数。通过此参数，您可以确定发起类型转换请求的实际控件，并可以确定该控件的容器，以防您需要这些信息来执行转换。在我们的示例中，我们不关心上下文是什么；我们的转换不受其影响。

此外，`CanConvertTo()` 和 `ConvertTo()` 方法接受一个 `CultureInfo` 类型的参数。您可以使用此信息来影响转换。例如，您可以使用此参数修改十进制数到字符串的转换，以便根据 `CultureInfo` 值正确进行转换。在我们的示例中，我们不关心此参数。

##### 类定义与 `CanConvertFrom()` 方法

让我们从类定义和 `CanConvertFrom()` 方法开始。此方法需要做的就是返回一个值，以指示我们的类允许从字符串进行转换，以及基类支持的任何转换。同样，将此类添加到 `DesignNumberTextBox` 命名空间中，位于 `NumberTextBoxA` 类之后：

```csharp
public class NumberRangeConverter : System.ComponentModel.TypeConverter
{
    public override bool CanConvertFrom(
        ITypeDescriptorContext context, Type sourceType)
    {
        if (sourceType == typeof(string))
            return true;
        return base.CanConvertFrom(context, sourceType);
    }
```

接下来是从字符串实际执行转换的方法。此处的代码与第 11 章中 `NumberTextBox` 控件的先前版本非常相似。我们只需识别字符串中逗号的位置，并假设由逗号分隔的子字符串是低值和高值：

```csharp
    public override object ConvertFrom(
        ITypeDescriptorContext context, CultureInfo culture, object value)
    {
        if (value is string)
        {
            string[] v = ((string)value).Split(new char[] {','});
            if (v.Length != 2)
                throw new ArgumentException(
                    "number range string must be of form <low limit>,<high limit>");
            NumberRange nr =
                new NumberRange(double.Parse(v[0]), double.Parse(v[1]));
            return nr;
        }
        return base.ConvertFrom(context, culture, value);
    }
```

##### 转换为值的实现

现在我们需要做同样的事情，但转换为一个值。`CanConvertTo()` 方法需要返回一个值，以指示我们可以转换为字符串或实例描述符，或者基类支持的任何类型：

```csharp
    public override bool CanConvertTo(
        ITypeDescriptorContext context, Type destinationType)
    {
        if (destinationType == typeof(string))
            return true;
        if (destinationType == typeof(InstanceDescriptor))
            return true;
        return base.CanConvertTo(context, destinationType);
    }
```

同样，在告知 Visual Studio .NET 我们可以执行这些转换后，我们需要实现实际执行转换的方法：

```csharp
    public override object ConvertTo(
        ITypeDescriptorContext context, CultureInfo culture, object value, Type destinationType)
    {
        if (destinationType == typeof(string))
        {
            NumberRange nr = (NumberRange)value;
            return nr.Low + "," + nr.High;
        }
        if (destinationType == typeof(InstanceDescriptor))
        {
            NumberRange nr = (NumberRange)value;
            // Specify that we should use the two-parameter constructor
            return new InstanceDescriptor
                (typeof(NumberRange).GetConstructor(
                    new Type[2] {
                        typeof(double),
                        typeof(double)
                    }),
                new double[2] {
                    nr.Low,
                    nr.High
                });
        }
        return base.ConvertTo(context, culture, value, destinationType);
    }
}
```

转换为字符串的代码简单地将低值和高值以逗号分隔的格式拼接在一起。转换为实例描述符则提供有关用于属性的类型构造函数的信息。回想一下，`NumberRange` 有一个接受两个 `double` 参数的构造函数，用于填充 `Low` 和 `High` 属性：

```csharp
public NumberRange(double low, double high)
{
    ...
    ...
    ...
}
```

此代码返回一个 `InstanceDescriptor`，其中包含 Visual Studio .NET 可以理解的格式的信息。（有关 `InstanceDescriptor` 类的更多信息，请参阅 MSDN 文档。）

##### 实现子属性

类型转换器的第三个功能领域是实现子属性。为此，我们重写两个方法：`GetPropertiesSupported()` 和 `GetProperties()`。

我们对 `GetPropertiesSupported()` 方法的重写简单地返回 `true`，以指示此自定义类具有属性。我们对 `GetProperties()` 的重写需要返回一个 `PropertyDescriptorCollection` 类型的对象。`TypeDescriptor` 类有一个便捷方法，如果您传入一个类型，它会返回一个 `PropertyDescriptorCollection`。此方法使用反射获取 `NumberRange` 数据类型中所有属性的列表。如果我们想更改子属性列表，可以在返回之前修改 `PropertyDescriptorCollection`。

以下是两个重写的方法：

```csharp
public override bool GetPropertiesSupported(
    ITypeDescriptorContext context)
{
    return true;
}

public override PropertyDescriptorCollection GetProperties(
    ITypeDescriptorContext context, object value, Attribute[] attributes)
{
    PropertyDescriptorCollection properties =
        TypeDescriptor.GetProperties(typeof(NumberRange), attributes);
    return properties;
}
```

`GetProperties()` 方法接受一个 `ITypeDescriptorContext` 作为参数。我们可以使用它来确定发起请求的实际对象。

此外，`GetProperties()` 接受一个 `Attribute` 对象数组，用于过滤。



# 此参数的主要目的是筛选出所有 `Browsable` 属性设置为 `false` 的属性。事实证明，`TypeDescriptor` 类中有一个 `GetProperties()` 方法，它也接受一个属性数组，用于完全相同的目的。我们可以将 `Attribute` 数组传递给该方法，它就会为我们处理这个问题。

**316**

##### 处理不可变类

不可变类（例如 `System.String`）的对象一旦创建，就永远无法修改。

这意味着，如果你在“属性”窗口中编辑不可变类的属性值，Visual Studio .NET 将无法修改该对象。相反，它需要删除该对象，并使用新值创建一个新对象。

为了使 Visual Studio .NET 能够销毁并重建包含不可变复合属性值的对象，你需要在类型转换器类中实现两个方法：`GetCreateInstanceSupported()` 和 `CreateInstance()`。

`GetCreateInstanceSupported()` 应返回一个 `bool` 值，指示类型转换器类能否提供关于如何创建属性新实例的信息。你需要重写此方法并返回 `true`。

`CreateInstance()` 实际上返回构造属性实例所需的信息。你需要重写此方法并按如下方式实现。此示例代码描述了 `NumberRange` 类的情况，其构造函数接受两个参数，用于设置 `Low` 和 `High` 属性：

```
public override object CreateInstance(ITypeDescriptorContext context, IDictionary propertyValues)
{
    return new NumberRange((double)propertyValues["Low"], (double)propertyValues["High"]);
}
```

你可以使用 `IDictionary` 接口的索引器，传入属性的名称，然后将属性强制转换为正确的类型，接着调用 `NumberRange` 结构的构造函数，最后返回新创建的对象。

除非你的数据类型是不可变的，否则不应实现此功能。本章示例中介绍的 `NumberRange` 类并非不可变，因此这些考虑不适用于它。

#### 创建 `NumberTextBoxA` 控件

接下来要为 `DesignNumberTextBox` 控件检查的类是 `NumberTextBoxA`，它派生自 `System.Windows.Forms.TextBox`，代表我们正在开发的实际控件。此类与上一章中的 `NumberTextBox` 类类似，不同之处在于验证现在由新的 `NumberRange` 类控制。

我们首先声明一个成员字段来保存 `NumberRange` 验证器。我们还定义了一个静态的只读字段，用于保存 `NumberRange` 的默认值。拥有这个静态字段意味着，如果我们决定更改默认值，可以轻松实现。

```
public class NumberTextBoxA : System.Windows.Forms.TextBox
{
    private static readonly NumberRange defaultNumberRange =
        new NumberRange(0,100);
    private NumberRange numberRange = defaultNumberRange;
```

私有成员变量之后是属性本身。这些属性与我们之前在自定义控件示例中使用的属性类似。一个细微的区别是，`NumberRange` 属性返回一个结构，而不是字符串或整数等变量。我们还为此属性定义了一个合适的类别（使用 `Category` 属性，如本章前面所述）：

```
[Category("Validation")]
public NumberRange NumberRange
{
    get
    {
        return numberRange;
    }
    set
    {
        numberRange = value;
    }
}
```

接下来，我们需要处理通知 Visual Studio .NET 有关 `NumberRange` 默认值的问题。由于 `NumberRange` 现在是一个结构，而不是字符串，我们不能再使用 `DefaultValue` 属性来执行此操作，因此我们需要使用 `Reset`/`ShouldSerialize` 技术（在第 11 章中解释）：

```
public void ResetNumberRange()
{
    NumberRange = defaultNumberRange;
}

public bool ShouldSerializeNumberRange()
{
```



```csharp
return !NumberRange.Equals(defaultNumberRange);
```

尽管验证逻辑由 `NumberRange` 类执行，但我们仍希望控件能公开一个属性，用于指示内容是否有效。代码如下：

```csharp
[Browsable(false)]
public bool ContentsInRange
{
    get
    {
        return this.NumberRange.Validate(this.Text);
    }
}
```

与之前的示例一样，我们还有一个属性用于返回合适的验证错误消息：

```csharp
[Browsable(false)]
public string ValidationErrorMessage
{
    get
    {
        if (ContentsInRange)
            return "";
        if (numberRange.High >= NumberRange.Low)
            return "值必须介于 " + NumberRange.Low.ToString() +
                " 和 " + NumberRange.High.ToString() + " 之间";
        else
            return "值不得介于 " + NumberRange.High.ToString()
                + " 和 " + NumberRange.Low.ToString() + " 之间";
    }
}
```

该类的最后一段代码是 `Validating` 事件的事件处理程序，当检测到无效内容时，它会将控件的背景色更改为黄色。此方法的代码与之前示例中的代码完全相同，并且同样需要确保此方法已附加到 `Validating` 事件上。

```csharp
private void NumberTextBoxA_Validating(
    object sender, System.ComponentModel.CancelEventArgs e)
{
    if (ContentsInRange)
    {
        this.BackColor = Color.White;
    }
    else
    {
        this.BackColor = Color.Yellow;
    }
    e.Cancel = false;
}
```

至此，`NumberTextBoxA` 类的代码基本完成，但还需要在类的顶部添加两个 `using` 语句：

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Drawing;
using System.Data;
using System.Text;
using System.Windows.Forms;
using System.Globalization;
using System.ComponentModel.Design.Serialization;
```

在构建控件之前，我们还需要做一处小的修改。默认情况下，创建自定义控件时，它派生自 `UserControl`，其中包含一个名为 `AutoScaleMode` 的属性。此属性在 `NumberTextBoxA.Designer.cs` 文件中为 `InitializeComponent` 方法生成的默认代码中被引用：

```csharp
private void InitializeComponent()
{
    components = new System.ComponentModel.Container();
    this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
}
```

将自定义控件改为派生自 `System.Windows.Forms.TextBox`（而非 `UserControl`）后，对 `this.AutoScaleMode` 进行赋值的代码行将无法编译。要解决此问题，只需移除该赋值语句，使 `InitializeComponent` 方法如下所示：

```csharp
private void InitializeComponent()
{
    components = new System.ComponentModel.Container();
}
```

要修改 `InitializeComponent` 方法，可以使用以下任一方法：

- 在**解决方案资源管理器**窗口的工具栏中单击**显示所有文件**按钮，然后在**解决方案资源管理器**的树视图中展开 `NumberTextBoxA` 节点。接着打开 `NumberTextBoxA.Designer.cs` 文件并修改该方法。
- 尝试编译控件。Visual Studio .NET 会因该问题行而生成错误。双击该错误以打开文件并找到相应的行。

删除该行并重新编译控件。

请注意，每当您将基类从 `Control` 或 `UserControl` 更改为其他类型的控件类（例如 `TextBox` 类）时，都会出现此问题。在本章剩余示例中，您都需要解决此问题。

现在，您可以构建控件，如果尚未添加，则将其添加到**工具箱**中。

为此项目创建测试表单的过程与上一章中为 `NumberTestBox` 项目创建的测试应用程序几乎相同。唯一的区别在于，这次您需要在表单上放置 `NumberTextBoxA` 控件，而不是 `NumberTextBox` 控件。当您这样做时，您会发现可以在**属性**窗口中编辑您的复合属性，既可以通过字符串编辑，也可以展开属性并编辑子属性。

#### 调试设计时代码

上一个示例中的部分代码在设计时运行，包括以下内容：

- 当控件在**设计**窗口中绘制时，自定义控件的任何绘制代码都会执行。
- 当 Visual Studio .NET 构建控件时，自定义控件的构造函数会执行。
- 当设置任何属性时，属性中的代码会执行。

这些代码段实际上是在您在 Visual Studio .NET 的**设计**窗口中操作自定义控件以及在**属性**窗口中编辑属性时执行的。

您尚未运行使用自定义控件的程序；您只是将控件放置在了**设计**窗口中。

![图 171](img/index-337_1.png)

如果您的代码中存在错误，例如在 `TypeConverter` 中或在设置或获取属性值的代码中，您可能会遇到 Visual Studio .NET 的某些非常奇怪的行为。如果您编写的代码导致显示错误消息，而关闭错误消息又导致错误消息再次显示，或者您遇到了 `Paint` 事件循环，您可能会陷入别无选择、只能使用**任务管理器**终止 Visual Studio .NET 进程的境地。然后您需要重新启动 Visual Studio .NET 并修复您的代码。

但是，您可以使用 Visual Studio 本身来调试设计时代码，步骤如下：

1. 在设计时代码中设置断点。
2. 如果单个解决方案中有多个项目，请将**启动**项目设置为自定义控件，而不是自定义控件的测试程序。
3. 右键单击自定义控件的项目，然后选择**属性**。
4. 在**项目属性**对话框中，选择**调试**选项卡。此选项卡位于**项目属性**对话框的左侧边缘，如图 12-5 所示。
5. 在**启动操作**下，选择**启动外部程序**，然后浏览到 Visual Studio 可执行文件 `devenv.exe`，如图 12-5 所示。该文件通常位于 `C:\Program Files\Microsoft Visual Studio 8\Common7\IDE\devenv.exe`。

**图 12-5.** *项目属性*

6. 按 **F5**。这将启动另一个 Visual Studio 实例。
7. 在此新实例中，创建一个 **Windows 窗体**项目。同样在此新实例中，将自定义控件添加到**工具箱**。使用**工具箱**上下文菜单中的**选择项**菜单选项。

当您将控件拖放到第二个 Visual Studio 实例的表单上，并操作它或其属性时，您的第一个 Visual Studio 实例将命中断点并停止。然后您就可以单步执行代码、检查变量等。

#### 创建模式对话框属性编辑器

某些属性可能不适合通过标准属性编辑器进行编辑。.NET Framework 中有几个此类属性的示例：

- 为控件设置字体时，Visual Studio .NET 会弹出字体选择对话框。这是一个在屏幕中央显示的模式对话框。
- 设置 `Color` 属性时，Visual Studio .NET 会弹出一个颜色选择窗口（颜色选取器）。此窗口没有任何边框装饰，例如关闭框、调整窗口大小的功能等。此窗口以下拉位置创建。
- 为控件设置 `Anchor` 属性时，Visual Studio .NET 会弹出一个允许您直观指示控件锚定位置的小窗口。

现在，我们将制作 `NumberTextBox` 自定义控件的一个新版本，该版本允许我们在模式对话框中编辑 `NumberRange`，而不是在子属性中编辑值。

创建一个新的 **Windows 控件库**项目，并将其命名为 `DesignDlgNumberTextBox`。然后将 `UserControl1.cs` 重命名为 `NumberTextBoxB.cs`。



# 排版后的内容

在本示例中，我们需要四个类：自定义控件、用于数据验证的结构体、对话框以及自定义属性编辑器。该结构体与上一示例中的 `NumberRange` 结构体完全相同。我们将为此结构体保留 `NumberRange` 名称，并且不再进一步讨论该类。你可以从上一示例中直接复制该类以及 `NumberRangeConverter` 类。你也可以复制 `NumberTextBoxA` 类，但记得将类名重命名为 `NumberTextBoxB`。

除了这四个类之外，我们还需要一个测试窗体来运行应用程序。该窗体与之前的测试窗体完全相同，只是其中包含的是 `NumberTextBoxB` 控件的实例，而非 `NumberTextBoxA`。

##### 创建 `NumberTextBoxB` 控件

`NumberTextBoxB` 类派生自 `TextBox` 类。该类的代码与上一示例几乎相同。由于我们使用了不同的命名空间，理论上可以为该类使用相同的名称，但我们还是将其命名为 `NumberTextBoxB`。

> **注意** 更改自定义控件名称的唯一原因是为了避免从 Apress 网站下载代码时出现问题。如果你下载并运行了两个示例，最终可能会在 Visual Studio .NET 工具箱中得到两个同名的控件。尽管命名空间不同，但这仍然可能造成混淆。

![图 172](img/index-339_1.png)

**322**

第 12 章 ■ 设计时支持

此自定义控件与上一版本之间的唯一区别是在 `NumberRange` 结构体声明之前添加了另一个属性。请按如下方式修改属性：

```
[Editor(typeof(NumberRangeEditor), typeof(UITypeEditor))]
[TypeConverter(typeof(NumberRangeConverter))]
public struct NumberRange
{
.
.
.
.
```

我们添加了一个 `Editor` 属性，它告诉 Visual Studio .NET（或任何其他需要了解此信息的应用程序）使用哪个类来编辑此属性的实例。该属性有多个重载，但我们使用的重载接受两个参数，这两个参数都应指示类型。第一个参数是 Visual Studio .NET 可用于控制属性编辑的类。此类必须直接或间接继承自 .NET Framework 类 `UITypeEditor`。第二个参数是你的类的基类。对于大多数用途而言，此参数似乎是多余的。它通常会是 `UITypeEditor`，但在某些特殊情况下，你可能需要提供一个派生类。

请注意，`UITypeEditor` 定义在 `System.Drawing.Design` 命名空间中，因此我们还需要引用此命名空间：

```
using System.Drawing.Design;
```

接下来，我们需要考虑与弹出对话框相关的类。在考虑实际将对话框链接到 `NumberRange` 属性的 `NumberRangeEditor` 类之前，我们先来看一下对话框类本身。

##### 添加 `NumberRangeDialog`

名为 `NumberRangeDialog` 的 Windows 窗体对话框是一个类，它表示将在 Visual Studio .NET 中用于编辑 `NumberRange` 值的对话框。该对话框在运行时如图 12-6 所示。

**图 12-6.** *NumberRange 对话框*

第 12 章 ■ 设计时支持

**323**

此对话框看起来与程序运行时出现的实际窗体非常相似，但不要被这种相似性所迷惑——它们并不相同。此对话框在设计时弹出，而非程序运行时，并且其上放置的是 `TextBox` 控件，而不是 `NumberTextBox`。（实际上，使用 `NumberTextBox` 是可能的，但这会导致一种讽刺的情况：一个类被用来编辑自身的实例，不过我们在此不会这样做。）要创建此对话框，请在解决方案资源管理器中右键单击项目，选择“添加”➤“添加 Windows 窗体”，创建一个新的 Windows 窗体。将文件名设置为 `NumberRangeDialog.cs`，并使用工具箱添加两个 `TextBox`、两个 `Button` 和两个 `Label` 控件，如图 12-6 所示。

现在为控件和窗体设置以下属性。将一个 `TextBox` 命名为 `tbLow`，另一个命名为 `tbHigh`。将按钮设置为标准的“确定”和“取消”按钮，分别设置 `Text` 属性为 `&OK` 和 `&Cancel`，`Name` 属性为 `btnOK` 和 `btnCancel`，`DialogResult` 属性为 `OK` 和 `Cancel`。

通过单击窗体（但不要单击任何控件）来选择窗体，并设置以下属性：

- `Text`：空
- `FormBorderStyle`：`FixedDialog`
- `AcceptButton`：`btnOK`
- `CancelButton`：`btnCancel`

现在我们需要修改窗体的代码，以便在用户单击“确定”按钮（或按 Enter 键）时保存为 `NumberRange` 输入的值。

向 `NumberRangeDialog` 类添加一个私有成员变量：

```
partial class NumberRangeDialog : Form
{
    private NumberRange editedNR;
```

此字段将表示对话框正在编辑的 `NumberRange` 实例。

为此字段添加相应的公共属性：

```
public NumberRange EditedNumberRange
{
    get
    {
        return editedNR;
    }
    set
    {
        editedNR = value;
    }
}
```

修改 `NumberRangeDialog` 类的构造函数，使其接受一个 `NumberRange` 结构体作为参数。这将为 `editedNR` 字段提供初始值：

**324**

第 12 章 ■ 设计时支持

```
public NumberRangeDialog(NumberRange editedNR)
{
    this.editedNR = editedNR;
    InitializeComponent();
}
```

双击窗体（但不要双击控件）以添加窗体的 `Load` 事件处理程序。按如下方式修改 `Load` 事件处理程序：

```
private void NumberRangeDialog_Load(object sender, System.EventArgs e)
{
    tbLow.Text = editedNR.Low.ToString();
    tbHigh.Text = editedNR.High.ToString();
}
```

此 `Load` 事件处理程序确保两个文本框被正确初始化。

接下来，为两个文本框添加 `Validating` 事件：

```
private void tbHigh_Validating(
    object sender, System.ComponentModel.CancelEventArgs e)
{
    try
    {
        Double.Parse(tbHigh.Text);
    }
    catch (FormatException)
    {
        MessageBox.Show("无效值", "验证错误",
            MessageBoxButtons.OK, MessageBoxIcon.Error);
        e.Cancel = true;
        return;
    }
}

private void tbLow_Validating(
    object sender, System.ComponentModel.CancelEventArgs e)
{
    try
    {
        Double.Parse(tbLow.Text);
    }
    catch (FormatException)
    {
        MessageBox.Show("无效值", "验证错误",
            MessageBoxButtons.OK, MessageBoxIcon.Error);
        e.Cancel = true;
        return;
    }
}
```

第 12 章 ■ 设计时支持

**325**

这些事件处理程序仅检查用户是否输入了数值。如果未输入，则处理程序会显示对话框。这没有问题——这些对话框将在 Visual Studio .NET 环境中显示。

最后，双击“确定”按钮以添加一个 `Click` 事件，该事件可以存储用户输入的值：

```
private void btnOK_Click(object sender, System.EventArgs e)
{
    editedNR.High = Double.Parse(tbHigh.Text);
    editedNR.Low = Double.Parse(tbLow.Text);
}
```

此代码确保当用户在对话框中选择“确定”时，`NumberRange` 的新值被存储，并且稍后可以通过 `NumberRangeDialog.EditedNumberRange` 属性进行访问。

如下所述，`NumberRangeEditor` 类将检索此属性的值，以便通知 Visual Studio .NET 新的值。

##### 为 `NumberTextBoxB` 编写 `NumberRangeEditor` 代码

我们的自定义属性编辑器类 `NumberRangeEditor` 派生自 `UITypeEditor`，它是一个告诉 Visual Studio .NET 如何弹出 `NumberRangeDialog` 对话框来编辑属性的类。我们通过 `Editor` 属性将此类告知了 Visual Studio .NET。

在检查此类的代码之前，让我们先了解一下 Visual Studio .NET 的原理。




我们的代码需要实现以下功能：为了实例化对话框，IDE 会调用 `UITypeEditor` 类中定义的多个虚拟方法。Visual Studio .NET 实际上从不直接与我们的 `NumberRangeDialog` 类通信，因为它不知道如何通信——该类的定义完全由我们决定。相反，Visual Studio .NET 会与我们的 `NumberRangeEditor` 类（派生自 `UITypeEditor`）交互，并请求它安排一切。因此，我们的 `NumberRangeEditor` 必须一方面能够与 Visual Studio .NET 通信（通过实现 IDE 已知的某些 `UITypeEditor` 方法），另一方面能够与我们的对话框通信（这显然会在我们编写的这些方法的实现中完成）。

我们需要重写以下方法：

- `EditValue()`：当开发者点击按钮以调出属性的编辑器时，会调用此方法。该方法会接收属性的当前值，必须显示对话框、从对话框中获取任何新值，并返回属性的新值（强制转换为 `object` 类型）。
- `GetEditorEditStyle()`：此方法返回一个枚举值，指示要使用的对话框（或下拉列表）样式。

当我们将控件拖放到 Visual Studio .NET 的设计窗口中时，IDE 会创建自定义控件的一个实例。该对象会在设计窗口中绘制自身，同时包含我们在属性窗口中设置的属性值。此外，当我们构建自定义属性编辑器时，自定义控件的这个实例会作为参数传递给 `EditValue()` 方法的 `value` 参数。该方法首先会创建一个自定义控件类型的变量，并将 `value` 参数（经过强制转换）赋值给该对象。出于多种原因，我们需要这个自定义控件。

因此，我们需要创建一个派生自 `UITypeEditor` 的类。这个类是一个简单的 C# 类，而非控件，因此你只需在项目中新建一个类，将其命名为 `NumberRangeEditor.cs`，然后编辑基类即可。我们还需要引用一些命名空间：

```
using System;
using System.ComponentModel;
using System.Drawing.Design;
using System.Windows.Forms;
using System.Windows.Forms.Design;
using System.Globalization;
using System.ComponentModel.Design.Serialization;
```

```
namespace DesignDlgNumberTextBox
{
    // 记得将这个类放在命名空间的末尾
    public class NumberRangeEditor : System.Drawing.Design.UITypeEditor
    {
```

首先，我们将定义 `UITypeEditorStyle()` 方法：

```
public override UITypeEditorEditStyle GetEditStyle(
    ITypeDescriptorContext context)
{
    if (context != null && context.Instance != null)
    {
        return UITypeEditorEditStyle.Modal;
    }
    return base.GetEditStyle(context);
}
```

在这个类中，我们必须实现的另一个方法是 `GetEditStyle()`。属性编辑器有两种样式。我们当前构建的是模态对话框样式。此方法所做的就是返回 `UITypeEditorEditStyle.Modal`。在下一个示例中，我们将实现下拉样式的属性编辑器，届时会适当修改此方法。该方法会接收一个指向 `System.ComponentModel.ITypeDescriptorContext` 接口的接口引用。我们在此不必关心这个接口，因为除了检查它是否为空之外，我们并不需要它。

> **注意：** 如果你的方法需要，可以使用 `System.ComponentModel.ITypeDescriptorContext` 接口来获取正在编辑的属性的信息。例如，如果你使用同一个编辑器类来控制不同类型的不同属性的编辑，就可能需要这样做。

现在让我们来看看 `EditValue()` 方法：

```
public override object EditValue(
    ITypeDescriptorContext context, IServiceProvider provider, object value)
{
    IWindowsFormsEditorService edSvc = null;
    if (context != null
        && context.Instance != null
        && provider != null)
    {
```



`edSvc = (IWindowsFormsEditorService)provider.GetService(typeof(IWindowsFormsEditorService)); if (edSvc != null) { NumberTextBoxB originalControl = (NumberTextBoxB)context.Instance; NumberRangeDialog editingDialog = new NumberRangeDialog (originalControl.NumberRange); DialogResult dr = edSvc.ShowDialog(editingDialog); // 此方法可根据对话框的返回值执行不同操作 if (dr == DialogResult.OK) { value = editingDialog.EditedNumberRange; return value; } } } return value; }`

`EditValue()` 方法同样将 `ITypeDescriptorContext` 作为参数，而这次我们需要用到它。该方法还有第二个参数，即对 `System.IServiceProvider` 接口的引用。`IServiceProvider` 定义了一个方法 `GetService()`，该方法返回对 Visual Studio .NET 中应调用对话框的对象的引用（转换为 `object`），以及第三个参数，该参数接收属性的返回值（如果有的话）。

我们来详细看看第二个参数。由于我们正在构建属性编辑器，Visual Studio .NET 需要实际打开对话框。通过 `IServiceProvider` 参数，我们可以获取一个实现 `IWindowsFormsEditorService` 接口的类的实例。该接口定义了一个方法 `ShowDialog()`，当我们想要弹出对话框时调用它。这样，控制对话框实际显示的工作仍然由 Visual Studio .NET 负责。这听起来比实际复杂。我们只需按照示例中的步骤操作即可：

```
edSvc = (IWindowsFormsEditorService)
provider.GetService(typeof(IWindowsFormsEditorService));
```

随后执行以下代码：

```
DialogResult dr = edSvc.ShowDialog(editingDialog);
```

我们使用 `context` 参数获取 `NumberRange` 属性的原始值，以便将其传递给对话框：

```
NumberTextBoxB originalControl = (NumberTextBoxB)context.Instance;
NumberRangeDialog editingDialog =
new NumberRangeDialog (originalControl.NumberRange);
DialogResult dr = edSvc.ShowDialog(editingDialog);
```

一旦 `ShowDialog()` 调用返回，我们只需在必要时返回结果。

我们的自定义控件终于完成了。编译它并将其添加到工具箱中。现在我们需要构建一个测试应用程序。

> **注意** 在构建控件之前，请修改控件的 `InitializeComponent` 方法，移除对 `this.AutoScaleMode` 的赋值，如本章前面“创建 `NumberTextBoxA` 控件”一节所述。

##### 测试 `NumberTextBoxB` 控件

向解决方案中添加一个新的 Windows 应用程序项目，并将其命名为 `TestDesignDlgNumberTextBox`。将其设置为启动项目，然后将两个 `NumberTextBoxB` 控件拖到窗体上。

现在，您可以通过三种方式编辑 `NumberRange` 属性：

- 将其作为逗号分隔的字符串进行编辑。
- 展开属性并编辑子属性。
- 单击属性值右侧的按钮，在对话框中编辑参数。

这是一个非常简单的示例，但您可以构建一个更复杂的对话框来编辑更复杂的数据类型。

#### 创建下拉式属性编辑器

另一种风格的属性编辑器是“下拉”到属性值下方的编辑器。这种类型的属性编辑器为使用自定义控件的开发者提供了上下文感。由于编辑属性的窗口直接位于属性下方，两者之间存在视觉联系。此外，其用户界面与对话框略有不同。下拉式属性编辑器是一个窗口，当使用控件的开发者单击属性编辑窗口外部时，该窗口会自动关闭。

![图 173](img/index-346_1.png)

要创建这种类型的属性编辑器，我们需要创建一个自定义控件用于 `UITypeEditor`，而不是像上一个示例中那样创建对话框来呈现模态对话框属性编辑器。



# 排版后的文本

与上一个示例类似，我们的 DLL 项目中需要四个类，外加一个用于测试应用程序的 Windows 窗体类。不过，这些类大多与上一个项目非常相似，我们将为其中一些类赋予相同的类名，并通过本例的命名空间 `DesignDropDownNumberTextBox` 加以区分。以下是项目中所需的类：

-   表示数字文本框的类与上一个示例的代码完全相同，但这次我们将该类命名为 `NumberTextBoxC`，因此它在工具箱中的名称会有所不同。
-   我们自定义的、派生自 `UITypeEditor` 的属性编辑器与上一个示例中的 `NumberRangeEditor` 类似，并将使用相同的名称。
-   用于数据验证的 `NumberRange` 类与上一个示例保持一致。
-   `NumberRangeDropDown` 是下拉控件。这个类是新增的，它替换了上一个示例中的 `NumberRangeDialog` 类。
-   我们用于测试控件的主窗体类 `Form1` 与上一个示例相同，只是它包含两个 `NumberTextBoxC` 控件，而不是 `NumberTextBoxB` 控件。

在本节中，我们将重点介绍下拉属性编辑器中有所不同的类。

像往常一样，首先创建一个新的 Windows 控件库项目，并将解决方案和 DLL 项目命名为 `DesignDropDownNumberTextBox`。

##### 创建 NumberRangeDropDown 控件

`NumberRangeDropDown` 自定义控件将是我们用来编辑 `NumberRange` 结构的自定义控件。该自定义控件在本质上与我们在上一章中构建的组合自定义控件相同。它将包含四个组成控件。

在菜单上，选择“项目” ➤ “添加用户控件”，并将控件名称设置为 `NumberRangeDropDown.cs`。添加两个 `Label` 控件和两个 `TextBox` 控件，并按图 12-7 所示进行布局。

**图 12-7.** *下拉自定义控件的布局*

将一个 `TextBox` 控件的 `Name` 属性设置为 `tbLow`，另一个设置为 `tbHigh`。然后选择 `NumberRangeDropDown` 自定义控件（通过在设计窗口中单击任何控件之外的区域），并将其 `BackColor` 属性设置为 `ControlLight`。

现在我们需要编辑代码。打开 `NumberRangeDropDown` 自定义控件的代码编辑器，并向 `NumberRangeDropDown` 类中添加以下私有成员变量：

```csharp
private NumberRange originalNR;
private NumberRange newNR;
private bool canceling;
```

这些变量将分别存储 `NumberRange` 的旧值、用户输入的新值，以及用户是否以不需要保存新值的方式退出了控件（换句话说，即按下了 `Esc` 键）。

向 `NumberRangeDropDown` 类中添加以下公共属性，以允许访问 `NumberRange` 的新值：

```csharp
public NumberRange NewNumberRange
{
    get
    {
        return newNR;
    }
}
```

修改 `NumberRangeDropDown` 类的构造函数，使其接受一个 `NumberRange` 结构作为参数：

```csharp
public NumberRangeDropDown(NumberRange originalNR)
{
    this.originalNR = originalNR;
    InitializeComponent();
}
```

双击自定义控件的设计窗口（但不要双击其组成控件之一），为自定义控件添加一个 `Load` 事件处理程序。此事件需要使用旧的 `NumberRange` 值来初始化两个文本框。因此，请按如下方式修改 `Load` 事件处理程序：

```csharp
private void NumberRangeDropDown_Load(object sender, System.EventArgs e)
{
    // 保存 NumberRange 的副本，以便在用户按下
    // Esc 键时，我们可以恢复到之前的值
    newNR = originalNR;
    // 加载 TextBox 控件
    this.tbHigh.Text = originalNR.High.ToString();
    this.tbLow.Text = originalNR.Low.ToString();
}
```

为 `tbLow` `TextBox` 添加一个 `Validating` 事件处理程序，并确保它已连接到 `tbLow` 的 `Validating` 事件：

```csharp
private void tbLow_Validating(
    object sender, System.ComponentModel.CancelEventArgs e)
{
    try
    {
```



`Double.Parse(tbLow.Text);`

`}`

`catch (FormatException)`

`{`

`MessageBox.Show("无效值", "验证错误", MessageBoxButtons.OK, MessageBoxIcon.Error);`

`e.Cancel = true;`

`return;`

`}`

`}`

对 `tbHigh` 执行相同操作：

```
private void tbHigh_Validating(
    object sender, System.ComponentModel.CancelEventArgs e)
{
    try
    {
        Double.Parse(tbHigh.Text);
    }
    catch (FormatException)
    {
        MessageBox.Show("无效值", "验证错误",
            MessageBoxButtons.OK, MessageBoxIcon.Error);
        e.Cancel = true;
        return;
    }
}
```

现在我们需要考虑控件关闭时会发生什么。由于这是一个下拉参数编辑器，它会在以下三种情况下自动关闭：

- 如果开发者按下 Enter 键
- 如果开发者按下 Esc 键
- 如果开发者点击自定义控件外部

我们期望的行为是：如果使用 `NumberRangeDropDown` 输入验证参数的开发者按下 Enter 键或点击自定义控件窗口外部，则提交更改后的参数值。但是，如果开发者按下 Esc 键，则参数值的任何更改都应被丢弃。为了实现这一点，我们需要执行以下操作：

- 在 `NumberRangeDropDown` 自定义控件的 Load 事件中保存先前的值。
- 重写 `NumberRangeDropDown` 自定义控件中的 `ProcessDialogKeys()` 虚方法。如果此方法接收到 Esc 键的事件，则需要设置一个标志，指示用户按下了 Esc 键。
- 在 Leave 事件中，设置 `NumberRange` 属性，除非用户按下了 Esc 键。

像这样实现 `ProcessDialogKey()` 方法：

```
protected override bool ProcessDialogKey(Keys keyData)
{
    if (keyData == Keys.Escape)
    {
        originalNR = newNR;
        canceling = true;
    }
    return base.ProcessDialogKey(keyData);
}
```

为 Leave 事件添加一个事件处理程序，并像这样修改它：

```
private void NumberRangeDropDown_Leave(
    object sender, System.EventArgs e)
{
    if (! canceling)
    {
        newNR.Low = Double.Parse(tbLow.Text);
        newNR.High = Double.Parse(tbHigh.Text);
    }
}
```

`NumberRangeDropDown` 控件现已完成。我们只需添加代码，告知 Visual Studio .NET 此控件是我们 `NumberRange` 属性的编辑器。

##### 为 NumberTextBoxC 编写 NumberRangeEditor 代码

与前面的示例一样，`NumberRangeEditor` 是一个派生自 `UITypeEditor` 的普通 C# 类。

它的代码与之前的版本有很大不同，因此我们将详细讲解（仅突出显示不同的代码行）。我们仍然需要重写相同的方法 `EditValue()` 和 `GetEditStyle()`，但我们的实现方式有所不同。

首先，添加所需的命名空间引用和类声明：

```
using System;
using System.ComponentModel;
using System.Drawing.Design;
using System.Windows.Forms;
using System.Windows.Forms.Design;
using System.Drawing.Design;
using System.Globalization;
using System.ComponentModel.Design.Serialization;

namespace DesignDropDownNumberTextBox
{
    // 记得将此 class 放在命名空间的末尾
    /// <summary>
    /// NumberRangeEditor 的摘要说明。
    /// </summary>
    public class NumberRangeEditor : System.Drawing.Design.UITypeEditor
    {
```

接下来，让我们检查 `GetEditStyle()` 方法：

```
public override
UITypeEditorEditStyle GetEditStyle(ITypeDescriptorContext context)
{
    if (context != null && context.Instance != null)
    {
        return UITypeEditorEditStyle.DropDown;
    }
    return base.GetEditStyle(context);
}
```

在这里，我们返回一个值以指示该控件是一个 DropDown 控件。

现在，让我们看看 `EditValue()` 方法的更改：

```
public override object EditValue(
    ITypeDescriptorContext context, IServiceProvider provider, object value)
{
    IWindowsFormsEditorService edSvc = null;
    if (context != null
        && context.Instance != null
        && provider != null)
    {
        edSvc = (IWindowsFormsEditorService)provider.GetService(
            typeof(IWindowsFormsEditorService));
```



```csharp
if (edSvc != null)
{
    NumberTextBoxC originalControl = (NumberTextBoxC)context.Instance;
    NumberRangeDropDown editingDropDown = new NumberRangeDropDown(originalControl.NumberRange);
    edSvc.DropDownControl(editingDropDown);
    value = editingDropDown.NewNumberRange;
    return value;
}
```

从这段代码可以看出，获取 `NumberTextBoxC` 自定义控件实例引用的方式与之前版本的 `NumberRangeEditor` 完全相同。不过，我们不再创建对话框实例，而是创建下拉自定义控件的实例。

`NumberTextBoxParametersEditor` 的 `EditValue()` 方法使用了与之前示例不同的技术来呈现自定义属性编辑器。在之前的版本中，`EditValue()` 方法使用了 `ShowDialog()` 方法。而此版本则使用了 `IWindowsFormsEditorService.DropDownControl()` 方法：

```csharp
edSvc.DropDownControl(editingDropDown);
```

在之前的版本中，对话框能够返回一个值，例如 `DialogResult.OK` 或 `DialogResult.Cancel`；而在本版本中，我们无法从 `NumberRangeDropDown` 自定义控件获取返回值。不过，我们在 `NumberRangeDropDown` 自定义控件中设置了一个包含编辑后值的公共属性：

```csharp
value = editingDropDown.NewNumberRange;
return value;
```

我们对 `NumberRangeDropDown` 自定义控件进行了编码，使得如果使用该控件的开发者按下 `Esc` 键，`NumberRange` 属性将不会被修改。因此，我们可以简单地将 `value` 对象设置为 `NumberRangeDropDown` 自定义控件的 `NewNumberRange` 属性。其行为将符合预期。

我们的自定义控件已经完成。编译它并将其添加到工具箱中，记得从工具箱窗口中移除之前版本的控件，以避免任何冲突。

> **注意：** 在生成控件之前，请修改控件的 `InitializeComponent` 方法，移除对 `this.AutoScaleMode` 的赋值，具体说明请参见本章前面的“创建 `NumberTextBoxA` 控件”部分。

##### 测试 `NumberTextBoxC` 控件

现在构建一个测试应用程序，使用与之前示例相同的测试窗体，但将 `NumberTextBoxB` 控件替换为 `NumberTextBoxC` 控件。打开“属性”窗口，并单击点击 `NumberRange` 属性时出现的向下箭头。下拉编辑器应如图 12-8 所示。

![图 174](img/index-352_1.png)

**图 12-8.** *下拉数字范围编辑器*

### 实现自定义设计器

有时，编辑属性并非修改自定义控件配置最便捷的方式。例如，如果你正在制作一个复杂的电子表格自定义控件，在“属性”窗口中输入列宽当然是可行的。但这充其量是繁琐的，最坏情况下则容易出错。更便捷的方式是允许使用该控件的开发者直接用鼠标操作列宽。要实现此功能，你可以实现一个自定义设计器——一个能够为 Visual Studio .NET 提供必要信息，使其在设计窗口中直接绘制你的控件以供编辑的类。

你可以使用自定义设计器实现一系列功能。其中一些最重要的功能如下：

- 在控件顶部绘制装饰。绘制装饰的例程有机会在控件自绘完成后进行绘制。
- 设置控件的调整大小和移动行为。你可以选择控件是否可以通过其顶部、左侧、底部或右侧调整大小。你可以指定控件是否可以移动。
- 编写代码为任何属性设置默认值。例如，如果一个控件的默认值依赖于另一个控件中的属性值，你可以使用此功能。
- 编写代码以响应控件内的鼠标拖拽。允许开发者直接操作列宽的电子表格控件就是使用此功能的一个很好的例子。
- 向上下文菜单添加项目，这些菜单项在使用自定义控件的开发者右键单击控件时显示。
- 如果你的自定义控件是一个复合控件，允许在其上放置其他控件，你可以操作和查询其组成控件。

为了让你了解自定义设计器的功能以及如何实现它们，我们将开发两个示例。第一个示例 `SimpleBlankControl` 是一个尽可能简单的控件——它所做的只是将背景绘制为黄色。我们将为其附加一个设计器，该设计器会使 Visual Studio .NET 设计视图在其上下文菜单中添加一个菜单项，允许你将控件的大小设置为正方形。第二个示例稍微复杂一些，它包含一个可以绘制垂直线的控件。相应的设计器允许你通过拖拽在设计视图中移动这条线。

#### 创建 `SimpleBlankControl`

我们的自定义控件 `SimpleBlankControl` 非常简单。然而，它清晰地展示了自定义设计器的使用。你可以在 Visual Studio .NET 设计视图中编辑该控件；例如，通过鼠标拖拽改变其大小。

##### 构建控件

以通常的方式创建项目，并确保控件名为 `SimpleBlankControl`，且派生自 `Control`。你需要对 `SimpleBlankControl` 做的唯一修改是使用“属性”窗口将其 `BackColor` 属性更改为 Yellow，然后通过添加一个特性来修改类声明的代码：

```csharp
namespace SimpleBlankControl
{
    [Designer(typeof(SimpleBlankControlDesigner))]
    public partial class SimpleBlankControl : System.Windows.Forms.Control
    {
```

`Designer` 特性指示哪个类可以用作自定义设计器。这里，它指示了一个我们即将编码的类 `SimpleBlankControlDesigner`。

##### 构建设计器

`SimpleBlankControlDesigner` 类派生自 `ControlDesigner` 类。这个特定版本只是向上下文菜单添加了一个菜单项。由于 `SimpleBlankControl` 类派生自 `Control`，Visual Studio .NET 已经提供了在设计视图中绘制控件并调整其大小的能力。

使用 **项目 ➤ 添加类** 向项目添加一个名为 `SimpleBlankControlDesigner` 的新类，然后添加以下 `using` 语句：

```csharp
using System;
using System.Design;
using System.ComponentModel;
using System.ComponentModel.Design;
using System.Drawing;
```

我们还必须在项目中添加对 `System.Design` 程序集的引用，以便访问我们的类所派生的 `ControlDesigner` 类。该类的完整定义如下所示：

```csharp
public class SimpleBlankControlDesigner :
    System.Windows.Forms.Design.ControlDesigner
{
    public override DesignerVerbCollection Verbs
    {
        get
        {
            DesignerVerb[] verbs = new DesignerVerb[]
            {
                new DesignerVerb("&设为正方形", new EventHandler(OnMakeSquare))
            };
            return new DesignerVerbCollection(verbs);
        }
    }

    private void OnMakeSquare(object sender, EventArgs e)
    {
        Size s = this.Control.Size;
        s.Width = Math.Max(s.Width, s.Height);
        s.Height = Math.Max(s.Width, s.Height);

        PropertyDescriptorCollection properties =
            TypeDescriptor.GetProperties(this.Control.GetType());
        PropertyDescriptor sizeProp = properties["Size"];
        sizeProp.SetValue(this.Control, s);
    }
}
```

如你所见，这个类包含一个属性和一个方法。



`Verbs`属性实际执行菜单项的添加操作，并且它重写了`ControlDesigner`中的对应属性。Visual Studio .NET 知道此方法，并利用它来查找在设计视图中鼠标悬停于控件上时，需要添加到上下文菜单中的任何额外项（谓词）。该属性的类型为`DesignerVerbCollection`，这是一个表示一组`DesignerVerb`实例的类。`DesignerVerb`对象包含一个字符串，指示要在上下文菜单中显示的文本，以及一个事件处理程序，当开发者点击该上下文菜单项时会被调用。

`OnMakeSquare()`方法是我们为“Make Square”上下文菜单项提供的事件处理程序。它会识别控件的较大尺寸（宽度或高度），并将两个尺寸都设置为该值，从而使控件形状变为正方形。请注意，要更改控件的属性，我们使用`PropertyDescriptor`。如果直接更改属性，设计窗口可能无法正确重绘自身。

#### 测试项目

像往常一样，我们编译控件并将其添加到工具箱中。创建一个测试 Windows 窗体应用程序，并将一个`SimpleBlankControl`实例拖到其上。然后你会发现，如果在设计视图中右键单击该控件，“Make Square”菜单选项将会出现，如图 12-9 所示。

![Image 175](img/index-355_1.png)

![Image 176](img/index-355_2.png)

**338**

第 12 章 ■ 设计时支持

**图 12-9.** *自定义上下文菜单*

#### 创建 SimpleLineControl

我们下一个版本的自定义设计器将稍微复杂一些。首先，我们将创建一个自定义控件，该控件在某个属性的位置绘制一条垂直线，如图 12-10 所示。

**图 12-10.** *SimpleLineControl*

我们将为此控件创建一个设计器，该设计器将添加一个装饰项——一个小矩形。我们将允许使用该控件的开发者点击并拖动该装饰项。当开发者拖动装饰项时，我们将更改控制线条位置的属性值，以便在运行时，线条将绘制在开发者在设计视图中放置它的位置。当你在设计器中查看此自定义控件时，线条上有一个小矩形，如图 12-11 所示。

![Image 177](img/index-356_1.png)

第 12 章 ■ 设计时支持

**339**

**图 12-11.** *设计窗口中的装饰项* 你可以将鼠标移入该矩形，然后拖动。拖动时，代码会更改`DragLine`控件的`LinePosition`属性，并使其重绘自身。

#### 构建 SimpleLineControl

创建一个包含自定义控件的新项目，这次将其命名为`SimpleLineControl`。然后将`Designer`属性添加到控件定义中：

```csharp
namespace SimpleLineControl
{

[Designer(typeof(SimpleLineControlDesigner))]
public class SimpleLineControl : System.Windows.Forms.Control
{
```

将控件的`BackColor`属性更改为`Yellow`，并添加以下字段和属性来指示垂直线的位置：

```csharp
private int linePosition = 5;

[Category("Appearance")]
[DefaultValue(5)]
public int LinePosition
{
    get
    {
        return linePosition;
    }
    set
    {
        linePosition = value;
    }
}
```

**340**

第 12 章 ■ 设计时支持

然后向控件添加一个`Paint`事件处理程序，并按如下方式修改代码：

```csharp
private void SimpleLineControl_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.DrawLine(Pens.Black, LinePosition, 0,
        LinePosition, ClientRectangle.Height);
}
```

#### 构建 SimpleLineControlDesigner

在这个自定义设计器中，我们将添加代码来绘制小矩形装饰项，并在用户拖动它时做出响应。我们通过向项目添加一个简单的 C# 类（名为`SimpleLineControlDesigner.cs`）来创建代码。然后添加以下命名空间引用：

```csharp
using System;
using System.Design;
using System.ComponentModel;
using System.ComponentModel.Design;
using System.Drawing;
using System.Windows.Forms;
```



接下来，我们定义类并添加几个成员字段和一些常量：

```csharp
namespace SimpleLineControl
{
    public partial class SimpleLineControlDesigner :
        System.Windows.Forms.Design.ControlDesigner
    {
        private bool dragging = false;
        private int lastXPos = -1;
        bool mouseInAdornment = false;
        private const int WM_MOUSEMOVE = 0x0200;
        private const int WM_LBUTTONDOWN = 0x0201;
        private const int WM_LBUTTONUP = 0x0202;
        private const int WM_LBUTTONDBLCLK = 0x0203;
        private const int WM_RBUTTONDOWN = 0x0204;
        private const int WM_RBUTTONUP = 0x0205;
        private const int WM_RBUTTONDBLCLK = 0x0206;
```

`dragging` 字段表示当前是否处于拖拽操作中，`lastXPos` 表示拖拽时线条的水平位置，`mouseInAdornment` 表示鼠标当前是否位于装饰区域内。所有这些字段都会随着用户移动鼠标而更新，稍后您将看到这一点。

我们定义的常量是某些底层 Windows 消息的值。由于控件设计器架构的设计方式，我们无法使用标准的 Windows Forms 事件来处理设计视图中的鼠标移动和点击。

相反，我们必须使用一种传统风格的消息处理方法，称为 *windows 过程*，即 `WndProc`，这正是 Windows Forms 事件背后所发生的事情。

（C++ 和前 C++ 开发者无疑会认出这些消息名称，但 VB 和前 VB 开发者可能不熟悉。）

基本上，会调用一个消息处理例程（相当于事件处理程序），但并非每个事件都有不同的处理程序，而是只有一个例程，并向其传递一个数字（称为 *消息*），该数字指示发生了什么。因此，例如，如果用户移动了鼠标，则会传递数字 `0x0200`（十进制 512），该值传统上被命名为 `WM_MOUSEMOVE`。

接下来，我们重写 `ControlDesigner.OnPaintAdornments()` 方法，Visual Studio .NET 在绘制控件后会调用该方法来绘制任何装饰。我们还有一个辅助方法 `calcAdornmentRect()`，用于计算绘制矩形的位置。该矩形应绘制在线条位置左侧四个像素、控件顶部五个像素处，尺寸为 (8, 12)：

```csharp
private Rectangle calcAdornmentRect()
{
    int XPos = ((SimpleLineControl)(this.Control)).LinePosition;
    return new Rectangle(XPos - 4, 5, 8, 12);
}

protected override void OnPaintAdornments(PaintEventArgs pe)
{
    Graphics g = pe.Graphics;
    Rectangle r = calcAdornmentRect();
    g.FillRectangle(Brushes.White, r);
    g.DrawRectangle(Pens.Black, r);
}
```

请注意，我们通过 `ControlDesigner.Control` 属性获取正在绘制的实际 `SimpleLineControl`。

我们还重写了负责更改鼠标光标的 `ControlDesigner.OnSetCursor()` 方法。我们必须实现的语义有点奇怪。如果我们已经更改了鼠标光标，则此方法不需要调用基类。如果我们没有更改鼠标光标，则必须调用基类。正如我们稍后检查 `WndProc()` 方法时所见，如果鼠标位于装饰矩形上方或开发者正在拖拽线条，我们总是自行设置光标。我们的 `OnSetCursor()` 重写如下所示：

```csharp
protected override void OnSetCursor()
{
    if (mouseInAdornment == false || ! dragging)
        base.OnSetCursor();
}
```

现在是我们类中的最后一个方法，而且是一个大方法！它重写自 `ControlDesigner`，是替代鼠标事件调用的 Windows 过程。其参数是一个 `Message` 结构体，该结构体的 `Msg` 属性给出了指示方法被调用原因的消息值。与传统的 Windows 过程一样，此方法的结构基本上是一个大型 switch 语句，具体取决于传递给它的消息：

```csharp
protected override void WndProc(ref Message m)
{
    Point p;
    Rectangle r;
    SimpleLineControl dl;

    switch (m.Msg)
    {
```



```csharp
case WM_LBUTTONDOWN:
    r = calcAdornmentRect();
    p = new Point(m.LParam.ToInt32());
    if (r.Contains(p))
    {
        dragging = true;
        this.Control.Parent.Cursor = Cursors.Arrow;
    }
    else
    {
        base.WndProc(ref m);
    }
    break;

case WM_MOUSEMOVE:
    p = new Point(m.LParam.ToInt32());
    dl = (SimpleLineControl)(this.Control);
    if (dragging)
    {
        int XPos = p.X;
        XPos = Math.Max(5, XPos);
        XPos = Math.Min(dl.ClientRectangle.Width - 5, XPos);
        if (lastXPos != XPos)
        {
            PropertyDescriptorCollection properties =
                TypeDescriptor.GetProperties(this.Control.GetType());
            PropertyDescriptor sizeProp = properties["LinePosition"];
            sizeProp.SetValue(this.Control, XPos);
            lastXPos = XPos;
            dl.Invalidate();
            dl.Update();
        }
        this.Control.Parent.Cursor = Cursors.Arrow;
        return;
    }
    else
    {
        r = calcAdornmentRect();
        p = new Point(m.LParam.ToInt32());
        if (r.Contains(p))
        {
            mouseInAdornment = true;
            this.Control.Parent.Cursor = Cursors.Arrow;
        }
        else
        {
            mouseInAdornment = false;
        }
        base.WndProc(ref m);
    }
    break;

case WM_LBUTTONUP:
    if (dragging)
    {
        dl = (SimpleLineControl)(this.Control);
        p = new Point(m.LParam.ToInt32());
        int XPos = p.X;
        XPos = Math.Max(5, XPos);
        XPos = Math.Min(dl.ClientRectangle.Width - 5, XPos);
        PropertyDescriptorCollection properties =
            TypeDescriptor.GetProperties(this.Control.GetType());
        PropertyDescriptor sizeProp = properties["LinePosition"];
        sizeProp.SetValue(this.Control, XPos);
        lastXPos = -1;
        dl.Invalidate();
        dl.Update();
        dragging = false;
    }
    base.WndProc(ref m);
    break;

default:
    base.WndProc(ref m);
    break;
}
```

这段代码主要检查传递给它的消息，然后执行以下操作：

- 如果因用户按下鼠标左键而调用，则检查鼠标是否位于装饰矩形内。如果是，则记录拖拽操作刚刚开始；否则，将控制权传递给基类。
- 如果用户移动了鼠标，则检查是否正处于拖拽操作中。如果是，则需要用新的拖拽位置重新绘制包含竖线和装饰的控件。否则，除了记录鼠标是否位于装饰矩形内之外，无需执行任何其他操作。
- 如果因释放鼠标左键而调用此方法，则需要检查是否正处于拖拽操作中。如果是，则需要记录拖拽操作已完成，并更新正在编辑的控件的 `LinePosition` 属性，使其包含竖线的新位置。

`WndProc()` 方法需要设置一个状态变量（`dragging` 变量）。鼠标按下事件设置该变量，而鼠标移动和鼠标释放事件则使用 `dragging` 变量的状态。

这是在最低层级编程拖拽操作的常用方法。

当该方法更改 `LinePosition` 的值时，它会在自定义控件上调用 `Invalidate()` 和 `Update()` 方法，这会导致控件重新绘制自身：
```csharp
dl.Invalidate();
dl.Update();
```

这个 `WndProc()` 函数可以处理任意数量的消息，但当然，它不会处理传递给它的每一条消息。任何我们的函数未处理的消息都需要传递给基类。

> **注意** 一个带有自定义编辑器的真实控件——例如允许用户直接操作列宽和移动列的电子表格控件——可能会有数百行代码。然而，实现这样一个复杂控件的基本原理与这里给出的简单示例是相同的。

至此，控件部分就完成了。要构建此示例，您需要添加对 `System.Design.dll` 程序集的引用。要试用它，请创建一个测试用的 Windows 窗体应用程序，并在窗体上放置一个 `SimpleLineControl` 控件。

### 总结

在本章中，您了解了如何增强使用自定义控件的开发人员的**设计时**体验。这些示例演示了如何显著改变开发人员在 Visual Studio .NET 中与您的控件进行交互的方式。

增强设计时支持的一个非常重要且相对简单的方法是为您的自定义控件创建一个 `TypeConverter`。`TypeConverter` 提供了三个基本功能领域：

- 它实现与字符串之间的转换，以便像结构或类这样的数据结构可以在“属性”窗口中显示为字符串。如果可行，开发人员还可以通过输入字符串来设置结构或类的值。
- 它提供关于子属性的信息，以便开发人员可以在“属性”窗口中展开该属性并编辑子属性。
- 它向 Visual Studio .NET 提供信息，以便代码生成器能够正确生成代码来持久化控件属性中的值。

我们还介绍了为编辑属性创建自定义用户界面的方法。有两种风格。第一种风格是，使用控件的开发人员在模态对话框中编辑属性。第二种风格是，使用控件的开发人员在另一个自定义控件中编辑属性，该控件出现在正在编辑的属性下方的下拉位置。

对于非常复杂的自定义控件，或者您希望提供更直接操作方式的控件，您可以实现一个自定义设计器。通过自定义设计器，您可以允许使用控件的开发人员直接使用鼠标操作它。您还可以提供关于控件的更多信息，这样开发人员无需查看“属性”窗口就能快速概览窗口中的所有控件。

在以前的自定义控件技术中，许多设计时功能都嵌入在设计工具中。借助 Visual Studio .NET 和 .NET Framework，*所有*设计时功能都由自定义控件本身封装。这赋予了您前所未有的能力来开发更易用的自定义控件。

---

## 第 13 章：滚动

在构建自定义控件时，您可能会遇到数据过多而屏幕空间不足的问题。您可以采用几种方法来解决这个问题。例如，您可以创建一个选项卡式用户界面，允许用户在视图之间切换，或者根据用户交互创建子窗口或子窗口。一种常见的方法（也是本章要讨论的方法）是创建一个滚动区域，就像在文字处理器中那样，您可以向下或横向滚动以查看整个文档。

有时整个文档被称为*虚拟空间*，而进入文档的“窗口”被称为*可见空间*。可见空间可能占据整个窗口，也可能只占据窗口的一部分。无论哪种情况，您都可以将可见空间视为进入更大虚拟空间的*视口*。例如，当您在 Visual Studio .NET 的代码编辑器中查看代码时，虚拟空间包含您正在查看的源代码文件的整个代码清单。您的代码很少短到足以完全适应代码窗口，因此该窗口带有滚动条，允许您滚动浏览代码。

Windows 窗体类对滚动有相当多的内置支持，但也有一些情况您可能更愿意自己处理滚动。在本章中，我们将探讨 Windows 窗体可以为您做什么，然后研究一些特定情况，在这些情况下您可能希望从代码中处理滚动，而不是依赖 .NET Framework 类库代码。



你可能以为这个话题会在本书前面更专注于 GDI+的章节中讨论。在以往的图形编程工具包实现中，确实如此。然而，在使用 Windows Forms 时，构建可滚动区域最简单且最佳的方式是将其实现为自定义控件。虽然不先构建自定义控件也能实现滚动区域，但过程会繁琐得多。

因此，我将这个话题推迟到介绍自定义控件构建之后。如果你不熟悉自定义控件的构建过程，请在继续本章之前先阅读第 11 章和第 12 章。本章将基于这两章所介绍的内容展开。

### 简单滚动

让我们从一个极其简单的示例开始，演示如何仅利用内置支持来构建一个能够滚动的控件。这个示例将是一个包含显示图像的控件的窗体。

为此，创建一个 Windows Forms 应用程序，并将其命名为 `ScrollingPicture`。我们甚至不需要派生自己的自定义控件，而是直接使用 `Panel` 类。因此，从工具箱中拖拽一个 `Panel` 控件到窗体上。然后，将其背景图像设置为你计算机上的某个图像文件。任何文件都可以，只要它足够大——大到无法完全放入窗体上的面板中。此时，运行示例应该会显示类似图 13-1 的内容（使用一张汽车侧面的 JPG 文件作为背景图像）。

**图 13-1.** *面板控件中的图片*

由于图像太大，无法完全放入面板中，你只能看到它的左上角。显然，你需要滚动条。

### 添加滚动条

要添加滚动条，你需要在面板上设置两个属性：`AutoScroll` 和 `AutoScrollMinSize`。

`AutoScroll` 是一个布尔属性，指示控件是否应准备好显示滚动条。因此，在属性窗口中找到此属性，并将其设置为 `True`。

`AutoScrollMinSize` 的类型是 `Size`。它存储虚拟空间的大小，即如果你的屏幕足够大，你理想中希望控件拥有的总大小。

显然，除非此大小大于控件的实际大小，否则显示滚动条毫无意义，而实际情况正是如此。只有当 `AutoScrollMinSize.Height` 大于其 `Size.Height` 属性时，控件才会显示垂直滚动条；只有当 `AutoScrollMinSize.Width` 大于其 `Size.Width` 属性时，控件才会显示水平滚动条。

`AutoScrollMinSize` 还被控件用于计算允许用户滚动的距离以及滚动条的大小。

你也会在属性窗口中找到 `AutoScrollMinSize`，并且可以在那里设置它，但本示例中我们不会这样做。我们不会为其设置硬编码值，而是让控件根据其显示的图像大小在运行时计算该值。因此，对 `Form1` 类的构造函数进行如下修改：

```csharp
public Form1()
{
    InitializeComponent();
    this.panel1.AutoScrollMinSize = this.panel1.BackgroundImage.Size;
}
```

现在重新运行应用程序。你的窗体现在应该有了滚动条，如图 13-2 所示。你会发现可以滚动查看整个图像。

**图 13-2.** *面板控件中滚动的图片*

### 设置滚动条位置

我们添加的滚动条允许用户滚动，但如果你想控制滚动条的位置呢？例如，如果你正在开发一个文字处理应用程序，并希望允许用户搜索某些文本，那么程序很可能应该通过移动滚动条来响应搜索，以便将所查找的文本显示在视口中。



我们将开发 `ScrollingPicture` 示例来演示如何实现这一功能。与启动时滚动条默认显示图片左上角区域不同，我们将让应用程序启动时显示图片的中央部分。

你可以使用 `AutoScrollPosition` 属性来设置（和获取）滚动条的位置。该属性返回视口左上角点相对于虚拟空间左上角的坐标。在本例中，该值为 `(0, 0)`。

在窗体实际加载之前，无法设置滚动条位置，因此我们必须为 `Load` 事件添加一个事件处理程序。代码如下所示：

```
private void Form1_Load(object sender, System.EventArgs e)
{
    int midX = this.panel1.AutoScrollMinSize.Width/2;
    int midY = this.panel1.AutoScrollMinSize.Height/2;
    int halfSizeX = this.panel1.Size.Width/2;
    int halfSizeY = this.panel1.Size.Height/2;
    int startPosX = midX-halfSizeX;
    if (startPosX < 0) startPosX = 0;
    int startPosY = midY-halfSizeY;
    if (startPosY < 0) startPosY = 0;
    this.panel1.AutoScrollPosition = new Point(startPosX, startPosY);
}
```

这段代码的主要部分用于计算显示图片中心所需的滚动位置。公式为：虚拟空间的宽度减去控件宽度，再除以 2，用于水平滚动条；垂直滚动条的计算类似。但是，如果此公式得出的值小于零，我们将位置设为零（值小于零表示控件尺寸大于虚拟空间尺寸，因此无论如何都不会显示滚动条）。

添加此代码后，窗体启动时如图 13-3 所示。

**图 13-3.** *调整滚动条后的滚动图片*

### 在视口中绘图

`ScrollingPicture` 示例特别简单，因为 `Panel` 类自行处理了所有绘图。但是，如果你在代码中自行绘图，则需要在绘图代码中考虑滚动条的位置。

例如，假设你需要在虚拟空间的 `(100, 100)` 点绘制某些内容——一个字符串、一个矩形，甚至使用 `Graphics.DrawImage()` 绘制图像。如果滚动条设置使得视口显示虚拟空间的左上角，那么在该点 `(100, 100)` 绘制项目是没问题的。但是，假设用户向下滚动了 50 像素，向右滚动了 30 像素，使得控件的 `AutoScrollPosition` 属性为 `(30, 50)`。那么虚拟空间中的点 `(100, 100)` 对应于实际视口中的点 `(70, 50)`，因此该项目实际上需要在位置 `(70, 50)` 处绘制。虽然这听起来很复杂，但正如你很快会看到的，使用 `Graphics.TranslateTransform()` 方法可以非常简单地处理这个问题。

在本节中，我们将开发另一个简短的示例，名为 `ScrollingText`。此示例与前一个类似，不同之处在于它会在四个位置显示字符串 "Hello, World"，这意味着我们将自行处理绘图代码。此外，该控件将自行处理其滚动能力，而不是由包含它的窗体来设置。图 13-4 显示了该示例的外观。

**图 13-4.** *滚动文本*

首先，创建一个名为 `ScrollingText` 的新 Windows 控件库项目。（由于这是一个与之前示例完全独立的新示例，你可以创建一个新解决方案并将项目放入其中。）接下来，将文件重命名为 `ScrollingText.cs`，这也会将 `(Name)` 属性设置为 `ScrollingText`。

修改代码，使控件类派生自 `Panel`：

```
public partial class ScrollingText : System.Windows.Forms.Panel
```

使用属性窗口，将控件的 `BackColor` 属性设置为 `System.Window`，将 `AutoScroll` 属性设置为 `True`，并将 `AutoScrollMinSize` 属性设置为 `(600,400)`。

现在添加一个成员字段，用于存储文本的字体：

```
Font textFont = new Font("Times New Roman", 24);
```

接下来，为 `Paint` 事件添加以下事件处理程序：

```
private void ScrollingText_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.TranslateTransform(
        this.AutoScrollPosition.X, this.AutoScrollPosition.Y);
    g.DrawString("Hello, World", textFont, Brushes.Black, 40, 40);
    g.DrawString("Hello, World", textFont, Brushes.Red, 40, 240);
    g.DrawString("Hello, World", textFont, Brushes.Blue, 350, 40);
    g.DrawString("Hello, World", textFont, Brushes.Green, 350, 240);
}
```

以下是这里的关键代码行：

```
g.TranslateTransform(
    this.AutoScrollPosition.X, this.AutoScrollPosition.Y);
```

就绘图操作而言，这会将原点移动与控件当前滚动量相同的量。这意味着无论滚动条位置如何，文本都将出现在正确的位置。

要测试该控件，你只需创建一个 Windows 窗体应用程序并将该控件添加到窗体中即可。

### 选择滚动技术

到目前为止你看到的示例应该能让你了解如何让滚动完全由 Microsoft 提供的 Windows Forms 类来管理。你也看到了仅通过设置控件上的几个属性来实现滚动是多么容易。因此，你可能想知道为什么你*不*想以这种方式编写滚动代码。实际上，有几种原因会让你选择其他技术。

#### 为什么使用替代滚动技术？

以下是考虑使用替代滚动技术的主要原因：

**添加滚动支持：** 并非 `System.Windows.Forms` 命名空间中的所有控件都支持滚动。为了支持滚动，控件必须直接或间接派生自 `System.Windows.Forms.ScrollableControl` 类。许多类都是这种情况，包括 `TextBox`、`ListBox` 和 `Form` 类本身，但也有例外。最重要的是，`Control` 类不支持滚动。`Panel` 类支持，这就是为什么在前面的示例中，我们将自定义控件派生自 `Panel` 而不是 `Control`。当然，如果你愿意，完全可以阻止你直接从 `ScrollableControl` 派生自定义控件。`Panel` 类为 `ScrollableControl` 添加了便于包含子控件的功能。

**实现平滑滚动：** 你可能想要实现*平滑滚动*，这是一种对于大量滚动非常有用的技术。当你单击以将滚动条移动很大距离时，视口不会像 Microsoft Windows Forms 类提供的滚动那样瞬间跳转到新位置，平滑滚动会在大约半秒的时间间隔内带你到达那里，使你的应用程序看起来更加精致和专业。例如，你可以在多列列表自定义控件中使用此技术。当用户向上或向下滚动时，不是让列表直接跳转到新位置，而是可以一次几个像素地增量滚动，并且快速执行增量滚动，使其看起来像是滑动到新位置。这为用户提供了关于刚刚执行的导航操作的额外视觉提示。

**获得底层控制：** 如果你依赖派生自 `ScrollableControl` 的控件，并依赖其内置的滚动功能，那么你将无法对滚动或控件响应用户滚动而采取的任何操作进行底层控制。如果你自己实现滚动，那么你可以访问例如用户滚动时发生的事件，以便提供你自己的处理程序。



##### 处理无限虚拟空间

处理无限虚拟空间的一种滚动技术是使用一个代表整个虚拟空间的内存绘制表面，并根据需要将图像的适当部分传输到屏幕。另一种技术是简单地将视口的内容绘制到屏幕上。

考虑本章中的第一个示例，该示例使用了可滚动的图像。尽管我们一次只查看图像的一部分，但整个图像必须作为与`Panel`控件关联的背景图像保留在内存中。另一方面，在第二个示例中，涉及在`Paint`事件中绘制文本，没有这样的内存区域。已绘制内容的唯一记录就是屏幕本身。

如果虚拟空间的大小有限（如这两个示例所示），在内存中保存整个虚拟空间的表示没有问题。然而，对于许多应用程序（如电子表格或文字处理器），虚拟空间的大小可能是无限的。在这种情况下，使用虚拟空间永久保存在内存中的绘制技术是不可行的。

如果你不想使用`ScrollableControl`的滚动支持，通常的技术是从工具箱向控件添加水平和垂直滚动条。这些由`HScrollBar`和`VScrollBar`类表示。然后，你可以为这些类引发的各种滚动事件添加处理程序，以实现滚动。

#### 应该使用哪种方法？

构建滚动控件所采用的方法取决于你所需的功能：

**是否需要使用其他 Windows Forms 控件来组合此自定义控件？** 如果你正在使用其他控件（如按钮、文本框等）组合此自定义控件，不需要使用 GDI+ 绘制到自定义控件中，并且虚拟空间大小有限，则应通过从`UserControl`类（该类派生自`ScrollableControl`）派生来构建自定义控件。如果向自定义控件添加子控件，这些子控件称为*组成控件*，如第 12 章所述。

**是否需要使用 GDI+ 绘制到自定义控件中？** 如果你需要使用 GDI+ 绘制到自定义控件中，没有使用其他控件组合此自定义控件，虚拟空间大小有限，并且不希望实现平滑滚动，那么你甚至不需要构建自定义控件。你可以创建一个`PictureBox`控件的实例，将其放置在`Panel`控件中，绘制到图像中（如第 5 章所示），并将自定义控件的`BackgroundImage`属性设置为刚构建的图像。或者，你可以像前面的示例一样，直接绘制到`Panel`或类似的控件中。如果你既需要绘制到虚拟空间中，又需要向其中添加组成控件，并且虚拟空间大小有限，则从`UserControl`类派生，构建图像，绘制到图像中，并将自定义控件的`BackgroundImage`属性设置为构建的图像。

**是否要创建平滑滚动的虚拟空间？** 如果你开发一个平滑滚动的应用程序，它将具有滑动而非跳跃的外观。如果要实现平滑滚动，则从`UserControl`类派生，并向自定义控件添加水平和垂直滚动条。你构建图像，绘制到图像中，并管理自定义控件中图像的绘制。

**虚拟空间是否非常大，例如可能用于地图自定义控件？** 在地图自定义控件中，用户可能能够平移非常大的区域，创建包含整个可平移区域的图像可能不切实际。为此，你从`UserControl`类派生，并添加水平和垂直滚动条。不绘制到图像，而是直接响应`Paint`事件，并自行管理视口的位置。

在以下各节中演示了绘制到自定义控件和使用平滑滚动的技术。

### 使用 Panel 滚动另一个控件

让我们考虑如何处理不支持滚动的控件的滚动。在绘制到不支持滚动的控件（例如`PictureBox`）的情况下，可以将此控件嵌入到支持滚动的控件中。这种方法非常简单，你可能已经知道如何实现。

为了演示这种技术，我们将完成一个示例，该示例看起来与`ScrollText`示例完全相同：它将在虚拟空间中的多个位置显示“Hello, World”，并允许用户在其间滚动。但是，我们将绘制到`PictureBox`，并将该控件放入`Panel`控件中，而不是绘制到可滚动控件。我们将安排在加载窗体时，将文本绘制到位图中，然后将此位图加载到`PictureBox`控件中。

这样做可以提高滚动时的性能，因为这意味着当用户滚动时，无需重新绘制出现的视口新部分；它已经绘制完成，因此只需将图像从内存中的位图传输过来即可。

将图像从一个位图传输到另一个位图称为*BitBlt*（位块传输）操作，我们将在下一章中探讨。但是，你确实需要知道，这种技术会存储整个虚拟空间的图像，因此仅当虚拟空间大小有限时才应使用。

要开始此示例，请向解决方案添加一个新的 Windows 应用程序，并将其命名为`PictureBoxScrollText`。将一个`Panel`控件拖到窗体上。使用“属性”窗口，将`Panel`的`AutoScroll`属性设置为`True`，将`AutoScrollMinSize`设置为`(600,400)`。

现在将一个`PictureBox`控件放入`Panel`控件中（放在实际的`Panel`中，而不是主窗体中），并将其`Dock`属性设置为`Fill`，使其占据`Panel`的整个区域。使用“属性”窗口将`PictureBox`的`BackColor`设置为`SystemWindow`。

现在我们可以修改`Form1`类的代码。首先，添加以下字段：

```csharp
public class Form1 : System.Windows.Forms.Form
{
    Font textFont = new Font("Times New Roman", 24);
```

为`Form`添加一个`Load`事件处理程序，并按如下方式修改它：

```csharp
private void Form1_Load(object sender, System.EventArgs e)
{
    Bitmap b = new Bitmap(600, 600);
    Graphics g = Graphics.FromImage(b);
    g.FillRectangle(
        Brushes.White, new Rectangle(0, 0, b.Width, b.Height));
    g.DrawString("Hello, World", textFont, Brushes.Black, 40, 40);
    g.DrawString("Hello, World", textFont, Brushes.Red, 40, 240);
    g.DrawString("Hello, World", textFont, Brushes.Blue, 350, 40);
    g.DrawString("Hello, World", textFont, Brushes.Green, 350, 240);
    pictureBox1.BackgroundImage = b;
    pictureBox1.Size = b.Size;
}
```

此绘制代码与之前的`ScrollText`示例非常相似，只是我们不再需要为`Graphics`对象设置`TranslateTransform()`方法。

生成并运行应用程序。你将看到可以平移绘制的图像。如果应用程序的状态发生变化，你可以再次绘制到同一图像中，或者创建新图像，绘制到其中，并在`PictureBox`控件上设置新图像。

### 平滑滚动

创建平滑滚动的虚拟空间可以使你的应用程序具有非常精致的外观。



### 平滑滚动

除了提升视觉效果外，平滑滚动还能增强应用程序的功能性，因为它为用户提供了关于刚刚执行的导航操作的额外视觉线索。当用户按下向下箭头键时，自定义控件的内容会向上滑动，这微妙地确认了他们按下了想要按的键。如果显示内容只是跳转到一个新位置，视觉线索仅表明位置发生了变化；除了滚动条的新位置外，没有任何线索能确认移动方向是向上而非向下。

在本节中，我们将通过一个示例来演示平滑滚动。我们将创建一个包含自定义控件图形内容的图像，并在视口后方适当地滑动该图像，从而实现平滑滚动。该方法涉及以下主要任务：

- 创建一个派生自 `UserControl` 的自定义控件，并添加水平和垂直滚动条作为组成控件。
- 编写一个 `Paint` 事件处理程序，在自定义控件中按需绘制图像。

此外，`Paint` 事件处理程序还会在自定义控件中未被图像覆盖的任何区域绘制背景色。

在滑动图像时，我们需要在适当的位置和时间多次绘制图像。我们不希望通过失效并等待 `Paint` 事件为每次图像绘制触发的方式来实现。相反，我们希望有一个循环来执行绘制，然后在每次循环迭代中使用 `Thread` 类的 `Sleep()` 方法。一旦我们涉及事件队列（就像失效并等待 `Paint` 事件那样），系统性能将变得不确定。无法保证 `Paint` 事件会按时触发，这可能导致滑动看起来不够平滑。

#### 创建平滑可滚动控件

平滑可滚动控件的外观与之前的示例类似。它在视口中的多个位置显示文本“Hello, World”，如图 13-5 所示。

![图 182](img/index-372_1.png)

**356**  
第 13 章 ■ 滚动

**图 13-5.** *一个平滑可滚动控件*

要编写此示例代码，请创建一个新的 Windows 控件库，并将其命名为 `SmoothScrollableControl`。将 `UserControl1.cs` 重命名为 `SmoothScrollableControl.cs`。

请注意，由于我们自行实现了滚动功能，因此并未使用 `UserControl` 的滚动能力。无论我们是派生自 `UserControl`、`Panel` 还是 `Control`，应用程序的工作方式都是相同的。然而，派生自 `UserControl` 可以在 Visual Studio .NET 的设计视图中提供稍微更友好的界面。因此，我们将保持控件派生自 `UserControl`。

现在，使用工具箱将 `HScrollBar` 和 `VScrollBar` 控件添加到 `SmoothScrollableControl`，并分别将其 `Dock` 属性设置为 `Bottom` 和 `Right`。使用属性窗口将这些滚动条分别重命名为 `hScrollBar` 和 `vScrollBar`。

接下来，我们需要对控件的代码进行一些修改。首先，添加一个 `System.Threading` 命名空间引用。我们将需要 `System.Threading.Thread` 类来控制平滑滚动的时间：

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Drawing;
using System.Data;
using System.Text;
using System.Windows.Forms;
using System.Threading;
```

现在，将以下字段添加到类中：

```csharp
public class SmoothScrollableControl : System.Windows.Forms.UserControl
{
    private Image scrollingImage;
    private Point originOfImage = new Point(0, 0);
}
```

`scrollingImage` 将包含虚拟空间的位图，而 `originOfImage` 存储视口的坐标。

**357**  
第 13 章 ■ 滚动

我们将添加一个公共属性，以允许客户端代码访问滚动图像：

```csharp
public Image ScrollingImage
{
    get
    {
        return scrollingImage;
    }
    set
    {
        scrollingImage = value;
        adjustScrollBars();
    }
}
```



另外，添加一个属性，该属性返回控件中实际可用于绘制图像的区域，即客户区减去滚动条所占用的区域：

```csharp
public Rectangle ScrollingImageRectangle
{
    get
    {
        return new Rectangle(0, 0, this.vScrollBar.Left,
            this.hScrollBar.Top);
    }
}
```

同时，按如下方式修改构造函数：

```csharp
public SmoothScrollableControl()
{
    InitializeComponent();
    this.SetStyle(ControlStyles.Opaque, true);
}
```

将样式设置为`ControlStyles.Opaque`可使绘制更高效，并通过阻止控件绘制背景色来防止闪烁。由于位图和滚动条将完全覆盖视口，因此不需要背景色。

接下来，我们将研究绘制过程。首先，这是一个辅助方法，用于计算出与视口对应的客户区部分（正如我们刚才所见，即排除滚动条后的客户区），并将位图的相应部分绘制到该区域：

```csharp
private void drawImage(Graphics g, int x, int y)
{
    g.SetClip(ScrollingImageRectangle);
    Rectangle drawRect =
        new Rectangle(new Point(x, y), ScrollingImageRectangle.Size);
    g.DrawImage(this.scrollingImage,
        ScrollingImageRectangle, drawRect, GraphicsUnit.Pixel);
}
```

#### 编写 Paint 事件处理程序

现在让我们检查`Paint`事件处理程序。请注意，当用户滚动时不会调用此处理程序。您很快就会看到，滚动事件的处理程序会直接调用`drawImage()`辅助方法来更新显示。每当有其他原因需要重新绘制控件时（例如，控件刚从最小化状态恢复），就会调用此事件处理程序。它负责将位图的相关部分复制到屏幕，同时将图像右侧和下方可能需要重新绘制的任何其他区域涂白。

```csharp
private void SmoothScrolling_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Brush bgb = new SolidBrush(this.BackColor);
    if (this.scrollingImage != null)
    {
        drawImage(g, this.originOfImage.X, this.originOfImage.Y);
        g.ResetClip();
        Rectangle r;
        // 绘制图像右侧和垂直滚动条左侧的区域
        r = new Rectangle(scrollingImage.Width, 0,
            this.vScrollBar.Left - scrollingImage.Width,
            this.ScrollingImageRectangle.Height);
        if (! r.IsEmpty)
            g.FillRectangle(bgb, r);
        // 绘制图像下方和水平滚动条上方的区域
        r = new Rectangle(0, scrollingImage.Height,
            this.ScrollingImageRectangle.Width,
            this.hScrollBar.Top - scrollingImage.Height);
        if (! r.IsEmpty)
            g.FillRectangle(bgb, r);
        // 绘制控件右下角的小矩形
        r = new Rectangle(this.hScrollBar.Right, this.vScrollBar.Bottom,
            this.ClientRectangle.Width - this.hScrollBar.Right,
            this.ClientRectangle.Height - this.vScrollBar.Bottom);
        g.FillRectangle(bgb, r);
    }
    else
    {
        g.FillRectangle(bgb, this.ClientRectangle);
    }
}
```

让我们看看处理滚动条本身的代码。

#### 调整滚动条的方法

首先是一个辅助方法，用于计算滚动条的正确长度，并设置描述其允许滚动距离的各种属性：

```csharp
private void adjustScrollBars()
{
    if (scrollingImage != null)
    {
        hScrollBar.Minimum = 0;
        hScrollBar.Maximum = scrollingImage.Width;
        hScrollBar.LargeChange = ScrollingImageRectangle.Width;
        hScrollBar.SmallChange = ScrollingImageRectangle.Width / 10;
        hScrollBar.Value = originOfImage.X;
        vScrollBar.Minimum = 0;
        vScrollBar.Maximum = scrollingImage.Height;
        vScrollBar.LargeChange = ScrollingImageRectangle.Height;
        vScrollBar.SmallChange = ScrollingImageRectangle.Height / 10;
        vScrollBar.Value = originOfImage.Y;
    }
}
```

#### 滑动滚动条的方法



滚动事件处理器（我们稍后会看到）都会调用另一个辅助方法`slide()`。

这个辅助方法处理滚动条从给定的旧位置滑动到新位置的过程（这些位置存储为视口左上角相对于虚拟空间左上角的坐标）。`slide()`方法是实际执行平滑滚动操作的地方。它进入一个循环。在循环的每次迭代中，我们以增量滚动的位置重新绘制视口，然后使用`Thread.Sleep()`方法等待 10 毫秒（0.01 秒），然后进入下一次迭代。

```
private void slide (Point oldP, Point newP)
{
    Graphics g = this.CreateGraphics();
    if (oldP.X != newP.X)
    {
        // 水平滑动
        bool goingUp = newP.X - oldP.X > 0;
        int delta = (newP.X - oldP.X) / 12;
        if (goingUp && delta < 1)
            delta = 1;
        if (!goingUp && delta > -1)
            delta = -1;
        int i = oldP.X;
        while (true)
        {
            if (i == newP.X)
                break;
            i += delta;
            if (goingUp && i > newP.X)
            {
                i = newP.X;
                continue;
            }
            if (!goingUp && i < newP.X)
            {
                i = newP.X;
                continue;
            }
            drawImage(g, i, oldP.Y);
            if (i != newP.X)
                Thread.Sleep(10);
        }
    }
    if (oldP.Y != newP.Y)
    {
        // 垂直滑动
        bool goingUp = newP.Y - oldP.Y > 0;
        int delta = (newP.Y - oldP.Y) / 12;
        if (goingUp && delta < 1)
            delta = 1;
        if (!goingUp && delta > -1)
            delta = -1;
        int i = oldP.Y;
        while (true)
        {
            if (i == newP.Y)
                break;
            i += delta;
            if (goingUp && i > newP.Y)
            {
                i = newP.Y;
                continue;
            }
            if (!goingUp && i < newP.Y)
            {
                i = newP.Y;
                continue;
            }
            drawImage(g, oldP.X, i);
            if (i != newP.Y)
                Thread.Sleep(10);
        }
    }
}
```

#### 滚动事件处理器

现在我们来看滚动事件的事件处理器。要添加垂直滚动事件处理器，请在 Visual Studio .NET 的设计窗口中单击垂直滚动条。然后使用属性窗口找到`Scroll`事件，双击它来添加事件处理器。

当用户单击滚动条进行滚动时，会引发`Scroll`事件。其处理器接收一个`ScrollEventArgs`参数。`ScrollEventArgs`提供了一个属性`Type`，用于指示滚动事件的性质。`ScrollEventType.SmallIncrement`和`ScrollEventType.SmallDecrement`表示用户单击了滚动条两端的小箭头以执行增量滚动。`LargeIncrement`和`LargeDecrement`值表示用户单击了滚动条中的浅色区域以大幅移动滚动条，或者实际单击并拖动了滚动条本身。

为垂直滚动条添加以下`Scroll`事件处理器代码：

```
private void vScrollBar_Scroll(
    object sender, System.Windows.Forms.ScrollEventArgs e)
{
    switch (e.Type)
    {
        case ScrollEventType.SmallIncrement:
            goto case ScrollEventType.LargeDecrement;
        case ScrollEventType.LargeIncrement:
            goto case ScrollEventType.LargeDecrement;
        case ScrollEventType.SmallDecrement:
            goto case ScrollEventType.LargeDecrement;
        case ScrollEventType.LargeDecrement:
            Point oldOrigin = originOfImage;
            originOfImage = new Point(originOfImage.X, e.NewValue);
            slide(oldOrigin, originOfImage);
            break;
        default:
            originOfImage = new Point(originOfImage.X, e.NewValue);
            this.Invalidate();
            break;
    }
}
```

类似地，为水平滚动条添加以下代码：

```
private void hScrollBar_Scroll(
    object sender, System.Windows.Forms.ScrollEventArgs e)
{
    switch (e.Type)
    {
        case ScrollEventType.SmallIncrement:
            goto case ScrollEventType.LargeDecrement;
        case ScrollEventType.LargeIncrement:
            goto case ScrollEventType.LargeDecrement;
        case ScrollEventType.SmallDecrement:
            goto case ScrollEventType.LargeDecrement;
        case ScrollEventType.LargeDecrement:
            Point oldOrigin = originOfImage;
            originOfImage = new Point(e.NewValue, originOfImage.Y);
            slide(oldOrigin, originOfImage);
            break;
        default:
    }
}
```



`originOfImage = new Point(e.NewValue, originOfImage.Y);` `this.Invalidate();`

`break;`

`}`

`}`

##### 调整大小事件处理程序

我们还需要添加最后一个方法，即 `SmoothScrollableControl` 控件上 `Resize` 事件的事件处理程序。如果控件大小被调整，我们需要重新计算滚动条的位置，并可能重绘视口。

```
private void SmoothScrollableControl_Resize(
    object sender, System.EventArgs e)
{
    if (scrollingImage != null)
    {
        int x = Math.Min(originOfImage.X,
            scrollingImage.Width - ScrollingImageRectangle.Width);
        x = Math.Max(x, 0);
        int y = Math.Min(originOfImage.Y,
            scrollingImage.Height - ScrollingImageRectangle.Height);
        y = Math.Max(y, 0);
        originOfImage = new Point(x, y);
    }
    adjustScrollBars();
    this.Invalidate();
}
```

现在，您可以生成该控件并将其添加到工具箱中。

##### 测试控件

向项目中添加一个名为 `TestSmoothScrollableControl` 的新 Windows 应用程序，并将其设为启动项目。在测试应用程序中添加对自定义控件的引用，并在窗体表面放置一个 `SmoothScrollableControl` 控件。

`SmoothScrollableControl` 类本身实现了在视口中显示虚拟空间并实现平滑滚动所需的所有功能。除此之外，它是一个通用类。它不指定虚拟空间中的图像。这需要由包含它的窗体来完成。因此，我们需要为窗体添加一个 `Load` 事件，并按如下方式修改代码：

```
private void Form1_Load(object sender, System.EventArgs e)
{
    Bitmap b = new Bitmap(600, 600);
    Graphics g = Graphics.FromImage(b);
    g.FillRectangle(Brushes.White,
        new Rectangle(0, 0, b.Width, b.Height));
    g.DrawString("Hello, World",
        new Font("Times New Roman", 24), Brushes.Black, 40, 40);
    g.DrawString("Hello, World",
        new Font("Times New Roman", 24), Brushes.Red, 350, 40);
    g.DrawString("Hello, World",
        new Font("Times New Roman", 24), Brushes.Blue, 40, 240);
    g.DrawString("Hello, World",
        new Font("Times New Roman", 24), Brushes.Green, 350, 240);
    g.DrawString("Hello, World",
        new Font("Times New Roman", 24), Brushes.Aquamarine, 40, 440);
    g.DrawString("Hello, World",
        new Font("Times New Roman", 24), Brushes.Magenta, 350, 440);
    smoothScrollableControl1.ScrollingImage = b;
}
```

现在，我们可以生成并运行应用程序。然后，单击滚动条即可看到平滑滚动效果。按下键盘上的方向键也会触发平滑滚动。

### 总结

在本章中，您看到了几种创建可滚动虚拟空间的方法。在几乎所有情况下，使用自定义控件来实现可滚动虚拟空间都要容易得多。

您了解了如何构建具有以下特征的虚拟空间：

-   虚拟空间可以包含多个组成控件。您可以通过创建自定义控件并派生自 `UserControl` 类来实现这一点。
-   如果您还想在包含组成控件的虚拟空间中绘制图形，可以将图形绘制到图像中，然后为自定义控件设置 `BackgroundImage` 属性。
-   如果只有图形，并且虚拟空间的大小有限，您甚至不需要创建自定义控件。您可以将图形绘制到图像中，为 `PictureBox` 控件设置 `BackgroundImage` 属性，将 `PictureBox` 控件放入 `Panel` 控件中，然后设置 `Panel` 控件的某些属性。
-   如果您想创建一个平滑滚动的虚拟空间，可以从 `UserControl` 类派生，并自行处理滚动条事件。在本章中，您完成了一个示例实现。

还有一个对构建自定义控件至关重要的主题。用户能够使用鼠标操作您的自定义控件非常重要。在下一章中，您将了解如何处理鼠标事件和光标。

---

## 第 14 章：鼠标事件与光标

大多数自定义控件允许用户使用鼠标与之交互。很难想象一个不允许用户用鼠标操作的自定义控件。编写实现鼠标交互的程序很容易，但有一些重要的细节需要注意。

阅读本书的大多数程序员都熟悉鼠标事件，并且可能已经为它们编写过事件处理程序。因此，我们不会在最简单的鼠标事件处理上花费太多时间，而是将重点放在更高级的问题上，主要是那些与构建自定义控件相关的问题。在大多数情况下，在 Windows 窗体中处理鼠标事件与在 MFC 和其他工具包中处理鼠标事件类似。没有太多意外之处，但也有一些。

本章首先简要回顾 .NET 中可用的鼠标事件。然后介绍鼠标光标、命中测试和鼠标事件路由。在介绍 `BitBlt` 之后，我们还将探讨拖拽绘制和拖拽滚动。

### 鼠标事件

共有七个鼠标事件，如表 14-1 所示。这些事件定义在 `Control` 类中。大多数 Windows 窗体类（包括 `Form` 类）都派生自 `Control` 类。

**表 14-1.** 低级鼠标事件

| 事件 | 描述 |
| --- | --- |
| `MouseDown` | 当光标位于控件上方且用户按下鼠标按钮时引发。 |
| `MouseEnter` | 当光标进入控件且未按下任何鼠标按钮时引发。 |
| `MouseHover` | 当鼠标光标悬停在控件上方时引发。 |
| `MouseLeave` | 当鼠标光标离开控件时引发。 |
| `MouseMove` | 当鼠标光标在控件上移动时引发。 |
| `MouseUp` | 当鼠标按钮被释放时引发。默认情况下，此事件始终发送到按下鼠标按钮时的控件。 |
| `MouseWheel` | 当控件拥有焦点且用户滚动鼠标滚轮时引发。 |

如果用户将鼠标光标移入控件并执行某些操作，根据用户具体执行的操作，事件的正常顺序大致为 `MouseEnter`、`MouseMove`、`MouseHover`/`MouseDown`/`MouseWheel`、`MouseUp`、`MouseLeave`。

此外，了解表 14-2 中列出的更高级别的鼠标事件也很有价值。

**表 14-2.** 高级鼠标事件

| 事件 | 描述 |
| --- | --- |
| `Click` | 用户已单击鼠标按钮。 |
| `DoubleClick` | 用户已双击鼠标按钮。 |

这些更高级别的事件每个都封装了几个低级事件。例如，当用户按下并释放鼠标左键时，会引发 `Click` 事件。

这些事件对于简单的工作很有用。但是，如果您希望应用程序在鼠标事件方面表现得更精细，您可能希望使用诸如 `MouseDown` 之类的低级事件来获得更精细的控制。因此，本章我们将重点介绍低级事件。

> **注意** 在本章中，我将常规地引用鼠标按钮或鼠标左键。在这两种情况下，这都意味着用于单击事件的鼠标按钮。在默认的 Windows 设置下，这将是鼠标左键，但显然，如果您为惯用左手的人设置了计算机，这将是鼠标右键。本章完全不考虑上下文菜单事件或上下文鼠标按钮（通常是右键）。

### 鼠标光标

图形用户界面的关键设计原则之一是，您始终希望尽可能多地为用户提供视觉反馈。鼠标光标是为他们提供视觉线索的好方法。有多种标准鼠标光标可供您使用，以帮助应用程序的用户。此外，您还可以创建自定义鼠标光标，以匹配自定义控件的样式和用途。



# 鼠标事件与光标

每个鼠标光标都有一个所谓的*热区*（hot spot）。这是光标位图中与鼠标实际位置精确对应的点；也就是说，该位置将作为鼠标位置传递给事件处理程序。对于标准箭头光标，热区是箭头的尖端。I-beam 光标的热区是 I-beam 上靠近底端的一个点，如图 14-1 所示。

**图 14-1.** *箭头和 I-beam 光标上的热区*

需要注意的是，热区不一定位于光标的左上角。理论上，它可以是光标区域内的任意点，并且不同光标的热区位置也不同。如图 14-1 所示，标准箭头光标为用户提供了关于热区位置的非常清晰的视觉提示，但 I-beam 光标则并非如此。

`Cursor`类封装了鼠标光标的功能。你可以从文件或`Stream`创建光标。此外，还有许多标准光标可以通过`Cursors`类的静态属性获取。如果将光标设置为`Cursors.Default`，则光标为默认光标，通常是箭头光标。

#### 使用标准鼠标光标

有大量标准鼠标光标可用。你可以通过`Cursors`类的静态属性获取其中任何一个。例如，要将当前控件（假设通过`this`引用访问）的光标设置为手形光标，可以使用以下代码：`this.Cursor = Cursors.Hand;`

要将光标设置为十字形，可以编写以下代码：`this.Cursor = Cursors.Cross;`

以下是返回不同光标的`Cursors`属性：

`AppStarting`
`Arrow`
`Cross`
`Hand`
`Help`
`HSplit`
`IBeam`
`No`
`NoMove2D`
`NoMoveHoriz`
`NoMoveVert`
`PanEast`
`PanNE`
`PanNorth`
`PanNW`
`PanSE`
`PanSouth`
`PanSW`
`PanW`
`SizeAll`
`SizeNESW`
`SizeNS`
`SizeNWSE`
`SizeWE`
`UpArrow`
`VSPlit`
`WaitCursor`

此外，还有一个名为`Cursors.Default`的属性返回默认光标。

#### 更改鼠标光标

以下示例演示了标准光标的使用。这是一个简单的 Windows 应用程序，显示四个矩形。每个矩形关联一个不同的光标，当鼠标移动到每个矩形上时，光标会相应改变。如果单击鼠标，等待光标会显示一秒钟，并且在此期间鼠标事件的处理会暂停。图 14-2 显示了运行中的应用程序。

**图 14-2.** *更改鼠标光标*

要开始此示例，请创建一个名为`CursorsExample`的新 Windows 应用程序。向窗体添加一个`MouseMove`事件处理程序，并按如下方式修改它：

```
private void Form1_MouseMove (object sender, System.EventArgs e)
{
    Point p = new Point(e.X, e.Y);
    Rectangle r;

    if (new Rectangle(0, 0, 100, 100).Contains(p))
        this.Cursor = Cursors.Cross;
    else if (new Rectangle(100, 0, 100, 100).Contains(p))
        this.Cursor = Cursors.Hand;
    else if (new Rectangle(0, 100, 100, 100).Contains(p))
        this.Cursor = Cursors.VSplit;
    else if (new Rectangle(100, 100, 100, 100).Contains(p))
        this.Cursor = Cursors.UpArrow;
    else
        this.Cursor = Cursors.Default;
}
```

请注意，由于`MouseMove`事件触发非常频繁，因此在该事件中尽可能少地执行处理非常重要。在这种情况下，处理程序乍一看似乎有些可疑，因为我们一直在设置鼠标光标。然而，这并非问题，因为我们所做的只是设置一个引用。

现在添加一个`Paint`事件处理程序，并按如下方式修改它：

```
private void Form1_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;

    g.FillRectangle(Brushes.Blue, 0, 0, 100, 100);
    g.FillRectangle(Brushes.Red, 100, 0, 100, 100);
    g.FillRectangle(Brushes.Yellow, 0, 100, 100, 100);
    g.FillRectangle(Brushes.Green, 100, 100, 100, 100);
}
```

运行应用程序。你会看到，当鼠标在窗口上移动时，鼠标光标会发生变化。如果将鼠标移动到彩色方块右侧的区域，鼠标光标会变为默认光标。如果将鼠标移动到窗口边框上，光标会变为相应的调整大小光标。

#### 在指定时间段内更改为等待光标

有时，你可能希望在整个应用程序中将光标更改为`WaitCursor`一段时间，例如在进行大量处理时。为此，可以将静态属性`Cursor.Current`设置为`Cursors.WaitCursor`。设置`Cursor.Current`与设置当前控件的`Cursor`属性不同，原因有两个：

- 对`Cursor.Current`的赋值仅在当前事件处理程序返回之前，或直到你的代码调用`Application.DoEvents()`方法之前有效。
- 将`Cursor.Current`赋值为除默认光标`Cursor.Default`以外的任何值，都会在临时光标生效期间阻止鼠标事件的处理。

这正是你期望的行为：你可以将光标设置为`Cursors.WaitCursor`，然后不再管它。处理完成后，你从事件处理程序返回，光标会恢复为正确的光标。要查看此功能，请将以下两行代码添加到窗体的`Click`事件处理程序中：

```
private void Form1_Click(object sender, System.EventArgs e)
{
    Cursor.Current = Cursors.WaitCursor;
    System.Threading.Thread.Sleep(1000);
}
```

这会将光标更改为`WaitCursor`一秒钟。

#### 创建自定义鼠标光标

在构建自定义控件时，你可能会发现没有现成的光标能满足你的需求。例如，你可能有一个地图自定义控件，允许用户放大和缩小。当控件处于放大/缩小模式时，你希望更改鼠标光标，以便在用户单击时提供视觉提示，表明将发生特殊操作。

如果你需要一种特殊类型的光标，可以创建一个自定义光标。

构建自定义光标最简单的方法是从现有光标开始。你可以通过搜索扩展名为`.cur`的文件来获取现有光标，这些文件位于安装 Visual Studio .NET IDE 的驱动器上的 Microsoft Visual Studio .NET 目录中。

作为自定义光标的示例，名为`MyCursor.cur`的光标（如图 14-3 所示）具有某些被定义为透明的像素。除黑白像素外的所有像素都是透明的。热区是中间的点。在 Visual Studio .NET 的图像编辑器中查看时，透明像素呈蓝绿色。

**图 14-3.** *一个自定义光标*

要查看光标的效果，请将`MyCursor.cur`文件（可从本书的其余可下载代码中获取，位于 Apress 网站：www.apress.com）放置在应用程序将执行的目录中（即`...\CursorExample\bin\Debug`）。然后按如下方式修改之前使用标准光标的示例：

```
private void Form1_MouseMove(
    object sender, System.Windows.Forms.MouseEventArgs e)
{
    Point p = new Point(e.X, e.Y);
    Rectangle r;

    if (new Rectangle(0, 0, 100, 100).Contains(p))
        this.Cursor = new Cursor("MyCursor.cur");
    else if (new Rectangle(100, 0, 100, 100).Contains(p))
        this.Cursor = Cursors.Hand;
    . . .
    . . .
    . . .
```

运行示例，将鼠标移动到左上角的矩形上，即可看到自定义光标。

你还可以使用“设置热区工具”修改光标的热区，该工具是图像编辑器中工具栏上的一个按钮。

### 鼠标事件期间的命中测试和绘制



当用户将鼠标移动到您的自定义控件上（未按下鼠标按钮）时，您可以更改自定义控件的外观或改变鼠标光标，以提示用户在控件的特定位置可以执行某些操作。

当用户按下或释放鼠标按钮时，您可以使用*命中测试*来确定应采取什么操作。

命中测试是确定特定点是否位于给定矩形、区域或路径中的过程。当用户在自定义控件上移动鼠标时，您需要知道鼠标何时位于特定区域内。

您在本章前面的`CursorsExample`示例中看到了命中测试的示例，其中我们使用了`Rectangle.Contains()`方法：

```
if (new Rectangle(0, 0, 100, 100).Contains(p))
    this.Cursor = Cursors.Cross;
```

当您在区域或路径（而非矩形）中进行命中测试时，可以使用`Region.IsVisible()`或`GraphicsPath.IsVisible()`方法，这些方法分别测试点是否位于给定区域或图形路径内。

**优化图形代码**

在当今计算机速度很快的情况下，有一条经验法则：不应过早优化代码。

许多不必要的丑陋代码以优化为名被引入到原本清晰的代码中。

这种倾向是可以理解的，因为过去我们中的许多人曾身处缓慢的计算环境，如果不主动优化，应用程序将无法使用。现在，我们主要致力于创建尽可能清晰且易于维护的代码。在实现主要功能之后，我们才进行必要的优化。然而，在编写图形代码时，我破例尝试只绘制必要的内容，不多绘制。我这样做的哲学有两个主要原因：

- 一旦涉及图形子系统，性能就不是确定性的。在一台配备高级显卡的计算机上运行很快的操作，在另一台计算机上可能运行缓慢。可用内存在这里也很重要。面向对象技术加剧了这一问题，我们在抽象之上构建抽象，离底层抽象越远，就越容易忘记实际的处理成本。
- 当我们涉及图形子系统时，行为不是确定性的。一张显卡可能完全不介意我们多次填充某个矩形，而另一张显卡则可能导致闪烁。

因此，我在编写图形代码时会进行一些优化。这主要涉及保持状态，并且仅在状态发生变化时才进行绘制。

![Image 186](img/index-388_1.png)

**372**

第 14 章 ■ 鼠标事件和光标

**区域中的命中测试**

下一个示例演示了在描述区域的三种主要数据类型上进行命中测试。此外，它还演示了保持状态并且仅在状态发生变化时才进行绘制。

命中测试示例由一个窗体组成，该窗体上绘制了三个形状。当鼠标移动时，这些形状会改变颜色，如图 14-4 所示。

**图 14-4.** *命中测试*

每当鼠标进入任何形状时，该形状就会被着色——双矩形形状为粉色，梯形为蓝色，下方矩形为绿色。当鼠标移出每个形状时，形状的颜色会恢复为白色。

创建一个新的 Windows 应用程序，并将其命名为`HitTestExample`。修改`using`语句部分，使其如下所示：

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Text;
using System.Windows.Forms;
```

将以下私有成员变量添加到`Form1`类中：

```
private GraphicsPath path1;
private GraphicsPath path2;
private Region reg;
private Rectangle rect;
private bool inPath = false;
private bool inRegion = false;
private bool inRect = false;
```



`path1` 代表梯形，`path2` 代表双矩形。`rect` 将存储下方矩形的坐标。`reg` 将代表双矩形。我们使用 `Region` 对象只是为了说明 `Region` 类的用法，尽管我们需要使用 `GraphicsPath path2` 来构造它。`bool` 变量仅用于指示在最后一次引发 `MouseMove` 事件时，鼠标是否位于各个形状内。

修改构造函数以初始化成员变量：

```csharp
public Form1()
{
    InitializeComponent();
    path1 = new GraphicsPath();
    path1.AddLine(10, 10, 50, 10);
    path1.AddLine(50, 10, 50, 40);
    path1.AddLine(50, 40, 10, 50);
    path1.CloseFigure();
    path2 = new GraphicsPath();
    path2.AddLine(70, 10, 130, 10);
    path2.AddLine(130, 10, 130, 40);
    path2.AddLine(130, 40, 160, 40);
    path2.AddLine(160, 40, 160, 60);
    path2.AddLine(160, 60, 110, 60);
    path2.AddLine(110, 60, 110, 40);
    path2.AddLine(110, 40, 70, 40);
    path2.CloseFigure();
    reg = new Region(path2);
    rect = new Rectangle(10, 70, 80, 40);
}
```

这段代码只是创建了这些形状。正如刚才提到的，你只能从路径构造区域，这就是我们创建并初始化 `path2` 变量，然后从中构造 `region` 变量的原因。

接下来，添加一个 `Paint` 事件处理程序，它将用白色绘制这些形状，如下所示：

```csharp
private void Form1_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, ClientRectangle);
    g.DrawPath(Pens.Black, path1);
    g.DrawPath(Pens.Black, path2);
    g.DrawRectangle(Pens.Black, rect);
}
```

最后，添加一个 `MouseMove` 事件处理程序，如下所示。所有工作都在这个处理程序中完成。

```csharp
private void Form1_MouseMove(
    object sender, System.Windows.Forms.MouseEventArgs e)
{
    Graphics g = this.CreateGraphics();
    try
    {
        if (inPath)
        {
            if (! path1.IsVisible(e.X, e.Y))
            {
                g.FillPath(Brushes.White, path1);
                g.DrawPath(Pens.Black, path1);
                inPath = false;
                return;
            }
        }
        else if (inRegion)
        {
            if (! reg.IsVisible(e.X, e.Y))
            {
                g.FillRegion(Brushes.White, reg);
                g.DrawPath(Pens.Black, path2);
                inRegion = false;
                return;
            }
        }
        else if (inRect)
        {
            if (! rect.Contains(e.X, e.Y))
            {
                g.FillRectangle(Brushes.White, rect);
                g.DrawRectangle(Pens.Black, rect);
                inRect = false;
                return;
            }
        }

        if (! inPath)
        {
            if (path1.IsVisible(e.X, e.Y))
            {
                g.FillPath(Brushes.LightBlue, path1);
                g.DrawPath(Pens.Black, path1);
                inPath = true;
                return;
            }
        }

        if (! inRegion)
        {
            if (reg.IsVisible(e.X, e.Y))
            {
                g.FillRegion(Brushes.Pink, reg);
                g.DrawPath(Pens.Black, path2);
                inRegion = true;
                return;
            }
        }

        if (! inRect)
        {
            if (rect.Contains(e.X, e.Y))
            {
                g.FillRectangle(Brushes.LightGreen, rect);
                g.DrawRectangle(Pens.Black, rect);
                inRect = true;
                return;
            }
        }
    }
    finally
    {
        g.Dispose();
    }
}
```

`MouseMove` 事件处理程序看起来很复杂，因为它只绘制必要的内容；它不会在每次 `MouseMove` 事件时都重绘。它只在状态发生变化时才进行绘制。

请注意，所有代码都包含在一个 `try...finally` 块中。这是为了确保 `Graphics` 对象能被正确释放，因为代码中有多个 `return` 语句。`finally` 块的存在将确保每当计算机在 `try` 块中遇到 `return` 语句时，处理过程会在处理程序退出前转移到 `finally` 块。

我们首先在例程中检查 `inPath` 字段，该字段告诉我们鼠标之前是否在梯形形状内；如果是，则该形状当前会被着色。如果是这种情况，我们检查新的鼠标位置是否在梯形之外。如果是，我们将梯形重新绘制为白色。由于鼠标不能在形状之间跳跃，在这种情况下，它一定位于其他形状的边界之外，因此我们知道无需对其他形状进行任何操作，可以直接返回：

```csharp
if (! inPath)
{
    if (path1.IsVisible(e.X, e.Y))
    {
        g.FillPath(Brushes.LightBlue, path1);
        g.DrawPath(Pens.Black, path1);
        inPath = true;
        return;
    }
}
```




其余代码只是检查鼠标可能所在的所有剩余位置。请注意，我们是如何精心优化这段代码的，因为它位于 `MouseMove` 处理程序中。我们会尽可能早地返回。检查一个点是否在某个区域内是一个数学上复杂的操作，因此你应避免进行不必要的多次检查。

生成并运行应用程序。当你将鼠标移动到矩形、区域和路径上时，它们会被填充上颜色。

### 在鼠标事件期间绘图

命中测试示例还演示了在处理 `MouseMove` 事件期间创建和销毁 `Graphics` 对象的技术。这与 `Paint` 事件处理程序形成对比，在 `Paint` 事件处理程序中，`Graphics` 对象作为 `PaintEventArgs` 参数的一部分传递。请记住，如果你创建了它，则必须在方法结束时将其释放。请注意，我们是在事件处理程序本身中进行绘图，而不是调用 `Invalidate()`。

在这方面，在鼠标事件期间绘图与在 `Paint` 事件期间绘图可能略有不同。大多数情况下，出于性能原因，在鼠标事件期间绘图时，你可能不希望经历 `Invalidate`/`Paint` 周期。你主要希望在鼠标事件处理程序本身中直接绘制到绘图表面。不过，话虽如此，任何实质性的绘制工作都应该纳入 `Invalidate`/`Paint` 周期，否则你可能会失去响应能力。最终，并没有硬性规定，在编写每个应用程序时，你应该了解并评估这两种可能技术的适用性。

### 鼠标事件路由

当没有按下鼠标按钮时，鼠标事件会发送到鼠标所在的窗口。当按下鼠标按钮时，直到释放按钮为止，鼠标会被*捕获*。这意味着，在鼠标释放之前，所有后续的 `MouseMove` 事件都会发送到鼠标按钮按下的那个窗口，即使鼠标光标移出了该窗口。如果鼠标移出窗口，鼠标移动事件的位置将在窗口之外，但它们仍会发送到按钮按下的那个窗口。此外，`MouseUp` 事件也会发送到同一个窗口，这一点非常重要。

通常，自定义控件会记录鼠标在其内部按下的事件。自定义控件期望收到 `MouseUp` 事件，以便它可以更改状态，表明鼠标按钮已不再按下。然而，如果 `MouseUp` 事件发送到了不同的窗口，自定义控件就会误以为鼠标按钮仍然处于按下状态。你偶尔会在商业应用程序中看到这个错误，并且你不希望在自己的应用程序中犯同样的错误。

此规则有一个例外。如果你正在实现一个拖放操作（但不使用 Windows 窗体中的内置拖放功能），该操作可能将内容放到鼠标按钮按下的窗口之外，那么在 `MouseDown` 事件之后，你需要将 `Control` 类的 `Capture` 属性设置为 `false`。这会改变行为，使得 `MouseMove` 事件和 `MouseUp` 事件将发送到鼠标当前所在的任何窗口。如果我们想从一个窗口的列表中拖出一行，并将其放到另一个窗口的列表中，我们希望所有鼠标事件都发送到鼠标当前所在的窗口，而不是鼠标按钮按下的那个窗口。

### 捕获鼠标

为了演示捕获鼠标所涉及的问题以及如何解决这些问题，我们将创建一个模拟按钮外观和行为的小型应用程序。

首先，让我们看一下创建按钮的逻辑：

![图 187](img/index-393_1.png)

- 如果鼠标按钮在按钮矩形之外按下，我们忽略该事件。
- 如果鼠标按钮在按钮内部按下，我们将一个名为 `mouseDownInButton` 的布尔变量设置为 `true`。此外，我们绘制一个按下状态的按钮，并将另一个布尔变量 `buttonDown` 设置为 `true`。
- 如果鼠标在按钮仍处于按下状态时移出按钮，我们将 `buttonDown` 设置为 `false`，并绘制一个弹起状态的按钮。
- 如果鼠标在按钮仍处于按下状态时移回按钮内部，我们将 `buttonDown` 设置为 `true`，并绘制一个按下状态的按钮。
- 如果用户在按钮外部释放鼠标，除了将 `mouseDownInButton` 设置为 `false` 之外，我们不采取任何操作。
- 如果用户在按钮内部释放鼠标，我们生成一个事件。我们将 `mouseDownInButton` 设置为 `false`。我们绘制一个弹起状态的按钮。

如果控件没有收到 `MouseUp` 事件，这个逻辑就指出了问题所在。在这种情况下，`mouseDownInButton` 布尔变量将不会被设置为 `false`，并且控件会错误地认为它仍然需要处理 `MouseMove` 事件。

下一个示例演示了鼠标路由。它显示一个窗体，上面绘制了两个矩形，如图 14-5 所示。

**图 14-5.** *路由鼠标事件示例*

顶部的矩形被设计成类似按钮的行为，当点击它时，会显示一个消息框，表明它已被点击。然而，我们没有使用真正的按钮控件，而是通过绘制矩形并从主窗体类处理所需的鼠标事件来模拟它。

如果你在这个伪按钮上按下鼠标左键，你会看到它凹陷的外观，如图 14-6 所示。（也许它不那么逼真，但对于我们的目的来说已经足够了。）对话框直到释放左键完成“点击”后才会出现。

![图 188](img/index-394_1.png)

**图 14-6.** *按下按钮的示例*

底部的矩形是一个模拟电池。当鼠标移动到它上面时，它会弹出一个对话框，显示“您的电池已充满电”。这个矩形是为了演示鼠标捕获的一个微妙问题：在某些情况下，你的窗体可能会失去鼠标捕获。那么，让我们继续构建这个示例。

创建一个新的 Windows 应用程序，将其命名为 `RoutingMouseEvents`，并按照如下描述修改 `Form1.cs` 模块。

首先，我们需要引用 `GraphicsOutlineModel` 命名空间，因为我们将使用 `GraphicsOM` 库（在第 10 章中讨论过，并随本书其余的可下载代码一起提供）。

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
using GraphicsOutlineModel;
```

回想一下，`GraphicsOM` 类包含用于绘制 3D 矩形的例程，我们将在绘制伪按钮时使用它们。你还需要在项目中添加对 `GraphicsOutlineModel` 程序集的引用。

接下来，我们需要向 `Form1` 类添加一些字段：

```csharp
public partial class Form1 : Form
{
    private Rectangle buttonRect;
    private bool mouseDownInButton;
    private bool buttonDown;
```

这些字段的用途应该是不言自明的。它们存储了伪按钮所在矩形的坐标，以及鼠标左键是否已在伪按钮中按下，以及伪按钮是否处于按下状态。

接下来，我们初始化定义伪按钮的矩形：

```csharp
public Form1()
{
    InitializeComponent();
    buttonRect = new Rectangle(10, 10, 100, 40);
}
```

现在，我们添加一个将绘制伪按钮的例程。请注意，在以下代码中，我们如何检查 `null` 的 `Graphics` 引用，如果是，则实例化一个临时的 `Graphics` 对象。伪按钮实际上是通过使用 `GraphicsOM` 类在彼此内部创建几个矩形来绘制的，以产生凸起或凹陷的效果，具体取决于传递给此方法的 `up` 参数：

```csharp
private void drawButton(Rectangle rect, Graphics g, bool up)
{
```



```csharp
bool disposeGraphics = false;

if (g == null)
{
    g = this.CreateGraphics();
    disposeGraphics = true;
}

GraphicsOM g2 = new GraphicsOM(g);
g2.DrawRectangle(Pens.Black, rect);
Rectangle innerRect = new Rectangle(rect.Location, rect.Size);
innerRect.Inflate(new Size(-1, -1));

if (up)
    g2.Draw3DRectangle(innerRect, ThreeDStyle.Raised, 2);
else
    g2.FillRectangle(Brushes.LightGray, innerRect);

if (disposeGraphics)
    g.Dispose();
```

接下来，添加事件处理程序。首先，为 `Paint` 事件创建一个处理程序，并以常规方式将其连接到该事件。此处理程序仅绘制伪按钮和电池矩形：

```csharp
private void Form1_Paint(object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    drawButton(buttonRect, g, true);
    // 绘制模拟“您的电池已充满电”的矩形
    g.FillRectangle(Brushes.Red, new Rectangle(10, 150, 100, 40));
}
```

`MouseDown` 事件处理程序仅检查鼠标按钮是否已在伪按钮上按下，如果是，则重新绘制按钮的按下状态，并相应地更新 `mouseDownInButton` 和 `buttonDown` 字段：

```csharp
private void Form1_MouseDown(object sender, System.Windows.Forms.MouseEventArgs e)
{
    if (e.Button == MouseButtons.Left && buttonRect.Contains(e.X, e.Y))
    {
        mouseDownInButton = true;
        buttonDown = true;
        drawButton(buttonRect, null, false);
    }
}
```

类似地，`MouseUp` 处理程序检查鼠标按钮之前是否已在伪按钮上按下；在这种情况下，我们知道鼠标点击即将完成，因此需要显示对话框并更新伪按钮的外观：

```csharp
private void Form1_MouseUp(object sender, System.Windows.Forms.MouseEventArgs e)
{
    if (mouseDownInButton && e.Button == MouseButtons.Left)
    {
        drawButton(buttonRect, null, true);
        mouseDownInButton = false;
        if (buttonRect.Contains(e.X, e.Y))
            MessageBox.Show("按钮已被按下");
    }
}
```

`MouseMove` 事件处理程序稍微复杂一些：

```csharp
private void Form1_MouseMove(object sender, System.Windows.Forms.MouseEventArgs e)
{
    if (mouseDownInButton)
    {
        if (buttonRect.Contains(e.X, e.Y))
        {
            if (!buttonDown)
            {
                drawButton(buttonRect, null, false);
                buttonDown = true;
            }
        }
        else
        {
            if (buttonDown)
            {
                drawButton(buttonRect, null, true);
                buttonDown = false;
            }
        }
    }

    if (new Rectangle(10, 150, 100, 40).Contains(new Point(e.X, e.Y)))
        MessageBox.Show("您的电池已充满电。");
}
```

在此处理程序中，我们首先检查是否正处于鼠标点击过程中；换句话说，鼠标按钮在表单上的伪按钮区域内被按下。如果是，那么我们需要根据用户是否已将鼠标移出其区域来正确重绘按钮。最后，我们检查是否位于电池区域，如果是，则显示相应的消息框。

### 处理 `CaptureChanged` 事件

我们刚刚创建的应用程序在绝大多数情况下都能完美运行。我们可以用鼠标左键按下按钮，将鼠标拖出窗口，然后在窗口外释放按钮。由于鼠标已被捕获，`MouseUp` 事件会进入我们的 `Form1_MouseUp` 事件处理程序，该处理程序通过将 `mouseDownInButton` 变量设置为 `false` 来适当地更改状态。

然而，如果另一个窗口被弹出（甚至可能不是由我们的应用程序弹出的），即使鼠标已被捕获，`MouseUp` 事件也会发送到该窗口。如果将鼠标移到表单上的红色矩形上，该示例会弹出一个模态对话框，模拟其他应用程序弹出此类对话框时会发生的情况。要查看此错误的示例，请在伪按钮上按下鼠标左键，并在不释放鼠标按钮的情况下，将鼠标拖到红色矩形上。此时会弹出一个消息框。关闭消息框（例如，使用 `Enter` 键），然后将鼠标拖回伪按钮上方。由于 `MouseUp` 事件发送到了消息框，我们的伪按钮仍然认为它没有收到 `MouseUp` 事件，并表现得好像鼠标仍处于按下状态。

另一个问题可能由用户执行某些操作引起，尽管这些操作相当不寻常。在伪按钮上按下鼠标左键。现在，在继续按住鼠标左键的同时，按下并释放鼠标右键。接下来，将鼠标光标拖出窗口，然后释放鼠标左键。如果现在将鼠标拖回伪按钮上方，您会看到伪按钮认为鼠标左键仍处于按下状态，即使实际上并非如此。

发生的情况是，按下并释放鼠标右键导致鼠标不再被捕获。当您在窗口外释放鼠标左键时，`MouseUp` 事件会发送到鼠标当时所在的任何窗口，而伪按钮没有收到该事件。

有一个解决方案，即监视 `WM_CAPTURECHANGED` 事件，这是一个 Win32 消息。无论鼠标的捕获状态如何变化，Windows 都会在捕获状态改变时引发此消息。但是，我们需要深入 Win32 API 来监视此事件，因为 Windows 窗体没有定义相应的 .NET 事件。

我们需要对 `MouseRoutingEvent` 表单的代码进行以下添加。

首先，在 `Form1` 类内部添加一个委托定义。这将定义当 `WM_CAPTURECHANGED` 消息发生时的事件处理程序。

```csharp
public delegate void CaptureChanged();
```

现在，我们再次在 `Form1` 类内部定义一个内部类，以处理将响应 `WM_CAPTURECHANGED` 消息的低级 Windows 过程：

```csharp
class CaptureChangedWindow : NativeWindow
{
    public CaptureChanged OnCaptureChanged;

    protected override void WndProc(ref Message m)
    {
        if (m.Msg == 533) // WM_CAPTURECHANGED
            OnCaptureChanged();
        base.WndProc(ref m);
    }
}
```

在 Windows API 中，窗口由称为*窗口句柄*的数字表示。通常，这一切都由 `Form` 类在内部处理。但是，如果您想在低级层面工作，Microsoft 提供了 `System.Windows.Forms.NativeWindow` 类。该类没有 `Form` 类那样丰富的窗口功能，但它确实包装了一个本机 Windows 句柄，并提供了一个虚拟方法 `WndProc()`，该方法表示收到消息时调用的 Windows 过程。因此，我们定义 `CaptureChangedWindow` 类派生自 `NativeWindow`，并重写 `NativeWindow.WndProc()` 来为 `WM_CAPTURECHANGED` 消息（其值为 533）提供一个处理程序。我们对这个方法的重写只是调用了 `CaptureChanged` 委托。

接下来，我们声明一个成员字段来保存 `CaptureChangedWindow` 实例：

```csharp
public class Form1 : System.Windows.Forms.Form
{
    public delegate void CaptureChanged();
    CaptureChangedWindow ccw;
```

现在，我们在 `Form1` 中定义一个方法，该方法将在调用 `CaptureChanged` 委托时被调用。这就是当表单检测到捕获更改时我们要做的事情：将 `mouseDownInButton` 设置为 `false`，以表明我们不再处于潜在的鼠标点击事件中。

```csharp
private void CaptureChangedEventHandler()
{
    mouseDownInButton = false;
}
```

最后，我们需要修改 `Form1` 构造函数来创建并初始化这个嵌套类：

```csharp
public Form1()
{
    InitializeComponent();
    buttonRect = new Rectangle(10, 10, 100, 40);
```


```csharp
ccw = new CaptureChangedWindow();
ccw.AssignHandle(Handle);
ccw.OnCaptureChanged += new CaptureChanged(CaptureChangedEventHandler);
```

第 14 章 ■ 鼠标事件与光标

**383**

以下代码行使用与 `Form1` 实例相同的窗口句柄初始化 `ccw`：

`ccw.AssignHandle(Handle);`

这意味着发送给 `Form1` 且通常会导致事件被引发的消息，还将额外传递给 `ccw`，以便在我们的 `WndProc()` 重写中进行处理。

这就是我们需要做的全部工作。现在，无论您是在按住左键的同时按下并释放右键，还是将鼠标光标移过模拟模态对话框打开的矩形区域（同时鼠标处于捕获状态），应用程序都能正确运行。

> **注意** 如果在按住左键的同时按下并释放右键，伪按钮将保持按下状态，无论您将鼠标移到何处，即使您释放两个鼠标按钮也是如此。虽然这种行为不常见，但导致这种情况的场合也很特殊。这是 Windows 窗体控件特有的行为，在 .NET 之前的代码中不会出现。这似乎与 Windows 窗体事件处理的架构有关，并且没有简单的方法可以避免。

记录捕获窗口何时发生变化的技术主要在进行拖拽事件实现时才有意义。在其他情况下，.NET Framework 的默认行为已经足够。

然而，一旦应用程序的用户需要用鼠标拖拽某些内容，您就需要关注窗口的结构。您需要以这样一种方式编写应用程序，即您知道鼠标弹起事件将被路由到哪个窗口。

现在，我们将暂时搁置鼠标事件，转而了解一下 GDI。原因是我们的下一个示例（将演示用鼠标在屏幕上拖拽文本）将需要使用旧版 GDI API 中的几个函数。

### GDI 与 BitBlt

在进入下一个关于鼠标事件处理的主题之前，我需要介绍一下 `BitBlt()` 方法，它来自旧版 GDI API。GDI 是 GDI+ 的前身。它服务于相同的目的，允许您绘制图形和操作位图，但它在更低的层次上工作，并且不识别 .NET。它由大量 C 风格的函数组成，如果您想从 C# 或 Visual Basic .NET 代码中调用它们，则需要使用 `DllImport` 属性和 `PInvoke` 机制。

**384**

第 14 章 ■ 鼠标事件与光标

#### 为何使用 GDI？

在某些情况下使用 GDI 的主要原因是，有些用 GDI 能做的事情，用 GDI+ 却做不到。

首先，GDI+ 是一个非常高级的类库。这使得编写基本绘图代码非常快捷，但它的缺点是，有时如果您想做些不寻常的事情，可能会发现根本无法在 GDI+ 中执行该任务。一个典型的例子（也是我们在接下来的示例中使用 GDI 的真正原因）是，GDI+ 类不允许您将屏幕上的数据复制到内存中的图像。这并非根本上的不可能；只是 GDI+ 类的编写方式不支持从屏幕进行 BitBlt 操作。但如果使用 GDI，您就可以做到。

当您调用 `BitBlt()` 函数时，需要分别为源表面和目标表面提供设备上下文（绘图表面）。相比之下，虽然 `Graphics.DrawImage()` 在内部执行 `BitBlt()`，但目标设备上下文被定义为您正在使用的 `Graphics` 对象所代表的那个。源设备上下文将是 GDI+ 内部专门为表示您正在复制的图像而创建的，因此必然是一个内存设备上下文。这种额外的灵活性有时能让 GDI 占据优势，并为开发者提供新的技术可能。

您可能还会发现，在少数情况下，使用 GDI 可能会带来性能优势，因为在较低层次上工作可以让您更好地控制计算机正在执行的操作。同样，`Graphics.DrawImage()` 就是一个例子。微软并未公开此方法的内部实现，但至少有可能每次调用都会临时创建一个新的设备上下文。而使用 GDI，如果您反复从同一个位图进行绘制，则可以缓存该设备上下文。

另一方面，您在使用 GDI 提升性能时应谨慎。除非您能使用 GDI 进行明确的优化，否则您可能会发现 GDI+ 的实际性能更好。这是因为，作为一个较新的 API，它未来更有可能得到微软更好的支持，事实上，微软已经声称 GDI+ 可以提供比 GDI 更好的性能。此外，GDI+ 还拥有一些 GDI 中没有的新特性（因为在编写 GDI 时，还没有任何硬件支持这些特性的可能性）。

其中一个例子是由路径定义的渐变画刷。总的来说，我的建议是坚持使用 GDI+，除非在特定情况下有明确的理由需要求助于 GDI。

#### 介绍 BitBlt

`BitBlt` 通常读作“BitBlit”，代表*位图块传输*，这是许多图像被复制到屏幕的方式。位图或位图中的矩形区域，借助显卡硬件的支持，从一个绘图表面复制到另一个绘图表面，这意味着该操作发生得非常快。`Graphics.DrawImage()` 方法内部实际发生的就是一次 `BitBlt`。绘图表面可以存在于计算机内存中、屏幕上，或者代表打印机，并且 `BitBlt` 操作同样可以用于在这些类型的表面之间传输数据。显然，绘制到屏幕的过程通常意味着执行一次从计算机内存到屏幕内存的 `BitBlt`。

在 Windows 中，每个绘图表面都由一个称为*设备上下文*的数据结构表示。设备上下文包含所有必要的信息，用于告诉 Windows 如何在该表面上绘图，以及一个指向该表面所有像素数据所在内存的引用。您一直在使用的 `Graphics` 对象，实际上是设备上下文的一个 .NET 包装类。

到目前为止，我们将 `BitBlt` 视为复制矩形区域的简单情况。实际上，使用 `BitBlt()` 方法可以做的远不止将像素从一个位置复制到另一个位置。

第 14 章 ■ 鼠标事件与光标

**385**

此外，还可以根据源像素和目标像素的原始颜色组合，将每个目标像素设置为某个值，这为实现各种有趣的效果提供了可能性。`WinGdi.h` 定义了描述这些效果的常量，如表 14-3 所示。

**表 14-3.** *BitBlt 操作*

| 操作 | 十六进制代码 | 描述 |
|-----------|----------|-------------|
| `SRCCOPY` | `0x00CC0020` | dest = source |
| `SRCPAINT` | `0x00EE0086` | dest = source OR dest |
| `SRCAND` | `0x008800C6` | dest = source AND dest |
| `SRCINVERT` | `0x00660046` | dest = source XOR dest |
| `SRCERASE` | `0x00440328` | dest = source AND (NOT dest) |
| `NOTSRCCOPY` | `0x00330008` | dest = (NOT source) |
| `NOTSRCERASE` | `0x001100A6` | dest = (NOT source) AND (NOT dest) |
| `MERGECOPY` | `0x00C000CA` | dest = (source AND pattern) |
| `MERGEPAINT` | `0x00BB0226` | dest = (NOT source) OR dest |
| `PATCOPY` | `0x00F00021` | dest = pattern |
| `PATPAINT` | `0x00FB0A09` | dest = DPSnoo |
| `PATINVERT` | `0x005A0049` | dest = pattern XOR dest |
| `DSTINVERT` | `0x00550009` | dest = (NOT dest) |
| `BLACKNESS` | `0x00000042` | dest = BLACK |
| `WHITENESS` | `0x00FF0062` | dest = WHITE |


# 排版后的内容

在表 14-3 中，`AND`、`OR`和`NOT`操作是对描述每个像素颜色的 RGB 值执行的位运算。如果你使用 GDI+和`DrawImage()`，这些光栅操作标志不可用；你只能复制像素。在本书的示例中，我们将只使用`SRCCOPY`操作。如前所述，我们降级使用 GDI 的主要原因是能够将数据从屏幕传输到内存。

## 使用`BitBlt()`

使用`BitBlt()`的技术包括以下步骤：

- 声明一个`DllImport`属性，指定包含`BitBlt()`方法实现的 DLL 位置。
- 声明外部`BitBlt()`方法。这包括方法的签名，包括其返回值以及所有参数的类型。
- 获取绘图表面的设备上下文句柄（`Hdc`）。要获取句柄，需要调用绘图表面`Graphics`对象的`GetHdc()`方法。
- 调用`BitBlt()`方法，将`Hdc`作为参数传递。
- 完成`Hdc`的使用后，记得通过调用`Graphics`类的`ReleaseHdc()`方法来释放设备上下文句柄。

**386**

第 14 章 ■ 鼠标事件和光标

请注意，如果你没有现有的`Graphics`对象，可以使用 GDI 函数`CreateDC()`来获取一个。在这种情况下，你需要调用另一个 GDI 函数`ReleaseDC()`来指示你不再需要设备上下文，以释放相关资源。如果不这样做，不仅会导致内存泄漏，理论上还可能导致未来的绘图操作崩溃，因为同时存在的设备上下文数量有限制（尽管具体细节未记录）。只要你在使用完设备上下文后释放它们，就不会有问题。

以下是一个非常简单的使用`BitBlt()`函数的示例。其唯一目的是演示`BitBlt()`方法的使用，然后我们将在下一个鼠标事件处理示例中正确使用它。在此示例中，我们将在窗体中绘制一个小图形，然后使用`BitBlt`将其复制到窗口中的另一个位置。

创建一个新的 Visual C# Windows 应用程序，命名为`BitBltExample`。在`Form1`类中添加一个常量作为`SRCCOPY`光栅标志的助记符：

```csharp
public partial class Form1 : Form
{
    const int SRCCOPY = 0xcc0020;
}
```

将`DllImport`属性和外部`BitBlt()`方法的声明添加到`Form1`类中，如下所示：

```csharp
[System.Runtime.InteropServices.DllImportAttribute("gdi32.dll")]
private static extern int BitBlt(
    IntPtr hdcDest, // handle to destination DC (device context)
    int nXDest,     // x-coord of destination upper-left corner
    int nYDest,     // y-coord of destination upper-left corner
    int nWidth,     // width of destination rectangle
    int nHeight,    // height of destination rectangle
    IntPtr hdcSrc,  // handle to source DC
    int nXSrc,      // x-coordinate of source upper-left corner
    int nYSrc,      // y-coordinate of source upper-left corner
    System.Int32 dwRop // raster operation code
);
```

添加一个`Paint`事件，并按如下方式修改：

```csharp
private void Form1_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, ClientRectangle);
    g.DrawRectangle(Pens.Black, 10, 10, 40, 40);
    IntPtr dc = g.GetHdc();
    BitBlt(dc, 70, 0, 60, 60, dc, 0, 0, SRCCOPY);
    // WinGdi.H contains constants for BitBlt
    // 0xCC0020 is the SRCCOPY raster operation
    g.ReleaseHdc(dc);
}
```

运行示例时，它将如图 14-7 所示。

![Image 189](img/index-403_1.png)

第 14 章 ■ 鼠标事件和光标

**387**

**图 14-7.** *一个使用 BitBlt 复制的矩形*

现在你已经了解了`BitBlt`的工作原理，让我们看看它在鼠标事件期间绘图中的应用。

### 拖动时绘图

当应用程序的用户将某个对象从应用程序的一个部分拖放到另一个部分时，你可能希望显示他们正在拖动的内容。在本节中，我们将开发一个示例，演示实现此功能的一种方法。

此示例将使用上一节介绍的 GDI `BitBlt()`函数。这是必要的，因为我们希望将显示的一部分复制到后备存储（内存中保存的位图）。该技术包括按如下方式使用`BitBlt()`功能：

- 获取显示器的设备上下文。
- 从设备上下文创建一个`Graphics`对象，以便我们可以使用 GDI+直接绘制到显示器。
- 然后使用`BitBlt()`函数将光标下的内容保存到后备存储。
- 将显示区域保存到后备存储后，我们可以直接绘制到显示器，因为我们知道可以使用后备存储来修复它。

此示例使用*alpha*技术进行绘制，使得用户拖动的内容是半透明的。

首先，创建一个新的 Windows 应用程序，命名为`AlphaDragExample`。此示例将使用不安全代码块。这意味着除非你告诉 Visual Studio .NET 允许不安全代码，否则它将无法编译。因此，让我们先看看如何做到这一点。

#### 使用不安全代码编译

*不安全代码*与托管代码不同。托管代码与非托管代码涉及是否在 CLR 运行时下运行的问题，CLR 运行时管理诸如安全性和垃圾回收器等事项。不安全代码是执行指针算术或调用非托管代码等操作的代码。此示例中的不安全代码调用了非托管代码，因此需要将其声明为不安全代码。

你可以通过项目属性窗口修改项目，使其在包含不安全代码时能够编译。在属性窗口左侧的选项卡中选择“生成”，并确保对话框顶部的下拉框显示“所有配置”。然后找到“允许不安全代码”选项并勾选其复选框，如图 14-8 所示。

![Image 190](img/index-404_1.png)

**388**

第 14 章 ■ 鼠标事件和光标

**图 14-8.** *允许不安全代码*

#### 编写拖动时绘图的代码

开始编写`AlphaDragExample`应用程序的代码，添加几个命名空间引用：

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
using System.Drawing.Drawing2D;
using System.Runtime.InteropServices;
```

我们需要`System.Drawing.Drawing2D`，因为我们将使用`LinearGradientBrush`，以及`System.Runtime.InteropServices`来访问`DllImport`属性。

接下来，在`Form1`类内部，添加以下`DllImport`定义：

```csharp
[DllImport("gdi32.dll")]
private static extern bool BitBlt(
    IntPtr hdcDest, // handle to destination DC (device context)
    int nXDest,     // x-coord of destination upper-left corner
    int nYDest,     // y-coord of destination upper-left corner
    int nWidth,     // width of destination rectangle
    int nHeight,    // height of destination rectangle
    IntPtr hdcSrc,  // handle to source DC
    int nXSrc,      // x-coordinate of source upper-left corner
    int nYSrc,      // y-coordinate of source upper-left corner
    System.Int32 dwRop // raster operation code
);

[DllImport("gdi32.dll")]
private static extern IntPtr CreateDC(
    String driverName,
    String deviceName,
    String output,
    IntPtr lpInitData
);

[System.Runtime.InteropServices.DllImportAttribute("gdi32.dll")]
private static extern bool DeleteDC(
    IntPtr dc
);

[System.Runtime.InteropServices.DllImportAttribute("user32.dll")]
private static extern unsafe bool ClientToScreen(
    IntPtr hWnd,   // handle to window
    Point* lpPoint // screen coordinates
);
```

我们还需要在`Form1`类中添加以下字段：

```csharp
const int SRCCOPY = 0xcc0020;
private Point dragMePosition;
private bool mouseDown = false;
private Point mouseDelta;
private Bitmap backingStore;
private Point backingStorePos;
private String dragString;
```



##### 私有字段

`private Graphics backingStoreGraphics;`

`private IntPtr backingStoreDC;`

`private Graphics displayGraphics;`

`private IntPtr displayDC;`

`private Size dragImageSize;`

`private Font dragStringFont;`

这些字段的用途从其名称中即可明确。后备存储（backing store）是存储在后台的位图，包含要拖动的图像，并且有多个字段描述其大小和内容，以及一个在.NET 中由`IntPtr`实例表示的设备上下文句柄。

##### 构造函数中的初始化

在构造函数中初始化其中几个字段：

```csharp
public Form1()
{
    InitializeComponent();
    dragString = "Drag Me!";
    dragMePosition = new Point(100, 100);
    dragStringFont = new Font("Times New Roman", 14, FontStyle.Bold);
}
```

一些初始化操作也在`Load`事件处理程序中进行，您应将其添加到项目中。我们在那里计算要拖动的字符串的大小，而不是在构造函数中，因为我们需要能够访问`Graphics`对象：

```csharp
private void Form1_Load(object sender, System.EventArgs e)
{
    Graphics g = this.CreateGraphics();
    SizeF temp = g.MeasureString(this.dragString, this.dragStringFont);
    dragImageSize = new Size((int)temp.Width, (int)temp.Height);
    g.Dispose();
}
```

##### 辅助方法

接下来，添加几个辅助方法来处理我们将要使用的 GDI 对象：

```csharp
private void getDisplayDC()
{
    displayDC = CreateDC("DISPLAY", null, null, (System.IntPtr)null);
    displayGraphics = Graphics.FromHdc(displayDC);
}

private void disposeDisplayDC()
{
    displayGraphics.Dispose();
    DeleteDC(displayDC);
}

private unsafe Point controlToScreen(int x, int y)
{
    Point p = new Point(x, y);
    Point* pp = &p;
    ClientToScreen(Handle, pp);
    return p;
}
```

从这段代码可以看出，要获取显示设备的设备上下文，然后创建`Graphics`对象，我们执行以下操作：

`displayDC = CreateDC("DISPLAY", null, null, (System.IntPtr)null);`
`displayGraphics = Graphics.FromHdc(displayDC);`

通过调用`DeleteDC()`来移除设备上下文。

我们定义的`controlToScreen()`方法使用了 API 函数`ClientToScreen()`，这是 GDI 将客户端坐标转换为屏幕坐标的方式。该函数需要一个指向`Point`对象的指针，我们需要使用不安全代码来获取这样的指针。

#### Paint 事件处理程序

现在让我们检查`Paint`事件处理程序：

```csharp
private void Form1_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.Bisque, ClientRectangle);
    Font bf = new Font("Times New Roman", 32);
    g.DrawString("Bonjour Le Monde", bf, Brushes.Blue, 10, 10);
    bf.Dispose();
    drawDragImage(
        g, false, dragMePosition.X, dragMePosition.X, dragString);
}
```

此处理程序简单地绘制"Bonjour Le Monde"文本，然后调用另一个方法`drawDragImage()`，该方法在正常位置绘制"Drag Me"文本。`drawDragImage()`如下所示：

```csharp
private void drawDragImage(
    Graphics g, bool alphablend, int x, int y, String s)
{
    Rectangle r = new Rectangle(
        x, y, dragImageSize.Width, dragImageSize.Height);

    // 绘制背景
    if (alphablend)
    {
        Color c1 = Color.FromArgb(0, Color.Red);
        Color c2 = Color.FromArgb(80, Color.Red);
        Rectangle r1 = new Rectangle(r.Left, r.Top, r.Width / 2, r.Height);
        Rectangle r2 = new Rectangle(
            r.Left + r.Width / 2, r.Top, r.Width / 2, r.Height);
        LinearGradientBrush lgb1 = new LinearGradientBrush(r1, c1, c2, 0f);
        LinearGradientBrush lgb2 = new LinearGradientBrush(r2, c2, c1, 0f);
        g.FillRectangle(
            lgb1, new Rectangle(r1.Left + 1, r1.Top, r1.Width + 1, r1.Height));
        g.FillRectangle(lgb2, r2);
        lgb1.Dispose();
        lgb2.Dispose();
    }
    else
        g.FillRectangle(Brushes.Red, r);

    // 绘制文本
    Color c;
    if (alphablend)
        c = Color.FromArgb(80, Color.Black);
    else
        c = Color.Black;

    Brush blackBrush = new SolidBrush(c);
    g.DrawString(s, this.dragStringFont, blackBrush, r);
    blackBrush.Dispose();
}
```



此方法更为复杂，因为它不仅要在正常位置绘制图像，还要在 `alphablend` 参数设置为 `true` 时以半透明方式绘制。如果 `alphablend` 为 `true`，我们会使用具有不同不透明度颜色的线性渐变画刷构建一个背景矩形；否则，我们仅构建一个纯红色画刷来绘制文本。

无论哪种方式，此方法基本上都会构建所需的各类画刷并绘制文本。

请注意，`Color.FromArgb()` 在传入一个整数和一个 `Color` 时，会生成一个颜色，其颜色本身由 `Color` 参数决定，而不透明度则由该整数决定。

值为 `0` 时生成完全透明的图像；`255` 则为完全不透明。中间值会绘制图像，但背景会在一定程度上透出。因此，以下代码将在局部变量 `c2` 中存储一个半透明的红色：`Color c2 = Color.FromArgb(80, Color.Red);`

现在让我们来看三个鼠标事件处理程序。我们需要为 `MouseDown`、`MouseMove` 和 `MouseUp` 事件编写处理程序。我们将从 `MouseDown` 的代码开始：

```
private void Form1_MouseDown(
object sender, System.Windows.Forms.MouseEventArgs e)
{
    Rectangle dragMeRectangle = new Rectangle(
        dragMePosition, new Size(dragImageSize.Width, dragImageSize.Height));
    if (dragMeRectangle.Contains(new Point(e.X, e.Y)))
    {
        mouseDown = true;
        mouseDelta = new Point(
            e.X - dragMePosition.X, e.Y - dragMePosition.Y);
        Point screenPoint = controlToScreen(e.X, e.Y);
        screenPoint.X -= mouseDelta.X;
        screenPoint.Y -= mouseDelta.Y;
        getDisplayDC();
        backingStore =
            new Bitmap(dragImageSize.Width, dragImageSize.Height);
        backingStoreGraphics = Graphics.FromImage(backingStore);
        backingStoreDC = backingStoreGraphics.GetHdc();
        BitBlt(backingStoreDC, 0, 0, backingStore.Width,
            backingStore.Height, displayDC, screenPoint.X,
            screenPoint.Y, SRCCOPY);
        backingStorePos = new Point(screenPoint.X, screenPoint.Y);
        drawDragImage(
            displayGraphics, true, screenPoint.X, screenPoint.Y, dragString);
    }
}
```

实际上，除非用户在可拖动的文本内按下了鼠标按钮，否则我们无需执行任何操作，因此这是我们进行的第一个检查。如果是这种情况，我们会记录当前正在拖动的状态，以及一个名为 `mouseDelta` 的字段——这是鼠标光标相对于可拖动区域左上角的起始位置。

我们需要这个值来计算鼠标移动的距离，从而确定在拖动过程中应在何处绘制拖动的图像。此方法剩余的大部分代码用于将拖动矩形内的屏幕内容保存到内存位图中——即所谓的后备存储。请注意，我们需要使用 `BitBlt()` 来完成此操作，尽管在其余代码中我们可以继续使用 GDI+。

现在让我们检查 `MouseMove` 事件处理程序：

```
private void Form1_MouseMove(
object sender, System.Windows.Forms.MouseEventArgs e)
{
    if (mouseDown)
    {
        Point screenPoint = controlToScreen(e.X, e.Y);
        screenPoint.X -= mouseDelta.X;
        screenPoint.Y -= mouseDelta.Y;
        BitBlt(displayDC, backingStorePos.X, backingStorePos.Y,
            backingStore.Width, backingStore.Height, backingStoreDC, 0, 0, SRCCOPY);
        BitBlt(backingStoreDC, 0, 0, backingStore.Width,
            backingStore.Height, displayDC, screenPoint.X,
            screenPoint.Y, SRCCOPY);
        backingStorePos = new Point(screenPoint.X, screenPoint.Y);
        drawDragImage(
            displayGraphics, true, screenPoint.X, screenPoint.Y, dragString);
    }
}
```

除非 `mouseDown` 字段指示我们正处于拖动操作过程中，否则此处理程序无需执行任何操作。如果正在拖动，则需要更新屏幕。这两个 `BitBlt()` 操作用于恢复鼠标移动前半透明图像所在的屏幕区域，然后再次备份屏幕。接着我们调用 `drawDragImage()` 来实际在新位置绘制拖动的图像。

我们需要考虑的最后一个方法是结束拖动操作的 `MouseUp` 事件处理程序：

```
private void Form1_MouseUp(
```



```csharp
object sender, System.Windows.Forms.MouseEventArgs e)
{
    if (mouseDown)
    {
        mouseDown = false;
        BitBlt(displayDC, backingStorePos.X, backingStorePos.Y,
            backingStore.Width, backingStore.Height, backingStoreDC, 0, 0, SRCCOPY);
        disposeDisplayDC();
        backingStoreGraphics.ReleaseHdc(backingStoreDC);
        backingStoreGraphics.Dispose();
        backingStore.Dispose();
        backingStore = null;
    }
}
```

该处理程序仅使用 `BitBlt()` 将拖动的图像从屏幕上移除。然后，它会释放我们在 `MouseDown` 事件中为拖拽操作创建的临时 `Graphics` 对象及相关 `Hdc`（硬件设备上下文）。

此示例仅展示了该技术的基本原理。更通用的版本将采用数据驱动方式，能够拖拽多种对象等。然而，更通用的技术在本质上并无不同。

使用此技术，您可以为应用程序赋予精致的外观，并为用户提供更丰富的反馈。

#### 提升绘图性能

如果运行示例应用程序，您会发现它运行良好，但在拖拽控件时可能会出现一些闪烁。在处理移动图形图像时，某些闪烁难以完全避免。以下是提升绘图性能的一些建议：

- 从绘图例程中移除不必要的工作。在 `AlphaDragExample` 中，这方面仍有优化空间。例如，`drawDragImage()` 方法每次被调用时都会重新计算渐变画刷。更高效的做法是只计算一次这些画刷并进行缓存。
- 示例中的 `drawDragString()` 方法使用 `Graphics.DrawString()` 绘制文本。通常，绘制文本的速度非常慢。如果需要多次绘制同一文本，可考虑先将其绘制到内存位图中，然后在需要绘制文本时直接 `BitBlt` 该位图。
- 如果使用 GDI+，请仔细检查代码，寻找可以利用 GDI 更低层级控制来更高效组织代码的场景。
- 考虑使用后备缓冲区。.NET 窗体可以自动使用后备缓冲区。有关更多详细信息，请查阅 MSDN 文档中的 `ControlStyles.DoubleBuffer` 枚举。

### 拖拽滚动

有时，当用户在控件中选择内容并将鼠标拖出控件时，您希望实现滚动行为。这就是在文字处理器中选中文本并将鼠标拖到编辑窗口下方时所看到的行为——窗口中的文本会随着选择的继续而开始滚动。在网页浏览器、图像编辑器以及许多其他类型的应用程序中也能看到这种行为。我将此操作称为*拖拽滚动*（这不是标准的 Windows 术语）。

与拖拽滚动相关的一个常见错误，通常出现在实现某种垂直或水平滚动的自定义控件中。其最原始的表现形式是：在拖拽并选择文本时出现错误。当用户将鼠标拖出自定义控件的客户区时，控件应开始滚动并继续选择文本。然而，在某些控件或应用程序中，当鼠标移出客户区时，客户区会滚动，然后停止。当用户再次移动鼠标时，客户区再次滚动，直到用户停止移动鼠标。为了实现连续滚动，用户需要在按住鼠标按钮的同时，在客户区下方或上方“抖动”鼠标。我将此称为“抖动鼠标”错误。

#### 理解“抖动鼠标”错误

要理解“抖动鼠标”错误发生的原因，我们需要分析用于在选择时实现滚动的算法。该算法包含以下几点：

- 初始时，当用户在控件客户区内拖拽时，控件中的文本被选中。
- 当用户拖拽到控件下方或上方时，`MouseMove` 事件处理程序会滚动控件，然后选中相应的文本。
- 滚动量最好根据鼠标在自定义控件客户区上方或下方的距离来计算。
- 如果实现不当，控件会在每次 `MouseMove` 事件时滚动。这就是错误的根源。

解决方案是：在捕获鼠标后，启动一个定时器，以固定间隔生成鼠标事件。然后，您可以在每次 `MouseMove` 事件时进行滚动，即使不在自定义控件下方抖动鼠标，滚动也会持续进行。然而，这可能导致该错误的变体。如果您同时根据来自鼠标的 `MouseMove` 事件*和*定时器生成的 `MouseMove` 事件触发滚动，就会出现我称之为“抖动鼠标加速滚动”的错误。换句话说，抖动鼠标会使滚动速度加快，这与用户的预期相悖。解决方案是：在自动滚动时，仅根据定时器生成的 `MouseMove` 事件进行滚动。但是，您不能完全忽略鼠标生成的 `MouseMove` 事件。您需要记录鼠标的位置，并在生成基于定时器的 `MouseMove` 事件时使用该位置。

为了演示“抖动鼠标”错误，我们将通过一个示例来讲解。该示例包含一个自定义控件，类似于 `ListBox` 控件，允许您用鼠标选择行，如图 14-9 所示。

![图 191](img/index-412_1.png)

**图 14-9.** *滚动并选择列表*

虽然控件的内容看起来有点像 `ListBox`，但它并非 `ListBox`。该效果完全由自定义绘图代码实现。

该控件允许您用鼠标选择行。在此过程中，您可以拖拽到自定义控件的上方或下方，控件将滚动并继续选择行。滚动时，鼠标拖拽到上方或下方的距离越远，自定义控件滚动得越快。在下一节中，您将了解如何修复此错误。

此自定义控件是上一章中介绍的无缝滚动自定义控件的一个变体，因此请创建一个新的 Windows 控件库项目，并将其命名为 `ScrollAndSelectList`。将 C# 类重命名为 `ScrollAndSelectList.cs`，并同样更改其 `(Name)` 属性。我们需要修改此示例中使用的命名空间，位于代码文件顶部。此控件还将使用 `GraphicsOM` 程序集，因此请添加一个命名空间引用和对该项目的引用：

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Drawing;
using System.Data;
using System.Text;
using System.Windows.Forms;
using System.Threading;
using GraphicsOutlineModel;
```

在这种情况下，我们可以让控件保持派生自 `UserControl`。使用工具箱向其中添加一个 `VScrollBar`，将其命名为 `vScrollBar`，并将其 `Dock` 属性设置为 `Right`。

现在向类中添加以下字段：

```csharp
private Point originOfImage = new Point(0, 0);
private Size virSpaceSize = new Size(100, 1000);
private Bitmap bitmap;
private int startingSelectedRow = -1;
private int endingSelectedRow = -1;
private int lineSpacing;
private int nbrRows;
private bool mouseDown = false;
private int draggingStartedRow;
private int old_startingSelectedRow = -1;
private int old_endingSelectedRow = -1;
```

同时，在 `Form1` 类的构造函数中添加一行代码：

```csharp
public ScrollAndSelectList()
{
    InitializeComponent();
    this.SetStyle(ControlStyles.Opaque, true);
}
```

将控件样式设置为 `Opaque` 可防止在绘制控件时重绘背景。这对于防止在拖拽鼠标选择行时出现闪烁非常重要。



现在我们来做一些清理工作。该控件将通过绘制一个与虚拟空间大小相同的大型位图来运作；也就是说，这个位图要足够大，能够显示伪列表框中的所有行。我们将采用的技术是，使用 `Graphics.DrawImage()` 在屏幕上仅显示该位图的适当部分。这个空间的大小可通过 `VirtualSpaceSize` 属性访问：

```csharp
public Size VirtualSpaceSize
{
    get
    {
        return virSpaceSize;
    }
    set
    {
        // 调整大小，确保行数为整数。
        lineSpacing = (int)Font.Height;
        virSpaceSize = value;
        nbrRows = virSpaceSize.Height / lineSpacing;
        virSpaceSize.Height = nbrRows * lineSpacing + 1;
        bitmap = new Bitmap(
            this.virSpaceSize.Width, this.virSpaceSize.Height);
        drawIntoImage();
        Invalidate();
        adjustScrollBars();
    }
}
```

如你所见，设置此属性会分配一个新的位图，随后调用几个我们即将编写的方法。`drawIntoImage()` 方法实际将列表框绘制到位图中。然后，我们调用 `Invalidate()` 来触发一个 `Paint` 事件，从而将位图绘制到屏幕上。最后，`adjustScrollBars()` 根据虚拟空间的大小来设置滚动条。

我们还需要确保位图资源被清理，因此修改了 `Dispose()` 调用：

```csharp
protected override void Dispose(bool disposing)
{
    bitmap.Dispose();
    if (disposing && (components != null))
    {
        components.Dispose();
    }
    base.Dispose(disposing);
}
```

`Dispose` 方法位于 `ScrollAndSelectList.Designer.cs` 文件中。通常情况下，你无法看到这个文件。但是，如果你点击工具栏中的**显示所有文件**按钮，就可以在**解决方案资源管理器**中展开一个节点并看到该文件。

接下来，我们定义一个属性来获取实际的绘图区域；即控件中未被滚动条占用的区域：

```csharp
private Rectangle ScrollingImageRectangle
{
    get
    {
        return new Rectangle(0, 0, this.vScrollBar.Left,
            this.Height);
    }
}
```

`adjustScrollBars()` 方法根据我们当前查看的控件位置，为滚动条提供正确显示所需的数据：

```csharp
private void adjustScrollBars()
{
    vScrollBar.Minimum = 0;
    vScrollBar.Maximum = this.virSpaceSize.Height - 2;
    vScrollBar.LargeChange = ScrollingImageRectangle.Height - 1;
    vScrollBar.SmallChange = lineSpacing;
    vScrollBar.Value = originOfImage.Y;
}
```

`drawIntoImage()` 方法实际绘制我们将要显示的位图。它简单地遍历各行，在每一行中写出一些文本，并绘制分隔行的线条：

```csharp
private void drawIntoImage()
{
    int y;
    Graphics g = Graphics.FromImage(bitmap);
    g.FillRectangle(Brushes.White, new Rectangle(
        0, 0, bitmap.Width, bitmap.Height));
    GraphicsOM g2 = new GraphicsOM(g);

    for (int i = 0; i < nbrRows; ++i)
    {
        y = i * lineSpacing;
        g2.DrawLine(Pens.Black, 0, y, virSpaceSize.Width, y);
        Rectangle r = new Rectangle(
            0, y, virSpaceSize.Width, lineSpacing - 1);
        if (i >= startingSelectedRow && i <= endingSelectedRow)
            g2.FillRectangle(Brushes.LightBlue, new Rectangle(
                r.Left, r.Top + 1, r.Width, r.Height));
        g.DrawString("line: " + i, Font, Brushes.Black, r);
    }

    y = lineSpacing * nbrRows;
    g2.DrawLine(Pens.Black, 0, y, virSpaceSize.Width, y);
    g.Dispose();
}
```

现在让我们考虑 `Paint` 事件处理程序。它会在必要时创建后备位图，然后通过辅助方法 `drawImage()` 进行绘制。我们将一起讨论这两个方法：

```csharp
private void ScrollAndSelectList_Paint(
    object sender, System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    if (bitmap != null)
    {
        lineSpacing = (int)Font.Height;
        nbrRows = virSpaceSize.Height / lineSpacing;
        drawIntoImage();
        drawImage(g, this.originOfImage.X, this.originOfImage.Y);
    }
    else
    {
        lineSpacing = (int)Font.Height;
        nbrRows = virSpaceSize.Height / lineSpacing;
        bitmap = new Bitmap(virSpaceSize.Width,
            virSpaceSize.Height);
        drawIntoImage();
        adjustScrollBars();
    }
}

private void drawImage(Graphics g, int x, int y)
{
    if (bitmap != null)
    {
        g.SetClip(ScrollingImageRectangle);
    }
}
```



```csharp
Rectangle drawRect = new Rectangle(new Point(x, y),
    ScrollingImageRectangle.Size);
g.DrawImage(bitmap, ScrollingImageRectangle,
    drawRect, GraphicsUnit.Pixel);
}
```

## 第 14 章：鼠标事件与光标

还有一个辅助方法 `getRowFromHitTest()`，用于检查鼠标位置并确定当前所在的行。由于该方法将由我们编写的鼠标事件处理程序调用，因此它从 `MouseEventArgs` 参数中获取鼠标位置：

```csharp
private int getRowFromHitTest(System.Windows.Forms.MouseEventArgs e)
{
    Point newPoint = new Point(e.X, e.Y + originOfImage.Y);
    int row = newPoint.Y / lineSpacing;
    return row;
}
```

现在我们来处理与滚动选择相关的代码部分。首先是 `MouseDown` 的事件处理程序。这段代码仅检查鼠标按下时所在的行，设置一些变量以指示当前正在进行拖拽选择操作，并重绘当前选中的行：

```csharp
private void ScrollAndSelectList_MouseDown(object sender, System.Windows.Forms.MouseEventArgs e)
{
    int row = getRowFromHitTest(e);
    this.startingSelectedRow = row;
    this.endingSelectedRow = row;
    draggingStartedRow = row;
    drawIntoImage();
    this.Invalidate();
    mouseDown = true;
}
```

拖拽选择的下一阶段是用户移动鼠标。以下是 `MouseMove` 事件的事件处理程序：

```csharp
private void ScrollAndSelectList_MouseMove(object sender, System.Windows.Forms.MouseEventArgs e)
{
    processMouseMove(e);
}
```

如您所见，`MouseMove` 的处理逻辑被放到了一个单独的方法 `processMouseMove()` 中。目前这个额外的方法调用看起来有些多余，但稍后当我们修复鼠标抖动 bug 时，它就会派上用场——届时我们需要在 `ScrollAndSelectList_MouseMove()` 中添加更多代码。`processMouseMove()` 方法如下所示：

```csharp
private void processMouseMove(System.Windows.Forms.MouseEventArgs e)
{
    if (mouseDown)
    {
        if (e.Y >= ScrollingImageRectangle.Size.Height)
        {
            int delta = e.Y - ScrollingImageRectangle.Size.Height;
            delta = (delta / lineSpacing + 1) * lineSpacing;
            Point oldOrigin = originOfImage;
            originOfImage = new Point(
                originOfImage.X, Math.Min(
                    bitmap.Height - ScrollingImageRectangle.Size.Height,
                    oldOrigin.Y + delta));
            slide(oldOrigin, originOfImage);
        }
        if (e.Y < 0)
        {
            int delta = -e.Y;
            delta = (delta / lineSpacing + 1) * lineSpacing;
            Point oldOrigin = originOfImage;
            originOfImage = new Point(
                originOfImage.X, Math.Max(0, oldOrigin.Y - delta));
            slide(oldOrigin, originOfImage);
        }
        adjustScrollBars();
        int row = getRowFromHitTest(e);
        if (row < draggingStartedRow)
        {
            this.startingSelectedRow = row;
            this.endingSelectedRow = draggingStartedRow;
        }
        else
        {
            this.startingSelectedRow = draggingStartedRow;
            this.endingSelectedRow = row;
        }
        if (old_startingSelectedRow !=
            startingSelectedRow || old_endingSelectedRow != endingSelectedRow)
        {
            drawIntoImage();
            this.Invalidate();
        }
        old_startingSelectedRow = startingSelectedRow;
        old_endingSelectedRow = endingSelectedRow;
    }
}
```

该方法的第一部分是此示例的关键。如果鼠标移动到控件的客户区域上方或下方，我们通过检查 `e.Y` 值来发现这一情况。在这种情况下，我们使用 `slide()` 方法（稍后将介绍）将滚动条滑动适当的量。

然后，`MouseMove` 事件处理程序的大部分代码用于修改记录的选中行集合（由 `startingSelectedRow` 和 `endingSelectedRow` 字段指示），并重新绘制以确保所有这些行都显示为选中状态。请注意，`old_startingSelectedRow` 和 `old_endingSelectedRow` 字段也用于临时存储选中的行范围，以便在下一次 `MouseMove` 事件发生时进行比较，从而检测鼠标移动带来的任何变化。

现在来看选择过程的最后一部分——用户释放鼠标按钮的时刻。在这里，我们只需设置一些字段，以指示拖拽选择操作已结束：

```csharp
private void ScrollAndSelectList_MouseUp(object sender,
```



```csharp
System.Windows.Forms.MouseEventArgs e)
{
    mouseDown = false;
    old_startingSelectedRow = -1;
    old_endingSelectedRow = -1;
}
```

在继续研究 `MouseUp` 事件处理程序之前，我们先来看看 `slide()` 方法，该方法旨在让控件缓慢滚动。由于重点是缓慢滚动，我们使用 `Thread.Sleep()` 方法在过程结束时等待十毫秒，以减慢滚动速度：

```csharp
private void slide(Point oldP, Point newP)
{
    Graphics g = this.CreateGraphics();
    if (oldP.Y != newP.Y)
    {
        // 垂直滑动。
        bool goingUp = newP.Y - oldP.Y > 0;
        int delta = (newP.Y - oldP.Y) / 12;
        if (goingUp && delta < 1)
            delta = 1;
        if (!goingUp && delta > -1)
            delta = -1;
        int i = oldP.Y;
        while (true)
        {
            if (i == newP.Y)
                break;
            i += delta;
            if (goingUp && i > newP.Y)
            {
                i = newP.Y;
                continue;
            }
            if (!goingUp && i < newP.Y)
            {
                i = newP.Y;
                continue;
            }
            drawImage(g, oldP.X, i);
            if (i != newP.Y)
                Thread.Sleep(10);
        }
    }
}
```

最后，我们还需要一个事件处理程序，用于处理用户直接使用垂直滚动条滚动的情况。该方法仅检查滚动条的新位置，并相应地调整列表框中正在查看的部分：

```csharp
private void vScrollBar_Scroll(
    object sender, System.Windows.Forms.ScrollEventArgs e)
{
    switch (e.Type)
    {
        case ScrollEventType.SmallIncrement:
            goto case ScrollEventType.LargeDecrement;
        case ScrollEventType.LargeIncrement:
            goto case ScrollEventType.LargeDecrement;
        case ScrollEventType.SmallDecrement:
            goto case ScrollEventType.LargeDecrement;
        case ScrollEventType.LargeDecrement:
            Point oldOrigin = originOfImage;
            originOfImage = new Point(originOfImage.X, e.NewValue);
            slide(oldOrigin, originOfImage);
            break;
        default:
            originOfImage = new Point(originOfImage.X, e.NewValue);
            this.Invalidate();
            break;
    }
}
```

至此，控件部分就完成了。我们现在需要一个测试窗体来承载并测试它，因此向当前项目添加一个 Windows 应用程序，并将其命名为 `TestScrollAndSelectList`。将其设置为启动项目，在测试应用程序中添加对自定义控件的引用，并在其窗体上放置一个 `ScrollAndSelectList` 自定义控件。将控件的字体设置为更大的字号，例如 14 磅的 Times New Roman。此外，如果将 `Dock` 属性设置为 `Fill`，应用程序的外观会更好。

运行程序，选择一行，然后将鼠标拖到控件下方。你会注意到，只要晃动鼠标，控件就会滚动。现在，我们来修改自定义控件，消除这个 Bug。

#### 消除“晃动鼠标”Bug

为了消除这个 Bug，在 `ScrollAndSelectList` 自定义控件中添加以下私有成员变量：

```csharp
private bool autoDrag = false;
private Point lastMousePoint;
private System.Windows.Forms.Timer timer;
```

如你所见，我们有一个计时器来测量用户将鼠标保持在客户区域外的时间，一个 `bool` 变量来指示是否处于自动拖动模式（换句话说，用户通过将鼠标保持在客户区域外来选择），以及一个 `Point` 字段来存储这种情况下鼠标的最后位置。

接下来，修改 `MouseMove` 事件处理程序，使其能够检测用户是否已将鼠标移出客户区域；在这种情况下，需要启动自动拖动（如果用户已将鼠标移回客户区域，则停止自动拖动）：

```csharp
private void ScrollAndSelectList_MouseMove(
    object sender, System.Windows.Forms.MouseEventArgs e)
{
    if (mouseDown)
    {
        if (e.Y >= ScrollingImageRectangle.Size.Height || e.Y < 0)
        {
            lastMousePoint = new Point(e.X, e.Y);
            if (!autoDrag)
                startAutoDrag();
        }
        else
        {
            if (autoDrag)
                stopAutoDrag();
            processMouseMove(e);
        }
    }
    else
        processMouseMove(e);
}
```

请注意，只有当控件未处于自动拖动状态时，`MouseMove` 事件处理程序才会将其事件传递给 `processMouseMove` 方法。

以下是处理启动和停止计时器的 `startAutoDrag()` 和 `stopAutoDrag()` 方法：

```csharp
private void startAutoDrag()
{
    autoDrag = true;
    timer = new System.Windows.Forms.Timer();
    timer.Interval = 100;
    timer.Tick += new EventHandler(tickEventHandler);
    timer.Start();
}
```



`private void stopAutoDrag()`

**第 14 章 ■ 鼠标事件与光标**

**405**

`{`

`autoDrag = false;`

`if (timer != null)`

`{`

`timer.Stop();`

`timer.Dispose();`

`timer = null;`

`}`

`}`

以下是定时器中 `Tick` 事件的处理程序，它通过调用 `processMouseMove()` 方法模拟鼠标移动，从而向选择区域添加更多行：

`private void tickEventHandler(Object o, EventArgs e)`

`{`

`MouseEventArgs mea = new MouseEventArgs(MouseButtons.Left, 1, lastMousePoint.X, lastMousePoint.Y, 0);`

`processMouseMove(mea);`

`}`

我们还必须修改 `MouseUp` 事件处理程序，添加对 `stopAutoDrag()` 方法的调用：

`private void ScrollAndSelectList_MouseUp(object sender, System.Windows.Forms.MouseEventArgs e)`

`{`

`mouseDown = false;`

`old_startingSelectedRow = -1;`

`old_endingSelectedRow = -1;`

`stopAutoDrag();`

`}`

现在，重新编译并生成应用程序。该应用程序不再出现“晃动鼠标”的 bug。

**总结**

在本章中，我们探讨了与处理鼠标事件相关的一些更高级的问题。我们研究了如何使用鼠标光标为用户提供更高级别的反馈。你可以使用系统自带的光标，也可以创建自定义光标。

你了解到，借助 `Rectangle` 结构以及 `Region` 和 `GraphicsPath` 类中的功能，命中测试变得非常容易。

你还看到了在 `Paint` 事件期间绘制与在鼠标事件期间绘制之间的区别。你可以在鼠标事件期间获取窗体的 `Graphics` 对象，并直接进行绘制，而无需等待 `Paint` 事件。

**406**

第 14 章 ■ 鼠标事件与光标

接下来，本章介绍了如何使用 Alpha 技术直接绘制到显示器，从而创建被拖动对象的半透明图像。我们还探讨了应采取的预防措施，以避免出现控件误认为鼠标按钮已按下而实际并未按下的情况。

最后，你了解了如何编写一个应用程序，允许用户通过将鼠标保持在客户区域之外来选中显示区域的某些部分，其方式类似于许多文本编辑器中的选择功能。

## 附录 A

使用命名空间

构成 GDI+ 功能集的类包含在 .NET Framework 提供的六个*命名空间*中。当你编写控件或测试使用这些命名空间（或 .NET Framework 其他任何命名空间）中类的示例时，需要在控件的代码中明确声明你打算使用这些命名空间。如果不这样做，在尝试编译项目时，你将收到类似这样的错误消息：类型或命名空间名称 `'Drawing'` 在类或命名空间 `'System'` 中不存在（是否缺少程序集引用？）让我们通过一个快速示例来演示问题及其解决方案。创建一个名为 `TestNamespaces` 的新 Windows 应用程序。向窗体添加一个 `Paint` 事件处理程序，然后按如下方式修改它：

`private void Form1_Paint(object sender, System.Windows.Forms.PaintEventArgs e)`

`{`

`Graphics g = e.Graphics;`

`GraphicsPath gp = new GraphicsPath();`

`gp.AddLine(10, 10, 50, 10);`

`gp.AddLine(50, 10, 50, 50);`

`g.DrawPath(Pens.Black, gp);`

`}`

现在尝试编译该应用程序。编译应该会失败，并且你应该会在任务列表窗口中看到四个错误，如图 A-1 所示。

**407**

![Image 192](img/index-424_1.png)

![Image 193](img/index-424_2.png)

**408**

附录 A ■ 使用命名空间

**图 A-1.** *与缺少命名空间信息相关的错误消息*

实际上，这四个错误都指向同一个问题：你正在尝试使用 `GraphicsPath` 类的实例，该类属于一个名为 `System.Drawing.Drawing2D` 的 .NET Framework 命名空间。然而，应用程序无法使用该命名空间中的任何内容，因为你没有明确声明它应使用该命名空间的内容。

你可以在控件代码的顶部附近找到列出已包含命名空间的代码：

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
```



```csharp
using System.Data;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
```

这些代码行每行都是一个 `using` 指令，每行指定了应用程序要使用的不同命名空间。如你所见，这里列出了七个命名空间，但其中并不包含 `System.Drawing.Drawing2D`。因此，要解决这个问题，你只需添加另一个 `using` 指令，如下所示：

```csharp
using System.Drawing.Drawing2D;
```

添加完这条 `using` 语句后，请尝试重新编译代码。这次代码应该能够成功编译。运行时，你应该会看到一个包含几条线条的简单图像，如图 A-2 所示。

**图 A-2.** *绘制 `GraphicsPath` 对象的结果*

![Image 194](img/index-425_1.png)

附录 A ■ 使用命名空间

**409**

■**注意** 在本书的示例中，会用到以下六个命名空间：`System.Drawing`、`System.Drawing.Drawing2D`、`System.Drawing.Imaging`、`System.Drawing.Printing`、`System.Drawing.Text` 和 `System.Drawing.Design`。相关说明会指出所涉及的命名空间，以便你在应用程序中插入正确的 `using` 指令。你可以在 MSDN 在线文档中找到每个命名空间内容的相关信息。可以尝试以 `http://msdn.microsoft.com/library/en-us/cpref/html/cpref_start.asp` 作为起点。

你可能会问，`System.Drawing.Drawing2D` 命名空间从何而来？所有命名空间是否都以相同的方式可用？答案是肯定的，只要你让它们可用。

如前所述，`System.Drawing.Drawing2D` 命名空间包含在一个名为 `System.Drawing.dll` 的程序集中。该命名空间之所以可用，是因为应用程序包含对该程序集的*引用*。要查看这一点，请查看 IDE 窗口中的解决方案资源管理器。在 `References` 节点下，你会看到许多引用，其中一个是 `System.Drawing`。如果你查看此引用的属性（通过选中 `System.Drawing` 并按 `F4` 打开属性窗口），你会看到这是对文件 `System.Drawing.dll` 的引用，如图 A-3 所示。正是这个引用，让你可以通过代码中的简单 `using` 指令来使用 `System.Drawing.Drawing2D` 命名空间。

**图 A-3.** *`System.Drawing` 命名空间的属性*

![Image 195](img/index-426_1.png)

**410**

附录 A ■ 使用命名空间

事实上，Visual Studio .NET IDE 在创建 Windows 应用程序时，默认会包含对 `System.Drawing.dll` 库文件的引用（因为它预期应用程序会涉及一些绘图活动）。如果你创建的是控制台应用程序，则会发现它不包含对 `System.Drawing.dll` 的引用。

添加对类型库的引用很简单。为此，请在解决方案资源管理器中，右键单击 `References` 节点，然后选择 `Add Reference`。这将打开“添加引用”对话框，如图 A-4 所示。在此对话框中，导航到你需要的 DLL 或程序集，然后选中它。

**图 A-4.** *“添加引用”对话框*

一旦将所需的引用添加到项目中，你就可以使用该 DLL 中的任何命名空间了。

![Image 196](img/index-427_1.png)

## 附录 B：在 Windows 应用程序中使用控制台

**你**可能会发现，即使在 Windows 应用程序中，能够将输出写入控制台窗口也很方便。例如，在调试应用程序时，使用控制台特别有用。

你可以将信息输出到消息框或其他 GUI，但有时这确实不是一个可行的选择。使用消息框来输出这类信息尤其繁琐且具有侵入性。此外，当你追踪与事件顺序相关的 bug 时，使用另一个消息框或 GUI 会影响事件顺序。实际上，调试器本身也可能改变事件顺序。在这些情况下，将输出发送到控制台窗口是一个非常实用的替代方案，也是我在本书示例中使用的方法。

要将文本输出写入控制台窗口，请使用 `Console` 类。`Console` 类是 `System` 命名空间的一部分，因此你需要做的第一件事是检查应用程序中是否引用了 `System.dll` 库，如图 B-1 所示。

**图 B-1.** *验证是否引用了 `System.dll` 库* **411**

![Image 197](img/index-428_1.png)

**412**

附录 B ■ 在 Windows 应用程序中使用控制台

然后确保你的代码包含此命名空间的 `using` 指令：`using System;`

有了 `System` 引用和 `using` 指令后，在 Windows 应用程序中使用 `Console` 类就很简单了。

■**注意** .NET Framework 附带的 `Debug` 和 `Trace` 类比 `Console` 类拥有更多的功能。然而，为了尽可能简化代码的这一方面，我将向你展示如何使用 `Console` 类将文本输出写入控制台窗口。

要了解其工作原理，请创建一个新的 Windows 应用程序。为窗体添加一个 `Load` 事件处理程序，并修改它，使其向控制台写入一些文本，如下所示：

```csharp
private void Form1_Load(object sender, System.EventArgs e)
{
    Console.WriteLine("This text is written to the console " +
    "when the form is loaded...");
}
```

要查看控制台窗口，你需要将项目的输出类型更改为“控制台应用程序”。你可以通过“项目属性”对话框来完成此操作。右键单击解决方案资源管理器中的项目节点，然后从上下文菜单中选择 `Properties`，如图 B-2 所示。

**图 B-2.** *设置项目属性*

![Image 198](img/index-429_1.png)

![Image 199](img/index-429_2.png)

附录 B ■ 在 Windows 应用程序中使用控制台

**413**

在出现的对话框中，将 `Output type` 选项更改为 `Console Application`，如图 B-3 所示。这将允许你打印到控制台窗口，但不会阻止你创建窗口和对话框。

**图 B-3.** *将输出类型更改为控制台应用程序*

当你运行应用程序时，你会看到一个命令提示符窗口（除了图形窗口和控件之外）。你使用 `Console` 类写入的所有内容都会显示在该窗口中，如图 B-4 所示。

**图 B-4.** *输出到控制台*

就是这样。如你所见，这是一个简单的技术。

## 附录 C：对实现 IDisposable 的类使用 Dispose 方法

**.NET Framework** 中的某些类会使用 Windows 资源。在 Windows 编程的语境中，术语*资源*指的是一种用于特定类型操作的特殊内存。在 Windows 编程的早期，这种特殊内存非常有限。

一旦你的计算机资源耗尽，就会开始发生奇怪的事情——Windows 操作系统会开始运行得非常缓慢，窗口也无法正确绘制。

在那个时代，任何应用程序都有责任在完成资源使用后尽快释放它们。随着 Windows 9*x* 操作系统（包括 Windows Millennium Edition）的引入，微软开发者增加了应用程序可用的资源内存量，但并未使其变得无限。Windows 2000（根据其文档）对资源没有明确的限制；然而，我曾见过当打开的应用程序过多时，Windows 2000 会出现异常行为，有时通过关闭一些应用程序可以恢复正确的行为。

在 .NET Framework 中，许多类实现了 `IDisposable` 接口，该接口包含 `Dispose()` 方法。当你使用这些类的实例时，强烈建议在完成对该类的使用后立即调用其 `Dispose()` 方法，因为此时对象会释放其 Windows 资源。



`Dispose()`方法会在任何此类对象的析构函数中被调用，但这并不意味着不需要显式调用`Dispose()`。其原因与托管语言中析构的发生方式有关。在非托管 C++ 中，当对象被删除时，析构函数会立即被调用。然而，在 C# 和其他托管语言中，由*垃圾回收器*负责调用析构函数，并且你无法确定垃圾回收器何时运行。特别是，如果你的机器拥有大量内存（如今许多机器都是如此），垃圾回收器可能*非常*不频繁地运行。这在 Windows 2000 和 XP 系统上不是大问题，但如果你的应用程序运行在 Windows 9*x* 上，它很可能在计算机内存耗尽之前就已经耗尽了资源。*内存*耗尽会触发垃圾回收器运行，但*资源*耗尽则不会。

---

**附录 C：在实现 IDisposable 的类中使用 Dispose 方法**

.NET Framework 运行在 Windows 9*x* 操作系统上，因此如果你计划在该系列操作系统上分发你的应用程序，那么当你使用完一个实现了`IDisposable`接口的对象时，调用`Dispose()`方法就非常重要。当然，如果你不针对这些操作系统，这可能不那么重要，但即使在 Windows 2000 和 XP 上，用完资源后及时释放仍然是一个良好的编程实践。

假设你创建了以下包含在`Paint`事件处理程序中的 GDI+ 代码：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Pen p = new Pen(Color.Aquamarine, 5);
    g.DrawLine(p, 10, 10, 50, 50);
    p.Dispose();
}
```

这段代码使用了一个`Graphics`对象和一个`Pen`对象。问题在于，`Graphics`类*和*`Pen`类都实现了`IDisposable`接口（你可以通过查看文档来确认这一点），但这段代码*只*对`Pen`对象调用了`Dispose()`方法。

事实上，这是有意为之且正确的。原因是`Graphics`对象是由 .NET Framework 在发送`Paint`事件*之前*创建的；它是传递给事件处理程序的`PaintEventArgs`对象的一个属性。因此，你并没有在事件处理程序内部创建`Graphics`对象本身，所以你不应该释放它。相比之下，`Pen`对象是你自己创建的，因此在使用完毕后释放它是正确的。

> **注意** 规则是：如果你的方法创建了它，那么你的方法就应该释放它。

如果你在代码中使用了 C# 的`using`块，并在`using`块内创建对象，情况会略有不同。你仍然负责释放你创建的对象，但不需要显式调用`Dispose()`方法，因为 C# 会在`using`块结束时（当对象超出作用域时）自动执行。以下代码演示了这一点：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    using (Pen p = new Pen(Color.Aquamarine, 5))
    {
        g.DrawLine(p, 10, 10, 50, 50);
    }
}
```

根据 .NET 文档，上述代码与以下代码完全等价：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Pen p = new Pen(Color.Aquamarine, 5);
    try {
        g.DrawLine(p, 10, 10, 50, 50);
    }
    finally {
        if (p != null)
            ((IDisposable)p).Dispose();
    }
}
```

你可以在`using`块中创建多个对象，用逗号分隔；但是，它们必须是同一类型：

```csharp
using (Pen p = new Pen(Color.Aquamarine, 5),
    p2 = new Pen(Color.Red))
```



# 排版后的内容

**注意** 如果你不熟悉 C# 语言结构，应注意该语言中 `using` 关键字的两种不同用途。第一种是 `using` 块的形式（用于界定作用域，如此处所示）。第二种是 `using` 指令（允许你使用命名空间中的类型，而无需每次使用时都拼写出完整的命名空间名称）。

`using` 块唯一可能引起抱怨的是它会增加一层缩进，但其好处有三点：

- 你知道对象不会在其使用时机之前被释放。
- 即使引发异常，你也可以确保资源被释放。
- `using` 块通过确保引用不为 `null`，避免了资源被重复释放的可能性。

在阅读本书的过程中，你会注意到许多示例都释放了对象或使用了 `using` 构造。

---

## 索引

### 符号与数字

`Anchor` 属性

`+` 运算符

- 创建模态对话框属性编辑器
- `Point` 结构，34
- `Size` 结构，35
- 使用自定义属性编辑器，306

`–` 运算符

- 动画
- `Point` 结构，34
- 显示动画图像，134–136
- `Size` 结构，35

抗锯齿，30

3D 效果

- `GraphicsOM` 类的优势，243
- 创建 `GraphicsOM` 类，243–247

抗锯齿线条，37

- 绘制 3D 线条和矩形
- `ClearType` 抗锯齿，94, 96
- 在像素级别裁剪，173
- 控制文本质量，94–97
- `SystemColors` 类的属性，244
- 描述，3
- 浮点坐标，32
- `ThreeDStyle` 枚举，245
- `GraphicsOM` 类，241, 242

### A

绝对坐标

- `GraphicsPath` 类，145–146

`Add Reference` 对话框，410

- 带字母的图示，96
- 不带字母的图示，95

`AddBezier` 方法，`GraphicsPath` 类，141

- 级别，97

`AddLine` 方法，`GraphicsPath` 类，59, 147

- GDI+ 坐标系的问题，32

`AddXyz` 方法，`GraphicsPath` 类，147

- `SmoothingMode` 属性，`Graphics` 类，38

`adjustScrollBars` 方法

- 摘要描述，38
- 鼠标抖动 bug，398

仿射变换，187

- 平铺与，55

锯齿，30

- 关闭，32

对齐

- `AntiAlias` 值
- 使用度量进行对齐，90–93
- 文本渲染提示，93
- 设置文本对齐，78–79

`AntiAliasGridFit` 值

- `Alignment` 属性，`Pen` 类，42, 43
- 文本渲染提示，93

`AllowSelection` 属性，`PrintDialog` 类，216

圆弧

- `AllowSomePages` 属性，`PrintDialog` 类，216
- `DrawArc` 方法，23

`Argb` 像素格式类型，109

- 多页打印，216

`ArrowAnchor` 线条端点，46

`AllPaintingInWmPaint` 值

箭头

- `ControlStyles` 枚举，126
- 绘制，`Pen` 类，46

alpha 分量

上伸部分

- `Color` 结构，16–18
- 字体度量组件，87
- 控制不透明度/透明度，16

上升高度

- 使用度量进行对齐，91
- 处理图像中的 alpha，126–129

字体度量组件，86

alpha 缩放矩阵

- `ASP.NET`
- 创建半透明图像，133

Web 应用程序开发，2

`Alpha` 值，`PixelFormat` 属性，110

`alphabet.gif` 文件，50

`Assert` 方法，`Debug` 类

- `AlphaDragExample` 应用程序
- 多页打印，217
- 编码拖拽时绘图，388–394

`autoDrag`

- 鼠标抖动 bug，404

---

**419**

**420**

■索引

`AutoScaleMode` 属性

显示图像

- `NumberTextBoxA` 控件，318
- 更改位图分辨率，114–115

`AutoScroll` 属性，`Panel` 控件

- 在绘图表面上显示内存图像，103
- 添加滚动条，348

GDI+ 支持的文件格式，104

- 在视口中绘图，351

`BMP`，105

`AutoScrollMinSize` 属性，`Panel` 控件

- `EXIF`，105
- 添加滚动条，348

`GIF`，105

- 在视口中绘图，351

`JPEG`，105

`AutoScrollPosition` 属性，`Panel` 控件

- `PNG`，105
- 在视口中绘图，350

`TIFF`，105

- 定位滚动条，349

获取图像缩略图，121–122

### B

处理，102

`BackColor` 属性，`Panel` 控件

- 加载到内存，103
- 在视口中绘图，351

操作图像，117–122

`BeginPrint` 事件，`PrintDocument` 类

- 基于光栅的显示，102
- 打印/预览文档，206

反射图像，119

贝塞尔曲线

- 旋转图像，120
- `DrawBezier` 方法，23

`BitBlt`（位块传输），384–385



# 图像倾斜处理，118–119

`BitBlt` 方法，385–387

#### 每像素位数

拖拽时绘制，387–394

像素格式命名，109

`GDI` API，383，384

`BLACKNESS` 操作，`BitBlt`，385

#### `Bitmap` 类

##### 混合

*另请参阅* 位图；`Image` 类

处理图像中的 Alpha 通道，127

检查图像尺寸/分辨率，111

##### `BMP` 文件格式

构造函数，123

将 `BMP` 转换为 `JPEG`，136–137

创建 `Bitmap` 对象，123–125

`GDI+` 支持的位图文件格式，105

##### 绘制到 `Bitmap` 的优势

边界矩形

对象，125

`Graphics` 类，25

对象的作用域，124

`Bounds` 属性，`PageSettings` 类

`GDI+` 图像类，102

打印机度量，224

### 获取和设置像素，129–131

`bpp`（每像素位数）

`Height` 属性，111

像素格式命名，109

`HorizontalResolution` 属性，111

##### 亮度

基于内存的图像，103

`GetBrightness` 方法，16

`RotateFlip` 方法，120

使用 `HSB` 指定颜色，16

`SetResolution` 方法，114

##### `Browsable` 特性

`VerticalResolution` 属性，111

防止属性显示，304

`Width` 属性，111

## `Brush` 类，`GDI+`

图像处理总结，138

继承自该类的类，49

位图字体，66

从画笔创建钢笔，62

`GDI+` 中的位图支持，3

使用画笔显示文本，84–85

##### 位图

使用 `Brush` 对象填充，49–62

*另请参阅* `Bitmap` 类；图像

##### 画笔

克隆图像，120–121

阴影画笔，49，61

颜色深度，105

线性渐变画笔，49，56–58

压缩格式，106

伽马校正，58

创建并绘制到图像中，

由矩形描述的渐变，57

123–134

由两点描述的渐变，56

创建新位图，123–125

多色渐变，57

绘制到 `Bitmap` 对象的优势

路径渐变画笔，49，58–60

对象，125

使用钢笔和画笔的性能，63

创建 `Bitmap` 对象，103

预定义画笔，61

作用域，124

纯色画笔，49

裁剪图像，117–118

纹理画笔，49–55

---

**索引**

**421**

#### `Button` 控件

`ClientSize` 属性，19

创建复合自定义控件，

`Clip` 属性，`Graphics` 类，164

294–297

`ClipBounds` 属性，`Graphics` 类，164

焦点提示，270

##### 裁剪

`GraphicsOM` 类的优势，243

---

**C**

像素级别的裁剪，173

`CancelEventArgs`，292

裁剪技巧，180

`CancelEventHandler` 委托，301

`Graphics` 类，24

`CanConvertFrom` 方法，`TypeConverter` 类

变换与裁剪

创建 `NumberRangeConverter` 类，

失效，200，201

创建 `TypeConverter` 派生类，312

使用 `GraphicsOM` 类，239

##### 裁剪区域

`CanConvertTo` 方法，`TypeConverter` 类

使用裁剪区域进行裁剪，158–164

创建 `NumberRangeConverter` 类，

强制重绘整个窗口，172–173

方法，`ExcludeClip`，164

创建 `TypeConverter` 派生类，312

`IntersectClip`，164

`CaptureChanged` 事件，381–383

`ResetClip`，164

捕获鼠标，376–381

`SetClip`，164

笛卡尔坐标

`TranslateClip`，164

寻址像素，11

修改，180

##### 强制转换运算符

属性

将 `Point` 对象转换为 `Size` 对象，34

`Clip`，164

将 `Size` 对象转换为 `Point` 对象，35

`IsClipEmpty`，164

`Category` 特性

`IsVisibleClipEmpty`，164

对属性和事件进行分类，307

`VisibleClipBounds`，164

`NumberTextBoxA` 控件，317

使用裁剪区域进行选择性重绘，164–173

`Ceiling` 方法，`Point` 结构体，35

设置裁剪区域，158–163

`Center` 值，`Alignment` 属性，42

不规则形状的裁剪区域，

`CenterColor` 属性，`PathGradientBrush` 类，60

160–161

`ChangeUICues` 事件

`SetClip` 方法重载，162–163

绘制可聚焦控件，277

将文本作为裁剪区域，161–162

`Clamp` 值，`WrapMode` 属性，53

模板类比，158

`Clear` 方法，`Graphics` 类，23

存储窗口状态，180

##### 类

测试可见性，164

不可变类，316

用途，158

`ClearMarkers` 方法，`GraphicsPath` 类，

`ClipRectangle` 属性，`PaintEventArgs` 类

更改控件状态需要失效，180

`ClearType` 抗锯齿，94

`ClipRectangle` 的尺寸，167

硬件问题，97

强制重绘整个窗口，172–173

性能，97

最小化绘制工作量，170–172

`ClearTypeGridFit` 值

`ClipRectangle` 的形状，167

文本渲染提示，93

总结，181

`Click` 事件

`Clone` 方法，`GraphicsPath` 类，148

向控件添加自定义事件，286

`Clone` 方法，`Image` 类，120

鼠标事件，366



## 索引

`Clone`方法，`Region`类，153

响应用户事件，279

克隆图像，120–121

`Click`事件处理程序

`CloseAllFigures`方法，`GraphicsPath`类，

更改控件状态需要

失效，179

开放和闭合图形，143

客户端应用程序开发

闭合图形

Windows Forms，2

`GraphicsPath`类，142–145

`ClientRectangle`属性

`CloseFigure`方法，`GraphicsPath`类，58，

绘图表面，19

缩放图像以适合`ClientRectangle`，114

开放和闭合图形，142

**422**

■索引

CLS（公共语言规范）

封装，251

构建自定义控件，255

`IComponent`接口，251

编解码器

IDE 兼容性，252

`ImageCodecInfo`类，106

实现非过程化构造

共线性，187

在组件设计中，300–301

`Color`类/对象

继承，251

`FocusColor`属性，274

接口，251

处理图像中的 Alpha 通道，126–129

内省，251

`Color`结构

许可，252

Alpha 分量，16–18

.NET Framework 组件，251

绘图表面，15

OOP 与，250

HSB 模型，16

打包，252

预定义画笔，48

持久性，252

RGB 值，15

可插拔性，252

静态方法，16

安全性，253

颜色支持，绘图表面，14

状态，252

8/16/24 位颜色，15

复合自定义控件

抖动，15

构建，294–297

不支持 24 位的绘图表面，15

测试，297–298

真彩色系统，14

复合属性，304

颜色变换，131–134

展开，305

色轮，16

创建模态对话框属性编辑器，

`ColorMatrix`类

复合变换，192–195

创建半透明图像，132

`CompositingMode`属性，`Graphics`类，

颜色

`PageSettings`类，230

`GetNearestColor`方法，15

`Pen`类，39

预定义颜色，16

压缩格式，位图，106

使用 HSB 模型指定，16

`Console`类

使用 RGB 值指定，15

事件排序，9

`CombineMode`枚举，163

将输出写入控制台窗口，

`Complement`操作，`Region`类，153

411–413

组件

组成控件，254

*另请参阅* 控件；自定义控件

`Contains`方法

组件技术，250

`Rectangle`结构，36

自定义控件比较，253，260

`ContainsFocus`属性，`Control`类，276

描述，250

`ContentsInRange`属性，`NumberTextBox`

设计组件，298–301

控件

分布式计算，253

从`TextBox`创建自定义控件，288

分发，252

`NumberTextBoxA`控件，317

`Control`类

`Control`属性，`ControlDesigner`类，341

选择替代滚动技术，

`Control`属性，`SystemColors`类，244

`ContainsFocus`属性，276

`ControlDark`属性，`SystemColors`类，

`GotFocus`事件，277

`IsMnemonic`方法，279

`ControlDarkDark`属性，`SystemColors`

`LostFocus`事件，277

类，244

鼠标事件，365–366

■索引

**423**

`ControlDesigner`类

`CreateDC`函数，GDI

`Control`属性，341

拖动时绘制，389，390

`OnMakeSquare`方法，337

使用`BitBlt`方法，386

`OnPaintAdornments`方法，341

`CreateGraphics`方法，`Graphics`类，22

`OnSetCursor`方法，341

`CreateInstance`方法，`TypeConverter`类，

`Verbs`属性，337

`WndProc`方法，341，343，344

裁剪图像，117–118

`ControlLight`属性，`SystemColors`类，244

使用裁剪区域进行裁剪，158–164，

`ControlLightLight`属性，`SystemColors`

类，244

累积变换，189–191

控件

`Current`属性，`Cursor`类

*另请参阅* 组件；自定义控件

更改为`WaitCursor`，369

.NET 控件基础，250–254

`currentPage`变量

设计事件，301

多页打印，215

处理滚动，控件不支持，

`Cursor`类，367–369

光标

`ControlStyles`枚举

鼠标光标，366–370

成员定义，126

曲线

`controlToScreen`方法，GDI

连接的线条和曲线系列，140



## 索引

### A

`拖拽时绘图`, 391

`DrawCurve` 方法, 23

### C

`转换`

`FillClosedCurve` 方法, 24

*参见* `变换`

`自定义控件`, 6–8

`ConvertFrom` 方法, `TypeConverter` 类,

*另请参阅* `控件`; `组件`

`向控件添加自定义事件`, 283–286

`ConvertTo` 方法, `TypeConverter` 类, 313,

`向控件添加属性`, 260–265

`GraphicsOM 类的优势`, 243

`坐标系`, 25–37, 185–186

`优点`, 6

`抗锯齿`, 30

`从头构建`, 253

`反走样`, 30

`使用默认属性值构建`,

`坐标转换`, 185

265–270

`坐标数据类型`, 33–36

`对属性和事件进行分类`,

`坐标网格系统示意图`, 26

307–308

`坐标系原点`, 37

`裁剪技巧`, 180

`设备坐标系`, 185

`组件比较`, 253, 260

`绘制线条`, 26

`复合控件`, 254

`绘制矩形`, 27

`构建`, 294–298

`填充矩形`, 28

`测试`, 297–298

`浮点坐标`, 32, 36

`组成控件`, 254

`介绍`, 11

`坐标系`, 234

`局限性`, 32

`使用属性创建`, 261–264

`窗口原点`, 37

`创建下拉属性编辑器`,

`大纲模型坐标系`, 234

328–335

`页面坐标系`, 185

`从 TextBox 控件创建`, 287–292

`Point 结构`, 34

`创建模态对话框属性编辑器`,

`点与像素的比较`, 27

321–328

`问题`, 233

`调试设计时代码`, 319–321

`GDI+ 坐标系的问题`,

`从现有控件派生`, 287–294

234–236

`Windows 窗体控件`, 253

`Rectangle 结构`, 36

`描述`, 253

`Size 结构`, 35

`设计时模式`, 8

`摘要描述`, 38

`设计`, 298–301

`度量单位`, 33

`分发`, 2

`世界坐标系`, 185

`拖拽滚动`, 395–405

`编写自定义控件`, 234

`在鼠标事件期间绘图`, 376

`绝对坐标`

`使用 GDI+ 在自定义控件中绘图`,

`GraphicsPath 类`, 145–146

**424**

■索引

`拖拽时绘图`, 387–394

`自定义设计器`

`在设计视图中编辑控件`, 306

`创建 SimpleBlankControl`, 336–338

`在属性窗口中编辑属性`,

`创建 SimpleLineControl`, 338–344

304–306

`使用实现的功能`, 335

`增强设计时支持`, 303–307

`实现`, 335–344

`焦点提示`, 270–271

`自定义鼠标光标`, 370

`可获得焦点的控件`

`CustomControlDefaultPropValues 项目`,

`构建`, 270–282

`启用助记键`, 278–279

`CustomControlWithProperties 项目`, 261

`实现`, 271–272

`绘制可获得焦点的控件`, 274–278

### D

`响应用户事件`, 279–280

`虚线`

`测试`, 280–282

*参见* `线条`

`生成事件`, 282–287

`DashPattern 属性`, `Pen` 类

`分组`, 7

`自定义虚线`, 44, 45

`命中测试`, 371, 372–375

`更宽的虚线`, 45

`实现自定义设计器`, 335–344

`DashStyle 属性`, `Pen` 类, 39, 43–46

`提高绘图性能`, 394

`自定义虚线`, 44

`改进属性窗口中的编辑`,

`预定义样式`, 44

308–319

`更宽的虚线`, 45

`创建 NumberTextBoxA 控件`,

`数据类型`, GDI+ 坐标数据类型, 33–36

316–319

`DataButtons 库`

`创建 TypeConverter 派生类`,

`创建复合自定义控件`,

312–316

294–297

`定义 NumberRange 结构`, 310–311

`DataGrid 控件`

`继承`, 7

`从现有控件派生`, 287

`使窗口失效以强制重绘`,

`Debug 类`

174–180

`Assert 方法`, 217

`鼠标光标`, 366–370

`调试`

`鼠标事件路由`, 376–383

`设计时代码`, 319–321

`.NET Framework 创建`, 2

`事件顺序`, 9

`.NET 类型`, 6

`将输出写入控制台窗口`, 411

`运行时模式`, 8

`声明式编程`, 250

`可滚动控件`, 构建, 347–350

`Decoder 类`

`SimpleBlankControl`, 336–338

`编码器和解码器`, 106

`SimpleLineControl`, 338–344

`装饰器模式`, 242

`状态管理`

`DefaultPageSettings 属性`,

`更改控件状态`, 177

`PrintDocument` 类

`使窗口失效以强制重绘`,

`访问打印指标`, 225

`更改指标`, 230

`测试控件`

`打印类的使用方式`, 207

`派生控件`, 292–294

`打印示例`, 212

`使用自定义事件`, 286–287

`DefaultValue` 属性

`使用属性`, 264–265

`加粗属性值`, 304

`使用默认属性值`, 268–269

`委托`, 282–283

`变换`, 201



## 索引

### A

`调用 GetThumbnailImage 方法`, 122

`用户控件`, 254

`实例化`, 282

`Visual Studio .NET` 对它的支持, 7–8

`多播委托`, 282

`Web 窗体`, 6

`验证委托不为 null`, 285

`Windows 窗体控件`, 6, 7

`DeleteDC 函数`, GDI

`构建`, 254–259

`拖动时绘制`, 389, 390

`CLS 合规性`, 255

`下降部分`

`创建简单控件`, 255–257

`字体度量组件`, 87

`自定义工具箱`, 258–259

`下降`

`所需步骤`, 254

`字体度量组件`, 86

`测试简单控件`, 257–258

`使用度量进行对齐`, 91

### B

`Design 命名空间`, 5

`文档`

`设计模式`

`事件处理`, 206

`装饰器模式`, 242

`打印/打印预览`, 205

`设计时代码`

`DontCare 值`, `PixelFormat 属性`, 111

`调试`, 319–321

`每英寸点数 (DPI)`

`设计时环境`

`绘图表面的分辨率`, 13

`Visual Studio .NET`, 2

`双缓冲`, 125–126

`设计时特性`

`启用`, 126

`构建自定义控件`, 255

`图像处理总结`, 138

`设计时模式`

`DoubleBuffer 值`

`自定义控件`, 8

`ControlStyles 枚举`, 126

`设计时支持`

`DoubleClick 事件`, 366

`对属性进行分类`, 305

`DpiX`/`DpiY 属性`, `Graphics 类`

`在设计视图中编辑控件`, 306

`检查图像大小/分辨率`, 111

`编辑属性`, 304–306

`打印机度量`, 224

`增强设计时支持`, 303–307

`拖动事件`

`展开复合属性`, 305

`使窗口失效以强制重绘`,

`使用自定义属性编辑器`, 306

`DesignerVerb 对象`, 337

`拖动滚动`, 395–405

`DesignNumberTextBox 项目`, 309

`晃动鼠标的 bug`, 395–405

`目标矩形`

`拖动`

`裁剪图像`, 118

`拖动时绘制`, 387–394

`DrawImage 方法`, 113

`提高绘制性能`, 394

`设备坐标系`

`Draw 方法`, `Graphics 类`

`坐标系`, GDI+, 185

`DrawArc`, 23

`变换与裁剪`

`DrawBezier`, 23

`失效`, 200

`DrawCurve`, 23

`度量单位`, 186

`DrawEllipse`, 23

`对话框`

`DrawIcon`, 23

`创建模态对话框属性编辑器`,

`DrawImage 方法`, 23

321–328

`BitBlt 操作`, 384

`DiamondAnchor 线帽`, 46

`目标矩形`, 113

`数字图像`

`重载方法`, 113

`用于操作的像素控制`, 131

`图像的倾斜/反射/旋转`, 118

`DirectX`, 5

`平滑滚动`, 358

`显示分辨率`

`源矩形`, 113

`绘制与设备无关的图形`, 98

`图像处理总结`, 138

`显示度量单位`, 33

`DrawLine`, 24, 26

`DisplayCount 属性`, 261

`DrawPath`, 24

`DisplayText 属性`, 261

`DrawPie`, 24

`Dispose 方法`, `IDisposable 接口`, 9,

`DrawPolygon`, 24

415–417

`DrawRectangle`, 24, 27

`处置规则`, 416

`DrawString`, 24, 75

`使用块等效代码`, 416

`Draw 方法`, `GraphicsOM 类`, 237

`分布式计算`

`Draw3DLine`, 245

`组件`, 252, 253

`Draw3DRectangle`, 245, 246

`抖动`, 15

`DrawLine`, 239

`DllImport 属性`

`DrawRectangle`, 239

`拖动时绘制`, 388

`drawButton 方法`

`使用 BitBlt 方法`, 385, 386

`绘制可获得焦点的控件`, 274, 277

`DLL`

`drawDragImage 方法`

`构建自定义控件`, 254

`拖动时绘制`, 391

`Dock 属性`, `Panel 控件`, 354

`绘制图像`

`Document 属性`, `PrintPreviewDialog`

`Image 对象`, 21

`类`, 206

`Drawing 命名空间`

`文档度量单位`, 33

*参见* `System.Drawing 命名空间`

### C

`绘制操作`

`Windows 窗体`, 18–20, 21

*另请参阅* `变换`

`ClientRectangle 属性`, 19

`使用 GraphicsOM 类`, 239–240

`ClientSize 属性`, 19

`绘制轮廓`

`颜色深度`, 20

`GDI+ 的优势`, 4

`分辨率`, 20

`绘图表面`

`处理图像中的 Alpha 通道`, 126

`绘制到位图对象的优势`,

`drawIntoImage 方法`

`晃动鼠标的 bug`, 398

`锯齿`, 30

`下拉框`

`抗锯齿`, 30

`创建下拉属性编辑器`,

`将变换应用于`, 183

328–335

`特性`, 13–15

`DropDownControl 方法`

`颜色深度`, 14–15

`IWindowsFormsEditorService 接口`,

`颜色支持`, 14

`抖动`, 15

`DSTINVERT 操作`, `BitBlt`, 385

`打印机分辨率`, 14

`动态图像生成`

`分辨率`, 13–14

`绘制到位图对象的优势`,

`屏幕分辨率`, 14

`大小`, 13

`在像素级别进行裁剪`, 173–174

### D

`Color 结构`, 15

`Editor 属性`

`控制打印机绘图表面`,

`创建模态对话框属性编辑器`,

226–230



## 索引

### A
`coordinate system`（坐标系），11

### E
`EditValue` 方法，`UITypeEditor` 类

### G
`GDI+`，25
- 创建下拉属性编辑器，332
- 使用裁剪区域进行裁剪，158–164
- 绘制图像，21
- 创建模态对话框属性编辑器，325，327
- 绘制线条，26
- 绘制到...上，23–24
- 椭圆
- 绘制矩形，27
- `DrawEllipse` 方法，23
- 填充矩形，28
- `FillEllipse` 方法，24
- 浮点坐标，32
- `em height`（em 高度），87
- `GDI+`，3
- 字体度量，87
- `Graphics` 类，22–25
- 获取字体的 em 大小，89
- 为窗体创建对象，22–23
- 封装
- 为打印机/图像创建对象，23
- 组件，251
- 图像，22
- `Encoder` 类
- 与 GDI 代码的互操作性，25
- 编码器和解码器，106
- 与旧版应用程序的互操作性，137
- `EncoderParameter` 类，137
- `EndCap` 属性，`Pen` 类，39
- 使窗口失效并强制重绘，174–180
- 箭头和线帽，46
- `EndPrint` 事件，`PrintDocument` 类
- 失效解释，176–177
- 打印/预览文档，206
- 铅笔类比，158
- `equality (= =)` 运算符
- 点与像素的比较，27
- `Point` 结构，34
- 打印预览窗口，20，22
- `Rectangle` 结构，36
- 打印机，21
- `Size` 结构，35
- 打印，20
- `ErrorProvider` 类
- 光栅与矢量显示，11–13
- 从 `TextBox` 创建控件，288
- 使用裁剪区域进行选择性重绘，164–173
- `SetError` 方法，293
- 摘要描述，38
- 错误
- 与命名空间相关的错误消息，408
- 类型摘要，21，22
- 事件处理程序
- 构建自定义控件，254
- 捕获鼠标，379
- GDI+ 图形的目标环境，33，98
- 实现可聚焦控件，271
- `■索引`，427
- 实现，2
- 创建可聚焦控件，272–280
- 打印文档，206
- 启用助记键，278–279
- `event` 关键字，283
- 键盘事件，280
- 绘制可聚焦控件，274–278
- `event ordering`（事件顺序），9
- 响应用户事件，279–280
- 事件
- 向控件添加自定义事件，283–286
- 创建简单的自定义控件，256
- 焦点提示，270
- 构建自定义控件，254
- 实现可聚焦控件，271–272
- 分类，307–308
- `ShowFocusCues` 属性，271
- 组件接口，251
- 测试可聚焦控件，280–282
- 委托，282–283
- `FocusableControl` 项目
- 验证委托不为 null，285
- 创建可聚焦控件，273–274
- 设计，301
- 启用助记键，278–279
- 生成，282–287
- 绘制可聚焦控件，274–278
- 鼠标事件，365–366
- 响应用户事件，279–280
- 鼠标事件路由，376–383
- 测试可聚焦控件，280–282
- 多播委托，283
- `FocusableControlEvent` 自定义事件
- 响应用户事件，279–280
- 向控件添加自定义事件，284
- 平滑滚动，361
- `FocusColor` 属性，`Color` 类
- 使用自定义事件测试控件，286–287
- 创建可聚焦控件，274
- `Font` 参数
- `Font` 类构造函数，70
- `Font` 类，68–71
- `EXIF`（可交换图像文件）文件格式，69
- 构造函数，69–70
- 参数，69
- 默认 `Font` 对象，71
- `■F`
- 字体释放，70
- `FamilyName` 参数
- 命名空间，67
- `Font` 类构造函数，70
- 字体系列
- 图形，开放与闭合
- `GraphicsPath` 类，142–145
- 描述，67，100
- 图形，直线
- `GraphicsPath` 类，145–146
- 字体系列类型，68
- 字体高度
- `Fill` 方法，`Graphics` 类
- 字体度量组件，86，87
- `FillClosedCurve`，24
- 字体度量
- `FillEllipse`，24
- 组件，86–87
- `FillPath`，24，146
- 转换为物理测量值，92
- `FillPie`，24
- `FillPolygon`，24
- 字体的详细度量，92
- `FillRectangle`，24，28
- 获取字体系列的字体度量，88–89
- `FillRegion`，24
- `Graphics` 类，25
- 填充操作
- 用于对齐，90–93
- 使用 `GraphicsOM` 类，241–242
- 用于精确文本放置，86–93
- 填充区域
- `FontFamily` 参数
- GDI+ 的优势，4
- `Font` 类构造函数，70
- 绘制线条和填充形状的单位，68
- `FontFamily` 类，67–68
- 构造函数，68
- `FillMode` 属性，`GraphicsPath` 类，147
- `GenericFontFamilies` 枚举，68
- `FillRectangle` 方法，`GraphicsOM` 类，241
- `GetFamilies` 方法，86
- `Flat` 线帽，46
- 命名空间，67
- `Flatten` 方法，`GraphicsPath` 类，148
- 字体
- 浮点坐标，GDI+，36



## 索引

`description`, 66, 67, 100

`coordinate system`, `GDI+`, 32

`finding available fonts`, 85–86

`transformations`, 37

`font family`, 67

`focus`

`font style options`, 74

`ContainsFocus property`, 271

`overview of text and fonts`, 65–67

**428**

■索引

`setting font styles`, 74–75

`controlling scaling of image`, 113–114

`typefaces`, 67

`displaying image without scaling`, 113

`units for drawing text`, 220

`resizing and interpolation`, 115–117

`using font metrics for precise text`

`scaling image to fit ClientRectangle`, 114

`placement`, 86–93

`double-buffering`, 125–126

`working with fonts in GDI+`, 67–71

`FontStyle argument`

`Font class constructors`, 70

`drawing device-independent graphics`,

`Form class`

98–99

`invalidation explained`, 176

`drawing objects/tools`, 39–64

`SetStyle method`, 126

`Brush object`, 49–62

`drawing surfaces`, 3

`Pen object`, 39–48

`Format prefix`

`GDI and GDI+`, 3–5, 9, 383–384

`pixel format naming`, 109

`getting and setting pixels`, 129–131

`FormatFlags property`

`image and bitmap support`, 3

`preventing text wrapping`, 77

`image handling`

`forms`

`Bitmap class`, 102

*参见* `Windows Forms`

`classes`, 102

`Forms namespace`, 204

`encoders and decoders`, 106

`FromArgb method`, `Color class`

`Image class`, 102

`drawing while dragging`, 392

`manipulating images`, 117–122

`FromHDC method`, `Graphics class`

`Metafile class`, 104

`interoperability with legacy applications`,

`overview`, 102

`pixel format`, 108–111

`FromImage method`, `Graphics class`

`working with images summarized`, 138

`creating object for printer/image`, 23

`interoperability with GDI code`, 25

`function pointers`, 282

`interoperability with legacy applications`,

■**G**

`introduction`, 1

`gamma correction`

`invalidating window forcing repainting`,

`linear gradient brush`, 58

174–180

`garbage collector`, 415

`major features`, 3

`GDI`

`measuring strings`, 72

`BitBlt method`, 383–387

`namespaces`, 5–6

`description`, 4

`.NET applications and`, 3

`GDI and GDI+`, 3–5, 9, 383–384

`.NET Framework and`, 1–2

`GDI+`

`overview of text and fonts`, 65–67

`benefits of .NET integration`, 4

`pixels describing color`, 14

`bitmap compression formats`, 106

`printing support`, 3

`bitmap file formats supported`, 104

`raster and vector based displays`, 13

`clipping region`, 158

`text-drawing features`, 3

`color transformations`, 131–134

`tools`, 3

`converting BMP to JPEG`, 136–137

`transformations`

`coordinate system`, 25–37

*参见* `transformations`

`data types`, 33

`units of measurement`, 33

`limitations`, 32

`using namespaces`, 407–410

`problem with`, 233, 234–236

`working with alpha in images`, 126–129

`creating and drawing into images`, 123–134

`working with fonts in GDI+`, 67–71

`creating new bitmaps`, 123–125

`GDI+ classes`

`custom controls`

`Bitmap class`, 102

`benefits of`, 6

`Brush class`, 49–62

`using`, 7

`Font class`, 68–71

`described`, 3–6

`FontFamily class`, 67–68

`DirectX and`, 5

`Image class`, 102

`displaying animated images`, 134–136

`Metafile class`, 104

`displaying images`, 111–117

`PageSettings class`, 205

`changing resolution of bitmap`, 114–115

`PageSetupDialog class`, 205

`checking size and resolution`, 111–112

`Pen class`, 39–48

■索引

**429**

`PrintDialog class`, 205

`Graphical Device Interface`

`PrintDocument class`, 205

*参见* `GDI`

`PrinterSettings class`, 205

`graphics`

`printing classes`, 205

`drawing device-independent graphics`,

`PrintPreviewDialog class`, 205

98–99

`GDI+ code`

`drawing partial graphic`, 160

`target environments for graphics`, 11

`misplaced pixels affecting display`, 11

`GdiCharSet argument`

`optimizing graphics code`, 371

`Font class constructors`, 70

`Graphics class`

`GenericFontFamilies enumeration`, 68

`bounding rectangle`, 25

`GetBounds method`, `GraphicsPath class`, 148

`clipping`, 24

`GetBounds method`, `Region class`, 153

`clipping region methods`, 163–164

`GetBrightness method`

`clipping region properties`, 164

`Color structure`, 16

`cropping with clipping region`, 158–164

`GetCreateInstanceSupported method`,

`deriving GraphicsOM class from`, 242

`TypeConverter class`, 316

`drawButton method`

`GetEditorEditStyle method`, `UITypeEditor`

`painting focusable control`, 274, 277

`class`, 325

`drawing onto drawing surfaces`, 23–24

`GetEditStyle method`, `NumberRangeEditor`

`drawing surfaces`, 22–25

`class`, 326

`creating Graphics object for a form`,

`GetEditStyle method`, `UITypeEditor class`,

22–23

332, 333

`creating Graphics object for printer or`

`GetEncoderInfo method`, `ImageCodecInfo`

`image`, 23

`class`, 136



# 字体度量，25

## `GetFamilies` 方法，`FontFamily` 类，86

### 与 GDI 代码的互操作性，25

`GetHdc` 方法，`Graphics` 类

与旧版应用程序的互操作性，

与 GDI 代码的互操作性，25

使用 `BitBlt` 方法，385

方法重载，24

`GetHue` 方法

## 方法

`Color` 结构，16

`Clear`，23

`GetImageEncoders` 方法，

`CreateGraphics`，22

`ImageCodecInfo` 类，137

`DrawArc`，23

`GetNearestColor` 方法，`Graphics` 类，15

`DrawBezier`，23

`GetProperties` 方法，`TypeDescriptor` 类，

`DrawCurve`，23

`DrawEllipse`，23

`GetPropertiesSupported` 方法

`DrawIcon`，23

创建 `NumberRangeConverter` 类，

`DrawImage`，23

绘图方法，23, 24

`GetRegionData` 方法，`Region` 类，154

`DrawLine`，24, 26

`GetRegionScans` 方法，`Region` 类，154

`DrawPath`，24

`getRowFromHitTest` 方法

`DrawPie`，24

鼠标抖动 bug，400

`DrawPolygon`，24

`GetSaturation` 方法

`DrawRectangle`，24, 27

`Color` 结构，16

`DrawString`，24

`GetService` 方法，`IServiceProvider`

`ExcludeClip`，164

接口，327

`FillClosedCurve`，24

`GetThumbnailImage` 方法，`Image` 类，

`FillEllipse`，24

`FillPath`，24

GIF（图形交换格式）

`FillPie`，24

颜色映射，105

`FillPolygon`，24

显示动画图像，135

`FillRectangle`，24, 28

GDI+ 支持的位图文件格式，105

`FillRegion`，24

字形，66, 67, 100

`FromHDC`，25

Unicode 字符与，66

`FromImage`，23

`GotFocus` 事件，`Control` 类，277

`GetHdc`，25

粒度

`GetNearestColor`，15

走样/抗锯齿，30

`IntersectClip`，164

**430**

■索引

`MultiplyTransform`，186

填充操作，241–242

`ResetClip`，164

区域与裁剪操作，239

`ResetTransform`，186

`GraphicsPath` 类

`RotateTransform`，186

绝对坐标，145–146

`ScaleTransform`，186

闭合图形示意图，143

`SetClip`，164

组合 `GraphicsPath` 路径，140–146

`TranslateClip`，164

绝对坐标，145–146

`TranslateTransform`，186, 350

开放图形与闭合图形，

`PageUnit` 属性，98

142–145

度量单位，219–221

直线图形，145–146

属性

构造函数，148

`Clip`，164

从 `GraphicsPath` 创建 `Region`，149–151

`ClipBounds`，164

填充路径示意图，147

`CompositingMode`，127

填充有界区域，146–147

`DpiX`/`DipY`，111, 224

使用 `GraphicsPath` 绘制的线条，59

`InterpolationMode`，116, 117

方法，147–148

`IsClipEmpty`，164

`AddLine`，59

`IsVisibleClipEmpty`，164

`AddXyz` 方法，147

`SmoothingMode`，31

`ClearMarkers`，148

`TextRenderingHint`，93

`Clone`，148

`VisibleClipBounds`，164, 224, 225

`CloseAllFigures`，148

使用裁剪区域重绘，164–173

`CloseFigure`，58, 148

摘要说明，38

`Flatten`，148

变换方法，186

`GetBounds`，148

变换，24

`IsOutlineVisible`，148

世界变换，186

`IsVisible`，148

图形设备接口

`Reset`，148

.NET 特性，2

`Reverse`，148

`GraphicsOM` 类，234

`SetMarkers`，148

*另请参阅* 轮廓模型坐标系

`StartFigure`，148

抗锯齿，241, 242

`Transform`，148

构建 `GraphicsOM` DLL，238

`Warp`，148

创建 3D 效果，243–247

开放图形与闭合图形，142–145

绘制 3D 线条和矩形，

概述，140

245–247

路径示意图，142

使用 `SystemColors` 类，244–245

几何图形路径示意图，145

装饰器模式，242

属性

派生自 `Graphics` 类，242

`FillMode`，147

`Draw` 方法，237

`PathData`，147

`Draw3DLine` 方法，245

`PathPoints`，147

`Draw3DRectangle` 方法，245, 246

`PathTypes`，147

`DrawLine` 方法，239

`PointCount`，147

`DrawRectangle` 方法，239

直线图形，145–146

`FillRectangle` 方法，241

总结，156

凹槽效果，243, 244

两个闭合图形示意图，144

内嵌效果，243, 244

使用，140–148

实例化，238

与 `PathGradientBrush` 类一起使用，58

介绍，237

`GraphicsPath` 类，GDI+，34

命名空间，238

`GraphicsUnit` 参数

`Paint` 事件处理程序，238

`Font` 类构造函数，70

凸起效果，243, 244

`GraphicsUnit` 枚举，219

脊线效果，243, 244

度量单位，98

使用 `GraphicsOM` 类，238–243

灰度像素格式类型，109

使用优缺点，243

凹槽效果

绘图操作，239–240

`GraphicsOM` 类，243, 244

■索引

**431**

■**H**

属性，102

`HasMorePages` 属性，`PrintPageEventArgs`

绘图表面大小，21

类

动态图像生成

打印示例，213



##### 绘制到位图对象的优势

- 打印/预览文档，206
- `HatchBrush` 类，61

## 图像支持，GDI+，3

- 简要说明，49
- `ImageAttribute` 类

### `Height` 属性，`Bitmap` 类

- 显示动画图像，135
- 检查图像大小/分辨率，111

### `ImageAttributes` 类

- `Height` 属性，字体
- 创建半透明图像，132
- 在边界矩形中绘制文本，71
- 指定图像属性，54

### 提示

- `ImageCodecInfo` 类
- 文本渲染，93
- 可用的编解码器，106
- 命中测试，371，372–375
- `GetEncoderInfo` 方法，136
- 空心笔和画刷
- `GetImageEncoders` 方法，137
- GDI+ 的优势，4

### 图像

- *另请参阅* 位图
- 水平滚动条
- 处理滚动事件，362
- Alpha 分量，17
- `HorizontalResolution` 属性，`Bitmap` 类
- 克隆图像，120–121
- 颜色变换，131–134
- 热点
- 将 BMP 转换为 JPEG，136–137
- 鼠标光标，366
- 转换为窗体或页面，13
- `HotkeyPrefix` 属性，`StringFormat` 类
- 创建图像并绘制到图像中
- 绘制可获得焦点的控件，276
- 123–134
- 为图像创建 `Graphics` 对象，23
- 热键
- 创建可获得焦点的控件，272
- 裁剪图像，117–118
- HSB 模型
- 显示动画图像，134–136
- 使用 HSB 模型指定颜色，16
- 显示图像，111–117
- `HScrollBar` 控件
- 更改位图的分辨率，114–115
- 平滑滚动，356
- 检查大小和分辨率，111–112
- 色调
- 控制图像的缩放，113–114
- `GetHue` 方法，16
- 不缩放显示图像，113
- 调整大小和插值，115–117
- 缩放图像以适合 `ClientRectangle`，114
- 双缓冲，125–126
- `DrawImage` 方法，23
- `DrawIcon` 方法，23
- 绘图表面，21
- IDE 兼容性
- 绘图表面摘要，22
- 组件，252
- 编码器和解码器，106
- 单位矩阵
- GDI+ 类，102
- 创建半透明图像，132
- `Bitmap` 类，102
- 变换和矩阵，196
- `Image` 类，102
- `IDisposable` 接口
- `Metafile` 类，104
- `Dispose` 方法，9，415–417
- 获取和设置像素，129–131
- 资源，415
- 获取图像的缩略图，121–122
- `Image` 类/对象
- 处理矢量图像，104
- 继承自 `Image` 的类，102
- 图像处理概述，102
- `Clone` 方法，120
- 颜色深度，21
- GDI+ 图像类，102
- 像素格式，108–111
- 可用的像素格式，108
- `GetThumbnailImage` 方法，121
- 像素格式的 `DontCare` 值，111
- 方法，102
- 图像能力，110
- 像素分辨率设置，21
- `PixelFormat` 属性，110
- `PixelFormat` 属性，108
- 基于光栅的图像，102

## 432

## 索引

- 反射图像，119
- 无效化，174–180
- 旋转图像，120
- 更改控件的状态，177
- 倾斜图像，118–119
- `Click` 事件处理程序，179
- 指定图像属性，54
- 裁剪矩形，180
- 绘制图像的单位，221
- `Paint` 事件处理程序，178
- 使用图像中的选定区域作为平铺，51
- 说明，176–177
- 处理图像中的 Alpha，126–129
- 变换和裁剪无效化
- 图像处理总结，138
- 200，201
- 在控件中使用状态，175
- `Imaging` 命名空间，5
- `IsClipEmpty` 属性，`Graphics` 类，164
- 不可变类，316
- 英寸度量单位，33
- 使用英寸进行绘制，221–222
- `IsEmpty` 方法，`Region` 类，154
- `IServiceProvider` 接口
- `GetService` 方法，327
- `Indexed` 像素格式类型，109
- `Indexed` 值，`PixelFormat` 属性
- 图像能力，110
- `IsInfinite` 方法，`Region` 类，154
- `IsMnemonic` 方法，`Control` 类
- 绘制可获得焦点的控件，279
- 不等号 (`!=`) 运算符
- `Point` 结构，34
- `IsOutlineVisible` 方法，`GraphicsPath` 类
- `Rectangle` 结构，36
- `Size` 结构，35
- `IsVisible` 方法，`GraphicsPath` 类，148
- 无限 `Region`
- 自定义控件的命中测试，371
- `Region` 类，155–156
- `IsVisible` 方法，`Region` 类，154
- `Inflate` 方法
- 自定义控件的命中测试，371
- `Rectangle` 结构，36
- 继承
- 组件，251
- 自定义控件，7
- `InitializeComponent` 方法
- `DropDownControl` 方法，334
- `NumberTextBoxA` 控件，318
- `ShowDialog` 方法，327
- 打印示例，208

### J

- `Inset` 效果
- 连接的线条
- `GraphicsOM` 类，243，244
- *参见* 线条
- `Inset` 值，`Alignment` 属性
- JPEG（联合图像专家组）
- `Pen` 类，GDI+，42
- 颜色映射，105



# InstalledFontCollection 类

将 BMP 转换为 JPEG，第 136–137 页  
查找可用字体，第 85 页  
GDI+ 支持的位图文件格式

# InstanceDescriptor 类

创建 `TypeConverter` 派生类，第 312 页

##### 接口

## ■K

组件，第 251 页

# 键盘事件

插值  
响应用户事件，第 280 页  
显示图像，第 115–117 页

`KeyDown` 事件，第 280 页  
`InterpolationMode` 属性，`Graphics` 类  
向控件添加自定义事件，第 286 页  
调整大小与插值，第 116, 117 页

`KeyPress` 事件，第 280 页  
`Intersect` 方法  
`Rectangle` 结构，第 36 页

`KeyUp` 事件，第 280 页  
`Kind` 属性，`PrinterResolution` 类  
更改打印机分辨率，第 228 页

`IntersectClip` 方法，`Graphics` 类  
裁剪区域方法，第 164 页

## ■L

交集运算  
`LandscapeAngle` 属性，`PrinterSettings` 类  
对 `Region` 对象执行交集运算，第 152–153 页  
打印机度量，第 223 页

`IntersectsWith` 方法  
行距  
`Rectangle` 结构，第 36 页  
字体度量组件，第 86, 87 页  
使用度量进行对齐，第 91 页

内省  
`Invalidate` 方法，`Control` 类  
组件，第 251 页  
创建具有属性的自定义控件，第 262 页  
使窗口失效以强制重绘，第 175 页

许可  
组件，第 252 页

■索引  
**433**

#### 线帽

绘制，`Pen` 类，第 46 页

`LineAlignment` 属性，`StringFormat` 类  
绘制可聚焦控件，第 276 页

`LinearGradientBrush` 类，第 56–58 页  
简要说明，第 49 页  
构造函数，第 56 页  
由矩形描述的渐变，第 57 页  
由两点描述的渐变，第 56 页  
多色渐变，第 57 页  
`SetInterpolationColors` 方法，第 58 页

`LineJoin` 属性，`Pen` 类，第 47–48 页

#### 线条

线条抗锯齿示意图，第 30 页  
连接的线条和曲线系列，第 140 页  
在运行时控制线条数量，第 76–77 页  
虚线，第 43–46 页  
自定义虚线，第 44 页  
预定义样式，第 44 页  
更宽的虚线，第 45 页  
绘制 3D 线条，第 245–247 页  
绘制线条，第 26 页  
`DrawLine` 方法  
`Graphics` 类，第 24, 26 页  
`GraphicsOM` 类，第 239 页  
插入显式换行符，第 77 页  
连接线，第 47–48 页  
带抗锯齿的线条示意图，第 30 页  
GDI+ 坐标系的问题，  
绘制线条的单位，第 220 页

`ListBox` 控件  
从现有控件派生，第 287 页

`Load` 事件处理程序  
显示动画图像，第 135 页

有损/无损压缩格式，第 106 页

`LostFocus` 事件，`Control` 类  
绘制可聚焦控件，第 277 页

## ■M

魔法命名，第 260 页

可维护性  
非过程化构造的优势，第 299 页

`MakeEmpty` 方法，`Region` 类，第 154, 161 页

`MakeInfinite` 方法，`Region` 类，第 154, 155 页

托管代码，第 387 页

`MarginBounds` 属性，`PrintPageEventArgs` 类，第 224 页

`Margins` 属性，`PageSettings` 类，第 224 页

封送处理，第 253 页

#### 矩阵

矩阵乘法，第 196 页  
反射变换，第 197, 198 页  
变换，第 195–197 页

`Matrix` 类/对象  
仿射变换，第 187 页  
`Shear` 方法，第 199 页  
剪切变换，第 199, 200 页  
变换，第 195 页  
世界变换，第 186 页

度量  
`PageUnit` 属性，第 98 页  
度量单位，第 33 页

`MeasureString` 方法，第 72 页  
在运行时控制线条数量，第 76 页

内存，第 415 页

`MERGECOPY` 操作，`BitBlt`，第 385 页

`MERGEPAINT` 操作，`BitBlt`，第 385 页

`Metafile` 类，第 104 页  
*另请参阅* `Image` 类

方法重载  
GDI+ 的优势，第 4 页

方法，`Graphics` 类，第 24 页

方法  
构建自定义控件，第 254 页  
组件接口，第 251 页

度量  
字体度量，`Graphics` 类，第 25 页  
打印度量，第 223–231 页  
更改整个打印作业的度量，  
控制打印机绘图表面，第 226–230 页  
显示，第 224–226 页  
用户更改度量，第 231 页

毫米度量单位，第 33 页

助记键，启用  
创建可聚焦控件，第 278–279 页

模态对话框  
创建属性编辑器，第 321–328 页

等宽字体系列，第 68 页

鼠标光标，第 366–370 页  
更改鼠标光标，第 368–369 页  
更改为 `WaitCursor`，第 369 页  
自定义鼠标光标，第 370 页  
热点，第 366 页  
标准鼠标光标，第 367–369 页

鼠标事件  
`CaptureChanged` 事件，第 381–383 页  
捕获鼠标，第 376–381 页  
`Control` 类，第 365–366 页  
在鼠标事件期间绘制，第 376 页  
鼠标事件路由，第 376–383 页  
鼠标抖动错误，第 395–405 页

`MouseDown` 事件，第 365 页  
捕获鼠标，第 379 页  
拖动时绘制，第 392 页  
鼠标事件路由，第 376 页  
鼠标抖动错误，第 400 页

`MouseEnter` 事件，第 365 页

**434** ■索引

`MouseHover` 事件，第 365 页

`MouseLeave` 事件，第 365 页

`MouseMove` 事件，第 365 页

`NOTSRCERASE` 操作，`BitBlt`，第 385 页

`NumberRange` 类，第 316 页



# NumberRange

## NumberRange 属性
- 309
- 关联处理，369

## NumberRange 结构体
- 310–311
- 捕获鼠标，380
- 创建模态对话框属性编辑器
- 拖动时绘制，393
- 命中测试，373

## NumberRangeConverter 类
- 鼠标事件路由，376
- *另请参阅* `TypeConverter` 类
- 抖动鼠标 Bug，395, 400, 402, 404
- 类定义，313
- `MouseUp` 事件，365
- 创建 `TypeConverter` 派生类，312
- `CaptureChanged` 事件，381
- `GetProperties` 方法，315
- 捕获鼠标，380
- `GetPropertiesSupported` 方法，315
- 拖动时绘制，393

## NumberRangeDialog
- 鼠标事件路由，376
- 添加，322–325
- 抖动鼠标 Bug，402, 405
- `Validating` 事件，324
- `MouseWheel` 事件，365

## NumberRangeDropDown 控件
- 多播委托，282
- 创建，329–332
- 多页打印，215–218
- 创建下拉属性编辑器，329
- `MultiplyTransform` 方法，`Graphics` 类
- `ProcessDialogKey` 方法，332
- `Validating` 事件，330
- 剪切变换，200

## NumberRangeEditor 类
- 创建下拉属性编辑器，329, 332–334
- 创建模态对话框属性编辑器，325–328
- `GetEditStyle` 方法，326
- `UITypeEditorEditStyle` 方法，326

## NumberTextBox 控件
- 添加改进的设计时支持，308–319
- 创建 `NumberTextBoxA` 控件，316–319
- 创建 `TypeConverter` 派生类，312–316
- 定义 `NumberRange` 结构体，310–311
- 从 `TextBox` 创建自定义控件，287–292
- 创建模态对话框属性编辑器
- 创建自定义控件，2
- 测试派生的自定义控件，292–294

## NumberTextBoxA 控件
- `AutoScaleMode` 属性，318
- `Category` 特性，317
- `ContentsInRange` 属性，317
- 创建，316–319
- `InitializeComponent` 方法，318
- `ResetNumberRange` 方法，317
- `ShouldSerializeNumberRange` 方法，317
- `Validating` 事件，318
- `ValidationErrorMessage` 属性，317

## NumberTextBoxB 控件
- 添加 `NumberRangeDialog` 对话框，322–325
- 为其编写 `NumberRangeEditor` 代码，325–328
- 创建，321–322
- 创建模态对话框属性编辑器，321–328
- 测试，328

## NumberTextBoxC 控件
- 为其编写 `NumberRangeEditor` 代码，332–334
- 创建下拉属性编辑器，328–335
- 创建 `NumberRangeDropDown` 控件，329–332
- 测试，334

### N

#### 命名空间，GDI+
- 5–6
- 添加对类型库的引用，410
- 相关的错误消息，408
- `System.Drawing` 命名空间属性，407–410
- 使用，407–410

#### 命名约定
- 魔法命名，260

#### `NativeWindow` 类
- 382

#### .NET 应用程序
- GDI+ 与，3

#### .NET 控件
- .NET 控件基础，250–254

#### .NET Framework
- 使用 Windows 资源的类，415
- 客户端应用程序开发，2
- 组件，251
- 创建自定义控件，2
- 自定义控件类型，6
- 控件的设计时表示
- `Category` 特性，317
- GDI+ 与，1–2
- GDI+ 描述，3–6
- `IDisposable` 接口，415
- 在 Windows 上运行，416
- Web 应用程序开发，2
- Windows 窗体自定义控件，7

#### 非累积变换
- 189–191

#### 非过程化构造
- 优点，299
- 在组件设计中实现，300–301
- 使用，298–300

## `NOTSRCCOPY` 操作，`BitBlt`
- 385

### O

#### 面向对象
- GDI+ 的优点，4
- 组件，250

#### `Offset` 方法
- `Point` 结构体，34
- `Rectangle` 结构体，36

## `OnMakeSquare` 方法，`ControlDesigner` 类
- 337

## `OnPaintAdornments` 方法，`ControlDesigner` 类
- 341

## `OnSetCursor` 方法，`ControlDesigner` 类
- 337

#### 不透明度
- Alpha 分量，`Color` 结构体，17
- 平滑滚动，357

#### 开放图形
- `GraphicsPath` 类，142–145

#### 优化代码
- 图形代码，371
- 性能，63

#### 方向
- `PageUnit` 属性，`Graphics` 类

### P

#### 页面方向
- 强制页面方向，229

#### 页面设置对话框
- 打印功能，204
- 用户更改打印度量，231

#### 页面设置事件处理程序
- 打印示例，210–211

#### 页面变换
- 坐标转换，185

## `PageBounds` 属性，`PrintPageEventArgs` 类
- 224

#### `PageSettings` 类
- `Bounds` 属性，224
- `Color` 属性，230
- GDI+ 类，205
- `Margins` 属性，224
- `PaperSize` 属性，223
- 打印设置优先级，227
- `PrinterResolution` 属性，223, 227
- `PrinterSettings` 属性，223

## `PageSettings` 属性，`PageSetupDialog` 类
- 打印类的使用方式，207
- 打印示例，211

#### `PageSetupDialog` 类
- GDI+ 打印类，205
- 打印类的使用方式，207
- `PageSettings` 属性，207, 211
- `ShowDialog` 方法
  - 打印类的使用方式，207
  - 打印示例，211



## 索引

### P

`forcing page orientation`, 229

`drawing device-independent graphics`, 98

### Outline Model coordinate system, 234

`drawing using inches`, 221

`237–238`

`units for drawing and filling`, 220, 221

*另请参阅* `GraphicsOM` 类

`units of measurement`, 99, 219–221

`building GraphicsOM DLL`, 238

`values`, 219

### `GraphicsOM` 类 创建 3D 效果

#### Paint 事件

`243–247`

`creating simple custom control`, 257

`using GraphicsOM class`, 238–243

`invalidating window forcing repainting`

`when to use`, 243

`174–180`

### outlines

#### `PaintEventArgs` 对象

`describing an outline`, 140

`painting/printing measurements`, 219

`Outset value`, `Alignment` 属性, 43

`selective repainting with clipping region`

`overloading`

`164–173`

*另请参阅* 方法重载

#### Paint 事件处理程序

`overwriting`

`changing control’s state requiring`

`working with alpha in images`, 127

`invalidation`, 178

`changing mouse cursors`, 369

### P

`packaging`

`components`, 252

`creating new bitmap`, 123

### 页面坐标系

`coordinate systems`, GDI+, 185

`displaying animated images`, 135

`transformations and clipping`

`invalidations`, 200

`GetThumbnailImage` 方法, 122

`unit of measure`, 186

`hit testing`, 373

`printing example`, 208

**436**

## 索引

`selective repainting with clipping region`

`EndCap` 属性, 39

`arrowheads and line caps`, 46

`smooth scrolling`, 355

`joining lines`, 47–48

`using GDI+ namespaces`, 407

`LineJoin` 属性, 47–48

`using GraphicsOM class`, 238

`predefined pens`, 48

`wiggle-the-mouse bug`, 399

`specifying pen’s color`, 39

`writing for SmoothScrollableControl`

`StartCap` 属性, 39

`358–362`

`arrowheads and line caps`, 46

#### `PaintDocument` 辅助方法

`Width` 属性, 39, 41–43

`printing example`, 209

### pens

#### `PaintEventArgs` 对象

`drawing using inches`, 221

`event handler`, 22

`performance using pens and brushes`

`Paint 事件`, 165

`PAlpha` 值, `PixelFormat` 属性, 110

`units of measurement`, 220

#### `Panel` 控件

### performance

`adding scroll bars to`, 348–349

`advantages of drawing to Bitmap` 对象

`AutoScroll` 属性, 348

`improving drawing performance`

`AutoScrollMinSize` 属性, 348

`AutoScrollPosition` 属性, 349, 350

`BackColor` 属性, 351

`optimizing code`, 63

`building control capable of scrolling`

`optimizing graphics code`, 371

`347–350`

`profiling`, 63

`choosing alternative scrolling techniques`

`using pens and brushes`, 63

### persistence

`Dock` 属性, 354

`components`, 252

`positioning scroll bars`, 349–350

### `PictureBox` 控件

`PaperSize` 属性, `PageSettings` 类, 223

`handling scrolling, control not supporting`

`PArgb` 像素格式类型, 109

`PATCOPY` 操作, `BitBlt`, 385

### `PictureBoxScrollText` 应用程序

`PathData` 属性, `GraphicsPath` 类, 147

`handling scrolling, control not supporting`

### `PathGradientBrush` 类, 58–60

`brief description`, 49

#### 饼图

`CenterColor` 属性, 60

`DrawPie` 方法, 24

`SurroundColors` 属性, 60

`FillPie` 方法, 24

`using with GraphicsPath` 类, 58

#### 像素格式

`PathPoints` 属性, `GraphicsPath` 类, 147

`images`, 108–111

#### 路径

`available pixel formats`, 108

*另请参阅* `GraphicsPath` 类

`image capabilities`, 110

`DrawPath` 方法, 24

`listing with color depth descriptions`, 109

`FillPath` 方法, 24

`PathTypes` 属性, `GraphicsPath` 类, 147

`name construction explained`, 108

`PATINVERT` 操作, `BitBlt`, 385

`bits per pixel section`, 109

`PATPAINT` 操作, `BitBlt`, 385

`Format` 前缀, 109

### `Pen` 类, 39

`sequence of integers ending`, 109

`Alignment` 属性, 42

`type of information ending`, 109

`Color` 属性, 39

#### 像素格式类型

`constructors`, 40

`Argb`, 109

`creating pen from brush`, 62

`Grayscale`, 109

`DashPattern` 属性, 44, 45

`Indexed`, 109

`DashStyle` 属性, 39, 43–46

`PArgb`, 109

`drawing with the Pen` 对象, 39–48

`Rgb`, 109

`arrowheads`, 46

#### 像素分辨率

`custom dashed lines`, 44

`raster based displays`, 12

`dashed lines`, 43–46

`screens`, 20

`line caps`, 46

`settings`, 20, 21

`line`, 40

#### 像素化

`wider dashed lines`, 45

`lossy compression`, 106

## 索引

**437**

`PixelFormat` 属性, `Image` 类, 108

#### 预定义颜色

`available pixel formats`, 108

`referencing`, 16

`DontCare` 值, 111

#### 预定义画笔

`image capabilities`, 110

`Pen` 类, 48

#### 打印对话框

`pixels`

`printing example`, 213–214

`addressing`, 11

`printing functionality`, 204

`advantages of GraphicsOM` 类, 243

`aliasing`, 30



## 索引

### A

`users changing printing metrics`, 231

### B

`anti-aliasing`, 30, 32

### C

`Print event handler`

`clipping at pixel level`, 173

`multipage printing`, 216

`color in GDI+`, 14

`printing example`, 212–213

`conversion from vectors to`, 12

`Print method`, `PrintDocument` class

`definition`, 11

`printing/previewing documents`, 206

### D

`derivation of the word ‘pixel’`, 12

`Print Preview dialog box`

`diagonal line illustrated`, 27

`printing example`, 214–215

`drawing lines`, 26

`printing functionality`, 204

`drawing rectangles`, 27

`print preview window`

`filled rectangle illustrated`, 29

`drawing surfaces`, 20, 22

`filling rectangles`, 28

`PrintDialog` class

`GDI+ coordinate system`, 25

`AllowSelection` property, 214

`problem with`, 233, 234–236

`AllowSomePages` property, 214, 216

`getting and setting pixels`, 129–131

`GDI+ classes`, 205

`horizontal line illustrated`, 26

`ShowDialog` method, 212

### M

`misplaced pixels affecting display`, 11

`PrintDocument` class

`Outline Model coordinate system`, 237

`BeginPrint` event, 206

`pixel control for digital image`

`DefaultPageSettings` property

`manipulation`, 131

`changing metrics`, 230

`pixel unit of measure`, 33

`how printing classes are used`, 207

`points compared`, 27

`printing example`, 212

`rectangle illustrated`, 28

`EndPrint` event, 206

`resolution of drawing surface`, 13

`GDI+ classes`, 205

`shape, square or rectangular`, 14

`Print` method, 206

`size of drawing surface`, 13

`printing example`, 212

`small rectangle illustrated`, 29

`PrintPage` event, 206, 207, 212

`using as measurement for printing`, 219

`QueryPageSettings` event, 206

`visibility of`, 11

`controlling printer drawing surface`, 226

`pixels per inch (PPI)`

`PrinterResolution` class

`resolution of drawing surface`, 13

`Kind` property, 228

### P

`pluggability`

`PrinterResolution` property, `PageSettings`

`components`, 252

class, 223, 227

`PNG (Portable Network Graphics)`

`PrinterSettings` class, 205

`GDI+ supported bitmap file formats`, 105

`LandscapeAngle` property, 223

`Point` structure, 34

`PrinterSettings` property, `PageSettings` class,

`casting Size structure into`, 35

`casting to PointF structure`, 35

`PrinterSettings` property, `PrintDocument`

`casting to Size object`, 34

class, 225

`methods and operators`, 34

`printing`, 203–232

`PointCount` property, `GraphicsPath` class,

`alpha component`, 17

`changing printer resolution`, 227–229

`PointF` structure, 34

`classes`, 204–205

`converting to Point structure`, 35

`how print classes are used`, 207

`points`

`color depth`, 20

`pixels compared`, 27

`controlling size of drawing surfaces`, 20

`point unit of measure`, 33

`creating Graphics object for`, 23

`polygons`

`currentPage` variable, 215

`DrawPolygon` method, 24

`drawing surfaces`, 20, 21

`FillPolygon` method, 24

`drawing using inches`, 221–222

**438**

■索引

`forcing color depth`, 230

`ProcessDialogKey` method

`forcing page orientation`, 229

`NumberRangeDropDown` control, 332

`GDI+`, 3

`ProcessMnemonic` method, `Control` class

`metrics`, 223–231

`adding custom event to control`, 285

`changing metrics for entire print job`,

`implementing focusable controls`, 272

`painting focusable control`, 278

`controlling printer drawing surface`,

`processMouseMove` method

226–230

`wiggle-the-mouse bug`, 400

`displaying printing metrics`, 224–226

`productivity`

`users changing metrics`, 231

`benefits of nonprocedural constructs`,

`multipage printing`, 215–218

`Page Setup event handler`, 210–211

`profiling`

`pixel resolution settings`, 20

`performance`, 63

`Print dialog box`, 213–214

`programming`

`Print event handler`, 212–213

`declarative programming`, 250

`multipage printing`, 216

`projects`

`Print Preview dialog box`, 214–215

`setting properties of a project`, 412

`print preview window relationship`, 20

`properties`

`print previewing document`, 206–207

`adding properties to custom controls`,

`print setting precedence`, 227

260–265

`printing document`, 206

`building custom controls`, 254

`printing example`, 208–218

`with default property values`, 265–270

`printing process`, 204–207

`categorizing`, 305, 308

`PrintPage event handler`

`clipping region`, 164

`multipage printing`, 216–218

`component interfaces`, 251

`PrintPreview event handler`, 214

`composite properties`, 265, 304

`multipage printing`, 216

`expanding`, 305

`setting up Windows Application`,

`creating custom control with`, 261–264

208–209

`editing complex properties`, 304

`units of measurement`, 218–222

`enhancing design time support for`, 304



# 绘画/打印比较，219

## 获取与设置，260

#### 使用像素作为打印的度量单位

- 实现，2
- 在“属性”窗口中使其可编辑
- Windows 打印功能，203

## `Printing` 命名空间，5，204

### 反射，260

#### `PrintPage` 事件

- 设置项目的属性，412
- 控制打印机绘图表面，226
- 使用该事件测试自定义控件，264–265

## `PrintDocument` 类，206，212

- 使用自定义属性编辑器，306
- 打印类的使用方式，207

#### “属性”窗口

- `PrintPageEventArgs` 对象作为参数
- 在其中编辑属性，304–306
- 用于，206
- 对属性进行分类，305

#### `PrintPageEventArgs` 类

- 展开复合属性，305
- `HasMorePages` 属性，206，213
- 使用自定义属性编辑器，306
- `MarginBounds` 属性，224
- 改进其中的编辑，308–319
- 多页打印，218
- 创建 `NumberTextBoxA` 控件，316–319
- `PageBounds` 属性，224
- 创建 `TypeConverter` 派生类，312–316
- `PrintPage` 事件参数，206
- 定义 `NumberRange` 结构，310–311

#### `PrintPageEventHandler` 例程

- 多页打印，216–218
- 打印示例，212

#### `PrintPreview` 事件处理程序

- 多页打印，216
- 打印示例，214

## `PrintPreviewDialog` 类，205

- `Document` 属性，206
- `ShowDialog` 方法，206

#### “属性”窗口

- 对属性和事件进行分类，307

---

### Q

## `QueryPageSettings` 事件，`PrintDocument` 类

- 更改打印机分辨率，228
- 控制打印机绘图表面，226，230
- 强制颜色深度，230
- 强制页面方向，229
- 打印/预览文档，206

---

### R

#### 凸起效果

- `GraphicsOM` 类，243，244

## 基于光栅的显示器，11–13

- 位图，102
- 从矢量到像素的转换，12
- 工程与制造，13
- 像素分辨率，12

## 光栅字体，66

## `Rectangle` 结构，34，36

## `RectangleF` 结构，34，36

#### 矩形

- 从 `Rectangle` 对象创建 `Region`，151–152
- 绘制 3D 矩形，245–247
- 绘制矩形，27
- 在边界矩形内绘制文本，71–72
- 使用 `Pen` 对象绘制
  - 默认笔宽，41
  - 笔宽设置为 3 像素，42
- `DrawRectangle` 方法，24，27，239
- 填充矩形，28
- 使用 `SolidBrush` 填充，49
- 使用 `TextureBrush` 填充，50
- 重叠形状，51
- 平铺效果，53，54
- 使用 `ImageAttributes`，55
- 使用图像中的选定区域，52
- 使用 `GraphicsOM` 类，239
- `FillRectangle` 方法，24，28，241
  - 使用抗锯齿，31
  - 使用浮点坐标，32

#### 引用

- 添加对类型库的引用，410

## 镜像图像，119

- `DrawImage` 方法，118

#### 反射

- 属性，260

## 反射变换，197–198

- 矩阵，197–198
- 反射文本图示，198

#### `Region` 类

- 简要描述，34
- 构造函数
  - 使用另一个 `Region` 对象，151
  - 使用 `GraphicsPath` 对象，149–151
  - 使用 `Rectangle` 对象，151–152
- 填充的 `Region` 图示，150，151
  - 带有裁剪部分，156
  - 带有矩形孔洞，155
- `FillRegion` 方法，`Graphics` 类，24
- 无限 `Region`，155–156
- 相交的 `Region` 图示，152
- 方法，153–154
  - `Clone`，153
  - 演示返回布尔值的方法，154–155
  - `GetBounds`，153
  - `GetRegionData`，154
  - `GetRegionScans`，154
  - `IsEmpty`，154
  - `IsInfinite`，154
  - `IsVisible`，154
  - `MakeEmpty`，154
  - `MakeInfinite`，154
  - `Transform`，154
  - `Translate`，154
- 概述，140
- 矩形 `Region` 图示，151
- `Region` 对象信息，154–155
- 集合代数运算
  - `Complement`，153
  - `Exclude`，153
  - `Intersect`，153
  - `Union`，153
  - `Xor`，153
- 总结，156
- 并集与交集运算，152–153
- 使用，148–156

#### 区域

- *另请参阅* 裁剪区域
- 使窗口失效以强制重绘，174–180
- 使用裁剪区域进行选择性重绘，164–173

## `ReleaseDC` 函数，GDI

- 使用 `BitBlt` 方法，386

## `ReleaseHdc` 方法，`Graphics` 类

- 使用 `BitBlt` 方法，385

#### 可靠性

- 非过程式构造的优势，299

#### 渲染

- *另请参阅* 重绘
- 失效机制说明，176

#### 重绘

- `ClipRectangle` 最小化绘图工作量，170–172
- 强制重绘整个窗口，172–173

## `Reset` 方法，`GraphicsPath` 类，148

## `ResetClip` 方法，`Graphics` 类，164

#### `ResetNumberRange` 方法

- `NumberTextBoxA` 控件，317

## `ResetTransform` 方法，`Graphics` 类，197



#### 饱和度

`GetSaturation` 方法，16

单位矩阵，197

使用 HSB 指定颜色，16

非累积变换，190

`ScaleTransform` 方法，`Graphics` 类，186

`ResetXyx` 方法，`Graphics` 类

反射，197

使用默认属性值构建自定义控件，267

缩放变换，188

缩放图像

创建可聚焦控件，274

控制，113–114

调整大小

无缩放显示图像，113

显示图像，115–117

`DrawImage` 方法，118

分辨率

适配 `ClientRectangle`，114

检查，111–112

缩放变换，187–188

确定，14

变换类型，GDI+，184

绘制与设备无关的图形，98

作用域

创建新位图，124

绘图表面，13–14

GDI+ 坐标系问题，233

屏幕分辨率

高/低分辨率交互，20

假定分辨率，14

打印机分辨率，14

屏幕，20

更改，227，229

*另请参阅* Windows 窗体

屏幕分辨率，14

滚动条

Windows 窗体，20

添加水平和垂直滚动条，353

资源

添加到 `Panel` 控件，348–349

垃圾回收器，415

定位，349–350

`IDisposable` 接口，415

平滑滚动，359

内存与，415

`ScrollableControl` 类

使用 `using` 块，C#，417

替代滚动技术，352

Windows 资源，415

滚动，347–364

`Resources` 内存，Windows 编程，

替代技术，原因

添加滚动支持，352

`Reverse` 方法，`GraphicsPath` 类，148

选择，353

`Rgb` 像素格式类型，109

获得底层控制，352

RGB 值

处理无限虚拟空间，352

使用 RGB 指定颜色，15

实现平滑滚动，352

`Ridge` 效果

替代技术，要求

`GraphicsOM` 类，243，244

由其他控件组合而成，353

`Right` 值，`Alignment` 属性，43

使用 GDI+ 在控件中绘制，353

`RotateFlip` 方法，`Bitmap` 类，120

映射控件，353

`RotateTransform` 方法，`Graphics` 类，

平滑滚动，353

构建支持滚动的控件，347–350

旋转图像，120

添加滚动条，348–349

`DrawImage` 方法，118

定位滚动条，349–350

旋转变换，191–192

拖拽滚动，395–405

包含旋转的复合变换，

在视口中绘制，350–351

处理滚动事件，361

变换类型，GDI+，184

使用不支持滚动的控件处理，354

`Round` 线帽，46

平滑滚动，355–363

`Round` 方法，`Point` 结构，35

`ScrollingPicture` 应用程序

`RoundAnchor` 线帽，46

添加滚动条，348–349

路由

构建支持滚动的控件，347–350

鼠标事件路由，376–383

定位滚动条，349–350

`CaptureChanged` 事件，381–383

`ScrollingText` 应用程序

捕获鼠标，376–381

在视口中绘制，350

运行时模式

自定义控件，8

---

**索引**

**441**

安全性

`SimpleLineControl` 自定义控件

组件，253

构建 `SimpleLineControl`，339–340

半透明图像

构建 `SimpleLineControlDesigner`，

通过应用颜色变换创建，131–134

340–344

使窗口失效强制重绘，

实现自定义设计器，338–344

`SingleBitPerPixel` 值

文本渲染提示，93

处理图像中的 Alpha 通道，126，127

`SingleBitPerPixelGridFit` 值

衬线字体系列，68

文本渲染提示，93

集合代数运算

大小

对 Region 执行并集和交集运算，152–153

`ClientSize` 属性，Windows 窗体，19

`Region` 类，153

显示图像，检查大小，111–112

`SetClip` 方法，`Graphics` 类

绘图表面，确定大小，13

裁剪区域方法，164

`Image` 对象，21

`CombineMode` 枚举，163

打印绘图表面，20

重载，162–163

`Size` 结构运算符，35

设置裁剪区域，158–163

`Size` 参数

不规则形状区域，160–161

`Font` 类构造函数，70

矩形区域，159–160

`Size` 结构，35

`SetError` 方法，`ErrorProvider` 类

简要描述，34

测试派生的自定义控件，293

将 `Point` 对象强制转换为，34

`SetInterpolationColors` 方法，

强制转换为 `Point` 结构，35

`LinearGradientBrush` 类，58

从 `SizeF` 结构转换，36

`SetMarkers` 方法，`GraphicsPath` 类，148

运算符，35

`SetResolution` 方法，`Bitmap` 类，114

`SizeF` 结构

`SetStyle` 方法，`Form` 类



`converting into Size structure`，36

`enabling double buffering`，126

`skewing images`，118–119

`SetTabStops` 方法，`StringFormat` 类，81

`DrawImage` 方法，118

`Shear` 方法，`Matrix` 类，199

`Sleep` 方法，`Thread` 类

`shearing transformations`，198–200

`sliding scroll bars`，359

`transformation types`，GDI+，185

`smooth scrolling`，355

`ShouldSerializeNumberRange` 方法

`slide` 方法

`NumberTextBoxA` 控件，317

`wiggle-the-mouse` bug，402

`ShouldSerializeXyx` 方法

`smooth scrolling`，355–363

`building custom controls with default`

`adjusting scroll bars`，359

`property values`，267

`choosing alternative scrolling techniques`，

`creating focusable control`，274

`ShowDialog` 方法

`creating SmoothScrollableControl`，355–358

`IWindowsFormsEditorService` 接口，

`handling scrolling events`，361

`resizing event handler`，362

`PageSetupDialog` 类，207，211

`sliding scroll bars`，359

`PrintDialog` 类，212

`testing SmoothScrollableControl`，363

`PrintPreviewDialog` 类，206

`writing Paint event handler`，358–362

`ShowKeyboardCues` 属性，`Control` 类

`SmoothingMode` 属性，`Graphics` 类

`painting focusable control`，276

`anti-aliasing`，31

`SimpleBlankControl` 自定义控件

`SmoothScrollableControl`

`building SimpleBlankControl`，336

`creating`，355–358

`building SimpleBlankControlDesigner`，

`testing`，363

336–337

`SolidBrush` 类，49

`implementing custom designer`，336–338

`source rectangle`

`testing`，337

`cropping images`，118

`SimpleCustomControl` 项目

`DrawImage` 方法，113

`creating simple custom control`，255–257

`SourceCopy`/`SourceOver` 值，

`customizing toolbox`，258–259

`CompositingMode` 属性

`testing simple custom control`，257–258

`working with alpha in images`，127

**442**

■索引

`Square` 线帽，46

`System.Drawing.Printing` 命名空间，5

`SquareAnchor` 线帽，46

`printing classes`，204

`SRCAND` 操作，`BitBlt`，385

`System.Drawing.Text` 命名空间，5

`SRCCOPY` 操作，`BitBlt`，385

`System.Windows.Forms` 命名空间

`using BitBlt` 方法，386

`printing classes`，204

`SRCERASE` 操作，`BitBlt`，385

`SystemColors` 类

`SRCINVERT` 操作，`BitBlt`，385

`Control` 属性，244

`SRCPAINT` 操作，`BitBlt`，385

`ControlDark` 属性，244

`startAutoDrag` 方法

`ControlDarkDark` 属性，244

`wiggle-the-mouse` bug，404

`ControlLight` 属性，244

`StartCap` 属性，`Pen` 类，39

`ControlLightLight` 属性，244

`arrowheads and line caps`，46

`GraphicsOM` 类创建 3D 效果，

`StartFigure` 方法，`GraphicsPath` 类，148

244–245

`composing GraphicsPath` 路径，142

`properties for 3D effect`，244

`StartingDisplayPoint` 属性

`SystemDefault` 值

`composite properties`，265

`text rendering hints`，93

`creating custom control with properties`，

■**T**

`expanding composite properties`，305

`tabs`

`state management`

`mixing tabs (\t) and newlines (\n)`，82–83

`benefits of GDI+`，4

`setting tab stops`，81–84

`changing control’s state`，177

`simulating right-justified tab stops`，83–84

`clipping tips`，180

`TestCustomControlWithProperties`，264–265

`components`，252

`TestDataButtons`

`invalidating window forcing repainting`，

`testing composite custom controls`，

297–298

`stem-widths`

`TestFocusableControl`，280，282

`adjusting`，93

`TestNumberTextBox`

`text rendering hints`，93

`testing derived custom control`，292，294

`stopAutoDrag` 方法

`TestSimpleCustomControl`，257–258

`wiggle-the-mouse` bug，404

`text`

`straight line figures`

`controlling quality of text`，93–97

`GraphicsPath` 类，145–146

`adjusting stem-widths`，93

`StringFormat` 类

`setting anti-aliasing method`，94–97

`drawing vertically oriented text`，79

`drawing basic text`，71–73

`HotkeyPrefix` 属性，276

`drawing text in bounding rectangle`，71–72

`LineAlignment` 属性，276

`formatting text`，73–85

`painting focusable control`，276

`aligning text horizontally and vertically`，

`SetTabStops` 方法，81

78–79

`strings`

`controlling number of lines at runtime`，

`DrawString` 方法，24

76–77

`measuring strings`，72

`displaying text using brush`，84–85

`storing text string`，66

`drawing multiline text`，75–78

`styles`

`drawing vertically oriented text`，79–80

`setting font styles`，74–75

`inserting explicit line breaks`，77

`SurroundColors` 属性，

`mixing tabs (\t) and newlines (\n)`，

`PathGradientBrush` 类，60

82–83

`System.dll` 库

`preventing text wrapping`，77–78

`verifying library referenced`，411



## 索引

### A

`设置字体样式`, 74–75

`System.Drawing` 命名空间

`设置制表位`, 81–84

`简要说明`, 5

`设置文本对齐方式`, 78–79

`字体类`, 67

`模拟右对齐制表位`,

`属性`, 409

83–84

`System.Drawing.Design` 命名空间, 5

`文本与字体概述`, 65–67

`System.Drawing.Drawing2D` 命名空间, 5

`存储文本字符串`, 66

`System.Drawing.Imaging` 命名空间, 5

`从右到左的文本`, 73

**443**

`绘制文本的单位`, 220

`累积/非累积`, 189–191

`使用字体度量进行文本定位`,

`自定义控件`, 201

86–93

`浮点坐标`, GDI+, 37

`自动换行`, 75

`Graphics` 类, 24

`文本换行`, 76

`矩阵`, 195–197

`Text` 命名空间, 5

`应用顺序`, 192

`文本渲染`, 65–67

`页面变换`, 185

`提示`, 93

`反射变换`, 197–198

`文本绘制功能`, GDI+, 3

`旋转变换`, 184, 191–192

`TextBox` 控件

`缩放变换`, 184, 187–188

*另请参阅* `NumberTextBox` 控件

`错切变换`, 185, 198–200

从现有控件创建自定义控件, 287–292

`变换类型`, 183–185

从现有控件派生, 287

`平移变换`, 184, 188–189

测试派生的自定义控件, 292–294

`全局变换`, 185, 186–200

`TextColor` 属性, 261, 265

`Translate` 方法, `Region` 类, 154

`TextFont` 属性, 261, 265

`TranslateClip` 方法, `Graphics` 类, 164

`TextOrientation` 属性, 261, 265

`TranslateTransform` 方法, `Graphics` 类,

`TextRenderingHint` 属性, `Graphics` 类

抗锯齿, 97

在视口中绘制, 350

控制文本质量, 93

处理滚动，控件不支持,

`TextureBrush` 类, 49–55

默认平铺行为, 51

`平移变换`, 188–189

重叠形状, 51

包含平移的复合变换, 192

指定图像属性, 54

创建虚拟空间, 189

使用平铺效果, 52

`变换类型`, GDI+, 184

使用图像中的选定区域作为图块, 51

`全局变换`, 189

`WrapMode` 属性, 52

`透明度`

三维图形

Alpha 分量, `Color` 结构, 17

绘制到 `Bitmap` 对象的优势,

半透明绘制的形状, 17, 18

处理图像中的 Alpha, 126

`ThreeDStyle` 枚举, 245

`Triangle` 线帽, 46

缩略图

真彩色系统

`GetThumbnailImage` 方法, 121

绘图表面的颜色支持, 14

获取图像缩略图, 121–122

`TrueType` 字体, 66

缩放时的性能, 113

`Truncate` 方法, `Point` 结构, 35

TIFF（标签图像文件格式）, 105

`try...finally` 块

`Tile` 值, `WrapMode` 属性, 52, 53

命中测试, 375

`TileFlipX` 值, `WrapMode` 属性, 53

类型库

`TileFlipXY` 值, `WrapMode` 属性, 54

添加引用, 410

`TileFlipY` 值, `WrapMode` 属性, 53, 54

`TypeConverter` 类

平铺

*另请参阅* `NumberRangeConverter` 类

抗锯齿与平铺, 55

`CanConvertFrom` 方法, 312, 313

使用画笔实现不同效果, 52

`CanConvertTo` 方法, 312, 314

使用图像中的选定区域作为图块, 51

`ConvertFrom` 方法, 313

`工具箱`

`ConvertTo` 方法, 313, 314

构建自定义控件, 255

`CreateInstance` 方法, 316

自定义工具箱, 258–259

创建派生类, 312–316

工具, GDI+, 3

处理不可变类, 316

`Transform` 方法, `GraphicsPath` 类, 148

增强属性的设计时支持,

`Transform` 方法, `Region` 类, 154

304

`Transform` 属性, `Graphics` 类, 197

由 `TypeConverter` 实现的功能, 312, 344

变换, 183–201

`GetCreateInstanceSupported` 方法,

仿射变换, 187

裁剪失效与变换, 200, 201

实现子属性, 315

复合变换, 192–195

使属性可编辑, 309

坐标系, GDI+, 185–186

使用类型转换方法, 312–315

**444**

`TypeDescriptor` 类

`ValidationErrorMessage` 属性

`GetProperties` 方法, 315

从 `TextBox` 创建控件, 289

字体, 67, 100

`NumberTextBoxA` 控件, 317

矢量图形显示, 11–13

### U

描述, 12, 13

`UITypeEditor` 类

矢量图形示例, 12

创建下拉属性编辑器, 329

处理矢量图像, 104

创建模态对话框属性编辑器,

`Verbs` 属性, `ControlDesigner` 类, 337

322, 325

垂直滚动条

`EditValue` 方法, 325, 327, 332, 334



## 索引

### V

`handling scrolling events`，第 361 页

`GetEditorEditStyle` 方法，第 325 页

`VerticalFont` 参数

`GetEditStyle` 方法，第 332、333 页

`Font` 类构造函数，第 70 页

`UITypeEditorEditStyle` 方法，

垂直方向的文本

`NumberRangeEditor` 类，第 326 页

绘制，第 79–80 页

Unicode 字符编码系统

`VerticalResolution` 属性，`Bitmap` 类

字形与，第 66 页

检查图像尺寸/分辨率，第 111 页

存储文本字符串，第 66 页

视口

`Union` 方法

在视口中绘制，第 350–351 页

`Rectangle` 结构，第 36 页

滚动，第 350–351 页

`Union` 操作，`Region` 类，第 152–153 页

虚拟空间

度量单位

用于滚动的特性，第 363 页

使用英寸进行绘制，第 221–222 页

选择替代滚动技术，

`GraphicsUnit` 枚举，第 219 页

`PageUnit` 属性，第 98、219–221 页

描述，第 347 页

绘制与打印的比较，第 219 页

平滑滚动，第 355 页

创建平移变换，第 189 页

打印，第 218–222 页

`VirtualSpaceSize` 属性

打印示例，第 209 页

鼠标抖动 bug，第 397 页

用于绘制和填充的单位，第 220、221 页

可见空间，第 347 页

非托管代码，第 387 页

`VisibleClipBounds` 属性，`Graphics` 类

不安全代码，第 387 页

裁剪区域属性，第 164 页

`Update` 方法，`Form` 类，第 177 页

打印机度量，第 224、225 页

用户控件，第 254 页

Visual Studio .NET，第 328 页

`UserControl` 类

调试设计时代码，第 319–321 页

平滑滚动，第 356 页

设计时环境，第 2 页

`UserPaint` 值，`ControlStyles` 枚举

控件的设计时表示，

启用双缓冲，第 126 页

用户

在设计视图中编辑控件，第 306 页

用户更改打印度量，第 231 页

在属性窗口中编辑属性，

`using` 块，C#

第 304–306 页

优点和缺点，第 417 页

增强设计时支持，第 303–307 页

在其中创建多个对象，第 417 页

实现自定义设计器，第 335–344 页

`IDisposable` 接口等效代码，第 416 页

改进属性窗口中的编辑，

`using` 指令

第 308–319 页

组合 `GraphicsPath` 路径，第 141 页

对自定义控件的支持，第 7–8 页

使用 GDI+ 命名空间，第 408 页

`VScrollBar` 控件

`using` 关键字，C#，第 417 页

平滑滚动，第 356 页

### W

`Validating` 事件

`WaitCursor` 鼠标光标，第 369 页

添加 `NumberRangeDialog` 对话框，第 324 页

`Warp` 方法，`GraphicsPath` 类，第 148 页

从 `TextBox` 创建控件，第 288、292 页

Web 应用程序开发，第 2 页

创建 `NumberRangeDropDown`

Web Forms

控件，第 330 页

为其创建 `Graphics` 对象，第 22–23 页

`NumberTextBoxA` 控件，第 318 页

自定义控件，第 6 页

测试派生的自定义控件，第 292–294 页

Web 应用程序开发，第 2 页

`WHITENESS` 操作，`BitBlt`，第 385 页

`WM_CAPTURECHANGED` 事件

`Width` 属性，`Bitmap` 类

`CaptureChanged` 事件，第 381、382 页

检查图像尺寸/分辨率，第 111 页

`WndProc` 方法，`ControlDesigner` 类，

`Width` 属性，`Pen` 类，第 39、41、42、43 页

第 341、343、344 页

鼠标抖动 bug

自动换行

拖拽滚动，第 395–405 页

绘制多行文本，第 75 页

窗口装饰，第 18 页

世界坐标系，第 185 页

窗口句柄，第 382 页

失效，第 200 页

Windows 应用程序

度量单位，第 186 页

打印功能，第 203 页

世界变换，第 186、200 页

设置打印，第 208–209 页

坐标转换，第 185 页

将输出写入控制台窗口，第 411–413 页

平移变换，第 189 页

Windows Forms

`WrapMode` 属性，`TextureBrush` 类，

更改大小，第 19 页

`Clamp` 值，第 53 页

客户区和非客户区，第 18 页

`Tile` 值，第 52、53 页

客户端应用程序开发，第 2 页

`TileFlipX` 值，第 53 页

自定义控件，第 6、7 页

`TileFlipXY` 值，第 54 页

绘图表面，第 18–20、21 页

`TileFlipY` 值，第 53、54 页

焦点机制，第 270 页

文本换行，第 76 页

窗口各部分图示，第 19 页

在运行时，第 77 页

`System.Windows.Forms` 命名空间，第 204 页

防止文本换行，第 77–78 页

窗口装饰，第 18 页

Windows 图形设备接口

*参见* GDI；GDI+

### X

窗口过程 (`WndProc`)

x 高度

构建 `SimpleLineControlDesigner`，第 341 页

字体度量组成部分，第 87 页

Windows 编程

`Xor` 操作，`Region` 类，第 153 页

资源，第 415 页

资源内存，第 9 页
