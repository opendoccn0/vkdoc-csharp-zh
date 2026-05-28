# 综合运用

现在你已经了解了 XPath 术语的含义，让我们看看位置路径是什么样的。位置路径的一般语法如下：

```
Axis::node-test[predicate]
```

轴通过 `::` 运算符与路径的其余部分分隔开。节点测试通常包含一系列节点，即一个路径。最后，谓词在一对方括号中指定。以下是一个位置路径的示例：

```
following::employee[@employeeid='2']
```

上述位置路径指向当前节点之后的 `employee` 节点，该节点的 `employeeid` 属性为 `2`。

以下是我们在`第 2 章`中使用的 XPath 表达式：

```
//employee[./firstname/text()='some_text']
//employee[@employeeid='1']
```

在这两种情况下，轴都是由 `//` 表示的根节点。节点测试由一个单一节点（`employee`）组成。第一个表达式的谓词测试当前 `employee` 节点的 `firstname` 节点的文本值是否与某个特定文本匹配。第二个表达式的谓词检查当前 `employee` 节点的 `employeeid` 属性（属性轴可缩写为 `@`）是否为 `1`。