# 目录

## 第 1 章：XML 与.NET Framework 简介

- 什么是 XML？
- XML 的优势
- XML 驱动的应用程序
- XML 语法规则
    - 标记区分大小写
    - 文档必须有且仅有一个根元素
    - 开始标签必须有结束标签
    - 开始标签和结束标签必须正确嵌套
    - 属性值必须用引号括起来
- `DTD`与`XML Schema`
- 解析 XML 文档
- `XSLT`
- `XPath`
- `.NET Framework`
- `.NET Framework`与`XML`
- 程序集与命名空间
- `.NET Framework`的经典 XML 解析模型
- `.NET Framework`基于`LINQ`的解析模型
- `.NET`配置文件
- `ADO.NET`
- `ASP.NET Web Forms`服务器控件
- XML 序列化
- Web 服务、`WCF`服务与`Web API`
- XML 文档注释
- `XAML`标记
- `SQL Server` XML 功能
- 使用`Visual Studio`
- 创建`Windows Forms`应用程序
- 创建类库
- 本章小结

## 第 2 章：使用文档对象模型操作 XML 文档

- 使用`DOM`解析器
- 了解何时使用`DOM`
- 一个 XML 文档示例
- 打开现有 XML 文档进行解析
- 导航 XML 文档
- 查找特定元素和节点
- 使用`GetElementsByTagName()`方法检索特定元素
- 使用`GetElementById()`方法检索特定元素
- 使用`SelectNodes()`方法选择特定节点
- 使用`SelectSingleNode()`方法选择单个特定节点
- 修改 XML 文档
- 在不同节点间导航
- 修改现有内容
- 删除现有内容
- 添加新内容
- 使用辅助方法
- 处理空白
- 处理命名空间
- 理解`XmlDocument`类的事件
- 本章小结

## 第 3 章：读取和写入 XML 文档

- 什么是 XML 读取器和写入器？
- 何时使用读取器和写入器
- 读取器类
    - `XmlTextReader`类
    - `XmlValidatingReader`类
    - `XmlNodeReader`类
- 使用`XmlTextReader`读取 XML 文档
    - 打开 XML 文档
    - 读取属性、元素和值
    - 使用名称表提高性能
    - 处理命名空间
- 在元素间移动
    - `ReadSubTree()`方法
    - `ReadToDescendant()`方法
    - `ReadToFollowing()`方法
    - `ReadToNextSibling()`方法
    - `Skip()`方法
- 在属性间移动
- 读取内容
    - `ReadInnerXml()`方法
    - `ReadOuterXml()`方法
    - `ReadString()`方法
- 使用`XmlTextWriter`写入 XML 文档
    - 将列导出为元素
    - 将列导出为属性
    - 指定字符编码
    - 格式化输出
    - 包含命名空间支持
- 处理非文本数据
    - 序列化数据
    - 反序列化数据
- 本章小结

## 第 4 章：使用 XPath 数据模型访问 XML 文档

- `XPath`概述
- 位置路径
- 轴
- 节点测试
- 谓词
- 综合应用
- `XPath`函数
- `XPath`数据模型
- 创建`XPathNavigator`
- 使用`XPathNavigator`导航 XML 文档
- 选择节点
- 在属性间导航
- 检索内部和外部 XML
- 从`XPathNavigator`获取`XmlReader`
- 从`XPathNavigator`获取`XmlWriter`
- 使用`XPathNavigator`类编辑 XML 文档
- 本章小结

## 第 5 章：验证 XML 文档

- 为 XML 文档提供结构
- 文档类型定义（`DTD`）
- XML 数据简化（`XDR`）Schema
- XML Schema 定义（`XSD`）Schema
- 为 XML 文档创建结构
    - `Employees.xml`的结构
    - 创建`DTD`
    - 创建 XML Schema
- 使用 Schema 对象模型（`SOM`）创建 Schema
    - 核心`SOM`类
    - 使用`SOM`创建 XML Schema
- 将`DTD`和 XML Schema 附加到 XML 文档
    - 内联`DTD`
    - 外部`DTD`
    - 内联 XML Schema
    - 外部 XML Schema
- 将常用 Schema 添加到 Schema 缓存
- 使用`XmlReader`验证 XML 文档
- 使用`XmlDocument`验证 XML 文档
- 使用`XPathNavigator`验证 XML 文档
- 通过代码指定 XML Schema
- 本章小结

## 第 6 章：使用 XSLT 转换 XML

- `XSLT`概述
- 使用`<xsl:apply-templates>`应用模板
- 使用`<xsl:if>`进行分支
- 使用`<xsl:choose>`和`<xsl:when>`进行分支
- 转换元素和属性
- `XslCompiledTransform`类
- 使用`XslCompiledTransform`执行转换
- 向转换传递参数
- 在`XSLT`样式表中使用脚本块
- 使用扩展对象
- 编译`XSLT`样式表
- 本章小结

## 第 7 章：ADO.NET 中的 XML

- `ADO.NET`架构概述
- 连接式数据访问
- 断开式数据访问
- `ADO.NET`数据提供程序
- `ADO.NET`类
- XML 与连接式数据访问
    - 使用`ExecuteXmlReader()`方法
- XML 与断开式数据访问
    - 理解`DataSet`
    - 理解`DataAdapter`
    - 使用`DataSet`和`DataAdapter`
    - 将`DataSet`内容保存为 XML
    - 将 XML 数据读入`DataSet`
    - 基于 XML 文件动态生成菜单
- 仅读取 Schema 信息
- 创建类型化`DataSet`
    - 使用`Visual Studio`创建类型化`DataSet`
    - 使用`xsd.exe`工具创建类型化`DataSet`
- 本章小结

## 第 8 章：XML 序列化

- 理解序列化的不同风格
- XML 序列化涉及的类
- 使用`XmlSerializer`序列化和反序列化对象
    - 处理反序列化期间引发的事件
- 序列化和反序列化复杂类型
- 序列化与继承
- 自定义序列化后的 XML
- 使用`DataContractSerializer`序列化和反序列化对象
- 自定义序列化后的 XML
- 使用`SoapFormatter`序列化和反序列化对象
- 自定义 SOAP 序列化
- 本章小结

## 第 9 章：Web 服务中的 XML

- 什么是 Web 服务？
- 创建和使用 Web 服务
    - 创建 Web 服务
    - 为 Web 服务创建代理
    - 创建调用 Web 方法的窗体
- 理解`SOAP`
- 使用`SOAP`标头
- 自定义 XML 序列化
- 理解`WSDL`文档
    - 消息
    - 类型定义
    - 端口类型
    - 绑定
    - 服务
- `WSDL`总结
- 本章小结

## 第 10 章：WCF 与 Web API 中的 XML

- 基于操作的服务与基于资源的服务
- 理解`WCF`术语
- 创建和使用`WCF`服务
    - 创建服务
    - 托管服务
    - 使用服务
    - 测试主机和客户端
- 在`IIS`中托管`WCF`服务
- 理解 XML 在`WCF`服务中的作用
    - 使用`XmlSerializer`替代`DataContractSerializer`
- 理解`REST`服务
- 使用`WCF`创建`REST`服务
- 创建使用`EmployeeManager REST`服务的客户端
- 使用`Web API`创建`REST`服务
- 创建使用`EmployeeManager Web API`服务的客户端
    - 使用`XmlSerializer`替代`DataContractSerializer`
- 本章小结

## 第 11 章：SQL Server 中的 XML

- 使用`SELECT`语句的 XML 扩展
- `FOR XML`子句
- 使用`OPENXML`
- 使用`SQLXML`功能
    - `SQLXML`托管类
- XML 数据类型
    - 创建包含 XML 列的表
    - 插入、修改和删除 XML 数据
- XML 数据类型的方法
- XML 数据修改语言（`XML DML`）
- XML 数据类型中的`XQuery`支持
- 本章小结

## 第 12 章：.NET Framework 中的 XML

- 使用`XAML`定义`WPF`用户界面

## 第 12 章：使用 XML

- 在 WPF 应用程序中显示 XML 数据
- 在 ASP.NET 中使用 XML
- XML 与 ASP.NET
- XML 数据源控件
- 使用站点地图
- 使用`SiteMapPath`控件
- 使用`SiteMapDataSource`控件
- 使用 XML 控件
- 使用.NET Framework 配置系统
- `web.config`文件的结构
- `Web.config`继承
- 使用`Web.config`执行常见配置任务
- 存储和检索应用程序配置设置
- 存储和检索数据库连接字符串
- 使用表单身份验证
- 配置会话状态
- 显示自定义错误页面
- 使用 XML 注释为代码添加文档
- 创建类库
- 使用 Sandcastle 帮助文件生成器生成帮助文件
- 本章小结

## 第 13 章：使用 LINQ to XML

- LINQ 概述
- 使用 LINQ 查询
- 经典 XML 技术与 LINQ to XML
- 使用 XML 片段
- XML 树的可视化构建
- 命名空间处理的简便性
- 重命名 XML 节点
- 加载 XML 的静态方法
- 空白处理
- XML 转换
- 何时使用 LINQ to XML
- LINQ to XML 类层次结构
- 打开现有 XML 文档进行解析
- 导航 XML 树
- 查找特定元素和属性
- 使用`Descendants()`方法检索特定元素
- 基于属性值进行搜索
- 修改 XML 数据
- 加载 XML 文档
- 在不同节点间导航
- 添加新内容
- 修改现有内容
- 删除现有内容
- 将修改后的 XML 树保存到文件
- 显示员工详细信息
- `XElement`类的事件
- 处理空白
- 处理命名空间
- 在构建元素时指定命名空间
- 验证 XML 文档
- 转换 XML 树
- 改变 XML 树的形状
- 投影新类型
- 本章小结

## 附录 A：创建自定义`XmlReader`和`XmlWriter`

- 创建自定义`XmlReader`
- 继承自`XmlReader`
- 创建`TableReader`类
- 使用`TableReader`类
- 创建自定义`XmlWriter`
- 继承自`XmlWriter`
- 创建`RssWriter`类
- 使用`RssWriter`类
- 本章小结

## 附录 B：资源

- W3C XML 规范网站
- W3C XML Schema 规范网站
- W3C XPath 相关信息网站
- W3C XSL 相关信息网站
- W3C SOAP 规范网站
- `System.Xml`参考
- .NET/ASP.NET/WCF/Web API
- 维基百科——XML 部分
- 作者关于.NET 和 Web 开发的网站
- XML 记事本——XML 编辑器
- Sandcastle 帮助文件生成器
- SQLXML 编程
- 索引
- 关于作者与技术审校者
- 关于作者
- 关于技术审校者