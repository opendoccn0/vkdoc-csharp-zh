# 十八、中介

我们编写的大部分代码都有不同的组件（类）通过直接引用相互通信。但是，也有不希望对象一定意识到对方存在的情况。或者，也许你*确实*希望他们知道彼此，但是你仍然不希望他们通过引用进行交流，因为一旦你保持和持有对某个对象的引用，你就延长了该对象的寿命，超过了最初可能期望的寿命（当然，除非它是一个`WeakReference`）。

因此，中介是一种促进组件间通信的机制。自然地，中介本身需要能够被参与的每个组件访问，这意味着它要么是一个公开可用的静态变量，要么只是一个注入到每个组件中的引用。

## 聊天室

典型的互联网聊天室是中介设计模式的经典例子，所以在进入更复杂的内容之前，让我们先实现它。

聊天室中参与者最简单的实现可以是

```cs
public class Person
{
  public string Name;
  public ChatRoom Room;
  private List<string> chatLog = new List<string>();

  public Person(string name) => Name = name;

  public void Receive(string sender, string message)
  {
    string s = $"{sender}: '{message}'";
     WriteLine($"[{Name}'s chat session] {s}");
     chatLog.Add(s);
  }

  public void Say(string message) => Room.Broadcast(Name, message);

  public void PrivateMessage(string who, string message)
  {
    Room.Message(Name, who, message);
  }
}
```

所以我们有一个拥有`Name`（用户 ID）、聊天日志和对实际`ChatRoom`的引用的人。我们有一个构造函数和三个方法：

*   允许我们接收信息。通常，该功能会在用户的屏幕上显示消息，并将其添加到聊天日志中。

*   `Say()`允许此人向房间里的每个人广播消息。

*   `PrivateMessage()`是私人信息传递功能。您需要指定邮件收件人的姓名。

`Say()`和`PrivateMessage()` <sup>1</sup> 都只是对聊天室的中继操作。说到这里，让我们实际实现一下`ChatRoom`——这并不特别复杂。

```cs
public class ChatRoom
{
  private List<Person> people = new List<Person>();

  public void Broadcast(string source, string message) { ... }
  public void Join(Person p) { ... }
  public void Message(string source, string destination,
    string message) { ... }
}
```

所以，我决定在这里用指针。`ChatRoom` API 非常简单：

*   让一个人加入房间。我们不打算实现`Leave()`，而是将这个想法推迟到本章的后续例子中。

*   将消息发送给每个人…嗯，不完全是每个人：我们不需要将消息发送回发送它的人。

*   `Message()`发送私人信息。

`Join()`的实现如下：

```cs
public void Join(Person p)
{
  string joinMsg = $"{p.Name} joins the chat";
  Broadcast("room", joinMsg);

  p.Room = this;
  people.Add(p);
}
```

就像经典的 IRC 聊天室一样，我们向房间里的每个人广播某人已经加入的消息。`Broadcast()`的第一个参数，即`origin`参数，在本例中被指定为“`room`”，而不是被加入的人。然后，我们设置此人的`room`参考，并将他们添加到房间中的人员列表中。

现在，让我们看看`Broadcast()`：这是向每个房间参与者发送消息的地方。记住，每个参与者都有自己的处理消息的`Person.Receive()`方法，所以实现有些琐碎：

```cs
public void Broadcast(string source, string message)
{
  foreach (var p in people)
    if (p.Name != source)
      p.Receive(source, message);
}
```

我们是否想要阻止广播信息被转发给我们自己是一个争论点，但我在这里积极地避免它。不过，其他人都明白这一点。

最后，这里是用`Message()`实现的私有消息：

```cs
public void Message(string source, string destination, string message)
{
  people.FirstOrDefault(p => p.Name == destination)
    ?.Receive(source, message);
}
```

这会在`people`列表中搜索收件人，如果找到了收件人（因为谁知道呢，他们可能已经离开房间了），就会将消息发送给那个人。

回到`Person`对`Say()`和`PrivateMessage()`的实现，它们是：

```cs
public void Say(string message) => Room.Broadcast(Name, message);

public void PrivateMessage(string who, string message)
{
  Room.Message(Name, who, message);
}
```

至于`Receive()`，这是一个在屏幕上显示消息并将其添加到聊天日志的好地方：

```cs
public void Receive(string sender, string message)
{
  string s = $"{sender}: '{message}'";
  WriteLine($"[{Name}'s chat session] {s}");
  chatLog.Add(s);
}
```

我们在这里做了额外的工作，不仅显示消息来自谁，还显示我们当前在谁的聊天会话中——这将有助于诊断谁在何时说了什么。

这是我们将要经历的场景：

```cs
var room = new ChatRoom();

var john = new Person("John");
var jane = new Person("Jane");

room.Join(john);
room.Join(jane);

john.Say("hi room");
jane.Say("oh, hey john");

var simon = new Person("Simon");
room.Join(simon);
simon.Say("hi everyone!");

jane.PrivateMessage("Simon", "glad you could join us!");
```

以下是输出：

```cs
[john's chat session] room: "jane joins the chat"
[jane's chat session] john: "hi room"
[john's chat session] jane: "oh, hey john"
[john's chat session] room: "simon joins the chat"
[jane's chat session] room: "simon joins the chat"
[john's chat session] simon: "hi everyone!"
[jane's chat session] simon: "hi everyone!"
[simon's chat session] jane: "glad you could join us, simon"
```

这是聊天室操作的一个例子：

![img/476082_2_En_18_Figa_HTML.jpg](img/476082_2_En_18_Figa_HTML.jpg)

## 事件中介

在聊天室的例子中，我们遇到了一个一致的主题：每当有人发布消息时，参与者都需要通知。对于观察者模式来说，这似乎是一个完美的场景，这将在本书的后面讨论：中介者拥有一个所有参与者共享的事件；然后，参与者可以订阅该事件以接收通知，他们还可以引发该事件，从而触发所述通知。

让我们来看一个更简单的例子，而不是再次重做聊天室：想象一场有球员和足球教练的足球比赛。教练看到自己的球队得分，自然要恭喜球员。当然，他们需要一些关于这个事件的信息，比如*谁*进了球，以及他们到目前为止进了多少球。

# 事件驱动编程与MediatR简介

我们可以为任何类型的事件数据引入一个基类:

```cs
abstract class GameEventArgs : EventArgs
{
  public abstract void Print();
}
```

我特意添加了`Print()`来将事件的内容打印到命令行。现在，我们可以从这个类派生出一些与目标相关的数据:

```cs
class PlayerScoredEventArgs : GameEventArgs
{
  public string PlayerName;
  public int GoalsScoredSoFar;

  public PlayerScoredEventArgs
    (string playerName, int goalsScoredSoFar)
  {
    PlayerName = playerName;
    GoalsScoredSoFar = goalsScoredSoFar;
  }

  public override void Print()
  {
    WriteLine($"{PlayerName} has scored! " +
              $"(their {GoalsScoredSoFar} goal)");
  }
}
```

我们将再次构建一个中介器，但是它将有*没有*行为！说真的，有了事件驱动的基础设施，就不再需要它们了:

```cs
class Game
{
  public event EventHandler<GameEventArgs> Events;

  public void Fire(GameEventArgs args)
  {
    Events?.Invoke(this, args);
  }
}
```

如你所见，我们刚刚做了一个生成所有游戏事件的中心位置。生成本身是多态的:事件使用一个`GameEventArgs`类型，您可以针对应用中可用的各种类型来测试参数。`Fire()`实用程序方法只是帮助我们安全地引发事件。

我们现在可以构造`Player`类。一名球员有一个名字，他们在比赛中的进球数，当然还有一个仲裁人`Game`的参考:

```cs
class Player
{
  private string name;
  private int goalsScored = 0;
  private Game game;

  public Player(Game game, string name)
  {
    this.name = name;
    this.game = game;
  }

  public void Score()
  {
    goalsScored++;
    var args = new PlayerScoredEventArgs(name, goalsScored);
    game.Fire(args);
  }
}
```

`Player.Score()`方法是我们制作`PlayerScoredEventArgs`并发布给所有订阅者看的地方。谁得到这个事件？为什么，当然是一个`Coach`:

```cs
class Coach
{
  private Game game;

  public Coach(Game game)
  {
    this.game = game;

    // celebrate if player has scored <3 goals
    game.Events += (sender, args) =>
    {
      if (args is PlayerScoredEventArgs scored
          && scored.GoalsScoredSoFar < 3)
      {
        WriteLine($"coach says: well done, {scored.PlayerName}");
      }
    };
  }
}
```

`Coach`类的实现很简单；我们的教练连名字都没有。但是我们确实给了他一个构造函数，在那里创建了一个对游戏的`Events`的订阅，这样无论什么时候发生了什么，教练都可以在提供的 lambda 中处理事件数据。

注意 lambda 的参数类型是`GameEventArgs`——我们不知道一个球员是得分了还是被罚下了，所以我们需要一个 cast 来确定我们得到了正确的类型。

有趣的是，所有的魔法都发生在设置阶段:不需要明确地订阅特定的事件。客户端可以自由地使用它们的构造函数创建对象，然后当玩家得分时，就会发送通知:

```cs
var game = new Game();
var player = new Player(game, "Sam");
var coach = new Coach(game);
player.Score(); // coach says: well done, Sam
player.Score(); // coach says: well done, Sam
player.Score(); //
```

输出只有两行长，因为在第三个目标上，教练不再感兴趣了。

## MediatR 简介

MediatR 是许多在 .NET 中提供收缩包装中介实现的库之一。 <sup>2</sup> 它为客户端提供了一个中央`Mediator`组件，以及请求和请求处理程序的接口。它支持同步和异步/await 范例，并为定向消息和广播提供支持。

正如您可能已经猜到的，MediatR 被设计为使用 IoC 容器。它附带了如何让它在最流行的容器上运行的例子；对于我的例子，我将使用 Autofac。

第一步是一般性的:我们简单地在 IoC 容器下设置 MediatR，并通过它们实现的接口注册我们自己的类型。

```cs
var builder = new ContainerBuilder();
builder.RegisterType<Mediator>()
  .As<IMediator>()
  .InstancePerLifetimeScope(); // singleton

builder.Register<ServiceFactory>(context =>
{
  var c = context.Resolve<IComponentContext>();
  return t => c.Resolve(t);
});

builder.RegisterAssemblyTypes(typeof(Demo).Assembly)
  .AsImplementedInterfaces();
```

我们注册为单例的中央`Mediator`负责将请求路由到请求处理程序，并从它们那里获得响应。每个请求都应该实现`IRequest<T>`接口，其中`T`是该请求预期的响应类型。如果没有要返回的数据，可以使用非通用的`IRequest`来代替。

这里有一个简单的例子:

```cs
public class PingCommand : IRequest<PongResponse> {}
```

所以在我们简单的演示中，我们打算发送一个`PingCommand`并接收一个`PongResponse`。响应不必实现任何接口；我们将这样定义它:

```cs
public class PongResponse
{
  public DateTime Timestamp;

  public PongResponse(DateTime timestamp)
  {
    Timestamp = timestamp;
  }
}
```

将请求和响应连接在一起的粘合剂是 MediatR 的`IRequestHandler`接口。它有一个名为`Handle`的成员，接受一个请求和一个取消令牌，并返回调用结果:

```cs
[UsedImplicitly]
public class PingCommandHandler
  : IRequestHandler<PingCommand, PongResponse>
{
  public async Task<PongResponse> Handle(PingCommand request,
    CancellationToken cancellationToken)
  {
    return await Task
      .FromResult(new PongResponse(DateTime.UtcNow))
      .ConfigureAwait(false);
  }
}
```

注意前面使用的 async/await 范例，`Handle`方法返回一个`Task<T>`。如果您实际上不需要您的请求产生响应，那么您可以不使用`IRequestHandler`，而是使用`AsyncRequestHandler`基类，它的`Handle()`方法返回一个普通的非泛型`Task`。哦，如果你的请求是同步的，你可以从`RequestHandler<TRequest, TResponse>`类继承。

这就是实际设置两个组件并让它们通过中央中介进行对话所需要做的全部工作。请注意，中介本身并没有出现在我们创建的任何类中：它在幕后工作。

综上所述，我们可以如下使用我们的设置：

```cs
var container = builder.Build();
var mediator = container.Resolve<IMediator>();
var response = await mediator.Send(new PingCommand());
Console.WriteLine($"We got a pong at {response.Timestamp}");
```

您会注意到请求/响应消息是有目标的：它们被分派到单个处理程序。MediatR 还支持通知消息，可以将通知消息分派给多个处理程序。在这种情况下，您的请求需要实现`INotification`接口：

```cs
public class Ping : INotification {}
```

现在您可以创建任意数量的`INotificationHandler<Ping>`类来处理这些通知：

```cs
public class Pong : INotificationHandler<Ping>
{
    public Task Handle(Ping notification,
                       CancellationToken cancellationToken)
    {
        Console.WriteLine("Got a ping");
        return Task.CompletedTask;
    }
}
public class AlsoPong : INotificationHandler<Ping> { ... }
```

对于通知，我们不使用`Send()`方法，而是使用`Publish()`方法：

```cs
await mediator.Publish(new Ping());
```

在 MediatR 的官方维基页面上有更多关于 MediatR 的信息（[`https://github.com/jbogard/MediatR`](https://github.com/jbogard/MediatR)）。

## 摘要

中介设计模式就是要有一个中间组件，系统中的每个人都可以引用这个组件，并可以用它来相互通信。代替直接引用，通信可以通过标识符（用户名、唯一 id、GUIDs 等）进行。

中介器最简单的实现是一个成员列表和一个函数，它遍历列表并做它想要做的事情——无论是对列表的每个元素，还是有选择地。

更复杂的 Mediator 实现可以使用事件来允许参与者订阅（和取消订阅）系统中发生的事情。这样，从一个组件发送到另一个组件的消息可以被视为事件。在这种设置中，如果参与者对某些事件不再感兴趣或者如果他们将要完全离开系统，他们也很容易取消订阅这些事件。

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">
Footnotes

1. 在现实世界中，我可能会称这个方法为`PM()`，考虑到这个缩写已经变得如此普遍。
2. NuGet 上有 MediatR 源代码可以在[`https://github.com/jbogard/MediatR`](https://github.com/jbogard/MediatR)找到。
</aside>