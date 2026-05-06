# 排版后的文档

`Ouopai*Oanre_aIkàh*?d]jjaho*>ejèjcL]n]iapan?khha_pekj`

`^ejèjcL]n]iapano%`

`w`

`y`

`lq^he_rkè=llhu?heajp>ad]rekn$Oanre_aAj`lkejpaj`lkejp(`

`Ouopai*Oanre_aIkàh*@eol]p_dan*?heajpNqjpeia_heajpNqjpeia%`

`w`

`_heajpNqjpeia*Iaoo]caEjola_pkno*=``$jas`

`Ran^Iaoo]caEjola_pkn$pdeo*[ran^(pdeo*[_kjpajpPula%%7`

`y`

`lq^he_rkè=llhu@eol]p_d>ad]rekn$Oanre_aAj`lkejpaj`lkejp(`

`Ouopai*Oanre_aIkàh*@eol]p_dan*Aj`lkejp@eol]p_dan`

`aj`lkejp@eol]p_dan%`

`w`

`y`

`lq^he_rkèR]hè]pa$Oanre_aAj`lkejpaj`lkejp%`

`w`

`y`

`aj`nacekj`

## 实现 `IClientMessageInspector` 接口

最后也是最重要的部分是实现客户端消息检查器接口。该检查器接口包含两个方法：`=bpanNa_aeraNalhu$%` 和 `>abknaOaj`Namqaop$%`。你只需要在发送请求之前修改消息，因此无需提供 `=bpanNa_aeraNalhu$%` 方法的实现。你希望向 `DpplNamqaopIaoo]caLnklanpu` 集合中添加两个属性：`?kjpajpPula` 和 `Iapdk`。对于除 HTTP GET 之外的任何请求，你都需要设置 `?kjpajpPula`，因为这是数据服务的要求。此外，如果原始方法是 HTTP GET，默认情况下你希望抑制 HTTP 请求消息体，以便只将 HTTP URL 传递给数据服务。

### 1.

通过输入清单 8-4 中的代码，在命名空间 `=lnaoo*@]p]*Oanre_ao*>evP]hg*DpplRan^>ad]rekn` 的大括号之间添加 `E?heajpIaoo]caEjola_pkn` 接口的实现。

**清单 8-4.** *客户端消息检查器*

```
lq^he__h]ooRan^Iaoo]caEjola_pkn6E?heajpIaoo]caEjola_pkn
w
```

**276**

第 8 章 在 BizTalk 中使用 ADO.NET 数据服务

```
lq^he_Ran^Iaoo]caEjola_pkn$opnejcran^(opnejc_kjpajpPula%
w
pdeo*[ran⁹ran⁷
pdeo*[_kjpajpPula9_kjpajpPula7
y
opnejc[ran⁷
opnejc[_kjpajpPula7
lq^he_rkè=bpanNa_aeraNalhu$nab
Ouopai*Oanre_aIkàh*?d]jjaho*Iaoo]canalhu(
K^fa_p_knnah]pekjOp]pa%
w
y
lq^he_k^fa_p>abknaOaj`Namqaop$nab
Ouopai*Oanre_aIkàh*?d]jjaho*Iaoo]canamqaop(
E?heajp?d]jjah_d]jjah%
w
++从请求中获取 HTTP 请求消息属性
DpplNamqaopIaoo]caLnklanpuil9jqhh7
Eb$namqaop*Lnklanpeao*?kjp]ejoGau
$DpplNamqaopIaoo]caLnklanpu*J]ia%%
w
il9$DpplNamqaopIaoo]caLnklanpu%namqaop*
LnklanpeaoWDpplNamqaopIaoo]caLnklanpu*J]iaY7
y
ahoa
w
il9jasDpplNamqaopIaoo]caLnklanpu$%7
namqaop*Lnklanpeao*=``$DpplNamqaopIaoo]caLnklanpu*J]ia
(il%7
y
il*Iapdk`9pdeo*[ran⁷
++将内容类型设置为默认的 ATOM 格式
eb$Opnejc*EoJqhhKnAilpu$pdeo*[_kjpajpPula%%
w
pdeo*[_kjpajpPula9]llhe_]pekj+]pki'tih7
y
++设置内容类型
il9$DpplNamqaopIaoo]caLnklanpu%namqaop*
LnklanpeaoWDpplNamqaopIaoo]caLnklanpu*J]iaY7
il*Da]àno*=``$DpplNaolkjoaDa]àn*?kjpajpPula([_kjpajpPula%7
```

第 8 章 在 BizTalk 中使用 ADO.NET 数据服务

**277**

```
++如果方法是 GET，则抑制实体主体
eb$il*Iapdk`99CAP%
w
il*OqllnaooAjpepu>kù9pnqa7
Iaoo]caioc9
Iaoo]ca*?na]paIaoo]ca$Iaoo]caRanoekj*Jkja(&%7
ioc*Lnklanpeao*=``$DpplNamqaopIaoo]caLnklanpu*J]ia(il%7
namqaop9ioc7
y
napqnjjqhh7
y
y
```

## 在全局程序集缓存中注册程序集

最后一部分是在 `i]_deja*_kjbec` 文件中注册行为，并将程序集放入 GAC（全局程序集缓存），后者的原因是它允许 BizTalk 访问该程序集。

### 1.

通过右键单击 `HttpVerbBehavior` 项目并选择“属性”来对项目程序集进行签名。现在单击“签名”选项卡。勾选“为程序集签名”选项，并从下拉菜单中选择 `<新建>`。在“创建强名称密钥”对话框中，指定 `BizTalkSolutions` 作为名称，并取消勾选“使用密码保护我的密钥”选项。

### 2.

现在单击项目属性对话框中的“生成事件”选项卡。在“后期生成事件命令行”字段中，输入以下内容。这将在你生成项目后将程序集注册到 GAC 中。

`a_dkEjop]hhejc $Kqp@en% $P]ncapBehaJ]ia%ejpkpdaC=?***`

### 3.

通过右键单击项目并选择“生成”来重新编译项目。

### 4.

现在通过选择“开始”>“运行”并在文本字段中输入 `assembly` 来打开 GAC。找到 `=lnaoo*`



