# 5. 理解封装

在第 3 章和第 4 章中，你研究了在你可能开发的任何 .NET 应用程序中都很常见的许多核心语法结构。在这里，你将开始研究 C# 的面向对象能力。首要任务是研究构建支持任意数量构造函数的、定义良好的类类型的过程。在理解了定义类和分配对象的基础知识之后，本章的其余部分将探讨封装的作用。在此过程中，你将学习如何定义类属性，并理解 `static` 关键字、对象初始化语法、只读字段、常量数据和分部类的细节。

## 介绍 C# 类类型

就 .NET 平台而言，最基本的编程构造是类类型。形式上，类是一种用户自定义类型，由字段数据（通常称为成员变量）以及对这些数据进行操作的成员（如构造函数、属性、方法、事件等）组成。字段数据的集合共同代表了类实例（也称为对象）的“状态”。像 C# 这样的面向对象语言的强大之处在于，通过将数据和相关功能组合在统一的类定义中，你能够根据现实世界中的实体来建模你的软件。

为了开始学习，创建一个名为 `SimpleClassExample` 的新 C# 控制台应用程序项目。接下来，使用“项目 ➤ 添加类”菜单选项，向项目中插入一个新的类文件（命名为 `Car.cs`）。从弹出的对话框中选择“类”图标，如图 5-1 所示，然后点击“添加”按钮。

![A340876_8_En_5_Fig1_HTML.jpg](img/A340876_8_En_5_Fig1_HTML.jpg)

图 5-1. 插入一个新的 C# 类类型

在 C# 中，使用 `class` 关键字来定义类。以下是最简单的声明方式：

```csharp
class Car
{
}
```

定义好类类型后，你需要考虑将用于表示其状态的一组成员变量。例如，你可能会决定让汽车维护一个 `int` 数据类型来表示当前速度，以及一个 `string` 数据类型来表示汽车的友好昵称。根据这些初步的设计说明，按如下方式更新你的 `Car` 类：

```csharp
class Car
{
    // Car 的“状态”
    public string petName;
    public int currSpeed;
}
```

请注意，这些成员变量是使用 `public` 访问修饰符声明的。一旦创建了此类型的对象，类的公共成员就可以直接访问。回想一下，术语“对象”用于描述使用 `new` 关键字创建的给定类类型的实例。

**注意：** 类的字段数据很少（如果有的话）应该定义为公共的。为了保持状态数据的完整性，更好的设计是将数据定义为私有（或可能受保护的），并通过属性（如本章后面所示）允许对数据进行受控访问。然而，为了让第一个示例尽可能简单，公共数据是合适的。

在定义了表示类状态的一组成员变量之后，下一步的设计是建立模拟其行为的成员。对于这个示例，`Car` 类将定义一个名为 `SpeedUp()` 的方法和另一个名为 `PrintState()` 的方法。按如下方式更新你的类：

```csharp
class Car
{
    // Car 的“状态”
    public string petName;
    public int currSpeed;

    // Car 的功能
    // 使用 C# 6 中引入的表达式主体成员语法
    public void PrintState()
        => Console.WriteLine("{0} 正以 {1} MPH 的速度行驶。", petName, currSpeed);

    public void SpeedUp(int delta)
        => currSpeed += delta;
}
```

`PrintState()` 或多或少是一个诊断函数，它只是将给定 `Car` 对象的当前状态转储到命令窗口。`SpeedUp()` 将根据传入的 `int` 参数指定的量来增加 `Car` 对象的速度。现在，用以下代码更新 `Program` 类中的 `Main()` 方法：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 类类型乐趣无穷 *****\n");

    // 分配并配置一个 Car 对象。
    Car myCar = new Car();
    myCar.petName = "亨利";
    myCar.currSpeed = 10;

    // 将汽车加速几次并打印出新的状态。
    for (int i = 0; i <= 10; i++)
    {
        myCar.SpeedUp(5);
        myCar.PrintState();
    }

    Console.ReadLine();
}
```

运行程序后，你会看到 `Car` 变量（`myCar`）在整个应用程序生命周期中保持其当前状态，如下输出所示：

```
***** 类类型乐趣无穷 *****
亨利 正以 15 MPH 的速度行驶。
亨利 正以 20 MPH 的速度行驶。
亨利 正以 25 MPH 的速度行驶。
亨利 正以 30 MPH 的速度行驶。
亨利 正以 35 MPH 的速度行驶。
亨利 正以 40 MPH 的速度行驶。
亨利 正以 45 MPH 的速度行驶。
亨利 正以 50 MPH 的速度行驶。
亨利 正以 55 MPH 的速度行驶。
亨利 正以 60 MPH 的速度行驶。
亨利 正以 65 MPH 的速度行驶。
```

### 使用 new 关键字分配对象

如前面的代码示例所示，必须使用 `new` 关键字将对象分配到内存中。如果你没有使用 `new` 关键字，并试图在后续的代码语句中使用你的类变量，你将收到一个编译器错误。例如，下面的 `Main()` 方法将无法编译：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 类类型乐趣无穷 *****\n");

    // 编译器错误！忘记使用 'new' 来创建对象！
    Car myCar;
    myCar.petName = "弗雷德";
}
```

要使用 `new` 关键字正确创建对象，你可以在一行代码中定义并分配一个 `Car` 对象：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 类类型乐趣无穷 *****\n");

    Car myCar = new Car();
    myCar.petName = "弗雷德";
}
```

或者，如果你想在不同的代码行上定义和分配一个类实例，可以按如下方式进行：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 类类型乐趣无穷 *****\n");

    Car myCar;
    myCar = new Car();
    myCar.petName = "弗雷德";
}
```

在这里，第一行代码语句只是声明了一个对尚未确定的 `Car` 对象的引用。直到你为对象分配了一个引用，这个引用才指向内存中的一个有效对象。

无论如何，此时你已经有了一个简单的类，它定义了一些数据点和一些基本操作。为了增强当前 `Car` 类的功能，你需要理解构造函数的作用。

### 理解构造函数

鉴于对象具有状态（由对象成员变量的值表示），程序员通常希望在对象使用前为其字段数据分配相关的值。目前，`Car` 类要求逐个字段地分配 `petName` 和 `currSpeed` 字段。对于当前示例来说，这问题不大，因为你只有两个公共数据点。然而，一个类有几十个字段需要处理的情况并不少见。显然，编写 20 条初始化语句来设置 20 个数据点是不可取的！

幸运的是，C# 支持使用构造函数，它允许在创建对象时建立对象的状态。构造函数是类的一种特殊方法，在使用 `new` 关键字创建对象时被间接调用。然而，与“普通”方法不同，构造函数永远没有返回值（甚至没有 `void`），并且其名称总是与它所构造的类相同。

#### 默认构造函数的作用

每个 C# 类都有一个“免费”的默认构造函数，如果需要，你可以重新定义它。根据定义，默认构造函数从不接受参数。在将新对象分配到内存后，默认构造函数确保类的所有字段数据都设置为适当的默认值（关于 C# 数据类型默认值的信息，请参见第 3 章）。

如果你对这些默认赋值不满意，你可以重新定义默认构造函数以满足你的需求。为了说明这一点，按如下方式更新你的 C# `Car` 类：

```csharp
class Car
{
    // Car 的“状态”
    public string petName;
    public int currSpeed;

    // 自定义的默认构造函数。
    public Car()
    {
        petName = "查克";
        currSpeed = 10;
    }
    ...
}
```

# 在这种情况下，你强制所有 `Car` 对象在创建时以 10 mph 的速度开始，并命名为 `查克`。这样，你就可以按如下方式创建一个设置为这些默认值的 `Car` 对象：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 类类型乐趣无穷 *****\n");

    // 调用默认构造函数。
    Car chuck = new Car();

    // 打印 "查克 正以 10 MPH 的速度行驶。"
    chuck.PrintState();
    ...
}
```

## 定义自定义构造函数

通常，类会定义除默认构造函数之外的其他构造函数。这样做可以为对象使用者提供一种简单且一致的方式，在创建对象时直接初始化其状态。请思考以下对 `Car` 类的更新，该类现在支持总共三个构造函数：

```csharp
class Car
{
    // Car 的“状态”。
    public string petName;
    public int currSpeed;
    // 自定义默认构造函数。
    public Car()
    {
        petName = "Chuck";
        currSpeed = 10;
    }
    // 此处，currSpeed 将接收
    // int 的默认值（零）。
    public Car(string pn)
    {
        petName = pn;
    }
    // 让调用者设置 Car 的完整状态。
    public Car(string pn, int cs)
    {
        petName = pn;
        currSpeed = cs;
    }
    ...
}
```

请记住，在 C# 编译器看来，一个构造函数与另一个构造函数的区别在于构造函数参数的数量和/或类型。回顾第 4 章，当你定义一个同名但参数数量或类型不同的方法时，你就是在重载该方法。因此，`Car` 类重载了构造函数，以提供多种在声明时创建对象的方式。无论如何，你现在可以使用任何一个公共构造函数来创建 `Car` 对象。示例如下：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 类类型乐趣无穷 *****\n");
    // 创建一个名为 Chuck、时速 10 英里的 Car。
    Car chuck = new Car();
    chuck.PrintState();
    // 创建一个名为 Mary、时速 0 英里的 Car。
    Car mary = new Car("Mary");
    mary.PrintState();
    // 创建一个名为 Daisy、时速 75 英里的 Car。
    Car daisy = new Car("Daisy", 75);
    daisy.PrintState();
    ...
}
```

### 作为表达式体成员的构造函数（新增）

C# 7 在 C# 6 的表达式体成员风格基础上进行了扩展，为该新风格增加了更多用途。构造函数、终结器以及属性和索引器上的 `get`/`set` 访问器现在都支持新语法。考虑到这一点，之前的构造函数可以这样编写：

```csharp
// 此处，currSpeed 将接收
// int 的默认值（零）。
public Car(string pn) => petName = pn;
```

第二个构造函数不是有效的候选，因为表达式体成员是为单行方法设计的。

## 重新审视默认构造函数

正如你刚刚学到的，所有类都自带一个免费的默认构造函数。因此，如果你在当前项目中插入一个名为 `Motorcycle` 的新类，定义如下：

```csharp
class Motorcycle
{
    public void PopAWheely()
    {
        Console.WriteLine("Yeeeeeee Haaaaaeewww!");
    }
}
```

你就可以直接通过默认构造函数创建 `Motorcycle` 类型的实例。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 类类型乐趣无穷 *****\n");
    Motorcycle mc = new Motorcycle();
    mc.PopAWheely();
    ...
}
```

然而，一旦你定义了带有任意数量参数的自定义构造函数，默认构造函数就会从类中静默移除，不再可用。可以这样理解：如果你没有定义自定义构造函数，C# 编译器会为你提供一个默认构造函数，以便对象使用者能够分配你的类型的实例，并将字段数据设置为正确的默认值。但是，当你定义了一个独特的构造函数时，编译器会认为你已经自行处理了这些事务。

因此，如果你希望对象使用者既能通过默认构造函数创建你的类型的实例，也能通过自定义构造函数创建，那么你必须显式地重新定义默认构造函数。为此，需要理解的是，在绝大多数情况下，类的默认构造函数的实现是有意留空的，因为你所需要的只是能够使用默认值创建对象。请考虑以下对 `Motorcycle` 类的更新：

```csharp
class Motorcycle
{
    public int driverIntensity;
    public void PopAWheely()
    {
        for (int i = 0; i <= driverIntensity; i++)
        {
            Console.WriteLine("Yeeeeeee Haaaaaeewww!");
        }
    }
    // 恢复默认构造函数，它将
    // 将所有数据成员设置为默认值。
    public Motorcycle() {}
    // 我们的自定义构造函数。
    public Motorcycle(int intensity)
    {
        driverIntensity = intensity;
    }
}
```

> **注意**
> 既然你更好地理解了类构造函数的作用，这里有一个便捷的快捷方式。Visual Studio IDE 提供了 `ctor` 代码片段。当你输入 `ctor` 并按下 Tab 键两次时，IDE 会自动定义一个自定义默认构造函数。然后你可以添加自定义参数和实现逻辑。试试看。

## `this` 关键字的作用

C# 提供了 `this` 关键字，用于访问当前类实例。`this` 关键字的一个可能用途是解决作用域歧义，当传入的参数与类的数据字段同名时，就会产生这种歧义。当然，你可以简单地采用一种不会导致此类歧义的命名约定；然而，为了说明 `this` 关键字的这种用法，请更新你的 `Motorcycle` 类，添加一个新的 `string` 字段（名为 `name`）来表示驾驶员的姓名。接下来，添加一个名为 `SetDriverName()` 的方法，实现如下：

```csharp
class Motorcycle
{
    public int driverIntensity;
    // 表示驾驶员姓名的新成员。
    public string name;
    public void SetDriverName(string name)
    {
        name = name;
    }
    ...
}
```

尽管这段代码可以正常编译，但 Visual Studio 会显示一条警告消息，提示你将变量赋值给了自身！为了说明这一点，请更新 `Main()` 方法以调用 `SetDriverName()`，然后打印出 `name` 字段的值。你可能会惊讶地发现，`name` 字段的值是一个空字符串！

```csharp
// 创建一个骑手名为 Tiny 的 Motorcycle？
Motorcycle c = new Motorcycle(5);
c.SetDriverName("Tiny");
c.PopAWheely();
Console.WriteLine("骑手姓名是 {0}", c.name); // 打印出一个空的名字值！
```

问题在于，`SetDriverName()` 的实现将传入的参数赋值给了自身，因为编译器认为 `name` 指的是当前方法作用域内的变量，而不是类作用域内的 `name` 字段。为了告知编译器你想要将当前对象的 `name` 数据字段设置为传入的 `name` 参数，只需使用 `this` 来解决歧义。

```csharp
public void SetDriverName(string name)
{
    this.name = name;
}
```

请理解，如果没有歧义，当类需要访问自己的数据字段或成员时，你不需要使用 `this` 关键字，因为 `this` 是隐含的。例如，如果你将 `string` 数据成员从 `name` 重命名为 `driverName`（这也需要你更新 `Main()` 方法），那么 `this` 的使用是可选的，因为不再存在作用域歧义。

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;
    public void SetDriverName(string name)
    {
        // 这两个语句在功能上是相同的。
        driverName = name;
        this.driverName = name;
    }
    ...
}
```

尽管在无歧义的情况下使用 `this` 几乎没有什么好处，但你可能会发现在实现类成员时这个关键字仍然有用，因为像 Visual Studio 这样的 IDE 在指定 `this` 时会启用 IntelliSense。当你忘记了某个类成员的名称并想快速回忆其定义时，这会很有帮助。请参考图 5-2。

![A340876_8_En_5_Fig2_HTML.jpg](img/A340876_8_En_5_Fig2_HTML.jpg)

图 5-2. `this` 的 IntelliSense

### 使用 `this` 进行构造函数链式调用

`this` 关键字的另一个用途是采用一种称为构造函数链式调用的技术来设计类。当你有一个定义了多个构造函数的类时，这种设计模式会很有用。由于构造函数通常会验证传入的参数以强制执行各种业务规则，因此在类的构造函数集合中发现冗余的验证逻辑是很常见的。考虑以下更新后的 `Motorcycle` 类：

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;
    public Motorcycle() { }
    // 冗余的构造函数逻辑！
    public Motorcycle(int intensity)
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
    }
    public Motorcycle(int intensity, string name)
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
        driverName = name;
    }
    ...
}
```

在这里（也许是为了确保骑手的安全），每个构造函数都确保强度级别永远不会大于 10。虽然这很好，但你在两个构造函数中确实有冗余的代码语句。这并不理想，因为如果你的规则发生变化（例如，强度不应大于 5 而不是 10），你将需要在多个位置更新代码。

改善当前状况的一种方法是在 `Motorcycle` 类中定义一个方法来验证传入的参数。如果你这样做，每个构造函数可以在进行字段赋值之前调用此方法。虽然这种方法允许你在业务规则发生变化时隔离需要更新的代码，但你现在要处理以下冗余：

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;
    // 构造函数。
    public Motorcycle() { }
    public Motorcycle(int intensity)
    {
        SetIntensity(intensity);
    }
    public Motorcycle(int intensity, string name)
    {
        SetIntensity(intensity);
        driverName = name;
    }
    public void SetIntensity(int intensity)
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
    }
    ...
}
```

一种更简洁的方法是将接受最多参数的构造函数指定为“主构造函数”，并让其实现执行所需的验证逻辑。其余的构造函数可以利用 `this` 关键字将传入的参数转发给主构造函数，并根据需要提供任何额外的参数。这样，你只需要关心维护整个类的一个构造函数，而其余的构造函数基本上是空的。

以下是 `Motorcycle` 类的最终版本（为了说明起见，增加了一个额外的构造函数）。在链式调用构造函数时，请注意 `this` 关键字是如何通过冒号运算符“悬挂”在构造函数声明上，位于构造函数本身的作用域之外。

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;
    // 构造函数链式调用。
    public Motorcycle() {}
    public Motorcycle(int intensity)
        : this(intensity, "") {}
    public Motorcycle(string name)
        : this(0, name) {}
    // 这是执行所有实际工作的“主”构造函数。
    public Motorcycle(int intensity, string name)
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
        driverName = name;
    }
    ...
}
```

需要理解的是，使用 `this` 关键字进行构造函数链式调用并非强制要求。然而，当你使用这种技术时，你往往会得到一个更易于维护和更简洁的类定义。再次强调，使用这种技术，你可以简化编程任务，因为实际工作被委托给单个构造函数（通常是具有最多参数的构造函数），而其他构造函数只是“推卸责任”。

**注意**

回顾第 4 章，C# 支持可选参数。如果在类构造函数中使用可选参数，你可以用更少的代码实现与构造函数链式调用相同的好处。稍后你将看到如何做到这一点。

### 观察构造函数流程

最后一点，要知道一旦构造函数将参数传递给指定的主构造函数（并且该构造函数处理了数据），最初由调用者调用的构造函数将继续执行任何剩余的代码语句。为了澄清这一点，用适当的 `Console.WriteLine()` 调用更新 `Motorcycle` 类的每个构造函数。

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;
    // 构造函数链式调用。
    public Motorcycle()
    {
        Console.WriteLine("在默认构造函数中");
    }
    public Motorcycle(int intensity)
        : this(intensity, "")
    {
        Console.WriteLine("在接收 int 的构造函数中");
    }
    public Motorcycle(string name)
        : this(0, name)
    {
        Console.WriteLine("在接收 string 的构造函数中");
    }
    // 这是执行所有实际工作的“主”构造函数。
    public Motorcycle(int intensity, string name)
    {
        Console.WriteLine("在主构造函数中");
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
        driverName = name;
    }
    ...
}
```

现在，确保你的 `Main()` 方法如下所示操作一个 `Motorcycle` 对象：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 玩转类类型 *****\n");
    // 创建一个 Motorcycle。
    Motorcycle c = new Motorcycle(5);
    c.SetDriverName("Tiny");
    c.PopAWheely();
    Console.WriteLine("骑手名字是 {0}", c.driverName);
    Console.ReadLine();
}
```

据此，思考前面 `Main()` 方法的输出。

```
***** 玩转类类型 *****
在主构造函数中
在接收 int 的构造函数中
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
骑手名字是 Tiny
```

如你所见，构造函数逻辑的流程如下：

- 你通过调用需要单个 `int` 参数的构造函数来创建对象。
- 此构造函数将提供的数据转发给主构造函数，并提供调用者未指定的任何额外启动参数。

- 主构造函数将传入的数据赋值给对象的字段数据。
- 控制权返回给最初调用的构造函数，并执行任何剩余的代码语句。

使用构造函数链式调用的好处在于，这种编程模式适用于任何版本的 C# 语言和 .NET 平台。但是，如果你的目标是 .NET 4.0 及更高版本，你可以使用可选参数作为传统构造函数链式调用的替代方案，从而进一步简化编程任务。

## 重温可选参数

在第 4 章中，你学习了可选参数和命名参数。回顾一下，可选参数允许你为传入的参数定义默认值。如果调用方对这些默认值满意，则无需指定特定值；不过，他们也可以提供自定义数据给对象。请考虑以下版本的 `Motorcycle` 类，它现在通过单个构造函数定义提供了多种构造对象的方式：

```
class Motorcycle
{
    // 使用可选参数的单个构造函数。
    public Motorcycle(int intensity = 0, string name = "")
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
        driverName = name;
    }
    ...
}
```

有了这个构造函数，你现在可以使用零个、一个或两个参数来创建新的 `Motorcycle` 对象。回顾一下，命名参数语法允许你跳过可接受的默认设置（参见第 3 章）。

```
static void MakeSomeBikes()
{
    // driverName = "", driverIntensity = 0
    Motorcycle m1 = new Motorcycle();
    Console.WriteLine("Name= {0}, Intensity= {1}",
        m1.driverName, m1.driverIntensity);
    // driverName = "Tiny", driverIntensity = 0
    Motorcycle m2 = new Motorcycle(name:"Tiny");
    Console.WriteLine("Name= {0}, Intensity= {1}",
        m2.driverName, m2.driverIntensity);
    // driverName = "", driverIntensity = 7
    Motorcycle m3 = new Motorcycle(7);
    Console.WriteLine("Name= {0}, Intensity= {1}",
        m3.driverName, m3.driverIntensity);
}
```

无论如何，到目前为止，你已经能够定义一个包含字段数据（即成员变量）以及各种操作（如方法和构造函数）的类。接下来，让我们正式确定 `static` 关键字的作用。

**源代码**

你可以在第 `5` 章的 `SimpleClassExample` 项目中找到相关代码。

### 理解 `static` 关键字

一个 C# 类可以定义任意数量的静态成员，这些成员使用 `static` 关键字声明。这样做时，该成员必须直接从类级别调用，而不是通过对象引用变量。为了说明区别，请考虑你的老朋友 `System.Console`。正如你所见，你不能从对象级别调用 `WriteLine()` 方法，如下所示：

```
// 编译器错误！WriteLine() 不是对象级别的方法！
Console c = new Console();
c.WriteLine("I can't be printed...");
```

而是直接在静态 `WriteLine()` 成员前加上类名。

```
// 正确！WriteLine() 是一个静态方法。
Console.WriteLine("Much better! Thanks...");
```

简而言之，静态成员是被（类设计者）认为非常常见，以至于在调用成员之前无需创建类实例的项目。虽然任何类都可以定义静态成员，但它们通常出现在工具类中。根据定义，工具类是不维护任何对象级别状态，并且不使用 `new` 关键字创建的类。相反，工具类将所有功能作为类级别（即静态）成员公开。

例如，如果你使用 Visual Studio 对象浏览器（通过 **视图 ➤ 对象浏览器** 菜单项）查看 `mscorlib.dll` 的 `System` 命名空间，你会发现 `Console`、`Math`、`Environment` 和 `GC` 类（以及其他类）的所有成员都通过静态成员公开其功能。这些只是 .NET 基类库中的几个工具类。

再次提醒，静态成员不仅存在于工具类中；它们可以是任何类定义的一部分。只需记住，静态成员将给定项目提升到类级别，而不是对象级别。正如你将在接下来的几节中看到的，`static` 关键字可以应用于以下内容：

- 类的数据
- 类的方法
- 类的属性
- 构造函数
- 整个类定义
- 与 C# `using` 关键字结合使用

让我们从静态数据的概念开始，逐一了解这些选项。

**注意**

你将在本章后面研究属性本身时，了解静态属性的作用。

#### 定义静态字段数据

在设计类时，大多数情况下你会将数据定义为实例级别数据，或者换句话说，定义为非静态数据。当你定义实例级别数据时，你知道每次创建新对象时，该对象都会维护自己独立的数据副本。相比之下，当你定义类的静态数据时，该内存由该类别中的所有对象共享。

为了说明区别，创建一个名为 `StaticDataAndMembers` 的新控制台应用程序项目。现在，在你的项目中插入一个名为 `SavingsAccount` 的新类。首先定义实例级别数据（用于模拟当前余额）和一个自定义构造函数来设置初始余额。

```
// 一个简单的储蓄账户类。
class SavingsAccount
{
    // 实例级别数据。
    public double currBalance;
    public SavingsAccount(double balance)
    {
        currBalance = balance;
    }
}
```

当你创建 `SavingsAccount` 对象时，会为每个对象分配 `currBalance` 字段的内存。因此，你可以创建五个不同的 `SavingsAccount` 对象，每个对象都有自己独特的余额。此外，如果你更改一个账户的余额，其他对象不会受到影响。

另一方面，静态数据只分配一次，并由同一类别的所有对象共享。向 `SavingsAccount` 类添加一个名为 `currInterestRate` 的静态数据点，并将其设置为默认值 0.04。

```
// 一个简单的储蓄账户类。
class SavingsAccount
{
    // 实例级别数据。
    public double currBalance;
    // 一个静态数据点。
    public static double currInterestRate = 0.04;
    public SavingsAccount(double balance)
    {
        currBalance = balance;
    }
}
```

如果你在 `Main()` 中创建三个 `SavingsAccount` 实例，如下所示：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 静态数据乐趣无穷 *****\n");
    SavingsAccount s1 = new SavingsAccount(50);
    SavingsAccount s2 = new SavingsAccount(100);
    SavingsAccount s3 = new SavingsAccount(10000.75);
    Console.ReadLine();
}
```

那么内存中的数据分配将类似于图 5-3。

![A340876_8_En_5_Fig3_HTML.jpg](img/A340876_8_En_5_Fig3_HTML.jpg)

**图 5-3.** 静态数据只分配一次，并由类的所有实例共享

这里，假设所有储蓄账户都应具有相同的利率。由于静态数据由同一类别的所有对象共享，如果你以任何方式更改它，所有对象在下次访问静态数据时都会“看到”新值，因为它们本质上都在查看同一个内存位置。要理解如何更改（或获取）静态数据，你需要考虑静态方法的作用。

#### 定义静态方法

现在我们来更新 `SavingsAccount` 类，定义两个静态方法。第一个静态方法（`GetInterestRate()`）将返回当前利率，而第二个静态方法（`SetInterestRate()`）允许你更改利率。

# 静态数据与成员

```csharp
// 一个简单的储蓄账户类。
class SavingsAccount
{
    // 实例级数据。
    public double currBalance;
    // 静态数据点。
    public static double currInterestRate = 0.04;
    public SavingsAccount(double balance)
    {
        currBalance = balance;
    }
    // 用于获取/设置利率的静态成员。
    public static void SetInterestRate(double newRate)
    { currInterestRate = newRate; }
    public static double GetInterestRate()
    { return currInterestRate; }
}
```

现在，观察以下用法：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 静态数据趣谈 *****\n");
    SavingsAccount s1 = new SavingsAccount(50);
    SavingsAccount s2 = new SavingsAccount(100);
    // 打印当前利率。
    Console.WriteLine("利率为: {0}", SavingsAccount.GetInterestRate());
    // 创建新对象，这不会“重置”利率。
    SavingsAccount s3 = new SavingsAccount(10000.75);
    Console.WriteLine("利率为: {0}", SavingsAccount.GetInterestRate());
    Console.ReadLine();
}
```

上述 `Main()` 方法的输出如下所示：

```
***** 静态数据趣谈 *****
利率为: 0.04
利率为: 0.04
```

如你所见，当你创建 `SavingsAccount` 类的新实例时，静态数据的值不会被重置，因为 `CLR` 只会将静态数据分配到内存中一次。此后，所有 `SavingsAccount` 类型的对象都操作静态 `currInterestRate` 字段的同一个值。

在设计任何 C# 类时，你的设计挑战之一是确定哪些数据应定义为静态成员，哪些不应定义。虽然没有硬性规定，但请记住，静态数据字段由该类型的所有对象共享。因此，如果你要定义一个所有对象都应共享的数据点，那么静态就是最佳选择。

考虑一下，如果利率变量没有使用 `static` 关键字定义，会发生什么情况。这意味着每个 `SavingsAccount` 对象都会有自己的 `currInterestRate` 字段副本。现在，假设你创建了 100 个 `SavingsAccount` 对象，并且需要更改利率。那就需要你调用 `SetInterestRate()` 方法 100 次！显然，这不是一种建模“共享数据”的有用方式。再次强调，当你有一个值应该对该类别的所有对象通用时，静态数据是完美的选择。

## 注意

静态成员在其实现中引用非静态成员是编译器错误。相关地，在静态成员上使用 `this` 关键字也是错误的，因为 `this` 隐含着一个对象！

## 定义静态构造函数

典型的构造函数用于在创建对象时设置其实例级数据的值。然而，如果你试图在典型的构造函数中为静态数据点赋值，会发生什么？你可能会惊讶地发现，每次创建新对象时，该值都会被重置！

为了说明这一点，假设你已经按如下方式更新了 `SavingsAccount` 类的构造函数（同时注意，你不再内联赋值 `currInterestRate` 字段）：

```csharp
class SavingsAccount
{
    public double currBalance;
    public static double currInterestRate;
    // 注意，我们的构造函数正在设置
    // 静态的 currInterestRate 值。
    public SavingsAccount(double balance)
    {
        currInterestRate = 0.04; // 这是静态数据！
        currBalance = balance;
    }
    ...
}
```

现在，假设你在 `Main()` 中编写了以下代码：

```csharp
static void Main( string[] args )
{
    Console.WriteLine("***** 静态数据趣谈 *****\n");
    // 创建一个账户。
    SavingsAccount s1 = new SavingsAccount(50);
    // 打印当前利率。
    Console.WriteLine("利率为: {0}", SavingsAccount.GetInterestRate());
    // 尝试通过属性更改利率。
    SavingsAccount.SetInterestRate(0.08);
    // 创建第二个账户。
    SavingsAccount s2 = new SavingsAccount(100);
    // 应该打印 0.08...对吧？？
    Console.WriteLine("利率为: {0}", SavingsAccount.GetInterestRate());
    Console.ReadLine();
}
```

如果你执行了上述 `Main()` 方法，你会看到每次创建新的 `SavingsAccount` 对象时，`currInterestRate` 变量都会被重置，并且始终设置为 `0.04`。显然，在普通的实例级构造函数中设置静态数据的值有点违背初衷。每次创建新对象时，类级数据都会被重置！设置静态字段的一种方法是使用成员初始化语法，就像你最初做的那样。

```csharp
class SavingsAccount
{
    public double currBalance;
    // 静态数据点。
    public static double currInterestRate = 0.04;
    ...
}
```

这种方法将确保静态字段只被赋值一次，无论你创建了多少个对象。然而，如果你的静态数据的值需要在运行时获取，该怎么办？例如，在典型的银行应用程序中，利率变量的值将从数据库或外部文件中读取。执行此类任务通常需要一个方法作用域，例如构造函数，来执行代码语句。

因此，C# 允许你定义一个静态构造函数，它允许你安全地设置静态数据的值。考虑对类进行以下更新：

```csharp
class SavingsAccount
{
    public double currBalance;
    public static double currInterestRate;
    public SavingsAccount(double balance)
    {
        currBalance = balance;
    }
    // 静态构造函数！
    static SavingsAccount()
    {
        Console.WriteLine("进入静态构造函数！");
        currInterestRate = 0.04;
    }
    ...
}
```

简而言之，静态构造函数是一个特殊的构造函数，当静态数据的值在编译时未知时（例如，你需要从外部文件读取值、从数据库读取值、生成随机数等），它是初始化静态数据值的理想场所。如果你重新运行之前的 `Main()` 方法，你会发现输出符合预期。请注意，消息“进入静态构造函数！”只打印一次，因为 `CLR` 在首次使用之前会调用所有静态构造函数（并且对于该应用程序实例，不会再调用它们）。

```
***** 静态数据趣谈 *****
进入静态构造函数！
利率为: 0.04
利率为: 0.08
```

以下是关于静态构造函数的一些要点：

*   一个给定的类只能定义一个静态构造函数。换句话说，静态构造函数不能被重载。

*   静态构造函数不接受访问修饰符，也不能接受任何参数。

*   静态构造函数只执行一次，无论创建了多少个该类型的对象。

*   运行时在创建类的实例时，或在访问调用者调用的第一个静态成员之前，会调用静态构造函数。

*   静态构造函数在任何实例级构造函数之前执行。

鉴于这种修改，当你创建新的 `SavingsAccount` 对象时，静态数据的值得以保留，因为无论创建了多少个对象，静态成员只在静态构造函数内设置一次。

## 源代码

`StaticDataAndMembers` 项目包含在 `第 5 章` 子目录中。

## 定义静态类

也可以直接在类级别上应用 `static` 关键字。当一个类被定义为静态时，它不能使用 `new` 关键字创建实例，并且只能包含标记有 `static` 关键字的成员或数据字段。如果不符合这一要求，编译器会报错。

**注意：** 回想一下，仅公开静态功能的类（或结构）通常被称为工具类。在设计工具类时，最佳实践是将 `static` 关键字应用于类定义。

乍一看，这似乎是一个相当奇怪的功能，因为一个无法创建的类看起来并没有多大用处。然而，如果你创建一个只包含静态成员和/或常量数据的类，那么这个类根本不需要被分配内存！为了说明这一点，创建一个名为 `SimpleUtilityClass` 的新控制台应用程序项目。接下来，定义以下类：

```
// 静态类只能
// 包含静态成员！
static class TimeUtilClass
{
    public static void PrintTime()
        => Console.WriteLine(Now.ToShortTimeString());
    public static void PrintDate()
        => Console.WriteLine(Today.ToShortDateString());
}
```

由于这个类是用 `static` 关键字定义的，你不能使用 `new` 关键字创建 `TimeUtilClass` 的实例。相反，所有功能都从类级别公开。

```
static void Main(string[] args)
{
    Console.WriteLine("***** 静态类乐趣无穷 *****\n");
    // 这完全没问题。
    TimeUtilClass.PrintDate();
    TimeUtilClass.PrintTime();
    // 编译器错误！无法创建静态类的实例！
    TimeUtilClass u = new TimeUtilClass ();
    Console.ReadLine();
}
```

### 通过 C# using 关键字导入静态成员

C# 6 增加了通过 `using` 关键字导入静态成员的支持。为了说明这一点，考虑当前定义工具类的 C# 文件。由于你正在调用 `Console` 类的 `WriteLine()` 方法，以及 `DateTime` 类的 `Now` 属性，你必须有一个 `System` 命名空间的 `using` 语句。由于这些类的成员都是静态的，你可以用以下静态 `using` 指令修改你的代码文件：

```
// 导入 Console 和 DateTime 的静态成员。
using static System.Console;
using static System.DateTime;
```

有了这些“静态导入”，你代码文件的其余部分就可以直接使用 `Console` 和 `DateTime` 类的静态成员，而无需前缀定义类（当然，只要你导入了 `System` 命名空间，这样做也完全没问题）。例如，你可以像这样更新你的工具类：

```
static class TimeUtilClass
{
    public static void PrintTime() => WriteLine(Now.ToShortTimeString());
    public static void PrintDate() => WriteLine(Today.ToShortDateString());
}
```

你可能会认为这个版本的类更简洁一些，因为代码量稍微减少了。一个更实际的代码简化示例可能涉及一个大量使用 `System.Math` 类（或其他工具类）的 C# 类。由于这个类只有静态成员，为此类型添加一个静态 `using` 语句，然后在代码文件中直接调用 `Math` 类的成员，可能会更容易一些。

然而，请注意，过度使用静态导入语句可能会导致潜在的混淆。首先，如果多个类都定义了 `WriteLine()` 方法怎么办？编译器会困惑，阅读你代码的其他人也会困惑。其次，除非开发者熟悉 .NET 代码库，否则他或她可能不知道 `WriteLine()` 是 `Console` 类的成员。除非有人注意到 C# 代码文件顶部的一组静态导入，否则他们可能非常不确定这个方法实际上是在哪里定义的。出于这些原因，我将在本书中限制静态 `using` 语句的使用。

无论如何，在本书的这一阶段，你应该能够轻松地定义包含构造函数、字段以及各种静态（和非静态）成员的简单类类型。既然你已经掌握了类构造的基础知识，就可以正式研究面向对象编程的三大支柱了。

**源代码：** 你可以在 `Chapter` `5` 子目录中找到 `SimpleUtilityClass` 项目。

## 定义 OOP 的支柱

所有面向对象的语言（C#、Java、C++、Visual Basic 等）都必须处理三个核心原则，通常称为面向对象编程（OOP）的支柱。

* **封装：** 这种语言如何隐藏对象的内部实现细节并保持数据完整性？

* **继承：** 这种语言如何促进代码重用？

* **多态：** 这种语言如何让你以类似的方式处理相关对象？

在深入探讨每个支柱的语法细节之前，理解每个支柱的基本作用非常重要。以下是每个支柱的概述，将在本章剩余部分和下一章中详细探讨。

### 封装的作用

OOP 的第一个支柱称为封装。这一特性归结为语言隐藏对象用户不必要的实现细节的能力。例如，假设你正在使用一个名为 `DatabaseReader` 的类，它有两个主要方法，名为 `Open()` 和 `Close()`。

```
// 假设这个类封装了打开和关闭数据库的细节。
DatabaseReader dbReader = new DatabaseReader();
dbReader.Open(@"C:\AutoLot.mdf");
// 对数据文件进行操作并关闭文件。
dbReader.Close();
```

这个虚构的 `DatabaseReader` 类封装了定位、加载、操作和关闭数据文件的内部细节。程序员喜欢封装，因为 OOP 的这一支柱使编码任务更简单。无需担心在幕后为执行 `DatabaseReader` 类的工作而运行的无数行代码。你只需创建一个实例并发送适当的消息（例如，“打开位于我 C 盘上名为 `AutoLot.mdf` 的文件”）。

与封装编程逻辑的概念密切相关的是数据保护的概念。理想情况下，对象的状态数据应使用 `private`（或可能的 `protected`）关键字指定。这样，外部世界必须礼貌地请求才能更改或获取底层值。这是一件好事，因为公开声明的数据点很容易被破坏（理想情况下是意外而非故意！）。稍后你将正式研究封装的这一方面。

### 继承的作用

OOP 的第二个支柱——继承，归根结底是指语言允许你基于现有的类定义来构建新的类定义。本质上，继承允许你通过将核心功能继承到派生类（也称为子类）中，来扩展基类（或父类）的行为。图 5-4 展示了一个简单的例子。

![A340876_8_En_5_Fig4_HTML.jpg](img/A340876_8_En_5_Fig4_HTML.jpg)

图 5-4. “is-a”关系

你可以将图 5-4 中的图示理解为：“一个 `Hexagon` 是一个 `Shape`，而 `Shape` 是一个 `Object`”。当类通过这种继承形式相关联时，你就在类型之间建立了“is-a”关系。这种“is-a”关系被称为继承。

在这里，你可以假设 `Shape` 定义了一些所有后代共有的成员（可能是一个表示绘制形状颜色的值，以及其他表示高度和宽度的值）。鉴于 `Hexagon` 类扩展了 `Shape`，它继承了 `Shape` 和 `Object` 定义的核心功能，并定义了自身额外的与六边形相关的细节（无论这些细节是什么）。

**注意：** 在 .NET 平台下，`System.Object` 始终是任何类层次结构中最顶层的父类，它为所有类型定义了一些通用功能（详见第 6 章）。

在 OOP 世界中，还有另一种代码复用形式：包含/委托模型，也称为“has-a”关系或聚合。这种复用形式不用于建立父子关系。相反，“has-a”关系允许一个类定义另一个类的成员变量，并间接地向对象使用者暴露其功能（如果需要的话）。

例如，假设你再次模拟一辆汽车。你可能想表达汽车“has-a”（拥有）收音机这个概念。试图让 `Car` 类从 `Radio` 类派生，或者反过来（`Car` “is-a” `Radio`？我认为不是！）都是不合逻辑的。相反，你有两个独立的类协同工作，其中 `Car` 类创建并暴露 `Radio` 的功能。

# 第一支柱：C# 的封装服务

封装的概念围绕着一个观点：对象的数据不应直接从对象实例访问。相反，类数据被定义为私有。如果对象用户想要更改对象的状态，则通过使用公共成员间接进行。为了说明封装服务的必要性，假设你创建了以下类定义：

```csharp
// 一个具有单个公共字段的类。
class Book
{
    public int numberOfPages;
}
```

公共数据的问题在于，数据本身没有能力“理解”当前分配给它的值相对于系统的当前业务规则是否有效。如你所知，C# `int` 的上限非常大（2,147,483,647）。因此，编译器允许以下赋值：

```csharp
// 嗯。这可真是一本超长篇小说！
static void Main(string[] args)
{
    Book miniNovel = new Book();
    miniNovel.numberOfPages = 30_000_000;
}
```

请注意，对象使用者完全不知道 `Car` 类内部使用了一个 `Radio` 对象。

```csharp
class Radio
{
    public void Power(bool turnOn)
    {
        Console.WriteLine("Radio on: {0}", turnOn);
    }
}

class Car
{
    // Car 'has-a' Radio.
    private Radio myRadio = new Radio();

    public void TurnOnRadio(bool onOff)
    {
        // Delegate call to inner object.
        myRadio.Power(onOff);
    }
}
```

```csharp
static void Main(string[] args)
{
    // Call is forwarded to Radio internally.
    Car viper = new Car();
    viper.TurnOnRadio(false);
}
```

## 多态的作用

OOP 的最后一个支柱是多态。这一特性体现了语言以类似方式处理相关对象的能力。具体来说，面向对象语言的这一原则允许基类定义一组可供所有后代使用的成员（正式名称为多态接口）。一个类的多态接口是通过任意数量的虚成员或抽象成员构建的（详见第 6 章）。

简而言之，虚成员是基类中定义了一个默认实现的成员，该实现可以被派生类更改（或更正式地说，被重写）。相比之下，抽象方法是基类中不提供默认实现但提供签名的成员。当一个类从定义了抽象方法的基类派生时，派生类型必须重写该方法。无论哪种情况，当派生类型重写基类定义的成员时，它们本质上是在重新定义自己如何响应相同的请求。

为了预览多态，让我们为图 5-5 中展示的形状层次结构提供一些细节。假设 `Shape` 类定义了一个名为 `Draw()` 的虚方法，该方法不带参数。鉴于每个形状都需要以独特的方式渲染自身，像 `Hexagon` 和 `Circle` 这样的子类可以自由地按照自己的喜好重写此方法（见图 5-5）。

![A340876_8_En_5_Fig5_HTML.jpg](img/A340876_8_En_5_Fig5_HTML.jpg)

图 5-5. 经典多态

设计好多态接口后，你就可以在代码中开始做出各种假设。例如，鉴于 `Hexagon` 和 `Circle` 派生自同一个父类（`Shape`），一个 `Shape` 类型的数组可以包含任何派生自该基类的对象。此外，鉴于 `Shape` 为所有派生类型定义了一个多态接口（本例中的 `Draw()` 方法），你可以假设数组中的每个成员都具有此功能。

考虑下面的 `Main()` 方法，它指示一个由 `Shape` 派生类型组成的数组使用 `Draw()` 方法渲染自身：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Shape[] myShapes = new Shape[3];
        myShapes[0] = new Hexagon();
        myShapes[1] = new Circle();
        myShapes[2] = new Hexagon();

        foreach (Shape s in myShapes)
        {
            // Use the polymorphic interface!
            s.Draw();
        }

        Console.ReadLine();
    }
}
```

至此，我们对 OOP 支柱的简要概述就结束了。既然你已经掌握了理论，本章的剩余部分将进一步探讨在 C# 中如何处理封装。第 6 章将详细讲解继承和多态。

## C# 访问修饰符

在处理封装时，你必须始终考虑类型的哪些方面对你的应用程序的各个部分是可见的。具体来说，类型（类、接口、结构、枚举和委托）及其成员（属性、方法、构造函数和字段）是使用特定的关键字来定义的，以控制该项对应用程序其他部分的“可见性”。尽管 C# 定义了多个用于控制访问的关键字，但它们在可以成功应用的位置（类型或成员）上有所不同。表 5-1 记录了每个访问修饰符的作用及其可应用的位置。

**表 5-1.** C# 访问修饰符

| C# 访问修饰符 | 可应用于 | 含义 |
| --- | --- | --- |
| `public` | 类型或类型成员 | 公共成员没有访问限制。公共成员可以从对象以及任何派生类访问。公共类型可以从其他外部程序集访问。 |
| `private` | 类型成员或嵌套类型 | 私有成员只能由定义该成员的类（或结构）访问。 |
| `protected` | 类型成员或嵌套类型 | 受保护成员可以由定义它的类以及任何子类使用。但是，不能使用 C# 点运算符从外部世界访问受保护成员。 |
| `internal` | 类型或类型成员 | 内部成员只能在当前程序集内访问。因此，如果你在 .NET 类库中定义了一组内部类型，其他程序集将无法使用它们。 |
| `protected internal` | 类型成员或嵌套类型 | 当 `protected` 和 `internal` 关键字组合在一个项上时，该项可以在定义它的程序集、定义它的类以及派生类中访问。 |

在本章中，你只关心 `public` 和 `private` 关键字。后续章节将探讨 `internal` 和 `protected internal` 修饰符（在构建 .NET 代码库时很有用）以及 `protected` 修饰符（在创建类层次结构时很有用）的作用。

### 默认访问修饰符

默认情况下，类型成员隐式为 `private`，而类型隐式为 `internal`。因此，以下类定义会自动设置为 `internal`，而该类型的默认构造函数会自动设置为 `private`（不过，正如你所料，私有类构造函数的情况很少见）：

```csharp
// 一个具有私有默认构造函数的内部类。
class Radio
{
    Radio(){}
}
```

如果你想显式声明，可以自己添加这些关键字，不会产生任何不良影响（除了多敲几个键）。

```csharp
// 一个具有私有默认构造函数的内部类。
internal class Radio
{
    private Radio(){}
}
```

要允许程序的其他部分调用对象的成员，必须使用 `public` 关键字（或者可能使用 `protected` 关键字，你将在下一章了解）来定义它们。同样，如果你想将 `Radio` 暴露给外部程序集（在构建 .NET 代码库时同样有用；请参阅第 14 章），则需要添加 `public` 修饰符。

```csharp
// 一个具有公共默认构造函数的公共类。
public class Radio
{
    public Radio(){}
}
```

### 访问修饰符与嵌套类型

如表 5-1 所述，`private`、`protected` 和 `protected internal` 访问修饰符可以应用于嵌套类型。第 6 章将详细讨论嵌套。然而，此时你需要知道的是，嵌套类型是直接在类或结构的作用域内声明的类型。举例来说，下面是一个嵌套在公共类（名为 `SportsCar`）中的私有枚举（名为 `CarColor`）：

```csharp
public class SportsCar
{
    // 没问题！嵌套类型可以标记为 private。
    private enum CarColor
    {
        Red, Green, Blue
    }
}
```

在这里，允许在嵌套类型上应用 `private` 访问修饰符。但是，非嵌套类型（例如 `SportsCar`）只能使用 `public` 或 `internal` 修饰符来定义。因此，以下类定义是非法的：

```csharp
// 错误！非嵌套类型不能标记为 private！
private class SportsCar
{}
```

虽然你没有溢出 `int` 数据类型的边界，但很明显，一本页数为 30,000,000 页的超短篇小说有点不合理。正如你所见，公共字段无法提供捕获逻辑上限（或下限）的方法。如果你当前的系统有一条业务规则规定一本书必须在 1 到 1,000 页之间，你将无法通过编程方式强制执行此规则。因此，公共字段通常不应出现在生产级别的类定义中。

> **注意**
>
> 更具体地说，表示对象状态的类成员不应标记为 `public`。正如你将在本章后面看到的，公共常量和公共只读字段非常有用。

封装提供了一种保护对象状态数据完整性的方法。与其定义公共字段（这很容易导致数据损坏），你应该养成定义私有数据的习惯，并使用两种主要技术之一间接操作这些数据。

*   你可以定义一对公共访问器（`get`）和修改器（`set`）方法。
*   你可以定义一个公共的 .NET 属性。

无论你选择哪种技术，关键在于，一个封装良好的类应该保护其数据，并对外界隐藏其操作细节。这通常被称为黑盒编程。这种方法的美妙之处在于，对象可以自由地更改给定方法在底层实现的方式。只要方法的参数和返回值保持不变，它就不会破坏任何使用它的现有代码。

## 使用传统访问器和修改器实现封装

在本章剩余篇幅中，你将构建一个相当完整的类来模拟通用员工。首先，创建一个名为 `EmployeeApp` 的新控制台应用程序项目，并使用“项目”->“添加类”菜单项插入一个新类文件（命名为 `Employee.cs`）。用以下字段、方法和构造函数更新 `Employee` 类：

```csharp
class Employee
{
    // 字段数据。
    private string empName;
    private int empID;
    private float currPay;

    // 构造函数。
    public Employee() {}
    public Employee(string name, int id, float pay)
    {
        empName = name;
        empID = id;
        currPay = pay;
    }

    // 方法。
    public void GiveBonus(float amount)
    {
        currPay += amount;
    }
    public void DisplayStats()
    {
        Console.WriteLine("姓名: {0}", empName);
        Console.WriteLine("ID: {0}", empID);
        Console.WriteLine("薪资: {0}", currPay);
    }
}
```

请注意，`Employee` 类的字段当前是使用 `private` 关键字定义的。因此，`empName`、`empID` 和 `currPay` 字段无法从对象变量直接访问。所以，`Main()` 中的以下逻辑会导致编译器错误：

```csharp
static void Main(string[] args)
{
    Employee emp = new Employee();
    // 错误！无法从对象直接访问私有成员！
    emp.empName = "Marv";
}
```

如果你希望外部世界能与员工的完整姓名进行交互，一种传统方法（在 Java 中很常见）是定义访问器（`get` 方法）和修改器（`set` 方法）。`get` 方法的作用是向调用者返回底层状态数据的当前值。`set` 方法允许调用者更改底层状态数据的当前值，前提是满足定义的业务规则。

为了说明这一点，让我们封装 `empName` 字段。为此，将以下 `public` 方法添加到 `Employee` 类。请注意，`SetName()` 方法会对传入数据执行检查，以确保字符串长度不超过 15 个字符。如果超过，则向控制台打印错误信息并返回，而不更改 `empName` 字段。

> **注意**
>
> 如果这是一个生产级别的类，你还需要在构造函数逻辑中检查员工姓名的字符长度。暂时忽略这个细节，稍后在学习 .NET 属性语法时，你会清理这段代码。

```csharp
class Employee
{
    // 字段数据。
    private string empName;
    ...

    // 访问器（get 方法）。
    public string GetName()
    {
        return empName;
    }

    // 修改器（set 方法）。
    public void SetName(string name)
    {
        // 在赋值前对传入值进行检查。
        if (name.Length > 15)
            Console.WriteLine("错误！姓名长度超过 15 个字符！");
        else
            empName = name;
    }
}
```

这种技术需要两个名称不同的方法来操作单个数据点。要测试你的新方法，请按如下方式更新 `Main()` 方法：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 封装的乐趣 *****\n");
    Employee emp = new Employee("Marvin", 456, 30_000);
    emp.GiveBonus(1000);
    emp.DisplayStats();

    // 使用 get/set 方法与对象的姓名进行交互。
    emp.SetName("Marv");
    Console.WriteLine("员工姓名为: {0}", emp.GetName());
    Console.ReadLine();
}
```

由于 `SetName()` 方法中的代码，如果你尝试指定超过 15 个字符（如下所示），你会发现硬编码的错误信息被打印到控制台：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 封装的乐趣 *****\n");
    ...
    // 超过 15 个字符！错误信息将打印到控制台。
    Employee emp2 = new Employee();
    emp2.SetName("Xena the warrior princess");
    Console.ReadLine();
}
```

到目前为止，一切顺利。你已经使用两个名为 `GetName()` 和 `SetName()` 的公共方法封装了私有的 `empName` 字段。如果你要进一步封装 `Employee` 类中的数据，则需要添加各种其他方法（例如 `GetID()`、`SetID()`、`GetCurrentPay()`、`SetCurrentPay()`）。每个修改器方法内部都可以包含多行代码来检查其他业务规则。虽然这当然可以做到，但 C# 语言提供了一种有用的替代表示法来封装类数据。

## 使用 .NET 属性实现封装

虽然你可以使用传统的 `get` 和 `set` 方法来封装字段数据，但 .NET 语言更倾向于使用属性来强制实现数据封装。首先，要理解属性只是对“真正”的访问器和修改器方法的简化。因此，作为类设计者，你仍然可以在进行值赋值之前执行任何必要的内部逻辑（例如，将值转换为大写、清除非法字符、检查数值的边界等）。

以下是更新后的 `Employee` 类，现在使用属性语法而不是传统的 `get` 和 `set` 方法来强制封装每个字段：

```csharp
class Employee
{
    // 字段数据。
    private string empName;
    private int empID;
    private float currPay;

    // 属性！
    public string Name
    {
        get { return empName; }
        set
        {
            if (value.Length > 15)
                Console.WriteLine("错误！姓名长度超过 15 个字符！");
            else
                empName = value;
        }
    }

    // 我们可以为这些属性的 set 添加额外的业务规则；
    // 但是，对于此示例，没有必要这样做。
    public int ID
    {
        get { return empID; }
        set { empID = value; }
    }

    public float Pay
    {
        get { return currPay; }
        set { currPay = value; }
    }
    ...
}
```

C# 属性是通过在属性内部直接定义 `get` 作用域（访问器）和 `set` 作用域（修改器）来构成的。请注意，属性通过看似返回值的方式指定了它封装的数据类型。还要注意，与方法不同，属性在定义时不使用括号（即使是空括号）。考虑一下对你当前的 `ID` 属性的注释：

```csharp
// 'int' 表示此属性封装的数据类型。
public int ID // 注意没有括号。
{
    get { return empID; }
    set { empID = value; }
}
```

在属性的 `set` 作用域内，你使用一个名为 `value` 的标记，它表示调用者用于给属性赋值的传入值。这个标记不是真正的 C# 关键字，而是所谓的上下文关键字。当 `value` 标记位于属性的 `set` 作用域内时，它始终表示调用者正在赋的值，并且始终与属性本身具有相同的基础数据类型。因此，请注意 `Name` 属性如何仍然可以像这样测试字符串的范围：

```
public string Name
{
    get { return empName; }
    set
    {
        // 这里，value 实际上是一个字符串。
        if (value.Length > 15)
            Console.WriteLine("错误！姓名长度超过 15 个字符！");
        else
            empName = value;
    }
}
```

当你将这些属性就位后，对调用者来说，它看起来像是在获取和设置一个公共数据点；然而，正确的 `get` 和 `set` 块会在幕后被调用，以保持封装性。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 封装的乐趣 *****\n");
    Employee emp = new Employee("Marvin", 456, 30000);
    emp.GiveBonus(1000);
    emp.DisplayStats();
    // 重置然后获取 Name 属性。
    emp.Name = "Marv";
    Console.WriteLine("员工姓名为: {0}", emp.Name);
    Console.ReadLine();
}
```

属性（相对于访问器和修改器方法）也使你的类型更易于操作，因为属性能够响应 `C#` 的内置运算符。为了说明这一点，假设 `Employee` 类类型有一个表示员工年龄的内部私有成员变量。以下是相关的更新（注意构造函数链的使用）：

```csharp
class Employee
{
    ...
    // 新字段和属性。
    private int empAge;
    public int Age
    {
        get { return empAge; }
        set { empAge = value; }
    }
    // 更新后的构造函数。
    public Employee() {}
    public Employee(string name, int id, float pay)
        :this(name, 0, id, pay){}
    public Employee(string name, int age, int id, float pay)
    {
        empName = name;
        empID = id;
        empAge = age;
        currPay = pay;
    }
    // 更新后的 DisplayStats() 方法现在包含年龄。
    public void DisplayStats()
    {
        Console.WriteLine("Name: {0}", empName);
        Console.WriteLine("ID: {0}", empID);
        Console.WriteLine("Age: {0}", empAge);
        Console.WriteLine("Pay: {0}", currPay);
    }
}
```

现在假设你创建了一个名为 `joe` 的 `Employee` 对象。在他生日那天，你想将年龄增加一岁。使用传统的访问器和修改器方法，你需要编写如下代码：

```csharp
Employee joe = new Employee();
joe.SetAge(joe.GetAge() + 1);
```

然而，如果你使用名为 `Age` 的属性来封装 `empAge`，你就可以简单地这样写：

```csharp
Employee joe = new Employee();
joe.Age++;
```

### 作为表达式体成员的属性（新特性）

如前所述，属性的 `get` 和 `set` 访问器也可以写成表达式体成员。规则和语法相同：单行方法可以使用新语法编写。因此，`Age` 属性可以这样写：

```csharp
public int Age
{
    get => empAge;
    set => empAge = value;
}
```

两种语法都会编译成相同的 `IL`，因此使用哪种语法完全取决于你。在本文中，你会看到两种风格的混合使用，以保持对它们的可见性，而不是因为我遵循特定的代码风格。

### 在类定义中使用属性

属性，特别是属性的 `set` 部分，通常是封装类业务规则的地方。目前，`Employee` 类有一个 `Name` 属性，确保名称不超过 15 个字符。其余属性（`ID`、`Pay` 和 `Age`）也可以更新为包含任何相关逻辑。

虽然这很好，但也要考虑类构造函数通常在内部做什么。它会接收传入的参数，检查有效数据，然后赋值给内部的私有字段。目前，你的主构造函数没有测试传入的字符串数据是否在有效范围内，因此你可以像这样更新这个成员：

```csharp
public Employee(string name, int age, int id, float pay)
{
    // 嗯，这似乎是个问题...
    if (name.Length > 15)
        Console.WriteLine("错误！名称长度超过 15 个字符！");
    else
        empName = name;
    empID = id;
    empAge = age;
    currPay = pay;
}
```

我相信你能看出这种方法的问题。`Name` 属性和你的主构造函数在执行相同的错误检查。如果你还要对其他数据点进行检查，就会产生大量重复代码。为了简化代码并将所有错误检查集中到一个位置，最好在需要获取或设置值时始终在类中使用属性。考虑以下更新后的构造函数：

```csharp
public Employee(string name, int age, int id, float pay)
{
    // 更好！在设置类数据时使用属性。
    // 这减少了重复错误检查的数量。
    Name = name;
    Age = age;
    ID = id;
    Pay = pay;
}
```

除了在赋值时更新构造函数以使用属性外，在整个类实现中使用属性以确保始终执行业务规则也是一种良好的实践。在许多情况下，直接引用底层私有数据的唯一地方就是在属性本身内部。考虑到这一点，以下是更新后的 `Employee` 类：

```csharp
class Employee
{
    // 字段数据。
    private string empName;
    private int empID;
    private float currPay;
    private int empAge;
    // 构造函数。
    public Employee() { }
    public Employee(string name, int id, float pay)
        :this(name, 0, id, pay){}
    public Employee(string name, int age, int id, float pay)
    {
        Name = name;
        Age = age;
        ID = id;
        Pay = pay;
    }
    // 方法。
    public void GiveBonus(float amount)
    { Pay += amount; }
    public void DisplayStats()
    {
        Console.WriteLine("Name: {0}", Name);
        Console.WriteLine("ID: {0}", ID);
        Console.WriteLine("Age: {0}", Age);
        Console.WriteLine("Pay: {0}", Pay);
    }
    // 属性与之前相同...
    ...
}
```

### 只读和只写属性

在封装数据时，你可能希望配置一个只读属性。为此，只需省略 `set` 块。同样，如果你想要一个只写属性，则省略 `get` 块。例如，假设你有一个名为 `SocialSecurityNumber` 的新属性，它封装了一个名为 `empSSN` 的私有 `string` 变量。如果你想将其设为只读属性，可以这样写：

```csharp
public string SocialSecurityNumber
{
    get { return empSSN; }
}
```

现在假设你的类构造函数有一个新参数，允许调用者设置对象的 SSN。由于 `SocialSecurityNumber` 属性是只读的，你不能像这样设置值：

```csharp
public Employee(string name, int age, int id, float pay, string ssn)
{
    Name = name;
    Age = age;
    ID = id;
    Pay = pay;
    // 哎呀！如果属性是只读的，这就不再可能了。
    SocialSecurityNumber = ssn;
}
```

除非你愿意将属性重新设计为读写属性，否则你唯一的选择就是在构造函数逻辑中使用底层的 `empSSN` 成员变量，如下所示：

```csharp
public Employee(string name, int age, int id, float pay, string ssn)
{
    ...
    // 根据需要检查传入的 ssn 参数，然后设置值。
    empSSN = ssn;
}
```

**源代码**

你可以在第 `5` 章的 `EmployeeApp` 项目中找到相关代码。

### 重温 static 关键字：定义静态属性

# 静态属性与自动属性

在本章前面，你学习了 `static` 关键字的作用。既然你已经理解了 C# 属性语法的使用，我们可以正式介绍静态属性。在本章前面创建的 `StaticDataAndMembers` 项目中，你的 `SavingsAccount` 类有两个用于获取和设置利率的公共静态方法。然而，更标准的做法是将这个数据点封装在一个静态属性中。示例如下（注意 `static` 关键字的使用）：

```csharp
// 一个简单的储蓄账户类。
class SavingsAccount
{
    // 实例级数据。
    public double currBalance;
    // 静态数据点。
    private static double currInterestRate = 0.04;
    // 静态属性。
    public static double InterestRate
    {
        get { return currInterestRate; }
        set { currInterestRate = value; }
    }
    ...
}
```

如果你想使用这个属性来代替之前的静态方法，你可以像这样更新你的 `Main()` 方法：

```csharp
// 通过属性打印当前利率。
Console.WriteLine("利率是：{0}", SavingsAccount.InterestRate);
```

### 理解自动属性

在构建属性来封装数据时，通常会发现 `set` 作用域中包含用于执行业务规则的代码。然而，在某些情况下，除了简单的取值和赋值操作外，你可能不需要任何实现逻辑。这意味着你最终可能会编写大量类似如下的代码：

```csharp
// 使用标准属性语法的 Car 类型
class Car
{
    private string carName = "";
    public string PetName
    {
        get { return carName; }
        set { carName = value; }
    }
}
```

在这些情况下，多次定义私有支持字段和简单的属性定义会显得相当冗长。举例来说，如果你要建模一个需要九个私有字段数据的类，最终你将编写九个相关的属性，而这些属性仅仅是用于封装服务的薄包装。

为了简化提供字段数据简单封装的过程，你可以使用自动属性语法。顾名思义，此特性将使用一种新的语法，把定义私有支持字段和相关 C# 属性成员的工作交给编译器处理。为了说明这一点，创建一个名为 `AutoProps` 的新控制台应用程序项目。现在，考虑使用此语法快速创建三个属性的 `Car` 类的重构版本：

```csharp
class Car
{
    // 自动属性！无需定义支持字段。
    public string PetName { get; set; }
    public int Speed { get; set; }
    public string Color { get; set; }
}
```

**注意**

Visual Studio 提供了 `prop` 代码片段。如果你在类定义中键入 `prop` 并按两次 Tab 键，IDE 将生成一个新自动属性的起始代码。然后，你可以使用 Tab 键循环浏览定义的每个部分以填写详细信息。试试看！

在定义自动属性时，你只需指定访问修饰符、基础数据类型、属性名称以及空的 `get`/`set` 作用域。在编译时，你的类型将获得一个自动生成的私有支持字段以及 `get`/`set` 逻辑的合适实现。

**注意**

自动生成的私有支持字段的名称在你的 C# 代码库中不可见。查看它的唯一方法是使用诸如 `ildasm.exe` 之类的工具。

从 C# 6 版本开始，可以通过省略 `set` 作用域来定义“只读自动属性”。但是，无法定义只写属性。为了巩固理解，请考虑以下内容：

```csharp
// 只读属性？这是可以的！
public int MyReadOnlyProp { get; }
// 只写属性？错误！
public int MyWriteOnlyProp { set; }
```

#### 与自动属性交互

由于编译器会在编译时定义私有支持字段（并且这些字段在 C# 代码中无法直接访问），因此定义自动属性的类必须始终使用属性语法来获取和设置底层值。这一点很重要，因为许多程序员会在类定义中直接使用私有字段，而在此情况下这是不可能的。例如，如果 `Car` 类要提供一个 `DisplayStats()` 方法，它需要使用属性名称来实现此方法。

```csharp
class Car
{
    // 自动属性！
    public string PetName { get; set; }
    public int Speed { get; set; }
    public string Color { get; set; }

    public void DisplayStats()
    {
        Console.WriteLine("Car Name: {0}", PetName);
        Console.WriteLine("Speed: {0}", Speed);
        Console.WriteLine("Color: {0}", Color);
    }
}
```

当你使用通过自动属性定义的对象时，你将能够使用预期的属性语法来赋值和获取值。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Automatic Properties *****\n");
    Car c = new Car();
    c.PetName = "Frank";
    c.Speed = 55;
    c.Color = "Red";
    Console.WriteLine("Your car is named {0}? That's odd...",
        c.PetName);
    c.DisplayStats();
    Console.ReadLine();
}
```

#### 自动属性与默认值

当你使用自动属性封装数值或布尔数据时，你可以直接在代码库中使用自动生成的类型属性，因为隐藏的支持字段会被分配一个安全的默认值（布尔值为 `false`，数值数据为 `0`）。但是，请注意，如果你使用自动属性语法包装另一个类变量，隐藏的私有引用类型也将被设置为默认值 `null`（如果不小心，这可能会带来问题）。

让我们在当前项目中插入一个名为 `Garage` 的新类，它使用了两个自动属性（当然，一个真实的车库类可能会维护一个 `Car` 对象的集合；但这里请忽略这个细节）。

```csharp
class Garage
{
    // 隐藏的 int 支持字段被设置为零！
    public int NumberOfCars { get; set; }
    // 隐藏的 Car 支持字段被设置为 null！
    public Car MyAuto { get; set; }
}
```

鉴于 C# 对字段数据的默认值，你可以直接打印出 `NumberOfCars` 的值（因为它被自动赋值为零），但如果你直接调用 `MyAuto`，在运行时将会收到“空引用异常”，因为后台使用的 `Car` 成员变量尚未被分配一个新对象。

```csharp
static void Main(string[] args)
{
    ...
    Garage g = new Garage();
    // 可以，打印默认值零。
    Console.WriteLine("Number of Cars: {0}", g.NumberOfCars);
    // 运行时错误！支持字段当前为 null！
    Console.WriteLine(g.MyAuto.PetName);
    Console.ReadLine();
}
```

为了解决这个问题，你可以更新类构造函数，以确保对象以安全的方式创建。示例如下：

```csharp
class Garage
{
    // 隐藏的支持字段被设置为零！
    public int NumberOfCars { get; set; }
    // 隐藏的支持字段被设置为 null！
    public Car MyAuto { get; set; }

    // 必须使用构造函数来覆盖分配给隐藏支持字段的默认值。
    public Garage()
    {
        MyAuto = new Car();
        NumberOfCars = 1;
    }
    public Garage(Car car, int number)
    {
        MyAuto = car;
        NumberOfCars = number;
    }
}
```

通过此修改，你现在可以将一个 `Car` 对象放入 `Garage` 对象中，如下所示：

# C# 自动属性与对象初始化语法

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Automatic Properties *****\n");
    // 制造一辆车。
    Car c = new Car();
    c.PetName = "Frank";
    c.Speed = 55;
    c.Color = "Red";
    c.DisplayStats();
    // 把车放进车库。
    Garage g = new Garage();
    g.MyAuto = c;
    Console.WriteLine("Number of Cars in garage: {0}", g.NumberOfCars);
    Console.WriteLine("Your car is named: {0}", g.MyAuto.PetName);
    Console.ReadLine();
}
```

## 自动属性的初始化

虽然之前的方法完全可行，但从 C# 6 开始，你获得了一项语言特性，可以简化自动属性初始值的赋值方式。回顾本章开头，类的数据字段可以在声明时直接赋初始值。示例如下：

```csharp
class Car
{
    private int numberOfDoors = 2;
}
```

类似地，C# 现在允许你为编译器生成的底层支持字段赋初始值。这让你无需在类构造函数中添加额外的代码语句，就能确保属性数据按预期生效。

以下是 `Garage` 类的更新版本，它将自动属性初始化为合适的值。请注意，你不再需要在默认类构造函数中添加额外逻辑来确保安全赋值。在此版本中，你直接将一个新的 `Car` 对象赋值给 `MyAuto` 属性。

```csharp
class Garage
{
    // 隐藏的支持字段被设置为 1。
    public int NumberOfCars { get; set; } = 1;
    // 隐藏的支持字段被设置为一个新的 Car 对象。
    public Car MyAuto { get; set; } = new Car();
    public Garage(){}
    public Garage(Car car, int number)
    {
        MyAuto = car;
        NumberOfCars = number;
    }
}
```

你可能会同意，自动属性是 C# 编程语言的一个优秀特性，因为你可以使用简洁的语法为类定义多个属性。当然要注意，如果你要构建的属性需要除获取和设置底层私有字段之外的额外代码（例如数据验证逻辑、写入事件日志、与数据库通信等），你将需要手动定义一个“常规”的 .NET 属性类型。C# 自动属性除了为底层（编译器生成的）私有数据提供简单的封装外，不会做更多事情。

**源代码**

你可以在 `Chapter 5` 子目录中找到 `AutoProps` 项目。

## 理解对象初始化语法

如本章所示，构造函数允许你在创建新对象时指定初始值。与此相关，属性允许你以安全的方式获取和设置底层数据。当你使用其他人的类（包括 .NET 基类库中的类）时，你常常会发现没有一个构造函数能让你设置所有底层状态数据。鉴于此，程序员通常被迫选择最佳的构造函数，然后使用提供的若干属性进行赋值。

为了简化对象初始化和运行的过程，C# 提供了对象初始化语法。使用这种技术，你可以在几行代码内创建一个新的对象变量，并同时设置一系列属性和/或公共字段。从语法上讲，对象初始化器由一个逗号分隔的指定值列表组成，并用 `{` 和 `}` 标记括起来。初始化列表中的每个成员都映射到被初始化对象的公共字段或公共属性的名称。

为了演示这种语法，创建一个名为 `ObjectInitializers` 的新控制台应用程序项目。现在，考虑一个使用自动属性创建的简单类 `Point`（这对于对象初始化语法并非必需，但有助于编写简洁的代码）。

```csharp
class Point
{
    public int X { get; set; }
    public int Y { get; set; }
    public Point(int xVal, int yVal)
    {
        X = xVal;
        Y = yVal;
    }
    public Point() { }
    public void DisplayStats()
    {
        Console.WriteLine("[{0}, {1}]", X, Y);
    }
}
```

现在考虑如何使用以下任何一种方法创建 `Point` 对象：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 对象初始化语法乐趣多 *****\n");
    // 通过手动设置每个属性来创建 Point。
    Point firstPoint = new Point();
    firstPoint.X = 10;
    firstPoint.Y = 10;
    firstPoint.DisplayStats();
    // 或者通过自定义构造函数创建 Point。
    Point anotherPoint = new Point(20, 20);
    anotherPoint.DisplayStats();
    // 或者使用对象初始化语法创建 Point。
    Point finalPoint = new Point { X = 30, Y = 30 };
    finalPoint.DisplayStats();
    Console.ReadLine();
}
```

最后一个 `Point` 变量并没有使用自定义构造函数（传统做法可能会这样），而是直接给公共的 `X` 和 `Y` 属性赋值。在幕后，会调用该类型的默认构造函数，然后设置指定属性的值。因此，对象初始化语法只是使用默认构造函数创建类变量并逐个属性设置状态数据的简写形式。

### 使用初始化语法调用自定义构造函数

前面的示例通过隐式调用类型的默认构造函数来初始化 `Point` 类型。

```csharp
// 这里，默认构造函数被隐式调用。
Point finalPoint = new Point { X = 30, Y = 30 };
```

如果你想明确这一点，也可以显式调用默认构造函数，如下所示：

```csharp
// 这里，默认构造函数被显式调用。
Point finalPoint = new Point() { X = 30, Y = 30 };
```

请注意，当你使用初始化语法构造类型时，可以调用该类定义的任何构造函数。你的 `Point` 类型当前定义了一个双参数构造函数来设置 (x, y) 位置。因此，下面的 `Point` 声明会导致 `X` 值为 `100`，`Y` 值为 `100`，尽管构造函数参数指定了值 `10` 和 `16`：

```csharp
// 调用自定义构造函数。
Point pt = new Point(10, 16) { X = 100, Y = 100 };
```

鉴于当前 `Point` 类型的定义，在使用初始化语法的同时调用自定义构造函数并不是特别有用（而且有点冗长）。然而，如果你的 `Point` 类型提供了一个新的构造函数，允许调用者设置颜色（通过一个名为 `PointColor` 的自定义 `enum`），那么自定义构造函数和对象初始化语法的结合就变得清晰了。假设你已经将 `Point` 更新如下：

```csharp
enum PointColor
{ LightBlue, BloodRed, Gold }
class Point
{
    public int X { get; set; }
    public int Y { get; set; }
    public PointColor Color{ get; set; }
    public Point(int xVal, int yVal)
    {
        X = xVal;
        Y = yVal;
        Color = PointColor.Gold;
    }
    public Point(PointColor ptColor)
    {
        Color = ptColor;
    }
    public Point()
        : this(PointColor.BloodRed){ }
    public void DisplayStats()
    {
        Console.WriteLine("[{0}, {1}]", X, Y);
        Console.WriteLine("Point 颜色为 {0}", Color);
    }
}
```

有了这个新的构造函数，你现在可以创建一个金色点（位置在 90, 20），如下所示：

```csharp
// 使用初始化语法调用更有趣的自定义构造函数。
Point goldPoint = new Point(PointColor.Gold){ X = 90, Y = 20 };
goldPoint.DisplayStats();
```

### 使用初始化语法初始化数据

正如本章前面简要提到的（并在第 6 章中详细探讨），"has-a"关系允许你通过定义现有类的成员变量来组合新类。例如，假设你现在有一个 `Rectangle` 类，它使用 `Point` 类型来表示其左上角和右下角的坐标。由于自动属性会将类变量的所有字段设置为 `null`，你将使用"传统"属性语法来实现这个新类。

# C# 高级特性

## 对象初始化语法

使用对象初始化语法，你可以创建一个新的`Rectangle`变量并按如下方式设置内部的`Point`对象：

```csharp
// 创建并初始化一个 Rectangle。
Rectangle myRect = new Rectangle
{
    TopLeft = new Point { X = 10, Y = 10 },
    BottomRight = new Point { X = 200, Y = 200}
};
```

同样，对象初始化语法的好处在于它基本上减少了按键次数（假设没有合适的构造函数）。以下是建立类似`Rectangle`的传统方法：

```csharp
// 老派方法。
Rectangle r = new Rectangle();
Point p1 = new Point();
p1.X = 10;
p1.Y = 10;
r.TopLeft = p1;
Point p2 = new Point();
p2.X = 200;
p2.Y = 200;
r.BottomRight = p2;
```

虽然你可能觉得对象初始化语法需要一点时间来适应，但一旦你熟悉了这种代码，你会非常满意于它能以最小的麻烦和干扰，快速建立新对象的状态。

`源代码`：你可以在第`5`章的子目录中找到`ObjectInitilizers`项目。

## 使用常量字段数据

C# 提供了`const`关键字来定义常量数据，这些数据在初始赋值后永远不能更改。正如你可能猜到的，当你在应用程序中定义一组与给定类或结构逻辑相关的已知值时，这会很有帮助。

假设你正在构建一个名为`MyMathClass`的工具类，它需要定义一个圆周率的值（为简单起见，我们假设为 3.14）。首先创建一个名为`ConstData`的新控制台应用程序项目。考虑到你不希望允许其他开发者在代码中更改这个值，圆周率可以用以下常量来建模：

```csharp
namespace ConstData
{
    class MyMathClass
    {
        public const double PI = 3.14;
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***** Fun with Const *****\n");
            Console.WriteLine("The value of PI is: {0}", MyMathClass.PI);
            // 错误！不能更改常量！
            // MyMathClass.PI = 3.1444;
            Console.ReadLine();
        }
    }
}
```

请注意，你使用类名前缀（即`MyMathClass.PI`）来引用由`MyMathClass`定义的常量数据。这是因为类的常量字段是隐式静态的。然而，在方法或属性的作用域内定义和访问局部常量变量是允许的。示例如下：

```csharp
static void LocalConstStringVariable()
{
    // 可以直接访问局部常量数据点。
    const string fixedStr = "Fixed string Data";
    Console.WriteLine(fixedStr);
    // 错误！
    // fixedStr = "This will not work!";
}
```

无论你在何处定义常量数据，始终要记住的一点是，分配给常量的初始值必须在定义常量时指定。因此，如果你修改`MyMathClass`，使得圆周率的值在类构造函数中赋值，如下所示：

```csharp
class MyMathClass
{
    // 尝试在构造函数中设置 PI？
    public const double PI;
    public MyMathClass()
    {
        // 不可能——必须在声明时赋值。
        PI = 3.14;
    }
}
```

你会收到一个编译时错误。这个限制的原因在于常量数据的值必须在编译时已知。而构造函数（或任何其他方法）是在运行时调用的。

### 理解只读字段

与常量数据密切相关的是只读字段数据（不应与只读属性混淆）。与常量一样，只读字段在初始赋值后不能更改。然而，与常量不同的是，分配给只读字段的值可以在运行时确定，因此可以在构造函数的作用域内合法赋值，但不能在其他地方赋值。

当你直到运行时才知道某个字段的值时，这可能会很有帮助，也许是因为你需要读取外部文件来获取该值，但又希望确保该值在那之后不会改变。为了说明起见，假设对`MyMathClass`进行如下更新：

```csharp
class MyMathClass
{
    // 只读字段可以在构造函数中赋值，
    // 但不能在其他地方赋值。
    public readonly double PI;
    public MyMathClass ()
    {
        PI = 3.14;
    }
}
```

同样，任何在构造函数作用域之外对标记为`readonly`的字段进行赋值的尝试都会导致编译器错误。

```csharp
class MyMathClass
{
    public readonly double PI;
    public MyMathClass ()
    {
        PI = 3.14;
    }
    // 错误！
    public void ChangePI()
    { PI = 3.14444;}
}
```

### 静态只读字段

与常量字段不同，只读字段不是隐式静态的。因此，如果你想从类级别公开`PI`，必须显式使用`static`关键字。如果你在编译时就知道静态只读字段的值，初始赋值看起来与常量类似（然而，在这种情况下，既然你是在声明时分配数据字段，那么一开始直接使用`const`关键字会更简单）。

```csharp
class MyMathClass
{
    public static readonly double PI = 3.14;
}
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with Const *****");
        Console.WriteLine("The value of PI is: {0}", MyMathClass.PI);
        Console.ReadLine();
    }
}
```

但是，如果静态只读字段的值直到运行时才知道，你必须使用本章前面描述的静态构造函数。

```csharp
class MyMathClass
{
    public static readonly double PI;
    static MyMathClass()
    { PI = 3.14; }
}
```

`源代码`：你可以在第`5`章的子目录中找到`ConstData`项目。

## 理解分部类

最后但同样重要的是，理解 C# 中 `partial` 关键字的作用至关重要。一个生产级别的类很容易在一个 `*.cs` 文件中包含成百上千行代码。事实证明，在创建类时，许多样板代码在编写完成后基本上可以忽略。例如，字段数据、属性和构造函数在生产过程中往往保持不变，而方法则经常需要修改以适应更新的算法等。

在 C# 中，你可以将一个类分割到多个代码文件中，从而将样板代码与更实用（且更复杂）的成员隔离开来。为了说明分部类的用途，请在 Visual Studio 中打开本章前面创建的 `EmployeeApp` 项目，然后打开 `Employee.cs` 文件进行编辑。回想一下，这个单一文件包含了该类的所有方面的代码。

```csharp
class Employee
{
    // 字段数据
    // 构造函数
    // 方法
    // 属性
}
```

使用分部类，你可以选择将（例如）属性、构造函数和字段数据移动到一个名为 `Employee.Core.cs` 的新文件中（文件名无关紧要）。第一步是在当前类定义中添加 `partial` 关键字，并剪切要放入新文件的代码。

```csharp
// Employee.cs
partial class Employee
{
    // 方法
    // 属性
}
```

接下来，假设你已在项目中插入了一个新的类文件，你可以通过简单的剪切粘贴操作将数据字段和构造函数移动到新文件中。此外，你必须在类定义的这一部分添加 `partial` 关键字。示例如下：

```
// Employee.Core.cs
partial class Employee
{
// 字段数据
// 构造函数
}
```

**注意**

请记住，分部类定义的每个方面都必须使用 `partial` 关键字进行标记！

编译修改后的项目后，你应该看不到任何差异。分部类的整个概念仅在设计时实现。应用程序编译后，程序集中只有一个统一的类。定义分部类型时，唯一的要求是类型名称（本例中为 `Employee`）必须相同，并且定义在同一个 .NET 命名空间内。

### 分部类的用例？

现在你已经了解了如何定义分部类的机制，你可能想知道究竟何时（以及是否）需要这样做。老实说，你可能不需要经常使用分部类定义。然而，Visual Studio 在后台一直在使用它们。例如，如果你使用 Windows Presentation Foundation (WPF) 构建图形用户界面，你会注意到 Visual Studio 会将所有设计器生成的代码放入一个专用的分部类文件中，让你可以专注于自定义编程逻辑（而不会被设计器生成的代码干扰）。

**源代码**

你可以在第 `5` 章的 `Chapter` 子目录中找到 `EmployeeAppPartial` 项目。

### 总结

本章的目的是向你介绍 C# 类类型的作用。正如你所见，类可以包含任意数量的构造函数，使对象用户能够在创建时建立对象的状态。本章还阐述了几种类设计技术（以及相关关键字）。回顾一下，`this` 关键字可用于获取对当前对象的访问权，`static` 关键字允许你定义绑定在类（而非对象）级别的字段和成员，而 `const` 关键字（以及 `readonly` 修饰符）允许你定义一个在初始赋值后永远不会改变的数据点。

本章的大部分内容深入探讨了 OOP 的第一个支柱：封装。你学习了 C# 的访问修饰符、类型属性的作用、对象初始化语法以及分部类。掌握了这些知识后，你现在可以转向下一章，学习如何使用继承和多态构建相关的类家族。
```