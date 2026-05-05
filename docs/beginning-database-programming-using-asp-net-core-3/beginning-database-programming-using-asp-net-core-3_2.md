# 2. 示例应用程序

在本章中，你将了解员工管理器应用程序，特别是其功能和用户界面。如今，许多项目都使用 GitHub 仓库进行协作和版本控制。因此，学习如何将源代码托管在私有 GitHub 仓库中是值得的。本章的学习目标包括以下内容：

*   熟悉员工管理器应用程序的用户界面。

*   理解员工管理器应用程序的工作原理。

*   了解 Employees 表的数据库结构（列名、数据类型、示例数据等细节）。

*   探索用于构建示例应用程序的各种技术选项。

*   创建一个私有 GitHub 仓库，并在 Visual Studio IDE 中与之协作。

## 员工管理器的功能

在构建和使用员工管理器应用程序时，了解其运行背景和运作方式至关重要。这些讨论将帮助你在使用各种技术特性和选项构建应用程序时，构想其功能。

使用 ASP.NET Core 等框架进行现代 Web 应用程序开发涉及许多技术选项。出于学习目的，我们将重点关注以下常用功能：

*   **HTML 表单处理：** 现代 Web 应用程序远不止显示信息页面。它们接收来自最终用户的输入，并执行数据验证和业务处理。因此，HTML 表单处理是此类应用程序中的常见需求。

*   **CRUD 操作：** 现代 Web 应用程序使用 SQL Server 等数据存储来持久化应用程序数据。对数据库执行 CRUD 操作是此类应用程序中的常见任务。你通过 HTML 表单接收用户输入，然后根据应用程序需求执行相应的 CRUD 操作。你将使用 SQL Server 以及一些 NoSQL 数据库作为应用程序的数据存储。

*   **用户身份验证：** 使用某种用户身份验证方案来保护 Web 应用程序是另一个常见功能。用户身份验证和授权有助于限制对 Web 应用程序的访问，并允许你控制用户对系统的操作权限。为此，基于用户名和密码的身份验证是一种广泛使用的方法。

*   **JavaScript 库和框架：** 现代 Web 应用程序大量使用客户端脚本。如今有许多 JavaScript 库和框架可供使用，你可以将它们与 ASP.NET Core 集成以完成任务。我们将使用 jQuery 和 Angular 来理解如何通过 Ajax 技术执行 CRUD 操作。

*   **部署：** 构建 ASP.NET Core Web 应用程序后，你需要将其部署到服务器上。ASP.NET Core 的两个常见部署目标是 IIS 和 Azure App Service。

开发像员工管理器这样简单但功能完整的应用程序，将让你接触到许多不同的技术和技术选项。

员工管理器是一个使用 ASP.NET Core 构建的 Web 应用程序。其主要功能和技术方面总结如下：

*   可以在 Northwind 数据库的 Employees 表上实现 CRUD（创建、读取、更新和删除）操作。这些 CRUD 操作是员工管理器的核心主题。其他功能都围绕此 CRUD 功能构建。

*   提供添加新员工、修改现有员工和删除现有员工的选项。

*   数据输入页面包含数据验证和基本的错误处理逻辑。

*   包含用户身份验证。提供了用户注册、登录和注销等功能，以确保只有经过身份验证的用户才能使用该应用程序。

*   可以使用服务器端和客户端技术来构建同一个应用程序。这将使你能够根据特定的技术特性和选项来学习 CRUD 操作。

*   虽然应用程序使用了基本的 CSS 样式，但 CSS 框架、动画和图形等用户界面技术被弱化处理。

*   涵盖基本的异常处理和错误检查。请注意，它并未涵盖所有可能的意外行为。这样，你可以保持代码库简单且易于理解。

现在你已经了解了员工管理器的功能，让我们来看看包含应用程序数据的 Employees 表。



## 理解 Employees 表

在第 1 章中，你在 SQL Server 中安装了 Northwind 数据库，并浏览了表列表。在本节中，我们将更详细地探讨 Employees 表——应用程序中使用的主要表。

你可以使用 SQL Server Management Studio 或 Visual Studio 来处理 Northwind 数据库。在下面的场景中，我将使用 Visual Studio 来查看 Employees 表的数据和架构。那么，让我们开始吧。

打开 Visual Studio，点击“工具”➤“连接到数据库”菜单选项。如果你是第一次连接到任何数据库，Visual Studio 会要求你选择数据源（图 2-1）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig1_HTML.jpg](img/481875_1_En_2_Fig1_HTML.jpg)

图 2-1

选择数据源

从列表中选择 Microsoft SQL Server，保持其他设置不变，然后点击“继续”按钮。现在需要指定数据库连接详细信息，例如数据库服务器名称或 IP、数据库名称和安全模式。如图 2-2 所示。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig2_HTML.jpg](img/481875_1_En_2_Fig2_HTML.jpg)

图 2-2

指定数据库连接详细信息

根据你的安装情况指定服务器名称。我指定了“.”，表示 SQL Server 已安装在本地同一台机器上，并且使用的是 SQL Server 的默认实例。安全模式设置为“Windows 身份验证”。你可以从“选择”下拉菜单中选择 Northwind 数据库，或在组合框中输入数据库名称。你可以通过点击底部的“测试连接”按钮快速确认连接详细信息是否准确。如果所有详细信息都正确，你将被告知测试连接成功（图 2-3）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig3_HTML.jpg](img/481875_1_En_2_Fig3_HTML.jpg)

图 2-3

连接详细信息正确

最后，点击“确定”按钮打开“服务器资源管理器”窗口，其中已添加了与 Northwind 数据库的连接（图 2-4）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig4_HTML.jpg](img/481875_1_En_2_Fig4_HTML.jpg)

图 2-4

已为 Northwind 数据库添加数据连接

现在你可以查看 Northwind 数据库的各种表。展开“表”文件夹以显示表列表，然后从列表中找到 Employees 表。右键单击 Employees 表，然后从快捷菜单中选择“显示表数据”（图 2-5）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig5_HTML.jpg](img/481875_1_En_2_Fig5_HTML.jpg)

图 2-5

查看表数据

这将在编辑器模式下打开 Employees 表，你可以在其中查看和修改员工详细信息。图 2-6 显示了在编辑器中打开的 Employees 表。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig6_HTML.jpg](img/481875_1_En_2_Fig6_HTML.jpg)

图 2-6

在编辑器中打开的 Employees 表

现在你已经了解了 Employees 表的示例数据，让我们来看看架构，以了解更多关于列及其数据类型的信息。

再次右键单击 Employees 表，但这次从快捷菜单中选择“打开表定义”。这将在编辑器模式下打开表定义，如图 2-7 所示。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig7_HTML.jpg](img/481875_1_En_2_Fig7_HTML.jpg)

图 2-7

在编辑器中打开的 Employees 表定义

表定义编辑器允许你查看表架构，如果需要，你还可以修改表结构。尽管 Employees 表包含许多列，但作为 Employee Manager 的一部分，你不会使用所有列。你将使用其中的八个列，即 EmployeeID、FirstName、LastName、Title、BirthDate、HireDate、Country 和 Notes。这些列、它们的数据类型及其用途讨论如下：

*   **EmployeeID：** 它是一个标识列，并充当表的主键。例如，第一条员工记录的 EmployeeID 为 1。

*   **FirstName：** 表示员工的名字。其数据类型为 nvarchar，长度最多为 10 个字符。例如，第一条员工记录的 FirstName 为 Nancy。

*   **LastName：** 表示员工的姓氏。其数据类型为 nvarchar，长度最多为 20 个字符。例如，第一条员工记录的 LastName 值为 Davolio。

*   **Title：** 表示员工的职位。其数据类型为 nvarchar，长度最多为 30 个字符。例如，第一条员工记录的 Title 为 Sales Representative。

*   **BirthDate：** 表示员工的出生日期。其数据类型为 datetime，尽管 Employee Manager 应用程序不使用时间部分。例如，第一条员工记录的 BirthDate 为 12/8/1948 12:00:00 AM。

*   **HireDate：** 表示员工被组织雇佣的日期。其数据类型为 datetime，尽管 Employee Manager 应用程序不使用时间部分。例如，第一条员工记录的 HireDate 为 5/1/1992 12:00:00 AM。

*   **Country：** 表示员工所在的国家。其数据类型为 nvarchar，长度为 15 个字符。例如，第一条员工记录的 Country 设置为 USA。

*   **Notes：** 表示员工的附加信息，例如教育背景。其数据类型为 ntext，可以包含自由格式的文本，例如：教育背景包括 1970 年毕业于科罗拉多州立大学，获得心理学学士学位。她还完成了“冷电话的艺术”课程。Nancy 是国际演讲会的成员。

既然你已经了解了 Employees 表架构，让我们添加一个 Employee Manager 运行所需的辅助表。

### 添加 Countries 表

Employees 表包含一个 Country 列，用于存储员工所在的国家。因此，在数据输入页面上，你需要从最终用户那里接受国家信息。与其在文本框中接受用户输入，不如显示一个国家列表供选择，这样会更好。这需要另一个表，即 Countries，它包含国家列表。Northwind 的默认安装不包含这样的表，因此你需要添加一个。

要添加 Countries 表，右键单击“表”文件夹，然后从快捷菜单中选择“添加新表”。这将打开一个表设计器，允许你定义 Countries 表。图 2-8 显示了 Visual Studio 中的 Countries 表定义。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig8_HTML.jpg](img/481875_1_En_2_Fig8_HTML.jpg)

图 2-8

Countries 表结构

Countries 表只包含两列：CountryID 和 Name。CountryID 是一个整数标识列，而 Name 是一个 varchar 列，长度为 80 个字符。

确保在 Countries 表中添加几个国家，以便你可以在 Employee Manager 中使用它。



## 登录员工管理器

员工管理器应用程序要求用户先登录，然后才能对员工表执行增删改查操作。因此，当你启动应用程序时，会看到一个如图 2-9 所示的登录页面（为清晰起见，已移除页眉和页脚）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig9_HTML.jpg](img/481875_1_En_2_Fig9_HTML.jpg)

图 2-9

登录页面

登录页面包含用于输入用户名和密码的输入控件。还有一个“记住我”复选框，用于决定是否在关闭浏览器后仍记住用户的登录状态。页面底部有一个链接，可带你进入用户注册页面（将在下一节讨论）。

“登录”按钮会触发登录操作。如果在登录过程中出现任何错误，例如凭据无效或不完整，则会向用户显示一条错误消息（图 2-10）；否则，用户将被带到员工列表页面。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig10_HTML.jpg](img/481875_1_En_2_Fig10_HTML.jpg)

图 2-10

针对用户输入不完整显示的错误消息

## 创建新用户账户

你可以通过导航到注册页面来创建新用户账户。要进入用户注册页面，你需要点击登录页面底部的“创建新用户账户”链接。图 2-11 展示了注册页面的外观。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig11_HTML.jpg](img/481875_1_En_2_Fig11_HTML.jpg)

图 2-11

用户注册页面

用户注册页面包含一系列输入控件，用于接受用户输入的用户名、密码、确认密码、电子邮件、全名和出生日期。你可以输入这些详细信息，然后点击“创建”按钮来创建用户账户。成功创建账户后，你将自动被带到登录页面。如果在创建账户时出现任何错误，这些错误将显示在注册页面上，你可以根据需要更正它们（图 2-12）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig12_HTML.jpg](img/481875_1_En_2_Fig12_HTML.jpg)

图 2-12

显示无效或不完整用户详细信息的错误

注册页面底部还有一个“转到登录页面”链接，如果你希望跳过创建新账户并决定使用现有账户登录，可以点击此链接进入登录页面。

## 列出所有员工

成功登录后，用户会看到来自员工表的所有员工列表，如图 2-13 所示。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig13_HTML.jpg](img/481875_1_En_2_Fig13_HTML.jpg)

图 2-13

显示员工列表

员工列表显示员工的 EmployeeID、FirstName、LastName 和 Title。请注意，员工列表正上方有一个“插入”按钮。点击“插入”按钮会将用户带到另一个页面，可以在其中添加新员工。

列表中的每一行员工记录也都有“更新”和“删除”按钮。点击“更新”按钮会将你带到另一个页面，可以在其中修改该员工的详细信息。点击“删除”按钮会将你带到一个确认页面，其中会显示该员工的详细信息，并请求用户确认是否从数据库中删除该员工。

## 插入新员工

为了向员工表中添加新员工，你需要点击员工列表页面顶部的“插入”按钮。这将带你进入“插入新员工”页面，如图 2-14 所示。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig14_HTML.jpg](img/481875_1_En_2_Fig14_HTML.jpg)

图 2-14

添加新员工

“插入新员工”页面显示一个空白的数据录入页面，可以在此输入员工详细信息，例如 FirstName、LastName、Title、BirthDate、HireDate、Country 和 Notes。EmployeeID 是自动生成的值（标识列），因此不接受用户输入。

BirthDate 和 HireDate 的值可以从浏览器的内置日期选择器中选取。大多数现代浏览器允许你使用内置日期选择器选择日期/日期时间类型的输入。这简化了最终用户的日期输入。

“国家/地区”下拉列表显示可供选择的国家/地区列表。这些数据来自你本章前面添加到 Northwind 数据库的 Countries 表。

“备注”文本框是一个多行文本框（HTML `<textarea>` 元素），允许自由格式的文本输入，例如教育背景和技能等员工信息。指定备注是可选的。

“插入新员工”页面还会验证数据，以便只有可接受的值才能进入数据库。如果一个或多个表单控件包含无效数据，则会显示错误消息，如图 2-15 所示。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig16_HTML.jpg](img/481875_1_En_2_Fig16_HTML.jpg)

图 1-16

插入操作成功

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig15_HTML.jpg](img/481875_1_En_2_Fig15_HTML.jpg)

图 2-15

向用户显示验证错误

点击“保存”按钮后，新员工将被添加到数据库中，并显示一条成功消息，如图 2-16 所示。

在“插入新员工”页面上，你可以插入多条员工记录。在“插入新员工”页面底部，有一个“返回员工列表”链接。点击此链接将带你回到员工列表页面。

## 更新现有员工

为了更新现有员工的详细信息，你需要在员工列表页面中点击该员工行的“更新”按钮。这将带你进入“更新现有员工”页面，如图 2-17 所示。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig17_HTML.jpg](img/481875_1_En_2_Fig17_HTML.jpg)

图 2-17

编辑现有员工详细信息

“更新现有员工”页面显示数据库中某位员工的现有详细信息。这样，你只需编辑需要更改的部分。EmployeeID 作为表的主键，无法修改。完成后，点击“保存”按钮将更改持久化回数据库。

如果存在任何验证错误，它们会显示在包含错误值的控件旁边（图 2-18）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig18_HTML.jpg](img/481875_1_En_2_Fig18_HTML.jpg)

图 2-18

修改员工详细信息时的验证错误

如果没有验证错误且更新操作成功，则会向用户显示相应的消息（图 2-19）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig19_HTML.jpg](img/481875_1_En_2_Fig19_HTML.jpg)

图 2-19

更新操作成功

“更新现有员工”页面底部有一个链接：“返回员工列表”。点击此链接将带你回到员工列表页面。



## 删除现有员工

要删除现有员工，您需要在员工列表页面中点击该记录的“删除”按钮。此操作将带您进入一个确认页面，该页面会警告用户正在删除员工数据（图 2-20）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig20_HTML.jpg](img/481875_1_En_2_Fig20_HTML.jpg)

图 2-20

删除员工记录前寻求确认

“删除现有员工”页面会显示数据库中现有员工的详细信息以及一条警告消息。您可以查看员工详细信息，并通过点击“删除”按钮确认删除。一旦员工记录从数据库中删除，页面将自动跳转到员工列表页面，并显示一条成功消息（图 2-21）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig21_HTML.jpg](img/481875_1_En_2_Fig21_HTML.jpg)

图 2-21

员工删除成功

在确认页面上，如果您决定不删除员工记录，可以点击页面底部的“返回员工列表”链接。这将取消删除操作，并将您带回员工列表页面。

## 退出员工管理器

一旦您登录员工管理器，所有页面都会在页脚显示已登录用户的用户名和“退出”按钮。图 2-22 展示了页脚的外观。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig22_HTML.jpg](img/481875_1_En_2_Fig22_HTML.jpg)

图 2-22

显示用户名和“退出”按钮的页面页脚

点击“退出”按钮后，用户将退出系统，页面将跳转到登录页面。

## 用于开发员工管理器的技术选项

现在您已经了解了员工管理器的工作原理，是时候讨论该应用程序的技术方面了。本章前面提到，我们的重点将放在以下几个领域：HTML 表单处理、CRUD 操作、用户认证、集成 JavaScript 库/框架以及部署。ASP.NET Core 提供了多种处理这些问题的方案。在本节中，您将了解这些方案以及如何使用它们。

### 渲染 HTML 表单

ASP.NET Core 提供了三种主要的开发方案：MVC、Razor Pages 和 Web API。在这三种方案中，MVC 和 Razor Pages 允许您构建基于 Web 的用户界面。无论您使用 MVC 还是 Razor Pages，都可以通过以下任何一种方法来渲染 HTML 表单：

*   您可以使用标准的 HTML `<form>` 元素以及其他相关元素，例如 `<input>` 和 `<select>`。

*   您可以使用 HTML 帮助器来渲染包括表单和表单字段在内的 HTML 元素。这种方法允许您以编程方式生成表单，而不是直接使用标准 HTML 标签。例如，`TextBoxFor()` HTML 帮助器允许您为表单渲染一个输入文本框。

*   您可以使用标签帮助器来渲染包括表单和表单字段在内的 HTML 元素。标签帮助器是对标准 HTML 标签的增强，为现有元素添加了功能。例如，`Input` 标签帮助器可以使用 `asp-for` 属性绑定到模型的属性。

前面讨论的方法允许您渲染一个 HTML 表单。您还需要处理用户提交的表单输入。根据应用程序的类型（MVC 或 Razor Pages），表单提交分别由操作或页面处理程序处理。

### 执行 CRUD 操作

为了执行数据库 CRUD 操作，.NET Core 有两个主要选项：

*   Entity Framework Core (EF Core)

*   SQL Server 的数据提供程序

EF Core 是一个对象关系映射器 (O/RM)，它还提供了许多附加服务，例如更改跟踪。在使用 EF Core 时，您需要创建实体类（POCO）和所谓的 `DbContext`。实体类映射到数据库表。数据通过一个或多个 `DbSet` 对象公开。要执行 CRUD 操作，您可以使用 LINQ to Entities 以及 `DbSet` 和 `DbContext` 的方法。EF Core 依赖 EF Core 提供程序与底层数据库进行通信。

尽管 EF Core 是在 .NET Core 中处理数据库的首选方式，但您也可以直接使用 SQL Server 的数据提供程序。如果您以前使用 .NET Framework 进行过编程，那么应该对这种用法很熟悉。SQL Server 的数据提供程序包括连接、命令和数据读取器类，您可以使用它们来执行 CRUD 操作。还有一个新的 SQL Server 数据提供程序——`Microsoft.Data.SqlClient`。`Microsoft.Data.SqlClient` 命名空间中的类与 `System.Data.SqlClient` 命名空间中的类相似，因此它们的用法也相当类似。

上述选项对于关系数据库非常适用。如今，像 MongoDB 和 Cosmos DB 这样的 NoSQL 数据库也越来越流行。这些数据库通常带有自己的驱动程序或提供程序，您可以使用它们对相应的数据存储执行 CRUD 操作。

需要注意的是，使用 EF Core 完成任务的方式可能存在一些差异。例如，EF Core 可以以同步和异步方式使用。您也可以使用存储过程或原始 SQL 查询来执行 CRUD 操作，而不是使用 LINQ 查询。

### 使用 JavaScript 库和框架

现代 Web 应用程序的功能在很大程度上依赖于客户端 JavaScript 代码。客户端和服务器之间的 Ajax 通信在此类应用程序中起着至关重要的作用。例如，您可能希望使用客户端库（如 jQuery）或客户端框架（如 Angular）来调用在 ASP.NET Core 中开发的 Web API。

如今有大量的 JavaScript 库和框架可供使用。在本书中，您将使用其中两个：jQuery 和 Angular。下面简要介绍它们：

*   **jQuery** 是一个流行的 JavaScript 库，多年来一直主导着客户端开发。成千上万的网站将 jQuery 用于各种任务，从简单的悬停效果到文档对象模型 (DOM) 操作，再到验证和 Ajax。难怪 ASP.NET Core 的客户端验证也使用 jQuery 来实现其功能。jQuery 是一个以 DOM 为中心的库，同时也提供 Ajax 功能。jQuery 拥有大量第三方插件，可以加速并简化基于 jQuery 的客户端开发。

*   **Angular** 是一个流行的 JavaScript 框架，允许您构建丰富的客户端应用程序和 SPA（单页应用程序）。它提供了许多内置功能，例如基于模块化组件的架构、使用 `HttpClient` 实现 Ajax 化、测试、动画和路由。考虑到 Angular 的流行度，Visual Studio 提供了一个用于创建 Angular 项目的项目模板。在本书中，您不会使用该模板；而是使用 Angular CLI（命令行界面）构建一个 Angular 应用，然后将其与 ASP.NET Core 项目集成。这样，您就可以使用最新版本的 Angular，并学习如何使用 Angular CLI（命令行界面）。

### 注意

您使用 jQuery 和 Angular 主要是为了执行 CRUD 操作。本书不教授这些技术的基础知识。要了解更多信息，请分别访问 [`https://jquery.com`](https://jquery.com) 和 [`https://angular.io`](https://angular.io)。



### 用户身份验证

许多 Web 应用程序禁止匿名用户访问和使用其资源。在这种情况下，通过用户身份验证来保护应用程序就变得至关重要。ASP.NET Core 为用户身份验证提供了三种主要选项：

*   **ASP.NET Core Identity** 是一个为你的 Web 应用程序提供身份验证和授权服务的框架。它支持许多功能，例如本地帐户、外部登录和双因素身份验证。对于本地用户帐户，ASP.NET Core Identity 使用一组表来存储用户详细信息，例如用户名、密码和角色。

*   如果你希望为你的 Web 应用程序开发自定义身份验证系统，你可能希望跳过使用 ASP.NET Core Identity（它是一个完整且功能齐全的框架）。在这种情况下，你可以使用**自定义 Cookie 身份验证**方案。在这里，你有机会定义用于持久化用户详细信息的自定义数据存储和数据存储架构。

*   基于 Cookie 的身份验证适用于传统的基于 Web 的应用程序，例如使用 ASP.NET Core MVC 和 Razor Pages 开发的应用程序。但是，不建议将 Cookie 用于现代 Web 应用程序（例如单页应用程序）。在这种情况下，首选方式是使用所谓的**基于 JWT（JSON Web 令牌）的身份验证**。JWT 是一种标准，它定义了一种以 JSON 对象形式在双方之间安全传输数据的方式。此数据是可信的，因为它经过了数字签名。

### 部署

构建应用程序后，你希望将其托管在某个生产 Web 服务器下。ASP.NET Core 是一个跨平台框架；你可以将 ASP.NET Core Web 应用程序托管在各种流行的选项下，例如 IIS、Nginx 和 Apache。此外，你可能希望将应用程序托管在云环境中，例如 Azure。你将学习如何在这两种选项下部署 Employee Manager：

*   互联网信息服务 (IIS)

*   Azure 应用服务

从前面的讨论可以看出，ASP.NET Core 提供了多种选项来完成一项任务。你将通过构建多个版本的 Employee Manager 应用程序来学习这些选项，如下所述。

### ASP.NET Core MVC

在此版本的 Employee Manager 中，你使用 ASP.NET Core MVC。用户界面是使用 Tag Helpers 构建的。模型验证是使用数据注解（验证属性）执行的。数据库 CRUD 操作是使用 Entity Framework Core 执行的。EF Core 模型是通过创建 POCO 并将其映射到表架构来手动构建的。映射是使用数据注解（架构属性）完成的。用户身份验证和授权是使用 ASP.NET Core Identity 提供的。

### ASP.NET Core Razor Pages

在此版本的 Employee Manager 中，你使用 ASP.NET Core Razor Pages。用户界面是使用 Tag Helpers 构建的。模型验证也是使用数据注解（验证属性）执行的。数据库 CRUD 操作是使用 Entity Framework Core 执行的。EF Core 模型是使用逆向工程技术构建的。与表架构的映射是使用数据注解完成的。用户身份验证和授权是使用 ASP.NET Core Identity 提供的。此示例还说明了 ASP.NET Core Identity 的异步操作（async/await）。

### ASP.NET Core Web API

在此版本的 Employee Manager 中，你使用 ASP.NET Core Web API。该应用程序由两部分组成——Web API 和客户端。Web API 使用存储库执行 CRUD 操作。存储库使用原始 SQL 查询和存储过程来完成其工作。

客户端应用程序是使用 ASP.NET Core MVC 开发的，并使用 HTML Helpers 来构建用户界面。表单验证是使用数据注解（验证属性）执行的。用户身份验证和授权是在客户端应用程序中使用 ASP.NET Core Identity 实现的。客户端应用程序使用 HttpClient 来调用 Web API。客户端还演示了如何在 MVC 控制器中编写异步操作（async/await）。

### jQuery

jQuery 是一个功能丰富的 JavaScript 库，它提供了用于 DOM 操作、事件处理、Ajax 等的 API。此版本的 Employee Manager 使用 jQuery 和 HTML5 构建前端。数据输入表单是使用 HTML5 标记设计的。数据验证是使用 jQuery 验证插件执行的。客户端和服务器之间的通信是使用 jQuery Ajax 实现的。CRUD 操作被封装在一个异步 Web API 中。数据访问是使用 EF Core 的异步方法执行的。用户身份验证和授权是使用 JWT 身份验证实现的。

### Angular

Angular 是一个 JavaScript 框架，它允许你构建丰富的客户端应用程序，包括 SPA（单页应用程序）。此版本的 Employee Manager 使用 Angular 构建前端。数据输入表单是使用 Angular 响应式表单设计的。表单验证是使用 Angular 的内置验证技术执行的。客户端和服务器之间的通信是使用 Angular 的 HttpClient 实现的。CRUD 操作被封装在一个异步 Web API 中。数据访问是使用 EF Core 异步方法执行的。用户身份验证和授权是使用 JWT 身份验证实现的。

### Blazor

此版本的 Employee Manager 是使用 ASP.NET Core Blazor 构建的。它使用 Blazor 的服务器端托管模型。应用程序的用户界面是使用 Razor 组件构建的。CRUD 操作被封装在一个存储库中。此存储库被注入到 Razor 组件中，并从各种事件处理程序中调用。用户身份验证和授权是使用 ASP.NET Core Identity 和 Blazor 组件实现的。此版本还说明了如何在 ASP.NET Core 应用程序中使用基于策略的授权。

### Azure SQL 数据库

Azure SQL 数据库为你的应用程序提供基于云的数据存储。此版本的 Employee Manager 使用 ASP.NET Core MVC 构建用户界面。应用程序数据持久化在 Azure SQL 数据库中。CRUD 操作是使用 Microsoft.Data.SqlClient 数据提供程序中的类执行的。数据验证是使用数据注解（验证属性）连接的。该应用程序使用 ASP.NET Core Identity 来实现用户身份验证和授权。

### Azure Cosmos DB

Azure Cosmos DB 是一个基于云的托管 NoSQL 数据库。此版本的 Employee Manager 使用 ASP.NET Core MVC 构建用户界面。Azure Cosmos DB 用作数据存储。CRUD 操作是使用 Microsoft.Azure.DocumentDB.Core 类和用于 Cosmos DB 的 EF Core 提供程序执行的。数据验证是使用数据注解（验证属性）连接的。该应用程序使用自定义 Cookie 身份验证（不带 ASP.NET Core Identity）进行用户身份验证。

### MongoDB

MongoDB 是一个基于文档的 NoSQL 数据库，专为现代应用程序和云环境而设计。此版本的 Employee Manager 使用 ASP.NET Core MVC 构建用户界面。本地 MongoDB 安装用作数据存储。CRUD 操作是使用适用于 .NET Core 的 MongoDB 驱动程序执行的。数据验证是使用数据注解（验证属性）连接的。它使用自定义 Cookie 身份验证（不带 ASP.NET Core Identity）进行用户身份验证。

## 将代码托管在私有 GitHub 仓库中

在本书中，你将开发许多包含多个代码文件的 Visual Studio 项目。我鼓励你为每个版本的 Employee Manager 创建一个私有 GitHub 仓库，并将你的代码存放在该仓库中。尽管在构建 Employee Manager 时你可能不会在团队环境中工作，但这将让你有机会熟悉 GitHub 源代码控制模型。



### 注意

将代码托管在 GitHub 上并非强制要求。你在本书中将要构建的各个版本的 Employee Manager 并不依赖于 Git 或 GitHub。如果你不想将代码存储在 GitHub 上，可以跳过本节，直接进入下一章。

GitHub 是一个流行的源代码托管平台。它允许团队协作，并为其代码实现版本控制。如果你曾使用过开源软件，那么它很可能就托管在 GitHub 上。虽然我在此不会深入探讨 GitHub 的细节以及如何使用 GitHub，但了解如何从 Visual Studio IDE 内部创建私有 GitHub 仓库，以及如何将项目源代码放入其中，仍然是值得的。

要将你的 Visual Studio 项目托管到 GitHub 仓库，你需要遵循以下步骤：

*   在 Visual Studio 中创建一个新的 ASP.NET Core 项目。
*   根据你的需求构建应用程序。
*   创建一个新的私有 GitHub 仓库。
*   将你的项目文件托管到刚创建的仓库中。
*   继续你的项目工作，并持续将更改推送到仓库。

让我们通过创建一个名为 `HelloWorldMVC` 的私有 GitHub 仓库来实现这些步骤，该仓库将存放你在第 1 章中创建的 `HelloWorldMVC` 项目。

首先，访问 GitHub 网站（[`https://GitHub.com`](https://github.com)），如果你还没有账户，请创建一个新账户。请准备好账户凭据，因为稍后你会用到它们。

接下来，打开 Visual Studio 并打开“扩展”菜单。从“扩展”菜单中选择“管理扩展”，打开如图 2-23 所示的对话框。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig23_HTML.jpg](img/481875_1_En_2_Fig23_HTML.jpg)

图 2-23

“扩展和更新”对话框

搜索 GitHub 以找到适用于 Visual Studio 的 GitHub 扩展。此扩展允许你从 Visual Studio IDE 内部使用 GitHub 仓库。按照屏幕上的说明安装此扩展。

然后，创建一个名为 `GitHubExample` 的新文件夹，并将整个 `HelloWorldMVC` 项目文件夹复制到其中。现在，使用 Visual Studio 从 `GitHubExample` 文件夹打开 `HelloWorldMVC` 项目。此时，你的解决方案资源管理器应类似于图 2-24。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig24_HTML.jpg](img/481875_1_En_2_Fig24_HTML.jpg)

图 2-24

在 Visual Studio 中打开的 HelloWorldMVC

目前，`HelloWorldMVC` 项目不在任何源代码管理之下。你首先需要将其添加到源代码管理中。为此，请选择“文件” ➤ “添加到源代码管理”菜单选项（图 2-25）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig25_HTML.jpg](img/481875_1_En_2_Fig25_HTML.jpg)

图 2-25

将项目添加到源代码管理

这将为项目创建一个本地 Git 仓库。现在你可以将其发布到 GitHub。

### 注意

我不会深入介绍 Git 和 GitHub 的细节，但为了学习，你可以将 Git 视为一个版本控制系统，将 GitHub 视为一个托管使用 Git 管理的仓库的平台。

接下来，通过从“视图”菜单中选择“团队资源管理器”菜单选项来打开团队资源管理器。然后点击工具栏中的“主页”图标。此时，你的团队资源管理器应如图 2-26 所示。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig26_HTML.jpg](img/481875_1_En_2_Fig26_HTML.jpg)

图 2-26

团队资源管理器窗口

点击“同步”选项，以便团队资源管理器更改其视图，如图 2-27 所示。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig27_HTML.jpg](img/481875_1_En_2_Fig27_HTML.jpg)

图 2-27

团队资源管理器中的“发布到 GitHub”选项

如你所见，有一个“发布到 GitHub”部分，允许你将代码发布到 GitHub 仓库。点击“发布到 GitHub”按钮（如果你尚未登录 GitHub，系统会要求你登录）。图 2-28 显示了点击“发布到 GitHub”按钮后团队资源管理器的外观。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig28_HTML.jpg](img/481875_1_En_2_Fig28_HTML.jpg)

图 2-28

创建新的 GitHub 仓库

在这里，你可以指定新 GitHub 仓库的详细信息，例如仓库名称、描述以及仓库是否为私有仓库。将仓库名称保持与项目名称相同——`HelloWorldMVC`。描述是可选的。勾选“私有仓库”复选框，表示你要创建一个新的私有仓库。私有仓库不能被其他人访问。

最后，点击“发布”按钮。这将创建指定的 GitHub 仓库，并将你的项目文件发布到那里。同步完成后，登录 GitHub 网站，确认已为你创建了 `HelloWorldMVC` 私有仓库。图 2-29 显示了 `HelloWorldMVC` 仓库在 GitHub 网站上的外观。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig29_HTML.jpg](img/481875_1_En_2_Fig29_HTML.jpg)

图 2-29

GitHub 网站上的 HelloWorldMVC 私有仓库

尝试导航到各个文件夹和文件，以确认你的所有源代码现在都在 GitHub 仓库中。

现在，使用“添加新项”对话框向项目添加一个名为 `Readme.txt` 的新文本文件。在其中输入一些文本并保存文件。同时，打开 `Index.cshtml` 文件，将页面标题更改为 `My Hello World App`。

现在，我们的代码中有一个在发布到 GitHub 时并不存在的额外文件，并且 `Index.cshtml` 文件也进行了修改。现在，你想将这些更改传播到 GitHub 仓库。

点击团队资源管理器的“主页”图标，然后点击“更改”选项。你需要先将更改提交到本地仓库，然后才能将它们同步到 GitHub 仓库。

在“更改”屏幕上，指定一条提交消息——一条旨在说明更改原因的消息——然后点击“全部提交”按钮（图 2-30）。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig30_HTML.jpg](img/481875_1_En_2_Fig30_HTML.jpg)

图 2-30

指定提交消息并提交更改

请注意，更改的文件也会列在“更改”部分下。将更改提交到本地仓库后，再次转到“主页”屏幕并点击“同步”选项。

你的团队资源管理器现在将如图 2-31 所示。

![../images/481875_1_En_2_Chapter/481875_1_En_2_Fig31_HTML.jpg](img/481875_1_En_2_Fig31_HTML.jpg)

图 2-31

与 GitHub 仓库同步更改

注意“传出提交”部分下的“推送”按钮。点击“推送”按钮将更改发布到 GitHub 仓库。成功推送更改后，你可以通过 GitHub 仓库确认新更改是否已传播。

### 注意

本书中开发的所有示例的完整源代码均可在本书的 GitHub 仓库中找到。请访问 Apress 网站上本书的页面以了解更多信息。



## 总结

在本章中，你了解了员工管理器应用程序，这是你将在本书中持续开发的一个项目。你学习了 ASP.NET Core 下可用的各种技术选项。你还了解了后续章节中开发的应用程序的多个版本。最后，你学习了如何将 Visual Studio 项目放入私有 GitHub 仓库。

在下一章中，你将学习如何使用 ASP.NET Core MVC 构建员工管理器。

