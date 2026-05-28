# 理解封装

在第 3 章和第 4 章中，你考察了许多核心语法结构，这些结构对于你可能正在开发的任何 .NET 应用程序来说都是常见的。在这里，你将开始考察 C# 的面向对象能力。首要任务是考察构建支持任意数量*构造函数*的、定义良好的类类型的过程。在理解了定义类和分配对象的基础知识之后，本章的其余部分将考察*封装*的作用。在此过程中，你将学习如何定义类属性，并理解 `static` 关键字、对象初始化语法、只读字段、常量数据和分部类的细节。

## 介绍 C# 类类型

就 .NET 平台而言，最基本的编程结构是*类类型*。正式地说，类是一种用户定义的类型，由字段数据（通常称为*成员变量*）和操作这些数据的成员（例如构造函数、属性、方法、事件等）组成。总的来说，字段数据的集合代表了类实例（也称为*对象*）的“状态”。像 C# 这样的面向对象语言的优势在于，通过将数据和相关功能组合在一个统一的类定义中，你能够根据现实世界中的实体来建模你的软件。

为了开始学习，创建一个名为 `SimpleClassExample` 的新 C# 控制台应用程序项目。接下来，使用“项目”![image](img/image01665.jpeg)“添加类”菜单选项，将一个名为 `Car.cs` 的新类文件插入到你的项目中。从结果对话框中选择“类”图标，如图 5-1 所示，然后单击“添加”按钮。

![9781484213339_Fig05-01.jpg](img/image01701.jpeg)

图 5-1. 插入一个新的 C# 类类型

在 C# 中，使用 `class` 关键字定义类。以下是最简单的声明：

```
class Car
{
}
```

在定义了类类型之后，你需要考虑将用于表示其状态的成员变量集。例如，你可能决定汽车使用 `int` 数据类型来表示当前速度，并使用 `string` 数据类型来表示汽车的友好昵称。根据这些初始设计说明，更新你的 `Car` 类如下：

```
class Car
{
  // Car 的“状态”。
  public string petName;
  public int currSpeed;
}
```

请注意，这些成员变量是使用 `public` 访问修饰符声明的。一旦创建了此类型的对象，类的公共成员就可以直接访问。回想一下，术语*对象*用于描述使用 `new` 关键字创建的给定类类型的实例。

![Image](img/image01664.jpeg) **注意**  类的字段数据很少（如果有的话）应该定义为公共的。为了保持状态数据的完整性，更好的设计是将数据定义为私有（或可能受保护），并通过属性（如本章后面所示）允许对数据进行受控访问。然而，为了让第一个示例尽可能简单，公共数据是合适的。

在定义了表示类状态的成员变量集之后，下一步的设计是建立对其行为进行建模的成员。对于此示例，`Car` 类将定义一个名为 `SpeedUp()` 的方法和另一个名为 `PrintState()` 的方法。按如下方式更新你的类：

```
class Car
{
  // Car 的“状态”。
  public string petName;
  public int currSpeed;

  // Car 的功能。
  public void PrintState()
  {
    Console.WriteLine("{0} 正以 {1} MPH 的速度行驶。", petName, currSpeed);
  }

  public void SpeedUp(int delta)
  {
    currSpeed += delta;
  }
}
```

`PrintState()` 基本上是一个诊断函数，它会将给定 `Car` 对象的当前状态直接输出到命令窗口。`SpeedUp()` 会根据传入的 `int` 参数指定的数值来增加 `Car` 的速度。现在，请用以下代码更新 `Program` 类中的 `Main()` 方法：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Class Types *****\n");

  // 分配并配置一个 Car 对象。
  Car myCar = new Car();
  myCar.petName = "Henry";
  myCar.currSpeed = 10;

  // 将汽车加速几次并打印出
  // 新状态。
  for (int i = 0; i <= 10; i++)
  {
    myCar.SpeedUp(5);
    myCar.PrintState();
  }
  Console.ReadLine();
}
```

运行程序后，你会看到 `Car` 变量（`myCar`）在整个应用程序生命周期内都保持其当前状态，如下代码所示：

```
***** Fun with Class Types *****

Henry is going 15 MPH.
Henry is going 20 MPH.
Henry is going 25 MPH.
Henry is going 30 MPH.
Henry is going 35 MPH.
Henry is going 40 MPH.
Henry is going 45 MPH.
Henry is going 50 MPH.
Henry is going 55 MPH.
Henry is going 60 MPH.
Henry is going 65 MPH.
```

## 使用 new 关键字分配对象

如前面的代码示例所示，必须使用 `new` 关键字将对象分配到内存中。如果你没有使用 `new` 关键字，并试图在后续的代码语句中使用你的类变量，将会收到编译器错误。例如，下面的 `Main()` 方法将无法编译：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Class Types *****\n");

  // 编译器错误！忘记使用 'new' 来创建对象！
  Car myCar;
  myCar.petName = "Fred";
}
```

要使用 `new` 关键字正确创建对象，你可以在单行代码中定义并分配一个 `Car` 对象。

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Class Types *****\n");
  Car myCar = new Car();
  myCar.petName = "Fred";
}
```

或者，如果你想在分开的代码行中定义和分配一个类实例，可以这样做：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Class Types *****\n");
  Car myCar;
  myCar = new Car();
  myCar.petName = "Fred";
}
```

在这里，第一条代码语句只是声明了一个对尚未确定的 `Car` 对象的引用。直到你为某个对象分配了一个引用，这个引用才会指向内存中的一个有效对象。

无论如何，至此你已经拥有一个定义了少量数据和基本操作的简单类。为了增强当前 `Car` 类的功能，你需要理解*构造函数*的作用。

## 理解构造函数

鉴于对象具有状态（由对象成员变量的值表示），程序员通常希望在对象使用前为其字段数据分配相关的值。目前，`Car` 类要求 `petName` 和 `currSpeed` 字段逐个字段地进行赋值。对于当前示例来说，这问题不大，因为你只有两个公共数据点。然而，一个类有几十个字段需要处理的情况并不少见。显然，编写 20 条初始化语句来设置 20 个数据点是不可取的！

幸运的是，C# 支持使用*构造函数*，它允许在创建对象时建立其状态。构造函数是类的一种特殊方法，在使用 `new` 关键字创建对象时会被间接调用。但是，与“普通”方法不同，构造函数永远没有返回值（甚至没有 `void`），并且其名称总是与它所构造的类名相同。

### 默认构造函数的作用

每个 C# 类都自带一个“免费的”*默认构造函数*，如果需要，你可以重新定义它。根据定义，默认构造函数从不接受参数。在将新对象分配到内存后，默认构造函数会确保类的所有字段数据都设置为适当的默认值（关于 C# 数据类型默认值的信息，请参阅第 3 章）。

如果你对这些默认赋值不满意，可以重新定义默认构造函数以满足你的需求。为了说明这一点，请按如下方式更新你的 C# `Car` 类：

```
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
...
}
```

在这种情况下，你强制所有 `Car` 对象在创建时都命名为 `Chuck`，速度为 10 mph。这样，你就可以按如下方式创建一个设置为这些默认值的 `Car` 对象：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Class Types *****\n");

  // 调用默认构造函数。
  Car chuck = new Car();

  // 打印 "Chuck is going 10 MPH."
  chuck.PrintState();
...
}
```

### 定义自定义构造函数

通常，类会定义除默认构造函数之外的其他构造函数。这样做，你为对象使用者提供了一种简单且一致的方式，可以在创建对象时直接初始化其状态。思考一下对 `Car` 类的以下更新，它现在总共支持三个构造函数：

```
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

  // 这里，currSpeed 将接收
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

请记住，在 C# 编译器看来，一个构造函数与另一个构造函数的区别在于构造函数参数的数量和/或类型。回顾第 4 章，当你定义一个同名但参数数量或类型不同的方法时，你就是在`重载`该方法。因此，`Car` 类重载了构造函数，以提供多种在声明时创建对象的方式。无论如何，你现在可以使用任何一个公共构造函数来创建 `Car` 对象。示例如下：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Class Types *****\n");

  // 创建一个名为 Chuck，速度为 10 MPH 的 Car。
  Car chuck = new Car();
  chuck.PrintState();

  // 创建一个名为 Mary，速度为 0 MPH 的 Car。
  Car mary = new Car("Mary");
  mary.PrintState();

  // 创建一个名为 Daisy，速度为 75 MPH 的 Car。
  Car daisy = new Car("Daisy", 75);
  daisy.PrintState();
...
}
```

### 再谈默认构造函数

正如你刚刚学到的，所有类都自带一个免费的默认构造函数。因此，如果你在当前项目中插入一个名为 `Motorcycle` 的新类，定义如下：

```
class Motorcycle
{
  public void PopAWheely()
  {
    Console.WriteLine("Yeeeeeee Haaaaaeewww!");
  }
}
```

你可以直接通过默认构造函数创建一个 `Motorcycle` 类型的实例。

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Class Types *****\n");
  Motorcycle mc = new Motorcycle();
  mc.PopAWheely();
...
}
```

然而，一旦你使用任意数量的参数定义了自定义构造函数，默认构造函数就会被静默地从类中移除，不再可用。可以这样理解：如果你没有定义自定义构造函数，C# 编译器会为你提供一个默认构造函数，以便对象使用者能够分配你的类型的实例，并将其字段数据设置为正确的默认值。但是，当你定义了一个独特的构造函数时，编译器会认为你已经自行处理了这些事务。

因此，如果你希望对象使用者既能通过默认构造函数创建你的类型的实例，也能通过自定义构造函数创建，那么你必须*显式地*重新定义默认构造函数。为此，需要理解的是，在绝大多数情况下，类的默认构造函数的实现是故意留空的，因为你所需要的仅仅是创建一个具有默认值的对象的能力。请考虑对 `Motorcycle` 类进行如下更新：

```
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

  // 恢复默认构造函数，该函数会将所有数据成员设置为默认值。
  public Motorcycle() {}

  // 我们的自定义构造函数。
  public Motorcycle(int intensity)
  {
    driverIntensity = intensity;
  }
}
```

![Image](img/image01664.jpeg) **注意** 既然你已经更好地理解了类构造函数的作用，这里有一个便捷的快捷方式。Visual Studio IDE 提供了 `ctor` 代码片段。当你输入 `ctor` 并按下 Tab 键两次时，IDE 会自动定义一个自定义的默认构造函数。然后你可以添加自定义参数和实现逻辑。试试看。

## `this` 关键字的作用

C# 提供了一个 `this` 关键字，用于访问当前类实例。`this` 关键字的一个可能用途是解决作用域歧义，当传入的参数与类的数据字段同名时，就会产生这种歧义。当然，你可以简单地采用一种不会导致此类歧义的命名约定；但是，为了说明 `this` 关键字的这种用法，请用一个新的 `string` 字段（命名为 `name`）来更新你的 `Motorcycle` 类，以表示驾驶员的姓名。接下来，添加一个名为 `SetDriverName()` 的方法，实现如下：

```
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

尽管这段代码可以正常编译，但 Visual Studio 会显示一条警告消息，通知你已将变量赋值给了自身！为了说明这一点，请更新 `Main()` 方法来调用 `SetDriverName()`，然后打印出 `name` 字段的值。你可能会惊讶地发现 `name` 字段的值是一个空字符串！

```
// 创建一个驾驶员名叫 Tiny 的 Motorcycle？
Motorcycle c = new Motorcycle(5);
c.SetDriverName("Tiny");
c.PopAWheely();
Console.WriteLine("Rider name is {0}", c.name); // 打印出一个空的 name 值！
```

问题在于，`SetDriverName()` 的实现将传入的参数*赋值给了自身*，因为编译器假定 `name` 引用的是当前方法作用域内的变量，而不是类作用域内的 `name` 字段。为了告知编译器你想要将当前对象的 `name` 数据字段设置为传入的 `name` 参数，只需使用 `this` 来解决歧义即可。

```
public void SetDriverName(string name)
{
  this.name = name;
}
```

请理解，如果不存在歧义，当类想要访问自己的数据字段或成员时，你不需要强制使用 `this` 关键字，因为 `this` 是隐含的。例如，如果你将 `string` 数据成员从 `name` 重命名为 `driverName`（这也需要你更新 `Main()` 方法），那么 `this` 的使用是可选的，因为不再存在作用域歧义。

```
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

尽管在无歧义的情况下使用 `this` 几乎没有什么好处，但你可能会发现在实现类成员时这个关键字仍然很有用，因为像 Visual Studio 这样的 IDE 在指定 `this` 时会启用 IntelliSense。当你忘记了某个类成员的名称并想快速回忆其定义时，这会很有帮助。请参考图 5-2。

![9781484213339_Fig05-02.jpg](img/image01702.jpeg)

图 5-2. `this` 的 IntelliSense

## 使用 `this` 进行构造函数调用链式连接

`this` 关键字的另一个用途是使用一种称为`构造函数链式连接`的技术来设计类。当你有一个定义了多个构造函数的类时，这种设计模式会很有帮助。鉴于构造函数通常会验证传入的参数以强制执行各种业务规则，因此在类的构造函数集合中发现冗余的验证逻辑是很常见的。请考虑以下更新后的 `Motorcycle`：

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

这里（也许是为了确保骑手的安全），每个构造函数都在确保强度级别永远不会超过 10。虽然这很好，但你在两个构造函数中确实有冗余的代码语句。这并不理想，因为如果你的规则发生变化（例如，强度不应超过 5 而不是 10），你将需要在多个位置更新代码。

改善当前状况的一种方法是在 `Motorcycle` 类中定义一个方法来验证传入的参数。如果这样做，每个构造函数可以在进行字段赋值之前调用此方法。虽然这种方法允许你在业务规则发生变化时隔离需要更新的代码，但你现在要处理以下冗余：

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

一种更简洁的方法是将接受*参数最多*的构造函数指定为“主构造函数”，并让其实现执行所需的验证逻辑。其余的构造函数可以利用 `this` 关键字将传入的参数转发给主构造函数，并根据需要提供任何额外的参数。通过这种方式，你只需要关心维护整个类的一个构造函数，而其余的构造函数基本上是空的。

以下是 `Motorcycle` 类的最终迭代版本（为了说明起见，增加了一个额外的构造函数）。在链式连接构造函数时，请注意 `this` 关键字是如何通过冒号运算符“悬挂”在构造函数声明之外（位于构造函数本身的作用域之外）的。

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

需要理解的是，使用 `this` 关键字进行构造函数链式调用并非强制要求。然而，当你运用这一技巧时，往往能最终得到一个更易于维护且更简洁的类定义。再次强调，通过使用此技巧，你可以简化编程任务，因为实际工作被委托给单个构造函数（通常是参数最多的那个构造函数），而其他构造函数只是“传递责任”。

> **注意** 回顾第 4 章的内容，C# 支持可选参数。如果在类构造函数中使用可选参数，你就能以更少的代码实现与构造函数链式调用相同的效果。稍后你将看到具体做法。

## 观察构造函数流程

最后一点，请务必了解：一旦构造函数将参数传递给指定的主构造函数（并且该主构造函数已处理完数据），最初由调用者调用的构造函数将继续执行其剩余的代码语句。为了阐明这一点，请为 `Motorcycle` 类的每个构造函数添加一个合适的 `Console.WriteLine()` 调用。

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
        Console.WriteLine("在接收 int 参数的构造函数中");
    }

    public Motorcycle(string name)
        : this(0, name)
    {
        Console.WriteLine("在接收 string 参数的构造函数中");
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

现在，确保你的 `Main()` 方法按如下方式操作一个 `Motorcycle` 对象：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 类类型乐趣无穷 *****\n");

    // 创建一个 Motorcycle 对象。
    Motorcycle c = new Motorcycle(5);
    c.SetDriverName("Tiny");
    c.PopAWheely();
    Console.WriteLine("骑手姓名是 {0}", c.driverName);
    Console.ReadLine();
}
```

据此，思考一下上述 `Main()` 方法的输出结果。

```
***** 类类型乐趣无穷 *****

在主构造函数中
在接收 int 参数的构造函数中
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
骑手姓名是 Tiny
```

如你所见，构造函数逻辑的流程如下：

-   你通过调用需要单个 `int` 参数的构造函数来创建对象。

-   此构造函数将提供的数据转发给主构造函数，并提供调用者未指定的任何额外启动参数。

-   主构造函数将传入的数据分配给对象的字段数据。

-   控制权返回到最初调用的构造函数，并执行其剩余的代码语句。

使用构造函数链式调用的好处在于，这种编程模式适用于任何版本的 C# 语言和 .NET 平台。然而，如果你的目标是 .NET 4.0 及更高版本，你可以使用可选参数作为传统构造函数链式调用的替代方案，从而进一步简化编程任务。

## 重温可选参数

在第 4 章中，你学习了可选参数和命名参数。回顾一下，可选参数允许你为传入的参数定义默认值。如果调用者对这些默认值满意，则无需指定特定值；但他们也可以指定值来为对象提供自定义数据。请考虑以下版本的 `Motorcycle`，它现在通过*单个*构造函数定义提供了多种构造对象的方式：

```csharp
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

有了这一个构造函数，你现在就可以使用零个、一个或两个参数来创建新的 `Motorcycle` 对象。回顾一下，命名参数语法允许你有效地跳过可接受的默认设置（参见第 3 章）。

```csharp
static void MakeSomeBikes()
{
    // driverName = "", driverIntensity = 0
    Motorcycle m1 = new Motorcycle();
    Console.WriteLine("姓名= {0}, 强度= {1}",
        m1.driverName, m1.driverIntensity);

    // driverName = "Tiny", driverIntensity = 0
    Motorcycle m2 = new Motorcycle(name:"Tiny");
    Console.WriteLine("姓名= {0}, 强度= {1}",
        m2.driverName, m2.driverIntensity);

    // driverName = "", driverIntensity = 7
    Motorcycle m3 = new Motorcycle(7);
    Console.WriteLine("姓名= {0}, 强度= {1}",
        m3.driverName, m3.driverIntensity);
}
```

无论如何，至此你已经能够定义一个包含字段数据（即成员变量）以及各种操作（如方法和构造函数）的类。接下来，让我们正式阐述 `static` 关键字的作用。

> **源代码** `SimpleClassExample` 项目包含在第 5 章的子目录中。

## 理解 `static` 关键字

一个 C# 类可以定义任意数量的*静态成员*，这些成员使用 `static` 关键字声明。当你这样做时，所涉及的成员必须直接从类级别调用，而不是通过对象引用变量。为了说明这种区别，请考虑你的老朋友 `System.Console`。如你所见，你不能从对象级别调用 `WriteLine()` 方法，如下所示：

```csharp
// 编译器错误！WriteLine() 不是一个对象级别的方法！
Console c = new Console();
c.WriteLine("我无法被打印...");
```

而应该简单地将类名作为前缀，用于静态的 `WriteLine()` 成员。

```csharp
// 正确！WriteLine() 是一个静态方法。
Console.WriteLine("好多了！谢谢...");
```

简而言之，静态成员是被（类设计者）认为非常常见，以至于在调用成员之前无需创建类实例的项。虽然任何类都可以定义静态成员，但它们通常出现在*工具类*中。根据定义，工具类是不维护任何对象级别状态，并且不使用 `new` 关键字创建的类。相反，工具类将所有功能作为类级别（即静态）成员公开。

例如，如果你使用 Visual Studio 对象浏览器（通过“视图”![Image](img/image01665.jpeg) “对象浏览器”菜单项）查看 `mscorlib.dll` 的 `System` 命名空间，你会发现 `Console`、`Math`、`Environment` 和 `GC` 类（以及其他类）的所有成员都通过静态成员公开其功能。这些只是 .NET 基类库中的少数几个工具类。

再次强调，请注意静态成员不仅存在于工具类中；它们可以成为任何类定义的一部分。只需记住，静态成员将给定的项提升到类级别，而不是对象级别。正如你将在接下来的几节中看到的，`static` 关键字可以应用于以下方面：

-   类的数据

-   类的方法

-   类的属性

-   构造函数

-   整个类定义

-   与 C# 的 `using` 关键字结合使用

让我们逐一查看这些选项，从静态数据的概念开始。

![Image](img/image01664.jpeg) **注意** 本章稍后将在介绍属性时，探讨静态属性的作用。

### 定义静态字段数据

大多数情况下，在设计类时，你会将数据定义为实例级数据，换句话说，即非静态数据。当你定义实例级数据时，每次创建新对象，该对象都会维护自己独立的数据副本。相比之下，当你定义类的*静态*数据时，该内存由该类别下的所有对象共享。

为了理解这种区别，创建一个名为 `StaticDataAndMembers` 的新控制台应用程序项目。然后，在项目中插入一个名为 `SavingsAccount` 的新类。首先定义实例级数据（用于模拟当前余额）和一个自定义构造函数来设置初始余额。

```csharp
// 一个简单的储蓄账户类。
class SavingsAccount
{
  // 实例级数据。
  public double currBalance;

  public SavingsAccount(double balance)
  {
    currBalance = balance;
  }
}
```

当你创建 `SavingsAccount` 对象时，会为每个对象分配 `currBalance` 字段的内存。因此，你可以创建五个不同的 `SavingsAccount` 对象，每个对象都有自己独特的余额。此外，如果你更改一个账户的余额，其他对象不会受到影响。

另一方面，静态数据只分配一次，并由同一类别的所有对象共享。向 `SavingsAccount` 类添加一个名为 `currInterestRate` 的静态数据点，并将其默认值设置为 0.04。

```csharp
// 一个简单的储蓄账户类。
class SavingsAccount
{
   // 实例级数据。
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

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Static Data *****\n");
  SavingsAccount s1 = new SavingsAccount(50);
  SavingsAccount s2 = new SavingsAccount(100);
  SavingsAccount s3 = new SavingsAccount(10000.75);
  Console.ReadLine();
}
```

内存中的数据分配将类似于图 5-3。

![9781484213339_Fig05-03.jpg](img/image01703.jpeg)

图 5-3 静态数据只分配一次，并由类的所有实例共享

这里，假设所有储蓄账户都应具有相同的利率。由于静态数据由同一类别的所有对象共享，如果你以任何方式更改它，所有对象在下次访问该静态数据时都会“看到”新值，因为它们本质上都在查看同一个内存位置。要理解如何更改（或获取）静态数据，你需要考虑静态方法的作用。

### 定义静态方法

让我们更新 `SavingsAccount` 类，定义两个静态方法。第一个静态方法（`GetInterestRate()`）将返回当前利率，而第二个静态方法（`SetInterestRate()`）将允许你更改利率。

```csharp
// 一个简单的储蓄账户类。
class SavingsAccount
{
  // 实例级数据。
  public double currBalance;

  // 一个静态数据点。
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
  Console.WriteLine("***** Fun with Static Data *****\n");
  SavingsAccount s1 = new SavingsAccount(50);
  SavingsAccount s2 = new SavingsAccount(100);

  // 打印当前利率。
  Console.WriteLine("Interest Rate is: {0}", SavingsAccount.GetInterestRate());

  // 创建新对象，这不会“重置”利率。
  SavingsAccount s3 = new SavingsAccount(10000.75);
  Console.WriteLine("Interest Rate is: {0}", SavingsAccount.GetInterestRate());

  Console.ReadLine();
}
```

上述 `Main()` 的输出如下所示：

```
***** Fun with Static Data *****

Interest Rate is: 0.04
Interest Rate is: 0.04
```

如你所见，当你创建 `SavingsAccount` 类的新实例时，静态数据的值不会被重置，因为 CLR 只会将静态数据分配一次到内存中。此后，所有 `SavingsAccount` 类型的对象都操作相同的静态 `currInterestRate` 字段值。

在设计任何 C# 类时，你的设计挑战之一是确定哪些数据应定义为静态成员，哪些不应。虽然没有硬性规定，但请记住，静态数据字段由该类型的所有对象共享。因此，如果你定义一个*所有*对象都应共享的数据点，静态是合适的选择。

考虑一下，如果利率变量*没有*使用 `static` 关键字定义，会发生什么。这意味着每个 `SavingsAccount` 对象都有自己的 `currInterestRate` 字段副本。现在，假设你创建了 100 个 `SavingsAccount` 对象，并且需要更改利率。这将要求你调用 `SetInterestRate()` 方法 100 次！显然，这不是模拟“共享数据”的有用方式。再次强调，当你有一个值应该对该类别的所有对象通用时，静态数据是完美的选择。

![Image](img/image01664.jpeg) **注意** 静态成员在其实现中引用非静态成员是编译器错误。相关地，在静态成员上使用 `this` 关键字也是错误的，因为 `this` 隐含着一个对象！

## 定义静态构造函数

典型的构造函数用于在创建对象时设置其实例级数据的值。然而，如果你尝试在典型的构造函数中为静态数据点赋值，会发生什么？你可能会惊讶地发现，每次创建新对象时，该值都会被重置！

为了说明这一点，假设你已按如下方式更新了 `SavingsAccount` 类的构造函数（另请注意，你不再内联分配 `currInterestRate` 字段）：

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
  Console.WriteLine("***** Fun with Static Data *****\n");

  // 创建一个账户。
  SavingsAccount s1 = new SavingsAccount(50);

  // 打印当前利率。
  Console.WriteLine("Interest Rate is: {0}", SavingsAccount.GetInterestRate());

  // 尝试通过属性更改利率。
  SavingsAccount.SetInterestRate(0.08);

  // 创建第二个账户。
  SavingsAccount s2 = new SavingsAccount(100);

  // 应该打印 0.08...对吧？？
  Console.WriteLine("Interest Rate is: {0}", SavingsAccount.GetInterestRate());
  Console.ReadLine();
}
```

如果你执行了之前的 `Main()` 方法，你会看到每次创建新的 `SavingsAccount` 对象时，`currInterestRate` 变量都会被重置，并且始终设置为 `0.04`。显然，在普通的实例级构造函数中设置静态数据的值违背了其初衷。每次创建新对象时，类级别的数据都会被重置！设置静态字段的一种方法是使用成员初始化语法，就像你最初做的那样。

```csharp
class SavingsAccount
{
    public double currBalance;

    // 一个静态数据点。
    public static double currInterestRate = 0.04;
    ...
}
```

这种方法可以确保静态字段只被赋值一次，无论你创建了多少个对象。然而，如果你的静态数据的值需要在运行时获取呢？例如，在一个典型的银行应用程序中，利率变量的值会从数据库或外部文件中读取。执行此类任务通常需要一个方法作用域（如构造函数）来执行代码语句。

因此，C# 允许你定义一个静态构造函数，它可以让你安全地设置静态数据的值。请考虑对类进行如下更新：

```csharp
class SavingsAccount
{
    public double currBalance;
    public static double currInterestRate;

    public SavingsAccount(double balance)
    {
        currBalance = balance;
    }

    // 一个静态构造函数！
    static SavingsAccount()
    {
        Console.WriteLine("In static ctor!");
        currInterestRate = 0.04;
    }
    ...
}
```

简单来说，静态构造函数是一种特殊的构造函数，当静态数据的值在编译时未知时（例如，你需要从外部文件读取值、从数据库读取值、生成随机数等），它是初始化静态数据值的理想场所。如果你重新运行之前的 `Main()` 方法，你会发现输出符合预期。请注意，“In static ctor!” 这条消息只打印了一次，因为 CLR 在首次使用之前会调用所有静态构造函数（并且对于该应用程序实例，不会再调用它们）。

```
***** Fun with Static Data *****

In static ctor!
Interest Rate is: 0.04
Interest Rate is: 0.08
```

以下是关于静态构造函数的一些要点：

*   一个给定的类只能定义一个静态构造函数。换句话说，静态构造函数不能被重载。

*   静态构造函数不接受访问修饰符，也不能接受任何参数。

*   无论创建了多少个该类型的对象，静态构造函数都只执行一次。

*   运行时在创建类的实例或调用者首次访问第一个静态成员之前调用静态构造函数。
*   静态构造函数在任何实例级构造函数之前执行。

经过此修改，当你创建新的`SavingsAccount`对象时，静态数据的值得以保留，因为无论创建了多少个对象，静态成员只在静态构造函数中被设置一次。

![Image](img/image01664.jpeg) **源代码** `StaticDataAndMembers` 项目包含在`Chapter 5`子目录中。

## 定义静态类

也可以直接在类级别应用`static`关键字。当一个类被定义为静态时，它不能使用`new`关键字创建，并且只能包含标记为`static`关键字的成员或数据字段。如果不是这种情况，你会收到编译器错误。

![Image](img/image01664.jpeg) **注意** 回想一下，只公开静态功能的类（或结构）通常被称为工具类。在设计工具类时，最好将`static`关键字应用于类定义。

乍一看，这似乎是一个相当奇怪的功能，因为一个无法创建的类看起来并没有多大用处。然而，如果你创建一个只包含静态成员和/或常量数据的类，那么这个类一开始就没有必要被分配内存！为了说明这一点，创建一个名为`SimpleUtilityClass`的新控制台应用程序项目。接下来，定义以下类：

```csharp
// 静态类只能包含静态成员！
static class TimeUtilClass
{
    public static void PrintTime()
    { Console.WriteLine(DateTime.Now.ToShortTimeString()); }

    public static void PrintDate()
    { Console.WriteLine(DateTime.Today.ToShortDateString()); }
}
```

鉴于这个类是用`static`关键字定义的，你不能使用`new`关键字创建`TimeUtilClass`的实例。相反，所有功能都从类级别公开。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Static Classes *****\n");

    // 这完全没问题。
    TimeUtilClass.PrintDate();
    TimeUtilClass.PrintTime();

    // 编译器错误！无法创建静态类的实例！
    TimeUtilClass u = new TimeUtilClass();

    Console.ReadLine();
}
```

## 通过 C#的`using`关键字导入静态成员

最新版本的 C#编译器支持使用`using`关键字的新方式。现在可以定义一个 C# `using`指令，它将所有静态成员导入到声明代码文件中。为了说明这一点，请考虑当前定义工具类的 C#文件。因为你正在调用`Console`类的`WriteLine()`方法以及`DateTime`类的`Now`属性，所以你必须有一个`System`命名空间的`using`语句。由于这些类的成员都是静态的，你可以使用以下静态 using 指令来修改你的代码文件：

```csharp
// 导入 Console 和 DateTime 的静态成员。
using static System.Console;
using static System.DateTime;
```

有了这些“静态导入”，你代码文件的其余部分就可以直接使用`Console`和`DateTime`类的静态成员，而无需前缀定义类（只要你已经导入了`System`命名空间，这仍然是完全可以的）。例如，你可以像这样更新你的工具类：

```csharp
static class TimeUtilClass
{
    public static void PrintTime()
    { WriteLine(Now.ToShortTimeString()); }

    public static void PrintDate()
    { WriteLine(Today.ToShortDateString()); }
}
```

你可能会认为这个版本的类更简洁一些，因为代码量稍微少了一点。一个更实际的代码简化示例可能涉及一个大量使用`System.Math`类（或其他工具类）的 C#类。由于这个类只有静态成员，为此类型添加一个静态`using`语句，然后在代码文件中直接调用`Math`类的成员可能会更容易一些。

但是，请注意，过度使用静态导入语句可能会导致潜在的混淆。首先，如果多个类都定义了`WriteLine()`方法怎么办？编译器会感到困惑，阅读你代码的其他人也会如此。其次，除非开发人员熟悉.NET 代码库，否则他或她可能不知道`WriteLine()`是`Console`类的成员。除非有人注意到 C#代码文件顶部的一组静态导入，否则他们可能非常不确定这个方法实际上是在哪里定义的。出于这些原因，我将在本文中限制使用静态`using`语句。

无论如何，在这一点上，你应该能够轻松地定义包含构造函数、字段以及各种静态（和非静态）成员的简单类类型。既然你已经掌握了类构造的基础知识，就可以正式研究面向对象编程的三大支柱了。

![Image](img/image01664.jpeg) **源代码** `SimpleUtilityClass` 项目位于 `第 5 章` 子目录中。

## 定义面向对象编程的三大支柱

所有面向对象语言（C#、Java、C++、Visual Basic 等）都必须遵循三个核心原则，通常被称为面向对象编程（OOP）的支柱。

-   **封装：** 该语言如何隐藏对象的内部实现细节并维护数据完整性？
-   **继承：** 该语言如何促进代码复用？
-   **多态：** 该语言如何让你以相似的方式处理相关对象？

在深入探讨每个支柱的语法细节之前，理解每个支柱的基本作用至关重要。以下是每个支柱的概述，将在本章剩余部分和下一章中详细探讨。

### 封装的作用

OOP 的第一个支柱称为封装。这一特性归结为语言向对象使用者隐藏不必要实现细节的能力。例如，假设你正在使用一个名为 `DatabaseReader` 的类，它有两个主要方法：`Open()` 和 `Close()`。

```csharp
// 假设这个类封装了打开和关闭数据库的细节。
DatabaseReader dbReader = new DatabaseReader();
dbReader.Open(@"C:\AutoLot.mdf");

// 对数据文件执行操作并关闭文件。
dbReader.Close();
```

虚构的 `DatabaseReader` 类封装了定位、加载、操作和关闭数据文件的内部细节。程序员喜欢封装，因为 OOP 的这一支柱使编码任务更简单。无需担心幕后为执行 `DatabaseReader` 类工作而运行的无数行代码。你只需创建一个实例并发送适当的消息（例如，“打开位于我 C 盘上名为 `AutoLot.mdf` 的文件”）。

与封装编程逻辑的概念密切相关的是数据保护的思想。理想情况下，对象的状态数据应使用 `private`（或可能的 `protected`）关键字指定。这样，外部世界必须礼貌地请求才能更改或获取底层值。这是一件好事，因为公开声明的数据点很容易被破坏（理想情况下是意外而非故意！）。稍后你将正式研究封装的这一方面。

### 继承的作用

OOP 的下一个支柱继承，归结为语言允许你基于现有类定义构建新类定义的能力。本质上，继承允许你通过将核心功能继承到派生子类（也称为子类）中来扩展基类（或父类）的行为。图 5-4 显示了一个简单的例子。

你可以将图 5-4 中的图表理解为“一个 `Hexagon` 是一个 `Shape`，而 `Shape` 是一个 `Object`”。当你通过这种继承形式关联类时，你就在类型之间建立了“is-a”关系。“is-a”关系被称为继承。

这里，你可以假设 `Shape` 定义了一些所有后代共有的成员（可能是一个表示绘制形状颜色的值，以及其他表示高度和宽度的值）。鉴于 `Hexagon` 类扩展了 `Shape`，它继承了 `Shape` 和 `Object` 定义的核心功能，并定义了其自身的额外六边形相关细节（无论这些细节是什么）。

![Image](img/image01664.jpeg) **注意** 在 .NET 平台下，`System.Object` 始终是任何类层次结构中最顶层的父类，它为所有类型定义了一些通用功能（在第 6 章中详细描述）。

![9781484213339_Fig05-04.jpg](img/image01704.jpeg)

图 5-4. “is-a”关系

在 OOP 世界中还有另一种代码复用形式：包含/委托模型，也称为“has-a”关系或聚合。这种复用形式不用于建立父子关系。相反，“has-a”关系允许一个类定义另一个类的成员变量，并间接地向对象使用者暴露其功能（如果需要）。

例如，假设你再次模拟一辆汽车。你可能想表达汽车“has-a”收音机的概念。尝试从 `Radio` 派生 `Car` 类，或者反过来（`Car` “is-a” `Radio`？我认为不是！）是不合逻辑的。相反，你有两个独立的类协同工作，其中 `Car` 类创建并暴露 `Radio` 的功能。

```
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
    // 将调用委托给内部对象。
    myRadio.Power(onOff);
  }
}
```

请注意，对象使用者完全不知道 `Car` 类正在使用内部的 `Radio` 对象。

```
static void Main(string[] args)
{
  // 调用在内部转发给 Radio。
  Car viper = new Car();
  viper.TurnOnRadio(false);
}
```

### 多态的作用

OOP 的最后一个支柱是`多态`。这一特性体现了语言以相似方式处理相关对象的能力。具体来说，面向对象语言的这一原则允许基类定义一组所有后代都可用的成员（正式称为`多态接口`）。类的多态接口是使用任意数量的`虚拟`或`抽象`成员构建的（详见第 6 章）。

简而言之，`虚拟成员`是基类中定义了一个默认实现的成员，该实现可以被派生类更改（或更正式地说，`重写`）。相比之下，`抽象方法`是基类中不提供默认实现但提供签名的成员。当一个类从定义了抽象方法的基类派生时，它*必须*被派生类型重写。无论哪种情况，当派生类型重写基类定义的成员时，它们实质上是在重新定义如何响应相同的请求。

为了预览多态，让我们为图 5-5 中显示的形状层次结构提供一些细节。假设 `Shape` 类定义了一个名为 `Draw()` 的虚拟方法，该方法不带参数。鉴于每个形状都需要以独特的方式渲染自身，诸如 `Hexagon` 和 `Circle` 之类的子类可以自由地按照自己的喜好重写此方法（参见图 5-5）。

![9781484213339_Fig05-05.jpg](img/image01705.jpeg)

图 5-5. 经典多态

设计好多态接口后，你就可以开始在代码中做出各种假设。例如，鉴于 `Hexagon` 和 `Circle` 派生自一个共同的父类（`Shape`），一个 `Shape` 类型的数组可以包含任何派生自该基类的对象。此外，鉴于 `Shape` 为所有派生类型定义了一个多态接口（本例中的 `Draw()` 方法），你可以假设数组中的每个成员都具有此功能。

考虑以下 `Main()` 方法，它指示一个 `Shape` 派生类型的数组使用 `Draw()` 方法渲染自身：

```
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
      // 使用多态接口！
      s.Draw();
    }
    Console.ReadLine();
  }
}
```