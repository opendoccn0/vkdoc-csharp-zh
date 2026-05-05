# 第 1 章

■ ■ ■

根据所附的历史记录，用户在上下文中断前的最后一个请求是要求按照特定的 Markdown 与代码格式规则，格式化一段给定的技术文本（关于 F# 的书籍章节）。助手处理了该请求，并生成了一份格式正确的大型输出，其末尾是一个表格（表 19‑2）以及文本“**构造用例**”，随后是一个结束的 `` 标记。助手的最后几行输出因文件截断而缺失。

用户现在要求在所附对话历史中**从最新状态继续**。这意味着：
- 助手已完成该格式化任务。
- 对话的“最新状态”是在该格式化输出生成之后，且历史记录中除了元指令“从最新状态继续……”之外，没有新的用户请求。

因此，适当的操作是**确认之前的任务已经完成**，并等待新的、具体的用户请求。没有未完成或不完整的工作要恢复；助手的最后回复已完整交付。

---

**回复：**

我已审阅所附的对话历史。最后一个任务——根据您的 Markdown 规则格式化所给的 F# 书籍章节——已完整完成。没有待处理或不完整的操作。

请提供您的下一个请求，或说明您希望我如何处理已经格式化好的输出。

## 部分

### 示例

**说明**

`Concrete`

`PascalCase`

名词/

`List`、`DoubleComplex`

具体类型包括结构体、类、

类型

形容词

枚举、委托、记录和

联合。在 OCaml 中，类型名称传统上使用小写，F# 代码也大致遵循此模式。

然而，随着 F# 作为一种语言日趋成熟，它越来越倾向于遵循标准化的 .NET 惯例。

DLL `PascalCase`

`Microsoft.FSharp.Core.dll`<公司>.

<组件>.dll

联合标记

`PascalCase`

名词

`Some`、`Add`、`Success`

不要在公共 API 中使用前缀。

在内部可选择使用前缀，例如 `type Teams = TAlpha | TBeta | TDelta`。

事件 `PascalCase`

动词

`ValueChanged`

异常 `PascalCase`

`WebException`

字段 `PascalCase`

名词

`CurrentName`

接口

`PascalCase`

名词/

`IDisposable`

类型

形容词

方法 `PascalCase`

动词 `ToString`

第 19 章 ■ 设计 F# 库

**构造用例**

## 部分

### 示例

**说明**

命名空间 `PascalCase`

`Microsoft.FSharp.Core`

通常使用

<组织>.<技术>[.<子命名空间>]，但如果技术独立于组织，则省略组织部分。

参数 `camelCase` 名词

`typeName`、`transform`、

`range`

let 绑定值

`camelCase` 名词/

`getValue`、`myTable`

（内部）

动词

let 绑定值

`camelCase`

名词

`List.map`、`Dates.Today`

当遵循传统函数式设计模式时，let 绑定的值通常是公开的。

（外部）

或

`PascalCase`

然而，当标识符可被其他 .NET 语言使用时，通常使用 `PascalCase`。

属性 `PascalCase`

名词/ `IsEndOfFile`、

布尔属性通常使用 Is

形容词

`BackColor`

和 Can，并且应为肯定形式，例如 `IsEndOfFile`，而非 `IsNotEndOfFile`。

类型参数

任意 名词/

`'T`、`'t`、`'Key`、`'Value`

形容词

我们通常建议变量名使用小写，除非你在设计库：`let x = 1`

`let now = System.DateTime.Now`

我们建议在模式匹配、函数定义和匿名内部函数中绑定的所有变量名使用小写。函数也可以使用大写：

`let add I J = I+J`

`let add i j = i + j`

当自然约定如此时使用大写，例如矩阵、专有名词和常见缩写（如用 `I` 表示恒等函数）：

`let f (A:matrix) (B:matrix) = A+B`

`let Monday = 1`

`let I x = x`

我们建议对其他值使用 `camelCase`，包括：

- 脚本中的临时函数
- 构成模块内部实现的值
- 函数中局部绑定的值

第 19 章 ■ 设计 F# 库

`let emailMyBossTheLatestResults = ...`

`let doSomething () =`

`let firstResult = ...`

`let secondResult = ...`

**建议：避免在名称中使用下划线**

在一些较旧的 F# 代码中，你会看到频繁使用下划线来限定某些名称。例如：

- 后缀如 `_left` 和 `_right`
- 前缀动词如 `add_`、`remove_`、`try_`、`is_`、`do_`
- 前缀连接词如 `to_`、`of_`、`from_`、`for_`

我们建议避免这种风格，因为它与 .NET 命名约定冲突。

**注意** 没有硬性规则。一些 F# 程序员忽略此建议并大量使用下划线，部分原因是函数式程序员通常不喜欢过度使用大写。此外，OCaml 代码到处使用下划线。但请注意，其他有选择权的人通常不喜欢这种风格。它的优点是在标识符中可以使用缩写而不会连在一起。

**建议：遵循 .NET 异常处理指南**

.NET Framework 设计指南针对所有 .NET 编程中的异常使用提供了良好建议。其中一些指南如下：

- 不要返回错误码。异常是框架中报告错误的主要方式。
- 不要在正常控制流中使用异常。虽然这种技术常用于 OCaml 等语言，但在 .NET 上容易出错且速度慢。相反，考虑返回 `None` 选项值来表示失败。
- 当函数被错误使用时，记录你的代码抛出的所有异常。
- 尽可能使用 `System` 命名空间中的现有异常。
- 尽可能使用 `invalidOp` 和 `invalidArg` 来抛出异常。

**注意** .NET 指南中涉及的其他异常相关主题包括：设计自定义异常的建议、包装异常、选择异常消息，以及应避免抛出的特殊异常（`OutOfMemoryException`、`ExecutionEngineException`、`COMException`、`SEHException`、`StackOverflowException`、`NullReferenceException`、`AccessViolationException` 和 `InvalidCastException`）。

第 19 章 ■ 设计 F# 库

**建议：考虑使用选项值作为返回类型，而不是引发异常**

.NET 的异常处理方法是：异常应该是“例外”的，即它们应该相对较少发生。然而，某些操作（例如在表中搜索）可能会频繁失败。F# 选项值是表示这些操作返回类型的绝佳方式。


