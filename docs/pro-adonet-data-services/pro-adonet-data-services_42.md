# 第 6 章：数据服务混搭

**227**

```
++>qeh`pdaklpekjheopbkn_qeoejao
bkn$r]ne9,7e8QoanEjlqp?h]oo*_qeoeja?khha_pekj*hajcpd7e''%w _qeoejaKlpekjo'98klpekjr]hqa9#'£
ajrenkjiajp*ao_]laMqkpao$QoanEjlqp£
?h]oo*_qeoeja?khha_pekjWeY*?qeoejaJ]ia%'#:'£
QoanEjlqp?h]oo*_qeoeja?khha_pekjWeY*?qeoejaJ]ia'8+klpekj:7
y
r]njqi9QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?kqjpan7
++=``DPIH
`k_qiajp*capAhaiajp>uÈ$qoanEjlqp>hk_g@er%*ejjanDPIH'9
?epu68OAHA?Pè9#qoanEjlqp[cap?epuBnki@nkl`ksj#:'_epuKlpekjo'
8+OAHA?P:8>N+:'?qeoeja6
8OAHA?Pè9#qoanEjlqp[cap?qeoejaBnki@nkl`ksj#:
'_qeoejaKlpekjo
'8+OAHA?P:8>N+:'
8>QPPKJè9#qoanEjlqp[cap?epu=j`?qeoeja>qppkj#:Ck8+>QPPKJ:8>N+:7
=nn]u*]``$QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?]hh^]_go(bqj_pekj$%w _]hh^]_g$jasQoanEjlqpPskR]hqao$`k_qiajp*capAhaiajp>uÈ
$qoanEjlqp[cap?epuBnki@nkl`ksj%*r]hqa(
`k_qiajp*capAhaiajp>uÈ$qoanEjlqp[cap?qeoejaBnki£
@nkl`ksj%*r]hqa%%7
y%7
QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?kqjpan''7
`k_qiajp*capAhaiajp>uÈ$qoanEjlqp[cap?epu=j`?qeoeja>qppkj%*kj_he_g9£
QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?]hh^]_goW,Y7
y7
bqj_pekjQoanEjlqpPskR]hqao$r]hqa-(r]hqa.%w
pdeo*?epu9r]hqa-7
pdeo*?qeoeja9r]hqa.7
pdeo*pkOpnejc9bqj_pekj$%w
napqnpdeo*?epu'('pdeo*?qeoeja'7
y
y7
bqj_pekj?epuK^fa_p$_epuE@(_epuJ]ia(op]pa%w
pdeo*?epuE@9_epuE@7
pdeo*?epuJ]ia9_epuJ]ia7
pdeo*Op]pa9op]pa7
y7
```

**228**

第 6 章：数据服务混搭

```
bqj_pekj?qeoejaK^fa_p$_qeoejaE@(_qeoejaJ]ia%w
pdeo*?qeoejaE@9_qeoejaE@7
pdeo*?qeoejaJ]ia9_qeoejaJ]ia7
y7
++=hhksiqhpelhaejop]j_ao(a]_dsepdpdaenksj_]hh^]_g6
QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?kqjpan9,7
QoanEjlqp?h]oo*_epu?khha_pekj9jas=nn]u$%7
QoanEjlqp?h]oo*_qeoeja?khha_pekj9jas=nn]u$%7
QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?]hh^]_go9jas=nn]u$%7
```

**3.** 若要在 Visual Studio 中将该块发布到 Popfly，请单击 Popfly 菜单，然后选择“保存到 Popfly”。当 Popfly 项目对话框出现时，输入 `RestaurantRatingUserInput` 作为块的名称，然后单击“接受并发布”，接着点击“确定”。如果系统提示，请选择“打开本地副本”。

在练习 6-5 中，我们将创建混搭并将各个块连接在一起。我们从 Popfly 网站获取了 Yahoo Geocoding 和 Virtual Earth 块。如果这些块在该网站上缺失或日后无法正常运行，我们在编写本书时已将其提取出来，并放置在本章代码的 `Naop]qn]jpN]pejc` 文件夹中，以便您在需要时使用我们所用的块版本。

### 练习 6-5：创建餐厅评级混搭

现在，我们将使用已发布的块来创建混搭：

**1.** 通过导航至 `dppl6++sss*lklbhu*_ki` 打开 Popfly。

**2.** 通过单击“创建混搭”→“混搭”来创建一个混搭。

**3.** 在“我的块和数据”部分中单击 `RestaurantRatingDataServices` 块，并将其拖到设计图面上。

**4.** 在“我的块和数据”部分中单击 `RestaurantRatingUserInput` 块，并将其拖到设计图面上。

**5.** 在 Popfly 网站上搜索 Yahoo Geocoding 块和 Virtual Earth 块。像处理之前的块一样，单击并将它们拖到设计图面上。

#### 连接块

**1.** 单击 `RestaurantRatingUserInput` 块的右侧圆圈，然后单击 `RestaurantRatingDataServices` 块的左侧圆圈，以连接这两个块。

**2.** 单击 `RestaurantRatingDataServices` 上的右侧圆圈，然后单击 Yahoo Geocoding 块的左侧圆圈，以连接这两个块。

![图片 51](img/index-233_1.jpg)

第 6 章：数据服务混搭

**229**

**3.** 单击 `RestaurantRatingDataServices` 的右侧圆圈，然后单击 Virtual Earth 块的左侧圆圈以连接它们。请注意，连接这些块时您会收到一条警告，但一旦 Yahoo Geocoding 块连接后，该警告就会消失。

**4.** 单击 Yahoo Geocoding 的右侧圆圈，然后单击 Virtual Earth 块的左侧圆圈，以连接 Yahoo Geocoding 和 Virtual Earth 块。

此时，混搭应如图 6-12 所示。



#### **图 6-12.** *餐厅混搭*

#### **设置 `RestaurantRatingDataServices` 属性**

通过点击扳手图标并指定表 6-4 中的信息来配置 `RestaurantRatingDataServices` 块。

**表 6-4.** *`getRestaurantsByCityAndCuisine` 操作值*

| **输入** | **来源** | **值** |
| --- | --- | --- |
| `City` | `RestaurantRatingUserInput` | `City` |
| `Cuisine` | `RestaurantRatingUserInput` | `Cuisine` |

#### **设置 Yahoo 地理编码属性**

通过点击扳手图标并指定表 6-5 中的信息来配置 Yahoo 地理编码块。

**表 6-5.** *`getLatitudeLongitudeForAddress` 值输入*

| **来源** | **值** |
| --- | --- |
| `Address` | `RestaurantRatingDataServices` |
| `FullAddress` | |

#### **设置 Virtual Earth 属性**

通过点击扳手图标并指定表 6-6 中的信息来配置 Virtual Earth 块。

**表 6-6.** *`addPushpin` 值*

| **输入** | **来源** | **值** |
| --- | --- | --- |
| `Latitude` | `YahooGeoCoding` | `latitude` |
| `Longitude` | `YahooGeoCoding` | `longitude` |
| `URL` | `[custom]` | |
| `Title` | `RestaurantRatingDataServices` | `RestaurantName` |
| `Description` | `RestaurantRatingDataServices` | `[entire Restaurant object]` |
| `CenterMapOnPushpin` | `[custom]` | `true` |
| `Properties` | `DefaultZoomLevel` | |
| `UsePhotoUrlAsIcon` | | `true` |

#### **保存并运行混搭**

1.  要保存混搭，请点击保存图标，然后输入 `Restaurant` 作为项目名称，`Restaurant DataServices` 作为标签。点击“接受并保存”。
2.  要测试混搭，请点击绿色的运行图标。浏览器将导航至该混搭，并应显示一个带有两个下拉菜单的 Virtual Earth 地图。在 `City` 字段中指定 New York，在 `Cuisine` 字段中指定 Thai，然后点击 OK。这将使 Virtual Earth 地图聚焦于纽约，并在泰国餐厅的位置放置一个新的图钉。
3.  通过点击共享图标来共享混搭，以便我们可以将混搭包含在网页中。

在练习 6-6（本章最后一个练习）中，我们将创建托管该混搭的网页。

![Image 52](img/index-235_1.jpg)

#### **练习 6-6：创建托管混搭的 Popfly 网页**

本练习提供了在 Popfly 环境中创建一个简单网页来托管我们的餐厅评分混搭的步骤。

1.  通过点击“创建内容”>“网页”在 Popfly 在线环境中创建一个网页。
2.  在网页创建界面中，点击页面样式功能区，然后点击页眉。在“自定义页眉”对话框中，输入 `Top Restaurants in your area` 作为网站标题，并在网站标语中输入 `Restaurant Rating Website`。
3.  通过点击“主题”，选择“食品与饮料”，并选择其中一个主题图片来更改网站的主题。
4.  通过点击“区域 1”来更改默认区域。点击布局图标，并指定“单一区域”。
5.  通过点击“区域 1”，选择“混搭”图标，然后选择“餐厅评分”来添加混搭。
6.  通过点击保存图标来保存网页。输入 `Restaurant Rating Website` 作为标题，`Restaurant Data Services Website` 作为标签，然后点击“接受并保存”。
7.  通过点击预览图标来测试网页。最终的混搭网页应类似于图 6-13 所示。

**图 6-13.** *我们网页上的混搭*

#### **企业级混搭**

尽管混搭最初是一种消费者现象，但一些可靠的例子在解决企业对安全性、治理和企业级架构的担忧的同时，也带来了混搭的优势。混搭可以通过利用现有的 SOA 投资并缩短通常需要数年才能完成的在线服务的上市时间，帮助企业拥抱 Web 2.0 理念。

诸如维基、标签和混搭等 Web 2.0 技术正越来越多地被用于为企业注入新的活力，这一趋势被称为“企业 2.0”。企业级混搭可以包含对企业至关重要的任何内容，并可以直接或间接地为其利润做出贡献。企业级混搭可以影响从信息工作者到销售和管理的所有业务部门。

混搭有助于维护数据完整性，并促进对系统单一视图的使用：从历史上看，员工经常使用多个电子表格来存储来自众多业务线（LOB）系统的数据。如果 LOB 系统更新，则必须手动将此数据更改添加到电子表格中。例如，如果销售数据电子表格更新缓慢，则可能做出错误的财务决策。

企业环境中的混搭可能是一个源于特定用户或特定问题的解决方案。随着时间的推移，其他用户可能也希望使用或基于该混搭进行构建，并且该混搭可能会显著发展。例如，假设一位经理必须批准一份费用报告。在正常情况下，经理只需点击“确定”即可批准报告，故事就此结束。然而，如果经理需要从业务智能角度查看当前预算以及来自 LOB 系统的数据，以便对一份有问题的费用报告做出明智的决策，那该怎么办？业务智能数据、LOB 数据和费用报告可以混搭在单个页面上，以便经理在点击“确定”按钮之前掌握所有事实。

以下是一些企业级混搭的更多想法，用于解决部门和行业垂直领域可能面临的常见问题：

- **销售**
    - 您要去参加一个会议，并且想知道您的 LinkedIn 或 Facebook 网络中是否有人也会参加。
    - 您正在使用流行的在线销售管理工具（如 Salesforce.com 或 Microsoft CRM 4.0），并且想知道您的任何潜在客户是否与 LinkedIn 或 Facebook 好友有直接或间接的关联。
    - 您希望将潜在客户映射到地图上，以了解如何最好地分配您的销售团队。
- **人力资源**
    - 您的人力资源系统可以直接访问求职者的 LinkedIn 个人资料，以搜索那些被 LinkedIn 社区评为领域内公认专家的人。
    - 直接访问以查看来自多个招聘网站的职位列表和候选人。
- **房地产**：您想查看某个区域当前可用的房产。
- **供应链分销商**：在地图上查看您的供应链库存水平以及存储在诸如 Microsoft Dynamics NAV 等系统中的物流数据。

##### **安全性**

企业级混搭的关键问题是安全性。如果公司正在创建使用来自多个资源的数据的动态服务，则这些数据将需要联合安全模型来访问这些服务（服务与客户端之间的清晰分离，以及相关的身份验证和授权程序）。微软目前正在开发其云计算平台，该平台将提供其中一些服务，例如联合安全模型；我们将在第 9 章中介绍云计算。

##### **数据服务**

数据服务将成为企业级混搭环境中的关键推动因素。如果您想从基于 Oracle 或 DB2 的旧版 CRM 应用程序中公开数据，您可以简单地使用实体框架并将数据服务层公开为 RESTFul 服务。如果遵循 SOA 最佳实践，则数据服务以及传统服务可以放置在诸如通用描述发现集成（UDDI）之类的存储库中。这个 UDDI 将反过来提供一组可重用的组件，软件开发人员和管理员可以使用这些组件来定位可以混搭在一起的服务。

##### **SharePoint**



