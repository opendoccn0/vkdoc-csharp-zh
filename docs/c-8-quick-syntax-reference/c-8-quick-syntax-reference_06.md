# 5. 字符串

*字符串*数据类型用于存储字符串常量。它们由双引号分隔。

```
string a = "Hello";
```

## 字符串连接

连接运算符（`+`）可以将字符串组合在一起。它还有一个配套的赋值运算符（`+=`），用于将一个字符串追加到另一个字符串并创建一个新字符串。

```
string b = a + " World"; // Hello World
a += " World";           // Hello World
```

当其中一个操作数不是字符串类型时，连接运算符会隐式地将非字符串类型转换为字符串，从而使以下赋值有效。

```
int i = 1;
string c = i + " is " + 1; // 1 is 1
```

字符串转换是使用 `ToString` 方法隐式执行的。.NET 中的所有类型都有此方法，它提供变量或表达式的字符串表示形式。如下一个示例所示，字符串转换也可以显式进行。

```
string d = i.ToString() + " is " + 1.ToString(); // 1 is 1
```

另一种组合字符串的方法是使用字符串插值。此功能是在 C# 6.0 中添加的，它允许计算放在花括号内的表达式并将其嵌入字符串中。要执行字符串插值，需要在字符串前放置一个美元符号（`$`）。

```
string s1 = "Hello";
string s2 = "World";
string s = $"{s1} {s2}"; // Hello World
```



## 转义字符

一条语句可以跨越多行，但字符串常量必须位于单行内。为了分割它，必须首先使用连接运算符将字符串常量拆分。

```
string myString
= "Hello " +
"World";
```

要在字符串本身中添加换行符，需要使用转义字符（`\n`）。

```
string myString = "Hello\nWorld";
```

这种反斜杠表示法用于编写特殊字符，例如反斜杠或双引号。特殊字符中还包括用于编写任意字符的 Unicode 字符表示法。

| 字符 | 含义 | 字符 | 含义 |
| --- | --- | --- | --- |
| `\n` | 换行 | `\f` | 换页 |
| `\t` | 水平制表符 | `\a` | 警报提示音 |
| `\v` | 垂直制表符 | `\'` | 单引号 |
| `\b` | 退格 | `\"` | 双引号 |
| `\r` | 回车 | `\\` | 反斜杠 |
| `\0` | 空字符 | `\uFFFF` | Unicode 字符（四位十六进制数） |

可以通过在字符串前添加 `@` 符号来忽略转义字符。这被称为逐字字符串，例如可用于使文件路径更具可读性。

```
string s1 = "c:\\Windows\\System32\\cmd.exe";
string s2 = @"c:\Windows\System32\cmd.exe";
```

## 字符串比较

比较两个字符串的方法很简单，只需使用等于运算符（`==`）。这不会像 Java 等其他语言那样比较内存地址。

```
string greeting = "Hi";
bool b = (greeting == "Hi"); // true
```

## 字符串成员

`string` 类型是 `String` 类的别名。因此，它提供了大量与字符串相关的方法，例如 `Replace`、`Insert` 和 `Remove` 等方法。需要注意的重要一点是，没有用于更改字符串的方法。那些看似修改字符串的方法实际上总是返回一个全新的字符串。这是因为 `String` 类是不可变的。除非替换整个字符串，否则字符串变量的内容无法更改。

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
System.Text.StringBuilder sb = new
System.Text.StringBuilder("Hello");
```

该类提供了几种可用于操作字符串实际内容的方法，例如 `Append`、`Remove` 和 `Insert`。

```
sb.Append(" World");   // Hello World
sb.Remove(0, 5);       // World
sb.Insert(0, "Bye");   // Bye World
```

要将 `StringBuilder` 对象转换回常规字符串，可以使用 `ToString` 方法。

```
string s = sb.ToString(); // Bye World
```

