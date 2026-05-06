# try-catch-finally

`try-catch-finally` 是一种更完善的异常处理方式。它包含三个块：

- `try{}`，用于编写可能引发异常的代码块。
- `catch{}`，用于处理特定类型的异常。
- `finally{}`，用于执行在 `try` 块中进行的清理操作。

无论是否抛出异常，或是否找到匹配异常类型的 `catch` 块，`finally` 块始终会在最后执行。

#### 语法

```
try
{
// 要尝试的代码写在这里。
}
catch (ExceptionType ex)
{
// 处理异常的代码写在这里。
}
finally
{
// try-catch 块之后要执行的代码
// 写在这里。
}
```

##### 代码片段

```
using System;
namespace DemoProject
{
class Program
{
static void Main(string[] args)
{
int[] numbers = new int[2];
try
{
numbers[0] = 0;
numbers[1] = 1;
numbers[2] = 2;
foreach (int i in numbers)
{
Console.WriteLine(i);
}
}
catch (IndexOutOfRangeException)
{
Console.WriteLine("引发了索引超出范围的异常");
}
finally
{
numbers = null;
Console.WriteLine("程序结束");
}
}
}
}
//输出
索引超出范围的异常
程序结束
清单 9-5.
使用 try-catch-finally 优雅地处理异常
```

#### 说明

（在清单 9-5 中）`finally` 块在 `catch` 块执行完毕后立即执行。通常 `finally` 块用于释放资源。

