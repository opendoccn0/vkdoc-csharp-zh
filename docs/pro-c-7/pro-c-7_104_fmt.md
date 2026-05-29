# 将视图组件添加到 AutoLotMVC_Core2

`InventoryViewComponent` 将替换当前的 `Index` 视图。复制 `Views\Inventory` 文件夹中的 `Index.cshtml` 视图，并将新视图命名为 `IndeixWithViewComponent.cshtml`。清除新文件中的代码，并将其替换为以下内容：

```
@{
ViewData["Title"] = "Index";
}
Index

创建新记录

```

现在，将 `InventoryController.cs` 类中的 `Index()` 操作方法更新为以下内容：

```
public IActionResult Index()
{
return View("IndexWithViewComponent");
}
```

现在，当你运行应用程序并在主菜单中点击 Inventory 时，`Index()` 方法将调用一个简单视图，该视图渲染 `InventoryViewComponent` 和 `InventoryPartialView.cshtml`，显示 `Inventory` 表中的所有记录。

## 源代码

你可以在第 `33` 章的子文件夹中找到 `AutoLotMVC_Core2` 解决方案。

## 总结

本章探讨了使用 `ASP.NET Core` 构建 Web 应用程序的许多方面。在了解了新的 `ASP.NET Core` Web 应用程序模板项目后，你学习了 `ASP.NET Core` 中的新功能，包括基于环境的新配置系统、内置的 DI 支持、`Kestrel`、标签助手等等。最后，你更深入地研究了 `ASP.NET Core`，并在此过程中构建了 `AutoLotMVC_Core2`。

接下来，你将学习如何使用 `ASP.NET Core` 构建 RESTful 服务。