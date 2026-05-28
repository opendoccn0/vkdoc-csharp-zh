# 22. 运算符重载

## 摘要

运算符重载允许重新定义运算符，并在其中一个或两个操作数属于某个特定类时使用。如果正确执行，这可以简化代码，并使自定义类型像简单类型一样易于使用。

### 运算符重载示例

本示例中有一个名为 `MyNum` 的类，它包含一个整数字段和一个用于设置该字段的构造函数。此外，还有一个静态的 `Add` 方法，用于将两个 `MyNum` 对象相加，并将结果作为一个新的 `MyNum` 对象返回。

```csharp
class MyNum
{
  public int val;
  public MyNum(int i) { val = i; }
  public static MyNum Add(MyNum a, MyNum b) {
    return new MyNum(a.val + b.val);
  }
}
```

两个 `MyNum` 实例可以使用 `Add` 方法进行相加。

```csharp
MyNum a = new MyNum(10), b = new MyNum(5);
MyNum c = MyNum.Add(a, b);
```

## 二元运算符重载

运算符重载的作用是简化这种语法，从而为类提供更直观的接口。要将 `Add` 方法转换为加法运算符的重载方法，只需将方法名称替换为 `operator` 关键字，后跟要重载的运算符即可。关键字与运算符之间的空格可以省略。请注意，要使运算符重载方法生效，它必须同时定义为 `public` 和 `static`。

```csharp
class MyNum
{
  public int val;
  public MyNum(int i) { val = i; }
  public static MyNum operator +(MyNum a, MyNum b)
  {
    return new MyNum(a.val + b.val);
  }
}
```

由于该类现在重载了加法运算符，因此可以使用此运算符来执行所需的计算。

```csharp
MyNum a = new MyNum(10), b = new MyNum(5);
MyNum c = a + b;
```

## 一元运算符重载

加法是一个二元运算符，因为它需要两个操作数。要重载一元运算符（例如自增运算符 `++`），则只需使用一个方法参数。

```csharp
public static MyNum operator ++(MyNum a)
{
  return new MyNum(a.val + 1);
}
```

请注意，这将同时重载自增运算符的后缀和前缀版本。

```csharp
MyNum a = new MyNum(10);
a++;
++a;
```

## 返回类型和参数

重载一元运算符时，返回类型和参数类型必须与包含该运算符的类型相同。另一方面，重载大多数二元运算符时，返回类型可以是除 `void` 之外的任何类型，并且只有一个参数必须与包含该运算符的类型相同。这意味着可以使用其他方法参数进一步重载二元运算符，例如允许将 `MyNum` 和 `int` 相加。

```csharp
public static MyNum operator +(MyNum a, int b)
{
  return new MyNum(a.val + b);
}
```

## 可重载的运算符

C# 允许重载几乎所有运算符，如下表所示。复合赋值运算符不能显式重载。相反，当它们对应的算术或位运算符被重载时，它们会被隐式重载。

| 二元运算符 | 一元运算符 | 不可重载 |
| --- | --- | --- |
| `+` `-` `*` `/` `%` (`+=` `-=` `*=` `/=` `%=`) `&` `\|` `^` `<<` `>>` (`&=` `\|=` `^=` `<<=` `>>=`) `==` `!=` `>` `<` `>=` `<=` | `+` `-` `!` `~` `++` `--` `true` `false` | `&&` `\|\|` `=` `.` `( )` `::` `?:` `new` `as` `is` `typeof` `checked` `unchecked` |

比较运算符以及 `true` 和 `false` 必须成对重载。例如，重载相等运算符意味着也必须重载不等运算符。

## true 和 false 运算符重载

请注意，在前面的表格中，`true` 和 `false` 被视为运算符。通过重载它们，该类的对象可以在需要将对象作为布尔类型求值的条件语句中使用。重载它们时，返回类型必须是 `bool`。

```csharp
class MyNum
{
  public int val;
  public MyNum(int i) { val = i; }
  public static bool operator true(MyNum a) {
    return (a.val != 0);
  }
  public static bool operator false(MyNum a) {
    return (a.val == 0);
  }
}

class MyClass
{
  static void Main() {
    MyNum a = new MyNum(10);
    if (a) System.Console.WriteLine("对象为真");
    else   System.Console.WriteLine("对象为假");
  }
}
```