# 16. 实践考试题

微软针对 4 个目标进行考试 70-483：使用 C# 编程。

1. 管理程序流
2. 创建和使用类型
3. 调试应用程序并实现安全性
4. 实现数据访问

在前面的章节中，我们涵盖了目标中包含的所有主题。在本章中，我们将通过简单的多项选择题来复习这些目标。每个目标包含 25 道独特的题目，供你练习和复习。

## 目标 1：管理程序流

### 问题 1

一个名为`LongRunningMethod(CancellationTokenSource cts)`的方法，它接受一个取消令牌源并执行一个长时间运行的任务。如果调用代码请求取消，该方法必须取消长时间运行的任务，并将任务状态设置为`TaskStatus.Canceled`。

你应该使用以下哪种方法？

1. `throw new AggregateException();`
2. `ct.ThrowIfCancellationRequested();`
3. `cts.Cancel();`
4. `if (ct.IsCancellationRequested) return;`

### 问题 2

在一个进行数学计算的方法中处理了一个异常。该方法包含以下 catch 块：

```
01.
02\. catch(ArithmeticException e) { Console.WriteLine("算术错误"); }
03.
04\. catch (ArgumentException e) { Console.WriteLine("无效错误"); }
05.
06\. catch (Exception e) { Console.WriteLine("一般错误"); }
07.
```

你需要向该方法添加以下代码：

```
catch (DivideByZeroException e) { Console.WriteLine("除以零"); }
```

你应该在哪一行插入该代码？

1. 01
2. 03
3. 05
4. 07

### 问题 3

要创建自定义异常，需要继承哪个类？

1. `SystemException`
2. `System.Exception`
3. `System.Attribute`
4. `Enumerable`

### 问题 4

如何抛出异常以保留堆栈跟踪信息？

1. `throw;`
2. `throw new Exception();`
3. `throw ex;`
4. `return new Exception();`

### 问题 5

你正在创建一个包含以下代码的应用程序：

```
class Test
{
public event Action Launched;
}
class Program
{
static void Main(string[] args)
{
Test t = new Test();
}
}
```

如何在`Main`方法中为`t`实例订阅`Launched`事件？

1. `t.Launched += ()=>{..};`
2. `t.Launched = ()=>{..};`
3. `t.Launched -= ()=>{..};`
4. `t.Launched = t.Launched + ()=>{…};`

### 问题 6

你需要引用一个返回布尔值并接受两个 int 参数的方法。你会使用以下哪个委托？

1. `Func<int, int, bool> func;`
2. `Action<int, int, bool> act;`
3. `Func<bool, int, int> func;`
4. `Action<bool, int, int> act;`



### 问题 7

以下哪个关键字可用于忽略剩余代码的执行，并快速跳转到循环的下一次迭代？

1. `break`;
2. `yield`;
3. `jump`;
4. `continue`;

### 问题 8

以下哪个循环速度更快？

1. `for`
2. `do`
3. `Parallel.for`
4. `foreach`

### 问题 9

`await` 关键字只能用于方法签名中包含以下哪个关键字的方法？

1. `static` 关键字
2. `async` 关键字
3. `lock` 关键字
4. `sealed` 关键字

### 问题 10

哪个关键字用于防止类被继承？

1. `sealed`
2. `lock`
3. `const`
4. `static`

### 问题 11

在处理异常时，哪个代码块用于释放资源？

1. `try`
2. `catch`
3. `finally`
4. `lock`

### 问题 12

以下哪种方法可以精确地让正在运行的任务暂停执行一段特定时间？

1. `Thread.Sleep()`
2. `Task.Delay()`
3. `Task.Wait()`
4. `Task.WaitAll()`

### 问题 13

以下哪种方法可用于挂起主线程的执行，直到所有后台任务执行完毕？

1. `Thread.Sleep()`
2. `Task.WaitAll()`
3. `Task.Wait()`
4. `Thread.Join()`

### 问题 14

如何链接任务的执行，使得每个后续任务在前一个任务完成时运行？你会使用哪种方法？

1. `task.ContinueWith()`
2. `Task.Wait()`
3. `Task.Run()`
4. `Thread.Join()`

### 问题 15

在 `switch` 语句中，当没有 case 值满足条件时，你会使用哪个关键字来编写代码？

1. `else`
2. `default`
3. `return`
4. `yield`

### 问题 16

`foreach` 循环只能运行在：

1. 任何东西上
2. 集合上
3. 常量值上
4. 静态值上

### 问题 17

哪个关键字用于从方法向调用代码返回单个值？

1. `yield`
2. `return`
3. `break`
4. `continue`

### 问题 18

以下哪个集合是线程安全的？

1. `Dictionary<K,V>`
2. `Stack<T>`
3. `ConcurrentDictionary<K,V>`
4. `Queue`

### 问题 19

当运行一个返回值的长时间运行的异步操作时，使用哪个关键字来等待并获取结果？

1. `await`
2. `yield`
3. `return`
4. `async`

### 问题 20

以下哪项是使用异步 lambda 表达式的正确语法？

1. `Task task = async () => { … };`
2. `Task<Task> task = async () => { … };`
3. `Func<Task> task = async () => { … };`
4. `Action<Task> task = async (t) => { … };`

### 问题 21

假设你正在开发一个应用程序，并且想要创建一个线程安全的代码块来执行。你会使用以下哪个代码块来编写代码？

```
A)
object o = new object();
lock (o)
{
...
}
B)
object o = new object();
lock (typeof(o))
{
...
}
C)
lock (new object ())
{
...
}
D)
lock
{
...
}
```

### 问题 22

假设你正在创建一个方法，该方法抛出了一个新异常，同时也抛出了一个内部异常。请参考以下代码：

```
01\. private void myMethod(int i)
02\. {
03\.    try
04\.    {
05\.        ...
06\.    }
07\.    catch (ArgumentException ex)
08\.    {
09.
10\.    }
11\. }
```

你必须保留新异常的堆栈跟踪，并且还要抛出内部异常；你会在第 09 行使用哪个代码语句？

1. `throw ex;`
2. `throw new Exception("Unexpected Error", ex);`
3. `throw;`
4. `throw new Exception(ex);`

### 问题 23

你正在创建一个包含许多并行运行线程的应用程序。你需要递增一个整数变量 `i`。你如何以原子操作的方式递增它？

```
A)
int i = 0;
Interlocked.Increment(ref i);
B)
int i = 0;
Interlocked.Increment(i);
C)
int i = 0;
i++;
D)
int i = 0;
Interlocked.Increment(out i);
```

### 问题 24

任务的哪个属性或方法可以用作 `await` 关键字的替代方案？

1. `Result`
2. `Wait()`
3. `WaitAll()`
4. `Delay()`

### 问题 25

假设你正在创建一个应用程序，该应用程序需要一个委托，该委托可以持有对一个方法的引用，该方法返回 `bool` 并接受一个整数参数。你将如何定义该委托？

1. `delegate bool myDelegate(int i, int j);`
2. `delegate bool (int i, int j);`
3. `delegate myDelegate(int i, int j);`
4. `delegate bool myDelegate(int i);`

### 答案

1. B
2. A
3. B
4. A
5. A
6. A
7. D
8. C
9. B
10. A
11. A
12. B
13. B
14. A
15. B
16. B
17. B
18. C
19. A
20. C
21. A
22. B
23. A
24. A
25. A

## 目标 2：创建和使用类型

### 问题 1

假设你正在创建一个应用程序；在应用程序中，你需要创建一个可以通过使用可变数量的参数来调用的方法。你应该使用什么？

1. 派生类
2. 接口
3. 枚举
4. 方法重载

### 问题 2

你正在开发一个包含以下代码段的应用程序：

```
interface ILion
{
void Run();
}
interface IMan
{
void Run();
}
```

你需要在一个名为 `Animal` 的派生类中实现这两个 `Run()` 方法，该类使用每个接口的 `Run()` 方法。

你应该使用哪两个代码段？

```
A)
var animal = new Animal();
((ILion, IMan)animal).Run();
B)
class Animal : ILion, IMan
{
public void IMan.Run()
{
...
}
public void ILion.Run()
{
...
}
}
C)
class Animal : ILion, IMan
{
void IMan.Run()
{
...
}
void ILion.Run()
{
...
}
}
D)
var animal = new Animal();
((ILion)animal).Run();
((IMan)animal).Run();
E)
var animal = new Animal();
animal.Run(ILion);
animal.Run(IMan);
F)
var animal = new Animal();
animal.Run();
```

### 问题 3

你正在创建一个接收以下格式 JSON 数据的应用程序：

```
{
"Name" : "Ali",
"Age" : "22",
"Languages": ["Urdu", "English"]
}
```

该应用程序包含以下代码段：

```
01\. public class Person
02\. {
03\.     public string Name { get; set; }
04\.     public int Age { get; set; }
05\.     public string[] Languages { get; set; }
06\. }
07\. public static Person ConvertToPerson(string json)
08\. {
09\.     var ser = new JavaScriptSerializer();
10.
11\. }
```

你需要确保 `ConvertToName()` 方法将 JSON 输入字符串作为 `Name` 对象返回。你应该在第 10 行插入哪个代码段？

1. `Return ser.ConvertToType<Person>(json);`
2. `Return ser.DeserializeObject(json);`
3. `Return ser.Deserialize<Person>(json);`
4. `Return (Person)ser.Serialize(json);`

### 问题 4

你正在开发一个应用程序。该应用程序通过一个名为 `WriteObject` 的方法将 `Person` 对象转换为字符串。`WriteObject()` 方法接受两个参数：一个 `Person` 对象和一个 `XmlObjectSerializer` 对象。

该应用程序包含以下代码：

```
01\. public enum Gender
02\. {
03\.     Male,
04\.     Female,
05\.     Others
06\. }
07\. [DataContract]
08\. public class Person
09\. {
10\.     [DataMember]
11\.     public string Name { get; set; }
12\.     [DataMember]
13\.     public Gender Gender { get; set; }
14\. }
15\. void Demo()
16\. {
17\.     var person = new Person { Name = "Ali", Gender = Gender.Male };
18\.     Console.WriteLine(WriteObject(person,
19.
20\.     ));
21\. }
```

你需要将 `Person` 对象序列化为 JSON 对象。你应该在第 19 行插入哪个代码段？

1. `new DataContractSerializer(typeof(Person))`
2. `new XmlSerializer(typeof(Person))`
3. `new NetDataContractSenalizer()`
4. `new DataContractJsonSerializer(typeof(Person))`



### 问题 5

假设你正在开发一个使用以下 C# 代码的应用程序：

```
01. public interface IPerson
02. {
03.     string Name { get; set; }
04. }
05.
06. void Demo(object obj)
07. {
08.
09.     if(person != null)
10.     {
11.         System.Console.WriteLine(person.Name);
12.     }
13. }
```

`Demo()` 方法在将 `obj` 对象转换为 `IPerson` 接口或访问 `Data` 属性时不得抛出任何异常。你需要满足这些要求。应在第 08 行插入哪段代码？

1.  `var person = (IPerson)obj;`
2.  `dynamic person = obj;`
3.  `var person = obj is IPerson;`
4.  `var person = obj as IPerson;`

### 问题 6

假设你正在创建一个管理人员信息的应用程序。该应用程序包含一个名为 `Person` 的类和一个名为 `Save` 的方法。`Save()` 方法必须是强类型的。它只允许接受继承自 `Person` 类且使用无参构造函数的类型。

你需要实现 `Save()` 方法。应该使用哪段代码？

```
A)
public static void Save(T target) where T: new(), Person
{
...
}
B)
public static void Save(T target) where T: Person
{
...
}
C)
public static void Save(T target) where T: Person, new()
{
...
}
D)
public static void Save(Person person)
{
...
}
```

### 问题 7

假设你正在开发一个包含名为 `Car` 和 `Vehicle` 的类以及名为 `IVehicle` 的接口的应用程序。`Car` 类必须满足以下要求：

- 它必须要么继承自 `Vehicle` 类，要么实现 `IVehicle` 接口。
- 它必须能被应用程序中的其他类继承。

你需要确保 `Car` 类满足要求。可以使用哪两段代码来实现此目标？

```
A)
sealed class Car : Vehicle
{
...
}
B)
abstract class Car: Vehicle
{
...
}
C)
sealed class Car : IVehicle
{
...
}
D)
abstract class Car : IVehicle
{
}
```

### 问题 8

假设你正在创建一个应用程序，该应用程序将 `"1"` 值与一个字符串连接一百万次。以下哪段代码能最大限度地减少完成时间并完成一百万次字符串连接？

```
A)
string str = "";
for (int i = 0; i < 1000000; i++)
{
str = string.Concat(str, "1");
}
return str;
B)
var str = new StringBuilder();
for (int i = 0; i < 1000000; i++)
{
str.Append("1");
}
return str.ToString();
C)
var str = null;
for (int i = 0; i < 1000000; i++)
{
str = str + "1";
}
return str.ToString();
D)
var str = null;
for (int i = 0; i < 1000000; i++)
{
str += "1";
}
return str.ToString();
```

### 问题 9

你正在创建一个名为 `Person` 的类。该类有一个名为 `FirstName` 的字符串属性。

```
01. class Person
02. {
03.     public string FirstName
04.     {
05.         get;
06.         set;
07.     }
08. }
```

`FirstName` 属性值只能由 `Person` 类内部或从 `Person` 类派生的类中的代码访问和修改。你应该执行哪两个操作？

1.  将第 05 行替换为 `protected get;`
2.  将第 06 行替换为 `private set;`
3.  将第 03 行替换为 `public string EmployeeType`
4.  将第 05 行替换为 `private get;`
5.  将第 03 行替换为 `protected string EmployeeType`
6.  将第 06 行替换为 `protected set;`

### 问题 10

你将如何转换以下值？

```
01. float ft;
02. object o = ft;
03.
04. Console.WriteLine(i);
```

你需要确保应用程序在无效转换时不会抛出异常。应在第 03 行插入哪段代码？

1.  `int i = (int)(float)o;`
2.  `int i = (int)o;`
3.  `int i = o;`
4.  `int i = (int)(double)o;`

### 问题 11

你需要转换一个以字符串格式输入的日期值，并且需要将其解析为 `DateTime` 并转换为协调世界时 (UTC)。代码不得导致抛出异常。应该使用哪段代码？

```
A)
string strDate = "";
bool ValidDate = DateTime.TryParse(strDate,
CultureInfo.CurrentCulture,
DateTimeStyles.AdjustToUniversal | DateTimeStyles.AssumeLocal,
out ValidatedDate);
B)
string strDate = "";
bool ValidDate = DateTime.TryParse(strDate,
CultureInfo.CurrentCulture,
DateTimeStyles.AssumeLocal,
out ValidatedDate);
C)
bool validDate = true;
try
{
ValidatedDate = DateTime.Parse(strDate);
}
catch
{
validDate = false;
}
D)
ValidatedDate = DateTime.ParseExact(strDate, "g",
CultureInfo.CurrentCulture,
DateTimeStyles.AdjustToUniversal
| DateTimeStyles.AdjustToUniversal);
```

### 问题 12

假设你正在开发一个包含执行长时间运行过程的对象应用程序。你需要确保垃圾回收器在该过程完成之前不会释放该对象的资源。应该使用哪种垃圾回收器方法？

1.  `WaitForFullGCComplete()`
2.  `WaitForFullGCApproach()`
3.  `KeepAlive()`
4.  `WaitForPendingFinalizers()`

### 问题 13

你如何确保类库程序集具有强名称？你应该怎么做？

1.  使用 `gacutil.exe` 命令行工具。
2.  使用 `xsd.exe` 命令行工具。
3.  使用 `aspnet_regiis.exe` 命令行工具。
4.  使用程序集属性。

### 问题 14

你正在开发一个包含以下代码段的应用程序：

```
01. class A { }
02. class B : A { }
03. class C
04. {
05.     void Demo(object obj) { Console.WriteLine("Demo(obj)");}
06.     void Demo(C c) { Console.WriteLine("Demo(C)");}
07.     void Demo(A a) { Console.WriteLine("Demo(A)");}
08.     void Demo(B b) { Console.WriteLine("Demo(B)");}
09.
10.     void Start()
11.     {
12.         object o = new B();
13.         Demo(o);
14.     }
15. }
```

你需要确保运行 `Demo(B b)` 方法。应该用哪段代码替换第 13 行？

1.  `Demo((B)o);`
2.  `Demo(new B(o));`
3.  `Demo(o is B);`
4.  `Demo((A)o);`

### 问题 15

你如何确保垃圾回收器在该过程完成之前不会释放该对象的资源？应该使用哪种垃圾回收器方法？

1.  `WaitForFullGCComplete()`
2.  `SuppressFinalize()`
3.  `collect()`
4.  `RemoveMemoryPressure()`

### 问题 16

程序集的以下哪种方法用于获取所有类型？

1.  `GetTypes()`
2.  `GetType()`
3.  `ToTypeList()`
4.  `Types()`

### 问题 17

以下哪个关键字用于动态变量？

1.  `var`
2.  `dynamic`
3.  `const`
4.  `static`

### 问题 18

应该使用什么来封装数组对象？

1.  索引器
2.  属性
3.  事件
4.  私有数组

### 问题 19

你应该如何创建整数的扩展方法？

```
A)
static class ExtensionClass
{
public static void ExtensionMethod(this int i)
{
//do code
}
}
B)
static class ExtensionClass
{
public static void ExtensionMethod(int i)
{
//do code
}
}
C)
class ExtensionClass
{
public static void ExtensionMethod(this int i)
{
//do code
}
}
D)
static class ExtensionClass
{
public void ExtensionMethod(this int i)
{
//do code
}
}
```

### 问题 20

哪个关键字用于检查或比较一种类型与另一种类型？

1.  `as`
2.  `is`
3.  `out`
4.  `in`

### 问题 21

你如何以一种在错误转换时不会产生异常的方式将一种类型解析为另一种类型？

1.  `as`
2.  `is`
3.  `out`
4.  `in`

### 问题 22

在 C# 中创建自定义集合时，必须实现以下哪个接口？

1.  `IUnkown`
2.  `IEnumerable`
3.  `IComparable`
4.  `IDisposable`

### 问题 23

以下哪个接口用于管理非托管资源？

1.  `IUnkown`
2.  `IEnumerable`
3.  `IComparable`
4.  `IDisposable`

### 问题 24

创建自定义属性时，必须继承哪个类？

1.  `Exception`
2.  `Attribute`
3.  `Serializable`
4.  `IEnumerable`

### 问题 25

哪个语句用于自动移除不必要的资源？

1.  `using`
2.  `switch`
3.  `Uncheck`
4.  `Check`



### 答案

1.  D
2.  B, D
3.  C
4.  D
5.  D
6.  C
7.  B, D
8.  B
9.  B, E
10. A
11. A
12. C
13. D
14. A
15. B
16. A
17. B
18. A
19. A
20. B
21. A
22. B
23. D
24. B
25. A

## 目标 3：调试应用程序并实现安全性

### 问题 1

你需要为应用程序程序集创建一个唯一标识。为此，应包含哪两个属性？

1.  `AssemblyTitleAttribute`
2.  `AssemblyCultureAttribute`
3.  `AssemblyVersionAttribute`
4.  `AssemblyKeyNameAttribute`
5.  `AssemblyFileVersion`

### 问题 2

你正在开发一个需要加密高度敏感数据的应用程序。你应该使用哪种算法？

1.  `DES`
2.  `Aes`
3.  `TripleDES`
4.  `RC2`

### 问题 3

你需要开发一个可以被可变数量参数调用的方法。该方法被称为：

1.  方法重写
2.  方法重载
3.  抽象方法
4.  虚方法

### 问题 4

你需要创建一个 `Load` 类，并满足以下要求：

-   包含一个表示 `Loan` 实例利率的成员。
-   允许外部代码为利率成员赋值。
-   限制可分配给利率成员的值范围。

为了满足这些要求，你将如何实现利率成员？

1.  public static 属性
2.  public 属性
3.  public static 字段
4.  protected 字段

### 问题 5

你正在为项目创建一个库（`.dll` 文件）。你需要使其成为强类型程序集。你应该怎么做？

1.  在构建应用程序时使用 `csc.exe /target:Library` 选项
2.  使用 `AL.exe` 命令行工具
3.  使用 `aspnet_regiis.exe` 命令行工具
4.  使用 `EdmGen.exe` 命令行工具

### 问题 6

你需要创建一个满足以下要求的程序：

-   在调试模式下，控制台输出必须显示 `Entering Release Mode`。
-   在发布模式下，控制台输出必须显示 `Entering Debug Mode`。

你应该使用哪个代码段？

```
A) if DEBUG.DEFINED
Console.WriteLine(“Entering Release Mode”);
else
Console.WriteLine(“Entering Debug Mode”);
B) if RELEASE.DEFINED
Console.WriteLine(“Entering Debug Mode”);
else
Console.WriteLine(“Entering Release Mode”);
C) #if DEBUG
Console.WriteLine(“Entering Release Mode”);
#elif RELEASE
Console.WriteLine(“Entering Debug Mode”);
D) #if DEBUG
Console.WriteLine(“Entering Debug Mode”);
#elif RELEASE
Console.WriteLine(“Entering Release Mode”);
```

### 问题 7

你需要在服务器上创建一个名为 `mySource` 的事件源和一个名为 `myLog` 的自定义日志。你需要将 `Hello` 信息事件写入自定义日志。

你应该使用哪个代码段？

```
A) EventLog Log=new EventLog(){Source=”mySource”};
Log.WriteEntry(“Hello”,EventLogEntryType.Information);
B) EventLog Log=new EventLog(){Source=”myLog”};
Log.WriteEntry(“Hello”,EventLogEntryType.Information);
C) EventLog Log=new EventLog(){Source=”System”};
Log.WriteEntry(“Hello”,EventLogEntryType.Information);
D) EventLog Log=new EventLog(){Source=”Application”};
Log.WriteEntry(“Hello”,EventLogEntryType.Information);
```

### 问题 8

你有一个 `ExceptionLogger` 类及其方法 `LogExecption`，该方法用于记录异常。你需要记录所有发生的异常，并重新抛出原始异常，包括整个异常堆栈。

针对上述要求，你应该使用哪个代码段？

```
A) Catch(Exception ex)
{
ExceptionLogger.LogException(ex);
throw;
}
B) Catch(Exception ex)
{
ExceptionLogger.LogException(ex);
throw ex;
}
C) Catch(Exception)
{
ExceptionLogger.LogException();
throw;
}
D) Catch(Exception )
{
ExceptionLogger.LogException(ex);
throw ex;
}
```

### 问题 9

你有以下代码片段：

```
If(! PerformanceCounterCategory.Exists(“CounterExample”))
{
Var counters=new CounterCreationDataCollection();
Var counter1=new CounterCreationData
{
CounterName=”Counter1”,
CounterType=PerformanceCounterType.SampleFraction
};
Var counter2=new CounterCreationData
{
CounterName=”Counter2”
};
Counters.Add(counter1);
Counters.Add(counter2);
PerformanceCounterCategory.Create(“CounterExample”,””,PerformanceCounterCategoryType.MultiInstance,counters);
}
```

你需要确保 `counter1` 可用于性能监视器。你应该使用哪个代码段？

1.  `CounterType=PerformanceCounterType.RawBase`
2.  `CounterType=PerformanceCounterType.AverageBase`
3.  `CounterType=PerformanceCounterType.SampleBase`
4.  `CounterType=PerformanceCounterType.CounterMultiBase`

### 问题 10

你需要将程序集安装到 GAC 中。你应该采取哪个操作？

1.  使用程序集注册工具 (`regasm.exe`)
2.  使用强名称工具 (`sn.exe`)
3.  使用 Microsoft 注册服务器 (`regsvr32.exe`)
4.  使用全局程序集缓存工具 (`gacutil.exe`)
5.  使用 Windows Installer 2.0

### 问题 11

你需要验证一个格式为 `333-456` 的字符串。你应该选择哪种模式？

1.  `@"\d\d-\d\d"`
2.  `@"\n{3}-\n{3}"`
3.  `@"[0-9]+-[0-9]"`
4.  `@"\d{3}-\d{3}"`

### 问题 12

你将如何抛出异常以保留堆栈跟踪信息？

1.  `throw;`
2.  `throw new Exception();`
3.  `throw e;`
4.  `return new Exception();`

### 问题 13

应用程序需要加密高度敏感的数据。你应该使用哪种算法？

1.  `DES`
2.  `Aes`
3.  `TripleDES`
4.  `RC2`

### 问题 14

你正在开发一个传输大量数据的应用程序。你需要确保数据完整性。你应该使用哪种算法？

1.  `RSA`
2.  `HMACSHA256`
3.  `Aes`
4.  `RNGCryptoServiceProvider`

### 问题 15

加盐哈希是通过以下哪种方式完成的？

1.  将数据与随机值合并并执行密码学操作
2.  将数据与随机值合并并执行密码分析
3.  将数据与随机值合并并执行加密
4.  将数据与随机值合并并执行哈希

### 问题 16

创建强名称密钥需要以下哪个命令？

1.  `sn -k {assembly_name}.snk`
2.  `sn k {assembly_name}.snk`
3.  `gacutil -i {assembly_name}.snk`
4.  `gacutil i {assembly_name}.snk`

### 问题 17

以下哪种方法用于获取当前程序集的信息？

1.  `Assembly.GetExecutingAssembly();`
2.  `Assembly.GetExecutedAssembly();`
3.  `Assembly.GetCurrentAssembly();`
4.  `Assembly.ExecutingAssembly();`

### 问题 18

哪些 `bindingflags` 对于获取私有数据实例有用？

1.  `BindingFlags.NonPublic | BindingFlags.Instance`
2.  `BindingFlags.Private | BindingFlags.Instance`
3.  `BindingFlags.NonPrivate | BindingFlags.NonStatic`
4.  `BindingFlags.Private | BindingFlags.NonStatic`

### 问题 19

在发布模式下，应优先使用哪个类进行跟踪？

1.  `Debug`
2.  `Trace`
3.  `TraceSource`
4.  以上所有

### 问题 20

要构建一个项目，你需要哪个版本的 PDB 文件？

1.  上一个构建版本
2.  任何构建版本
3.  当前解决方案文件
4.  相同的构建版本

### 问题 21

如果你对问题毫无头绪，哪种方法最容易找到问题所在？

1.  使用分析器
2.  手动分析
3.  使用性能计数器
4.  调试

### 问题 22

你需要验证一个 XML 文件。你会使用什么？

1.  `XSD`
2.  `RegEx`
3.  `StringBuilder`
4.  `JavaScriptSerializer`

### 问题 23

你需要将数据发送给接收者，并且不希望任何人篡改你的数据。你会使用什么？

1.  `X509Certificate2.SignHash`
2.  `RSACryptoServiceProvider.Enrypt`
3.  `UnicodeEncoding.GetBytes`
4.  `Marshal.ZeroFreeBSTR`



### 问题 24

你正在开发一个将被服务器应用程序使用的程序集。你希望尽可能平滑地完成此程序集的更新过程。你会采取哪些步骤？

1.  创建 WinMD 程序集
2.  将程序集部署到 GAC
3.  使用存储名称对程序集进行签名
4.  延迟签名程序集

### 问题 25

你想要配置应用程序以输出更多跟踪数据。你会使用哪个配置设置？

1.  侦听器
2.  筛选器
3.  开关
4.  跟踪

### 答案

1.  B, C
2.  B
3.  B
4.  B
5.  B
6.  C
7.  A
8.  A
9.  C
10. D, E
11. D
12. A
13. B
14. B
15. D
16. A
17. A
18. A
19. C
20. D
21. A
22. A
23. A, C
24. B
25. C

## 目标 4：实现数据访问

### 问题 1

假设你正在开发一个包含以下代码的应用程序：

```
List list = new List
{
80,
75,
60,
55,

};
```

你需要从列表中检索所有大于 60 的数字。应该使用哪段代码？

```
A)
var result = from i in list
where i > 60
select i;
B)
var result = list.Take(60);
C)
var result = list.First(i => i > 80);
D)
var result = list.Any(i => i > 80);
```

### 问题 2

假设你正在开发一个需要从文件中读取数据然后释放文件资源的应用程序。应该使用哪段代码片段？

```
A)
string data;
using (StreamReader readfile = new StreamReader("data.txt"))
{
while ((data = readfile.ReadLine()) != null)
{
Console.WriteLine(data);
}
}
B)
string data;
StreamReader readfile = null;
using ( readfile = new StreamReader("data.txt"))
{
while ((data = readfile.ReadLine()) != null)
{
Console.WriteLine(data);
}
}
C)
string data;
StreamReader readfile = new StreamReader("data.txt");
while ((data = readfile.ReadLine()) != null)
{
Console.WriteLine(data);
}
D)
string data;
StreamReader readfile = null;
try
{
readfile = new StreamReader("data.txt");
while ((data = readfile.ReadLine()) != null)
{
Console.WriteLine(data);
}
readfile.Close();
readfile.Dispose();
}
finally
{
}
```

### 问题 3

假设你有一个 `List<Person> people = new List<Person>();`。你需要创建一个扩展方法，该方法能从 `people` 列表中返回每页可以显示的正确数量的 `Person` 对象，并且每页具有统一的大小。应该使用哪段代码片段？

```
A)
Public static IEnumerable Page(IEnumerable source, int page, int pagesize)
{
return source.Take((pagesize - 1) * page).Skip(pagesize);
}
B)
Public static IEnumerable Page(this IEnumerable source, int page, int pagesize)
{
return source.Skip((page - 1) * pagesize).Take(pagesize);
}
C)
static IEnumerable Page(IEnumerable source, int page, int pagesize)
{
return source.Skip((pagesize - 1) * page).Take(pagesize);
}
D)
Public static IEnumerable Page(this IEnumerable source, int page, int pagesize)
{
return source.Take((page - 1) * pagesize).Skip(pagesize);
}
```

### 问题 4

假设你正在创建一个包含以下代码的应用程序，该代码用于检索 JSON 数据。你需要确保代码能够验证 JSON。

```
01\. bool ValidateJSON(string json, Dictionary result)
02\. {
03.
04\.  try
05\.  {
06\.   result = serializer.Deserializer>(json);
07\.   return true;
08\.  }
09\.  catch
10\.  {
11\.   return false;
12\.  }
13\. }
```

你应该在第 03 行插入哪段代码？

1.  `var serializer = new DataContractSerializer();`
2.  `DataContractSerializer serializer = new DataContractSerializer();`
3.  `var serializer = new XmlSerializer();`
4.  `var serializer = new JavaScriptSerializer();`

### 问题 5

假设你有一个整数值的集合。你定义了一个名为 `IntegerToRemove` 的整数变量并为其赋值。你声明了一个名为 `filteredIntegers` 的数组。你必须完成以下事项：

从整数数组中移除重复的整数。将数组按从高到低的顺序排序。从整数数组中移除存储在 `integerToRemove` 变量中的整数值。

你需要创建哪个 LINQ 查询来满足要求？

```
A)
int[] filteredIntegers = integers.Where(value => value !=
integerToRemove).OrderBy(x => x).ToArray();
B)
int[] filteredIntegers = integers.Where(value => value !=
integerToRemove).OrderByDescending(x => x).ToArray();
C)
int[] filteredIntegers = integers.Distinct().Where(value => value !=
integerToRemove).OrderByDescending(x => x).ToArray();
D)
int[] filteredIntegers = integers.Distinct()
.OrderByDescending(x => x).ToArray();
```

### 问题 6

一个应用程序包含以下代码：

```
01\. class Person
02\. {
03\.     public string Name { get; set; }
04\.     public int Age { get; set; }
05\. }
06\. static IEnumerable GetPersons(string sqlConnectionString)
07\. {
08\.     var people = new List();
09\.     SqlConnection sqlConnection = new SqlConnection(sqlConnectionString);
10\.       using (sqlConnection)
11\.        {
12\.            SqlCommand sqlCommand = new SqlCommand("Select Name, Age From
13\.            Persons", sqlConnection);
14.
15\.            using (SqlDataReader sqlDataReader = sqlCommand.ExecuteReader())
16\.            {
17.
18\.                {
19\.                    Person person = new Person();
20\.                    person.Name = (string)sqlDataReader["Name"];
21\.                    person.Age = (int)sqlDataReader["Age"];
22.
23\.                    people.Add(person);
24\.                }
25\.            }
26\.        }
27\.        return people;
28\. }
```

`GetPersons()` 方法必须满足以下要求：

1.  连接到 Microsoft SQL Server 数据库。
2.  创建 `Animal` 对象并用数据库中的数据填充它们。

你应该执行哪两个操作？

1.  在第 17 行插入以下代码段：

    ```
    while(sqlDataReader.NextResult())
    ```

2.  在第 14 行插入以下代码段：

    ```
    sqlConnection.Open();
    ```

3.  在第 14 行插入以下代码段：

    ```
    sqlConnection.BeginTransaction();
    ```

4.  在第 17 行插入以下代码段：

    ```
    while(sqlDataReader.Read())
    ```

5.  在第 17 行插入以下代码段：

    ```
    while(sqlDataReader.GetValues())
    ```

### 问题 7

你正在使用 ADO.NET Entity Framework 从 MS SQL Server 的数据库中检索数据。假设你有以下代码片段：

```
01\.   public DataTime? OrderDate;
02\.    IQueryable GetOrderByYear(int year)
03\.    {
04\.       using (var context = new NortwindEntities())
05\.        {
06\.            var orders = from order in context.Orders;
07.
08\.                         select order;
09\.            return orders.ToList().AsQueryable();
10\.        }
11\.    }
```

你需要确保满足以下要求：

1.  仅返回 `OrderDate` 值不为 null 的订单。
2.  仅返回 `OrderDate` 属性中指定的年份或之后年份的订单。

你应该在第 07 行插入哪段代码？

1.  `Where order.OrderDate.Value != null && order.OrderDate.Value.Year > = year`
2.  `Where order.OrderDate.Value = = null && order.OrderDate.Value.Year = = year`
3.  `Where order.OrderDate.HasValue && order.OrderDate.Value.Year = = year`
4.  `Where order.OrderDate.Value.Year = = year`



### 问题 8

假设你正在编写一个名为 `ReadFile` 的方法，该方法从文件中读取数据。你必须确保 `ReadFile` 方法满足以下要求：

1.  它不得对数据文件进行任何更改。
2.  它必须允许其他进程访问该数据文件。如果应用程序尝试打开一个不存在的文件，它不得抛出异常。

你应该使用哪段代码？

1.  `var fs = File.Open(Filename, FileMode.OpenOrCreate, FileAccess.Read, FileShare.ReadWrite);`
2.  `var fs = File.Open(Filename, FileMode.Open, FileAccess.Read, FileShare.ReadWrite);`
3.  `var fs = File.Open(Filename, FileMode.OpenOrCreate, FileAccess.Read, FileShare.Write);`
4.  `var fs = File.ReadAllLines(Filename);`
5.  `var fs = File.ReadAllBytes(Filename);`

### 问题 9

你正在创建一个将数据转换为多种输出格式的应用程序；它包含以下代码片段。

```
01\.    class TabDelimitedFormatter : IFormatter
02\.    {
03\.        readonly Func suffix =
04\.            col => col % 2 == 0 ? '\n' : '\t';
05\.        public string Output(IEnumerator iterator, int size)
06\.        {
07.
08\.        }
09\.    }
10\.    interface IFormatter
11\.    {
12\.        string Output(IEnumerator iterator, int size);
13\.    }
```

你需要最小化 `GetOutput()` 方法的完成时间。你应该在第 07 行插入哪段代码？

```
A)
string output = null;
for(int i = 1; iterator.MoveNext(); i++)
{
output = string.Concat(output, iterator.Current, suffix(i));
}
B)
var output = new StringBuilder();
for(int i = 1; iterator.MoveNext(); i++)
{
output.Append(iterator.Current);
output.Append(suffix(i));
}
C)
string output = null;
for(int i = 1; iterator.MoveNext(); i++)
{
output = output + iterator.Current + suffix(i);
}
D)
string output = null;
for(int i = 1; iterator.MoveNext(); i++)
{
output += iterator.Current + suffix(i);
}
```

### 问题 10

你正在开发一个名为 `Person` 的类。请参见以下代码片段：

```
01\.   class People
02\.   {
03\.       Dictionary people = new Dictionary();
04\.       public void Add(string name, int age)
05\.       {
06\.           people.Add(name, age);
07\.       }
08.
09\.   }
```

它有以下单元测试：

```
public void UnitTest1()
{
People people = new People();
people.Add("Ali", 22);
people.Add("Sundus", 21);
int expectedAge = 21;
int actualAge = people["Sundus"];
Assert.AreEqual(expectedAge, actualAge);
}
```

你需要确保单元测试能够通过。你应该在第 08 行插入哪段代码？

```
A)
public Dictionary People
{
get { return people; }
}
B)
public int this[string name]
{
get
{
return people[name];
}
}
C)
public Dictionary People = new Dictionary();
D)
public int salary(string name)
{
return people[name];
}
```

### 问题 11

你正在创建一个使用名为 `Person` 的类的应用程序。该类使用了 `DataContractAttribute` 特性进行修饰。该应用程序包含以下代码片段：

```
01\.   MemoryStream WritePerson(Person person)
02\.   {
03\.       var ms = new MemoryStream();
04\.       var binary = XmlDictionaryWriter.CreateBinary(ms);
05\.       var ser = new DataContractSerializer(typeof(Person));
06\.       ser.WriteObject(binary, person);
07.
08\.       return ms;
09\.   }
```

你需要确保整个 `Person` 对象被序列化到内存流对象中。你应该在第 07 行插入哪段代码？

1.  `binary.WriteEndDocument();`
2.  `binary.WriteEndDocumentAsync();`
3.  `binary.WriteEndElementAsync();`
4.  `binary.Flush();`

### 问题 12

你需要选择一个集合类型，该类型在内部为每个集合项存储一个键和一个值，根据键的升序向迭代器提供对象，并确保可以通过从零开始的索引或键来访问项。你应该使用哪种集合类型？

1.  `SortedList`
2.  `Queue`
3.  `Array`
4.  `HashTable`

### 问题 13

你需要将值存储在一个集合中。这些值必须按照它们被添加到集合的顺序存储。这些值必须以先进先出的顺序访问。

你应该使用哪种类型的集合？

1.  `SortedList`
2.  `Queue`
3.  `ArrayList`
4.  `Hashtable`

### 问题 14

你正在创建一个将解析大量文本的应用程序。你需要将文本解析成单独的行，并在处理数据时最小化内存使用。你应该使用哪种对象类型？

1.  `DataContractSerializer`
2.  `StringBuilder`
3.  `StringReader`
4.  `JsonSerializer`

### 问题 15

以下两个接口中，你应该使用哪一个来遍历集合并释放非托管资源？

1.  `IEquatable`
2.  `IEnumerable`
3.  `IDisposable`
4.  `IComparable`

### 问题 16

你有一个通过执行以下代码生成的 `List` 对象：

```
List subjects = new List()
{
"English","Computer","Maths","Physics"
};
```

你有一个包含以下代码的方法：

```
01\.        bool GetSameSubjs(List subj, string searchSubj)
02\.        {
03\.            var findSubj = subj.Exists((delegate (string subjName)
04\.            {
05\.                return subjName.Equals(searchSubj);
06\.            }
07\.            ));
08\.            return findSubj;
09\.        }
```

你需要修改该方法以使用 lambda 语句。你应该如何重写该方法的第 03 行到第 06 行？

1.  `var findSubj = subj.First(x => x == searchSubj);`
2.  `var findSubj = subj.Where(x => x == searchSubj);`
3.  `var findSubj = subj.Exists(x => x.Equals(searchSubj));`
4.  `var findSubj = subj.Where(x => x.Equals(searchSubj));`

### 问题 17

你正在创建一个计算特定单词在文本文件中出现次数的应用程序。请参见以下代码片段：

```
01\.    class Demo
02\.    {
03\.        ConcurrentDictionary words =
04\.                       new ConcurrentDictionary();
05\.        public Action ProcessDir()
06\.        {
07\.            Action act = (dirInfo =>
08\.            {
09\.                var files = dirInfo.GetFiles("*.cs").AsParallel();
10\.                files.ForAll(
11\.                    fileinfo =>
12\.                    {
13\.                        var content = File.ReadAllText(fileinfo.FullName);
14\.                        var sb = new StringBuilder();
15\.                        foreach (var item in content)
16\.                        {
17\.                            sb.Append(char.IsLetter(item) ?
18\.                                item.ToString().ToLowerInvariant() : " ");
19\.                        }
20\.                        var wordlist= sb.ToString().Split(new[] { ' ' },
21\.                        StringSplitOptions.RemoveEmptyEntries);
22\.                        foreach (var word in wordlist)
23\.                        {
24.
25\.                        }
26\.                    });
27\.                var dir = dirInfo.GetDirectories()
28\.                          .AsParallel();
29\.                dir.ForAll(ProcessDir());
30\.            });
31\.            return act;
32\.        }
33\.    }
```

你需要用一个单词列表以及每个单词出现的次数来填充 `words` 对象，并且确保对 `ConcurrentDictionary` 对象的更新可以并行进行。你应该在第 24 行插入哪段代码？

```
A) words.AddOrUpdate(word, 1, (s, n) => n + 1);
B)
int value;
if(words.TryGetValue(word, out value))
{
words[word] = value++;
}
else
{
words[word] = 1;
}
C)
var value = words.GetOrAdd(word, 0);
words[word] = value++;
D)
var value = words.GetOrAdd(word, 0);
words.TryUpdate(word, value + 1, value);
```



### 问题 18

假设你有以下代码片段：

```
01\.    class Person
02\.    {
03\.        public int ID { get; set; }
04\.        public string Name { get; set; }
05\.        public int Age { get; set; }
06\.    }
07\.    Dictionary people = new Dictionary
08\.    {
09\.     {21, new Person {ID = 1, Name="Ali", Age = 22 } },
10\.     {22, new Person {ID = 2, Name="Sundus", Age = 21 } },
11\.     {23, new Person {ID = 3, Name="Asad", Age = 22 } },
12\.     {24, new Person {ID = 5, Name="Naveed", Age = 21 } },
13\.    };
14.
15\.    people.Add(24, new Person { ID = 6, Name = "Malik", Age = 10 });
```

应用程序在第 15 行失败，并显示以下错误消息：“已添加了具有相同键的项。” 你需要解决此错误。

你应该在第 14 行插入哪段代码？

1.  `if(!people.ContainsKey(24))`  
2.  `foreach (Person person in people.Values.Where(t=>t.ID !=24))`  
3.  `foreach (KeyValuePair<int, Person> key in people.Where(t=>t.Key != 24))`  
4.  `foreach (int key in people.Keys.Where(k=>k!=24))`

### 问题 19

假设你有以下代码段：

```
01\.            ArrayList arrays = new ArrayList();
02\.            int i = 10;
03\.            int j;
04\.            arrays.Add(i);
05\.            j = arrays[0];
```

你需要解决第 05 行出现的错误（“无法将类型 object 隐式转换为 int”）。你需要确保该错误被消除。你应该用哪段代码替换第 05 行？

1.  `j = arrays[0] is int;`  
2.  `j = ((List<int>)arrays) [0];`  
3.  `j = arrays[0].Equals(typeof(int));`  
4.  `j = (int) arrays[0];`

### 问题 20

假设你正在编写一个从 MS Access 2013 数据库检索数据的方法。该方法必须满足以下要求：

> 只读。能够在检索整个数据集之前使用数据。最小化系统开销和内存使用量。

你应该在方法中使用哪种类型的对象？

1.  `SqlDataAdapter`  
2.  `DataContext`  
3.  `DbDataAdapter`  
4.  `OleDbDataReader`

### 问题 21

以下哪个扩展方法用于连接两个查询？

1.  `join()`  
2.  `group()`  
3.  `skip()`  
4.  `aggregate()`

### 问题 22

以下哪个关键字用于过滤查询？

1.  `select`  
2.  `where`  
3.  `from`  
4.  `join`

### 问题 23

以下哪种集合类型用于以后进先出（LIFO）的方式检索数据？

1.  `Queue`  
2.  `HashTable`  
3.  `Stack`  
4.  `Dictionary`

### 问题 24

哪种方法用于从查询结果中返回特定数量的对象？

1.  `Take()`  
2.  `Skip()`  
3.  `Join()`  
4.  `Select()`

### 问题 25

在实体框架中，哪个类负责维护数据库引擎和 C# 代码之间的桥梁？

1.  `DbContext`  
2.  `Attribute`  
3.  `DbContextTransaction`  
4.  `DbSet`

### 答案

1.  A  
2.  A  
3.  B  
4.  D  
5.  C  
6.  B, C  
7.  A  
8.  A  
9.  B  
10.  B  
11.  A  
12.  A  
13.  B  
14.  B  
15.  B, C  
16.  C  
17.  A  
18.  A  
19.  D  
20.  D  
21.  A  
22.  B  
23.  C  
24.  A  
25.  A



