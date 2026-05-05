# 轻量级无状态模式

此模式通过 Web 服务提供数据访问，因此独立于平台或语言实现。数据通过 RESTful HTTP 调用获取，使该模式成为云部署中最受追捧的模式。WebHDFS 和 HttpFS 是 HDFS HTTP 访问的轻量级无状态模式实现示例。它使用 HTTP REST 协议。HDFS 系统为分析大数据的消费者暴露 REST API（Web 服务）。此模式降低了企业的拥有成本（按需付费），因为实现可以作为**集成平台即服务**（**iPaaS**）的一部分：

![](img/5b23b296-cfd1-4802-92bd-cec481f41d73.png)

上图描绘了 HDFS 存储的一个示例实现，该存储通过 HTTP Web 界面暴露 HTTP 访问。

