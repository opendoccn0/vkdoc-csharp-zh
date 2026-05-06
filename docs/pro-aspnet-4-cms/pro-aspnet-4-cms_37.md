# 将类型信息打印到控制台
fNumType
sNumType
tNumType
```

**注意** 在清单 7-2 中，`clr.AddReference("System")` 调用并非必需；只需导入 `clr` 模块即可暴露类型信息。我将其包含在内仅作为演示如何执行此步骤的示例。

**图 7–3.** 转换为 `System` 中定义的 .NET 类型

**提示** 在将这些类型赋值给变量后，你可以对它们进行条件检查，或检查其他属性以做出程序流程决策。给定清单 7-2 中的 `fNumType` 变量，我们可以声明 `Console.WriteLine("(0}", fNumType.IsValueType)`，这将返回 `"True"`，因为 `Int32` 是 .NET Framework 中的值类型。这是非常有用的技术的基础，用于在需要条件分支时评估传入参数和属性；例如，如果方法传入一个 `System.Enum`，则执行一个分支。如果提供了 `System.Double`，则执行另一个分支。

此功能是 .NET 中所有值类型和引用类型都直接或间接继承自 `Object` 类型的直接结果。有关此主题的更多信息，请查阅 MSDN 库中关于 `Object` 类型的条目，网址为 `http://msdn.microsoft.com/en-us/library/system.object_members%28VS.100%29.aspx`。

### 创建类和控制作用域

没有特定的作用域控制字符，IronPython 依靠空白和缩进来控制类、方法和变量的作用域。考虑清单 7-3 中的类定义；注意方法的作用域由缩进级别定义。`ScopeTest` 类代表最宽泛的包含作用域；其中的任何方法或属性都通过其缩进来表示。清单底部的实例化与类定义处于相同的缩进级别；因此，它存在于类本身的作用域之外。

图 7-4 展示了清单 7-3 的输出。

**清单 7–3.** 通过空白和缩进演示作用域控制

```
from System import *

