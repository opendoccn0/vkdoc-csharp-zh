# 第 3 章：事件处理

动态数组有多种形式和实现方式，针对不同目的进行了优化。

一种著名的实现称为*链表*，它只是一个项目的线性列表，当项目被添加或移除时，列表会相应地增长或缩小。对于 `NotificationsManager` 以及跟踪事件和通知，我们将使用链表，外加一个类似哈希表的列表，称为 `Dictionary`。`Dictionary` 是一个特殊的动态数组类，它并非 Unity API 的一部分，而是 Microsoft .NET Framework 的一部分。Unity 允许我们通过一个名为 Mono 的跨平台实现（[www.mono-project.com/Main_Page](http://www.mono-project.com/Main_Page)）来使用这些 .NET 类。

Unity 在“底层”使用了这个框架。`Dictionary` 类的工作方式类似于一个*键值*数据库。查看图 3-6 了解它如何与 `NotificationsManager` 类相关联。

***图 3-6.** NotificationsManager 类的 Dictionary 示例结构。监听器列表按事件类型组织并可搜索*



