# 附录 ■ F# 简明语言指南

## 类型定义与对象

### 联合类型：第 3 章和第 6 章

### 构造类类型：第 6 章

```fsharp
type UnionType =
| TagA of type * ... * type
| TagB of type * ... * type
```

### 记录类型：第 3 章和第 6 章

```fsharp
type Record =
{ Field1: type
  Field2: type }
```

### 对象接口类型：第 6 章

```fsharp
type IObject =
  interface ISimpleObject
  abstract Prop1 : type
  abstract Meth2 : type -> type
```

### 对象表达式：第 6 章

```fsharp
{ new IObject with
    member x.Prop1 = expr
    member x.Meth1 args = expr }

{ new Object() with
    member x.Prop1 = expr
    interface IObject with
      member x.Meth1 args = expr
    interface IWidget with
      member x.Meth1 args = expr }
```

### 一些特殊成员

```fsharp
member x.Prop
  with get() = expr
  and set v = expr

member x.Item
  with get idx = expr
  and set idx v = expr

static member (+) (x,y) = expr   // 运算符
```

### 实现继承

```fsharp
type ObjectType(args) as x =
  inherit BaseType(expr) as base
```

### 成员的命名实参和可选实参

```fsharp
member obj.Method(?optArgA)   // 声明可选实参
new Object(x=expr, y=expr)    // 使用命名实参调用
obj.Method(optArgA=expr, PropB=expr)   // 使用可选实参和属性调用
```

---

## 命名空间和模块

### 命名空间：第 7 章

### 文件即模块：第 7 章

```fsharp
namespace Org.Product.Feature

module Org.Product.Feature.Module

type TypeOne =
    ...

module ModuleTwo =
    ...
```

---

## 序列表达式和工作流

### 序列表达式和工作流：参见第 3、9 和 13 章

```fsharp
[ comp-expr ]          // 生成的列表
[| comp-expr |]        // 生成的数组
seq { comp-expr }      // 生成的序列
async { comp-expr }    // 异步工作流
ident { comp-expr }    // 任意工作流
```

### 工作流语法

```fsharp
let! pat = expr        // 执行并绑定计算
let pat = expr         // 执行并绑定表达式
do! expr               // 执行计算
do expr                // 执行表达式
if expr then comp-expr else comp-expr   // 条件工作流
if expr then comp-expr                   // 条件工作流
while expr do comp-expr                  // 重复工作流
for pat in expr do comp-expr             // 枚举循环
try comp-expr with pat -> expr           // 带捕获的工作流
try comp-expr finally expr               // 带补偿的工作流
use pat = expr in comp-expr              // 带自动释放的工作流
return expr                              // 返回表达式
return! expr                             // 返回计算
yield expr                               // 生成表达式（仅用于序列）
yield! expr                              // 生成序列（仅用于序列）
```

---

