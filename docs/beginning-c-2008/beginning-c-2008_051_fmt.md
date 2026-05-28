# 加粗代码体现了防御性编程

加粗代码体现了防御性编程，它测试了 `cls` 是否*不*为空；如果非空，则允许引用 `cls.GetDepth()`。现在，这段代码是异常安全的。实际上，异常仍然可能发生，因为调用 `GetDepth()` 内部仍可能产生异常，但就 `TestCallingExample()` 方法而言，我们已经尽可能确保了安全，并假设 `GetDepth()` 是一个低异常风险的方法。

`TestCallingExample()` 方法缺少对处理是否成功的指示。从 `TestCallingExample()` 调用者的角度来看，它假设调用 `TestCallingExample()` 总会执行某些操作。`TestCallingExample()` 的调用者无法知道是否发生了失败，除非抛出了异常。

在出现问题时通知你（或用户）的代码既可能是福音也可能是诅咒——说它是福音，当然是因为代码会告诉你出了问题。但异常代码也可能是诅咒，因为有时你知道某些问题可能会发生，而且这也没关系，但你并不希望异常沿着程序层级向上传播。在这些情况下，你需要捕获异常，这会使代码变得更复杂。

例如，假设你想解析一个数字。.NET 的解析例程在一切正常时会返回结果，但在异常情况下会生成异常。没有返回值或输出参数——只有异常。但在解析数字时，你确实知道可能会出错，因此你需要编写一个异常处理程序。以下是解析数字并包含异常处理程序的源代码：

```csharp
int TestGetValue(string buffer) {
    int retval = 0;
    try {
        retval = int.Parse(buffer);
    }
    catch (FormatException ex) {
        Console.WriteLine("Exception (" + ex.Message + ")");
    }
    return retval;
}
```

在这个例子中，代码意识到如果调用 `Parse()` 且字符串无法转换为数字（由于字母或数字不正确），将会抛出异常。异常会被捕获并处理（使用异常的 `Message` 属性来获取问题信息），然后 `retval` 的值会返回给调用者。变量 `retval` 被初始化为默认值 0，这是一个有效的格式化数字，可以被解释为解析操作成功的结果。

开发者现在陷入了两难境地。通过捕获异常，方法 `TestGetValue()` 相当于在说：“我总会向调用者返回一个有效值。”然而，在某些情况下，有效值是不可用的。在解析数字的情况下，会抛出异常。因此，在这个层级捕获异常，我们完全做错了，因为我们应该让异常被更高级别的调用者捕获。但事情在这里可能会变得棘手。我们真的想通知调用者解析无法进行吗？也许调用者更关心的是是否返回了一个有效值。这就像对公司的 CEO 说：“哎呀，我们的订书钉用完了。”当然，订书钉可能很重要，公司可能无法顺利运转，但你真的想就这种小问题去通知 CEO 吗？

微软的开发者知道解析中的这个问题，并采用了一种你也可以使用的方法。正如你在第 3 章中学到的，解析数字有两种变体：

- `Parse()` 如果缓冲区可以解析则返回有效数字，如果无法解析则返回异常。
- `TryParse()` 返回一个 `true` 或 `false` 值，指示解析的结果。

以下是你可以重写 `TestGetValue()` 方法以使用 `TryParse()` 的方式：

```csharp
bool TestGetValue(string buffer, out int val) {
    bool retval = false;
    if (int.TryParse(buffer, out val)) {
        retval = true;
    }
    return retval;
}
```

在修改后的示例中，`TestGetValue()` 返回 `true` 或 `false` 来指示解析数字的成功或失败。如果返回 `true`，参数 `val` 将指向一个有效数字；否则，不应使用 `val`。

你可能已经意识到，我们对 `Parse()` 和 `TryParse()` 的使用并不巧妙。实际上，方法 `TestGetValue()` 可以简化为一行：

```csharp
bool TestGetValue(string buffer, out int val) {
    return int.TryParse(buffer, out val);
}
```

## 使用默认状态

默认状态是一种有用的技术，用于防范开发者经常忽略的异常。

当开发者编写代码时，他们通常指定程序在出现问题时返回空值。使用 `null` 并非坏主意，但它会增加不必要的负担。例如，考虑以下代码：

```csharp
class DefaultStateWrong {
    string[] Tokenize(string buffer) {
        return null;
    }

    public void IterateBuffers(string buffer) {
        string[] found = Tokenize(buffer);
        if (found != null) {
            for (int c1 = 0; c1 < found.Length; c1++) {
                Console.WriteLine("Found (" + found[c1] + ")");
            }
        }
    }
}
```

这个例子中的问题是 `Tokenize()`，这是一个用于将参数 `buffer` 转换为一系列字符串标记的方法。如果数据无法正确解析，你可以抛出异常，或者返回 `null` 值来指示缓冲区无法解析。

调用者代码包含一个 `if` 块，用于在调用 `Tokenize()` 时检查 `null` 值。`if` 块是防御性代码，但它也增加了复杂性，因为你需要检查 `null` 值。

如果 `Tokenize()` 更智能一些，决定返回一个空数组来表示空结果集，那会怎样？这个逻辑是合理的，因为调用者期望要么得到一个包含项的结果集，要么得到一个空的结果集。如果发生严重的解析错误，唯一的办法就是抛出异常。以下是重写后的代码：

```csharp
class DefaultStateRight {
    string[] Tokenize(string buffer) {
        return new string[0];
    }

    public void IterateBuffers(string buffer) {
        string[] found = Tokenize(buffer);
        for (int c1 = 0; c1 < found.Length; c1++) {
            Console.WriteLine("Found (" + found[c1] + ")");
        }
    }
}
```

在重写后的代码中，`Tokenize()` 返回一个空数组，当使用 `for` 循环迭代时，会导致零次迭代。这是异常安全的代码，并且可读性得到了提升。

但如果 `Tokenize()` 确实抛出了异常呢？由于 `IterateBuffers()` 中缺少 `try/catch` 块，看起来 `IterateBuffers()` 编写有误。然而，情况并非如此，因为 `Tokenize()` 只有在真正发生严重问题时才会抛出异常。重大问题超出了 `IterateBuffers()` 方法的处理范围，因此需要在更高级别处理。

## 将错误视为警告处理

程序最愚蠢的行为之一就是在本可以继续运行时退出。这让我想起我们全家住在法国里维埃拉的时候，那里不常下雨。我们的雄性斗牛犬“大老板”会站在门口，把鼻子稍微伸出去，深吸几口气。如果它感觉到一丝湿气，就会返回屋内。

关键在于，就像我们的斗牛犬一样，程序有时也会反应过度。假设你有一个程序，只有在找到配置文件时才能运行。如果配置文件不存在会发生什么？一种方法是退出，这或许可行，但如果第一个问题之后接踵而来多个问题呢？更好的方法是使用默认操作。在这个例子中，默认操作可以是显示一个对话框，要求用户选择配置文件，或者程序可以创建一个默认文件，如下例所示：

```csharp
try {
    LoadConfiguration();
}
catch(ConfigurationException ex) {
    CreateDefaultConfiguration();
}
```

此处，`LoadConfiguration()` 方法位于 `try/catch` 块中，但 `catch` 块仅捕获 `ConfigurationException` 故障（一种内置的 C# 异常）。如果发生 `ConfigurationException` 故障，则会创建一个默认配置。使用默认配置，程序可以继续处理。利用异常的筛选功能，如果在 `LoadConfiguration()` 中抛出了其他异常，则某个更高级别的异常处理程序将处理该异常。

当你处理一个实际上是警告的错误时，重要的步骤是筛选出特定的异常，并实现一个经过适当测试的异常处理程序。不要试图实现一个万能修复的异常处理程序，因为你永远无法实现一个恰当的处理程序，反而会引发更多问题。在修复问题的处理程序中，请确保你不会生成异常。如果你生成了异常，该异常将被发送给更上层的方法调用者。

## 需要记住的重点

在本章中，你学习了错误和异常。以下是需要牢记的关键点：

- 错误和异常总会出现在你的程序中。
- 你的代码被分割成一棵树，非常类似于管理层次结构。该层次结构包含两种类型的代码：组织型代码和实现型代码。
- 异常通过 `try/catch` 块捕获。
- `finally` 块用于执行代码，无论是否抛出异常，并用于重置状态。
- 实现型代码（而非组织型代码）负责抛出异常。实现型代码不会尝试修复或吞没异常。这意味着实现型代码会使用 `finally` 块来重置状态，但通常不会使用 `catch` 块。
- 组织型代码负责意识到异常可能发生。这意味着组织型代码会实现 `catch` 块来捕获异常并处理它们。通常，这类代码不会有 `finally` 实现，但可能会筛选异常。
- 可以对异常进行筛选，以确定哪些异常可以被捕获。
- 你可以通过实现沙箱功能来帮助使代码具有异常安全性。
- 实现默认状态，以便你的代码更易于阅读和维护。
- 编写警告（而非真正的错误）的代码通常是组织型代码，用于修复异常。

### 一些你可以尝试的练习

为了应用你在本章中学到的知识，你可以执行以下操作，总结为一步：

1. 重写第 4 章中的代码示例，使其具有异常安全性。