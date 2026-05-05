# 第 5 章 商业系统概览

`Public Sub FireDelegate1()`

```
If Not delegate1 Is Nothing Then
    delegate1()
End If
```

`End Sub`

`End Class`

`Public Class MyEventTarget`

`Public Sub MyMethod()`

`End Sub`

`End Class`

为了使用委托，它必须指向某个对象的方法。该方法必须具有与委托期望的签名相同的签名。将委托设置为指向处理程序方法的过程称为*绑定*。绑定始终是运行时的事情。清单 5-3 展示了 C#中的绑定过程。清单 5-4 展示了 VB .NET 中的过程。

**清单 5-3.** *使用 C#将委托绑定到事件目标*

```
// create source and target
MyEventSource object1 = new MyEventSource();
MyEventTarget object2 = new MyEventTarget();

// bind event source to target
object1.delegate1 = new MyEventSource.MyDelegateType(object2.MyMethod);

// fire event to target
object1.FireDelegate1();
```

**清单 5-4.** *使用 VB .NET 将委托绑定到事件目标*

```
'create source and target
Dim object1 As New MyEventSource
Dim object2 As New MyEventTarget

'bind event source to target
object1.delegate1 = AddressOf object2.MyMethod

' fire event to target
object1.FireDelegate1()
```

一旦`delegate1`绑定到目标，`object1`就可以通过委托进行调用。C#委托使用`=`或`+=`运算符进行初始化。前者将委托设置为专门指向给定方法。VB .NET 委托使用`=`运算符进行绑定。

> **注意** 委托支持多播，并且可以为具有任何签名的方法定义。特别是，您可以将委托用于具有返回值的方法。您只能为单播委托设置返回值，单播委托是其调用列表仅包含单个方法引用的委托。

在 C#中，您可以使用`+=`运算符将委托绑定到新的处理程序，而无需移除委托调用列表中已有的其他处理程序。类似地，您可以使用`-=`运算符从委托中移除方法引用。以下是几个 C#示例：

`object1.delegate1 = new EventSourceDelegates.MyDelegateType(obj2.Method1);`
`object1.delegate1 += new EventSourceDelegates.MyDelegateType(obj3.Method2);`

第一条语句从`delegate1`中移除任何先前绑定的方法，然后添加对`obj2.Method1`的引用。第二条语句添加对`obj3.Method2`的额外引用。如果`object1`随后通过`delegate1`进行调用，则`obj2.Method1`和`obj3.Method2`将按顺序被调用。要清除 C#委托的整个调用列表，只需像这样为其分配`null`：`object1.delegate1 = null;`

在 VB .NET 中，委托不支持`+=`和`-=`运算符。相反，您必须使用标准.NET `Delegate`类公开的静态方法之一。`+=`运算符的等效方法是`Delegate.Combine`方法，它接受一个委托列表，将它们连接起来，并返回一个封装了连接后委托的新委托。示例如下：

`object1.delegate1 = [Delegate].Combine(object1.delegate1, object2.delegate2)`

如果委托包含连接后的委托列表，您可以使用`Delegate.Remove`方法从列表中移除特定委托，如下所示：

`object1.delegate1 = [Delegate].Remove(object1.delegate1, object2.delegate2)`

您可以通过将 VB .NET 委托设置为`Nothing`来完全清除其调用列表，如下所示：

`object1.delegate1 = Nothing;`

## 使用事件保护调用列表

让类向外部世界公开委托字段可能存在风险，因为粗心的绑定者可能会意外地使用`=`运算符添加处理程序，从而清除先前注册的处理程序。

为了保护委托的调用列表，.NET Framework 定义了一个`event`关键字，用于声明一个在内部管理委托列表的字段。.NET 事件字段只允许您添加或移除处理程序。没有直接的方法来清除由事件字段管理的委托列表。

事件和委托具有相似的语义，即您都可以使用它们进行非类型化的对象调用，但 C#和 VB .NET 在实现层面上有所不同，因此我将分别针对每种语言讨论事件。

### C#事件

C#委托公开了`=`、`+=`和`-=`运算符，用于从委托字段分配、添加和移除处理程序。C#事件仅支持`+=`和`-=`运算符。要声明 C#事件，您必须使用委托类型，如下所示：

`public delegate void MyEventHandler(); // 声明一个委托`
`public event MyEventHandler OnMyEvent; // 声明一个事件字段`

您可以将清单 5-1 中的事件源类更改为公开事件字段而不是委托字段，如清单 5-5 所示。

**清单 5-5.** *使用事件的 C#事件源*

```
public class MyEventSource
{
    public MyEventSource() { }

    public delegate void MyEventHandler();
    public event MyEventHandler OnMyEvent; // 声明一个事件字段

    public void FireMyEvent()
    {
        if (OnMyEvent != null) // 使用事件字段
            OnMyEvent();
    }
}
```

除了事件禁止使用赋值运算符这一事实外，事件和委托是相似的。清单 5-6 展示了如何将事件字段绑定到事件处理程序。

**清单 5-6.** *使用 C#将事件字段绑定到事件目标*

```
// create source and target
MyEventSource object1 = new MyEventSource();
MyEventTarget object2 = new MyEventTarget();

// bind event source to target
object1.OnMyEvent += new MyEventSource.MyEventHandler(object2.MyMethod);

// fire event to handler
object1.FireMyEvent();
```

### VB .NET 事件

VB .NET 有两种声明事件的方式：困难方式和简单方式。困难方式依赖于声明一个委托，然后使用该委托声明一个`Event`字段。C#使用这种方法。在 VB .NET 中，代码如下所示：

`Public Delegate Sub MyDelegateType()`
`Public Event Event1 As MyDelegateType`

简单方式绕过了委托的声明，允许您像这样缩短代码：

`Public Event Event1()`

简单方式之所以可行，是因为 VB 知道如何动态创建内部委托。从`Event`声明中，VB 可以看到事件处理程序方法的签名。该方法可以定义任意数量的参数，但不能有返回类型。

> **注意** 虽然 C#事件可以与定义返回类型的委托一起使用，但 VB .NET 事件不能。VB .NET `Event`字段只能使用与`Sub`关联的委托来声明。与`Function`关联的委托不能与`Event`字段一起使用。

VB .NET 定义了一个特殊的`RaiseEvent`关键字来通过事件进行调用。使用`RaiseEvent`时，您指定要使用的`Event`字段的名称。您无需检查事件是否已绑定，因为如果没有要调用的方法，`RaiseEvent`会返回且不报错，如清单 5-7 所示。

**清单 5-7.** *使用事件的 VB .NET 事件源*

```
Public Class MyEventSource2
    Public Delegate Sub MyDelegateType()
    Public Event event1 As MyDelegateType

    Public Sub FireEvent1()
        RaiseEvent event1()
    End Sub
End Class
```

VB .NET 的`Event`关键字不支持像 C#那样的`+=`和`-=`运算符。要添加和移除处理程序，您必须使用 VB 的`AddHandler`/`RemoveHandler`语句，如清单 5-8 所示。

**清单 5-8.** *使用 VB .NET 将事件字段绑定到事件目标*

```
'create source and target
Dim object1 As New MyEventSource2
Dim object2 As New MyEventTarget2

'bind event source to target
AddHandler object1.Event1, AddressOf object2.MyMethod

'unbind event source from target
```



`RemoveHandler object1.Event1, AddressOf object2.MyMethod`

`'向目标触发事件`

`object1.FireEvent1()`

如果绑定器需要将事件绑定到包含在 `Binder` 类中的方法，VB .NET 支持一种基于 `WithEvents` 关键字的替代绑定技术。如果你使用此关键字声明事件源对象，VB .NET 允许你通过为方法添加 `Handles <object.eventName>` 后缀来指定处理程序，如清单 5-9 所示。

**清单 5-9.** *使用 `WithEvent` 和 `Handles` 关键字将事件源绑定到处理程序*
```
Public Class MyEventSource3

Public Event Event1()

Public Sub FireEvent1()

RaiseEvent Event1()

End Sub

End Class

Public Class Binder3

Private WithEvents object1 As MyEventSource2

Public Sub Binder3()

object1 = New MyEventSource2

End Sub

'为 MyEventSource3.Event1 声明一个事件处理程序

Public Sub MyHandler() Handles object1.Event1

'执行某些操作...

End Sub

End Class
```

关于 `WithEvents` 技术需要记住的关键点是：你只能用它来将事件绑定到你自己的处理程序方法。换句话说，绑定器同时也是事件目标。

## 类型化对象调用，使用接口

类型化对象调用是通过类或接口进行的方法调用。调用者持有对类或接口的引用，并在编译时指定要调用的方法。图 5-4 展示了调用者与被调用者之间的关系。

**MyEventSource**

`myReference : MyEventTarget`

**MyEventTarget**

`+Method1()`

**图 5-4.** *使用类引用的类型化对象调用*

在类型化对象调用中，调用者与被调用者的类是类型耦合的。为了消除调用者和被调用者之间的直接类型耦合，可以让被调用者实现一个接口，并使用该接口来调用 `Method1`，如图 5-5 所示。

**MyEventSource**

`myReference : MyInterface`

«接口»

**MyInterface**

`*+Method1()*`

**MyEventTarget**

`+Method1()`

**图 5-5.** *使用接口的类型化对象调用*

与通过类调用相比，在类型化对象调用中使用接口通常是有利的，因为接口可以降低组件间耦合的程度。通过将许多接口打包到一个组件中，事件源仅与接口组件产生耦合，如图 5-6 所示。

在一个大型系统中，所有常用的接口可能会被打包在一起，而这个包往往会位于系统耦合图的中心。

**包含通用接口的组件**

**MySource1**

`vT`

`v`

«接口»

«接口»

`T`

**MySource2**

`-myReference : MyInterface1`

**MyInterface1**

**MyInterface2**

`-myReference : MyInterface2`

`*+MyMethod()*`

`*+MyMethod()*`

**MyTarget1**

**MyTarget2**

`+MyMethod()`

`+MyMethod()`

**图 5-6.** *将接口单独打包，以减少系统中的组件间耦合*

## JavaBeans

JavaBeans 本质上是支持属性、方法和事件的 Java 对象。JavaBeans 还携带元数据，允许工具在运行时检查其内部结构，以辅助工具辅助的 JavaBeans 组合。JavaBeans 事件模型主要基于观察者设计模式。

发布事件的对象称为*事件源*。从事件源接收事件通知的对象称为*监听器*。监听器需要直接或间接实现 `EventListener` 接口。事件通知通过从源到监听器的类型化对象调用发送，如图 5-7 所示。

«接口»

**EventObject**

**EventListener**

`source : Object`

**MyEventSource**

`listener : MyCustomListener`

`myCustomEvent`

«接口»

**MyCustomListener**

`+addMyCustomListener()`

**MyCustomEvent**

`+removeMyCustomListener()`

`*+method1()*`

**MyEventListener**

`+method1()`

**图 5-7.** *从事件源发送到事件监听器的 JavaBeans 事件通知*

通知过程调用可以携带任意数量的参数。按照惯例，使用单个参数，该参数直接或间接派生自类 `EventObject`，该类具有一个引用事件源的字段。图 5-7 显示了一个名为 `MyCustomEvent` 的自定义事件类型。

JavaBeans 事件源通过使用特殊的命名约定来发布事件。例如，对于类型为 `MyCustomEvent` 的事件，源必须有两个公共方法，分别命名为 `addMyCustomListener` 和 `removeMyCustomListener`，用于添加和移除监听器。JavaBeans 开发工具使用反射对类进行检查，根据命名约定来查找事件。清单 5-10 展示了如何实现 `MyEventSource` 类。

**清单 5-10.** *一个简单的 JavaBeans 事件源*
```
public class MyEventSource{

MyCustomListener listener;

public synchronized void removeMyCustomListener(MyCustomListener l) {

if (listener == l)

listener = null;

}

public synchronized void addMyCustomListener(MyCustomListener l) {

listener = l;

}

protected void fireMethod1(MyCustomEvent e) {

if (listener != null)

listener.method1(e);

}

public void testMyCustomEvent() {

MyCustomEvent e = new MyCustomEvent(this);

fireMethod1(e);

}

}
```

为了支持多播，事件源必须使用一个集合来存储对多个监听器的引用。当触发事件时，事件源必须遍历集合中的监听器。清单 5-11 展示了 `MyEventSource` 在支持多播 `MyCustomEvents` 时可能的样子。

**清单 5-11.** *一个具有多播事件的 JavaBeans 事件源*
```
public class MyEventSource {

private Vector myCustomListeners = new Vector( );

public synchronized void removeMyCustomListener(MyCustomListener l) {

if (myCustomListeners.contains(l))

myCustomListeners.removeElement(l);

}

public synchronized void addMyCustomListener(MyCustomListener l) {

if (!myCustomListeners.contains(l))

myCustomListeners.addElement(l);

}

protected void fireMethod1(MyCustomEvent e) {

int count = myCustomListeners.size();

for (int i = 0; i < count; i++) {

MyCustomListener l = (MyCustomListener) myCustomListeners.elementAt(i); l.method1(e);

}

}

public void testMyCustomEvent( ) {

MyCustomEvent e = new MyCustomEvent(this);

fireMethod1(e);

}

}
```

尽管没有要求监听器类使用命名约定，但大多数 Java 程序会根据监听器所关联的事件来命名它们，因此 `MyCustomEvent` 的监听器接口将被命名为 `MyCustomListener`。清单 5-12 展示了监听器实现可能的样子。

**清单 5-12.** *一个 JavaBeans 事件监听器*
```
public class MyEventListener implements MyCustomListener {

public void method1(MyCustomEvent e) {

// 处理事件...

}

}
```

当使用 JavaBeans 事件模型且监听器只提供一个方法时，设置事件源和监听器所需的工作量似乎过多。尽管通过接口的调用允许你在调用者和被调用者之间使用接口契约，但有时可以在没有所有接口开销的情况下处理仅包含单个方法调用的交互。

## 非类型化对象调用



