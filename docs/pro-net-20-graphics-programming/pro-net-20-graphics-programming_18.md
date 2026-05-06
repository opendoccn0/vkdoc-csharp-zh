# 排版后的内容

对于填充操作，您使用`Brush`对象。`Brush`类本身是一个抽象类，它以五种特殊画笔类型的形式体现：`SolidBrush`、`TextureBrush`、`LinearGradientBrush`、`PathGradientBrush`和`HatchBrush`。我们了解了`TextureBrush`如何使用图像文件创建纹理效果，以及`LinearGradientBrush`和`PathGradientBrush`如何使用颜色渐变技术来实现其效果。

顺便提一下，您已经看到`Pen`类并不是唯一允许您绘制形状的类。

在学习`PathGradientBrush`的过程中，我们使用了`GraphicsPath`类。您将在第 6 章再次遇到`GraphicsPath`类。

您还了解到，您可以执行将画笔的视觉能力与钢笔的绘制能力相结合的单一操作。这为您提供了一种类似于用画笔绘制的技术。

`Pen`和`Brush`对象提供的基本功能集本身足以让您绘制出强大、有效的图形。但是，当您将这些功能与其他 GDI+功能结合使用时，效果会更好。在下一章中，您将了解如何使用文本和字体进一步增强您的图形效果。

## 第 4 章 文本与字体

很难想象有哪个应用程序不需要以某种格式呈现文本。

有些应用程序使用的文本不多，但大多数应用程序至少需要一些文本，即使只是在对话框中。如果您正在构建一个复杂的自定义控件——例如电子表格、树形控件或网络图——您对文本和字体的使用可能会非常广泛。因此，如果您要编写自定义控件，能够编写高效且有效的文本绘制代码非常重要。要做到这一点，您需要能够准确识别您希望自定义控件做什么，并且需要对 GDI+的文本渲染能力有很好的理解。

本章重点介绍 GDI+提供的文本渲染功能。在阅读这些选项时，请考虑哪些选项将帮助您实现自己应用程序的需求。以下是本章将涵盖的内容：

- 字体系列、字体样式、字体和文本的概述
- 绘制文本时如何指定坐标
- 文本格式化（包括水平和垂直居中、换行、垂直文本、制表位以及删除线和下划线等样式）
- 使用 GDI+画笔绘制文本
- 字体和文本的度量，包括高度和宽度
- 如何控制文本质量，重点介绍抗锯齿选项
- 在页面坐标系中指定字体大小

在本书的前面章节中，您已经顺便看到了一两个文本渲染的示例。本章不仅旨在巩固这些示例，还提供了对 GDI+中文本渲染艺术相关问题的更全面处理。

在我们深入探讨本章的各种示例和实际要点之前，让我们先澄清一些关于文本以及 GDI+如何处理文本的基础知识。

### 文本与字体概述

当我们谈论文本字符串时，我们实际上是在谈论一个有序的字符序列，它以某种方式在绘图表面上进行视觉呈现。这种表示涉及许多基本概念。因此，让我们首先识别这些概念以及它们之间的关系。这相当直接，但有助于为本章的其余部分奠定基础。

为了存储文本字符串，我们需要某种字符系统来表示该字符串。.NET Framework 使用*Unicode*字符编码系统存储所有文本字符串。Unicode 将每个字母数字字符、标点符号和符号（针对每种语言）映射到一个唯一的 16 位（2 字节）数字。（请注意，ASCII 字符表示方案是 7 位的，允许 128 个字符，而扩展 ASCII 方案是 8 位的，仅允许 256 个字符方案。）显然，Unicode 支持大量的字符，这就是为什么需要 16 位表示的原因。因此，有些人将 Unicode 称为*宽文本*。

> **注意** 在 Unicode 出现之前，有数百种不同的编码系统，仅欧洲字符集就有几种不同的编码系统。一个问题是，不同的系统使用不同的代码来表示相同的字符。这意味着任何文本字符串都需要进行系统间的转换，除非涉及的应用程序使用相同的系统。另一个问题是，一些旨在表示特定语言（如英语）字符的系统不支持完整的字符集。因此，拥有支持 Unicode 的应用程序有助于移植到欧洲语言。事实上，对于字符集更大的远东语言（如日语和中文），它也是必不可少的。

字符编码系统本身帮助我们区分字符集中的不同字符，但它并没有告诉我们这些字符看起来是什么样子。为此，我们需要字形和字体。*字形*是一个图形符号，它提供了字符的外观或轮廓。它是编码字符的图形表示。（*glyph*一词源自希腊语，意为*雕刻*。）*字体*是一组（Unicode）字符代码与一组字形之间的映射。因此，字体描述了集合中每个字符的外观。因此，我们通过一系列（Unicode）字符代码来描述*文本字符串*，并通过将字体应用于每个字符代码来描述该文本字符串的*视觉外观*。

Unicode 字符*不是*字形。它们仅提供语言中字符和符号的抽象编码。它们具有*预期*的外观，但没有*明确*的外观。我们需要一种字体，其中包含每个字符的轮廓或物理表示的描述，以提供一组我们可以绘制到绘图表面上的字形。

今天我们在 Windows 中使用的大多数字体都是*TrueType 字体*，它们遵循刚才描述的模型。TrueType 字体的字形轮廓是用数学方式描述的，因此可以缩放到任何大小。

几年前，*光栅字体*（有时称为*位图字体*）也很流行。光栅字体由每个字符的基于光栅的表示组成，用于几个预定的磅值。如果您想使用光栅字体绘制文本字符串，但希望以字体未提供的磅值绘制，渲染引擎会尝试从预定义的磅值中插值出一个表示，结果通常相当难看。

过去，从字形的数学轮廓描述到在基于光栅的显示器上渲染字形所需的计算对于当时的处理能力来说过于密集，因此，出于性能原因，我们倾向于使用光栅字体。然而，今天，我们的处理器已经足够强大来处理这种处理，因此 TrueType 字体被更普遍地使用，而光栅字体将像打孔卡一样被淘汰。

为了完成本节，让我们定义四个有用的术语及其相互关系：



-   *字形*（glyph）是对特定字体中某个字母、数字或其他符号轮廓的描述。10 磅 Times Roman Bold 字体中的字母 *E* 的轮廓就是一个字形的例子。
-   *字体*（font）是将一组字符映射到一组字形上的映射关系，因此它描述了字符应该呈现的样子。10 磅 Times Roman Bold 就是一个字体的例子。
-   *字型*（typeface）是一组字体的集合，这些字体外观相同但尺寸不同。Times Roman Bold 就是一个字型的例子。
-   *字体系列*（font family）是一组具有相似基本设计但风格存在特定差异的字型。与常规风格的差异通常包括粗体、斜体和粗斜体。Times Roman 就是一个字体系列的例子。

因此，字型是具有特定风格的字体系列的一个实例。字体是特定尺寸下字型的一个实例。字形是特定字符下字体的一个实例。

**注意** 在文字处理软件中，你通常会在指定字体样式的同一个对话框中看到下划线和删除线选项。然而，实现下划线和删除线这样的效果并不需要单独的字型。渲染引擎在绘制完文本后会绘制下划线或删除线，因此不需要新的字型。

理解了这些文本渲染的基本概念后，我们现在可以开始探讨它在 GDI+ 中是如何运作的。

### 在 GDI+ 中使用字体

为了处理字体，GDI+ 提供了 `FontFamily` 和 `Font` 类。这些类属于 `System.Drawing` 命名空间。

#### FontFamily 类

在 GDI+ 中，你使用 `FontFamily` 类的实例来表示一个字体系列——即一组具有相似基本设计但风格存在特定差异的字型。如前一节所述，风格上的差异通常仅限于粗体、斜体和粗斜体。例如，Arial 字体系列包含四种字型：

-   Arial Regular
-   Arial Bold
-   Arial Italic
-   Arial Bold Italic

你可以通过几种不同的方式构造一个 `FontFamily` 对象。例如，你可以将字体系列的名称指定为一个字符串，如下所示：`FontFamily ff = new FontFamily("Arial");`

或者，`FontFamily` 类提供了第二个构造函数，它接受一个来自 `GenericFontFamilies` 枚举（属于 `System.Drawing.Text` 命名空间）的值：`FontFamily ff = new FontFamily(GenericFontFamilies.Serif);` 当你使用这个构造函数的第二个重载时，你不需要按名称指定字体系列。相反，你告诉构造函数你想要的字体系列*类型*，然后它会提供一个满足你要求的字体系列。该枚举列出了三种基本的字体类型，如表 4-1 所示。当然，如果你使用这个构造函数，你会失去对具体使用哪种字体的一定控制。

**表 4-1.** *字体系列类型*

| 值 | 描述 |
| --- | --- |
| Monospace | 等宽字体系列是指所有字符宽度都相同的字体系列。Courier 就是一个等宽字体系列的例子。这种字体通常用于程序清单。 |
| Serif | *衬线*（serif）是一种装饰性的小线条，是对字符基本形式的点缀或装饰。Times Roman 是一个带有衬线的字体系列。 |
| SansSerif | 无衬线字体系列没有衬线。例子包括 Helvetica 和 Arial。 |

在设计专业控件时，你可能希望更具体地指定要使用的确切字体系列。在这种情况下，第一个构造函数是更合适的选择。例如，如果你正在开发一个单元格中包含文本的网格控件，你可能更倾向于使用像 Arial 这样的无衬线字体，因为它能给用户呈现更清晰的外观。然而，如果你正在开发一个向用户展示大量自动换行文本的自定义控件，你可能更倾向于使用像 Times New Roman 这样的字体，因为用户习惯于阅读大量使用衬线字体的自动换行文本。

如果你尝试使用用户系统上未安装的字体，Windows 会选择另一种字体。如果你想确保使用特定的字体，你应该将该字体与应用程序一起安装，并且在使用前需要验证该字体是否已安装。你可以使用 `InstalledFontCollection` 对象来做到这一点，你将在本章后面的“查找可用字体”部分看到这一点。

#### Font 类

一旦你创建了 `FontFamily` 对象，就可以用它来定义一个特定的 `Font` 对象：

```
FontFamily ff = new FontFamily("Arial");
Font f = new Font(ff, 12);
```

或者，你也可以通过在构造函数的第一个参数中指定字体系列的*名称*来直接定义字体：

```
Font f = new Font("Arial", 12);
```

如果你没有（或不想创建）一个 `FontFamily` 对象，可以使用这个构造函数。

请注意，如果你需要了解字体的详细度量尺寸（例如上升和下降，即字符分别向上和向下延伸超出基线的距离），此功能*仅*能通过 `FontFamily` 类获得。如果你不需要访问这些值，那么第二个构造函数就完全足够了。我们将在本章后面的“使用字体度量实现精确文本放置”部分回到字体度量的主题。

##### Font 类构造函数的重载

GDI+ 为 `Font` 类提供了相当多的不同重载构造函数。如你所见，你可以使用接受 `FontFamily` 对象或字体系列名称（作为字符串）的构造函数（但不能同时使用两者）。无论选择哪种方式，你还需要传入所需的字体大小。

无论你选择这些选项中的哪一个，GDI+ 还允许你根据需要进一步描述所需的字体。你可以指定字体样式和字体的度量单位。如果你决定需要以斜体绘制，可以在创建字体时指定。此外，另一个构造函数允许你从另一个 `Font` 对象创建一个 `Font` 对象，仅更改样式。

以下是提供的 `Font` 类构造函数的完整列表：

```
// 从另一个字体创建字体
public Font( Font, FontStyle);

// 通过 FontFamily 对象定义字体
public Font( FontFamily, Size);
public Font( FontFamily, Size, FontStyle);
public Font( FontFamily, Size, GraphicsUnit);
public Font( FontFamily, Size, FontStyle, GraphicsUnit);
public Font( FontFamily, Size, FontStyle, GraphicsUnit, GdiCharSet);
public Font( FontFamily, Size, FontStyle, GraphicsUnit, GdiCharSet, VerticalFont);

// 通过传递字体系列名称（字符串）定义字体
public Font( FamilyName, Size);
public Font( FamilyName, Size, FontStyle);
public Font( FamilyName, Size, GraphicsUnit);
public Font( FamilyName, Size, FontStyle, GraphicsUnit);
public Font( FamilyName, Size, FontStyle, GraphicsUnit, GdiCharSet);
public Font( FamilyName, Size, FontStyle, GraphicsUnit, GdiCharSet, VerticalFont);
```

表 4-2 总结了这些 `Font` 构造函数中使用的参数。

**表 4-2.** *Font 构造函数参数*

| 参数 | 描述 |
| --- | --- |
| Font | 允许你轻松创建一个新字体，该字体是现有字体的变体。 |
| Size | 一个整数，以 `GraphicsUnit` 为单位给出所构造字体的 em 尺寸。（字体的 *em 尺寸* 是一个与其高度成比例的度量。） |
| FontFamily | 一个现有的 `FontFamily` 对象（因此指定了所需字体的字体系列）。 |
| FamilyName | 包含字体系列名称的字符串。 |
| FontStyle | |



##### 字体样式

`允许你为字体指定多种样式之一。此参数的可能值为 Bold、Italic、Regular、Strikeout 和 Underline（这些是 FontStyle 枚举的值，属于 System.Drawing 命名空间）。你可以对此参数使用 OR 运算符来创建组合样式，例如粗斜体。`

##### GraphicsUnit

`指定用于 Size 参数的度量单位。字体的默认 GraphicsUnit 是 Point（1/72 英寸）。其他值包括 Display（1/96 英寸）、Document（1/300 英寸）、Inch、Millimeter 和 Pixel（这些是 GraphicsUnit 枚举的值，属于 System.Drawing 命名空间）。`

##### GdiCharSet

`一个字节，指定用于此字体的 GDI 字符集。使用 GDI（而非 GDI+）时，你可以使用多种字符集之一，包括 ANSI_CHARSET、GREEK_CHARSET 等。此选项的目的是向后兼容。如果你在应用程序中仅使用 Unicode，则无需使用此选项。`

##### VerticalFont

`一个布尔参数，指示新的 Font 对象是否派生自 GDI 垂直字体。垂直字体是一种允许你绘制垂直文本（即沿垂直线排列的文本）的字体。`

> **注意：** 为字体设置 `GraphicsUnit` 与为 `Graphics` 对象设置 `PageUnit` 是不同的，尽管两者都是 `GraphicsUnit` 类型。前者控制你指定字体大小的单位；后者控制绘图操作位置参数的单位。

如你所见，有许多 `Font` 构造函数。不过，选择适合你需求的构造函数应该相当容易。

##### 字体释放

`Font` 类与许多 GDI+ 类一样，实现了 `IDisposable` 接口，该接口包含 `Dispose` 方法。当你完全用完一个 `Font` 对象时，调用 `Dispose` 方法非常重要（或者将对 `Font` 的使用包装在 `using` 块中，以便在指定作用域结束时释放它）。

通常的规则适用：如果你创建了它，那么你必须销毁它。如需进一步了解，请阅读附录 C。

##### 默认字体

当你在屏幕上的绘图表面（例如 `Form` 对象）上绘图时，可以使用一个默认的 `Font` 对象。你无需创建或释放它；你可以从窗体的 `Font` 属性中获取它。以下代码演示了此默认 `Font` 对象的使用：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.DrawString("Hello World", this.Font, Brushes.Black, 0, 0);
}
```

`DrawString` 方法调用期望在其第二个参数中指定一个 `Font` 对象。在这里，我们使用表达式 `this.Font` 指定了窗体本身的 `Font` 属性。该字体是窗口的默认字体，并且与按钮使用的字体相同（除非你显式更改了按钮的字体）。

在构建自定义控件时，如果可能，使用 `Form` 对象的 `Font` 属性而不是创建自己的 `Font` 对象有三个充分的理由：

- 它很方便。你无需创建或释放此 `Font` 对象。
- 使用此字体编写的文本将与按钮、文本框、单选按钮等的文本匹配。
- 当本地化应用程序执行时，`Font` 属性将设置为适合本地用户界面区域性的字体。

### 绘制基本文本

在绘图表面上绘制文本的最简单方法是使用 `Graphics` 对象的 `DrawString` 方法，该方法将文本绘制到绘图表面上的特定位置。你刚刚在上一节的“Hello World”示例中看到了一个例子。在这种情况下，我们通过提供 X 和 Y 坐标来指定文本的位置，以便将文本放置在表面上的位置 (0, 0)：

```csharp
g.DrawString("Hello World", this.Font, Brushes.Black, 0, 0);
```

### 在边界矩形中绘制文本

`DrawString` 方法的另一个重载接受一个 `RectangleF` 结构作为参数，并将其用作要绘制文本的边界框：

```csharp
Graphics g = e.Graphics;
RectangleF drawRect = new RectangleF(150.0f, 150.0f, 200.0f, 50.0f);
g.DrawString("Hello World", this.Font, Brushes.Black, drawRect);
```

请注意，当你定义此矩形的高度时，需要注意字体的 `Height` 属性（特别是用于表示字体高度和矩形高度的单位），以便文本能够适合矩形。在示例中，矩形高度为 200 像素。矩形大小以 `Graphics` 类的 `PageUnit` 表示，而 `Font` 对象的 `Height` 属性以当前图形单位给出。这两个单位的默认设置都是像素，这使得比较字体和矩形的相对高度变得容易。如果你更改了其中一个单位（例如，通过将 `Graphics.PageUnit` 属性设置为 `GraphicsUnit.Inch`），比较就会变得复杂得多。

### 测量字符串

计算以给定字体呈现的给定文本字符串的高度和宽度的一种更简单的方法是使用 `MeasureString` 方法。此方法返回一个 `Size` 对象，其尺寸以当前图形单位表示。稍后你将看到一个示例。

实际上，要绘制的字符串的像素宽度是三个参数的函数：文本字符串、字体和绘图表面。默认情况下，在测量字符串长度时，GDI+ 会额外增加 1/6 em 的长度。这样做是为了给悬垂字形（例如斜体字母 *f*）留出空间。此外，宽度计算算法还会为所谓的*网格拟合*增加空间。这考虑了当你获取字形轮廓的数学描述并将其映射到基于光栅的绘图表面时发生的微小宽度变化。（我们将在本章后面的“使用字体度量实现精确文本放置”部分详细讨论 em 和其他用于测量字体的度量单位。）很多时候，在测量字符串时，你不希望 GDI+ 增加任何额外长度。

在某些自定义控件中，你可能对文本的绘制位置以及绘制文本的精确度量非常挑剔。在这种情况下，你不希望 GDI+ 增加额外长度；相反，你希望精确测量文本。

你可以使用 `StringFormat` 类指示 GDI+ 以特殊方式处理文本。你可以通过使用 `StringFormat.GenericTypography` 静态属性获取的特殊 `StringFormat` 对象，告诉 GDI+ 不要添加额外的 1/6 em 空间。让我们看一个例子：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    FontFamily ff = new FontFamily("Times New Roman");
    Font f = new Font(ff, 12);
    String s = "Height: " + f.Height;
    SizeF sf = g.MeasureString(s, f, Int32.MaxValue,
        StringFormat.GenericTypographic);
    RectangleF r = new RectangleF(0, 0, sf.Width, f.Height);
    g.DrawRectangle(Pens.Black, r.Left, r.Top, r.Width, r.Height);
    g.DrawString(s, f, Brushes.Black, r, StringFormat.GenericTypographic);
    f.Dispose();
}
```

![Image 45](img/index-92_1.png)

此代码从 `Font` 对象的 `Height` 属性获取要显示的文本的高度。它还获取字符串的包含矩形的高度和宽度，该矩形作为 `SizeF` 对象返回。然后，它创建并绘制一个矩形，其宽度由边界 `SizeF` 对象 (`sf.Width`) 的宽度给出，其高度由字体高度 `f.Height` 给出。接下来，我们使用 `DrawString` 方法在边界矩形 `r` 内使用字体 `f` 绘制文本字符串 `s`。



运行示例后，您应看到如图 4-1 所示的结果。该矩形高度为 19 像素，这意味着在使用默认坐标系时，GDI+将在垂直方向上绘制 20 个像素。矩形的左上角位于绘图表面的坐标(0, 0)处。

**图 4-1.** *Height 属性为 19 的字体*

> **注意** 并非所有图形工具包都通过矩形的左上角来指定位置。包括 GDI（但不包括 GDI+）在内的一些工具包，会指定基线左端的一个点作为位置。（字体的基线是指位于大多数字符底部下方的线条。）因此，在这方面，GDI+与 GDI 有所不同。

### 绘制从右向左排列的文本

上一节演示的技术在从左向右绘制文本时效果良好。然而，当需要从右向左绘制字符串时，例如显示阿拉伯语、希伯来语以及其他从右向左阅读的语言文本时，拼接多行文本并多次调用`DrawString`方法并非最佳方案。

对于包含从右向左格式（或混合从右向左与从左向右格式）的语言，其字符串绘制规则由 Unicode 定义，且相当复杂。好消息是，您无需担心这些规则，因为您可以完全交由 GDI+自动处理。如果您处理的是从右向左格式的文本字符串，最佳方法是先组装好*完整*的 Unicode 字符串，然后通过单次调用`DrawString`方法来绘制该字符串。

### 格式化文本

如测量字符串部分所述，`StringFormat`类允许您指定处理文本的特殊方式。使用此类，您可以轻松实现许多其他常见效果，例如：

-   更改字符本身的外观（通过设置为常规、粗体、斜体、粗斜体，或添加下划线、删除线等效果）。
-   绘制较长的文本字符串，并控制此类字符串的换行方式。
-   控制文本的定位特性；例如，在矩形内水平或垂直居中文本。
-   绘制垂直方向的文本（这对于表格、图表和条形图的标签特别有用）。
-   使用制表技术创建文本列。
-   通过使用画笔绘制文本来创建精细的效果。

在本节中，您将看到 GDI+如何使这些功能可用。

#### 设置字体样式

格式化文本最简单的方法（可能也是您最常用的方法）就是在创建`Font`对象时直接设置字体样式。字体样式的五个基本选项是`Bold`、`Italic`、`Regular`、`Strikeout`和`Underline`。您可以使用布尔 OR（或`|`）将这些值组合起来，获得组合样式，例如粗斜体或粗体删除线。

以下是一个演示此基本概念的简单示例：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 创建一些 Font 对象
    Font font = new Font("Times New Roman", 12, FontStyle.Regular);
    Font bfont = new Font("Times New Roman", 12, FontStyle.Bold);
    Font ifont = new Font("Times New Roman", 12, FontStyle.Italic);
    Font bifont = new Font("Times New Roman", 12,
        FontStyle.Bold | FontStyle.Italic);
    Font sfont = new Font("Times New Roman", 12, FontStyle.Strikeout);
    Font ufont = new Font("Times New Roman", 12, FontStyle.Underline);
    Font bsfont = new Font("Times New Roman", 12,
        FontStyle.Bold | FontStyle.Strikeout);

    int h = font.Height;

    // 使用每个 Font 对象绘制一行文本
    g.DrawString("Regular", font, Brushes.Black, 0, 0);
    g.DrawString("Bold", bfont, Brushes.Black, 0, h);
    g.DrawString("Italic", ifont, Brushes.Black, 0, h*2);
    g.DrawString("Bold-Italic", bifont, Brushes.Black, 0, h*3);
    g.DrawString("Strikeout", sfont, Brushes.Black, 0, h*4);
    g.DrawString("Underline", ufont, Brushes.Black, 0, h*5);
    g.DrawString("Bold & Strikeout", bsfont, Brushes.Black, 0, h*6);

    // 最后，释放所有 Font 对象
    font.Dispose();
    bfont.Dispose();
    ifont.Dispose();
    bifont.Dispose();
    sfont.Dispose();
    ufont.Dispose();
    bsfont.Dispose();
}
```

该示例创建了七个`Font`对象（每个对象代表相同的字体，但使用不同的样式），然后使用每种字体写入一行文本。我们使用了`FontStyle`枚举（属于`System.Drawing`命名空间）来实现这一点。运行示例时，您将看到各种样式，如图 4-2 所示。

**图 4-2.** *字体的各种样式*

#### 绘制多行文本

在其他一些工具包中，绘制多行文本的过程相当复杂。首先，您需要计算不同子字符串的像素宽度，以确定在单词之间何处换行，然后绘制每个后续子字符串，并将其放置在精确的位置。在 GDI+中，这些都不需要。您可以使用自动换行轻松绘制多行文本。您需要做的只是调用`DrawString`方法，并传入一个宽度小于文本字符串宽度、高度足以容纳多行文本的矩形。

以下是绘制多行文本的示例：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 声明一个长文本字符串
    String s = "This string is long enough to wrap. ";
    s += "With a 200px-width rectangle, and a 12pt font, ";
    s += "it requires six lines to display the string in its entirety.";

    // 声明一个 Font 对象和一个 Rectangle 对象
    Font f = new Font("Arial", 12);
    Rectangle r = new Rectangle(20, 20, 200, f.Height*6);

    // 绘制矩形
    // 同时绘制字符串，使用矩形作为边界框
    g.DrawRectangle(Pens.Black, r);
    g.DrawString(s, f, Brushes.Black, r);

    f.Dispose();
}
```

此代码的结果如图 4-3 所示。

**图 4-3.** *文本换行*

##### 在运行时控制行数

前面的示例使用了一个宽度为 200 像素的矩形，您可以通过实验验证该矩形是否足够宽，能够将整个字符串容纳在六行内。但是，如果在设计时您不知道要绘制的文本字符串呢？在这种情况下，您当然不知道字符串的长度，因此也就不知道矩形`r`是否足够大。解决方案是使用`MeasureString`方法计算一个`Size`对象，其尺寸反映了字符串的长度和任何宽度限制，然后使用该`Size`对象设置矩形的宽度和高度。

在以下示例中，我们将使用此技术将一些文本绘制到一个宽度不得超过 150 像素、但可以包含所需任意行数的矩形中：

```csharp
// 声明一个长文本字符串
String s = "This string is long enough to wrap. ";
s += "We'll use a 12pt font, and assume ";
s += "the text string must fit into a width of 150 pixels. ";

// 声明一个 Font 对象和一个 Rectangle 对象
Font f = new Font("Arial", 12);
SizeF sf = g.MeasureString(s, f, 150);
RectangleF rf = new RectangleF(20, 20, sf.Width, sf.Height);

// 绘制矩形
// 同时绘制字符串，使用矩形作为边界框
g.DrawRectangle(Pens.Black, rf.Left, rf.Top, rf.Width, rf.Height);
g.DrawString(s, f, Brushes.Black, rf);
```



在此示例中，GDI+ 在运行时计算出该字符串需要七行，如图 4-4 所示。

**图 4-4.** *运行时自动换行*

#### 插入显式换行符

如果需要，你可以通过在文本中适当位置插入换行符（`\n`）来显式控制文本字符串的换行位置。例如，假设我们将上述代码修改如下：

```
String s = "This string is long enough\n to wrap. ";
```

现在，代码将在单词 *enough* 之后强制换行。

#### 禁止文本换行

你也可以通过创建 `StringFormat` 对象，将其 `FormatFlags` 属性设置为 `StringFormatFlags.NoWrap`，然后将该 `StringFormat` 对象传递给 `DrawString` 方法来*禁止*文本换行。示例如下：

```
// 声明一个长文本字符串
String s = "This string is long enough to wrap. ";

// 声明一个 Font 对象和一个 Rectangle 对象
Font f = new Font("Arial", 12);
Rectangle r = new Rectangle(20, 20, 150, f.Height*4);
```

![图 49](img/index-97_1.png)

**78**

第 4 章 ■ 文本与字体

```
// 声明 StringFormat 对象，并设置 FormatFlags 属性
StringFormat sf = new StringFormat();
sf.FormatFlags = StringFormatFlags.NoWrap;

// 绘制矩形
// 同时使用矩形作为边界框绘制字符串
g.DrawRectangle(Pens.Black, r);
g.DrawString(s, f, Brushes.Black, r, sf);

f.Dispose();
```

值 `StringFormatFlags.NoWrap` 属于 `StringFormatFlags` 枚举，该枚举是 `System.Drawing` 命名空间的一部分。运行此代码时，文本不会换行，而是消失在矩形的右边缘之外，如图 4-5 所示。

**图 4-5.** *使用 NoWrap 绘制的文本*

#### 水平和垂直居中文本

在前面的示例中，文本（默认情况下）*水平对齐*为与包含矩形的左边缘齐平。但当然，你可能并不总是希望这种对齐方式。你可能希望文本居中对齐或与右边缘齐平。

事实上，在这些示例中，文本（默认情况下）也*垂直对齐*为与顶部边缘齐平。这一点并不明显，因为在所有这些示例中，包含矩形的大小刚好能完全容纳文本。但如果矩形中有更多空间，你可能也希望垂直对齐文本，使其居中或靠近底部边缘。

##### 设置文本对齐方式

要设置文本对齐方式，你可以再次利用 `StringFormat` 对象的特性。这次，将其 `Alignment` 和 `LineAlignment` 属性设置为适当的值，然后将其传递给 `DrawString` 方法。

在以下示例中，我们将文本放置在一个有大量额外空白的大矩形中，并水平和垂直居中文本。

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
```

![图 50](img/index-98_1.png)

第 4 章 ■ 文本与字体

**79**

```
    // 创建一个文本字符串、一个 Font 对象和一个 StringFormat 对象
    String s = "This is a long string that will wrap. ";
    s += "It will be centered both vertically and horizontally.";
    Font f = new Font("Arial", 12);
    StringFormat sf = new StringFormat();

    // 水平和垂直居中每一行文本
    sf.Alignment = StringAlignment.Center; // 水平对齐
    sf.LineAlignment = StringAlignment.Center; // 垂直对齐

    // 绘制一个矩形和文本字符串
    Rectangle r = new Rectangle(10, 10, 300, f.Height*4);
    g.DrawRectangle(Pens.Black, r);
    g.DrawString(s, f, Brushes.Black, r, sf);

    f.Dispose();
}
```

文本格式如图 4-6 所示。

**图 4-6.** *居中文本*

#### 绘制垂直文本

你可以通过两种方式绘制*垂直方向的文本*。一种方法是定义一些水平方向的文本（例如前面任何示例中的文本），然后通过旋转 90 度来变换坐标空间。我们在此不讨论这种技术；将在第 8 章中与其他变换技术一起介绍。

第二种更简单的绘制垂直文本的方法是创建一个*专门*用于绘制垂直文本的 `StringFormat` 对象。与变换技术相比，这种技术的一个明显优势是它不会改变整个坐标系统的方向！当然，有时你确实需要改变坐标系统的方向。例如，如果你想将整个文档向右旋转 90 度进行绘制，那么使用 `StringFormat` 对象来旋转文本就不合适了。

要绘制垂直文本，请使用 `StringFormat` 类构造函数的一个重载，传递值 `DirectionVertical`（来自 `StringFormatFlags` 枚举，该枚举属于 `System.Drawing` 命名空间）。以下代码演示了以这种方式绘制垂直文本：

![图 51](img/index-99_1.png)

**80**

第 4 章 ■ 文本与字体

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 创建一个文本字符串、一个 Font 对象和一个 StringFormat 对象
    String s = "Accrington Stanley";
    StringFormat sf = new StringFormat(StringFormatFlags.DirectionVertical);
    Font f = new Font("Times New Roman", 14);

    // 计算文本字符串包含矩形的大小
    SizeF sizef = g.MeasureString(s, f, Int32.MaxValue, sf);

    // 创建并绘制矩形
    // 同时绘制文本字符串（使用 StringFormat 对象）
    RectangleF rf = new RectangleF(20, 20, sizef.Width, sizef.Height);
    g.DrawRectangle(Pens.Black, rf.Left, rf.Top, rf.Width, rf.Height);
    g.DrawString(s, f, Brushes.Black, rf, sf);

    f.Dispose();
}
```

在此代码中，我们调用了 `MeasureString` 方法的一个版本，该版本期望将 `StringFormat` 对象作为第四个参数传递。生成的 `Size` 对象的尺寸考虑到了我们计划垂直定向文本这一事实。在这种情况下，`Size` 对象的高度远大于宽度。因此，我们可以显式地使用这些尺寸——`sizef.Width` 和 `sizef.Height`——来设置绘制文本字符串的矩形的宽度和高度。图 4-7 显示了生成的垂直文本。

**图 4-7.** *垂直绘制的文本*

虽然这种绘制垂直文本的技术比应用旋转变换更容易，但灵活性也较差。如果使用旋转变换，你可以自由地以*任意*角度绘制文本。此处显示的技术只允许你将文本垂直向下定向（顺时针旋转 90 度）。

第 4 章 ■ 文本与字体

**81**

#### 设置制表位

GDI+ 文本字符串格式化系统的一个特别好的特性是其实现*制表位*的方式。如果你想使用制表位，首先需要设置它们。你可以使用 `StringFormat` 对象的 `SetTabStops` 方法来实现。设置好制表位后，你可以通过在文本字符串中包含制表符（`\t`）来在要绘制的文本中使用制表位，然后将文本字符串和 `StringFormat` 对象传递给 `Graphics.DrawString` 方法。

在以下示例中，我们将使用一组四个制表位来创建具有四列表格的效果。

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 创建几个 Font 对象
    Font f = new Font("Times New Roman", 12);
    Font bf = new Font(f, FontStyle.Bold);

    // 创建一个 StringFormat 对象，并设置制表位（以像素为单位）
    StringFormat sf = new StringFormat();
    float[] ts = {10.0f, 70.0f, 100.0f, 90.0f };
    sf.SetTabStops(0.0f, ts);
```

```csharp
// 创建一些文本字符串

// 这些行中的 \t 转义序列指定了制表符
string s1 = "\t 姓名\t 发色\t 眼睛颜色\t 身高";
string s2 = "\tBob\t 棕色\t 棕色\t175cm";

// 使用文本字符串、字体、StringFormat 等
// 来绘制文本字符串

g.DrawString(s1, bf, Brushes.Black, 20, 20, sf);

g.DrawString(s2, f, Brushes.Blue, 20, 20 + bf.Height, sf);
f.Dispose();

bf.Dispose();
```

在此处高亮显示的前几行中，我们创建了一个 `StringFormat` 对象和一个包含四个浮点值的数组，并将该数组赋值给 `StringFormat` 对象的 `SetTabStops` 属性。该数组表示我们要设置的制表位数量以及每个制表位的宽度。因此，第一个制表位距离包含矩形的左侧 10 像素；第二个制表位在此基础上再向右 70 像素；第三个制表位再向右 100 像素；第四个制表位再向右 90 像素。因此，第一个制表位的位置是相对于矩形左边缘的，而后续每个制表位的位置都是相对于前一个制表位的。

![图 52](img/index-101_1.png)

**82**

第 4 章 ■ 文本与字体

> **注意** 在此示例中，指定的制表位宽度将以像素为单位进行测量。GDI+ 使用为 `Graphics` 对象的 `PageUnit` 属性设置的任何单位。在本例中，使用的是默认单位，即像素。你将在本章后面的“绘制与设备无关的图形”部分中了解 `PageUnit` 属性。

设置好制表位位置后，你只需使用它们即可。为此，创建一些包含 `\t` 转义序列的文本行，并绘制它们（使用 `Graphics.DrawString` 方法并指定你的 `StringFormat` 对象）。结果如图 4-8 所示。

**图 4-8.** *带制表符的文本*

在此示例中，我们的第一个制表位是一个 10 像素的制表位，我们在每个文本字符串的开头放置了一个 `\t`。其效果是在表格的左端创建一个空白的 10 像素列。

#### 混合使用 `	` 和 `
`

你也可以在文本中放入换行符（`\n`），从而绘制由制表位分隔的多行文本。以下是一个示例：

```csharp
// 创建一些文本字符串

// 这些行中的 \t 转义序列指定了制表符
string s1 = "\t 姓名\t 发色\t 眼睛颜色\t 身高";
string s2 = "\tBob\t 棕色\t 棕色\t175cm";

string s3 =
    "\tMary\t 金色\t 淡褐色\t161cm\n\tBill\t 黑色\t 蓝色\t168cm";

// 使用文本字符串、字体、StringFormat 等
// 来绘制文本字符串

g.DrawString(s1, bf, Brushes.Black, 20, 20, sf);

g.DrawString(s2, f, Brushes.Blue, 20, 20 + bf.Height, sf);
g.DrawString(s3, f, Brushes.Blue, 20,
    20 + bf.Height + f.Height, sf);
```

这会产生如图 4-9 所示的结果。

![图 53](img/index-102_1.png)

第 4 章 ■ 文本与字体

**83**

**图 4-9.** *多行带制表符的文本*

#### 模拟右对齐制表位

GDI+ 没有任何用于创建居中或右对齐制表位的功能。但是，如果你使用固定宽度（等宽）字体，则可以通过使用 `String.Format` 方法在使用 `DrawString` 方法绘制的字符串内将文本右对齐，从而模拟右对齐制表位。在此示例中，我们正是这样做的：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    Font f = new Font("Courier New", 12);
    Font bf = new Font(f, FontStyle.Bold);

    // 创建一个 StringFormat 对象，并设置制表位（以像素为单位）
    StringFormat sf = new StringFormat();
    float[] ts = { 100.0f, 100.0f, 90.0f };
    sf.SetTabStops(0.0f, ts);

    // 创建一个字符串，描述应如何格式化指定的值
    string fs = "{0}\t{1,8}\t{2,8}\t{3,8}";

    // 创建一些格式化的文本字符串
    string s1 = String.Format(fs, "月份", "收入", "支出", "利润");
    string s2 = String.Format(fs, "一月",
        "900.00", "1050.00", "-150.00");
    string s3 = String.Format(fs, "二月",
        "1100.00", "990.00", "110.00");

    // 绘制文本字符串
    g.DrawString(s1, bf, Brushes.Black, 20, 20, sf);
```


```csharp
g.DrawString(s2, f, Brushes.Blue, 20, 20 + bf.Height, sf);
g.DrawString(s3, f, Brushes.Blue, 20, 20 + bf.Height + f.Height, sf);
```

![Image 54](img/index-103_1.png)

**84** 第 4 章 ■ 文本与字体

```csharp
f.Dispose();
bf.Dispose();
```

我们在此处选择的等宽字体是 Courier New。我们还设置了三个制表位（宽度分别为 100、100 和 90 像素）。然后，我们创建了一个“模板”格式字符串 `fs`，用于描述每个字符串的格式化方式。该格式字符串的值为 `{0}\t{1,8}\t{2,8}\t{3,8}`。这看起来有些复杂，但很容易理解。`{}` 括号中的每个表达式都代表一个值。`\t` 字符表示我们使用制表位的位置。因此，我们绘制的每个文本字符串将由四个值组成，并由三个制表位分隔。

那么，这些值是什么呢？我们在后续几行定义的字符串中，使用 `String.Format` 方法来指定它们。此方法需要一个格式字符串和一个值列表。这些值使用从零开始的索引（0、1、2、3）进行索引。当我们绘制字符串时，将第零个值放在 `{0}` 的位置，第一个值放在 `{1,8}` 的位置，依此类推，得到类似这样的结果：

`Month\tRevenue\tExpense\tProfit`

`{}` 括号表达式中的第二个值（如果存在）是一个整数，用于指示该值应左对齐还是右对齐，以及该值的字符宽度。如果该值太小，则会用空格填充。如果该值为正，则右对齐。如果该值为负或不存在，则左对齐。在本例中，我们得到一列左对齐和三列右对齐，宽度均为八个字符：`Month \t Revenue\t Expense\t Profit`

结果如图 4-10 所示。

**图 4-10.** *右对齐的制表位文本*

如果你想使用非等宽字体实现这种对齐方式，则需要计算文本子字符串的位置，并自行绘制这些子字符串。或者，你也可以使用 `DataGrid` 或其他更高级的控件。

### 使用画笔显示文本

到目前为止，你已经看到了使用黑色画笔绘制文本字符串的示例。但是，你可以使用*任何*类型的自定义或预构建的 `Brush` 对象，包括第 3 章中描述的任何 `Brush` 对象。请考虑以下示例：

![Image 55](img/index-104_1.png)

**85** 第 4 章 ■ 文本与字体

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    Font f = new Font("Times New Roman", 48, FontStyle.Bold);
    HatchBrush hb = new HatchBrush(HatchStyle.Cross,
        Color.White, Color.Black);
    g.DrawString("Crazy Crosshatch", f, hb, 0, 0);
    f.Dispose();
}
```

此示例创建了一个 `HatchBrush`，然后使用该画笔绘制文本。（如果你尝试运行，请不要忘记 `HatchBrush` 类位于 `System.Drawing.Drawing2D` 命名空间中。）运行时，输出结果如图 4-11 所示。

**图 4-11.** *使用交叉阴影画笔绘制的文本*

### 查找可用字体

你可能希望能够找出本地计算机上安装了哪些字体。实际上，如果你的应用程序要安装在不同的计算机上，这是一项非常重要的能力，除非字体作为安装的一部分被包含在内。

你可以使用 `InstalledFontCollection` 类（属于 `System.Drawing.Text` 命名空间）来检查可用字体。以下代码获取所有已安装字体系列的列表，并将该列表写入控制台窗口（因此，如果你尝试运行，需要确保在应用程序的“属性”中将“输出类型”设置为“控制台应用程序”）。

```csharp
FontFamily[] fontFamilies;
InstalledFontCollection installedFontCollection =
    new InstalledFontCollection();
fontFamilies = installedFontCollection.Families;
for (int i = 0; i < fontFamilies.Length; ++i)
    Console.WriteLine("FontFamily name: " + fontFamilies[i].Name);
```

以下是我在自己的机器上运行此代码时，在控制台窗口中得到的部分输出：

**86** 第 4 章 ■ 文本与字体

```
FontFamily name: Arial
FontFamily name: Arial Black
FontFamily name: Arial Narrow
FontFamily name: AvantGarde Bk BT
FontFamily name: AvantGarde Md BT
FontFamily name: Book Antiqua
FontFamily name: Bookman Old Style
FontFamily name: Century Gothic
...
```

另一种获取字体系列列表的方法是调用 `FontFamily` 类的 `GetFamilies` 方法（将 `Graphics` 类的实例作为参数传递给该方法），如下所示：

```csharp
Graphics g = e.Graphics;
FontFamily[] families = FontFamily.GetFamilies(g);
foreach (FontFamily family in families)
    Console.WriteLine("FontFamily name:" + family.Name);
```

此代码将提供指定图形上下文可用的字体系列列表。此代码的输出与上一个示例的输出相同。

现在，让我们继续探讨字体的度量标准和字体的组成部分。这个主题将帮助你更好地控制在绘图表面上书写文本的位置。

### 使用字体度量实现精确文本放置

在讨论 .NET Framework 如何处理字体度量时，你首先需要了解字体的组成部分。因此，我们将从描述每个主要字体度量开始。

#### 理解字体度量组成部分

我们关注的四个主要度量标准是：*上升部*、*下降部*、*行距*和*字体高度*。图 4-12 显示了这些度量标准。

**图 4-12.** *字体的度量标准*

**87** 第 4 章 ■ 文本与字体

> **注意** 术语“行距”发音为“ledding”。之所以这样称呼，是因为排字工人过去常在印刷机的字符行之间使用铅条。行距指的是行间距——连续行之间的空白空间。

有时排字工人会使用不同的模型，其中上升部分解为 *x 高度*和*上伸部分*，下降部被称为*下伸部分*。图 4-13 说明了此模型。

**图 4-13.** *另一种字体度量模型*

第一个模型（如图 4-12 所示）是 .NET Framework 使用的模型，也是我们在本书中使用的模型。

要真正理解如何测量文本，我们需要再看一个度量标准：*em*（或 *em 高度*）。与你可能认为的相反，em 高度（不一定）是 *M* 字符的高度。相反，em 是一个测量单位，定义为字体的磅值。

因此，如果你使用 12 磅的字体，则 em 单位的长度为 12 磅。

em 也用于定义称为 *em 方块* 的东西的高度和宽度。这是排版中使用的术语，用于描述排字工人设计字体字形所依据的网格。em 方块是一个方形网格，在*设计单位*中测量为 1 em 乘 1 em。

设计单位是排字工人设计字体时使用的最小单位。设计单位与任何现实世界的测量值没有内在关系。对于 TrueType 字体，1 em 中通常有 2048 个设计单位。排字工人使用各种抽象来描述构成字形形状的弧线和线条，从而在网格上布置字形。

> **注意** 有时设计单位被称为字体单位、em 单位或网格单位。在 .NET 中，它们被称为设计单位。

在 .NET 中，在计算字体度量时，你需要使用 em 高度在设计单位和像素之间进行转换。在 GDI+ 中（尽管在 GDI 中不是），文本可以独立于分辨率。这意味着你使用 GDI+ 构建的窗体和窗口在所有分辨率下看起来都可以相同。设计单位是实现分辨率独立性的关键。

**88** 第 4 章 ■ 文本与字体

#### 获取字体系列的字体度量



有时在构建自定义控件时，您可能满足于让 GDI+ 处理文本的放置。在这些情况下，例如本章到目前为止所见的示例中，您只需为文本提供一个边界矩形，GDI+ 就会将文本定位在矩形内部。

然而，在其他情况下，您可能希望显式且精确地定位文本。例如，您可能希望文本的基线与控件的其他部分在视觉上对齐，或者您可能希望文本相对于一条水平线在垂直方向上精确居中。在这两种情况下，您都需要获取字体的详细度量信息。

为了演示如何获取字体度量，让我们看一个示例，在该示例中，我们要求 GDI+ 告诉我们三种不同字体的各种字体度量——上坡度（ascent）、下坡度（descent）、em 高度和行间距（leading）。我们可以查询 `FontFamily` 类来获取这些详细信息，并使用格式字符串（类似于本章前面使用的那个）将它们显示到控制台窗口：

```
// 创建格式字符串
String formatString = "{0,-16}{1,8}{2,9}{3,10}{4,14}";

// 写入表格的第一行
Console.WriteLine(formatString, "字体族名称", "上坡度", "下坡度",
    "Em 高度", "行间距");

// 写入 Courier New 字体族的字体度量
FontFamily ff = new FontFamily("Courier New");
Console.WriteLine(formatString, ff.GetName(0),
    ff.GetCellAscent( FontStyle.Regular ),
    ff.GetCellDescent( FontStyle.Regular ),
    ff.GetEmHeight( FontStyle.Regular ),
    ff.GetLineSpacing( FontStyle.Regular ));

// 写入 Arial 字体族的字体度量
ff = new FontFamily("Arial");
Console.WriteLine(formatString, ff.GetName(0),
    ff.GetCellAscent( FontStyle.Regular ),
    ff.GetCellDescent( FontStyle.Regular ),
    ff.GetEmHeight( FontStyle.Regular ),
    ff.GetLineSpacing( FontStyle.Regular ));

// 写入 Times New Roman 字体族的字体度量
ff = new FontFamily("Times New Roman");
Console.WriteLine(formatString, ff.GetName(0),
    ff.GetCellAscent( FontStyle.Regular ),
    ff.GetCellDescent( FontStyle.Regular ),
    ff.GetEmHeight( FontStyle.Regular ),
    ff.GetLineSpacing( FontStyle.Regular ));
```

运行此代码时，它将输出以下内容：

```
字体族名称       上坡度  下坡度  Em 高度  行间距
Courier New          1705      615      2048         2320
Arial                1854      434      2048         2355
Times New Roman      1825      443      2048         2355
```

我们在此从 `FontFamily` 检索到的值以设计单位表示。如您所见，这三种 TrueType 字体都具有以下度量：

- 设计时使用 2048 个设计单位对应 1 em
- 上坡度约为 3/4 em（尽管每种字体略有不同）
- 下坡度约为 1/4 em（尽管每种字体略有不同）
- 行间距略大于 1 em（尽管每种字体略有不同）

### 将字体度量转换为物理测量值

我们刚刚检索到的值仅取决于字体族，而不取决于字体。因此，例如，在设计单位方面，12 磅 Arial 字体的字体度量与 26 磅 Arial 字体相同。这并不奇怪，因为同一字体族的不同大小实例来自相同的设计，因此使用相同的字形，这些字形是字体设计师使用每 em 2048 单位的网格设计的。

如果您想使用这些值来实现文本的精确定位，则需要使用要绘制文本的字体族实例的 *em 大小*，将它们从设计单位转换为绘图表面的当前图形单位。这将字体度量的相对大小映射到绘图表面上的实际测量值。

在下一个示例中，我们将研究如何执行此转换。让我们考虑如何做到这一点。首先，回想一下，当您构造一个字体时，您将所需字体的 em 大小作为参数传递给 `Font` 构造函数，如下所示：`Font f = new Font("Times New Roman", emSize);`

默认情况下，所需的 em 大小假定以 `GraphicsUnit.Point` 为单位。因此，如果您想要一个 12 磅的 Arial 字体，可以使用以下代码：



```csharp
Font f = new Font("Arial", 12);
```

这为你提供了一个 Arial 字体系列的实例，其 em 大小为 12 点。实际上，你并非必须使用 `Point` 度量单位来指定字体的 em 大小。你可以使用任何可用的 `GraphicsUnit` 成员来构造一个字体实例。通常，如果你不想使用 `Point` 度量单位，你会使用与绘图表面设置相同的图形单位。在第 9 章中，我们将讨论如何为绘图表面设置图形单位。

对于任何实例化的字体，你可以使用 `Font.Size` 属性来获取该字体在字体图形单位下的 em 大小。既然我们知道 em 大小*既*可以用图形单位表示，*也*可以用设计单位表示，我们就可以使用以下公式轻松地将设计单位转换为图形单位：

`图形单位中的度量值 = 设计单位中的度量值 × 图形单位中的 emSize / 设计单位中的 emSize`

**使用度量值进行对齐**

你可以在以下代码中看到度量转换的实际应用。请记住，练习的重点是使用这些度量值来实现文本字符串与页面上其他元素之间的精确对齐。因此，在下面的示例中，我们将绘制几行文本，然后在相对于文本字符串的精确位置放置几条精心选择的线条。

这个示例比之前的要长一些，所以我们将分部分进行讲解。第一个关键任务是创建一个字体系列，然后创建一个字体实例（emSize 为 24 点）：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    // 创建字体系列
    FontFamily ff = new FontFamily("Times New Roman");

    // 创建字体，传入 24f 作为 emSize 参数
    float emSizeInGU = 24f;
    Font f = new Font(ff, emSizeInGU);
```

现在我们有了一个字体系列和一个字体，我们将准备进行设计单位到图形单位的转换。为此，我们需要获取 emSize、上升高度、下降高度和行间距在设计单位下的值。回想一下，这些值对于字体系列中的每个字体都是相同的，因此我们从 `FontFamily` 对象中获取这些值：

```csharp
// 从字体系列获取设计单位度量值
int emSizeInDU = ff.GetEmHeight(FontStyle.Regular);
int ascentInDU = ff.GetCellAscent(FontStyle.Regular);
int descentInDU = ff.GetCellDescent(FontStyle.Regular);
int lineSpacingInDU = ff.GetLineSpacing(FontStyle.Regular);
```

现在我们可以使用转换公式将上升高度、下降高度和行间距从设计单位转换为图形单位。这告诉我们，对于这个字体的 24 点实例，这三个度量值的大小（以点为单位）：

```csharp
// 从字体计算图形单位度量值
float ascentInGU = ascentInDU*(emSizeInGU/emSizeInDU);
float descentInGU = descentInDU*(emSizeInGU/emSizeInDU);
float lineSpacingInGU = lineSpacingInDU*(emSizeInGU/emSizeInDU);
```

为了便于观察，我们将把这些值输出到控制台窗口（使用本章前面介绍的格式字符串技术）：

```csharp
// 将度量值输出到控制台
Console.WriteLine("emSize = " + emSizeInDU + " DesignUnits");
Console.WriteLine("emSize = " + emSizeInGU + " GraphicsUnits");
string format = "{0,-16}{1,12}{2,16}";
Console.WriteLine(format,
    "Font Metric", "DesignUnits", "GraphicsUnits");
Console.WriteLine(format,
    "Ascent", ascentInDU, ascentInGU);
Console.WriteLine(format,
    "Descent", descentInDU, descentInGU);
Console.WriteLine(format,
    "Line Spacing", lineSpacingInDU, lineSpacingInGU);
```

现在，实践是检验真理的唯一标准，因此我们将绘制一些文本字符串和一些线条，看看它们对齐得如何。首先，我们将使用 24 点字体绘制两行简单的文本。在以下代码中，前两行创建了两个点，这两个点将构成包含两行文本的矩形的左上角（它们之间的距离为 `f.Height`）。



接下来的两行绘制文本字符串。

```csharp
// Draw two lines of the text string
PointF textOrigin = new PointF(20, 20);
PointF nextLineOrigin = new PointF(textOrigin.X, textOrigin.Y + f.Height);
g.DrawString("AxgQ", f, Brushes.Black, textOrigin);
g.DrawString("AxgQ", f, Brushes.Black, nextLineOrigin);
```

现在，让我们尝试使用转换结果来绘制一些与文本精确对齐的线条。具体来说，我们将绘制水平线来标记以下位置：

- 行首顶部（原点的线）
- 上升部顶部（最高字符的最高点）
- 上升部底部（基线）
- 下降部底部（带尾部字符的最低点）

首先，这是绘制行首顶部两条线的代码：

```csharp
// Draw a line at the textOrigin
int lineLen = 100;
g.DrawLine(Pens.Blue, textOrigin, new PointF(textOrigin.X + lineLen, textOrigin.Y));
g.DrawLine(Pens.Red, nextLineOrigin, new PointF(nextLineOrigin.X + lineLen, nextLineOrigin.Y));
```

我们将线长设置为 100 像素。顶部线为蓝色，底部线为红色。每个`DrawLine`方法调用在点之间绘制一条线，其坐标使用文本字符串原点的坐标计算。

现在进入真正的测试：使用`lineSpacingInGU`、`ascentInGU`和`descentInGU`为其他指定级别绘制类似的线。首先，这是上升部底部的线：

```csharp
// Draw a line at the baseline
PointF p = new PointF(textOrigin.X, textOrigin.Y + lineSpacingInGU);
g.DrawLine(Pens.Blue, p, new PointF(p.X + lineLen, p.Y));
p = new PointF(nextLineOrigin.X, nextLineOrigin.Y + lineSpacingInGU);
g.DrawLine(Pens.Red, p, new PointF(p.X + lineLen, p.Y));
```

接下来是上升部顶部的线：

```csharp
// Draw a line at the top of the ascent
p = new PointF(textOrigin.X, textOrigin.Y + lineSpacingInGU - ascentInGU);
g.DrawLine(Pens.Blue, p, new PointF(p.X + lineLen, p.Y));
p = new PointF(nextLineOrigin.X, nextLineOrigin.Y + lineSpacingInGU - ascentInGU);
g.DrawLine(Pens.Red, p, new PointF(p.X + lineLen, p.Y));
```

最后，这是下降部底部的线：

```csharp
// Draw a line at the bottom of the descent
p = new PointF(textOrigin.X, textOrigin.Y + lineSpacingInGU + descentInGU);
g.DrawLine(Pens.Blue, p, new PointF(p.X + lineLen, p.Y));
p = new PointF(nextLineOrigin.X, nextLineOrigin.Y + lineSpacingInGU + descentInGU);
g.DrawLine(Pens.Red, p, new PointF(p.X + lineLen, p.Y));
```

运行此代码时，您会看到两行文本绘制在窗口中，如图 4-14 所示。您还可以看到两对四条水平线，它们展示了各种字体度量，精确且正确地与文本字符串本身对齐。只有当我们从`FontFamily`对象获取度量的设计单位值，并将其转换为与此特定（24 磅）字体实例相关的“真实”测量值时，我们才能实现这一点。

**图 4-14.** 字体的详细度量

最后，让我们检查写入控制台窗口的输出：

```
emSize = 2048 DesignUnits
emSize = 24 GraphicsUnits
Font Metric          DesignUnits    GraphicsUnits
Ascent               1825           21.38672
Descent              443            5.191406
Line Spacing         2355           27.59766
```

这确认了`emSize`为 2048 设计单位，并且（对于此字体）它等于 24 磅。它还告诉我们 24 磅 Times New Roman 的上升部、下降部和行间距（以磅为单位）。

### 控制文本质量

使用 GDI+绘制文本时，您可以对文本的视觉质量进行相当多的控制。要指定所需的质量级别，可以使用`Graphics`类的`TextRenderingHint`属性。您可以将此属性设置为`TextRenderingHint`枚举（属于`System.Drawing.Text`命名空间）中的任何值，如表 4-3 所示。

**表 4-3.** 文本渲染提示

| 值 | 描述 |
|---|---|
| `AntiAlias` | |



#### 抗锯齿文本渲染

`AntiAliasGridFit` - 绘制抗锯齿字符时不进行字干宽度微调。

`ClearTypeGridFit` - 使用 ClearType 抗锯齿技术绘制字符时进行字干宽度微调。这是处理速度最慢但显示效果最佳的选项。不存在使用 ClearType 但不进行字干宽度微调的绘制选项。

`SingleBitPerPixel` - 非抗锯齿字符在绘制时*不进行*字干宽度微调。这是处理速度最快但显示质量最低的选项。

`SingleBitPerPixelGridFit` - 非抗锯齿字符在绘制时*进行*字干宽度微调。

`SystemDefault` - 使用系统的默认平滑设置。对于大多数应用场景，建议使用此设置。

#### 调整字干宽度

在绘制特定字体的超大或超小文本时，仅对字形进行放大或缩小是不够的。如果简单地将字符缩放到极端尺寸，字符某些部分的宽度会显得比例失调。为解决此问题，字体描述中通常包含*提示*信息，告知渲染引擎如何调整字符特定部分的宽度，从而使字体在极大和极小尺寸下都能保持良好的显示效果。

表 4-3 中列出的部分 `TextRenderingHint` 值指示 GDI+ 在绘制较大字体时适当调整*字干宽度*。（字形的*字干*是指主要笔画，例如字母 *J* 有一个字干，*H* 有两个字干。）使用字干宽度微调会消耗更多 CPU 时间，但在当今高速计算机上，这种差异几乎不可察觉。

![图 57](img/index-113_1.png)

![图 58](img/index-113_2.png)

**94** 第 4 章 ■ 文本与字体

#### 设置抗锯齿方法

如第 2 章所述，*抗锯齿*是一种用于更好地近似绘制曲线、斜线和文本等图形操作的技术。如表 4-3 所示，共有五种不同的抗锯齿文本选项，外加系统默认选项。这五种选项大致可归纳为三种方法：

- 无抗锯齿
- 标准抗锯齿
- 使用 ClearType 字体特性的抗锯齿

*不进行*任何抗锯齿处理的字符显示效果见图 4-15。

**图 4-15.** *无抗锯齿的文本*

标准抗锯齿方法使用不同亮度的浅色来绘制构成字符的字形边界像素。这种方法在 CRT 显示器上效果最佳。图 4-16 展示了与图 4-15 相同的字符，但采用了*标准*抗锯齿处理。

**图 4-16.** *采用标准抗锯齿的文本*

*ClearType* 抗锯齿是微软拥有专利的技术，能提供比标准抗锯齿清晰得多的文本。它仅适用于彩色 LCD 屏幕，且仅在 Windows XP 中有效。该技术利用了彩色 LCD 屏幕上每个像素实际上由三个窄垂直子像素（分别为红、绿、蓝三色）组成这一特性。通过适当设置字符边缘的颜色，ClearType 抗锯齿技术调整这些细长垂直子像素的亮度，从而使文本外观更加平滑。

虽然在单色插图中难以展示彩色像素，但图 4-17 包含一张来自数字显微镜的图像，显示了构成 LCD 屏幕的垂直彩色子像素。

![图 59](img/index-114_1.png)

![图 60](img/index-114_2.png)

**95** 第 4 章 ■ 文本与字体

**图 4-17.** *细长的 LCD 像素*

肉眼无法直接分辨这些微小的独立像素。如果三个子像素全部完全点亮（即达到最大亮度），则组合效果呈现为白色。

以下三张图展示了同一字符在三种基本抗锯齿级别下的不同处理方式。图 4-18 显示了一个小写字母 *c* 未经过任何抗锯齿处理。如图所示，窄垂直子像素以三个为一组进行开关操作。

> **注意：** 如需比较这些图像的彩色版本，可从 Apress 网站（www.apress.com）的“下载”部分下载，同时也可获取本书的源文件。

**图 4-18.** *未抗锯齿的字母 c*

![图 61](img/index-115_1.png)

![图 62](img/index-115_2.png)

**96** 第 4 章 ■ 文本与字体

图 4-19 显示了采用标准抗锯齿处理的同一字符。在此情况下，可以看到标准抗锯齿以三个为一组调整窄垂直子像素的亮度。当标准抗锯齿调整这三个细长子像素时，实际上是在调整屏幕上单个逻辑像素的亮度。

**图 4-19.** *采用标准抗锯齿的字母 c*

图 4-20 展示了使用 ClearType 的抗锯齿效果。该抗锯齿算法会分别设置红、绿、蓝子像素的亮度。它并非完全打开或关闭窄垂直子像素，而是通过设置其亮度来达到最佳的文本显示效果。

**图 4-20.** *采用 ClearType 抗锯齿的字母 c*

**97** 第 4 章 ■ 文本与字体

在 Windows XP 中，用户可以通过“显示属性”对话框指定所需的抗锯齿级别（无、标准或 ClearType）。在控件的代码中，如果 `TextRenderingHint` 属性设置为 `SystemDefault`，则 GDI+ 会根据此对话框中设置的偏好进行绘制。这意味着，如果你在代码中没有显式设置抗锯齿选项，文本将根据显示属性中的高级效果设置进行绘制。

但是，你可以通过将 `TextRenderingHint` 显式设置为其他值来覆盖用户的偏好设置。

在 Windows 2000 中，“显示属性”对话框的“效果”选项卡包含一个复选框，允许用户指定是否平滑屏幕字体的边缘。然而，此设置对你使用 GDI+ 绘制的文本没有任何影响。如果你想使用标准抗锯齿，必须将 `TextRenderingHint` 属性设置为 `AntiAlias`，如下例所示。（Windows 2000 不支持 ClearType 抗锯齿。）

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.TextRenderingHint = TextRenderingHint.AntiAlias;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    g.DrawString("Hello", this.Font, Brushes.Black, 0, 0);
}
```

#### ClearType 硬件与性能问题

ClearType 目前仅适用于 Windows XP 以及子像素从左到右排列顺序为红-绿-蓝的屏幕。这是一个硬件问题。大多数 LCD 屏幕的排列顺序是红-绿-蓝，但并非全部如此。判断你的 LCD 屏幕是否为红-绿-蓝顺序的最佳方法是开启 ClearType 抗锯齿，然后观察生成的图像是否更佳。

此外，在撰写本文时，ClearType 抗锯齿不支持以水平方向以外的任何方向绘制的文本字符串。目前缺乏支持的原因很简单：垂直排列的 ClearType 抗锯齿文本需要一种与当前实现中完全不同的算法。可以预见，微软未来可能会为垂直排列的文本（甚至任意角度的文本）实现 ClearType 抗锯齿。

我个人认为 ClearType 抗锯齿效果非常好。它比不使用抗锯齿或使用标准抗锯齿渲染的文本具有更好的外观。特别是在使用原生分辨率约为 120 DPI 的笔记本电脑上采用 ClearType 抗锯齿时，锯齿伪影几乎完全消除。


