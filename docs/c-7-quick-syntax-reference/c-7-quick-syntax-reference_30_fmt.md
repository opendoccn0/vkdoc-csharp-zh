# 常量

在 C# 中，可以通过在数据类型前添加 `const` 关键字来使变量成为编译时常量。此修饰符意味着该变量不能被更改，因此必须在声明的同时为其赋值。任何尝试为常量赋新值的行为都会导致编译时错误。

## 局部常量

局部常量必须在声明的同时进行初始化。

```csharp
static void Main()
{
    const int a = 10; // 编译时常量
}
```

`const` 修饰符创建了一个编译时常量，因此编译器会将所有使用该常量的地方替换为其值。因此，所赋的值必须在编译时已知。因此，`const` 修饰符只能与简单类型以及 `enum` 和 `string` 类型一起使用。

## 常量字段

`const` 修饰符可以应用于字段，使该字段不可更改。

```csharp
class MyClass
{
    const int b = 5; // 编译时常量字段
}
```

常量字段不能有 `static` 修饰符。它们是隐式静态的，并且访问方式与静态字段相同。

```csharp
int a = MyClass.b;
```

## 只读

另一个与 `const` 类似的变量修饰符是 `readonly`，它用于创建运行时常量。此修饰符可应用于字段，与 `const` 一样，它使字段不可更改。

```csharp
class MyClass
{
    readonly int c = 3; // 运行时常量字段
}
```

由于 `readonly` 字段是在运行时赋值的，因此它可以被赋予一个直到运行时才知道的动态值。

```csharp
readonly int d = System.DateTime.Now.Hour;
```

与 `const` 不同，`readonly` 可以应用于任何数据类型。

```csharp
readonly int[] e = { 1, 2, 3 }; // 只读数组
```

此外，`readonly` 字段不仅可以在声明时初始化，还可以在构造函数中赋值。

```csharp
class MyClass
{
    readonly string s;
    public MyClass() { s = "Hello World"; }
}
```

从 C# 7.2 开始，`readonly` 修饰符不仅可以应用于字段，还可以应用于 `struct`。将 `struct` 声明为 `readonly` 将强制该结构体的成员不可变，要求所有字段和属性都变为 `readonly`。

```csharp
readonly struct MyStruct
{
    public readonly int myVar;
    public int myProperty { get; }
    public MyStruct(int var, int prop)
    {
        myVar = var;
        myProperty = prop;
    }
}
```

C# 7.2 的另一个新增功能是，当使用 `ref` 修饰符通过引用返回值类型时，可以将方法的返回值标记为 `readonly`。这将禁止调用者修改返回的值，前提是该返回值也被分配为 `readonly` 引用，而不仅仅是一个副本。

```csharp
class MyClass
{
    readonly static int i;
    static ref readonly int GetValue() { return ref i; }
    static void Main()
    {
        ref readonly int a = ref GetValue();
        a = 5; // 错误：只读变量
    }
}
```

## In 参数

与 `ref` 参数修饰符类似，C# 7.2 添加了 `in` 修饰符，它提供了将参数作为 `readonly` 引用传递的能力。方法中任何试图修改 `in` 参数（或如果是 `struct`，则修改其成员）的代码都会在编译时失败，因此该参数必须在方法调用之前初始化。

```csharp
class MyApp
{
    static void Test(in int num)
    {
        // num = 5; // 错误：只读参数
    }
    static void Main()
    {
        int i = 10;
        Test(i); // 通过只读引用传递
        Test(2); // 允许，会创建临时变量
    }
}
```

与 `ref` 修饰符一样，`in` 修饰符可以防止创建不必要的值类型副本。这对于性能优化很有用，尤其是在将大型 `struct` 对象传递给被多次调用的方法时。

## 常量使用指南

通常，如果变量不需要重新赋值，最好始终将它们声明为 `const` 或 `readonly`。这可以确保变量不会在程序中的任何地方被意外更改，从而有助于防止错误。同时，这也向其他开发者清晰地传达了某个变量不应被修改的意图。