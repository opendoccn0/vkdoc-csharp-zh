# 六、创建类

在第五章中，你看了 .NET 框架的开发以及程序如何在框架下执行。那一章向您介绍了 Visual Studio IDE，并且您对使用它有了一些熟悉。您现在可以开始编码了！本章是向您介绍如何在 C# 中创建和使用类的系列文章的第一章。它涵盖了创建和使用类的基础知识。您将创建类，添加属性和方法，并在客户端代码中实例化这些类的对象实例。

阅读本章后，您应该熟悉以下内容:

*   OOP 中使用的对象如何依赖于类定义文件

*   封装在面向对象程序设计中的重要作用

*   如何定义类的属性和方法

*   类构造函数的用途

*   如何在客户端代码中使用类的实例

*   重载类构造函数和方法的过程

*   如何用 Visual Studio 创建和测试类定义文件

## 引入对象和类

在 OOP 中，你在程序中使用对象来封装与程序所处理的实体相关的数据。例如，人力资源应用需要与雇员一起工作。员工具有需要跟踪的相关属性。您可能对员工姓名、地址、部门等感兴趣。虽然您跟踪所有员工的相同属性，但是每个员工都有这些属性的唯一值。在人力资源应用中，`Employee` 对象获取并修改与雇员相关的属性。在面向对象的程序设计中，对象的属性被称为特性。

除了雇员的属性，人力资源应用还需要一组由 `Employee` 对象公开的既定行为。例如，人力资源部门感兴趣的一个员工行为是请求休假的能力。在 OOP 中，对象通过方法公开行为。对象包含一个封装实现代码的 `RequestTimeOff` 方法。

OOP 中使用的对象的属性和方法是通过类定义的。类是一个蓝图，它定义了作为类的实例创建的对象的属性和行为。如果您已经完成了应用的正确分析和设计，那么您应该能够参考 UML 设计文档来确定需要构造哪些类以及这些类将包含哪些属性和方法。UML 类图包含了构建系统类所需的初始信息。

为了演示使用 C# 构建一个类，您将看到一个简单的 `Employee` 类的代码。`Employee` 类将拥有封装和处理雇员数据的属性和方法，作为虚构的人力资源应用的一部分。

### 定义类别

让我们检查创建类定义所需的源代码。第一行代码将代码块定义为一个类定义，使用关键字 `class` 后跟类名。类定义的主体由一个左右花括号括起来。代码块的结构如下:

```cs
class Employee
{
}
```

### 创建类属性

定义了类代码块的起点和终点之后，下一步是定义类中包含的实例变量(通常称为字段)。这些变量保存类的实例将操作的数据。关键字 `private` 确保这些实例变量只能由类内部的代码操作。以下是实例变量定义:

```cs
private int _empID;
private string _loginName;
private string _password;
private string _department;
private string _name;
```

当该类(客户端代码)的用户需要查询或设置这些实例变量的值时，公共属性会向它们公开。在代码的属性块中有一个 `Get` 块和一个 `Set` 块。`Get` 块将私有实例变量的值返回给该类的用户。这段代码提供了一个可读的属性。`Set` 块提供写使能属性；它将客户端代码发送的值传递给相应的私有实例变量。下面是一个属性块的示例:

```cs
public string Name
{
    get { return _name; }
    set { _name = value; }
}
```

有时，您可能希望限制对属性的访问，以便客户端代码可以读取属性值，但不能更改它。通过删除属性块中的 `set` 块，您创建了一个只读属性。以下代码显示了如何将 `EmployeeID` 属性设为只读:

```cs
public int EmployeeID
{
    get { return _empID; }
}
```

![image](img/sq.jpg) **注意** `private` 和 `public` 关键字影响代码的范围。有关范围的更多信息，请参见附录 A。

OOP 的新手经常会问，为什么有必要做这么多工作来获取和设置属性。难道不能创建用户可以直接读写的公共实例变量吗？答案在于 OOP 的基本原则之一:封装。封装意味着客户端代码不能直接访问数据。当处理数据时，客户端代码必须使用通过类的实例访问的明确定义的属性和方法。以下是以这种方式封装数据的一些好处:

*   防止对数据的未授权访问

*   通过错误检查确保数据完整性

*   创建只读或只写属性

*   将类的用户与实现代码中的更改隔离开来

例如，您可以通过以下代码检查以确保密码至少有六个字符长:

```cs
public string Password
{
    get { return _password; }
    set
    {
        if (value.Length >= 6)
        {
            _password = value;
        }
        else
        {
            throw new Exception("Password must be at least 6 characters");
        }
    }
}
```

### 创建类方法

类方法定义了类的行为。例如，下面为 `Employee` 类定义了一个验证雇员登录的方法:

```cs
public Boolean Login(string loginName, string password)
{
    if (loginName == "Jones" & password == "mj")
    {
        _empID = 1;
        Department = "HR";
        Name = "Mary Jones";
        return true;
    }
    else if (loginName == "Smith" & password == "js")
    {
        _empID = 2;
        Department = "IS";
        Name = "Jerry Smith";
        return true;
    }
    else
    {
        return false;
    }
}
```

当客户端代码调用该类的 `Login` 方法时，登录名和密码被传递给该方法(这些被称为输入参数)。检查参数。如果它们匹配一个当前的雇员，那么该类的实例将被该雇员的属性填充，一个布尔值 `true` 将被传递回调用代码。如果登录名和密码与当前雇员不匹配，一个布尔值 `false` 被传递回客户端代码。`return` 关键字用于将控制权返回给具有指定值的客户端代码。

在前面的方法中，一个值被返回给客户端代码。这由 `Boolean` 关键字指示，该关键字将布尔值类型分配给返回值。下面的 `AddEmployee` 方法是 `Employee` 类的另一个方法。当一个雇员需要被添加到数据库中时，它被调用，并将新分配的雇员 ID(作为整数类型)返回给客户机。该方法还用新添加的雇员的属性填充了 `Employee` 类的对象实例。

```cs
public int AddEmployee(string loginName, string password,
            string department, string name)
{
    //Data normally saved to database.
    _empID = 3;
    LoginName = loginName;
    Password = password;
    Department = department;
    Name = name;
    return EmployeeID;
}
```

并非所有方法都向客户端返回值。在这种情况下，该方法用 `void` 关键字声明，以指示没有返回值。下面的方法更新密码，但不向客户端返回值。

```cs
public void UpdatePassword(string password)
{
    //Data normally saved to database.
    Password = password;
}
```

## 活动 6-1. 创建雇员类

在本活动中，您将熟悉以下内容:

*   如何使用 Visual Studio 创建 C# 类定义文件

*   如何从客户端代码创建和使用类的实例

![image](img/sq.jpg) **注意** 如果您还没有下载启动文件，请下载。有关说明，请参见附录 C。本实验是一个 Windows 窗体应用，它是可以用 Visual Studio 构建的 Windows 客户端类型应用之一。

**定义员工类别**

要创建 `Employee` 类，请遵循以下步骤:

1.  启动 Visual Studio。选择文件 ![image](img/arrow.jpg) 打开 ![image](img/arrow.jpg) 项目。

# 创建和测试 `Employee` 类

1.  导航到 `Activity6_1Starter` 文件夹，单击 `Activity6_1.sln` 文件，然后单击 Open。当项目打开时，它将包含一个登录表单。稍后您将使用这个表单来测试您创建的 `Employee` 类。

2.  选择 Project ![image](img/arrow.jpg) Add Class。在 Add New Item 对话框中，将类文件重命名为 `Employee.cs`，然后单击 Add。Visual Studio 会将 `Employee.cs` 文件添加到项目中，并向文件添加以下类定义代码（以及命名空间定义和一些 `using` 声明）：
    ```csharp
    class Employee
    {
    }
    ```

3.  在开始和结束的大括号之间输入以下代码，将私有实例变量添加到定义文件中的类主体：
    ```csharp
    private int _empID;
    private string _loginName;
    private string _password;
    private int _securityLevel;
    ```

4.  接下来，添加以下公共属性以访问步骤 4 中定义的私有实例变量：
    ```csharp
    public int EmployeeID
    {
        get { return _empID; }
    }

    public string LoginName
    {
        get { return _loginName; }
        set { _loginName = value; }
    }

    public string Password
    {
        get { return _password; }
        set { _password = value; }
    }

    public int SecurityLevel
    {
        get { return _securityLevel; }
    }
    ```

5.  在属性之后，向类定义添加以下 `Login` 方法：
    ```csharp
    public Boolean Login(string loginName, string password)
    {
        LoginName = loginName;
        Password = password;
        //Data nomally retrieved from database.
        //Hard coded for demo only.
        if (loginName == "Smith" & password == "js")
        {
            _empID = 1;
            _securityLevel = 2;
            return true;
        }
        else if (loginName == "Jones" & password == "mj")
        {
            _empID = 2;
            _securityLevel = 4;
            return true;
        }
        else
        {
            return false;
        }
    }
    ```

6.  选择 Build ![image](img/arrow.jpg) Build Solution。确保“Error List”窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 测试 `Employee` 类

要测试 `Employee` 类，请遵循以下步骤：

1.  在代码编辑器中打开 `frmLogin`，并找到 `btnLogin` 单击事件代码。
    ![image](img/sq.jpg) **提示** 双击表单设计器中的登录按钮也会在代码编辑器中调出事件代码。

2.  在 `btnLogin` 单击事件的主体中，声明并实例化一个名为 `oEmployee` 的 `Employee` 类型变量：
    ```csharp
    Employee oEmployee = new Employee();
    ```

3.  接下来，调用 `oEmployee` 对象的 `Login` 方法，传入表单上文本框中的登录名和密码的值。将返回值捕获到名为 `bResult` 的 Boolean 变量中：
    ```csharp
    Boolean bResult = oEmployee.Login(txtName.Text, txtPassword.Text);
    ```

4.  调用 `Login` 方法后，如果结果为 true，则显示一个消息框，说明用户的安全级别（通过读取 `oEmployee` 对象的 `SecurityLevel` 属性获取）。如果结果为 false，则显示登录失败的消息。
    ```csharp
    if (bResult == true)
    {
        MessageBox.Show("Your security level is " + oEmployee.SecurityLevel);
    }
    else
    {
        MessageBox.Show("Login Failed");
    }
    ```

5.  选择 Build ![image](img/arrow.jpg) Build Solution。确保“Error List”窗口中没有生成错误。如果有，修复它们，然后重新构建。

6.  选择 Debug ![image](img/arrow.jpg) Start Debugging 运行项目。通过输入登录名 Smith 和密码 js 来测试登录表单。您应该会收到一条消息，指示安全级别为 2。尝试输入您的姓名和密码 pass。您应该会收到一条消息，表明登录失败。

7.  测试登录过程后，关闭表单；这将停止调试器。

![image](img/sq.jpg) **注意** 本章代码对无效登录使用异常。这只是为了演示的目的。抛出错误是一个开销很大的过程，不应该用于业务处理逻辑。有关正确使用抛出错误的更多信息，请参见附录 b。

## 使用构造函数

在 OOP 中，当类的对象实例被实例化时，使用构造函数来执行任何需要发生的处理。例如，您可以初始化对象实例的属性或建立数据库连接。类构造器方法的命名与类相同。当类的对象实例被客户端代码实例化时，将执行构造函数方法。下面的构造函数在 `Employee` 类中用来初始化 `Employee` 类的对象实例的属性。将雇员 ID 传递给构造函数，以便从数据存储中检索值，如下所示：

```cs
public Employee(int empID)
{
    //Retrieval of data hardcoded for demo
    if (empID == 1)
    {
        _empID = 1;
        LoginName = "Smith";
        Password = "js";
        Department = "IT";
        Name = "Jerry Smith";

    }
    else if (empID == 2)
    {
        _empID = 2;
        LoginName = "Jones";
        Password = "mj";
        Department = "HR";
        Name = "Mary Jones";
    }
    else
    {
        throw new Exception("Invalid EmployeeID");
    }
}
```

## 重载方法

重载方法的能力是 OOP 语言的一个有用的特性。通过定义多个同名但包含不同签名的方法，可以重载一个类中的方法。方法签名是方法名及其参数类型列表的组合。如果更改参数类型列表，则创建不同的方法签名。例如，参数类型列表可以包含不同数量的参数或不同的参数类型。编译器将通过检查客户端传入的参数类型列表来确定执行哪个方法。

![image](img/sq.jpg) **注意**改变参数的传递方式(换句话说，从`byVal`到`byRef`)不会改变方法签名。改变方法的返回类型也不会创建唯一的方法签名。有关方法签名和传递参数的更详细讨论，请参考附录 a。

假设您想提供`Employee`类的两个方法，这两个方法将允许您向数据库中添加雇员。第一种方法是在添加员工时为员工分配用户名和密码。第二种方法添加雇员信息，但是将用户名和密码的分配推迟到以后。您可以通过重载`Employee`类的`AddEmployee`方法来轻松实现这一点，如以下代码所示:

```cs
public int AddEmployee(string loginName, string password,
           string department, string name)
{
    //Data normally saved to database.
    _empID = 3;
    LoginName = loginName;
    Password = password;
    Department = department;
    Name = name;
    return EmployeeID;
}

public int AddEmployee(string department, string name)
{
    //Data normally saved to database.
    _empID = 3;
    Department = department;
    Name = name;
    return EmployeeID;
}
```

因为第一个方法(string，string，string，string)的参数类型列表与第二个方法(string，string)的参数类型列表不同，所以编译器可以确定调用哪个方法。OOP 中一个常见的技术是重载类的构造函数。例如，当创建一个`Employee`类的实例时，一个构造函数可以用于新雇员，另一个可以用于当前雇员，方法是在客户机实例化类实例时传入雇员 ID。下面的代码显示了类构造函数的重载:

```cs
public Employee()
{
    _empID = -1;
}

public Employee(int empID)
{
    //Retrieval of data hard coded for demo
    if (empID == 1)
    {
        _empID = 1;
        LoginName = "Smith";
        Password = "js";
        Department = "IT";
        Name = "Jerry Smith";

    }
    else if (empID == 2)
    {
        _empID = 2;
        LoginName = "Jones";
        Password = "mj";
        Department = "HR";
        Name = "Mary Jones";
    }
    else
    {
        throw new Exception("Invalid EmployeeID");
    }
}
```

### 活动 6-2：创建构造函数和重载方法

在本活动中，您将熟悉以下内容:

*   如何创建和重载类构造函数方法

*   如何从客户端代码中使用类的重载构造函数

*   如何控制一个类的方法

*   如何从客户端代码中使用类的重载方法

#### 创建和重载类构造函数

要创建和重载类构造函数，请遵循以下步骤:

1.  启动 Visual Studio。选择文件![image](img/arrow.jpg)打开![image](img/arrow.jpg)项目。

2.  导航到 `Activity6_2Starter` 文件夹，单击 `Activity6_2.sln` 文件，然后单击“打开”。当项目打开时，它将包含一个 `frmEmployeeInfo` 表单，您将使用它来测试`Employee`类。该项目还包括`Employee.cs`文件，其中包含了`Employee`类定义代码。

3.  在代码编辑器中打开 `Employee.cs` 并检查代码。该类包含几个需要维护的与雇员相关的属性。

4.  在属性声明代码之后，向类添加以下私有方法。此方法模拟生成新的员工 ID。

    ```cs
    private int GetNextID()
    {
        //simulates the retrieval of next
        //available id from database
        return 100;
    }
    ```

5.  创建一个默认类构造函数，并添加代码调用 `GetNextID` 方法并将返回值赋给私有实例变量 `_empID`:

    ```cs
    public Employee()
    {
        _empID = GetNextID();
    }
    ```

6.  通过添加第二个接受整数参数 `empID` 的构造函数方法来重载默认构造函数方法，如下所示:

    ```cs
    public Employee(int empID)
    {
        //Constructor for existing employee
    }
    ```

7.  将以下代码添加到重载的构造函数中，该代码模拟从数据库中提取员工数据并将数据赋给类的实例属性:

    ```cs
    //Simulates retrieval from database
    if (empID == 1)
    {
        _empID = empID;
        LoginName = "smith";
        PassWord = "js";
        SSN = 123456789;
        Department = "IS";
    }
    else if (empID == 2)
    {
        _empID = empID;
        LoginName = "jones";
        PassWord = "mj";
        SSN = 987654321;
        Department = "HR";
    }
    else
    {
        throw new Exception("Invalid Employee ID");
    }
    ```

8. 选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 测试雇员类构造函数

要测试`Employee`类构造函数，请遵循以下步骤：

1. 在窗体编辑器中打开`EmployeeInfoForm`，双击“新雇员”按钮，在代码编辑器中调出 click 事件代码。

2. In the click event method body, declare and instantiate a variable of type `Employee` called `oEmployee`:

   `Employee oEmployee = new Employee();`

3. Next, update the employeeID text box with the employee ID, disable the employee ID text box, and clear the remaining textboxes:

   `txtEmpID.Text = oEmployee.EmpID.ToString();`
   `txtEmpID.Enabled = false;`
   `txtLoginName.Text = "";`
   `txtPassword.Text = "";`
   `txtSSN.Text = "";`
   `txtDepartment.Text = "";`

4. 选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

5. 在窗体编辑器中打开`EmployeeInfoForm`，双击现有雇员按钮，在代码编辑器中调出 click 事件代码。

6. In the click event method body, declare and instantiate a variable of type `Employee` called `oEmployee`. Retrieve the employee ID from the `txtEmpID` text box and pass it as an argument in the constructor. The `int.Parse` method converts the text to an integer data type:

   `Employee oEmployee = new Employee(int.Parse(txtEmpID.Text));`

7. Next, disable the employee ID textbox and fill in the remaining text boxes with the values of the `Employee` object’s properties:

   `txtEmpID.Enabled = false;`
   `txtLoginName.Text = oEmployee.LoginName;`
   `txtPassword.Text = oEmployee.PassWord;`
   `txtSSN.Text = oEmployee.SSN.ToString();`
   `txtDepartment.Text = oEmployee.Department;`

8. 选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

9. 选择`Debug` ![image](img/arrow.jpg) `Start`运行项目并测试代码。

10. 当显示`EmployeeInfo`窗体时，单击“新建雇员”按钮。您应该看到在雇员 ID 文本框中已经生成了一个新的雇员 ID。

11. 单击重置按钮清除并启用员工 ID 文本框。

12. 为员工 ID 输入值 1，然后单击现有员工按钮。该员工的信息显示在表单上。

13. 测试完构造函数后，关闭窗体，这将停止调试器。

## 重载一个类方法

要重载一个类方法，请遵循以下步骤：

1. 在代码编辑器中打开`Employee.cs`代码。

2. Add the following `Update` method to the `Employee` class. This method simulates the updating of the employee security information to a database:

   ```csharp
   public string Update(string loginName, string password)
   {
       LoginName = loginName;
       PassWord = password;
       return "Security info updated.";
   }
   ```

3. Add a second `Update` method to simulate the updating of the employee human resources data to a database:

   ```csharp
   public string Update(int ssNumber, string department)
   {
       SSN = ssNumber;
       Department = department;
       return "HR info updated.";
   }
   ```

4. 选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

## 测试重载更新方法

要测试重载的`Update`方法，请遵循以下步骤：

1. 在窗体编辑器中打开`EmployeeInfo`窗体，双击“更新 SI”按钮。在代码编辑器窗口中，您将看到 click 事件代码。

2. In the click event method, declare and instantiate a variable of type `Employee` called `oEmployee`. Retrieve the employee ID from the `txtEmpID` text box and pass it as an argument in the constructor:

   `Employee oEmployee = new Employee(int.Parse(txtEmpID.Text));`

3. Next, call the `Update` method, passing the values of the login name and password from the text boxes. Show the method return message to the user in a message box:

   `MessageBox.Show(oEmployee.Update(txtLoginName.Text, txtPassword.Text));`

4. Update the login name and password text boxes with the property values of the `Employee` object:

   `txtLoginName.Text = oEmployee.LoginName;`
   `txtPassword.Text = oEmployee.PassWord;`

5. Repeat this process to add similar code to the Update HR button click event method to simulate updating the human resources information. Add the following code to the click event method:

   `Employee oEmployee = new Employee(int.Parse(txtEmpID.Text));`
   `MessageBox.Show(oEmployee.Update(int.Parse(txtSSN.Text), txtDepartment.Text));`
   `txtSSN.Text = oEmployee.SSN.ToString();`
   `txtDepartment.Text = oEmployee.Department;`

6. 选择构建![image](img/arrow.jpg)构建解决方案。确保"错误列表"窗口中没有生成错误。如果有，修复它们，然后重新构建。

7. 选择`Debug` ![image](img/arrow.jpg) `Start`运行项目并测试代码。

8. 为员工 ID 输入值 1，然后单击现有员工按钮。

9. 更改安全信息的值，然后单击“更新”按钮。
10. 更改人力资源信息的值，然后单击“更新”按钮。
11. 您应该看到正确的`Update`方法是根据传递给它的参数调用的。测试完`Update`方法后，关闭表单。

## 摘要

本章为你在 C# 代码中创建和使用类打下了坚实的基础。既然您已经熟悉了构造和使用类，那么您就可以开始研究实现 OOP 的一些更高级的特性了。在第七章中，你将专注于继承和多态是如何在 C# 代码中实现的。作为一名面向对象的程序员，熟悉这些概念并学习如何在程序中实现它们是很重要的。