# 创建链表

双向链表的`Next`和`Prev`数据成员可以单独编码，但定义一个基类更高效。`BaseLinkedList`类的初始结构如下（定义在`LibLightingSystem`中）：

```
public abstract class BaseLinkedList {
    private BaseLinkedList _next;
    private BaseLinkedList _prev;

    public BaseLinkedList Next {
        get {
            return _next;
        }
    }

    public BaseLinkedList Prev {
        get {
            return _prev;
        }
    }
}
```

`BaseLinkedList`被声明为`abstract`，以表明使用此类意味着你需要派生一个类。`Prev`和`Next`是 C#属性，只能读取私有数据成员`_prev`和`_next`的值。

