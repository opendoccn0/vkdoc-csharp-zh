# OOP 的第三大支柱：C# 的多态支持

## `virtual` 和 `override` 关键字

## 使用 Visual Studio IDE 重写虚拟成员

## 密封虚拟成员

## 理解抽象类

## 理解多态接口

## 理解成员隐藏

## 理解基类/派生类强制转换规则

### C# `as` 关键字

### C# `is` 关键字

## 顶级父类：`System.Object`

### 重写 `System.Object.ToString()`

### 重写 `System.Object.Equals()`

### 重写 `System.Object.GetHashCode()`

### 测试修改后的 `Person` 类

### `System.Object` 的静态成员

## 总结

![image](img/image01660.jpeg)

# 第 7 章：理解结构化异常处理

## 致错误、Bug 和异常

## .NET 异常处理的作用

## .NET 异常处理的构建块

### `System.Exception` 基类

### 最简单的示例

### 抛出一般异常

### 捕获异常

### 配置异常状态

#### `TargetSite` 属性

#### `StackTrace` 属性

#### `HelpLink` 属性

#### `Data` 属性

### 系统级异常（`System.SystemException`）

### 应用程序级异常（`System.ApplicationException`）

### 构建自定义异常，方法 1

### 构建自定义异常，方法 2

### 构建自定义异常，方法 3

### 处理多个异常

### 通用 `catch` 语句

### 重新抛出异常

### 内部异常

### `finally` 块

### 异常筛选器

### 使用 Visual Studio 调试未处理的异常

## 总结

![image](img/image01660.jpeg)

# 第 8 章：使用接口

## 理解接口类型

### 接口类型与抽象基类

### 定义自定义接口

### 实现接口

### 在对象级别调用接口成员

### 获取接口引用：`as` 关键字

### 获取接口引用：`is` 关键字

### 接口作为参数

### 接口作为返回值

### 接口类型数组

### 使用 Visual Studio 实现接口

### 显式接口实现

### 设计接口层次结构

### 使用接口类型实现多重继承

### `IEnumerable` 和 `IEnumerator` 接口

### 使用 `yield` 关键字构建迭代器方法

### 构建命名迭代器

### `ICloneable` 接口

### 更复杂的克隆示例

### `IComparable` 接口

### 使用 `IComparer` 指定多个排序顺序

### 自定义属性和自定义排序类型

## 总结

![image](img/image01660.jpeg)

# 第四部分：高级 C# 编程

## 第 9 章：集合与泛型

- 集合类的动机
- `System.Collections` 命名空间
- `System.Collections.Specialized` 命名空间概览
- 非泛型集合的问题
- 性能问题
- 类型安全问题
- 初识泛型集合
- 泛型类型参数的作用
- 为泛型类/结构指定类型参数
- 为泛型成员指定类型参数
- 为泛型接口指定类型参数
- `System.Collections.Generic` 命名空间
- 理解集合初始化语法
- 使用 `List<T>` 类
- 使用 `Stack<T>` 类
- 使用 `Queue<T>` 类
- 使用 `SortedSet<T>` 类
- 使用 `Dictionary<TKey, TValue>` 类
- `System.Collections.ObjectModel` 命名空间
- 使用 `ObservableCollection<T>`
- 创建自定义泛型方法
- 类型参数推断
- 创建自定义泛型结构与类
- 泛型代码中的 `default` 关键字
- 约束类型参数
- 使用 `where` 关键字的示例
- 缺少运算符约束
- 本章小结