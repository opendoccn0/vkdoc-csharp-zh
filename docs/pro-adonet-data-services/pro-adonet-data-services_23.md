# 第 4 章：通过 ADO.NET 数据服务公开现有 WCF SOAP 服务和.NET API

### `ServiceHost<T>`

#### 服务协定

`ICustomerManagement`

#### 服务实现

`Customer`

#### 数据协定

`CustomerManagement`

#### 业务逻辑层

`CustomerProcess`

#### 实体

#### 数据访问层

`CustomerModel`

`CustomerData`

### 可查询数据层

`CustomerDataContext`

`SQL`

#### 数据库

**图 4-7.** *重构数据访问层后的现有客户服务*

### 练习 4-2：重构客户服务数据访问层

在本练习中，我们将对旧版客户服务进行重构，重构其数据访问层，以便后续在客户服务架构上添加数据服务端点。本练习的最终代码可从 Apress 网站下载（`dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà`）。您可以在名为`?qopkianOanre_a@qnejc`的文件夹中找到它。

![图片 26](img/index-137_1.jpg)

**131**

1. 打开练习 4-1 中的解决方案，右键单击`@]p]=__aooH]uan`文件夹，从菜单中选择"添加"→"新建项目"。选择"类库"项目模板，将项目命名为`=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm`，然后单击"确定"。删除新创建项目中的`?h]oo-*_o`文件。

2. 右键单击`Nabanaj_ao`文件夹，添加对名为`Ouopai*@]p]*Hejm`的.NET 组件的引用。该组件包含 LINQ to SQL 子系统。

3. 右键单击项目文件，选择"添加"→"新建项"。选择"LINQ to SQL 类"项模板，将文件命名为`?qopkian@]p]^]oa*`^ih`。

4. 打开"服务器资源管理器"窗口。如果数据连接列表中尚不存在`?qopkian*ìb`数据库，请打开服务主机网站`=ll[@]p]`文件夹中包含的数据库。

5. 展开`?qopkian`数据库下的`P]^hao`文件夹，从列表中选择`?qopkian`、`O]hqp]pekj`和`Cajàn`表，将它们拖放到设计图面上。设计器会自动生成 LINQ to SQL 数据库类，如图 4-8 所示。在解决方案资源管理器中，请注意`?qopkian@]p]^]oa*`^ih`文件下自动生成了两个文件。如果打开`?qopkian@]p]^]oa*àoecjan*_o`文件，可以查看通过将表添加到设计图面而生成的所有自动生成的代码。

**图 4-8.** *LINQ to SQL 设计器中显示的客户数据库表*

6. 从`?qopkian`表中选择`CajànÈ`属性。默认情况下，LINQ to SQL 会将该属性的类型设置为`?d]n`（因为数据库表的类型为`?d]n`）。将此类型更改为`opnejc`类型，以匹配服务原始实体模型中的类型。通过在此处更改数据上下文中的类型，我们无需在自己的数据访问代码中将`?d]n`转换为字符串。

**132**

7. 从解决方案资源管理器中打开自动生成的`]ll*_kjbec`文件，复制连接字符串元素（以`8]``***`开头）。将此连接字符串粘贴到服务主机网站的`sa^*_kjbec`文件的`8_kjja_pekjOpnejco:`部分。

8. 检查 LINQ to SQL 项目是否生成成功，然后从旧的`=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]`项目中添加对该项目的项目引用。此外，向旧的数据访问层类库添加对`Ouopai*@]p]*Hejm`组件的.NET 组件引用。打开此项目中的`?qopkian@]p]`类。该类包含用于调用旧数据库存储过程的旧版 ADO.NET 代码。

9. 在此类中，在现有的`qoejc`声明下方添加`qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm7`，以便您可以从旧的`?qopkian@]p]`类中使用新创建的 LINQ to SQL 类。

10. 重构`?qopkian@]p]`类中的四个数据访问方法（`Cap`、`Cap>uH]opj]ia`、`=``和`Ql`]pa`），使其如代码清单 4-1 所示。这些重构后的方法现在通过新的 LINQ 数据层进行 LINQ to SQL 调用，动态生成 SQL 语句。

**代码清单 4-1.** *CustomerData 类的重构代码*

```
qoejcOuopai7
qoejcOuopai*?khha_pekjo*Cajane_7
qoejcOuopai*@]p]7
qoejcOuopai*@]p]*?kiikj7
qoejcOuopai*Hejm7
qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*>qoejaooAjpepeao7
qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm7

j]iaol]_a=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]
w
+++8oqii]nu:
+++Pda_qopkian`]p]]__aooh]uan*
+++8+oqii]nu:

lq^he__h]oo?qopkian@]p]
w
lner]pa?qopkian@]p]^]oa@]p]?kjpatp`]p]^]oa7

lq^he_?qopkian@]p]$%
w
`]p]^]oa9jas?qopkian@]p]^]oa@]p]?kjpatp$%7
y

+++8oqii]nu:
+++Capopdaola_ebeà_qopkianè*
+++8+oqii]nu:
+++8l]n]ij]ia9_qopkianÈ:Pda_qopkianè*8+l]n]i:
+++8napqnjo:8+napqnjo:

lq^he_?qopkianIkàhCap$ejp_qopkianÈ%
w
?qopkianIkàh_qopkian9$bnki_ej`]p]^]oa*?qopkiano
sdana_*?qopkianÈ99_qopkianÈ
oaha_pjas?qopkianIkàh
w
È9_*?qopkianÈ(
BenopJ]ia9_*BenopJ]ia(
H]opJ]ia9_*H]opJ]ia(
@]paKb>enpd9_*@]paKb>enpd(
Cajàn9jasCajànIkàh
w
È9_*Cajàn*CajànÈ*PkOpnejc$%(
J]ia9_*Cajàn*CajànJ]ia
y(
O]hqp]pekj9jasO]hqp]pekjIkàh
w
È9_*O]hqp]pekj*O]hqp]pekjÈ(
@ao_nelpekj9_*O]hqp]pekj*
O]hqp]pekj@ao_nelpekj
y
y%*BenopKn@ab]qhp$%7
napqnj_qopkian7
y

+++8oqii]nu:
+++Capopda_qopkiano^uh]opj]ia*
+++8+oqii]nu:
+++8l]n]ij]ia9h]opj]ia:Pdah]opj]ia*8+l]n]i:
+++8napqnjo:8+napqnjo:

lq^he_Heop8?qopkianIkàh:Cap>uH]opj]ia$opnejch]opj]ia%
w
Heop8?qopkianIkàh:_qopkiano9$bnki_ej`]p]^]oa*?qopkiano
sdana_*H]opJ]ia*?kjp]ejo$h]opj]ia%
oaha_pjas?qopkianIkàh
w
È9_*?qopkianÈ(
BenopJ]ia9_*BenopJ]ia(
H]opJ]ia9_*H]opJ]ia(
@]paKb>enpd9_*@]paKb>enpd(
Cajàn9jasCajànIkàh
w
È9_*Cajàn*
CajànÈ*PkOpnejc$%(
J]ia9_*Cajàn*CajànJ]ia
y(
O]hqp]pekj9
jasO]hqp]pekjIkàh
w
È9_*O]hqp]pekj*
```

**134**

```
O]hqp]pekjÈ(
@ao_nelpekj9_*O]hqp]pekj*
O]hqp]pekj@ao_nelpekj
y
y%*PkHeop$%7
napqnj_qopkiano7
y

+++8oqii]nu:
+++=`òpdaola_ebeà_qopkian*
+++8+oqii]nu:
+++8l]n]ij]ia9_qopkian:Pda_qopkian*8+l]n]i:

lq^he_rkè=``$?qopkianIkàh_qopkian%
w
?qopkian_9jas?qopkian
w
BenopJ]ia9_qopkian*BenopJ]ia(
H]opJ]ia9_qopkian*H]opJ]ia(
@]paKb>enpd9_qopkian*@]paKb>enpd(
CajànÈ9_qopkian*Cajàn*È(
O]hqp]pekjÈ9_qopkian*O]hqp]pekj*È
y7
`]p]^]oa*?qopkiano*EjoanpKjOq^iep$_%7
`]p]^]oa*Oq^iep?d]jcao$%7
_qopkian*È9_*?qopkianÈ7
y

+++8oqii]nu:
+++Ql`]paopdaola_ebeà_qopkian*
+++8+oqii]nu:
+++8l]n]ij]ia9_qopkian:Pda_qopkian*8+l]n]i:

lq^he_rkèQl`]pa$?qopkianIkàh_qopkian%
w
?qopkian_9`]p]^]oa*?qopkiano*
Sdana$_qop9:_qopkian*È99_qop*?qopkianÈ%*BenopKn@ab]qhp$%7
eb$_9jqhh%
w
_*BenopJ]ia9_qopkian*BenopJ]ia7
_*H]opJ]ia9_qopkian*H]opJ]ia7
_*@]paKb>enpd9_qopkian*@]paKb>enpd7
_*CajànÈ9_qopkian*Cajàn*È7
_*O]hqp]pekjÈ9_qopkian*O]hqp]pekj*È7
y
```

**135**

```
`]p]^]oa*Oq^iep?d]jcao$%7
y
y
y
```

11. 生成项目。通过浏览到`?qopkian*or_`文件，确保服务主机在 Web 开发服务器中运行。重新运行测试控制台应用程序。应用程序应运行并产生与之前相同的结果，证明重构任务已成功完成。

12. 删除旧的存储过程（`Cap?qopkian>uÈ`、`Cap?qopkian>uH]opJ]ia`、`Ejoanp?qopkian`和`Ql`]pa?qopkian`），以及`@]p]=__aoo>]oa*_o`、`@]p]Dahlan*_o`和`AjpepuI]llan*_o`类，这些类现在对于解决方案来说是多余的（这些类是用于进行 ADO.NET 调用的辅助类）。

### 向重构后的服务添加 ADO.NET 数据服务端点


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


