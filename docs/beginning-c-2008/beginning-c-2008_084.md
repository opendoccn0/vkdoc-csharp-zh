# 要按照顺序向列表中添加元素，我们使用以下格式：`list.Insert(0, new MyType());`

这会将元素添加到列表的前端。如果我们要在列表的开头或中间某处添加元素，使用 `LinkedList` 类型效率更高。使用 `List` 类会产生数组复制的资源开销。

我们也可以将一个列表添加到另一个列表中。

```
IList<MyType> lstToBeAdded;
lst.AddRange(lstToBeAdded);
list.InsertRange(0, lstToBeAdded);
```

`AddRange()` 方法用于将列表 `lstToBeAdded` 追加到 `lst` 的末尾。`InsertRange()` 方法则将 `lstToBeAdded` 中的所有元素插入到 `lst` 列表的前端。

我们可以像这样从列表中删除一个元素：

```
lst.Remove(existingMyType);
```

`Remove()` 方法需要一个要从列表中移除的类型实例。

要删除特定索引处的特定元素，请使用以下形式：`lst.RemoveAt(0);`

这段代码会移除列表前端的元素。

## 使用键/值对列表

键/值对列表具有交叉引用功能，其工作方式很像字典，即你有一个单词及其关联的定义。在计算术语中，单词是一种类型，其定义是另一种类型。单词是键，定义是值。以之前描述的电子表格为例，我们可以使用像 `A1` 或 `B1` 这样的文本单元格定义，键/值对定义看起来像这样（使用 `IDictionary` 接口和 `Dictionary` 类）：`IDictionary<string, object> worksheet = new Dictionary<string, object>();`

我们也可以使用 `SortedDictionary`，但这意味着列表中的元素是已排序的。

要向字典中添加静态值，请使用以下格式：`worksheet.Add("A2", CellFactories.Static(10.0)); worksheet.Add("B1", CellFactories.Static(10.0));` 以下代码展示了如何引用这些单元格，并包含另一个将对这些单元格值进行相加的单元格：

```
worksheet.Add("C3", CellFactories.DoAdd(
    worksheet["A2"], worksheet["B1"]));
```

使用 `IDictionary` 时，索引器被定义为检索列表的键。

在处理 `IDictionary` 对象时，你可能想知道某个键是否可用。以下代码用于验证键是否存在：

```
if(worksheet.ContainsKey("A2")) {
    ...
}
```

如果你想遍历键，请使用以下格式：

```
foreach(string keys in worksheet.Keys) {
}
```

按以下方式遍历值：

```
foreach(object values in worksheet.Values) {
}
```

## 使用栈

`Stack` 是一种特殊的列表，其行为类似于桌子上的一摞盘子。当你向 `Stack` 中添加三个项目时，最后添加到 `Stack` 中的项目会最先从 `Stack` 中取出。以下是使用 `Stack` 的示例：

```
Stack<string> stack = new Stack<string>();
stack.Push("first");
stack.Push("second");
stack.Push("third");
if(stack.Pop().CompareTo("third") == 0) {
    // 这是我们期望的结果
}
```

这段代码演示了使用 `Push()` 方法将项目压入栈，以及使用 `Pop()` 方法从栈中移除项目。请记住，`Push()` 是显式添加，而 `Pop()` 是显式移除（不过，调用 `Pop()` 会返回从栈中移除的对象，因此你可以对其进行操作，如前面的代码所示）。

如果你想知道栈顶是什么，请使用 `Peek()`，它的作用类似于 `Push()`，但不会从列表中移除该项目。

## 使用队列

`Queue` 是另一种特殊类型的列表，其行为类似于售票处前的排队队伍。当人们从队尾进入队伍时，第一个被服务的人是队伍最前面的人。以下是 `Queue` 的示例：

```
Queue<string> queue = new Queue<string>();
queue.Enqueue("first");
queue.Enqueue("second");
queue.Enqueue("third");
if(queue.Dequeue().CompareTo("first") == 0) {
    // 这是我们期望的结果
}
```

## 需要记住的重点

在本章中，你学习了如何使用委托、匿名方法、Lambda 表达式、扩展方法和列表。需要记住的主要内容如下：

- 你正在使用 C# 3.0，因此应使用基于 .NET 泛型的集合类。
- 列表有许多不同类型。主要类型包括简单对象集合、键/值集合、栈和队列。
- 基于 .NET 泛型的类是类型安全的，并且比旧式集合具有更好的性能。
- 委托就像没有花哨附加功能的接口。
- 委托可以定义并用于多播调用，而无需调用者管理多播基础设施。
- 委托可以实现为静态方法、实例方法或匿名方法。对方法而言，唯一重要的方面是确保方法签名与委托声明匹配。
- Lambda 表达式是匿名方法的一种特殊形式，它使你能够编写延迟执行的代码。延迟执行的优势在于，代码在执行时可以包含状态。
- Lambda 表达式是简化复杂程序的下一步，类似于事件驱动编程。

## 供你练习的内容

如果你想练习本章学到的概念，可以尝试以下一个或多个练习。

**1.** C# 2.0 之前的集合类允许混合类型。从 C# 2.0 及更高版本开始，.NET 泛型类不允许混合类型。请提供一个解决方案，使你能够在 C# 2.0 及更高版本的集合中混合类型。

**2.** 创建一个包含数字 1 到 20 的列表。移除数字 15 和 10，以及范围 3 到 7。

**3.** 创建一个列表，其中包含一个定义如下的对象：
```
class MyType {
    public string Value;
}
```
向列表中添加十个元素，然后按字母顺序从 *A* 到 *Z* 对列表进行排序。提示：查看 `Sort()` 方法并实现自定义的 `IComparer<>`。作为此练习的一部分，你需要研究并弄清楚如何使用 `IComparer<>`。建议：搜索 MSDN 和 Code Project 网站。

**4.** 委托能够进行多播。就电子表格而言，这意味着什么？提示：查看 `Calculate()` 方法并思考其影响。

