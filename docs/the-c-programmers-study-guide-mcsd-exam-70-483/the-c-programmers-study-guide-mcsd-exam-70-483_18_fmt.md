# try-finally

`finally` 块可以跟在 `try` 块之后，用于释放在 `try` 块中编写的代码所使用的资源。

#### 语法

```
try
{
// 要尝试的代码写在这里。
}
finally
{
// try 块之后要执行的代码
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
foreach (int i in numbers)
{
Console.WriteLine(i);
}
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

程序结束
清单 9-6.
使用 try-finally
```

### 使用多个 Catch 块处理多个异常

在第一个 `try{}` 块之后，可以使用多个 `catch` 块来处理 `try` 块可能抛出的多种类型的异常。

当堆叠多个 `catch` 块时，我们应在第一个 `catch` 块中使用最具体的异常类型，并在最后一个 `catch` 块中使用最不具体的异常类型。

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
try
{
Divide(1, 0, "结果 = ");
}
catch (DivideByZeroException)
{
Console.WriteLine("除以零异常");
}
catch (NullReferenceException)
{
Console.WriteLine("空引用异常");
}
catch (Exception ex)
{
Console.WriteLine(ex.Message);
}
finally
{
Console.WriteLine("程序结束");
}
}
private static void Divide(int a, int b, string s)
{
int result = a / b;
Console.WriteLine(s.ToUpper() + result);
}
}
}
//输出
除以零异常
程序结束
清单 9-7.
使用多个 catch 块处理多种异常类型
```

#### 说明

多个 `catch` 块用于捕获多种异常类型。当指定的异常类型与 `catch (exceptiontype)` 匹配时，将执行该块，然后跳转到 `finally` 块（如果存在）。

## 抛出异常

在 C# 中，可以使用 `throw` 关键字从代码中显式抛出异常对象。如果满足以下一个或多个条件，程序员应从代码中抛出异常：

1. 当方法未完成其定义的功能时，例如，参数具有 null 值等。

2. 当正在运行无效操作时，例如，尝试写入只读文件等。

#### 语法

```
throw exception;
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
try
{
Show(null, 10);
}
catch (ArgumentException ex)
{
Console.WriteLine(ex.Message);
}
}
private static void Show(string fname, int age)
{
if (fname == null)
{
throw new ArgumentException("参数不能为 null", "fname");
}
Console.WriteLine(fname + " " + age);
}
}
}
//输出
参数不能为 null
参数名: fname
清单 9-8.
抛出一个新的异常实例
```

#### 说明

`Show` 方法包含一个检查语句；如果参数 `fname` 为 null，则它会抛出一个新的 `ArgumentException` 实例，并向其构造函数传递一条自定义消息。`ArgumentException` 的第二个参数显示了导致错误的参数名称，即 `fname`。

当异常被 `catch` 块捕获时，它会显示消息以及导致异常的参数的名称，即 `fname`。

### 重新抛出异常

如果捕获了一个异常，但仍希望将其抛出以便由调用方法再次捕获，则使用简单的 `throw`；例如，您可以捕获并记录异常，然后重新抛出它，以便由调用方法处理。

通过重新抛出异常，您可以保留堆栈跟踪，该跟踪会指出异常最初发生的位置以及重新抛出的位置。

#### 语法

```
throw;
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
try
{
Show(null, 10);
}
catch (NullReferenceException ex)
{
Console.WriteLine(ex.StackTrace);
}
}
private static void Show(string fname, int age)
{
try
{
Console.WriteLine(fname.ToUpper() + " " + age);
}
catch (NullReferenceException)
{
//在此处记录异常消息！
throw;
}
}
}
}
//输出
在 DemoProject.Program.Show(String fname, Int32 age) 位置 C:\Users\aliso\Source\Repos\demo\DemoProject\DemoProject\Program.cs:行号 29
在 DemoProject.Program.Main(String[] args) 位置 C:\Users\aliso\Source\Repos\demo\DemoProject\DemoProject\Program.cs:行号 12\调用堆栈
清单 9-9.
重新抛出异常并保留堆栈跟踪
```

#### 说明

`ex.StackTrace` 显示异常最初出现在第 29 行的 `Show` 方法中，然后被传递到 `Main` 方法，并在第 12 行再次被处理。因此，通过使用 `throw` 关键字，我们可以将异常传递给调用方法以处理该异常。

### 抛出带有内部异常的异常

可以通过在新引发的异常的第二个参数中传递内部异常，来抛出一个带有内部异常的异常。此外，如果您使用初始异常抛出一个新异常，您也将保留初始的堆栈跟踪。

##### 代码片段

# 异常处理与输入验证

## 抛出带有内部异常的新异常

```csharp
using System;
namespace DemoProject
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                Show(null, 10);
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
                Console.WriteLine(ex.StackTrace);
                Console.WriteLine(ex.InnerException.Message);
            }
        }

        private static void Show(string fname, int age)
        {
            try
            {
                Console.WriteLine(fname.ToUpper() + " " + age);
            }
            catch (NullReferenceException ex)
            {
                //在新异常的第二参数中传递空引用
                //因此，空引用成为内部异常。
                throw new Exception("出现了一个新异常", ex);
            }
        }
    }
}
//输出
出现了一个新异常
在 DemoProject.Program.Show(String fname, Int32 age) 位置 C:\Users\aliso\Source\Repos\demo\DemoProject\DemoProject\Program.cs:行号 34
在 DemoProject.Program.Main(String[] args) 位置 C:\Users\aliso\Source\Repos\demo\DemoProject\DemoProject\Program.cs:行号 12
未将对象引用设置到对象的实例。
```

清单 9-10. 抛出一个带有内部异常的新异常并保留堆栈跟踪

## 创建自定义异常

在 C# 中，可以通过继承 `System.Exception` 类来创建自定义异常。通常，在多个模块相互通信的大型项目中，自定义异常非常有用。

### 语法

```csharp
class  : System.Exception
{
    ...
}
```

### 代码片段

```csharp
using System;
namespace DemoProject
{
    class MyCustomException : System.Exception
    {
        //如果需要，可以重载构造函数
        public MyCustomException(string message) : base(message)
        {
            //TODO: 如果需要，请提供定义
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                Show();
            }
            catch (MyCustomException ex)
            {
                Console.WriteLine(ex.Message);
            }
        }

        private static void Show()
        {
            throw new MyCustomException("这是一个自定义异常！");
        }
    }
}
//输出
这是一个自定义异常！
```

清单 9-11. 创建自定义异常

`Show` 方法抛出一个带有自定义消息的自定义异常。`Main` 方法处理了该自定义异常并显示了自定义消息。

## 验证应用程序输入

应用程序或操作的输出和结果取决于其输入。必须验证输入数据，以便应用程序能够产生正确的结果。大多数情况下，可以通过简单的 `if-else` 语句来验证数据，但在每个数据上都使用 `if-else` 将难以管理。例如，如果需要验证大量的电子邮件 ID 列表怎么办？在这种情况下，.NET 提供了正则表达式来快速验证字符串值。

### 正则表达式

.NET Framework 提供了一个正则表达式引擎，通过快速解析文本以查找特定字符模式来验证大量文本。例如，可以使用正则表达式来验证电子邮件 ID 等的模式。

#### 字符模式速查表

字符模式定义了字符串必须如何表示；模式有助于验证字符串。以下是正则表达式中用于文本模式匹配的一些常用字符。

*   `*`，匹配前一个字符零次或多次。例如，`"bo*"` 匹配 `"b"` 或 `"boo"`。
*   `+`，匹配前一个字符一次或多次。例如，`"bo+"` 匹配 `"bo"` 或 `"boo"`。
*   `?`，匹配前一个元素零次或一次。例如，`"Al?i"` 匹配 `"Ai"` 或 `"Ali"`。
*   `^`，匹配字符串开头的字符。例如，`"^\d{3}"` 匹配 `"123-ali"`。
*   `$`，匹配字符串结尾的字符。例如，`"\d{3}$"` 匹配 `"ali-123"`。
*   `{n}`，匹配前一个元素 `"n"` 次。例如，`"\d{3}"` 匹配 `"125"`。
*   `x|y`，匹配 `x` 或 `y`。例如，`"a|bc"` 匹配 `"a"` 或 `"bc"`。
*   `[xyz]`，匹配方括号内的任意一个字符。例如，`"[ali]"` 匹配 `"Fart"` 中的 `"a"`。
*   `[^xyz]`，是方括号内所有字符的否定。匹配的字符串不能包含这些字符集。例如，`"[^ab]"` 匹配 `"film"`。
*   `\d`，匹配一个数字。等价于 `[0-9]`。
*   `\D`，匹配一个非数字。等价于 `[⁰-9]`。
*   `\s`，匹配空白、制表符、换页符等。等价于 `[\f\n\r\t\v]`。
*   `\S`，匹配非空白字符。等价于 `[^\f\n\r\t\v]`。
*   `\w`，匹配一个单词字符，包括下划线。等价于 `[A-Za-z0-9]`。
*   `\W`，匹配一个非单词字符。等价于 `[^A-Za-z0-9]`。

#### Regex

在 C# 中，我们使用 `System.Text.RegularExpressions` 命名空间中的 `Regex` 类；它代表了 .NET Framework 的正则表达式引擎。`Regex` 类包含用于使用特定字符模式验证文本的方法和属性；下面列出其中一些。

*   `IsMatch(string input)`，如果在 `Regex` 构造函数中指定的正则表达式与指定的输入字符串匹配，则返回 `true`。
*   `IsMatch(string input, int startat)`，如果在 `Regex` 构造函数中指定的正则表达式与指定的输入字符串匹配，并且从字符串的指定起始位置开始，则返回 `true`。
*   `IsMatch(string input, string pattern)`，如果指定的正则表达式与指定的输入字符串匹配，则返回 `true`。
*   `Matches(string input)`，在指定的输入字符串中搜索正则表达式的所有匹配项。
*   `Match(string InputStr, string Pattern)`，将输入字符串与字符串模式进行匹配。
*   `Replace(string input, string replacement)`，在指定的输入字符串中，将所有匹配正则表达式模式的字符串替换为指定的替换字符串。

### 代码片段

```csharp
using System;
using System.Text.RegularExpressions;
namespace DemoProject
{
    class Program
    {
        static void Main(string[] args)
        {
            //匹配巴基斯坦电话号码的模式
            string pattern = @"\(\+92\)\s\d{3}-\d{3}-\d{4}";
            //Ali 的电话号码
            string inputStr = "(+92) 336-071-7272";
            bool isMatched = Regex.IsMatch(inputStr, pattern);
            if(isMatched == true)
            {
                Console.WriteLine("电话号码模式与 inputStr 匹配");
            }
            else
            {
                Console.WriteLine("电话号码模式与 inputStr 不匹配");
            }
        }
    }
}
//输出
电话号码模式与 inputStr 匹配。
```

清单 9-12. 使用正则表达式验证电话号码

模式字符串包含字符集，用于确保输入字符串符合巴基斯坦电话号码的模式。其工作原理如下：

`@"\(\+92\)\s\d{3}-\d{3}-\d{4}"`;

表 9-1. 解释电话号码模式

| 模式 | 含义 |
| :--- | :--- |
| `\(` | `\(` 匹配 `(` |
| `\+` | `\+` 匹配 `+` |
| `92` | `92` 匹配 `92` |
| `\)` | `\)` 匹配 `)` |
| `\s` | `\s` 匹配一个空格 ` ` |
| `\d{3}` | `\d{3}` 匹配 3 位数字，等价于 `456` |
| `-` | `-` 匹配 `-` |
| `\d{3}` | `\d{3}` 匹配 3 位数字，等价于 `456` |
| `-` | `-` 匹配 `-` |


| `\d{4}` | `\d{4}` 匹配 4 位数字，等价于 `4561` |

代码片段

```
using System;
using System.Text.RegularExpressions;
namespace DemoProject
{
    class Program
    {
        static void Main(string[] args)
        {
            //匹配电子邮件 ID 的模式
            string pattern =
                @"^\w+[a-zA-Z0-9]+([-._][a-z0-9]+)*@([a-z0-9]+)\.\w{2,4}";
            //Ali 的电子邮件 ID
            string inputStr = "imaliasad@outlook.com";
            bool isMatched = Regex.IsMatch(inputStr, pattern);
            if(isMatched == true)
            {
                Console.WriteLine("电子邮件 ID 模式与 inputStr 匹配");
            }
            else
            {
                Console.WriteLine("电子邮件 ID 模式与 inputStr 不匹配");
            }
        }
    }
}
//输出
电子邮件 ID 模式与 inputStr 匹配。
```

清单 9-13. 使用正则表达式验证电子邮件 ID

说明

模式字符串包含字符集，用于确保输入字符串符合电子邮件 ID 的模式。其工作原理如下：

`@"^\w+[a-zA-Z0-9]+([-._][a-z0-9]+)*@([a-z0-9]+)\.\w{2,4}"`

表 9-2. 解释电子邮件 ID 模式

| 模式 | 含义 |
| :--- | :--- |
| `^` | `^` 匹配从开头开始的所有内容 |
| `\w+` | `\w+` 表示必须至少有一个或多个字母 |
| `[a-zA-Z0-9]+` | `[a-zA-Z0-9]+` 表示必须有一个或多个字母数字字符 |
| `[-._]` | 表示可以包含任何列出的特殊字符，即 `-._` |
| `([-._][a-z0-9]+)*` | 表示可以有一个特殊字符和字母数字值 |
| `@` | `@` 匹配 `@` |
| `\.` | `\.` 匹配一个点 `.` |
| `\w{2,4}` | `\w{2,4}` 表示必须至少有 2 个，最多有 4 个单词字符 |

## 总结

*   异常是在运行时发生的错误，可能会中断应用程序的执行。

*   `try-catch-finally` 块有助于优雅地处理异常。

*   在编程中，可以使用 `throw` 关键字抛出异常。

*   可以通过继承 `Exception` 类来创建自定义异常。

*   正则表达式对于使用特定模式验证大型字符串值非常有用。

## 代码挑战

### 挑战 1：验证电子邮件、电话号码和网站

你正在开发一个应用程序，要求用户输入以下信息：

1. 电子邮件地址
2. 电话号码
3. 出生日期
4. 邮政编码
5. 网站

你的应用程序必须使用正则表达式来验证这些信息，并且当用户输入无效值时，必须处理异常。

## 实践考试题目

### 题目 1

如何抛出异常以保留堆栈跟踪信息？

1. `throw;`
2. `throw new Exception();`
3. `throw e;`
4. `return new Exception();`

### 题目 2

你需要验证一个格式为 `333-456` 的数字字符串。你会选择哪种模式？

1. `@"\d\d-\d\d"`
2. `@"\n{3}-\n{3}"`
3. `@"[0-9]+-[0-9]"`
4. `@"\d{3}-\d{3}"`

### 题目 3

假设你正在开发一个需要定义自定义异常的应用程序。你应该继承以下哪个类来创建自定义异常？

1. `Attribute`
2. `Exception`
3. `IEnumerable`
4. `IEnumerator`

### 答案

1. A
2. D
3. B
