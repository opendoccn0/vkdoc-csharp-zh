# 第 16 章 ■ 事件

现在，你已经有了一个用于在事件处理程序的第二个参数中传递数据的自定义类，你需要一个使用该新自定义类的委托类型。可以通过以下两种方式实现：

• 第一种方式是使用非泛型方法：

– 创建新的自定义委托，使用你的自定义类类型，如下列代码所示。

– 在事件代码的其他四个部分中使用这个新的委托名称。

自定义委托名称              自定义类  
↓                          ↓  
`public delegate void MyTCEventHandler(object sender, MyTCEventArgs e);`

• 第二种方式是 C# 2.0 新增的，使用泛型委托 `EventHandler<>`，该委托也在 `System` 命名空间中声明。要使用泛型委托，请按以下步骤操作：

– 将自定义类的名称放在尖括号之间。

– 在原本要使用自定义委托类型名称的地方，改用这整个字符串。例如，下面是事件声明的写法。

使用自定义类的泛型委托  
↓  
`public event EventHandler<MyTCEventArgs> Elapsed;`  
↑  
事件名称

在与事件相关的其他四个代码部分中，使用自定义类和自定义委托（非泛型或泛型均可）。

例如，下面的代码更新了 `MyTimerClass` 代码，以使用名为 `MyTCEventArgs` 的自定义 `EventArgs` 类和泛型 `EventHandler<>` 委托。

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 366 Monday, November 20, 2006 3:29 PM

366

```csharp
public class MyTCEventArgs : EventArgs
{
    public string Message;

    // 自定义类的声明
    public MyTCEventArgs(string s) {
        Message = s;
    }
}

public class MyTimerClass                           // 事件声明
{                                                   ↓
    public event EventHandler<MyTCEventArgs> Elapsed;   // 事件声明
    private void OnOneSecond(object obj, EventArgs e)
    {
        if (Elapsed != null)
        {
            MyTCEventArgs mtcea =
                new MyTCEventArgs("Message from OnOneSecond");  // 引发事件的代码
            Elapsed(obj, mtcea);
        }
    }
    ...
}

class ClassA
{
    public void TimerHandlerA(object obj, MyTCEventArgs e)
    {
        Console.WriteLine("Class A Message: {0}", e.Message);   // 事件处理程序
    }
}

class Program
{
    static void Main()
    {
        ClassA ca = new ClassA();
        MyTimerClass mc = new MyTimerClass();
        mc.Elapsed +=               // 注册处理程序
            new EventHandler<MyTCEventArgs>(ca.TimerHandlerA);
        Thread.Sleep(3250);
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 367 Monday, November 20, 2006 3:29 PM

367

上述代码产生以下输出：

```
Class A Message: Message from OnOneSecond
Class A Message: Message from OnOneSecond
Class A Message: Message from OnOneSecond
```

### MyTimerClass 代码

现在你已经看到了使用事件需要实现的全部五个代码区域，我可以向你展示我一直使用的完整 `MyTimerClass` 类了。

该类的大部分内容已经相当清晰——它有一个名为 `Elapsed` 的事件可供订阅，以及一个每秒被调用并引发该事件的 `OnOneSecond` 方法。剩下的一个问题是：是什么导致 `OnOneSecond` 每秒被调用？

答案是：`OnOneSecond` 本身是一个事件处理程序，它订阅了 `System.Timers` 命名空间中 `Timer` 类的一个事件。`Timer` 中的事件每 1000 毫秒引发一次，并调用 `OnOneSecond` 事件处理程序，后者进而引发 `MyTimerClass` 类中的 `Elapsed` 事件。图 16-5 展示了代码的结构。

**图 16-5.** *`MyTimerClass` 的代码结构*

`Timer` 类是一个有用的工具，因此我再多说一点。首先，它有一个名为 `Elapsed` 的公共事件。如果这听起来很熟悉，那是因为我在 `MyTimerClass` 中也给事件取了这个名字。除此之外，这两个名字没有其他关联。我可以给事件取任何名字。

`Timer` 的属性之一是 `Interval`，类型为 `double`，指定了引发事件的间隔毫秒数。我使用的另一个属性是 `Enabled`，类型为 `bool`，用于启动和停止计时器。

[www.it-ebooks.info](http://www.it-ebooks.info/)

