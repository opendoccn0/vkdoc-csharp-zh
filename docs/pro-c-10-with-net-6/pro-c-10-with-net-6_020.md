# 集合与泛型

## 后进先出列表

`IEnumerable<T>`

`System.Collections.Generic`命名空间还定义了许多辅助类和结构，它们与特定容器协同工作。例如，`LinkedListNode<T>`类型表示泛型`LinkedList<T>`中的一个节点，当尝试使用不存在的键从容器中获取项时会引发`KeyNotFoundException`异常，等等。请务必查阅.NET Core 文档以了解`System.Collections.Generic`命名空间的完整细节。

无论如何，你的下一个任务是学习如何使用其中一些泛型集合类。不过在此之前，请允许我说明一种 C#语言特性（首次引入于.NET 3.5），它简化了向泛型（和非泛型）集合容器填充数据的方式。

## 理解集合初始化语法

在第 4 章中，你学习了*对象初始化语法*，它允许你在构造时设置新变量的属性。与此密切相关的是*集合初始化语法*。这个 C#语言特性使得你可以使用与填充基本数组类似的语法来填充许多容器（如`ArrayList`或`List<T>`）。创建一个名为`FunWithCollectionInitialization`的新.NET Core 控制台应用程序。清除`Program.cs`中生成的代码，并添加以下`using`语句：

```csharp
using System.Collections;
using System.Drawing;
```

> **注意**：你只能将集合初始化语法应用于支持`Add()`方法的类，该方法由`ICollection<T>`/`ICollection`接口形式化定义。

考虑以下示例：

```csharp
// 初始化一个标准数组。
int[] myArrayOfInts = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

// 初始化一个整数的泛型 List<>。
List<int> myGenericList = new List<int> { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

// 用数值数据初始化一个 ArrayList。
ArrayList myList = new ArrayList { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
```

如果你的容器管理的是类或结构的集合，你可以将对象初始化语法与集合初始化语法结合使用，以生成功能性的代码。你可能还记得第 5 章中的`Point`类，它定义了两个名为`X`和`Y`的属性。如果你想构建一个`Point`对象的泛型`List<T>`，可以编写以下代码：

```csharp
List<Point> myListOfPoints = new List<Point>
{
    new Point { X = 2, Y = 2 },
    new Point { X = 3, Y = 3 },
    new Point { X = 4, Y = 4 }
};

foreach (var pt in myListOfPoints)
{
    Console.WriteLine(pt);
}
```

同样，这种语法的好处是为你节省了大量的按键操作。虽然如果你不注意格式，嵌套的花括号可能难以阅读，但想象一下，如果没有集合初始化语法，填充以下`List<Rectangle>`需要多少代码：

```csharp
List<Rectangle> myListOfRects = new List<Rectangle>
{
    new Rectangle {
        Height = 90, Width = 90,
        Location = new Point { X = 10, Y = 10 }},
    new Rectangle {
        Height = 50, Width = 50,
        Location = new Point { X = 2, Y = 2 }},
};

foreach (var r in myListOfRects)
{
    Console.WriteLine(r);
}
```

## 使用`List<T>`类

创建一个名为`FunWithGenericCollections`的新控制台应用程序项目。添加一个名为`Person.cs`的新文件，并添加以下代码（与之前的`Person`类代码相同）：

```csharp
namespace FunWithGenericCollections;

public class Person
{
    public int Age {get; set;}
    public string FirstName {get; set;}
    public string LastName {get; set;}

    public Person(){}

    public Person(string firstName, string lastName, int age)
    {
        Age = age;
        FirstName = firstName;
        LastName = lastName;
    }

    public override string ToString()
    {
        return $"Name: {FirstName} {LastName}, Age: {Age}";
    }
}
```

清除`Program.cs`中生成的代码，并添加以下`using`语句：

```csharp
using FunWithGenericCollections;
```



第一个通用类是你将研究的`List<T>`，本章中你已经见过一两次了。`List<T>`类很可能是你在`System.Collections.Generic`命名空间中最常用的类型，因为它允许你动态调整容器内容的大小。为了说明该类型的基础知识，请思考`Program.cs`文件中的以下方法，该方法利用`List<T>`来操作本章前面展示的一组`Person`对象；你可能还记得这些`Person`对象定义了三个属性（`Age`、`FirstName`和`LastName`）以及一个自定义的`ToString()`实现：

```csharp
static void UseGenericList()
{
    // 创建一个 Person 对象的 List，使用集合/对象初始化语法填充。
    List<Person> people = new List<Person>()
    {
        new Person {FirstName= "Homer", LastName="Simpson", Age=47},
        new Person {FirstName= "Marge", LastName="Simpson", Age=45},
        new Person {FirstName= "Lisa", LastName="Simpson", Age=9},
        new Person {FirstName= "Bart", LastName="Simpson", Age=8}
    };

    // 打印出 List 中的项目数量。
    Console.WriteLine("Items in list: {0}", people.Count);

    // 枚举列表。
    foreach (Person p in people)
    {
        Console.WriteLine(p);
    }

    // 插入一个新的人。
    Console.WriteLine("\n->Inserting new person.");
    people.Insert(2, new Person { FirstName = "Maggie", LastName = "Simpson", Age = 2 });
    Console.WriteLine("Items in list: {0}", people.Count);

    // 将数据复制到一个新数组中。
    Person[] arrayOfPeople = people.ToArray();
    foreach (Person p in arrayOfPeople)
    {
        Console.WriteLine("First Names: {0}", p.FirstName);
    }
}
```

在这里，你使用集合初始化语法来用对象填充你的`List<T>`，这是调用`Add()`多次的简写表示法。在打印出集合中的项目数量（以及枚举每个项目）之后，你调用了`Insert()`。如你所见，`Insert()`允许你在指定索引处向`List<T>`中插入一个新项目。

最后，注意对`ToArray()`方法的调用，它基于原始`List<T>`的内容返回一个`Person`对象数组。从这个数组中，你使用数组的索引器语法再次遍历项目。如果你从顶层语句中调用此方法，你将得到以下输出：

```
***** Fun with Generic Collections *****
Items in list: 4
Name: Homer Simpson, Age: 47
Name: Marge Simpson, Age: 45
Name: Lisa Simpson, Age: 9
Name: Bart Simpson, Age: 8

->Inserting new person.
Items in list: 5
First Names: Homer
First Names: Marge
First Names: Maggie
First Names: Lisa
First Names: Bart
```

`List<T>`类定义了许多其他有趣的成员，因此请务必查阅文档以获取更多信息。接下来，让我们看看更多泛型集合，特别是`Stack<T>`、`Queue<T>`和`SortedSet<T>`。这应该能让你很好地理解如何保存自定义应用程序数据的基本选择。

## 使用`Stack<T>`类

`Stack<T>`类表示一个以后进先出方式维护项目的集合。正如你所料，`Stack<T>`定义了名为`Push()`和`Pop()`的成员，用于将项目放入堆栈或从堆栈中移除。以下方法创建了一个`Person`对象的堆栈：

```csharp
static void UseGenericStack()
{
    Stack<Person> stackOfPeople = new();
    stackOfPeople.Push(new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 });
    stackOfPeople.Push(new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 });
    stackOfPeople.Push(new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 });

    // 现在查看顶部项目，弹出它，然后再查看。
    Console.WriteLine("First person is: {0}", stackOfPeople.Peek());
    Console.WriteLine("Popped off {0}", stackOfPeople.Pop());
    Console.WriteLine("\nFirst person is: {0}", stackOfPeople.Peek());
    Console.WriteLine("Popped off {0}", stackOfPeople.Pop());
    Console.WriteLine("\nFirst person item is: {0}", stackOfPeople.Peek());
    Console.WriteLine("Popped off {0}", stackOfPeople.Pop());

    try
    {
```



`Console.WriteLine("\nFirst person is: {0}", stackOfPeople.Peek());`

`Console.WriteLine("Popped off {0}", stackOfPeople.Pop());`

```
catch (InvalidOperationException ex)
{
    Console.WriteLine("\nError! {0}", ex.Message);
}
```

此处，你构建了一个包含三个人的栈，按名字顺序依次添加：Homer、Marge 和 Lisa。当你查看栈时，始终会先看到顶部的对象；因此，第一次调用 `Peek()` 会显示第三个 `Person` 对象。经过一系列 `Pop()` 和 `Peek()` 调用后，栈最终清空，此时再调用 `Peek()` 和 `Pop()` 会引发系统异常。输出结果如下：

```
***** Fun with Generic Collections *****
First person is: Name: Lisa Simpson, Age: 9
Popped off Name: Lisa Simpson, Age: 9
First person is: Name: Marge Simpson, Age: 45
Popped off Name: Marge Simpson, Age: 45
First person item is: Name: Homer Simpson, Age: 47
Popped off Name: Homer Simpson, Age: 47
Error! Stack empty.
```

## 使用 `Queue<T>` 类

队列是一种确保元素按先进先出顺序访问的容器。遗憾的是，我们人类整天都在排队：银行排队、电影院排队、早上的咖啡馆排队。当你需要模拟一个按先到先服务原则处理项目的场景时，`Queue<T>` 类正好适用。除了支持的接口提供的功能外，`Queue` 还定义了表 10-6 中所示的关键成员。

**表 10-6.** `Queue<T>` 类型的成员

| `Queue<T>` 的选定成员 | 含义 |
| --- | --- |
| `Dequeue()` | 移除并返回 `Queue<T>` 开头的对象 |
| `Enqueue()` | 将对象添加到 `Queue<T>` 的末尾 |
| `Peek()` | 返回 `Queue<T>` 开头的对象但不移除它 |

现在让我们来实践这些方法。你可以再次利用 `Person` 类，构建一个模拟排队等候点咖啡的 `Queue<T>` 对象。

```
static void UseGenericQueue()
{
    // 创建一个包含三个人的队列。
    Queue<Person> peopleQ = new();
    peopleQ.Enqueue(new Person {FirstName= "Homer", LastName="Simpson", Age=47});
    peopleQ.Enqueue(new Person {FirstName= "Marge", LastName="Simpson", Age=45});
    peopleQ.Enqueue(new Person {FirstName= "Lisa", LastName="Simpson", Age=9});

    // 查看队列中的第一个人。
    Console.WriteLine("{0} is first in line!", peopleQ.Peek().FirstName);

    // 从队列中移除每个人。
    GetCoffee(peopleQ.Dequeue());
    GetCoffee(peopleQ.Dequeue());
    GetCoffee(peopleQ.Dequeue());

    // 尝试再次出队？
    try
    {
        GetCoffee(peopleQ.Dequeue());
    }
    catch(InvalidOperationException e)
    {
        Console.WriteLine("Error! {0}", e.Message);
    }

    // 本地辅助函数
    static void GetCoffee(Person p)
    {
        Console.WriteLine("{0} got coffee!", p.FirstName);
    }
}
```

此处，你使用 `Enqueue()` 方法向 `Queue<T>` 类中插入了三个项目。调用 `Peek()` 可以查看（但不移除）队列中的第一个项目。最后，调用 `Dequeue()` 将项目从队列中移除并送入 `GetCoffee()` 辅助函数进行处理。请注意，如果尝试从空队列中移除项目，会引发运行时异常。以下是调用此方法时的输出：

```
***** Fun with Generic Collections *****
Homer is first in line!
Homer got coffee!
Marge got coffee!
Lisa got coffee!
Error! Queue empty.
```

## 使用 `PriorityQueue<TElement, TPriority>` 类（新增于 10）

`PriorityQueue` 在 .NET 6/C# 10 中引入，其工作方式与 `Queue<T>` 类似，区别在于每个入队项目都被赋予一个优先级。当项目出队时，会按从最低到最高的优先级顺序移除。以下将前面的 `Queue` 示例更新为使用 `PriorityQueue`：

```
static void UsePriorityQueue()
{
    Console.WriteLine("* Fun with Generic Priority Queues *\n");
    PriorityQueue<Person, int> peopleQ = new();
```


```csharp
peopleQ.Enqueue(new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 }, 1);
peopleQ.Enqueue(new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 }, 3);
peopleQ.Enqueue(new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 }, 3);
peopleQ.Enqueue(new Person { FirstName = "Bart", LastName = "Simpson", Age = 12 }, 2);
while (peopleQ.Count > 0)
{
    Console.WriteLine(peopleQ.Dequeue().FirstName); //显示 Lisa
    Console.WriteLine(peopleQ.Dequeue().FirstName); //显示 Bart
    Console.WriteLine(peopleQ.Dequeue().FirstName); //显示 Marge 或 Homer
    Console.WriteLine(peopleQ.Dequeue().FirstName); //显示另一个优先级为 3 的项
}
```

如果多个项被设置为当前最低优先级，则出队顺序无法保证。如代码示例所示，第三次调用 `Dequeue()` 将返回 Homer 或 Marge，因为它们都被设置为优先级 3。第四次调用将返回另一个人。如果顺序至关重要，则必须确保每个优先级的取值唯一。

## 使用 `SortedSet<T>` 类

`SortedSet<T>` 类非常有用，因为它能自动确保在插入或移除项时，集合中的项保持排序。但是，你需要通过构造函数参数传入一个实现了泛型 `IComparer<T>` 接口的对象，来告知 `SortedSet<T>` 类你希望*如何*对对象进行排序。

首先创建一个名为 `SortPeopleByAge` 的新类，它实现 `IComparer<T>`，其中 `T` 的类型为 `Person`。回顾一下，该接口定义了一个名为 `Compare()` 的单一方法，你可以在其中编写比较所需的任何逻辑。以下是该类的简单实现：

```csharp
namespace FunWithGenericCollections;

class SortPeopleByAge : IComparer<Person>
{
    public int Compare(Person firstPerson, Person secondPerson)
    {
        if (firstPerson?.Age > secondPerson?.Age)
        {
            return 1;
        }
        if (firstPerson?.Age < secondPerson?.Age)
        {
            return -1;
        }
        return 0;
    }
}
```

现在添加以下新方法，演示如何使用 `SortedSet<Person>`：

```csharp
static void UseSortedSet()
{
    // 创建一些年龄不同的人。
    SortedSet<Person> setOfPeople = new SortedSet<Person>(new SortPeopleByAge())
    {
        new Person {FirstName= "Homer", LastName="Simpson", Age=47},
        new Person {FirstName= "Marge", LastName="Simpson", Age=45},
        new Person {FirstName= "Lisa", LastName="Simpson", Age=9},
        new Person {FirstName= "Bart", LastName="Simpson", Age=8}
    };

    // 注意，这些项是按年龄排序的！
    foreach (Person p in setOfPeople)
    {
        Console.WriteLine(p);
    }
    Console.WriteLine();

    // 添加几个新人，年龄各不相同。
    setOfPeople.Add(new Person { FirstName = "Saku", LastName = "Jones", Age = 1 });
    setOfPeople.Add(new Person { FirstName = "Mikko", LastName = "Jones", Age = 32 });

    // 仍然按年龄排序！
    foreach (Person p in setOfPeople)
    {
        Console.WriteLine(p);
    }
}
```

运行应用程序时，对象的列表现在始终根据 `Age` 属性的值进行排序，无论你插入或移除对象的顺序如何。

```
***** 有趣的泛型集合 *****
姓名: Bart Simpson, 年龄: 8
姓名: Lisa Simpson, 年龄: 9
姓名: Marge Simpson, 年龄: 45
姓名: Homer Simpson, 年龄: 47
姓名: Saku Jones, 年龄: 1
姓名: Bart Simpson, 年龄: 8
姓名: Lisa Simpson, 年龄: 9
姓名: Mikko Jones, 年龄: 32
姓名: Marge Simpson, 年龄: 45
姓名: Homer Simpson, 年龄: 47
```

## 使用 `Dictionary<TKey, TValue>` 类

另一个方便的泛型集合是 `Dictionary<TKey, TValue>` 类型，它允许你保存任意数量的对象，这些对象可以通过唯一键进行引用。因此，与其使用数字标识符从 `List<T>` 中获取项（例如，“给我第二个对象”），不如使用唯一的文本键（例如，“给我键为 Homer 的对象”）。

与其他集合对象一样，你可以通过手动调用泛型 `Add()` 方法来填充 `Dictionary<TKey, TValue>`。但是，你也可以使用集合初始化器来填充 `Dictionary<TKey, TValue>`。



