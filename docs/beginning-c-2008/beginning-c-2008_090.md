# 数据流处理与修复

## 原始数据示例

```
(2000.01.19)(2)(16)(18)(23)(32)(43)(26)
(2000.01.22)(4)(5)(6)(24)(34)(38)(9)
(2000.01.26)(3)(20)(22)(24)(34)(39)(9)
(2000.01.29)(7)(12)(13)(34)(38)(39)(28)
(2000.02.02)(1)(18)(22)(28)(35)(43)(32)
(2000.02.05)(4)(13)(15)(31)(32)(45)(37)
(2000.02.09)(1)(29)(31)(34)(39)(41)(25)
...
(2006-12-27)(11)(13)(17)(21)(24)(26)(38)(578199)(735993)()()
(2006-12-30)(3)(13)(22)(30)(35)(41)(34)(142968)(472679)()()
()
()
(2007-01-03)(5)(24)(37)(39)(41)(44)(9)(049802)(133875)()()
(2007-01-06)(3)(7)(23)(27)(30)(32)(38)(687442)(874814)()()
(2007-01-10)(7)(9)(13)(23)(35)(37)(25)(039498)(648301)()()
(2007-01-13)(3)(17)(22)(37)(39)(43)(34)(968842)(162860)()()
(2007-01-17)(12)(16)(27)(33)(37)(41)(24)(663824)(765917)()()
```

示例输出显示我们需要修复以下问题：

- 空行（未定义数据）
- 某些行末尾存在空字段
- 某些字段的日期格式不正确
- 存在重复日期，需要移除
- 某些行字段过多，需要确定保留哪些字段

> **注意**：在处理流数据并进行清理时，重要的是先分解流数据，了解我们面对的是什么。在查看各个数据片段之前，我们不应做出假设。然后我们才能确定修复流数据所需的步骤。

## 修复流数据

最终解决方案使用相同的代码来解析文本行和各个字段，如下所示：

```csharp
IList<string> _dates = new List<string>();
...
public string Process(string input) {
    TextReader reader = new StringReader(input);
    StringBuilder retval = new StringBuilder();
    while (reader.Peek() != -1) {
        string lineOfText = reader.ReadLine();
        string[] splitUpText = lineOfText.Split(new char[] {' ', '\t' });
        if(_dates.Contains(splitUpText[0])) {
            continue;
        }
        if (splitUpText[0].Length == 0) {
            continue;
        }
        if (splitUpText[0].Contains("-")) {
            string[] dateSplit = splitUpText[0].Split('-');
            string newDate =
                dateSplit[0] + "." + dateSplit[1] + "." + dateSplit[2];
            if (_dates.Contains(newDate)) {
                continue;
            }
            _dates.Add(newDate);
            retval.Append(newDate);
            for (int c1 = 1; c1 < 8; c1++) {
                retval.Append(" " + splitUpText[c1]);
            }
        }
        else {
            _dates.Add(splitUpText[0]);
            retval.Append(lineOfText);
        }
        retval.Append("\n");
    }
    return retval.ToString();
}
```

> **注意**：在可下载的源代码中，我们演示了清理数据流所需的各个步骤。作为参考，源代码中的中间开发步骤分别命名为`Process01()`到`Process05()`。

接下来几节中，我们将回顾这段代码如何修复我们发现的五个问题。

### 空行

以下代码移除空行：

```csharp
if (splitUpText[0].Length == 0) {
    continue;
}
```

当我们处理`lotto.txt`时，输出数据流为空行生成了单个字段数组。因此，我们知道如果第一个字段元素的长度为零，则该行文本应被忽略。

### 空字段与字段过多

列表中的下一个问题是某些行末尾存在空文本字段。解决这个问题可能需要采用与上一个问题类似的方案，但我们需要考虑全局，理解解决一个问题可能同时解决另一个问题。在这种情况下，解决空字段问题也有助于解决字段过多的问题。

这两个问题都可以通过了解正在操作的数据来解决。数据流采用以下格式：日期，然后是彩票号码 1 到 6，最后是 bonus 号码。数据流中不正确的部分具有相同的格式，但包含一些额外信息，如 replay 号码和空字段。因此，修复方法是复制日期并追加剩余字段，如下所示：

```csharp
retval.Append(newDate);
for (int c1 = 1; c1 < 8; c1++) {
    retval.Append(" " + splitUpText[c1]);
}
```

第一行代码将日期追加到`StringBuilder`缓冲区（`retval`）中。然后，在后续的`for`循环中，将空格和字段 1 到 7 复制到`StringBuilder`缓冲区。

### 不正确的数据格式

在某些字段中，日期使用句点分隔符；在其他字段中，则使用连字符。正确的格式是句点，修复日期格式的代码如下：

```csharp
if (splitUpText[0].Contains("-")) {
    string[] dateSplit = splitUpText[0].Split('-');
    string newDate =
        dateSplit[0] + "." + dateSplit[1] + "." + dateSplit[2];
```

如果第一个字段包含连字符，则需要修复。`if`语句通过使用`Contains()`方法对此进行测试。如果需要修复，则将第一个字段再次分割为三个子字段，每个子字段代表日期的一部分（月、年、日）。然后，这三个子字段重新组合，使用句点分隔，并赋值给变量`newDate`。

### 重复日期

最后一个需要解决的问题是数据流中的重复日期。以下代码修复了此问题（重复日期代码以粗体显示）：

```csharp
if(_dates.Contains(splitUpText[0])) {
    continue;
}
if (splitUpText[0].Length == 0) {
    continue;
}
if (splitUpText[0].Contains("-")) {
    string[] dateSplit = splitUpText[0].Split('-');
    string newDate =
        dateSplit[0] + "." + dateSplit[1] + "." + dateSplit[2];
    if (_dates.Contains(newDate)) {
        continue;
    }
    _dates.Add(newDate);
    retval.Append(newDate);
    for (int c1 = 1; c1 < 8; c1++) {
        retval.Append(" " + splitUpText[c1]);
    }
}
else {
    _dates.Add(splitUpText[0]);
    retval.Append(lineOfText);
}
```

在所有需要解决的问题中，这是最棘手的，因为它需要在多个位置编写多段代码。代码处理数据流并维护一个日期列表。仅当日期不存在于列表中时，才会将其添加到列表中，这是通过使用`Contains()`方法检查的。.NET 列表公开此方法以验证传递给它的对象是否等于列表成员之一。大多数列表实现此方法的方式是迭代每个成员并调用`Equals()`方法。但这里存在一个困境：如果你声明了自定义类型，`Equals()`方法默认会验证一个引用值是否等于另一个引用值。在这种情况下，你需要实现自定义的`Equals()`方法。

> **注意**：当你遇到需要在多个位置编写多段代码的情况时，这表明你即将创建难以维护的代码。你应该仔细检查代码，如果可能，重写它。当然，这取决于很多因素。所以有时，你只需要编写代码，测试它，并希望它能正常工作。

通过最终解决方案，控制台应用程序`TextProcessor`就完成了。你可以处理`lotto.txt`并获得格式正确的数据流。

## 管道传输二进制数据

在使用控制台时，大多数情况下，你会将文本数据从一个进程传输到另一个进程，或从一个文件传输到另一个文件。然而，当你在 .NET 中开发时，使用文本并不总是最佳选择。更高效的方法可能是以二进制格式存储数据。

理解文本数据和二进制数据之间差异的最简单方法是使用文本编辑器打开一个二进制文件，如图 10-8 所示。

**图 10-8.** *文本编辑器中的二进制文件*



