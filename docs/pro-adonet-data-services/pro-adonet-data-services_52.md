# 排版后的文本

右键单击程序集，然后选择“属性”。通过高亮文本、右键单击并选择“复制”来复制公钥令牌。

**5.**

通过打开 Windows 资源管理器并导航到 `!sejèn!XIe_nkokbp*JAPX` 来找到 `i]_deja*_kjbec` 文件。

`Bn]iaskngXr.*,*1,3.3X?KJBECXi]_deja*_kjbec`。打开此文件，并在 `8ouopai*oanre_aIkàh:` 标签内找到 `8^ejèjcAtpajoekjo:`。配置如清单 8-5 所示。`Lq^he_GauPkgaj` 属性需要用上一步复制的公钥令牌覆盖。

**清单 8-5.** *Machine.config 更新*

```
8]``j]ia9dpplRan^>ad]reknpula9=lnaoo*@]p]*Oanre_a£
o*>evP]hg*DpplRan^>ad]rek£
n*DpplRan^Ahaiajp(=lnaoo*@]p]*Oanre_ao*>evP]hg*£
DpplRan^>ad]rekn(Ranoekj9-*,*,*,(?qhpqna9jaqpn£
]h(Lq^he_GauPkgaj9 ***.aà5104_/4,3-],*** +:
```

![Image 76](img/index-282_1.jpg)

**278**

第 8 章 在 BizTalk 中使用 ADO.NET 数据服务

行为扩展现在已准备好添加到之前创建的 BizTalk 发送/接收端口。重新打开发送/接收端口，并导航到 WCF 自定义传输属性对话框的“行为”选项卡。要添加新扩展，请右键单击 `EAj`lkejp>ad]rekn` 并选择“添加扩展”。从列表中高亮显示您之前创建的新行为，如图 8-9 所示，然后单击“确定”。

**图 8-9.** *指定自定义行为*

现在可以输入行为元素属性；出于本演示的目的，设置 `(440VERBAS'%4` 并保留内容类型为空白（默认情况下，这将是 Atom 格式）。要完成配置，您必须在“WCF 自定义传输属性”对话框的“常规”选项卡中输入端点（地址 52）：`dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a*or_+?qopkiano$#=HBGE#%`，这将从您在前几章创建的 Northwind 数据服务中检索 ALFKI 客户。保存发送端口设置并关闭“发送端口属性”对话框。

您现在需要一种测试发送/接收端口的方法。在旧版本的 BizTalk 中，您无法直接调用发送/接收端口而不创建编排。这是因为该端口使用 `Iaoo]ca>kt` 通过端口订阅令牌发送请求和接收响应，而只有编排才有能力订阅这些令牌。在 BizTalk 2006 R2 及更高版本中，此架构已更改，因此您可以创建一个 WCF Net TCP 发送/接收端口，该端口将在发送端口上使用基于内容的路由过滤器（订阅）来接收来自发送/接收端口的响应。如何执行端口的说明如图 8-10 所示。

第 8 章 在 BizTalk 中使用 ADO.NET 数据服务

**279**

客户端应用程序

TCP

TCP 接收/发送

BizTalk 端口

内容

HTTP 动词 = HTTP GET

BizTalk

基于路由

内容类型 = atom/xml

消息框

WCF customBinding

ADO.NET 数据服务

BizTalk 端口

发送/接收

Atom 格式 HTTP

响应

**图 8-10.** *使用控制台应用程序执行数据服务端点*

在接下来的练习中，基于图 8-10 所示的说明，您将从客户端测试应用程序测试该端口。此客户端应用程序将使用 WCF Net TCP 发送/接收端口向 BizTalk 发送请求，该请求将激活与 ADO.NET 数据服务的 WCF `_qopki>ejèjc` 通信。

**练习 8-3：使用控制台应用程序测试数据服务端点**

本练习的目的是展示如何从控制台应用程序测试新的数据服务端点。为此，您需要创建一个使用 WCF Net TCP 操作的新接收位置。

本章中的练习可以在本书附带的代码中找到（您可以从 `dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà` 下载），位于 `>evP]hgOkhqpekjo` 文件夹中。

**创建新的 WCF Net TCP 端口**

**1.**

导航到 BizTalk 管理控制台中的 `BizTalkWithDS` 应用程序。

**2.**



