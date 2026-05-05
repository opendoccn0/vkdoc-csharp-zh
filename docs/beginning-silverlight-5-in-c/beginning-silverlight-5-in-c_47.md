# 部署 Silverlight 应用程序

完成 Silverlight 应用程序的开发后，就必须面对部署问题。幸运的是，Silverlight 的部署是一项简单的任务，实际上只涉及一个概念：`XAP` 文件。

## XAP 文件

编译 Silverlight 应用程序时，该应用程序会被打包成一个扩展名为 `.XAP` 的单一文件。要让应用程序在客户端运行，只需将此文件发送给客户端即可。`XAP` 文件本身并没有什么特别之处，它只是一个带有特殊文件扩展名的 zip 文件。为了证明这一点，你只需将 `XAP` 文件的扩展名改为 `.ZIP`。重命名文件后，你就可以在 Windows 的文件资源管理器或 WinZip 等压缩工具中查看压缩存档的内容。

Silverlight 使用 `XAP` 文件打包应用程序，主要是为了提供两个好处。首先，将文件放入 ZIP 存档文件中，文件在部署并发送给客户端时会得到压缩，从而减少下载时间并改善最终用户体验。其次，将整个 Silverlight 应用程序放在一个文件中，使得部署应用程序的过程变得极其简单。

## 托管 Silverlight 内容

要在 Web 服务器上托管 Silverlight 内容，你无需运行 Windows 服务器。事实上，只要服务器被设置为能够提供 `XAP` 文件，几乎任何 Web 服务器都可以提供 Silverlight 内容。在 Internet Information Services 7 (IIS7) 中，这是默认设置的。因此，如果你运行的是 Windows 2008 Server，你的 Web 服务器已预先配置好，可以托管你的 Silverlight 内容。

如果你运行的是 IIS7 之前的 IIS 版本，或者运行在非 Windows 服务器上，则必须进行一些小的配置，以启用 Silverlight 扩展的 MIME 类型。需要添加的两种 MIME 类型如表 16-1 所述。

**表 16-1.** *两种 MIME 类型*

| 扩展名 | MIME 类型 |
|-----------|-----------|
| `.xaml` | `application/xaml+xml` |
| `.xap` | `application/x-silverlight-app` |

由于服务器种类繁多，我不打算向你展示如何为每种可能的服务器设置此 MIME 类型，因此你需要快速研究一下如何设置 MIME 类型，尽管这是服务器管理中极其常见的任务。

## 应用程序库缓存

如前所述，当你部署 Silverlight 应用程序时，应用程序的所有文件都包含在一个 `XAP` 包中。这包括应用程序所需的任何程序集。例如，你的 `XAP` 文件可能看起来像图 16-1，其中可以看到包中包含了许多程序集，例如 `System.Windows.Controls.Data.dll`。仅此程序集的大小就为 128 KB，并且每个运行你应用程序的客户端都必须下载这个量。此外，如果有多个 Silverlight 应用程序都需要使用 `System.Windows.Controls.Data.dll` 程序集，默认情况下每个应用程序都会下载自己的程序集副本。

**图 16-1.** *探索 XAP 文件的内容*

应用程序库缓存是自 Silverlight 3 以来新增的一项功能，它允许你在本地缓存程序集，并在客户端计算机上运行的不同 Silverlight 应用程序之间共享它们。

一旦文件与应用程序 `XAP` 文件分离，就可以在 `AppManifest.xml` 文件中指定它们的下载位置。

让我们通过一个非常简单的示例来演示程序集缓存的工作原理，以及如何在你的 Silverlight 应用程序中激活它。

### 动手试一试：探索程序集缓存

在本练习中，你将创建一个包含多个程序集的简单 Silverlight 应用程序。



