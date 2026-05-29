# 5. 实现委托与事件

在任何现代语言中，事件驱动开发都用于围绕各种事件来构建程序。当满足特定条件时，这些事件会执行特定的功能，例如，当用户点击“退出”按钮时关闭应用程序。或者当温度升高时关闭系统等。

在本章中，我们将学习有关 C# 中事件驱动开发所需了解的一切。

## 委托

`Delegate`（委托）是一种类型，类似于 C/C++ 中的函数指针。它将方法的引用存储在一个委托对象中，以便在代码中的任何位置调用所引用的方法。它还允许将方法作为另一个方法的参数进行传递。与 C++ 中的函数指针不同，委托是类型安全的函数指针。

`Delegate` 声明定义了一个可以引用方法的类型，该方法具有相同的参数集并返回一个类型。单个委托对象可以持有多个方法的引用，这些方法可以在单个事件上被调用。

### 语法

```
access_specifier delegate retun_type delegateName(argument_list);
```

### 代码片段

- `new delegateName(display);` 将 `display` 方法的引用传递给 `delegateName` 构造函数。

- `del("Ali Asad");` 调用 `del`，从而调用 `display` 方法。

```
//声明一个委托
public delegate void delegateName(string msg);
// 声明一个与委托具有相同签名的方法。
static void display(string msg)
{
Console.WriteLine(msg);
}
static void Main(string[] args)
{
// 创建委托的实例
delegateName del = new delegateName(display);
//调用委托
del("Ali Asad");
}
清单 5-1.
声明、实例化并使用委托
```

`Delegate` 也可以直接存储方法的引用。请参见以下代码片段。

```
// 创建委托的实例
delegateName del = display;
清单 5-2.
直接存储方法的引用
```

`Delegate` 也可以通过使用 `.invoke` 方法来调用。请参见以下代码片段。

```
//通过使用 .invoke() 并传递字符串 msg 来调用方法
del.Invoke("Ali Asad");
清单 5-3.
使用 .invoke 方法
```

### 多播委托

`Delegate` 持有多个方法的引用，称为多播委托。它有助于调用多个方法。

- 通过使用 `+=`，委托可以在现有存储的引用之上添加新的方法引用。

- 通过使用 `-=`，委托可以从委托实例中移除一个方法的引用。

- `del +=` 在现有方法引用之上添加方法引用。

- `del("Ali Asad");` 按照添加的顺序依次调用所有方法。

```
using System;
//声明一个委托
public delegate void delegateName(string msg);
class MyClass
{
// 声明一个与委托具有相同签名的方法。
static void display(string msg)
{
Console.WriteLine("display: {0}", msg);
}
static void show(string msg)
{
Console.WriteLine("show: {0}", msg);
}
static void screen(string msg)
{
Console.WriteLine("screen: {0}", msg);
}
static void Main(string[] args)
{
delegateName del = display;
//多播委托
del += show;
del += screen;
//调用委托
del("Ali");
}
}
//输出
display: Ali
show: Ali
screen: Ali
清单 5-4.
添加多个方法的引用
```

- `del -= show;` 从委托实例中移除 `show` 方法的引用。

```
using System;
//声明一个委托
public delegate void delegateName(string msg);
class MyClass
{
// 声明一个与委托具有相同签名的方法。
static void display(string msg)
{
Console.WriteLine("display: {0}", msg);
}
static void show(string msg)
{
Console.WriteLine("show: {0}", msg);
}
static void screen(string msg)
{
Console.WriteLine("screen: {0}", msg);
}
static void Main(string[] args)
{
delegateName del = display;
//多播委托
del += show;
del += screen;
//移除方法的引用
del -= show;
//调用委托
del("Ali");
}
}
//输出
display: Ali
screen: Ali
清单 5-5.
从委托实例中移除方法的引用
```

- `del.GetInvocationList();` 返回存储在 `del` 中的所有被引用方法的列表。

```
using System;
//声明一个委托
public delegate int delegateName();
class MyClass
{
static int Get20()
{
Console.Write("Get20(): ");
return 20;
}
static int Get30()
{
Console.Write("Get30(): ");
return 30;
}
static int Get15()
{
Console.Write("Get15(): ");
return 15;
}
static void Main(string[] args)
{
delegateName del = Get20;
//添加方法引用
del += Get30;
del += Get20;
del += Get15;
foreach (delegateName item in del.GetInvocationList())
{
//调用每个方法，并显示返回值
Console.WriteLine(item());
}
}
}
//输出
Get20(): 20
Get30(): 30
Get20(): 20
Get15(): 15
清单 5-6.
通过使用 getinvocationlist 方法遍历每个方法
```

### 常见内置委托

C# 提供了许多用于常见用途的内置委托。这些内置类型提供了一种简写表示法，实际上消除了声明委托类型的需要。

一些常见的内置委托包括：

- `Action`

- `Action<>`

- `Func<>`

- `Predicate<>`

#### `Action`

`Action` 是 `System` 命名空间中可用的内置委托类型。它可以用于不返回值且没有参数列表的方法。

语法：

```
public delegate void Action()
```

代码片段：

```
using System;
class MyClass
{
    static void voidMethod()
    {
        Console.WriteLine("Void Method");
    }
    static void emptyMethod()
    {
        Console.WriteLine("Empty Method");
    }
    static void Main(string[] args)
    {
        Action act = voidMethod;
        act += emptyMethod;
        act();
    }
}
//输出
Void Method
Empty Method
列表 5-7.
使用 Action 委托
```

#### `Action<>`

`Action<>` 是一个泛型委托。它可以用于至少有一个参数且不返回值的方法。`Action<>` 委托有 16 个泛型重载，这意味着它可以接受最多 16 个 void 方法的参数。

代码片段：

- `Action<>` 委托是类型安全的，这意味着它可以接受任何类型的参数，并且参数类型在编译时将是类型安全的。

```
using System;
class MyClass
{
    static void myintMethod(int i)
    {
        Console.WriteLine("myintMethod: i = {0}", i);
    }
    static void myintStringMethod(int i, string s)
    {
        Console.WriteLine("myintStringMethod: i = {0} s = {1}", i, s);
    }
    static void Main(string[] args)
    {
        Action<int> myIntAct = myintMethod;
        Action<int, string> myIntStringAct = myintStringMethod;
        myIntAct(22);
        myIntStringAct(22, "Ali");
    }
}
//输出
myintMethod: i = 22
myintStringMethod: i = 22 s = Ali
列表 5-8.
使用 Action 委托
```

#### `Func<>`

`Func<>` 是一个泛型委托。它可以用于返回值且可能有参数列表的方法。`Func<>` 的最后一个参数决定了方法的返回类型，其余参数用于方法的参数列表。`Func<>` 委托有 17 个泛型重载，这意味着它将最后一个参数用作方法的返回类型，其余 16 个可用作方法的参数列表。此外，如果 `Func<>` 只有一个参数，那么它的第一个参数将被视为方法的返回类型。

代码片段：

- `Func<>` 中的第一个参数决定方法的返回类型，其余参数被视为方法的参数类型列表。

```
using System;
class MyClass
{
    static int Add(int x, int y)
    {
        Console.Write("{0} + {1} = ", x, y);
        return (x + y);
    }
    static int Min(int x, int y)
    {
        Console.Write("{0} - {1} = ", x, y);
        return (x - y);
    }
    static int Mul(int x, int y)
    {
        Console.Write("{0} * {1} = ", x, y);
        return (x * y);
    }
    static string Name()
    {
        Console.Write("My name is = ");
        return "Ali Asad";
    }
    static string DynamicName(string name)
    {
        Console.Write("My name is = ");
        return name;
    }
    static void Main(string[] args)
    {
        //返回字符串值
        Func<string> info = Name;
        Console.WriteLine(info());
        //返回字符串，并将字符串作为参数
        Func<string, string> dynamicInfo = DynamicName;
        Console.WriteLine(dynamicInfo("Hamza Ali"));
        //返回整数，并将两个整数作为参数
        Func<int, int, int> calculate = Add;
        calculate += Min;
        calculate += Mul;
        foreach (Func<int, int, int> item in calculate.GetInvocationList())
        {
            Console.WriteLine(item(10,5));
        }
    }
}
//输出
My name is = Ali Asad
My name is = Hamza Ali
10 + 5 = 15
10 - 5 = 10
10 * 5 = 50
列表 5-9.
使用 Func 委托
```

#### `Predicate<T>`

谓词委托表示一个方法，该方法接受一个输入参数，并根据某些条件返回一个 `bool` 值。

语法：

```
public delegate bool Predicate<T>(T obj)
```

代码片段：

```
using System;
class MyClass
{
    static bool Even (int i)
    {
        return (i % 2 == 0);
    }
    static void Main(string[] args)
    {
        Predicate<int> isEven = Even;
        Console.WriteLine(isEven(7));
    }
}
//输出
False
列表 5-10.
使用 Predicate 判断数字是否为偶数
```

### 委托中的变体

借助委托中的变体，方法无需与委托类型完全匹配。因为变体在将委托类型与方法签名匹配时提供了一定程度的灵活性，我们可以通过以下两种方式使用变体。

1. 协变  

2. 逆变  

#### 协变

协变应用于方法的返回类型。借助协变，委托可以持有对某个方法的引用，该方法的返回值是委托签名中返回类型的派生类型。

代码片段：

```
using System;
class  Parent { }
class  Child : Parent { }
delegate Parent CovarianceHandle();
class Program
{
    static Child CovarianceMethod()
    {
        Console.WriteLine("Covariance Method");
        return new Child();
    }
    static void Main(string[] args)
    {
        //协变
        CovarianceHandle del = CovarianceMethod;
        del();
    }
}
//输出
Covariance Method
列表 5-11.
委托中的协变
```

#### 逆变

逆变应用于方法的参数类型。借助逆变，委托可以持有对某个方法的引用，该方法的参数值是委托签名参数类型的基类型。

代码片段：

```
using System;
class  Parent { }
class  Child : Parent { }
delegate void ContravarianceHandle(Child c);
class Program
{
    static void ContravarianceMethod(Parent p)
    {
        Child ch = p as Child;
        Console.WriteLine("Contravariance Method");
    }
    static void Main(string[] args)
    {
        ContravarianceHandle del = ContravarianceMethod;
        Child child = new Child();
        //逆变
        del(child);
    }
}
//输出
Contravariance Method
列表 5-12.
委托中的逆变
```

### 委托的问题

委托存在一些问题，而事件克服了这些问题。这些问题包括：

1. 任何人都可以使用赋值运算符，这可能会覆盖方法的引用。

# 委托与匿名方法

## 委托中方法引用的覆盖

```csharp
using System;
class Program
{
    static void Display()
    {
        Console.WriteLine("Display");
    }
    static void Show()
    {
        Console.WriteLine("Show");
    }
    static void Main(string[] args)
    {
        Action act = Display;
        act += Show;
        act = Display;
        act();
    }
}
//输出
Display
```

列表 5-13. 在委托中覆盖方法的引用

## 委托的调用与封装

委托可以在代码中的任何位置调用，这可能会破坏封装规则。

```csharp
using System;
class Room
{
    public Action<int> OnHeatAlert;
    int temp;
    public int Temperature
    {
        get { return this.temp; }
        set
        {
            temp = value;
            if (temp > 60)
            {
                if (OnHeatAlert != null)
                {
                    OnHeatAlert(temp);
                }
            }
        }
    }
}
class Program
{
    static void Alarm(int temp)
    {
        Console.WriteLine("Turn On AC, Its hot. Room temp is {0}", temp);
    }
    static void Main(string[] args)
    {
        Room room = new Room();
        room.OnHeatAlert = Alarm;
        //OnHeatAlert 将被调用
        room.Temperature = 90;
        room.Temperature = 15;
        //OnHeatAlert 将被调用
        //房间不热，不应该被调用
        room.OnHeatAlert(room.Temperature);
        //委托在 Room 类外部被调用
    }
}
//输出
Turn On AC, Its hot. Room temp is 90
Turn On AC, Its hot. Room temp is 15
```

列表 5-14. 房间温度过高警报

## 匿名方法

匿名方法是一种没有名称的方法。这些方法是使用 `delegate` 关键字定义的。匿名方法在其签名中没有返回类型。其返回类型取决于持有其引用的委托变量的类型。

### 语法

```csharp
delegate_type delegate_variable = delegate (parameter_list)
{
    //方法体
};
```

### 代码片段

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        //不返回值的匿名方法
        Action act = delegate ()
        {
            Console.WriteLine("在匿名方法内部");
        };
        //返回值的匿名方法
        Func func = delegate (int num)
        {
            Console.Write("在 Func 内部: ");
            return (num * 2);
        };
        act();
        Console.WriteLine(func(4));
    }
}
//输出
在匿名方法内部
在 Func 内部: 8
```

清单 5-15. 实现匿名方法

```csharp
using System;
class Program
{
    public static void TestAnonymous(Action act)
    {
        act();
    }
    static void Main(string[] args)
    {
        TestAnonymous(delegate ()
        {
            Console.WriteLine("将匿名方法作为方法参数传递");
        });
    }
}
//输出
将匿名方法作为方法参数传递
```

清单 5-16. 将匿名方法作为方法参数传递

## Lambda 表达式

Lambda 表达式是实现匿名方法的更优版本。

### 语法

```csharp
delegate_type delegate_variable = (parameter_list) =>
{
    //方法体
};
```

或者

```csharp
delegate_type delegate_variable = (parameter_list) => 表达式;
```

要创建 lambda 表达式，我们在 lambda 运算符 `=>` 的左侧指定输入参数（如果有），并在另一侧放置表达式或语句块。

### 代码片段

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        //不返回值的 Lambda 表达式
        Action act = () =>
        {
            Console.WriteLine("在 Lambda 表达式内部");
        };
        //返回值的 Lambda 表达式
        Func func = (int num) =>
        {
            Console.Write("在 Func 内部: ");
            return (num * 2);
        };
        act();
        Console.WriteLine(func(4));
    }
}
//输出
在匿名方法内部
在 Func 内部: 8
```

清单 5-17. 使用 lambda 表达式实现匿名方法

如果匿名方法的主体只包含单个语句，那么花括号 `{}` 和用于返回值的 `return` 关键字是可选的。请参见以下代码片段：

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        //不返回值的 Lambda 表达式
        Action act = () => Console.WriteLine("Hello World");
        //返回值的 Lambda 表达式
        Func func = (int num) => num * 2;
        act();
        Console.WriteLine(func(4));
    }
}
//输出
Hello World
在 Func 内部: 8
```

清单 5-18. 实现内联匿名方法

Lambda 表达式还提供了不指定参数类型的能力。其参数类型将取决于持有其引用的委托类型的参数类型。请参见以下代码片段。

```csharp
//name 的类型将是 string
Action<string> actName = (name) => Console.WriteLine(name);
//对于单个参数，我们可以省略 () 括号
Action<string> actName2 = name => Console.WriteLine(name);
Func<int, int> mul = (x) => x * 2;
actName("Ali");
actName2("Ali");
Console.WriteLine(mul(10));
//输出
Ali
Ali
```

清单 5-19. 不指定参数类型的匿名方法

```
using System;
class Program
{
    static void TestLambda(Action act)
    {
        Console.WriteLine("测试 Lambda 方法");
        act();
    }
    static void Main(string[] args)
    {
        //将 Lambda 表达式作为参数传递
        TestLambda(() =>
        {
            Console.WriteLine("在 Lambda 内部");
        });
    }
}
//输出
测试 Lambda 方法
在 Lambda 内部
```

清单 5-20.
将 lambda 表达式作为方法参数传递

## 事件

事件是在满足指定条件时执行的操作。它会通知所有订阅者即将执行的操作。例如，当 Windows 10 事件启动时，微软通知每位客户免费更新其操作系统。因此，在这种情况下，微软是发布者，它启动（引发）了 Windows 10 事件并通知了客户，而客户是事件的订阅者，他们参与（处理）了该事件。

类似地，在 C# 中，事件用于在类中，当对象发生某些事情时向该类的客户端提供通知。事件是使用委托声明的。因此，包含事件及其委托定义的类称为发布者。另一方面，接受事件并提供事件处理程序的类称为订阅者。

### 语法

```
event delegate_type OnEventName;
```

### 代码片段

*   事件始终是类或结构的数据成员。它不能在方法内部声明。

*   良好的命名约定是，仅当自定义委托名称将用于事件时，才在其后添加 `EventHandler` 后缀。

```
delegate void DieEventHandler();
class Person
{
    //声明一个事件
    public event DieEventHandler Die;
}
```

清单 5-21.
声明一个事件

*   事件始终使用 `+=` 进行订阅，例如 `myRoom.Alert += OnAlert;`。不能使用单个赋值运算符进行订阅。

*   事件通过使用 `object.EventName -= MethodName;` 取消订阅。

*   `myRoom.Temperature = 65;` 警报事件将被调用，因为房间温度大于 60。因此条件满足，事件将被调用。

*   对于命名约定，建议仅当方法将用于事件时，才在其名称前添加 `On` 前缀，例如 `OnAlert`。

*   事件应始终在其定义的类内部调用。与委托不同，事件不能在定义它们的类外部调用。

```
using System;
class Room
{
    public event Action Alert;
    private int Temperature;
    public int Temperature
    {
        get { return this.Temperature; }
        set
        {
            this.Temperature = value;
            if(Temperature > 60)
            {
                if(Alert != null)
                {
                    Alert (this);
                }
            }
        }
    }
}
class Program
{
    static void Main(string[] args)
    {
        Room myRoom = new Room();
        //订阅事件
        myRoom.Alert += OnAlert;
        //警报事件将被调用
        myRoom.Temperature = 65;
    }
    private static void OnAlert(object o)
    {
        Room room = (Room)o;
        Console.WriteLine("正在关闭。房间温度为 {0}", room.Temperature);
    }
}
//输出
正在关闭。房间温度为 65
```

清单 5-22.
处理和引发事件

### 使用内置委托实现事件

C# 提供了一些重要的委托来实现事件。这些委托在某些情况下很有用。其中一些委托包括：

*   `EventHandler`

*   `PropertyChangedEventHandler`