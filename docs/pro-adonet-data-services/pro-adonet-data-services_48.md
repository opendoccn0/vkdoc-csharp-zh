# 在本练习中，您将创建一个托管在网站中的 Silverlight 应用程序，该应用程序将使用同一网站内托管的数据服务。由于客户端和服务位于同一域中，因此无需向服务添加跨域配置。您可以从 Apress 网站 (`dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà`) 下载本练习所需的文件；这些文件包含一个网站，其中包含第 5 章中使用的相同客户数据服务，但没有任何 ASP.NET 客户端代码。您将添加一个新的 Silverlight 应用程序，将其托管在同一网站中，并开发一个 Silverlight 客户端，该客户端使用该服务并将结果数据绑定到 `@]p]Cnè` 控件。本练习特意与第 5 章中的练习类似，以便您可以比较类似用例的标记和代码。请确保您已安装开发者版本的 Silverlight 插件，以便调试应用程序。

## 1.

在 Visual Studio 中打开起始解决方案，并在浏览器中查看 `?qopkian@]p]Oanre_a*or_` 文件，以确保服务正常工作。在浏览器中尝试几个查询，以测试数据库连接是否正常。

## 2.

右键单击 `?heajp` 文件夹，然后从上下文菜单中选择 **添加** > **新建项目**。从对话框中选择 **Silverlight 应用程序** 模板，将应用程序命名为 `=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oehranhecdp?heajp`，然后单击 **确定**。将出现 **添加 Silverlight 应用程序** 对话框，如图 7-2 所示。

![Image 53](img/index-253_1.jpg)

**图 7-2.** *添加 Silverlight 应用程序对话框*

## 3.

此对话框允许您创建一个新的网站来托管该应用程序，或将应用程序链接到现有网站。您将把 Silverlight 应用程序托管在现有网站中，默认情况下已选中该选项，如图 7-2 所示。请注意，还存在用于向现有网站添加测试页的复选框。这将生成一个包含适当 HTML 标记的网页，用于托管您的 Silverlight 应用程序。

保留所有默认选项，然后单击 **确定**。Visual Studio 将工作几秒钟，同时创建一个新的 Silverlight 应用程序并对网站进行适当的更改。

## 4.

完成后，Visual Studio 将从新创建的 Silverlight 应用程序中打开 `L]ca*t]ih` 文件（可以在解决方案资源管理器的 `?heajp` 文件夹中看到）。设计器显示一个拆分视图，画布显示在页面的顶部，底部的 XAML 标记显示在其下方。在设计器中的任意位置右键单击并选择 **查看代码**，将打开 `L]ca*t]ih` 文件的 C# 代码隐藏文件。

## 5.

检查解决方案是否构建无误。在解决方案资源管理器中导航到该网站。检查为您创建的两个页面文件（`=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oehranhecdp?heajpPaopL]ca*]olt` 和 `=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oehranhecdp?heajpPaopL]ca*dpi`）。这些测试页面包含使用 ASP.NET 标记或 HTML 标记在网页中托管 Silverlight 应用程序所需的管道。另请注意，该网站现在包含一个 `?heajp>ej` 文件夹，其中包含文件 `=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oehranhecdp?heajp*t]l`。此文件是将在主机网站中运行的已编译的 Silverlight 程序集。

## 6.

现在，您将向 `L]ca*t]ih` 文件添加一些 XAML 标记以布局控件。虽然您可以在 Visual Studio 中执行此操作，但 Expression Blend 提供了更好的以设计为导向的工具。您可以同时在 Visual Studio 和 Expression Blend 中处理同一个解决方案，以充分利用这两个环境的优势。打开 Expression Blend，然后在 **项目** 选项卡中单击 **打开项目**。导航到解决方案文件（`=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*ohj`），然后单击 **打开**。

## 7.

Expression Blend 屏幕分为三个区域：左侧是工具箱，中间是设计图面，右侧是选项选项卡。单击 **项目** 选项卡。所有解决方案文件都将在此选项卡中可见。导航到 `L]ca*t]ih` 文件并将其打开，使其显示在设计图面上。如果您单击 **拆分** 选项卡，您将能够在更改设计图面时查看创建的 XAML 标记。

![Image 54](img/index-254_1.jpg)

## 8.

默认情况下，XAML 包含一个用于布局内容的 `Cnè` 控件。您将在此网格中创建两行内容，第一行将包含两列。单击工具箱中的 **选择** 工具（工具箱中的第一个图标），然后双击画布中间。在 **对象和时间线** 窗格中，您可以看到名为 `H]ukqpNkkp` 的 `Cnè` 控件已被选中。

## 9.

注意设计图面上画布顶部和左侧的标尺。当您将鼠标沿左侧向下移动并沿顶部移动时，会出现一条橙色线并随鼠标移动。这条线表示单击鼠标时将创建 `Cnè` 行或列的位置。沿左边缘向下移动鼠标以创建两行，如图 7-3 所示。

**图 7-3.** *在 Grid 控件中创建两行后，Expression Blend 中的 Page.xaml 文件*

## 10.

注意 XAML 窗口中已创建的 `Nks@abejepekj` 标记。您希望这两行中的第二行通过将 `Daecdp` 属性设置为 `&` 来调整到剩余空间。这可以通过编辑 XAML 或单击第一行左边距旁边的小箭头图标来实现。

## 11.

通过双击工具箱中的 `Cnè` 控件（`Cnè` 控件位于工具箱底部向上三个图标处），将一个新的 `Cnè` 控件从工具箱添加到设计图面。从生成的 XAML 中删除 `Dknevkjp]h=hecjiajp`、`I]n)cej` 和 `Sèpd` 属性。在 XAML 窗口中，将标记 `Cnè*Nks9,` 添加到 `Cneèlement` 中，以明确声明此网格将出现在外部网格的第一行中。在 **对象和时间线** 窗格中双击新创建的 `Cnè` 控件，以便选中该网格（它将高亮显示为黄色）。

## 12.

在设计图面上，将鼠标移到顶部标尺区域，并在画布右边缘附近创建一列。将第一列设置为星号大小，这样当画布变宽时，第一列会拉伸以适合空间。

## 13.

通过在第一列的列内绘制一个 `Patp>kt` 控件以填充空间，将其从工具箱添加到第一行第一列。在 **属性** 选项卡中，将控件的名称设置为 `Oa]n_dPatp>kt`。从 **公共属性** 窗格中删除文本。将属性 `Cnè*?khqij9,` 添加到 `Patp>kt` XAML 中，以指定该控件将出现在父级 `Cnè` 的第一列中。

## 14.

对 `>qppkj` 控件重复上一步，但将其放置在第二列，将按钮命名为 `Oa]n_d>qppkj`，并将 `Patp` 属性设置为 `Ck`（`Patp` 属性可以在 **属性** 窗格的公共属性下找到）。整体 XAML 现在应如下所示。保存页面并关闭 Expression Blend。

```
8Qoan?kjpnkh
t6?h]oo9=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oehranhecdp?heajp*L]ca
tihjo9dppl6++o_dai]o*ie_nkokbp*_ki+sejbt+.,,2+t]ih+lnaoajp]pekj
tihjo6t9dppl6++o_dai]o*ie_nkokbp*_ki+sejbt+.,,2+t]ih

Sèpd931,Daecdp91,,:

8Cnèt6J]ia9H]ukqpNkkp>]_gcnkqj`9Sdepa:
  8Cnè*Nks@abejepekjo:
    8Nks@abejepekjDaecdp90,+:
    8Nks@abejepekjDaecdp9&+:
  8+Cnè*Nks@abejepekjo:

  8CnèCnè*Nks9,I]ncej93:
    8Cnè*?khqij@abejepekjo:
      8?khqij@abejepekjSèpd9&+:
      8?khqij@abejepekjSèpd91,+:
    8+Cnè*?khqij@abejepekjo:

    8Patp>ktCnè*?khqij9,t6J]ia9Oa]n_dPatp>kt+:
    8>qppkjCnè*?khqij9-t6J]ia9Oa]n_d>qppkj?kjpajp9Ck+:
  8+Cnè:
8+Cnè:
8+Qoan?kjpnkh:
```


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


**15.** 切换回 Visual Studio 并重新打开已编辑的 `L]ca*t]ih` 文件。您将要在底部行添加一个 `@]p]Cnè` 控件。打开 XAML 页面（显示 XAML 标记），并将光标放在名为 `H]ukqpNkkp` 的 `Cnè` 控件的结束 `Cnè` 标签之前。在工具箱中，双击 `@]p]Cnè` 控件以将其添加到 `H]ukqpNkkp` 控件中。Visual Studio 会自动在 XAML 标记顶部添加一个引用 `Ouopai*Sej`kso*?kjpnkho*@]p]` 程序集的 XML 命名空间。默认情况下，这将使用 XML 命名空间 `tihjo6`]p]` 进行引用。请注意，`@]p]Cnè` 控件的标记已添加到 XAML 底部附近，内容为 `8`]p]6@]p]Cnè: 8+`]p]6@]p]Cnè:`。

**16.** 为 `@]p]Cnè` 添加一个 `Cnè*Nks` 属性，使其位于网格的第二行。将 `@]p]Cnè` 控件命名为 `?qopkiano@]p]Cneà`，并将 `=qpkCajan]pa?khqijo` 属性设置为 `pnqa`。`@]p]Cnè` 标记现在应显示为 `8`]p]6@]p]Cnèt6J]ia9?qopkiano@]p]CnèCnè*Nks9-=qpkCajan]pa?khqijo9Pnqa:8+`]p]6@]p]Cnè:`。

**17.** 为了使 `@]p]Cnè` 能够绑定到您将从数据服务调用返回的数据，您需要在 `EpaioOkqn_a` 属性上设置绑定模式。将 `EpaioOkqn_a` 属性添加到 XAML 标记中，并将其设置为 `KjaS]u` 绑定。该属性应显示为 `EpaioOkqn_a9w>ejèjcIkà9KjaS]uy`。

**18.** 您将要为 `>qppkj` 控件添加一个点击事件处理程序。将光标移动到 `>qppkj` 控件标记中，并添加一个 `?he_g` 事件，按照 IntelliSense 的提示在代码中生成事件处理程序。选择“查看代码”以查看在 C# 中创建的事件处理程序 `Oa]n_d>qppkj[?he_g`。

**19.** 您需要在应用程序中引用 ADO.NET 数据服务 Silverlight 客户端库，以便能够调用数据服务。在解决方案资源管理器中，导航到 Silverlight 应用程序项目 `nabanaj_ao` 文件夹。右键单击该文件夹并选择“添加引用”。在出现的对话框的“.NET”选项卡中，选择 `Ouopai*@]p]*Oanre_ao*?heajp` 程序集，然后单击“确定”。

**20.** `=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]?heajp` 控制台应用程序项目已经包含一个名为 `?qopkian@]p]Oanre_a*_o` 的生成数据服务代理文件。将此文件复制到 Silverlight 应用程序中，以便应用程序可以为您的数据服务引用客户端代理。

**21.** 在 `L]ca*t]ih*_o` 代码隐藏文件中，添加一个 `using` 声明以使用 `?qopkianIkàh` 命名空间。这是客户端代理的命名空间。另外，添加一个命名空间以使用 `Ouopai*@]p]*Oanre_ao*?heajp` 命名空间。

**22.** 向代码中添加一个名为 `Ata_qpaOa]n_d` 的新方法，并更改按钮的点击事件处理程序，使其看起来像以下代码：

```
lner]parkeÒa]n_d>qppkj[?he_g$k^fa_poajàn(NkqpaÀrajp=ncoa%
w
++cappdapatpbnkipdaoa]n_dpatp^kt
opnejcoa]n_dPatp9Oa]n_dPatp>kt*Patp7
Ata_qpaOa]n_d$oa]n_dPatp%7
y
lner]parkeÀta_qpaOa]n_d$opnejcoa]n_dPatp%
w
++PK@K6Ata_qpaOa]n_ddana
y
```

**23.** 现在，您需要添加代码以通过客户端代理调用数据服务。为此，您将向 `Ata_qpaOa]n_d` 方法添加代码，该方法必须使用您将调用的回调方法 `KjOa]n_d?kilhapa` 异步调用数据服务。已实现的 `Ata_qpaOa]n_d` 方法的代码如下所示：

```
lner]parkeÀta_qpaOa]n_d$opnejcoa]n_dPatp%
w
++_na]pa_heajplnktu
?qopkianAjpepeaò]p]Oanre_a9jas?qopkianAjpepeao$
jasQne$?qopkian@]p]Oanre_a*or_(QneGej`*Nah]pera%%7
++mqanù]p]oanre_aqoejcHEJM
r]n_qopkiano9bnki_ej`]p]Oanre_a*?qopkiano*Atl]j`$O]hqp]pekj%
*Atl]j`$Cajàn%
sdana_*H]opJ]ia*?kjp]ejo$oa]n_dPatp%
oaha_p_7
@]p]Oanre_aMqanu8?qopkian:_qopkianMqanu9
$@]p]Oanre_aMqanu8?qopkian:%_qopkiano7
++ata_qpapdamqanu]ouj_dnkjkqohu
_qopkianMqanu*>acejAta_qpa$jas=ouj_?]hh^]_g$KjOa]n_d?kilhapa%(
_qopkianMqanu%7
y
rkèKjOa]n_d?kilhapa$E=ouj_Naoqhpnaoqhp%
w
++PK@K6D]j`hà]p]oanre_a_]hh^]_gdana
y
```

**24.** 在 `KjOa]n_d?kilhapa` 方法中，您将把搜索结果分配给一个 `?qopkiano` 集合属性，该属性将在您的代码中定义。此属性将通过将集合设置为 `@]p]Cnè` 控件的 `@]p]?kjpatp` 属性来处理与 `@]p]Cnè` 控件的数据绑定，以呈现数据。已实现的 `KjOa]n_d?kilhapa` 方法和 `?qopkiano` 属性的代码如下所示：

```
rkèKjOa]n_d?kilhapa$E=ouj_Naoqhpnaoqhp%
w
++Cap]nabanaj_apkpdaMqanu
@]p]Oanre_aMqanu8?qopkian:_qopkianMqanu9
$@]p]Oanre_aMqanu8?qopkian:%naoqhp*=ouj_Op]pa7
++]ooecjnaoqhpopk_qopkiano_khha_pekj*
?qopkiano9_qopkianMqanu*AjÀta_qpa$naoqhp%*PkHeop$%7
y
lq^he_Heop8?qopkian:?qopkiano
w
cap
w
napqnj$Heop8?qopkian:%?qopkiano@]p]Cnè*@]p]?kjpatp7
y
oap
w
?qopkiano@]p]Cnè*@]p]?kjpatp9r]hqa7
y
y
```

**25.** 生成解决方案并在浏览器中查看测试页。在文本框中输入文本 **smi**，然后单击“Go”按钮。数据服务查询的搜索结果应显示为绑定到 `@]p]Cnè`，如图 7-4 所示。

![Image 55](img/index-258_1.jpg)

**图 7-4.** *运行 Silverlight 客户端并查询数据服务*

**26.** 运行应用程序时，您会注意到 `@]p]Cnè` 没有正确显示诸如 `Cajàn` 和 `O]hqp]pekj` 等属性的值，因为这些不是 POCO 属性，并且默认情况下 `@]p]Cnè` 控件会将其值转换为字符串。要解决此问题，您需要关闭自动生成的列并显式定义列数据绑定。打开 `L]ca*t]ih` 文件标记。将 `=qpkCajan]pa?khqijo` 属性设置为 `b]hoa`，并为要在网格中返回的每个属性添加具有成员绑定的显式数据列。将 `@]p]Cnè` 控件标记更改为如下所示：

```
8`]p]6@]p]Cnèt6J]ia9?qopkiano@]p]CnèCnè*Nks9-
=qpkCajan]pa?khqijo9B]hoa
EpaioOkqn_a9w>ejèjcIkà9KjaS]uy
I]ncej9-,Sèpd921,Dknevkjp]h=hecjiajp9Habp:
8`]p]6@]p]Cnè*?khqijo:
8`]p]6@]p]CnèPatp?khqijDa]àn9?qopkianÈ
>ejèjc9w>ejèjc?qopkianÈy+:
8`]p]6@]p]CnèPatp?khqijDa]àn9BenopJ]ia
>ejèjc9w>ejèjcBenopJ]iay+:
8`]p]6@]p]CnèPatp?khqijDa]àn9H]opJ]ia
>ejèjc9w>ejèjcH]opJ]iay+:
```

![Image 56](img/index-259_1.jpg)

```
8`]p]6@]p]CnèPatp?khqijDa]àn9@]paKb>enpd
>ejèjc9w>ejèjc@]paKb>enpdy+:
8`]p]6@]p]CnèPatp?khqijDa]àn9Cajàn
>ejèjc9w>ejèjcCajàn*CajànJ]iay+:
8`]p]6@]p]CnèPatp?khqijDa]àn9O]hqp]pekj
>ejèjc9w>ejèjcO]hqp]pekj*O]hqp]pekj@ao_nelpekjy+:
8+`]p]6@]p]Cnè*?khqijo:
8+`]p]6@]p]Cnè:
```

**27.** 将 `Qoan?kjpnkh Sèpd` 和 `Daecdp` 属性分别更改为 750 和 500 像素，以便正确显示更大的 `@]p]Cnè` 结果。生成解决方案并在浏览器中查看测试页，再次搜索包含文本“smi”的姓氏。请注意 `Cajàn` 和 `O]hqp]pekj` 列如何显示正确的信息，并且列标题不再以属性名称命名。图 7-5 显示了正在运行的应用程序。

**图 7-5.** *定义自定义 DataGrid 列后的 Silverlight 应用程序*

在本练习中，您构建了一个简单的 Silverlight 应用程序，该应用程序使用数据服务来搜索客户。

### 总结

本章的目的不仅在于描述如何从 Silverlight 客户端应用程序使用 ADO.NET 数据服务，还在于让您思考何时应该应用 Silverlight 技术来为 Web 应用程序构建更丰富的用户体验，同样重要的是，何时应该应用其他技术，例如第 5 章中描述的服务器端 ASP.NET 或 AJAX 技术。



