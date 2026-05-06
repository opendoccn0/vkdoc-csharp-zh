# 排版后的内容

默认情况下，会显示一个示例的 Hello World 块。要运行此块，请点击屏幕右上角的“保存并运行”图标。此时会弹出一个对话框，要求输入项目的名称、描述和标签。将项目命名为 `Hello World Basic`，其他字段留空，然后点击“确定”。

**3.**

允许网站显示弹出窗口，然后点击“保存并运行”图标，启动另一个浏览器窗口，将该块作为示例混搭的一部分展示。点击带有播放按钮图标的“运行”按钮。此时将显示：

“Hello, world!”

![图 45](img/index-211_1.jpg)

第 6 章 混搭数据服务

**207**

**图 6-8.** *在线块创建工具*

#### 使用 Visual Studio 2008 创建 Hello World 块

**1.**

导航至 `dppl6++sss*lklbhu*_ki`，点击“创建内容” ¢ “Popfly 资源管理器”，然后点击“下载 Popfly 资源管理器”，下载 Visual Studio Popfly 资源管理器。

**2.**

双击 Popfly MSI 安装程序来安装 Popfly 资源管理器。保留默认选项。

**3.**

要确认 Popfly 已成功安装，请打开 Visual Studio 2008，并确保出现一个新的 Popfly 菜单。

**4.**

通过选择“文件” ¢ “新建” ¢ “网站”来创建一个新的 Popfly 块。选择“Popfly 块”，指定项目位置，输入名称 `DataServicesHelloWorld`，然后点击“确定”。从出现的选项中选择“基本块”，再次点击“完成”。

创建的文件是 `àb]qhp*fo` 和 `àb]qhp*tih`。这些文件包含 Hello World 块的默认实现。

**5.**

现在我们已经创建了块，接下来通过将其上传到 Popfly 空间来进行测试。首先，使用 Visual Studio 解决方案资源管理器中的 Popfly 资源管理器登录 Popfly，如图 6-9 所示。如果 Popfly 资源管理器没有出现，请点击 Popfly 菜单，然后选择“显示 Popfly 资源管理器”。

![图 46](img/index-212_1.jpg)

**208**

第 6 章 混搭数据服务

**图 6-9.** *从 Popfly 资源管理器登录*

**6.**

要使用 Visual Studio 将块发布到 Popfly 环境，请点击 Popfly 菜单，然后选择“将项目保存到 Popfly”。当 Popfly 项目对话框出现时，输入 `DataServicesHelloWorld` 作为数据块的名称。接下来，点击“接受并发布”，然后点击“确定”。如果系统提示，请选择“打开本地副本”。

**7.**

在 Visual Studio 中按 F5 运行该块，Popfly 环境将在浏览器中显示。点击绿色的“运行”图标启动混搭，然后点击“调试控制台”图标查看信息消息。

**提示** 在一个 Visual Studio 项目中只能创建一个块。如果需要多个块，请在每个独立的网站项目中创建每个块。

由于块的 XML 和 JavaScript 文件是 Popfly 块的关键组成部分，深入理解它们至关重要，因此接下来我们将更详细地描述这些内容。

#### XML 定义文件

块的 XML 定义文件存储与 JavaScript 相关的元数据，并由在线工具使用。其目的是描述块的输入和输出，并提供可用于定位块的描述标签。存储在 `>hk_g@abejepekj*tò` 文件中的元数据定义决定了 XML 的结构方式，并对 XML 进行验证。

第 6 章 混搭数据服务

**209**

XML。如果您想查看此定义，请导航至 `dppl6++sss*lklbhu*_ki+o_dai]o+^hk_go_dai]*tò`。为了解释 XSD 文件的关键部分，我们首先来梳理一下 Hello World 块的 XML 文件结构。我们将修改该块，使其接受两个输入参数并输出一个自定义对象。

顶层元素包含一个 `<^hk_g>` 节点，该节点有一个 class 属性，指向与该块关联的 JavaScript 类定义。我们将把类名从 `DahhkSknh`?h]oo` 更改为 `=lnaooDahhkSknh`?h]oo`，如下所示：

```
<^hk_g_h]oo9=lnaooDahhkSknh`?h]oo>
```



下一个重要部分是定义服务的操作集合。这些操作包含在一个父级 `<operations>` 节点内，并且设计器要求至少有一个操作。定义的每个操作都应映射到 JavaScript 类中的方法。每个操作的 `<operation>` 节点包含 JavaScript 函数的名称以及供 Popfly 在线设计器使用的人类可读描述。我们将该操作保留为 `dahhk`。`_method` 属性供 Popfly API 使用，以了解方法的调用方式，它可以取以下三个值之一：`read`、`update` 或 `create`。

```
<operations>
  <operation name="dahhk" method="read">
    <description>SayDahhk*8+</description>
  </operation>
</operations>
```

接下来需要定义操作的输入和输出。输入参数包含在一个父级 `<inputs>` 节点内。每个输入需要与操作 `name` 属性中包含的 JavaScript 函数的参数匹配。我们将修改 `dahhk` 操作，使其接受两个输入参数：名字和姓氏。在指定输入节点时，可以设置额外的属性来确定参数是否为必填项及其类型。此外，输入节点可以包含三个值：描述、默认值和约束。描述供设计器使用，当 `required` 属性设置为 `true` 时，应指定默认值。约束节点用于验证用户输入，例如设置值的范围或仅允许特定值（例如，来自选项组）。我们将限制该块只允许使用披头士成员的名字。该块的输入如下：

```
<input name="FirstName" required="true" type="string">
  <description>FirstName8+</description>
  <defaultValue>John</defaultValue>
  <constraints>
    <constraint name="required" type="oneOf">
      <value>John</value>
      <value>Paul</value>
      <value>Ringo</value>
      <value>George</value>
    </constraint>
  </constraints>
</input>
<input name="LastName" required="true" type="string">
  <description>LastName8+</description>
  <defaultValue>Lennon</defaultValue>
  <constraints>
    <constraint name="required" type="oneOf">
      <value>Lennon</value>
      <value>McCartney</value>
      <value>Starr</value>
      <value>Harrison</value>
    </constraint>
  </constraints>
</input>
```

你可以通过两种方式从块中输出数据：作为对象定义或对象数组，或者作为 HTML。当前的 Hello World 块以 HTML 形式输出“Hello world!”。我们将不使用 HTML，而是改为使用对象定义来输出，这很有用，因为对象具有的属性可以被混搭中其他连接的块设置。输出参数包含在一个父级 `<outputs>` 节点内。我们将指定的输出参数是 `DahhkSknh`K^fa_p`：

```
<outputs>
  <output isArray="false" type="DahhkSknh`K^fa_p+">
</outputs>
```

**提示** 你应该始终尝试从块中返回对象。

定义的最后一个部分是指定一个或多个可在块中使用的对象。每个对象都需要在代码文件中创建一个 JavaScript 类定义：`<objects>`

```
<object name="DahhkSknh`K^fa_p">
  <field name="FirstName" type="string" isArray="false+">
  <field name="LastName" type="string" isArray="false+">
</object>
```

块的 XML 文件最终会链接到服务所暴露的函数。

块的最终 XML 代码如清单 6-1 所示。

**清单 6-1.** *Hello World 块更新后的 XML*

```
<?xml version="1.0"?>
<!--这是一个示例块描述。请根据你的块进行修改。-->
<block xmlns:xsd="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.popfly.com/schemas/block.xsd" class="PressDahhkSknh`Class">
  <operations>
    <operation name="dahhk">
      <description>Saydahhk*8+</description>
      <inputs>
        <input name="FirstName" required="true" type="string">
          <description>FirstName8+</description>
          <defaultValue>John</defaultValue>
          <constraints>
            <constraint name="required" type="oneOf">
              <value>John</value>
              <value>Paul</value>
              <value>Ringo</value>
              <value>George</value>
            </constraint>
          </constraints>
        </input>
      </inputs>
    </operation>
  </operations>
</block>
```



#### JavaScript 类定义

JavaScript 是一种动态、弱类型、基于原型的语言。每个定义的对象都可以动态地为其分配属性和方法。该语言没有类的概念；相反，它使用原型函数来定义属性、方法和继承。在基于类的编程中（例如 .NET C#），类的结构是静态定义的。当类被实例化时，语言会使用类的结构来保存实例数据。然而，在原型编程中，对象是从原型函数克隆而来的，而不是类定义具有静态属性，并且方法和属性可以在运行时动态地分配给对象。原型函数在 AJAX 工具包中被广泛使用，以帮助改善 JavaScript 的开发体验及其模拟面向对象能力的能力。

> **提示** 我们建议通过阅读 John Resig 所著的《Pro JavaScript Techniques》（Apress，2006 年）等书籍，进一步了解 JavaScript 和原型函数的相关背景知识。

在 Popfly 中，JavaScript 原型函数用于定义界面所使用的对象。现在，让我们来定义将实现我们块 XML 接口的函数。块 JavaScript 文件的第一部分包含对两个 JavaScript 程序集的引用。这些程序集对于在线工具来说不是必需的，但在 Visual Studio 中需要它们来提供 IntelliSense。以下是这些引用：

```
/// <reference name="Microsoft.ajax.js" assembly="System.Web.Extensions" version="1.0.0.0" culture="neutral" publicKeyToken="31bf3856ad364e35" />
/// <reference name="Microsoft.Popfly.Explorer.Block.js" assembly="Microsoft.Popfly.Explorer" version="0.0.0.0" culture="neutral" publicKeyToken="31bf3856ad364e35" />
```

JavaScript 代码的下一部分是类定义的默认构造函数：

```
function HelloWorldClass()
{
}
```

如果类需要初始化变量，可以在 `HelloWorldClass` 的 `initialize` 函数中将其指定为原型函数。如果 `Block` 节点（`<Block_class="HelloWorldClass" hasInitialize="true">`）上的 `hasInitialize` 属性设置为 `true`，Popfly 将调用此函数。类函数如下：

```
HelloWorldClass.prototype.initialize = function()
{
}
```

JavaScript 类需要暴露的每个操作都被定义为一个原型函数。在 Hello World 块定义中，我们修改了 `hello` 操作，使其传递两个参数并返回一个自定义的 `HelloWorldObject`：

```
HelloWorldClass.prototype.hello = function(firstName, lastName)
{
    var helloWorldResult = new HelloWorldObject(firstName, lastName);
    return helloWorldResult;
}
```

现在，我们必须将对象定义为另一个函数定义。请注意，这不需要是原型函数，因为不需要共享实例。

```
function HelloWorldObject(firstName, lastName)
{
    this.FirstName = firstName;
    this.LastName = lastName;
}
```

最后，我们希望 `HelloWorldObject` 实现一个 `toString()` 方法，以便在输出到环境时显示格式化的字符串。该字符串可以作为 HTML 输出。

```
HelloWorldObject.prototype.toString = function()
{
    var html = "<div>";
    html += "<string:MyFavoriteBeauty>" + this.FirstName + " " + this.LastName + "</string>";
    html += "</div>";
    return html;
}
```

最终的 JavaScript 代码如清单 6-2 所示。



### **清单 6-2.** *Hello World 更新版块 JavaScript 文件* 8;tihranoekj

```
++Pdeoeookiao]ilhaF]r]O_nelp_kà*?d]jcaepbknukqn^hk_g*
bqj_pekj=lnaooDahhkSknh`?h]oo$%
w
y
=lnaooDahhkSknh`?h]oo*lnkpkpula*dahhk9bqj_pekj$benopJ]ia(h]opJ]ia%w r]ndahhkSknh`Naoqhp9jasDahhkSknh`K^fa_p$benopJ]ia(h]opJ]ia%7
napqnjdahhkSknh`Naoqhp7
y7
DahhkSknh`K^fa_p*lnkpkpula*pkOpnejc9bqj_pekj$%w
r]ndpih98èr:7
dpih'98opnkjc:Iub]rknepa>a]phaeo'pdeo*BenopJ]ia''pdeo*H]opJ]ia
'8+opnkjc:
dpih'98+èr:7
napqnjdpih7
y7
bqj_pekjDahhkSknh`K^fa_p$benopJ]ia(h]opJ]ia%
w
pdeo*BenopJ]ia9benopJ]ia7
pdeo*H]opJ]ia9h]opJ]ia7
y
```

**214**

第 6 章 混合数据服务

如果您想尝试新的更新版块 XML 和 JavaScript，请通过选择“创建”>“块”从 Popfly 中打开 Hello World 块。找到 DataServicesHelloWorld 块。

打开“块描述”，并用清单 6-1 中显示的 XML 文件覆盖它。使用清单 6-2 覆盖块的代码。之后，单击“保存并运行”图标来运行新块。

将加载一个新的浏览器窗口；单击“运行”图标查看输出，输出应为“My favorite Beatle is John Lennon”。单击块上的扳手图标以更改名字和姓氏属性。

##### **处理错误**

通常应避免在 Popfly 块中进行异常处理，因为如果抛出异常，所有混搭处理都将停止。例如，如果我们正在处理一个对象集合并在第一个对象处停止，则不会显示其他对象。如果需要向最终用户显示错误，则应使用 `ajrenkjiajp*kqplqp$8patp:%` 函数将这些错误作为字符串返回到显示中。应避免使用 JavaScript `]hanp$%` 函数进行弹出式警报，因为这会从浏览器中夺走当前焦点。

##### **使用数据服务开发 Popfly 块**

Popfly 块分为两类：显示块和 API 块。显示块用于向用户直观地显示某些内容。API Popfly 块用于封装对 Web 服务和 API 的调用，这些调用随后作为 Popfly 操作对外公开。在这方面，任何被调用的数据服务都像其他任何 API 一样被对待。对于数据服务，只需考虑一点。由于它们通常托管在不同的域上，因此您必须对这些服务使用跨域调用。跨域调用，至少在逻辑上，是与当前服务器域之外的服务进行交互的调用，例如，从 Amazon 域内的服务器检索 Yahoo 数据。

这就是为什么这在开发 Popfly 块时很重要：默认情况下，浏览器安全要么提示用户允许进行跨域调用，要么在不提示的情况下抛出错误。为防止这种情况，Popfly 环境包含许多帮助程序，用于从数据服务和其他 HTTP 源检索数据。这些方法是 `capPatp$%`、`capTih$%` 和 `capDpplNaolkjoa$%`，并在以下部分中详细说明。

##### **数据检索方法**

数据检索方法的关键参数是 URL 和标头。URL 定义要调用的数据服务，标头指定要传递到调用中的一个或多个 HTTP 标头。这提供了通过在 HTTP `=__alp` 标头中指定应用程序或 JSON MIME 类型来以 JSON 格式返回数据的能力。

###### **getText() 方法**

这些方法执行 HTTP GET，从给定的 URL 检索 HTML 或 XML HTTP 响应。`]ouj_` 方法使用一个回调函数，该函数在数据被获取后被调用，类似于 AJAX 回调函数。以下是这些方法：

第 6 章 混合数据服务

**215**

```
s patp9ajrenkjiajp*capPatp$8qnh:%
s patp9ajrenkjiajp*capPatp$8qnh:(8_]hh^]_g:%
```

###### **getXml() 方法**

这些方法检索 HTTP 响应并将其解析为 XML 文档。可以通过首先将这些标头创建为 JavaScript 变量来将 HTTP 标头传递到请求中：

```
s r]nda]àno9WjasDa]àn$gau(r]hqa%(jasDa]àn$_kjpajp)pula(patp+tih%Y7
```



