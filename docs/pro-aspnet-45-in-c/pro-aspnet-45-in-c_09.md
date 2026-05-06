# 第 41 章

![image](img/frontdot.jpg)

## 客户端验证

在第 34 章中，我们向您展示了如何将验证属性与模型绑定功能结合使用，以确保用户在创建模型对象时提交有效数据。如果数据有任何问题，表单会连同问题摘要一起再次显示给用户。然后用户可以纠正问题并重新提交数据。

在我们之前的示例中，来自服务器的验证反馈看起来响应迅速，因为浏览器和服务器位于同一设备上。在已部署的应用程序中，浏览器提交表单并获取验证错误可能需要几秒钟时间。例如，网络可能存在延迟，或者服务器可能过载。用户必须纠正错误并重新提交数据，这又需要几秒钟，并且可能会暴露出更多错误。

这被称为*服务器端验证*。它很快就会让用户感到繁琐和沮丧。服务器端验证效率也很低——我们必须为每次提交接收并处理所有表单数据，并每次都返回一个完整的 HTML 文档，以及用户的数据值和验证消息。

在本章中，我们将向您展示 ASP.NET 的*客户端验证*功能，这是在将表单提交到服务器之前，在浏览器内使用 JavaScript 执行验证的过程。客户端验证为用户提供关于其提供数据有效性的即时反馈，并避免了提交-纠正式的数据输入方式。

![image](img/sq.jpg) **警告** 客户端验证是对服务器端验证的补充，而非替代。您*必须*仍然执行服务器端验证，因为恶意用户可以通过在浏览器中禁用 JavaScript 或手动构造 POST 请求来轻松绕过客户端验证过程。

### 准备示例项目

我们将继续使用我们在第 39 章中创建的`ClientDev`项目，但我们需要为本章涵盖的主题进行一些更改。首先，我们需要向`Product`模型类添加一些验证属性，以指定我们想要强制执行的约束。您可以在清单 41-1 中看到我们应用的属性。

***[清单 41-1]*** 将验证属性应用于`Models/Product.cs`文件

```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace ClientDev.Models {
    [Serializable]
    public class Product {
        public int ProductID { get; set; }

        [Required]
        [StringLength(20, MinimumLength=5)]
        public string Name { get; set; }

        public string Description { get; set; }

        [Required]
        [Range(1, 100000)]
        public decimal Price { get; set; }

        [Required]
        public string Category { get; set; }
    }
}
```

我们应用了`Required`、`StringLength`和`Range`属性，所有这些属性我们都在第 34 章中描述过。简而言之，我们使用`Required`属性来指定必须提供`Name`、`Price`和`Category`属性的值；我们使用`StringLength`属性来指定`Name`属性的值必须在 5 到 20 个字符之间；我们使用`Range`属性来指定`Price`属性的值应在 1 到 10000 之间。

我们创建了一个名为`CreateProduct.aspx`的 Web 表单，其内容如清单 41-2 所示。

***[清单 41-2]*** `CreateProduct.aspx`文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CreateProduct.aspx.cs" Inherits="ClientDev.CreateProduct" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        th { text-align: left; }
        td[colspan="2"] { text-align: center; padding: 10px 0; }
        .error { color: red; }
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ValidationSummary runat="server" CssClass="error" />
        <table>
            <tr>
                <td>Name:</td>
                <td><input id="Name" runat="server"/></td>
            </tr>
            <tr>
                <td>Category:</td>
                <td><input id="Category" runat="server"/></td>
            </tr>
            <tr>
                <td>Price:</td>
                <td><input id="Price" runat="server"/></td>
            </tr>
            <tr><td colspan="2"><button type="submit">Create</button></td></tr>
            <tr><th>ID</th><th>Name</th><th>Category</th><th>Price</th></tr>
            <asp:Repeater runat="server"
                    ItemType="ClientDev.Models.Product" SelectMethod="GetCreated">
                <ItemTemplate>
                    <tr>
                        <td><%#: Item.ProductID %></td>
                        <td><%#: Item.Name %></td>
                        <td><%#: Item.Category %></td>
                        <td><%#: Item.Price.ToString("F2") %></td>
                    </tr>
                </ItemTemplate>
            </asp:Repeater>
        </table>
    </form>
</body>
</html>
```

此 Web 表单包含用于收集值以创建新`Product`对象的`input`元素。这些`input`元素包含在一个`table`元素中，我们还使用该`table`元素来容纳一个`Repeater`控件，我们将使用该控件来显示所创建数据对象的详细信息。我们还包含了一个`ValidationSummary`控件来显示模型绑定错误。您可以在清单 41-3 中看到我们如何连接`input`元素和`Repeater`控件的输出，该清单显示了代码隐藏类。

***[清单 41-3]*** `CreateProducts.aspx.cs`文件的内容

```csharp
using System;
using System.Collections.Generic;
using System.Web.ModelBinding;
using ClientDev.Models;
using ClientDev.Models.Repository;

namespace ClientDev {
    public partial class CreateProduct : System.Web.UI.Page {
        private List<Product> CreatedProducts;

        protected void Page_Load(object sender, EventArgs e) {
            CreatedProducts = (List<Product>)ViewState["data"] ??
```



```csharp
new List<Product>();
if (IsPostBack) {
    Product newProd = new Product();
    TryUpdateModel<Product>(newProd,
        new FormValueProvider(ModelBindingExecutionContext));
    if (ModelState.IsValid) {
        new Repository().AddProduct(newProd);
        CreatedProducts.Add(newProd);
        ViewState["data"] = CreatedProducts;
        DataBind();
    }
}
public IEnumerable<Product> GetCreated() {
    return CreatedProducts;
}
```

我们在 `Page_Load` 方法中执行手动模型绑定，以填充 `Product` 对象的属性，并使用视图状态来跟踪添加到存储库中的 `Product` 对象。我们利用视图状态数据为中继器控件提供数据。所有这些技术在前面的章节中均已介绍：模型绑定见第 34 章，视图状态见第 32 章，`Repeater` 控件见第 36 章。

最终生成的 Web Form 允许用户为存储库创建 `Product` 对象，并根据应用于 `Product` 类的验证属性对用户提供的数据进行验证，如图 Figure 41-1 所示。

![9781430242543_Fig41-01.jpg](img/9781430242543_Fig41-01.jpg)

Figure 41-1. 使用 CreateProduct.aspx Web Form 创建 Product 对象

![image](img/sq.jpg) **注意** 请记住，示例项目的存储库数据存储在内存中，当应用程序停止或重启时，更改将丢失。有关如何使用 SQL 数据库设置持久化存储库的详细信息，请参阅第 6 章。

`CreateProduct.aspx` Web Form 是服务器端验证的典型示例。我们已将验证属性应用于 `Product` 类。这些属性定义的策略会在表单数据提交到服务器时应用于用户提供的数据。

## 安装 JavaScript 包

对于客户端验证，我们需要安装一个 JavaScript 库。从 `Visual Studio Project` 菜单中选择 `Manage NuGet Packages`，然后在 `Online` 部分找到 `Microsoft jQuery Unobtrusive Validation` 包。此包依赖于 jQuery（我们已经安装）和 `jQuery.Validation` 包。

## 创建验证脚本包

在本章中，我们需要在 Web Form 中包含 jQuery、jQuery Validation 和 Microsoft Unobtrusive Validation JavaScript 库，因此我们定义了一个新的脚本包，如 Listing 41-4 所示。

**Listing 41-4.** 在 `App_Start/BundleConfig.cs` 文件中添加新的脚本包

```csharp
using System.Web;
using System.Web.Optimization;
using System.Web.UI;

//namespace ClientDev.App_Start { namespace ClientDev {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {

            Bundle jquery = new CdnScriptBundle("~/bundle/jquery")
                .CdnInclude("~/Scripts/jquery-{version}.js",
                    " http://ajax.aspnetcdn.com/ajax/jQuery/jquery-{version}.min.js ");

            Bundle jqueryui = new ScriptBundle("~/bundle/jqueryui");
            jqueryui.CdnPath =
                " http://ajax.aspnetcdn.com/ajax/jquery.ui/1.10.2/jquery-ui.min.js ";
            jqueryui.Include("~/Scripts/jquery-ui-{version}.js");

            Bundle validation = new ScriptBundle("~/bundle/validation")
                .Include("~/Scripts/jquery-{version}.js",
                    "~/Scripts/jquery.validate.js",
                    "~/Scripts/jquery.validate.unobtrusive.js");

            Bundle basicStyles = new StyleBundle("~/bundle/basicCSS")
                    .Include("~/MainStyles.css", "~/ErrorStyles.css");

            Bundle jqueryUIStyles = new StyleBundle("~/Content/themes/base/jqueryUICSS")
                    .IncludeDirectory("~/Content/themes/base", "*.css");

            bundles.UseCdn = true;

            ScriptManager.ScriptResourceMapping.AddDefinition("jquery",
                new ScriptResourceDefinition { Path = "~/bundles/jquery" });

            bundles.Add(jquery);
            bundles.Add(jqueryui);
            bundles.Add(validation);
            bundles.Add(basicStyles);
            bundles.Add(jqueryUIStyles);
        }
    }
}
```

## 使用 HTML5 验证

执行客户端验证最简单的方法是让浏览器利用 HTML5 新增的 `input` 元素验证功能为你完成。在 Listing 41-5 中，你可以看到我们如何更改了 `CreateProduct.aspx` Web Form 中的 `input` 元素。

**Listing 41-5.** 在 `CreateProduct.aspx` 文件中使用 HTML5 表单验证

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CreateProduct.aspx.cs" Inherits="ClientDev.CreateProduct" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        th { text-align: left; }
        td[colspan="2"] { text-align: center; padding: 10px 0; }
        .error { color: red; }
    </style>
    <%: System.Web.Optimization.Scripts.Render("~/bundle/jquery") %>
    <script>
        $(document).ready(function () {
            $("button").click(function (e) {
                var inputElem = $("#Name")[0];
                if (inputElem.checkValidity() && !inputElem.validity.customError) {
                    var length = inputElem.value.length;
                    if (length < 5 || length > 20) {
                        inputElem.setCustomValidity("名称必须为 5-20 个字符");
                    }
                } else {
                    inputElem.setCustomValidity("");
                }
            });
        });
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ValidationSummary runat="server" CssClass="error" />
        <table>
            <tr>
                <td>名称：</td>
                <td><input id="Name" runat="server" required="required" /></td>
            </tr>
            <tr>
                <td>类别：</td>
                <td><input id="Category" runat="server" required="required" /></td>
            </tr>
            <tr>
                <td>价格：</td>
                <td><input type="number" min="1" max="100000" required="required"
                    id="Price" runat="server"/></td>
            </tr>
            <tr><td colspan="2"><button type="submit">创建</button></td></tr>
            <tr><th>ID</th><th>名称</th><th>类别</th><th>价格</th></tr>
            <asp:Repeater runat="server"
                    ItemType="ClientDev.Models.Product" SelectMethod="GetCreated">
                <ItemTemplate>
                    <tr>
                        <td><%#: Item.ProductID %></td>
                        <td><%#: Item.Name %></td>
                        <td><%#: Item.Category %></td>
                        <td><%#: Item.Price.ToString("F2") %></td>
                    </tr>
                </ItemTemplate>
            </asp:Repeater>
        </table>
    </form>
</body>
</html>
```

我们使用了 HTML 表单验证的三个不同方面来达到预期效果。第一种验证是应用 `required` 属性，如下所示：

```html
...
<td><input id="Name" runat="server" required="required"/></td>
...
```

当存在 `required` 属性时，除非用户提供了值，否则会阻止表单提交。如果用户尝试提交表单，浏览器将高亮显示该字段并提醒用户注意问题。



`required`属性确保存在一个值，但它并不强制对该值施加任何限制。这引出了第二种验证形式，即使用 HTML5 中定义的新`type`属性值之一：

```
...
<td><input type="number" min="1" max="100000" required="required" 
    id="Price" runat="server"/></td>
...
```

我们已将`required`属性应用于`Price`元素，同时将`type`属性设置为`number`，这意味着除非提供了数值，否则浏览器将不允许提交表单。我们可以使用`min`和`max`属性指定有效值的范围。HTML5 定义了许多不同的`type`属性值，你可以从`http://dev.w3.org/html5/markup`获取完整详细信息。（我们未列出所有类型，因为它们与 ASP.NET 仅间接相关，并且正如我们稍后将解释的，我们目前不建议使用此功能。）

最后一种验证形式需要 JavaScript，可以在我们添加到 Web Form 的`script`元素中看到：

```
...
<script>
    $(document).ready(function () {
        $("button").click(function (e) {
            var inputElem = $("#Name")[0];
            if (inputElem.checkValidity() && !inputElem.validity.customError) {
                var length = inputElem.value.length;
                if (length < 5 || length > 20) {
                    inputElem.setCustomValidity("Name must be 5-20 characters");
                }
            } else {
                inputElem.setCustomValidity("");
            }
        });
    });
</script>
...
```

HTML5 DOM API 为`input`元素定义了一些有用的属性和函数，允许我们使用 JavaScript 执行自定义验证。`checkValidity`函数检查用户输入的值，`validity`属性提供了一种检查不同错误条件的方法，而`setCustomValidity`函数允许我们通过提供错误消息来设置自定义错误条件（我们通过再次调用该函数并传入空字符串来清除错误）。将这些与一些基本的 jQuery 结合使用，可以在用户尝试提交表单时，对`Name`属性的`input`元素强制执行字符串长度要求。

你可以通过启动应用程序，请求`CreateProduct.aspx` Web Form，并为表单字段输入一些错误数据（或根本不输入数据）来查看我们创建的效果。当你单击`Create`按钮时，表单字段将高亮显示，并且一条消息将显示当前聚焦的输入元素的问题，如图 41-2 所示。

![9781430242543_Fig41-02.jpg](img/9781430242543_Fig41-02.jpg)

图 41-2. 使用 HTML5 表单验证

毫无疑问，HTML5 表单验证是数据验证的未来，但目前 HTML5 的实现尚不一致，无法完全可靠，并且许多用户尚未升级到支持 HTML5 的浏览器。我们是此 HTML5 功能的忠实粉丝，但它还不是一个完整的客户端验证解决方案。

更糟糕的是，旧版浏览器会忽略验证属性并直接提交表单，这将触发服务器端验证。这意味着你可以在项目中仅使用 HTML5 表单验证，但你会发现许多用户无法从客户端验证中受益（尽管支持 HTML5 的浏览器正变得越来越普及）。

支持 HTML5 的浏览器在实现`input`元素功能方面存在一些差异。例如，IE10 不会明显改变`type`为`number`的`input`元素的外观，但会直接删除任何无效值。Google Chrome 会显示一个数字微调框，这更有帮助，但很难对其应用 CSS 样式。

随着功能实现变得更加完整，并且针对每种验证类型的最佳方法达成普遍共识，这些行为会随着每次浏览器更新而变化。但在 HTML5 稳定之前，我们不建议在实际项目中将这些功能作为唯一的客户端验证解决方案。

在更基础的层面上，使用 HTML5 验证功能需要我们重复验证策略，而我们已经使用`Product`类中的验证属性表达了该策略。这意味着我们必须负责保持它们的同步和一致，否则用户在提交表单数据前后将获得不同的验证结果。这种重复是我们将在客户端验证中反复提及的一个主题，为了解决这个问题，我们将在本章后面创建一个自定义控件。

## 使用内置验证控件

ASP.NET 框架包含不依赖于 HTML5 且可在任何浏览器中工作的客户端验证功能。在清单 41-6 中，你可以看到我们如何应用了丰富的控件以及 ASP.NET 提供的验证功能。

***清单 41-6***. 在`CreateProduct.aspx`文件中使用 ASP.NET 验证功能

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CreateProduct.aspx.cs" Inherits="ClientDev.CreateProduct" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        th { text-align: left; }
        td[colspan="2"] { text-align: center; padding: 10px 0; }
        .error { color: red; }
    </style>
    <%: System.Web.Optimization.Scripts.Render("~/bundle/validation") %>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ValidationSummary runat="server" CssClass="error" />
        <table>
            <tr>
                <td>名称：</td>
                <td><input id="Name" runat="server" /></td>
                <td>
                    <asp:RequiredFieldValidator ControlToValidate="Name" runat="server"
                        ErrorMessage="必须提供名称" Text="*" CssClass="error" />
                </td>
            </tr>
            <tr>
                <td>类别：</td>
                <td><input id="Category" runat="server" /></td>
                <td>
                    <asp:RequiredFieldValidator ControlToValidate="Category"
                        runat="server" ErrorMessage="必须提供类别"
                        Text="*" CssClass="error" />
                </td>
            </tr>
            <tr>
                <td>价格：</td>
                <td><input id="Price" runat="server"/></td>
                <td>
                    <asp:RequiredFieldValidator ControlToValidate="Price" runat="server"
                       ErrorMessage="必须提供价格" Text="*" CssClass="error" />
                    <asp:RangeValidator ControlToValidate="Price" runat="server"
                       MinimumValue="1" MaximumValue="100000"
                       ErrorMessage="价格必须在 1-100000 之间" Text="*" CssClass="error" />
                </td>
            </tr>
            <tr>
                <td colspan="2">
                    <input type="submit" value="创建" runat="server"/>
                 </td>
            </tr>
            <tr><th>ID</th><th>名称</th><th>类别</th><th>价格</th></tr>
            <asp:Repeater runat="server"
                    ItemType="ClientDev.Models.Product" SelectMethod="GetCreated">
                <ItemTemplate>
                    <tr>
                        <td><%#: Item.ProductID %></td>
                        <td><%#: Item.Name %></td>
                        <td><%#: Item.Category %></td>
                        <td><%#: Item.Price.
```



`ToString("F2")` `%></td>` `</tr>` `</ItemTemplate>` `</asp:Repeater>` `</table>` `</form>` `</body>` `</html>`

我们需要做两项准备工作。第一项是添加我们在本章开头定义的验证包，第二项是将标准的按钮控件替换为服务器端的 `input` 元素。我们本也可以使用 `Button` 控件，但 `button` 元素无法正常工作，因为我们需要 ASP.NET 添加一些 JavaScript 事件处理代码——它只对 `input` 元素执行此操作。

完成这些更改后，我们就可以使用*验证控件*了，这些控件是我们添加到标记中，用于对 `input` 元素执行验证的。我们使用了两个验证控件：`RequiredFieldValidator` 确保用户提供了值，`RangeValidator` 确保用户提供的值在指定的范围内。

验证控件有一些不错的特性。例如，它们能与验证摘要无缝集成，显示客户端验证错误。你可以通过启动应用程序，请求 `CreateProduct.aspx` Web 窗体，并在不向 `input` 元素输入任何数据的情况下提交表单来看到这一点。我们使用 `ErrorMessage` 属性指定的错误消息会由 `ValidationSummary` 控件生成的元素显示出来，无需我们做任何额外工作，如图 41-3 所示。你还可以看到，我们使用 `Text` 属性指定的字符串会显示在标记中添加每个验证控件的位置。（我们指定了一个星号。）

![9781430242543_Fig41-03.jpg](img/9781430242543_Fig41-03.jpg)

图 41-3. 使用 ASP.NET 框架验证控件

![image](img/sq.jpg) **提示** 如果收到关于 `call` 属性的错误消息，请清除浏览器缓存并重新开始。

然而，这些控件也有很多不足之处。首先，我们必须使用多个控件来应用验证策略的不同方面。由于验证控件通过生成隐藏的 `span` 元素来工作，我们最终可能会遇到一些布局问题。要查看布局问题的示例，请在 `Price` 字段中输入值 `0` 并单击按钮。这将触发 `RangeValidator` 控件的响应，如图 41-4 所示。

![9781430242543_Fig41-04.jpg](img/9781430242543_Fig41-04.jpg)

图 41-4. 验证控件布局的对齐问题

`RangeValidator` 控件显示的星号与已激活的其他控件显示的星号未对齐。这是因为 `Price` 字段的 `RequiredFieldValidator` 控件生成的隐藏 `span` 元素尚未显示，但它仍在布局中占据空间。这可以通过一些仔细的 CSS 或 JavaScript 来修复，但我们更愿意利用我们的 JavaScript 技能来创建一个更直接的解决方案，如本章后面所示。

验证控件最严重的问题是它们还会强制执行服务器端验证。在 ASP.NET 包含模型绑定之前，这很有意义，但现在却难以处理。如果浏览器禁用了 JavaScript，并且表单数据直接发布到服务器，则客户端验证支持会被绕过。用户数据会由验证控件*和*验证属性进行验证，如图 41-5 所示，从而导致重复的验证错误。

![9781430242543_Fig41-05.jpg](img/9781430242543_Fig41-05.jpg)

图 41-5. 重复的验证警告

这种情况仅在禁用 JavaScript 时发生，但很多用户没有启用 JavaScript，尤其是企业用户和对安全问题特别敏感的用户。

最后，与 HTML5 验证属性一样，验证控件要求我们在两个地方重复验证策略——我们想要应用服务器端验证的模型类，以及 Web 窗体标记中，以便我们可以使用客户端验证功能。我们可以从 `Product` 类中移除验证属性，但这会削弱我们对模型绑定功能的使用，并要求我们在允许创建或编辑 `Product` 数据对象的每个 Web 窗体中添加验证控件——这恰恰是我们希望避免的进一步重复。

基于所有这些原因，我们不使用验证控件，并且建议你也避免使用它们。但是，如果你想了解有关这些控件如何工作的更多信息，可以访问 `http://msdn.microsoft.com/en-us/library/bwd43d0x(v=vs.100).aspx`。

## 直接应用验证属性

验证控件的客户端支持是通过创建具有特殊属性的元素来实现的。例如，以下是上一节中我们应用于 `Name` 属性的 `input` 元素的 `RequiredFieldValidator` 控件生成的 HTML 元素：

```
...
<span data-val-controltovalidate="Name" data-val-errormessage="必须提供名称"
    data-val-isvalid="False" id="ctl03" class="error" data-val="true"
    data-val-evaluationfunction="RequiredFieldValidatorEvaluateIsValid"
    data-val-initialvalue="">*</span>
...
```

验证控件生成带有数据属性的元素，这些属性由 `jquery.validate.unobtrusive.js` 文件（由 `Microsoft jQuery Unobtrusive Validation` 包添加）中的 JavaScript 使用，并由 `jquery.validate.js` 文件（由 `jQuery.Validation` 包添加）中的代码使用，这两个文件都是我们在本章开头使用 NuGet 安装的。

![image](img/sq.jpg) **提示** 只有 jQuery Validation 库的部分功能通过 Microsoft 的非侵入式验证库公开。还有许多其他值得探索的功能，本章未作描述。你可以在 `http://docs.jquery.com/Plugins/Validation` 获取完整详细信息，Adam 在他的书 *Pro jQuery*（同样由 Apress 出版）中提供了工作示例。

我们可以通过直接使用 JavaScript 库，并跳过通过验证控件生成配置元素的中间步骤，来改善我们的客户端验证体验。在清单 41-7 中，你可以看到我们如何更新了 `CreateProduct.aspx` Web 窗体，以直接使用 JavaScript 库。

***清单 41-7***. 将 `jQuery.Validation` 库直接应用于 `CreateProduct.aspx` 文件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CreateProduct.aspx.cs" Inherits="ClientDev.CreateProduct" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        th { text-align: left; }
        td[colspan="2"] { text-align: center; padding: 10px 0; }
        .error { color: red; }
        .input-validation-error { border: medium solid red;}
    </style>
    <%: System.Web.Optimization.Scripts.
```



```html
Render("~/bundle/validation")
```

```html
</head>
<body>
    <form id="form1" runat="server">
        <div id="errorSummary" data-valmsg-summary="true" class="error">
            <ul><li style="display:none"></li></ul>
            <asp:ValidationSummary runat="server" CssClass="error" />
        </div>
        <table>
            <tr>
                <td>名称：</td>
                <td>
                    <input id="Name" runat="server"
                        data-val="true" data-val-required="请提供名称"
                        data-val-length="名称长度为 5-20 个字符"
                        data-val-length-min="5" data-val-length-max="20" />
                </td>
            </tr>
            <tr>
                <td>类别：</td>
                <td>
                    <input id="Category" runat="server"
                        data-val="true" data-val-required="请提供类别"/>
                </td>
            </tr>
            <tr>
                <td>价格：</td>
                <td>
                    <input id="Price" runat="server"
                        data-val="true" data-val-required="请提供价格"
                        data-val-range="价格必须在 1-100,000 之间"
                        data-val-range-min="1" data-val-range-max="100000"/>
                </td>
            </tr>
            <tr>
                <td colspan="2"><input type="submit" value="创建" runat="server"/></td>
            </tr>
            <tr><th>ID</th><th>名称</th><th>类别</th><th>价格</th></tr>
            <asp:Repeater runat="server"
                    ItemType="ClientDev.Models.Product" SelectMethod="GetCreated">
                <ItemTemplate>
                    <tr>
                        <td><%#: Item.ProductID %></td>
                        <td><%#: Item.Name %></td>
                        <td><%#: Item.Category %></td>
                        <td><%#: Item.Price.ToString("F2") %></td>
                    </tr>
                </ItemTemplate>
            </asp:Repeater>
        </table>
    </form>
</body>
</html>
```

我们的第一个改动是为 `.input-validation-error` 类添加 CSS 样式。该类会被添加到未通过验证测试的 `input` 元素上：

```css
.input-validation-error { border: medium solid red;}
```

我们设置了红色边框，用于向用户高亮显示有问题的值。下一个改动是为 `ValidationSummary` 控件定义一个容器，并在该容器上应用 `data-valmsg-summary` 属性：

```html
<div id="errorSummary" data-valmsg-summary="true" class="error">
    <ul><li style="display:none"></li></ul>
    <asp:ValidationSummary runat="server" CssClass="error" />
</div>
```

该属性告知验证库，错误摘要应以 `li` 元素的形式插入到 `ul` 元素中。这对 `ValidationSummary` 控件本身没有影响，该控件仍将用于服务端验证错误。将 `ValidationSummary` 控件放置在摘要 `div` 元素内部，可以让我们设置一致的样式，并保持客户端和服务端验证消息的一致性。

## 定义验证策略

当“不唐突”（unobtrusive）一词应用于表单验证时（如 `Microsoft jQuery Unobtrusive Validation` 包名称所示），意味着我们通过向输入元素应用数据属性来配置验证，而无需编写任何 JavaScript 代码。这正是微软库所提供的价值。它让我们能够使用极其灵活且适应性强的 jQuery Validation 库，而无需在 Web Forms 中添加任何自定义的 `script` 元素。我们在表 41-1 中列出了这些验证属性。

表 41-1. jQuery Unobtrusive Validation 库支持的属性

| 属性 | 描述 |
| --- | --- |
| `data-val` | 当设置为 `true` 时，为 `input` 元素启用验证。 |
| `data-val-required` | 如果用户未提供值，该属性的值将作为错误消息显示。 |
| `data-val-length` | 当 `input` 元素值的长度超出 `data-val-length-min` 和 `data-val-length-max` 属性设置的范围时，该属性的值将作为错误消息显示。 |
| `data-val-range` | 当 `input` 元素的值超出 `data-val-range-min` 和 `data-val-range-max` 属性指定的范围时，该属性的值将作为错误消息显示。 |
| `data-val-regex` | 当 `input` 元素的值与 `data-val-regex-pattern` 属性定义的正则表达式不匹配时，该属性的值将作为错误消息显示。 |
| `data-val-digits` | 当 `input` 元素包含任何非数字字符时，该属性的值将作为错误消息显示。 |
| `data-val-number` | 当 `input` 元素包含无法解析为数值的值时，该属性的值将作为错误消息显示。这与 `-digits` 属性不同，因为它允许小数点以及表示负数的 `-` 字符。 |

参考表 41-1，你可以看到我们是如何在 Web Form 中配置客户端验证的。我们为所有 `input` 元素将 `data-val` 属性设置为 `true`，并应用了 `data-val-required` 属性，以及 `data-val-range` 和 `data-val-length` 属性，以实现所需的效果。你可以通过启动应用程序，请求 `CreateProduct.aspx` Web Form，然后在不向 `input` 元素输入任何数据的情况下点击 `Create` 按钮来查看效果。所有 `input` 元素都会被高亮显示以指示问题，并且会显示客户端消息，表明需要提供值（这是 `data-val-required` 属性的效果）。通过在 `Name` 字段中输入 `Hat`，在 `Price` 字段中输入 `Five`，然后再次点击 `Create` 按钮，你可以看到其他验证属性的效果，如图 41-6 所示。

![9781430242543_Fig41-06.jpg](img/9781430242543_Fig41-06.jpg)

图 41-6. 使用不唐突属性执行客户端验证

## 消除验证策略重复

我们喜欢使用不唐突属性进行验证，但仍然存在一个问题：必须在两个地方重复我们的验证策略。下一步是使用我们在第 35 章中描述的自定义控件和数据模板技术，来生成包含从模型类派生的验证属性的 HTML 元素。为此，我们创建了一个名为 `ValidationRepeater.cs` 的类文件，其内容如清单 41-8 所示。

***清单 41-8***.  `ValidationRepeater.cs` 文件的内容

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace ClientDev
{
    public class ValidationRepeater : DataBoundControl, INamingContainer
    {
        [TemplateContainer(typeof(ValidationRepeaterTemplateItem))]
        public ITemplate PropertyTemplate { get; set; }

        public string Properties { get; set; }
        public string ModelType { get; set; }

        private bool IsAttrDefined(Type attrType, Type targetType, string propName)
        {
            return Attribute.IsDefined(targetType.
```


```csharp
GetProperty(propName), attrType);
}
protected override void RenderContents(HtmlTextWriter writer) {
    Type targetType = Type.GetType(ModelType);
    string[] propertyNames = Properties.Split(',');
    foreach (string propRaw in propertyNames) {
        string property = propRaw.Trim();
        Dictionary<string, object> valAttribs = new Dictionary<string, object>();
        valAttribs.Add("data-val", "true");

        if (Context.Request.Form[property] != null) {
            valAttribs.Add("value", Context.Request.Form[property]);
        }

        if (IsAttrDefined(typeof(RequiredAttribute), targetType, property)) {
            valAttribs.Add("data-val-required",
                string.Format("请为 {0} 提供一个值", property));
        }

        if (IsAttrDefined(typeof(StringLengthAttribute), targetType, property)) {
            object[] attrs = targetType.GetProperty(property)
                .GetCustomAttributes(typeof(StringLengthAttribute), false);
            if (attrs.Length > 0) {
                StringLengthAttribute attr = (StringLengthAttribute)attrs[0];
                valAttribs.Add("data-val-length", attr.ErrorMessage ??
                        string.Format("{0} 的长度必须在 {1} 到 {2} 个字符之间",
                        property, attr.MinimumLength, attr.MaximumLength));
                valAttribs.Add("data-val-length-min", attr.MinimumLength);
                valAttribs.Add("data-val-length-max", attr.MaximumLength);
            }
        }

        if (IsAttrDefined(typeof(RangeAttribute), targetType, property)) {
            object[] attrs = targetType.GetProperty(property)
                .GetCustomAttributes(typeof(RangeAttribute), false);
            if (attrs.Length > 0) {
                RangeAttribute attr = (RangeAttribute)attrs[0];
                valAttribs.Add("data-val-range", attr.ErrorMessage ??
                    string.Format("{0} 的值必须在 {1} 到 {2} 之间",
                        property, attr.Minimum, attr.Maximum));
                valAttribs.Add("data-val-range-min", attr.Minimum);
                valAttribs.Add("data-val-range-max", attr.Maximum);
            }
        }

        List<string> attrList = new List<string>();
        foreach (string key in valAttribs.Keys) {
            attrList.Add(string.Format("{0}='{1}'", key, valAttribs[key]));
        }

        ValidationRepeaterTemplateItem elem
            = new ValidationRepeaterTemplateItem {
                DataItem = new ValidationRepeaterDataItem {
                    PropertyName = property,
                    ValidationAttributes = string.Join(" ", attrList.ToArray())
                }
            };
        PropertyTemplate.InstantiateIn(elem);
        elem.DataBind();
        elem.RenderControl(writer);
    }
}

public class ValidationRepeaterDataItem {
    public string PropertyName { get; set; }
    public string ValidationAttributes { get; set; }
}

public class ValidationRepeaterTemplateItem : Control, IDataItemContainer {
    public object DataItem { get; set; }
    public int DataItemIndex { get; set; }
    public int DisplayIndex { get; set; }
}
```

该控件使用反射在模型类中查找 `Required`、`StringLength` 和 `Range` 验证特性，并生成执行非介入式客户端验证所需的特性。你可以在清单 41-9 中看到我们如何将此控件应用于 `CreateProduct.aspx` Web 窗体。

**清单 41-9.** 在 `CreateProduct.aspx` 文件中应用 `ValidationRepeater` 控件

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CreateProduct.aspx.cs" Inherits="ClientDev.CreateProduct" %>

<%@ Register TagPrefix="CC" Assembly="ClientDev" Namespace="ClientDev" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        th { text-align: left; }
        td[colspan="2"] { text-align: center; padding: 10px 0; }
        .error { color: red; }
        .input-validation-error { border: medium solid red;}
    </style>
    <%: System.Web.Optimization.Scripts.Render("~/bundle/validation") %>
</head>
<body>
    <form id="form1" runat="server">
        <div id="errorSummary" data-valmsg-summary="true" class="error">
            <ul><li style="display:none"></li></ul>
            <asp:ValidationSummary runat="server" CssClass="error" />
        </div>
        <table>
            <CC:ValidationRepeater runat="server"
                ItemType="ClientDev.ValidationRepeaterDataItem"
                ModelType ="ClientDev.Models.Product"
                Properties="Name, Category, Price" >
                <PropertyTemplate>
                    <tr>
                        <td><%# Item.PropertyName %></td>
                        <td>
                            <input id="<%# Item.PropertyName %>"
                                name="<%# Item.PropertyName %>"
                                <%# Item.ValidationAttributes %> />
                        </td>
                    </tr>
                </PropertyTemplate>
            </CC:ValidationRepeater>
            <tr>
                <td colspan="2"><input type="submit" value="创建" runat="server"/></td>
            </tr>
            <tr><th>ID</th><th>名称</th><th>类别</th><th>价格</th></tr>
            <asp:Repeater runat="server"
                    ItemType="ClientDev.Models.Product" SelectMethod="GetCreated">
                <ItemTemplate>
                    <tr>
                        <td><%#: Item.ProductID %></td>
                        <td><%#: Item.Name %></td>
                        <td><%#: Item.Category %></td>
                        <td><%#: Item.Price.ToString("F2") %></td>
                    </tr>
                </ItemTemplate>
            </asp:Repeater>
        </table>
    </form>
</body>
</html>
```

我们希望为这个控件支持模板，这意味着需要滥用数据控件和模板的某些特性来达到我们想要的效果。我们的 `ValidationRepeater` 控件通过我们在表 41-2 中描述的属性进行配置。

表 41-2. 自定义 `ValidationRepeater` 控件的配置属性

| 名称 | 描述 |
| --- | --- |
| `ItemType` | 此属性必须设置为 `ValidationRepeaterDataItem` 类的名称。为了在模板中获得我们想要的效果（稍后描述），我们必须将 `ItemType` 属性设置为用于包含验证特性详细信息的类。省略此属性将导致控件无法正常工作。 |
| `ModelType` | 此属性用于指定要为其生成 HTML 验证特性的模型类的名称。 |
| `Properties` | 此属性用于指定将要处理的模型类属性。属性之间用逗号分隔。 |

该控件支持一个名为 `PropertyTemplate` 的模板，该模板会为 `Properties` 配置属性指定的每个属性进行实例化。在模板内部，你可以通过数据绑定代码块中的 `Item` 引用两个值，如表 41-3 所述。

表 41-3.


