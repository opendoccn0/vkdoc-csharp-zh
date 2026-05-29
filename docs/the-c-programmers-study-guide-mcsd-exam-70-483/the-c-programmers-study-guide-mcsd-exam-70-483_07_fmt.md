# 4. 高级 C#

C# 是一种非常丰富的语言，提供了大量开发者可以利用的语法糖。在本章中，我们将探讨 C# 的一些最流行的特性，例如：

1.  装箱/拆箱

2.  泛型

3.  集合

4.  框架接口

5.  字符串操作

## 装箱与拆箱

装箱和拆箱是 C# 类型系统中的重要概念。它们是在 C# 1.0 中引入的，当时还没有为类型泛化定义明确的概念。

### 装箱

装箱指的是将值类型隐式转换为对象类型，或转换为它实现的任何接口，例如，将 `int` 转换为 `IComparable<int>`。此外，将基础值类型转换为可空类型也称为装箱。

在装箱过程中，值类型被分配在托管堆上，而不是栈上。

语法

```
object boxedVariable = valueType_variable;
```

代码片段

```
int age = 22;
object boxedAge = age;      //装箱
清单 4-1.
装箱后的 int 值
```

解释

在上述示例（清单 4-1）中，整数值 `age` 被装箱并赋值给对象 `boxedAge`。

![A430224_1_En_4_Fig1_HTML.jpg](img/A430224_1_En_4_Fig1_HTML.jpg)

图 4-1. 装箱

### 拆箱

拆箱指的是将对象类型显式转换为不可为空的值类型，或将接口类型转换为不可为空的值类型，例如，将 `IComparable<int>` 转换为 `int`。此外，将可空类型转换为基础值类型也称为拆箱。

在拆箱过程中，装箱后的值从托管堆上拆箱到分配在栈上的值类型中。

语法

```
valueType unboxedVariable = (valueType)boxedVariable;
```

代码片段

```
int age = 22;
object boxedAge = age;              //装箱
int unboxedAge = (int)boxedAge;     //拆箱
清单 4-2.
拆箱后的装箱值
```

解释

在上述示例（清单 4-2）中，装箱后的值对象 `boxedAge` 被拆箱为 `int unboxedAge`。在拆箱过程中，CLR 执行以下操作：

![A430224_1_En_4_Fig2_HTML.jpg](img/A430224_1_En_4_Fig2_HTML.jpg)

图 4-2. 拆箱

*   检查装箱后的值是否为给定的值类型。

*   将装箱后的值赋值给一个值类型变量。

### 装箱与拆箱的性能

对于处理器而言，装箱和拆箱在计算操作方面非常昂贵。因此，最好避免在需要多次装箱和拆箱的地方使用值类型，例如，在 `ArrayList` 中（`ArrayList` 将所有内容存储为对象的集合）。当一个值被装箱时，必须在堆上创建一个新实例。这可能比简单的引用赋值多花费 20 倍的时间。当一个装箱后的值被拆箱时，它比简单的引用赋值多花费 4 倍的时间。因此，使用泛型总是优于装箱和拆箱。

## 泛型

泛型是在 C# 2.0 中引入的。它提供了类型安全的概念。泛型定义类的方式使其字段、方法、参数等能够与任何实际数据类型一起工作。它对类型安全执行编译时检查，并且对于类型泛化来说比装箱/拆箱快得多。

语法

*   泛型类：使用 `<>` 尖括号定义。

*   `T` 是一个泛型类型参数；指的是实例化类时给定的任何编译时类型。

*   同样，我们也可以定义泛型结构体和泛型接口。

```
class ClassName 
{
//TODO:
}
```

代码片段

```
class GenericClass
{
//类型 'T' 将在 GenericClass 实例化时定义
private T genericField;
public T GenericMethod(T genericParameter)
{
this.genericField = genericParameter;
return this.genericField;
}
public T GenericProperty { get; set; }
}
class Program
{
static void Main(string[] args)
{
//此处类型变为 string
GenericClass genStr = new GenericClass();
string strData = genStr.GenericMethod("C#");
genStr.GenericProperty = "认证考试：";
Console.WriteLine("{0} {1}", strData, genStr.GenericProperty);
//此处类型变为 int
GenericClass genInt = new GenericClass();
int intData = genInt.GenericMethod(70);
genInt.GenericProperty = 483;
Console.WriteLine("{0} - {1}",intData, genInt.GenericProperty);
}
}
//输出
C# 认证考试：
70 - 483
清单 4-3.
定义和使用泛型类
```

注意

你可以在 `<>` 尖括号内创建多个泛型类型参数，例如 `<T, M>`。

### 泛型类型参数的约束

对泛型类型参数施加约束，有助于限制可用于实例化泛型类的类型参数种类。如果客户端代码尝试使用类型参数所限制的类型来实例化泛型类，将会产生编译时错误。

`where` 关键字用于对泛型类型参数施加约束。

语法

```
class ClassName where T: specifyConstraint
{
//TODO:
}
```

约束种类

我们可以对泛型类型参数施加 6 种约束。下表（表 4-1）列出了这些约束的种类。

表 4-1. 泛型类型参数的约束列表

| 约束 | 说明 |
| --- | --- |
| `where T : struct` | 类型 `T` 必须是值类型 |
| `where T : class` | 类型 `T` 必须是引用类型 |
| `where T : new()` | 类型 `T` 必须具有公共默认构造函数的定义 |
| `where T : U` | 类型 `T` 必须是类型 `U` 或其子类型 |
| `where T : interfaceName` | 类型 `T` 必须是或实现指定的接口 |

代码片段

```
class GenericClass where T: struct
{
    //Where T: struct 表示 'T' 只能是值类型。
    private T genericField;
    public T GenericMethod(T genericParameter)
    {
        this.genericField = genericParameter;
        return this.genericField;
    }
    public T GenericProperty { get; set; }
}
class Program
{
    static void Main(string[] args)
    {
        //此处类型变为 int，这是一个值类型
        GenericClass<int> genInt = new GenericClass<int>();
        int intData = genInt.GenericMethod(70);
        genInt.GenericProperty = 483;
        Console.WriteLine("{0} - {1}", intData, genInt.GenericProperty);
    }
}
//清单 4-4. 约束 "where T: struct"
```

```
class GenericClass where T: class
{
    //类型 'T' 将是引用类型
    private T genericField;
    public T GenericMethod(T genericParameter)
    {
        this.genericField = genericParameter;
        return this.genericField;
    }
    public T GenericProperty { get; set; }
}
class Program
{
    static void Main(string[] args)
    {
        //此处类型变为 string，这是一个引用类型
        GenericClass<string> genStr = new GenericClass<string>();
        string strData = genStr.GenericMethod("C#");
        genStr.GenericProperty = "Certification Exam: ";
        Console.WriteLine("{0} {1}", strData, genStr.GenericProperty);
    }
}
//清单 4-5. 约束 "where T: class"
```

```
class MyClass
{
    //公共默认构造函数
    public MyClass()
    {
    }
}
class GenericClass where T : new()
{
    //TODO:
}
class Program
{
    static void Main(string[] args)
    {
        //此处 'T' 是 MyClass，它拥有公共默认构造函数
        GenericClass<MyClass> genMC = new GenericClass<MyClass>();
    }
}
//清单 4-6. 约束 "where T: new()"
```

```
class Person
{
}
class Student : Person
{
}
class GenericClass where T : Person
{
    //TODO:
}
class Program
{
    static void Main(string[] args)
    {
        GenericClass<Person> genPer = new GenericClass<Person>();
        //Student 也是 Person，因此这也是有效的。
        GenericClass<Student> genStd = new GenericClass<Student>();
    }
}
//清单 4-7. 约束 "where T: BaseClass"
```

```
interface IPerson
{
}
class Person : IPerson
{
    //实现 IPerson
}
class Student : Person
{
    //TODO:
}
class GenericClass where T : IPerson
{
    //TODO:
}
class Program
{
    static void Main(string[] args)
    {
        //此处 'T' 是 IPerson
        GenericClass<IPerson> genIPer = new GenericClass<IPerson>();
        //此处 'T' 是 Person，它实现了 'IPerson'
        GenericClass<Person> genPer = new GenericClass<Person>();
        //此处 'T' 是 Student，它继承自实现了 'IPerson' 的 'Person'。
        GenericClass<Student> genStd = new GenericClass<Student>();
    }
}
//清单 4-8. 约束 "where T: interfaceName"
```

```
class Person
{
    //TODO
}
class Student : Person
{
    //
}
class GenericClass<U> where T : U
{
    //TODO
}
class Program
{
    static void Main(string[] args)
    {
        //此处 'T' 和 'U' 类型相同
        GenericClass<Person, Person> genPP = new GenericClass<Person, Person>();
        //此处 'T' 继承自 'U' 类型
        GenericClass<Person, Student> genSP = new GenericClass<Person, Student>();
    }
}
//清单 4-9. 约束 "where T: U"
```

类似地，我们也可以对类型参数施加多个约束。

```
class Person
{
    public string Name { get; set; }
    public Person()
    {
        this.Name = "default";
    }
}
class Student : Person
{
    //TODO:
}
class GenericClass where T : Person, new()
{
    //T 只能是拥有默认构造函数的 Person
    //TODO:
}
class Program
{
    static void Main(string[] args)
    {
        GenericClass<Person> genPer = new GenericClass<Person>();
        //Student 也是 Person，因此这也是有效的。
        GenericClass<Student> genStd = new GenericClass<Student>();
    }
}
//清单 4-10. 约束 "where T: BaseClass, new()"
```

### 泛型方法

泛型方法有助于实现方法参数类型的类型安全，从而支持为多种类型调用方法的参数。

**语法**

- 泛型方法通过使用 `<>` 尖括号来定义。

- `T` 是一个泛型类型参数；它指的是调用泛型方法时给定的任何编译时类型。

```
returnType methodName (T arg)
{
//TODO:
}
```

**代码片段**

# 泛型方法的约束

也可以对泛型方法施加约束，以限制在方法调用期间用于传递值的类型种类。

- 泛型方法也可以在不使用 `<>` 尖括号的情况下调用。泛型参数的类型取决于传递给泛型方法参数的值类型。

```csharp
class Example
{
    public void GenericMethod<T>(T arg) where T: struct
    {
        //TODO:
        Console.WriteLine(arg);
    }
}
class Program
{
    static void Main(string[] args)
    {
        Example ex = new Example();
        ex.GenericMethod(5);
        //不带 <> 调用泛型方法。
        ex.GenericMethod(10);
    }
}
//输出
//清单 4-12. 泛型方法的约束
```

**注意**

泛型也可用于定义泛型委托和事件，我们将在下一章中介绍。

## 集合

集合有助于管理一组相关的对象。在 C# 中，集合是提供灵活方式来动态存储和检索对象的数据结构。与数组不同，集合中的一组对象可以随时增加或减少。

集合是用于管理一组相关对象的类。在 C# 中，有三种集合：

1. `System.Collections`

2. `System.Collections.Generic`

3. `System.Collections.Concurrent`

### System.Collections

`System.Collections` 是一个命名空间，包含用于管理一组数据的类和接口。它以 `System.Object` 类型的形式存储每个数据。因此，一组值类型数据总是会被装箱/拆箱。它定义了多种数据结构来存储和检索数据，例如列表、队列和哈希表。

**表 4-2.** `System.Collections` 命名空间中常用的类

| 类 | 说明 |
| --- | --- |
| `ArrayList` | 大小可以动态增加或减少的对象数组 |
| `Hashtable` | 基于哈希码组织的键/值对集合 |
| `Queue` | 以先进先出（FIFO）顺序管理一组数据 |
| `Stack` | 以后进先出（LIFO）顺序管理一组数据 |

#### `ArrayList`

`ArrayList`是一个对象数组，可以动态地增长和缩小其大小。与数组不同，`ArrayList`可以容纳多种数据类型。它可以通过索引访问。在`ArrayList`中间插入和删除元素的成本高于在`ArrayList`末尾插入或删除元素。

`ArrayList`包含许多有助于管理一组对象的方法和属性。以下是`ArrayList`中一些常用属性和方法的列表。

**表 4-3. `ArrayList`的常用方法和属性**

| 方法和属性 | 说明 |
| --- | --- |
| `Add()` | 将对象添加到`ArrayList`的末尾 |
| `Contains()` | 如果指定对象在`ArrayList`中，则返回`true` |
| `Clone()` | 创建`ArrayList`的浅表副本 |
| `Remove()` | 移除`ArrayList`中特定对象的第一个匹配项 |
| `RemoveAt()` | 从`ArrayList`的特定索引处移除对象 |
| `Clear()` | 从`ArrayList`中移除所有对象 |
| `Count` | 获取`ArrayList`中实际存储的对象数 |
| `Capacity` | 获取或设置`ArrayList`可以包含的对象数 |

**代码片段**

```csharp
using System.Collections;
class Program
{
    static void Main(string[] args)
    {
        ArrayList arraylist = new ArrayList();
        //add objects in arraylist
        arraylist.Add(22);
        arraylist.Add("Ali");
        arraylist.Add(true);
        //Iterate over each index of arraylist
        for (int i = 0; i < arraylist.Count; i++)
        {
            System.Console.WriteLine(arraylist[i]);
        }
        arraylist.Remove(22);
        System.Console.WriteLine();
        foreach (var item in arraylist)
        {
            System.Console.WriteLine(item);
        }
    }
}
//Output

Ali
True
Ali
True
```

**列表 4-13. 使用`ArrayList`管理一组对象**

#### `Hashtable`

`Hashtable`将集合中的每个元素存储为键/值对。它通过计算哈希键并将其存储以访问对应的值来优化查找。

以下是`Hashtable`类中一些常用的方法和属性。

**表 4-4. `Hashtable`的常用方法和属性**

| 方法和属性 | 说明 |
| --- | --- |
| `Add()` | 添加具有指定键和值的元素 |
| `ContainsKey()` | 如果`Hashtable`中包含指定键，则返回`true` |
| `ContainsValue` | 如果`Hashtable`中包含指定值，则返回`true` |
| `Clone()` | 创建`Hashtable`的浅表副本 |
| `Remove()` | 从`ArrayList`中移除具有指定键的元素 |
| `Clear()` | 从`Hashtable`中移除所有对象 |
| `Count` | 获取`Hashtable`中键/值对的实际数量 |
| `Keys` | 获取`Hashtable`中包含的键的列表 |
| `Values` | 获取`Hashtable`中包含的值的列表 |

**代码片段**

```csharp
using System.Collections;
using System;
class Program
{
    static void Main(string[] args)
    {
        Hashtable owner = new Hashtable();
        //Add some values in Hashtable
        //There are no keys but value can be duplicate
        owner.Add("Bill", "Microsoft");
        owner.Add("Paul", "Microsoft");
        owner.Add("Steve", "Apple");
        owner.Add("Mark", "Facebook");
        //Display value against key
        Console.WriteLine("Bill is the owner of {0}", owner["Bill"]);
        //ContainsKey can be use to test key before inserting
        if (!owner.ContainsKey("Trump"))
        {
            owner.Add("Trump", "The Trump Organization");
        }
        // When you use foreach to enumerate hash table elements,
        // the elements are retrieved as KeyValuePair objects.
        //DictionaryEntry is the pair of key & value
        Console.WriteLine();
        foreach (DictionaryEntry item in owner)
        {
            Console.WriteLine("{0} is owner of {1}", item.Key, item.Value);
        }
        //Get All values stored in Hashtable
        var allValues = owner.Values;
        Console.WriteLine();
        foreach (var item in allValues)
        {
            Console.WriteLine("Company: {0}", item);
        }
    }
}
//Output
Bill is the owner of Microsoft
Steve is the owner of Apple
Trump is the owner of The Trump Organization
Mark is the owner of Facebook
Bill is the owner of Microsoft
Paul is the owner of Microsoft
Company: Apple
Company: The Trump Organization
Company: Facebook
Company: Microsoft
Company: Microsoft
```

**列表 4-14. 在`Hashtable`中管理公司及其所有者信息**

### `Queue`

`Queue`是`System.Collections`命名空间中的一个类。它以 FIFO（先进先出）顺序存储和检索对象。换句话说，它按照先到先服务的原则管理一组对象。

以下是`Queue`类中一些常用的方法和属性。

**表 4-5. `Queue`的常用方法和属性**

| 方法和属性 | 说明 |
| --- | --- |
| `Enqueue()` | 将元素添加到`Queue`的末尾 |
| `Dequeue()` | 移除并返回`Queue`开头的对象 |
| `Peek()` | 返回`Queue`开头的对象但不将其移除 |
| `ToArray()` | 将`Queue`元素复制到新数组 |
| `Contains()` | 如果指定对象在`Queue`中，则返回`true` |
| `Clear()` | 从`Queue`中移除所有对象 |
| `Clone()` | 创建`Queue`的浅表副本 |
| `Count` | 获取`Queue`中对象的实际数量 |

**代码片段**

```csharp
using System.Collections;
using System;
class Program
{
    static void Main(string[] args)
    {
        Queue days = new Queue();
        //Add(Enque) objects in queus
        days.Enqueue("Mon");
        days.Enqueue("Tue");
        days.Enqueue("Wed");
        days.Enqueue("Thu");
        days.Enqueue("Fri");
        days.Enqueue("Sat");
        days.Enqueue("Sun");
        // Displays the properties and values of the Queue.
        Console.WriteLine("Total elements in queue are {0}", days.Count);
        //Remove and return first element of the queue
        Console.WriteLine("{0}", days.Dequeue());
        //return first element of queue without removing it from queue
        //return 'Tue'
        Console.WriteLine("{0}", days.Peek());
        //Iterate over each element of queue
        Console.WriteLine();
        foreach (var item in days)
        {
            Console.WriteLine(item);
        }
    }
}
//Output
Total elements in queue are 7
Mon
Tue
Tue
Wed
Thu
Fri
Sat
Sun
```

**列表 4-15. 在队列中管理星期名称**

### `Stack`

`Stack`是`System.Collections`命名空间中的一个类。它以 LIFO（后进先出）顺序存储和检索对象。换句话说，最后压入的元素将首先弹出，例如一叠盘子。

以下是`Stack`类中一些常用的方法和属性。

**表 4-6. `Stack`的常用方法和属性**

| 方法和属性 | 说明 |
| --- | --- |
| `Push()` | 将对象插入`Stack`的顶部 |
| `Pop()` | 移除并返回`Stack`顶部的对象 |
| `Peek()` | 返回`Stack`顶部的对象但不将其移除 |
| `ToArray()` | 将`Stack`元素复制到新数组 |
| `Contains()` | 如果指定对象在`Stack`中，则返回`true` |
| `Clear()` | 从`Stack`中移除所有对象 |
| `Clone()` | 创建`Stack`的浅表副本 |
| `Count` | 获取`Stack`中对象的实际数量 |

**代码片段**

```csharp
using System.Collections;
using System;
class Program
{
    static void Main(string[] args)
    {
        Stack history = new Stack();
        //Insert browser history in stack
        history.Push("google.com");
        history.Push("facebook.com/imaliasad");
        history.Push("twitter.com/imaliasad");
        history.Push("youtube.com");
        // Displays the properties and values of the Stack.
        Console.WriteLine("Total elements in stack are {0}", history.Count);
        //Remove and return top element of the Stack
        Console.WriteLine("{0}", history.Pop());
        //return top element of Stack without removing it from Stack
        //return 'twitter.com/imaliasad'
        Console.WriteLine("{0}", history.Peek());
        //Iterate over each element of Stack
        Console.WriteLine();
        foreach (var item in history)
        {
            Console.WriteLine(item);
        }
    }
}
//Output
Total elements in stack are 4
youtube.com
twitter.com/imaliasad
twitter.com/imaliasad
facebook.com/imaliasad
google.com
```

**列表 4-16. 在`Stack`中管理浏览器历史记录**

### `System.Collections.Generics`

`System.Collections.Generics`是一个命名空间，包含用于管理强类型集合的类和接口。在泛型集合中，数据不会被装箱/拆箱，因为数据始终是类型安全的。它比`System.Collections`中定义的类和接口更快、更好。它还定义了多种用于存储和检索数据的数据结构，例如`List<T>`、`Queue<T>`、`Stack<T>`和`Dictionary<TKey, TValue>`。

**表 4-7. `System.Collections.Generic` 命名空间中常用的类**

| 类 | 说明 |
| --- | --- |
| `List<T>` | 可以动态增长和收缩的类型安全对象列表 |
| `Dictionary<TKey,TValue>` | 表示类型安全的键和值的集合 |
| `Queue<T>` | 表示类型安全对象的先进先出集合 |
| `Stack<T>` | 表示类型安全对象的后进先出集合 |

#### `List<T>`

`List<T>`是一个类型安全的对象集合。`List`可以动态地增长和收缩其大小。借助泛型支持，它可以以类型安全的方式存储任何类型的集合。因此，它比`ArrayList`更快且经过优化。

`List<T>`包含许多有助于管理一组数据的方法和属性。以下是`List<T>`中一些常用属性和方法的列表。

**表 4-8. `List<T>` 的常用方法和属性**

| 方法和属性 | 说明 |
| --- | --- |
| `Add()` | 将一个对象添加到`List<T>`的末尾 |
| `Contains()` | 如果指定对象在`List<T>`中，则返回`true` |
| `Sort()` | 使用比较器对`List<T>`中的所有对象进行排序 |
| `Remove()` | 移除`List<T>`中特定对象的第一个匹配项 |
| `RemoveAt()` | 从`List<T>`的指定索引处移除对象 |
| `Clear()` | 从`List<T>`中移除所有对象 |
| `Find()` | 使用指定的谓词搜索对象 |
| `Count` | 获取`List<T>`中实际存储的对象数量 |

**代码片段**

```csharp
using System.Collections.Generic;
using System;
class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}
class Program
{
    static void Main(string[] args)
    {
        List<Person> people = new List<Person>();
        //Add Person in list
        people.Add(new Person { Name = "Ali", Age = 22 });
        people.Add(new Person { Name = "Sundus", Age = 21 });
        people.Add(new Person { Name = "Hogi", Age = 12 });
        //Get total number of person in list
        Console.WriteLine("Total person are: {0}", people.Count);
        //Iterate over each person
        Console.WriteLine();
        foreach (var person in people)
        {
            Console.WriteLine("Name: {0} - Age: {1}", person.Name, person.Age);
        }
        //Instantiate and populate list of int with values
        List<int> marks = new List<int>
        {
            10,
            25,
            15,
        };
        //Remove '25' from the list
        marks.Remove(25);
        //Get each element by its index
        Console.WriteLine();
        Console.Write("Marks: ");
        for (int i = 0; i < marks.Count; i++)
        {
            Console.Write("{0} ", marks[i]);
        }
    }
}
```

#### `Dictionary<TKey, TValue>`

`Dictionary<TKey, TValue>`是`System.Collections.Generic`中的一个类。它是一个类型安全的键/值对集合。字典中的每个键必须是唯一的，并且可以针对同一个键存储多个值。`Dictionary<TKey, TValue>`比`Hashtable`快得多。

以下是`Dictionary<TKey, TValue>`类中一些常用的方法和属性。

**表 4-9. `Dictionary<TKey, TValue>` 类的常用方法和属性**

| 方法和属性 | 说明 |
| --- | --- |
| `Add()` | 在`Dictionary`中添加类型安全的键/值对。 |
| `ContainsKey()` | 如果`Dictionary`中存在指定的键，则返回`true`。 |
| `ContainsValue()` | 如果`Dictionary`中存在指定的值，则返回`true`。 |
| `Clear()` | 从`Dictionary`中移除所有对象。 |
| `Remove()` | 移除`Dictionary`中具有指定键的元素。 |
| `Count` | 获取`Dictionary`中实际键/值对的数量。 |
| `Keys` | 获取`Dictionary`中包含的键的列表。 |
| `Values` | 获取`Dictionary`中包含的值的列表。 |

**代码片段**

```csharp
using System.Collections.Generic;
using System;
class Student
{
    public string Name { get; set; }
    public int Age { get; set; }
}
class Program
{
    static void Main(string[] args)
    {
        //Initialize Dictionary (int for roll# and assign it to student)
        Dictionary<int, Student> students = new Dictionary<int, Student>();
        //Adding student against their roll#
        students.Add(53, new Student { Name = "Ali Asad", Age = 22 });
        students.Add(11, new Student { Name = "Sundus Naveed", Age = 21 });
        students.Add(10, new Student { Name = "Hogi", Age = 12 });
        //Display Name against key
        Console.WriteLine("Roll# 11 is: {0}", students[11].Name);
        //ContainsKey can be use to test key before inserting
        if (!students.ContainsKey(13))
        {
            students.Add(13, new Student { Name = "Lakhtey", Age = 21 });
        }
        // When you use foreach to enumerate elements of dictionary,
        // the elements are retrieved as KeyValuePair object.
        //KeyValuePair is the pair of key & value for dictionary
        Console.WriteLine();
        foreach (KeyValuePair<int, Student> student in students)
        {
            Console.WriteLine("Roll#: {0} - Name: {1} - Age: {2}",
                student.Key, student.Value.Name, student.Value.Age);
        }
        //Get All values stored in Dictionary
        var allValues = students.Values;
        Console.WriteLine();
        foreach (var student in allValues)
        {
            Console.WriteLine("Name: {0} - Age: {1}",
                student.Name, student.Age);
        }
    }
}
//Output
//Roll# 11 is: Sundus Naveed
//Roll# 53 - Name: Ali Asad - Age: 22
//Roll# 11 - Name: Sundus Naveed - Age: 21
//Roll# 10 - Name: Hogi - Age: 12
//Roll# 13 - Name: Lakhtey - Age: 21
//Name: Ali Asad - Age: 22
//Name: Sundus Naveed - Age: 21
//Name: Hogi - Age: 12
//Name: Lakhtey - Age: 21
//Listing 4-18.
//Manage students in Dictionary
```

#### `Queue<T>`

`Queue<T>`是`System.Collections.Generic`命名空间中的一个类型安全类。它按照 FIFO（先进先出）顺序存储和检索数据。换句话说，它按照先到先服务的原则管理数据集合。它比`System.Collections`中定义的`Queue`快得多，因为在`Queue`中值类型会被装箱/拆箱，而`Queue<T>`始终是类型安全的。

以下是`Queue<T>`类中一些常用的方法和属性。

**表 4-10. `Queue<T>` 的常用方法和属性**

| 方法和属性 | 说明 |
| --- | --- |
| `Enqueue()` | 将一个元素添加到`Queue<T>`的末尾。 |
| `Dequeue()` | 移除并返回`Queue<T>`开头的元素。 |
| `Peek()` | 返回`Queue<T>`开头的元素但不将其移除。 |
| `ToArray()` | 将`Queue<T>`的元素复制到一个新数组中。 |
| `Contains()` | 如果`Queue<T>`中存在指定的元素，则返回`true`。 |
| `Clear()` | 从`Queue<T>`中移除所有元素。 |
| `Count` | 获取`Queue`中实际对象的数量。 |

**代码片段**

```csharp
using System.Collections.Generic;
using System;
class Program
{
    static void Main(string[] args)
    {
        Queue<string> days = new Queue<string>();
        //Add(Enque) string object in days
        days.Enqueue("Mon");
        days.Enqueue("Tue");
        days.Enqueue("Wed");
        days.Enqueue("Thu");
        days.Enqueue("Fri");
        days.Enqueue("Sat");
        days.Enqueue("Sun");
        // Displays the properties and values of the Queue.
        Console.WriteLine("Total elements in queue are {0}",
            days.Count);
        //Remove and return first element of the queue
        Console.WriteLine("{0}", days.Dequeue());
        //return first element of queue without removing it from queue
        //return 'Tue'
        Console.WriteLine("{0}", days.Peek());
        //Iterate over each element of queue
        Console.WriteLine();
        foreach (var item in days)
        {
            Console.WriteLine(item);
        }
    }
}
//Output
//Total elements in queue are 7
//Mon
//Tue
//Tue
//Wed
//Thu
//Fri
//Sat
//Sun
//Listing 4-19.
//Manage weekdays in Queue
```

#### `Stack<T>`

`Stack<T>` 是 `System.Collections.Generic` 命名空间中的一个类。它以后进先出（LIFO）的顺序存储和检索元素。换句话说，最后压入的元素会最先弹出，例如一叠盘子。它比 `System.Collections` 中定义的 `Stack` 快得多，因为值类型在 `Stack` 中会经历装箱/拆箱，而 `Stack<T>` 始终是类型安全的。

以下是 `Stack<T>` 类中常用的一些方法和属性。

**表 4-11.** `Stack<T>` 的常用方法和属性

| 方法和属性 | 说明 |
| --- | --- |

| `Push()` | 将元素插入到 `Stack<T>` 的顶部。 |
| `Pop()` | 移除并返回 `Stack<T>` 顶部的元素。 |
| `Peek()` | 返回 `Stack<T>` 顶部的元素但不将其移除。 |
| `ToArray()` | 将 `Stack<T>` 的元素复制到新数组中。 |
| `Contains()` | 如果指定的元素位于 `Stack<T>` 中，则返回 `true`。 |
| `Clear()` | 从 `Stack<T>` 中移除所有元素。 |
| `Count` | 获取 `Stack<T>` 中实际包含的元素数。 |

**代码片段**

```
using System.Collections.Generic;
using System;
class Program
{
    static void Main(string[] args)
    {
        Stack history = new Stack();
        //Insert browser history in stack
        history.Push("google.com");
        history.Push("facebook.com/imaliasad");
        history.Push("twitter.com/imaliasad");
        history.Push("youtube.com");
        // Displays the properties and values of the Stack.
        Console.WriteLine("Total elements in stack are {0}",
            history.Count);
        //Remove and return top element of the Stack
        Console.WriteLine("{0}", history.Pop());
        //return top element of Stack without removing it from Stack
        //return 'twitter.com/imaliasad'
        Console.WriteLine("{0}", history.Peek());
        //Iterate over each element of Stack
        Console.WriteLine();
        foreach (var item in history)
        {
            Console.WriteLine(item);
        }
    }
}
//Output
Total elements in stack are 4
youtube.com
twitter.com/imaliasad
twitter.com/imaliasad
facebook.com/imaliasad
google.com
```

**清单 4-20.** 在 `Stack` 中管理浏览器历史记录

### `System.Collections.Concurrent`

`System.Collections.Concurrent` 命名空间是在 .NET 4 框架中引入的。它提供了多个线程安全的集合类，这些类可以保护集合不被多个线程操作。定义在 `System.Collections.Concurrent` 中的集合类只能由单个线程操作。.NET 4.0 框架在 `System.Collections.Concurrent` 命名空间中引入了几个线程安全的集合。

**表 4-12.** `System.Collections.Concurrent` 命名空间中的常用类

| 类 | 说明 |
| --- | --- |
| `ConcurrentBag<T>` | 表示一个线程安全的、无序的对象集合。 |
| `ConcurrentDictionary<T,V>` | 表示一个线程安全的键值对集合。 |
| `ConcurrentQueue<T>` | 表示一个线程安全的先进先出（FIFO）集合。 |
| `ConcurrentStack<T>` | 表示一个线程安全的后进先出（LIFO）集合。 |

我们将在第 8 章：多线程、异步和并行编程中进一步讨论 `System.Collections.Concurrent`。

## 实现框架接口

你可以通过实现以下接口，在自定义类型上利用 .NET 框架的优势。

C# 提供了内置接口，这些接口对于管理自定义类型以实现各种有用目的（例如定义自定义集合和释放不再需要的资源）非常有用。

- `IEnumerable` 和 `IEnumerable<T>`
- `IEnumerator` 和 `IEnumerator<T>`
- `ICollection` 和 `ICollection<T>`
- `IList` 和 `IList<T>`
- `IComparable` 和 `IComparable<T>`
- `IComparer` 和 `IComparer<T>`
- `IEquatable<T>`

### `IEnumerable` 和 `IEnumerable<T>`

.NET 定义了两个基类库。有非泛型的 `IEnumerable` 接口用于创建自定义的非泛型集合，也有泛型类型安全的 `IEnumerable<T>` 接口用于创建自定义的类型安全集合。

#### `IEnumerable`

`IEnumerable` 接口定义在 `System.Collections` 命名空间中。它有助于创建自定义的非泛型集合。它包含一个返回 `IEnumerator` 的 `GetEnumerator` 方法。我们将在后面的主题中更详细地讨论 `IEnumerator`。但现在，`IEnumerator` 用于遍历集合，存储当前索引、其值以及集合迭代是否完成的信息。

`foreach` 循环只能遍历那些实现了 `IEnumerable` 接口的类型，例如 `ArrayList` 和 `Queue`。

```
public interface IEnumerable
{
    IEnumerator GetEnumerator();
}
```

**清单 4-21.** `IEnumerable` 的定义

```
using System;
using System.Collections;
class myArrayList : IEnumerable
{
    object[] array = new object[4];
    int index = -1;
    public void Add(object o)
    {
        if(++index < array.Length)
        {
            array[index] = o;
        }
    }
    public IEnumerator GetEnumerator()
    {
        for(int i = 0; i < array.Length; i++)
        {
            yield return array[i];
        }
    }
}
class Program
{
    static void Main(string[] args)
    {
        myArrayList list = new myArrayList();
        //stores object data in myArraylist
        list.Add("Ali");
        list.Add(22);
        list.Add("Sundus");
        list.Add(21);
        foreach (var item in list)
        {
            Console.WriteLine(item);
        }
    }
}
//Output
Ali

Sundus
```

**清单 4-22.** 定义自定义 `ArrayList`

#### 说明

`foreach` 循环调用了 `list` 的 `GetEnumerator` 方法，该方法在每次迭代时都会生成每个数组索引的返回值。因此，由于 `IEnumerable`，`myArrayList` 现在已成为一个自定义集合。在下图中，你可以看到每次迭代时每个数组索引的 yield return 值。下图（图 4-3）解释了循环中的 yield return 是如何工作的。

![A430224_1_En_4_Fig3_HTML.jpg](img/A430224_1_En_4_Fig3_HTML.jpg)

**图 4-3.** 循环中的 yield return

> **注意：** `yield` 返回一个项；它使我们免于编写完整的代码来定义 `IEnumerator`。

#### `IEnumerable<T>`

`IEnumerable<T>` 是一个类型安全的接口，定义在 `System.Collections.Generic` 命名空间中。它用于创建自定义的类型安全集合。

```
public interface IEnumerable<T> : IEnumerable
{
    IEnumerator<T> GetEnumerator();
}
```

**清单 4-23.** `IEnumerable<T>` 的定义

如你所见，`IEnumerable<T>` 继承了 `IEnumerable` 接口。因此，实现 `IEnumerable<T>` 的类型也必须实现 `IEnumerable`。

```
using System;
using System.Collections;
using System.Collections.Generic;
class myList : IEnumerable
{
List list = new List();
//Get length of list
public int Length
{
get { return list.Count; }
}
public void Add (T data)
{
list.Add(data);
}
public IEnumerator GetEnumerator()
{
foreach (var item in list)
{
yield return item;
}
}
IEnumerator IEnumerable.GetEnumerator()
{
//return IEnumerator GetEnumerator()
return this.GetEnumerator();
}
}
class Person
{
public string Name { get; set; }
public int Age { get; set; }
}
class Program
{
static void Main(string[] args)
{
myList people = new myList();
people.Add(new Person { Name = "Ali", Age = 22 });
people.Add(new Person { Name = "Sundus", Age = 21 });
people.Add(new Person { Name = "Hogi", Age = 12 });
Console.WriteLine("Total person: {0} \n", people.Length);
foreach (Person person in people)
{
Console.WriteLine("Name:{0} Age:{1}", person.Name, person.Age);
}
}
}
//Output
Total Person: 3
Name:Ali Age:22
Name:Sundus Age:21
Name: Hogi Age:12
```

**清单 4-24.** 创建自定义类型安全集合

### `IEnumerator` 和 `IEnumerator<T>`

.NET 定义了两个基类库。有非泛型和泛型的 `IEnumerator` 接口用于定义集合的迭代。

#### `IEnumerator`

`IEnumerator` 是定义在 `System.Collections` 命名空间中的非泛型接口。它包含集合为实现其迭代而定义的方法和属性。

```csharp
public interface IEnumerator
{
    // 获取集合中当前索引处的值
    object Current { get; }
    // 移动到集合的下一个索引
    bool MoveNext();
    // 移动到初始位置（索引 = -1）
    void Reset();
}
```

*列表 4-25. `IEnumerator` 的定义*

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

class People : IEnumerable
{
    Person[] people;
    int index = -1;

    public void Add(Person per)
    {
        if (++index < people.Length)
        {
            people[index] = per;
        }
    }

    public People(int size)
    {
        people = new Person[size];
    }

    public IEnumerator GetEnumerator()
    {
        return new PersonEnum(people);
    }
}

// 实现 IEnumerator
class PersonEnum : IEnumerator
{
    Person[] _people;
    int index = -1;

    public PersonEnum(Person[] people)
    {
        _people = people;
    }

    // 检查 foreach 是否可以移动到下一次迭代
    public bool MoveNext()
    {
        return (++index < _people.Length);
    }

    // 重置迭代
    public void Reset()
    {
        index = -1;
    }

    // 获取当前值
    public object Current
    {
        get
        {
            return _people[index];
        }
    }
}

class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

class Program
{
    static void Main(string[] args)
    {
        People people = new People(3);
        people.Add(new Person { Name = "Ali", Age = 22 });
        people.Add(new Person { Name = "Sundus", Age = 21 });
        people.Add(new Person { Name = "Hogi", Age = 12 });

        foreach (var item in people)
        {
            // 从 object 转换为 Person
            Person person = (Person)item;
            Console.WriteLine("Name:{0} Age:{1}", person.Name, person.Age);
        }
    }
}
// 输出
// Name:Ali Age:22
// Name:Sundus Age:21
// Name: Hogi Age:12
```

*列表 4-26. 使用 `IEnumerator` 定义自定义集合的迭代*

#### `IEnumerator<T>`

`IEnumerator<T>` 是定义在 `System.Collections.Generic` 命名空间中的泛型接口。类型安全的集合必须实现它来定义其迭代。

```csharp
public interface IEnumerator<T> : IDisposable, IEnumerator
{
    // 枚举器当前位置的集合中的元素。
    T Current { get; }
}
```

*列表 4-27. `IEnumerator<T>` 的定义*

如你所见，`IEnumerator<T>` 继承了 `IDisposable` 和 `IEnumerator` 接口。因此，实现 `IEnumerator<T>` 的类型也必须实现这些接口。

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

class myList<T> : IEnumerable<T>
{
    T[] list;
    int index = -1;

    public void Add(T obj)
    {
        if (++index < list.Length)
        {
            list[index] = obj;
        }
    }

    public IEnumerator<T> GetEnumerator()
    {
        return new TEnum(list);
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        return this.GetEnumerator();
    }

    public myList(int size)
    {
        list = new T[size];
    }
}

// 实现 IEnumerator<T>
class TEnum<T> : IEnumerator<T>
{
    T[] _list;
    int index = -1;

    public TEnum(T[] objs)
    {
        _list = objs;
    }

    // 返回 foreach 是否可以迭代到下一个索引
    public bool MoveNext()
    {
        return (++index < _list.Length);
    }

    public void Reset()
    {
        index = -1;
    }

    public T Current
    {
        get
        {
            return _list[index];
        }
    }

    // 这是 IEnumerator 的实现
    object IEnumerator.Current
    {
        get
        {
            // 返回 T Current
            return this.Current;
        }
    }

    // 这是 IDisposable 接口的实现
    public void Dispose()
    {
        // 编写代码以释放不需要的资源
    }
}

class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

class Program
{
    static void Main(string[] args)
    {
        myList<Person> people = new myList<Person>(3);
        people.Add(new Person { Name = "Ali", Age = 22 });
        people.Add(new Person { Name = "Sundus", Age = 21 });
        people.Add(new Person { Name = "Hogi", Age = 12 });

        foreach (var item in people)
        {
            // 无需强制转换
            Console.WriteLine("Name:{0} Age:{1}", item.Name, item.Age);
        }
    }
}
// 输出
// Name:Ali Age:22
// Name:Sundus Age:21
// Name: Hogi Age:12
```

*列表 4-28. 使用 `IEnumerator<T>` 编写自定义类型安全集合的类型安全迭代*

### `ICollection` & `ICollection<T>`

`ICollection` 和 `ICollection<T>` 是用于扩展自定义集合定义的接口。

#### `ICollection`

`ICollection` 是定义在 `System.Collections` 中的接口，用于扩展自定义非泛型集合的定义。

它为所有非泛型集合定义了大小、枚举器和同步方法。

```csharp
public interface ICollection : IEnumerable
{
    //     获取 ICollection 中包含的元素数。
    int Count { get; }
    //     获取一个值，该值指示是否同步对 ICollection 的访问（线程安全）。
    bool IsSynchronized { get; }
    //     获取一个可用于同步对 ICollection 的访问的对象。
    object SyncRoot { get; }
    //     从特定的 System.Array 索引开始，将 ICollection 的元素复制到 Array。
    void CopyTo(Array array, int index);
}
```

*列表 4-29. `ICollection` 的定义*

`ICollection` 继承自 `IEnumerable`。因此，所有实现 `ICollection` 接口的类都必须实现 `IEnumerable` 接口的所有成员。

#### `ICollection<T>`

`ICollection<T>` 是定义在 `System.Collections.Generic` 中的类型安全接口。它扩展了泛型集合的功能。

它定义了操作泛型集合的方法。

```csharp
public interface ICollection<T> : IEnumerable<T>, IEnumerable
{
    //     获取 `Generic.ICollection` 中包含的元素数。
    int Count { get; }
    //     获取一个值，该值指示 `Generic.ICollection` 是否为只读。
    bool IsReadOnly { get; }
    //     向 `System.Collections.Generic.ICollection` 中添加一个项。
    void Add(T item);
    //     从 `Generic.ICollection` 中移除所有项。
    void Clear();
    //     确定 `System.Collections.Generic.ICollection` 是否包含特定值。
    bool Contains(T item);
    //     从特定的 System.Array 索引开始，将 `Generic.ICollection` 的元素复制到 Array。
    void CopyTo(T[] array, int arrayIndex);
    //     从 `Generic.ICollection` 中移除第一个出现的对象。
    bool Remove(T item);
}
```

*列表 4-30. `ICollection<T>` 的定义*

它看起来与非泛型 `ICollection` 并不完全相同。`ICollection<T>` 的新定义包含更多方法，例如 `Add`、`Remove` 和 `Clear`。

### `IList` 与 `IList<T>`

`IList` 和 `IList<T>` 是用于扩展自定义集合类型功能的接口。

#### `IList`

`IList` 是在 `System.Collections` 中定义的接口。`IList` 的实现分为三类：

1.  只读

2.  固定大小

3.  可变大小

只读列表无法修改。固定大小列表不能增加或缩小，但其元素可以编辑，而可变大小列表允许添加、删除和修改元素。

`IList` 表示一个非泛型的对象集合，这些对象可以通过索引单独访问。

# `IList` 接口

```csharp
public interface IList : ICollection, IEnumerable
{
    //     获取或设置指定索引处的元素。
    object this[int index] { get; set; }
    //     获取一个值，该值指示 IList 是否具有固定大小。
    bool IsFixedSize { get; }
    //     获取一个值，该值指示 IList 是否为只读。
    bool IsReadOnly { get; }
    //     向 System.Collections.IList 添加一个项。
    int Add(object value);
    //     从 System.Collections.IList 中移除所有项。
    void Clear();
    //     确定 IList 是否包含特定值。
    bool Contains(object value);
    //     确定 IList 中特定项的索引。
    int IndexOf(object value);
    //     将一个项插入到 IList 的指定索引处。
    void Insert(int index, object value);
    //     从 IList 中移除特定对象的第一个匹配项。
    void Remove(object value);
    //     移除指定索引处的 System.Collections.IList 项。
    void RemoveAt(int index);
}
```

`IList` 继承自 `ICollection` 和 `IEnumerable`。因此，所有实现 `IList` 接口的类都必须实现 `ICollection` 和 `IEnumerable` 接口的所有成员。

## `IList<T>`

`IList<T>` 是在 `System.Collections.Generic` 中定义的接口。它用于扩展自定义的泛型集合。它看起来与非泛型的 `IList` 并不完全相同。`IList<T>` 的新定义比非泛型版本要简短一些。我们只有一些用于通过特定位置访问集合的新方法。

```csharp
IList 表示一个可以通过索引单独访问的对象的集合。
public interface IList : ICollection, IEnumerable, IEnumerable
{
    //     获取或设置指定索引处的元素。
    T this[int index] { get; set; }
    //     确定 `Generic.IList`1 中特定项的索引。
    int IndexOf(T item);
    //     将一个项插入到 `IGeneric.IList`1 的指定索引处。
    void Insert(int index, T item);
    //     移除指定索引处的 `SGeneric.IList` 项。
    void RemoveAt(int index);
}
```

`IList<T>` 继承自 `ICollection<T>`、`IEnumerable<T>` 和 `IEnumerable`。因此，所有实现 `IList<T>` 接口的类都必须实现 `ICollection<T>`、`IEnumerable<T>` 和 `IEnumerable` 接口的所有成员。

## `IComparable` 与 `IComparable<T>`

`IComparable` 和 `IComparable<T>` 是用于为类型定义比较方法的接口，以便对其实例进行排序。`CompareTo` 方法返回一个 `Int32`，它具有以下含义的三个值之一：

*   返回零，当前实例将出现在相同位置。
*   小于零，当前实例在排序顺序中排在 `CompareTo` 方法指定的对象之前。
*   大于零，当前实例在排序顺序中排在 `CompareTo` 方法指定的对象之后。

### `IComparable`

`IComparable` 是在 `System` 命名空间中定义的接口。它接受一个对象作为参数，并返回一个 `int32` 类型的结果。

```csharp
public interface IComparable
{
    //     比较当前实例与同一类型的另一个对象，并返回一个整数，
    //     该整数指示当前实例在排序顺序中是位于另一个对象之前、
    //     之后还是出现在相同位置。
    int CompareTo(object obj);
}
```

```csharp
using System;
using System.Collections;
class Person : IComparable
{
    public string Name { get; set; }
    public int Age { get; set; }
    public int CompareTo(object obj)
    {
        Person next = (Person)obj;
        return this.Age.CompareTo(next.Age);
    }
}
class Program
{
    static void Main(string[] args)
    {
        ArrayList people = new ArrayList();
        people.Add(new Person { Name = "Sundus", Age = 21 });
        people.Add(new Person { Name = "Ali", Age = 22 });
        people.Add(new Person { Name = "Hogi", Age = 12 });
        //对人员列表进行排序
        people.Sort();
        foreach(Person person in people)
        {
            Console.WriteLine(person.Age + " " + person.Name);
        }
    }
}
//输出
12 Hogi
21 Sundus
22 Ali
```

### `IComparable<T>`

`IComparable<T>` 是在 `System` 命名空间中定义的类型安全接口。它接受一个类型安全的参数，并返回一个 `int32` 类型的结果。其实现与 `IComparable` 相同。

```csharp
public interface IComparable
{
    //     比较当前实例与同一类型的另一个对象，并返回一个整数，
    //     该整数指示当前实例在排序顺序中是位于另一个对象之前、
    //     之后还是出现在相同位置。
    int CompareTo(T other);
}
```

```csharp
using System;
using System.Collections.Generic;
class Person : IComparable
{
    public string Name { get; set; }
    public int Age { get; set; }
    public int CompareTo(Person other)
    {
        return this.Age.CompareTo(other.Age);
    }
}
class Program
{
    static void Main(string[] args)
    {
        List people = new List();
        people.Add(new Person { Name = "Sundus", Age = 21 });
        people.Add(new Person { Name = "Ali", Age = 22 });
        people.Add(new Person { Name = "Hogi", Age = 12 });
        //对人员列表进行排序
        people.Sort();
        foreach(var person in people)
        {
            Console.WriteLine(person.Age + " " + person.Name);
        }
    }
}
//输出
12 Hogi
21 Sundus
22 Ali
```

## `IComparer` 和 `IComparer<T>`

`IComparer` 和 `IComparer<T>` 是用于在单独类中实现的接口，这些类有助于根据对象的字段或属性值对对象进行排序。

### `IComparer`

`IComparer` 是在 `System.Collections.Generic` 命名空间中定义的接口。它用于比较两个对象。

```
public interface IComparer
{
//     比较两个对象，并返回一个值，指示一个对象是小于、等于还是大于另一个对象。
int Compare(object x, object y);
}
清单 4-36.
IComparer 的定义
```

```
using System;
using System.Collections;
class Person
{
public string Name { get; set; }
public int Age { get; set; }
}
class sortAge : IComparer
{
public int Compare(object x, object y)
{
Person first = (Person)x;
Person second = (Person)y;
return first.Age.CompareTo(second.Age);
}
}
class SortName : IComparer
{
public int Compare(object x, object y)
{
Person first = (Person)x;
Person second = (Person)y;
return first.Name.CompareTo(second.Name);
}
}
class Program
{
static void Main(string[] args)
{
ArrayList people = new ArrayList();
people.Add(new Person { Name = "Sundus", Age = 21 });
people.Add(new Person { Name = "Ali", Age = 22 });
people.Add(new Person { Name = "Hogi", Age = 12 });
//根据年龄对列表进行排序
people.Sort(new sortAge());
foreach(Person person in people)
{
Console.WriteLine(person.Age + " " + person.Name);
}
Console.WriteLine();
//根据姓名对列表进行排序
people.Sort(new SortName());
foreach (Person person in people)
{
Console.WriteLine(person.Name + " " + person.Age);
}
}
}
//输出
12 Hogi
21 Sundus
22 Ali
Ali 22
Hogi 12
Sundus 21
清单 4-37.
按年龄和姓名对人员排序
```

#### `IComparer<T>`

`IComparer<T>` 是在 `System.Collections.Generic` 中定义的类型安全接口。它用于比较两个对象。其 `Compare` 方法接受类型安全的参数。

```
public interface IComparer
{
//     比较两个对象，并返回一个值，指示
//     一个对象是小于、等于还是大于另一个对象。
int Compare(T x, T y);
}
清单 4-38.
IComparer 的定义
```

```
using System;
using System.Collections.Generic;
class Person
{
public string Name { get; set; }
public int Age { get; set; }
}
class sortAge : IComparer
{
public int Compare(Person x, Person y)
{
return x.Age.CompareTo(y.Age);
}
}
class SortName : IComparer
{
public int Compare(Person x, Person y)
{
return x.Name.CompareTo(y.Name);
}
}
class Program
{
static void Main(string[] args)
{
List people = new List();
people.Add(new Person { Name = "Sundus", Age = 21 });
people.Add(new Person { Name = "Ali", Age = 22 });
people.Add(new Person { Name = "Hogi", Age = 12 });
//根据年龄对列表进行排序
people.Sort(new sortAge());
foreach(var person in people)
{
Console.WriteLine(person.Age + " " + person.Name);
}
Console.WriteLine();
//根据姓名对列表进行排序
people.Sort(new SortName());
foreach (var person in people)
{
Console.WriteLine(person.Name + " " + person.Age);
}
}
}
//输出
12 Hogi
21 Sundus
22 Ali
Ali 22
Hogi 12
Sundus 21
清单 4-39.
按年龄和姓名对人员排序
```

### `IEquatable<T>`

`IEquatable<T>` 是一个由值可比较的类型（例如，数值类和字符串类）实现的接口。但对于大多数引用类型，应避免使用 `IEquatable`，因为如果使用，你需要重写 `Object.Equals(Object)` 和 `GetHashCode` 方法。因此，它们的行为应与 `IEquatable.Equals` 方法保持一致。

```
public interface IEquatable
{
//     指示当前对象是否等于
//     同一类型的另一个对象。
bool Equals(T other);
}
清单 4-40.
IEquatable 的定义
```

```
using System;
class Person : IEquatable
{
public string Name { get; set; }
public int Age { get; set; }
public bool Equals(Person other)
{
if(this.Name.CompareTo(other.Name) == 0 && this.Age == other.Age)
{
return true;
}
else
{
return false;
}
}
public override bool Equals(object obj)
{
Person other = (Person)obj;
return this.Equals(other);
}
public override int GetHashCode()
{
//自定义哈希码实现
string hash = this.Name + this.Age;
return hash.GetHashCode();
}
public static bool operator ==(Person person1, Person person2)
{
if (((object)person1) == null || ((object)person2) == null)
return Object.Equals(person1, person2);
return person1.Equals(person2);
}
public static bool operator !=(Person person1, Person person2)
{
if (((object)person1) == null || ((object)person2) == null)
return !Object.Equals(person1, person2);
return !(person1.Equals(person2));
}
}
class Program
{
static void Main(string[] args)
{
Person person1 = new Person();
person1.Age = 22;
person1.Name = "Ali";
Person person2 = new Person();
person2.Age = 22;
person2.Name = "Ali";
Console.WriteLine(person1 == person2);
}
}
//输出
True
清单 4-41.
比较两个对象
```

## 处理字符串

`String` 用于存储文本值。`String` 是不可变的，这意味着一旦字符串变量存储了某些文本，就无法再次编辑它；文本作为 `Char` 对象的只读集合存储。因此，每当字符串变量的值被更新时，它都会为字符串字面量重新创建一个实例，这在内存和进程消耗方面是不利的。

```csharp
using System;
using System.Diagnostics; //用于秒表
class Program
{
    static void Main(string[] args)
    {
        Stopwatch watch = new Stopwatch();
        //记录耗时
        watch.Start();
        string mystring = "test";
        for(int i = 1; i <100000; i++)
        {
            mystring += i;
        }
        //停止记录时间
        watch.Stop();
        float miliToSec = watch.ElapsedMilliseconds / 1000;
        Console.WriteLine("总时间: {0}s", miliToSec);
    }
}
//输出
总时间: 51s
清单 4-42.
记录将字符串追加 1,000,000 次所花费的时间
```

在我的机器上，将字符串追加 100,000 次花费了 51 秒，因为每次 CLR 都会为字符串字面量创建一个新实例，并将其引用重新分配给字符串变量。

### `StringBuilder`

`StringBuilder` 是 `System.Text` 中的一个类，它在操作文本数据方面提供了比传统 `System.String` 更好的性能。`StringBuilder` 是可变的，这意味着文本数据是可编辑的。其 `Append` 方法有助于以更好的方式连接文本数据。

```csharp
using System;
using System.Diagnostics; //用于秒表
using System.Text;
class Program
{
    static void Main(string[] args)
    {
        Stopwatch watch = new Stopwatch();
        //记录耗时
        watch.Start();
        StringBuilder mystring = new StringBuilder("test");
        for(int i = 1; i <100000; i++)
        {
            mystring.Append(i);
        }
        //停止记录时间
        watch.Stop();
        Console.WriteLine("总时间: {0}ms", watch.ElapsedMilliseconds);
    }
}
//输出
总时间: 35ms
清单 4-43.
记录将 StringBuilder 的文本追加 100,000 次所花费的时间
```

在我的机器上，在 `StringBuilder` 中追加文本花费了 35 毫秒，而在前面的示例中，`System.String` 花费了 51 秒。因此，`StringBuilder` 比 `System.String` 更快。