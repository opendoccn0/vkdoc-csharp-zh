# 七、使用包装器添加功能

继承的另一种选择是合成。这在编程中很常见，通常会给你带来更好的回报。本章使用一些包装器向您展示了关于这个主题的一个有用的案例研究。

你想到的第一个问题可能是:什么是包装器？包装就像包裹着一个物体的顶层。在编程中，你经常使用一个包装器来动态添加一些功能 。这是一种强大的技术，因为您可以根据自己的需要添加或丢弃包装器，并且不会妨碍原始对象的功能。

考虑一个例子:你需要处理一段代码并添加一些新特性。先前有人对此进行了编码，您不能更改现有的代码。当您需要增强一个特性来吸引新客户，但是您不能改变软件的现有工作流时，这种情况在软件行业中很常见，因为您仍然必须支持现有的客户。在这种情况下，由于您不是编写软件第一个版本的团队的一员，您从一开始就没有独占控制权。包装器在这种情况下很有用。如前所述，在这种情况下，您可以在现有功能的基础上添加新功能来支持新客户。事实上，使用不同类型的包装器，您也可以添加不同类型的客户。接下来的例子会让你更清楚这个概念。

## 问题陈述

考虑一群人，他们每个人都想购买房产并拥有自己的家。每个人的预算和心态都不一样。所以，这群人去拜访一家房屋建筑商，以获得成本估算。为简单起见，我们假设他们有以下选择:

*   他们可以用最少的设施建造一个基本的家，也可以用更多的设施建造一个高级的家。为了便于说明，让我们将这些住宅分别称为`BasicHome`和`AdvancedHome`。

*   房屋建筑商给他们提供了选择:顾客可以选择一个操场，或者一个游泳池，或者两者都选。让我们称这些为奢侈品。这些奢侈品都增加了购买者的额外成本。

基于预算限制，客户可以选择各种选项，最终价格会有所不同。最重要的是，今天选择`BasicHome`的顾客可以通过增加一个操场或一个游泳池(或两者都有)来升级他的房子。你能为这个场景写一个程序吗？

## 使用子类化

如果您尝试使用继承来提供解决方案，您将会发现与之相关的问题。假设您从以下结构开始:

```cs
class Home
{
    // Some code
}
class PlayGround : Home
{
    // Some code
}
class SwimmingPool : PlayGround
{
    // Some code
}
```

这不是一个推荐的方法，因为要得到一个游泳池，你首先必须得到一个操场，这可能是客户不想要的。由于类似的逻辑，下面的结构也不是一个好的选择:

```cs
class Home
{
    // Some code
}
Class SwimmingPool : Home
{
    // Some code
}
class PlayGround : SwimmingPool
{
    // Some code
}
```

这是因为在这种情况下，要得到一个操场，你首先必须得到一个游泳池，而顾客可能不想要。所以，实现多级继承，在这种情况下，并不是一个好主意！

现在，让我们假设你从一个层次继承开始，其中`SwimmingPool`和`PlayGround`都继承自`Home`类，如图 7-1 所示。

![img/513659_1_En_7_Fig1_HTML.jpg](img/513659_1_En_7_Fig1_HTML.jpg)

图 7-1 等级继承

现在你会有一个有游泳池和操场的家。因此，你最终会得到如图 7-2 所示的设计。

![img/513659_1_En_7_Fig2_HTML.jpg](img/513659_1_En_7_Fig2_HTML.jpg)

图 7-2 一个类需要从多个基类继承。它导致了 C# 中的菱形问题

但是你知道在 C# 中不能有多个基类。 所以，任何像下面这样的构造也会引发编译错误:

```cs
class Home: SwimmingPool, PlayGround // Error
{

}
```

您可以看到，在这种情况下，使用简单的子类化并不是一个好主意。有哪些选择？让我们继续调查。

你可以继续进行奢侈品的界面。例如，您可以选择以下界面:

```cs
interface ILuxury
{
    void AddPlayGround();
    void AddSwimmingPool();
}
```

现在你需要一个可以实现这个接口的类。例如，下面是一个`Home`类，它扩展了`BasicHome`类并实现了`ILuxury`接口:

```cs
class Home : BasicHome, ILuxury
{
    public void AddPlayGround()
    {
        // Some code
    }

    public void AddSwimmingPool()
    {
        // Some code
    }
}
```

但是，顾客可能会选择拥有其中一种奢侈品的房子，而不是两者都拥有。在这种情况下，如果不需要某个方法，您应该编写:

```cs
throw new NotImplementedException();
```

与此相关的问题将在第四章的 LSP 中讨论。为了避免这种情况，您可以遵循 ISP 并隔离`ILuxury`接口。是的，这次能成功！既然你在第二章看到了一个类似的解决方案(当我将不同的能力放入一个单独的层次中时)，我就不在这里重复了。

接下来，我们寻找另一种方法。本章就是为此而作的。

## 使用对象合成

让我们看看包装器如何帮助您。使用包装器，你用另一个对象包围一个对象。封闭对象通常被称为装饰器，并且符合它所装饰的组件的接口。它将请求转发给原始组件，并可以在这些请求之前或之后执行附加操作。你可以用这个概念添加无限数量的责任。以下数字有助于您理解这一点。

图 7-3 显示家(初级或高级)被一个操场包围。

![img/513659_1_En_7_Fig3_HTML.jpg](img/513659_1_En_7_Fig3_HTML.jpg)

图 7-3 这个家被一个操场包围着

图 7-4 显示住宅被一个游泳池包围。

![img/513659_1_En_7_Fig4_HTML.jpg](img/513659_1_En_7_Fig4_HTML.jpg)

图 7-4 这个家被一个游泳池包围着

图 7-5 显示该住宅被一个操场和一个游泳池包围。在这里，你首先用一个操场把房子围起来，然后用一个游泳池把房子围起来。

![img/513659_1_En_7_Fig5_HTML.jpg](img/513659_1_En_7_Fig5_HTML.jpg)

图 7-5 这所房子周围有一个操场和一个游泳池

图 7-6 显示该住宅再次被一个游泳池和一个操场包围。但这次你改变了顺序；你首先在房子周围建一个游泳池，然后在周围建一个操场。

![img/513659_1_En_7_Fig6_HTML.jpg](img/513659_1_En_7_Fig6_HTML.jpg)

图 7-6 这个家被一个游泳池包围着。随后，你用一个操场包围这个建筑

> **Note**
> 遵循同样的技术，你可以增加两个操场或游泳池。

让我们试着按照我们的要求来实现这个概念。

在接下来的演示中，涉及到六个玩家:`Home`, `BasicHome`, `AdvancedHome`, `Luxury`, `PlayGround`, `SwimmingPool`。`Home`定义如下:

```cs
abstract class Home
{
    public double basePrice = 100000;
    public double AdditionalCost { get; set; }
    public abstract void BuildHome();
    public virtual double GetPrice()
    {
        return basePrice + AdditionalCost;
    }
}
```

以下是一些要点:

*   你可以看到，`Home`的具体实现者必须实现`BuildHome()`和`GetPrice()`方法。在这个例子中，`BasicHome`和`AdvancedHome`继承自`Home`。

*   我假设房屋的基本价格是 10 万美元。使用`AdditionalPrice`属性，可以设置一些额外的价格。我使用这个属性来设置高级住宅的附加成本。目前，对于一个基本家庭来说，这一成本是 0，而对于一个高级家庭来说，这一成本是 25，000 美元。

*   我认为一旦房子建好了，就不需要立即修改。人们可以在以后添加奢侈品。

*   一旦房子建好，你可以为现有的房子选择一个操场或一个游泳池，或者两者都要。因此，`PlayGround`和`SwimmingPool`类出现在这个例子中。

*   尽管并不严格要求，但为了共享公共代码，`PlayGround`类和`SwimmingPool`类都继承了抽象类`Luxury`，其结构如下:

```cs
abstract class Luxury : Home
{
    protected Home home;
    public double LuxuryCost { get; set; }
    public Luxury(Home home)
    {
        this.home = home;
    }
    public override void BuildHome()
    {
        home.BuildHome();
    }
}
```

*   像`AdditionalPrice`属性一样，可以使用`LuxuryCost`属性设置/更新奢侈品成本。

*   注意`Luxury`持有一个`Home`的引用。因此，具体的装饰器(本例中的`PlayGround`或`SwimmingPool`)正在装饰`Home`的一个实例。

*   现在让我们来看看一个混凝土装饰工的结构，比如说，`PlayGround`，如下所示:

```cs
class PlayGround : Luxury
{
    public PlayGround(Home home) : base(home)
    {
        this.LuxuryCost = 20000;
    }
    public override void BuildHome()
    {
        base.BuildHome();
        AddPlayGround();
    }

    private void AddPlayGround()
    {
        Console.WriteLine($"For a playground,you pay extra ${this.LuxuryCost}.");
        Console.WriteLine($"Now the total cost is: ${GetPrice()}.");
    }
    public override double GetPrice()
    {
        return home.GetPrice() + LuxuryCost;
    }
}
```

*   你可以看到，通过使用`AddPlayGround()`方法，你可以添加一个操场。当你增加这项设施时，你必须额外支付 20，000 美元。我在构造函数中初始化这个值。最重要的是，注意在添加操场之前，它从基类`Luxury`中调用`BuildHome()`。该方法又从`Home`的具体实现中调用`BuildHome()`。

*   `SwimmingPool`类的工作方式类似，但是你必须为此付出更多。(是的，我假设在这种情况下，一个游泳池比一个游乐场更贵)。

### 类图

图 7-7 显示了类图中最重要的部分。

![img/513659_1_En_7_Fig7_HTML.jpg](img/513659_1_En_7_Fig7_HTML.jpg)

图 7-7

类图显示了除客户端类之外的参与者

### 示范

这是给你的完整演示。在客户端代码中，您可以看到许多不同的场景来展示此应用的有效性。

```cs
using System;

namespace UsingWrappers
{
    abstract class Home
    {
        public double basePrice = 100000;
        public double AdditionalCost { get; set; }
        public abstract void BuildHome();
        public virtual double GetPrice()
        {
            return basePrice + AdditionalCost;
        }
    }
    class BasicHome : Home
    {
        public BasicHome()
        {
            AdditionalCost = 0;
        }
        public override void BuildHome()
        {
            Console.WriteLine("A home with basic facilities is made.");
            Console.WriteLine($"It costs ${GetPrice()}.");
        }
    }

    class AdvancedHome : Home
    {
        public AdvancedHome()
        {
            AdditionalCost = 25000;
        }
        public override void BuildHome()
        {
            Console.WriteLine("A home with advanced facilities is made.");
            Console.WriteLine($"It costs ${GetPrice()}.");
        }
    }
    abstract class Luxury : Home
    {
        protected Home home;
        public double LuxuryCost { get; set; }
        public Luxury(Home home)
        {
            this.home = home;
        }
        public override void BuildHome()
        {
            home.BuildHome();
        }
    }
    class PlayGround : Luxury
    {
        public PlayGround(Home home) : base(home)
        {
            this.LuxuryCost = 20000;
        }
        public override void BuildHome()
        {
            base.BuildHome();
            AddPlayGround();
        }

        private void AddPlayGround()
        {
            Console.WriteLine($"For a playground, you pay an extra ${this.LuxuryCost}.");
            Console.WriteLine($"Now the total cost is ${GetPrice()}.");
        }
        public override double GetPrice()
        {
            return home.GetPrice() + LuxuryCost;
        }
    }

    class SwimmingPool : Luxury
    {
        public SwimmingPool(Home home) : base(home)
        {
            this.LuxuryCost = 55000;
        }
        public override void BuildHome()
        {
            base.BuildHome();
            AddSwimmingPool();
        }

        private void AddSwimmingPool()
        {
            Console.WriteLine($"For a swimming pool, you pay an extra ${this.LuxuryCost}.");
            Console.WriteLine($"Now the total cost is ${GetPrice()}.");
        }
        public override double GetPrice()
        {
            return home.GetPrice() + LuxuryCost;
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***Using wrappers.***");
            Console.WriteLine("Scenario-1: A basic home with basic facilities.");
            Home home = new BasicHome();
            home.BuildHome();

            Console.WriteLine("\nScenario-2: A basic home with an additional playground.");
            Luxury homeWithOnePlayGround = new PlayGround(home);
            homeWithOnePlayGround.BuildHome();

            Console.WriteLine("\nScenario-3: A basic home with two additional playgrounds.");
            Luxury homeWithDoublePlayGrounds = new PlayGround(homeWithOnePlayGround);
            homeWithDoublePlayGrounds.BuildHome();

            Console.WriteLine("\nScenario-4: A basic home with one additional playground and swimming pool.");
            Luxury homeWithOnePlayGroundAndOneSwimmingPool = new SwimmingPool(homeWithOnePlayGround);
            homeWithOnePlayGroundAndOneSwimmingPool.BuildHome();

            Console.WriteLine("\nScenario-5: Adding a swimming pool and then a playground to a basic home.");
            Luxury homeWithOneSimmingPool = new SwimmingPool(home);
            Luxury homeWithSwimmingPoolAndPlayground = new PlayGround(homeWithOneSimmingPool);
            homeWithSwimmingPoolAndPlayground.BuildHome();

            Console.WriteLine("\nScenario-6: An advanced home with some more facilities.");
            home = new AdvancedHome();
            home.BuildHome();

            Console.WriteLine("\nScenario-7: An advanced home with an additional playground.");
            homeWithOnePlayGround = new PlayGround(home);
            homeWithOnePlayGround.BuildHome();

            Console.ReadKey();
        }
    }
}
```

### 输出

以下是输出:

```cs
***Using wrappers.***
Scenario-1: A basic home with basic facilities.
A home with basic facilities is made.
It costs $100000.

Scenario-2: A basic home with an additional playground.
A home with basic facilities is made.
It costs $100000.
For a playground, you pay an extra $20000.
Now the total cost is $120000.

Scenario-3: A basic home with two additional playgrounds.
A home with basic facilities is made.
It costs $100000.
For a playground, you pay an extra $20000.
Now the total cost is $120000.
For a playground, you pay an extra $20000.
Now the total cost is $140000.

Scenario-4: A basic home with one additional playground and swimming pool.
A home with basic facilities is made.
It costs $100000.
For a playground, you pay an extra $20000.
Now the total cost is $120000.
For a swimming pool, you pay an extra $55000.
Now the total cost is $175000.

Scenario-5: Adding a swimming pool and then a playground to the basic home.
A home with basic facilities is made.
It costs $100000.
For a swimming pool, you pay an extra $55000.
Now the total cost is $155000.
For a playground, you pay an extra $20000.
Now the total cost is $175000.

Scenario-6: An advanced home with some more facilities.
A home with advanced facilities is made.
It costs $125000.

Scenario-7: An advanced home with an additional playground.
A home with advanced facilities is made.
It costs $125000.
For a playground, you pay an extra $20000.
Now the total cost is $145000.
```

### 分析

注意，这个实现遵循 OCP 原理。因此，当您创建一个不同类型的 home 时，您不需要打开现有的代码，而是可以创建一个继承自抽象类`Home`的新类。

我想让你注意到我在这个例子中稍微违反了 SRP。这是因为我想给你看的是统一加了奢侈品后的最终价格。实际上，当我添加一个包装器时，我不需要计算总成本；相反，它足以显示增加的价格。但是我假设客户会希望看到总的估计价格。这就是为什么，每增加一件奢侈品，我都会显示总费用。另外，价格取决于你选择的房屋类型。因此，将`GetPrice()`方法和`BuildHome()`方法放在`Home`类中是有意义的。

当您使用只做一项工作的包装器时，这个示例模式会更有效。因此，当您遵循 SRP 时，您可以使用这种包装器轻松地添加或删除行为。

我即将完成这一章。但是首先，我想告诉您，当您在.NET 框架和 Java，你会发现很多类似的实现。例如，`BufferedStream`类继承自抽象基类`Stream`。我从 Visual Studio IDE 中截取了一个快照来展示这个类的构造函数(见图 7-8 )。

![img/513659_1_En_7_Fig8_HTML.jpg](img/513659_1_En_7_Fig8_HTML.jpg)

图 7-8

Visual Studio IDE 中 BufferedStream 类的部分快照

您可以看到，`BufferedStream`类构造函数可以接受一个`Stream`类对象作为参数。注意，`Luxury`构造函数也接受它的基类对象(`Home`)作为参数。因此，您得到了一个线索，即`BufferedStream`类遵循包装器模式。

但是现在请注意来自 Visual Studio IDE 的`FileStream`类的部分快照(见图 7-9 )。

![img/513659_1_En_7_Fig9_HTML.jpg](img/513659_1_En_7_Fig9_HTML.jpg)

图 7-9

Visual Studio IDE 中 FileStream 类的部分快照

可以看到没有一个`FileStream`类的构造函数可以接受一个`Stream`类对象作为参数。因此，这个类没有遵循包装器/装饰器模式。

## 摘要

本章展示的模式被称为包装器或装饰器模式。本章向您展示了子类化技术的一种替代方法。你已经看到了多级继承和多重继承都不能解决我们在本章开始时提到的问题的原因。稍后，您看到了使用对象组合的实现。您使用了不同类型的包装器在这个应用中动态添加行为。回想一下，简单继承只促进编译时绑定，而不是动态绑定。

简而言之，以下是您在本章中学到的要点:

*   您可以在不修改现有继承层次结构的情况下添加状态和/或行为。

*   在演示 1 中，您定义了一个新的层次结构，它本身扩展了原始/现有层次结构的根。

*   要使用装饰器，首先要实例化一个 home，然后将它包装在装饰器中。

*   这个示例模式有一个名称。我们称之为装饰模式。它展示了一个例子，说明对象组合何时比普通继承执行得更好。

您还看到了.NET 中的一些内置示例。在那里，您了解到`BufferedStream`类遵循类似的模式，但是`FileStream`类不遵循。