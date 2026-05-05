# 第 16 章 事件

实际代码如下。之前未展示的唯一内容是私有计时器字段 `MyPrivateTimer` 和类的构造函数。构造函数负责设置内部计时器并将其关联到事件处理程序 `OnOneSecond`。

```csharp
public class MyTimerClass
{
    public event EventHandler Elapsed;

    private void OnOneSecond(object obj, EventArgs e)
    {
        if (Elapsed != null)
            Elapsed(obj, e);
    }

    //------------
    private System.Timers.Timer MyPrivateTimer; // 私有计时器

    public MyTimerClass() // 构造函数
    {
        MyPrivateTimer = new System.Timers.Timer(); // 创建私有计时器

        // 以下语句将上面的 OnOneSecond 方法设置为 Timer 类的 Elapsed 事件的事件处理程序。
        // 这与上面声明的 Elapsed 事件完全无关。
        MyPrivateTimer.Elapsed += OnOneSecond; // 附加事件处理程序

        // Interval 属性类型为 double，指定触发事件之间的毫秒数。
        MyPrivateTimer.Interval = 1000; // 间隔 1 秒

        // Enabled 属性类型为 bool，用于开启或关闭计时器。
        MyPrivateTimer.Enabled = true; // 启动计时器
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 事件访问器

本章最后一个主题是事件访问器。前面提到过，`+=` 和 `-=` 运算符是事件唯一允许的操作。这些运算符具有本章前面所见到的明确行为。

不过，你可以改变这些运算符的行为，让事件在被使用时执行任意自定义代码。这可以通过为事件定义事件访问器来实现。

- 有两个访问器：`add` 和 `remove`。
- 带有访问器的事件声明类似于属性的声明。

下例展示了带有访问器的事件声明形式。两个访问器都有一个隐式的值参数 `value`，它持有对实例方法或静态方法的引用。

```csharp
public event EventHandler Elapsed
{
    add
    {
        ... // 实现 =+ 运算符的代码
    }
    remove
    {
        ... // 实现 -= 运算符的代码
    }
}
```

当声明事件访问器时，事件不再包含内嵌的委托对象。你必须自己实现存储机制，用于保存和移除注册到事件的方法。

事件访问器充当 `void` 方法，这意味着它们不能使用带有返回值的 `return` 语句。

[www.it-ebooks.info](http://www.it-ebooks.info/)

