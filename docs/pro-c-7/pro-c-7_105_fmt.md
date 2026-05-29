# 34. ASP.NET Core 服务应用程序简介

上一章在构建 `AutoLotMVC_Core2` Web 应用程序时详细介绍了 ASP.NET Core。本章通过创建 `AutoLotAPI_Core2` RESTful 服务来完成对 ASP.NET Core 的覆盖。

你将首先使用 ASP.NET Core Web API 模板（是的，尽管现在它是一个统一的框架，但模板仍然名为 Web API）来创建解决方案和项目。然后，你将检查项目组织和启动选项，更新 NuGet 包，并添加第 32 章中的 `AutoLotDAL_Core2` 数据访问库。接下来，你将检查第 33 章中尚未涵盖的 ASP.NET Web API 2.2 的更改，然后完成 RESTful 服务。

最后，你将更新 `AutoLotMVC_Core2` Web 应用程序，使其使用 `AutoLotAPI_Core2` 服务作为后端数据源，而不是使用 `AutoLotDAL_Core2`。

**注意**

本章假设你已经具备 `ASP.NET Web API 2.2` 的实用知识（来自第 30 章），并且已经阅读并完成了第 33 章关于 ASP.NET Core 的内容。如果不是这种情况，请在继续之前复习第 28 章和第 33 章。