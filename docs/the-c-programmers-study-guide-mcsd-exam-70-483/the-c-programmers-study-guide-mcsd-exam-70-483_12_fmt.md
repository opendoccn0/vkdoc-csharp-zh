# PropertyChangedEventHandler

`PropertyChangedEventHandler` 是定义在 `System.ComponentModel` 命名空间中的一个委托。它与事件一起使用，用于引用一个方法，当组件上的某个属性发生更改时，该方法将被调用。

## 语法

```csharp
public delegate void PropertyChangedEventHandler(
    object sender,
    PropertyChangedEventArgs e
)
```

`PropertyChanged` 事件在 `INotifyPropertyChanged` 接口中使用了一个 `PropertyChangedEventHandler` 委托。实现了 `INotifyPropertyChanged` 接口的类必须定义 `PropertyChanged` 事件定义。

### 代码片段

```csharp
using System.ComponentModel;
using System;
public class Person : INotifyPropertyChanged
{
    private string name;
    // Declare the event
    public event PropertyChangedEventHandler PropertyChanged;
    public Person()
    {
    }
    public Person(string value)
    {
        this.name = value;
    }
    public string PersonName
    {
        get { return name; }
        set
        {
            name = value;
            // Call OnPropertyChanged whenever the property is updated
            OnPropertyChanged("PersonName");
        }
    }
    // Create the OnPropertyChanged method to raise the event
    protected void OnPropertyChanged(string name)
    {
        PropertyChangedEventHandler handler = PropertyChanged;
        if (handler != null)
        {
            handler(this, new PropertyChangedEventArgs(name));
        }
    }
}
class Program
{
    static void Main(string[] args)
    {
        Person person = new Person();
        person.PropertyChanged += OnPropertyChanged;
        person.PersonName = "Ali";
    }
    private static void OnPropertyChanged(object sender, PropertyChangedEventArgs e)
    {
        Person person = (Person)sender;
        Console.WriteLine("Property [{0}] has a new value = [{1}]",
            e.PropertyName, person.PersonName);
    }
}
//Output
Property [PersonName] has a new value = [Ali]
```

## 事件的优点

1.  事件封装了委托；它通过限制使用赋值运算符 `=` 来避免方法引用的覆盖。

2.  与委托不同，事件不能在类外部被调用，这确保了事件只会在满足特定条件时被触发。

## 总结

*   委托是函数指针。它们将方法的引用存储在委托对象内部。

*   委托可以在代码中的任何位置被调用来调用方法。

*   `Action` 委托存储不返回值的方法的引用。

*   `Func` 委托存储返回值的方法的引用。

*   `Predicate` 委托存储接受一个输入参数并返回 `bool` 值的方法的引用。

*   委托中的协变应用于方法的返回类型。

*   委托中的逆变应用于方法的输入参数。

*   Lambda 表达式用于创建匿名方法。

*   事件封装了一个委托，并在满足特定条件时执行所引用的方法。

## 代码挑战

### 挑战 1：学生成绩单应用程序

编写一个处理学生成绩单的应用程序。该应用程序应保存计算机科学、数学和英语的分数。每个科目总分为 50 分。如果学生获得至少 75/150 分，将触发一个事件并显示通过考试的祝贺消息。否则，将显示“F”等级。

## 实践考试题

### 挑战 1：当人名更改时调用事件

创建一个具有 `Name` 属性的 `Person` 类。你的任务是调用一个事件来检查人名是否已更改，并为该人名分配一个新值。

### 问题 1

假设你正在编写一个类，该类需要一个能够引用具有两个字符串输入参数并返回一个整数值的方法的委托。从以下选项中选择正确的委托。

```
A)
Action
B)
Func
C)
Predicate
D)
EventArgs
```

### 问题 2

你正在实现一个方法，该方法创建了一个名为 `Person` 的类的实例。`Person` 类包含一个名为 `Die` 的公共事件。以下代码段定义了 `Die` 事件：

```csharp
Public event EventHandler Die;
```

你需要使用 lambda 表达式为 `Die` 事件创建一个事件处理程序。

```
A)
Person person = new Person();
person.Die = (s, e) => { /*Method Body*/};
B)
Person person = new Person();
person.Die -= (s, e) => { /*Method Body*/};
C)
Person person = new Person();
person.Die += (s, e) => { /*Method Body*/};
D)
Person person = new Person();
person.Die += () => { /*Method Body*/};
```

### 问题 3

假设你正在编写一个方法，该方法有一个字符串输入参数，如果字符串输入参数的值是大写的，则返回 `True`。你将使用以下哪个委托来引用此方法？

1.  `Action<bool, string>`

2.  `Func<bool, string>`

3.  `Predicate<string>`

4.  `EventHandler`

### 答案

1.  B

2.  C

3.  C