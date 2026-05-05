# 实现房间分组

房间分组是以某种方式关联的房间集合。其理念是在无需事先显式对房间进行排序的情况下执行分组操作。例如，在博物馆场景中，我们无需在每次执行全局操作时判断某个房间是公共区域还是私人区域。

该集合的组织结构是：可以存在多个相互关联的房间分组，而在每个分组内，又可以包含多个可被分组的房间。这种链表结构分为两层，其编码方式如下（位于 `LibLightingSystem` 中）：

```
class RoomGrouping : BaseLinkedList {
    public Room Rooms;
    public string Description;
}

class Room : BaseLinkedList {
    public IRoom ObjRoom;
}
```

类声明 `Room` 代表单个房间。但请注意它派生自 `BaseLinkedList`，这似乎暗示 `Room` 实际上代表多个房间。这是链表实现的一部分；它就像一条链条，而链条是由单个链节连接而成的。

`RoomGrouping` 类包含两个数据成员：

- `Rooms`，表示分组中的房间列表
- `Description`，表示对该分组的易于理解的描述

`Room` 类的唯一数据成员是对 `IRoom` 接口实例的引用。该数据成员并不了解集合本身，而是由另一个管理单个 `IRoom` 实例的对象（例如 `IRoom` 实例数组）来维护。

房间分组由 `LightingController` 类管理。`LightingController` 的初始实现如下所示：

```
public class LightingController {
    private BaseLinkedList _roomGroupings = new RoomGrouping();
}
```

处理链表时，你必须确定哪个元素会出现在列表的第一个位置。使用数组时，空数组列表是一个没有引用的数组，但存在一个显式的数组对象。而对于链表，空链表是一个不存在的列表。因此，当你想要创建一个列表时，你需要一个房间。在 `LightingController` 中，第一个元素是 `RoomGrouping` 的一个实例，它实际上并不是一个房间分组——只是一个占位符。要插入一个房间分组，你可以直接使用以下代码：

```
_roomGroupings.Insert(newRoomGroup);
```

如果没有这个占位符，每当你想向列表中添加元素时，都需要编写如下代码：

```
if(_roomGroupings == null) {
    _roomGroupings = newRoomGroup;
}
else {
    _roomGroupings.Insert(newRoomGroup);
}
```

使用占位符的代码更简短、更简单；然而，它也需要一个没有实际价值的悬空 `RoomGrouping` 实例。我选择这种方法是因为我决定将没有标识符的房间分组视为默认的房间分组。

## 添加房间分组

以下代码用于添加一个房间分组（添加到 `LightingController` 类中）：

```
public object AddRoomGrouping(string description) {
    RoomGrouping grouping = new RoomGrouping {
        Description = description,
        Rooms = null
    };
    _roomGroupings.Insert(grouping);
    return grouping;
}
```

要添加新的房间分组，你需要实例化 `RoomGrouping`，为其数据成员赋值，然后调用 `_roomGroupings.Insert()` 方法将新的房间分组插入到链表中。

让我们来看看这种为数据成员赋值的技术，称为*对象初始化器*。在之前的示例中，当实例化一个对象并希望为其赋予默认值时，我们会创建一个带有相应参数的构造函数。然而，另一种方法是实例化对象并定义一个代码块来为相应的数据成员或属性赋值。对于 `RoomGrouping` 来说，有两个公开定义的数据成员：`Description` 和 `Rooms`：

```
Description = description,
Rooms = null
```

`Description` 和 `Rooms` 数据成员具有赋值权限，这一点很重要，因为这种技术仅适用于非只读的属性。要为数据成员或属性赋值，在使用 `new` 关键字时需要省略括号。取而代之的是用花括号括起来的一系列由逗号分隔的键/值对。每个键代表要赋值的数据成员或属性，对应的值则是赋给该数据成员或属性的数据。

代码中另一个值得关注的技术是在传递信息时定义数据句柄：

```
return grouping;
```

在 `AddRoomGrouping()` 的实现中，变量 `grouping` 被赋值为 `RoomGrouping` 的一个实例。`RoomGrouping` 类的声明将其作用域限制在 `LibLightingSystem` 程序集内，而 `LightingController` 的声明是公开的。如果 `AddRoomGrouping()` 方法试图返回一个 `RoomGrouping` 实例，编译器会将其标记为错误，因为作用域不一致。如果我们确实想返回一个 `RoomGrouping` 实例，唯一的解决方案是将 `RoomGrouping` 声明为公开的。然而，这种声明更改是错误的解决方案，因为 `RoomGrouping` 是一个没有声明方法（除了基类方法）且具有公开数据成员的类。`RoomGrouping` 有特定的用途，不应被共享。

因此，我们需要一个不同的解决方案。我们可以向 `RoomGrouping` 声明中添加一个计数器数据成员，并返回一个 `int` 值，该值指示我们在列表中引用的 `RoomGrouping` 实例。然而，这需要在某处访问列表，并且我们需要遍历列表以找到相应的 `RoomGrouping` 实例。

解决方案是将方法声明为返回 `object` 类型。当你使用 `object` 时，你是在定义该方法返回一个对象实例。你可能知道也可能不知道实例的类型，而在 `AddRoomGrouping()` 的情况下，你并不知道。但这没关系，因为作为使用者，你会将该实例视为由 `LightingController` 类管理的键。

用技术术语来说，这个对象实例是一个*句柄*，它被传递给其他知道如何处理它的组件。在这个例子中，这意味着将句柄交给 `LightingController`，因为它知道该句柄是 `RoomGrouping` 的一个实例。

> **注意：** 句柄在 C 语言编程时代非常流行，被视为指向内存的指针。调用者不知道指针指向什么，但在与 API 交互时会一直使用它。如今，由于我们有了对象、.NET 泛型和其他编程结构，句柄的重要性有所降低。然而，有时句柄非常有用。它们可以帮助你避免暴露 API 的内部状态，并且你无需维护一个用于监视哪些对象被引用的对象层次结构。

## 查找房间分组

当添加了多个房间分组后，你将希望能够根据特定描述找到某个房间分组。由于房间分组是一个双向链表，我们需要遍历该列表，如下所示（添加到 `LightingController` 中）：

```
public object FindRoomGrouping(string description) {
    RoomGrouping curr = _roomGroupings.Next as RoomGrouping;
    while (curr != null) {
        if (curr.Description.CompareTo(description) == 0) {
            return curr;
        }
        curr = curr.Next as RoomGrouping;
    }
    return null;
}
```



迭代过程与之前“使用链表存储集合”一节中展示的代码类似。唯一的区别在于，`curr`变量的类型是`RoomGrouping`，并且由于`Next`的类型是`BaseLinkedList`，因此需要进行类型转换。然后执行迭代（使用`while`循环）；每次迭代将`curr.Description`与参数`description`进行比较。

如果找到对象，则返回该`RoomGrouping`的句柄；如果未找到，则返回`null`，表示未找到该`RoomGrouping`。

该方法的使用方式如下：

`object foundHandle = controller.FindRoomGrouping("description");`

然而，房间分组的链表是一个可以像数组一样访问的集合。C# 提供了相应的构造，使得可以将`LightingController`类转换为具有数组功能的类。`LightingController`中的以下方法声明了类似数组的功能，这被称为*索引器*：

```
public object this[string description] {
    get {
        return FindRoomGrouping(description);
    }
}
```

C# 索引器的定义类似于属性，不同之处在于属性标识符是`this`，并且后面跟着一组包含数组参数的方括号。索引器的返回类型是`this`关键字之前的标识符。在示例中，索引器只定义了`get`部分——因此，该索引器是只读的。你可以像这样使用此索引器：

`object foundHandle = controller["description"];`

因此，索引器使你能够定义不需要基于数字的数组访问。

> **注意** 索引器是基于实用性的，最好添加到管理集合的类中。对于管理房间分组集合的`LightingController`而言，使用索引器是合适的。

要查找特定的房间分组，你可以使用`LightingController`的方法或索引器。然而，有时用户想知道哪些房间分组是可用的。你可以像以下代码那样定义一个带有数值参数的索引器，并遍历各个元素：

```
public string this[int index] {
    get { }
}
```

之前的索引器示例和`FindRoomGrouping()`方法返回了一个对象句柄。然而，这个索引器示例返回了一个字符串。当你遍历房间分组时，你不需要句柄，因为你不知道句柄代表什么。如果你调用`FindRoomGrouping()`方法并基于描述进行搜索，返回的句柄会与描述进行交叉引用。如果你使用数值索引器进行遍历，返回的对象句柄对你来说毫无意义——除了与特定索引关联之外。你真正想知道的是可用的描述，因此数值索引器将返回一个字符串，该字符串与房间分组描述进行交叉引用。

> **注意** 一个类型可以有多个索引器定义，但每个索引器定义必须具有不同的数组参数。

假设我们实现一个数值索引器。要遍历各个房间分组，我们需要使用以下代码：

```
for(int c1 = 0; c1 < controller.Length; c1 ++) {
    string description = controller[c1];
}
```

这段迭代代码是可以接受的，实际上也是我们可以使用的，但它需要向`LightingController`类添加`Length`属性。另一种方法是使用`foreach`：

```
foreach(string description in controller.RoomGroupingIterator()) {
    // Do something with the description
}
```

`foreach`语法更简单。我们丢失了哪个偏移量对应哪个描述的信息，但这并不重要，因为这些信息是无用的。请记住，我们处理的是一个可以随意改变顺序的链表。因此，拥有一个数字标识符是完全没有意义的。找到房间分组的唯一可靠方法是知道其描述，或者持有该集合的特定索引。

> **注意** 除非你绝对确定正在操作的集合不会移动元素，否则将索引作为对象的唯一描述符可能是危险的，并且可能破坏应用程序的状态。在本章中，我已经说明了另外两种可用于引用特定对象的技术：句柄和索引器。

`LightingController`类没有内置的`foreach`功能。这就是我们使用`yield`关键字的原因，它是一个强大的构造，用于为类型添加`foreach`支持。以下是使用`yield`关键字实现迭代器的代码（你还需要在`LightingController`文件的顶部添加`using System.Collections;`以访问`IEnumerable`接口）：

```
public IEnumerable RoomGroupingIterator() {
    RoomGrouping curr = _roomGroupings.Next as RoomGrouping;
    while (curr != null) {
        yield return curr.Description;
        curr = curr.Next as RoomGrouping;
    }
}
```

该迭代器使用`curr`变量创建了另一个`while`循环，但神奇之处在于加粗的代码。`yield`关键字与`return`关键字结合使用。不要将`return`关键字视为退出函数，而应将`yield/return`组合视为一种进行消息传递的方式。

`yield`关键字似乎让一些开发者感到困惑。理解它的最简单方法是探索它如何与`foreach`关键字协同工作：

1.  代码遇到`foreach`语句，并建立一个正在迭代元素集合的上下文。该上下文涉及检索一个集合并为单个元素分配空间。
2.  代码调用集合迭代器，在示例中这意味着调用`RoomGroupingIterator()`方法。
3.  `RoomGroupingIterator()`将`curr`变量赋值为房间分组双向链表的头节点。
4.  只要`curr`不等于`null`，就执行循环。
5.  代码遇到`yield return`语句，该语句获取`return`关键字之后的结果，并将其存储在单个元素的空间中（步骤 1）。
6.  代码在迭代器中创建一个最后执行代码的书签，并跳转回`foreach`语句。
7.  `foreach`语句继续执行代码，在示例中即注释`// Do something with description`。
8.  当`foreach`尝试下一次迭代时，会检索之前的书签，并立即执行书签之后的代码。这导致`RoomGroupingIterator()`方法中的代码`curr = curr.Next as RoomGrouping`被执行。
9.  循环继续，重复执行步骤 4 到 9，直到`curr`为`null`。
10. 当`curr`为`null`时，迭代器退出，导致`foreach`循环退出。

难以理解的部分是`yield return`导致退出然后恢复执行的机制。程序员不习惯可以跳入和跳出方法并恢复执行的想法。请记住，这仅在`foreach`和`yield return`组合的上下文中有效。在 C#中没有其他情况会这样工作，它之所以在这里有效，是因为 C#使用了书签机制。

该示例在循环的上下文中说明了`yield`，但循环并非必需。以下代码是一个包含三个数字（1、2 和 3）的集合：

```
public IEnumerable NumberIterator() {
    yield return 1;
    yield return 2;
    yield return 3;
}
```

**为什么要学习索引器和`yield`？**



