# 事件

## 摘要

事件使对象能够在发生感兴趣的事情时通知其他对象。引发事件的对象称为发布者，处理事件的对象称为订阅者。

## 发布者

为了演示事件的使用，将首先创建发布者。这将是一个继承自 `ArrayList` 的类，但此版本将在向列表中添加项时引发一个事件。在创建事件之前，需要一个将容纳订阅者的委托。这可以是任何类型的委托，但标准设计模式是使用一个接受两个参数的 void 委托。第一个参数指定事件的源对象，第二个参数是类型为 `System.EventArgs` 类或其派生类的类型。此参数通常包含事件的详细信息，但在此示例中无需传递任何事件数据，因此将使用基类 `EventArgs` 作为参数的类型。

```csharp
public delegate void
  EventHandlerDelegate(object sender,
                       System.EventArgs e);

class Publisher : System.Collections.ArrayList
{
  // ...
}
```

### Event 关键字

定义了委托后，可以在 `Publisher` 类中使用 `event` 关键字创建事件，后跟委托和事件名称。`event` 关键字创建一种特殊的委托，该委托只能在其声明的类内部调用。其访问级别为 public，以便允许其他类订阅此事件。`event` 关键字后面的委托称为事件委托。事件名称通常是一个动词。在这种情况下，事件将在添加项之后引发，因此使用动词 "Add" 的过去式 "Added"。如果改为创建前置事件（在实际事件之前引发），则将使用动词的 –ing 形式，在本例中为 "Adding"。

```csharp
public event EventHandlerDelegate Added;
```

或者，可以使用预定义的 `System.EventHandler` 委托来代替此自定义事件委托。此委托与之前定义的委托相同，并在 .NET 类库中用于创建没有事件数据的事件。

## 事件调用者

为了调用事件，可以创建一个事件调用者。此方法的命名约定是在事件名称前加上单词 "On"，在本例中变为 `OnAdded`。该方法具有 protected 访问级别，以防止从无关的类调用它，并且被标记为 virtual 以允许派生类重写它。它接受事件参数作为其一个参数，在本例中为 `EventArgs` 类型。该方法仅当事件不为 null 时才会引发事件，这意味着仅当事件有任何已注册的订阅者时。要引发事件，将 `this` 实例引用作为发送者传递，并将 `EventArgs` 对象作为传递给该方法的对象传递。

```csharp
protected virtual void OnAdded(System.EventArgs e)
{
  if (Added != null) Added(this, e);
}
```

### 引发事件

现在类中有了一个事件及其调用方法，最后一步是重写 `ArrayList` 的 `Add` 方法，使其能够引发该事件。在这个重写版本的方法中，首先调用基类的 `Add` 方法，并存储其结果。然后通过 `OnAdded` 方法引发事件，并向其传递 `System.EventArgs` 类中的 `Empty` 字段，该字段表示一个不含数据的事件。最后，将结果返回给调用方。

```csharp
public override int Add(object value)
{
  int i = base.Add(value);
  OnAdded(System.EventArgs.Empty);
  return i;
}
```

完整的发布者类现在如下所示。

```csharp
class Publisher : System.Collections.ArrayList
{
  public delegate void
    EventHandlerDelegate(object sender,
                         System.EventArgs e);
  public event EventHandlerDelegate Added;
  protected virtual void OnAdded(System.EventArgs e)
  {
    if (Added != null) Added(this, e);
  }
  public override int Add(object value)
  {
    int i = base.Add(value);
    OnAdded(System.EventArgs.Empty);
    return i;
  }
}
```

## 订阅者

为了使用发布者类，将创建另一个类来订阅该事件。

```csharp
class Subscriber
{
  //...
}
```

## 事件处理程序

该类包含一个事件处理程序，这是一个与事件委托具有相同签名的方法，用于处理事件。处理程序的名称通常与事件名称相同，后跟“EventHandler”后缀。

```csharp
class Subscriber
{
  public void AddedEventHandler(object sender,
                                System.EventArgs e)
  {
    System.Console.WriteLine("AddEvent occurred");
  }
}
```

## 订阅事件

发布者类和订阅者类现已完成。为了演示它们的用法，添加了一个 `Main` 方法，在其中创建了 `Publisher` 和 `Subscriber` 类的对象。为了将 `Subscriber` 对象中的处理程序注册到 `Publisher` 对象的事件中，需要将事件处理程序添加到事件中，就像添加委托一样。然而，与委托不同的是，不能从其包含类的外部直接调用该事件。相反，事件只能由 `Publisher` 类引发，在本例中，当向该对象添加项时就会引发事件。

```csharp
class MyApp
{
  static void Main()
  {
    Subscriber s = new Subscriber();
    Publisher  p = new Publisher();
    p.Added += s.AddedEventHandler;
    p.Add(10); // AddEvent occurred
  }
}
```