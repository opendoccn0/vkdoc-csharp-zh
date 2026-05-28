# 3. 修改 XML

在 C# 中处理 XML 时，读取 XML 只是其中一部分。加载 XML 文档后，有时需要对其进行修改，尤其是在计划将 XML 写回文件时。以下步骤将引导你完成使用 `XmlDocument` 和 `XDocument` 修改 XML 的过程。本章将继续使用图书馆 XML，并假设所有 XML 都已加载到实例化的 `XmlDocument` 或 `XDocument` 中，并命名为 `document`。提醒一下，以下是图书馆 XML：

```xml
<library>
  <book checkedout="no">
    <title>To Kill a Mockingbird</title>
    <author>Harper Lee</author>
  </book>
  <book checkedout="no">
    <title>Pride and Prejudice</title>
    <author>Jane Austen</author>
  </book>
  <movie year="1974">
    <title>The Great Gatsby</title>
    <director>F. Scott Fitzgerald</director>
  </movie>
  <movie year="1984">
    <title>1984</title>
    <director>George Orwell</director>
  </movie>
  <movie year="1933">
    <title>King Kong</title>
    <director>Merian C. Cooper</director>
  </movie>
  <movie year="2005">
    <title>King Kong</title>
    <director>Peter Jackson</director>
  </movie>
  <movie year="1962">
    <title>To Kill A Mockingbird</title>
    <director>Robert Mulligan</director>
  </movie>
  <movie year="1999">
    <title>The Green Mile</title>
    <director>Frank Darabont</director>
  </movie>
</library>
```

## 使用 XmlDocument

让我们从 `XmlDocument` 开始。

### 修改属性

由于我们以图书馆为例，最常见的修改是借出或归还一本书。因为图书馆 XML 结构将“已借出”或“已归还”作为属性，所以我们必须学习如何修改属性，以确保图书馆有正确的图书清单。首先，我们需要确保找到正确的书。在此示例中，一位图书馆读者正在借阅《杀死一只知更鸟》。首先，我们需要找到这本书，然后才能修改属性。修改属性与在字典中设置值没有什么不同。毕竟，`XmlNode` 上的 `Attributes` 属性本质上就是如此。

```csharp
XmlDocument doc = new XmlDocument();
doc.Load("library.xml");
XmlNode book = doc.SelectSingleNode("//book[title='To Kill a Mockingbird']");
book.Attributes["checkedout"].Value = "yes";
```

上述代码会将我们的属性从 `"no"` 更改为 `"yes"`，如图 3-1 所示。

![A432799_1_En_3_Fig1_HTML.jpg](img/A432799_1_En_3_Fig1_HTML.jpg)

图 3-1. 修改 `checkedout` 属性后的图书 XML

### 修改元素

我们已经修改了一本书的属性，表明该书已被借出，现在让我们更进一步，修改一个元素。假设我们有一部电影的新版本，其发行年份与现有记录不同。我们需要更改 `year` 元素，使其正确反映图书馆当前的馆藏。在此示例中，假设图书馆购买了《绿里奇迹》的十周年纪念版。因此，我们需要更新该特定电影的年份。

```csharp
XmlDocument doc = new XmlDocument();
doc.Load("library.xml");
XmlNode movie = doc.SelectSingleNode("//movie[title='The Green Mile']");
XmlNode movieYear = movie.SelectSingleNode("year");
movieYear.InnerText = "2009";
```

我们首先选择 `movie` 节点，然后获取该 `movie` 节点下的 `year` 元素。一旦获得该元素，我们就可以自由更改其值。请注意，我们必须使用 `InnerText` 属性而不是 `Value`。这是处理 `XmlDocument` 及其相关类时出现的众多不一致之处之一。如果你编写的代码中某个元素应该有值却没有，请检查你是否使用了 `Value` 而不是 `InnerText`。运行上述代码后，将得到如图 3-2 所示的输出。

![A432799_1_En_3_Fig2_HTML.jpg](img/A432799_1_En_3_Fig2_HTML.jpg)

图 3-2. 图书馆中《绿里奇迹》十周年纪念版的更新

### 添加属性

在图书馆中，人们可能会意外损坏电影，尤其是 DVD 光盘，很容易被划伤。目前我们的图书馆没有跟踪这种损坏情况，因此让我们添加一个属性来跟踪它。毕竟，这是电影的一个描述性特征。

```csharp
XmlDocument doc = new XmlDocument();
doc.Load("library.xml");
XmlNodeList movies = doc.SelectNodes("//movie");
foreach(XmlNode movie in movies)
{
XmlAttribute attribute = doc.CreateAttribute("damaged");
attribute.Value = "no";
movie.Attributes.Append(attribute);
}
```

用于创建属性的代码并不像人们期望的那样直接。毕竟，我们之前访问属性就像访问字典的一部分一样。为了创建属性，我们必须使用将要使用该属性的 `XmlDocument` 类的实例。换句话说，如果你要将属性添加到由 `XmlDocument` 实例表示的文档中的 XML 上，那么你需要使用该实例通过 `CreateAttribute` 方法来创建属性。现在我们有了一个 `XmlAttribute` 实例，我们可以修改其值，然后将其添加到 `XmlNode` 电影实例中。图 3-3 显示了添加属性后 `movie` 元素的样子。

![A432799_1_En_3_Fig3_HTML.jpg](img/A432799_1_En_3_Fig3_HTML.jpg)

图 3-3. 添加 `damaged` 属性后的输出

### 添加元素

我们已经为图书馆中的 `movie` 元素添加了 `damaged` 属性，但这还不是全部。图书馆的馆藏会不断增加，因此我们应该讨论如何添加新项目。假设我们的图书馆购买了一本新书。我们可以用类似于之前创建属性的方式来创建这本书。

```csharp
XmlDocument doc = new XmlDocument();
doc.Load("library.xml");
XmlNode book = doc.CreateElement("book");
XmlAttribute checkedOut = doc.CreateAttribute("checkedout");
XmlAttribute damaged = doc.CreateAttribute("damaged");
checkedOut.Value = "no";
damaged.Value = "no";
book.Attributes.Append(checkedOut);
book.Attributes.Append(damaged);
```

在上面的代码中，我们看到 `CreateElement` 方法是从 `XmlDocument` 的实例上调用的。这将创建一个名为 `"book"` 的 `XmlNode`。一旦我们有了 `book` 元素，就需要使用与之前相同的技术添加属性。此代码的输出如图 3-4 所示。

![A432799_1_En_3_Fig4_HTML.jpg](img/A432799_1_En_3_Fig4_HTML.jpg)

图 3-4. 创建新 `book` 元素的输出

我们有了一个 `book` 元素，但缺少这本书的所有信息。我们缺少书名和作者，现在让我们添加它们，但首先需要创建新的元素。

```csharp
XmlNode title = doc.CreateElement("title");
title.InnerText = "A Clockwork Orange";
XmlNode year = doc.CreateElement("year");
year.InnerText = "1962";
book.AppendChild(title);
book.AppendChild(year);
```

利用上文中的 `XmlDocument` 实例 `"doc"` 和 `XmlNode` 实例 `"book"`，我们可以像之前一样，通过 `CreateElement` 方法创建新的 `XmlNode` 实例。新的方法以 `AppendChild` 的形式出现。`AppendChild` 方法会接收一个 `XmlNode`，并将其作为调用该方法的 `XmlNode` 实例的子节点添加进去。请注意，这些元素在最终的 XML 输出中会按照添加的顺序排列。完整的代码示例如下，输出结果如图 3-5 所示：

![A432799_1_En_3_Fig5_HTML.jpg](img/A432799_1_En_3_Fig5_HTML.jpg)

图 3-5. 为 book 添加属性和子节点后的输出

# 添加书籍到图书馆

```csharp
XmlDocument doc = new XmlDocument();
doc.Load("library.xml");
XmlNode book = doc.CreateElement("book");
XmlAttribute checkedOut = doc.CreateAttribute("checkedout");
XmlAttribute damaged = doc.CreateAttribute("damaged");
checkedOut.Value = "no";
damaged.Value = "no";
book.Attributes.Append(checkedOut);
book.Attributes.Append(damaged);
XmlNode title = doc.CreateElement("title");
title.InnerText = "A Clockwork Orange";
XmlNode year = doc.CreateElement("year");
year.InnerText = "1962";
book.AppendChild(title);
book.AppendChild(year);
```

在我们可以说已将一本新书添加到图书馆之前，还有最后一步，那就是将其实际添加回底层的 XML 库中。为此，我们需要获取 `books` 元素的一个实例，然后只需在该实例上使用 `AppendChild` 方法来添加这本书。如果我们使用前面代码示例中的 `book` 实例，可以看到我们只需要再添加两行代码：

```csharp
XmlNode books = doc.SelectSingleNode("//books");
books.AppendChild(book);
```

完整的代码示例如下，输出结果如图 3-6 所示：

![A432799_1_En_3_Fig6_HTML.jpg](img/A432799_1_En_3_Fig6_HTML.jpg)

图 3-6. 将《发条橙》添加到图书馆后，`books` 元素的最终输出

```csharp
XmlDocument doc = new XmlDocument();
doc.Load("library.xml");
XmlNode book = doc.CreateElement("book");
XmlAttribute checkedOut = doc.CreateAttribute("checkedout");
XmlAttribute damaged = doc.CreateAttribute("damaged");
checkedOut.Value = "no";
damaged.Value = "no";
book.Attributes.Append(checkedOut);
book.Attributes.Append(damaged);
XmlNode title = doc.CreateElement("title");
title.InnerText = "A Clockwork Orange";
XmlNode year = doc.CreateElement("year");
year.InnerText = "1962";
book.AppendChild(title);
book.AppendChild(year);
XmlNode books = doc.SelectSingleNode("//books");
books.AppendChild(book);
```

## 合并文档

假设现在有两个 XML 文档需要合并成一个 XML 文档。你可以手动完成，也可以使用 C# 和 `XmlDocument` 来合并它们。

合并两个或多个 `XmlDocument` 并不像选择一个元素然后将其添加到另一个 `XmlDocument` 那样直接。`XmlDocument` 只允许一个 `XmlNode` 存在于一个文档中，这就是为什么你不能直接复制，因为对源文档的引用仍然存在。相反，你必须使用 `ImportNode` 方法将节点导入到新文档中。这可以允许进行深度添加，即添加这个特定的 `XmlNode` 及其所有子节点，或者浅度添加，即只添加没有子节点的 `XmlNode`。在下面的代码中，我们加载了两次 library，然后从源库中取出第一部电影并将其添加到目标库中。你可以将其视为网络中的两个不同图书馆，一部电影在第一个图书馆被借出，在第二个图书馆被归还。（见图 3-7）

![A432799_1_En_3_Fig7_HTML.jpg](img/A432799_1_En_3_Fig7_HTML.jpg)

图 3-7. `movies` 元素的 `InnerXML` 输出

```csharp
XmlDocument source = new XmlDocument();
source.Load("library.xml");
XmlDocument target = new XmlDocument();
target.Load("library.xml");
XmlNodeList movies = source.SelectNodes("//movie");
XmlNode movie = target.ImportNode(movies[0], true);
target.SelectSingleNode("//movies").AppendChild(movie);
```

注意在图 3-7 中，电影《金刚》出现了三次。前两次是预期的，但 `movies` 元素底部的最后一个《金刚》是第一个《金刚》的副本。这就是我们从源库添加的元素。

前面的示例使用了深度复制，但如果我们不想引入所有子元素呢？我们可以再次使用 `ImportNode` 方法，但这次将深度复制参数传入 `false` 而不是 `true`。这次，我们使用 XPath 查询 `movies` 元素来选择所有电影，然后将没有子节点的 `movies` 元素移动到目标文档中。（见图 3-8）

![A432799_1_En_3_Fig8_HTML.jpg](img/A432799_1_En_3_Fig8_HTML.jpg)

图 3-8. 合并两个库后的库版本

```csharp
XmlDocument source = new XmlDocument();
source.Load("library.xml");
XmlDocument target = new XmlDocument();
target.Load("library.xml");
XmlNode movie = source.SelectSingleNode("//movies");
XmlNode targetMovie = target.ImportNode(movie, false);
target.SelectSingleNode("library").AppendChild(targetMovie);
```

从图 3-8 的输出中，你可以看到一个空的 `movies` 元素被添加到了库中。代码只做了一个小改动，将 `true` 改为 `false`，就极大地改变了 XML 的复制方式。

## 移除属性

假设我们的图书馆要下架《傲慢与偏见》并将其撤出流通。需要做的第一件事是移除该书被借出的能力。然而，要实现这一点，我们需要移除 `checkedout` 属性。

移除属性时，我们需要获取包含该属性的 `XmlNode` 实例。在这种情况下，我们使用 XPath 来获取 `book` 元素。然后，我们可以通过 `XmlNode`（即 `prideAndPrejudice`）的 `Attributes` 属性来访问这些属性。之后，我们从 `Attributes` 属性中获取 `checkedout` 属性。一旦我们有了 `XmlAttribute checkedout` 的实例，就可以通过 `Attributes` 属性的 `Remove` 方法来移除它。此操作的输出如图 3-9 所示。

![A432799_1_En_3_Fig9_HTML.jpg](img/A432799_1_En_3_Fig9_HTML.jpg)

图 3-9. 移除 `checkedout` 属性后《傲慢与偏见》书籍的输出

```csharp
XmlDocument doc = new XmlDocument();
doc.Load("library.xml");
XmlNode prideAndPrejudice = doc.SelectSingleNode("//book[title='Price and Prejudice']");
XmlAttribute checkedOut = prideAndPrejudice.Attributes["checkedout"];
prideAndPrejudice.Attributes.Remove(checkedOut);
```

## 移除元素

从《傲慢与偏见》中移除属性后，我们想要完全移除这本书。为此，我们必须移除代表这本书的 `XmlNode` 实例。

# 操作 XML 文档

## 移除元素

```csharp
XmlDocument doc = new XmlDocument();
doc.Load("library.xml");
XmlNode books = doc.SelectSingleNode("//books");
XmlNode prideAndPrejudice = books.SelectSingleNode("//book[title='Price and Prejudice']");
books.RemoveChild(prideAndPrejudice);
```

我们首先必须获取要移除元素的父节点。这是因为移除 `XmlNode` 的方法只会移除子节点，而不会移除任何比子节点更远的后代节点。一旦我们有了 `books` 的 `XmlNode` 实例，就需要使用 XPath 搜索我们的《傲慢与偏见》书籍 `XmlNode`。最后，我们可以调用 `RemoveChild` 并传入我们的 `prideAndPrejudice` 实例。完成后，我们的 `books` `XmlNode` 将如图 3-10 所示。

![A432799_1_En_3_Fig10_HTML.jpg](img/A432799_1_En_3_Fig10_HTML.jpg)

图 3-10. 移除书籍《傲慢与偏见》

## 保存更改

完成修改后，我们需要确保这些更改已写入磁盘。使用 `XmlDocument` 实例时，只需调用 `Save` 方法并传入文件名即可。假设我们已经对库进行了修改，并拥有一个名为 `doc` 的 `XmlDocument` 实例，只需调用一次即可完成。

```csharp
doc.Save("library-update.xml");
```

更新后的库内容如下：

```
杀死一只知更鸟
哈珀·李

傲慢与偏见
简·奥斯汀

了不起的盖茨比
F·斯科特·菲茨杰拉德

乔治·奥威尔

发条橙

金刚

金刚

杀死一只知更鸟

绿里奇迹
```

## LINQ to XML

现在让我们尝试使用 LINQ to XML。

### 修改属性

通过使用 LINQ to XML，您也可以像使用 `XmlDocument` 一样修改属性。首先，让我们找出所有当前已借出的书籍。（见图 3-11。）

![A432799_1_En_3_Fig11_HTML.jpg](img/A432799_1_En_3_Fig11_HTML.jpg)

图 3-11. 唯一一本已借出的书籍

```csharp
XDocument library = XDocument.Load("library.xml");
IEnumerable checkedOutBooks = library.Descendants()
    .Where(x => x.Name == "book"
        && x.Attribute("checkedout").Value == "yes");
```

这将只返回一本书：《了不起的盖茨比》。现在假设由于某种原因，所有书籍都已归还图书馆，没有一本书外借。通过使用 LINQ to XML，我们不仅可以获取所有当前已借出的书籍，还可以修改 `checkedout` 属性，以显示没有书籍外借。（见图 3-12。）

![A432799_1_En_3_Fig12_HTML.jpg](img/A432799_1_En_3_Fig12_HTML.jpg)

图 3-12. 显示 `checkedout` 属性已更改

```csharp
XDocument library = XDocument.Load("library.xml");
IEnumerable checkedOutBooks = library.Descendants()
    .Where(x => x.Name == "book" && x.Attribute("checkedout").Value == "yes");
foreach (XElement book in checkedOutBooks)
{
    book.Attribute("checkedout").Value = "no";
}
```

上面的示例只“归还”了一本书，因为那是唯一一本被借出的书。这段代码允许我们归还任意多本已借出的书籍，因为它会提取所有已借出的书籍，然后对其进行迭代。

### 修改元素

就像在 LINQ to XML 中修改属性一样，我们也可以修改元素。修改元素的方式与我们刚刚修改属性的方式类似。我们只需省去对属性进行筛选的步骤。在此示例中，假设图书馆淘汰了《绿里奇迹》的原始版本，并购买了“导演剪辑版”。我们必须更新目录，以便拥有最新版本。我们可以使用可靠的 LINQ to XML 来修改 `title` 元素：

```csharp
XDocument library = XDocument.Load("library.xml");
XElement theGreenMile = library.Descendants()
    .Where(x => x.Name == "title" && x.Parent.Name == "movie" && x.Value == "The Green Mile").FirstOrDefault();
theGreenMile.Value = "The Green Mile (Director's Cut)";
```

现在，上面的代码中发生了一些更巧妙的事情。请注意，`Where` 方法有三个谓词，而不是两个。在此示例中，我们需要检查三件事：元素名称、元素父级名称和元素值。我们想要查找父级名称的原因是为了确保只修改电影元素。如果我们只使用之前的条件，也可能修改书籍元素。该代码产生的输出如图 3-13 所示。

![A432799_1_En_3_Fig13_HTML.jpg](img/A432799_1_En_3_Fig13_HTML.jpg)

图 3-13. 更新《绿里奇迹》标题后的输出

### 添加属性

还记得我们在上一节中如何向电影添加 `damaged` 属性吗？现在，让我们使用 LINQ to XML 为书籍添加一个：

```csharp
XDocument library = XDocument.Load("library.xml");
IEnumerable books = library.Descendants().Where(x => x.Name == "book");
foreach(XElement book in books)
{
    book.Add(new XAttribute("damaged", "no"));
}
```

请注意，使用 LINQ to XML 添加属性是多么简单。我们添加一个新的 `XAttribute` 实例，甚至可以在方法中直接实例化它，因为构造函数包含了该属性所需的所有信息。您可以在图 3-14 中看到此操作的输出。

![A432799_1_En_3_Fig14_HTML.jpg](img/A432799_1_En_3_Fig14_HTML.jpg)

图 3-14. 添加 `damaged` 属性

### 添加元素

LINQ to XML 通过使用 `Add` 方法，保持了向 `XDocument` 实例添加数据的非常标准的方式。我们将向图书馆添加另一本书，但这次我们将使用 LINQ to XML：

```csharp
XDocument library = XDocument.Load("library.xml");
XElement books = library.Descendants().Where(x => x.Name == "books").First();
XElement book = new XElement("book");
book.Add(new XElement("title", "The Cat in the Hat"));
book.Add(new XElement("author", "Dr. Seuss"));
books.Add(book);
```

我们首先获取 `books` 元素，因为我们要添加一本新书。然后，我们需要为我们的新书创建一个 `XElement` 实例，并在构造函数中传入元素名称。与 `XmlDocument` 不同的一点是，在 LINQ to XML 中，您可以独立实例化 `XElement` 以及其他类，而无需依赖 `XmlDocument` 来创建它们。一旦我们实例化了书籍，就可以继续使用 `Add` 方法来添加标题和作者。因为我们只需要元素名称和元素值，所以可以直接在 `Add` 方法内部使用 `XElement` 构造函数来实例化一个 `XElement` 类。当然，也可以在 `Add` 方法外部实例化 `XElement`，就像我们对 `book` 变量所做的那样。完成所有操作后，我们将得到图 3-15 中的输出。

![A432799_1_En_3_Fig15_HTML.jpg](img/A432799_1_En_3_Fig15_HTML.jpg)

图 3-15. 添加《戴帽子的猫》书籍元素后的 `books` 元素

### 合并文档

微软不仅让使用 LINQ to XML 添加元素和属性变得简单，还让合并文档也变得容易。我们将重新审视两个图书馆之间移动书籍的示例。我们有第一个图书馆，即我们之前看到的那个，我们称之为 `firstLibrary`。

# LINQ to XML 操作示例

我们有一个名为 `firstLibrary` 的图书馆，其内容如下：

```
杀死一只知更鸟
哈珀·李

傲慢与偏见
简·奥斯汀

了不起的盖茨比
F·斯科特·菲茨杰拉德

乔治·奥威尔

金刚

金刚

杀死一只知更鸟

绿里奇迹
```

但我们还有第二个图书馆，我们巧妙地称之为 `secondLibrary`。

```
杀死一只知更鸟
哈珀·李

傲慢与偏见
简·奥斯汀

乔治·奥威尔
```

我们想把《了不起的盖茨比》从 `firstLibrary` 移到 `secondLibrary`。为此，我们首先从 `firstLibrary` 中选择《了不起的盖茨比》的 `book` 元素，然后从 `secondLibrary` 中选择 `books` 元素。然后，我们可以使用 `Add` 方法将《了不起的盖茨比》添加到 `secondLibrary`。完成所有操作后，我们将看到图 3-16 中的输出。

![A432799_1_En_3_Fig16_HTML.jpg](img/A432799_1_En_3_Fig16_HTML.jpg)

图 3-16. 添加《了不起的盖茨比》后第二个图书馆的输出

```csharp
XDocument firstLibrary = XDocument.Load("library.xml");
XElement gatsby = firstLibrary.Descendants()
    .Where(x => x.Name == "title" && x.Value == "The Great Gatsby")
    .Select(x => x.Parent).First();
XDocument secondLibrary = XDocument.Load("library2.xml");
XElement secondLibraryBooks = secondLibrary.Descendants()
    .Where(x => x.Name == "books").First();
secondLibraryBooks.Add(gatsby);
```

## 移除属性

我们已经添加了属性，但有时需要移除它们。例如，如果我们要将图书馆中的一本书下架，需要确保它在系统中未被标记为已借出。为此，我们可以移除该属性。移除属性的方式并不像添加属性那样直接。我们需要使用 `Remove` 方法，但它并不在 `XElement` 实例上，而是在 `XAttribute` 实例上。

```csharp
XDocument library = XDocument.Load("library.xml");
XElement theGreatGatsby = library.Descendants()
    .Where(x => x.Name == "title" && x.Value == "The Great Gatsby")
    .Select(x => x.Parent).First();
XAttribute checkedout = theGreatGatsby.Attributes("checkedout").First();
checkedout.Remove();
```

一如既往，要获取属性，我们需要先获取 `book` 元素，因此我们搜索《了不起的盖茨比》。找到后，我们在 `XElement` 实例上使用 `Attributes` 方法。如果传入名称，它将返回所有具有该名称的 `XAttribute` 的 `IEnumerable`；如果不传名称，则返回所有属性的 `IEnumerable`。由于我们只需要一个属性，我们将搜索 `checkedout`，然后获取第一个实例。这将返回一个代表 `checkedout` 属性的 `XAttribute` 实例。我们必须在这个实例上调用 `Remove`。完成后，我们将得到图 3-17 所示的输出。

![A432799_1_En_3_Fig17_HTML.jpg](img/A432799_1_En_3_Fig17_HTML.jpg)

图 3-17. 移除 `checkedout` 属性后的《了不起的盖茨比》

## 移除元素

继续我们让《了不起的盖茨比》从图书馆下架的例子，我们需要从图书馆中移除代表《了不起的盖茨比》的 `book` 元素。

```csharp
XDocument library = XDocument.Load("library.xml");
XElement theGreatGatsby = library.Descendants()
    .Where(x => x.Name == "title" && x.Value == "The Great Gatsby")
    .Select(x => x.Parent).First();
theGreatGatsby.Remove();
```

移除代表《了不起的盖茨比》的 `XElement` 实例的方法与我们移除属性的方法相同：`Remove`。与属性示例一样，我们获取要移除的对象实例（在本例中，是代表《了不起的盖茨比》的 `XElement` 实例），然后直接调用 `Remove` 方法。虽然这不像添加属性或元素那样直观，但能够移除属性和元素在所有 LINQ to XML 类型中是一致的。

## 保存更改

完成所有更改后，我们需要将 `XDocument` 实例保存回 XML 文件。使用 LINQ to XML 实现这一点，就像使用 `XmlDocument` 一样，我们只需调用 `Save` 方法。保存我们通过移除《了不起的盖茨比》所做的更改后，XML 如下所示。

```xml
<library>
  <book>
    <title>To Kill a Mockingbird</title>
    <author>Harper Lee</author>
  </book>
  <book>
    <title>Price and Prejudice</title>
    <author>Jane Austen</author>
  </book>
  <book>
    <author>George Orwell</author>
  </book>
  <book>
    <title>King Kong</title>
  </book>
  <book>
    <title>King Kong</title>
  </book>
  <book>
    <title>To Kill A Mockingbird</title>
  </book>
  <book>
    <title>The Green Mile</title>
  </book>
</library>
```