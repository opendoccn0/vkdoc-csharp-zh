# 8. 循环

## 摘要

C# 中有四种循环结构。它们用于多次执行特定的代码块。就像条件 `if` 语句一样，如果代码块中只有一个语句，则可以省略循环的花括号。

## While 循环

`while` 循环仅在其条件为 true 时执行代码块，并且只要条件保持为 true，就会继续循环。请注意，条件仅在每次迭代（循环）开始时检查。

```csharp
int i = 0;
while (i < 10) { System.Console.Write(i++); } // 0-9
```

## Do-while 循环

`do-while` 循环的工作方式与 `while` 循环相同，不同之处在于它在代码块之后检查条件，因此它至少会执行一次代码块。请记住，此循环以分号结尾。

```csharp
int j = 0;
do { System.Console.Write(j++); } while (j < 10); // 0-9
```

## For 循环

`for` 循环用于按特定次数执行代码块。它使用三个参数。第一个参数初始化一个计数器，并且在循环之前始终执行一次。第二个参数保存循环的条件，并在每次迭代之前检查。第三个参数包含计数器的增量，并在每次迭代结束时执行。

```csharp
for (int k = 0; k < 10; k++) {
  System.Console.Write(k); // 0-9
}
```

`for` 循环有几种变体。例如，第一个和第三个参数可以使用逗号运算符拆分为多个语句。

```csharp
for (int k = 0, m = 5; k < 10; k++, m--) {
  System.Console.Write(k+m); // 5 (10x)
}
```

还可以选择省略一个或多个参数。例如，第三个参数可以移到循环体内部。

```csharp
for (int k = 0; k < 10;) {
  System.Console.Write(k++); // 0-9
}
```

## Foreach 循环

`foreach` 循环提供了一种遍历数组的简单方法。在每次迭代中，数组中的下一个元素被分配给指定的变量（迭代器），并且循环继续执行，直到遍历完整个数组。

```csharp
int[] a = { 1, 2, 3 };
foreach (int n in a) {
  System.Console.Write(n); // 123
}
```

请注意，迭代器变量是只读的，因此不能用于更改数组中的元素。

## Break 和 Continue

有两个特殊的关键字可以在循环内部使用——`break` 和 `continue`。`break` 关键字结束循环结构，而 `continue` 跳过当前迭代的剩余部分，并继续执行下一次迭代的开始部分。

```csharp
for (int i = 0; i < 10; i++)
{
  break;    // 结束 for 循环
  continue; // 开始下一次迭代
}
```