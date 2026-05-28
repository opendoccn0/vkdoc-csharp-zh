# 第 12 章 ■ 控制器与操作

## 单元测试：文件结果

基类 `FileResult` 定义了两个所有三种文件结果类型共有的属性：`ContentType` 属性返回数据的 MIME 类型，`FileDownloadName` 属性返回将提示用户保存时使用的文件名。如需更具体的信息，你必须使用 `FileResult` 的具体子类之一。

当使用 `FilePathResult` 时，你可以通过 `FileName` 属性获取已指定的文件名。以下测试针对的是清单 12-29 中展示的操作方法：

```
[TestMethod]
public void FileResultTest() {
    // 安排 - 创建控制器
    ExampleController target = new ExampleController();
    // 操作 - 调用操作方法
    FileResult result = target.AnnualReport();
    // 断言 - 检查结果
    Assert.AreEqual(@"c:\AnnualReport.pdf", ((FilePathResult)result).FileName);
    Assert.AreEqual("application/pdf", result.ContentType);
    Assert.AreEqual("AnnualReport2011.pdf", result.FileDownloadName);
}
```

其他具体实现具有等效的属性。处理内存中的数据时，你可以通过 `FileContentResult.FileContents` 属性获取字节数组。`FileStreamResult` 类定义了一个名为 `FileStream` 的属性，该属性返回传递给结果构造函数的 `System.IO.Stream`。

## 返回错误和 HTTP 状态码

我们将要介绍的最后一种内置 `ActionResult` 类可用于向客户端发送特定的错误消息和 HTTP 结果代码。大多数应用程序不需要这些功能，因为 MVC 框架会自动生成这类结果。但是，如果你需要更直接地控制发送给客户端的响应，它们会很有用。

## 发送特定的 HTTP 结果代码

你可以使用 `HttpStatusCodeResult` 类向浏览器发送特定的 HTTP 状态码。没有针对此类的控制器辅助方法，因此你必须直接实例化该类，如清单 12-32 所示。

清单 12-32. 发送特定的状态码

```
public HttpStatusCodeResult StatusCode() {
    return new HttpStatusCodeResult(404, "URL cannot be serviced");
}
```

`HttpStatusCodeResult` 的构造函数参数是数字状态码和一个可选的描述性消息。在清单中，我们返回了代码 404，表示请求的资源不存在。

## 发送 404 结果

我们可以使用更方便的 `HttpNotFoundResult` 类实现与清单 12-32 相同的效果，该类派生自 `HttpStatusCodeResult`，并且可以使用控制器的 `HttpNotFound` 便捷方法创建，如清单 12-33 所示。

清单 12-33. 生成 404 结果

```
public HttpStatusCodeResult StatusCode() {
    return HttpNotFound();
}
```

## 发送 401 结果

另一个针对特定 HTTP 状态码的包装类是 `HttpUnauthorizedResult`，它返回 401 代码，用于指示请求未经授权。清单 12-34 提供了一个演示。

清单 12-34. 生成 401 结果

```
public HttpStatusCodeResult StatusCode() {
    return new HttpUnauthorizedResult();
}
```

`Controller` 类中没有用于创建 `HttpUnauthorizedResult` 实例的辅助方法，因此你必须直接创建。返回此类实例的效果通常是将用户重定向到身份验证页面，正如你在第 9 章中看到的那样。

## 单元测试：HTTP 状态码

`HttpStatusCodeResult` 类遵循你在其他结果类型中看到的模式，并通过一组属性使其状态可用。在这种情况下，`StatusCode` 属性返回数字 HTTP 状态码，`StatusDescription` 属性返回相关的描述性字符串。以下测试方法针对的是清单 12-33 中的操作方法：

```
[TestMethod]
public void StatusCodeResultTest() {
    // 安排 - 创建控制器
    ExampleController target = new ExampleController();
    // 操作 - 调用操作方法
    HttpStatusCodeResult result = target.StatusCode();
    // 断言 - 检查结果
    Assert.AreEqual(404, result.StatusCode);
}
```

## 创建自定义操作结果

内置的操作结果类对于大多数情况和应用程序来说已经足够，但你可以为需要特殊功能的场合创建自己的自定义操作结果。在本节中，我们将演示一个自定义操作结果，它从一组对象生成 RSS 文档。RSS 是一种常用于向感兴趣的订阅者发布频繁更新的项目集合（如头条新闻）的格式。清单 12-35 展示了我们的 `RssActionResult` 类。

清单 12-35. 创建自定义操作结果

# 自定义操作结果

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Xml.Linq;

namespace ControllersAndActions.Infrastructure {
    public abstract class RssActionResult : ActionResult {
    }

    public class RssActionResult<T> : RssActionResult {
        public RssActionResult(string title, IEnumerable<T> data,
            Func<T, XElement> formatter) {
            Title = title;
            DataItems = data;
            Formatter = formatter;
        }

        public IEnumerable<T> DataItems { get; set; }
        public Func<T, XElement> Formatter { get; set; }
        public string Title { get; set; }

        public override void ExecuteResult(ControllerContext context) {
            HttpResponseBase response = context.HttpContext.Response;
            // 设置响应的内容类型
            response.ContentType = "application/rss+xml";
            // 获取 RSS 内容
            string rss = GenerateXML(response.ContentEncoding.WebName);
            // 将内容写入客户端
            response.Write(rss);
        }

        private string GenerateXML(string encoding) {
            XDocument rss = new XDocument(new XDeclaration("1.0", encoding, "yes"),
                new XElement("rss", new XAttribute("version", "2.0"),
                    new XElement("channel", new XElement("title", Title),
                        DataItems.Select(e => Formatter(e)))));
            return rss.ToString();
        }
    }
}
```

实际上，我们定义了两个类。第一个是名为 `RssActionResult` 的抽象类，它继承自 `ActionResult`。第二个是名为 `RssActionResult<T>` 的强类型类，它派生自 `RssActionResult`。我们定义了两个类，以便可以创建返回抽象 `RssActionResult` 类但创建强类型子类实例的操作方法。

我们的自定义操作结果 `RssActionResult<T>` 的构造函数接受三个参数：我们将生成的 RSS 文档的标题、文档将包含的数据项集合，以及一个委托，该委托用于将每个数据项转换为 XML 片段以包含在 RSS 输出中。

> `提示` 请注意，我们将标题、数据项和委托公开为公共属性。这是为了便于单元测试，这样我们无需调用 `ExecuteResult` 方法即可确定结果的状态。

要继承自抽象 `ActionResult` 类，你必须提供 `ExecuteResult` 方法的实现。我们的示例使用 LINQ 和 `XDocument` API 生成 RSS 文档。该文档被写入 `Response` 对象，该对象可通过 `ControllerContext` 参数访问。清单 12-36 展示了一个使用我们自定义操作结果的操作方法。

`清单 12-36. 使用自定义操作结果`

```csharp
public RssActionResult RSS() {
    StoryLink[] stories = GetAllStories();
    return new RssActionResult<StoryLink>("My Stories", stories, e => {
        return new XElement("item",
            new XAttribute("title", e.Title),
            new XAttribute("description", e.Description),
            new XAttribute("link", e.Url));
    });
}
```

## 使用自定义操作结果

要使用我们的自定义操作结果，只需创建一个强类型类的新实例并传入所需参数。在此示例中，我们使用了之前示例中的 `StoryLink` 类，并且我们定义的委托（使用 `Func`）为数据集中的每个故事生成所需的 XML。

如果启动应用程序并导航到此操作方法，将生成一个浏览器可识别的 RSS 文档，如图 12-6 所示。

`图 12-6 自定义操作结果的输出`