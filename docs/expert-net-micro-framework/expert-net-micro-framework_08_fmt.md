# 第 13 章 仿真器组件 361

## GPIO 端口 361

### XML 配置 361

### 输入端口 362

### 输出端口 363

### 同步仿真器与 GUI 线程 365

### `GpioCollection` 的 `MaxPorts` 属性 366

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XFRONT.fm 第 xiv 页 2008 年 3 月 27 日，星期四，下午 4:06

**xiv**

■目 录

## 串行端口 368

### 仿真器与应用程序之间的通信 369

### 将数据路由到另一个 Windows 应用程序或从其中路由数据 372

- 与真实硬件组件交换串行数据 375

- 通过超级终端交换串行数据 . . 378

- 通过套接字（作为客户端）交换数据381

- I2C 总线 . . . . 383

- `I2cDevice` 组件 . . . . 383

- `I2cBus` 组件 . 385

- TI TMP100 温度传感器的仿真器组件 385

- SPI 总线 . . . . 388

- `SpiDevice` 组件. . . . 389

- `SpiBus` 类 . . . 390

- ADC124S101 AD 转换器的仿真器组件 . . . . 391

- 仿真器时序 393

- 模拟处理器速度 . 393

- 延续 . . 394

- 完成. . . . 394

- 定时器 . . . . 394

- 振荡器组件 . 395

- 内存管理 . . . . 398

- 模拟持久性闪存 . . 403

- 模拟电池单元 . 405

- LCD 显示屏 . . 406

- 总结 . . 408

- **索引** . . . 409

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 7](img/index-17_1.jpg)

Kuhner_973-XFRONT.fm 第 xv 页 2008 年 3 月 27 日 星期四 下午 4:06

## 关于作者

`延斯·库纳` 在德国 Vallon GmbH 公司担任首席软件工程师，该公司致力于开发和制造金属探测器及铁磁定位器。他使用 .NET Framework 和 .NET Compact Framework 创建用于数据采集和评估的软件。由于该软件必须与探测器的硬件紧密结合，因此对嵌入式系统产生兴趣是自然而然的事。

延斯从 .NET Micro Framework 在 MEDC Europe 上首次亮相时便参与其中。自那时起，他一直积极担任该技术的 Beta 测试者，并定期为 .NET Micro Framework 论坛做出贡献。

您可以通过他的博客与他联系：[`bloggingabout.net/blogs/jens`](http://bloggingabout.net/blogs/jens)

**xv**

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XFRONT.fm 第 xvi 页 2008 年 3 月 27 日 星期四 下午 4:06

[www.it-ebooks.info](http://www.it-ebooks.info/)

`Kuhner_973-XFRONT.fm` 第 xvii 页 2008 年 3 月 27 日，星期四，下午 4:06

## 关于技术审校

`法比奥·克劳迪奥·费拉基亚蒂` 是一位资深顾问及高级分析师/开发者，专注于微软技术。他在 Brain Force 公司（[`www.brainforce.com`](http://www.brainforce.com)）的意大利分部（[`www.brainforce.it`](http://www.brainforce.it)）工作。他是 .NET 领域的微软认证解决方案开发专家、微软认证应用程序开发专家、微软认证专家，同时也是一位多产的作者和技术审校。在过去十年中，他为意大利及国际杂志撰写文章，并合著了十多本涵盖多种计算机主题的书籍。您可以访问他的 LINQ 博客：[`www.ferracchiati.com.`](http://www.ferracchiati.com)

**xvii**

[www.it-ebooks.info](http://www.it-ebooks.info/)

`Kuhner_973-XFRONT.fm` 第 xviii 页 2008 年 3 月 27 日，星期四，下午 4:06

[www.it-ebooks.info](http://www.it-ebooks.info/)

`Kuhner_973-XFRONT.fm` 第 xix 页 2008 年 3 月 27 日，星期四，下午 4:06

## 致谢

**撰**写本书既充满乐趣又收获颇丰，但为此付出了巨大的努力和时间。我要感谢许多支持我并让本书得以问世的人。

首先，我要感谢我的妻子伊琳娜和儿子马雷克，他们因我的缺席而承受了最多，感谢他们的爱、包容和耐心。在我写作期间，伊琳娜处理了诸多事务，让我的生活毫无后顾之忧。没有她积极和情感上的支持，这个项目永远无法完成。

非常感谢我的父母，芭贝尔和赫尔穆特，为我买了第一台电脑。他们始终支持我、相信我，尽管不知道我在屏幕前度过的无数时光最终会走向何方，是他们塑造了今天的我。

我要感谢整个 .NET Micro Framework 团队开发了这项伟大的技术，特别感谢扎克·利比、乔纳森·卡格尔、吉姆·马蒂尔和洛伦佐·泰西奥雷为我提供了测试版代码以及他们的建议、反馈和支持。我非常高兴微软和 Digi International 为我提供了模块和开发套件。感谢微软嵌入式开发者布道师弗兰克·普伦格尔提供了照片和插图。

接下来，特别感谢我在 Vallon GmbH 的上司，他相信并支持创新想法，并让我始终使用最新的工具和技术。

最后，感谢我的技术审校法比奥·费拉基亚蒂，他为提升本书的整体质量提出了极好的建议。我深深感激整个 Apress 团队，特别是文字编辑希瑟·朗和制作编辑伊丽莎白·贝里，让我的文字更易于阅读。

**xix**

[www.it-ebooks.info](http://www.it-ebooks.info/)

`Kuhner_973-XFRONT.fm` 第 xx 页 2008 年 3 月 27 日，星期四，下午 4:06

[www.it-ebooks.info](http://www.it-ebooks.info/)

`Kuhner_973-XFRONT.fm` 第 xxi 页 2008 年 3 月 27 日，星期四，下午 4:06

## 引言

**一**切始于 2006 年在法国尼斯举行的微软欧洲移动与嵌入式开发者大会（MEDC Europe）。在这次活动中，我在乔纳森·卡格尔和洛伦佐·泰西奥雷主持的会议上第一次看到了 .NET Micro Framework 的演示。作为一名从事桌面和智能设备应用程序开发的 .NET 程序员，能够用我日常使用的开发工具和编程语言——Microsoft Visual Studio 和 C#——来对嵌入式微控制器进行编程，这个想法给我留下了深刻的印象。

演讲结束后，我从洛伦佐那里得到了一张包含尚未发布的 .NET Micro Framework SDK 1.0 的光盘；其中附带的模拟器不可定制，是专门为大会上举行的相扑机器人竞赛而构建的。该竞赛的目标是使用 Visual Studio 和 C# 编程一个相扑机器人（一种支持 .NET Micro Framework 的小型机器人），使其足够智能，能够对传感器输入做出反应，并将对手推出战场。