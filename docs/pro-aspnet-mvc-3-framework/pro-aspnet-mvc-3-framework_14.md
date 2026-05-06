# 第 8 章 ■ SPORTSSTORE：导航与购物车

## **单元测试：`Cart`控制器**

我们可以通过创建`Cart`对象并将其传递给操作方法，对`CartController`类进行单元测试。我们需要测试该控制器的三个方面：

*   `AddToCart`方法应将所选产品添加到客户的购物车中。
*   将产品添加到购物车后，应重定向到`Index`视图。
*   用户可用来返回目录的 URL 应正确传递给`Index`操作方法。

以下是使用的单元测试：

```
[TestMethod]
public void Can_Add_To_Cart() {
    // Arrange - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Apples"},
    }.AsQueryable());
    // Arrange - create a Cart
    Cart cart = new Cart();
    // Arrange - create the controller
    CartController target = new CartController(mock.Object);
    // Act - add a product to the cart
    target.AddToCart(cart, 1, null);
    // Assert
    Assert.AreEqual(cart.Lines.Count(), 1);
    Assert.AreEqual(cart.Lines.ToArray()[0].Product.ProductID, 1);
}
```

```
[TestMethod]
public void Adding_Product_To_Cart_Goes_To_Cart_Screen() {
    // Arrange - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Apples"},
    }.AsQueryable());
    // Arrange - create a Cart
    Cart cart = new Cart();
    // Arrange - create the controller
    CartController target = new CartController(mock.Object);
    // Act - add a product to the cart
    RedirectToRouteResult result = target.AddToCart(cart, 2, "myUrl");
    // Assert
    Assert.AreEqual(result.RouteValues["action"], "Index");
    Assert.AreEqual(result.RouteValues["returnUrl"], "myUrl");
}
```

```
[TestMethod]
public void Can_View_Cart_Contents() {
    // Arrange - create a Cart
    Cart cart = new Cart();
    // Arrange - create the controller
    CartController target = new CartController(null);
    // Act - call the Index action method
    CartIndexViewModel result
        = (CartIndexViewModel)target.Index(cart, "myUrl").ViewData.Model;
    // Assert
    Assert.AreSame(result.Cart, cart);
    Assert.AreEqual(result.ReturnUrl, "myUrl");
}
```

### 完成购物车功能

现在我们已经引入了自定义模型绑定器，是时候通过添加两个新功能来完成购物车功能了。第一个功能将允许客户从购物车中移除商品。第二个功能将在页面顶部显示购物车摘要。

### 从购物车中移除商品

我们已经在控制器中定义并测试了`RemoveFromCart`操作方法，因此让客户移除商品只需在视图中公开此方法即可。我们将通过在购物车摘要的每一行中添加一个“移除”按钮来实现这一点。对`Views/Cart/Index.cshtml`的更改如清单 8-24 所示。

![Image 80](img/index-229_1.jpg)

**清单 8-24. 引入移除按钮**

```
...
<td align="right">@((line.Quantity * line.Product.Price).ToString("c"))</td>
<td>
    @using (Html.BeginForm("RemoveFromCart", "Cart")) {
        @Html.Hidden("ProductId", line.Product.ProductID)
        @Html.HiddenFor(x => x.ReturnUrl)
        <input class="actionButtons" type="submit" value="Remove" />
    }
</td>
...
```



**注意** 我们可以使用强类型的 `Html.HiddenFor` 辅助方法来为 `ReturnUrl` 模型属性创建隐藏字段，但对于产品 ID 字段，则需要使用基于字符串的 `Html.Hidden` 辅助方法。如果我们写成 `Html.HiddenFor(x => line.Product.ProductID)`，辅助方法会渲染一个名称为 `line.Product.ProductID` 的隐藏字段。该字段名称与 `CartController.RemoveFromCart` 操作方法参数的名称不匹配，这将导致默认模型绑定器无法正常工作，因此 MVC 框架将无法调用该方法。

你可以通过运行应用程序、向购物车添加一些商品，然后点击其中一个“移除”按钮来查看其效果。结果如图 8-11 所示。

*图 8-11. 从购物车中移除商品*

### 添加购物车摘要

我们已经有了一个可用的购物车，但在将购物车集成到界面的方式上存在一个问题。用户只能通过查看购物车摘要页面来了解购物车中的内容。而他们只有向购物车添加新商品时才能查看购物车摘要页面。

为了解决这个问题，我们将添加一个显示购物车内容摘要的小组件，点击该小组件即可显示购物车内容。实现方式与我们添加导航小组件的方式大致相同——即创建一个操作，并将其输出注入到 Razor 布局中。

首先，我们需要将清单 8-25 中所示的简单方法添加到 `CartController` 类中。

*清单 8-25. 向购物车控制器添加 Summary 方法*

```
public ViewResult Summary(Cart cart) {
    return View(cart);
}
```

可以看到，这是一个非常简单的方法。它只需要渲染一个视图，并将当前的 `Cart`（将通过自定义模型绑定器获取）作为视图数据传递。我们需要创建一个分部视图，该视图将在调用 `Summary` 方法时被渲染。右键单击 `Summary` 方法，从弹出菜单中选择“添加视图”。将视图名称设置为 `Summary`，勾选“创建强类型视图”选项，并将模型类设置为 `Cart`，如图 8-12 所示。由于我们要将其注入到整个页面中，因此需要创建一个分部视图，所以请勾选“创建为分部视图”选项。

![图 8-12](img/index-231_1.png)

*图 8-12. 添加 Summary 视图*

编辑新的分部视图，使其与清单 8-26 一致。

*清单 8-26. Summary 分部视图*

```
@model SportsStore.Domain.Entities.Cart

@{
    Layout = null;
}

<div id="cart">
    <span class="caption">
        <b>您的购物车：</b>
        @Model.Lines.Sum(x => x.Quantity) 件商品，
        总价 @Model.ComputeTotalValue().ToString("c")
    </span>
    @Html.ActionLink("结算", "Index", "Cart",
        new { returnUrl = Request.Url.PathAndQuery }, null)
</div>
```

这是一个简单的视图，显示购物车中的商品数量、这些商品的总价以及一个指向购物车内容的链接。现在我们已经定义了由 `Summary` 操作方法返回的视图，接下来可以将渲染结果包含在 `_Layout.cshtml` 文件中，如清单 8-27 所示。

*清单 8-27. 向布局中添加购物车摘要分部视图*

```
<body>
    <div id="header">
        @{Html.RenderAction("Summary", "Cart");}
        <div class="title">体育用品商店</div>
    </div>
    <div id="categories">
        @{ Html.RenderAction("Menu", "Nav"); }
    ...
```

最后一步是添加一些额外的 CSS 规则来格式化分部视图中的元素。将清单 8-28 中的样式添加到 `SportsStore.WebUI` 项目的 `Site.css` 文件中。

*清单 8-28. 向 Site.css 添加样式*

```
DIV#cart { float:right; margin: .8em; color: Silver;
    background-color: #555; padding: .5em .5em .5em 1em; }
DIV#cart A { text-decoration: none; padding: .4em 1em .4em 1em; line-height:2.1em;
    margin-left: .5em; background-color: #333; color:White; border: 1px solid black;}
```



