# 排版后的内容

你可以通过使用 `Keep` 方法来保留一个原本会被删除的值，就像这样：`TempData.Keep("Date");`

`Keep` 方法并不能永久保护某个值。如果该值被再次读取，它将再次被标记为待删除。如果你希望存储项目使其不会被自动删除，请改用会话数据。

## 第 12 章 ■ 控制器与操作

### 返回文本数据

除了 HTML 之外，还有许多其他基于文本的数据格式，你可能希望你的 Web 应用程序生成这些格式作为响应。这些格式包括：

- XML，以及 RSS 和 Atom（它们是 XML 的特定子集）
- JSON（通常用于 AJAX 应用程序）
- CSV（用于导出表格数据）
- 纯文本

MVC 框架对 JSON 有专门的支持，我们稍后将进行演示。对于所有其他数据类型，我们可以使用通用型的 `ContentResult` 操作结果。清单 12-25 提供了一个演示。

*清单 12-25\. 从操作方法返回文本数据*

```
public ContentResult Index() {
    string message = "This is plain text";
    return Content(message, "text/plain", Encoding.Default);
}
```

我们通过 `Controller.Content` 辅助方法创建 `ContentResult`，该方法接受三个参数：

- 第一个参数是你想要发送的文本数据。
- 第二个参数是响应的 HTTP content-type 标头的值。你可以轻松地在网上查找这些值，或者使用 `System.Net.Mime.MediaTypeNames` 类来获取一个值。对于纯文本，该值为 `text/plain`。
- 最后一个参数指定用于将文本转换为字节序列的编码方案。

你可以省略最后两个参数，在这种情况下，框架会假定数据是 HTML（其内容类型为 `text/html`）。它会尝试选择一种浏览器在你正在处理的请求中声明支持的编码格式。这允许你像这样仅返回文本：

```
return Content("This is plain text");
```

事实上，你还可以更进一步。如果你从操作方法返回任何不是 `ActionResult` 的对象，MVC 框架将尝试将数据序列化为字符串值，并将其作为 HTML 发送到浏览器，如清单 12-26 所示。

*清单 12-26\. 从操作方法返回非 ActionResult 对象*

```
public object Index() {
    return "This is plain text";
}
```

![图片 138](img/index-411_1.png)

## 第 12 章 ■ 控制器与操作

你可以在图 12-4 中看到结果在浏览器中的显示方式。

*图 12-4\. 浏览器显示以 text/html 内容类型值传递的纯文本*

### 单元测试：内容结果

测试返回 `ContentResult` 的操作方法相当简单，只要你能在测试方法中有意义地比较文本即可。以下是对清单 12-25 中所示操作方法的简单测试：

```
[TestMethod]
public void ContentTest() {
    // 安排 - 创建控制器
    ExampleController target = new ExampleController();

    // 操作 - 调用操作方法
    ContentResult result = target.Index();

    // 断言 - 检查结果
    Assert.AreEqual("text/plain", result.ContentType);
    Assert.AreEqual("This is plain text", result.Content);
}
```

`ContentResult.Content` 属性提供了对结果所包含内容的访问，而 `ContentType` 属性可用于获取数据的 MIME 类型。`ContentResult` 类还定义了一个 `ContentEncoding` 属性，但在单元测试中通常省略该属性，因为该值通常由 MVC 框架根据用户浏览器提供的信息来确定。

## 第 12 章 ■ 控制器与操作

### 返回 XML 数据

从操作方法返回 XML 数据非常简单，尤其是当你使用 LINQ to XML 和 `XDocument` API 从对象生成 XML 时。清单 12-27 提供了一个演示。

*清单 12-27\. 在操作方法中生成 XML*

```
public ContentResult XMLData() {
    StoryLink[] stories = GetAllStories();
    XElement data = new XElement("StoryList", stories.Select(e => {
        return new XElement("Story",
            new XAttribute("title", e.Title),
```



```csharp
new XAttribute("description", e.Description),
new XAttribute("link", e.Url));
}));
return Content(data.ToString(), "text/xml");
}
```

用于生成 XML 的 `StoryLink` 类定义如下：

```csharp
public class StoryLink
{
    public string Title { get; set; }
    public string Description { get; set; }
    public string Url { get; set; }
}
```

该操作方法的结果是一个 XML 片段：

```xml
<StoryList>
  <Story title="第一个示例故事" description="这是第一个示例故事"
         link="/Story/1" />
  <Story title="第二个示例故事" description="这是第二个示例故事"
         link="/Story/2" />
  <Story title="第三个示例故事" description="这是第三个示例故事"
         link="/Story/3" />
</StoryList>
```

> **提示：** 如果你不熟悉 LINQ to XML 和 `XDocument` API，那么它们值得研究。它们提供了我们所见过的最简单、最优雅的 XML 处理方式。Adam 在他与 Joe Ratz 合著的、同样由 Apress 出版的 *Pro LINQ in C# 2010* 一书中深入探讨了这个主题。

### 返回 JSON 数据

近年来，Web 应用程序中 XML 文档和 XML 片段的使用逐渐减少，取而代之的是 JavaScript 对象表示法（JSON）格式。JSON 是一种轻量级的、基于文本的格式，用于描述分层数据结构。JSON 数据是有效的 JavaScript 代码，这意味着它得到了所有主流浏览器的原生支持，使其比 XML 更紧凑且更易于使用。JSON 最常用于响应 AJAX 查询，将数据从服务器发送到客户端，我们将在第 19 章中深入介绍这一点。

MVC 框架内置了一个 `JsonResult` 类，负责将 .NET 对象序列化为 JSON 格式。你可以使用 `Controller.Json` 便捷方法创建 `JsonResult` 对象，如清单 12-28 所示。

*清单 12-28. 使用 `JsonResult` 类创建 JSON 数据*

```csharp
[HttpPost]
public JsonResult JsonData()
{
    StoryLink[] stories = GetAllStories();
    return Json(stories);
}
```

此示例使用了之前看到的同一个 `StoryLink` 类，但我们无需操作数据，因为序列化由 `JsonResult` 类负责处理。清单 12-28 中操作方法生成的响应如下：

```json
[{"Title":"第一个示例故事",
  "Description":"这是第一个示例故事","Url":"/Story/1"},
 {"Title":"第二个示例故事",
  "Description":"这是第二个示例故事","Url":"/Story/2"},
 {"Title":"第三个示例故事",
  "Description":"这是第三个示例故事","Url":"/Story/3"}]
```

我们对 JSON 数据进行了格式化，使其更易读。如果你不熟悉 JSON，不必担心。我们将在第 19 章中回到这个主题，并提供一些详细的示例。此外，有关 JSON 的更多详细信息，请访问 [`www.json.org`](http://www.json.org)。

> **注意：** 出于安全原因，`JsonResult` 对象仅会为 HTTP POST 请求生成响应。这是为了防止数据通过跨站点请求暴露给第三方（我们将在第 21 章中解释这些内容）。我们喜欢用 `[HttpPost]` 注解生成 JSON 的操作方法，以提醒这一行为，尽管这不是必须的。我们将在第 19 章中解释如何禁用此行为。

### 返回文件和二进制数据

`FileResult` 是所有涉及向浏览器发送二进制数据的操作结果的抽象基类。MVC 框架提供了三个内置的具体子类供你使用：

- `FilePathResult` 直接从服务器文件系统发送文件。
- `FileContentResult` 发送内存中字节数组的内容。
- `FileStreamResult` 发送已打开的 `System.IO.Stream` 对象的内容。

你无需担心使用哪种类型，因为它们会由 `Controller.File` 辅助方法的不同重载自动为你创建。在接下来的章节中，你将看到这些重载的演示。

### 发送文件



### 发送文件

`Listing 12-29`演示了如何从磁盘发送文件。

*Listing 12-29\. 发送文件*

```
public FileResult AnnualReport() {
    string filename = @"c:\AnnualReport.pdf";
    string contentType = "application/pdf";
    string downloadName = "AnnualReport2011.pdf";
    return File(filename, contentType, downloadName);
}
```

此操作方法会使浏览器提示用户保存文件，如图`12-5`所示。不同的浏览器以各自的方式处理文件下载。该图显示了`Internet Explorer 8`呈现的提示。

![Image 139](img/index-415_1.png)

*图 12-5\. 浏览器打开或保存提示*

我们在清单中使用的`File`方法的重载有三个参数，如表`12-3`所述。

*表 12-3\. 传输文件时传递给`File`方法的参数*

| **参数** | **必需？** | **类型** | **描述** |
|---------|-----------|---------|---------|
| `filename` | 是 | `string` | 要发送的文件路径（在服务器的文件系统中）。 |
| `contentType` | 是 | `string` | 用作响应内容类型头的`MIME`类型。浏览器将使用此`MIME`类型信息来决定如何处理文件。例如，如果指定`application/vnd.ms-excel`，浏览器可能会提供在`Microsoft Excel`中打开文件。类似地，`application/pdf`响应应在用户选择的`PDF`查看器中打开。 |
| `fileDownloadName` | 否 | `string` | 随响应发送的内容处置头值。指定此参数时，浏览器应始终弹出下载文件的保存或打开提示。浏览器应将此值视为下载文件的文件名，无论文件是从哪个`URL`下载的。 |

如果省略`fileDownloadName`且浏览器知道如何显示`MIME`类型本身（例如，所有浏览器都知道如何显示`image/gif`文件），则浏览器将自行显示文件。

如果省略`fileDownloadName`且浏览器不知道如何显示`MIME`类型（例如，您可能指定了`application/vnd.ms-excel`），则浏览器将弹出保存或打开提示，根据当前`URL`猜测合适的文件名（在`Internet Explorer`的情况下，基于您指定的`MIME`类型）。然而，猜测的文件名几乎肯定对用户没有意义，因为它可能具有不相关的文件扩展名（如`.mvc`）或根本没有扩展名。因此，当您期望出现保存或打开提示时，请务必指定`fileDownloadName`。

> **注意** 如果指定的`fileDownloadName`与`contentType`参数不一致（例如，指定文件名`AnnualReport.pdf`同时指定`MIME`类型`application/vnd.ms-excel`），结果将不可预测。如果您不知道所发送文件对应的`MIME`类型，可以指定`application/octet-stream`。这表示“某个未指定的二进制文件”。它告诉浏览器自行决定如何处理文件，通常基于文件扩展名。

### 发送字节数组

如果内存中已有二进制数据，可以使用`File`方法的另一个重载将其传输到浏览器，如`Listing 12-30`所示。

*Listing 12-30\. 发送二进制数组*

```
public FileContentResult DownloadReport() {
    byte[] data = ... // 以某种方式生成或获取文件内容
    return File(data, "application/pdf", "AnnualReport.pdf");
}
```

我们在第`9`章末尾从数据库发送图像数据时使用了此技术。同样，您必须指定`contentType`，并可以选择指定`fileDownloadName`。浏览器将以与发送磁盘文件完全相同的方式处理这些内容。

### 发送流的内容

如果您正在处理通过打开的`System.IO.Stream`可用的数据，可以简单地将流传递给`File`方法的一个版本。流的内容将被读取并发送到浏览器。这在`Listing 12-31`中进行了演示。

*Listing 12-31\. 发送流的内容*



