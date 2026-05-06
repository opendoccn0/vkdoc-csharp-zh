# 限制 Web 服务访问

使用 Cookie 身份验证或持有者令牌。（18–30）

## 本章准备

本章使用第 38 章的项目。为准备本章，我将重置应用程序数据和 ASP.NET Core Identity 数据库，并创建新用户和角色。打开新的命令提示符，在包含 `Advanced.csproj` 文件的 `Advanced` 项目文件夹中运行清单 39-1 所示的命令。这些命令将删除现有数据库并重新创建。

> **提示**  
> 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章及本书其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```
dotnet ef database drop --force --context DataContext
dotnet ef database drop --force --context IdentityContext
dotnet ef database update --context DataContext
dotnet ef database update --context IdentityContext
```

*清单 39-1：重新创建项目数据库*

由于应用程序现在包含多个数据库上下文类，Entity Framework Core 命令需要使用 `--context` 参数来选择命令适用的上下文。

使用 PowerShell 命令提示符运行清单 39-2 所示的命令。

```
dotnet run
```

*清单 39-2：运行示例应用程序*

使用浏览器请求 `http://localhost:5000/controllers`，将产生如图 39-1 所示的响应。

![](img/338050_9_En_39_Fig1_HTML.jpg)

*图 39-1：运行示例应用程序*

应用程序启动时，主应用程序数据库会自动重新填充种子数据。ASP.NET Core Identity 数据库没有种子数据。请求 `http://localhost:5000/users/list` 和 `http://localhost:5000/roles/list`，你将看到图 39-2 中的响应，显示数据库为空。

![](img/338050_9_En_39_Fig2_HTML.png)

*图 39-2：空的 ASP.NET Core Identity 数据库*

