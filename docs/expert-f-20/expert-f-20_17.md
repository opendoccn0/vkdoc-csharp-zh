# 第 19 章 ■ 设计 F#库

■ **注意** 在 API 中随意使用庞大且易变的可区分联合，会促使人们针对这些可区分联合的值进行模式匹配。这对于不会发生变化的可区分联合是合适的。然而，如果不加区分地公开可区分联合，你可能会发现，在不破坏用户代码的前提下对库进行版本升级变得非常困难。

## 建议：使用对象接口类型，而不是函数元组或函数记录

在第 5 章中，你看到了一些显式表示操作字典的方法，例如使用函数元组或函数记录。总的来说，我们建议为此目的使用对象接口类型，因为与实现它们相关的语法通常更便捷。

## 建议：理解在函数式编程 API 中何时使用柯里化

*柯里化*是指函数以迭代形式接受参数时的名称——即函数可以被部分应用。例如，下面的函数是柯里化的：

```
let f x y z = x + y + z
```

而下面这个不是：

```
let f (x,y,z) = x + y + z
```

以下是我们关于何时使用柯里化、何时不使用的一些指导原则：

* 在快速原型设计和脚本编写中可以自由使用柯里化。在这些场景中，节省击键次数非常有用。
* 当函数的部分应用很可能产生一个有用的残差函数时，使用柯里化（参见第 3 章）。
* 当函数的部分应用是进行有益预计算所必需时，使用柯里化（参见第 8 章）。
* 在普通的 .NET API 或供其他 .NET 语言使用的 API 中，避免使用柯里化。

使用柯里化时，应将参数按从变化最少到变化最多的顺序排列。这样做能使函数的部分应用更有用，并产生更紧凑的代码。例如，`List.map` 是柯里化的，且函数参数放在第一位，因为一个典型程序通常会对少数几个已知的函数值应用 `List.map`，但却会针对许多不同的具体列表值进行应用。类似地，你在第 8 章和第 9 章中看到，如何使用递归函数遍历树形结构。这些遍历通常带有一个环境。环境变化相对较少——仅当你遍历绑定变量的结构的子树时才会变化。为此，环境作为第一个参数。

当你使用柯里化时，要考虑管道操作符的重要性；例如，将函数参数放在第一位，对象参数放在最后。

F# 也对 let 绑定的二元运算符和组合子使用柯里化：

```
let divmod n m = ...
let map f x = ...
let fold f z x = ...
```

但是，关于如何将运算符定义为类型中的静态成员（这些成员不是柯里化的），请参见第 6 章和第 8 章。

## 建议：对返回值、参数和中间值使用元组

下面是在返回类型中使用元组的示例：

```
val divmod : int -> int -> int * int
```

## 一些推荐的编码惯用法

本节讨论少量针对实现代码编写的建议，而非库设计。我们没有给出太多关于格式化的建议，因为对于使用 `#light` 缩进感知的代码来说，格式化代码相对简单。我们确实会给出本书早期读者曾询问过的几条格式化建议。

### 建议：使用标准运算符

以下运算符定义在 F# 标准库中，应尽可能使用它们，而不是定义等价的替代品。使用这些运算符往往能让代码更易于阅读，因此我们强烈推荐这样做。之所以明确列出，是因为其他与 F# 类似的语言并不支持所有这些运算符，因此有些 F# 程序员可能并不知道这些运算符的存在：

- `f >> g` -- 正向组合
- `g << f` -- 反向组合
- `x |> f` -- 正向管道
- `f <| x` -- 反向管道
- `x |> ignore` -- 丢弃一个值
- `x + y` -- 重载的加法（包括字符串拼接）
- `x - y` -- 重载的减法
- `x * y` -- 重载的乘法



## 运算符

`x / y` -- 重载除法

`x % y` -- 重载取模

`x <<< y` -- 按位左移

`x >>> y` -- 按位右移

`x ||| y` -- 按位左移（也用于处理枚举标志）

`x &&& y` -- 按位右移（也用于处理枚举标志） `x ^^^ y` -- 按位左移（也用于处理枚举标志）

`x && y` -- 惰性/短路“与”

`x || y` -- 惰性/短路“或”

## 第 19 章：设计 F# 库

### 建议：将管道运算符 `|>` 置于行首

人们经常询问如何格式化管道。我们推荐如下风格：

```
let methods =
    System.AppDomain.CurrentDomain.GetAssemblies
    |> List.ofArray
    |> List.map (fun assem -> assem.GetTypes())
    |> Array.concat
```

### 建议：使用 `member` 语法格式化对象表达式

人们经常询问如何格式化对象表达式。我们推荐如下风格：

```
let thePlayers =
    { new Organization() with
        member x.Chief = "Peter Quince"
        member x.Underlings =
            [ "Francis Flute"; "Robin Starveling";
              "Tom Snout"; "Snug"; "Nick Bottom"]
      interface IDisposable with
        member x.Dispose() = () }
```

**注意：** 第 18 章和第 19 章中关于 F# 设计和工程问题的讨论必然是有限的。我们尤其没有涉及面向方面编程、设计和建模方法、软件质量保证或软件度量等主题，这些均超出了本书的范围。

## 小结

本章涵盖了一些你在设计 F# 库时可能应用的规则，尤其是考虑了 .NET 的习惯用法和传统。此外，还探讨了函数式编程设计方法论的一些要素，该方法论提供了许多重要而深刻的见解。最后，我们给出了一些在设计 .NET 和 F# 库时的具体建议。

至此，我们的 F# 之旅告一段落。希望您能长期高效地使用这门语言进行编程。

## 附录：F# 语言简明指南

本附录以紧凑形式描述了 F# 语言的基本构造。完整的 F# 语言指南可在 F# 网站上的《F# 语言规范》中找到。

## 注释与特性

*注释（第 2 章）*

*附加特性（第 9 章）*

```
// comment

[<Obsolete("Deprecated at 1.2")>]
type Type =
    (* comment *)
    ...

[<Conditional("DEBUG")>]
/// XML doc comment
let Function(x) =
    let x = 1

[<assembly: Note("argument")>]
do ()
```

## 基本类型与字面量

*基本类型与字面量（第 3 章）*

*基本类型缩写*

```
sbyte = System.SByte 76y
byte = System.Byte 76uy
int8 = sbyte
int16 = System.Int16 76s
uint8 = byte
uint16 = System.UInt16 76us
int = int32
int32 = System.Int32 76
float32 = single
uint32 = System.UInt32 76u
float = double
int64 = System.Int64 76L
uint64 = System.UInt64 76UL
string = System.String "abc", @"c:\etc"
single = System.Single 3.14f
double = System.Double 3.14, 3.2e5
char = System.Char '7'
nativeint = System.IntPtr 76n
unativeint = System.UIntPtr 76un
bool = System.Boolean true, false
unit = Microsoft.FSharp.Core.Unit ()
```

## 类型

*类型（第 3 章与第 5 章）*

- `ident` -- 具名类型
- `ident<type, ..., type>` -- 类型实例化
- `type * ... * type` -- 元组类型
- `type[]` -- 数组类型
- `#type` -- 灵活类型（接受任意子类型）
- `'ident` -- 变量类型
- `type -> type` -- 函数类型

类型实例化可采用后缀形式：`int list`

## 模式与匹配

*模式（第 3 章与第 9 章）*

*匹配（第 3 章）*

- `_` -- 通配符模式
- `literal` -- 常量模式
- `ident` -- 变量模式
- `(pat, ..., pat)` -- 元组模式
- `[pat; ...; pat]` -- 列表模式
- `[| pat; ...; pat |]` -- 数组模式
- `{ id=pat; ...; id=pat }` -- 记录模式
- `id(pat, ..., pat)` -- 联合用例模式
- `pat | pat` -- “或”模式
- `pat & pat` -- “两者”模式
- `pat as id` -- 命名模式
- `:? type` -- 类型测试模式
- `:? type as id` -- 类型转换模式
- `null` -- 空模式

*活动模式（第 9 章）*

```
let (| Tag1 | Tag2 |) inp = ...
let (| Tag1 |_|) inp = ...
```

注意：匹配规则中可以使用 `| pat when expr -> expr`



