# 八、使用挂钩的高效模板

本章将向你展示两种重要的技术。首先，您将学习使用模板方法。为什么这很重要？模板方法是代码重用的基本技术之一。假设你按照一个多步算法去完成一个任务。使用模板方法，您可以重新定义这些步骤中的一部分(但不是全部)，而不改变它们的调用顺序。

本章从使用模板方法的演示开始。稍后，除了模板方法之外，您还将使用挂钩方法来增强这个应用。

## 问题陈述

经销商(或卖家)出售各种产品，如电视、洗衣机和音乐播放器。假设你认识这样一个经销商。你可以去他的陈列室买一台电视机。你可以参观同一个展厅，为你的家庭购买一台洗衣机。在每种情况下，您都可以按以下顺序总结整体活动:

```cs
1: You visit the dealer showroom.
2: You purchase a product.
3: The dealer generates a bill(or,invoice) for you.
4: The dealer delivers the product to you.
```

你能制作一个模拟这个场景的应用吗？

**POINT TO NOTE**

我们许多人把账单和发票区分开来。我建议你不要把重点放在区别上。请在本章中对它们一视同仁。

## 初始程序

在接下来的节目中，我假设你从同一个经销商那里购买了一台洗衣机和一台电视机。当您购买电视机时，您会看到以下输出:

```cs
1.The customer visits a dealer showroom.
2.The customer purchases a television.
3.The bill is printed.
4.The product is delivered.
```

当您购买洗衣机时，您会看到以下输出:

```cs
1.The customer visits a dealer showroom.
2.The customer purchases a washing machine.
3.The bill is printed.
4.The product is delivered.
```

请注意，步骤 1、3 和 4 对于这两种情况都是通用的。当你购买不同的产品时，你看不出这些步骤有什么不同。还要注意，这些步骤是固定的。例如，一旦你购买了一个产品，账单就生成了，然后产品就交付了。如果你没有首先参观陈列室或选择产品，系统不太可能生成账单并交付产品。(这种情况下我不考虑网购)。

在这种情况下，模板方法是理想的，在这种情况下，您不改变算法的基本步骤，但允许在某些步骤中进行一些小的修改。在我们的示例中，第 2 步略有变化，以显示您选择的产品，但当您购买任何产品时，其余步骤都是相同的。

当你点披萨时，你会注意到类似的场景。例如，你可以选择不同的配料，如培根、洋葱、额外的奶酪或蘑菇。厨师是怎么做比萨饼的？他首先按照他的传统方式准备比萨饼。就在送之前，他添加配料让你开心。你也可以在其他领域找到类似的情况。

现在的问题是:如何创建一个有多个步骤的应用，但其中只有几个步骤不同？答案是:您可以在父类中使用模板方法(由许多步骤组成)。然后，您可以将一些步骤委托给子类(代表特定的产品),并允许它们根据需要覆盖这些步骤。

**Note**

使用简单的多态，您可以通过在子类中重写父类的所有或大部分方法来带来彻底的改变。但是，当您使用模板方法时，您不会重写子类中的所有父类(或基类)方法。相反，您只覆盖有限数量的方法(或步骤)。这是这种方法和简单多态之间的关键区别。

在接下来的例子中，您可以看到下面的父类包含一个名为`PurchaseProduct`的模板方法。为了便于理解，我使用了注释。

```cs
public abstract class Device
    {
        // The following method(step) will NOT vary
        private void VisitShowroom()
        {
            Console.WriteLine("1.The customer visits a dealer showroom.");
        }
        // The following method(step) will NOT vary
        private void GenerateBill()
        {
            Console.WriteLine("3.The bill is printed.");
        }
        private void DeliverProduct()
        {
            Console.WriteLine("4.The product is delivered.\n");
        }
        /*
        The following method will vary. It will be
        overridden by derived classes.
        */

        protected abstract void SelectProduct();

        // The template method
        public void PurchaseProduct()
        {
            // Step-1
            VisitShowroom();
            // Step-2: Specialized action
            SelectProduct();
            // Step-3
            GenerateBill();
            // Step-4
            DeliverProduct();
        }

    }
```

以下是重点:

*   这个父类是抽象的，因为它包含抽象方法`SelectProduct()`。一个派生类重写这个方法来显示您购买的产品。

*   注意，在模板方法中有四个方法:`VisitShowroom()`, `SelectProduct()`, `GenerateBill()`, `DeliverProduct()`。这四种方法代表了算法的四个步骤。

*   `SelectProduct()`是一个受保护的方法。它允许派生类重新定义/重写该方法。但是模板方法中的其他方法都标有私有关键字/访问修饰符。因此，客户端无法直接访问它们。

*   当您调用`PurchaseProduct()`方法时，派生类不能改变这些方法的执行顺序。此外，您不能在客户端代码中直接访问这些方法(例如，在`Main()`方法中)。要完成购买，您需要调用模板方法。这就是我公开这个模板方法的原因。从客户的角度来看，他不知道模板方法是如何完成任务的，因为您没有向客户公开内部逻辑。这是一种更好的做法。

### 类图

下图(图 8-1 )显示了类图的重要部分。

![img/513659_1_En_8_Fig1_HTML.jpg](img/513659_1_En_8_Fig1_HTML.jpg)

图 8-1

`PurchaseProduct()`是这个例子中的模板方法

### 演示 1

下面是完整的演示:

```cs
using System;

namespace TemplateMethodDemo
{
    /// <summary>
    /// Basic skeleton of action steps
    /// </summary>
    public abstract class Device
    {

        // The following method(step) will NOT vary
        private void VisitShowroom()
        {
            Console.WriteLine("1.The customer visits a dealer showroom.");
        }
        // The following method(step) will NOT vary
        private void GenerateBill()
        {
            Console.WriteLine("3.The bill is printed.");
        }
        private void DeliverProduct()
        {
            Console.WriteLine("4.The product is delivered.\n");
        }
        /*
        The following method will vary. It will be
        overridden by derived classes.
        */

        protected abstract void SelectProduct();

        // The template method
        public void PurchaseProduct()
        {
            // Step-1
            VisitShowroom();
            // Step-2: Specialized action
            SelectProduct();
            // Step-3
            GenerateBill();
            // Step-4
            DeliverProduct();
        }
    }

    // The concrete derived class-Television
    public class Television : Device
    {
        protected override void SelectProduct()
        {
            Console.WriteLine("2.The customer purchases a television.");
        }
    }

    // The concrete derived class-WashingMachine
    public class WashingMachine : Device
    {
        protected override void SelectProduct()
        {
            Console.WriteLine("2.The customer purchases a washing machine.");
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***A demonstration of a template Method.***\n");
            Console.WriteLine("---The customer wants a television.---");
            Device device = new Television();
            device.PurchaseProduct();

            Console.WriteLine("---The customer wants a washing machine.---");
            device = new WashingMachine();
            device.PurchaseProduct();

            Console.ReadLine();
        }
    }
}
```

### 输出

以下是输出:

```cs
***A demonstration of a template Method.***

---The customer wants a television.---
1.The customer visits a dealer showroom.
2.The customer purchases a television.
3.The bill is printed.
4.The product is delivered.

---The customer wants a washing machine.---
1.The customer visits a dealer showroom.
2.The customer purchases a washing machine.
3.The bill is printed.
4.The product is delivered.
```

### 分析

你可以看到，在未来，如果你需要考虑一个不同的产品，比如智能手机，你可以很容易地增强应用。在这种情况下，您可以创建一个继承自`Device`的`SmartPhone`类，并以同样的方式覆盖`SelectProduct()`。这里有一个例子:

```cs
// The concrete derived class-SmartPhone
public class SmartPhone : Device
{
    protected override void SelectProduct()
    {
        Console.WriteLine("2.The customer purchases a smartphone.");
    }
}
```

**Note**

这种实现遵循 OCP 原理。但是这种实现违反 SRP 吗？答案在某种程度上似乎是肯定的。但是从一个销售者的角度来想:一个潜在的顾客参观陈列室并选择产品。然后，销售人员生成发票，并将产品交付给客户。从卖方的角度来看，所有这些活动都与“一次成功的销售”联系在一起。从程序员的角度来看，所有这些步骤都是为了完成一个任务:购买产品。这就是为什么这个例子中的客户只能访问模板方法，而其他方法对他是隐藏的。此外，您可能还记得我在前言中说过的话:有时根据问题的复杂性或本质来变通规则是可以的。

## 增强的需求

让我们为另一个真实场景增强应用。经销商可以决定向任何向他购买电视机的顾客提供特别优惠券。此优惠不适用于其他产品。如何修改这个应用来满足这个新的需求呢？

一种方法很简单。您可以使用一个方法(可以是`public`或`protected`)来反映这个提议，并将该方法放在父类`Device`中。我们把这个方法命名为`GenerateGiftCoupon()`。下面是一个示例代码:

```cs
/// <summary>
/// Basic skeleton of action steps
/// </summary>
public abstract class Device
{

    // The following method(step) will NOT vary
    private void VisitShowroom()
    {
    Console.WriteLine("1.The customer visits a dealer showroom.");
    }
    // The following method(step) will NOT vary
    private void GenerateBill()
    {
    Console.WriteLine("3.The bill is printed.");
    }
    private void DeliverProduct()
    {
    Console.WriteLine("4.The product is delivered.\n");
    }
    /*
    The following method will vary. It will be
    overridden by derived classes.
    */
    protected abstract void SelectProduct();

    // The template method
    public void PurchaseProduct()
    {
        // Step-1
        VisitShowroom();
        // Step-2: Specialized action
        SelectProduct();
        // Step-2.1: Elgible for a gift?
        GenerateGiftCoupon();
        // Step-3
        GenerateBill();
        // Step-4
        DeliverProduct();
    }
    protected virtual void GenerateGiftCoupon()
    {
      Console.WriteLine("A gift coupon is generated.");
    }
}
```

现在`Device`的任何子类都可以拥有`GenerateGiftCoupon()`方法。他们可以根据自己的需要重新定义它。所以现在，根据我们的新要求，如果你购买一台电视机，你可以从经销商那里得到一张特别的优惠券，但购买一台洗衣机则不行。因此，在`WashingMachine`类中，你覆盖了这个方法，并以如下方式编写它:

```cs
protected override void GenerateGiftCoupon()
{
  throw new NotImplementedException();
}
```

但是在某些情况下，在方法体中抛出异常是有风险的。当我在第四章讨论里斯科夫替代原理(LSP)时，你已经了解了这一点。

为了避免这个问题，您可以让这个方法为空，如下所示:

```cs
protected override void GenerateGiftCoupon()
 {
  // Empty body
 }
```

现在想想:使用空方法是个好主意吗？我不这么认为。让我们看看另一种选择。您可能希望将`GenerateGiftCoupon()`抽象化，并根据需要在其子类中覆盖它。是的，这个可以。但问题是，当你在父类中使用抽象方法时，派生类需要为该方法提供具体的实现(否则，它又是抽象的，你不能从中实例化)。**所以，如果你有太多的专业课，而其中大部分都不能让你有资格获得礼券，你仍然不得不放弃它们**。(还能记得 ISP 吗？)

有没有更好的解决办法？是的，我想是的。你可以用挂钩的方法。我将在演示 2 中展示这一点。***但是*** ***编程中什么是挂钩？用非常简单的话来说，一个挂钩帮助你在现有代码之前或之后执行一些代码。它可以帮助你在运行时扩展程序的行为。挂钩方法可以提供一些默认的行为，如果需要的话，子类可以覆盖这些行为。通常，默认情况下他们什么都不做***。

让我向你展示一个简单的挂钩在这个程序中的用法。请注意以下代码段中的粗体行:

```cs
// The template method
public void PurchaseProduct()
{
    // Step-1
    VisitShowroom();
    //Step-2: Specialized action
    SelectProduct();
    // Step-2.1: Elgible for a gift?
    if(IsEligibleForGiftCoupon())
    {
        GenerateGiftCoupon();
    }

    // Step-3
    GenerateBill();
    // Step-4
    DeliverProduct();
}
```

其中挂钩方法定义为:

```cs
// If a customer purchases a television
// he can get a gift. By default,
// there is no gift coupon.
protected virtual bool IsEligibleForGiftCoupon()
{
  return false;
}
```

这两段代码告诉我们，当你调用模板方法时，默认情况下`GenerateGiftCoupon()`不会被执行。这是因为`IsEligibleForGiftCoupon()`返回`false`，进而使得模板方法`false`内部的`if`条件。但是`Television`类如下覆盖了这个方法:

```cs
protected override bool IsEligibleForGiftCoupon()
{
  return true;
}
```

因此，当实例化一个`Television`对象并调用模板方法时，`GenerateGiftCoupon()`就在第 3 步之前被调用。

### 演示 2

下面是使用挂钩方法的完整演示。我保留这些评论是为了让你更容易理解。

```cs
using System;

namespace UsingHook
{
    /// <summary>
    /// Basic skeleton of action steps
    /// </summary>
    public abstract class Device
    {
        // The following method (step) will NOT vary
        private void VisitShowroom()
        {
            Console.WriteLine("1.The customer visits a dealer showroom.");
        }
        // The following method (step) will NOT vary
        private void GenerateBill()
        {
            Console.WriteLine("3.The bill is printed.");
        }
        private void DeliverProduct()
        {
            Console.WriteLine("4.The product is delivered.\n");
        }
        /*
        The following method will vary. It will be
        overridden by derived classes.
        */
        protected abstract void SelectProduct();

        // The template method
        public void PurchaseProduct()
        {
            // Step-1
            VisitShowroom();
            // Step-2: Specialized action
            SelectProduct();
            // Step-2.1: Elgible for gift?
            if(IsEligibleForGiftCoupon())
            {
                GenerateGiftCoupon();
            }
            // Step-3
            GenerateBill();
            // Step-4
            DeliverProduct();
        }

        protected void GenerateGiftCoupon()
        {
            Console.WriteLine("A gift coupon is generated.");
        }

        // Hook
        // If a customer purchases a television
        // he can get a gift. By default,
        // there is no gift coupon.
        protected virtual bool IsEligibleForGiftCoupon()
        {
            return false;
        }
    }

    // The concrete derived class-Television
    public class Television : Device
    {
        protected override bool IsEligibleForGiftCoupon()
        {
            return true;
        }

        protected override void SelectProduct()
        {
            Console.WriteLine("2.The customer purchases a television.");
        }
    }

    // The concrete derived class-WashingMachine
    public class WashingMachine : Device
    {
        protected override void SelectProduct()
        {
            Console.WriteLine("2.The customer purchases a washing machine.");
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***A demonstration of a template Method.***\n");
            Console.WriteLine("---The customer wants a television.---");
            Device device = new Television();
            device.PurchaseProduct();

            Console.WriteLine("---The customer wants a washing machine.---");
            device = new WashingMachine();
            device.PurchaseProduct();

            Console.ReadLine();
        }
    }
}
```

### 输出

以下是输出:

```cs
***A demonstration of a template Method.***

---The customer wants a television.---
1.The customer visits a dealer showroom.
2.The customer purchases a television.
  A gift coupon is generated.
3.The bill is printed.
4.The product is delivered.

---The customer wants a washing machine.---
1.The customer visits a dealer showroom.
2.The customer purchases a washing machine.
3.The bill is printed.
4.The product is delivered.
```

## 摘要

本章向你展示了如何使用模板方法来创建一个高效的应用。稍后，它演示了如何使用挂钩来适应新的需求，而不改变算法的核心结构。

维基百科上说微软的 Windows 也允许你插入挂钩。您可以使用它们来插入、移除、处理或修改键盘和鼠标事件。不过也有不好的一面。如果不够小心，挂钩的使用会影响应用的整体性能。

但是在我们的例子中，使用挂钩方法是有益的。在类似的情况下，使用 hook 方法，您可以扩展应用以适应新的需求。