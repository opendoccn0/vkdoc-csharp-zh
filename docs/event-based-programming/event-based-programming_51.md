# 排版后的内容

**清单 8-27.** *未显式声明委托的 VB .NET 事件*

```
Public Class EventWithoutExplicitDelegate

    Public Event OnX()

    Sub FireX()
        RaiseEvent OnX()
    End Sub

End Class
```

直接使用 `Public Event OnX()` 这样的语法声明事件时，VB .NET 会自动创建一个内部的 `Delegate` 并将其与该事件关联。你也可以显式声明 `Delegate`，如清单 8-28 所示。

**清单 8-28.** *使用委托声明的 VB .NET 事件*

```
Public Class EventWithDelegate

    Public Delegate Sub UniversalMethod()
    Public Event OnX As UniversalMethod

    Sub FireX()
        RaiseEvent OnX()
    End Sub

End Class
```

VB .NET 不允许声明返回数值的事件。例如，以下代码将产生编译器错误：

```
'在 VB .NET 中不能这样做
Public Delegate Function MyHandler() As Integer
Public Event OnX As MyHandler
```

要声明一个返回数值的事件，你必须使用委托。清单 8-29 展示了如何声明一个事件及其相关的 `Fire` 方法来返回数值。

**清单 8-29.** *使用委托声明的 VB .NET 事件*

```
Public Class EventWithReturnValue

    Public Delegate Function MyHandler() As Integer
    Public OnX As MyHandler

    Function FireX() As Integer
        If Not OnX Is Nothing Then
            Return OnX()
        Else
            Throw New Exception("没有订阅者。")
        End If
    End Function

End Class
```

由于 `Fire` 方法被声明为返回数值，你必须定义一种策略来处理没有订阅者的情况。你可以返回一个保留值或默认值。在示例中，`Fire` 方法抛出了一个异常。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**304**

第 8 章 ■ 事件触发机制

### Object Pascal

Delphi Object Pascal 支持声明指向方法的指针类型，这在概念上与 C# 委托类似。Object Pascal 中的指向方法的指针变量不支持多播，因为它们是指针，一次只能保存一个引用。订阅是通过将方法的地址赋值给事件源暴露的指向方法的指针变量来完成的。

清单 8-30 展示了一个简单的 Object Pascal 类，它声明了一个名为 `Event1` 的事件。

**清单 8-30.** *一个简单的 Object Pascal 事件源类*

```
type
    TEvent1 = procedure() of object;

    TMyEventSource = class
    public
        OnEvent1: TEvent1;
        procedure FireEvent1;
    end;

implementation

procedure TMyEventSource.FireEvent1;
begin
    if Assigned(OnEvent1) then
        OnEvent1();
end;
```

`OnEvent1` 事件属性的类型是 `TEvent1`，它被声明为一个指向类方法的指针。在此示例中，被引用的方法具有通用签名：无参数且无返回值，但 Object Pascal 对指向的方法的签名没有限制。`Event1` 的 `Fire` 方法被称为 `FireEvent1`。该方法会测试 `OnEvent1` 指针是否已被初始化。如果是，则调用所指向的函数。如果指针包含非空值，内置的 Object Pascal 函数 `Assigned` 将返回 `true`。

订阅者只需要暴露一个签名与事件源所用签名匹配的方法。清单 8-31 展示了一个简单的类，它暴露了一个与 `TEvent1` 所用签名兼容的方法。

**清单 8-31.** *一个 Object Pascal 类，暴露了一个可以处理 TEvent1 事件的方法*

```
type
    TMyEventTarget = class
    public
        procedure Method1;
    end;

implementation

procedure TMyEventTarget.Method1;
begin
    // ...
end;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 8 章 ■ 事件触发机制

**305**

如果系统拥有源和目标（分别命名为 `MySource` 和 `MyTarget`）的实例，你可以使用以下符号将 `MyTarget` 注册为 `MySource` 的订阅者：

```
MySource.OnEvent1 := MyTarget.Method;
```

### Java

Java 在语言层面没有定义任何特殊的构造或类型来处理事件。要暴露一个事件，JavaBean 必须暴露两个方法来添加和移除该事件的订阅者。对于一个名为 `Timeout` 的事件，你必须将方法命名为 `addTimeoutListener` 和 `removeTimeoutListener`。



您可能会使用一个名为`FireTimeout`的 Fire 方法来处理触发`Timeout`事件的细节。

按照 Java 事件命名约定，`Timeout`事件通知将携带一个`TimeoutEvent`类型的有效载荷对象。该类必须派生自内置的`EventObject`类，清单 8-32 展示了其可能的实现方式。

**清单 8-32.** *一个 JavaBean 事件通知有效载荷*
```
public class TimeoutEvent extends EventObject {
    public TimeoutEvent(Object source) {
        super(source);
    }
}
```

`Timeout`事件的订阅者需要实现`TimeoutListener`接口。该接口可以包含任意数量的方法。清单 8-33 展示了一个示例。

**清单 8-33.** *一个用于 Timeout 事件订阅者的简单 JavaBean 接口*
```
public interface TimeoutListener extends EventListener {
    void timeoutOccurred(TimeoutEvent e);
}
```

您可以像清单 8-34 所示那样实现一个订阅者。

**清单 8-34.** *一个 Timeout 事件的简单 JavaBean 订阅者*
```
public class TimeoutSubscriber implements TimeoutListener {
    public TimeoutSubscriber() { … }
    public void timeoutOccurred(TimeoutEvent e) { … }
}
```

事件源类可以通过两种方式存储订阅者：使用一个简单的`TimeoutListener`引用变量，或者使用一个集合。后一种情况允许您处理多个监听器，如清单 8-35 所示。

**清单 8-35.** *一个支持多播 Timeout 事件的 Java 事件源*
```
public class TimeoutSource {
    public TimeoutSource() {
    }
    private Vector timeoutListeners = new Vector();

    public synchronized void removeMyCustomListener(TimeoutListener l) {
        if (timeoutListeners.contains(l))
            timeoutListeners.removeElement(l);
    }

    public synchronized void addMyCustomListener(TimeoutListener l) {
        if (!timeoutListeners.contains(l))
            timeoutListeners.addElement(l);
    }

    protected void fireMethod1(TimeoutEvent e) {
        int count = timeoutListeners.size();
        for (int i = 0; i < count; i++) {
            TimeoutListener l = (TimeoutListener) timeoutListeners.elementAt(i);
            l.timeoutOccurred(e);
        }
    }
}
```

该类使用一个`Vector`类型的集合来存储订阅者。Fire 方法遍历`Vector`中的元素，调用每个找到的订阅者的`timeoutOccurred`方法。Fire 方法在触发事件时应使用原始`Vector`的克隆，以避免在订阅者处理通知时添加或移除订阅而导致的竞态条件或错误。

**使用消息**

虽然 Fire 方法可以通过过程调用来发送通知，但它们也可以用于通过消息发送通知。任何类型的共享资源都可以用来发送消息，但最常见的是网络连接。不需要特殊的语言结构或类型，因此消息易于发送。发送者通常调用通信系统，然后由通信系统负责传递消息。

**异步触发**

当使用过程调用（PC）传递通知时，最自然的调用类型是同步调用，但使用同步调用传递通知会迫使事件源依赖于事件订阅者的时序。当订阅者预计需要很长时间，或者订阅者的处理时间完全不可预测时，有时会采用异步调用。通过异步调用，订阅者在与事件源不同的线程上执行事件处理方法。谁来生成这个单独的线程？理论上，事件源或事件目标都可以处理这个任务。如果您可以访问这两个对象的源代码，最常见的场景是让事件源创建线程来运行事件处理方法，如图 8-27 所示。

事件源 → 事件处理线程 → 事件目标
Create() → Run Handler()

**图 8-27.** *在由事件源创建的线程上调用事件处理方法*



