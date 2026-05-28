# 7. 条件语句

## 摘要

条件语句用于根据不同的条件执行不同的代码块。

## If 语句

只有当括号内的条件计算结果为 `true` 时，`if` 语句才会执行。该条件可以包含任何比较运算符和逻辑运算符。

```csharp
int x = new System.Random().Next(3); // 生成 0, 1 或 2
if (x < 1) {
  System.Console.Write(x + " < 1");
}
```

为了测试其他条件，`if` 语句可以通过任意数量的 `else if` 子句进行扩展。每个附加条件仅在所有先前条件均为 `false` 时才会被测试。

```csharp
else if (x > 1) {
  System.Console.Write(x + " > 1");
}
```

`if` 语句可以在末尾包含一个 `else` 子句，当所有先前条件均为 `false` 时，该子句将会执行。

```csharp
else {
  System.Console.Write(x + " == 1");
}
```

关于花括号，如果只需要有条件地执行单个语句，则可以省略它们。

```csharp
if (x < 1)
  System.Console.Write(x + " < 1");
else if (x > 1)
  System.Console.Write(x + " > 1");
else
  System.Console.Write(x + " == 1");
```

## Switch 语句

`switch` 语句检查整数或字符串与一系列 `case` 标签之间的相等性，然后将执行权传递给匹配的 `case`。该语句可以包含任意数量的 `case` 子句，并且可以以 `default` 标签结尾，用于处理所有其他情况。

```csharp
int x = new System.Random().Next(3); // 生成 0, 1 或 2
switch (x)
{
  case 0: System.Console.Write(x + " is 0"); break;
  case 1: System.Console.Write(x + " is 1"); break;
  default:System.Console.Write(x + " is 2"); break;
}
```

请注意，每个 `case` 标签后的语句没有被花括号包围。相反，语句以 `break` 关键字结束，以跳出 `switch` 结构。与许多其他语言不同，C# 中的 `case` 子句必须以跳转语句（如 `break`）结束。这意味着不能省略 `break` 关键字来允许执行“穿透”到下一个标签。这样做的原因是，无意的穿透是一种常见的编程错误。

## Goto 语句

为了实现穿透，必须使用 `goto` 跳转语句后跟一个 `case` 标签来显式指定此行为。这将导致执行跳转到该标签。

```csharp
case 0: goto case 1;
```

`goto` 可以在 `switch` 之外使用，以跳转到同一方法作用域内的某个标签。控制权可以从嵌套作用域中转出，但不能转入嵌套作用域。然而，不鼓励以这种方式使用 `goto`，因为它可能使执行流程难以跟踪。

```csharp
goto myLabel;
// ...
myLabel:
```

## 三元运算符

除了 `if` 和 `switch` 语句之外，还有三元运算符（`?:`）。此运算符可以替换为特定变量赋值的单个 `if`/`else` 子句。该运算符接受三个表达式。如果第一个表达式计算结果为 `true`，则返回第二个表达式；如果为 `false`，则返回第三个表达式。

```csharp
// 值在 0.0 和 1.0 之间
double x = new System.Random().NextDouble();
x = (x < 0.5) ? 0 : 1; // 三元运算符 (?:)
```