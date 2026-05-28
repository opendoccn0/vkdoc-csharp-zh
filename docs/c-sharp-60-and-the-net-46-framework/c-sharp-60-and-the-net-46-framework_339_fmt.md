# 类、对象和引用

为了构建本章所讨论的主题框架，进一步阐明类、对象和引用变量之间的区别非常重要。回顾一下，类不过是一个蓝图，描述了该类型的实例在内存中的外观和感觉。当然，类是在代码文件中定义的（在 C# 中，按约定采用 `*.cs` 扩展名）。考虑以下在名为 `SimpleGC` 的新 C# 控制台应用程序项目中定义的简单 `Car` 类：

```
// Car.cs
public class Car
{
  public int CurrentSpeed {get; set;}
  public string PetName {get; set;}

  public Car(){}
  public Car(string name, int speed)
  {
    PetName = name;
    CurrentSpeed = speed;
  }
  public override string ToString()
  {
    return string.Format("{0} is going {1} MPH",
      PetName, CurrentSpeed);
  }
}
```

定义类之后，你可以使用 C# 的 `new` 关键字分配任意数量的对象。但需要理解的是，`new` 关键字返回的是堆上对象的*引用*，而不是实际对象。如果你在方法作用域中将引用变量声明为局部变量，它会被存储在栈上，供应用程序后续使用。当你想调用对象的成员时，将 C# `.` 运算符应用于存储的引用，如下所示：

```
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** GC Basics *****");

    // 在托管堆上创建一个新的 Car 对象。
    // 我们会获得该对象的引用
    // （"refToMyCar"）。
    Car refToMyCar = new Car("Zippy", 50);

    // C# 点运算符 (.) 用于
    // 通过引用变量调用对象的成员。
    Console.WriteLine(refToMyCar.ToString());
    Console.ReadLine();
  }
}
```

图 13-1 展示了类、对象和引用之间的关系。

![9781484213339_Fig13-01.jpg](img/image01730.jpeg)

图 13-1. 托管堆上对象的引用

![Image](img/image01664.jpeg) **注意** 回顾第 4 章，结构是*值类型*，始终直接分配在栈上，永远不会被放置在 .NET 托管堆上。只有在创建类的实例时才会发生堆分配。

## 对象生存期基础

在构建 C# 应用程序时，你可以正确地假设 .NET 运行时环境（即 CLR）会在无需你直接干预的情况下管理托管堆。事实上，.NET 内存管理的黄金法则很简单。

![Image](img/image01664.jpeg) **规则** 使用 `new` 关键字将类实例分配到托管堆上，然后就不用管了。

一旦实例化，垃圾回收器会在对象不再需要时将其销毁。当然，下一个显而易见的问题是：“垃圾回收器如何确定对象何时不再需要？”简短（即不完整）的答案是：垃圾回收器仅当对象被代码库的任何部分视为*不可达*时，才会将其从堆中移除。假设你的 `Program` 类中有一个方法，它分配了一个局部 `Car` 对象，如下所示：

```csharp
static void MakeACar()
{
  // 如果 myCar 是 Car 对象的唯一引用，
  // 则当此方法返回时，它*可能*会被销毁。
  Car myCar = new Car();
}
```

请注意，这个 `Car` 引用（`myCar`）是在 `MakeACar()` 方法内部直接创建的，并且没有通过返回值或 `ref`/`out` 参数传递到定义作用域之外。因此，一旦此方法调用完成，`myCar` 引用将不再可达，相关的 `Car` 对象便成为垃圾回收的候选对象。然而，需要理解的是，你无法保证该对象会在 `MakeACar()` 执行完毕后立即从内存中回收。此时你唯一能假设的是，当 CLR 执行下一次垃圾回收时，`myCar` 对象可以被安全地销毁。

你一定会发现，在垃圾回收环境下编程极大地简化了应用程序的开发。与此形成鲜明对比的是，C++ 程序员痛苦地意识到，如果他们未能手动删除堆分配的对象，内存泄漏就会接踵而至。事实上，追踪内存泄漏是非托管环境编程中最耗时（也最乏味）的方面之一。通过让垃圾回收器负责销毁对象，内存管理的负担已从你的肩上卸下，转移到了 CLR 身上。