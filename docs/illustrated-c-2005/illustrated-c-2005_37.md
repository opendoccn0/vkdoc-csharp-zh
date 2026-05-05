# 事件

图 16-4 展示了这五个组件。

**图 16-4.** *使用事件的五个源代码组件*

- `Delegate type declaration`：事件和事件处理程序必须具有共同的签名和返回类型，这由委托类型声明来描述。
- `Event handler declarations`：订阅者类中声明的、在事件被触发时要执行的方法（事件处理程序）。
- `Event declaration`：发布者类中声明的、用于持有和调用事件处理程序的事件。
- `Event registration`：将事件处理程序连接到事件的代码。
- `Code that raises the event`：发布者中调用事件的代码，使事件调用其事件处理程序。

### 声明事件

发布者必须提供事件以及触发事件的代码。

创建事件很简单——只需要一个委托类型和一个名称。事件声明的语法如下代码所示，该代码声明了一个名为`Elapsed`的事件。

关于事件`Elapsed`请注意以下几点：

- 它是在名为`MyTimerClass`的类内部声明的。
- 它接受具有与委托类型`EventHandler`匹配的返回类型和签名的事件处理程序。
- 它被声明为 public，以便其他类和结构体可以向其注册事件处理程序。

```csharp
class MyTimerClass
{
    public event EventHandler Elapsed;
}
```

你可以使用逗号分隔的列表在一个声明语句中声明多个事件。例如，以下语句声明了三个事件。

```csharp
public event EventHandler MyEvent1, MyEvent2, OtherEvent;
```

通过在声明中包含`static`关键字，事件也可以是静态的，如下代码所示。

```csharp
public static event EventHandler Elapsed;
```

#### 事件是一个成员

一个常见的错误是认为事件是一种类型，其实它不是。事件是一个*成员*，这有几个重要的推论：

- 因为事件是一个成员：
  - 它必须与其他成员一起在类或结构体中声明。
  - 你不能在可执行代码块中声明事件。
- 因为成员不是类型，所以你不使用`new`表达式来创建它的对象。当其类或结构体对象被创建时，该对象会自动创建。

## 委托类型与 EventHandler

事件声明需要委托类型的名称。你可以自己声明一个，也可以使用已有的。如果你声明一个委托类型，它必须指定事件将要存储的方法的签名和返回类型。

更好的做法是使用.NET BCL 预定义的、被指定为事件处理标准的委托类型。强烈建议你使用它。它就是`EventHandler`委托，其声明如下代码所示。关于`EventHandler`委托的更多细节将在本章后面介绍。

```csharp
public delegate void EventHandler(object sender, EventArgs e);
```

## 触发事件

事件成员本身只是持有需要被调用的事件处理程序。除非事件被触发，否则它们什么也不会发生。你需要确保在适当的时候有代码来触发事件。

例如，以下代码触发了`Elapsed`事件。关于该代码请注意以下几点：

- 在触发事件之前，将其与`null`进行比较，以查看它是否包含任何事件处理程序。如果事件为`null`，则它是空的。
- 触发事件本身就像调用一个函数：
  - 使用事件的名称，后跟括号括起来的参数列表。

- 参数列表必须与事件的委托类型匹配。

```
if (Elapsed != null) // 确保有要执行的方法。
    Elapsed(obj, e); // 引发事件。
```

↑ ↑  
事件名称   参数列表

将事件声明和引发事件的代码组合在一起，就得到了发布者的以下类声明。该代码包含两个成员：事件本身，以及一个名为 `OnOneSecond` 的方法，该方法用于引发事件。

```csharp
public class MyTimerClass
{
    public event EventHandler Elapsed; // 声明事件。

    private void OnOneSecond(object obj, EventArgs e)
    {
        if (Elapsed != null) // 确保有要执行的方法。
            Elapsed(obj, e); // 引发事件。
    }

    // 以下代码确保 OnOneSecond 方法每 1000 毫秒被调用一次。
    ...
}
```

目前，我先假设 `OnOneSecond` 方法会被某种神秘方式每秒调用一次。本章后面我会展示如何实现这一点。但眼下，请记住以下要点：

- 类中包含一个事件。
- 类中包含引发事件的代码。

### 订阅事件

要为事件添加事件处理程序，该处理程序必须具有与事件委托相同的返回类型和签名。

- 使用 `+=` 运算符将事件处理程序添加到事件中，如下代码所示。
- 该方法可以是实例方法，也可以是静态方法。

例如，以下代码向事件 `Elapsed` 添加了三个方法。

```
类实例方法
    ↓           ↓
mc.Elapsed += ca.TimerHandlerA;            // 方法引用形式
mc.Elapsed += ClassB.TimerHandlerB;        // 方法引用形式
    ↑           ↑
事件成员      静态方法

mc.Elapsed += new EventHandler(cc.TimerHandlerC); // 委托形式
```

以下程序使用了上一节中声明的 `MyTimerClass` 类。代码执行以下操作：

- 它从两个不同的类实例注册了两个事件处理程序。
- 注册事件处理程序后，它休眠 2 秒。在此期间，计时器类会引发两次事件，并且每次两个事件处理程序都会被执行。

```csharp
public class MyTimerClass { ... }

class ClassA {
    public void TimerHandlerA(object obj, EventArgs e) // 事件处理程序
    { Console.WriteLine("Class A handler called"); }
}

class ClassB {
    public static void TimerHandlerB(object obj, EventArgs e) // 静态方法
    { Console.WriteLine("Class B handler called"); }
}

class Program {
    static void Main()
    {
        ClassA ca = new ClassA();               // 创建类对象。
        MyTimerClass mc = new MyTimerClass();   // 创建计时器对象。
        mc.Elapsed += ca.TimerHandlerA;         // 添加处理程序 A——实例方法。
        mc.Elapsed += ClassB.TimerHandlerB;     // 添加处理程序 B——静态方法。
        Thread.Sleep(2000);
    }
}
```

此代码产生以下输出：

```
Class A handler called
Class B handler called
Class A handler called
Class B handler called
```

#### 移除事件处理程序

你可以使用 `-=` 运算符从事件中移除事件处理程序，如下所示。

```
mc.Elapsed -= ca.TimerHandlerA; // 移除处理程序 A。
```

例如，在以下代码中，事件引发前两次后，你移除了 `ClassB` 的事件处理程序，然后让程序再运行 2 秒。

```csharp
...
mc.Elapsed += ca.TimerHandlerA;        // 添加实例处理程序 A。
mc.Elapsed += ClassB.TimerHandlerB;    // 添加静态处理程序 B。
Thread.Sleep(2250);                    // 休眠超过 2 秒。
mc.Elapsed -= ClassB.TimerHandlerB;    // 移除静态处理程序 B。
Thread.Sleep(2250);                    // 再休眠超过 2 秒。
```

此代码产生以下输出。前四行是前两秒内两个处理程序各被调用两次的结果。移除 `ClassB` 的处理程序后，最后 2 秒内只有 `ClassA` 实例的处理程序被调用。

```
Class A handler called
Class B handler called
Class A handler called
Class B handler called
Class A handler called
Class A handler called
```


