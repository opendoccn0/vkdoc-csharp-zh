# 28. Identity 入门

ASP.NET Core Identity 是微软提供的一个 API，用于在 ASP.NET 应用程序中管理用户。在本章中，我将演示设置 ASP.NET Core Identity 并创建一个简单的用户管理工具的过程，该工具管理存储在数据库中的单个用户账户。

ASP.NET Core Identity 支持其他类型的用户账户，例如使用 Active Directory 存储的账户，但我不对其进行描述，因为它们在企业外部并不常用（在企业内部，Active Directory 的实现往往非常复杂，以至于我很难提供有用的通用示例）。

**注意**

本章需要为 `Visual Studio` 安装 `SQL Server LocalDB` 功能。你可以通过运行 `Visual Studio` 安装程序并安装 `Microsoft SQL Server Data Tools` 选项来添加 `LocalDB`。

在第 29 章中，我将向你展示如何使用这些用户账户执行身份验证和授权；在第 30 章中，我将展示如何超越基础知识并应用一些高级技术。表 28-1 将 ASP.NET Core Identity 置于上下文中。

**表 28-1.** ASP.NET Core Identity 的上下文

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | ASP.NET Core Identity 是一个用于管理用户并通过 Entity Framework Core 将用户数据存储在关系数据库等存储库中的 API。 |
| 它为什么有用？ | 用户管理是大多数应用程序的重要功能，ASP.NET Core Identity 提供了一个现成且经过充分测试的平台，无需你创建常用功能的自定义版本。 |
| 如何使用它？ | Identity 通过添加到 `Startup` 类的服务和中间件，以及充当应用程序与 Identity 功能之间桥梁的类来使用。 |
| 是否有任何陷阱或限制？ | 微软通过使 Identity 极其灵活和可配置，弥补了早期 ASP.NET 用户管理 API 的不灵活性，但这可能导致难以确定哪些功能可用以及你需要什么。本书仅触及这个庞大而复杂系统的皮毛。 |
| 是否有替代方案？ | 你可以实现自己的 API，但这工作量很大，并且除非非常小心，否则容易产生安全漏洞。 |