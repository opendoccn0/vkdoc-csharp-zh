# 一、做好准备

Web API 2 是微软 Web 服务工具包的最新发展，它允许您创建基于 ASP.NET 平台的 RESTful 应用。它提供了一种基于标准的方法和一种高生产率的开发模型，使得向包括移动设备在内的广泛的客户提供服务变得容易。

在本书中，我将带您从创建第一个 Web API web 服务到最先进的技术和特性。不需要预先了解 HTTP web 服务或 Web API。我从基础开始，解释你需要知道的一切。简而言之，这本书将让你对如何创建、定制和部署复杂、灵活和健壮的 HTTP web 服务有专业的见解和理解。

Web 服务不是孤立存在的，所以我还将向您展示如何编写基于浏览器的单页面应用来使用它们。我将展示这些客户机如何影响 Web API web 服务的响应方式，以及如何使 Web 服务适应不同的客户机类型。

## 你需要知道什么？

您应该熟悉使用 ASP.NET MVC 框架来创建 web 应用。这意味着你能够使用 Visual Studio 来编写 C# 类，并且知道如何使用 Razor 和 HTML 来创建视图。标题中的专家一词指的是我在本书中涉及的深度，你不需要任何 Web API 或 HTTP web 服务的知识；然而，如果你不知道如何使用 ASP.NET MVC，那么你将很难理解其中的许多例子。如果你想温习一下你的 MVC 知识，那么读一下我的 Pro ASP.NET MVC 5 和 Pro ASP.NET MVC 平台的书，这两本书都是由 Apress 出版的。

## 专家是什么意思？

这本书是为那些想了解使用 ASP.NET web API 开发 Web 服务的方方面面的程序员而写的。或者，换句话说，你想成为 Web API 的专家。我在本书中深入挖掘了 Web API 如何在幕后工作的细节，并向您全面展示了如何使用 Web API 来创建复杂且安全的 RESTful web 服务。在开始之前，您不必了解任何关于 Web API 或 HTTP web 服务的知识。我在您现有的 MVC 框架知识的基础上，为您提供了您需要的所有信息。

## 这本书的结构是什么？

这本书分为三部分，每一部分都涵盖了一系列相关的主题。

### 第 1 部分:做好准备

本书的第 1 部分提供了您需要为本书的其余部分做准备的信息。它包括这一章和一个初级的技巧，你将需要遵循本章中的例子。我还将向您展示如何构建您的第一个 web 服务和单页面客户端，并带您完成构建一个更真实的应用(称为 SportsStore)的过程。

### 第 2 部分:结果和参数

本书的第 2 部分集中在 Web API 的一个方面，在您的第一个实际项目中，您将花费大部分时间在这个方面:从客户端发送的数据和您生成的响应。我解释了如何使用 Web API 创建不同种类的 HTTP 响应，如何掌握 Web API 用来处理请求数据的数据绑定过程，以及如何确保从客户端接收的数据是有效的。

### 第 3 部分:分派请求

本书的第 3 部分解释了 Web API 是如何从 HTTP 请求到达客户端的那一刻起一直到响应生成为止分派 HTTP 请求的。我描述了一个请求所经历的所有步骤，并向您展示了如何配置和定制 Web API 所依赖的每个类和接口，以便更好地控制 Web 服务的运行方式。我将向您展示 Web API 如何使用 URL 路由系统来支持 RESTful web 服务，如何选择控制器和动作方法，以及如何处理错误和横切关注点。这些技术中有许多类似于您从 MVC 框架开发中了解到的技术，但是 Web API 使用它自己的名称空间和类，并且有一种与您习惯使用的方法不同的方法。

## 有很多例子吗？

有很多例子。学习 Web API 的最好方法是通过例子，我已经尽可能多地将它们打包到本书中。为了使本书中的例子数量最大化，我采用了一个简单的约定来避免一遍又一遍地列出文件的内容。我第一次在一个章节中使用一个文件时，我会列出完整的内容，就像我在清单 1-1 中做的那样。

清单 1-1。完整的示例文档

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Http;

namespace SportsStore {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
            config.Formatters.Remove(config.Formatters.XmlFormatter);
        }
    }
}
```

这个列表摘自第六章。不要担心它做什么；请注意，我第一次在每章中使用一个文件时，会有完整的清单，类似于这里显示的清单 1-1。对于第二个和随后的例子，我在部分清单中只展示了发生变化的元素。您可以看到清单的一部分，因为它以省略号(`...`)开始和结束，如清单 1-2 所示。

清单 1-2。部分列表

```
...
public Product GetProduct(int id) {
    Product result = Repository.Products.Where(p => p.Id == id).FirstOrDefault();
    if (result == null) {
        throw new HttpResponseException(HttpStatusCode.BadRequest);
    } else {
        return result;
    }
}
...
```

这是第六章的后续列表。您可以看到只显示了`GetProduct`方法，并且我突出显示了一些语句。这就是我如何将您的注意力吸引到示例中显示我所描述的特性或技术的部分。在这样的部分清单中，只有那些显示的部分与本章前面的完整清单有所不同。

这种约定让我可以提供更多的例子，但是这确实意味着很难找到一种特定的技术。为此，我在第 2 部分和第 3 部分中描述 Web API 特性的所有章节都以一个汇总表开始，该表描述了本章中包含的技术以及演示如何使用它们的清单。

## 从哪里可以获得示例代码？

你可以从[`www.apress.com`](http://www.apress.com/)下载本书所有章节的所有例子。该下载是免费的，包括重新创建示例所需的所有支持资源，而不必键入它们。您不必下载代码，但这是试验示例并将其剪切和粘贴到您自己的项目中的最简单的方法。

如果您确实想从头开始重新创建示例，那么您会发现每一章都包含了我创建和修改的所有文件的详细列表。我从不建议您参考外部文件，也不建议您将示例的其余部分作为练习；你需要重新创造每个例子的每个细节都包含在这本书里。

## 你如何建立一个开发环境？

这本书需要的最重要的软件是 Visual Studio 2013，它包含了入门所需的一切，包括一个用于运行和调试 Web API 应用的内置应用服务器，一个用于开发数据库驱动应用的 SQL Server 免管理版本，当然还有一个代码编辑器编译器和调试器。

### 获取 Visual Studio

Visual Studio 有几个版本，但我将使用微软免费提供的一个版本，名为 Visual Studio Express 2013 for Web。微软为付费版的 Visual Studio 增加了一些不错的功能，但你在本书中并不需要它们，你在本书中看到的所有图形都是用速成版拍摄的，你可以从[`www.visualstudio.com`](http://www.visualstudio.com/)下载。

Visual Studio 2013 Express 有多个版本，每个版本用于不同类型的开发。确保您获得的是支持 ASP.NET 应用的 Web 版本。

**Note**

本书中的所有示例都将与 Visual Studio Express 2013 for Web 一起工作，除了第 26 章中的那些，在那里我使用 Visual Studio Express 2013 for Windows Desktop，它允许我创建一个控制台应用。

我遵循一种特定的方法来创建 ASP.NET 项目:我不使用微软提供的预定义模板，而是喜欢明确地添加我需要的所有包。这意味着需要进行更多的设置工作，但好处是您最终会更好地理解应用是如何组合在一起的。我在第 2 章中提供了一本入门书，给出了一个你可以期待的例子。

**Tip**

Visual Studio 包含用于下载和安装软件包的 NuGet。我在这本书里一直使用 NuGet，并且总是指定每个 NuGet 包的版本，这样你就一定能得到我演示的结果。如果你有疑问，可以从 [`www.apress.com`](http://www.apress.com/) 下载这本书的源代码，里面包含了每章的完整项目。

## 准备 Visual Studio

Visual Studio Express 包含了创建、测试和部署 Web API 应用所需的所有功能，但是其中一些功能是隐藏的，直到您需要它们时才会显示出来。若要启用所有功能，请从 Visual Studio `Tools` ➤ `Settings` 菜单中选择专家设置。

> **Tip**
>
> 微软已经决定 Visual Studio 中的顶级菜单应该全部是大写的，这意味着我刚才提到的菜单实际上是 `Tools`。我认为这很像大喊大叫，我会在整本书中将菜单名大写，就像 `Tools` 一样。

### 获得谷歌浏览器

在这本书里，我用的是谷歌 Chrome 浏览器。这在一定程度上是因为它有一些优秀的 F12 开发工具(之所以这么说，是因为它们可以通过按 `F12` 键来访问)，但也因为使用 Chrome 允许我使用 Postman，这是一个出色的 HTTP 客户端，可以通过手动创建 HTTP 请求来轻松测试 web 服务。

你可以从 [`https://www.google.com/chrome/browser`](https://www.google.com/chrome/browser) 下载 Chrome，一旦安装完毕，从 [`www.getpostman.com`](http://www.getpostman.com/) 获得邮差客户端。两者都是免费的，但是如果你觉得有用的话，我鼓励你捐赠给 Postman 开发者。

您还需要 Postman Interceptor 扩展，它增加了功能，可以通过 Google Chrome 扩展商店零成本安装获得。单击 Chrome 设置按钮(屏幕右侧有三条水平线的按钮)，然后选择 `Tools` ➤ `Extensions`。搜索邮差拦截器，并按照安装说明。

#### 为调试选择 Chrome

您可以从浏览器下拉列表中选择 Chrome 作为您调试项目时 Visual Studio 将启动的浏览器，如图 [1-1](#Fig1) 所示。

![A978-1-4842-0085-8_1_Fig1_HTML.jpg](img/A978-1-4842-0085-8_1_Fig1_HTML.jpg)

图 1-1。

Selecting Google Chrome in Visual Studio

## 摘要

在这一章中，我概述了这本书的内容和结构，并概述了 Web API web 开发所需的软件。正如我前面说过的，学习 Web API 的最好方法是通过例子，在第 2 章中，我将直接向您展示如何创建您的第一个 Web 服务和客户端应用。