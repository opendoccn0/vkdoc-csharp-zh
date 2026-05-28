# 八、循环

C# 中有四种循环结构。这些用于多次执行一个代码块。就像有条件的`if`语句一样，如果代码块中只有一个语句，循环的花括号可以省去。

## 当循环

只有当条件为真时，`while`循环才会遍历代码块，并且只要条件保持为真，循环就会继续。注意，条件只在每次迭代（循环）开始时检查。

```cs
int i = 0;
while (i < 10) {
  System.Console.Write(i++); // 0-9
}
```

## Do-While 循环

`do-while`循环的工作方式与`while`循环相同，除了它在代码块之后检查条件，因此总是至少运行一次代码块。请记住，这个循环以分号结束。

```cs
int j = 0;
do {
  System.Console.Write(j++); // 0-9
} while (j < 10);
```

## For 循环

`for`循环用于遍历代码块指定的次数。它使用三个参数。第一个参数初始化一个计数器，并且总是在循环之前执行一次。第二个参数保存循环的条件，并在每次迭代之前进行检查。第三个参数包含计数器的增量，在每次迭代结束时执行。

```cs
for (int k = 0; k < 10; k++) {
  System.Console.Write(k); // 0-9
}
```

`for`回路可能有几种变化。例如，可以使用逗号运算符将第一个和第三个参数分成几个语句。

```cs
for (int k = 0, m = 5; k < 10; k++, m--) {
  System.Console.Write(k+m); // 5 (10x)
}
```

还可以选择省略一个或多个参数。例如，第三个参数可以被移动到循环体中。

```cs
for (int k = 0; k < 10;) {
  System.Console.Write(k++); // 0-9
}
```

## Foreach 循环

`foreach`循环提供了一种简单的方法来遍历数组。在每次迭代中，数组中的下一个元素被赋给指定的变量（迭代器），循环继续执行，直到遍历完整个数组。

```cs
int[] a = { 1, 2, 3 };
foreach (int m in a) {
  System.Console.Write(m); // "123"
}
```

注意迭代器变量是只读的，因此不能用来改变数组中的元素。

## 中断并继续

有两个特殊的关键字可以在循环中使用— `break`和`continue`。`break`关键字结束循环结构，而`continue`跳过当前迭代的剩余部分，并在下一次迭代的开始处继续。

```cs
for (int n = 0; n < 10; n++) {
  if (n == 5) break; // end loop
  if (n == 3) continue; // start next iteration
  System.Console.Write(n); // "0124"
}
```