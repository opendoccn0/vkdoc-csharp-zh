# 注意

`Thread` 和 `Timeout` 类位于 `mscorlib.dll` 程序集中，这与更大的框架中相同。在新建的 .NET Micro Framework 项目中，系统会自动添加对该程序集的引用，就像添加 `Microsoft.SPOT.Native.dll` 程序集一样。

### 设置和获取系统时间与时区

在 .NET Micro Framework 中，查询本地系统时间和时区信息的方式与完整版 .NET Framework 类似。此外，你还可以使用 .NET Micro Framework 设置本地系统时间和时区。而在 Windows 上运行的完整版 .NET Framework 则无法进行设置，因为时间是在 Windows 外壳程序下更改的。

你可以通过 `Microsoft.SPOT.Hardware` 命名空间中的 `Utility` 类的 `SetLocalTime` 方法来更改 .NET Micro Framework 应用程序中的本地系统时间，并使用 `Microsoft.SPOT` 命名空间中的 `ExtendedTimeZone` 类来设置时区。`Microsoft.SPOT.ExtendedTimeZone` 类继承自 `System.TimeZone` 类。

要更改时区，需通过 `Microsoft.SPOT.TimeZoneId` 枚举来指定新的时区。

所有这些类——`Microsoft.SPOT.Hardware.Utility`、`Microsoft.SPOT.ExtendedTimeZone` 和 `Microsoft.SPOT.TimeZoneId`——都位于 `Microsoft.SPOT.Native.dll` 程序集中。

清单 4-4 中的 .NET Micro Framework 应用程序演示了这些功能。

**清单 4-4.** *使用系统时间和时区*

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace LocalTimeSample
{
    public class Program
    {
        public static void Main()
        {
            Debug.Print("Local Time: " + DateTime.Now.ToString());
            DateTime newLocalTime = new DateTime(2007, 1, 2, 3, 4, 5);
            Utility.SetLocalTime(newLocalTime);
            Debug.Print("New Local Time: " + DateTime.Now.ToString());
            Debug.Print("Time Zone: " + TimeZone.CurrentTimeZone.StandardName);
            Debug.Print("Local Time: " + DateTime.Now.ToString());
            ExtendedTimeZone.SetTimeZone(TimeZoneId.Berlin);
            Debug.Print("New Time Zone: " + TimeZone.CurrentTimeZone.StandardName);
            Debug.Print("Local Time: " + DateTime.Now.ToString());
        }
    }
}
```

清单 4-4 中的应用程序在 Visual Studio 2005 的调试窗口中产生以下输出：

```
Local Time: 01/07/2007 20:20:34
New Local Time: 01/02/2007 03:04:05
Time Zone: Pacific-US
Local Time: 01/02/2007 03:04:05
New Time Zone: Berlin,Rome
Local Time: 01/02/2007 12:04:05
```