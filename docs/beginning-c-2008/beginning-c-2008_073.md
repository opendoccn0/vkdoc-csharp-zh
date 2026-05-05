# 将房间添加到分组

我们定义的用于添加分组的数据句柄，在将房间添加到分组时也会用到。

句柄的概念是提供一个内核可以使用的引用。由于句柄是 `RoomGrouping` 类型的实例，因此当基于句柄将房间添加到分组时，无需查找房间分组。句柄*就是*房间分组本身，因此只需进行类型转换即可。以下演示了如何将房间添加到房间分组：

```
public void AddRoomToGrouping(object grouping, IRoom room) {
    RoomGrouping roomGrouping = grouping as RoomGrouping;
    if (roomGrouping == null) {
        throw new Exception(
            "句柄分组不是有效的房间分组实例");
    }
    Room oldRooms = roomGrouping.Rooms as Room;
    if (oldRooms == null) {
        roomGrouping.Rooms = new Room {ObjRoom = room };
    }
    else {
        roomGrouping.Rooms.Insert(new Room {ObjRoom = room });
    }
}
```

在 `AddRoomToGrouping()` 的实现中，第一步是将句柄 `grouping` 转换为 `RoomGrouping` 实例。转换使用的是 `as` 运算符；如果转换失败，则只需测试 `roomGrouping` 是否不为 null。执行 null 测试至关重要；否则，你可能会执行导致抛出异常的操作。

将句柄转换为 `RoomGrouping` 实例后，将房间添加到链表就很简单了。添加房间时，如果链表中没有房间，则分配头节点；如果有房间，则调用 `Insert()` 方法。

