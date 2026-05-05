# 25. 预处理器

## 摘要

C# 包含一组主要用于条件编译的预处理器指令。尽管 C# 编译器不像 C 和 C++ 编译器那样拥有独立的预处理器，但下面显示的指令会像存在预处理器一样被处理。也就是说，它们看起来是在实际编译发生之前被处理的。

| 指令 | 描述 |
| --- | --- |
| `#if` `#elif` `#else` `#endif` | 如果 否则如果 否则 结束如果 |
| `#define` `#undef` | 符号定义 符号取消定义 |
| `#error` `#warning` `#line` | 生成错误 生成警告 设置行号 |
| `#region` `#endregion` | 标记区域开始 标记区域结束 |

## 预处理器指令语法

预处理器指令很容易与普通编程代码区分开来，因为它们以井号（`#`）开头。它们必须始终独占一行，不能与其他任何内容（单行注释除外）共存。井号前后可以选择性地包含空格。

```
#line 1 // 设置行号
```

## 条件编译 – `#if` 和 `#endif`

`#if` 和 `#endif` 指令指定了一段代码，该代码将根据给定条件被包含或排除。大多数情况下，这个条件是一个条件编译符号。

```
#if MySymbol
 // ...
#endif
```

## 定义符号

使用 `#define` 指令后跟符号名称来创建条件编译符号。当一个符号被定义后，它将导致使用该条件的条件表达式被评估为 true。该符号仅在当前源文件中从创建该符号的行开始保持定义状态。

```
#define MySymbol
```

## 取消定义符号

`#undef`（取消定义）指令可以禁用一个先前定义的符号。

```
#undef MySymbol
```

## 条件编译 – `#elif` 和 `#else`

与 C# 的 `if` 语句一样，`#if` 指令可以选择性地包含任意数量的 `#elif`（否则如果）指令和一个最终的 `#else` 指令。条件指令也可以嵌套在另一个条件部分中。在较长的条件语句中，最好向 `#endif` 指令添加注释，以帮助跟踪它们对应的 `#if` 指令。

```
#if Professional
 // ...
#elif Advanced || Enterprise
 // ...
#else
  #if Debug
// ...
  #endif // Debug
#endif   // 不是 Professional、Advanced 或 Enterprise
```

## 诊断指令

有两个诊断指令：`#error` 和 `#warning`。`#error` 指令用于通过生成编译错误来中止编译。此指令可以选择性地接受一个参数来指定错误描述。

```
#if Professional && Enterprise
 #error 构建不能同时是 Professional 和 Enterprise
#endif
```

与错误类似，`#warning` 指令会生成编译警告消息。此指令不会停止编译。

```
#if !Professional && !Enterprise
 #warning 构建应为 Professional 或 Enterprise
#endif
```

## 行指令

另一个影响编译器输出的指令是 `#line`。此指令用于更改编译期间发生错误或警告时显示的行号，并可选择性地更改源文件名。这在将源文件合并到中间文件然后进行编译的程序中特别有用。

```
#line 500 "MyFile"
#error MyError // 第 500 行的 MyError
```

## 区域指令

最后两个指令是 `#region` 和 `#endregion`。它们划定了一个代码段，可以使用 Visual Studio 的大纲功能展开或折叠该代码段。

```
#region MyRegion
#endregion
```

与条件指令一样，区域可以嵌套任意多层。

```
#region MyRegion
 #region MySubRegion
 #endregion
#endregion
```

