# 二十三、自定义转换

本章介绍如何为对象定义自定义类型转换。如下例所示，一个名为`Number`的类是用一个`int`属性和一个构造函数创建的。通过自定义类型转换，允许一个`int`被隐式转换成这个类的对象成为可能。

```cs
class Number
{
  public Number(int i) { Value = i; }
  public int Value { get; init; }
}
```

## 隐式转换方法

为此，需要向类中添加一个隐式转换方法。此方法的签名看起来类似于一元运算符重载所使用的签名。它必须声明为`public static`并包含`operator`关键字。但是，指定的不是运算符符号，而是返回类型，这是转换的目标类型。单个参数将保存要转换的值。还包含了`implicit`关键字，它指定该方法用于执行隐式转换。

```cs
public static implicit operator Number(int value)
{
  return new Number(value);
}
```

有了这个方法，一个`int`可以被隐式地转换成一个`Number`对象。

```cs
Number number = 5; // implicit conversion
```

可以添加另一个转换方法来处理相反方向的转换，从一个`Number`对象到一个`int`。

```cs
public static implicit operator int(Number number)
{
  return number.Value;
}
```

## 显式转换方法

为了防止编译器进行潜在的非预期的对象类型转换，可以将转换方法声明为`explicit`而不是`implicit`。

```cs
public static explicit operator int(Number number)
{
  return number.Value;
}
```

`explicit`关键字意味着程序员必须指定一个显式强制转换来调用类型转换方法。特别是，如果转换的结果导致信息丢失，或者如果转换方法可能引发异常，则应该使用显式转换方法。

```cs
Number number = 5;
int value = (int)number; // explicit conversion
```