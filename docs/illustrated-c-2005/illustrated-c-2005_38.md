# 第 16 章 ■ 事件

#### 添加匿名方法事件处理程序

和委托一样，你也可以为事件添加匿名方法事件处理程序。

例如，下面的代码向事件添加了一个匿名方法，然后休眠稍多于 2 秒。在此期间事件会被触发两次。

```
匿名方法
↓
mc.Elapsed += delegate(object obj, EventArgs e)
{
    Console.WriteLine("这是一个匿名方法。");
};
↑
需要分号
Thread.Sleep(2250);
}
```

这段代码产生以下输出：

这是一个匿名方法。

这是一个匿名方法。

### 标准事件用法

GUI 编程是事件驱动的，这意味着程序运行时，随时可能被诸如按钮点击、按键或系统定时器等事件中断。当这种情况发生时，程序需要处理该事件，然后继续执行。

显然，这种程序事件的异步处理正是使用 C# 事件的完美场景。Windows GUI 编程广泛使用事件，因此 .NET Framework 提供了一套标准模式供你使用——强烈建议你遵循此模式。

事件用法标准模式的基础是 `EventHandler` 委托类型，它在 `System` 命名空间中声明。`EventHandler` 委托类型的声明如下所示。

- 第一个参数用于持有触发事件对象的引用。其类型为 `object`，因此可以匹配任何类型的任何实例。
- 第二个参数用于持有适合应用程序的任意类型的状态信息。
- 返回类型为 `void`。

```
public delegate void EventHandler(object sender, EventArgs e);
```

#### 使用 EventArgs 类

`EventHandler` 委托类型中的第二个参数是 `EventArgs` 类的对象，该类在 `System` 命名空间中声明。你可能会认为，既然第二个参数用于传递数据，那么 `EventArgs` 类的对象应该能够存储某种数据。但这样想就错了。

- `EventArgs` 类的设计初衷是不携带任何数据。它用于*无需*传递数据的事件处理程序——通常被它们忽略。
- 如果要传递数据，必须声明一个从 `EventArgs` 派生的类，并包含适当的字段来保存要传递的数据。

尽管 `EventArgs` 类实际上并不传递数据，但它是使用 `EventHandler` 委托模式的重要组成部分。`object` 类和 `EventArgs` 类是实际用作参数的任何类型的基类。这使得 `EventHandler` 能够提供一个所有事件和事件处理程序通用的最低公共签名，使得它们恰好具有两个参数，而不是为每种情况提供不同的签名。

#### 通过扩展 EventArgs 传递数据

要在事件处理程序的第二个参数中传递数据，同时遵循标准约定，你需要声明一个从 `EventArgs` 派生的自定义类，该类能够存储你需要传递的数据。类名应以 *EventArgs* 结尾。例如，下面的代码声明了一个自定义类，它可以将一个字符串存储在名为 `Message` 的字段中。

```
自定义类名     基类
↓              ↓
public class MyTCEventArgs: EventArgs
{
    public string Message; // 存储消息
    public MyTCEventArgs(string s) // 构造函数设置消息
    {
        Message = s;
    }
}
```

#### 使用自定义委托


