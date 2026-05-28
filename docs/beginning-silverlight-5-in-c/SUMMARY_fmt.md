# Silverlight 5 入门指南（C#）

## 第 12 章：Silverlight 中的样式设计

+ [第 12 章 Silverlight 中的样式设计](beginning-silverlight-5-in-c_42.md)

## 第 13 章：变换与动画

+ [第 13 章：变换与动画](beginning-silverlight-5-in-c_02.md)

## 第 14 章：自定义控件

+ [自定义控件](beginning-silverlight-5-in-c_43.md)
+ [第 14 章：自定义控件](beginning-silverlight-5-in-c_03.md)

## 第 15 章：Silverlight 中的打印功能

+ [Silverlight 中的打印](beginning-silverlight-5-in-c_44.md)
+ [你将沿用本章一直在操作的示例，并添加对 `BeginPrint` 和 `EndPrint` 事件的处理，以便向用户显示打印过程的状态信息。](beginning-silverlight-5-in-c_45.md)
+ [第 15 章：Silverlight 中的打印功能](beginning-silverlight-5-in-c_04.md)

## 第 16 章：部署

+ [部署 Silverlight 应用程序](beginning-silverlight-5-in-c_47.md)
+ [第 16 章：部署](beginning-silverlight-5-in-c_46.md)
+ [第 16 章：部署](beginning-silverlight-5-in-c_05.md)

## 索引

+ [索引](beginning-silverlight-5-in-c_06.md)

## 第 1 章：欢迎使用 Silverlight 5

+ [第 1 章：欢迎使用 Silverlight 5](beginning-silverlight-5-in-c_07.md)
+ [第 1 章 — 欢迎使用 Silverlight 5](beginning-silverlight-5-in-c_13.md)
+ [第 1 章 — 欢迎使用 Silverlight 5](beginning-silverlight-5-in-c_14.md)
+ [第 1 章 — 欢迎使用 Silverlight 5](beginning-silverlight-5-in-c_15.md)

### Windows 用户界面的演变

+ [Windows 用户界面的演变](beginning-silverlight-5-in-c_08.md)

### 富互联网应用程序解决方案

+ [富互联网应用程序解决方案](beginning-silverlight-5-in-c_09.md)

### 什么是 Silverlight？

+ [什么是 Silverlight？](beginning-silverlight-5-in-c_10.md)

### Silverlight 的优势

+ [Silverlight 的优势](beginning-silverlight-5-in-c_11.md)

### 当 ASP.NET 发布时……

+ [当 ASP.NET 发布时……](beginning-silverlight-5-in-c_12.md)

## 第 2 章 — Visual Studio 2010 简介

+ [第 2 章 — Visual Studio 2010 简介](beginning-silverlight-5-in-c_16.md)
+ [第 2 章 — VISUAL STUDIO 2010 简介](beginning-silverlight-5-in-c_17.md)

## 第 3 章 — Silverlight 中的布局管理

+ [Silverlight 中的布局管理](beginning-silverlight-5-in-c_18.md)
+ [第 3 章 — SILVERLIGHT 中的布局管理](beginning-silverlight-5-in-c_19.md)
+ [第 3 章 — SILVERLIGHT 中的布局管理](beginning-silverlight-5-in-c_20.md)
+ [第 3 章 — SILVERLIGHT 中的布局管理](beginning-silverlight-5-in-c_21.md)
+ [第 3 章 — SILVERLIGHT 中的布局管理](beginning-silverlight-5-in-c_22.md)
+ [第 3 章 — SILVERLIGHT 中的布局管理](beginning-silverlight-5-in-c_23.md)
+ [第 3 章 — SILVERLIGHT 中的布局管理](beginning-silverlight-5-in-c_24.md)
+ [第 3 章 — SILVERLIGHT 中的布局管理](beginning-silverlight-5-in-c_25.md)
+ [第 3 章 — Silverlight 中的布局管理](beginning-silverlight-5-in-c_26.md)

## 第 4 章

+ [第 4 章](beginning-silverlight-5-in-c_27.md)

### Silverlight 控件

+ [Silverlight 控件](beginning-silverlight-5-in-c_28.md)
+ [输出结果如图 4-14 所示。请注意，正如预期的那样，你每次只能选中一个单选按钮，但可以点击任意数量的复选框。](beginning-silverlight-5-in-c_29.md)

## 第 5 章：数据绑定与 Silverlight 列表控件

+ [第 5 章 — 数据绑定与 Silverlight 列表控件](beginning-silverlight-5-in-c_40.md)
+ [第 5 章：数据绑定与 Silverlight 列表控件](beginning-silverlight-5-in-c_30.md)

### Silverlight 中的数据绑定

+ [Silverlight 中的数据绑定](beginning-silverlight-5-in-c_31.md)

### 元素绑定示例

1. 在 Visual Studio 2010 中新建一个 Silverlight 应用程序。将项目命名为 `ElementBinding`，并让 Visual Studio 创建一个 Web 应用程序项目来承载你的应用程序。 [beginning-silverlight-5-in-c_32.md]
2. 编辑 `MainPage.xaml` 文件，在根 `Grid` 中添加一个 `StackPanel`。在该 `StackPanel` 中放置一个 `ToggleButton` 和一个名为 `EnableButton` 的 `CheckBox`，使 `ToggleButton` 位于 `CheckBox` 上方。为 `StackPanel` 添加 20 的外边距，为 `ToggleButton` 和 `CheckBox` 添加 5 的外边距，以在控件之间增加一些间距。页面代码如下： [beginning-silverlight-5-in-c_33.md]
3. 接下来，你需要将 `ToggleButton` 的 `IsEnabled` 属性绑定到 `CheckBox` 的 `IsChecked` 属性。你可以使用本章前面介绍的单向绑定来实现。将 `ElementName` 设置为 `EnableButton`，即你为 `CheckBox` 指定的名称。更新后的源代码现在应如下所示： [beginning-silverlight-5-in-c_34.md]
4. 就这样！这个演示不需要编写任何代码。运行示例，你会看到 `ToggleButton` 处于启用状态，如图 5-6 所示。 [beginning-silverlight-5-in-c_35.md]
5. 现在取消选中“启用按钮”复选框，你会看到 `ToggleButton` 不再处于启用状态，如图 5-7 所示。 [beginning-silverlight-5-in-c_36.md]

### DataGrid 基础示例

1. 在 Visual Studio 2010 中新建一个 Silverlight 应用程序。将项目命名为 `SimpleDataGrid`，并让 Visual Studio 为你创建一个承载 Web 应用程序。 [beginning-silverlight-5-in-c_37.md]
2. 将 `DataGrid` 添加到你的应用程序中。为此，只需在 XAML 中将 `DataGrid` 添加到根 `Grid`，并将 `Margin` 属性设置为 10，以便在网格周围留出一些间距。此外，将 `DataGrid` 命名为 `grid`。请注意，默认情况下，`Grid` 的 `AutoGenerateColumns` 属性设置为 `true`。如果你打算手动定义列，则需要将此属性设置为 `false`。但是，由于你希望网格自动创建列，因此可以简单地省略该属性。`DataGrid` 定义如下： [beginning-silverlight-5-in-c_38.md]

#### DataGridTextColumn

+ [DataGridTextColumn](beginning-silverlight-5-in-c_39.md)

## 补充内容

+ [对 Expression Blend 的第一印象](beginning-silverlight-5-in-c_41.md)


+ [程序集缓存与部署](beginning-silverlight-5-in-c_48.md)
+ [第 16 章 — 部署](beginning-silverlight-5-in-c_49.md)
+ [VSInlineStyling 应用程序，281](beginning-silverlight-5-in-c_50.md)
+ [精通 Silverlight 5 的 C# 开发（第四版）](beginning-silverlight-5-in-c_51.md)
+ [托管你的 Silverlight 应用程序：网站还是 Web 应用程序？](beginning-silverlight-5-in-c_52.md)
+ [摘要](beginning-silverlight-5-in-c_53.md)
+ [动手实践：构建带自定义列的数据网格](beginning-silverlight-5-in-c_54.md)
+ [第 9 章：Silverlight 中的独立存储](beginning-silverlight-5-in-c_55.md)
+ [第 10 章：系统集成与设备支持](beginning-silverlight-5-in-c_56.md)
+ [第 11 章：Expression Blend 入门](beginning-silverlight-5-in-c_57.md)
+ [可视化 XAML 编辑器](beginning-silverlight-5-in-c_58.md)
+ [文档大纲](beginning-silverlight-5-in-c_59.md)
+ [封面](beginning-silverlight-5-in-c_60.md)
+ [欢迎使用 Silverlight 5](beginning-silverlight-5-in-c_61.md)
+ [Visual Studio 2010 简介](beginning-silverlight-5-in-c_62.md)
+ [Silverlight 中的布局管理](beginning-silverlight-5-in-c_63.md)
+ [Silverlight 控件](beginning-silverlight-5-in-c_64.md)
+ [数据绑定与 Silverlight 列表控件](beginning-silverlight-5-in-c_65.md)
+ [Silverlight 工具包](beginning-silverlight-5-in-c_66.md)
+ [数据访问与网络](beginning-silverlight-5-in-c_67.md)
+ [导航框架](beginning-silverlight-5-in-c_68.md)
+ [Silverlight 中的独立存储](beginning-silverlight-5-in-c_69.md)
+ [系统集成与设备支持](beginning-silverlight-5-in-c_70.md)
+ [Expression Blend 简介](beginning-silverlight-5-in-c_71.md)
+ [Silverlight 中的样式](beginning-silverlight-5-in-c_72.md)
+ [变换与动画](beginning-silverlight-5-in-c_73.md)
+ [自定义控件](beginning-silverlight-5-in-c_74.md)
+ [Silverlight 中的打印](beginning-silverlight-5-in-c_75.md)
+ [部署](beginning-silverlight-5-in-c_76.md)
+ [索引](beginning-silverlight-5-in-c_77.md)
+ [目录](beginning-silverlight-5-in-c_78.md)
