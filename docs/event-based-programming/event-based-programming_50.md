# 排版后的内容

假设变量 `OnX` 是名为 `myObject` 的对象（类型为 `MyClass`）的一部分。一个包含名为 `DoSomething` 的通用方法的订阅者，可以使用以下表示法订阅 `myObject`：`myObject.OnX = new MyClass.UniversalMethod(DoSomething);`

该代码实例化了一个新的 `UniversalMethod` 变量，指向订阅者的 `DoSomething` 方法。然后，使用普通的赋值运算符将该变量赋值给 `myObject.OnX`。虽然赋值运算符可用于注册订阅，但在事件的上下文中很少使用。

为什么？原因很简单。C# 委托支持多播，而赋值运算符的作用正如你所期望的那样：它将一个值赋给一个委托变量。这样做会清除该委托所持有的任何其他引用。为了避免这个问题，订阅者必须使用 `+=` 运算符进行订阅，以便将订阅添加到已有的订阅中。为了对订阅者隐藏赋值运算符，C# 允许通过使用特殊的事件属性来限制对委托变量的访问，这些属性仅支持对底层委托使用 `+=` 和 `-=` 运算符，从而允许订阅者添加或移除自身，而不会干扰之前的订阅。

这里出现了一种三角关系模式：对于每个 C# 事件，都有一个委托类型、一个事件属性和一个 Fire 方法。委托定义了要调用的方法的签名。事件 X 的（Fire、委托、事件）三元组如清单 8-24 所示。

**清单 8-24.** *通用事件 X 的 C# 命名约定*

```
public delegate void UniversalMethod();

public event UniversalMethod OnX;

void FireX()
{
    if (OnX != null)
        OnX();
}
```

注意属性 `OnX` 声明中的 `event` 关键字。对于通用方法签名之外的其他方法签名，委托类型通常包含其关联事件的名称。委托名称可能包含单词 `Delegate` 或 `Handler`，例如 `DelegateX` 或 `HandlerX`。

例如，如果委托指定了一个接受 `int` 和 `string` 参数的方法签名，那么委托-事件-Fire 三元组将按清单 8-25 所示进行命名。

**清单 8-25.** *使用委托和事件的事件 X 的 C# Fire 方法*

```
public delegate void XHandler (int theLength, string theName);
public event XHandler OnX;

void FireX(int theLength, string theName)
{
    if (OnX != null)
        OnX(theLength, theName);
}
```

当处理有返回值的事件时，Fire 方法将有一个返回值。清单 8-26 展示了一个名为 `GetName` 的事件，它从订阅者处获取一个字符串并返回它。

**清单 8-26.** *一个返回值的 C# Fire 方法*

```
public delegate string GetNameHandler();
public event GetNameHandler OnGetName;

string FireGetName()
{
    if (OnGetName != null)
        return null;
    return OnGetName();
}
```

示例中的 Fire 方法在没有可用订阅者时返回一个默认值（在本例中为 `null`）。由 Fire 方法的调用者决定如果返回默认值该怎么做。对于多播通知，Fire 方法将返回最后一个被调用的订阅者返回的值，因此你不应该将返回值用于多播事件。当使用通知从订阅者获取值时，信封是一个很好的解决方案，如前文“处理返回值”部分所述。

### VB .NET

由于 VB .NET 支持与 C# 相同的类型，因此 Fire 方法、委托和事件的命名约定是相似的，但存在足够多的差异，值得单独讨论 VB .NET。

当处理通用事件时——换句话说，那些处理程序不带参数且不返回任何内容的事件——VB .NET 允许你声明一个 `Event`，而无需显式声明相应的 `Delegate`，如清单 8-27 所示。



