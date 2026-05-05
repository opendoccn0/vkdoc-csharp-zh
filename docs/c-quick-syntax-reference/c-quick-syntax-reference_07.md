# 5. 字符串

摘要

`string` 数据类型用于存储字符串常量，这些常量由双引号分隔。

```
string a = "Hello";
```

## 字符串拼接

加号用于组合两个字符串。在此上下文中，它被称为拼接运算符（`+`）。它还有一个配套的赋值运算符（`+=`），用于将一个字符串追加到另一个字符串并创建一个新字符串。

```
string b = a + " World"; // Hello World
a += " World";           // Hello World
```

## 转义字符

一条语句可以跨越多行，但字符串常量必须位于单行内。为了分割它，必须首先使用拼接运算符将字符串常量拆分。

```
string c
         = "Hello " +
           "World";
```

要向字符串本身添加新行，可以使用转义字符 `\n`。

```
string c = "Hello\nWorld";
```

这种反斜杠表示法用于编写特殊字符，例如反斜杠本身或双引号。特殊字符中还包括用于编写任何字符的 Unicode 字符表示法。

| 字符 | 含义 | 字符 | 含义 |
| --- | --- | --- | --- |
| `\n` | 换行 | `\f` | 换页 |
| `\t` | 水平制表符 | `\a` | 警报声 |
| `\v` | 垂直制表符 | `\'` | 单引号 |
| `\b` | 退格 | `\"` | 双引号 |
| `\r` | 回车 | `\\` | 反斜杠 |
| `\0` | 空字符 | `\uFFFF` | Unicode 字符（4 位十六进制数） |

可以通过在字符串前添加 `@` 符号来忽略转义字符。这被称为逐字字符串，例如可用于使文件路径更易读。

```
string e = "c:\\Windows\\System32\\cmd.exe";
string f = @"c:\Windows\System32\cmd.exe";
```

## 字符串比较

比较两个字符串的方法就是直接使用等于运算符。这不会像 Java 等其他语言那样比较内存地址。

```
bool c = (a == b); // true
```

## 字符串成员

`string` 类有许多有用的成员。例如，`Replace`、`Insert` 和 `Remove` 等方法。需要注意的重要一点是，没有用于更改字符串的方法。看似修改字符串的方法实际上总是返回一个全新的字符串。这是因为 `string` 类是不可变的。除非替换整个字符串，否则字符串变量的内容无法更改。

```
string a = "String";
string b = a.Replace("i", "o"); // Strong
       b = a.Insert(0, "My ");  // My String
       b = a.Remove(0, 3);      // ing
       b = a.Substring(0, 3);   // Str
       b = a.ToUpper();         // STRING
int    i = a.Length;            // 6
```

## StringBuilder 类

`StringBuilder` 是一个可变的字符串类。由于替换字符串会产生性能开销，因此当需要多次修改字符串时，`StringBuilder` 类是更好的选择。

```
System.Text.StringBuilder sb = new System.Text.StringBuilder("Hello");
```

该类有多个可用于操作字符串实际内容的方法，例如：`Append`、`Remove` 和 `Insert`。

```
sb.Append(" World");   // Hello World
sb.Remove(0, 5);       // World
sb.Insert(0, "Bye");   // Bye World
```

要将 `StringBuilder` 对象转换回常规字符串，可以使用 `ToString` 方法。

```
string s = sb.ToString(); // Bye World
```

