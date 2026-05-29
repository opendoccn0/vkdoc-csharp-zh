# 5. 管理应用程序问题

软件工程师和架构师在日常工作中面临的最大问题之一，就是决定某件事何时才算“完成”。过去，我参与过各种规模软件系统的开发，这些系统我们会生产出来然后销售给客户；但客户提出的问题，无论是内部客户还是外部客户，总是如出一辙：“你能再加个 x 吗？”或者“我们能改一下 y 吗？”通常，作为软件供应商，为个别客户做小改动成本高昂；想象一下，你可以联系微软，让他们更改 Microsoft Word 的图标！

微软和许多其他公司已经为此建立了一套体系，那就是让软件变得可配置和可扩展。例如，你可以为 Office 套件创建加载项。

![](img/495492_1_En_5_Figa_HTML.gif)

在本章中，我们将探讨如何在不更改软件核心组件的情况下扩展软件的方法。

## 背景

你所在的软件公司正在开发 CRM（客户关系管理）软件。使用该软件的部分客户提出需要一个管理程序，以便他们能够更新客户记录。然而，每位客户对软件的操作方式都有细微不同的需求。

注意

显然，贵公司开发的 CRM 系统尚处于初期阶段，因为它尚未提供能够维护客户记录的功能。

让我们来定义这项任务的范围。

## 需求

该应用程序的 MVP（最小可行产品）要求系统能够：

*   读取或创建一个 JSON 数据文件，该文件将定义客户信息，包括姓名、地址、电子邮件和信用额度。

*   允许创建新的客户记录。

*   允许用户修改现有记录。

这些是所有客户都要求的基本功能；然而，其中三位客户还提出了额外的特定功能：

*   能够在记录变更时向客户发送电子邮件。

*   能够在信用额度超过 300 英镑时在屏幕上显示警报。

*   能够列出所有超过指定信用额度的客户。

让我们思考如何实现这些需求，并开发出最能满足所有客户需求的软件。

## 可选方案

在前几章中，我们讨论了如何通过手动流程来实现目标；本章也不例外，但在此场景中，需求是维护存储在计算机上的记录。

## 手动流程

考虑手动流程之所以有用，是因为它能清晰地揭示出确切的需求。在此场景中，需求是维护存储在服务器上的一个文件（JSON 数据文件）。

如果我们设想一个手动流程，可能会想到一位 IT 管理员，其职责是手动修改这个文件。为了让我们感受一下所涉及的工作类型，清单 5-1 展示了该文件的一个示例。

```
{
"Customers": [
{
"Name": "Fred Bains",
"Address": "1 Hilltop View, Swansea",
"Email": "fred@bains125.com",
"CreditLimit": 100
},
{
"Name": "Wilma Green",
"Address": "84 Elm Close, Luton",
"Email": "wilma.ann.green@thegreens.com",
"CreditLimit": 400
}
]
}
```

清单 5-1 客户数据文件

每位客户都有自己的数据文件，因此不存在一位客户访问其他客户数据的风险。

注意

不幸的是，“客户”一词在此处存在歧义。一种客户是指购买了你们软件的客户，另一种客户是指*他们*业务中*所拥有的*客户。

我们可以设想一个手动流程，由某人去修改这个文件；事实上，JSON 是一种非常易于人类阅读的格式，因此不需要大量的培训。对于额外的需求，我们当然可以看到用户如何能够发送电子邮件警报；然而，基于 JSON 文件生成报告则略有不同，手动操作可能会比较困难。这似乎是显而易见的事情，但我们可以指出，在手动流程下，不同的需求变得无关紧要，因为每位客户只需自行实现其额外的需求即可。

每位操作员都会得到一份类似的操作手册，例如：

**修改客户**

1.  在记事本中打开 JSON 数据文件。

2.  通过搜索姓名找到相关客户。

3.  修改记录。

4.  使用记录中的电子邮件地址向客户发送邮件，说明其记录已更新。

现在，让我们考虑一下另一位操作员的操作手册可能是什么样子：

**修改客户**

1.  在记事本中打开 JSON 数据文件。

2.  通过搜索姓名找到相关客户。

3.  修改记录。

4.  检查信用额度——如果超过 300 英镑，则通知请求修改的人。

正如我们所见，这两个流程除了最后一步之外完全相同。

本质上，我们正在寻找一种方法，可以将这种手动修改封装到软件系统中。我们可以想象，其中一种方法可能是为每个不同的实现修改源代码；这个想法的伪代码版本可能如清单 5-2 所示。

```
UpdateRecord()
If Customer = "Customer1" Then
If CreditLimit > 300 Then
SendAlert()
Else If Customer = "Customer2" Then
SendNotification();
End If
```

清单 5-2 按客户实现不同需求的伪代码

事实上，我个人曾见过清单 5-2 的变体被用来满足多个客户的需求。即使不考虑其他问题，维护这样的代码也变得越来越困难：随着新客户的增加（想象一下，如果*客户 4*既想要警报又想要通知），复杂性几乎呈指数级增长。

类似的情况催生了*开闭原则*；这是 SOLID 设计原则的一部分。奇怪的是，我们在一本关于软件架构的书中已经写到了第 5 章，却还没有谈到 SOLID 设计原则，所以我们现在就来纠正这一点！

## SOLID

SOLID 实际上是一个首字母缩略词；这些原则大多归功于罗伯特·马丁、伯特兰·迈耶和芭芭拉·利斯科夫；简要来说，它们分别是：

1.  单一职责原则。

2.  开闭原则。

3.  里氏替换原则。

4.  接口隔离原则。

5.  依赖倒置原则。

虽然我们目前关注的是开闭原则，但让我们简要描述一下所有这些原则——虽然我并不认为遵循所有这些原则的软件就一定是*好*软件，但它们无疑是一些值得了解的好原则。

### 单一职责原则

*一个类应该只有一个引起变化的原因。*

**单一职责原则**规定，一段代码应该只有一个引起变化的原因。与所有这些原则一样，最好的解释方式就是说明它试图防范什么。

让我们考虑一下我们软件中可能存在的一个类：**Customer**类。现在，想象一下 Customer 类如清单 5-3 所示。

```
public class Customer
{
public string Name { get; set; }
public string UpdateNameInDatabase(string newName)
{
...
}
public bool SendEmailNotification(string emailBody)
{
...
}
}
```

清单 5-3 一个可能的 `Customer` 类

清单 5-3 中的类违反了单一职责原则（SRP），因为它有多个引起变化的原因；也就是说，它做了不止一件事。

假设我们想要修改这个类，使得读取姓名时其格式始终变为大写——那么对数据内存表示的更改就是该类需要更改的*一个原因*。如果我们更新了数据库结构，使得客户姓名现在有两个字段呢？我们就需要更改内存表示和`UpdateNameInDatabase`方法。现在，如果我们想为电子邮件通知添加附件呢？我们的类又需要因为*第二个原因*而更改。

正如我们所见，我们的类根本没有很好地遵循单一职责原则！

然而，SOLID 首字母缩略词中的原则并不是某种我们应该不加质疑地记住和遵循的教条；事实上，所有的软件工程原则都应该被不断质疑。一个类因为多个原因而需要更改有什么问题呢？

嗯，这里存在几个问题；让我们重点关注以下三点：可测试性、代码变更频率以及软件的整体韧性。

#### 可测试性

归根结底，所有软件都是可测试且被测试过的——除非你写完代码就立刻删除，否则它既会被测试，也是可测试的。我们如何确保自己的类能正确地将客户姓名写入数据库？一种选择是相信功能正常，然后将其部署给客户群。这是否意味着该软件既未经测试也不可测试？恰恰相反：该软件将由客户群进行测试，并且会通过使用我们声称可用的功能来得到测试。

我在此不会说这种方法有缺陷（如果你采用这种方式，你的客户可能会这么说），不过我会提供另一种方案：为我们的方法创建单元测试；这里的问题在于，我们的方法会写入数据库，因此我们需要将该部分功能抽象化；然而，我们无法做到这一点，因为我们的类同时包含了业务逻辑和数据库访问功能。

#### 代码变动

修改代码是危险的。为了明确说明这句话的含义：对于你编写或修改的每一行代码，都存在非零的风险会引入意外的错误，或以意想不到的方式改变行为。计算机程序极其复杂，而程序员也难免犯错，因此每次代码变动都有可能出问题。在我作为程序员的职业生涯中，曾见过最无害的修改导致极其严重的错误。

显然，修改当前已损坏程序的代码，其固有风险低于修改运行良好的程序代码。然而，如果我们承认代码变动（即修改代码的行为）是危险的（相对于不修改代码而言），那么任何能够隔离、保护并减少变动的做法，都必然是好事。

如果一个类承担了不止一项职责，那么它就有不止一个*需要修改的理由*，这意味着它更有可能*需要被修改*，因此也更有可能出问题。

#### 软件韧性

将这一点与其他两个原因分开讨论，我们来看看软件在静态下的韧性；我指的是某段代码存在尚未被发现的缺陷的可能性。正如我们所说，软件是复杂的；缺陷可能在软件中存在多年才被发现。假设我们用来发送电子邮件的工具因某种原因出现故障；那么在我们的示例中，这种故障可能会影响整个类，导致我们仅仅因为无法发送电子邮件，就不能更新或检索客户信息。

#### 更好的方式

正如我在本书中多次提到的，软件设计中不存在绝对的**正确**或**错误**决策，这些规则也不例外；遵守这些规则是有代价的。不过，让我们稍微换个角度来思考我们的类，并考虑这些差异可能带来的代价。

```csharp
public class Customer
{
    public string Name { get; set; }
}
public class CustomerRepository
{
    public UpdateName(Customer customer)
    {
        ...
    }
}
public class EmailService
{
    public bool Send(string emailBody, string to)
    {
        ...
    }
}
```
清单 5-4
更好的方式？

在清单 5-4 中，我们将原来的单个类拆分成了三个。我们有一个负责更新数据库的类，一个负责发送电子邮件的类（顺便提一下，这个类现在完全不依赖 `Customer` 类），而 `Customer` 类本身仅表示客户在内存中的状态。

正如我们所说，天下没有免费的午餐；我们解决了之前提出的问题，但也引入了一定的复杂性。在我们这里的示例中，引入的复杂性实际上简化了实现；然而，情况并非总是如此；与软件设计中的一切事物一样，你应该明确期望从中获得的好处，然后将其与代价进行权衡。如果这个系统像清单 5-3 那样运行多年，从未更改或出现问题，那么你应该考虑修改它所能带来的好处；如果系统频繁出故障并需要修改，那么你可能会发现，投入时间和成本进行修改是值得的。

接下来要介绍的是**开闭原则**；由于这是我们特别关注的原则，我们将对其进行更深入的探讨。

### 开闭原则

*如果一个模块仍然可供扩展，则称其为开放的。例如，应该能够向其包含的数据结构添加字段，或向其执行的功能集合添加新元素。*

*如果一个模块可供其他模块使用，则称其为封闭的。这假设该模块已具有定义明确、稳定的描述（即信息隐藏意义上的接口）。*

**开闭原则**或许是这些原则中较为深奥的一个，但其核心思想实际上相当简单。其理念是，应该能够在不修改软件*代码*的情况下，改变软件的*行为*。

具体到面向对象编程（该原则最初就是为此提出的），我们基本上有两种方法：继承和多态。在本节中，我们将讨论开闭原则的具体含义，然后退一步，审视其在现代软件开发场景中可能意味着什么。

注意

可以说，在某些情况下，使用继承可以被视为多态的一种形式；但我认为这两种方法是有区别的。

#### 继承

让我们从继承开始，考虑清单 5-5 中定义的一个类。

```csharp
public class EmailService
{
    public virtual bool Send(string emailBody, string to)
    {
        Console.WriteLine("Email Sent");
        return false;
    }
}
```
清单 5-5
`EmailService`

我们试图在不修改代码的情况下，为 `Send` 方法添加功能。事实上，使用继承使这项任务变得简单，如清单 5-6 所示。

```csharp
public class LoggerEmailService : EmailService
{
    public override bool Send(string emailBody, string to)
    {
        var result = base.Send(emailBody, to);
        Console.WriteLine($"Logger: {emailBody}");
        return result;
    }
}
```
清单 5-6
`LoggerEmailService`

如我们所见，该方法的功能得到了扩展，而原始代码保持不变。使用这种方法也有缺点；例如，调用此方法的代码最初可能引用的是 `EmailService`，而现在需要引用新的 `LoggerEmailService`。我们可以简单地将 `EmailService` 的任何实例替换为其子类，但这仍然是在修改代码（尽管行数更少）。

我们将在**里氏替换原则**中再次讨论继承，因为使用继承可能会导致一些潜在问题。

那么，也许更好的方法是多态。

#### 多态

通常，多态方法会利用接口。清单 5-5 中的类可以修改为实现一个接口，如清单 5-7 所示。

```csharp
public class EmailService : IEmailService
{
    public virtual bool Send(string emailBody, string to)
    {
        Console.WriteLine("Email Sent");
        return false;
    }
}
```
清单 5-7
`LoggerEmailService` with Interface

清单 5-7 所采用方法背后的理念是，任何引用 `EmailService` 的代码实际上都会将 `IEmailService` 作为抽象来引用。这意味着我们可以将 `IEmailService` 的实例替换为在特定时间选择使用的任何实现。

接口是一种契约；它本身不提供任何功能，但任何实现接口的类都必须为其每个方法提供功能；或者，至少承诺*实现*每个方法；你也可以自由地实现一个什么都不做的接口方法；我们稍后会再讨论这一点。

注意

在 C# 中，从版本 8 开始，引入了*默认实现*的概念；这允许在接口内提供一些功能。这也进一步模糊了继承和多态概念之间的界限。

既然我们已经确定可以用子类替换父类，那么使用接口抽象有什么优势呢？

这种方法的优势在于，接口可以被替换为你选择的任何功能；例如，非常常见的情况是，你可能希望将接口替换为一个什么都不做的实现——用于测试目的。许多语言和框架（包括 C# 和 .Net）都有模拟库的概念；它们正是做这件事的，为你提供一个什么都不做的接口实现。

我们在本节中已经提到了**里氏替换原则**；现在让我们来详细探讨它到底是什么。

### 里氏替换

*设 Φ(x) 是关于类型 T 的对象 x 的可证明属性。那么对于类型 S 的对象 y，其中 S 是 T 的子类型，Φ(y) 应为真。*

尽管这个定义有些拗口，但其思想却很简单。里氏替换原则（LSP）本质上是指，对于任何使用继承的类，父类必须能够被子类替换。出于某种我无法理解的原因，所有关于这个原则的例子都离不开正方形和长方形。

在我们的例子中，让我们回到清单 5-5；这里我们有一个 `EmailService` 类；我们并没有真正的实现，但可以想象它发送了一封电子邮件。然而，如果我们想发送一条短信呢？我们可以像清单 5-8 那样做。

```csharp
public class SMSService : EmailService
{
    public override bool Send(string emailBody, string to)
    {
        //return base.Send(emailBody, to);
        Console.WriteLine("Sent SMS");
        return false;
    }
}
```
清单 5-8
`SMSService`

清单 5-8 给出的例子比较极端；你可能不需要理解 LSP 就能看出这是一个糟糕的设计（而且有点毫无意义），但让我们考虑一个稍微微妙一点的例子。请看清单 5-9。

```csharp
public class EmailServiceExtended : EmailService
{
    public override bool Send(string emailBody, string to)
    {
        //return base.Send(emailBody, to);
        throw new Exception("This method is deprecated");
    }
    public bool Send(string emailBody, string[] to)
    {
        foreach (var destination in to)
        {
            if (!base.Send(emailBody, destination)) return false;
        }
        return true;
    }
}
```
清单 5-9
`EmailServiceExtended`

在清单 5-9 中，我们扩展了类的功能。很容易想象这样一种情况：你只想替换一个包含数百行代码的庞大类中的这一个方法；然而，这显然违反了 LSP。之所以违反，是因为我们不能用子类替换基类——代码会开始崩溃。

由此我们可以看出，在某些情况下，使用接口可能更有意义。下一个原则，**接口隔离原则**，就涉及接口应该如何划分。

### 接口隔离原则

*不应强迫客户端依赖其未使用的方法。*

**接口隔离原则**背后的思想非常简单：不要让客户端实现一个包含它不使用的接口方法。举个例子，让我们回顾一下清单 5-7；这里，我们实现了一个包含单个方法的接口，并且我们正在使用它。此时，我们可以想象一个同时包含电子邮件和短信方法的接口，以及每个类都必须为无效使用提供存根或抛出异常；但我们不会这样做，因为这样的接口显然过于宽泛（并且会违反我们之前提到的其他原则）。

相反，让我们想象一个稍微大一点的接口，比如清单 5-10 中的那个。

```csharp
public interface IEmailService
{
    bool Send(string emailBody, string to);
    string Receive();
}
```

清单 5-10 看起来无害；毕竟，你可能会想象，除了发送电子邮件之外，我们还想接收一封。这确实可能是事实，如果你能保证总是如此，你就不会违反 ISP；然而，清单 5-11 展示了这种接口如何迅速导致问题。

```csharp
public class EmailSendService : IEmailService
{
    public string Receive()
    {
        throw new NotImplementedException();
    }
    public virtual bool Send(string emailBody, string to)
    {
        Console.WriteLine("Email Sent");
        return false;
    }
}
```

在这里，我们试图创建一个粒度较细的类（即遵循 SRP），然而我们却违反了 ISP，因为我们的接口过于宽泛。大多数语言，包括 C#，都允许实现多个接口，因此保持接口小巧更有意义。

最后，让我们来看看**依赖倒置原则**。

### 依赖倒置原则

*高层模块不应依赖低层模块。两者都应依赖抽象（例如接口）。*

*抽象不应依赖细节。细节（具体实现）应依赖抽象。*

依赖倒置原则（DIP）为这一系列原则画上了句号——遗憾的是，这些原则的表述对于它们试图传达的含义来说过于复杂。事实上，这一原则正是 IoC 容器变得如此流行的原因；无论是在 .Net 社区还是在更广泛的软件开发社区中都是如此。

为了理解这一原则，我们来看一下清单 5-12，其中展示了一段使用清单 5-7 中 `EmailService` 的代码。

```csharp
class Program
{
    static void Test()
    {
        var emailService = new EmailService();
        emailService.Send("This is a test email", "great.scott.88@1985.com");
    }
}
```

DIP 指出，高层模块（即我们的程序）不应**依赖**低层模块（即我们的服务），而两者都应依赖抽象。清单 5-12 中的代码违反了这一规则，因为我们存在直接依赖。如果你删除了 `EmailService`，程序不仅会停止运行，甚至无法编译。

当然，我们确实需要在程序中使用 `EmailService`；如果我们不能使用它，那还不如干脆不创建它。解决方案在于该声明的第二部分：*两者都应依赖抽象*。清单 5-13 提供了清单 5-12 中代码的一个略微不同的版本，但用抽象替换了依赖。

```csharp
class Program
{
    static void Test(IEmailService emailService)
    {
        emailService.Send("This is a test email", "great.scott.88@1985.com");
    }
}
```

清单 5-13 中提出的思想被称为**依赖注入**，它直接源于这一原则：我们现在传入的是一个接口，而不是类本身；这意味着我们现在可以删除 `EmailService`，而代码仍然可以编译；当然，我们需要提供某种满足 `IEmailService` 契约的实现，但我们不再直接依赖那个特定的服务。这并没有完全**反转依赖**：我们不是让程序依赖服务，而是将依赖传入程序。

#### 控制反转

近年来，一种用于强制执行 DIP 的流行技术是使用**控制反转**（IoC）容器。其思想是，你将依赖注册到容器中，然后由容器负责这些依赖的生命周期和解析。包括 ASP.NET Core 和 ASP.NET 5+ 在内的多个框架都内置了此功能。在这种场景下，你将我们刚才看到的依赖注入委托给一个独立的组件；这解决了许多问题，尽管你仍然无法回避这样一个事实：你必须为抽象提供一种实现。

## 扩展软件的方法

在我们的手动流程中，我们有一套核心功能（每个人都遵循的一套指令），但随后我们有一个扩展点——即功能会根据用户或情况而有所不同的部分。这正是我们可以在架构中实现的目标；本质上，实现这一目标的主要方式是通过钩子、消息和注入。

### 钩子

钩子是程序中的一个点，你在此处调用一个函数或方法，但该函数或方法是可以替换的。让我们尝试在一个具体的、现实世界的例子中设想这一点。

你有一个朋友，你每年都会给他寄一封信，询问他母亲想要什么圣诞礼物；你的朋友收到信后，会回复他们的选择，大概是在进行某种研究或程序来找出答案之后。

图 5-1 说明了所描述的过程。这是一个钩子，因为你的朋友此时可以做他们想做的任何事情：他们可以问他们的母亲，可以进行机器学习实验，可以在当地报纸上刊登广告询问读者的意见，或者什么也不做，直接回复“一盒巧克力”。

![图 5-1 发送消息的示意图](img/495492_1_En_5_Fig1_HTML.png)

在实际应用中，钩子可以是一个事件，允许用户*钩入*代码流程。

### 消息

我们在之前的章节中已经探讨过这个想法。正如我们所看到的，我们可以使用消息代理来调用外部系统并将信息接收回系统中。此外，我们还可以通过使用中介者模式在进程内部实现类似的效果。

#### 中介者模式

中介者模式出现在著名的“四人帮”著作《设计模式：可复用面向对象软件的基础》中，它非常适合提供一种内部消息总线。

其核心思想可以这样理解：假设我们有一个 `EmailService` 类和一个 `SMSService` 类，并且我们希望在这两者之间进行通信（如代码清单 5-14 所示）——我们需要选择通信方向（即，其中一个必须是另一个的发起者，否则我们需要将彼此的引用传递给对方）。

```csharp
class EmailService
{
    public bool Send(string emailBody, string to)
    {
        Console.WriteLine("Email Sent");
        // 通知 SMS
        return true;
    }
}
class SMSService
{
    public bool Send(string msgBody, string to)
    {
        Console.WriteLine("SMS Sent");
        // 通知 Email
        return true;
    }
}
```

在最简单的情况下，中介者模式允许对通信进行抽象——本质上是一个连接类——如代码清单 5-15 所示。原则上，我们在这里所做的只是将一个类的单个实例传递给两个实例化的类（`EmailService` 和 `SMSService`），然后允许该类引用它们并与它们进行通信。

```
interface IMessageReceiver
{
    void ReceiveMessage(string message);
}
class CommsMediator
{
    public List<MessageReceiver> MessageReceivers = new List<MessageReceiver>();
    public void SendMessage(string message)
    {
        foreach (var receiver in MessageReceivers)
        {
            receiver.ReceiveMessage(message);
        }
    }
}
class EmailService : IMessageReceiver
{
    private readonly CommsMediator _commsMediator;
    public EmailService(CommsMediator commsMediator)
    {
        _commsMediator = commsMediator;
    }
    public void ReceiveMessage(string message)
    {
        Console.WriteLine(message);
    }
    public bool Send(string emailBody, string to)
    {
        Console.WriteLine("Email Sent");
        // 通知 SMS
        _commsMediator.SendMessage("email sent");
        return true;
    }
}
class SMSService : IMessageReceiver
{
    private readonly CommsMediator _commsMediator;
    public SMSService(CommsMediator commsMediator)
    {
        _commsMediator = commsMediator;
    }
    public void ReceiveMessage(string message)
    {
        Console.WriteLine(message);
    }
    public bool Send(string msgBody, string to)
    {
        Console.WriteLine("SMS Sent");
        // 通知 Email
        _commsMediator.SendMessage("sms sent");
        return true;
    }
}
```

代码清单 5-15 使用 `CommsMediator`

代码清单 5-15 远非中介者模式的完整实现；然而，我们只是简单地说明如何利用它来满足应用程序中的开闭原则（OCP）。

> **注意**
> 与许多这些技术一样，我们实际上是在减少（而非完全消除）原始类中需要更改的代码量。最终，你需要从类中获取信息或事件，并且某些内容可能需要更改——目标是使这种更改尽可能局部化和微不足道。

我们要讨论的最后一种技术是注入。

### 注入

事实上，注入虽然是一种扩展功能的方式，但通常不仅被视为需要避免的事情，而且是需要主动预防的事情。其原理是，你要求代码执行某些操作，然后以代码的形式传入该操作。

#### 安全性

除非你在过去 25 年里完全与 IT 世界脱节，否则你很可能遇到过 **SQL 注入** 的概念，现在它与其近亲 **JavaScript 注入** 一起位列 OWASP 十大安全风险。让我们快速回顾一下这些概念，然后讨论如何在不暴露风险的情况下利用注入的概念。

我们从 SQL 注入开始，因为它可能是最著名的攻击向量，这仅仅是因为它太容易被利用了。以代码清单 5-16 中的代码为例。

```
void RunQuery(string value)
{
    string sql = "SELECT * FROM MY_TABLE WHERE SOME_VALUE = '" + value + "'";
}
RunQuery("test");
```

代码清单 5-16 SQL 注入漏洞

从代码清单 5-16 中可以看出，我们正在执行一个相当无害的 SQL 查询，并且为了使函数可重用，我们允许传入参数。对 `RunQuery` 的调用是使用单个参数调用查询。然而，假设 `RunQuery` 被调用时传入的值来自正在运行的程序外部。SQL 和 JavaScript 一样是动态的，因此它会执行你要求的任何操作。想象一下，传入的是以下字符串：

*   `RunQuery("'; SELECT * FROM USERS; --");`

这将形成一个完全有效的 SQL 语句，数据库引擎将简单地执行第一个语句，然后执行第二个语句。JavaScript 注入也是如此；如果攻击者能在你的网站上找到一个执行 JavaScript 的点（即使是无意的），那么他们就可以迫使网站以你未曾预料的方式运行。

> **注意**
> 关于代码清单 5-16 中的代码，另一个值得注意的避免此类语法原因是，大多数关系型数据库管理系统（RDBMS）会尝试缓存你的查询以提高性能。如果代码清单 5-16 中的代码被三个不同的值调用，它将被解释为三个独立的查询并缓存三次。这被称为**缓存泛滥**——由于这三个查询被缓存，查询缓存中充满了同一查询的略微不同版本，最终变得毫无用处。

现在我们已经看到注入可能是有害的；但与其他所有事物一样，它并非完全有害。我们在这里看到的攻击向量的关键点是，它们允许外部输入，因此容易受到注入攻击。然而，如果我们以这样一种方式构建软件，即被执行的代码是已知且可信的代码，我们就可以传递代码，这给了我们很大的能力（毕竟，任何动态语言本质上都是在执行注入的代码）。代码清单 5-17 展示了在 C# 中实现这一点的示例。

```
static void Main(string[] args)
{
    DoTheThing(() => Console.WriteLine("Test"));
}
public static void DoTheThing(Action theThing)
{
    theThing.Invoke();
}
```

代码清单 5-17 注入一个方法

事实上，代码清单 5-17 并不是注入代码的唯一方式：也可以简单地传入一个字符串，使用 Roslyn 编译器编译并执行该代码，或者切换到*动态*模式；然而，这种允许你简单地将方法传递给代码的结构，在灵活性与安全性之间找到了一个折中点。你也可以注入一个遵循给定接口的类。

现在我们已经了解了各种可能性，让我们来看看我们的目标架构。

## 目标架构

图 5-2 展示了该系统的目标架构。如图所示，每个功能部分都被拆分为模块，然后每个模块根据其内部发生的事件触发相应的事件。

![img/495492_1_En_5_Fig2_HTML.png](img/495492_1_En_5_Fig2_HTML.png)

图 5-2 目标架构

这里的原则是，我们将允许在外部处理这些事件。

在我们深入探讨所选择的扩展性方法之前，先设想一下可能实现的方式。

一种实现方式是允许用户在系统中存储他们想要处理事件的代码——这构成了我们之前提到的代码*注入*。

另一种可能性是在消息总线上发布一条消息。但这并不太适合当前场景，因为对消息的响应需要相当严格。不过，我们可以使用我们讨论过的中介者模式；这种方式虽然可行，但可能会以中介者本身的形式，给我们的软件增加一定程度的复杂性。

剩下的选择就是提供一个钩子。让我们稍微探索一下它的样子；请记住，我们的目标是变更不应导致软件本身的修改；这意味着（在理想情况下）我们甚至不需要修改软件就能加载扩展功能。

> **注意**
> 请记住，正如我们在本书中讨论的所有内容一样，这又是一次权衡。允许软件用户在不（哪怕轻微）修改基础软件的情况下更改功能，提供了极大的灵活性和弹性；但这也增加了复杂性，并且外部软件中的错误可能难以发现。

出于我们的目的，我们将提供一个目录，用户可以在其中放置包含扩展功能的库。

## 示例

与所有其他应用程序一样，此应用程序的基础是一个 .Net 控制台应用程序。然而，该技术同样适用于桌面（例如 WinForms、WPF 或 MAUI）或 Web 应用程序。根据你所处理的应用程序类型，具体方法的适用性可能有所不同；并且你应始终考虑我们关于安全性的评论。

与其他章节一样，所有代码都可以在这里找到：

[`https://github.com/Apress/software-architecture-by-example`](https://github.com/Apress/software-architecture-by-example)

### 基本功能

此应用程序的基本功能是一个简单的 CRUD 功能（或者至少是其中的创建和更新部分）。从架构中可以看出，项目按功能区域划分，如图 5-3 所示。

![img/495492_1_En_5_Fig3_HTML.jpg](img/495492_1_En_5_Fig3_HTML.jpg)

图 5-3 项目结构

对于基本功能，我们将专注于 **App**、**Common**、**Update** 和 **Read** 模块。让我们从 **App** 开始。清单 5-18 展示了 **Main** 方法中的一个简单菜单系统。

```
static List _customers = new List();
static Random _rnd = new Random();
static Hook _hook = new Hook();
static void Main(string[] args)
{
while (true)
{
Console.WriteLine("1 - Read Customer Data");
Console.WriteLine("2 - Write Customer Data");
Console.WriteLine("3 - Add Customer");
Console.WriteLine("0 - Exit");
var choice = Console.ReadKey();
switch (choice.Key)
{
case ConsoleKey.D0:
return;
case ConsoleKey.D1:
ReadCustomerData();
foreach (var customer in _customers)
{
Console.WriteLine($"Customer: {customer.Name}");
}
break;
case ConsoleKey.D2:
CommitCustomerData();
break;
case ConsoleKey.D3:
ReadCustomerData();
_customers.Add(new CustomerModel()
{
Name = $"Customer {Guid.NewGuid()}",
Address = "Customer Address",
CreditLimit = _rnd.Next(1000),
Email = $"customer{_rnd.Next(10000)}@domain.com"
});
CommitCustomerData();
break;
}
}
}
```

清单 5-18 菜单

我们不会对清单 5-18 中的代码进行过多深入探讨，因为它相对简单；需要注意的关键点是，我们拥有**读取**、**写入**和**添加**功能。

现在让我们看看清单 5-19，它展示了 `Read` 和 `Write`/`Commit` 方法背后的功能。

```
private static void ReadCustomerData()
{
var read = new ReadService();
_customers = read.ReadAll(@"c:\tmp\test.txt").ToList();
}
private static void CommitCustomerData()
{
var write = new WriteService();
write.Write(_customers, @"c:\tmp\test.txt");
// Provide hook
string jsonParams = JsonSerializer.Serialize(_customers);
_hook.CreateHook(
methodName: "After",
className: "CommitCustomerData",
parameters: new[] { jsonParams });
}
```

清单 5-19 读取与提交

关于清单 5-19，需要注意的主要事情是对 `_hook.CreateHook` 的调用。我们将在下一节中回到这一点，但现在，我们只需在心里记住，这就是可扩展性钩子。

我们不会查看 `Admin.Common`，因为它只包含一个共享模型。

> **注意**
> 事实上，对于这种在模块间传递数据的方法，存在一个有力的反对意见；它在像这样的系统中通常工作良好；然而，正如你将在扩展模块中看到的，在处理外部或分布式系统时，可能存在更可取的替代方案。

从清单 5-19 到清单 5-20，我们可以看到我们使用了 `ReadService` 和 `WriteService`。它们分别位于 `CustomerRead` 和 `CustomerUpdate` 模块中。

清单 5-20 展示了 `CustomerRead` 模块。

```
public class ReadService : IReadService
{
public CustomerModel Read(string dataFile, string customerName)
{
var customers = ReadAllRecords(dataFile);
return customers.FirstOrDefault(a => a.Name == customerName);
}
public IEnumerable ReadAll(string dataFile) =>
ReadAllRecords(dataFile);
private IEnumerable ReadAllRecords(string dataFile)
{
string customerData = File.ReadAllText(dataFile);
var customers = JsonSerializer.Deserialize>(customerData);
return customers;
}
}
```

清单 5-20 `Admin.CustomerRead.ReadService`

在清单 5-20 中，我们看到一个非常基础的服务，它从序列化的数据流中读取数据。清单 5-21 展示了 `WriteService`：本质上是读取功能的对应功能；同样，这是一个非常简单的实现。

```
public class WriteService : IWriteService
{
public void Write(IEnumerable customers, string file)
{
string serialisedCustomers = JsonSerializer.Serialize(customers);
File.WriteAllText(file, serialisedCustomers);
}
}
```

清单 5-21 `Admin.CustomerUpdate.WriteService`

现在我们已经看到了这三个模块中的基本功能。在清单 5-19 中，我们将钩子放置到了代码中，所以我们现在需要做的就是连接到那个钩子。

### 可扩展性

在 `Admin.Extensibility` 中，我们有一个本质上是辅助方法的功能。清单 5-19 展示了在提交数据时调用此方法，而清单 5-22 展示了我们使用的 `CreateHook` 方法。

```
public void CreateHook([CallerMemberName]string methodName = null, string className = null, object[] parameters = null)
{
// 如果未提供 className，则尝试推断它
if (string.IsNullOrWhiteSpace(className))
{
var stackTrace = new StackTrace();
className = stackTrace.GetFrame(1).GetMethod().GetType().Name;
}
// 检查是否拥有基本参数
if (string.IsNullOrWhiteSpace(methodName) || string.IsNullOrWhiteSpace(className))
{
throw new ArgumentException("className 和 methodName 不能为 null 或空");
}
string executingPath = Assembly.GetExecutingAssembly().Location;
string libraryFullPath = Path.Combine(Path.GetDirectoryName(executingPath), $"{className}Extended.dll");
var library = Assembly.LoadFile(libraryFullPath);
foreach (Type type in library.GetExportedTypes())
{
var c = Activator.CreateInstance(type);
type.InvokeMember(methodName, BindingFlags.InvokeMethod, null, c, parameters);
}
}
```

清单 5-22 `CreateHook`

由于这是功能的核心，让我们稍微深入探讨一下。该方法本身接受三个参数：要调用的方法名称（默认为*发起*调用的方法名称）、类名（构成预期程序集名称的一部分）以及任何需要传递的参数。如果我们按如下方式调用该方法：

*   `CreateHook("Method1", "Class1", null)`

那么该方法将尝试在当前执行路径中找到一个名为 `Class1Extended.dll` 的程序集。

如果找到了该程序集，它将尝试对该程序集中的每个类执行一个名为`Method1`的方法；我们将参数设置为`null`，因此不会传递任何参数。

注意

显然，在每个类上执行该方法可能会出现问题。如果这确实是个问题，可以通过基于约定的方法来解决；也许你只会在具有`className`的类上执行该方法，或者类似的方式。

在我们的例子中，我们将方法名称传递为`"After"`，类名设置为`"CommitCustomerData"`；我们还传递了数据存储的序列化版本。

注意

无论你是否自行管理此类扩展，你都应该将钩子视为一个外部系统：不要信任它返回的任何内容（即进行编码），并且不要发送超出绝对必要的信息。在此示例中，为了说明和方便起见，我们传递了比必要信息多得多的内容。

解决这个问题有很多不同的方法；.Net 提供了几种方法，根据你希望严格遵守开闭原则的程度，你可以使用不同的方法。

现在我们已经了解了基本功能以及钩子的代码，让我们来看看扩展功能。

### 自定义功能

在仓库的主代码目录中（假设你已经将其拉取下来），有三个目录：`src`和`test`是通常的标准目录，但还有一个额外的目录叫做`extended`。它包含一个完全独立的 .Net 解决方案，如图 5-4 所示。

![](img/495492_1_En_5_Fig4_HTML.jpg)

图 5-4

目录结构

此解决方案中的代码如清单 5-23 所示。

```
public class CommitCustomerData
{
    public void After(string parameter)
    {
        Console.WriteLine(parameter);
        using var doc = JsonDocument.Parse(parameter);
        var element = doc.RootElement;
        foreach (var eachElement in element.EnumerateArray())
        {
            string name = eachElement.GetProperty("Name").GetString();
            decimal creditLimit = eachElement.GetProperty("CreditLimit").GetDecimal();
            if (creditLimit > 300)
            {
                Console.WriteLine($"{name} 的信用额度超过 300 英镑！");
            }
        }
    }
}
```

清单 5-23

`CommitCustomerData`扩展类

同样，让我们分解一下。首先要注意的是，我们并没有尝试反序列化数据。我们不能对核心代码库有任何依赖，因此我们无法共享或依赖 JSON 的结构；结果，我们只是将其视为一个字符串并手动解析它。如前所述，根据你的用例，这可以被视为一种更好的实践。

一旦我们解析了数据，我们只需迭代并在信用额度超过给定金额时显示警告。这被编译成一个 .Net 程序集，然后简单地复制到主项目的输出目录中。这样，我们就可以在不触及核心代码库的情况下更改此功能。

## 总结

现在我们终于研究了 SOLID 原则，特别关注了`开闭原则`。我喜欢这样想：一旦你花时间思考这些原则，你会发现你的代码看起来更好了，并且变得更具可扩展性。就像测试驱动开发的实践一样，一段时间后，即使你不再先编写测试，代码的编写方式仍然像你还在编写测试一样。

编写可扩展的软件是每个软件工程师都应该做的事情；然而，这具体意味着什么可能差异很大。我们在本章中给出的示例，即允许软件用户扩展它，是一个极端的案例；然而，我们讨论的原则可以适用于整个可扩展性范围。

我们还应该考虑到，使某些东西可扩展通常会打开一个安全漏洞。我们通常可以缓解此类漏洞，但我们需要意识到它们的存在，并了解它们可能对我们的系统造成的潜在损害。