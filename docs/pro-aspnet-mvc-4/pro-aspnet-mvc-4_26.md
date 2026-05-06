# MVC 模式

在第 7 章中，我们将开始构建一个更复杂的 ASP.NET MVC 示例。在深入探讨 ASP.NET MVC 框架的细节之前，我们希望确保你熟悉 MVC 设计模式及其背后的思想。在本章中，我们将介绍以下内容：

> * MVC 架构模式
> * 领域模型与仓库
> * 使用依赖注入（DI）创建松散耦合的系统
> * 自动化测试的基础知识

你可能已经熟悉本章讨论的一些概念和约定，特别是如果你有高级 ASP.NET 或 C# 开发经验。如果没有，我们鼓励你仔细阅读本章——深入理解 MVC 背后的原理，有助于在后续阅读本书时更好地把握框架特性的上下文。

### MVC 的历史

*模型-视图-控制器*这一术语自 20 世纪 70 年代末开始使用，起源于施乐帕克研究中心的 Smalltalk 项目，当时它被构想为一种组织早期图形用户界面应用程序的方式。原始 MVC 模式的一些细节与 Smalltalk 特有的概念（如*屏幕*和*工具*）紧密相关，但其更广泛的概念仍然适用于应用程序——并且特别适合 Web 应用程序。

与 MVC 应用程序的交互遵循用户操作和视图更新的自然循环，其中视图被认为是无状态的。这很好地契合了支撑 Web 应用程序的 HTTP 请求与响应机制。

此外，MVC 强制实现*关注点分离*——领域模型和控制器逻辑与用户界面解耦。在 Web 应用程序中，这意味着混乱的 HTML 代码与应用程序的其他部分分离，从而使维护和测试更简单、更容易。正是 Ruby on Rails 重新引发了主流对 MVC 的兴趣，它至今仍是 MVC 模式的典范。此后，许多其他 MVC 框架相继出现，并展示了 MVC 的优势——当然，ASP.NET MVC 也不例外。

### 理解 MVC 模式

从高层来看，MVC 模式意味着一个 MVC 应用程序至少会被拆分为三个部分：

> * *模型*，包含或表示用户操作的数据。这些可以是简单的*视图模型*，仅表示在视图和控制器之间传输的数据；也可以是*领域模型*，包含业务领域中的数据以及操作、转换和操作数据的规则。
> * *视图*，用于将模型的某些部分渲染为用户界面。
> * *控制器*，处理传入请求，对模型执行操作，并选择要渲染给用户的视图。

模型是应用程序工作领域的定义。例如，在银行应用程序中，模型代表银行中应用程序支持的一切，如账户、总账和客户信用额度——以及可用于操作模型中数据的操作，例如存款和从账户取款。模型还负责维护数据的整体状态和一致性——例如，确保所有交易都添加到分类账中，并且客户不能提取超出其权限或银行资金的金额。

模型也由其*不*负责的内容来定义：模型不处理 UI 渲染或请求处理——这些是*视图*和*控制器*的职责。*视图*包含向用户显示模型元素所需的逻辑——仅此而已。它们不直接感知模型，也不以任何方式直接与模型通信。*控制器*是视图和模型之间的桥梁——来自客户端的请求由控制器处理，控制器选择合适的视图显示给用户，并在需要时对模型执行适当的操作。

MVC 架构的每个部分都定义明确且自包含——这被称为*关注点分离*。操作模型中数据的逻辑*仅*包含在模型中；显示数据的逻辑*仅*包含在视图中；处理用户请求和输入的代码*仅*包含在控制器中。通过各部分之间的清晰划分，无论应用程序变得多大，在其生命周期内都将更易于维护和扩展。

#### 理解领域模型

MVC 应用程序最重要的部分是领域模型。我们通过识别应用程序必须支持的行业或活动中存在的现实世界实体、操作和规则（即*领域*）来创建模型。

然后，我们创建该领域的软件表示——*领域模型*。就我们的目的而言，领域模型是一组 C# 类型（类、结构体等），统称为*领域类型*。领域中的操作由领域类型中定义的方法表示，领域规则则通过这些方法内部的逻辑来表达——或者，如我们在前一章所见，通过将 C# 属性应用于方法。当我们创建领域类型的实例来表示特定数据时，我们就创建了一个*领域对象*。领域模型通常是持久且长期存在的——实现这一点有很多不同的方法，但关系数据库仍然是最常见的选择。

简而言之，领域模型是应用程序中业务数据和流程的单一、权威定义。*持久化*的领域模型也是领域表示状态的权威定义。

领域模型方法解决了智能 UI 模式中出现的许多问题。我们的业务逻辑集中在一个地方——如果你需要操作模型中的数据或添加新的流程或规则，领域模型是应用程序中唯一需要修改的部分。

![图片](img/square.jpg) **提示** 将领域模型与 ASP.NET MVC 应用程序的其他部分分离的一种常见方法是将模型放在一个单独的 C# 程序集中。这样，你可以从应用程序的其他部分创建*对*领域模型的引用，但确保不存在反向引用。这在大型项目中尤其有用。我们在第 7 章开始构建的示例中使用了这种方法。



### MVC 的 ASP.NET 实现

在 MVC 中，控制器是 C# 类，通常派生自 `System.Web.Mvc.Controller` 类。从 `Controller` 派生的类中的每个 `public` 方法都称为*操作方法*，它通过 ASP.NET 路由系统与可配置的 URL 相关联。当请求发送到与操作方法关联的 URL 时，将执行控制器类中的语句，以便对域模型执行某些操作，然后选择要显示给客户端的视图。图 3-1 展示了控制器、模型和视图之间的交互。

![Image](img/9781430242369_Fig03-01.jpg)

*图 3-1. MVC 应用程序中的交互*

ASP.NET MVC 框架支持选择视图引擎。早期版本的 MVC 使用标准的 ASP.NET 视图引擎，该引擎使用 Web Forms 标记语法的精简版本来处理 `ASPX` 页面。MVC 3 引入了 Razor 视图引擎，该引擎在 MVC 4 中得到了改进，并使用完全不同的语法（在第 5 章中描述）。Visual Studio 为这两种视图引擎提供 IntelliSense 支持，使得注入和响应控制器提供的视图数据变得简单。

ASP.NET MVC 对域模型的实现没有任何限制。你可以使用常规的 C# 对象创建模型，并使用 .NET 支持的任何数据库、对象关系映射框架或其他数据工具来实现持久化。Visual Studio 在 MVC 项目模板中创建了一个 `/Models` 文件夹。这适用于简单的项目，但更复杂的应用程序倾向于在单独的 Visual Studio 项目中定义其域模型。我们将在本章后面讨论实现域模型。

### 将 MVC 与其他模式进行比较

当然，MVC 并不是唯一的软件架构模式——还有许多其他模式，其中一些非常流行，或者至少曾经非常流行。通过研究其他模式，我们可以学到很多关于 MVC 的知识。在以下部分中，我们简要描述了构建应用程序的不同方法，并将它们与 MVC 进行对比。其中一些模式是 MVC 主题的近似变体，而另一些则完全不同。

我们并不是说 MVC 是适用于所有情况的完美模式。我们都主张选择最佳方法来解决当前的问题。正如你将看到的，在某些情况下，我们认为一些竞争模式与 MVC 一样有用，甚至更好。我们鼓励你在选择模式时做出*明智*且*审慎*的选择。你正在阅读这本书的事实表明你已经对 MVC 模式有了一定的承诺，但我们认为始终保持尽可能广阔的视野总是有益的。

#### 理解智能 UI 模式

最常见的设计模式之一被称为*智能用户界面*（smart UI）。大多数程序员在其职业生涯的某个阶段都创建过智能 UI 应用程序——我们当然也不例外。如果你使用过 Windows Forms 或 ASP.NET Web Forms，那么你也创建过。

为了构建智能 UI 应用程序，开发人员构建用户界面——通常是通过将一组*组件*或*控件*拖放到设计图面或画布上。控件通过为按钮按下、按键、鼠标移动等发出事件来报告与用户的交互。开发人员添加代码以在一系列*事件处理程序*中响应这些事件——这些是当特定组件上发出特定事件时被调用的小代码块。这样做，我们最终会得到一个单体应用程序，如图 3-2 所示——处理用户界面和业务的代码完全混合在一起，没有任何关注点分离。定义数据输入可接受值、查询数据或修改用户帐户的代码最终分散成小块，通过预期事件的顺序耦合在一起。

![Image](img/9781430242369_Fig03-02.jpg)

*图 3-2. 智能 UI 模式*

这种设计的最大缺点是难以维护和扩展——将域模型和业务逻辑代码与用户界面代码混合会导致重复，其中相同的业务逻辑片段被复制粘贴以支持新添加的组件。找到所有重复部分并应用修复可能很困难；在复杂的智能 UI 应用程序中，添加新功能而不破坏现有功能几乎是不可能的。测试智能 UI 应用程序也可能很困难——唯一的方法是模拟用户交互，这远非理想，并且难以提供完整的测试覆盖。

在 MVC 的世界中，智能 UI 通常被称为*反模式*——一种应该不惜一切代价避免的东西。这种反感——至少部分地——源于人们在花费了职业生涯的一部分时间试图开发和维护智能 UI 应用程序之后，转而寻找 MVC 作为替代方案。这对我们来说当然也是如此；我们都带着那些漫长岁月的伤痕，但我们不会断然拒绝智能 UI 模式。智能 UI 模式并非一无是处，这种方法也有积极的方面。智能 UI 应用程序开发起来快速且容易——组件和设计工具的生产者投入了大量精力来使开发体验愉快，即使是最缺乏经验的程序员也能在短短几个小时内制作出看起来专业且功能合理的东西。

智能 UI 应用程序的最大弱点——可维护性——在小型开发工作中不会出现。如果你正在为一个小众群体制作一个简单的工具，智能 UI 应用程序可能是一个完美的解决方案。MVC 应用程序的额外复杂性根本没必要。

最后，智能 UI 非常适合用户界面原型设计——那些设计表面工具*真的*很好。如果你与客户坐在一起，想要捕获界面的外观和流程需求，智能 UI 工具可以是一种快速且响应迅速的方式来生成和测试不同的想法。

#### 理解模型-视图架构

在智能 UI 应用程序中，维护问题往往出现在业务逻辑领域，它最终会如此分散在整个应用程序中，以至于进行更改或添加功能成为一个令人担忧的过程。*模型-视图*架构在这方面提供了改进，它将业务逻辑提取到单独的域模型中。这样做时，数据、流程和规则都集中在应用程序的一个部分中，如图 3-3 所示。

![Image](img/9781430242369_Fig03-03.jpg)

*图 3-3. 模型-视图模式*

模型-视图架构比单体智能 UI 模式有了很大的改进——例如，它更容易维护。然而，出现了两个问题。第一个问题是，由于 UI 和域模型如此紧密地集成，对其中任何一个进行单元测试都可能很困难。第二个问题源于实践，而不是模式的定义。模型通常包含大量的数据访问代码——这并非必然，但通常如此——这意味着数据模型不仅包含业务数据、操作和规则。



##### 理解经典三层架构

为了解决模型-视图架构的问题，*三层*或*三层*模式将持久化代码从领域模型中分离出来，并将其放置在一个名为*数据访问层*（`DAL`）的新组件中。如图 3-4 所示。

![Image](img/9781430242369_Fig03-04.jpg)

*图 3-4\. 三层模式*

这是向前迈出的一大步。三层架构是业务应用程序中使用最广泛的模式——它对 UI 的实现方式没有限制，并且在不至于过于复杂的情况下提供了良好的关注点分离。而且，只要稍加注意，就可以创建出便于进行单元测试的 `DAL`。你可以看到经典三层应用程序与 MVC 模式之间的明显相似之处。区别在于，当 UI 层直接与点击事件驱动的 GUI 框架（例如 Windows Forms 或 ASP.NET Web Forms）耦合时，几乎不可能执行自动化单元测试。并且由于三层应用程序的 UI 部分可能非常复杂，因此存在大量无法进行严格测试的代码。

在最坏的情况下，三层模式在 UI 层缺乏强制性的约束，意味着许多此类应用程序最终会沦为伪装成三层架构的智能 UI 应用程序，实际上并没有真正的关注点分离。这会导致最糟糕的结果——一个无法测试、难以维护且过度复杂的应用程序。

##### 理解 MVC 的变体

我们已经探讨了 MVC 应用程序的核心设计原则，特别是它们如何应用于 ASP.NET MVC 实现。其他人对该模式的不同方面有不同的解读，并对其进行了补充、调整或以其他方式改编，以适应其项目的范围和主题。在接下来的章节中，我们将简要概述 MVC 主题的两种最流行的变体。理解这些变体对于使用 ASP.NET MVC 并非必需。我们包含这些信息是为了完整性，并且因为你可能在其他地方听说过这些变体。

###### 理解模型-视图-展示器模式

模型-视图-展示器（`MVP`）是 MVC 的一种变体，旨在更轻松地适应有状态的 GUI 平台，例如 Windows Forms 或 ASP.NET Web Forms——这是一次有价值的尝试，旨在获得智能 UI 模式的最佳方面，同时避免其通常带来的问题。

在这种模式中，展示器承担着与 MVC 控制器相同的职责——但它与有状态的视图有着更直接的关系，根据用户的输入和操作直接管理 UI 组件中显示的值。该模式有两种实现方式：

> *   *被动视图*实现，其中视图不包含任何逻辑——它只是一个 UI 控件的容器，由展示器直接操作。
> *   *监督控制器*实现，其中视图可能负责部分展示逻辑（例如数据绑定），并且被赋予了对领域模型中数据源的引用。

这两种方法的区别在于视图的智能程度。无论哪种方式，展示器都与 GUI 框架解耦，这使得展示器逻辑更简单，并且适合进行单元测试。

###### 理解模型-视图-视图模型模式

*模型-视图-视图模型*（`MVVM`）模式是 MVC 最新的变体。它起源于 2005 年，由当时正在开发后来成为 Windows Presentation Foundation（`WPF`）和 Silverlight 技术的微软团队提出。

在 `MVVM` 模式中，模型和视图的角色与它们在 MVC 中的角色相同。区别在于 `MVVM` 中*视图模型*的概念，它是用户界面的抽象表示——通常是一个 C# 类，它公开了要在 UI 中显示的数据的属性，以及可以从 UI 调用的数据操作。与 MVC 控制器不同，`MVVM` 视图模型并不知晓视图（或任何特定的 UI 技术）的存在。`MVVM` 视图使用 `WPF`/Silverlight 的*绑定*功能，将视图中控件公开的属性（如下拉菜单中的项目，或按下按钮的效果）与视图模型公开的属性进行双向关联。

`MVVM` 与 `WPF` 绑定紧密相关，因此它不是一个容易应用于其他平台的模式。

![Image](img/square.jpg) **提示**  MVC 也使用术语*视图模型*，但指的是一个简单的模型类，仅用于将数据从控制器传递到视图。我们将视图模型与领域模型区分开来，领域模型是数据、操作和规则的复杂表示。

### 应用领域驱动开发

我们已经描述了*领域模型*如何在你的应用程序中表示现实世界，包含你的对象、过程和规则的表示。领域模型是 MVC 应用程序的核心——其他一切，包括视图和控制器，都只是与领域模型交互的手段。

ASP.NET MVC 并不规定用于领域模型的技术。你可以自由选择任何能与 .NET Framework 互操作的技术——而且选择很多。然而，ASP.NET MVC 确实提供了基础设施和约定，以帮助将领域模型中的类与控制器、视图以及 MVC 框架本身连接起来。有三个关键特性：

> *   *模型绑定*是一个基于约定的特性，它使用传入的数据（通常来自 HTML 表单提交）自动填充模型对象。
> *   *模型元数据*允许你向框架描述模型类的含义。例如，你可以提供其属性的人类可读描述，或给出关于它们应如何显示的提示。然后，MVC 框架可以自动为你的模型类在视图中渲染显示或编辑 UI。
> *   *验证*，在模型绑定期间执行，并应用可以定义为元数据的规则。

我们在第 2 章构建第一个 MVC 应用程序时简要提到了模型绑定和验证——我们将在第 22 章和第 23 章中再次讨论这些主题并进行更深入的研究。目前，我们将暂时搁置 ASP.NET 对 MVC 的实现，并将领域建模本身视为一项活动。我们将使用 .NET 和 SQL Server，并运用*领域驱动开发*（`DDD`）领域中的一些核心技术，来创建一个简单的领域模型。



#### 对示例领域进行建模

你可能已经体验过集思广益构建领域模型的过程。这通常涉及开发人员、业务专家，以及大量的咖啡、饼干和白板笔。过了一段时间，房间里的人们会达成共识，领域模型的初稿便应运而生。（我们在此略过了那些似乎在此阶段不可避免的、长达数小时的分歧与争论。简而言之，开发人员最初会对业务专家提出的、仿佛直接取自科幻小说的功能要求投以怀疑的目光；而业务专家则会对应用程序的时间和成本估算与 NASA 登陆火星所需相当表示惊讶和担忧。咖啡对于化解此类僵局至关重要——最终，每个人的膀胱都涨得满满当当，为了结束会议，大家会取得进展并达成妥协。）

你最终可能会得到类似于图 3-5 的结果，这是本示例的起点——一个拍卖应用的简单领域模型。

![图片](img/9781430242369_Fig03-05.jpg)

*图 3-5. 拍卖应用的初稿模型*

该模型包含一组`会员`，每个会员持有一组`出价`。每个`出价`针对一个`物品`，而每个`物品`可以包含来自不同`会员`的多个`出价`。

#### 通用语言

将领域模型实现为一个独立组件的一个关键好处是，你可以采用自己选择的语言和术语。你应该努力为其对象、操作和关系找到术语，这些术语不仅对开发人员有意义，对业务专家也同样有意义。我们建议，当领域术语已经存在时，就采用它——例如，如果开发人员称之为*用户*和*角色*的概念在领域内被称为*代理*和*许可*，我们建议你在领域模型中采用后者的术语。

而在为领域专家没有术语的概念建模时，你应该就如何称呼它们达成共识，创建一种贯穿整个领域模型的通用语言。

开发人员倾向于使用代码语言——类名、数据库表名等等。业务专家不理解这些术语——他们也不应该需要理解。一个略懂技术的业务专家是危险的，因为他会不断根据自己对技术能力的理解来过滤需求——当这种情况发生时，你就无法真正理解业务需要什么。

这种方法也有助于避免应用程序中的过度泛化。程序员倾向于为每一种可能的业务现实建模，而不是为业务所需的特定现实建模。因此，在拍卖模型中，我们最终可能会用由*关系*连接的通用*资源*概念来替代*会员*和*物品*。当我们创建了一个不受限于匹配所建模领域的领域模型时，我们就失去了深入了解业务流程的机会——并且，在未来，我们最终会将业务流程的变化表示为优雅但过于抽象的元世界中的笨拙边界情况。约束不是限制——它们是洞察力，能将你的开发工作引向正确的方向。

通用语言与领域模型之间的联系不应是肤浅的——DDD 专家建议，对通用语言的任何更改都应导致模型的更改。如果你让模型与业务领域脱节，你实际上就创建了一种中间语言，用于从模型映射到领域——从长远来看，这会导致灾难。你会创造出一类能说两种语言的特殊人群，然后他们就会开始根据自己对两种语言的不完全理解来过滤需求。

#### 聚合与简化

图 3-5 为我们的领域模型提供了一个良好的起点，但它并未就如何使用 C# 和 SQL Server 实现该模型提供任何有用的指导。如果我们将一个`会员`加载到内存中，是否也应该加载她的`出价`以及与之关联的`物品`？如果是这样，我们是否需要加载这些物品的所有其他`出价`，以及发出这些出价的`会员`？当我们删除一个对象时，是否也应该删除相关对象——如果是，删除哪些？如果我们选择使用文档存储而非关系数据库来实现持久化，那么哪些对象集合代表一个文档？我们不知道，我们的领域模型也没有给出任何答案。

回答这些问题的 DDD 方式是将领域对象组织成称为*聚合*的组——图 3-6 展示了我们如何聚合拍卖领域模型中的对象。

![图片](img/9781430242369_Fig03-06.jpg)

*图 3-6. 带有聚合的拍卖领域模型*

一个聚合实体将多个领域模型对象组合在一起——有一个*根实体*用于标识整个聚合，它充当验证和持久化操作的“老板”。聚合在数据变更方面被视为一个单一单元，因此我们需要创建那些在领域模型上下文中具有意义的、代表关系的聚合，并创建与真实业务流程逻辑对应的操作——也就是说，我们需要通过将作为一组被更改的对象分组来创建聚合。

一个关键的 DDD 规则是，聚合特定实例外部的对象只能持有对根实体的持久引用，而不能持有对聚合内任何其他对象的引用（实际上，非根对象的身份仅在其聚合内需要是唯一的）。此规则强化了将聚合内的对象视为一个单一单元的概念。

在我们的示例中，`会员`和`物品`都是聚合根，而`出价`只能在作为其聚合根实体的`物品`的上下文中被访问。`出价`可以持有对`会员`（它们是根实体）的引用，但`会员`不能直接引用`出价`（因为它们不是根实体）。

聚合的好处之一是它简化了领域模型中对象之间的关系集——而且，这通常能提供对所建模领域本质的额外洞察。本质上，创建聚合约束了领域模型对象之间的关系，使其更接近于现实世界领域中存在的关系。清单 3-1 展示了我们的领域模型用 C# 表达时可能的样子。

*清单 3-1. C# 拍卖领域模型*

```
public class Member {
    public string LoginName { get; set; } // 唯一键
    public int ReputationPoints { get; set; }
}

public class Item {
    public int ItemID { get; private set; } // 唯一键
    public string Title { get; set; }
    public string Description { get; set; }
    public DateTime AuctionEndDate { get; set; }
    public IList<Bid> Bids { get; set; }
}

public class Bid {
    public Member Member { get; set; }
    public DateTime DatePlaced { get; set; }
    public decimal BidAmount { get; set; }
}
```

请注意，我们如何轻松地捕捉到了`出价`和`会员`之间关系的单向性。我们还能够对其他一些约束进行建模——例如，`出价`是不可变的（代表了拍卖中出价一旦做出便不能更改的常见惯例）。应用聚合使我们能够创建一个更有用、更准确的领域模型，并且我们能够轻松地用 C# 表示它。



#### 领域模型中的聚合

总体而言，聚合为领域模型增加了结构和准确性。它们使验证更容易应用（根实体负责验证聚合中所有对象的状态），并且是明显的持久化单元。而且，由于聚合本质上是领域模型的原子单元，它们也适合作为事务管理和数据库级联删除的单元。

另一方面，它们施加的限制有时可能显得人为——因为通常它们*确实*是人为的。聚合在文档数据库中自然产生，但它们并非 SQL Server 或大多数 ORM 工具的原生概念，因此要很好地实现它们，你的团队需要纪律和有效的沟通。

### 定义仓储

在某个阶段，我们需要为领域模型添加持久化功能——这通常通过关系型、对象或文档数据库来完成。持久化不是领域模型的一部分——在我们的关注点分离模式中，它是一个*独立的*或*正交的关注点*。这意味着我们不想将处理持久化的代码与定义领域模型的代码混在一起。

在领域模型和持久化系统之间强制分离的常用方法是定义*仓储*——这些是底层数据库（或文件存储或你选择的任何其他方式）的对象表示。领域模型不直接与数据库交互，而是调用仓储定义的方法，这些方法再调用数据库来存储和检索模型数据——这使我们能够将模型与持久化的实现隔离开来。

惯例是为每个聚合定义单独的数据模型，因为聚合是持久化的自然单元。例如，在我们的拍卖案例中，我们可能会创建两个仓储——一个用于`Members`，一个用于`Items`（注意，我们不需要为`Bids`创建仓储，因为它们将作为`Items`聚合的一部分被持久化）。清单 3-2 展示了这些仓储可能的定义方式。

*清单 3-2. Member 和 Item 领域类的 C# 仓储类*

```
public class MembersRepository {

    public void AddMember(Member member) {
        /* 实现我 */
    }
    public Member FetchByLoginName(string loginName) {
        /* 实现我 */ return null;
    }
    public void SubmitChanges() {
        /* 实现我 */
    }
}

public class ItemsRepository {

    public void AddItem(Item item) {
        /* 实现我 */
    }

    public Item FetchByID(int itemID) {
        /* 实现我 */  return null;
    }

    public IList<Item> ListItems(int pageSize, int pageIndex) {
        /* 实现我 */ return null;
    }
    public void SubmitChanges() {
        /* 实现我 */
    }
}
```

请注意，仓储只关心加载和保存数据——它们完全不包含领域逻辑。我们可以通过向每个方法添加执行相应持久化机制的存储和检索操作的语句来完成仓储类。在第 7 章中，我们将开始构建一个更复杂、更真实的 MVC 应用程序，并在此过程中向您展示如何使用 Entity Framework 来实现您的仓储。

### 构建松耦合组件

正如我们所说，MVC 模式最重要的特性之一是它实现了关注点分离。我们希望应用程序中的组件尽可能独立，并且尽可能减少它们之间的相互依赖关系。

在我们的理想情况下，每个组件对其他组件一无所知，并且仅通过抽象接口与应用程序的其他部分交互。这被称为*松耦合*，它使测试和修改我们的应用程序变得更加容易。

一个简单的例子有助于将问题置于上下文中。如果我们正在编写一个名为`MyEmailSender`的组件来发送电子邮件，我们会实现一个定义发送电子邮件所需的所有公共函数的接口，我们将其命名为`IEmailSender`。

我们应用程序中任何其他需要发送电子邮件的组件——比如一个名为`PasswordResetHelper`的密码重置辅助类——可以通过仅引用该接口中的方法来发送电子邮件。`PasswordResetHelper`和`MyEmailSender`之间没有直接依赖关系，如图 3-7 所示。

![图片](img/9781430242369_Fig03-07.jpg)

*图 3-7. 使用接口解耦组件*

通过引入`IEmailSender`，我们确保了`PasswordResetHelp`和`MyEmailSender`之间没有直接依赖关系。我们可以将`MyEmailSender`替换为另一个电子邮件提供商，甚至可以使用模拟实现进行测试。我们将在第 6 章中回到模拟实现的主题。

![图片](img/square.jpg) **注意** 并非每个关系都需要使用接口进行解耦。这个决定实际上取决于应用程序的复杂程度、需要什么样的测试以及长期维护的可能性。例如，在一个小型简单的 ASP.NET MVC 应用程序中，我们可能选择不解耦控制器和领域模型。



#### 使用依赖注入

接口帮助我们解耦组件，但我们仍面临一个问题——C# 没有提供内置的方式来轻松创建实现接口的对象，除非直接实例化具体组件。最终我们得到了清单 3-3 中的代码。

*清单 3-3\. 实例化具体类以获取接口实现*

```
public class PasswordResetHelper {
    public void ResetPassword() {
        IEmailSender mySender = new MyEmailSender();
        //...调用接口方法配置电子邮件详情...
        mySender.SendEmail();
    }
}
```

我们只完成了松耦合组件的一部分工作——`PasswordResetHelper` 类通过 `IEmailSender` 接口配置和发送电子邮件，但为了创建实现该接口的对象，它不得不创建 `MyEmailSender` 的实例。

情况反而变得更糟了——现在 `PasswordResetHelper` 依赖于 `IEmailSender` 和 `MyEmailSender`，如图 3-8 所示。

![Image](img/9781430242369_Fig03-08.jpg)

*图 3-8\. 最终仍然紧密耦合的组件*

我们需要一种方法，能够获取实现给定接口的对象，而无需直接创建实现对象。这个问题的解决方案称为*依赖注入*（DI），也称为*控制反转*（IoC）。

DI 是一种设计模式，它完善了我们通过向简单示例添加 `IEmailSender` 接口而开始的松耦合过程。在描述 DI 时，你可能会疑惑这有什么大惊小怪的，但请耐心听我们解释——这是一个重要概念，对有效的 MVC 开发至关重要。

DI 模式包含两个部分。第一部分是，我们从组件（此处为 `PasswordResetHelper`）中移除对具体类的所有依赖。我们通过将所需接口的实现传递给类构造函数来实现这一点，如清单 3-4 所示。

*清单 3-4\. 从 PasswordResetHelper 类中移除依赖*

```
public class PasswordResetHelper {
    private IEmailSender emailSender;

    public PasswordResetHelper(IEmailSender emailSenderParam) {
        emailSender = emailSenderParam;
    }

    public void ResetPassword() {
        // ...调用接口方法配置电子邮件详情...
        emailSender.SendEmail();
    }
}
```

我们已经打破了 `PasswordResetHelper` 和 `MyEmailSender` 之间的依赖关系——`PasswordResetHelper` 构造函数要求传入一个实现 `IEmailSender` 接口的对象，但它不知道也不关心该对象是什么，并且不再负责创建它。

这些依赖在运行时被注入到 `PasswordResetHelper` 中——也就是说，在实例化过程中，会创建某个实现 `IEmailSender` 接口的类的实例，并将其传递给 `PasswordResetHelper` 构造函数。`PasswordResetHelper` 与任何实现它所依赖接口的类之间不存在编译时依赖。

![Image](img/square.jpg) **注意**   `PasswordResetHelper` 类要求通过其构造函数注入依赖——这被称为*构造函数注入*。我们也可以允许通过公共属性注入依赖，这被称为*设置器注入*。

由于依赖在运行时处理，我们可以在运行应用程序时决定使用哪些接口实现——我们可以选择不同的电子邮件提供商，或者注入一个模拟实现用于测试。我们实现了在图 3-8 中所追求的依赖关系。

#### 一个特定于 MVC 的 DI 示例

让我们回到之前创建的拍卖领域模型，并对其应用 DI。目标是创建一个控制器类，我们将其命名为 `AdminController`，它使用仓库 `MembersRepository` 进行持久化，同时避免 `AdminController` 和 `MembersRepository` 之间的直接耦合。我们将首先定义一个接口来解耦这两个类——我们将其命名为 `IMembersRepository`——并修改 `MembersRepository` 类以实现该接口，如清单 3-5 所示。

*清单 3-5\. IMembersRepository 接口*

```
public interface IMembersRepository {

    void AddMember(Member member);
    Member FetchByLoginName(string loginName);
    void SubmitChanges();
}

public class MembersRepository : IMembersRepository {
    public void AddMember(Member member) {
        /* 实现我 */
    }

    public Member FetchByLoginName(string loginName) {
        /* 实现我 */
    }

    public void SubmitChanges() {
        /* 实现我 */
    }
}
```

现在我们可以编写一个依赖于 `IMembersRepository` 接口的控制器类，如清单 3-6 所示。

*清单 3-6\. AdminController 类*

```
public class AdminController : Controller {
    IMembersRepository membersRepository;

    public AdminController(IMembersRepository repositoryParam) {
        membersRepository = repositoryParam;
    }

    public ActionResult ChangeLoginName(string oldLoginParam, string newLoginParam) {
        Member member = membersRepository.FetchByLoginName(oldLoginParam);
        member.LoginName = newLoginParam;
        membersRepository.SubmitChanges();
        // ... 现在渲染某个视图
        return View();
    }
}
```

`AdminController` 类要求将 `IMembersRepository` 接口的实现作为构造函数参数传入——这将在运行时被注入，使得 `AdminController` 能够操作实现该接口的类的实例，而无需与该实现耦合。



#### 使用依赖注入容器

我们已经解决了依赖问题——我们将在运行时将依赖项注入到类的构造函数中。但我们还有一个问题需要解决：如何在不于应用程序的其他地方创建依赖关系的情况下，实例化接口的具体实现？

答案是依赖注入容器，也称为 IoC 容器。这个组件充当了像 `PasswordResetHelper` 这样的类所要求的依赖项（例如 `MyEmailSender`）与这些依赖项的具体实现之间的中介。

我们将应用程序使用的一组接口或抽象类型注册到 DI 容器中，并告诉它应该实例化哪些具体类来满足依赖关系。因此，我们会将 `IEmailSender` 接口注册到容器中，并指定每当需要 `IEmailSender` 的实现时，都应创建一个 `MyEmailSender` 的实例。每当我们需要一个 `IEmailSender`（例如，为了创建 `PasswordResetHelper` 的实例）时，我们就向 DI 容器请求，容器会返回我们注册为该接口默认具体实现的类的实例——在本例中，就是 `MyEmailSender`。

我们不需要自己创建 DI 容器——有一些优秀的开源且免费许可的实现可供使用。我们喜欢的一个叫做 Ninject，你可以在 [`www.ninject.org`](http://www.ninject.org) 获取详细信息。我们将在第 6 章中向你介绍如何使用 Ninject。

![图片](img/square.jpg) **提示** 微软创建了自己的 DI 容器，名为 Unity。然而，我们将使用 Ninject，因为我们喜欢它，并且它展示了在使用 MVC 时混合搭配工具的能力。如果你想了解更多关于 Unity 的信息，请访问 [`unity.codeplex.com`](http://unity.codeplex.com)。

DI 容器的角色可能看起来简单且微不足道，但事实并非如此。一个优秀的 DI 容器，例如 Ninject，拥有一些非常巧妙的功能：

> * *依赖链解析*：如果你请求一个自身也有依赖项（例如，构造函数参数）的组件，容器也会满足这些依赖项。因此，如果 `MyEmailSender` 类的构造函数需要一个 `INetworkTransport` 接口的实现，DI 容器将实例化该接口的默认实现，将其传递给 `MyEmailSender` 的构造函数，并将结果作为 `IEmailSender` 的默认实现返回。
> * *对象生命周期管理*：如果你多次请求同一个组件，是每次都获取同一个实例，还是每次都获取一个全新的实例？一个优秀的 DI 容器允许你配置组件的生命周期，让你从预定义的选项中进行选择，包括 *单例*（每次都是同一个实例）、*瞬态*（每次都是新实例）、*每线程实例*、*每 HTTP 请求实例*、*来自对象池的实例* 等等。
> * *构造函数参数值的配置*：例如，如果我们的 `INetworkTransport` 接口实现的构造函数需要一个名为 `serverName` 的字符串，你应该能够在 DI 容器配置中为其设置一个值。这是一个粗糙但简单的配置系统，消除了代码中传递连接字符串、服务器地址等的需要。

你可能会想自己编写一个 DI 容器。我们认为，如果你有时间消磨，并且想深入了解 C# 和 .NET 反射，那将是一个很棒的实验项目。然而，如果你想要一个用于生产环境 MVC 应用程序的 DI 容器，我们建议你使用一个成熟的 DI 容器，例如 Ninject。

### 自动化测试入门

ASP.NET MVC 框架的设计目标之一就是尽可能简化自动化测试的设置，并支持诸如测试驱动开发（TDD）之类的开发方法论，我们将在本章后面解释这一点。ASP.NET MVC 为自动化测试提供了理想的平台，而 Visual Studio 也拥有一些出色的测试功能——两者结合使得设计和运行测试变得简单易行。

广义上讲，当今的 Web 应用程序开发者主要关注两种自动化测试。第一种是*单元测试*，这是一种在隔离于应用程序其余部分的情况下，指定和验证单个类（或其他小代码单元）行为的方法。第二种是*集成测试*，这是一种指定和验证多个组件协同工作（直至并包括整个 Web 应用程序）行为的方法。

这两种测试在 Web 应用程序中都非常有价值。单元测试易于创建和运行，在处理算法、业务逻辑或其他后端基础设施时，其精确性非常出色。

集成测试的价值在于，它可以模拟用户与 UI 的交互方式，并且可以覆盖应用程序使用的整个技术栈，包括 Web 服务器和数据库。集成测试通常更擅长检测旧功能中出现的新错误；这被称为*回归测试*。



#### 理解单元测试

在 .NET 世界中，你需要在 Visual Studio 解决方案中创建一个独立的测试项目，用于存放*测试夹具*。当你首次添加单元测试时，会创建此项目；或者在使用 MVC 项目模板时，它会自动设置好。*测试夹具*是一个 C# 类，它定义了一组测试方法——每个要验证的行为对应一个方法。一个测试项目可以包含多个测试夹具类。

![图片](img/square.jpg) **注意** 我们将在第 6 章中向你展示如何创建测试项目并用单元测试填充它。本章的目标仅仅是介绍单元测试的概念，并让你了解测试夹具的样子及其使用方法。

代码清单 3-7 包含了一个示例测试夹具，用于测试我们在代码清单 3-6 中定义的 `AdminContoller.ChangeLoginName` 方法的行为。

*代码清单 3-7\. 一个示例测试夹具*

```
[TestClass]
public class AdminControllerTest {

    [TestMethod]
    public void CanChangeLoginName() {

        // 准备（设置场景）
        Member bob = new Member() { LoginName = "Bob" };
        FakeMembersRepository repositoryParam = new FakeMembersRepository();
        repositoryParam.Members.Add(bob);
        AdminController target = new AdminController(repositoryParam);
        string oldLoginParam = bob.LoginName;
        string newLoginParam = "Anastasia";

        // 执行（尝试操作）
        target.ChangeLoginName(oldLoginParam, newLoginParam);

        // 断言（验证结果）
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

测试夹具是 `CanChangeLoginName` 方法。请注意，该方法使用了 `TestMethod` 特性进行修饰，并且它所属的类（名为 `AdminControllerTest`）使用了 `TestClass` 特性进行修饰——Visual Studio 正是通过这种方式找到测试夹具的。

`CanChangeLoginName` 方法遵循一种称为*准备/执行/断言*（A/A/A）的模式。*准备*指的是设置测试的条件，*执行*指的是执行测试，而*断言*指的是验证结果是否符合预期。保持单元测试方法结构的一致性，能让它们更易于阅读——当你的项目包含数百个单元测试时，你会体会到这一点。

代码清单 3-7 中的测试夹具使用了 `IMembersRepository` 接口的一个特定于测试的假实现，来模拟一个特定条件——在本例中，是仓库中只有一个名为 `Bob` 的成员的情况。创建假仓库和 `Member` 对象是在测试的*准备*部分完成的。

接下来，调用被测试的方法——`AdminController.ChangeLoginName`。这是测试的*执行*部分。最后，我们使用一对 `Assert` 调用来检查结果（这是测试的*断言*部分）。我们通过 Visual Studio 的 `Test` 菜单运行测试，并在测试执行时获得可视化的反馈，如图 3-9 所示。

![图片](img/9781430242369_Fig03-09.jpg)

*图 3-9\. 单元测试进度的可视化反馈*

如果测试夹具运行过程中没有抛出任何未处理的异常，并且所有 `Assert` 语句都顺利通过，那么 `Test Results` 窗口会显示绿灯——否则，你会看到红灯以及出错的详细信息。

![图片](img/square.jpg) **注意** 你可以看到我们使用 DI 如何帮助了单元测试。我们能够创建仓库的假实现，并将其注入到控制器中，从而创建一个非常具体的场景。我们是 DI 的忠实粉丝，这也是原因之一。

我们似乎费了很大劲来测试一个简单的方法，但要测试更复杂的东西，并不需要多写太多代码。如果你发现自己想跳过像这样的小测试，请考虑一下：像这样的测试夹具有助于发现那些有时可能隐藏在更复杂测试中的 bug。

随着我们阅读本书的深入，你会看到更复杂、更简洁的测试示例——我们可以做的一项改进是，通过使用*模拟工具*来消除像 `FakeMembersRepository` 这样特定于测试的假类——我们将在第 6 章中向你展示如何做到这一点。



#### 使用 TDD 与红-绿-重构工作流

通过测试驱动开发（TDD），你可以利用单元测试来辅助设计代码。如果你习惯于在完成编码后才进行测试，这个概念可能会显得有些奇特，但这种方法其实非常有道理。其核心是一种被称为“红-绿-重构”的开发工作流。它的工作方式如下：

> *   确定你需要为应用程序添加一个新功能或新方法。
> *   编写用于验证新功能行为的测试。
> *   运行测试，得到红灯（失败）结果。
> *   编写实现新功能的代码。
> *   再次运行测试并修正代码，直到得到绿灯（通过）结果。
> *   如有需要，对代码进行重构——例如，重新组织语句、重命名变量等。
> *   运行测试以确认你的修改没有改变新增功能的行为。

每添加一个功能，都要重复这个工作流。让我们通过一个示例来了解它的运作方式。假设我们想要实现的行为是：能够为某个物品添加一个出价，但前提是该出价必须高于该物品的所有先前出价。首先，我们将在 `Item` 类中添加一个存根方法，如代码清单 3-8 所示。

*代码清单 3-8\. 向 Item 类添加存根方法*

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

很明显，用粗体显示的 `AddBid` 方法并未展示出所需的行为，但不要因此停下脚步——TDD 的关键在于*在*实现功能*之前*测试正确的行为。我们将针对我们试图实现的行为的三个不同方面进行测试：

> *   当没有出价时，可以添加任何出价。
> *   当存在已有出价时，可以添加一个更高的出价。
> *   当存在已有出价时，不能添加一个更低的出价。

为此，我们创建了三个测试方法，如代码清单 3-9 所示。

*代码清单 3-9\. 三个测试装置*

```
[TestMethod()]
public void CanAddBid() {

    // Arrange - 设置场景
    Item target = new Item();
    Member memberParam = new Member();
    Decimal amountParam = 150M;

    // Act - 执行测试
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

你可以看到，我们为我们期望的每个行为都创建了一个单元测试。这些测试方法遵循“安排/执行/断言”模式来创建、测试和验证整体行为的一个方面。`CannotAddLowerBid` 方法的方法体中没有断言部分，因为成功的测试意味着抛出了异常，我们通过在测试方法上应用 `ExpectedException` 属性来断言这一点。

![Image](img/square.jpg) **注意** 请注意，我们在 `CannotAddLowerBid` 单元测试方法中执行的测试将如何塑造我们对 `AddBid` 方法的实现。我们通过确保抛出一个异常，并且该异常是 `System.InvalidOperationException` 的实例来验证测试结果。在编写代码之前编写单元测试可以帮助你在陷入实现细节之前，思考应该如何表达不同类型的结果。

正如我们所料，当我们运行这些测试时，它们全部失败，如图 3-10 所示。

![Image](img/9781430242369_Fig03-10.jpg)

*图 3-10\. 首次运行单元测试*

现在，我们可以实现 `AddBid` 方法的第一个版本，如代码清单 3-10 所示。

*代码清单 3-10\. 实现 AddBid 方法*

```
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

我们向 `Item` 类添加了 `AddBid` 方法的初始实现。我们还添加了一个简单的构造函数，以便我们可以创建 `Item` 的实例，并确保 `Bid` 对象的集合被正确初始化。再次运行单元测试，结果有所改善，如图 3-11 所示。

![Image](img/9781430242369_Fig03-11.jpg)

*图 3-11\. 针对初始实现运行单元测试*

三个单元测试中有两个通过了。失败的是 `CannotAddLowerBid`——我们没有添加任何检查来确保出价高于该物品的先前出价。我们必须修改我们的实现，加入这个逻辑，如代码清单 3-11 所示。

*代码清单 3-11\. 改进 AddBid 方法的实现*

```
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
                throw new InvalidOperationException("Bid amount too low");
            }
        }
    }
}
```



可以看到，我们以这样一种方式表达了错误条件，使其满足我们在开始编码之前编写的单元测试——也就是说，当收到的出价过低时，我们会抛出一个 `InvalidOperationException`。

![图片](img/square.jpg) **注意**    我们使用了语言集成查询（LINQ）功能来检查出价是否有效。如果你不熟悉 LINQ 或我们使用的 lambda 表达式（`=>` 符号），请不要担心——我们将在第 6 章中向你介绍对 MVC 开发至关重要的 C# 特性。

每次我们更改 `AddBid` 方法的实现时，都会再次运行单元测试——结果如图 3-12 所示。

![图片](img/9781430242369_Fig03-12.jpg)

*图 3-12\. 成功的单元测试结果*

成功了！我们已经实现了新功能，使其通过了所有单元测试。最后一步是花点时间，确保我们的测试确实覆盖了我们正在实现的行为或功能的各个方面。如果是这样，我们就完成了。如果不是，那么我们就添加更多测试并重复这个循环——我们会一直进行下去，直到我们确信拥有了一套全面的测试，并且实现能够通过所有测试。

这个循环就是 TDD 的精髓。作为一种开发风格，它有很多值得推荐之处——尤其是因为它能让程序员在开始编码*之前*就思考一个变更或增强应该如何表现。你始终有一个清晰的终点在望，并且有一种方法可以检查你是否达到了目标。而且，如果你有覆盖应用程序其余部分的单元测试，你就可以确信你的添加没有改变其他部分的行为。

**接受单元测试的信仰**

如果你目前没有对代码进行单元测试，你可能会觉得这个过程既笨拙又具有破坏性——更多的输入、更多的测试、更多的迭代。如果你*确实*进行了单元测试，你已经知道它带来的巨大不同——更少的错误、设计更好的软件，以及在进行更改时更少的意外。

从不测试者转变为测试者可能很艰难——这意味着要养成一个新习惯，并坚持足够长的时间才能获得好处。我们最初几次尝试拥抱测试都失败了，因为截止日期发生了意外的变动——在时间紧迫时，很难说服自己去做那些感觉像是额外工作的事情是值得的。

我们两人都已成为单元测试的拥护者，并坚信这是一种出色的开发风格。如果你以前从未尝试过单元测试——或者尝试过但放弃了——那么 ASP.NET MVC 是采用单元测试的理想候选。微软团队通过将关键类与底层技术分离，使得单元测试变得异常简单，这意味着我们可以创建关键特性的模拟实现，并测试那些否则极难复制的边界情况。在本书中，我们将向你展示 MVC 应用程序单元测试的示例。我们鼓励你跟随学习并亲自尝试单元测试。

#### 理解集成测试

对于 Web 应用程序，最常见的集成测试方法是 *UI 自动化*，这意味着模拟或自动化 Web 浏览器，通过重现用户会执行的操作（例如按下按钮、点击链接和提交表单）来运行应用程序的整个技术栈。

对于 .NET 开发者来说，两个最著名的开源浏览器自动化选项是：

> *   *Selenium RC* ([`http://seleniumhq.org/`](http://seleniumhq.org/))，它由一个 Java“服务器”应用程序组成，可以向 Internet Explorer、Firefox、Safari 或 Opera 发送自动化命令，此外还有针对 .NET、Python、Ruby 等多种语言的客户端，因此你可以用自己选择的语言编写测试脚本。Selenium 功能强大且成熟；它唯一的缺点是你必须运行它的 Java 服务器。
> *   *WatiN* ([`http://watin.org`](http://watin.org))，一个可以向 Internet Explorer 或 Firefox 发送自动化命令的 .NET 库。它的 API 不如 Selenium 强大，但能轻松处理大多数常见场景，并且易于设置——你只需要引用一个 DLL。

集成测试是单元测试的理想补充。虽然单元测试非常适合在服务器端验证单个组件的行为，但集成测试允许你创建以客户端为中心的测试，重现用户的操作。因此，它可以突出显示组件之间交互产生的问题——因此得名*集成*测试。而且，由于 Web 应用程序的集成测试是通过浏览器完成的，你可以测试 JavaScript 行为是否按预期工作——这在单元测试中是非常困难的。

当然也有一些缺点——集成测试需要更多时间。创建测试需要更长时间，执行测试也需要更长时间。而且集成测试可能很脆弱——例如，如果你更改了测试中检查的元素的 `id` 属性，测试可能会（并且通常会）失败。

由于需要额外的时间和精力，集成测试通常是在关键项目里程碑时进行——也许是在每周源代码签入之后，或者当主要功能模块完成时。集成测试与单元测试同样有用，并且它可以突出显示单元测试无法发现的问题。设置和运行集成测试所需的时间是值得的，我们鼓励你将其添加到你的开发流程中。

我们不会在本书中深入探讨集成测试。这不是因为我们认为它没用——它很有用，这也是我们敦促你将其添加到流程中的原因——而是因为它超出了本书的重点范围。ASP.NET MVC 框架是专门为使单元测试变得简单容易而设计的，我们需要包含单元测试，以便让你充分了解如何构建一个好的 MVC 应用程序。集成测试是一门独立的艺术，在任何 Web 应用程序上执行集成测试时适用的原则，对于 MVC 也同样适用。

### 总结

在本章中，我们向你介绍了 MVC 架构模式，并将其与你之前可能见过或听说过的其他模式进行了比较。我们讨论了领域模型的重要性，并创建了一个简单的示例。我们还介绍了依赖注入，它使我们能够解耦组件，从而在应用程序的各个部分之间实施严格的分离。我们演示了一些简单的单元测试，并看到了解耦组件和依赖注入如何使单元测试变得简单容易。在此过程中，我们展示了我们对测试驱动开发的热情，并展示了我们如何在编写应用程序代码之前编写单元测试。最后，我们简要介绍了集成测试，并将其与单元测试进行了比较。

## 第 4 章

![图片](img/3squ.jpg)

## 核心语言特性

C# 是一种功能丰富的语言，并非所有程序员都熟悉我们将在本书中依赖的所有特性。在本章中，我们将介绍一个优秀的 MVC 程序员需要了解的 C# 语言特性。

我们只对每个特性提供简短总结。如果你想更深入地了解 C# 或 LINQ，Adam 的三本书可能会引起你的兴趣。要获得 C# 的完整指南，请尝试 *Introducing Visual C#*；要深入了解 LINQ，请查阅 *Pro LINQ in C#*；要详细了解 .NET 对异步编程的支持，请参阅 *Pro .Net Parallel Programming in C#*。所有这些书籍均由 Apress 出版。



### 创建示例项目

为了演示本书这部分内容中的语言特性，我们创建了一个名为 `LanguageFeatures` 的新 Visual Studio `ASP.NET MVC 4 Web Application` 项目，并选择了 `Empty` 模板选项。这些特性并非 MVC 所独有，但 Visual Studio Express 2012 for Web 不支持创建可向控制台写入输出的项目，因此如果你想跟着示例操作，就必须创建一个 MVC 应用。

我们需要一个简单的控制器来演示这些语言特性，因此我们使用第 2 章中介绍的方法，在 `Controllers` 文件夹中创建了 `HomeController.cs` 文件。你可以在代码清单 4-1 中看到 `Home` 控制器的初始内容。

*代码清单 4-1\. Home 控制器的初始内容*

```
using LanguageFeatures.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "Navigate to a URL to show an example";
        }
    }
}
```

我们将为每个示例创建操作方法，因此 `Index` 操作方法的结果是一条基本消息，以保持项目简洁。为了显示操作方法的结果，我们在 `Views/Home` 文件夹中添加了一个名为 `Result.cshtml` 的视图。你可以在代码清单 4-2 中看到该视图文件的内容。

*代码清单 4-2\. Result 视图文件的内容*

```
@model String

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Result</title>
</head>
<body>
    <div>
        @Model        
    </div>
</body>
</html>
```

你可以看到这是一个强类型视图，其模型类型为 `String`——这些示例并不复杂，我们可以轻松地将结果表示为简单的字符串。

### 使用自动实现的属性

C# 的属性特性允许你以将数据与其设置和检索方式解耦的方式，从类中公开一段数据。代码清单 4-3 包含一个名为 `Product` 的类中的简单示例，我们已将其添加到 `LanguageFeatures` 项目的 `Models` 文件夹中。

*代码清单 4-3\. 定义属性*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace LanguageFeatures.Models {
    public class Product {
        private string name;

        public string Name {
            get { return name; }
            set { name = value; }
        }
    }
}
```

名为 `Name` 的属性以粗体显示。`get` 代码块（称为 *getter*）中的语句在读取属性值时执行，而 `set` 代码块中的语句在给属性赋值时执行（特殊变量 `value` 表示所赋的值）。其他类可以像使用字段一样使用属性，如代码清单 4-4 所示，该清单展示了我们添加到 Home 控制器中的 `AutoProperty` 操作方法。

*代码清单 4-4\. 使用属性*

```
using LanguageFeatures.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "Navigate to a URL to show an example";
        }

        public ViewResult AutoProperty() {
            // 创建一个新的 Product 对象
            Product myProduct = new Product();

            // 设置属性值
            myProduct.Name = "Kayak";

            // 获取属性值
            string productName = myProduct.Name;

            // 生成视图
            return View("Result",  
                (object)String.Format("Product name: {0}", productName));
        }
    }
}
```

你可以看到，属性的读取和设置就像普通字段一样。使用属性比使用字段更可取，因为你可以更改 get 和 set 块中的语句，而无需更改所有依赖于该属性的类。

![Image](img/square.jpg) **提示**     你可能注意到，在代码清单 4 中，我们将 `View` 方法的第二个参数强制转换为 `object`。这是因为 `View` 方法有一个重载接受两个 `String` 参数，其含义与接受一个 `String` 和一个 `object` 的重载不同。为了避免调用错误的重载，我们显式地强制转换了第二个参数。我们将在第 18 章中回到 `View` 方法及其所有重载的讨论。

你可以通过启动项目并导航到 `/Home/AutoProperty`（该路径指向 `AutoProperty` 操作方法，并且将是本章测试每个示例的模式）来查看此示例的效果。因为我们只从操作方法向视图传递了一个字符串，所以我们将以文本形式向你展示结果，而不是屏幕截图。以下是访问代码清单 4 中操作方法的结果：

* * *

`Product name: Kayak`

* * *

一切顺利，但当一个类有大量属性，且所有这些属性都作为访问字段的中介时，就会变得繁琐。最终我们会得到一些不必要的冗长代码，如代码清单 4-5 所示，该清单展示了这些属性在 `Product.cs` 文件中的样子。

*代码清单 4-5\. 冗长的属性定义*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace LanguageFeatures.Models {

    public class Product {
        private int productID;
        private string name;
        private string description;
        private decimal price;
        private string category;
```



```csharp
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

//...and so on...
```

我们想要属性的灵活性，但目前不需要自定义的 getter 和 setter。解决方案是使用*自动实现的属性*，也称为*自动属性*。通过自动属性，你可以创建字段支持属性的模式，而无需定义字段或指定 getter 和 setter 中的代码，如清单 4-6 所示。

*清单 4-6\. 使用自动实现的属性*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace LanguageFeatures.Models {

    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

使用自动属性时需要注意几点。第一，我们不需要定义 getter 和 setter 的主体。第二，我们不需要定义属性所支持的字段。当我们构建类时，这两项工作都由 C# 编译器为我们完成。使用自动属性与使用常规属性没有区别；清单 4-4 中操作方法内的代码无需任何修改即可运行。

通过使用自动属性，我们节省了输入量，创建了更易读的代码，同时仍然保留了属性所提供的灵活性。如果将来某天我们需要更改属性的实现方式，我们可以再回到常规属性格式。假设我们需要更改 `Name` 属性的组合方式，如清单 4-7 所示。

*清单 4-7\. 从自动属性回退到常规属性*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace LanguageFeatures.Models {

    public class Product {
        private string name;

        public int ProductID { get; set; }

        public string Name {
            get {
                return ProductID + name;
            }
            set {
                name = value;
            }
        }

        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

![Image](img/square.jpg) **注意**   请注意，我们必须同时实现 getter 和 setter 才能回到常规属性。C# 不支持在单个属性中混合使用自动样式和常规样式的 getter 和 setter。

### 使用对象和集合初始化器

另一项繁琐的编程任务是构造一个新对象，然后为属性赋值，如清单 4-8 所示，该清单展示了在 `Home` 控制器中添加一个 `CreateProduct` 操作方法。

*清单 4-8\. 构造并初始化一个带属性的对象*

```csharp
using LanguageFeatures.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "Navigate to a URL to show an example";
        }

        public ViewResult AutoProperty() {
            // ...为简洁起见省略了语句...
        }

        public ViewResult CreateProduct() {

            // 创建一个新的 Product 对象
            Product myProduct = new Product();

            // 设置属性值
            myProduct.ProductID = 100;
            myProduct.Name = "Kayak";
            myProduct.Description = "A boat for one person";
            myProduct.Price = 275M;
            myProduct.Category = "Watersports";

            return View("Result",
                (object)String.Format("Category: {0}", myProduct.Category));
        }
    }
}
```

我们必须经过三个阶段来创建一个 `Product` 对象并生成结果：创建对象、设置参数值，然后调用 `View` 方法以便通过视图显示结果。幸运的是，我们可以使用*对象初始化器*功能，它允许我们在一个步骤中创建并填充 `Product` 实例，如清单 4-9 所示。

*清单 4-9\. 使用对象初始化器功能*

```csharp
...
public ViewResult CreateProduct() {

    // 创建并填充一个新的 Product 对象
    Product myProduct = new Product {
        ProductID = 100, Name = "Kayak",
        Description = "A boat for one person",
        Price = 275M, Category = "Watersports"
    };

    return View("Result",
        (object)String.Format("Category: {0}", myProduct.Category));
}
...
```

在 `Product` 名称调用后的花括号（`{}`）构成了*初始化器*，我们用它来在构造过程中为参数提供值。同样的功能还允许我们在构造过程中初始化集合和数组的内容，如清单 4-10 所示。

*清单 4-10\. 初始化集合和数组*

```csharp
using LanguageFeatures.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "Navigate to a URL to show an example";
        }

        // ...为简洁起见省略了其他操作方法...

        public ViewResult CreateCollection() {
            string[] stringArray = { "apple", "orange", "plum" };

            List<int> intList = new List<int> { 10, 20, 30, 40 };

            Dictionary<string, int> myDict = new Dictionary<string, int> {
                { "apple", 10 }, { "orange", 20 }, { "plum", 30 }
            };

            return View("Result", (object)stringArray[1]);
        }
    }
}
```

该清单演示了如何构造并初始化一个数组以及来自泛型集合库的两个类。这个功能是一种语法便利——它只是让 C# 使用起来更愉快，但没有任何其他影响或好处。



### 使用扩展方法

扩展方法是一种便捷的方式，用于向那些你不拥有所有权、因此无法直接修改的类添加方法。清单 4-11 展示了 `ShoppingCart` 类，我们将其添加到了 `Models` 文件夹中，它代表一个 `Product` 对象的集合。

*清单 4-11\. ShoppingCart 类*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace LanguageFeatures.Models {

    public class ShoppingCart {
        public List<Product> Products { get; set; }
    }
}
```

这是一个非常简单的类，作为 `Product` 对象 `List` 的包装器（本例中我们只需要一个基础类）。假设我们需要能够计算 `ShoppingCart` 类中 `Product` 对象的总价值，但我们无法修改该类本身，可能是因为它来自第三方，我们没有源代码。幸运的是，我们可以使用扩展方法来获得所需的功能。清单 4-12 展示了 `MyExtensionMethods` 类，我们也将其添加到了 `Models` 文件夹中。

*清单 4-12\. 定义扩展方法*

```
namespace LanguageFeatures.Models {

    public static class MyExtensionMethods {

        public static decimal TotalPrices(this ShoppingCart cartParam) {
            decimal total = 0;
            foreach (Product prod in cartParam.Products) {
                total += prod.Price;
            }
            return total;
        }
    }
}
```

第一个参数前面的 `this` 关键字将 `TotalPrices` 标记为扩展方法。第一个参数告诉 .NET 该扩展方法可以应用于哪个类——在我们的例子中是 `ShoppingCart`。我们可以通过 `cartParam` 参数来引用应用了该扩展方法的 `ShoppingCart` 实例。我们的方法枚举 `ShoppingCart` 中的 `Product`，并返回 `Product.Price` 属性的总和。清单 4-13 展示了我们如何在添加到 `Home` 控制器的一个名为 `UseExtension` 的新操作方法中应用扩展方法。

![Image](img/square.jpg) **注意**    扩展方法并不能让你突破类为其方法、字段和属性定义的访问规则。你可以通过扩展方法来扩展类的功能，但只能使用你本来就有权访问的类成员。

*清单 4-13\. 应用扩展方法*

```
using LanguageFeatures.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "Navigate to a URL to show an example";
        }

// ...为简洁起见，省略了其他操作方法...

        public ViewResult UseExtension() {
            // 创建并填充 ShoppingCart
            ShoppingCart cart = new ShoppingCart {
                Products = new List<Product> {
                    new Product {Name = "Kayak", Price = 275M},
                    new Product {Name = "Lifejacket", Price = 48.95M},
                    new Product {Name = "Soccer ball", Price = 19.50M},
                    new Product {Name = "Corner flag", Price = 34.95M}
                }
            };

            // 获取购物车中产品的总价值
            decimal cartTotal = cart.TotalPrices();

            return View("Result",
                (object)String.Format("Total: {0:c}", cartTotal));
        }
    }
}
```

关键语句是这一行：

```
...
decimal cartTotal = cart.TotalPrices();
...
```

如你所见，我们在 `ShoppingCart` 对象上调用了 `TotalPrices` 方法，就好像它是 `ShoppingCart` 类的一部分一样，尽管它完全是由另一个类定义的扩展方法。如果扩展类在当前类的范围内，即它们属于同一个命名空间，或者属于某个 `using` 语句所引用的命名空间，.NET 就会找到它们。以下是 `UseExtension` 操作方法的结果：

* * *

```
Total: $378.40
```

* * *



#### 将扩展方法应用于接口

我们还可以创建应用于接口的扩展方法，这样就能在所有实现该接口的类上调用此扩展方法。代码清单 4-14 展示了更新后的 `ShoppingCart` 类，它实现了 `IEnumerable<Product>` 接口。

*代码清单 4-14. 在 ShoppingCart 类中实现接口*

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace LanguageFeatures.Models {

    public class ShoppingCart : IEnumerable<Product> {

        public List<Product> Products { get; set; }

        public IEnumerator<Product> GetEnumerator() {
            return Products.GetEnumerator();
        }

        IEnumerator IEnumerable.GetEnumerator() {
            return GetEnumerator();
        }
    }
}
```

现在我们可以更新扩展方法，使其处理 `IEnumerable<Product>`，如代码清单 4-15 所示。

*代码清单 4-15. 作用于接口的扩展方法*

```
using System.Collections.Generic;

namespace LanguageFeatures.Models {

    public static class MyExtensionMethods {

        public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
            decimal total = 0;
            foreach (Product prod in productEnum) {
                total += prod.Price;
            }
            return total;
        }
    }
}
```

第一个参数类型已更改为 `IEnumerable<Product>`，这意味着方法体中的 `foreach` 循环直接对 `Product` 对象进行操作。除此之外，扩展方法保持不变。切换到接口意味着我们可以计算任何 `IEnumerable<Product>` 所枚举的 `Product` 对象的总价值，这包括 `ShoppingCart` 的实例，也包括 `Product` 数组，如代码清单 4-16 所示。

*代码清单 4-16. 将扩展方法应用于同一接口的不同实现*

```
using LanguageFeatures.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "Navigate to a URL to show an example";
        }

        // ...为简洁起见，省略了其他操作方法...

        public ViewResult UseExtensionEnumerable() {

            IEnumerable<Product> products = new ShoppingCart {
                Products = new List<Product> {
                    new Product {Name = "Kayak", Price = 275M},
                    new Product {Name = "Lifejacket", Price = 48.95M},
                    new Product {Name = "Soccer ball", Price = 19.50M},
                    new Product {Name = "Corner flag", Price = 34.95M}
                }
            };

            // 创建并填充一个 Product 对象数组
            Product[] productArray = {
                new Product {Name = "Kayak", Price = 275M},
                new Product {Name = "Lifejacket", Price = 48.95M},
                new Product {Name = "Soccer ball", Price = 19.50M},
                new Product {Name = "Corner flag", Price = 34.95M}
            };

            // 获取购物车中产品的总价值
            decimal cartTotal = products.TotalPrices();
            decimal arrayTotal = products.TotalPrices();

            return View("Result",
                (object)String.Format("Cart Total: {0}, Array Total: {1}",
                    cartTotal, arrayTotal));

        }
    }
}
```

![Image](img/square.jpg) **注意** C# 数组实现 `IEnumerable<T>` 接口的方式有点特殊。你不会在 MSDN 文档的实现接口列表中找到它。这种支持由编译器处理，以便早期版本的 C# 代码仍能编译。这很奇怪，但却是事实。在这个例子中，我们本可以使用另一个泛型集合类，但我们想展示我们对 C# 规范中晦涩角落的了解。同样奇怪，但也是事实。

如果你启动项目并定位到该操作方法，你将看到以下结果，这表明无论 `Product` 对象是如何收集的，我们从扩展方法得到的结果都是相同的：

* * *

`Cart Total: 378.40, Array Total: 378.40`

* * *

#### 创建过滤扩展方法

关于扩展方法，我们最后想展示的是它们可以用来过滤对象集合。一个操作于 `IEnumerable<T>` 并返回 `IEnumerable<T>` 的扩展方法，可以使用 `yield` 关键字对源数据中的项应用选择条件，从而生成一个缩减的结果集。代码清单 4-17 演示了这样一个方法，我们已将其添加到 `MyExtensionMethods` 类中。

*代码清单 4-17. 过滤扩展方法*

```
using System.Collections.Generic;

namespace LanguageFeatures.Models {

    public static class MyExtensionMethods {

        public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
            decimal total = 0;
            foreach (Product prod in productEnum) {
                total += prod.Price;
            }
            return total;
        }

        public static IEnumerable<Product> FilterByCategory(
                this IEnumerable<Product> productEnum, string categoryParam) {

            foreach (Product prod in productEnum) {
                if (prod.Category == categoryParam) {
                    yield return prod;
                }
            }
        }        
    }
}
```

这个名为 `FilterByCategory` 的扩展方法接受一个额外参数，允许我们在调用该方法时注入一个过滤条件。那些 `Category` 属性与参数匹配的 `Product` 对象会包含在返回的 `IEnumerable<Product>` 结果中，而不匹配的则被丢弃。代码清单 4-18 展示了此方法的使用。

*代码清单 4-18. 使用过滤扩展方法*

```
using LanguageFeatures.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "Navigate to a URL to show an example";
        }

        // ...为简洁起见，省略了其他操作方法...

        public ViewResult UseFilterExtensionMethod() {

            IEnumerable<Product> products = new ShoppingCart {
                Products = new List<Product> {
                    new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
                    new Product {Name = "Lifejacket", Category = "Watersports",
                       Price = 48.95M},
                    new Product {Name = "Soccer ball", Category = "Soccer",
                       Price = 19.50M},
                    new Product {Name = "Corner flag", Category = "Soccer",
                       Price = 34.95M}
                }
            };

            decimal total = 0;
            foreach (Product prod in products.FilterByCategory("Soccer")) {
                total += prod.Price;
            }

            return View("Result", (object)String.Format("Total: {0}", total));
        }
    }
}
```

当我们在 `ShoppingCart` 上调用 `FilterByCategory` 方法时，只有属于 `Soccer` 类别的 `Product` 会被返回。如果你启动项目并定位到 `UseFilterExtensionMethod` 操作方法，你将看到以下结果，即 `Soccer` 产品价格的总和：

* * *

`Total: 54.45`

* * *



### 使用 Lambda 表达式

我们可以使用委托来让 `FilterByCategory` 方法更加通用。这样一来，针对每个 `Product` 对象调用的委托就能以我们选择的任何方式过滤对象，如清单 4-19 所示，该清单展示了我们添加到 `MyExtensionMethods` 类中的 `Filter` 扩展方法。

*清单 4-19. 在扩展方法中使用委托*

```
using System;
using System.Collections.Generic;

namespace LanguageFeatures.Models {

    public static class MyExtensionMethods {

        public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
            decimal total = 0;
            foreach (Product prod in productEnum) {
                total += prod.Price;
            }
            return total;
        }

        public static IEnumerable<Product> FilterByCategory(
                this IEnumerable<Product> productEnum, string categoryParam) {

            foreach (Product prod in productEnum) {
                if (prod.Category == categoryParam) {
                    yield return prod;
                }
            }
        }

        public static IEnumerable<Product> Filter(
              this IEnumerable<Product> productEnum, Func<Product, bool> selectorParam) {

            foreach (Product prod in productEnum) {
                if (selectorParam(prod)) {
                    yield return prod;
                }
            }
        }
    }
}
```

我们使用了一个 `Func` 作为过滤参数，这意味着我们无需将委托定义为一个类型。该委托接受一个 `Product` 参数并返回一个 `bool` 值，如果该 `Product` 应包含在结果中，则返回 `true`。这种安排的另一方面略显冗长，如清单 4-20 所示，该清单展示了我们对 `UseFilterExtensionMethod` 扩展方法所做的更改。

*清单 4-20. 使用带有 Func 的过滤扩展方法*

```
...
public ViewResult UseFilterExtensionMethod() {

    // 创建并填充 ShoppingCart
    IEnumerable<Product> products = new ShoppingCart {
        Products = new List<Product> {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        }
    };

    Func<Product, bool> categoryFilter = delegate(Product prod) {
        return prod.Category == "Soccer";
    };

    decimal total = 0;

foreach (Product prod in products.Filter(categoryFilter)) {
        total += prod.Price;
    }
    return View("Result", (object)String.Format("Total: {0}", total));
}
...
```

从某种意义上说，我们向前迈进了一步，因为现在我们可以使用委托中指定的任何条件来过滤 `Product` 对象，但我们必须为每种想要的过滤方式定义一个 `Func`，这并不理想。一种不那么冗长的替代方案是使用 *lambda 表达式*，这是一种在委托中表达方法体的简洁格式。我们可以用它来替换委托定义，如清单 4-21 所示。

*清单 4-21. 使用 Lambda 表达式替换委托定义*

```
...
public ViewResult UseFilterExtensionMethod() {

    // 创建并填充 ShoppingCart
    IEnumerable<Product> products = new ShoppingCart {
        Products = new List<Product> {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        }
    };

Func<Product, bool> categoryFilter = prod => prod.Category == "Soccer";

    decimal total = 0;

    foreach (Product prod in products.Filter(categoryFilter)) {
        total += prod.Price;
    }
    return View("Result", (object)String.Format("Total: {0}", total));
}
...
```

lambda 表达式以粗体显示。参数在表达时无需指定类型，类型会被自动推断。`=>` 字符读作“goes to”，它将参数与 lambda 表达式的结果连接起来。在我们的示例中，一个名为 `prod` 的 `Product` 参数对应一个 `bool` 结果，如果 `prod` 的 `Category` 参数等于 `Soccer`，则该结果为 `true`。我们还可以通过完全去掉 `Func` 来使语法更加紧凑，如清单 4-22 所示。

*清单 4-22. 不带 Func 的 Lambda 表达式*

```
...
public ViewResult UseFilterExtensionMethod() {

    IEnumerable<Product> products = new ShoppingCart {
        Products = new List<Product> {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        }
    };

    decimal total = 0;

    foreach (Product prod in products.Filter(prod => prod.Category == "Soccer")) {
        total += prod.Price;
    }
    return View("Result", (object)String.Format("Total: {0}", total));
}
...
```

在这个示例中，我们将 lambda 表达式作为参数提供给 `Filter` 方法。这是一种表达我们想要应用的过滤器的简洁而自然的方式。我们可以通过扩展 lambda 表达式的结果部分来组合多个过滤器，如清单 4-23 所示。

*清单 4-23. 扩展由 Lambda 表达式表达的过滤条件*

```
...
public ViewResult UseFilterExtensionMethod() {

    IEnumerable<Product> products = new ShoppingCart {
        Products = new List<Product> {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        }
    };

    decimal total = 0;

    foreach (Product prod in products
            .Filter(prod => prod.Category == "Soccer" || prod.Price > 20)) {
        total += prod.Price;
    }
    return View("Result", (object)String.Format("Total: {0}", total));
}
...
```

这个修改后的 lambda 表达式将匹配属于 `Soccer` 类别或其 `Price` 属性大于 `20` 的 `Product` 对象。

**LAMBDA 表达式的其他形式**

我们不必在 lambda 表达式中表达委托的逻辑。我们也可以轻松地调用一个方法，如下所示：

`prod => EvaluateProduct(prod)`

如果我们需要一个用于具有多个参数的委托的 lambda 表达式，则必须将参数括在括号中，如下所示：

`(prod, count) => prod.Price > 20 && count > 0`

最后，如果我们需要在 lambda 表达式中执行需要多条语句的逻辑，可以通过使用花括号（`{}`）并以 `return` 语句结束来实现，如下所示：

```
(prod, count) => {
    //...多条代码语句
    return result;
}
```

你并非必须在代码中使用 lambda 表达式，但它们是一种简洁、易读且清晰表达复杂函数的好方法。我们非常喜欢它们，并且你会在本书中频繁看到它们的使用。



### 使用自动类型推断

C# 的 `var` 关键字允许你在不显式指定变量类型的情况下定义局部变量，如清单 4-24 所示。这被称为*类型推断*，或*隐式类型化*。

*清单 4-24\. 使用类型推断*

```
var myVariable = new Product { Name = "Kayak", Category = "Watersports", Price = 275M };

string name = myVariable.Name;  // 合法
int count = myVariable.Count;   // 编译器错误
```

这并不是说 `myVariable` 没有类型。只是我们要求编译器从代码中推断出它的类型。从后续的语句中可以看出，编译器只允许调用推断出的类（本例中为 `Product`）的成员。

### 使用匿名类型

通过结合对象初始化器和类型推断，我们可以创建简单的数据存储对象，而无需定义相应的类或结构体。清单 4-25 展示了一个示例。

*清单 4-25\. 创建匿名类型*

```
...
var myAnonType = new {
    Name = "MVC",
    Category = "Pattern"
};
...
```

在这个例子中，`myAnonType` 是一个匿名类型对象。这并不意味着它像 JavaScript 变量那样是动态类型的。它只是意味着类型定义将由编译器自动创建。强类型仍然被强制执行。例如，你只能获取和设置在初始化器中定义的属性。

C# 编译器会根据初始化器中参数的名称和类型生成类。两个具有相同属性名称和类型的匿名类型对象将被分配给同一个自动生成的类。这意味着我们可以创建匿名类型对象的数组，如清单 4-26 所示，该清单展示了我们添加到 `Home` 控制器的 `CreateAnonArray` 操作方法。

*清单 4-26\. 创建匿名类型对象数组*

```
using LanguageFeatures.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Web;
using System.Web.Mvc;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "Navigate to a URL to show an example";
        }

// ...为简洁起见，省略了其他操作方法...
        public ViewResult CreateAnonArray() {

            var oddsAndEnds = new[] {
                new { Name = "MVC", Category = "Pattern"},
                new { Name = "Hat", Category = "Clothing"},
                new { Name = "Apple", Category = "Fruit"}
            };

            StringBuilder result = new StringBuilder();
            foreach (var item in oddsAndEnds) {

                result.Append(item.Name).Append(" ");
            }

            return View("Result", (object)result.ToString());
        }
    }
}
```

请注意，我们使用 `var` 来声明变量数组。我们必须这样做，因为我们没有像在常规类型化数组中那样可以指定的类型。即使我们没有为这些对象中的任何一个定义类，我们仍然可以枚举数组的内容并从中读取每个对象的 `Name` 属性值。这一点很重要，因为如果没有这个特性，我们根本无法创建匿名类型对象的数组。或者更确切地说，我们可以创建数组，但无法对它们进行任何有用的操作。如果你运行该示例并定位到该操作方法，你将看到以下结果：

```
MVC Hat Apple
```

### 执行语言集成查询

到目前为止我们描述的所有特性都在 LINQ 功能中得到了很好的应用。我们热爱 LINQ。它是 .NET 中一个奇妙且异常引人注目的补充。如果你从未使用过 LINQ，那你一直错过了一个好东西。LINQ 是一种类似 SQL 的语法，用于查询类中的数据。想象一下，我们有一个 `Product` 对象的集合，我们想要找到价格最高的三个产品并将它们传递给 `View` 方法。如果没有 LINQ，我们最终会写出类似于清单 4-27 的代码，该清单展示了我们添加到 `Home` 控制器的 `FindProducts` 操作方法。

*清单 4-27\. 不使用 LINQ 进行查询*

```
...
public ViewResult FindProducts() {

    Product[] products = {            
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

    // 定义用于保存结果的数组
    Product[] foundProducts = new Product[3];
    // 对数组内容进行排序
    Array.Sort(products, (item1, item2) => {
        return Comparer<decimal>.Default.Compare(item1.Price, item2.Price);
    });
    // 获取数组中的前三个项目作为结果
    Array.Copy(products, foundProducts, 3);

    // 创建结果
    StringBuilder result = new StringBuilder();
    foreach (Product p in foundProducts) {
        result.AppendFormat("Price: {0} ", p.Price);
    }

    return View("Result", (object)result.ToString());
}
...
```

使用 LINQ，我们可以显著简化查询过程，如清单 4-28 所示。

*清单 4-28\. 使用 LINQ 查询数据*

```
...
public ViewResult FindProducts() {

    Product[] products = {            
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

    var foundProducts = from match in products
                        orderby match.Price descending
                        select new {
                            match.Name,
                            match.Price
                        };

    // 创建结果
    int count = 0;
    StringBuilder result = new StringBuilder();
    foreach (var p in foundProducts) {
        result.AppendFormat("Price: {0} ", p.Price);
        if (++count == 3) {
            break;
        }
    }

    return View("Result", (object)result.ToString());
}
...
```

这整洁多了。你可以看到类似 SQL 的查询（以粗体显示）。我们按降序对 `Product` 对象进行排序，并使用 `select` 关键字返回一个仅包含 `Name` 和 `Price` 属性的匿名类型。这种 LINQ 风格被称为*查询语法*，是开发人员刚开始使用 LINQ 时感觉最舒适的一种。这个查询的一个小问题是，它为源查询中使用的数组中的每个 `Product` 返回一个匿名类型对象，因此我们需要对结果进行一些处理才能获取前三个并打印出详细信息。

然而，如果我们愿意放弃查询语法的简洁性，我们可以从 LINQ 中获得更强大的功能。另一种选择是*点标记语法*，或*点表示法*，它基于扩展方法。清单 4-29 展示了我们如何使用这种替代语法来处理我们的 `Product` 对象。

*清单 4-29\. 使用 LINQ 点表示法*

```
...
public ViewResult FindProducts() {
```


```csharp
Product[] products = {            
    new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
    new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
    new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
    new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
};

var foundProducts = products.OrderByDescending(e => e.Price)
                        .Take(3)
                        .Select(e => new {
                            e.Name,
                            e.Price
                        });

StringBuilder result = new StringBuilder();
foreach (var p in foundProducts) {
    result.AppendFormat("Price: {0} ", p.Price);
}

return View("Result", (object)result.ToString());
}
...
```

我们首先承认，这个用粗体显示的 LINQ 查询在视觉上不如用查询语法表达的查询美观，但并非所有 LINQ 功能都有对应的 C# 关键字。对于严肃的 LINQ 程序员来说，我们需要转而使用扩展方法。列表中应用的每个 LINQ 扩展方法都作用于 `IEnumerable<T>`，并且也返回一个 `IEnumerable<T>`，这使我们能够将方法链接在一起，形成复杂的查询。

![Image](img/square.jpg) **注意** 所有 LINQ 扩展方法都位于 `System.Linq` 命名空间中，你必须通过 `using` 语句将其引入作用域，然后才能进行查询。Visual Studio 会自动将 `System.Linq` 命名空间添加到控制器类中，但在 MVC 项目的其他地方，你可能需要手动添加它。

`OrderByDescending` 方法会重新排列数据源中的项。在本例中，lambda 表达式返回我们想要用于比较的值。`Take` 方法从结果的前面返回指定数量的项（这是我们使用查询语法无法做到的）。`Select` 方法允许我们投影结果，指定我们想要的结果。在本例中，我们投影了一个包含 `Name` 和 `Price` 属性的匿名对象。请注意，我们甚至不需要指定匿名类型中属性的名称。C# 已经根据我们在 `Select` 方法中选择的属性推断出了这一点。

表 4-1 描述了最有用的 LINQ 扩展方法。在本书的后续内容中，我们将大量使用 LINQ，当你遇到之前未接触过的扩展方法时，回头查阅此表可能会很有帮助。表中显示的所有 LINQ 方法都作用于 `IEnumerable<T>`。

![Image](img/tab_4_1.jpg)

#### 理解延迟 LINQ 查询

你会注意到表 4-1 包含一个名为“延迟”的列。在 LINQ 查询中，扩展方法的执行方式存在一种有趣的差异。仅包含延迟方法的查询在结果被枚举之前不会执行，如清单 4-30 所示，该清单展示了 `FindProducts` 操作方法的一个简单更改。

*清单 4-30. 在查询中使用延迟 LINQ 扩展方法*

```csharp
...
public ViewResult FindProducts() {

    Product[] products = {            
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

    var foundProducts = products.OrderByDescending(e => e.Price)
                            .Take(3)
                            .Select(e => new {
                                e.Name,
                                e.Price
                            });

    products[2] = new Product { Name = "Stadium", Price = 79600M };

    StringBuilder result = new StringBuilder();
    foreach (var p in foundProducts) {
        result.AppendFormat("Price: {0} ", p.Price);
    }

    return View("Result", (object)result.ToString());
}
...
```

在定义 LINQ 查询和枚举结果之间，我们更改了 `products` 数组中的一项。此示例的输出如下：

```
Price: 79600 Price: 275 Price: 48.95
```

你可以看到，查询直到结果被枚举时才被评估，因此我们所做的更改——将 `Stadium` 引入 `Product` 数组——反映在了输出中。

![Image](img/square.jpg) **提示** 延迟 LINQ 扩展方法带来的一个有趣特性是，每次枚举结果时，查询都会从头开始评估，这意味着你可以随着源数据的变化重复执行查询。

相比之下，使用任何非延迟扩展方法都会导致 LINQ 查询立即执行。清单 4-31 展示了我们添加到 `Home` 控制器的 `SumProducts` 操作方法。

*清单 4-31. 立即执行的 LINQ 查询*

```csharp
...
public ViewResult SumProducts() {

    Product[] products = {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

    var results = products.Sum(e => e.Price);

    products[2] = new Product { Name = "Stadium", Price = 79500M };

    return View("Result",
        (object)String.Format("Sum: {0:c}", results));
}
...
```

此示例使用了非延迟的 `Sum` 方法，并产生以下结果：

```
Sum: $378.40
```

你可以看到，价格高得多的 `Stadium` 项并未包含在结果中——这是因为 `Sum` 方法的结果在方法被调用时就已经评估了，而不是延迟到结果被使用时才评估。

#### LINQ 与 `IQueryable<T>` 接口

LINQ 有多种变体，尽管使用方式几乎相同。其中一种变体是 LINQ to Objects，这也是我们在本章示例中一直使用的。LINQ to Objects 允许你查询驻留在内存中的 C# 对象。另一种变体是 LINQ to XML，它是一种非常方便且强大的创建、处理和查询 XML 内容的方式。并行 LINQ 是 LINQ to Objects 的超集，支持在多个处理器或核心上并发执行 LINQ 查询。

我们特别感兴趣的是 LINQ to Entities，它允许对从 Entity Framework 获取的数据执行 LINQ 查询。Entity Framework 是微软的 ORM 框架，属于更广泛的 ADO.NET 平台的一部分。ORM 允许你使用 C# 对象处理关系数据，并且是本书中用于访问数据库中存储数据的机制。你将在第 4 章中看到如何使用 Entity Framework 和 LINQ to Entities，但我们希望在介绍 LINQ 时提及 `IQueryable<T>` 接口。

`IQueryable<T>` 接口派生自 `IEnumerable<T>`，用于表示针对特定数据源执行的查询结果。在我们的示例中，这将是 SQL Server 数据库。无需直接使用 `IQueryable<T>`。LINQ 的一个优点在于，同一个查询可以对多种类型的数据源（对象、XML、数据库等）执行。当你在后续章节的示例中看到我们使用 `IQueryable<T>` 时，是因为我们想明确表示正在处理来自数据库的数据。


### 使用异步方法

.NET 4.5 中 C# 的重大改进之一是对*异步方法*处理方式的优化。异步方法会在后台执行任务，并在完成时通知你，让你的代码在后台工作期间处理其他事务。异步方法是消除代码瓶颈的重要工具，能让应用程序利用多处理器和多核并行执行任务。

C# 和 .NET 对异步方法提供了出色的支持，但代码往往冗长，不熟悉并行编程的开发人员常因不常见的语法而陷入困境。举个简单的例子，代码清单 4-32 展示了一个名为 `GetPageLength` 的异步方法，我们在 `MyAsyncMethods` 类中定义了它，并将其添加到 `Models` 文件夹中。

*代码清单 4-32\. 一个简单的异步方法*

```
using System.Net.Http;
using System.Threading.Tasks;

namespace LanguageFeatures.Models {

    public class MyAsyncMethods {

        public static Task<long?> GetPageLength() {

            HttpClient client = new HttpClient();

            var httpTask = client.GetAsync("http://apress.com");

            // 在等待 HTTP 请求完成期间，我们可以在这里做其他事情

            return httpTask.ContinueWith((Task<HttpResponseMessage> antecedent) => {
                return antecedent.Result.Content.Headers.ContentLength;
            });
        }
    }
}
```

这是一个简单的方法，它使用 `System.Net.Http.HttpClient` 对象请求 Apress 主页的内容并返回其长度。我们高亮了方法中容易引起混淆的部分，即*任务延续*的一个示例。

.NET 将异步执行的工作表示为 `Task`。`Task` 对象根据后台工作产生的结果进行强类型化。因此，当我们调用 `HttpClient.GetAsync` 方法时，返回的是一个 `Task<HttpResponseMessage>`。这告诉我们，请求将在后台执行，并且请求的结果将是一个 `HttpResponseMessage` 对象。

![Image](img/square.jpg) **提示**   当我们使用像*后台*这样的词语时，我们跳过了许多细节，以便突出对 MVC 世界至关重要的关键点。.NET 对异步方法和并行编程的支持非常出色，如果你想创建能够充分利用多核和多处理器硬件的高性能应用程序，我们鼓励你进一步学习。我们将在第 17 章中回到 MVC 的异步方法。

大多数程序员感到困惑的部分是*延续*，这是一种机制，用于指定后台任务完成时你想要执行的操作。在示例中，我们使用了 `ContinueWith` 方法来处理从 `HttpClient.GetAsync` 方法获得的 `HttpResponseMessage` 对象，我们通过一个 lambda 表达式来实现，该表达式返回一个属性值，即从 Apress Web 服务器获取的内容长度。请注意，我们使用了两次 `return` 关键字：

```
...
return httpTask.ContinueWith((Task<HttpResponseMessage> antecedent) => {
return antecedent.Result.Content.Headers.ContentLength;
});
...
```

这正是让人头疼的部分。第一次使用 `return` 关键字表示我们返回一个 `Task<HttpResponseMessage>` 对象，当任务完成时，它将 `return` `ContentLength` 标头的长度。`ContentLength` 标头返回一个 `long?` 结果（可为空的 long 值），这意味着我们的 `GetPageLength` 方法的结果是 `Task<long?>`，如下所示：

```
...
public static Task<long?> GetPageLength() {
...
```

如果这让你感到困惑，请不要担心——你不是唯一感到困惑的人，而且这只是一个非常简单的例子。复杂的异步操作可以通过 `ContinueWith` 方法将大量任务链接在一起，这会导致代码难以阅读，更难以维护。

#### 应用 async 和 await 关键字

微软为 C# 引入了两个新关键字，专门用于简化异步方法（如 `HttpClient.getAsync`）的使用。这两个新关键字是 `async` 和 `await`，你可以在代码清单 4-33 中看到我们如何使用它们来简化示例方法。

*代码清单 4-33\. 使用 async 和 await 关键字*

```
using System.Net.Http;
using System.Threading.Tasks;

namespace LanguageFeatures.Models {

    public class MyAsyncMethods {

public async static Task<long?> GetPageLength() {

            HttpClient client = new HttpClient();

var httpMessage = await client.GetAsync("http://apress.com");

            // 在等待 HTTP 请求完成期间，我们可以在这里做其他事情
return httpMessage.Content.Headers.ContentLength;
        }
    }
}
```

我们在调用异步方法时使用了 `await` 关键字。这告诉 C# 编译器，我们希望等待 `GetAsync` 方法返回的 `Task` 的结果，然后继续执行同一方法中的其他语句。

应用 `await` 关键字意味着我们可以将 `GetAsync` 方法的结果视为常规方法，并直接将返回的 `HttpResponseMessage` 对象赋值给一个变量。更棒的是，我们可以像平常一样使用 `return` 关键字从其他方法产生结果——在本例中，就是 `ContentLength` 属性的值。这是一种看起来更自然的方法，意味着我们不必担心 `ContinueWith` 方法和多次使用 `return` 关键字。

当你使用 `await` 关键字时，还必须在方法签名中添加 `async` 关键字，就像我们在示例中所做的那样。并且方法结果类型不会改变——我们的示例 `GetPageLength` 方法仍然返回 `Task<long?>`。这是因为 `await` 和 `async` 是通过一些巧妙的编译器技巧实现的，这意味着它们允许我们使用更自然的语法，但不会改变应用它们的方法内部的实际行为。调用我们 `GetPageLength` 方法的人仍然需要处理 `Task<long?>` 结果，因为仍然有一个后台操作产生一个 `nullable` 的 long 值——当然，该程序员也可以选择使用 `await` 和 `async` 关键字。

![Image](img/square.jpg) **注意**   你可能已经注意到，我们没有提供 MVC 示例供你测试 `async` 和 `await` 关键字。这是因为在 MVC 控制器中使用异步方法需要特殊技巧，在第 17 章中介绍之前，我们还有很多信息要向你呈现。

### 本章小结

在本章中，我们首先概述了高效的 MVC 程序员需要了解的关键 C# 语言特性。这些特性被整合到 LINQ 中，我们将在本书中用它来查询数据。正如我们所说，我们是 LINQ 的忠实粉丝，它在 MVC 应用程序中扮演着重要角色。我们还向你展示了新的 `async` 和 `await` 关键字，它们使异步方法的使用更加容易——我们将在第 17 章中回到这个主题，届时我们将向你展示一种将异步编程集成到 MVC 控制器中的高级技术。

在下一章中，我们将把注意力转向 Razor 视图引擎，这是我们将动态数据插入视图的机制。

## 第 5 章

![Image](img/3squ.jpg)



