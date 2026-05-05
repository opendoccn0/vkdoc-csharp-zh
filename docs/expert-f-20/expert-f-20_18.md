# 附录 ■ F# 简明语言指南

## 函数、组合与管道

*函数值（第 3 章）*

*应用与管道（第 3 章）*

`fun pat ... pat -> expr` 函数

`f x` 应用

`x |> g` 正向管道

`function` 匹配

`f >> g` 函数组合

```
function
| pat -> expr
...
| pat -> expr
```

## 绑定与控制流

*控制流（第 3 章和第 4 章）*

*绑定与作用域（第 3 章）*

`expr` 顺序执行

`let pat = expr` 值绑定

`expr`

`expr`

`do expr` 顺序执行

`let id args = expr` 函数绑定

`expr`

`expr`

`for id = expr to expr do` 简单循环

`let rec id args = expr` 递归绑定

`expr`

`expr`

`for pat in expr do` 序列循环

`use pat = expr` 自动释放绑定

`expr`

`expr`

`while expr do` while 循环

`expr`

### 无缩进的语法形式

`let pat = expr in expr`

`while expr do expr done`

`for pat in expr do expr done`

`expr ; expr`

`do expr in expr`

## 异常

*异常处理*

***一些异常（第 4 章）***

`try` 处理

`Microsoft.FSharp.Core.FailureException`

`expr`

`with`

`| pat -> expr`

`| pat -> expr`

`try` 补偿

`finally`

`expr`

***引发异常（常见形式）***

`raise expr` 抛出异常

`failwith expr` 抛出 FailureException

`use id = expr` 自动释放

*捕获与重新抛出*

```
try expr
with
| :? ThreadAbortException ->
    printfn "thrown!"
    rethrow ()
```

## 元组、数组、列表与集合

*元组（第 3 章）*

*数组（第 4 章）*

`( expr, ..., expr )` 元组

`[| expr; ...; expr |]` 数组字面量

`fst expr` 获取对中的第一个元素

`[| expr .. expr |]` 范围数组

`snd expr` 获取对中的第二个元素

`[| comp-expr |]` 生成数组

`Array.create size expr` 创建数组

`Array.init size expr` 初始化数组

`arr.[ expr ]` 查找

*F# 列表（第 3 章）*

`arr.[ expr ] <- expr` 赋值

`arr.[ expr .. expr ]` 切片

`[ expr; ...; expr ]` 列表

`arr.[ expr .. ]` 右切片

`[ expr .. expr ]` 范围列表

`arr.[ .. expr ]` 左切片

`[ comp-expr ]` 生成列表

`expr :: expr` 列表构造（cons）

多维运算符请参见第 4 章。

`expr @ expr` 列表追加

*F# 选项（第 3 章）*

*其他集合类型*

`None` 无值

`System.Collections.Generic.Dictionary`

`Some(expr)` 有值

`System.Collections.Generic.List`

`System.Collections.Generic.SortedList`

`System.Collections.Generic.SortedDictionary`

`System.Collections.Generic.Stack`

`System.Collections.Generic.Queue`

`Microsoft.FSharp.Collections.Set`

`Microsoft.FSharp.Collections.Map`

## 运算符

*重载算术运算（第 3 章）*

*重载位运算（第 3 章）*

`x + y` 加法

`x >>> y` 右移

`x - y` 减法

`x <<< y` 左移

`x * y` 乘法

`x &&& y` 按位逻辑与

`x / y` 除法

`x ||| y` 按位逻辑或

`x % y` 取余/取模

`x ^^^ y` 按位异或

`-x` 一元取负

`~~~ x` 按位逻辑非

*重载数学运算*

`abs`, `acos`, `atan`, `atan2`,

`ceil`, `cos`, `cosh`, `exp`,

`floor`, `log`, `log10`, `pow`,

`pown`, `sqrt`, `sin`, `sinh`,

`tan`, `tanh`

*泛型比较与哈希*

`hash x` 泛型哈希

`x = y` 泛型相等

`x <> y` 泛型不等

`compare x y` 泛型比较

`x >= y`, `x <= y`,

`x > y`, `x < y`,

`min x y`, `max x y`

注意：记录、元组、数组和联合会自动实现结构相等性和哈希（参见第 5 章和第 8 章）。

*重载转换运算符*

`byte`, `sbyte`, `int16`, `uint16`,

`int`, `int32`, `uint32`, `int64`,

`uint64`, `float32`, `float`, `single`,

`double`, `nativeint`,

`unativeint`

*可变局部变量（第 4 章）*

`let mutable var = expr` 声明

`var` 读取

`var <- expr` 更新

*索引查找（第 4 章）*

`expr.[ idx ]` 查找

`expr.[ idx ] <- expr` 赋值

`expr.[ idx .. idx ]` 切片

`expr.[ idx .. ]` 右切片

`expr.[ .. idx ]` 左切片

多维运算符请参见第 4 章

*可变引用单元格（第 4 章）*

`ref expr` 分配

`!expr` 读取

`expr.Value` 读取

`expr := expr` 赋值

*对象相关运算符与类型*

`type obj = System.Object`

`box(x)` 转换为 `obj` 类型

*布尔值*

`not expr` 布尔非

`expr && expr` 布尔“与”


