# 第 1 章 — 欢迎使用 Silverlight 5

你在各个编辑器中进行修改——在 `Visual Studio` 中打开一个项目，然后在 `Expression Blend` 中打开同一个项目来编辑 `XAML`——编辑过的文件在另一个工具中再次打开时，会请求刷新。

## 小巧的运行时与简单的部署

由于 `Silverlight` 要求在客户端计算机上安装客户端运行时，因此该运行时必须占用空间小且下载速度快，这一点至关重要。微软非常努力地将安装包体积压缩到最小。开发人员在 `Silverlight 1.0` 上显然取得了成功，其下载大小仅为 1 MB。然而，对于 `Silverlight 2`，他们面临着更艰巨的任务，因为 `Silverlight 2` 包含了自身的 `.NET Framework` 和对象库。微软与每个 `.NET Framework` 团队沟通，为其分配了相应的体积份额。结果令人惊叹——`Silverlight 2` 的大小约为 4 MB。

在 `Silverlight 5` 中，即使 `Silverlight` 运行时添加了大量新功能，32 位版本的文件大小仍然约为 6 MB，而 64 位版本则略高于 12 MB。

至于向客户端推送 `Silverlight` 运行时，微软提供了一种非常简便的检测机制。如果客户端没有安装合适的 `Silverlight` 运行时，将会显示一个徽标，类似于图 1-7 所示。

***图 1-7.** 需要 Silverlight 运行时徽标*

当用户点击徽标中的图标时，`Silverlight` 运行时将开始下载。一旦运行时安装完成，`Silverlight` 应用程序即可立即供用户使用。

## Silverlight 开发环境

过去，搭建一个使用微软最新、最强大技术的环境相对简单，通常只需安装最新版本的 `Visual Studio` 和相应的软件开发工具包（`SDK`）即可。然而，对于 `Silverlight`，由于引入了许多新工具，情况则大不相同。让我们来看看搭建 `Silverlight` 开发环境所涉及的工具。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00181.jpeg)

