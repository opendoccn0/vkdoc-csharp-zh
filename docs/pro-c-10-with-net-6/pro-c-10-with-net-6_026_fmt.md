# 第 11 章 ■ 高级 C#语言特性

```csharp
// 伪代码：Point p4 = Point.operator- (p1, p2)
Point p4 = p1 - p2;
```

经过此番更新，你的程序现在可以编译通过，并且你会发现可以对 `Point` 对象进行加法和减法运算，如下输出所示：

```
***** 重载运算符的乐趣 *****
ptOne = [100, 100]
ptTwo = [40, 40]
ptOne + ptTwo: [140, 140]
ptOne - ptTwo: [60, 60]
```

重载二元运算符时，并不要求传入的两个参数必须是同一类型。只要逻辑合理，其中一个参数可以是不同的类型。例如，下面是一个重载的 `+` 运算符，它允许调用者基于数值调整来获得一个新的 `Point`：

```csharp
public class Point
{
    ...
    public static Point operator + (Point p1, int change)
        => new Point(p1.X + change, p1.Y + change);

    public static Point operator + (int change, Point p1)
        => new Point(p1.X + change, p1.Y + change);
}
```

请注意，如果你希望参数可以按任意顺序传递，就需要同时定义这两个方法（也就是说，你不能只定义其中一个方法，然后指望编译器自动支持另一个）。现在你可以像下面这样使用这些新版本的 `operator +`：

```csharp
// 输出 [110, 110]。
Point biggerPoint = ptOne + 10;
Console.WriteLine("ptOne + 10 = {0}", biggerPoint);

// 输出 [120, 120]。
Console.WriteLine("10 + biggerPoint = {0}", 10 + biggerPoint);
Console.WriteLine();
```

## 关于 `+=` 和 `-=` 运算符

如果你是从 C++ 背景转到 C#，可能会为无法重载复合赋值运算符（`+=`、`-=` 等）而感到遗憾。不必沮丧。在 C# 中，只要某个类型重载了相关的二元运算符，复合赋值运算符就会自动被模拟出来。因此，既然 `Point` 结构已经重载了 `+` 和 `-` 运算符，你就可以编写如下代码：

```csharp
// 重载二元运算符会自动获得复合赋值运算符。
...
// 自动获得的 +=
Point ptThree = new Point(90, 5);
Console.WriteLine("ptThree = {0}", ptThree);
Console.WriteLine("ptThree += ptTwo: {0}", ptThree += ptTwo);

// 自动获得的 -=
Point ptFour = new Point(0, 500);
Console.WriteLine("ptFour = {0}", ptFour);
Console.WriteLine("ptFour -= ptThree: {0}", ptFour -= ptThree);
Console.ReadLine();
```

## 重载一元运算符

C# 也允许你重载各种一元运算符，例如 `++` 和 `--`。重载一元运算符时，同样必须使用 `static` 关键字和 `operator` 关键字；不过，在这种情况下，你只需传入一个与定义类/结构类型相同的单一参数。例如，如果你用以下重载运算符来更新 `Point`：

```csharp
public class Point
{
    ...
    // 为传入的 Point 的 X/Y 值各加 1。
    public static Point operator ++(Point p1)
        => new Point(p1.X + 1, p1.Y + 1);

    // 为传入的 Point 的 X/Y 值各减 1。
    public static Point operator --(Point p1)
        => new Point(p1.X - 1, p1.Y - 1);
}
```

你就可以像这样对 `Point` 的 `X` 和 `Y` 值进行递增和递减操作：

```csharp
...
// 对 Point 应用 ++ 和 -- 一元运算符。
Point ptFive = new Point(1, 1);
Console.WriteLine("++ptFive = {0}", ++ptFive); // [2, 2]
Console.WriteLine("--ptFive = {0}", --ptFive); // [1, 1]

// 以后缀递增/递减的方式应用相同运算符。
Point ptSix = new Point(20, 20);
Console.WriteLine("ptSix++ = {0}", ptSix++); // [20, 20]
Console.WriteLine("ptSix-- = {0}", ptSix--); // [21, 21]
Console.ReadLine();
```

请注意，在上述代码示例中，你以两种不同的方式应用了自定义的 `++` 和 `--` 运算符。在 C++ 中，可以分别重载前缀和后缀的递增/递减运算符。这在 C# 中是不可能的。不过，递增/递减的返回值会自动“正确”处理，无需额外工作（例如，对于重载的 `++` 运算符，`pt++` 在表达式中会以未修改的对象值参与运算，而 `++pt` 则会在表达式使用前应用新值）。

## 重载相等运算符

你可能还记得第[6](https://doi.org/10.1007/978-1-4842-7869-7_6)章的内容，`System.Object.Equals()` 可以被重写，以便在引用类型之间执行基于值（而非基于引用）的比较。如果你选择重写 `Equals()`（以及通常相关的 `System.Object.GetHashCode()` 方法），那么重载相等运算符（`==` 和 `!=`）就很简单了。为了说明这一点，以下是更新后的 `Point` 类型：

```csharp
// 这个版本的 Point 也重载了 == 和 != 运算符。
public class Point
{
    ...
    public override bool Equals(object o)
        => o.ToString() == this.ToString();
    public override int GetHashCode()
        => this.ToString().GetHashCode();

    // 现在让我们重载 == 和 != 运算符。
    public static bool operator ==(Point p1, Point p2)
        => p1.Equals(p2);
    public static bool operator !=(Point p1, Point p2)
        => !p1.Equals(p2);
}
```

请注意，`operator ==` 和 `operator !=` 的实现只是简单地调用了重写的 `Equals()` 方法来完成大部分工作。鉴于此，你现在可以像下面这样使用你的 `Point` 类：

```csharp
// 使用重载的相等运算符。
...
Console.WriteLine("ptOne == ptTwo : {0}", ptOne == ptTwo);
Console.WriteLine("ptOne != ptTwo : {0}", ptOne != ptTwo);
Console.ReadLine();
```

如你所见，使用广为人知的 `==` 和 `!=` 运算符来比较两个对象，比调用 `Object.Equals()` 方法要直观得多。如果你为某个类重载了相等运算符，请记住，C# 要求如果你重写了 `==` 运算符，则必须同时重写 `!=` 运算符（如果你忘记了，编译器会提醒你）。

## 重载比较运算符

在第[8](https://doi.org/10.1007/978-1-4842-7869-7_8)章中，你学习了如何实现 `IComparable` 接口来比较两个相似对象之间的关系。实际上，你也可以为同一个类重载比较运算符（`<`、`>`、`<=` 和 `>=`）。

与相等运算符一样，C# 要求如果你重载了 `<`，则必须同时重载 `>`。`<=` 和 `>=` 运算符也是如此。如果 `Point` 类型重载了这些比较运算符，对象使用者现在就可以像下面这样比较 `Point` 对象了：

```
// 使用重载的 < 和 > 运算符。
...
Console.WriteLine("ptOne < ptTwo : {0}", ptOne < ptTwo);
Console.WriteLine("ptOne > ptTwo : {0}", ptOne > ptTwo);
Console.ReadLine();
```

假设你已经实现了 `IComparable` 接口（或者更好的泛型版本），那么重载比较运算符就很简单了。以下是更新后的类定义：

```
// Point 现在也可以使用比较运算符进行比较。
public class Point : IComparable<Point>
{
    ...
    public int CompareTo(Point other)
    {
        if (this.X > other.X && this.Y > other.Y)
        {
            return 1;
        }
        if (this.X < other.X && this.Y < other.Y)
        {
            return -1;
        }
        return 0;
    }

    public static bool operator <(Point p1, Point p2)
        => p1.CompareTo(p2) < 0;
    public static bool operator >(Point p1, Point p2)
        => p1.CompareTo(p2) > 0;
    public static bool operator <=(Point p1, Point p2)
        => p1.CompareTo(p2) <= 0;
    public static bool operator >=(Point p1, Point p2)
        => p1.CompareTo(p2) >= 0;
}
```

## 关于运算符重载的最终思考

如你所见，C# 提供了构建类型的能力，这些类型可以对各种内在的、广为人知的运算符做出独特的响应。现在，在你着手改造所有类以支持此类行为之前，必须确保你将要重载的运算符在宏观世界中具有某种逻辑意义。

例如，假设你为 `MiniVan` 类重载了乘法运算符。将两个 `MiniVan` 对象相乘到底意味着什么？没什么意义。实际上，看到下面这种对 `MiniVan` 对象的使用方式，会让你的队友感到困惑：

```
// 哈？！这太不直观了...
MiniVan newVan = myVan * yourVan;
```

通常，只有在构建原子数据类型时，重载运算符才是有用的。向量、矩阵（`matrices`）、文本（`text`）、点（`points`）、形状（`shapes`）、集合（`sets`）等是运算符重载的良好候选。人、经理、汽车、数据库连接和网页则不是。经验法则是：如果重载运算符使用户更难理解类型的功能，就不要这样做。请明智地使用此功能。

## 理解自定义类型转换

现在让我们研究与运算符重载密切相关的一个主题：自定义类型转换。为了给讨论奠定基础，让我们快速回顾一下数值数据与相关类类型之间的显式和隐式转换的概念。

### 回顾：数值转换

就内置数值类型（`sbyte`、`int`、`float`等）而言，当你尝试将较大的值存储在较小的容器中时，需要执行`显式转换`，因为这可能导致数据丢失。基本上，这是你告诉编译器的方式：“别管我，我知道我在做什么。”相反，当你尝试将较小的类型放入不会导致数据丢失的目标类型时，`隐式转换`会自动发生。

```
int a = 123;
long b = a; // 从 int 到 long 的隐式转换。
int c = (int) b; // 从 long 到 int 的显式转换。
```

### 回顾：相关类类型之间的转换

如第 [6](https://doi.org/10.1007/978-1-4842-7869-7_6) 章所示，类类型可以通过经典继承（“is-a”关系）相关联。在这种情况下，C# 转换过程允许你在类层次结构中向上和向下进行强制转换。例如，派生类总是可以隐式地转换为基类型。但是，如果你想将基类类型存储在派生变量中，则必须执行显式强制转换，如下所示：

```
// 两个相关的类类型。
class Base{}
class Derived : Base{}

// 派生类到基类的隐式转换。
Base myBaseType;
myBaseType = new Derived();

// 必须显式转换才能将基类引用存储在派生类型中。
Derived myDerivedType = (Derived)myBaseType;
```

这种显式强制转换之所以有效，是因为 `Base` 和 `Derived` 类通过经典继承相关联，并且 `myBaseType` 被构造为 `Derived` 的实例。但是，如果 `myBaseType` 是 `Base` 的实例，则强制转换会抛出 `InvalidCastException`。如果对强制转换是否会失败有任何疑问，你应该使用 `as` 关键字，如第 [6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)所述。以下是重新修改以演示此点的示例：

```
// 派生类到基类的隐式转换。
Base myBaseType2 = new();

// 抛出 InvalidCastException
//Derived myDerivedType2 = (Derived)myBaseType2 as Derived;

// 无异常，myDerivedType2 为 null
Derived myDerivedType2 = myBaseType2 as Derived;
```

然而，如果你有两个处于*不同层次结构*中、没有共同父类（除了 `System.Object`）且需要转换的类类型，该怎么办？鉴于它们不通过经典继承相关联，典型的强制转换操作无济于事（并且你会收到编译器错误！）。

与此相关，考虑值类型（结构体）。假设你有两个名为 `Square` 和 `Rectangle` 的结构体。鉴于结构体不能利用经典继承（因为它们总是密封的），你没有自然的方法在这些看似相关的类型之间进行强制转换。

虽然你可以在结构体中创建辅助方法（例如 `Rectangle.ToSquare()`），但 C# 允许你构建自定义转换例程，使你的类型能够响应 `()` 强制转换运算符。因此，如果你正确配置了结构体，你将能够使用以下语法在它们之间进行显式转换，如下所示：

```
// 将 Rectangle 转换为 Square！
Rectangle rect = new Rectangle
{
    Width = 3;
    Height = 10;
}
Square sq = (Square)rect;
```

## 创建自定义转换例程

首先创建一个名为 `CustomConversions` 的新控制台应用程序项目。C# 提供了两个关键字 `explicit` 和 `implicit`，你可以使用它们来控制类型在尝试转换期间的行为。假设你有以下结构体定义：
```

## 自定义转换

```csharp
namespace CustomConversions;

public struct Rectangle
{
    public int Width { get; set; }
    public int Height { get; set; }

    public Rectangle(int w, int h)
    {
        Width = w;
        Height = h;
    }

    public void Draw()
    {
        for (int i = 0; i < Height; i++)
        {
            for (int j = 0; j < Width; j++)
            {
                Console.Write("*");
            }
            Console.WriteLine();
        }
    }

    public override string ToString() => $"[Width = {Width}; Height = {Height}]";
}

namespace CustomConversions;
public struct Square
{
    public int Length { get; set; }

    public Square(int l) : this()
    {
        Length = l;
    }

    public void Draw()
    {
        for (int i = 0; i < Length; i++)
        {
            for (int j = 0; j < Length; j++)
            {
                Console.Write("*");
            }
            Console.WriteLine();
        }
    }

    public override string ToString() => $"[Length = {Length}]";

    // Rectangles can be explicitly converted into Squares.
    public static explicit operator Square(Rectangle r)
    {
        Square s = new Square { Length = r.Height };
        return s;
    }
}
```

请注意，此版本的 `Square` 类型定义了一个显式转换运算符。与重载运算符的过程类似，转换例程使用了 C# 的 `operator` 关键字，并结合 `explicit` 或 `implicit` 关键字，并且必须定义为 `static`。传入的参数是你要`从`其转换的实体，而运算符类型是你要`转换到`的实体。

在本例中，假设正方形（一种所有边等长的几何图形）可以通过矩形的高度获得。因此，你可以自由地将 `Rectangle` 转换为 `Square`，如下所示：

```csharp
using CustomConversions;

Console.WriteLine("***** Fun with Conversions *****\n");

// 创建一个矩形。
Rectangle r = new Rectangle(15, 4);
Console.WriteLine(r.ToString());
r.Draw();
Console.WriteLine();

// 将 r 转换为 Square，
// 基于 Rectangle 的高度。
Square s = (Square)r;
Console.WriteLine(s.ToString());
s.Draw();
Console.ReadLine();
```

你可以在此处看到输出：

```
***** Fun with Conversions *****
[Width = 15; Height = 4]
***************
***************
***************
***************
[Length = 4]
****
****
****
****
```

虽然在同一个作用域内将 `Rectangle` 转换为 `Square` 可能并没有多大帮助，但假设你有一个设计为接受 `Square` 参数的函数。

```csharp
// 此方法需要一个 Square 类型。
static void DrawSquare(Square sq)
{
    Console.WriteLine(sq.ToString());
    sq.Draw();
}
```

使用你在 `Square` 类型上定义的显式转换操作，你现在可以通过显式强制转换传入 `Rectangle` 类型进行处理，如下所示：

```csharp
// 将 Rectangle 转换为 Square 以调用方法。
Rectangle rect = new Rectangle(10, 5);
DrawSquare((Square)rect);
Console.ReadLine();
```

### `Square` 类型的其他显式转换

既然你可以将 `Rectangle` 显式转换为 `Square`，那么让我们检查一些额外的显式转换。鉴于正方形在所有边上都是对称的，提供一个显式转换例程可能很有用，该例程允许调用者从整数类型转换为 `Square`（当然，其边长将等于传入的整数）。同样，如果你更新 `Square` 使得调用者可以`从` `Square` 转换为 `int` 呢？以下是调用逻辑：

```csharp
// 将 int 转换为 Square。
Square sq2 = (Square)90;
Console.WriteLine("sq2 = {0}", sq2);

// 将 Square 转换为 int。
int side = (int)sq2;
Console.WriteLine("Side length of sq2 = {0}", side);
Console.ReadLine();
```

以下是 `Square` 类的更新：

```csharp
public struct Square
{
    // ...
    public static explicit operator Square(int sideLength)
    {
        Square newSq = new Square { Length = sideLength };
        return newSq;
    }

    public static explicit operator int (Square s) => s.Length;
}
```

老实说，将 `Square` 转换为整数可能不是最直观（或最有用）的操作（毕竟，你很可能可以直接将这些值传递给构造函数）。然而，它确实指出了关于自定义转换例程的一个重要事实：编译器并不关心你转换的是什么类型，只要你的代码在语法上是正确的。

因此，就像重载运算符一样，仅仅因为你`可以`为给定类型创建显式强制转换操作，并不意味着你`应该`这样做。通常，当你创建结构类型时，这种技术最为有用，因为它们无法参与经典的继承（在继承中，强制转换是免费的）。

### 定义隐式转换例程

到目前为止，你已经创建了各种自定义的`显式`转换操作。但是，下面的`隐式`转换呢？

第 11 章 ■ 高级 C#语言特性

...

```csharp
Square s3 = new Square {Length = 83};

// 尝试进行隐式转换？
Rectangle rect2 = s3;

Console.ReadLine();
```

这段代码无法编译，因为你没有为 `Rectangle` 类型提供隐式转换例程。现在有一个关键点：如果在同一类型上定义的显式和隐式转换函数的返回类型或参数集没有区别，那么同时定义它们是非法的。这似乎是一个限制；然而，第二个关键点是：当一个类型定义了`隐式`转换例程时，调用者使用`显式`强制转换语法是合法的！

感到困惑了吗？为了澄清，让我们使用 C# 的 `implicit` 关键字为 `Rectangle` 结构添加一个隐式转换例程（注意，以下代码假设生成的 `Rectangle` 的宽度是通过将 `Square` 的边长乘以 2 来计算的）：

# 第 11 章 ■ 高级 C#语言特性

```csharp
public struct Rectangle
{
    ...
    public static implicit operator Rectangle(Square s)
    {
        Rectangle r = new Rectangle
        {
            Height = s.Length,
            Width = s.Length * 2 // 假设新 Rectangle 的宽度为（长度 x 2）。
        };
        return r;
    }
}
```

通过此更新，你现在可以在类型之间进行转换，如下所示：

```csharp
// 隐式转换正常！
Square s3 = new Square { Length= 7};
Rectangle rect2 = s3;
Console.WriteLine("rect2 = {0}", rect2);

// 显式转换语法仍然正常！
Square s4 = new Square {Length = 3};
Rectangle rect3 = (Rectangle)s4;
Console.WriteLine("rect3 = {0}", rect3);

Console.ReadLine();
```

至此，关于定义自定义转换例程的讨论就结束了。与重载运算符一样，请记住，这种语法只是“普通”成员函数的一种简写表示法，因此它始终是可选的。然而，如果使用得当，自定义结构可以更自然地使用，因为它们可以被视为通过继承关联的真正类类型。

## 理解扩展方法

.NET 3.5 引入了*扩展方法*的概念，它允许你向类或结构添加新方法或属性，而无需以任何直接方式修改原始类型。那么，这在哪些情况下会有帮助呢？请考虑以下可能性。

首先，假设你有一个已投入生产的类。随着时间的推移，很明显这个类应该支持一些新成员。如果你直接修改当前的类定义，就有可能破坏使用它的旧代码库的向后兼容性，因为这些旧代码库可能不是用最新的类定义编译的。确保向后兼容性的一种方法是从现有父类创建一个新的派生类；然而，现在你需要维护两个类。众所周知，代码维护是软件工程师工作中最不吸引人的部分。

现在考虑这种情况。假设你有一个结构（或者可能是一个密封类），并且想要添加新成员，使其在你的系统中表现出多态行为。由于结构和密封类无法被扩展，你唯一的选择就是将成员添加到该类型中，这再次冒着破坏向后兼容性的风险！

使用扩展方法，你可以在不创建子类且不修改类型本身的情况下修改类型。

直接来说，关键在于：只有当扩展方法已在当前项目中引用后，新功能才会提供给相应类型。

### 定义扩展方法

定义扩展方法时，第一个限制是它们必须定义在静态类中（参见第[5](https://doi.org/10.1007/978-1-4842-7869-7_5)章）；因此，每个扩展方法都必须使用`static`关键字声明。第二点是，所有扩展方法都通过在被修饰方法的第一个（且仅限第一个）参数上使用`this`关键字来标记。这个“`this`限定”的参数代表被扩展的对象。

为了说明这一点，创建一个名为`ExtensionMethods`的新控制台应用程序项目。现在，假设你正在编写一个名为`MyExtensions`的类，该类定义了两个扩展方法。第一个方法允许任何对象使用一个名为`DisplayDefiningAssembly()`的新方法，该方法利用`System.Reflection`命名空间中的类型来显示包含该类型的程序集的名称。

> **注意**：你将在第[17](https://doi.org/10.1007/978-1-4842-7869-7_17)章正式学习反射 API。如果你不熟悉这个主题，只需理解反射允许你在运行时发现程序集、类型和类型成员的结构。

第二个扩展方法名为`ReverseDigits()`，允许任何`int`类型获取其自身的一个新版本，其中数字被逐位反转。例如，如果一个值为`1234`的整数调用了`ReverseDigits()`，则返回的整数将被设置为`4321`。请考虑以下类实现（如果你在跟着做，请确保导入了`System.Reflection`命名空间）：

```csharp
using System.Reflection;

namespace MyExtensionMethods;

static class MyExtensions
{
    // This method allows any object to display the assembly
    // it is defined in.
    public static void DisplayDefiningAssembly(this object obj)
    {
        Console.WriteLine("{0} lives here: => {1}\n",
            obj.GetType().Name,
            Assembly.GetAssembly(obj.GetType()).GetName().Name);
    }

    // This method allows any integer to reverse its digits.
    // For example, 56 would return 65.
    public static int ReverseDigits(this int i)
    {
        // Translate int into a string, and then
        // get all the characters.
        char[] digits = i.ToString().ToCharArray();

        // Now reverse items in the array.
        Array.Reverse(digits);

        // Put back into string.
        string newDigits = new string(digits);

        // Finally, return the modified string back as an int.
        return int.Parse(newDigits);
    }
}
```

再次注意，每个扩展方法的第一个参数在定义参数类型之前，都使用了`this`关键字进行限定。扩展方法的第一个参数始终代表被扩展的类型。鉴于`DisplayDefiningAssembly()`被设计为扩展`System.Object`，每个类型现在都拥有了这个新成员，因为`Object`是.NET 平台中所有类型的父类。然而，`ReverseDigits()`被设计为仅扩展整数类型；因此，如果非整数类型尝试调用此方法，你将收到编译时错误。

> **注意**：请理解，一个给定的扩展方法可以有多个参数，但*只有*第一个参数可以用`this`限定。其他参数将被视为方法使用的普通传入参数。

### 调用扩展方法

现在你已经有了这些扩展方法，请考虑以下代码示例，该示例将扩展方法应用于基类库中的各种类型：

```csharp
using MyExtensionMethods;

Console.WriteLine("***** Fun with Extension Methods *****\n");

// The int has assumed a new identity!
int myInt = 12345678;
myInt.DisplayDefiningAssembly();

// So has the DataSet!
System.Data.DataSet d = new System.Data.DataSet();
d.DisplayDefiningAssembly();

// Use new integer functionality.
Console.WriteLine("Value of myInt: {0}", myInt);
Console.WriteLine("Reversed digits of myInt: {0}", myInt.ReverseDigits());
Console.ReadLine();
```

以下是输出结果：

```
***** Fun with Extension Methods *****
Int32 lives here: => System.Private.CoreLib
DataSet lives here: => System.Data.Common
Value of myInt: 12345678
Reversed digits of myInt: 87654321
```

### 导入扩展方法

当你定义一个包含扩展方法的类时，它无疑会被定义在一个命名空间内。如果这个命名空间与使用扩展方法的命名空间不同，你就需要使用预期的 C# `using` 关键字。当你这样做时，你的代码文件就可以访问被扩展类型的所有扩展方法。记住这一点很重要，因为如果你没有显式导入正确的命名空间，这些扩展方法对于该 C# 代码文件来说是不可用的。

实际上，虽然扩展方法表面上看起来是全局性的，但它们实际上仅限于定义它们的命名空间或导入它们的命名空间。回想一下，你将 `MyExtensions` 类包装到了一个名为 `MyExtensionMethods` 的命名空间中，如下所示：

```csharp
namespace MyExtensionMethods;

static class MyExtensions
{
    ...
}
```

要使用该类中的扩展方法，你需要显式导入 `MyExtensionMethods` 命名空间，就像我们在用于运行示例的顶级语句中所做的那样。

## 扩展实现特定接口的类型

到目前为止，你已经了解了如何通过扩展方法为类（以及间接地，遵循相同语法的结构）添加新功能。还可以定义一个扩展方法，使其只能扩展实现了正确接口的类或结构。例如，你可以这样说：“如果一个类或结构实现了 `IEnumerable<T>`，那么该类型将获得以下新成员。”当然，也可以要求一个类型支持任何接口，包括你自定义的接口。

为了说明这一点，创建一个名为 `InterfaceExtensions` 的新控制台应用程序项目。这里的目标是为任何实现了 `IEnumerable` 的类型添加一个新方法，这包括任何数组和许多非泛型集合类（回顾第 10 章，泛型 `IEnumerable<T>` 接口扩展了非泛型 `IEnumerable` 接口）。将以下扩展类添加到你的新项目中：

```csharp
namespace InterfaceExtensions;

static class AnnoyingExtensions
{
    public static void PrintDataAndBeep(
        this System.Collections.IEnumerable iterator)
    {
        foreach (var item in iterator)
        {
            Console.WriteLine(item);
            Console.Beep();
        }
    }
}
```

鉴于 `PrintDataAndBeep()` 方法可以被任何实现了 `IEnumerable` 的类或结构使用，你可以通过以下代码进行测试：

```csharp
using InterfaceExtensions;

Console.WriteLine("***** Extending Interface Compatible Types *****\n");

// System.Array 实现了 IEnumerable!
string[] data =
{ "Wow", "this", "is", "sort", "of", "annoying",
  "but", "in", "a", "weird", "way", "fun!"};
data.PrintDataAndBeep();

Console.WriteLine();

// List<T> 实现了 IEnumerable!
List<int> myInts = new List<int>() {10, 15, 20};
myInts.PrintDataAndBeep();

Console.ReadLine();
```

至此，我们对 C# 扩展方法的探讨就结束了。请记住，当你想要扩展一个类型的功能，但又不想为了多态的目的而创建子类（或者如果类型是密封的，则无法创建子类）时，这个语言特性会非常有用。正如你将在本书后面看到的，扩展方法在 LINQ API 中扮演着关键角色。实际上，你会看到在 LINQ API 中，最常见的被扩展项之一就是实现了（惊喜！）`IEnumerable` 泛型版本的类或结构。

## 扩展方法 `GetEnumerator` 支持（C# 9.0 新特性）

在 C# 9.0 之前，要在类上使用 `foreach`，`GetEnumerator()` 方法必须直接定义在该类上。从 C# 9.0 开始，`foreach` 方法会检查该类上的扩展方法，如果找到了 `GetEnumerator()` 方法，就会使用该方法来获取该类的 `IEnumerator`。为了演示这一点，添加一个名为 `ForEachWithExtensionMethods` 的新控制台应用程序，并添加第 8 章中 `Car` 和 `Garage` 类的简化版本。

```csharp
//Car.cs
namespace ForEachWithExtensionMethods;

class Car
{
    // Car 属性。
    public int CurrentSpeed {get; set;} = 0;
    public string PetName {get; set;} = "";

    // 构造函数。
    public Car() {}
    public Car(string name, int speed)
    {
        CurrentSpeed = speed;
        PetName = name;
    }
    // 检查 Car 是否过热。
}
```

```csharp
//Garage.cs
namespace ForEachWithExtensionMethods;

class Garage
{
    public Car[] CarsInGarage { get; set; }

    // 启动时填充一些 Car 对象。
    public Garage()
    {
        CarsInGarage = new Car[4];
        CarsInGarage[0] = new Car("Rusty", 30);
        CarsInGarage[1] = new Car("Clunker", 55);
        CarsInGarage[2] = new Car("Zippy", 30);
        CarsInGarage[3] = new Car("Fred", 30);
    }
}
```

请注意，`Garage` 类没有实现 `IEnumerable`，也没有 `GetEnumerator()` 方法。`GetEnumerator()` 方法是通过 `GarageExtensions` 类添加的，如下所示：

```csharp
using System.Collections;

namespace ForEachWithExtensionMethods;

static class GarageExtensions
{
    public static IEnumerator GetEnumerator(this Garage g)
        => g.CarsInGarage.GetEnumerator();
}
```

测试这个新特性的代码与第 8 章中测试 `GetEnumerator()` 方法的代码相同。将 `Program.cs` 更新为以下内容：

```csharp
using ForEachWithExtensionMethods;

Console.WriteLine("***** Support for Extension Method GetEnumerator *****\n");

Garage carLot = new Garage();

// 遍历集合中的每辆车？
foreach (Car c in carLot)
{
    Console.WriteLine("{0} is going {1} MPH",
        c.PetName, c.CurrentSpeed);
}
```

你会看到代码可以工作，并在控制台打印出汽车列表及其速度。

```
***** Support for Extension Method GetEnumerator *****
Rusty is going 30 MPH
Clunker is going 55 MPH
Zippy is going 30 MPH
Fred is going 30 MPH
```

> **注意：** 这个新特性有一个潜在的缺点，即那些原本不打算被 `foreach` 遍历的类现在也可能被 `foreach` 遍历。

### 理解匿名类型

作为一名面向对象的程序员，你知道定义类来表示你试图建模的某个项目的状态和功能的好处。可以肯定的是，当你需要定义一个旨在跨项目重用、并通过一组方法、事件、属性和自定义构造函数提供大量功能的类时，创建一个新的 C# 类是常见的做法。

然而，有时你只想定义一个类来建模一组封装好的（且以某种方式相关的）数据点，而不需要任何关联的方法、事件或其他专门功能。此外，如果这个类型只被程序中的少数几个方法使用呢？当你完全清楚这个类只会在少数几个地方使用时，像下面这样定义一个完整的类定义会相当麻烦。为了强调这一点，以下是当你需要创建一个遵循典型基于值语义的“简单”数据类型时，你可能需要做的事情的大致轮廓：

```csharp
class SomeClass
{
    // 定义一组私有成员变量...
    // 为每个成员变量创建一个属性...
    // 重写 ToString() 以考虑关键成员变量...
    // 重写 GetHashCode() 和 Equals() 以支持基于值的相等性...
}
```

如你所见，事情并非如此简单。你不仅需要编写相当数量的代码，还要在系统中维护另一个类。对于此类临时数据，即时创建自定义数据类型会非常有用。例如，假设你需要构建一个接收一组传入参数的自定义方法。你希望利用这些参数创建一个新的数据类型，用于该方法的作用域内。此外，你还希望使用典型的 `ToString()` 方法快速打印此数据，或许还能使用 `System.Object` 的其他成员。通过匿名类型语法，你可以轻松实现这一点。

## 定义匿名类型

定义匿名类型时，需要使用 `var` 关键字（参见第 3 章）结合对象初始化语法（参见第 5 章）。你必须使用 `var` 关键字，因为编译器会在编译时自动生成一个新的类定义（你在 C# 代码中永远看不到这个类的名称）。初始化语法用于告诉编译器为新创建的类型创建私有支持字段和（只读）属性。

为了说明这一点，创建一个名为 `AnonymousTypes` 的控制台应用程序项目。现在，将以下方法添加到 `Program.cs` 文件中，该方法利用传入的参数数据即时组合一个新类型：

```csharp
static void BuildAnonymousType( string make, string color, int currSp )
{
    // 使用传入参数构建匿名类型。
    var car = new { Make = make, Color = color, Speed = currSp };

    // 注意，现在你可以使用此类型获取属性数据！
    Console.WriteLine("你有一辆 {0} 色的 {1}，时速 {2} 英里", car.Color, car.Make, car.Speed);

    // 匿名类型对 System.Object 的每个虚方法都有自定义实现。例如：
    Console.WriteLine("ToString() == {0}", car.ToString());
}
```

请注意，除了将代码封装在函数中，匿名类型也可以内联创建，如下所示：

```csharp
Console.WriteLine("***** 匿名类型乐趣无穷 *****\n");

// 创建一个表示汽车的匿名类型。
var myCar = new { Color = "亮粉色", Make = "萨博", CurrentSpeed = 55 };

// 现在显示颜色和品牌。
Console.WriteLine("我的车是一辆 {0} 色的 {1}。", myCar.Color, myCar.Make);

// 现在调用辅助方法，通过参数构建匿名类型。
BuildAnonymousType("宝马", "黑色", 90);

Console.ReadLine();
```

因此，目前你只需理解匿名类型允许你以极小的开销快速建模数据的“形状”。这种技术不过是一种即时创建新数据类型的方式，它通过属性支持基本的封装，并遵循基于值的语义。为了理解最后一点，让我们看看 C# 编译器如何在编译时构建匿名类型，特别是它如何重写 `System.Object` 的成员。

## 匿名类型的内部表示

所有匿名类型都自动派生自 `System.Object`，因此支持该基类提供的每个成员。鉴于此，你可以在隐式类型的 `myCar` 对象上调用 `ToString()`、`GetHashCode()`、`Equals()` 或 `GetType()`。假设你的 `Program.cs` 文件定义了以下静态辅助函数：

```csharp
static void ReflectOverAnonymousType(object obj)
{
    Console.WriteLine("obj 是 {0} 的一个实例",
        obj.GetType().Name);
    Console.WriteLine("{0} 的基类是 {1}",
        obj.GetType().Name, obj.GetType().BaseType);
    Console.WriteLine("obj.ToString() == {0}", obj.ToString());
    Console.WriteLine("obj.GetHashCode() == {0}",
        obj.GetHashCode());
    Console.WriteLine();
}
```

现在假设你调用此方法，并将 `myCar` 对象作为参数传入，如下所示：

```csharp
Console.WriteLine("***** 匿名类型乐趣无穷 *****\n");

// 创建一个表示汽车的匿名类型。
var myCar = new {Color = "亮粉色", Make = "萨博",
    CurrentSpeed = 55};

// 反思编译器生成的内容。
ReflectOverAnonymousType(myCar);

Console.ReadLine();
```

输出将如下所示：

```
***** 匿名类型趣味示例 *****
obj 是 <>f__AnonymousType0`3 的一个实例
<>f__AnonymousType0`3 的基类是 System.Object
obj.ToString() == { Color = Bright Pink, Make = Saab, CurrentSpeed = 55 }
obj.GetHashCode() == -564053045
```

首先，请注意，在此示例中，`myCar` 对象的类型为 `<>f__AnonymousType0`3`（你的名称可能不同）。请记住，分配的类型名称完全由编译器决定，并且无法在你的 C# 代码库中直接访问。

也许最重要的是，请注意使用对象初始化语法定义的每个名称-值对都映射到一个同名的只读属性和一个对应的私有只读后备字段。

以下 C# 代码近似于编译器生成的用于表示 `myCar` 对象的类（同样可以使用 `ildasm.exe` 进行验证）：

```
.class private sealed '<>f__AnonymousType0'3'<'<Color>j__TPar',
'<Make>j__TPar', <CurrentSpeed>j__TPar>'
extends [System.Runtime][System.Object]
{
    // 只读字段。
    private initonly <Color>j__TPar <Color>i__Field;
    private initonly <CurrentSpeed>j__TPar <CurrentSpeed>i__Field;
    private initonly <Make>j__TPar <Make>i__Field;

    // 默认构造函数。
    public <>f__AnonymousType0(<Color>j__TPar Color,
        <Make>j__TPar Make, <CurrentSpeed>j__TPar CurrentSpeed);

    // 重写的方法。
    public override bool Equals(object value);
    public override int GetHashCode();
    public override string ToString();

    // 只读属性。
    <Color>j__TPar Color { get; }
    <CurrentSpeed>j__TPar CurrentSpeed { get; }
    <Make>j__TPar Make { get; }
}
```

## `ToString()` 和 `GetHashCode()` 的实现

所有匿名类型都自动派生自 `System.Object`，并提供了 `Equals()`、`GetHashCode()` 和 `ToString()` 的重写版本。`ToString()` 的实现只是从每个名称-值对构建一个字符串。示例如下：

# 匿名类型的实现与相等性语义

```csharp
public override string ToString()
{
    StringBuilder builder = new StringBuilder();
    builder.Append("{ Color = ");
    builder.Append(this.<Color>i__Field);
    builder.Append(", Make = ");
    builder.Append(this.<Make>i__Field);
    builder.Append(", CurrentSpeed = ");
    builder.Append(this.<CurrentSpeed>i__Field);
    builder.Append(" }");
    return builder.ToString();
}
```

`GetHashCode()` 的实现使用每个匿名类型的成员变量作为 `System.Collections.Generic.EqualityComparer<T>` 类型的输入来计算哈希值。使用此 `GetHashCode()` 实现，如果两个匿名类型具有相同的属性集且这些属性被赋予了相同的值，则它们将产生相同的哈希值。鉴于这种实现，匿名类型非常适合包含在 `Hashtable` 容器中。

## 匿名类型的相等性语义

虽然重写的 `ToString()` 和 `GetHashCode()` 方法的实现很简单，但你可能想知道 `Equals()` 方法是如何实现的。例如，如果你定义了两个指定相同名称-值对的“匿名汽车”变量，那么这两个变量是否被视为相等？要直接查看结果，请使用以下新方法更新你的 `Program.cs` 类：

```csharp
static void EqualityTest()
{
    // 创建两个具有相同名称/值对的匿名类。
    var firstCar = new { Color = "Bright Pink", Make = "Saab",
        CurrentSpeed = 55 };
    var secondCar = new { Color = "Bright Pink", Make = "Saab",
        CurrentSpeed = 55 };

    // 使用 Equals() 时它们是否被视为相等？
    if (firstCar.Equals(secondCar))
    {
        Console.WriteLine("相同的匿名对象！");
    }
    else
    {
        Console.WriteLine("不是相同的匿名对象！");
    }

    // 使用 == 时它们是否被视为相等？
    if (firstCar == secondCar)
    {
        Console.WriteLine("相同的匿名对象！");
    }
    else
    {
        Console.WriteLine("不是相同的匿名对象！");
    }

    // 这些对象是相同的底层类型吗？
    if (firstCar.GetType().Name == secondCar.GetType().Name)
    {
        Console.WriteLine("We are both the same type!");
    }
    else
    {
        Console.WriteLine("We are different types!");
    }

    // Show all the details.
    Console.WriteLine();
    ReflectOverAnonymousType(firstCar);
    ReflectOverAnonymousType(secondCar);
}
```

当你调用这个方法时，输出结果可能会有些出人意料。

```
My car is a Bright Pink Saab.
You have a Black BMW going 90 MPH
ToString() == { Make = BMW, Color = Black, Speed = 90 }
Same anonymous object!
Not the same anonymous object!
We are both the same type!
obj is an instance of: <>f__AnonymousType0`3
Base class of <>f__AnonymousType0`3 is System.Object
obj.ToString() == { Color = Bright Pink, Make = Saab, CurrentSpeed = 55 }
obj.GetHashCode() == -925496951
obj is an instance of: <>f__AnonymousType0`3
Base class of <>f__AnonymousType0`3 is System.Object
obj.ToString() == { Color = Bright Pink, Make = Saab, CurrentSpeed = 55 }
obj.GetHashCode() == -925496951
```

当你运行这段测试代码时，你会看到第一个条件测试中调用 `Equals()` 返回了 `true`，因此屏幕上打印出“Same anonymous object!”。这是因为编译器生成的 `Equals()` 方法在测试相等性时采用了基于值的语义（例如，检查被比较对象的每个字段的值）。

然而，第二个条件测试使用了 C# 的相等运算符（`==`），却打印出“Not the same anonymous object!”。乍一看，这似乎有点违反直觉。出现这个结果是因为匿名类型没有重载版本的 C# 相等运算符（`==` 和 `!=`）。

因此，当你使用 C# 相等运算符（而不是 `Equals()` 方法）测试匿名类型的相等性时，比较的是对象的引用，而不是对象所维护的值。

最后，在最后一个条件测试中（检查底层类型名称时），你会发现这些匿名类型是同一个编译器生成的类类型的实例（在本例中为 `<>f__AnonymousType0`3`），因为 `firstCar` 和 `secondCar` 具有相同的属性（`Color`、`Make` 和 `CurrentSpeed`）。

这揭示了一个重要但微妙的要点：只有当匿名类型包含唯一的属性名称时，编译器才会生成一个新的类定义。因此，如果在同一个程序集中声明了相同的匿名类型（同样，指属性名称相同），编译器只会生成一个匿名类型定义。

## 包含匿名类型的匿名类型

可以创建由其他匿名类型组成的匿名类型。例如，假设你想建模一个包含时间戳、价格点和所购汽车的采购订单。下面是一个表示此类实体的新匿名类型（稍微复杂一些）：

```csharp
// Make an anonymous type that is composed of another.
var purchaseItem = new {
    TimeBought = DateTime.Now,
    ItemBought = new {Color = "Red", Make = "Saab", CurrentSpeed = 55},
    Price = 34.000};
ReflectOverAnonymousType(purchaseItem);
```

至此，你应该已经理解了定义匿名类型的语法，但可能仍然想知道究竟在何处（以及何时）使用这个新的语言特性。坦率地说，匿名类型声明应谨慎使用，通常仅在利用 LINQ 技术集时使用（参见[第 13 章](https://doi.org/10.1007/978-1-4842-7869-7_13)）。鉴于匿名类型的诸多限制，你绝不应该仅仅为了使用而放弃强类型类/结构的使用，这些限制包括：
- 你无法控制匿名类型的名称。
- 匿名类型始终继承自 `System.Object`。
- 匿名类型的字段和属性始终是只读的。
- 匿名类型不支持事件、自定义方法、自定义运算符或自定义重写。
- 匿名类型始终是隐式密封的。
- 匿名类型始终使用默认构造函数创建。