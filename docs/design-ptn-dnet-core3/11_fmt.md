# 十一、外观

首先，让我们来解决语言问题：字母`a`、`b`、`c`、`d`、`e`、`f`、`g`、`h`、`i`、`j`、`k`、`l`、`m`、`n`、`o`、`p`、`q`、`r`、`s`、`t`、`u`、`v`、`w`、`x`、`y`、`z`是有效的标识符字符。欢迎你们中特别迂腐的人在代码中使用字母`_`，因为编译器对此处理得很好。<sup>?? 1</sup>

现在，关于模式本身…本质上，我能想到的最好的类比是一个典型的房子。当你买房子的时候，你通常关心外观和内部。你不太关心内部：电气系统，绝缘，卫生，诸如此类的东西。这些部分都同样重要，但我们希望它们“正常工作”而不会损坏。你更有可能购买新家具，而不是更换锅炉的电线。

同样的想法也适用于软件：有时你需要以简单的方式与复杂的系统交互。我们所说的“系统”可以指一组组件，或者只是一个具有相当复杂的 API 的组件。例如，考虑一下从 URL 下载一串文本这个看似简单的任务。使用各种`System.Net`数据类型的完整解决方案如下所示：

```cs
string url = "http://www.google.com/robots.txt";
var request = WebRequest.Create(url);
request.Credentials = CredentialCache.DefaultCredentials;
var response = request.GetResponse();
var dataStream = response.GetResponseStream();
var reader = new StreamReader(dataStream);
string responseFromServer = reader.ReadToEnd();
Console.WriteLine(responseFromServer);
reader.Close();
response.Close();
```

这是很大的工作量！此外，我几乎可以保证，如果不在 MSDN 上查找，你们中的大多数人都无法写出这段代码。这是因为有几个底层数据类型使得该操作成为可能。如果你想异步完成，你必须使用由`XxxAsync()`方法组成的补充 API 集。

因此，每当我们遇到需要不同部分进行复杂交互才能完成某件事情的情况时，我们可能会希望将其隐藏在一个外观之后，也就是说，一个简单得多的界面。在下载网页的情况下，所有前面的代码都简化为一行：

```cs
new WebClient().DownloadString(url);
```

在这个例子中，`WebClient`类是 facade，也就是一个漂亮的、用户友好的界面，它可以快速地完成您想要的任务，没有任何仪式。当然，您也可以使用原始的 API，这样，如果您需要更复杂的东西（例如，提供凭证），您可以使用更技术性的部分来微调程序的操作。

通过这个例子，您已经掌握了外观设计模式的要点。然而，为了进一步说明这个问题（以及讲述 OOP 在实践中是如何被使用和滥用的），我想再举一个例子。

## 魔术方块

虽然一个适当的门面演示要求我们制作超级复杂的系统，实际上保证一个门面放在它们前面，让我们考虑一个平凡的例子：制作幻方的过程。幻方是一种矩阵，例如

```cs
 1  | 14 | 14 |  4
----+----+----+----
11  |  8 |  6 |  9
----+----+----+----
 8  | 10 | 10 |  5
----+----+----+----
13  |  2 |  3 | 15
```

如果您将任何行、任何列或任何对角线上的值相加，您将得到相同的数字——在本例中是 33。如果我们想要生成我们自己的幻方，我们可以把它想象成三个不同子系统的相互作用：

*   `Generator`：一个简单地产生一系列特定大小的随机数的组件
*   `Splitter`：获取一个矩形矩阵并输出一组代表矩阵中所有行、列和对角线的列表的组件
*   `Verifier`：检查传入的所有列表的总和是否相同的组件

我们从实现`Generator`开始：

```cs
public class Generator
{
  private static readonly Random random = new Random();

  public List<int> Generate(int count)
  {
    return Enumerable.Range(0, count)
      .Select(_ => random.Next(1, 6))
      .ToList();
  }
}
```

请注意，生成器生成一维列表，而下一个组件`Splitter`接受一个矩阵：

```cs
public class Splitter
{
  public List<List<int>> Split(List<List<int>> array)
  {
    // implementation omitted
  }
}
```

`Splitter`的实现相当冗长，所以我在这里省略了它——查看源代码了解它的具体细节。如您所见，`Splitter`返回一个列表列表。我们的最后一个组件，`Verifier`，检查这些列表加起来都是同一个数字：

```cs
public class Verifier
{
  public bool Verify(List<List<int>> array)
  {
    if (!array.Any()) return false;

    var expected = array.First().Sum();

    return array.All(t => t.Sum() == expected);
  }
}
```

这就是你要的——我们有三个不同的子系统，它们应该协同工作来产生随机的幻方。但是它们好用吗？如果我们将这些类交给客户，他们将很难正确操作它们。那么，怎样才能让他们的生活变得更好呢？

答案很简单：我们构建一个外观，本质上是一个包装类，它隐藏了所有这些实现细节，并提供了一个非常简单的接口。当然，它在幕后使用了所有三个类：

```cs
public class MagicSquareGenerator
{
  public List<List<int>> Generate(int size)
  {
    var g = new Generator();
    var s = new Splitter();
    var v = new Verifier();

    var square = new List<List<int>>();

    do
    {
      square = new List<List<int>>();
      for (int i = 0; i < size; ++i)
        square.Add(g.Generate(size));
    } while (!v.Verify(s.Split(square)));

    return square;
  }
}
```

这就是了！现在，如果客户想要生成一个 3x3 的幻方，他们所要做的就是调用

```cs
var gen = new MagicSquareGenerator();
var square = gen.Generate(3);
```

他们会得到类似

```cs
3 1 5
5 3 1
1 5 3
```

好的，所以这个*是*一个魔方，但是也许这个 API 的用户有一个额外的要求：他们不希望数字重复。我们如何让他们轻松实现这一点？首先，我们更改`Generate()`以将每个子系统作为通用参数：

```cs
private List<List<int>> generate
  <TGenerator, TSplitter, TVerifier>(int size)
  where TGenerator : Generator, new()
  where TSplitter : Splitter, new()
  where TVerifier : Verifier, new()
{
  var g = new TGenerator();
  var s = new TSplitter();
  var v = new TVerifier();

  // rest of code as before
}
```

现在我们简单地创建一个重载的`Generate()`，它应用了所有三个默认的通用参数：

```cs
public List<List<int>> Generate(int size)
{
  return Generate<Generator, Splitter, Verifier>(size);
}
```

在缺少缺省通用参数的情况下，这是我们能够提供合理的缺省值，同时允许定制的唯一方法。现在，如果用户想要确保所有的值都是唯一的，他们可以创建一个`UniqueGenerator`：

# 门面模式在交易终端中的应用

```cs
public class UniqueGenerator : Generator
{
  public override List<int> Generate(int count)
  {
    List<int> result;
    do
    {
      result = base.Generate(count);
    } while (result.Distinct().Count() != result.Count);

    return result;
  }
}
```

然后把它放在正面，这样就有了一个更好的魔方：

```cs
var gen = new MagicSquareGenerator();
var square = gen
  .Generate<UniqueGenerator, Splitter, Verifier>(3);
```

这给了我们

```cs
8 1 6
3 5 7
4 9 2
```

当然，以这种方式生成幻方实际上是不切实际的，但是这个例子所展示的是，您可以将不同系统之间复杂的交互隐藏在一个门面后面，并且您还可以合并一定量的可配置性，以便用户可以在需要时定制该机制的内部操作。

## 建设交易终端

我花了很多时间在定量金融和算法交易领域工作。正如你可能猜到的，一个好的交易终端需要的是将信息快速传递到交易者的大脑中：你希望事情尽可能快地呈现出来，没有任何延迟。

大多数财务数据（除了图表）实际上都是纯文本呈现的：黑色屏幕上的白色字符。在某种程度上，这类似于终端/控制台/命令行界面在您自己的操作系统中的工作方式，但是有一个微妙的区别。

终端窗口的第一部分是`缓冲区`。这是存储渲染角色的地方。缓冲区是内存的一个矩形区域，通常是 1D <sup>2</sup> 或 2D `char`数组。一个缓冲区可以比终端窗口的可视区域大得多，所以它可以存储一些您可以回滚到的历史输出。

通常，缓冲器具有指定当前输入行的指针（例如，整数）。这样，一个满的缓冲区不会重新分配所有的行；它只是覆盖最老的一个。

然后还有一个`视口`的想法。视口呈现特定缓冲区的一部分。缓冲区可能很大，因此视口只需从缓冲区中取出一个矩形区域并进行渲染。当然，视口的大小必须小于或等于缓冲区的大小。

最后，还有控制台（终端窗口）本身。控制台显示视口，允许上下滚动，甚至接受用户输入。控制台实际上是一个门面：一个相当复杂的幕后设置的简化表示。

通常，大多数用户与单个缓冲区和视口进行交互。然而，`是`，可以有一个控制台窗口，比如说，在两个视口之间垂直分割区域，每个视口都有相应的缓冲区。这可以通过使用实用程序来完成，比如 Linux 命令`screen`。

## 先进的终端

典型的操作系统终端的一个问题是，如果你通过管道向它输入大量数据，它会非常慢（??）。比如一个 Windows 终端窗口（`cmd.exe`）使用 GDI 来渲染字符，完全没有必要。在快节奏的交易环境中，您希望渲染是硬件加速的：角色应该呈现为使用 API（如 OpenGL）放置在表面上的预渲染纹理。 <sup>3</sup>

一个交易终端由`多个`缓冲区和视窗组成。在典型的设置中，不同的缓冲区可能会同时更新来自不同交易所或交易机器人的数据，所有这些信息都需要显示在一个屏幕上。

![img/476082_2_En_11_Figa_HTML.jpg](img/476082_2_En_11_Figa_HTML.jpg)

缓冲区还提供了比 1D 或 2D 线性存储更令人兴奋的功能。例如，`TableBuffer`可以定义为

```cs
public class TableBuffer : IBuffer
{
  private readonly TableColumnSpec[] spec;
  private readonly int totalHeight;
  private readonly List<string[]> buffer;
  private static readonly Point invalidPoint = new Point(-1,-1);
  private readonly short[,] formatBuffer;

  public TableBuffer(TableColumnSpec [] spec, int totalHeight)
  {
    this.spec = spec;
    this.totalHeight = totalHeight;

    buffer = new List<string[]>();
    for (int i = 0; i < (totalHeight - 1); ++i)
    {
      buffer.Add(new string[spec.Length]);
    }

    formatBuffer = new short[spec.Max(s => s.Width),totalHeight];
  }

  public struct TableColumnSpec
  {
    public string Header;
    public int Width;
    public TableColumnAlignment Alignment;
  }
}
```

换句话说，一个缓冲区可以接受一些规范并构建一个表（是的，一个很好的老式 ASCII 格式的表！）并呈现在屏幕上。 <sup>4</sup>

视口负责从缓冲区获取数据。它的一些特征包括如下：

*   对它所显示的缓冲区的引用。

*   它的大小。

*   如果视口小于缓冲区，它需要指定要显示缓冲区的哪一部分。这用绝对 x-y 坐标表示。

*   整个控制台窗口上视区的位置。

*   光标的位置，假设该视口当前正在接受用户输入。

## 门面在哪里？

控制台本身`是这个特殊系统的门面`。在内部，控制台必须管理许多不同的内部设置：

```cs
public class Console : Form
{
  private readonly Device device;
  private readonly PresentParameters pp;
  private IList<Viewport>  viewports;
  private Size charSize;
  private Size gridSize;
  // many more fields here
}
```

控制台的初始化通常也是一件非常讨厌的事情。至少，您需要指定单个字符的大小以及控制台的宽度和高度（根据字符数）。在某些情况下，您确实希望极其详细地指定控制台参数，但是在紧急情况下，您只需要一组合理的默认值。

然而，由于它是一个外观，它实际上试图给出一个真正可访问的 API。这可能需要一些合理的参数来初始化所有的内容。

```cs
private Console(bool fullScreen, int charWidth, int charHeight,
  int width, int height, Size? clientSize)
{
  int windowWidth =
    clientSize == null ? charWidth*width : clientSize.Value.Width;
  int windowHeight =
    clientSize == null ? charHeight*height : clientSize.Value.Height;

  // and a lot more code

  // single buffer and viewport created here
  // linked together and added to appropriate collections
  // image textures generated
  // grid size calculated depending on whether we want fullscreen mode
}
```

或者，可以将所有这些参数打包到一个对象中，这个对象也有一些合理的缺省值：

```cs
public static Console Create(ConsoleCreationParameters ccp) { ... }

public class ConsoleCreationParameters
{
  public Size? ClientSize;
  public int CharacterWidth = 10;
  public int CharacterHeight = 14;
  public int Width = 20;
  public int Height = 30;
  public bool FullScreen;
  public bool CreateDefaultViewAndBuffer = true;
}
```

如您所见，对于我们构建的外观，至少有三种设置控制台的方式：

*   使用低级 API 显式配置控制台，包括视口和缓冲区。

*   使用`Console`构造函数，它要求你提供更少的值，并做一些有用的假设（例如，你只需要一个带有底层缓冲区的视口）。

*   使用接受`ConsoleCreationParameters`对象的构造函数。这要求您提供更少的信息，因为该结构的每个字段都有合适的默认值。

## 摘要

外观设计模式是一种将简单界面放在一个或多个复杂子系统前面的方式。正如我们在 magic square 示例中所看到的，除了提供方便的界面之外，还可以公开内部机制，并允许高级用户进一步定制。类似地，在我们的最后一个例子中，可以直接使用涉及许多缓冲区和视窗的复杂设置，或者如果您只是想要一个具有单个缓冲区和相关视窗的简单控制台，您可以通过一个非常容易访问和直观的 API 来获得它。

---

**脚注**

1.  多年来，我看到了许多在 C# 源文件中使用 Unicode（通常是 UTF-8）编码的技巧。最阴险的情况是一个开发者坚持称他的扩展方法为‘第一个参数`this`——当然，这是一个完全有效的标识符，因为`this`中的字母`i`是乌克兰字母`i`，而不是拉丁字母。

2.  大多数缓冲区通常是一维的。这样做的原因是，在某个地方传递单指针比双指针更容易，当结构的大小是确定的和不可变的时，使用`array`或`vector`没有多大意义。1D 方法的另一个优势是，当涉及到 GPU 处理时，CUDA 等系统使用多达六维来寻址，因此过一段时间后，从 N 维块/网格位置计算 1D 指数就成了第二天性。

3.  我们也使用 ASCII，因为很少需要 Unicode。如果不需要支持额外的字符集，那么 1 char = 1 byte 是一个很好的做法。虽然与当前的讨论无关，但它也极大地简化了 GPU 和 FPGAs 上的字符串处理算法的实现。

4.  许多交易终端已经放弃了纯 ASCII 表示，转而支持更混合模式的方法，例如在普通 UI 控件中简单地使用等宽字体，或者在单独的窗口 API 中呈现许多基于文本的小控制台，而不是坚持使用单一画布。