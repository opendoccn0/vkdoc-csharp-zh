# 处理对象（更新于 10.0 版本）

到目前为止，我们的示例 JSON 文件非常简单，只有一个名称-值对。在实际项目中，应用程序配置通常比单个属性更复杂。将 `appsettings.development.json` 文件更新为以下内容，其中向 JSON 添加了一个新的 `Car` 对象：

```json
{
  "CarName": "Suzy",
  "Car": {
    "Make": "Honda",
    "Color": "Blue",
    "PetName": "Dad's Taxi"
  }
}
```

要访问多级 JSON 值，用于搜索的键是 JSON 的层级结构，每个层级之间用冒号（`:`）分隔。例如，`Car` 对象的 `Make` 属性的键是 `Car:Make`。将顶级语句更新为以下内容，以获取所有 `Car` 属性并显示它们：

```csharp
Console.Write($"My car object is a {config["Car:Color"]} ");
Console.WriteLine($"{config["Car:Make"]} named {config["Car:PetName"]}");
```

除了遍历名称层级，还可以使用 `GetSection()` 方法检索整个部分。获取该部分后，您可以使用简单的名称格式从该部分获取值，如下例所示：

```csharp
IConfigurationSection section = config.GetSection("Car");
Console.Write($"My car object is a {section["Color"]} ");
Console.WriteLine($"{section["Make"]} named {section["PetName"]}");
```

关于处理对象的最后一点说明：您可以使用 `Bind()` 方法将配置值绑定到对象的现有实例，或使用 `Get()` 方法创建新的对象实例。这些方法与 `GetValue()` 方法类似，但适用于非原始类型。首先，在顶级语句的末尾创建一个简单的 `Car` 类：

```csharp
public class Car
{
    public string Make { get; set; }
    public string Color { get; set; }
    public string PetName { get; set; }
}
```

接下来，创建一个 `Car` 类的新实例，然后在传入 `Car` 实例的部分上调用 `Bind()`：

```csharp
var c = new Car();
section.Bind(c);
Console.Write($"My car object is a {c.Color} ");
Console.WriteLine($"{c.Make} named {c.PetName}");
```

如果该部分未配置，`Bind()` 方法将不会更新该实例，而是将所有属性保留为调用 `Bind()` 之前的状态。以下代码会将 `Color` 保留为 `Red`，其余属性保留为 `null`：

```csharp
var notFoundCar = new Car { Color = "Red" };
config.GetSection("Car2").Bind(notFoundCar);
Console.Write($"My car object is a {notFoundCar.Color} ");
Console.WriteLine($"{notFoundCar.Make} named {notFoundCar.PetName}");
```

`Get()` 方法从配置的某个部分创建指定类型的新实例。该方法的非泛型版本返回一个 `object` 类型，因此返回值必须先转换为特定类型才能使用。以下是一个使用 `Get()` 方法从配置的 `Car` 部分创建 `Car` 类实例的示例：

```csharp
var carFromGet = config.GetSection(nameof(Car)).Get(typeof(Car)) as Car;
Console.Write($"My car object (using Get()) is a {carFromGet.Color} ");
Console.WriteLine($"{carFromGet.Make} named {carFromGet.PetName}");
```

如果指定的部分未找到，`Get()` 方法返回 `null`：

```csharp
var notFoundCarFromGet = config.GetSection("Car2").Get(typeof(Car));
Console.WriteLine($"The not found car is null? {notFoundCarFromGet == null}");
```

泛型版本返回指定类型的实例，无需执行强制转换。如果未找到该部分，该方法返回 `null`。

```csharp
// 返回一个 Car 实例
var carFromGet2 = config.GetSection(nameof(Car)).Get<Car>();
Console.Write($"My car object (using Get()) is a {carFromGet.Color} ");
Console.WriteLine($"{carFromGet.Make} named {carFromGet.PetName}");

// 返回 null
var notFoundCarFromGet2 = config.GetSection("Car2").Get<Car>();
Console.WriteLine($"The not found car is null? {notFoundCarFromGet2 == null}");
```

`Bind()` 和 `Get()`/`Get<T>()` 方法使用反射（将在下一章介绍）来匹配



##### 排版后的文本

将类上的公共属性名称与配置节中的名称以不区分大小写的方式进行匹配。例如，如果你将`appsettings.development.json`更新为以下内容（注意`petName`属性的大小写变化），之前的代码仍然可以正常工作：

```json
{
  "CarName": "Suzy",
  "Car": {
    "Make": "Honda",
    "Color": "Blue",
    "petName": "Dad's Taxi"
  }
}
```

如果配置中的某个属性在类中不存在（或名称拼写不同），那么该特定配置值（默认情况下）会被忽略。如果你将 JSON 更新为以下内容，`Make`和`Color`属性会被填充，但`Car`对象上的`PetName`属性不会被填充：

```json
{
  "CarName": "Suzy",
  "Car": {
    "Make": "Honda",
    "Color": "Blue",
    "PetNameForCar": "Dad's Taxi"
  }
}
```

第 16 章 ■ 构建和配置类库

`Bind()`、`Get()`和`Get<T>()`方法可以可选地接受一个`Action<BinderOptions>`参数，以进一步优化更新（`Bind()`）或实例化（`Get()`/`Get<T>()`）类实例的过程。`BinderOptions`类如下所示：

```csharp
public class BinderOptions
{
    public bool BindNonPublicProperties { get; set; } // 默认为 false
    public bool ErrorOnUnknownConfiguration { get; set; } // 默认为 false
}
```

如果`ErrorOnUnknownConfiguration`选项设置为`true`，那么当配置中包含模型中不存在的名称时，将抛出`InvalidOperationException`。对于重命名的配置值（`PetNameForCar`），以下调用会抛出代码示例中列出的异常：

```csharp
try
{
    _ = config.GetSection(nameof(Car)).Get<Car>(t => t.ErrorOnUnknownConfiguration = true);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"An exception occurred: {ex.Message}");
}
/*
错误消息：'ErrorOnUnknownConfiguration' 已在提供的 BinderOptions 上设置，但在 Car 实例上未找到以下属性：'PetNameForCar'
*/
```

另一个选项允许绑定非公共属性。默认情况下，两个属性都为`false`。如果应该从配置中绑定非公共属性，请设置`BindNonPublicProperties`，如下所示：

```csharp
var carFromGet3 = config.GetSection(nameof(Car)).Get<Car>(t => t.BindNonPublicProperties = true);
```

C# 10 中的新特性：`GetRequiredSection()`方法在节未配置时会抛出异常。例如，以下代码会抛出异常，因为配置中没有`Car2`节：

```csharp
try
{
    config.GetRequiredSection("Car2").Bind(notFoundCar);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"An exception occurred: {ex.Message}");
}
```

## 其他配置选项

除了使用基于文件的配置外，还有使用环境变量、Azure Key Vault、命令行参数等选项。其中许多选项在 ASP.NET Core 中被内部使用，你将在本书后面看到。你也可以参考.NET 文档，了解有关使用其他方法配置应用程序的更多信息。

第 16 章 ■ 构建和配置类库

## 构建和使用 .NET 类库

要开始探索.NET 类库的世界，你首先需要创建一个`*.dll`程序集（命名为`CarLibrary`），其中包含一组小的公共类型。如果你在 Visual Studio 中工作，请将解决方案文件命名为有意义的名称（不同于`CarLibrary`）。稍后你将在此部分中向解决方案添加两个项目。如果你在 Visual Studio Code 中工作，则不需要解决方案，尽管大多数开发人员发现将相关项目分组到单个解决方案中很有用。

提醒一下，你可以通过.NET 命令行界面（CLI）创建和管理解决方案及项目。使用以下命令创建解决方案和类库：

```bash
dotnet new sln -n Chapter16_AllProjects
dotnet new classlib -lang c# -n CarLibrary -o .\CarLibrary -f net6.0
dotnet sln .\Chapter16_AllProjects.sln add .\CarLibrary
```

第一个命令在当前目录中创建一个名为`Chapter16_AllProjects`（`-n`）的空解决方案文件。



`directory`。接下来的命令会在名为 `CarLibrary` 的子目录（`-o`）中创建一个名为 `CarLibrary`（`-n`）的 .NET 6.0（`-f`）类库。输出位置（`-o`）是可选的。如果省略，项目将在与项目名称相同的子目录中创建。最后一条命令将新项目添加到解决方案中。

**注意：** .NET CLI 拥有完善的帮助系统。要获取任何命令的帮助，请在命令后添加 `-h`。例如，要查看所有模板，请键入 `dotnet new -h`。要获取有关创建类库的更多信息，请键入 `dotnet new classlib -h`。

现在你已经创建了项目和解决方案，可以在 Visual Studio（或 Visual Studio Code）中打开它，开始构建类。打开解决方案后，删除自动生成的文件 `Class1.cs`。

你的汽车库设计从 `EngineStateEnum` 和 `MusicMediaEnum` 枚举开始。向项目中添加两个文件，分别命名为 `MusicMediaEnum.cs` 和 `EngineStateEnum.cs`，并在每个文件中添加以下代码：

```csharp
//MusicMediaEnum.cs
namespace CarLibrary;

// 这辆车拥有哪种类型的音乐播放器？
public enum MusicMediaEnum
{
    MusicCd,
    MusicTape,
    MusicRadio,
    MusicMp3
}
```

```csharp
//EngineStateEnum.cs
namespace CarLibrary;

// 表示引擎的状态。
public enum EngineStateEnum
{
    EngineAlive,
    EngineDead
}
```

接下来，在项目中插入一个新的 C# 类文件，命名为 `Car.cs`，它将包含一个名为 `Car` 的抽象基类。该类通过自动属性语法定义了各种状态数据。该类还有一个名为 `TurboBoost()` 的抽象方法，该方法使用 `EngineStateEnum` 枚举来表示汽车引擎的当前状态。将文件更新为以下代码：

```csharp
namespace CarLibrary;

// 层次结构中的抽象基类。
public abstract class Car
{
    public string PetName {get; set;}
    public int CurrentSpeed {get; set;}
    public int MaxSpeed {get; set;}
    protected EngineStateEnum State = EngineStateEnum.EngineAlive;
    public EngineStateEnum EngineState => State;
    public abstract void TurboBoost();
    protected Car(){}
    protected Car(string name, int maxSpeed, int currentSpeed)
    {
        PetName = name;
        MaxSpeed = maxSpeed;
        CurrentSpeed = currentSpeed;
    }
}
```

现在假设你有两个直接继承自 `Car` 类型的类，分别名为 `MiniVan` 和 `SportsCar`。每个类都通过控制台消息显示相应的信息来重写抽象的 `TurboBoost()` 方法。在项目中插入两个新的 C# 类文件，分别命名为 `MiniVan.cs` 和 `SportsCar.cs`。用相关代码更新每个文件。

```csharp
//SportsCar.cs
namespace CarLibrary;

public class SportsCar : Car
{
    public SportsCar(){ }
    public SportsCar(
        string name, int maxSpeed, int currentSpeed)
        : base (name, maxSpeed, currentSpeed){ }
    public override void TurboBoost()
    {
        Console.WriteLine("冲撞速度！越快越好...");
    }
}
```

```csharp
//MiniVan.cs
namespace CarLibrary;

public class MiniVan : Car
{
    public MiniVan(){ }
    public MiniVan(
        string name, int maxSpeed, int currentSpeed)
        : base (name, maxSpeed, currentSpeed){ }
    public override void TurboBoost()
    {
        // 小型货车涡轮增压能力较差！
        State = EngineStateEnum.EngineDead;
        Console.WriteLine("哎呀！你的引擎缸体爆炸了！");
    }
}
```

##### 探索清单

在从客户端应用程序使用 `CarLibrary.dll` 之前，让我们先了解一下代码库在底层是如何组成的。假设你已经编译了这个项目，请对编译后的程序集运行 `ildasm.exe`。如果你没有 `ildasm.exe`（本书前面已介绍过），它也可以在本仓库的[第 16 章目录](https://doi.org/10.1007/978-1-4842-7869-7_16)中找到。

```
ildasm /METADATA /out=CarLibrary.il .\CarLibrary\bin\Debug\net6.0\CarLibrary.dll
```

反汇编结果的清单部分以 `//Metadata version: 4.0.30319` 开头。紧随其后的是该类库所需的所有外部程序集列表，如下所示：

```
// Metadata version: v4.0.30319
.assembly extern System.Runtime
{
```



`.publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )`

`.ver 6:0:0:0`

`}`

`.assembly extern System.Console`

`{`

`.publickeytoken = (B0 3F 5F 7F 11 D5 0A 3A )`

`.ver 6:0:0:0`

`}`

每个 `.assembly extern` 块都通过 `.publickeytoken` 和 `.ver` 指令进行限定。只有当程序集已配置了*强名称*时，`.publickeytoken` 指令才会存在。`.ver` 标记定义了被引用程序集的数字版本标识符。

> **注意** 早期版本的 .NET Framework 严重依赖强命名，这涉及使用公钥/私钥组合。在 Windows 上，程序集若要添加到全局程序集缓存中，这是必需的，但随着 .NET Core 的出现，其必要性已大大降低。

![](img/index-693_1.jpg)

## 第 16 章 ■ 构建和配置类库

在外部引用之后，你会看到许多 `.custom` 标记，它们标识了程序集级别的属性（部分由系统生成，但也包括版权信息、公司名称、程序集版本等）。以下是该清单数据块的一个（非常）不完整的列表：

```
.assembly CarLibrary
{
...
.custom instance void ... TargetFrameworkAttribute ...
.custom instance void ... AssemblyCompanyAttribute ...
.custom instance void ... AssemblyConfigurationAttribute ...
.custom instance void ... AssemblyFileVersionAttribute ...
.custom instance void ... AssemblyProductAttribute ...
.custom instance void ... AssemblyTitleAttribute ...
```

这些设置可以通过 Visual Studio 属性页进行设置，或者通过编辑项目文件并添加正确的元素来设置。要在 Visual Studio 2022 中编辑包属性，请在解决方案资源管理器中右键单击项目，选择“属性”，然后导航到窗口左侧栏中的“包”菜单。这将弹出如图 16-4 所示的对话框。为简洁起见，图 16-4 仅显示了对话框的一部分。

***图 16-4.** 使用 Visual Studio 2022 的属性窗口编辑程序集信息*

> **注意** 包屏幕中有三个不同的版本字段。程序集版本和文件版本使用相同的架构，该架构基于语义化版本控制（[`semver.org`](https://semver.org)）。第一个数字是*主*构建版本，第二个是*次*构建版本，第三个是*补丁*编号。第四个数字通常用于指示构建编号。*包版本*号应遵循语义化版本控制，仅使用 `{主版本}.{次版本}.{补丁}` 占位符。语义化版本控制允许在版本号后添加字母数字扩展名，该扩展名使用短横线而不是句点分隔（例如 `1.0.0-rc`）。这表示非完整版本，例如测试版和候选发布版。

包版本设置 NuGet 包版本（本章后面会更详细地介绍 NuGet 打包）。程序集版本在 .NET 构建和运行时期间用于定位、链接和加载程序集。文件版本仅由 Windows 资源管理器使用，.NET 不使用它。

向程序集添加元数据的另一种方法是直接在 `*.csproj` 项目文件中进行。以下对项目文件中主 `PropertyGroup` 的更新与填写图 16-4 中所示的表单效果相同。请注意，在项目文件中，包版本简称为 `Version`。

```
<PropertyGroup>
  <TargetFramework>net6.0</TargetFramework>
  <ImplicitUsings>enable</ImplicitUsings>
  <Nullable>disable</Nullable>
  <Copyright>Copyright 2021</Copyright>
  <Authors>Phil Japikse</Authors>
  <Company>Apress</Company>
  <Product>Pro C# 10.0</Product>
  <PackageId>CarLibrary</PackageId>
  <Description>This is an awesome library for cars.</Description>
  <AssemblyVersion>1.0.0.1</AssemblyVersion>
  <FileVersion>1.0.0.2</FileVersion>
  <Version>1.0.3</Version>
</PropertyGroup>
```



##### 排版后的文本

**注意**：图 16-4 中的其余条目（以及项目文件列表）用于从程序集生成 NuGet 包。本章后面会介绍这部分内容。

##### 探索 CIL

回顾一下，程序集并不包含特定于平台的指令；相反，它包含与平台无关的通用中间语言（CIL）指令。当 .NET 运行时将程序集加载到内存中时，底层的 CIL 会被编译（使用 JIT 编译器）成目标平台能够理解的指令。例如，`SportsCar` 类的 `TurboBoost()` 方法由以下 CIL 表示：

```
.method public hidebysig virtual
instance void TurboBoost() cil managed
{
  .maxstack 8
  IL_0000: nop
  IL_0001: ldstr "Ramming speed! Faster is better..."
  IL_0006: call void [System.Console]System.Console::WriteLine(string)
  IL_000b: nop
  IL_000c: ret
}
// end of method SportsCar::TurboBoost
```

与本书中的其他 CIL 示例一样，大多数 .NET 开发者无需深入了解其细节。第 18 章将更详细地介绍其语法和语义，这在构建需要高级服务（如运行时构造程序集）的更复杂应用程序时会很有帮助。

##### 探索类型元数据

在构建使用自定义 .NET 库的应用程序之前，先检查 `CarLibrary.dll` 程序集中类型的元数据。例如，以下是 `EngineStateEnum` 的 `TypeDef`：

```
TypeDef #2
TypDefName: CarLibrary.EngineStateEnum
Flags     : [Public] [AutoLayout] [Class] [Sealed] [AnsiClass]
Extends   : [TypeRef] System.Enum

Field #1
Field Name: value__
Flags     : [Public] [SpecialName] [RTSpecialName]
CallCnvntn: [FIELD]
Field type: I4

Field #2
Field Name: EngineAlive
Flags     : [Public] [Static] [Literal] [HasDefault]
DefltValue: (I4) 0
CallCnvntn: [FIELD]
Field type: ValueClass CarLibrary.EngineStateEnum

Field #3
Field Name: EngineDead
Flags     : [Public] [Static] [Literal] [HasDefault]
DefltValue: (I4) 1
CallCnvntn: [FIELD]
Field type: ValueClass CarLibrary.EngineStateEnum
```

正如下一章所述，程序集的元数据是 .NET 平台的重要组成部分，也是众多技术（对象序列化、后期绑定、可扩展应用程序等）的基础。无论如何，现在你已经查看了 `CarLibrary.dll` 程序集的内部结构，可以构建一些使用你类型的客户端应用程序了。

##### 构建 C# 客户端应用程序

由于 `CarLibrary` 项目中的每个类型都已使用 `public` 关键字声明，因此其他 .NET 应用程序也可以使用它们。回顾一下，你也可以使用 C# 的 `internal` 关键字定义类型（实际上，这是 C# 中类的默认访问模式）。内部类型只能由定义它们的程序集使用。外部客户端既不能看到也不能创建标记有 `internal` 关键字的类型。

**注意**：`internal` 规则的一个例外是，当程序集使用 `InternalsVisibleTo` 属性显式允许另一个程序集访问时，这种情况稍后会介绍。

要使用库的功能，请在包含 `CarLibrary` 的同一解决方案中创建一个名为 `CSharpCarClient` 的新 C# 控制台应用程序项目。你可以使用 Visual Studio（右键单击解决方案并选择“添加”➤“新建项目”）或使用命令行（三行命令，分别执行）来完成此操作。

```
dotnet new console -lang c# -n CSharpCarClient -o .\CSharpCarClient -f net6.0
dotnet add CSharpCarClient reference CarLibrary
dotnet sln .\Chapter16_AppRojects.sln add .\CSharpCarClient
```

前面的命令创建了控制台应用程序，为新项目添加了对 `CarLibrary` 项目的项目引用，并将其添加到你的解决方案中。

**注意**：`add reference` 命令创建的是*项目*引用。这在开发过程中非常方便。



