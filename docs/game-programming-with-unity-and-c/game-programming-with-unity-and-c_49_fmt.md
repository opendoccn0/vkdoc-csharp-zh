# 44. 结论

本章标志着我们最后一个示例项目以及本书的结束。自开始以来，我们走了很长的路，学到了很多，我为你走到这一步而喝彩！

话虽如此，但请不要开始感到无聊。C# 是一种功能丰富的古老语言，我们几乎没有展示出 Unity 游戏引擎的全部能力。还有更多东西需要学习。不要停止寻找新信息，不断为你的工具箱添加工具！

让我们总结一下这个项目的内容，然后我们将分享一些关于你接下来学习方向的建议。即使你决定在此之后不非常严格地规划学习，仅仅尝试实现新事物也能让你走得很远。如果你从头到尾阅读了本书，你应该对你所工作的环境有所了解，这让你有了一些自由发挥的空间，去尝试你真正感兴趣的东西。这样你可能不会有太多指导，但自己解决问题可以帮助你提高解决问题的能力。继续尝试新事物，如果你陷入困境，退一步重新评估。你总可以在未来某个时候，当你学到了新东西、成为更好的程序员后，再回头处理一个高难度的项目——而从事你最关心的事情将有助于保持你的兴趣。

## 物理游乐场回顾

本项目让我们积累了处理 Unity 3D 物理系统的经验，以及一些关于如何处理向量和 3D 运动的新概念。以下是主要收获的总结：

*   向量的`模`是一个浮点值，表示向量所经过的距离。它也可以被称为向量的`长度`。`Vector3.magnitude` 成员是一个返回该模值的属性。

*   `归一化`一个向量会使其指向与之前相同的方向，但使其模长仅为 1。这意味着将一个归一化向量乘以一个整数或浮点数，将使其沿向量方向移动相应数量的单位。

*   物理更新与常规帧更新不同步。每次物理更新都会以固定的时间间隔发生，默认是`每秒 50 次更新`（每 0.02 秒一次）。如有必要，它们可能在一帧内发生多次，也可能每隔一帧或每隔三帧发生一次——这完全取决于帧率。要点是，无论游戏运行得慢（低帧率，卡顿）还是快（高帧率，流畅），更新都会每秒发生 50 次。

*   每帧与物理组件（如 `Rigidbody`）交互的脚本应使用内置事件方法 `FixedUpdate`，而不是 `Update`。`FixedUpdate` 在每次物理更新时发生，因此默认情况下每秒执行 50 次。

*   如果一个 `GameObject` 要由 `Rigidbody` 控制，则不应通过脚本直接移动其 `Transform`。相反，应使用 `Rigidbody.AddForce` 方法添加力。

*   `基本`碰撞体类型是用于基本形状的碰撞体：盒碰撞体、球碰撞体和胶囊碰撞体。

*   要创建一个由多个基本碰撞体定义形状的 `Rigidbody`，请使用一个附加了 `Rigidbody` 组件的根 `GameObject`，然后将碰撞体附加到子 `GameObject` 上。这就是`复合碰撞体`。只有根 `GameObject` 需要 `Rigidbody` 组件。所有碰撞体都将被视为由根 `Rigidbody` 控制的同一整体对象的一部分。

## Unity 的进一步学习

让我们来探讨一些与 Unity 引擎相关的零散知识点，你可能会感兴趣。这些是我们为了保持项目简洁而未深入探讨的内容。如果你有兴趣了解引擎的某个功能，官方 Unity 网站上的 Unity 手册页面是一个很好的起点。

你最喜欢的搜索引擎应该能轻松引导你找到手册页面。只需搜索“unity manual”，然后在末尾加上你感兴趣的功能，例如“unity manual coroutines”。

### 资源商店

资源商店是其他 Unity 开发者上传可在引擎内使用的产品的地方，包括用于代码扩展和游戏功能的脚本、3D 模型或 2D 图形、音乐、音效等。顾名思义，任何可以在你的项目窗口中用作资源的东西都可以放在资源商店上。

资源商店包含免费和付费资源。如果你需要一些自己无法制作的东西，也许可以在那里找到。

可以通过以下网址在网页上访问资源商店：

```
https://assetstore.unity.com/
```

如果该链接无效，使用你最喜欢的搜索引擎快速搜索“unity asset store”也应该能找到它。

### 协程

`协程`是一个概念，可用于为方法调用提供一些与时间相关的功能，而这些功能是 `Invoke` 调用无法完全实现的。协程是一种可以通过特殊代码行进行`暂停`的方法。暂停可以在一段给定的时间内停止代码执行——可以是几秒钟，或者直到下一帧，或者直到某个条件为真。等待结束后，代码从同一行继续执行，所有局部变量保持相同状态。这对于处理更精细的过程很有用，而无需调用许多不同的方法。它还可以用于一点一点地执行繁重的任务，以防止帧率下降或游戏过程中出现长时间暂停：例如，一个具有非常多迭代的循环可以每五到十次迭代就“暂停”一次，直到下一帧，这样它就可以“在后台运行”，而不是一次性完成所有工作。

`MonoBehaviour` 类（所有脚本组件的基类）是调用协程的入口点。这是通过 `StartCoroutine` 方法完成的——但是，要使一个方法有资格作为协程被调用，它必须返回 `IEnumerator` 类型。

让我们观察一个示例，其中我们声明了一个协程，它记录一条消息，等待三秒钟，然后记录另一条消息：

```csharp
//像声明其他方法一样声明协程，但返回类型为 'IEnumerator'。
private IEnumerator MyCoroutine()
{
    Debug.Log("协程执行中。");
    //在协程内部，使用 "yield return" 暂停执行。
    yield return new WaitForSeconds(3);
    Debug.Log("协程结束。");
}
```

在这里，我们在 `return` 关键字之前看到了 `yield` 关键字。每当你想要挂起协程的执行时，必须使用“yield return”关键字。

我们实际返回的是一个`暂停指令`，具体来说是 `WaitForSeconds` 指令。它的作用正如其名：它使协程等待给定的秒数（作为参数提供），然后才继续执行，从 `yield return` 语句之后的下一行开始。

为了使其工作，你必须使用如前所述的 `StartCoroutine` 方法：

```csharp
StartCoroutine(MyCoroutine());
```

请注意，提供给 `StartCoroutine` 方法的协程必须像其他方法一样被调用，并带有一组括号。这提供了协程相对于 `Invoke` 方法的另一个优势：它们支持参数。

以下是一个协程示例，它使用参数来记录一条消息，该消息取决于在协程启动后的给定时间内，给定的 `Transform` 是否被移动：

```csharp
private IEnumerator TrackTransform(Transform trans, float waitTime)
{
    Vector3 initialPosition = trans.position;
    yield return new WaitForSeconds(waitTime);
    if (trans.position != initialPosition)
        Debug.Log("Transform 移动了！");
    else
        Debug.Log("Transform 没有移动。");
}

private void Start()
{
    //记录此脚本的 GameObject 的 Transform 是否在 3 秒内移动：
    StartCoroutine(TrackTransform(transform, 3));
}
```

我们创建一个局部变量来标记协程首次被调用时 `Transform` `trans` 的位置。然后我们暂停并等待，使用 `waitTime` 来确定等待时间。之后，根据 `Transform` 是否移动，我们记录不同的消息。

协程也可以`嵌套`——一个协程可以 `yield return` 一个 `StartCoroutine` 调用来启动另一个协程，并等待第二个协程完成后再继续：

```csharp
private IEnumerator MyCoroutine()
{
    Debug.Log("协程执行中。");
    yield return StartCoroutine(MyOtherCoroutine());
    Debug.Log("协程结束。");
}

private IEnumerator MyOtherCoroutine()
{
    Debug.Log("另一个协程执行中。");
    yield return new WaitForSeconds(2);
    Debug.Log("另一个协程结束。");
}
```

在这种情况下，如果你调用 `StartCoroutine(MyCoroutine())`，那么最终你会看到按以下顺序打印的消息：

```
Coroutine executing.
Other coroutine executing.
Other coroutine finished.
Coroutine finished.
```

这里一个重要的注意事项是，我们在启动嵌套协程时使用了 `yield return`。如果我们只是简单地调用 `StartCoroutine` 而没有使用“yield return”，那么它会独立启动第二个协程（`MyOtherCoroutine`），而不会暂停第一个协程（`MyCoroutine`）。

与 Invoke 方法相比，使用协程和嵌套协程可以让你对方法的执行拥有更强大的控制力，因此，如果你需要对复杂序列进行更精确的控制，这是一个值得考虑的好工具。

### 脚本执行顺序

在“编辑 ➤ 项目设置”窗口下，有一个名为“脚本执行顺序”的选项卡，我们在示例项目中从未使用过它。它可能在未来的某个时候对你很有用，所以了解一下它的用途是件好事。

它的名称很好地说明了其用途：它允许你指定一个一致的顺序，让你的脚本按照这个顺序接收事件调用，比如 `Update` 或 `Start`。如果你的项目中由于某些特定原因需要特定的顺序，你可以让一个脚本的事件调用始终在另一个脚本之前发生。

## C# 的进一步学习

提升你所使用的编程语言的技能是拓展视野的好方法。了解你能够用该语言做的一切，可能会引导你找到原本无法发现的解决方案。本节将概述一些我们在示例项目中未能详细讨论的功能。

### 委托

委托提供了一种声明变量的方法，该变量可以指向方法，类似于一种将方法作为对象实例来引用的方式。该变量可以像方法一样被调用，而无需确切知道哪个方法附加到它上面。

总结一下这个过程：

*   声明一个委托，为其指定名称、返回类型以及任意数量的参数。这就像一个模板或蓝图，方法必须遵循它。
*   现在你可以声明一个变量，使用委托名称作为变量类型。
*   任何与委托返回类型和参数匹配的方法都可以赋值给该变量。然后该变量可以像方法一样被调用。

让我们回顾一下每个步骤涉及的语法：

```
//像声明方法一样声明委托，但要在前面加上 'delegate' 关键字。
//我们提供了返回类型 (string)、名称 (MyDelegate) 和两个参数。
delegate string MyDelegate(string a, int b);

//现在你可以声明一个变量，其类型为委托名称。
MyDelegate delegateVariable;

//现在声明一个与委托的返回类型和参数匹配的方法。
string AddNumberToString(string a, int b)
{
    return a + b;
}

//由于该方法与委托的返回类型和参数匹配，我们可以将方法赋值给变量。
delegateVariable = AddNumberToString;

//委托变量可以像方法一样被调用。
delegateVariable("Hello World", 1);
```

当然，在这个示例场景中，你也可以直接通过方法名来调用它。一个实际的使用案例可能是一个自定义 UI 系统，其中 `Button` 类公开了一个委托变量，当按钮被点击时会调用该变量。创建按钮时，我们可以提供任何与委托匹配的方法，以便在按钮被点击时调用，这使得按钮可以轻松地复用于不同的目的。我们甚至可以在运行时动态更改委托变量所指向的方法，从而改变点击按钮时发生的行为。

### 文档注释

C# 定义了一个“文档注释”系统，可以写在类、方法、变量、属性等定义之前。这些注释使用特殊的语法来定义代码的文档，就在代码行内。代码编辑器和其他软件可以读取这些注释并以有用的方式使用它们的内容。你会广泛看到的一个用途是“summary”标签，它使用文档注释来放置定义的描述，当你在代码编辑器中鼠标悬停在该定义上时（假设代码编辑器支持），该描述就会弹出。

例如，你可以在声明的类之前写一个摘要。稍后，当你用该类名作为类型声明一个变量时，你可以将鼠标悬停在类名上，看到你写的描述。

事实上，Unity 为其大多数内置类提供了摘要描述。如果你的代码编辑器支持，你可能在将鼠标悬停在类型或方法名称上一秒钟时看到过它们。

以下代码展示了如何为我们现有的一个方法编写一个基本的“summary”：我们在上一个示例项目中为玩家声明的 `WallIsNearby` 方法。文档注释总是以三个斜杠“///”开头，而不是构成普通注释的两个斜杠“//”。它们内部包含“标签”：一个开始标签，例如“<summary>”，然后是一个同名的结束标签，但在前面加了一个斜杠，例如“</summary>”。属于该标签的文本位于这两个标签之间：

```
/// <summary>
/// 检查墙壁是否离玩家足够近，以便玩家可以借此进行墙壁跳跃。
/// 如果有墙壁则返回 true，如果没有则返回 false。
/// </summary>
private bool WallIsNearby()
{
    ...
}
```

如你所见，它总是以“///”开头，三个斜杠后面跟一个空格（因为这样看起来更美观）。我们开始“<summary>”标签，写入我们希望作为摘要的文本，然后写入结束标签“</summary>”。

文档注释还可以提供其他类型的数据，这些数据以其他方式使用。方法可以为其每个参数提供描述，这样当你编写方法调用时，在输入过程中会显示每个参数的描述。这是通过“<param>”标签完成的。方法还可以有一个“<returns>”标签，用于描述方法的返回值（假设它不返回 `void`）。

一些代码编辑器，包括 Visual Studio，当你在方法声明前输入三个正斜杠“///”时，会自动为你生成基本标签。巧妙的是，它们会读取方法声明，如果它不返回“void”，就会创建一个“<returns>”标签。它们还会为方法中声明的每个参数（如果有的话）创建“<param>”标签。

以下是一个使用我们之前为委托声明的（有点无用的）方法的“<param>”和“<returns>”标签示例：

```
/// <summary>
/// 在此处描述该方法的功能。
/// </summary>
/// <param name="a">在此处描述参数 'a'。</param>
/// <param name="b">在此处描述参数 'b'。</param>
/// <returns>在此处描述方法的返回值。</returns>
string AddNumberToString(string a, int b)
{
    return a + b;
}
```

这展示了如何在标签内声明参数：“param”标签内部有一个“name=”部分，用于指定关联参数的名称。

你可能会感兴趣的是，这种使用“标签”语法编写和格式化数据的方法被广泛用于通过文本文件表示各种不同类型的数据，它被称为 `XML`：`可扩展标记语言`。它是一种灵活且可读性强的声明文本数据的方式。

为了让我们的代码示例保持简洁，本书并未通篇采用这一惯例。不过，如果你查看其他人的 C# 代码，经常会看到这种用法。保持这种用法很有用，因为它能让你只需将鼠标悬停在方法上（假设你选择的代码编辑器支持此功能），就能即时获取该方法的描述。这可以让你更轻松地处理自己之前编写的代码，因为关于如何使用这些代码的细节可能已经淡忘了。例如，你可能会忘记一个方法返回什么，或者它声明的每个参数的作用。在输入时弹出这些信息能让事情变得更清晰。在编写供他人使用的代码时，这也很有用。

### 异常

许多编程语言都有控制结构，这些结构围绕着你正在运行的代码抛出**异常**时的反应而设计。“异常”是 C# 中对“错误”的技术性正确术语。任何导致 Unity 控制台中弹出错误的代码都是在“抛出异常”。

异常是实际的数据类型，它们都继承自一个名为 `Exception` 的基类，该类位于 `System` 命名空间中。当抛出异常时，只需一行简单的代码：使用 `throw` 关键字，然后是一个创建 `Exception` 实例的构造函数。最基本的形式是使用基类 `Exception`：

```
void DoSomething()
{
    if (a)
        throw new Exception("未能执行某些操作。");
    else
    {
        //...
    }
}
```

这个示例假设你的文件顶部有 `using System;`；否则，你必须输入“throw new System.Exception”。

然而，还存在一些更具体的类型，它们继承自 `Exception`，能更清晰地表明出了什么问题以及错误发生的原因。例如，如果你试图从一个集合（数组、`List` 等）中获取一个不存在的索引（比如索引大于数组的 `Length` 或 `List` 的 `Count`），就会抛出一个 `IndexOutOfRangeException`。

在编码时，你经常会看到的一种控制结构是 `try…catch…finally`：

```
try
{
    //在 'try' 块中运行你认为可能产生异常的代码。
}
catch (Exception e)
{
    //如果 'try' 块中发生异常，此代码将运行，并且异常会被 '捕获'，因此它不会作为消息在控制台中抛出。
    //'Exception e' 参数将指向被抛出的异常，其中可能包含有用的数据。
}
finally
{
    //无论是否发生异常，此代码都会在之后运行。
}
```

这可以用来定义当某些代码运行时抛出异常时应执行的“回退代码”。“catch”块声明的参数类型，就是将要处理的异常类型。你甚至可以声明多个“catch”块，每个块捕获不同类型的异常。如果你的“try”块导致抛出的异常类型不是任何“catch”块所期望的，该异常就会显示在控制台中，并被视为“未捕获”或“未处理”。但只要异常被你的某个“catch”块捕获，它就不会出现在控制台中。

## 高级 C#

如果你感觉自信，并想进一步探索 C# 的细节，本节将列出一些你可能感兴趣学习的额外特性和讨论点，并简要解释基本概念，以便你之后自行探索。

### 运算符重载

**运算符重载**类似于可以在类中声明的方法，用于编写当特定类型的运算符与你的类实例一起使用时执行的代码。例如，这允许你让类的两个实例可以通过“+”运算符进行操作。你也可以允许其他类型（如 `int` 或 `string`）通过“+”运算符添加到你的类中。当运算符被使用时，将运行你的代码，并根据操作数（即“运算符两侧的值”的技术术语）返回结果。

### 转换

除了重载“+”、“-”、“*”等运算符外，还有可以在类中声明的**“转换运算符”**。它们允许你编写代码，确定当你的类类型被隐式或显式转换为另一种类型时返回什么。如果你有一些彼此相似的数据结构，可以声明转换运算符，以便轻松地从一种类型转换为另一种类型。

Unity 内置类型中此类转换的一个例子是 `Vector2` 和 `Vector3`。`Vector2` 类型只是一个只有 X 和 Y 值的向量。`Vector3` 基本相同，但它还有 Z 轴。`Vector2` 可以**隐式**转换为 `Vector3`——隐式意味着我们不必告诉它去转换，如果需要，它会自动进行。`Vector3` 可以**显式**转换为 `Vector2`——显式意味着我们必须使用转换运算符告诉它去转换，因为转换时会丢失数据。

这两种情况都是通过在各自的向量类中声明一个转换运算符来实现的，该运算符指定了执行转换时要返回的内容。

### 泛型类型

泛型是一个有点令人困惑但非常强大的特性。我们在本书中已经初步探索了泛型，但为了真正理解这个概念，你可能需要进一步深入研究。学习如何声明使用泛型类型的类和方法，是获得更深入理解的好方法，这样你不仅知道如何使用泛型类型，还能在自己的类和方法中使用它们。

### 结构体

我们之前讨论过类和结构体之间的区别，但我们从未学习过如何声明结构体以及何时考虑使用它们。

总的来说，结构体比类会给你带来更多麻烦。如果你不太清楚如何使用它们，编译器很快就会向你抛出错误。它们可能有点令人头疼。话虽如此，知道何时以及如何使用它们可以让你在开发中领先几步。

## 总结

我们的最后一章为你提供了一些可以自行深入学习的方向，以及一些基本的演示。以下是简短总结：

*   `协程`是一种方法调用，它可以在执行时**暂停**，在给定的时间内停止其操作，然后在相同的状态下恢复。这意味着你可以在循环中间暂停，然后在循环的同一位置继续执行。

*   `委托`有点像一种允许变量存储方法引用的方式。委托定义充当了一个蓝图，方法必须遵循该蓝图才能被存储在这样的变量中。

*   `异常`是 C# 中表示“错误”的术语。当代码**抛出**异常时，意味着出现了问题并生成了一个错误，就像在 Unity 的控制台窗口中看到的那样。

*   像类和结构体这样的数据类型可以声明`重载`，以允许指定的`运算符`（如“+”和“-”）与该类型一起使用，或者允许`转换`为其他类型。

有了这些想法，现在该由你来决定前进的方向了——这难道不令人兴奋吗？本章简要讨论的概念是一个很好的起点。你掌握的工具有多，以及使用它们的经验有多丰富，就越容易找到解决所遇问题的巧妙方法。如果你遇到新的语法，不要害怕去查找相关信息并弄清楚它是如何工作的！

# 索引

## A
访问修饰符 `AddForce` 方法 高级 3D 运动 `ApplyVelocity()` `CharacterController` 组件 `Gravity()` `Jumping()` `localMovementDirection` `movementVelocity` `Vector3.magnitude` 速度损失() `WASD` 键 `AimAtTarget` 方法 `“&&”` 运算符 角运动 `Angular` `Z` 运动 `AnimationCurve` `AnimationCurve.Evaluate` 方法 `AnimationCurve` 成员 `API` 文档 应用程序编程接口 (`API`) `ApplyVelocity` 方法 弧形投射物 `Armor` 和伤害 `Armor` 类 数组 箭头键移动 箭头塔 `AimAtTarget` 圆柱 `Base Cylinder and Barrel` `“desiredRotation”` 变量 `FiringTower` 脚本 `GetNextTarget` `lastFireTime` 私有变量 `projectilePrefab` `Projectile` 生成点 `Quaternion.LookRotation` 设置与敌人 `Targeter` 更新方法 `Vector3.Distance` 资产 `Asset Store` 赋值运算符 异步操作 `AsyncOperation` 属性 `HideInInspector` `rotationPerSecond` 成员 `SimpleRotation` `UnityEngine`

## B
`Barricade` `Base` `BeginMoving` 方法 `bool` `BoxCollider` 建造模式 `BuildModeLogic` 方法 `cursorIsOverStage` `DeselectBuildButton` `DeselectTower` 游戏脚本变量定义方法 `Mode.BuildMode` `OnStageClicked` `Physics.Raycast` `PositionHighlighter` `PositionSellPanel` `RaycastHit` `Raycast` 方法 `Ray` 变量 引用类型 `ScreenPointToRay` 结构类型 `UpdateCurrentGold` 值类型 建造模式 `UI` 纵横比 `Build` 按钮 面板 `build` 按钮 `Canvas Scaler` 组件 设计和实现 `EventSystem` `GameObjects` 泛型面板 金币面板 `GUILayout` 方法 像素 `RectTransform` 渲染模式字段，`Canvas` 组件 屏幕分辨率 场景窗口 `TextMeshPro` 塔 `Name` 和金币成本文本 塔 出售面板 `UI Scale` 模式字段 `Unity UI` `Build Settings` 添加功能 检查点 生命传送 `“Add modules”` 菜单 `biuild` 项目 `Build Support` 模块 `CharacterController` 组件 `“GameObject.SetActive”` 方法 调用方法菜单 `Player Settings` `“Random.Range”` `“Time.time”` `“Transform.Translate”` `Unity Hub` 程序 `Unity` 的文档 `Build Settings` 窗口，场景 `Build Support` 模块

## C
调用方法 `Camera` 运动 `apply movement` 箭头键移动 鼠标拖拽 设置 `“targetPosition”` 向量 缩放 `Camera Targets` `“Camera.ViewportPointToRay”` 方法 `canAttackFlying` `CancelInvoke` 炮塔 `Tower` `FiringTower` 脚本 `GameObject` `Game.OnBuildButtonClicked` `Projectile` 生成点 `Char` `CharacterController` 圆柱形组件 `float` `GameObject` 成员 `model holder` `modelTrans` `Movement` 方法 对象 `player` `quaternion` `Quaternion.LookRotation` 引用 `Rigidbody` 旋转 搜索 `slerp` 方法 平滑效果 弹簧效果 `transform` 组件 类 `ClearTarget` 方法 代码块 代码编辑器 `Collapse` 碰撞体 碰撞检测 复选框 碰撞体 危险 `Layer` 碰撞矩阵 层级 项目设置窗口 目的 `Rigidbody` 碰撞检测矩阵 碰撞矩阵 颜色 `alpha` 组件 创造力 十六进制值 `HSV` 模型 弹出窗口 `RGB` 模型 注释 编译 复杂路径 `AddRange` 建造逻辑机制 路径规划 `Conditions` `“else”` 块 `“else if”` 块 枚举 `“if”` 块 运算符重载 `Configurable Joint` 连接关节 `Anchor` 链 `Link` 组件 控制台 持续 `Constructor` 调用 `canBeSold` 链接 `Start` 方法 转换运算符 `Coroutine` `currentGoldText` `cursorIsOverStage`

## D
`Dashing` 方法 `CharacterController` 方向 `.forward` 属性 `IsDashing` `Movement` 方法 `movement velocity` `.normalized` 成员 `Update` 方法 变体 `Vector3` 向量，归一化 `Dashing` 变量 `dash` `dashBeginTime` `dashDirection` `Mathf.Infinity` 属性设置 `Data` 类型 死亡方法 `Debug` `Debug.DrawLine` 方法 `Debugger` 调试 断点添加 `Attach to Unity` 继续按钮 调试测试 空间 `locals` 窗口 红点 `SomeMethod` `Start` 方法 `Step Over` `“this”` 脚本变量 `debugger` `Debug.Log` `Debug` 对象 声明方法 `Delegate` `DeselectBuildButton` `DeselectTower` 设计关卡 添加墙壁 `Directional Light` 目标 `Level View Camera` 照明 `widnow` 混合组件 刀片 旋转刀片 新场景 平面 `player prefabs` 变体 `Dictionary` `BuildTower` 方法 `ContainsKey` 方法 索引 键类型 `Mathf.CeilToInt` `Mathf.FloorToInt` `OnStageClicked` 方法 `sellRefundText` `Tower.transform.position` 值类型 文档注释 不要重复自己 `Dot product`

## E
编辑环境 编辑 `prefabs` `EditorGUI` `“else”` 块 `“else if”` 块 `“else”` 语句 敌人 `base` 类 创建 `Enemy` 脚本 飞行 地面 隐藏 继承 类型 层级 `protected` 关键字变量 `alive` 健康 `maxHealth` `projectileSeekPoint` `trans` 虚拟关键字 `Enemy` 逻辑 `buildButtonPanel` `FlyingEnemy` `gameLostPanel` 游戏脚本 `Play` 按钮 `Enemy` 的 `Start` 方法 `EnemyWithLowestDistance` 枚举 相等运算符 设备 `Explode` 方法 表达式 扩展现实 (`XR`) 可扩展标记语言 `External Script Editor`

## F
字段 文件类型扩展 `FiringTower` `firstPersonLocalPosition` `FirstPerson` 方法 `FixedUpdate` 方法 `“Flipping”` 效果 `float` 飞行敌人 `Force Field` `Force Field` `GameObject` `ForceField` 脚本 `ForceMode` 设置 `GameObject` 变量 `Framerate` `Framerate` 独立性 帧/秒 (`FPS`) 暂停时间 功能 函数

## G
游戏生成点变量 游戏失败面板 `“GameObject.Find”` 方法 `GameObjects` 激活轴复选框 勾选标记 子组件 立方体 去激活 空地 `GameObject.SetActive` 枪支 层级 `Mesh Filter` `Mesh Renderer` 移动和旋转 名称 父子关系 父母/子女 位置 缩放 `scale` `transform` 工具 场景窗口 脚本 单个单元 最顶层组件 `transform` `transform` 组件 `transform` 工具 `See alsoTransform` 工具 单位测量 `unparent` 变量 游戏玩法概述 游戏脚本 游戏变量 `Generics` `GetComponent` 方法 `Gizmo` 目标 `GameObject` `Goal` 脚本 层级 `LoadScene` 方法 `OnTriggerEnter` 方法 `using` 语句 金币 `goldLastFrame` `GoToBuildMode` `GoToNextState` 方法 重力与跳跃 `Gravity` 方法 大于和小于运算符 `GroundEnemy` `GroundEnemy` 运动 `GUILayout.BeginArea` `GUILayout.EndArea` `GUILayout.Height`

## H
`Hazards` `Hazard` 脚本 碰撞体创建 泛型类型参数 `GetComponent<Player>` `GetComponent` 方法 `OnTriggerEnter` `other.gameObject.layer` `other` 参数 `Player.Die` 方法 玩家变量 `Sphere` 健康 条件栏 `HideInInspector` `Hierarchy` 高亮器 `Transform` `Hotkeys` `Cursor.lockState` `Cursor.visible` `localEulerAngles` 鼠标光标显示热键 `rotationSpeed` `SetMouseShowing` `xLookingDown` `HotPlate`

## I, J
`“if”` 块 `“if”` 语句 即时模式 `GUI (IMGUI)` 索引 `In-game` 暂停菜单 继承 抽象方法 抽象虚拟 `armor` 基类持有 基类存储 转换概念 消耗数据类型 `double` 设备 `MyScript` 类 `Projectile` `RPG` 物品 子类型和转换 显式转换 隐式转换 玩家的库存类型转换变量 武器类型转换变量 虚拟方法 武器 `Input.GetAxis` `Input.GetKey` `Input.GetKeyDown` 函数 `“Input.GetMouseButton”` 方法 `“Input.mouseScrollDelta”` 属性 实例变量 实例方法 `int` 整数值数据类型 `InvokeRepeating`

## K
`KeyCode` 动态运动

## L
`lastMousePosition` 层级碰撞矩阵 `LayerMask` 层级字段 泄漏点 `Level Selection` 脚本 `AsyncOperation` `currentLoadOperation` `GameObject.Find` `GUI` 和 `GUILayout` `GUILayout` `GUILayout.Button` `GUILayout.Label` `.isDone` `OnGUI` 方法 `PlayCurrentLevel` `.sceneCountInBuildSettings` `Start` 方法 `UnityEngine.SceneManagement` 更新方法 `LevelSelectUI` 脚本 本地位置 本地变量 `LogInfo` 方法 `LogMyMessage` 方法 长期支持 (`LTS`)

## M
机器可读格式 制作和放置 `prefabs` 材料 `Albedo` 应用艺术资源颜色 `Player Base` `“Mathf.Clamp”` 静态方法 `“Mathf.Max”` 方法 数学相关方法 `maxDistance` `maxDurability` `maxGravity` `maxHealth` 成员 `Mesh` 方法 `C#` 中的方法 `Microsoft` 文档 `Microsoft Visual Studio Community` 中间值 `Modulus` 运算符 `MonoBehaviour` 鼠标瞄准相机 `GameObjects` 玩家设置 `Script Setup` `GameObject` `Hotkeys` 注意 `SetMouseShowing` 第三人称相机 `UpdateTargetRotation` 变量 目标位置第三人称相机 `MouseDragMovement` `mouseDragSensitivity` 运动平滑 `Movement` 速度 `localMovementDirection` 大小 `movespeed` 反向动量乘数 `WASD` 键 `MyScript` 文件

## N
`NavMesh.CalculatePath` `Nav Mesh` 数据资产 `NavMeshObstacle` 组件 `NavMeshPath` `NavMeshPathStatus` `NavMeshSurface` 组件 嵌套 `prefabs` `“New Rect”` 数量值类型 `double` `sbyte` 后缀 无符号

## O
面向对象编程 (`OOP`) 对象 类 成员 `MonoBehaviour` `MyScript` 变量 `OnBuildButtonClicked` 方法 每帧一次 `OnClick` 事件 箭头塔 `build` 按钮 `BuildModeLogic` 方法 `BuildTower` 方法 核心功能，建造模式 `currentGoldText` 图像颜色 图像组件 `OnBuildButtonClicked` `Remove` 方法 `“selectedTower”` 变量 `SetSelectedBuildButton` 方法 `towerPrefabToBuild` `UpdateCurrentGold` `UpdateEnemyPath` `WorldToScreenPoint` `OnColliderTouched` 方法 `OnGUI` 方法 `OnStageClicked` 方法 `OnTriggerEnter` 事件 `Operator overloads` 运算符 条件运算符 `“&&”` 运算符 相等运算符 大于和小于 `“or”` 运算符 返回 `bool` 值 `“Or”` 运算符 `OverlapBox` 重载 `Overrides` 重写值 组件 `Cube` 中间描述 禁用 下拉列表 默认预制件资产 `Skyscraper` `transform` 组件 解包

## P
参数 父系 `Pathfinding` 巡逻者 `Patrol` 点数组 `transforms` 子类 `Cube` 检测数组 类类型 `GetComponentsInChildren` 方法 `GetComponentsInChildren<T>` `GetComponentsInChildren<Transform>` `GetUnsortedPatrolPoints` 列表 `List<Transform>` 循环 `Patroller` 脚本 `Start` 方法 语法糖 `var` 关键字 `for` 循环 `GameObjects` 移动数组 常量变量 `currentPointIndex` 刚好在你 `Start` 方法之上 `LookRotation` `MoveTowards` 方法 `Overrides` 下拉 `Patrollers` `Patroller` 脚本 位置 预制件 私有变量 `Quaternion.LookRotation` 引用 旋转 `SetCurrentPatrolPoint` 方法 变量声明 `Vector3` 实例 `Vector3.MoveTowards` 方法 `void Update()` 方法 命名 `Patrollers` 位置 预制件 引用 设置 排序数组 角色隐藏标志 `HideFlags` `int.Parse` 项目，抓取 `List<T>.Count` 本地变量 循环 `points.Count` `SetCurrentPatrolPoint` 方法 `SetParent` 方法 `Start` 方法 字符串 `Substring` 方法 `var` 关键字 `Vector3s` 暂停菜单 `PC` 游戏 `PerformPathfinding` 方法 `Physics.OverlapBox` 方法 `Physics.OverlapSphere` 方法 `Physics` 沙盒相机 引擎 力场 `GameObject` 跳跃垫 平台 项目窗口 `Rigidbody` 摇摆 传送 `Wall` 跳跃 拐点 像素 平台检测 `GameObjects` `Rigidbody` `Sphere Collider` 平台运动 `nextState` 站立时间变量和属性 `Vector3.MoveTowards` 平台脚本组件 `Play` 按钮 锁定面板 `PlayerCamera` 脚本 `Player` 预制件 `Player` 脚本类 `Player` 设置 `Player` 设置 玩家的移动相机 `CharacterController` `SeeCharacterController` 代码编辑器 `GameObjects` 键名 `Player` 脚本属性 脚本 平滑变量声明 `//Movement` 注释 `movementVelocity` 属性引用 脚本工具提示 `trans` 变量 速度 向后移动 代码编辑器 `else` 块 向前移动键 数学方法 最小值 `Min` 方法 `Movement` 方法 `movementVelocity` 反向动量 右/左 减去 `Time.deltaTime` 预期行为 `Update` 方法 变量声明 `VelocityGainPerSecond` 速度`.z` `Play` 模式逻辑 泄漏点 锁定面板 锁定 `Play` 按钮 路径规划 访问 `Package Manager` 窗口 代理 `AI` 导航包和安装区域 掩码和关联 `AI` `GroundEnemy` 脚本 导航功能 `NavMesh.CalculatePath` 方法 `Nav Mesh` 数据资产 `NavMeshObstacle` 组件 `PerformPathfinding` 方法 设置 `“.status”` 成员 `UpdateEnemyPath` 方法 生成点 `PlayModeLogic` `PositionHighlighter` `PositionSellPanel` 预制件资产 编辑 敌人类型实例 制作和放置 嵌套选项 重写值 根设置 `“Soldier”` 变体 `“Prefab Source”` 私有 `void Movement()` 方法 编程语言 `Projectiles` 抽象方法 `ArcingProjectile` 继承相关关键字 层级 `OnSetup` 方法 `Projectile` 类 `projectileSeekPoint` `SeekingProjectile` 设置 `Arrow` 预制件 `Setup` 方法 `Projectile` 脚本创建 `Destroy` 方法 向前移动 检查器视图 预制件 `Space.World` 生成点 测试和位置提示属性 `Translate` 方法 `Vector3.Distance` 方法 `projectileSeekPoint` `Project Settings` 项目设置 提示块 `public void Die()` 方法 `PullingAndPushing` 方法

## Q
`Quaternion.Slerp` 方法

## R
`Random.Range` 方法 范围 高亮器 `RaycastHit` `Raycasting` `Raycast` 方法 `Rect` `Rect` 数据类型 `RectTransform` 重生方法 返回值的方法 `reverseMomentumMultiplier` `Rigidbody` 角色扮演游戏 (`RPG`) 旋转 `PerSecond` `Rusty Axe`

## S
场景流程 `SceneManager.LoadSceneAsync` `SceneManager.LoadScene` 方法 `SceneManager` 对象 场景窗口 `ScreenPointToRay` 方法 `Script` 执行顺序 脚本类 启用/禁用 `FlyingEnemy` `GameObject` 命名空间 `SimpleRotation` `System.Collections` `System.Collections.Generic` `targetPosition` `UnityEngine` `usings` 带有构造函数 `Script Setup` `CursorColor` 固定 `Timestep` 目标 `IsOutsideRange` `Telekinesis` 脚本特定方法 季节 `SeekingProjectile` `selectedBuildButtonColor` `selectedBuildButtonImage` `selectedTower` `SellTower` 方法 `Semicolons` 射击脚本 `barrel` 点创建 `Instantiate` 方法 引用 `Shooter` `GameObject` 和射击障碍物 生成点变量 `Skyscraper` `GameObject` `Slerp` 方法 `Sneak peek` `SpawnEnemy` 方法 生成点 `SphereCollider` `spikeHolder` `Spike` 陷阱 添加碰撞 `Box` 碰撞体组件 `“const”` 浮点数 创建脚本设计 `GameObject` 击打框 `“lastSwitchTime”` `“Mathf.Lerp”` 方法 举起/降低 重复过程 状态 `Update` 方法 `stageLayerMask` `StartCoroutine` 方法 `StartLevel` 方法 `Start` 方法 语句 静态成员 静态方法 静态变量 字符串 强 *vs.* 弱类型 编程语言 `Structs` 摇摆设置 `Anchor` 值 复合碰撞体 `GameObject` `Rigidbody` 球 `Synchronous` 操作 `Syntax`

## T
`TakeDamage` `TargetDetection` 方法 `Targeters` 箭头塔 `BoxCollider` 炮塔 `Tower` `Collider` 类型 `Debug.LogWarning` `enemyWithLowestDistance` `GameObject` `GetComponent` 方法 列表 `lowestDistance` `OnTriggerEnter` 事件 `OnTriggerExit` 方法 `RemoveAt` 方法 `Remove` 方法 脚本 `SetRange` 方法 `SphereColliders` 在塔中 触发碰撞 `TargetForwardDirection` `TargetPosition` `TargetRotation` 技术概述 死亡/重生 关卡 选择 障碍物 玩家控制 `Telekinesis` 脚本 `TextMeshPro` `TextMeshProUGUI` 第三人称相机 移动 `thirdPersonDistance` `3D` 模型 `3D` 物理系统 `3D UI` `Time.deltaTime` `Time.timeScale` `timeToMaxGravity` `timeToMaxSpeed` `TMPro` 塔 箭头塔 `See alsoArrow tower` `Barricade` 炮塔 成本 创建 `Tower` 脚本 发射投射物 金币成本 `Hot Plate` `MonoBehaviour` `SetRange` 方法 `Start` 方法 `TargetingTower` 塔防御 建造模式 相机运动 敌人 生成 飞行敌人 继承 泄漏点 迷宫路径规划 播放场地 播放模式 射线投射 生成点 塔类型 箭头塔 防御塔 炮塔 `Hot Plate` `Unity Hub` `towerPrefabToBuild` 塔 出售面板 塔类型 `AnimationCurve` 炮塔 `Tower` `FractionOfDistanceTraveled` `OnSetup` 方法 `projectile` `xzDistanceToTravel` `Transform.childCount` `TransformDirection` `TransformPoint` 方法 `Transform` 工具 按钮 `GameObjects` 手工具 位置工具 矩形工具 旋转工具 缩放工具 场景窗口 `Y` 工具 `Transform.Translate` 方法 变量类型检查 `“as”` 运算符 `GetType` `“is”` 运算符

## U
`UI` 解决方案 `IMGUI` `uGUI` `UI Toolkit` `Unity` 组件 优势 `Camera` `Directional Light` 文档字段名称 字段值 功能 `GameObjects` 危险 检查器 `Light` 组件 项目脚本 创建项目文档 `GameObjects` 层级窗口 检查器窗口 安装 安装账户 `Installs` 标签 许可 `Unity Hub` `LTS` 模块 平台 项目 `Project` 窗口 场景窗口 版本 `Windows` `Unity` 编辑器 `UnityEngine.UI` `Unity` 事件方法 `Unity` 游戏项目 `Unity Hub` `Unity` 方法 `Unity` 的文档 `Unity UI (uGUI)` `UpdateCurrentGold` `UpdateEnemyPath` 方法 `Update` 方法 `UpdateTargetRotation` 方法 用户界面 (`UI`) 建造模式 `SeeBuild mode UI`

## V
变量 构造函数声明在我们的 `Start` 方法中 实例 本地 `void Start()` 方法 `VelocityChange` 模式 `VelocityLoss` 方法 垂直条 虚拟方法 消耗:Item `Food:Consumable` `“void Start()”` 方法

## W
墙壁颜色 锥体 边缘/角 `Iso` 模式 新关卡方向 `gizmo` 预制件 矩形工具 塑造关卡 工具手柄 旋转 `Y` 缩放 `wallDetectionLayerMask` `WallIsNearby` 方法 `Wall` 跳跃 半径 `extents` 最后 `WallJumpTime` 变量 `wallDetectionLayerMask` `wallDetectionRange` `wallJumpAir` `wallJumpCooldown` `wallJumpPower` `WASD` 运动 世界位置 `wallJumpPower` `Wanderer` `Wanderer` 脚本 枚举 `GameObject` 处理状态 `HideInInspector` 属性 空闲 移动 障碍物 `postRotationWaitTime` 私有变量 `Random.Range` 反应 状态 分数 `MoveTowards` `Random.Range` 旋转 `Slerp` 方法 `Update` 方法 `Vector3.MoveTowards` 区域变量 `retargeting` `retarget` 间隔 旋转 旋转时间 `Update` 方法 变量声明 `WanderRegion` `Wanderer` 设置 `WanderRegion` 代码 `cube` `GetComponentsInChildren` 方法 `GetRandomPointWithin` 方法 `.localScale` `Random.Range` 引用 `.region` 变量 旋转 设置 大小 `void Awake()` `X/Z` 轴 武器 武器实例 武器引用 `“while”` 语句 世界位置 世界比例 世界 *vs.* 本地坐标 `X` `xRotation` `Y` `yRotation` `yVelocity` `Z` 缩放方法