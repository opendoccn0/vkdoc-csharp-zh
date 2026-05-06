# 第 11 章：高级 C# 语言特性

在本章中，你将通过研究几个更高级的主题来加深对 C# 编程语言的理解。首先，你将学习如何实现和使用*索引器方法*。这种 C# 机制使你能够构建自定义类型，这些类型使用类似数组的语法提供对内部子项的访问。在学习了如何构建索引器方法之后，你将看到如何重载各种运算符（`+`、`-`、`<`、`>` 等），以及如何为你的类型创建自定义显式和隐式转换例程（并且你将了解为什么你可能想要这样做）。

接下来，你将研究与使用以 LINQ 为中心的 API 时特别有用的主题（尽管你可以在 LINQ 上下文之外使用它们）——特别是扩展方法和匿名类型。

最后，你将学习如何创建一个“不安全”的代码上下文来直接操作非托管指针。虽然在 C# 应用程序中使用指针确实是一种不常见的活动，但了解如何操作在某些涉及复杂互操作场景的情况下可能会有所帮助。

##### 理解索引器方法



作为程序员，你一定熟悉使用索引运算符（`[]`）访问简单数组中各个元素的过程。下面是一个示例：

```csharp
// 使用索引运算符遍历传入的命令行参数
for(int i = 0; i < args.Length; i++)
{
   Console.WriteLine("参数: {0}", args[i]);
}

// 声明一个本地整数数组
int[] myInts = { 10, 9, 100, 432, 9874};

// 使用索引运算符访问每个元素
for(int j = 0; j < myInts.Length; j++)
{
   Console.WriteLine("索引 {0} = {1} ", j, myInts[j]);
}

Console.ReadLine();
```

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_11`](https://doi.org/10.1007/978-1-4842-7869-7_11#DOI)

## 第 11 章 ■ 高级 C#语言特性

这段代码绝非什么重大新闻。然而，C#语言提供了设计自定义类和结构的能力，通过定义*索引器方法*，这些类和结构可以像标准数组一样被索引。当你创建自定义集合类（泛型或非泛型）时，这个特性最为有用。

在探讨如何实现自定义索引器之前，我们先通过一个实际案例来了解它。假设你已为第 10 章中开发的`PersonCollection`类型（具体来说是`IssuesWithNonGenericCollections`项目）添加了对索引器方法的支持。虽然你尚未添加索引器，但请观察以下在一个名为`SimpleIndexer`的新控制台应用程序项目中的用法：

```csharp
using System.Data;
using SimpleIndexer;

// 索引器允许你以类似数组的方式访问项。
Console.WriteLine("***** 有趣的索引器 *****\n");

PersonCollection myPeople = new PersonCollection();

// 使用索引器语法添加对象。
myPeople[0] = new Person("Homer", "Simpson", 40);
myPeople[1] = new Person("Marge", "Simpson", 38);
myPeople[2] = new Person("Lisa", "Simpson", 9);
myPeople[3] = new Person("Bart", "Simpson", 7);
myPeople[4] = new Person("Maggie", "Simpson", 2);

// 现在使用索引器获取并显示每个项。
for (int i = 0; i < myPeople.Count; i++)
{
   Console.WriteLine("人员编号: {0}", i);
   Console.WriteLine("姓名: {0} {1}",
     myPeople[i].FirstName, myPeople[i].LastName);
   Console.WriteLine("年龄: {0}", myPeople[i].Age);
   Console.WriteLine();
}
```

如你所见，索引器允许你像操作标准数组一样操作子对象的内部集合。现在关键问题来了：如何配置`PersonCollection`类（或任何自定义类或结构）来支持此功能？索引器表现为一种略微修改过的 C#属性定义。在其最简单的形式中，索引器使用`this[]`语法创建。以下是`PersonCollection`类所需的更新：

```csharp
using System.Collections;
namespace SimpleIndexer;

// 将索引器添加到现有类定义中。
public class PersonCollection : IEnumerable
{
    private ArrayList arPeople = new ArrayList();
    ...
    // 此类的自定义索引器。
    public Person this[int index]
    {
        get => (Person)arPeople[index];
        set => arPeople.Insert(index, value);
    }
}
```

除了使用带方括号的`this`关键字外，索引器看起来与任何其他 C#属性声明无异。例如，`get`作用域的作用是向调用者返回正确的对象。在这里，你通过将请求委托给`ArrayList`对象的索引器来实现这一点，因为该类也支持索引器。`set`作用域负责添加新的`Person`对象；这是通过调用`ArrayList`的`Insert()`方法实现的。

索引器是另一种形式的语法糖，因为此功能也可以使用“普通”公共方法（如`AddPerson()`或`GetPerson()`）来实现。然而，当你在自定义集合类型上支持索引器方法时，它们能很好地融入.NET 基类库的体系结构中。在构建自定义集合时，创建索引器方法是非常常见的做法。



