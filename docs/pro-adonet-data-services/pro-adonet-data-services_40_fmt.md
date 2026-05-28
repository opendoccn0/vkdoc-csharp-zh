# 排版后的文档

`s dpplNaolkjoa9ajrenkjiajp*CapTih$dppl6++okiaqnh(jqhh(da]àno%7`

`8gau:`参数用于具有开发者密钥的块。`8`]p]:`参数用于执行 HTTP POST 操作时。

以下是方法：

`s 8tihk^fa_p:9ajrenkjiajp*capTih$8qnh:(8gau:(8da]àno:(8`]p]:%`

`s 8tihk^fa_p:9ajrenkjiajp*capTih=ouj_$8qnh:(8gau:(8da]àno:(8`]p]:(8_]hh^]_g:%`

## `getHttpResponse()`方法

这些方法与`capTih`类似，不同之处在于您可以指定一个返回类型来加载响应：

`s 8tihk^fa_p:9ajrenkjiajp*capDpplNaolkjoa$8qnh:(8gau:(8da]àno:(8`]p]:(8napqnjPula:%`

`s 8tihk^fa_p:9ajrenkjiajp*capDpplNaolkjoa=ouj_$8qnh:(8gau:(8da]àno:(8`]p]:(8_]hh^]_g:(8napqnjPula:%`

### 创建数据服务块

为了帮助您理解如何创建 Popfly 块，让我们逐步完成练习 6-2，该练习展示了如何公开我们在第 2 章中创建的 Northwind 数据服务。为此，我们必须将 Northwind 服务托管在面向公众的服务器上。出于演示目的，我们将 Northwind 服务托管在`dppl6++`]p]oanre_ao*oldanacaj*_ki+Jknpdsej`+Jknpdsej`*or_`上。

#### 练习 6-2：创建数据服务块

本练习将引导您使用在线块创建工具和 Visual Studio 2008 创建一个 Hello World 块。

**1.** 首先，我们必须创建一个 Visual Studio 解决方案来托管数据块。让我们创建一个 Visual Studio 2008 Popfly 块项目：在 Visual Studio 中，选择`File` → `New` → `Web Site`，然后选择`Popfly Block`。指定项目位置，并将名称键入为`DataServicesNorthwind`。单击`OK`，然后从显示的选项中选择`Basic Block`。单击`Finish`。

**216** 第 6 章 混合数据服务

**2.** 现在，我们必须创建与服务关联的 XML 元数据。此数据块将公开一个方法`capJknpdsej`?qopkiano$%`。此方法将接受一个`?epu`参数并输出一个`?qopkian`对象集合。指定的输入参数将包含默认值`Hkj`kj`。新`DataServicesNorthwind`项目中的`àb]qhp*til`文件应使用清单 6-3 中的内容覆盖。

清单 6-3. Northwind XML 定义

```
8;tihranoekj9-*,;:
8^hk_gtihjo6toe9dppl6++sss*s/*knc+.,,-+TIHO_dai])ejop]j_a toe6jkJ]iaol]_aO_dai]Hk_]pekj9dppl6++sss*lklbhu*_ki+o_dai]o+
^hk_go_dai]*tò
_h]oo9Jknpdsej`?h]oo:
8klan]pekjo:
8klan]pekjj]ia9capJknpdsej`?qopkiano>u?epu_]hhIkà9]qpk:
8ào_nelpekj:NapnearaoJknpdsej`?qopkiano>u?epu8+ào_nelpekj:
8ejlqpo:
8ejlqpj]ia9?epuJ]ianamqenà9pnqapula9opnejc:
8ào_nelpekj:?epuJ]ia8+ào_nelpekj:
8àb]qhpR]hqa:Hkj`kj8+àb]qhpR]hqa:
8+ejlqp:
8+ejlqpo:
8kqplqpo:
8kqplqpeo=nn]u9pnqapula9_qopkik^fa_p9?qopkian+:
8+kqplqpo:
8+klan]pekj:
8+klan]pekjo:
8k^fa_po:
8k^fa_pj]ia9?qopkian:
8beah`j]ia9?qopkianE@pula9opnejceo=nn]u9b]hoa+:
8beah`j]ia9?kil]juJ]iapula9opnejceo=nn]u9b]hoa+:
8+k^fa_p:
8+k^fa_po:
8+^hk_g:
```

**3.** 过程中的下一步是添加针对 XML 定义的 JavaScript 定义。方法必须编写为定义为原型的 JavaScript 对象函数。JavaScript 类名必须与 XML 定义文件中指定的`8^hk_g_h]oo9Jknpdsej`?h]oo:`属性匹配，并且公共原型方法必须与 XML 定义的操作匹配。因此，我们需要有一个名为`capJknpdsej`?qopkiano$%`的单一原型函数，该函数包含一个`?epu`字符串参数。

使用清单 6-4 中的代码，覆盖项目中`àb]qhp*fo`文件中的所有内容，但不要删除对 Microsoft AJAX 和 Popfly Explorer 程序集的引用。

清单 6-4. Northwind JavaScript 定义

```
+++8nabanaj_aj]ia9Ie_nkokbp=f]t*fo]ooai^hu9Ouopai*Sa^*Atpajoekjo(£
toeRanoekj9/*1*,*,(?qhpqna9jaqpn]h(Lq^he_GauPkgaj9/->B/412=@/20A/1+:
+++8nabanaj_aj]ia9Ie_nkokbp*Lklbhu*Atlhknan*Sev]n`*>hk_g=LE*fo£
toe]ooai^hu9Ie_nkokbp*Lklbhu*Atlhknan*Sev]n`(Ranoekj9-*,*,*,(£
```

**217** 第 6 章 混合数据服务

```
?qhpqna9jaqpn]h(Lq^he_GauPkgaj9_-_a¹/^.-3b.04,+:
```

+++`bqj_pekjJknpdsej`?h]oo()`

```yaml
y
```

+++`bejapdacap?qopkiano?qopkianE@9bqj_pekj$?epuJ]ia%`

`Jknpdsej`?h]oo*lnkpkpula*capJknpdsej`?qopkiano>u?epu9bqj_pekj$?epuJ]ia%`

```yaml
w
```

`r]nfokjPatp9ajrenkjiajp*capDpplNaolkjoa$£`

`dppl6++`]p]oanre_ao*oldanacaj*_ki+Jknpdsej`+Jknpdsej`*or_+£`

`?qopkiano; behpan9$?epuam#'?epuJ]ia'#%£`

`(jqhh(WwGau6=__alp(R]hqa6]llhe_]pekj+fokjyY(jqhh%7`

`r]nnaolkjoa9$ar]h$$'fokjPatp*naolkjoaPatp'%%%*`7`

`r]nnaoqhpo9WY`

`r]n_qnnajpNaoqhp9wy`

`bkn$r]neejnaolkjoa%`

```yaml
w
```

`_qnnajpNaoqhp9jas?qopkian$naolkjoaWeYW?qopkianE@Y(naolkjoaWeYW?kil]juJ]iaY%7`

`naoqhpo*lqod$_qnnajpNaoqhp%7`

```yaml
y
```

`napqnjnaoqhpo7`

```yaml
y
```

`?qopkian*lnkpkpula*pkOpnejc9bqj_pekj$%w`

`r]ndpih98èr:7`

`dpih'98opnkjc:'pdeo*?kil]juJ]ia'8+opnkjc:`

`dpih'98+èr:7`

`napqnjdpih7`

```yaml
y7
```

+++`bejapda_qopkiank^fa_ppd]psehh^anapqnjà`

`bqj_pekj?qopkian$_qopkianÈ(_kil]juJ]ia%w`

`pdeo*?qopkianE@9_qopkianÈ7`

`pdeo*?kil]juJ]ia9_kil]juJ]ia7`

```yaml
y
```

**4.**

现在我们已经创建了该块，可以通过将其上传到 Popfly 空间来进行测试。只需在 Visual Studio 中按 `Ctrl-F5` 运行项目。然后，登录 Popfly，并按照提示上传项目。

### 创建餐厅评分混搭应用

让我们创建一个 Popfly 混搭应用，在地图上显示评分最高的餐厅。该混搭应用由四个块组成：用户选择、地理编码、餐厅评分和 Virtual Earth。本质上，混搭应用首先显示两个输入框，询问用户城市和美食类型。

![Image 47](img/index-222_1.jpg)

![Image 48](img/index-222_2.jpg)

![Image 49](img/index-222_3.png)

**218**

# 第 6 章 混搭数据服务

然后使用这些参数搜索餐厅评分块。餐厅评分块接收到的餐厅数据被输入到地理编码块，该块将这些详细信息转换为地理纬度和经度坐标。这些坐标点连同餐厅的详细信息被发送到 Virtual Earth 地图显示块，该块在指定坐标处以图钉形式显示餐厅。此混搭应用的概念如图 6-10 所示。

`RestaurantRatingDataServicesMashup`

**用户输入**

**餐厅评分**

城市

`GetRestaurantsByCityAndCuisine()`

`http://www.spheregen.com/dataservices/RestaurantRating.svc`

美食

`getLatitudeLongitudeForAddress()`

餐厅数据

`addPushPin()`

**YahooGeoCoding**

**Virtual Earth**

纬度、经度数据

`http://local.yahooapis.com/MapsService/V1/geocode`

Virtual Earth API

`http://dev.virtualearth.net/mapcontrol/mapcontrol.ashx`

**图 6-10.** *餐厅评分混搭应用概念概览*

练习 6-3 说明了创建餐厅评分数据服务的步骤。这些练习的最终代码可以在随附光盘的 `RestaurantRating` 文件夹中找到。在撰写本文时，餐厅评分数据服务块将出现在 Popfly 网站的“数据”类别中。如果由于任何原因您无法在线找到这些块，可以通过在 Popfly 中重新创建所有块来重现该练习。再次提醒，数据服务块要求您拥有一个面向公众的服务器来托管该服务。

第 6 章 混搭数据服务

**219**

## 练习 6-3：创建餐厅评分数据服务块

餐厅评分块的目标是使用两个针对城市和美食的 `behpan` 操作，从餐厅评分数据服务中检索实体集合。为了向用户显示有意义的内容以及图钉，该块还将使用 `atl]j` 操作符来检索餐厅的主照片和美食描述。默认情况下，Popfly 将数据列表作为无类型列表处理。为了增强块的可用性，类型化实体定义将被放置在与该块关联的 XML 文件中。为了避免跨域问题，将使用 Popfly 的 `capDPPLNaolkjoa` 方法来调用数据服务。

### 餐厅评分数据库与数据服务创建指南

一个餐厅评分数据库被用作该区块的数据源，它是使用本书可下载代码中 `Naop]qn]jpN]pejcX@]p]^]oa` 文件夹内的脚本创建的。如果你手头没有代码，可以使用图 6-11 所示的实体模型手动创建数据库结构。

#### 创建餐厅评分数据服务

**1.** 创建 `ApressRestaurantRating` 数据库、表及关系。首先，进入 SQL Server 2005 或 2008，打开查询分析器。点击“文件”→“打开文件”，导航到光盘数据库中的 `o_nelpoXOMH@@H*omh` 脚本。按 `F5` 键，检查脚本执行中是否有任何错误。

**2.** 保持查询分析器打开，向数据库中插入示例记录。点击“文件”→“打开文件”，导航到数据库中的 `o_nelpoXOMH?na]paO_nelp*omh` 脚本。按 `F5` 键，检查脚本执行中是否有任何错误。

**3.** 通过点击“文件”→“新建网站”创建一个 Web 应用程序。将项目名称命名为 `RestaurantRating.WebApp`，然后点击“确定”。

**4.** 右键点击项目，选择“添加”→“新建项”→“ADO.NET 实体数据模型”，添加一个实体框架模型项。将其命名为 `Naop]qn]jpN]pejcIkàh*aìt`，然后点击“确定”。

**5.** 在实体数据模型向导对话框中，选择“从数据库生成”。点击“下一步”，然后点击“新建连接”。选择 `ApressRestaurantRating` 数据库，点击“下一步”。选择所有表，然后点击“完成”。

**6.** 右键点击项目，选择“添加”→“新建项”→“ADO.NET 数据服务”，添加一个 ADO.NET 数据服务项。将其命名为 `Naop]qn]jpN]pejc*or_`，然后点击“确定”。

**7.** 打开 `Naop]qn]jpN]pejc*or_*_o` 文件，授予服务和实体集完全的读取访问权限，如代码清单 6-5 所示。

**代码清单 6-5.** *资源权限访问脚本*

```
qoejcOuopai7
qoejcOuopai*?khha_pekjo*Cajane_7
qoejcOuopai*@]p]*Oanre_ao7
qoejcOuopai*Hejm7
qoejcOuopai*Oanre_aIkàh*Sa⁷
qoejcOuopai*Sa⁷
```

![Image 50](img/index-224_1.jpg)

**220**

第 6 章 混搭数据服务

```
j]iaol]_a=lnaoo*@]p]*Oanre_ao*Naop]qn]jpN]pejc*Sa^=ll
w
lq^he__h]ooNaop]qn]jpN]pejc6@]p]Oanre_a8=lnaooNaop]qn]jpN]pejcAjpepeao: w
++Pdeoiapdkèo_]hhàkjhukj_apkejepe]hevaoanre_a)seàlkhe_eao*
lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%
w
_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hhNa]`%7
_kjbec*OapOanre_aKlan]pekj=__aooNqha$&(
Oanre_aKlan]pekjNecdpo*=hhNa]`%7
y
y
```

**8.** 右键点击 `Naop]qn]jpN]pejc*or_` 文件，选择“设为起始页”，验证服务是否正常工作。然后按 `F5` 键进行调试。

**9.** 为了熟悉实体框架提供的实体，双击 `Naop]qn]jpN]pejcIkàh*aìt` 打开 EDM；EDM 如图 6-11 所示。请注意，餐厅实体是从区块中检索的主要实体。

**图 6-11.** *餐厅评分 EDM*

第 6 章 混搭数据服务

**221**

**10.** 餐厅评分数据服务现在应托管在面向公众的服务器上。出于本练习的目的，我们将服务托管在 `dppl6++`]p]oanre_ao*oldanacaj*_ki+Naop]qn]jpN]pejc+Naop]qn]jpOanre_a*or_`。

#### 创建餐厅评分 Popfly 区块

**1.** 在 Visual Studio 中，通过选择“文件”→“新建”→“网站”创建一个新的 Popfly 区块。选择“Popfly 区块”，并指定项目位置。将名称命名为 `RestaurantRatingDataServices`，然后点击“确定”。从呈现的选项中选择“基本区块”，然后点击“完成”。

**2.** 打开 `àb]qhp*tih` 文件，并使用代码清单 6-6 中的 XML 覆盖其内容。

**代码清单 6-6.** *餐厅评分 XML 文件*

```
8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ï;:
8^hk_gtihjo6toe9dppl6++sss*s/*knc+.,,-+TIHO_dai])ejop]j_a£
toe6jkJ]iaol]_aO_dai]Hk_]pekj9dppl6++sss*lklbhu*_ki+o_dai]o+^hk_go_dai]*tò _h]oo9Naop]qn]jpN]pejc@]p]Oanre_ao:
8lnkreànJ]ia:=lnaoo8+lnkreànJ]ia:
8lnkreànQnh:dppl6++`]p]oanre_ao*oldanacaj*_ki+Naop]qn]jpN]pejc+£
Naop]qn]jpOanre_a*or_8+lnkreànQnh:
8oqccaopkqplqp9cakèolh]uejlqp9qoanejlqp+:
8klan]pekjo:
```