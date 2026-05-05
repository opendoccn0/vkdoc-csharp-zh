# 面向对象编程基础

至此，你应该能够熟练编写基本的 C# 代码，但你的编码风格可能会直接解决问题，而不考虑可重用性或其他更高级的概念。

本章重点介绍重用基础功能，即两个类共享方法和属性以解决常见问题的情况。为了演示可重用性的概念，我们将创建一个简单的货币兑换应用程序。该应用程序将使用一些基本的面向对象编程技术，这些技术在 C# 等现代编程语言中很常见。

在本章中，你将了解以下主题：

- **面向对象编程**：面向对象编程，通常缩写为 *OOP*，指的是一种使用实例化类型构建应用程序的方式。首先，你定义类型及其行为。然后，当实例化时，该类型具有状态。在开发时，你不知道对象的状态，因此只能猜测。
- **数据成员作用域**：类型拥有方法，方法可以被其他类型调用。但是，你是否希望让所有类型都能调用某个类型的所有方法？当你在派对上时，你是否希望允许每个人把手伸进你的口袋？当然不。你想控制对口袋的访问，就像你想控制对类型方法的访问一样。
- **属性**：有方法，也有属性。方法旨在对类型执行操作。属性是类型的外部状态表示。
- **基类**：术语 *基类* 表示通用功能。我们使用 *基* 这个词，因为在面向对象编程中，层次结构是从基类向上定义的。我们使用 *类* 这个词，因为类是包含功能的基本类型。

我们需要从一些关于货币兑换如何运作的背景知识开始，因为这些信息对于我们在本章中将要开发的货币转换器应用程序至关重要。所以，如果你愿意踏上这段旅程，你将学习货币兑换以及面向对象编程的概念。

## 理解货币点差

正如我所说，本章的示例应用程序涉及兑换来自不同国家的不同货币。你知道吗，当你用一种货币兑换另一种货币时，你永远不需要支付手续费？这可能会让你好奇人们是如何通过兑换货币赚钱的。外汇市场交易者通过处理 *点差* 来赚钱。点差很棘手，因为随着汇率上下波动，点差也会随之波动。

考虑以下点差示例：

```
EUR.USD
1.3141
1.3142
```

术语 `EUR.USD` 意味着你将一欧元兑换成一定数量的美元。第一个数字是买入价，表示交易者愿意为每欧元支付 1.3141 美元。第二个数字表示交易者想要每欧元兑换 1.3142 美元。本质上，买方和卖方相差 0.0001 美元。汇率点差是正常的，并且会持续波动，因为一些交易者可能愿意以较低的汇率卖出，而另一些交易者可能愿意以较高的汇率买入。

假设有一天，你去奥地利的一家酒店滑雪度假。你的钱包里有 1000 美元，但奥地利属于欧盟。要在欧盟区域内购买任何东西，你需要欧元。你很聪明，决定上网查看当前的汇率点差。结果正是你刚才看到的那个。

因为你需要将美元兑换成欧元，所以你需要按照 `USD.EUR` 的方向进行。方法是 1 除以公布的汇率点差值。此计算得出以下汇率：

```
USD.EUR
0.7610
0.7609
```

为了验证你的计算，你走到酒店前台，询问美元兑欧元的当前汇率。礼宾部给出了以下汇率：

```
USD.EUR
0.75120
EUR.USD
```



## 1.29340

自己计算后，你会发现这个汇率似乎不太对。酒店用 751.20 欧元兑换你的 1000 美元，但外汇市场明确显示交易商愿意给你 761.00 欧元。酒店似乎多赚了你 10 欧元。

其实酒店并非在坑你，而是在对冲风险。即期汇率在一天内会上下波动，而酒店的主营业务并非货币兑换，而是为你提供食宿。酒店经理需要确保，当他们去银行把你的美元兑换成欧元时，不会在这个过程中亏钱。他们通过给你更少的钱来保证这一点。

现在你对货币兑换的运作方式有了概念，让我们看看示例应用程序将如何实现。

## 组织货币兑换应用程序

我们将创建的应用程序接收货币单位，并将其转换为其他多种货币单位。很简单，对吧？实际上，为了实用，该应用程序需要实现以下所有功能：

- 接收并存储货币汇率。
- 存储货币单位标识符。
- 将一种货币转换为另一种货币，并能反向转换回原始货币。
- 区分活跃货币交易商和酒店货币交易商。
- 为酒店货币交易商实现点差。

与前几章的示例一样，货币应用程序的项目结构将由两个项目组成：一个名为 `TestCurrencyTrader` 的控制台测试应用程序，以及一个名为 `CurrencyTrader` 的库组件，其中包含酒店交易商和活跃交易商的功能。

## 为货币兑换应用程序编写测试

我们希望逐步构建应用程序，因此我们将编写一些测试，编写一些代码，测试代码，然后继续。当然，整体的大目标是能够实现从一种货币到另一种货币的转换。

### 从结构代码入手

应用程序的核心是汇率、货币单位以及将汇率与货币单位结合的计算。因此，合乎逻辑的第一步是编写结合这些元素的测试代码：

```
CurrencyTrader cls = new CurrencyTrader();
cls.ExchangeRate = 1.31;
double haveUSD = 100.0;
double getEUR = cls.Convert(haveUSD);
Console.WriteLine("Converted " + haveUSD + " USD to " + getEUR);
```

这段代码负责确保正确的数据被赋值给结构。为了更清晰地说明，以下是相同的代码，但使用了随机变量名代替货币变量的标识符：

```
CurrencyTrader cls = new CurrencyTrader();
cls.ExchangeRate = dddddedfasffsdf;
double ukfkisd = 100.0;
double didkfdbnfd = cls.Convert(ukfkisd);
Console.WriteLine("Converted " + ukfkisd + " USD to " + didkfdbnfd);
```

这段代码是*结构性的*，而非*架构性的*。结构性代码需要一位聪明的程序员——一位知道各个独立项含义的程序员。而架构性代码则更防呆，所需知识更少，因为许多部分都被封装了。使用架构性代码，程序员只需要理解如何使用这些类。换句话说，结构性代码是知道如何在纸上或脑中计算两个数字。架构性代码是知道如何在计算器上输入两个数字然后按下加号。你可能会争辩说，由于不知道如何相加而依赖计算器，计算器使用者根本不知道计算器是否正常工作。这个观点很有道理，这也正是测试重要的原因。

### 理解基类

第一个测试代码是结构性的，这并没有错。结构性代码构成了所谓*基类*的基础。基类提供某些功能，这些功能将被其他类重用。

在这种情况下，转换货币单位是我们既需要用于活跃交易商，也需要用于酒店交易商的功能。你定义基类是为了在相同操作中获得一致的行为。如果没有基类，你就需要复制粘贴功能来重用。

基类有一些非常重要的特性：

- 只有理解基类代码意图的开发人员才应使用基类代码。为了控制访问，我们将使用作用域。
- 基类描述属性和方法。为了使用基类，需要将这些描述组合起来执行计算。例如，要执行货币转换，你需要定义汇率和货币单位，然后执行转换方法。这种手动、逐步的方法为开发人员提供了灵活性。
- 基类需要广泛的测试，因为其功能将在整个代码中使用。如果基类有错误，很可能你的大部分代码都会有错误。

> **注意** 基类属于一个称为*设计模式*的通用概念。设计模式允许开发人员通过使用通用的代码结构和术语进行交流。例如，一种设计模式可能使用*工厂*、*状态*和*访问者*等术语来指代开发人员无需解释就能理解的特定编码概念。你可以在 Data & Object Factory 网站 (http://www.dofactory.com/Patterns/Patterns.aspx) 上了解更多关于设计模式的信息。该网站还提供了一些优秀的编码示例，展示了开发人员使用的基本模式。

在我们的货币转换示例中，`CurrencyTrader` 类需要被转换（无意双关）成一个只能由有经验的开发人员使用的基类。你需要防止源代码在错误的上下文中被使用。

阻止在错误上下文中使用的一种方法是将 `CurrencyTrader` 类声明为 `abstract`。`abstract` 关键字表示所涉及的类不能被实例化。你可以引用该类，但不能实例化它。考虑以下将 `CurrencyTrader` 声明为 `abstract` 的代码：

```
abstract class CurrencyTrader { }
```

使用 `abstract` 意味着需要有人通过一种称为*继承*的机制来创建一个可以被实例化的类。从开发人员的角度来看，`abstract` 背后的思想是嵌入（或继承）其他类使用的可重用逻辑。

### 理解继承

继承类似于家谱树，从顶层的父节点开始，然后是较低层级的后代（子节点）。与家谱树一样，继承可以有多个层级。然而，继承并不完全等同于家谱，因为家谱需要一对人类来创建树。为了解释继承以及一些其他面向对象编程基础知识，我们偶尔需要偏离货币转换示例。我保证我们会回到主应用程序并将所有内容整合起来。

一个类通过继承从基类获得功能，并成为该基类的子类。继承，特别是 .NET 中的继承，具有树形结构，其中只有一个单一的根父节点。当你使用继承时，你可以获得功能，但也可以*重写*功能，如图 6-1 所示。


**图 6-1.** *一个简单的两层继承示例，以宝马 530i 和 530xi 为例*

图 6-1 中的图片看起来像是同一辆车，但实际上它们是两种不同的车型，在动力系统上存在重大差异。从继承的角度来看，宝马 530i 可以被视为宝马 530xi 的父类。

![Image 38](img/index-151_1.png)

![Image 39](img/index-151_2.png)

![Image 40](img/index-151_3.png)

**136**

第 6 章 ■ 面向对象编程基础

> **注意** 哪个是父类、哪个是子类的顺序是我的逻辑；有些人可能不同意。这种分歧是健康的，也是面向对象设计过程的一部分。

你首先设计的模型可能是后轮驱动模型，因为它设计更简单、成本更低、也更受欢迎。因此，你可能会将全轮驱动视为一个特性。全轮驱动模型并非一款全新的汽车。530i 和 530xi 共享相同的轮胎、电机、方向盘、车身装饰等。

想象一下，你在加拿大一个下雪的夜晚驾驶你的宝马。无论你驾驶的是 530i 还是 530xi，你都会使用相同的方向盘、转向灯、油门踏板、刹车等。但是 530i 和 530xi 的行为会有所不同——后轮驱动汽车可能比全轮驱动汽车更容易打滑。动力系统覆盖了行为，这意味着该层次结构的使用者看到的是相同的接口（例如，方法和属性），但获得了不同的行为。

继承的另一种使用方式是增强功能，而不是替换功能，如图 6-2 所示。这被称为*重载*。

**图 6-2.** *一个更广泛的继承树，说明了如何增强功能*

在图 6-2 中，所有汽车都是相关的（在 530 系列内）。新车型是宝马 530xi 运动旅行车，从继承的角度来看，它基于宝马 530xi 的功能。但这里有个转折点：530xi 运动旅行车的功能需要你进行一些调整。例如，即使你按下一个按钮来打开后备箱，运动旅行车的后备箱也与 530xi 和 530i 的后备箱略有不同，因此为驾驶员提供了略有不同的用户界面和行为。

第 6 章 ■ 面向对象编程基础

**137**

当你使用继承来重载功能时，你添加的功能是以相同的方式被调用的，但其使用方式和行为却不同。通过这种继承形式，你不仅改变了行为，还改变了用户交互。

在我们的货币兑换示例中，我们将使用继承来扩展功能。

## 使用 C# 属性

到目前为止，测试代码会调用一个数据成员引用，如下行所示：`cls.ExchangeRate = 123.45;`

该数据成员将按如下方式实现：

```csharp
public abstract class CurrencyTrader {
    public double ExchangeRate;
}
```

在之前的章节中，使用公共作用域暴露数据成员是可行的，但我们在这里并不想这样做，因为这会暴露对象的内部状态。在面向对象编程中，暴露内部状态是一个坏主意（稍后我会更详细地解释）。

我们不会公开暴露数据成员，而是将测试代码改为使用属性。

属性也会暴露对象的内部状态，但它们提供了一层抽象。正如你将学到的，某些属性会同时暴露内部和外部状态。`ExchangeRate` 属性就是这种情况，我们将用它来访问和修改汇率。如果我们不使用 `ExchangeRate` 属性，就需要创建一个设置汇率的方法和一个获取汇率的方法。这些方法的行为类似于属性，但使用起来不如属性方便。

### 重写测试代码以使用属性

C# 属性的有趣之处在于，它们看起来和行为都像数据成员。使用 C# 属性，测试代码无需重写，因为测试代码仍然假定直接访问变量。考虑重写后的 `CurrencyTrader`，它将 `ExchangeRate` 暴露为一个 C# 属性，如图 6-3 所示。

为了完全迷惑测试，属性的名称必须与先前声明的数据成员名称相同。为了防止任何标识符冲突，我们将数据成员 `ExchangeRate` 重命名为 `_exchangeRate`，并将其作用域从 `public` 更改为 `private`。

属性看起来像一个没有参数的方法，但属性确实有一个返回值。此外，每个属性必须至少有一个 `get` 代码块或 `set` 代码块（也可以两者都有），它们被称为 *getter* 和 *setter*。如果一个属性只有 `get` 代码块，你就创建了一个只读属性。如果一个属性只有 `set` 代码块，你就创建了一个“设置后即忘”的属性。在属性的上下文中，你只能使用 `get` 或 `set` 关键字。你不能添加任何其他代码。

**138**

第 6 章 ■ 面向对象编程基础

**图 6-3.** *将 ExchangeRate 暴露为 C# 属性*

以下代码将执行 `get` 代码块中定义的代码，并将状态从类中检索到变量中：

```csharp
value = cls.ExchangeRate;
```

而以下代码将执行 `set` 代码块中的代码，并将状态从变量赋值给类：

```csharp
cls.Exchange = value;
```

每个代码块都有特殊的功能。`get` 代码块必须始终将数据返回给调用者，因此需要使用 `return` 关键字。`set` 代码块不要求执行任何操作。但是，如果你想知道传递给属性的数据是什么，可以使用 `value` 变量，该变量不在你的代码中声明，而是隐含的。可以将其视为 C# 编程语言为你提供的魔法变量 `value` 的情况。

### 理解属性存在的问题

属性暴露了对象的内部状态。查看之前的源代码，你会发现数据成员 `_exchangeRate` 与属性 `ExchangeRate` 存在一对一的关系。如果调用者赋值给属性 `ExchangeRate`，那么私有数据成员 `_exchangeRate` 会立即被赋值。这暴露了内部状态，即使这种暴露是间接的。这种情况说明了为什么许多程序员认为属性会助长不良的编程实践。

第 6 章 ■ 面向对象编程基础

**139**

举个例子，假设你想将烤箱预热到一定温度来烘烤东西。预热烤箱最简单的方法是监控温度并创建一个 `Temperature` 属性，如下所示：

```csharp
class Oven {
    private int _temperature;

    public int Temperature {
        get {
            return _temperature;
        }
        set {
            _temperature = value;
        }
    }
}
```

类 `Oven` 将其温度暴露为一个属性，该属性是对变量 `_temperature` 的直接引用。`Oven` 的调用者会定期询问烤箱的温度，并决定烤箱何时预热完毕。

那么，当前实现下的 `Oven` 实际上是一个结构良好的类吗？`Oven` 的调用者承担了相当大的责任，它必须定期查询温度并判断烤箱是否预热完毕。更好的实现是定义一个能够自我管理的类。这样，调用者只需要问：“你准备好了吗？” 代码如下所示：

```csharp
class Oven {
    private int _temperature;

    public void SetTemperature(int temperature) {
        _temperature = temperature;
    }

    public bool AreYouPreHeated() {
        // 检查烤箱温度是否与预设温度匹配
        return false;
    }
}
```


在修改后的`Oven`实现中，数据成员`_temperature`并未对外暴露。在这种情况下，数据成员`_temperature`的作用是作为烤箱应加热到的上限。该上限通过`SetTemperature()`方法进行赋值。要检查烤箱的温度，你不需要获取烤箱的温度，而是调用`AreYouPreHeated()`方法。调用者会收到一个`true`或`false`值，以指示烤箱是否准备就绪。

`Oven`的调用者仅负责设置上限温度并询问烤箱是否已预热。然而，你仍然需要属性，因为当前形式的`Oven`代表了一个易于使用的类，可以在架构的业务逻辑层进行集成。

开发者的挑战在于弥合原始结构类与架构业务逻辑层类暴露之间的差距。当酒店货币交易者和活跃货币交易者被实现时，这一挑战将得到解决。（请记住，我确实承诺过我们会回到主应用程序。）

即使有这些论点以及基类与架构业务逻辑层类之间的区别，有些人仍然反对属性。原因与访问控制有关。

假设你在杂货店，在收银台前等待。收银员清点商品并要求你支付总金额。你会打开钱包或手包让收银员拿信用卡或现金吗？同理，为什么你不能直接把现金放进收银机？这些问题的答案关乎信任。尽管你我和收银员可能都值得信赖，但双方都更愿意保持控制。

让我们回到我在第 4 章中提到的一个例子：允许他人访问你的钱包。之前定义的`Temperature`属性类似于允许他人查看你的钱包。你通常不会允许这样做，但如果那个人是你的配偶或妈妈呢？你还会不允许吗？答案截然不同，因为你很可能信任你的妈妈或配偶。同样，状态及其暴露往往是一个信任和使用正确作用域的问题。

**注意** 在关于属性和面向对象设计的讨论中，我的目标是解释两者各有其适用的场合和时间，你不应对某一种方法产生偏见。当你设计一个不暴露其状态的类型时，你是在设计一个满足抽象意图的类型。当你设计一个通过属性（在某种程度上）暴露其状态的类型时，你是在设计一个在较低技术层面使用的类型。同时请记住，有时内部状态就是外部状态，例如汇率示例。你无法“抽象掉”汇率状态，因为它是计算中使用的数字。

**理解继承和作用域修饰符**

此时，`ExchangeRate`属性是一个机械属性，将被任何继承`CurrencyTrader`的类使用。因此，我们需要决定是否应限制对该属性的访问。答案是，它应仅限于那些真正理解如何兑换货币的开发人员访问。访问应仅限于那些将继承`CurrencyTrader`的类。以下是`CurrencyTrader`的重写版本：

```csharp
public abstract class CurrencyTrader {

    private double _exchangeRate;

    protected double ExchangeRate {
        get {
            return _exchangeRate;
        }
        set {
            _exchangeRate = value;
        }
    }
}
```

加粗的代码突出了三个作用域访问示例：
- `public`：该类型、方法或属性可以被任何其他类型访问和引用。在人群的上下文中，这意味着任何人都可以把手伸进你的口袋检查你的钱包。



`private`：该方法或属性只能由声明它的类型访问和引用。在人群的语境中，这意味着只有你自己可以伸手到口袋里检查钱包。

`protected`：该方法或属性可以由声明它的类型或该类型的子类访问和引用。在人群的语境中，这意味着只有你和被你明确允许的人可以伸手到口袋里检查钱包。

如果你在声明类型、方法或属性时没有使用作用域修饰符，则默认采用`private`。

`private`和`protected`修饰符不能用于类型。你将在下一章了解更多关于其他修饰符和类型作用域声明的细节。

## 使用 C# 继承来子类化另一个类型

重写后的`CurrencyTrader`版本会导致测试代码出错，因为它使用了`abstract`关键字，而抽象类型不能直接实例化。以下是出错的代码：

```
CurrencyTrader cls = new CurrencyTrader();
cls.ExchangeRate = 123.44;
```

这段代码无法运行，原因有两个：

- `CurrencyTrader`是抽象的，因此无法实例化。
- `ExchangeRate`是`protected`的，无法在外部引用。

这段出错的代码让我们陷入了困境。到目前为止，每当我们测试代码时，都假设所有需要测试的部分都可以被引用。一种解决方案是修改作用域声明，移除`abstract`和`protected`关键字。更好的方法是按照`CurrencyTrader`的预期用途来测试它——即作为一个被其他类继承的类。

因此，解决方案是使用继承，创建一个从`CurrencyTrader`派生的测试类，如下所示：

```
class TestCurrencyTrader : CurrencyTrader {
    public void InitializeExchangeRate() {
        ExchangeRate = 100.0;
    }
}
```

`TestCurrencyTrader`是一个添加到测试源代码中的测试类。冒号（`:`）将类标识符与子类化的类标识符`CurrencyTrader`分隔开。

要在类声明之外暴露一个方法，你需要使用`public`修饰符，即使该类本身没有`public`修饰符。

**142**

第 6 章 ■ 面向对象编程基础

继承意味着作用域为`protected`或`public`的标识符可以在子类类型中被引用。例如，注意`ExchangeRate`是如何单独出现的，没有任何对象引用。这种孤立的`ExchangeRate`引用是没问题的，因为基类`CurrencyTrader`有一个同名的标识符。`ExchangeRate`属性之所以能被本地引用，是因为它的`protected`作用域。标识符`ExchangeRate`隐含了一个`this`引用（`this.ExchangeRate`），因此除非你有多个同名的标识符，或者你想显式引用某个特定的标识符，否则不必添加它。

现在，测试将不会测试`CurrencyTrader`，而是测试`TestCurrencyTrader`，后者应包含一些验证代码以确保一切正常工作。

## 理解 Private、Protected 和 Public 作用域

让我们更深入地探讨这三种作用域是如何工作的。首先，考虑`CurrencyTrader`的实现：

```
public abstract class CurrencyTrader {
    private double _exchangeRate;

    protected double ExchangeRate {
        get {
            return _exchangeRate;
        }
        set {
            _exchangeRate = value;
        }
    }

    protected double ConvertValue(double input) {
        return _exchangeRate * input;
    }

    protected double ConvertValueInverse(double input) {
        return input / _exchangeRate;
    }
}
```

新类`ActiveCurrencyTrader`子类化了`CurrencyTrader`，编写如下：

```
public class ActiveCurrencyTrader : CurrencyTrader {
}
```

数据成员`CurrencyTrader._exchangeRate`被声明为`private`，因此只能在`CurrencyTrader`内部被引用。如果`_exchangeRate`没有声明，则隐含`private`作用域。例如，以下代码将无法编译：

```
public class ActiveCurrencyTrader : CurrencyTrader {
    public void Method() {
        _exchangeRate = 100.0;
    }
}
```

第 6 章 ■ 面向对象编程基础

**143**

`ActiveCurrencyTrader`类不属于`CurrencyTrader`，因此无法引用`_exchangeRate`。

考虑`ActiveCurrencyTrader`类，被声明为`protected`的`ExchangeRate`可以如下引用：

```
public class ActiveCurrencyTrader : CurrencyTrader {
    public void Method() {
        ExchangeRate = 100.0;
    }
}
```

`protected`作用域意味着只有从某个类派生的类才能查看其方法、属性或数据成员。一个类子类化另一个类的次数和层级并不重要。

`public`作用域是所有作用域中最宽松、最简单的。当你想要暴露其他类或派生类需要引用的功能时，就使用`public`。

以下是使用每种作用域的一些指南：

- **`private`作用域**：你将在大多数数据成员声明中使用`private`，因为数据成员声明隐含了对象的状态。有时，在开发算法时，你会将逻辑拆分成多个方法。这些拆分出来的方法用于解决问题，因此只应在类的上下文中使用，这意味着这些方法需要使用`private`来声明。

- **`protected`作用域**：当你想要强制实施继承架构时，会使用`protected`。通常，`protected`和`abstract`是相辅相成的，因为两者都用于继承。`protected`的主要目标是让派生类能够访问父类的私有状态，或者提供仅供有经验的开发人员使用的可重用功能。

- **`public`作用域**：作为一条规则，在使用`public`之前要仔细考虑。诚然，你可以在许多情况下使用`public`作用域，但它也可能比`private`或`protected`引发更多问题。例如，一旦你将某些东西声明为`public`，之后试图更改作用域可能会对使用该类的代码造成严重破坏。使用其他作用域开发可能更困难，但你的代码将会有更少的维护问题。这一切都归结为你希望向外部世界暴露哪些方法和属性。

## 处理验证

为了运行测试类`TestCurrencyTrader`，使用以下代码：

```
TestCurrencyTrader cls = new TestCurrencyTrader();
cls.InitializeExchangeRate();
```

修改后的测试代码需要实例化`TestCurrencyTrader`，然后调用`InitializeExchangeRate()`方法。但这是测试吗？毕竟，`InitializeExchangeRate()`方法没有参数或返回值。可以把它想象成通过普通邮件发送一封信。你不知道信是否会到达，但它很可能会到达。“很可能”通过的测试是一个非常糟糕的主意。

**144**

第 6 章 ■ 面向对象编程基础

我们需要将验证代码从测试例程移到`TestCurrencyTrader`类中，如下所示：

```
class TestCurrencyTrader : CurrencyTrader {
    public void InitializeExchangeRate() {
        ExchangeRate = 100.0;
        if (ExchangeRate != 100.0) {
            throw new Exception("100.0 verification failed");
        }
    }
}
```

加粗的代码展示了用于确保赋值给`ExchangeRate`的值与检索到的值相同的验证代码。

> **注意**：我们使用的测试变得越来越复杂，你可能会想：“为什么要那样做？”在本书中，我们正在创建自己的测试框架。但通常你不会这样做。你会使用像 NUnit（http://www.nunit.org）或 Microsoft Visual Studio Professional 工具这样的测试框架来帮助创建测试。但在这里，我想演示如何使用 C#，而不是测试工具。通过从头开始学习如何编写测试，我希望你能理解对测试框架的期望。

## 使用条件语句



在测试类`TestCurrencyTrader`的上下文中，将验证代码放在类内部是可以接受的。然而，对于那些不暴露其状态的类，可测试性问题依然存在。

为了理解这个问题，让我们回到预热烤箱的代码。想象一下重写`Oven`类以包含一个验证测试，如下所示：

```
class Oven {
    private int _temperature;

    public void SetTemperature(int temperature) {
        _temperature = temperature;
        if (_temperature != 100.0) {
            throw new Exception("100.0 verification failed");
        }
    }

    public bool AreYouPreHeated() {
        // Check whether oven temperature matches prescribed temperature
        return false;
    }
}
```

加粗的代码展示了一个类似于我们在`CurrencyTrader`中使用的验证，它在此处验证参数`temperature`是否为特定值。虽然这个验证对于某个特定测试很有用，但对于整体情况而言却并非如此。按照代码的编写方式，`temperature`的唯一有效值是`100.0`；任何其他值都会引发异常。

为了解决这个问题，我们可以使用 C#的*条件语句*，这些特殊关键字允许开发者定义一段源代码是否被编译。以下是包含条件语句的源代码示例：

```
class TestCurrencyTrader : CurrencyTrader {
    public void InitializeExchangeRate() {
        ExchangeRate = 100.0;
        #if INTEGRATE_TESTS
        if (ExchangeRate != 100.0) {
            throw new Exception("100.0 verification failed");
        }
        #endif
    }
}
```

条件语句总是以井号（`#`）开头，紧接着是一个关键字——在此例中是`if`。在`#if`和`#endif`之间的是有条件编译的代码。

这被称为*预处理器指令*。在此示例中，如果`INTEGRATE_TESTS`的值为`true`，则条件将编译`#if`和`#endif`块内包含的代码。

你可以在源代码或 IDE 中定义一个像`INTEGRATE_TESTS`这样的编译标识符。在 Visual C# Express 中，你可以按如下方式分配`INTEGRATE_TESTS`：

1.  右键单击你的项目并选择“属性”。
2.  单击“生成”选项卡。
3.  将`INTEGRATE_TESTS`值添加到“条件编译符号”框中。

### 使用分部类进行验证

当你希望根据配置包含或移除代码时，条件编译非常有用。然而，一些程序员会不赞成在函数内部使用条件编译代码，因为那将是一场维护噩梦。另一种解决方案是将`partial`类关键字与条件编译语句结合使用。

到目前为止，在所有示例中，每当我们定义一个类时，所有的方法和代码都在类的花括号内声明。通过使用*分部*类，可以在多个位置声明一个类。当 C#编译器编译源代码时，各个类片段将被组装成一个完整的类定义。对于我们的测试代码，我们可以创建一个实现分部类和一个有条件编译的测试分部类实现。

以下是修改后的`TestCurrencyTrader`类，它可以在不暴露状态的情况下测试状态：

```
partial class TestCurrencyTrader : CurrencyTrader {
    public void InitializeExchangeRate() {
        ExchangeRate = 100.0;
    }
}

#if !INTEGRATE_TESTS
partial class TestCurrencyTrader : CurrencyTrader {
    public void VerifyExchangeRate(double value) {
        if (ExchangeRate != value) {
            throw new Exception("ExchangeRate verification failed");
        }
    }
}
#endif
```

关键字`partial`位于`class`关键字之前。`TestCurrencyTrader`的第一个实现是一个不暴露状态的例子。`TestCurrencyTrader`的第二个实现（在条件编译语句的上下文中声明）包含了`VerifyExchangeRate()`方法。这个验证方法测试`ExchangeRate`属性是否为特定值。

> **注意**：你只能在单个程序集的上下文中使用分部类——`partial`关键字不能跨程序集边界使用。当我说“单个程序集”时，我指的是第 1 章中说明的已编译的.NET 源代码片段。换句话说，如果你在库中定义了一个分部类，那么该分部类的所有片段都需要在该库中定义。

分部类使得将功能分离到不同的源代码文件中变得简单，这样修改一个源代码文件不会影响另一个源代码文件。此示例演示了如何使用分部类来操作类的内部状态，同时不违反“不暴露内部状态”的规则。分部类的另一个用途可以在代码生成器的上下文中看到，其中一个源代码文件包含自定义代码，而另一个源代码文件包含生成器代码。

### 完成基类

`ExchangeRate`属性是共享功能的一部分。我们想要实现的另一个共享功能是汇率的计算。我们将通过`ConvertValue()`和`ConvertValueInverse()`方法来实现，这些方法使用乘法将货币从一种值转换为另一种值。以下代码显示了`CurrencyTrader`的完整基类实现中的方法：

```
public abstract class CurrencyTrader {
    private double _exchangeRate;

    protected double ExchangeRate {
        get {
            return _exchangeRate;
        }
        set {
            _exchangeRate = value;
        }
    }

    protected double ConvertValue(double input) {
        return _exchangeRate * input;
    }

    protected double ConvertValueInverse(double input) {
        return input / _exchangeRate;
    }
}
```

加粗的代码突出显示了将货币从一种单位转换为另一种单位的方法。请注意，没有声明货币单位，因为基类是一个工具类，用于帮助我们实现活跃交易者或酒店交易者的实现。

> **注意**：基类功能，即使看起来微不足道，也需要定义以确保实现的一致性。没有一致性，你可能会遇到一种实现做一件事而另一种实现做完全不同事情的情况。

至此，我们的测试代码就完成了。现在我们将实现货币兑换应用程序的活跃交易者和酒店交易者组件。

## 编写活跃交易者和酒店交易者货币转换器

在完成`TestCurrencyTrader`测试解决方案后，我们现在可以将注意力转向`CurrencyTrader`解决方案。正如我之前提到的，该解决方案由活跃交易者和酒店交易者货币转换器组件组成。在这里，你将更清楚地看到使用继承意味着什么。

### 实现`ActiveCurrencyTrader`

`ActiveCurrencyTrader`类实现了活跃货币交易者的逻辑。首先，我们将添加其构造函数。

#### 为`ActiveCurrencyTrader`添加构造函数

为了给`ActiveCurrencyTrader`一个默认状态，我们将使用构造函数。然而，构造函数还将服务于另一个目的：任何实例化`ActiveCurrencyTrader`的类都将认为该实例是*不可变的*，这意味着一旦数据被分配给该实例，就不能再被修改。



> **注意** `string` 类型是不可变的，因为一旦字符串变量被赋值，就无法更改。查看与 `string` 关联的方法，你会发现没有任何方法允许你修改其内容。不可变类型的好处在于，它允许你实现一种“设置后即遗忘”的对象，并能防止其他类意外更改其内容。总体而言，不可变类型既健壮又可预测。

以下是构造函数的代码：

```
public class ActiveCurrencyTrader : CurrencyTrader {

    string _fromCurrency;

    string _toCurrency;

    public ActiveCurrencyTrader(double currExchange, string fromCurrency, string toCurrency) {

        ExchangeRate = currExchange;

        _fromCurrency = fromCurrency;

        _toCurrency = toCurrency;

    }

}
```

该构造函数有三个参数：`currExchange` 表示当前汇率，`fromCurrency` 表示源货币（例如美元），`toCurrency` 表示目标货币（例如欧元）。这三个参数被赋值给数据成员。

只有当前汇率被赋值给基类 `CurrencyTrader.ExchangeRate`。

## 定义信息性只读属性

存储的表示源货币和目标货币的字符串纯粹用于信息目的。例如，假设你已经实例化了一组货币对，以便交易员能够理解 `_fromCurrency` 和 `_toCurrency` 的值将以何种货币对呈现。这意味着这些货币字符串是只读属性，编码如下：

```
public class ActiveCurrencyTrader : CurrencyTrader {

    string _fromCurrency;

    string _toCurrency;

    public ActiveCurrencyTrader(double currExchange,

        string fromCurrency, string toCurrency) {

        ExchangeRate = currExchange;

        _fromCurrency = fromCurrency;

        _toCurrency = toCurrency;

    }

    public string FromCurrency {

        get {

            return _fromCurrency;

        }

    }

    public string ToCurrency {

        get {

            return _toCurrency;

        }

    }

}
```

属性的命名与数据成员的命名紧密对应（`FromCurrency`、`ToCurrency`）。我在整个代码中都这样做，以便了解每段代码的含义。我的方法是使用前导下划线来命名私有数据成员，但如果你愿意，也可以使用不同的表示法。

## 添加转换方法

为了使 `ActiveCurrencyTrader` 类完整，我们需要添加将值从一种货币对转换或转换为另一种货币对的功能。`ActiveCurrencyTrader` 类将使用精确的汇率。`ConvertValue()` 和 `ConvertValueInverse()` 方法具有受保护的作用域，因此不会暴露。`ActiveCurrencyTrader` 需要定义一对公开作用域的方法，这些方法将调用受保护作用域的方法。以下是完整的 `ActiveCurrencyTrader` 实现：

```
public class ActiveCurrencyTrader : CurrencyTrader {

    string _fromCurrency;

    string _toCurrency;

    public ActiveCurrencyTrader(double currExchange,

        string fromCurrency, string toCurrency) {

        ExchangeRate = currExchange;

        _fromCurrency = fromCurrency;

        _toCurrency = toCurrency;

    }

    public string FromCurrency {

        get {

            return _fromCurrency;

        }

    }

    public string ToCurrency {

        get {

            return _toCurrency;

        }

    }

    public double ConvertTo(double value) {

        return ConvertValue(value);

    }

    public double ConvertFrom(double value) {

        return ConvertValueInverse(value);

    }

}
```

`ConvertTo()` 和 `ConvertFrom()` 方法是 `ConvertValue()` 和 `ConvertValueInverse()` 方法的包装器，看起来似乎没有增加任何价值。但请记住收银员、信用卡和可信度的问题。尽管看起来没有增加价值，但实际上你正在编写充当守门员的代码，并为你提供了灵活性。

例如，假设 `CurrencyTrader.ConvertValue()` 和 `CurrencyTrader.ConvertValueInverse()` 是使用 `public` 而不是 `protected` 声明的。那么，任何 `ActiveCurrencyTrader` 的用户都可以使用 `CurrencyTrader` 暴露的功能。假设有人决定更改 `ConvertValue()` 和 `ConvertValueInverse()` 的功能。如果发生这种情况，你就会遇到问题，因为对 `CurrencyTrader` 的更改会自动意味着对 `ActiveCurrencyTrader` 的更改。通过定义你自己的方法，你可以确保如果将来情况发生变化，你能够适应这些差异，而无需更改 `ActiveCurrencyTrader` 的调用者。

我们现在已经完成了 `ActiveCurrencyTrader` 的功能，接下来让我们实现 `HotelCurrencyTrader`。

## 实现 HotelCurrencyTrader

`HotelCurrencyTrader` 和 `ActiveCurrencyTrader` 在功能上的区别在于存在一个相当大的点差。

### 为 HotelCurrencyTrader 添加构造函数

同样，我们将从添加构造函数开始。`HotelCurrencyTrader` 构造函数需要一个额外的参数值来引用点差。以下是 `HotelCurrencyTrader` 构造函数的代码，包括信息性属性：

```
public class HotelCurrencyTrader : CurrencyTrader {

    string _fromCurrency;

    string _toCurrency;

    double _spread;

    public HotelCurrencyTrader(double currExchange, double spread, string fromCurrency, string toCurrency) {

        ExchangeRate = currExchange;

        _fromCurrency = fromCurrency;

        _toCurrency = toCurrency;

    }

    public string FromCurrency {

        get {

            return _fromCurrency;

        }

    }

    public string ToCurrency {

        get {

            return _toCurrency;

        }

    }

}
```

在 `HotelCurrencyTrader` 的构造函数中，你可以看到额外的 `spread` 参数，它被赋值给数据成员 `_spread`，并代表一个修改汇率的计算。

### 为 HotelCurrencyTrader 添加转换方法

回想一下上一节中 `ConvertTo()` 和 `ConvertFrom()` 方法似乎没有增加额外价值的情况。对于 `HotelCurrencyTrader`，它们将增加价值，并说明为什么创建间接暴露是有用的。计算人们将获得多少货币取决于汇率，而在酒店的情况下，汇率存在点差。正如我在本章前面解释的那样，这意味着你永远不会得到你希望的那样多，并且总是会被收取比你预期更多的费用。

以下是 `HotelCurrencyTrader` 中 `ConvertTo()` 和 `ConvertFrom()` 实现的源代码：

```
public class HotelCurrencyTrader : CurrencyTrader {

    string _fromCurrency;

    string _toCurrency;

    double _spread;

    public HotelCurrencyTrader(double currExchange, double spread, string fromCurrency, string toCurrency) {

        ExchangeRate = currExchange;

        _fromCurrency = fromCurrency;

        _toCurrency = toCurrency;

    }

    public string FromCurrency {

        get {

            return _fromCurrency;

        }

    }

    public string ToCurrency {

        get {

            return _toCurrency;

        }

    }

    public double ConvertTo(double value) {

        double realExchange = ExchangeRate;

        ExchangeRate = realExchange - _spread;

        double retval = ConvertValue(value);

        ExchangeRate = realExchange;

        return retval;

    }

    public double ConvertFrom(double value) {

        double realExchange = ExchangeRate;

        ExchangeRate = realExchange + _spread;

        double retval = ConvertValueInverse(value);

        ExchangeRate = realExchange;

        return retval;

    }

}
```

`ConvertTo()` 和 `ConvertFrom()` 方法包含一些额外的逻辑——点差将被加到汇率上或从汇率中减去。这些方法读取当前汇率，将其赋值给一个临时变量，考虑点差后定义一个新的汇率，计算货币值，然后重新赋值汇率。



