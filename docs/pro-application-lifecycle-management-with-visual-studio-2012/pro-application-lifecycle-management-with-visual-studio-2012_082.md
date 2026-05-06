# 将 Microsoft Test Manager 连接到 TFS

`MTM` 始终与 `TFS` 服务器保持连接，因此启动 `MTM` 时首先要做的就是连接到我们正在处理的 `TFS` 项目（参见图 21-3）。与 `TFS` 的连接不仅在设计时存在，在运行测试时也同样存在。如果我们希望在客户环境中执行验收测试（通常无法访问 `TFS` 服务器），这一点需要特别注意。

![9781430243441_Fig21-03.jpg](img/9781430243441_Fig21-03.jpg)

图 21-3. 将 Microsoft Test Manager 连接到你的 TFS 项目

![image](img/sq.jpg) **注意** 如果你的 `TFS` 是通过 `HTTPS` 发布或使用不同端口，只需填写完整的 `URL`。例如，`https://alm.tfspreview.com` 可将 `MTM` 连接到 Team Foundation Service 云服务上的 `TFS` 集合。

