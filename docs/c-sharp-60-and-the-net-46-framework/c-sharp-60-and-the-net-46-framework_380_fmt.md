# 使对象可用于 .NET 序列化服务

要使对象可用于 .NET 序列化服务，您只需使用 `[Serializable]` 属性装饰每个相关类（或结构）。如果您确定某个类型具有不应（或可能不能）参与序列化方案的成员数据，则可以使用 `[NonSerialized]` 属性标记这些字段。如果您希望减少持久化数据的大小，并且可序列化类中存在不需要记住的成员变量（例如固定值、随机值和临时数据），这将非常有用。

## 定义可序列化类型

首先，创建一个名为 `SimpleSerialize` 的新控制台应用程序项目。插入一个名为 `Radio` 的新类，该类已标记为 `[Serializable]`，并排除一个已标记为 `[NonSerialized]` 的单个成员变量（`radioID`），因此该变量不会被持久化到指定的数据流中。

```csharp
[Serializable]
public class Radio
{
  public bool hasTweeters;
  public bool hasSubWoofers;
  public double[] stationPresets;

  [NonSerialized]
  public string radioID = "XF-552RR6";
}
```

接下来，插入另外两个类类型来表示 `JamesBondCar` 和 `Car` 类，这两个类也都标记为 `[Serializable]`，并定义了以下字段数据：

```csharp
[Serializable]
public class Car
{
  public Radio theRadio = new Radio();
  public bool isHatchBack;
}

[Serializable]
public class JamesBondCar : Car
{
  public bool canFly;
  public bool canSubmerge;
}
```

请注意，您不能从父类继承 `[Serializable]` 属性。因此，如果您从标记为 `[Serializable]` 的类型派生一个类，则子类也必须标记为 `[Serializable]`，否则无法持久化。实际上，对象图中的所有对象都必须使用 `[Serializable]` 属性标记。如果您尝试使用 `BinaryFormatter` 或 `SoapFormatter` 序列化不可序列化的对象，则会在运行时收到 `SerializationException`。

## 公共字段、私有字段和公共属性

请注意，在每个类中，您都将字段数据定义为公共的；这有助于保持示例简单。当然，从面向对象的角度来看，使用公共属性公开的私有数据更可取。此外，为简单起见，此示例未在这些类型上定义任何自定义构造函数；因此，所有未赋值的字段数据将接收预期的默认值。

抛开面向对象的设计原则不谈，您可能想知道各种格式化程序期望如何定义类型的字段数据以便序列化到流中。答案是：视情况而定。如果您使用 `BinaryFormatter` 或 `SoapFormatter` 持久化对象的状态，则完全没有区别。这些类型被编程为序列化类型的所有可序列化字段，无论它们是公共字段、私有字段还是通过公共属性公开的私有字段。但是，请回想一下，如果您有不希望持久化到对象图中的数据点，则可以选择性地将公共或私有字段标记为 `[NonSerialized]`，就像您对 `Radio` 类型的字符串字段所做的那样。

然而，如果您使用 `XmlSerializer` 类型，情况则完全不同。此类型将仅序列化公共数据字段或由公共属性公开的私有数据。未从属性公开的私有数据将被忽略。例如，考虑以下可序列化的 `Person` 类型：

```csharp
[Serializable]
public class Person
{
  // 一个公共字段。
  public bool isAlive = true;

  // 一个私有字段。
  private int personAge = 21;

  // 公共属性/私有数据。
  private string fName = string.Empty;
  public string FirstName
  {
    get { return fName; }
    set { fName = value; }
  }
}
```

如果您使用 `BinaryFormatter` 或 `SoapFormatter` 处理上述内容，您会发现 `isAlive`、`personAge` 和 `fName` 字段被保存到选定的流中。但是，`XmlSerializer` 将不保存 `personAge` 的值，因为这段私有数据没有被公共类型属性封装。如果您想使用 `XmlSerializer` 持久化人员的年龄，则需要将字段定义为公共的，或者使用公共属性封装私有成员。

## 选择序列化格式化程序

在您通过应用必要的属性将类型配置为参与 .NET 序列化方案后，下一步是选择在持久化对象状态时应使用的格式（二进制、SOAP 或 XML）。每种可能性由以下类表示：

*   `BinaryFormatter`
*   `SoapFormatter`
*   `XmlSerializer`

`BinaryFormatter` 类型使用紧凑的二进制格式将对象的状态序列化到流中。此类型定义在 `System.Runtime.Serialization.Formatters.Binary` 命名空间中，该命名空间是 `mscorlib.dll` 的一部分。如果您想访问此类型，可以指定以下 C# `using` 指令：

```csharp
// 获取对 mscorlib.dll 中 BinaryFormatter 的访问权限。
using System.Runtime.Serialization.Formatters.Binary;
```

`SoapFormatter` 类型将对象的状态持久化为 SOAP 消息（用于与基于 SOAP 的 Web 服务之间传递消息的标准 XML 格式）。此类型定义在 `System.Runtime.Serialization.Formatters.Soap` 命名空间中，该命名空间定义在一个单独的程序集中。因此，要将对象图格式化为 SOAP 消息，您必须首先使用 Visual Studio 的“添加引用”对话框设置对 `System.Runtime.Serialization.Formatters.Soap.dll` 的引用，然后指定以下 C# `using` 指令：

```csharp
// 必须引用 System.Runtime.Serialization.Formatters.Soap.dll。
using System.Runtime.Serialization.Formatters.Soap;
```

最后，如果您想将对象树持久化为 XML 文档，可以使用 `XmlSerializer` 类型。要使用此类型，您需要指定正在使用 `System.Xml.Serialization` 命名空间，并设置对程序集 `System.Xml.dll` 的引用。幸运的是，所有 Visual Studio 项目模板都会自动引用 `System.Xml.dll`；因此，您只需使用以下命名空间：

```csharp
// 定义在 System.Xml.dll 中。
using System.Xml.Serialization;
```

## IFormatter 和 IRemotingFormatter 接口

无论您选择使用哪种格式化程序，请注意它们都直接派生自 `System.Object`，因此它们不共享来自序列化中心基类的公共成员集。但是，`BinaryFormatter` 和 `SoapFormatter` 类型确实通过实现 `IFormatter` 和 `IRemotingFormatter` 接口来支持公共成员（奇怪的是，`XmlSerializer` 两者都不实现）。

`System.Runtime.Serialization.IFormatter` 定义了核心的 `Serialize()` 和 `Deserialize()` 方法，这些方法负责将对象图移入和移出特定流。除了这些成员之外，`IFormatter` 还定义了以下一些属性，实现类型在后台使用这些属性：

```csharp
public interface IFormatter
{
  SerializationBinder Binder { get; set; }
  StreamingContext Context { get; set; }
  ISurrogateSelector SurrogateSelector { get; set; }
  object Deserialize(Stream serializationStream);
  void Serialize(Stream serializationStream, object graph);
}
```

`System.Runtime.Remoting.Messaging.IRemotingFormatter` 接口（由 .NET 远程处理层在内部使用）以更适合分布式持久化的方式重载了 `Serialize()` 和 `Deserialize()` 成员。请注意，`IRemotingFormatter` 派生自更通用的 `IFormatter` 接口。

```csharp
public interface IRemotingFormatter : IFormatter
{
  object Deserialize(Stream serializationStream, HeaderHandler handler);
  void Serialize(Stream serializationStream, object graph, Header[] headers);
}
```

尽管在大多数序列化工作中，你可能不需要直接与这些接口交互，但请记住，基于接口的多态性允许你使用 `IFormatter` 引用来持有 `BinaryFormatter` 或 `SoapFormatter` 的实例。因此，如果你想构建一个能够使用其中任何一个类来序列化对象图的方法，可以编写如下代码：

```csharp
static void SerializeObjectGraph(IFormatter itfFormat,
                                 Stream destStream, object graph)
{
  itfFormat.Serialize(destStream, graph);
}
```

## 格式化程序之间的类型保真度

这三种格式化程序最明显的区别在于对象图持久化到流的方式（二进制、SOAP 或 XML）。你还应该注意一些更细微的区别点，特别是格式化程序如何处理类型保真度。当你使用 `BinaryFormatter` 类型时，它不仅会持久化对象图中对象的字段数据，还会持久化每个类型的完全限定名称以及定义程序集的完整名称（名称、版本、公钥标记和区域性）。这些额外的数据点使得 `BinaryFormatter` 成为在跨机器边界按值传输对象（例如，作为完整副本）时，面向 .NET 中心化应用的理想选择。

`SoapFormatter` 通过使用 XML 命名空间来持久化源程序集的痕迹。例如，回想一下本章前面的 `Person` 类型。如果该类型被持久化为 SOAP 消息，你会发现 `Person` 的起始元素由生成的 `xmlns` 限定。请考虑以下部分定义，特别注意 `a1` XML 命名空间：

```xml
<a1:Person id="ref-1" xmlns:a1=
  "http://schemas.microsoft.com/clr/nsassem/SimpleSerialize/MyApp%2C%20
  Version%3D1.0.0.0%2C%20Culture%3Dneutral%2C%20PublicKeyToken%3Dnull">
  <isAlive>true</isAlive>
  <personAge>21</personAge>
  <fName id="ref-3">Mel</fName>
</a1:Person>
```

然而，`XmlSerializer` *不*试图保留完整的类型保真度；因此，它不会记录类型的完全限定名称或源程序集。乍一看，这似乎是一个限制，但 XML 序列化被经典的 .NET Web 服务所使用，这些服务可以被任何平台（不仅仅是 .NET）上的客户端调用。这意味着序列化完整的 .NET 类型元数据是没有意义的。以下是 `Person` 类型可能的 XML 表示形式：

```xml
<?xml version="1.0"?>
<Person xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <isAlive>true</isAlive>
  <PersonAge>21</PersonAge>
  <FirstName>Frank</FirstName>
</Person>
```

如果你希望以任何操作系统（例如 Windows、Mac OS X 和各种 Linux 发行版）、应用程序框架（例如 .NET、Java Enterprise Edition 和 COM）或编程语言都能使用的方式持久化对象状态，那么你就不希望保持完整的类型保真度，因为你不能假设所有可能的接收者都能理解 .NET 特定的数据类型。鉴于此，当你需要确保持久化的对象树具有尽可能广泛的覆盖范围时，`SoapFormatter` 和 `XmlSerializer` 是理想的选择。

## 使用 BinaryFormatter 序列化对象

你可以使用 `BinaryFormatter` 类型来演示将 `JamesBondCar` 的实例持久化到物理文件是多么容易。同样，需要了解的 `BinaryFormatter` 类型的两个关键方法是 `Serialize()` 和 `Deserialize()`。

* `Serialize()`：将对象图作为字节序列持久化到指定的流中

* `Deserialize()`：将持久化的字节序列转换为对象图

假设你已经创建了一个 `JamesBondCar` 实例，修改了一些状态数据，并希望将你的间谍车持久化到一个 `*.dat` 文件中。首先创建 `*.dat` 文件本身。你可以通过创建 `System.IO.FileStream` 类型的实例来实现这一点。此时，你可以创建一个 `BinaryFormatter` 实例，并将 `FileStream` 和要持久化的对象图传递给它。请考虑以下 `Main()` 方法：

```csharp
// 确保导入 System.Runtime.Serialization.Formatters.Binary
// 和 System.IO 命名空间。
static void Main(string[] args)
{
  Console.WriteLine("***** 对象序列化乐趣多 *****\n");

// 创建一个 JamesBondCar 并设置状态。
  JamesBondCar jbc = new JamesBondCar();
  jbc.canFly = true;
  jbc.canSubmerge = false;
  jbc.theRadio.stationPresets = new double[]{89.3, 105.1, 97.1};
  jbc.theRadio.hasTweeters = true;

// 现在将汽车以二进制格式保存到特定文件。
  SaveAsBinaryFormat(jbc, "CarData.dat");
  Console.ReadLine();
}
```

你可以像这样实现 `SaveAsBinaryFormat()` 方法：

```csharp
static void SaveAsBinaryFormat(object objGraph, string fileName)
{
  // 将对象以二进制格式保存到名为 CarData.dat 的文件中。
  BinaryFormatter binFormat = new BinaryFormatter();

using(Stream fStream = new FileStream(fileName,
        FileMode.Create, FileAccess.Write, FileShare.None))
  {
    binFormat.Serialize(fStream, objGraph);
  }
  Console.WriteLine("=> 汽车已以二进制格式保存！");
}
```

`BinaryFormatter.Serialize()` 方法是负责组合对象图并将字节序列移动到某个 `Stream` 派生类型的成员。在本例中，该流恰好是一个物理文件。你也可以将对象类型序列化到任何 `Stream` 派生类型，例如内存位置或网络流。

运行程序后，你可以通过导航到当前项目的 `\bin\Debug` 文件夹来查看代表 `JamesBondCar` 实例的 `CarData.dat` 文件的内容。图 20-5 显示了在 Visual Studio 中打开的这个文件。

![9781484213339_Fig20-05.jpg](img/image01789.jpeg)

图 20-5. 使用 BinaryFormatter 序列化的 JamesBondCar

## 使用 BinaryFormatter 反序列化对象

现在假设你想将持久化的`JamesBondCar`从二进制文件读回到一个对象变量中。在以编程方式打开`CarData.dat`（使用`File.OpenRead()`方法）之后，你可以调用`BinaryFormatter`的`Deserialize()`方法。请注意，`Deserialize()`返回一个通用的`System.Object`类型，因此你需要进行显式强制转换，如下所示：

```csharp
static void LoadFromBinaryFile(string fileName)
{
  BinaryFormatter binFormat = new BinaryFormatter();

// 从二进制文件读取 JamesBondCar。
  using(Stream fStream = File.OpenRead(fileName))
  {
    JamesBondCar carFromDisk =
      (JamesBondCar)binFormat.Deserialize(fStream);
    Console.WriteLine("这辆车能飞吗？: {0}", carFromDisk.canFly);
  }
}
```

请注意，当你调用`Deserialize()`时，需要传递代表持久化对象图位置的`Stream`派生类型。一旦你将对象强制转换回正确的类型，你会发现状态数据已从保存对象时保留下来。

## 使用 SoapFormatter 序列化对象

你的下一个格式化程序选择是`SoapFormatter`类型，它可以将数据序列化到正确的 SOAP 信封中。简而言之，简单对象访问协议（SOAP）定义了一个标准过程，通过该过程，你可以以平台和操作系统无关的方式调用方法。

假设你已添加对`System.Runtime.Serialization.Formatters.Soap.dll`程序集的引用（并导入了`System.Runtime.Serialization.Formatters.Soap`命名空间），则只需将每个出现的`BinaryFormatter`替换为`SoapFormatter`，即可将`JamesBondCar`作为 SOAP 消息持久化和检索。考虑`Program`类的以下新方法，该方法以 SOAP 格式将对象序列化到本地文件：

```csharp
// Be sure to import System.Runtime.Serialization.Formatters.Soap
// and reference System.Runtime.Serialization.Formatters.Soap.dll.
static void SaveAsSoapFormat (object objGraph, string fileName)
{
  // Save object to a file named CarData.soap in SOAP format.
  SoapFormatter soapFormat = new SoapFormatter();

  using(Stream fStream = new FileStream(fileName,
      FileMode.Create, FileAccess.Write, FileShare.None))
  {
    soapFormat.Serialize(fStream, objGraph);
  }
  Console.WriteLine("=> Saved car in SOAP format!");
}
```

和之前一样，使用`Serialize()`和`Deserialize()`将对象图移入和移出流。如果在`Main()`中调用此方法并运行应用程序，则可以打开生成的`*.soap`文件。在这里，你可以找到标记当前`JamesBondCar`状态值的 XML 元素，以及通过使用`#ref`标记（参见图 20-6）表示的图中对象之间的关系。

![9781484213339_Fig20-06.jpg](img/image01790.jpeg)

图 20-6. 使用`SoapFormatter`序列化的`JamesBondCar`

## 使用`XmlSerializer`序列化对象

除了 SOAP 和二进制格式化程序之外，`System.Xml.dll`程序集还提供了第三种格式化程序`System.Xml.Serialization.XmlSerializer`。你可以使用此格式化程序将给定对象的*公共*状态持久化为纯 XML，而不是包装在 SOAP 消息中的 XML 数据。使用此类型与使用`SoapFormatter`或`BinaryFormatter`类型略有不同。考虑以下代码，该代码假设你已导入`System.Xml.Serialization`命名空间：

```csharp
static void SaveAsXmlFormat(object objGraph, string fileName)
{
  // Save object to a file named CarData.xml in XML format.
  XmlSerializer xmlFormat = new XmlSerializer(typeof(JamesBondCar));

  using(Stream fStream = new FileStream(fileName,
      FileMode.Create, FileAccess.Write, FileShare.None))
  {
    xmlFormat.Serialize(fStream, objGraph);
  }
  Console.WriteLine("=> Saved car in XML format!");
}
```

关键区别在于`XmlSerializer`类型要求你指定表示要序列化的类的类型信息。如果你查看新生成的 XML 文件（假设你在`Main()`中调用了这个新方法），你将找到如下所示的 XML 数据：

```xml
<?xml version="1.0"?>
<JamesBondCar xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <theRadio>
    <hasTweeters>true</hasTweeters>
    <hasSubWoofers>false</hasSubWoofers>
    <stationPresets>
      <double>89.3</double>
      <double>105.1</double>
      <double>97.1</double>
    </stationPresets>
    <radioID>XF-552RR6</radioID>
  </theRadio>
  <isHatchBack>false</isHatchBack>
  <canFly>true</canFly>
  <canSubmerge>false</canSubmerge>
</JamesBondCar>
```

![Image](img/image01664.jpeg) **注意** `XmlSerializer`要求对象图中所有序列化的类型都支持默认构造函数（因此，如果你定义了自定义构造函数，请务必将其添加回来）。如果不满足此条件，你将在运行时收到`InvalidOperationException`。

## 控制生成的 XML 数据

如果你有 XML 技术背景，你就会知道确保 XML 文档中的数据符合一组建立数据*有效性*的规则通常至关重要。需要理解的是，*有效的*XML 文档与 XML 元素的语法正确性（例如，所有开始元素都必须有结束元素）无关。相反，有效文档符合约定的格式化规则（例如，字段`X`必须表示为属性而不是子元素），这些规则通常由 XML 架构或文档类型定义（DTD）文件定义。

默认情况下，`XmlSerializer`将所有公共字段/属性序列化为 XML 元素，而不是 XML 属性。如果你想控制`XmlSerializer`如何生成最终的 XML 文档，你可以使用`System.Xml.Serialization`命名空间中的任意数量的附加.NET 属性来修饰类型。表 20-12 记录了一些（但不是全部）影响 XML 数据如何编码到流的.NET 属性。

表 20-12. `System.Xml.Serialization`命名空间的部分属性

| .NET 属性 | 含义 |
| --- | --- |
| `[XmlAttribute]` | 你可以在类的公共字段或属性上使用此.NET 属性，以告诉`XmlSerializer`将数据序列化为 XML 属性（而不是子元素）。 |
| `[XmlElement]` | 该字段或属性将被序列化为你指定的名称的 XML 元素。 |
| `[XmlEnum]` | 此属性提供枚举成员的元素名称。 |

| `[XmlRoot]` | 此属性控制根元素的构建方式（命名空间和元素名称）。 |
| `[XmlText]` | 该属性或字段将被序列化为 XML 文本（即根元素的开始标签和结束标签之间的内容）。 |
| `[XmlType]` | 此属性提供 XML 类型的名称和命名空间。 |

这个简单的示例说明了`JamesBondCar`的字段数据当前如何持久化为 XML：

```xml
<?xml version="1.0" encoding="utf-8"?>
<JamesBondCar xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xmlns:xsd="http://www.w3.org/2001/XMLSchema">
...
  <canFly>true</canFly>
  <canSubmerge>false</canSubmerge>
</JamesBondCar>
```

如果你想指定一个自定义的 XML 命名空间来限定`JamesBondCar`，并将`canFly`和`canSubmerge`值编码为 XML 属性，你可以通过修改`JamesBondCar`的 C# 定义来实现，如下所示：

```csharp
[Serializable, XmlRoot(Namespace = "http://www.MyCompany.com")]
public class JamesBondCar : Car
{
  [XmlAttribute]
  public bool canFly;
  [XmlAttribute]
  public bool canSubmerge;
}
```

这将产生以下 XML 文档（注意开头的`<JamesBondCar>`元素）：

```xml
<?xml version="1.0"""?>
<JamesBondCar xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xmlns:xsd="http://www.w3.org/2001/XMLSchema"
  canFly="true" canSubmerge="false"
  xmlns="http://www.MyCompany.com">
...
</JamesBondCar>
```

当然，你可以使用许多其他 .NET 属性来控制`XmlSerializer`如何生成最终的 XML 文档。有关完整详细信息，请查阅 .NET Framework 4.6 SDK 文档中的`System.Xml.Serialization`命名空间。

## 序列化对象集合

现在你已经了解了如何将单个对象持久化到流中，接下来可以学习如何保存一组对象。你可能已经注意到，`IFormatter`接口的`Serialize()`方法不提供指定任意数量对象作为输入的方法（仅提供单个`System.Object`）。与此相关，`Deserialize()`的返回值同样是一个`System.Object`（`XmlSerializer`也存在相同的基本限制）。

```csharp
public interface IFormatter
{
...
  object Deserialize(Stream serializationStream);
  void Serialize(Stream serializationStream, object graph);
}
```

回顾一下，`System.Object`代表一个完整的对象树。因此，如果你传入一个已标记为`[Serializable]`且包含其他`[Serializable]`对象的对象，整个对象集将在单个方法调用中被持久化。幸运的是，你在`System.Collections`和`System.Collections.Generic`命名空间中找到的大多数类型都已标记为`[Serializable]`。因此，如果你想持久化一组对象，只需将所需集合添加到容器（例如普通数组、`ArrayList`或`List<T>`）中，然后将该对象序列化到你选择的流中。

现在，假设你想为`JamesBondCar`类添加一个双参数构造函数，以便设置一些状态数据（请注意，你按照`XmlSerializer`的要求添加回了默认构造函数）。

```csharp
[Serializable,
 XmlRoot(Namespace = "http://www.MyCompany.com")]
public class JamesBondCar : Car
{
  public JamesBondCar(bool skyWorthy, bool seaWorthy)
  {
    canFly = skyWorthy;
    canSubmerge = seaWorthy;
  }
  // XmlSerializer 要求有一个默认构造函数！
  public JamesBondCar(){}
...
}
```

有了这个，你现在可以持久化任意数量的`JamesBondCar`对象。

```csharp
static void SaveListOfCars()
{
  // 现在持久化一个 JamesBondCar 的 List<T>。
  List<JamesBondCar> myCars = new List<JamesBondCar>();
  myCars.Add(new JamesBondCar(true, true));
  myCars.Add(new JamesBondCar(true, false));
  myCars.Add(new JamesBondCar(false, true));
  myCars.Add(new JamesBondCar(false, false));

  using(Stream fStream = new FileStream("CarCollection.xml",
    FileMode.Create, FileAccess.Write, FileShare.None))
  {
    XmlSerializer xmlFormat = new XmlSerializer(typeof(List<JamesBondCar>));
    xmlFormat.Serialize(fStream, myCars);
  }
  Console.WriteLine("=> 已保存汽车列表！");
}
```

这里你使用了`XmlSerializer`，因此需要为根对象（本例中为`List<JamesBondCar>`）中的每个子对象指定类型信息。然而，如果你改用`BinaryFormatter`或`SoapFormatter`类型，逻辑会更加直接，如下所示：

```csharp
static void SaveListOfCarsAsBinary()
{
  // 将 ArrayList 对象 (myCars) 保存为二进制格式。
  List<JamesBondCar> myCars = new List<JamesBondCar>();

  BinaryFormatter binFormat = new BinaryFormatter();
  using(Stream fStream = new FileStream("AllMyCars.dat",
    FileMode.Create, FileAccess.Write, FileShare.None))
  {
    binFormat.Serialize(fStream, myCars);
  }
  Console.WriteLine("=> 已以二进制格式保存汽车列表！");
}
```

![Image](img/image01664.jpeg) **源代码** SimpleSerialize 应用程序包含在`Chapter 20`子目录中。

## 自定义 SOAP/二进制序列化过程

在大多数情况下，.NET 平台提供的默认序列化方案正是你所需要的。只需将`[Serializable]`属性应用于相关类型，并将对象树传递给你选择的格式化程序进行处理即可。然而，在某些情况下，你可能希望更深入地参与序列化过程中对象树的构建和处理方式。例如，你可能有一条业务规则，要求所有字段数据必须使用特定格式持久化，或者你可能需要向流中添加一些不直接映射到被持久化对象字段的额外数据位（例如时间戳和唯一标识符）。

当你希望更深入地参与对象序列化过程时，`System.Runtime.Serialization`命名空间提供了几种允许你这样做的类型。表 20-13 描述了一些你应该了解的核心类型。

### 表 20-13. System.Runtime.Serialization 命名空间核心类型

| 类型 | 含义 |
| --- | --- |
| `ISerializable` | 你可以在`[Serializable]`类型上实现此接口，以控制其序列化和反序列化。 |
| `ObjectIDGenerator` | 此类型为对象图中的成员生成 ID。 |

| `[OnDeserialized]` | 此属性允许你指定一个在对象反序列化后立即调用的方法。 |
| `[OnDeserializing]` | 此属性允许你指定一个在反序列化过程之前调用的方法。 |
| `[OnSerialized]` | 此属性允许你指定一个在对象序列化后立即调用的方法。 |
| `[OnSerializing]` | 此属性允许你指定一个在序列化过程之前调用的方法。 |
| `[OptionalField]` | 此属性允许你在一个类型上定义一个字段，该字段在指定的流中可能缺失。 |
| `[SerializationInfo]` | 本质上，这个类是一个属性包，维护着表示序列化过程中对象状态的名称-值对。 |

## 深入探讨对象序列化

在检查自定义序列化过程的各种方法之前，深入了解一下幕后发生的事情会很有帮助。当 `BinaryFormatter` 序列化一个对象图时，它负责将以下信息传输到指定的流中：

*   对象图中对象的完全限定名称（例如 `MyApp.JamesBondCar`）
*   定义对象图的程序集名称（例如 `MyApp.exe`）
*   一个 `SerializationInfo` 类的实例，其中包含对象图中成员维护的所有状态数据

在反序列化过程中，`BinaryFormatter` 使用相同的信息，利用从底层流中提取的信息来构建对象的相同副本。`SoapFormatter` 使用非常相似的过程。

![Image](img/image01664.jpeg) **注意** 回想一下，`XmlSerializer` 不会持久化类型的完全限定名称或定义程序集的名称；这种行为有助于使对象的状态尽可能具有可移植性。此类型只关心持久化公开的公共数据。

除了将所需数据移入和移出流之外，格式化程序还会分析对象图中的成员，以查找以下基础设施：

*   检查对象是否标记了 `[Serializable]` 属性。如果对象没有标记，则会抛出 `SerializationException`。
*   如果对象标记了 `[Serializable]`，则会检查该对象是否实现了 `ISerializable` 接口。如果是，则在该对象上调用 `GetObjectData()`。
*   如果对象没有实现 `ISerializable`，则使用默认序列化过程，序列化所有未标记为 `[NonSerialized]` 的字段。

除了确定类型是否支持 `ISerializable` 之外，格式化程序还负责发现相关类型是否支持带有 `[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]` 或 `[OnDeserialized]` 属性的成员。稍后你将检查这些属性的作用，但首先需要了解 `ISerializable` 的作用。

### 使用 ISerializable 自定义序列化

标记为 `[Serializable]` 的对象可以选择实现 `ISerializable` 接口。这样做可以让你“参与”序列化过程，并执行任何预处理或后处理数据格式化。

`ISerializable` 接口非常简单，因为它只定义了一个方法 `GetObjectData()`。

```
// 当你希望调整序列化过程时，
// 实现 ISerializable。
public interface ISerializable
{
  void GetObjectData(SerializationInfo info,
    StreamingContext context);
}
```

`GetObjectData()` 方法在序列化过程中由给定的格式化程序自动调用。该方法的实现会用一系列名称-值对填充传入的 `SerializationInfo` 参数，这些名称-值对（通常）映射到被持久化对象的字段数据。`SerializationInfo` 定义了重载的 `AddValue()` 方法的多种变体，以及一组允许类型获取和设置类型名称、定义程序集和成员计数的小型属性。以下是部分快照：

```
public sealed class SerializationInfo
{
  public SerializationInfo(Type type, IFormatterConverter converter);
  public string AssemblyName { get; set; }
  public string FullTypeName { get; set; }
  public int MemberCount { get; }
  public void AddValue(string name, short value);
  public void AddValue(string name, ushort value);
  public void AddValue(string name, int value);
...
}
```

实现 `ISerializable` 接口的类型还必须定义一个具有以下签名的特殊构造函数：

```
// You must supply a custom constructor with this signature
// to allow the runtime engine to set the state of your object.
[Serializable]
class SomeClass : ISerializable
{
  protected SomeClass (SerializationInfo si, StreamingContext ctx) {...}
  ...
}
```

请注意，此构造函数的可见性设置为 `protected`。这是允许的，因为格式化程序无论其可见性如何，都可以访问此成员。这些特殊构造函数通常被标记为 `protected`（或 `private`），以确保普通对象用户永远无法以这种方式创建对象。此构造函数的第一个参数是 `SerializationInfo` 类型的实例（您之前已经见过）。

此特殊构造函数的第二个参数是 `StreamingContext` 类型，它包含有关位来源的信息。`StreamingContext` 中最具信息量的成员是 `State` 属性，它表示来自 `StreamingContextStates` 枚举的一个值。该枚举的值表示当前流的基本组成。

除非您打算实现一些低级自定义远程处理服务，否则很少需要直接处理此枚举。尽管如此，以下是 `StreamingContextStates` 枚举的可能名称（有关完整详细信息，请查阅.NET Framework 4.6 SDK 文档）：

```
public enum StreamingContextStates
{
  CrossProcess,
  CrossMachine,
  File,
  Persistence,
  Remoting,
  Other,
  Clone,
  CrossAppDomain,
  All
}
```

现在让我们看看如何使用 `ISerializable` 自定义序列化过程。假设您有一个新的控制台应用程序项目（名为 `CustomSerialization`），该项目定义了一个包含两个 `string` 数据点的类类型。还假设您必须确保 `string` 对象以大写形式序列化到流中，并以小写形式从流中反序列化。为了处理此类规则，您可以像这样实现 `ISerializable`（请确保导入 `System.Runtime.Serialization` 命名空间）：

```
[Serializable]
class StringData : ISerializable
{
  private string dataItemOne = "First data block";
  private string dataItemTwo= "More data";

  public StringData(){}
  protected StringData(SerializationInfo si, StreamingContext ctx)
  {
    // Rehydrate member variables from stream.
    dataItemOne = si.GetString("First_Item").ToLower();
    dataItemTwo = si.GetString("dataItemTwo").ToLower();
  }

  void ISerializable.GetObjectData(SerializationInfo info, StreamingContext ctx)
  {
    // Fill up the SerializationInfo object with the formatted data.
    info.AddValue("First_Item", dataItemOne.ToUpper());
    info.AddValue("dataItemTwo", dataItemTwo.ToUpper());
  }
}
```

请注意，当您使用`GetObjectData()`方法填充`SerializationInfo`类型时，*不*要求数据点的名称与类型的内部成员变量完全相同。如果您需要进一步将类型的数据与持久化格式解耦，这显然会很有帮助。但请注意，您需要使用在`GetObjectData()`中分配的相同名称，从特殊的受保护构造函数中获取值。

要测试您的自定义，假设您想使用`SoapFormatter`持久化`MyStringData`的一个实例（因此请相应地更新您的程序集引用和导入），如下所示：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Custom Serialization *****");

// Recall that this type implements ISerializable.
  StringData myData = new StringData();

// Save to a local file in SOAP format.
  SoapFormatter soapFormat = new SoapFormatter();
  using(Stream fStream = new FileStream("MyData.soap",
    FileMode.Create, FileAccess.Write, FileShare.None))
  {
    soapFormat.Serialize(fStream, myData);
  }
  Console.ReadLine();
}
```

当您查看生成的`*.soap`文件时，您将看到字符串字段已以大写形式持久化，如下所示：

```
<SOAP-ENV:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:xsd="http://www.w3.org/2001/XMLSchema"
  xmlns:SOAP-ENC="http://schemas.xmlsoap.org/soap/encoding/"
  xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"
  xmlns:clr="http://schemas.microsoft.com/soap/encoding/clr/1.0"
  SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
<SOAP-ENV:Body>

<a1:StringData id="ref-1" ...>
    <First_Item id="ref-3">FIRST DATA BLOCK</First_Item>
    <dataItemTwo id="ref-4">MORE DATA</dataItemTwo>
  </a1:StringData>
  </SOAP-ENV:Body>

</SOAP-ENV:Envelope>
```

## 使用属性自定义序列化

虽然实现`ISerializable`接口是自定义序列化过程的一种方式，但自定义序列化过程的首选方式是定义带有任何新的序列化中心属性（`[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]`或`[OnDeserialized]`）的方法。使用这些属性比实现`ISerializable`更简单，因为您不需要手动与传入的`SerializationInfo`参数交互。相反，您可以在格式化程序操作类型时直接修改状态数据。

![Image](img/image01664.jpeg) **注意** 您可以在`System.Runtime.Serialization`命名空间中找到这些序列化属性。

当您定义带有这些属性的方法时，必须将这些方法定义为接收一个`StreamingContext`参数并且不返回任何内容（否则，您将收到运行时异常）。请注意，您不需要处理每个序列化中心属性，只需处理您想要拦截的序列化阶段即可。以下代码片段说明了这一点。这里，一个新的`[Serializable]`类型具有与`StringData`相同的要求，但这次您使用`[OnSerializing]`和`[OnDeserialized]`属性来处理：

```
[Serializable]
class MoreData
{
  private string dataItemOne = "First data block";
  private string dataItemTwo= "More data";

[OnSerializing]
  private void OnSerializing(StreamingContext context)
  {
    // Called during the serialization process.
    dataItemOne = dataItemOne.ToUpper();
    dataItemTwo = dataItemTwo.ToUpper();
  }

[OnDeserialized]
  private void OnDeserialized(StreamingContext context)
  {
    // Called when the deserialization process is complete.
    dataItemOne = dataItemOne.ToLower();
    dataItemTwo = dataItemTwo.ToLower();
  }
}
```

如果您序列化这个新类型，您将再次发现数据已以大写形式持久化，并以小写形式反序列化。

![Image](img/image01664.jpeg) **源代码** 你可以在 `Chapter 20` 子目录中找到 `CustomSerialization` 项目。

通过这个示例，你对对象序列化服务核心细节的探索（包括自定义该过程的各种方式）就完成了。如你所见，序列化和反序列化过程使得持久化大量数据变得容易，并且与使用 `System.IO` 命名空间中的各种读取器/写入器类相比，工作量更少。

## 总结

本章开始时，你研究了 `Directory(Info)` 和 `File(Info)` 类型的使用。如你所知，这些类允许你操作硬盘上的物理文件或目录。接着，你研究了许多派生自抽象 `Stream` 类的类。鉴于 `Stream` 派生类型操作的是原始字节流，`System.IO` 命名空间提供了许多读取器/写入器类型（例如 `StreamWriter`、`StringWriter` 和 `BinaryWriter`）来简化该过程。在此过程中，你还了解了 `DriveType` 提供的功能，学习了如何使用 `FileSystemWatcher` 类型监视文件，并了解了如何以异步方式与流进行交互。

本章还向你介绍了对象序列化服务的主题。如你所见，.NET 平台使用对象图来表示你想要持久化到流中的全部相关对象集。只要对象图中的每个成员都标记了 `[Serializable]` 特性，数据就会使用你选择的格式（二进制或 SOAP）进行持久化。

你还了解到，可以使用两种可能的方法来自定义开箱即用的序列化过程。首先，你学习了如何实现 `ISerializable` 接口（并支持一个特殊的私有构造函数），这使你能够更深入地参与格式化程序如何持久化提供的数据。其次，你学习了一组 .NET 特性，它们简化了自定义序列化的过程。你所需要做的就是在接受 `StreamingContext` 参数的成员上应用 `[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]` 或 `[OnDeserialized]` 特性，格式化程序就会相应地调用它们。