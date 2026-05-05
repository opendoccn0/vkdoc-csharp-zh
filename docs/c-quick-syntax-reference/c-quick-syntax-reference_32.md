# 30. 异步方法

## 摘要

异步方法是一种可以在执行完毕前返回的方法。任何执行可能长时间运行任务的方法（例如访问 Web 资源或读取文件）都可以设为异步，以提高程序的响应能力。这在图形应用程序中尤为重要，因为在用户界面线程上执行时间较长的任何方法都会导致程序在等待该方法完成时无响应。

## Async 和 Await

C# 5.0 中引入的 `async` 和 `await` 关键字允许使用与同步（常规）方法类似的简单结构来编写异步方法。`async` 修饰符指定该方法是异步的，因此它可以包含一个或多个 `await` 表达式。`await` 表达式由 `await` 关键字后跟一个可等待的方法调用组成。

```
async void MyAsync()
{
  System.Console.Write("A");
  await System.Threading.Tasks.Task.Delay(2000);
  System.Console.Write("C");
}
```

上述方法将同步运行，直到遇到 `await` 表达式，此时该方法被挂起，执行权返回给调用方。被等待的任务被安排在同一个线程的后台运行。在此例中，该任务是一个定时延迟，将在 2000 毫秒后完成。任务完成后，异步方法的剩余部分将继续执行。

从 `Main` 调用该异步方法将输出“AB”，延迟后输出“C”。注意此处使用了 `ReadKey` 方法，以防止控制台程序在异步方法完成前退出。

```
static void Main()
{
  new MyApp().MyAsync();
  System.Console.Write("B");
  System.Console.ReadKey();
}
```

## 异步返回类型

异步方法可以具有三种内置返回类型之一：`Task<T>`、`Task` 和 `void`。指定 `Task` 或 `void` 表示该方法不返回值，而 `Task<T>` 表示它将返回类型为 `T` 的值。与 `void` 相比，`Task` 和 `Task<T>` 类型是可等待的，因此调用方可以使用 `await` 关键字挂起自身，直到任务完成。`void` 类型主要用于定义异步事件处理程序，因为事件处理程序需要 `void` 返回类型。



### 自定义异步方法

为了异步调用一个方法，需要将其包装在另一个返回已启动任务的方法中。为了说明这一点，以下方法定义、启动并返回一个任务，该任务需要执行 2000 毫秒才能返回字母“Y”。为简洁起见，这里通过使用 lambda 表达式来定义任务。

```
using System.Threading.Tasks;
using System.Threading;
// ...

Task<string> MyTask()
{
    return Task.Run<string>( () => {
        Thread.Sleep(2000);
        return "Y";
    });
}
```

这个任务方法可以从一个异步方法中异步调用。这些方法的命名约定是在方法名后追加“Async”。本例中的异步方法会等待任务的结果，然后将其打印出来。

```
async void MyTaskAsync()
{
    string result = await MyTask();
    System.Console.Write(result);
}
```

异步方法的调用方式与常规方法相同，如下面的 `Main` 方法所示。程序的输出将是“XY”。

```
static void Main()
{
    new MyApp().MyTaskAsync();
    System.Console.Write("X");
    System.Console.ReadKey();
}
```

Mikael Olsson  
C# 快速语法参考  
10.1007/978-1-4302-6281-7  
© Apress 2013  

索引  
A  
abstract  
访问级别  
访问器  
匿名方法  
数组  
as  
程序集  
赋值运算符 (`=`)  
async  
异步方法  
await  
B  
base  
bool  
装箱  
break  
byte  
C  
catch  
char  
class  
类成员  
代码块  
逗号运算符 (`,`)  
注释  
编译  
连接运算符 (`+`)  
条件语句  
const  
约束  
构造函数  
continue  
花括号 (`{}`)  
自定义转换  
D  
数据类型  
decimal  
声明  
递减运算符 (`--`)  
default  
默认构造函数  
默认值  
define  
`#define`  
委托  
析构函数  
点运算符 (`.`)  
double  
do-while  
向下转换  
E  
`#elif`  
`#else`  
封闭类  
`#endif`  
`#endregion`  
enum  
`#error`  
转义字符  
事件  
事件处理程序  
异常处理  
explicit  
显式转换  
扩展方法  
F  
false  
字段  
字段初始化器  
finally  
float  
for  
foreach  
G  
垃圾回收器  
泛型  
goto  
H  
hello world  
I  
IDE  
if  
`#if`  
implicit  
递增运算符 (`++`)  
索引器  
继承  
初始化  
内部类  
实例  
实例成员  
实例化  
int  
接口  
internal  
调用列表  
调用  
is  
迭代  
J, K  
交错数组  
L  
lambda 表达式  
lambda 运算符 (`=>`)  
`#line`  
逻辑与 (`&&`)  
逻辑非 (`!`)  
逻辑或 (`||`)  
long  
循环  
M  
`Main` 方法  
方法  
方法重载  
取模运算符 (`%`)  
多播委托  
多维数组  
N  
命名参数  
命名空间  
new  
null  
可为空类型  
空合并运算符 (`??`)  
O  
对象  
对象初始化器  
运算符  
运算符重载  
可选参数  
out  
override  
P, Q  
params  
partial  
预处理器  
private  
属性  
protected  
protected internal  
public  
发布者  
R  
readonly  
矩形数组  
重定义  
ref  
引用类型  
`#region`  
return  
S  
sbyte  
作用域  
sealed  
分号 (`;`)  
short  
签名  
简单类型  
static  
字符串  
StringBuilder  
struct  
订阅者  
switch  
T  
三元运算符 (`?:`)  
this  
throw  
顶级成员  
`ToString`  
true  
try  
U  
uint  
ulong  
拆箱  
`#undef`  
向上转换  
ushort  
using  
V  
值  
值类型  
变量  
逐字字符串  
virtual  
void  
W, X, Y, Z  
`#warning`  
where  
while  
`WriteLine`
