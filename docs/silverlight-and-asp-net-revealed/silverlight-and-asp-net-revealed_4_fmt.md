# Silverlight 功能特性

## 二维绘图

Silverlight 提供了丰富的二维绘图模型。最棒的是，您绘制的图形内容被定义为形状和路径，因此可以在客户端对这些内容进行操作。

您甚至可以响应事件（例如点击图形某一部分），从而轻松为您绘制的任何内容添加交互性。

## 动画

Silverlight 拥有基于时间的动画模型，让您可以定义动画内容及其持续时间。Silverlight 插件会处理诸如中间值插值和帧率计算等繁琐细节。

## 媒体

Silverlight 支持播放 Windows Media Audio (WMA)、Windows Media Video (WMV7–9)、MP3 音频以及 VC-1（支持高清）格式。您不必受限于 Windows Media Player ActiveX 控件或浏览器插件，而是可以创建任何您想要的前端界面，甚至可以在全屏模式下播放视频。微软还提供了一个免费的配套托管服务（位于`http://silverlight.live.com`），为您提供 4 GB 的空间来存储媒体文件。

## 公共语言运行时 (CLR)

最令人印象深刻的是，Silverlight 包含一个精简版的 CLR，配备了一套核心类、垃圾回收器、JIT（即时）编译器以及对泛型的支持等。在许多情况下，开发人员可以将为完整 .NET CLR 编写的代码稍作修改后，直接用于 Silverlight 应用程序。

## Web 服务交互

Silverlight 应用程序可以调用传统的 ASP.NET Web 服务（`.asmx`）或 WCF（Windows Communication Foundation）Web 服务。它们还可以通过 HTTP 发送手动创建的 XML 请求。

当然，同样重要的是要了解 Silverlight *不* 包含哪些功能。Silverlight 是一项快速发展的新技术，对于习惯于依赖丰富预置功能库的企业级开发人员来说，它充满了障碍。Silverlight 不仅缺乏任何形式的数据绑定功能，而且内置的现成控件也相对较少。一些基础控件，如按钮，自己构建相对容易。但其他控件，如文本框，则并非如此。

目前，Silverlight 主要吸引那些计划创建高度图形化、完全定制化用户界面，并且不介意投入大量工作的开发人员。