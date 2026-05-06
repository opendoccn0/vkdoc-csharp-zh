# 使用 Enumerable 类型和 Lambda 表达式构建查询表达式

请记住，这里使用的 LINQ 查询运算符只是调用 `Enumerable` 类型定义的各种扩展方法的简写形式。考虑以下 `QueryStringsWithEnumerableAndLambdas()` 方法，它正在处理本地字符串数组，现在直接使用 `Enumerable` 扩展方法：

```csharp
static void QueryStringsWithEnumerableAndLambdas()
{
    Console.WriteLine("***** 使用 Enumerable / Lambda 表达式 *****");

    string[] currentVideoGames = {"Morrowind", "Uncharted 2",
        "Fallout 3", "Daxter", "System Shock 2"};

    // 使用通过 Enumerable 类型授予 Array 的扩展方法构建查询表达式。
    var subset = currentVideoGames.Where(game => game.Contains(" "))
        .OrderBy(game => game).Select(game => game);

    // 输出结果。
    foreach (var game in subset)
        Console.WriteLine("项目: {0}", game);
    Console.WriteLine();
}
```

在这里，你首先在 `currentVideoGames` 字符串数组上调用 `Where()` 扩展方法。回想一下，`Array` 类是通过 `Enumerable` 授予的扩展方法获得此功能的。`Enumerable.Where()` 方法需要一个 `System.Func<T1, TResult>` 委托参数。该委托的第一个类型参数表示要处理的 `IEnumerable<T>` 兼容数据（此处为字符串数组），而第二个类型参数表示方法结果数据，该数据来自提供给 lambda 表达式的单个语句。



