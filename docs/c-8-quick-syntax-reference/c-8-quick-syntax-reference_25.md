# 预处理器

C# 包含一组主要用于条件编译的预处理器指令。虽然 C# 编译器不像 C 和 C++ 编译器那样有单独的预处理器，但此处显示的指令会像存在预处理器一样被处理。也就是说，它们看起来是在实际编译发生之前被处理的。

| 指令 | 描述 |
| --- | --- |
| `#if` `#elif` `#else` `#endif` | 如果 否则如果 否则 结束如果 |
| `#define` `#undef` | 符号定义 符号取消定义 |
| `#error` `#warning` `#line` | 生成错误 生成警告 设置行号 |
| `#region` `#endregion` | 标记区域开始 标记区域结束 |



## 预处理器语法

预处理器指令很容易与普通编程代码区分开来，因为它们以井号（`#`）开头。它们必须始终独占一行，不能与其他内容（单行注释除外）混在一起。井号前后可以包含可选的空白字符。

```
#line 1 // 设置行号
```

### 条件编译符号

条件编译符号通过 `#define` 指令后跟符号名称来创建。当一个符号被定义后，任何使用该条件的条件表达式都将被评估为 `true`。该符号仅在当前源文件中有效，且从符号被创建的那一行开始生效。

```
#define MySymbol
```

`#undef`（取消定义）指令可以禁用一个先前定义的符号。

```
#undef MySymbol
```

#### 条件编译

`#if` 和 `#endif` 指令用于指定一段代码，该代码段将根据给定条件被包含或排除。大多数情况下，这个条件会是一个条件编译符号。

```
#if MySymbol
// ...
#endif
```

就像 C# 的 `if` 语句一样，`#if` 指令可以包含任意数量的 `#elif`（`else if`）指令和一个最终的 `#else` 指令。条件指令也可以嵌套在另一个条件段内。在较长的条件语句中，最好在 `#endif` 指令后添加注释，以便于追踪它们对应的是哪个 `#if` 指令。

```
#if Professional
// ...
#elif Advanced || Enterprise
// ...
#else
#if Debug
// ...
#endif // Debug
#endif // Professional
```

#### 诊断指令

有两个诊断指令：`#error` 和 `#warning`。`#error` 指令用于通过生成编译错误来中止编译。该指令可以选择性地接受一个参数来提供错误描述。

```
#if Professional && Enterprise
#error 构建不能同时是 Professional 和 Enterprise
#endif
```

与错误类似，`#warning` 指令会生成一条编译警告消息。该指令不会停止编译。

```
#if !Professional && !Enterprise
#warning 构建应为 Professional 或 Enterprise
#endif
```

#### 行号指令

另一个影响编译器输出的指令是 `#line`。该指令用于更改编译期间发生错误或警告时显示的行号，并可选择性地更改源文件名。这在某些程序将源文件合并成中间文件再进行编译时特别有用。

```
#line 500 "MyFile"
#error MyError // 第 500 行的 MyError
```

#### 区域指令

最后两个指令是 `#region` 和 `#endregion`。它们界定了一段代码区域，可以使用 Visual Studio 的折叠功能展开或折叠该区域。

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

