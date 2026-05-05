# 排版后的内容

在本章中，你学习了如何在类似内核的场景中应用接口、实现和组件。这非常接近你在继续使用 C# 时会遇到的编程类型。现在，让我提供更多关于使用私有类以及用嵌套数据类型初始化对象的细节。

## 私有类

`RoomGrouping` 和 `Room` 类定义在 `LibLightingController` 项目中，并且对库来说是私有的。它们是私有类，因为只有 `LightingController` 需要使用 `RoomGrouping` 和 `Room` 来支持其功能。每个类的声明对程序集来说是内部的，这固然不错，但仍然意味着某些开发者可能会在内核程序集中出于自身目的使用这些类。有时这是理想的功能，有时则不然。

就 `LightingController` 而言，另一种方法是在 `LightingController` 的上下文中声明这些类，如下所示：

```
public class LightingController {

    private class RoomGrouping { }

    private class Room { }

}
```

`Room` 和 `RoomGrouping` 类在类内部声明，并且它们的声明是私有的。因此，只有 `LightingController` 可以实例化并使用这些类，其他类永远无法实例化这些类型。对于 `LightingController` 来说，这种声明方式是更好的解决方案。

私有类也用于工厂上下文中。例如，设想一种情况，你只希望工厂（而不是用户）来实例化一个房间。一个可能的 `IRoom` 声明和工厂可以如下所示：

```
public static class Factory {

    private class MyRoom : IRoom { }

    public static IRoom CreateMyRoom() {

        return new MyRoom();

    }

}
```

在这个 `MyRoom` 的实现中，你可以确信只有 `Factory` 被允许实例化 `MyRoom`，并且你始终可以确信操作 `MyRoom` 的唯一方式是通过 `IRoom` 接口。很多时候，开发者会在程序集中错误地实例化类型，并在接口没有他们想要的方法或属性时切换到实现类型。

## 使用嵌套数据类型的对象初始化

在本章中，你看到了如何使用对象初始化来替代构造函数赋值数据成员。对象初始化同样适用于嵌套数据类型。考虑一种情况，其中一个类型引用了另一个类型。使用对象初始化，你可以实例化并赋值多层对象。

假设你有以下源代码：

```
class MyType {

    int _dataMember;

    public MyType() { }

    public int DataMember {

        get {

            return _dataMember;

        }

        set {

            _dataMember = value;

        }

    }

}

class EmbeddedMyType {

    MyType _embedded;

    public EmbeddedMyType() {

    }

    public MyType MyType {

        get {

            return _embedded;

        }

        set {

            _embedded = value;

        }

    }

}
```

类型 `EmbeddedMyType` 有一个引用 `MyType` 的属性。如果你要实例化 `EmbeddedMyType`，你可能也希望实例化并赋值 `MyType` 属性。

你可以通过对象初始化来实现这一点，如下所示：

```
EmbeddedMyType cls = new EmbeddedMyType

{

    MyType = new MyType

    {

        DataMember = 10

    }

};
```

## 需要记住的重点

在本章中，你学习了如何编写内核，特别是使用 C# 索引器和 `yield` 关键字。需要记住的主要事项如下：

- 内核是一种面向组件的架构，在这种架构中，你无法控制某些实现。组件使得开发过程模块化成为可能，从而让不同的团队拥有各自的任务。
- 接口是模块之间的契约，你应该针对接口进行测试，而不是针对实现。
- 占位符接口用于简化对象实例的分组。
- 索引器和 `yield` 关键字是结构性的，因此它们作为工具帮助你更快地完成任务。
- 索引器使你的类型能够像数组一样工作。



