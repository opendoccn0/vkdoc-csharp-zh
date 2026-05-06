# 排版后的文档

`Aj`lkejp=``naoo$jap*p_l6++hk_]hdkop+`

> `evP]hgPk@]p]Oanre_ao%7`

`?d]jjahB]_pknu8E>POCajane_:_b9`

`jas?d]jjahB]_pknu8E>POCajane_:$^(a]%7`

`_b*Klaj$%7`

`E>POCajane__9_b*?na]pa?d]jjah$%7`

`Iaoo]caiocPkOaj`9`

`Iaoo]ca*?na]paIaoo]ca$Iaoo]caRanoekj*@ab]qhp(`

`&(`

`PaopIaoo]ca)sehhcapopnellà%7`

`Iaoo]canaolkjoaIoc9_*Cap$iocPkOaj`%7`

`TihNa]àntn9naolkjoaIoc*CapNa]àn=p>kù?kjpajpo$%7`

`tn*IkraPk?kjpajp$%7`

`?kjokha*SnepaHeja$tn*Na]`KqpanTih$%%7`

`_b*?hkoa$%7`

**282**

第 8 章 在 BizTalk 中使用 ADO.NET 数据服务

`?kjokha*Na]`$%7`

`y`

`y`

`WOanre_a?kjpn]_pY`

`lq^he_ejpanb]_aE>POCajane_`

`w`

`WKlan]pekj?kjpn]_p$=_pekj9&(Nalhu=_pekj9&%Y`

`Iaoo]caCap$Iaoo]caioc%7`

`y`

`y`

编译此代码的另一种方法是导入一个预定义的 BizTalk 应用程序，其中包含所有必需的程序集和端口。接下来是一个导入 BizTalk MSI 的练习。

## **练习 8-4：安装 BizTalk 服务应用程序**

本练习的目标是安装一个名为 `BizTalkDS` 的新应用程序，该应用程序包含前面练习中讨论的所有功能。

**1.** 通过打开 BizTalk 管理控制台，右键单击“应用程序”节点，然后选择“导入”>“MSI 文件”来导入 BizTalk 应用程序 MSI。在“导入 MSI 向导”中，浏览到 MSI 文件位置

> `evP]hgOkhqpekjoXEjop]hh]pekjoX?]hh]^ha@]p]Oanre_aX>evP]hgSepd@O*ioeANDCLICK/+`

并在向导的其余屏幕中继续操作。

**2.** 注意，一个名为 `BizTalkDS` 的新应用程序将出现在 BizTalk 管理控制台的“应用程序”节点中。通过右键单击该应用程序并选择“启动”来启动它。

**3.** 通过从以下位置复制配置，将行为扩展元素绑定添加到 `i]_deja*_kjbec`

> `evP]hgOkhqpekjoXEjop]hh]pekjoX?]hh]^ha@]p]Oanre_aX?kjbecBknI]_deja*_kjbec`

到 `i]_deja*_kjbec` 中，如前面的演练所述。

**4.** 执行控制台应用程序 `>evP]hgPk@O?heajp*ata` 以返回您的 Atlantic 客户的 Atom 源

方法是导航到 `>evP]hgOkhqpekjoXEjop]hh]pekjoX?]hh]^ha@]p]Oanre_a` 并双击

`>evP]hgPk@O?heajp*ata`。

## **总结**

微软的企业级产品目前正在进行改造，以使其与 .NET 3.5 及更高版本保持一致。BizTalk Server 的新版本，即 BizTalk Server 2009，将提供在 SOA 环境中工作的附加功能，其中包括前面展示的 SQL 和 Oracle WCF 适配器。它将支持在 Visual Studio 2008 SP1 中直接使用 `sa^Dppl>ejèjc`，从而无需创建自定义 WCF 行为即可更轻松地使用数据服务。然而，即使是新版本的 BizTalk，在可查询的 RESTful 服务方面仍有很长的路要走，并且将不支持数据服务。BizTalk

第 8 章 在 BizTalk 中使用 ADO.NET 数据服务

**283**

Server 2009 将是其最后一代产品，为微软代号为 Oslo 的新战略铺平道路。在撰写本文时，这种新方法在微软内部仍处于保密状态。已知的是，这一战略方法不仅涉及 BizTalk，还涉及 .NET 4.0、System Center 和 Visual Studio 套件。该方法的关键组成部分是重新引入统一建模语言 (UML)。这将通过为业务分析提供简单的基于 EDM 的建模工具（这些工具随后可转换为代码），在一定程度上弥合 IT 与业务之间的差距。ADO.NET 数据服务将在该方法中发挥关键作用，因为它将有助于确定实体如何从该建模基础中呈现，以及如何从云中激活它们。能够查询实体，无论它们位于何处或基于什么构建，这正是微软希望达到的目标。

第 4 部分

ADO.NET 数据服务的未来

**ADO.NET 数据服务的旅程已接近尾声。我们已经展示了如何使用这项技术来连接一系列广泛的产品，包括 Silverlight、AJAX、Popfly 和 BizTalk。**

**那么 ADO.NET 数据服务的未来是什么？它的未来在于一种正在缓慢兴起的技术，即云计算。云计算跨越了 20 年的桌面和服务器编程历史，一直追溯到核心处理的集中化。这不应与大型机编程混淆，因为它远不止是为每个公司配备一台强大的服务器。云计算更符合分布式计算的概念，即硬件和软件分布在多个存储空间和大量的处理能力之上，从而具有处理不断增长负载的灵活性。这将吸引企业 IT 主管，因为通过有效地将公司部分运营活动外包，可以降低员工成本。云计算的梦想还将通过开放市场，使较小的软件公司能够与较大的公司竞争。微软已通过在关键位置建立数据中心对此方法进行了大量投资，通过这些数据中心，微软将以 SQL Server 数据服务的形式提供业务流程管理软件服务和数据即服务。**

**云计算还需要一种新的思维方式来思考用户如何与他们的桌面交互。富互联网应用程序 (RIA)，例如 Silverlight 和 AJAX 解决方案，将提供桌面应用程序的功能，但将在云中运行。我们将看到 ADO.NET 数据服务和其他 WCF 服务在 RIA 和云之间提供一个薄层。ADO.NET 数据服务框架也将被添加到需要可查询 RESTful 层的技术中。一个例子是 Windows Live Hotmail 照片 API；在接下来的几个月里，它预计将出现在 SQL Server 数据服务之上。**

**在撰写本文时，ADO.NET 数据服务的下一个版本正在规划中。它将与实体框架 V2.0、WCF 4 和 .NET Framework 保持一致。它还将提供离线功能，使开发人员能够离线访问数据服务。总而言之，微软将继续投资于 ADO.NET 数据服务，因为它在云计算战略中具有重要地位。**

第 9 章

结论

**T** 最后一章总结了本书涵盖的领域以及 ADO.NET 数据服务的发展方向。ADO.NET 数据服务框架是一项关键的使能技术，是微软云计算战略的一部分。它涉及许多新兴技术，例如微软的云计算平台、SQL Server 数据服务、Oslo 和实体框架 V2.0。然后，我们描述了这些新领域中的每一个，以及它们与 ADO.NET 数据服务的关系。最后，我们以 ADO.NET 数据服务下一个版本（代号 Astoria vNext）中预期的增强功能来结束本书。

## **我们现在在哪里？**

ADO.NET 数据服务是一项新技术，是 .NET Framework 3.5 Service Pack 1 的一部分，支持将数据模型作为一组可查询的 REST URI 端点公开。ADO.NET 数据服务通过 HTTP 公开由实体数据模型 (EDM) 表示的数据。可以通过一层映射到 HTTP 动词（即，创建 = POST，读取 = GET，更新 = PUT，删除 = DELETE）的薄操作层与这些数据进行交互。遵循 RESTful 服务的核心原则，由数据服务公开的实体是可寻址的端点，这意味着仅使用 URL 就可以导航实体及其关系。ADO.NET



