# ASP.NET Core Web API 模板

如第 33 章所述，Visual Studio 为 Web 应用程序（MVC 风格，使用 Razor Pages 或几种 JavaScript 框架）和服务应用程序提供了单独的模板。由于只有一个 ASP.NET Core 框架，模板之间的差异是语义上的，而非结构上的。ASP.NET Core 中的所有模板所做的只是更改为你创建的初始文件。

## 新建项目向导

要创建本章的解决方案，请先启动 Visual Studio，然后选择 **文件** ➤ **新建** ➤ **项目**。在左侧边栏中，选择 **Visual C#** 下的 **Web**，选择 **ASP.NET Core Web 应用程序**，然后将 **名称** 更改为 `AutoLotAPI_Core2`，如图 34-1 所示。

![A340876_8_En_34_Fig1_HTML.jpg](img/A340876_8_En_34_Fig1_HTML.jpg)

**图 34-1.** 创建新的 ASP.NET Core RESTful 服务

在下一个屏幕上，选择 **Web API** 模板。取消选中 **启用 Docker 支持**，并将身份验证设置为 **无身份验证**，如图 34-2 所示。

![A340876_8_En_34_Fig2_HTML.jpg](img/A340876_8_En_34_Fig2_HTML.jpg)

**图 34-2.** 选择 ASP.NET Core Web API 项目模板

**注意**

Docker 是一种容器化技术，超出了本书的范围。你可以在 `https://docs.microsoft.com/en-us/azure/vs-azure-tools-docker-hosting-web-apps-in-docker` 找到更多信息。