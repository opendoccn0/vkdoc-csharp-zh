# 24. 常量

## 摘要

在 C# 中，可以通过在数据类型前添加 `const` 关键字来将变量变为编译时常量。此修饰符意味着该变量不能被更改，因此必须在声明它的同时为其赋值。任何尝试为常量赋新值的行为都将导致编译时错误。

## 局部常量

局部常量必须在声明的同时进行初始化。

```csharp
static void Main()
{
  const int a = 10; // 编译时常量
}
```

`const` 修饰符创建了一个编译时常量，因此编译器会将所有使用该常量的地方替换为其值。因此，赋给的值必须在编译时已知。因此，`const` 修饰符只能与简单类型以及枚举和字符串类型一起使用。

## 常量字段

`const` 修饰符可以用于字段和局部变量。与 C++ 不同，C# 不允许将方法参数设为常量。

```csharp
class MyClass
{
  const int b = 5; // 编译时常量字段
}
```

标记为 `const` 的字段的访问方式与静态字段相同。常量字段不能声明为 `static`。

```csharp
int a = MyClass.b;
```

### Readonly 关键字

另一个与 `const` 类似的变量修饰符是 `readonly`，它创建一个运行时常量。此修饰符只能应用于字段，与 `const` 一样，它使字段不可更改。

```csharp
class MyClass
{
  readonly int c = 3; // 运行时常量字段
}
```

然而，由于 `readonly` 字段是在运行时赋值的，因此它可以被赋予一个直到运行时才知道的动态值。

```csharp
readonly int d = System.DateTime.Now.Hour;
```

与 `const` 不同，`readonly` 可以应用于任何数据类型。

```csharp
readonly int[] e = { 1, 2, 3 };
```

此外，`readonly` 字段不仅可以在声明时初始化，还可以在构造函数中为其赋值。

```csharp
class MyClass
{
  readonly string s;
  public MyClass() { s = "Hello World"; }
}
```

## 常量指南

通常，如果变量不需要重新赋值，最好始终将它们声明为常量。这可以确保变量不会在程序中的任何地方被意外更改，从而有助于防止错误。