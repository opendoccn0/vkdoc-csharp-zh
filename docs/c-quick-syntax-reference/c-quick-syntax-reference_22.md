# 枚举

摘要

枚举是一种特殊的值类型，由一组命名常量列表组成。要创建一个枚举，需要使用 `enum` 关键字，后跟名称和一个代码块，其中包含一个逗号分隔的常量元素列表。

```
enum State { Run, Wait, Stop, Offline };
```

此枚举类型可用于创建能够持有这些常量的变量。要为枚举变量赋值，可以从枚举中访问元素，就像它们是类的静态成员一样。

```
State s = State.Run;
```

## 枚举示例

switch 语句提供了一个很好的示例，说明枚举何时有用。与使用普通常量相比，枚举的优势在于允许程序员明确指定允许哪些常量值。这提供了编译时类型安全性，并且 IntelliSense 也使这些值更容易记忆。

```
switch (s)
{
  case State.Run:     break;
  case State.Wait:    break;
  case State.Stop:    break;
  case State.Offline: break;
}
```

## 枚举常量值

通常无需知道常量所代表的实际常量值，但有时可能是必要的。默认情况下，第一个元素的值为 0，后续每个元素的值依次递增 1。

```
enum State
{
  Run,    // 0
  Wait,   // 1
  Stop,   // 2
  Offline // 3
};
```

可以通过为常量赋值来覆盖这些默认值。这些值可以是计算得出的，并且不必是唯一的。

```
enum State
{
  Run = 0, Wait = 3, Stop = 5, Offline = Stop + 5
};
```



### 枚举常量类型

常量元素的底层类型默认隐式指定为 `int`，但可以通过在枚举名称后加冒号并指定所需的整数类型来更改。

`enum MyEnum : byte {};`

### 枚举的访问级别与作用域

枚举的访问级别与类相同。默认情况下为内部访问，但也可以声明为公共访问。虽然枚举通常定义在顶层，但它们也可以包含在类中。在类中，枚举默认具有私有访问权限，并且可以设置为任一访问级别。

### 枚举方法

枚举常量可以强制转换为 `int` 类型，并且可以使用 `ToString` 方法获取其名称。大多数其他枚举方法可以在 `System.Enum` 类中找到。

```
static void Main()
{
  State s = State.Run;
  int i = (int)s;          // 0
  string t = s.ToString(); // Run
}
```

