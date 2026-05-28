# 十五、命令

想一个琐碎的变量赋值，比如`meaningOfLife = 42`。变量被赋值了，但是没有任何记录表明赋值发生了。没有人能给我们以前的值。我们不能将赋值的`事实`在某处序列化。这是有问题的，因为没有变更的记录，我们就不能回滚到以前的值，执行审计，或者进行基于历史的调试。 <sup>1</sup>

命令设计模式提出，我们向对象发送`命令`:关于如何做某事的指令，而不是通过 API 操纵它们来直接处理对象。命令只不过是一个数据类，其成员描述做什么和如何做。让我们来看一个典型的场景。

## 方案

让我们试着为一个有余额和透支额度的典型银行账户建模。我们将在其上实现`Deposit()`和`Withdraw()`方法:

```cs
public class BankAccount
{
  private int balance;
  private int overdraftLimit = -500;

  public void Deposit(int amount)
  {
    balance += amount;
    WriteLine($"Deposited ${amount}, balance is now {balance}");
  }

  public void Withdraw(int amount)
  {
    if (balance - amount >= overdraftLimit)
    {
      balance -= amount;
      WriteLine($"Withdrew ${amount}, balance is now {balance}");
    }
  }

  public override string ToString()
  {
    return $"{nameof(balance)}: {balance}";
  }
}
```

当然，现在我们可以直接调用这些方法，但是让我们假设，为了审计的目的，我们需要记录每一笔存款和取款，但是我们不能在`BankAccount`中直接这样做，因为——你猜怎么着——我们已经设计、实现并测试了那个类。 <sup>2</sup>

### 实现命令模式

我们将从定义一个命令的接口开始:

```cs
public interface ICommand
{
  void Call();
}
```

有了这个接口，我们现在可以用它来定义一个`BankAccountCommand`，它将封装关于如何处理银行账户的信息:

```cs
public class BankAccountCommand : ICommand
{
  private BankAccount account;
  public enum Action
  {
    Deposit, Withdraw
  }
    private Action action;
    private int amount;

    public BankAccountCommand
      (BankAccount account, Action action, int amount) { ... }
  }
```

该命令中包含的信息包括:

*   要操作的帐户。

*   要采取的操作；选项集和存储操作的变量都在类中定义。

*   存入或取出的金额。

一旦客户提供了这些信息，我们就可以利用这些信息进行存款或取款:

```cs
public void Call()
{
  switch (action)
  {
    case Action.Deposit
      account.Deposit(amount);
      succeeded = true;
      break;
    case Action.Withdraw:
      succeeded = account.Withdraw(amount);
      break;
    default:
      throw new ArgumentOutOfRangeException();
  }
}
```

使用这种方法，我们可以创建命令，然后在命令上执行帐户权限的修改:

```cs
var ba = new BankAccount();
var cmd = new BankAccountCommand(ba,
  BankAccountCommand.Action.Deposit, 100);
cmd.Call(); // Deposited $100, balance is now 100
WriteLine(ba); // balance: 100
```

这会在我们的账户上存 100 美元。放轻松！如果你担心我们仍然向客户端公开原始的`Deposit()`和`Withdraw()`成员函数，那么，隐藏它们的唯一方法就是让命令成为`BankAccount`本身的内部类。

### 撤消操作

因为一个命令封装了关于对一个`BankAccount`的修改的所有信息，它同样可以回滚这个修改，并将其目标对象返回到其先前的状态。

首先，我们需要决定是否将撤销相关的操作放入我们的`Command`接口。出于简洁的目的，我将在这里这样做，但一般来说，这是一个需要尊重我们在本书开始时讨论的接口分离原则的设计决策。例如，如果您设想一些命令是最终的，并且不受撤销机制的影响，那么将`ICommand`拆分成`ICallable`和`IUndoable`可能是有意义的。

不管怎样，这是更新后的`ICommand`:

```cs
public interface ICommand
{
  void Call();
  void Undo();
}
```

这里有一个对`BankAccountCommand.Undo()`的天真(但可行)的实现，其动机是(不正确地)假设`Deposit()`和`Withdraw()`是对称操作:

```cs
public void Undo()
{
  switch (action)
  {
    case Action.Deposit:
      account.Withdraw(amount);
      break;
    case Action.Withdraw:
      account.Deposit(amount);
      break;
    default:
      throw new ArgumentOutOfRangeException();
  }
}
```

为什么这个实现被打破了？因为如果你试图提取相当于一个发达国家国内生产总值的金额，你不会成功，但当回滚交易时，我们没有办法知道它失败了！

为了获得这个信息，我们修改`Withdraw()`来返回一个成功标志:

```cs
public bool Withdraw(int amount)
{
  if (balance - amount >= overdraftLimit)
  {
    balance -= amount;
    Console.WriteLine($"Withdrew ${amount}, balance is now {balance}");
    return true; // succeeded
  }
  return false; // failed
}
```

那就好多了！我们现在可以修改整个`BankAccountCommand`来做两件事:

*   取款时，在内部存储一个`succeeded`标志。我们假设`Deposit()`不可能失败。

*   调用`Undo()`时使用该标志。

我们开始吧:

```cs
public class BankAccountCommand : ICommand
{
  ...
  private bool succeeded;
}
```

好了，现在我们有了标志，我们可以改进我们的`Undo()`实现了:

```cs
public void Undo()
{
  if (!succeeded) return;
  switch (action)
  {
    case Action.Deposit:
      account.Deposit(amount); // assumed to always succeed
      succeeded = true;
      break;
    case Action.Withdraw:
      succeeded = account.Withdraw(amount);
      break;
    default:
      throw new ArgumentOutOfRangeException();
  }
}
```

Tada！我们终于可以用一致的方式撤销撤回命令了。

```cs
var ba = new BankAccount();
var cmdDeposit = new BankAccountCommand(ba,
  BankAccountCommand.Action.Deposit, 100);
var cmdWithdraw = new BankAccountCommand(ba,
  BankAccountCommand.Action.Withdraw, 1000);
cmdDeposit.Call();
cmdWithdraw.Call();
WriteLine(ba); // balance: 100
cmdWithdraw.Undo();
cmdDeposit.Undo();
WriteLine(ba); // balance: 0
```

当然，这个练习的目的是说明除了存储关于要执行的操作的信息之外，命令还可以存储一些中间信息，这些信息对于审计之类的事情还是很有用的。如果您检测到一系列 100 次失败的取款尝试，您可以调查潜在的黑客攻击。

### 复合命令(也称为宏)

可以用两个命令模拟从账户 A 到账户 B 的资金转移:

1.  从 a 处提取 X 美元。

2.  将 X 美元存入 b。

如果不是创建和调用这两个命令，而是创建和调用一个封装了这两个命令的命令，那就太好了。这是我们将在后面讨论的复合设计模式的本质。

让我们定义一个框架复合命令。我将从`List<BankAccountCommand>`继承，当然，实现`ICommand`接口:

```cs
abstract class CompositeBankAccountCommand
  : List<BankAccountCommand>, ICommand
{
  public virtual void Call()
  {
    ForEach(cmd => cmd.Call());
  }

  public virtual void Undo()
  {
    foreach (var cmd in
      ((IEnumerable<BankAccountCommand>)this).Reverse())
    {
      cmd.Undo();
    }
  }
}
```

如您所见，`CompositeBankAccountCommand`既是列表又是`Command`，这符合复合设计模式的定义。我已经实现了`Undo()`和`Redo()`操作；注意，`Undo()`进程以相反的顺序执行命令；希望我不用解释*为什么*你希望这是默认行为。演员阵容在那里是因为一个`List<T>`有它自己的`void`-回归，突变`Reverse()`，这是我们绝对不想要的。如果你不喜欢你在这里看到的，你可以使用一个`for`循环或者其他不做原地反转的基本类型。

那么现在，专门用于转账的复合命令怎么样？我将它定义如下:

```cs
class MoneyTransferCommand : CompositeBankAccountCommand
{
  public MoneyTransferCommand(BankAccount from,
    BankAccount to, int amount)
  {
    AddRange(new []
    {
      new BankAccountCommand(from,
        BankAccountCommand.Action.Withdraw, amount),
      new BankAccountCommand(to,
        BankAccountCommand.Action.Deposit, amount)
    });
  }
}
```

如你所见，我们所做的只是提供一个构造函数来初始化对象。我们一直重用基类`Undo()`和`Redo()`实现。

![img/476082_2_En_15_Figa_HTML.jpg](img/476082_2_En_15_Figa_HTML.jpg)

但是等等，这不对吧？基类实现并不完全符合它，因为它们没有包含失败的思想。如果我不能从 A 处取钱，我就不应该把钱存到 B 处:整个链条会自动取消。

为了支持这一想法，需要进行更剧烈的变革。我们需要

*   给`Command`添加一个`Success`标志。这当然意味着我们不能再使用接口了——我们需要一个抽象类。

*   记录每一次操作*的成功或失败。*

*   确保该命令只有在最初成功时才能撤消。

*   引入一个名为`DependentCompositeCommand`的新中间类，它非常小心地回滚命令。

让我们假设我们已经执行了重构，使得`Command`现在是一个具有布尔`Success`成员的抽象类；现在的`BankAccountCommand`既是`Undo()`又是`Redo()`。

当调用每个命令时，我们只有在前一个命令成功的情况下才这样做；否则，我们只需将`success`标志设置为`false`。

```cs
public override void Call()
{
  bool ok = true;
  foreach (var cmd in this)
  {
    if (ok)
    {
      cmd.Call();
      ok = cmd.Success;
    }
    else
    {
      cmd.Success = false;
    }
  }
}
```

没有必要覆盖`Undo()`,因为我们的每个命令都检查它自己的`Success`标志，并且只有当它被设置为`true`时才撤销操作。这里有一个场景，演示了当源帐户没有足够的资金进行成功转账时，新方案的正确操作。

```cs
var from = new BankAccount();
from.Deposit(100);
var to = new BankAccount();

var mtc = new MoneyTransferCommand(from, to, 1000);
mtc.Call();
WriteLine(from); // balance: 100
WriteLine(to); // balance: 0
```

人们可以想象出一种更强的形式，在上面的代码中，复合命令只有在其所有部分都成功的情况下才会成功(想象一下这样一种转账，其中取款成功，但存款失败，因为帐户被锁定——您希望它通过吗？)–这有点难以实现，我把它留给读者作为练习。

本节的全部目的是说明当考虑到现实世界的业务需求时，一个简单的基于命令的方法是如何变得非常复杂的。你是否真的*需要*这种复杂性……嗯，这取决于你。

### 功能命令

命令设计模式通常使用类来实现。然而，也可以用函数的方式实现这种模式。

首先，有人可能会说，一个只有一个`Call()`方法的`ICommand`接口是完全不必要的:我们已经有了像`Func`和`Action`这样的委托，它们可以作为*事实上的*接口。类似地，在调用命令时，我们可以直接调用所述委托，而不是调用某个接口的成员。

下面是该方法的一个简单示例。我们首先简单地将`BankAccount`定义为

```cs
public class BankAccount
{
  public int Balance;
}
```

然后，我们可以定义不同的命令，作为独立的方法对银行帐户进行操作。或者，这些可以打包成现成的函数对象——两者之间没有真正的区别:

```cs
public void Deposit(BankAccount account, int amount)
{
  account.Balance += amount;
}

public void Withdraw(BankAccount account, int amount)
{
  if (account.Balance >= amount)
    account.Balance -= amount;
}
```

每一个方法都代表一个命令。因此，我们可以将命令捆绑在一个简单的列表中，并一个接一个地处理它们:

```cs
var ba = new BankAccount();
var commands = new List<Action>();

commands.Add(() => Deposit(ba, 100));
commands.Add(() => Withdraw(ba, 100));

commands.ForEach(c => c());
```

你可能会觉得这个模型是我们之前讨论`ICommand`时的模型的极大简化。毕竟，任何调用都可以简化为无参数的`Action`,它只是捕获 lambda 中所需的元素。然而，这种方法有明显的缺点，即:

*   *直接引用*:捕获特定对象的 lambda 必然会延长其寿命。虽然从正确性的角度来看这很好(您永远不会用一个不存在的对象调用命令)，但是有些情况下您希望命令比它们需要影响的对象持续更长时间。

*   `记录`:如果你想记录在一个账户上执行的每一个动作，你仍然需要某种命令处理器。但是如何确定调用的是哪个命令呢？你看到的只是一个`Action`或者类似的难以描述的代表；你如何确定它是存款还是取款或者完全不同的东西，比如复合命令？

*   `封送`:很简单，你不能封送一个 lambda。您也许可以编组一个表达式树(例如，一个`Expression<Func<>>`)，但即使这样，解析表达式树也不是最容易的事情。传统的基于 OOP 的方法更容易，因为类可以被确定性地序列化(反序列化)。

*   `二次操作`:与功能对象不同，OOP 命令(或其接口)可以定义除调用之外的操作。我们已经看到了像`Undo()`这样的例子，但是其他的操作可以包括像`Log()`、`Print()`或者其他的东西。函数式方法不会给你这种灵活性。

总而言之，虽然功能模式确实表示了一些需要完成的动作，但它只是封装了它的主要行为。一个函数很难检查/遍历，也很难序列化，如果它捕获了上下文，这显然会影响整个生命周期。慎用！

### 查询和命令-查询分离

命令-查询分离(CQS)的概念是指系统中的操作大致分为以下两类:

*   命令，是系统执行某些操作的指令，这些操作涉及状态突变，但不产生任何值

*   查询是对产生值但不改变状态的信息的请求

GoF 的书并没有将查询定义为一种独立的模式，所以为了彻底解决这个问题，我提出了以下非常简单的定义:

查询是一种特殊类型的命令，它不会改变状态。相反，查询指示组件提供一些信息，例如基于与一个或多个组件的交互计算的值。

那里。我们现在可以说，CQS 的两个部分都属于命令设计模式，唯一的区别是查询有返回值——当然，不是在`return`的意义上，而是具有任何命令处理器都可以初始化或修改的可变字段/属性。

## 摘要

命令设计模式很简单:它基本上建议组件可以使用封装指令的特殊对象相互通信，而不是将这些相同的指令指定为方法的参数。

有时候，你不希望这样的对象使目标发生变异，或者导致它做一些特定的事情；相反，您希望使用这样的对象从目标获取一些信息，在这种情况下，我们通常将这样的对象称为查询。虽然在大多数情况下，查询是依赖于方法的返回类型的不可变对象，但是当您希望返回的结果被其他组件修改时，会出现*和*的情况(例如，参见责任链“代理链”示例)。但是组件本身仍然没有修改，只有结果。

UI 系统中大量使用命令来封装典型的动作(例如，复制或粘贴)，然后允许通过几种不同的方式调用单个命令。例如，您可以通过使用顶级应用菜单、工具栏上的按钮、上下文菜单或按键盘快捷键来进行复制。

最后，这些动作可以组合成复合命令(宏)——可以被记录然后随意重放的动作序列。注意，复合命令也可以由其他复合命令组成(按照复合设计模式)。

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">Footnotes 1

我们有专门的历史调试工具，比如 Visual Studio 的 IntelliTrace 或 Undo LiveRecorder。

  2

您*可以*以命令优先的方式设计您的代码，也就是说，确保命令是您的对象提供的唯一可公开访问的 API。

 </aside>