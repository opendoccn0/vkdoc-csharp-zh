# 描述

### 标量值

`$]hqa`

从实体列中返回标量值。

### 数据拦截器

无

在执行前捕获查询和数据更改请求。

### 服务操作

无

在接口上提供额外的 RESTful 方法。

### 批处理

`^]p_d`

执行批处理。批处理响应始终为 `multipart/mixed` 类型，可包含 HTTP 成功和失败的混合结果。

### 并发

无

在数据服务中使用 HTTP ETag 实现。

## 第 3 章：ADO.NET 数据服务开发

**97**

### 标量值

ADO.NET 数据服务支持从实体的成员属性返回标量值的表示法。这是通过在查询末尾附加 `$]hqa` 查询字符串运算符来实现的；例如，`+Jknpdsej`*or_+Lnk`q_po$-%+Lnk`q_pJ]ia+ $]hqa` 将返回原始产品名称。当你只想显示原始值而不包含其周围的 XML 内容时，这非常有用。`$]hqa` 修饰符被称为**解引用运算符**，因为你请求的只是所请求属性的原始数据。此运算符仅适用于标量属性，不能应用于实体集合或单个实体，因为这些类型没有默认值的概念。例如，如果你尝试使用 `+Jknpdsej`*or_+Lnk`q_po+ $]hqa`，将会收到 HTTP 400“错误请求”异常。

你可能会想：“这有什么了不起的。我只需将数据服务源序列化为客户端对象，然后引用其中一个属性即可，何必这么麻烦？”然而，这并非表面看起来那么简单，因为 `$]hqa` 运算符支持可从 URL 查询返回的 MIME 类型。在前面的示例中，默认情况下，返回的 `Lnk`q_pJ]ia` 使用文本 MIME 类型来输出字符串。如果该值包含图像的二进制数据，使用 `$]hqa` 运算符将自动将二进制数据转换为图像。这省去了编写处理图像数据的代码。`$]hqa` 运算符通过使用 `WOuopai*@]p]*Oanre_ao*IeiaPulaY` 属性装饰数据服务类来支持 MIME 类型。此属性使开发人员能够指定，当使用 `$]hqa` 运算符访问属性时，它们将作为此属性中给定的 `IeiaPula` 返回。`$]hqa` 运算符的另一个特性是，可以直接更新实体的单个属性，而无需将完整对象发送到服务器。

以下练习举例说明了如何使用 `$]hqa` 运算符返回一个简单的 HTML 页面，该页面显示客户排名列表。此示例向你的 Northwind 数据服务添加一个返回 HTML 页面的服务操作。

#### 练习 3-3：在数据服务中公开 HTML 页面

在此练习中，你将向上一章创建的 Northwind 数据服务添加一个新的服务操作。此操作将演示如何通过 `$]hqa` 运算符提供原始 HTML 页面。

1. 打开 Northwind 数据服务的 `&*_o` 代码文件。

2. 将以下 `IeiaPula` 属性添加到数据服务类定义中：`WOuopai*@]p]*Oanre_ao*IeiaPula$?qopkianKnàno(patp+dpih%Y`

3. 将清单 3-17 中的代码复制到数据服务类中。此方法执行 LINQ 查询“投影”，将创建一个包含基本客户详细信息及其订单数量的匿名对象排序列表。

**清单 3-17.** *提供 HTML 网页*

```
WOejchaNaoqhpY
WSa^CapY
lq^he_EMqanu]^ha8opnejc:?qopkianKnàno$%
w
r]nknàn?kqjpo9
$bnki_ejpdeo*?qnnajp@]p]Okqn_a*?qopkiano
```

![图片 20](img/index-105_1.jpg)

**98**

```
第 3 章 ADO.NET 数据服务开发
oaha_pjasw_*?qopkianE@(_*?kil]juJ]ia(
_*?kjp]_pJ]ia(Knàn?kqjp9_*Knàno*?kqjp$%y%
*Knàn>u@ao_ajèjc$k9:k*Knàn?kqjp%7
opnejc_qopkianKnànN]jgejc97
bkna]_d$r]nknàn?kqjpejknàn?kqjpo%
w
_qopkianKnànN]jgejc'9Opnejc*Bkni]p$?qopkianE@6w,y(
?qopkianJ]ia6w-y(?kjp]_pJ]ia6w.y(Knàno6w/y8^n:(
knàn?kqjp*?qopkianE@(knàn?kqjp*?kil]juJ]ia(
knàn?kqjp*?kjp]_pJ]ia(knàn?kqjp*Knàn?kqjp%7
y
```



