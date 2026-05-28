# 第 4 章：数据结构、决策与循环

**图 4-16.** `FindNextLeg()` 查找旅程中的下一段行程。

`if` 语句具有以下形式：

```
if( [条件] ) {
    [执行动作]
}
else if( [条件]) {
    [执行动作]
}
else {
    [执行动作]
}
```

`if`、`else if` 和 `else` 语句共同代表一段逻辑（例如，如果这种情况不可能发生，则测试 `else if`；如果那种情况也不可能发生，则执行 `else` 中的默认操作）。

第一个 `if` 之后的语句是可选的。

`[条件]` 必须返回一个 `true` 或 `false` 值。`true` 值意味着执行该代码块内的动作，`false` 值意味着尝试执行下一条代码语句。

`else` 语句是一种默认的兜底机制——如果其他 `if` 语句均不为 `true`，则执行它。

以下是在 `if` 语句中执行的逻辑示例：

```
if(test1) {
    // 代码 1
}
else if(test2) {
    // 代码 2
}
else {
    // 代码 3
}
// 代码 4
```

执行以下代码步骤：

- 如果 `test1` 为 `true`，则执行 `代码 1`。执行完 `代码 1` 后，执行 `代码 4`。
- 如果 `test1` 为 `false`，则跳转到带有 `test2` 的 `else if`。
- 如果 `test2` 为 `true`，则执行 `代码 2`。执行完 `代码 2` 后，执行 `代码 4`。
- 如果 `test2` 为 `false`，则跳转到 `else`。
- 执行 `代码 3`。执行完 `代码 3` 后，执行 `代码 4`。

以下是另一个示例：

```
if(test1) {
    // 代码 1
}
else {
    // 代码 2
}
// 代码 3
```

执行的代码步骤如下：

- 如果 `test1` 为 `true`，则执行 `代码 1`。执行完 `代码 1` 后，执行 `代码 3`。
- 如果 `test1` 为 `false`，则跳转到 `else`。
- 执行 `代码 2`。执行完 `代码 2` 后，执行 `代码 3`。

再来看一个示例：

```
if(test1) {
    // 代码 1
}
if(test2) {
    // 代码 2
}
else {
    // 代码 3
}
// 代码 4
```

执行的代码步骤如下：

- 如果 `test1` 为 `true`，则执行 `代码 1`。执行完 `代码 1` 后，跳转到带有 `test2` 的 `if`。
- 如果 `test1` 为 `false`，则跳转到带有 `test2` 的 `if`。
- 如果 `test2` 为 `true`，则执行 `代码 2`。执行完 `代码 2` 后，执行 `代码 4`。
- 如果 `test2` 为 `false`，则跳转到 `else`。
- 执行 `代码 3`。执行完 `代码 3` 后，执行 `代码 4`。

以下代码是非法的：

```
else {
    // 代码 2
}
// 代码 3
```

以下代码也是非法的：

```
else if(test2) {
    // 代码 2
}
else {
    // 代码 3
}
```

可以在 `else`、`if` 或 `else if` 中嵌入一个 `if` 语句，以创建更复杂的多级决策树。

条件或 `test[N]` 变量是布尔值，可以包含 `true` 或 `false`。你已经见过这样的例子，例如：

```
if (CanContinueSearch(returnArray, currNode.Connections[c1]))
```

这个 `if` 语句的意思是：如果方法 `CanContinueSearch()` 返回 `true`，则执行花括号内的代码。

以下是条件的另一个示例：

```
if (returnArray[c1] != null)
```

这个 `if` 语句的意思是：如果数组元素 `returnArray[c1]` 的值不为 `null`，则执行花括号内的代码。

在这两个示例中，方法或比较都必须返回一个布尔值（`true`/`false`）。如果未返回布尔值，C# 编译器将生成一个错误，指示该代码未生成 `true` 或 `false` 值。

很容易理解方法如何生成 `true` 或 `false` 值。但数组元素不等于 `null` 的语句稍微复杂一些。该语句是使用运算符进行比较的示例。比较用于测试事物是否相等或不相等。有时这些测试很简单，但有时比较测试可能看起来很复杂。表 4-2 显示了比较运算符及其含义。

**表 4-2.** *比较运算符*

| 表达式 | 描述 |
|------------|-------------|
| `a == b`   | `a` 等于 `b` 吗？ |
| `a != b`   | `a` 不等于 `b` 吗？ |
| `a > b`    | `a` 大于 `b` 吗？ |
| `a < b`    | `a` 小于 `b` 吗？ |
| `a >= b`   | `a` 大于或等于 `b` 吗？ |
| `a <= b`   | `a` 小于或等于 `b` 吗？ |
| `!a`       | （逻辑非）一个变更运算符，其逻辑是：如果 `a` 为真，则结果为假；如果 `a` 为假，则结果为真。 |

此外，你可以在决策上下文中使用以下运算符：

- **AND（`&&`）**：如果比较的两边都为真，则返回真；否则返回假。
- **OR（`||`）**：如果比较的两边都为假，则返回假；否则返回真。

表达式不必保持简单，它们可以组合使用，例如：`if((a == b) && (b == c))`

这个示例包含两个测试相等性的表达式。这些测试被括在圆括号中，因此先测试相等性并临时存储结果。然后，使用 AND（`&&`）运算符比较这些结果。如果两个结果都为真，则 AND 运算符返回真。简而言之，该决策测试 `a` 是否等于 `b` 且 `b` 是否等于 `c`。

**防止路径中的重复**

`FindNextLeg()` 方法包含对 `CanContinue()` 方法的引用，该方法旨在停止搜索。在我们的深度优先搜索算法中，其目的是避免两次飞入同一个城市。该函数内部包含与 `FindNextLeg()` 类似的代码：

```csharp
private bool CanContinueSearch(Node[] returnArray, Node city) {
    for (int c1 = 0; c1 < returnArray.Length; c1++) {
        if (returnArray[c1] != null) {
            if (returnArray[c1].CityName.CompareTo(city.CityName) == 0) {
                return false;
            }
        }
    }
    return true;
}
```

其逻辑是：`CanContinueSearch()` 会遍历 `returnArray`，检查正在考虑的城市（变量 `city`）是否已在已找到的路径中。如果该城市已在路径中，则停止搜索树的该部分；否则继续搜索。

**运行深度优先搜索算法**

所有内容都已实现，包括所有测试，因此我们准备运行测试，查找蒙特利尔和西雅图之间的航班。回顾图 4-2，你会记得有两条路径：蒙特利尔→洛杉矶→西雅图，以及蒙特利尔→多伦多→西雅图。然而，运行算法会产生以下奇特的结果（你尚未看到如何显示结果，但通过一个遍历 `foundRoute` 的 `for` 循环即可轻松实现）：

- 蒙特利尔
- 纽约
- 休斯顿
- 迈阿密
- 多伦多
- 西雅图

查看结果，你可能会怀疑算法无法正常工作，因为提议的航线包含了除洛杉矶之外的所有城市。如果旅行社向你推荐这样的航线，你可能会感到恐慌。

算法并没有失败；而是 `CanContinueSearch()` 函数没有包含优化航线的功能。目前，算法执行的是深度优先搜索，即在回溯之前先深入树结构。因此，让我们再次回顾 `Node` 静态构造函数中的结构。

我们从蒙特利尔开始航线，其 `Connections` 定义如下：

```csharp
montreal.Connections = new Node[3];
montreal.Connections[0] = newyork;
montreal.Connections[1] = toronto;
montreal.Connections[2] = losangeles;
```

应用我们的深度优先算法，意味着树的第一个数组元素被视为一个连接，因此我们的航线将我们带到纽约。纽约有以下航班连接：

从`newyork`节点出发的第一个连接是`montreal`，而`montreal`已在航线中。因此，搜索第二个数组元素，即`houston`。`houston`有以下航班连接：

```csharp
newyork.Connections = new Node[3];
newyork.Connections[0] = montreal;
newyork.Connections[1] = houston;
newyork.Connections[2] = miami;
```

沿着从`houston`出发的航线，我们前往`miami`，`miami`有以下连接：

```csharp
houston.Connections = new Node[3];
houston.Connections[0] = miami;
houston.Connections[1] = seattle;
houston.Connections[2] = newyork;
```

`miami`的连接如下：

```csharp
miami.Connections = new Node[3];
miami.Connections[0] = toronto;
```