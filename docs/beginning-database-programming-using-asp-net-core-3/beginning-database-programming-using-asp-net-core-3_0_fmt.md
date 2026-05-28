![](img/978-1-4842-5509-4_CoverFigure.jpg)

ISBN 978-1-4842-5508-7 e-ISBN 978-1-4842-5509-4 [`doi.org/10.1007/978-1-4842-5509-4`](https://doi.org/10.1007/978-1-4842-5509-4) © Bipin Joshi 2019 本作品受版权保护。出版商保留所有权利，无论是涉及材料的全部或部分，特别是翻译、重印、重用插图、朗诵、广播、以缩微胶片或任何其他物理方式复制，以及传输或信息存储与检索、电子改编、计算机软件，或采用目前已知或未来开发的类似或不同方法。本书中可能出现商标名称、标识和图像。我们并非在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标权。本出版物中使用的商品名称、商标、服务标志及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的看法。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。本书通过 Springer Science+Business Media New York 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

*谨以此书献给神圣的湿婆神、帕尔瓦蒂女神和古鲁德夫·达塔特雷亚。*

*——比平·乔希*

## 引言

欢迎阅读《使用 ASP.NET Core 3 进行数据库编程入门》！现代 Web 应用程序开发由快速发展的开源框架主导。有时，即使是经验丰富的开发人员，也难以跟上他们感兴趣的技术和框架的最新动态，这变得充满挑战且令人不知所措。不言而喻，旨在掌握此类技术和框架基础的初学者，常常在寻找能够快速高效地介绍这些主题的资源。

本书介绍微软最新的 Web 开发框架——`ASP.NET Core 3.0`。在使用 `ASP.NET Core` 开发实际 Web 应用程序时，您有许多选择：`MVC`、`Razor Pages`、`Web API`、`Blazor`、`jQuery`、`Angular`、`Entity Framework (EF) Core`、`SQL Server` 数据提供程序、`Azure SQL 数据库`、`Cosmos DB`、`MongoDB` 等。本书旨在解决初学者在决定转向 `ASP.NET Core` 技术系列时面临的困难。它讨论了初学者最常需要的主题。为此，本书将教您：

*   处理数据输入表单和表单验证
*   执行 `CRUD`（创建、读取、更新和删除）数据库操作
*   在 `ASP.NET Core` 应用程序中使用 `jQuery Ajax` 和 `Angular`
*   实现用户身份验证和授权
*   在 `NoSQL` 数据库（如 `Cosmos DB` 和 `MongoDB`）中存储数据
*   将 `ASP.NET Core` Web 应用程序部署到 Internet 信息服务 (`IIS`) 和 `Azure` 应用服务

本书的特别之处在于其介绍这些技术特性的方法。本书并非孤立地呈现这些特性和可用选项，而是通过构建一个专注于 `CRUD` 的小型示例应用程序——`Employee Manager`——以集成的方式使用它们。

在整本书中，您将构建多个版本的 `Employee Manager`，每个版本使用一组特定的技术、特性和选项。例如，在某一章中，您将使用 `ASP.NET Core MVC` 构建 `Employee Manager`。在另一章中，您将使用 `ASP.NET Core Razor Pages` 构建相同的应用程序。在另一章中，您将使用 `Blazor` 构建 `Employee Manager`，以此类推。我希望这种方法能帮助您快速高效地了解 `ASP.NET Core` 的各个方面。

### 本书面向的读者

本书面向希望了解使用 `ASP.NET Core` 及相关技术进行 Web 开发的初级软件开发人员。本书的目标并非深入探讨该主题；而是试图让您快速熟悉在使用 `ASP.NET Core` 构建现代 Web 应用程序时可以使用的各种技术、特性和选项。我对您做出以下假设：

*   您熟悉 `C#` 编程语言。
*   您对 `ASP.NET` 以及 Web 应用程序的工作原理有基本了解。
*   您熟悉 `Visual Studio IDE`。尽管本书会在需要时解释 `Visual Studio` 的某些功能，但您应了解基础知识，例如创建/打开项目文件、编译和调试源代码以及从 `Visual Studio` 内部运行应用程序。
*   您知道如何使用 `Microsoft SQL Server` 表和存储过程。

此外，在某些章节中，熟悉 `JavaScript` 将是一个加分项。

### 所需软件

为了完成本书中讨论的示例，您需要以下软件：

*   `Visual Studio 2019 for Windows`（确保应用最新更新）
*   `.NET Core 3.0` 和 `ASP.NET Core 3.0`
*   `SQL Server 2012` 或更高版本，并包含 `Northwind` 数据库
*   在使用这些技术的示例中，需要访问 `Azure` 门户、`Azure SQL 数据库` 和 `Azure Cosmos DB`
*   在将 `MongoDB` 用作数据存储的示例中，需要 `MongoDB` 数据库服务器
*   在使用 `jQuery 3.x` 和 `Angular 8` 的章节中，需要这些库
*   任何现代 Web 浏览器

我使用 `Visual Studio 2019 Enterprise` 版创建了所有示例项目。但是，您可以使用 `Visual Studio 2019 for Windows` 的任何版本，例如 `Community` 或 `Professional` 版。`IIS Express` 已被用作开发 Web 服务器。本书中的大多数示例都使用 `Northwind` 示例数据库，我强烈建议您在 `SQL Server` 中安装它。我在插图和屏幕截图中使用了 `Firefox` 浏览器，但您可以使用任何其他现代浏览器。

### 本书结构

如前所述，本书通过构建 `Employee Manager` 示例应用程序，向您介绍 `ASP.NET Core` 技术家族。全书共十章，其中前两章为介绍性章节。第 3 章至第 9 章将指导您构建不同版本的 `Employee Manager`，每个版本都使用特定的技术集、功能和选项。第 10 章涵盖部署。这十章简要概述如下：

*   **第 1 章：** 本章快速介绍 `ASP.NET Core` 的主要特性和主要开发选项。您还将使用 `ASP.NET Core MVC`、`Razor Pages` 和 `Web API` 构建一个“Hello World”示例。
*   **第 2 章：** 本章解释 `Employee Manager` 应用程序。它快速浏览了 `Northwind` 数据库的 `Employees` 表，并讨论了用于 `CRUD` 操作的列。本章从功能角度讨论了应用程序的各个页面，例如员工列表页面、插入新员工页面、用户注册页面和登录页面。然后，它总结了可用于构建此应用程序的各种技术特性和选项。本章还指导您将源代码托管到 `GitHub` 仓库中。
*   **第 3 章：** 本章教您使用 `ASP.NET Core MVC` 开发 `Employee Manager`。它阐述了各种功能，例如使用 `Tag Helpers` 构建用户界面 (`UI`)、创建 `Entity Framework Core` 模型以及使用数据注解进行模型验证。您还将学习使用 `ASP.NET Core Identity` 进行用户身份验证和授权。
*   **第 4 章：** 在本章中，您将使用 `ASP.NET Core Razor Pages` 开发 `Employee Manager`。本章还教授如何使用逆向工程技术创建 `EF Core` 模型。此示例还说明了 `Razor Pages` 和 `ASP.NET Core Identity` 中的异步操作（`async/await`）。
*   **第 5 章：** 在本章中，您将使用 `ASP.NET Core Web API` 开发 `Employee Manager`。该应用程序由两部分组成——`Web API` 和客户端。`Web API` 使用仓库、原始 `SQL` 查询和存储过程执行 `CRUD` 操作。客户端应用程序使用 `ASP.NET Core MVC` 开发，并使用 `HTML Helpers` 构建用户界面。客户端应用程序使用 `HttpClient` 调用 `Web API`。客户端还演示了如何在 `MVC` 控制器中编写异步操作（`async/await`）。

# 第6章：使用jQuery和Web API开发Employee Manager

本章教您使用`jQuery`和`Web API`开发`Employee Manager`。数据输入表单使用`HTML5`标记设计。数据验证使用`jQuery`验证插件执行。客户端和服务器之间的通信通过`jQuery Ajax`实现。CRUD操作封装在异步`Web API`中，并使用`Entity Framework Core`的异步方法。用户身份验证使用`JSON` Web令牌 (`JWT`)实现。

# 第7章：使用Angular和Web API开发Employee Manager

在本章中，您将使用`Angular`和`Web API`开发`Employee Manager`。数据输入表单使用`Angular`响应式表单设计。表单验证使用`Angular`的内置验证技术执行。`Angular`调用`Web API`执行CRUD操作。客户端和服务器之间的通信通过`Angular`的`HttpClient`实现。用户身份验证使用`JWT`身份验证方案实现。

# 第8章：使用Blazor开发Employee Manager

本章教您使用`Blazor`开发`Employee Manager`。该应用程序使用`Blazor`的服务器端托管模型。您将学习开发`Razor`组件。包含验证的完整数据输入表单使用`Blazor`的输入组件开发。CRUD操作封装在注入到`Razor`组件的仓库中。用户身份验证和授权使用`ASP.NET Core Identity`和基于策略的授权实现。

# 第9章：使用多种数据存储开发Employee Manager

在本章中，您将使用三种不同的数据存储开发`Employee Manager`：`Azure SQL Database`、`Azure Cosmos DB`和`MongoDB`。首先，您将学习使用`Microsoft.Data.SqlClient`数据提供程序对`Azure SQL Database`执行CRUD操作。然后，您将学习两种访问`Azure Cosmos DB`中数据的方法，即`Cosmos DB`客户端库和用于`Cosmos DB`的`EF Core`提供程序。最后，您还将学习使用适用于`.NET Core`的`MongoDB`驱动程序从`MongoDB`访问数据。

# 第10章：部署Employee Manager

本章介绍如何部署您在前几章中开发的`Employee Manager`。作为示例，它说明了如何将`ASP.NET Core MVC`版本的`Employee Manager`部署到`Internet Information Services (IIS)`，然后部署到`Azure App Service`。

## 下载源代码

本书的完整源代码可在本书的配套网站上下载。访问 [`www.apress.com`](http://www.apress.com)，进入本书的信息页面。然后点击“下载源代码”选项，即可转到`GitHub`上本书的源代码。

## 联系作者

您可以通过我的网站 [`www.binaryintellect.net`](http://www.binaryintellect.net) 联系我。您也可以在`Facebook`、`Twitter`和`LinkedIn`上关注我（请访问我的网站获取链接）。

# 关于作者和技术审校者

## 关于作者

## 关于技术审校者