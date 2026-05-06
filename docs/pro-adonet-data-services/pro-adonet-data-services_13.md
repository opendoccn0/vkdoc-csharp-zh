# 第 2 章 寻址 RESTful ADO.NET 数据服务

**43**

8+_kjpajp:

8+ajpnu:

8ajpnu:

8è:`dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$.%`8+è: 8pephapula9patp:8+pepha:

8ql`]pà:.,,4),5)-3P..6-.6-0V8+ql`]pà:

8]qpdkn:

8j]ia+:

8+]qpdkn:

8hejgnah9aèppepha9Oqllheanodnab9Oqllheano$.%+:

8hejgnah9`dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao£

+nah]pà+Lnk`q_popula9]llhe_]pekj+]pki'tih7pula9baà£

pepha9Lnk`q_podnab9Oqllheano$.%+Lnk`q_po+:

8_]packnupani9JknpdsejÌkàh*Oqllheanoo_daia9£

`dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+o_daia+`: 8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6=``naoo:L*K*>kt345/08+`6=``naoo:

8`6?epu:JasKnha]jo8+`6?epu:

8`6?kil]juJ]ia:JasKnha]jo?]fqj@ahecdpo8+`6?kil]juJ]ia:

8`6?kjp]_pJ]ia:Odahhau>qnga8+`6?kjp]_pJ]ia:

8`6?kjp]_pPepha:Knàn=ìejeopn]pkn8+`6?kjp]_pPepha:

8`6?kqjpnu:QO=8+`6?kqjpnu:

8`6B]ti6jqhh9pnqa+:

8`6DkiaL]ca:?=FQJ*DPI8+`6DkiaL]ca:

8`6Ldkja:$-,,%111)04..8+`6Ldkja:

8`6Lkop]h?kà:3,--38+`6Lkop]h?kà:

8`6Nacekj:H=8+`6Nacekj:

8`6OqllheanE@i6pula9Aì*Ejp/.:.8+`6OqllheanE@:

8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

8ajpnu:

***

8+ajpnu:

8+baà:

### 查询 3：查询单个实体响应

要构建一个查询，使其导航到上一个示例中实体集内的某个实体，您需要在 URL 查询的末尾添加实体键。如果您不确定实体键是什么，可以从 `8è:` 节点中获取。使用上一个示例，返回了两个供应商，它们在 `8è:` 节点中包含的 URL 为 `dppl6++***+Oqllheano$-%` 和 `dppl6++***+Oqllheano$.%`。这基本上意味着供应商的 ID 是 1 和 2。如果您将 `dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$-%` 作为 URL 输入，这将只返回供应商 1。另外，请注意，`8baà:` 节点现在已从输出中移除，因为这是一个单项，而不是一个项目集合。如列表 2-5 所示。

**44**

第 2 章 寻址 RESTful ADO.NET 数据服务

**列表 2-5.** *返回单个实体*

```
8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ïop]j`]hkja9uao;:
8ajpnutih6^]oa9dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_£
+tihjo6`9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_aotihj£
o6i9dppl6++o_dai]o*ie_nkokbp*£
_ki+]`k+.,,3+,4+`]p]oanre_ao+iap]`]p]tihjo9dppl6++sss*s/*knc+.,,1+=pki:
8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$-%8+è:
8pephapula9patp:8+pepha:
8ql`]pà:.,,4),5)-3P..6-16.1V8+ql`]pà:
8]qpdkn:
8j]ia+:
8+]qpdkn:
8hejgnah9aèppepha9Oqllheanodnab9Oqllheano$-%+:
8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao£
+nah]pà+Lnk`q_popula9]llhe_]pekj+]pki'tih7pula9baàpepha9Lnk`q_po£
dnab9Oqllheano$-%+Lnk`q_po+:
8_]packnupani9JknpdsejÌkàh*Oqllheano£
o_daia9dppl6++o_dai]o*ie_nkokbp*_ki+]`k£
+.,,3+,4+`]p]oanre_ao+o_daia+:
8_kjpajppula9]llhe_]pekj+tih:
```

8i6lnklanpeao:

8`6=``naoo:05Ceh^anpOp*-8+`6=``naoo:

8`6?epu:H=8+`6?epu:

8`6?kil]juJ]ia:Atkpe_Hemqeò8+`6?kil]juJ]ia:

8`6?kjp]_pJ]ia:?d]nhkppa?kklan8+`6?kjp]_pJ]ia:

8`6?kjp]_pPepha:Lqn_d]oejcI]j]can8+`6?kjp]_pPepha:

8`6?kqjpnu:QG8+`6?kqjpnu:

8`6B]ti6jqhh9pnqa+:

8`6DkiaL]cai6jqhh9pnqa+:

8`6Ldkja:$-3-%111)....8+`6Ldkja:

8`6Lkop]h?kà:A?-0O@8+`6Lkop]h?kà:

8`6Nacekji6jqhh9pnqa+:

8`6OqllheanE@i6pula9Aì*Ejp/.:-8+`6OqllheanE@:

8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

#### 查询 4：导航关系

数据服务通常建立在包含表之间链接的关系数据库之上。在数据服务中，这些链接表示为导航属性，可以将其添加到 URL 中以导航到实体的子项。在上一个示例中，请注意输出中有一个 `8hejgnah9**pepha9Lnk`q_podnab9Oqllheano$-%+Lnk`q_po+:` 节点。此节点是供应商在一对多关系中拥有的产品的链接。要导航到此供应商的产品，只需将此 `dnab` 属性附加到 URL `dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$-%+Lnk`q_po` 即可。如列表 2-6 所示。



