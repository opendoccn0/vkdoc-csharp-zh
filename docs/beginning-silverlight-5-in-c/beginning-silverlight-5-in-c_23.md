# 第 3 章 — SILVERLIGHT 中的布局管理

***图 3-12.** `Grid` 控件布局中的行和列网格单元格位置*

对于大多数开发人员来说，`Grid` 控件很可能是首选的布局选项，因为它具有灵活性。同时，`Grid` 控件比其他控件复杂得多，你将在以下练习中看到这一点。

## 动手试一试：使用 `Grid` 控件

让我们尝试一个包含四个按钮的简单 `Grid` 面板：

1. 在 Visual Studio 2010 中，创建一个名为 `GridPanel` 的新 Silverlight 应用程序，并允许 Visual Studio 创建一个 Web 应用程序项目来承载该应用程序。

2. 对于此示例，你需要稍大一点的工作空间。在 `MainPage.xaml` 文件中，首先将 `UserControl` 的 `DesignWidth` 更改为 `600`，`DesignHeight` 更改为 `400`，如下所示：

```
<UserControl x:Class="GridPanel.MainPage"
             mc:Ignorable="d"
             d:DesignHeight="400" d:DesignWidth="600">
    <Grid x:Name="LayoutRoot" Background="White">
    </Grid>
</UserControl>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

