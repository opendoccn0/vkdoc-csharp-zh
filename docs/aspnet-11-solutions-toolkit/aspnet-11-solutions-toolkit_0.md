

![](img/cover.jpeg)

![图片 1](img/index-1_1.jpg)

**ASP.NET 1.1 解决方案工具包**

维克多·加西亚·阿普雷亚，丹尼尔·卡祖利诺，里克·德洛姆，

罗宾·杜森，法比奥·克劳迪奥·费拉基亚蒂，

大卫·戈特利布，马修·麦克唐纳，索拉布·南杜

**ASP.NET 1.1 解决方案工具包**

**版权（©）2005 归维克多·加西亚·阿普雷亚、丹尼尔·卡祖利诺、里克·德洛姆、罗宾·杜森、法比奥·克劳迪奥·费拉基亚蒂、大卫·戈特利布、马修·麦克唐纳、索拉布·南杜所有** 保留所有权利。未经版权所有者及出版人事先书面许可，本书任何部分不得以任何形式或任何方式（电子或机械，包括影印、录制或通过任何信息存储或检索系统）进行复制或传播。

ISBN（平装本）：1-59059-446-0

在美国印刷并装订 9 8 7 6 5 4 3 2 1

本书中可能出现商标名称。我们并非在每次出现商标名称时都使用商标符号，而是仅以编辑方式使用这些名称，以维护商标所有者的利益，且无意侵犯商标权。

主要作者：维克多·加西亚·阿普雷亚

首席编辑：尤安·白金汉

技术审校：胡安·卡洛斯·埃利奇里戈伊蒂

编辑委员会：史蒂夫·安格林、丹·阿普尔曼、尤安·白金汉、加里·康奈尔、托尼·戴维斯、杰森·吉尔摩、克里斯·米尔斯、多米尼克·谢克沙夫特、吉姆·萨姆瑟

项目经理：凯莉·约翰斯顿

文案编辑经理：妮可·勒克莱尔

文案编辑：琳达·马鲁塞克

制作经理：卡里·布鲁克斯-科波尼

制作编辑：玛丽·基思·特拉威克

排版：Kinetic Publishing Services, LLC

校对：帕特里克·文森特

索引编制：迈克尔·布林克曼

插图：Kinetic Publishing Services, LLC

封面设计：库尔特·克拉梅斯

制造经理：汤姆·德博尔斯基

在美国由 Springer-Verlag New York, Inc.（地址：233 Spring Street, 6th Floor, New York, NY 10013）发行至图书贸易领域；在美国以外由 Springer-Verlag GmbH & Co. KG（地址：Tiergarten-str. 17, 69112 Heidelberg, Germany）发行。

在美国：电话 1-800-SPRINGER，传真 201-348-4505，电子邮件 orders@springer-ny.com，或访问 http://www.springer-ny.com。在美国以外：传真 +49 6221 345229，电子邮件 orders@springer.de，或访问 http://www.springer.de。

如需翻译相关信息，请直接联系 Apress：地址 2560 Ninth Street, Suite 219, Berkeley, CA 94710。电话 510-549-5930，传真 510-549-5939，电子邮件 info@apress.com，或访问 http://www.apress.com。

本书中的信息按“原样”提供，不提供任何担保。尽管在编写本书时已采取一切预防措施，但作者和 Apress 均不对任何人或实体因本书所含信息直接或间接导致或声称导致的任何损失或损害承担任何责任。

本书的源代码可在 http://www.apress.com 的“下载”部分获取。

*谨以此书献给我的父亲卡洛斯，他是我一生中最伟大的榜样。我正努力奋斗，希望有朝一日能成为他那样的人，这真是一项艰巨的任务！我想念您，老爸。*

*献给我的母亲玛尔塔，感谢她始终如一的支持。*

*献给我的妻子卡塔利娜，感谢她无尽的耐心和支持。*

*献给我的兄弟安东尼奥，感谢他分享非凡的才华。*

*献给加洛·波齐奥博士，感谢我无数次打扰他。*

目录概览

关于主要作者. xiii
关于技术审校. xv
引言 . . . . xvii
**第 1 章**
控件开发 . . . .


## 第 14 章

搜索引擎 . . . 261

**索引** . . . 299

**v**

目录

关于主要作者. xiii 关于技术审校者xv 引言 . . . . xvii

■**第 1 章**

**控件开发** . .


扩展内容 . . . . 49

■**第 4 章**

**数据导航器** . 51

场景 51

技术 52

设计 . . 52

实现 52

演示 . 62

局限性 . . . . 65

扩展内容 . . . . 65

■**第 5 章**

**文件上传器** . . . 67

场景 67

技术 67

SMTP . . . . 68

ADO.NET 68

文件流 . . . . 69

设计 . . 69

实现 69

演示 . 84

局限性 . . . . 86

扩展内容 . . . . 86

■**第 6 章**

**可全球化页面** . . . 87

场景 87

技术 88

设计 . . 89

实现 89

处理可本地化资源 . . . 93

演示 . 96

局限性 . . . . 99

扩展内容 . . 100

■**第 7 章**

**验证控件** . . . 101

场景 . . . . 102

技术 . . . . 102

■目录

**ix**

设计 . 103

实现 . . . . 105

JavaScript 库 . 126

演示 136

构建测试表单 . 142

局限性 . . 144

扩展内容 . 144

■**第 8 章**

**图像放大器** . 147

场景 . . . . 147

技术 . . . . 148

设计 . 148

控件选择 149

临时图像文件 . 149

实现 . . . . 149

演示 159

局限性 . . 159

扩展内容 . 160

■**第 9 章**

**图表** . 161

场景 . . . . 161

技术 . . . . 161

设计 . 162

实现 . . . . 163

图表类 . 163

演示 172

局限性 . . 176

扩展内容 . 177

■**第 10 章 图像映射生成器** . . . 179

场景 . . . . 179

技术 . . . . 180

设计 . 181

实现 . . . . 182

ImageMap 控件 . . . . 183

矩形与字符串 187

我们的自定义类型编辑器 . 189

编码编辑器表单 . . . . 191

**x**

■目录



演示 .


1996 年，他选择将微软技术作为自己的职业专长，此后一直以独立软件开发者和顾问的身份工作，为南美多家大中型企业提供知识与经验，并与微软阿根廷分公司及微软公司保持紧密合作。

**xv**

引言

**本**书将开发一系列解决方案（大部分以自定义控件的形式呈现），旨在应对 Web 应用程序开发中更常见的需求。这些方案涵盖从简单且独立的控件（如第 2 章开发的 Spinner 控件）到更高级复杂的解决方案（如第 14 章介绍搜索引擎）。

在开发这些解决方案时，我们力求尽可能展示多样化的不同方法。例如，你会发现有些控件使用数据库来满足存储需求，而另一些则仅依赖 XML 文件来存储数据。此外，你会注意到，其中一些控件设计为仅以数据库作为数据源，而另一些则采用更灵活（也更复杂）的方法，从而允许几乎任何数据作为其数据源。

你会发现这些不同的方法不仅体现在数据访问方面，也体现在其他方面，比如渲染。有些控件会直接将字面 HTML 写入流中，而另一些则依赖组合来实现相同目的。

我们的目标是向你展示自定义控件开发中不同主题的处理方式，其理念是：基于你的具体需求，你可以选择最适合你的方法。

**本书面向哪些读者？**

本书面向具有一定 ASP.NET 经验、并希望开始编写大多数现代网站中常见真实功能的 Visual Basic .NET 开发者，例如像 Amazon.com 这类热门网站上的*投票*和*评论*功能。

具备为 ASP.NET 编写自定义控件的经验会有所帮助，因为本书中开发的大部分解决方案都基于这些控件，但这并非必需条件，因为所有解决方案都是“开箱即用”的，并封装成控件或组件的形式，即使你不理解某些内部工作原理，也能立即在你的网站中使用它们。

对于那些刚开始开发自定义控件的读者，我们也提供了关于该主题关键概念的快速回顾（见第 1 章）。

经验丰富的开发者可能也会对本书在编写不同解决方案时所采用的各种不同方法感兴趣。

**xvii**

**xviii**

## ■引言

**本书结构如何？**

本书的第一章提供了关于控件开发的快速回顾。随后的大部分章节将介绍特定控件的实际开发过程，这些控件以自定义控件或用户控件的形式呈现。有几章专门介绍其他不一定基于自定义控件的解决方案。

以下是本书内容的摘要。

## 第 1 章：控件开发

在开始编写任何控件之前，我们先快速回顾自定义控件开发的一些关键概念，以便于理解后续章节。

涵盖的主题包括：主要控件类型之间的区别、视图状态序列化工作原理的深入探讨，以及构建复合自定义控件的推荐实践。

## 第 2 章：Spinner 控件

这是本书中我们将开发的第一个控件，它将模拟 Windows Forms 中可用的 NumericUpDown 控件。在开发此控件时，我们将向你展示如何嵌入其使用的资源（即 JavaScript 文件），以简化其部署。

## 第 3 章：可绑定的项目符号列表

此控件旨在简化以项目符号方式列出数据，这是 HTML 标准当前支持但未在 ASP.NET 1.x 中获得内置支持的功能。在其开发过程中，我们将研究如何编写一个 DataSource 属性，该属性允许绑定到几乎任何类型的数据。

## 第 4 章：数据导航器

我们将构建 DataNavigator 控件，作为内置控件 DataGrid、DataList 和 Repeater 的配套控件。我们的控件将允许以类似 VCR 的方式显示一组记录，因此它成为许多数据库应用程序的理想选择。

## 第 5 章：文件上传器

正如第 3 章在编写可绑定的项目符号列表时所涵盖的内容，本章我们也将涵盖 ASP.NET 1.x 中不支持的一些领域。通过构建一个用户控件（本书中构建的第一个用户控件），我们可以在任何页面中非常简单地重用此控件。

■引言

**xix**

## 第 6 章：可全球化页面

这是第一章我们偏离构建控件，转而扩展内置的 ASP.NET Page 类以使其具有文化感知能力。我们还将介绍.NET 如何处理资源，并向你展示如何从你自己的控件中利用这一点。

## 第 7 章：验证控件

在本章中，我们开发了一个验证控件，它采用了与内置验证器不同的方法。在开发过程中，我们将控件代码与验证代码分离，从而提供一个单一的控件，你可以将其与多种不同的验证算法（你可以轻松扩展）一起使用。

## 第 8 章：图像放大镜

ImageMagnifier 控件扩展了内置的 ImageButton，增加了缩放支持。在其代码中，我们演示了如何使用 GDI+ API 来生成所提供图像的缩放版本，将其保存到磁盘，并从浏览器访问它。

## 第 9 章：图表

正如我们在第 6 章编写可全球化页面时所做的那样，本章我们也继承自内置的 Page 类。我们演示了 GDI+ API 的另一种用途，这次是动态创建不同的图表类型。与第 8 章我们将生成的图像保存到磁盘不同，本章我们将直接从页面提供它。

## 第 10 章：图像映射生成器

本章开发的 ImageMap 控件提供了对客户端图像映射的支持。

在本章中，我们将编写一个自定义的设计时编辑器，以图形方式管理图像的“热点”区域。

## 第 11 章：评论控件

本章将开发两个控件，旨在提供大多数网站上常见的评论功能：LastReview 和 Average。LastReview 控件将显示给定产品的最后一条或所有可用评论，而 Average 控件将显示给定产品的平均评分。这些控件使用 SQL Server 作为后端数据存储。

**xx**

■引言

## 第 12 章：民意调查

本章旨在提供当今网站中另一个非常常见的功能：民意调查。同样，将开发两个不同的控件：XmlPoll 和 XmlPollResults。XmlPoll 将提供用于投票的用户界面，而 XmlPollResults 将显示给定投票的当前结果。这些控件将使用一个简单的 XML 文件作为其后端数据存储。

## 第 13 章：RSS 阅读器

RSS 正变得越来越流行。本章开发的控件 RssReader 允许你解析和显示 RSS 文件的内容。



## 第 14 章：搜索引擎

在本章中，我们将开发一个简单且可扩展的搜索引擎，你可以轻松地将其挂接到自己的网站上。我们将开发两个主要组件：**SearchIndexer**（搜索索引器）和 **SearchParser**（搜索解析器）。SearchIndexer 将爬取 URL 并对找到的信息建立索引，而 SearchParser 将针对已索引的信息执行查询。

**先决条件**

以下是运行本书代码的推荐系统要求：

• Windows XP Professional Edition、Windows 2000 Server 或 Windows 2003 Server（任意版本）

• Microsoft SQL Server Desktop Engine (MSDE) 或 Microsoft SQL Engine 请注意，虽然 Visual Studio .NET 不是必需的（你可以使用任何其他 IDE，如 ASP.NET Web Matrix），但我们强烈推荐使用它。

■引言

**xxi**

**下载代码**

在本书的代码下载中（位于 http://www.apress.com），你将找到一个包含两个项目的解决方案：

• 一个类库项目，包含本书中开发的所有控件（命名为 Apress.Toolkit）

• 一个 Web 项目，包含用于测试不同控件的 Web 应用程序（命名为 Apress.Toolkit.Demos）

我们选择使用两个项目，以便让控件存在于它们自己的程序集中，从而可以轻松地在任何其他 Web 应用程序中重用。

第 1 章

■ ■ ■

控件开发

**在**开始编写本书中将要开发的多个控件之前，有必要向你介绍一些关于控件开发的关键概念。

我们将用本章来清晰地为你呈现以下内容：

• 在规划下一个控件时，如何选择一种控件类型而非另一种（用户控件 vs. 自定义控件）。

• 如何在不实际编写自定义 ControlDesigner 的情况下，为你的控件提供一些基本的**设计时支持**。

• 如何通过查看视图状态序列化器的内部工作原理来优化你的视图状态使用，从而准确了解最终存储的内容，并据此编写你的控件代码。

• 如何避免复合自定义控件开发中最常见的陷阱。

**用户控件 vs. 自定义控件**

每次开始开发新控件时，你都需要面对一个决策：“我应该把它做成用户控件还是自定义控件？”回答这个问题时，最重要的考虑因素是你控件的 UI 需求，具体如下：

• 如果 UI 是静态的，并且可以在设计时通过从工具箱窗口拖放控件轻松创建，那么将控件创建为用户控件绝对更合适。

• 如果 UI 是动态的，并且可能会变化（例如，取决于从数据库或任何其他来源检索到的数据），那么自定义控件将是比用户控件更好的选择。

**1**

**2**

第 1 章 ■ 控件开发

当然，每种控件类型都有其自身的优缺点：

• **用户控件**易于编写（只要你懂得如何使用拖放！），并且它们提供了一种简单的缓存方案（通过 OutputCache 指令）。然而，它们不提供设计时支持，并且其设计初衷并非用于支持动态 UI。

• **自定义控件**编写起来要复杂得多，它们需要对事物的工作原理（尤其是控件执行生命周期）有更深入的理解，并且没有简单的缓存方案（你需要编写代码来使用 Cache API）。

然而，它们提供了良好的设计时支持，并且能够处理比用户控件更复杂的场景（这也是它们的设计初衷）。

在本书中，我们只选择将两个控件编写为用户控件：FileUploader 控件（在第 5 章中）和 ReviewerForm（在第 11 章中）。在阅读它们时，你会注意到它们都非常符合我们之前概述的选择用户控件的理由。

**设计时支持**

设计时支持是一个大话题，值得单独写一本书来讨论。因此，我们在本书中没有深入探讨细节，这些控件将只提供适度的设计时体验。

在为控件添加设计时支持时，你主要有两种选择：

• 修改控件的代码，使其意识到它可能正在设计时运行。

或者

• 编写一个控件设计器来处理设计时支持。

在这里，我们采用的方法是修改控件的代码，以提供一些设计时体验。我们这样做是因为这是提供一些设计时支持的最简单方法，同时不需要你具备任何控件设计器的经验。

这种方法基本上包括修改 Render 方法，以检查它是否在设计时运行，如果是，则输出自定义的渲染内容。这通常转化为如下代码：

```vb
Protected Overrides Sub Render(ByVal writer As System.Web.UI.HtmlTextWriter)
    If (Me.Context Is Nothing) Then
        writer.Write("设计时渲染")
```

第 1 章 ■ 控件开发

**3**

```vb
    Else
        writer.Write("运行时渲染")
    End If
End Sub
```

我们使用了一种最常见的快捷方式来测试代码是否在设计时运行，即检查 `Me.Context` 的值。如果代码在设计时运行，我们可以依赖此属性被设置为 `Nothing`，因此在检查之后，我们进行相应的渲染。

请注意，尽管这种方法很简单，但它有一些主要缺点：

• *混合设计时和运行时代码*：你添加的设计时检查和代码越多，情况就越糟。此外，这会导致生成更大的程序集，因为设计时代码会与你的控件代码一起编译。

• *功能有限*：基本上，这仅限于 HTML 输出。

如果你选择编写一个 ControlDesigner，则可以避免上述缺点，因为：

• 你可以将设计时代码移动到一个单独的程序集（例如 Apress.Toolkit.Design.dll）中，该程序集在运行时不需要。

• 你可以对设计时体验有更多的控制，例如过滤属性、拥有几种不同的渲染效果、控制调整大小和移动等。

如果你想了解更多关于编写控件设计器的信息，请参阅 .NET Framework 文档。

我们将为控件添加的基本设计时支持主要包括应用一些属性，以增强它们在设计时的行为。

以下程序集级别的属性将指定用于注册我们控件命名空间的前缀：

```vb
<Assembly: TagPrefix("Apress.Toolkit", "cc")>
```

这与 ToolboxData 属性相辅相成，该属性将告诉 IDE 当从工具箱拖放控件时使用哪个标记，如下所示：

```vb
<ToolboxData("<{0}:DataBindBulletList runat='server' />")>
```

![图片 3](img/index-21_1.png)

**4**

第 1 章 ■ 控件开发

参数 `{0}` 将被替换为之前在 TagPrefix 属性中指定的前缀。这将导致每次将 DataBindBulletList 拖放到 Web 窗体上时生成以下标记：

```html
<cc:DataBindBulletList runat='server' id='...'>
```

此外，我们将使用 Editor 属性来增强某些属性值的编辑体验，因此当使用属性浏览器时，用户可能会看到一个自定义对话框来输入数据，而不是必须原地以字符串形式编辑其值。

例如，在第 10 章开发图像映射生成器控件时，我们通过以下方式应用 Editor 属性，为 ImageSrc 属性使用了内置的 ImageUrlEditor：

```vb
<Editor(GetType(ImageUrlEditor), GetType(UITypeEditor))> _
Public Property ImageSrc() As String
```

现在，用户将能够通过使用自定义对话框来选择图像，而不必记住图像位置并直接输入。图 1-1 显示了该对话框的外观。

*图 1-1\.* ImageUrlEditor



在第 10 章中，我们更进一步，编写了自定义编辑器来编辑控件的 ImageMap 属性，因为这会使控件更加易用。

第 1 章 ■ 控件开发

**5**

**视图状态**

如果你希望控件的属性能在回发之间保持状态，请记住需要将它们存储在视图状态中；否则，你可以直接使用私有字段来保持其状态。对于本书中的控件，你会发现并非每个控件的属性都存储在视图状态中，只有那些看似必要的属性才会如此。请记住，根据你的具体需求，你可以轻松更改这一点，并随心所欲地修改每个属性的存储方式，几乎无需任何额外工作。

**设置和获取值**

你会注意到，在实现由视图状态支持的属性时，本书中的所有控件都遵循相同的模式。

Get 方法应尝试获取先前存储在视图状态中的数据，并将其转换为适当的已知类型（这是必要的，因为视图状态在存储和检索项时仅处理 Object 类型），如下所示：

Get

Dim obj As Object = ViewState.Item("SomeProperty") If Not (obj Is Nothing) Then

Return CType(obj, String)

End If

如果在视图状态中未找到此类数据，则返回该属性的默认值，如下所示：

Return String.Empty

End Get

通常，Set 方法看起来更简单，因为它唯一的目的是将传入的值存入视图状态：

Set(ByVal Value As String)

Me.ViewState.Item("SomeProperty") = Value

End Set

**序列化器**

务必牢记，尽管你几乎可以将任何类型的数据存储在视图状态中，但完全不建议这样做，因为这可能导致视图状态占用空间巨大，且序列化时间显著增加。

如你所知，任何进入视图状态的值都需要先进行序列化，这是公共 LosFormatter 类的工作。该类针对以下类型进行了优化：

**6**

第 1 章 ■ 控件开发

int、String、Boolean、Pair、Triple、Array、ArrayList、Hashtable。这意味着，如果你只将这些类型存储在视图状态中，其占用空间将尽可能小，序列化时间也会更快。

但你可能需要存储不同的、非优化类型。此时，LosFormatter 类会检查给定类型是否有关联的类型转换器（通过查看其属性中的 TypeConverter）。如果找到，则会使用它将数据类型转换为字符串表示形式，该字符串最终将进入视图状态。

如果给定数据类型没有关联的类型转换器，会发生什么？在这种情况下，LosFormatter 类将使用 BinaryFormatter 类来序列化给定值。

这是迄今为止最糟糕的情况，因为 BinaryFormatter 类会生成数据的二进制且相当冗长的表示形式，从而严重影响最终视图状态的大小。

因此，务必始终尽量使用原生支持的类型，并在处理非支持类型时提供类型转换器。

你可能会发现本书中并非所有控件都遵循上述建议；这样做是为了不过度复杂化控件实现，并且在每种情况下都已适当注明，以便你在决定改进控件时知道从何处入手。

**复合控件**

这是最复杂的一类控件编写，因为它们需要深入理解控件执行生命周期以及子控件的特性：如何命名、何时创建等等。

随着本书中各种复合控件的开发，我们将提前介绍一些在开发过程中必须牢记的关键概念。

**为子控件命名**

每个复合控件都应实现 INamingContainer 标记接口。作为“标记”接口，意味着它不包含任何方法定义，仅用于将你的控件“标记”为命名容器。因此，无需实现任何方法，只需在类定义中实现该接口即可，如下所示：

Public Class MyWebControl

Inherits WebControl

Implements INamingContainer

成为命名容器意味着什么？如果你将控件标记为命名容器，ASP.NET 将确保控件子级的 UniqueID 和 ClientID 以父级的 ID 为前缀，从而确保每个子级都有唯一的标识。例如，如果你有一个 ID 为 LoginBox 的复合控件，

第 1 章 ■ 控件开发

**7**

其中包含一个 ID 为 Username 的 TextBox 类型子控件，那么该 TextBox 的 UniqueID 将是 LoginBox_Username。这种 ID 的层次结构使得 FindControl 方法能够实际定位到正确的控件。

能够正确识别子控件是使其正常工作的关键，因为 ASP.NET 的核心逻辑依赖于这种识别。例如，对于回发事件触发，如果 ASP.NET 无法找到控件并通知它，该控件将无法触发任何事件。

**子控件的创建位置**

从一开始你就应该记住的最重要的事情之一是，子控件的创建必须在重写的 CreateChildControls 方法中进行，而不能在其他任何地方。

不要在控件定义时创建子控件：

Private WithEvents TextBox1 As System.Web.UI.WebControls.TextBox = New TextBox()

也不要在构造函数或除 CreateChildControls 之外的任何方法中创建。

一个好的实践是，在进入 CreateChildControls 时始终清除所有现有的子控件，以确保它从一个空白的控件树开始运行。

Controls.Clear()

此外，尽管可能，但绝不应在代码中直接调用 CreateChildControls，因为 ASP.NET 会在必要时处理此事。如果你希望重新创建子控件，那么你可以在代码中做的是告诉 ASP.NET 发生了足够重要、需要重新创建子控件的事件，这样下次需要它们时就会被重新创建；你可以通过将 ChildControlsCreated 属性设置为 false 来实现这一点。

ASP.NET 会在两个主要时间点触发子控件的创建：

• FindControl 方法：在此方法内部，会搜索控件的子级以查找具有给定 ID 的子控件；因此，它需要确保在开始搜索之前子控件已被创建。

• PreRender 事件：此时，如果没有任何操作触发子控件的创建，那么现在就需要创建它们，因为呈现阶段即将到来！

请注意，即使你没有在代码中直接调用 FindControl，ASP.NET 的多个部分也会调用它（例如，处理回发数据、引发回发事件等），从而确保子控件被正确创建。

**8**

第 1 章 ■ 控件开发

**访问子控件**

有一个与子控件访问相关的已知问题，当尝试通过索引获取子控件时会出现：

Dim ctrl As Control = Controls(1)

如果子控件已经由上述任何原因创建，那么一切都会按预期工作；但如果尚未触发任何创建操作，则上述代码将抛出异常，因为索引 1 处（尚）不存在任何控件。

你可以通过重写控件 Controls 属性的 Get 方法来解决上述问题，并确保在返回集合之前创建子控件，如下所示：

Public Overrides ReadOnly Property Controls() As System.Web.UI.ControlCollection Get

MyBase.EnsureChildControls()

Return MyBase.Controls

End Get

End Property



如果你要创建一组复合控件，最好为它们提供一个基类（例如 `CompositeControl`），该基类应包含上述代码，从而避免在每个派生复合控件中重复实现。此外，正如我们已经了解的，每个复合控件都应实现 `INamingContainer`，因此这个基类非常适合实现该接口。

ASP.NET 的下一个版本（2.0）将已经包含一个 `CompositeControl` 基类，它解决了前面提到的问题。

**使用什么 IDE**

虽然使用本书中的代码并非必需，但你可以考虑将 Visual Studio .NET 作为你的 IDE，因为它能为你节省大量时间。

如果你选择使用 ASP.NET Web Matrix IDE，请记住它不支持 VS .NET 那样的解决方案和项目概念，因此它基本上只能处理单个文件，并且不提供任何编译支持。这意味着你需要

第 1 章 ■ 控件开发

**9**

借助 vbc.exe 命令行编译器来编译代码下载中提供的源文件，并构建必要的程序集。为了方便起见，我们提供了一个 build.bat 文件来自动化此过程。（你可以在 Apress 网站 http://www.apress.com 的下载部分找到本章的代码示例。）**嵌入资源文件**

为了快速了解 ASP.NET Web Matrix IDE 与 Visual Studio .NET IDE 之间的差异，以及使用前者可能需要额外完成的工作，我们来看看将文件嵌入程序集需要做什么，这是本书多个章节中都会涉及的操作。例如，在第 2 章中，我们将编写一个 Spinner 控件，它使用两个嵌入式资源文件：一个位图文件和一个 JavaScript 文件。

如果你使用 Visual Studio .NET，你只需确保这些文件的“生成操作”属性设置为“嵌入的资源”（使用属性浏览器即可）。

如果你使用 ASP.NET Web Matrix，你需要直接与 VB .NET 编译器打交道，并确保使用 `/res` 开关来嵌入这两个资源文件，如下所示：
`vbc.exe /out:Apress.Toolkit.dll /t:library`
`/res:Apress.Toolkit.Spinner.bmp /res:SpinnerLib.js`
`/r:System.dll /r:System.Drawing.dll /r:System.Web.dll`
`/optionstrict+ Spinner.vb AssemblyInfo.vb`

■**提示** 请记住，通过输入 `vbc.exe /xxx`，你可以获得 VB .NET 编译器的快速帮助。

**向工具箱添加项**

为了简化我们在后续章节中开发的控件和组件的使用，我们将把它们添加到 VS .NET 和 ASP.NET Web Matrix 都支持的工具箱窗口中。

首先，让我们创建一个新选项卡，以便将新控件放在其中，因为我们不想将它们与内置控件混在一起。如果你使用 Visual Studio .NET，请右键单击工具箱窗口，选择“添加选项卡”（如图 1-2 所示），然后输入 **Apress.Toolkit** 作为新选项卡的名称。

![图 4](img/index-27_1.png)

**10**

第 1 章 ■ 控件开发

*图 1-2. 向工具箱窗口添加新选项卡*

现在，再次右键单击工具箱窗口，这次选择“添加/移除项”。将出现“自定义工具箱”对话框。单击其“浏览”按钮，导航到 Apress.Toolkit 程序集。单击“命名空间”列，查找 Apress.Toolkit 命名空间（见图 1-3）。

![图 5](img/index-28_1.png)

第 1 章 ■ 控件开发

**11**

*图 1-3. 添加新控件*

如果你使用 ASP.NET Web Matrix，过程几乎相同：在工具箱窗口中选择“自定义控件”选项卡，右键单击它，然后选择“添加本地工具箱组件”。在出现的对话框中，选择“浏览”以找到 Apress.Toolkit.dll 程序集，然后单击“确定”。与 VS .NET 一样，控件会被添加到工具箱中。

第 2 章

■ ■ ■

Spinner 控件

**对** Windows Forms 开发者来说，有一个非常好用的控件是 NumericUpDown 控件。它允许用户在应用程序开发者定义的范围内，以步进方式递增或递减一个值。当你需要将值保持在一个范围内，但又想为用户提供通过简单点击向上或向下箭头来递增值的便利时，它非常有用。

Web Forms 开发者没有这样的控件可用，因此我们决定创建一个。这个控件是一个自包含的自定义控件，它负责生成适当的客户端 JavaScript 代码来处理用户交互。与纯服务器端实现（也是可行的）相比，这极大地改善了用户体验，因为它避免了不必要的回发，这对拨号用户来说非常痛苦。

**场景**

这个控件在许多情况下都很有用。例如，在百分比选择中，我们可以使用它让用户点击向上和向下箭头，以 20% 的步进选择 0 到 100% 之间的百分比。

另一个典型用法是在表单中选择月份（从 1 到 12），或者选择小时或分钟。当然，该控件允许手动输入值，但会自动跟踪有效范围，并且在客户端执行此操作，无需回发。

最重要的是，该控件必须跨浏览器兼容，至少兼容最常见和较新的浏览器，例如 Mozilla FireFox 和 Internet Explorer (IE) 5.5 或更高版本。

我们将创建一个在网页中具有以下外观的控件（见图 2-1）：

**13**

![图 6](img/index-30_1.png)

**14**

第 2 章 ■ SPINNER 控件

**图 2-1.** *Spinner* 控件在不同浏览器中的呈现效果 **技术**

通常，即使使用 ASP.NET 自身的验证控件，也需要部署控件所使用的 JavaScript 库。这增加了控件部署的复杂性，并且无疑允许开发者修改其使用的 JavaScript 代码，从而增加了因篡改而导致故障的可能性。.NET 提供了将任意资源（如图像或任何其他文件）嵌入程序集的可能性。在运行时，可以使用 `System.Reflection` 命名空间中的类来提取这些资源。我们将遵循这条路径，将控件使用的客户端资源嵌入到控件的程序集中。

ASP.NET 提供了在页面中*注册*脚本的概念。如果我们的控件使用客户端库，并且控件用户在一个页面上放置了多个控件，这可能导致重复的脚本注册，那么注册就是必需的。此外，我们希望避免多次构建脚本的过程，特别是当它需要冗长的字符串操作时，例如为页面上的每个控件连接包含要发出的 JavaScript 代码的字符串。

如果我们在控件渲染时直接将脚本写入输出，就无法知道页面上的其他控件是否已经创建并发出了 JavaScript 代码。我们最终可能会得到同一个函数的多个版本。这就是为什么 `Page` 类提供了注册脚本（例如 `RegisterClientScriptBlock`）并将其与键关联的方法。然而，使用这些方法的最后机会是在 PreRender 阶段。除了这些用于注册脚本的方法外，`Page` 还提供了一个相应的方法来检查脚本是否已注册（即 `IsClientScriptBlockRegistered`）。我们将使用与注册相关的方法来确保公共脚本仅为整个页面发出一次。



JavaScript 允许我们在运行时向对象添加任意属性。将临时值直接放在元素内部非常有用，这些值之后可以作为该元素的属性使用。其效果类似于为对象定义并设置了一个新属性，但这是在运行时通过我们的代码完成的。我们将利用这一技术，在运行时将值放入文本框元素本身，以便通用方法能够基于这些值修改其内容。这使得通用方法更加简洁且易于理解。

![图 7](img/index-31_1.png)

第 2 章 ■ 微调控件

**15**

■**注** 面向对象（OO）JavaScript 是一个高级主题。你可以通过 Danny Goodman 和 Michael Morrison 合著的《JavaScript 圣经》第五版（John Wiley & Sons, Inc., 2004）了解更多。

向客户端浏览器渲染图形最常用的方法是使用图片。我们本可以遵循此路径来渲染向上和向下的箭头，但这会增加页面的渲染大小，并且还会带来部署图片的问题。这种方法产生的问题与我们使用 JavaScript 库时面临的问题类似。一些第三方控件（包括微软免费的 IE WebControls——http://msdn.microsoft.com/workshop/webcontrols/overview/overview.asp）会分发图片文件，这些文件必须放置在特定文件夹中，控件需要知道该文件夹才能正确显示。

Unicode（http://www.unicode.org）是一个广泛支持的标准，它扩展了 ASCII 字符集，并有可能支持全世界使用的几乎所有字符集。因此，它包含许多图形字符，可以用来替代相应的图形文件，例如我们需要显示的向上和向下箭头。

.NET 原生支持 Unicode，我们将利用这一特性来渲染适当的界面，而完全不使用图形文件。

**设计**

我们控件的界面设计使用了一个 HTML 表格来分布用户界面（UI）的不同部分。它将包含两行，每行对应一个图形箭头，以及一个包含文本框的单元格，该文本框的值将跨越这两行。正如我们从上一章学到的，我们将在 `CreateChildControls()` 重写方法中创建所有这些子控件。如果没有适当的表格格式，控件看起来会像图 2-2 中的图像。

**图 2-2.** *微调控件* 的 UI 布局
JavaScript 库将保存在一个单独的文件中，以便我们在创建过程中易于设计和修改；但为了克服我们之前提到的关于库部署和意外修改的限制，我们将利用 .NET 在编译时将脚本文件作为资源嵌入到程序集本身的能力。`System.Reflection.Assembly` 类包含 `GetManifestResourceStream()` 方法，允许我们在运行时从清单中检索资源。

**16**

第 2 章 ■ 微调控件

为了仅在首次使用控件时执行此操作，并将库保存在一个共享变量中，我们将使用静态类构造函数，该函数仅被调用一次。这样，我们就避免了为可能放置在网页上的每个控件实例使用反射所带来的影响。

因此，部署变得极其简单——只需复制并使用程序集即可。

此外，我们控件的用户无法修改 JavaScript 代码，甚至无法看到它，除非他们查看渲染页面的输出。但在开发自定义控件时，我们并没有失去拥有单独文件的灵活性，这让我们两全其美。

为了渲染箭头，我们将使用特殊的 Unicode 字符，这些字符看起来完全像我们需要的向上和向下箭头。这种方法的一个巨大好处是，这些字符不会增加控件的“重量”，并且只需在设计时更改它们的字体大小，这些“图像”就会自动调整大小。但是，我们不允许控件用户更改字体，因为这会妨碍 Unicode 字符的显示。同样，我们在自包含性和部署简便性方面也获得了优势。为了以编程方式创建特殊的 Unicode 字符，我们将使用 `ChrW()` 方法，该方法接收字符代码，而不依赖于当前用户的文化或代码页。这使得我们的控件无论用户使用何种文化，都能以相同的方式渲染。

ASP.NET 定义了四种可注册的脚本：客户端脚本块、启动脚本、数组声明和提交语句。在一个示例页面中，这些脚本的位置如下：

**<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN" >**

**<html>**

**...**

**<body>**

**<form id="WebForm1" method="post" runat="server"**

**onsubmit="alert('这是一个提交语句！');">**

**<input type="hidden" name="__VIEWSTATE" value="..." />**

**<script language=JavaScript>//客户端脚本块</script>**

**<!-- 这里放置页面控件 -->**

**<script language="JavaScript">**

**<!-- 这里放置所有数组变量声明，例如：** **var myVars = new Array("23", "28"); -->**

**</script>**

**<script language=JavaScript>//启动脚本</script>**

**</form>**

**<!-- 这里可能放置表单外部的更多控件 -->**

**</body>**

**</html>**

第 2 章 ■ 微调控件

**17**

我们将为通用方法使用一个客户端脚本块，这些方法将被页面上的所有微调控件使用。一个启动脚本块将创建文本框元素并为其分配属性，供通用方法内部使用，例如当前值、最小值和最大值等。

**实现**

创建一个新的类文件。将新类命名为 `Spinner.vb`，并添加我们将在整个代码中使用的以下 `Imports`：

**Imports Microsoft.VisualBasic**

**Imports System**

**Imports System.ComponentModel**

**Imports System.Drawing**

**Imports System.IO**

**Imports System.Reflection**

**Imports System.Text**

**Imports System.Web.UI**

**Imports System.Web.UI.WebControls**

我们的控件将允许箭头放置在包含实际值的文本框的左侧或右侧，因此我们将为此添加一个枚举。

**Public Enum SpinnerAlign**

**Left**

**Right**

**End Enum**

文本框内的文本也可以对齐，因此我们将为此添加另一个枚举。

**Public Enum ValueAlign**

**Left**

**Right**

**Center**

**End Enum**

现在，我们进入实际控件的类定义。我们的控件将继承自基类 `WebControl`，因为我们希望提供诸如 `Font`、`ForeColor` 等视觉属性。我们还将实现标记接口 `INamingContainer`，以避免与页面上其他控件的命名冲突。

**18**

第 2 章 ■ 微调控件

**<ToolboxData("<{0}:Spinner runat=""server"" width=""80px""**

**buttonsize=""XX-Small"" />")> _**

**Public Class Spinner**

**Inherits WebControl**

**Implements INamingContainer**

我们使用 `ToolboxData` 属性来指定 Web 窗体设计器应使用的首选标签名称。我们指定了默认宽度和按钮大小（稍后会详细介绍）。

现在，我们将添加处理提取先前嵌入资源的代码。

我们将使用一个私有的 `Shared` 变量来保存完整的 JavaScript 库代码，作为一个字符串。

**Shared Scripts As String**

类的 `Shared` 构造函数在第一次有任何实例尝试访问 `Shared` 成员时被调用，因此这是我们放置提取资源代码的地方。

**Shared Sub New()**

**Dim asm As System.Reflection.Assembly = _**

**System.Reflection.Assembly.GetExecutingAssembly()**

**'我们检查是否为 null，以防变量在**



**'设计时。**

**如果 asm 不是 Nothing 则**

**Dim resource As String = "SpinnerLib.js"**

**Dim stm As Stream = asm.GetManifestResourceStream(resource)** **如果 stm 是 Nothing 则返回**

**尝试**

**Dim reader As StreamReader = New StreamReader(stm)**

**Scripts = reader.ReadToEnd()**

**reader.Close()**

**最后**

**如果 stm 不是 Nothing 则 stm.Close()**

**结束尝试**

**结束如果**

**结束子程序**

`GetExecutingAssembly()` 方法会检索当前代码正在其中运行的 Assembly 类实例。这是我们的控件代码所在的程序集，而非调用它的 Web 应用程序的程序集。在使用此对象之前，我们检查它是否为 Nothing，如果该方法在设计时被调用，就会出现这种情况。有了这个

第 2 章 ■ 微调控件

**19**

引用，我们可以使用要检索的资源名称调用 `GetManifestResourceStream()`，并获取一个指向该资源的 Stream 对象。将其保存到私有变量只需使用 StreamReader 读取它直到结束即可。

我们为控件公开了几个属性：`ButtonSize`、`Value`、`Increment`、`Maximum`、`Minimum`、`ButtonAlign` 和 `TextAlign`。所有这些属性的代码几乎相同，基本上都是提供一个访问同类型私有类级变量的公共属性。因此，为简洁起见，我们只看一下 `Increment` 属性，如下所示：**Dim _inc As Integer = 0**

**<Bindable(True), Category("Data"), DefaultValue(0)> _**

**Property Increment() As Integer**

**Get**

**Return _inc**

**End Get**

**Set(ByVal Value As Integer)**

**_inc = Value**

**End Set**

**End Property**

这里没有什么奇怪的地方；我们只是使用 `Bindable`、`Category` 和 `DefaultValue` 属性来在设计时自定义控件的外观。下面的属性稍微复杂一些，目的是强制控件重绘，并确保分配的值有效：

**Dim _align As SpinnerAlign = SpinnerAlign.Right**

**<Bindable(True), Category("Layout"), _**

**DefaultValue(SpinnerAlign.Right), _**

**Description("向上/向下按钮控件的对齐方式。")> _**

**Property ButtonAlign() As SpinnerAlign**

**Get**

**Return _align**

**End Get**

**Set(ByVal Value As SpinnerAlign)**

**如果 Not [Enum].IsDefined(GetType(SpinnerAlign), Value) 则** **抛出 New ArgumentException()**

**结束如果**

**20**

第 2 章 ■ 微调控件

**ChildControlsCreated = False**

**_align = Value**

**End Set**

**End Property**

在 Set 访问器中，我们使用 `Enum.IsDefined()` 方法检查传递的值是否在相应的枚举中定义。这始终是一个好习惯，可以避免将无效值分配给我们的属性，而仅通过将属性设为 Enum 是无法确保这一点的。

最后，我们将基类的 `ChildControlsCreated` 属性设置为 `False`，表示当前的子控件树无效，应在下次需要时重建。当这种情况发生时，重写的 `CreatedChildControls` 将再次运行，这次使用更新后的属性值，并生成构成我们显示内容的适当子控件。

**Protected Overrides Sub CreateChildControls()**

**Dim tb As New Table()**

**Dim tc As TableCell**

**'清除之前的布局。**

**MyBase.Controls.Clear()**

**tb.CellPadding = 0**

**tb.CellSpacing = 0**

**'首先创建表格层次结构。**

**tb.Rows.Add(New TableRow())**

**tb.Rows.Add(New TableRow())**

**tb.Rows(0).Cells.Add(New TableCell())**

**tb.Rows(0).Cells.Add(New TableCell())**

**tb.Rows(1).Cells.Add(New TableCell())**

**MyBase.Controls.Add(tb)**

到目前为止，我们已经创建了所需的表格。我们清除了现有的控件，并将新创建的表格添加到 Controls 集合中。现在，我们可以继续创建文本框并为其分配属性。

**'创建文本框并将其添加到适当的单元格。**

**Dim txt as New TextBox**

**txt.ID = "txtValue"**

**txt.Attributes.Add("onkeypress", "return KeyPressed(event, this);")** **txt.Attributes.Add("onkeyup", "return KeyUp(this);")**

第 2 章 ■ 微调控件

**21**

**txt.Attributes.Add("onchange", "return SpinnerChanged(this);")** **txt.Attributes.Add("onpaste", "return SpinnerChanged(this);")**

**'将应用于控件的样式集应用到文本框。**

**txt.ApplyStyle(Me.ControlStyle)**

**'移除文本框边框，边框将显示在表格单元格中。**

**txt.Style.Add("BORDER-TOP", "none")** **txt.Style.Add("BORDER-RIGHT", "none")** **txt.Style.Add("BORDER-LEFT", "none")** **txt.Style.Add("BORDER-BOTTOM", "none")** **txt.Width = New Unit("100%")**

**txt.Text = Me.Value.ToString()**

客户端 JavaScript 事件处理程序通过 Attributes 集合添加到服务器控件。我们为所有相关事件添加了事件处理程序，稍后将看到客户端库代码。最后，我们添加了与样式相关的属性，使其填满表格单元格。

现在，根据 `ButtonAlign` 属性，需要添加文本框的单元格会有所不同，因此我们在修改之前将临时变量 `tc` 分配给适当的单元格。

**如果 ButtonAlign = SpinnerAlign.Left 则**

**tc = tb.Rows(0).Cells(1)**

**否则**

**tc = tb.Rows(0).Cells(0)**

**结束如果**

**tc.Style.Add("vertical-align", "middle")**

**'将整个控件定义的样式应用到单元格。**

**tc.ApplyStyle(Me.ControlStyle)**

**'在表格单元格上模拟文本框边框。**

**tc.Style.Add("BORDER-TOP", "2px inset")** **tc.Style.Add("BORDER-RIGHT", "silver 1px solid")** **tc.Style.Add("BORDER-LEFT", "2px inset")** **tc.Style.Add("BORDER-BOTTOM", "silver 1px solid")** **tc.Controls.Add(txt)**

**tc.RowSpan = 2**

**tc.Width = New Unit("100%")**

**22**

第 2 章 ■ 微调控件

我们设置了 `RowSpan` 属性，以使文本框填充构成向上和向下“按钮”的两行。其他行只是将属性应用于包含文本框的单元格，使其看起来像一个文本框，这样写入其中的实际文本在控件中垂直居中显示。

在我们开始处理按钮之前，我们将检测浏览器是否为 IE 以自定义外观，因为不同浏览器之间存在细微差异。

**Dim isIE As Boolean = True**

**如果 Context 是 Nothing 则**

**isIE = True**

**否则如果 Not (context.Request 是 Nothing) 则**

**如果 context.Request.Browser.Browser <> "IE" 则** **isIE = False**

**结束如果**

**结束如果**

放置第一个按钮的单元格也取决于 `ButtonAlign` 属性。

**如果 ButtonAlign = SpinnerAlign.Left 则**

**tc = tb.Rows(0).Cells(0)**

**否则**

**tc = tb.Rows(0).Cells(1)**

**结束如果**

正如我们提议的，按钮实际上将是一个特殊字符，作为相应单元格的内容呈现。我们将向单元格添加样式，例如边框和背景颜色，以使单元格看起来像一个按钮。这使得“按钮”在运行时更轻量。

**'向上 "按钮"**

**tc.BackColor = System.Drawing.Color.Gainsboro**

**tc.BorderStyle = CType(IIf(isIE, BorderStyle.Outset,**

**BorderStyle.Solid), BorderStyle)**

**tc.BorderWidth = New Unit("1px")**

**tc.Style.Add("cursor", "pointer")**

**tc.Font.Size = _size**

**tc.Attributes.Add("onmouseup",**

**"this.style.backgroundColor='Gainsboro';" + _**

**IIf(isIE, "this.style.borderStyle='outset';", "").ToString())**

第 2 章 ■ 微调控件

**23**

**tc.Attributes.Add("onmousedown",**

**"this.style.backgroundColor='WhiteSmoke';" + _**

**IIf(isIE, "this.style.borderStyle='inset';", "").ToString())** **tc.Attributes.Add("onmouseout",**

**"this.style.backgroundColor='Gainsboro';" + _**

**IIf(isIE, "this.style.borderStyle='outset';", "").ToString())** **tc.Attributes.Add("onclick", "Increment('" + txt.ClientID + "');")** **tc.Text = ChrW(9650) '表示 "_" 字符。**



我们根据不同的浏览器添加了不同的样式和事件处理程序。`onmouse` *xxx* 事件处理程序仅切换单元格的样式，以模拟按钮被按下和释放的过程。`onclick` 处理程序负责执行实际工作，调用我们稍后将看到的 JavaScript `Increment()` 方法。最后，我们使用 `ChrW()` 方法将单元格的文本设置为图形化的 Unicode 字符，该方法接收字符的 Unicode 值。

向下按钮的代码与之相同，只是最后两行不同。

**'向下 "按钮"**

**tc = tb.Rows(1).Cells(0)**

**tc.BackColor = System.Drawing.Color.Gainsboro**

**tc.BorderStyle = CType(IIf(isIE, BorderStyle.Outset, _**

**BorderStyle.Solid), BorderStyle)**

**tc.BorderWidth = New Unit("1px")**

**tc.Style.Add("cursor", "pointer")**

**tc.Font.Size = _size**

**tc.Attributes.Add("onmouseup", _**

**"this.style.backgroundColor='Gainsboro';" + _**

**IIf(isIE, "this.style.borderStyle='outset';", "").ToString())** **tc.Attributes.Add("onmousedown", _**

**"this.style.backgroundColor='WhiteSmoke';" + _**

**IIf(isIE, "this.style.borderStyle='inset';", "").ToString())** **tc.Attributes.Add("onmouseout", _**

**"this.style.backgroundColor='Gainsboro';" + _**

**IIf(isIE, "this.style.borderStyle='outset';", "").ToString())** **tc.Attributes.Add("onclick", "Decrement('" + txt.ClientID + "');")**

**24**

第 2 章 ■ 微调控件

**tc.Text = ChrW(9660) '表示 "_" 字符。**

**End Sub**

请注意，`onclick` 事件现在调用的是 `Decrement()` 方法。此方法与 `Increment()` 方法一样，将接收要修改的控件的 ID。请注意，我们使用的是 `ClientID` 属性而不是 `ID`，因为我们需要一个在客户端有效的 ID；`ClientID` 将确保生成一个有效且唯一的 ID 供客户端使用。因此，您可能会注意到，最终呈现给浏览器的 ID 实际上并不是我们分配给文本框（`txtValue`）的那个，而是会以其父控件（即微调控件）的 ID 作为前缀，因为我们已在其上正确实现了 `INamingContainer` 接口标记。

我们将重写 `AddAttributesToRender()` 方法，以强制设置所呈现控件的宽度。请注意，我们之前将文本框控件的宽度设置为 100%，因为省略此步骤会导致控件占据整个页面宽度。我们可以使用以下方法直接将属性添加到控件中：

**Protected Overrides Sub AddAttributesToRender( _**

**ByVal writer As System.Web.UI.HtmlTextWriter)**

**writer.AddStyleAttribute(HtmlTextWriterStyle.Width, _**

**Me.Width.ToString())**

**End Sub**

接下来，我们重写 `Render()` 方法，以添加对 `EnsureChildControls`（由基类 `Control` 提供的方法）的调用；这是为了确保即使在设计时使用我们的控件，也能创建子控件。

**Protected Overrides Sub Render( _**

**ByVal writer As System.Web.UI.HtmlTextWriter)**

**EnsureChildControls()**

**MyBase.Render(writer)**

**End Sub**

为了输出我们在共享构造函数中加载的客户端 JavaScript 字符串，我们重写了 `OnLoad()` 方法。正如我们一开始所述，`Page` 类提供了许多用于处理 JavaScript 代码的属性和方法。我们需要做的是，仅在脚本尚未添加时才注册已加载的脚本。

**Protected Overrides Sub OnLoad(ByVal e As EventArgs)**

**'注册库。**

**If Not Page.IsClientScriptBlockRegistered(Me.GetType().FullName) _**

**Then**

**Page.RegisterClientScriptBlock(Me.GetType().FullName, Scripts)** **End If**

第 2 章 ■ 微调控件

**25**

当我们注册脚本时，`Page` 类会保存对该字符串及其关联键的引用。在呈现时，它会根据调用的方法（客户端脚本块、提交语句等）将脚本输出到正确的位置。请注意，我们使用控件类型的完整名称作为注册通用脚本的键。这是确保与其他控件的键唯一性的好方法。我们调用的方法注册了由控件所有实例共享的通用脚本，这就是我们希望只注册一次的原因。接下来，我们需要呈现以下每个实例独有的 JavaScript 语句：

**<script language="JavaScript">**

**<!--**

**t = document.getElementById("[TextBoxID]");**

**t.step = [Spinner.Increment];**

**t.original = [Spinner.Value];**

**t.max = [Spinner.Maximum];**

**t.min = [Spinner.Minimum];**

**//-->**

**</script>**

这段代码的作用是将相关属性附加到文本框元素上，这些属性稍后会被我们即将看到的通用方法使用。我们可以使用 `StringBuilder` 将当前控件值与不变的 JavaScript 代码拼接起来。然而，正是由于这些语句在微调控件之间大部分是不变的，我们将使用 .NET 的字符串格式化功能，这会使代码更加紧凑。在我们本节开头定义的 `Scripts` 变量下方添加以下共享变量：

**Shared StartupScriptFormat As String = _**

**"<script language=""JavaScript"">t = document.getElementById(""{0}""); t.step = {1};** **t.original = {2}; t.max = {3}; t.min = {4};</script>"**

现在，我们可以回到 `OnLoad()` 方法，并用以下代码完成脚本注册：

**Page.RegisterStartupScript(Me.ClientID, _**

**String.Format( _**

**StartupScriptFormat, Me.FindControl("txtValue").ClientID, _**

**Me.Increment, Me.Value, Me.Maximum, Me.Minimum))**

**MyBase.OnLoad(e)**

**End Sub**

**26**

第 2 章 ■ 微调控件

我们使用当前控件实例中的适当值来格式化在类顶部添加的字符串。我们使用继承的 `FindControl()` 方法在我们的自定义控件中定位文本框实例，并用它向客户端脚本提供控件在客户端的唯一标识符。

现在，我们可以继续编写通用的 JavaScript 代码库。创建一个新的 JavaScript 文件，将其命名为 `SpinnerLib.js`，并向其中添加以下代码：

**<script language="JavaScript">**

**<!--**

**function IsChar(code)**

**{**

**return /\w/.test(String.fromCharCode(code));**

**}**

我们将使用此方法来确保在文本框中按下的键是字母数字字符，而不是控制字符，例如 Enter、Tab、功能键或其他键。我们使用 JavaScript 字面量正则表达式 (`/\w/`) 来测试接收到的代码是否匹配。此表达式检查传入的字符串是否为字母数字字符或下划线字符。您可以在 MSDN 文档中找到关于正则表达式的入门材料：ms-help://MS.VSCC/MS.MSDNVS/cpgenref/html/

cpconregularexpressionslanguageelements.htm。

接下来，我们将添加按键事件处理程序的代码，如下所示：**function KeyPressed(e, src)**

**{**

**var code;**

**if (e.which == undefined)**

**{**

**//IE**

**code = e.keyCode;**

**}**

**else**

**{**

**//Mozilla/NS6+**

**code = e.which;**

**}**

**// 不是字符值，退出函数。**

**if (!IsChar(code)) return true;**

**return !isNaN(String.fromCharCode(code));**

**}**

第 2 章 ■ 微调控件

**27**



回想一下我们在创建文本框时用来调用该方法的属性：`txt.Attributes.Add("onkeypress", "return KeyPressed(event, this);")`。我们向该方法传递了特殊对象 `event`，以及触发该事件的控件的引用。不幸的是，`event` 对象的属性在 IE 和 FireFox 中是不同的。这就是为什么我们要检查对象中是否定义了 `which` 属性。该属性包含在 FireFox 下按下的键。接着，我们使用之前定义的 `IsChar()` 方法，最后通过 JavaScript 的 `isNaN()` 方法检查输入的字符串是否为数字。如果事件处理方法返回 `false`，则事件被取消，按键不会插入到文本框中。请注意，负号将被允许，因为根据我们使用的正则表达式，它不是一个字母数字字符，因此该方法会在执行 `isNaN()` 检查之前退出。我们将在后续的 `KeyUp` 事件处理程序中考虑这个符号。

当用户手动输入数字时，我们需要检查结果值是否在控件的边界范围内。我们已经检查了输入的值确实是数字，但要比较文本框中的整个数字与边界值，我们需要对 `onkeyup` 事件做出反应，此时按下的键已经添加到文本框中。之后，如果发现无效值，我们将恢复最后已知的有效值，该值作为文本框元素本身的属性存储：`original`。在每次 `KeyUp` 事件中，如果输入了有效值，我们就保存该值以备后用。

**function KeyUp(src)**

**{**

**// 如果值有效，则保存以备后用，**

**// 否则恢复之前保存的值。**

**if (src.value <= src.max && src.value >= src.min)**

**{**

**src.original = src.value;**

**return true;**

**}**

**else**

**{**

**// 特殊情况：用户正在输入负数。**

**if (src.value == "-") return true;**

**src.value = src.original;**

**return false;**

**}**

**}**

同样，在文本框内添加此方法调用的属性是 `txt.Attributes.Add("onkeyup", "return KeyUp(this);")`

**28**

第 2 章 ■ 微调控件

这次我们不需要 `event` 对象。请注意，该方法使用了我们在启动脚本块中添加到元素的属性：`if (src.value <= src.max && src.value >= src.min)`。我们考虑了用户输入负值的特殊情况，并在这种情况下跳过验证。我们要么存储一个有效值以备后用并返回 `true`（`src.original = src.value`），要么恢复之前有效值并返回 `false`（`src.value = src.original`）。

`onchange` 处理程序通过调用 `SpinnerChanged()` 方法完成基本相同的工作。

**function SpinnerChanged(src)**

**{**

**// 如果值有效，则保存以备后用，**

**// 否则恢复之前保存的值。**

**if (src.value <= src.max && src.value >= src.min)**

**{**

**src.original = src.value;**

**return true;**

**}**

**else**

**{**

**src.value = src.original;**

**return false;**

**}**

**}**

请注意，我们在仅 IE 支持的 `onpaste` 事件中添加了对该方法的调用。不支持该事件的浏览器会忽略它。

接下来，我们添加递增和递减值的方法，它们几乎完全相同。

**function Decrement(target)**

**{**

**src = document.getElementById(target);**

**src.value = src.value - src.step;**

**SpinnerChanged(src);**

**src.focus();**

**}**

第 2 章 ■ 微调控件

**29**

**function Increment(target)**

**{**

**src = document.getElementById(target);**

**src.value = parseInt(src.value) + parseInt(src.step);**

**SpinnerChanged(src);**

**src.focus();**

**}**

**//-->**

**</script>**

这次事件在包含我们“按钮”的表格单元格中触发。添加对这些方法调用的属性是：

`tc.Attributes.Add("onclick", "Decrement('" + txt.ClientID + "');")` 和

`tc.Attributes.Add("onclick", "Increment('" + txt.ClientID + "');")`。该方法现在接收一个 ID，我们用它来定位相应的元素：`src = document.getElementById(target);`

接下来，我们通过加减步长来设置新值，并调用 `SpinnerChanged()` 方法，该方法再次确保结果值在定义的边界内。最后，我们将焦点设置在该元素上，以防用户想要手动输入下一个数字。

**演示**

在将 Spinner 控件正确添加到工具箱或您喜欢的 IDE 后（请记住，我们刚刚在第 1 章中介绍了如何为 VS.NET 和 WebMatrix 执行此操作），我们现在可以简单地将 Spinner 控件拖放到一个新的空白 Web 表单上。然后，我们可以使用属性浏览器自定义外观、边界和增量步长，如图 2-3 所示。

![Image 8](img/index-46_1.png)

![Image 9](img/index-46_2.png)

**30**

第 2 章 ■ 微调控件

**图 2-3.** *浏览* Spinner *控件属性* 在运行时，每次单击向上或向下箭头都会以 10 为步长更改值（见图 2-4）。

**图 2-4.** *运行中的* Spinner *控件*

第 2 章 ■ 微调控件

**31**

**局限性**

一个限制与数字格式有关。在某些国家/地区，负号可能位于不同的位置（例如，在数字末尾），甚至可能用另一个符号表示。我们的控件不允许这种情况，它只接受值开头的负号。

为了使控件的属性在 FireFox 和 Netscape 6 或更高版本下正确呈现，必须对 `machine.config` 文件应用一个“补丁”。在 `browserCaps` 部分中，找到以下元素（全部在一行中）：

**<case match="^Mozilla/5\.0 \([^)]*\) (Gecko/[-\d]+** ➥

**)?Netscape6/(?'version'(?'major'\d+)(?'minor'\.\d+)(?'letters'\w*)).*">** 该元素定义了这些浏览器支持的功能。在其下方添加以下内容：

**<!-- 为 NS6+/Mozilla1.x 输出属性的补丁 -->** **tagwriter=System.Web.UI.HtmlTextWriter**

这个属性告诉 ASP.NET，FireFox 和 Netscape 支持以与 IE 相同的方式编写的标签。根据微软的评论，这个补丁以及未来的补丁将由第三方提供：cyScape, Inc. (http://www.cyscape.com/browsercaps)。

**扩展**

对这个类最明显的扩展是允许输入和递增或递减整数值以外的其他值，例如货币值、日期/时间，甚至是预定义的列表（如月份名称），以及支持识别区域设置甚至自定义的负数格式。

Windows 窗体开发人员可用的 `NumericUpDown` 控件有一个名为 `DomainUpDown` 的姊妹控件，它执行与 `NumericUpDown` 控件类似的功能，只是它使用文本而不是数字。我们可以开发一个类似于该控件的 Spinner 控件版本。

我们还可以允许开发人员选择自定义的 Unicode 字符来显示在按钮中，甚至是自定义图片。■ ■

第 3 章

■ ■ ■

可绑定项目符号列表

**大**多数 Web 应用程序都需要列出数据。当网页中的特定信息最好以列表形式提供时，您可能会发现项目符号列表很有用。ASP.NET 提供了一系列可用于显示列表的控件，但大多数这些控件需要大量干预才能以所需的方式显示列表。在某些控件中，您可能必须为项目定义模板，而在其他控件中，您则没有那种程度的灵活性。

在本章中，您将创建一个自定义控件，用于绑定数据列表，然后将其作为项目符号列表呈现在网页中。

**场景**



场景很简单。你可能想为简历列出最令人印象深刻的技能，或者为你的组织列出第四季度的财务亮点。或者，你也可以列出在商业网站上购买了当前浏览商品的客户还购买的前五件商品。在网页上列出数据和信息的各种可能场景是无穷无尽的。关键在于你希望如何展示这些信息。你是想手动输入 HTML，并使用标准的项目符号标签将列表中的每一项硬编码？另一方面，数据是否过于动态而无法以这种方式硬编码？你可能需要一个中继器控件，该控件需要定义一个模板，用于指定你希望如何显示用户提供的数据。

最省时的方法是创建一个自定义控件，它能轻松地良好展示数据——一次编码，随处使用。

**33**

**34**

第 3 章 ■ 可绑定的项目符号列表

**技术**

虽然这个特定的控件没有暴露任何特别先进的技术，但它将利用一些非常重要的面向对象（OO）编程概念。

此外，由于该控件应尽可能有用且灵活，我们需要确保它能绑定来自多种不同格式的数据。.NET Framework 为我们提供了几个可以保存数据列表的不同类：ArrayList、SortedList 和 Hashtable 是其中的几个例子。然而，所有这些类的共同点是它们都是集合类型。这意味着这些类中的每一个都实现了 IEnumerable 接口。

IEnumerable 接口作为所有特定类对象的契约。该控件能够处理的每个类都将实现此接口。这将使得用最少的代码接受许多不同类型的数据源变得非常容易。你将在控件实现时看到解决方案的实际应用。这个控件中除了对 IEnumerable 接口的良好使用之外，没有更复杂的东西。

**设计**

为了使该控件有用，它的设计方式使其与 .NET Framework 中的许多集合对象类型兼容。

当程序员第一次学习 OO 编程时，继承的强大功能常常被过分强调。然而，继承确实提供了跨相关对象的代码重用，而 OO 编程的功能性力量来自于其相关技术——多态性。虽然对 OO 编程的全面讨论远远超出了本书的范围，但我们应该详细说明多态性的力量如何提高项目符号列表控件的可用性和有效性。

*多态性*是一个 OO 编程概念，可以概括为对象根据其运行时类型采取行动的能力。例如，我们可以调用一个类的方法，只要该方法在某个基类（从 System.Object 向上）中得到支持，对该类的引用就不会关心它是什么特定类型的对象。

这种情况经常发生在使用继承的类或使用接口的对象模型中。我们将在控件中使用涉及接口的这种场景。如你所见，IEnumerable 接口在用于维护信息列表的各种 .NET 类中实现。请参见图 3-1 以帮助你理解（为保持图表简洁，仅列出了少数派生类）。

第 3 章 ■ 可绑定的项目符号列表

**35**

**图 3-1.** *一些实现 IEnumerable 的类* 在此图中，我们展示了两个类（ArrayList 和 SortedList）都实现了 ICollection 接口。ICollection 接口派生自 IEnumerable，因此任何实现 ICollection 的类也间接实现了 IEnumerable。这意味着每个类都必须有自己的 GetEnumerator() 方法实现，以及 ICollection 接口的方法和属性。在任何编写的代码中，我们都不必关心接收的是哪个类，因为我们知道每个类都必须为这些方法和属性中的每一个提供实现。这意味着你只需要在代码中指定一个类型为 IEnumerable 的参数或对象。

为了使控件易于理解，我们将公开一个名为 DataSource 的属性*。*所有可绑定的控件都有一个名为 DataSource 的属性。当存在此属性时，假定要绑定到此控件的数据作为对象传递给此 DataSource 属性。接下来，我们需要确保我们的控件尽可能有用。我们将通过将 DataSource 属性的数据类型设置为 IEnumerable 来实现这一点。使用此数据类型，该控件将能够绑定到实现 IEnumerable 接口的几个内在类型，如下所示：

• Hashtable

• SortedList

• ArrayList

**36**

第 3 章 ■ 可绑定的项目符号列表

• BitArray

• Queue

• Stack

• Array

除了此列表之外，我们的控件可以接受任何其他自定义类型，只要它直接或间接地实现了 IEnumerable 接口。此外，可以通过 DataSet 的 IListSource.GetList() 方法支持 DataSet。

IEnumerable 接口只包含一个方法：GetEnumerator。此方法返回一个实现 IEnumerator 接口的对象，该接口是通过其 MoveNext() 和 Reset() 方法以及 Current 属性支持对集合进行简单迭代的契约。这意味着，例如，实现 IEnumerable 的对象可以用作 For Each 循环中的对象。

到目前为止，这对我们的控件来说都很简单。我们将接收一个实现 IEnumerable 接口的对象，用于控件的 DataSource 属性。

然而，我们将在集合中访问以获取枚举器对象的 IEnumerable 接口也使用了多态性的概念，因为存在不同类型的枚举器对象。有基础枚举器以及继承自 IEnumerator 的 IDictionaryEnumerator。这允许 GetEnumerator() 方法返回一个基础枚举器对象或派生对象，在本例中是一个 IDictionaryEnumerator 对象。

这两者之间的区别在于，IDictionaryEnumerator 支持迭代那些支持键值对结构的集合对象，例如 Hashtable 和 SortedList。你将在“实现”部分看到我们如何处理每种类型的枚举器。

为了增强控件的设计时支持，以便用户能够尽快连接控件，我们将确保我们的控件设置其所有默认值，并在设计器中适当地绘制自身（对于使用某种形式 IDE 的开发人员）。该控件还允许为自定义项目符号指定一个图像字段。

为了简化这一点，我们将从属性浏览器向使用者提供 ImageURLEditor。

属性资源管理器中的许多属性都提供一个按钮来启动自定义用户界面，以使编辑属性更简单。一个例子是 Font 属性。

框架提供了几个内置的用户界面（UI）编辑器；在这种情况下，我们将使用 URL 编辑器，它将提供一个文件浏览器界面来定位要使用的图像文件。

第 3 章 ■ 可绑定的项目符号列表

**37**

**实现**



创建一个名为 `DataBindBulletList` 的新类，并将其作为 `Apress.Toolkit` 命名空间的一部分。首先，导入该类所需的所有命名空间。

**Imports System**

**Imports System.ComponentModel**

**Imports System.Web.UI**

**Imports System.Drawing.Design**

**Imports System.Web.UI.HTMLControls**

**Imports System.Web.UI.WebControls**

**Imports System.Web.UI.Design**

**Imports System.Collections**

你需要添加对 `System.Design.dll`、`System.Web.dll` 和 `System.Drawing.dll` 的引用才能使用这些命名空间。现在按如下方式定义该类：**Namespace Apress.Toolkit**

**<ToolboxData("<{0}: DataBindBulletList**

**runat=""server"" ColumnCount=""1"" DisplayOrientation=""Vertical""/>")>** **Public Class DataBindBulletList**

**Inherits WebControl**

**Implements INamingContainer**

这里我们定义了一个继承自 `WebControl` 的类。实现 `INamingContainer`——正如我们在第 2 章中看到的——可以确保为我们的控件分配一个唯一的名称。

现在，请记住，在“设计”部分我们提到过有两种类型的枚举器：`IEnumerator` 和 `IDictionaryEnumerator`。我们希望能够在不多次重复代码的情况下处理这两种枚举器，因此在接下来的代码片段中，我们定义了一个新的子类 `GenericEnumerator`，它将在构造时接受两种类型的枚举器作为包装器，同时表现得像一个标准的 `IEnumerator` 对象。这意味着控件无需关心它正在处理哪种枚举器。

**Private Class GenericEnumerator**

**Implements IEnumerator**

**Private _enumerator As IEnumerator**

**Private sync As New Object()**

该类实现了 `IEnumerator`，其中包含一个相同类型的私有字段，用于保存包装的枚举器实例（在构造时提供），以及一个用于线程同步的对象。

**38**

第 3 章 ■ 可绑定项目符号列表

以下是针对 `IDictionaryEnumerator` 对象的构造函数重载：

**Sub New(enumerator As IDictionaryEnumerator)**

**Dim newCollection As New ArrayList()**

**While enumerator.MoveNext()**

**newCollection.Add(enumerator.Value)**

**End While**

**Me._enumerator = newCollection.GetEnumerator()**

**End Sub**

这会创建一个新的 `ArrayList` 对象，并将 `IDictionaryEnumerator` 中的值放入其中（丢弃键）。当 `MoveNext()` 返回 `True` 时，它会将当前的 `enumerator.Value` 添加到 `ArrayList` 中。然后，它在 `ArrayList` 上调用 `GetEnumerator()`，并将返回的 `IEnumerator` 对象存储到私有字段 `_enumerator` 中。第二个重载无需解释。

**Sub New(enumerator As IEnumerator)**

**Me._enumerator = enumerator**

**End Sub**

现在，我们准备定义 `IEnumerator` 对象所需的属性和方法。这些也大多很直接。

**Public ReadOnly Property Current As Object _**

**Implements IEnumerator.Current**

**Get**

**SyncLock sync**

**Return _enumerator.Current**

**End SyncLock**

**End Get**

**End Property**

该属性实现了 `IEnumerator.Current`，并使用了一个 `SyncLock` 语句。

任何其他引用同一对象（`sync`）的 `SyncLock` 语句中的代码都不能同时执行。它必须等待第一个代码块执行完毕。这使得枚举器是线程安全的，例如，一个调用不能在另一个调用正在调用 `Current` 的同时调用 `MoveNext()`。这些方法以类似的方式编码，如下所示：

**Public Function MoveNext() As Boolean _**

**Implements IEnumerator.MoveNext**

**SyncLock sync**

**Return _enumerator.MoveNext()**

第 3 章 ■ 可绑定项目符号列表

**39**

**End SyncLock**

**End Function**

**Public Sub Reset() Implements IEnumerator.Reset**

**SyncLock sync**

**_enumerator.Reset()**

**End SyncLock**

**End Sub**

**End Class**

该对象的方法和属性现在是线程安全的，这在某些类型的应用程序中可能很有用。现在我们可以描述控件的其余部分了。



为了增强控件的可定制性，我们将公开一些属性供使用者访问。当然，我们需要在回传过程中保持这些属性的状态，因此它们的实现将包括从 ViewState 存储和检索；以下是 ImageForBullet 属性的样子：

**Public Property ImageForBullet As String**

**Get**

**Dim obj as Object**

**Obj = Me.ViewState ("ImageForBullet")**

**If (Not obj is Nothing) Then**

**Return CType (obj,String)**

**End If**

**Return String.Empty**

**End Get**

**Set(ByVal value As String)**

**Me.ViewState ("ImageForBullet") = value**

**Me.ChildControlsCreated = False**

**End Set**

**End Property**

在 Get 访问器中，我们首先检查 ViewState 中是否先前存储了该属性的值。如果找到了，就直接返回它，否则返回该属性类型的默认值：本例中为 String.Empty。Set 访问器更简单，只需将接收到的值存入 ViewState。

我们重写的第一个方法是 CreateChildControls()。在此方法中，我们将创建子控件，这些控件的渲染将构成主用户界面。我们的方法包括渲染一个 HTML 表格，其行数和列数取决于用户指定的项目符号数量和列数。这个方法很重要，因为大部分处理都将在此进行。每当控件的状态发生变化时，都应调用此方法，以便子控件能够重新创建自身以显示新的变化。

**40**

第 3 章 ■ 可绑定的项目符号列表

**Protected Overrides Sub CreateChildControls()**

**Controls.Clear()**

请注意，如第 1 章所述，我们在 CreateChildControls 中做的第一件事是清除可能存在的任何先前子控件。然后，我们声明变量来保存所需的 HtmlTable 对象。

**Dim _htmltable As New HtmlTable()**

**Dim tr As HtmlTableRow**

**Dim tc As HtmlTableCell**

**Dim Counter As Integer**

**Dim ColumnCounter As Integer**

变量名应该是不言自明的。接下来，我们尝试获取当前应渲染的项目符号。

**'如果有要显示的项目符号**

**If Not (Bullets = Nothing) Then**

**'通过使用 '^' 作为分隔符拆分原始字符串来获取它们**

**items = Bullets.Split(sep)**

**Else**

**'在运行时，控件将不产生输出**

**If Not (Me.Context Is Nothing) Then**

**Return**

**'在设计时，获取一组设计时的项目符号**

**Else**

**items = GetDesignTimeItems()**

**End If**

**End If**

如果没有要显示的项目符号，我们会检查控件是否在运行时运行，如果是，则直接返回，不创建任何子控件；相反，如果我们检测到控件在设计时运行，则调用 GetDesignTimeBullets 方法，该方法返回一组设计时的项目符号。

Bullets 是一个 String 类型的私有属性（仅供控件内部使用），它持久化存储在 ViewState 中，用于保存要渲染的项目符号列表。所有项目符号都存储在一个字符串中，因此我们使用分隔符字符（^）来分隔它们。但既然这是一个私有属性，你该如何设置要显示的项目符号呢？

你可以使用 DataSource 属性，将任何实现了 IEnumerable 接口的类型赋值给它。

由于我们的控件重写了 OnDataBinding 方法，它有机会在数据绑定时收到通知。当数据绑定时，它将遍历 DataSource 属性中提供的数据，并创建包含所有项目符号的自定义字符串。这就是

第 3 章 ■ 可绑定的项目符号列表

**41**

我们的 GenericEnumerator 登场的地方：它允许我们枚举数据源，而无需关心它可能实现的特定枚举器类型。

**Protected Overrides Sub OnDataBinding(ByVal e As EventArgs)** **Dim Enumerator As IEnumerator = _**

**New GenericEnumerator(_DataSource.GetEnumerator())**

**Dim items() As String**

**While Enumerator.MoveNext()**

**items = items + CType(Enumerator.Current, String) + "^"**

**End While**

让我们继续创建子控件的代码。

**If Me.ColumnCount = 1 Then**

**If Me.DisplayOrientation = _**

**DisplayOrientationType.Horizontal Then**

**tr = New HtmlTableRow**

**Dim c As Integer**

**For c = 0 To items.Length - 1**

**tc = BuildTableCell(items(c))**

**tr.Controls.Add(tc)**

**Next**

**_htmltable.Rows.Add(tr)**

如果 ColumnCount 为 1，并且方向为 Horizontal，则代码在 For 循环中遍历每个项目符号。

如果方向为 Vertical，则会有多行，但只有一列。

**Else**

**Dim c As Integer**

**For c = 0 To items.Length - 1**

**tr = New HtmlTableRow**

**tc = BuildTableCell(items(c))**

**tr.Cells.Add(tc)**

**_htmltable.Rows.Add(tr)**

**Next**

**End If**

前面的代码很直接。现在，如果 ColumnCount 大于 1，我们将忽略 Display Orientation 属性，并按如下方式显示表格：

**42**

第 3 章 ■ 可绑定的项目符号列表

**Else**

**Dim Enumerator As IEnumerator = items.GetEnumerator()**

**For Counter = 0 To CInt(items.Length / ColumnCount)**

**tr = New HtmlTableRow**

**For ColumnCounter = 1 To ColumnCount**

**If Enumerator.MoveNext() Then**

**tc = BuildTableCell(Enumerator.Current.ToString())**

**tr.Cells.Add(tc)**

**Else**

**Exit For**

**End If**

**Next**

**If tr.Cells.Count > 0 Then _htmltable.Rows.Add(tr)**

**Next**

**End If**

我们首先为保存要渲染的项目符号的 items 数组获取一个枚举器。然后定义一个 For 循环，其迭代次数等于要渲染的项目数除以三（小数部分向零截断/舍入）再加一。创建新行后，我们还有另一个 For 循环，它迭代指定的列数。在这个内部 For 循环中，只要 MoveNext() 返回 True，就创建并添加一个新单元格到该行。如果它返回 False，则代码退出内部 For 循环。如果先前创建的行有任何单元格，则将其添加到表格中。

如果枚举器成员的数量恰好是列数的整数倍，这可以防止创建空白行。

现在，我们可以通过将 HtmlTable 添加到控件的控件集合中（应该只有一个控件）来完成该方法。

**Controls.Add(_htmltable)**

**End Sub**

前面的方法包含了此控件的大部分处理逻辑。你现在将看到辅助方法的代码，该方法用于构建表格单元格。

**Private Function BuildTableCell(ByVal text As String) _**

**As HtmlTableCell**

**Dim listTag As String**

**If Not Me.ImageForBullet = String.Empty Then**

**listTag = "<ul><li style='list-style-image:url(" & _**

**Me.ImageForBullet & ");'>"**

**Else**

**listTag = "<ul><li>"**

**End If**

第 3 章 ■ 可绑定的项目符号列表

**43**

**Dim tc As HtmlTableCell = New HtmlTableCell()**

**tc.NoWrap = True**

**Dim cellLabel As Label = New Label()**

**cellLabel.ForeColor = MyBase.ForeColor**

**cellLabel.Text = listTag & (text & "</li></ul>")** **tc.Controls.Add(cellLabel)**

**Return tc**

**End Function**

这是一个简单的例程。此方法接受传入控件的集合中的一个项的值，并构建一个表格单元格，该单元格被添加到基础的 HtmlTable 控件中。它会检查是否设置了 ImageForBullet，以及是否指定了自定义项目符号。如果是，它会修改 `<li>` 标签，以包含用于自定义项目符号图像的层叠样式表 (CSS) 样式标签。此样式属性允许控件使用自定义图像作为项目符号，而不是默认图像。

一旦控件知道要使用哪个 `<li>` 标签，它就会构建一个 Label 控件来显示文本。



Label 控件使得将基础 WebControls 属性应用于文本变得更加容易。在此例中，我们只关心 ForeColor 属性；然而，我们可以轻松地应用任何我们认为合适的属性。该方法随后将标签添加到表格单元格的 Controls 集合中，并将该表格单元格返回给调用方，在那里它将被添加到 HtmlTableRow 的集合中，进而添加到 HtmlTable 的 Rows 集合中。

至此，该控件已处于可工作状态。实现功能的所有代码都已就位，我们现在可以编译它并开始使用。然而，还有一件事应该做。这不会影响控件的行为，但可以使开发人员更容易使用该控件。我们现在将添加一些设计时支持，以便无需输入太多代码即可配置控件。在本节结束时，控件唯一需要编码的方面就是数据源的设置。

属性上添加了特性（Attributes）。这些特性定义了特定的设计时行为。有大量可用的特性。关于每个特性的说明，请查阅 MSDN 文档。我们只关心那些对我们有帮助的几个特性。使用以下代码修改属性声明：

**<Category("ApressToolkit"), _**

**Description("虚拟目录中用于项目符号的图像文件的相对路径。"), _**

**Editor(GetType(System.Web.UI.Design.ImageUrlEditor), _**

**GetType(UITypeEditor))> _**

**Public Property ImageForBullet() As String**

**Get**

**Dim obj As Object**

**obj = Me.ViewState("ImageForBullet")**

**44**

第 3 章 ■ 可绑定项目符号列表

**If (Not obj Is Nothing) Then**

**Return CType(obj, String)**

**End If**

**Return String.Empty**

**End Get**

**Set(ByVal value As String)**

**Me.ViewState("ImageForBullet") = value**

**Me.ChildControlsCreated = False**

**Me.EnsureChildControls()**

**End Set**

**End Property**

**<Category("ApressToolkit"), _**

**Description("要在列表中显示的数据源。")> _**

**Public Property DataSource() As IEnumerable**

**Get**

**Return _DataSource**

**End Get**

**Set(ByVal value As IEnumerable)**

**_DataSource = value**

**Me.ChildControlsCreated = False**

**Me.EnsureChildControls()**

**End Set**

**End Property**

**<Category("ApressToolkit"), _**

**Description("指定列表是水平显示还是垂直显示。")>_**

**Public Property DisplayOrientation() As DisplayOrientationType** **Get**

**Dim obj As Object = ViewState.Item("DisplayOrientation")** **If Not (obj Is Nothing) Then**

**Return CType(obj, DisplayOrientationType)**

**Else**

**Return DisplayOrientationType.Vertical**

**End If**

**End Get**

**Set(ByVal value As DisplayOrientationType)**

**ViewState.Item("DisplayOrientation") = value** **Me.ChildControlsCreated = False**

**Me.EnsureChildControls()**

**End Set**

**End Property**

第 3 章 ■ 可绑定项目符号列表

**45**

**<Category("ApressToolkit"), _**

**Description("要在列表中显示的列数。")> _**

**Public Property ColumnCount() As Integer**

**Get**

**Dim obj As Object = ViewState.Item("ColumnCount")** **If Not (obj Is Nothing) Then**

**Return CType(obj, Integer)**

**Else**

**Return 1**

**End If**

**End Get**

**Set(ByVal value As Integer)**

**If value < 1 Then**

**Throw New ArgumentException("值必须为 1 或更大")** **End If**

**ViewState.Item("ColumnCount") = value**

**Me.ChildControlsCreated = False**

**Me.EnsureChildControls()**

**End Set**

**End Property**

在每个属性的 Set 方法中，我们添加了代码以确保控件重新绘制自身。这将为开发人员在设计器中提供即时的可视化反馈，因为他们可以在可用的属性查看器中更改控件的属性。

为了更好地组织属性查看器上的属性，我们指定了一个类别。在此例中，我们的所有属性都列在属性查看器的 ApressToolkit 类别下。我们还添加了描述，以便开发人员可以选择属性并查看关于其用途的简要说明。

另一个值得关注的特性是 ImageForBullet 属性上的 Editor。此特性允许我们定义一个与属性对应的属性编辑器用户界面。这会在 Visual Studio .NET 的属性窗口中为该属性生成一个省略号按钮。虽然可以为控件创建自定义编辑器，但我们可以使用框架已提供的编辑器。在此例中，我们指定了一个 ImageURLEditor。这将使开发人员更容易指向并单击图像文件，然后只需单击“确定”即可应用 URL。此用户界面很常见，看起来如图 3-2 所示。

![Image 10](img/index-61_1.png)

![Image 11](img/index-61_2.png)

**46**

第 3 章 ■ 可绑定项目符号列表

**图 3-2.** *内置的* ImageURLEditor

现在，该控件功能齐全且易于使用。将控件编译成程序集，就可以看到可绑定项目符号列表的实际运行效果了。

**演示**

一旦我们编译了控件，将其添加到工具箱，并将其拖放到设计器上，它应该看起来如图 3-3 所示。

**图 3-3.** 垂直 *设计时视图*

![Image 12](img/index-62_1.png)

![Image 13](img/index-62_2.png)

第 3 章 ■ 可绑定项目符号列表

**47**

如果数据源为空，CreateChildControls() 方法中的代码会生成此默认项目符号列表。通过这样做，我们能够在设计时提供可视化反馈，让开发人员了解控件在运行时进行数据绑定并呈现给客户端后的外观。

现在，更改属性设置，并观察控件在设计时的外观变化。

图 3-4 显示了 DisplayOrientation 设置为 Horizontal 的控件。

**图 3-4.** 水平 *设计时视图*

此外，如果我们将列数更改为三，我们会看到控件动态变化为图 3-5 所示的样子。

**图 3-5.** *设置了两列的垂直设计时视图* 让我们在运行时再看一下我们的控件。你需要在 Page_Load 事件中添加一些代码来设置数据源。对于此示例，让我们使用自定义项目符号属性。在属性资源管理器中将 ImageForBullet 属性设置为 OvalBullet.jpg，并添加以下代码：

**Private Sub Page_Load(ByVal sender As System.Object, _**

**ByVal e As System.EventArgs) Handles MyBase.Load**

**If Not IsPostBack Then**

**Dim source As New ArrayList()**

![Image 14](img/index-63_1.png)

**48**

第 3 章 ■ 可绑定项目符号列表

**source.Add("更高的薪水")**

**source.Add("更短的工作时间")**

**source.Add("更长的假期")**

**DataBindBulletList1.DataSource = source**

**DataBindBulletList1.DataBind()**

**End If**

**End Sub**

你可以使用前面列出的任何集合对象来尝试此操作。如果你运行该项目并在项目符号列表前添加一个标题，你将得到一个看起来像图 3-6 的页面。

**图 3-6.** *我们的* DataBindBulletList *控件的运行时视图* **局限性**

我们的控件不允许用户为每个列表项设置不同的样式。这是一种“全有或全无”的情况，列表中的每个项目都获得与其他列表项相同的属性和样式。此外，该列表仅限于以列和行的表格格式显示数据，没有特殊的显示能力。虽然我们可以传入一个表格集合，但当前的实现并不便于绑定到数据表中的字段。我们所能做的仅限于列出集合中表格的名称。

第 3 章 ■ 可绑定项目符号列表

**49**

**扩展**

已实现的控件为可扩展性或功能提供了一些有用的可能性。



这个简单的控件解决了一个简单的问题，但确实为开发者在显示列表时节省了大量时间。为了扩展该控件的功能，它可以提供一个自定义项目符号属性，让开发者能够选择不同的符号样式，就像 Microsoft Word 中提供的那样。这可以通过一个自定义的 `UIEditor` 类来实现，该类会显示项目符号样式，以便开发者直观地预览每种样式的效果。作为另一种选择，该控件可以公开一个用于 CSS `list-style-type` 的枚举，例如 `disc`、`circles` 等。此外，该控件还可以为数据项公开多种文本格式属性。同时，它还可以提供显示图片项目符号列表的功能。在构建自定义控件时，想象力才是唯一的限制因素。当我们习惯于通过 ADO.NET 将数据绑定控件轻松绑定到后端数据存储（如 SQL Server）时，这将是一个便捷的扩展。还可以公开 `DataValueField` 和 `DataTextField` 等附加属性，以指示应将表中的哪个字段输出到列表中。

第 4 章

■ ■ ■

数据导航器

**在**当今的业务应用程序中，我们通常能够通过全面的用户界面来导航和操作数据集。用户界面通常为数据库中表的每个相关元素提供一个数据输入字段。例如，在处理公司数据库中的员工记录时，我们可能会提供编辑和更新信息（如员工姓名或员工出生日期）所需的所有字段。此外，我们还可以通过使用提供“下一条记录”或“上一条记录”功能的按钮来滚动浏览记录，并能够应用所做的任何更改。

在 Windows 应用程序中，这种功能通常很容易实现（例如，可绑定表单）。在 ASP.NET 中，我们拥有丰富的可绑定控件，例如 DataGrid 和 Repeater。然而，Repeater 不可编辑，而 DataGrid 在编辑数据的程度上也存在限制。我们将在下一节中探讨这些限制，并解释如何使用自定义控件来实现那些使用 ASP.NET 提供的标准数据绑定控件难以（甚至不可能）实现的功能。

**场景**

此控件的需求是提供滚动和更新给定 DataSet 的功能。我们需要控件具有良好的封装性，以确保其可重用性。

此外，控件必须具有高度的动态性，以处理 DataSet 中不同类型和数量的数据（例如列的数量及其数据类型）。

通过此控件，我们将能够以用户友好的方式导航数据集，同时支持更新、删除、添加，当然还包括取消待定的修改。

让我们回顾一下构建控件所需的技术。

**51**

**52**

第 4 章 ■ 数据导航器

**技术**

当通过互联网等媒介处理数据时，我们立即面临维护对象状态的挑战。通常，Web 应用程序中对象的生命周期非常短暂。我们使用的对象在客户端看到其请求的信息之前，就已经被创建、使用和销毁。这个概念对于我们即将创建的控件尤为重要。我们需要为我们在用户界面中提供的每个按钮的每次点击，维护传入控件的数据状态。

该控件必须精确地知道要显示哪一条记录、有多少条记录可用，并且能够保留对数据所做的任何更改，直到按下“保存”按钮。我们将看到 ASP.NET 如何为我们提供工具来相当轻松地完成此任务。

**设计**

我们的控件将完全由 ASP.NET 已提供的控件构建而成。



框架，因为这将使其渲染和管理变得更加简单。我们将能够利用这些控件提供的接口，而无需为了实现它们已具备的某些简单功能而重新发明轮子。

此外，所有用于维护其值状态的逻辑都已内置于原生控件中。

我们只需要关注维护 DataSet 本身的状态以及我们在控件中提供的任何其他属性。

我们还将利用 ADO.NET 提供的数据访问技术。我们将接受一个包含一个 DataTable 的 DataSet，然后遍历该 DataTable 的列来生成我们的用户界面。

网页中最常用的对象布局基本元素是表格。它非常易于使用，并且有助于提供一个简单、易用的界面。毋庸置疑，我们将利用此元素作为我们控件的基础。该控件将根据接收到的数据动态构建 HTML 表格。

为了使我们的控件具有通用性，我们必须在控件接收到数据后，在运行时构建并向表格中添加控件，因为那时我们才知道表格应该有多少行。在我们的设计中，表格将始终包含两列。第一列将保存 DataColumn 的名称，第二列将显示其值。

**实现**

现在我们已经完成了对 DataNavigator 控件背后原理和设计的讨论，可以进入有趣的部分并开始编写代码了。让我们启动我们最喜欢的用于处理 ASP.NET 的编辑器。我们需要将以下命名空间导入到我们的 .vb 文件中：

第 4 章 ■ DATA NAVIGATOR

**53**

**Imports System**

**Imports System.ComponentModel**

**Imports System.Web.UI**

**Imports System.Web.UI.HtmlControls**

**Imports System.Web.UI.WebControls**

**Imports System.Data.SqlClient**

**Imports System.Data**

我们将使用原生控件，例如文本框，并将它们添加到 HTML 表格中以实现正确对齐，我们还将使用 System.Web.UI.HtmlControls 和 System.Web.UI.WebControls 命名空间提供给我们的其他类。我们所需的所有 ADO.NET 功能都通过 System.Data 和 System.Data.SqlClient 命名空间提供。我们将使用 System.ComponentModel 命名空间中的一个特定类，稍后会对此进行解释。

一旦声明了我们需要的命名空间，我们就可以提供类定义了。

**<ToolboxData("<{0}:DataNavigator runat=server></{0}:DataNavigator>")> _**

**Public Class DataNavigator**

**Inherits System.Web.UI.WebControls.WebControl**

**Implements INamingContainer**

我们为类应用了一个属性。正如你可能从第 1 章中回忆的那样，这个名为 ToolboxData 的属性将提供当控件实例被拖放到 Web 窗体或用户控件上时应使用的默认标记。

接下来，我们将定义类的成员；将以下声明添加到类中：

**Private WithEvents PreviousButton As Button**

**Private WithEvents NextButton As Button**

**Private WithEvents SaveButton As Button**

**Private WithEvents CancelButton As Button**

前四个声明将为将显示给用户的四个按钮提供引用。然后，我们将定义两个将备份到 ViewState 中的属性：DataSet 和 CurrentIndex；每个属性都将使用我们在第 1 章中看到的 ViewState 模式进行编码。

**Public Property CurrentIndex As Integer**

**Get**

**Dim obj as Object**

**Obj = Me.ViewState ("CurrentIndex")**

**54**

第 4 章 ■ DATA NAVIGATOR

**If (Not obj is Nothing) Then**

**Return CType (obj,Integer)**

**End If**

**Return 0**

**End Get**

**Set(ByVal value As Integer)**

**Me.ViewState ("CurrentIndex") = value**

**End Set**

**End Property**

随着我们继续深入，这些属性的用途将变得更加明显。



DataSource 接受一个包含 DataTable 的 DataSet，该 DataTable 中存储了我们想要导航的数据，而 CurrentIndex 则用于跟踪当前在表中的位置（记录）。

此外，我们的类还将使用一些内部实用方法。`SetDataTableValues()` 方法用于在每次点击 UI 上的按钮时，将 UI 中的数据保存到我们的 DataTable 中。该方法实现如下：

**Private Sub SetDataTableValues()**

**Dim htmltable As htmltable = CType(Controls(0), htmltable)** **Dim tr As HtmlTableRow**

**Dim datacol As DataColumn**

**Dim colidx As Integer = 0**

**For Each tr In htmltable.Rows**

**datacol = DataSource.Tables(0).Columns(colidx)**

**Dim coltype As Type = DataSource.Tables(0).Columns(colidx).DataType** **If (coltype Is GetType(Boolean)) Then**

**DataSource.Tables(0).Rows(CurrentIndex)( colidx) = _**

**Math.Abs(CType(CType(tr.Cells(1).Controls(0), _**

**CheckBox).Checked, Integer))**

**ElseIf (coltype Is GetType(DateTime)) Then**

**DataSource.Tables(0).Rows(CurrentIndex)( colidx) = _**

**CType(tr.Cells(1).Controls(0), Calendar).SelectedDate**

**Else**

**DataSource.Tables(0).Rows(CurrentIndex)( colidx) = _**

**CType(tr.Cells(1).Controls(0), TextBox).Text**

**End If**

**colidx = colidx + 1**

**Next**

**End Sub**

第 4 章 ■ 数据导航器

**55**

在此方法中，我们遍历已渲染的 HtmlTable 的行。我们根据列的索引提取数据列，并从与该列对应的控件中设置该列的值。我们还需要在此处检查列的数据类型，以确定应将哪种类型的控件插入到相应的单元格中。我们可能遇到的 SQL 数据类型包括位字段（布尔型）和字符字段，例如 varchar 或 nvarchar（字符串）。

我们将提供的下一个内部实用函数是 `GetControl()` 方法，该方法用于确定列的数据类型并返回相应类型的控件。将以下代码输入到您的类中： **Private Function GetControl(ByVal Index As Integer) As WebControl** **Dim colType As Type = DataSource.Tables(0).Columns(Index).DataType** **If (colType Is GetType(Boolean)) Then**

**Dim chkBox As CheckBox = New CheckBox**

**chkBox.Checked = _**

**CType(DataSource.Tables(0).Rows(CurrentIndex) _**

**(DataSource.Tables(0).Columns(Index)), Boolean)**

**chkBox.ApplyStyle(ControlStyle)**

**Return chkBox**

**ElseIf (colType Is GetType(Decimal) Or colType Is GetType(Double) _**

**Or colType Is GetType(Int16) Or colType Is GetType(Int32) _**

**Or colType Is GetType(Int64) Or colType Is GetType(Single) _**

**Or colType Is GetType(UInt16) Or colType Is GetType(UInt32) _**

**Or colType Is GetType(UInt64) Or colType Is GetType(Char) _**

**Or colType Is GetType(String)) Then**

**Dim txtBox As TextBox = New TextBox**

**If (DataSource.Tables(0).Columns(Index).MaxLength <> -1) Then** **txtBox.MaxLength = DataSource.Tables(0).Columns(Index).MaxLength** **End If**

**txtBox.Text = _**

**DataSource.Tables(0).Rows(CurrentIndex) _**

**(DataSource.Tables(0).Columns(Index)).ToString()**

**txtBox.ApplyStyle(ControlStyle)**

**Return txtBox**

**Else**

**'此时我们处理的是不支持的类型**

**'添加代码以返回此类类型的控件**

**End If**

**End Function**

**56**

第 4 章 ■ 数据导航器

在此方法中，给定一个列索引，我们根据我们支持的类型检查其类型，并返回一个适当的控件：对于数值和字符串类型返回 TextBox，对于布尔类型返回 CheckBox。请注意，您可以通过扩展前面的代码轻松添加对其他不同类型的支持；例如，您可以为 DateTime 类型返回一个 Calendar 控件。

现在我们已经有了实用方法，让我们开始添加将创建所有控件的代码。正如我们从第 1 章中学到的，实现此目的的正确方法是基类提供的 `CreateChildControls()` 方法。首先，按如下方式定义该方法：

**Protected Overrides Sub CreateChildControls()**

现在我们已经有了方法签名，开始添加代码以获取对 DataTable 的引用。

**If DataSource.Tables(0) Is Nothing Then**

**Return**

**End If**

**If DataSource.Tables(0).Rows.Count = 0 Then**

**Return**

**End If**

在这段代码中，我们通过使用 Rows 集合的 Count 属性，确保 DataSet 确实包含一个 DataTable，并且该表中确实存在数据。

现在我们知道有一些数据可以处理，我们可以开始添加必要的代码来创建所有子控件，这些子控件将构成我们的数据导航 UI。

请记住，在开始添加子控件之前，我们应该始终确保 Controls 集合为空，如下所示：

**Controls.Clear()**

接下来，我们将创建一个 HtmlTable、HtmlTableCell 和 HtmlTableRow。使用这些对象，我们将遍历 DataTable 的列，并将适当的控件添加到 HtmlTable。添加以下代码：

**Dim htmltable As HtmlControls.HtmlTable = _**

**New HtmlControls.HtmlTable()**

**Dim tr As HtmlTableRow**

**Dim tc As HtmlTableCell**

**Dim WebControl As WebControl**

**Dim ColumnCounter As Integer**

第 4 章 ■ 数据导航器

**57**

**For ColumnCounter = 0 To DataSource.Tables(0).Columns.Count - 1**

**tr = New HtmlTableRow**

**htmltable.Rows.Add(tr)**

**tc = New HtmlTableCell**

**tc.InnerHtml = _**

**DataSource.Tables(0).Columns(ColumnCounter).ColumnName** **tr.Cells.Add(tc)**

**tc = New HtmlTableCell**

**tr.Cells.Add(tc)**

**WebControl = GetControl(ColumnCounter)**

**tc.Controls.Add(WebControl)**

**Next**

**Controls.Add(htmltable)**

在这段代码中，我们实例化 HtmlTable，它将包含显示 DataTable 数据所需的所有控件。对于 DataTable 中的每一列，我们实例化一个 HtmlTableRow 和两个 HtmlTableCell 对象。我们将列的名称作为文本添加到第一个表格单元格，并将用于显示该列数据的控件添加到第二个表格单元格。这两个单元格都被添加到 HtmlTableRow，最后，HtmlTableRow 被添加到 HtmlTable。我们将使用一个新的 HtmlTable 来容纳四个按钮，并为该表的一行添加四个单元格。现在让我们来做这件事。

**htmltable = New HtmlTable()**

**tr = New HtmlTableRow()**

**tc = New HtmlTableCell()**

**htmltable.Rows.Add(tr)**

我们只声明一个 HtmlTableCell，因为我们在每个按钮之后都会“刷新”该实例。现在，我们将添加代码来创建按钮并将它们添加到 HtmlTable。

**PreviousButton = New Button()**

**With PreviousButton**

**.Text = "Previous"**

**.ApplyStyle(ControlStyle)**

**.CommandArgument = CurrentIndex**

**End With**

**tc.Controls.Add(PreviousButton)**

**tr.Cells.Add(tc)**

**58**

第 4 章 ■ 数据导航器

**tc = New HtmlTableCell()**

**NextButton = New Button()**

**With NextButton**

**.Text = "Next"**

**.ApplyStyle(ControlStyle)**

**.CommandArgument = CurrentIndex**

**End With**

**tc.Controls.Add(NextButton)**

**tr.Cells.Add(tc)**

**tc = New HtmlTableCell()**

**CancelButton = New Button()**

**With CancelButton**

**.Text = "Cancel"**

**.ApplyStyle(ControlStyle)**

**.CommandArgument = CurrentIndex**

**.Attributes.Add("onclick", _**

**"window.returnValue=window.confirm" + _**

**"('Are you sure you want to cancel?');" + _**

**"alert(window.returnValue);void(0);")**

**End With**

**tc.Controls.Add(CancelButton)**

**tr.Cells.Add(tc)**

**tc = New HtmlTableCell()**

**SaveButton = New Button()**

**With SaveButton**

**.Text = "Save"**

**.ApplyStyle(ControlStyle)**

**.CommandArgument = CurrentIndex**

**End With**

**tc.Controls.Add(SaveButton)**

**tr.Cells.Add(tc)**

**Controls.Add(htmltable)**

**End Sub**

第 4 章 ■ 数据导航器

**59**



这段代码中唯一可能需要进一步解释的部分是“取消”按钮的 `Attributes.Add()` 方法以及每个按钮的 `CommandArgument` 属性。`Attributes.Add()` 方法允许我们为按钮添加客户端属性。在本例中，我们将使用 JavaScript 在允许用户取消可能已完成的大量工作之前，提示客户端进行确认。如果我们直接让用户抹去数小时的工作而不进行任何确认，他们可能会非常生气。

`CommandArgument` 属性由 `Button` 类提供，用于向事件处理程序传递自定义数据。在本例中，我们将使用此属性传递当前正在处理的数据的 `CurrentIndex`。接下来，让我们检查一下需要为这四个按钮实现的事件处理程序。

我们的控件界面将提供四个用于数据导航的按钮：“上一页”和“下一页”按钮，允许用户在记录间前后迭代；“取消”按钮，用于撤销对数据所做的任何更改；以及“保存”按钮，允许用户将更改提交到数据存储。

我们的控件需要一种方式来接收客户端计算机上点击这些按钮时的消息。同时，我们也希望让类的使用者有机会处理按钮的点击事件，因为他们可能想要覆盖我们的事件处理程序并提供自己的实现。为了提供这种能力，我们必须定义自己的事件，用于将按钮点击事件传播给客户端。在类的顶部附近添加以下代码行：

**Public Event ButtonClick(ByVal sender As Object, _**

**ByVal e As DataNavigatorButtonEventArgs)**

Private WithEvents PreviousButton As Button

Private WithEvents NextButton As Button

Private WithEvents SaveButton As Button

Private WithEvents CancelButton As Button

您可能会注意到，在事件处理程序的签名中，我们引用了一个名为 `DataNavigatorButtonEventArgs` 的类。这是一个我们稍后将创建的自定义类。

在实现四个按钮的事件处理程序之后，我们将详细查看其实现。

现在让我们添加这段代码。首先是“上一页”按钮：

**Private Sub PreviousButton_Click(ByVal sender As Object, _**

**ByVal e As System.EventArgs) Handles PreviousButton.Click** **If PreviousButton.CommandArgument <= 0 Then**

**Return**

**End If**

**60**

第 4 章 ■ 数据导航器

**Dim ButtonEventArgs As New DataNavigatorButtonEventArgs(DataSource, _**

**DataNavigatorButtonEventArgs.ButtonType.PrevButton)**

**RaiseEvent ButtonClick(Me, ButtonEventArgs)**

**If Not ButtonEventArgs.Cancel Then**

**SetDataTableValues()**

**CurrentIndex -= 1**

**MyBase.ChildControlsCreated = False**

**End If**

**End Sub**

在此事件处理程序中，首先获取对 `DataTable` 的引用。然后，确保我们尚未到达第一条记录。如果已到达第一条记录，则直接退出方法，并将第一条记录的数据留给客户端。否则，继续执行事件处理程序。首先，实例化一个 `ButtonEventArgs` 对象，因为这是自定义事件期望接收的参数，然后触发自定义事件。

完成客户端想要处理的任何操作后，我们可以继续检查事件是否被客户端取消（稍后将详细介绍）。如果事件未被取消，则递减 `CurrentIndex`，并告知基类 `ChildControlsCreated` 为 `False`，以便下次需要时调用 `CreateChildControls()` 方法，将上一条记录的数据放入字段中。

“下一页”按钮的代码看起来类似，只是我们检查是否尚未到达最后一条记录；如果未到达，则继续并递增 `CurrentIndex`。

接下来，我们需要处理“保存”按钮的事件，这很简单；我们只需将 `DataSet` 传递给控件的使用者。他们将负责提取 `DataSet` 并将其保存到数据存储。他们将通过 `DataNavigatorButtonEventArgs` 对象接收 `DataSet`。如果此事件未被使用者取消，我们将接受 `DataSet` 对象上的更改。

通过让使用者介入处理过程，我们允许他们在更改提交之前对数据应用任何自定义业务规则或逻辑。虽然他们必须将更改写入数据库，但可以避免重新查询数据库以刷新数据。我们通过在处理按钮被按下的时间点提交更改来处理这一点。将以下事件处理程序添加到类中：**Private Sub SaveButton_Click(ByVal sender As Object, _**

**ByVal e As System.EventArgs) Handles SaveButton.Click**

**Dim ButtonClickEventArgs As New _**

**DataNavigatorButtonEventArgs(DataSource, _**

**DataNavigatorButtonEventArgs.ButtonType.SaveButton)**

**SetDataTableValues()**

**RaiseEvent ButtonClick(Me, ButtonClickEventArgs)**

第 4 章 ■ 数据导航器

**61**

**If Not ButtonClickEventArgs.Cancel Then**

**DataSet.AcceptChanges()**

**End If**

**End Sub**

对于“保存”按钮，我们需要在触发事件之前调用实用方法设置 `DataTable` 字段。这是为了确保在使用者决定将数据保存到表时，他们能获取到最新的值。

“取消”按钮的事件处理程序也相对简单。

**Private Sub CancelButton_Click(ByVal sender As Object, _**

**ByVal e As System.EventArgs) Handles CancelButton.Click** **DataSet.RejectChanges()**

**MyBase.ChildControlsCreated = False**

**RaiseEvent ButtonClick(Me, _**

**New DataNavigatorButtonEventArgs(DataSource, _**

**DataNavigatorButtonEventArgs.ButtonType.CancelButton))** **End Sub**

现在我们已经完全编写了控件代码，接下来将编写一个支持类。此类继承自 `System.ComponentModel` 命名空间中提供的基类 `CancelEventArgs`。这提供了一个 `Cancel` 属性，类的使用者（如果他们选择使用事件实现我们的控件）将使用该属性来告知我们他们想要取消该事件的处理。

除了此属性之外，我们还希望能够让使用者访问其他一些属性，例如被点击按钮的描述。我们将以枚举的形式提供此信息。我们还希望将当前状态的 `DataSet` 提供给他们。正如我们之前提到的，这将使使用者能够在每次按钮点击后验证数据。现在让我们看一下实现此类的代码。

**Public Class DataNavigatorButtonEventArgs**

**Inherits CancelEventArgs**

**Public Enum ButtonType**

**NextButton**

**PrevButton**

**SaveButton**

**CancelButton**

**End Enum**

**Private _DataSet As DataSet**

**Private _ButtonType As ButtonType**

**62**

第 4 章 ■ 数据导航器

**Friend Sub New(ByVal ds As DataSet, ByVal buttontype As ButtonType)** **_DataSet = ds**

**_ButtonType = buttontype**

**End Sub**

**Public ReadOnly Property ButtonClickType() As ButtonType** **Get**

**Return _ButtonType**

**End Get**

**End Property**

**Public Property DataSet() As DataSet**

**Get**

**Return _DataSet**

**End Get**

**Set(ByVal Value As DataSet)**

**_DataSet = Value**

**End Set**

**End Property**

**End Class**

由于此类需要对使用者可见，因此我们必须将其声明为 `Public` 类。但是，由于使用者永远不需要直接实例化此类，我们将构造函数声明为 `Friend`。这意味着只有与 `DataNavigatorButtonEventArgs` 位于同一程序集中的类才能实例化此类。

现在我们的控件已完全具备功能，让我们创建一个客户端应用程序，并连接到 SQL Server 提供的示例 Northwind 数据库，以演示该控件的功能。



**演示**

首先需要完成的工作是将所有代码编译成一个程序集。接下来，无论我们在哪个开发环境中工作，都需要引用该程序集，并将控件添加到 .aspx 页面中。客户端应用程序将负责创建 DataSet 并将其传递到我们的控件中。

在你的测试客户端应用程序中，添加以下代码：

**Private Sub Page_Load(ByVal sender As System.Object, _**

**ByVal e As System.EventArgs) Handles MyBase.Load**

第 4 章 ■ 数据导航器

**63**

**Dim cnn As New SqlConnection("User ID=sa;" & _**

**"Password=;" & "Initial Catalog=Northwind;" & _**

**"Data Source=(local);")**

**Dim sql As String = "SELECT ProductName, UnitPrice, " & _**

**"Discontinued FROM Products"**

**Dim da As New SqlDataAdapter()**

**Dim cmd As New SqlCommand()**

**Dim ds As New DataSet()**

**Dim tbl As New DataTable()**

**With cmd**

**.CommandText = sql**

**.CommandType = CommandType.Text**

**.Connection = cnn**

**End With**

**Try**

**da.MissingSchemaAction = MissingSchemaAction.Add**

**da.SelectCommand = cmd**

**da.Fill(tbl)**

**da.FillSchema(tbl, SchemaType.Mapped)**

**ds.Tables.Add(tbl)**

**Finally**

**If cnn.State <> ConnectionState.Closed Then**

**cnn.Close()**

**End If**

**cmd.Dispose()**

**cmd = Nothing**

**da.Dispose()**

**da = Nothing**

**End Try**

**With DataNavigator1**

**.DataSource = ds**

**End With**

**End Sub**

现在我们已经建立了 DataSet 并为 DataNavigator 的实例设置了属性，就可以运行应用程序，开始浏览产品数据并编辑任意选择了。当应用程序在 Web 浏览器中打开时，你应该会看到如图 4-1 所示的界面。

![图 15](img/index-78_1.png)

**64**

第 4 章 ■ 数据导航器

**图 4-1.** *运行中的* DataNavigator *控件* 现在，我们可以使用“上一条”和“下一条”按钮滚动浏览产品，所有这些操作都会触发我们的自定义事件。要查看自定义事件的处理方式，请向应用程序添加以下代码：

**Private Sub DataNavigator1_ButtonClick(ByVal sender As Object, _**

**ByVal e As DataNavigator.DataNavigatorButtonEventArgs) _**

**Handles DataNavigator1.ButtonClick**

**Select Case e.ButtonClickType**

**Case DataNavigator.DataNavigatorButtonEventArgs.ButtonType.CancelButton**

**'用户点击了取消按钮**

**Case DataNavigator.DataNavigatorButtonEventArgs.ButtonType.NextButton**

**'用户点击了下一步**

**Case DataNavigator.DataNavigatorButtonEventArgs.ButtonType.PrevButton**

**'用户点击了上一步按钮**

**Case DataNavigator.DataNavigatorButtonEventArgs.ButtonType.SaveButton**

**'用户点击了保存按钮**

**End Select**

**End Sub**

在这段代码中，我们能够轻松判断出点击了哪个按钮。

然后，我们可以对由自定义 DataNavigatorButtonEventArgs 对象公开的 DataSet 执行所需的操作。

第 4 章 ■ 数据导航器

**65**

**局限性**

我们控件的主要局限性在于保存回发之间 DataSource 属性的方式。我们只是将此属性的值（一个 DataSet 实例）存储到 ViewState 中。你可能还记得第 1 章的内容，ViewState 序列化器经过优化，只能处理少数几种类型，而 DataSet 绝对不在其中。因此，ViewState 的大小可能会变得非常大，具体取决于 DataSet 中包含的 DataTable 中存储的记录数。在本章给出的示例中，DataTable 有 3 列和 77 条记录，这大约占用了 25kb 的 ViewState 大小。处理数百甚至数千条记录将生成如此庞大的 ViewState，以至于页面几乎无法使用。当然，实际上并不需要将一千条记录发送到客户端；如果出现这种情况，除了改善 ViewState 大小之外，还需要首先采用其他方法，例如实现数据分页。



为了优化此控件以更好地利用 ViewState，你可以先定义一个包含字段的新简单类（即 Record 类），以及一个强类型集合（即 RecordCollection 类），以便轻松处理其实例。

然后，我们的控件需要一个新公共属性（即 Records），用于访问 RecordCollection 类的实例。Record 和 RecordCollection 类都可以通过实现 IStateManager 接口，并编写各自的序列化逻辑，将自身序列化到 ViewState 中：只要确保它们未使用 ViewState 序列化器不支持的任何类型，由于完全无需调用 BinaryFormatter，内存占用就会小得多。你可能需要重新阅读第 1 章，以回顾关于 ViewState 序列化的关键要点。

**扩展**

扩展此控件的方法有很多。例如，可以通过添加 .NET Framework 提供的验证控件，使其同时包含客户端和服务器端验证。借助这些控件，我们能够使用 RegularExpressionValidator 确保 DataTable 中的数字字段只接收数值，并使用 RequiredFieldValidator 确保所有不允许为空的列都指定了值。此外，所有这些检查都可以在客户端完成，从而在输入无效数据时避免不必要的回发。

另外，我们还可以通过向用户提供额外功能来扩展此控件。可以添加两个按钮，用于在 DataTable 中添加新记录和删除记录。

我们还可以通过提供控件对齐的附加属性（例如，两列数据或四个 HtmlTable 单元格）来扩展此控件的外观。此外，还可以增加处理主从记录的功能。如你所见，有多种方式可以扩展此控件以满足你的需求。

第 5 章

■ ■ ■

文件上传器

**上**传文件到网站正变得越来越流行，因为人们希望在诸如老同学聚会网站、各种在线文件共享工具以及基于 Web 的电子邮件提供商等网站上分享照片。这些并非唯一场景，但上传文件并将其存储在服务器、数据库甚至通过电子邮件发送的能力正变得越来越普遍。本章讨论的控件为我们提供了这种能力。

**场景**

该控件的主要目的是上传信息流，然后以当今多个网站上常见的不同方式对其进行处理。上传并存储图像或许是最常见的做法；然而，我们不必止步于此。

目标是拥有一个控件，既能提供必要的 HTML 以呈现用于将文件上传到服务器的用户界面，又能提供在收到文件后处理文件的不同方式。这里涵盖的三种不同方法是：保存、添加到数据库以及通过电子邮件发送。该控件还应能妥善处理异常并保证线程安全。

**技术**

由于该控件的灵活性允许执行三种不同的操作，我们需要讨论三种不同的技术。它们是 *SMTP*、*ADO.NET* 和 *文件流*。客户端使用的技术利用了 `<input type="file">` 标签，并使用发送多部分 MIME 数据的表单。这是 HTTP 规范的一部分，允许我们通过 HTTP 上传文件，而无需复杂的客户端代码。

**67**

**68**

第 5 章 ■ 文件上传器

**SMTP**

*SMTP* 是一种用于通过互联网发送电子邮件的邮件传输协议。我们将利用 SMTP 通过邮件发送上传的文件。文件上传必须由用户发起，并且出于明显的安全原因，未经用户批准无法自动完成。

在 .NET Framework 中，有 System.Web.Mail.SmtpMail 类，可用于与 SMTP 服务通信并从 .NET 应用程序发送电子邮件。只需指定 SMTP 服务器的名称，或让 SMTP 类默认使用内置的 SMTP 服务器，我们就可以像从任何邮件客户端（如 Microsoft Outlook）一样发送带附件的电子邮件。

SMTP 本身通常需要显式安装，因为它默认情况下通常不会安装。

在许多情况下，服务器名称将是 localhost 或本地 IP 地址 127.0.0.1。如果你必须使用外部 SMTP 服务器（例如 Microsoft Exchange 服务器），则需要找到其名称或 IP 地址。

从控制面板中，选择管理工具 ➤ Internet 信息服务或 Internet 服务管理器；名称可能因操作系统而异。

找到默认 SMTP 虚拟服务器节点，然后单击域。右侧面板将更改并定义要使用的 SMTP 服务器的名称，确保其正在运行。还需要移除中继限制，以便可以发送邮件。为此，转到默认 SMTP 虚拟服务器节点，右键单击选择属性，然后选择访问选项卡。单击屏幕底部的中继按钮，并确保选中“仅以下列表除外”单选按钮。

**ADO.NET**

连接到数据库是一项简单的任务。你们中的许多人可能已经在 SQL Server 或其他数据库上工作过，用于存储你设计的网站中的信息。

驱动数据库访问的技术在 ADO.NET 中已经发生了变化，现在有一个针对 SQL Server 的特定提供程序，其中包含优化的方法。此外，你可以添加第三方提供程序以快速访问其他数据库，例如 Oracle 和 MySQL 的 ADO.NET 提供程序。

访问数据库时，仍然需要创建连接以及要执行的 SQL 命令。但是，使用参数的方式以及实际执行 SQL 本身的方式都经过了重新设计。没有必要了解所有不同的 SQL 执行方法，有许多不同的 Apress 书籍 (http://www.apress.com) 可以帮助你。本示例中我们将使用的方法是将 SQL 代码传递给 SQL Server 数据库，而不关心任何返回的信息。我们通过 ExecuteNonQuery() 方法实现这一点。

如果你要做的不仅仅是向 SQL Server 的表中插入数据（这正是此控件所做的），那么你始终可以使用不同的方法。例如，你可能希望使用存储过程来执行多个 SQL 语句。

第 5 章 ■ 文件上传器

**69**

**文件流**

我们将要处理的第三种技术是使用 FileStream 来上传文件并从变量中引用它。我们将演示的控件包含一个类型为 HTTPPostedFile 的 PostedFile 属性，该属性具有一个 InputStream 属性，用于获取对流的访问。

一旦 FileStream 对象指向了该文件，我们就可以使用适当的方法*异步*或*同步*读取文件。由于我们希望在处理文件读取时暂停，我们将使用同步方法。

**设计**

首先要指出的是，与本书中的某些控件不同，此控件是作为用户控件实现的。回想一下，我们在第 1 章讨论用户控件和自定义控件之间的区别时，曾强调 UI 是决定选择哪一个的关键因素。从*优点*方面来看，我们的 FileUploader 控件具有静态 UI，可以通过拖放几个现有控件轻松“设计”；这就是我们决定将其实现为用户控件的原因。从*缺点*方面来看，这意味着我们无法将其嵌入工具箱，也无法在 IDE 的属性浏览器中修改其属性。



其他设计考量围绕控件的灵活性展开。由于允许三种不同的上传文件使用方式，这些方式应保留在控件内部，还是各自形成独立的 DLL？实际上，代码量并不足以证明将这些功能移出 Web 控件是合理的，但如果它们能在其他地方使用，那么代码或许应该分离。为了清晰起见，所有代码都保留在用户控件本身内部。

**实现**

创建一个新的 ASP.NET 用户控件，并将其命名为 FileUploader.ascx。然后导入电子邮件、文件和 SQL Server 数据操作所需的命名空间，以及属性某些验证逻辑所需的 `System.Text.RegularExpressions` 命名空间，如下所示：

**Imports System.Web.Mail**

**Imports System.Web.Mail.SmtpMail**

**Imports System.Data**

**Imports System.Data.SqlClient**

**Imports System.IO**

**Imports System.Text**

**Imports System.Text.RegularExpressions**

![图 16](img/index-83_1.png)

**70**

第 5 章 ■ 文件上传器

在查看 Visual Basic .NET 代码之前，我们首先看一下放置在控件中的 HTML 元素和 ASP.NET 控件。`<input>` 元素是一个文件上传控件，`<asp:Button>` 控件是一个按钮。屏幕布局应类似于图 5-1 中的截图。

**图 5-1.** *FileUploader* 控件的*设计时视图*
接下来，我们将列出构成控件 UI 的 HTML。id 为 `FileToUpload` 的元素是一个简单的文件夹浏览器类型控件，它允许搜索特定文件，并且作为 `<input>` 标签的一个特性，在 HTML 中是标准的。

此外，您可以看到此处添加的各种属性和 Visual Basic onclick 事件处理程序定义：

**<p>**

**选择要上传的文件...**

**</p>**

**<p>**

**<input id="FileToUpload" style="WIDTH: 281px; HEIGHT: 26px"**

**type="file" size="24" runat="server" />**

**<asp:Button id="UploadNow" onclick="UploadNow_Click" runat="server"**

**Height="24px" Width="97px" Text="立即上传">**

**</asp:Button>**

**</p>**

现在我们可以继续查看 ASP.NET 用户控件中的 VB .NET 代码。

由于文件可能用于保存到数据库、服务器上的物理位置或发送电子邮件，因此需要提供各种属性和设置。对于此设计，我们将使用一个枚举来指定上传文件时要执行的操作。定义如下：

第 5 章 ■ 文件上传器

**71**

**Public Enum Save**

**ToFile**

**ToDB**

**ViaEmail**

**End Enum**

这将在后面的 `UploadAction` 属性中使用。我们还需要定义另一个枚举，名为 `AuthType`。

**Public Enum AuthType**

**Windows**

**SQLServer**

**End Enum**

这指定了当保存到 SQL Server 数据库时，用户将如何被授权。

这里还需要包含另一个值，即 `MAXFILESIZE`，在此实现中，它将定义允许保存、通过电子邮件发送或添加到数据库的最大文件大小。

它被实现为一个常量，如下所示：

**Private Const MAXFILESIZE = 2097152**

在这种情况下，我们将限制设置为 2MB（2048*1024）。此控件中还使用了另一个常量，如下所示：

**Private Const SMTPSERVER As String = "localhost"**

这包含了用于发送邮件的 SMTP 服务器的地址。在我们进入类级别声明和属性之前，还有一个方法需要展示——页面加载事件处理程序。

**Protected Sub FileUploader_Load(sender As Object, _**

**e As EventArgs)**

**If Page.Application("FileUploaderLock") Is Nothing Then** **Page.Application.Add("FileUploaderLock", New Object())** **End If**

**End Sub**

此方法监听控件所在页面的 `Load` 事件。我们将在此控件的部分代码中使用线程同步，通过在应用程序级变量中声明一个对象，我们可以确保所有可能访问此控件的会话只能一次访问指定的代码块。这里我们确保设置了应用程序级变量（`FileUploaderLock`）。



现在我们可以继续讨论类级别的变量声明和属性。首先，以下是包含枚举值的属性。

**72**

第 5 章 ■ 文件上传器

**Dim _uploadAction As Save**

**Public Property UploadAction As Save**

**Get**

**Return _uploadAction**

**End Get**

**Set(value As Save)**

**_uploadAction = value**

**End Set**

**End Property**

**Dim _authenticationType As AuthType**

**Public Property AuthenticationType As AuthType**

**Get**

**Return _authenticationType**

**End Get**

**Set(value As AuthType)**

**_authenticationType = value**

**End Set**

**End Property**

这些属性只是对应私有变量的 Get 和 Set 方法。它们的值决定了文件的保存方式，以及如果保存到数据库，我们应如何对其进行身份验证。我们将介绍的第一个属性是设置待上传文件路径名的属性。

**Dim _pathForFile As String**

**Public Property PathForFile As String**

**Get**

**Return _pathForFile**

**End Get**

**Set(value As String)**

**If value.IndexOfAny(Path.InvalidPathChars) = -1 Then**

**_pathForFile = value**

**Else**

**Throw New ArgumentException("无效的路径名")** **End If**

**End Set**

**End Property**

第 5 章 ■ 文件上传器

**73**

在 Set 方法中，此属性会检查为文件名指定的路径是否包含 `System.IO.Path.InvalidPathChars` 字符数组中的任何字符。这些是路径名中不允许出现的字符，因此该属性仅对输入的值提供一些早期验证。如果值确实包含这些字符之一，则会引发 `ArgumentException`。否则，属性值将被更改。

对于指定数据库名称及其身份验证属性的属性，我们使用类似的模式。

**Dim _serverName As String**

**Public Property ServerName As String**

**Get**

**Return _serverName**

**End Get**

**Set(value As String)**

**If value.IndexOf(" ") = -1 Then**

**_serverName = value**

**Else**

**Throw New ArgumentException( _**

**"ServerName 不能包含任何空格")**

**End If**

**End Set**

**End Property**

**Dim _databaseName As String**

**Public Property DatabaseName As String**

**Get**

**Return _databaseName**

**End Get**

**Set(value As String)**

**If value.IndexOf(" ") = -1 Then**

**_databaseName = value**

**Else**

**Throw New ArgumentException( _**

**"DatabaseName 不能包含任何空格")**

**End If**

**End Set**

**End Property**

`ServerName` 和 `DatabaseName` 属性在设置时，如果其值包含空格，则会各自抛出异常。

**74**

第 5 章 ■ 文件上传器

**Dim _userId As String**

**Public Property UserId As String**

**Get**

**Return _userId**

**End Get**

**Set(value As String)**

**If value.IndexOf(" ") = -1**

**_userId = value**

**Else**

**Throw New ArgumentException( _**

**"UserId 不能包含任何空格")**

**End If**

**End Set**

**End Property**

**Dim _password As String**

**Public Property Password As String**

**Get**

**Return _password**

**End Get**

**Set(value As String)**

**If value.IndexOf(" ") = -1**

**_password = value**

**Else**

**Throw New ArgumentException( _**

**"Password 不能包含任何空格")**

**End If**

**End Set**

**End Property**

`UserName` 和 `Password` 属性的工作方式与之前的属性完全相同。

现在我们可以看看通过电子邮件发送文件所需的那些属性。

**Private Const EMAILPATTERN As String = _**

**"[^@()<>;, \x00-\x20]+@a-z+[a-z]{2,4}"**

这里定义的常量构成了我们将要使用的正则表达式的大部分内容，用于确保在将给定的电子邮件地址传递给用于发送邮件的 `SmtpMail` 对象之前，这些地址看起来是有效的。它并非一个包罗万象的表达式，例如，它不能确保输入的文本仅在 ASCII 值范围内，也不能确保任何域名部分不以连字符结尾，但 `SmtpMail.Send()`

第 5 章 ■ 文件上传器

**75**

方法会在违反这些规则时抛出异常（我们可以在后续处理该异常）。



这仅仅是为了防止在属性 Set 方法中出现简单的错误，例如多个 @ 符号以及使用逗号或分号。此外，这种特定模式不允许使用电子邮件地址中常见的括号包围的可选名称。这种地址对于此控件来说并非必需。

现在，让我们来看一下 EmailFromAddress 属性。

**Dim _emailFromAddress As String**

**Public Property EMailFromAddress As String**

**Get**

**Return _emailFromAddress**

**End Get**

**Set(value As String)**

**If Regex.IsMatch( _**

**value, "^" & EMAILPATTERN &"$", _**

**RegexOptions.IgnoreCase Or _**

**RegexOptions.ExplicitCapture) Then**

**_emailFromAddress = value**

**Else**

**Throw New ArgumentException("Not a valid e-mail address")** **End If**

**End Set**

**End Property**

在 Set 方法中，我们使用 Regex 对象的 IsMatch() 方法来确保给定的值看起来是一个有效的电子邮件地址。这将防止意外输入错误的地址，尽管它并不能完全阻止所有类型的无效电子邮件地址。

^ 和 $ 字符分别将模式锚定到字符串的开头和结尾。这可以防止无效字符（包括空白字符）出现在模式的开头或结尾。

RegexOptions.ExplicitCapture 选项通过不尝试显式捕获和存储表达式中的任何组（即括号包围的那些项）来帮助提高正则表达式的性能。

现在，让我们来看一下 EmailToAddress 属性，如下所示：

**Dim _emailToAddress As String**

**Public Property EmailToAddress As String**

**Get**

**Return _emailToAddress**

**End Get**

**76**

第 5 章 ■ 文件上传器

**Set(value As String)**

**If Regex.IsMatch( _**

**value, "^(" & EMAILPATTERN & "(;\s*" & _**

**EMAILPATTERN & ")*)$", RegexOptions.IgnoreCase Or _**

**RegexOptions.ExplicitCapture) Then**

**_emailToAddress = value**

**Else**

**Throw New ArgumentException("Must be an (optionally) " & _**

**"semicolon separated list of valid addresses")** **End If**

**End Set**

**End Property**

这与之前的属性非常相似。不同之处在于，它允许多个电子邮件收件人，收件人之间用分号和零个或多个空白字符分隔。

可以以此方式指定一个或多个电子邮件地址。如果该值与此模式不匹配，则会抛出 ArgumentException。

现在，让我们来看一下 EmailSubjectLine 属性，如下所示：**Dim _emailSubjectLine As String**

**Public Property EmailSubjectLine As String**

**Get**

**Return _emailSubjectLine**

**End Get**

**Set(value As String)**

**_emailSubjectLine = value.TrimEnd()**

**End Set**

**End Property**

此属性不包含验证。SMTP 规范中存在一些限制，例如它必须仅包含 ASCII 值，但在此情况下我们忽略这些限制，并且不对此提出异议，而是仅从输入到属性 Set 方法的值末尾删除任何空白字符。这处理了在主题行末尾输入回车符的情况。这是不允许的。电子邮件的每个标头都由单个回车符分隔，因此这些字符不允许作为主题行内容的一部分。TrimEnd() 只是从值字符串的末尾删除所有空白字符。

最后，让我们来看一下 EmailBodyContent 属性。

**Dim _emailBodyContent As String**

**Public Property EmailBodyContent As String**

**Get**

**Return _emailBodyContent**

**End Get**

第 5 章 ■ 文件上传器

**77**

**Set(value As String)**

**_emailBodyContent = value**

**End Set**

**End Property**

由于电子邮件正文中允许包含各种内容，我们完全不执行任何验证。考虑到允许任何 ASCII 字符，这样做几乎没有理由。如果我们希望在此属性和之前的属性中禁止所有非 ASCII 字符，那么我们将使用 [^\u0080-\uFFFF]+ 作为验证正则表达式的一部分。



至此，属性定义部分已完成。现在我们可以来看文件的上传过程。

FileUploader 控件中的“浏览”按钮仅用于浏览文件，是该控件的一部分，因此需要单独的方法来启动上传过程。

我们通过 UploadNow 按钮的 Click 事件处理程序来实现这一点。

**Sub UploadNow_Click(sender as Object, e As EventArgs)**

**If Not FileToUpload.PostedFile Is Nothing Then**

**Dim fileLen As Integer = FileToUpload.PostedFile.ContentLength** **If fileLen > 0 And fileLen < MAXFILESIZE Then**

FileToUpload HTML 控件在 ASP.NET 页面中表现为一个 HtmlInputFile 控件。该控件包含一个 PostedFile 属性，该属性返回一个 HttpPostedFile 对象，仅当上传了一个或多个文件时才会设置该对象。如果对象已设置，我们会检查其长度是否大于零（以避免保存空文件流），并且小于 MAXFILESIZE。

接下来，我们要声明一个 Select Case 语句，用于检查 UploadAction 枚举的值并做出相应响应。

**Select Case Me.UploadAction**

我们先从 Save.ToFile 开始，用于保存文件。与其使用另一个流来处理复杂的操作，不如直接使用 HttpPostedFile.SaveAs() 方法，这样更简单。该方法会为我们处理整个流处理过程。

**Case Save.ToFile**

**Try**

**FileToUpload.PostedFile.SaveAs(Me.PathForFile + "\" + _**

**path.GetFileName(FileToUpload.Value))**

**Catch ex As Exception**

**ReportErrorMessage(ex)**

**End Try**

对 HttpPostedFile.SaveAs() 方法的调用包含在一个 Try 块中，因此如果在保存操作期间抛出异常，将由 Catch 块处理。

**78**

第 5 章 ■ 文件上传器

该 Catch 块将异常传递给私有的 ReportErrorMessage() 方法。该方法稍后会定义，它仅通过 JavaScript 警告框向读者显示错误信息。现在，我们来看将文件保存到数据库的情况。

**Case Save.ToDB**

**Try**

**Dim uploadFileStream As Stream**

**uploadFileStream = FileToUpload.PostedFile.InputStream** **Dim incomingFile(fileLen) As Byte**

**uploadFileStream.Read(incomingFile, 0, fileLen)**

**SaveToDB(incomingFile, FileToUpload.PostedFile.FileName)** **Catch ex As Exception**

**ReportErrorMessage(ex)**

**End Try**

此 Case 语句从 FileToUpload.PostedFile 属性返回的 HttpPostedFile 对象的 InputStream 属性中获取一个流对象，并将其存储在一个局部变量中。然后，它引用之前声明的 fileLen 变量中的文件长度，并声明一个该大小的新字节数组，该数组足够容纳文件流。接着，它调用流对象的 Read() 方法。

Read() 方法接受三个参数。第一个是用于存储文件流的字节数组。第二个是数组中开始存储流的位置（在此例中为起始位置）。第三个是要读取的总字节数（即文件长度）。然后，它将新的字节数组传递给私有的 SaveToDB() 方法，该方法稍后将详细说明。

现在，我们来看需要处理的最大情况，即 Save.ViaEmail。

**Case Save.ViaEmail**

**Dim isLocked As Boolean**

**Dim fileName As String**

**Try**

**Dim path As String = FileToUpload.PostedFile.FileName**

**Dim index As Integer**

**index = path.LastIndexOf("\"c)**

**If index = -1 Then**

**index = path.LastIndexOf("/"c)**

**End If**

**fileName = path.Substring(index + 1)**

此 Case 的第一部分很简单。它从客户端机器（通过 HTTP 标头传输）获取上传文件的完整路径，并找到该字符串中最后一个 \ 字符的位置。如果 LastIndexOf() 返回 -1，则说明路径中没有 \ 字符，路径可能是相对路径，或者未使用该字符作为目录分隔符。因此，我们处理文件可能通过以下方式发送的情况：

第 5 章 ■ 文件上传器

**79**



从 Unix 操作系统出发，检查 `/` 字符的最后一次出现位置。然后，我们通过返回路径变量中从 `index+1` 开始的子字符串，来获取文件名，从而忽略所有路径信息。这样会排除最后一个路径分隔符；如果上一次 `LastIndexOf()` 调用返回的是 -1，则返回整个字符串。

这种确定文件名的方法适用于大多数操作系统（Windows、Unix 和 Macintosh）。如果使用其他操作系统，只要其目录分隔符不是文件名中的非法字符（按 Windows 定义的非法字符），该方法也同样有效。在下面的代码片段中，你将看到我们如何使用 `fileName`：**SyncLock Application("FileUploaderLock")**

**isLocked = True**

**If File.Exists(fileName) Then**

**index = 1**

**While File.Exists(index.ToString("D3") & fileName)** **index += 1**

**End While**

**fileName = index.ToString("D3") & fileName** **End If**

**File.Create(fileName).Close()**

**End SyncLock**

**isLocked = False**

**FileToUpload.PostedFile.SaveAs(fileName)**

**SendEmail(fileName)**

在这段代码中，在控件的 `Load` 事件触发后，我们对存储在 `Application` 集合中的 `FileUploaderLock` 对象启动了一个 `SyncLock`。这为该对象提供了一个独占锁，意味着在任何给定时间，任何线程上只有一个 `SyncLock` 块能够执行。如果两个人同时通过电子邮件上传同名文件，而没有这个 `SyncLock` 块，则可能会抛出 IO 异常。我们还定义了一个布尔变量 `isLocked`，在进入 `SyncLock` 时将其设为 `True`，离开时设为 `False`。

在该块内部，我们检查是否已存在名为 `fileName` 的文件。如果存在，则使用之前用过的同一个 `index` 变量，并将其设置为 1。然后，我们使用 `ToString()` 方法指定索引应显示为三位数字，并将其作为前缀添加到文件名开头。只要该文件存在，就递增索引并重试，直到文件不存在为止。这确保了文件名保留相同的扩展名和相似的名称。

一旦我们获得唯一的文件名，就创建该文件并立即关闭创建时返回的文件流，结束 `SyncLock` 块，将上传的文件保存到此文件中（`SaveAs()` 方法会直接覆盖现有文件），并调用私有辅助方法 `SendEmail()`，并将此文件名作为参数传递。现在来看该块的最后一部分：

**80**

第 5 章 ■ 文件上传器

**Catch ex As Exception**

**ReportErrorMessage(ex)**

**If isLocked Then**

**System.Threading.Monitor.Exit( _**

**Application("FileUploaderLock"))**

**End If**

**Finally**

**If Not fileName Is Nothing**

**File.Delete(fileName)**

**End If**

**End Try**

**End Select**

如果在执行此块期间捕获到异常，则会调用 `ReportErrorMessage()` 方法，并将异常作为参数传递。然后，它使用 `Monitor.Exit()` 方法。当你启动一个 `SyncLock` 块时，它会在传入的对象上调用 `Monitor.Enter()`。如果异常是在 `SyncLock` 块内部抛出的，那么 `End SyncLock` 语句将永远不会被执行，因此后续执行的代码将无法获得对 `Application("FileUploaderLock")` 对象的独占锁。因此，我们要做的是检查 `isLocked` 变量是否为 `True`。如果是，则表示我们持有锁，于是通过 `Monitor.Exit()` 方法释放它。

在 `Finally` 块中，如果在抛出异常时 `fileName` 已被设置，则删除该文件（如果存在）。`File.Delete()` 在文件不存在时不会抛出异常。这会在我们到达 `End Select` 语句之前清理此方法。现在，我们可以继续讨论此方法块的最后部分。

**Else**

**If fileLen = 0 Then**

**ReportErrorMessage(New ApplicationException( _**

**"文件为空"))**

**Else**

**ReportErrorMessage(New ApplicationException( _**

**"文件大小超过 " & _**

**(MAXFILESIZE-1).ToString() & " 字节"))** **End If**

**End If**

**Else**

**ReportErrorMessage(New ApplicationException( _**

**"未指定要上传的文件"))**

**End If**

**End Sub**

第 5 章 ■ 文件上传器

**81**

这处理了文件太大、太小或未上传文件的情况。每种情况下都会通过 `ReportErrorMessage()` 方法给出错误消息。现在，我们来看一下 `ReportErrorMessage()` 方法。

**Private Sub ReportErrorMessage(ByVal ex As Exception)**

**Dim str As String**

**Dim exMsg As String**

**exMsg = ex.Message.Replace("'", """")** **str = String.Format("<script language='javascript'>{0}</script>", _**

**"alert ('报告了一个错误:\n" & exMsg & "');")** **Page.RegisterStartupScript(Me.UniqueID, str)**

**End Sub**

首先，我们确保将异常消息中的所有单引号字符替换为双引号字符，这是必要的，以免破坏后续的 JavaScript 代码。然后，我们创建一个包含 `<script>` 标签的字符串，其中仅包含一条向用户显示的警告消息；之后，我们使用 `Page` 中可用的方法之一来正确注册生成的脚本代码，即 `RegisterStartupScript`。这会报告异常中包含的消息。当表单提交后页面再次呈现时，用户浏览器中将出现警告框。

接下来的 `SaveToDB()` 方法负责将信息保存到 SQL Server 表中。在此示例中，可以使用 Windows 身份验证或 SQL Server 身份验证。这涵盖了控件在内部使用的情况，其中可以使用 Windows 身份验证将特定用户关联到表或存储过程。或者，你也可以使用 SQL Server 身份验证。因此，处理身份验证类型的属性设置定义了需要在连接字符串中放置哪些信息。

**Private Sub SaveToDB(fileContents() As Byte, fileName As String)** **Dim ConnString As New StringBuilder**

**ConnString.Append("Data Source=" & ServerName)** **ConnString.Append(";initial catalog=" & DatabaseName)** **ConnString.Append(";")**

**If AuthenticationType=AuthType.Windows Then**

**ConnString.Append("Integrated Security=SSPI;")** **Else**

**ConnString.Append("uid=" & UserId)**

**ConnString.Append(";pwd=" & Password & ";")** **End If**

此方法的第一部分使用 `StringBuilder` 对象创建连接字符串。它首先构建关于服务器和数据库名称的初始详细信息，然后根据 `AuthenticationType` 属性的值添加安全设置。

**82**

第 5 章 ■ 文件上传器

**Dim Conn As SqlConnection**

**Dim SqlQuery As New StringBuilder**

**SqlQuery.Append("INSERT INTO Categories _**

**(CategoryName, Description, Picture) ")**

**SqlQuery.Append("VALUES('")**

**SqlQuery.Append(HttpUtility.UrlEncode(fileName))**

**SqlQuery.Append("','测试 ASP.NET 文件上传器', @ImageFile)")** **Dim SqlCmd As SqlCommand**

下一部分声明了将在后续块中使用的 `SqlConnection` 和 `SqlCmd` 对象。它还构建了 SQL 查询，其中包含文件名的 URL 编码版本（用于移除和编码可能作为 SQL 查询一部分导致问题的任何值——例如撇号）。它还包含 `@ImageFile` 参数，该参数将在以下代码块中使用命令对象进行填充：

**Try**

**Conn = New SqlConnection(ConnString.ToString())**

**SqlCmd = New SqlCommand(SqlQuery.ToString(), Conn)**

**SqlCmd.Parameters.Add(New SqlParameter("@ImageFile", _**

**SqlDbType.Image)).Value = fileContents**

**Conn.Open()**

**SqlCmd.ExecuteNonQuery()**

**Finally**

**If Not Conn Is Nothing**

**Conn.Close()**

**Conn.Dispose()**

**End If**

**If Not SqlCmd Is Nothing**

**SqlCmd.Dispose()**

**End If**

**End Try**

**End Sub**



代码被放置在一个 Try...Finally 块中。我们首先定义 SqlConnection 对象，然后使用之前构建的 SQL 查询定义 SqlCommand 对象。接着，我们将 @ImageFile 参数的值设置为作为参数传入方法的字节数组的内容。最后，打开连接并调用 ExecuteNonQuery() 方法，该方法在 SQL 语句不期望返回结果时使用。

在 Finally 块中（即使抛出异常也会执行），我们关闭连接对象，并调用 SqlConnection 和 SqlCommand 对象的 Dispose() 方法。这确保了在退出此方法之前释放所有资源。

请记住，包裹此方法调用的 Try...Catch 块会捕获任何抛出的异常。

第 5 章 ■ 文件上传器

**83**

将文件作为附件发送电子邮件是一个直接的过程。让我们看看 SendEmail() 方法。

**Private Sub SendEmail(fileName As String)**

**Dim emailMessage As New MailMessage()**

**With emailMessage**

**.From = Me.EmailFromAddress**

**.To = Me.EmailToAddress**

**.Subject = Me.EmailSubjectLine**

**.Body = Me.EmailBodyContent**

**Dim MailAttach As New MailAttachment(fileName)**

**.Attachments.Add(MailAttach)**

**End With**

在这里，我们创建一个新的 MailMessage 对象，并使用存储在属性中的值来填充其 From、To、Subject 和 Body 属性。然后，我们创建一个新的 MailAttachment 对象，并附加在传递给方法的参数中指定的文件。然后，通过 Attachments 属性的 IList 集合，将此附件添加到 MailMessage 对象。

在下一个 Try...Finally 块中，使用我们之前见过的 Monitor.Enter() 调用启动一个 SyncLock，同时设置 SmtpMail 对象的 SmtpServer 字段并发送 MailMessage 对象。

**Try**

**System.Threading.Monitor.Enter(GetType(SmtpMail))**

**SmtpMail.SmtpServer = SMTPSERVER**

**SmtpMail.Send(emailMessage)**

**Finally**

**System.Threading.Monitor.Exit(GetType(SmtpMail))**

**End Try**

**End Sub**

我们使用 SmtpMail 对象的类型作为提供独占锁的对象，因为您不能使用共享对象进行锁定。在 Finally 块中，我们释放对象上的锁。

如果您在访问邮件服务器对象时使用类似的代码，那么您可以确保 SmtpServer 字段在发送邮件之前不会更改。但是，您必须确保完全按照前面所示使用代码；因为如果应用程序中其他地方的代码获得了此对象的锁但从未释放它，那么所有其他尝试获取锁的代码都将无限期阻塞。这被称为*死锁*，必须避免。

**84**

第 5 章 ■ 文件上传器

■**提示** 如果有多个附件，那么您可以使用 For Each...Next 循环遍历集合。

我们的控件编码现已完成。

**演示**

控件完成后，我们可以查看其运行情况。以下页面将引用我们刚刚创建的控件，并允许您将文件上传到服务器。创建一个 ASP.NET Web 页面并输入以下代码（将其命名为 FileUploadPage.aspx）。在 Page_Load() 方法中，我们将设置好控件使用时的属性。

**Sub Page_Load(sender As Object, e As EventArgs) Handles MyBase.Load** **With FileUploader**

**.UploadAction = .Save.ToFile**

前面的代码只是将 Page_Load 定义为页面 Load 事件的事件处理程序，并将 UploadAction 设置为 Save.ToFile（无论如何，这是此属性的默认值）。

在以下代码中，如您所见，文件将保存到的位置是硬编码的。如果您愿意，可以使用一个简单的文本框来替换它；这里没有这样做，以便我们可以使演示不受任何外部干扰。

**.PathForFile = "C:\Test"**

**.AuthenticationType = .AuthType.SQLServer**

**.UserId = "sa"**

**.Password = String.Empty**

**.ServerName = "(local)"**

**.DatabaseName = "Northwind"**

如果您将 SQL Server 作为命名实例或在远程服务器上运行，则需要更改 (local) 以显示其确切位置。另一种方法是使用 Web.Config 文件来定义详细信息；但是，同样为了清晰起见，我们在这里简单地定义了详细信息。

■**提示** 请记住，ASP.NET 运行所用的帐户应对 PathForFile 属性中指定的文件夹具有写入权限。

第 5 章 ■ 文件上传器

**85**

在以下代码中，定义了电子邮件的收件人和发件人：

**.EmailFromAddress = "postmaster@Apress.com"**

**.EmailToAddress = "nonexistent@Apress.com"**

**.EmailSubjectLine = "New file"**

**.EmailBodyContent = "Look at this new file"**

**End With**

**End Sub**

尽管详细信息发往同一个域，但它们仍然必须通过 SMTP 邮件服务器传输，因此此代码仍然提供了足够的测试。如果有多个收件人需要定义，可以用分号分隔。

现在让我们看看我们的 HTML。

**<html>**

**<head>**

**<title>**

**使用 FileUploader 控件上传文件的演示**

**</title>**

**</head>**

**<body>**

**<form enctype="multipart/form-data" runat="server">** 为了使 FileUploader 控件正常工作，表单必须是 multipart/form-data 类型。这是万维网联盟 (W3C) 的标准，也是在互联网上传输二进制数据的更有效方法。有关内容类型的更多信息，请查看 W3C 网站以及 http://www.w3.org/TR/1998/REC-html40-19980424/interact/forms.html#form-content-type 上的相关链接。幸运的是，我们不必担心页面开发人员忘记正确设置表单的 enctype 属性，因为我们的控件的一个子元素，即 HtmlInputFile 控件，已经包含了正确设置此属性的代码。

这里您可以看到 FileUploader 控件的声明。

**<p>**

**<Apress:Fupl id="FileUploader" runat="server"></Apress:Fupl>**

**</p>**

**</form>**

**</body>**

**</html>**

这就是所有代码，因此保存文件并执行它。您可以更改 Page_Load() 方法中的 UploadAction 来查看所有其他操作的工作情况。例如：

**86**

第 5 章 ■ 文件上传器

**.UploadAction = .Save.ToDB**

和

**.UploadAction = .Save.ViaEmail**

**局限性**

通过允许控件通过电子邮件发送上传的文件，我们限制自己使用内置的 SMTP 邮件服务器，正如您之前读到的，该服务器具有特定的操作系统限制。对使用的文件类型没有限制。

当然，我们也没有允许此控件使用不同类型的数据库。这很容易纠正，因为通过 ADO.NET 连接到不同的数据库是一个简单的过程。例如，我们可以更改此控件以使用 OleDbConnection 或 Oracle ADO.NET 连接对象来访问不同的数据库。

此外，为了便于演示，我们对值进行了硬编码，并且没有向控件添加更多的按钮或文本框来允许选择。如果您不希望每次使用文件上传器的不同功能时都更改上传操作，则可以轻松地将这些添加到控件中。此外，我们在将文件保存到数据库时也硬编码了一些值；为了允许控件针对不同的表工作，应该添加一些新属性，以便页面开发人员可以指定。

**扩展**

此控件可以拥有的最佳扩展之一是根据上传文件的 ContentType 执行不同的任务。例如，如果检测到正在处理图像文件，则可以将其转换为另一种格式，或者可能将其调整为所需的大小。



此外，我们可以添加一些代码，仅在页面中存在服务器端表单时才进行渲染，因为这对于控件的正常运行至关重要。这可以通过重写 Render 方法来实现，调用 `Page.VerifyRenderingInServerForm`（如果找不到服务器端表单，该方法将抛出异常），最后调用基类 Render 方法的实现。

第 6 章

■ ■ ■

可全球化的页面

**在**任何以客户为中心的应用程序中，用客户自己的语言与他们交流至关重要，而在网络上开展业务时，我们可能要与世界各地的人沟通。在本章中，我们将开发一个组件，帮助我们在可能的情况下用客户自己的语言与网络客户端交流。

构建一个能够支持多种语言用户交互的应用程序的过程称为*国际化*。将一个已国际化的应用程序适配到特定语言或文化的过程称为*本地化*。

由于这两个词很长，国际化（internationalization）和本地化（localization）通常分别缩写为 I18N 和 L10N，这是根据它们的首字母、尾字母以及中间字母的数量来命名的。

我们将要开发的是一个派生自 Page 的基类，它可以从可用的语言中选择最佳语言，然后使用该语言向客户端提供本地化内容。

**场景**

假设你经营一个航班预订服务，销售全球航班的座位。

你的客户可能分布在不同地域，他们可能使用除你母语之外的其他语言，但如果他们能够正常使用你的服务，他们都会乐意使用。为了实现这一点，你需要以他们理解的格式显示日期和时间，并提供描述性文本的本地化翻译；如果你能扩大客户群，这些努力将是值得的。

因此，在确定你最大的市场机会在拉丁美洲和欧洲，并委托翻译了西班牙语、葡萄牙语和意大利语版本后，你如何决定向每个特定用户显示哪个版本的界面？

这就是我们的自定义页面类发挥作用的地方。它不会强迫用户选择最合适的语言，而是检测他们的偏好，并提供最合适的内容版本。

**87**

![图片 17](img/index-101_1.png)

**88**

第 6 章 ■ 可全球化的页面

**技术**

HTTP 协议支持一种称为*内容协商*的功能。在内容协商请求中，客户端告知服务器它支持或偏好哪些类型的内容，然后服务器选择最合适的形式返回。HTTP 为文件类型、字符编码和人类语言定义了内容协商标头。最后一项正是我们这里要使用的。

在 Internet Explorer 中，选项对话框底部有一个“语言”按钮，点击后会弹出如图 6-1 所示的对话框。

**图 6-1.** *IE 的语言首选项对话框* 这允许你指定你理解的语言并提供偏好顺序。语言名称右侧括号中的代码是国际标准化组织（ISO）语言代码；第一个代码有两部分，语言标识符（en）和区域标识符（us），指定了美国使用的英语变体。第二个代码仅提供语言标识符，没有区域代码。

浏览器如何处理这些偏好？它们会在所有发出的 HTTP 请求中包含一个类似如下的标头：

Accept-Language: en-us,es;q=0.5

这是一个内容协商标头，它告诉 Web 服务器用户的语言偏好。在这个例子中，它表示用户偏好美国英语，但也能接受西班牙语。`q=0.5` 后缀表示期望质量的相对降低程度，它表明用户对西班牙语的喜好程度大约是对美国英语的一半。这是一个由浏览器提供的任意值，用于确保 Web 服务器理解用户偏好的语言应按照什么顺序考虑。

第 6 章 ■ 可全球化的页面

**89**

因此，如果一个网站收到来自此浏览器的请求（包含此标头），并且它有西班牙语、葡萄牙语和意大利语的内容，但没有英语内容，那么它应该发送西班牙语版本，即使这不是用户的首选，因为它没有英语内容可用。

在 ASP.NET 页面中，我们可以通过查询 `Page.Request.UserLanguages` 属性来访问 `Accept-Language` HTTP 标头的内容。

我们的基类将识别最匹配的可用语言，然后设置执行线程（页面处理发生的地方）的默认区域性，将其设置为一个表示指定语言的 .NET `System.Globalization.CultureInfo` 对象。.NET 的字符串格式化和资源加载功能会使用此区域性对象来获取本地化的日期、时间、货币和翻译后的字符串；因此，设置好它之后，将页面上的所有元素本地化为正确的语言和文化就变得很容易了。

**设计**

重要的是，在页面处理过程中尽早选择合适的区域性，以便页面上的所有元素都能使用它。因此，我们选择将文化决策逻辑放在页面的 `OnInit()` 方法中。

我们将编写一个继承自 `System.Web.UI.Page` 的类，并重写 `OnInit()` 方法。然后，要使任何其他页面可全球化，我们只需让该页面继承自我们自定义的派生自 Page 的类（而不是 Page 本身），我们将这个类命名为 `GlobalizablePage`。

一个继承自我们 `GlobalizablePage` 类的页面可以指定它支持哪些语言，然后继承的初始化逻辑将确保线程的区域性被设置为我们支持的语言之一——即最适合发出特定请求的客户端的语言。

**实现**

我们的基类包含在一个文件中，可以编译到它自己的类库中，或者你也可以选择直接将其包含在 Web 应用程序的项目中。

让我们逐步分析代码。

**Imports System**

**Imports System.Web.UI**

**Imports System.Globalization**

**Imports System.Threading**

**Imports System.Text.RegularExpressions**

我们需要导入 `System.Web.UI` 命名空间，并且必须添加对 `System.Web.dll` 程序集的引用以确保其可用。

**90**

第 6 章 ■ 可全球化的页面

现在，我们声明 `Apress.Toolkit` 命名空间并开始定义 `GlobalizablePage` 类。如前所述，它继承自 `Page`。

**Namespace Apress.Toolkit**

**Public Class GlobalizablePage**

**Inherits Page**

我们将在私有字段 `_culture` 中跟踪为页面选择的区域性。我们需要记住更改之前的区域性设置，以便将线程恢复到其原始状态（毕竟，我们不能假设 Web 服务器不会重用该线程来处理另一个请求）。最后，我们通过调用 `InitSupportedCultures()` 方法（稍后会介绍）来初始化一个字符串数组，该数组标识页面支持的语言。

**Private _culture As CultureInfo = CultureInfo.CurrentUICulture** **Private _underlyingUICulture As CultureInfo _**

**= CultureInfo.CurrentUICulture**

**Private _underlyingCulture As CultureInfo _**

**= CultureInfo.CurrentCulture**

**Private _supportedCultures As String() _**

**= InitSupportedCultures()**



我们还需要使用正则表达式从 Accept-Language 标头中提取语言说明符（请记住，它还可能包含一个表示所需质量相对降低的短浮点数）。我们稍后会看到它的用法，但基本上，这个字符串将匹配并帮助我们提取任意两个或三个字母（语言说明符），后面可选地跟一个连字符和两个字母（区域说明符）。

**Private ReadOnly cultureSpecRegEx As String _**

**= "[a-zA-Z]{2,3}(-[a-zA-Z]{2})?"**

我们提供了两个只读属性，允许页面中的代码访问已选定的区域设置以及页面支持的原始区域设置列表。

**Public ReadOnly Property SelectedCulture() As CultureInfo** **Get**

**Return _culture**

**End Get**

**End Property**

第 6 章 ■ 可全球化的页面

**91**

**Public ReadOnly Property SupportedCultures() As String()** **Get**

**Return _supportedCultures**

**End Get**

**End Property**

接下来，我们进入用于选择区域设置的方法的核心部分。第一个方法 `IsCultureSupported` 接受一个 `CultureInfo` 对象作为参数，如果页面支持该区域设置则返回 `True`，否则返回 `False`。此方法被设为可重写，以便继承自我们类的页面可以提供自己的逻辑来判断是否支持某个区域设置。

默认实现会检查支持的区域设置数组，看指定的区域设置的语言名称是否在其中。

**Public Overridable Function IsCultureSupported( _**

**ByVal culture As CultureInfo) As Boolean**

**Return Array.IndexOf(SupportedCultures, _**

**culture.TwoLetterISOLanguageName) >= 0**

**End Function**

`InitSupportedCultures()` 方法在页面的 `Init` 事件触发之前被调用，用于获取页面支持的语言名称字符串数组。它也是可重写的，以便扩展此类的页面可以返回其自己的支持语言代码数组。

重写此方法提供了指定页面支持的语言的最简单方式——重写 `IsCultureSupported()` 要求重写者包含更复杂的逻辑。

**Public Overridable Function InitSupportedCultures() _**

**As String()**

**Dim a() As String _**

**= {_underlyingCulture.TwoLetterISOLanguageName}**

**Return a**

**End Function**

接下来，我们重写 `OnInit()` 方法。请注意，我们阻止了对 `OnInit` 的进一步重写；这是为了确保从我们的 `GlobalizablePage` 派生的其他类不能通过重写 `OnInit()` 并且未能调用基类实现来破坏它。对于 ASP.NET 的事件处理机制来说，在此方法中的某处包含对 `MyBase.OnInit()` 的调用非常重要，因为它是父类的实现，负责最终触发 `Init` 事件。

此方法的策略很简单：按顺序遍历 `UserLanguages` 属性中的语言，并询问 `IsCultureSupported()` 方法每种语言是否被页面支持。我们找到的第一个被支持的语言将被设置为页面区域设置。

**92**

第 6 章 ■ 可全球化的页面

**Protected NotOverridable Overrides Sub OnInit( _**

**ByVal e As System.EventArgs)**

**Dim requestedLang As String**

**Dim cultureFinder As New Regex(cultureSpecRegEx)**

**For Each requestedLang In Request.UserLanguages**

**Try**

**Dim requestedCulture As CultureInfo**

**Dim cultureSpec As String _**

**= cultureFinder.Match(requestedLang).Captures(0).Value** **requestedCulture _**

**= CultureInfo.CreateSpecificCulture(cultureSpec)**

**If IsCultureSupported(requestedCulture) Then**

**_culture = requestedCulture**

**Thread.CurrentThread.CurrentUICulture _**

**= requestedCulture**

**Thread.CurrentThread.CurrentCulture _**

**= requestedCulture**

**Exit For**

**End If**

**Catch ex As Exception**

**End Try**

**Next**

**MyBase.OnInit(e)**

**End Sub**

请注意，我们在当前线程上设置了两个独立的属性——`CurrentCulture` 和 `CurrentUICulture`。前者是用于格式化日期和数字的区域设置，而后者是 .NET 用于加载特定区域设置资源的区域设置。我们更改了这两个属性。

在对线程进行了一番操作之后，事后进行清理很重要。我们重写 `OnUnload()` 并调用 `MyBase.OnUnLoad()`，确保在重置线程的区域设置之前，所有页面控件的 `OnUnload()` 方法都被调用，并且所有已注册的 `Unload` 事件处理程序都已运行。

**Protected Overrides Sub OnUnload(ByVal e As System.EventArgs)** **MyBase.OnUnload(e)**

**Thread.CurrentThread.CurrentCulture = _underlyingCulture** **Thread.CurrentThread.CurrentUICulture _**

**= _underlyingUICulture**

**End Sub**

**End Class**

**End Namespace**

第 6 章 ■ 可全球化的页面

**93**

这就是我们完整的类。正如我们之前所说，您可以选择将其编译到自己的程序集中，稍后可以从您的 Web 应用程序中引用它，或者更好的是，直接将其添加到您的 Web 应用程序项目中，并让它编译到应用程序程序集中。

**处理可本地化的资源**

到目前为止，我们了解了如何让页面感知用户的语言偏好，并正确地为当前线程设置区域设置。有了这个，任何支持国际化的控件，比如内置的 `Calendar`，都会正确地呈现本地化的用户界面，而无需我们付出额外的努力。

但是我们还没有看到如何实现这样一个支持国际化的控件。我们现在就来处理这个问题，专门关注字符串资源的处理。

资源，.NET 方式

.NET Framework 通过 `System.Resources` 命名空间中的 `ResourceManager` 类提供对读取资源的支持；请注意，此类并非 ASP.NET 专用，您可以从任何类型的应用程序中使用它。

您在资源文件中定义资源，资源文件是一种具有特定架构且扩展名为 `.resx` 的 XML 文件。在随附的下载中，您会找到两个资源文件：`SR.resx`（包含英文资源）和 `SR.es.resx`（包含西班牙语资源）。（您可以在 Apress 网站 http://www.apress.com 的“下载”部分找到本章的代码示例。）让我们看一下 `SR.resx` 中定义两个字符串资源的具体部分。

**<data name="WelcomeText">**

**<value>Welcome to our site.</value>**

**</data>**

**<data name="GoodbyeText">**

**<value>Goodbye! Thanks for visiting.</value>**

**</data>**

如您所见，定义字符串的格式非常简单。`<data>` 标签的 `name` 属性充当资源键，`<value>` 标签的内容代表资源值。

此外，您可以在字符串中指定占位符，并在运行时稍后通过如下定义字符串来替换它们：

**<data name="FileNotFound">**

**<value>The specified file {0} can not be found.</value>**

**</data>**

**94**

第 6 章 ■ 可全球化的页面

稍后，当您检索前面的字符串时，只需使用 `String.Format` 方法，用任何运行时特定的值对其进行自定义即可。

来自 Visual Studio .NET 的一点帮助

资源文件会发生什么？如果您使用的是 Visual Studio .NET，它会将 `.resx` 文件编译成 `.resources` 文件（二进制格式）并将它们嵌入到程序集中。

此外，如果它找到一个名称包含区域设置说明符的 `.resx` 文件，例如前面提到的 `SR.es.resx`，这个 `.resx` 文件也会被编译并嵌入，但这次是嵌入到*附属程序集*（一个仅包含资源而不包含任何代码的程序集）中。这个*附属程序集*将以主程序集命名，但包含在以区域设置标识符命名的子文件夹中。

如果您没有使用 Visual Studio .NET 作为您的 IDE，您也并非完全无计可施。您只需要做一些额外的工作，包括使用命令行编译器 `vbc.exe` 编译和嵌入 `.resx` 文件。



请注意，虽然可以将资源文件不实际嵌入程序集而直接使用，但对于 ASP.NET 应用程序来说，这种做法并不推荐，因为它会破坏 XCOPY 部署。

SR 模式

.NET 框架本身及其上运行的大多数应用程序都遵循一种非正式的“SR 模式”来处理资源。该模式包含一个通常命名为 `SR` 的辅助类，该类实现了*单例*模式。让我们从类声明开始，详细了解一下它。

**Friend NotInheritable Class SR**

**Private resources As ResourceManager**

**Private Shared singleton As SR**

**Private Shared SyncRoot As New Object**

如你所见，它被声明为 `NotInheritable` 和 `Friend`，因为它不应该被继承，并且，它只应在声明它的程序集内部可访问，因为任何其他程序集中的代码都不应关心我们的任何可本地化资源。

接下来是两个构造函数的实现，一个用于实例，一个用于类型本身。第一个构造函数将确保私有成员字段 `singleton` 被设置为 `Nothing`。第二个共享构造函数将创建一个 `ResourceManager` 类型的实例，传递 `"SR"` 作为资源的根名称，并将包含 `SR` 类型的程序集作为资源的主程序集。

第 6 章 ■ 可全球化的页面

**95**

**Shared Sub New()**

**SR.singleton = Nothing**

**End Sub**

**Friend Sub New()**

**Me.resources = New ResourceManager("SR", MyBase.GetType.Module.Assembly)** **End Sub**

我们刚才提到将要实现*单例*模式，这在下面的函数中完成：

**Private Shared Function GetSingleton() As SR**

**If SR.singleton Is Nothing Then**

**SyncLock (SyncRoot)**

**If SR.singleton Is Nothing Then**

**SR.singleton = New SR**

**End If**

**End SyncLock**

**End If**

**Return SR.singleton**

**End Function**

这个函数确保每次调用它时，我们都能得到完全相同的 `SR` 实例。为了阻止创建多个实例，我们添加了一个 `if` 语句和适当的锁定代码。

然后，我们有一个实用函数，给定一个键，它将通过名为 `resources` 的私有成员字段访问 `ResourcesManager` 类的 `GetString` 方法，返回关联的字符串。

**Public Shared Function GetString(ByVal name As String) As String** **Dim res As SR = SR.GetSingleton**

**If (res Is Nothing) Then**

**Return Nothing**

**End If**

**Return res.resources.GetString(name)**

**End Function**

为了使事情更简单，我们可以根据需要拥有任意多个用于访问本地化字符串的属性；以下代码使用键 `WelcomeText` 和 `GoodByeText` 提供了对两个字符串的快速访问：

**96**

第 6 章 ■ 可全球化的页面

**Public Shared ReadOnly Property WelcomeText() As String** **Get**

**Return SR.GetString("WelcomeText")**

**End Get**

**End Property**

**Public Shared ReadOnly Property GoodbyeText() As String** **Get**

**Return SR.GetString("GoodbyeText")**

**End Get**

**End Property**

**End Class**

这些属性非常简单，无需过多解释。它们将允许我们以如下方式访问本地化字符串：**Dim str As String**

**str = SR.WelcomeText**

而不是下面这种更容易出错且“无类型”的方式：**Dim str As String**

**str = SR.GetString("WelcomeText")**

需要注意的是，并非每个字符串都应该放入资源文件，只有那些需要本地化的字符串才应该放进去。那些无法从本地化中受益的字符串（例如，一个众所周知的注册表键）更适合作为类型的常量出现，而不是放入资源文件。

**演示**

我们将提供一个快速示例，展示如何使用这个类作为我们页面的基类，使它们自动可本地化。我们将使用 ASP.NET Calendar 控件和代码，从一个页面访问之前定义的两个资源字符串，并展示全球化在实践中的应用。

我们将展示如何从带有代码隐藏文件的页面中使用基类。以下是 TestGlobalizablePage.aspx 页面：

**<%@ Page Language="vb" AutoEventWireup="false"** ➥

**Codebehind="TestGlobalizablePage.aspx.vb" Inherits="TestGlobalizablePage" %>**

**<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">**

第 6 章 ■ 可全球化的页面

**97**

**<html>**

**<head>**

**<title>测试可全球化页面</title>**

**</head>**

**<body>**

**<form id="Form1" method="post" runat="server">**

**<P><asp:Label id="Label1"**

**runat="server">标签</asp:Label></P>**

**<P><asp:calendar id="Calendar1"**

**runat="server"></asp:calendar></P>**

**<asp:Label id="Label2" runat="server">标签</asp:Label>**

**</form>**

**</body>**

**</html>**

以下是代码隐藏文件 testI18N.aspx.vb：

**Imports System.Resources**

**Public Class TestGlobalizablePage**

**Inherits Apress.Toolkit.GlobalizablePage**

**Protected WithEvents Label1 As System.Web.UI.WebControls.Label** **Protected WithEvents Label2 As System.Web.UI.WebControls.Label** **Protected WithEvents Calendar1 As System.Web.UI.WebControls.Calendar** **Public Overrides Function InitSupportedCultures() As String()** **Dim langs() As String = {"it", "pt", "es"}**

**Return langs**

**End Function**

**Private Sub InitializeComponent()**

**End Sub**

**Private Sub Page_Load(ByVal sender As System.Object, _**

**ByVal e As System.EventArgs) Handles MyBase.Load**

**Label1.Text = SR.WelcomeText**

**Label2.Text = SR.GoodbyeText**

**End Sub**

**End Class**

![Image 18](img/index-111_1.png)

**98**

第 6 章 ■ 可全球化的页面

如你所见，我们在代码隐藏文件中所做的全部工作就是声明该类继承自 `GlobalizablePage`，然后重写 `InitSupportedCultures()` 方法以返回我们网站支持的语言。在这个例子中，我们选择提供西班牙语 (es)、葡萄牙语 (pt) 和意大利语 (it) 的日历。

现在，按照之前的方式配置浏览器（首选美国英语，但允许西班牙语），当我们查看页面时，会在浏览器中看到图 6-2 所示的窗口。

**图 6-2.** *以西班牙语提供资源*

如你所见，Calendar 控件以及两个定义的资源字符串都以西班牙语显示——这是我们的第二选择语言，但只是该网站支持的众多语言之一。

现在，如果我们通过如下方式修改 `InitSupportedCultures` 来添加对英语区域性的支持：

**Public Overrides Function InitSupportedCultures() As String()** **Dim langs() As String = {"en", "it", "pt", "es"}**

**Return langs**

**End Function**

在重新编译并浏览页面后，我们将看到其输出为英语，如图 6-3 所示。

![Image 19](img/index-112_1.png)

第 6 章 ■ 可全球化的页面

**99**

**图 6-3.** *以英语提供资源*

**局限性**

这个类有一个你需要了解的细微局限性：设置当前线程区域性的逻辑是在 `Page.OnInit` 方法中运行的。这个方法——与 `OnLoad` 和 `OnPreRender` 等其他 `OnXXX` 方法不同——仅在所有子控件对应的 `OnInit` 方法运行*之后*才运行。这意味着我们在任何控件的 `OnInit` 方法中可能编写的任何代码，都将在为运行线程设置适当的区域性*之前*运行。虽然这不是一个很大的局限性——因为你几乎总是可以将任何依赖代码移到 `OnLoad` 中——但这是一个你应该充分意识到的问题。



一个更大的限制在于，我们的方法（即基于 Page 的基类）要求所有页面都继承自一个自定义类。由于 .NET 仅支持单继承，这意味着你无法将此功能集成到必须继承自其他来源的页面中。此外，我们还假设你只想让页面感知全球化，而忽略可能存在的任何其他处理程序。例如，你可能有一个提供图像文件的自定义处理程序；按照我们当前的方法，这个处理程序（它仅实现了 `IHttpHandler` 接口，并未派生自我们的自定义类）将无法从你之前看到的特性中受益。如果这是你的情况，那么你可以放弃基于 Page 的类方法，并将相关代码迁移到应用程序级别的事件中，例如 `Application_BeginRequest` 和 `Application_EndRequest`，无论处理程序类型如何（无论是 Page 还是你可能拥有的任何自定义处理程序），这些事件都将始终执行。

**100**

第 6 章 ■ 可全球化的页面

**扩展**

如果你的网站访问者的母语是法语，但她也会说英语（并且你的网站原生语言是英语，但提供了法语翻译版本），那么你应该使用哪种语言？在我们的实现中，用户将获得她的首选语言——法语。但如果法语翻译不完整或质量参差不齐，既然她可能理解英语，那么提供英语版本给她不是更好吗？

为了在这些情况下改进我们的服务，我们可以对我们发布的每个网站版本的质量进行评级——就像浏览器根据期望质量的相对降级来对客户端的每个偏好进行评级一样。因此，我们网站的英语版本可能具有 1.0 的质量等级，但我们的法语翻译（缺少某些功能，仅提供部分内容）只值 0.3。现在，当来自浏览器的请求到达时，其法语偏好标记为 1.0，英语偏好为 0.5，我们可以通过将我们该语言版本的质量乘以用户对该语言的偏好质量来评估这两种组合。在这种情况下，法语总体得分为 0.3（0.3 × 1.0），英语得分为 0.5（1.0 × 0.5），因此我们应该向他们发送英语版本。

第 7 章

■ ■ ■

验证控件

**对**于任何构建接受用户输入的表单的 Web 开发人员来说，快速高效地验证它们（在用户犯错时尽量减少干扰），同时确保输入数据的严格完整性，并非一项简单的任务。

既然微软已经通过一组内置的验证控件接管了 Web 表单输入控件的验证，这场战斗似乎已经结束。然而，存在许多问题使得它们不适合所有可能的需求。一个非常重要的方面是，它们仅为 IE 浏览器提供客户端 JavaScript 验证。其他浏览器总是需要回发来执行服务器端验证代码。内置的可扩展性机制涉及创建新的验证控件并重写方法，这可能会变得相当复杂。此外，所提供的验证控件不区分区域性，限制了它们在国际化环境中的应用。

为了使表单的验证架构具有可扩展性，它必须为开发人员提供良好的设计时支持，但同时，它必须允许工作的功能划分，将验证例程留给负责业务逻辑的人员，而不是 Web 和控件设计人员。此外，控件必须具有高度响应性，尽可能在用户输入时做出反应，告知他们犯的任何错误，并防止在表单上输入无效数据。

我们将构建一个满足所有这些要求的验证系统，该系统可以轻松扩展，并利用高级 JavaScript 功能来提供一个尽可能类似于服务器端事件和类模型的客户端环境。

**101**

**102**

第 7 章 ■ 验证控件

**场景**

微软的验证控件提供了非常基本的功能，例如必填字段、比较测试和通用数据类型约束。然而，通过自定义验证来扩展功能涉及为服务器端和客户端验证创建代码，而验证库不提供任何帮助。客户端 JavaScript 对象、函数和方法可能完全被 VB .NET 开发人员忽略，并且可能需要学习曲线才能获得高度响应的 Web 表单。显然，路径是制作一个更好的 JavaScript 库来帮助开发人员，并通过使用执行验证的自定义类来提供可扩展性。这样，我们将显著提高开发人员的生产力，并允许在整个企业范围内使用完全自定义的验证库。

该库必须支持在输入信息时捕获用户错误，同时还必须为 .NET 开发人员提供一个熟悉的环境，包含像 `Char`、`String` 和 `CultureInfo` 这样的类，这些类对于非平凡的客户端验证是绝对不可或缺的。

**技术**

我们将创建一个 ASP.NET 自定义控件，该控件将实现 .NET `System.Web.UI.IValidator` 接口。这将使我们能够与现有的验证控件和验证摘要控件无缝集成。我们将在页面级别使用方法来将我们的控件注册为验证器，这样页面开发人员就不必处理新的接口。他只需请求 `Page.IsValid` 即可获得正确的答案。

要执行的验证方法将在单独的类中实现，这些类将实现我们的自定义 `IValidationProvider` 接口。通过使用接口，我们允许第三方库利用我们的基础设施。

每个 VB .NET 开发人员都会熟悉诸如 `Char` 或 `String` 之类的 .NET 类，但 VB .NET 语言和 JavaScript 语言之间存在显著差异。

`Char` 类型在 JavaScript 中甚至不存在。我们将利用 JavaScript 有限的面相对象（OO）特性来重新创建这些对象，并使它们在客户端可用，从而允许 .NET 开发人员像往常一样使用他们已经熟悉的类。这涉及广泛使用 JavaScript 原型机制来构建对象。

我们将使用 `System.Globalization` 命名空间中的类来实现支持国际化的验证。国际化的关键类是 `CultureInfo`，因此我们也将把它复制为一个 JavaScript 对象，将 .NET 全球化功能的一些强大之处带到客户端。

最后，浏览器的事件模型与 .NET 的事件模型之间存在重大差异。此外，不同浏览器之间也存在差异。我们将处理这些不一致之处，并重新创建一个事件处理模型，用于自定义验证类

第 7 章 ■ 验证控件

**103**

中，这些类会发出类似于 .NET 事件处理程序的 JavaScript 代码。我们将为它们提供熟悉的 `sender` 和 `e` 参数，这些参数具有与 .NET 对应参数相同的属性。自定义验证类的开发人员可以发出与其服务器端 VB .NET 代码非常相似的客户端代码。

最后，我们将广泛使用正则表达式，这对于验证和匹配值非常有用。掌握这项技术并不容易，但它为开发人员的工具箱增加了一个重要工具，这不仅是一个广泛实现的功能，而且在 .NET、JavaScript、Java、Perl、PHP 等中几乎完全相同地工作，因此它也将拓宽开发人员超出 .NET 的知识范围。VS .NET 有关于该主题的良好文档，你可以在 http://www.regexplib.com/ 找到示例正则表达式（包括一些非常复杂的）。

JavaScript 库将作为嵌入式资源包含在我们的控件中。

**设计**



为了避免因多个验证控件仅验证算法不同而造成的混乱，我们将验证代码与控件代码分离。因此，我们将只拥有一个验证控件，该控件可根据所需的验证算法进行配置。这与 ASP.NET 内置验证控件的方法截然不同，后者提供了六个不同的控件，每个控件都内嵌了各自的验证逻辑。新的验证架构如图 7-1 所示。

**图 7-1.** *新验证架构的结构* 每个验证算法都封装在实现 `IValidationProvider` 接口的类中。我们提供了设计时支持，以便轻松选择要使用的特定验证。

事件处理已调整为符合 .NET 标准。为此，我们提供了全局事件处理 JavaScript 函数，用于准备传递给验证代码的 `sender` 和 `e` 参数。开发者可以像使用 .NET 中的对应变量一样使用这些变量。在客户端，处理过程如图 7-2 所示。

**104**

第 7 章 ■ 验证控件

**图 7-2.** *客户端的事件处理*

公共库中的 `ValidateOnChange()` 和 `ValidateOnKeyPress()` 函数负责准备要在自定义函数中使用的参数，这些参数由实现 `IValidationProvider` 接口的验证类选择性地发出。如果开发者决定发出 JavaScript 代码，他们可以使用熟悉的 .NET 事件处理模型。该函数甚至具有与 .NET 的 `CancelEventHandler` 和 `KeyPressEventHandler` 类相同的签名和行为，并带有相应的 `CancelEventArgs` 和 `KeyPressEventArgs` 参数。

我们在客户端重新创建了 `Char`、`String` 和 `CultureInfo` 对象，以便自定义验证函数可以随时使用它们。它们使用 JavaScript 原型机制来创建对象，对于 `CultureInfo`，其 `DateTimeFormat`、`NumberFormat` 和 `TextInfo` 属性也会被创建。

`Char` 和 `String` 的实现只是 .NET 类的 JavaScript 实现。它们使用 JavaScript 代码来复制其功能。它们始终具有相同的功能，因此被放置在嵌入的公共库中。

另一方面，`CultureInfo` 是动态的，因为它取决于 Web 应用程序正在运行的区域性（如果控件的 `CultureAware` 设置为 `False`）或客户端的区域性。因此，它被实现为以 JavaScript 对象形式转储相关属性。这样，它保持了与其 .NET 对应对象相同的布局。

在客户端，我们也重构了验证器控件，以便能够以面向对象的方式处理其 `IsValid`、`ErrorMessage` 和其他属性。服务器控件发出代码来创建此类型的对象，并传递在服务器端设置的初始值。公共库负责初始化该对象并将其保存在页面的验证器列表中。

Microsoft 的验证控件不是在用户输入时显示错误，而是仅在焦点离开当前控件或提交表单时显示错误。这种“先填完所有内容再看错误”的方法显然有改进空间。如前所述，我们的目标是提供即时反馈。为此，我们需要将客户端逻辑附加到我们想要验证其内容的控件的 `onchange` 和 `onkeypress` 事件上。

第 7 章 ■ 验证控件

**105**

这里需要考虑的一个细节是，要验证的控件可以是 HTML 服务器控件、派生自 `WebControl` 的类，或者更准确地说，是任何实现了 `ValidationPropertyAttribute` 属性的类（如 ASP.NET 验证基础结构所定义）。但是，基类 `Control` 没有我们可以用来添加值的 `Attributes` 集合，那么我们该如何处理它们呢？解决方案是在预渲染处理程序中检查要验证的控件是否实现了 `IAttributeAccessor`，而 `HtmlControl` 和 `WebControl` 派生类都实现了该接口。如果实现了，我们就添加 JavaScript 事件处理程序；否则，该控件将不会使用 `onchange` 和 `onkeypress` 事件来提供这种改进的用户体验。

**实现**

我们的验证器控件将包含在一个类库中。创建一个新的类库项目，并从项目属性中移除默认命名空间。添加对 `System.Design.dll` 和 `System.Web.dll` 的引用。

首先，我们将创建 `IValidationProvider` 接口，任何提供客户端和服务器端验证功能的类都将实现该接口，并且我们的控件将通过它与自定义验证逻辑进行交互。第一个成员定义了要在服务器上调用的 `Validate()` 方法。

**Imports System.Web.UI**

**Imports System.ComponentModel**

**Imports System.Web.UI.WebControls**

**Imports System.Globalization**

**Imports System.ComponentModel.Design**

**Imports System.Reflection**

**Imports System.Text**

**Imports System.IO**

**Namespace Apress.Toolkit.Validation**

**Public Interface IValidationProvider**

**Function Validate(ByVal validator As ValidatorControl, _**

**ByVal value As String) As Boolean**

以下函数告知验证器控件我们是否提供了客户端脚本：**Function HasScriptForChange() As Boolean**

**Function HasScriptForKeyPress() As Boolean**

**106**

第 7 章 ■ 验证控件

以下方法输出用于验证文本框中输入的整个值的客户端脚本。客户端 JavaScript 函数具有与 `CancelEventHandler` 委托相同的签名。`ValidatorControl` 类会自动生成函数签名。

**Function GetScriptForChange(ByVal validator As ValidatorControl) _**

**As String**

以下方法输出用于验证文本框中输入的每次按键的客户端脚本。客户端 JavaScript 函数具有与 `KeyPressEventHandler` 委托相同的签名。`ValidatorControl` 类会自动生成函数签名。

**Function GetScriptForKeyPress( _**

**ByVal validator As ValidatorControl) As String**

**End Interface**

**End Namespace**

我们使用 `HasXX` 方法来避免发出空的 JavaScript 代码。这类似于 .NET 中 `TypeConverters` 的实现，您很快就会看到。

为了方便实现者，我们将提供一个抽象（`MustInherit`）类，其中包含所有方法的默认实现。因此，派生类只需重写所需的方法。以下是抽象的 `BaseValidationProvider` 类：**Namespace Apress.Toolkit.Validation**

**Public MustInherit Class BaseValidationProvider**

**Implements IValidationProvider**

**Public Overridable Function Validate( _**

**ByVal validator As ValidatorControl, _**

**ByVal value As String) As Boolean _**

**Implements IValidationProvider.Validate**

**Return True**

**End Function**

**Public Overridable Function HasScriptForChange() As Boolean _**

**Implements IValidationProvider.HasScriptForChange**

**Return False**

**End Function**

**Public Overridable Function HasScriptForKeyPress() As Boolean _**

**Implements IValidationProvider.HasScriptForKeyPress**

**Return False**

**End Function**

第 7 章 ■ 验证控件

**107**

**Public Overridable Function GetScriptForChange( _**

**ByVal validator As ValidatorControl) As String _**

**Implements IValidationProvider.GetScriptForChange**

**Return String.Empty**

**End Function**

**Public Overridable Function GetScriptForKeyPress( _**

**ByVal validator As ValidatorControl) As String _**

**Implements IValidationProvider.GetScriptForKeyPress**

**Return String.Empty**

**End Function**

**End Class**



它仅提供一个空骨架，该骨架始终向服务器端的 Validate 方法返回 True，并且不返回 JavaScript 代码。我们稍后将看到具体的实现。

让我们看看使用这些类的验证控件。

该控件继承自 Label，并实现了 .NET 的 IValidator 接口，以便与内置的验证基础设施集成。

**<DefaultProperty("ErrorMessage"),** ➥

**ToolboxData("<{0}:ValidatorControl runat=server></{0}:ValidatorControl>")> _**

**Public Class ValidatorControl**

**Inherits Label**

**Implements IValidator**

与 ASP.NET 验证的集成是通过在控件初始化的适当阶段注册和注销我们的控件来实现的，如下所示：**Protected Overrides Sub OnInit(ByVal e As System.EventArgs)** **MyBase.OnInit(e)**

**'将此验证器添加到页面的集合中。**

**Page.Validators.Add(Me)**

**...**

**End Sub**

**Protected Overrides Sub OnUnload(ByVal e As System.EventArgs)**

**'从集合中移除我们自己。**

**Page.Validators.Remove(Me)**

**MyBase.OnUnload(e)**

**End Sub**

**108**

第 7 章 ■ 验证控件

稍后我们将在 OnInit() 方法中添加更多代码。

通过将控件添加到页面的 Validators 集合中，页面框架将自动使用它来确定页面验证状态，填充任何可用的 ValidationSummary 控件，等等。System.Web.UI.IValidator 接口是 ASP.NET 和我们控件之间的桥梁。它具有以下成员：

Public Interface IValidator

Public Property ErrorMessage() As String

Public Property IsValid() As Boolean

Public Sub Validate()

End Interface

当调用 Validate 方法时，必须相应地更新 IsValid 属性。然后，ASP.NET 页面会将 ErrorMessage 添加到页面上存在的任何 ValidationSummary 中，并相应地设置 Page.IsValid 属性。

我们对属性的实现很直接。

**Dim _isvalid As Boolean = True**

**Dim _assembly As String = String.Empty**

**Dim _type As String = String.Empty**

**Dim _control As String**

**Dim _display As ValidatorDisplay = ValidatorDisplay.Static** **Dim _cultureaware As Boolean = True**

**Dim _info As CultureInfo**

**<Browsable(False)> _**

**Public Property ErrorMessage() As String _**

**Implements IValidator.ErrorMessage**

**Get**

**Return MyBase.Text**

**End Get**

**Set(ByVal value As String)**

**MyBase.Text = value**

**End Set**

**End Property**

**<Browsable(False), DesignerSerializationVisibility( _**

**DesignerSerializationVisibility.Hidden)> _**

**Public Property IsValid() As Boolean Implements IValidator.IsValid** **Get**

**Return _isvalid**

**End Get**

**Set(ByVal value As Boolean)**

第 7 章 ■ 验证控件

**109**

**_isvalid = value**

**End Set**

**End Property**

我们将 ErrorMessage 属性映射到控件的继承属性 Text，并将其从属性浏览器中隐藏，以避免给开发人员造成混淆；通过这样做，我们认为我们简化了 Microsoft 提供的设计，无论错误消息可能显示在何处，都只提供一个单一的错误消息（标签或摘要消息）。IsValid 属性既从属性浏览器隐藏，也从序列化过程（生成 HTML 源代码标签）中隐藏，并返回在 Validate 方法中更新的私有变量的值，如下所示：**Public Sub Validate() Implements IValidator.Validate**

**Dim val As IValidationProvider**

**Me.IsValid = True**

**val = Me.GetValidator()**

**Try**

**Me.IsValid = val.Validate(Me, GetControlValue())**

**Catch e As Exception**

**Page.Trace.Warn("Apress.Toolkit.Validation", _**

**String.Format("Validator {0}.{1} threw an exception.", _**

**Me.AssemblyName, Me.TypeName), e)**

**Me.IsValid = False**

**End Try**

**End Sub**

请注意，我们根据调用由辅助方法 GetValidator() 检索到的 IValidationProvider 对象中的 Validate 方法的结果来更新属性，我们稍后将看到该方法。我们向其传递控件本身 (Me) 和要验证的控件上设置的值，该值由辅助方法 GetControlValue() 检索，我们稍后也会看到。

Catch 块提供了关于验证类实现如何分配给验证控件的提示。我们公开了 AssemblyName 和 TypeName 属性，它们定义了用于为此控件执行验证的类。GetValidator() 方法使用它们来实例化并返回相应的类。

**Private Shared LoadedValidators As New Hashtable()**

**Private Function GetValidator() As IValidationProvider** **If Me.AssemblyName = String.Empty Then**

**Throw New ArgumentException("AssemblyName property not set.")** **End If**

**110**

第 7 章 ■ 验证控件

**Dim val As IValidationProvider**

**If Not LoadedValidators.ContainsKey(Me.TypeName) Then**

**val = CType(Activator.CreateInstance(Me.AssemblyName, _**

**Me.TypeName).Unwrap(), IValidationProvider)**

**LoadedValidators.Add(Me.TypeName, val)**

**Else**

**val = CType(LoadedValidators(Me.TypeName), _**

**IValidationProvider)**

**End If**

**Return val**

**End Function**

我们保留一个已实例化验证器的静态列表，以避免创建多个验证器实例。这应该有助于提高性能。每个项的关键字是 TypeName 属性，它包含类的完全限定名称。如果在预加载的列表中未找到该类，我们将使用 Activator 类创建一个实例。

在我们查看 GetControlValue() 方法之前，我们必须了解我们公开的 ControlToValidate 属性，该属性允许开发人员选择页面上要验证的控件。

此属性只是目标控件的 ID，但为了提供内置验证器所具有的下拉控件，我们利用了属性定义上的特性。

**<DefaultValue(""), _**

**Description("要验证的控件的 ID。"), _**

**TypeConverter(GetType(ValidatedControlConverter)), _**

**Category("行为")> _**

**Public Property ControlToValidate As String**

**Get**

**Return _control**

**End Get**

**Set(ByVal value As String)**

**_control = value**

**End Set**

**End Property**

TypeConverter 特性是在设计时实现图 7-3 所示功能的特性。

![Image 20](img/index-124_1.png)

第 7 章 ■ 验证控件

**111**

**图 7-3.** *浏览* ValidatorControl *的属性* 但是，例如，转换器如何知道文本框可以用于 ControlToValidate 属性，而 HyperLink 控件却不能？验证器又如何知道要使用目标控件的哪个属性？秘密在于应用于文本框和其他希望成为验证源的控件的一个特性。以下是应用于 TextBox 控件的特性：

**<ValidationProperty("Text")>**

**Public Class TextBox Inherits WebControl, IPostBackDataHandler** ValidatedControlConverter 会查看页面上的控件，并且只显示列表中那些具有此特性的控件。因此，GetControlValue() 方法也需要检索此特性，以便知道从哪个属性获取值。此方法在检索属性值之前，首先使用辅助方法定位控件。

**Private Function GetControlToValidate() As Control**

**If Me.ControlToValidate = String.Empty Then**

**Throw New ArgumentException( _**

**Me.ID & ".ControlToValidate 未设置。")**

**End If**

**112**

第 7 章 ■ 验证控件

**Dim ctl As Control = Page.FindControl(Me.ControlToValidate)** **If ctl Is Nothing Then**

**Throw New ArgumentException( _**

**String.Format("要验证的控件 {0} 未找到。", _**

**Me.ControlToValidate))**

**End If**

**Return ctl**

**End Function**



我们使用页面的 `FindControl()` 方法来定位正确的控件实例并返回它。现在，让我们来看一下 `GetControlValue()` 方法，如下所示：**Private Function GetControlValue() As String**

**Dim ctl As Control = Me.GetControlToValidate()**

**Dim val As ValidationPropertyAttribute**

**val = CType(TypeDescriptor.GetAttributes( _**

**ctl).Item(GetType(ValidationPropertyAttribute)), _**

**ValidationPropertyAttribute)**

**If val Is Nothing Then**

**Throw New ArgumentException( _**

**"Control to validate " & Me.ControlToValidate & _**

**"isn't a valid source for validation.")**

**End If**

**Dim prop As PropertyDescriptor = _**

**TypeDescriptor.GetProperties(ctl).Item(val.Name)**

**Return CType(prop.GetValue(ctl), String)**

**End Function**

`TypeDescriptor` 类提供了一种从对象检索属性的方法，并返回一个 `AttributeCollection` 实例。我们使用该类的 `Item` 索引器属性，传入我们正在查找的属性类型，如果该属性存在于对象中，则会被返回。

检索到该属性后，我们结合 `TypeDescriptor` 对象使用 `ValidationPropertyAttribute.Name` 属性来检索 `PropertyDescriptor`，从而可以通过 `GetValue()` 方法访问属性值。

强制开发者记住并输入要使用的类的完全限定类型名称并不好。因此，我们采用一种类似于 `ValidatedControlConverter` 提供的机制，来预加载并筛选要在下拉列表中显示的类型。我们首先必须创建自定义的 `TypeConverter`，如下所示：

第 7 章 ■ 验证控件

**113**

**Public Class ValidatorTypeConverter**

**Inherits TypeConverter**

**Public Overloads Overrides Function _**

**GetStandardValuesSupported( _**

**ByVal context As ITypeDescriptorContext) As Boolean**

**Return True**

**End Function**

**Public Overloads Overrides Function _**

**GetStandardValuesExclusive( _**

**ByVal context As ITypeDescriptorContext) As Boolean**

**Return True**

**End Function**

**Public Overloads Overrides Function GetStandardValues( _**

**ByVal context As ITypeDescriptorContext) _**

**As StandardValuesCollection**

**Dim val As ValidatorControl = _**

**CType(context.Instance, ValidatorControl)**

**If val.AssemblyName = String.Empty Then Return Nothing** **Dim svc As ITypeResolutionService = _**

**CType(context.GetService( _**

**GetType(ITypeResolutionService)), _**

**ITypeResolutionService)**

**If svc Is Nothing Then Return Nothing**

首先，我们使用 `context` 参数将当前正在使用的 `Instance` 属性强制转换为 `ValidatorControl` 类型。从宿主检索到的服务用于检查对指定程序集的现有引用。这在 ASP.NET Web Matrix 中同样有效。

有了可用的服务，我们可以请求它返回程序集对象，如下所示：**Dim name As New AssemblyName()**

**name.Name = val.AssemblyName**

**Dim asm As [Assembly] = svc.GetAssembly(name)**

**If asm Is Nothing Then Return Nothing**

接下来我们要做的是遍历程序集中的所有类型，查找那些实现了我们的 `IValidationProvider` 接口且不是抽象（`MustInherit`）的类型。

**Dim list As System.Collections.ArrayList = _**

**New System.Collections.ArrayList()**

**Dim types() As Type = asm.GetTypes()**

**114**

第 7 章 ■ 验证控件

**Dim t As Type**

**For Each t In types**

**If Not t.IsAbstract And _**

**t.FindInterfaces([Module].FilterTypeName, _**

**"IValidationProvider").Length <> 0 Then** **list.Add(t.FullName)**

**End If**

**Next**

**Return New StandardValuesCollection(list)**

**End Function**

**End Class**

最后，我们只需返回有效值的集合。此转换器必须通过一个属性与 `TypeName` 属性关联。

**< TypeConverter(GetType(ValidatorTypeConverter)), _**

**Description("The class implementing the validation code."), _**

**Category("Validator"), DefaultValue("")> _**

**Property TypeName() As String**

**Get**

**Return _type**

**End Get**

**Set(ByVal value As String)**

**_type = value**

**End Set**

**End Property**



`AssemblyName` 属性必须手动输入，因为遗憾的是，`ITypeResolutionService` 并未提供检索当前项目所有引用程序集的方法。

**<Description("包含实现验证代码的类的程序集名称。" & _**

**"请使用"引用"文件夹中显示的名称。"), _**

**Category("验证器"), DefaultValue("")> _**

**Property AssemblyName() As String**

**Get**

**Return _assembly**

**End Get**

**Set(ByVal value As String)**

**_assembly = value**

**End Set**

**End Property**

第 7 章 ■ 验证控件

**115**

我们的控件支持一个 `CultureAware` 属性，用于指定它应假定使用客户端浏览器的区域设置还是应用程序的区域设置。

**<Description("使控件在验证值时感知客户端区域设置。"), Category("外观")> _**

**Public Property CultureAware() As Boolean**

**Get**

**Return _cultureaware**

**End Get**

**Set(ByVal value As Boolean)**

**_cultureaware = value**

**End Set**

**End Property**

基于此属性，以下代码初始化了另一个属性 `Culture`：**Protected Overrides Sub OnInit(ByVal e As System.EventArgs)** **MyBase.OnInit(e)**

**Page.Validators.Add(Me)**

**If Not CultureAware Then**

**Me.Culture = CultureInfo.CurrentCulture**

**Else**

**Me.Culture = CultureInfo.CreateSpecificCulture( _**

**context.Request.UserLanguages(0))**

**End If**

**End Sub**

然后，`Culture` 属性保存了要在验证代码中使用的 `CultureInfo` 对象，如下所示：

**<Browsable(False)> _**

**Public Property Culture() As CultureInfo**

**Get**

**Return _info**

**End Get**

**Set(ByVal value As CultureInfo)**

**_info = value**

**End Set**

**End Property**

如前所述，此对象将被转储为 JavaScript 对象，供客户端代码使用。但在我们继续讨论脚本处理和库之前，先来看一下渲染过程。

**116**

第 7 章 ■ 验证控件

与内置控件一样，我们的控件提供了一个 `Display` 属性，允许在发现错误时自定义控件的外观。请参阅 .NET 文档，了解此属性支持的不同设置。

**<Description("验证器的显示方式。"), _**

**Category("外观"), DefaultValue(ValidatorDisplay.Static)> _**

**Public Property Display() As ValidatorDisplay**

**Get**

**Return _display**

**End Get**

**Set(ByVal value As ValidatorDisplay)**

**_display = value**

**End Set**

**End Property**

此值会导致在渲染时向控件添加不同的属性。这是在重写的 `AddAttributesToRender()` 方法中执行的，如下所示：**Protected Overrides Sub AddAttributesToRender( _**

**ByVal writer As System.Web.UI.HtmlTextWriter)**

**If CType(Me, IComponent).Site Is Nothing Then**

**Select Case Me.Display**

**Case ValidatorDisplay.None**

**Me.Style.Add("display", "none")**

**Case ValidatorDisplay.Dynamic**

**If Not IsValid Then**

**Me.Style.Add("display", "inline")**

**Else**

**Me.Style.Add("display", "none")**

**End If**

**Case ValidatorDisplay.Static**

**If Not IsValid Then**

**Me.Style.Add("visibility", "visible")** **Else**

**Me.Style.Add("visibility", "hidden")** **End If**

**End Select**

**End If**

**MyBase.AddAttributesToRender(writer)**

**End Sub**

第 7 章 ■ 验证控件

**117**

将控件强制转换为 `IComponent` 允许我们检查 `Site` 属性，该属性仅在控件在设计时使用时才被设置。这样我们就避免了控件在设计时变得不可见。关于渲染的最后一点是如何向控件添加验证事件处理程序以进行验证。首先，我们在重写的 `OnLoad()` 方法中为控件的 `PreRender` 事件添加处理程序。

**Protected Overrides Sub OnLoad(ByVal e As System.EventArgs)** **InitializeScripts()**

**MyBase.OnLoad(e)**

**AddHandler GetControlToValidate().PreRender, _**

**New EventHandler(AddressOf OnTargetPreRender)**

**End Sub**

请注意，仅当验证类为这些事件发出代码时，才需要添加这些事件。我们在事件处理程序中检查这一点，如下所示：



**Private Sub OnTargetPreRender(ByVal sender As Object, _**

**ByVal e As EventArgs)**

**Dim val As IValidationProvider = Me.GetValidator()**

**Dim ctl As IAttributeAccessor**

**If (TypeOf sender Is IAttributeAccessor) Then**

**ctl = CType(sender, IAttributeAccessor)**

**If val.HasScriptForChange() Then**

**ctl.SetAttribute("onchange", _**

**"return ValidateOnChange(event);")**

**End If**

**If val.HasScriptForKeyPress() Then**

**ctl.SetAttribute("onkeypress", _**

**"return ValidateOnKeyPress(event);")**

**End If**

**End If**

**End Sub**

我们使用 `System.Web.UI.IAttributeAccessor` 接口来兼容任何实现该接口的控件，从而为我们的实现增加灵活性。我们利用 `IValidationProvider` 提供的方法来决定是否添加这些属性。

请注意，我们的处理方式与之前看到的 `TypeConverter` 类似，后者使用 `GetStandardValuesSupported` 方法来判断是否需要调用 `GetStandardValues` 方法。

我们稍后将了解 `ValidateOnChange` 和 `ValidateOnKeyPress` 函数的作用。

**118**

第 7 章 ■ 验证控件

将脚本作为资源嵌入程序集已在第 2 章中介绍过，因此我们仅展示在呈现之前提取库的代码。有关此代码及脚本注册机制的说明，请参阅 `Spinner` 控件。

**Shared ValidatorLibScript As String**

**Shared GlobalKey As String = GetType(ValidatorControl).FullName** **Shared CultureKey As String = GlobalKey + "Culture"**

**Shared Sub New()**

**Dim asm As [Assembly] = [Assembly].GetExecutingAssembly()** **If Not asm Is Nothing Then**

**Dim resource As String = "ValidatorLib.js"**

**Dim stm As Stream = asm.GetManifestResourceStream(resource)** **If Not stm Is Nothing Then**

**Try**

**Dim reader As StreamReader = New StreamReader(stm)**

**ValidatorLibScript = reader.ReadToEnd()**

**reader.Close()**

**Catch e As Exception**

**Throw New ApplicationException( _**

**String.Format("无法为 {1} 提取 {0}。", _**

**resource, GlobalKey), e)**

**Finally**

**CType(stm, IDisposable).Dispose()**

**End Try**

**End If**

**End If**

**End Sub**

如前所述，主要的脚本处理例程是 `InitializeScripts`，它在 `OnLoad()` 方法重写中被调用。该方法首先检查是否应该呈现脚本，即客户端浏览器是否支持，这封装在以下 `RenderScripts` 方法中：**Private Function RenderScripts() As Boolean**

**Return (Context.Request.Browser.EcmaScriptVersion.Major >= 1 _**

**And Context.Request.Browser.EcmaScriptVersion.Minor >= 2 _**

**And Context.Request.Browser.W3CDomVersion.Major >= 1)** **End Function**

现在让我们看看 `InitializeScripts()` 方法的内部实现。该方法相当冗长，因此我们将逐一查看每个逻辑块。

第 7 章 ■ 验证控件

**119**

**Private Sub InitializeScripts()**

**If Not RenderScripts() Then Return**

**Dim sb As StringBuilder**

**If Not Page.IsClientScriptBlockRegistered(CultureKey) Then** **sb = New StringBuilder()**

**sb.Append("<script language=""javascript"">")** **sb.Append(ControlChars.NewLine)**

**CreateStartupCurrentInfo(sb)**

**sb.Append("</script>")**

**Page.RegisterClientScriptBlock(CultureKey, sb.ToString())** **End If**

`CreateStartupCurrentInfo()` 辅助方法稍后将展示。简而言之，它会将 `Culture` 属性的所有相关属性转储为一个 JavaScript 对象，正如我们所说。我们使用 `CultureKey` 字符串作为注册它的键，因为每个页面只需发出一次。此外，`IsClientScriptBlockRegistered` 检查使我们免于重复执行相同的字符串拼接操作。

**If Not Page.IsClientScriptBlockRegistered(GlobalKey) Then** **Page.RegisterClientScriptBlock(GlobalKey, ValidatorLibScript)** **End If**



此行注册了我们将要使用的公共库。该库保存在我们在 Shared 构造函数中加载的 Shared ValidatorLibScript 变量中。以下代码负责发出所选验证器类提供的代码。该代码发出具有以下结构的 JavaScript 函数：

<script language="javascript">

function Changekey

{

[IValidationProvider.GetScriptForChange]

}

ApressToolkitValidator.prototype.Change[key] = Change[key]; function KeyPresskey

{

[IValidationProvider.GetScriptForKeyPress]

}

ApressToolkitValidator.prototype.KeyPress[key] = KeyPress[key];

</script>

键值是不带点的控件的 TypeName（验证类的限定名称）。请注意，这些函数被添加到一个在公共库中定义的特殊对象类型中。

**120**

第 7 章 ■ 验证控件

现在，我们姑且将其视为验证控件的客户端表示形式。

原型机制允许直接在 ApressToolkitValidator JavaScript 对象的实例上调用这些方法。因此，由 IValidationProvider 实现生成的代码可以使用 `this` 关键字来引用当前正在执行的验证器。这样，如果需要，它可以查询其 IsValid、ErrorMessage 和其他属性。

以下是生成输出的代码：

**Dim val As IValidationProvider = GetValidator()**

**Dim key As String = Me.TypeName.Replace(".", "")** **If Not Page.IsStartupScriptRegistered(key) Then**

**sb = New StringBuilder()**

**sb.Append("<script language=""javascript"">")** **sb.Append(ControlChars.NewLine)**

**If val.HasScriptForChange() Then**

**sb.Append("function Change").Append(key)**

**sb.Append("(sender, e)").Append(ControlChars.NewLine)** **sb.Append("{").Append(ControlChars.NewLine)**

**sb.Append(val.GetScriptForChange(Me))**

**sb.Append(ControlChars.NewLine).Append("}")**

**sb.Append(ControlChars.NewLine)**

**sb.Append("ApressToolkitValidator.prototype.Change")** **sb.Append(key).Append(" = Change").Append(key)** **sb.Append(";").Append(ControlChars.NewLine)**

**sb.Append(ControlChars.NewLine)**

**End If**

**If val.HasScriptForKeyPress() Then**

**sb.Append("function KeyPress").Append(key)**

**sb.Append("(sender, e)").Append(ControlChars.NewLine)** **sb.Append("{").Append(ControlChars.NewLine)**

**sb.Append(val.GetScriptForKeyPress(Me))**

**sb.Append(ControlChars.NewLine).Append("}")**

**sb.Append(ControlChars.NewLine)**

**sb.Append("ApressToolkitValidator.prototype.KeyPress")** **sb.Append(key).Append(" = KeyPress").Append(key)** **sb.Append(";").Append(ControlChars.NewLine)**

**sb.Append(ControlChars.NewLine)**

**End If**

第 7 章 ■ 验证控件

**121**

**sb.Append("</script>")**

**If (val.HasScriptForChange() Or _**

**val.HasScriptForKeyPress()) And _**

**TypeOf GetControlToValidate() Is IAttributeAccessor Then** **Page.RegisterStartupScript(key, sb.ToString())**

**Else**

**Page.RegisterStartupScript(key, String.Empty)**

**End If**

**End If**

请注意，函数和原型扩展每个验证器类型（键）仅发出一次。这是因为类型本身不会改变。相反，会添加验证器的新实例。这在以下代码中展示：**sb = New StringBuilder()**

**sb.Append("<script language=""javascript"">")** **sb.Append(ControlChars.NewLine)**

**sb.Append("AddValidator(")**

**sb.Append("""").Append(Me.ControlToValidate).Append(""",")** **sb.Append("""").Append(Me.ErrorMessage).Append(""",")** **sb.Append("""").Append(Me.Display.ToString()).Append(""",")** **sb.Append(Me.IsValid.ToString().ToLower()).Append(",")** **sb.Append( _**

**val.HasScriptForKeyPress().ToString().ToLower()).Append(",")** **sb.Append( _**

**val.HasScriptForChange().ToString().ToLower()).Append(",")** **sb.Append("""").Append(Me.ClientID).Append(""",")** **sb.Append("""").Append(key).Append(""");")** **sb.Append(ControlChars.NewLine).Append("</script>")** **Page.RegisterStartupScript(Me.ClientID, sb.ToString())** **End Sub**



我们将其注册为一个启动脚本，放置在页面底部。以下输出由代码生成（经过了一些格式化处理）：

<script language="javascript">

AddValidator(

[ControlToValidate],

[ErrorMessage],

[Display],

[IsValid],

[IValidationProvider.HasScriptForKeyPress()],

**122**

第 7 章 ■ 验证控件

[IValidationProvider.HasScriptForKeyPress()],

[ClientID],

[key]);

</script>

`AddValidator()` 函数位于公共库中，负责维护页面上的验证控件列表及其目标。

我们控件的最后一个方法用于转储 `CultureInfo` 对象，该方法在我们刚刚看到的 `InitializeScripts` 方法开头被调用。

**Private Sub CreateStartupCurrentInfo( _**

**ByRef builder As StringBuilder)**

**Dim n As String = ControlChars.NewLine**

**builder.Append(n).Append("var CultureInfo;").Append(n)** **Me.DumpProperties(builder, String.Empty, "CultureInfo", _**

**Culture)**

**Me.DumpProperties(builder, "CultureInfo", "DateTimeFormat", _**

**Culture.DateTimeFormat)**

**Me.DumpProperties(builder, "CultureInfo", "NumberFormat", _**

**Culture.NumberFormat)**

**Me.DumpProperties(builder, "CultureInfo", "TextInfo", _**

**Culture.TextInfo)**

**End Sub**

此方法调用了另一个辅助方法来执行实际的转储操作，该方法接收 `StringBuilder`、要生成的 JavaScript 变量名、要附加代码的属性以及要转储的对象，如下所示：

**Private Sub DumpProperties( _**

**ByRef builder As StringBuilder, _**

**ByRef varName As String, _**

**ByRef propName As String, _**

**ByVal value As Object)**

**Dim props As PropertyInfo()**

**Dim prop As PropertyInfo**

**Dim n As String = ControlChars.NewLine**

**builder.Append(n).Append("function ").Append(propName)** **builder.Append("() {").Append(n)**

**props = value.GetType().GetProperties( _**

**BindingFlags.Instance Or BindingFlags.Public)**

第 7 章 ■ 验证控件

**123**

**For Each prop In props**

**If prop.PropertyType.IsValueType Then**

**If prop.PropertyType Is GetType(Char) Or _**

**prop.PropertyType.IsEnum Then**

**builder.Append(ControlChars.Tab).Append("this.")** **builder.Append(prop.Name).Append(" = """)** **builder.Append(prop.GetValue(value, Nothing))**

**builder.Append(""";").Append(n)**

**ElseIf prop.PropertyType Is GetType(Boolean) Then**

**builder.Append(ControlChars.Tab).Append("this.")** **builder.Append(prop.Name).Append(" = ")**

**builder.Append(prop.GetValue( _**

**value, Nothing).ToString().ToLower())**

**builder.Append(";").Append(n)**

**Else**

**builder.Append(ControlChars.Tab).Append("this.")** **builder.Append(prop.Name).Append(" = ")**

**builder.Append(prop.GetValue(value, Nothing))**

**builder.Append(";").Append(n)**

**End If**

**ElseIf prop.PropertyType Is GetType(String) Then**

**builder.Append(ControlChars.Tab).Append("this.")** **builder.Append(prop.Name).Append(" = """)** **builder.Append(prop.GetValue(value, Nothing))**

**builder.Append(""";").Append(n)**

**ElseIf prop.PropertyType.IsArray Then**

**'我们能否输出数组值？目前来说并不关键。**

**End If**

**Next**

**builder.Append("}").Append(n)**

**If varName <> String.Empty Then _**

**builder.Append(varName).Append(".")**

**builder.Append(propName)**

**builder.Append( _**

**" = new ").Append(propName).Append("();").Append(n)** **End Sub**

**End Class**

**End Namespace**

这段代码大量使用了反射来遍历对象的属性，并获取它们的名称和值。关键的一行是

**124**

第 7 章 ■ 验证控件

props = value.GetType().GetProperties( _

BindingFlags.Instance Or BindingFlags.Public)

它请求传入对象的公共实例属性。然后我们简单地遍历并构建将属性添加到 `this` 关键字的代码行。为了更好地理解此方法生成的内容，请查看生成的转储结果。

<script language="javascript">

var CultureInfo;

function CultureInfo() {

this.LCID = 1033;

this.Name = "en-US";

this.DisplayName = "English (United States)";



this.NativeName = "English (United States)";

this.EnglishName = "English (United States)";

this.TwoLetterISOLanguageName = "en";

this.ThreeLetterISOLanguageName = "eng";

this.ThreeLetterWindowsLanguageName = "ENU";

this.IsNeutralCulture = false;

this.UseUserOverride = true;

this.IsReadOnly = false;

}

CultureInfo = new CultureInfo();

function NumberFormat() {

this.CurrencyDecimalDigits = 2;

this.CurrencyDecimalSeparator = ".";

this.IsReadOnly = false;

this.CurrencyGroupSeparator = ",";

this.CurrencySymbol = "$";

this.NaNSymbol = "NaN";

this.CurrencyNegativePattern = 0;

this.NumberNegativePattern = 1;

this.PercentPositivePattern = 0;

this.PercentNegativePattern = 0;

this.NegativeInfinitySymbol = "-Infinity";

this.NegativeSign = "-";

this.NumberDecimalDigits = 2;

this.NumberDecimalSeparator = ".";

this.NumberGroupSeparator = ",";

this.CurrencyPositivePattern = 0;

this.PositiveInfinitySymbol = "Infinity";

第 7 章 ■ 验证控件

**125**

this.PositiveSign = "+";

this.PercentDecimalDigits = 2;

this.PercentDecimalSeparator = ".";

this.PercentGroupSeparator = ",";

this.PercentSymbol = "%";

this.PerMilleSymbol = "‰";

}

CultureInfo.NumberFormat = new NumberFormat();

...

</script>

对于 `CultureInfo.DateTimeFormat` 和 `CultureInfo.TextInfo` 属性，也会生成类似的代码。请查阅 .NET Framework 文档，了解这些对象及其如何反映区域性特定信息。

由于这段代码的生成，任何 JavaScript 代码（无论是公共库还是自定义验证器实现）都可以通过以下方式全局访问 `CultureInfo` 对象：

var CultureInfo;

当该对象被实例化时，`CultureInfo` 构造函数会将我们之前看到的所有属性附加到该对象上，使其立即可供使用该变量的 JavaScript 代码调用。

function CultureInfo() {

//附加属性

}

CultureInfo = new CultureInfo();

因此，以下 JavaScript 代码将显示当前区域性的显示名称：alert(CultureInfo.DisplayName);

接下来，对 `NumberFormat` 函数执行相同的过程，但这次不是创建一个新对象，而是将其作为 `CultureInfo` 变量的一个属性附加，并作为参数传递给 `DumpProperties` 方法。

function NumberFormat() {

//附加属性

}

CultureInfo.NumberFormat = new NumberFormat();

在此调用之后，以下代码将显示当前货币符号：alert(CultureInfo.NumberFormat.CurrencySymbol);

**126**

第 7 章 ■ 验证控件

请注意，对象的属性调用和查询方式与在 .NET 中类似。当我们创建一些示例验证器实现时，将会看到这一点的巨大好处。服务器端代码现已完成。接下来，我们继续讲解客户端 JavaScript 代码。

**JavaScript 库**

请查看提供的 `ValidatorLib.js` 文件。该文件首先创建了一个与 .NET 中 `Char` 类等效的 JavaScript 对象，这对于验证目的非常有用，因为它提供了多种方法来检查单个字符的类型，主要用于 `onkeypress` 事件处理程序。

**<script language="javascript">**

**<!--**

**/*******************************************************

**/* .NET Char 类的等效实现。**

**/****************************************************/**

**function Char()**

**{**

**}**

**Char.IsDigit = function (c) { return /^\d$/.test(c); };** **Char.IsLetter = function (c) { return /^[a-zA-Z_,\s]$/.test(c); };** **Char.IsLetterOrDigit = function (c) { return this.IsDigit(c) || this.IsLetter(c);**

**};**

**Char.IsLower = function (c)**

**{**

**return c == c.toLowerCase();**

**};**

**Char.IsNumber = function (c)**

**{**

**var reg = "^[0-9";**

**reg += "\\" + CultureInfo.NumberFormat.NumberDecimalSeparator;** **reg += "\\" + CultureInfo.NumberFormat.NumberGroupSeparator;** **reg += "\\" + CultureInfo.NumberFormat.NegativeSign;** **reg += "\\" + CultureInfo.NumberFormat.PositiveSign;** **reg += "]$";**

**return new RegExp(reg).test(c);**

**};**

**Char.IsUpper = function (c)**

**{**

**return c == c.toUpperCase();**

**};**



**Char.IsWhitespace = function (c) { return c = " "; };**

第 7 章 ■ 验证控件

**127**

**/*******************************************************

**/* Char 对象结束**

**/****************************************************/**

这次我们没有将方法注册到对象的原型上，因此这些方法成为共享方法。所有方法都接收一个参数，即待检查的字符。

请注意 `IsNumber` 方法如何利用服务器控件发出的 `CultureInfo` 对象，使函数具备区域感知能力。它还大量使用正则表达式，将字符与预定义模式进行匹配。有了这个对象，我们可以编写如下代码：

alert(Char.IsDigit("a")); // 显示 'false'

alert(Char.IsLetter("a") && Char.IsLower("a")); // 显示 'true'

采用相同的方法来重新创建 .NET 的 `String` 对象。不过，这次我们必须给它起一个不同的名称，因为 `String` 已经是 JavaScript 的一种类型。

**function NetString(value)**

**{**

**this._value = value;**

**this.Intern = value;**

**this.Length = value.length;**

**this.Empty = "";**

**this.Whitespace = " ";**

**}**

**function Chars(index)**

**{**

**return new NetString(this.Intern.charAt(index));**

**}**

**function EndsWith(value)**

**{**

**return this.Intern.substring(**

**this.Intern.length - value.length,**

**this.Intern.length) == value;**

**}**

**function Equals(value)**

**{**

**return this.Intern == value;**

**}**

**function IndexOf(value)**

**{**

**return this.Intern.indexOf(value);**

**}**

**128**

第 7 章 ■ 验证控件

**function IndexOfAny(anyOf)**

**{**

**var pos;**

**for (i = 0; i < this.Intern.length; i++)**

**{**

**for (j = 0; j < anyOf.length; j++)**

**{**

**if (this.Intern.charAt(i) == anyOf[j])**

**return i;**

**}**

**}**

**return -1;**

**}**

**//其他方法定义。**

`Intern` 属性提供了对底层 JavaScript `String` 对象的访问。我们实现了一些 .NET `String` 的方法和属性，因此你也可以利用 .NET 框架文档来了解每个方法的功能。

为了让开发者能够透明地使用 JavaScript `String` 对象的方法，我们还提供了直通方法。

**function charAt(index) { return this.Intern.charAt(index); }**

**function charCodeAt(index) {**

**return this.Intern.charCodeAt(index);**

**}**

**//其他方法定义。**

所有方法稍后都会被添加到原型中。

**NetString.prototype.Chars = Chars;**

**NetString.prototype.EndsWith = EndsWith;**

**NetString.prototype.Equals = Equals;**

**NetString.prototype.IndexOf = IndexOf;**

**NetString.prototype.IndexOfAny = IndexOfAny;**

**//其他方法原型化。**

**//注册 String 方法的直通。**

**NetString.prototype.charAt = charAt;**

**NetString.prototype.charCodeAt = charCodeAt;**

**//其他方法原型化。**

第 7 章 ■ 验证控件

**129**

`NetString` 对象用于（除其他用途外）构建事件处理程序的 `sender` 和 `e` 参数。这样，自定义验证算法的开发者就可以使用与 .NET 对应方法相似的熟悉方法。

接下来是验证器对象的定义，如下所示：

**function ApressToolkitValidator(controlToValidate, errorMessage,** **display, isValid, validateKeyPress, validateChange,**

**id, functionName)**

**{**

**this.ControlToValidate = controlToValidate;**

**this.ErrorMessage = errorMessage;**

**this.Display = display;**

**this.IsValid = isValid;**

**this.ValidateChange = validateChange;**

**this.ValidateKeyPress = validateKeyPress;**

**this.Id = id;**

**this.FunctionName = functionName;**

**this.ValidatorControl = document.getElementById(id);**

**}**

**function RefreshState()**

**{**

**//隐藏/显示标签。**

**if (this.Display == "None") return;**

**if (this.Display == "Dynamic")**

**this.ValidatorControl.style.display =**

**this.IsValid ? "none" : "inline";**

**if (this.Display == "Static")**

**this.ValidatorControl.style.visibility =**

**this.IsValid ? "hidden" : "visible";**

**}**



**ApressToolkitValidator.prototype.RefreshState = RefreshState;** 请注意，正是验证器对象本身保存了对其所验证控件的引用。

这样一来，代码的其余部分就变得简单多了，如下所示：

**//用于保存验证器的全局变量**

**var ApressToolkitValidators = new Array();**

**//在页面中注册一个新的验证器**

**function AddValidator(controlToValidate, errorMessage,** **display, isValid, validateKeyPress, validateChange,**

**id, functionName)**

**130**

第 7 章 ■ 验证控件

**{**

**var arr = null;**

**//首先定位目标控件的验证器数组。**

**for (i = 0; i < ApressToolkitValidators.length; i++)**

**{**

**if (ApressToolkitValidators[i] == controlToValidate)**

**{**

**arr = ApressToolkitValidators[i].Elements;**

**break;**

**}**

**}**

**//如果没有找到，则立即创建一个新数组。**

**if (arr == null)**

**{**

**arr = new Array();**

**var t = new String(controlToValidate);**

**t.Elements = arr;**

**//数组中的键就是控件 ID 本身。**

**ApressToolkitValidators.push(t);**

**}**

**var val = new ApressToolkitValidator(controlToValidate,** **errorMessage, display, isValid, validateKeyPress,**

**validateChange, id, functionName);**

**//将新的验证器添加到目标控件的验证器数组中。**

**arr.push(val);**

**}**

全局变量 `ApressToolkitValidators` 为每个附加了验证器的控件保存一个 `String` 对象。这里的关键行是，我们向 `String` 对象添加了一个 `Elements` 数组属性，用于保存实际的验证器实例：`var t = new String(controlToValidate);`

`t.Elements = arr;`

从现在开始，这个带有控件 ID 的字符串对象额外拥有一个 `Elements` 属性，该属性包含一个已分配验证器的数组。在这里，我们可以体会到 JavaScript 对象模型的灵活性。回想一下，`AddValidator` 函数是从服务器控件发出的，其参数对应于控件自身的属性。

第 7 章 ■ 验证控件

**131**

当我们为要验证的控件添加事件处理程序时，为文本框生成的输出类似于以下内容：

`<input name="txtAge" type="text" id="txtAge" onchange=➥ "return ValidateOnChange(event);" onkeypress="return ValidateOnKeyPress(event);" />`

`ValidateOnChange` 函数的定义如下：

**//如果任何一个验证器返回 false，则整个事件被取消。**

**function ValidateOnChange(e)**

**{**

**var sender = PrepareSender(e);**

**var argument = PrepareChangeArgument(e);**

**var validators = new Array();**

**var cancel = false;**

**//检索当前控件的验证器列表。**

**for (i = 0; i < ApressToolkitValidators.length; i++)**

**{**

**if (ApressToolkitValidators[i] == sender.id)**

**{**

**validators = ApressToolkitValidators[i].Elements;**

**break;**

**}**

**}**

**//对每个验证器调用验证方法。**

**for (i = 0; i < validators.length; i++)**

**{**

**var validator = validators[i];**

**//执行相应的函数。**

**if (validator.ValidateChange)**

**{**

**//重置取消标志。**

**argument.Cancel = false;**

**//调用: validator.Changekey;**

**eval("validator.Change" + validator.FunctionName +**

**"(sender, argument);");**

**//如果事件被取消，整个函数也将被取消。**

**if (argument.Cancel) cancel = true;**

**//更新验证器显示。**

**132**

第 7 章 ■ 验证控件

**validator.RefreshState();**

**}**

**}**

**return !cancel;**

**}**

首先，我们检索正在验证的控件的验证器元素数组。接着，我们遍历它们，如果它们的 `ValidateChange` 属性设置为 `true`（由服务器控件发送），我们就使用 `eval()` JavaScript 方法来调用验证函数（同样，该函数由服务器控件代表所使用的 `IValidationProvider` 实现发送）。请注意，代码会检查 `argument.Cancel` 属性的状态，该属性可以在验证器类生成的函数中设置，用于取消事件，就像在 VB 中操作一样。



.NET（即该处理程序中的 `e.Cancel`）。

在查看 PrepareXXX 方法之前，我们先看看 ValidateOnKeyPress 函数，因为它与之前的函数几乎相同。

**//如果任何一个验证器返回 false，则整个事件被取消。**

**function ValidateOnKeyPress(e)**

**{**

**var sender = PrepareSender(e);**

**var argument = PrepareKeyPressArgument(e);**

**var validators = new Array();**

**var cancel = false;**

**//检索当前控件的验证器列表。**

**for (i = 0; i < ApressToolkitValidators.length; i++)**

**{**

**if (ApressToolkitValidators[i] == sender.id)**

**{**

**validators = ApressToolkitValidators[i].Elements;**

**break;**

**}**

**}**

**//对每个验证器调用验证方法。**

**for (i = 0; i < validators.length; i++)**

**{**

**var validator = validators[i];**

**//执行相应的函数。**

**if (validator.ValidateKeyPress)**

**{**

**//重置 Handled 标志。**

**argument.Handled = false;**

第 7 章 ■ 验证控件

**133**

**//调用：validator.KeyPresskey;**

**eval("validator.KeyPress" + validator.FunctionName +**

**"(sender, argument);");**

**//如果事件已被处理，则必须取消。**

**if (argument.Handled) cancel = true;**

**validator.RefreshState();**

**}**

**}**

**return !cancel;**

**}**

请注意，唯一的区别在于，现在它会检查 `validator.ValidateKeyPress` 属性，并调用 `validator.KeyPress[key]` 事件处理函数。根据 .NET 委托定义，它现在使用 `argument.Handled` 标志，而不是之前的 `Cancel` 标志。

现在，我们来看看这两个函数都使用的 PrepareSender 函数。

**/* sender 对象将提供对 Text 属性的访问，*/**

**/* 以及（如果源元素中可用）Value 属性的访问 */**

**function PrepareSender(e)**

**{**

**var sender;**

**if (!e) var e = window.event;**

**if (e.srcElement != undefined)**

**sender = e.srcElement;**

**else**

**sender = e.target;**

**//Value 可能与 Text 不同，例如在 Select 元素中。**

**if (sender.value != undefined)**

**sender.Value = new NetString(sender.value);**

**else**

**sender.Value = "";**

**if (sender.text != undefined)**

**sender.Text = new NetString(sender.text);**

**else**

**sender.Text = sender.Value;**

**return sender;**

**}**

**134**

第 7 章 ■ 验证控件

我们考虑了 Mozilla FireFox 和 IE 浏览器在事件处理程序接收的事件对象实现上的差异。我们添加了 Text 和 Value 属性，以便在自定义处理程序中使用。

PrepareChangeArgument 函数初始化传递给由 `IValidationProvider` 实现发出的 ChangeXXX 自定义处理程序的参数，如下所示：

**/* e 事件参数将提供 Cancel 属性。 */**

**/* 请查阅 .NET 文档中关于 CancelEventArgs 的内容 */**

**function PrepareChangeArgument(e)**

**{**

**if (!e) var e = window.event;**

**var arg = new Object();**

**//默认情况下，事件继续传递。**

**arg.Cancel = false;**

**return arg;**

**}**

请注意，返回的值只是一个包含单个属性 `Cancel` 的空对象，该属性在处理程序中用于标记事件的取消。

PrepareKeyPressArgument 函数稍微复杂一些。

**/* e 事件参数将提供 .NET 中对应的 */**

**/* Handled（用于取消事件）和 KeyChar 属性。请查阅 */**

**/* .NET 文档中关于 KeyPressEventArgs 的内容。此外，我们还提供 */**

**/* 一个 KeyCode 属性。IsControl 是 FireFox 的变通方案。 */**

**function PrepareKeyPressArgument(e)**

**{**

**if (!e) var e = window.event;**

**var arg = e;**

**var key;**

**//默认情况下，事件应该继续传递。**

**arg.Handled = false;**

**//IE 没有定义 which 事件属性。**

**if (e.which == undefined)**

**key = e.keyCode;**

**else**

**//在 NS6+/Mozilla 中，如果是字母数字键则使用 charCode，**

**//如果不是则使用 keyCode。**

**key = (e.charCode != 0) ? e.charCode : e.keyCode;**

第 7 章 ■ 验证控件

**135**

**arg.KeyChar = String.fromCharCode(key);**

**arg.KeyCode = key;**



**if (e.charCode == 0 || e.altKey || e.ctrlKey)**

**arg.IsControl = true;**

**else**

**arg.IsControl = false;**

**return arg;**

**}**

**</script>**

这里的代码对浏览器有更强的感知能力。它考虑到了这样一个事实：即使按键是控制键，FireFox 也会将 `onkeypress` 事件发送给控件。因此，我们添加了一个 `IsControl` 属性，以便向自定义验证器的开发者暴露这一事实。

如果我们再次审视之前看到的处理流程，现在就能理解它是如何通过服务器控件生成的 JavaScript 与我们构建的公共库之间的紧密协作来实现的。现在我们可以稍微扩展一下这个示意图，如图 7-4 所示。

**图 7-4.** *客户端事件处理的深入剖析*

**136**

第 7 章 ■ 验证控件

之所以能够在实际的验证器上调用服务器端生成的验证函数，是因为我们将其添加到了 `ApressToolkitValidator` 原型本身中。

最后，是时候构建我们的基础验证控件了。我们仍然需要开发一些验证提供程序类，但我们的基础验证器已经完成了。

**演示**

现在基础设施已经就位，让我们来看看实际的验证器实现，从一个简单的 `IntegerValidator` 类开始。

**Imports Microsoft.VisualBasic**

**Imports System**

**Imports System.Text**

**Namespace Apress.Toolkit.Validation**

**Public Class IntegerValidator**

**Inherits BaseValidationProvider**

**Public Overrides Function Validate( _**

**ByVal validator As ValidatorControl, _**

**ByVal value As String) As Boolean**

**Try**

**Convert.ToInt32(value)**

**Return True**

**Catch**

**Return False**

**End Try**

**End Function**

服务器端版本非常简单。它只是尝试将接收到的值转换为 `Int32`。客户端代码则需要更多工作，尤其是因为字符串拼接。

**Public Overrides Function HasScriptForChange() As Boolean** **Return True**

**End Function**

**Public Overrides Function HasScriptForKeyPress() As Boolean** **Return True**

**End Function**

**Public Overrides Function GetScriptForChange( _**

**ByVal validator As ValidatorControl) As String**

第 7 章 ■ 验证控件

**137**

**'---- 预期输出 ----**

**'if (parseInt(sender.Text) != sender.Text) e.Cancel = true;**

**'if (e.Cancel) this.IsValid = false;**

**'else this.IsValid = true;**

**'-------------------------**

**Dim sb As New StringBuilder()**

**sb.Append(ControlChars.Tab)**

**sb.Append( _**

**"if (parseInt(sender.Text) != sender.Text) e.Cancel = true;")** **sb.Append(ControlChars.NewLine).Append(ControlChars.Tab)** **sb.Append("if (e.Cancel) this.IsValid = false;")** **sb.Append(ControlChars.NewLine)**

**sb.Append(ControlChars.Tab)**

**sb.Append("else this.IsValid = true;")**

**Return sb.ToString()**

**End Function**

请注意，我们使用 `sender.Text` 属性来获取控件的新值，并注意如何通过将 `e.Cancel` 属性设置为 `true` 来取消事件。我们还通过直接调用 `this.IsValid` 来更新验证器状态，因为该函数是在验证器自身内部执行的。

这是 VB .NET 程序员可能会羡慕 C# 开发者的场景之一；同样的函数在 C# 中看起来会是这样：

public override string GetScriptForChange(ValidatorControl validator)

{

return

@"if (parseInt(sender.Text) != sender.Text) e.Cancel = true; if (e.Cancel) this.IsValid = false;

else this.IsValid = true;";

}

这是因为 C# 支持字符串字面量的概念，由字符串前的 `@` 符号标识。该字符串可以跨越多行而不会引起编译器报错。

希望 VB .NET 将来也能支持这一点。现在我们来看看剩下的方法。

**Public Overrides Function GetScriptForKeyPress( _**

**ByVal validator As ValidatorControl) As String**

**'---- 预期输出 ----**

**'if (!Char.IsDigit(e.KeyChar) && !e.IsControl) e.Handled = true;**

**'if (e.IsControl) return;**

**'if (e.Handled) this.IsValid = false;**

**138**

第 7 章 ■ 验证控件



**'else this.IsValid = true;**

**'-------------------------**

**Dim sb As New StringBuilder()**

**sb.Append(ControlChars.Tab)**

**sb.Append("if (!Char.IsDigit(e.KeyChar) && !e.IsControl) " & _**

**"e.Handled = true;")**

**sb.Append(ControlChars.NewLine).Append(ControlChars.Tab)**

**'如果是控制键，则不改变有效状态。**

**sb.Append("if (e.IsControl) return;")**

**sb.Append(ControlChars.NewLine).Append(ControlChars.Tab)**

**'设置 IsValid 标志，以防我们正在取消事件。**

**'这样用户就能得到关于按键问题的提示。**

**sb.Append("if (e.Handled) this.IsValid = false;")** **sb.Append(ControlChars.NewLine)**

**sb.Append(ControlChars.Tab)**

**sb.Append("else this.IsValid = true;")**

**Return sb.ToString()**

**End Function**

**End Class**

**End Namespace**

这里我们利用创建的 Char 对象来确保按键是数字，并相应地更新验证器状态。这就是验证第一个验证类所需的全部内容。

接下来，我们来看一个只允许字母的验证器。以下是 AlphaValidator 的相关方法：

**Public Overrides Function Validate( _**

**ByVal validator As ValidatorControl, _**

**ByVal value As String) As Boolean**

**Return Regex.IsMatch(value, "^[a-zA-Z_,\s]*$")** **End Function**

**Public Overrides Function GetScriptForChange( _**

**ByVal validator As ValidatorControl) As String**

**'---- 预期输出 ----**

**'if (!/^[a-zA-Z_,\s]*$/.test(sender.Text)) e.Cancel = true;**

**'if (e.Cancel) this.IsValid = false;**

**'else this.IsValid = true;**

**'-------------------------**

**Dim sb As New StringBuilder()**

**sb.Append(ControlChars.Tab)**

第 7 章 ■ 验证控件

**139**

**sb.Append( _**

**"if (!/^[a-zA-Z_,\s]*$/.test(sender.Text)) e.Cancel = true;")** **sb.Append(ControlChars.NewLine).Append(ControlChars.Tab)** **sb.Append("if (e.Cancel) this.IsValid = false;")** **sb.Append(ControlChars.NewLine)**

**sb.Append(ControlChars.Tab)**

**sb.Append("else this.IsValid = true;")**

**Return sb.ToString()**

**End Function**

**Public Overrides Function GetScriptForKeyPress( _**

**ByVal validator As ValidatorControl) As String**

**'---- 预期输出 ----**

**'if (!Char.IsLetter(e.KeyChar) && !e.IsControl) e.Handled = true;**

**'if (e.Handled) this.IsValid = false;**

**'else this.IsValid = true;**

**'-------------------------**

**Dim sb As New StringBuilder()**

**sb.Append(ControlChars.Tab)**

**sb.Append( _**

**"if (!Char.IsLetter(e.KeyChar) && !e.IsControl) e.Handled = true;")**

**'如果是控制键，则不改变有效状态。**

**sb.Append("if (e.IsControl) return;")**

**sb.Append(ControlChars.NewLine).Append(ControlChars.Tab)**

**'即使按键没有输出，也显示消息，以提供提示。**

**sb.Append("if (e.Handled) this.IsValid = false;")** **sb.Append(ControlChars.NewLine)**

**sb.Append(ControlChars.Tab)**

**sb.Append("else this.IsValid = true;")**

**Return sb.ToString()**

**End Function**

该类利用正则表达式来确保输入字符串中的特定内容。请注意，用于服务器端 .NET 代码的表达式与用于 onchange 客户端 JavaScript 函数的表达式完全相同：`^[a-zA-Z_,\s]*$`。简而言之，它表示在输入开始（^）和结束（$）之间，允许任意数量（*）的小写字母（a-z）、大写字母（A-Z）、下划线（_）或空白字符（\s）。在 JavaScript 中，该表达式用正斜杠（/）括起来，表示一个正则表达式字面量。

我们还提供了 NegativeNumericValidator 和 PositiveNumericValidator，以及一个特别有趣的 CurrencyValidator，它解决了验证本地化货币值这一非常常见的问题。该验证器使用单独的方法来构建正则表达式，这强化了其语言无关性的概念；在 .NET 和 JavaScript 环境中使用相同的正则表达式。

**140**

第 7 章 ■ 验证控件

**Private Function BuildPattern(ByRef val As ValidatorControl) As String**



**构建以下表达式，使用符合区域文化感知的符号：**

**'"^\$?([0-9]{1,3},([0-9]{3},)*[0-9]{3}|[0-9]+)(\.[0-9][0-9])?$"**

**Dim sb As New StringBuilder()**

**Dim i As Integer**

**With val.Culture.NumberFormat**

**sb.Append("^\").Append(.CurrencySymbol)**

**sb.Append("?([0-9]{1,3}\").Append(.CurrencyGroupSeparator)** **sb.Append("([0-9]{3}\").Append(.CurrencyGroupSeparator)** **sb.Append(")*[0-9]{3}|[0-9]+)(\")**

**If (.CurrencyDecimalDigits > 0) Then _**

**sb.Append(.CurrencyDecimalSeparator)**

**'追加数字位数。**

**For i = 1 To .CurrencyDecimalDigits**

**sb.Append("[0-9]")**

**Next**

**sb.Append(")?$")**

**End With**

**Return sb.ToString()**

**End Function**

该表达式允许一个可选的货币符号（与验证器控件的区域文化对应）、一组数字（可选地按三位一组由区域文化的组分隔符分隔），以及最后一个小数分隔符后跟指定位数的数字（如果该位数大于零）。此方法在服务器端和客户端代码中均有使用。

**Public Overrides Function Validate( _**

**ByVal validator As ValidatorControl, _**

**ByVal value As String) As Boolean**

**Return Regex.IsMatch(value, BuildPattern(validator))**

**End Function**

**Public Overrides Function GetScriptForChange( _**

**ByVal validator As ValidatorControl) As String**

**'---- 预期输出 ----**

**'if (!/[BuildPattern]/.test(sender.Text)) e.Cancel = true;**

**'if (e.Cancel) this.IsValid = false;**

**'else this.IsValid = true;**

**'-------------------------**

**Dim sb As New StringBuilder()**

**sb.Append(ControlChars.Tab)**

第 7 章 ■ 验证控件

**141**

**sb.Append("if (!/").Append(BuildPattern(validator))** **sb.Append("/.test(sender.Text)) e.Cancel = true;")** **sb.Append(ControlChars.NewLine).Append(ControlChars.Tab)** **sb.Append("if (e.Cancel) this.IsValid = false;")** **sb.Append(ControlChars.NewLine)**

**sb.Append(ControlChars.Tab)**

**sb.Append("else this.IsValid = true;")**

**Return sb.ToString()**

**End Function**

同样，客户端代码与我们之前看到的非常相似。按键处理程序现在更加复杂，因为我们必须接受客户端区域文化的组分隔符、小数分隔符和货币符号，但只允许后两者在控件值中出现一次。

**Public Overrides Function GetScriptForKeyPress( _**

**ByVal validator As ValidatorControl) As String**

**Dim sb As New StringBuilder()**

**sb.Append(ControlChars.Tab)**

**sb.Append("if (!(Char.IsDigit(e.KeyChar) || ")** **sb.Append( _**

**"(e.KeyChar == CultureInfo.NumberFormat.CurrencyGroupSeparator) || ")** **sb.Append("(e.KeyChar == CultureInfo.NumberFormat.CurrencySymbol" _**

**& "&& sender.Text.IndexOf(CultureInfo.NumberFormat.CurrencySymbol)" _**

**& "== -1) || ")**

**sb.Append("(e.KeyChar == CultureInfo.NumberFormat.CurrencyDecimalSeparator" _**

**& "&& sender.Text.IndexOf(CultureInfo.NumberFormat" _**

**& ".CurrencyDecimalSeparator) == -1)) && ")** **sb.Append("!e.IsControl) e.Handled = true;")**

**'如果是控制键，则不改变有效状态。**

**sb.Append("if (e.IsControl) return;")**

**sb.Append(ControlChars.NewLine).Append(ControlChars.Tab)**

**'即使按键没有输出，也显示消息以提供提示。**

**sb.Append("if (e.Handled) this.IsValid = false;")** **sb.Append(ControlChars.NewLine)**

**sb.Append(ControlChars.Tab)**

**sb.Append("else this.IsValid = true;")**

**Return sb.ToString()**

**End Function**

现在，`CultureInfo.NumberFormat.*` 属性的调用使得代码在纸面上阅读起来有些困难，但请相信我，它在 VS .NET 或 ASP.NET Web Matrix 中看起来很棒！注意

![Image 21](img/index-155_1.png)

**142**

第 7 章 ■ 验证控件

它会将任何不是数字或 `NumberFormat` 对象定义的特殊符号的输入视为无效，并且特别处理了货币符号和小数符号的情况，这些符号通过在当前控件的文本上使用 `IndexOf` 方法仅允许出现一次：`sender.Text.IndexOf([char])`。

**构建测试表单**

我们构建了一个测试表单（名为 `Validation\sample.aspx`，随下载代码提供，位于 Apress 网站下载区 http://www.apress.com），它在 Visual Studio 中如图 7-5 所示。

**图 7-5.** *使用多个* ValidatorControl *实例* 我们还为个人身份证号码使用了一个额外的自定义验证控件。

您可以查看下载包中的代码，以了解更多的客户端验证技术。

我们通过自定义的 `ValidatorConverter` 提供的一个很棒的功能是，在属性浏览器的 `TypeName` 属性中显示一个下拉列表，其中包含所选 `AssemblyName` 中所有有效的类（见图 7-6）。

![Image 22](img/index-156_1.png)

![Image 23](img/index-156_2.png)

第 7 章 ■ 验证控件

**143**

**图 7-6.** *浏览* TypeName *属性* 在运行时，无效值会被按键处理程序拦截，并显示一条消息告知用户按键的问题。图 7-7 显示我们的验证控件与内置的 `ValidationSummary` 以及内置验证控件（例如本例中的 `RequiredFieldValidator`）显示的消息无缝集成。

**图 7-7.** *显示验证错误*

**144**

第 7 章 ■ 验证控件

图 7-7 中发生的情况如下：执行了回发操作，所有字段（除了名称文本框）都包含无效值。服务器端代码捕获了错误并构建了摘要，其中包括我们的自定义验证控件。请注意，最后一个带有个人代码的字段在数据库中未找到，因此显示了该消息。随后，用户尝试在名称字段中输入数字或控制代码，标签便显示了出来。

账户总额字段正在验证货币符号（只允许一个）、可选的组分隔符（本例中未使用）以及小数分隔符（同样只允许一个）。请注意，根据当前区域文化，小数位数只有两位。

**局限性**

我们实现的一个局限性是它实际上并未拦截提交事件，因此无效数据可能实际上被发送到服务器。这对应用程序逻辑来说不是问题，因为服务器端也始终会进行验证。虽然在 IE 中无效值不会让用户离开该字段，但在 FireFox 中这是可能的。由此产生的一个副作用是，当使用内置验证器时，如果浏览器是 IE，并且验证器判定无效，则提交事件将被取消，并且摘要将仅填充内置验证器的消息。

这可以通过增加捕获提交事件并与 ASP.NET 内置验证器和验证摘要控件更紧密交互的能力来解决。

这涉及到处理声明的变量、构建摘要、追加到现有摘要等操作。

我们的 `CurrencyValidator`、`NegativeNumericValidator` 和 `PositiveNumericValidator` 类假设小数分隔符左侧的数字组为三位一组。实际上，`CultureInfo.NumberFormat` 提供了一个数组，其中包含每组数字的位数（同样，.NET 文档是最好的起点）。需要一种方法将此数组转储为生成的 JavaScript 对象的另一个属性，但 .NET 反射使得处理数组及其枚举变得困难。

**扩展**

除了自然扩展新的验证器类以处理日期、负货币值等之外，一个很好的扩展是实现 `String.Format` 方法，接收我们已经转储的 `NumberFormatInfo` 或 `DateFormatInfo`，以根据当前区域设置显示值。

第 7 章 ■ 验证控件

**145**



数字和货币具有额外的正负模式，这些模式可能会改变数值的表示方式，例如，负号可能采用 (n) 模式，这意味着负数应括在括号内。然而，应用这些模式并不容易，因为它们不是正则表达式，而是必须通过查阅 .NET 文档中提供的模式格式表，才能转换为相应模式的任意整数值。

最后，可以实现更大范围的 .NET 对象，因为它们可能为验证提供有用的功能，例如 DateTime 对象，它可以与我们定义的 DateFormatInfo 对象协同工作。

第 8 章

■ ■ ■

图像放大器

**你**可以构建许多交互式服务器控件，本章构建的 ImageMagnifier ASP.NET 自定义控件只是其中之一。用户会看到一个缩略图（可能是一张地图），然后可以交互式地放大他们最感兴趣查看的图像部分。

**场景**

你可能想要使用此控件的典型场景是任何与照片相关的网站（例如那些托管相册、照片博客等的网站）。以相册为例，用户可能首先浏览包含相册不同类别的索引，然后点击某个类别，进入一个显示可用照片缩略图的页面。选择特定照片后，他可以选择放大以查看尽可能多的细节。

我们的 ImageMagnifier 控件可能派上用场的另一个场景是地理地图网站。用户可能首先通过选择一个国家开始搜索，然后通过简单地点击想要查看的确切位置，深入地图寻找城市和街道。高级地理信息系统（GIS）工具，如 Autodesk Map，会查询数据库并检索其中存储的所选地图部分。ImageMagnifier ASP.NET 服务器控件并没有那么复杂，但它可以作为一个起点，你可以在此基础上添加更多面向 GIS 的功能。

**147**

![Image 24](img/index-160_1.png)

**148**

第 8 章 ■ 图像放大器

**技术**

ImageMagnifier ASP.NET 服务器控件使用 .NET Framework 提供的图形设备接口（GDI+）类来动态操作图像。由于我们需要动态交互性，因此会根据用户点击实时生成原始图像的片段。此控件真正展示了 ASP.NET 中丰富的类如何让你在不离开所选的 .NET 语言的情况下执行复杂的编程！

此外，你将学习如何使用继承在现有 Web 控件之上添加额外功能，并创建新控件。

**设计**

我们的设计目标是创建一个控件，当用户点击图像时，该控件会显示图像的放大和拉伸部分。页面开发者将提供一张全尺寸图像（最大可能的缩放级别），并指定一个较小的尺寸（缩略图）来向用户显示图像（见图 8-1）。

**图 8-1.** *同一张图片的缩略图和放大视图* 从图 8-1 中可以看到，用户点击缩略图（左侧图像），然后控件会显示一张与原始图像尺寸相同但已放大以显示图像更详细部分的图像（右侧图像）。

用户可以自由地继续深入查看图像，直到达到最大缩放级别。

第 8 章 ■ 图像放大器

**149**

**控件选择**

构建 ASP.NET 自定义控件有几种方法。一种方法是使用继承并扩展现有控件的功能。.NET Framework 已经提供了一个模拟图像按钮的类，即 ImageButton 类（位于 System.Web.UI.WebControls 命名空间中）。因此，我们将通过扩展 ImageButton 控件来构建我们的 ImageMagnifier 控件。ImageButton 控件提供了 OnClick() 事件处理程序，可以重写该程序以自定义用户点击控件时的行为。此事件处理程序提供了一个 ImageClickEventArgs 参数，其中包含用户鼠标指针的精确 X 和 Y 像素坐标。我们不必从头开始创建服务器控件并从 WebControl 泛型类派生，而是可以从 ImageButton 类派生我们的控件，从而获得前面提到的功能以及其他特性，例如 ImageUrl 属性，该属性对于检索绝对或相对图像路径非常有用。

**临时图像文件**

ImageMagnifier 控件的设计目标之一是它必须能够动态生成图像。因此，用户几乎可以点击图像中的任何位置，因此无法使用预先制作的图像。因此，对于每个用户会话，都会创建一组新的图像。我们将采用的方法是将这些生成的图像存储在服务器上的临时文件夹中。如果网站有大量访问者，则应确保定期清理临时文件夹中的文件，并确保服务器不会耗尽磁盘空间。如果你能接受仅使用 InProc 会话模式的限制，那么你可能希望尝试在附加到 Session_End 事件的处理程序中编写清理代码。如你所知，此事件仅在使用 InProc 会话模式时触发，因此对于其他会话模式，你仍然需要求助于定期清理。

**实现**

让我们创建一个 ImageMagnifier.vb 文件并编写以下代码，从控件所需的所有命名空间开始。除了标准的服务器控件命名空间（如 System.Web.UI、System.Web.UI.WebControls 和 System.ComponentModel）之外，我们还需要导入包含将用于操作图像的 GDI+ 类的命名空间。

**Imports System**

**Imports System.Web.UI**

**Imports System.Web.UI.WebControls**

**Imports System.ComponentModel**

**Imports System.Drawing**

**Imports System.Drawing.Imaging**

**Imports System.Drawing.Drawing2D**

**150**

第 8 章 ■ 图像放大器

我们修改 ImageMagnifier 类定义，使其扩展 ImageButton 类。除了几个私有成员字段外，我们还定义了一个 TempPath 属性。由于图像将实时创建和保存，页面开发者需要分配一个具有*写入*权限的目录，控件将在其中保存临时图像文件；TempPath 属性包含该文件夹的相对路径。另一点值得一提的是 _zoomFactor 变量，它表示放大的倍数。默认情况下，我们将其设置为 2，因此每次用户点击时，图像都会放大 2 倍，并显示相应的片段。

**Namespace Apress.Toolkit**

**Public Class ImageMagnifier**

**Inherits System.Web.UI.WebControls.ImageButton**

**Private _tempPath, _thumbPath, _fileName As String**

**'缩放因子**

**Private _zoomFactor as integer = 2**

**<EditorAttribute(GetType(System.Web.UI.Design.UrlEditor), _**

**GetType(System.Drawing.Design.UITypeEditor))> _**

**Public Property TempPath() As String**

**Get**

**Return Me._tempPath**

**End Get**

**Set**

**Me._tempPath = value**

**End Set**

**End Property**



控件的 `OnLoad()` 方法在其加载时被调用；我们重写此方法以执行其初始化。首先，调用基类的 `OnLoad()` 方法，然后设置用于保存图像片段的临时路径和文件名。在设置临时路径时，我们使用 `Page` 对象的 `MapPath()` 方法，该方法将 URL 映射到相应的文件系统路径。我们还使用 `Path` 类的 `DirectorySeparatorChar` 属性在路径后追加目录分隔符。

文件名使用每个用户唯一的 `SessionID` 以及当前日期和时间的值来构造。这有助于我们在每次生成动态图像时创建一个唯一的文件名。

接下来，我们检查 `ViewState` 集合中是否存在 `originalImageURL` 键的值。如果该值不存在，则表示我们正在首次加载控件，因此我们调用私有方法 `ProcessOriginalImage()` 来执行首次加载 `ImageMagnifier` 控件的一些初始任务。

第 8 章 ■ 图像放大器

**151**

**Protected Overrides Sub OnLoad(e As EventArgs)**

**'调用基类的 OnLoad 方法**

**MyBase.OnLoad(e)**

**'设置临时目录的本地路径**

**Me._thumbPath = Me.Page.MapPath(Me.TempPath) + _**

**System.IO.Path.DirectorySeparatorChar**

**'基于 SessionID 和当前时间设置唯一的文件名**

**Me._fileName = Me.Context.Session.SessionID + _**

**DateTime.Now.Ticks.ToString() + ".jpg"**

**'如果 ViewState 值不存在，则表示我们正在首次加载控件**

**If ViewState("originalImageURL") Is Nothing Then**

**'调用方法以首次加载图像**

**Me.ProcessOriginalImage()**

**End If**

**End Sub**

接下来展示的 `ProcessOriginalImage()` 方法在 `ImageMagnifier` 控件首次加载时被调用。首先，我们将页面开发者指定的图像 URL 保存到 `ViewState` 中，以便稍后在控件回发且 `ImageUrl` 属性更改时使用。然后，我们使用 `Image` 类的共享方法 `FromFile()` 创建一个新的 `Image` 对象，并将文件路径作为参数传递。

创建一个新的委托 `myCallback`，指向方法 `ThumbnailCallback()`（在本列表末尾展示），其类型为 `GetThumbnailImageAbort`。此委托作为参数传递给 `GetThumbnailImage()` 方法，同时传递的还有页面开发者定义的 `ImageMagnifier` 控件的宽度和高度以及一个 `IntPtr.Zero` 值。`Image` 对象的 `GetThumbnailImage()` 方法用于创建指定大小的缩略图。委托和 `IntPtr.Zero` 值本身没有实际用途，但你需要传递它们，因为 .NET Framework 在调用底层 Win32 函数时需要它们。

一旦我们准备好原始图像的缩略图，我们将其宽度和高度存储到 `ViewState` 中，并将缩略图以唯一的文件名保存到临时文件夹。缩略图保存后，通过调用其 `Dispose()` 方法来释放 `Image` 对象。这里需要记住的一个重要点是，.NET Framework 为我们提供了自动内存管理，但就 `Graphics` 对象和文件句柄等资源而言，显式释放资源取决于编码者的判断。因此，我们使用 `Try...Catch...Finally` 块来确保在不再需要 `Image` 资源时立即释放它们。

最后，控件的 `ImageUrl` 属性被更新，指向新保存的缩略图图像。

**152**

第 8 章 ■ 图像放大器

下一个列表中还展示了 `ThumbnailCallback()` 函数；这只是一个返回 `False` 值的虚拟函数。

**Protected Overridable Sub ProcessOriginalImage()**

**'保存用户指定的原始图像的路径**

**ViewState("originalImageURL") = Me.ImageUrl**

**Dim orgImage As System.Drawing.Image = Nothing**

**Dim thumbImage As System.Drawing.Image = Nothing**

**Try**

**'从用户指定的路径构建图像**

**orgImage = _**

**System.Drawing.Image.FromFile(Me.Page.MapPath(Me.ImageUrl))** **Dim myCallback As New _**

**System.Drawing.Image.GetThumbnailImageAbort( _**

**AddressOf ThumbnailCallback)**

**'获取原始图像的缩略图，大小由用户指定**

**thumbImage = _**

**orgImage.GetThumbnailImage( _**

**Convert.ToInt32(Me.Width.Value), _**

**Convert.ToInt32(Me.Height.Value), _**

**myCallback, System.IntPtr.Zero)**

**'将缩略图的高度和宽度保存在 ViewState 中**

**ViewState("newWidth") = thumbImage.Width**

**ViewState("newHeight") = thumbImage.Height**

**'将缩略图保存到临时位置**

**thumbImage.Save(Me._thumbPath + Me._fileName, _**

**ImageFormat.Jpeg)**

**Catch e As Exception**

**'重新抛出异常**

**Throw New Exception("创建 ImageMagnifier 控件时发生异常", e)**

**Finally**

**'切勿忘记释放资源**

**orgImage.Dispose()**

**thumbImage.Dispose()**

**End Try**

第 8 章 ■ 图像放大器

**153**

**'将 ImageUrl 设置为已创建的缩略图图像**

**Me.ImageUrl = Me.TempPath + "/" + Me._fileName** **End Sub**

**Public Function ThumbnailCallback() As Boolean**

**Return False**

**End Function**

由于我们必须在用户点击控件时检索鼠标指针坐标，因此我们必须重写 `OnClick` 事件处理程序并使用 `ImageClickEventArgs` 参数。`ShowZoomImage()` 方法有助于放大并显示原始图像中的正确片段。我们将 `ImageClickEventArgs` 中找到的 X 和 Y 坐标传递给此方法，以便它能够定位用户点击的点。

**Protected Overrides Sub OnClick(e As ImageClickEventArgs)** **Me.ShowZoomImage(e.X, e.Y)**

**End Sub**

`ShowZoomImage()` 方法是大部分处理发生的地方。`ShowZoomImage()` 方法接受将用于检索鼠标指针坐标的 X 和 Y 坐标。代码首先从 GDI+ API 定义了几个私有变量；这些变量被设置为 `Nothing`，以便我们可以在 `Try...Catch...Finally` 块中使用它们。然后，我们检索存储在 `ViewState` 中的原始图像的 URL，并通过调用共享的 `FromFile()` 方法加载 `Image` 对象。先前创建的缩略图的宽度和高度也从 `ViewState` 中恢复，并乘以 `_zoomFactor` 变量，以得出要显示的新缩略图的宽度和高度。

**Protected Overridable Sub ShowZoomImage(ByVal coordX_**

**As Integer, ByVal coordY As Integer)**

**Dim orgImage As System.Drawing.Image = Nothing**

**Dim thumbImage As System.Drawing.Image = Nothing**

**Dim clipImage As System.Drawing.Bitmap = Nothing**

**Dim clipBrush As System.Drawing.TextureBrush = Nothing** **Dim imgGraphics As System.Drawing.Graphics = Nothing**

**Try**

**'检索用户指定的原始图像**

**'原始图像的路径存储在 ViewState 中** **orgImage = _**

**System.Drawing.Image.FromFile( _**

**Me.Page.MapPath( _**

**ViewState("originalImageURL").ToString()))**

**'为新缩略图创建高度和宽度，**

**'应用 2 倍缩放，基于当前缩略图图像** **Dim newWidth As Integer = _**

**154**

第 8 章 ■ 图像放大器

**Integer.Parse(ViewState("newWidth").ToString())_**

*** Me._zoomFactor**

**Dim newHeight As Integer = _**

**Integer.Parse(ViewState("newHeight").ToString()) _**

*** Me._zoomFactor**



一旦我们获得了新图像的宽度和高度，就需要检查它们是否超过了页面开发者提供的原始全尺寸图像的宽度和高度。我们进行此检查是因为不希望放大到超出原始图像尺寸。如果新图像尺寸小于原始图像，我们将再次调用持有原始图像引用的 `Image` 对象的 `GetThumbnailImage()` 方法。新计算出的宽度和高度，连同回调委托和 `IntPtr.Zero` 参数，会被传递给 `GetThumbnailImage()` 方法。如果新图像的尺寸超过了原始图像，我们则让 `thumbImage` 对象引用原始图像，以便显示原始图像的一个裁剪片段。

**If newWidth < orgImage.Width And _**

**newHeight < orgImage.Height Then**

**Dim myCallback As New _**

**System.Drawing.Image.GetThumbnailImageAbort( _**

**AddressOf ThumbnailCallback)**

**thumbImage = orgImage.GetThumbnailImage( _**

**newWidth, _**

**newHeight, _**

**myCallback, System.IntPtr.Zero)**

**Else**

**thumbImage = orgImage**

**End If**

接下来的代码清单为我们的 `ImageMagnifier` 控件执行所需的数学计算。

首先，我们将页面开发者设置的宽度和高度存储到整型变量中，因为这些值在控件属性中是以 `Unit` 类型存储的，每次使用时都将其转换为整型会很麻烦，并且由于重复的类型转换也会导致性能损失。`Unit` 类型的 `Value` 属性返回一个 `double` 值；因此，我们使用 `System.Convert` 类的共享方法 `ToInt32()` 将 `double` 转换为整型。

回顾一下此控件的功能规格说明，我们曾提到：当用户点击缩略图时，会显示一个与缩略图大小相同的、放大后的图像裁剪片段。现在，当用户再次点击以进一步放大图像片段时，我们需要一种方法将所显示片段的鼠标坐标映射到缩略图的实际尺寸。由于我们不确定上一次回发时图像是在哪个位置被裁剪的，因此我们将上一个裁剪矩形的起始坐标存储在 `ViewState` 中。

第 8 章 ■ 图像放大器

**155**

`prevX` 和 `prevY` 变量分别被恢复为上一个裁剪矩形的起始 X 和 Y 坐标。

现在，我们将用户在图像片段中的鼠标点击坐标映射到新缩略图中的相应坐标。你会注意到，`prevX` 和 `prevY` 的值已被分别加到包含用户点击坐标的 X 和 Y 值（作为方法的参数传入）上。为了根据新缩略图尺寸获取点击的 Y 坐标，我们将新缩略图的*高度*乘以用户点击的 Y 坐标，然后除以前一个显示的缩略图的*高度*。我们采用类似的公式来计算根据新缩略图得到的 *X* 坐标，只是这次使用的是*宽度*。

**Dim imgControlWidth As Integer = _**

**Convert.ToInt32(Me.Width.Value)**

**Dim imgControlHeight As Integer = _**

**Convert.ToInt32(Me.Height.Value)**

**'检索上一个裁剪矩形的起始坐标** **Dim prevX As Integer = 0**

**Dim prevY As Integer = 0**

**If Not (ViewState("rectX") Is Nothing) And _**

**Not (ViewState("rectY") Is Nothing) Then**

**'从 ViewState 中解析值**

**prevX = Integer.Parse(ViewState("rectX").ToString())** **prevY = Integer.Parse(ViewState("rectY").ToString())** **End If**

**'获取裁剪路径**

**'根据用户点击的点，将 X 和 Y 坐标映射到新创建的缩略图上**

**Dim y As Integer = CInt(thumbImage.Height * (coordY + prevY) /_**

**Integer.Parse(ViewState("newHeight").ToString()))** **Dim x As Integer = CInt(thumbImage.Width * (coordX + prevX) /_**

**Integer.Parse(ViewState("newWidth").ToString()))** 一旦我们根据新缩略图获得了精确的 X 和 Y 坐标，就需要找到用于显示放大图像的裁剪矩形的起始坐标。由于用于显示放大图像的尺寸总是小于完整的缩略图尺寸，我们需要从缩略图中裁剪出合适的一部分。这个裁剪后的图像大小将与 `ImageMagnify` 控件的显示区域大小一致，并且应该以用户点击的点为中心。

下面的代码清单根据新缩略图计算新裁剪矩形的起始 X 和 Y 坐标。`rectX` 和 `rectY` 变量将保存裁剪矩形起始点的 X 和 Y 坐标的引用。

**156**

第 8 章 ■ 图像放大器

请记住，我们的目标是计算出合适的裁剪矩形起始坐标，以便用户选择的点能够居中显示。

下面代码中看似复杂的 `If...Else` 块正是让我们能够计算出裁剪矩形精确起始点的部分。每个坐标都有三种可能性，如下所示：

*   用户点击了图像的底部或最右侧（或两者兼有）部分。在这种情况下，裁剪矩形无法使点击点居中，因此必须紧贴图像的底部或右侧（或两者兼有）边缘。
*   用户点击了图像的顶部或最左侧（或两者兼有）部分。在这种情况下，裁剪矩形无法使点击点居中，因此必须紧贴图像的顶部或左侧（或两者兼有）边缘。
*   最后，用户点击了除上述两种情况之外的任何位置。在这种情况下，我们可以轻松地将裁剪矩形以点击点为中心。

一旦找到裁剪矩形的坐标，它们就会被保存到 `ViewState` 中，以便我们可以在回发时使用它们，重新计算用户点击的精确坐标。

**Dim rectX As Integer = 0**

**Dim rectY As Integer = 0**

**'临时辅助变量**

**Dim halfWidth As Integer = imgControlWidth / 2**

**Dim halfHeight As Integer = imgControlHeight / 2**

**'计算裁剪矩形的起始点**

**If (thumbImage.Width - x) < halfWidth Then**

**rectX = x - (imgControlWidth - (thumbImage.Width - x))** **Else**

**If x < halfWidth Then**

**rectX = 0**

**Else**

**rectX = x - halfWidth**

**End If**

**End If**

**If (thumbImage.Height - y) < halfHeight Then**

**rectY = y - (imgControlHeight - (thumbImage.Height - y))**

第 8 章 ■ 图像放大器

**157**

**Else**

**If y < halfHeight Then**

**rectY = 0**

**Else**

**rectY = y - halfHeight**

**End If**

**End If**

**'保存矩形起始坐标**

**ViewState("rectX") = rectX**

**ViewState("rectY") = rectY**

计算完裁剪矩形的起始坐标后，现在我们只需要使用 GDI+ 库创建并保存裁剪图像。首先，我们创建一个新的 `Rectangle` 对象（位于 `System.Drawing` 命名空间中），并将我们刚刚计算出的 `rectX` 和 `rectY` 值，以及裁剪矩形的宽度和高度（实际上就是 `ImageMagnifier` 控件上定义的宽度和高度）传递给它。由于没有直接的方法可以从现有图像中裁剪出特定部分，我们创建一个与裁剪尺寸相同的新图像，并用缩略图的裁剪部分填充它。



创建一个新的空白 Bitmap 对象，其尺寸与裁剪矩形相似，用于前述目的。Bitmap 对象包含图像数据以及其他图像属性。接下来，我们创建一个新的 TextureBrush 对象，将缩略图图像和裁剪矩形作为参数传入。TextureBrush 是一种 GDI+ 画笔，用于使用图像或图像的一部分进行绘制。由于我们提供了裁剪矩形，画笔将仅绘制缩略图图像中选定的裁剪部分。使用 Graphics 对象的 `FromImage()` 共享方法获取空白 Bitmap 图像的 Graphics 句柄引用。Graphics 对象是 GDI+ 库中最重要的对象之一，当我们想要绘制或绘画时就会用到它。在我们的案例中，由于我们想要绘制裁剪后的图像，我们调用 `FillRectangle()` 方法，并将 `clipBrush` 变量传递给它，以便它使用 TextureBrush 填充新图像；接下来的两个参数指示开始绘制新矩形的 X 和 Y 坐标。由于我们想从左上角开始，我们将两者都传递为零；最后，传递要绘制的宽度和高度。由于宽度和高度与裁剪图像的宽度和高度相同，我们实际上已将裁剪后的图像绘制到了新的 Bitmap 对象上。绘制完成后，我们使用 JPEG 编码器将新的 Bitmap 保存到临时目录中。

缩略图的宽度和高度值被保存到 ViewState 中，以便在回发时使用。

如前所述，Graphics 对象是资源密集型的，应手动释放。我们在所有消耗资源的 GDI+ 对象上调用 `Dispose()` 方法。

最后，`ImageUrl` 属性被设置为指向包含裁剪图像的新创建文件。

**158**

第 8 章 ■ 图像放大器

**'创建一个新的 Rectangle 对象**

**Dim clipRect As New Rectangle(rectX, rectY, _**

**imgControlWidth, imgControlHeight)**

**'创建一个由用户指定大小的空白 Bitmap** **clipImage = New System.Drawing.Bitmap( _**

**imgControlWidth, imgControlHeight)**

**'创建一个新的 TextureBrush 并从缩略图中选择裁剪部分**

**clipBrush = New TextureBrush(thumbImage, clipRect)**

**'为空白位图创建一个 Graphics 对象**

**imgGraphics = Graphics.FromImage(clipImage)**

**'在空白位图的 Graphics 上绘制选定的裁剪部分**

**imgGraphics.FillRectangle(clipBrush, 0, 0, _**

**imgControlWidth, imgControlHeight)**

**'将位图保存到指定的临时路径**

**clipImage.Save(Me._thumbPath + Me._fileName, _**

**ImageFormat.Jpeg)**

**'保存缩略图图像的值**

**ViewState("newWidth") = thumbImage.Width**

**ViewState("newHeight") = thumbImage.Height**

**Catch exc As Exception**

**'重新抛出异常**

**Throw New Exception("创建 ImageMagnifer 控件时发生异常", exc)**

**Finally**

**'切勿忘记释放资源**

**clipBrush.Dispose()**

**imgGraphics.Dispose()**

**clipImage.Dispose()**

**orgImage.Dispose()**

**thumbImage.Dispose()**

**End Try**

**'将 ImageUrl 设置为已创建的缩略图图像**

**Me.ImageUrl = Me.TempPath + "/" + Me._fileName** **End Sub**

至此，我们完成了 ImageMagnifier 控件的实现。现在让我们看看如何在 Web 应用程序中构建和使用这个控件。

第 8 章 ■ 图像放大器

**159**

**演示**

将 ImageMagnify 控件添加到您喜欢的 IDE 的工具箱中。然后将该控件拖放到一个 ASP.NET 页面上，并查看生成的 HTML。它应该看起来像下面这样：

**<%@ Page Language="VB" %>**

**<%@ Register TagPrefix="cc" Namespace="Apress.Toolkit" Assembly="Apress.Toolkit" %>**

**<html>**

**<body>**

**<form runat="server" ID="Form1">**

**<h1>图像放大器测试页面</h1>**

**<h1>**

**<cc:ImageMagnifier id="ImageMagnifier1"**

**runat="server" Height="252px" Width="240px"**

**TempPath="images" ImageUrl="photo.jpg"/>**

**</h1>**

**</form>**

**</body>**

**</html>**

从上面的 HTML 可以看出，`@Register` 指令指定了包含该控件的程序集名称及其命名空间。现在，将 `ImageUrl` 和 `TempPath` 属性分别设置为要显示的图像的 URL 和临时目录的路径。另外，请记住设置控件的 `Height` 和 `Width`，以便它能够显示原始图像的缩略图。在 Web 窗体中选择该控件后，使用属性浏览器可以轻松完成此操作。现在，您可以通过浏览到该页面来尝试 ASP.NET 页面。请记住，临时路径中指定的目录必须存在，并且 ASP.NET 运行时所使用的帐户应具有对该目录的*写入*权限。

**局限性**

ImageMagnifier 服务器控件不允许用户缩小。返回原始图像的唯一方法是使用浏览器的“后退”按钮。为了支持此功能，该控件可以提供一个小的用户界面（显示放大和缩小单选按钮），用户可以在单击图像的所需部分之前使用它来指定缩放类型。

当页面回发时，我们的代码应检查选择了哪个单选按钮，然后执行相应的放大或缩小操作。

在某些情况下，由于实际的安全策略，可能无法像我们的控件所要求的那样，授予 ASP.NET 将文件写入临时文件夹的适当权限。

在这种情况下，我们可以将控件中包含的图像生成代码移动到一个 HTTP

**160**

第 8 章 ■ 图像放大器

处理程序（一个派生自 `IHttpHandler` 的类）中，并修改它，使其将生成的图像直接写入响应流，而不是写入文件。然后，我们的控件将使用 `img` 元素的 `src` 属性指向新的处理程序（使用查询字符串传递处理程序可能需要的任何附加参数），而不是像现在这样包含临时图像文件的路径。

**扩展**

您可以通过添加一个指示缩放因子的属性来扩展 ImageMagnifier 服务器控件。这样，您不仅可以创建 2 倍缩放的图像，还可以创建 4 倍、6 倍、8 倍等缩放的图像。

我们已经使用一个私有变量来存储缩放因子；您需要做的就是将其公开为一个公共属性。此外，可以在用户界面中添加一个 `DropDownList` 控件，以便以图形方式选择缩放因子。

第 9 章

■ ■ ■

图表

**图**表基类允许开发人员轻松地向网页添加直方图和饼图。该类分析来自 DataSet 的数据，该 DataSet 包含一个通过 SQL 语句或存储过程填充了记录的表。然后，它将图表数据输出为 GIF 图像，从而允许将图表包含在任何网页中。为此，我们需要使用一种与本书中大多数服务器控件略有不同的技术；我们将使用页面继承来提供核心功能，而不是创建一个新控件。

**场景**

分析数据然后以图形方式呈现，通常比呈现原始的数字和标签列表更有用，因为数据趋势更容易发现，比较也更容易进行。例如，通过浏览直方图或饼图，我们可以比从表格中阅读投票统计数据更快地识别选举结果的获胜者。许多公司投入大量时间和金钱开发应用程序，以提供用户友好的数据分析和呈现工具。

**技术**

使用 .NET 生成图像并不难，正如我们在第 8 章中所见。然而，当我们希望生成的图像依赖于许多参数时（就像我们的图表那样），我们会发现很难使用查询字符串将所有相关数据从服务器控件传递到图像生成页面。



我们在此采用的另一种解决方案是使用页面继承。我们将创建一个名为 `Chart` 的 Page 派生类，其中包含通过设置其属性，根据用户指定的值动态生成图表的代码。请注意，我们自定义的 Chart 页面提供的内容不是 HTML；而是 `image/gif` 类型，由包含动态生成图表的 GIF 图像组成。

**161**

**162**

第 9 章 ■ 图表

然后，页面开发人员需要为想要提供的每种不同图表创建一个页面。这些页面应派生自我们的基础 Chart 类（而不是直接派生自 `System.Web.UI.Page`），并相应地设置其属性（例如，要生成的图表类型、要使用的源数据等）。

之后，剩下的工作就是将图表包含在我们想要的任何页面中，为此我们使用一个 `img` 元素，其 `src` 属性指向代表该图表的页面。

**设计**

Chart 类生成的输出由一个位图图像组成，该图像分为两部分：左侧渲染图表本身（饼图或直方图）。图像的右侧包含图表的图例，包括图表的标题、每个扇区或柱形的标签，以及对应于分析中包含的项目数量的“总计”值。图表采用颜色编码：换句话说，每个标签都与一种颜色相关联，该颜色用于填充图表中的柱形或饼图扇区。

Chart 类包含保存以下值的字段：

• 图表类型（饼图或直方图）

• 图表背景颜色

• 图表高度

• 标题字符串

• 标签和标题的字体大小

• 数据库连接字符串

• 包含要分析和图表化的值的数据集

这些值中的每一个都可以通过属性进行设置。

Chart 类还包含几个方法。这些方法可以分为两种类型：绘图方法和数据加载方法。

我们重写 `Render()` 方法，该方法被调用来渲染图像。此方法依次调用 `DrawChart()` 方法来绘制图表。`DrawChart()` 方法调用 `DrawLegend()` 方法来渲染图例。这些方法使用 `Graphics` 方法，例如 `FillRectangle()` 和 `FillPie()`，这些方法使图形操作变得非常简单和直接。

`DrawChart()` 方法使用 `Bitmap.Save()` 方法，该方法允许开发者将位图图像保存到磁盘或流中。因此，理论上，我们可以为我们的图表类实现两种可能的方法。

第 9 章 ■ 图表

**163**

• *绘制图表并保存到磁盘*：对于每个需要图表的用户，在服务器上创建一个具有唯一名称的文件，然后该文件被任何 HTML 页面中 `img` 元素的 `src` 属性引用。超时后，或当用户会话结束时，应从磁盘中删除创建的图像文件。这是我们在第 8 章创建缩放图像时采用的方法。

• *绘制图表并保存到 ASP.NET 页面的输出流*：对于每个需要图表的用户，使用 ASP.NET 输出流（通过 Page 的 `Response.OutputStream` 属性访问）来输出图像。

由于我们在编写图像放大镜控件时已经演示了第一种方法，现在我们将在 Chart 类中采用第二种方法。

`DrawChart()` 方法还使用了 `CalculateTotal()` 方法的返回值，该方法计算分析中包含的项目数量。`CalculateTotal()` 方法使用 `DataColumn` 类向 `DataTable` 追加一个新列；此列将包含“总计”值。

有两个数据加载方法；它们可以被继承自 Chart 的页面调用，以便从数据库中提取数据并将其放入 `DataSet` 中。其中一个接受 SQL 语句作为输入，并使用它连接到数据库，然后填充 `DataSet`。另一个也创建一个 `DataSet`，但接受要调用的存储过程的名称作为输入，以及一个包含需要传递给该存储过程的参数的数组。

ADO.NET 提供了所有必要的类来连接和查询数据库中的数据。更准确地说，ADO.NET 提供了 OLE DB 类来管理所有提供 OLE DB 提供程序的数据库（Oracle、Microsoft Access 等），实现了直接数据库 API 调用的 SQL Server 类，以及支持某些 ODBC 驱动程序的 ODBC 类。我们的 Chart 基类将使用 OLE DB 类来执行存储过程和 SQL 语句。OLE DB 数据提供程序支持几乎所有流行的数据库。当然，当目标数据库是 SQL Server 时，其性能将低于使用针对 SQL Server 的自定义 ADO.NET 提供程序。

**实现**

我们首先在您选择的 IDE 中创建一个类文件。这将是包含我们的 Chart 基类的文件，因此我们将其命名为 `Chart`。

**Chart 类**

我们需要做的第一件事是导入所有必要的命名空间，以便使用位图和数据库类。

**164**

第 9 章 ■ 图表

**Imports System.Drawing**

**Imports System.Drawing.Imaging**

**Imports System.Data**

**Imports System.Data.OleDb**

现在我们可以开始添加一些代码来实现 `ChartType` 属性，该属性定义要创建的图表是饼图还是直方图。使用 `Enum`，我们可以定义一些常量来表示控件需要绘制的图表类型。

**Namespace Apress.Toolkit**

**Public Class Chart**

**Inherits System.Web.UI.Page**

**Public Enum ChartTypeValue**

**Pie**

**Histogram**

**End Enum**

**Private _type As ChartTypeValue**

**Public Property ChartType As ChartTypeValue**

**Get**

**Return _type**

**End Get**

**Set**

**_type = Value**

**End Set**

**End Property**

我们还需要定义一些其他属性。`ConnectionString` 用于获取和设置数据库的连接字符串。`Background` 获取和设置图表使用的背景颜色。`Height` 和 `Width` 用于控制位图的尺寸，而 `FontSize` 属性控制图表图例中使用的文本大小。最后，`DataSource` 属性用于获取和设置 `DataSet`。

**Private _connString As String**

**Private _background As Color = Color.White**

**Private _height As Integer**

**Private _width As Integer**

**Private _fontSize As Integer**

**Private _title As String**

**Private _ds As DataSet**

第 9 章 ■ 图表

**165**

**Public Property Height As Integer**

**Get**

**Return _height**

**End Get**

**Set**

**_height = Value**

**End Set**

**End Property**

**Public Property Width As Integer**

**Get**

**Return _width**

**End Get**

**Set**

**_width = Value**

**End Set**

**End Property**

**Public Property FontSize As Integer**

**Get**

**Return _fontSize**

**End Get**

**Set**

**_fontSize = Value**

**End Set**

**Public Property Title As String**

**Get**

**Return _title**

**End Get**

**Set**

**_title = Value**

**End Set**

**End Property**

**End Property**

**Public Property ConnectionString As String**

**Get**

**Return _connString**

**End Get**

**Set**

**_connString = Value**

**166**

第 9 章 ■ 图表

**End Set**

**End Property**

**Public Property Background As Color**

**Get**

**Return _background**

**End Get**

**Set**

**_background = Value**

**End Set**

**End Property**

**Public Property DataSource() As DataSet**

**Get**

**Return _ds**

**End Get**

**Set(ByVal Value As DataSet)**

**_ds = Value**

**End Set**

**End Property**

绘制图表



我们的 Chart 类的核心方法是 DrawChart()。该方法接受三个参数：图表标题、包含要显示数据的列的索引，以及包含图表标签的列的索引。它利用这些参数来实际创建带有图表的位图。

**Private Sub DrawChart(ByRef ds As DataSet, ByVal title As String, _**

**ByVal iColumn As Integer, ByVal iLabel As Integer)**

在该方法内部，我们首先需要告知 ASP.NET 页面内容将是一张 GIF 图像，如下所示：

**Response.ContentType = "image/gif"**

然后，代码会创建一个新的位图图像，其尺寸由 Width 和 Height 属性指定，同时还会创建一个新的 Graphics 对象，以便我们能够操作该图像。之后，它会用背景色填充这个新图像。

**'创建 BMP 画布**

**Dim bmp As New Bitmap(Width, Height)**

**Dim objGraphic As Graphics = Graphics.FromImage(bmp)**

**objGraphic.FillRectangle(New SolidBrush(Background), 0, 0,_**

**Width, Height)**

第 9 章 ■ 图表

**167**

在继续之前，我们还需要检查是否有数据可供分析。如果有，那么我们就通过将 DataTable 中所有列的内容相加，来找出分析中包含的数据项数量。这是通过调用 CalculateTotal() 方法（我们稍后将实现该方法）来完成的。该方法会向 DataTable 中添加另一列，用于存放总值。

**If Not _ds Is Nothing Then**

**'计算总值**

**CalculateTotal(1)**

接下来，我们创建一个随机颜色数组，用于填充直方图的柱形或饼图的扇区。

**'生成随机颜色**

**Dim I As Integer**

**Dim colors As New ArrayList()**

**Dim rnd As New Random()**

**For I = 0 To _ds.Tables(0).Rows.Count - 1**

**colors.Add(New SolidBrush(Color.FromArgb(rnd.Next(255), _**

**rnd.Next(255), _**

**rnd.Next(255))))**

**Next**

我们将位图图像分成两半，一半用于显示图表本身，另一半用于显示图例。

**Dim iChartWidth As Integer = (Width / 2)**

**Dim iChartHeight As Integer = Height**

我们还需要找出表中包含的列数。

**Dim iTotalColumnPos As Integer = ds.Tables(0).Columns.Count – 1**

ChartType 属性值用于决定是绘制饼图还是直方图。

**Select Case ChartType**

对于饼图，我们首先确定可用于绘制饼图的空间大小。

**case ChartTypeValue.Pie**

**'检查可用的最大饼图宽度**

**Dim iPieWidth As Integer = iChartWidth**

**168**

第 9 章 ■ 图表

**If iChartWidth > iChartHeight Then**

**iPieWidth = iChartHeight**

**End If**

然后，使用一个 For...Next 循环来遍历 DataTable 的记录，提取每一行的数据，并利用该值计算饼图扇区的大小。Graphics 类提供的 FillPie() 方法允许开发者用指定的颜色绘制并填充饼图的一个扇区。

**'绘制饼图**

**Dim degree As Single**

**Dim pieRect As New Rectangle(0, 0, (iPieWidth-10), _**

**(iPieWidth-10))**

**For I=0 To ds.Tables(0).Rows.Count - 1**

**objGraphic.FillPie(colors(I),pieRect, _**

**degree, ds.Tables(0).Rows(I)(iColumn) / _**

**ds.Tables(0).Rows(I)(iTotalColumnPos) * 360)**

**degree = degree + _**

**((ds.Tables(0).Rows(I)(iColumn) / _**

**ds.Tables(0).Rows(I)(iTotalColumnPos)) * 360)**

**Next**

如果选择了直方图，Chart 类会计算每个直方图柱形顶部的坐标 (X, Y)，以及其高度和宽度。最后，使用 Graphics 类的 FillRectangle() 方法来绘制直方图。该方法接受一个设置了矩形填充颜色的 Brush 对象，以及一个包含直方图柱形尺寸的 Rect 结构。

**case ChartTypeValue.Histogram**

**'查找图表中的列数**

**Dim noColumns As New Integer()**

**noColumns = _ds.Tables(0).Rows.Count**

**'查找最大列高度**

**Dim maxHeight As Integer = 0**

**For I = 0 To _ds.Tables(0).Rows.Count - 1**



**If (_ds.Tables(0).Rows(I)(iColumn) > maxHeight) Then** **maxHeight = _ds.Tables(0).Rows(I)(iColumn)**

**End If**

**Next**

**Dim histogramRect As New Rectangle**

**histogramRect.Width = CInt((iChartWidth / noColumns)) - 1**

第 9 章 ■ 图表

**169**

**For I = 0 To _ds.Tables(0).Rows.Count - 1**

**Dim dbl As Double**

**histogramRect.X = CInt(I *(iChartWidth /**

**_ds.Tables(0).Rows.Count))**

**dbl = 1 - CInt(_ds.Tables(0).Rows(I)(iColumn)) / maxHeight** **histogramRect.Y = CInt(iChartHeight * dbl)**

**dbl = CInt(_ds.Tables(0).Rows(I)(iColumn)) / maxHeight** **histogramRect.Height = CInt(iChartHeight * dbl)**

**objGraphic.FillRectangle(CType(colors(I), Brush), histogramRect)** **Next**

**End Select**

然后，代码绘制图表图例。我们将 `DataSet`、`Graphics` 对象、图表中使用的颜色、标题以及标签列的索引传递给 `DrawLegend()` 私有方法。

**DrawLegend(ds, objGraphic, colors, title, iLabel)**

`Bitmap` 类提供的 `Save()` 方法用于将包含位图图像的流复制到 ASP.NET 页面。通过使用 `Page.Response.OutputStream` 作为目标流，我们可以直接将位图图像保存到 HTTP 响应中，而无需先将其保存到磁盘上。

**bmp.Save(Page.Response.OutputStream, ImageFormat.Gif)**

**End If**

最后，我们需要从内存中移除位图对象以节省服务器资源。因此，我们调用 `Bitmap` 和 `Graphics` 对象提供的 `Dispose()` 方法。

**bmp.Dispose()**

**objGraphic.Dispose()**

**End Sub**

计算总和

`CalculateTotal()` 方法用于向指定的 `DataSet`（作为传递给方法的第一个参数指定）中添加一个新列。这个新列将包含另一个列（作为传递给方法的第二个参数指定）中所有值的总和。

**Private Sub CalculateTotal(ByRef ds As DataSet, _**

**ByVal iColumn As Integer)**

**170**

第 9 章 ■ 图表

`DataColumn` 类提供的 `Expression` 属性允许开发者指定一个 SQL 聚合表达式。代码使用此属性来计算指定列的总和。

**'添加一个包含总和的列**

**Dim cTotal As New DataColumn("Total")**

**cTotal.Expression = "Sum("& _**

**ds.Tables(0).Columns(iColumn).ColumnName & ")"**

**cTotal.DataType = Type.GetType("System.Single")** **ds.Tables(0).Columns.Add(cTotal)**

**End Sub**

绘制图例

调用 `DrawLegend()` 方法来绘制图表图例。该方法接受以下五个参数：

• 一个包含已填充记录的 `DataTable` 的 `DataSet`
• 一个 `Graphics` 对象的引用，用于绘制矩形和标签
• 一个包含图表所用颜色的 `ArrayList` 对象
• 图表的标题
• 包含要显示标签的列的索引

现在让我们从方法签名开始，看一下代码。

**Private Sub DrawLegend(ByRef ds As DataSet, ByRef objGraphics As _**

**Graphics, ByRef colors As ArrayList, _**

**ByVal title As String, _**

**ByVal iColumn As Integer)**

声明了两个 `Font` 对象，用于写入标签和标题。

**Dim I As Integer**

**Dim f As New Font("Tahoma", FontSize)**

**Dim fTitle As New Font("Arial", FontSize, FontStyle.Bold)** 创建一个新的矩形，其宽度为位图图像宽度的一半，用于容纳图例。分别使用 `DrawRectangle()` 和 `DrawString()` 方法来绘制图例周围的边框和标题。

第 9 章 ■ 图表

**171**

**Dim solidBlack As New SolidBrush(Color.Black)**

**Dim iLegendWidth As Integer = (Width / 2)**

**Dim iLegendHeight As Integer = Height**

**Dim rect As New Rectangle()**

**rect.X = iLegendWidth**

**rect.Y = 0**

**rect.Height = iLegendWidth - 1**

**rect.Width = iLegendWidth - 1**

**objGraphics.DrawRectangle(new Pen(Color.Black, 1), rect)** **objGraphics.DrawString(title, fTitle, solidBlack, _**

**(iLegendWidth + 1), 0)**



接下来，我们为图表中使用的每种颜色创建一个彩色小方块，并为直方图中的每个条形或饼图中的每个扇区编写标签。我们使用 `For...Next` 循环遍历所有条形或扇区。

**For I = 0 To ds.Tables(0).Rows.Count - 1**

**rect.X = iLegendWidth + 5**

**rect.Y = 30 + f.Height * I**

**rect.Height = 10**

**rect.Width = 10**

**objGraphics.FillRectangle(colors(I), rect)**

**objGraphics.DrawString(ds.Tables(0).Rows(I)(iColumn).ToString(), _**

**f, solidBlack, iLegendWidth+20 , _**

**30 + f.Height * I - 3)**

**Next**

最后，该控件在图例矩形的底部打印分析中使用的项目总数。

**Dim iTotalColumnPos As Integer = ds.Tables(0).Columns.Count - 1**

**objGraphics.DrawString("Total: " & _**

**ds.Tables(0).Rows(0)(iTotalColumnPos).ToString(), _**

**f, solidBlack, iLegendWidth, _**

**(iLegendWidth + 1) - f.Height - 5)**

**End Sub**

**172**

第 9 章 ■ 图表

渲染图表

绘制图表后，我们所要做的就是渲染它。为此，我们需要挂接到渲染阶段并重写 `Render()` 方法。我们将在其中添加对 `DrawChart()` 方法的调用，而该方法负责将图表图像输出到 ASP.NET 的响应流中。

**Protected Overrides Sub Render(_**

**ByVal writer As System.Web.UI.HtmlTextWriter)**

**DrawChart(Title, 1, 0)**

**End Sub**

**演示**

创建 `Chart` 类后，我们现在需要创建一个派生自该类的页面，以便查看其实际效果。

创建一个名为 `TestChart.aspx` 的新 Web 窗体，并编辑其代码隐藏文件，确保该类继承自我们的 `Chart` 类。

**Public Class TestChart**

**Inherits Apress.Toolkit.Chart**

然后，我们可以使用 `Page_Load` 事件处理程序来设置属性并调用控件的方法。首先，我们设置 `ConnectionString` 属性以连接到 Northwind Microsoft SQL Server 数据库。

**Private Sub Page_Load(ByVal sender As System.Object, _**

**ByVal e As System.EventArgs)**

**ConnectionString = "Provider=SQLOLEDB.1;" & _**

**"Persist Security Info=False;User ID=sa;" & _**

**"Initial Catalog=Northwind;Data Source=."**

Northwind 数据库包含 `SalesByCategory` 存储过程，该过程查询属于某个类别的产品及其相关销售额。此存储过程接受两个参数：类别名称和销售年份。我们可以使用 `OleDbParameter()` 构造函数指定参数的名称和值。在以下代码片段中，`@OrdYear` 参数值被省略，因为存储过程为其声明了默认值 (1998)：

**'加载数据源**

**Dim p1 As New OleDbParameter("@CategoryName", _**

**OleDbType.VarChar, 15)**

第 9 章 ■ 图表

**173**

**Dim p2 As New OleDbParameter("@OrdYear", OleDbType.VarChar, 4)** **p1.Value = "Beverages"**

`LoadDataSourceBySP()` 方法接受一个填充了存储过程参数的 `ArrayList` 对象。我们可以使用 `ArrayList` 类的 `Add()` 方法，通过将 `OleDbParameter` 对象添加到其中来准备此数组。

**Dim arParams As New ArrayList()**

**arParams.Add(p1)**

**arParams.Add(p2)**

然后，我们将图表的 `DataSource` 属性设置为通过调用 `LoadDataSourceBySP()` 方法返回的 `DataSet`。

**Me.DataSource = LoadDataSourceBySP("SalesByCategory", arParams)** 最后，代码设置控件的属性以绘制一个 550 × 320 的饼图，背景为白色，字体大小为 10。当页面进入渲染阶段时，`DrawChart()` 方法将使用这些值绘制图表。

**Background = Color.White**

**ChartType = ChartTypeValue.Histogram**

**Title = "Sales By Category - Beverages"**

**Height = 400**

**Width = 650**

**FontSize = 10**

**End Sub**

**End Class**

如果你使用代码隐藏，还有一件事需要做。编辑 `TestChart.aspx` 文件，并将其 Page 指令修改为以下内容：

**<%@ Page Language="vb" AutoEventWireup="false" Codebehind="TestChart.aspx.vb"**

**Inherits="TestChart"%>**



`Codebehind` 属性必须指向包含由 Chart 基类派生的类的文件。`Inherits` 属性必须包含代码文件中指定的子类的完整类型名称。

如果现在运行 TestChart.aspx，你应该会在浏览器中看到图 9-1 中的直方图。

![Image 25](img/index-186_1.png)

**174**

第 9 章 ■ 图表

**图 9-1.** *使用* Histogram *类型输出的图表* 如你所见，图表经过了归一化处理，使得最高的柱条与图表本身的高度相同。现在尝试通过修改 TestChart.aspx.vb 中的以下代码行，使用饼图来显示数据：

**...**

Background = Color.White

**ChartType = ChartType.Pie**

Height = 320

**...**

这次你应该会在浏览器中看到图 9-2。

![Image 26](img/index-187_1.png)

第 9 章 ■ 图表

**175**

**图 9-2.** *使用* Pie *类型输出的图表* 尝试更改图表的宽度和高度。你会看到饼图会根据其可用空间自行调整大小。另外，尝试增大字体大小。最终，部分文本会变得太大而无法容纳在图例中，这些文本将被截断。

当然，我们可以简单地将图表包含在任何 HTML 页面中，只需将 `<img>` 标签的 `src` 属性指向图表页面即可。例如，创建以下名为 TestChart2.htm 的 HTML 页面：

**<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">**

**<html>**

**<head>**

**<title>TestChart2</title>**

**</head>**

**<body MS_POSITIONING="GridLayout">**

**<h1>这是一个动态生成的图表：</h1>**

**<img src="TestChart.aspx">**

**</body>**

**</html>**

![Image 27](img/index-188_1.png)

**176**

第 9 章 ■ 图表

如你所见，我们可以使用以下代码行将 TestChart 页面（它继承自我们的 Chart 基类）包含在另一个页面中：

**<img src="TestChart.aspx">**

当浏览 TestChart2.htm 时，由于使用了 img 元素，图表将会显示出来（见图 9-3）。

**图 9-3.** *从页面访问图表*

**局限性**

我们的 Chart 基类有一些局限性。

• 它仅原生支持 OleDb 托管数据提供程序。
• 它目前没有利用图表图像的缓存功能。使用当前设计，每次生成相同的图像时，它都必须访问数据库。

第 9 章 ■ 图表

**177**

• 在不显著修改 Chart 源代码的情况下，很难扩展以包含其他类型的图表。一种更具扩展性的方法是定义一个包含 `DrawChart()` 方法声明的 `IChart` 接口。然后你可以创建诸如 `HistogramChart`、`PieChart` 等类，每个类都提供自己的 `DrawChart()` 方法实现。这样，如果我们想添加创建新图表类型的功能，就无需修改 Chart：只需创建一个实现 `IChart` 接口的新图表即可。

• 最后，正如我们之前提到的，我们需要自行选择正确的字体大小，以便所有图例文本都能很好地容纳在图例中而不会被截断。

**扩展**

以下是一些扩展我们 Chart 类的思路：

• 添加更多属性来自定义用于绘制图表和图例的颜色和字体。也许你可以修改 Chart 类，使其自动选择正确的字体大小，以便图例文本整齐地适合图例框，或者从预设计的调色板中选择颜色，而不是随机选择。

• 添加对更多图表类型（例如 3D 图表）的支持。这需要向 `ChartType` 枚举添加更多枚举值，并在 `DrawChart()` 的 `Select` 语句中添加额外的 `Case` 子句来绘制这些额外的图表类型（或者更好的是，遵循上一节刚刚描述的基于接口的方法）。

• 向 Chart 基类添加用于获取和设置数据库访问参数的属性。这样，使用 Chart 类的类就不需要直接调用其 `LoadDataSourceXXX()` 方法。

• 添加对不同于数据库的数据源的支持，这可能是一个有用的扩展，例如当你需要绑定到一个值数组时。为此，你应该遵循我们在第 3 章中为可绑定项目符号列表控件实现 `DataSource` 属性时所采用的方法。

第 10 章

■ ■ ■

图像映射生成器

**H**TML 一个非常有趣的特性是它对客户端图像映射的支持。在本章中，我们将开发一个 ASP.NET 自定义控件，以简化创建此类图像映射的过程。

我们都熟悉 HTML 超链接，以及如何用图像替换超链接的文本，使图像像按钮一样工作。但 HTML 还支持更复杂的场景，即让图像的某些部分对点击做出响应，允许我们在图像上指定“热点”区域，并将它们与超链接引用关联起来。

在本章中，我们将研究 HTML map 元素的工作原理，然后创建一个控件，该控件将生成所需的 HTML，同时允许我们以图形方式定义图像的“热点”区域，而不必通过反复试验，或费力地使用绘图软件包和计算器来获得正确的坐标。

**场景**

网站的一个非常常见的需求是显示映射图像。点击图像的不同区域会将用户带到网站的不同区域。一个很好的例子是大学校园的虚拟导览。你可能希望提供一张校园的俯拍照片，并将图像中的每栋建筑都设置为指向其特定网页的超链接，该网页将提供关于该建筑的所有信息。使用标准 HTML，这项任务并不太难，但手动完成可能非常耗时。此类 HTML 的示例如下：

**<img src="myimage.jpg" usemap="#Map1">**

**<map id="Map1">**

**<area shape="rect" coords="3,25,56,76" href="http://www.Apress.com">**

**</map>**

**179**

**180**

第 10 章 ■ 图像映射生成器

这里定义了一个图像标签来显示 myimage.jpg。此外，我们还指示该图像使用一个映射。该映射允许你在图像上定义“热点”区域，并关联一个 URL，点击后即可导航到该 URL。

该图像的一个区域已被定义，点击后将导航到 Apress 网站的主页；该区域由 `coords` 属性定义。前两个整数定义了矩形左上角的 x 和 y 位置。最后两个定义了矩形右下角的 x 和 y 位置。在 `shape` 属性中，我们指定该区域为矩形（我们也可以指定为椭圆或多边形）。这些其他形状期望 `coords` 使用不同的参数。

虽然使用坐标映射来设置图像标签看起来并不特别困难，但为你想要使其可点击的图像的每个区域查找坐标可能是一个耗时的过程。如果能够在设计时直接在图像上以图形方式勾勒出区域以定义这些区域，那将非常有用。图像映射的创建时间将大大缩短，你就可以继续处理网站开发中更有趣的方面了。这就是我们面临的场景，在本章中，我们将构建一个自定义控件，包括其自己的设计时支持，以便轻松处理图像映射的定义。

**技术**

我们的控件将提供定义图像中可点击区域的能力。因此，我们需要能够以简单的方式在设计时定义这些区域。

■**提示** 你需要一个具有与 Visual Studio .NET 兼容的设计时支持服务的 IDE，才能完整体验此控件提供的设计时支持。



.NET Framework 已内置大量类，可供任何控件用于增强设计时体验。例如，对于在属性浏览器中选中时提供省略号按钮的每个属性，都会有一个图形界面供你编辑该属性。这被称为 *UI 编辑器*。这些编辑器的示例包括字体颜色、背景颜色等的调色板。URL 编辑器是另一种编辑器，它提供一个文件系统浏览器，用于导航到文件并获取文件的 URL。所有这些编辑器都派生自在 `System.Drawing.Design` 命名空间中找到的基类 `UITypeEditor`。通过继承此类，我们可以提供自定义 UI 来编辑任何控件属性。我们将利用这一点来提供一个自定义 UI 编辑器，用于定义图像上的“热点”区域。为了提供部分自定义编辑器功能，将重写以下 `UITypeEditor` 方法：

第 10 章 ■ 图像映射生成器

**181**

• `GetEditStyle()`：此方法由 IDE 自动调用，以确定应提供哪种类型的编辑器。可用选项包括 `UITypeEditorEditStyle` 枚举的以下成员：`Modal`（模态对话框）、`DropDown`（例如，用于公开枚举的属性的下拉列表）以及默认值 `None`。

• `EditValue()`：此方法负责实际编辑值。当单击省略号按钮时，IDE 将自动调用此方法。

当将特定属性应用于属性，告知 IDE 已提供自定义编辑器时，IDE 将自动绘制省略号按钮。此属性是 `System.ComponentModel.EditorAttribute`；它使用起来非常简单，你可以在 .NET Framework 文档中找到有关它的更多信息。

在运行时，我们的控件将使用 ASP.NET 提供的回发机制，在单击图像的某个区域时接收通知。这可以通过让我们的控件实现 `IPostBackEventHandler` 接口来实现。此接口仅包含一个方法 `RaisePostBackEvent`，如果回发是由我们的控件发起的，ASP.NET 将自动调用该方法。我们将在稍后的控件实现中更详细地讨论此方法。

**设计**

此控件最重要的特性是它将为开发人员提供的增强的设计时支持。正如我们已经注意到的，它将提供一个用户界面，允许开发人员轻松绘制图像上可使用鼠标单击的区域。根据我们从鼠标收集的信息，我们将把图像的选定区域转换为标准的 HTML `<area>` 元素。当然，由于我们的控件依赖于图像内的坐标，因此正确渲染它也至关重要，所以让我们研究一下如何实现这一点。

我们的控件类将派生自 `System.Web.UI.Control` 基类，因为它将仅渲染非常简单的 HTML，而无需使用更强大的基类（如 `System.Web.UI.WebControls.WebControl`）提供的任何花哨功能。

我们将公开一个字符串属性，为我们的控件提供图像文件的位置（设计时绝对路径），以及一个属性来提供所用图像的 URL（映射到 Web 应用程序文件的任何标准 URL）。为了使后一个属性更易于使用，我们将使用内置的图像 URL 编辑器。

我们还需要公开另一个字符串属性，该属性将提供选定区域的坐标。此字符串将以分号分隔，并包含以逗号分隔的矩形坐标列表。该属性将使用一个帮助器类来解析表示矩形区域的不同字符串部分。

**182**

第 10 章 ■ 图像映射生成器

为了获取上述矩形区域，我们将提供一个图形界面，以便开发人员只需使用鼠标即可在图像上定义它们。为此，我们将为该属性编写一个自定义 UI 编辑器。

最后，我们需要提供某种机制，以便开发人员在单击图像上的某个区域时采取适当的操作。我们将为他们提供一个 `RegionClicked` 事件，他们可以订阅该事件，并且每次单击图像区域时都会引发该事件。

作为此事件提供的信息的一部分，我们将发送一个 `RegionID`，以便页面开发人员轻松识别用户单击的是所有区域中的哪一个。

现在，设计和技术已经定义完毕。让我们卷起袖子，开始编写代码。

**实现**

让我们首先创建一个名为 `ImageMap.vb` 的新类文件。我们的主类将命名为 `ImageMap`，并且此文件中将定义其他支持类。需要导入所需的命名空间。

**Imports System**

**Imports System.ComponentModel**

**Imports System.Web.UI**

**Imports System.Web.UI.HtmlControls**

**Imports System.Web.UI.Design**

**Imports System.Drawing.Design**

**Imports System.Drawing**

**Imports System.Windows.Forms.Design**

**Imports System.Windows.Forms**

**Imports System.Collections**

**Imports Microsoft.VisualBasic**

**Namespace Apress.Toolkit**

我们还需要为项目中的以下三个程序集添加其他引用：`System.Web.dll`、`System.Windows.Forms.dll` 和 `System.Design.dll`。

正如我们在设计中提到的，需要一个支持类来提供自定义事件参数。现在让我们添加此类所需的代码。

**Public Class ImageMapEventArgs**

**Inherits EventArgs**

**Private _RegionID As String**

**Public ReadOnly Property RegionID() As String**

**Get**

C H A P T E R 1 0 ■ IMAGE MAP GENERATOR

**183**

**Return _RegionID**

**End Get**

**End Property**

**Public Sub New(ByVal RegionID As String)**

**MyBase.New()**

**_RegionID = RegionID**

**End Sub**

**End Class**

这是一个非常简单的类。我们按照约定继承自 `EventArgs`，并仅添加一个名为 `RegionID` 的 `String` 类型属性，该属性将包含——你猜对了——被单击区域的 ID。

**ImageMap 控件**

这是定义我们控件的类。

**<ToolboxData("<{0}:ImageMap runat=server />"), _**

**DefaultEvent("RegionClicked")> _**

**Public Class ImageMap**

**Inherits Web.UI.Control**

**Implements IPostBackEventHandler, INamingContainer**

**Public Event RegionClicked(ByVal sender As Object, _**

**ByVal e As ImageMapEventArgs)**

**Private _imagePath As String = ""**

**Private _imgTag As New HtmlImage()**

**Private _fullPathToImage As String = ""**

**Private _imageMapProperties As New ImageMapProperties("")** 请注意，在此代码中，我们使用 `ToolboxData` 属性标记了该类，以告知 IDE 我们希望此控件显示在工具箱中。

我们还定义了几个私有成员变量。我们有一个字符串来保存 HTML `<img>` 标签的图像 URL。我们定义了一个对 `HtmlImage` 标签的引用，我们将最终渲染该标签。我们有另一个字符串属性，用于保存图像的完全限定路径和名称。最后一个成员变量是 `ImageMapProperties` 类型，它携带信息往返于我们的自定义编辑器。我们稍后将定义它。

接下来，我们将公开以下属性。在成员声明之后添加以下代码行：

**184**

第 10 章 ■ 图像映射生成器

**<Editor(GetType(ImageUrlEditor), GetType(UITypeEditor)), _**

**Description("Relative path to Image file.")> _**

**Public Property ImageSrc() As String**

**Get**

**Return _imagePath**

**End Get**

**Set(ByVal value As String)**

**_imagePath = value**

**ChildControlsCreated = False**

**End Set**

**End Property**

我们使用了 `Editor` 属性来指定我们希望 IDE 使用 `ImageUrlEditor` 来编辑此属性，从而为用户提供一个允许 URL 浏览的漂亮编辑器，而不是默认的文本框。



**<Editor(GetType(ImageMapEditor), GetType(UITypeEditor))> _**

**Public Property ImageMap() As String**

**Get**

**Return _imageMapProperties.ToString()**

**End Get**

**Set(ByVal value As String)**

**_imageMapProperties = New ImageMapProperties(value)**

**ChildControlsCreated = False**

**End Set**

**End Property**

`ImageMap` 属性应用了一个 `Editor` 特性，将其与我们尚未构建的自定义 `ImageMapEditor` 关联起来。该属性使用辅助类 `ImageMapProperties.ToString()` 方法，以返回图像映射所需全部数据（坐标、区域等）的可读形式。

**<Description("Absolute path to image")> _**

**Public Property AbsoluteImagePath() As String**

**Get**

**Return _fullPathToImage**

**End Get**

**Set(ByVal Value As String)**

**_fullPathToImage = Value**

**End Set**

**End Property**

第 10 章 ■ 图像映射生成器

**185**

`AbsoluteImagePath` 属性是必需的，以便图像映射编辑器能够从本地文件系统加载图像；它应指向我们将在网站上使用的同一图像的本地副本。

创建子控件

正如我们在第 1 章中解释的那样，复合控件的子控件只应在一个地方创建，即重写的 `CreateChildControls` 方法中。

**Protected Overrides Sub CreateChildControls()**

**Controls.Clear()**

首先，我们清空基类提供的 `Controls` 集合，以确保不会反复添加控件；在开始添加子控件之前，我们希望得到一个空的控件集合。我们将创建的第一个子控件是一个 `HtmlImage`，它将输出一个 `<img>` 标签。

**_imgTag.ID = "Img"**

**_imgTag.Src = _imagePath**

**Dim id As String = Me.ClientID**

**_imgTag.Attributes.Add("usemap", "#" & id & "Map")** **Controls.Add(_imgTag)**

接下来，我们设置 `HTMLImage` 对象 `_imgTag`，使其从私有字段 `_imagePath` 获取图像。然后为其附加其他属性，包括 `usemap`，以指向该图像对应的 `<map>` 标签。第二个子控件是 `HtmlGenericControl`，它将输出相应的 `<map>` 标签。

**Dim map As New HtmlControls.HtmlGenericControl("map")** **map.Attributes.Add("name", id & "Map")** **map.Attributes.Add("id", id & "Map")** **Dim numRegions As Integer = _**

**_imageMapProperties.RectCoords.Count**

上述代码还定义了一个名为 `numRegions` 的变量，用于获取 `_imageMapProperties.RectCoords` 属性中指定的矩形数量。

**If numRegions > 0 Then**

**'我们估算字符串构建器的大小**

**'以节省内存分配资源**

**Dim r As Rectangle**

**Dim counter As Integer**

**186**

第 10 章 ■ 图像映射生成器

**For counter = 0 To numRegions - 1**

**Dim area As New HtmlGenericControl("area")**

**area.Attributes.Add("shape", "rect")** **r = CType( _**

**_imageMapProperties.RectCoords(counter), _**

**Rectangle)**

**Dim coordString As String = r.Left & "," & _**

**r.Top & "," & _**

**r.Right & "," & _**

**r.Bottom**

**area.Attributes.Add("coords", coordString)**

**Dim jscriptString As String = "javascript:" & _**

**Page.GetPostBackEventReference(Me, _**

**(counter + 1).ToString())**

**area.Attributes.Add("href", jscriptString)**

**map.Controls.Add(area)**

**Next**

**Controls.Add(map)**

**End If**

**End Sub**

然后，我们遍历 `ImageMapProperties` 对象的 `RectCoords` 属性（我们稍后将实现此类）。该属性包含一个 `Rectangle` 对象的 `ArrayList`，每个对象定义一个区域。我们接着遍历这个矩形 `ArrayList`，为找到的每个矩形创建一个 `HtmlGenericControl` 类型的子控件（此处代表一个 `<area>` 标签），并将它们添加为之前创建的、代表 `<map>` 标签的 `HtmlGenericControl` 的子控件。



此外，在前面的代码中，我们将 `<area>` 标签的 `href` 属性定义为一个 JavaScript 函数。当点击图像时，该函数会触发回发。我们通过调用 `Page.GetPostBackEventReference()` 方法来获取 JavaScript 函数的主体，其参数为 `Me`（即事件的发送者）以及一个可选参数，在本例中该参数为被点击区域的 ID（我们将在讨论如何创建自定义属性编辑器时了解区域是如何定义的）。`<area>` 元素的 `href` 属性在渲染到浏览器时，看起来会像这样：`href="javascript:__doPostBack('ImageMap1','1')"`

**引发我们的自定义事件**

我们必须提供 `IPostBackEventHandler.RaisePostBackEvent()` 方法的实现，当我们的控件发起回发时，ASP.NET 会调用该方法。这将在我们之前提到的客户端 JavaScript 函数被调用时发生，而该函数会在图像的**活动区域**被点击时被调用。此时，我们希望引发自定义的 `RegionClicked` 事件。

**Public Sub RaisePostBackEvent(ByVal eventArgument As String) _**

**Implements IPostBackEventHandler.RaisePostBackEvent**

**RaiseEvent RegionClicked(Me, _**

**New ImageMapEventArgs(eventArgument))**

**End Sub**

**矩形与字符串**

现在，是时候介绍我们的辅助类 `ImageMapProperties` 了，它将负责将包含 `Rectangle` 实例的 `ArrayList` 转换为字符串表示形式，反之亦然。让我们来看看这个类的代码，如下所示：

**Public Class ImageMapProperties**

**Private _coords As ArrayList**

**Public Sub New(ByVal designerString As String)**

**Dim stringRepresentation As String**

**If designerString Is Nothing Then**

**stringRepresentation = ""**

**Else**

**stringRepresentation = designerString**

**End If**

**Dim vals() As String = stringRepresentation.Split(";"c)** **Dim rects As New ArrayList()**

**Dim coords() As String**

**Dim valsLength As Integer = vals.Length**

**Dim r As Rectangle**

**Dim counter As Integer**

**If valsLength > 0 Then**

**For counter = 0 To valsLength - 1**

**coords = vals(counter).Split(","c)**

**If coords.Length = 4 Then**

**r = New Rectangle(CInt(coords(0)), _**

**CInt(coords(1)), CInt(coords(2)), CInt(coords(3)))**

**rects.Add(r)**

**End If**

**188**

第 10 章 ■ 图像映射生成器

**Next**

**End If**

**_coords = rects**

**End Sub**

**Public Sub New(ByVal rectCoordinates As ArrayList)**

**_coords = rectCoordinates**

**End Sub**

**Public Overrides Function ToString() As String**

**If _coords Is Nothing Then Return ""**

**Dim rectCoordsCount As Integer = _coords.Count**

**Dim counter As Integer**

**Dim stringRep As New System.Text.StringBuilder()**

**If rectCoordsCount > 0 Then**

**For counter = 0 To rectCoordsCount - 1**

**Dim r As Rectangle**

**r = CType(_coords(counter), Rectangle)**

**If counter > 0 Then stringRep.Append(";")** **stringRep.Append(r.X & ",")**

**stringRep.Append(r.Y & ",")**

**stringRep.Append(r.Width & "," & r.Height)** **Next**

**End If**

**Return stringRep.ToString()**

**End Function**

我们定义了两个构造函数。一个构造函数接受一个字符串，而另一个接受一个 `ArrayList`。这两个构造函数是自定义 UI 编辑器按照我们的设计正常工作所必需的。

**Public Property RectCoords() As ArrayList**

**Get**

**Return _coords**

**End Get**

**Set(ByVal value As ArrayList)**

**_coords = value**

**End Set**

**End Property**

**End Class**

**189**

第 10 章 ■ 图像映射生成器

`ImageMap` 类中保存区域信息和图像完整路径的属性是一个以分号分隔的字符串。因此，当我们实例化该类并传入字符串时，对象将知道它需要做什么，因为接受字符串作为参数的构造函数将会被执行。所以，如果调用了第一个构造函数，那么将执行将字符串转换为矩形 `ArrayList` 的代码。



当调用另一个构造函数时，`ArrayList` 会被存储起来。之后，我们可以通过调用 `ToString()` 方法来重新获取该字符串。这个类充当了自定义 UI 属性编辑器与 `ImageMap` 类之间的桥梁。

您可能已经好奇，为什么我们没有将这个类实现为 `TypeConverter` 的派生类，而这正是 .NET 中在给定类型的不同表示形式之间进行转换的标准方式。我们考虑过这种做法，但最终决定放弃，因为这种方法会引入额外的复杂性，远远超出了本书的讨论范围。如果您有兴趣了解更多关于类型转换器的信息，请参阅 .NET

框架文档。

**我们的自定义类型编辑器**

要完成这座桥梁的搭建，还需要一个类，即我们自定义的 UI 编辑器类 `ImageMapEditor`，它派生自基类 `UITypeEditor`。这个类提供了两个我们需要重写的方法。这两个方法在本章的“技术”部分已经概述过：`GetEditStyle()` 和 `EditValue()` 方法。

**Public Class ImageMapEditor**

**Inherits UITypeEditor**

**Public Overloads Overrides Function GetEditStyle( _**

**ByVal context As ITypeDescriptorContext) _**

**As UITypeEditorEditStyle**

**Return UITypeEditorEditStyle.Modal**

**End Function**

`GetEditStyle()` 方法告诉 IDE 我们提供的是哪种样式的属性编辑器。

在我们的例子中，我们将使用一个模态对话框，因此返回 `UITypeEditorEditStyle.Modal`。

**Public Overloads Overrides Function EditValue( _**

**ByVal context As ITypeDescriptorContext, _**

**ByVal provider As IServiceProvider, _**

**ByVal value As Object) As Object**

**Dim returnvalue As Object = value**

**Dim srv As IWindowsFormsEditorService**

**190**

第 10 章 ■ 图像映射生成器

**If Not provider Is Nothing Then**

**srv = CType(provider.GetService( _**

**GetType(IWindowsFormsEditorService)), _**

**IWindowsFormsEditorService)**

**End If**

**If Not srv Is Nothing Then**

**Dim ImageMapEd As New ImageMapEditorForm**

**Dim stringRep As String = CType(value, String)**

**Dim imgMapProps As New ImageMapProperties(stringRep)**

**With ImageMapEd**

**.ImagePath = CType(context.Instance, _**

**ImageMap).AbsoluteImagePath**

**.Regions = CType(imgMapProps.RectCoords.Clone(), ArrayList)**

**.StartPosition = FormStartPosition.CenterScreen**

**If srv.ShowDialog(ImageMapEd) _**

**= DialogResult.OK Then**

**Dim newimgMapProps As _**

**New ImageMapProperties(.Regions)**

**Return newimgMapProps.ToString**

**End If**

**End With**

**Return imgMapProps.ToString()**

**End If**

**End Function**

接下来是前面展示的 `EditValue()` 方法。当 IDE 中的省略号按钮被点击时，会调用此方法。该方法执行的工作如下：**1.** 首先，我们实例化属性编辑器窗体。

**2.** 然后，我们通过设置窗体上公开的属性，将窗体初始化所需的任何值传递进去。

**3.** 接着，我们显示窗体。

**4.** 如果窗体的对话框结果为“确定”，则我们获取之前设置的那些属性，因为它们很可能已经发生了变化。

**5.** 最后，我们返回新的属性值。

![Image 28](img/index-202_1.png)

第 10 章 ■ 图像映射生成器

**191**

`ImageMap` 属性的 set 访问器将自动使用此方法的返回值进行调用。我们可以看到 `ImageMapProperties` 类的两个构造函数在此处发挥作用。该方法接收的参数是点击省略号按钮时属性的值。由于我们创建的窗体公开了两个属性，这些属性与我们正在编辑的属性类型不完全兼容，因此我们使用 `ImageMapProperties` 对象的构造函数，该构造函数接受这些对象并将它们转换为我们属性所需的字符串值。一旦我们的 `ImageMap` 接收到这个字符串，它将创建一个 `ImageMapProperties` 类的新实例，以便拥有一个可操作的矩形对象 `ArrayList` 的引用。

**编写编辑器窗体代码**

我们仍然缺少拼图中的主要部分。我们需要为自定义属性编辑器实现 UI。正如我们之前提到的，这将是一个 Windows 窗体，因此请向您的项目添加一个窗体，并将其设置成如图 10-1 所示的样子。

**图 10-1.** *自定义编辑器的设计时视图* 该窗体（位于 `ImageMapEditorForm.vb` 文件中）由四个我们用作按钮的标签（`lblBlack`、`lblWhite`、`lblBlue` 和 `lblRed`）组成，这些标签的背景色设置为不同的色调，以便矩形的轮廓可以更改为更显眼的颜色，例如 `PictureBox` 或 `Button`，具体取决于图像的背景色。

**192**

第 10 章 ■ 图像映射生成器

最后，虽然此处不可见，但您需要添加一个上下文菜单（确保 `PictureBox` 的 `ContextMenu` 属性设置为您的上下文菜单），其中包含一个名为 `DeleteMenu` 的“删除”项。这将用于移除之前定义的区域。让我们来看看这个窗体的代码。

**Imports System.Drawing**

**Imports System.Windows.Forms**

**Imports System.Collections**

**Imports System**

**Namespace Apress.Toolkit**

**Public Class ImageMapEditorForm**

**Inherits System.Windows.Forms.Form**

首先，声明一些类级别的变量。这些是一些 `Point` 对象，我们将使用它们来保存鼠标在图像上的位置引用；一个名为 `coords` 的 `ArrayList`，它将为每个定义的区域保存一个矩形对象；一个 `Pen` 对象，用于在图像上绘制矩形，以便开发人员直观地看到已定义了哪些区域；以及一个 `Bitmap` 对象，用于保存我们正在编辑的图像。

**Private startPoint As New Point()**

**Private contextPoint As New Point()**

**Private dragging As Boolean = False**

**Private coords As New ArrayList()**

**Private rect As Rectangle**

**Private myPen As New Pen(Color.White)**

**Private img As Bitmap**

**Private imgSource As String**

然后，我们公开两个已经提到过的属性。第一个属性是图像文件的完整路径。该值用于在内存中创建一个位图图像并将其分配给 `PictureBox`。我们在此处使用 `Try...Catch` 来处理值不是有效路径的情况。

另一个属性是 `Regions`。这是已定义区域坐标的数组列表。

**Public Property ImagePath() As String**

**Get**

**Return imgSource**

**End Get**

**Set(ByVal value As String)**

**Try**

**Dim bmp As New Bitmap(value)**

**img = bmp**

第 10 章 ■ 图像映射生成器

**193**

**picture.Image = bmp**

**picture.Invalidate()**

**imgSource = value**

**Catch ex As Exception**

**MessageBox.Show(ex.Message & " " & value)** **End Try**

**End Set**

**End Property**

**Public Property Regions() As ArrayList**

**Get**

**Return coords**

**End Get**

**Set(ByVal value As ArrayList)**

**coords = value**

**End Set**

**End Property**

接下来，我们实现 `MouseMove` 事件处理程序。在此方法中，我们检查是否正在进行拖拽操作。如果是，则需要获取鼠标的 X 和 Y 坐标。

然后，我们构建一个矩形对象，以防这是 `MouseUp` 事件触发前收集到的最后一个点。我们还会使 `PictureBox` 失效，强制其重绘自身。这将产生鼠标实际在位图图像上绘制矩形的效果。

**Private Sub Picture_MouseMove(ByVal sender As Object, _**

**ByVal e As MouseEventArgs) _**

**Handles picture.MouseMove**

**If dragging Then**

**Dim width As Integer = e.X - startPoint.X**

**Dim height As Integer = e.Y - startPoint.Y**

**rect = New Rectangle( _**

**startPoint.X, startPoint.Y, width, height)**

**picture.Invalidate()**

**End If**

**End Sub**

在 `MouseDown` 事件处理程序中，我们检查是否点击了鼠标左键。



如果是，我们将类级别的布尔变量 `dragging` 设置为 `True`。这样，我们就能知道开发者正在开始定义一个区域。我们还实例化 `StartPoint`，用以记录拖拽开始时鼠标的 X 和 Y 坐标。如果点击的是鼠标**右键**，我们只需获取鼠标的当前坐标，供 `ContextMenu` 的弹出事件处理程序使用。

**194**

第 10 章 ■ 图像映射生成器

**Private Sub Picture_MouseDown(ByVal sender As Object, _**

**ByVal e As MouseEventArgs) _**

**Handles picture.MouseDown**

**If e.Button = MouseButtons.Left Then**

**dragging = True**

**startPoint = New Point(e.X, e.Y)**

**Else**

**dragging = False**

**End If**

**If e.Button = MouseButtons.Right Then**

**'获取鼠标位置用于上下文菜单**

**contextPoint.X = e.X**

**contextPoint.Y = e.Y**

**End If**

**End Sub**

我们添加的最后一个鼠标事件是 `MouseUp` 事件处理程序。在此方法中，我们检查是否释放了鼠标左键。如果是，并且我们正处于拖拽状态，则将矩形添加到 `ArrayList` 中。然后，我们使 `PictureBox` 失效，从而强制其重新绘制自身。

**Private Sub Picture_MouseUp(ByVal sender As Object, _**

**ByVal e As MouseEventArgs) _**

**Handles picture.MouseUp**

**If e.Button = MouseButtons.Left Then**

**If dragging Then**

**dragging = False**

**coords.Add(rect)**

**picture.Invalidate()**

**End If**

**End If**

**End Sub**

接下来，我们来看 `PictureBox` 的 `Paint` 事件。每当调用 `PictureBox` 的 `Invalidate()` 方法时，都会触发此方法。在此事件中，我们遍历所有已定义的区域，并将它们绘制到位图图像上。然后，我们检查是否处于拖拽状态。如果是，则使用虚线边框绘制当前正在定义的矩形，并在矩形旁边写入区域 ID。

第 10 章 ■ 图像映射生成器

**195**

**Private Sub PictureBox1_Paint(ByVal sender As Object, ByVal e As_**

**System.Windows.Forms.PaintEventArgs) Handles**

**PictureBox1.Paint**

**Dim r As Rectangle**

**Dim counter As Integer**

**Dim g As Graphics = e.Graphics**

**For counter = 1 To Coords.Count**

**p.DashStyle = Drawing.Drawing2D.DashStyle.Solid**

**r = CType(Coords.Item(counter - 1), Rectangle)**

**g.DrawRectangle(p, r)**

**'在矩形上绘制标签**

**g.DrawString(counter.ToString(), New Font("Arial", 12),** **Brushes.Gray,_**

**r.X, r.Y)**

**Next**

**If dragging Then**

**p.DashStyle = Drawing.Drawing2D.DashStyle.Dash**

**g.DrawRectangle(p, rect)**

**End If**

**End Sub**

然后，我们为所有标签的点击事件定义一个处理程序。通过使用 `Handles` 关键字，我们定义了一个方法来处理所有标签的点击事件。此方法将简单地更改我们绘制矩形时使用的画笔颜色。

**Private Sub ChangeColor_Click(ByVal sender As System.Object, ByVal e As_**

**System.EventArgs) Handles Label1.Click, Label2.Click, Label3.Click,** **Label4.Click**

**p.Color = CType(sender, Label).BackColor**

**End Sub**

以下是“删除”菜单选项的点击事件处理程序：**Private Sub DeleteRect_Click(ByVal sender As Object, ByVal e_**

**As System.EventArgs) Handles DeleteRect.Click**

**Dim r As Rectangle**

**Dim Counter As Integer**

**For Counter = 0 To Coords.Count - 1**

**r = CType(Coords.Item(Counter), Rectangle)**

**If r.Contains(ContextPoint) Then**

**Coords.Remove(r)**

**PictureBox1.Invalidate()**

**Exit For**

**196**

第 10 章 ■ 图像映射生成器

**End If**

**Next**

**End Sub**

**演示**

创建一个新的 Web 窗体，拖入一个 `Label` 控件，并使用以下代码进行编辑：**Public Class ImageMap**

**Inherits System.Web.UI.Page**

**Protected WithEvents ImageMap1 As Apress.Toolkit.ImageMap** **Protected WithEvents Label1 As System.Web.UI.WebControls.Label**

**'此处省略 Web 窗体设计器生成的代码**

**Private Sub Page_Load(ByVal sender As System.Object, ByVal e_**

**As System.EventArgs) Handles MyBase.Load**

**'在此处放置用于初始化页面的用户代码**

**End Sub**

**Private Sub ImageMap1_RegionClicked(ByVal sender As System.Object, ByVal e_**

**As ImageMapEventArgs) Handles**

**ImageMap1.RegionClicked**

**Label1.Text = "您点击了区域 " & e.RegionID**

**End Sub**

**End Class**

接下来，将一个 `ImageMap` 控件拖放到设计器上。点击该控件，然后转到“属性”窗口。现在需要为 `ImageMap` 设置这些属性。确保 Web 文件夹中有一个图像文件（在图 10-2 的示例中，我们使用了一张猫的图片 `Cati-Kitty.jpg`），并将 `FullImagePath` 和 `ImgSrc` 属性都设置为指向 `C:\Inetpub\wwwroot\ApressToolkit\Cati-Kitty.jpg`。

![Image 29](img/index-208_1.png)

![Image 30](img/index-208_2.png)

第 10 章 ■ 图像映射生成器

**197**

**图 10-2.** *浏览* ImageMap *属性* 当然，在大多数情况下，图像的路径是相对路径或根相对路径。这对于图像源来说效果很好，但对于 `FullImagePath` 则不然：它必须是图像文件的完全限定路径，否则将无法在我们的编辑器中加载。设置好这两个属性后，您将看到图像出现在设计器中。

现在，我们可以通过点击省略号来选择 `ImageMap` 属性。这将弹出我们的自定义设计器，如图 10-3 所示。

**图 10-3.** *运行中的* ImageMapEditor

![Image 31](img/index-209_1.png)

**198**

第 10 章 ■ 图像映射生成器

此时，我们可以通过拖拽鼠标开始定义区域。每个区域将按照定义的顺序获得一个数字 ID。在此示例中（见图 10-4），我们选择了 Cati 的每只眼睛。

**图 10-4.** *使用* ImageMapEditor *选择区域* 现在只需点击“应用”按钮并运行项目。在浏览器中，您会注意到鼠标光标在 Cati 的眼睛上方会变成手形光标。

**局限性**

一个局限性是 UI 属性编辑器中的图像大小必须与将渲染到浏览器的图像大小相同。否则，区域的坐标将不精确。此外，“属性”窗口中的属性必须按特定顺序设置。必须先设置图像的完整路径，然后才能编辑 `ImageMap` 属性。

无论是否需要，区域总是会回发到服务器。例如，如果我们希望某个区域直接链接到特定的 URL，我们仍然需要引起一次到服务器的回发，然后从那里重定向到目标 URL。

最后，只能定义矩形区域，而不能定义圆形或多边形区域。

在前面的示例中，如果能对 Cati 的每只眼睛定义一个圆形区域而不是矩形区域，那就更好了。

第 10 章 ■ 图像映射生成器

**199**

**扩展**

正如我们刚才提到的，我们的自定义编辑器是一个很好的扩展候选。通过使用 GDI+ 类，可以增加对 HTML 规范支持的其他区域类型的支持。此外，区域选择本身也可以通过鼠标悬停时高亮显示已定义区域来改进，从而为预定义区域提供良好的视觉提示。

此外，允许区域直接链接到 URL，而不是总是回发到服务器，将是一个很好的补充，并且不需要付出太多努力。您可以轻松地添加一个新属性，例如 `TargetUrl`，它与每个区域一起指定，并且在提供时用作相应 `<area>` 标签的 `href` 属性。如果该属性留空，则输出已知的 `_doPostBack` 函数以引起回发。

第 11 章

■ ■ ■

回顾控件



如今，大多数网站都允许用户对网站提供的内容发表意见。例如，像 Amazon.com 这样的电子商务网站会允许你对其销售的书籍进行一星到五星的评分，而像 MSDN 这样的内容型网站则允许用户对已发表的文章进行一分到九分的评分。这两个网站都允许用户撰写简短的文字评论，并解释他们为何给出这样的评分。

为自己的网站添加此类评论功能非常有用，主要有两个原因：首先，从用户的角度来看，他们可以阅读其他用户的意见；这能让他们在决定是否购买产品或订阅服务之前获得更充分的信息。其次，从网站所有者的角度来看，能够阅读客户提供的评论和反馈是无价的，因为这能让他们迅速识别出不受欢迎的产品并采取相应措施。

**场景**

一个典型的提交评论用户界面包含一个用于填写评论者姓名的文本框、一个用于撰写评论内容的文本区域，以及一组用于表达评分的单选按钮（例如，包含“优秀”、“良好”、“一般”和“较差”的选项）。我们将构建一个名为 `ReviewerForm.ascx` 的用户控件来封装用于获取这些数据的用户界面。

当然，我们需要一种方法来轻松显示所有收集到的数据并将其存储在数据库中。为此，我们将编写两个自定义控件：`LastReview` 和 `Average`。`LastReview` 将显示针对特定产品收到的最后一条评论，以及一个链接，点击该链接将显示该产品的所有可用评论。`Average` 将简单地显示一张图片，代表特定产品的当前平均评分。

**技术**

我们的控件将大量使用 ADO.NET 类来查询 Microsoft SQL Server 数据库。

我们将使用 ADO.NET 库中包含的两个有用的命名空间：`System.Data` 和 `System.Data.SqlClient`。

**201**

![Image 32](img/index-212_1.png)

**202**

第 11 章 ■ 评论控件

前者包含 `DataSet` 类定义，它可以在与数据库断开连接的情况下表示由 SQL SELECT 语句返回的一组记录。后者包含一组有用的类，这些类执行所有经典的 ADO.NET 操作，并针对 Microsoft SQL Server 数据库工作。

**设计**

我们将首先查看用于存储评论的数据库，然后继续探索控件用于检索有用信息（如平均评分和最后一条评论）的每个存储过程。

提供的示例数据库目前是一个 Microsoft SQL Server 数据库。我们选择使用 Microsoft SQL Server，是因为即使是在桌面机器上，由于 MSDE 引擎的存在，它也被广泛使用。请查看图 11-1 中提供的包含 Reviews 表的 ReviewsDB 数据库。

**图 11-1.** *Reviews 表*

在表 11-1 中，对每一列进行了说明。

第 11 章 ■ 评论控件

**203**

**表 11-1.** *Reviews 表定义*

**列**

**描述**

Id_Review

表的主键。它是一个自动递增的整数值。

Id_Product

外键，表示撰写评论所针对的产品 ID。

Author

提交评论的作者姓名。

Review

评论本身的文本，最多允许 8000 个字符。

Rating

表示用户给出的评分的整数。

Status

表示评论的当前状态。可以是活动状态（0）、待审核状态（1）或拒绝状态（2）。

ReviewDate

表示评论提交的日期和时间。

每次向数据库添加新评论时，其状态值都将设置为 *待审核*。

这样做是因为我们假设管理员会使用客户端应用程序在每条评论出现在网站上之前对其进行验证（以确保不显示垃圾评论或不当评论）。如果你不想实现此功能，只需在提供的 `spInsertReview` 存储过程中将 INSERT 语句的最后一个值从 1 改为 0 即可。

**实现**

我们的控件将使用存储过程来检索数据或插入新评论。

我们需要实现四个存储过程：一个用于检索平均评分，一个用于获取最后一条评论，一个用于获取所有评论，以及一个用于插入新评论。

让我们从编写数据库代码开始。我们的第一个存储过程 `review_GetAverage` 用于获取特定产品的平均评分，且仅考虑已批准的评论。

**CREATE PROCEDURE review_GetAverage**

**@productid int**

**AS**

**SELECT average = AVG(Rating)**

**FROM Reviews WHERE Id_Product = @ProductId AND Status = 0**

下一个存储过程 `review_GetLastReview` 使用 SQL TOP 语句来检索按评论日期降序排列的选择结果中的第一条记录。

**CREATE PROCEDURE review_GetLastReview**

**@productid int**

**AS**

**SELECT TOP 1 author, review, rating, ReviewDate**

**FROM Reviews**

**204**

第 11 章 ■ 评论控件

**WHERE ID_PRODUCT=@productid AND status=0**

**ORDER BY ReviewDate DESC**

以下是一个简单的存储过程，可以检索指定产品的所有评论。

**CREATE PROCEDURE review_GetReviews**

**@productid int**

**AS**

**SELECT author, review, rating,ReviewDate**

**FROM Reviews**

**WHERE ID_PRODUCT=@productid AND status=0**

当然，我们还需要一种实际向 Reviews 表添加评论的方法，这正是 `review_InsertReview` 所做的：它接受四个参数，包括产品 ID、作者姓名、评论描述和评分。请注意，没有提供状态或评论日期。实际上，状态会自动设置为 *待审核*，而评论日期则设置为 T-SQL 的 `getdate()` 函数返回的值。

**CREATE PROCEDURE review_InsertReview**

**@productid int,**

**@author varchar(50),**

**@review varchar(8000),**

**@rating int**

**AS**

**INSERT INTO Reviews**

**(ProductId, Author, Review, Rating, Status)**

**VALUES**

**(@productid, @author, @review, @rating, 1)**

现在我们已经有了四个存储过程，需要能够轻松无误地执行它们。为此，我们将编写一个专门用于与它们交互的新类，提供插入新评论、检索特定产品的评论列表等方法。

让我们将这个新类命名为 `ReviewerDB` 类。我们首先定义两个属性，用于获取和设置 `ConnectionString` 和 `ProductID`。

**Public Class ReviewerDB**

**Dim _connection As String**

**Public Property ConnectionString() As String**

**Get**

**Return _connection**

**End Get**

第 11 章 ■ 评论控件

**205**

**Set(ByVal Value As String)**

**_connection = Value**

**End Set**

**End Property**

**Dim _productid As Integer**

**Public Property ProductID() As Integer**

**Get**

**Return _productid**

**End Get**

**Set(ByVal Value As Integer)**

**_productid = Value**

**End Set**

**End Property**

代码继续声明一个用于插入新评论的方法。它接受三个参数：一个包含作者姓名的字符串、一个包含评论描述的字符串，以及一个指定为整数的评分值。

**Public Sub InsertReview(ByVal strName As String, _**

**ByVal strReview As String, ByVal iRating As Integer)**

我们需要创建一个 `SqlCommand` 类的对象来执行存储过程。

**Dim dbConn As New SqlConnection(ConnectionString)**

**Dim dbComm As New SqlCommand**

现在我们可以准备代码来执行 `review_InsertReview` 存储过程了。

我们需要遵循以下步骤：



**1.** 使用 `SqlCommand` 对象指定要使用的连接和存储过程名称，并将命令类型设置为 `StoredProcedure`。

**2.** 使用 `SqlCommand` 类提供的 `Parameters` 集合，按照相应存储过程中指定的确切顺序，指定存储过程中的每个参数。

**3.** 使用 `Parameters` 集合中各项的 `Value` 属性，指定要存储到数据库中的每个参数的值。

现在，让我们看看这些步骤在代码中是如何实现的。

**206**

第 11 章 ■ 审查控件

**dbComm.Connection = dbConn**

**dbComm.CommandText = "review_InsertReview"**

**dbComm.CommandType = CommandType.StoredProcedure**

**dbComm.Parameters.Add("@productid", SqlDbType.Int)** **dbComm.Parameters.Add("@author", SqlDbType.VarChar, 50)** **dbComm.Parameters.Add("@review", SqlDbType.VarChar, 8000)** **dbComm.Parameters.Add("@rating", SqlDbType.Char, 1)** **dbComm.Parameters(0).Value = ProductID**

**dbComm.Parameters(1).Value = strName**

**dbComm.Parameters(2).Value = strReview**

**dbComm.Parameters(3).Value = iRating**

最后，使用 `Try...Finally` 块来确保连接始终被关闭，无论记录插入过程中是否引发了任何异常。

**Try**

**dbConn.Open()**

**dbComm.ExecuteNonQuery()**

**Finally**

**If dbConn.State = ConnectionState.Open Then**

**dbConn.Close()**

**End If**

**End Try**

**End Sub**

该类的其余代码与之前的类似；每个属性都调用一个特定的存储过程，用审查记录填充一个 `DataSet`。

**Public ReadOnly Property GetAllReviews() As DataSet**

**Get**

**Dim dbConn As New SqlConnection(ConnectionString)**

**Dim dbComm As New SqlCommand**

**dbComm.Connection = dbConn**

**dbComm.CommandText = "review_GetReviews"**

**dbComm.CommandType = CommandType.StoredProcedure**

**dbComm.Parameters.Add("@productid", SqlDbType.Int)** **dbComm.Parameters(0).Value = ProductID**

第 11 章 ■ 审查控件

**207**

**Dim da As New SqlDataAdapter(dbComm)**

**Dim ds As New DataSet("REVIEWS")**

**Try**

**da.Fill(ds)**

**Return ds**

**Catch**

**Return Nothing**

**End Try**

**End Get**

**End Property**

**Public ReadOnly Property GetLastReview() As DataSet**

**Get**

**Dim dbConn As New SqlConnection(ConnectionString)**

**Dim dbComm As New SqlCommand**

**dbComm.Connection = dbConn**

**dbComm.CommandText = "review_GetLastReview"**

**dbComm.CommandType = CommandType.StoredProcedure**

**dbComm.Parameters.Add("@productid", SqlDbType.Int)** **dbComm.Parameters(0).Value = ProductID**

**Dim da As New SqlDataAdapter(dbComm)**

**Dim ds As New DataSet("REVIEWS")**

**Try**

**da.Fill(ds)**

**Return ds**

**Catch**

**Return Nothing**

**End Try**

**End Get**

**End Property**

**Public ReadOnly Property GetAverage() As Single**

**Get**

**Dim dbConn As New SqlConnection(ConnectionString)**

**Dim dbCmd As New SqlCommand**

**Dim dbReader As SqlDataReader**

**208**

第 11 章 ■ 审查控件

**dbCmd.Connection = dbConn**

**dbCmd.CommandText = "review_GetAverage"**

**dbCmd.CommandType = CommandType.StoredProcedure**

**dbCmd.Parameters.Add("@productid", SqlDbType.Int)** **dbCmd.Parameters(0).Value = ProductID**

**dbConn.Open()**

**dbReader = dbCmd.ExecuteReader(CommandBehavior.CloseConnection)** **If (dbReader.HasRows) Then**

**dbReader.Read()**

**Dim avg As Object = dbReader.GetValue(0)**

**If (TypeOf avg Is DBNull) Then**

**Return 0**

**Else**

**Return (CType(dbReader.GetValue(0), Single))**

**End If**

**Else**

**Return 0**

**End If**

**End Get**

**End Property**

**End Class**

**LastReview 控件**

这是我们为了在 ASP.NET 应用程序中实现审查功能而编写的第一个自定义控件。该控件将显示一个表格，其中包含针对指定产品的最新审查。此外，它还将实现一个链接，用于显示数据库中存储的所有审查。

该控件继承自 `WebControl` 基类，并实现了 `IPostBackEventHandler` 接口，以支持在用户单击显示所有审查的链接时引发自定义事件。



**<ToolboxData("<{0}:LastReview runat=server></{0}:LastReview>")> _**

**公共类 LastReview**

**继承自 System.Web.UI.WebControls.WebControl**

**实现 IPostBackEventHandler**

除了用于获取和设置 ProductID 与 ConnectionString 的两个属性外，此控件还提供了一个 MaxChars 属性，该属性用于定义允许显示的评论描述字符数。

第 11 章 ■ 审查控件

**209**

**Dim _maxchars As Integer**

**<Bindable(True), Category("Appearance"), DefaultValue("")> _**

**属性 MaxChars() As Integer**

**获取**

**返回 _maxchars**

**结束获取**

**设置(ByVal 值 As Integer)**

**_maxchars = 值**

**结束设置**

**结束属性**

对于本章介绍的控件，我们选择使用 HtmlTextWriter.Output 方法“手动”编写其对应的标记，而不是使用前几章展示的其他替代方案。LastReview 控件实现了两个方法来处理其渲染：RenderLastReview 和 RenderAllReviews，这两个方法都接受一个用于编写 HTML 的 HtmlTextWriter 参数。

第一个渲染方法 RenderLastReview 将渲染一个 HTML 表格，其中包含最新评论的信息以及一个显示所有评论的链接。要渲染的整个 HTML 包含在一个字符串中，该字符串包含占位符，这些占位符稍后将被替换为评论的实际数据，例如：**Str = Str & "<FONT FACE='Verdana, Arial' SIZE='1'><B>作者：</B> [作者]<BR> _**

**<B>评论：</B> [评论] </FONT>"**

为了检索最新评论的信息，我们可以使用 ReviewerDB 类的 GetLastReview 属性。在此之前，我们必须向该类指示 ConnectionString，以便它能够首先建立与数据库的连接，并指定我们想要获取评论的 ProductID。

**Dim ds As DataSet**

**Dim dbutil As New ReviewerDB()**

**dbutil.ConnectionString = ConnectionString**

**dbutil.ProductID = ProductID**

**ds = dbutil.GetLastReview**

当检索到的 DataSet 不为 Nothing 时，代码会将 HTML 字符串中指定的占位符替换为 Reviews 表中的值。MaxChars 属性用于检查评论长度是否大于允许的最大值。如果太长，字符串会被截断，并在剩余部分后附加三个点，表示字符串已被截断。

**210**

第 11 章 ■ 审查控件

**If Not ds Is Nothing Then**

**Dim row As DataRow**

**Dim strReview As String**

**For Each row In ds.Tables(0).Rows**

**'将占位符替换为作者**

**strHTML = strHTML.Replace("[Author]", row("author").ToString())**

**'将占位符替换为评论内容**

**strReview = row("review").ToString()**

**If strReview.Length > MaxChars Then**

**strReview = strReview.Remove(MaxChars - 3,_**

**strReview.Length - MaxChars) & "..."**

**End If**

**strHTML = strHTML.Replace("[Review]", strReview)** 使用 Select Case 块来分析评分值并显示相应的图像（我们使用星星，但您可以使用任何您想要的图像）。

**'将占位符替换为图像源和 ALT 文本**

**Select Case row("rating")**

**Case "1"**

**strHTML = strHTML.Replace("[ImageSrc]",_**

**"images/10star.gif")**

**strHTML = strHTML.Replace("[Vote]", "10 星")** **Case "2"**

**strHTML = strHTML.Replace("[ImageSrc]", _**

**"images/20star.gif")**

**strHTML = strHTML.Replace("[Vote]", "20 星")** **Case "3"**

**strHTML = strHTML.Replace("[ImageSrc]", _**

**"images/30star.gif")**

**strHTML = strHTML.Replace("[Vote]", "30 星")** **Case "4"**

**strHTML = strHTML.Replace("[ImageSrc]", _**

**"images/40star.gif")**

**strHTML = strHTML.Replace("[Vote]", "40 星")** **Case "5"**

**strHTML = strHTML.Replace("[ImageSrc]", _**

**"images/50star.gif")**

**strHTML = strHTML.Replace("[Vote]", "50 星")** **End Select**

最后，使用 GetPostBackEventReference() 方法添加一个 doPostBack() 客户端函数调用，该调用被添加到锚点标签的 onclick 属性中。



第 11 章 ■ 审查控件

**211**

**'将占位符替换为显示所有评论的链接**

**strHTML = strHTML.Replace("[Link]", _**

**Page.GetPostBackEventReference(Me, _**

**"GetAllReviews"))**

**Next**

**output.Write(strHTML)**

当 DataSet 对象等于 Nothing（即未找到符合给定条件的数据）时，会显示一条简单消息，表明该产品尚无任何评论。

**Else**

**output.Write("未找到指定产品的评论。")** **End If**

**End Sub**

`RaisePostBackEvent()` 方法用于在锚点的 `onclick` 事件被触发时接收通知。

**Sub RaisePostBackEvent(ByVal eventArgument As String)**➥

**Implements IPostBackEventHandler.RaisePostBackEvent**

**If eventArgument = "GetAllReviews" Then**

**_renderAllReviews = True**

**End If**

**End Sub**

我们检查 `eventArgument` 参数中接收到的值，以确定控件应执行哪个命令。目前仅支持一个名为 `GetAllReviews` 的命令，但你可以轻松添加自定义命令，并为每个命令处理不同的操作。确认收到 `GetAllReviews` 命令后，我们将内部标志 `_renderAllReviews` 设置为 `True`，以表明用户请求查看所有评论，而不仅仅是最后一条。

但谁会关注这个标志呢？这是重写的 `Render` 方法的工作。

**Protected Overrides Sub Render(ByVal output As**➥

**System.Web.UI.HtmlTextWriter)**

**If (_renderAllReviews) Then**

**RenderAllReviews(output)**

**Else**

**RenderLastReview(output)**

**End If**

**End Sub**

**212**

第 11 章 ■ 审查控件

如果该标志被设置，控件将通过调用 `RenderAllReviews` 方法渲染所有评论；否则（标志未设置时），仅调用 `RenderLastReview` 渲染最后一条评论的详细信息。

你可能已经猜到，`RenderAllReviews` 方法与刚才看到的 `RenderLastReview` 方法非常相似，但存在一些细微差别。在此方法中，会为找到的每条评论创建一个 `TABLE` 标签（同样使用占位符，稍后将从数据库中获取真实数据替换这些占位符）。

**If Not ds Is Nothing Then**

**Dim row As DataRow**

**strHTML = "<font face='arial'><h2>用户对该产品的评价</h2><hr>"**

**Dim strTABLE As String**

**For Each row In ds.Tables(0).Rows**

**strTABLE = strTABLE & "<table width='100%' border='0'**

**cellpadding='0'>**

**<tr><td width='60%'><b>[Author]</b> 写道：<br>[Review]</td><td width='20%' align**

**='center'>[Date]</td><td width='20%' align='right'>评分：<img src='[ImageSrc]'>**

**</td></tr>"**

**strTABLE = strTABLE.Replace("[Author]", _**

**row("author").ToString())**

**strTABLE = strTABLE.Replace("[Review]", _**

**row("review").ToString())**

**strTABLE = strTABLE.Replace("[Date]", _**

**CType(row("ReviewDate"), Date).ToShortDateString())** **Select Case row("rating")**

**Case "1"**

**strTABLE = strTABLE.Replace("[ImageSrc]", "images/10star.gif")** **Case "2"**

**strTABLE = strTABLE.Replace("[ImageSrc]", "images/20star.gif")** **Case "3"**

**strTABLE = strTABLE.Replace("[ImageSrc]", "images/30star.gif")** **Case "4"**

**strTABLE = strTABLE.Replace("[ImageSrc]", "images/40star.gif")** **Case "5"**

**strTABLE = strTABLE.Replace("[ImageSrc]", "images/50star.gif")** **End Select**

**strTABLE = strTABLE & "</table><hr>"**

**Next**

**strHTML = strHTML & strTABLE & "</font>"**

**End If**

第 11 章 ■ 审查控件

**213**

**output.Write(strHTML)**

**End Sub**

**平均控件**

许多网站使用图片来表示产品的平均评分。这是一种有用的方式，能让用户快速且直观地了解社区对某款产品的评价。我们的平均控件将提供此功能，通过显示一个包含位图图像的 HTML `TABLE` 标签，来呈现指定产品的平均评分。



所需代码与之前控件展示的代码非常相似，因此这里不再赘述。

`Render()` 方法用于显示包含位图图像的表格。在代码开头，使用 `ReviewerDB` 对象调用其 `GetAverage` 属性，以获取指定产品的平均评分。

**Protected Overrides Sub Render(ByVal output As System.Web.UI.HtmlTextWriter)** **Dim ds As DataSet**

**Dim dbutil As New ReviewerDB**

**dbutil.ConnectionString = ConnectionString**

**dbutil.ProductID = ProductID**

**Dim average As Single = dbutil.GetAverage**

检索到的数字被转换为整数，并使用 `Select Case` 块将 `[ImageSrc]` 和 `[Vote]` 占位符替换为相应的图像。

**Select Case CInt(average * 4)**

**Case 4**

**strHTML = strHTML.Replace("[ImageSrc]", "images/10star.gif")** **strHTML = strHTML.Replace("[Vote]", "1 star")** **Case 5**

**strHTML = strHTML.Replace("[ImageSrc]", "images/13star.gif")** **strHTML = strHTML.Replace("[Vote]", "1.25 stars")** **Case 6**

**strHTML = strHTML.Replace("[ImageSrc]", "images/15star.gif")** **strHTML = strHTML.Replace("[Vote]", "1.5 stars")** **Case 7**

**strHTML = strHTML.Replace("[ImageSrc]", "images/17star.gif")** **strHTML = strHTML.Replace("[Vote]", "1.75 stars")** **Case 8**

**strHTML = strHTML.Replace("[ImageSrc]", "images/20star.gif")** **strHTML = strHTML.Replace("[Vote]", "2 stars")**

**214**

第 11 章 ■ 审查控件

**Case 9**

**strHTML = strHTML.Replace("[ImageSrc]", "images/23star.gif")** **strHTML = strHTML.Replace("[Vote]", "2.25 stars")** **Case 10**

**strHTML = strHTML.Replace("[ImageSrc]", "images/25star.gif")** **strHTML = strHTML.Replace("[Vote]", "2.5 stars")** **Case 11**

**strHTML = strHTML.Replace("[ImageSrc]", "images/27star.gif")** **strHTML = strHTML.Replace("[Vote]", "2.75 stars")** **Case 12**

**strHTML = strHTML.Replace("[ImageSrc]", "images/30star.gif")** **strHTML = strHTML.Replace("[Vote]", "3 stars")** **Case 13**

**strHTML = strHTML.Replace("[ImageSrc]", "images/33star.gif")** **strHTML = strHTML.Replace("[Vote]", "3.25 stars")** **Case 14**

**strHTML = strHTML.Replace("[ImageSrc]", "images/35star.gif")** **strHTML = strHTML.Replace("[Vote]", "3.5 stars")** **Case 15**

**strHTML = strHTML.Replace("[ImageSrc]", "images/37star.gif")** **strHTML = strHTML.Replace("[Vote]", "3.75 stars")** **Case 16**

**strHTML = strHTML.Replace("[ImageSrc]", "images/40star.gif")** **strHTML = strHTML.Replace("[Vote]", "4 stars")** **Case 17**

**strHTML = strHTML.Replace("[ImageSrc]", "images/43star.gif")** **strHTML = strHTML.Replace("[Vote]", "4.25 stars")** **Case 18**

**strHTML = strHTML.Replace("[ImageSrc]", "images/45star.gif")** **strHTML = strHTML.Replace("[Vote]", "4.5 stars")** **Case 19**

**strHTML = strHTML.Replace("[ImageSrc]", "images/47star.gif")** **strHTML = strHTML.Replace("[Vote]", "4.75 stars")** **Case 20**

**strHTML = strHTML.Replace("[ImageSrc]", "images/50star.gif")** **strHTML = strHTML.Replace("[Vote]", "5 stars")** **End Select**

**output.Write(strHTML)**

**Else**

**output.Write("No average for the specified product.")** **End If**

**End Sub**

第 11 章 ■ 审查控件

**215**

**ReviewerForm 用户控件**

本章开发的第三个控件是 `ReviewerForm` 用户控件，用于从想要填写评论的用户那里获取所需信息。它使用文本框来输入姓名和评论内容，并使用 `RadioButtonList` 来让用户指定评分；此外，还添加了两个验证控件，以检查所有必填字段是否已正确填写。

接下来让我们看看这个用户控件的代码。当用户点击“提交”按钮时，会触发 `Click` 事件，并调用 `ibSubmit_Click()` 事件处理程序。我们使用此方法来执行 `review_InsertReview` 存储过程，该过程将一条新评论插入到数据库中。

**Private Sub ibSubmit_Click(ByVal sender As System.Object, ByVal e As**➥

**System.Web.UI.ImageClickEventArgs) Handles ibSubmit.Click** 首先，我们必须检查所有必填字段是否已正确填写。

这是通过使用 `Page` 类提供的 `IsValid` 属性来实现的。仅当所有验证控件都返回 `True` 时，此属性才会被设置为 `True`。然后创建一个 `ReviewerDB` 对象，并调用其 `InsertReview()` 方法，将用户的输入作为参数传入。

**If Page.IsValid Then**

**Dim dbcontrol As New ReviewerDB**

**dbcontrol.ConnectionString = ConnectionString**

**dbcontrol.ProductID = ProductID**

**dbcontrol.InsertReview(txtName.Text, txtReview.Text, _**

**Integer.Parse(rblRating.SelectedItem.Value))**

**_displayThankYouNote = True**

**End If**

**End Sub**

请注意，在将用户的评论插入数据库后，我们将一个内部标志 `_displayThankYouNote` 设置为 `True`。这样做是为了在渲染时，控件可以显示一条“感谢”消息，而不是显示包含所有输入字段的常规用户界面。

为此，我们再次利用了重写 `Render` 方法的能力。

**Protected Overrides Sub Render(ByVal writer As System.Web.UI.HtmlTextWriter)** **If (_displayThankYouNote) Then**

**RenderThankYouNote(writer)**

**Else**

**MyBase.Render(writer)**

**End If**

**End Sub**

![Image 33](img/index-226_1.png)

**216**

第 11 章 ■ 审查控件

如果发现该标志已被设置，则调用一个辅助渲染方法（`RenderThankYouNote`），该方法仅向用户显示一条友好的消息；如果该标志未被设置，意味着我们需要渲染用于接收用户输入的界面，那么我们就调用 `Render` 的基类实现，这最终将导致渲染用户控件的所有子控件（其文本框、单选按钮列表等）。

**演示**

在开始演示本章开发的任何控件之前，我们需要正确设置 `ReviewsDB` 数据库。

**设置 ReviewsDB 数据库**

启动 Microsoft SQL Server Enterprise Manager，在左侧窗格的树视图中选择目标 SQL Server 的 `Databases` 节点，右键单击它，然后选择 `All Tasks` ➤ `Attach Database...`。输入您解压代码下载中提供的 `ReviewsDB` 数据库文件的路径（见图 11-2）。

**图 11-2.** *Attach Database 对话框*

点击“确定”接受上述对话框后，一个新的 `ReviewsDB` 数据库将附加到您的 SQL Server 上，您应该会看到一条显示“Attaching database has completed successfully.”的消息。

如果您正在运行 MSDE，或者碰巧*没有*在您的机器上安装 Microsoft SQL Server 客户端工具，您仍然可以通过使用 `osql.exe` 实用程序来创建 `ReviewsDB` 数据库。请阅读代码下载中 `readme.txt` 文件提供的说明，了解如何执行此操作。（您可以在 Apress 网站 http://www.apress.com 的下载部分找到本章的代码示例。）

**测试我们的控件**

让我们从 `LastReview` 控件开始。创建一个新的空白 Web 窗体，从工具箱中拖入一个 `LastReview` 控件，并设置以下属性：

*   `ConnectionString` 设置为 Microsoft SQL Server 数据库的连接字符串
*   `ProductID` 设置为 1
*   `MaxChars` 设置为 200

您应该会看到控件的输出从“No reviews for the specified product were found”变为一个包含最新评论的表格，如图 11-3 所示。

**图 11-3.** *设计时的 LastReview 控件*

![Image 35](img/index-228_1.png)

**218**

第 11 章 ■ 审查控件

测试 `Average` 控件与测试 `LastReview` 控件几乎相同。重复我们刚才描述的步骤，这次拖入一个 `Average` 控件，但不要设置 `MaxChars` 属性（因为此控件不提供该属性）。



最后，让我们实际演示一下 ReviewerForm 用户控件。首先创建一个新的空白 Web 表单，然后将 ReviewerForm.ascx 拖放到其上。你将无法使用属性检查器为此用户控件设置自定义属性，因为 Visual Studio .NET 不支持此功能，因此你必须以声明方式作为属性，或在 Page_Load 事件处理程序中通过代码来设置 ConnectionString 和 ProductID 属性。浏览包含 ReviewerForm.ascx 用户控件的 review.aspx 页面的结果如图 11-4 所示。

**图 11-4.** *输入新评论*

第 11 章 ■ 审查控件

**219**

**局限性**

我们设计的一个主要局限性在于，它没有考虑到行为不端的用户可能滥用评论功能，对同一产品提交多条评论，从而试图操纵结果。作为应对措施，我们可以限制每个 IP 地址只能提交一条评论，但这可能会阻止合法用户（例如，共享同一代理服务器的用户）提交他们的评论。

我们可以尝试使用 Cookie 来检测用户是否已对某个产品提交过评论，或者我们可能希望将评论权限限制为仅限注册用户。在下一章中，我们将详细探讨这些选项。

**扩展**

正如我们所看到的，当用户插入一条新评论时，其状态被设置为 *待审核*。我们可以编写一个管理页面，该页面显示一个 DataGrid，列出所有状态为“待审核”的评论，并提供一个按钮以便轻松修改页面。一个好的起点是向 GetAllReviews 存储过程添加一个参数来指定评论状态（目前，它只返回已批准的评论）。此外，可以向 Reviews 表添加一个触发器，用于向管理员发送电子邮件，通知她有一条新评论已提交并等待审核。

另一个有趣的扩展是允许用户对某条评论是否有帮助进行回复。这样，你可以鼓励认真的评论者做出回应，同时读者可以信任那些因发表有用评论而享有良好声誉的评论者所做的评论。

第 12 章

■ ■ ■

民意调查

**随**着各类社区网站的兴趣日益增长，进行民意调查的简便方法已成为此类网站的一个重要功能。它有助于你了解用户群，并衡量他们对不同话题的看法和意见。在本章中，你将学习如何开发一组控件，以便轻松地将此功能添加到你的 Web 应用程序中。

**场景**

民意调查控件的目的是以项目符号列表的形式显示一个多项选择题以及相关的选项。然后用户选择一个选项，通常是匿名的。此外，用户可以查看当前的投票结果。这些结果可以根据网站的外观和风格以多种不同方式呈现。

为了使结果尽可能公平，需要考虑的一个因素是防止用户多次投票，从而操纵结果。

在本章中，我们将构建两个自定义控件——一个用于显示投票，另一个用于显示投票结果。这为实施该控件的开发人员提供了充分的自由，可以根据网站需求自定义控件。

**技术**

我们将把民意调查控件构建为一个复合自定义控件；我们已经在第 1 章中介绍了此类控件的要求。具备 XML 和 XML Schema 的实用知识将很有帮助，因为该控件使用 XML 文件作为其数据源（更多内容将在下一节中介绍）。该控件依赖于 DataSet 对象的功能，这使其能够轻松处理来自任何源的数据（在我们的例子中，是一个 XML 文件）。即使是不精通 XML 的程序员也可以利用 DataSet 对象轻松访问数据。使用 DataSet 的另一个优点是它可以非常容易地被缓存；这有助于提高整体性能。

**221**

**222**

第 12 章 ■ 民意调查

**设计**

在开发民意调查控件之前，需要解决三个主要的设计决策，因为它们将影响其功能设计：控件分离、数据源选择和防止滥用。

**控件分离**

民意调查有两个逻辑部分：第一部分显示投票问题以及相关选项，允许用户为某个选项投票；第二部分显示投票结果。我们可以将这两个功能打包到一个控件中，但易于定制是开发控件时的关键因素。如果你观察现有网站上民意调查控件的使用情况，你会发现大多数网站喜欢将投票控件及其结果分开显示。从现有的使用模式中汲取灵感，我们将构建两个独立的控件。不过，如果你愿意，也可以将这两个控件合并为一个，并提供一种方式（例如，一个枚举属性）让用户选择显示哪个或哪些部分。

**数据源选择**

在第 11 章中，我们选择让控件针对数据库工作。为了展示一种不同的方法，本章我们将改用简单的 XML 文件。在此文件中，我们将存储投票问题、答案选项以及从用户处收集的投票。当然，如果你愿意，也可以存储任何其他信息，例如提交投票的机器的 IP 地址（为了简化，我们的控件将暴露一个我们可以监听的事件）。

选择 XML 文件作为数据存储有一些优点，例如能够快速轻松地编辑文件，例如，如果你想更正投票问题中的拼写错误或更改某个可用答案。缺点方面，最明显的是多个控件实例同时尝试写入同一文件时产生的问题。我们需要在编码时考虑到这一点，以避免锁定问题。

**防止滥用**

恶意用户可能试图通过多次投票来操纵投票结果，从而使他们偏好的选项获胜。在当前的互联网基础设施下，如果进行匿名投票，则无法完全防止此类滥用行为。一种技术是记录投票用户的 IP 地址，并禁止来自同一地址的任何连续投票。这种技术虽然被广泛使用，但有两个缺陷。第一个缺陷涉及用户的隐私；如果你记录 IP 地址，实际上可能违反隐私准则，因为你的投票不再保持匿名。第二个缺陷是许多用户与其他用户共享 IP 地址，可能是通过代理服务器。这意味着

![Image 36](img/index-232_1.png)

第 12 章 ■ 民意调查

**223**

如果使用代理服务器，合法用户可能会被禁止投票；此外，同一用户每次连接到其 ISP 时可能拥有不同的 IP 地址（从而可以提交新的投票）。

另一种技术是限制用户在会话期间只能投票一次。这种技术可以防止对投票结果的基本滥用。在这种情况下，破解方法包括用户启动另一个浏览器实例，开始一个新会话，然后再次投票。



另一种替代方案是在用户浏览器中存储一个 cookie，这样你的控件就能在用户每次返回投票页面时追踪他。然而，有些浏览器不支持 cookie，或者有些用户明确禁用了它们——在这些情况下，我们会拒绝他们的投票。这只会影响极少数用户群体，也是我们当前控件所采用的方法。

**实现**

正如我们刚才提到的，Straw Poll 控件将使用一个 XML 文件作为其后端数据存储。

因此，我们首先定义控件将支持的 XML 模式，然后详细介绍每个控件。

**投票模式**

图 12-1 是我们模式文件的图示化表示，如 VS .NET 编辑器所示。

**图 12-1.** *投票模式定义*

`<Polls>` 是根元素。该元素包含一个 `<Poll>` 子元素。我们本可以在此定义多个 `<Poll>` 元素，虽然使用 XSLT 或其他代码合并多个文件可能有用，但在这里，保持每个文件小巧更有意义，因此在模式中，`<Polls>` 元素恰好包含一个 `<Poll>` 子元素。`<Poll>` 元素保存了我们控件的所有关键数据。它有一个名为 `Question` 的属性，用于存放投票问题。嵌套在 `<Poll>` 元素内部的是 `<PollChoice>` 元素，它们定义了投票的多个选项。这些元素有三个属性：`Value`、`Text` 和 `Votes`。`Value` 属性保存投票项的值，`Text` 属性保存实际显示给用户的文本，`Votes` 属性包含特定 `PollChoice` 的得票数。

在 `<Poll>` 元素内部，定义了一个唯一性约束。它指定了 `<PollChoice>` 元素的 `Value` 属性在每个 `Poll` 元素内必须是唯一的。

我们定义了一个名为 `limString` 的新简单类型。它用于限制用于表述问题或投票选项的字符串长度，最多为 300 个字符。

**<?xml version="1.0" ?>**

**<xs:schema id="Polls" targetNamespace="http://Apress.com/XmlPoll.xsd"**

********elementFormDefault="qualified">**

**<xs:element name="Polls" >**

**<xs:complexType>**

**<xs:sequence>**

**<xs:element name="Poll">**

**<xs:complexType>**

**<xs:sequence>**

**<xs:element name="PollChoice"**

**minOccurs="1"**

**maxOccurs="unbounded">**

**<xs:complexType>**

**<xs:attribute name="Value"**

**type="xs:integer" />**

**<xs:attribute name="Text"**

**type="xs:limString" />**

**<xs:attribute name="Votes"**

**type="xs:nonNegativeInteger" />**

**</xs:complexType>**

**</xs:element>**

**</xs:sequence>**

**<xs:attribute name="Question"**

**type="xs:limString" />**

**</xs:complexType>**

**<xs:unique name="uniqueValues">**

**<xs:selector xpath="." />**

**<xs:field xpath="PollChoice/@Value" />**

**</xs:unique>**

**</xs:element>**

**</xs:sequence>**

**</xs:complexType>**

**</xs:element>**

**<xs:simpleType name="limString">**

**<xs:restriction base="xs:string">**

**<xs:maxLength value="300" />**

**</xs:restriction>**

**</xs:simpleType>**

**</xs:schema>**

以下列表显示了一个符合上述 XML 模式的示例 XML 文件，因此它可以被 Straw Poll 控件使用。这个特定文件名为 PollDetails.xml。对于你网站中使用的每个投票问题，你都需要创建一个新的 XML 文件。

**<?xml version="1.0" ?>**

**<Polls >**

**<Poll Question="你最喜欢的 .NET 语言是？">**

**<PollChoice Value="1" Text="C#" Votes="0" />**

**<PollChoice Value="2" Text="VB.NET" Votes="0" />**

**<PollChoice Value="3" Text="托管 C++" Votes="0" />**

**<PollChoice Value="4" Text="JScript.NET" Votes="0" />**

**<PollChoice Value="5" Text="J#.NET" Votes="0" />**

**<PollChoice Value="6" Text="其他" Votes="0" />**

**</Poll>**

**</Polls>**

**XmlPoll 和 XmlPollResult 控件**



这两个 UI 控件将具备一些相似的功能，因此我们创建一个抽象（MustInherit）类供它们继承。我们还将声明一个 EventArgs 对象和委托对象，用于处理投票时触发的事件。

我们的第一个控件是一个名为 XmlPoll 的复合自定义控件。它的职责是加载用户指定的 XML 文件，并构建相关的 UI 来显示投票问题及其多个选项。此外，该控件还负责将用户的投票结果保存回 XML 文件。它还会触发一个事件，允许你在需要时捕获额外的用户信息。

此外，我们还将编写另一个控件 XmlPollResult，用于以图形方式显示投票结果。

**226**

第 12 章 ■ 简易投票

自定义事件的参数

如前所述，XmlPoll 控件在投票时会触发一个事件。为了让监听该事件的代码能够发挥作用，事件应包含投票选项的值和文本信息。因此，我们创建了一个自定义的 VoteEventArgs 类，派生自 System.EventArgs。如下所示，VoteEventArgs 类的构造函数接受两个参数：所选投票选项的文本及其值，用于初始化其私有字段。该类还将这两个值作为属性公开。

以下是 VoteEventArgs 类：

**Imports System**

**Imports System.Web.UI**

**Imports System.Data**

**Imports System.IO**

**Imports System.Web.UI.WebControls**

**Imports System.Web.Caching**

**Imports System.Web**

**Namespace Apress.Toolkit**

**Public Class VoteEventArgs**

**Inherits System.EventArgs**

**Private _voteValue As String**

**Public Property VoteValue As String**

**Get**

**Return Me._voteValue**

**End Get**

**Set(ByVal value As String)**

**Me._voteValue = Value**

**End Set**

**End Property**

**Private _voteText As string**

**Property VoteText As String**

**Get**

**Return Me._voteText**

**End Get**

**Set(ByVal value As String)**

**Me._voteText = Value**

**End Set**

**End Property**

第 12 章 ■ 简易投票

**227**

**Sub New(ByVal voteText As String, ByVal voteValue As String)** **Me._voteValue = voteValue**

**Me._voteText = voteText**

**End Sub**

**End Class**

PollBase 基类

如前所述，我们将定义一个抽象基类，让我们的两个控件继承自该类，以便获得它们共有的某些通用功能。我们将这个类命名为 PollBase，并使其继承自 Control。该类中包含一个受保护的 DataSet 和一些 Style 变量；这些变量将使开发者能够轻松修改控件的外观和风格。代码开头是一个私有属性，稍后将在 LoadXml() 方法中与 Context.Cache 对象配合使用，以确保不会过于频繁地读取文件系统。

**Public MustInherit Class PollBase**

**Inherits Control**

**Protected xmlSet As DataSet**

**Private ReadOnly Property cacheString As String**

**Get**

**Return Me.UniqueID & "xmlSet"**

**End Get**

**End Property**

**Private _questionStyle As Style = New Style()**

**Private _tableStyle As TableStyle = New TableStyle()**

**Private _headerItemStyle As TableItemStyle = New TableItemStyle()** **Private _bodyItemStyle As TableItemStyle = New TableItemStyle()** **Private _footerItemStyle As TableItemStyle = New TableItemStyle()** 现在我们创建公共属性来访问这些私有字段，如下所示：**Public Property QuestionStyle As Style**

**Get**

**Return Me._questionStyle**

**End Get**

**Set(ByVal value As Style)**

**Me._questionStyle = value**

**228**

第 12 章 ■ 简易投票

**End Set**

**End Property**

**Public Property TableStyle As WebControls.TableStyle**

**Get**

**Return Me._tableStyle**

**End Get**

**Set(ByVal Value As WebControls.TableStyle)**

**Me._tableStyle = value**

**End Set**

**End Property**

**Public Property XmlFile As String**

**Get**

**If ViewState("xmlFile") Is Nothing Then**

**Return String.Empty**

**Else**

**Return CType(ViewState("xmlFile"), String)**

**End If**

**End Get**



**Set(ByVal value As String)**

**ViewState("xmlFile") = value**

**End Set**

**End Property**

此处展示的最后一个属性 XmlFile，是我们控件所需的核心属性之一。XmlFile 属性保存 XML 文件的完整路径，例如：C:\Inetpub\wwwroot\ApressToolkit\PollDetails.xml。该文件用于填充控件。其余属性仅用于访问之前定义的各种私有 Styles 变量，因此未在上面的列表中全部显示。

加载数据

LoadXml() 方法处理了前面提到的问题：当控件的多个实例同时访问 XML 文件时，可能会出现文件锁定问题。为了解决这个问题，XML 文件通过 System.IO.FileStream 对象打开。这里使用了 FileStream 对象构造函数的重载，该重载接受一个 FileShare 枚举作为参数。将 FileShare 枚举设置为 ReadWrite 可确保不会发生文件锁定。

第 12 章 ■ 简易投票

**229**

此外，还使用了 SyncLock 关键字，以确保在给定时间内只有一个线程可以执行该块内的代码。无论有多少不同的线程调用此方法，SyncLock 块内的代码都只执行一次。我们使用从 XmlFile 属性返回的字符串对象作为排他锁。

SyncLock Me.XmlFile

由于并非每个访问网站的用户都会投票，因此投票数据保持相对静态。我们利用这一优势，缓存从 XML 文件填充数据的 DataSet，以提高控件的性能。ASP.NET 内置的缓存功能非常强大；我们使用其中一种功能，允许我们根据依赖文件的更改来使缓存失效。在我们的案例中，我们希望当底层 XML 文件更新时缓存失效；这可以通过使用 System.Web.Caching 命名空间中的 CacheDependency 类非常轻松地实现。以下代码行添加了对 XML 文件的缓存依赖：Dim cacheDepend As CacheDependency = New CacheDependency(Me.XmlFile) LoadXml() 方法的完整代码清单如下所示。我们的控件使用相同的方法来读取投票数据。

**Protected Sub LoadXml()**

**If Context.Cache(Me.cacheString) Is Nothing Then**

**If File.Exists(Me.XmlFile) Then**

**Dim readStream As FileStream**

**Try**

**readStream = New FileStream(Me.XmlFile, FileMode.Open, _**

**FileAccess.Read, FileShare.ReadWrite)**

**Me.xmlSet = New DataSet()**

**SyncLock Me.XmlFile**

**Me.xmlSet.ReadXml(readStream)**

**End SyncLock**

**Dim cacheDepend As CacheDependency = _**

**New CacheDependency(Me.XmlFile)**

**Context.Cache.Insert(Me.cacheString, Me.xmlSet, _**

**cacheDepend)**

**Finally**

**readStream.Close()**

**End Try**

**Else**

**Throw New ArgumentException("The XML data source file " _**

**& "does not exist!")**

**End If**

**230**

第 12 章 ■ 简易投票

**Else**

**Me.xmlSet = CType(Context.Cache(cacheString), DataSet)** **End If**

**End Sub**

**End Class**

**End Namespace**

**XmlPoll 控件**

现在我们可以开始构建控件了。以下是 XmlPoll 控件的代码：**Imports System**

**Imports System.Web.UI**

**Imports System.Data**

**Imports System.IO**

**Imports System.Web.UI.WebControls**

**Imports System.Web.Caching**

**Imports System.Web**

**Namespace Apress.Toolkit**

**Public Class XmlPoll**

**Inherits PollBase**

**Implements INamingContainer**

**Public Event VoteCast As VoteCastEventHandler**

**Private optList As RadioButtonList**

**Private _optionStyle As Style = New Style**

**Private _buttonStyle As Style = New Style**

**Private _renderView As RenderView = RenderView.Poll**

XmlPoll 类实现了 INamingContainer 标记接口，并继承自 PollBase。我们还定义了一个新事件 VoteCast，如前所述，该事件在投出有效票时触发。需要向此控件添加两个进一步的属性，如下所示：

**Public Property OptionStyle As Style**

**Get**

**Return _optionStyle**



**End Get**

**Set(value As Style)**

**_optionStyle = value**

**End Set**

**End Property**

第 12 章 ■ 民意调查

**231**

**Property ButtonStyle As Style**

**Get**

**Return _buttonStyle**

**End Get**

**Set(value As Style)**

**_buttonStyle = value**

**End Set**

**End Property**

这些属性直截了当，无需解释。

创建 XmlPoll 的子控件

我们重写 `CreateChildControls()` 方法，以创建控件的大部分用户界面。根据 `_renderView` 私有字段的当前值，我们的控件将创建不同的子层级结构。前两种情况较为简单，在这两种情况下，我们的控件都只创建一个子控件，即一个用于输出消息的 Label 控件。

**If (_renderView = RenderView.DuplicateVote) Then**

**Dim lbl As Label = New Label**

**lbl.Text = "您已在此投票中投过票。"**

**Controls.Add(lbl)**

**Return**

**ElseIf (_renderView = RenderView.ThankYouNote) Then**

**Dim lbl As Label = New Label**

**lbl.Text = "感谢您的投票！"**

**Controls.Add(lbl)**

**Return**

**End If**

当 `_renderView` 字段设置为 `RenderView.Poll` 时，真正的工作才开始。首先，调用从 `PollBase` 类继承的 `LoadXml()` 方法，从 XML 文件加载数据。

**MyBase.LoadXml()**

**Dim table As New Table()**

**table.ApplyStyle(Me.TableStyle)**

数据加载完成后，创建一个 Table 对象并将其添加到当前控件的 Controls 集合中。我们还使用从 `WebControl` 类继承的 `ApplyStyle()` 方法将 `TableStyle` 应用于该 Table。因此，使用者只需更改 `TableStyle` 属性的值，即可完全修改由我们的 `XmlPoll` 控件生成的表格样式。

**232**

第 12 章 ■ 民意调查

**Dim headerRow As TableRow = New TableRow()**

**Dim questionLabel As Label = New Label**

**questionLabel.ApplyStyle(QuestionStyle)**

**questionLabel.Text = Me.xmlSet.Tables("Poll").Rows(0)("Question").ToString()** **Dim headerCell As TableCell = New TableCell**

**headerCell.Controls.Add(questionLabel)**

**headerRow.Cells.Add(headerCell)**

**headerRow.ApplyStyle(HeaderItemStyle)**

**table.Rows.Add(headerRow)**

在这段代码中，创建了一个新的 TableRow 和一个 Label。Label 的 Text 属性被设置为从 DataSet 中检索到的投票问题。这是通过使用 `Tables` 属性获取表集合，然后在默认属性下按名称检索 `Poll` 表来实现的。接着，我们使用 `Rows` 属性访问 `RowCollection`，并使用默认属性检索第一行。最后，使用默认属性找到名为 `Question` 的列下的单元格。然后，将该 Label 添加到一个 TableCell 中，该 TableCell 被插入到一个 TableRow 中，最终被添加到 Table 中。

**Dim bodyRow As TableRow = New TableRow()**

**optList = New RadioButtonList()**

**With optList**

**.ApplyStyle(OptionStyle)**

**.DataSource = Me.xmlSet.Tables("PollChoice")**

**.DataTextField = "Text"**

**.DataValueField = "Value"**

**.DataBind()**

**.SelectedIndex = 0**

**End With**

**Dim bodyCell As TableCell = New TableCell()**

**bodyCell.Controls.Add(optList)**

**bodyRow.Cells.Add(bodyCell)**

**bodyRow.ApplyStyle(BodyItemStyle)**

**table.Rows.Add(bodyRow)**

一个新的 TableRow 用于容纳 RadioButtonList 控件。RadioButtonList 控件从 DataSet 中填充数据，并数据绑定到 `PollChoices` 表的 `Text` 和 `Value` 列。

第 12 章 ■ 民意调查

**233**

最后，将 RadioButtonList 添加到一个 TableCell 中，然后将其添加到 TableRow，再插入到 Table 中。请注意，这里我们也为 TableRow 和 RadioButtonList 设置了样式。

**Dim pollButton As Button = New Button()**

**pollButton.ApplyStyle(ButtonStyle)**

**pollButton.Text = "投票！"**

**AddHandler pollButton.Click, AddressOf Me.PollButton_Click** **Dim footerRow As TableRow = New TableRow()**

**Dim footerCell As TableCell = New TableCell()**

**footerCell.Controls.Add(pollButton)**

**footerRow.Cells.Add(footerCell)**

**footerRow.ApplyStyle(FooterItemStyle)**

**table.Rows.Add(footerRow)**

**MyBase.Controls.Add(table)**

**End Sub**

在 `CreateChildControls()` 方法的最后一个代码块中，又添加了一个 TableRow，这次其中包含一个 Button 控件。定义了按钮 Click 事件的事件处理程序，并将按钮添加到表格中。

处理投票提交

现在您可以看到 `pollButton.Click` 事件的事件处理程序。

**Private Sub PollButton_Click(ByVal sender As Object, ByVal e As _**

**EventArgs)**

**If Context.Request.Browser.Cookies Then**

**Dim cookieKey As String = Me.UniqueID**

**Dim cookieValue As Integer = _**

**Me.xmlSet.Tables("Poll").Rows(0)("Question").GetHashCode()** 当用户提交投票时，会调用 `PollButton_Click()` 方法。该方法首先检查用户的浏览器是否支持 Cookie。如果支持，则创建两个重要变量：`cookieKey`，它基于投票控件的 `UniqueID` 属性，以确保 Cookie 键在 Web 应用程序中保持唯一。同时，从 DataSet 中检索投票问题，根据其字符串值计算哈希值，并将其存储在 `cookieValue` 变量中。`string` 类的 `GetHashCode()` 方法返回它所引用的字符串的哈希值（以整数形式），该哈希值被计算为在您可能创建的所有字符串实例中是唯一的。

**234**

第 12 章 ■ 民意调查

**Dim pollCookie As HttpCookie = _**

**Context.Request.Cookies.Item("pollCookie")**

**If pollCookie Is Nothing Then**

**AddVote(cookieKey, CStr(cookieValue))**

**Else**

**If Not pollCookie.Values(cookieKey) = CStr(cookieValue) Then** **AddVote(cookieKey, CStr(cookieValue))**

**Else**

**SetRenderView(RenderView.DuplicateVote)**

**End If**

**End If**

**End If**

**End Sub**

首先，检查是否存在名为 `"pollCookie"` 的 Cookie。如果不存在，则说明用户是第一次投票，因此调用 `AddVote` 方法。`cookieKey` 和 `cookieValue` 的字符串表示形式被传递给此方法。

如果 Cookie 存在，我们还会比较存储在 Cookie 中的哈希码与当前的哈希码。如果它们不匹配，则说明问题可能已更改，因此允许用户通过调用 `AddVote()` 方法进行投票。相反，如果我们检测到 Cookie 包含与当前投票匹配的键，则禁止用户再次投票，并通过调用 `SetRenderView` 方法（参数为 `RenderView.DuplicateVote`）显示适当的消息。

让我们看看 `AddVote` 是什么样的。

**Private Sub AddVote(ByVal cookieKey As String, ByVal cookieValue As String)** **SaveXml(cookieKey, CStr(cookieValue))**

**WriteCookie(cookieKey, CStr(cookieValue))**

**SetRenderView(RenderView.ThankYouNote)**

**Me.OnVoteCast(New VoteEventArgs(Me.optList.SelectedItem.Text, _**

**Me.optList.SelectedItem.Value))**

**End Sub**

首先，它调用 `SaveXml` 将新投票添加到数据文件中。然后调用 `WriteCookie`，它将负责将新的键/值写入 Cookie，以标识该用户已对此特定投票投过票。最后，设置适当的视图并触发 `VoteCast` 事件。

添加新投票

现在让我们看看 `AddVote` 执行的每个任务，从用于将用户投票保存到 XML 文件的 `SaveXml()` 方法开始。

第 12 章 ■ 民意调查

**235**

**Private Sub SaveXml(ByVal cookieKey As String, _**

**ByVal cookieValue As String)**

**Dim selRow As DataRow() = _**

**Me.xmlSet.Tables("PollChoice").Select("Value = " & _**

**Me.optList.SelectedItem.Value)**



它首先使用 `DataTable.Select()` 方法从 DataTable 中提取 DataRow 对象。由于每个投票项的值都是唯一的，只要 XML 文件有效，就可以安全地假设 `Select()` 方法只返回单个 DataRow。接下来，我们继续看更新 DataSet 的代码，如下所示：**Dim votes As Integer = CType(selRow(0)("Votes"), Integer)** **selRow(0)("Votes") = votes + 1**

**Me.xmlSet.AcceptChanges()**

**Dim writeStream As FileStream**

**Try**

**writeStream = New FileStream(Me.XmlFile, FileMode.Truncate, _**

**FileAccess.Write, FileShare.ReadWrite)**

**SyncLock Me.XmlFile**

**Me.xmlSet.WriteXml(writeStream)**

**End SyncLock**

**Finally**

**If Not writeStream Is Nothing Then**

**writeStream.Close()**

**End If**

**End Try**

**End Sub**

在这里，我们从 DataRow 中检索 Votes 列，递增其值，然后将其设置回 DataRow。调用 DataSet 的 `AcceptChanges()` 方法以使更改永久生效。最后，使用 FileStream 对象将 DataSet 写入 XML 文件，其方式与 `LoadXml()` 方法类似。你可以看到这里使用了 `SyncLock`。此控件不能同时进行读写操作。如果 `LoadXml()` 方法想要读取文件，它必须等到 `SaveXml()` 方法完成写入并释放对象的排他锁，反之亦然。

更新 XML 文件后，我们需要更新发送给客户端的 cookie，以表明用户参与了特定投票。

**Private Sub WriteCookie(ByVal cookieKey As String, _**

**ByVal cookieValue As String)**

**Dim pollCookie As HttpCookie = Context.Request.Cookies("pollCookie")**

**236**

第 12 章 ■ 简易投票

**If (pollCookie Is Nothing) Then**

**pollCookie = New HttpCookie("pollCookie")**

**End If**

**pollCookie.Values.Add(cookieKey, cookieValue)**

**pollCookie.Expires = DateTime.MaxValue**

**Context.Response.Cookies.Add(pollCookie)**

**End Sub**

首先，我们尝试获取现有的 pollCookie 进行更新，如果没有找到，则创建一个新的。其过期时间设置为 DateTime 的最大值，因此它不会过期。将 cookieKey 和 cookieValue 变量添加到 cookie 中，然后将该 cookie 添加到将发送到浏览器的响应中。

下一步是使用简单的 `SetRenderView` 方法设置正确的渲染视图。

**Private Sub SetRenderView(ByVal renderView As RenderView)** **_renderView = renderView**

**ChildControlsCreated = False**

**End Sub**

作为最后一步，剩下的就是触发 VoteCast 事件，为此需要调用 `OnVoteCast`。

**Me.OnVoteCast(New VoteEventArgs(Me.optList.SelectedItem.Text, _**

**Me.optList.SelectedItem.Value))**

用户选择的投票选项的 Text 和 Value 作为参数传递给 VoteEventArgs 类。

`OnVoteCast` 方法会引发 VoteCast 事件，并传递相应的参数。

**Protected Overridable Sub OnVoteCast(ByVal voteDetails As _**

**VoteEventArgs)**

**RaiseEvent VoteCast(Me, voteDetails)**

**End Sub**

**End Class**

**End Namespace**

此方法完成了 XmlPoll 控件的实现。

第 12 章 ■ 简易投票

**237**

**显示投票结果**

如前所述，我们还在编写一个 XmlPollResult 控件，其目的是以图形方式显示投票结果。该控件的设计和实现与之前的控件非常相似，不同之处在于它不显示 RadioButtonList，而是显示投票结果。有几种不同的方式可以向用户显示结果。这些方式包括使用纯文本显示票数，以及使用图像（例如饼图）。在本实现中，使用了一个 1×1 像素的 GIF 图像（通常是单色），并且该图像会根据票数进行拉伸。这会产生一种柱状图效果，其大小会随票数变化而变化。此外，该控件的用户可以为图像选择与整个网站设计相匹配的颜色。



我们将把这个控件编码为一个复合自定义控件；现在来看看它的代码。

**Imports System**

**Imports System.Web.UI**

**Imports System.Data**

**Imports System.IO**

**Imports System.Web.UI.WebControls**

**Imports System.Web.Caching**

**Namespace Apress.Toolkit**

**Public Class XmlPollResult**

**Inherits XmlPollBase**

**Implements INamingContainer**

该控件所需的大部分属性和字段都已从 XmlPollBase 继承，但我们需要定义一个新的属性 ImageSrc，用于保存条形图所使用的图像。

**Public Property ImageSrc() As String**

**Get**

**Dim o As Object = ViewState("imageSrc")**

**If Not (o Is Nothing) Then**

**Return CType(o, String)**

**Else**

**Return String.Empty**

**End If**

**End Get**

**Set(ByVal value As String)**

**ViewState("imageSrc") = value**

**End Set**

**End Property**

**238**

第 12 章 ■ 简易投票

与 XmlPoll 控件一样，我们将重写 CreateChildControls() 方法来创建控件的用户界面。同时，我们也会在重写的 CreateChildControls 方法中调用继承而来的 LoadXml() 方法，就像我们在 XmlPoll 中所做的那样。

**Protected Overrides Sub CreateChildControls()**

**Controls.Clear()**

**MyBase.LoadXml()**

**Dim table As table = New table()**

**table.ApplyStyle(TableStyle)**

**Dim questionLabel As Label = New Label()**

**questionLabel.ApplyStyle(QuestionStyle)**

**questionLabel.Text = Me.xmlSet.Tables("Poll").Rows(0)("Question")** **Dim headerCell As TableCell = New TableCell()**

**headerCell.Controls.Add(questionLabel)**

**Dim noOfRows As Integer = _**

**Me.xmlSet.Tables("PollChoice").Rows.Count**

**headerCell.ColumnSpan = 3**

**Dim headerRow As TableRow = New TableRow()**

**headerRow.Cells.Add(headerCell)**

**headerRow.ApplyStyle(HeaderItemStyle)**

**table.Rows.Add(headerRow)**

请注意，此方法的前几行与 XmlPoll 的 CreateChildControls() 方法完全相同。唯一的区别在于，包含问题文本的单元格的 ColumnSpan 属性等于表格的列数。这意味着该单元格将横跨整个图表。

**Dim TotalVotes As Integer = 0**

**Dim pos As Integer**

**Dim dr As DataRow**

**For Each dr In Me.xmlSet.Tables("PollChoice").Rows** **TotalVotes += CType(dr("Votes"), Integer)**

**Next**

在这里，我们遍历数据表中的每一行，并将投票数累加到总票数中。

**For Each dr In Me.xmlSet.Tables("PollChoice").Rows** **Dim pollRow As TableRow = New TableRow**

第 12 章 ■ 简易投票

**239**

**Dim nameCell As TableCell = New TableCell**

**nameCell.Width = Unit.Percentage(50)**

**nameCell.Controls.Add(New LiteralControl(dr("Text").ToString()))** **Dim imgCell As TableCell = New TableCell**

**imgCell.Width = Unit.Percentage(35)**

前面的 For Each 循环在每一步中创建一个新行，添加一个新单元格来包含投票问题的文本，并定义一个新单元格用于包含条形图。然后，代码会根据投票百分比动态调整指定图像的 Width 属性，以拉伸所提供的图像。

**Dim voteCount As Integer**

**voteCount = CType(dr("Votes"), Integer)**

**Dim img As Image = New Image**

**img.ImageUrl = Me.ImageSrc**

**'计算宽度的百分比**

**img.Width = Unit.Percentage((CDbl(voteCount) / _**

**CDbl(TotalVotes)) * 100)**

**img.Height = Unit.Parse("15")**

**imgCell.Controls.Add(img)**

其余代码的流程类似，应该很容易理解，无需额外解释。

**'添加百分比和投票数**

**Dim valueCell As TableCell = New TableCell**

**valueCell.Width = Unit.Percentage(15)**

**valueCell.Controls.Add(New LiteralControl( _**

**img.Width.Value.ToString("0.00") & _**

**" (" & voteCount.ToString() & ")"))** **pollRow.Cells.Add(nameCell)**

**pollRow.Cells.Add(imgCell)**

**pollRow.Cells.Add(valueCell)**

在方法的最后，将最后几行添加到表格中，并将该表格添加为控件的子控件。

**pollRow.ApplyStyle(BodyItemStyle)**

**table.Rows.Add(pollRow)**

**Next**

**'添加页脚**



**Dim footerRow As TableRow = New TableRow**

**240**

第 12 章 ■ 民意调查

**Dim footerCell As TableCell = New TableCell**

**footerCell.ColumnSpan = 3 ' 已更改**

**footerCell.Controls.Add(New LiteralControl("总票数: " & TotalVotes))** **footerRow.Cells.Add(footerCell)**

**footerRow.ApplyStyle(FooterItemStyle)**

**table.Rows.Add(footerRow)**

**Me.Controls.Add(table)**

**End Sub**

**End Class**

至此，我们控件的实现细节就完成了。

**演示**

首先，我们来测试一下我们的 XmlPoll 控件；创建一个 Poll.aspx 页面，并添加以下内容：

**<%@ Page Language="VB" %>**

**<%@ Register TagPrefix="Apress" Namespace="Apress.Toolkit"** ➥

**Assembly="Apress.Toolkit" %>**

**<script runat="server">**

**Private Sub Page_Load(ByVal sender As System.Object, _**

**ByVal e As System.EventArgs) Handles MyBase.Load**

**StrawPoll.XmlFile = Server.MapPath("PollDetails.xml")** **StrawPoll.TableStyle.BorderColor = System.Drawing.Color.Red** **StrawPoll.TableStyle.BorderWidth = New Unit(2)**

**StrawPoll.QuestionStyle.ForeColor = System.Drawing.Color.Gray** **End Sub**

**</script>**

**<html>**

**<head>**

**</head>**

**<body>**

**<form runat="server">**

**<Apress:XmlPoll id="StrawPoll" runat="server"></Apress:XmlPoll>**

**<br><br>**

**<asp:HyperLink id="HyperLink1" runat="server"**

**NavigateUrl="PollResult.aspx">结果</asp:HyperLink>**

**</form>**

**</body>**

**</html>**

![Image 37](img/index-250_1.png)

第 12 章 ■ 民意调查

**241**

浏览该页面后，您应该会看到以下屏幕（见图 12-2），并且能够提交您的投票。

**图 12-2.** *提交投票*

现在，让我们使用 XmlPollResults 控件来显示投票结果。创建一个名为 PollResult.aspx 的新页面，代码如下：

**<%@ Page Language="VB" %>**

**<%@ Register TagPrefix="Apress" Namespace="Apress.Toolkit"** ➥

**Assembly="Apress.Toolkit" %>**

**<script runat="server">**

**Private Sub Page_Load(ByVal sender As System.Object, _**

**ByVal e As System.EventArgs) Handles MyBase.Load**

**StrawPollResult.XmlFile = Server.MapPath("PollDetails.xml")** **StrawPollResult.TableStyle.BorderColor = System.Drawing.Color.Red** **StrawPollResult.TableStyle.BorderWidth = New Unit(2)**

**StrawPollResult.ImageSrc = Server.MapPath("bar.gif")** **End Sub**

**</script>**

**<html>**

**<head>**

**</head>**

**<body>**

**<form runat="server">**

![Image 38](img/index-251_1.png)

**242**

第 12 章 ■ 民意调查

**<Apress:XmlPollResult id="StrawPollResult" runat="server">**

**</Apress:XmlPollResult>**

**</form>**

**</body>**

**</html>**

浏览到新创建的页面后，您应该会看到一个显示投票结果的屏幕，如图 12-3 所示。

**图 12-3.** *显示投票结果*

**局限性**

当前控件的主要局限性在于其存储数据的方法。它们使用 XML 文件来存储问题的答案和投票数，而不使用其他数据源。当然，这可能不是一个严重的缺陷，但某些应用程序的实现可能需要您使用关系数据库。不过，您可以公开一个 XmlDataSet 属性，让用户直接向控件提供一个 DataSet，该 DataSet 可以从任何其他数据源（如 SQL Server）获取。当然，您需要对 PollBase 控件的 SaveXml() 方法进行一些修改，以停止保存到 XML 文件。然后，您可以处理 VoteCast 事件，并用用户的投票来更新您的数据源。

第 12 章 ■ 民意调查

**243**

**扩展**

如“局限性”部分所述，您可以通过公开各种数据绑定属性和方法来扩展控件，以允许用户将控件绑定到任何类型的数据源。您还可以让 Straw Poll 控件公开事件，从而嵌入自定义代码来处理用户的选择。事实上，在某些表单中，当您希望根据用户的选择将用户重定向到不同页面时，也可以使用 Straw Poll 控件。



一种可能的扩展方案是将其接入 Web 服务。这将使多个不同站点上的 Straw Polls 能够同时运行。为此，需要更新 `LoadXml()` 和 `SaveXml()` 方法，使其能够访问该场景下的 Web 服务方法。

第 13 章

■ ■ ■

RSS 阅读器

**如**果你曾创建过门户网站，就会知道整合来自多个来源的频繁变化的内容有多困难。过去，Web 开发者们采用各种技巧和变通方法来实现这一目标，其中大部分需要大量自定义代码（主要是抓取代码），并且一旦源网站发生任何修改，这些代码就容易失效。.NET 和 Web 服务的引入改善了这种情况，但只是部分改善。问题在于，尽管 Web 服务提供了一致的跨平台信息交换模型，但依然无法保证不同的 Web 服务会以相似的方式暴露功能。这意味着，在聚合第三方内容之前，你可能需要掌握数十种相似却又不同的类模型。

解决这类问题的唯一方法是遵循一种通用的内容暴露格式。最有前景的方案之一便是 RSS，这是一种专为内容联合定制的 XML 标记语言。RSS 提供了一种一致的模型，用于在 XML 文档中聚合链接（例如，报纸文章）。这使得门户网站能够整合来自数百个不同站点的最新信息。关于 RSS 格式的基本概述和常见问题文档，你可以参考 Dave Winer 在 http://backend.userland.com/stories/rss 上提供的资料。

本章将展示一个组件，让你能够利用 ASP.NET 发挥 RSS 格式的优势，并链接到互联网上任何 RSS 源的内容提要。最重要的是，你将完全控制这些信息的显示格式和使用方式。

**场景**

RSS 最初由 Netscape 于 1999 年为其 My Netscape 门户开发，旨在让网站能够快速、通用地整合广泛的内容。其理念是，用户可以选择自己喜欢的站点，只要这些站点提供 RSS 提要，用户就能从一个集中的位置阅读内容。虽然理论上 RSS 可用于暴露和描述任何 Web 内容，但它最常用于新闻联合。该格式的强大之处在于其庞大的现有 RSS 用户基础。借助 RSS，你可以找到来自 ZDNet、Wired 和 Slashdot 等高科技出版商，CNN、BBC 和《纽约时报》等传统新闻来源，《巴黎人报》和《阿拉伯新闻》等国际媒体，以及《科学美国人》、《Linux French》甚至《黑客帝国在线》等专业频道的分类新闻！

以下是一些 RSS 格式的潜在用途，很快就能想到：

-   **你可以创建一个新闻浏览引擎，允许用户搜索海量资料目录，并查看来自多个来源的文章**：我们将在本章末尾演示这一点。
-   **你可以将特定的 RSS 提要集成到网站的某个部分**：例如，一个面向开发者的网站可能希望将一小块区域用于展示 Visual Studio Magazine 的提要。你甚至可以允许用户选择自己喜欢的 RSS 提要。
-   **你可以创建一个专门的新闻搜索程序，检查多个提要中文章的描述，寻找关键词，并显示结果**：例如，你可以让它搜索关于 ASP.NET 的编程文章。
-   **你可以检索 RSS 提要信息，并将其与任何其他 .NET 控件一起使用**：例如，你可以随机选择一篇文章作为今日头条，或者将一系列提要链接整合到滚动新闻条中。

所有这些场景都可以通过本章开发的 RSS 阅读器组件轻松实现。

**技术**

RSS 阅读器建立在 RSS 格式之上。该组件将设计为与 RSS 规范第一个被广泛接受的版本 v0.91 兼容。RSS 还有其他版本：0.90、0.92、0.94 和 2.0。基本的 RSS 格式定义了一个单一的 `<channel>` 元素，该元素提供链接图像、标题、描述和站点 URL。这些信息描述了 RSS 提要。在 `<channel>` 元素内部，有多个 `<item>` 元素，每个元素标识一个单一资源，并提供标题、链接和描述。

■**提示** RSS 并非首字母缩略词，尽管它曾先后被称为 Rich Site Summary（丰富站点摘要）、RDF Site Summary（RDF 站点摘要）和 Really Simple Syndication（真正简易联合）。有关 RSS 格式的信息，请参考 http://backend.userland.com/rss091。

内容提供商会定期更新其 RSS 文件。实际上，对于许多提供商来说，RSS 文件根本不是一个真正的文件——相反，它是通过从数据库读取当前信息动态生成的（很像 .aspx 页面）。RSS 文件的目标很简单：描述提供商网站上的一个或多个资源。实际的资源并不包含在 RSS 文件中。相反，可以通过跟随嵌入的链接找到它。

例如，以下是 RSS 文件外观的一个简短摘录。它被缩减为单个项目，对应一条新闻报道。

**<rss version="0.91">**

**<channel>**

**<title>Foo 新闻站点</title>**

**<link>http://www.FooNewsSite.com/</link>**

**<description>这里是 Foo 新闻站点，始终为您提供最新的 Foo 新闻。</description>**

**<pubDate>Sun, 17 October 2004 04:10 PST</pubDate>**

**<item>**

**<title>一条 Foo 新闻标题</title>**

**<link>http://www. FooNewsSite.com/news/foo1.htm</link>**

**<description>这是第一条 Foo 新闻的描述。**

**作者：Catalina Angelinetti。</description>**

**</item>**

**<!-- 其他项目已省略。 -->**

**</channel>**

**</rss>**

RSS 阅读器组件的目标很简单。它需要理解 RSS 格式，以便解析它并将其转换为更有用的形式。在这种情况下，这种更有用的形式将是一个自定义集合对象，可以轻松操作并绑定到控件进行显示。

当然，尽管能够读取 RSS 文档很有用，但这仍然需要最终用户（或程序员）知道在哪里找到有用的 RSS 提要。一些组织已经迅速填补了这一空白，尽管还没有统一的标准。例如，Syndic8 提供了一种 XML-RPC 服务，允许你根据特定条件检索提要列表（参见 http://www.syndic8.com/services.php）。另一方面，NewsIsFree (http://www.newsisfree.com) 使用一种非标准化的、类似 RSS 的格式，在 XML 文档中提供热门提要列表。能够访问这些提要列表非常有用，因为它允许你构建一个通用新闻浏览器。

**设计**

RSS 阅读器是作为一个组件（而非控件）实现的，这赋予了开发者完全的控制权，可以以任何方式使用这些信息。例如，信息可以直接以格式化列表的形式显示在屏幕上，或者用于驱动另一个组件，如新闻滚动条。最重要的是，RSS 阅读器可以在任何类型的应用程序中使用，从 ASP.NET 网页到简单的控制台命令行工具。

RSS 阅读器的实现分为两部分。核心部分是一组自定义数据对象，用于模拟 RSS 文档中发现的各类信息。这些对象有三个目标，如下所示：

-   **通过提供强类型类，使操作 RSS 内容变得容易**：例如，得益于 IntelliSense，查找像 `RssItem.Title` 这样的属性比尝试在 `XmlDocument` 对象中找到对应的元素要容易得多。
-   **通过将关键 RSS 数据暴露为属性，实现轻松的数据绑定**：不同的 RSS



集合对象继承自 `CollectionBase`，这意味着你可以轻松地将它们绑定到任何支持数据绑定的 Web 或 Windows 控件，包括 ASP.NET 的 `DataList` 和 `DataGrid` 控件。

• *使用我们的组件，为开发者隐藏实际格式的底层细节*：理想情况下，RSS 对象应能容纳 RSS 信息，无论使用的是哪个版本的 RSS 规范。

RSS 数据对象包括 `RssItem`（表示频道中的单个链接）、`RssItemCollection`（一个强类型的链接集合）、`RssChannel`（一个包含链接集合及其来源附加信息的文档）以及 `RssImage`（一个附加到频道的图像）。你可以在名为 `RssDataObjects.vb` 的文件中找到它们的源代码。

（你可以在 Apress 网站 http://www.apress.com 的下载部分找到本章的代码示例。）

RSS 读取器组件的第二部分是读取器，它将接收一个 URL，解析 XML 文档，并返回相应的 RSS 对象。这个类名为 `RssReader`，它派生自 `System.ComponentModel` 命名空间中的基类 `Component`。

该类位于名为 `RssReader.vb` 的文件中。

此外，我们还将包含一些类，用于建模 RSS 源列表并从 URL 读取它。这些类被认为是暂定的，因为对于底层格式应该是什么样子，目前还没有太多共识。不过，它们已经可以用于当前的 RSS 源文档。这组类包括 `RssFeedItem` 和 `RssFeedItemCollection` 数据对象，以及 `RssFeedListReader` 读取器。它们都编码在名为 `RssFeedListUtility.vb` 的文件中。

第 13 章 ■ RSS 读取器

**249**

.NET 提供了多个可以读取 XML 文档的类，包括 `XmlTextReader` 和 `XmlDocument`。两者都支持直接从 URL 检索文档。RSS 读取器使用 `XmlDocument` 类，这使得按名称提取特定节点树更加容易。除了使用这些类，你也可以利用 .NET 框架对 XML 序列化的支持来实现 RSS 读取器组件。然而，这种方法在这种情况下并不理想。关键问题在于，不同版本的 RSS 规范对功能等效的信息使用了不同的元素名称，包括链接（根据 RSS 规范的版本，链接可能作为 `<link>`、`<enclosure>` 或 `<guid>` 元素包含在内）。通过实现一个独立的 `RssReader` 类，你能够使用条件代码处理这些差异，并返回一组通用的标准化对象。此外，由 `FeedReader` 类提供的额外间接层允许在需要时透明地实现其他功能，例如验证或自定义类型转换。否则，这些功能将不如使用更高级的序列化框架那么容易实现。

**实现**

RSS 读取器的第一部分是 `RssChannel` 类，它对整个 RSS 文档进行建模。它保留了诸如标题、站点链接、描述和图像等信息，其中图像封装在一个单独的 `RssImage` 对象中。`RssChannel` 还提供了一个 `RssItem` 实例的集合。

以下是 `RssChannel` 的代码。你会注意到，为了简洁起见，属性实现代码已被省略。几乎每个私有成员都有一个对应的公共属性来公开它。

**Public Class RssChannel**

**Private _DocumentVersion As String**

**Private _Title As String**

**Private _Link As String**

**Private _Description As String**

**Private _Image As New RssImage()**

**Private _Items As New RssItemCollection()**

**'(属性过程已省略。)**

**End Class**

**250**

第 13 章 ■ RSS 读取器

`RssImage` 类同样简单明了，如下所示：
**Public Class RssImage**

**Private _PictureUrl As String**

**Private _Title As String**

**Private _Link As String**

**'(属性过程已省略。)**

**End Class**

每个 `RssItem` 代表 RSS 频道中的一个单独资源（通常是一篇新闻文章），如下所示：

**Public Class RssItem**

**Private _Title As String**

**Private _Link As String**

**Private _Description As String**

**'(属性过程已省略。)**

**End Class**

多个 `RssItem` 对象可以分组到 `ArrayList` 或类似的集合中，但我们使用一个名为 `RssItemCollection` 的强类型自定义集合。这确保了错误的对象不能被添加到集合中。`RssItemCollection` 继承自 `CollectionBase`，这使其能够访问受保护的 `List` 成员（项目集合）。`Add()` 和 `Remove()` 方法访问此 `List` 以更改集合的内容。

**Public Class RssItemCollection**

**Inherits System.Collections.CollectionBase**

**Public Sub Add(ByVal item As RssItem)**

**List.Add(item)**

**End Sub**

**Public Sub Remove(ByVal index As Integer)**

**If index > Count - 1 Or index < 0 Then**

**Throw New ArgumentException( _**

**"指定索引处没有项目。")**

第 13 章 ■ RSS 读取器

**251**

**Else**

**List.RemoveAt(index)**

**End If**

**End Sub**

**Default Public Property Item(ByVal index As Integer) As RssItem** **Get**

**Return CType(List.Item(index), RssItem)**

**End Get**

**Set(ByVal Value As RssItem)**

**list.Item(index) = Value**

**End Set**

**End Property**

**End Class**

下一步是定义 `RssReader` 类，它可以处理 RSS 文档并生成相应的数据对象。`RssReader` 类包含一个方法 `GetChannel()`，它接受一个 RSS 源的 URL。首先，将文档加载到 `XmlDocument` 对象中。然后，使用 `GetElementsByTagName()` 方法提取特定节点。如果已知文件只有一个给定节点的实例（如 `<channel>` 元素），则选择第一个结果。

**Imports System.Xml**

**Public Class RssReader**

**Public Function GetChannel(ByVal channelUrl As String) _**

**As RssChannel**

**'从指定 URL 加载 XML 文档。**

**Dim Document As New XmlDocument()**

**Dim Node As XmlNode, Nodes As XmlNodeList**

**Document.Load(channelUrl)**

**'创建并配置频道。**

**Dim Channel As New RssChannel()**

**'指向 <rss> 元素以获取版本。**

**Node = Document.GetElementsByTagName("rss")(0)** **Channel.DocumentVersion = Node.Attributes("version").Value**

**'指向 <channel> 元素。**

**Node = Document.GetElementsByTagName("channel")(0)** **Channel.Title = Node.Item("title").InnerText**

**252**

第 13 章 ■ RSS 读取器

**Channel.Link = Node.Item("link").InnerText**

**Channel.Description = Node.Item("description").InnerText**

**'设置图像。**

**Node = Document.GetElementsByTagName("image")(0)** **If Not (Node Is Nothing) Then**

**Channel.Image.Title = Node.Item("title").InnerText** **Channel.Image.PictureUrl = Node.Item("url").InnerText** **Channel.Image.Link = Node.Item("link").InnerText** **End If**

**'获取所有 <item> 节点。**

**Nodes = Document.GetElementsByTagName("item")** **For Each Node In Nodes**

**Dim Item As New RssItem()**

**Item.Title = Node.Item("title").InnerText**

**Item.Link = Node.Item("link").InnerText**

**If Not (Node.Item("description") Is Nothing) Then** **Item.Description = Node.Item("description").InnerText** **End If**

**Channel.Items.Add(Item)**

**Next**

**Return Channel**

**End Function**

**End Class**

以下是预期的 RSS 文档结构的基本大纲：

**<rss version="">**

**<channel>**

**<title />**

**<link />**

**<description />**

**<image>**

**<title />**

**<url />**

**<link />**

**</image>**

**<item>**

**<title />**

第 13 章 ■ RSS 读取器

**253**

**<link />**

**<description />**

**</item>**

**<!-- 其他项目已省略。 -->**

**</channel>**

**</rss>**

`<item>` 元素可以重复任意次数。



最后，用于读取 RSS 订阅源列表的类采用了类似的方法。订阅源列表由单个频道描述组成，这些描述与 RSS 文件中的 `<channel>` 元素类似，但包含的信息较少（例如，没有图片）。在 RSS

Reader 组件中，`RssFeedItem` 类表示以下内容：**Public Class RssFeedItem**

**Private _Title As String**

**Private _Link As String**

**Private _Description As String**

**'（属性过程已省略。）**

**End Class**

■**提示** `RssFeedItem` 类与 `RssItem` 类相似。然而，它们之间没有关联，因此我们不会使用继承或任何其他类型的对象关系。`RssFeedItem` 实例表示指向一个 RSS 文档的链接。`RssItem` 实例表示指向 RSS 文档中另一个资源（通常是一个网页）的链接。

还有一个专用的 `RssFeedItemCollection` 类，如下所示：**Public Class RssFeedItemCollection**

**Inherits System.Collections.CollectionBase**

**Public Sub Add(ByVal item As RssFeedItem)**

**List.Add(item)**

**End Sub**

**254**

第 13 章 ■ RSS READER

**Public Sub Remove(ByVal index As Integer)**

**If index > Count - 1 Or index < 0 Then**

**Throw New ArgumentException( _**

**"指定索引处没有项目。")**

**Else**

**List.RemoveAt(index)**

**End If**

**End Sub**

**Default Public Property Item(ByVal index As Integer) _**

**As RssFeedItem**

**Get**

**Return CType(List.Item(index), RssFeedItem)**

**End Get**

**Set(ByVal Value As RssFeedItem)**

**list.Item(index) = Value**

**End Set**

**End Property**

**End Class**

最后，一个 `RssFeedListReader` 类公开了一个 `GetFeedList()` 方法，该方法为指定的 URL 返回一个 `RssFeedItemCollection`。

**Public Class RssFeedListReader**

**Inherits System.ComponentModel.Component**

**Public Function GetFeedList(ByVal feedUri As String) As** **RssFeedItemCollection**

**'从指定的 URL 加载 XML 文档。**

**Dim Document As New XmlDocument**

**Dim Node As XmlNode, Nodes As XmlNodeList**

**Document.Load(feedUri)**

**'创建并配置订阅源列表。**

**Dim Feeds As New RssFeedItemCollection**

**'获取所有 'channel' 节点。**

**Nodes = Document.GetElementsByTagName("channel")** **Dim x As Integer**

**For Each Node In Nodes**

第 13 章 ■ RSS READER

**255**

**Dim Feed As New RssFeedItem**

**Feed.Title = Node.Item("title").InnerText**

**Feed.Link = Node.Item("link").InnerText**

**Feed.Description = Node.Item("description").InnerText** **Feeds.Add(Feed)**

**Next**

**Return Feeds**

**End Function**

**End Class**

**演示**

现在 RSS Reader 组件已经完成，是时候看看它的实际运行效果了。为了演示使用 RSS Reader 是多么简单，让我们尝试一个显示订阅源列表的页面。这个列表将使用绑定的 DataList 来呈现，显示订阅源的标题和描述，以及一个链接到每个订阅源的按钮。

浏览到 `NewsBrowser.aspx` 文件，查看 DataList 是如何设置的。

**<asp:DataList id="listFeeds" runat="server" BorderColor="#CC9966" BorderStyle="None"**

**BackColor="White" CellPadding="6" GridLines="Both" BorderWidth="1px" Font-Names="Verdana" Font-Size="X-Small" Width="460px">**

**<ItemStyle ForeColor="#330099" BackColor="White"></ItemStyle>**

**<ItemTemplate>**

**<asp:Button CommandName="<%# CType(Container.DataItem, RssFeedItem).Link%>"**

**Text="选择" runat="server" ID="Button1"/>**

**<b><%# CType(Container.DataItem, RssFeedItem).Title %><br></b>**

**<font size="1"><%# CType(Container.DataItem, RssFeedItem).Description %></font>**

**<br>**

**</ItemTemplate>**

**</asp:DataList>**

请注意，在正确转换 `RssFeedItem` 实例后，我们如何访问其 `Link`、`Title` 和 `Description` 属性，以将其值作为 `ItemTemplate` 的一部分输出。

代码隐藏文件包含处理订阅源数据源并将其绑定到 DataList 的代码；它还负责在点击按钮时重定向到 `ViewFeed.aspx` 页面，以显示给定订阅源的帖子。

**Private Sub Page_Load(ByVal sender As System.Object, ByVal e As System.EventArgs) _**

**Handles MyBase.Load**



**If Not Me.IsPostBack Then**

![图片 39](img/index-264_1.png)

**256**

第 13 章 ■ RSS 阅读器

**Dim FeedReader As New RssFeedListReader()**

**Dim Feeds As RssFeedItemCollection**

**Feeds = FeedReader.GetFeedList("http://weblogs.asp.net/MainFeed.aspx")** **listFeeds.DataSource = Feeds**

**listFeeds.DataBind()**

**End If**

**End Sub**

**Private Sub listFeeds_ItemCommand(ByVal source As Object, ByVal e As _**

**DataListCommandEventArgs) Handles listFeeds.ItemCommand** **Response.Redirect("ViewFeed.aspx?url=" & Server.UrlEncode(e.CommandName))** **End Sub**

这个简单测试的输出结果如图 13-1 所示。未应用任何特殊格式。

**图 13-1.** *浏览 RSS 源*

一旦点击“选择”按钮，页面将重定向到 ViewFeed.aspx，您将看到源中每个包含项目的详细视图，如图 13-2 所示。

从上图可以看出，我们再次使用了 DataList，这次是为了呈现每个源项目。

![图片 40](img/index-265_1.png)

第 13 章 ■ RSS 阅读器

**257**

**图 13-2.** *查看 RSS 源*

**<asp:datalist id="DataList1" runat="server" Font-Size="X-Small" Font-Names="Verdana"**

**BorderWidth="1px" GridLines="Both" CellPadding="4" BackColor="White"**

**BorderStyle="None" BorderColor="#CC9966"**

**Width="500px" Height="269px">**

**<ItemStyle ForeColor="#330099" BackColor="White"></ItemStyle>**

**<ItemTemplate>**

**<b><%# CType(Container.DataItem, RssItem).Title %></b><br><font size="1">**

**<%# CType(Container.DataItem, RssItem).Description %></font><br>**

**<a href="<%# CType(Container.DataItem, RssItem).Link %>">查看</a><br>**

**</ItemTemplate>**

**</asp:datalist>**

**258**

第 13 章 ■ RSS 阅读器

而代码隐藏文件（ViewFeed.aspx.vb）中的代码负责将源项目绑定到 DataList 实例。

**Private Sub Page_Load(ByVal sender As System.Object, ByVal e As System.EventArgs) _**

**Handles MyBase.Load**

**If Not Me.IsPostBack Then**

**Try**

**Dim Rss As New RssReader**

**Dim Channel As RssChannel**

**Channel = Rss.GetChannel(Request.QueryString("url"))** **DataList1.DataSource = Channel.Items**

**DataList1.DataBind()**

**Catch Err As Exception**

**lblError.Text = "无效的源格式。<br><br>"**

**lblError.Text &= Err.Message**

**End Try**

**End If**

**End Sub**

**局限性**

目前，RSS 阅读器组件作为一种简单、灵活的方式，能够将 RSS 源中的信息整合到您的应用程序中。然而，它缺少一些便利功能，例如：

• *它不提供任何验证 RSS 文档的方法，并且在读取文档时如果发生错误，也不会提供可用于追踪不兼容来源的具体错误信息*：System.Xml 命名空间包含一些基本的验证功能，您可以在此基础上进行构建。

• *它并非设计用于支持高于 0.91 版本的 RSS（0.91 是 RSS 格式第一个被广泛接受的版本）*：它也能与大多数其他版本配合使用，但可以包含更多支持。例如，还有一些可选的 RSS 元素有时会被使用，但 RssReader 组件并不支持它们。

• *RSS 组件仅设计用于读取 RSS 文档*：不支持创建您自己的 RSS 文档，尽管可以添加此功能。

第 13 章 ■ RSS 阅读器

**259**

**扩展**

您可以朝许多方向扩展 RSS 阅读器。您可能希望开发一个自定义的 ASP.NET 或 Windows 控件，与 RSS 阅读器组件配合使用，以可定制的方式显示信息。这可能会在单独的程序集中实现，从而使 RSS 阅读器组件保持独立，并且与 Windows Forms 或 ASP.NET 开发平台没有任何关联。此外，您可能希望增加对其他版本 RSS 标准及可选元素的更多支持。

支持更新版本的 RSS 规范（如 v2.0）将是一个很好的扩展，因为越来越多的内容提供商已经开始转向该版本。



最有趣的改进之一是将 RSS 阅读器升级为支持 RSS 创作。这将是一项相当直接的任务——你只需实现一个包含 `WriteDocument()` 方法的 `RssWriter` 类。程序员可以构建一个 `RssChannel` 对象，并通过 `WriteDocument()` 方法将其转换为 XML 文件。该方法可以直接将文件保存到磁盘，或者更有用的是，返回一个流或 `XmlDocument` 实例，供你随意操作。

第 14 章

■ ■ ■

搜索引擎

**大**多数大型网站都提供某种搜索功能。通常，这种搜索功能是针对特定类型的内容定制的，例如白皮书或新闻文章库，但它也可以用于搜索网站上托管的所有普通网页。实现这种搜索技术的方法有很多种，从自定义的服务器端产品（如 Microsoft Index Server，包含在 Windows 服务器版本中）到手工打造的特定应用解决方案。本章将介绍一种介于这两个极端之间的解决方案，即一个支持多种格式的自定义索引组件。

无论采用哪种搜索方法，你都必须做出权衡。你面临的一些问题包括：

*• 索引多少内容？* 全文搜索可能更准确，但会更耗时，并且需要更多的服务器资源来存储。它还可能因为索引词数量过多而淹没相关关键词。

*• 如何根据内容类型定制搜索？* 通常，信息会以专有格式存储，例如具有定义模式的 XML 文档。如果你的索引工具能够理解这种格式，它就可以索引最相关的信息。然而，这要求索引代码仅限于特定类型的文档，否则会变得异常复杂。

*• 如何存储索引信息？* 索引信息，尤其是数据量较大时，通常最好存储在关系数据库中。但对于小型解决方案，例如我们这里将要介绍的，你可能会发现其他选项，如基于文件的索引，也同样有效。

*• 如何解析搜索查询？* 创建索引后，你需要一个执行搜索查询的系统。如果你的信息存储在数据库中，你可能希望使用 SQL 命令。否则，你需要自行处理整个过程：剔除无关紧要的词、识别必需词和可选词，并对结果进行排序。

**261**

**262**

第 14 章 ■ 搜索引擎

此外，你还必须决定生成索引的频率以及生成方式。这可以通过使用专用的长期运行组件、通过调用 Web 服务方法触发重建，或使用其他机制来实现。

从技术上讲，可以在搜索即将进行之前索引页面，以确保信息是最新的，但这种方法会给 Web 服务器带来巨大的性能负担，因此几乎从未被使用过。

本章将介绍一个 ASP.NET 组件库，它允许你使用 HTML `<meta>` 标签来填充索引，从而为你的网页添加简单的搜索功能。

该实现将分为两部分，如下所示：

*•* **索引器**，它检查 URL 并创建关键词列表。我们特别注重使解决方案尽可能通用和可扩展，以便你可以针对特定类型的文档进行定制。索引组件所做的唯一假设是文档将通过 HTTP 下载。它可以是一个网页、XML 文档，甚至是一个专有的二进制文件。一旦创建，索引就是可序列化的，并且可以轻松地存储在磁盘上的文件中，或者作为二进制或 XML 数据存储在外部数据库中。

*•* **搜索器**，它针对索引信息执行搜索，并检索排序后的结果列表。它支持以下功能：

*•* 基于匹配词项的比例对结果进行排名。例如，如果在搜索中匹配了五个词项中的三个，则排名百分比将为 60%。

*•* 支持短语。根据模式的不同，可以使用引号将词项分组为短语。这些词项将在搜索中被视为一个原子单元，而不会丢失嵌入的空格字符。

*•* 支持基本的*匹配任意*搜索模式，以及更严格的*匹配全部*模式。

*•* 支持高级查询，其中特定词项被指定为必需、可选或排除。

*•* 自动从短语中剔除已识别的特殊字符和噪音词（例如“a”和“and”）。

*•* 将词项规范化为标准格式。

当然，语言解析是一个复杂而微妙的问题。搜索组件*不*支持查询语法的许多可能扩展。我们将在本章末尾探讨这些限制，并考虑一些解决它们的方法。

第 14 章 ■ 搜索引擎

**263**

**场景**

认识到搜索组件的用途并不难。它可以用于索引单个网站上的页面，或各种网站上的特定相关资源。你可以选择索引网站上的每个 `.html`、`.aspx` 和 `.asp` 页面，也可以将其限制为具有特定资源的集合。

这种搜索引擎的价值取决于它融入现有解决方案的难易程度以及生成结果的质量。本章中的搜索组件依赖于相对较少的页面特定关键词，而不是索引文档中的所有单词。这意味着它在索引页面数量较多的情况下效果最佳；否则，很有可能许多查询执行后不会返回任何结果。当使用索引整个页面的搜索技术时，这种风险较小，因为索引的关键词数量会多得多。

将搜索组件的功能整合到你自己的网站中有短路径和长路径两种方式。短路径涉及在你现有的所有 HTML 页面中添加 `<meta>` 标签。然后搜索组件就可以处理这些页面，因为索引器（实际创建索引的组件）会识别 `<meta>` 标签信息。

长路径涉及创建一个专门的索引器，该索引器将与搜索组件协同工作，为专有类型的内容（例如公司特定 XML 格式的产品记录）生成关键词。理论上，索引器可以处理的内容类型没有限制，但除非你确切知道它们的结构，否则你将无法处理复杂的第三方格式（如 Microsoft Word 文档）。

通常，搜索组件将与搜索索引器结合使用，以提供对单个网站上页面的访问。搜索命中结果使用支持数据绑定的 `SearchHit` 和 `SearchHitCollection` 对象返回。因此，你可以快速获取检索到的匹配项，并将它们绑定到像 `DataGrid` 或 `DataList` 这样的控件，以创建一个基本的搜索页面。

像这样的搜索组件需要在简单性和可定制性之间取得微妙的平衡。常用的搜索选项，如短语匹配，是通过公共属性实现的。通过修改这些属性，使用该组件的应用程序可以改变搜索的行为。然而，较低级别的功能，如解析引擎执行的步骤，则无法轻易定制，可能需要重写组件。

**技术**

这个控件有两个主要方面：索引和查询解析，因此我们将分别介绍每个部分。

**264**

第 14 章 ■ 搜索引擎

**索引**



互联网上的大型搜索引擎，如 Yahoo!、AltaVista、Excite 和 Google，各自使用多种技术来索引页面。一些搜索引擎利用位于网页 `<head>` 部分的 `<meta>` 标签来获取页面内容的相关信息。例如，AltaVista 就会索引这些信息。更复杂的现代搜索系统并不信任页面在其 `<meta>` 头部中提供的信息，而是依赖其他因素来评估一个网站对特定搜索的有用性。不过，对于我们基本的索引目的而言，`<meta>` 标签已经足够。

用于内容描述的 `<meta>` 标签只需要几行 HTML 代码，并且很容易添加到任何现有的网页中。这些 `<meta>` 标签还具有众所周知的、可识别的格式。例如，以下是描述 MSDN 网站的 `<meta>` 标签：

<META NAME="Description" CONTENT="MSDN Home"/>

<META NAME="Keywords" CONTENT="MSDN, microsoft, developer, network, developer resources, microsoft developer resources"/>

`<meta>` 标签位于 HTML 文档的 `<head>` 部分，并且永远不会在浏览器中显示。它们易于使用，并且被大多数网站所采用，这使得它们成为在搜索组件中存储索引信息的良好选择。

除了 `<meta>` 标签之外，该组件还依赖于 .NET 平台技术，例如 `WebRequest` 和 `WebResponse` 类（用于下载信息）、正则表达式（用于在网页中定位 `<meta>` 标签）以及序列化（用于存储索引信息）。

这意味着搜索组件不会与特定的数据存储（如 SQL Server）紧密耦合。如何存储索引数据完全取决于你。由于索引是可序列化的，你可以使用文件（如我们的示例所示），或者直接将其存储在数据库字段中。

**查询解析**

搜索引擎通常包含相当高级的解析逻辑来分析查询。不幸的是，.NET Framework 中没有可以自动完成此类处理的工具。

你需要手动编写此逻辑。本章使用的搜索组件通过利用 `String` 对象的内置枚举功能和专门的 `StringCollection`（它提供了一个 `Contains()` 方法，允许你快速搜索集合中是否存在特定字符串）来简化一些步骤。

搜索组件将其工作分解为四个独立的任务，这些任务由不同的过程执行。步骤如下：

**1.** 首先，剔除应忽略的特殊字符。此任务首先执行，因为查询仍然包含在单个字符串中。

**2.** 接下来，将查询分解为单词元素。根据搜索模式的类型，这可能会返回一个包含可选词、必需词和排除词的集合。

第 14 章 ■ 搜索引擎

**265**

**3.** 规范化查询词。由于搜索组件使用文本匹配，你必须为所有单词商定一个标准形式。这包括去除多余空格、将字符串转换为小写以及移除任何不重要的干扰词。同时，你可以使用智能同义词替换来获取首选术语，或者去除单词后缀以规范化动词形式，例如将“programming”规范化为词根“program”。

**4.** 使用查询词执行搜索。每个页面将根据其匹配的词条数量进行排名。

**设计**

如前所述，搜索组件分为两部分：搜索索引器（本章介绍）和搜索解析器。这种分离提供了创建和存储索引的灵活性，而不会影响在搜索中如何解析索引信息。这种划分也使得进行实时搜索变得不切实际，因为索引生成需要时间。相反，与大多数搜索系统一样，必须使用预先存储在文件或数据库中的现有索引来执行搜索。这种限制是可以接受的，因为实时搜索通常非常缓慢，并且会浪费宝贵的服务器处理时间，尤其是对于高流量的网站而言。

设计的其余部分遵循以下准则：

*• 索引过程是可定制的*：这意味着你可以插入自己的索引器，用于检查特定类型的文档并指定适当的关键词。或者，你也可以使用默认的索引器，它适用于 `<meta>` 标签关键词。

*• 索引对象是可序列化的*：这意味着你可以使用本地文件、数据库字段或其他类型的数据源轻松存储索引信息。在本章中，我们将简单地将索引信息存储在 Web 服务器上的一个平面文件中。

*• 可以通过多种辅助方法调用索引器*：这意味着你可以灵活地索引单个页面、页面列表或特定目录中的整个页面组。

搜索组件以简洁性为优化目标。这意味着前面确定的查询处理步骤是在不同的遍历中执行的。这可能会增加处理查询所需的时间，但它确保了代码更易于修改、增强和调试。在可能的情况下，一些任务会被合并到一次遍历中。

例如，在将单词转换为通用表示形式的同时识别干扰词，因为这都是查询规范化的一部分。

**266**

第 14 章 ■ 搜索引擎

搜索组件公开了一些细节，使得可以指定以下信息：

*•* 要使用的已索引页面集合

*•* 限制性（匹配所有）或宽松性（匹配任一）搜索模式

*•* 短语匹配

*•* 将被忽略的字符

*•* 将被转换为空格的字符

*•* 将被移除的干扰词

*•* 是否将单字符词视为干扰词

为了确定搜索组件的适当默认值，你必须考虑索引的类型。默认情况下，索引是使用 `<meta>` 标签生成的，这些标签只包含一小部分单词。因此，将查询组件默认设置为*匹配任一*是合理的；否则，更详细的查询很可能找不到结果，因为索引的关键词数量相当少。我们可以通过提高匹配更多搜索关键词的页面的评分来增加此类搜索的价值。

**实现**

我们从索引器项目开始。

**索引器**

图 14-1 展示了我们组件索引部分中所有类的鸟瞰图。

灰色阴影的类代表存储索引信息的数据对象，而其他类则协同工作以实现索引功能。`SearchIndexer` 和 `IndexFileUtility` 类都派生自 `System.ComponentModel.Component`。

所有这些类都归入 `Apress.Toolkit.SearchEngine` 命名空间。

因此，我们的第一个任务是创建一个类库来容纳所有这些类型。

第 14 章 ■ 搜索引擎

**267**

*图 14-1\. 索引类*

第一步是定义用于存储索引信息的自定义类。在这种情况下，需要两个自定义类：`IndexEntry`（存储单个页面的索引信息）和相应的 `IndexEntryCollection`（一个强类型集合，用于存储 `IndexEntry` 实例）。



`IndexEntry` 对象存储了四部分信息：页面的 URL、页面的标题、页面的描述以及一个以逗号分隔的关键词列表。这些信息通过属性（而非公共成员变量）来实现，这确保了该类可用于数据绑定，并遵循了良好的设计实践。最后，为类添加了 `<Serializable>` 属性，以确保框架能够序列化数据。让我们看看这个类的一个片段，因为它的实现相当简单。

**Imports System**

**Namespace Apress.Toolkit.SearchEngine**

**<Serializable()> _**

**Public Class IndexEntry**

**Private _url As String**

**Private _title As String**

**Private _description As String**

**Private _keywords As String**

**Public Property Url() As String**

**Get**

**Return Me._url**

**End Get**

**268**

第 14 章 ■ 搜索引擎

**Set(ByVal value As String)**

**Me._url = value**

**End Set**

**End Property**

**Public Property Title() As String**

**Get**

**Return _title**

**End Get**

**Set(ByVal value As String)**

**Me._title = value**

**End Set**

**End Property**

`IndexEntryCollection` 也包含了 `<Serializable>` 属性，确保你能够序列化一组已索引的页面。与任何集合一样，你可以添加和删除特定成员，也可以遍历整个内容。创建自定义集合最简单的方法是从 `System.Collections` 命名空间中的 `CollectionBase` 类派生，并实现强类型方法，如下代码所示：

**Imports System**

**Namespace Apress.Toolkit.SearchEngine**

**<Serializable()> _**

**Public Class IndexEntryCollection**

**Inherits System.Collections.CollectionBase**

**Public Sub Add(ByVal item As IndexEntry)**

**List.Add(item)**

**End Sub**

**Public Sub Remove(ByVal index As Integer)**

**If index > Count - 1 Or index < 0 Then**

**Throw New ArgumentException( _**

**"指定索引处没有项目。")**

**Else**

**List.RemoveAt(index)**

**End If**

**End Sub**

第 14 章 ■ 搜索引擎

**269**

**Default Public Property Item(ByVal index As Integer) As IndexEntry** **Get**

**Return DirectCast(List.Item(index), IndexEntry)**

**End Get**

**Set(ByVal value As IndexEntry)**

**List.Item(index) = value**

**End Set**

**End Property**

**End Class**

**End Namespace**

下一个组件是索引器，它检查页面并创建相应的 `IndexEntry` 对象。如前所述，有多种方法可以从文档中推导出关键词列表。一个真正灵活的搜索引擎应该能够支持几种不同的索引方法，并且能够对不同类型的內容使用不同的索引器。但是，你必须能够使用 `IndexEntry` 类中的属性来描述资源。

为了便于实现这种设计，我们将创建一个定义索引器类的接口。为了作为 `IIndexer` 运行，一个类必须提供一个方法，该方法读取信息流并返回包含关键词信息的 `IndexEntry` 对象。

**Imports System.IO**

**Namespace Apress.Toolkit.SearchEngine**

**Public Interface IIndexer**

**Function IndexPage(ByVal pageContent As Stream, _**

**ByVal url As String) As IndexEntry**

**End Interface**

**End Namespace**

现在，你可以创建 `IIndexer` 类来索引你想要的任何文档。在我们的示例中，我们将简单地构建一个与 `<meta>` 标签配合使用的 `IIndexer`。这个索引器需要读取一个流，并找到前面展示的 `<meta>` 标签元素，以确定描述和关键词。此外，如果定义了标题，它还会检索标题。

有多种方法可以从提供的流中提取这些信息。一种方法是逐个字符地读取流，搜索标签的开始位置。另一种方法是将整个文档检索为一个字符串变量，并使用正则表达式搜索该字符串，这允许更直接的编码。缺点是内存使用量会增加，特别是当页面很大时。然而，索引过程一次只处理一个页面，并且不会并行执行以服务多个 Web 请求，因此本示例中的 `HtmlMetaTagIndexer` 采用了这种方法。

**270**

第 14 章 ■ 搜索引擎

以下是 `HtmlMetatagIndexer` 的声明代码：

**Imports System.IO**

**Imports System.Text.RegularExpressions**

**Namespace Apress.Toolkit.SearchEngine**

**Public Class HtmlMetaTagIndexer**

**Implements IIndexer**

下一步是构建用于查找 `<meta>` 标签关键词的正则表达式。你可能会想到使用以下简单的表达式：

<meta name="keywords" content=".*"

这个正则表达式匹配任何以 `<meta name="keywords" content=` 开头，后跟可变长度字符串，然后是一个结束引号的字符串。序列 `.*` 表示“任意数量的非换行字符”（从技术上讲，句点代表“任意非换行字符”，星号表示“任意数量的前一个字符”）。然而，这个表达式效率极低，因为它通过从文档末尾向后计数来执行匹配。它也无法处理标签属性之间的多个空白字符。

更好的方法是将正则表达式分成两个字符串，它们可以作为私有常量添加到 `HtmlMetaTagIndexer` 中。第一个字符串匹配带有 `name` 属性的标签的起始部分。

**Private Const NameRegexPattern As String = _**

**"<meta\s+name\s*=\s*(""|')"**

第二个字符串匹配 `content` 属性，并将所需信息检索到一个名为 `<match>` 的组中。

**Private Const ContentRegexPattern As String = _**

**"\1\s+content\s*=\s*(""|')\s*(?<match>.*?)\s*\2\s*/?>"**

最后，需要第三个模式来创建将匹配 `<title>` 元素的正则表达式。

**Private Shared TitlePattern As String = _**

**"<title>(?<match>.*?)</title>"**

现在，你可以添加使用这些模式的正则表达式对象作为私有共享成员，如下所示：

第 14 章 ■ 搜索引擎

**271**

**Private Shared MetaKeywords As New Regex(NameRegexPattern _**

**& "keywords" & ContentRegexPattern, _**

**RegexOptions.IgnoreCase Or RegexOptions.Singleline)**

**Private Shared MetaDescription As New Regex(NameRegexPattern _**

**& "description" & ContentRegexPattern, _**

**RegexOptions.IgnoreCase Or RegexOptions.Singleline)**

**Private Shared TitleRegex As New Regex(TitlePattern, _**

**RegexOptions.IgnoreCase Or RegexOptions.Singleline)**

`IndexPage` 函数将使用这些对象来检索信息，以配置一个新的 `IndexEntry` 对象。首先，它从页面中检索 HTML 作为字符串。

**Public Function IndexPage(ByVal pageContent As Stream, ByVal url As String) As _**

**IndexEntry Implements IIndexer.IndexPage**

**Dim Reader As New StreamReader(pageContent)**

**Dim Html As String = Reader.ReadToEnd()**

**Reader.Close()**

接下来，它检索页面的关键词。请注意，如果找不到关键词，则返回空引用，表明该页面无法被编目。

**Dim KeywordMatch As Match = MetaKeywords.Match(Html)**

**Dim Keywords As String**

**If KeywordMatch.Success Then**

**Keywords = KeywordMatch.Groups("match").Value** **End If**

**If Keywords = String.Empty Then**

**'此页面不应被索引。**

**Return Nothing**

**End If**



现在，代码使用相同的方法来检索描述，如下所示：**Dim DescriptionMatch As Match = MetaDescription.Match(Html)** **Dim Description As String**

**If DescriptionMatch.Success Then**

**Description = DescriptionMatch.Groups("match").Value** **End If**

**272**

第 14 章 ■ 搜索引擎

最后，它检索标题并返回一个新的 `IndexEntry` 对象，该对象封装了所有页面信息。

**Dim TitleMatch As Match = TitleRegex.Match(Html)**

**Dim Title As String**

**If TitleMatch.Success Then**

**Title = TitleMatch.Groups("match").Value**

**End If**

**Dim Entry As IndexEntry = New IndexEntry(url)**

**Entry.Title = Title**

**Entry.Description = Description**

**Entry.Keywords = Keywords**

**Return Entry**

**End Function**

**End Class**

**End Namespace**

至此，搜索索引器的功能已全部就绪。不过，创建一个工具类来根据客户端请求启动索引过程也很有帮助。该类应接受用户提供的 `IIndexer`，并通过重复调用 `IIndexer.IndexPage()` 方法来编录单个 URL 或一组 URL。

它包含一个公共的 `IndexUrl()` 方法，该方法使用提供的 URL 调用私有的 `IndexPage()` 方法。（这种划分的原因将在下一个示例中变得清晰。它允许你创建各种索引方法，而无需重复相同的代码。）**Imports System**

**Imports System.Net**

**Imports System.IO**

**Namespace Apress.Toolkit.SearchEngine**

**Public Class SearchIndexer**

**Inherits System.ComponentModel.Component**

**Private _indexer As IIndexer**

**Public ReadOnly Property Indexer() As IIndexer**

**Get**

**Return _indexer**

**End Get**

**End Property**

第 14 章 ■ 搜索引擎

**273**

**Public Sub New()**

**Me.New(New HtmlMetaTagIndexer())**

**End Sub**

**Public Sub New(ByVal indexer As IIndexer)**

**If indexer Is Nothing Then**

**Throw New ArgumentNullException("indexer", _**

**"Must pass in an IIndexer object.")**

**Else**

**Me._indexer = indexer**

**End If**

**End Sub**

**Public Function IndexUrl(ByVal url As String) As IndexEntry** **Return IndexPage(url)**

**End Function**

**Private Function IndexPage(ByVal url As String) _**

**As IndexEntry**

**If url Is Nothing Then**

**Throw New ArgumentNullException("url", _**

**"Url can’t be null")**

**ElseIf url = String.Empty Then**

**Throw New ArgumentException("url", _**

**"Url can’t be an empty string")**

**End If**

**Dim Request As HttpWebRequest = WebRequest.Create(url)** **Dim Response As WebResponse = Request.GetResponse()**

**Return _indexer.IndexPage(Response.GetResponseStream(), url)** **End Function**

在索引页面时，`SearchIndexer` 使用由 `Indexer` 属性指定的 `IIndexer`，该属性可以在运行时通过构造函数参数传入。

■**注意** `SearchIndexer` 工具类不会处理因无效 URL 或网络问题而抛出的异常。这些错误将直接传播给客户端，客户端有能力进行相应的纠正。如果需要，你可以捕获异常并附带额外信息重新抛出。

**274**

第 14 章 ■ 搜索引擎

这是 `SearchIndexer` 的基本形式，但可以通过添加新的索引方法轻松改进。例如，考虑以下方法，它允许你通过提交一个 URL 字符串数组来为整个页面集合创建索引：**Public Function IndexUrls(ByVal urls() As String) _**

**As IndexEntryCollection**

**Dim Index As New IndexEntryCollection()**

**Dim Url As String**

**For Each Url In urls**

**Dim Page As IndexEntry = IndexPage(Url)**

**If Not (Page Is Nothing) Then Index.Add(Page)**

**Next**

**Return Index**

**End Function**

或者考虑 `IndexSite()` 方法，它提供了一种简单的方法来自动为单个虚拟目录创建索引。你提供基础 URL 和物理目录，该方法会自动索引它找到的所有 `.aspx`、`.asp`、`.htm` 和 `.html` 文件。请注意，每个页面仍然通过 HTTP 使用 URL 打开（而不是直接从硬盘驱动器打开）。虽然这较慢，但它确保了 URL 的正确性和页面的可访问性。

**Public Function IndexSite(ByVal baseUrl As String, _**

**ByVal physicalPath As String) As IndexEntryCollection**

**If Not baseUrl.EndsWith("/") Then baseUrl &= "/"**

**Dim Index As New IndexEntryCollection()**

**Dim SiteDirectory As New DirectoryInfo(physicalPath)**

**Dim File As FileInfo**

**For Each File In SiteDirectory.GetFiles()**

**If File.Extension.ToLower = ".aspx" Or _**

**File.Extension.ToLower = ".asp" Or _**

**File.Extension.ToLower = ".htm" Or _**

**File.Extension.ToLower = ".html" Then**

**Dim Page As IndexEntry**

**Page = IndexPage(baseUrl & File.Name)**

**If Not (Page Is Nothing) Then**

**Index.Add(Page)**

**End If**

**End If**

**Next**

**Return Index**

**End Function**

第 14 章 ■ 搜索引擎

**275**

另一个有用的变体是 `UpdateIndex()` 方法，它查看当前索引并重新创建它。当序列化索引时，这是一个有用的方法——它允许你通过使用旧的序列化副本来构建现有索引的更新副本，而无需记住并重新提交所有链接。

**Public Function UpdateIndex(ByVal currentIndex _**

**As IndexEntryCollection) As IndexEntryCollection**

**Dim NewIndex As New IndexEntryCollection()**

**Dim Page As IndexEntry**

**For Each Page In currentIndex**

**Dim NewPage As IndexEntry = IndexPage(Page.Url)**

**If Not (NewPage Is Nothing) Then NewIndex.Add(NewPage)** **Next**

**Return NewIndex**

**End Function**

**End Class**

**End Namespace**

到目前为止，我们已经处理了索引创建。使用 `SearchIndexer` 和 `HtmlMetaTagIndexer`，你可以轻松地索引一个或多个网页。但是，如何保存索引信息以供以后使用呢？由于 `IndexEntry` 和 `IndexEntryCollection` 类是可序列化的，它们可以很容易地转换为字节流并存储在文件或数据库记录中。

通常，开发人员会根据需要利用此功能来保存索引。

然而，为了完成这个演示，你可以创建一个简单的工具类，其中包含 `Save()` 和 `Load()` 方法，允许将索引信息存储在文件中并在以后检索。

这些方法使用 `BinaryFormatter` 来序列化数据。为了获得更大的灵活性，你可以像处理任何其他可序列化类型一样，编写自己的序列化代码。

`IndexFileUtility` 的完整代码如下所示：**Imports System.IO**

**Imports System.Runtime.Serialization.Formatters.Binary** **Namespace Apress.Toolkit.SearchEngine**

**Public Class IndexFileUtility**

**Inherits System.ComponentModel.Component**

**Public Sub Save(ByVal index As IndexEntryCollection, _**

**ByVal filePath As String, ByVal overwrite As Boolean)**

**Dim Mode As FileMode**

**If overwrite Then**

**276**

第 14 章 ■ 搜索引擎

**Mode = FileMode.Create**

**Else**

**Mode = FileMode.CreateNew**

**End If**

**Dim fs As New FileStream(filePath, Mode)**

**Dim bf As New BinaryFormatter()**

**bf.Serialize(fs, index)**

**fs.Close()**

**End Sub**

**Public Function Load(ByVal filePath As String) _**

**As IndexEntryCollection**

**Dim fs As New FileStream(filePath, FileMode.Open)**

**Dim bf As New BinaryFormatter()**

**Dim Index As IndexEntryCollection**

**Index = CType(bf.Deserialize(fs), IndexEntryCollection)** **fs.Close()**

**Return Index**

**End Function**

**End Class**

**End Namespace**

至此，索引组件就完成了。稍后我们将在“演示”部分看到如何使用它们生成索引。

**搜索器**



Searcher 是一个比 Indexer 规模更小的类库。第一步是定义用于存储搜索结果的自定义类。在本例中，需要两个自定义类：`SearchHit`（表示单个页面匹配）和对应的 `SearchHitCollection`（一个强类型集合，用于存储 `SearchHit` 实例）。

`SearchHit` 对象存储了上一节介绍的 `IndexEntry` 对象中呈现的所有相同信息，并附带两个额外属性：一个用于统计匹配单词数量的 `Rank` 属性，以及一个用于衡量搜索相对成功率的 `Percent` 属性。由于 `SearchHit` 类与 `IndexEntry` 非常相似，我们可以使用继承来扩展 `IndexEntry`。此外，还添加了一个构造函数，允许使用 `IndexEntry` 来创建 `SearchHit` 实例。这使得搜索组件能够在匹配到页面时，仅通过指定排名信息即可快速生成一个 `SearchHit`。

第 14 章 ■ 搜索引擎

**277**

**Imports System**

**Namespace Apress.Toolkit.SearchEngine**

**<Serializable()> _**

**Public Class SearchHit**

**Inherits IndexEntry**

**Private _rank As Integer**

**Private _percent As Decimal**

**Public ReadOnly Property Rank() As Integer**

**Get**

**Return _rank**

**End Get**

**End Property**

**Public ReadOnly Property Percent()**

**Get**

**Return _percent**

**End Get**

**End Property**

**Public Sub New(ByVal page As IndexEntry, _**

**ByVal rank As Integer, ByVal percent As Decimal)**

**MyBase.New(page.Url)**

**_rank = rank**

**_percent = percent**

**Me.Description = page.Description**

**Me.Keywords = page.Keywords**

**Me.Title = page.Title**

**End Sub**

**End Class**

**End Namespace**

`SearchHitCollection` 类的代码与我们上一节刚看到的 `IndexEntryCollection` 类大致相同，因此此处不再列出。

下一步是定义两个枚举，它们将被搜索组件使用。这些枚举包括 `SearchType` 枚举，它具有以下三个值：

**278**

第 14 章 ■ 搜索引擎

• `MatchAll`：查询由多个独立的必需单词组成。
• `MatchAny`：查询由多个独立的单词组成，且至少有一个单词必须匹配。
• `MatchAdvanced`：查询被视为 `MatchAny`，但它可能包含关键字 “and” 来表示关联词，也可能包含 “not” 来表示排除词。

以及 `PhraseMatch` 枚举，它也具有三个值：

• `SinglePhrase`：查询包含一个连续的短语。因此，`MatchAll` 和 `MatchAny` 的效果相同。
• `None`：查询包含多个独立的、不相关的单词。
• `InlineQuotes`：与 `None` 相同，但可以使用引号 (") 来界定连续的短语。

这两个定义如下：

**Public Enum SearchType**

**MatchAll**

**MatchAny**

**MatchAdvanced**

**End Enum**

**Public Enum PhraseMatch**

**SinglePhrase**

**None**

**InlineQuotes**

**End Enum**

**End Namespace**

`SearchParser` 负责执行实际的解析、搜索和排名。以下是该类声明的开头部分：

**Imports System.Collections.Specialized**

**Namespace Apress.Toolkit.SearchEngine**

**Public Class SearchParser**

**Inherits System.ComponentModel.Component**

第 14 章 ■ 搜索引擎

**279**

现在，我们需要声明一系列属性，以便类的用户能够访问其成员。首先，我们通过以下两个属性让用户选择要执行的搜索类型。

**Private _searchType As SearchType = SearchType.MatchAny** **Public Property SearchType() As SearchType**

**Get**

**Return _searchType**

**End Get**

**Set(ByVal Value As SearchType)**

**_searchType = Value**

**End Set**

**End Property**

**Private _phraseMatch As PhraseMatch = PhraseMatch.InlineQuotes** **Public Property PhraseMatch() As PhraseMatch**

**Get**

**Return _phraseMatch**

**End Get**

**Set(ByVal Value As PhraseMatch)**

**_phraseMatch = Value**

**End Set**

**End Property**

接下来，我们提供对三个字符串集合的访问权限，这些集合分别表示解析器在查询中会忽略的单词集、会从查询中完全移除的字符集，以及会视为单词分隔符的字符集。

*•* `NoiseWords`：将从查询中完全移除（除非它们是短语的一部分）
*•* `StripChars`：将从任何单词中移除（即使它们是短语的一部分）
*•* `SpaceChars`：将被转换为空格（即使它们是短语的一部分）

以下是实现用于访问前述集合的属性的代码：

**280**

第 14 章 ■ 搜索引擎

**Private _noiseWords As New StringCollection()**

**Public ReadOnly Property NoiseWords() As StringCollection** **Get**

**Return _noiseWords**

**End Get**

**End Property**

**Private _stripChars As New StringCollection()**

**Public ReadOnly Property StripChars() As StringCollection** **Get**

**Return _stripChars**

**End Get**

**End Property**

**Private _spaceChars As New StringCollection()**

**Public ReadOnly Property SpaceChars() As StringCollection** **Get**

**Return _spaceChars**

**End Get**

**End Property**

我们还允许客户端指定是否应自动丢弃所有单字符单词。

**Private _treatSingleCharAsNoise As Boolean = True**

**Public Property TreatSingleCharAsNoise() As Boolean**

**Get**

**Return _treatSingleCharAsNoise**

**End Get**

**Set(ByVal Value As Boolean)**

**_treatSingleCharAsNoise = Value**

**End Set**

**End Property**

最后，我们提供对解析器将使用的索引条目集合的访问权限。

**Private _index As IndexEntryCollection**

**Public Property Index() As IndexEntryCollection**

**Get**

**Return _index**

**End Get**

第 14 章 ■ 搜索引擎

**281**

**Set(ByVal Value As IndexEntryCollection)**

**_index = Value**

**End Set**

**End Property**

以下是构造函数，它初始化了我们刚刚遇到的字符串集合：**Public Sub New()**

**Dim Noise() As String = _**

**{"the", "a", "an", "or", "and", "to", "of"}**

**Dim Strip() As String = _**

**{"?", "@", "$", "%", "^", "&", "*", "(", ")"}**

**Dim Space() As String = {",", ";", ":", "/", "\"}**

**'We copy the arrays into string collections.**

**'This simplifies the code, because you can check for a**

**'character using the Contains() method, instead of iterating**

**'through the array manually.**

**Me.NoiseWords.AddRange(Noise)**

**Me.StripChars.AddRange(Strip)**

**Me.SpaceChars.AddRange(Space)**

**End Sub**

现在，我们来到了解析器的关键入口点。`Search()` 方法保持相对简单，因为它使用了多个私有过程来执行查询处理的每个阶段。

**Public Function Search(ByVal query As String) _**

**As SearchHitCollection**

我们将跟随解析过程，经历我们之前列举的步骤。

**1.** 剥离特殊字符。

**query = FilterCharacters(query)**

**2.** 将查询分解为单词。此过程根据查询和 `SearchType` 更新 `RequiredWords`、`OptionalWords` 和 `ExcludedWords` 字符串数组。请注意，排除词仅支持 `SearchType.MatchAdvanced` 查询。

**Dim RequiredWords, ExcludedWords, OptionalWords _**

**As StringCollection**

**ParseQuery(query, RequiredWords, ExcludedWords, OptionalWords)**

**282**

第 14 章 ■ 搜索引擎

**3.** 将所有单词转换为标准形式，并移除噪声词。

**CanonicalizeWords(RequiredWords)**

**CanonicalizeWords(OptionalWords)**

**CanonicalizeWords(ExcludedWords)**

**4.** 现在执行搜索。此步骤对每个匹配的页面进行排名。

**Dim Matches As SearchHitCollection**

**Matches = MatchTerms(RequiredWords, ExcludedWords, OptionalWords)** **Return Matches**

**End Function**



第一步使用 `FilterCharacters()` 函数移除不需要的字符（即 `StripChars` 集合中定义的字符）。请注意，此技术会移除所有出现位置的字符，即使它们嵌入在其他单词或短语中。该过程通过遍历查询字符串，将符合限制条件的字符复制到新字符串中来实现。在同一轮处理中，空格等效字符（即 `SpaceChars` 集合中识别的字符）会被替换为真正的空格，并且字符串中的空格会被压缩。这确保了每个查询词之间恰好有一个空格。

**Private Function FilterCharacters(ByVal query As String) As String** **Dim StrippedQuery, LastChar As String**

**Dim i As Integer**

**For i = 0 To query.Length - 1**

**If Me.StripChars.Contains(query.Chars(i)) Then**

**'不执行任何操作（剔除特殊字符）。**

**ElseIf (Me.PhraseMatch <> PhraseMatch.InlineQuotes _**

**And query.Chars(i) = """") Then**

**'不执行任何操作（如果不使用引号，则剔除引号。）** **Else**

**'继续进一步处理。**

**If Me.SpaceChars.Contains(query.Chars(i)) Then**

**'将空格字符转换为空格。即使在 InlineQuotes 模式下的短语内部，此操作也生效。**

第 14 章 ■ 搜索引擎

**283**

**If LastChar <> " " Then**

**StrippedQuery &= " "**

**LastChar = " "**

**End If**

**Else**

**If LastChar = " " And query.Chars(i) = " " Then**

**'重复空格被忽略（压缩）。**

**Else**

**'该字符既不是过滤字符也不是空格字符。按原样复制该字符。**

**StrippedQuery &= query.Chars(i)**

**LastChar = query.Chars(i)**

**End If**

**End If**

**End If**

**End If**

**Next**

**Return StrippedQuery**

**End Function**

第二步是获取调整后的查询字符串，并将必需词、可选词和排除词分别提取到不同的集合中。这一步有些复杂，因为处理过程需要根据搜索模式遵循不同的规则。

• 在 SinglePhrase 模式下，所有词被合并为一个词条，放入 RequiredWords 集合。
*•* 在 MatchAll 模式下，所有词都被添加到 RequiredWords 集合。
• 在 MatchAny 模式下，所有词都被添加到 OptionalWords 集合。
• 在 MatchAdvanced 模式下，`ParseQuery()` 过程会查找 AND 和 NOT 关键字。如果 AND 位于某个词之前，则该词成为必需词条。如果 NOT 位于某个词之前，则该词成为排除词条。否则，所有词都被添加到 OptionalWords 集合。

要将查询实际拆分为一个单词数组，你可以使用 `String` 类的 `Split()` 方法。不幸的是，如果你使用内联短语（这种情况下你需要允许在已识别的短语中包含空格），或者你正在使用高级搜索（该搜索可以使用“not”和“and”运算符，而这些运算符不应被视为搜索词），那么这种方法就不适用了。出于这些原因，我们转而实现一个逐字符解析器。

**284**

第 14 章 ■ 搜索引擎

**Private Sub ParseQuery(ByVal query As String, _**

**ByRef requiredWords As StringCollection, _**

**ByRef excludedWords As StringCollection, _**

**ByRef optionalWords As StringCollection)**

**'解析查询，提取必需词、可选词和排除词。**

**requiredWords = New StringCollection()**

**optionalWords = New StringCollection()**

**excludedWords = New StringCollection()**

**'首先，处理特殊情况（单短语模式）。**

**If Me.PhraseMatch = PhraseMatch.SinglePhrase Then**

**requiredWords.Add(query)**

**Return**

**End If**

**'在所有其他搜索模式下，必须更仔细地检查查询。**

**Dim InQuotedPhrase, Required, Excluded As Boolean**

**Dim CurrentWord As String**

**Dim i As Integer**

**For i = 0 To query.Length - 1**

**'在字符串末尾进行特殊处理。**

**If (query.Chars(i) = " " And Not InQuotedPhrase) _**

**Or (i = query.Length - 1) Then**

**'确保捕获最后一个字符。**

**If i = query.Length - 1 And query.Chars(i) <> " " _**

**And query.Chars(i) <> """" _**



**随后 CurrentWord &= query.Chars(i)**

**'在高级模式下检查特殊词汇。**

**If Me.SearchType = SearchType.MatchAdvanced And _**

**Not InQuotedPhrase And CurrentWord.ToLower = "and" Then**

**'下一个词是必需的。**

**Required = True**

第 14 章 ■ 搜索引擎

**285**

**ElseIf Me.SearchType = SearchType.MatchAdvanced And _**

**Not InQuotedPhrase And CurrentWord.ToLower = "not" Then**

**'下一个词是被排除的。**

**Excluded = True**

**Else**

**'该词已完整。**

**'将其添加到相应的集合中。**

**Select Case Me.SearchType**

**Case SearchType.MatchAny**

**optionalWords.Add(CurrentWord)**

**Case SearchType.MatchAll**

**requiredWords.Add(CurrentWord)**

**Case SearchType.MatchAdvanced**

**If Required Then**

**requiredWords.Add(CurrentWord)**

**ElseIf Excluded Then**

**excludedWords.Add(CurrentWord)**

**Else**

**optionalWords.Add(CurrentWord)**

**End If**

**Required = False**

**Excluded = False**

**End Select**

**End If**

**InQuotedPhrase = False**

**CurrentWord = ""**

**ElseIf query.Chars(i) = """" And _**

**Me.PhraseMatch = PhraseMatch.InlineQuotes Then**

**'一个引号短语已开始或结束。**

**'如果开始，则在找到另一个引号之前不要完成该词。**

**InQuotedPhrase = Not InQuotedPhrase**

**286**

第 14 章 ■ 搜索引擎

**Else**

**'这是一个普通字符。**

**'将其添加到当前词中。**

**CurrentWord &= query.Chars(i)**

**End If**

**Next**

**End Sub**

为了节省一次字符串遍历，你可以将此代码与 `FilterCharacters()` 过程中的代码合并。然而，这样做会降低代码的灵活性并增加复杂性。

第三步是将所有词转换为约定的格式。在此例中，词会被去除所有前导和尾随空格（这可能会妨碍关键词比较），并转换为小写。此外，你可以利用此步骤使用首选同义词来替换词汇。例如，这种常见的搜索技术可能会将 `VS.NET` 和 `Visual Studio.NET` 替换为一个通用的、约定好的变体：`Visual Studio .NET`。这样，搜索任一术语都能找到完整的结果集。然而，为了实现这些规则，你需要从某种大型同义词数据库中读取信息。关键词规范化仅在同时应用于查询词条*和*索引页面关键词时才有效。

**Private Sub CanonicalizeWords(ByVal words As StringCollection)** **Dim WordsToDelete As New StringCollection()**

**Dim i As Integer**

**For i = 0 To words.Count - 1**

**If Me.NoiseWords.Contains(words(i)) Then**

**WordsToDelete.Add(words(i))**

**ElseIf Me.TreatSingleCharAsNoise And words(i).Length = 1 Then** **WordsToDelete.Add(words(i))**

**Else**

**words(i) = words(i).Trim().ToLower()**

**End If**

**Next**

**Dim Word As String**

**For Each Word In WordsToDelete**

**words.Remove(Word)**

**Next**

**End Sub**

第 14 章 ■ 搜索引擎

**287**

请注意，此代码并未使用 `For Each` 语法来枚举 `StringCollection`。这是因为这种枚举形式是只读的。此外，将被移除的词会在一个单独的集合中标记，并在单独的步骤中删除，以避免索引重新编号时出现问题。

最后，在第四步中，`MatchTerms()` 函数将查询词条集合与索引页面关键词进行比较。此方法作为公共方法公开，以便可以直接调用。例如，参见 AltaVista 的高级搜索页面（http://www.altavista.com/sites/search/webadv），该页面为必需词、排除词等使用了单独的文本框。在这种情况下，与解析查询相关的类级别属性将不会被使用，因为查询已经被简化。

**Public Function MatchTerms(ByVal RequiredWords As StringCollection, _**

**ByVal ExcludedWords As StringCollection, _**

**ByVal OptionalWords As StringCollection) As SearchHitCollection** **Dim Hits As New SearchHitCollection()**

**Dim Page As IndexEntry**

**For Each Page In Index**

**Dim Keywords As New StringCollection()**

**Keywords.AddRange(GetKeywordsForPage(Page))**



**'可选地，此步骤可在索引时执行。**

**'然而，稍后执行可确保最新的**

**'规范化设置始终生效。**

**CanonicalizeWords(Keywords)**

**Dim Rank, TotalWords As Integer**

**TotalWords = RequiredWords.Count + OptionalWords.Count** **Rank = RankPage(RequiredWords, ExcludedWords, _**

**OptionalWords, Keywords)**

**If Rank > 0 Then**

**Hits.Add( _**

**New SearchHit(Page, Rank, Rank / TotalWords * 100))**

**End If**

**Next**

**Return Hits**

**End Function**

**288**

第 14 章 ■ 搜索引擎

GetKeywordsForPage() 函数用于拆分较长的关键字字符串。

**Private Function GetKeywordsForPage(ByVal page As IndexEntry) _**

**As String()**

**Return page.Keywords.Split(",")**

**End Function**

最后，RankPage() 函数将单个页面与查询条件进行比较。它确保不包含任何排除词，并且所有必需词都已找到。此外，每匹配一个词，Rank 值增加 1。最终百分比通过将 Rank 值与提供的总词数（即查询可能匹配的最大数量）进行比较来计算。

**Private Function RankPage( _**

**ByVal requiredWords As StringCollection, _**

**ByVal excludedWords As StringCollection, _**

**ByVal optionalWords As StringCollection, _**

**ByVal keywords As StringCollection) As Integer**

**Dim Rank As Integer**

**'检查排除词。**

**'如果找到任何排除词，Rank 自动为 0。**

**Dim Word As String**

**For Each Word In excludedWords**

**If keywords.Contains(Word) Then**

**Return 0**

**End If**

**Next**

**'检查必需词。**

**'如果缺少任何必需词，Rank 自动为 0。**

**For Each Word In requiredWords**

**If keywords.Contains(Word) Then**

**Rank += 1**

**Else**

**Return 0**

**End If**

**Next**

**'检查可选词。**

**For Each Word In optionalWords**

**If keywords.Contains(Word) Then**

第 14 章 ■ 搜索引擎

**289**

**Rank += 1**

**End If**

**Next**

**Return Rank**

**End Function**

**End Class**

**End Namespace**

请注意，没有任何匹配词的查询的 Rank 值也为 0，而任何 Rank 值为 0 的页面都不会被添加到 SearchHitCollection 中。

**演示**

我们将构建一个包含两个网页的简单 Web 应用程序：index.aspx 页面允许我们运行索引器并为选定的网站生成序列化的索引文件；search.aspx 页面允许我们使用搜索器组件对索引执行查询。

**索引页面**

将页面布局设置为 FlowLayout，然后我们可以开始向页面添加组件。

**1.** 在页面上添加一个命令按钮。将其 Text 属性设置为 Create Index，ID 属性设置为 cmdCreate。

**2.** 在其旁边添加第二个按钮。将其 Text 属性设置为 Load Index，ID 属性设置为 cmdLoad。

**3.** 在下一行，添加一个新的 DataList 控件来显示检索结果，并将其 ID 设置为 ListIndex。

**4.** 单击 SearchIndexer 项，将其拖到设计图面上。将 SearchIndexer1 重命名为 Indexer。

**5.** 单击 IndexFileUtility 项，将其拖到设计图面上。将 IndexFileUtility1 重命名为 Util。

**6.** 接下来，添加两个按钮，一个命名为 cmdReload，另一个命名为 cmdRefresh。

**290**

第 14 章 ■ 搜索引擎

我们的 DataList 需要为每个项提供一个模板。在 HTML 视图的页面顶部添加以下导入指令：

**<%@ Import Namespace="Apress.Toolkit.SearchEngine" %>** 然后将 DataList 元素的主体修改为如下所示：

<asp:DataList id="ListIndex" runat="server">

**<ItemTemplate>**

**<b>**

**<%# CType(Container.DataItem, IndexEntry).Title %>**

**</b>**

**<br>**

**<font size="1"><b>描述: </b>**

**<%# CType(Container.DataItem, IndexEntry).Description %>**

**<br>**

**<b>关键字: </b>**

**<%# CType(Container.DataItem, IndexEntry).Keywords %>**

**<br>**

**<b>URL: </b>**

**<u><%# CType(Container.DataItem, IndexEntry).Url %></u>**

**</font>**

**<br>**

**</ItemTemplate>**

</asp:DataList>



这指定了绑定到 DataList 的每个项目将如何显示。请注意，要创建使用 `IndexEntry` 属性的数据绑定表达式，必须将 `DataItem` 对象强制转换为 `IndexEntry`。

<%# CType(Container.DataItem, IndexEntry).Title %>

最后，你需要添加 Web 页面的代码。切换到代码隐藏文件，并导入搜索引擎命名空间。

**Imports Apress.Toolkit.SearchEngine**

第 14 章 ■ 搜索引擎

**291**

以下是单击第一个按钮时创建索引并将其保存到文件的代码：

**Private Sub cmdCreate_Click(ByVal sender As System.Object, _**

**ByVal e As System.EventArgs) Handles cmdCreate.Click**

**Dim Urls(6) As String**

**Urls(0) = "http://www.apress.com"**

**Urls(1) = "http://msdn.microsoft.com"**

**Urls(2) = "http://www.ebay.com"**

**Urls(3) = "http://www.w3.org"**

**Urls(4) = "http://www.pcmag.com"**

**Urls(5) = "http://www.amazon.com"**

**Dim Index As IndexEntryCollection = Indexer.IndexUrls(Urls)** **ListIndex.DataSource = Index**

**ListIndex.DataBind()**

**Util.Save(Index, Request.PhysicalApplicationPath & _**

**"index.bin", True)**

**End Sub**

以下是第二个按钮的代码，它仅加载先前保存的索引并显示它：

**Private Sub cmdLoad_Click(ByVal sender As System.Object, _**

**ByVal e As System.EventArgs) Handles cmdLoad.Click**

**Dim Index As IndexEntryCollection**

**Index = Util.Load(Request.PhysicalApplicationPath & "index.bin")** **ListIndex.DataSource = Index**

**ListIndex.DataBind()**

**End Sub**

图 14-2 显示了运行中的页面。

![Image 41](img/index-299_1.png)

**292**

第 14 章 ■ 搜索引擎

*图 14-2\. 管理索引*

**搜索页面**

测试搜索组件很简单——它只需要一个基本页面，允许你提交查询字符串，并可选择指定 `SearchParser` 属性。单击“搜索”按钮时，会加载一个索引文件（与 index.aspx 创建的文件相同），并执行搜索。

同样，将 search.aspx 设置为 FlowLayout 模式，然后我们将一些组件拖到页面上。

**1.** 将一个文本框拖到页面上。将其 ID 设置为 `txtQuery`。

**2.** 现在，在文本框右侧添加两个列表框，每个列表框的 `Rows` 属性设置为 1。将第一个命名为 `lstPhraseMatch`，第二个命名为 `lstSearchType`。

**3.** 接下来，添加一个按钮，标签为“Search”，ID 为 `cmdSearch`。

**4.** 然后，在下一行，添加一个 DataList，并将其 ID 设置为 `ListMatches`。

第 14 章 ■ 搜索引擎

**293**

**5.** 现在，添加另一个 `IndexFileUtility`，并将其名称设置为 `Util`。

**6.** 最后，添加一个 `SearchParser`，并将其命名为 `Searcher`。

同样，我们需要向 DataList 控件添加一个模板，并且还需要向列表框控件添加元素。在 HTML 模式下，添加导入指令并按如下方式更改其他元素：

**<%@ Import Namespace="Apress.Toolkit.SearchEngine" %>**

<%@ Page Language="vb" AutoEventWireup="false" Codebehind="search.aspx.vb"

Inherits="SearchEngine.search"%>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">

<HTML>

<HEAD>

<title>index</title>

</HEAD>

<body>

<form id="Form1" method="post" runat="server">

<P>

<asp:TextBox id="txtQuery" runat="server"></asp:TextBox>

<asp:ListBox id="lstSearchType" runat="server" Rows="1">

**<asp:ListItem Value="MatchAll">匹配全部</asp:ListItem>**

**<asp:ListItem Value="MatchAny"**

**Selected="True">匹配任意</asp:ListItem>**

**<asp:ListItem**

**Value="MatchAdvanced">高级搜索</asp:ListItem>**

</asp:ListBox>

<asp:ListBox id="lstPhraseMatch" runat="server" Rows="1">

**<asp:ListItem**

**Value="SinglePhrase">匹配整个短语</asp:ListItem>**

**<asp:ListItem Value="None"**

**Selected="True">匹配单个单词</asp:ListItem>**

**<asp:ListItem**

**Value="InlineQuotes">匹配引号内的短语</asp:ListItem>**

**</asp:ListBox>**

<asp:Button id="cmdSearch"

runat="server" Text="搜索"></asp:Button></P>

<P>

<asp:DataList id="ListMatches" runat="server">

**<ItemTemplate>**

**<b>**

**<%# CType(Container.DataItem, SearchHit).Title %>**

**294**

第 14 章 ■ 搜索引擎



**<br>**

**</b><font size="1"><b>描述：</b>**

**<%# CType(Container.DataItem, SearchHit).Description %>**

**<br>**

**<b>关键词：</b>**

**<%# CType(Container.DataItem, SearchHit).Keywords %>**

**<br>**

**<b>URL：</b><u>**

**<%# CType(Container.DataItem, SearchHit).Url %>**

**</u>**

**<br>**

**<b>匹配百分比：</b>**

**<%# CType(Container.DataItem, SearchHit).Percent %>**

**% &nbsp; <b>排名：</b>**

**<%# CType(Container.DataItem, SearchHit).Rank %>**

**</font>**

**<br>**

**</ItemTemplate>**

</asp:DataList></P>

</form>

</body>

</HTML>

现在我们可以将搜索逻辑添加到代码隐藏文件中。我们需要在文件顶部导入 `Apress.Toolkit.SearchEngine`，但所有逻辑都放在 `cmdSearch` 按钮的 `Click` 事件处理程序中。

**Private Sub cmdSearch_Click(ByVal sender As System.Object, _**

**ByVal e As System.EventArgs) Handles cmdSearch.Click**

**Dim index As IndexEntryCollection**

**index = Util.Load(Request.PhysicalApplicationPath & "index.bin")** **Searcher.PhraseMatch = lstPhraseMatch.SelectedIndex**

**Searcher.SearchType = lstSearchType.SelectedIndex**

**Searcher.Index = index**

**Dim Matches As SearchHitCollection = Searcher.Search(txtQuery.Text)** **ListMatches.DataSource = Matches**

**ListMatches.DataBind()**

**End Sub**

![图片 42](img/index-302_1.png)

第 14 章 ■ 搜索引擎

**295**

图 14-3 展示了搜索页面的实际运行效果。

*图 14-3\. 搜索页面*

**局限性**

与任何搜索索引技术一样，该搜索组件做出了一些艰难的权衡。这些权衡通过可扩展的设计得到了缓解，该设计允许您扩展索引系统。然而，仍然存在一些可能的缺陷。

一个问题是搜索组件缺乏存储索引信息的通用方法。虽然可以将其存储在文件中，但如果处理不当，可能会引发并发问题。您可以开发一个特定于数据库的扩展，但这需要更多的工作。

另一个限制是索引大小。在使用此组件搜索索引之前，必须将其加载到内存中。这限制了索引的实际大小，这也是索引器使用关键词而非全文搜索的主要原因之一。要存储和搜索极大量的数据，需要像 SQL Server 这样的关系数据库产品。简单来说，在不遇到内存问题和用户并发问题的情况下，实现一个使用全文搜索的内存组件是不切实际的。

查询解析器也有其自身的问题。.NET Framework 中的字符串处理速度并非极快。然而，在某些情况下，我们的代码采用了简化、分解的设计，而非更注重性能优化的设计。这意味着有时需要对查询进行多次遍历。这可以改进，但除非解析极大的索引，否则通常不是一个重要因素。

这种分离的设计也对查询分析的方式施加了一些限制。例如，查询引擎支持语法 `X AND Y OR Z`，但不支持 `(X AND Y) OR (A AND B)`。这是因为它只允许一个包含必需词、排除词和可选词的集合。

**296**

第 14 章 ■ 搜索引擎

要支持更复杂的查询，您必须放弃搜索组件中使用的三集合方法。相反，您需要分析查询、规范化术语，并将结果存储为某种表达式形式（甚至可能是自定义的 XML 文档）。这要复杂得多，并且在元标签的情况下，可能不会提高搜索找到所需资源的能力。

**扩展**

您可以使用索引器实现许多可能的改进和扩展。其中包括：

• *创建* IIndexer *的其他实现以索引其他类型的文档*：您可以使用它来处理特定类型的 XML 文件或专有文本文件。



• *创建其他* IIndexer *实现以优化索引过程*：例如，你可以创建一个使用不同算法在网页中查找 <meta> 标签的索引器。你或许能够开发一个性能更高的索引器，它每次只读取一个字符的流，并在定位到所需信息后立即关闭该流。

• *添加某种* DataSet *接口，以便更轻松地将索引信息序列化到数据库*：这也会对搜索带来好处，因为搜索可以使用 SQL 查询语言和包括 LIKE 在内的全文搜索命令。

• *扩展* IndexEntry *对象以存储更多信息*：可能的选项包括大小、前 100 个字符、上次更新时间等。

• *添加新功能，使* SearchIndex *类能够像爬虫一样工作，自动跟踪同一域名下的链接并将信息添加到索引中*：这需要大量的代码，因为 URL 可能出现在多个不同的元素中（例如，在 <a> 锚点元素或 onClick 属性中）。相对 URL 进一步复杂化了这个问题，它们可能包含像 ..\ 或 \\ 这样的序列，必须根据当前页面的 URL 进行解释。

• *扩展高级查询语法以添加新的运算符*：目前，标点符号，如句号 (.)、冒号 (:)、分号 (;) 和逗号 (,)，都被视为单词分隔符，在搜索时会被忽略。

• *添加智能同义词替换*：这对于像 VB.NET 和 VB .NET 这样经常被混淆的术语特别有用。但是，你需要手动填充同义词数据库。

第 14 章 ■ 搜索引擎

**297**

• *尝试查找包含空格的短语，即使没有使用引号*：这对于识别像 VB .NET 这样的术语特别有用，否则除非使用引号，否则它们会被分割成两个单词。

• *添加对* SearchHitCollection *进行排序的功能*：这将是最容易添加的增强功能之一，它允许你按排名或百分比对搜索结果进行排序。

索引

■**符号**

Apress.Toolkit 命名空间

.NET Framework

Average 类, 213

数据列表, 34

Chart 类, 163, 172

@Page 指令

DataBindBulletList 类, 37

Codebehind 属性, 173

GlobalizablePage 类, 89

Inherits 属性, 173

ImageMagnifier 类, 149

ImageMapEditor 类, 192

■**A**

LastReview 控件, 208

滥用预防

VoteEventArgs 类, 226

Straw Poll 控件, 使用 Cookie, 234

<area> 元素

AcceptChanges() 方法

coords 属性, 180

DataSet 类, 235

href 属性, 186

Add() 方法

Image Map Generator 控件, 185

ArrayList 类, 38, 173

shape 属性, 180

AttributeCollection 类, 21, 59

ArgumentException 类, 76

ControlCollection 类, 20, 42, 185

数组声明, 16

HtmlTableRowCollection 类, 57

ArrayList 类

IList 接口, 83

Add() 方法, 38, 173

OleDbParameterCollection 类, 205

GetEnumerator() 方法, 38

RssItemCollection 类, 250

实现 ICollection 接口, 35

SqlParameterCollection 类, 82

System.Collections 命名空间, 35

AddAttributesToRender() 方法

ASP.NET 可注册脚本, 16

Label 控件, 116

ASP.NET 组件工具包

为 Spinner 类重写, 24

Bindable Bullet List, 33–49

为 ValidatorControl 类重写, 116

Chart 控件, 161–177

WebControl 类, 24

DataNavigator 控件, 51–65

AddVote() 方法

FileUploader 用户控件, 67–86

XmlPoll 控件, 234

可全局化的页面控件, 87–100

ADO.NET

Image Magnifier 控件, 147–160

描述, 68

Image Map Generator 控件, 179–199

FileUploader 用户控件, 68

Reviewer 控件, 201–219

alert() 函数

RSS 内容聚合查看器, 245–259

使用 CultureInfo 类, 125

搜索引擎控件, 261–296

AlphaValidator 类

Spinner 控件, 13–31

演示验证控件, 138

Straw Poll 控件, 221–243

GetScriptForChange() 方法, 138

验证控件, 101–145

GetScriptForKeyPress() 方法, 138

ASP.NET Web Matrix IDE

正则表达式, 139

向工具箱添加项, 9



Validate() 方法，138

添加新控件，11

Append() 方法

嵌入资源文件，9

StringBuilder 类，81

IDE，选择，8

ApplyStyle() 方法

Assembly 类

Button 控件，233

GetExecutingAssembly() 方法，18

Label 控件，232

GetManifestResourceStream() 方法，15

RadioButtonList 控件，233

Table 类，231

System.Reflection 命名空间，15

TableRow 类，233

AssemblyName 属性

WebControl 类，231

ValidatorControl 类，114

**299**

**300**

■索引

Attachments 属性

BuildTableCell() 方法

MailMessage 类，83

DataBindBulletList 类，42

AttributeCollection 类，112

Button 控件

Add() 方法，21，59

ApplyStyle() 方法，233

Item 属性，112

Attributes 属性，59

System.Web.UI 命名空间，21，59

Click 事件，77，233

属性

DataNavigator 的事件处理程序，59

添加到 DataBindBulletList 类，43

FileUploader 的事件处理程序，77

Category 属性，45

XmlPoll 控件的事件处理程序，233

Description 属性，45

CommandArgument 属性，59

Editor 属性，45

DataNavigator 类，59

Attributes 属性

FileUploader 用户控件，70

Button 控件，59

System.Web.UI.WebControls 命名空间，

HtmlGenericControl 类，185

59，70，233

HtmlImage 类，185

System.Windows.Forms 命名空间，191

TableCell 类，22

ButtonAlign 属性

AuthType 枚举

Spinner 类，21–22

FileUploader 用户控件，71

ButtonClick 事件

Average 类

DataNavigator 类，59

Apress.Toolkit 命名空间，213

ButtonType 枚举

ConnectionString 属性，213

DataNavigatorButtonEventArgs 类，61

实现，213

继承自 WebControl 类，213

■**C**

Render() 方法，213

C# 与 Visual Basic .NET 比较，137

ToolboxData 属性，213

CacheDependency 类

Average 控件，测试，218

System.Web.Caching 命名空间，229

CalculateTotal() 方法

■**B**

Chart 类，163，169

Background 属性

Calendar 控件

Chart 类，164

演示可全球化页面控件，

BaseValidationProvider 类

实现 IValidationProvider

System.Web.UI.WebControls 命名空间，

接口，106

实现验证控件，106

Cancel 属性

IntegerValidator 类继承自，136

CancelEventArgs 类，61

BinaryFormatter 类

CancelButton 事件处理程序

System.Runtime.Serialization.Formatters.

DataNavigator 类，61

Binary 命名空间，275

CancelEventArgs 类

Bindable 属性

Cancel 属性，61

添加到 Spinner 类，19

DataNavigatorButtonEventArgs 类

Bindable Bullet List，33

继承自，61

演示，46

System.ComponentModel 命名空间，61

扩展，49

CanonicalizeWords() 方法

实现 ICollection 接口

SearchParser 类，286

DataSource 属性，35

Category 属性

在 DataBindBulletList 类中实现，

添加到 DataBindBulletList 类，45

添加到 Spinner 类，19

局限性，48

<channel> 元素

使用原因，33

RSS，246

Bitmap 类

Char 结构

Dispose() 方法，157，169

创建 JavaScript 等效项，126

Save() 方法，162，169

Chart 类

System.Drawing 命名空间，157，162

Apress.Toolkit 命名空间，163，172

Body 属性

Background 属性，164

MailMessage 类，83

CalculateTotal() 方法，163，169

BuildPattern() 方法

ChartType 属性，164

CurrencyValidator 类，139

ConnectionString 属性，164，172

■索引

**301**

DataSource 属性，164

ColumnSpan 属性

DrawChart() 方法，162，166，173

TableCell 类，238

DrawLegend() 方法，162，169–170

CommandArgument 属性

FontSize 属性，164

Button 控件，59

Height 属性，164

CommandText 属性

实现 Chart 控件，162

OleDbCommand 类，205

继承自 Page 类，164

CommandType 属性

LoadDataSourceBySP() 函数，173

OleDbCommand 类，205

Title 属性，164

Component 类

Width 属性，164

IndexFileUtility 类派生自，275

Chart 控件，161

RssFeedListReader 类派生自，

演示，172

设计，162

RssReader 类派生自，248

扩展，177

SearchIndexer 类派生自，272

作为 Chart 类实现，162

SearchParser 类派生自，278

使用 ChartTypeValue 枚举实现，164

System.ComponentModel 命名空间，

包含在 HTML 页面中，175

248，266

<img> 元素，175

组件分离



Straw Poll 控件，222

局限性，176

组件工具包。*参见* ASP.NET

使用原因，161

组件工具包

技术，161

复合控件，6

使用 DataSet 类，161

访问子控件，8

ChartType 属性

创建子控件，7

Chart 类，164

命名子控件，6

ChartTypeValue 枚举

Connection 属性

直方图值，168

OleDbCommand 类，205

实现 Chart 控件，164

ConnectionString 属性

饼图值，167

Average 类，213

ChildControlsCreated 属性

Chart 类，164, 172

WebControl 类，20, 60

LastReview 控件，208

ChrW() 方法

ReviewerDB 类，204

在 Spinner 控件中使用 Unicode，23

Contains() 方法

Clear() 方法

StringCollection 类，264

ControlCollection 类，20

content 属性

Click 事件

<meta> 元素，270

Button 控件，59, 77, 233

内容协商

DataNavigator 的事件处理程序，59

可全局化的页面控件，88

FileUploader 的事件处理程序，77

HTTP 协议，88

XmlPoll 控件的事件处理程序，233

Internet Explorer，88

ImageButton 控件，149

内容联合

Click 事件处理程序

问题，245

设计时 Windows 窗体，195

RSS 内容联合查看器，245

Handles 关键字，195

ContentType 属性

客户端脚本块，16

HttpResponse 类，166

Close() 方法

ContextMenu 控件

FileStream 类，79

设计时 Windows 窗体，192

SqlConnection 类，82

System.Windows.Forms 命名空间，191

Codebehind 属性

ContextMenu 属性

@Page 指令，173

PictureBox 控件，192

CollectionBase 类

Control 类

IndexEntryCollection 类派生自，

Controls 属性，185, 231

Image Map Generator 控件派生自

RssFeedItemCollection 类派生自，

自，181

PollBase 类继承自，227

RssItemCollection 类派生自，250

System.Web.UI 命名空间，181, 227

System.Collections 命名空间，250, 268

控件开发，1

**302**

■索引

ControlCollection 类

Current 属性

Add() 方法，20, 42, 185

GenericEnumerator 类，38

Clear() 方法，20

IEnumerator 接口，36, 38

System.Web.UI 命名空间，20, 231

CurrentCulture 属性

ControlDesigner

CultureInfo 类，90, 115

使用原因，3

Thread 类，92

Controls 属性

CurrentThread 属性

Control 类，185, 231

Thread 类，92

HtmlTableCell 类，43

CurrentUICulture 属性

ControlToValidate 属性

CultureInfo 类，90

ValidatorControl 类，110

Thread 类，92

Convert 类

自定义控件

ToInt32() 方法，154

与用户控件比较，1–2

Cookie

防止 Straw Poll 滥用，233–234

■**D**

Cookie 属性

数据列表

HttpResponse 类，236

.NET Framework，34

坐标，计算

可绑定的项目符号列表，33

Image Magnifier 控件，155

IEnumerable 接口，34

将计算出的坐标保存到

数据对象，RSS 内容联合

ViewState，156

查看器，248

coords 属性

RssChannel 类，249

<area> 元素，180

RssImage 类，250

Create() 方法

RssItem 类，250

File 类，79

RssItemCollection 类，250

CreateChildControls() 方法

RssReader 类，251

为 DataBindBulletList 类重写

<data> 元素

，39

name 属性，93

WebControl 类，39

数据验证

CreateSpecificCulture() 方法

验证控件，101

CultureInfo 类，115

DatabaseName 属性

跨浏览器兼容性

FileUploader 用户控件，73

Spinner 控件，13

DataBind() 方法

检测浏览器，22

RadioButtonList 控件，233

验证控件，102

DataBindBulletList 类

Culture 属性

添加属性，43

ValidatorControl 类，115

Apress.Toolkit 命名空间，37

CultureAware 属性

构建 HtmlTableCell，43

ValidatorControl 类，115

BuildTableCell() 方法，42

CultureInfo 类，102

CreateChildControls() 方法，39

CreateSpecificCulture() 方法，115

声明 HtmlTable 对象，40

CurrentCulture 属性，90, 115

GenericEnumerator 类，38

CurrentUICulture 属性，90

GetDesignTimeBullets 方法，40

DateTimeFormat 属性，125

ImageForBullet 属性，39

NumberFormat 属性，125, 141

实现可绑定的项目符号列表，37

TextInfo 属性，125

实现 Enumerator 接口，37

System.Globalization 命名空间，89

DataColumn 类

用于 alert() 函数，125

DataType 属性，170

CurrencyValidator 类



Expression 属性，170

BuildPattern() 方法，139

System.Data 命名空间，170

演示验证控件，139

DataList 控件

GetScriptForChange() 方法，140

实现 RSS 内容联合

GetScriptForKeyPress() 方法，141

查看器，255

正则表达式，139

index.aspx 网页，289

Validate() 方法，140

<ItemTemplate> 元素，290，293

■索引

**303**

search.aspx 网页，293

Decrement() JavaScript 方法，24，28

System.Web.UI.WebControls 命名空间，

DefaultValue 属性

255，289

添加到 Spinner 类，19

DataNavigator 类

委托

Button 控件，59

Image.GetThumbnailImageAbort

CancelButton 事件处理程序，61

委托，151

Click 事件处理程序，59

Delete() 方法

NextButton 事件处理程序，60

File 类，80

PreviousButton 事件处理程序，59

Description 属性

SaveButton 事件处理程序，60

添加到 DataBindBulletList 类，45

ButtonClick 事件，59

设计时 Windows 窗体

GetControl() 方法，55

Click 事件处理程序，195

SetDataTableValues() 方法，54

ContextMenu 控件，192

DataNavigator 控件，51

作为 ImageMapEditor 类实现，

演示，62

设计，52

实现图像映射生成器

扩展，65

控件，191

实现，52

Label 控件，191–192

DataNavigator 类，53

PictureBox 控件，192

DataNavigatorButtonEventArgs 类，

设计时支持，2–3

DirectorySeparatorChar 属性

ToolboxData 属性，53

Page 类，150

限制，65

Display 属性

在 Internet 上维护状态，52

ValidatorControl 类，116

使用原因，51

Dispose() 方法

DataNavigatorButtonEventArgs 类

Bitmap 类，157，169

ButtonType 枚举，61

Graphics 类，157，169

实现 DataNavigator 控件，61

Image 类，157

继承自 CancelEventArgs 类，61

SqlCommand 类，82

DataRowCollection 类

SqlConnection 类，82

System.Data 命名空间，56

TextureBrush 类，157

DataSet 类，161

document.getElementById() JavaScript

AcceptChanges() 方法，235

函数，29

可滚动的 DataSet 控件，51

DrawChart() 方法

System.Data 命名空间，202，227

Chart 类，162，166，173

Tables 属性，56，232

DrawLegend() 方法

用于 Chart 控件，161

Chart 类，162，169–170

在 Straw Poll 控件中使用，221，227

DrawRectangle() 方法

DataSource 属性

Graphics 类，170

Chart 类，164

DrawString() 方法

在 BindableBulletList 中实现 ICollection，

Graphics 类，170

35

DumpProperties() 方法

DataTable 类

ValidatorControl 类，122

Rows 属性，56

Select() 方法，235

■**E**

DataTextField 属性

Editor 属性

RadioButtonList 控件，232

添加到 DataBindBulletList 类，45

DataType 属性

指定 ImageUrlEditor 类，45

DataColumn 类，170

EditorAttribute 类

DataValueField 属性

System.ComponentModel 命名空间，

RadioButtonList 控件，232

DateTimeFormat 属性

EditValue() 方法

CultureInfo 类，125

为 UIImageMapEditor 类重写，190

死锁，相关问题，83

UITypeEditor 类，181

**304**

■索引

EmailBodyContent 属性

同步文件读取，69

FileUploader 用户控件，76

System.IO 命名空间，69，228

EmailFromAddress 属性

FileUploader 用户控件，67

FileUploader 用户控件，75

ADO.NET，68

EMAILPATTERN 常量

AuthType 枚举，71

FileUploader 用户控件，74

Button 控件，70

正则表达式，74

Click 事件处理程序，77

EmailSubjectLine 属性

DatabaseName 属性，73

FileUploader 用户控件，76

演示，84

EmailToAddress 属性

硬编码属性，84

FileUploader 用户控件，75

设计，69

EnsureChildControls() 方法

EmailBodyContent 属性，76

WebControl 类，24

EmailFromAddress 属性，75

Enter() 方法

EMAILPATTERN 常量，74

Monitor 类，80，83

EmailSubjectLine 属性，76

Enum 类

EmailToAddress 属性，75

IsDefined() 方法，20

异常处理，79

ErrorMessage 属性

FileStream 类，69

IValidator 接口，108

HtmlInputFile 类，77

ValidatorControl 类，109

实现，69

EventArgs 类

System.Text.RegularExpressions

ImageMapEventArgs 类派生自，

命名空间，70

<input> 元素，70

VoteEventArgs 类派生自，226

限制，86

异常处理

MAXFILESIZE 常量，71



FileUploader 用户控件，79

Password 属性，74

异常

PathForFile 属性，73

ArgumentException 类，76

使用原因，67

ExecuteNonQuery() 方法

编码为用户控件的原因，2

SqlCommand 类，82

ReportErrorMessage() 方法，81

Exists() 方法

Save 枚举，70

File 类，79

SaveToDB() 方法，81

Exit() 方法

SendAnEmail() 方法，83

Monitor 类，80，83

ServerName 属性，73

ExplicitCapture 值

SMTPSERVER 常量，71

RegexOptions 枚举，75

技术，67

Expression 属性

UploadAction 枚举，77

DataColumn 类，170

UserName 属性，74

FillPie() 方法

■**F**

Graphics 类，162，168

feed 列表类，RSS 内容联合

FillRectangle() 方法

查看器，248

Graphics 类，157，162，166，168，171

RssFeedItem 类，253

FilterCharacters() 方法

RssFeedItemCollection 类，253

SearchParser 类，282

RssFeedListReader 类，254

FindControl() 方法

File 类

Page 类，112

Create() 方法，79

WebControl 类，26

Delete() 方法，80

FlowLayout 模式

Exists() 方法，79

index.aspx 网页，289

System.IO 命名空间，79

search.aspx 网页，292

FileShare 枚举

FontSize 属性

System.IO 命名空间，228

Chart 类，164

FileStream 类

ForeColor 属性

Close() 方法，79

Label 控件，43

FileUploader 用户控件，69

From 属性

Read() 方法，78

MailMessage 类，83

■索引

**305**

FromFile() 方法

GetPostBackEventReference() 方法

Image 类，151，153

Page 类，186，210

FromImage() 方法

GetProperties

Graphics 类，157，166

Type 类，123

GetScriptForChange() 方法

■**G**

AlphaValidator 类，138

GDI+

CurrencyValidator 类，140

Image Magnifier 控件，148

IntegerValidator 类，137

System.Drawing 命名空间，149

IValidationProvider 接口，106

GenericEnumerator 类

GetScriptForKeyPress() 方法

Current 属性，38

AlphaValidator 类，138

DataBindBulletList 类，38

CurrencyValidator 类，141

MoveNext() 方法，38

IntegerValidator 类，137

Reset() 方法，38

IValidationProvider 接口，106

GetAssembly() 方法

GetString 方法

ITypeResolutionService 接口，

ResourcesManager 类，95

GetThumbnailImage() 方法

GetAverage 属性

Image 类，151，154

ReviewerDB 类，213

GetValidator() 方法

GetChannel() 方法

ValidatorControl 类，109

RssReader 类，251

GetValue() 方法

GetControl() 方法

PropertyDescriptor 类，112

DataNavigator 类，55

globalizable page 控件，87

GetControlToValidate() 方法

内容协商，88

ValidatorControl 类，111

演示，96

GetControlValue() 方法

Calendar 控件，96

ValidatorControl 类，112

设计，89

GETDATE() 函数

扩展，100

与存储过程一起使用，204

处理可本地化资源，93

GetDesignTimeBullets 方法

SR 模式，94

DataBindBulletList 类，40

Visual Studio .NET，94

GetEditStyle() 方法

实现，89

为 UIImageMapEditor 类重写，

导入 System.Web.UI 命名空间，89

国际化，87

UITypeEditor 类，181

局限性，99

GetElementsByTagName() 方法

本地化，87

XmlDocument 类，251

使用原因，87

GetEnumerator() 方法

GlobalizablePage 类

ArrayList 类，38

Apress.Toolkit 命名空间，89

IEnumerable 接口，35

继承自 Page 类，89

通过 ICollection 实现，35

InitSupportedCultures() 方法，91，98

多态性，36

IsCultureSupported() 方法，91

GetExecutingAssembly() 方法

OnInit() 方法，91

Assembly 类，18

OnUnLoad() 方法，92

GetFeedList() 方法

SelectedCulture 属性，90

RssFeedListReader 类，254

SupportedCulture 属性，91

GetHashCode() 方法

Graphics 类

String 类，233

Dispose() 方法，157，169

GetKeywordsForPage() 方法

DrawRectangle() 方法，170

SearchParser 类，288

DrawString() 方法，170

GetLastReview 属性

FillPie() 方法，162，168

ReviewerDB 类，209

FillRectangle() 方法，157，162，166，168，

GetList() 方法

IListSource 接口，36

FromImage() 方法，157，166

GetManifestResourceStream() 方法

System.Drawing 命名空间，157，166

Assembly 类，15，18

**306**

■索引

■**H**

HttpPostedFile 类

Handles 关键字

InputStream 属性，78

Click 事件处理程序，195

SaveAs() 方法，77



HasScriptForChange() 方法

System.Web 命名空间，77

IntegerValidator 类，136

HttpRequest 类

IValidationProvider 接口，105

System.Web 命名空间，89

HasScriptForKeyPress() 方法

UserLanguages 属性，89，91

IntegerValidator 类，136

HttpResponse 类

IValidationProvider 接口，105

ContentType 属性，166

Height 属性

Cookies 属性，236

Chart 类，164

OutputStream 属性，163

Histogram 值

System.Web 命名空间，163

ChartTypeValue 枚举，168

href 属性

■**I**

<area> 元素，186

IAttributeAccessor 接口，105

HtmlGenericControl 类

SetAttribute() 方法，117

Attributes 属性，185

ICollection 接口

System.Web.UI.HtmlControls 命名空间，

派生自 IEnumerable 接口，35

在列表类中实现，35

HtmlImage 类

在 Bindable Bullet List 中实现

Attributes 属性，185

DataSource 属性，35

Src 属性，185

IDE，选择，8

System.Web.UI.HtmlControls 命名空间，

IDictionaryEnumerator 接口

与 IEnumerator 接口比较，36

HtmlInputFile 类

在 DataBindBulletList 类中实现，

FileUploader 用户控件，77

PostedFile 属性，77

MoveNext() 方法，38

System.Web.UI.HtmlControls 命名空间，

System.Collections 命名空间，36

Value 属性，38

HtmlMetaTagIndexer 类

IEnumerable 接口

实现 IIndexer 接口，269

数据列表，34

IndexPage() 方法，271

GetEnumerator() 方法，35

<meta> 元素，269

ICollection 接口派生自，35

正则表达式，270

在实现 ICollection 的类中实现，35

HtmlTable 类

多态性，36

声明 HtmlTable 对象，40

System.Collections 命名空间，35

遍历表格行，55

IEnumerator 接口

Rows 属性，57

与 IDictionaryEnumerator 接口比较，36

System.Web.UI.HtmlControls 命名空间，

Current 属性，36，38

40，55–56

在 DataBindBulletList 类中实现，

HtmlTableCell 类

System.Web.UI.HtmlControls 命名空间，

构建 HtmlTableCell，43

43，56

Controls 属性，43

MoveNext() 方法，36

HtmlTableRow 类

Reset() 方法，36

System.Web.UI.HtmlControls 命名空间，

System.Collections 命名空间，36

IIndexer 接口

由 HtmlMetaTagIndexer 类实现，269

HtmlTableRowCollection 类

实现索引器控件，269

Add() 方法，57

IndexPage() 方法，269

System.Web.UI.HtmlControls 命名空间，

IList 接口

HtmlTextWriter 类

Add() 方法，83

Output 方法，209

System.Collections 命名空间，83

HTTP 协议

IListSource 接口

内容协商，88

GetList() 方法，36

■索引

**307**

Image 类

继承自 ImageButton 控件，150

Dispose() 方法，157

OnClick() 方法，153

FromFile() 方法，151，153

OnLoad() 方法，150

GetThumbnailImage() 方法，151，154

ProcessOriginalImage() 方法，152

System.Drawing 命名空间，151

ShowZoomImage() 方法，153

Image 控件

TempPath 属性，150

System.Web.UI.WebControls 命名空间，

ViewState 集合，150

ImageMap 类

Width 属性，239

ImageSrc 属性，183

图像放大镜控件 147

ImageMapEditor 类

演示，159

Apress.Toolkit 命名空间，192

设计，148

ImagePath 属性，192

扩展，160

实现设计时 Windows 窗体，192

GDI+，148

MouseDown 事件处理程序，194

实现，149

MouseMove 事件处理程序，193

ImageMagnifier 类，149

MouseUp 事件处理程序，194

限制，159

Regions 属性，193

图像放大数学原理，154

ImageMapEventArgs 类

计算坐标，155

派生自 EventArgs 类，182

使用原因，147

ImageMapProperties 类

图像映射生成器控件，179

ToString() 方法，184

<area> 元素，185

ImagePath 属性

ASP.NET 组件工具包，179

ImageMapEditor 类，192

演示，196

ImageSrc 属性

派生自 Control 基类，181

ImageMap 类，183

设计，181

XmlPollResult 控件，237

扩展，199

ImageMapEditor 类，189

ImageUrl 属性

ImageMapProperties 类，187

ImageButton 控件，149

<img> 元素，185

ImageMagnifier 类，157

实现，182

ImageUrlEditor 类

设计时 Windows 窗体，191

在 Editor 属性中指定，45

限制，198

System.Web.UI.Design 命名空间，45

<map> 元素，179，185

<img> 元素

使用原因，179



Image Map Generator 控件，185

Image.GetThumbnailImageAbort 委托

在 HTML 页面中包含 Chart 控件，175

System.Drawing 命名空间，151

src 属性，180

ImageButton 控件

usemap 属性，180

Click 事件，149

INamingContainer 接口

ImageMagnifier 类继承自，150

复合控件，6

ImageUrl 属性，149

在 Spinner 类中实现，17

OnClick() 方法，149

在 XmlPoll 控件中实现，230

OnLoad() 方法，150

System.Web.UI 命名空间，17

System.Web.UI.WebControls 命名空间，

Increment 属性

Spinner 类，19

ImageClickEventArgs 类

Increment() JavaScript 方法，23, 28

System.Web.UI 命名空间，149

index.aspx 网页

使用，153

DataList 控件，289

ImageForBullet 属性

演示索引器控件，289

DataBindBulletList 类，39

FlowLayout 模式，289

ImageMagnifier 类

IndexFileUtility 类，289

Apress.Toolkit 命名空间，149

SearchIndexer 类，289

ImageUrl 属性，157

IndexEntry 类

实现 Image Magnifier 控件，149

添加 Serializable 属性，267

导入 System.Drawing 命名空间，

实现索引器控件，267

SearchHit 类继承自，276

**308**

■索引

IndexEntryCollection 类

HasScriptForChange() 方法，136

添加 Serializable 属性，268

HasScriptForKeyPress() 方法，136

派生自 CollectionBase 类，268

继承自 BaseValidationProvider

实现索引器控件，268

类，136

IndexEntryCollection 属性

Validate() 方法，136

SearchParser 类，280

接口与多态，34

索引器控件

国际化

演示，289

可全球化的页面控件，87

index.aspx 网页，289

互联网，维护状态，52

设计，265

Internet Explorer

实现，266

内容协商，88

IIndexer 接口，269

语言首选项对话框，88

IndexEntry 类，267

IntPtr 结构

IndexEntryCollection 类，268

Zero 字段，151

SearchIndexer 类，272

Invalidate() 方法

<meta> 元素，264

PictureBox 控件，194

保存索引信息，275

InvalidPathChars 字段

IndexFileUtility 类，275

Path 类，73

搜索引擎控件，262

IPostBackEventHandler 接口

IndexFileUtility 类

由 LastReview 控件实现，208

派生自 Component 类，275

RaisePostBackEvent() 方法，181, 187,

index.aspx 网页，289

Load() 方法，275

IsChar() JavaScript 方法，26–27

Save() 方法，275

IsClientScriptBlockRegistered() 方法

保存索引信息，275

Page 类，14, 25, 119

search.aspx 网页，293

IsCultureSupported() 方法

IndexPage() 方法

GlobalizablePage 类，91

HtmlMetaTagIndexer 类，271

IsDefined() 方法

IIndexer 接口，269

Enum 类，20

IndexSite() 方法

IsMatch() 方法

SearchIndexer 类，274

Regex 类，75

IndexUrl() 方法

IsNaN() JavaScript 方法，27

SearchIndexer 类，272

IsValid 属性

IndexUrls() 方法

IValidator 接口，108

SearchIndexer 类，274

Page 类，102, 108, 215

继承

ValidatorControl 类，109

与多态的比较，34

<item> 元素

面向对象编程，34

RSS，246

Inherits 属性

Item 属性

@Page 指令，173

AttributeCollection 类，112

InitializeScripts() 方法

<ItemTemplate> 元素

ValidatorControl 类，118

DataList 控件，290, 293

InitSupportedCultures() 方法

ITypeResolutionService 接口

GlobalizablePage 类，91, 98

GetAssembly() 方法，113

InlineQuotes 值

System.ComponentModel 命名空间，

PhraseMatch 枚举，278

<input> 元素

IValidationProvider 接口

FileUploader 用户控件，70

GetScriptForChange() 方法，106

InputStream 属性

GetScriptForKeyPress() 方法，106

HttpPostedFile 类，78

HasScriptForChange() 方法，105

InsertReview() 方法

HasScriptForKeyPress() 方法，105

ReviewerDB 类，205, 215

实现，105

IntegerValidator 类

在 BaseValidationProvider 类中实现，106

演示验证控件，136

实现验证控件，102

GetScriptForChange() 方法，137

Validate() 方法，105, 109

GetScriptForKeyPress() 方法，137

■索引

**309**

IValidator 接口，102

语言首选项

ErrorMessage 属性，108

使用正则表达式提取，90

在验证控件中实现，102



语言首选项对话框，IE，88

在 ValidatorControl 类中实现，

LastIndexOf() 方法

String 类，78

IsValid 属性，108

LastReview 控件

Validate() 方法，108

Apress.Toolkit 命名空间，208

ConnectionString 属性，208

■**J**

实现，208

JavaScript

继承自 WebControl 基类，

创建库，26

Decrement() 方法，24

MaxChars 属性，208

document.getElementById() JavaScript

ProductID 属性，208

函数，29

RaisePostBackEvent() 方法，211

IsChar() JavaScript 方法，26–27

RenderAllReviews() 方法，209

IsNaN() JavaScript 方法，27

RenderLastReview() 方法，209

松散类型语言，14

测试，218

注册脚本，14

ListBox 控件

正则表达式，26，139

Rows 属性，292

Spinner 控件，14

search.aspx 网页，292

Decrement() JavaScript 方法，28

System.Web.UI.WebControls 命名空间，

Increment() JavaScript 方法，23，28

按键事件处理程序，26

Load() 方法

渲染语句，25

IndexFileUtility 类，275

SpinnerChanged() JavaScript 方法，

LoadDataSourceBySP() 函数

Chart 类，173

String 对象，128

LoadXml() 方法

验证控件，101，104

PollBase 类，229

验证库，126

XmlPoll 控件，231

PrepareChangeArgument() 函数，

XmlPollResult 控件，238

本地化

PrepareKeyPressArgument() 函数，

可全局化的页面控件，87

PrepareSender() 函数，133

■**M**

ValidateOnChange() 函数，131

MailMessage 类

ValidateOnKeyPress() 函数，132

Attachments 属性，83

ValidatorControl 类，118

Body 属性，83

From 属性，83

■**K**

Subject 属性，83

按键事件处理程序

System.Web.Mail 命名空间，83

Spinner 控件的 JavaScript，26

To 属性，83

<map> 元素

■**L**

Image Map Generator 控件，179，185

Label 控件

MapPath() 方法

AddAttributesToRender() 方法，116

Page 类，150

ApplyStyle() 方法，232

Match 类

设计时 Windows 窗体，191–192

System.Text.RegularExpressions

ForeColor 属性，43

命名空间，271

OnInit() 方法，107

MatchAdvanced 值

OnLoad() 方法，117

SearchType 枚举，278

System，107

MatchAll 值

System.Web.UI.WebControls 命名空间，

SearchType 枚举，278

43，232

MatchAny 值

System.Windows.Forms 命名空间，191

SearchType 枚举，278

Text 属性，43，109，232

MatchTerms() 方法

ValidatorControl 类继承自，107

SearchParser 类，287

**310**

■索引

MaxChars 属性

Parameters 属性，205

LastReview 控件，208

System.Data.OleDb 命名空间，202

MAXFILESIZE 常量

OleDbConnection 类

FileUploader 用户控件，71

System.Data.OleDb 命名空间，202

<meta> 元素

OleDbDataAdapter 类

content 属性，270

System.Data.OleDb 命名空间，202

描述，264

OleDbParameter 类

HtmlMetaTagIndexer 类，269

System.Data.OleDb 命名空间，173

索引器控件，264

Value 属性，205

name 属性，270

OleDbParameterCollection 类

正则表达式，270

Add() 方法，205

搜索引擎控件，262

OnClick() 方法

Monitor 类

ImageButton 控件，149

Enter() 方法，80，83

为 ImageMagnifier 类重写，153

Exit() 方法，80，83

OnInit() 方法

System.Threading 命名空间，80

Label 控件，107

MouseDown 事件处理程序

为 GlobalizablePage 类重写，91

ImageMapEditor 类，194

为 ValidatorControl 类重写，107

MouseMove 事件处理程序

Page 类，89

ImageMapEditor 类，193

OnLoad() 方法

MouseUp 事件处理程序

ImageButton 控件，150

ImageMapEditor 类，194

Label 控件，117

MoveNext() 方法

为 ImageMagnifier 类重写，150

GenericEnumerator 类，38

为 ValidatorControl 类重写，117

IDictionaryEnumerator 接口，38

OnTargetPreRender() 方法

IEnumerator 接口，36

ValidatorControl 类，117

OnUnLoad() 方法

■**N**

为 GlobalizablePage 类重写，92

name 属性

Page 类，92

<data> 元素，93

OnVoteCast() 方法

<meta> 元素，270

XmlPoll 控件，236

Name 属性

Open() 方法

ValidationPropertyAttribute 类，112

SqlConnection 类，82

NegativeNumericValidator 类

Output 方法

演示验证控件，139

HtmlTextWriter 类，209

新闻联合。*参见* 内容联合

OutputStream 属性



NextButton 事件处理程序

HttpResponse 类，163

DataNavigator 类，60

NoiseWords 属性

■**P**

SearchParser 类，279

Page 类，102

None 值

Chart 类继承自，164

PhraseMatch 枚举，278

DirectorySeparatorChar 属性，150

NumberFormat 属性

FindControl() 方法，112

CultureInfo 类，125，141

GetPostBackEventReference() 方法，

NumericUpDown Windows 控件

186，210

与 Spinner 控件比较，13

GlobalizablePage 类继承自，89

IsClientScriptBlockRegistered() 方法，

■**O**

14，25，119

面向对象编程

IsValid 属性，102，108，215

继承，34

MapPath() 方法，150

多态，34

OnInit() 方法，89，91

OleDbCommand 类

OnUnLoad() 方法，92

CommandText 属性，205

RegisterClientScriptBlock() 方法，14，

CommandType 属性，205

25，119

Connection 属性，205

RegisterStartupScript() 方法，25，81

■索引

**311**

Request 属性，89

接口，34

System.Web.UI 命名空间，24，89，150，

面向对象编程，34

164，210

PositiveNumericValidator 类

用于 Chart 控件，162

演示验证控件，139

Validators 属性，108

PostedFile 属性

Paint 事件处理程序

HtmlInputFile 类，77

PictureBox 控件，194

PrepareChangeArgument() 函数

Parameters 属性

验证控件 JavaScript 函数，

OleDbCommand 类，205

SqlCommand 类，82

PrepareKeyPressArgument() 函数

ParseQuery() 方法

验证控件 JavaScript 函数，

SearchParser 类，284

Password 属性

PrepareSender() 函数

FileUploader 用户控件，74

验证控件 JavaScript 函数，

Path 类

InvalidPathChars 字段，73

PreviousButton 事件处理程序

System.IO 命名空间，73

DataNavigator 类，59

PathForFile 属性

ProcessOriginalImage() 方法

FileUploader 用户控件，73

ImageMagnifier 类，152

Percent 属性

ProductID 属性

SearchHit 类，276

LastReview 控件，208

PhraseMatch 枚举

ReviewerDB 类，204

实现搜索器控件，278

PropertyDescriptor 类

InlineQuotes 值，278

GetValue() 方法，112

None 值，278

System.ComponentModel 命名空间，

SinglePhrase 值，278

PhraseMatch 属性

SearchParser 类，279

■**Q**

PictureBox 控件

查询解析

ContextMenu 属性，192

搜索引擎控件，264

设计时 Windows 窗体，192

搜索器控件

Invalidate() 方法，194

SearchParser 类，278

Paint 事件处理程序，194

Question 属性

System.Windows.Forms 命名空间，191

<Poll> 元素，224

Pie 值

ChartTypeValue 枚举，167

■**R**

<Poll> 元素

RadioButtonList 控件

Question 属性，224

ApplyStyle() 方法，233

XmlPoll.xsd 架构文件，224

DataBind() 方法，233

PollBase 类

DataTextField 属性，232

继承自 Control 类，227

DataValueField 属性，232

LoadXml() 方法，229

System.Web.UI.WebControls 命名空间，

XmlFile 属性，228

<PollChoice> 元素

RaisePostBackEvent() 方法

Text 属性，224

IPostBackEventHandler 接口，181，

Value 属性，224

187，211

Votes 属性，224

LastReview 控件，211

XmlPoll.xsd 架构文件，224

Rank 属性

<Polls> 元素

SearchHit 类，276

XmlPoll.xsd 架构文件，224

RankPage() 方法

多态

SearchParser 类，288

与继承比较，34

Read() 方法

描述，34

FileStream 类，78

GetEnumerator() 方法，36

Rectangle 结构

IEnumerable 接口，36

System.Drawing 命名空间，157

**312**

■索引

Regex 类

实现，203

IsMatch() 方法，75

Average 类，213

System.Text.RegularExpressions

LastReview 控件，208

命名空间，75，270

LastReview 控件，208

RegexOptions 枚举

局限性，219

ExplicitCapture 值，75

使用原因，201

System.Text.RegularExpressions

ReviewerForm 用户控件，215

命名空间，75，270

SqlCommand 类，205

Regions 属性

存储过程

ImageMapEditor 类，193

spGetLastReview 存储过程，

RegisterClientScriptBlock() 方法

Page 类，14，25，119

spGetReviews 存储过程，204

RegisterStartupScript() 方法

spInsertReview 存储过程，204

Page 类，25，81

System.Data 命名空间，202

正则表达式

System.Data.OleDb 命名空间，202

描述，26

技术，201

EMAILPATTERN 常量，74

ReviewerDB 类



提取语言首选项，

ConnectionString 属性，204

GetAverage 属性，213

HtmlMetaTagIndexer 类，270

GetLastReview 属性，209

JavaScript，26，139

InsertReview() 方法，205，215

<meta> 元素，270

ProductID 属性，204

System.Text.RegularExpressions

ReviewerForm 控件

命名空间，69

编码为用户控件的原因，2

验证控件，103

ReviewerForm 用户控件

AlphaValidator 类，139

描述，215

CurrencyValidator 类，139

Rows 属性

Remove() 方法

DataTable 类，56

RssItemCollection 类，250

HtmlTable 类，57

Render() 方法

ListBox 控件，292

Average 类，213

Table 类，232

为 Spinner 类重写，24

RowSpan 属性

WebControl 类，24

TableCell 类，22

RenderAllReviews() 方法

RSS

LastReview 控件，209

0.91 规范，246

RenderLastReview() 方法

使用优势，246

LastReview 控件，209

<channel> 元素，246

RenderScripts() 方法

内容联合，245

ValidatorControl 类，118

RSS 文件示例，247

ReportErrorMessage() 方法

简介，245

FileUploader 用户控件，81

<item> 元素，246

Request 属性

RSS 内容联合查看器

Page 类，89

ASP.NET 组件工具包，245

Reset() 方法

数据对象，248

GenericEnumerator 类，38

RssChannel 类，249

IEnumerator 接口，36

RssImage 类，250

ResourceManager 类

RssItem 类，250

System.Resources 命名空间，

RssItemCollection 类，250

RssReader 类，251

ResourcesManager 类

设计，248

GetString 方法，95

为 RSS 0.91 开发，246

Reviewer 控件，201

扩展，259

演示，216

订阅源列表类，248

测试控件，217

RssFeedItem 类，253

设计，202

RssFeedItemCollection 类，253

扩展，219

RssFeedListReader 类，254

■索引

**313**

实现，249

查询解析，264

使用 DataList 控件，255

使用原因，263

局限性，258

搜索器控件，262

RssReader 类，248

演示，292

场景，245

Search() 方法

技术，246

SearchParser 类，281

RssChannel 类

search.aspx 网页

实现，249

DataList 控件，293

RssFeedItem 类，253

演示搜索器控件，292

RssFeedItemCollection 类，253

FlowLayout 模式，292

派生自 CollectionBase 类，253

IndexFileUtility 类，293

RssFeedListReader 类，254

ListBox 控件，292

派生自 Component 类，254

SearchParser 类，293

GetFeedList() 方法，254

搜索器控件

RssImage 类

演示，292

实现，250

search.aspx 网页，292

RssItem 类

设计，265

实现，250

实现

RssItemCollection 类，250

PhraseMatch 枚举，278

Add() 方法，250

SearchHit 类，276

派生自 CollectionBase 类，250

SearchParser 类，278

Remove() 方法，250

SearchType 枚举，277

RssReader 类，248，251

搜索引擎控件，262

派生自 Component 类，248

SearchHit 类

GetChannel() 方法，251

实现搜索器控件，276

继承自 IndexEntry 类，276

■**S**

Percent 属性，276

Save 枚举

Rank 属性，276

FileUploader 用户控件，70

SearchIndexer 类

ToDB 值，78

派生自 Component 类，272

ToFile 值，77

实现索引器控件，272

ViaEmail 值，78

index.aspx 网页，289

Save() 方法

IndexSite() 方法，274

Bitmap 类，162，169

IndexUrl() 方法，272

IndexFileUtility 类，275

IndexUrls() 方法，274

SaveAs() 方法

UpdateIndex() 方法，275

HttpPostedFile 类，77

SearchParser 类

SaveButton 事件处理程序

CanonicalizeWords() 方法，286

DataNavigator 控件，60

派生自 Component 类，278

SaveToDB() 方法

FilterCharacters() 方法，282

FileUploader 用户控件，81

GetKeywordsForPage() 方法，288

SaveXml() 方法

实现搜索器控件，278

XmlPoll 控件，234

IndexEntryCollection 属性，280

MatchTerms() 方法，287

可滚动的 DataSet 控件

NoiseWords 属性，279

DataNavigator 控件，51

搜索引擎控件，261

ParseQuery() 方法，284

搜索方法，261

PhraseMatch 属性，279

演示，289

查询解析，278

设计，265

RankPage() 方法，288

扩展，296

Search() 方法，281

索引器控件，262

search.aspx 网页，293

演示，289



SearchType 属性，279

<meta> 元素，264

SpaceChars 属性，279

限制，295

StripChars 属性，279

<meta> 元素，262

TreatSingleCharAsNoise 属性，

索引器控件，264

**314**

■索引

SearchType 枚举

Decrement() 方法，24

实现搜索器控件，277

实现 INamingContainer

MatchAdvanced 值，278

接口，17

MatchAll 值，278

实现 Spinner 控件，17

MatchAny 值，278

Increment 属性，19

SearchType 属性

Render() 方法，24

SearchParser 类，279

Spinner 控件，13

Select() 方法

ASP.NET 组件工具包，13

DataTable 类，235

与 NumericUpDown Windows 控件比较

SelectedCulture 属性

控件，13

GlobalizablePage 类，90

跨浏览器兼容性，13

Send() 方法

检测浏览器，22

SmtpMail 类，75，83

设计，15

SendAnEmail() 方法

扩展，31

FileUploader 用户控件，83

实现，17

Serializable 属性

Spinner 类，17

添加到 IndexEntry 类，267

SpinnerAlign 枚举，17

添加到 IndexEntryCollection 类，268

ValueAlign 枚举，17

ServerName 属性

JavaScript，14

FileUploader 用户控件，73

Decrement() JavaScript 方法，28

SetAttribute() 方法

Increment() JavaScript 方法，23，28

IAttributeAccessor 接口，117

按键事件处理程序，26

SetDataTableValues() 方法

SpinnerChanged() JavaScript 方法，

DataNavigator 类，54

shape 属性

限制，31

<area> 元素，180

使用原因，13

ShowZoomImage() 方法

渲染 JavaScript 语句，25

ImageMagnifier 类，153

使用 System.Reflection 命名空间，14

SinglePhrase 值

使用 Unicode，15

PhraseMatch 枚举，278

ChrW() 方法，23

单例模式

SpinnerAlign 枚举

实现，94–95

实现 Spinner 控件，17

SMTP

SpinnerChanged() JavaScript 方法，28

安装，68

spInsertReview 存储过程，204

介绍，68

Split() 方法

SmtpMail 类

String 类，284

Send() 方法，75，83

SqlCommand 类

SmtpServer 属性，83

Dispose() 方法，82

System.Web.Mail 命名空间，68

ExecuteNonQuery() 方法，82

SMTPSERVER 常量

Parameters 属性，82

FileUploader 用户控件，71

System.Data.SqlClient 命名空间，82

SmtpServer 属性

在 Reviewer 控件中使用，205

SmtpMail 类，83

SqlConnection 类

SortedList 类

Close() 方法，82

实现 ICollection 接口，35

Dispose() 方法，82

System.Collections 命名空间，35

Open() 方法，82

SpaceChars 属性

System.Data.SqlClient 命名空间，82

SearchParser 类，279

SqlParameterCollection 类

spGetLastReview 存储过程，203

Add() 方法，82

spGetReviews 存储过程，204

SR 模式

Spinner 类

实现单例模式，94

AddAttributesToRender() 方法，24

src 属性

添加 Bindable、Category 和

<img> 元素，180

DefaultValue 属性，19

Src 属性

添加 ToolboxData 属性，18

HtmlImage 类，185

ButtonAlign 属性，21–22

启动脚本，16

■索引

**315**

状态，在 Internet 上维护，52

System 命名空间

存储过程

Reviewer 控件

Convert 类，154

spGetLastReview 存储过程，203

EventArgs 类，226

spGetReviews 存储过程，204

System.Collections 命名空间

spInsertReview 存储过程，204

ArrayList 类，35

与 GETDATE() 函数一起使用，204

CollectionBase 类，250，268

Straw Poll 控件

IDictionaryEnumerator 接口，36

添加新投票，234

IEnumerable 接口，35

演示，240

IEnumerator 接口，36

设计，222

IList 接口，83

滥用预防，222

SortedList 类，35

组件分离，222

System.Collections.Specialized 命名空间

数据源选择，222

StringCollection 类，264

扩展，243

System.ComponentModel 命名空间

实现，223

CancelEventArgs 类，61

VoteEventArgs 类，226

Component 类，248，266

XML 模式，223

EditorAttribute 类，181

XmlPollResult 类，237

ITypeResolutionService 接口，113

限制，242

PropertyDescriptor 类，112

处理投票提交，233

TypeDescriptor 类，112

使用原因，221

System.Data 命名空间

技术，221

DataColumn 类，170

与 DataSet 类一起使用，227

DataRowCollection 类，56

XmlPoll 控件

DataSet 类，161，202，227



System.Data.OleDb 命名空间

创建子控件，231

OleDbCommand 类，202

实现，230

OleDbConnection 类，202

XmlPollResult 控件，225

OleDbDataAdapter 类，202

实现，237

OleDbParameter 类，173

String 类

System.Data.SqlClient 命名空间

GetHashCode() 方法，233

SqlCommand 类，82

LastIndexOf() 方法，78

SqlConnection 类，82

Split() 方法，284

System.Drawing 命名空间

Substring() 方法，79

Bitmap 类，157, 162

TrimEnd() 方法，76

GDI+，149

String 对象

Graphics 类，157, 166

JavaScript，128

Image 类，151

StringBuilder 类

Image.GetThumbnailImageAbort

Append() 方法，81

委托，151

System.Text 命名空间，81

为 ImageMagnifier 类导入，149

StringCollection 类

Rectangle 结构，157

Contains() 方法，264

TextureBrush 类，157

System.Collections.Specialized

System.Drawing.Design 命名空间

命名空间，264

UITypeEditor 类，180

StripChars 属性

UITypeEditorEditStyle 枚举，

SearchParser 类，279

Subject 属性

System.Globalization 命名空间

MailMessage 类，83

CultureInfo 类，89, 102

提交语句，16

System.IO 命名空间

Substring() 方法

File 类，79

String 类，79

FileShare 枚举，228

SupportedCulture 属性

FileStream 类，69, 228

GlobalizablePage 类，91

Path 类，73

同步文件读取

System.Reflection 命名空间

FileStream 类，69

Assembly 类，15

SyncLock 关键字，79, 83, 229

在 Spinner 控件中使用，14

**316**

■索引

System.Resources 命名空间

Table 类，231

ResourceManager 类，93

TableCell 类，22, 232

System.Runtime.Serialization.Formatters.

TableRow 类，232

Binary 命名空间

TableRowCollection 类，232

BinaryFormatter 类，275

System.Windows.Forms 命名空间

System.Text 命名空间

Button 控件，191

StringBuilder 类，81

ContextMenu 控件，191

System.Text.RegularExpressions 命名空间

Label 控件，191

实现 FileUploader 用户控件，

PictureBox 控件，191

Match 类，271

■**T**

Regex 类，75, 270

Table 类

RegexOptions 枚举，75, 270

ApplyStyle() 方法，231

System.Threading 命名空间

Rows 属性，232

Monitor 类，80

System.Web.UI.WebControls 命名空间，

Thread 类，92

System.Web 命名空间

TableCell 类

HttpPostedFile 类，77

Attributes 属性，22

HttpRequest 类，89

ColumnSpan 属性，238

HttpResponse 类，163

RowSpan 属性，22

System.Web.Caching 命名空间

System.Web.UI.WebControls 命名空间，

CacheDependency 类，229

22, 232

System.Web.Mail 命名空间

TableRow 类

MailMessage 类，83

ApplyStyle() 方法，233

SmtpMail 类，68

System.Web.UI.WebControls 命名空间，

System.Web.UI 命名空间

AttributeCollection 类，21, 59, 112

TableRowCollection 类

Control 基类，181

System.Web.UI.WebControls 命名空间，

Control 类，227

ControlCollection 类，20, 231

Tables 属性

IAttributeAccessor 接口，105

DataSet 类，56, 232

ImageClickEventArgs 类，149

TempPath 属性

为可全球化页面控件导入，

ImageMagnifier 类，150

Text 属性

INamingContainer 接口，17

<PollChoice> 元素，224

IValidator 接口，102

Text 属性

Page 类，24, 89, 102, 150, 162, 164, 210

Label 控件，43, 109, 232

ValidationPropertyAttribute 类，112

TextInfo 属性

System.Web.UI.Design 命名空间

CultureInfo 类，125

ImageUrlEditor 类，45

TextureBrush 类

System.Web.UI.HtmlControls 命名空间

Dispose() 方法，157

HtmlGenericControl 类，185

System.Drawing 命名空间，157

HtmlImage 类，183

Thread 类

HtmlInputFile 类，77

CurrentCulture 属性，92

HtmlTable 类，40, 55–56

CurrentThread 属性，92

HtmlTableCell 类，43, 56

CurrentUICulture 属性，92

HtmlTableRow 类，56

System.Threading 命名空间，92

HtmlTableRowCollection 类，57

Title 属性

System.Web.UI.WebControls 命名空间

Chart 类，164

Button 控件，59, 70, 233

To 属性

Calendar 控件，96

MailMessage 类，83

DataList 控件，255, 289

ToDB 值

Image 控件，239

Save 枚举，78

ImageButton 控件，149

ToFile 值

Label 控件，43, 107, 232

Save 枚举，77

ListBox 控件，292

ToInt32() 方法

RadioButtonList 控件，232

Convert 类，154

■索引

**317**

ToolboxData 属性



ValidateOnChange() 函数

添加到 Spinner 类，18

验证控件 JavaScript 函数，131

Average 类，213

ValidateOnKeyPress() 函数

实现 DataNavigator 控件，53

验证控件 JavaScript 函数，

Toolkit。*参见* ASP.NET Component Toolkit

ToString() 方法

验证控件，101

ImageMapProperties 类，184

构建测试表单，142

TreatSingleCharAsNoise 属性

跨浏览器兼容性，102

SearchParser 类，280

演示，136

TrimEnd() 方法

AlphaValidator 类，138

String 类，76

CurrencyValidator 类，139

Type 类

IntegerValidator 类，136

GetProperties，123

NegativeNumericValidator 类，139

TypeConverter 特性

PositiveNumericValidator 类，139

添加到 ValidatorControl 类，110

设计，103

ValidatorTypeConverter 类继承

客户端事件处理，104

自，112

扩展，144

TypeDescriptor 类，112

实现，105

TypeName 属性

BaseValidationProvider 类，106

ValidatorControl 类，114

IValidationProvider 接口，102，105

验证 JavaScript 库，126

■**U**

ValidatorControl 类，107

UIImageMapEditor 类

ValidatorTypeConverter 类，112

EditValue() 方法，190

实现 IValidator 接口，102

GetEditStyle() 方法，189

JavaScript，101，104

UITypeEditor 类

验证库，126

EditValue() 方法，181，189

PrepareChangeArgument() 函数，

GetEditStyle() 方法，181

System.Drawing.Design 命名空间，

PrepareKeyPressArgument() 函数，

UITypeEditorEditStyle 枚举

PrepareSender() 函数，133

System.Drawing.Design 命名空间，181

ValidateOnChange() 函数，131

Unicode

ValidateOnKeyPress() 函数，132

在 Spinner 控件中使用，15

限制，144

ChrW() 方法，23

NumberFormat 函数，126

UpdateIndex() 方法

使用原因，102

SearchIndexer 类，275

正则表达式，103

UploadAction 枚举

测试，142

FileUploader 用户控件，77

ValidationPropertyAttribute 类，105

usemap 属性

ValidationPropertyAttribute 类

<img> 元素，180

Name 属性，112

用户控件

System.Web.UI 命名空间，112

与自定义控件比较，1–2

验证控件，105

FileUploader 用户控件，67，69

ValidatorControl 类

UserLanguages 属性

AddAttributesToRender() 方法，116

HttpRequest 类，89，91

添加 TypeConverter 特性，110

UserName 属性

AssemblyName 属性，114

FileUploader 用户控件，74

ControlToValidate 属性，110

Culture 属性，115

■**V**

CultureAware 属性，115

Validate() 方法

Display 属性，116

AlphaValidator 类，138

DumpProperties() 方法，122

CurrencyValidator 类，140

ErrorMessage 属性，109

IntegerValidator 类，136

GetControlToValidate() 方法，111

IValidationProvider 接口，105，109

GetControlValue() 方法，112

IValidator 接口，108

GetValidator() 方法，109

ValidatorControl 类，109

实现 IValidator 接口，107

**318**

■索引

实现验证控件，107

WebControl 类

继承自 Label 控件，107

AddAttributesToRender() 方法，24

InitializeScripts() 方法，118

ApplyStyle() 方法，231

IsValid 属性，109

Average 类继承自，213

JavaScript，118

ChildControlsCreated 属性，20，60

OnInit() 方法，107

CreateChildControls() 方法，39

OnLoad() 方法，117

EnsureChildControls() 方法，24

OnTargetPreRender() 方法，117

FindControl() 方法，26

RenderScripts() 方法，118

LastReview 控件继承自，208

TypeName 属性，114

Render() 方法，24，213

Validate() 方法，109

Width 属性

Validators 属性

Chart 类，164

Page 类，108

Image 控件，239

ValidatorTypeConverter 类

Windows Forms

实现验证控件，112

设计时 Windows Form，191

TypeConverter 特性继承自，112

Value 特性

■**X**

<PollChoice> 元素，224

XML 架构

Value 属性

实现 Straw Poll 控件，223

IDictionaryEnumerator 接口，38

XmlPoll.xsd 架构文件，223

OleDbParameter 类，205

XmlDocument 类

<value> 元素，93

GetElementsByTagName() 方法，251

ValueAlign 枚举

XmlFile 属性

实现 Spinner 控件，17

PollBase 类，228

ViaEmail 值

XmlPoll 控件

Save 枚举，78

AddVote() 方法，234

视图状态，5

Button.Click 事件处理程序，233

获取和设置值，5

创建子控件，231

序列化器，5

实现，225，230

ViewState 集合

实现 INamingContainer 接口，230

ImageMagnifier 类，150

LoadXml() 方法，231

将计算出的坐标保存到

OnVoteCast() 方法，236

ViewState，156

SaveXml() 方法，234

Visual Basic .NET

测试，240

与 C# 比较，137

VoteCast 事件，230

Visual Studio .NET

XmlPoll.xsd 架构文件

向工具箱添加项，9

实现 Straw Poll 控件，223

嵌入资源文件，9

<Poll> 元素，224

IDE，选择，8

<PollChoice> 元素，224

VoteCast 事件

<Polls> 元素，224

XmlPoll 控件，230

VoteEventArgs 类

XmlPollResult 控件

Apress.Toolkit 命名空间，226

ImageSrc 属性，237

派生自 EventArgs 类，226

实现，225

实现 Straw Poll 控件，226

实现 Straw Poll 控件，237

Votes 特性

LoadXml() 方法，238

<PollChoice> 元素，224

XmlPollResults 控件

显示结果，241

■**W**

XSD 架构。*参见* XML 架构

Web Matrix

使用 Reviewer 控件，218

■**Z**

Web 门户

Zero 字段

内容联合的问题，245

IntPtr 结构，151

