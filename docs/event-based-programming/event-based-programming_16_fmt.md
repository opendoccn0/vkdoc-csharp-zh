# 事件与通知

在日常用语中，事件是指某种事情的发生，而通知则是告知接收者某事（通常是重要的事情）已经发生的消息。在软件语境中，事件和通知的定义密不可分，两者相互定义。事件是原因；通知是结果。

- `定义` 事件是一种可检测的条件，能够触发通知。
- `定义` 通知是一种由事件触发、发送给运行时定义的接收者的信号。

与事件相关联的`条件`可能基于任意数量的谓词——例如，今天是星期二，时间是上午 10:30，或者我的猫在过去五分钟内第七次舔了它的左前爪。条件的检测必须与通知相关联。软件系统会检测各种条件。在所有条件中，只有那些能够触发通知的，我才会称之为`事件`。

让我们进一步分析定义中包含了什么、不包含什么。首先，一个条件必须可检测才能被称为事件。例如，考虑以下 C# 代码片段：

```csharp
void DoSomething()
{
    for (int x = 0; x < 10; i++)
        Console.Out.Write("hello");
}
```

该循环向输出控制台打印字符串 10 次。每次迭代中，控制变量 `x` 的值都不同。根据事件的定义，你能认为 `x` 取值为 3 这个条件是一个事件吗？不能，因为该条件在代码中是不可检测的。当 `x` 取值为 3 时，并没有发生任何特殊的事情。让我们添加一些代码来检测这个条件：

```csharp
void DoSomething()
{
    for (int x = 0; x < 10; x++)
    {
        if (x == 3)
            Console.Out.Write("hello");
    }
}
```

现在这个条件是事件了吗？答案仍然是否定的。虽然条件可检测，但并没有与条件关联的通知机制。代码打印了一个字符串，但它并没有使用通知来完成。对 `Console.Out.Write` 的调用不是通知，因为被调用者在编译时就已经确定了。调用者始终知道被调用者是谁。让我们再次修改代码：

```csharp
public delegate void Updater(string theMessage);
public Updater xHasValueThreeHandler;

void DoSomething()
{
    for (int x = 0; x < 10; i++)
    {
        if (x == 3)
            if (xHasValueThreeHandler != null)
                xHasValueThreeHandler("Third iteration");
    }
}
```

现在你可以说这个条件（`x` 取值为 3）是一个事件了。前面的代码引入了一个名为 `Updater` 的新`委托`类型。在 C# 中，委托本质上是指向方法的指针。代码使用 `Updater` 类型定义了一个名为 `xHasValueThreeHandler` 的字段。你可以在运行时初始化这个字段，使其指向任何类的任何方法，只要该方法接受一个字符串参数并返回 void。在编译时，无法知道 `xHasValueThreeHandler` 是否会指向某个方法，因此在使用该字段之前，必须测试它是否已被初始化为指向某个东西。当事件被检测到时，会以调用 `xHasValueThreeHandler` 所指向的方法的形式发送一个通知（如果该方法存在的话）。

让我们更详细地看看通知。通知本质上是在事件发生时发送的一个信号。信号可以通过两种基本方式发送：通过传输数据或通过转移执行控制。

当信号传输数据时，该信号是一条写入发送方和接收方共享资源的消息。共享资源可以是网络连接、共享内存、操作系统服务、管道、计算机或其他东西。消息可以是任何东西，从一个单一值到一条包含描述事件字段的格式化消息。这些字段可能包括发送方标识符、消息标识符、时间戳、优先级值或与事件相关的其他信息。为了使通知生效，接收方必须监控共享资源，并能够检测到写入其中的任何新数据。

当信号转移执行控制时，信号以过程调用的形式发送。根据发送方和接收方的相对位置，过程调用可以是本地的或远程的。信号就是调用本身，并可选地传递参数或返回值作为数据。图 2-1 展示了生成通知所涉及的步骤：

1. 某个条件
2. 条件被检测到
3. 通知发送方 → 接收方

**图 2-1.** *通知作为从一个地方发送到另一个地方的信号*

接收方在收到通知时不一定非要做什么。它做什么不是发送方关心的事。在图 2-1 中，箭头显示了信号的传输方向。虽然箭头*通常*显示数据流的方向，但情况并非总是如此。例如，如果通知是通过过程调用传递的，被调用的方法可能没有输入参数并返回一个值。在这种情况下，数据流的方向将与通知的方向相反。

通知几乎可以发送到任何地方，仅受其实现策略的限制。通知可以跨越进程边界、机器边界，甚至网络边界。一个组件发送的通知有时会触发其他组件中的事件，从而产生一系列的通知和事件，以链式反应的方式在系统中传播。一个组件的通知是另一个组件的事件，如图 2-2 所示。

**图 2-2.** *链式反应中的通知与事件*

面向对象语言通常为基于过程调用的通知提供内置支持。在 C#、VB .NET 和 Delphi Object Pascal 中，被调用的过程被称为`事件处理程序`。发送方将事件处理程序的引用存储在一个变量中。如前所述，.NET 语言（如 C# 和 VB .NET）使用一种名为`委托`的新内置类型来保存对事件处理程序的引用。这些委托可以存储对多个事件处理程序的引用。Object Pascal 使用一个简单的指针，一次只能引用一个事件处理程序。

在 .NET 语言和 Object Pascal 中，发送方调用事件处理程序时无需使用类或接口引用。接收方不需要实现任何特定的接口；因此，接收方被称为`无类型`的。相比之下，在 JavaBeans 事件模型中，事件监听器是`有类型`的。要接收某种类型的事件，监听器必须实现一个特定的接口。发送方使用对该接口的引用来调用接收方的某个方法。当通知传递基于有类型的接收方时，发送方和接收方之间就引入了类型耦合。发送方不仅标识了被调用者的接口，还选择了要调用该接口的哪个方法。这两个决定都必须在编译时做出，但被调用对象的身份直到运行时，即发送方的接口引用被初始化时才能确定。

## 事件简史

事件在软件系统中已经存在相当长的时间了，尽管名称不同。我将总结一些最重要的发展。

### 分布式系统与事件驱动模型

分布式系统从 20 世纪 70 年代开始采用事件驱动模型。早期的系统使用共享内存，最初是多处理系统中的集中式共享内存模型。内存代表了发送方和接收方的会合区域。处理器通过向共享内存发送消息进行通信。由网络连接互连的分布式共享内存模型提供了更好的性能和故障恢复能力。

在 Smalltalk 世界中开发的`Model-View-Controller`设计模式可能是第一个展现清晰事件驱动架构的范式。事件被用来维护系统数据（模型）与数据观察者（视图）之间的同步。模型与视图之间的关系后来被概括为主题-观察者设计模式，并在 20 世纪 90 年代流行起来。

人工智能领域的研究人员使用共享内存模型来支持*黑板*范式。AI 进程在多处理系统中协作解释数据。一些进程作为信息生产者，会在黑板上发布消息。其他进程则持续关注黑板内容，获取任何与其专业领域相关的消息。

在 20 世纪 80 年代中期，`Actors`系统成为最早使用现代意义上事件的系统之一。并发进程通过基于模式匹配的广播机制进行交互，该机制基于后期绑定的过程调用。大约在同一时期，许多基于规则的系统被开发出来，例如`Darwin`。这些系统基于通信对象，这些对象以事件驱动的方式使用消息。

与此同时，从 20 世纪 70 年代末开始，模块互连语言（MILs）逐渐受到青睐。第一种是`MIL75`。MILs 旨在使用形式化语法来描述构成系统的模块。MILs 描述模块的接口以及模块之间的连接，而不考虑模块内部如何实现。对 MILs 的研究一直持续到 20 世纪 90 年代。`Polylith`使用 MIL 来指定输入和输出之间的连接。`Polylith`采用了一种*软件总线*作为互连和集成媒介。`ToolBus`是一个使用软件总线的较新系统示例。被称为*工具*的组件连接到`ToolBus`，后者被用作多处理消息分发基础设施。工具通过`ToolBus`发送和接收消息进行交互。

图形用户界面也在不同程度上以各种方式融入了事件。在 20 世纪 80 年代早期，GUI 操作系统开始兴起，首先是 Apple Macintosh，然后是 Microsoft Windows 和 MIT 的开源 X Window 系统。为这些操作系统开发的应用程序是事件驱动的。应用程序不包含自己的输入消息处理循环，而是*反应式*的，在操作系统通过发送事件消息通知它们输入之前，它们基本上什么都不做。所有事件都被发送到应用程序的公共事件处理器。事件包含一个标识符，告诉应用程序发生了什么事件，以及关于该事件的可选数据。

# 软件集成系统与架构描述语言的发展

在 20 世纪 80 年代末，许多人致力于软件集成系统，这些系统本质上是连接模块或程序的框架。`Field`系统就是其中之一。它使用基于字符串的消息作为事件来集成窗口和其他工具，以实现一个多窗口软件开发环境。该系统基于一个集中的消息订阅/通知设施。诸如源代码编辑器之类的工具可以订阅特定类型的消息，例如鼠标消息。通知可以是同步的，也可以是异步的。

在 20 世纪 90 年代，架构描述语言（ADLs）变得流行起来。ADLs 可以被视为 MILs 的一种体现，但它们更侧重于组件及其连接。ADLs 的例子包括`Rapide`、`Wright`、`C2`和`ACME`。许多 ADLs 直接处理事件，将其视为一等公民。例如，`Rapide`支持因果事件集的概念，其中每个事件可以引发集合中的一个或多个事件。`Rapide`使用术语`poset`（`偏序集`的缩写）来标识一组相关事件。

## 参考文献

1. W. Wulf, E. Cohen, W. Corwin, A. Jones, R. Levin, C. Pierson, and F. Pollack, “HYDRA: The Kernel of a Multiprocessor Operating System,” *Communications of the ACM*, June 1974.

   R.J. Swan, A. Bechtolsheim, Kwok-Woon Lai, and John Ousterhout, “The Implementation of the Cm* Multi-Microprocessor” (proceedings of the National Computer Conference, Dallas, TX, June 1977).

2. Brett D. Fleisch, “Distributed Shared Memory in a Loosely Coupled Distributed System,” *Proceedings of the ACM Workshop on Frontiers in Computer Communications Technology* (New York: ACM Press, 1987).

3. Glenn E. Krasner and Stephen T. Pope, “A Cookbook for Using the Model-View-Controller User Interface Paradigm in Smalltalk-80,” *Journal of Object-Oriented Programming*, August/September 1988.

4. Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software* (Boston: Addison-Wesley Professional, 1995).

5. Barbara Hayes-Roth, “A Blackboard Architecture for Control,” *Artificial Intelligence*, July 1985.

   Robert Engelmore and Tony Morgan, *Blackboard Systems* (Boston: Addison-Wesley Professional, 1988).

   Vasudevan Jagannathan, Rajendra Dodhiawala, and Lawrence S. Baum, *Blackboard Architectures and Applications (Perspectives in Artificial Intelligence)* (Burlington, MA: Academic Press, 1989).

6. Gul Agha, *ACTORS: A Model of Concurrent Computation in Distributed Systems* (Cambridge, MA: The MIT Press, 1986).

7. Naftaly H. Minsky and David Rozenshtein, “A Software Development Environment for Law-Governed Systems,” *ACM SIGPLAN Notices*, February 1989.

8. Frank DeRemer and Hans Kron, “Programming-in-the-Large Versus Programming-in-the-Small,” *IEEE Transactions on Software Engineering*, June 1976.

9. James M. Purtilo, “The Polylith Software Bus,” *ACM Transactions on Programming Languages and Systems*, January 1994.

10. Jan A. Bergstra and Paul Klint, “The Discrete Time ToolBus: A Software Coordination Architecture,” *Science of Computer Programming*, July 1998.

11. Steven P. Reiss, “Connecting Tools Using Message Passing in the Field Environment,” *IEEE Software*, July/August 1990.

12. David C. Luckham and James Vera, “An Event-Based Architecture Definition Language,” *IEEE Transactions on Software Engineering*, September 1995.

13. Robert Allen and David Garlan, “Formalizing Architectural Connection” (proceedings of the 16th International Conference on Software Engineering, Sorrento, Italy, May 1994).

14. Nenad Medvidovic, Richard N. Taylor, and E. James Whitehead, Jr., “Formal Modeling of Software Architectures at Multiple Levels of Abstraction,” (proceedings of the California Software Symposium, Los Angeles, CA, April 1996).

15. David Garlan, Robert Monroe, and David Wile, “ACME: An Architectural Interconnection Language”