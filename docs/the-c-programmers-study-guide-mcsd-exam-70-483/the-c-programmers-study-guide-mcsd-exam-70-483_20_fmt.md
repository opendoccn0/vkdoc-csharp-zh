# 11. 序列化与反序列化

在与远程应用程序通信时，你经常需要与其他应用程序交换数据。数据的序列化和反序列化是在数据交换（接收或发送）之前完成的。

在本章中，我们将了解以下主题：

1.  序列化与反序列化
2.  二进制序列化
3.  XML 序列化
4.  JSON 序列化
5.  自定义序列化

## 序列化与反序列化

序列化和反序列化是序列化数据和反序列化数据的过程。C# 提供了不同的技术来执行这些过程。

### 序列化

将对象或对象图转换为字节流的过程称为序列化。它是将对象转换为字节或文本的过程，以便将其存储到任何类型的存储介质中或通过网络交换对象。

### 反序列化

将字节流转换回对象或对象图的过程称为反序列化。

### 图示说明

序列化和反序列化的过程如下图所示，通过该图你可以了解其基本执行方式：

![A430224_1_En_11_Fig1_HTML.jpg](img/A430224_1_En_11_Fig1_HTML.jpg)

图 11-1. 序列化与反序列化

### 解释说明

数据或对象的序列化和反序列化通常用于需要频繁与其他应用程序交换数据的场景。例如，当数据将要发送到 Web 服务或通过网络流传输时，你首先必须将数据转换为字节流，而在接收端，你必须将其从字节流转换回你关心的对象。这分别称为序列化和反序列化。

序列化后的对象以流的形式携带对象的数据，以及对象类型的信息，即其版本、区域性和程序集名称。

.NET Framework 提供了类来帮助你序列化和反序列化对象，并为你提供了配置自己对象的方法。

默认情况下，.NET Framework 提供了三种序列化/反序列化机制：

1.  `BinaryFormatter`
2.  `XmlSerializer`
3.  `DataContractSerializer`

`BinaryFormatter` 是一种用于以二进制格式序列化和反序列化数据的序列化器。`XmlSerializer` 用于将对象序列化和反序列化为 XML 文档。此序列化器使你能够控制对象如何编码为 XML。`DataContractSerializer` 也用于通过使用提供的数据协定将对象序列化为 XML 流。

还有其他序列化器根据其用途用于序列化和反序列化数据，例如：

1.  `DataContractJsonSerializer`：将对象序列化为 JavaScript 对象表示法 (JSON) 并将 JSON 数据反序列化为对象。
2.  `JavaScriptSerializer`：为启用 AJAX 的应用程序序列化和反序列化对象。

我们将根据考试参考 70-483 的观点来解释这些序列化机制。

**注意：** 方法不会被序列化，因为序列化仅序列化对象存储的数据。

## 二进制序列化

二进制序列化以二进制格式序列化对象、数据或对象图。

二进制序列化使用二进制编码进行序列化，以生成紧凑的序列化数据，用于存储或基于套接字的网络流。

二进制序列化后的对象包含序列化数据以及对象的类型信息，包括版本、公钥令牌、区域性和程序集名称。

**注意：** 二进制序列化依赖于 .NET 平台，即，要将二进制序列化后的对象或数据从一个应用程序交换到另一个应用程序，两个应用程序必须都在 .NET 平台上。

### 使用二进制序列化器

二进制序列化器使用 `BinaryFormatter` 类来实现二进制序列化。它比其他序列化方式更安全。要执行此类序列化，你只需使用 `SerializableAttribute` 标记一个项。之后，你需要使用二进制序列化器的实例来序列化对象或对象图。以下是二进制序列化中使用的命名空间：

1.  `System.Runtime.Serialization`
2.  `System.Runtime.Serialization.Formatters.Binary`

你可以根据需要将对象序列化到文件、内存或数据库中。

清单 11-1 展示了如何配置一个对象进行二进制序列化，将其序列化到文件中，然后再反序列化为一个对象。

代码片段

```csharp
[Serializable]
public class Teacher
{
    public int ID { get; set; }
    public string Name { get; set; }
    public decimal Salary { get; set; }
}

//创建实例并初始化
Teacher teacher = new Teacher()
{
    ID = 1,
    Name = "Ijaz",
    Salary = 1000
};

//二进制序列化器
BinaryFormatter formatter = new BinaryFormatter();

//创建 Sample.bin（二进制文件）以存储二进制序列化数据
using (FileStream file = new FileStream("Sample.bin", FileMode.Create))
{
    //此函数将 "teacher"（对象）序列化到 "file"（文件）中
    formatter.Serialize(file, teacher);
}
Console.WriteLine("二进制序列化成功完成！");

//二进制反序列化
using (FileStream file = new FileStream("Sample.bin", FileMode.Open))
{
    Teacher dteacher = (Teacher)formatter.Deserialize(file);
}
Console.WriteLine("二进制反序列化成功完成！");
```

清单 11-1. 二进制序列化

解释

在二进制序列化中，所有字段都可以被序列化，即使是私有字段也不例外。你可以通过使用 `NonSerialized` 属性来防止字段被序列化。例如，你不想序列化 `Teacher` 的 `Salary` 字段。可以这样做：

```csharp
[Serializable]
public class Teacher
{
    public int ID { get; set; }
    public string Name { get; set; }
    [NonSerialized]
    public decimal Salary;
}
```

二进制序列化比其他序列化方式更严格。当二进制序列化器找不到特定字段时，它会抛出异常。你可以使用 `OptionalFieldAttribute` 来确保二进制序列化器知道该字段是在后续版本中添加的，并且当前序列化的对象不包含此字段。

注意

在二进制反序列化期间，构造函数不会执行。

## XML 序列化

XML 序列化将对象序列化为 XML 格式或 XML 流。在 XML 序列化中，只有公共字段或属性可以被序列化。与二进制序列化不同，它不包含序列化对象的类型信息。例如，如果你有一个类型为 `Teacher` 的序列化对象，则无法保证它会被反序列化为 `Teacher` 类型的对象。这就是 XML 序列化不存储对象类型信息的原因。

根据 MSDN 的说法：

* XML 序列化不会转换方法、索引器、私有字段或只读属性（只读集合除外）。若要序列化对象的所有字段和属性（包括公共和私有），请使用 `DataContractSerializer` 而不是 XML 序列化。

### 使用 XML 序列化器

XML 序列化使用 `XmlSerializer` 类来实现 XML 序列化。`XmlSerializer` 不如 `BinarySerializer` 严格，但其性能并非最佳。它也不维护对象的信息，并且你无法序列化私有字段。

要执行 XML 序列化，你需要使用 `Serializable` 属性标记你的类型，这告诉 .NET 框架该类型应该是可序列化的。它会检查你的对象和对象图（它引用的所有对象），以确保它将序列化所有连接的对象。

提示

XML 序列化可以在不指定类型上的 `Serializable` 属性的情况下完成，但这不是好方法。

清单 11-2 展示了如何配置一个对象进行 XML 序列化，将其序列化到文件中，然后再反序列化为一个对象。

代码片段

### 使用 `XmlSerializer`

```csharp
[Serializable]
public class Teacher
{
    public int ID { get; set; }
    public string Name { get; set; }
    public long Salary { get; set; }
}
XmlSerializer xml = new XmlSerializer(typeof(Teacher));
using (var stream = new FileStream("Sample.xml", FileMode.Create))
{
    xml.Serialize(stream, t);
}
Console.WriteLine("数据已序列化！");
Teacher teacher = null;
using (var stream = new FileStream("Sample.xml", FileMode.Open))
{
    XmlSerializer xml = new XmlSerializer(typeof(Teacher));
    teacher = (Teacher)xml.Deserialize(stream);
}
Console.WriteLine(teacher.ID);
Console.WriteLine(teacher.Name);
Console.WriteLine(teacher.Salary);
Console.WriteLine("数据已反序列化！");
```

清单 11-2. 使用 `XmlSerializer` 进行 XML 序列化

#### 序列化对象

XML 格式的序列化对象如下所示：

```xml
<?xml version="1.0"?>
<Teacher xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <ID>1</ID>
  <Name>Ahsan</Name>
  <Salary>10000</Salary>
</Teacher>
```

#### 解释

可以使用 `System.Xml.Serialization` 命名空间提供的属性来配置 XML 序列化，从而对要序列化的类型获得更多控制。以下是常用的重要属性（及其用途）：

1.  `XmlRoot`：应用于类型，告诉编译器这将是 XML 中序列化对象的主节点/父节点。

2.  `XmlAttribute`：应用于任何映射到其父节点属性的公共字段。

3.  `XmlElement`：应用于任何映射到父节点元素的公共字段。

4.  `XmlIgnore`：应用于任何不会被序列化的公共字段。

5.  `XmlArray`、`XmlArrayItem`：这两个属性（`XmlArray` 和 `XmlArrayItem`）可以应用于类型集合的任何公共字段以进行序列化。

默认情况下，类型的每个公共字段都作为 `XmlElement` 序列化。使用上述属性，你可以将对象映射为适当的 XML 格式。

清单 11-3 展示了如何进一步配置你的类型以进行 XML 序列化。

#### 代码片段

```csharp
[Serializable]
[XmlRoot("Teacher")]
public class teacherClass
{
    [XmlAttribute("ID")]
    public int id { get; set; }
    [XmlElement("Name")]
    public string name { get; set; }
    [XmlIgnore]
    public long salary { get; set; }
    [XmlElement("Students")]
    public studentClass st { get; set; }
}
[Serializable]
public class studentClass
{
    [XmlAttribute("RollNo")]
    public int rollno { get; set; }
    [XmlElement("Marks")]
    public int marks { get; set; }
}
//序列化
teacherClass t = new teacherClass
{
    id = 2,
    name = "Ahsan",
    salary = 20000,
    st = new studentClass
    {
        rollno = 1,
        marks = 50
    }
};
XmlSerializer xml = new XmlSerializer(typeof(teacherClass));
using (var stream = new FileStream("Sample.xml", FileMode.Create))
{
    xml.Serialize(stream, t);
}
Console.WriteLine("数据已序列化！");
//反序列化
teacherClass teacher = null;
using (var stream = new FileStream("Sample.xml", FileMode.Open))
{
    XmlSerializer xml = new XmlSerializer(typeof(teacherClass));
    teacher = (teacherClass)xml.Deserialize(stream);
}
Console.WriteLine(teacher.id);
Console.WriteLine(teacher.name);
Console.WriteLine(teacher.salary);
Console.WriteLine(teacher.st.rollno);
Console.WriteLine(teacher.st.marks);
Console.WriteLine("数据已反序列化！");
```

清单 11-3. 受控的 XML 序列化

#### 序列化对象

XML 格式的序列化对象如下所示：

```xml
<?xml version="1.0"?>
<Teacher ID="2">
  <Name>Ahsan</Name>
  <Students RollNo="1">
    <Marks>50</Marks>
  </Students>
</Teacher>
```

这是对 `teacherClass` 对象及其所有连接对象（对象图）的序列化。

如代码所示，你也可以配置属性以对要序列化的对象获得更多控制。

**注意：** 类型必须是公共的才能进行 XML 序列化，因为 `XmlSerializer` 仅序列化公共类型或成员。

### 使用 `DataContractSerializer`

`DataContractSerializer` 使用提供的数据协定将对象序列化为 XML 格式。在使用 WCF 时，你的类型会被序列化，以便可以发送到其他应用程序。此序列化由 `DataContractSerializer` 或 `DataContractJsonSerializer`（将在下一节讨论）完成。

`DataContractSerializer` 和 `XmlSerializer` 的主要区别在于：

1.  你使用 `DataContract` 属性，而不是 `Serializable` 属性。

2.  与 `XmlSerializer` 不同，成员默认不会被序列化。

3.  所有你想要序列化的成员都必须显式地用 `DataMember` 属性标记。

4.  要忽略某个成员不被序列化，你使用 `IgnoreDataMember` 属性，而不是 `XmlIgnore`。

5.  私有字段也可以被 `DataContractSerializer` 序列化，这在 `XmlSerializer` 中是不可能的。

6.  在 `DataContractSerializer` 中，你使用 `WriteObject()` 方法来序列化对象，使用 `ReadObject()` 方法将流反序列化为对象。

**注意：** WCF 使用 `DataContractSerializer` 作为默认的序列化器。

清单 11-4 展示了如何序列化和反序列化一个对象。

```
[DataContract]
public class Teacher
{
    [DataMember]
    private int id = 1;
    [DataMember]
    public string name { get; set; }
    [IgnoreDataMember]
    public long salary { get; set; }
}
//Serialization
DataContractSerializer dataContract = new DataContractSerializer(typeof(Teacher));
using (var stream = new FileStream("Sample.xml", FileMode.Create))
{
    dataContract.WriteObject(stream, t);
}
Console.WriteLine("Data has been Serialized!");
//Deserialization
Teacher teacher = null;
DataContractSerializer dataContract = new DataContractSerializer(typeof(Teacher));
using (var stream = new FileStream("Sample.xml", FileMode.Open))
{
    teacher = (Teacher)dataContract.ReadObject(stream);
}
Console.WriteLine("Data has been Deserialized!");
```

*清单 11-4. 使用 `DataContractSerializer` 进行 XML 序列化*

你可以像使用 `XmlSerializer` 和 `BinarySerializer`（`BinaryFormatter`）一样，使用 `System.Runtime.Serialization` 命名空间中的 `DataContractSerializer`，区别在于用于序列化和反序列化的属性或方法。

**注意：** WCF（Windows Communication Foundation）是一个用于构建面向服务应用程序的框架。此主题将在第 13 章“访问远程数据”中讨论。

## JSON 序列化

JSON 序列化将对象序列化为 JSON（JavaScript Object Notation）格式，这是一种高效的编码格式，在客户端（浏览器）和启用 AJAX 的 Web 服务之间发送少量数据时特别有用。

当你在通过 AJAX 启用的端点公开的服务操作中使用 `DataContract` 类型时，JSON 序列化由 WCF 自动处理。

然而，在某些情况下，你可能需要手动使用 JSON 序列化来执行此序列化，因为这是一种更轻量级的介质，可以将数据存储到某些存储中或通过网络发送。

### 使用 `DataContractJsonSerializer`

`DataContractJsonSerializer` 用于将对象转换为 JSON 数据，并将 JSON 数据转换回对象。`DataContractJsonSerializer` 是 .NET 在 `System.Runtime.Serialization.Json` 命名空间中提供的一个类。

与 `DataContractSerializer` 类似，`DataContractJsonSerializer` 提供了用于序列化的 `WriteObject()` 方法和用于反序列化的 `ReadObject()` 方法。JSON 序列化的其余过程与其他序列化器相同。它主要与 WCF 一起使用。

清单 11-5 展示了使用 `DataContractJsonSerializer` 进行 JSON 序列化。

```
[DataContract]
public class Teacher
{
    [DataMember]
    private int id = 1;
    [DataMember]
    public string name { get; set; }
    [DataMember]
    public long salary { get; set; }
}
//Serialization
DataContractJsonSerializer dataContract = new DataContractJsonSerializer(typeof(Teacher));
using (var stream = new FileStream("Sample.json", FileMode.Create))
{
    dataContract.WriteObject(stream, t);
}
Console.WriteLine("Data has been Serialized!");
//Deserialization
Teacher teacher = null;
DataContractJsonSerializer dataContract = new DataContractJsonSerializer(typeof(Teacher));
using (var stream = new FileStream("Sample.json", FileMode.Open))
{
    teacher = (Teacher)dataContract.ReadObject(stream);
}
Console.WriteLine("Data has been Deserialized!");
```

*清单 11-5. 使用 `DataContractJsonSerializer` 进行 JSON 序列化*

序列化后的对象：

```
{"id":1,"name":"Ahsan","salary":20000}
```

私有成员在 JSON 序列化中也会被序列化。

**注意：** `DataContractJsonSerializer` 支持与 `DataContractSerializer` 相同的类型。

### 使用 `JavaScriptSerializer`

`JavaScriptSerializer` 是 .NET 在 `System.Web.Extension` 程序集中的 `System.Web.Script.Serialization` 命名空间中提供的一个类，用于为启用 AJAX 的应用程序将对象序列化和反序列化为 JSON 格式。

清单 11-6 展示了一个如何使用 `JavaScriptSerializer` 序列化和反序列化对象的基本示例。

**注意：** 使用 `JavaScriptSerializer` 时，对象的类型不需要任何属性即可被序列化。

```
private class Teacher
{
    private int id { get; set; }
    public string name { get; set; }
    public long salary { get; set; }
}
//Serialization
JavaScriptSerializer dataContract = new JavaScriptSerializer();
string serializedDataInStringFormat = dataContract.Serialize(steacher);
Console.WriteLine("Data has been Serialized!");
//Deserialization
Teacher dteacher = null;
dteacher = dataContract.Deserialize(serializedDataInStringFormat);
Console.WriteLine("Data has been Deserialized!");
```

*清单 11-6. 使用 `JavaScriptSerializer` 进行 JSON 序列化*

**注意：** 使用 `JavaScriptSerializer` 进行 JSON 序列化时，私有成员无法被序列化。

## 自定义序列化

自定义序列化允许对象控制其自身的序列化和反序列化。实现自定义序列化的一种方法是在对象的类型上实现 `ISerializable` 接口。

### 使用 `ISerializable`

`ISerializable` 是一个允许你实现自定义序列化的接口。该接口涉及 `GetObjectData()` 方法和一个在对象反序列化时使用的特殊构造函数。

清单 11-7 展示了自定义序列化。

```
[Serializable]
public class Teacher : ISerializable
{
    public int ID { get; set; }
    public string Name { get; set; }
    public Teacher()
    {
    }
    protected Teacher(SerializationInfo info, StreamingContext context)
    {
        this.ID = info.GetInt32("IDKey");
        this.Name = info.GetString("NameKey");
    }
    [SecurityPermissionAttribute(SecurityAction.Demand, SerializationFormatter = true)]
    public void GetObjectData(SerializationInfo info, StreamingContext context)
    {
        info.AddValue("IDKey", 1);
        info.AddValue("NameKey", "Hamza");
    }
}
```

*清单 11-7. 使用 `ISerializable` 接口进行自定义序列化*

#### 说明

`GetObjectData()` 方法在序列化期间被调用，你需要填充方法调用提供的 `SerializationInfo`。在 `SerializationInfo` 对象的 `AddValue()` 方法中，将要序列化的变量或值与其关联的名称一起添加。你可以使用任何文本作为与值或变量关联的名称。你可以在 `SerializationInfo` 对象中添加方法调用提供的任意数量或少量变量。这些提供的变量或值将被序列化。在反序列化时，会调用一个特殊的构造函数，并通过调用 `SerializationInfo` 对象的 `Get` 方法来反序列化序列化的值。

## 序列化性能对比

下表展示了不同序列化技术在数据大小（以字节为单位）以及序列化/反序列化对象或对象图所需时间（以毫秒为单位）方面的性能概况：

**表 11-1.** 不同序列化技术的性能对比

| | 二进制 | XML | 数据协定 |
| --- | --- | --- | --- |
| 大小（小） | 669 | 298 | 370 |
| 序列化 | 0.0210 | 0.0218 | 0.004 |
| 反序列化 | 0.0194 | 0.0159 | 0.0127 |
| 大小（大） | 204,793 | 323,981 | 364,299 |
| 序列化 | 13.7000 | 5.5080 | 4.4438 |
| 反序列化 | 19.3976 | 7.8893 | 11.4690 |

## 总结

1.  将对象或对象图转换为字节流的过程称为序列化，其逆过程称为反序列化。

2.  二进制序列化通过使用 `Serializable` 特性执行。它比其他序列化方式更安全，但仅限于 .NET 平台。

3.  XML 序列化仅序列化公共成员，且不限于 .NET 平台。与人类不可读的二进制序列化对象相比，XML 序列化后的对象是可读的。

4.  `XmlSerializer` 和 `DataContractSerializer`：这两个类都可用于 XML 序列化。

5.  JSON 序列化被认为是一种快速的序列化方法。与 XML 和二进制序列化相比，它更轻量。与 XML 序列化一样，你只能序列化公共成员。

6.  `DataContractJsonSerializer` 和 `JavaScriptSerializer`：这两个类都可用于 JSON 序列化。

7.  通过实现 `ISerializable` 接口，也可以执行自定义序列化。

## 代码挑战

### 挑战 1：执行反序列化

你有一个 XML 格式的序列化数据示例文件（取自 MSDN）；你需要使用适当的反序列化技术来反序列化这些数据。

## 实践考试题

### 问题 1

你正在开发一个应用程序，该程序使用 JSON 从互联网检索 `Person` 类型的数据。到目前为止，你已经编写了以下用于接收数据的函数：

```
serializer.Deserialize(json);
```

在此函数之前，你应该使用哪段代码？

```
A) DataContractJsonSerializer serializer = new DataContractJsonSerializer(typeof(Person));
B) DataContractSerializer serializer = new DataContractSerializer(typeof(Person));
C) JavaScriptSerializer serializer = new JavaScriptSerializer();
D) NetDataContractSerializer serializer = new NetDataContractSerializer();
```

### 问题 2

你需要将大量数据存储到一个文件中。你认为哪种序列化器更好？

1.  `XmlSerializer`

2.  `DataContractSerializer`

3.  `DataContractJsonSerializer`

4.  `BinaryFormatter`

5.  `JavaScriptSerializer`

### 问题 3

你想以二进制格式序列化数据，但某些成员不需要被序列化。你应该使用哪个特性？

1.  `XmlIgnore`

2.  `NotSerialized`

3.  `NonSerialized`

4.  `Ignore`

### 答案

1.  C

2.  D

3.  C