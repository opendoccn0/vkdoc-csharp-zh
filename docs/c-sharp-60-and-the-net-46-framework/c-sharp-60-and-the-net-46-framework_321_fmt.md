# 类型转换与运行时类型检查

然而，你会收到一个运行时错误，或者更正式地说，一个`运行时异常`。第 7 章将详细讨论结构化异常处理的全部细节；不过，值得在此指出的是，当你执行显式转换时，可以使用`try`和`catch`关键字来捕获无效转换的可能性（同样，完整细节请参见第 7 章）。

```csharp
// 捕获可能的无效转换。
object frank = new Manager();
Hexagon hex;
try
{
  hex = (Hexagon)frank;
}
catch (InvalidCastException ex)
{
  Console.WriteLine(ex.Message);
}
```

显然这是一个人为设计的例子；在这种情况下，你绝不会费心在这些类型之间进行转换。然而，假设你有一个`System.Object`类型的数组，其中只有少数几个包含`Employee`兼容的对象。在这种情况下，你希望首先确定数组中的某个项是否兼容，如果兼容，再执行转换。

C# 提供了`as`关键字，用于在运行时快速判断给定类型是否与另一个类型兼容。当你使用`as`关键字时，可以通过检查`null`返回值来确定兼容性。请考虑以下示例：

```csharp
// 使用"as"测试兼容性。
object[] things = new object[4];
things[0] = new Hexagon();
things[1] = false;
things[2] = new Manager();
things[3] = "Last thing";

foreach (object item in things)
{
  Hexagon h = item as Hexagon;
  if (h == null)
    Console.WriteLine("Item is not a hexagon");
  else
  {
    h.Draw();
  }
}
```

在这里，你遍历对象数组中的每个项，检查每个项是否与`Hexagon`类兼容。如果（且仅当！）你找到一个`Hexagon`兼容的对象，就调用`Draw()`方法。否则，你只需报告该项不兼容。

## C# 的`is`关键字

除了`as`关键字之外，C# 语言还提供了`is`关键字来确定两个项是否兼容。然而，与`as`关键字不同，`is`关键字在类型不兼容时返回`false`，而不是`null`引用。换句话说，`is`关键字不执行任何类型的转换；它只检查兼容性。如果项兼容，你可以随后执行安全的转换。

目前，`GivePromotion()`方法被设计为接受任何可能派生自`Employee`的类型。请考虑以下更新，它现在会检查你传入的到底是哪种“员工类型”：

```csharp
static void GivePromotion(Employee emp)
{
  Console.WriteLine("{0} was promoted!", emp.Name);

  if (emp is SalesPerson)
  {
    Console.WriteLine("{0} made {1} sale(s)!", emp.Name,
      ((SalesPerson)emp).SalesNumber);
    Console.WriteLine();
  }
  if (emp is Manager)
  {
    Console.WriteLine("{0} had {1} stock options...", emp.Name,
      ((Manager)emp).StockOptions);
    Console.WriteLine();
  }
}
```

在这里，你正在执行运行时检查，以确定传入的基类引用在内存中实际指向什么。在确定你接收到的是`SalesPerson`还是`Manager`类型后，你可以执行显式转换以访问该类的专用成员。还要注意，你不需要将转换操作包装在`try`/`catch`结构中，因为你知道，根据你的条件检查，如果你进入任何一个`if`作用域，转换都是安全的。

## 主父类：`System.Object`

为了结束本章，我想详细讨论一下 .NET 平台中的主父类：`Object`。在阅读上一节时，你可能已经注意到，你的层次结构中的基类（`Car`、`Shape`、`Employee`）从未显式指定它们的父类。

```csharp
// 谁是 Car 的父类？
class Car
{...}
```

在 .NET 世界中，每个类型最终都派生自一个名为`System.Object`的基类，该基类可以用 C# 的`object`关键字（小写 *o*）表示。`Object`类为框架中的每个类型定义了一组公共成员。事实上，当你构建一个没有显式定义其父类的类时，编译器会自动让你的类型派生自`Object`。如果你想明确你的意图，你可以自由地定义派生自`Object`的类，如下所示（不过同样，没有必要这样做）：

```csharp
// 这里我们显式地从 System.Object 派生。
class Car : object
{...}
```

像任何类一样，`System.Object`定义了一组成员。在以下正式的 C# 定义中，请注意其中一些项被声明为`virtual`，这指定了给定成员可以被子类重写，而其他项则被标记为`static`（因此是在类级别上调用的）：

```csharp
public class Object
{
  // 虚成员。
  public virtual bool Equals(object obj);
  protected virtual void Finalize();
  public virtual int GetHashCode();
  public virtual string ToString();

  // 实例级、非虚成员。
  public Type GetType();
  protected object MemberwiseClone();

  // 静态成员。
  public static bool Equals(object objA, object objB);
  public static bool ReferenceEquals(object objA, object objB);
}
```

表 6-1 提供了你可能最常用的一些方法所提供功能的简要说明。

表 6-1. `System.Object`的核心成员

| Object 类的实例方法 | 含义 |
| --- | --- |
| `Equals()` | 默认情况下，此方法仅在所比较的项引用内存中的同一项时返回`true`。因此，`Equals()`用于比较对象引用，而不是对象的状态。通常，此方法被重写为仅当所比较的对象具有相同的内部状态值（即基于值的语义）时才返回`true`。 |
|  | 请注意，如果你重写了`Equals()`，你也应该重写`GetHashCode()`，因为这些方法被`Hashtable`类型内部用于从容器中检索子对象。 |
|  | 另外，从第 4 章回顾一下，`ValueType`类为所有结构重写了此方法，因此它们可以处理基于值的比较。 |
| `Finalize()` | 目前，你可以理解此方法（当被重写时）在对象被销毁之前被调用，以释放任何已分配的资源。我将在第 9 章中更多地讨论 CLR 垃圾回收服务。 |
| `GetHashCode()` | 此方法返回一个标识特定对象实例的`int`。 |
| `ToString()` | 此方法返回此对象的字符串表示形式，使用`<命名空间>.<类型名称>`格式（称为*完全限定名称*）。子类通常会重写此方法，以返回表示对象内部状态的名称/值对的标记化字符串，而不是其完全限定名称。 |
| `GetType()` | 此方法返回一个`Type`对象，该对象完整描述了你当前引用的对象。简而言之，这是一个所有对象都可用的运行时类型标识（RTTI）方法（在第 15 章中更详细地讨论）。 |
| `MemberwiseClone()` | 此方法用于返回当前对象的逐成员副本，通常在克隆对象时使用（参见第 8 章）。 |

为了说明`Object`基类提供的一些默认行为，创建一个名为`ObjectOverrides`的最终 C# 控制台应用程序项目。插入一个新的 C# 类类型，其中包含一个名为`Person`的类型的以下空类定义：

```csharp
// 记住！Person 扩展了 Object。
class Person {}
```

现在，更新你的`Main()`方法以与`System.Object`的继承成员进行交互，如下所示：

# 覆盖 System.Object 的方法

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** 玩转 System.Object *****\n");
    Person p1 = new Person();

    // 使用 System.Object 的继承成员。
    Console.WriteLine("ToString: {0}", p1.ToString());
    Console.WriteLine("哈希码: {0}", p1.GetHashCode());
    Console.WriteLine("类型: {0}", p1.GetType());

    // 创建指向 p1 的其他引用。
    Person p2 = p1;
    object o = p2;
    // 这些引用是否指向内存中的同一个对象？
    if (o.Equals(p1) && p2.Equals(o))
    {
      Console.WriteLine("同一实例！");
    }
    Console.ReadLine();
  }
}
```

以下是当前 `Main()` 方法的输出：

```
***** 玩转 System.Object *****

ToString: ObjectOverrides.Person
哈希码: 46104728
类型: ObjectOverrides.Person
同一实例！
```

首先，请注意 `ToString()` 的默认实现返回当前类型的完全限定名称（`ObjectOverrides.Person`）。正如你稍后在第 14 章中学习构建自定义命名空间时所看到的，每个 C# 项目都定义了一个“根命名空间”，其名称与项目本身相同。这里，你创建了一个名为 `ObjectOverrides` 的项目；因此，`Person` 类型和 `Program` 类都被放置在了 `ObjectOverrides` 命名空间中。

`Equals()` 的默认行为是测试两个变量是否指向内存中的同一个对象。这里，你创建了一个名为 `p1` 的新 `Person` 变量。此时，一个新的 `Person` 对象被放置在托管堆上。`p2` 也是 `Person` 类型。然而，你并没有创建一个*新*实例，而是将这个变量赋值为引用 `p1`。因此，`p1` 和 `p2` 都指向内存中的同一个对象，变量 `o`（类型为 `object`，为了保险起见也加入了进来）也是如此。由于 `p1`、`p2` 和 `o` 都指向同一个内存位置，相等性测试成功。

尽管 `System.Object` 的默认行为在许多情况下都能满足需求，但自定义类型覆盖这些继承方法中的一部分也是相当常见的。为了说明这一点，更新 `Person` 类以支持一些表示个人名字、姓氏和年龄的属性，每个属性都可以通过自定义构造函数设置。

```csharp
// 记住！Person 继承自 Object。
class Person
{
  public string FirstName { get; set; } = "";
  public string LastName { get; set; } = "";
  public int Age { get; set; }

  public Person(string fName, string lName, int personAge)
  {
    FirstName = fName;
    LastName = lName;
    Age = personAge;
  }
  public Person(){}
}
```

## 覆盖 `System.Object.ToString()`

你创建的许多类（和结构体）都可以通过覆盖 `ToString()` 来返回一个表示类型当前状态的字符串文本，从而受益。这对于调试（以及其他原因）非常有用。如何构建这个字符串是个人的选择；不过，推荐的方法是用分号分隔每个名称-值对，并将整个字符串用方括号括起来（.NET 基类库中的许多类型都遵循这种方法）。考虑以下为你的 `Person` 类覆盖的 `ToString()`：

```csharp
public override string ToString()
{
  string myState;
  myState = string.Format("[名字: {0}; 姓氏: {1}; 年龄: {2}]",
    FirstName, LastName, Age);
  return myState;
}
```

鉴于 `Person` 类只有三个状态数据，这个 `ToString()` 的实现相当直接。但是，始终要记住，一个正确的 `ToString()` 覆盖还应该考虑*继承链上游*定义的任何数据。

当你为一个扩展了自定义基类的类覆盖 `ToString()` 时，首要任务是使用 `base` 关键字从父类获取 `ToString()` 值。获取父类的字符串数据后，你可以追加派生类的自定义信息。

## 覆盖 `System.Object.Equals()`

让我们也覆盖 `Object.Equals()` 的行为，使其基于值语义工作。回想一下，默认情况下，`Equals()` 仅当被比较的两个对象引用内存中的同一个对象实例时才返回 `true`。对于 `Person` 类，如果被比较的两个变量包含相同的状态值（例如，名字、姓氏和年龄），实现 `Equals()` 返回 `true` 可能会很有用。

首先，请注意 `Equals()` 方法的传入参数是一个通用的 `System.Object`。鉴于此，你的首要任务是确保调用者确实传入了一个 `Person` 对象，并且作为额外的安全措施，确保传入的参数不是 `null` 引用。

在确定调用者传入了一个已分配的 `Person` 之后，实现 `Equals()` 的一种方法是将传入对象的数据与当前对象的数据进行逐字段比较。

```csharp
public override bool Equals(object obj)
{
  if (obj is Person && obj != null)
  {
    Person temp;
    temp = (Person)obj;
    if (temp.FirstName == this.FirstName
      && temp.LastName == this.LastName
      && temp.Age == this.Age)
    {
     return true;
    }
    else
    {
      return false;
    }
  }
  return false;
}
```

这里，你正在将传入对象的值与你的内部值进行比较（注意使用了 `this` 关键字）。如果两者的姓名和年龄相同，那么你就有了两个具有相同状态数据的对象，因此返回 `true`。任何其他可能性都会导致返回 `false`。

虽然这种方法确实有效，但你可以想象，对于可能包含数十个数据字段的非平凡类型，实现自定义 `Equals()` 方法的工作量会有多大。一个常见的捷径是利用你自己实现的 `ToString()`。如果一个类有一个整洁且恰当的 `ToString()` 实现，它考虑了继承链上的所有字段数据，那么你可以简单地比较对象的字符串数据。

```csharp
public override bool Equals(object obj)
{
  // 不再需要将 "obj" 转换为 Person，
  // 因为所有对象都有 ToString() 方法。
  return obj.ToString() == this.ToString();
}
```

请注意，在这种情况下，你不再需要检查传入参数是否为正确的类型（在此示例中为 `Person`），因为 .NET 中的一切对象都支持 `ToString()` 方法。更好的是，你不再需要逐属性进行相等性检查，因为你只是简单地测试 `ToString()` 返回的值。

## 覆盖 `System.Object.GetHashCode()`

当一个类覆盖了 `Equals()` 方法时，你也应该覆盖 `GetHashCode()` 的默认实现。简单来说，*哈希码*是一个数值，它代表处于特定状态的对象。例如，如果你创建两个包含值 `Hello` 的 `string` 变量，你将获得相同的哈希码。但是，如果其中一个 `string` 对象全是小写（`hello`），你将获得不同的哈希码。

默认情况下，`System.Object.GetHashCode()` 使用对象当前在内存中的位置来生成哈希值。但是，如果你正在构建一个打算存储在 `Hashtable` 类型（位于 `System.Collections` 命名空间中）中的自定义类型，你应该始终覆盖这个成员，因为 `Hashtable` 会在内部调用 `Equals()` 和 `GetHashCode()` 来检索正确的对象。

# 重写 GetHashCode 方法

![图片](img/image01664.jpeg) **注意** 更具体地说，`System.Collections.Hashtable` 类在内部调用 `GetHashCode()` 来大致了解对象的位置，但随后（内部）调用 `Equals()` 来确定精确匹配。

尽管你不会将 `Person` 放入 `System.Collections.Hashtable` 中，但为了完整性，我们还是重写 `GetHashCode()`。有许多算法可用于创建哈希码——有些很花哨，有些则不然。大多数情况下，你可以利用 `System.String` 的 `GetHashCode()` 实现来生成哈希码值。

鉴于 `String` 类已经拥有一个可靠的哈希码算法，该算法利用 `String` 的字符数据来计算哈希值，如果你能在类中找到一个对所有实例都应是唯一的字段数据（例如社会安全号码），只需在该字段数据点上调用 `GetHashCode()`。因此，如果 `Person` 类定义了一个 `SSN` 属性，你可以编写如下代码：

```csharp
// 假设我们有一个 SSN 属性，如下所示。
class Person
{
  public string SSN {get; set;} = "";

// 基于唯一的字符串数据点返回哈希码。
  public override int GetHashCode()
  {
    return SSN.GetHashCode();
  }
}
```

如果你找不到一个唯一的 `string` 数据点，但你已经重写了 `ToString()`，那么可以在你自己的字符串表示上调用 `GetHashCode()`：

```csharp
// 基于 Person 的 ToString() 值返回哈希码。
public override int GetHashCode()
{
  return this.ToString().GetHashCode();
}
```

## 测试你修改后的 Person 类

现在你已经重写了 `Object` 的 `virtual` 成员，请更新 `Main()` 来测试你的修改。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with System.Object *****\n");

// 注意：我们希望这两个对象完全相同，以测试
  // Equals() 和 GetHashCode() 方法。
  Person p1 = new Person("Homer", "Simpson", 50);
  Person p2 = new Person("Homer", "Simpson", 50);

// 获取对象的字符串化版本。
  Console.WriteLine("p1.ToString() = {0}", p1.ToString());
  Console.WriteLine("p2.ToString() = {0}", p2.ToString());

// 测试重写的 Equals()。
  Console.WriteLine("p1 = p2?: {0}", p1.Equals(p2));

// 测试哈希码。
  Console.WriteLine("Same hash codes?: {0}", p1.GetHashCode() == p2.GetHashCode());
  Console.WriteLine();

// 更改 p2 的年龄并再次测试。
  p2.Age = 45;
  Console.WriteLine("p1.ToString() = {0}", p1.ToString());
  Console.WriteLine("p2.ToString() = {0}", p2.ToString());
  Console.WriteLine("p1 = p2?: {0}", p1.Equals(p2));
  Console.WriteLine("Same hash codes?: {0}", p1.GetHashCode() == p2.GetHashCode());
  Console.ReadLine();
}
```

输出如下所示：

```
***** Fun with System.Object *****

p1.ToString() = [First Name: Homer; Last Name: Simpson; Age: 50]
p2.ToString() = [First Name: Homer; Last Name: Simpson; Age: 50]
p1 = p2?: True
Same hash codes?: True

p1.ToString() = [First Name: Homer; Last Name: Simpson; Age: 50]
p2.ToString() = [First Name: Homer; Last Name: Simpson; Age: 45]
p1 = p2?: False
Same hash codes?: False
```

## System.Object 的静态成员

除了你刚刚检查过的实例级成员之外，`System.Object` 还定义了两个（非常有用的）静态成员，它们也用于测试基于值或基于引用的相等性。请考虑以下代码：

```csharp
static void StaticMembersOfObject()
{
  // System.Object 的静态成员。
  Person p3 = new Person("Sally", "Jones", 4);
  Person p4 = new Person("Sally", "Jones", 4);
  Console.WriteLine("P3 and P4 have same state: {0}", object.Equals(p3, p4));
  Console.WriteLine("P3 and P4 are pointing to same object: {0}",
    object.ReferenceEquals(p3, p4));
}
```

在这里，你可以简单地传入两个对象（任何类型），并让 `System.Object` 类自动确定细节。

![Image](img/image01664.jpeg) **源代码** `ObjectOverrides` 项目位于 `Chapter 6` 子目录中。

## 总结

本章探讨了继承和多态的角色与细节。在这些篇幅中，你接触到了许多支持这些技术的新关键字和标记。例如，回顾一下，冒号标记用于建立给定类型的父类。父类型可以定义任意数量的虚拟和/或抽象成员来建立多态接口。派生类型使用 `override` 关键字重写这些成员。

除了构建多个类层次结构之外，本章还研究了如何在基类和派生类型之间进行显式转换，并通过深入探讨 .NET 基类库中的宇宙父类 `System.Object` 的细节来结束本章。