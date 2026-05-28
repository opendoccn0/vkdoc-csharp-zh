# 7. 条件语句

条件语句用于根据不同的条件执行不同的代码块。

## If 语句

仅当括号内的条件计算结果为 `true` 时，`if` 语句才会执行。条件可以包含任何比较和逻辑运算符。

```csharp
// 获取一个随机整数（0、1 或 2）
int x = new System.Random().Next(3);
if (x < 1) {
    System.Console.Write(x + " < 1");
}
```

要测试其他条件，可以通过任意数量的 `else if` 子句扩展 `if` 语句。仅当所有先前条件都为 false 时，才会测试每个附加条件。

```csharp
else if (x > 1) {
    System.Console.Write(x + " > 1");
}
```

`if` 语句末尾可以有一个 `else` 子句，如果所有先前条件都为 false，则将执行该子句。

```csharp
else {
    System.Console.Write(x + " == 1");
}
```

至于花括号，如果只需要有条件地执行单个语句，则可以省略它们。但是，通常认为包含它们是良好的实践，因为它们可以提高可读性。

```csharp
if (x < 1)
    System.Console.Write(x + " < 1");
else if (x > 1)
    System.Console.Write(x + " > 1");
else
    System.Console.Write(x + " == 1");
```

## Switch 语句

`switch` 语句检查一个值与一系列 `case` 标签之间的相等性，然后将执行权传递给匹配的 `case`。该语句可以包含任意数量的 `case` 子句，并且可以以一个 `default` 标签结尾，用于处理所有其他情况。

```csharp
int x = new System.Random().Next(4);
switch (x)
{
    case 0: System.Console.Write(x + " is 0"); break;
    case 1: System.Console.Write(x + " is 1"); break;
    default: System.Console.Write(x + " is >1"); break;
}
```

请注意，每个 `case` 标签后的语句没有用花括号括起来。相反，语句以 `break` 关键字结束，以跳出 switch。在 C# 中，`case` 子句必须以跳转语句（如 `break`）结束，因为无意的贯穿（fall-through）是一种常见的编程错误。一个例外情况是 `case` 子句完全为空，在这种情况下，允许执行贯穿到下一个标签。

```csharp
switch (x)
{
    case 0:
    case 1: System.Console.Write("x is 0 or 1"); break;
}
```

## Goto 语句

要使非空的 `case` 子句发生贯穿（fall-through）行为，必须使用 `goto` 跳转语句后跟一个 `case` 标签来显式指定。这将导致执行跳转到该标签。

```csharp
case 0: goto case 1;
```

`goto` 也可以在 switch 语句之外使用，以跳转到同一方法作用域内的某个标签。控制权可以从嵌套作用域中转出，但不能转入嵌套作用域。然而，不鼓励以这种方式使用 `goto`，因为它会使执行流程更难以追踪。

```csharp
myLabel:
// ...
goto myLabel; // 跳转到标签
```

## Switch 表达式

C# 8.0 引入了 switch 表达式，它比常规的 `switch` 语句更简洁。当每个 `case` 是赋值表达式而不是语句时，可以使用它，如下例所示。

```csharp
int x = new System.Random().Next(4);
string result = x switch {
    0 => "zero",
    1 => "one",
    _ => "more than one"
};
System.Console.WriteLine("x is " + result);
```

如果被测试的表达式与箭头左侧的模式匹配，switch 表达式将返回箭头（`=>`）右侧的表达式。请注意，switch 表达式中没有 `case` 或 `break` 关键字，并且默认情况用下划线（`_`）表示。

## 三元运算符

除了 `if` 和 `switch` 语句之外，还有三元运算符（`?:`）。该运算符接受三个表达式。如果第一个表达式求值为 `true`，则返回第二个表达式；如果为 `false`，则返回第三个表达式。

```csharp
// 获取一个介于 0.0 和 1.0 之间的数字
double x = new System.Random().NextDouble();
x = (x < 0.5) ? 0 : 1; // 三元运算符 (?:)
```