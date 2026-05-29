# 14. 程序集与反射

程序集是任何 .NET 应用程序开发中的重要组成部分，而反射则用于在运行时读取程序集的所有信息。在本章中，我们将学习：

1. 程序集

2. 创建和使用程序集

3. 在全局程序集缓存中安装程序集

4. C# 中的反射

5. 创建和使用自定义特性

## 程序集简介

程序集是编译代码的输出结果。它是用于部署应用程序的物理代码。在 .NET 中，程序集通常是一个动态链接库（DLL）或可执行文件（EXE）。

### 代码编译时

编译代码时，编译器会将源代码转换为 Microsoft 中间语言（MSIL）代码；这是一种与 CPU 无关的代码。公共语言运行时（CLR）使用即时（JIT）编译器将 MSIL 代码转换为操作系统的本机代码。此 MSIL 代码存在于可移植可执行（PE）文件中，有助于执行程序集。

当编译器将源代码转换为 MSIL 代码时，它还会创建其元数据。元数据存储有关程序集中存储的数据的信息。例如，它包含该程序集中可用的类型信息、它们所在的命名空间、每个可用类型的基类、它实现的接口、其方法及其作用域、每个方法的参数、每个类型的属性等。换句话说，元数据是源代码的加密文档。

当代码成功编译后，会生成一个程序集清单文件。这是一个 XML 文件，包含有关程序集的信息，如其名称、版本号以及可选的强名称（用于唯一标识程序集）。它还包含代码中使用的其他引用程序集的名称。

### 程序集的类型

程序集通常分为两种类型：

1.  私有程序集

2.  公共程序集

#### 私有程序集

私有程序集（`.dll` 或 `.exe`）只能由单个应用程序使用。通常，私有程序集位于应用程序的根文件夹中。

如果另一个应用程序尝试引用私有程序集，则必须将该私有程序集的副本存储在其根目录中；否则，该应用程序将无法成功部署。

#### 公共/共享程序集

公共程序集（`.dll` 或 `.exe`）可以同时被多个应用程序使用。它也被称为共享程序集，存储在全局程序集缓存 (GAC) 中。这种共享程序集也被称为强命名程序集。

通常，在部署应用程序时，不需要在应用程序的根文件夹中引用公共程序集。

### 程序集的用途

程序集有很多用途；下面列出了一些重要的用途：

1.  程序集支持基于组件的开发，这意味着多个程序集可以重用彼此的类型、方法和类来构建软件产品。

2.  程序集有助于版本控制，这对于归档以前构建的程序集非常有用。

3.  程序集支持安全性，可以通过为来自特定站点或区域的代码指定信任级别来管理安全性。

4.  程序集支持区域性和语言，因此在部署应用程序时，它可以根据特定的区域性或语言显示结果。

## 创建和使用自定义程序集

程序集要么是 `.DLL` 文件，要么是 `.EXE` 文件。

### 动态链接库 (`.DLL`)

动态链接库 (`.DLL`) 是一个类库，包含可供其他应用程序重用的命名空间、类型和方法。例如，`System` 是一个 `.dll`，它是一个类库，包含我们在应用程序中重用的命名空间、类型和方法，例如 `Console.WriteLine("")`。

#### 创建自定义 `.DLL`

以下步骤将帮助您创建一个 `.dll`：

![A430224_1_En_14_Fig1_HTML.jpg](img/A430224_1_En_14_Fig1_HTML.jpg)

**图 14-1.** 创建一个空的 C# 类库项目

1.  打开 Visual Studio

2.  选择 Visual C#

3.  选择类库作为项目模板

4.  为项目输入一个名称

5.  点击确定

将显示以下代码：

```csharp
using System;
namespace MyCustomLibrary
{
    public class Class1
    {
    }
}
```

您可以清楚地看到，类库项目没有 `Main` 方法。因此，类库没有入口点。

让我们在 `Class1` 内部创建一个简单的方法，该方法返回一个整数的平方。

```csharp
using System;
namespace MyCustomLibrary
{
    public class Class1
    {
        public static int square(int i)
        {
            return (i * i);
        }
    }
}
```

**清单 14-1.** 在类库中创建一个方法

按 `Ctrl + Shift + B` 生成程序集。

现在，转到项目的 `Bin ➤ Debug` 文件夹；在那里您会看到一个 `MyCustomLibrary.dll` 文件。恭喜，您已经创建了您的第一个 `.DLL` 文件。

![A430224_1_En_14_Fig2_HTML.jpg](img/A430224_1_En_14_Fig2_HTML.jpg)

**图 14-2.** 类库项目的输出文件

**注意：** 类库的成员必须是 `public` 的，以便它可以在另一个项目中被访问。

#### 使用自定义 `.DLL`

可以通过将 `.dll` 文件复制并粘贴到应用程序的根文件夹中，然后在引用文件夹中引用其文件路径，从而在另一个应用程序中重用自定义 `.dll`。

在示例中，我们将创建一个空的控制台应用程序，然后使用 `MyCustomLibrary.dll`。

1.  创建一个空的 C# 控制台应用程序。

2.  将 `MyCustomLibrary.dll` 复制到控制台应用程序的根目录中。

3.  在解决方案资源管理器中右键单击 `References` 文件夹，然后单击 `Add Reference`。

   ![A430224_1_En_14_Fig3_HTML.jpg](img/A430224_1_En_14_Fig3_HTML.jpg)

   **图 14-3.** 添加自定义 `.DLL` 文件引用

4.  将弹出一个新窗口；单击 `Browse` 按钮，选择您已复制到控制台应用程序根文件夹中的 `MyCustomLibrary.dll`，然后单击 `Okay`。

现在，`MyCustomLibrary.dll` 将在控制台应用程序的 `References` 文件夹中可用。

![A430224_1_En_14_Fig4_HTML.jpg](img/A430224_1_En_14_Fig4_HTML.jpg)

**图 14-4.** 引用文件夹中的 `.DLL` 文件列表

我们可以在控制台应用程序中使用 `MyCustomLibrary` 中所有可用的公共方法和类型。例如，我们可以在 `Main` 方法中编写以下代码：

```csharp
static void Main(string[] args)
{
    int i = 4;
    int sqri = MyCustomLibrary.Class1.square(i);
    Console.WriteLine("Square of {0} = {1}", i, sqri);
}
// 输出
Square of 4 = 16
```

**清单 14-2.** 在 `Main` 方法中读取类库

编译代码时，它会将所有的类型和方法与 `References` 文件夹中引用的程序集进行匹配；如果类型或方法未在项目中或引用程序集中定义，则会发生错误。

### 可执行文件 (`.EXE`)

可执行程序集是那些在其中定义了 `Main` 方法的程序集。`Main` 方法是可执行程序集运行的入口点。在操作系统中，这些可执行文件需要处理器和内存（栈、堆）才能运行，例如，控制台应用程序、Windows 窗体应用程序、WPF 应用程序等。

## WinMD 程序集

WinMD 程序集的概念是在 Windows 8 推出时引入的。WinMD 代表 Windows 元数据。它允许不同编程语言之间进行通信。例如，使用 C# 构建的 WinMD 库可以在 C++ 项目中使用。它通过 Windows 运行时组件消除了语言障碍。

### 创建 WinMD 程序集

WinMD 程序集用于应用商店应用；要制作 WinMD 程序集，您必须安装 Windows 8.1 SDK。此时，我假设您的 Visual Studio 已安装 Windows 8.1 SDK。

现在，要创建 WinMD 程序集，请遵循以下步骤：

1.  打开 Visual Studio。

2.  创建一个新项目，选择 `Visual C# ➤ Windows Store`，然后选择 `Windows Runtime Component` 作为项目模板，并点击 `Okay`。

   ![A430224_1_En_14_Fig5_HTML.jpg](img/A430224_1_En_14_Fig5_HTML.jpg)

   **图 14-5.** 创建一个空的 Windows 运行时组件

现在，创建一个返回整数值平方根的静态方法。

```csharp
public sealed class Class1
{
    public static int square(int i)
    {
        return (i * i);
    }
}
```

**清单 14-3.** 在 Windows 运行时组件项目中创建一个方法

生成程序集，现在您可以在任何语言的任何应用商店应用模板中使用它，例如 `VB.NET`、`F#` 等。

**注意：** 在 `WinMD` 程序集中，所有类型都必须是密封的，如果需要多态性，则在密封类上使用接口来实现多态性。

## 全局程序集缓存 (GAC)

全局程序集缓存是系统的一个公共共享位置，用于存储运行在特定机器上的所有 `.NET` 应用程序的程序集。这些程序集由计算机上的多个 `.NET` 应用程序共享。

开发人员可以将自己开发的程序集安装到 `GAC` 中。这不仅提供了在多个 `.NET` 应用程序之间共享同一程序集的优势，还有助于提供特殊的安全性。例如，并非所有用户都能删除该程序集；只有管理员才能移除该程序集。

除了安全性之外，安装在 `GAC` 中的程序集还提供了归档和使用同一程序集的多个版本的能力。

### 在 GAC 中安装程序集

只有具有强名称的程序集（`.DLL`）才能安装到 `GAC` 中。将程序集（`.DLL`）安装到 `GAC` 需要执行以下步骤。

1. 创建强名称密钥并将其与程序集关联。

2. 使用 `gacutil.exe`。

#### 强名称

它通过唯一的密钥对确保程序集（即使是同名程序集）之间的唯一性。强名称由唯一标识及其公钥、版本号、文本名称、区域文化信息和数字签名组成。

**创建强名称密钥**

强名称密钥是一个需要与程序集关联的文件，以使其成为强名称程序集。

1. 打开 `Visual Studio` 并创建一个空的 `C#` 类库项目（按 `ctrl+shift+B` 生成项目）。

2. 转到“开始菜单” ➤ 找到“`Visual Studio` 命令提示符” ➤ 以管理员身份运行。

3. 使用 `Visual Studio` 命令提示符导航到类库项目的根文件夹。例如，输入 `cd "{PathLocation}"` 并按回车键（`cd "C:\Users\aliso\Documents\visual studio 2015\Projects\myClassLibrary"`）。或者输入 `cd "{PathLocation}"` 并按回车键。

4. 在项目的根文件夹内，通过编写命令 `sn -k {KeyName}.snk`（例如，`sn -k myClassLibrarykey.snk`）创建强名称密钥，然后按回车键。

**将强名称密钥与程序集关联**

生成强名称密钥后，必须将其与程序集关联，以便该程序集成为强名称程序集。为此，请遵循以下简单步骤。

1. 在 `Visual Studio .NET` 解决方案资源管理器中打开 `AssemblyInfo.cs` 文件（该文件位于解决方案资源管理器的“属性”文件下）。

2. 通过添加程序集属性和强名称密钥的位置来将强名称密钥与程序集关联，例如 `[assembly: AssemblyKeyFile("myClassLibrarykey.snk")]`。

3. 按 `ctrl + shift + B`。这将把强名称密钥对与程序集关联起来。请记住，`Visual Studio` 必须以管理员身份运行。

#### 使用 `gacutil.exe`

`gacutil.exe` 是一个用于将强名称程序集安装到全局程序集缓存中的工具。请按照以下步骤将强名称程序集安装到 `GAC` 中：

1. 以管理员身份运行 `Visual Studio` 命令提示符。

2. 输入以下命令以将强名称程序集安装到 `GAC` 中：

```
gacutil -i "{强名称程序集的文件路径}.dll"
```

例如，`gacutil -i "C:\Users\aliso\Documents\Visual Studio 2015\Projects\myClassLibrary\myClassLibrary\bin\Debug\myClassLibrary.dll"` 或者，如果命令提示符已导航到存储强名称程序集的文件夹，则可以直接输入以下命令：

```
gacutil -i myClassLibrary.dll
```

### `AssemblyInfo.cs`

每当在 `Visual Studio` 中创建新的 `.NET` 程序集项目时，都会创建一个名为 `AssemblyInfo` 的文件，其中包含用于定义、命名、描述、版本等的属性。

`AssemblyInfo.cs` 文件可以在解决方案资源管理器的“属性 ➤ `AssemblyInfo.cs`”中找到。

![A430224_1_En_14_Fig6_HTML.jpg](img/A430224_1_En_14_Fig6_HTML.jpg)

图 14-6. `AssemblyInfo.cs`

#### 程序集的版本控制

在开发生命周期（例如，开发、测试、生产）中，对程序集进行版本控制有助于团队成员识别同一程序集的多个版本，这有助于排查问题或确定要部署哪个程序集。

在 `.NET` 中，版本控制仅对具有强名称的程序集执行。属性 `AssemblyVersion` 用于管理程序集的版本控制。

```
[assembly: AssemblyVersion("{主版本}.{次版本}.{生成号}.{修订号}")]
或者
[assembly: AssemblyVersion("1.0.0.0")]
```

它由四个重要部分组成：

1. 主版本号

2. 次版本号

3. 生成号

4. 修订号

##### 主版本号

一个整数值，针对主要版本（例如添加新功能）递增。

##### 次版本号

一个整数值，针对次要版本（例如对现有功能进行小幅更改）递增。

##### 生成号

一个整数值，通常作为在生成服务器上执行的每次成功生成的一部分自动递增。这使得每次生成都可以被跟踪和测试。

##### 修订号

一个整数值，针对随修补程序或补丁发布的生成版本递增。

## C# 中的反射

反射用于读取属性（元数据），以获取正在运行的应用程序的所有程序集、模块和类型的信息。

基本上，反射将二进制（低级）信息转换为人类可读（高级）语言，并允许人类（开发人员）在运行时操作应用程序的数据和行为。

就处理过程而言，反射会消耗大量处理器能力，因为它通过使用元数据，逆向工程地将所有二进制数据转换为可读数据。

### 使用反射

`System.Reflection` 命名空间包含大量类，这些类允许您动态地创建和使用正在运行的应用程序的类型、方法和属性。

#### 使用反射读取当前程序集

`System.Reflection.Assembly` 类包含用于在运行时读取和操作程序集信息的方法和属性。

**代码片段**

```
using System;
using System.Reflection;
namespace DemoAssembly
{
class Program
{
static void Main(string[] args)
{
//获取当前加载的程序集
Assembly assembly = Assembly.GetExecutingAssembly();
//获取当前程序集的完整名称
string assemblyName = assembly.FullName;
Console.WriteLine(assemblyName);
}
}
}
//输出
DemoAssembly, Version = 1.0.0.0, Culture = neutral, PublicKeyToken = null
列表 14-4.
使用反射读取当前程序集
```

**说明**

（列表 14-4）当应用程序运行时，它会获取当前程序集的元数据并读取其完整名称。`Assembly.Fullname` 始终包含 4 个部分，描述程序集名称、程序集版本号和程序集区域文化信息，并指示程序集是否为强名称（如果它关联了公钥令牌）。

#### 使用反射读取程序集的所有类型

反射还可以在运行时读取特定程序集中定义的所有类型。

**代码片段**

```
using System;
using System.Reflection;
namespace DemoAssembly
{
class Program
{
static void Main(string[] args)
{
//获取当前加载的程序集
Assembly assembly = Assembly.GetExecutingAssembly();
//获取程序集中定义的所有类型
Type[] types = assembly.GetTypes();
//获取每个类型的信息
foreach (Type type in types)
{
//返回类型的名称及其基类型
Console.WriteLine("类型名称:{0}, 基类型:{1}",
type.Name, type.BaseType);
}
}
}
class A { }
class B : A { }
}
//输出
类型名称:Program, 基类型:System.Object
类型名称:A, 基类型:System.Object
类型名称:B, 基类型:DemoAssembly.A
列表 14-5.
使用反射读取当前程序集中的所有类型
```

**说明**

（列表 14-5）`Type` 是一个用于存储任何类型信息的类。`Type` 类包含用于读取和编辑指定类型值的方法和属性。

在上面的示例中，`assembly.GetTypes()` 返回一个非静态类型的数组。通过使用诸如 `type.Name` 和 `type.BaseType` 之类的属性，我们可以分别获取类型的名称及其基类型。

#### 使用反射读取属性和方法的元数据

在运行时，反射可以帮助读取程序集中某个类型的所有信息，包括其方法、属性、事件等。

##### 代码片段

```
using System;
using System.Reflection;
namespace DemoAssembly
{
class Program
{
public int Age { get; set; }
public string Name { get; set; }
static void Main(string[] args)
{
//获取当前加载的程序集
Assembly assembly = Assembly.GetExecutingAssembly();
//获取程序集中定义的所有类型
Type[] types = assembly.GetTypes();
//深入挖掘每个类型的信息
foreach (Type type in types)
{
//返回类型的名称
Console.WriteLine("类型名称:{0}, 基类型:{1}",
type.Name, type.BaseType);
//获取类型中定义的所有属性
PropertyInfo[] properties = type.GetProperties();
foreach (PropertyInfo property in properties)
{
Console.WriteLine("\t{0} 的类型为 {1}",
property.Name, property.PropertyType);
}
}
}
}
class A
{
public int Random { get; set; }
}
class B { }
}
//输出
类型名称:Program, 基类型: System.Object
Age 的类型为 System.Int32
Name 的类型为 System.String
类型名称:A, 基类型:System.Object
Random 的类型为 System.Int32
类型名称:B, 基类型:System.Object
列表 14-6.
使用反射读取属性的元数据
```

##### 解释

（`列表 14-6`）`PropertyInfo` 类用于存储属性的信息。它包含用于读取和编辑属性数据的方法和属性。默认情况下，`Type.GetProperties()` 返回一个类型的所有非静态公共属性。

`Property.Name` 返回属性的名称。`Property.PropertyType` 返回属性的类型。

```
using System;
using System.Reflection;
namespace DemoAssembly
{
class Program
{
public void Show() { }
public int SqRoot(int i)
{
return (i * i);
}
static void Main(string[] args)
{
//获取当前加载的程序集
Assembly assembly = Assembly.GetExecutingAssembly();
//获取程序集中定义的所有类型
Type[] types = assembly.GetTypes();
//深入挖掘每个类型的信息
foreach (Type type in types)
{
//返回类型的名称
Console.WriteLine("类型名称:{0}, 基类型:{1}",
type.Name, type.BaseType);
//获取一个类型的所有非静态方法
MethodInfo[] methods = type.GetMethods();
foreach (MethodInfo method in methods)
{
Console.WriteLine("\t 方法名称:{0}, 返回类型:{1}",
method.Name, method.ReturnType);
}
}
}
}
}
//输出
类型名称:Program, 基类型:System.Object
方法名称:Show, 返回类型:System.Void
方法名称:SqRoot, 返回类型:System.Int32
方法名称:ToString, 返回类型:System.String
方法名称:Equals, 返回类型:System.Boolean
方法名称:GetHashCode, 返回类型:System.Int32
方法名称:GetType, 返回类型:System.Type
列表 14-7.
使用反射读取方法的元数据
```

##### 解释

`MethodInfo` 是一个存储方法信息的类。`MethodInfo` 类包含用于读取和编辑方法数据的方法和属性。默认情况下，`Type.GetMethods()` 返回一个类型的所有非静态公共方法。

`method.Name` 返回方法的名称。`method.ReturnType` 返回方法的返回类型。

程序的输出还显示了 `ToString`、`Equals`、`GetHashCode` 和 `GetType` 方法，这些方法并未在 `Program` 类中定义。这些方法是在 `System.Object` 类中定义的。由于每个类都继承自 `System.Object` 类，因此程序也显示了这些方法。

类似地，`System.Type` 类中还定义了其他方法和属性，这些方法和属性不仅可用于获取方法和属性的信息，还可用于获取事件、接口、字段等信息。

#### 使用反射获取和设置对象属性的值

反射也可用于在运行时读取和写入某个类实例的属性中存储的实际值。

##### 代码片段

```
using System;
using System.Reflection;
namespace DemoAssembly
{
class Person
{
public int Age { get; set; }
public string FirstName { get; set; }
}
class Program
{
static void Main(string[] args)
{
var personobj = new Person { FirstName = "Sundus", Age = 21 };
var personobj2 = new Person { FirstName = "Ali", Age = 22 };
//将 Person 类型的元数据存储在 Type 对象中
//返回 'Person' 类的 Type
Type persontype = typeof(Person);
//指定需要哪个属性的信息
//返回指定属性的元数据
PropertyInfo nameproperty = persontype.GetProperty("FirstName");
//指定 'Type' (Person) 的 '实例' (personobj)
//需要获取其 '属性' (nameproperty) 的值
var value = nameproperty.GetValue(personobj);
Console.WriteLine("{0} = {1}", nameproperty.Name, value);
}
}
}
//输出
FirstName = Sundus
列表 14-8.
使用反射读取属性的值
```

##### 解释

要获取指定对象属性的值，需要执行以下步骤：

1.  使用 `typeof` 运算符或 `GetType` 方法返回并存储对象的类型。

2.  返回并存储类型中指定属性的元数据。

3. 使用 `GetValue()` 方法。指定要获取其值的类型实例。

##### 代码片段

```csharp
using System;
using System.Reflection;
namespace DemoAssembly
{
class Person
{
public int Age { get; set; }
public string FirstName { get; set; }
}
class Program
{
static void Main(string[] args)
{
var personobj = new Person { FirstName = "Sundus", Age = 21 };
var personobj2 = new Person { FirstName = "Ali", Age = 22 };
//将 Person 类型的元数据存储在 Type 对象中
//返回 'Person' 类的 Type
Type persontype = typeof(Person);
//指定需要哪个属性的信息
//返回指定属性的元数据
PropertyInfo nameproperty = persontype.GetProperty("FirstName");
//指定 'Type' (Person) 的 '实例' (personobj)
//将要更改其 '属性' (nameproperty) 的值
nameproperty.SetValue(personobj, "Lakhtey");
//指定 'Type' (Person) 的 '实例' (personobj)
//需要获取其 '属性' (nameproperty) 的值
var value = nameproperty.GetValue(personobj);
Console.WriteLine("{0} = {1}", nameproperty.Name, value);
}
}
}
//输出
FirstName = Lakhtey
列表 14-9.
使用反射设置和读取属性的值
```

##### 解释

要设置指定对象属性的值，需要执行以下步骤：

1. 使用 `typeof` 运算符或 `GetType` 方法返回并存储对象的类型。

2. 返回并存储类型中指定属性的元数据。

3. 使用 `SetValue()` 方法。指定要设置值的类型实例和值。

#### 使用反射调用对象的方法

反射也可用于在运行时随时调用对象的任何已定义方法。

代码片段

```csharp
using System;
using System.Reflection;
namespace DemoAssembly
{
class Person
{
public int Age { get; set; }
public string FirstName { get; set; }
public int Show()
{
Console.WriteLine("FirstName = {0}", FirstName);
return Age;
}
}
class Program
{
static void Main(string[] args)
{
var personobj = new Person { FirstName = "Sundus", Age = 21 };
var personobj2 = new Person { FirstName = "Ali", Age = 22 };
//将 Person 类型的元数据存储在 Type 对象中
//返回 'Person' 类的类型
Type persontype = personobj.GetType();
//指定需要哪个方法的信息
//返回指定方法的元数据
MethodInfo methodinfo = persontype.GetMethod("Show");
//提供要调用其方法的实例 (personobj) 名称
//如果指定方法有参数，则传递参数值 'null'
var returnValue = methodinfo.Invoke(personobj, null);
Console.WriteLine("Age = {0}", returnValue);
}
}
}
//输出
FirstName = Sundus
Age = 21
列表 14-10.
使用反射调用对象的方法
```

说明

要在运行时调用指定方法，需要执行以下步骤：

1. 使用 `typeof` 运算符或 `GetType` 方法返回并存储对象的类型。

2. 返回并存储类型的指定方法的元数据。

3. 使用 `Invoke()` 方法。指定类型的实例和参数值，以调用指定类型实例的方法。

#### 使用反射获取私有成员

默认情况下，反射用于获取所有公共成员，但通过一些代码调整，它也可以用于查找类型的私有成员。要获取私有成员，我们在 `Type.GetFields()` 和 `Type.GetMethods()` 等方法参数中指定 `BindingFlags.NonPublic` 枚举。

代码片段

```csharp
using System;
using System.Reflection;
namespace DemoAssembly
{
class Person
{
private int Age { get; set; }
private string FirstName { get; set; }
public Person(int age, string name)
{
this.Age = age;
this.FirstName = name;
}
}
class Program
{
static void Main(string[] args)
{
var personobj = new Person (21, "Sundus");
var personobj2 = new Person(22, "Ali");
//将 Person 类型的元数据存储在 Type 对象中
//返回 'Person' 类的类型
Type persontype = personobj.GetType();
//传递 BindingFlags 以指定你想要的数据成员类型。
//NonPublic = 私有
//Non-Static = 实例
PropertyInfo[] props =
props.GetProperties(BindingFlags.NonPublic | BindingFlags.Instance);
foreach (PropertyInfo prop in props)
{
Console.WriteLine("{0} = {1}", prop.Name, prop.GetValue(personobj));
}
}
}
}
//输出
Age = 21
FirstName = Sundus
列表 14-11.
使用反射读取私有成员
```

说明

`GetProperties()` 用于通过使用 `BindingFlags` 枚举返回属性信息；此方法可以返回指定类型的属性。这些枚举告知属性应为非公共和非静态等。传递 `bindingflags` 时，使用竖线管道符 `'|'` 在 `GetProperties()` 方法中添加多个 `BindingFlag`。

#### 使用反射获取静态成员

默认情况下，反射用于获取类型的公共实例成员，但通过同时使用 `BindingFlags.Public` 和 `BindingFlags.Static`，我们可以获取类型的公共静态成员。

代码片段

```csharp
using System;
using System.Reflection;
namespace DemoAssembly
{
class Person
{
public static string company = "Microsoft";
}
class Program
{
static void Main(string[] args)
{
//将 Person 类型的元数据存储在 Type 对象中
//返回 'Person' 类的类型
Type persontype = typeof(Person);
//传递 BindingFlags 以指定你想要的数据成员类型。
//BindingFlags.Static = 静态成员
//BindingFlags.Public = 公共成员
FieldInfo[] fields =
persontype.GetFields(BindingFlags.Public | BindingFlags.Static);
foreach (FieldInfo field in fields)
{
Console.WriteLine("{0}", field.Name);
}
}
}
}
//输出
Company
列表 14-12.
使用反射读取静态成员
```

## C# 中的特性

特性是一种用于标记 C# 代码（类型、方法、属性等）的元数据。特性可以与反射结合使用，在运行时查询 C# 代码，用于代码生成，或在编译时以多种方式在编辑器中使用（例如，从工具栏中隐藏/显示 Windows 窗体控件）。

为 C# 代码指定特性的语法

```
[attribute(parameter_name = value, ...)]
Element
```

### 创建自定义特性

在编程术语中，特性是 C# 类，继承自 `Attribute` 类型。创建自定义特性时，规则要求其类名以 `Attribute` 结尾。例如，请参见下面的代码片段。

```
class MyCustomAttribute : Attribute
{
}
```

其中 `MyCustomAttribute` 是继承自 `Attribute` 类的自定义特性的名称。

#### 结合反射使用自定义特性

通过使用反射，我们可以查询任何标记了自定义特性的 C# 代码。

##### 在 C# 代码（类、方法等）上指定自定义特性

在示例中，将在类、方法和属性上指定一个自定义特性，然后我们将使用反射来查询它。

代码片段

```
using System;
using System.Linq;
using System.Reflection;
namespace DemoProject
{
class MyCustomAttribute : Attribute
{
}
[MyCustom] //类，标记了自定义特性
class Person
{
//属性，未标记自定义特性
public int ID { get; set; }
[MyCustom] //属性，标记了自定义特性
public int Age { get; set; }
//方法，未标记自定义特性
public void Bye()
{
Console.WriteLine("Bye, world!");
}
[MyCustom] //方法，标记了自定义特性
public void Hi()
{
Console.WriteLine("Hi, world!");
}
}
//类，未标记自定义特性
class Machine
{
public int ID { get; set; }
}
class Program
{
static void Main(string[] args)
{
Assembly assembly = Assembly.GetExecutingAssembly();
//获取所有标记了 'MyCustomAttribute' 的类型
var types =
from t in assembly.GetTypes()
where t.GetCustomAttributes().Count() > 0
select t;
foreach (var type in types)
{
Console.WriteLine(type.Name);
//获取所有标记了 'MyCustomAttribute' 的属性
var properties =
from p in type.GetProperties()
where p.GetCustomAttributes().Count()> 0
select p;
foreach (var property in properties)
{
Console.WriteLine("\tProperty Name: {0}", property.Name);
}
//获取所有标记了 'MyCustomAttribute' 的方法
var methods =
from m in type.GetMethods()
where m.GetCustomAttributes().Count()> 0
select m;
foreach (var method in methods)
{
Console.WriteLine("\tMethod Name: {0}()", method.Name);
}
}
}
}
}
//输出
Person
Property Name: Age
Method Name: Hi()
列表 14-13.
在 C# 代码上使用自定义特性
```

说明

`[MyCustom]` = `[MyCustomAttribute]`，因为 .NET 框架已经知道 `Attribute` 是后缀，所以这是 C# 的一个特性，允许忽略后缀。

在上面的代码片段（列表 14-13）中，创建了一个名为 `MyCustomAttribute` 的自定义特性。此特性 `[MyCustom]` 被标记在类、属性和方法上。

在 `Main` 方法中，通过使用反射，可以使用 `GetCustomAttributes<TAttribute>()` 方法找到所有标记了 `MyCustomAttribute` 的类型、属性和方法。

### 在自定义特性类中声明属性

可以在自定义特性类中声明属性。当自定义特性的实例附加到任何 C# 代码元素时，可以给这些属性的值赋值。

只有带有 `get;set;` 的公共属性才能在特性类中声明。

代码片段

```csharp
using System;
using System.Reflection;
namespace demoProject
{
    class DeveloperAttribute : Attribute
    {
        public string Name { get; set; }
        public int Age { get; set; }
    }

    [Developer(Name = "Ali Asad", Age = 22)]
    class VehicleApp
    {
        public int Wheels { get; set; }
        public string Color { get; set; }
    }

    class Program
    {
        static void Main(string[] args)
        {
            //******检索属性值**********//
            //获取类型
            Type vtype = typeof(VehicleApp);
            Type atype = typeof(DeveloperAttribute);
            //获取附加在 VehicleApp 类型上的 DeveloperAttribute
            DeveloperAttribute developer =
                (DeveloperAttribute)Attribute.GetCustomAttribute(vtype, atype);
            Console.WriteLine(developer.Age);
            Console.WriteLine(developer.Name);
        }
    }
}
//输出
//Ali
```

解释

只有公共属性才能在自定义特性类中使用。当特性附加到任何 C# 代码时，可以给其属性赋值。通过使用 `Attribute.GetCustomAttribute()` 方法，可以检索存储在特性属性中的值。要从类中检索自定义特性实例，我们需要使用 `typeof` 运算符或 `getType()` 方法指定它是哪种类型的 `Attribute`，以及它附加到哪种类型的类上。

### 在自定义特性类中声明构造函数

可以在自定义特性类中声明构造函数，其声明方式与在任何 C# 类中声明构造函数相同。构造函数可以包含参数，该参数也可以是可选参数。构造函数对于给自定义特性类中定义的属性赋值非常有用。

代码片段

```csharp
using System;
namespace demoProject
{
    class DeveloperAttribute : Attribute
    {
        public string Name { get; set; }
        public int Age { get; set; }
        public DeveloperAttribute(string name, int age = -1)
        {
            this.Name = name;
            this.Age = age;
        }
    }

    [Developer("Ali Asad")]
    class VehicleApp
    {
        public int Wheels { get; set; }
        public string Color { get; set; }
    }

    [Developer("Sundus", 21)]
    class Program
    {
        static void Main(string[] args)
        {
            //待办事项：
        }
    }
}
```

解释

通过在构造函数中指定可选参数，我们可以选择传递值或忽略它。在提供可选信息时，在自定义特性中使用构造函数的这一特性非常有用。

### 在自定义特性类上使用 `AttributeUsage`

`AttributeUsage` 用于指定自定义特性可以应用于哪些 C# 代码。在 `AttributeUsage` 的参数中，我们使用 `AttributeTargets` 来限制自定义特性只能应用于那些枚举（`Class`、`Method`、`Property` 等）。在 `AttributeUsage` 的构造函数中使用竖线 `'|'` 来添加多个 `AttributeTargets`。

以下是一些常用的 `AttributeTargets` 枚举，它们对于在 C# 代码上应用限制非常有用。

**表 14-1. AttributeTargets 枚举列表**

| `AttributeTargets` 枚举 | 说明 |
| --- | --- |
| `All` | 特性可以应用于任何 C# 代码元素 |
| `Class` | 特性可以应用于 C# 类 |
| `Constructor` | 特性可以应用于构造函数 |
| `Delegate` | 特性可以应用于委托 |
| `Enum` | 特性可以应用于枚举 |
| `Field` | 特性可以应用于字段 |
| `Interface` | 特性可以应用于接口 |
| `Method` | 特性可以应用于方法 |
| `Property` | 特性可以应用于参数 |
| `Struct` | 特性可以应用于结构体 |

**为自定义特性类指定 `AttributeUsage` 的语法**

```csharp
[AttributeUsage(AttributeTargets.Class, ...)]
class SampleAttribute : Attribute{}
```

**代码片段**

```csharp
using System;
using System.Linq;
using System.Reflection;
namespace DemoProject
{
    //告知 MyCustomAttribute 只能用于类和属性
    [AttributeUsage(AttributeTargets.Class | AttributeTargets.Property)]
    class MyCustomAttribute : Attribute
    {
    }

    [MyCustom] //类，标记了自定义特性
    class Person
    {
        [MyCustom] //属性，标记了自定义特性
        public int Age { get; set; }
        //[MyCustom] //不能在方法上使用 MyCustom
        public void Hi()
        {
            Console.WriteLine("Hi, world!");
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Assembly assembly = Assembly.GetExecutingAssembly();
            //获取所有标记了 'MyCustomAttribute' 的类型
            var types =
                from t in assembly.GetTypes()
                where t.GetCustomAttributes().Count() > 0
                select t;
            foreach (var type in types)
            {
                Console.WriteLine(type.Name);
                //获取所有标记了 'MyCustomAttribute' 的属性
                var properties =
                    from p in type.GetProperties()
                    where p.GetCustomAttributes().Count() > 0
                    select p;
                foreach (var property in properties)
                {
                    Console.WriteLine("\t 属性名称: {0}", property.Name);
                }
            }
        }
    }
}
//输出
//Program
//属性名称: Age
```

**解释**

通过使用 `AttributeUsage` 并指定 `AttributeTargets`，我们限制了 `MyCustomAttribute` 只能用于指定的目标。

## 使用 `ILdasm.exe` 查看程序集内容

中间语言反汇编器（`ILdasm`）是一种用于将任何 .NET 程序集解析为人类可读格式的工具。

此类解析后的信息有助于确定指定程序集（`.dll` 或 `.exe`）中使用的所有引用程序集。它还会显示程序集中使用的元数据、命名空间、类型和接口。

请按照以下步骤在 `ildasm.exe` 中解析任何程序集：

1.  创建并生成一个空的 C# 控制台应用程序。

2.  转到“开始”菜单并打开 Visual Studio 命令提示符。

3.  使用 Visual Studio 命令提示符导航到你刚刚创建的 C# 控制台项目的根文件夹。例如，输入 `cd "{PathLocation}"` 并按回车键（`cd "C:\Users\aliso\Documents\visual studio 2015\Projects\myConsoleApp\bin\Debug"`）。或者输入 `cd "{PathLocation}"` 并按回车键。

4.  在项目的根文件夹中，通过输入命令 `"ildasm {assemblyname}"`（例如 `"ildasm myConsoleApp.exe"`）并按回车键，使用 `ildasm.exe` 打开项目文件的 `.exe` 或 `.dll`。

在下图中，你可以看到应用程序被解析为人类可读的格式。它显示了应用程序的 `MANIFEST` 和 `myConsoleApp`。可以通过双击来读取 `MANIFEST` 信息。同样，文件内容的每一部分都可以通过双击以中间语言的形式读取。

![A430224_1_En_14_Fig7_HTML.jpg](img/A430224_1_En_14_Fig7_HTML.jpg)

**图 14-7. 在 IL-DASM 中打开程序集**

## 总结

*   异常是在运行时发生的错误，可能会中断应用程序的执行。

*   程序集是编译代码的输出。它可以是 `.DLL` 或 `.EXE` 文件。

*   公共程序集也称为强命名程序集，它关联了一个强名称密钥。

*   反射用于读取特性（元数据），以获取正在运行的应用程序的所有程序集、模块和类型的信息。

*   特性是一种用于标记 C# 代码（类型、方法、属性等）的元数据。

*   中间语言反汇编器（`ILdasm`）是一种用于将任何 .NET 程序集解析为人类可读格式的工具。

## 代码挑战

### 挑战 1：将 `.DLL` 安装到全局程序集缓存中

这不是一个代码挑战，而是一个练习环节，你需要创建一个 `.dll` 文件并将其安装到全局程序集缓存中。

解决方案在本章中提供，但在你忘记将程序集安装到 GAC 的步骤之前，请不要查看它。

## 实践考试题

### 问题 1

创建强名称密钥需要以下哪个命令？

1.  `sn -k {assembly_name}.snk`

2.  `sn k {assembly_name}.snk`

3.  `gacutil -i {assembly_name}.snk`

4.  `gacutil i {assembly_name}.snk`

### 问题 2

以下哪种方法用于获取当前程序集的信息？

1.  `Assembly.GetExecutingAssembly();`

2.  `Assembly.GetExecutedAssembly();`

3.  `Assembly.GetCurrentAssembly();`

4.  `Assembly.ExecutingAssembly();`

### 问题 3

以下哪个 `BindingFlags` 可用于获取私有实例数据？

1.  `BindingFlags.NonPublic | BindingFlags.Instance`

2.  `BindingFlags.Private | BindingFlags.Instance`

3. `BindingFlags.NonPrivate | BindingFlags.NonStatic`

4. `BindingFlags.Private | BindingFlags.NonStatic`

### 答案

1. A

2. A

3. A