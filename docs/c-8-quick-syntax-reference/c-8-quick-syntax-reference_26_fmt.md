# 委托

`委托`是一种用于引用方法的类型。这使得方法可以被赋值给变量并作为参数传递。委托的声明指定了该委托类型的对象可以引用的方法签名。按照惯例，委托的命名规则是每个单词首字母大写，并在名称末尾加上 `Delegate`。

```
delegate void MyDelegate(string str);
```

与委托签名匹配的方法可以赋值给该类型的委托对象。

```
class MyClass
{
    static void Print(string s)
    {
        System.Console.WriteLine(s);
    }
    static void Main()
    {
        MyDelegate d = Print;
    }
}
```

这个委托对象的行为就像它本身是那个方法一样，无论它引用的是静态方法还是实例方法。对委托对象的方法调用将被转发给实际方法，任何返回值也会通过委托传递回来。

```
MyDelegate d = Print;
d("Hello"); // "Hello"
```

这里用于实例化委托的语法实际上是 C# 2.0 引入的简化写法。向后兼容的实例化委托方式是使用常规的引用类型初始化语法。

```
MyDelegate d = new MyDelegate(Print);
```

## 匿名方法

C# 2.0 还引入了匿名方法，它们可以赋值给委托对象。匿名方法通过使用 `delegate` 关键字，后跟方法参数列表和方法体来指定。这可以简化委托的实例化，因为无需为了实例化委托而单独定义一个方法。

```
MyDelegate f = delegate(string s)
{
    System.Console.WriteLine(s);
};
```

## Lambda 表达式

C# 3.0 更进一步，引入了 lambda 表达式。它们实现了与匿名方法相同的目标，但语法更简洁。Lambda 表达式写作一个参数列表，后跟 lambda 运算符（`=>`）和一个表达式。

```
delegate int MyDelegate(int i);
static void Main()
{
    // 匿名方法
    MyDelegate a = delegate(int x) { return x * x; };
    // Lambda 表达式
    MyDelegate b = (int x) => x * x;
    a(5); // 25
    b(5); // 25
}
```

Lambda 必须与委托的签名匹配。通常，编译器可以根据上下文确定参数的数据类型，因此无需指定。如果 lambda 只有一个输入参数，括号也可以省略。

```
MyDelegate c = x => x * x;
```

如果不需要输入参数，则必须指定一对空括号。

```
delegate void MyEmptyDelegate();
// ...
MyEmptyDelegate d = () =>
    System.Console.WriteLine("Hello");
```

只执行单个语句的 lambda 表达式称为*表达式 lambda*。Lambda 的表达式也可以用花括号括起来，以使其包含多个语句。这种形式称为*语句 lambda*。

```
MyDelegate e = (int x) => {
    int y = x * x;
    return y;
};
```

### 表达式体成员

当类成员仅由单个表达式组成时，Lambda 表达式提供了一种简写的替代方式来定义类成员。这被称为*表达式体定义*。考虑以下类。

```
class Person
{
    public string name { get; } = "John";
    public void PrintName() {
        System.Console.WriteLine(name);
    }
}
```

这些成员体可以重写为更易读的表达式体。

```
class Person
{
    public string name => "John";
    public void PrintName() =>
        System.Console.WriteLine(name);
}
```

支持将成员体实现为 lambda 表达式是在 C# 6.0 中为方法和 `get` 属性添加的。C# 7.0 将此允许的成员列表扩展到了构造函数、析构函数、`set` 属性和索引器。为了说明，这里有一个使用表达式体实现构造函数和同时具有 `set` 和 `get` 访问器的属性的例子。

```
class Person
{
    private string firstName;
    public string name
    {
        get => firstName;
        set => firstName = value;
    }
    public Person(string name) => this.name = name;
}
```

## 多播委托

委托对象可以引用多个方法。这样的对象称为多播委托，它所引用的方法包含在所谓的调用列表中。要向委托的调用列表中添加另一个方法，可以使用加法运算符或加法赋值运算符。

```
static void Hi()  { System.Console.Write("Hi"); }
static void Bye() { System.Console.Write("Bye"); }
// ...
MyDelegate del = Hi;
del = del + Hi;
del += Bye;
```

类似地，要从调用列表中移除方法，可以使用减法或减法赋值运算符。

```
del -= Hi;
```

调用多播委托对象时，其调用列表中的所有方法将按照它们被添加到列表中的顺序，使用相同的参数依次被调用。

```
del(); // "HiBye"
```

如果委托有返回值，则只返回最后一个被调用方法的值。同样，如果委托有一个`out`参数，其最终值将是最后一个方法所赋的值。

## 委托签名

如前所述，如果方法与委托的签名匹配，则可以将其分配给委托对象。然而，方法不必与签名完全匹配。委托对象也可以引用一个方法，该方法具有比委托中定义的返回类型更具体的返回类型，或者具有比委托对应参数类型更宽泛的参数类型。

```
class Base {}
class Derived : Base {}
delegate Base MyDelegate(Derived d);
class MyClass
{
    static Derived Test(Base o)
    {
        return new Derived();
    }
    static void Main()
    {
        MyDelegate d = Test;
    }
}
```

## 委托作为参数

委托的一个重要特性是它们可以作为方法参数传递。为了演示这一好处，将定义两个简单的类。第一个是名为`PersonDB`的数据存储类，它有一个包含几个名字的数组。它还有一个方法，该方法接受一个委托对象作为参数，并为数组中的每个名字调用该委托。

```
delegate void ProcessPersonDelegate(string name);
class PersonDB
{
    string[] list = { "John", "Sam", "Dave" };
    public void Process(ProcessPersonDelegate f)
    {
        foreach(string s in list) f(s);
    }
}
```

第二个类是`Client`，它将使用这个存储类。它有一个`Main`方法，该方法创建`PersonDB`的实例，并使用`Client`类中定义的一个方法调用该对象的`Process`方法。

```
class Client
{
    static void Main()
    {
        PersonDB p = new PersonDB();
        p.Process(PrintName);
    }
    static void PrintName(string name)
    {
        System.Console.WriteLine(name);
    }
}
```

这种方法的好处是，它允许将数据存储的实现与数据处理的实现分离开来。存储类只处理存储，对数据上执行的处理一无所知。这使得存储类的编写方式比必须实现客户端可能希望对数据执行的所有潜在处理操作的方式更加通用。通过这种解决方案，客户端可以简单地将自己的处理代码插入到现有的存储类中。