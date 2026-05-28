# C# 核心编程结构，第一部分

本章通过介绍一些独立的、简短的主题，正式开始你对 C# 编程语言的系统学习，在探索 .NET Framework 时，你必须熟练掌握这些主题。首先要做的事情是理解如何构建程序的`应用程序对象`，并检查可执行程序入口点（`Main()` 方法）的组成。接下来，你将研究基本的 C# 数据类型（以及它们在 `System` 命名空间中的等效类型），包括对 `System.String` 和 `System.Text.StringBuilder` 类的检查。

了解了基本 .NET 数据类型的细节后，你将学习多种数据类型转换技术，包括缩窄操作、扩宽操作以及 `checked` 和 `unchecked` 关键字的使用。

本章还将探讨 C# `var` 关键字的作用，它允许你`隐式地`定义局部变量。正如你将在本书后面看到的，在使用 LINQ 技术集时，隐式类型非常有用，有时甚至是强制性的。本章最后将快速介绍 C# 关键字和运算符，它们允许你使用各种循环和决策结构来控制应用程序的流程。

## 简单 C# 程序的结构

C# 要求所有程序逻辑都必须包含在类型定义中（回顾第 1 章，`类型`是一个通用术语，指代集合 {类、接口、结构、枚举、委托} 中的成员）。与许多其他语言不同，在 C# 中不能创建全局函数或全局数据点。相反，所有数据成员和所有方法都必须包含在类型定义中。为了开始学习，创建一个名为 `SimpleCSharpApp` 的新控制台应用程序项目。你可能会同意，初始 `Program.cs` 文件中的代码相当平淡无奇。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace SimpleCSharpApp
{
  class Program
  {
    static void Main(string[] args)
    {
    }
  }
}
```

鉴于此，用以下代码语句更新 `Program` 类的 `Main()` 方法：

```csharp
class Program
{
  static void Main(string[] args)
  {
    // 向用户显示一条简单消息。
    Console.WriteLine("***** 我的第一个 C# 应用程序 *****");
    Console.WriteLine("Hello World!");
    Console.WriteLine();

    // 在关闭前等待按下 Enter 键。
    Console.ReadLine();
  }
}
```