# EventHandler

`EventHandler` 是定义在 `System` 命名空间中的一个委托。该委托定义了一个返回类型为 `void` 的方法。

1.  它的第一个参数是 `System.Object` 类型，指向触发事件的实例（即定义该事件的对象）。
2.  它的第二个参数是 `EventArgs` 类型，用于保存事件数据。如果事件没有需要传递的数据，第二个参数就是 `EventArgs.Empty` 字段的值。但如果它有值需要传递，该值将被封装到 `EventArgs` 的派生类型中。

## 语法

```csharp
namespace System
{
    public delegate void EventHandler(object sender, EventArgs e);
}
```

### 代码片段

```csharp
using System;
class Room
{
    public event EventHandler Alert;
    private int Temperature;
    public int Temperature
    {
        get { return this.Temperature; }
        set
        {
            this.Temperature = value;
            if (this.Temperature > 60)
            {
                if (Alert != null)
                {
                    Alert(this, EventArgs.Empty);
                }
            }
        }
    }
}
class Program
{
    static void Main(string[] args)
    {
        Room room = new Room();
        room.Alert += OnAlert;
        room.Temperature = 75;
    }
    private static void OnAlert(object sender, EventArgs e)
    {
        Room room = (Room)sender;
        Console.WriteLine("Shutting down, Room temp = {0}", room.Temperature);
    }
}
//Output
Shutting down, Room temp = 75
```

**Listing 5-23. 使用 EventHandler 处理与引发事件**

```csharp
using System;
class HotelData : EventArgs
{
    public string HotelName { get; set; }
    public int TotalRooms { get; set; }
}
class Room
{
    public event EventHandler Alert;
    private int Temperature;
    public int Temperature
    {
        get { return this.Temperature; }
        set
        {
            this.Temperature = value;
            if (this.Temperature > 60)
            {
                if (Alert != null)
                {
                    HotelData data = new HotelData
                    {
                        HotelName = "5 Star Hotel",
                        TotalRooms = 450
                    };
                    //Pass event data
                    Alert(this, data);
                }
            }
        }
    }
}
class Program
{
    static void Main(string[] args)
    {
        Room room = new Room();
        room.Alert += OnAlert;
        room.Temperature = 75;
    }
    private static void OnAlert(object sender, EventArgs e)
    {
        Room room = (Room)sender;
        HotelData data = (HotelData)e;
        Console.WriteLine("Shutting down, Room temp = {0}", room.Temperature);
        Console.WriteLine("{0} has total {1} rooms", data.HotelName, data.TotalRooms);
    }
}
//Output
Shutting down, Room temp = 75
5 Star Hotel has total 450 rooms
```

**Listing 5-24. 使用 EventHandler 传递事件数据**