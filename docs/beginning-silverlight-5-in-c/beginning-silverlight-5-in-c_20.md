# 第 3 章 — SILVERLIGHT 中的布局管理

***图 3-10.** 按钮已间隔开并居中的 `StackPanel` 控件*

## 动手试一试：嵌套 `StackPanel` 控件

微软设计的控件框架使得任何对象都可以包含在另一个对象中。增强布局的一种方法是将一个布局控件嵌套在另一个布局控件中。在此示例中，你将把一个 `StackPanel` 控件嵌套在另一个 `StackPanel` 控件中，但要知道，你可以将任何布局控件嵌套在任何其他布局控件中，以获得你所需的精确布局功能。

1. 在 Visual Studio 2010 中，创建一个名为 `NestedStackPanel` 的新 Silverlight 应用程序，并允许 Visual Studio 创建一个 Web 应用程序项目来承载该应用程序。

2. 在 `MainPage.xaml` 文件中，添加以下项目：

   - 一个 `StackPanel` 控件，添加到根 `Grid` 中，其 `Orientation` 属性设置为 `Horizontal`，`HorizontalAlignment` 属性设置为 `Center`。
   - 在该 `StackPanel` 内部，添加两个按钮，标签分别为 `Button Left` 和 `Button Right`。
   - 在两个按钮之间，添加另一个 `StackPanel`，其 `Orientation` 设置为 `Vertical`，`VerticalAlignment` 设置为 `Center`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

