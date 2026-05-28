# 理解 WPF 的动画服务

## 动画类类型的作用

## `To`、`From` 和 `By` 属性

## 时间线基类的作用

## 在 C# 代码中编写动画

## 控制动画的节奏

## 反转和循环播放动画

## 在 XAML 中编写动画

## 故事板的作用

## 事件触发器的作用

## 使用离散关键帧制作动画

## 理解 WPF 样式的作用

## 定义并应用样式

## 覆盖样式设置

## 使用 `TargetType` 限制样式的应用范围

## 使用 `TargetType` 自动应用样式

## 继承现有样式

## 使用触发器定义样式

## 使用多个触发器定义样式

## 动画样式

## 以编程方式分配样式

## 逻辑树、可视化树和默认模板

## 以编程方式检查逻辑树

## 以编程方式检查可视化树

## 以编程方式检查控件的默认模板

## 使用触发器框架构建控件模板

## 将模板作为资源

## 使用触发器融入视觉提示

## `{TemplateBinding}` 标记扩展的作用

## `ContentPresenter` 的作用

## 将模板融入样式

## 总结

![image](img/image01660.jpeg)

# 第 30 章：通知、命令、验证和 MVVM

## 介绍模型-视图-视图模型

### 模型

### 视图

### 视图模型

### 贫血模型或视图模型

### WPF 绑定通知系统

### 可观察模型和集合

### 添加绑定和数据

### 以编程方式更改车辆数据

### 可观察模型

### 可观察集合

## 验证

### 为验证示例更新示例

### 验证类

### 验证选项

### 使用数据注解

### 添加数据注解

### 检查基于数据注解的验证错误

### 自定义 `ErrorTemplate`

### 创建自定义命令

### 实现 `ICommand` 接口

### 更新 `MainWindow.xaml.cs`

### 更新 `MainWindow.xaml`

### 将命令附加到 `CommandManager`

### 测试应用程序

### 添加剩余命令

### 完全实现 MVVM

### 将数据源移出视图

### 将命令移至视图模型

### 为 MVVM 更新 `AutoLotDAL`

### 更新 `AutoLotDAL` 模型

### 完整的 MVVM 示例

### 在 Entity Framework 中使用 `ObjectMaterialized`

## 总结

![image](img/image01660.jpeg)

# 第八部分：ASP.NET

![image](img/image01660.jpeg)

# 第 31 章：介绍 ASP.NET Web Forms

## HTTP 的作用

### HTTP 请求/响应周期

### HTTP 是一种无状态协议

### 理解 Web 应用程序与 Web 服务器

### IIS 虚拟目录的作用

### IIS Express

## HTML 的作用

### HTML 文档结构

### HTML 表单的作用

### Visual Studio HTML 设计器工具

### 构建 HTML 表单

## 客户端脚本的作用

### 客户端脚本示例

## 回发到 Web 服务器

### Web Forms 下的回发机制

## Web Forms API 概述

### Web Forms 2.0 及更高版本的主要特性

### Web Forms 3.5（及 .NET 3.5 SP1）及更高版本的主要特性

### Web Forms 4.0 的主要特性

### Web Forms 4.5 和 4.6 的主要特性

## 构建单文件 Web Forms Web 应用

### 引用 AutoLotDAL.dll

### 设计用户界面

### 添加数据访问逻辑

## ASP.NET 指令的作用

### 分析“脚本”块

### 分析 ASP.NET 控件声明

## 使用代码文件构建 ASP.NET 网页

### 引用 AutoLotDAL 项目

### 更新代码文件

## 调试和跟踪 ASP.NET 页面

## ASP.NET 网站与 ASP.NET Web 应用程序

### 为 ASP.NET 网站启用 C# 6

### ASP.NET 网站目录结构

### 引用程序集

### App_Code 文件夹的作用

## Page 类型的继承链

### 与传入的 HTTP 请求交互

### 获取浏览器统计信息

### 访问传入的表单数据

### IsPostBack 属性

### 与传出的 HTTP 响应交互

### 发出 HTML 内容

### 重定向用户

## ASP.NET 网页的生命周期

### AutoEventWireup 属性的作用

### 错误事件

## Web.config 文件的作用

## ASP.NET 网站管理工具

## 总结

![image](img/image01660.jpeg)

# 第 32 章：ASP.NET Web 控件、母版页和主题

## 理解 Web 控件的本质

### 理解服务器端事件处理

### AutoPostBack 属性

### Control 和 WebControl 基类

### 枚举包含的控件

### 动态添加和移除控件

### 与动态创建的控件交互

### WebControl 基类的功能

## Web Forms 控件的主要类别

### 关于 System.Web.UI.HtmlControls 的简要说明

### Web 控件文档

## 构建 Web Forms 汽车网站

### 使用 Web Forms 母版页

### 配置 TreeView 控件站点导航逻辑

### 使用 SiteMapPath 类型建立面包屑导航

### 配置 AdRotator 控件

### 定义默认内容页面

### 设计库存内容页面

### 将 AutoLotDAL 和 Entity Framework 添加到 AspNetCarsSite 站点

### 用数据填充 GridView 控件

### 启用就地编辑功能

### 启用排序和分页功能

### 启用筛选功能

### 设计“组装汽车”内容页面

## 验证控件的作用

### 启用客户端 JavaScript 验证支持

### RequiredFieldValidator 验证控件

### RegularExpressionValidator 验证控件

### RangeValidator 验证控件

### CompareValidator 验证控件

### 创建验证摘要

### 定义验证组

### 使用数据注解进行验证

## 使用主题

### 理解 *.skin 文件

### 应用站点级主题

### 在页面级别应用主题

### SkinID 属性

### 以编程方式分配主题

## 小结

![image](img/image01660.jpeg)

# 第 33 章：ASP.NET 状态管理技术

## 状态问题

## ASP.NET 状态管理技术

### 理解 ASP.NET 视图状态的作用

### 演示视图状态

### 添加自定义视图状态数据

## Global.asax 文件的作用

### 全局最后机会异常事件处理程序

### HttpApplication 基类

## 理解应用程序/会话的区别

### 维护应用程序级状态数据

### 修改应用程序数据

### 处理 Web 应用程序关闭

### 使用应用程序缓存

### 数据缓存的乐趣

### 修改 *.aspx 文件

## 维护会话数据

### HttpSessionState 的其他成员

## 理解 Cookie

### 创建 Cookie

### 读取传入的 Cookie 数据

## `<sessionState>` 元素的作用

### 在 ASP.NET 会话状态服务器中存储会话数据

### 在专用数据库中存储会话数据

## ASP.NET Profile API 简介

### ASPNETDB.mdf 数据库

### 在 web.config 中定义用户配置文件

### 以编程方式访问配置文件数据

### 对配置文件数据进行分组并持久化自定义对象

## 小结

![image](img/image01660.jpeg)

# 第 34 章：ASP.NET MVC 和 Web API

## MVC 模式简介

### 模型

### 视图

### 控制器

### 为什么选择 MVC？

## 进入 ASP.NET MVC

### 构建你的第一个 ASP.NET MVC 应用程序

### 新建项目向导

### 基础 MVC 项目的组件

### 将 NuGet 包更新到当前版本

### 测试驱动你的站点

## 路由

### URL 模式

### 为“联系”和“关于”页面创建路由

### 使用路由重定向用户

## 添加 AutoLotDAL

## 控制器和操作

### 添加 Inventory 控制器

### 检查自动生成的视图

## MVC 控制器