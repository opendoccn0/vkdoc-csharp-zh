# 23. 自定义转换

本章介绍如何为对象定义自定义类型转换。如下例所示，创建了一个名为 `MyNum` 的类，其中包含一个 `int` 字段和一个构造函数。通过自定义类型转换，可以允许将 `int` 隐式转换为该类的对象。

```
class MyNum
{
public int val;
public MyNum(int i) { val = i; }
}
```

## 隐式转换方法

为了实现这一点，需要向该类添加一个隐式转换方法。该方法的签名看起来与用于一元运算符重载的签名类似。它必须声明为 `public static`，并包含 `operator` 关键字。但是，不使用运算符符号，而是指定返回类型，即转换的目标类型。单个参数将保存要转换的值。还包含了 `implicit` 关键字，它指定该方法用于执行隐式转换。

```
public static implicit operator MyNum(int a)
{
return new MyNum(a);
}
```

有了这个方法，`int` 就可以隐式转换为 `MyNum` 对象。

```
MyNum a = 5; // 隐式转换
```

可以添加另一个转换方法来处理相反方向的转换，即从 `MyNum` 对象转换为 `int`。

```
public static implicit operator int(MyNum a)
{
return a.val;
}
```

## 显式转换方法

为了防止编译器进行可能意外的对象类型转换，可以将转换方法声明为 `explicit` 而不是 `implicit`。

```
public static explicit operator int(MyNum a)
{
return a.val;
}
```

`explicit` 关键字意味着程序员必须指定显式强制转换才能调用类型转换方法。特别是，如果转换结果会导致信息丢失，或者转换方法可能引发异常，则应使用显式转换方法。

```
MyNum a = 5;
int i = (int)a; // 显式转换
```

