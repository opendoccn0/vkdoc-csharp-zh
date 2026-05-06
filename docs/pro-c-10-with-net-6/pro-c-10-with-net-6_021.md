# 初始化语法

请注意，在填充此集合对象时，键名必须唯一。如果错误地多次指定相同的键，将会收到运行时异常。

考虑以下填充 `Dictionary<K,V>` 对象的方法。注意，在创建 `Dictionary<TKey,TValue>` 对象时，需要将键类型（`TKey`）和底层对象类型（`TValue`）作为构造函数参数指定。在此示例中，你使用 `string` 数据类型作为键，`Person` 类型作为值。同时请注意，你可以将对象初始化语法与集合初始化语法结合使用。

```
private static void UseDictionary()
{
    // 使用 Add() 方法填充
    Dictionary<string, Person> peopleA = new Dictionary<string, Person>();
    peopleA.Add("Homer", new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 });
    peopleA.Add("Marge", new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 });
    peopleA.Add("Lisa", new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 });

    // 获取 Homer。
    Person homer = peopleA["Homer"];
    Console.WriteLine(homer);

    // 使用初始化语法填充。
    Dictionary<string, Person> peopleB = new Dictionary<string, Person>()
    {
        { "Homer", new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 } },
        { "Marge", new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 } },
        { "Lisa", new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 } }
    };

    // 获取 Lisa。
    Person lisa = peopleB["Lisa"];
    Console.WriteLine(lisa);
}
```

还可以使用一种特定于此类容器的相关初始化语法（毫不意外地称为*字典初始化*）来填充 `Dictionary<TKey,TValue>`。与上一个代码示例中填充 `personB` 对象所用的语法类似，你仍然需要为集合对象定义一个初始化作用域；但你可以使用索引器来指定键，并将其赋值给一个新对象，如下所示：

```
// 使用字典初始化语法填充。
Dictionary<string, Person> peopleC = new Dictionary<string, Person>()
{
    ["Homer"] = new Person { FirstName = "Homer", LastName = "Simpson", Age = 47 },
    ["Marge"] = new Person { FirstName = "Marge", LastName = "Simpson", Age = 45 },
    ["Lisa"] = new Person { FirstName = "Lisa", LastName = "Simpson", Age = 9 }
};
```

## `System.Collections.ObjectModel` 命名空间

现在你已经了解了如何使用主要的泛型类，我们将简要介绍另一个以集合为中心的命名空间 `System.Collections.ObjectModel`。这是一个相对较小的命名空间，包含少数几个类。表 10-7 do 记录了你应该了解的两个类。

**表 10-7.** `System.Collections.ObjectModel` 的有用成员

| `System.Collections.ObjectModel` 类型 | 含义 |
| --- | --- |
| `ObservableCollection<T>` | 表示一个动态数据集合，当添加项、移除项或刷新整个列表时，它会提供通知 |
| `ReadOnlyObservableCollection<T>` | 表示 `ObservableCollection<T>` 的只读版本 |

`ObservableCollection<T>` 类非常有用，因为它能够在其内容以某种方式发生变化时通知外部对象（正如你可能猜到的，使用 `ReadOnlyObservableCollection<T>` 类似，但本质上是只读的）。

### 使用 `ObservableCollection<T>`

创建一个名为 `FunWithObservableCollections` 的新控制台应用程序项目，并将 `System.Collections.ObjectModel` 命名空间导入到你的初始 C# 代码文件中。在许多方面，使用 `ObservableCollection<T>` 与使用 `List<T>` 完全相同，因为这两个类都实现了相同的核心接口。`ObservableCollection<T>` 类的独特之处在于它支持一个名为 `CollectionChanged` 的事件。每当插入新项、移除（或重新定位）现有项或修改整个集合时，此事件都会触发。



与其他事件一样，`CollectionChanged` 是通过委托定义的，本例中的委托是 `NotifyCollectionChangedEventHandler`。该委托可以调用任何以 `object` 作为第一个参数、以 `NotifyCollectionChangedEventArgs` 作为第二个参数的方法。请考虑以下代码，它填充了一个包含 `Person` 对象的可观察集合，并挂接了 `CollectionChanged` 事件：

```
using System.Collections.ObjectModel;
using System.Collections.Specialized;
using FunWithObservableCollections;

// 创建一个要观察的集合并添加几个 Person 对象。
ObservableCollection<Person> people = new ObservableCollection<Person>()
{
    new Person{ FirstName = "Peter", LastName = "Murphy", Age = 52 },
    new Person{ FirstName = "Kevin", LastName = "Key", Age = 48 },
};

// 挂接 CollectionChanged 事件。
people.CollectionChanged += people_CollectionChanged;

static void people_CollectionChanged(object sender,
    System.Collections.Specialized.NotifyCollectionChangedEventArgs e)
{
    throw new NotImplementedException();
}
```

传入的 `NotifyCollectionChangedEventArgs` 参数定义了两个重要属性：`OldItems` 和 `NewItems`。这两个属性会分别提供事件触发前集合中已有的项目列表，以及变更所涉及的新项目列表。不过，你需要在正确的条件下检查这些列表。回想一下，`CollectionChanged` 事件可以在添加、移除、重定位或重置项目时触发。要确定是哪个操作触发了事件，可以使用 `NotifyCollectionChangedEventArgs` 的 `Action` 属性。`Action` 属性可以与 `NotifyCollectionChangedAction` 枚举中的以下成员进行比较：

```
public enum NotifyCollectionChangedAction
{
    Add = 0,
    Remove = 1,
    Replace = 2,
    Move = 3,
    Reset = 4,
}
```

以下是 `CollectionChanged` 事件处理程序的一个实现，当项目被插入或从当前集合中移除时，它会遍历新旧集合（注意 `System.Collections.Specialized` 的 `using` 指令）：

```
using System.Collections.Specialized;
...

static void people_CollectionChanged(object sender,
    NotifyCollectionChangedEventArgs e)
{
    // 是什么操作导致了该事件？
    Console.WriteLine("此事件的操作: {0}", e.Action);

    // 他们移除了某些项目。
    if (e.Action == NotifyCollectionChangedAction.Remove)
    {
        Console.WriteLine("以下是旧项目：");
        foreach (Person p in e.OldItems)
        {
            Console.WriteLine(p.ToString());
        }
        Console.WriteLine();
    }

    // 他们添加了某些项目。
    if (e.Action == NotifyCollectionChangedAction.Add)
    {
        // 现在显示被插入的新项目。
        Console.WriteLine("以下是新项目：");
        foreach (Person p in e.NewItems)
        {
            Console.WriteLine(p.ToString());
        }
    }
}
```

现在，更新你的调用代码以添加和移除项目。

```
// 现在添加一个新项目。
people.Add(new Person("Fred", "Smith", 32));

// 移除一个项目。
people.RemoveAt(0);
```

运行程序时，你将看到类似如下的输出：

```
此事件的操作: Add
以下是新项目：
Name: Fred Smith, Age: 32

此事件的操作: Remove
以下是旧项目：
Name: Peter Murphy, Age: 52
```

至此，我们完成了对各类集合相关命名空间的探讨。作为本章的结尾，你将学习如何构建自己的自定义泛型方法和自定义泛型类型。

## 创建自定义泛型方法

虽然大多数开发者通常使用基类库中现有的泛型类型，但也可以构建自己的泛型成员和自定义泛型类型。让我们看看如何将自定义泛型整合到你自己的项目中。第一步是构建一个泛型交换方法。首先创建一个名为 `CustomGenericMethods` 的新控制台应用程序。

当你构建自定义泛型方法时，你将获得传统方法的增强版本。



