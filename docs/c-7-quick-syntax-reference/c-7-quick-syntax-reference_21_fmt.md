# 20. 枚举

枚举是一种特殊的值类型，由一组命名常量组成。要创建一个枚举，使用 `enum` 关键字，后跟名称和一个包含逗号分隔的常量元素列表的代码块。

```csharp
enum State { Run, Wait, Stop };
```

此枚举类型可用于创建能够保存这些常量的变量。要为 `enum` 变量赋值，可以像访问类的静态成员一样从 `enum` 中访问元素。

```csharp
State s = State.Run;
```

## 枚举示例

`switch` 语句是枚举很有用的一个典型例子。与使用普通常量相比，枚举的优势在于允许程序员明确指定允许哪些常量值。这提供了编译时类型安全性，并且 IntelliSense 也使这些值更容易记忆。

```csharp
switch (s)
{
case State.Run:  break;
case State.Wait: break;
case State.Stop: break;
}
```

## 枚举常量值

通常无需知道 `enum` 常量所代表的实际常量值，但有时这也会很有用。默认情况下，第一个元素的值为 `0`，后续每个元素的值依次递增 1。

```csharp
enum State
{
Run,  // 0
Wait, // 1
Stop  // 2
};
```

可以通过为常量赋值来覆盖这些默认值。这些值可以通过表达式计算得出，并且不必是唯一的。

```csharp
enum State
{
Run = 0, Wait = 3, Stop = Wait + 1
};
```

## 枚举常量类型

常量元素的底层类型隐式指定为 `int`，但可以通过在枚举名称后使用冒号后跟所需的整数类型来更改。

```csharp
enum MyEnum : byte {};
```

## 枚举访问级别与作用域

枚举的访问级别与类相同。默认情况下为内部访问级别，但也可以声明为公共访问级别。虽然枚举通常在顶级定义，但它们也可以包含在类中。在类中，它们默认为私有访问级别，并且可以设置为任何访问级别。

## 枚举方法

枚举常量可以强制转换为 `int`，并且可以使用 `ToString` 方法获取其名称。

```csharp
static void Main()
{
State s = State.Run;
int i = (int)s; // 0
string t = s.ToString(); // Run
}
```

`System.Enum` 类中提供了几种枚举方法，例如 `GetNames()` 用于获取包含 `enum` 常量名称的数组。请注意，此方法接受一个类型对象（`System.Type`）作为参数，该对象通过 `typeof` 运算符获取。

```csharp
enum Colors { Red, Green };
static void Main()
{
foreach (string s in System.Enum.GetNames(typeof(Colors)))
{
System.Console.Write(s); // "RedGreen"
}
}
```