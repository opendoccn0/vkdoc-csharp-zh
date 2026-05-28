# 插入和移除链表项

将对象插入链表或从链表中移除对象需要仔细编码，以避免损坏链表。你不希望将此任务委托给链表的用户，因为他们可能会无意中损坏链表。以下是将对象插入链表和从链表中移除对象的代码，这些代码是`BaseLinkedList`类的一部分：

```csharp
public void Insert(BaseLinkedList item) {
    item._next = _next;
    item._prev = this;
    if (_next != null) {
        _next._prev = item;
    }
    _next = item;
}

public void Remove() {
    if (_next != null) {
        _next._prev = _prev;
    }
    if (_prev != null) {
        _prev._next = _next;
    }
    _next = null;
    _prev = null;
}
```

## `Insert()` 方法

`Insert()`方法假设你要将对象插入到至少有一个元素的列表中。`Insert()`方法至少假设以下代码：

```csharp
BaseLinkedList singleElement = GetHeadOfList();
BaseLinkedList anotherElement = CreateListElement();
singleElement.Insert(anotherElement);
```

第一步是分配将要添加到列表中的对象（`item`）的数据成员（`_next`、`_prev`）。

> **注意** 请注意，在`Insert()`方法中，可以分配另一个对象实例的私有数据成员。你了解到私有作用域意味着只有声明的类型才能读取私有属性和方法。此规则并未违反，因为该规则意味着类型可以读取该类型其他实例的私有数据成员和私有方法。

分配完`item`的数据成员后，通过重定向下一个对象（如果非`null`）的`_prev`属性，然后将本地的`_next`属性分配给要插入的对象，从而将`item`集成到列表中。

## `Remove()` 方法

`Remove()`方法执行与`Insert()`相同的操作，但顺序相反。第一步是重定向下一个和上一个对象的`_next`和`_prev`属性（假设它们非`null`）。然后，将要移除的对象的`_next`和`_prev`属性赋值为`null`。

> **注意** `Next`和`Prev`的声明是一种常见架构，其中数据成员可以被读取。但要分配这些数据成员，你需要使用方法。使用只读属性是确保在必须暴露内部状态时内部状态不会被破坏的一种方法。