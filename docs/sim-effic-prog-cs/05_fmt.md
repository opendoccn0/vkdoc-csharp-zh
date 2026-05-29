# 五、使用 DRY 原则

不要重复你自己(DRY)原则是另一个重要的原则，当一个专业的程序员为一个应用写一段代码时，他必须遵循这个原则。你在第四章学到的单一责任原则(SRP)和开/闭原则(OCP)原则都与 DRY 原则有关。我们从安迪·亨特和迪夫·托马斯的名著《务实的程序员》中了解到这个原则。在这本书里，干原理是这样陈述的:

> **每一条知识都必须在一个系统内有一个单一的、明确的、权威的表述。**

第一次看这个的时候可能会觉得很复杂。本章的目的是通过一个案例研究来帮助你理解这个原则。

## DRY 的原因

代码重复会导致应用失败。程序员经常称这种情况为软件中的罪恶。现在的问题是——为什么我们会看到重复的代码？有多种原因。让我们用例子来看看其中的一些:

*   程序员无法抗拒简单的复制/粘贴，这对他来说似乎是成功的捷径。

*   项目的最后期限快到了。开发人员假设此时一定数量的副本是可以的。他计划在下一个版本中删除这些重复的内容，但是后来他忘记了。

*   代码注释中也会出现重复。考虑一个例子:一个开发人员非常了解代码。他不需要文档来理解代码的逻辑。一个新的需求迫使他更新部分代码。因此，他复制并粘贴了一段带有现有注释的现有代码，并开始处理该代码段。一旦更新完成，由于各种原因，他忘记更新相关评论。

*   测试人员可能需要传递相同的输入来验证测试套件中的各种方法。

*   有时重复是难以避免的。项目标准可能要求开发人员在代码中放置重复的信息。再举一个例子:假设您的软件面向使用不同编程语言和/或开发环境的多个平台。在这种情况下，您可能需要复制共享信息(例如方法)。

*   除此之外，编程语言可以有一个自身复制一些信息的结构。

等等。

在计算机科学中，遵循许多原则来避免代码重复。例如，数据库规范化技术试图消除重复数据。在第二章中，你看到了你可以把一个公共方法放在一个抽象基类中，以避免在派生类中复制该方法。

我必须说找到重复的代码并不总是容易的。例如，考虑下面的代码段(代码段 1)，它有两个方法。

```cs
Code Segment 1

public void DisplayCost()
{
 Console.WriteLine("Game name: SuperGame");
 Console.WriteLine("Version:1.0");
 Console.WriteLine("Actual cost is:$1000");
}

public void DisplayCostAfterDiscount()
{
 Console.WriteLine("Game name: SuperGame");
 Console.WriteLine("Version:1.0");
 Console.WriteLine("The discounted price for festive season is:$800");
}
```

您可以很容易地看到，开始的两行是两种方法共有的。但是，如果重复项与其他代码或注释混杂在一起，那么检测重复项就不那么简单了。例如，考虑代码段 2。

```cs
Code Segment 2

public void DisplayCost()
{
 Console.WriteLine("\AbcCompany SuperGame's price details:");
 Console.WriteLine("Version:1.0 cost is:$1000");
}

public void DisplayCostAfterDiscount()
{
 Console.WriteLine("\AbcCompany offers festive season discount.");
 Console.WriteLine("Discounted price detail:");
 Console.WriteLine("Game: SuperGame. Version: 1.0\. Discounted price:$800");
}
```

仔细观察，您会发现在两个代码段中，公司名称、游戏名称和软件的版本细节都是重复的。虽然在第一个代码段中很容易找到重复的代码，但在第二个代码段中，您需要仔细阅读代码。

这些代码段只包含两个方法。在真实的应用中，有许多方法，并且不是所有的方法都出现在同一个文件中。因此，如果您在文件中散布重复的信息，一个简单的更新就可能导致软件显示不一致的行为。

在一次更新操作中，如果你有 *n* 个副本，你需要 *n* 倍的修改，你不能错过任何一个。这就是为什么你需要小心他们。违反干原理导致你得到湿解。它通常代表“每次都写”、“每件事都写两遍”、“我们喜欢打字”或“浪费每个人的时间”。

像前几章一样，我将从一个开始看起来不错的程序开始。我们将分析这个程序，并通过消除冗余代码来使它变得更好。当你遇到类似的情况时，你可以遵循同样的方法。

## 初始程序

这里有一个简单的例子。该计划的主要假设如下:

*   有个游戏软件叫`SuperGame`。你创建一个类来代表这个游戏。

*   `AboutGame()`方法告诉我们一些关于这个软件的有用信息。例如，它规定使用该软件的最低年龄是 10 岁。它还显示了游戏的当前版本。

*   `DisplayCost()`显示该软件最新版本的价格。

*   买家可以得到高达 20%的折扣。`DisplayCostAfterDiscount()`显示最新软件的折扣价。

### 演示 1

假设有人编写了下面的程序。它成功编译并运行。让我们看看输出，然后按照分析部分。

```cs
using System;

namespace WithoutDRYDemo
{

class SuperGame
{

public void AboutGame()
{
 Console.WriteLine("Game name: SuperGame");
 Console.WriteLine("Minimum age: 10 years and above.");
 Console.WriteLine("Current version: 1.0.");
 Console.WriteLine("It is a AbcCompany product.");
}

public void DisplayCost()
{
 Console.WriteLine("\AbcCompany SuperGame's price details:");
 Console.WriteLine("Version:1.0 cost is:$1000");
}

public void DisplayCostAfterDiscount()
{
 Console.WriteLine("\n AbcCompany offers a festive season discount.");
 Console.WriteLine("Discounted price detail:");
 Console.WriteLine("Game: SuperGame. Version: 1.0 Discounted price:$800");
 }
}

class Program
{
  static void Main()
   {
    Console.WriteLine("***A demo without DRY principle.***");
    SuperGame superGame = new SuperGame();
    superGame.AboutGame();
    superGame.DisplayCost();
    superGame.DisplayCostAfterDiscount();
    Console.ReadKey();
    }
  }
}
```

### 输出

以下是输出:

```cs
***A demo without DRY principle.***
Game name: SuperGame
Minimum age: 10 years and above.
Current version: 1.0.
It is a AbcCompany product.

AbcCompany SuperGame's price details:
Version:1.0 cost is:$1000

AbcCompany offers a festive season discount.
Discounted price detail:
Game: SuperGame. Version: 1.0 Discounted price:$800
```

### 分析

你能看出这个程序的问题吗？公司名称`AbcCompany`和版本详情你看到多少次？我知道这是一个简单的程序，但是考虑一下我之前提到的例子。这些方法可以出现在不同的模块中，在这种情况下，如果您需要更新公司信息或版本详细信息，您需要在提供更新之前找出所有使用它的地方。这就是干原则的用武之地。

这个程序受到硬编码字符串使用的困扰。这个问题的解决方案很简单。您可以在一个位置包含那些出现在多个地方的字符串。然后你与程序的其他部分共享这个代码段。因此，当您更新共享位置中的字符串时，更改会正确地反映在它出现的每个地方。

所以，基本思想是，如果你在多个位置看到一个公共代码，你把公共部分从剩余部分中分离出来，把它们放在一个位置，从程序的其他部分调用这个公共代码。这样，您就避免了复制/粘贴技术，这种技术在开始时可能看起来很容易，也很吸引人。

一次且只有一次的原则类似于干。你可以把这个原理应用到一个功能行为上，你可以把它看成是干的子集。简单来说，干和一次只干一次的核心思想是一致的。

你能把演示 1 做得更好吗？让我们看看下面的程序。

## 更好的程序

这个程序使用一个构造函数来初始化这些值。您可以在类的实例方法中使用这些值。

### 演示 2

这是演示 1 的改进版本:

```cs
using System;

namespace ImprovedVersion
{
    class SuperGame
    {
        readonly string companyName;
        readonly string gameName;
        readonly double minimumAge;
        readonly string version;
        readonly double actualCost;
        readonly double discountedCost;
        public SuperGame()
        {
            companyName = "AbcCompany";
            gameName = "SuperGame";
            version = "1.0";
            minimumAge = 10;
            actualCost = 1000;
            discountedCost = 800;
        }

        public void AboutGame()
        {
         Console.WriteLine($"Game name: {gameName}");
         Console.WriteLine($"Minimum age: {minimumAge} years and above.");
         Console.WriteLine($"Current version: {version}.");
         Console.WriteLine($"It is a {companyName} product.");
        }

        public void DisplayCost()
        {
         Console.WriteLine($"\n{companyName} SuperGame's price details:");
         Console.WriteLine($"Version:{version} " +
                           $"cost is: {actualCost}");
        }
        public void DisplayCostAfterDiscount()
        {
        Console.WriteLine($"\n{companyName} offers festive season discount.");
        Console.WriteLine("Discounted price detail:");
        Console.WriteLine($"Game: {gameName}. " +
                $"Version: {version}. " +
                $"Discounted price:{discountedCost}");
        }
    }

    class Program
    {
        static void Main()
        {
            Console.WriteLine("***An improved version using DRY principle.***");
            SuperGame superGame = new SuperGame();
            superGame.AboutGame();
            superGame.DisplayCost();
            superGame.DisplayCostAfterDiscount();
            Console.ReadKey();
        }
    }
}
```

### 输出

下面是这个程序的输出:

```cs
***An improved version using DRY principle.***
Game name: SuperGame
Minimum age: 10 years and above.
Current version: 1.0.
It is a AbcCompany product.

AbcCompany SuperGame's price details:
Version:1.0 cost is:1000

AbcCompany offers a festive season discount.
Discounted price detail:
Game: SuperGame. Version: 1.0\. Discounted price:800
```

您可以看到这个程序产生了相同的输出，除了第一行，它显示这是一个改进的版本。

### 分析

尽管如此，这个例子中还是有一些重复。请注意，公司名称显示在`AboutGame()`, `DisplayCost()`和`DisplayCostAfterDiscount()`中。这在这里是可以的，因为我希望客户在任何方法中显示公司名称。

但是你可以改进这个程序。对于不同的游戏(由同一家公司制作)，软件的初始版本和公司名称可能不会改变，但是游戏的名称和价格细节可能会改变。所以，我想在这些方面改进程序逻辑。此外，如果你熟悉前一章(第四章)中的坚实原则，你知道这个程序不遵循`SRP`。

简而言之，出于各种原因，您将来可能需要更新此程序，例如:

*   软件的成本是可以改变的。

*   折扣价可以改。

*   可以更改版本详细信息。

*   游戏的名字可以改。

*   还有，公司名称本身也可以改。

因此，我将`company name`, `game name`, `version`,和`age requirement`移到一个新的类`GameInfo`中。实际价格和折扣价格被移到不同的类别中，`GamePrice`。此外，这次我使用了属性，所以您可以在稍后使用这些属性将更改应用到初始值。

在这个即将到来的程序中，当你实例化一个`GameInfo`实例时，你提供游戏的名称，但是在此之前，你初始化一个`GameInfo`实例和一个`GamePrice`实例。该活动帮助您用存储在`GameInfo`和`GamePrice`中的默认信息实例化一个游戏实例。如前所述，您可以使用这些类的各种属性来更改这些值。

现在，检查一个提议的改进。您可以遵循类似的结构，以最小的努力来合并更改。

### 演示 3

这是演示 2 的改进版本:

```cs
using System;

namespace DRYDemo
{
    class GameInfo
    {
        public string CompanyName { get; set; }
        public string GameName { get; set; }
        public string Version { get; set; }
        public double MinimumAge { get; set; }
        public GameInfo(string gameName)
        {
            CompanyName = "AbcCompany";
            GameName = gameName;
            Version = "1.0";
            MinimumAge = 10.5;
        }
    }

    class GamePrice
    {
        public double Cost { get; set; }
        public double DiscountedCost { get; set; }

        public GamePrice()
        {
            Cost = 1000;
            DiscountedCost = 800;
        }
    }

    class Game
    {
        readonly string companyName;
        readonly string gameName;
        readonly double minimumAge;
        readonly string version;
        readonly double actualCost;
        readonly double discountedCost;
        public Game(
                GameInfo gameInfo,
                GamePrice gamePrice
                )
            {
            companyName = gameInfo.CompanyName;
            gameName = gameInfo.GameName;
            version = gameInfo.Version;
            minimumAge = gameInfo.MinimumAge;
            actualCost = gamePrice.Cost;
            discountedCost = gamePrice.DiscountedCost;
            }
        public void AboutGame()
        {
            Console.WriteLine($"Game name: {gameName}");
            Console.WriteLine($"Minimum age: {minimumAge} years and above.");
            Console.WriteLine($"Current version: {version}.");
            Console.WriteLine($"It is a {companyName} product.");
        }
        public void DisplayCost()
        {
            Console.WriteLine($"\n{companyName} {gameName}'s price details:");
            Console.WriteLine($"Version:{version},cost:${actualCost}");
        }
        public void DisplayCostAfterDiscount()
        {
            Console.WriteLine($"\n{companyName} offers a festive season discount.");
            Console.WriteLine("Discounted price detail:");
            Console.WriteLine($"Game: {gameName},Version: {version},Discounted price:${discountedCost}");
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
        Console.WriteLine("*** Another improved version following the DRY principle. ***");

        // Initial setup
        GameInfo gameInfo = new GameInfo("SuperGame");
        GamePrice gamePrice = new GamePrice();

        // Create the game instance with default setup
        Game game = new Game(gameInfo, gamePrice);

        // Display the default game detail.
        game.AboutGame();
        game.DisplayCost();
        game.DisplayCostAfterDiscount();
        Console.WriteLine("------------");

        Console.WriteLine("Changing the game version and price now.");

        // Changing some of the game info
        gameInfo.Version = "2.0";
        gameInfo.MinimumAge = 9.5;

        // Changing the game cost
        gamePrice.Cost = 1500;
        gamePrice.DiscountedCost = 1200;

       // Updating the game instance
        game = new Game(gameInfo, gamePrice);

       // Display the latest detail
        game.AboutGame();
        game.DisplayCost();
        game.DisplayCostAfterDiscount();

        Console.ReadKey();
        }
    }
}
```

### 输出

下面是新的输出，它反映了各个领域的变化:

```cs
*** Another improved version following the DRY principle. ***
Game name: SuperGame
Minimum age: 10.5 years and above.
Current version: 1.0.
It is a AbcCompany product.

AbcCompany SuperGame's price details:
Version:1.0,cost:$1000

AbcCompany offers a festive season discount.
Discounted price detail:
Game: SuperGame,Version: 1.0,Discounted price:$800
------------
Changing the game version and price now.
Game name: SuperGame
Minimum age: 9.5 years and above.
Current version: 2.0.
It is a AbcCompany product.

AbcCompany SuperGame's price details:
Version:2.0,cost:$1500

AbcCompany offers a festive season discount.
Discounted price detail:
Game: SuperGame,Version: 2.0,Discounted price:$1200
```

这是改进的终点吗？你知道答案。它们没有尽头；你总是可以改进你的代码。让我们从一个普遍的角度来思考。你知道，一家公司不会在只做了一款游戏后就结束了。它可以创建多个游戏，并且可以使用一个通用的格式来显示关于它们的信息。所以，如果明天公司想让你做一个新游戏，比如说，`NewPokemonKid`，你该如何着手？应该复制/粘贴现有代码并开始编辑吗？你知道这个过程根本不推荐。

如果您将`Game`、`GameInfo`和`GamePrice`类移动到一个共享库中并相应地使用它们，您可以使这个程序变得更好。当你这样做的时候，你遵循了 DRY 原则，因为你没有复制/粘贴现有的代码来制作一个新的游戏/新的需求。相反，您可以重用一个运行良好的现有解决方案，通过使用它，您可以间接地节省测试时间。

因此，我创建了一个名为`BasicGameInfo`的类库项目，然后将这些类移动到一个公共文件`CommonLibrary.cs`（我从`class1.cs`中将其重命名）。我创建这些类`public`，这样我就可以从不同的文件中访问它们。

为了您的直接参考，请参见图 5-1 中的解决方案浏览器视图，这里我在`DryDemoUsingDll`项目中使用了一个`BasicGameInfo`项目参考。

![img/513659_1_En_5_Fig1_HTML.jpg](img/513659_1_En_5_Fig1_HTML.jpg)

图 5-1

`DryDemoUsingDll` 正在使用 `BasicGameInfo` 项目引用

在我创建了项目`DryDemoUsingDll`之后，我添加了引用`BasicGameInfo`。图 5-2 显示了当我右键单击项目依赖项，添加引用，并准备按下 OK 按钮时的示例快照。

![img/513659_1_En_5_Fig2_HTML.jpg](img/513659_1_En_5_Fig2_HTML.jpg)

图 5-2

向 C# 项目文件添加 `BasicGameInfo` 引用

现在我可以在新文件的开头添加`using BasicGameInfo;`，这样可以减少输入。比如我可以直接用`Game`代替`BasicGameInfo.Game`。同样的评论也适用于`GameInfo`和`GamePrice`。

### 演示 4

在这个示例演示中，我更改了一些参数，如游戏名称、版本、价格细节等。我把所有的片段都放在这里供你参考。请注意，更新后的客户端代码类似于您在之前的演示中看到的客户端代码。

```cs
// The content of CommonLibrary.cs

using System;

namespace BasicGameInfo
{
    public class Game
    {
        readonly string companyName;
        readonly string gameName;
        readonly double minimumAge;
        readonly string version;
        readonly double actualCost;
        readonly double discountedCost;
        public Game(
                GameInfo gameInfo,
                GamePrice gamePrice
                )
        {
            companyName = gameInfo.CompanyName;
            gameName = gameInfo.GameName;
            version = gameInfo.Version;
            minimumAge = gameInfo.MinimumAge;
            actualCost = gamePrice.Cost;
            discountedCost = gamePrice.DiscountedCost;
        }
        public void AboutGame()
        {
            Console.WriteLine($"Game name: {gameName}");
            Console.WriteLine($"Minimum age: {minimumAge} years and above.");
            Console.WriteLine($"Current version: {version}.");
            Console.WriteLine($"It is a {companyName} product.");
        }
        public void DisplayCost()
        {
            Console.WriteLine($"\n{companyName} {gameName}'s price details:");
            Console.WriteLine($"Version:{version},cost:${actualCost}");
        }
        public void DisplayCostAfterDiscount()
        {
            Console.WriteLine($"\n{companyName} offers a festive season discount.");
            Console.WriteLine("Discounted price detail:");
            Console.WriteLine($"Game: {gameName},Version: {version},Discounted price:${discountedCost}");
        }
    }

    public class GameInfo
    {
        public string CompanyName { get; set; }
        public string GameName { get; set; }
        public string Version { get; set; }
        public double MinimumAge { get; set; }
        public GameInfo(string gameName)
        {
            CompanyName = "AbcCompany";
            GameName = gameName;
            Version = "1.0";
            MinimumAge = 10.5;
        }
    }
    public class GamePrice
    {
        public double Cost { get; set; }
        public double DiscountedCost { get; set; }

        public GamePrice()
        {
            Cost = 1000;
            DiscountedCost = 800;
        }
    }
}

// The content of the new client code

using BasicGameInfo;
using System;

namespace DryDemoUsingDll
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("*** Apply the DRY principle using DLLs. ***");

            // Initial setup
            GameInfo gameInfo = new GameInfo("NewPokemonKid");
            GamePrice gamePrice = new GamePrice();

            // Create the game instance with a
            // default setup
            Game game = new Game(gameInfo,gamePrice);

            // Display the default game detail.
            game.AboutGame();
            game.DisplayCost();
            game.DisplayCostAfterDiscount();

            Console.WriteLine("------------");

            Console.WriteLine("Changing the game version and price now.");

            // Changing some of the game info
            gameInfo.Version = "2.1";
            gameInfo.MinimumAge = 12.5;

            // Changing the game cost
            gamePrice.Cost = 3500;
            gamePrice.DiscountedCost = 2000;

            // Updating the game instance
            game = new Game(gameInfo, gamePrice);

            // Display the latest detail
            game.AboutGame();
            game.DisplayCost();
            game.DisplayCostAfterDiscount();

            Console.ReadKey();
        }
    }
}
```

### 输出

当您运行这个程序时，您会得到以下输出:

```cs
*** Apply the DRY principle using DLLs. ***
Game name: NewPokemonKid
Minimum age: 10.5 years and above.
Current version: 1.0.
It is a AbcCompany product.

AbcCompany NewPokemonKid's price details:
Version:1.0,cost:$1000

AbcCompany offers a festive season discount.
Discounted price detail:
Game: NewPokemonKid,Version: 1.0,Discounted price:$800
------------
Changing the game version and price now.
Game name: NewPokemonKid
Minimum age: 12.5 years and above.
Current version: 2.1.
It is a AbcCompany product.

AbcCompany NewPokemonKid's price details:
Version:2.1,cost:$3500

AbcCompany offers a festive season discount.
Discounted price detail:
Game: NewPokemonKid,Version: 2.1,Discounted price:$2000
```

您可以看到我们得到了想要的输出，但是这次我使用了最少的代码。我通过遵循 DRY 原则和重用现有代码实现了这个结果。

我知道你在想什么。您可以看到`Game`和`GameInfo/GamePrice`之间的紧密耦合。你如何能去除这种耦合？既然你在前一章学了 DIP，那对你来说应该不是问题。我把这个练习留给你。

## 摘要

代码重复会导致软件中的严重问题。程序员经常称这种重复为软件中的罪恶。为什么我们会看到重复的代码？原因多种多样:有些是积极的，有些是难以避免的。通过删除多余的代码，您可以制作出更好的、更易于维护的软件。

这一章向你展示了 DRY 原则的应用。你看到了一个程序的初始版本可以被多次改进以使它变得更好。最后，您将公共代码移动到了共享库中。

这个原则不仅适用于代码，也适用于代码注释或测试用例。例如，您可以创建一个公共输入文件来测试各种方法，而不是在每个方法中重复传递相同的输入。当你考虑使用代码注释时，试着遵循《实用程序员》一书的建议，这本书告诉我们在代码中保留低级知识，使用注释进行高级解释。这完全符合干原则的哲学；否则，对于每次更新，您都需要更改代码和注释。

简而言之，这个原则帮助你写出更干净更好的代码，从而产生更好的软件。