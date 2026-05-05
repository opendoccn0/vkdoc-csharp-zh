# 14. 静态

`static`关键字可用于声明无需创建类实例即可访问的字段和方法。静态（类）成员只存在一份副本，属于类本身；而实例（非静态）成员则为每个新对象创建新的副本。这意味着静态方法不能使用实例成员，因为这些方法不属于某个实例。另一方面，实例方法可以同时使用静态成员和实例成员。

```
class MyCircle
{
// 实例变量（每个对象一份）
public float r = 10F;
// 静态/类变量（仅有一份实例）
public static float pi = 3.14F;
// 实例方法
public float GetArea()
{
return ComputeArea(r);
}
// 静态/类方法
public static float ComputeArea(float a)
{
return pi*a*a;
}
}
```

## 访问静态成员

要从类外部访问静态成员，需要使用类名后跟点运算符。该运算符与用于访问实例成员的运算符相同，但要访问实例成员，需要对象引用。不能使用对象引用来访问静态成员。

```
class MyApp
{
static void Main()
{
float f = MyCircle.ComputeArea(MyCircle.pi);
}
}
```

## 静态方法

静态成员的优点在于，其他类无需创建类的实例即可使用它们。因此，当只需要变量的单个实例时，应将字段声明为`static`。如果方法执行独立于任何实例变量的通用功能，则应将其声明为`static`。`System.Math`类就是一个很好的例子，它提供了大量的数学方法。该类仅包含静态成员和常量。

```
static void Main()
{
double pi = System.Math.PI;
}
```

## 静态字段

静态字段的优点是它们在应用程序的整个生命周期中持续存在。因此，静态变量可用于记录方法被调用的次数等。

```
static int count = 0;
public static void Dummy()
{
count++;
}
```

静态字段的默认值只会在首次使用前设置一次。

## 静态类

如果一个类只包含静态成员和常量字段，它也可以被标记为`static`。静态类不能被继承或实例化为对象。尝试这样做会导致编译时错误。

```
static class MyCircle {}
```

## 静态构造函数

静态构造函数可以执行初始化类所需的任何操作。通常，这些操作涉及初始化那些在声明时无法初始化的静态字段。如果它们的初始化需要多行代码或其他逻辑，则可能需要这样做。

```
class MyClass
{
static int[] array = new int[5];
static MyClass()
{
for(int i = 0; i < array.Length; i++)
array[i] = i;
}
}
```

与常规实例构造函数不同，静态构造函数只会运行一次。这会在创建类的实例或引用类的静态成员时自动发生。静态构造函数不能被直接调用，也不会被继承。如果静态字段也有初始化器，这些初始值将在静态构造函数运行之前被赋值。

## 静态局部函数

局部函数会自动捕获其封闭作用域的上下文，使其能够引用自身之外的成员，例如父方法中的局部变量。

```
string GetName()
{
string name = "John";
return LocalFunc();
string LocalFunc() { return name; }
}
```

从 C# 8.0 开始，可以将`static`修饰符应用于局部函数以禁用此行为。编译器随后将确保静态局部函数不引用其自身作用域之外的任何成员。以这种方式限制访问有助于简化调试，因为您将知道局部函数不会修改任何外部变量。

```
string GetName()
{
string name = "John";
return LocalFunc(name);
static string LocalFunc(string s) { return s; }
}
```

## 扩展方法

C# 3.0 中引入的一个功能是扩展方法，它提供了一种看似向现有类添加新实例方法（在其定义之外）的方式。扩展方法必须在静态类中定义为`static`，并且使用关键字`this`作为第一个参数来指定要扩展的类。

```
static class MyExtensions
{
// 扩展方法
public static int ToInt(this string s) {
return Int32.Parse(s);
}
}
```

扩展方法可以对其第一个参数类型的对象（本例中为`string`）进行调用，就像它是该类的实例方法一样。无需引用静态类。

```
class MyApp
{
static void Main() {
string s = "10";
int i = s.ToInt();
}
}
```

由于扩展方法具有对象引用，因此它可以使用其所扩展类的实例成员。但是，它不能使用因访问级别而无法访问的任何类的成员。扩展方法的优点在于，它使您能够向类“添加”方法，而无需修改或派生原始类型。

