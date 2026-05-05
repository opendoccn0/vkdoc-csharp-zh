# 排版后的内容

尽管标准 JavaBeans 事件模型通过调用监听器接口来传递通知，但 Java 也支持绕过接口，实现无类型对象调用。该技术需要使用反射来获取一个引用目标方法的 `java.reflect.Method` 对象。`java.reflect.Method` 类封装了方法引用。图 5-8 展示了事件源如何使用 `java.reflect.Method` 对象来调用目标方法，而无需使用目标对象的接口。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**160**

## 第 5 章 ■ 商业系统概览

**EventSource**

**EventListener**

`onEvent1` : `Method`

类

`+method1()`

`object1`: `EventSource`

`object2`: `EventListener`

对象

`onEvent1`: `Method`

`method1()`

**图 5-8.** *使用 `java.lang.Method` 对象直接调用目标方法*

使用 `java.reflect.Method` 进行无类型对象调用时，目标对象不再需要实现任何特殊接口来满足事件模型。事件源拥有一个 `java.reflect.Method` 字段，该字段可以持有任何类的任何方法的引用。在运行时，该字段被设置为引用特定目标的特定方法。清单 5-13 展示了一个使用 `java.reflect.Method` 的事件源的简单实现。

**清单 5-13.** *支持无类型对象调用的 JavaBeans 事件源*

```
public class EventSource {

    private Object onMyCustomEventTarget;

    private java.lang.reflect.Method onMyCustomEvent;

    public void setOnMyCustomEvent(Object theTarget,
                                   java.lang.reflect.Method theMethod) {
        onMyCustomEventTarget = theTarget;
        onMyCustomEvent = theMethod;
    }

    public void fireEvent1( ) {
        if (onMyCustomEvent == null)
            return;
        if (onMyCustomEventTarget == null)
            return;
        MyCustomEvent e = new MyCustomEvent(this);
        Object[ ] arguments = new Object[ ] {e};
        try {
            onMyCustomEvent.invoke(onMyCustomEventTarget, arguments);
        }
        catch (Exception ex) { }
    }
}
```

事件源类包含一个名为 `OnMyCustomEvent` 的事件，你可以通过 `setOnMyCustomEvent` 方法进行设置。对于每个事件，该类需要两个字段：一个用于存储要调用的方法，另一个用于存储要调用该方法的目标对象。你可以通过将目标方法和对象的管理封装到一个单独的类（我将其称为 `Delegate`）中来改进此实现。清单 5-14 展示了一种可能的实现。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 商业系统概览

**161**

**清单 5-14.** *Java 中的委托类，用于处理方法引用的管理*

```
public class Delegate {

    private Object targetObject;

    private java.lang.reflect.Method targetMethod;

    private Class[ ] parameterTypes;

    public Delegate(Object theObject, java.lang.reflect.Method theMethod) {
        targetObject = theObject;
        targetMethod = theMethod;
        // 获取方法期望的参数类型
        parameterTypes = theMethod.getParameterTypes();
    }

    public void invoke(Object[ ] parameters)
    {
        if (targetObject == null) return;
        if (targetMethod == null) return;
        // 验证参数是否与目标方法的签名匹配
        if (parameters.length != parameterTypes.length)
            throw new IllegalArgumentException("参数数量错误");
        for (int i = 0; i < parameters.length; i++)
            if (parameters[i].getClass( ) != parameterTypes[i])
                throw new IllegalArgumentException("参数类型错误");
        try {
            targetMethod.invoke(targetObject, parameters);
        }
        catch (Exception ex) { }
    }
}
```

创建 `Delegate` 时，调用者提供对目标对象和方法的引用。`invoke` 方法会验证参数的数量和类型，以确保被调用的方法具有预期的签名。使用 `Delegate` 类，你现在可以简化之前的 `EventSource` 实现，如清单 5-15 所示。

**清单 5-15.** *基于 Delegate 类改进后的 EventSource 类*

```
public class EventSource {

    private Delegate onMyCustomEvent;

    public void setOnMyEvent1(Object theTarget, java.lang.reflect.Method theMethod) {
```



`onMyCustomEvent = new Delegate(theTarget, theMethod);`

```
}

public void fireEvent1() {

Object[ ] parameters = new Object[ ] {new MyCustomEvent(this) }; onMyCustomEvent.invoke(parameters);

}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**162**

## 第 5 章 ■ 商业系统概览

使用 `java.lang.reflect.Method` 对象的一个弱点是，编译器无法再帮助判断你是否在如下表达式中分配了正确类型的方法：`source.setOnMyCustomEvent(target, targetMethod);`

然而，如果向 `Method.invoke` 传递了错误的参数集，系统会在运行时生成一个异常。编译时参数检查的缺失是否重要，取决于系统的设计方式以及组件的使用方式。例如，在 Espresso3 系统中，缺乏编译时参数检查并不是问题，因为开发环境使用的是实时组件。由于组件甚至在设计时也在运行，因此 Java 提供的运行时参数检查就足够了。如果编译时检查很重要，那么最好坚持使用基于接口调用的标准 JavaBeans 事件模型。

### 企业级 JavaBeans

企业级 JavaBeans（EJB）本质上是标准 JavaBeans 的一种变体，旨在多线程环境中运行在 Java 2 平台企业版（J2EE）服务器上。EJB 处理来自并发客户端的请求，并用于分布式系统。EJB 在由 *EJB 容器* 产生的特殊环境中运行，如图 5-9 所示。

**J2EE 服务器**

**EJB 容器**

**EJB**

**图 5-9.** *在 EJB 容器内运行的 EJB*

EJB 容器将 EJB 与平台特定的服务隔离开来。容器负责管理线程、对象池、事务和持久化等事宜。容器控制 EJB 的生命周期，并保护它们免受客户端的直接访问。客户端只能通过容器间接访问 EJB。EJB 有三种类型：会话 Bean、实体 Bean 和消息驱动 Bean。

会话 Bean 公开客户端可以（通过容器）调用的方法。会话是指客户端使用会话 Bean 的一段时间。会话 Bean 有两种变体：有状态和无状态。有状态 Bean 与客户端是一对一的关系，不能跨客户端共享。每个客户端访问会话 Bean 的不同实例，该实例在客户端调用之间维护其自身的内部状态。有状态会话 Bean 在客户端首次请求其服务时创建，并在会话终止时销毁。无状态 Bean 不包含任何状态信息，因此可以在客户端之间共享。

实体 Bean 是一个持久化对象，并映射到持久化存储（例如数据库表）。实体 Bean 的每个实例都映射到表中的不同行。实体 Bean 本质上是持久化存储的面向对象外观，并借用了数据库世界中的特性，例如主键和一对多关系。甚至还有一种查询语言，用于选择和导航与实体 Bean 关联的行。该语言称为企业级 JavaBeans 查询语言（EJB QL），是 SQL-92 的一个子集。客户端可以通过实体 Bean 的属性和方法来操作存储中的数据。实体 Bean 的状态（相关数据库表行的值）具有全局作用域，因此实体 Bean 可以在多个客户端之间共享。实体 Bean 和会话 Bean 使用与普通 JavaBeans 相同的事件模型，如前所述。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**163**



消息驱动型 Bean（MDB）与其他两种类型的 EJB 略有不同。前两种 EJB 会暴露客户端（通过容器）可调用的方法。而 MDB 则不同：客户端通过发送消息与其交互。所有 MDB 都暴露了`OnMessage`方法。当客户端向 MDB 发送消息时，EJB 容器会拦截该消息，并通过调用 Bean 的`OnMessage`方法将其传递给 MDB，如图 5-10 所示。

```
EJB 容器

JMS 服务器

消息

OnMessage(消息)

或其他来源

MDB

的 JMS 消息
```

**图 5-10.** *消息如何传递给 Java 消息驱动型 Bean*

发送给 MDB 的消息必须按照 Java 消息服务（JMS）规范进行格式化。我将在本章稍后部分更详细地描述 JMS。目前，只需知道 JMS 消息有几种不同的类型，用于处理常见的负载类型，例如字符串、键值对、二进制数据和流。所有 MDB 都必须实现两个基本接口，如图 5-11 中的类图所示。

```
«接口»
**EnterpriseBean**
*+ejbCreate()*

«接口»
«接口»
**MessageDrivenBean**
**MessageListener**
*+setMessageDrivenContext()*
*+onMessage()*
*+ejbRemove()*

**MyMDB**
+ejbCreate()
+ejbRemove()
+setMessageDrivenContext()
+onMessage()
```

**图 5-11.** *MDB 所需的最小接口*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**164**

第 5 章 ■ 商业系统概览

MDB 是无状态的，因此它们在结构上与无状态会话 Bean 有些相似。

会话 Bean 与 MDB 之间的一个重要区别是，前者同步处理请求，并且可以向调用者返回数据。另一方面，MDB 始终异步处理消息。此外，消息是严格单向的，因此 MDB 无法向发送者返回数据，除非它发送一条新消息返回，或者以某种方式回调调用者。

## Delphi

Delphi 是 Borland 开发的一款快速应用程序开发工具。Delphi 的事件模型大致模仿了 Visual Basic，但使用 Object Pascal 作为开发语言。有趣的是，Microsoft .NET 事件模型源自 Delphi 模型。这并不令人意外，因为同一个人（安德斯·海尔斯伯格）既是 Delphi 也是 C#的架构师，并在定义.NET 事件架构中发挥了关键作用。

Delphi 既支持使用方法引用的无类型对象调用，也支持使用接口的有类型对象调用。首选的事件传递技术基于无类型对象调用。在深入探讨之前，我们先看看 Delphi 中关于事件的术语。*事件*是一个过程调用，用于指示某种情况的发生，例如按钮点击或缓冲区溢出。该过程调用可以携带任意数量的参数，并返回一个值。在 Object Pascal 中，方法引用是一种根据要调用的方法的签名声明的类型。在 Object Pascal 事件中，签名通常将调用者的引用作为第一个参数。清单 5-16 展示了一些方法引用类型。

**清单 5-16.** *Object Pascal 中方法引用声明的示例*

```
TEvent1 = procedure() of object;
TEvent2 = procedure(Sender: TObject) of object;
TEvent3 = procedure(Sender: TObject; Text: string) of object;
TEvent4 = function(Sender: TObject): Integer of object;
```

类型`TEvent1`、`TEvent2`、`TEvent3`和`TEvent4`是自定义类型。在 Object Pascal 中，类型名称习惯以`T`开头。`TEvent1`引用一个不接受参数且不返回任何值的方法。

Object Pascal 有两种方法：过程（procedure）和函数（function）。过程没有返回类型，而函数有。`TEvent2`引用一个接受单个`TObject`参数且不返回任何值的方法。`TEvent3`引用一个接受两个参数且不返回任何值的方法。`TEvent4`是一个引用，指向一个接受一个`TObject`参数并返回整数的方法。



在 Object Pascal 中，与大多数面向对象语言一样，对象通过引用传递，因此被调用方可以修改传递给它的对象的字段和属性，并且知道调用方能够观察到这些更改。声明方法引用需要使用方法引用类型，如下所示：

`Event1: TEvent1;`

在运行时，你可以将方法引用变量设置为引用特定对象的特定方法。要触发事件，事件源使用的代码类似于清单 5-17 中的代码。

4. Steve Teixeira 和 Xavier Pacheco，*Delphi 5 开发者指南*（印第安纳波利斯，印第安纳州：Sams，1999 年）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 商业系统概览

**165**

**清单 5-17.** *在 Object Pascal 中触发事件*

```
procedure TMyEventSource.FireEvent1;
begin
  if Assigned(Event1) then
    Event1();
end;
```

方法 `Assigned` 仅测试方法引用是否已初始化。图 5-12 展示了事件源与事件目标之间的关系。

**TEventSource** | **TEventTarget**
--- | ---
`Event1 : TEvent1` | 类
 | `+Method1()`

`Object1: TEventSource` | `Object2: TEventTarget`
--- | ---
对象 | 
`Event1` | `Method1()`

**图 5-12.** *Object Pascal 中事件源与对象之间的关系*

`Object1` 的 `Event1` 字段在运行时被设置为引用 `Object2` 的 `Method1`。类型 `TEvent1` 提供了类型安全性，确保只有具有给定签名的方法才能被用作引用。清单 5-18 展示了事件源可能的样子。清单 5-19 展示了目标类可能的样子。

**清单 5-18.** *一个 Object Pascal 事件源*

```
unit EventSource;
interface
uses Classes;
type
  TEvent1 = procedure() of object;
  TEventSource = class
  public
    Event1: TEvent1;
    procedure FireEvent1;
  end;
implementation
procedure TEventSource.FireEvent1;
begin
  if Assigned(Event1) then
    Event1();
end;
end.
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**166**

## 第 5 章 ■ 商业系统概览

**清单 5-19.** *一个 Object Pascal 事件目标*

```
unit EventTarget;
interface
uses Classes;
type
  TEventTarget = class
  public
    procedure Method1;
  end;
implementation
procedure TEventTarget.Method1;
begin
  // 处理事件...
end;
end.
```

要将事件源绑定到处理方法，请使用 `:=` 运算符，如下所示：`Object1.Event1 := Object2.Method1;`

清单 5-20 展示了将事件源绑定到目标的过程。

**清单 5-20.** *在 Object Pascal 中绑定事件源与目标*

```
procedure MyClass.TestEvent;
var
  // 声明变量
  Object1: TEventSource;
  Object2: TEventTarget;
begin
  // 创建源和目标
  Object1 := TEventSource.Create;
  Object2 := TEventTarget.Create;
  // 将事件源绑定到目标
  Object1.Event1 := Object2.Method1;
  // 向目标触发事件
  object1.FireEvent1;
end;
```

使用无类型对象调用来触发事件，允许调用方调用一个在编译时类型未知的被调用方对象上的方法。调用方只知道所调用方法的签名。由于无需知道被调用方的类型，调用方与被调用方之间不会引入类型耦合。

如你所见，Object Pascal 的无类型对象调用使用一个简单的指针，因此它们本身不支持多播。对于多播，事件源必须实现一种方案来管理方法引用列表。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 商业系统概览

**167**

你也可以使用 Object Pascal 通过接口发送使用类型化对象调用的事件通知。然后，调用方负责在编译时识别接口的其中一个方法。图 5-13 展示了调用方与被调用方之间的关系。

**MyEventSource** | **MyEventTarget**
--- | ---
`MyReference : TEventTarget` | `+Method1()`

**图 5-13.** *通过接口调用目标方法发送事件*

通过这种安排，调用方使用一个可以持有类或接口引用的字段。该字段在运行时被初始化为指向一个特定对象。调用方决定调用哪个被调用方的方法。



## COM

微软组件对象模型（COM）最初在开发时并不支持事件。

由于事件在多种系统中的重要性得到公认，微软为其添加了事件模型。该模型完全依赖过程调用来传递通知，并源于使用回调机制，使服务器组件能够从客户端获取信息。COM 不支持无类型对象调用，因此通知必须通过 COM 接口的调用进行传播。图 5-14 展示了基本的 COM 事件模型，其中客户端对象从服务器对象接收事件通知。

**图 5-14.** *基本 COM 事件模型*

这里需要明确一些术语。在 COM 中，*客户端*是其他组件（称为*服务器*）的通用使用者。客户端和服务器的指定仅与对象彼此之间扮演的角色有关。客户端向服务器发出请求。服务器响应来自客户端的请求。一个对象可能扮演多个角色，具体取决于它与其相邻对象的交互方式。一个对象可能相对于另一个对象是服务器，而相对于第三个对象则是客户端。

在 COM 中，能够触发事件的对象称为*事件源*。接收事件通知的对象称为*事件接收器*。COM 中最常见的事件架构是事件接收器作为其事件源的客户端。换句话说，客户端和服务器之间的信号通常存在正向和返回路径：正向路径用于客户端向服务器请求服务，返回路径用于服务器向客户端通知感兴趣的事件。事件只能从事件源流向事件接收器。事件源和事件接收器都必须实现接口。事件源通过传入接口接收客户端请求，并使用传出接口将响应发送回客户端。

由于 COM 最初只支持传入接口，对传出接口的需求使得有必要在 COM 规范中添加一些额外的管道机制。微软引入了*连接点*来处理传出接口；连接点基于接口 `IConnectionPoint`。连接点对于将事件源绑定回事件接收器是必需的。要充当事件源，对象需要实现一个名为 `IConnectionPointContainer` 的接口。客户端查询此接口以获取与特定类型的传出接口相关的 `IConnectionPoint`，回调信号将通过该接口返回。一个事件源可以提供任意数量的 `IConnectionPoint`，如图 5-15 所示。

**图 5-15.** *使用 IConnectionPoint 将事件接收器连接到事件源*

图 5-15 展示了客户端上一个虚构的回调接口 `IServerEvents`。为了使客户端能够绑定到服务器，必须发生以下事情：

1. 客户端必须获取对服务器某个接口的引用。
2. 使用此接口，客户端必须向服务器查询 `IConnectionPointContainer` 接口。
3. 使用 `IConnectionPointContainer` 接口，客户端必须调用 `FindConnectionPoint` 方法，并将客户端回调接口的 GUID（在此示例中为 `IServerEvents`）传递给服务器。
4. 如果存在可处理所请求客户端接口的连接点，服务器必须返回对相应 `IConnectionPoint` 的引用。
5. 一旦找到 `IConnectionPoint` 接口，客户端必须调用该接口的 `Advise` 方法，将事件源绑定到客户端的回调接口。

COM 事件源支持多播：任意数量的对象都可以向事件源注册以接收通知。一旦客户端注册接收事件，服务器将持续向其发送事件，直到客户端通过调用 `IConnectionPoint` 的 `Unadvise` 方法取消注册。

默认情况下，COM 限制事件回调发生在客户端调用 `IConnectionPoint.Advise` 时注册的同一线程上，因为 COM 不允许跨线程边界传递接口引用。当服务器实现自己的内部线程时，它必须对在回调中传递的任何接口进行封送处理。封送处理通过调用 COM 方法 `CoMarshalInterThreadInterfaceInStream` 执行。

## 间接传递系统

间接传递系统通过插入一个或多个中间件组件，将事件发送者与接收者解耦。间接传递在企业系统中尤为常见，其中发送者和接收者位于不同的机器上。有许多技术和产品可供选择。以下各节讨论当前最受青睐的几种。

## CORBA

CORBA 是一种分布式系统架构，构建在对象管理组织（OMG）发布的一系列标准化接口之上。在 CORBA 中，语言独立性是通过使用 OMG 的接口定义语言（IDL）以平台无关的方式描述所有接口来实现的。所有面向分布式系统的主流编程语言供应商都支持 IDL。CORBA 包含三种核心平台技术的规范：

1. 对象请求代理
2. 公共设施
3. 公共服务

对事件的支持通过*公共服务规范*提供。在事件方面，CORBA 2 最初只包含一个轻量级的*事件服务*。2000 年，OMG 发布了一项名为*通知服务*的新服务，其目的是扩展事件服务的功能，并提供对 QoS 和通知过滤的支持。通知服务比事件服务复杂得多，但两者都使用过程调用来传递通知。通知服务向后兼容事件服务。

### CORBA 事件服务

CORBA 事件服务于 1995 年首次发布，被设计为一种相对简单的方法，通过使用事件通知来解耦分布式组件。其基本架构如图 5-16 所示。

**图 5-16.** *使用 CORBA 事件服务的系统基本架构*

在 CORBA 文献中，术语*事件*用于表示事件通知。CORBA 事件通过过程调用传递。该架构的核心是一个*事件通道*，它是一个中介对象，协调*事件提供者*和*事件消费者*之间的交互。提供者通过调用事件通道暴露的方法来发送通知。通道提供两种方式将通知传递给消费者：

- *推送模式*：事件通道调用消费者暴露的方法。
- *拉取模式*：消费者调用事件通道的方法来轮询通知。通道反过来可以调用提供者的方法来获取通知。

在拉取模式下，轮询调用可以使用阻塞或非阻塞调用来检索通知。

有人可能会认为拉取模式根本不是真正基于事件的架构，不应该属于事件服务。在典型的事件交互中，事件订阅者在通知生成时接收通知。



