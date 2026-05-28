# 第 3 章

## LINQ to XML

在本章中，我们将详细分析 LINQ to XML。首先将 XML 文档视为数据源，然后使用 LINQ 查询检索 XML 数据。接着我们将了解如何使用 LINQ to XML 生成 XML 文档。

### 引言

语言集成查询让你专注于需要做什么，而不是如何做。基于这一点，XML 成为了 LINQ 的另一个数据源。

从开发人员的角度来看，XML 并不容易处理，因为万维网联盟的文档对象模型（DOM）不是一个简单的库。DOM 框架通常需要编写大量代码，即使只生成少量的 XML。

## 查询 XML

由于 LINQ to XML 支持 LINQ 标准查询运算符，因此可以将 XML 文档加载到内存中，然后使用常规的 LINQ 查询语法对其进行查询。

我们先通过几个重要的 LINQ to XML 类来分析一个简单查询。清单 3-1 展示了 People 数据库的 XML 表示形式。

`清单 3-1. People 数据库的 XML 表示形式`

`firstPress: LINQ to XML` 128

```xml
<?xml version="1.0" encoding="utf-8" ?>
<people>
  <!--Person section-->
  <person>
    <id>1</id>
    <firstname>Carl</firstname>
    <lastname>Lewis</lastname>
    <idrole>1</idrole>
  </person>
  <person>
    <id>2</id>
    <firstname>Tom</firstname>
    <lastname>Gray</lastname>
    <idrole>2</idrole>
  </person>
  <person>
    <id>3</id>
    <firstname>Mary</firstname>
    <lastname>Grant</lastname>
    <idrole>2</idrole>
  </person>
  <person>
    <id>4</id>
    <firstname>Fabio Claudio</firstname>
    <lastname>Ferracchiati</lastname>
    <idrole>1</idrole>
  </person>
  <!--Role section-->
  <role>
    <id>1</id>
    <roledescription>Manager</roledescription>
  </role>
  <role>
    <id>2</id>
    <roledescription>Developer</roledescription>
  </role>
  <!--Salary section-->
  <salary>
    <idperson id="1" year="2004" salaryyear="10000,0000" />
    <idperson id="1" year="2005" salaryyear="15000,0000" />
  </salary>
</people>
```

在清单 3-1 中，`XDocument` 类提供了 `Elements` 方法，该方法返回 `XElement` 类的元素。`XElement` 类代表了整个 LINQ to XML 库的核心。`XElement` 对象表示 XML 文档中的一个元素。XML 文档中的每个节点以及每个叶子节点都是一个元素。如清单 3-2 中的代码所示，要获取元素的值，必须重复使用 `Elements` 方法。

观察 XML 结构可以看到，`people` 元素是根元素，`person` 元素出现了四次，表示 people 数据源中的四行记录。使用 `XElement` 类提供的 `Elements` 方法，可以获取元素的集合并对其进行迭代。因此，在调用 `Elements("people")` 方法后再追加调用 `Elements("person")` 方法，就可以检索到 XML 文档中的所有四个 `person` 元素。

`where` 条件用于筛选 `person` 元素，以获取标识符等于 1 的那个元素。

`清单 3-2. 从 XML 文档中检索一个人的记录`

```csharp
XDocument xml = XDocument.Load(@"..\..\People.xml");
var query = from p in
            xml.Elements("people").Elements("person")
            where (int)p.Element("id") == 1
            select p;

foreach(var record in query)
{
    Console.WriteLine("Person: {0} {1}",
        record.Element("firstname").Value,
        record.Element("lastname").Value);
}
```

> **注意** ➡ `XElement` 对象的值始终以字符串类型表示。

如果要改变字符串类型，必须将值强制转换为所需类型。清单 3-2 中的代码在 `where` 条件中将其强制转换为 `int`，以检查记录标识符。

最后，`foreach` 语句遍历元素并打印每个人的姓名。使用 `Value` 属性获取元素的值。

`XDocument` 类与 `XElement` 类非常相似（包含相同的方法、属性等），但它表示 XML 文档的根元素。在我们的示例中，`XDocument` 对象代表 `people` 元素。它的 `Load` 方法会将 XML 文档加载到内存中，使我们能够使用 `XDocument` 对象进行查询。

![Image 58](img/index-147_1.jpg)

`firstPress: LINQ to XML` 130

如果您不关心根元素，只想直接访问特定元素，可以使用`XElement`类的`Load`方法。在清单 3-3 中，您可以看到对 XML 数据源应用了相同的查询，但使用的代码更少。

`清单 3-3. 使用更少的代码检索人员数据`

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");

var query = from p in xml.Elements("person")

            where (int)p.Element("id") == 1

            select p;

foreach(var record in query)

{

    Console.WriteLine("Person: {0} {1}",

        record.Element("firstname"),

        record.Element("lastname"));

}
```

可以直接搜索人员记录，而无需为根元素调用`Elements`方法。此外，如果省略`Value`属性（如清单 3-2 所示），则可以调用`ToString`方法，该方法返回包含开始和结束标签的完整元素（见图 3-1）。

*图 3-1. 省略 Value 属性时，输出将是完整元素。*

> **注意** ➡ 将元素强制转换为字符串相当于使用其`Value`属性。

### 搜索属性值

以下代码显示了存储在`idperson`属性中的薪资信息：

```xml
<salary>

    <idperson year="2004"

              salaryyear="10000,0000">1</idperson>

    <idperson year="2005"

              salaryyear="15000,0000">1</idperson>

</salary>
```

显然，LINQ to XML 提供了一种按属性查询元素的方法（参见清单 3-4）。

`清单 3-4. 按属性值查询`

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");

var query = from s in xml.Elements("salary").Elements("idperson")

            where (int)s.Attribute("year") == 2004

            select s;

foreach(var record in query)

{

    Console.WriteLine("Amount: {0}", (string)record.Attribute("salaryyear"));

}
```

`XAttribute`类表示 XML 文档中元素的属性。`Attribute`方法返回其名称指定为参数的属性的值。

## Descendants 和 Ancestors 方法

当元素嵌套较深时，可以使用`Descendants`方法快速导航到所需元素。清单 3-5 演示了如何使用这种更快捷的方式向下导航到嵌套元素。

*清单 3-5. 使用 Descendants 方法向下导航 XML 树*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");

var query = from p in xml.Descendants("person")

            join s in xml.Descendants("idperson")

                on (int)p.Element("id") equals (int)s.Attribute("id")

            select new

            {

                FirstName = p.Element("firstname").Value,

                LastName  = p.Element("lastname").Value,

                Amount    = s.Attribute("salaryyear").Value

            };

foreach(var record in query)

{

    Console.WriteLine("Person: {0} {1}, Salary {2}",

        record.FirstName,

        record.LastName,

        record.Amount);

}
```

清单 3-5 中的代码连接了 XML 数据源中的两个部分：`person`和`salary`。如您所见，查询语法与用于内存对象以及数据库表和视图的语法相同。

相反，`Ancestors`方法向上遍历 XML 树，直至到达根元素。在清单 3-6 中，这两种方法都被用于导航 XML 文档。

*清单 3-6. 使用 Ancestors 和 Descendants 方法在 XML 文档树中导航*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");

var record = xml.Descendants("firstname").First();

foreach(var tag in record.Ancestors())

    Console.WriteLine(tag.Name);
```

首先，`Descendants`方法返回`firstname`元素的集合；但是，如果使用`First`标准运算符，则仅检索第一个元素。现在 XML 树中的光标指向包含 Carl 值的第一个`firstname`元素，因此如果使用`Ancestors`方法上升到文档顶部，则`XElement`项的集合将包含两个标签：`person`和`people`。

> **注意 ➡** `Descendants`和`Ancestors`方法不包含当前节点。例如，如果从根节点开始，将检索除根节点之外的所有元素。可以使用`SelfAndDescendants`和`SelfAndAncestors`方法来包含当前节点。

## 按内容类型查询 XML

我们可以使用 LINQ to XML 不仅查询值，还可以查询类型。例如，我们的示例 XML 数据源包含三条注释。我们可以如清单 3-7 所示搜索所有注释。

![图 59](img/index-150_1.jpg)

*首版：LINQ to XML*

*清单 3-7. 检索 XML 文档中的所有注释*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");
IEnumerable<XComment> record = xml.Nodes().OfType<XComment>();
foreach (XComment comment in record)
    Console.WriteLine(comment);
```

`XComment`类表示 XML 注释。注意我们使用的是`Nodes`方法而不是`Elements`方法。仔细查看图 3-2 可以更好地理解 LINQ to XML 类之间的层次结构。

*图 3-2. LINQ to XML 类层次结构*

`XElement`类与`XComment`类没有直接关联，因此如果要检索注释，必须使用`XNode`类。

因此，通过使用`XElement`的`Nodes`方法，我们可以获得`Node`对象的集合。使用`OfType`标准运算符，我们可以筛选出指定类型的对象——在清单 3-7 中即为`XComment`。

## 查询使用架构的 XML 文档

XML 元素通常与特定命名空间关联，其名称会带有命名空间标识符前缀。例如，Microsoft Office 2003 为 Microsoft Word、Microsoft Excel 等应用程序添加了 XML 支持。如果将简单的 Word 文件保存为 XML 格式，你会得到一个类似于清单 3-8 中片段的 XML 文档。

*首版：LINQ to XML* 134

*清单 3-8. 使用 XML 格式保存的 Microsoft Word 文档*

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<?mso-appli cation progid="Word.Document"?>
<w:wordDocument
    xmlns:w10="urn:schemas-microsoft-com:office:word"
    xmlns:sl="http://schemas.microsoft.com/schemaLibrary/2003/core"
    xmlns:wx="http://schemas.microsoft.com/office/word/2003/auxHint"
    xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
    xmlns:wsp="http://schemas.microsoft.com/office/word/2003/wordml/sp2"
    w:macrosPresent="no"
    w:embeddedObjPresent="no"
    w:ocxPresent="no"
    xml:space="preserve">
    <w:ignoreElements w:val="http://schemas.microsoft.com/office/word/2003/wordml/sp2"/>
    <o:DocumentProperties>
        <o:Title>Hello LINQ to XML</o:Title>
        <o:Author>Fabio Claudio Ferracchiati</o:Author>
        <o:LastAuthor>Fabio Claudio Ferracchiati</o:LastAuthor>
        <o:Revision>1</o:Revision>
        <o:TotalTi me>1</o:TotalT ime>
        <o:Created>2006-08-20T07:54:00Z</o:Created>
        <o:LastSaved>2006-08-20T07:55:00Z</o:LastSaved>
        <o:Pages>1</o:Pages>
        <o:Words>1</o:Words>
        <o:Characters>12</o:Characters>
        <o:Company>APress</o:Company>
        <o:Lines>1</o:Lines>
        <o:Paragraphs>1</o:Paragraphs>
        *firstPress: LINQ to XML*
        <o:CharactersWithSpaces>12</o:CharactersWithSpaces>
        <o:Version>11.8026</o:Version>
    </o:DocumentProperties>
    <w:fonts>
        <w:defaultFonts
            w:ascii="Times New Roman"
            w:fareast="Times New Roman"
            w:h-ansi="Times New Roman"
            w:cs="Times New Roman"/>
    </w:fonts>
    …
    …
</w:wordDocument>
```

要查询 Word 文件的作者，我们需要搜索 `<o:Author>` 标签。`o:` 前缀标识的 XML 命名空间定义为

我们必须将此信息添加到 LINQ to XML 代码中，如清单 3-9 所示。

*清单 3-9. 查询使用命名空间的 XML 文档*

```csharp
XElement xml = XElement.Load(@"..\..\Hello_LINQ to XML.xml");
XNamespace o = "urn:schemas-microsoft-com:office:office";
var query = from w in xml.Descendants(o + "Author") select w;
foreach (var record in query)
    Console.WriteLine("Author: {0}", (string)record);
```

`XNamespace` 类表示 XML 命名空间。如果将 `o` 对象与 “Author” 拼接，`Descendants` 方法会遍历 XML 文档，直到找到 `o` 对象所代表的命名空间中的 `Author` 标签。

你可以用类似的方式搜索特定属性。清单 3-10 中的代码搜索 Word 文档中使用的默认字体样式。

*首版：LINQ to XML* 136

*清单 3-10. 检索带有命名空间快捷方式前缀的属性值*

```csharp
XElement xml = XElement.Load(@"..\..\Hello_LINQ to XML.xml");
XNamespace w =
```

## ElementsBeforeThis 和 ElementsAfterThis 方法

通常需要从当前节点开始检索子元素。使用 `ElementsBeforeThis` 和 `ElementsAfterThis` 方法可以轻松实现，它们分别检索当前元素之前和之后的同级 `XElement` 项集合。清单 3-11 展示了这两种方法的实际运用。

*清单 3-11. 使用 ElementsBeforeThis 和 ElementsAfterThis 方法*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");
XElement firstName = xml.Descendants("firstname").First();
Console.WriteLine("Before <firstname>");
foreach(var tag in firstName.ElementsBeforeThis())
    Console.WriteLine(tag.Name);
Console.WriteLine("");
Console.WriteLine("After <firstname>");
foreach(var tag in firstName.ElementsAfterThis())
    Console.WriteLine(tag.Name);
```

![Image 60](img/index-154_1.jpg)

*firstPress: LINQ to XML*

将光标定位到第一个 `firstname` 元素上后，调用这两个方法将产生图 3-3 所示的输出。

*图 3-3. 输出显示了当前 XML 标签之前和之后的 XML 标签。*

> **注意** ➡ 如果想要检索其他 XML 信息（例如注释），必须使用 `ElementsBeforeThis` 和 `ElementsAfterThis` 的节点版本：`NodesBeforeThis` 和 `NodesAfterThis`。

## 其他功能

`XElement` 类提供了其他有用的属性，便于轻松访问 XML 文档信息。本节将逐一介绍。

### 父元素

该属性允许我们检索当前节点的父元素，如清单 3-12 所示。

*清单 3-12. 使用 Parent 属性检索 firstname 元素的父节点*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");
XElement firstName = xml.Descendants("firstname").First();
Console.WriteLine(firstName.Parent);
```

`firstname` 的父节点是 `person`，因此该代码片段的输出将是完整的 `person` 元素（见图 3-4）。

![Image 61](img/index-155_1.jpg)

![Image 62](img/index-155_2.jpg)

*firstPress: LINQ to XML* 138

*图 3-4. 清单 3-12 中代码片段的输出*

### HasElements 和 HasAttributes

这些属性检查当前元素是否包含子元素或属性。（参见清单 3-13。）

*清单 3-13. 使用 HasElements 和 HasAttributes 分别检查当前节点是否包含子元素和属性*

## 创建和修改 XML 文档

LINQ to XML 不仅提供查询功能，还支持创建和修改 XML 文档。得益于称为**函数构造**的特性，你可以用比 W3C DOM 库更简单的方式创建 XML 文档。

我们将使用函数构造从头创建一个 XML 文档，然后使用其他 LINQ to XML 功能来管理它。

最后，我们将看到几个例子，它们将 LINQ to XML 与 LINQ to SQL 集成，从数据库查询生成 XML 输出。

### 从头创建 XML 文档

如果你习惯于使用 W3C DOM 库或其在 .NET Framework 中的实现，你会发现 LINQ to XML 更简单、更直观。下面这段非常简单的代码片段创建了一个新的 `person` 元素及其子元素：

```csharp
XElement xml = new XElement("people",
    new XElement("person",
        new XElement("id", 1),
        new XElement("firstname", "Carl"),
        new XElement("lastname", "Lewis"),
        new XElement("idrole", 2)));
```

*firstPress：LINQ to XML*

函数构造模型允许我们以“链式”方式使用 LINQ to XML 类。你可以创建具有层次结构的对象，这种结构与 XML 文档中使用的结构相似。而且，这是一种自上而下的 XML 文档创建方法，比 W3C 库的自下而上方法更直观。因此，首先要创建的是根元素 `people`：

`XElement xml = new XElement("people",`

在其构造函数中，我们可以传入另一个 `XElement` 对象（`person`），该对象将成为 `people` 的子元素：

`XElement xml = new XElement("people", new XElement("person",`

我们再向 `person` 构造函数传入其他 `XElement` 对象来定义其子元素：

```csharp
new XElement("person",
    new XElement("id", 1),
    new XElement("firstname", "Carl"),
    new XElement("lastname", "Lewis"),
    new XElement("idrole", 2));
```

生成的 XML 文档如下所示：

```xml
<people>
  <person>
    <id>1</id>
    <firstname>Carl</firstname>
    <lastname>Lewis</lastname>
    <idrole>2</idrole>
  </person>
</people>
```

函数构造基于 `XElement` 类的构造函数，该构造函数接受一个参数对象数组：`public XElement(XName name, params object[] contents)`。由于该构造函数接受泛型对象类型的数组，我们可以向其传入任何类型的信息，例如：

- 将作为子元素添加的 `XElement` 对象

- 将用作当前元素属性的 `XAttribute` 对象

*首版：LINQ to XML* 142

-   将作为当前元素的值的字符串值

-   将被忽略的空值

-   一个 `IEnumerable` 对象，它将被枚举，其元素将递归添加到 XML 文档中

-   将用作当前元素的值（变量、常量、属性或方法调用）

-   将作为子元素添加的 `XComment` 对象

-   将生成处理指令作为子元素的 `XProcessingInstruction` 对象

### 使用 XDeclaration 类

可以使用 `XDocument` 对象来指定 XML 声明，如清单 3-16 所示。

*清单 3-16. 使用 XDocument 类构造函数指定 XML 声明属性*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");
XElement firstName = xml.Descendants("firstname").First();
Console.WriteLine("FirstName tag has attributes: {0}", firstName.HasAttributes);
Console.WriteLine("FirstName tag has child elements: {0}", firstName.HasElements);
Console.WriteLine("FirstName tag's parent has attributes: {0}",
    firstName.Parent.HasAttributes);
Console.WriteLine("FirstName tag's parent has child elements: {0}",
    firstName.Parent.HasElements);
```

通过 `Descendants` 方法将光标定位到第一个 `firstname` 元素后，`HasAttributes` 和 `HasElements` 属性会检查 `firstname` 元素及其父元素是否包含属性和子元素。图 3-5 显示了该代码片段的输出。

*图 3-5. HasElements 和 HasAttributes 属性的实际运用*

![Image 63](img/index-156_1.jpg)

*firstPress: LINQ to XML*

### IsEmpty

该属性检查当前元素是否包含值或为空。（参见清单 3-14。）

*清单 3-14. 使用 IsEmpty 属性检查某些元素是否为空*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");
XElement firstName = xml.Descendants("firstname").First();
Console.WriteLine("Is FirstName tag empty? {0}", firstName.IsEmpty ? "Yes" : "No");

XElement idPerson = xml.Descendants("idperson").First();
Console.WriteLine("Is idperson tag empty? {0}", idPerson.IsEmpty ? "Yes" : "No");
```

图 3-6 显示了这段代码片段的输出。查看 XML 数据源（清单 3-1）可以看到，`firstname` 元素并非空元素，因为它包含值 Carl。同时，`idperson` 标签是空的（且只有属性）。

*图 3-6. 使用 `IsEmpty` 的代码片段输出*

### 声明（Declaration）

通过该属性，我们可以获取 XML 文档声明的相关信息。在清单 3-15 中，我们使用 `XDocument` 类加载 XML 文档，因为它会用所有可能的信息（如 XML 声明、命名空间等）填充 LINQ to XML 类。

在清单 3-15 中，我们使用 `Declaration` 属性从 XML 文档声明中获取 `Encoding`、`Version` 和 `Standalone` 信息。

![Image 64](img/index-157_1.jpg)

*firstPress：LINQ to XML* 140

*清单 3-15. 使用 Declaration 属性*

```csharp
XDocument xml = XDocument.Load(@"..\..\Hello_LINQ to XML.xml");

Console.WriteLine("Encoding: {0}", xml.Declaration.Encoding);
Console.WriteLine("Version: {0}", xml.Declaration.Version);
Console.WriteLine("Standalone: {0}", xml.Declaration.Standalone);
```

图 3-7 显示了清单 3-15 的输出。

*图 3-7. 使用 Declaration 属性的代码片段输出*

# 函数式构造

```csharp
XDocument xml = new XDocument( new
XDeclaration("1.0", "UTF-8", "yes"), new XElement("people",
new XElement("idperson",
new XAttribute("id", 1),
new XAttribute("year", 2004),
new XAttribute("salaryyear", "10000,0000")))); System.IO.StringWriter sw = new System.IO.StringWriter(); xml.Save(sw);
Console.WriteLine(sw);
```

警告 ➡ `XDeclaration` 构造函数存在一个 Bug。即使你将编码值设置为 UTF-16 以外的值，最终仍会使用 UTF-16。

清单 3-16 还演示了如何使用 `XAttribute` 向当前元素添加属性值。此外，`XDocument` 和 `XElement` 类都提供了 `Save` 方法，可将完整的 XML 文档保存到 `StringWriter` 对象中（参见本章后面的“加载和保存 XML”）。图 3-8 显示了清单 3-16 的输出。

![图片 65](img/index-160_1.jpg)

*首版：LINQ to XML*

*图 3-8. 函数式构造使我们能够轻松创建 People XML 文档的一部分。*

## 使用 XNamespace 类创建 XML 文档

如果需要使用 XML 命名空间声明，请使用 `XNamespace` 类。用它创建 XML 文档与用它查询元素和属性类似。我们必须在 `XElement` 类构造函数（或者 `XAttribute` 类，如果要指定属性的话）中使用命名空间变量，然后加上表示元素或属性名称的字符串。

清单 3-17 展示了如何生成之前示例中使用的 Hello_LINQ to XML.xml Microsoft Word XML 文件的前三行。

*清单 3-17. 生成具有 Microsoft Word 格式的 XML 文档片段*

```csharp
XNamespace w
="http://schemas.microsoft.com/office/word/2003/wordml"; XDocument word = new XDocument(new
XDeclaration("1.0", "utf-8", "yes"), new XProcessingInstruction("mso-appli cation",
"progid=\"Word.Document\""),
new XElement(w + "wordDocument" ,
new XAttribute(XNamespace.Xmlns + "w",
w.Uri)));
System.IO.StringWriter sw = new System.IO.StringWriter(); word.Save(sw);
Console.WriteLine(sw);
```

加粗代码展示了如何添加命名空间，以及如何添加与该命名空间关联的元素和属性。上述代码的输出如下：

*首版：LINQ to XML* 144

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<?mso-appli cation progid="Word.Document"?>
<w:wordDocument
/>
```

## 转换 XML

`XElement` 类构造函数一个非常酷的特性是它可以接受 `IEnumerable<XElement>` 集合作为参数。构造函数会自动遍历该集合并为当前元素创建子元素。

这种集合通常由 LINQ 查询产生，因此我们可以查询一个 XML 文档并生成具有不同特征的新 XML 文档。这个过程称为 *XML 转换*，通常使用 W3C 的 XSL 转换（XSLT）语言完成。

但是，通过使用函数式构造并将 `IEnumerable` 集合提供给 `XElement` 的构造函数，我们可以使用 LINQ to XML 轻松地转换 XML 文档。

在清单 3-18 中，People XML 文档中的某些信息被转换为一个 HTML 表格。

*清单 3-18. 将 XML 文档转换为 HTML 代码*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml"); XElement html = new XElement("HTML",
new XElement("BODY",
new XElement("TABLE",
new XElement("TH", "ID"),
new XElement("TH", "Full Name"),
new XElement("TH", "Role"),

from p in xml.Descendants("person")

join r in xml.Descendants("role") on (int)p.Element("idrole") equals (int)r.Element("id")

select new XElement("TR",

    new XElement("TD", p.Element("id").Value),

    new XElement("TD", p.Element("firstname").Value + " " + p.Element("lastname").Value),

    new XElement("TD", r.Element("roledescription").Value)));

html.Save(@"C:\People.html");
```

![Image 66](img/index-162_1.jpg)

*首版：LINQ to XML*

清单 3-18 中的粗体代码是用于创建 HTML 表格内容的 LINQ to XML 查询。它将 XML 文档中的人员信息与角色信息关联起来。然后它选取与 HTML 头部声明的 HTML 列相对应的值。接着，使用`Save`方法将输出保存到 HTML 页面中（参见图 3-9）。

*图 3-9：转换为 HTML 的 People XML 文档*

## 加载和保存 XML

LINQ to XML 提供了简单的方法来加载和保存 XML 文档。在本章的一些示例中我们已经使用了`Load`和`Save`。你所使用的`Load`方法接受一个字符串参数，该参数指定 XML 文件所在的路径。

类似地，`Save`方法接受一个字符串参数，你可以在其中指定存储 XML 文档的路径。不过，这些方法还有其他有趣的重载，我们稍后会介绍。

此外，还有一些其他方法值得一提。例如，`XElement`类提供的`Parse`方法允许开发者从一个字符串开始构建 XML 文档（参见清单 3-19）。

*首版：LINQ to XML* 146

*清单 3-19：从字符串构建 XML 文档*

```csharp
string doc = @"<people>

  <!-- Person section -->

  <person>

    <id>1</id>

    <firstname>Carl</firstname>

    <lastname>Lewis</lastname>

    <idrole>1</idrole>

  </person>

</people>";

XElement xml = XElement.Parse(doc);

Console.WriteLine(xml);
```

如果你使用.NET 的`XmlReader`和`XmlWriter`类来读写 XML 文档，你可以将这些对象传递给`Load`和`Save`方法。清单 3-20 展示了如何将`XmlReader`和`XmlWriter`与`Load()`和`Save()`方法结合使用。

*清单 3-20：使用 XmlReader 读取 XML 文档并使用 XmlWriter 保存*

```csharp
XmlReader reader = XmlReader.Create(@"..\..\People.xml");

XDocument xml = XDocument.Load(reader);

Console.WriteLine(xml);

XElement idperson = xml.Descendants("idperson").Last();

idperson.Add(new XElement("idperson",

    new XAttribute("id", 1),

    new XAttribute("year", 2006),

    new XAttribute("salaryyear", "160000,0000")));

StringWriter sw = new StringWriter();

XmlWriter w = XmlWriter.Create(sw);

xml.Save(w);
```

## 修改 XML

LINQ to XML 提供了在现有 XML 文档中插入、修改和删除元素所需的所有方法。

### 在 XML 文档中插入元素

静态`Create`方法创建一个`XmlReader`对象，并从作为参数指定的路径读取 XML 文档：`XmlReader reader = XmlReader.Create(@"..\..\People.xml");`

然后`XDocument`的`Load`方法加载`XmlReader`对象，构建 LINQ to XML 文档结构：`XDocument xml = XDocument.Load(reader);`

![Image 67](img/index-164_1.jpg)

*首版：LINQ to XML*

类似地，静态`Create`方法基于`StringWriter`对象创建一个`XmlWriter`对象：

```csharp
StringWriter sw = new StringWriter();
XmlWriter w = XmlWriter.Create(sw);
```

当你想要将 XML 输出写入字符串时，这是必要的。`XDocument`类（与`XElement`类相同）提供的`Save`方法接受`XmlWriter`对象，并将对 XML 文档的更改存储到`StringWriter`对象中。

```csharp
w.Close();
Console.WriteLine(sw.ToString());
```

图 3-10 显示了一个新的`idperson`元素已被添加到源 XML 文档中。

*图 3-10：salary 元素有了一个新的 idperson 子元素*

清单 3-20 预览了修改 XML 文档的代码。在下一节中，你将看到如何使用`XElement`方法修改 XML 文档。

在下面的代码片段（与清单 3-20 相同）中，用于向 XML 文档添加新元素的代码以粗体显示：

```csharp
XmlReader reader = XmlReader.Create(@"..\..\People.xml");
XDocument xml = XDocument.Load(reader);
Console.WriteLine(xml);
XElement idperson = xml.Descendants("idperson").Last();
idperson.Add(new XElement("idperson",
    new XAttribute("id", 1),
    new XAttribute("year", 2006),
    new XAttribute("salaryyear", "160000,0000")));
StringWriter sw = new StringWriter();
XmlWriter w = XmlWriter.Create(sw);
xml.Save(w);
w.Close();
Console.WriteLine(sw.ToString());
```

*初版：LINQ to XML* 148

要向 XML 文档中的特定位置添加元素，我们需要使用 `Element` 或 `Descendants` 方法导航到目标节点。然后，利用 `XElement` 的 `Add` 方法，便可将元素添加到正确的位置。

注意 ➡ 如果直接使用 `Add` 方法而不指定 XML 文档中的具体位置，新元素将被添加到文档的末尾。

我们可以使用 `AddFirst` 方法在 XML 文档的开头（根元素之后）插入新元素，如清单 3-21 所示。

*清单 3-21. 使用 `AddFirst` 在 XML 文档开头插入新元素*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");
xml.AddFirst(new XElement("person",
    new XElement("id",5),
    new XElement("firstname","Tom"),
    new XElement("lastname","Cruise"),
    new XElement("idrole",1)));
Console.WriteLine(xml);
```

图 3-11 展示了清单 3-21 的输出结果。

![Image 68](img/index-166_1.jpg)

*初版：LINQ to XML*

*图 3-11. 在 XML 文档开头添加一个新的 person 元素*

将光标定位到目标节点后，使用 `AddAfterThis` 和 `AddBeforeThis` 方法，可以分别在当前节点之后或之前添加新元素。

### 更新 XML 文档中的元素

使用 `XElement` 的 `SetElement` 方法，我们可以用新值更新某个元素。在清单 3-22 中，我们更改了 People XML 文档中第一个 role 元素的描述内容。

*清单 3-22. 使用 `SetElement` 方法修改元素的值*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");
XElement role = xml.Descendants("role").First();
Console.WriteLine("-=-=ORIGINAL-=-=");
Console.WriteLine(role);
role.SetElement("roledescription", "Actor");
Console.WriteLine(string.Empty);
Console.WriteLine("-=-=UPDATED-=-=");
Console.WriteLine(role);
```

到达第一个 role 节点后，我们可以使用 `SetElement` 方法将角色描述改为“Actor”。

（图 3-12 展示了输出结果。）

![Image 69](img/index-167_1.jpg)

![Image 70](img/index-167_2.jpg)

*初版：LINQ to XML* 150

*图 3-12. `SetElement` 方法改变 XML 元素的值*

类似地，使用 `XElement` 类的 `SetAttribute` 方法可以更改指定属性的值。（参见清单 3-23。）

*清单 3-23. 使用 `SetAttribute` 方法更改属性的值*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");
XElement role = xml.Descendants("idperson").First();
Console.WriteLine("-=-=ORIGINAL-=-=");
Console.WriteLine(role);
role.SetAttribute("year", "2006");
Console.WriteLine(string.Empty);
Console.WriteLine("-=-=UPDATED-=-=");
Console.WriteLine(role);
```

从图 3-13 的输出可以看出，第一个 `idperson` 元素的年份已从 2004 更改为 2006。

*图 3-13. 正如 `SetElement` 方法改变元素的值一样，使用 `SetAttribute` 方法可以改变属性的值*

![Image 71](img/index-168_1.jpg)

*初版：LINQ to XML*

注意 ➡ 对于尚未出现在 XML 文档中的元素和属性，使用 `SetElement` 和 `SetAttribute` 方法等同于将它们添加到当前元素。反之，若对已存在的元素指定 `null` 值，则会将该元素从 XML 文档中移除。

最后，要替换 XML 文档中的整个部分为新值，可以使用 `XElement` 的 `ReplaceContent` 方法，如清单 3-24 所示。

*清单 3-24. 使用 `ReplaceContent` 方法替换整个 XML 文档节*

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");
xml.Element("person").ReplaceContent(new XElement("id", 5),
    new XElement("firstname","Tom"),
    new XElement("lastname","Cruise"),
    new XElement("idrole",1));
Console.WriteLine(xml);
```

第一个 `person` 元素被替换为一个新的 `person`，如图 3-14 所示。

`图 3-14. 清单 3-24 的输出`

### 从 XML 文档中删除元素

`XElement` 类提供了两种从 XML 文档中删除元素的方法：`Remove` 和 `RemoveContent`。

应用于当前节点的 `Remove` 方法会从 XML 文档中删除该元素。对 `IEnumerable<XElement>` 集合使用 `Remove` 方法会遍历所有元素并将其删除（参见清单 3-25）。

![图 72](img/index-169_1.jpg)

`第一版：LINQ to XML 152`

#### 清单 3-25. 删除 `idperson` 元素和 `role` 节

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");

xml.Descendants("idperson").First().Remove();

xml.Elements("role").Remove();

Console.WriteLine(xml);
```

`图 3-15` 显示了这段代码片段的输出。

`图 3-15. 输出显示 role 节和一个 idperson 元素已被删除。`

`XElement` 提供的第二种删除方法是 `RemoveContent`，它允许你删除 XML 文档的整个节。在清单 3-26 中，第一个 `role` 元素的所有内容都被删除。

#### 清单 3-26. 删除第一个 `role` 元素的内容

```csharp
XElement xml = XElement.Load(@"..\..\People.xml");

xml.Element("role").RemoveContent();

Console.WriteLine(xml);
```

从 `图 3-16` 的输出可以看出，第一个 `role` 元素失去了其内容，并被一个空标签（`<role />`）替换。

![图 73](img/index-170_1.jpg)

`第一版：LINQ to XML`

`图 3-16. 应用于第一个 role 元素的 RemoveContent 方法`

在当前元素上调用 `RemoveAttribute()` 会删除其所有属性。要仅删除单个属性，必须使用 `SetAttribute` 方法将该属性的值设置为 `null`，如清单 3-23 后的注释所述。

## LINQ to XML 与 LINQ to SQL

本章最后一节介绍两种 LINQ 技术（`LINQ to XML` 和 `LINQ to SQL`）之间的集成方面。

在清单 3-27 中，我们使用 `LINQ to SQL` 查询从数据库中检索所有 `person` 行，从而生成一个类似于 `People.xml` 文件的 XML 文件。

#### 清单 3-27. 查询 SQL Server People 数据库以从 LINQ to SQL 查询生成 XML 文档

```csharp
PeopleDataContext people = new PeopleDataContext();

XElement xml = new XElement("people",

    from p in people.People

    select new XElement("person",

        new XElement("id", p.ID),

        new XElement("firstname", p.FirstName),

        new XElement("lastname", p.LastName),

        new XElement("idrole", p.IDRole)));

Console.WriteLine(xml);
```

通过将 `LINQ to SQL` 查询用作 `XElement` 构造函数的参数，我们可以生成一个内容直接来自数据库数据的 XML 文档。`图 3-17` 显示了清单 3-27 中代码片段的输出。

![图 74](img/index-171_1.jpg)

`第一版：LINQ to XML 154`

`图 3-17. 通过查询 People 数据库生成的 XML 文档`

现在考虑将 XML 文档作为数据源，并查询数据库以搜索新行。如果 XML 文档包含数据库中不存在的新行，则清单 3-28 中的代码使用 `LINQ to SQL` 将其添加到数据库中。

> **注意** ➡ 要执行清单 3-28 中显示的代码，必须取消注释清单 3-27 的代码。这是因为清单 3-28 中的代码只是将一条新记录添加到由清单 3-27 中的代码检索到的 `xml` 对象中。

#### 清单 3-28. 在 XML 文档中搜索新记录并最终将其添加到数据库

```csharp
xml.Add(new XElement("person",

    new XElement("id", 5),

    new XElement("firstname", "Tom"),

    new XElement("lastname", "Cruise"),

    new XElement("idrole", 1)));

Console.WriteLine(xml);

AddPerson(xml, people);
```

`第一版：LINQ to XML`

使用清单 3-27 中创建的 XML 文档，代码添加一个新的 `person` 元素，并将最终的 `XElement` 对象传递给 `AddPerson` 方法，该方法会检查 XML 文档中的新记录，最终将其添加到数据库中。清单 3-29 显示了 `AddPerson` 方法的代码。

#### 清单 3-29. 添加从 XML 文档读取的、数据库中尚不存在的新人员记录

```csharp
private static void AddPerson(XElement xml, PeopleDataContext peopledb)

{

    var people = xml.Descendants("person");

    foreach(var person in people)

    {

        var query = from p in peopldb.People

                    where p.ID == (int)person.Element("id")

                    select p;

        if (query.ToList().Count == 0)

        {

            Person per = new Person();

            per.FirstName = person.Element("firstname").Value;

            per.LastName = person.Element("lastname").Value;

            per.IDRole = (int)person.Element("idrole");

            peopledb.People.Add(per);

        }

    }

    peopledb.SubmitChanges();

}
```

`AddPerson` 方法的主体检索 XML 文档中的 `person` 元素集合：

```csharp
var people = xml.Descendants("person");
```

然后遍历该集合，并通过主键为每个 `person` 查询 `People` 表：

```csharp
var query = from p in peopldb.People

            where p.ID == (int)person.Element("id")

            select p;
```

如果 `ToList` 方法生成的集合不包含任何项，则说明该 `person` 不在表中；在这种情况下，会创建一个新的 `Person` 对象，用从 XML 文档中读取的值填充它，并将其添加到 `People` 中。

*第一版：LINQ to XML 156*

一旦所有 XML 元素都被处理完毕，通过 `SubmitChanges()` 将插入操作传播到数据库。

## 总结

你已经看到，使用 LINQ to XML 查询 XML 文档很容易，只需要了解 LINQ 查询语法即可。

你不再需要成为 XML 专家就能轻松处理 XML 数据。你可以专注于你想要做什么，而不是如何去做！

此外，你还看到了 LINQ to XML 如何允许你轻松创建 XML 文档并修改其内容。

我们已到达本章的结尾，也是本书的结尾。你已经了解了这项伟大的新技术 LINQ 的所有主要特性，它虽然仍处于测试阶段，但已经足够成熟，可以应用于实际应用程序中。LINQ 是 .NET 数据访问的未来——而未来已来。

# 文档大纲

*   Visual C# 2005 的 LINQ
    *   目录
    *   引言
    *   第 1 章 LINQ to Objects
    *   第 2 章 LINQ to ADO.NET
    *   第 3 章 LINQ to XML