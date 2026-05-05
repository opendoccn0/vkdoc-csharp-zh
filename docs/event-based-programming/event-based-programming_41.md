# 事件触发的机制

到目前为止所描述的消息都使用文本负载。消息通常用于传输其他类型的信息，例如序列化对象、名称-值对和二进制数组。虽然文本在很大程度上是平台无关的，但其他类型的负载可能并非如此。例如，如果一条消息包含一个序列化的 Java 对象，那么该负载将仅对 Java 接收者有用。对于二进制负载，二进制值的格式（小端序或大端序）可能是一个问题。

## 缓冲消息

一旦你将所有消息传递细节移到一个独立的 Messaging 组件中，添加中间件系统通常支持的某些功能就会变得容易得多。例如，你可以添加内部队列来缓冲传入的消息，以防接收者暂时断开连接，或者消息到达的速度快于其投递速度。

在前面的示例中，传入的消息通过过程调用与发送者同步到达。传出的消息则通过网络连接或其他共享资源投递给接收者。通常使用独立的线程来处理传入和传出的流量，内部队列作为这两个线程的会合点。传入线程将消息添加到队列中，传出线程移除消息，如图 8-3 所示。

- 传入线程
- `MessageQueue`
- 传出线程
- `Add Message()`
- `Remove Message()`

**图 8-3.** *使用队列缓冲传入消息*

清单 8-5 和清单 8-6 展示了在 C# 和 VB .NET 中可能的实现。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**清单 8-5.** *在 C# 的消息组件中对消息进行排队*

```csharp
using System.Threading;

public class MessageQueue
{
    // items of this type are put in the queue
    class QueuedItem
    {
        public string address; // address of recipient
        public string message; // message to deliver

        public QueuedItem(string theAddress, string theMessage)
        {
            address = theAddress;
            message = theMessage;
        }
    }

    Hashtable recipients = new Hashtable(); // key is name, value is address
    Queue incomingMessages = new Queue(); // the message queue
    Thread deliveryThread; // handles delivery to recipients
    private bool stopDeliveryRequested;

    public void StopDelivery()
    {
        stopDeliveryRequested = true;
    }

    public MessageQueue()
    {
        deliveryThread = new Thread(new ThreadStart(MessageProcessor));
        deliveryThread.Start();
    }

    void MessageProcessor()
    {
        while (!stopDeliveryRequested)
        {
            ProcessNextMessage();
            Thread.Sleep(10); // pause for 10 ms
        }
    }

    // this method executes on the outgoing thread
    void ProcessNextMessage()
    {
        QueuedItem item;
        if (incomingMessages.Count == 0) return;
        lock(incomingMessages)
        {
            item = incomingMessages.Dequeue() as QueuedItem;
        }
        DeliverMessage(item.address, item.message);
    }

    void DeliverMessage(string theAddress, string theMessage)
    {
        // send message...
    }

    public string LookupAddress(string theRecipientName)
    {
        if (recipients.ContainsKey(theRecipientName))
            return recipients[theRecipientName] as string;
        else
        {
            // lookup recipient's address in Directory Service
            string address = DirectoryService.Lookup(theRecipientName);
            recipients.Add(theRecipientName, address);
            return address;
        }
    }

    // this method executes on the incoming thread. If the sender
    // is in the same process, it will execute on the sender's thread
    public void SendMessage(string theRecipientName, string theMessage)
    {
        // get recipient's address
        string address = LookupAddress(theRecipientName);
        // add incoming message to queue
        QueuedItem item = new QueuedItem(address, theMessage);
        lock(incomingMessages)
        {
            incomingMessages.Enqueue(item);
        }
    }
}
```

**清单 8-6.** *在 VB .NET 的消息组件中对消息进行排队*

```vbnet
Imports System.Threading

Public Class MessageQueue
    ' items of this type are put in the queue
    Class QueuedItem
        Public address As String ' address of recipient
        Public message As String ' message to deliver
```



```vb
Public Sub New(ByVal theAddress As String, ByVal theMessage As String)
    address = theAddress
    message = theMessage
End Sub

End Class

Private recipients As New Hashtable ' 键是名称，值是地址
Private incomingMessages As New Queue ' 消息队列
Private deliveryThread As Thread ' 处理消息投递

Private stopDeliveryRequested As Boolean

Public Sub StopDelivery()
    stopDeliveryRequested = True
End Sub

Public Sub New()
    deliveryThread = New Thread(New ThreadStart(AddressOf MessageProcessor))
    deliveryThread.Start()
End Sub

Sub MessageProcessor()
    While Not stopDeliveryRequested
        ProcessNextMessage()
        Thread.Sleep(10) '暂停 10 毫秒
    End While
End Sub

' 此方法在出站线程上执行
Sub ProcessNextMessage()
    Dim item As QueuedItem
    If incomingMessages.Count = 0 Then Return
    SyncLock (incomingMessages)
        item = DirectCast(incomingMessages.Dequeue(), QueuedItem)
    End SyncLock
    DeliverMessage(item.address, item.message)
End Sub

Sub DeliverMessage(ByVal theAddress As String, ByVal theMessage As String)
    ' 发送消息...
End Sub

Public Function LookupAddress(ByVal theRecipientName As String) As String
    If (recipients.ContainsKey(theRecipientName)) Then
        Return CStr(recipients(theRecipientName))
    Else
        ' 在目录服务中查找收件人地址
        Dim address As String = DirectoryService.Lookup(theRecipientName)
        recipients.Add(theRecipientName, address)
        Return address
    End If
End Function

' 此方法在入站线程上执行。如果发送方
' 位于同一进程中，则会在发送方的线程上执行
Public Sub SendMessage(ByVal theRecipientName As String,
                       ByVal theMessage As String)
    ' 获取收件人地址
    Dim address As String = LookupAddress(theRecipientName)
    ' 将传入消息添加到队列
    Dim item As New QueuedItem(address, theMessage)
    SyncLock (incomingMessages)
        incomingMessages.Enqueue(item)
    End SyncLock
End Sub

End Class
```

代码示例并未展示消息传输的实际细节，因为这些细节依赖于具体实现，并且对于本次讨论来说并非至关重要。`MessageQueue` 将消息保存在内存队列中。为了提高投递的可靠性，`MessageQueue` 可以将排队消息保存到持久化存储中，例如文件系统或数据库。这样，如果系统在消息排队期间崩溃或关闭，消息也可以被恢复。

## 使用过程调用

当使用过程调用（PC）传递事件通知时，根据发送方相对于接收方的位置以及调用的时序，可能会出现四种变体。过程调用可以是本地的或远程的，也可以是同步的或异步的。

### 远程过程调用

尽管本地过程调用（LPC）和远程过程调用（RPC）在语义上是等价的，但它们在实现和操作上却大相径庭。LPC 由语言和微处理器直接支持，而 RPC 则不然，它必须依赖于一个处理底层通信的调用基础结构。虽然 RPC 的细节通常对应用程序代码层是隐藏的，但你至少应该牢记它们。RPC 基础结构的基本任务是：

-   提供远程调用的位置透明性
-   处理通信信道
-   提供一个接收端的守护进程来接受传入调用
-   将输入参数编组到接收方的进程空间
-   将输出参数编组回发送方的进程空间

RPC 基础结构透明地处理了大部分这些任务，但有一点很重要：通信信道并非总是可靠的，因此发送方可能需要包含针对通信失败或超时的异常处理。

所有各种分布式组件模型都使用它们自己的 RPC 实现。例如，CORBA 组件使用 OMG RPC，JavaBeans 组件使用 Java RMI，而 .NET 组件则使用 .NET Remoting。这些基础结构在应用程序接口层面和线路层面都不同，因此无法使用 .NET 组件通过 .NET Remoting 调用 CORBA 组件，也无法使用 CORBA 组件通过 OMG RPC 调用 .NET 组件。尽管这些 RPC 不兼容，但可以构建*桥接*组件来实现跨平台调用。

### 调用无类型目标

事件目标是事件通知的接收者。如果事件源对目标的接口一无所知，则该目标（从事件源的角度来看）被称为*无类型*的。在处理无类型目标时，事件源会绕过目标的接口，直接将通知发送给目标的某个方法。为此，事件源必须持有对该方法的直接引用，如图 8-4 所示。

在图 8-4 中，`MethodReference` 指的是一个特定于平台的方法引用类型。该引用在运行时被初始化，指向一个具有兼容签名的方法，从而在事件源对象和事件目标对象之间引入了签名耦合。源和目标在对象级别是耦合的，但在类级别是解耦的。在编译时，源并不知道所引用的方法将属于哪个类，这意味着事件源完全独立于可能被选为目标的对象类型。任何公开具有所需签名的方法的对象都可以用作事件目标。

**EventTarget**  
**EventSource**  
直接方法引用  
`MethodReference myReference`  
`+EventHandlerMethod()`  
`+MyMethod()`  
`myReference.Invoke()`

**图 8-4.** *调用无类型事件目标的方法*

使用对无类型目标的调用，使得对象的任何公共方法都有可能被用作事件处理程序，并且同一个方法可以同时注册为与不同事件源对象关联的不同事件的处理程序。

相对较新的语言，如 C# 和 Delphi Object Pascal，在语言层面支持方法引用。Ada 语言本身不支持方法引用，但 Garlan[¹] 描述了一种技术，可以为该语言添加对无类型对象调用的支持。Garlan 使用术语*隐式调用*来指代无类型对象调用。C++ 支持指向成员函数的指针，但将目标限制为特定的、编译时定义的类。清单 8-7 展示了一个示例：

**清单 8-7.** *C++ 中的无类型对象调用*

```cpp
// 声明支持项
typedef void (MyClass::*EventXHandler)();
MyClass* eventXTarget;
EventXHandler onEventX;

// 触发事件...
if (eventXTarget && onEventX)
    (*eventXTarget.*onEventX)();
```

使用这种 C++ 语法，分配给变量 `onEventX` 的方法必须属于 `MyClass`。也有人尝试以更连贯的方式在 C++ 中支持事件。ECO[²] 就是一个例子，它基于新的语言结构和类。一个预编译器将这些语言结构转换为 C++ 代码。

[¹]: David Garlan 和 Curtis Scott，“向传统编程语言添加隐式调用”（第 15 届国际软件工程会议论文集，马里兰州巴尔的摩，1993 年 5 月）。
[²]: Mads Haahr、Rene Meier、Paddy Nixon、Vinny Cahill 和 Eric Jul，“ECO 分布式事件模型中的过滤和可扩展性”（第 5 届并行与分布式系统软件工程国际研讨会论文集，爱尔兰利默里克，2000 年 6 月）。

## 通用方法



### 使用无类型对象调用

使用无类型对象调用时，调用方仅要求被调用方中存在一个具有给定签名的方法。方法签名的参数列表越短，它与其他对象公开的方法兼容的可能性就越大。最通用的签名是没有参数且没有返回值的签名，如下所示：

```
void f();
```

该方法可以有任意名称。具有此签名的方法是无类型调用世界中的通用语言，因此我称它们为*通用方法*。由于它们不引用任何类型，所有编程语言（理论上）都可以支持它们，前提是忽略语言之间调用约定的差异。调用约定规定了三条特定于语言和微处理器的规则：如何向方法传递参数、如何从方法获取返回值，以及被调用方法返回时由谁清理堆栈。

通用方法的签名毫不意外地被称为*通用签名*。在 EBS 中开发类时，公开参数列表尽可能短的方法通常是有利的，因为这样能提高复用潜力。理想情况下，所有方法都可能是通用的。当然，这通常不可能，但有时稍加预先考虑会有所帮助。例如，假设你正在创建一个具有两种状态（开和关）的 LED 组件。你可以公开方法 `SetState(bool)` 来打开或关闭 LED。虽然这个方法很有用，但你可能还想公开几个能达到相同目的的通用方法：

```
void TurnOn();
void TurnOff();
```

通用方法不仅更有可能被用作事件目标，而且使用起来也更简单，因为你无需担心参数问题。

## 反射

并非所有语言——即使是相对较新的语言——都直接支持方法引用。一个典型的例子是 Java。然而，这种语言确实支持*反射*，这是一种在运行时获取类和对象元数据的过程。你可以使用反射作为一种变通方法，通过内置类 `java.lang.reflect.Method` 直接调用无类型目标方法，从而获得对方法的直接引用。要使用 `Method` 对象触发事件，必须调用其 `invoke` 方法，并传入一个参数来标识要调用哪个对象。清单 8-8 中的 Java 代码片段展示了其要点。

**清单 8-8.** *在 Java 中使用反射向无类型目标触发事件*

```
public class EventSource {
    private java.lang.reflect.Method onEventX; // 要调用的方法
    private Object eventTarget;               // 拥有该方法的对象

    public void methodThatFiresAnEvent() {
        // 执行某些操作...
        // 触发一个事件
        if (onEventX == null) return;
        if (eventTarget == null) return;
        try {
            onEventX.invoke(eventTarget, null);
        }
        catch (Exception ex) {...}
        //...
    }
}
```

此示例展示了一个只能处理单个订阅者的事件源。要支持多播，你需要使用集合来存储 `Method` 和 `Object` 引用。传递给 `Method.invoke` 的第二个参数是一个可选的参数数组。

## 调用类型化目标

类型化对象调用使用以下实现模式：

```
ICallee calleeInstance;
// 初始化 calleeInstance...
// 通过接口调用方法
calleeInstance.methodName();
```

调用类型化目标就是通过接口调用目标对象的方法。调用方显然必须知道被调用方的类型（其类或其接口之一），因此类型化对象调用会在调用方和被调用方之间引入类型耦合——即使被调用的方法具有通用签名。

被调用的方法属于被调用方的类，或属于其实现的某个接口。根据被调用方的类或接口相对于调用方的定义位置，存在四种耦合场景，如图 8-5 至图 8-8 所示。

- **图 8-5.** *调用方和被调用方属于同一组件。*
- **图 8-6.** *被调用方组件耦合到调用方组件。*
- **图 8-7.** *调用方组件耦合到被调用方组件。*
- **图 8-8.** *调用方和被调用方组件都耦合到第三个组件。*

第一种情况不会引入组件级耦合，因为调用方和被调用方位于同一组件中。后三种情况则展示了组件之间的类型耦合。

除了打包依赖关系之外，类型化对象调用还给调用方增加了额外的依赖，因为调用方必须决定调用被调用方的哪个方法。在大多数情况下，这个决定是在编译时做出的，方法是将方法名称嵌入到调用方的代码中。如果将来某个时候，`ICallee` 中的方法名称被更改，或者在 `ICallee` 的重构过程中该方法被移到了另一个接口，调用方的代码将会出错。

尽管存在这些依赖关系，类型化对象调用在编程社区中仍然根深蒂固。事实上，类型化对象调用是面向对象编程范式的核心。大量设计模式都基于它，并且所有面向对象编程语言都支持它。

## 类型化对象调用的缺点

让我们通过一个例子更仔细地看看类型化对象调用耦合的影响。假设你购买了由不同供应商开发的两个组件 A 和 B。再假设 A 以类型化对象调用的方式触发事件；换句话说，A 通过一个输出接口进行调用。你想在系统中一起使用 A 和 B，将 A 触发的事件连接到 B。假设 A 使用输出接口 `Interface1` 来调用方法 `M1`。组件 B 实现了另一个不同的接口 `Interface2`，其方法 `M2` 将被用作事件处理程序。

由于 A 的输出接口与 B 的接口不匹配（因为 A 和 B 的两个供应商彼此不了解），因此无法直接将 A 连接到 B。解决方案是创建一个*适配器*组件，该组件在一侧暴露 A 可以调用的适当接口，在另一侧调用 B 的适当接口和方法。图 8-9 中的信号图显示了连接 A 和 B 所需的适配器。

如果使用类型化对象调用，A 能够直接与 B 互操作的唯一方式是 A 通过 B 实现的输出接口进行调用。换句话说，A 必须是为适配 B 而量身定制的。或者，你可以换个角度说，要将 B 与 A 一起使用，B 必须实现 A 所调用的接口。无论哪种方式，组件 A 和 B 的开发都必须了解彼此。

虽然适配器通常是一个非常简单的类，但它仍然是一个新类，其唯一目的是作为解决事件源和目标之间不匹配所导致问题的变通方法。在 EBS 中，你将需要连接大量不兼容的部件，因此最终会得到无数个适配器。

**图 8-9.** *使用自定义适配器连接不兼容的组件*

除了这些额外添加的适配器所带来的杂乱之外，无类型对象调用还有一个严重的缺点。假设你有两个相同的组件 A 和 B。你希望 A 的 `M1` 事件通知在 C 上执行一项操作，而 B 的事件通知在 C 上执行另一项操作。举个例子，假设 A 和 B...



`are simple UI Button controls.` 这些按钮在被点击时会触发传出调用 `Interface1.M1`。假设 `C` 暴露了接口 `Interface1`，并且你需要 `A` 和 `B` 在两个按钮被点击时调用 `C` 的不同方法。那么你需要按照图 8-10 所示的方式连接系统。

问题在于，你不希望 `B` 调用与 `A` 相同的方法。组件 `C` 必须两次实现 `Interface1`，并提供独立的实现，这在任何面向对象语言中都是不允许的（而且理由充分！）。唯一的解决方案是通过一个适配器来路由 `A` 或 `B` 的传出信号，并让 `C` 实现一个单独的接口（我称之为 `InterfaceX`），该接口支持与 `Interface1` 完全相同的功能，但名称不同，如图 8-11 所示。

**图 8-10.** *类型化对象调用无法处理的情况*

**图 8-11.** *使用适配器解决图 8-10 所示的问题*

如果系统中有大量按钮，最终可能会需要大量适配器。尽管存在缺点，但类型化对象调用有时仍比非类型化对象调用更优。以下列表展示了类型化对象调用的优点：

-   支持多态。
-   在源和目标之间定义了清晰的契约。
-   所有面向对象语言都支持。

以下是类型化对象调用的缺点：

-   通常需要修改类（通常通过实现接口）才能作为事件目标。
-   要求事件源预先了解它们将要调用的接口。
-   在事件源类上引入了类型耦合。
-   对于许多情况来说过于复杂。
-   阻止目标以不同方式处理同一类型的事件，因为目标只能实现一个给定的接口一次。
-   要求事件源知道要调用目标接口的哪些方法。

基于这些优缺点，在以下情况下，非类型化对象调用通常更可取：

-   当事件源只调用目标的一个方法时
-   当事件目标对同一事件类型使用多个处理方法时
-   当你不想在调用方和被调用方之间引入类型耦合时
-   当你无法或不想更改目标类以使其成为事件目标时

在以下情况下，类型化对象调用通常更可取：

-   当事件源调用目标的多个方法时
-   当需要目标以多态方式处理事件时
-   当你想使用契约来指定交互约束时

当组件通过基于单个非类型化对象调用的事件进行交互时，唯一规范交互的契约是被调用方法的签名。当预期交互复杂时，基于接口的事件通知模型通常更合适。

## 用于检索数据的通知

在大多数情况下，通知采用推送模型，有点像将瓶子扔进大海里的消息。发送方不依赖接收方对通知的反应，甚至不关心是否有接收方。接收方以*响应式*模式运行，除非收到事件通知，否则基本上不执行任何操作。在这种推送模型中，通常是发送方将数据传递给接收方（假设数据确实被传输）。

但也可以使用通知采用拉取模型，从订阅者处检索数据。通过使用事件来推送和拉取数据，你现在就有了一种方法，可以用通知替换几乎所有跨组件边界的过程调用：一些调用将推送数据，另一些将拉取数据，还有一些可能两者兼有。



请记住，使用通知从订阅者拉取数据违反了基本的事件交互模式：发送者不仅是在向世界广播信息，还希望至少从一个订阅者那里得到回复。如果没有订阅者，发送者可能需要采取特殊的行动方案。例如，如果发送者使用通知来请求一个布尔变量的值，在没有接收者的情况下，发送者可能会使用一个默认值。使用默认值只是其中一种行动方案。发送者可以执行多种操作，包括将此次事件记录为错误、抛出异常、触发替代事件，以及提示用户。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**272**

## 第 8 章 ■ 事件触发的机制

在拉取模式下使用通知时，另一个问题可能出现在有多个接收者的情况下，因为接收者可能会相互覆盖彼此的返回值。如果预期有多个接收者，通知的有效载荷应包含一个`Envelope`（或等效的数据结构），如第 4 章末尾所述。协调和解释返回的值是发送者的职责。

与其使用事件通知从接收者那里检索数据，你可以采用一种依赖两个独立通知的替代设计模式，下一节将对此进行描述。

尽管存在多个订阅者会引发问题，但在拉取模式下使用通知仍然是有用的，因为它们将发送者与接收者解耦。即使是在打包在一起的对象之间，通知也能被有利地使用。假设`A`和`B`是最终会被打包在一起的对象，并且`A`需要来自`B`的数据。如果你在`A`中嵌入对`B`的直接方法调用，就会使`A`与`B`产生类型耦合。没有`B`，你将无法测试`A`。而使用事件和通知，你可以分别开发和测试`A`和`B`，各自使用自己的测试夹具。

一个使用通知从接收者检索信息的 C#示例是`Closing`通知，它由`Form`对象发送。当用户点击窗体标题栏上的关闭框时，窗体触发一个`Closing`事件。该通知携带一个类型为`System.ComponentModel.CancelEventArgs`的有效载荷对象。该对象暴露了一个`Cancel`字段，如果接收者希望否决该事件并阻止窗体关闭，可以设置该字段。一个 Java 示例包括`Vetoable`通知，这些通知在受约束属性即将更改之前发送给订阅者。任何订阅者都可以通过抛出异常来否决更改，该异常会被事件源捕获。该异常在概念上向发送者返回一个值，表示否决。

使用通知从订阅者获取信息，仅当通知是通过过程调用传递时才可能实现。当使用消息传递通知时，获取数据是不可能的，因为消息数据只能单向流动：从发送者到接收者。要将数据返回给发送者，订阅者必须求助于自己的次级通知。

如前所述，当发送者期望从订阅者那里返回值时，还存在一个问题：如果没有订阅者怎么办？在发送者方面，有四种常见的解决方案可供使用：

- 如果可能，继续使用安全的默认值。
- 尝试替代操作。
- 抛出异常。
- 停止系统。

继续使用安全的默认值是最常见的技术，但仅当存在这样的值时才可行。是否存在*安全的默认值*严格依赖于应用程序。例如，考虑一个用于获取整数值的事件通知。返回值`0`可能是一个安全的默认值，但也许连这个值也可能不安全，从而阻止系统继续运行。

如果一个事件没有订阅者，并且没有可用的安全默认值，发送者或许可以通过采取替代操作来继续。常见的选择有



• 触发一个备用或替代事件。
• 调用一个方法来计算回退值。

`清单 8-9` 展示了在没有监听器可用时，使用这两种技术的 C# `Fire` 方法。

**清单 8-9.** *C# 在没有监听器可用时采取替代操作的 Fire 方法*

```csharp
public delegate string MyDelegate();

public event MyDelegate OnEventX;

public event MyDelegate OnEventY;

// 如果没有订阅者，尝试一个不同的事件
string FireEventX1()
{
    if (OnEventX != null)
        return OnEventX();
    return FireEventY(); // 一个备用或替代事件
}

// 如果没有订阅者，返回一个默认值
string FireEventX2()
{
    if (OnEventX != null)
        return OnEventX();
    return DoSomethingElse();
}

string FireEventY()
{
    if (OnEventY != null)
        return OnEventY();
}

// 计算一个默认或回退值
string DoSomethingElse()
{
    return "";
}
```

`清单 8-10` 展示了在没有监听器可用时，使用这两种技术的 VB .NET `Fire` 方法。

**清单 8-10.** *VB .NET 在没有监听器可用时采取替代操作的 Fire 方法*

```vbnet
Public Delegate Function MyDelegate() As String

Public OnEventX As MyDelegate

Public OnEventY As MyDelegate

' 如果没有订阅者，尝试一个不同的事件
Function FireEventX1() As String
    If Not OnEventX Is Nothing Then
        Return OnEventX()
    Else
        Return FireEventY() ' 一个备用或替代事件
    End If
End Function

' 如果没有订阅者，返回一个默认值
Function FireEventX2() As String
    If Not OnEventX Is Nothing Then
        Return OnEventX()
    Else
        Return DoSomethingElse()
    End If
End Function

Function FireEventY() As String
    If Not OnEventX Is Nothing Then
        Return OnEventX()
    End If
End Function

' 计算一个默认或回退值
Function DoSomethingElse() As String
    Return ""
End Function
```

**VB .NET 事件无法返回值**

C# 事件和 VB .NET 的 `Event` 关键字之间有一个微小但重要的区别。在 C# 中，事件可以定义返回值。在 VB .NET 中，不允许 `Event` 定义返回值。在 VB .NET 中，要触发一个定义了返回值的事件，你必须使用委托。示例如下：

```vbnet
Public Delegate Function MyDelegate() As String

Public OnEventX As MyDelegate

Function FireEventX() As String
    If Not OnEventX Is Nothing Then
        Return OnEventX() '使用委托触发事件
    End If
End Function
```

当没有监听器可用且没有替代操作方案时，发送方可能需要抛出一个异常。可以为此定义一个特殊的异常，例如 `ExceptionNoSubscribersAvailable`。异常处理程序可能会通过通知最终用户、在日志中记录条目，甚至关闭系统来做出反应。

## 两个通知可能比一个更好

如你所见，使用通知来检索数据存在缺点。除了在缺少订阅者时如何继续处理的问题外，另一个问题是通知通常必须使用同步过程调用来发送。当发送方请求数据时，它通常必须阻塞并等待，直到订阅者返回控制权。

一种替代技术基于使用两个通知来实现发送通知并获取数据的原始目标。如果 A 是事件源，B 是返回数据的事件目标，图 8-12 中的示意图展示了这两个通知。

当 A 发送 `DataRequest` 通知时，发送方会阻塞。一旦 B 获取到请求的数据，它会向 A 发起一个可重入的 `DataReturned` 回调，而 A 此时仍阻塞在最初的 `DataRequest` 调用上。以这种方式使用同步调用可能很繁琐，并且 B 对 A 的调用要求 A 是可重入的。另一种方法是使用从 A 到 B 的异步调用，如图 8-13 所示。

使用异步调用，A 可以继续其内部任务，同时 B 处理 `DataRequest` 通知。当 A 需要来自不同订阅者的信息时，这种技术甚至更强大。它可以使用单独的异步调用向所有必要的订阅者触发事件，这样接收者中的所有工作都是并行执行，而不是顺序执行。

**图 8-12.** *使用两个通知来检索数据*

**图 8-13.** *使用从 A 到 B 的异步调用*

## 避免死锁

在具有可重入调用或并发代码的系统中，除非你采取预防措施，否则总是存在死锁的可能性。死锁通常是由错误使用进程同步原语（如监视器）引起的。在设计一个向外界触发事件的对象或组件时，你必须特别小心在何处使用与触发事件相关的资源锁。在基于事件的代码中避免死锁的首要规则是：永远不要在锁定资源后触发事件。

原因显而易见：你无法预测谁会处理这些通知，并且事件处理程序有可能需要这个被锁定的资源。就可锁定资源而言，有两种基本类型：代码和数据。`清单 8-11` 和 `清单 8-12` 展示了*不应该*做什么，因为它们在触发事件之前锁定了一段代码。被锁保护的代码段称为*临界区*，在任何给定时间，只有一个线程可以进入该区域。

**清单 8-11.** *锁定资源然后触发事件的 C# 示例*

```csharp
// 不要这样做！
public class EventSource
{
    public delegate void SomethingHappenedHandler();
    public event SomethingHappenedHandler OnSomethingHappened;

    public void M1()
    {
        lock (this)
        {
            if (OnSomethingHappened != null)
                OnSomethingHappened();
        }
    }
}
```

**清单 8-12.** *锁定资源然后触发事件的 VB .NET 示例*

```vbnet
' 不要这样做！
Public Class BadEventSource
    Public Delegate Sub SomethingHappenedHandler()
    Public OnSomethingHappened As SomethingHappenedHandler

    Public Sub M1()
        SyncLock (Me)
            If Not OnSomethingHappened Is Nothing Then
                OnSomethingHappened()
            End If
        End SyncLock
    End Sub
End Class
```

如果某个 `SomethingHappened` 订阅者在处理事件通知时直接或间接导致调用了 `BadEventSource.M1`，那么代码锁可能会导致死锁。

另一种类型的死锁即使在没有可重入调用的情况下也可能发生，即当事件源锁定了与其他对象或组件共享的资源时。例如，假设 S 是一个文件，A 是一个事件源，B 是一个事件订阅者。假设 A 锁定 S 以获得独占访问权，然后使用同步调用向 B 触发一个事件。当 B 收到事件通知时，假设它需要访问 S 才能完成其工作并将控制权返回给 A。显然，系统将会冻结，B 将永远等待 A 释放对 S 的锁。同样，解决方案是设计 A，使其在触发事件时不需要锁定 S。

## 处理来自目标对象的异常

当使用过程调用触发事件时，事件目标对象有可能在处理事件时抛出异常，从而中断正常的通知序列。事件源可能需要防御性地编码，并准备好处理事件目标对象抛出的异常。你必须考虑两种问题：

1.  如果发生异常该怎么办
2.  如何继续处理



对于前一个问题，你可能需要触发一个不同的事件或调用一个回退方法。对于后一个问题，可选方案包括：不采取任何操作、让异常沿调用栈向上传播、抛出一个新类型的异常、通知操作员以及记录异常。

## 使用共享资源

除了使用消息或过程调用来发送通知，你还可以使用共享资源。

如前所述，消息实际上是共享资源传递的一种特例，因为发送者和接收者共享用于传递消息的通信通道。让我们看看如何使用其他类型的共享资源来触发事件。

### 共享内存

共享内存长期以来一直被用于分布式系统中，以允许不同进程交换信息。值得注意的是，从基于事件的程序员的角度来看，通过共享内存传递的信息看起来就像事件通知。为什么？原因如下：

- 发送者就像一个事件源，因为它发出信息时并不知道潜在的接收者会如何处理它。
- 接收者看起来像订阅者，因为它们监控共享内存，等待信息出现。

发送者和接收者必须在共享内存中约定一个指定的*会合区域*。当通知信号被写入会合区域时，订阅者在处理完该信号后必须以某种方式*清除它*；否则，订阅者将进入无限循环，并不断尝试反复处理该通知。如果会合区域是一个单字节，*清除*操作可能涉及将该字节设置为`0`。如果该区域是一个数据结构，你可以指定一个单独的字节作为信令标志。你应该使用信号量或其他进程同步机制来保护该标志，以防止发送者和订阅者同时写入。图 8-14 展示了一个支持单播事件的可行解决方案。

**会合**

发送者

会合

接收者

-`IsNotificationPending` : Boolean

`FireEvent()`

检查`IsNotificationPending()`

-`NotificationPayload` : String

检查`IsNotificationPending()`

写入`Payload()`

等待直到

设置`Notification Flag()`

`IsNotificationPending` 为清除

阻塞直到

获取`Payload()`

`IsNotificationPending` 被设置

设置`IsNotificationPending()`

**图 8-14.** *使用共享的会合对象发送通知*

定义了一个名为`Rendezvous`的类来协调发送者和接收者。`Rendezvous`的一个实例存储在共享内存中的某个给定位置，该位置对发送者和接收者都是已知的。

一个名为`IsNotificationPending`的标志协调对`Rendezvous`负载的访问。当发送者希望发送通知时，它必须等待该标志被清除，这表明接收者已读取了上次发送的通知。一旦标志被清除，发送者可以将通知负载写入`Rendezvous`对象，然后设置通知标志。接收者监控通知标志。

当发现标志被设置时，接收者获取通知负载，然后清除该标志。

清单 8-13 展示了一个 C# 实现。

**清单 8-13.** *使用简单的共享 C# 会合对象传递通知*

```
public class Rendezvous
{
    bool isNotificationPending;
    public bool IsNotificationPending
    {
        get {return isNotificationPending;}
        set { lock(this) { isNotificationPending = value; } }
    }

    string notificationPayload;
    public string NotificationPayload
    {
        get {return notificationPayload;}
        set {notificationPayload = value;}
    }
}

public class Sender
{
    Rendezvous sharedMemory;
    public Sender(Rendezvous theSharedMemory)
    {
        sharedMemory = theSharedMemory;
    }

    int notificationCount = 0;
    public void FireEvent()
    {
        while (sharedMemory.IsNotificationPending)
```



```csharp
Thread.Sleep(10); // 等待接收方读取上一条通知

// 触发事件
string payload = string.Format("Notification {0}", notificationCount++);
sharedMemory.NotificationPayload = payload;
sharedMemory.IsNotificationPending = true;
```

```csharp
public class Receiver
{
    Rendezvous sharedMemory;
    public bool terminationRequested;

    public Receiver(Rendezvous theSharedMemory)
    {
        sharedMemory = theSharedMemory;
    }

    public void Run()
    {
        while (!terminationRequested)
        {
            WaitForNotifications();
            Thread.Sleep(10);
        }
    }

    void WaitForNotifications()
    {
        if (sharedMemory.IsNotificationPending)
        {
            // 发现通知：获取负载
            string s = sharedMemory.NotificationPayload;
            // 标记通知已被读取
            sharedMemory.IsNotificationPending = false;
        }
    }
}
```

此实现假设 `Sender` 和 `Receiver` 在同一进程的不同线程中运行。该类使用 C# 的 `lock` 来保护共享同一 `Rendezvous` 实例的不同线程对 `IsNotificationPending` 的并发写入。`lock` 在修改该属性的代码周围形成了一个临界区。在本例中，`lock` 并非严格必要，因为发送方和接收方保证在不同时间设置该标志的值。原因如下：发送方只能在标志值为 `false` 时设置它，而接收方只能在标志值为 `true` 时清除它。

此实现的一个问题是，如果接收方尚未读取上一条通知，发送方就无法发送新通知。从时间角度来看，发送方基本上受制于接收方。

这种情况类似于使用同步过程调用发送通知：发送方会阻塞，直到接收方的事件处理方法完成。

要消除共享内存通知的时间限制，可以修改 `Rendezvous` 对象，添加一个内部队列来存储通知。发送方只能向队列添加项目，接收方只能从中移除项目。图 8-15 中的示意图展示了所涉及的交互过程。

**图 8-15.** *使用带队列的共享 Rendezvous 发送通知*

清单 8-14 和清单 8-15 展示了 C# 和 VB .NET 的实现。

**清单 8-14.** *使用带队列的 Rendezvous 对象的 C# 示例*

```csharp
public class Rendezvous
{
    public bool IsNotificationPending
    {
        get { return notificationQueue.Count > 0; }
    }

    Queue notificationQueue = new Queue();

    public void AddNotification(string thePayoad)
    {
        lock(this)
        {
            notificationQueue.Enqueue(thePayoad);
        }
    }

    public string RemoveNotification()
    {
        lock(this)
        {
            return notificationQueue.Dequeue() as string;
        }
    }
}

public class Sender
{
    Rendezvous sharedMemory;
    public Sender(Rendezvous theSharedMemory)
    {
        sharedMemory = theSharedMemory;
    }

    int notificationCount = 0;

    public void FireEvent()
    {
        string payload = string.Format("Notification {0}", notificationCount);
        notificationCount += 1;
        sharedMemory.AddNotification(payload);
    }
}

public class Receiver
{
    Rendezvous sharedMemory;
    public bool terminationRequested;

    public Receiver(Rendezvous theSharedMemory)
    {
        sharedMemory = theSharedMemory;
    }

    public void Run()
    {
        while (!terminationRequested)
        {
            WaitForNotifications();
            System.Threading.Thread.Sleep(10);
        }
    }

    void WaitForNotifications()
    {
        if (!sharedMemory.IsNotificationPending) return;

        // 发现通知：获取负载
        string s = sharedMemory.RemoveNotification();
        ProcessNotification(s);
    }

    void ProcessNotification(string s) { }
}
```



**清单 8-15.** *使用队列化汇合对象的 VB .NET 示例*

```vbnet
Public Class Rendezvous

    Public ReadOnly Property IsNotificationPending() As Boolean
        Get
            Return notificationQueue.Count > 0
        End Get
    End Property

    Dim notificationQueue As New Queue

    Public Sub AddNotification(ByVal thePayoad As String)
        SyncLock (Me)
            notificationQueue.Enqueue(thePayoad)
        End SyncLock
    End Sub

    Public Function RemoveNotification() As String
        SyncLock (Me)
            Return CStr(notificationQueue.Dequeue())
        End SyncLock
    End Function

End Class

Public Class Sender

    Dim sharedMemory As Rendezvous

    Public Sub New(ByVal theSharedMemory As Rendezvous)
        sharedMemory = theSharedMemory;
    End Sub

    Dim notificationCount As Integer = 0

    Public Sub FireEvent()
        Dim payload As String = String.Format("Notification {0}", notificationCount)
        notificationCount += 1
        sharedMemory.AddNotification(payload)
    End Sub

End Class

Public Class Receiver

    Private sharedMemory As Rendezvous
    Public terminationRequested As Boolean

    Public Sub New(ByVal theSharedMemory As Rendezvous)
        sharedMemory = theSharedMemory
    End Sub

    Public Sub Run()
        While Not terminationRequested
            WaitForNotifications()
            System.Threading.Thread.Sleep(10)
        End While
    End Sub

    Sub WaitForNotifications()
        If Not sharedMemory.IsNotificationPending Then Return
        ' notification found: get the payload
        Dim s As String = sharedMemory.RemoveNotification()
        ProcessNotification(s)
    End Sub

    Sub ProcessNotification(ByVal s As String)
    End Sub

End Class
```

`Rendezvous` 类使用 C# 锁来保护临界区。锁仅在线程级别有效，因此如果 `Sender` 和 `Receiver` 位于不同进程中，则需要使用信号量或其他进程同步对象。

为了处理多个接收者，你可以修改 `Rendezvous` 对象来管理订阅流程。当接收者订阅时，`Rendezvous` 对象可能会将新订阅者添加到一个内部列表，然后创建一个队列，用于写入该订阅者的通知。每次发送者调用 `AddNotification` 添加通知时，`Rendezvous` 对象都会将其添加到所有订阅者的队列中。`Rendezvous` 对象还可以处理通知过滤。

共享内存通知通常仅以单播模式使用，因为当有多个订阅者时会变得很繁琐。多播模式的问题在于订阅者通常通过监视共享内存中指定的汇合区域来等待通知。要支持多个订阅者，你需要确保每个订阅者都有不同的信号标志。这意味着订阅者需要理解他们可能不是唯一访问通知数据的对象，并且必须遵守某些规则以防止相互干扰。

## 共享文件

使用文件作为共享资源是一种相当简单（尽管效率不高）的发送通知方式。你可以使用文件在同一台机器或不同机器上的进程之间发送通知。在第一种情况下，你可以使用单个文件。最简单的技术是让发送者将通知负载保存到一个共享文件中。订阅者显然必须知道文件名和目录。订阅者监视该目录，等待文件出现。当文件出现时，订阅者读取文件内容，然后删除该文件。图 8-16 中的图表显示了时序。

```
Sender                     File System                     Receiver
  |                            |                              |
FireEvent()                    |                              |
  |                            |                              |
  |--- 检查共享文件是否存在() --->|                  |
  |                            |                              |
  |--- 检查共享文件是否存在() --->|                  |
  |                            |                              |
  |--- 写入临时文件() --->|                             |
  |                            |                              |
  |--- 将临时文件重命名为共享文件() --->|                |
  |                            |                              |
  |                            |                              |--- 等待直到共享文件出现
  |                            |                              |
  |                            |                              |--- 读取共享文件()
  |                            |                              |
  |                            |                              |--- 删除共享文件()
  |                            |                              |
```



**图 8-16.** *同一台机器上进程间使用共享文件*

发送方将通知负载写入共享文件夹中的一个临时文件。文件写入完成后，其名称会被更改为共享文件的指定名称。文件系统将`Rename`命令作为不可中断的命令执行，因此接收方在临时文件完全写入、关闭、重命名并准备好读取之前，不会看到共享文件出现。这种重命名策略使发送方和接收方无需处理文件锁。

这种简单方法的一个显著问题是，在订阅者读取完上一个通知之前，发送方无法发送后续通知。有两种典型的解决方案。最简单的方法是使用多个文件，并按照编号方案命名。另一种方法是使用单个文件，但采用新规则，允许该文件包含多个通知。

使用多个文件时，发送方采用与前一个序列图相同的方法，但会为每个发送的通知创建一个新的共享文件，并使用预定义的命名序列。它可能会创建名为`SharedFile000`、`SharedFile001`等的文件。接收方在读取每个文件后会将其删除。清单 8-16 和清单 8-17 展示了 C# 和 VB .NET 中的实现。

**清单 8-16.** *在 C# 中使用编号文件触发事件*

```csharp
public class Sender
{
    string sharedDirectory;
    int fileNumber = 0;

    public Sender(string theSharedDirectory)
    {
        sharedDirectory = theSharedDirectory;
        if (!System.IO.Directory.Exists(theSharedDirectory))
            System.IO.Directory.CreateDirectory(theSharedDirectory);
    }

    public void FireEvent(string thePayload)
    {
        string tempFileName = sharedDirectory + @"\temp";
        // 创建临时文件
        System.IO.StreamWriter writer = new System.IO.StreamWriter(tempFileName);
        writer.WriteLine(thePayload);
        writer.Close();

        string fileName = string.Format(@"{0}\File{1:000}", sharedDirectory, fileNumber);
        // 重命名文件
        System.IO.File.Move(tempFileName, fileName);
        fileNumber++;
        if (fileNumber > 999)
            fileNumber = 0;
    }
}

public class Receiver
{
    public bool terminationRequested;
    private string sharedDirectory;
    private int fileNumber = 0;

    public Receiver(string theSharedDirectory)
    {
        sharedDirectory = theSharedDirectory;
    }

    public void Run()
    {
        while (!terminationRequested)
            WaitForNotifications();
    }

    void WaitForNotifications()
    {
        WaitForFile();
        System.Threading.Thread.Sleep(10);
    }

    void WaitForFile()
    {
        string fileName = string.Format(@"{0}\File{0:000}", sharedDirectory, fileNumber);
        if (!System.IO.Directory.Exists(sharedDirectory)) return;
        if (!System.IO.File.Exists(fileName)) return;

        // 读取共享文件
        System.IO.StreamReader reader = new System.IO.StreamReader(fileName);
        string payload = reader.ReadLine();
        reader.Close();

        // 删除文件
        System.IO.File.Delete(fileName);

        // 更新文件编号
        fileNumber++;
        if (fileNumber > 999)
            fileNumber = 0;

        FireNotificationReceived(payload);
    }

    public delegate void NoticationReceivedHandler(string thePayload);
    public event NoticationReceivedHandler OnNotificationReceived;

    void FireNotificationReceived(string thePayload)
    {
        if (OnNotificationReceived != null)
            OnNotificationReceived(thePayload);
    }
}

public class SharedFileSystem
{
    System.Threading.Thread receiverThread;
    string sharedDirectory = @"c:\MyDirectory";
    Sender sender;
    Receiver receiver;

    public SharedFileSystem()
    {
        sender = new Sender(sharedDirectory);
        receiver = new Receiver(sharedDirectory);
        receiverThread = new System.Threading.Thread(
            new System.Threading.ThreadStart(receiver.Run));
        receiverThread.Start();
    }

    public void Stop()
    {
        // 停止订阅者线程
        receiver.terminationRequested = true;
    }

    public void FireEvent()
    {
        // 从发送方向接收方发送通知
        sender.FireEvent(DateTime.Now.ToString());
    }
}
```



