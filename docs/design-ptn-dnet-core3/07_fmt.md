# 七、适配器

我过去经常旅行，通常只有当你到达一个新的国家时，你才记得他们的插座是不同的，而你对此没有准备。这就是为什么机场旅行商店有旅行适配器，也是为什么一些酒店(更好的酒店)至少有一个非本地类型的插座，以防客户忘记带适配器，但需要不间断地使用笔记本电脑。

一个可以让我将欧洲插头插入英国或美国插座的旅行适配器 <sup>1</sup> 非常类似于软件世界中的适配器模式:我们得到了一个接口，但我们想要一个不同的接口，在接口上构建一个适配器可以让我们到达我们想要的地方。

## 方案

假设您正在使用一个非常擅长绘制像素的库。另一方面，你处理的是几何图形，线条，矩形之类的东西。你想继续处理这些对象，但也需要渲染，所以你需要*调整*你的矢量几何图形到基于像素的表示。

让我们从定义示例中的(相当简单的)域对象开始:

```cs
public class Point
{
  public int X, Y;
  // other members omitted
}

public class Line
{
  public Point Start, End;
  // other members omitted
}
```

现在让我们从理论上研究矢量几何。典型的矢量对象很可能是由一组`Line`对象定义的。因此，我们可以创建一个简单地从`Collection<Line>`继承的类:

```cs
public abstract class VectorObject : Collection<Line> {}
```

因此，这样一来，如果你想定义一个`Rectangle`，你可以简单地继承这个类型，而不需要定义额外的存储:

```cs
public class VectorRectangle : VectorObject
{
  public VectorRectangle(int x, int y, int width, int height)
  {
    Add(new Line(new Point(x,y), new Point(x+width, y) ));
    Add(new Line(new Point(x+width,y), new Point(x+width, y+height) ));
    Add(new Line(new Point(x,y), new Point(x, y+height) ));
    Add(new Line(new Point(x,y+height), new Point(x+width, y+height) ));
  }
}
```

现在，这是设置。假设我们想在屏幕上画线。长方形，甚至！不幸的是，我们不能，因为绘图的唯一界面实际上是这样的:

```cs
// the interface we have
public static void DrawPoint(Point p)
{
  bitmap.SetPixel(p.X, p.Y, Color.Black);
}
```

我在这里使用`Bitmap`类进行说明，但是实际的实现并不重要。让我们从表面上来看:我们只有一个绘制像素的 API。就这样。

## 适配器

好吧，假设我们想画几个矩形:

```cs
private static readonly List<VectorObject> vectorObjects
  = new List<VectorObject>
{
  new VectorRectangle(1, 1, 10, 10),
  new VectorRectangle(3, 3, 6, 6)
};
```

为了绘制这些对象，我们需要将它们中的每一个从一系列线转换成大量的点，因为我们仅有的用于绘制的接口是一个`DrawPoint()`方法。为此，我们创建一个单独的类来存储这些点，并将它们作为一个集合公开。没错，这就是我们的适配器模式！

```cs
public class LineToPointAdapter : Collection<Point>
{
  private static int count = 0;
  public LineToPointAdapter(Line line)
  {
    WriteLine($"{++count}: Generating points for line"
        + $" [{line.Start.X},{line.Start.Y}]-"
        + $"[{line.End.X},{line.End.Y}] (no caching)");

    int left = Math.Min(line.Start.X, line.End.X);
    int right =Math.Max(line.Start.X, line.End.X);
    int top = Math.Min(line.Start.Y, line.End.Y);
    int bottom = Math.Max(line.Start.Y, line.End.Y);

    if (right - left == 0)
    {
      for (int y = top; y <= bottom; ++y)
      {
        Add(new Point(left, y));
      }
    } else if (line.End.Y - line.Start.Y == 0)
    {
      for (int x = left; x <= right; ++x)
      {
        Add(new Point(x, top));
      }
    }
  }
}
```

前面的代码被简化了:我们只处理完全垂直或水平的行，而忽略其他的。从一条线到多个点的转换正好发生在构造函数中，所以我们的适配器是*急切的*；别担心，我们会在本章末尾让它变得懒惰。

我们现在可以使用这个适配器来实际呈现一些对象。我们取前面的两个矩形，简单地渲染成这样:

```cs
private static void DrawPoints()
{
  foreach (var vo in vectorObjects)
  {
    foreach (var line in vo)
    {
      var adapter = new LineToPointAdapter(line);
      adapter.ForEach(DrawPoint);
    }
  }
}
```

太美了！我们所做的就是，对于每一个 vector 对象，获取它的每一条线，为那条线构造一个`LineToPointAdapter`，然后迭代由适配器产生的点集，给它们提供`DrawPoint()`。而且很管用！(相信我，确实如此。)

## 临时适配器

不过，我们的代码有一个主要问题:`DrawPoints()`在我们可能需要的每一次屏幕刷新时都会被调用，这意味着相同行对象的相同数据会被适配器重新生成无数次。我们能做些什么呢？

嗯，一方面，我们可以制定一些惰性加载方法，例如:

```cs
private static List<Point> points = new List<Point>();
private static bool prepared = false;

private static void Prepare()
{
  if (prepared) return;
  foreach (var vo in vectorObjects)
  {
    foreach (var line in vo)
    {
      var adapter = new LineToPointAdapter(line);
      adapter.ForEach(p => points.Add(p));
    }
  }
  prepared = true;
}
```

然后`DrawPoints()`的实现简化为

```cs
private static void DrawPointsLazy()
{
  Prepare();
  points.ForEach(DrawPoint);
}
```

但是让我们假设一下，`vectorObjects`的原始集合可以改变。永远保存这些点是没有意义的，但是我们仍然希望避免不断地重新生成潜在的重复数据。我们该如何应对？当然是带缓存的！

首先，为了避免再生，我们需要独特的识别线的方法，这就意味着我们需要独特的识别点的方法。ReSharper 的 `Generate | Equality 成员`前来救援:

# 适配器设计模式与哈希函数

```cs
public class Point
{
  // other members here

  protected bool Equals(Point other) { ... }
  public override bool Equals(object obj) { ... }

  public override int GetHashCode()
  {
    unchecked { return (X * 397) ^ Y; }
  }
}

public class Line
{
  // other members here

  protected bool Equals(Line other) { ... }
  public override bool Equals(object obj) { ... }

  public override int GetHashCode()
  {
    unchecked
    {
      return ((Start != null ? Start.GetHashCode() : 0) * 397)
        ^ (End != null ? End.GetHashCode() : 0);
    }
  }
}
```

如您所见，ReSharper（或者 Rider，如果您喜欢 IDE 的话）已经生成了不同的`Equals()`和`GetHashCode()`实现。后者更重要，因为它允许我们通过散列码唯一地（在某种程度上）标识一个对象，而无需执行直接比较。现在，我们可以构建一个新的`LineToPointCachingAdapter`，这样它可以缓存这些点，并仅在必要时重新生成它们，也就是说，当它们的哈希值不同时。除了以下细微差别之外，实现几乎是相同的。

首先，适配器现在有一个对应于特定行的点的`static`缓存：

```cs
static Dictionary<int, List<Point>> cache
  = new Dictionary<int, List<Point>>();
```

这里的类型`int`正是从`GetHashCode()`返回的类型。现在，当在构造函数中处理一个`Line`时，我们首先检查该行是否已经被缓存：如果是，我们不需要做任何事情：

```cs
hash = line.GetHashCode();
if (cache.ContainsKey(hash)) return; // we already have it
```

注意，我们实际上将当前适配器的散列值存储在它的非静态字段中。这允许我们存储和使用对应于单个线路的适配器。或者，我们可以制作整个适配器`static`。

构造函数的完整实现和以前一样，只是我们没有为生成的点调用`Add()`，而是简单地将它们添加到缓存中：

```cs
public LineToPointAdapter(Line line)
{
  hash = line.GetHashCode();
   if (cache.ContainsKey(hash)) return; // we already have it

  List<Point> points = new List<Point>();

  // points are added to the "points" member as before, then

  cache.Add(hash, points);
}
```

最后，我们需要实现`IEnumerable<Point>`。这很简单：我们使用`hash`字段来访问缓存并产生正确的一组点：

```cs
public IEnumerator<Point> GetEnumerator()
{
  return cache[hash].GetEnumerator();
}
```

耶！多亏了哈希函数和缓存，我们大大减少了转换的次数。这种实现的唯一问题是，在长时间运行的程序中，缓存可能会累积大量不必要的点集合。你会怎么清理？一种方法是设置一个计时器，定期清除整个缓存。看看你能否想出解决这个问题的其他可能的办法。

## 哈希的问题是

我们以这种方式实现适配器的一个原因是，我们当前的实现对于对象的变化是健壮的。如果`Rectangle`的任何方面发生变化，适配器将计算不同的哈希值，并重新生成适当的点集。

这可以通过轮询来有效地完成：任何时候需要一个修改过的数据集，我们就获取目标对象并重新计算它的散列。假设总是可以快速计算散列，并且散列冲突——两个不同对象具有相同散列的情况——不太可能发生。让我们提醒自己如何计算`Point`散列：

```cs
public override int GetHashCode()
{
  unchecked
  {
    return (X * 397) ^ Y;
  }
}
```

事实是，`Point`的哈希函数是一个非常糟糕的哈希函数，会给我们带来很多冲突。例如，点(0，0)和(1，397)将给出相同的哈希值 0，这反过来意味着具有这些`Start`点和一个相同的`End`点的两行将最终用不正确的数据覆盖彼此生成的点集，不可避免地会导致问题。

你会如何解决这个问题？你可以选择一个大于 397 的质数 N。这样，如果你能保证你的值小于这个更大的 N，你就不会有任何碰撞。或者，您可以使用更健壮的散列函数。在`Point`的情况下，假设正的`X`和`Y`，这可以简单为

```cs
public long MyHashFunction()
{
  return (X << 32) | Y;
}
```

如果你真的想保留`GetHashCode()`接口（记住，它返回一个`int`），你可以通过将坐标降级为一个`short`来实现——它的范围对于一个屏幕坐标来说足够了（直到我们得到 64K 屏幕）。最后，还有很多复杂的函数（康托配对函数，Szudzik 函数，等等。）能够处理数字范围边界的情况。

我在这里想说的是，散列函数的计算是一个滑坡：IDE 生成的代码可能没有您想象的那么健壮。我们能做些什么来避免这一切？为什么，我们可以在缓存中保存对 adaptee 的引用，而不是散列。这很简单：

```cs
public class LineToPointAdapter
  : IEnumerable<Point>
{
  static Dictionary<Line, List<Point>> cache
    = new Dictionary<Line, List<Point>>();
  private Line line;

  public LineToPointAdapter(Line line)
  {
    if (cache.ContainsKey(line)) return; // we already have it
    this.line = line;

    // as before

    cache.Add(line, points);
  }

  public IEnumerator<Point> GetEnumerator()
  {
    return cache[line].GetEnumerator();
  }
}
```

有什么区别？不同的是，当在字典中搜索时，`GetHashCode()`和`Equals()`都被用来找到正确的条目。因此，碰撞仍然会发生，但不会打乱最终值。不过这种方法也有它的缺点：例如，行的生命周期现在被绑定到适配器上，因为它有对它们的强引用。

这种坚持引用的方法给了我们一个额外的好处：懒惰。我们可以将点的准备工作分解成一个单独的函数，只在迭代适配器点时调用，而不是计算构造函数中的所有内容：

```cs
public class LineToPointAdapter : IEnumerable<Point>
{
  ...
  private void Prepare()
  {
    if (cache.ContainsKey(line)) return; // we already have it
    // rest of code as before
  }

  public IEnumerator<Point> GetEnumerator()
  {
    Prepare();
    return cache[line].GetEnumerator();
  }
}
```

## 属性适配器（代理）

适配器设计模式的一个非常常见的应用是让您的类提供仅用于一个目的的附加属性：获取现有的字段或属性，并以某种有用的方式公开它们，通常是作为不同数据类型的投影。虽然在单独的类中这样做通常是有意义的（例如，在构建视图模型时），但有时您不得不在保存原始数据的类中这样做。

考虑下面的例子：如果你的类中有一个`IDictionary`成员，你不能使用`XmlSerializer`，因为微软“由于时间限制”没有实现这个功能。因此，如果您想要一个可序列化的字典，您有两个选择：要么上网搜索一个`SerializableDictionary`实现，要么构建一个属性适配器（或代理），以一种易于序列化的方式公开字典。

例如，假设您需要序列化以下属性：

# 序列化适配器与泛型值适配器

```cs
public Dictionary<string, string> Capitals { get; set; }
```

要实现这一点，首先要将属性标记为`[XmlIgnore]`。然后，您将构造另一个类型的属性，使`能够被`序列化，比如元组数组：

```cs
public (string, string)[] CapitalsSerializable
{
  get
  {
    return Capitals.Keys.Select(country =>
      (country, Capitals[country])).ToArray();
  }
  set
  {
    Capitals = value.ToDictionary(x => x.Item1, x => x.Item2);
  }
}
```

在这里，我非常仔细地选择了序列化的类型：

*   变量的总体类型是一个数组。如果你把这个设为`List`，序列化器将永远不会调用 setter，而是尝试使用 getter，然后用`Add()`调用 getter `–`，我们绝对不希望这样。

*   我们用的是`ValueTuple`而不是普通的`Tuple`。传统的元组不能被序列化，因为它们没有无参数的构造函数，而`ValueTuples`没有这个问题。

如果您想知道，下面是一个序列化的类在 XML 中的样子：

```cs
<?xml version="1.0" encoding="utf-16"?>
<CountryStats xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <CapitalsSerializable>
    <ValueTupleOfStringString>
      <Item1>France</Item1>
      <Item2>Paris</Item2>
    </ValueTupleOfStringString>
  </CapitalsSerializable>
</CountryStats>
```

这里呈现的适配器与您可能期望的完全不同，因为我们试图使类适应的 API 是`隐式的`——序列化机制被我们使用的序列化程序所隐藏，所以了解这个问题的唯一方法是通过反复试验。 <sup>2</sup>

这个例子对于可靠的原则来说有点模糊：一方面，我们将序列化问题分离出来。另一方面，这真的应该是类本身的一部分吗？如果我们可以用一些`[SerializeThis- Dictionary]`属性来修饰成员，并在其他地方处理转换过程，那就更简洁了。唉，这就是. NET 中序列化实现方式的局限性。

## 通用值适配器

与 C# 不同，在 C++中，泛型参数不必是类型：它们可以是文字。例如，您可以编写`template <int n> class X {}`，然后实例化一个类型为`X<42>`的类。在有些情况下，这种功能在 C# 中是必要的，即使这种语言不允许在泛型参数中使用值，我们也可以构建适配器来帮助我们使值适应泛型类型。

这背后的想法非常简单，所以为了让它变得有趣，我将加入一个额外的奖励：我们不仅要使用泛型值适配器模式，而且我们还将利用一些高级的泛型魔法来增加趣味。

首先，这是我提出的场景。假设您在数学或图形领域工作，并且想要不同大小和使用不同数据类型的(几何)向量。例如，您希望`Vector2i`是一个具有两个整数值的向量，而`Vector3f`是一个具有浮点值的三维向量。

我们真正想要的是有一个类`Vector<T, D>` ( `T =`类型，`D =`维度)，它将被定义为

```cs
public class Vector<T, D>
{
  protected T[] data;

  public Vector()
  {
    data = new T[D]; // impossible
  }
}
```

然后将其实例化为

```cs
var v = new Vector<int, 2>(); // impossible
```

在 C# 中，构造函数初始化和实例化都是不可能的。这个问题的解决方案并不漂亮：我们基本上在类中包装文字，比如 2、3 等等。为此，首先，我们定义一个返回整数的接口：

```cs
public interface IInteger
{
  int Value { get; }
}
```

现在，这个接口可以由具体的类来实现，这些类将产生值 2、3 等等。为了使用起来更简洁，我将所有这些放在一个类中，该类将充当类似于`enum`的实体：

```cs
public static class Dimensions
{
  public class Two : IInteger
  {
    public int Value => 2;
  }

  public class Three : IInteger
  {
    public int Value => 3;
  }
}
```

所以现在我们终于可以定义一个可以正确初始化数据的工作类了：

```cs
public class Vector<T, D>
  where D : IInteger, new()
{
    protected T[] data;

  public Vector()
  {
    data = new T[new D().Value];
  }
}
```

这种方法可能令人费解，但事实上，它确实有效。我们要求`D`是一个也有默认构造函数的`IInteger`，当初始化数据存储时，我们旋转一个`D`的实例并取其值。

要使用这个新类，您需要编写如下代码：

```cs
var v = new Vector<int, Dimensions.Two>();
```

或者，您可以通过定义继承类型来使事物可重用，例如：

```cs
public class Vector2i : Vector<int, Dimensions.Two> {}
// and then
var v = new Vector2i();
```

就这样，我们完成了对泛型值适配器模式的讨论。我相信你能理解，这个想法既琐碎又不幸，同时很丑陋。想象一下要做出`Dimensions.Three`、`Dimensions.Four`等等！不过，也许一些代码生成可以有所帮助。

现在，如果我放弃这个示例，让您从这一点开始自己照顾自己，那将是非常不公平的，所以让我们讨论一些关于如何将这个示例投入生产状态的想法。尽管这些想法并不是设计模式的核心，但是让这个`Vector`完全发挥作用的尝试带来了 C# 的一个棘手方面——即递归泛型。

让我们从显而易见的事情开始：我们希望以某种方式访问和修改向量中的数据，就像它是一个数组一样。一种简单的方法是简单地公开一个索引器：

```cs
public class Vector<T, D>
  where D : IInteger, new()
{
  // ... other members omitted
  public T this[int index]
  {
    get => data[index];
    set => data[index] = value;
  }
}
```

类似地，如果您决定继承，您可以为命名坐标创建额外的 getters 和 setters：

```cs
public class Vector2i : Vector<int, Dimensions.Two>
{
  public int X
  {
    get => data[0];
    set => data[0] = value;
  }
  // similarly for Y
}
```

理论上，您也可以将可预测的属性(如`X,Y,Z`)粘贴到基类中，但这可能会有点混乱，因为这样一来，您可能会有一个带有暴露的 Z 坐标的一维向量，在被访问时会简单地抛出一个异常。

不管怎样，有了这些设置，你现在可以如下初始化一个向量：

```cs
var v = new Vector2i();
v[0] = 123; // using an indexer
v.Y = 456; // using a property
```

当然，如果我们能以某种方式在构造函数中初始化数据，那就太好了。感谢`params`关键字，我们的 base `Vector`可以有一个接受任意数量参数的构造函数。我们只需要确保被初始化的数据大小正确：

```cs
public Vector(params T[] values)
{
  var requiredSize = new D().Value;
  data = new T[requiredSize];

  var providedSize = values.Length;

  for (int i = 0; i < Math.Min(requiredSize, providedSize); ++i)
  data[i] = values[i];
}
```

现在我们可以使用构造函数初始化一个向量；但是，我们不能这样真正初始化派生的`Vector2i`，除非我们创建一个转发构造函数：

```cs
public class Vector2i : Vector<int, Dimensions.Two>
{
  public Vector2i() {}
  public Vector2i(params int[] values) : base(values) {}
}
```

所以现在我们终于可以做一个`new Vector2i(2, 3)`了，一切都可以编译了。这实际上是实例化这些向量的两种可能方法之一，另一种涉及到工厂方法的使用。但是，在我们到达那里之前，让我们首先考虑一个问题，这个问题将会带来相当大的麻烦。

以下是我希望能够写的内容：

```cs
var v = new Vector2i(1, 2);
var vv = new Vector2i(3, 2);
var result = v + vv;
```

这是一个悲伤的故事。我们不能进入我们的`Vector<T, D>`并给它一个`operator +`。为什么不呢？因为`T`不局限于数字。可能是一个`Guid`什么的，添加两个 GUIDs 的操作没有定义。我们没有办法让 C# 将`T`约束为数字类型（其他语言，比如 Rust，已经解决了这个问题），所以我们唯一能让这一切工作的方法就是创建更多从`Vector`派生的类型——比如`VectorOfInt`、`VectorOfFloat`等等。

```cs
public class VectorOfInt<D> : Vector<int, D>
  where D : IInteger, new()
{
  public VectorOfInt() {}

  public VectorOfInt(params int[] values) : base(values) {}

  public static VectorOfInt<D> operator +
    (VectorOfInt<D> lhs, VectorOfInt<D> rhs)
  {
    var result = new VectorOfInt<D>();
    var dim = new D().Value;
    for (int i = 0; i < dim; i++)
    {
      result[i] = lhs[i] + rhs[i];
    }

    return result;
  }
}
```

从清单中可以看出，我们必须复制`Vector`的构造器 API，但是我们设法提供了一个很好的`operator +`实现，将两个向量加在一起。现在，我们需要做的就是修改我们的`Vector2i`，一切就绪：

```cs
public class Vector2i : VectorOfInt<Dimensions.Two>
{
  public Vector2i(params int[] values) : base(values)
  {
  }
}
```

注意一些有趣的事情：我们移除了无参数构造函数，因为不再需要它，因为它现在包含在`VectorOfInt`中。然而，我们仍然必须保留`params`构造函数，这样我们就可以初始化一个`Vector2i`实例。

## 使用工厂方法和递归泛型

这是我们可以考虑的最后一个复杂因素。假设您对到处进行这种构造函数传播并不感兴趣。假设你决定所有的派生类（`VectorOfInt`、`VectorOfFloat`、`Vector2i`等等）代替构造函数。）体内会有 *no* 构造函数。相反，我们决定所有这些类型的创建将由一个单独的`Vector<T, D>.Create()`工厂方法来处理。我们如何才能做到这一点？

这种情况并不简单，需要使用递归泛型。为什么呢？因为静态的`Vector.Create()`方法需要返回正确的类型。如果我调用`Vector3f.Create()`，我希望返回的是`Vector3f`，而不是`Vector<float`、`Dimensions.Three>`，也不是`VectorOfFloat<Dimensions.Three>`。

这意味着我们需要做一些修改。首先，`Vector`现在获得了一个新的泛型参数`TSelf`，引用了从它派生的类：

```cs
public abstract class Vector<TSelf, T, D>
  where D : IInteger, new()
  where TSelf : Vector<TSelf, T, D>, new()
{
  // ...
}
```

如您所见，`TSelf`被约束为`Vector<TSelf, T, D>`的继承者。现在，任何派生类型（比如，`VectorOfFloat`）都需要改为：

```cs
public class VectorOfFloat<TSelf, D>
  : Vector<TSelf, float, D>
  where D : IInteger, new()
  where TSelf : Vector<TSelf, float, D>, new()
{
  // wow, such empty!
}
```

注意，这个类不再有任何转发构造函数，因为我们计划使用工厂方法。类似地，您必须修改从`VectorOfFloat`派生的任何类，例如：

```cs
public class Vector3f
  : VectorOfFloat<Vector3f, Dimensions.Three>
{
  // empty again
}
```

注意`TSelf`是如何在层次结构中向上传播的：首先，`Vector3f`向上传播到`VectorOfFloat`，然后向上传播到`Vector`。这样，我们可以确定`Vector`知道它的工厂方法需要返回一个`Vector3f`。哦，说到工厂方法，我们终于可以写了！

```cs
public static TSelf Create(params T[] values)
{
  var result = new TSelf();
  var requiredSize = new D().Value;
  result.data = new T[requiredSize];

  var providedSize = values.Length;

  for (int i = 0; i < Math.Min(requiredSize, providedSize); ++i)
    result.data[i] = values[i];

  return result;
}
```

这就是`TSelf`派上用场的地方——它是我们工厂方法的返回类型。现在，无论您创建哪个派生类，创建该类的一个实例就像编写代码一样简单：

```cs
var coord = Vector3f.Create(3.5f, 2.2f, 1);
```

这就是了！自然地，`coord here`的类型是`Vector3f`——不需要施法或任何其他魔法。这是递归泛型允许你拥有的功能。以下是我们整个场景的示例：

![img/476082_2_En_7_Figa_HTML.jpg](img/476082_2_En_7_Figa_HTML.jpg)

## 依赖注入中的适配器

有些高级适配器场景可以由依赖注入框架（如 Autofac）很好地处理。不可否认，这里的方法与本章剩余部分讨论的“使组件 X 适应接口 Y”有些不同。

考虑一个场景，您的应用有一堆您想要调用的命令。每个命令都能够自己执行，仅此而已。

```cs
public interface ICommand
{
  void Execute();
}

public class SaveCommand : ICommand
{
  public void Execute()
  {
    Console.WriteLine("Saving current file");
  }
}

public class OpenCommand : ICommand
{
  public void Execute()
  {
    Console.WriteLine("Opening a file");
  }
}
```

现在，在您的编辑器中，您想要创建一组按钮。每个按钮被按下时，执行相应的命令。我们可以将按钮表示如下：

```cs
public class Button
{
  private ICommand command;
  private string name;

  public Button(ICommand command, string name)
  {
    this.command = command;
    this.name = name;
  }

  public void Click() { command.Execute(); }

  public void PrintMe()
  {
    Console.WriteLine($"I am a button called {name}");
  }
}
```

现在，这里有一个挑战：如何制作一个编辑器，为系统中注册的每个命令创建一个按钮？我们可以这样定义它：

```cs
public class Editor
{
  public IEnumerable<Button> Buttons { get; }

  public Editor(IEnumerable<Button> buttons)
  {
    Buttons = buttons;
  }
}
```

现在，我们可以用所有可能的命令建立一个依赖注入容器。我们还可以为每个命令添加一些元数据，存储其名称：

```cs
var b = new ContainerBuilder();
b.RegisterType<OpenCommand>()
  .As<ICommand>()
  .WithMetadata("Name", "Open");
b.RegisterType<SaveCommand>()
  .As<ICommand>()
  .WithMetadata("Name", "Save");
```

我们现在可以在 DI 容器中注册一个适配器，它将为每个注册的命令构造一个`Button`，此外，还将从每个命令中获取元数据`Name`值，并将其作为第二个构造函数参数传递：

```cs
b.RegisterAdapter<Meta<ICommand>, Button>(cmd =>
        new Button(cmd.Value, (string)cmd.Metadata["Name"]));
```

我们现在可以注册`Editor`本身并构建容器。当我们解析编辑器时，它的构造函数将收到一个`IEnumerable<Button>`，每个注册的命令都有一个按钮：

```cs
b.RegisterType<Editor>();

using var c = b.Build();
var editor = c.Resolve<Editor>();
foreach (var btn in editor.Buttons) btn.PrintMe();
// I am a button called Open
// I am a button called Save
```

因此，正如您所看到的，虽然这不是传统意义上的适配器，但它允许我们在符合某些标准的一组类型和与这些类型相关的一组实例之间实施一对一的对应。

## .NET 框架中的适配器

.NET 框架中有许多适配器模式的用途，包括以下内容：

*   位于`System.Data`的提供者，比如`SqlCommand`，使用 SQL 修改 OOP 定义的数据库命令或查询。每个 ADO.NET 提供程序都是特定数据库类型的适配器。
*   数据库数据适配器——继承自`DbDataAdapter`的类型——执行类似的、更高级别的操作。在内部，它们表示一组数据命令和到特定数据源（通常是数据库）的连接，它们的目标是填充一个`DataSet`并更新数据源。
*   LINQ 提供者也是适配器，每个都通过 LINQ 操作符（`Select`、`Where`等）调整一些底层存储技术以供使用。表达式树存在的主要目的是将传统的 C# lambda 函数翻译成其他查询语言和机制，如 SQL。
*   流适配器（例如，`TextReader`、`StreamWriter`）适配流以将特定类型的数据（二进制、文本）读入特定类型的对象。例如，`StringWriter`写入由`StringBuilder`保存的缓冲区。
*   WPF 使用`IValueConverter`接口允许将文本字段绑定到数值上。与这里的大多数适配器不同，这个适配器是双向的，这意味着接口可以双向适应：对数值字段/属性的更改被转换成显示在控件中的文本，反之，输入到控件中的文本被解析并转换成数值。
*   C# 中与互操作相关的实体代表适配器模式。例如，您编写虚拟 P/Invoke 类型允许您修改 C/C++ 库以满足您的 C# 需求。运行时可调用包装器（RCW）也是如此，它允许托管类和 COM 组件进行交互，尽管它们有明显的接口差异。

## 摘要

适配器是一个非常简单的概念：它允许您将您拥有的接口适配到您需要的接口。适配器的唯一真正问题是，在适配过程中，您有时会生成临时数据，以满足以目标 API 可接受的形式表示数据的相关需求。当这种情况发生时，我们求助于缓存：确保新数据只在必要时生成。如果我们用一个特殊的键实现缓存，我们需要确保冲突是不可能的，或者得到适当的处理。如果我们使用对象本身作为底层键，`GetHashCode()`和`Equals()`的存在为我们解决了这个问题。

作为额外的优化，我们可以确保适配器不会立即生成临时变量，而是只在实际需要时才生成它们。进一步的优化是可能的，但是是特定于域的：例如，在我们的例子中，行可以是其他行的一部分，这将让我们进一步节省所创建的`Point`对象的数量。

# 桥

在设计软件时，一个非常常见的情况是所谓的*状态空间爆炸*，其中表示所有可能状态所需的相关实体的数量以笛卡尔乘积的方式“爆炸”。例如，如果你有不同颜色的圆和正方形，你可能会得到像`RedSquare`/`BlueSquare`/`RedCircle`/`BlueCircle` and so on`这样的类。显然没人希望如此。

相反，我们所做的是把事物联系起来，有不同的方式来做到这一点。例如，如果对象颜色只是一个特征，我们就创建一个`enum`。但是如果 color 有可变的字段、属性或行为，我们就不能把自己限制在一个`enum`中：如果我们这样做了，我们就会在不相关的类中有大量的`if/switch`语句。再说一次，这不是我们想要的。

桥模式本质上是使用引用来连接一个对象的组成部分。不是很令人兴奋，是吗？好吧，我可以在我们探索的最后提供一些令人兴奋的东西，但是我们首先需要看一下该模式的一个常规实现。

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">
Footnotes

1.  如果你像我一样是欧洲人，并想抱怨每个人都应该使用欧洲插头和插座：*不*，英国插头的设计在技术上更好，也更安全，所以如果我们确实想要一个标准，英国的将是一个选择。
2.  如果可以，你真的想使用第三方序列化组件。.NET 中支持二进制和 XML 序列化是非常不完整的，有许多令人不快的警告。如果您使用像 JSON.NET 这样的 JSON 序列化器，前面描述的问题都不会成为问题。
</aside>