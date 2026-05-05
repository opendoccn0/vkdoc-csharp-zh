# 第 11 章 —— 异常

## 进一步搜索

如果异常是在没有被`try`语句保护的代码段中引发的，或者`try`语句没有匹配的异常处理程序——系统将需要进一步寻找匹配的处理程序。它会通过依次向下搜索调用堆栈，查看是否存在包含匹配处理程序的`try`块。

`图 11-7`展示了搜索过程。图的左侧是代码的调用结构，右侧是调用堆栈。图中显示`Method2`是在`Method1`的`try`块内部被调用的。如果在`Method2`的`try`块内部发生异常，系统会执行以下步骤：

- 首先，系统检查`Method2`是否是从一个包含它的`try`语句中被调用的。
  - 如果是，则检查`Method2`的`catch`子句，看是否有任何子句匹配该异常。
  - 如果不是，系统继续沿调用堆栈向下到`Method1`，寻找合适的处理程序。
- 如果`Method1`有一个合适的`catch`子句：
  - 系统回到调用堆栈的顶部——即`Method2`。
  - 系统执行`Method2`的`finally`块，并将`Method2`从堆栈中弹出。
  - 然后执行`Method1`的`catch`子句及其`finally`块。
- 如果`Method1`没有合适的`catch`子句，它会继续向下搜索调用堆栈。

**图 11-7.** *向下搜索调用堆栈*

## 通用算法

处理异常的通用算法如`图 11-8`所示。

**图 11-8.** *处理异常的通用算法*

## 向下搜索调用堆栈的示例

在这个程序中，`Main`开始执行并调用方法`A`，`A`再调用方法`B`。下面的代码和`图 11-9`给出了该过程的描述和示意图。

```csharp
class Program
{
    static void Main()
    {
        MyClass MCls = new MyClass();
        try
        { MCls.A(); }
        catch (DivideByZeroException e)
        { Console.WriteLine("catch clause in Main()"); }
        finally
        { Console.WriteLine("finally clause in Main()"); }
        Console.WriteLine("After try statement in Main."); Console.WriteLine(" -- Keep running.");
    }
}

class MyClass
{
    public void A()
    {
        try
        { B(); }
        catch (System.NullReferenceException)
        { Console.WriteLine("catch clause in A()"); }
        finally
        { Console.WriteLine("finally clause in A()"); }
    }

    void B()
    {
        int x = 10, y = 0;
        try
        { x /= y; }
        catch (System.IndexOutOfRangeException)
        { Console.WriteLine("catch clause in B()"); }
        finally
        { Console.WriteLine("finally clause in B()"); }
    }
}
```

这段代码产生以下输出：

```
finally clause in B()
finally clause in A()
catch clause in Main()
finally clause in Main()
After try statement in Main.
 -- Keep running.
```

1. `Main`调用`A`，`A`调用`B`，`B`遇到一个`DivideByZeroException`异常。
2. 系统检查`B`的`catch`部分是否有匹配的`catch`子句。虽然它有一个用于`IndexOutOfRangeException`的子句，但没有用于`DivideByZeroException`的子句。
3. 然后系统沿调用堆栈向下移动，检查`A`的`catch`部分，发现`A`也没有匹配的`catch`子句。
4. 系统继续向下搜索调用堆栈，检查`Main`的`catch`子句部分，发现`Main`*确实*有一个`DivideByZeroException`的`catch`子句。
5. 尽管现在已经找到了匹配的`catch`子句，但尚未执行。相反，系统回到堆栈顶部，执行`B`的`finally`子句，并将`B`从调用堆栈中弹出。
6. 然后系统移动到`A`，执行其`finally`子句，并将`A`从调用堆栈中弹出。


## 第 11 章：异常

最后，`Main`的匹配`catch`子句被执行，随后是其`finally`子句。接着，执行流程在`Main`的`try`语句结束后继续。

### 抛出异常

你可以通过使用`throw`语句让你的代码显式引发异常。`throw`语句的语法如下：

`throw 异常对象;`

例如，以下代码定义了一个名为`PrintArg`的方法，它接受一个`string`参数并打印它。在`try`块内部，它首先检查参数是否为`null`。如果为`null`，则创建一个`ArgumentNullException`实例并抛出它。该异常实例在`catch`语句中被捕获，并打印错误消息。`Main`调用该方法两次：第一次传`null`参数，然后传有效参数。

```csharp
class MyClass
{
    public static void PrintArg(string arg)
    {
        try
        {
            if (arg == null)
            {
                ArgumentNullException MyEx = new ArgumentNullException();
                throw MyEx;
            }
            Console.WriteLine(arg);
        }
        catch (ArgumentNullException e)
        {
            Console.WriteLine("Message: {0}", e.Message);
        }
    }
}

class Program
{
    static void Main()
    {
        string s = null;
        MyClass.PrintArg(s);
        MyClass.PrintArg("Hi there!");
    }
}
```

此代码产生以下输出：

```
Message: Value cannot be null.
Hi there!
```

### 不带异常对象的抛出

`throw`语句也可以在`catch`块内部使用，而不带异常对象。

- 这种形式会重新抛出当前异常，系统会继续为它搜索其他处理程序。
- 这种形式只能在`catch`语句内部使用。

例如，以下代码从第一个`catch`子句内部重新抛出异常：

```csharp
class MyClass
{
    public static void PrintArg(string arg)
    {
        try
        {
            try
            {
                if (arg == null)
                {
                    ArgumentNullException MyEx = new ArgumentNullException();
                    throw MyEx;
                }
                Console.WriteLine(arg);
            }
            catch (ArgumentNullException e)
            {
                Console.WriteLine("Inner Catch: {0}", e.Message);
                throw;   // 重新抛出异常——不带额外参数
            }
        }
        catch
        {
            Console.WriteLine("Outer Catch: Handling an Exception.");
        }
    }
}

class Program
{
    static void Main()
    {
        string s = null;
        MyClass.PrintArg(s);
    }
}
```

此代码产生以下输出：

```
Inner Catch: Value cannot be null.
Outer Catch: Handling an Exception.
```

## 第 12 章：结构体

### 什么是结构体？

结构体是程序员自定义的数据类型，与类非常相似。它们拥有数据成员和函数成员。尽管与类相似，但存在许多重要区别。最重要的区别如下：

- 类是引用类型，而结构体是值类型。
- 结构体是隐式密封的，这意味着它们不能被派生。

声明结构体的语法与声明类的语法类似。

