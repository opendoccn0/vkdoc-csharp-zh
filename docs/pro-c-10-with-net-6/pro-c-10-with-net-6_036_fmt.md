# 泛型集合上的 LINQ 查询

除了从简单数据数组中提取结果外，LINQ 查询表达式还可以操作 `System.Collections.Generic` 命名空间中的成员（例如 `List<T>` 类型）所包含的数据。创建一个名为 `LinqOverCollections` 的新控制台应用程序项目，并定义一个基本的 `Car` 类，该类包含当前速度、颜色、品牌和昵称，如下代码所示：

```csharp
namespace LinqOverCollections;

class Car
{
    public string PetName {get; set;} = "";
    public string Color {get; set;} = "";
    public int Speed {get; set;}
    public string Make {get; set;} = "";
}
```

现在，在顶层语句中，定义一个类型为 `Car` 的局部 `List<T>` 变量，并使用对象初始化语法向列表中添加几个新的 `Car` 对象。

```csharp
using System.Collections;
using LinqOverCollections;

Console.WriteLine("***** 泛型集合上的 LINQ 查询 *****\n");

// 创建一个 Car 对象的 List<>。
List<Car> myCars = new List<Car>() {
    new Car{ PetName = "Henry", Color = "Silver", Speed = 100, Make = "BMW"},
    new Car{ PetName = "Daisy", Color = "Tan", Speed = 90, Make = "BMW"},
    new Car{ PetName = "Mary", Color = "Black", Speed = 55, Make = "VW"},
    new Car{ PetName = "Clunker", Color = "Rust", Speed = 5, Make = "Yugo"},
    new Car{ PetName = "Melvin", Color = "White", Speed = 43, Make = "Ford"}
};

Console.ReadLine();
```

## 访问包含的子对象

对泛型容器应用 LINQ 查询与对简单数组应用查询并无区别，因为 LINQ to Objects 可用于任何实现 `IEnumerable<T>` 的类型。这次，你的目标是构建一个查询表达式，仅从 `myCars` 列表中选择速度大于 55 的 `Car` 对象。

获取子集后，你将通过调用 `PetName` 属性来打印每个 `Car` 对象的名称。

假设你有以下辅助方法（接受一个 `List<Car>` 参数），该方法从顶层语句中调用：

```csharp
static void GetFastCars(List<Car> myCars)
{
    // 在 List<> 中查找所有 Speed 大于 55 的 Car 对象。
    var fastCars = from c in myCars where c.Speed > 55 select c;

    foreach (var car in fastCars)
    {
        Console.WriteLine("{0} 开得太快了！", car.PetName);
    }
}
```

请注意，你的查询表达式仅从 `List<T>` 中获取 `Speed` 属性大于 55 的项。如果运行应用程序，你会发现只有 Henry 和 Daisy 符合搜索条件。

如果你想构建更复杂的查询，可能只想查找 `Speed` 值大于 90 的宝马汽车。为此，只需使用 C# 的 `&&` 运算符构建一个复合布尔语句即可。

```csharp
static void GetFastBMWs(List<Car> myCars)
{
    // 查找速度快的宝马！
    var fastCars = from c in myCars where c.Speed > 90 && c.Make == "BMW" select c;

    foreach (var car in fastCars)
    {
        Console.WriteLine("{0} 开得太快了！", car.PetName);
    }
}
```

在这种情况下，唯一打印出的昵称是 Henry。

## 对非泛型集合应用 LINQ 查询

回想一下，LINQ 的查询运算符旨在与任何实现 `IEnumerable<T>` 的类型（直接或通过扩展方法）一起使用。鉴于 `System.Array` 已经提供了必要的基础设施，你可能会惊讶地发现 `System.Collections` 中的旧版（非泛型）容器却没有。幸运的是，仍然可以使用泛型 `Enumerable.OfType<T>()` 扩展方法来迭代非泛型集合中包含的数据。

当从非泛型集合对象（例如 `ArrayList`）调用 `OfType<T>()` 时，只需指定容器中项的类型，即可提取一个兼容的 `IEnumerable<T>` 对象。在代码中，你可以使用隐式类型变量来存储此数据点。

考虑以下新方法，它用一组 `Car` 对象填充一个 `ArrayList`（请确保将 `System.Collections` 命名空间导入到你的 `Program.cs` 文件中）：

```csharp
static void LINQOverArrayList()
{
    Console.WriteLine("***** ArrayList 上的 LINQ 查询 *****");

    // 这是一个非泛型的汽车集合。
    ArrayList myCars = new ArrayList() {
        new Car{ PetName = "Henry", Color = "Silver", Speed = 100, Make = "BMW"},
        new Car{ PetName = "Daisy", Color = "Tan", Speed = 90, Make = "BMW"},
        new Car{ PetName = "Mary", Color = "Black", Speed = 55, Make = "VW"},
        new Car{ PetName = "Clunker", Color = "Rust", Speed = 5, Make = "Yugo"},
        new Car{ PetName = "Melvin", Color = "White", Speed = 43, Make = "Ford"}
    };

    // 将 ArrayList 转换为兼容 IEnumerable<T> 的类型。
    var myCarsEnum = myCars.OfType<Car>();

    // 创建针对兼容类型的查询表达式。
    var fastCars = from c in myCarsEnum where c.Speed > 55 select c;

    foreach (var car in fastCars)
    {
        Console.WriteLine("{0} 开得太快了！", car.PetName);
    }
}
```

与前面的示例一样，当从顶级语句调用此方法时，根据 LINQ 查询的格式，它将仅显示名称 `Henry` 和 `Daisy`。

## 使用 `OfType<T>()` 筛选数据

如你所知，非泛型类型可以包含任意组合的项，因为这些容器的成员（再次强调，例如 `ArrayList`）被原型化为接收 `System.Objects`。例如，假设一个 `ArrayList` 包含各种项，其中只有一部分是数值。如果你想获取仅包含数值数据的子集，可以使用 `OfType<T>()`，因为它在迭代过程中会过滤掉类型与给定类型不同的每个元素。

```csharp
static void OfTypeAsFilter()
{
    // 从 ArrayList 中提取整数。
    ArrayList myStuff = new ArrayList();
    myStuff.AddRange(new object[] { 10, 400, 8, false, new Car(), "字符串数据" });
    var myInts = myStuff.OfType<int>();

    // 输出 10、400 和 8。
    foreach (int i in myInts)
    {
        Console.WriteLine("整数值: {0}", i);
    }
}
```

至此，你已经有机会将 LINQ 查询应用于数组、泛型集合和非泛型集合。这些容器既包含 C# 原始类型（整数、字符串数据），也包含自定义类。接下来的任务是学习更多额外的 LINQ 运算符，这些运算符可用于构建更复杂、更有用的查询。