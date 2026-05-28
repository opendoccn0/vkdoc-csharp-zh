# 条件语句

条件语句用于根据不同的条件执行不同的代码块。

## If 语句

只有当括号内的条件被评估为 `true` 时，`if` 语句才会执行。该条件可以包含任何比较和逻辑运算符。

```
int x = new System.Random().Next(3); // 生成 0, 1 或 2
if (x < 1) {
    System.Console.Write(x + " < 1");
}
```

要测试其他条件，`if` 语句可以通过任意数量的 `else if` 子句进行扩展。只有当所有先前的条件都为 `false` 时，才会测试每个附加条件。

```
else if (x > 1) {
    System.Console.Write(x + " > 1");
}
```

`if` 语句可以在末尾有一个 `else` 子句，如果所有先前的条件都为 `false`，则会执行该子句。

```
else {
    System.Console.Write(x + " == 1");
}
```

至于花括号，如果只需要有条件地执行单个语句，则可以省略它们。然而，通常认为包含它们是良好的实践，因为它们可以提高可读性。

```
if (x < 1)
    System.Console.Write(x + " < 1");
else if (x > 1)
    System.Console.Write(x + " > 1");
else
    System.Console.Write(x + " == 1");
```

## Switch 语句

`switch` 语句检查整数或字符串与一系列 `case` 标签之间的相等性，然后将执行权传递给匹配的 `case`。该语句可以包含任意数量的 `case` 子句，并且可以以 `default` 标签结尾，用于处理所有其他情况。

```
int x = new System.Random().Next(3); // 生成 0, 1 或 2
switch (x)
{
    case 0: System.Console.Write(x + " is 0"); break;
    case 1: System.Console.Write(x + " is 1"); break;
    default: System.Console.Write(x + " is 2"); break;
}
```

请注意，每个 `case` 标签后面的语句没有用花括号括起来。相反，语句以 `break` 关键字结束，以跳出 `switch`。与许多其他语言不同，C# 中的 `case` 子句必须以跳转语句（如 `break`）结束。这意味着不能省略 `break` 关键字来允许执行贯穿到下一个标签。这样做的原因是，无意的贯穿是一种常见的编程错误。

## Goto 语句

要发生贯穿，必须使用 `goto` 跳转语句后跟一个 `case` 标签来显式指定此行为。这将导致执行跳转到该标签。

```
case 0: goto case 1;
```

`goto` 可以在 `switch` 之外使用，以跳转到同一方法作用域内的标签。然后可以将控制权从嵌套作用域中转移出来，但不能转移到嵌套作用域中。然而，不鼓励以这种方式使用 `goto`，因为它会使执行流程难以跟踪。

```
goto myLabel;
// ...
myLabel:
```

## 三元运算符

除了 `if` 和 `switch` 语句之外，还有三元运算符（`?:`）。此运算符可以替换为特定变量赋值的单个 `if-else` 子句。该运算符接受三个表达式。如果第一个表达式被评估为 `true`，则返回第二个表达式；如果为 `false`，则返回第三个表达式。

```
// 获取一个介于 0.0 和 1.0 之间的数字
double x = new System.Random().NextDouble();
x = (x < 0.5) ? 0 : 1; // 三元运算符 (?:)
```