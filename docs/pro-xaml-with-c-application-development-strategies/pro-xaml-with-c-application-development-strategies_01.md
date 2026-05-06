# 精通 XAML 与 C#：从设计到部署——涵盖 WPF、Windows 商店和 Windows Phone

巴迪·詹姆斯（Buddy James）与洛里·拉隆德（Lori Lalonde）

作者在本书中提及的任何源代码或其他补充材料，读者均可访问 [`www.apress.com`](http://www.apress.com/) 获取。如需了解如何查找本书源代码的详细信息，请访问 [`www.apress.com/source-code/`](http://www.apress.com/source-code/)。

ISBN 978-1-4302-6776-8  
电子书 ISBN 978-1-4302-6775-1  
DOI 10.1007/978-1-4302-6775-1

© 2015 年，Apress 出版社

《精通 XAML 与 C#：从设计到部署——涵盖 WPF、Windows 商店和 Windows Phone》

常务董事：韦尔莫德·斯帕尔（Welmoed Spahr）  
首席编辑：格温南·斯皮林（Gwenan Spearing）  
开发编辑：加里·施瓦茨（Gary Schwartz）  
技术审校：法比奥·克劳迪奥·费拉基亚蒂（Fabio Claudio Ferracchiati）  
编辑委员会：史蒂夫·安格林（Steve Anglin）、马克·贝克纳（Mark Beckner）、加里·康奈尔（Gary Cornell）、路易丝·科里根（Louise Corrigan）、吉姆·德沃尔夫（Jim DeWolf）、乔纳森·根尼克（Jonathan Gennick）、罗伯特·哈钦森（Robert Hutchinson）、米歇尔·洛曼（Michelle Lowman）、詹姆斯·马卡姆（James Markham）、苏珊·麦克德莫特（Susan McDermott）、马修·穆迪（Matthew Moodie）、杰弗里·佩珀（Jeffrey Pepper）、道格拉斯·庞迪克（Douglas Pundick）、本·雷诺-克拉克（Ben Renow-Clarke）、格温南·斯皮林（Gwenan Spearing）、马特·韦德（Matt Wade）、史蒂夫·韦斯（Steve Weiss）  
协调编辑：梅丽莎·马尔多纳多（Melissa Maldonado）  
文字编辑：金·温普塞特（Kim Wimpsett）  
排版：SPI Global  
索引编制：SPI Global  
插图制作：SPI Global

如需了解翻译相关信息，请发送电子邮件至 `rights@apress.com`，或访问 [`www.apress.com`](http://www.apress.com/)。Apress 及 friends of ED 图书可批量购买，用于学术、企业或促销用途。大多数图书也提供电子书版本和许可证。更多信息，请参阅我们的特殊批量销售–电子书许可网页：[`www.apress.com/bulk-sales`](http://www.apress.com/bulk-sales)。

本作品受版权保护。出版商保留所有权利，涉及材料的全部或部分内容，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理形式的复制，以及传输或信息存储与检索、电子改编、计算机软件，或现在已知或以后开发的类似或不同方法的权利。与评论或学术分析相关的简短摘录，或专门为在计算机系统上输入和执行而提供的材料（仅供购买者独家使用）不受此法律限制。复制本出版物或其部分内容，仅允许在出版商所在地现行版权法的规定下进行，且必须始终获得 Springer 的许可。使用许可可通过 Copyright Clearance Center 的 RightsLink 获取。违反行为将根据相应版权法受到起诉。

本书中可能出现商标名称、标识和图像。我们并非在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，并无意侵犯商标。本出版物中使用的商品名称、商标、服务标志及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的看法表达。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。

本书通过 Springer Science+Business Media New York（地址：233 Spring Street, 6th Floor, New York, NY 10013）在全球图书贸易中发行。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

## 引言

我开始使用 WinForms 和 ASP.NET 在 .NET 中开发应用程序。WinForms 相比 Visual Basic 6 有了巨大改进。ASP.NET WebForms 引入了一种类似于 WinForms 的、以表单为中心、事件驱动的用户界面模型。一个主要区别在于用户界面的定义方式。

Visual Studio 为这两种技术都提供了所见即所得的设计支持。关键区别在于，WinForms 用户界面是用过程式 C# 表示的，而 ASP.NET WebForms 则是用声明式 HTML 构建的。我一直很喜欢 HTML 的表现力。尽管我更喜欢为 Web 开发用户界面，但桌面应用程序似乎提供了更强大的功能。我喜欢能够完全访问计算机的资源。

微软随 .NET Framework 3.0 发布了 WPF。我承认，这对我来说有一个过渡期。WPF 有点令人生畏。我必须以完全不同的方式来思考问题。我学到的经验教训超越了新的控件和事件。当我学习数据绑定时，我开始了解模型-视图-视图模型设计模式，也称为 MVVM。

当微软发布 Windows 8 和 Windows Phone 8 时，我欣喜地得知 XAML 是可选语言之一。微软还引入了 Windows 运行时库，也称为 WinRT。WinRT 提供了支持平板电脑和手机等新设备的 API。随着 Windows 8.1 和 Windows Phone 8.1 的发布，创建通用应用程序项目的能力使开发人员能够创建在两个平台之间共享公共代码、资源和 XAML 用户界面的 Windows 商店和 Windows Phone 应用程序。

Windows 10 中的通用应用程序开发体验得到了改进，允许您创建一个可同时部署到 Windows 商店和 Windows Phone 设备的项目。无论您是为台式机、平板电脑还是手机进行开发，都可以使用 XAML 来设计用户体验。

——巴迪·詹姆斯

## 本书涵盖内容

本书的写作有两个目标。首先，我们希望涵盖基于 XAML 的用户界面技术。第二个目标是介绍当今企业中使用的一些常见软件开发实践和设计模式。我们还将介绍一些可用于辅助您工作的开发工具和库。

