# 我们在编写事件处理系统时面临的最大问题，是如何在可能为任意数据类型的监听器上调用事件。一个`Listener`可以是任何类型的类，由于我们无法预先知道其具体类型，因此也就不知道它支持哪些函数以及我们可以调用哪些函数。`SendMessage`和`BroadcastMessage`方法让我们能够轻松绕过这个问题，因为它们只需要我们*通过字符串*提供一个函数名，就能在对象的所有组件中为我们执行该函数，无论对象的数据类型是什么——前提是该函数确实存在。因此，在考虑事件处理的替代方案时，我们需要能够实现类似行为的解决方案。在 C#中至少有兩種可能性：*接口*和*委托*。

### 接口

`接口`是 C#原生的一项强大功能，并非 Unity 特有。它们允许你创建一种特殊的运行时多态性，并为有效的事件处理提供了解决方案。让我们看看具体如何操作。简而言之，使用 C#接口时，你首先需要一起定义一个或多个函数，如清单 10-4 所示。

*清单 10-4. 在 C#中声明接口*

```
public interface IListener
{
    //通过监听器接口调用的事件
    void OnEventOccured(EVENT_TYPE EType, int Param);
}
```

至此，我们已经为潜在的事件监听器定义了一个接口。接下来，*任何*类都可以实现这个接口。这意味着该类*保证*会实现`IListener`接口中指定的`OnEventOccured`函数，如清单 10-5 所示。

*清单 10-5. 在 C#中实现接口*

```
public class Listener : MonoBehaviour, IListener
{
    //[... 其他内容]

    //实现接口 - 在事件发生时调用
    public void OnEventOccured(EVENT_TYPE EType, int Param)
    {
        Debug.Log ("我的事件被调用了");
    }
}
```

现在，*任何*其他类都可以通过`IListener`接口直接与`Listener`交互，而无需知道其*真实数据类型*。它只需要了解`IListener`接口即可。请参考清单 10-6 和 10-7。这两个示例代表两个完全独立的脚本文件，共同定义了一个示例事件处理系统和一个示例`Listener`，仅用于演示目的，使用了接口。这两个脚本都应附加到场景中的同一个对象上，以便在 Unity 中测试其功能。完成此操作后，每次按键时，`NotficationsManager`都会通过接口向已注册的监听器发送通知。请注意，这个类如何实现与我们在第 3 章中使用的`SendMessage`和`BroadcastMessage`功能完全相同的行为，但没有额外的性能开销。快去试试吧！

*清单 10-6. NotificationsManager.cs：定义接口和通知管理器*

```
//------------------------------------
using UnityEngine;
using System.Collections;
using System.Collections.Generic;
//------------------------------------

public interface IListener
{
    //通过监听器接口调用的事件
    void OnEventOccured(NotificationsManager.EVENT_TYPE EType = NotificationsManager.EVENT_TYPE.ON_ENEMYDESTROYED, int Param = 0);
}

//------------------------------------
public class NotificationsManager : MonoBehaviour
{
    //在此定义事件类型...
    public enum EVENT_TYPE {ON_ENEMYDESTROYED = 0, ON_LEVELRESTARTED = 1, ON_POWERUPCOLLECTED = 2, ON_KEYPRESS=3};

    //监听器集合
    private List<IListener> Listeners = new List<IListener>();

    //------------------------------------
    //添加监听器的函数
    public void AddListener(IListener lObject)
    {
        //将监听器添加到列表
        Listeners.Add(lObject);
    }

    //------------------------------------
    void PostEvent(EVENT_TYPE EType = EVENT_TYPE.ON_ENEMYDESTROYED, int Param = 0)
    {
        //通知所有监听器
    }
}
```



```csharp
for(int i=0; i<Listeners.Count; i++)
{
    Listeners[i].OnEventOccured(EType, Param);
}
```

```csharp
void Update()
{
    if(Input.anyKeyDown)
    {
        //向所有监听器发送按键事件
        PostEvent(EVENT_TYPE.ON_KEYPRESS,0);
    }
}
```

*代码清单 10-7. Listener.cs：示例监听器对象*

```csharp
using UnityEngine;
using System.Collections;

public class Listener : MonoBehaviour, IListener
{
    private NotificationsManager NM = null;

    void Start()
    {
        //获取通知管理器
        NM = GetComponent<NotificationsManager>();
        //添加为监听器
        NM.AddListener(this);
    }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 10 章：优化与改进**

**309**

```csharp
    //实现接口——事件触发时调用
    public void OnEventOccured(NotificationsManager.EVENT_TYPE EType = NotificationsManager.EVENT_TYPE.ON_ENEMYDESTROYED, int Param = 0)
    {
        Debug.Log ("我的事件被调用");
    }
}
```

**注意** 演示接口的示例项目可在本书的配套文件中找到，路径为 `Chapter10/Interfaces/`。

### 委托

接口在不同类型的类之间模拟多态性。相比之下，委托则是在函数或方法层面（而非类层面）工作。想象一下，你可以像对待变量一样对待函数：创建一个*变量*，并在其中存储对另一个*函数*的引用，甚至可以引用*不同*类中的函数。然后，你可以稍后*执行*该变量，从而*调用*它所引用的函数。这实际上就是委托让你实现的功能。委托是一种引用函数的特殊对象。这意味着我们可以通过维护一个委托数组来创建 `NotificationsManager`，该数组引用多个不同监听器对象的函数。要使此机制有效运行，监听器必须遵守的唯一标准或规则是：它们的事件函数保持相同的原型——即具有相同的参数列表和返回类型。让我们通过两个不同的脚本文件来实际演示这一过程：一个用于 `NotificationsManager`，另一个用于 `Listener`（参见代码清单 10-8 和 10-9）。

然后在 Unity 中进行测试。

*代码清单 10-8. NotificationsManager.cs：使用委托定义接口和通知管理器*

```csharp
using UnityEngine;
using System.Collections;
using System.Collections.Generic;

public class NotificationsManager : MonoBehaviour
{
    //在此定义事件类型...
    public enum EVENT_TYPE {ON_ENEMYDESTROYED = 0, ON_LEVELRESTARTED = 1, ON_POWERUPCOLLECTED = 2, ON_KEYPRESS=3};

    //声明监听器委托
    public delegate void ListenerDelegate(NotificationsManager.EVENT_TYPE EType, int Param);

    //监听器委托数组
    private List<ListenerDelegate> Listeners = new List<ListenerDelegate>();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**310**

**第 10 章：优化与改进**

```csharp
    //添加监听器
    public void AddListener(ListenerDelegate Listener)
    {
        Listeners.Add(Listener);
    }

    void PostNotification(NotificationsManager.EVENT_TYPE EType, int Param)
    {
        //通知所有监听器
        for(int i=0; i<Listeners.Count; i++)
        {
            //像调用函数一样调用委托
            Listenersi;
        }
    }

    void Update()
    {
        //按键时通知事件系统
        if(Input.anyKeyDown)
            PostNotification(EVENT_TYPE.ON_KEYPRESS,0);
    }
}
```

*代码清单 10-9. Listener.cs：使用委托创建监听器*

```csharp
using UnityEngine;
using System.Collections;

public class Listener : MonoBehaviour
{
    private NotificationsManager NM = null;

    void Start()
    {
        //获取通知管理器
        NM = GetComponent<NotificationsManager>();
        //添加为监听器
        NM.AddListener(OnEventCall);
    }

    //函数原型与委托匹配
    public void OnEventCall(NotificationsManager.EVENT_TYPE EType, int Param)
    {
        Debug.Log("事件被调用");
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 10 章：优化与改进**

**311**

**注意** 你可能还想通过 `System.Action` 类了解 .NET/Mono 的委托框架。

演示委托的示例项目可在本书的配套文件中找到，路径为 `Chapter10/Delegates/`。



## 编写更简洁的代码

著名计算机科学家肯·汤普森常被引述说：“我最高产的一天，是扔掉了一千行代码。”另一位计算机科学家艾兹格·W·迪杰斯特拉也表达了类似的观点：“简洁是可靠性的前提。”这里蕴含的理念是，在任何可能的情况下都应追求简洁。在编程中，这通常意味着避免不必要的复杂性和冗余；让你的代码更简短、更整洁、更易读，同时保持可靠和高效。在实践中做到这一点其实比听起来要难，而且往往是随着经验积累而逐渐掌握的。不过，有一些技巧和方法你现在就可以用上，来编写更简短、更清晰的 C# 代码，这些代码通常也更容易阅读和维护。

以下是一些通用技巧。

### 三元运算符

*三元*（ternary）一词源自拉丁语，意为“由三部分组成的”。这个名称描述了 C# 中三元运算符的三部分结构，它本质上是一种缩写形式。有时它也被称为*条件运算符*。在编写游戏代码时，你经常需要使用 `if-else` 语句来检查特定条件。然后，根据检查结果，你需要在 `if` 和 `else` 两个代码块中为变量赋予特定的值；类似于清单 10-10 所示。

*清单 10-10. 基于条件为变量赋值*

```
if(DoorClosed == true)
{
    MonsterState = MONSTER_STATE.Idle;
}
else
{
    MonsterState = MONSTER_STATE.Attack;
}
```

三元运算符允许你使用 `?` 和 `:` 符号将这样的代码缩短为一行。

使用三元运算符，清单 10-10 可以缩写为清单 10-11。

*清单 10-11. 使用三元运算符*

```
DoorClosed = (DoorClosed == true) ? MONSTER_STATE.Idle : MONSTER_STATE.Attack;
```

### 空合并运算符

在编程中，值 `null` 表示空、虚无、湮灭、不存在。它表示无效性。编程中一项常见任务是基于 `null` 检查来为变量赋值，以确保我们只处理有效数据。请考虑清单 10-12。

*清单 10-12. 在赋值时检查空值*

```
if(DroneEnemy != null)
    EnemyReference = DroneEnemy;
else
    EnemyReference = BossEnemy;
```

当然，这种语句可以使用我们已经见过的三元运算符来缩短，但针对 `null` 检查，还可以使用空合并运算符进一步缩短，如清单 10-13 所示。

*清单 10-13. 使用空合并运算符缩短代码*

```
DroneEnemy = DroneEnemy ?? BossEnemy;
```

### 自动属性

C# 属性非常有用，因为它们让你有机会在类中设置或读取特定变量时执行额外的功能，例如验证。然而，有时除了基本的赋值之外，你并不需要在设置或获取变量时执行任何功能。在这种情况下，你可以直接使用公共变量来代替属性。但是，你可能仍然希望将变量封装在属性后面，这样以后就可以在不破坏任何现有代码的情况下实现验证。你可以像清单 10-14 那样用冗长的方式实现。

*清单 10-14. 作为访问器的属性*

```
class MyData
{
    //私有成员
    private string sName;

    //公共属性
    public string Name
    {
        get { return sName; }
        set { sName = value; }
    }
}
```

然而，编写此类访问器方法的一种更简洁的替代方案是使用*自动属性*。

等效的代码可以写成清单 10-15 所示。

*清单 10-15. 自动属性*

```
class MyData
{
    //公共属性
    public string Name { get; set; }
}
```



## C# 特性与怪癖

我们可以更进一步，创建只读和只写的自动属性。尽管访问级别仅适用于访问属性的*其他*类，而不适用于所属类本身。`清单 10-16` 创建了一个只读属性，而`清单 10-17` 创建了一个只写属性（如果你真的需要这种东西的话！）。

*清单 10-16\. 只读自动属性*

```
class MyData
{
    //公共属性
    public string Name { get; private set; }
}
```

*清单 10-17\. 只写自动属性*

```
class MyData
{
    //公共属性
    public string Name { private get; set; }
}
```

## C# 特性还是怪癖？

现在让我们考虑 C# 中其他一些更具争议性的特性，这些特性对编写游戏代码很有帮助，例如在扩展 CMOD 时，或者至少了解它们是有用的。这些特性之所以有争议，是因为有些开发者认为它们在任何情况下都毫无用处，除非是最晦涩或最罕见的情况；而另一些开发者则认为它们在许多情况下都很有用。让我们来看看这些特性是什么。

### 私有并不意味着不可访问

假设你声明了一个带有私有变量的类，如`清单 10-18` 所示。你可能会认为该变量是受保护的，除了它所属的实例之外，其他任何实例都无法访问它。该变量不是公共的，而是私有的，所以其他实例肯定无法访问它，对吧？错。

*清单 10-18\. 带有私有变量的类*

```
public class MyClass
{
    private string Name = "DefaultString";
}
```

`清单 10-19` 展示了一个对象可以像访问自己的变量一样自由地访问和编辑另一个实例的私有变量。

*清单 10-19\. 访问私有变量*

```
public class MyClass
{
    private string Name = "DefaultString";

    void TestFunction()
    {
        MyClass C = new MyClass();
        C.Name = "ah ha";
    }
}
```

之所以会发生这种情况，是因为私有变量的限制存在于*类*之间，而不是*实例*之间。*同一个类*的多个实例可以相互访问彼此的私有变量。因此，私有变量*仅*对*不同类*的实例不可访问。

### goto 是 C# 的传送术

在编程中，几乎每个程序员似乎都不喜欢某个语句。它被称为“不良实践”，并受到广泛谴责，以至于人们很容易好奇为什么像 C# 这样的较新语言一开始还要加入这个特性。这个特性就是臭名昭著的 `goto` 语句（读作 *go to*），它允许程序执行突然偏离正常流程，跳转到源文件中另一个指定的位置。因此，它有点像一种传送功能。有些人建议永远不要使用 `goto`，因为它的传送特性会使代码变得晦涩难懂，难以跟踪和理解。然而，适度使用 `goto` 可以证明是有用的，有时甚至能更简洁地提前跳出循环（参见`清单 10-20`）。

*清单 10-20\. 使用 goto*

```
void Search(int Index)
{
    int[,] IntArray = new int[4, 2] { { 2, 2 }, { 5, 5 }, { 5, 1 }, { 2, 8 } };

    for (int i = 0; i < IntArray.GetLength(0); i++)
    {
        for (int j = 0; j < IntArray.GetLength(1); j++)
        {
            if (IntArray[i, j].Equals(Index))
            {
                goto Found;
            }
        }
    }

    Found:
    Debug.Log("GameObject Found");
}
```

### static 无处不在

`static` 关键字在第 4 章创建单例对象时已经讨论过。简而言之，使用 `static` 关键字，你可以添加完全跨越实例作用域边界的变量——也就是说，这些变量保留的值不是针对类的*特定*实例，而是针对所有实例。如果你需要创建一个适用于类*所有*实例的值，就像一个*共享*变量一样，那么静态变量就能派上用场（参见`清单 10-21` 中在类中使用静态变量的例子）。

*清单 10-21\. 使用静态变量*

```
using UnityEngine;
using System.Collections;
```



```csharp
public class MyClass
{
    //变量将在所有实例间共享
    static public int MyVar = 50;

    //变量在不同实例间会有所不同
    public string Name = "";

    //将静态变量打印到控制台
    public void PrintMyVar()
    {
        Debug.Log (MyVar);
    }
}

public class Sample : MonoBehaviour
{
    void Start()
    {
        //声明 MyClass 的实例
        MyClass C1 = new MyClass();
        MyClass C2 = new MyClass();

        //静态变量设置为 100
        MyClass.MyVar = 100;

        //两个类都会打印 100，因为它们共享该变量
        C1.PrintMyVar();
        C2.PrintMyVar();
    }
}
```

**注意：** 使用静态对象时请注意内存管理。Unity 不会自动清理或删除静态引用，即使在场景切换之间也是如此。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**316**

**第 10 章：优化与改进**

### 花括号定义作用域

在考虑变量和作用域时，很容易想到全局变量作用于整个应用程序，类变量作用于整个类，局部变量作用于整个函数，而块变量存在于循环和 if 语句内部。但是，花括号符号 `{ }` 可以在任何函数内部独立使用，无需周围有循环或 if 语句，以便在需要时控制变量作用域（参见清单 10-22）。

*清单 10-22. 非常规的块作用域*

```csharp
void Start()
{
    {
        //花括号内部的作用域
        string Name = "Bob";
        Debug.Log(Name);
    }
    //此处无法访问该变量——将产生编译错误
    Name = "John";
    Debug.Log(Name);
}
```

## 总结

至此，我们结束了在 Unity 引擎中进行专业游戏开发的这个密集的 C# 课程。我们涵盖了很多内容。CMOD 已经完成，阅读完本章后，您将更有能力进行潜在的改进和优化，例如添加更多关卡以及使用接口或委托来完善事件系统。此外，您还了解了一些在使用 C# 时需要牢记的潜在技巧和窍门，这些技巧确实有助于提高您的工作效率。

现在，尽管还有更多内容需要查看和学习（而且总是如此），您仍然可以反复使用这里的概念，其潜力几乎是无限的。仅使用本书中提供的代码和想法，您就能创造出令人惊叹的成果。我希望这本书能为您带来游戏开发的成功。那么，在此祝贺您完成了本书的学习，并创建了一个基于坚实代码的卡通第一人称射击游戏——它还有进一步扩展的潜力。我是艾伦·索恩，就此搁笔。

但在结束之前，让我们回顾一下本章的内容。完成本章后，您应该能够做到以下几点：

-   理解 CMOD 可以如何扩展
-   了解如何使用 `Application.LoadLevel` 加载新关卡
-   异步和附加地加载关卡
-   使用接口改进事件系统

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 10 章：优化与改进**

**317**

-   了解通过使用委托实现事件和其他回调的潜力
-   体会缩短代码并提高其可读性的好处
-   使用自动属性
-   理解三元运算符和空合并运算符
-   理解私有变量的局限性
-   有效使用 `goto`
-   理解静态变量的用处
-   理解花括号与变量作用域的关系

[www.it-ebooks.info](http://www.it-ebooks.info/)

