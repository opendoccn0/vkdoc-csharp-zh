# 4. 序列化

有时，你的程序是唯一处理 XML 的程序，例如配置文件或某种 XML 数据存储。在这种情况下，使用 LINQ to XML 或 `XmlDocument` 来加载、操作和保存 XML 可能会很繁琐，尤其是当你确切知道 XML 的内容时。如果是这种情况，你可以使用序列化来保存和读取 XML。正如我之前提到的，只有当你独自使用这个 XML 文档时，这种技术才合适。

## 创建模型

在能够序列化 XML 之前，必须先有一个模型。序列化完全基于属性，因此你只需将属性添加到你的类以及你想要序列化的内容即可。我们将继续前面章节中介绍的图书馆主题，创建一个用于序列化的图书模型。

```csharp
[Serializable]
public class Book
{
    public string Title { get; set; }
    public string Author { get; set; }
    public DateTime Year { get; set; }
}
```

由于这个图书类上存在 `Serializable` 属性，它通知序列化器：当此类被传入 XML 序列化器时，它将被序列化。你需要包含 `System.Xml.Serialization` 命名空间才能使用 `XmlSerializer`。

## 写入文件

设置序列化器写入文件起初可能看起来令人生畏。毕竟，你将不得不使用多个流。一旦你克服了这个学习障碍，就会发现它并不难。它所需的代码仍然比我们之前介绍的方法要少。以下是将我们的图书类写入文件的示例：

```csharp
Book book = new Book()
{
    Title = "Gone With the Wind",
    Year = 1937,
    Author = "Margaret Mitchell"
};
XmlSerializer serializer = new XmlSerializer(typeof(Book), "");
using (MemoryStream stream = new MemoryStream())
{
    serializer.Serialize(stream, book);
    using (FileStream fs = new FileStream("book.xml", FileMode.Create))
    {
        stream.WriteTo(fs);
        fs.Flush();
    }
}
```

我们首先创建图书模型的一个新实例并填充字段。完成后，我们需要实例化 `XmlSerializer` 类。我选择的构造函数接受一个类型和一个默认命名空间。由于第一个参数要求是类型，我们必须使用 C# 中的 `typeof` 构造，并传入我们正在序列化的模型的类名。然后我们传入一个我们想要使用的默认命名空间。在这个例子中，我传入一个空字符串，因为我们不需要命名空间。有了序列化器之后，我们就进入了有趣的部分——处理流。在这个例子中，我们写入文件，但由于使用了流，你可以写入任何执行持久化或读取操作的流。然而，为了加载我们的 `MemoryStream`，我们需要填充一个字节数组。我们可以使用 `length` 属性来实例化一个与流大小完全相同的字节数组。由于我们想写入文件，我们必须实例化 `FileStream`。我们想要创建文件并写入 `book.xml`。有了 `FileStream` 实例后，我们可以直接将 `MemoryStream` 实例写入文件流。在 `FileStream` 实例包含了 `MemoryStream` 实例的内容后，我们需要调用 `FileStream` 实例上的 `Flush` 方法，以便将数据持久化到文件。数据刷新后，我们得到一个 `book.xml` 文件，内容如下：

```xml
<?xml version="1.0" encoding="utf-8"?>
<Book xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Title>Gone With the Wind</Title>
  <Author>Margaret Mitchell</Author>
  <Year>1937-01-01T00:00:00</Year>
</Book>
```

这个 XML 看起来与我们使用 `XmlDocument` 或 LINQ to XML 创建的 XML 没有什么不同，但只用了很少的代码行。你可能已经注意到了 `Book` 元素上的命名空间。由于这些通常是默认命名空间，`XmlSerializer` 会将它们添加到根元素。另一点需要注意的是，根元素就是我们模型类型的名称。

那么，这在底层是如何工作的呢？`XmlSerializer` 使用反射来获取给定可序列化类的属性，然后基于这些属性创建元素。由于这一切都由反射处理，因此可以使用多个属性来进行迭代，以执行各种操作。例如，有 `XmlAttribute` 类，它用于应该具有某种属性的属性上。还有一个 `XmlIgnore` 属性，可用于指示不应序列化某个特定属性。在第 5 章中，我们将创建自己的 `XmlSerializer`，以便更好地理解它的工作原理。

我刚刚给出了可以在给定模型中使用的其他属性的示例。让我们同时使用这两个属性，看看输出是什么。我们将再次审视我们的图书模型。这次，我们不序列化图书的写作年份，并且添加一个属性到名称上，以指示基于这本书已经制作了一部电影。我们的 `Book` 类现在变为以下模型：

```csharp
[Serializable]
public class Book
{
    [XmlAttribute(AttributeName = "Movie")]
    public bool IsMovie { get; set; }
    public string Title { get; set; }
    public string Author { get; set; }
    [XmlIgnore]
    public int Year;
}
```

我们新增了一个属性 `IsMovie`，用于指示电影是否已制作完成。我们还使用了 `XmlAttribute` 特性来指明 `IsMovie` 属性将成为 `Book` 元素的一个属性。我们在 `XmlAttribute` 构造函数的 `AttributeName` 属性中传入属性名称。请注意，我们将属性命名为 `IsMovie`，但在特性中却使用了不同的名称。将特性名称与属性名称保持一致可能并不合理。C# 中的变量名可能很长，因为它们描述了变量的用途，便于程序员理解代码逻辑。然而，在 XML 中，清晰简洁更受青睐，因为这有助于保持文档精简，同时仍能传达要点。你可能已经注意到 `Book` 类的 `Year` 成员发生了变化。当我们对上述代码运行序列化器时，会得到以下输出：

```xml
<Book Movie="true">
  <Title>Gone With the Wind</Title>
  <Author>Margaret Mitchell</Author>
</Book>
```

除了 `Book` 元素上的 `Movie` 属性以及 `Year` 元素缺失之外，其他内容看起来几乎相同。XML 没有布尔值的概念，因此当我们使用布尔值作为属性时，输出结果将是字符串形式的 "true" 或 "false"。序列化过程也完全相同。

```csharp
Book book = new Book()
{
    Title = "Gone With the Wind",
    Year = 1937,
    Author = "Margaret Mitchell",
    IsMovie = true
};
XmlSerializer serializer = new XmlSerializer(typeof(Book), "");
using (MemoryStream stream = new MemoryStream())
{
    serializer.Serialize(stream, book);
    byte[] buffer = new byte[stream.Length];
    using (FileStream fs = new FileStream("book.xml", FileMode.Create))
    {
        stream.WriteTo(fs);
        fs.Flush();
    }
}
```

我们还可以使用更多特性来修改 XML 的输出。我们已经了解了 `XmlIgnore` 和 `XmlAttribute`，但如果希望类包含文本而不是嵌套元素，该怎么办？我们可以修改模型，加入 `XmlText` 特性，该特性会将某个属性的值设置为给定类的文本内容，而不是其自身的元素。

```csharp
[Serializable]
public class Book
{
    [XmlAttribute(AttributeName = "Movie")]
    public bool IsMovie { get; set; }
    public string Title { get; set; }
    [XmlText]
    public string Author { get; set; }
    [XmlIgnore]
    public int Year { get; set; }
}
```

我们在 `Author` 属性上添加了 `XmlText` 特性。这样就不会创建 `Author` 元素，而是得到如下输出中所示的文本：

```xml
<Book Movie="true">
  <Title>Gone With the Wind</Title>
  Margaret Mitchell
</Book>
```

# XML序列化：枚举与组合类

## 枚举的序列化

到目前为止，我们看到的都是 `string` 和 `int` 这类典型属性，但可能还有其他类型需要序列化，例如 `enumeration`（枚举）。

如果我们在项目中添加一个 `enum`，并将其作为 `Book` 类的一个属性，然后再次序列化该类，得到的结果基本符合预期。

```csharp
[Serializable]
public class Book
{
    [XmlAttribute(AttributeName = "Movie")]
    public bool IsMovie { get; set; }
    public string Title { get; set; }
    [XmlText]
    public string Author { get; set; }
    [XmlIgnore]
    public int Year { get; set; }
    public Color Color { get; set; }
}
public enum Color
{
    Black,
    Red
}
```

```xml
<Book Movie="true">Gone With the WindMargaret MitchellBlack</Book>
```

你可能会问，既然已经得到了完全符合预期的结果，为什么还需要为枚举添加特性呢？但如果我们把枚举值改成数字而不是颜色文本呢？

```csharp
public enum Color
{
    One,
    Two
}
```

虽然这种设计并不好，容易造成混淆，但我们可以假设这是需要接手的遗留代码。我们来看看现在会生成什么输出：

```xml
<Book Movie="true">Gone With the WindMargaret MitchellOne</Book>
```

我们看到 `Color` 元素的值现在是 `One`。但这意味着什么？如果我们要更改所有枚举值，可能会破坏大量代码，那么如何在不引发潜在问题的情况下获得可读的 XML 输出呢？很简单。使用 `XmlEnum` 特性。

```csharp
public enum Color
{
    [XmlEnum(Name = "Black")]
    One,
    [XmlEnum(Name = "Red")]
    Two
}
```

我们使用了 `XmlEnum` 特性，并通过 `Name` 属性指定了颜色值。现在，这将生成我们最初期望的正确输出：

```xml
<Book Movie="true">Gone With the WindMargaret MitchellBlack</Book>
```

对于 `Color` 枚举，我们为两个值都添加了 `XmlEnum` 特性，但并没有规定两个值都必须有该特性。我们也可以这样做：

```csharp
public enum Color
{
    [XmlEnum(Name = "Black")]
    One,
    Two
}
```

现在，我们的 `Color` 值仍然是 `One` 和 `Two`，但只在 `One` 值上添加了特性。输出结果应该不会出乎意料，当我们将 `Color` 属性设置为 `Two` 时，`Color` 元素的值现在是 `Two`：

```xml
<Book Movie="true">Gone With the WindMargaret MitchellTwo</XmlEnum>
```

## 组合

到目前为止，我们只处理了一个类 `Book`。在现实世界中，你需要序列化的不止一个类，有些类会包含其他类作为成员，甚至可能包含集合类型作为成员。还记得之前章节中提到的图书馆吗？让我们结合序列化重新审视这个例子。

首先，我们做一个简单的例子，一个只有一本书的图书馆：

```csharp
[Serializable]
public class Library
{
    public Book Classic;
}
```

我们的 `Library` 类也需要添加 `Serializable` 特性。然后我们将 `Book` 类作为成员添加进去。我们需要调整序列化代码，以适应模型结构的变更。

```csharp
Book book = new Book()
{
    Title = "Gone With the Wind",
    Year = 1937,
    Author = "Margaret Mitchell",
    Color = Color.Two
};
Library library = new Library() { Classic = book };
XmlSerializer serializer = new XmlSerializer(typeof(Library), "");
using (MemoryStream stream = new MemoryStream())
{
    serializer.Serialize(stream, library);
    byte[] buffer = new byte[stream.Length];
    using (FileStream fs = new FileStream("library.xml", FileMode.Create))
    {
        stream.WriteTo(fs);
        fs.Flush();
    }
}
```

这里的变化是，我们创建了一个 `Library` 实例，然后将所有引用 `Book` 类以及 `Book` 类实例的序列化代码，都改为引用 `Library` 类。

现在我们已经创建了 `Library` 类的实例并向其中添加了一本书，可以使用上述代码来序列化我们的图书馆。

```xml
<Library>
  <Classic Movie="true">Gone With the Wind
432799_1_EnMargaret Mitchell
Two</Classic>
</Library>
```

如果你查看新代码输出的 XML，可能会发现有些不对劲。图书馆元素下不是 `Book` 元素，而是 `Classic` 元素。还记得我们之前序列化 `Book` 类的输出吗？所有元素名都是属性名，而不是属性类型。这里也一样，输出的是属性名。别担心，我们可以改变这一点。毕竟，在图书馆里有一个名为 `Classic` 的元素不太合理，因为并非所有书都是经典著作。我们可以使用另一个特性 `XmlElement`。

`XmlElement` 是一个特性，允许你更改某个类中作为成员属性的名称，前提是该类具有 `Serializable` 特性。现在，我们的图书馆模型多了一个特性。

```csharp
[Serializable]
public class Library
{
    [XmlElement(ElementName = "Book")]
    public Book Classic;
}
```

当我们序列化这个新版本的 `Library` 类时，可以得到预期的 XML 输出。

```xml
<Library>
  <Book Movie="true">Gone With the Wind
432799_1_EnMargaret Mitchell
Two</Book>
</Library>
```

我们还可以对 `Library` 类进行元素名称修改。由于我们将 `Library` 声明为一个类而非属性，因此无法使用 `XmlElement` 属性。不过，我们还有另一个属性可以用来修改 `Library` 元素名称：`XmlRoot`。由于 `Library` 类是我们 XML 文档的根元素，使用 `XmlRoot` 属性是合理的。它的用法与 `XmlElement` 属性类似，可以通过构造函数传递 `ElementName` 属性。假设我们希望 Library XML 描述一个大学图书馆。我们的模型和输出现在将如下所示：

```csharp
[Serializable]
[XmlRoot(ElementName ="UniversityLibrary")]
public class Library
{
    [XmlElement(ElementName ="Book")]
    public Book Classic;
}
```

```xml
<UniversityLibrary>
  <Book Movie="true">Gone With the Wind
432799_1_EnMargaret Mitchell
Two</Book>
</UniversityLibrary>
```

虽然有些类可能只有一个需要序列化的属性，但一个图书馆只有一本书是不合理的。为了解决这个问题，我们可以创建一个书籍列表。我们的图书馆模型现在如下所示：

```csharp
[Serializable]
[XmlRoot(ElementName ="UniversityLibrary")]
public class Library
{
    public List<Book> Books { get; set; }
    public Library()
    {
        Books = new List<Book>();
    }
}
```

# 序列化与继承

现在我们有了列表，就可以准备序列化整个图书馆了。我们不需要对序列化方式做任何修改。我们可以使用最初用来序列化图书馆的代码。输出的 XML 与我们之前在上一章编写 XML 时看到的类似。

```
Gone With the Wind
432799_1_EnMargaret Mitchell
Two

Pride and Prejudice
432799_1_EnJane Austen
Black
```

假设我们不想使用`books`这个名称。如果我们有一个模型类，其列表名为`BookList`，我们当然不希望顶层元素名为`BookList`。我们也不能在列表上使用`XmlElement`属性，因为那会将`XmlElement`属性应用于列表中的所有项。顶层元素仍然是`BookList`，但所有子元素将具有`XmlElement`属性中指定的名称。为了更改容器元素名称，我们必须使用`XmlArray`属性。我们可以修改`Library`类以利用`XmlArray`属性，这将产生以下 XML 输出：

```
[Serializable]
[XmlRoot(ElementName ="UniversityLibrary")]
public class Library
{
    [XmlArray(ElementName = "Classics")]
    public List<Book> Books { get; set; }
    public Library()
    {
        Books = new List<Book>();
    }
}
```

```xml
<UniversityLibrary>
  <Classics>
    <Book>
      <Title>Gone With the Wind</Title>
      <Author>432799_1_EnMargaret Mitchell</Author>
      <Color>Two</Color>
    </Book>
    <Book>
      <Title>Pride and Prejudice</Title>
      <Author>432799_1_EnJane Austen</Author>
      <Color>Black</Color>
    </Book>
  </Classics>
</UniversityLibrary>
```

## 继承

有时，创建一个继承自另一个类的类是合适的。这通常没有问题，但在尝试序列化 XML 时可能会引起问题。我们可以添加一个名为`Classic`的类，它将继承自`Book`类。我们的模型类现在如下所示：

```
[Serializable]
public class Book
{
    [XmlAttribute(AttributeName = "Movie")]
    public bool IsMovie { get; set; }
    public string Title { get; set; }
    public string Author { get; set; }
    [XmlIgnore]
    public int Year { get; set; }
    public Color Color { get; set; }
}

[Serializable]
[XmlRoot(ElementName = "UniversityLibrary")]
public class Library
{
    [XmlArray(ElementName = "Classics")]
    public List<Book> Books { get; set; }
    public Library()
    {
        Books = new List<Book>();
    }
}

public class Classic : Book
{
}
```

如果我们直接替换添加到`Library`实例的`List<Book>`中的一个`Book`类，将会得到一个错误：`System.InvalidOperationException`，如图 4-1 所示。

![A432799_1_En_4_Fig1_HTML.jpg](img/A432799_1_En_4_Fig1_HTML.jpg)

图 4-1. 最初使用`Classic`类并进行序列化时的错误输出

出现此错误的原因是，我们的`Library`类对`Classic`类一无所知。毕竟，我们只声明了一个`List of Book`类型，虽然`Classic`继承自`Book`，但它并不是一个`Book`。为了使其正常工作，我们需要在`Library`类上添加`XmlInclude`属性。该属性要求将类型传递给构造函数，因此我们将传入`Classic`的类型。

```
[Serializable]
[XmlRoot(ElementName = "UniversityLibrary")]
[XmlInclude(typeof(Classic))]
public class Library
{
    [XmlArray(ElementName = "Classics")]
    public List<Book> Books { get; set; }
    public Library()
    {
        Books = new List<Book>();
    }
}
```

一旦我们添加了`XmlInclude`属性，程序就可以运行并正确地将`Library`实例序列化为 XML。输出与我们之前看到的略有不同。

```xml
<UniversityLibrary>
  <Classics>
    <Book>
      <Title>Gone With the Wind</Title>
      <Author>432799_1_EnMargaret Mitchell</Author>
      <Color>Two</Color>
    </Book>
    <Book xsi:type="Classic">
      <Title>Pride and Prejudice</Title>
      <Author>432799_1_EnJane Austen</Author>
      <Color>Black</Color>
    </Book>
  </Classics>
</UniversityLibrary>
```

所有内容看起来都一样，但在标题为`Pride and Prejudice`的`Book`上有一个属性。有一个`xsi:type`属性，其值为`Classic`。这告诉序列化器，此类型不仅仅是一个`Book`类，而实际上是一个`Classic`类。请注意，`Book`和`Classic`元素中都缺少`Year`属性。我们在`Book`类中的`Year`属性上放置了`XmlIgnore`属性，并且由于`Classic`类继承自`Book`，因此所有属性都完整地保留给了`Classic`的实例。

假设我们现在想要跟踪一本`Classic`书是否是平装本。毕竟，这可能会影响那本书的成本。我们将在`Classic`类上添加一个`bool`类型的`Paperback`属性。

```
public class Classic : Book
{
    public bool Paperback { get; set; }
}
```

然后我们可以运行程序生成 XML，可以看到带有`Classic`属性的`Book`元素中增加了一个元素，而普通的`Book`元素中没有。

```xml
<UniversityLibrary>
  <Classics>
    <Book>
      <Title>Gone With the Wind</Title>
      <Author>432799_1_EnMargaret Mitchell</Author>
      <Color>Two</Color>
    </Book>
    <Book xsi:type="Classic">
      <Title>Pride and Prejudice</Title>
      <Author>432799_1_EnJane Austen</Author>
      <Color>Black</Color>
      <Paperback>false</Paperback>
    </Book>
  </Classics>
</UniversityLibrary>
```

## SOAP

一旦你掌握了使用`XmlSerializer`和`XmlDeserializer`序列化 XML 的方法，就可以用它们来处理 SOAP。SOAP 代表简单对象访问协议，用于使用 XML 作为流的 Web 服务中。为了能够以 SOAP 格式序列化类，我们必须使用一些专门的属性。首先，让我们看看我们将用于 SOAP 序列化的新类：

```
[SoapType("SoapBook", "http://www.apress.com")]
public class SoapBook
{
    public string Title { get; set; }
}
```

这是一个简单的类，只包含一个属性`Title`，但我们在类上有一个新属性。`SoapType`属性接受一个名称和命名空间。`name`参数是 XML 文档中根元素的名称。使用这个新类，我们可以使用我们所用代码的修改版本来生成 SOAP XML。

```
SoapBook book = new SoapBook()
{
    Title = "Test"
};

XmlTypeMapping mapping = (new SoapReflectionImporter().ImportTypeMapping(typeof(SoapBook)));
XmlSerializer serializer = new XmlSerializer(mapping);

using (MemoryStream stream = new MemoryStream())
{
    serializer.Serialize(stream, book);
    byte[] buffer = new byte[stream.Length];
    using (FileStream fs = new FileStream("soap.xml", FileMode.Create))
    {
        stream.WriteTo(fs);
        fs.Flush();
    }
}
```

为了能够以 SOAP 格式序列化此类，我们需要更改两件事。首先，我们需要创建一个`XmlTypeMapping`类的实例。

要实例化此类，有一个看起来复杂的构造函数。我们需要声明一个新的`SoapReflectionImporter`类，然后调用`ImportTypeMapping`方法。该方法接受一个类型作为参数，因此我们需要提供新类的类型。然后，我们将`XmlTypeMapping`实例`mapping`传递给`XmlSerializer`构造函数。之后，我们以完全相同的方式执行所有操作。这将提供以下 XML：

```xml
<SoapBook xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:q1="http://www.apress.com">
  <Title>Test</Title>
</SoapBook>
```

这是一个典型的 SOAP 请求的样子。其中有默认的命名空间`xsi`和`xsd`，但还有我们的命名空间`q1`，这是我们传递给`SoapType`属性构造函数的命名空间。我们的类将使用命名空间前缀`q1`，而`xsi`前缀将用于类型属性，`xsd`命名空间将用于声明类型。根据此 XML，我们的`Title`元素的类型为字符串，这与我们传入的内容完全一致。

## 属性忽略与 SOAP 序列化

在典型的 XML 序列化中，有一些属性具有专门用于 SOAP 的版本。如果我们想忽略某个属性进行序列化，我们会使用`XmlIgnore`，但如果将其与 SOAP 一起使用，则不会产生任何效果，如下所示。我们将向`SoapBook`类添加一个新属性，然后在该属性上放置`XmlIgnore`。

```csharp
[SoapType("SoapBook", "http://www.apress.com")]
public class SoapBook
{
    public string Title { get; set; }
    [XmlIgnore]
    public int Year { get; set; }
}
```

当我们通过修改后的代码来处理 SOAP 序列化时，会得到以下输出：

```xml
<SoapBook xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:q1="http://www.apress.com">
  <q1:Title>Test</q1:Title>
  <q1:Year>2023</q1:Year>
</SoapBook>
```

请注意，尽管有`XmlIgnore`属性，`Year`属性仍然存在于输出中。这是因为我们必须使用 SOAP 版本的忽略属性`SoapIgnore`。一旦我们使用了该属性，`Year`元素将从 XML 输出中消失。

## 复杂 SOAP 对象的序列化

我们可以创建复杂的 SOAP 对象，即包含我们创建的其他类作为成员的类，但这完全改变了我们必须编写序列化代码的方式。在尝试使用我们已经编写的代码并仅仅将正在序列化的复杂类加入其中时，有许多陷阱。但首先，让我们看看我们对`SoapBook`类所做的更改以及我们添加到新`SoapLibrary`类中的内容。

```csharp
[SoapType("Book", "http://www.apress.com/Book")]
public class SoapBook
{
    [SoapElement("Title")]
    public string Title { get; set; }
    [SoapIgnore]
    public int Year { get; set; }
}

[SoapType("Library","http://www.apress.com/Library")]
public class SoapLibrary
{
    public List<SoapBook> Books { get; set; }
}
```

我们做了一些更改。首先，我们添加了`SoapLibrary`类，它有一个`SoapBook`的`List`作为成员。但我们也更改了`SoapBook`类的命名空间以及`SoapLibrary`类的命名空间。对于我们创建的每个类，我们必须为该类创建一个新的命名空间。没有两个类可以拥有相同的命名空间。在我们查看代码之前，让我们先看一下输出，它不是有效的 XML，但包含了 XML 序列化器在我们新版本代码中将输出的所有信息。

```xml
<Library xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:q1="http://www.apress.com/Library">
  <Books href="#id2" />
  <Array id="id2" q1:arrayType="q1:Book[1]">
    <Item href="#id3" />
  </Array>
  <Book id="id3" xmlns:q1="http://www.apress.com/Book">
    <Title>Pride and Prejudice</Title>
  </Book>
</Library>
```

你可以看到为什么这不是有效的 XML，因为没有根元素；所有类都位于它们自己的元素中，这些元素与其他每个类处于同一层级。如果你查看`id`属性和`href`属性，你可以看到这些项目是如何组合在一起的。我们看到的第一个元素是`Library`元素，它代表`SoapLibrary`类。`SoapLibrary`类有一个成员属性，它是一个`SoapBooks`的`List`，由属性`Books`表示。我们可以看到`Library`元素的子元素是`Books`元素。它有一个附加的`href`属性，值为`#id2`。该`href`引用了一个`id`属性为`id2`的元素。在这种情况下，恰好是`Library`元素下方的`Array`元素。这个`Array`元素包含有关`Books`列表的信息。首先，它有`arrayType`属性，该属性显示了`Book`元素的命名空间以及此数组中出现的`Book`元素的数量。还有一个`id`属性，值为`id2`。我们现在知道，`Library`的子元素`Book`元素被这个特定的`Array`元素引用。

如果你查看`Array`元素的子元素，你会看到一个`Item`元素。该元素有一个`href`属性，值为`#id3`，这意味着它引用的是`id`属性等于`id3`的元素。查看 XML 文档的其余部分，我们发现`Book`元素的`id`为`id3`。这意味着`Item`元素引用的是那本书。那本书还有一个子元素`Title`，其中包含这本书的实际标题。当我们尝试解析这个 XML 文档时，需要做很多工作。但这并不是唯一需要完成的工作。

## 使用 XmlWriter 生成正确的 SOAP XML

正如我之前提到的，需要采用不同的方法来生成此 XML。

```csharp
SoapBook book = new SoapBook()
{
    Title = "Pride and Prejudice",
    Year = 1813
};

SoapLibrary lib = new SoapLibrary()
{
    Books = new List<SoapBook>() { book }
};

XmlTypeMapping mapping = (new SoapReflectionImporter().ImportTypeMapping(typeof(SoapLibrary)));
XmlSerializer serializer = new XmlSerializer(mapping);

using (FileStream fs = new FileStream("soap.xml", FileMode.Create))
{
    using (XmlWriter writer = XmlWriter.Create(fs))
    {
        writer.WriteStartElement("Root");
        serializer.Serialize(writer, lib);
        writer.WriteEndElement();
    }
}
```

我们像以前一样，首先声明我们的`SoapBook`实例。之后，我们实例化`SoapLibrary`类，并将`SoapBook`实例添加到`SoapBooks`的`List`中。然后，我们使用`SoapLibrary`的类型创建`XmlTypeMapping`，并由此创建`XmlSerializer`类的实例。到目前为止，这与我们过去处理`XmlSerialization`的方式完全相同，但现在我们进入了代码中不同的部分。

我们不使用`MemoryStream`的实例，而是创建一个`FileStream`的实例，并向其传递将要保存到文件的 XML 文档的名称。然后，我们实例化一个`XmlWriter`类，并传入我们已经创建的`FileStream`实例。我们将通过`XmlWriter`将所有信息写入`FileStream`。还记得我之前提到之前的输出不是正确的 XML，因为它缺少根元素吗？好吧，我们需要使用`XmlWriter`的`WriteStartElement()`方法来创建一个元素，我们将其称为`Root`。创建元素后，我们终于可以通过调用`XmlSerializer`的`Serialize`方法来序列化我们的 SOAP 对象。序列化完成后，我们需要通过调用`WriteEndElement`来关闭我们的`Root`元素，序列化就完成了。因为我们使用`using`语句来处理流，所以不需要在`FileStream`实例上调用`Save`或`Flush`，这已经为我们处理好了。我们的 XML 输出如下：

```xml
<Root>
  <Library xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:q1="http://www.apress.com/Library">
    <Books href="#id2" />
    <Array id="id2" q1:arrayType="q1:Book[1]">
      <Item href="#id3" />
    </Array>
    <Book id="id3" xmlns:q1="http://www.apress.com/Book">
      <Title>Pride and Prejudice</Title>
    </Book>
  </Library>
</Root>
```

我们之前看到的 XML 相同，但现在有了一个根元素，可以让我们拥有格式正确的 XML。几段之前，我说过我们必须改变处理 XML 的方式。这有一个很好的理由。使用旧方法我们可以完成 99% 的工作，但就是无法完成那最后的 1%。

```markdown
我们需要一个根元素，所以我只是包含了`XmlWriter`实例来创建该元素。如果不这样做，我们甚至无法序列化到文件，因为`Serialize`方法会抛出异常。当我们运行这段代码时，我们确实得到了一个 XML 文档，但它无效。

```xml
<Root>
  <SoapLibrary>
    <Books>
      <SoapBook>
        <Title>Pride and Prejudice</Title>
        <Year>1813</Year>
      </SoapBook>
    </Books>
  </SoapLibrary>
```

你能看出缺少什么吗？我给你一个提示——检查结束标签。没错。有一个`Root`的开放标签，但它从未关闭。一旦我们序列化到`XmlWriter`的实例，我们就无法对该流进行任何更改，这意味着我们无法为`Root`元素添加结束标签。

到目前为止，我们只给出了一个相对简单的输出 SOAP 的例子。我们有一个`SoapBook`类型的`List`，但我们只在该列表中放入了一个实例。通常，当我们有一个列表的实例时，该列表中会有多个项。所以让我们重新审视代码，但这次我们将在列表中放入多个`SoapBook`实例。

```csharp
SoapBook book = new SoapBook()
{
    Title = "Pride and Prejudice",
    Year = 1813
};
SoapBook book2 = new SoapBook()
{
    Title = "To Kill a Mockingbird",
    Year = 1960
};
SoapLibrary lib = new SoapLibrary()
{
    Books = new List() { book, book2 }
};
XmlTypeMapping mapping = (new SoapReflectionImporter().ImportTypeMapping(typeof(SoapLibrary)));
XmlSerializer serializer = new XmlSerializer(mapping);
using (FileStream fs = new FileStream("soap.xml", FileMode.Create))
{
    using (XmlWriter writer = XmlWriter.Create(fs))
    {
        writer.WriteStartElement("Root");
        serializer.Serialize(writer, lib);
        writer.WriteEndElement();
    }
}
```

现在，当我们运行这个程序时，我们将得到一个更复杂的 XML 文档。

```xml
<Root>
  <SoapLibrary>
    <Books>
      <SoapBook id="id3">
        <Title>Pride and Prejudice</Title>
        <Year>1813</Year>
      </SoapBook>
      <SoapBook id="id4">
        <Title>To Kill a Mockingbird</Title>
        <Year>1960</Year>
      </SoapBook>
    </Books>
  </SoapLibrary>
</Root>
```

我们拥有之前输出中的所有内容，但还添加了，不止一个，而是三个新元素。首先，看看`Array`元素。注意现在`Array`有两个`Item`子元素。第二个`Item`指向`id4`，即我们的第二本书。`Item`元素的数量与放入`SoapLibrary`的`List`成员中的`SoapBook`实例数量成正比。

## 反序列化

到目前为止，我们所有的时间都花在了 XML 的序列化上，但我们还没有涉及到反序列化。XML 的反序列化非常简单，只需一行代码。对于下面的 XML 示例，我们只需调用`XmlSerializer`实例的`Deserialize`方法。

```xml
<Book>
  <Title>Gone With the Wind</Title>
  <Author>Margaret Mitchell</Author>
  <Pages>Two</Pages>
</Book>
```

使用以下代码，我们能够将此书的标题显示到我们的 XML 查看器窗口中，如图 4-2 所示。

![A432799_1_En_4_Fig2_HTML.jpg](img/A432799_1_En_4_Fig2_HTML.jpg)

**图 4-2.** 序列化书籍的标题输出

```csharp
Book book;
XmlSerializer serializer = new XmlSerializer(typeof(Book));
using (FileStream fs = new FileStream("book.xml", FileMode.Open))
{
    book = (Book)serializer.Deserialize(fs);
}
richTextBox1.AppendText(book.Title);
```

就像使用 SOAP 进行序列化很困难一样，反序列化我们的 SOAP 消息将更加困难。幸运的是，我们在这里不必担心这一点，因为这将由处理 SOAP Web 调用的服务引用连接来处理。因此，我们将避免手动反序列化 SOAP XML，因为除了调用`Deserialize`之外，还有更多工作要做。事实上，由于我们必须向 SOAP 请求添加根元素，我们实际上必须使用`XmlDocument`或`XDocument`将 XML 加载到内存中并手动处理反序列化。
```