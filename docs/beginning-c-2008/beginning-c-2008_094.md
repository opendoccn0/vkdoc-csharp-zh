# 第 11 章：探索 .NET 泛型

第 9 章解释了如何使用列表、委托和 Lambda 表达式。在该章中，你还看到了一个使用 .NET 泛型与列表结合来管理对象实例集合的示例。

本章的主要焦点是 .NET 泛型以及如何在黑盒上下文中使用它们（即代码不知道 .NET 泛型参数类型的具体细节）。次要焦点是更详细地实现 Lambda 表达式。为了演示这些概念，我们将扩展第 9 章中引入的电子表格示例。目的是让你熟练掌握 .NET 泛型和 Lambda 表达式，你很可能在自己的生产代码中使用它们，这样你的项目中就不会出现意外。

## 为什么要使用 .NET 泛型？

这里有一个让你惊讶的事实：并没有强制要求使用 .NET 泛型。所以我想你可以跳过本章，直接跳到第 12 章。实际上，那将是一个错误。我同样可以说不需要 C# 属性，也不需要任何其他增强编程能力的 C# 构造。我们拥有 C# 属性和 .NET 泛型的原因是为了支持编程的优雅性和表现力。所以，请阅读本章！

为了更好地理解我的观点，请考虑这串单词：*鸭子走路扁平脚嘎嘎叫大声*

读完这些单词后，你大致能明白在说什么，但可能不完全确定其意图。没有 .NET 泛型的 C# 可以比作这串单词——你用代码表达想法，但有些东西并不像你希望的那样清晰。

而带有 .NET 泛型的 C# 则可以比作这个句子：

*鸭子因其扁平脚而走路方式滑稽，当它们嘎嘎叫时，声音非常响亮。*

这个句子更清晰，使用了更多的词语来描述与前一串单词相同的想法。我们使用更精细的语言进行交流，以便能够解释概念并尽可能清晰地被理解。如果你接受这个说法，那么你可能也愿意接受 .NET 泛型存在的必要性和上下文。

容器的使用提供了一个例子，说明 .NET 泛型如何使代码比不使用 .NET 泛型的代码更清晰（也更简洁）。容器是一种管理其他类型的类型；列表和集合就是容器的例子。为了简单起见，让我们看一个管理单个引用的容器。以下是使用 `object` 类型的较不简洁的版本：

```csharp
public class Container {
    object _managed;

    public Container(object toManage) {
        _managed = toManage;
    }

    public object Managed {
        get {
            return _managed;
        }
    }
}
```

在这段代码中，`Container` 类有一个带参数的构造函数和一个属性 `Managed`，该属性引用了变量 `_managed`。这个类的想法是在构造函数中分配一个对象，我们可以通过属性来引用它。`Container` 类不知道变量 `_managed` 做什么，也不知道 `_managed` 变量的能力。`Container` 并不关心这些，因为 `Container` 就像一个篮子，用来保存交给它的任何实例。

我们可以这样使用 `Container` 类：

```csharp
Container container = new Container(new MyType());
(container.Managed as MyType).Method();
```

当 `Container` 被实例化时，`_managed` 数据成员被分配了一个 `MyType` 的实例。`MyType` 用于说明目的，并且有一个方法 `Method()`。要检索并使用被管理的类型，我们引用 `Managed` 属性。然而，不能直接调用 `Method()`，因为 `Managed` 属性的类型是 `object`。因此，你需要将属性类型转换为 `MyType` 类型，以便对 `Method()` 的调用是合法的。

使用 `as` 运算符进行类型转换的结果要么是 `MyType` 的有效实例，要么是 `null` 值，从而导致空对象引用异常。以下是使用 `Managed` 属性的安全方式：

```csharp
Container container = new Container(new MyType());
if (container.Managed is MyType) {
    (container.Managed as MyType).Method();
}
```



