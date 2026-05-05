# 对分组执行操作

定义分组后，你可以执行影响分组中所有房间的全局操作。

一个示例：关闭分组中所有房间的所有灯，这基于 `IRoom` 接口实例。以下是关闭分组中所有灯的代码：

```
public void TurnOffLights(object grouping) {
    foreach (IRoom room in RoomIterator(grouping)) {
        IRemoteControlRoom remote = room as IRemoteControlRoom;
        ISensorRoom sensorRoom = room as ISensorRoom;
        if (sensorRoom != null) {
            if (!sensorRoom.IsPersonInRoom) {
                continue;
            }
        }
        else if (remote != null) {
            remote.LightSwitch(false);
        }
    }
}
```

请注意，句柄并未转换为 `RoomGrouping` 实例。句柄被传递给 `RoomIterator()` 方法，该方法与 `RoomGroupingIterator` 方法一样，使用了 `yield` 关键字，这使得 `TurnOffLights()` 能够使用 `foreach` 语句遍历各个房间。

> **注意** `yield return` 和 `foreach` 的组合是一种强大且简单的遍历数据集合的方式。`yield return` 的优势在于，被遍历的数据不必位于循环或集合中。数据可以通过算法生成，也可以基于固定数量的元素。

在 `foreach` 循环的每次迭代中，`IRoom` 实例 `room` 会被转换为 `IRemoteControlRoom` 和 `ISensorRoom` 类型。需要转换为这两种类型，是因为根据房间类型的不同，需要执行特定的算法。例如，如果房间是 `ISensorRoom` 类型且属性 `IsPersonInRoom` 为 true，则应保持灯的状态不变。如果要保持灯的状态不变，则意味着使用 `continue` 关键字执行下一次迭代。

如果处理继续，我们会检查房间是否可以被远程控制，这意味着实现了 `IRemoteControlRoom` 接口。如果 `remote` 不为 null，那么我们可以调用 `LightSwitch()` 方法，并传入参数 `false` 来关闭灯。迭代会持续进行，直到处理完分组中的所有房间。

至此，内核部分完成。但在了解它如何与照明应用程序配合使用之前，我们先讨论一种实现内核的替代方法。

