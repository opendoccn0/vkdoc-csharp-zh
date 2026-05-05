# 文档大纲



*   面向 ASP.NET 开发者的 jQuery 2 入门
    *   内容概览
    *   目录
    *   关于作者
    *   关于技术审校
    *   致谢
    *   引言
    *   第 1 章：你需要了解的 JavaScript
        *   你的第一个 JavaScript 程序
        *   基本编程结构
            *   语句
            *   注释
            *   内置函数
            *   数据类型
                *   字符串
                *   数字
                *   布尔值
                *   对象
            *   变量
            *   数组
            *   条件判断
            *   循环
        *   字符串操作
            *   获取字符串长度
            *   查找子字符串
            *   提取子字符串
            *   替换子字符串
            *   从字符串获取数组
            *   改变字符串大小写
            *   移除字符串首尾空白
        *   数字操作
            *   将字符串转换为数字
            *   指定小数位数
            *   确定数字的总位数
        *   日期和时间操作
        *   编写函数
        *   在单独文件中编写 JavaScript 代码
        *   错误处理
        *   小结
    *   第 2 章：初识 jQuery
        *   什么是 jQuery？
            *   jQuery 是一个 JavaScript 库
            *   jQuery 快速、小巧且功能丰富
            *   jQuery 简化了 HTML 文档遍历、事件处理、动画和 Ajax 交互
            *   jQuery 旨在改变你编写 JavaScript 的方式
        *   jQuery 能为你做什么？
            *   选择 HTML DOM 元素
            *   处理事件
            *   操作 DOM 元素及其内容
            *   为网页添加炫酷效果和动画
            *   向服务器端资源发起 Ajax 调用
        *   jQuery 1.x 与 2.x
        *   将 jQuery 添加到 ASP.NET 项目
            *   将 jQuery 库副本添加到本地文件夹
            *   使用 jQuery NuGet 包添加 jQuery 库
            *   从内容分发网络 (CDN) 引用 jQuery 库
                *   使用 CDN 的好处
        *   从 Web Forms 和 Views 中引用 jQuery
        *   Visual Studio IDE 与 jQuery 代码
            *   代码格式化和导航
            *   IntelliSense
            *   引用指令
            *   调试 JavaScript 和 jQuery 代码
        *   在 ASP.NET Web Forms 中编写你的第一个 jQuery 程序
            *   匿名函数
            *   链式调用 jQuery 方法
            *   服务器控件 ID 与 jQuery ID 选择器
        *   在 ASP.NET MVC 中编写你的第一个 jQuery 程序
        *   小结
    *   第 3 章：ASP.NET 控件与 jQuery 选择器
        *   jQuery 选择器概述
        *   基本选择器
        *   基本过滤器
        *   属性选择器
        *   子元素过滤器
        *   内容过滤器
        *   表单过滤器
        *   层级过滤器
        *   可见性过滤器
        *   在 ASP.NET MVC 中使用选择器
        *   小结
    *   第 4 章：事件处理
        *   事件处理概述
            *   处理与触发事件
            *   获取事件信息
        *   处理常见事件
            *   窗口和文档事件
            *   鼠标事件
            *   键盘事件
            *   表单事件
        *   高级事件处理概念
            *   阻止默认事件行为
            *   传递事件数据
            *   使用 on()、off() 和 trigger()
        *   小结
    *   第 5 章：DOM 操作与动态内容
        *   CSS 类与样式
        *   操作属性与特性
        *   更改 DOM 元素的内容
        *   添加和移除 DOM 元素
        *   复制 DOM 元素
        *   创建 RSS 阅读器小部件
        *   小结
    *   第 6 章：遍历及其他实用方法
        *   树遍历
            *   使用树遍历方法
        *   过滤
            *   使用过滤方法
        *   迭代与搜索
            *   使用 each() 和 find()
        *   访问自定义数据属性
            *   使用 data() 方法
        *   其他实用方法
        *   小结
    *   第 7 章：效果与动画
        *   显示和隐藏元素
        *   添加滑动效果
        *   添加淡入淡出效果
        *   执行自定义动画
        *   停止动画
        *   小结
    *   第 8 章：Ajax 技术
        *   Ajax 概述
        *   使用 Ajax 的好处
            *   性能
            *   交互式用户界面
            *   用户体验
        *   理解 JSON 格式
            *   理解 Json.NET
        *   jQuery Ajax 方法
            *   使用 load() 加载 HTML 标记
            *   使用 $.getScript() 加载并执行脚本
            *   使用 $.get() 发起 GET 请求
            *   使用 $.getJSON() 发起 GET 请求
            *   使用 $.post() 发起 POST 请求
        *   使用 $.ajax() 方法
            *   jqXHR 对象
            *   向 ASMX Web 服务发起 Ajax 调用
            *   向页面方法发起 Ajax 调用
            *   向 WCF 服务发起 Ajax 调用
            *   向控制器动作发起 Ajax 调用
            *   向 Web API 发起 Ajax 调用
        *   小结
    *   第 9 章：创建和使用插件
        *   理解 jQuery 插件
            *   使用 PowerTip 插件
            *   自定义 PowerTip 工具提示
        *   JavaScript 函数原型概述
        *   创建你自己的插件
            *   定义基本插件
            *   支持链式调用
            *   保留 $ 的含义
            *   为插件添加动作
            *   遍历选中的 DOM 元素
            *   使插件可配置
        *   开发一个 popupAd 插件
        *   小结
    *   第 10 章：jQuery UI 与 jQuery Mobile
        *   jQuery UI 概述
            *   下载和引用 jQuery UI
            *   使用 Accordion 小部件
                *   处理 beforeActive 和 create 事件
                *   更改默认主题
        *   jQuery Mobile 概述
            *   开发移动 Web 应用程序
            *   下载和安装 jQuery Mobile
        *   使用 jQuery Mobile
            *   创建 Home 控制器
            *   开发 Index 视图
            *   创建 Edit 视图
            *   创建 Update 视图并测试应用程序
        *   在 ASP.NET 中检测移动设备
            *   在 Web Forms 中检测移动设备
            *   在 MVC 中检测移动设备
        *   小结
    *   第 11 章：ASP.NET 应用程序的实用 jQuery 技巧
        *   技巧 1：将 GridView 数据转换为 CSV
        *   技巧 2：实现基于 Ajax 的分页
        *   技巧 3：表格中的客户端排序
        *   技巧 4：创建级联下拉列表
        *   技巧 5：创建自动完成文本框
        *   技巧 6：上传文件
        *   小结
    *   附录：学习资源
        *   官方 jQuery 项目网站
            *   jQuery 学习中心
            *   jQuery API 文档
            *   jQuery UI 文档
            *   jQuery Mobile 文档
            *   jQuery 官方博客
        *   作者网站
            *   关于 ASP.NET、HTML5 和 jQuery 的文章
        *   其他网站
            *   Mozilla 开发者网络上的 JavaScript
            *   学习 jQuery
            *   面向设计师的 jQuery
            *   jQuery 插件注册表
    *   索引



## 目录

面向 ASP.NET 开发人员的 jQuery 2 入门 内容概览 目录 关于作者 关于技术审校 致谢 引言 第 1 章：你需要了解的 JavaScript 你的第一个 JavaScript 程序 基本编程结构 语句 注释 内置函数 数据类型 字符串 数字 布尔值 对象 变量 数组 条件检查 循环 处理字符串 查找字符串长度 在字符串中查找子字符串 提取字符串的一部分 替换字符串的一部分 从字符串获取数组 更改字符串字符大小写 移除字符串开头和结尾的空白字符 处理数字 将字符串转换为数字 确定小数点后的位数 确定数字的总位数 处理日期和时间 编写函数 在单独的文件中编写 JavaScript 代码 错误处理 总结 第 2 章：初识 jQuery 什么是 jQuery？ jQuery 是一个 JavaScript 库 jQuery 快速、小巧且功能丰富 jQuery 简化了 HTML 文档遍历、事件处理、动画和 Ajax 交互 jQuery 旨在改变你编写 JavaScript 的方式 jQuery 能为你做什么？ 选择 HTML DOM 元素 处理事件 操作 DOM 元素及其内容 为网页添加炫酷效果和动画 向服务器端资源发起 Ajax 调用 jQuery 1.x 和 2.x 将 jQuery 添加到 ASP.NET 项目 将 jQuery 库副本添加到本地文件夹 使用 jQuery NuGet 包添加 jQuery 库 从内容分发网络 (CDN) 引用 jQuery 库 使用 CDN 的好处 从 Web 窗体和视图引用 jQuery Visual Studio IDE 和 jQuery 代码 代码格式化和导航 IntelliSense 引用指令 调试 JavaScript 和 jQuery 代码 在 ASP.NET Web 窗体中编写你的第一个 jQuery 程序 匿名函数 链式调用 jQuery 方法 服务器控件 ID 和 jQuery ID 选择器 在 ASP.NET MVC 中编写你的第一个 jQuery 程序 总结 第 3 章：ASP.NET 控件与 jQuery 选择器 jQuery 选择器概述 基本选择器 基本过滤器 属性选择器 子元素过滤器 内容过滤器 表单过滤器 层级过滤器 可见性过滤器 在 ASP.NET MVC 中使用选择器 总结 第 4 章：事件处理 事件处理概述 处理和触发事件 获取事件信息 处理常见事件 窗口和文档事件 鼠标事件 键盘事件 表单事件 高级事件处理概念 阻止默认事件行为 传递事件数据 使用 on()、off() 和 trigger() 总结 第 5 章：DOM 操作与动态内容 CSS 类与样式 处理属性和特性 更改 DOM 元素的内容 添加和移除 DOM 元素 复制 DOM 元素 创建一个 RSS 阅读器小部件 总结 第 6 章：遍历及其他实用方法 树遍历 使用树遍历方法 过滤 使用过滤方法 迭代与搜索 使用 each() 和 find() 访问自定义数据属性 使用 data() 方法 其他实用方法 总结 第 7 章：效果与动画 显示和隐藏元素 添加滑动效果 添加淡入淡出效果 执行自定义动画 停止动画 总结 第 8 章：Ajax 技术 Ajax 概述 使用 Ajax 的好处 性能 交互式用户界面 用户体验 理解 JSON 格式 理解 Json.NET jQuery Ajax 方法 使用 load() 加载 HTML 标记 使用 $.getScript() 加载并执行脚本 使用 $.get() 发起 GET 请求 [使用 $.getJSON() 发起 GET 请求](#part0000_split_002.



使用 $.post() 方法发起 POST 请求 使用 $.ajax() 方法 jqXHR 对象 向 ASMX Web 服务发起 Ajax 调用 向页面方法发起 Ajax 调用 向 WCF 服务发起 Ajax 调用 向控制器操作发起 Ajax 调用 向 Web API 发起 Ajax 调用 总结 第 9 章：创建和使用插件 理解 jQuery 插件 使用 PowerTip 插件 自定义 PowerTip 工具提示 JavaScript 函数原型概述 创建你自己的插件 定义基础插件 支持链式调用 保留 $ 的含义 为插件添加操作 遍历选中的 DOM 元素 使插件可配置 开发一个 popupAd 插件 总结 第 10 章：jQuery UI 与 jQuery Mobile jQuery UI 概述 下载并引用 jQuery UI 使用 Accordion 组件 处理 beforeActive 和 create 事件 更改默认主题 jQuery Mobile 概述 开发移动 Web 应用程序 下载并安装 jQuery Mobile 使用 jQuery Mobile 创建 Home 控制器 开发 Index 视图 创建 Edit 视图 创建 Update 视图并测试应用程序 在 ASP.NET 中检测移动设备 在 Web Forms 中检测移动设备 在 MVC 中检测移动设备 总结 第 11 章：适用于 ASP.NET 应用程序的实用 jQuery 技巧 技巧 1：将 GridView 数据转换为 CSV 技巧 2：实现基于 Ajax 的分页 技巧 3：表格中的客户端排序 技巧 4：创建级联下拉列表 技巧 5：创建自动完成文本框 技巧 6：上传文件 总结 附录：学习资源 官方 jQuery 项目网站 jQuery 学习中心 jQuery API 文档 jQuery UI 文档 jQuery Mobile 文档 jQuery 官方博客 作者网站 关于 ASP.NET、HTML5 和 jQuery 的文章 其他网站 Mozilla 开发者网络上的 JavaScript 学习 jQuery 面向设计师的 jQuery jQuery 插件注册表 索引****************************
