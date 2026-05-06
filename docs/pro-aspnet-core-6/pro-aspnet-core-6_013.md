# 完成结账流程

为了完成结账流程，我将创建一个显示感谢信息和订单摘要的 Razor 页面。将一个名为`Completed.cshtml`的 Razor 页面添加到`Pages`文件夹，内容如清单 9-22 所示。

```
@page

Thanks!
Thanks for placing order #@OrderId
We'll ship your goods as soon as possible.
Return to Store

@functions {
[BindProperty(SupportsGet = true)]
public string? OrderId { get; set; }
}
Listing 9-22
The Contents of the Completed.cshtml File in the SportsStore/Pages Folder
```

虽然 Razor 页面通常有页面模型类，但这并非必需，没有它们也可以开发简单的功能。在这个示例中，我定义了一个名为`OrderId`的属性，并用`BindProperty`属性修饰它，该属性指定此属性的值应由模型绑定系统从请求中获取。

现在，客户可以完成从选择产品到结账的整个过程。如果他们提供了有效的送货详细信息（并且购物车中有商品），当他们点击“完成订单”按钮时，将看到摘要页面，如图 9-6 所示。

![图 9-6 完成的订单摘要视图](img/338050_9_En_9_Fig6_HTML.jpg)

**图 9-6** 完成的订单摘要视图

请注意应用程序在控制器和 Razor 页面之间移动的方式。ASP.NET Core 提供的应用程序功能是互补的，可以在项目中自由混合使用。

## 总结

我已经完成了 SportsStore 面向客户部分的所有主要功能。这可能还不足以让亚马逊感到担忧，但我已经有了一个可以按类别和页面浏览的产品目录、一个简洁的购物车以及一个简单的结账流程。

我所采用的方法意味着我可以轻松更改应用程序任何部分的行为，而不会在其他地方引起问题或不一致。例如，我可以更改订单的存储方式，这不会对购物车、产品目录或应用程序的任何其他区域产生影响。在下一章中，我将添加管理 SportsStore 应用程序所需的功能。

