# 第 4 章：通过 ADO.NET 数据服务公开现有 WCF SOAP 服务和.NET API

**149**

`y`

3. 在服务实现项目中打开 `?qopkian@]p]Oanre_a*_o` 文件。在文件顶部添加以下两个 `qoejc` 声明，用于调用客户应用程序业务逻辑层：

```csharp
qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*>qoejaooHkce_7
qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*>qoejaooAjpepeao7
```

4. 向 `?qopkian@]p]Oanre_a` 类添加一个更改拦截器方法，该方法拦截对 `?qopkian` 实体进行更改的调用。该方法将使用 `?qopkianLnk_aoo`（业务层）类，并调用 `EoLanoeopR]hè` 方法来验证是否可以对客户实体进行更改。为了调用此方法，您需要创建一个 `?qopkianIkàh` 实体类，该实体是业务层用来表示客户的实体。可以通过从 LINQ to SQL 公开的 `?qopkian` 实体分配属性值来创建此实体。此类的代码如清单 4-5 所示。

**清单 4-5.** *更改拦截器，使用客户业务逻辑层*

```csharp
W?d]jcaEjpan_alpkn$?qopkiano%Y
lq^he_rkèKj?qopkiano?d]jca$?qopkian_(Ql`]paKlan]pekjoklan]pekjo%
w
?qopkianIkàh_qopkian9jas?qopkianIkàh
w
È9_*?qopkianÈ(
BenopJ]ia9_*BenopJ]ia(
H]opJ]ia9_*H]opJ]ia(
@]paKb>enpd9_*@]paKb>enpd(
Cajàn9jasCajànIkàh
w
È9_*CajànÈ
y(
O]hqp]pekj9jasO]hqp]pekjIkàh
w
È9_*O]hqp]pekjÈ
y
y7
?qopkianLnk_aoolnk_aoo9jas?qopkianLnk_aoo$%7
eb$lnk_aoo*EoLanoeopR]hè$_qopkian%%
w
opnejciaoo]ca9?qopkianajpepueojkpr]hè*
?d]jcaklan]pekjb]ehà7
pdnksjas@]p]Oanre_aAt_alpekj$0,,(iaoo]ca%7
```

**150**

