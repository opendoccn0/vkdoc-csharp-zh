# C# 迭代结构

所有编程语言都提供了在满足终止条件前重复执行代码块的方法。无论你过去使用过哪种语言，我猜想 C# 的迭代语句应该不会让你感到太陌生，也无需过多解释。C# 提供了以下四种迭代结构：

- `for` 循环
- `foreach/in` 循环
- `while` 循环
- `do/while` 循环

让我们通过一个名为 `IterationsAndDecisions` 的新控制台应用程序项目，快速逐一了解每种循环结构。

![Image](img/image01664.jpeg)

**注意** 我将保持本章最后这一部分简短而切题，因为我假设你已经在当前使用的编程语言中积累了使用类似关键字（`if`、`for`、`switch` 等）的经验。如果你需要更多信息，请在 .NET Framework 4.6 SDK 文档中查找“迭代语句（C# 参考）”、“跳转语句（C# 参考）”和“选择语句（C# 参考）”等主题。

## `for` 循环

当你需要固定次数地迭代一段代码时，`for` 语句提供了很大的灵活性。本质上，你可以指定代码块重复的次数以及终止条件。这里有一个语法示例，无需赘述：

```csharp
// 一个基本的 for 循环。
static void ForLoopExample()
{
  // 注意！"i" 仅在 for 循环的作用域内可见。
  for(int i = 0; i < 4; i++)
  {
    Console.WriteLine("Number is: {0} ", i);
  }
  // 此处 "i" 不可见。
}
```

在构建 C# `for` 语句时，你在 C、C++ 和 Java 中使用的所有技巧仍然适用。你可以创建复杂的终止条件、构建无限循环、反向循环（通过 `--` 运算符），以及使用 `goto`、`continue` 和 `break` 跳转关键字。

## `foreach` 循环

C# `foreach` 关键字允许你遍历容器中的所有项，而无需测试上限。然而，与 `for` 循环不同，`foreach` 循环只能以线性（n+1）方式遍历容器（因此，你不能向后遍历容器、跳过每隔一个元素等）。

但是，当你只需要逐项遍历集合时，`foreach` 循环是完美的选择。以下是两个使用 `foreach` 的示例——一个用于遍历字符串数组，另一个用于遍历整数数组。请注意，`in` 关键字之前的数据类型表示容器中数据的类型。

```csharp
// 使用 foreach 迭代数组项。
static void ForEachLoopExample()
{
  string[] carTypes = {"Ford", "BMW", "Yugo", "Honda" };
  foreach (string c in carTypes)
    Console.WriteLine(c);

  int[] myInts = { 10, 20, 30, 40 };
  foreach (int i in myInts)
    Console.WriteLine(i);
}
```

`in` 关键字之后的项可以是一个简单数组（如这里所示），或者更具体地说，可以是任何实现了 `IEnumerable` 接口的类。正如你将在第 9 章中看到的，.NET 基类库提供了许多集合，这些集合包含了常见抽象数据类型（ADT）的实现。这些项中的任何一个（例如泛型 `List<T>`）都可以在 `foreach` 循环中使用。

### 在 `foreach` 结构中使用隐式类型

在 `foreach` 循环结构中使用隐式类型也是可能的。正如你所期望的，编译器会正确地推断出正确的“类型类型”。回想一下本章前面展示的 LINQ 示例方法。鉴于你不知道 `subset` 变量的确切底层数据类型，你可以使用隐式类型来遍历结果集。

```csharp
static void LinqQueryOverInts()
{
  int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };

  // LINQ 查询！
  var subset = from i in numbers where i < 10 select i;
  Console.Write("Values in subset: ");

  foreach (var i in subset)
  {
    Console.Write("{0} ", i);
  }
}
```

## `while` 和 `do/while` 循环结构

当你希望执行一组语句直到达到某个终止条件时，`while` 循环结构非常有用。在 `while` 循环的作用域内，你需要确保这个终止事件确实被建立；否则，你将陷入无限循环。在以下示例中，消息 `"In while loop"` 将持续打印，直到用户在命令提示符下输入 `yes` 终止循环：

```csharp
static void WhileLoopExample()
{
  string userIsDone = "";

  // 测试字符串的小写副本。
  while(userIsDone.ToLower() != "yes")
  {
    Console.WriteLine("In while loop");
    Console.Write("Are you done? [yes] [no]: ");
    userIsDone = Console.ReadLine();
  }
}
```

与 `while` 循环密切相关的是 `do`/`while` 语句。与简单的 `while` 循环一样，`do`/`while` 用于需要执行某个不确定次数的操作时。不同之处在于，`do`/`while` 循环保证至少执行一次相应的代码块。相比之下，如果终止条件从一开始就为假，简单的 `while` 循环可能永远不会执行。

```csharp
static void DoWhileLoopExample()
{
  string userIsDone = "";

  do
  {
    Console.WriteLine("In do/while loop");
    Console.Write("Are you done? [yes] [no]: ");
    userIsDone = Console.ReadLine();
  }while(userIsDone.ToLower() != "yes"); // 注意分号！
}
```

## 决策结构与关系/相等运算符

现在你可以迭代一组语句了，下一个相关的概念是如何控制程序的执行流程。C# 定义了两种简单的结构，用于根据各种情况改变程序流程。

- `if/else` 语句
- `switch` 语句

### `if/else` 语句

首先是 `if`/`else` 语句。与 C 和 C++ 不同，C# 中的 `if`/`else` 语句仅对布尔表达式进行操作，而不是对诸如 `-1` 或 `0` 之类的临时值进行操作。

#### 相等和关系运算符

C# `if`/`else` 语句通常涉及使用表 3-7 中所示的 C# 运算符来获取字面布尔值。

**表 3-7.** *C# 关系和相等运算符*

| C# 相等/关系运算符 | 示例用法 | 含义 |
| --- | --- | --- |
| `==` | `if(age == 30)` | 仅当每个表达式相同时返回 `true` |
| `!=` | `if("Foo" != myStr)` | 仅当每个表达式不同时返回 `true` |
| `<` | `if(bonus < 2000)` | 如果表达式 A（`bonus`）小于、大于、小于等于或大于等于表达式 B（`2000`），则返回 `true` |
| `>` | `if(bonus > 2000)` |  |
| `<=` | `if(bonus <= 2000)` |  |
| `>=` | `if(bonus >= 2000)` |  |

再次提醒，C 和 C++ 程序员需要注意，在 C# 中，测试条件值是否不等于零的老技巧将不起作用。假设你想检查正在处理的 `string` 长度是否大于零个字符。你可能会倾向于这样写：

```csharp
static void IfElseExample()
{
  // 这是非法的，因为 Length 返回 int，而不是 bool。
  string stringData = "My textual data";
  if(stringData.Length)
  {
    Console.WriteLine("string is greater than 0 characters");
  }
}
```

如果你想使用 `String.Length` 属性来确定真或假，你需要修改条件表达式以使其解析为布尔值。

```csharp
// 合法，因为这会解析为 true 或 false。
if(stringData.Length > 0)
{
  Console.WriteLine("string is greater than 0 characters");
}
```

#### 条件运算符

`if` 语句也可以由复杂的表达式组成，并且可以包含 `else` 语句来执行更复杂的测试。其语法与 C(++) 和 Java 相同。为了构建复杂的表达式，C# 提供了一组预期的条件逻辑运算符，如表 3-8 所示。

### 表 3-8. C# 条件运算符

| 运算符 | 示例 | 实际含义 |
| --- | --- | --- |
| `&&` | `if(age == 30 && name == "Fred")` | 与运算符。如果所有表达式均为 `true`，则返回 `true`。 |
| `\|\|` | `if(age == 30 \|\| name == "Fred")` | 或运算符。如果至少有一个表达式为 `true`，则返回 `true`。 |
| `!` | `if(!myBool)` | 非运算符。如果值为 `false` 则返回 `true`，如果值为 `true` 则返回 `false`。 |

![Image](img/image01664.jpeg) **注意** `&&` 和 `||` 运算符在必要时都会进行“短路”求值。这意味着，当一个复杂表达式被确定为 `false` 后，将不再检查剩余的子表达式。如果你无论如何都需要测试所有表达式，可以使用相关的 `&` 和 `|` 运算符。

## switch 语句

C# 提供的另一种简单选择结构是 `switch` 语句。与其他基于 C 的语言一样，`switch` 语句允许你根据一组预定义的选择来处理程序流程。例如，下面的 `Main()` 逻辑会根据两种可能的选择之一打印特定的字符串消息（`default` 分支用于处理无效选择）。

```
// 根据数值进行切换。
static void SwitchExample()
{
  Console.WriteLine("1 [C#], 2 [VB]");
  Console.Write("请选择你偏好的语言：");

  string langChoice = Console.ReadLine();
  int n = int.Parse(langChoice);

  switch (n)
  {
    case 1:
      Console.WriteLine("好选择，C# 是一门优秀的语言。");
      break;
    case 2:
      Console.WriteLine("VB：面向对象、多线程等等！");
      break;
    default:
      Console.WriteLine("嗯……祝你好运！");
      break;
  }
}
```

![Image](img/image01664.jpeg) **注意** C# 要求每个包含可执行语句的 `case`（包括 `default`）都必须有一个终止性的 `break` 或 `goto`，以避免“穿透”到下一个分支。

C# `switch` 语句的一个优秀特性是，除了数值数据外，你还可以对 `string` 数据进行求值。下面是一个更新后的 `switch` 语句，正是实现了这一功能（注意，使用这种方法无需将用户数据解析为数值）：

```
static void SwitchOnStringExample()
{
  Console.WriteLine("C# 或 VB");
  Console.Write("请选择你偏好的语言：");

  string langChoice = Console.ReadLine();
  switch (langChoice)
  {
    case "C#":
      Console.WriteLine("好选择，C# 是一门优秀的语言。");
      break;
    case "VB":
      Console.WriteLine("VB：面向对象、多线程等等！");
      break;
    default:
      Console.WriteLine("嗯……祝你好运！");
      break;
  }
}
```

还可以对枚举数据类型进行切换。正如你将在第 4 章中看到的，C# 的 `enum` 关键字允许你定义一组自定义的名称-值对。为了让你先睹为快，请考虑下面的最后一个辅助函数，它对 `System.DayOfWeek` 枚举执行了 `switch` 测试。你会注意到一些我尚未讲解的语法，但请将重点放在对 `enum` 本身进行切换的问题上；缺失的部分将在后续章节中补充完整。

```
static void SwitchOnEnumExample()
{
  Console.Write("请输入你最喜欢的一周中的某一天：");
  DayOfWeek favDay;

  try
  {
    favDay = (DayOfWeek)Enum.Parse(typeof(DayOfWeek), Console.ReadLine());
  }
  catch (Exception)
  {
    Console.WriteLine("输入错误！");
    return;
  }

  switch (favDay)
  {
    case DayOfWeek.Friday:
      Console.WriteLine("是的，星期五最棒了！");
      break;
    case DayOfWeek.Monday:
      Console.WriteLine("又是一天，又是一块钱");
      break;
    case DayOfWeek.Saturday:
      Console.WriteLine("确实是美好的一天。");
      break;
    case DayOfWeek.Sunday:
      Console.WriteLine("橄榄球！！");
      break;
    case DayOfWeek.Thursday:
      Console.WriteLine("快到星期五了……");
      break;
    case DayOfWeek.Tuesday:
      Console.WriteLine("至少不是星期一");
      break;
    case DayOfWeek.Wednesday:
      Console.WriteLine("美好的一天。");
      break;
  }
}
```

![Image](img/image01664.jpeg) **源代码** `IterationsAndDecisions` 项目位于 `第 3 章` 子目录中。

## 本章小结

本章的目标是让你了解 C# 编程语言的众多核心方面。你检查了任何你可能感兴趣构建的应用程序中常见的构造。在检查了应用程序对象的作用之后，你了解到每个 C# 可执行程序都必须有一个定义了 `Main()` 方法的类型，该方法作为程序的入口点。在 `Main()` 的作用域内，你通常会创建任意数量的对象，这些对象协同工作，为你的应用程序注入生命。

接下来，你深入研究了 C# 内置数据类型的细节，并了解到每个数据类型关键字（例如 `int`）实际上都是 `System` 命名空间中一个完整类型（此处为 `System.Int32`）的简写符号。因此，每个 C# 数据类型都有许多内置成员。同样，你还了解了*扩宽转换*和*缩窄转换*的作用，以及 `checked` 和 `unchecked` 关键字的作用。

本章最后介绍了使用 `var` 关键字进行隐式类型化的作用。正如所讨论的，隐式类型化最有用的地方是在使用 LINQ 编程模型时。最后，你快速了解了 C# 支持的各种迭代和决策构造。

既然你已经了解了基本要素，下一章（第 4 章）将完成你对核心语言特性的考察。之后，你将做好充分准备，从第 5 章开始学习 C# 的面向对象特性。