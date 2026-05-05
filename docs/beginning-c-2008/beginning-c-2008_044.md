# 我们将通过三个主要步骤实现深度优先搜索算法：

1. 定义并实现数据结构。
2. 实现算法和测试。
3. 运行算法，查看找到的路线。

## 定义并实现数据结构

正如我之前提到的，由于使用值类型存在一些限制，开发人员大多使用 `class` 关键字将数据结构定义为引用类型。然而，在本例中，我们将首先使用 `struct` 关键字将 `Node` 定义为值类型。深度优先搜索算法有两个不同的实现细节：数据结构和算法。

由于每个细节都是独立的，因此将 `Node` 定义为值类型似乎是合适的。那么，我们至少尝试一下，看看会发生什么。

根据图 4-7 所示的属性，添加到 `SearchSolution` 项目中的数据结构实现如图 4-9 所示。

**图 4-9.** *深度优先搜索的数据结构* 该数据结构被声明为一个 `struct`，其连接关系表示为 `Node` 元素的数组。（当一个 `Node` 包含一个指向其他 `Node` 元素的引用列表时，就形成了一个 `Node` 元素的数组。）可以将数组想象成一组便利贴，上面写着：“这是对 A、B、C 等的引用。”通过让一个节点引用另一个节点，就创建了一种永无止境的树状结构，因为可以在两个城市之间来回穿梭。因此，深度优先搜索算法需要避免重复遍历自身。

`Connections` 数据成员是一个数组，用于定义作为下一个连接的城市。要引用另一个城市，你可以像图 4-9 中的声明那样，将引用创建为 `Node` 元素的数组。另一种方法是使用包含下一个城市名称的字符串数组，如下所示：

```
public struct Node {
    public string CityName;
    public double X;
    public double Y;
    public String[] Connections;
}
```

在这个声明中，`Connections` 是一个引用其他城市名称的字符串，当人们查看显示特定城市所有连接关系的表格时，他们看到的就是这些字符串。

使用字符串来实现此目的的问题在于效率低下。要遍历一个城市树，你首先需要遍历城市名称，将城市名称解析为 `Node` 类型，然后再遍历该节点。字符串数组方法需要额外且不必要的步骤。因此，更高效、更程序化的方法是使用 `Node` 实例的数组。

通过使用 `Connections` 是 `Node` 元素数组的声明，你可以在一个元素中同时获得城市名称和可用连接。你不需要开发一个搜索城市及其连接的算法；相反，你可以编写一个算法来导航结构，而无需执行搜索和引用操作。

### 自引用结构体

需要记住的一个有趣信息是，如果你将 `Node` 结构声明为包含对 `Node` 的单个引用，C# 编译器会生成一个关于自引用节点的错误。以下是一个无法编译的自引用结构体示例：

```
public struct Node {
    public string CityName;
    public double X;
    public double Y;
    public Node Connections;
}
```

该声明的问题在于，值类型具有固定的大小，并且由于你在 `Node` 内部声明了一个 `Node`，编译器无法确定所声明结构体的大小。带有数组引用（`[]`）的 `Node` 声明可以编译，因为数组被明确地定义为未知长度，并且对数组的声明被视为引用类型。

### 实例化并初始化节点

在前面的代码中，你已经看到了如何使用 `new` 关键字实例化对象。要实例化一个类型，始终使用 `new` 关键字。`new` 关键字后面是你想要实例化的类型，然后是一对括号。使用以下代码实例化一个节点：

```
Node city = new Node();
```

如果你只看带有括号的标识符 `Node`，你可能会觉得你在调用一个没有参数的方法。这种印象是正确的，但这是一种特殊类型的方法调用，通过使用 `new` 关键字可以明显看出这一点。被调用的方法被称为*构造函数*。每个类型都有一个构造函数，可用于在将对象返回给调用者之前初始化其状态。

> **注意** 当我说*类*或*结构体*时，我指的是类型声明。当我说*对象*时，我指的是已被实例化的类型声明。

在 `Node` 的声明中，没有定义构造函数。因此，CLR 会提供一个默认构造函数。但默认构造函数不执行任何操作，也没有参数。

实例化一个节点后，我们可以像下面的代码一样赋值数据成员：

```
city.CityName = "Montreal";
city.X = 0.0;
city.Y = 0.0;
```

在这里，赋值数据成员的结果是将城市名称设置为 Montreal，坐标设置为 (0,0)。

这都没问题，但是，在不定义城市名称和坐标的情况下实例化一个节点有意义吗？我们难道不应该在创建城市节点本身时就提供一些数据成员吗？从技术上讲，节点不需要被赋值，但从逻辑上讲，一个未赋值的节点是相当无用的。请记住，我们正在致力于定义一个智能的数据结构；因此，一个没有城市名称和坐标的 `Node` 实例在逻辑上不是一个有效的 `Node`。

你可以通过定义一个带参数的构造函数（而不是使用默认构造函数）来强制实现一个可验证的正确初始状态，如下例所示。当你的代码提供了一个构造函数时，无论声明如何，默认构造函数都不会被生成，并且不可访问。

```
public struct Node {
    public static Node[] RootNodes;
    public string CityName;
    public double X;
    public double Y;
    public Node[] Connections;

    public Node(string city, double x, double y) {
        CityName = city;
        X = x;
        Y = y;
        Connections = null;
    }
}
```

> **注意** 代码使用了一种名为 `null` 的类型，这是一种预定义的特殊类型，表示数据不指向任何内容，或者在编程上被定义为 `null`。

要定义一个构造函数，你需要定义一个方法，该方法具有与类型相同的标识符，并且没有返回类型。并且，在大多数情况下，你会使用 `public` 作用域。构造函数的参数代表了实例化一个有效状态所需的三条信息。在构造函数内部，数据成员被赋值为参数的值。

定义的构造函数带有参数，这意味着要实例化 `Node`，你需要提供这三条数据。因此，要实例化 `Node`，你需要提供足够的数据以使节点具有逻辑意义。原始的实例化代码将无法编译，因此要编译代码，你需要将实例化修改为以下形式：

```
Node city = new Node("Montreal", 0.0, 0.0);
```

节点的声明可能会引用错误的数据，但这并非智能数据结构的责任。打个比方，文字处理器本身并不负责确保你写的文本有意义。文字处理器的作用是为你提供构建智能文本的能力。

### 审视使用值类型进行引用的问题

正如你所了解的，值类型存储在栈上，其内容是被复制，而不是被引用的。



当你尝试使用值类型构建树结构时，问题在于已分配的引用不会用正确的信息更新，因为值会被复制。

通过一个构建城市间可达数据结构的较长示例，可以演示这种效果。首先，考虑所有城市及其坐标的声明：

`Node montreal = new Node("Montreal", 0, 0);`

`Node newyork = new Node("New York", 0, -3);`

`Node miami = new Node("Miami", -1, -11);`

`Node toronto = new Node("Toronto", -4, -1);`

`Node houston = new Node("Houston", -10, -9);`

`Node losangeles = new Node("Los Angeles", -17, -6);`

`Node seattle = new Node("Seattle", -16, -1);`

这段代码实例化了代表图 4-7 中所有城市的独立变量。

这些独立变量是没有连接的城市，下一步是将一个城市连接到另一个城市。我们需要分配并赋值`Connections`数据成员。

以下代码用于将连接关联到从蒙特利尔出发可达的城市：

```
montreal.Connections = new Node[3];
montreal.Connections[0] = newyork;
montreal.Connections[1] = toronto;
montreal.Connections[2] = losangeles;
```

当你分配一个数组时，你是在为类型分配空间，而不是为类型本身。可以把它想象成买了一个空钱包，有空间放钱和信用卡。因此，你不需要调用对象的构造函数，因为对象并未被实例化。

在数组中分配好空间后，你可以像赋值变量一样给数组赋值。或者，你也可以实例化并同时赋值数组。

![Image 30](img/index-107_1.png)

第 4 章 ■ 数据结构、决策和循环

**91**

请注意，方括号用于指定数组的索引。记住，数组从索引 0 开始计数。所以，如果你有一个包含三个元素的数组，第一个元素在索引 0，最后一个索引是 2。

思考一下这段代码在做什么。你为数组分配了空间，并将代表城市的变量赋值给数组的各个元素。由于`Connections`是值类型的数组，连接内部的连接并未被设置，如图 4-10 所示。

**图 4-10.** *纽约缺失连接的问题*

问题在于纽约的`Connections`数组缺失了。当然，你可能会合乎逻辑地认为数组缺失是因为纽约的`Connections`数据成员尚未定义。但是——这是一个重要的“但是”——思考一下数据是如何被引用的，并思考表 4-1 总结的行为。

`Node`是一个值类型，当值类型被赋值时，类型内部的值会被复制。

因为纽约的连接尚未赋值，所以蒙特利尔的`Connections`数组将不会包含任何从纽约出发的连接。并且，如果你修改了纽约的原始变量及其连接，这些更改不会反映在蒙特利尔往返连接的数组中。

此时，你可能不认为这是个问题，但请考虑以下纽约的代码：

```
newyork.Connections = new Node[3];
newyork.Connections[0] = montreal;
newyork.Connections[1] = houston;
newyork.Connections[2] = miami;
```

在这个例子中，纽约有一个到蒙特利尔的连接，蒙特利尔也有一个到纽约的连接，形成了一个完整的循环。通勤者希望能够在城市间往返飞行。但是，由于我们使用的是值类型，无法实现往返飞行，如图 4-11 所示。

图 4-11 说明了值类型的递归是行不通的。它显示从纽约到蒙特利尔有连接。但顺着连接到蒙特利尔，看起来纽约没有连接，这显然是错误的，因为我们可以看到从纽约到蒙特利尔的连接。

![Image 31](img/index-108_1.png)

**92**

第 4 章 ■ 数据结构、决策和循环

**图 4-11.** *纽约缺失的连接*

当值类型被赋值时，你是在复制值类型的内容，从而获得某个时间点对象状态的快照。本质上，这段代码说明了定义某个城市连接然后赋值时的“先有鸡还是先有蛋”问题。对于值类型，当待赋值的连接尚不存在时，你如何将一个城市连接到另一个城市？简短的回答是：不能。详细的回答是：可以，但这意味着要执行一个无限（永不结束）的循环，这对我们毫无用处，因为我们希望在数据赋值后用它来做些事情。

## 切换到使用类定义节点

为了解决“先有鸡还是先有蛋”的问题，我们需要使用引用类型而不是值类型。这意味着我们需要将`Node`的声明从`struct`改为`class`，如下所示：

```
public class Node {
    public static Node[] RootNodes;
    public string CityName;
    public double X;
    public double Y;
    public Node[] Connections;

    public Node(string city, double x, double y) {
        CityName = city;
        X = x;
        Y = y;
        Connections = null;
    }
}
```

这个改动只有一行。切换之后，如果我们执行与上一节中`Node`是值类型时相同的赋值代码，将会创建如图 4-12 所示的数据结构。

![Image 32](img/index-109_1.png)

第 4 章 ■ 数据结构、决策和循环

**93**

**图 4-12.** *纽约`Node`实例的有效状态*

查看图 4-12 中的节点结构，你可以看到纽约指向蒙特利尔，蒙特利尔又指回纽约。这种无限连接并不意味着你在使用无限的资源。相反，它意味着一个引用被设置为另一个引用，如图 4-13 所示。

**图 4-13.** *看似无限资源的递归赋值*

看似无限的资源实际上是两块堆内存的交叉引用递归赋值。这样做是没问题的，这种能力是程序员倾向于使用引用类型而非值类型的原因之一。通常，当人们使用值类型时，他们会假设某些变量或数据成员已被赋值，而实际上它们并未被赋值。

**94**

第 4 章 ■ 数据结构、决策和循环

## 理解静态数据成员和方法

你已经了解了构造函数如何用于初始化某个类型特定实例的状态。现在我们需要为图 4-2 所示的树结构定义一个构造函数。树意味着有一个起点，但航班连接的代码并没有暗示单一的起点。相反，我们声明了一些变量，每个变量的标识符都是一个城市。

这种声明的问题在于，如果你想导航一个树结构，你需要知道每个变量的名称，并导航每个变量的树结构。这不是一个可行的解决方案。你希望创建一个单一的全局点，所有其他城市都可以通过它被引用。

解决方案在于使用像数据成员`Connections`那样的数组。为了解决提供单一访问点的问题，我们声明一个静态数据成员，如下所示：

```
public class Node {
    public static Node[] RootNodes;
    public string CityName;
    public double X;
    public double Y;
    public Node[] Connections;

    public Node(string city, double x, double y) {
        CityName = city;
        X = x;
        Y = y;
        Connections = null;
    }
}
```

加粗的代码显示了一个带有修饰符`static`的数据成员声明，表明该数据成员是静态的。那么，在这个上下文中，*静态*到底意味着什么？



许多公司在其电话网络中使用电话会议系统。如果邀请了四个人加入会议，任何人都可以随时发言。因此，如果多人同时讲话，所有会议成员都会听到相当大的噪音。

电话会议是一种共享资源，不与特定电话关联。同样，`static` 指的是共享资源；它不与类型实例关联。

当你在代码示例中将 `static` 与数据成员关联时，你是在声明：无论你实例化 `Node` 多少次，数据成员 `RootNodes` 始终只有一个实例。你甚至不需要实例化 `Node` 就能访问 `RootNodes`。`static` 方法与 `static` 数据成员类似，它们都是共享资源，不与特定对象关联（如用于启动应用程序的 `Main()` 方法所示）。

图 4-14 说明了 `static` 和非 `static` 数据成员能做什么和不能做什么。

一般经验法则是：无需实例化类型即可访问 `static` 数据成员或方法。此外，不要在 `static` 方法中尝试引用非 `static` 数据成员或方法。

**图 4-14.** *静态和非静态数据成员的示例*

回到 `Node` 声明，`static` 数据成员 `RootNodes` 用于定义搜索树的单一根节点。与实例化类型时一样，`static` 类型也有一个构造函数，每当引用 `static` 方法或数据成员时都会调用它。`static` 构造函数与之前定义的构造函数类似，只是将 `public` 关键字替换为 `static`。

对于搜索树的情况，它用于初始化树和状态。

现在我们有了 `Node` 类的完整定义，源代码如下。请花点时间查看并整合各个部分。

```csharp
public class Node {

    public static Node[] RootNodes;

    public string CityName;

    public double X;

    public double Y;

    public Node[] Connections;

    public Node(string city, double x, double y) {
        CityName = city;
        X = x;
        Y = y;
        Connections = null;
    }

    static Node() {
        Node montreal = new Node("Montreal", 0, 0);
        Node newyork = new Node("New York", 0, -3);
        Node miami = new Node("Miami", -1, -11);
        Node toronto = new Node("Toronto", -4, -1);
        Node houston = new Node("Houston", -10, -9);
        Node losangeles = new Node("Los Angeles", -17, -6);
        Node seattle = new Node("Seattle", -16, -1);

        montreal.Connections = new Node[3];
        montreal.Connections[0] = newyork;
        montreal.Connections[1] = toronto;
        montreal.Connections[2] = losangeles;

        newyork.Connections = new Node[3];
        newyork.Connections[0] = montreal;
        newyork.Connections[1] = houston;
        newyork.Connections[2] = miami;

        miami.Connections = new Node[3];
        miami.Connections[0] = toronto;
        miami.Connections[1] = houston;
        miami.Connections[2] = newyork;

        toronto.Connections = new Node[3];
        toronto.Connections[0] = miami;
        toronto.Connections[1] = seattle;
        toronto.Connections[2] = montreal;

        houston.Connections = new Node[3];
        houston.Connections[0] = miami;
        houston.Connections[1] = seattle;
        houston.Connections[2] = newyork;

        seattle.Connections = new Node[3];
        seattle.Connections[0] = toronto;
        seattle.Connections[1] = houston;
        seattle.Connections[2] = losangeles;

        losangeles.Connections = new Node[3];
        losangeles.Connections[0] = montreal;
        losangeles.Connections[1] = seattle;
        losangeles.Connections[2] = houston;

        Node.RootNodes = new Node[7];
        Node.RootNodes[0] = montreal;
        Node.RootNodes[1] = newyork;
        Node.RootNodes[2] = miami;
        Node.RootNodes[3] = toronto;
        Node.RootNodes[4] = houston;
        Node.RootNodes[5] = losangeles;
        Node.RootNodes[6] = seattle;
    }
}
```

## 定义算法测试

`Node` 类型是一个自包含类型，这意味着算法不需要实例化树结构。这是一个良好设计的例子，因为如果你需要添加更多城市，唯一需要修改的地方就是 `Node` 本身。任何使用 `Node` 类型的搜索算法都不需要更改。

> **注意**：当你能够创建将更改局部化而不影响其他代码的代码时，这被称为代码的*解耦*。你应该编写与其他代码解耦的代码，这样当一段代码发生更改时，其他代码仍能继续运行。正如你在开发代码时会体验到的，代码解耦是一场日常斗争。

为了便于说明，让我们尝试一下搜索算法，看看结果如何。我们可以从定义搜索类开始，或者定义将测试搜索类的测试。我们先定义测试，因为它能让我们弄清楚搜索类应该是什么样子：

```csharp
public static void TestSearch() {
    SearchSolution.SearchAlgorithm.DepthFirstFindRoute("Montreal", "Seattle");
}
```

在测试中，搜索算法直接通过 `SearchAlgorithm.DepthFirstFindRoute()` 调用。这里，`SearchAlgorithm` 是类名，`DepthFirstFindRoute()` 是方法名。这种命名方式暗示该类将包含所有搜索算法的实现。这是错误的，因为整个搜索算法不会包含在单个方法中。很可能，它需要多个方法。如果每个搜索算法都需要多个方法，那么维护 `SearchAlgorithm` 类将变成一场噩梦。

更好的解决方案是将单个类标识为搜索算法的单一实现。然后，对于每个类，我们可以定义一个通用的方法标识符，用于查找两点之间的路径。这样做会产生以下修改后的测试：

```csharp
public static void TestSearch() {
    SearchSolution.DepthFirstSearch.FindRoute("Montreal", "Seattle");
}
```

现在，测试表明 `DepthFirstSearch` 类有一个静态方法 `FindRoute()`。这是可以接受的，如果你要实现 `BreadthFirstSearch`，命名将是 `SearchSolution.BreadthFirstSearch.FindRoute`。然而，还有另一个问题，涉及多个用户在程序执行期间能够使用该算法。方法 `FindRoute()` 是静态的，因此是一个共享资源。（回想一下电话会议的类比。）如果多个用户确实使用此算法，他们将共享该资源。如果你在 `DepthFirstSearch` 类的数据成员中存储临时数据，这可能会出现问题。使用静态方法可能会破坏你找到的搜索路径。

更合适的解决方案是将 `FindRoute()` 方法定义为非静态方法，这意味着在调用 `FindRoute()` 之前必须先实例化 `DepthFirstSearch`。我们应该再次修改测试，如下所示：

```csharp
public static void TestSearch() {
    SearchSolution.DepthFirstSearch cls = new SearchSolution.DepthFirstSearch();
    cls.FindRoute("Montreal", "Seattle");
}
```

要执行 `FindRoute()` 方法，我们需要实例化 `DepthFirstSearch`，从而允许多个用户执行搜索而不会丢失当前状态。至此，我们可以自我肯定，认为我们已经编写了一个需要类实现的良好测试。

## 魔法数据的问题

我们的测试尚未完成，因为我们无法访问算法找到的路径，但这将在稍后解释。目前，我们假设找到的路径是恰好落入我们手中的魔法尘埃。

在 `DepthFirstSearch` 的实现中，需要引用数据结构。



搜索算法需要知道要导航哪棵树。实现树引用的一种方法是直接引用静态数据 `Node.RootNodes`。`DepthFirstSearch()` 的一个实现如下所示：

```
public class DepthFirstSearch {

public DepthFirstSearch( ) {

}

public void FindRoute(string start, string end) {

Node[] startNodes = Node.RootNodes;

}

}
```

此示例声明了一个名为 `startNodes` 的变量，它表示起点和树的根，如图 4-2 所示。树的根基于数据成员 `Node.RootNodes`，这种赋值被称为*魔法类型赋值*。当你调用一个方法时，就形成了魔法类型，并且神奇的是，它恰好知道如何引用数据，即使你从未指示过该类型。在 `DepthFirstSearch()` 的例子中，魔法在于 `DepthFirstSearch()` 能够知道引用正确的数据成员 `RootNodes`。

这种假设很糟糕，因为它将数据成员 `RootNodes` 与方法 `FindRoute()` 耦合在一起。如果 `Node` 类的开发者后来决定添加从硬盘上的文件加载树的功能呢？为了不破坏 `FindRoute()`，开发者需要显式地将从硬盘加载的树复制到数据成员 `RootNodes` 中。

或者，如果两个不同的用户想要创建两个不同的航班树呢？`Nodes.RootNodes` 是一个共享资源，因此只能处理单个航班树。`Node` 的开发者可能会更改 `RootNodes`，从而导致 `FindRoute()` 行为异常。

当你遇到魔法数据的情况时，需要将魔法数据传递给该类型。

因此，航线的测试将更改为以下内容：

```
public static void TestSearch() {

SearchSolution.DepthFirstSearch cls =

new SearchSolution.DepthFirstSearch(SearchSolution.Node.RootNodes); cls.FindRoute("Montreal", "Seattle");

}
```

因为需要根树节点，所以我们更改构造函数，要求调用者传入根树节点。测试代码仍然使用静态数据成员 `RootNodes`，但 `DepthFirstSearch()` 不需要知道在哪里找到树。如果 `Node` 的开发者更改了数据成员 `RootNodes` 的行为，那么只需要更改 `DepthFirstSearch()` 的构造函数代码，而不是 `DepthFirstSearch()` 方法本身。因此，`Node` 和 `DepthFirstSearch` 被适当地解耦了。

## 获取找到的路线

一旦调用了 `FindRoute()` 方法，你就期望得到一个答案。由于路线可能涉及多个城市，因此找到的路线存储在 `Node` 元素的数组中。在编程术语中，有两种检索 `Nodes` 数组的方法。第一种是使用返回值参数，如下所示：

```
public static void TestSearch() {

SearchSolution.DepthFirstSearch cls =

new SearchSolution.DepthFirstSearch(SearchSolution.Node.RootNodes); Node[] foundRoute = cls.FindRoute("Montreal", "Seattle");

}
```

粗体代码显示了将返回值赋值给变量 `foundRoute`。

第二种方法是使用数据成员，如下所示：

```
public static void TestSearch() {

SearchSolution.DepthFirstSearch cls =

new SearchSolution.DepthFirstSearch(SearchSolution.Node.RootNodes); cls.FindRoute("Montreal", "Seattle"); Node[] foundRoute = cls.FoundRoute;

}
```

在第二种方法中，路线存储在数据成员 `FoundRoute` 中。

每种方法看起来都不错，你可能会发现很难决定使用哪种方法。做出决定最安全的方法是编写测试，看看这两种方法是否存在任何问题。

在计算单一路线的示例中，两种方法都可以。但是，让我们看看搜索多条路线时的代码。首先，考虑找到的路径作为返回值参数的代码：

```
public static void TestSearch() {

SearchSolution.DepthFirstSearch cls =

new SearchSolution.DepthFirstSearch(SearchSolution.Node.RootNodes); Node[] foundRoute1 = cls.FindRoute("Montreal", "Seattle"); Node[] foundRoute2 = cls.FindRoute("New York", "Seattle");

}
```

现在看看使用数据成员的代码：

```
public static void TestSearch() {

SearchSolution.DepthFirstSearch cls =

new SearchSolution.DepthFirstSearch(SearchSolution.Node.RootNodes); cls.FindRoute("Montreal", "Seattle"); Node[] foundRoute1 = cls.FoundRoute;

cls.FindRoute("New York", "Seattle"); Node[] foundRoute2 = cls.FoundRoute;

}
```

同样，两种选择似乎都足够。然而，有一个细微但足够重要的区别。在找到的路线作为返回值的测试实现中，变量 `foundRoute1` 和 `foundRoute2` 表示直接与正在搜索的路线相关的路线。变量 `foundRoute1` 不可能表示纽约-西雅图路线。使用数据成员的代码中，`foundRoute1` 可能指向纽约-西雅图路线，如下面的代码所示：

```
public static void TestSearch() {

SearchSolution.DepthFirstSearch cls =

new SearchSolution.DepthFirstSearch(SearchSolution.Node.RootNodes); cls.FindRoute("Montreal", "Seattle"); cls.FindRoute("New York", "Seattle"); Node[] foundRoute1 = cls.FoundRoute;

Node[] foundRoute2 = cls.FoundRoute;

}
```

通过改变 `FindRoute()` 方法调用和对数据成员 `FoundRoute` 引用的顺序，变量 `foundRoute1` 和 `foundRoute2` 将引用同一条找到的路线，具体来说是纽约-西雅图路线。这不是一个好主意。这个例子展示了数据成员如何与方法没有直接关系，并且可以独立变化。

因此，从方法中返回找到的路线是更好、更健壮的方法。

> **注意：** 当你想要存储或检索跨越多个方法调用或不依赖于方法调用顺序的数据时，数据成员很有用。当你拥有依赖于所调用方法顺序的数据时，应该使用 `return` 关键字或 `out` 参数。

以下是完整的测试用例，包括搜索从蒙特利尔到西雅图的航班的验证代码：

```
public static void TestSearch() {

SearchSolution.DepthFirstSearch cls =

new SearchSolution.DepthFirstSearch(SearchSolution.Node.RootNodes); SearchSolution.Node[] foundRoute = cls.FindRoute("Montreal", "Seattle"); if (foundRoute.Length != 2) {

Console.WriteLine("Incorrect route as route has two legs");

}

if (foundRoute[0].CityName.CompareTo("Los Angeles") != 0) {

Console.WriteLine("Incorrect as first leg is Los Angeles");

}

}
```

> **注意：** 我们在前面的章节中已经使用过 `if` 结构。它测试一个条件，如果该条件为真，则执行其花括号中包含的代码。`!=` 表示“不等于”。我们将在本章后面的“使用 `if` 语句”部分更详细地研究 `if`。

## 实现深度优先搜索算法

深度优先搜索算法的实现涉及创建一个遍历树的算法。在这里，我们将用 C# 实现该算法。在此过程中，我们将使用决策语句和 `for` 循环来遍历数组数据。这些在 C# 程序中非常常见，没有它们生活会非常困难。

我们在上一节中实现了测试代码，因此下一步是实现一个代表外壳的 `DepthFirstSearch()` 版本，以便所有代码都能编译和运行。

外壳是结构性的，用于支撑整个应用程序。它的定义如图 4-15 所示。



