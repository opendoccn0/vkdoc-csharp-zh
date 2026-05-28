# 七、创建类层次结构

在第六章中，您学习了如何创建类、添加属性和方法，以及在客户端代码中实例化类的对象实例。本章介绍了继承和多态的概念。

继承是任何 OOP 语言最强大和最基本的特性之一。使用继承，您可以创建封装通用功能的基类。其他类可以从这些基类派生。派生类继承基类的属性和方法，并根据需要扩展功能。

第二个基本的 OOP 特性是多态。`多态`让基类定义必须由任何派生类实现的方法。基类定义了派生类必须遵守的消息签名，但是方法的实现代码留给了派生类。多态的强大之处在于，客户知道他们可以用同样的方式实现基类的方法。即使方法的内部处理可能不同，客户端也知道方法的输入和输出是相同的。

阅读本章后，您将了解以下内容:
* 如何创建和使用基类
* 如何创建和使用派生类
* 访问修饰符如何控制继承
* 如何覆盖基类方法
* 如何实现接口
* 如何通过继承和接口实现多态

### 理解继承

任何 OOP 语言最强大的特性之一就是继承。继承是创建基类的能力，该基类具有可在从基类派生的类中使用的属性和方法。

### 创建基类和派生类

继承的目的是创建一个基类，它封装了相同类型的派生类可以使用的属性和方法。例如，您可以创建一个基类`Account`。在`Account`类中定义了一个`GetBalance`方法。然后，您可以创建两个单独的类:`SavingsAccount`和`CheckingAccount`。因为`SavingsAccount`类和`CheckingAccount`类使用相同的逻辑来检索余额信息，所以它们从基类`Account`继承了`GetBalance`方法。这使您能够创建一个更易于维护和管理的通用代码库。

然而，派生类不限于基类的属性和方法。派生类可能需要额外的方法和属性，这些方法和属性是它们所特有的。例如，从支票账户提款的业务规则可能要求维持最低余额。然而，从储蓄账户提款可能不需要最低余额。在这个场景中，派生的`CheckingAccount`和`SavingsAccount`类都需要它们自己对`Withdraw`方法的唯一定义。

要在 C# 中创建一个派生类，需要输入类名，后跟一个冒号(`:`)和基类名。以下代码演示了如何创建一个从`Account`基类派生的`CheckingAccount`类:
```cs
class Account
{
    long _accountNumber;

    public long AccountNumber
    {
        get { return _accountNumber; }
        set { _accountNumber = value; }
    }
    public double GetBalance()
    {
        //code to retrieve account balance from database
        return (double)10000;
    }
}

class CheckingAccount : Account
{
    double _minBalance;

    public double MinBalance
    {
        get { return _minBalance; }
        set { _minBalance = value; }
    }
    public void Withdraw(double amount)
    {
        //code to withdraw from account
    }
}
```

下面的代码可以由创建一个对象实例`CheckingAccount`的客户端实现。注意，客户端感觉不到对`GetBalance`方法的调用和对`Withdraw`方法的调用之间的区别。在这种情况下，客户端不知道`Account`类；相反，这两种方法似乎都是由`CheckingAccount`定义的。
```cs
CheckingAccount oCheckingAccount = new CheckingAccount();
double balance;
oCheckingAccount.AccountNumber = 1000;
balance = oCheckingAccount.GetBalance();
oCheckingAccount.Withdraw(500);
```

### 创建密封类

默认情况下，任何 C# 类都可以被继承。当创建可以被继承的类时，你必须小心不要以这样的方式修改它们，以至于派生类不再像预期的那样工作。如果不小心，您可能会创建难以管理和调试的复杂继承链。例如，假设您基于`Account`类创建了一个派生的`CheckingAccount`类。另一个程序员可以基于`CheckingAccount`创建一个派生类，并以你从未想过的方式使用它。(这很容易发生在沟通和设计方法不佳的大型编程团队中。)

通过使用`sealed`修饰符，您可以创建您知道不会从其派生的类。这种类型的班级通常被称为`密封`或`最终`班级。通过使一个类不可继承，可以避免与修改基类代码相关的复杂性和开销。下面的代码演示了在构造类定义时如何使用`sealed`修饰符:
```cs
sealed class CheckingAccount : Account
```

### 创建抽象类

在这个例子中，客户端可以通过派生的`CheckingAccount`类的实例或者直接通过基类`Account`的实例来访问`GetBalance`方法。有时，你可能想要一个不能被客户端代码实例化的基类。必须通过派生类来访问该类的方法和属性。在这种情况下，您使用`abstract`修饰符来构造基类。以下代码显示了带有`abstract`修饰符的`Account`类定义:
```cs
abstract class Account
```

这使得`Account`类成为一个抽象类。为了让客户端能够访问`GetBalance`方法，它们必须创建一个派生的`CheckingAccount`类的实例。

### 在基类中使用访问修饰符

当使用继承设置类层次结构时，必须管理如何访问类的属性和方法。到目前为止，你看到的两个访问修饰符是 `public` 和 `private`。如果基类的方法或属性被公开为 `public`，则派生类和派生类的任何客户端都可以访问它。如果将基类的属性或方法公开为 `private`，则派生类或客户端不能直接访问它。

您可能希望向派生类公开基类的属性或方法，而不是向派生类的客户端公开。在这种情况下，使用受保护的访问修饰符。下面的代码演示了 `protected` 访问修饰符的用法:
```cs
protected double GetBalance()
{
    //code to retrieve account balance from database
    return (double)10000;
}
```

通过将`GetBalance`方法定义为受保护的，它可以被派生类`CheckingAccount`访问，但是不能被访问`CheckingAccount`类实例的客户端代码访问。

#### 活动 7-1。使用基类和派生类实现继承 NCE

在本活动中，您将熟悉以下内容:
* 创建基类和继承其方法的派生类
* 使用受保护的访问修饰符来限制基类方法的使用
* 创建抽象基类

**创建基类和派生类**

要创建`Account`类，请遵循以下步骤:
1.  启动 Visual Studio。选择`文件` -> `打开` -> `项目`。
2.  导航到`Activity7_1Starter`文件夹，单击`Activity7_1.sln`文件，然后单击“打开”。当项目打开时，它将包含一个出纳员表单。稍后您将使用这个表单来测试您创建的类。
3.  在“解决方案资源管理器”窗口中，右键单击项目节点并选择“添加” -> “类”。
4.  在“添加新项”对话框中，将类文件重命名为`Account.cs`，然后单击“打开”。`Account.cs`文件被添加到项目中，`Account`类定义代码被添加到该文件中。
5.  将以下代码添加到类定义文件中，以创建私有实例变量（`private`是实例变量的默认修饰符）：
    ```cs
    int _accountNumber;
    ```
6.  将以下`GetBalance`方法添加到类定义：
    ```cs
    public double GetBalance(int accountNumber)
    {
        _accountNumber = accountNumber;
        //Data normally retrieved from database.
        if (_accountNumber == 1)
        {
            //...
        }
    }
    ```

7.  After the `Account` class, add the following code to create the `CheckingAccount` and `SavingsAccount` derived classes:

    ```csharp
    class CheckingAccount : Account
    {
    }

    class SavingsAccount : Account
    {
    }
    ```

8.  选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 测试类别

要测试这些类，请遵循以下步骤:

1.  在代码编辑器中打开柜员表单，找到`btnGetBalance`点击事件代码。

2.  Inside the event procedure, prior to the `try` block, declare and instantiate a variable of type `CheckingAccount` called `oCheckingAccount`, a variable of type `SavingsAccount` called `oSavingsAccount`, and a variable of type `Account` called `oAccount`:

    ```csharp
    CheckingAccount oCheckingAccount = new CheckingAccount();
    SavingsAccount oSavingsAccount = new SavingsAccount();
    Account oAccount = new Account();
    ```

3.  Depending on which radio button is selected, call the `GetBalance` method of the appropriate object and pass the account number value from the `AccountNumber` text box. Show the return value in the `Balance` text box. Place the following code in the `try` block prior to the `catch` statement:

    ```csharp
    if (rdbChecking.Checked)
    {
        txtBalance.Text =
        oCheckingAccount.GetBalance(int.Parse(txtAccountNumber.Text)).ToString();
    }
    else if (rdbSavings.Checked)
    {
        txtBalance.Text =
        oSavingsAccount.GetBalance(int.Parse(txtAccountNumber.Text)).ToString();
    }
    else if (rdbGeneral.Checked)
    {
        txtBalance.Text =
        oAccount.GetBalance(int.Parse(txtAccountNumber.Text)).ToString();
    }
    ```

4.  选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

5.  选择调试![image](img/arrow.jpg)开始运行项目。输入账号 1，并单击支票账户类型的获取余额按钮。你应该得到 1000 英镑的余额。测试其他帐户类型。您应该得到相同的结果，因为所有的类都在使用基类中定义的相同的`GetBalance`函数。

6.  测试后，关闭窗体，这将停止调试器。

## 将基类方法的使用限制在其派生类中

此时，基类的`GetBalance`方法是公共的，这意味着它可以被派生类及其客户端访问。让我们改变这一点，使`GetBalance`方法只能被派生类单独访问，而不能被它们的客户端访问。要以这种方式保护`GetBalance`方法，请遵循以下步骤:

1.  找到`Account`类的`GetBalance`方法。

2.  将`GetBalance`方法的访问修饰符从`public`改为`protected`。

3.  切换到 frmTeller 代码编辑器，找到`btnGetBalance` click 事件代码。

4.  将光标悬停在对`oCheckingAccount`对象的`GetBalance`方法的调用上。您将看到一条警告，指出它是一个受保护的函数，在此上下文中不可访问。

5.  注释掉`try`和`catch`语句之间的代码。

6.  切换到 Account.cs 代码编辑器。

7.  Add the following code to create the following private instance variable to the `SavingsAccount` class definition file:

    ```csharp
    double _dblBalance;
    ```

8.  Add the following `Withdraw` method to the `SavingsAccount` class. This function calls the protected method of the `Account` base class:

    ```csharp
    public double Withdraw(int accountNumber, double amount)
    {
        _dblBalance = GetBalance(accountNumber);
        if (_dblBalance >= amount)
        {
            _dblBalance -= amount;
            return _dblBalance;
        }
        else
        {
            return -1; //Not enough funds
        }
    }
    ```

9.  选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 测试受保护的基类方法

要测试`Withdraw`方法，请遵循以下步骤:

1.  在代码编辑器中打开 frmTeller 表单，找到`btnWithdraw` click 事件代码。

2.  Inside the event procedure, prior to the `try` block, declare and instantiate a variable of type `SavingsAccount` called `oSavingsAccount`.

    ```csharp
    SavingsAccount oSavingsAccount = new SavingsAccount();
    ```

3.  Call the `Withdraw` method of the `oSavingsAccount`. Pass the account number value from the `AccountNumber` text box and the withdrawal amount from the `Amount` text box. Show the return value in the `Balance` text box. Place the following code in the `try` block prior to the `catch` statement:

    ```csharp
    txtBalance.Text = oSavingsAccount.Withdraw
    (int.Parse(txtAccountNumber.Text),double.Parse(txtAmount.Text)).ToString();
    ```

4.  选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

5.  选择调试![image](img/arrow.jpg)开始运行项目。

## 将基类的所有成员限制在其派生类中使用

因为`Account`基类是公共的，所以它可以被派生类的客户端实例化。您可以通过使`Account`基类成为抽象类来改变这一点。抽象类只能被它的派生类访问，不能被它们的客户端实例化和访问。要创建并测试抽象类的可访问性，请遵循以下步骤:

1.  在 Account.cs 代码中找到`Account`类定义。

2.  Add the `abstract` keyword to the class definition code, like so:
    `abstract class Account`

3.  Select Build ![image](img/arrow.jpg) Build Solution. You should receive a build error in the Error List window. Find the line of code causing the error.
    `Account oAccount` = `new Account();`

4.  注释掉该行代码，然后再次选择 Build ![image](img/arrow.jpg) Build Solution。它现在应该没有任何错误。

5.  保存并关闭项目。

## 重写基类的方法

当派生类从基类继承方法时，它继承该方法的实现。作为基类的设计者，您可能希望让派生类以自己独特的方式实现该方法。这就是所谓的重写基类方法。

默认情况下，派生类不能覆盖其基类的实现代码。要允许覆盖基类方法，必须在方法定义中包含关键字`virtual`。在派生类中，使用相同的方法签名定义一个方法，并使用`override`关键字指示它正在重写一个基类方法。下面的代码演示了在`Account`基类中创建一个可重写的`Deposit`方法:

```cs
public virtual  void Deposit(double amount)
{
    //Base class implementation
}
```

要覆盖派生的`CheckingAccount`类中的`Deposit`方法，请使用以下代码:

```cs
public override void Deposit(double amount)
{
    //Derived class implementation
}
```

需要注意的一个场景是当一个派生类从基类继承，第二个派生类从第一个派生类继承。当一个方法重写基类中的一个方法时，它在默认情况下变成可重写的。为了限制重写方法在继承链上被重写，您必须在派生类的方法定义中在`override`关键字之前包含`sealed`关键字。如果`CheckingAccount`类派生自,`CheckingAccount`类中的以下代码防止覆盖`Deposit`方法:

```cs
public sealed override void Deposit(double amount)
{
    //Derived class implementation
}
```

当您指示基类方法是可重写的时，派生类可以选择重写该方法或使用基类提供的实现。在某些情况下，您可能希望使用基类方法作为派生类的模板。基类没有实现代码，但用于定义派生类中使用的方法签名。这种类型的类被称为抽象基类。你用抽象关键字定义类和方法。以下代码用于通过抽象`Deposit`方法创建抽象`Account`基类:

```cs
public abstract class Account
{
    public abstract void Deposit(double amount);
}
```

注意，因为在基类中没有为`Deposit`方法定义实现代码，所以省略了方法体。

## 从基类调用派生类方法

可能会出现这样的情况:从基类的另一个方法调用基类中可重写的方法，而派生类重写基类的方法。当从派生类的实例调用基类方法时，基类将调用派生类的重写方法。下面的代码显示了这种情况的一个例子。一个`CheckingAccount`基类包含一个可重写的`GetMinBalance`方法。从`CheckingAccount`类继承而来的`InterestBearingCheckingAccount`类覆盖了`GetMinBalance`方法。

```cs
class CheckingAccount
{
    private double _balance = 2000;

    public double Balance
    {
        get { return _balance; }
    }
    public virtual double GetMinBalance()
    {
        return 200;
    }
    public virtual void Withdraw(double amount)
    {
        double minBalance = GetMinBalance();
        if (minBalance < (Balance - amount))
        {
            _balance -= amount;
        }
        else
        {
            throw new Exception("Minimum balance error.");
        }
    }
}
class InterestBearingCheckingAccount : CheckingAccount
{
    public override double GetMinBalance()
    {
        return 1000;
    }
}
```

客户端创建了一个`InterestBearingCheckingAccount`类的对象实例，并调用了`Withdraw`方法。在这种情况下，执行`InterestBearingCheckingAccount`类的被覆盖的`GetMinimumBalance`方法，并使用最小余额 1000。

```cs
InterestBearingCheckingAccount oAccount = new InterestBearingCheckingAccount();
oAccount.Withdraw(500);
```

当调用`Withdraw`方法时，您可以在它前面加上`this`限定符:

```cs
double minBalance = this.GetMinBalance();
```

因为如果没有使用限定符，那么`this`限定符就是默认的限定符，所以代码的执行方式和前面演示的一样。执行该方法的最大派生类实现(已实例化)。换句话说，如果客户端实例化了一个`InterestBearingCheckingAccount`类的实例，如前所述，基类对`GetMinimumBalance`的调用是针对派生类的实现的。另一方面，如果客户创建了一个`CheckingAccount`类的实例，基类对`GetMinimumBalance`的调用是针对它自己的实现的。

## 从派生类中调用基类方法

在某些情况下，您可能希望开发一个派生类方法，该方法仍然使用基类中的实现代码，但也用自己的实现代码来扩充它。在这种情况下，您在派生类中创建一个重写方法，并使用`base`限定符调用基类中的代码。下面的代码演示了`base`限定符的用法:

```cs
public override void Deposit(double amount)
{
    base.Deposit(amount);
    //Derived class implementation.
}
```

## 基类的重载方法

派生类继承的方法可以被重载。重载类的方法签名必须使用与重载方法相同的名称，但参数列表必须不同。这与重载同一类的方法是一样的。下面的代码演示派生方法的重载:

```cs
class CheckingAccount
{
    public void Withdraw(double amount)
    {
    }
}
class InterestBearingCheckingAccount : CheckingAccount
{
    public void Withdraw(double amount, double minBalance)
    {
    }
}
```

实例化`InterestBearingCheckingAccount`实例的客户端代码可以访问两个`Withdraw`方法。

# 活动 7-2：重写基类方法

```cs
InterestBearingCheckingAccount oAccount = new InterestBearingCheckingAccount();
oAccount.Withdraw(500);
oAccount.Withdraw(500, 200);
```

## 隐藏基类方法

如果派生类中的方法与基类方法具有相同的方法签名，但是没有用关键字`override`标记，那么它实际上隐藏了基类的方法。虽然这可能是有意的行为，但有时它可能会在无意中发生。虽然代码仍然可以编译，但是 IDE 会发出警告，询问这是否是预期的行为。如果您打算隐藏基类方法，您应该在派生类的方法定义中显式使用`new`关键字。使用`new`关键字将向 IDE 表明这是预期的行为，并消除警告。下面的代码演示隐藏基类方法：

```cs
class CheckingAccount
{
    public virtual void Withdraw(double amount)
    {
    }
}

class InterestBearingCheckingAccount : CheckingAccount
{
    public new void Withdraw(double amount)
    {
    }
    public void Withdraw(double amount, double minBalance)
    {
    }
}
```

在本活动中，您将熟悉以下内容：
* 覆盖基类的方法
* 在派生类中使用基限定符

## 覆盖基类方法

要覆盖`Account`类，请遵循以下步骤：

1. 开始 VS。选择文件 > 打开 > 项目。
2. 导航到 `Activity7_2Starter` 文件夹，单击 `Activity7_2.sln` 文件，然后单击“打开”。当项目打开时，它将包含一个出纳员表单。稍后您将使用这个表单来测试您将创建的类。该项目还包含一个 `BankClasses.cs` 文件。这个文件包含了基类`Account`和派生类`SavingsAccount`和`CheckingAccount`的代码。
3. 检查基类`Account`中定义的`Withdraw`方法。该方法检查帐户中是否有足够的资金，如果有，则更新余额。您将在`CheckingAccount`类中覆盖这个方法，以确保维持最小的平衡。
4. 将`Account`类中的`Withdraw`方法定义更改为可重写的，如下所示：
    `public virtual double Withdraw(double amount)`
5. 将以下`GetMinimumBalance`方法添加到`CheckingAccount`类定义中：
    `public double GetMinimumBalance()`
    `{`
    `return 200;`
    `}`
6. 将以下覆盖的`Withdraw`方法添加到`CheckingAccount`类定义中。此方法添加了一个检查，以确保提款后维持最小余额。
    `public override double Withdraw(double amount)`
    `{`
    `if (Balance >= amount + GetMinimumBalance())`
    `{`
    `_balance -= amount;`
    `return Balance;`
    `}`
    `else`
    `{`
    `return -1; //Not enough funds`
    `}`
    `}`
7. 选择构建 > 构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 测试被覆盖的方法

要测试您已经创建的修改过的`Withdraw`方法，请遵循以下步骤：

1. 在代码编辑器中打开 `frmTeller` 表单，找到`btnWithdraw` click 事件代码。
2. 根据所选的单选按钮，调用相应对象的`Withdraw`方法，并传递`txtAmount`文本框的值。在`try`块中添加以下代码，以在`txtBalance`文本框中显示返回值：
    `if (rdbChecking.Checked)`
    `{`
    `oCheckingAccount.AccountNumber = int.Parse(txtAccountNumber.Text);`
    `txtBalance.Text = oCheckingAccount.Withdraw(double.Parse(txtAmount.Text)).ToString();`
    `}`
    `else if (rdbSavings.Checked)`
    `{`
    `oSavingsAccount.AccountNumber = int.Parse(txtAccountNumber.Text);`
    `txtBalance.Text = oSavingsAccount.Withdraw(double.Parse(txtAmount.Text)).ToString();`
    `}`
3. 选择构建 > 构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。
4. 选择调试 > 开始运行项目。
5. 输入帐号 1，选择“检查”选项按钮，然后单击“获取余额”按钮。你应该得到 1000 英镑的余额。
6. 输入取款金额 200，然后单击取款按钮。您应该会得到 800 英镑的余额。
7. 输入取款金额 700，然后点击取款按钮。您应该得到-1(表示资金不足),因为最终余额将小于最小余额 200。
8. 输入帐号 1，选择“储蓄”选项按钮，然后单击“获取余额”按钮。你应该得到 1000 英镑的余额。
9. 输入取款金额 600，然后点击取款按钮。您应该会得到 400 英镑的余额。
10. 输入取款金额 400，然后点击取款按钮。您应该得到一个 0 的结果余额，因为对于使用`Account`基类的`Withdraw`方法的储蓄帐户，没有最小余额。
11. 测试后，关闭窗体，这将停止调试器。

## 使用基本限定符调用基类方法

此时，`CheckingAccount`类的`Withdraw`方法覆盖了`Account`类的`Withdraw`方法。不执行基类的方法中的任何代码。现在您将修改代码，这样当执行`CheckingAccount`类的代码时，它也会执行基类的`Withdraw`方法。遵循这些步骤:

1. 找到`Account`类的`Withdraw`方法。
2. 更改实现代码，使其将余额减少传入的金额。
    `public virtual double Withdraw(double amount)`
    `{`
    `_balance -= amount;`
    `return Balance;`
    `}`
3. 更改`CheckingAccount`类的`Withdraw`方法，使其在检查资金是否充足后，调用`Account`基类的`Withdraw`方法。
    `public override double Withdraw(double amount)`
    `{`
    `if (Balance >= amount + GetMinimumBalance())`
    `{`
    `return base.Withdraw(amount);`
    `}`

`else`

`{`

`return -1; //Not enough funds.`

`}`

`}`

4. 向 `SavingsAccount` 类添加一个 `Withdraw` 方法，该方法与 `CheckingAccount` 类的 `Withdraw` 方法类似，但不检查最低余额。

```cs
public override double Withdraw(double amount)

{

    if (Balance > = amount)

    {

        return base.Withdraw(amount);

    }

    else

    {

        return -1; //Not enough funds.

    }

}
```

5.  选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 测试基础改性剂的使用

要测试 `Withdraw` 方法，请遵循以下步骤:

1.  选择调试![image](img/arrow.jpg)开始。

2.  输入帐号 1，选择“检查”选项按钮，然后单击“获取余额”按钮。你应该得到 1000 英镑的余额。

3.  输入取款金额 600，然后点击取款按钮。您应该会得到 400 英镑的余额。

4.  输入取款金额 300，然后单击取款按钮。您应该得到 a -1(资金不足),因为最终余额将小于 200 的最小值。

5.  输入帐号 1，选择“储蓄”选项按钮，然后单击“获取余额”按钮。你应该得到 1000 英镑的余额。

6.  输入取款金额 600，然后点击取款按钮。您应该会得到 400 英镑的余额。

7.  输入取款金额 300，然后单击取款按钮。您应该得到 100 的结果余额，因为使用 `Account` 基类的 `Withdraw` 方法的储蓄账户没有最小余额。

8.  测试后，关闭窗体，这将停止调试器。

## 实现接口

如前所述，您可以创建一个抽象基类，它不包含任何实现代码，但定义了从基类继承的任何类必须使用的方法签名。当使用抽象类时，从它派生的类必须实现它的继承方法。您可以使用另一种技术来实现类似的结果。在这种情况下，不是定义一个抽象类，而是定义一个定义方法签名的接口。

实现接口的类被合同要求实现接口签名定义，并且不能改变它。这种技术有助于确保使用这些类的客户端代码知道哪些方法可用、应该如何调用它们以及预期的返回值。下面的代码显示了如何声明接口定义:

```cs
public interface IAccount
{
   string GetAccountInfo(int accountNumber);
}
```

类通过在类名后使用分号后跟接口名来实现接口。当一个类实现一个接口时，它必须为该接口定义的所有方法提供实现代码。下面的代码演示了 `CheckingAccount` 如何实现 `IAccount` 接口:

```cs
public class CheckingAccount : IAccount
{
    public string GetAccountInfo(int accountNumber)
    {
        return "Printing checking account info";
    }
}
```

因为实现接口和从抽象基类继承是相似的，所以你可能会问为什么要使用接口。使用接口的一个好处是一个类可以实现多个接口。那个 .NET Framework 不支持从多个类继承。作为多重继承的一种变通方法，实现多个接口的能力也包括在内。接口对于跨不同类型的类实施通用功能也很有用。

## 理解多态

多态是从同一基类继承的派生类以自己独特的方式响应同一方法调用的能力。这简化了客户端代码，因为客户端代码不需要担心它引用的是哪个类类型，只要这些类类型实现相同的方法接口。

例如，假设您希望银行应用中的所有帐户类都包含一个 `GetAccountInfo` 方法，该方法具有相同的接口定义，但基于帐户类型有不同的实现。客户端代码可以遍历一组 account-type 类，编译器将在运行时确定需要执行哪个特定的 account-type 实现。如果您后来添加了一个实现了 `GetAccountInfo` 方法的新帐户类型，那么您不需要修改现有的客户端代码。

您可以通过使用继承或实现接口来实现多态。下面的代码演示了继承的用法。首先，定义基类和派生类。

```cs
public abstract class Account
{
   public abstract string GetAccountInfo();
}

public class CheckingAccount : Account
{
   public override string GetAccountInfo()
   {
       return "Printing checking account info";
   }
}
public class SavingsAccount : Account
{
    public override string GetAccountInfo()
    {
        return "Printing savings account info";
    }
}
```

然后创建一个类型为 `Account` 的列表，并添加一个 `CheckingAccount` 和一个 `SavingsAccount`。

```cs
List<Account> AccountList = new List<Account>();
CheckingAccount oCheckingAccount = new CheckingAccount();
SavingsAccount oSavingsAccount = new SavingsAccount();
AccountList.Add(oCheckingAccount);
AccountList.Add(oSavingsAccount);
```

然后循环遍历 `List` 并调用每个 `Account` 的 `GetAccountInfo` 方法。每个 `Account` 类型都将实现自己的 `GetAccountInfo` 实现。

```cs
foreach (Account a in AccountList)
{
    MessageBox.Show(a.GetAccountInfo());
}
```

您也可以通过使用接口获得类似的结果。不是从基类 `Account` 继承，而是定义并实现一个 `IAccount` 接口。

```cs
public interface IAccount
 {
    string GetAccountInfo();
}

public class CheckingAccount : IAccount
{
    public string GetAccountInfo()
    {
        return "Printing checking account info";
    }
}
public class SavingsAccount : IAccount
{
    public string GetAccountInfo()
    {
        return "Printing savings account info";
    }
}
```

然后创建一个类型为 `IAccount` 的列表，并添加一个 `CheckingAccount` 和一个 `SavingsAccount`。

```cs
List<IAccount> AccountList = new List<IAccount>();
CheckingAccount oCheckingAccount = new CheckingAccount();
SavingsAccount oSavingsAccount = new SavingsAccount();
AccountList.Add(oCheckingAccount);
AccountList.Add(oSavingsAccount);
```

然后循环遍历 `AccountList` 并调用每个 `Account` 的 `GetAccountInfo` 方法。每个 `Account` 类型都将实现自己的 `GetAccountInfo` 实现。

```cs
foreach (IAccount a in AccountList)
{
    MessageBox.Show(a.GetAccountInfo());
}
```

### 活动 7-3。实现多态

在本活动中，您将熟悉以下内容:

*   通过继承创建多态

*   通过接口创建多态

**使用继承实现多态**

要使用继承实现多态，请遵循以下步骤:

1.  启动 Visual Studio。选择文件![image](img/arrow.jpg)新建![image](img/arrow.jpg)项目。

# C# 多态性教程

## 创建抽象基类和派生类

2. 选择 C# 模板下的控制台应用模板。将项目命名为`活动 7_3`。

3. 该项目包含一个`Program.cs`文件。这个文件包含一个启动 Windows 控制台应用的`Main`方法。在解决方案资源管理器窗口中右键单击项目节点，并选择 Add ![image](img/arrow.jpg) class。将文件命名为`Account.cs`。

4. 在`Account.cs`文件中修改代码以创建一个抽象基类`Account`。包括一个`accountNumber`属性和一个无参数并返回字符串的抽象方法`GetAccountInfo`。

    ```csharp
    public abstract class Account
    {
        private int _accountNumber;
        public int AccountNumber
        {
            get { return _accountNumber; }
            set { _accountNumber = value; }
        }
        public abstract string GetAccountInfo();
    }
    ```

5. 添加以下代码以创建两个派生类：`CheckingAccount`和`SavingsAccount`。这些类将重写基类的`GetAccountInfo`方法。

    ```csharp
    public class CheckingAccount : Account
    {
        public override string GetAccountInfo()
        {
            return "Printing checking account info for account number "
            + AccountNumber.ToString();
        }
    }

    public class SavingsAccount : Account
    {
        public override string GetAccountInfo()
        {
            return "Printing savings account info for account number "
            + AccountNumber.ToString();
        }
    }
    ```

6. 选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 测试多态继承方法

要测试多态方法，请遵循以下步骤：

1. 在代码编辑器中打开`Program.cs`文件，找到`Main`方法。

2. 创建一个账户类型列表的实例。

    ```csharp
    List<Account> AccountList = new List<Account>();
    ```

3. 创建`CheckingAccount`和`SavingsAccount`的实例。

    ```csharp
    CheckingAccount oCheckingAccount = new CheckingAccount();
    oCheckingAccount.AccountNumber = 100;
    SavingsAccount oSavingsAccount = new SavingsAccount();
    oSavingsAccount.AccountNumber = 200;
    ```

4. 使用列表的`Add`方法将`oCheckingAccount`和`oSavingsAccount`添加到列表中。

    ```csharp
    AccountList.Add(oCheckingAccount);
    AccountList.Add(oSavingsAccount);
    ```

5. 循环遍历列表，调用列表中每种账户类型的`GetAccountInfo`方法，并在控制台窗口中显示结果。

    ```csharp
    foreach (Account a in AccountList)
    {
        Console.WriteLine(a.GetAccountInfo());
    }
    Console.ReadLine();
    ```

6. 选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

7. 选择调试![image](img/arrow.jpg)开始运行项目。您应该看到一个控制台窗口，显示列表中每个对象的`GetAccountInfo`方法的返回字符串。

8. 测试完多态后，按 enter 键关闭控制台窗口，这将停止调试器。

## 使用接口实现多态

要使用接口实现多态，请遵循以下步骤：

1. 在代码编辑器中查看`Account.cs`文件的代码。

2. 注释掉`Account`、`CheckingAccount`和`SavingsAccount`类的代码。

3. 定义一个包含`GetAccountInfo`方法的接口`IAccount`。

    ```csharp
    public interface IAccount
    {
        string GetAccountInfo();
    }
    ```

4. 添加以下代码以创建两个类：`CheckingAccount`和`SavingsAccount`。这些类将实现`IAccount`接口。

    ```csharp
    public class CheckingAccount : IAccount
    {
        private int _accountNumber;
        public int AccountNumber
        {
            get { return _accountNumber; }
            set { _accountNumber = value; }
        }
        public string GetAccountInfo()
        {
            return "Printing checking account info for account number "
            + AccountNumber.ToString();
        }
    }

    public class SavingsAccount : IAccount
    {
        private int _accountNumber;
        public int AccountNumber
        {
            get { return _accountNumber; }
            set { _accountNumber = value; }
        }
        public string GetAccountInfo()
        {
            return "Printing savings account info for account number "
            + AccountNumber.ToString();
        }
    }
    ```

5. 选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 测试多态接口方法

要测试多态方法，请遵循以下步骤：

1. 在代码编辑器中打开`Program.cs`文件，找到`Main`方法。

2. 修改代码以创建一个`IAccount`类型列表的实例。

    ```csharp
    List<IAccount> AccountList = new List<IAccount>();
    ```

## 步骤3：修改循环代码
修改每个循环的代码，使其遍历列表并调用列表中每个 `IAccount` 类型的 `GetAccountInfo` 方法。

```csharp
foreach (IAccount a in AccountList)
{
    Console.WriteLine(a.GetAccountInfo());
}

Console.ReadLine();
```

## 步骤4：构建解决方案
选择“生成”![image](img/arrow.jpg)“生成解决方案”。确保“错误列表”窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 步骤5：运行项目
选择“调试”![image](img/arrow.jpg)“开始运行（不调试）”。您应该看到一个控制台窗口，显示列表中每个对象的 `GetAccountInfo` 方法的返回字符串。

## 步骤6：结束调试
测试完多态后，按 `Enter` 键关闭控制台窗口，这将停止调试器。

## 本章摘要
本章向您介绍了 OOP 的两个最强大的特性：继承和多态。不管使用什么语言，知道如何实现这些特性是成为一名成功的面向对象程序员的基础。

在第八章中，你将仔细观察应用中的对象是如何协作的。涵盖的主题包括对象如何相互传递消息，事件如何驱动程序，数据如何在类的实例之间共享，以及如何处理异常。