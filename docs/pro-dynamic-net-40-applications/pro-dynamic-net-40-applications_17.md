# 第 1 章 ■ 数据驱动编程简介

这段代码将生成清单 1-20 所示的输出。

**清单 1-20.** 生成的属性

```csharp
// 注释写在这里
public string CustomerName
{
    get
    {
        return this._szCustomerName;
    }
    set
    {
        this._szCustomerName = value;
    }
}
```

设置属性、属性名称、数据类型和注释的方式与创建字段相同。

请注意，`CodeMemberProperty` 有两个名为 `HasGet` 和 `HasSet` 的布尔属性。它们通过生成相应的访问器来决定该属性是只读、只写还是可读可写。

最困难的部分是确定每个访问器内部要执行的操作。访问器代码由 `GetStatements` 和 `SetStatements` 集合管理。在本例中，你希望实现属性中最基本的功能。get 访问器应返回内部类字段的值，而 set 访问器则将内部类字段变量赋值为传入的值。

要设置 get 访问器，你需要创建一个 `CodeMethodReturnStatement` 对象，该对象需要一个 `CodeFieldReferenceExpression` 对象作为参数。这将生成一个带有返回值的 `return` 语句。而 `CodeFieldReferenceExpression` 对象又需要一个 `CodeThisReferenceExpression` 对象实例以及内部字段的名称。它将内部类的名称赋值为值变量。完成所有这些设置后，你将输出以下代码行：

```csharp
return this._szCustomerName;
```

set 访问器与之类似。你需要实例化一个 `CodeAssignStatement` 对象，因为你正在将一个值赋给另一个值。然后，创建一个 `CodeFieldReferenceExpression` 对象，该对象接受一个 `CodeThisReferenceExpression` 对象实例和字段名称作为参数。`CodeFieldReferenceExpression` 的第二个参数是 `CodePropertySetValueReferenceExpression` 的一个实例，它告诉 CodeDOM 在字段名称前加上 `this`。这些语句的输出是：

```csharp
this._szCustomerName = value;
```

#### 方法

创建方法在结构上与创建属性类似。当然，方法通常比属性更复杂，这种复杂性也体现在 CodeDOM 中。假设你想创建一个名为 `DeleteCustomer()` 的方法，该方法接受一个名为 `iCustomerID` 的参数，然后将该参数传递给一条 SQL 语句，用于从数据库中删除该客户的记录。目标是生成清单 1-21 所示的代码。

[www.it-ebooks.info](http://www.it-ebooks.info)

**清单 1-21.** 生成的 `DeleteCustomer` 代码

```csharp
// 执行删除客户的 SQL 语句
public virtual void DeleteCustomer(int iCustomerID)
{
    string szSQL = "DELETE FROM";
    oDatabase.Parameters.Add(iCustomerID, "12345");
}
```

显然，这个例子是不完整的；为了保持简单以展示 CodeDOM 的特性，同时避免代码量呈指数级增长，这样做是必要的。清单 1-22 所示的 `AddMethod()` 方法展示了如何输出这段代码。

**清单 1-22.** `AddMethod` 方法

```csharp
public void AddMethod(MemberAttributes sMemberAttributes,
    string szName,
    string szComments,
    string szType)
{
    //建立方法的结构
    CodeMemberMethod oCodeMemberMethod = new CodeMemberMethod();
    oCodeMemberMethod.Attributes = sMemberAttributes;
    oCodeMemberMethod.Name = szName;
    oCodeMemberMethod.Comments.Add(new CodeCommentStatement(szComments));
    oCodeMemberMethod.ReturnType = new CodeTypeReference(szType);

    //指明参数的数据类型和名称
    oCodeMemberMethod.Parameters.Add(new
        CodeParameterDeclarationExpression("System.Int32", "iCustomerID"));

    //在方法体内声明一个变量，生成如下代码行：
    //string szSQL = "DELETE FROM";
    CodeVariableDeclarationStatement oCodeVariableDeclarationStatement =
        new CodeVariableDeclarationStatement("System.String", "szSQL");
    CodeArgumentReferenceExpression oCodeArgumentReferenceExpression =
        new CodeArgumentReferenceExpression("\"DELETE FROM\"");
    oCodeVariableDeclarationStatement.InitExpression =
        oCodeArgumentReferenceExpression;
    oCodeMemberMethod.Statements.Add(oCodeVariableDeclarationStatement);

    //生成向集合添加值的代码。结果如下：
    //oDatabase.Parameters.Add(iCustomerID, "12345");
    CodeVariableReferenceExpression oCodeVariableReferenceExpression =
        new CodeVariableReferenceExpression("oDatabase.Parameters");
    CodeMethodInvokeExpression oCodeMethodInvokeExpression =
        new CodeMethodInvokeExpression(oCodeVariableReferenceExpression, "Add");
    oCodeMethodInvokeExpression.Parameters.Add(
        new CodeVariableReferenceExpression("iCustomerID"));
    oCodeMethodInvokeExpression.Parameters.Add(
        new CodePrimitiveExpression("12345"));
    oCodeMemberMethod.Statements.Add(oCodeMethodInvokeExpression);

    oCodeTypeDeclaration.Members.Add(oCodeMemberMethod);
}
```

`CodeMemberMethod` 对象封装了一个方法。通过其属性，你可以设置方法的名称、返回数据类型和属性，并编写简短的源代码注释。由于该方法需要一个参数，你可以通过向其 `Parameters` 集合添加一个 `CodeParameterDeclarationExpression` 对象来声明该参数。只需设置参数的数据类型和名称即可。

要编写方法内部的代码，你需要声明一个名为 `szSQL` 的字符串变量，并将其初始化为 `"DELETE FROM"`。为此，声明一个 `CodeVariableDeclarationStatement` 对象，该对象将数据类型和变量名称作为构造函数参数。然后，使用 `CodeArgumentReferenceExpression` 对象包装默认值 `"DELETE FROM"`。接着，将其设置为 `CodeVariableDeclarationStatement` 的 `InitExpression`。通过将其添加到 `CodeMemberMethod` 的 `Statements` 集合中，变量声明及其默认值就被创建出来了。

代码的最后一部分将值传递给一个 `Database` 对象。在这里，你还需要一个 `CodeVariableReferenceExpression` 对象来封装主对象调用 `"oDatabase.Parameters"`。因为你需要调用 `oDatabase.Parameters` 的 `Add()` 方法，你可以通过一个 `CodeMethodInvokeExpression` 对象来实现，并传递文本 `"Add"`。由于 `CodeMethodInvokeExpression` 旨在包装方法调用，它有一个 `Parameters` 集合来接收传递给该方法的参数。在本例中，你想传递传入 `DeleteCustomer()` 方法的 `iCustomerID` 值以及一个硬编码的字符串 `"12345"`。

> **注意** 你可能会想，为什么像 `oDatabase.Parameters.Add(iCustomerID, "12345");` 这样简单的代码需要被包装在一系列嵌套对象中，从而增加了输出行的复杂性。对于这条语句，生成的代码与大多数其他支持的语言之间唯一的区别是，在 C# 和 C++ 支持中，末尾会多一个分号。难道你不能使用 `CodeSnippetExpression` 对象来输出整行代码，然后在末尾添加一个分号（如果是 C# 的话）吗？简单的答案是，是的，在这种特定情况下，你当然可以这样做。因为你可能无论如何都会使用 CodeDOM 在 VB 和 C# 之间切换，所以这是一个可行的选择。不过请记住，某些代码会根据输出语言在内部发生变化。例如，VB 中的 `oDT.Rows(0).Fields("LName").ToString()` 在 C# 中变成了 `oDT.Rows[0].Fields["LName"].ToString()`。如果你使用 `CodeSnippetExpression` 来输出这样的语句，你必须有一个经过充分测试的方法来处理相应的字符串替换逻辑。这当然是可能的，但需要非常小心。

[www.it-ebooks.info](http://www.it-ebooks.info)

#### 构造函数
```


要添加自定义构造函数，请使用`CodeConstructor`类。由于构造函数在结构上与方法非常相似，生成它们的代码也类似。清单 1-23 中的代码展示了如何创建一个构造函数，并传递一个初始化参数，该参数被设置为类的字段值。

**清单 1-23. `AddConstructor`方法**

```
public void AddConstructor()
{
    //实例化一个 CodeConstructor 对象
    CodeConstructor oCodeConstructor = new CodeConstructor();
    oCodeConstructor.Attributes =
        MemberAttributes.Public | MemberAttributes.Final;

    //声明构造函数的参数数据类型和名称
    oCodeConstructor.Parameters.Add(new CodeParameterDeclarationExpression(
        typeof(System.Int32), "iInvoiceID"));

    //设置字段名称
    CodeFieldReferenceExpression oCodeFieldReferenceExpression =
        new CodeFieldReferenceExpression(
            new CodeThisReferenceExpression(), "InvoiceID");

    //设置要分配给字段的参数变量
    oCodeConstructor.Statements.Add(new
        CodeAssignStatement(oCodeFieldReferenceExpression,
            new CodeArgumentReferenceExpression("iInvoiceID")));

    oCodeTypeDeclaration.Members.Add(oCodeConstructor);
}
```

此方法生成如清单 1-24 所示的代码。

**清单 1-24. `AddConstructor`方法输出**

```
public MyClass(int iInvoiceID)
{
    this.InvoiceID = iInvoiceID;
}
```

**源代码**

创建类、字段、属性、方法和构造函数的结构是直接的。代码变化不大，并且很好地适应结构化模式，因此可以像前面所示的那样封装在参数化方法中。当需要输出构成方法体的源代码结构时，事情就变得复杂了。由于有如此多的选项，`CodeDOM`结构会变得笨重。例如，假设您想创建一个简单的`for`循环，目标是输出以下代码：

```
for (i = 1; (i < 5); i = (i + 1))
{
    MessageBox.Show(i.ToString());
}
```

这是它在 C#中的样子。如果您选择 VB 作为语言，您将得到一个`Do While`循环。要实现这一点，您必须使用清单 1-25 中的代码。

**清单 1-25. 生成一个简单的`for`循环**

```
CodeIterationStatement oCodeIterationStatement = new CodeIterationStatement(
    new CodeAssignStatement(new CodeVariableReferenceExpression("i"), new CodePrimitiveExpression(1)),
    new CodeBinaryOperatorExpression(new CodeVariableReferenceExpression("i"), CodeBinaryOperatorType.LessThan,
        new CodePrimitiveExpression(5)),
    new CodeAssignStatement(new CodeVariableReferenceExpression("i"), new CodeBinaryOperatorExpression(
        new CodeVariableReferenceExpression("i"),
        CodeBinaryOperatorType.Add,
        new CodePrimitiveExpression(1))),
    new CodeStatement[] { new CodeExpressionStatement(
        new CodeMethodInvokeExpression( new CodeMethodReferenceExpression(
            new CodeTypeReferenceExpression("MessageBox"), "Show" ), new CodeMethodInvokeExpression(
            new CodeVariableReferenceExpression("i"), "ToString" ) ) ) });
```

一目了然，对吧？虽然您可以通过在单独的行上声明一些对象来稍微简化这段代码，但不幸的是，没有简单的方法使其真正简单。请记住，您正在创建一个代码图，`CodeDomProvider`可以将其输出为您选择的语法。因为您没有将模板代码绑定到特定语法，所以您只能使用代码结构。每个可能的代码构造都有一个包装它的方法。由于一个代码构造通常由其他代码构造组成，而每个代码构造又可能由更多的代码构造形成，因此对象引用可能被深度嵌套。想象一下，如果这是一个嵌套循环，代码会是什么样子。创建即使是中等复杂度的代码模板也是一项艰巨的任务。您需要权衡拥有代码独立性与从代码生成器输出特定语言代码的利弊。

**总结**



# 第 2 章：反射

本章讨论了什么是数据驱动编程以及为何要使用它。你了解了代码生成器的工作原理，以及如何利用 SQL Server 和 Oracle 的元数据来构建自己的代码生成器。你还学习了如何使用`CodeDOM`创建模板来输出源代码。下一章将介绍反射类。

## 反射

.NET 反射类使你能够访问程序集中的各种类型——类、方法、属性、字段、特性、事件和构造函数。由于动态编程通常需要访问编译时应用程序未知的代码，因此掌握反射知识对于创建数据驱动应用程序至关重要。本章将解释反射的工作原理，以及如何在数据驱动项目中使用它。你将学习如何在运行时访问应用程序的类结构、实例化类和窗体、设置属性以及调用方法。

### 实例化类

.NET 应用程序中的所有托管代码都被编译成程序集，无论是 EXE 还是 DLL。关键区别在于 EXE 具有操作系统入口点，而 DLL 没有。在其他所有方面，它们都是相同的。你可能需要在运行时访问程序集的内部结构，而在编译时对这些类、属性或方法的名称一无所知。

请查看清单 2-1 中所示的`Invoice`类。这个类显然没有实际业务价值，仅用于说明反射的各个部分。

**清单 2-1. Invoice 类**

```csharp
public interface IInvoice
{
    DateTime SaleDate {get; set;}
    double GetTotal();
}

public interface IMoreInvoice
{
    int SalesRepID { get; set;}
}

public delegate void UpdateEventHandler(object sender, EventArgs e);

public class Invoice : IInvoice, IMoreInvoice
{
    public int iInvoiceNumber;
    public string szCustomerCode;
    private DateTime _dSaleDate;
    private int _iSalesRepID;

    public DateTime SaleDate
    {
        get { return _dSaleDate; }
        set { _dSaleDate = value; }
    }

    public int SalesRepID
    {
        get { return _iSalesRepID; }
        set { _iSalesRepID = value; }
    }

    public Invoice()
    {
    }

    public Invoice(DateTime dSaleDate, int iSalesRepID)
    {
        dSaleDate = _dSaleDate;
        iSalesRepID = _iSalesRepID;
    }

    public event UpdateEventHandler Updated;

    protected virtual void OnUpdated(EventArgs e)
    {
        if (Updated != null)
            Updated(this, e);
    }

    public double GetTotal()
    {
        return 150;
    }

    public double GetSalesTax()
    {
        return 150 * .07;
    }

    public double ApplyDiscount(double dblDiscount)
    {
        return 150 * dblDiscount;
    }
}
```

如果你将这个类编译到.NET 程序集中，并希望在运行时实例化它，可以通过加载程序集并实例化类的字符串名称来实现，如清单 2-2 所示。

请注意，你不能将类强类型化为`Invoice`，因为在编写代码时无法访问此类型定义。这里的假设是这段代码将在运行时编译。

**清单 2-2. 在运行时实例化 Invoice 类**

```csharp
Assembly oAssembly;
Type oType;
object oInvoice;

oAssembly = Assembly.LoadFrom(@"C:\temp\Reflection.exe");
oInvoice = oAssembly.CreateInstance("ReflectionDemo.Invoice");
oType = oObject.GetType();
```

这里，你可以使用`Assembly`类的`LoadFrom()`方法来加载程序集。`Assembly`类，顾名思义，代表一个.NET 程序集。`CreateInstance()`方法创建类的实例，并将其作为`object`类型返回。此时，你可以从此对象实例中检索`Type`对象；通过这个`Type`对象，你可以深入探索该类，本章后续部分将对此进行说明。

如果程序集已加载到项目中，你可以按如下方式实例化`Invoice`对象：

```csharp
Type oType;
object oInvoice;

oType = Type.GetType("ReflectionDemo.Invoice");
oInvoice = Activator.CreateInstance(oType);
```

`Activator`类允许你通过其`CreateInstance()`方法在运行时实例化对象。在正常情况下，你会像这样将对象引用强类型化为`Invoice`：`Invoice oInvoice = new Invoice();`

但由于你正在构建数据驱动应用程序，因此在编译时并不知道此对象的名称。

### 加载共享程序集

共享程序集是驻留在全局程序集缓存（GAC）中的程序集。你可以通过浏览到`c:\windows\assembly`来定位这些程序集。在那里，你可以看到加载任何所需程序集所需的所有信息。图 2-1 显示了一些已注册的程序集。

![图 11](img/index-46_1.png)

**图 2-1.** 全局程序集缓存中的共享程序集

你可以使用`Assembly`对象的`Load()`方法实例化这些程序集中的任何一个。在清单 2-3 中，你获取了对 Infragistics `UltraListBar`控件的`Type`引用。

**清单 2-3. 引用 GAC 中的程序集**

```csharp
Assembly oAssembly =
    Assembly.Load(@"Infragistics2.Win.UltraWinListBar.v9.1,
                    Version=9.1.20091.1000,
                    PublicKeyToken=7dd5c3163f2cd0cb,
                    Culture = """);
Type oType = oAssembly.GetType("Infragistics.Win.UltraWinListBar.UltraListBar");
```

### 检查类

当你拥有类的`Type`对象引用时，可以通过`GetMethods()`、`GetFields()`、`GetProperties()`、`GetInterfaces()`、`GetConstructors()`和`GetEvents()`方法访问其各种组件。以下各节将分别介绍这些方法。

由于反射类提供了相当复杂的程序集布局，本章将重点介绍动态编程中最常用的属性和方法。

#### 方法

`GetMethods()`方法返回一个`MethodInfo`对象数组，每个对象封装了类的一个方法。清单 2-4 中的代码用类方法的信息填充了图 2-2 中所示的树视图。

**清单 2-4. 检索类方法**

```csharp
MethodInfo[] aMethodInfo = oType.GetMethods();

private void LoadMethods(MethodInfo[] aMethodInfo)
{
    TreeNode oTN;
    trvMethod.Nodes.Clear();

    foreach (MethodInfo oMI in aMethodInfo)
    {
        oTN = trvMethod.Nodes.Add(oMI.Name);
        oTN.Nodes.Add("IsAbstract: " + oMI.IsAbstract);
        oTN.Nodes.Add("IsGenericMethod: " + oMI.IsGenericMethod);
        oTN.Nodes.Add("IsPrivate: " + oMI.IsPrivate);
        oTN.Nodes.Add("IsPublic: " + oMI.IsPublic);
        oTN.Nodes.Add("IsStatic: " + oMI.IsStatic);
        oTN.Nodes.Add("IsVirtual: " + oMI.IsVirtual);
        oTN.Nodes.Add("ReturnType: " + oMI.ReturnType);

        if (oMI.GetParameters().Length > 0)
        {
            oTN = oTN.Nodes.Add("Parameters:");
        }

        foreach (ParameterInfo oPI in oMI.GetParameters())
        {
            oTN = oTN.Nodes.Add(oPI.Name);
            oTN.Nodes.Add("DefaultValue: " + oPI.DefaultValue);
            oTN.Nodes.Add("IsIn: " + oPI.IsIn);
            oTN.Nodes.Add("IsOut: " + oPI.IsOut);
            oTN.Nodes.Add("IsOptional: " + oPI.IsOptional);
            oTN.Nodes.Add("Position: " + oPI.Position.ToString());
        }
    }

    trvMethod.ExpandAll();
}
```

![图 12](img/index-48_1.png)

**图 2-2.** 方法信息

请注意，树视图中的几个方法并非在`Invoice`类中定义的。这些方法——`GetType()`、`ToString()`、`Equals()`和`GetHashCode()`——派生自`System.Object`，这是所有类（包括`Invoice`）默认继承的基类。要将方法列表限制为仅属于`Invoice`类的方法，请按如下方式传递`BindingFlags`枚举器：

```csharp
MethodInfo[] aMethodInfo = oType.GetMethods(BindingFlags.Instance |
                                            BindingFlags.DeclaredOnly |
                                            BindingFlags.Public);
```



这些枚举值指示仅应考虑在所提供的类型层次结构级别声明的公共实例成员。继承的成员不包括在内。另请注意，每个属性都有对应的 `get_` 和 `set_` 方法。当你定义一个属性时，它在幕后会被当作一个方法处理，编译器会自动创建 `get_` 和 `set_` 方法来封装相关字段变量的读写操作。你可以通过 `Invoke()` 方法执行通过反射访问的类方法。假设你想执行这个简单的无参数方法：

```csharp
public double GetTotal()
{
    return 150;
}
```

清单 2-5 中的代码展示了如何实现这一点。

**清单 2-5.** 执行类方法

```csharp
Type oType;
MethodInfo oMI;
object oInvoice;
object oResult;

oType = Type.GetType("ReflectionDemo.Invoice");
oInvoice = Activator.CreateInstance(oType);
oMI = oInvoice.GetType().GetMethod("GetTotal");
oResult = oMI.Invoke(oInvoice, null);
```

`GetMethod()` 返回一个封装了指定方法的 `MethodInfo` 对象。检查 `oResult` 的内容，你会发现它包含了硬编码的值 150。假设你需要向一个方法传递参数值。你可以通过参数数组来实现，如下所示：

```csharp
object[] aParams = new object[1];
aParams[0] = .05;
oMI = oInvoice.GetType().GetMethod("ApplyDiscount");
oResult = oMI.Invoke(oInvoice, aParams);
```

当你执行这段代码时，`oResult` 包含 7.5。`Invoke()` 方法返回 `object` 类型的值，因为它不知道方法返回的特定于类型的值。

每个方法可能接受多个参数。你可以通过单个方法对象的 `GetProperties()` 方法来访问这些参数。该方法通过枚举每个属性，指示其数据类型、是 `in` 参数还是 `out` 参数、参数是否可选以及其在签名中的序号位置，来返回方法参数签名的结构。

#### 字段

字段是类级别的变量，如果声明为公共的，则可以通过类的实例直接访问。作为一般规则，你应该将此类数据访问封装在属性中。通常，字段被声明为私有的，并作为类内部数据的存储机制。反射通过 `GetFields()` 方法让你能够访问字段。清单 2-6 展示了如何提取它们。

**清单 2-6.** 检索类字段

```csharp
FieldInfo[] aFieldInfo = oType.GetFields();
LoadFields(aFieldInfo);

private void LoadFields(FieldInfo[] aFieldInfo)
{
    TreeNode oTN;
    trvField.Nodes.Clear();
    foreach (FieldInfo oFI in aFieldInfo)
    {
        oTN = trvField.Nodes.Add(oFI.Name);
        oTN.Nodes.Add("IsPrivate: " + oFI.IsPrivate);
        oTN.Nodes.Add("IsPublic: " + oFI.IsPublic);
        oTN.Nodes.Add("IsStatic: " + oFI.IsStatic);
    }
    trvField.ExpandAll();
}
```

此代码的输出如图 2-3 所示。

**图 2-3.** 字段信息

#### 属性

属性实际上是允许访问类内部数据变量的方法。在编译时，.NET 会在属性名称前加上 `get_` 和 `set_`，并为它们创建方法包装器。当你返回程序集中的方法列表时，这些访问器方法就会出现。清单 2-7 展示了如何显示类中的属性。

**清单 2-7.** 检索类属性

```csharp
PropertyInfo[] aPropertyInfo = oType.GetProperties();
LoadProperties(aPropertyInfo);

private void LoadProperties(PropertyInfo[] aPropertyInfo)
{
    TreeNode oTN;
    trvProperty.Nodes.Clear();
    foreach (PropertyInfo oPI in aPropertyInfo)
    {
        oTN = trvProperty.Nodes.Add(oPI.Name);
        oTN.Nodes.Add("CanRead: " + oPI.CanRead);
        oTN.Nodes.Add("CanWrite: " + oPI.CanWrite);
    }
    trvProperty.ExpandAll();
}
```



## 反射

#### 接口

`GetInterfaces()` 方法返回类所使用的接口。清单 2-8 中的代码返回每个关联接口的名称。

**清单 2-8.** 检索类接口

```
Type[] aInterfaces = oType.GetInterfaces();
LoadInterfaces(aInterfaces);

private void LoadInterfaces(Type[] aInterfaces)
{
    TreeNode oTN;
    trvInterfaces.Nodes.Clear();
    foreach (Type oType in aInterfaces)
    {
        oTN = trvInterfaces.Nodes.Add(oType.FullName);
    }
    trvInterfaces.ExpandAll();
}
```

图 2-5 显示了此查询的结果。

**图 2-5.** 接口信息

#### 构造函数

你可以通过 `GetConstructors()` 方法获取类的构造函数列表。无需返回构造函数的名称，因为在 C# 和 VB 中，所有构造函数默认使用其类的名称。它们仅通过签名来区分。即使你没有显式创建类构造函数，编译器也会在编译时为你创建一个默认的无参数构造函数，因此你总会看到至少一个构造函数。清单 2-9 展示了如何显示类中的构造函数及其参数。

**清单 2-9.** 检索类构造函数

```
ConstructorInfo[] aConstructorInfo = oType.GetConstructors();
LoadConstructors(aConstructorInfo);

private void LoadConstructors(ConstructorInfo[] aConstructorInfo)
{
    TreeNode oTN;
    TreeNode oSubTN;
    trvConstructors.Nodes.Clear();
    foreach (ConstructorInfo oCI in aConstructorInfo)
    {
        oTN = trvConstructors.Nodes.Add(oCI.Name);
        foreach (ParameterInfo oPI in oCI.GetParameters())
        {
            oSubTN = oTN.Nodes.Add(oPI.Name);
            oSubTN.Nodes.Add("DefaultValue: " + oPI.DefaultValue);
            oSubTN.Nodes.Add("IsIn: " + oPI.IsIn);
            oSubTN.Nodes.Add("IsOut: " + oPI.IsOut);
            oSubTN.Nodes.Add("IsOptional: " + oPI.IsOptional);
            oSubTN.Nodes.Add("Position: " + oPI.Position);
        }
    }
    trvConstructors.ExpandAll();
}
```

图 2-6 显示了此查询的结果。

**图 2-6.** 构造函数信息

#### 事件

`GetEventInfo()` 返回类公开的事件列表。清单 2-10 中的代码显示每个关联事件的名称。

**清单 2-10.** 检索类事件

```
EventInfo[] aEventInfo = oType.GetEvents();
LoadEvents(aEventInfo);

private void LoadEvents(EventInfo[] aEventInfo)
{
    TreeNode oTN;
    trvEvents.Nodes.Clear();
    foreach (EventInfo oEI in aEventInfo)
    {
        oTN = trvEvents.Nodes.Add(oEI.Name);
        oTN = oTN.Nodes.Add(oEI.EventHandlerType.Name);
    }
    trvEvents.ExpandAll();
}
```

图 2-7 显示了此查询的结果。

**图 2-7.** 事件信息

### 深入探究程序集对象

现在你已经了解了通过反射可获取的数据类型，可以开始理解它的各种用途。你可以使用反射深入探究程序集，并提取整个对象模型。无需打开应用程序的源文件，反射就能向你展示其内部的确切内容。

#### 构建对象层次结构

假设你想显示给定应用程序中的所有窗体和控件。目标是生成一个如图 2-8 所示的树形视图。

**图 2-8.** 程序集内的对象层次结构

通过使用 `Assembly` 对象的 `GetTypes()` 方法，你可以遍历所有对象并提取不同的窗体。然后，你可以实例化这些窗体并遍历它们的 `Controls` 集合。

代码如清单 2-11 所示。

**清单 2-11.** 构建对象层次结构



#### 代码示例

```csharp
private void LoadObjects()
{
    Assembly oAssembly = Assembly.LoadFrom(Application.ExecutablePath);
    Form oForm;
    TreeNode oTreeNode;
    string szName;
    string szBaseType;

    trvObjects.Nodes.Clear();

    try
    {
        foreach (Type oType in oAssembly.GetTypes())
        {
            szName = oType.FullName;

            if (oType.BaseType != null)
            {
                szBaseType = oType.BaseType.Name;

                if (szBaseType == "Form")
                {
                    // 将 CreateInstance 返回的对象强制转换为 Form
                    // 以便访问 Controls 集合
                    oForm = (Form)Activator.CreateInstance(oAssembly.GetType(szName));
                    oTreeNode = trvObjects.Nodes.Add(oForm.Name);
                    DrillControls(oForm.Controls, oTreeNode);
                    oForm.Dispose();
                }
            }
        }
    }
    catch (ReflectionTypeLoadException ex)
    {
        StringBuilder oExceptionSB = new StringBuilder();
        Exception[] aException = ex.LoaderExceptions;

        foreach (Exception oException in aException)
        {
            oExceptionSB.Append(oException.Message);
            oExceptionSB.Append("\n");
        }

        MessageBox.Show(oExceptionSB.ToString());
    }

    trvObjects.ExpandAll();
}
```

`DrillControls`方法（如清单 2-12 所示）递归地遍历`Controls`集合，并将每个`Control`对象的信息添加到树视图中。

**清单 2-12. `DrillControls`方法**

```csharp
private void DrillControls(Control.ControlCollection oControls,
    TreeNode oTreeNode)
{
    TreeNode oSubTreeNode = null;
    string szControlType;

    foreach (Control oControl in oControls)
    {
        szControlType = oControl.GetType().Name;
        oSubTreeNode = oTreeNode.Nodes.Add(oControl.Name);

        if (oControl.HasChildren)
            DrillControls(oControl.Controls, oSubTreeNode);
    }
}
```

`ReflectionTypeLoadException`对象捕获与加载程序集相关的任何错误。假设 EXE 有许多 DLL 依赖项，而这些 DLL 却无处可寻。在这种情况下，会抛出`ReflectionTypeLoadException`错误，并查询错误对象以确定哪些 DLL 缺失。

这段代码是通用的，但未经修改无法适用于许多应用程序，原因有二。首先，`BaseType.Name`属性仅在对象直接继承自`Form`（而非某个基窗体）时返回`Form`。你需要遍历`BaseType`的继承链，以确定是否找到了`Form`对象，因为即使是一个自定义的基窗体，最终也必须继承自`Form`对象。执行此遍历的代码如清单 2-13 所示。

**清单 2-13. 确定对象的最终`BaseType`**

```csharp
private string GetBaseType(Type oType)
{
    Type oTypeInfo = oType.BaseType;
    string szResult = string.Empty;

    while (szResult != "Form" && szResult != "UserControl")
    {
        oTypeInfo = oType.BaseType;
        oType = oTypeInfo;

        if (oTypeInfo == null)
            break;

        if (oType.Name == "Form" || oType.Name == "UserControl")
        {
            szResult = oType.Name;
            break;
        }
    }

    return szResult;
}
```

第二个问题是`Form`本身的实例化。这段代码没有考虑任何构造函数参数。如果这些参数是必需的，那么你需要知道它们是什么并提供它们，否则代码将抛出错误。理想情况下，每个`Form`对象都应有一个无参构造函数，以便反射能够正常工作。实例化`Form`的唯一目的是获取对其`Controls`集合的访问权限。

#### 导入控件定义

你可能有一个希望使其成为数据驱动的现有应用程序。你可以通过两种方式之一来实现这一点。你可以逐个窗体、逐个控件地设置 XML 标签节点（或数据库条目），手动输入它们的属性设置。显然，这是一个繁琐且耗时的过程，在较大的项目中可能会引发精神崩溃。或者，你可以使用反射以编程方式遍历各个窗体及其`Controls`集合，提取所需的属性并将其存储在数据源中。



假设你有一个包含多个窗体的应用程序，并且希望挑选哪些窗体应迁移到数据源。你可以使用反射提取应用程序中的所有`Form`对象，并将它们显示在`CheckedListBox`中，如图 2-9 所示。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 19](img/index-60_1.png)

## 第 2 章 ■ 反射

**图 2-9.** 程序集中的`Form`对象

实现此功能的代码如清单 2-14 所示。

**清单 2-14.** 提取所有`Form`对象

```csharp
private void LoadForms()
{
    Assembly oAssembly = Assembly.LoadFrom(Application.ExecutablePath);
    string szName;
    foreach (Type oType in oAssembly.GetTypes())
    {
        szName = oType.FullName;
        if (oType.BaseType != null)
        {
            if (oType.BaseType.Name == "Form")
                lstForms.Items.Add(szName);
        }
    }
}
```

接下来，你可以选择要迁移的窗体。第 8 章讨论了存储控件定义的各种方式，但这里使用最灵活的方式：XML。由于控件存在于层次结构中，因此必须使用递归方法提取它们的定义。目标是为选定的窗体生成 XML，其中包含窗体的属性以及嵌套在下面的每个控件定义。最终输出如清单 2-15 所示。

**清单 2-15.** XML 窗体对象表示

```xml
<Forms>
  <Form name="Members" text="Member Information" width="387"
        height="420" top="0" left="0">
    <Controls>
      <Control name="chkActive" type="CheckBox" width="56"
               height="17" top="9" left="295" text="Active" />
      <Control name="groupBox1" type="GroupBox" width="274"
               height="94" top="32" left="5" text="Address">
        <Control name="cmbState" type="ComboBox" width="209"
                 height="21" top="70" left="59" dropdownstyle="DropDown" />
        <Control name="label6" type="Label" width="35"
                 height="13" top="73" left="10" text="State:" />
        <Control name="txtCity" type="TextBox" width="209"
                 height="20" top="45" left="59" />
        <Control name="label5" type="Label" width="27"
                 height="13" top="48" left="10" text="City:" />
        <Control name="txtAddress" type="TextBox" width="209"
                 height="20" top="19" left="59" />
        <Control name="label4" type="Label" width="48"
                 height="13" top="22" left="10" text="Address:" />
      </Control>
      <Control name="txtMember" type="TextBox" width="199"
               height="20" top="6" left="80" />
      <Control name="label1" type="Label" width="79"
               height="13" top="9" left="2" text="Member Name:" />
      <Control name="cmdSave" type="Button" width="75"
               height="23" top="41" left="295" text="Save" />
      <Control name="cmdClose" type="Button" width="75"
               height="23" top="70" left="295" text="Close" />
      <Control name="tabControl1" type="TabControl" width="374"
               height="258" top="132" left="5">
        <Control name="tabPage1" type="TabPage" width="366"
                 height="232" top="22" left="4" text="Contracts">
          <Control name="lstOptions" type="CheckedListBox" width="218"
                   height="169" top="58" left="7" />
          <Control name="cmbVendor" type="ComboBox" width="166"
                   height="21" top="16" left="59" dropdownstyle="DropDown" />
          <Control name="label2" type="Label" width="44"
                   height="13" top="17" left="13" text="Vendor:" />
        </Control>
        <Control name="tabPage2" type="TabPage" width="366"
                 height="232" top="22" left="4" text="Orders">
          <Control name="label3" type="Label" width="62"
                   height="13" top="13" left="10" text="Order Date:" />
          <Control name="txtOrderDate" type="DateTimePicker" width="126"
                   height="20" top="9" left="78" />
        </Control>
      </Control>
    </Controls>
  </Form>
</Forms>
```

提取此 XML 的代码如清单 2-16 所示，该代码提取列表框中选择的第一个窗体并将其结构导出为 XML。这里，每个窗体都被实例化以访问其`Controls`集合。在此示例中，我们关注的是保存每个窗体的名称、标题栏文本和尺寸。

**清单 2-16.** 提取窗体属性

```csharp
private void Form2XML()
{
    Assembly oAssembly = Assembly.LoadFrom(Application.ExecutablePath);
    Form oForm;
    XmlDocument oXmlDocument = new XmlDocument();
```



```csharp
XmlNode oXMLFormsNode;
XmlNode oXMLControlsNode;
XmlAttribute oXmlAttribute;
XmlDeclaration oXmlDeclaration;
string szBaseType;

oXmlDeclaration = oXmlDocument.CreateXmlDeclaration("1.0", "UTF-8", null);
oXmlDocument.AppendChild(oXmlDeclaration);

oXMLFormsNode = oXmlDocument.CreateNode(XmlNodeType.Element, "Forms", string.Empty);
oXmlDocument.AppendChild(oXMLFormsNode);

foreach (object oItem in lstForms.CheckedItems)
{
    string szName = oItem.ToString();
    foreach (Type oType in oAssembly.GetTypes())
    {
        if (oType.BaseType != null && oType.FullName == szName)
        {
            szBaseType = oType.BaseType.Name;
            if (szBaseType == "Form")
            {
                XmlNode oXMLFormNode = oXmlDocument.CreateNode(XmlNodeType.Element, "Form", string.Empty);
                oXMLFormsNode.AppendChild(oXMLFormNode);

                oForm = (Form)Activator.CreateInstance(oAssembly.GetType(szName));

                oXmlAttribute = oXmlDocument.CreateAttribute("name");
                oXmlAttribute.Value = oForm.Name;
                oXMLFormNode.Attributes.Append(oXmlAttribute);

                oXmlAttribute = oXmlDocument.CreateAttribute("text");
                oXmlAttribute.Value = oForm.Text;
                oXMLFormNode.Attributes.Append(oXmlAttribute);

                oXmlAttribute = oXmlDocument.CreateAttribute("width");
                oXmlAttribute.Value = oForm.Width.ToString();
                oXMLFormNode.Attributes.Append(oXmlAttribute);

                oXmlAttribute = oXmlDocument.CreateAttribute("height");
                oXmlAttribute.Value = oForm.Height.ToString();
                oXMLFormNode.Attributes.Append(oXmlAttribute);

                oXmlAttribute = oXmlDocument.CreateAttribute("top");
                oXmlAttribute.Value = oForm.Top.ToString();
                oXMLFormNode.Attributes.Append(oXmlAttribute);

                oXmlAttribute = oXmlDocument.CreateAttribute("left");
                oXmlAttribute.Value = oForm.Left.ToString();
                oXMLFormNode.Attributes.Append(oXmlAttribute);

                oXMLControlsNode = oXmlDocument.CreateNode(XmlNodeType.Element, "Controls", string.Empty);
                oXMLFormNode.AppendChild(oXMLControlsNode);

                DrillControls(oForm.Controls, oXmlDocument, oXMLControlsNode);
                oForm.Dispose();
            }
        }
    }
}

oXmlDocument.Save(Application.StartupPath + @"\forms.xml");
```

由于这段代码通过实例化 `Form` 来获取其属性，你可能需要对原始源代码做一些调整。如果 `Form` 的构造函数需要参数，你必须提供这些参数；或者，如果可能的话，你可以修改源应用程序，为每个 `Form` 提供一个无参构造函数。此外，你还需要考虑 `Form` 上是否存在动态实例化的控件。当你实例化一个 `Form` 对象时，会触发其构造函数，但不会触发其 `Load` 事件。无需加载这些窗体。相反，你需要它们的实例来获取信息。理想情况下，窗体上动态实例化的控件应在其构造函数中定义，并与 Visual Studio 在 `InitializeComponent()` 方法中生成的控件一起创建。然而，原始开发者可能是在 `Load` 事件中实例化动态控件。如果是这种情况，那么在创建 `Form` 对象时，这些控件并不存在。

获得 `Form` 对象后，访问其 `Controls` 集合只需引用 `Form.Controls` 属性即可。清单 2-17 展示了如何实现这一点。

**清单 2-17.** 提取控件集合

```csharp
private void DrillControls(Control.ControlCollection oControls,
    XmlDocument oXmlDocument, XmlNode oXMLControlsNode)
{
    XmlAttribute oXmlAttribute;
    XmlNode oXMLControlNode;
    string szControlType;

    foreach (Control oControl in oControls)
    {
        szControlType = oControl.GetType().Name;
        oXMLControlNode = oXmlDocument.CreateNode(XmlNodeType.Element, "Control", string.Empty);
        oXMLControlsNode.AppendChild(oXMLControlNode);

        oXmlAttribute = oXmlDocument.CreateAttribute("name");
        oXmlAttribute.Value = oControl.Name;
        oXMLControlNode.Attributes.Append(oXmlAttribute);

        oXmlAttribute = oXmlDocument.CreateAttribute("type");
        oXmlAttribute.Value = oControl.GetType().Name;
        oXMLControlNode.Attributes.Append(oXmlAttribute);

        oXmlAttribute = oXmlDocument.CreateAttribute("width");
        oXmlAttribute.Value = oControl.Width.ToString();
        oXMLControlNode.Attributes.Append(oXmlAttribute);

        oXmlAttribute = oXmlDocument.CreateAttribute("height");
        oXmlAttribute.Value = oControl.Height.ToString();
        oXMLControlNode.Attributes.Append(oXmlAttribute);

        oXmlAttribute = oXmlDocument.CreateAttribute("top");
        oXmlAttribute.Value = oControl.Top.ToString();
        oXMLControlNode.Attributes.Append(oXmlAttribute);

        oXmlAttribute = oXmlDocument.CreateAttribute("left");
        oXmlAttribute.Value = oControl.Left.ToString();
        oXMLControlNode.Attributes.Append(oXmlAttribute);

        if (szControlType == "CheckBox" ||
            szControlType == "Button" ||
            szControlType == "Label" ||
            szControlType == "GroupBox" ||
            szControlType == "TabPage")
        {
            oXmlAttribute = oXmlDocument.CreateAttribute("text");
            oXmlAttribute.Value = oControl.Text.ToString();
            oXMLControlNode.Attributes.Append(oXmlAttribute);
        }

        if (szControlType == "ComboBox")
        {
            oXmlAttribute = oXmlDocument.CreateAttribute("dropdownstyle");
            oXmlAttribute.Value = ((ComboBox)oControl).DropDownStyle.ToString();
            oXMLControlNode.Attributes.Append(oXmlAttribute);
        }

        if (oControl.HasChildren)
            DrillControls(oControl.Controls, oXmlDocument, oXMLControlNode);
    }
}
```

在这里，你递归地遍历控件。由于每个控件都有名称、类型以及宽度、高度、顶部和左侧尺寸，这些属性可以分配给所有控件。然而，某些属性仅适用于特定控件，你必须单独处理它们。`Text` 属性仅适用于 `CheckBox`、`Button`、`Label`、`GroupBox` 和 `TabPage` 控件，因此只为这些控件提取该属性。`DropDownStyle` 属性是 `ComboBox` 特有的，因此仅从该控件中提取。

> **注意** 由于此处使用反射将窗体和控件定义提取到数据源中，因此在此处介绍此过程。根据你正在构建的界面类型，从这些定义重新创建用户界面的内容将在第 4、5 和 6 章中介绍。

## 反编译源代码

虽然反射允许你深入程序集的结构，但它无法带你深入到源代码级别。当 .NET 程序被编译时，你编写的源代码会被编译成中间语言（IL）代码。应用程序运行时，公共语言运行时（CLR）会执行此 IL。微软直接提供了一种方法，让你可以通过 .NET Framework SDK 附带的中间语言反汇编器（ILDASM）来查看此 IL 代码。你可以在 `\Program Files\Microsoft SDKs\Windows\v7.0A\bin` 找到 `ildasm.exe`。如果你运行此实用程序并打开包含本章源代码的 `reflection.exe` 应用程序，你的屏幕应该看起来像图 2-10。

**图 2-10.** ILDASM.exe

在这里，你可以深入查看类的各个属性和方法。如果你打开 `Invoice` 类，可以双击 `ApplyDiscount()` 方法，查看它包含的 IL 代码。该代码如清单 2-18 所示。

**清单 2-18.** 检索类事件

```cil
.method public hidebysig instance float64
        ApplyDiscount(float64 dblDiscount) cil managed
{
  // Code size       17 (0x11)
  .maxstack  2
  .locals init ([0] float64 CS$1$0000)
  IL_0000:  nop
  IL_0001:  ldc.r8     150.
  IL_000a:  ldarg.1
  IL_000b:  mul
  IL_000c:  stloc.0
  IL_000d:  br.s       IL_000f
  IL_000f:  ldloc.0
  IL_0010:  ret
} // end of method Invoice::ApplyDiscount
```



能看到 IL 代码固然不错；但如果你和大多数开发者（包括我自己）一样，可能很难理解其中的含义。关键在于将其转换回 .NET 源代码。你可以通过掌握 IL 语法并手动执行转换来实现这一点。微软提供了 IL 语法的文档，你也可以编写一个转换工具来完成这项工作。然而，这并非易事，除非你正在开发程序员工具，否则可能不值得花费时间。更好的方法是使用第三方工具，例如 Red Gate Software 的 .NET Reflector。`Reflector` 是一款免费工具，最初由微软的 Lutz Roeder 开发，后由 Red Gate 进行了增强。你可以从 [`www.red-gate.com/products/reflector/`](http://www.red-gate.com/products/reflector) 下载。加载完成后，像使用 `ILDASM` 一样导航到你的程序集，并选择 `ApplyDiscount()` 方法；你将看到其源代码，如图 2-11 所示。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 21](img/index-68_1.png)

## 第 2 章 ■ 反射

**图 2-11.** Red Gate Reflector

此时，你可能会想知道如何保护你的生产代码免受窥探。

不幸的是，对此没有完美的答案。称为混淆器的工具可以使 IL 代码的反编译难度比编译器直接生成的代码高出多个数量级。尽管如此，这些工具并非万无一失。如果黑客足够坚定，你的源代码仍然可能被攻破。

混淆器执行一系列任务，使源代码几乎无法被人理解，但对 .NET 的即时编译器来说却完全可接受。（当然，我见过许多应用程序，其开发者自己编写了难以阅读的代码，但那是另一本书的主题。请访问 [www.thedailywtf.com](http://www.thedailywtf.com) 查看一些有趣的例子。）一种混淆方法是重命名方法和变量。像 `X2Er` 和 `uyer23iutgi` 这样的名称远不如 `ComputeDiscount` 和 `ApplyCommission` 那样有意义。

混淆的最大缺点是它可能破坏依赖反射和远程处理的代码。它也可能使运行时错误更难以调试。更令人困惑的是，多个具有不同参数签名的无关方法可能被赋予相同的名称，以利用方法重载。因此，`ComputeDiscount` 和 `ApplyCommission(int iEmployeeID)` 可能都被重命名为 `gad8f8j`。一些混淆器会修改代码本身。Visual Basic 代码可能会添加 `goto` 语句来代替方法调用，以使代码更混乱。字符串会被加密，因为它们是黑客的简单线索。例如，如果你的代码中嵌入了“Password”字符串，混淆器会将其转换为对人类读者毫无意义的不可读乱码。

市场上有几种混淆器工具，既有商业版也有免费版。我在一些项目上成功使用了 `Eazfuscator.NET`。你可以在此处下载该工具：[`www.foss.kharkov.ua/g1/projects/eazfuscator/dotnet/Default.aspx`](http://www.foss.kharkov.ua/g1/projects/eazfuscator/dotnet/Default.aspx)。.NET 4.0 将附带来自 Preemptive Solutions 的 `Dotfuscator` 软件服务。随附的版本——社区版——执行基本的混淆功能，并非针对专业开发者。你必须注册才能获得增强版，该版本提供商业级的混淆功能。

为了了解混淆器的作用，请检查清单 2-19 中的代码。然后，将其与清单 2-20 中混淆后的版本进行比较。

**清单 2-19.** 混淆前

```
private void cmdGo_Click(object sender, EventArgs e)
{
    int limit = 1000;
    int num = 2;
    int div;
    // 第一个素数是 2（1 不是素数）
    lstPrimes.Items.Add(num.ToString());
    // 只需要检查奇数
    for (num = 3; num <= limit; num += 2)
    {
        // 素数测试循环
        for (div = 3; num % div != 0; div += 2) ;
        {
            if (div == num)
                // 将素数添加到列表框
                lstPrimes.Items.Add(num.ToString());
        }
    }
}
```

**清单 2-20.** 混淆后，展示基本混淆特性

```
private void a(object A_0, EventArgs A_1)
{
    int num = 0x3e8;
    int num2 = 2;
    this.c.Items.Add(num2.ToString());
    for (num2 = 3; num2 <= num; num2 += 2)
    {
        int num3 = 3;
        while ((num2 % num3) != 0)
        {
            num3 += 2;
        }
        if (num3 == num2)
        {
            this.c.Items.Add(num2.ToString());
        }
    }
}
```

其中一个 `for` 循环被改为 `while` 循环，并且变量被重命名。此外，`limit` 变量的值被改为十六进制表示。

清单 2-21 展示了由 `Eazfuscator.NET` 生成的混淆代码示例。这里的代码更加混乱。你可以通过运行 `Eazfuscator.NET Assistant` 并将项目从解决方案资源管理器中拖入来实现这一点。然后，引用 `System.Reflection`，并在 `using` 语句之后添加以下行：

```
[assembly: Obfuscation(Feature =
"encrypt symbol names with password MyPass", Exclude = false)]
```

**清单 2-21.** 由 Eazfuscator.NET 混淆的代码

```
private void #=qLSjLAAKaI8XuRkwa3qkaoA==
(object #=qxmXifN7uOrHluI3KRCXsbQ==,
 EventArgs #=qkvuzTWdDsZgFg8edzs4qoA==)
{
    int num = 0x3e8;
    int num2 = 2;
    this.#=qnaRFEoB6dZK3rOFvQy_ybg==
        .Items.Add(num2.ToString());
    for (num2 = 3; num2 <= num; num2 += 2)
    {
        int num3 = 3;
        while ((num2 % num3) != 0)
        {
            num3 += 2;
        }
        if (num3 == num2)
        {
            this.#=qnaRFEoB6dZK3rOFvQy_ybg==
                .Items.Add(num2.ToString());
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info)

## 总结

本章介绍了反射类以及如何使用它们来确定程序集的组成。你特别研究了如何将窗体的结构提取到 XML 结构中，以便后续重新组装。此外，你还回顾了如何反编译 .NET 源代码，以及有哪些工具可以防止他人对你的代码进行同样的操作。下一章将介绍运行时源代码编译。

[www.it-ebooks.info](http://www.it-ebooks.info)

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 22](img/index-73_1.png)

# 第 3 章 ■ ■ ■

# 运行时代码编译

.NET 提供的最强大工具之一是在运行时编译和执行源代码的能力。.NET Framework 附带了 C# 和 VB.NET 编译器类，这些类公开了 .NET 编译器的功能，允许你从 XML 文件或数据库等来源检索字符串形式的源代码，将其编译成程序集，并在运行时执行。这种能力使你能够通过在运行时对其功能应用更改，使应用程序尽可能灵活。

本章主要关注 `System.CodeDom.Compiler` 命名空间，它封装了 .NET 语言的运行时编译器。你将研究如何引用外部 DLL、识别窗体上的控件以及执行适当的测试。

## System.CodeDom.Compiler 命名空间

`System.CodeDom.Compiler` 命名空间包含动态编译源代码所需的所有功能。你可能希望这样做的原因有很多。在用户可以定义自己的数据输入字段的系统中，你可能还希望让他们定义自己的验证逻辑。你可以通过构建一个基于规则的引擎的用户界面来实现这一点，该引擎检查预定数量的场景。这可以呈现为一个向导，提示用户输入，例如，介于 `x` 和 `y` 之间的值范围，或者大于/小于某个特定值。如果在数据输入期间违反了规则，则会显示一个消息框。图 3-1 显示了这样一个向导。

Download at WoweBook.com

**图 3-1.** 验证规则向导

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 23](img/index-74_1.png)



尽管向导是一个强大的工具，但其固定的界面无法覆盖所有验证可能性。这时，你可以允许用户输入 .NET 源代码来检查已输入的数据。如此一来，你便拥有了源代码的无限能力。你可以调用执行服务器端数据验证的存储过程，或者编写一系列无法通过向导定义的操作步骤。当然，你只应允许经过特殊培训的高级用户享有这一权限。许多聪明的最终用户，虽然不是专业开发人员，但只需极少的培训就能掌握这项技能。鉴于 Basic 语言仍在高中和大学的编程课程中教授，并且许多人学习 VBA 是为了编写 Excel、Word 和 Outlook 宏，你的用户很可能对 VB 语法比对 C# 更熟悉。考虑到这种情况，最好在你的自定义验证界面中支持 VB.NET 语法。即使这些用户没有编程背景，VB.NET 语法也比 C# 更易于理解且对用户更友好。诚然，VB 是一种更冗长的语言，大多数开发者更喜欢 C#，但新手会对 VB 感到更舒适。

幸运的是，微软提供了一种非常简单的 VB 语言版本，名为 Small Basic，专为 .NET 编译器设计。你可以从 MSDN 下载它，网址为 `http://msdn.microsoft.com/en-you/devlabs/cc950524.aspx`。Small Basic 是 Visual Basic 的一个子集，专为业余和初级开发者设计。其简洁的语法非常适合创建数据驱动系统所需的验证逻辑。你仍然可以插入外部程序集，以便用户利用你库中的通用例程。图 3-2 展示了带有一些示例代码的 Small Basic IDE。

*图 3-2. Small Basic IDE*

赋予用户编写源代码的能力，并不意味着他们需要完成与常见编程任务相关的所有工作。你可以通过屏蔽许多底层开发任务（如连接数据库）来简化他们的工作。假设用户需要编写一些复杂的验证代码，将输入的值传递给包含业务规则的存储过程。与其要求用户建立数据库连接并处理 `SqlDataAdapter` 和 `SqlCommand` 对象，不如创建一个类包装器，在后台处理所有这些操作。例如，用户可以这样做：

```
oDT = ExecuteDBProc "spc_sel_IsDataValid", iUserEnteredValue);
```

其中 `ExecuteDBProc()` 是你的包装方法，用于处理存储过程调用背后所有繁琐的代码。它会从 `app.config` 文件中提取连接字符串，并执行所需的对象清理。即使是高级用户，也不应被要求操心这些额外开销。

运行时代码编译的另一个吸引人的特性是，它避免了变更控制中涉及的许多障碍。如果你所有的代码都编译成程序集，你需要通过变更控制流程来部署新版本。此外，这些程序集可能分布在多台机器上，因此频繁部署新版本并非理想之选（尽管 ClickOnce 技术比过去更容易实现这一点）。你可能还身处某个行业（如制药业），其中对编译代码的更改需要重新执行验证流程——这是一项冗长、乏味且昂贵的任务，涉及大量文书工作。使用运行时编译的代码，你可以更新数据库表或 XML 文件中的行，从而避免大部分此类开销。

## 编译代码

在运行时编译 .NET 代码需要多个步骤。掌握这种架构后，你几乎可以编译任何能想到的代码。假设你希望编译清单 3-1 中所示的代码。



# 清单 3-1. 简单代码示例

```csharp
string szCode =
@"using System;
using System.Windows.Forms;
namespace RunTimeCompile
{
    public class MyClass
    {
        public void DisplayMessage()
        {
            MessageBox.Show(""Hello World"");
        }
    }
}";
```

这段代码是一个简单的类，它引用了几个程序集，并声明了一个包含一个方法的类，该方法在被调用时会显示一条消息。要编译这段代码并显示消息，首先需要一个 `CodeDomProvider` 实例，并向其传递你选择的语言：`oCodeDomProvider = CodeDomProvider.CreateProvider("CSharp");`

接下来，需要通过 `CompilerParameters` 对象告诉编译器一些信息。尽管代码通过 `using` 语句引用了 `System` 和 `System.Windows.Forms` 命名空间，你仍然需要通过将这些程序集添加到 `ReferencedAssemblies` 集合中来让编译器识别它们，如清单 3-2 所示。

# 清单 3-2. 引用程序集

```csharp
CompilerParameters oCompilerParameters = new CompilerParameters();
oCompilerParameters.ReferencedAssemblies.Add("system.dll");
oCompilerParameters.ReferencedAssemblies.Add("system.windows.forms.dll");
```

这相当于在解决方案资源管理器中将程序集添加到“引用”节点。如果你无法预知用户需要哪些程序集，可以要求他们输入 `using` 语句，然后解析代码以检索相应的程序集名称。

接下来，编译器需要知道输出的生成方式。你想要一个 EXE 文件还是 DLL 文件？在本例中，你需要一个 DLL 文件，因此应将 `GenerateExecutable` 属性设置为 `false`：

```csharp
oCompilerParameters.GenerateExecutable = false;
```

> **注意：** 如果你想要一个 EXE 文件，则需要在清单 3-1 中设置一个 `Main()` 方法作为入口点。这是 EXE 和 DLL 之间的唯一区别。

同样，此程序集不应写入磁盘，因为它不会在宿主应用程序的运行时之外使用。因此，将 `GenerateInMemory` 属性设置为 `true`：

```csharp
oCompilerParameters.GenerateInMemory = true;
```

然后，将 `CompilerParameters` 对象传递给 `CodeDomProvider` 的 `CompileAssemblyFromSource()` 方法，以生成一个 `CompilerResults` 对象，如下所示：

```csharp
oCompilerResults =
oCodeDomProvider.CompileAssemblyFromSource(oCompilerParameters, szCode);
```

当然，你并不局限于只编译源代码的文本字符串表示形式。你可以使用 `CompileAssemblyFromFile()` 方法来编译磁盘上的一系列文件，如清单 3-3 所示。

# 清单 3-3. 设置编译器选项

```csharp
CompilerParameters oCompilerParameters = new CompilerParameters();
oCompilerParameters.GenerateInMemory = true;
oCompilerParameters.GenerateExecutable = false;
oCompilerParameters.IncludeDebugInformation = true;
oCompilerParameters.ReferencedAssemblies.Add("system.dll");
oCompilerParameters.ReferencedAssemblies.Add("system.windows.forms.dll");
string[] aFiles = new string[1];
aFiles[0] = @"c:\temp\source.cs";
oCompilerResults = oCodeDomProvider.
CompileAssemblyFromFile(oCompilerParameters, aFiles);
```

你还可以使用 `CompileAssemblyFromDom()` 方法来编译使用第 1 章中描述的 `CodeCompileUnit` 类创建的代码图。

### 错误处理

在此过程中，你可以知道代码中是否存在任何错误。如果出现任何错误，它们都包含在 `CompilerResults.Errors` 集合中。清单 3-4 中的代码显示了找到的第一个错误。

# 清单 3-4. 代码编译错误

```csharp
if (oCompilerResults.Errors.Count > 0)
{
    MessageBox.Show(oCompilerResults.Errors[0].ToString(), "Errors found");
}
```

如果编译器在源代码中发现错误，它会创建一个 `CompilerError` 对象并将其添加到集合中。如果在清单 3-1 的源代码中，你尝试编译无效的 `DessageBox` 而不是 `MessageBox`，你将得到一个包含表 3-1 所示信息的 `CompilerError` 对象。

## 表 3-1. `CompilerError` 对象属性

| `CompilerError` 属性 | 值 | 说明 |
|---|---|---|
| `ErrorText` | 当前上下文中不存在名称“DessageBox” | 错误描述 |
| `Line` | 10 | 错误从顶部算起第 10 行代码处抛出 |
| `Column` | 26 | 错误在第 26 列抛出，本例中为单词“DessageBox”的结尾处 |
| `IsWarning` | false | 否，这不是警告，这是一个实际错误 |
| `FileName` | c:\Documents and Settings\Owner\Local Settings\Temp\2gz9umxi.0.cs | 编译器发现错误的临时工作文件的名称 |
| `ErrorNumber` | CS0103 | 微软错误参考编号，可用于查找更多信息 |

通过 `CodeDomProvider` 编译代码并不意味着你会失去在 Visual Studio IDE 中进行相同操作时获得的反馈。你仍然可以通过 `CompilerResults.Output` 属性获取“输出”窗口的信息。在编译包含错误的代码后，你可以在 `Output` 字符串集合的各个元素中找到“输出”窗口的逐行结果。清单 3-5 中的代码展示了如何访问这些数据。

# 清单 3-5. 检查编译错误

```csharp
StringCollection oOutput = oCompilerResults.Output;
StringBuilder oOutputSB = new StringBuilder();
foreach (string szOutput in oOutput)
{
    oOutputSB.Append(szOutput);
}
```

你应该会得到类似于以下的输出：

```
D:\NotebookBackup\DOCS\DataDrivenProgramming\
SourceCode\Chapter3\Chapter3\bin\Debug>
"c:\WINDOWS\Microsoft.NET\Framework\v2.0.50727\csc.exe"
/t:library /utf8output /R:"system.dll" /R:"system.windows.forms.dll" /out:
"C:\Documents and Settings\Owner\Local Settings\Temp\j6v3quz6.dll"
/debug- /optimize+ "C:\Documents and Settings\Owner\Local Settings\Temp\j6v3quz6.0.cs"
Microsoft (R) Visual C# 2005 Compiler version 8.00.50727.3053 for
Microsoft (R) Windows (R) 2005 Framework version 2.0.50727
Copyright (C) Microsoft Corporation 2001-2005. All rights reserved.
c:\Documents and Settings\Owner\Local Settings\Temp\j6v3quz6.0.cs(10,26): error CS0103:
The name 'DessageBox' does not exist in the current context
```

在 IDE 中编译此代码将产生如图 3-3 所示的输出。

**图 3-3. 错误窗口**

当然，你应该始终尝试预防可预见的错误。例如，如果你正在生成代码，你不能总是假设数据库表中的列名在你输出的语言中是一个有效的名称。假设你有一个名为 `public` 的列。如果你尝试使用此名称创建属性，最终会得到类似这样的结果：

```csharp
public string public {get; set;}
```

因为 `public` 是 C# 中的保留字，所以这段代码无法编译。你可以通过 `IsValidIdentifier()` 方法来避免这些问题，该方法会检查你为属性、方法、类、变量等提议的名称，以确定其在所选语言中的有效性。在即时窗口中检查该方法的返回值如下所示：

```
?oCodeDomProvider.IsValidIdentifier("public")
false
?oCodeDomProvider.IsValidIdentifier("3")
false
```

这是因为 C# 中的任何实体都不能以保留字命名，也不能以数字开头。了解这一点后，你可以进行相应的替换：

```
?oCodeDomProvider.IsValidIdentifier("public1")
true
?oCodeDomProvider.IsValidIdentifier("_3")
true
```

### 执行代码

如果你的代码编译正确，程序集将被封装在一个 `Assembly` 对象中，你可以像这样检索它：

```csharp
oAssembly = oCompilerResults.CompiledAssembly;
```



## 程序集对象与运行时代码编译

`Assembly`对象是代码编译后的结果，可以驻留在内存中，也可以物理存储在磁盘上。要执行代码，请创建`RunTimeCompile.MyClass`类的实例，如代码清单 3-6 所示。然后，创建一个`MethodInfo`对象来保存对该方法的引用。使用`Invoke()`执行该方法，并显示图 3-4 所示的消息框。这些方法属于`System.Reflection`命名空间，将在第 2 章中介绍。

**代码清单 3-6. 执行运行时编译的代码**

```
oObject = oAssembly.CreateInstance("RunTimeCompile.MyClass");
oType = oObject.GetType();
oMethodInfo = oType.GetMethod("DisplayMessage");
oReturnValue = oMethodInfo.Invoke(oObject, null);
```

*图 3-4. 运行时编译代码生成的消息框*

你还可以在运行时生成 EXE 文件（前提是你有一个`Main()`方法）。为此，你需要指示编译器生成可执行文件，但不仅限于内存中。该文件将写入磁盘。代码清单 3-7 展示了如何实现这一点。

**代码清单 3-7. 在磁盘上生成 EXE 文件**

```
oCompilerParameters.GenerateExecutable = true;
oCompilerParameters.GenerateInMemory = false;
//设置输出程序集的名称和位置
oCompilerParameters.OutputAssembly = @"c:\temp\HelloWorld.exe";
//创建 PDB 文件以支持调试
oCompilerParameters.IncludeDebugInformation = true;
//命名 EXE 的主类
oCompilerParameters.MainClass = "RunTimeCompile.MyClass";
//将警告视为错误，从而终止编译
oCompilerParameters.TreatWarningsAsErrors = true;
//任何级别 2 及以上的警告都将被视为错误
oCompilerParameters.WarningLevel = 2;
```

你甚至可以通过将命令行参数赋值给`CompilerOptions`属性来设置编译器的参数。例如，你可以像这样设置输出程序集的名称：`oCompilerParameters.CompilerOptions = @"/out:c:\temp\HelloWorld.exe"`，这相当于在命令提示符下执行以下命令：

```
csc.exe /out:c:\temp\HelloWorld.exe
```

由于你正在创建 EXE 并声明主类，因此需要应用程序的入口点。这就是`Main()`方法。将示例代码修改为代码清单 3-8 所示。

**代码清单 3-8. 包含 Main 方法的代码**

```
string szCode =
@"using System;
using System.Windows.Forms;
namespace RunTimeCompile
{
    public class MyClass
    {
        static void Main()
        {
            MessageBox.Show(""Hello World"");
        }
    }
}";
```

现在，当你运行该 EXE 时，消息框会立即显示。

### 引用窗体上的控件

创建在编译时运行的代码是一项强大的功能，但该代码可能需要引用那些直到运行时才会实例化的控件。请查看代码清单 3-9 中的代码。它与代码清单 3-1 中显示的示例非常相似；但不同的是，它在消息框中显示的是用户控件的内容，而不是文本字符串。

**代码清单 3-9. 引用用户控件**

```
string szCode =
@"using System;
using System.Windows.Forms;
namespace RunTimeCompile
{
    public class MyClass
    {
        private void DisplayMessage()
        {
            MessageBox.Show(txtFirstName.Text);
        }
    }
}";
```

但是，当你编译这段代码时，会抛出以下错误：

```
error CS0103: The name 'txtFirstName' does not exist in the current context
```

原因是`txtFirstName`对于编译器来说尚不存在，因为承载它的窗体尚未被实例化。为了处理这种情况，你可以将控件的名称传递给一个方法，该方法在宿主窗体的`Controls`集合中按名称查找该控件。此方法会递归遍历`Controls`集合，并返回名称匹配的控件。实现此功能的代码如代码清单 3-10 所示。

**代码清单 3-10. FindControl 方法**

```
public static T FindControl<T>(string formName,
    string controlName) where T : Control
{
    T control = default(T);
    Control parent = Application.OpenForms[formName];
    if (parent != null)
    {
```



`control = FindControlObject(parent, controlName) as T;`

```
}

return control;

}

public static Control FindControlObject(Control oParentControl,

string szControlName)

{

Control oTargetControl;

if (oParentControl.Name == szControlName)

return oParentControl;

foreach (Control oControl in oParentControl.Controls)

{

oTargetControl = FindControlObject(oControl, szControlName);

if (oTargetControl != null)

return oTargetControl;

}

return null;

}
```

你可以将此代码编译成一个单独的支持程序集，然后像这样链接到你的应用程序中：

`oCompilerParameters.ReferencedAssemblies.Add("DataDriven.dll");`

假设你的 `FindControl()` 方法位于名为 `Common` 的命名空间中，你可以像这样在代码中引用它：

`using Common;`

例如，如果你想为某个切换复选框状态的事件编写代码，可以在 `CheckChanged` 事件中添加以下代码：

`FindControlByType<CheckBox>("Form1", "chkTest").Enabled = ! FindControlByType<CheckBox>("Form1", "chkTest").Enabled;`

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 26](img/index-84_1.png)

## 第 3 章 ■ 运行时代码编译

### 为用户简化操作

如果你计划允许用户编写自己的例程，你可能希望创建一个包含各种控件当前值的类，从而让他们更容易操作。因此，如果用户想检查姓氏 `TextBox` 是否为空，他们不需要编写以下代码：

`if (FindControl("txtLastName").Text == string.Empty)`

相反，他们应该能够通过你提供的对象包装器来引用它：

`if (Data.LastName == string.Empty)`

### 添加引用

当你为用户提供代码窗口时，你可能希望允许他们像开发者在 Visual Studio IDE 中那样向项目添加引用。图 3-5 显示了“添加引用”对话框。

*图 3-5. 添加引用对话框*

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 27](img/index-85_1.png)

## 第 3 章 ■ 运行时代码编译

创建类似的对话框需要几个步骤。你需要遍历两个注册表项中指定的目录：

`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\.NETFramework\AssemblyFolders`

`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\.NETFramework\v4.0.20506\AssemblyFoldersEx`

第二个目录的版本号应与你所使用的 Visual Studio 版本相对应。

这些注册表项的内容示例如图 3-6 所示。

*图 3-6. 引用注册表项*

这些注册表条目指向的是 Visual Studio 已知的程序集位置，用于包含在你的项目中。清单 3-11 中的代码演示了如何访问完整的程序集列表。

**清单 3-11. 提取程序集列表**

```
List<string> oKeyList = new List<string>();
List<string> oFileList = new List<string>();
RegistryKey oRegistryKey;
RegistryKey oSubKey;
DataTable oDT = new DataTable();
string szDirectory = string.Empty;

oDT.Columns.Add(new DataColumn("Name"));
oDT.Columns.Add(new DataColumn("Version"));
oDT.Columns.Add(new DataColumn("RunTime"));
oDT.Columns.Add(new DataColumn("Path"));

oKeyList.Add(@"SOFTWARE\Microsoft\.NETFramework\AssemblyFolders\");
oKeyList.Add(@"SOFTWARE\Microsoft\.NETFramework\v4.0.20506\AssemblyFoldersEx\");

//开始遍历两个主要的注册表项
foreach (string szRegistryKey in oKeyList)
{
    //获取注册表项的引用
    oRegistryKey = Registry.LocalMachine.OpenSubKey(szRegistryKey);

    //遍历此注册表项中的每个条目
    foreach (string szKey in oRegistryKey.GetSubKeyNames())
    {
        oSubKey = oRegistryKey.OpenSubKey(szKey);

        //遍历其中包含的每个子项。
        foreach (string szValueName in oSubKey.GetValueNames())
        {
            //如果该子项有值...
            if (oRegistryKey.OpenSubKey(szKey).GetValue(szValueName) != null)
            {
                //它将指向磁盘上的一个目录
                szDirectory = oRegistryKey.OpenSubKey(szKey).GetValue(szValueName).ToString();

                //如果该目录存在...
            }
        }
    }
}
```



```csharp
if (Directory.Exists(szDirectory))
{
    //遍历其中包含的文件。
    foreach (string szFile in Directory.GetFiles(szDirectory, "*.dll"))
    {
        try
        {
            //如果该文件尚未被计数
            if (!oFileList.Contains(szFile))
            {
                oFileList.Add(szFile);
                oDT = LoadAssemblyInformation(oDT, szFile);
            }
        }
        catch (Exception ex)
        {
        }
    }
}
FormatGrid(dgAvailable, oDT);
dgAvailable.Columns[0].AutoSizeMode = DataGridViewAutoSizeColumnMode.AllCells;
dgAvailable.Columns[1].AutoSizeMode = DataGridViewAutoSizeColumnMode.AllCells;
```

`LoadAssemblyInformation()` 方法实例化指定路径的程序集，并将其元数据信息加载到 `DataRow` 中。此代码如列表 3-12 所示。

**列表 3-12.** `LoadAssemblyInformation()` 方法

```csharp
private DataTable LoadAssemblyInformation(DataTable oDT, string szFile)
{
    Assembly oAssembly;
    DataRow oDR;
    //...将其加载到 Assembly 对象中
    oAssembly = Assembly.LoadFrom(szFile);
    //...并提取版本信息
    //该信息被添加到 DataTable 中
    //以便绑定到 DataGridView
    oDR = oDT.NewRow();
    oDR["Name"] = oAssembly.GetName().Name;
    oDR["Version"] = oAssembly.GetName().Version;
    oDR["RunTime"] = oAssembly.ImageRuntimeVersion;
    oDR["Path"] = szFile;
    oDT.Rows.Add(oDR);
    return oDT;
}
```

结果如图 3-7 所示。

**图 3-7.** 自定义“添加引用”对话框

用户的选择可以轻松持久化到 XML 文件中，然后加载到 `CompilerParameters` 对象的 `ReferencedAssemblies` 集合中。

## 测试

在测试数据驱动代码时，需要考虑的是，你将无法获得预先声明所有对象所带来的运行时错误检查。编译器会捕获语法错误，从而提供一些运行时检查。然而，对象引用错误则不会被捕获。由于你通过文本名称引用控件，并且某些方法和属性也通过文本名称引用，因此在编译时无法捕获命名错误的控件、方法和属性。这些对象引用本质上是后期绑定的，你需要执行与后期绑定编码所需的同样严格的测试。

## 总结

本章介绍了 .NET 最强大的功能之一：运行时代码编译。任何你可以在 IDE 中通过源代码完成的事情，都可以在运行时完成。接着，你了解了如何收集可用程序集列表，并在自定义的“添加引用”对话框中将其呈现给用户。然后，本章回顾了在测试运行时编译代码时需要考虑的问题。第 4 章将探讨如何动态实例化控件，并通过事件处理程序将它们与运行时编译的代码关联起来。

---

# 第 4 章

## 动态 WinForms

在本章中，你将学习如何创建数据驱动的 WinForms 应用程序。本章比 Web 和 WPF 应用程序的章节更长，因为数据驱动开发的大部分原则对于这三种技术都是相同的，并且这些原则将在此处详细阐述。你将学习如何动态实例化窗体和控件、连接事件，并将它们链接到运行时编译的代码以验证输入。然后，你将研究一些实际示例，了解数据驱动的 WinForms 开发如何为你所用。

## 实例化窗体

当你在 Visual Studio IDE 中布局窗体时，该窗体及其所有组成控件的代码会自动生成，并以数据驱动的方式执行。查看任何窗体及其关联的设计器文件的后台代码，你就会发现这一点。请检查图 4-1 中的窗体。

**图 4-1.** 一个（非常）简单的数据输入窗体



这是一个简单的屏幕界面，包含一个带有两个子控件（一个`Label`和一个`TextBox`）的组框。此外，还有一个直接由窗体本身拥有的`Button`。仅需执行此操作，无需进一步编码，即可输出在运行时实例化这些控件所需的代码。

窗体上显示的所有控件都在运行时实例化。清单 4-1 展示了如何实现这一点。

## 清单 4-1. 自动生成的代码

```
private System.Windows.Forms.Button cmdSave;
private System.Windows.Forms.Label label1;
private System.Windows.Forms.TextBox txtName;
private System.Windows.Forms.CheckBox chkFullTime;

private void InitializeComponent()
{
    this.cmdSave = new System.Windows.Forms.Button();
    this.label1 = new System.Windows.Forms.Label();
    this.txtName = new System.Windows.Forms.TextBox();
    this.chkFullTime = new System.Windows.Forms.CheckBox();
    this.SuspendLayout();
    // 
    // cmdSave
    // 
    this.cmdSave.Location = new System.Drawing.Point(111, 108);
    this.cmdSave.Name = "cmdSave";
    this.cmdSave.Size = new System.Drawing.Size(75, 23);
    this.cmdSave.TabIndex = 0;
    this.cmdSave.Text = "Save";
    this.cmdSave.UseVisualStyleBackColor = true;
    // 
    // label1
    // 
    this.label1.AutoSize = true;
    this.label1.Location = new System.Drawing.Point(57, 29);
    this.label1.Name = "label1";
    this.label1.Size = new System.Drawing.Size(38, 13);
    this.label1.TabIndex = 1;
    this.label1.Text = "Name:";
    // 
    // txtName
    // 
    this.txtName.Location = new System.Drawing.Point(98, 26);
    this.txtName.Name = "txtName";
    this.txtName.Size = new System.Drawing.Size(169, 20);
    this.txtName.TabIndex = 2;
    // 
    // chkFullTime
    // 
    this.chkFullTime.AutoSize = true;
    this.chkFullTime.Location = new System.Drawing.Point(64, 63);
    this.chkFullTime.Name = "chkFullTime";
    this.chkFullTime.Size = new System.Drawing.Size(68, 17);
    this.chkFullTime.TabIndex = 3;
    this.chkFullTime.Text = "Full Time";
    this.chkFullTime.UseVisualStyleBackColor = true;
    // 
    // Form1
    // 
    this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
    this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
    this.ClientSize = new System.Drawing.Size(292, 140);
    this.Controls.Add(this.chkFullTime);
    this.Controls.Add(this.txtName);
    this.Controls.Add(this.label1);
    this.Controls.Add(this.cmdSave);
    this.Name = "Form1";
    this.Text = "Chapter 4";
    this.ResumeLayout(false);
    this.PerformLayout();
}
```

数据驱动编程的基本思想是将这些设置存储在数据库中，而不是硬编码到程序集中。否则，在运行时实例化控件的思路是相同的。要正确实现这一点，首先必须理解控件与所属窗体以及彼此之间的关系。

窗体及其控件是对象所有权层次结构的一部分。在此示例中，窗体直接拥有两个控件——一个`Button`和一个`TextBox`。这种关系通过窗体的`Controls`集合的`Add()`方法来建立，如下所示：

```
Form oForm = new Form();
TextBox oTextBox = new TextBox();
oForm.Controls.Add(oTextBox);
```

控件可以通过其`Controls`集合拥有其他控件，并且这种嵌套可以一直持续下去。请查看清单 4-2 中的代码。

## 清单 4-2. 控件的层次结构

```
Form oForm = new Form();
GroupBox oGroupBox1 = new GroupBox();
GroupBox oGroupBox2 = new GroupBox();
GroupBox oGroupBox3 = new GroupBox();
TextBox oTextBox = new TextBox();

oGroupBox1.Size = new Size(250, 250);
oGroupBox1.Text = "Box 1 owned by Form";

oGroupBox2.Size = new Size(200, 200);
oGroupBox2.Location = new Point(20, 20);
oGroupBox2.Text = "Box 2 owned by Box 1";

oGroupBox3.Size = new Size(150, 150);
oGroupBox3.Location = new Point(20, 20);
oGroupBox3.Text = "Box 3 owned by Box 2";

oTextBox.Location = new Point(20, 20);
oTextBox.Text = "Owned by Box 3";

oGroupBox3.Controls.Add(oTextBox);
oGroupBox2.Controls.Add(oGroupBox3);
oGroupBox1.Controls.Add(oGroupBox2);
oForm.Controls.Add(oGroupBox1);
oForm.Show();
```

这段代码生成了图 4-2 所示的窗体。

**图 4-2.** 一个简单的数据输入窗体

在此示例中，窗体拥有一个`GroupBox`，该`GroupBox`拥有另一个`GroupBox`，后者又拥有另一个`GroupBox`，而这个`GroupBox`拥有一个`TextBox`。我已经测试过这个层次结构，深度达到十几层，它运行良好。如果存在最大层级限制，那也会比这更深，但我怀疑你永远不需要达到那么深的程度。

由于这种嵌套，任何处理控件的方法都需要是递归的。

## 使用第三方控件？

许多开发者已经确定了一套他们多年来一直使用的第三方控件。我是 Infragistics 的长期用户，用于 Web 和 Windows 开发，并且非常喜欢他们的控件。动态实例化第三方控件在编程上与实例化 .NET 自带的控件没有区别。以下代码展示了如何实例化一个 Infragistics `UltraMaskedEdit` 控件并将其添加到所属窗体：

```
Infragistics.Win.UltraWinMaskedEdit.UltraMaskedEdit oUltraMaskedEdit =
    new Infragistics.Win.UltraWinMaskedEdit.UltraMaskedEdit();
oUltraMaskedEdit.Name = "txtPhoneNumber";
oUltraMaskedEdit.Location = new Point(200, 20);
oUltraMaskedEdit.Size = new Size(100, 24);
oUltraMaskedEdit.InputMask = "(999) 999-Insert 9999";
this.Controls.Add(oUltraMaskedEdit);
```

## 连接事件

在运行时创建用户界面会为你提供一个可视化界面，但在控件连接到事件之前，这个界面不会执行任何真正有用的操作。清单 4-3 演示了如何创建一个包含单个`Button`对象的窗体。然后，这个`Button`被连接到一个显示消息框的事件。

## 清单 4-3. 连接事件

```
private void DisplayForm()
{
    Form oForm = new Form();
    Button oButton = new Button();
    oButton.Text = "Press Me";
    oButton.Click += new EventHandler(Button_Click);
    oForm.Controls.Add(oButton);
    oForm.Show();
}

private void Button_Click(object sender, EventArgs e)
{
    MessageBox.Show("Do something");
}
```

在清单 4-4 的示例中，你实例化了一个`Form`和两个`Button`对象。每个`Button`都连接到同一个事件。

## 清单 4-4. 将两个控件连接到同一个事件

```
Form oForm = new Form();
Button oButton1 = new Button();
Button oButton2 = new Button();

oButton1.Text = "Press This";
oButton1.Click += new EventHandler(Button_Click);

oButton2.Text = "Press That";
oButton2.Click += new EventHandler(Button_Click);
oButton2.Top = oButton1.Top + oButton1.Height + 10;

oForm.Controls.Add(oButton1);
oForm.Controls.Add(oButton2);
oForm.Show();

private void Button_Click(object sender, EventArgs e)
{
    Button oButton = sender as Button;
    MessageBox.Show("Do something with " + oButton.Text);
}
```

`Click`事件的签名接收一个`sender`对象，该对象代表触发事件的对象。通过将`sender`对象转换为`Button`类型的对象，你可以检索各个按钮的属性并确定是哪个按钮触发了事件。你可以创建一个`Button_Click`事件，其中包含窗体上每个`Button`的代码。在数据驱动的应用程序中，这比处理单个`Button`事件更容易管理。识别出按钮后，你就知道要执行哪一段运行时编译的代码。

## SuspendLayout 和 ResumeLayout

尽管在前面的控件实例化示例中没有显示，但你可能会希望使用`SuspendLayout()`和`ResumeLayout()`方法。设计器生成的代码使用了这些方法。



其目的是在控件调整大小和定位时，或在子控件被添加到其 `Controls` 集合时，暂停布局方法的执行。暂停布局方法可以减少屏幕闪烁、加快加载速度，并避免因当前不应触发的事件而产生意外后果。在以下代码示例中，窗体构造函数正在实例化一个 `TextBox`，同时也在分配 `TextChanged` 和 `Layout` 事件。

将 `Text` 属性设置为 "Hello World" 会触发 `TextChanged` 事件，而设置 `Size` 属性则会触发 `Layout` 事件。在此示例中，`SuspendLayout()` 和 `ResumeLayout()` 方法被注释掉了，因此当 `Text` 和 `Size` 属性接收到它们的值时，事件会立即触发。当你取消注释这些方法时，`TextChanged` 事件不受影响，但 `Layout` 事件仅在调用 `SuspendLayout()` 方法时触发。你可以通过单步执行示例代码来最好地观察其效果：

```
public Form1()
{
    InitializeComponent();
    TextBox oTextBox = new TextBox();
    //oTextBox.SuspendLayout();
    oTextBox.TextChanged += new EventHandler(this.Text_Changed);
    oTextBox.Layout += new LayoutEventHandler(this.Text_Layout);
    oTextBox.Text = "Hello World";
    oTextBox.Size = new Size(20, 100);
    this.Controls.Add(oTextBox);
    //oTextBox.ResumeLayout();
}

private void Text_Changed(object sender, EventArgs e)
{
    MessageBox.Show("Text_Changed fired");
}

private void Text_Layout(object sender, LayoutEventArgs e)
{
    MessageBox.Show("Text_Layout fired");
}
```

## 加载控件定义

在控件定义存储到其数据源后，你需要一种方法将它们加载到窗体上。加载控件时，你需要检查所有事件代码，并为每个事件正确连接。每种类型的控件都必须单独处理，因此你首先需要确定要支持的控件，然后创建一个枚举来引用它们。请参见清单 4-5 中的示例。

**清单 4-5.** `ControlType` 枚举

```
public enum ControlType
{
    TabControl = 0,
    TabPage = 1,
    GroupBox = 2,
    CheckBox = 3,
    ComboBox = 4,
    CheckedListBox = 5,
    RadioButton = 6,
    TextBox = 7,
    Label = 8,
    Button = 9,
    DateTimePicker = 10,
    MaskedTextBox = 11
}
```

仅从这个枚举中，你就可以看到一种层级结构正在形成。一个 `TabControl` 拥有 `TabPages`。一个 `TabPage` 可能拥有 `GroupBoxes`。`GroupBoxes` 可能拥有其余类型的控件。

### 从 XML 加载

请检查清单 4-6 中的代码。此代码从一个 `<Form>` 元素重新创建了一个 `Form` 对象，其格式与第 2 章清单 2-15 中 XML 所示的格式相同。`LoadControls()` 方法在窗体显示给用户之前，在该窗体上创建控件。

**清单 4-6.** 动态实例化一个窗体

```
XmlDocument oXmlDocument = new XmlDocument();
XmlElement oXmlElement;
Form oForm = new Form();
oXmlDocument.Load(Application.StartupPath + @"\form.xml");
oXmlElement = oXmlDocument.DocumentElement;
oForm.Name = oXmlElement.Attributes["name"].Value;
oForm.Text = oXmlElement.Attributes["text"].Value;
oForm.Width = int.Parse(oXmlElement.Attributes["width"].Value);
oForm.Height = int.Parse(oXmlElement.Attributes["height"].Value);
oForm.Top = int.Parse(oXmlElement.Attributes["top"].Value);
oForm.Left = int.Parse(oXmlElement.Attributes["left"].Value);
LoadControls(oForm.Controls, oXmlElement.ChildNodes[0].ChildNodes);
oForm.ShowDialog();
```

这个过程很直接：它实例化一个 `Form` 对象，并从 XML 属性中设置其属性。在 `Form` 对象实例化之后，需要将各个控件添加到该窗体中。此过程如清单 4-7 所示。为简洁起见，这是一个简化的示例，仅展示了 `GroupBoxes`、`ComboBoxes` 和 `Buttons`。

**清单 4-7.** 从 XML 动态实例化窗体上的控件



```csharp
private void LoadControls(Control.ControlCollection oControls,
    XmlNodeList oXmlNodeList)
{
    Button oButton = null;
    GroupBox oGroupBox = null;
    ComboBox oComboBox = null;
    string szControlType;
    string szName;
    int iTop = 0;
    int iLeft = 0;
    int iWidth = 0;
    int iHeight = 0;

    foreach (XmlNode oXmlNode in oXmlNodeList)
    {
        szControlType = oXmlNode.Attributes["type"].Value;
        szName = oXmlNode.Attributes["name"].Value;
        iWidth = int.Parse(oXmlNode.Attributes["width"].Value);
        iHeight = int.Parse(oXmlNode.Attributes["height"].Value);
        iTop = int.Parse(oXmlNode.Attributes["top"].Value);
        iLeft = int.Parse(oXmlNode.Attributes["left"].Value);

        switch (szControlType)
        {
            case "Button":
                oButton = new Button();
                oButton.Name = szName;
                oButton.Text = oXmlNode.Attributes["text"].Value;
                oButton.Width = iWidth;
                oButton.Height = iHeight;
                oButton.Top = iTop;
                oButton.Left = iLeft;
                oControls.Add(oButton);
                break;

            case "GroupBox":
                oGroupBox = new GroupBox();
                oGroupBox.Name = szName;
                oGroupBox.Text = oXmlNode.Attributes["text"].Value;
                oGroupBox.Width = iWidth;
                oGroupBox.Height = iHeight;
                oGroupBox.Top = iTop;
                oGroupBox.Left = iLeft;
                oControls.Add(oGroupBox);

                if (oXmlNode.HasChildNodes)
                    LoadControls(oGroupBox.Controls, oXmlNode.ChildNodes);
                break;

            case "ComboBox":
                oComboBox = new ComboBox();
                oComboBox.Name = szName;
                oComboBox.Width = iWidth;
                oComboBox.Height = iHeight;
                oComboBox.Top = iTop;
                oComboBox.Left = iLeft;
                oComboBox.DropDownStyle =
                    (ComboBoxStyle)Enum.Parse(typeof(ComboBoxStyle),
                    oXmlNode.Attributes["dropdownstyle"].Value, true);
                oControls.Add(oComboBox);
                break;
        }
    }
}
```

XML 的主体部分包含了表单上各种控件的定义。每个控件在层次结构中嵌套在其所属的父控件之下。由于所有控件都有名称、类型以及尺寸/位置坐标，因此在 `foreach` 循环的开头，这些值会被赋值给变量。随后，控件被实例化，其属性被设置，并添加到父控件的 `Controls` 集合中。父控件可以是表单本身，而且在很多情况下确实如此。即使你将用户控件放在 `TabForm` 中，`TabForm` 也归属于 `Form` 对象。

### 从表中加载

虽然不强制要求将表单/控件定义存储在 XML 中，但其层次结构特性使其成为一种自然且强烈推荐的数据源。如果你愿意，也可以使用基于表的解决方案，此时你需要考虑维护控件层次结构的其他方案。由于数据表的结构不适合递归，因此你必须维护对控件所有者的引用，并确保该控件首先被实例化。此类数据库的表关系如图 4-3 所示。

![Image 31](img/index-101_1.png)

**图 4-3.** 数据驱动存储的实体关系

通过将控件 ID 和对象引用加载到 `Dictionary` 对象中，可以确保所有加载的控件都建立了正确的所属关系。清单 4-8 展示了如何从表中加载控件。

**清单 4-8.** 从数据表动态实例化表单上的控件

```csharp
private string AddControls(int iFormID)
{
    SqlDatabase oSqlDatabase;
    DataTable oDT;
    Dictionary<int, Control> oControlDict = new Dictionary<int, Control>();
    Control oParent;
    GroupBox oGroupBox = null;
    Button oButton;
    StringBuilder oCodeSB = new StringBuilder();
    int iOwnerControlID;
    int iControlID;
    string szCode;
    string szName;
    int iTop = 0;
    int iLeft = 0;
    int iWidth = 0;
    int iHeight = 0;

    oSqlDatabase = new SqlDatabase(Common.ConnectString);
    using (DbCommand oDBCommand =
        oSqlDatabase.GetStoredProcCommand("spc_sel_Controls"))
    {
        oSqlDatabase.AddInParameter(oDBCommand, "@FormID", SqlDbType.Int, iFormID);
        oDT = oSqlDatabase.ExecuteDataSet(oDBCommand).Tables[0];
    }

    this.Controls.Clear();

    foreach (DataRow oDR in oDT.Rows)
    {
        iOwnerControlID = int.Parse(oDR["OwnerControlID"].ToString());
```



```csharp
iControlID = int.Parse(oDR["ControlID"].ToString());

szName = oDR["Name"].ToString().Trim();

iTop = int.Parse(oDR["TopPosition"].ToString());

iLeft = int.Parse(oDR["LeftPosition"].ToString());

iWidth = int.Parse(oDR["Width"].ToString());

iHeight = int.Parse(oDR["Height"].ToString());

switch (int.Parse(oDR["Type"].ToString()))

{

case (int)Common.ControlType.GroupBox:

oGroupBox = new GroupBox();

oGroupBox.Text = oDR["Caption"].ToString();

oGroupBox.Name = szName;

oGroupBox.Top = iTop;

oGroupBox.Left = iLeft;

oGroupBox.Width = iWidth;

oGroupBox.Height = iHeight;

oControlDict.Add(iControlID, oGroupBox);

oParent = GetParent(oControlDict, iOwnerControlID);

oParent.Controls.Add(oGroupBox);

break;

case (int)Common.ControlType.Button:

oButton = new Button();

oButton.Name = szName;

oButton.Text = oDR["Caption"].ToString();

oButton.Top = iTop;

oButton.Left = iLeft;

oButton.Width = iWidth;

oButton.Height = iHeight;

szCode = GetCode(iControlID, Common.ControlEvent.Click);

if (szCode != string.Empty)

{

oButton.Click += new EventHandler(Button_Click);

oCodeSB.Append("public void " + oButton.Name + "_Click()\r"); oCodeSB.Append("{\r");

oCodeSB.Append(szCode);

oCodeSB.Append("}\r");

}

oControlDict.Add(iControlID, oButton);

oParent = GetParent(oControlDict, iOwnerControlID);

oParent.Controls.Add(oButton);

break;

}

}

return oCodeSB.ToString();
```

当每个控件被实例化并添加到其所属的 `Controls` 集合中时，与其关联的代码会被收集到一个 `StringBuilder` 对象中。该对象的内容会从 `AddControls()` 方法返回，以便在运行时进行编译。

首先，声明一个通用的 `Dictionary` 对象来保存每个控件的引用。由于控件存在于一个所有权层次结构中，因此在创建新控件时需要知道其父控件。接下来，将控件定义检索到一个 `DataTable` 中。然后，遍历 `DataRows` 并检查每个控件定义。在处理每个控件时，使用控件的 ID 作为键，将其添加到通用 `Dictionary` 中。每个控件都必须通过 `GetParent()` 方法检查其父对象是否存在于该 `Dictionary` 中。该方法如清单 4-9 所示。

**清单 4-9.** `GetParent()` 方法

```csharp
private Control GetParent(Dictionary<int, Control> oControlDict,

int iOwnerControlID)

{

Control oResult = this;

Control oParent;

oControlDict.TryGetValue(iOwnerControlID, out oParent);

if (oParent != null)

oResult = oParent;

return oResult;

}
```

通过将控件 ID 和对象引用加载到 `Dictionary` 中，可以确保所有加载的控件都建立了正确的所有权关系。

### 连接事件代码

请注意，清单 4-8 中的 `Button` 对象正在检查枚举引用所指定的事件是否存在代码。你需要确定计划为控件支持哪些事件。然后，创建一个定义这些事件的枚举，如清单 4-10 所示。

**清单 4-10.** `ControlEvent` 枚举

```csharp
public enum ControlEvent

{

SelectedIndexChanged = 0,

CheckStateChanged = 1,

Click = 2,

Enter = 3,

Leave = 4,

ItemCheck = 5,

TextChanged = 6

}
```

如果找到了与特定事件关联的代码，则可以将其与一个通用事件处理程序关联起来。清单 4-11 中的代码展示了如何检索事件代码并命名一个处理程序。

**清单 4-11.** 检索事件代码

```csharp
szCode = GetCode(iControlID, Common.ControlEvent.Click);

if (szCode != string.Empty)

{

oButton.Click += new EventHandler(Button_Click);

oCodeSB.Append("public void " + oButton.Name + "_Click()\r"); oCodeSB.Append("{\r");

oCodeSB.Append(szCode);

oCodeSB.Append("}\r");

}
```

`Button_Click` 事件处理程序会处理表单上每个 `Button` 的 `Click` 事件。为了为特定控件创建唯一的方法名称，特定事件的方法会以控件名称来命名。



# 排版后的内容

对于名为 `cmdSave` 的按钮，其事件被称为 `cmdSave_Click`。当该事件被触发时，将执行清单 4-12 中的事件。

**清单 4-12.** `Button_Click()` 事件处理方法

```
private void Button_Click(object sender, EventArgs e)
{
    string szButtonName = ((Button)sender).Name;
    RunMethod(szButtonName + "_Click", this, sender, e);
}
```

所有 `Button_Click` 事件都连接到这一个事件处理程序。当某个事件触发时，会获取按钮的名称，与 `"_Click"` 拼接，然后传递给 `RunMethod()` 方法，如清单 4-13 所示。`RunTimeCompile.EventHandler` 类是一个存储在数据库中的包装类，充当所有事件处理代码的容器。该类需要引用宿主窗体、发送者对象以及封装在 `EventArgs` 对象中的任何事件参数。这些值通过反射进行传递。然后，检索并调用方法引用。

**清单 4-13.** `RunMethod()` 方法

```
private void RunMethod(string szMethodName,
    Form oForm,
    object sender,
    EventArgs e)
{
    MethodInfo oMethodInfo;
    FieldInfo oFieldInfo;
    Type oType;
    object oObject;
    object oReturnValue;

    //实例化数据验证类并获取其 Type 对象引用
    oObject = oAssembly.CreateInstance("RunTimeCompile.EventHandler");
    oType = oObject.GetType();

    //获取指定属性的引用，
    //并将该属性的值设置为在窗体上输入的值。
    oFieldInfo = oType.GetField("Form");
    oFieldInfo.SetValue(oObject, oForm);

    oFieldInfo = oType.GetField("sender");
    oFieldInfo.SetValue(oObject, sender);

    oFieldInfo = oType.GetField("e");
    oFieldInfo.SetValue(oObject, e);

    //获取事件处理程序的引用
    oMethodInfo = oType.GetMethod(szMethodName);

    //属性设置完成后，调用该方法
    oReturnValue = oMethodInfo.Invoke(oObject, null);
}
```

## 实用解决方案

下面通过示例，探讨一些数据驱动技术特别实用的实际场景。本节将介绍如何持久化用户在筛选界面上的选择，以及如何创建显示用户最近使用文件的菜单。

### 构建筛选界面

你可以创建的最实用的数据驱动应用程序之一就是筛选界面。这些界面可用于筛选网格控件上的数据，或向报表传递参数。假设你想为用户提供一个包含多种控件的界面，以便对数据进行筛选。当用户做出选择后，这些选择应持久化到数据源，并在下次加载窗体时恢复。

请查看图 4-4 中的筛选界面。

**图 4-4.** 筛选界面

XML 是存储这些数据的理想介质。你无需修改数据库即可构建所需的任何数据结构。通过创建一个存储用户 ID、筛选名称和设置的表，你可以轻松检索这些信息并重新填充窗体。无论筛选控件是动态创建还是静态创建，方法都是一样的。

为了区分属于筛选器的控件和窗体上可能存在的其他控件，最好使用 `Panel` 控件作为所有与筛选相关内容的容器。然后，通过遍历 `Panel` 的 `Controls` 集合，你只能访问感兴趣的控件并收集各种设置。通过使用这种动态方法，你的代码将完全独立于控件的布局，甚至独立于数据库的结构。任何应用程序中的任何筛选集合都可以使用这种方法。

目标是生成如清单 4-14 所示的 XML。

**清单 4-14.** 控件集合 XML 映射

```
<Controls>
    <Control type="CheckBox" name="checkBox2" value="False" />
    <Control type="TextBox" name="textBox1" value="Fred" />
    <Control type="ListBox" name="listBox1">
        <value>302</value>
```


```xml
<value>303</value>
</Control>
<Control type="RadioButton" name="radioButton3" value="False" />
<Control type="RadioButton" name="radioButton2" value="False" />
<Control type="RadioButton" name="radioButton1" value="True" />
<Control type="DateTimePicker" name="dateTimePicker1" value="Tuesday, October 14, 2008" />
<Control type="ComboBox" name="comboBox1" value="103" />
<Control type="CheckedListBox" name="checkedListBox1">
  <value>201</value>
</Control>
<Control type="CheckBox" name="checkBox1" value="True" />
</Controls>
```

由于 SQL Server 2005 引入了 XML 数据类型，这使其成为完美的存储介质。你可以创建一个表，其中包含用户 ID、表单名称、筛选器名称以及筛选器设置本身（作为 `xml` 类型）的列。这样，无论用户使用哪台机器，这些设置都可供他们使用。

### 保存用户选择

清单 4-14 中的结构将控件类型、名称和值存储为那些仅具有单个值的控件的属性。对于诸如 `ListBox`、`CheckedListBox` 和 `DataGridView` 之类的控件，多个值则存储为控件元素的子元素。你可以通过清单 4-15 中的代码创建此 XML。

## 清单 4-15. 准备 XmlDocument 对象

```csharp
XmlDocument oXmlDocument = new XmlDocument();
XmlNode oXMLMainNode;
oXmlDeclaration = oXmlDocument.CreateXmlDeclaration("1.0", "UTF-8", null);
oXmlDocument.AppendChild(oXmlDeclaration);
oXMLMainNode = oXmlDocument.CreateNode(XmlNodeType.Element, "Controls", string.Empty);
oXmlDocument.AppendChild(oXMLMainNode);
oXmlDocument = SaveFilter(panel1, oXmlDocument, oXMLMainNode);
```

清单 4-16 中所示的 `SaveFilter()` 方法接收父控件作为参数，同时接收 `XmlDocument` 对象。此代码展示了如何处理单值控件和多值控件。你可以在下载文件中找到完整源代码。

## 清单 4-16. SaveFilter() 方法

```csharp
private XmlDocument SaveFilter(Control oControl,
    XmlDocument oXmlDocument,
    XmlNode oXMLMainNode)
{
    string szControlType;
    string szName;

    foreach (Control oSubControl in oControl.Controls)
    {
        //获取控件类型的名称 - ListBox、CheckBox 等。
        szControlType = oSubControl.GetType().Name;
        //获取控件的名称作为唯一标识符
        szName = oSubControl.Name;

        switch (szControlType)
        {
            case "CheckBox":
                oXmlDocument = AddNode(oXmlDocument, oXMLMainNode, szControlType,
                    szName, ((CheckBox)oSubControl).Checked.ToString());
                break;
            case "CheckedListBox":
                oXmlDocument = AddCheckedListBoxItems(oXmlDocument, oXMLMainNode,
                    szControlType, szName,
                    ((CheckedListBox)oSubControl).CheckedItems);
                break;
        }

        //执行递归以处理子控件
        if (oSubControl.HasChildren)
            oXmlDocument = SaveFilter(oSubControl, oXmlDocument, oXMLMainNode);
    }

    return oXmlDocument;
}
```

通过递归遍历 `Panel` 的 `Controls` 集合，你可以识别出那些可以保存数据的控件。然后，根据控件类型，提取内容并写入 XML 节点。清单 4-17 展示了如何对示例中所示的 `CheckBox` 等单值控件实现此操作。

## 清单 4-17. 保存单值控件的属性

```csharp
private XmlDocument AddNode(XmlDocument oXmlDocument,
    XmlNode oXMLMainNode,
    string szControlType,
    string szName,
    string szValue)
{
    XmlNode oXMLNode;
    XmlAttribute oXmlAttribute;

    oXMLNode = oXmlDocument.CreateNode(XmlNodeType.Element, "Control", string.Empty);
    oXMLMainNode.AppendChild(oXMLNode);

    oXmlAttribute = oXmlDocument.CreateAttribute("type");
    oXmlAttribute.Value = szControlType;
    oXMLNode.Attributes.Append(oXmlAttribute);

    oXmlAttribute = oXmlDocument.CreateAttribute("name");
    oXmlAttribute.Value = szName;
    oXMLNode.Attributes.Append(oXmlAttribute);

    oXmlAttribute = oXmlDocument.CreateAttribute("value");
    oXmlAttribute.Value = szValue;
    oXMLNode.Attributes.Append(oXmlAttribute);

    return oXmlDocument;
}
```



# 第 4 章 ■ 动态 WinForms

`AddNode()`方法简单地创建一个具有三个属性的节点，分别对应控件类型、名称和值。最终结果如下所示：

```
<Control type="CheckBox" name="checkBox2" value="False" />
```

像`CheckedListBox`这样的多值控件需要以不同的方式处理。在清单 4-18 所示的代码中，`type`和`name`属性以相同方式处理，但选中的项存储在名为`value`的子节点中。

**清单 4-18.** 保存多值控件的属性

```csharp
private XmlDocument AddCheckedListBoxItems(XmlDocument oXmlDocument,
    XmlNode oXMLMainNode,
    string szControlType,
    string szName,
    CheckedListBox.CheckedItemCollection oItems)
{
    XmlNode oXMLNode;
    XmlNode oXMLItemNode;
    XmlAttribute oXmlAttribute;

    oXMLNode =
        oXmlDocument.CreateNode(XmlNodeType.Element, "Control", string.Empty);
    oXMLMainNode.AppendChild(oXMLNode);

    oXmlAttribute = oXmlDocument.CreateAttribute("type");
    oXmlAttribute.Value = szControlType;
    oXMLNode.Attributes.Append(oXmlAttribute);

    oXmlAttribute = oXmlDocument.CreateAttribute("name");
    oXmlAttribute.Value = szName;
    oXMLNode.Attributes.Append(oXmlAttribute);

    foreach (ListItem oItem in oItems)
    {
        oXMLItemNode =
            oXmlDocument.CreateNode(XmlNodeType.Element, "value", string.Empty);
        oXMLItemNode.InnerText = oItem.Value.ToString();
        oXMLNode.AppendChild(oXMLItemNode);
    }

    return oXmlDocument;
}
```

`ListItem`是一个自定义对象，提供值和描述属性（你可以在代码下载中找到它）。此操作的最终结果如下所示：

```
<Control type="CheckedListBox" name="checkedListBox1">
    <value>201</value>
    <value>202</value>
</Control>
```

### 恢复用户选择

要重新填充筛选器，你需要从 XML 中检索持久化的值。清单 4-19 展示了如何提取 XML 字符串并引用根元素。

**清单 4-19.** 将筛选器设置提取到`XmlDocument`中

```csharp
XmlDocument oXmlDocument = new XmlDocument();
XmlElement oXmlElement;

//从数据库拉取到 DataTable 中
//将此 XML 加载到 XmlDocument 对象中
oXmlDocument.LoadXml(oDT.Rows[0]["FilterData"].ToString());

//获取根元素的引用
oXmlElement = oXmlDocument.DocumentElement;

LoadFilter(panel1, oXmlElement);
```

然后，通过将根元素传递给`LoadFilter()`方法（如清单 4-20 所示），你可以通过`SelectNodes()`查找每个控件引用，如果找到，则相应地填充控件。

**清单 4-20.** `LoadFilter()`方法

```csharp
private void LoadFilter(Control oControl, XmlElement oXmlElement)
{
    XmlNodeList oXmlNodeList;
    string szControlType;
    string szNodeQuery;

    //遍历所有者对象控件集合中的每个控件
    foreach (Control oSubControl in oControl.Controls)
    {
        //获取控件类型的名称 - ListBox, CheckBox 等
        szControlType = oSubControl.GetType().Name;

        //在 XML 中查找控件的已保存数据
        szNodeQuery = "Control[@name='" + oSubControl.Name + "']";

        //获取该控件信息的引用
        oXmlNodeList = oXmlElement.SelectNodes(szNodeQuery);

        if (oXmlNodeList.Count > 0)
        {
            switch (szControlType)
            {
                case "CheckBox":
                    ((CheckBox)oSubControl).Checked =
                        bool.Parse(oXmlNodeList[0].Attributes["value"].Value);
                    break;

                case "CheckedListBox":
                    foreach (XmlNode oXmlNode in oXmlNodeList[0].ChildNodes)
                    {
                        CheckItem(((CheckedListBox)oSubControl),
                            oXmlNode.InnerXml);
                    }
                    break;
            }
        }

        //执行递归以处理子控件
        if (oSubControl.HasChildren)
            LoadFilter(oSubControl, oXmlElement);
    }
}
```

像`CheckBox`这样的单值控件从其 XML 属性中读取值。对于像`CheckedListBox`这样的多值控件，你需要遍历其 XML 条目的`ChildNodes`，并使用清单 4-21 所示的方法将每个值与`Items`集合进行匹配。

**清单 4-21.** `CheckItem()`方法

```csharp
private void CheckItem(CheckedListBox oCheckedListBox, string szValue)
```



```csharp
{
    int iCnt = 0;
    foreach (ListItem oItem in oCheckedListBox.Items)
    {
        if (oItem.Value.ToString() == szValue)
        {
            oCheckedListBox.SetItemChecked(iCnt, true);
        }
        iCnt++;
    }
}
```

### 保存网格设置

用户对应用程序的一个常见抱怨是无法持久化其数据网格的调整。即使用于同一屏幕，不同用户也有不同需求。例如，某个屏幕上有一个网格，显示客户信息，排列顺序为公司名称、地址、城市、州、邮编、电话号码、付款条件、CEO 姓名和应付账款联系人。由于信息量过大，无法完全显示在网格的可视区域内，通常需要左右滚动。销售经理可能只需要知道州、公司名称、CEO 姓名和电话号码，并按州排序。而运输部门可能只需要看到公司名称、地址、城市、州和邮编，并按公司名称排序。每个用户都可能希望根据自身需求调整这些列的宽度和顺序位置。幸运的是，你可以使用数据驱动技术来实现这一点。

与控件类似，你可以将这些设置以 XML 格式存储在数据库中。你需要保存网格的排序列、每列的顺序位置、可见性标志和宽度。存储这些信息的 XML 如清单 4-22 所示。

**清单 4-22.** 网格设置 XML 映射

```xml
<DataGridView name="dataGridView1" sortedcolumn="" sortorder="Ascending">
    <Column name="LastName" displayindex="0" width="64" visible="True" />
    <Column name="FirstName" displayindex="2" width="267" visible="True" />
    <Column name="DOB" displayindex="1" width="77" visible="True" />
</DataGridView>
```

然后，当用户打开相应屏幕时，网格会完全按照他们上次离开时的状态重新创建。你可以通过一组网格方法来实现这一点，这些方法可以处理所有应用程序中的所有网格。清单 4-23 展示了如何遍历 `DataGridView` 并将其信息提取到自定义的 `GridInfo` 和 `GridColumn` 对象中，然后持久化到 XML。

**清单 4-23.** `GridInfo()` 方法

```csharp
public GridInfo(DataGridView oDataGridView)
{
    GridColumn oGridColumn;
    _oList = new List<GridColumn>();
    this.Name = oDataGridView.Name;
    if (oDataGridView.SortedColumn == null)
        this.SortedColumn = string.Empty;
    else
        this.SortedColumn = oDataGridView.SortedColumn.Name;
    if (oDataGridView.SortOrder == SortOrder.Descending)
        this.ListSortDirection = ListSortDirection.Descending;
    else
        this.ListSortDirection = ListSortDirection.Ascending;
    foreach (DataGridViewColumn oDataGridViewColumn in oDataGridView.Columns)
    {
        oGridColumn = new GridColumn();
        oGridColumn.Name = oDataGridViewColumn.Name;
        oGridColumn.DisplayIndex = oDataGridViewColumn.DisplayIndex;
        oGridColumn.Width = oDataGridViewColumn.Width;
        oGridColumn.Visible = oDataGridViewColumn.Visible;
        this.AddColumn(oGridColumn);
    }
}
```

`GridInfo` 和 `GridColumn` 对象的结构如图 4-5 所示。

**图 4-5.** `GridInfo` 和 `GridColumn` 对象

该类构造函数接收一个 `DataGridView` 作为参数，不过你可以轻松调整它以处理你选择的第三方网格。每个网格的名称、排序列和排序方向被赋值给对应的 `GridInfo` 类属性。然后，遍历列集合以检索每一列的名称、顺序位置、宽度和可见性标志。构建完此类后，可以通过清单 4-24 所示的方法将其持久化到 XML。

**清单 4-24.** `WriteToXML()` 方法

```csharp
public XmlDocument WriteToXML()
{
    XmlDocument oXmlDocument = new XmlDocument();
    XmlDeclaration oXmlDeclaration;
    XmlNode oXMLMainNode;
    XmlNode oXMLNode;
    oXmlDeclaration = oXmlDocument.CreateXmlDeclaration("1.0", "UTF-8", null);
    oXmlDocument.AppendChild(oXmlDeclaration);
    oXMLMainNode = oXmlDocument.CreateNode(XmlNodeType.Element, ...);
}
```



`"DataGridView", string.Empty);`

`oXmlDocument.AppendChild(oXMLMainNode);`

`Common.AddXmlAttribute(oXmlDocument, oXMLMainNode, "name", this.Name);`

`Common.AddXmlAttribute(oXmlDocument, oXMLMainNode, "sortedcolumn", this.SortedColumn);`

`Common.AddXmlAttribute(oXmlDocument, oXMLMainNode, "sortorder", this.ListSortDirection.ToString());`

```
foreach (GridColumn oGridColumn in this.Columns)
{
    oXMLNode = oXmlDocument.CreateNode(XmlNodeType.Element, "Column", string.Empty);
    oXMLMainNode.AppendChild(oXMLNode);
    Common.AddXmlAttribute(oXmlDocument, oXMLNode, "name", oGridColumn.Name);
    Common.AddXmlAttribute(oXmlDocument, oXMLNode, "displayindex", oGridColumn.DisplayIndex.ToString());
    Common.AddXmlAttribute(oXmlDocument, oXMLNode, "width", oGridColumn.Width.ToString());
    Common.AddXmlAttribute(oXmlDocument, oXMLNode, "visible", oGridColumn.Visible.ToString());
}
```

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 4 章 ■ 动态 WinForms

`return oXmlDocument;`

恢复网格布局只需将前述代码反向操作即可。该过程如代码清单 4-25 所示。

### 代码清单 4-25. `LoadFromXML()` 方法

```
public void LoadFromXML(XmlDocument oXmlDocument)
{
    XmlNode oXmlMainNode;
    if (oXmlDocument.ChildNodes.Count == 0)
        return;
    oXmlMainNode = oXmlDocument.ChildNodes[0];
    this.Name = oXmlMainNode.Attributes["name"].Value;
    this.SortedColumn = oXmlMainNode.Attributes["sortedcolumn"].Value;
    if (oXmlMainNode.Attributes["sortorder"].Value != string.Empty)
        this.ListSortDirection = (ListSortDirection)Enum.Parse(typeof(ListSortDirection),
            oXmlDocument.ChildNodes[0].Attributes["sortorder"].Value, true);
    else
        this.ListSortDirection = ListSortDirection.Ascending;
    foreach (XmlNode oXmlNode in oXmlDocument.ChildNodes[0].ChildNodes)
    {
        GridColumn oGridColumn = new GridColumn();
        oGridColumn.Name = oXmlNode.Attributes["name"].Value;
        oGridColumn.Visible = bool.Parse(oXmlNode.Attributes["visible"].Value);
        oGridColumn.DisplayIndex = int.Parse(oXmlNode.Attributes["displayindex"].Value);
        oGridColumn.Width = int.Parse(oXmlNode.Attributes["width"].Value);
        this.Columns.Add(oGridColumn);
    }
}
```

此处，XML 数据被写入 `GridInfo` 对象，该对象充当 XML 与网格控件之间的中间层。此对象使您能够支持图 4-6 所示的列选择界面。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 34](img/index-117_1.png)

## 第 4 章 ■ 动态 WinForms

**图 4-6.** 列选择对话框

现在，您可以让用户自定义应用程序中的任何网格。这旨在作为一种通用解决方案。您可以在 Apress 网站上的下载文件中找到其余代码。

### 数据驱动菜单

菜单具有迷宫般的层级结构，与 XML 完美对应。您可以将应用程序的菜单结构存储在 XML 中，类似于 ASP.NET 中的站点地图文件。您可能希望构建一个完全或部分数据驱动的菜单，以便为应用程序添加附加功能。假设您希望允许用户编写自己的程序集，并将此功能链接到应用程序中。该程序集可能是一个完整的子系统，需要作为菜单中的一个选项。或者，您可能希望让用户存储最近打开的文件，并将其作为菜单选项提供。以下各节将说明如何创建动态菜单。

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 4 章 ■ 动态 WinForms

#### 应用程序菜单

请查看代码清单 4-26 中的代码。此处，您正在存储菜单的整个结构。每个元素包含：

- 文本标签
- 菜单对象名称
- 指示选项是否应启用或选中的标志
- 绑定到 `Click` 事件的方法名称

#### 代码清单 4-26. XML 菜单映射

```
<MainMenu>
    <MainMenuItem Text="Accounts" Name="mnuAccounts" Enabled="true"
        Checked="false">
        <MenuItem Text="Receivable" Name="mnuReceivable" Click="Receivables"
            Enabled="true" Checked="false"/>
        <MenuItem Text="Payable" Name="mnuPayable" Click="Payables"
            Enabled="true" Checked="false">
            <MenuItem Text="Overdue Report" Name="mnuOverdueReport" Click="Overdue"
                Enabled="true" Checked="false"/>
        </MenuItem>
    </MainMenuItem>
</MainMenu>
```



```xml
<MenuItem Text="账龄分析表" Name="mnuAgingSchedule" Click="Aging" Enabled="true" Checked="false"/>
</MenuItem>
</MainMenuItem>
<MainMenuItem Text="员工" Name="mnuEmployees" Enabled="true" Checked="false">
  <MenuItem Text="人事管理" Name="mnuPersonnel" Click="PersonnelMgt" Enabled="true" Checked="false"/>
  <MenuItem Text="打印花名册" Name="mnuPrintRoster" Click="Roster" Enabled="true" Checked="false"/>
</MainMenuItem>
</MainMenu>
```

目标是生成一个如图 4-7 所示的菜单结构。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 35](img/index-119_1.png)

第 4 章 ■ 动态 Winforms

图 4-7. XML 生成的菜单结构

为实现此结果，清单 4-27 中的代码，特别是 `BuildMenuStrip()` 方法，首先创建一个 `MenuStrip` 对象，并向其中添加显示在菜单顶部的菜单选项——在本例中为“Accounts”和“Employees”。然后，针对每个菜单选项，递归调用 `BuildMenu()` 方法来构建菜单的下拉部分。

**清单 4-27.** 从 XML 生成菜单

```csharp
private void BuildMenuStrip()
{
    XmlDocument oXmlDocument = new XmlDocument();
    MenuStrip oMenuStrip = new MenuStrip();
    ToolStripMenuItem oToolStripMenuItem;

    oXmlDocument.Load(Application.StartupPath + @"\menu.xml");

    foreach (XmlNode oXmlNode in oXmlDocument.FirstChild)
    {
        oToolStripMenuItem = new ToolStripMenuItem();
        oToolStripMenuItem.Text = oXmlNode.Attributes["Text"].Value;
        oToolStripMenuItem.Name = oXmlNode.Attributes["Name"].Value;
        oToolStripMenuItem.Enabled = bool.Parse(oXmlNode.Attributes["Enabled"].Value);
        oToolStripMenuItem.Checked = bool.Parse(oXmlNode.Attributes["Checked"].Value);

        if (oXmlNode.HasChildNodes)
            BuildMenu(oXmlNode, oToolStripMenuItem);

        oMenuStrip.Items.Add(oToolStripMenuItem);
    }

    this.Controls.Add(oMenuStrip);
}

private void BuildMenu(XmlNode oXmlNode, ToolStripMenuItem oTopMenuItem)
{
    ToolStripMenuItem oToolStripMenuItem;

    foreach (XmlNode oXmlMenuNode in oXmlNode.ChildNodes)
    {
        oToolStripMenuItem = new ToolStripMenuItem();
        oToolStripMenuItem.Text = oXmlMenuNode.Attributes["Text"].Value;
        oToolStripMenuItem.Name = oXmlMenuNode.Attributes["Name"].Value;
        oToolStripMenuItem.Enabled = bool.Parse(oXmlMenuNode.Attributes["Enabled"].Value);
        oToolStripMenuItem.Checked = bool.Parse(oXmlMenuNode.Attributes["Checked"].Value);
        oToolStripMenuItem.Click += Menu_Click;
        oTopMenuItem.DropDownItems.Add(oToolStripMenuItem);

        if (oXmlMenuNode.HasChildNodes)
            BuildMenu(oXmlMenuNode, oToolStripMenuItem);
    }
}
```

总体而言，动态构建菜单相对容易。从逻辑上讲，这与本章前面介绍的构建控件层次结构没有太大区别。较难的部分是将事件方法挂接到各个菜单项上。请注意，XML 包含一个 `Click` 属性，其中包含触发此事件时要调用的方法名称。与其将 `Click` 事件分配给预定义的 `Menu_Click` 事件处理程序，不如像这样从 XML 文件中指定方法名称：

```csharp
WireEvent(oToolStripMenuItem, this, "Click", oXmlMenuNode.Attributes["Click"].Value);
```

清单 4-28 展示了如何将菜单对象连接到该方法。

[www.it-ebooks.info](http://www.it-ebooks.info)

第 4 章 ■ 动态 Winforms

**清单 4-28.** 将 Click 事件连接到方法

```csharp
private void WireEvent(ToolStripMenuItem oToolStripMenuItem,
                       Form oForm,
                       string szEventName,
                       string szMethodName)
{
    MethodInfo oMethodInfo;
    Delegate oDelegate;
    EventInfo oEventInfo = oToolStripMenuItem.GetType().GetEvent(szEventName);
    Type oType = oForm.GetType();

    oMethodInfo = oType.GetMethod(
        szMethodName,
        System.Reflection.BindingFlags.IgnoreCase |
        System.Reflection.BindingFlags.Instance |
        System.Reflection.BindingFlags.NonPublic);

    if (oMethodInfo != null)
    {
        oDelegate = Delegate.CreateDelegate(oEventInfo.EventHandlerType, oForm, oMethodInfo.Name);
        oEventInfo.AddEventHandler(oToolStripMenuItem, oDelegate);
    }
}
```



您将对象引用传递给菜单项和所有者窗体，同时传入事件名称（此处为`Click`）以及要附加的事件方法名称。然后，您可以使用`Reflection`获取菜单项的`Event`方法以及包含该事件方法的所有者窗体方法的引用。通过创建一个引用目标方法的`Delegate`对象，您可以将其分配给`Event`对象的`AddEventHandler`方法，从而将两者链接起来。事件方法的示例如下所示：

```
private void Receivables(object sender, EventArgs e)
{
    MessageBox.Show("Receivables");
}
```

只要该方法具有预期的签名——在本例中为两个参数，一个`object`和一个`EventArgs`——您就可以将其有效地用于`Click`事件。当然，不同的事件需要具有不同签名的方法。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 36](img/index-122_1.png)

## 第 4 章 ■ 动态 WinForms

#### 最近使用的文件菜单

另一种常见且简单得多的菜单实践是最近使用的文件菜单。在此，用户最近打开的文件存储在注册表中，如图 4-8 所示。

![图 4-8\. 显示最近打开文件的注册表](img/index-122_1.png)

提取这些文件需要使用`System.Diagnostics`命名空间中的`RegistryKey`类访问注册表。清单 4-22 所示的代码向`File`菜单添加了一个分隔符菜单项；最近打开的文件名称随后被添加。

**清单 4-29\. 访问最近使用的文件**

```
private void LoadFromRegistry()
{
    MenuStrip oMenuStrip = new MenuStrip();
    ToolStripMenuItem oToolStripMainMenuItem;
    ToolStripMenuItem oToolStripMenuItem;
    RegistryKey oRegistryKey =
        Registry.CurrentUser.OpenSubKey("Software\\My Application", true);
    oToolStripMainMenuItem = new ToolStripMenuItem();
    oToolStripMainMenuItem.Text = "Last Used Files";
    oMenuStrip.Items.Add(oToolStripMainMenuItem);
    foreach (string szValue in oRegistryKey.GetValueNames())
    {
        oToolStripMenuItem = new ToolStripMenuItem();
        oToolStripMenuItem.Text = oRegistryKey.GetValue(szValue).ToString();
        oToolStripMainMenuItem.DropDownItems.Add(oToolStripMenuItem);
    }
    this.Controls.Add(oMenuStrip);
}
```

结果如图 4-9 所示。

![图 4-9\. 动态生成的菜单](img/index-123_1.png)

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 4 章 ■ 动态 WinForms

### 创建条件筛选界面

报表条件筛选界面是数据驱动开发的主要候选对象，因为其回报相当可观。无论您有多少报表，都可以通过一个条件收集窗体为它们提供筛选条件。在任何桌面或 Web 应用程序中，条件筛选界面通常需要的控件包括：文本/数字输入框、日期控件、复选框、列表框和组合框。

单选按钮并非必需，因为组合框同样可以很好地处理这些选择。当您使用数据驱动编程技术时，单选按钮也更难处理，因为它们需要在所有者对象内进行分组，并相对于彼此定位。此外，单选按钮的一般规则是，当涉及超过六个选项时，应停止使用它们。之后，就该使用组合框了。

使用本节中描述的类，您只需几行代码即可为报表动态创建 WinForms 界面。同样，您也可以使用几行代码提取用户的选择。

### 动态条件控件

由于条件筛选界面重复使用相同的控件，并且以相对相同的方式使用它们，因此可以构建一个库，通过几个简单的方法调用为您动态创建它们。在本节中，您将学习如何动态创建列表框控件，用数据填充它，并提取用户所做的选择。其他类型控件的方法非常相似；您可以在下载文件中找到相关代码。



假设你希望用户能够从列表框中选择任意数量的部门，或者一个都不选。你可以通过以下两行代码来简化界面的创建：

```
oDT = GetDepartments();
ShowListBox(Criteria.Department, oDT, "DictionaryID",
"Description", 20, 420, 125, 25, "Department:");
```

要实现这一功能，你必须创建一个报表条件表单——并且该表单应是你显示所有报表条件时所需的唯一表单。你只需要为那些条件非常特殊，或者以特定方式相互交互的报表创建定制表单。如果为应用程序中的每个报表都使用不同的条件表单，那将是一场维护噩梦。

在这个新表单中，你需要声明一个具有表单级作用域的 `ArrayList`：

```
ArrayList aControlList = new ArrayList();
```

这个 `ArrayList` 的目的是管理那些将被动态实例化的各种控件。

然后，你需要一个类来维护创建列表框显示所需的控件集合。这些控件包括一个 `CheckedListBox` 控件、一个用于在其上方显示标题的 `Label` 控件，以及一个位于其下方、允许用户清除所选内容的 `Button` 控件。显示效果类似于图 4-10 所示的屏幕截图。

![Image 38](img/index-125_1.png)

## 第 4 章 ■ 动态 Winforms

**图 4-10.** CheckedListBox 筛选器

维护这三控件分组的类如代码清单 4-30 所示。由于每组控件都包含多个元素——例如文本框和标签、组合框和标签等——通过将相关组件对象的引用存储在专为容纳每组控件而设计的类中，可以更轻松地管理它们。每个控件都有一个标签和一个索引，因此你可以将这些属性存储在一个 `ControlManager` 基类中，各个具体的控件类都继承自该类。

**代码清单 4-30.** `ControlManager` 和 `ListBoxManager` 类

```
abstract class ControlManager
{
    private Criteria iIndex;
    private Label oLabelControl;

    public Criteria Index
    {
        get { return iIndex; }
        set { iIndex = value; }
    }

    public Label LabelControl
    {
        get { return oLabelControl; }
        set { oLabelControl = value; }
    }
}

class ListBoxManager : ControlManager
{
    private CheckedListBox oListBoxControl;
    private Button oButtonControl;

    public CheckedListBox ListBoxControl
    {
        get { return oListBoxControl; }
        set { oListBoxControl = value; }
    }

    public Button ButtonControl
    {
        get { return oButtonControl; }
        set { oButtonControl = value; }
    }
}
```

你需要将 `Criteria` 枚举与数据源信息、列表框的尺寸以及标题一起传递给 `ShowListBox()` 方法（代码清单 4-31）。`ShowListBox()` 会实例化一个 `ListBoxManager` 类型的对象，该对象接收 `Label`、`CheckedListBox` 和 `Button` 类型的实例化对象。这些控件被添加到 `ListBoxManager` 对象的属性中，而这些对象随后又被添加到包含所有不同条件集合的 `ArrayList` 对象中，从而允许对它们进行表单级的管理。

**代码清单 4-31.** `ShowListBox()` 方法

```
private void ShowListBox(Criteria iIndex,
                         DataTable oDT,
                         string szID,
                         string szDescription,
                         int iLeft,
                         int iTop,
                         int iWidth,
                         int iHeight,
                         string szCaption)
{
    ListBoxManager oListBoxManager = new ListBoxManager();
    oListBoxManager.Index = iIndex;
    oListBoxManager.LabelControl = AddDynamicLabel(iIndex, iLeft, iTop, szCaption);
    iTop = oListBoxManager.LabelControl.Top +
           oListBoxManager.LabelControl.Height + 5;
    oListBoxManager.ListBoxControl =
        AddDynamicListBox(iIndex, iLeft, iTop, iWidth, iHeight);
    iTop = oListBoxManager.ListBoxControl.Top +
           oListBoxManager.ListBoxControl.Height + 5;
    oListBoxManager.ButtonControl =
        AddDynamicListBoxButton(iIndex, iLeft, iTop, iWidth, 23, szCaption);
    LoadCheckedListBox(oListBoxManager.ListBoxControl,
                       oDT, "DictionaryID", "Description", false);
    aControlList.Add(oListBoxManager);
}
```



`LoadCheckedListBox()`方法将数据填充到`ListBox`的`Items`集合中。该代码位于本书的源文件中。

`AddDynamicLabel()`方法（清单 4-32）实例化一个`Label`对象，并通过`Point`对象为其分配位置。`AutoSize`属性被设置为`true`，以便控件将其宽度调整为显示其包含文本所需的大小。然后，这个新的`Label`对象被添加到所有者窗体的`Controls`集合中。当您使用可视化设计器在窗体上显示`Label`控件时，IDE 生成的代码与您在此处看到的非常相似。

**清单 4-32. `AddDynamicLabel()`方法**

```csharp
private Label AddDynamicLabel(Criteria iIndex,
                              int iLeft,
                              int iTop,
                              string szCaption)
{
    Label oLabel = new Label();
    oLabel.AutoSize = true;
    oLabel.Name = "Label" + iIndex.ToString();
    oLabel.Location = new Point(iLeft, iTop);
    oLabel.Text = szCaption;
    this.Controls.Add(oLabel);
    return oLabel;
}
```

`CheckedListBox`控件的显示方式类似，如清单 4-33 所示的`AddDynamicListBox()`方法所示。除了控件对象的类型不同之外，这里唯一的主要区别是通过`Size`对象显式设置了大小。

**清单 4-33. `AddDynamicListBox()`方法**

```csharp
private CheckedListBox AddDynamicListBox(Criteria iIndex,
                                         int iLeft,
                                         int iTop,
                                         int iWidth,
                                         int iHeight)
{
    CheckedListBox oCheckedListBox;
    oCheckedListBox = new CheckedListBox();
    oCheckedListBox.Name = "ListBox" + iIndex.ToString();
    oCheckedListBox.Size = new Size(iWidth, iHeight);
    oCheckedListBox.Location = new Point(iLeft, iTop);
    this.Controls.Add(oCheckedListBox);
    return oCheckedListBox;
}
```

您创建和显示`Button`控件的方式与`Label`和`CheckedListBox`类似，如清单 4-34 所示。`Button`控件会触发一个事件——即，当它被点击时，它必须清除与其关联的列表框中的选择。您可以使用`System.EventHandler()`方法来实现这一点，就像 IDE 生成的代码中那样。

**清单 4-34. `AddDynamicListBoxButton()`方法**

```csharp
private Button AddDynamicListBoxButton(Criteria iIndex,
                                       int iLeft,
                                       int iTop,
                                       int iWidth,
                                       int iHeight,
                                       string szCaption)
{
    Button oButton;
    oButton = new Button();
    oButton.Name = "ListBoxButton" + iIndex.ToString();
    oButton.Size = new Size(iWidth, iHeight);
    oButton.Location = new Point(iLeft, iTop);
    oButton.Text = "Clear Selected " + szCaption;
    oButton.Click += new System.EventHandler(this.Button_Click);
    this.Controls.Add(oButton);
    return oButton;
}
```

这个事件处理程序（如清单 4-35 所示）需要识别哪个按钮被点击了。它通过遍历`aControlList`的`ArrayList`对象，直到找到`ListBoxManager`类型的条目来实现这一点。当找到时，它会提取与之关联的按钮的引用，并确定该按钮是否是被点击的按钮。如果是，那么您就找到了正确的`CheckedListBox`，可以引用此对象并清除选择。

**清单 4-35. 按钮事件处理程序**

```csharp
private void Button_Click(object sender, System.EventArgs e)
{
    ListBoxManager oListBoxManager = null;
    CheckedListBox oListbox;
    int iIndex;

    foreach(object oItem in aControlList)
    {
        if (oItem is ListBoxManager)
        {
            oListBoxManager = ((ListBoxManager) oItem);
            if (oListBoxManager.ButtonControl == sender)
                break;
        }
    }

    oListbox = oListBoxManager.ListBoxControl;
    for(iIndex = 0; iIndex <= oListbox.Items.Count - 1; iIndex++)
        oListbox.SetItemChecked(iIndex, false);
}
```

### 级联提示

级联提示是指一个控件过滤另一个控件中的数据。例如，您可能有一个填充了部门的下拉框，旁边是一个填充了在这些部门工作的员工姓名的列表框。当您在下拉框中选择一个部门时，列表框会刷新为该部门的员工。要在数据驱动控件的框架中实现这一点，请参考第 115 页。



# 第 4 章 ■ 动态 WinForms

检查完毕后，使用通用 `ComboBox` 控件的 `SelectedIndexChanged()` 事件处理程序。相关代码如下所示：

```
ComboBoxManager oComboBoxManager = null;

ListBoxManager oListBoxManager = null;

ComboBox oComboBox;

ListBox oListBox;

DataTable oDT;

ListItem oListItem;

string szData = string.Empty;

//遍历每个控件集

foreach(object oSourceItem in aControlList)

{

    //如果找到组合框，让我们检查一下
    //它是否真的是我们想要的那个

    if (oSourceItem is ComboBoxManager)

    {

        //转换为 ComboBoxManager

        oComboBoxManager = ((ComboBoxManager) oSourceItem);

        //这是您想要的组合框集合吗？

        if (oComboBoxManager.Index == Criteria.Department)

        {

            //如果是，则提取组合框控件

            oComboBox = ((ComboBox) oComboBoxManager.ComboBoxControl);

            //获取 ListItem 对象...

            oListItem = ((ListItem) oComboBox.SelectedItem);

            //...并检索部门的唯一键

            szData = oListItem.Value;

            //再次遍历控件集

            foreach(object oTargetItem in aControlList)

            {

                //如果这是一个列表框集合

                if (oTargetItem is ListBoxManager)

                {

                    //转换为 ListBoxManager

                    oListBoxManager = ((ListBoxManager) oTargetItem);

                    //这是您想要的列表框集合吗？

                    if (oListBoxManager.Index == Criteria.Employee)

                    {

                        //如果是，则提取列表框控件并使用
                        //属于所选部门的员工填充它

                        oListBox = ((ListBox) oListBoxManager.ListBoxControl);

                        oDT = GetDeptEmployees(szData);

                        LoadCheckedListBox(oListBoxManager.ListBoxControl, oDT,

                        "DictionaryID", "Description", false);

                        break;

                    }

                }

            }

            break;

        }

    }

}
```

## 提取用户选择

用户做出选择后，您需要提取所选信息并将其传递给数据源。由于所有控件都通过类进行管理，您可以使用一个函数调用轻松且通用地完成此操作。就像列表框用两行代码显示一样，每个选定的值也可以用一行代码检索。例如：

```
string szDepartments = GetCriteria(Criteria.Department);
```

为 `szDepartments` 变量分配一个如下所示的值：`"(12,45,23)"`。这是一个逗号分隔的字符串，可用于 SQL `IN` 子句，以限制从数据库中提取的部门。`GetCriteria()` 方法的部分内容显示在清单 4-36 中。本节展示了如何处理 `ListBoxManager`。检查 `ArrayList` 中的每个元素的类类型，然后将其转换为该类型。如果标识其关联控件的 `Index` 属性与传递给它的枚举值匹配，那么您将以适合该控件的方式提取所选数据。

所有其他控件集合类型的处理方式类似。

**清单 4-36.** `GetCriteria()` 方法

```
ListBoxManager oListBoxManager = null;

CheckedListBox oListBox = null;

string szData = string.Empty;

foreach(object oItem in aControlList)

{

    if (oItem is ListBoxManager)

    {

        oListBoxManager = ((ListBoxManager) oItem);

        if (oListBoxManager.Index == iIndex)

        {

            oListBoxManager = ((ListBoxManager) oItem);

            oListBox = ((CheckedListBox) oListBoxManager.ListBoxControl);

            szData = ParseIt(oListBox, false, 0, true);

            break;

        }

    }

    ...

}

return szData;
```

适用于 `ListBox` 控件的选择提取方法是 `ParseIt()` 方法，如清单 4-37 所示。此方法接收一个 `CheckedListBox` 控件和一个 `Boolean` 值，指示是否应在每个项目周围加上引号，返回哪一列——0（ID）或 1（描述），以及另一个 `Boolean` 值，指示是返回所有项目还是仅返回选中的项目。

**清单 4-37.** `ParseIt()` 方法

```
public static string ParseIt(CheckedListBox oList,

    bool bQuotes, int sCol, bool bCheckedOnly)

{

    string szResult = String.Empty;

    string szQuotes = String.Empty;

    string szData = String.Empty;

    System.Text.StringBuilder oResult = new System.Text.StringBuilder();

    //是否使用引号

    szQuotes = (bQuotes) ? "'" : String.Empty;

    //计数所有项目或仅计数选中的项目

    IList oListItems = (bCheckedOnly) ?

        (IList)oList.CheckedItems : (IList)oList.Items;

    foreach (object oItem in oListItems)

    {

        ListItem oCheckBoxItem = oItem as ListItem;

        if (oCheckBoxItem != null)

        {

            //根据所选列，提取请求的属性

            switch (sCol)

            {

                case 0:

                    szData = oCheckBoxItem.Value;

                    break;

                case 1:

                    szData = oCheckBoxItem.Text;

                    break;

                case 2:

                    szData = oCheckBoxItem.OtherText;

                    break;

            }

            if (oResult.Length > 0)

                oResult.Append(",");

            oResult.AppendFormat("{0}{1}{2}", szQuotes, szData, szQuotes);

        }

    }

    szResult = (oResult.Length == 0) ? oResult.ToString() :

        string.Format("({0})", oResult.ToString());

    return szResult;

}
```

为了使 `ParseIt()` 方法能够处理 `ListBox` 控件（而非 `CheckedListBox` 控件），您可以对其进行重载，以便第一个参数接收一个 `ListBox` 类型的对象，并且在遍历所选选项时，引用 `SelectedItems` 集合而不是 `CheckedItems` 集合。这是唯一的区别。

从控件中提取数据后，您可以将其传递给存储过程。但这里有一个陷阱。SQL Server、Sybase 和 Oracle 等数据库的存储过程不允许您将参数传递给 `IN` 子句，如清单 4-38 所示。

**清单 4-38.** 向 `IN` 子句传递参数无效

```
DECLARE @Data Varchar(1000)

SET @Data = '1,2'

SELECT * FROM Employees WHERE EmployeeID IN @Data
```

因此，您需要使用 SQL Server 函数来解析数据。尽可能避免使用动态 SQL；它速度慢，而且只会带来问题。在 SQL Server 中处理这种情况的方法如清单 4-39 所示。

**清单 4-39.** 用于解析为虚拟表的 SQL Server 函数

```
DECLARE @Data Varchar(1000)

SET @Data = '1,2'

SELECT *

FROM Employees

WHERE EmployeeID IN

    (SELECT data

    FROM dbo.fnc_NumericCodes(@Data, ','))
```

函数 `fnc_NumericCodes` 返回一个虚拟表，其中包含从传递给它的分隔字符串中解析出的值。您可以通过执行清单 4-40 中的代码来查看这一点。

**清单 4-40.** 提取虚拟表

```
DECLARE @Data Varchar(1000)

SET @Data = '1,2'

SELECT data

FROM dbo.fnc_NumericCodes(@Data, ',')
```

这将产生如图 4-11 所示的结果集。

**图 4-11.** `fnc_NumericCodes` 结果集

`IN` 子句对此结果集执行子查询，该子查询返回 `Employee` 表中匹配的行。此存储过程的代码如清单 4-41 所示。

**清单 4-41.** `fnc_NumericCodes` 函数

```
CREATE FUNCTION dbo.fnc_NumericCodes

(

    @Items varchar(4000),

    @Delimiter varchar(1)

)

RETURNS @DataTable TABLE (data int) AS

BEGIN

    DECLARE @Pos int

    DECLARE @DataPos int

    DECLARE @DataLen smallint

    DECLARE @Temp varchar(4000)

    DECLARE @DataRemain varchar(4000)

    DECLARE @OneItem varchar(4000)

    SET @DataPos = 1

    SET @DataRemain = ''

    WHILE @DataPos <= DATALENGTH(@Items) / 2

    BEGIN

        SET @DataLen = 4000 - DATALENGTH(@DataRemain) / 2

        SET @Temp = @DataRemain + SUBSTRING(@Items, @DataPos, @DataLen)

        SET @DataPos = @DataPos + @DataLen

        SET @Pos = CHARINDEX(@Delimiter, @Temp)

        WHILE @Pos > 0

        BEGIN

            SET @OneItem = LTRIM(RTRIM(LEFT(@Temp, @Pos - 1)))

            INSERT @DataTable (data) VALUES(@OneItem)

            SET @Temp = SUBSTRING(@Temp, @Pos + 1, LEN(@Temp))

            SET @Pos = CHARINDEX(@Delimiter, @Temp)

        END

        SET @DataRemain = @Temp

    END

    IF LEN(@Items) = 1

        SET @DataRemain = @Items

    INSERT @DataTable(data) VALUES (LTRIM(RTRIM(@DataRemain)))

    RETURN

END
```



# 排版后的内容

`fnc_NumericCodes`是一个表值函数，它接收一个由分隔符分隔的值字符串和一个分隔符字符（通常是逗号）。通过遍历该字符串，它会分解出每个不同的值并将其插入到一个表变量中。正如函数名所示，它只返回数值，因为表变量定义了一个名为`data`的`int`类型列。你可能还想对字符串值列表执行`IN`搜索。此代码非常相似，并包含在本书的下载代码中。

你可以通过使用`CHARINDEX`（或在 Oracle 中使用`INSTR`）来实现与`IN`子句相同的结果。两个示例均如清单 4-42 所示。

**清单 4-42. 使用`CHARINDEX`和`INSTR`**

```sql
'SQL Server
DECLARE @Data varchar(1000)
SET @Data = ',1,2,3,'
SELECT EmployeeID
FROM Employees
WHERE CHARINDEX(',' + CONVERT(varchar(10), EmployeeID)
+ ',', @Data) <> 0

'Oracle
SELECT EmployeeID
FROM Employees
WHERE INSTR(',1,2,3,',','||EmployeeID||',') <> 0
```

每个 SQL 语句都会返回与指定列值匹配的行。由于这些方法使用字符串值并将数值表数据转换为字符串以执行匹配，因此它们不如在临时表中对数值列进行子查询高效。请测试这两种方法，看看哪种最适合你。

## 总结

在本章中，你深入了解了数据驱动开发的核心。你学习了如何动态实例化对象以在窗体上显示，以及如何将这些对象连接到事件。然后，你回顾了一些实际示例，展示了如何使用数据驱动技术来持久化和重新加载筛选器及网格设置，以及如何创建菜单。接下来，你将看到如何将这些相同的技术应用于 ASP.NET Web 应用程序。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 40](img/index-137_1.png)

# 第 5 章 动态 ASP.NET

以编程方式在运行时生成 Web 界面与在 WinForms 中生成界面类似。控件要么通过可视化方式绘制在网页上，要么直接绘制在 HTML 中。代码隐藏文件或内联代码实例化控件，并将结果输出到网页。Web 是一个天然的数据驱动环境，因为 Web 应用程序的一切设计都是为了生成数据驱动的 HTML。本质上，这就是网页的本质。自经典 ASP 在十多年前引入以来，Web 开发技术的所有进步都只是更好地促进了 HTML 和 JavaScript 的创建。

在本章中，你将研究数据驱动的 Web 应用程序。你将学习动态控件实例化、如何使用用户控件以及动态 HTML。最后，你将看到一些实际示例，展示如何在生产应用程序中使用这些技术。

## 实例化 Web 控件

在设计时布局网页时，控件及其所有设置都存储在 ASP.NET 的 ASPX 文件中。ASPX 文件大致相当于 WinForms 设计器文件的 Web 版本。主要区别在于，网页将控件定义为一系列 ASP.NET 标签，这些标签会转换为实例化对象的源代码。而 WinForms 应用程序则直接存储生成的源代码。

假设你设计了如图 5-1 所示的网页。

**图 5-1. 基本网页**

[www.it-ebooks.info](http://www.it-ebooks.info)

**第 5 章 动态 ASP.NET**

ASPX 文件如清单 5-1 所示。

**清单 5-1. ASPX 文件**

```html
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Untitled Page</title>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <table>
                <tr>
                    <td>
                        <asp:Label ID="lblGender" runat="server"
                            Text="What is your gender?"></asp:Label></td>
                </tr>
                <tr>
                    <td>
                        <asp:RadioButton ID="rbMale" runat="server"
                            GroupName="Gender" Text="Male" /></td>
                </tr>
                <tr>
                    <td>
                        <asp:RadioButton ID="rbFemale" runat="server"
                            GroupName="Gender" Text="Female" /></td>
                </tr>
            </table>
        </div>
    </form>
</body>
</html>
```



当你请求网页时，这个 ASPX 源文件会被转换为一个 .NET 代码文件（`*.cs` 或 `*.vb`），并存储在 `C:\WINDOWS\Microsoft.NET\Framework\<version>\Temporary ASP.NET Files\<AppName>` 下的临时子目录中。清单 5-2 展示了此运行时生成的代码示例。

**清单 5-2.** 从 ASPX 源创建的 .NET 代码文件

```
[System.Diagnostics.DebuggerNonUserCodeAttribute()]
private global::System.Web.UI.WebControls.Label @__BuildControllblGender()
{
    global::System.Web.UI.WebControls.Label @__ctrl;
    #line 16 "C:\Inetpub\wwwroot\Chapter5\Default.aspx"
    @__ctrl = new global::System.Web.UI.WebControls.Label();
    #line default
    #line hidden
    this.lblGender = @__ctrl;
    @__ctrl.ApplyStyleSheetSkin(this);
    #line 16 "C:\Inetpub\wwwroot\Chapter5\Default.aspx"
    @__ctrl.ID = "lblGender";
    #line default
    #line hidden
    #line 16 "C:\Inetpub\wwwroot\Chapter5\Default.aspx"
    @__ctrl.Text = "What is your gender?";
    #line default
    #line hidden
    return @__ctrl;
}

[System.Diagnostics.DebuggerNonUserCodeAttribute()]
private global::System.Web.UI.WebControls.RadioButton @__BuildControlrbMale()
{
    global::System.Web.UI.WebControls.RadioButton @__ctrl;
    #line 20 "C:\Inetpub\wwwroot\Chapter5\Default.aspx"
    @__ctrl = new global::System.Web.UI.WebControls.RadioButton();
    #line default
    #line hidden
    this.rbMale = @__ctrl;
    @__ctrl.ApplyStyleSheetSkin(this);
    #line 20 "C:\Inetpub\wwwroot\Chapter5\Default.aspx"
    @__ctrl.ID = "rbMale";
    #line default
    #line hidden
    #line 20 "C:\Inetpub\wwwroot\Chapter5\Default.aspx"
    @__ctrl.GroupName = "Gender";
    #line default
    #line hidden
    #line 20 "C:\Inetpub\wwwroot\Chapter5\Default.aspx"
    @__ctrl.Text = "Male";
    #line default
    #line hidden
    return @__ctrl;
}
```

如你所见，这段代码相当冗长。此示例展示了 `Label` 和 `RadioButton` 的定义。`#line` 指令允许 .NET 指示标记中发现的错误所在的行号，而不是你通常看不到的生成代码。显然，这在发生错误时能为你提供更有用的反馈。当你在运行时实例化 Web 控件时，本质上做的正是 .NET 对标记所做的事情。需要理解的关键点是，.NET 执行的标记控件实例化发生在页面生命周期的不同时间点，与源代码中实例化的控件不同。类似地，ViewState 引入的时机也不同。当 .NET 从标记创建控件时，它们会以标记中定义的原始格式被创建。只有在那之后，ViewState 设置才会被应用。因此，动态创建的控件必须在 ViewState 应用之前实例化，以便它们的状态在回发之间保持不变。

> **注意** ViewState 仅负责维护控件的状态——而不是控件树本身。这是作为开发者的你的责任。如果你的动态控件在回发之间没有出现，那不是 ViewState 的错。在回发时，必须重新创建控件树。只有在那之后，ViewState 才能被应用。逻辑上讲，状态无法恢复到尚不存在的控件上。

如果你在 `Page_Load` 中调用运行时实例化例程，你就错过了应用 ViewState 的机会窗口。使用数据驱动 Web 控件时遇到的大多数问题都是因为没有记住这一点。因此，Web 控件应该每次都在 `Page_Init` 或 `Page_PreInit` 方法中实例化，并且每次回发后都必须再次实例化。然后，属性和设置必须在 `Page_Load` 中应用。这是应用 ViewState 的数据驱动等价方式。

你需要向表单添加一个 `PlaceHolder` 控件。然后，所有实例化的控件都会被添加到 `PlaceHolder` 的 `Controls` 集合中。直接将控件添加到 `Page` 对象的控件集合中会得到如下错误：

```
this.Controls.Add(oTextBox);
```

> 类型为“TextBox”的控件“txtLastName”必须放在带有 runat=server 的表单标签内。

请注意清单 5-3 中的代码。

**清单 5-3.** 动态 TextBox 控件

```
public partial class _Default : System.Web.UI.Page
{
    TextBox oTextBox = new TextBox();

    protected void Page_Init(object sender, EventArgs e)
    {
        oTextBox.ID = "txtLastName";
        oTextBox.Text = "Smith";
        this.PlaceHolder1.Controls.Add(oTextBox);
    }
}
```

这里声明了一个 `TextBox` 类型的页面级变量。该控件在 `Page_Init` 中实例化，被赋予一个默认值，并添加到 `PlaceHolder` 的 `Controls` 集合中。结果如图 5-2 所示的网页。如果你想设置一个在回发之间持久存在的默认值，你需要在 `Page_Load` 事件中执行此操作，如下所示：

```
protected void Page_Load(object sender, EventArgs e)
{
    oTextBox.Text = "Smith";
}
```

**图 5-2.** 动态实例化的 TextBox

## 理解页面生命周期

在你能够理解动态和静态控件如何在 `Page` 对象的框架内工作之前，你必须首先理解网页的生命周期。当用户回发网页时，他们通常通过按钮或链接对象进行操作。该对象可能附加了 JavaScript 代码，其中可能包含一些验证例程。除非回发的数据是有效的，否则尝试进行昂贵的整页回发是没有意义的。然后，一系列回发事件被触发，其中大部分你无需担心。以下列表包含了这一系列回发事件：

- **PreInit**：如果你愿意，可以在 `PreInit` 方法中实例化用户控件。你也可以设置静态控件的属性。然而，这仅适用于没有母版页的页面。如果有母版页，静态控件在此阶段不可用。原因是内容页面中的所有控件都位于母版页的 `ContentPlaceholder` 内。当母版页与内容页面合并时，除了 `Init` 和 `Unload` 之外的所有事件都是从最外层控件触发到最内层控件。因此，内容页面中的 `PreInit` 事件首先触发。用户控件，以及扩展而言，母版页（其本身被视为一个用户控件），没有 `PreInit` 事件。因此，在 `Page_PreInit` 事件中，母版页和任何用户控件都尚未实例化，只有内容页面内的控件被设置为其默认值。通常，你最好在 `Init` 事件中实例化你的动态控件。但你必须使用 `PreInit` 来分配主题和外观。

- **Init**：此时，每个控件都已被实例化。每个控件都有自己的 `Init` 事件，该事件也会触发。这是（或者 `Load` 事件）设置控件属性的地方。

- **InitComplete**：此时，控件已实例化，但它们的属性尚未从 ViewState 中填充。

- **PreLoad**

- **Load**

- **LoadComplete**：在这里，你可以执行需要 `Page` 对象上的所有控件都已实例化并初始化（无论是通过你还是通过 ViewState）的代码。

- **PreRender**

- **PreRenderComplete**

- **Unload**

当页面回发到服务器时，它开始其重生的过程。首先，`Page` 对象被实例化；与其一起定义的控件也被实例化。完成此操作后，控件的属性从 ViewState 初始化，以重置它们在回发之前所拥有的值和属性。接下来，回发数据被恢复。此时 `Page_Init` 方法触发。接下来，`Page_Load` 事件触发。完成后，网页被渲染——`PreRender` 事件触发——页面被返回给 Web 客户端。



理解`Page`生命周期非常重要，因为事件的顺序直接影响你使用动态控件的能力。首先，需要理解动态控件不会在回发之间持久化，必须在每次页面回发时重新创建。这意味着实例化这些控件的例程不能放在`if (!Page.IsPostback)`结构中。

清单 5-4 中的代码展示了一个包含一个`Button`控件的页面的事件触发顺序。

## 清单 5-4. 页面与控件事件

```csharp
public partial class _Default : System.Web.UI.Page
{
    protected void Page_PreLoad(object sender, EventArgs e)
    {
        Response.Write("Fire Page_PreLoad" + "<BR>");
    }

    protected void Page_Load(object sender, EventArgs e)
    {
        Response.Write("Fire Page_Load" + "<BR>");
    }

    protected void Page_LoadComplete(object sender, EventArgs e)
    {
        Response.Write("Fire Page_LoadComplete" + "<BR>");
    }

    protected void Page_PreInit(object sender, EventArgs e)
    {
        Response.Write("Fire Page_PreInit" + "<BR>");
        Button1.Init += new EventHandler(this.Button1_Init);
        Button1.Load += new EventHandler(this.Button1_Load);
        Button1.PreRender += new EventHandler(this.Button1_PreRender);
        Button1.Unload += new EventHandler(this.Button1_Unload);
    }

    protected void Page_Init(object sender, EventArgs e)
    {
        Response.Write("Fire Page_Init" + "<BR>");
    }

    protected void Page_InitComplete(object sender, EventArgs e)
    {
        Response.Write("Fire Page_InitComplete" + "<BR>");
    }

    protected void Page_PreRender(object sender, EventArgs e)
    {
        Response.Write("Fire Page_PreRender" + "<BR>");
    }

    protected void Page_PreRenderComplete(object sender, EventArgs e)
    {
        Response.Write("Fire Page_PreRenderComplete" + "<BR>");
    }

    protected void Page_Unload(object sender, EventArgs e)
    {
        // 在所有其他事件之后最后触发；
    }

    protected void Button1_Unload(object sender, EventArgs e)
    {
        // 在除 Page_Unload 之外的所有其他事件之后触发；
    }

    protected void Button1_Load(object sender, EventArgs e)
    {
        Response.Write("Fire Button1_Load" + "<BR>");
    }

    protected void Button1_Init(object sender, EventArgs e)
    {
        Response.Write("Fire Button1_Init" + "<BR>");
    }

    protected void Button1_PreRender(object sender, EventArgs e)
    {
        Response.Write("Fire Button1_PreRender" + "<BR>");
    }

    protected void Button1_Click(object sender, EventArgs e)
    {
        Response.Write("Fire Button1_Click" + "<BR>");
    }
}
```

当这段代码执行时，你会看到如图 5-3 所示的网页。`Unload`事件无法向页面写入内容，因为此时使用`Response.Write`已经太迟了。这些是事件序列中最后触发的事件。

![Image 42](img/index-145_1.png)

**图 5-3.** 页面与静态控件事件的触发

如果静态按钮控件像清单 5-5 那样被动态实例化，你会得到与图 5-4 相同的结果。所有控件同时存在，并且事件以相同的顺序触发。

![Image 43](img/index-146_1.png)

**图 5-4.** 页面与动态实例化控件事件的触发

## 清单 5-5. 连接事件处理程序

```csharp
protected void Page_Init(object sender, EventArgs e)
{
    Response.Write("Fire Page_PreInit" + "<BR>");
    Button oButton = new Button();
    oButton.Text = "Button";
    oButton.Init += new EventHandler(this.Button1_Init);
    oButton.Load += new EventHandler(this.Button1_Load);
    oButton.PreRender += new EventHandler(this.Button1_PreRender);
    oButton.Unload += new EventHandler(this.Button1_Unload);
    PlaceHolder1.Controls.Add(oButton);
}
```

## 使用 HTML 表格

HTML 表格是一种在页面上定位控件的流行方式，尽管许多开发者更倾向于使用 CSS。



实现这一目标的最佳方式。在数据驱动的应用程序中，你仍然拥有这个选项。`HtmlTable` 对象封装了这种结构，并管理其列、行、单元格和其他设置。在图 5-5 所示的网页中，用户会看到一个调查问卷，他们可以通过点击单选按钮来选择问题的答案。这些问题以 XML 格式存储，如清单 5-6 所示。

**图 5-5.** 调查表单

[www.it-ebooks.info](http://www.it-ebooks.info)

**第 5 章 ■ 动态 ASP.NET**

**清单 5-6.** 基于 XML 的用户界面

```
<Survey ID="3">
  <Question group="Gender" text="What is your gender?">
    <Answer ID="1" text="Male"/>
    <Answer ID="2" text="Female"/>
  </Question>
  <Question group="Age" text="What is your age?">
    <Answer ID="1" text="21-30"/>
    <Answer ID="2" text="31-40"/>
    <Answer ID="3" text="41-50"/>
    <Answer ID="4" text="51-60"/>
    <Answer ID="5" text="61-70"/>
  </Question>
  <Question group="Party" text="What is your political party?">
    <Answer ID="1" text="Democrat"/>
    <Answer ID="2" text="Republican"/>
    <Answer ID="3" text="Independent"/>
  </Question>
  <Question group="Beer" text="What is your favorite beer?">
    <Answer ID="1" text="Budweiser"/>
    <Answer ID="2" text="Miller"/>
    <Answer ID="3" text="Becks"/>
    <Answer ID="4" text="Heineken"/>
  </Question>
</Survey>
```

## 绝对定位与静态定位

本章中的部分代码使用了绝对定位。这对开发者来说可能是一个有争议的话题，因为很多人有充分理由讨厌绝对定位。绝对定位是指为控件设置特定的坐标，使其放置在网页上的特定位置。这种技术的缺点在于，当用户在浏览器中更改字体大小时。假设你将一个控件的顶部设置为 `100px`。它总是出现在距离顶部 `100px` 的位置。如果你在其上方放置一个控件，第一个控件仍然保持在距离顶部 `100px` 的位置。它可能会被你刚刚添加的控件覆盖，也可能最终覆盖其他内容。如果使用绝对定位，控件将不再对齐。一些开发者使用绝对定位的 `div` 标签，以便图形设计专业人员稍后进行调整。

调查管理员可以通过用户界面或直接编辑 XML 来轻松修改此代码。清单 5-7 中显示的代码读取此 XML 并从中创建一个网络调查。为了恰当地定位问题和答案，你使用了一个 HTML 表格。每个问题和答案都位于各自的行中。当实例化一个 `HtmlTableRow` 时，也会实例化一个 `HtmlTableCell`。然后，问题 `Label` 和答案 `RadioButton` 被分配到该单元格中。

[www.it-ebooks.info](http://www.it-ebooks.info)

**第 5 章 ■ 动态 ASP.NET**

**清单 5-7.** 动态调查

```
protected void BuildSurvey()
{
    XmlDocument oXmlDocument = new XmlDocument();
    XmlNode oQuestionNode;
    HtmlTable oHtmlTable = new HtmlTable();
    HtmlTableRow oHtmlTableRow;
    HtmlTableCell oHtmlTableCell;
    Label oLabel;
    RadioButton oRadioButton;
    string szGroup;

    oXmlDocument.Load(MapPath("survey.xml"));
    oQuestionNode = oXmlDocument.ChildNodes[0];

    foreach (XmlNode oXmlNode in oQuestionNode.ChildNodes)
    {
        szGroup = oXmlNode.Attributes["group"].Value;
        oHtmlTableRow = new HtmlTableRow();

        //创建一个新问题
        oHtmlTableCell = new HtmlTableCell();
        oLabel = new Label();
        oLabel.Text = oXmlNode.Attributes["text"].Value;
        oLabel.Font.Bold = true;
        oHtmlTableCell.Controls.Add(oLabel);
        oHtmlTableRow.Cells.Add(oHtmlTableCell);
        oHtmlTable.Rows.Add(oHtmlTableRow);

        //输出答案
        foreach (XmlNode oAnswerNode in oXmlNode.ChildNodes)
        {
            oHtmlTableRow = new HtmlTableRow();
            oHtmlTableCell = new HtmlTableCell();
            oRadioButton = new RadioButton();
            oRadioButton.Text = oAnswerNode.Attributes["text"].Value;
            oRadioButton.GroupName = szGroup;
            oRadioButton.ID = szGroup + oAnswerNode.Attributes["ID"].Value;
            oHtmlTableCell.Controls.Add(oRadioButton);
            oHtmlTableRow.Cells.Add(oHtmlTableCell);
            oHtmlTable.Rows.Add(oHtmlTableRow);
        }

        //在每个问题之间添加一些间距
    }
}
```



`oHtmlTableRow = new HtmlTableRow();`

`oHtmlTableRow.Height = "20";`

`oHtmlTable.Rows.Add(oHtmlTableRow);`

`this.PlaceHolder1.Controls.Add(oHtmlTable);`

该调查拥有自己唯一的标识符，将此标识符传递给调查例程（为简化起见，此处未展示）可以从一组调查问题集中筛选出所需的调查。每个问题都有一个唯一的组名，用于标识该问题，并作为 `RadioButtons` 的 `GroupName` 属性。这使按钮之间保持相互独立。

你可以通过两种方式检索答案。一种方式是通过递归遍历 `Controls` 集合。

由于所有 `RadioButton` 对象都是问题的答案，你需要检查每个按钮的 `Checked` 属性，并获取其 `ID` 属性来确定答案。实现此功能的代码如清单 5-8 所示。

**清单 5-8.** 检索调查回复

```
private void GetAnswers(ControlCollection oControls)
{
    RadioButton oRadioButton;
    foreach (Control oControl in oControls)
    {
        if (oControl is RadioButton)
        {
            oRadioButton = ((RadioButton) oControl);
            if (oRadioButton.Checked)
                Response.Write(oRadioButton.ID + "<BR>");
        }
        else
            GetAnswers(oControl.Controls);
    }
}
```

这会生成类似如下的结果：

```
Gender1
Age2
Party3
Beer4
```

这种方法效果很好，因为页面上的大多数控件都是需要检查的答案控件（`RadioButtons`）。你无需浪费时间遍历大量控件来寻找所需的子集。

另一种方法是，从最初生成调查界面的 XML 文件入手，并遍历其节点。由于 `RadioButton` 控件的名称是组名（`Gender`、`Age` 等）和问题 ID 的唯一组合，因此你拥有一个唯一的名称，可以传递给 `PlaceHolder` 对象的 `FindControl()` 方法。清单 5-9 展示了这种方法的实际应用。其结果与之前展示的相同。

**清单 5-9.** 通过 XML 定义检索调查回复

```
private void GetAnswers()
{
    XmlDocument oXmlDocument = new XmlDocument();
    XmlNode oQuestionNode;
    Control oControl;
    RadioButton oRadioButton;
    string szGroup;

    oXmlDocument.Load(MapPath("survey.xml"));
    oQuestionNode = oXmlDocument.ChildNodes[0];

    foreach (XmlNode oXmlNode in oQuestionNode.ChildNodes)
    {
        szGroup = oXmlNode.Attributes["group"].Value;
        foreach (XmlNode oAnswerNode in oXmlNode.ChildNodes)
        {
            oControl = PlaceHolder1.FindControl(szGroup +
                oAnswerNode.Attributes["ID"].Value);
            oRadioButton = ((RadioButton) oControl);
            if (oRadioButton.Checked)
                Response.Write(oRadioButton.ID + "<BR>");
        }
    }
}
```

### `ParseControl`

动态实例化控件的另一个选项是 `Page` 对象的 `ParseControl()` 方法。此方法接收一个字符串，该字符串定义了一个控件，就像你在 ASP.NET 文件中看到的那样。该方法返回一个 `Control` 对象，然后将其添加到 `PlaceHolder` 对象的 `Controls` 集合中，如清单 5-10 所示。

**清单 5-10.** `ParseControl()` 方法

```
protected void Page_Init(object sender, EventArgs e)
{
    Control oLastNameControl;
    Control oFirstNameControl;
    Control oRealNameControl;

    oLastNameControl = this.ParseControl(@"Last Name:
        <asp:TextBox id='txtLastName' runat='server'/>");
    oFirstNameControl = this.ParseControl(@"First Name:
        <asp:TextBox id='txtFirstName' runat='server'/>");
    oRealNameControl = this.ParseControl(@"<asp:CheckBox id='chkRealName'
        Text='Real Name' runat='server' />");

    this.PlaceHolder1.Controls.Add(oLastNameControl);
    this.PlaceHolder1.Controls.Add(oFirstNameControl);
    this.PlaceHolder1.Controls.Add(oRealNameControl);
}
```

使用这种方法的不利之处在于，在设置这些对象特有的任何属性之前，你需要将这些 `Control` 对象强制转换为特定的控件对象类型（`TextBox`、`CheckBox` 等）。此代码生成的页面如图 5-6 所示。



# 图 5-6 `ParseControl()` 方法运行示例

[www.it-ebooks.info](http://www.it-ebooks.info)

![图 46](img/index-153_1.png)

## 第 5 章 ■ 动态 ASP.NET

将这些控件放置在 `HtmlTable` 对象中可以使用户界面更整洁，但为了简洁起见，此处未这样做。

> **注意：** 使用解析控件时会对性能产生一定影响，因为它们每次都必须被重新解释。页面的解析结果至少可以被缓存。

## 实例化用户控件

用户控件本质上是包含在其他网页中的迷你网页。它们包含一个或多个静态控件，并使用 ASCX 文件来定义其组件控件。它们通常在一个所有者 ASPX 页面中声明。请查看图 5-7 中的用户控件。

**图 5-7.** 用户控件

这个简单的控件由一个 `TextBox` 和一个 `Button` 组成，它接受一个文本字符串并将其转换为大写。其定义如代码清单 5-11 所示，控件类的代码如代码清单 5-12 所示。

### 代码清单 5-11 用户控件代码

```
<%@ Control Language="C#" AutoEventWireup="true" CodeFile="UCaseControl.ascx.cs"
Inherits="UCaseControl" %>
<asp:Button ID="cmdUpper" runat="server" OnClick="cmdUpper_Click"
Text="Upper" />&nbsp;
<asp:TextBox ID="txtData" runat="server"></asp:TextBox>
```

### 代码清单 5-12 用户控件类

```
public partial class UCaseControl : System.Web.UI.UserControl
{
    protected void cmdUpper_Click(object sender, EventArgs e)
    {
        txtData.Text = txtData.Text.ToUpper();
    }
}
```

通过向所有者页面添加以下行来引用该用户控件：

```
<%@ Register Src="UCaseControl.ascx" TagName="UCaseControl" TagPrefix="uc1" %>
```

当你将用户控件拖放到所有者页面上时，Visual Studio 会自动为你添加这一行。这一行本质上告诉所有者页面用户控件的位置，而该位置又引用了其代码文件。

从逻辑上讲，你可以像实例化任何其他控件一样实例化用户控件，即像这样：

```
UCaseControl oUCaseControl = new UCaseControl();
this.PlaceHolder1.Controls.Add(oUCaseControl);
```

这样做不会引发错误，但当你的控件未能出现在网页中时，会让你非常沮丧。如果你在浏览器中选择“查看源代码”，甚至看不到任何它的痕迹。相反，你需要这样做：

```
Control oControl = this.LoadControl("~/UCaseControl.ascx");
this.PlaceHolder1.Controls.Add(oControl);
```

由于用户控件只是主页面控件层次结构的扩展，因此在实例化对它的引用后，你可以动态地向其添加内容。假设这个将姓氏转换为大写的用户控件需要在某些情况下添加一个标题字段。你可以通过向用户控件的 `Controls` 集合中添加一个 `Label` 控件来实现。代码清单 5-13 展示了如何做到这一点。

### 代码清单 5-13. 动态加载用户控件

```
Control oControl = this.LoadControl("~/UCaseControl.ascx");
Label oLabel = new Label();
TextBox oTextBox = new TextBox();
oLabel.Text = "Title:";
oTextBox.ID = "txtTitle";
oControl.Controls.Add(oLabel);
oControl.Controls.Add(oTextBox);
this.PlaceHolder1.Controls.Add(oControl);
```

理解一个控件只能有一个父级这一点很重要。假设你有两个用户控件——`UCase` 控件和它同样无用的同伴 `LCase`——每个都需要动态添加一个控件。如果你试图通过将同一个对象添加到两个控件中来节省几行代码，如代码清单 5-14 所示，你会发现该对象最终被分配给了 `LCase` 控件。

### 代码清单 5-14. 动态加载服务器控件到用户控件（错误方式）

```
Control oControl = this.LoadControl("~/UCaseControl.ascx");
Label oLabel = new Label();
TextBox oTextBox = new TextBox();
oLabel.Text = "Title:";
oTextBox.ID = "txtTitle";
//分配给 UCase 控件
oControl.Controls.Add(oLabel);
oControl.Controls.Add(oTextBox);
```



`this.PlaceHolder1.Controls.Add(oControl);`

`oControl = this.LoadControl("~/LCaseControl.ascx");`

//不，等等！分配给 LCase 控件

`oControl.Controls.Add(oLabel);`

`oControl.Controls.Add(oTextBox);`

`this.PlaceHolder1.Controls.Add(oControl);`

执行这段代码将生成如图 5-8 所示的网页。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 47](img/index-156_1.png)

## 第 5 章 ■ 动态 ASP.NET

**图 5-8.** 动态用户控件

这段代码实质上将 `Label` 和 `TextBox` 控件的所有权从 `UCase` 控件转移到了 `LCase` 控件，而不是将它们同时添加到两个控件中。要实现同时添加，你需要创建两个完全独立的对象引用，如清单 5-15 所示。

**清单 5-15.** 动态加载服务器控件到用户控件（正确方式）

```
Control oControl = this.LoadControl("~/UCaseControl.ascx");
Label oLabelUCase = new Label();
TextBox oTextBoxUCase = new TextBox();
oLabelUCase.Text = "Title:";
oTextBoxUCase.ID = "txtTitle";
//分配给 UCase 控件
oControl.Controls.Add(oLabelUCase);
oControl.Controls.Add(oTextBoxUCase);
this.PlaceHolder1.Controls.Add(oControl);

oControl = this.LoadControl("~/LCaseControl.ascx");
//创建一组全新的对象
Label oLabelLCase = new Label();
TextBox oTextBoxLCase = new TextBox();
```

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 48](img/index-157_1.png)

## 第 5 章 ■ 动态 ASP.NET

```
oLabelLCase.Text = "Title:";
oTextBoxLCase.ID = "txtTitle";
//分配给 LCase 控件
oControl.Controls.Add(oLabelLCase);
oControl.Controls.Add(oTextBoxLCase);
this.PlaceHolder1.Controls.Add(oControl);
```

这段代码将生成如图 5-9 所示的网页。

**图 5-9.** 动态用户控件和服务器控件

## Repeater 控件

`Repeater` 控件是一个数据绑定列表，它会为数据源中的每一行重复一个自定义模板。`DataGrid` 控件类似于 Repeater 控件，它也会为数据源中的每一行显示一行数据。虽然你可以在 Repeater 控件中构建网格的功能，但最好利用其数据驱动的特性，为每一行数据显示一系列编辑字段。

清单 5-16 展示了 `Repeater` 控件的基础知识。

**清单 5-16.** Repeater 控件

```
<form id="form1" runat="server">
<div>
<h3>Repeater 控件</h3>
<asp:repeater id="Repeater1" datasourceid="SqlDataSource1" runat="Server">
```

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 5 章 ■ 动态 ASP.NET

```
<headertemplate>
<table border="1">
<tr>
<td><b>姓氏</b></td>
<td><b>名字</b></td>
<td><b>雇佣日期</b></td>
</tr>
</headertemplate>

<itemtemplate>
<tr>
<td> <%# Eval("LastName")%> </td>
<td> <%# Eval("FirstName")%> </td>
<td> <%# Eval("HireDate")%> </td>
</tr>
</itemtemplate>

<footertemplate>
<tr>
<td><b>姓氏</b></td>
<td><b>名字</b></td>
<td><b>雇佣日期</b></td>
</tr>
</footertemplate>
</asp:repeater>

<asp:SqlDataSource
ConnectionString="<%$ ConnectionStrings:NorthWind %>"
ID="SqlDataSource1" runat="server"
SelectCommand="SELECT LastName, FirstName, HireDate
FROM Employees
ORDER BY LastName, FirstName">
</asp:SqlDataSource>
</div>
</form>
```

你还需要在 `web.config` 文件中定义连接字符串，如下所示：

```
<connectionStrings>
<add name="NorthWind"
connectionString="Data Source=localhost;
Integrated Security=SSPI;Initial Catalog=Northwind"
providerName="System.Data.SqlClient" />
</connectionStrings>
```

这段代码将显示如图 5-10 所示的屏幕。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 49](img/index-159_1.png)

## 第 5 章 ■ 动态 ASP.NET

**图 5-10.** Repeater 控件

这里，控件的数据源设置为从经典的 Northwind 数据库中执行 `SELECT` 命令。`<headertemplate>` 标签在 Repeater 开始之前定义了每列数据的表头，而 `<footertemplate>` 标签则定义了当数据源迭代完毕、Repeater 结束时每列显示的内容。`<itemtemplate>` 是最有趣的部分，它定义了 `Repeater` 控件中每一行显示的内容。在这个例子中，它并没有什么特别之处——



# 排版后的内容

`Repeater`控件只是 HTML 表格中的一行。假设你更进一步，在这里嵌入一些编辑控件。

从`Repeater`控件中提取数据需要遍历其`Item`和`Control`集合。`Item`集合包含一系列`RepeaterItem`对象。每个`RepeaterItem`对象都有一个`Controls`集合，其中包含各个数据字段。清单 5-17 中的代码展示了如何从图 5-11 所示的`Repeater`控件中提取数据，并将其以 HTML 表格的形式呈现给用户。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 50](img/index-160_1.png)

## 第 5 章 ■ 动态 ASP.NET

**图 5-11.** 从`Repeater`控件中提取数据

**清单 5-17.** 显示`Repeater`控件的内容

```
Repeater oRepeater = ((Repeater)Page.FindControl("Repeater1"));
foreach (RepeaterItem oRepeaterItem in oRepeater.Items)
{
    foreach (Control oControl in oRepeaterItem.Controls)
    {
        if (oControl is DataBoundLiteralControl)
        {
            Response.Write(((DataBoundLiteralControl)oControl).Text + "<br>");
        }
    }
}
```

虽然此示例中未显示，但你可以通过将主键存储在显示每个项的隐藏字段中，来精确确定当前所在的数据行。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 51](img/index-161_1.png)

## 第 5 章 ■ 动态 ASP.NET

## 实用解决方案

举例来说，让我们探讨一些数据驱动技术特别有用的实际案例。我们将研究如何创建数据驱动的条件页面。持久化筛选器和网格布局的技术与前一章中介绍的 WinForms 对应技术几乎相同，这里无需再次回顾。

### 动态条件控件

假设你想向用户显示一个列表框，允许他们选择零个、一个或多个项目。你可以通过以下两行代码实现：

```
oDT = GetDepartments();
ShowListBox(Criteria.Department, oDT, "DictionaryID", "Description", 10, 20, 200, 180, "Departments");
```

这段代码显示如图 5-12 所示的网页。

**图 5-12.** 筛选部门

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 5 章 ■ 动态 ASP.NET

此示例探讨了动态创建 Web `ListBox`控件的数据驱动技术。

你没有使用`CheckBoxList`控件，因为通过`ListItem`对象分配给它的`ID`值不会在客户端持久化，因此无法通过 JavaScript 检索。Microsoft 知识库文章 Q309338 对此有更详细的解释。

目标仅是在客户端检索用户选择，因为你可以通过隐藏控件将值传递给服务器。由于异步 JavaScript（AJAX）的日益普及，越来越多的开发人员避免在报表生成等任务中使用回发。通过在客户端检索用户选择并异步调用按需报表 Web 服务，你可以以最少的服务器访问次数显示报表输出。这种方法还简化了 UI 代码，因为你无需在回发之间维护状态。与 WinForms 对应方法类似，`ShowListBox()`方法会调用其他方法来显示构成控件集的`Label`、`ListBox`和`Button`对象。这些控件在清单 5-18 所示的类中进行管理。

**清单 5-18.** `ControlManager`和`ListBoxManager`类

```
public enum Criteria
{
    Department = 0
}

abstract class ControlManager
{
    private Criteria iIndex;
    private Label oLabelControl;

    public Criteria Index
    {
        get { return iIndex; }
        set { iIndex = value; }
    }

    public Label LabelControl
    {
        get { return oLabelControl; }
        set { oLabelControl = value; }
    }
}

class ListBoxManager : ControlManager
{
    private System.Web.UI.WebControls.ListBox oListBoxControl;
    private Button oButtonControl;

    public System.Web.UI.WebControls.ListBox ListBoxControl
    {
        get { return oListBoxControl; }
        set { oListBoxControl = value; }
    }

    public Button ButtonControl
    {
        get { return oButtonControl; }
        set { oButtonControl = value; }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 5 章 ■ 动态 ASP.NET



## 动态 ASP.NET 控件显示

要显示控件，您需要将 `Criteria` 枚举器与数据源信息、列表框的尺寸以及标题一起传递给 `ShowListBox()` 方法（参见清单 5-19）。

`ShowListBox()` 实例化一个 `ListBoxCollection` 类型的对象，该对象接收 `Label`、`ListBox` 和 `Button` 类型的实例化对象。然后，这些控件被添加到 `ListBoxCollection` 对象的属性中。

## 清单 5-19. `ShowListBox()` 方法

```csharp
private void ShowListBox(Criteria iIndex,
                         DataTable oDT,
                         string szID,
                         string szDescription,
                         int iLeft,
                         int iTop,
                         int iWidth,
                         int iHeight,
                         string szCaption)
{
    ListBoxManager oListBoxManager;
    oListBoxManager = new ListBoxManager();
    oListBoxManager.Index = iIndex;
    oListBoxManager.LabelControl =
        AddDynamicLabel(iIndex, iLeft, iTop, szCaption);
    oListBoxManager.ListBoxControl =
        AddDynamicListBox(iIndex, iLeft, iTop + 20, iWidth, iHeight);
    oListBoxManager.ButtonControl =
        AddDynamicListBoxButton(iIndex, iLeft,
                                iTop + iHeight + 20, iWidth, 23, szCaption);
    LoadListBox(oListBoxManager.ListBoxControl, oDT,
                "DictionaryID", "Description", false);
}
```

`AddDynamicLabel()` 方法（参见清单 5-20）实例化一个 `Label` 对象，并通过 `Style()` 方法为其分配位置。然后，新控件被添加到所属 `Panel` 对象的 `Controls` 集合中，从而显示给用户。

## 清单 5-20. `AddDynamicLabel()` 方法

```csharp
private Label AddDynamicLabel(Criteria iIndex,
                              int iLeft,
                              int iTop,
                              string szCaption)
{
    Label oLabel;
    oLabel = new Label();
    oLabel.Style[HtmlTextWriterStyle.Position] = "absolute";
    oLabel.Style[HtmlTextWriterStyle.Left] = iLeft.ToString() + "px";
    oLabel.Style[HtmlTextWriterStyle.Top] = iTop.ToString() + "px";
    oLabel.Text = szCaption;
    Panel1.Controls.Add(oLabel);
    return oLabel;
}
```

`ListBox` 控件的显示方式类似，如清单 5-21 所示的 `AddDynamicListBox()` 方法所示。`SelectionMode` 属性始终设置为多选；否则，使用组合框就足够了。

## 清单 5-21. `AddDynamicListBox()` 方法

```csharp
private System.Web.UI.WebControls.ListBox AddDynamicListBox(Criteria iIndex,
                                                            int iLeft,
                                                            int iTop,
                                                            int iWidth,
                                                            int iHeight)
{
    System.Web.UI.WebControls.ListBox oListBox;
    oListBox = new System.Web.UI.WebControls.ListBox();
    oListBox.ID = "ListBox" + ((int) iIndex);
    oListBox.Style["position"] = "absolute";
    oListBox.Style["left"] = iLeft.ToString() + "px";
    oListBox.Style["top"] = iTop.ToString() + "px";
    oListBox.Style["height"] = iHeight.ToString() + "px";
    oListBox.Style["width"] = iWidth.ToString() + "px";
    oListBox.BorderStyle = BorderStyle.Solid;
    oListBox.SelectionMode = ListSelectionMode.Multiple;
    Panel1.Controls.Add(oListBox);
    return oListBox;
}
```

`Button` 控件的创建和显示方式与 `Label` 和 `ListBox` 类似，如清单 5-22 所示。

## 清单 5-22. `AddDynamicListBoxButton()` 方法

```csharp
private Button AddDynamicListBoxButton(Criteria iIndex,
                                       int iLeft,
                                       int iTop,
                                       int iWidth,
                                       int iHeight,
                                       string szCaption)
{
    Button oButton;
    oButton = new Button();
    oButton.Style["position"] = "absolute";
    oButton.Style["left"] = iLeft.ToString() + "px";
    oButton.Style["top"] = iTop.ToString() + "px";
    oButton.Style["width"] = iWidth.ToString() + "px";
    oButton.Text = "Clear Selected " + szCaption;
    oButton.Attributes.Add("onclick",
                           "return DeselectAll('ListBox" + ((int) iIndex) + "')");
    Panel1.Controls.Add(oButton);
    return oButton;
}
```

`Button` 控件会触发 JavaScript 代码——即，当它被点击时，必须清除与其关联的列表框中的选择。清除 `ListBox` 中选中选项的通用 JavaScript 函数如清单 5-23 所示。按钮的 `OnClientClick` 事件属性通过 `Attributes.Add()` 方法连接到这个 JavaScript 函数。

## 清单 5-23. `DeselectAll` 方法

```javascript
function DeselectAll(szListBox)
{
    var oListBox = document.getElementById(szListBox);
```


```javascript
for (i=0; i < oListBox.options.length; i++)
oListBox.options[i].selected = false;
return false;
```

[www.it-ebooks.info](http://www.it-ebooks.info)

# 第 5 章 ■ 动态 ASP.NET

## 提取用户选择

用户完成报告条件输入后，`Get Data`按钮可以逐个控件地通用检索信息。在清单 5-24 所示的代码中，选中的部门被检索出来并显示在警告框中。

**清单 5-24.** 提取用户选择

```javascript
function GetData()
{
  var szDepartments = "部门: " + ParseIt("ListBox6", false, true) + "\n";
  alert(szDepartments);
  return false;
}
```

清单 5-25 所示的 JavaScript `ParseIt()`函数执行与其 WinForms 对应函数相同的任务。它接收列表框名称作为参数，以及两个布尔值：一个指示是否应在每个项目周围添加引号，另一个指示是否只返回选中的值。

**清单 5-25.** JavaScript `ParseIt()`函数

```javascript
function ParseIt(szListBox, bQuotes, bCheckedOnly)
{
  var oListBox = document.getElementById(szListBox);
  var szResult = new String('');
  var szQuotes = '';
  var szValue = '';

  if (bQuotes)
    szQuotes = "'";

  for (i=0; i < oListBox.options.length; i++)
  {
    szValue = oListBox.options[i].value;
    if (bCheckedOnly)
    {
      if (oListBox.options[i].selected)
        szResult += szQuotes + szValue + szQuotes + ",";
    }
    else
      szResult += szQuotes + szValue + szQuotes + ",";

    if (szResult.length > 0)
      szResult = szResult.substring(0, szResult.length - 1);

    return szResult;
  }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info)

# 第 5 章 ■ 动态 ASP.NET

## 本章小结

在本章中，你回顾了 Web 应用程序的数据驱动编程。你看到了此环境与 WinForms 应用程序之间的差异。具体来说，你了解了控件何时进入控件树，以及它们各自的事件相对于所属页面何时触发。此外，你还学习了一些实际示例，了解如何使用数据驱动技术构建调查表单和报告条件界面。接下来，你将把这些相同的技术应用于 WPF 应用程序。

[www.it-ebooks.info](http://www.it-ebooks.info)

[www.it-ebooks.info](http://www.it-ebooks.info)

# 第 6 章 ■ 动态 WPF

Windows Presentation Foundation（WPF）在.NET 3.0 框架中的引入，为桌面和基于 Web 的应用程序开发带来了重大的范式转变。多年来，用户界面开发社区大致分为两大阵营：桌面开发者和 Web 开发者。虽然数据库访问和业务层代码是相同的，但用于开发界面的技术却大相径庭，每种技术都需要各自领域的专业知识。

WPF 试图通过为两种平台提供相似的编程架构来弥合这一差距。

通过使用 XAML 创建 UI，你可以创建基于桌面的应用程序，也可以创建在浏览器中运行的 Web 应用程序。不幸的是，这些 WPF Web 应用程序（称为 XBAP 应用程序）的用户界面并不像 ASP.NET 页面那样独立于.NET 框架。用户必须在其机器上安装该框架才能运行它们。虽然这不是一个完美的解决方案，但其用户界面仍然远优于在浏览器中执行 HTML 和 JavaScript。本章将讨论在 WPF 中使用数据驱动技术的具体细节。不过，首先让我们回顾一下实现 WPF 的相关技术。

## XAML

可扩展应用程序标记语言（XAML）常常与 WPF 相提并论。XAML 之于 WPF，就如同 HTML 之于 ASP.NET。它允许用户界面与驱动它的代码保持分离。然而，与 HTML 不同的是，XAML 完全是可选的。你在 XAML 中能实现的一切，都能在源代码中实现。因此，用户界面设计师可以专注于他们最擅长的事情：创建用户界面。开发者则可以独立工作，创建使用户界面活起来的代码。

### WPF：超越炒作

这种将用户界面/图形设计角色与开发角色分离的做法，听起来可能像是微软的白日梦，或者至少是营销炒作。诚然，自.NET 发布以来，你就已经能够做到这一点。WinForms 设计器文件保存了实例化构成窗体的控件的源代码。XAML 文件保存了实例化构成窗体的控件的声明性标记。这真的有区别吗？随着 Microsoft Expression 工具的引入，真正的图形设计师可以使用他们非常熟悉的工具来创建 UI。Expression Blend 提供了类似于设计师们多年来一直使用的 Adobe 工具的用户体验。另一方面，我听到有人争论说，XML/XAML 是微软的一种法律策略，允许该公司声称其技术是真正的开源技术，因此微软不可能垄断任何特定技术的市场。

WPF 最终将走向何方，只有时间和市场才能告诉我们。

[www.it-ebooks.info](http://www.it-ebooks.info)

![图片 52](img/index-170_1.png)

# 第 6 章 ■ 动态 WPF

关于数据驱动 XAML，你首先应该知道的是，它比数据驱动的 WinForms 和 WebForms 要容易实现得多。主要原因是，它本质上已经是数据驱动的了。在关于 WinForms 和 WebForms 的章节中，你学习了如何遍历`Form`（或`Page`）的`Controls`集合，以构建控件层次结构的 XML 表示。WPF 的美妙之处在于，XAML 已经是控件层次结构的 XML 表示。至于在运行时实例化代码，这也很容易，因为你可以将源代码直接嵌入到 XAML 本身中。

尽管如此，理解 XAML 对于在 WPF 中开发任何用户界面都是绝对必要的。

当你以可视化方式创建 WPF 窗体时，IDE 会生成定义该窗口的 XAML。例如，假设你布局了一个如图 6-1 所示的窗体。

**图 6-1.** WPF 窗口

IDE 会生成清单 6-1 中所示的 XAML。

**清单 6-1.** 简单 WPF 窗口的 XAML

```xml
<Window x:Class="DataDrivenWPF.Sample"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="示例" Height="300" Width="300">
  <Grid>
    <Label Height="28" Margin="24,88,0,0" Name="label1"
        VerticalAlignment="Top" HorizontalAlignment="Left"
        Width="57">用户 ID:</Label>
    <Button Margin="99,0,104,106" Name="cmdOK" Height="23"
        VerticalAlignment="Bottom">确定</Button>
    <TextBox Height="23" Margin="87,90,28,0" Name="txtUserID"
        VerticalAlignment="Top" />
  </Grid>
</Window>
```

此 XAML 是用户可编辑的，你可能会发现，直接在 XAML 中进行即时属性更改（如命名元素、设置`Content`属性等）比在属性对话框中操作更快。

XAML 就是 XML，它必须遵循 XML 在命名和结构方面的规则。

你可以使用.NET 的 XML 类打开和操作 XAML 文件。因此，你可以执行以下操作：

```csharp
XmlDocument oXmlDocument = new XmlDocument();
oXmlDocument.Load(@"C:\temp\GridDemo.xaml");
```

如果`XmlDocument`对象无法加载该 XAML，则说明你的 XAML 格式不正确。如果你愿意，甚至可以在运行时生成 XAML 并执行它，以替代运行时编译的控件。你将在本章后面看到如何实现这一点。

## 布局


# 动态 WPF

WinForms 和 WPF 的屏幕布局存在显著差异。WPF 更类似于 ASP.NET 而非 WinForms，在创建动态应用程序时，您必须牢记这些考量。您不能简单地实例化控件并将其显示在窗体的固定位置上，而需要将它们存储在合适的布局控件中。此外，您还必须考虑那些在 WinForms 开发中不存在或不如在 WPF 中重要的附加属性。

WPF 的一个不同之处在于，它更倾向于使用相对定位，而非 WinForms 开发中典型的绝对定位。每个 WPF `Window` 都要求您使用一个布局控件，以便在其中有效地显示多个控件，因为 WPF 窗口被设计为只能容纳一个元素。

例如，如果您选择将一个控件直接拖放到窗口上，它会自动定位在窗体的中心，并且您无法对其进行其他任何操作。图 6-2 所示的窗体包含一个 `Button`。无法再向其中添加任何其他内容。您无法添加任何额外的控件，因为您已经用 `Button` 占用了唯一的元素位置。

![图 53](img/index-172_1.png)

**图 6-2.** 包含一个按钮的窗口

有几种布局控件可用于在 WPF 窗体上显示控件，每种控件都可以嵌套多层。以下各节将逐一介绍它们。

### Canvas

`Canvas` 容器允许您使用基于绝对坐标的系统来布局窗体。在 WPF 中通常不鼓励这样做，因为其设计理念是使用相对定位来实现更丰富的用户界面，使控件之间能够相互调整大小。微软原本打算将 `Canvas` 仅用于矢量图形。清单 6-2 展示了一些在 `Canvas` 容器中以绝对位置显示的控件。

**清单 6-2.** Canvas 的 XAML

```xml
<Window x:Class="DataDrivenWPF.Canvas"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Canvas" Height="300" Width="300">
    <Canvas Height="230" Name="canvas1" Width="261">
        <Button Canvas.Left="82" Canvas.Top="128" Height="23" Name="cmdSave"
                Width="75">保存</Button>
        <Label Canvas.Left="10" Canvas.Top="10" Height="28" Name="label1"
               Width="85">姓氏：</Label>
        <Label Canvas.Left="10" Canvas.Top="39" Height="28" Name="label2"
               Width="85">名字：</Label>
        <Label Canvas.Left="12" Canvas.Top="68" Height="28" Name="label3"
               Width="83">城市：</Label>
        <TextBox Canvas.Left="101" Canvas.Top="10" Height="23" Name="textBox1"
                 Width="120" />
        <TextBox Canvas.Left="101" Canvas.Top="39" Height="23" Name="textBox2"
                 Width="120" />
        <TextBox Canvas.Left="101" Canvas.Top="68" Height="23" Name="textBox3"
                 Width="120" />
    </Canvas>
</Window>
```

此代码的输出如图 6-3 所示。

![图 54](img/index-173_1.png)

**图 6-3.** 一个 Canvas

> **注意：** WPF 支持使用 DirectX 进行复杂的图形渲染。当字体大小或屏幕分辨率发生变化时，使用固定像素坐标会导致显示问题。最好使用 `Alignment` 和 `Margin` 属性来定位容器控件中的元素。同时，使用 `Auto` 设置而非指定的 `Width` 和 `Height` 值来设置大小。

### Grid

前面讨论的每个布局控件都可以用作另一个控件的元素，以创建容器和元素的层级结构。例如，您可能希望将“添加”、“保存”、“删除”和“取消”按钮放在一个 `StackPanel` 中，使它们上下排列，然后将这个 `StackPanel` 放入一个 `Grid` 中。当您使用 WPF 控件时，需要考虑几个设计方面的因素。



首先，控件并非设计为显式指定尺寸。其理念是将控件放置在起始位置，然后让 `Content` 属性决定其大小；控件会自动调整以适应内容。其次，控件是相对定位而非绝对定位。你所选择的容器决定了布局方式。如果需要在 `Window` 的特定区域定位元素，请使用 `Grid`。ASP.NET 开发者多年来一直通过 HTML 表格使用这种方法。

`Grid` 是最通用的布局控件。当你首次创建一个 `Window` 时，它会包含一组默认的 `Grid` 标签。如果你随后在 `Window` 上放置一个 `Button`，你会看到类似如下的 XAML：

```
<Grid>
<Button Margin="101,89,102,0" Name="button1" Height="26"
VerticalAlignment="Top">Button</Button>
</Grid>
```

`Margin` 属性按左、上、右、下的顺序显示了按钮相对于父级网格的位置。一系列如图 6-4 所示的控件会生成清单 6-3 中展示的 XAML。

**清单 6-3.** 网格的 XAML

```
<Grid>
<Button Name="button1" Height="26" VerticalAlignment="Top"
Margin="20,76,126,0">Button</Button>
<CheckBox Height="20" Margin="20,50,138,0" Name="checkBox1"
VerticalAlignment="Top">CheckBox</CheckBox>
<ComboBox Height="23" Margin="64,21,94,0"
Name="comboBox1" VerticalAlignment="Top" />
<Label Height="28" Margin="12,21,0,0" Name="label1" VerticalAlignment="Top"
HorizontalAlignment="Left" Width="46">State:</Label>
</Grid>
```

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 55](img/index-175_1.png)

**图 6-4.** 网格控件定位

你可以通过向网格添加行和列，然后将控件元素定位到特定的行/列位置来实现类似效果，如清单 6-4 所示，它创建了一个三行三列的网格。`Grid` 对象的 `Row` 和 `Column` 属性是附加属性。这些属性可用于更改嵌套在 `Grid` 控件下的控件的布局，而无需了解 `Grid` 类中布局的执行方式。

**清单 6-4.** 网格定义

```
<Window x:Class="DataDrivenWPF.GridDemo1"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
Title="GridDemo1" Height="300" Width="300">
<Grid VerticalAlignment="Top" HorizontalAlignment="Left"
ShowGridLines="False" Width="250" Height="100">
<Grid.ColumnDefinitions>
<ColumnDefinition />
<ColumnDefinition />
<ColumnDefinition />
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition />
<RowDefinition />
<RowDefinition />
</Grid.RowDefinitions>
<Label Name="label1" Grid.Row="0" Grid.Column="0">State:</Label>
<ComboBox Name="comboBox1" Grid.Row="0" Grid.Column="1"></ComboBox>
<CheckBox Name="checkBox1" Grid.Row="1" Grid.Column="0">CheckBox</CheckBox>
<Button Name="button1" Grid.ColumnSpan="3" Grid.Row="2">Button</Button>
</Grid>
</Window>
```

你可以通过使用 `Margin` 属性进一步微调元素在网格单元格中的位置。例如，如果你像这样调整 State 标签：

```
<Label Name="label1" Margin="30,0,0,0" Grid.Row="0" Grid.Column="0">State:</Label>
```

它的位置会向右移动，因为你增加了左边距。如果你像这样调整：

```
<Label Name="label1" Margin="30,16,0,0" Grid.Row="0" Grid.Column="0">State:</Label>
```

它会向下移动很多，以至于一半消失在单元格底部以下。`Margin` 指定的位置是相对于包含该对象的单元格而言的。因此，如果你将对象放置得太低，它会相对于其单元格容器进行定位，从而出现在该容器边框的下方。

### StackPanel

顾名思义，`StackPanel` 将其内容一个接一个地显示出来，如图 6-5 所示。

默认情况下，包含的元素会一个叠一个地出现。要在它们之间添加间距，请使用 `Margin` 属性。



[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 56](img/index-177_1.png)

# 第 6 章 ■ 动态 WPF

## 图 6-5\. 一个`StackPanel`

`代码清单 6-5`展示了生成此窗口的 XAML 代码。

### 代码清单 6-5\. 用于`StackPanel`的 XAML 代码

```
<Window x:Class="Chapter6.StackPanelDemo"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="StackPanel" Height="300" Width="430"
    WindowStartupLocation="CenterScreen">
    <Grid Height="267" Name="grid1" Width="414">
        <StackPanel Margin="18,20,12,20" Name="stackPanel1" Orientation="Vertical">
            <Button Height="23" Name="button1" Width="75"
                Margin="10">Add</Button>
            <Button Height="23" Name="button2" Width="75"
                Margin="10">Save</Button>
            <Button Height="23" Name="button3" Width="75"
                Margin="10">Delete</Button>
            <Button Height="23" Name="button4" Width="75"
                Margin="10">Cancel</Button>
        </StackPanel>
    </Grid>
</Window>
```

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 57](img/index-178_1.png)

该图显示了一组排列在一起的按钮。实际上，对命令按钮进行分组可能是`StackPanel`最常见的用途。`StackPanel`不仅能够垂直排列元素。通过将`Orientation`属性设置为`Horizontal`，您可以更改布局，如图 6-6 所示。

## 图 6-6\. 水平`StackPanel`

## `WrapPanel`

`WrapPanel`容器（代码清单 6-6）会在空间允许的情况下，将控件彼此相邻显示。当到达容器的右边缘（如果`Orientation`为垂直，则到达底部）时，它会将下一个控件放置到下一行（或下一列）。图 6-7 展示了在`Horizontal Orientation`属性下的效果。

### 代码清单 6-6\. 用于`WrapPanel`的 XAML 代码

```
<Window x:Class="DataDrivenWPF.WrapPanel"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="WrapPanel" Height="300" Width="315">
    <WrapPanel Margin="20,12,12,12" Name="wrapPanel1" Orientation="Horizontal">
        <Button Height="23" Name="button1" Width="75" Margin="5">Button</Button>
        <Button Height="23" Name="button2" Width="75" Margin="5">Button</Button>
        <Button Height="23" Name="button3" Width="75" Margin="5">Button</Button>
        <Button Height="23" Name="button4" Width="75" Margin="5">Button</Button>
        <Button Height="23" Name="button5" Width="75" Margin="5">Button</Button>
        <Button Height="23" Name="button6" Width="75" Margin="5">Button</Button>
        <Button Height="23" Name="button7" Width="75" Margin="5">Button</Button>
    </WrapPanel>
</Window>
```

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 58](img/index-179_1.png)

## 图 6-7\. 水平`WrapPanel`

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 59](img/index-180_1.png)

## 图 6-8\. 垂直`WrapPanel`

## `DockPanel`

`DockPanel`容器会相对于彼此显示一组控件。您可以通过在子元素中设置`Dock`属性来控制这种相对关系。代码清单 6-7 中的代码显示了图 6-9 中的窗口。

### 代码清单 6-7\. 用于`DockPanel`的 XAML 代码

```
<Window x:Class="DataDrivenWPF.DockPanelDemo"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="DockPanel" Height="300" Width="300">
    <DockPanel Margin="12" Name="dockPanel1" LastChildFill="False">
        <Button DockPanel.Dock="Left" Name="cmdA">A</Button>
        <Button DockPanel.Dock="Top" Name="cmdB">B</Button>
        <Button DockPanel.Dock="Right" Name="cmdC">C</Button>
        <Button DockPanel.Dock="Bottom" Name="cmdD">D</Button>
    </DockPanel>
</Window>
```

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 60](img/index-181_1.png)



# 图 6-9\. DockPanel

`LastChildFill` 属性决定了添加到 `DockPanel` 控件中的最后一个控件是否填充剩余空间。在前面的示例中，该属性被设置为 `False`。图 6-10 展示了当它被设置为 `True` 时的情况。

![Image 61](img/index-182_1.png)

**第 6 章 ■ 动态 WPF**

# 图 6-10\. 将 `LastChildFill` 设置为 `True` 的 DockPanel

## 运行时实例化

在运行时实例化 WPF 控件在功能上与为 WinForms 控件执行此操作类似。你仍然需要声明一个变量，然后设置属性，如下所示：

```
TextBox oTextBox = new TextBox();
oTextBox.Name = "txtFirstName";
oTextBox.Width = 100;
```

此代码示例创建了一个名为 `txtFirstName` 的新 `TextBox` 对象。其 `Width` 属性被设置为 100 个设备无关单位，默认单位为像素，每个单位是 1/96 英寸。

如何处理这个对象构成了与 WinForms 的主要区别。要显示此控件，你需要将其设置为上一节讨论的某个容器控件的子元素。在这里，你将其作为 `Grid` 控件的一部分，因为这可能是你最常使用的容器。

你可以使用 `Margin` 属性来定位 `TextBox`，如清单 6-8 所示。

**清单 6-8\. 实例化一个 TextBox**

```
TextBox oTextBox = new TextBox();
oTextBox.Name = "txtFirstName";
oTextBox.Width = 100;
oTextBox.Text = "Hello";
oTextBox.Margin = new Thickness(30, 0, 0, 240);
```

你也可以通过使用父级 `Grid` 的 `SetRow()` 和 `SetColumn()` 方法来定位它。如果使用列和行的方法，你可以获得更好的控制。以下代码将 `TextBox` 放置在第一行的第二个单元格中：

```
Grid.SetRow(oTextBox, 0);
Grid.SetColumn(oTextBox, 1);
```

在 `TextBox` 控件被定位后，你可以像这样将其添加到 `Grid` 的 `Children` 集合中：

```
oGrid.Children.Add(oTextBox);
```

当所有控件都已添加到 `Grid` 后，你可以像下面这样将其添加到所属 `Window` 的 `Content` 属性中：

```
this.Content = oGrid;
```

清单 6-9 中的代码展示了创建 `Grid`、添加行和列、实例化控件、在 `Grid` 中定位它们，然后将 `Grid` 添加到 `Window` 的 `Content` 属性的完整源代码。

**清单 6-9\. 在源代码中实例化和配置 Grid**

```
ColumnDefinition oColumnDefinition;
RowDefinition oRowDefinition;
Label oLabel;
TextBox oTextBox;
ComboBox oComboBox;
Button oButton;

// 创建两列并将它们添加到网格
oColumnDefinition = new ColumnDefinition();
Grid1.ColumnDefinitions.Add(oColumnDefinition);
oColumnDefinition = new ColumnDefinition();
Grid1.ColumnDefinitions.Add(oColumnDefinition);

// 创建一行并将其添加到网格
oRowDefinition = new RowDefinition();
oRowDefinition.Height = GridLength.Auto;
Grid1.RowDefinitions.Add(oRowDefinition);

// ... 然后为该行添加控件
oLabel = new Label();
oLabel.Content = "姓氏：";
Grid.SetRow(oLabel, 0);
Grid.SetColumn(oLabel, 0);
Grid1.Children.Add(oLabel);

oTextBox = new TextBox();
oTextBox.Name = "txtLastName";
oTextBox.Width = 100;
Grid.SetRow(oTextBox, 0);
Grid.SetColumn(oTextBox, 1);
Grid1.Children.Add(oTextBox);

// 创建另一行
oRowDefinition = new RowDefinition();
oRowDefinition.Height = GridLength.Auto;
Grid1.RowDefinitions.Add(oRowDefinition);

// ... 并在此处也添加控件
oLabel = new Label();
oLabel.Content = "称呼：";
Grid.SetRow(oLabel, 1);
Grid.SetColumn(oLabel, 0);
Grid1.Children.Add(oLabel);

oComboBox = new ComboBox();
oComboBox.Name = "cmbSalutation";
oComboBox.Width = 100;
oComboBox.Items.Add("先生");
oComboBox.Items.Add("女士");
oComboBox.Items.Add("博士");
Grid.SetRow(oComboBox, 1);
Grid.SetColumn(oComboBox, 1);
Grid1.Children.Add(oComboBox);

// 再添加一行
oRowDefinition = new RowDefinition();
oRowDefinition.Height = GridLength.Auto;
Grid1.RowDefinitions.Add(oRowDefinition);
```



//...并添加一个绑定到事件处理程序的按钮控件

`oButton = new Button();`

`oButton.Width = 100;`

`oButton.Content = "获取数据";`

`oButton.Click += new RoutedEventHandler(this.cmdGetData_Click);`

`Grid.SetRow(oButton, 2);`

`Grid.SetColumn(oButton, 1);`

`Grid1.Children.Add(oButton);`

[www.it-ebooks.info](http://www.it-ebooks.info)

![图片 62](img/index-185_1.png)

## 第 6 章 ■ 动态 WPF

`//将此网格添加到所有者窗口`

`this.Content = Grid1`

这段代码生成的屏幕如图 6-11 所示。

图 6-11\. 动态生成的网格

### 访问子控件

WPF 与 WinForms/ASP.NET 之间存在许多相似之处。由于 `Window` 是一个 `ContentControl`，它只能包含一个子元素。这个元素很可能是一个布局控件，而该布局控件又可以包含其他元素和/或其他容器控件。因此，父级 `Window` 对象没有 `Controls` 集合。在前面的示例中，`Grid` 对象被实例化并构建后，被设置为 `Window` 的 `Content` 属性。`Content` 属性是对象数据类型，因为它可能包含各种控件类型。你可以像这样使用 `GetType()` 方法来确定控件的类型：

`?this.Content.GetType().Name`

在清单 6-9 的示例中，它返回 `"Grid"`。如果你将 `Content` 属性强制转换为 `Grid` 对象，就可以像在 WinForms 和 WebForms 中遍历 `Controls` 集合一样，遍历 `Children` 集合。清单 6-10 中的代码展示了这一操作。

**清单 6-10.** 遍历子元素集合

```
Grid oGrid;
string szData;
oGrid = ((Grid)this.Content);
```

[www.it-ebooks.info](http://www.it-ebooks.info)

第 6 章 ■ 动态 WPF

```
foreach (UIElement oElement in oGrid.Children)
{
    switch (oElement.GetType().Name)
    {
        case "TextBox":
            szData = ((TextBox)oElement).Text;
            break;
        case "ComboBox":
            szData = ((ComboBox)oElement).Text;
            break;
    }
}
```

这是一个相当简单的示例，展示了布局控件如何包含元素。实际应用程序使用包含元素的容器控件，但也使用其他容器控件，这些容器控件又可能包含元素，并且还有更多容器控件嵌套多层。你将在下一节中研究这种嵌套。

### 嵌套控件

与 WinForms 或 WebForms 中的 `Controls` 集合类似，WPF 控件具有所有权层次结构。一个 `Window` 可能拥有一个 `GroupBox`，而该 `GroupBox` 可能拥有一个 `CheckBox`，依此类推。假设你使用可视化设计器来布局此界面。XAML 看起来像清单 6-11。

**清单 6-11.** 嵌套容器的 XAML

```
<Window x:Class="DataDrivenWPF.GridDemo"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="网格" Height="300" Width="300">
    <Grid>
        <Button Height="23" Margin="101,0,102,12" Name="cmdGetData"
            VerticalAlignment="Bottom"
            Click="cmdGetData_Click">获取数据</Button>
        <GroupBox Header="我的数据" Margin="38,46,34,73" Name="groupBox1">
            <Grid>
                <CheckBox Margin="44,54,30,54" Name="checkBox1">勾选我</CheckBox>
            </Grid>
        </GroupBox>
    </Grid>
</Window>
```

该窗口看起来如图 6-12 所示。

[www.it-ebooks.info](http://www.it-ebooks.info)

![图片 63](img/index-187_1.png)

第 6 章 ■ 动态 WPF

图 6-12\. 嵌套容器

注意 XAML 中的层次结构。`Window` 包含一个 `Grid`，该 `Grid` 包含一个 `GroupBox`，该 `GroupBox` 又包含另一个 `Grid`，而该 `Grid` 包含一个 `CheckBox`。要遍历此层次结构，你需要采用递归方法。在递归遍历 WPF 控件树时，必须牢记一些注意事项。如前所述，所有者 `Window` 没有 `Controls` 集合。相反，它有一个 `Content` 属性。此属性是 `object` 类型，必须将其强制转换为特定的容器控件对象，才能访问其 `Children` 属性。你可以使用清单 6-12 所示的方法来实现这一点。

**清单 6-12.** 引用子控件集合


```csharp
private UIElementCollection GetUIElementCollection(object oContent)
{
    UIElementCollection oUIElementCollection = null;
    switch (oContent.GetType().Name)
    {
        case "Grid":
            oUIElementCollection = ((Grid) oContent).Children;
            break;
        case "StackPanel":
            oUIElementCollection = ((StackPanel) oContent).Children;
            break;
        case "DockPanel":
            oUIElementCollection = ((DockPanel) oContent).Children;
            break;
        case "Canvas":
            oUIElementCollection = ((Canvas) oContent).Children;
            break;
    }
    return oUIElementCollection;
}
```

在确定了子容器的类型后，你可以遍历其组件元素。如果其中某个元素是多个控件的所有者——例如，像 `GroupBox` 这样的控件——那么你可以将其 `Content` 属性转换为相应的容器对象，并继续递归。例如，当你在 `Window` 上绘制一个 `GroupBox` 时，它会自动在其内部显示一个 `Grid` 容器。

由于 `GroupBox` 旨在容纳多个控件，因此你需要一个像 `Grid` 这样的容器来处理其内容。因此，要遍历 `Window` 上的一系列嵌套控件，你可以使用清单 6-13 中所示的递归 `IterateControls()` 方法。

**清单 6-13.** `IterateControls()` 方法

```csharp
private void IterateControls(UIElementCollection oUIElementCollection)
{
    Grid oGrid = null;
    GroupBox oGroupBox = null;
    StackPanel oStackPanel = null;
    foreach (UIElement oElement in oUIElementCollection)
    {
        switch (oElement.GetType().Name)
        {
            case "TextBox":
                szData += ((TextBox) oElement).Text + "\n";
                break;
            case "ComboBox":
                szData += ((ComboBox)oElement).Text + "\n";
                break;
            case "CheckBox":
                szData += ((CheckBox)oElement).Content.ToString() + "\n";
                break;
            case "Button":
                szData += ((Button)oElement).Content.ToString() + "\n";
                break;
            case "GroupBox":
                oGroupBox = ((GroupBox) oElement);
                szData += oGroupBox.Header + "\n";
                IterateControls(GetUIElementCollection(oGroupBox.Content));
                break;
            case "Grid":
                oGrid = ((Grid) oElement);
                IterateControls(oGrid.Children);
                break;
            case "StackPanel":
                oStackPanel = ((StackPanel) oElement);
                IterateControls(oStackPanel.Children);
                break;
        }
    }
}
```

此方法遍历 `UIElementCollection` 对象中的元素。确定对象类型后，你可以使用相应的属性来提取其值。如果对象类型是容器，则引用其 `UIElementCollection` 对象的属性会被传递给 `IterateControls()`，并继续递归。

## `XamlWriter`/`XamlReader`

在第 4 章和第 5 章中，分别介绍了动态 Win 和 WebForms，你学习了如何遍历 `Controls` 集合以生成表单层次结构的 XML 映像。对于 WPF，XML 映像是该技术本身不可或缺的一部分。XAML 是一种 XML，它在你使用可视化设计器创建 `Window` 时对其进行定义。正如 WinForms 和 WebForms 应用程序会生成源代码来实例化、初始化并定位你在其上绘制的控件一样，WPF 通过 XAML 实现相同的功能。当窗口以可视化方式设计时，不会生成任何源代码——只会生成 XAML。由于屏幕布局已经以 XML 格式存储，你可以设计表单，然后将 XAML 存储在数据库中以便后续检索。

Visual Studio 提供了 `System.Windows.Markup` 命名空间中的两个类来处理此操作：`XamlWriter` 和 `XamlReader`。假设你想要持久化图 6-11 中所示窗口的布局。你可以提取 XAML 并将其保存到文件中，如下所示：

```csharp
string szXAML = XamlWriter.Save(this.Content);
File.WriteAllText(@"c:\temp\griddemo.xaml", szXAML);
```

生成的 XAML 如清单 6-14 所示。

**清单 6-14.** 窗口布局的 XAML

```xml
<Grid xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation">
    <Grid.ColumnDefinitions>
        <ColumnDefinition />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
</Grid>
```


```xml
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>

<Label Grid.Column="0" Grid.Row="0">姓氏：</Label>
<TextBox Name="txtLastName" Width="100" Grid.Column="1" Grid.Row="0" xml:space="preserve" />
<Label Grid.Column="0" Grid.Row="1">称呼：</Label>
<ComboBox Name="cmbSalutation" Width="100" Grid.Column="1" Grid.Row="1">
    <s:String>先生</s:String>
    <s:String>女士</s:String>
    <s:String>博士</s:String>
</ComboBox>
<Button Width="100" Grid.Column="1" Grid.Row="2">获取数据</Button>
</Grid>

要从这些数据重新创建窗口，可以使用 `XamlReader`，如清单 6-15 所示。

**清单 6-15.** 使用 `XamlReader` 从 XAML 重新创建窗口

```csharp
string szXAML = File.ReadAllText(@"c:\temp\griddemo.xaml");
this.Content = XamlReader.Parse(szXAML);
```

## 持久化对象

`XamlWriter` 和 `XamlReader` 并不局限于处理用户界面元素。你可以使用这些工具持久化任何对象，从而创建一种基于 XAML 的对象序列化形式。例如，假设你有一个非用户界面类 `Dog`，如清单 6-16 所示。

**清单 6-16.** `Dog` 类

```csharp
public class Dog
{
    public string Name { get; set; }
    public string Breed { get; set; }

    public string Bark()
    {
        return "Woof, woof!";
    }
}
```

如果你实例化这个对象，就可以使用 `XamlWriter` 和 `XamlReader` 对其进行序列化，如清单 6-17 所示。

**清单 6-17.** 实例化 `Dog` 对象

```csharp
Dog oDog = new Dog();
oDog.Breed = "Pit Bull";
oDog.Name = "Elke";
string szXAML = XamlWriter.Save(oDog);
MessageBox.Show(szXAML);
```

变量 `szXAML` 包含以下字符串，该字符串指示了类的属性设置及其宿主程序集：

```xml
<Dog Name=\"Elke\" Breed=\"Pit Bull\" xmlns=\"clr-namespace:DataDrivenWPF;assembly=DataDrivenWPF\" />
```

然后，你可以通过提取 XAML 定义并将其转换为 `Dog` 类型的对象来逆转此过程，如下所示：

```csharp
Dog oMyDog = ((Dog)XamlReader.Parse(szXAML));
```

## `IsAncestorOf`/`IsDescendantOf`

用于确定两个控件层次关系的两个非常有用的方法是 `IsAncestorOf()` 和 `IsDescendantOf()`。在图 6-13 所示的屏幕图像中，一个 `Window` 直接拥有一个 `StackPanel`、一个 `GroupBox` 和一个 `Button`。`StackPanel` 拥有“保存”和“取消”按钮，而 `GroupBox` 拥有一个 `CheckBox`。

![图片 64](img/index-192_1.png)

**图 6-13.** 嵌套控件

清单 6-18 所示的代码指出了在它们的谱系关系中，哪些控件拥有哪些其他控件。

**清单 6-18.** `IsAncestorOf()` 和 `IsDescendantOf()`

```csharp
bool bIsAncestorOf;
bool bIsDescendantOf;

bIsAncestorOf = grpMyData.IsAncestorOf(chkCheckMe); //返回 true
bIsAncestorOf = grpMyData.IsAncestorOf(cmdGetData); //返回 false
bIsAncestorOf = cmdSave.IsAncestorOf(cmdCancel); //返回 false
bIsAncestorOf = stackPanel1.IsAncestorOf(cmdCancel); //返回 true

bIsDescendantOf = chkCheckMe.IsDescendantOf(grpMyData); //返回 true
bIsDescendantOf = cmdSave.IsDescendantOf(stackPanel1); //返回 true
bIsDescendantOf = cmdSave.IsDescendantOf(chkCheckMe); //返回 false
```

## 连接事件

你可以通过代码或 XAML 来连接事件。假设你想使用清单 6-19 所示的事件处理程序来显示名为 `txtUserID` 的 `TextBox` 的内容。

**清单 6-19.** 按钮事件处理程序

```csharp
private void cmdOK_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show(txtUserID.Text);
}
```

你可以通过 XAML 实现这一点，将事件处理程序按名称连接到 `Click` 属性，如下所示：

```xml
<Button Margin="99,0,104,106" Name="cmdOK" Height="23"
        VerticalAlignment="Bottom" Click="cmdOK_Click">确定</Button>
```

或者，你也可以在代码中通过将委托分配给事件处理程序来实现：

```csharp
cmdOK.Click += new RoutedEventHandler(this.cmdOK_Click);
```

这种事件连接方法与 WinForms 和 WebForms 完全相同。XAML 确实提供了一种额外的可能性来存储源代码并将其与事件关联起来。



你可以使用 `x:Code` 指令元素，将源代码存储在 XAML 自身的 CDATA 区段中。

CDATA 区段是 XML（而不仅仅是 XAML）的一部分，用于告知解析器，该区段内的文本不是 XML 标记，因此不应被解释为标记。你可以在此处存储一段 .NET 源代码，它将在编译时（而非运行时，如第 2 章中的示例所示）进行编译。当 XAML 文件被编译时，包含在 `x:Code` 元素中的代码会被放置到 `Window1.g.cs` 文件中的一个分部类中。这是一个后缀为 `.g.cs` 的 C# 代码文件，其中 `g` 是“generated”（生成的）的缩写。这段代码可以嵌入到 XAML 中，如清单 6-20 所示。

**清单 6-20.** CDATA 区段

```
<Button Margin="86,122,91,117" Name="cmdCodeInXAML"
  Click="cmdCodeInXAML_Click">Code In XAML</Button>
<x:Code>
<![CDATA[
void cmdCodeInXAML_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("You clicked me!");
}
]]>
</x:Code>
```

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 65](img/index-194_1.png)

## 第 6 章 ■ 动态 WPF

## 数据驱动的菜单

为了说明使用 WPF 进行数据驱动编程是多么简单，请将本节与第 4 章中的对应部分进行比较。在 WinForms 中创建数据驱动的菜单并将其连接到事件需要一些工作。

使用 WPF，你只需在 Window 内重新创建 XAML 即可完成此操作。请查看清单 6-21 中所示的代码。

**清单 6-21.** 菜单的 XAML

```
<Window x:Class="DataDrivenWPF.MenuDemo"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Menu" Height="300" Width="300">
    <Grid>
        <StackPanel Margin="12,12,11,11" Name="stackPanel1">
            <Menu xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
                <MenuItem Header="File">
                    <MenuItem Header="Customers" Click="Menu_Click"/>
                    <MenuItem Header="Vendors" Click="Menu_Click"/>
                    <MenuItem Header="Accounts" Click="Menu_Click"/>
                </MenuItem>
                <MenuItem Header="Reports">
                    <MenuItem Header="Personnel" Click="Menu_Click"/>
                    <MenuItem Header="Invoice Register" Click="Menu_Click"/>
                    <MenuItem Header="Aging Schedule" Click="Menu_Click"/>
                </MenuItem>
            </Menu>
        </StackPanel>
    </Grid>
</Window>
```

这段代码生成了图 6-14 中所示的菜单。

**图 6-14.** XAML 生成的菜单

[www.it-ebooks.info](http://www.it-ebooks.info)

每个菜单项都连接到清单 6-22 中所示的事件处理程序。

**清单 6-22.** MenuItem 事件处理程序

```
private void Menu_Click(object sender, RoutedEventArgs e)
{
    MenuItem oMenuItem = ((MenuItem)sender);
    MessageBox.Show(oMenuItem.Header.ToString());
}
```

你也可以轻松地从 XAML 文件（或 XML 文件，因为两者本质相同）读取菜单定义，然后将其显示在 Window 中。

假设你将菜单的 XAML 保存到一个单独的文件中，只保留 Window 和 Grid 的定义，如清单 6-23 所示。我添加了一个 `Window_Loaded()` 事件处理程序，因为你稍后会用到它。

**清单 6-23.** Window 的代码存根

```
<Window x:Class="DataDrivenWPF.MenuDemo"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Menu" Height="300" Width="300" Loaded="Window_Loaded">
    <Grid Name="Grid1">
    </Grid>
</Window>
```

然后，你可以尝试在运行时实例化这段代码，并将其赋值给 `Grid` 容器的 `Children` 集合，如清单 6-24 所示。

**清单 6-24.** 以编程方式加载菜单的 XAML

```
using (FileStream oFileStream = new FileStream("Menu.xaml", FileMode.Open))
{
    Menu oMenu = XamlReader.Load(oFileStream) as Menu;
    if (oMenu != null)
        this.Grid1.Children.Add(oMenu);
}
```



我说“尝试”是因为编译这段代码会触发类似以下的错误信息：必须编译指定了事件的 XAML 文件。位置：第 4 行，第 50 个字符。

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 6 章 ■ 动态 WPF

原因是 XAML 并不知道在`Window`对象中编译的`Menu_Click`事件。因此，它无法在 XAML 中解析对该事件的引用。此时，你的选择包括：像之前描述的那样，通过在 XAML 中包含`CDATA`标签来包含事件代码；或者从 XAML 中移除事件处理程序引用，并在`Window`加载后重新连接它们。你可以使用清单 6-25 中所示的递归例程来完成后者。

**清单 6-25.** 递归菜单结构并分配事件处理程序

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    using (FileStream oFileStream = new FileStream("Menu.xaml", FileMode.Open))
    {
        Menu oMenu = XamlReader.Load(oFileStream) as Menu;
        if (oMenu != null)
        {
            this.Grid1.Children.Insert(0, oMenu);
            WireMenus(oMenu.Items);
        }
    }
}

private void WireMenus(ItemCollection oItemCollection)
{
    foreach (MenuItem oMenuItem in oItemCollection)
    {
        if (oMenuItem.HasItems)
            WireMenus(oMenuItem.Items);
        else
            oMenuItem.Click += new RoutedEventHandler(Menu_Click);
    }
}
```

## 总结

在本章中，你回顾了 WPF 应用程序的数据驱动编程。你看到了该环境与 WinForms/WebForms 应用程序之间的差异。具体来说，你了解了元素如何与容器关联，以及如何遍历这些层次结构。你还了解了 XAML 本质上如何本身就是一种数据驱动格式，从而使得使用 WPF 进行动态编程变得相当容易。

接下来，你将把数据驱动技术应用于报表。

[www.it-ebooks.info](http://www.it-ebooks.info)

