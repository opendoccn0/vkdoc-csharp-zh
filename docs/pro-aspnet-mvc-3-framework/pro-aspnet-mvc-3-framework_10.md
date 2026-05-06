# 排版后的内容

广义上讲，如今的 Web 应用程序开发者主要关注两种自动化测试。第一种是*单元测试*，它用于在脱离应用程序其他部分的情况下，单独指定并验证单个类（或其他小型代码单元）的行为。第二种是*集成测试*，它用于指定并验证多个组件协同工作时的行为，范围可涵盖整个 Web 应用程序。

这两种测试在 Web 应用程序中都极具价值。单元测试创建和运行简单，在处理算法、业务逻辑或其他后端基础设施时，其精确性尤为出色。

集成测试的价值在于，它能够模拟用户与 UI 的交互方式，并且可以覆盖应用程序所使用的整个技术栈，包括 Web 服务器和数据库。

集成测试通常更擅长检测旧功能中出现的新错误；这被称为*回归测试*。

### 理解单元测试

在 .NET 世界中，你需要在 Visual Studio 解决方案中创建一个单独的测试项目，用于存放*测试夹具*。

当你首次添加单元测试时，会创建此项目；或者，如果你使用 Internet 应用程序模板创建 MVC 项目，系统会自动设置好。测试夹具是一个 C# 类，它定义了一组测试方法，每个方法对应一个你想要验证的行为。一个测试项目可以包含多个测试夹具类。

> **注意** 我们将在第 6 章向你展示如何创建测试项目并为其填充单元测试。本章的目标仅仅是介绍单元测试的概念，并让你了解测试夹具的外观及其使用方法。

`代码清单 4-7` 包含一个测试夹具示例，用于测试我们在 `代码清单 4-6` 中定义的 `AdminController.ChangeLoginName` 方法的行为。

### 代码清单 4-7. 测试夹具示例

```
[TestClass]
public class AdminControllerTest {
    [TestMethod]
    public void CanChangeLoginName() {
        // Arrange (设置场景)
        Member bob = new Member() { LoginName = "Bob" };
        FakeMembersRepository repositoryParam = new FakeMembersRepository();
        repositoryParam.Members.Add(bob);
        AdminController target = new AdminController(repositoryParam);
        string oldLoginParam = bob.LoginName;
        string newLoginParam = "Anastasia";

        // Act (执行操作)
        target.ChangeLoginName(oldLoginParam, newLoginParam);

        // Assert (验证结果)
        Assert.AreEqual(newLoginParam, bob.LoginName);
        Assert.IsTrue(repositoryParam.DidSubmitChanges);
    }

    private class FakeMembersRepository : IMembersRepository {
        public List<Member> Members = new List<Member>();
        public bool DidSubmitChanges = false;

        public void AddMember(Member member) {
            throw new NotImplementedException();
        }

        public Member FetchByLoginName(string loginName) {
            return Members.First(m => m.LoginName == loginName);
        }

        public void SubmitChanges() {
            DidSubmitChanges = true;
        }
    }
}
```

测试夹具是 `CanChangeLoginName` 方法。请注意，该方法使用了 `TestMethod` 特性进行修饰，而它所属的类 `AdminControllerTest` 则使用了 `TestClass` 特性进行修饰。Visual Studio 正是通过这种方式来查找测试夹具的。

`CanChangeLoginName` 方法遵循一种称为*安排/执行/断言*（A/A/A）的模式。*安排*指的是设置测试的条件，*执行*指的是执行测试，*断言*指的是验证结果是否符合预期。保持单元测试方法结构的一致性，能让它们更易于阅读——当你的项目包含数百个单元测试时，你会体会到这一点的重要性。

![Image 30](img/index-81_1.png)

`代码清单 4-7` 中的测试夹具使用了 `IMembersRepository` 接口的一个特定于测试的虚假实现，来模拟一个特定条件——在本例中，即存储库中只有一个名为 Bob 的成员。创建虚假存储库和 `Member` 对象是在测试的*安排*部分完成的。



接下来，调用被测试的方法 `AdminController.ChangeLoginName`。这是测试的*执行*部分。最后，我们通过一对 `Assert` 调用来检查结果；这是测试的*断言*部分。我们使用 Visual Studio 的测试菜单运行测试，并在测试执行时获得可视化反馈，如图 4-9 所示。

*图 4-9. 单元测试进度的可视化反馈*

如果测试装置运行时没有抛出任何未处理的异常，并且所有 `Assert` 语句都顺利通过，测试结果窗口将显示绿灯。否则，你会看到红灯以及出错细节。

**注意** 你可以看到我们使用 DI 对单元测试的帮助。我们能够创建仓库的假实现，并将其注入控制器，从而创建一个非常具体的场景。我们是 DI 的忠实粉丝，这也是原因之一。

看起来我们为了测试一个简单的方法付出了很多努力，但要测试更复杂的功能，所需的代码量并不会多太多。如果你发现自己考虑跳过像这样的小测试，请记住，像这样的测试装置有助于发现有时可能隐藏在更复杂测试中的错误。

随着本书的深入，你会看到更复杂且更简洁的测试示例。我们可以改进的一点是，通过使用*模拟工具*来消除特定于测试的假类，例如 `FakeMembersRepository`。我们将在第 6 章展示如何做到这一点。

## 第 4 章 ■ MVC 模式

### 使用测试驱动开发与红-绿-重构工作流

通过测试驱动开发（TDD），你可以利用单元测试来帮助设计代码。如果你习惯于在完成编码后进行测试，这可能是一个奇怪的概念，但这种方法很有道理。其核心概念是一种称为红-绿-重构的开发工作流。它的工作方式如下：

1. 确定需要向应用程序添加新功能或新方法。
2. 编写测试，用于验证新功能在实现后的行为。
3. 运行测试，得到红灯。
4. 编写实现新功能的代码。
5. 再次运行测试并修正代码，直到得到绿灯。
6. 如有需要，重构代码。例如，重新组织语句、重命名变量等。
7. 运行测试，确认你的更改没有改变新增功能的行为。

你添加的每个功能都重复此工作流。

让我们通过一个示例来了解它的工作原理。假设我们想要的行为是能够向物品添加出价，但前提是该出价高于该物品的所有先前出价。首先，我们将向 `Item` 类添加一个存根方法，如清单 4-8 所示。

*清单 4-8. 向 Item 类添加存根方法*

```
using System;
using System.Collections.Generic;

namespace TheMVCPattern.Models {
    public class Item {
        public int ItemID { get; private set; } // 唯一键
        public string Title { get; set; }
        public string Description { get; set; }
        public DateTime AuctionEndDate { get; set; }
        public IList<Bid> Bids { get; private set; }

        public void AddBid(Member memberParam, decimal amountParam) {
            throw new NotImplementedException();
        }
    }
}
```

很明显，以粗体显示的 `AddBid` 方法并未展示所需的行为，但我们不会因此止步。TDD 的关键在于*在*实现功能*之前*测试正确的行为。

我们将针对要实现的三种不同行为方面进行测试：

- 当没有出价时，可以添加任何出价值。
- 当存在现有出价时，可以添加更高的出价值。
- 当存在现有出价时，不能添加更低的出价值。

为此，我们创建了三个测试方法，如清单 4-9 所示。

*清单 4-9. 三个测试装置*

```
[TestMethod()]
public void CanAddBid() {
    // Arrange - 设置场景
    Item target = new Item();
    Member memberParam = new Member();
    Decimal amountParam = 150M;

    // Act - 执行测试
```


```csharp
target.AddBid(memberParam, amountParam);

// Assert - 检查行为
Assert.AreEqual(1, target.Bids.Count());
Assert.AreEqual(amountParam, target.Bids[0].BidAmount);
}

[TestMethod()]
[ExpectedException(typeof(InvalidOperationException))]
public void CannotAddLowerBid() {
    // Arrange
    Item target = new Item();
    Member memberParam = new Member();
    Decimal amountParam = 150M;

    // Act
    target.AddBid(memberParam, amountParam);
    target.AddBid(memberParam, amountParam - 10);
}

[TestMethod()]
public void CanAddHigherBid() {
    // Arrange
    Item target = new Item();
    Member firstMember = new Member();
    Member secondMember = new Member();
    Decimal amountParam = 150M;

    // Act
    target.AddBid(firstMember, amountParam);
    target.AddBid(secondMember, amountParam + 10);

    // Assert
    Assert.AreEqual(2, target.Bids.Count());
    Assert.AreEqual(amountParam + 10, target.Bids[1].BidAmount);
}
```

我们为每个想要验证的行为创建了一个单元测试。这些测试方法遵循“安排/操作/断言”模式，用于创建、测试和验证整体行为的某个方面。`CannotAddLowerBid` 方法的方法体中没有断言部分，因为成功的测试意味着抛出了异常，我们通过在测试方法上应用 `ExpectedException` 属性来断言这一点。

> **注意** 请注意，我们在 `CannotAddLowerBid` 单元测试方法中执行的测试将如何塑造 `AddBid` 方法的实现。我们通过确保抛出一个异常，并且该异常是 `System.InvalidOperationException` 的实例来验证测试结果。在编写代码之前编写单元测试可以帮助你在陷入实现细节之前，思考应该如何表达不同类型的结果。

正如我们所料，当我们运行这些测试时，它们全部失败，如图 4-10 所示。

*图 4-10. 首次运行单元测试*

现在我们可以实现 `AddBid` 方法的第一个版本，如清单 4-10 所示。

*清单 4-10. 实现 AddBid 方法*

```csharp
using System;
using System.Collections.Generic;

namespace TheMVCPattern.Models {
    public class Item {
        public int ItemID { get; private set; } // 唯一键
        public string Title { get; set; }
        public string Description { get; set; }
        public DateTime AuctionEndDate { get; set; }
        public IList<Bid> Bids { get; set; }

        public Item() {
            Bids = new List<Bid>();
        }

        public void AddBid(Member memberParam, decimal amountParam) {
            Bids.Add(new Bid() {
                BidAmount = amountParam,
                DatePlaced = DateTime.Now,
                Member = memberParam
            });
        }
    }
}
```

我们向 `Item` 类添加了 `AddBid` 方法的初始实现。我们还添加了一个简单的构造函数，以便创建 `Item` 的实例，并确保 `Bid` 对象的集合被正确初始化。再次运行单元测试会得到更好的结果，如图 4-11 所示。

*图 4-11. 针对初始实现运行单元测试*

三个单元测试中有两个通过了。失败的那个是 `CannotAddLowerBid`。我们没有添加任何检查来确保出价高于该物品之前的出价。我们需要修改实现，加入这个逻辑，如清单 4-11 所示。

*清单 4-11. 改进 AddBid 方法的实现*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace TheMVCPattern.Models {
    public class Item {
        public int ItemID { get; private set; } // 唯一键
        public string Title { get; set; }
        public string Description { get; set; }
        public DateTime AuctionEndDate { get; set; }
        public IList<Bid> Bids { get; set; }

        public Item() {
            Bids = new List<Bid>();
        }

        public void AddBid(Member memberParam, decimal amountParam) {
            if (Bids.Count() == 0 || amountParam > Bids.Max(e => e.BidAmount)) {
                Bids.Add(new Bid() {
                    BidAmount = amountParam,
                    DatePlaced = DateTime.Now,
                    Member = memberParam
                });
            } else {
                throw new InvalidOperationException("出价金额过低");
            }
        }
    }
}
```



可以看到，我们以这样一种方式表达了错误条件，使其满足我们在开始编码之前编写的单元测试；也就是说，当收到的出价过低时，我们会抛出一个 `InvalidOperationException`。

**注意** 我们使用了语言集成查询（`LINQ`）功能来检查出价是否有效。如果你不熟悉 `LINQ` 或我们使用的 lambda 表达式（`=>` 符号），不必担心。我们将在第 5 章向你介绍对 MVC 开发至关重要的 C# 特性。

每次我们更改 `AddBid` 方法的实现时，都会再次运行单元测试。结果如图 4-12 所示。

![Image 33](img/index-87_1.png)

*图 4-12. 成功的单元测试结果*

成功！我们实现了新功能，使其通过了所有单元测试。最后一步是花点时间，确保我们的测试确实覆盖了我们正在实现的行为或功能的各个方面。如果是这样，我们就完成了。如果不是，我们就添加更多测试并重复这个循环，直到我们确信拥有了一套全面的测试，并且实现能够全部通过它们。

这个循环就是 TDD 的精髓。作为一种开发风格，它有很多值得推荐之处，尤其是因为它能让程序员在开始编码*之前*就思考一个变更或增强应该如何表现。你始终有一个清晰的终点在望，并且有一种方法可以检查你是否达到了目标。而且，如果你有覆盖应用程序其余部分的单元测试，你就可以确信你的添加没有改变其他部分的行为。

**接受单元测试的信仰**

如果你目前没有对代码进行单元测试，你可能会觉得这个过程别扭且具有破坏性——更多的输入、更多的测试、更多的迭代。如果你*确实*进行了单元测试，你已经知道它带来的巨大不同：更少的错误、设计更好的软件，以及在进行更改时更少的意外。

从不测试者转变为测试者可能很艰难。这意味着要养成一个新习惯，并坚持足够长的时间以获得好处。我们最初几次尝试拥抱测试都失败了，因为截止日期意外变动。当时间紧迫时，很难说服自己去做那些感觉像是额外工作的事情是值得的。

我们俩都已成为单元测试的拥护者，并坚信这是一种出色的开发风格。

如果你以前从未尝试过单元测试，或者尝试过但放弃了，那么 ASP.NET MVC 是一个采用单元测试的理想候选。微软团队通过将关键类与底层技术分离，使得单元测试变得异常简单，这意味着你可以创建关键功能的模拟实现，并测试那些否则极难复制的边界情况。我们将在本书中向你展示 MVC 应用程序单元测试的示例。我们鼓励你跟随并亲自尝试单元测试。

### 理解集成测试

对于 Web 应用程序，最常见的集成测试方法是 *UI 自动化*。这个术语指的是模拟或自动化一个 Web 浏览器，通过重现用户会执行的操作（例如点击按钮、点击链接和提交表单）来锻炼应用程序的整个技术栈。

以下是 .NET 开发者最知名的两个开源浏览器自动化选项：

- [Selenium RC](http://seleniumhq.org/)，它由一个 Java“服务器”应用程序组成，可以向 Internet Explorer、Firefox、Safari 或 Opera 发送自动化命令，同时还有针对 .NET、Python、Ruby 等多种语言的客户端，这样你就可以用你选择的语言编写测试脚本。Selenium 功能强大且成熟；它唯一的缺点是你必须运行它的 Java 服务器。
- [WatiN](http://watin.sourceforge.net/)，一个可以向 Internet Explorer 或 Firefox 发送自动化命令的 .NET 库。它的 API 不如 Selenium 强大。



*但它能轻松处理大多数常见场景，并且易于设置（你只需引用一个动态链接库即可）。

集成测试是单元测试的理想补充。单元测试非常适合验证服务器端单个组件的行为，而集成测试则允许你创建以客户端为中心的测试，重现用户的操作。因此，它可以突出显示组件间交互所产生的问题——这也是*集成*测试这一术语的由来。由于 Web 应用程序的集成测试是通过浏览器完成的，你可以测试 JavaScript 行为是否按预期工作，而这在单元测试中是非常困难的。

当然，集成测试也有一些缺点。它需要更多的时间。创建测试和运行测试都需要更长的时间。而且集成测试可能很脆弱。如果你更改了测试中检查的某个组件的 `ID` 属性，测试就会失败。

由于需要额外的时间和精力，集成测试通常只在项目的关键里程碑进行——比如在每周的源代码签入之后，或者当主要功能模块完成时。集成测试与单元测试同样有用，并且它可以发现单元测试无法发现的问题。设置和运行集成测试所需的时间是值得的，我们鼓励你将其添加到开发流程中。

我们不会在本书中深入探讨集成测试。这并非因为我们觉得它没用——它确实有用，这也是我们敦促你将其加入开发流程的原因——而是因为它超出了本书的重点范围。ASP.NET MVC 框架是专门为让单元测试变得简单易行而设计的，我们需要包含单元测试，以便让你全面了解如何构建一个良好的 MVC 应用程序。集成测试是一门独立的艺术，适用于任何 Web 应用程序的集成测试原则同样适用于 MVC。

## 第 4 章 ■ MVC 模式

### 本章小结

在本章中，我们向你介绍了 MVC 架构模式，并将其与你可能见过或听说过的其他模式进行了比较。我们讨论了领域模型的重要性，并创建了一个简单的示例。我们还介绍了依赖注入（DI），它使我们能够解耦组件，从而在应用程序的各部分之间实施严格的分离。

我们演示了一些简单的单元测试，你看到了解耦组件和依赖注入如何使单元测试变得简单易行。在此过程中，我们展示了我们对测试驱动开发（TDD）的热情，并展示了我们如何在编写应用程序代码之前编写单元测试。最后，我们简要介绍了集成测试，并将其与单元测试进行了比较。

## 第 5 章 ■ 基本语言特性

C# 是一种功能丰富的语言，并非所有程序员都熟悉我们将在本书中依赖的所有特性。在本章中，我们将介绍一个优秀的 MVC 程序员需要了解的 C# 语言特性。

我们只对每个特性提供简短的总结。如果你想更深入地了解 C# 或 LINQ，亚当的两本书可能会引起你的兴趣。关于 C# 的完整指南，请参阅 *Introducing Visual C# 2010*；关于 LINQ 的深入介绍，请查阅 *Pro LINQ in C# 2010*（与 Joe Rattz 合著）；这两本书均由 Apress 出版。

如果你是一位经验丰富的 C# 程序员，可以跳过本章的第一部分。但你一定不想错过第二部分，在这一部分中，我们将介绍 Razor——MVC 3 引入的新视图引擎。Razor 的语法与 MVC 先前版本所依赖的默认 ASPX 引擎不同，该引擎仍在 ASP.NET Web Forms 中使用。Razor 与 ASPX 引擎共存，后者仍可用于 MVC 3 项目，但我们在本书中采用了 Razor。即使你想在自己的项目中使用旧的 `<%` 和 `%>` 标记，阅读本章的 Razor 部分也将帮助你理解本书中提供的示例。



### C# 核心特性

我们将从一些 C# 语言特性开始讲解，你需要理解这些特性，才能完全跟上本书后续示例的节奏。你无需重新创建本章这部分中的示例也能继续学习，但如果你想动手实践，可以使用 Visual Studio 控制台应用程序项目模板；这样你就能利用 `System.Console` 类将输出写入命令窗口。

### 使用自动实现的属性

C# 的属性特性让你能够以将数据与其设置和检索方式解耦的方式，从类中公开一段数据。清单 5-1 展示了一个名为 `Product` 的类中的简单示例。

*清单 5-1. 定义属性*

```
public class Product {

private string name;

public string Name {

get { return name; }

set { name = value; }

}

}
```

这个名为 `Name` 的属性已用粗体标出。`get` 代码块（称为 *getter*）中的语句在读取属性值时执行，而 `set` 代码块中的语句在给属性赋值时执行（特殊变量 `value` 表示所赋的值）。其他类可以像使用字段一样使用属性，如清单 5-2 所示。

*清单 5-2. 使用属性*

```
using System;

class Program {

static void Main(string[] args) {

// 创建一个新的 Product 对象

Product myProduct = new Product();

// 设置属性值

myProduct.Name = "Kayak";

// 获取属性值

string productName = myProduct.Name;

Console.WriteLine("产品名称: {0}", productName);

}

}
```

你可以看到，属性的读取和设置就像普通字段一样。使用属性比使用字段更可取，因为你可以更改 `get` 和 `set` 块中的语句，而无需更改所有依赖该属性的类。这固然很好，但当一个类有大量属性，且所有 getter 和 setter 都做同样的事情——即中介访问字段时，就会变得繁琐。最终我们会得到一些不必要的冗长代码，如清单 5-3 所示。

*清单 5-3. 冗长的属性定义*

```
public class Product {

private int productID;

private string name;

private string description;

private decimal price;

private string category;

public int ProductID {

get { return productID; }

set { productID = value; }

}

public string Name {

get { return name; }

set { name = value; }

}

public string Description {

get { return description; }

set { description = value; }

}

*...以此类推...*

}
```

我们想要属性的灵活性，但目前并不需要自定义的 getter 和 setter。

解决方案是使用 *自动实现的属性*，也称为 *自动属性*。通过自动属性，你可以创建字段支持属性的模式，而无需定义字段或指定 getter 和 setter 中的代码，如清单 5-4 所示。

*清单 5-4. 使用自动实现的属性*

```
public class Product {

public int ProductID { get; set; }

public string Name { get; set;}

public string Description { get; set;}

public decimal Price { get; set; }

public string Category { set; get;}

}
```

使用自动属性时，有几个关键点需要注意。第一，我们不需要定义 getter 和 setter 的主体。第二，我们不需要定义属性所依赖的字段。当我们构建类时，这两件事都由 C# 编译器为我们完成。使用自动属性与使用常规属性没有区别；清单 5-2 中的代码仍然有效。通过使用自动属性，我们节省了一些打字工作，创建了更易读的代码，同时仍然保留了属性提供的灵活性。如果将来某天我们需要更改属性的实现方式，我们可以再回到常规属性格式。假设我们需要更改 `Name` 属性的组合方式，如清单 5-5 所示。



