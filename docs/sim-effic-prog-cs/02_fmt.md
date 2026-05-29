# 二、抽象类还是接口？

在许多代码段中，您可以使用抽象类来代替 C# 接口，反之亦然。如果代码很小，并且用于执行简单的任务，您可能看不出这两种技术之间的区别。然而，当代码很大且可扩展时，它们之间的选择在性能和维护方面起着至关重要的作用。

在这一章中，我们并不主要关注抽象类和接口之间的基本区别。相反，我们讨论可以使用其中任何一种方法的代码段，编译器不会提出任何问题。然后，我们将分析如何在一些特定的场景中结合这两种技术编写一个高效的程序。

## 概述

雇主经常要求求职者解释抽象类和接口之间的区别。这是一个常见的问题，我希望你知道答案。在我回答这个问题和分析这两个重要话题之前，让我提醒你一些基本要点，以免将来混淆:

![img/513659_1_En_2_Fig1_HTML.jpg](img/513659_1_En_2_Fig1_HTML.jpg)

图 2-1 动物等级制度

*   通常，当你在子类间共享一个共同的行为时，一个抽象类最适合，但是你想保证没有人能从这个类中制造一个对象。

*   当您定义其他类扮演的“角色”时，接口是最好的，这些类是否属于同一个继承树并不重要。这是什么意思？参见下面的讨论。

*   在图 2-1 中，你可以看到`Tiger`和`Dog`类继承自抽象类`Animal`。这些类中有一个`Sound()`方法。

![img/513659_1_En_2_Fig2_HTML.jpg](img/513659_1_En_2_Fig2_HTML.jpg)

图 2-2 毛绒玩具层级

*   在图 2-2 中，你可以看到`TigerToy`类和`JumpingDog`类继承自`SoftToys`类。这个继承层次中的每个类也包含一个`Sound()`方法。

*   现在告诉我，虽然所有的`Tiger, Dog, TigerToy,`和`JumpingDog`实例都可以发声，但是你应该混合它们吗？或者，你能说毛绒玩具是动物或者动物是毛绒玩具吗？不是。因为动物和毛绒玩具的等级是不同的。你不应该仅仅因为一只跳跳狗会发出声音就把它当作一只活的动物。

*   但是接口可以适合这种情况。如果你从一个接口开始，比如说，`ISound`，`Tiger`类，`Dog`类，`TigerToy`类和`JumpingDog`类可以实现这个接口，并根据需要覆盖`Sound()`方法。

*   抽象类有自己的功能和用途。例如，它可以包含接口不能包含的字段和具体方法。从 C# 8.0 开始，您可以包含默认方法。但是通常一个接口就像一个包含所有抽象方法的抽象类。

*   简而言之，当您需要模拟多个类的行为时，接口是正确的选择。这是因为 C# 不支持通过类进行多重继承的概念。

### Diamond Problem

设想下面的场景:假设有一个继承层次结构，其中`Shape`类位于顶层。这个类有一个叫做`AboutMe()`的方法。两个类，`Triangle`和`Rectangle`，源自`Shape`。两个派生类都重新定义了`AboutMe()`方法(用编程术语来说，它们为了自己的目的重写了该方法)。代码可能如下所示:

```cs
class Shape
    {
        public virtual void AboutMe()
        {
            Console.WriteLine("It is an arbitrary Shape.");
        }
    }
    class Triangle : Shape
    {
        public override void AboutMe()
        {
            Console.WriteLine("It is a Triangle.");
        }
    }
    class Rectangle : Shape
    {
        public override void AboutMe()
        {
            Console.WriteLine("It is a Rectangle");
        }
    }
```

现在，假设一个名为`GrandShape`的新类派生自`Triangle`和`Rectangle`。图 2-3 显示了一个示例类图。

![img/513659_1_En_2_Fig3_HTML.jpg](img/513659_1_En_2_Fig3_HTML.jpg)

图 2-3 多重继承导致的钻石问题

现在我们有了一个歧义:`GrandShape`会从哪个类继承或者调用`AboutMe()`？是来自`Triangle`还是来自`Rectangle`？为了消除这种类型的模糊性，C# 不支持通过类进行多重继承的概念。这个问题有一个著名的名字:钻石问题。所以，如果你看到这样的代码:

```cs
class GrandShape: Triangle, Rectangle // Error: Diamond Effect
 {
       // Some  code
  }
```

您会注意到 C# 编译器向您显示了以下错误:

```cs
CS1721   Class 'GrandShape' cannot have multiple base classes: 'Triangle' and 'Rectangle'
```

经常有人问 C++为什么支持多继承？那里也可能存在同样的问题。为了回答这个问题，我可以分享一下我的个人观点:C# 设计者希望避免这种特性在应用中产生任何不希望的结果。他们的主要目标是使语言简单，不易出错。当您支持像这样的特殊场景时，您需要实现额外的规则来验证它们。维护这种附加规则会使编程语言变得复杂。最终，这取决于设计语言的团队。

## 初始程序

让我们考虑一些既能漂浮又能飞行的交通工具。因为船是浮动的，飞机是飞行的，所以我在接下来的例子中使用了一个`Boat`类和一个`Airplane`类。因为两者都是载体，你可以从一个接口`IVehicle`开始，形成下面的继承层次:

```cs
interface IVehicle
{
    void Fly();
    void Float();
}
class Boat: IVehicle
{
    public void Float()
    {
        Console.WriteLine("I like to float.");
    }

    public void Fly()
    {
        throw new NotImplementedException();
    }
}
class Airplane: IVehicle
{
    public void Float()
    {
        throw new NotImplementedException();
    }

    public void Fly()
    {
        Console.WriteLine("I like to fly.");
    }
}
```

但是你可能更喜欢抽象类而不是接口。因此，您可以重新设计代码，如下所示:

```cs
abstract class Vehicle
{
    public abstract void Float();
    public abstract void Fly();
}
class Boat : Vehicle
{
    public override void Float()
    {
        Console.WriteLine("I like to float.");
    }
    public override void Fly()
    {
        throw new NotImplementedException();
    }
}
class Airplane : Vehicle
{
    public override void Float()
    {
        throw new NotImplementedException();
    }

    public override void Fly()
    {
        Console.WriteLine("I like to fly.");
    }
}
```

在这一点上，这两种设计可能看起来是一样的。现在，假设你需要考虑一种新的交通工具:船。你知道，如果你只考虑浮动或飞行的交通工具，你可以把一个共同的行为放在抽象类中。在我们的例子中，在这三种交通工具中，船只漂浮着，但它们不会飞。所以，你可能会想到，你可以创建一个通用的`Float()`方法，并把它移到抽象类中。然后，您可以从`Boat`和`Ship`类中移除`Fly()`方法。这也是合理的。如果你这样做了，`Boat`和`Ship`类可以使用基类的`Float()`方法，而不用在它们内部覆盖这个方法。(显然，如果他们愿意，他们可以覆盖该行为。)

现在考虑飞机。您不能从`Airplane`类中移除`Fly()`方法。因此，您可以看到，如果您需要添加一种具有不同行为的新型车辆，代码的维护将变得很困难。当你有一艘船、一艘船和一架飞机时，你会发现将`Float()`方法放在一个抽象类中是有益的。但是如果你有一艘船、一艘船、一架飞机、一架直升机和一枚火箭，你可能会发现在抽象类中使用`Fly()`方法对你更有好处。确定哪些行为应该被认为是常见行为并不总是容易的(特别是在不断增加不同工具的应用中)。

这不是唯一需要考虑的问题。稍后，您将看到 SOLID 原则(第四章),并且您将了解到将许多不同的行为放在一个类中并不是一个好主意，即使当您在许多不同的类中有如此多的共同行为时，这种设计可能看起来很有吸引力。

现在，回到最初的代码段，您只考虑了船和飞机。在这种情况下，如果使用一个接口，就需要实现所有的接口方法。因此，由于船不会飞，您需要覆盖`Boat`类中的`Fly()`方法，如下所示:

```cs
public void Fly()
{
    throw new NotImplementedException();
}
```

再说一遍，飞机在正常情况下是不会漂浮的。因此，您需要重写该方法，如下所示:

```cs
public void Float()
{
    throw new NotImplementedException();
}
```

当您试图使用多态代码时，这种代码会产生问题。当您使用超类型引用迭代车辆并试图访问 fly 或 float 行为时，这些实现会抛出异常。例如，下列程式码会引发例外状况:

```cs
List<Vehicle> vehicles = new List<Vehicle>()
 {
  new Boat(),
  new Airplane()
 };
  foreach( Vehicle vehicle in vehicles )
 {
  vehicle.Float();
  vehicle.Fly();
 }
```

**注意**

在第四章，当我讨论利斯科夫替代原理(LSP)时，你会看到对此的详细讨论。

除了刚才提到的问题，考虑一些不寻常的情况，如飞机可以漂浮。或者，考虑到技术的进步，我们可能会期待在不久的将来看到飞行汽车。这些考虑为您提供了一个线索，将行为从载体中分离出来可以帮助您维护应用。因此，让我们跳到下一节，从更好的方法开始，而不是按照最初的设计写一个完整的程序。

## 更好的程序

让我们假设每辆车都应该有一个国家政府的注册号码。在这种情况下，您可能会在抽象类中使用这个字段。但是如果你需要考虑不同类型的交通工具，比如飞机、轮船或小船，它们可以显示不同的行为，那么接口是更好的选择。你现在能做什么？你的猜测是正确的。您可以在应用中将抽象类与接口结合起来。如前所述，您分离车辆行为并形成不同的继承层次。这种设计有助于您为车辆添加动态行为。看看即将到来的示威游行。

### 示范

在这个演示中，您可以看到两种不同的继承层次结构。以下是重要的注意事项:

*   每辆车可以有不同的行为。所有这些行为形成一个层次。我假设最初，一辆车不能做任何特殊的事情。为了表示这一点，我在出生状态中添加了一个`DoNothing`行为。在稍后的阶段，浮动或飞行能力可以添加到车辆。为了表示这两种行为，我分别使用了`FloatCapability`和`FlyCapability`类。所以，我有一个继承层次，你可以看到一个接口`ICapability`，它有三个不同的类:`FloatCapability, FlyCapability,`和`DoNothing`。

下面的类图展示了这个继承链(图 2-4 )。

![img/513659_1_En_2_Fig4_HTML.jpg](img/513659_1_En_2_Fig4_HTML.jpg)

图 2-4

所有可能的车辆行为形成一个继承层次

下面的代码段代表了这个继承链:

```cs
interface ICapability
{
    void CurrentCapability();
}

class FloatCapability : ICapability
{
    public void CurrentCapability()
    {
        Console.WriteLine("It can float now.");
    }
}
class FlyCapability : ICapability
{
    public void CurrentCapability()
    {
        Console.WriteLine("It can fly now.");
    }
}
class DoNothing : ICapability
{
    public void CurrentCapability()
    {
        Console.WriteLine("It does nothing.");
    }
}
```

我将不同的交通工具放在它们各自独立的层次结构中。这次我从一个名为`Vehicle`的抽象类开始。`Boat`和`Airplane`类就是从这个类派生出来的。以下是额外的注意事项:

*   我假设每辆车都有一个注册号码，一辆车在特定时间只能表现出一种行为。但是如果你愿意，你可以改变这种行为。

*   为了设置特定的行为(或能力)，我使用了`SetVehicleBehavior()`方法。要显示车辆的当前细节，有一个`DisplayDetails()`方法。

*   I place these methods and fields in the abstract class `Vehicle,` which is as follows:

    ```cs
    abstract class Vehicle
        {
            protected string vehicleType = String.Empty;
            protected ICapability vehicleBehavior;
            protected string registrationNumber = String.Empty;
            public abstract void SetVehicleBehavior(ICapability behavior);
            public abstract void DisplayDetails();
        }
    ```

    **注意**注意到`SetVehicleBehavior(...)`方法接受一个多态参数，它只不过是一个车辆行为。我用粗体突出显示了它。

*   我之前提到过，在出生状态下，车辆没有任何特殊行为。因此，我在出生状态中添加了`DoNothing`行为。为了说明这一点，下面是来自`Boat`类构造函数的示例代码:

```cs
public Boat(string registrationId)
{
    this.registrationNumber = registrationId;
    this.vehicleType = "Boat";
    this.vehicleBehavior = new DoNothing();
}
```

下面的类图总结了细节(图 2-5 ):

![img/513659_1_En_2_Fig5_HTML.jpg](img/513659_1_En_2_Fig5_HTML.jpg)

图 2-5

车辆、飞机和船只构成了继承层次

**要点提醒**

我提醒你，如果你错误地将实例字段`vehicleType, vehicleBehavior, and registrationNumber`放在一个接口中，你会看到编译时错误( **CS 0525** )说:`Interfaces cannot contain instance fields`。

所以，如果你想使用实例字段，你需要一个抽象类。

现在，浏览完整的实现和输出。

```cs
using System;

namespace VehicleDemo
{
    interface ICapability
    {
        void CurrentCapability();
    }
    class FloatCapability : ICapability
    {
        public void CurrentCapability()
        {
            Console.WriteLine("It can float now.");
        }
    }

    class FlyCapability : ICapability
    {
        public void CurrentCapability()
        {
            Console.WriteLine("It can fly now.");
        }
    }
    class DoNothing : ICapability
    {
        public void CurrentCapability()
        {
            Console.WriteLine("It does nothing.");
        }
    }

    abstract class Vehicle
    {
        protected string vehicleType = String.Empty;
        protected ICapability vehicleBehavior;
        protected string registrationNumber = String.Empty;
        public abstract void SetVehicleBehavior(ICapability behavior);
        public abstract void DisplayDetails();

    }

    class Boat:Vehicle
    {
        public Boat(string registrationId)
        {
            this.registrationNumber = registrationId;
            this.vehicleType = "Boat";
            this.vehicleBehavior = new DoNothing();
        }
        public override void SetVehicleBehavior(ICapability behavior)
        {
            this.vehicleBehavior = behavior;
        }
        public override void DisplayDetails()
        {
            Console.WriteLine("Current status of the boat:");
            Console.WriteLine($"Registration number:{this.
            registrationNumber}");
            vehicleBehavior.CurrentCapability();

        }
    }

    class Airplane : Vehicle
    {
        public Airplane(string registrationId)
        {
            this.registrationNumber = registrationId;
            this.vehicleType = "Airplane";
            this.vehicleBehavior = new DoNothing();
        }
        public override void SetVehicleBehavior(ICapability behavior)
        {
            this.vehicleBehavior = behavior;
        }
        public override void DisplayDetails()
        {
            Console.WriteLine("Current status of the airplane:");
            Console.WriteLine($"Registration number: {this.
            registrationNumber}");
            vehicleBehavior.CurrentCapability();
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                Console.WriteLine("***Vehicles demo.***");
                Vehicle vehicle = new Boat("B001");
                vehicle.DisplayDetails();
                Console.WriteLine("****************");

                ICapability currentCapability = new FloatCapability();
                vehicle.SetVehicleBehavior(currentCapability);
                vehicle.DisplayDetails();
                Console.WriteLine("****************");

                vehicle = new Airplane("A002");
                currentCapability = new FlyCapability();
                vehicle.SetVehicleBehavior(currentCapability);
                vehicle.DisplayDetails();
                Console.WriteLine("****************");

                Console.WriteLine("Adding float behavior to the airplane.");
                // Adding float capability to an airplane
                currentCapability = new FloatCapability();
                vehicle.SetVehicleBehavior(currentCapability);
                vehicle.DisplayDetails();
                Console.WriteLine("****************");

                Console.ReadKey();
            }
            catch( Exception ex)
            {
                Console.WriteLine($"Error:{ex}");
            }
        }
    }
}
```

```cs
***Vehicles demo.***
Current status of the boat:
Registration number: B001
It does nothing.
****************
Current status of the boat:
Registration number: B001
It can float now.
****************
Current status of the airplane:
Registration number: A002
It can fly now.
****************
Adding float behavior to the airplane.
Current status of the airplane:
Registration number: A002
It can float now.
****************
```

### 分析

继承的竞争对手是构成。当你使用对象组合时，你做了一个测试。例如，一辆汽车有一个身体，或者一个人的身体有一个头。在编程中，假设你用一个名为`HUMAN`的类来表示人体，用一个名为`HEAD`的类来表示人头。为了表示这一行:“一个人体有一个头”，您将在`HUMAN`类中创建一个`HEAD`引用。

您已经注意到，在我们的代码示例中，每辆车也有不同的行为。我们是如何表现这些行为的？每辆车都有一个独立的继承链，所有这些行为都实现了`ICapability`接口。注意，`Vehicle`类包含了一个`ICapability`引用。这有助于车辆在特定时刻显示正确的行为。您还看到了每辆车都可以在运行时改变其行为。为了实现这些功能，您确保每个行为都正确地实现了行为接口。

这个例子向您展示了通过结合抽象类、接口和对象组合的真正力量，您可以创建一个高效的应用。

## 摘要

如果你想有一个集中的行为，使用抽象类。但是当您想要特定于类的实现时，请使用接口。本章回答了以下问题:

*   什么时候抽象类比接口更好？
*   什么时候接口是比抽象类更好的选择？
*   什么是钻石问题？
*   你怎么能做 HAS-A 测试呢？
*   对象组合如何提供更好的解决方案？
*   如何在运行时改变对象的行为？
*   如何将一个抽象类和一个接口结合起来制作一个高效的应用？