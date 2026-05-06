# SportsStore：导航与购物车

### 提交订单

现在我们已经实现了 SportsStore 的最后一个客户功能：结账并完成订单。在接下来的章节中，我们将扩展领域模型以支持从用户处获取配送详情，并添加处理这些详情的功能。

### 扩展领域模型

在 `SportsStore.Domain` 项目的 `Entities` 文件夹中添加一个名为 `ShippingDetails` 的类。这个类将用于表示客户的配送详情。其内容如代码清单 8-29 所示。

*代码清单 8-29\. `ShippingDetails` 类*

```
using System.ComponentModel.DataAnnotations;

namespace SportsStore.Domain.Entities {

public class ShippingDetails {

[Required(ErrorMessage = "请输入姓名")]
public string Name { get; set; }

[Required(ErrorMessage = "请输入第一行地址")]
public string Line1 { get; set; }

public string Line2 { get; set; }

public string Line3 { get; set; }

[Required(ErrorMessage = "请输入城市名称")]
public string City { get; set; }

[Required(ErrorMessage = "请输入州/省名称")]
public string State { get; set; }

public string Zip { get; set; }

[Required(ErrorMessage = "请输入国家名称")]
public string Country { get; set; }

public bool GiftWrap { get; set; }

}
```

从代码清单 8-29 可以看出，我们使用了 `System.ComponentModel.DataAnnotations` 命名空间中的验证特性，这与我们在第 3 章中的做法一致。为了使用这些特性，我们必须向 `SportsStore.Domain` 项目添加对同名程序集的引用。

我们将在第 18 章进一步探讨验证。

> **注意：** `ShippingDetails` 类没有任何功能，因此没有可以合理进行单元测试的内容。

### 添加结账流程

我们的目标是让用户能够输入配送详情并提交订单。

首先，我们需要在购物车摘要视图中添加一个**立即结账**按钮。代码清单 8-30 展示了我们需要对 `Views/Cart/Index.cshtml` 文件进行的修改。

*代码清单 8-30\. 添加立即结账按钮*

```
...
</table>

<p align="center" class="actionButtons">
    <a href="@Model.ReturnUrl">继续购物</a>
    @Html.ActionLink("立即结账", "Checkout")
</p>
```

这一处修改会生成一个链接，点击该链接时会调用 `Cart` 控制器的 `Checkout` 操作方法。图 8-14 展示了该按钮的外观。

*图 8-14\. 立即结账按钮*

正如您所料，我们现在需要在 `CartController` 类中定义 `Checkout` 方法，如代码清单 8-31 所示。

*代码清单 8-31\. `Checkout` 操作方法*

```
public ViewResult Checkout() {
    return View(new ShippingDetails());
}
```

`Checkout` 方法返回默认视图，并传递一个新的 `ShippingDetails` 对象作为视图模型。要创建相应的视图，请右键单击 `Checkout` 方法，选择**添加视图**，然后按图 8-15 所示填写对话框。我们将使用 `ShippingDetails` 领域类作为强类型视图的基础。勾选使用布局的选项，因为我们正在渲染一个完整页面，并希望它与应用程序的其他部分保持一致。

*图 8-15\. 添加 Checkout 视图*

将视图内容设置为与代码清单 8-32 所示的标记一致。



### *清单 8-32. `Checkout.cshtml` 视图*

```html
@model SportsStore.Domain.Entities.ShippingDetails

@{
    ViewBag.Title = "SportStore: 结账";
}

<h2>立即结账</h2>
<p>请输入您的详细信息，我们将立即发货！</p>

@using (Html.BeginForm()) {
    <h3>收货人</h3>
    <div>姓名：@Html.EditorFor(x => x.Name)</div>

    <h3>地址</h3>
    <div>地址行 1：@Html.EditorFor(x => x.Line1)</div>
    <div>地址行 2：@Html.EditorFor(x => x.Line2)</div>
    <div>地址行 3：@Html.EditorFor(x => x.Line3)</div>
    <div>城市：@Html.EditorFor(x => x.City)</div>
    <div>州/省：@Html.EditorFor(x => x.State)</div>
    <div>邮政编码：@Html.EditorFor(x => x.Zip)</div>
    <div>国家/地区：@Html.EditorFor(x => x.Country)</div>

    <h3>选项</h3>
    <label>
        @Html.EditorFor(x => x.GiftWrap)
        为这些商品提供礼品包装
    </label>

    <p align="center">
        <input class="actionButtons" type="submit" value="完成订单" />
    </p>
}
```

您可以通过运行应用程序、将商品添加到购物车并单击“立即结账”按钮来查看此视图的呈现效果。如图 8-16 所示，该视图呈现为一个用于收集客户送货详细信息的表单。

![图 85](img/index-237_1.png)

**图 8-16. 送货详细信息表单**

我们使用 `Html.EditorFor` 辅助方法为每个表单字段呈现了输入元素。此方法是*模板化视图辅助方法*的一个示例。我们让 MVC 框架自行确定视图模型属性需要哪种类型的输入元素，而不是显式指定（例如，通过使用 `Html.TextBoxFor`）。

我们将在第 16 章详细解释模板化视图辅助方法，但从图中可以看出，MVC 框架足够智能，能够为 `bool` 属性（例如礼品包装选项）呈现复选框，并为 `string` 属性呈现文本框。

> **提示** 我们可以更进一步，将对 `Html.EditorForModel` 辅助方法的单次调用来替换视图中的大部分标记，这将为 `ShippingDetails` 视图模型类中的所有属性生成标签和输入元素。但是，我们希望将元素分开，以便姓名、地址和选项出现在表单的不同区域，从而可以直接引用每个属性。

### 实现订单处理器

我们需要在应用程序中有一个组件，可以将订单详细信息交给它进行处理。为了遵循 MVC 模型的原则，我们将为此功能定义一个接口，编写该接口的实现，然后使用我们的 DI 容器 Ninject 将两者关联起来。

### 定义接口

在 `SportsStore.Domain` 项目的 `Abstract` 文件夹中添加一个名为 `IOrderProcessor` 的新接口，并编辑其内容，使其与清单 8-33 一致。

#### *清单 8-33. `IOrderProcessor` 接口*

```csharp
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IOrderProcessor {
        void ProcessOrder(Cart cart, ShippingDetails shippingDetails);
    }
}
```

### 实现接口

我们的 `IOrderProcessor` 实现将通过电子邮件将订单发送给站点管理员来处理订单。当然，我们简化了销售流程。大多数电子商务网站不会仅仅通过电子邮件发送订单，而且我们也没有提供对信用卡或其他支付方式的支持。

但我们希望将重点放在 MVC 上，因此就采用电子邮件方式。

在 `SportsStore.Domain` 项目的 `Concrete` 文件夹中创建一个名为 `EmailOrderProcessor` 的新类，并编辑其内容，使其与清单 8-34 一致。此类使用 .NET Framework 库中包含的内置 SMTP 支持来发送电子邮件。

#### *清单 8-34. `EmailOrderProcessor` 类*

```csharp
using System.Net.Mail;
using System.Text;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System.Net;

namespace SportsStore.Domain.Concrete {
    public class EmailSettings {
        public string MailToAddress = "orders@example.com";
        public string MailFromAddress = "sportsstore@example.com";
        public bool UseSsl = true;
        public string Username = "MySmtpUsername";
        public string Password = "MySmtpPassword";
        public string ServerName = "smtp.example.com";
        public int ServerPort = 587;
        public bool WriteAsFile = false;
        public string FileLocation = @"c:\sports_store_emails";
    }

    public class EmailOrderProcessor : IOrderProcessor {
        private EmailSettings emailSettings;

        public EmailOrderProcessor(EmailSettings settings) {
            emailSettings = settings;
        }

        public void ProcessOrder(Cart cart, ShippingDetails shippingInfo) {
            using (var smtpClient = new SmtpClient()) {
                smtpClient.EnableSsl = emailSettings.UseSsl;
                smtpClient.Host = emailSettings.ServerName;
                smtpClient.Port = emailSettings.ServerPort;
                smtpClient.UseDefaultCredentials = false;
                smtpClient.Credentials
                    = new NetworkCredential(emailSettings.Username, emailSettings.Password);

                if (emailSettings.WriteAsFile) {
                    smtpClient.DeliveryMethod = SmtpDeliveryMethod.SpecifiedPickupDirectory;
                    smtpClient.PickupDirectoryLocation = emailSettings.FileLocation;
                    smtpClient.EnableSsl = false;
                }

                StringBuilder body = new StringBuilder()
                    .AppendLine("已提交新订单")
                    .AppendLine("---")
                    .AppendLine("商品：");

                foreach (var line in cart.Lines) {
                    var subtotal = line.Product.Price * line.Quantity;
                    body.AppendFormat("{0} x {1} (小计：{2:c}", line.Quantity,
                        line.Product.Name,
                        subtotal);
                }

                body.AppendFormat("订单总价值：{0:c}", cart.ComputeTotalValue())
                    .AppendLine("---")
                    .AppendLine("送货至：")
                    .AppendLine(shippingInfo.Name)
                    .AppendLine(shippingInfo.Line1)
                    .AppendLine(shippingInfo.Line2 ?? "")
                    .AppendLine(shippingInfo.Line3 ?? "")
                    .AppendLine(shippingInfo.City)
                    .AppendLine(shippingInfo.State ?? "")
                    .AppendLine(shippingInfo.Country)
                    .AppendLine(shippingInfo.Zip)
                    .AppendLine("---")
                    .AppendFormat("礼品包装：{0}", shippingInfo.GiftWrap ? "是" : "否");

                MailMessage mailMessage = new MailMessage(
                    emailSettings.MailFromAddress, // 发件人
                    emailSettings.MailToAddress,   // 收件人
                    "新订单已提交！",               // 主题
                    body.ToString());              // 正文

                if (emailSettings.WriteAsFile) {
                    mailMessage.BodyEncoding = Encoding.ASCII;
                }

                smtpClient.Send(mailMessage);
            }
        }
    }
}
```

为简化操作，我们在清单 8-34 中也定义了 `EmailSettings` 类。`EmailOrderProcessor` 构造函数需要此类的实例，其中包含配置 .NET 电子邮件类所需的所有设置。

> **提示** 如果您没有可用的 SMTP 服务器，请不要担心。如果将 `EmailSettings.WriteAsFile` 属性设置为 `true`，电子邮件消息将作为文件写入 `FileLocation` 属性指定的目录。此目录必须存在且可写。文件将以 `.eml` 扩展名写入，但可以使用任何文本编辑器读取。

### 注册实现

现在我们有了 `IOrderProcessor` 接口的实现以及配置它的方法，可以使用 Ninject 创建其实例。编辑 `SportsStore.WebUI` 项目中的 `NinjectControllerFactory` 类，并对 `AddBindings` 方法进行清单 8-35 所示的更改。

#### *清单 8-35. 为 `IOrderProcessor` 添加 Ninject 绑定*

```csharp
private void AddBindings() {
    // 在此处添加其他绑定
    ninjectKernel.Bind<IProductRepository>().To<EFProductRepository>();

    EmailSettings emailSettings = new EmailSettings {
        WriteAsFile
            = bool.Parse(ConfigurationManager.AppSettings["Email.WriteAsFile"] ?? "false")
    };

    ninjectKernel.Bind<IOrderProcessor>()
        .To<EmailOrderProcessor>().WithConstructorArgument("settings", emailSettings);
}
```



我们创建了一个`EmailSettings`对象，并将其与`Ninject.WithConstructorArgument`方法配合使用，这样在创建新实例以处理`IOrderProcessor`接口的请求时，就可以将其注入到`EmailOrderProcessor`构造函数中。在清单 8-35 中，我们只为`EmailSettings`的一个属性`WriteAsFile`指定了值。我们通过`ConfigurationManager.AppSettings`属性读取该属性的值，该属性允许我们访问已放置在`Web.config`文件（位于根项目文件夹中）中的应用程序设置，这些设置如清单 8-36 所示。

*清单 8-36\. Web.config 文件中的应用程序设置*

```
<appSettings>
<add key="ClientValidationEnabled" value="true"/>
<add key="UnobtrusiveJavaScriptEnabled" value="true"/>
<add key="Email.WriteAsFile" value="true"/>
</appSettings>
```

### 完成购物车控制器

为了完成`CartController`类，我们需要修改构造函数，使其要求提供`IOrderProcessor`接口的实现，并添加一个新的操作方法，该方法将在用户点击“完成订单”按钮时处理 HTTP 表单 POST 请求。清单 8-37 展示了这两项更改。

*清单 8-37\. 完成 CartController 类*

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {
    public class CartController : Controller {
        private IProductRepository repository;
        private IOrderProcessor orderProcessor;

        public CartController(IProductRepository repo, IOrderProcessor proc) {
            repository = repo;
            orderProcessor = proc;
        }

        [HttpPost]
        public ViewResult Checkout(Cart cart, ShippingDetails shippingDetails) {
            if (cart.Lines.Count() == 0) {
                ModelState.AddModelError("", "抱歉，您的购物车是空的！");
            }
            if (ModelState.IsValid) {
                orderProcessor.ProcessOrder(cart, shippingDetails);
                cart.Clear();
                return View("Completed");
            } else {
                return View(shippingDetails);
            }
        }

        public ViewResult Checkout() {
            return View(new ShippingDetails());
        }
        ...类的其余部分...
    }
}
```

可以看到，我们添加的`Checkout`操作方法使用了`HttpPost`特性进行修饰，这意味着它将在 POST 请求时被调用——在本例中，即用户提交表单时。

我们再次依赖模型绑定系统，既用于`ShippingDetails`参数（使用 HTTP 表单数据自动创建），也用于`Cart`参数（使用我们的自定义绑定器创建）。

> **注意** 构造函数的更改迫使我们更新为`CartController`类创建的单元测试。为新的构造函数参数传递`null`将使单元测试能够编译。

MVC 框架会检查我们在清单 8-29 中使用数据注解特性应用于`ShippingDetails`的验证约束，任何违反约束的情况都会通过`ModelState`属性传递给我们的操作方法。我们可以通过检查`ModelState.IsValid`属性来查看是否存在问题。请注意，如果购物车中没有商品，我们会调用`ModelState.AddModelError`方法来注册一条错误消息。我们稍后将解释如何显示此类错误，并且在第 17 章和第 18 章中，我们将更详细地讨论模型绑定和验证。

### 单元测试：订单处理

为了完成对`CartController`类的单元测试，我们需要测试新的重载版本`Checkout`方法的行为。尽管该方法看起来简短，但 MVC 框架模型绑定的使用意味着幕后有很多需要测试的内容。

只有当购物车中有商品*并且*客户提供了有效的配送详情时，我们才应处理订单。在所有其他情况下，应向客户显示错误。以下是第一个测试方法：

```
[TestMethod]
public void Cannot_Checkout_Empty_Cart() {
    // 安排 - 创建一个模拟订单处理器
    Mock<IOrderProcessor> mock = new Mock<IOrderProcessor>();
    // 安排 - 创建一个空购物车
    Cart cart = new Cart();
    // 安排 - 创建配送详情
    ShippingDetails shippingDetails = new ShippingDetails();
    // 安排 - 创建控制器实例
    CartController target = new CartController(null, mock.Object);
    // 操作
    ViewResult result = target.Checkout(cart, shippingDetails);
    // 断言 - 检查订单是否未被传递给处理器
    mock.Verify(m => m.ProcessOrder(It.IsAny<Cart>(), It.IsAny<ShippingDetails>()), Times.Never());
    // 断言 - 检查方法是否返回默认视图
    Assert.AreEqual("", result.ViewName);
    // 断言 - 检查我们是否向视图传递了无效模型
    Assert.AreEqual(false, result.ViewData.ModelState.IsValid);
}
```

此测试确保我们无法使用空购物车结账。我们通过确保模拟的`IOrderProcessor`实现的`ProcessOrder`从未被调用、方法返回的视图是默认视图（这将重新显示客户输入的数据并给他们纠正的机会）以及传递给视图的模型状态已被标记为无效来检查这一点。这看起来可能是一组多重保险的断言，但我们需要全部三个断言才能确保行为正确。下一个测试方法的工作方式大致相同，但向视图模型中注入了一个错误，以模拟模型绑定器报告的问题（在生产环境中，当客户输入无效的配送数据时会发生这种情况）：

```
[TestMethod]
public void Cannot_Checkout_Invalid_ShippingDetails() {
    // 安排 - 创建一个模拟订单处理器
    Mock<IOrderProcessor> mock = new Mock<IOrderProcessor>();
    // 安排 - 创建一个包含商品的购物车
    Cart cart = new Cart();
    cart.AddItem(new Product(), 1);
    // 安排 - 创建控制器实例
    CartController target = new CartController(null, mock.Object);
    // 安排 - 向模型添加一个错误
    target.ModelState.AddModelError("error", "error");
    // 操作 - 尝试结账
    ViewResult result = target.Checkout(cart, new ShippingDetails());
    // 断言 - 检查订单是否未被传递给处理器
    mock.Verify(m => m.ProcessOrder(It.IsAny<Cart>(), It.IsAny<ShippingDetails>()), Times.Never());
    // 断言 - 检查方法是否返回默认视图
    Assert.AreEqual("", result.ViewName);
    // 断言 - 检查我们是否向视图传递了无效模型
    Assert.AreEqual(false, result.ViewData.ModelState.IsValid);
}
```

在确定了空购物车或无效详情会阻止订单处理后，我们需要确保在适当的情况下确实处理订单。以下是测试：

```
[TestMethod]
public void Can_Checkout_And_Submit_Order() {
    // 安排 - 创建一个模拟订单处理器
    Mock<IOrderProcessor> mock = new Mock<IOrderProcessor>();
    // 安排 - 创建一个包含商品的购物车
    Cart cart = new Cart();
    cart.AddItem(new Product(), 1);
    // 安排 - 创建控制器实例
    CartController target = new CartController(null, mock.Object);
    // 操作 - 尝试结账
    ViewResult result = target.Checkout(cart, new ShippingDetails());
    // 断言 - 检查订单是否已被传递给处理器
    mock.Verify(m => m.ProcessOrder(It.IsAny<Cart>(), It.IsAny<ShippingDetails>()), Times.Once());
    // 断言 - 检查方法是否返回 Completed 视图
    Assert.AreEqual("Completed", result.ViewName);
    // 断言 - 检查我们是否向视图传递了有效模型
    Assert.AreEqual(true, result.ViewData.ModelState.IsValid);
}
```

请注意，我们不需要测试能否识别有效的配送详情。这由模型绑定器使用我们应用于`ShippingDetails`类属性的特性自动处理。

### 显示验证错误



如果用户输入了无效的收货信息，包含问题的表单字段会被高亮显示，但不会显示任何提示消息。更糟糕的是，如果用户尝试结算一个空购物车，我们不会让他们完成订单，但他们根本看不到任何错误消息。为了解决这个问题，我们需要像第 3 章那样，在视图中添加一个验证摘要。`代码清单 8-38`展示了在`Checkout.cshtml`视图中添加的内容。

*代码清单 8-38. 添加验证摘要*

...

<h2>立即结算</h2>

请输入您的详细信息，我们将立即发货！

@using (Html.BeginForm()) {

@Html.ValidationSummary()

<h3>收货信息</h3>

<div>姓名：@Html.EditorFor(x => x.Name)</div>

...

现在，当客户提供无效的收货数据或尝试结算空购物车时，他们会看到有用的错误消息，如图 8-17 所示。

![图 8-17](img/index-246_1.png)

第 8 章 ■ SPORTSSTORE：导航与购物车

*图 8-17. 显示验证消息*

### 显示摘要页面

为了完成结算流程，我们将向客户展示一个页面，确认订单已处理并感谢他们的购买。在`CartController`类中右键单击任一`Checkout`方法，然后从弹出菜单中选择“添加视图”。将视图名称设置为`Completed`，如图 8-18 所示。

![图 8-18](img/index-247_1.png)

第 8 章 ■ SPORTSSTORE：导航与购物车

*图 8-18. 创建 Completed 视图*

我们不希望这个视图是强类型的，因为我们不会在控制器和视图之间传递任何视图模型。但我们确实希望使用布局，以便摘要页面与应用程序的其他部分保持一致。单击“添加”按钮创建视图，并编辑其内容，使其与`代码清单 8-39`一致。

*代码清单 8-39. Completed.cshtml 视图*

```
@{
ViewBag.Title = "SportsStore：订单已提交";
}

<h2>感谢！</h2>

感谢您下单。我们会尽快发货。
```

现在，客户可以完成从选择产品到结算的整个流程。如果他们提供了有效的收货详细信息（并且购物车中有商品），当他们点击“完成订单”按钮时，就会看到摘要页面，如图 8-19 所示。

![图 8-19](img/index-248_1.png)

第 8 章 ■ SPORTSSTORE：导航与购物车

*图 8-19. 感谢页面*

### 本章小结

我们已经完成了 SportsStore 面向客户部分的所有主要功能。这或许还不足以让亚马逊感到担忧，但我们拥有了一个可按类别和页面浏览的产品目录、一个简洁的购物车以及一个简单的结算流程。

这种高度解耦的架构意味着我们可以轻松更改应用程序任何部分的行为，而无需担心在其他地方引发问题或不一致。例如，我们可以通过将订单存储在数据库中来处理订单，而这不会对购物车、产品目录或应用程序的任何其他区域产生影响。

在下一章中，我们将通过添加管理功能来完成 SportsStore 应用程序，这将使我们能够管理产品目录，并为每个产品上传、存储和显示图片。

![图 8-20](img/index-249_1.png)

