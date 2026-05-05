# 2. 读取 XML

读取 XML 是在任何应用程序中处理 XML 的基础。如果您的应用程序无法读取 XML，那么您将无法进行太多操作。有多种读取 XML 的方法，本章将向您介绍可用的方法。

## 使用 `XmlDocument`

`XmlDocument` 类是使用 .NET Framework 和 C# 处理 XML 读写的第一种方式，它包含在 `System.Xml` 命名空间中。使用 `XmlDocument`，您不仅可以读取 XML，还可以操作和写入 XML，这将在后续章节中介绍。

首先，我们需要一个 XML 文档来进行演示。以下示例是我们虚构图书馆中书籍和电影的小型数据库：

### Library.xml

```
<library>
  <books>
    <book>
      <title>To Kill a Mockingbird</title>
      <isbn>432799_1_En</isbn>
      <author>Harper Lee</author>
    </book>
    <book>
      <title>Price and Prejudice</title>
      <isbn>432799_1_En</isbn>
      <author>Jane Austen</author>
    </book>
    <book>
      <title>The Great Gatsby</title>
      <isbn>432799_1_En</isbn>
      <author>F. Scott Fitzgerald</author>
    </book>
    <book>
      <title>1984</title>
      <isbn>432799_1_En</isbn>
      <author>George Orwell</author>
    </book>
  </books>
  <movies>
    <movie>
      <title>King Kong</title>
      <year>1933</year>
    </movie>
    <movie>
      <title>King Kong</title>
      <year>2005</year>
    </movie>
    <movie>
      <title>To Kill A Mockingbird</title>
      <year>1962</year>
    </movie>
    <movie>
      <title>The Green Mile</title>
      <year>1999</year>
    </movie>
  </movies>
</library>
```

要对这个 XML 文档进行操作，我们首先需要将 XML 加载到 `XmlDocument` 实例中。有两种方法可以实现：通过文件加载和通过字符串加载。

### 从文件加载 XML

```
XmlDocument document = new XmlDocument();
document.Load("library.xml");
```

### 从字符串加载 XML

```
XmlDocument document = new XmlDocument();
string xml = "test";
document.LoadXml(xml);
```

一旦加载了文件，我们就可以开始读取内容，这可以通过多种方式完成。

## 使用 XPath 搜索

可以将使用 XPath 视为对 XML 文档进行随机读取访问。它可以用于检索单个节点或节点集合。当需要选择多个节点时，需要使用 `SelectNodes` 方法。回到 `library.xml` 示例，我们可以使用 `SelectNodes` 返回所有书籍。然而，要获取书籍，需要正确的 XPath 查询。

从顶层开始，有 `library` 节点，因此 XPath 必须以 `library` 开头。接着，`books` 子节点包含图书馆中的所有书籍，这意味着 `books` 节点将被附加到 XPath 中，得到 `library/books`。仅此 XPath 将返回 `books` 节点（包括所有子节点），但这比我们想要的目标高了一层，因此我们追加 `book` 到 XPath 查询，最终得到查询 `library/books/book`。

```
XmlDocument document = new XmlDocument();
document.Load("library.xml");
XmlNodeList books = document.SelectNodes("library/books/book");
foreach (XmlNode book in books)
{
    richTextBox1.AppendText(book.OuterXml + Environment.NewLine);
}
```

上述代码创建了一个 `XmlDocument` 实例，并将 `library.xml` 文件加载到 `XmlDocument` 实例 `document` 中。一旦 XML 加载到文档中，就使用 `SelectNodes`，因为我们正在查找多个 `book` 节点而不是特定的一个。如果文档中只有一个 `book` 节点，那么它将返回 `XmlNodeList` 中的单个元素。属性 `OuterXml` 用于获取当前节点的 XML。还有其他属性可以从 `XmlNode` 获取各种 XML 元素，这将在本章后面介绍。此示例将内容写入 Windows 窗体应用程序中的 `RichTextBox`（包含在可下载的源代码中），并在新行上打印每本书的 XML 内容，如图 2-1 所示。

![A432799_1_En_2_Fig1_HTML.jpg](img/A432799_1_En_2_Fig1_HTML.jpg)

**图 2-1.** 基于上述代码的 XML 查看器应用程序输出

使用上述代码，您可以修改 XPath 查询以获取任何节点的 XML 列表。例如，如果我们想获取可用电影的列表，则将 XPath 修改为 `library/movies/movie`。这将得到以下结果（见图 2-2）：

![A432799_1_En_2_Fig2_HTML.jpg](img/A432799_1_En_2_Fig2_HTML.jpg)

**图 2-2.** 选择所有电影节点的 XML 查看器结果

```
XmlDocument document = new XmlDocument();
document.Load("library.xml");
XmlNodeList movies = document.SelectNodes("library/movies/movie");
foreach (XmlNode movie in movies)
{
    richTextBox1.AppendText(movie.OuterXml + Environment.NewLine);
}
```

如果您知道只需要查找单个元素，则可以使用 `SelectSingleNode` 方法。此方法接受一个 XPath 表达式并返回单个 `XmlNode`。只要返回节点，无论查询如何，此方法始终返回单个节点。如果我们使用 `library.xml` 文件执行以下代码，将得到如图 2-3 所示的单本书籍。

![A432799_1_En_2_Fig3_HTML.jpg](img/A432799_1_En_2_Fig3_HTML.jpg)

**图 2-3.** `SelectSingleNode` 产生的单本书籍输出

```
XmlDocument document = new XmlDocument();
document.Load("library.xml");
XmlNode book = document.SelectSingleNode("//book");
richTextBox1.AppendText(book.InnerXml);
```

您会注意到，上述输出返回了 `books` 元素下的第一本书。`SelectSingleNode` 会获取它看到的第一个元素，并针对给定的 XPath 表达式返回该元素。不过，也有方法可以通过如下查询获取特定节点：

```
XmlNode book = document.SelectSingleNode("/library/books/book[title = 'The Great Gatsby']");
```

该查询将返回我们上面看到的相同 `book` 元素，但在此示例中，它使用过滤器来查找标题为 *To Kill a Mockingbird* 的书籍。

## 使用属性搜索

到目前为止，我们只关注基于元素的搜索。除了元素之外，还可以搜索更多内容。例如，假设有人要求我们查找所有已借出的书籍。如果使用带有 XPath 的 `SelectNodes`，这很容易实现。

### 显式查找未借出的电影和书籍

```
XmlDocument document = new XmlDocument();
document.Load("library.xml");
XmlNodeList movies = document.SelectNodes("library/books/book[@checkedout='yes'] | library/movies/movie[@checkedout='no']");
```

上述代码使用属性表示法来查找未借出的电影和书籍。为了同时搜索两者，需要在两个 XPath 查询之间添加管道符。您可以将其视为 C# 中的双管道 `OR` 语句。当根元素有许多不同的子元素并且您想要过滤时，这种表示法非常有用。如果图书馆中有 CD，我们可以使用上述代码仅查找书籍和电影，而忽略 CD。



## 使用递归搜索和星号优化 XPath 查询

上述代码的问题在于它非常冗长，尤其是当你要搜索的节点下有很多子节点时。有一种更简单的方法来查找这些信息，无需逐一列出所有可能性，那就是在 XPath 中使用星号运算符和递归搜索。

### 使用递归搜索和星号

```xml
XmlDocument document = new XmlDocument();
document.Load("library.xml");
XmlNodeList movies = document.SelectNodes("library//*[@checkedout='no']");
```

上述代码包含两个快捷方式。首先是双斜杠`//`，这是一种递归获取所有子节点的方式。对于这个`library` XML 文件，这意味着它不仅会查找`books`和`movies`元素，还会查找这些节点的子节点。这让我们能够访问`library`节点下的所有元素。在 XPath 查询中使用双斜杠时要小心，因为它会选中所有元素，无论元素类型是什么。如果`library`元素中添加了任何其他元素，这些元素也会包含在结果中。

代码中的第二个快捷方式是星号`*`。星号是一个忽略元素类型的快捷方式。这意味着它对待`book`元素和`movie`元素的方式相同。当你有一个元素下包含多个不同的子元素或孙元素，并且想要搜索所有它们时，星号非常有用。我们不必使用`|`运算符来组合多个查询，这大大减少了所需的代码量。

前面的示例使用属性进行搜索，但也可以通过使用`Attributes`属性来检查元素上存在哪些属性。`Attributes`会返回一个`XmlAttributeCollection`，可以对其进行迭代。

```xml
XmlDocument doc = new XmlDocument();
doc.Load("library.xml");
XmlNodeList books = doc.SelectNodes("//book");
foreach(XmlNode book in books)
{
    var attributes = book.Attributes;
    foreach(XmlAttribute attr in attributes)
    {
        richTextBox1.AppendText(attr.Value + Environment.NewLine);
    }
}
```

在上面的代码中，有处理`XmlNodes`时常见的标准迭代，但有一个区别：使用了`Value`。属性没有`InnerText`或`InnerXml`值。当你试图获取属性的文本时，你会感到困惑，为什么你知道有值的属性却不显示任何值。当使用`Value`属性时，唯一会显示的文本是该属性引号内的文本。运行上述代码时，你将得到图 2-4 中的输出。

![A432799_1_En_2_Fig4_HTML.jpg](img/A432799_1_En_2_Fig4_HTML.jpg)

**图 2-4.** 图书馆中所有书籍的`checkedout`属性

## 处理命名空间

到目前为止，我们只处理了不需要命名空间的纯 XML。虽然当你完全控制 XML 时可能会遇到这种情况，但更可能的是你会遇到命名空间，并且需要知道在使用`XmlDocument`类时如何处理它们。命名空间在防止名称冲突方面非常有用，因此`XmlDocument`必须考虑到这一点。

```xml
<library xmlns:network="http://www.library.com">
    <book>
        <title>To Kill a Mockingbird</title>
        <author>Harper Lee</author>
    </book>
    <book>
        <title>Price and Prejudice</title>
        <author>Jane Austen</author>
    </book>
    <book>
        <title>The Great Gatsby</title>
        <author>F. Scott Fitzgerald</author>
    </book>
    <movie>
        <title>George Orwell</title>
    </movie>
    <movie>
        <title>King Kong</title>
    </movie>
    <movie>
        <title>King Kong</title>
    </movie>
    <movie>
        <title>To Kill A Mockingbird</title>
    </movie>
    <movie>
        <title>The Green Mile</title>
    </movie>
</library>
```

由于我们为`library.xml`示例添加了一个新的命名空间，我们需要将命名空间加载到`XmlDocument`中：

### 在加载 XML 之前向 XmlDocument 添加命名空间

```xml
XmlDocument document = new XmlDocument();
XmlNamespaceManager namespaceManager = new XmlNamespaceManager(document.NameTable);
namespaceManager.AddNamespace("network", "http://www.library.com");
document.Load("library-network.xml");
```

为了向`XmlDocument`添加命名空间，需要使用来自`XmlDocument`的名称表（类型为`XmlNameTable`）。这是负责跟踪所有命名空间的类。一旦我们有了它，就需要创建一个`XmlNamespaceManager`，因为它允许我们添加或删除命名空间。删除命名空间只需使用`XmlNamespaceManager`的`RemoveNamespace`方法，该方法接受与`AddNamespace`相同的参数。

## 使用 XPathDocument

`XPathDocument`类与`XmlDocument`类类似，但区别在于，与`XmlDocument`不同，`XPathDocument`是只读的。当你无意修改数据时，它非常适合读取 XML。`XPathDocument`类依赖两个独立的类来执行实际查询：`XPathNavigator`和`XPathNodeIterator`。

`XPathNavigator`类用于实际查询 XML。它允许使用 XPath 查询或通用方法，让你无需了解任何 XPath 即可访问元素和属性。

要开始使用`XPathNavigator`，需要两个步骤。首先需要实例化一个`XPathDocument`，然后使用该实例创建`XPathNavigator`。一旦`XPathNavigator`被实例化，它就会打开查询 XML 的能力。

### 创建 XPathDocument 和 XPathNavigator 实例

```xml
XPathDocument xPathDocument = new XPathDocument("library.xml");
XPathNavigator navigator = xPathDocument.CreateNavigator();
```

`XPathNavigator`只是能够读取和查询 XML 的第一步。要查询文档，必须创建一个`XPathNodeIterator`。`XPathNodeIterator`将提供对根元素下所有元素的访问。

### 迭代根元素的子元素

```xml
XPathDocument xpathDocument = new XPathDocument("library.xml");
XPathNavigator navigator = xpathDocument.CreateNavigator();
XPathNodeIterator iterator = navigator.SelectChildren(XPathNodeType.Element);
while (iterator.MoveNext())
{
    richTextBox1.AppendText(iterator.Current.Value);
}
```

## 使用 XmlReader 读取

`XmlReader`与我们使用过的其他 XML 处理类不同，因为它是基于流的。这意味着它只能向前操作，并且无法进行查询。如果你正在处理大型 XML 文件，并且不关心对 XML 文档中元素的随机访问，那么`XmlReader`是一个不错的选择。由于`XmlReader`使用流来加载 XML 文档，你可以读取对于`XmlDocument`来说过大的文件。`XmlReader`需要比我们之前看过的其他类更多的设置，但由于它们处理大数据的能力，这非常值得。我们可以从一个基本示例开始：

### 创建 XmlReader 并读取 Library 文件

```xml
StreamReader xmlStream = new StreamReader("library.xml");
using (XmlReader reader = XmlReader.Create(xmlStream))
{
    while(reader.Read())
    {
        richTextBox1.AppendText(reader.Value + Environment.NewLine);
    }
}
```

这个输出将呈现一个与我们之前看到的截然不同的视图（图 2-5）。

![A432799_1_En_2_Fig5_HTML.jpg](img/A432799_1_En_2_Fig5_HTML.jpg)

**图 2-5.** 经过`XmlReader`处理的`library.xml`中 XML 元素的值



注意，`XmlReader`处理底层 XML 流的方式中存在大量空白以及仅有值的情况。请记住，它是一个只向前流。由于我们使用了`value`属性，它只会提供那些具有值的元素的值。但为什么会有空白？很简单。每个空白代表一个没有值的元素。这就是`XmlReader`比其它读取方法更复杂的地方；它不会区分所读取的 XML 类型。读取器确实会存储类型信息，但我们必须手动检查。如果我们想获取类型，可以使用`XmlNodeType`枚举。我们之前只关注元素和属性，现在让我们创建一个能同时处理两者的读取器。

### 同时处理元素和值

```
StreamReader xmlStream = new StreamReader("library.xml");
using (XmlReader reader = XmlReader.Create(xmlStream))
{
while(reader.Read())
{
switch (reader.NodeType)
{
case XmlNodeType.Element:
richTextBox1.AppendText(reader.Name + Environment.NewLine);
break;
case XmlNodeType.Text:
richTextBox1.AppendText(reader.Value + Environment.NewLine);
break;
case XmlNodeType.EndElement:
richTextBox1.AppendText(reader.Name + Environment.NewLine);
break;
default:
break;
}
}
}
```

元素节点类型以及`EndElement`节点类型都被添加了。你可能希望同时包含两者，这有一个很好的理由。如果只包含元素，你将得到元素名称，然后是元素的值，接着是下一个元素。另一方面，如果同时包含`EndElement`和元素，你将得到图 2-6 所示的结果。

![A432799_1_En_2_Fig6_HTML.jpg](img/A432799_1_En_2_Fig6_HTML.jpg)

**图 2-6.** 当我们对正在读取的特定类型进行检查后，`XmlReader`的输出

还记得我说过为什么需要两者吗？原因在于，当你想要写入正在从`XmlReader`流中读取的 XML 时。

## 使用 LINQ to XML

`XmlDocument`是在.NET 2.0 中引入的，并且在.NET 3.5 发布之前一直是处理 XML 的唯一方式。在.NET 3.5 版本中，我们看到了 LINQ（语言集成查询）的引入以及 LINQ to XML 的出现。LINQ to XML 现在是处理 XML 的首选方法，所以让我们使用上一节的库 XML 示例来深入探讨。

`XDocument`是 LINQ to XML 中与`XmlDocument`等效的类。LINQ 的特性赋予了`XDocument`完全不同的感觉，但别担心，你仍然可以依赖 XPath。例如，以下代码将实例化一个`XDocument`并获取每本书的值。

```
XDocument doc = new XDocument();
doc = XDocument.Load("library.xml");
IEnumerable books = doc.Descendants().Where(x => x.Name == "book");
foreach(XElement book in books)
{
richTextBox1.AppendText(book.Value + Environment.NewLine);
}
```

这种方法提供了更清晰的接口，并且对于那些不精通 XPath 的人来说，其操作意图也很明确。话虽如此，`XElement`的`Value`属性并不像人们想象的那么清晰。它不会返回 XML，而是返回所有子元素并连接这些子元素的值，如图 2-7 所示。

![A432799_1_En_2_Fig7_HTML.jpg](img/A432799_1_En_2_Fig7_HTML.jpg)

**图 2-7.** LINQ to XML 查询的输出

### Document 与 Document.Root：访问根文档

使用`XDocument`有两种方法可以访问根元素：直接使用实例化的`XDocument`类，或者使用实例化类上的`Root`属性。它们之间有一个细微的差别，即`Root`属性是一个`XElement`而不是`XDocument`。正因如此，你可以直接使用根元素来调用通常与`XElement`一起使用的所有方法。

我们在上面的示例中使用了`XDocument`，因为`XDocument`允许访问根元素的后代，这正是我们遍历 XML 结构并查找 book 元素所需要的。如果我们使用了`Root`属性，它不仅允许我们获取后代，还允许我们添加元素以及访问根元素的属性。

### 搜索属性

我们看到了在使用`XmlDocument`处理 XML 时如何使用属性进行搜索，以及它如何需要 XPath 来相对容易地获取属性；同样的任务在使用 XML to LINQ 时变得容易得多。假设我们想找到所有具有`checkedout`属性的元素。我们可以使用 LINQ 表达式来查找所有具有`checkedout`属性的元素。

```
List elementsWithAttributes = document.Descendants().Where(x => x.HasAttributes && x.Attribute("checkedout") != null).ToList();
```

使用 LINQ 有一个缺点，那就是它比直接使用 XPath 要冗长得多。使用`XDocument`，我们仍然可以使用 XPath 来获得相同的结果。LINQ 的优势在于处理那些在 XPath 中可能难以阅读或需要更深入的 XPath 知识的更复杂查询。例如，我们可以查找所有 movie 和 book 元素，就像我们在前一章中使用 LINQ 而不是 XPath 所做的那样。

```
List booksOrMovies = document.Descendants().Where(x => x.Name == "movie" || x.Name == "book").ToList();
```

或者，我们可以检索在特定年份之间发行的电影。例如，让我们查找在 1990 年到 2016 年之间发行的电影。这将是一个非常复杂的 XPath 查询，将来维护起来会很糟糕。另一方面，通过使用 LINQ 和`XDocument`，它变成了一个简单的`where`子句来过滤掉不需要的标题。我们可以在以下代码中完成所有这些操作：

```
List movies = document.Descendants()
.Where(x => x.Name == "year" && (int.Parse(x.Value) >= 1990 && int.Parse(x.Value)  x.Parent).ToList();
```

现在，上述代码中有许多内容可能需要解释，因为我们之前没有见过，或者可能不够直观。首先，我们搜索的是 year 元素，而不是直接搜索 movie 元素。这使我们能够轻松获取该元素的值，即电影制作的年份，而不必基于 movie 元素的子元素进行更深入的过滤。这种方法之所以可行，唯一的原因是`Parent`属性。`Parent`属性将返回当前`XElement`的父元素的`XElement`。在这种情况下，元素 movie 是 title 元素的父元素，因此我们可以在过滤完成后返回到 movie 元素。我们还对年份进行了一些解析，将其转换为整数类型；但是，在生产代码中不建议这样做，因为这可能会抛出异常。我在这里这样做是为了演示目的。

### 转换结果

LINQ to XML 允许我们使用 LINQ 附带的所有扩展方法，这使我们能够访问`Select`方法。此方法允许我们将结果转换为不同的类或匿名类。我们有一种方法可以访问 XML 库中的书籍，但我们还没有对它们进行任何操作。这种情况即将改变。我们将捕获有关书籍的信息，并将它们放入一个名为`Book`的 C#类中，该类定义如下。

```
class Book
{
public string Author { get; set; }
public string Title { get; set; }
}
List books = document.Descendants()
.Where(x => x.Name == "book")
.Select(x => new Book()
{ Title = x.Element("title").Value,
Author = x.Element("author").Value
}).ToList();
```



上述代码将 XML 文档过滤为仅包含 `book` 元素，然后将 `title` 和 `author` 转换为我们之前定义的 `Book` 类。请注意，这里使用了 `Element` 方法而不是 `Descendants`，因为我们知道 `title` 和 `author` 元素是 `book` 元素的子元素，而非孙元素，因此无需深入更下层。

### 使用 XPath 与 XDocument

如前所述，虽然不推荐，但也可以将 XPath 与 `XDocument` 结合使用。例如，我们可以使用 XPath 获取所有电影的列表：

```csharp
List movies = document.XPathSelectElements("//movie").ToList();
```

需要注意的一点是，这不会像 `XmlDocument` 那样返回 `XmlNode`，而是返回 `XElement`。此外，还有 `XPathSelectElement` 方法，它等同于 `XmlDocument` 的 `SelectSingleNode`。与 `SelectSingleNode` 类似，如果你使用的 XPath 查询会返回多个结果，则仅返回第一个元素。

```csharp
XElement movie = document.XPathSelectElement("//movie");
```

最终，LINQ to XML 允许以更一致的格式轻松访问 XML 文档中的数据查询。

