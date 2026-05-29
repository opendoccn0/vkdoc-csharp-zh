# StringWriter

`StringWriter`是`System.IO`的一个类。它用于写入`StringBuilder`类。使用`StringWriter`，我们可以通过`Write`或`WriteAsync`方法写入一个字符/字符串，并通过`WriteLine`或`WriteLineAsync`方法写入整个字符串行。这是使用`StringBuilder`与`StringWriter`来操作字符串的一种高效方式。

```csharp
using System;
using System.IO;
using System.Text;
class Program
{
    static void Main(string[] args)
    {
        StringBuilder builder = new StringBuilder();
        StringWriter swriter = new StringWriter(builder);
        swriter.Write("Ali Asad");
        Console.WriteLine(builder.ToString());
    }
}
//输出
Ali Asad
```

清单 4-45. 使用`StringWriter`在`StringBuilder`中写入字符串数据

### 枚举字符串方法

`String`用于文本数据。它有许多方法和属性，有助于操作文本数据。下面列出其中一些。

#### `Clone()`

用于在对象类型中创建字符串的副本。

```csharp
string text = "Ali Asad";
string cloned = text.Clone() as string;
Console.WriteLine(cloned);
//输出
Ali Asad
```

#### `CompareTo()`

比较两个字符串值并返回整数值。如果相等则返回 0。

```csharp
string text1 = "ali";
string text2 = "asad";
if((text1.CompareTo(text2)) == 0)
{
    Console.WriteLine("both text are same");
}
else
{
    Console.WriteLine("both text aren't same");
}
//输出
both text aren't same
```

#### `EndsWith()`

如果发现指定字符是字符串的最后一个字符，则返回`true`。

```csharp
string text1 = "ali";
Console.WriteLine(text1.EndsWith("i"));
//输出
True
```

#### `Equals()`

比较两个字符串，如果相等则返回`true`。

```csharp
string text1 = "ali";
string text2 = "ali";
Console.WriteLine(text1.Equals(text2));
//输出
True
```

#### `IndexOf()`

返回指定字符首次出现的索引号。

```csharp
string text1 = "ali";
Console.WriteLine(text1.IndexOf('l'));
//输出
1
```

#### `ToLower()`

返回字符串的小写形式。

```csharp
string text1 = "ALI";
Console.WriteLine(text1.ToLower());
//输出
ali
```

#### `ToUpper()`

返回字符串的大写形式。

```csharp
string text1 = "ali";
Console.WriteLine(text1.ToUpper());
//输出
ALI
```

#### `Insert()`

返回一个新字符串，其中在字符串的指定索引处插入了一个新字符/字符串。

```csharp
string text1 = "Ali";
Console.WriteLine(text1.Insert(3, " Asad"));
//输出
Ali Asad
```

#### `LastIndexOf()`

返回字符串中指定字符的最后索引。

```csharp
string text1 = "ali asad";
Console.WriteLine(text1.LastIndexOf('a'));
//输出
6
```

#### `Remove()`

通过删除从指定索引到末尾的所有字符，返回一个新字符串。

```csharp
string text1 = "ali asad";
Console.WriteLine(text1.Remove(3));
//输出
ali
```

#### `Replace()`

返回一个新字符串，其中指定字符的出现被替换为其他指定字符。

```csharp
string text1 = "ali asad";
Console.WriteLine(text1.Replace("ali", "asad"));
//输出
asad asad
```

#### `Split()`

将字符串拆分为一个字符串数组，该数组基于字符串中出现的字符。

```csharp
string text1 = "ali asad";
string[] subString = text1.Split(' ');
foreach (var item in subString)
{
    Console.WriteLine(item);
}
//输出
ali
asad
```

#### `StartsWith()`

如果字符串的开头以指定的字符/字符串开头，则返回`true`。

```csharp
string text1 = "ali asad";
Console.WriteLine(text1.StartsWith("al"));
//输出
True
```

#### `Substring()`

返回一个新字符串，其中包含从指定起始索引到指定长度的字符。

```csharp
string text1 = "ali asad";
Console.WriteLine(text1.Substring(2, 5));
//输出
i asa
```

#### `ToCharArray()`

返回一个新的字符数组，其中包含字符串的字符。

```csharp
string text1 = "ali";
char[] chArray = text1.ToCharArray();
foreach (var item in chArray)
{
    Console.WriteLine(item);
}
//输出
a
l
i
```

#### `Trim()`

移除字符串开头和结尾的空白字符。

```csharp
string text1 = "   ali   ";
Console.WriteLine("{0} {1}", text1.Trim().Length, text1.Trim());
//输出
3 ali
```

#### `ToString()`

将对象转换为其字符串表示形式。这是一个可以在任何自定义类型中重写的方法，以获取对象的字符串形式的信息。

```csharp
using System;
class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
    public override string ToString()
    {
        string data = "Name = " + this.Name + " " + "Age = " + this.Age;
        return data;
    }
}
class Program
{
    static void Main(string[] args)
    {
        Person person = new Person { Name = "Ali", Age = 22 };
        //在此情况下，person 和 person.ToString() 是相同的
        //因此，两者在运行时产生相同的结果。
        //person = person.ToString()
        Console.WriteLine(person);
        Console.WriteLine(person.ToString());
    }
}
//输出
Name = Ali Age = 22
```

### `String.Format` 方法

`String.Format`有助于以指定格式表示对象的值，并将其作为字符串返回。

其语法与`Console.WriteLine`方法类似。

#### 语法

```csharp
string variable = string.Format("");
```

##### 代码片段

```csharp
string name = "Ali";
int age = 22;
string info = string.Format("Name = {0} Age = {1}", name, age);
Console.WriteLine(info);
//输出
Name = Ali Age = 22
```

#### 显示对象值的特殊格式

对象有多种类型。对于每种类型，数据都以不同的格式存储或显示。下面列出了一些格式：

- 标准数字格式
- 控制间距
- 控制对齐

##### 标准数字格式

标准数字字符串用于格式化常见的数字类型。下表列出了这些格式。

**表 4-13. 数字格式说明符**

| 格式说明符 | 说明 |
| --- | --- |
| `"C"` 或 `"c"` | 用于格式化货币值 |
| `"D"` 或 `"d"` | 用于格式化带可选负号的整数数字 |
| `"E"` 或 `"e"` | 用于格式化指数表示法 |
| `"F"` 或 `"f"` | 用于精度说明符以定义定点浮点值 |
| `"N"` 或 `"n"` | 用于通过组分隔符格式化数字 |
| `"P"` 或 `"p"` | 用于显示带百分比的数字 |
| `"X"` 或 `"x"` | 用于显示十六进制值 |

```
decimal price = 1921.39m;
Console.WriteLine(price.ToString("C"));
//输出
$1,921.39
清单 4-46.
使用货币格式
```

```
int temp = 12;
Console.WriteLine(temp.ToString("D"));
//D3 = 将显示 3 位数字 (012)
Console.WriteLine(temp.ToString("D3"));
//输出

清单 4-47.
使用整数数字格式
```

```
double value = 54321.6789;
Console.WriteLine(value.ToString("E"));
//输出
5.432168E+004
清单 4-48.
使用指数格式
```

```
double Number = 18934.1879;
Console.WriteLine(Number.ToString("F"));
//输出
18934.19
清单 4-49.
使用定点浮点格式
```

```
int Number = 12345678;
Console.WriteLine(Number.ToString("N"));
//输出
12,345,678,00
清单 4-50.
使用组分隔符格式化数字
```

```
int Number = 1;
Console.WriteLine(Number.ToString("P"));
//输出
100.00%
清单 4-51.
显示百分比值
```

```
int Number = 2154;
Console.WriteLine(Number.ToString("X"));
//输出
86A
清单 4-52.
显示数字的十六进制值
```

##### 控制间距

间距有助于格式化输出。字符串可以帮助格式化间距。

```
string name = "Ali";
int age = 22;
Console.WriteLine("Name {0,10} | Age {1, 10}", name, age);
//输出
Name          Ali | Age           22
清单 4-53.
创建 10 个空格
```

##### 控制对齐

默认情况下，字符串是右对齐的。要在字段中创建左对齐的字符串，需要使用负号，例如 `{0, -5}` 来定义一个 5 字符的右对齐字段。

```
string name = "Ali";
Console.WriteLine("- {0,-8} |end", name);
//输出
- Ali        |end
清单 4-54.
控制文本对齐
```

## 总结

- 装箱是指将值类型隐式转换为对象类型或其所实现的任何接口。

- 拆箱是指将对象类型显式转换为不可为空的值类型，或将接口类型转换为不可为空的值类型。

- 装箱所花费的时间可能比简单的引用赋值多 20 倍。当拆箱一个已装箱的值时，所花费的时间是简单引用赋值的 4 倍。

- 泛型对类型安全性执行编译时检查，并且比装箱/拆箱快得多。

- `where` 关键字用于对泛型类型参数应用约束。

- C# 在集合（例如 `ArrayList`、`Stack`、`Queue`）中定义数据结构。

- 用户可以通过实现 `IEnumerable` 或 `IEnumerable<T>` 来创建自定义集合。

- `StringBuilder` 在操作文本数据方面提供了比传统 `System.String` 更好的性能。

- `StringReader` 通常用于从字符串中读取行。

- `StringWriter` 用于将文本写入 `StringBuilder`。

- `String.Format` 有助于以指定格式表示对象的值，并将其作为字符串返回。

## 代码挑战

### 挑战 1：开发一个自定义泛型集合

创建一个实现以下接口的自定义泛型集合。

- `IList<T>`

- `ICollection<T>`

- `IEnumerable<T>`

## 实践考试题

### 问题 1

你正在开发一个允许玩家收集 0 到 1000 个硬币的游戏。你正在创建一个将在游戏中使用的函数。该函数包含以下代码。（行号仅供参考。）

```
01 public string FormatCoins(string name, int coins)
02 {

04 }
```

该函数必须满足以下要求：

- 返回一个包含玩家姓名和硬币数量的字符串。

- 如果硬币数量为 1 或更大，则显示不带前导零的硬币数量。

- 如果硬币数量为 0，则显示为单个 0。

你需要确保该函数满足要求。你应该在第 03 行插入哪个代码段？

```
A)
return string.Format("Player {0}, collected {1} coins", name, coins.ToString("###0"));
B)
return string.Format("Player {0}, collected {1:000#} coins", name, coins.ToString());
C)
return string.Format("Player {name}, collected {coins.ToString('###0')} coins");
D)
return string.Format("Player {0}, collected {1:D3} coins", name, coins);
```

### 问题 2

以下代码被装箱到对象 `o` 中。

```
double d = 34.5;
object o = d;
```

要求你将 `object o` 转换为 `int`。

```
A)
int i = (int)o;
B)
int i = (int)(double)o;
C)
int i = (int)(float)(double)o;
D)
int i = (float)o;
```

### 问题 3

假设你正在开发一个存储用户浏览器历史记录的应用程序。哪个集合类将有助于检索最后访问页面的信息？

```
A)
ArrayList
B)
Queue
C)
Stack
D)
HashTable
```

### 答案

1. D  

2. C  

3. C