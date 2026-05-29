# WCF：要点总结

当你想要使用 TCP 协议构建内部应用程序，或使用命名管道在同一台机器上的程序之间移动数据时，WCF 是推荐的 API。WCF 也可以用于使用基于 HTTP 的协议向外界公开数据，尽管 ASP.NET Web API（第 30 章）也是 RESTful 服务的一个流行平台。

这并不是说在新的开发工作中不能使用原始的以 .NET 分布式为中心的命名空间（例如 `System.Runtime.Remoting`、`System.Messaging`、`System.EnterpriseServices` 和 `System.Web.Services`）。在某些情况下（例如，如果你需要构建 `COM+` 对象），你必须这样做。无论如何，如果你在之前的项目中使用过这些 API，你会发现学习 WCF 很简单。像它之前的技术一样，WCF 大量使用了基于 XML 的配置文件、.NET 属性和代理生成工具。