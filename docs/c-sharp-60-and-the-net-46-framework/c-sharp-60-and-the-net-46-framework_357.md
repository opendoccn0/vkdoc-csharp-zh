# 使用别名解决名称冲突

C#的`using`关键字还允许你为类型的完全限定名称创建别名。这样做时，你定义了一个标记，在编译时该标记会被替换为类型的完整名称。定义别名提供了解决名称冲突的第二种方法。示例如下：

```
using System;
using MyShapes;
using My3DShapes;

// 使用自定义别名解决歧义。
using The3DHexagon = My3DShapes.Hexagon;

namespace CustomNamespaces
{
  class Program
  {
    static void Main(string[] args)
    {
      // 这实际上是在创建一个 My3DShapes.Hexagon 类的实例。
      The3DHexagon h2 = new The3DHexagon();
...
    }
  }
}
```

这种替代的`using`语法还允许你为冗长的命名空间创建别名。基类库中较长的命名空间之一是`System.Runtime.Serialization.Formatters.Binary`，它包含一个名为`BinaryFormatter`的成员。如果需要，你可以按如下方式创建`BinaryFormatter`的实例：

```
using bfHome = System.Runtime.Serialization.Formatters.Binary;

namespace MyApp
{
  class ShapeTester
  {
    static void Main(string[] args)
    {
      bfHome.BinaryFormatter b = new bfHome.BinaryFormatter();
      ...
    }
  }
}
```

以及使用传统的`using`指令：

```
using System.Runtime.Serialization.Formatters.Binary;

namespace MyApp
{
  class ShapeTester
  {
    static void Main(string[] args)
    {
      BinaryFormatter b = new BinaryFormatter();
      ...
    }
  }
}
```

在目前阶段，无需关心`BinaryFormatter`类的用途（你将在第 20 章中学习这个类）。现在只需记住，C#的`using`关键字可用于为冗长的完全限定名称定义别名，或者更常见的是，用于解决在导入多个定义了同名类型的命名空间时可能出现的名称冲突。

![Image](img/image01664.jpeg) **注意** 请注意，过度使用 C#别名可能会导致代码库混乱。如果你团队中的其他程序员不了解你的自定义别名，他们可能会误以为这些别名指的是.NET 基类库中的类型，当他们在.NET Framework SDK 文档中找不到这些标记时，会感到非常困惑！

