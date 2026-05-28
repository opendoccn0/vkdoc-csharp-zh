# 二十、枚举类型

一个`枚举`是一种特殊的值类型，由一系列命名的常量组成。要创建一个，可以使用`enum`关键字，后跟一个名称和一个代码块，该代码块包含一个以逗号分隔的常量元素列表。

```cs
enum State { Running, Waiting, Stopped };
```

此枚举类型可用于创建保存这些常量的变量。为了给`enum`变量赋值，从`enum`访问元素，就好像它们是一个类的静态成员一样。

```cs
State state = State.Running;
```

## 枚举示例

`switch`语句提供了一个枚举何时有用的好例子。与使用普通常量相比，枚举的优点是允许程序员清楚地指定允许哪些常量值。这提供了编译时类型安全，并且 IntelliSense 还使这些值更容易记住。

```cs
switch (state)
{
  case State.Running: break;
  case State.Waiting: break;
  case State.Stopped: break;
}
```

## 枚举常量值

通常不需要知道`enum`常量所代表的实际常量值，但有时这很有用。默认情况下，第一个元素的值为`0`，每个后续元素的值都要高一个。

```cs
enum State
{
  Running, // 0
  Waiting, // 1
  Stopped  // 2
};
```

这些默认值可以通过给常量赋值来覆盖。这些值可以通过表达式计算得出，并且不必是唯一的。

```cs
enum State
{
  Running = 0, Waiting = 3, Stopped = Waiting + 1
};
```

## 枚举常量类型

常量元素的底层类型被隐式地指定为`int`，但是这可以通过在枚举名称后使用一个冒号，后跟所需的整数类型来更改。

```cs
enum MyEnum : byte {};
```

## 枚举访问级别和范围

枚举的访问级别与类的访问级别相同。默认情况下，它们是内部的，但也可以声明为公共的。虽然枚举通常是在顶层定义的，但是它们也可以包含在一个类中。在类中，默认情况下他们拥有私有访问权限，并且可以设置为任何一种访问级别。

## 枚举方法

一个枚举常量可以被转换成一个`int`并且`ToString`方法可以用来获得它的名字。

```cs
static void Main()
{
  State state = State.Run;
  int i = (int)state; // 0
  string t = state.ToString(); // "Run"
}
```

在`System.Enum`类中有几个枚举方法可用，比如`GetNames()`获得包含`enum`常量名称的数组。注意，这个方法将一个类型对象(`System.Type`)作为它的参数，它是使用`typeof`操作符检索的。

```cs
enum Colors { Red, Green };
static void Main()
{
  foreach (string name in System.Enum.GetNames(typeof(Colors)))
  {
    System.Console.Write(name); // "RedGreen"
  }
}
```