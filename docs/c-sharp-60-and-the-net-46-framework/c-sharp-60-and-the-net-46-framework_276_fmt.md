# 部署到 SQL Server

## 总结

![image](img/image01660.jpeg) 第 24 章：LINQ to XML 入门

## 两种 XML API 的故事

### LINQ to XML：更好的 DOM

### VB 字面量语法：更好的 LINQ to XML

## `System.Xml.Linq` 命名空间的成员

## LINQ to XML 轴方法

## `XName`（和 `XNamespace`）的奇特之处

## 使用 `XElement` 和 `XDocument`

### 从数组和容器生成文档

### 加载和解析 XML 内容

### 操作内存中的 XML 文档

### 构建 LINQ to XML 应用的 UI

### 导入 `Inventory.xml` 文件

### 定义 LINQ to XML 辅助类

### 将 UI 连接到辅助类

## 总结

![image](img/image01660.jpeg) 第 25 章：Windows Communication Foundation 入门

## 分布式计算 API 的大杂烩

### DCOM 的角色

### COM+/企业服务的角色

### MSMQ 的角色

### .NET 远程处理的角色

### XML Web 服务的角色

### Web 服务标准

## WCF 的角色

### WCF 功能概述

### 面向服务架构概述

#### 原则 1：边界是显式的

#### 原则 2：服务是自治的

#### 原则 3：服务通过契约而非实现进行通信

#### 原则 4：服务兼容性基于策略

### WCF：核心要点

## 探究核心 WCF 程序集

## Visual Studio WCF 项目模板

### WCF 服务网站项目模板

## WCF 应用的基本组成

## WCF 的 ABC

### 理解 WCF 契约

### 理解 WCF 绑定

#### 基于 HTTP 的绑定

#### 基于 TCP 的绑定

#### 基于 MSMQ 的绑定

### 理解 WCF 地址

## 构建 WCF 服务

### `[ServiceContract]` 特性

### `[OperationContract]` 特性

### 作为操作契约的服务类型

### 托管 WCF 服务

### 在 `App.config` 文件中建立 ABC

### 针对 `ServiceHost` 类型进行编码

### 指定基址

### `ServiceHost` 类型的详细信息

### `<system.serviceModel>` 元素的详细信息

### 启用元数据交换

## 构建 WCF 客户端应用程序

### 使用 `svcutil.exe` 生成代理代码

### 使用 Visual Studio 生成代理代码

### 配置基于 TCP 的绑定

### 简化配置设置

### 利用默认终结点

### 使用多个绑定公开单个 WCF 服务

### 更改 WCF 绑定的设置

### 利用默认的 MEX 行为配置

### 刷新客户端代理并选择绑定

### 使用 WCF 服务库项目模板

### 构建一个简单的数学服务

### 使用 `WcfTestClient.exe` 测试 WCF 服务

### 使用 `SvcConfigEditor.exe` 修改配置文件

### 在 Windows 服务中托管 WCF 服务

### 在代码中指定 ABC

### 启用 MEX

### 创建 Windows 服务安装程序

### 安装 Windows 服务

### 从客户端异步调用服务

### 设计 WCF 数据协定

### 使用以 Web 为中心的 WCF 服务项目模板

### 实现服务协定

### `*.svc` 文件的作用

### 检查 `Web.config` 文件

### 测试服务

## 总结

![image](img/image01660.jpeg) 第七部分：Windows Presentation Foundation

![image](img/image01660.jpeg) 第 26 章：介绍 Windows Presentation Foundation 和 XAML

### WPF 背后的动机

#### 统一多样化的 API

#### 通过 XAML 实现关注点分离

#### 提供优化的渲染模型

#### 简化复杂的 UI 编程

### WPF 的多种形式

#### 传统桌面应用程序

#### 基于导航的 WPF 应用程序

#### XBAP 应用程序

#### WPF/Silverlight 关系

### 探究 WPF 程序集

#### `Application` 类的作用

#### 构建 `Application` 类

#### 枚举 Windows 集合

#### `Window` 类的作用

#### 构建无 XAML 的 WPF 应用程序

##### 创建强类型窗口

##### 创建简单的用户界面

##### 与应用程序级数据进行交互

##### 处理 `Window` 对象的关闭事件

##### 拦截鼠标事件

##### 拦截键盘事件

#### 仅使用 XAML 构建 WPF 应用程序

##### 在 XAML 中定义 `Window` 对象

##### 在 XAML 中定义 `Application` 对象

##### 使用 `msbuild.exe` 处理 XAML 文件

###### 将标记转换为 .NET 程序集

###### 将窗口 XAML 标记映射到 C# 代码

###### BAML 的作用

###### 将应用程序 XAML 标记映射到 C# 代码

###### XAML 到程序集的过程总结

##### 理解 WPF XAML 的语法

###### 介绍 Kaxaml

###### XAML XML 命名空间和 XAML “关键字”

###### 控制类和成员变量的可见性

###### XAML 元素、XAML 属性和类型转换器

###### 理解 XAML 属性元素语法

###### 理解 XAML 附加属性

###### 理解 XAML 标记扩展

#### 使用代码隐藏文件构建 WPF 应用程序

##### 为 `MainWindow` 类添加代码文件

##### 为 `MyApp` 类添加代码文件

##### 使用 `msbuild.exe` 处理代码文件

#### 使用 Visual Studio 构建 WPF 应用程序

##### WPF 项目模板

##### 工具箱与 XAML 设计器/编辑器

##### 使用属性窗口设置属性

##### 使用属性窗口处理事件

##### 在 XAML 编辑器中处理事件

##### 文档大纲窗口

##### 查看自动生成的代码文件

##### 使用 Visual Studio 构建自定义 XAML 编辑器

###### 设计窗口的图形用户界面

###### 实现 `Loaded` 事件

###### 实现按钮的 `Click` 事件

###### 实现 `Closed` 事件

###### 测试你的应用程序

##### 探索 WPF 文档

## 总结

![image](img/image01660.jpeg) 第 27 章：使用 WPF 控件编程

### 核心 WPF 控件概览

#### WPF 墨迹控件

#### WPF 文档控件

#### WPF 通用对话框

#### 细节尽在文档中

### Visual Studio WPF 设计器简要回顾

#### 使用 Visual Studio 操作 WPF 控件

#### 使用文档大纲编辑器

### 使用面板控制内容布局

#### 在 `Canvas` 面板中定位内容

#### 在 `WrapPanel` 面板中定位内容

#### 在 `StackPanel` 面板中定位内容

#### 在 `Grid` 面板中定位内容

##### 带有 `GridSplitter` 类型的网格

#### 在 `DockPanel` 面板中定位内容

#### 为面板类型启用滚动

#### 使用 Visual Studio 设计器配置面板

#### 使用嵌套面板构建窗口框架

### 构建菜单系统

#### 可视化构建菜单

### 构建工具栏

### 构建状态栏

### 最终确定 UI 设计

#### 实现 `MouseEnter`/`MouseLeave` 事件处理程序

#### 实现拼写检查逻辑

### 理解 WPF 命令

#### 内置命令对象

#### 将命令连接到 `Command` 属性

#### 将命令连接到任意操作

#### 使用打开和保存命令

### 理解路由事件

#### 路由冒泡事件的作用

#### 继续或停止冒泡

#### 路由隧道事件的作用

### 深入了解 WPF API 和控件

#### 使用 `TabControl`

##### 构建 Ink API 选项卡

###### 设计工具栏

###### `RadioButton` 控件

###### 处理 Ink API 选项卡的事件

###### `InkCanvas` 控件

###### `ComboBox` 控件

###### 保存、加载和清除 `InkCanvas` 数据

##### 文档 API 介绍

###### 块级元素与内联元素

###### 文档布局管理器

##### 构建文档选项卡

###### 使用代码填充 `FlowDocument`

###### 启用批注与便签

###### 保存与加载流文档

##### WPF 数据绑定模型介绍

###### 构建数据绑定选项卡

###### 使用 Visual Studio 建立数据绑定

###### `DataContext` 属性

###### 使用 `IValueConverter` 进行数据转换

###### 在代码中建立数据绑定

##### 构建 `DataGrid` 选项卡

### 理解依赖属性的作用

#### 检查现有依赖属性

#### 关于 CLR 属性包装器的重要说明

#### 构建自定义依赖属性

#### 添加数据验证例程

#### 响应属性更改

## 总结

![image](img/image01660.jpeg) 第 28 章：WPF 图形渲染服务

### 理解 WPF 的图形渲染服务

#### WPF 图形渲染选项

### 使用形状渲染图形数据

#### 向画布添加矩形、椭圆和线条

#### 从画布移除矩形、椭圆和线条

#### 使用折线与多边形

#### 使用路径

### WPF 画刷与画笔

#### 使用 Visual Studio 配置画刷

#### 在代码中配置画刷

#### 配置画笔

### 应用图形变换

#### 初识变换

#### 变换画布数据

#### 使用 Visual Studio 变换编辑器

##### 构建初始布局

##### 在设计时应用变换

##### 在代码中变换画布

### 使用绘图与几何图形渲染图形数据

#### 使用几何图形构建 `DrawingBrush`

#### 使用 `DrawingBrush` 进行绘制

# 在 `DrawingImage` 中包含绘图类型

## 使用矢量图像

### 将示例矢量图形文件转换为 XAML

### 将图形数据导入 WPF 项目

### 与标志交互

### 使用可视化层渲染图形数据

#### `Visual` 基类及其派生子类

#### 初识 `DrawingVisual` 类

#### 将可视化数据渲染到自定义布局管理器

#### 响应命中测试操作

## 总结

![image](img/image01660.jpeg)

# 第 29 章：WPF 资源、动画、样式与模板

## 理解 WPF 资源系统

### 使用二进制资源

### 使用对象（逻辑）资源

#### `Resources` 属性的作用

#### 定义窗口级资源

#### `{StaticResource}` 标记扩展

#### `{DynamicResource}` 标记扩展

### 应用程序级资源

#### 定义合并资源字典

#### 定义纯资源程序集