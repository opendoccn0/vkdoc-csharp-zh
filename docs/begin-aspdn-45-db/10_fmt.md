# 十、ASP.NET 4.5 中的数据绑定

到目前为止，您在本书中探索的章节都集中在数据访问上。您了解了使用实体框架创建数据访问层是多么容易。您还了解了不同的数据访问范例，以及数据访问技术如何通过像 OData for universal distribution 这样的协议变得标准化。

在这一章中，我们将改变思路，把重点放在数据表示上。尽管这并不是一个陌生的领域，但是自 ASP.NET 2.0 以来，这方面已经有了持续的改进。虽然 ASP.NET 2.0 以`数据源控件`和一系列 Web 控件的形式带来了强大的数据呈现功能，但 ASP.NET 4.5 更进一步，引入了像`强类型数据控件`和全新的`模型绑定`功能——直接来自 ASP.NET MVC 框架——你很快就会了解到。

在 ASP.NET MVC 领域也出现了显著的改进，随着越来越受欢迎，ASP.NET MVC 4 的目标是在支持 HTML 5 等现代 Web 平台的新 Web 应用开发市场中占有公平的份额。ASP.NET MVC 还引入了一个新的视图引擎，叫做`Razor`。尽管与 ASP.NET MVC 没有严格的联系，Razor 带来了大量的数据表示能力。结合 Ajax，您将了解异步获取数据并将其绑定到 HTML 控件进行显示是多么容易。

在本章中，我们将介绍以下内容:

*   如何使用 `LinqDataSource` 和 `EntityDataSource` 控件执行 CRUD 操作。
*   新的数据表示控件如何与数据源控件一起工作。
*   ASP.NET 4.5 中有哪些新的数据绑定特性。
*   如何在 ASP.NET MVC 4 中进行数据绑定？

此外，在本章中，您将应用您的数据访问知识，并学习如何使用表示层组件创建有用的可视化。

## 数据源控件

数据源控件并不是新东西。从 ASP.NET 2.0 开始，它们提供了对各种来源的数据的轻松访问，包括像 Microsoft SQL Server 和 CLR objects 这样的数据库。它们既可以以声明的方式使用，也可以在代码中使用，在结合像 `GridView` 这样的表示 Web 控件执行 CRUD 操作时，提供了很多灵活性和方便性。ASP.NET Web 控件一直在不断改进——每个新版本的. NET 都添加了堆栈和更新的控件。您探索了 ASP.NET 2.0 中的 `SqlDataSource` 控件，该控件允许您在 Microsoft SQL Server 数据库上执行数据访问和操作。在这一节中，您将探索两个新的数据源控件，`LinqDataSource` 和 `EntityDataSource`，引入这两个控件是为了支持使用 LINQ 到 SQL 和实体框架的 ORM 风格的数据访问。

![image](img/sq.jpg) **注** 像 `SqlDataSource` 这样的数据源控件在本书之前的版本中已经详细讨论过了，《开始 ASP.NET 2.0 数据库:从新手到专业》。如果你不熟悉这个概念，强烈建议你拿一本。

### LinqDataSource

`LinqDataSource` (`System.Web.UI.WebControls`) 控件允许您使用 LINQ 到 SQL 数据上下文类作为数据源，然后执行 CRUD 操作。一个 `LinqDataSource` 控件可以与像 `GridView` 和 `ListView` 这样的数据呈现控件相关联。下面的代码演示了在 ASPX 文件中以声明方式使用的 `LinqDataSource` 控件的简单示例:

```cs
<asp:LinqDataSource ID="StoreDataSource" runat="server"
                ContextTypeName="DataSourceControls.StoreDataContext"
                TableName="Contacts"
                Select="new (Name, Email, State, ID)">
            </asp:LinqDataSource>
```

前面的代码使用从 `Store` 数据库生成的 LINQ 到 SQL 数据上下文类，并从 `Contacts` 表中获取信息。与一个 `GridView` 控件相关联，它将显示 `Contacts` 表中的记录。

```cs
<asp:GridView ID="StoreContactsView" runat="server" DataSourceID="StoreDataSource" AutoGenerateColumns="False">
            <Columns>
                <asp:BoundField DataField="Name" HeaderText="Name" ReadOnly="True" SortExpression="Name" />
                <asp:BoundField DataField="Email" HeaderText="Email" ReadOnly="True" SortExpression="Email" />
                <asp:BoundField DataField="State" HeaderText="State" ReadOnly="True" SortExpression="State" />
                <asp:BoundField DataField="ID" HeaderText="ID" ReadOnly="True" SortExpression="ID" />
            </Columns>
        </asp:GridView>
```

该控件为查询数据提供了许多可能性。例如，您可以使用 `Where` 子句过滤结果。要在 CA 的 `State` 中选择 `Contacts`，您可以提供以下 `Where` 子句:

```cs
<asp:LinqDataSource ID="StoreDataSource" runat="server"
                ContextTypeName=" DataSourceControls.StoreDataContext"
                TableName="Contacts"
                Where='State = "CA"'
                Select="new (Name, Email, State, ID)">
            </asp:LinqDataSource>
```

一种更有用和实用的可能性是让用户从下拉列表中选择 `State`，结果将根据选择的 `State` 自动过滤。为了实现这个特性，首先创建一个保存过滤条件值的 `DropDownList` 控件(在我们的例子中是 AZ 和 CA)。

```cs
<asp:DropDownList AutoPostBack="true" ID="StateDropDown" runat="server">
                <asp:ListItem Value="CA"></asp:ListItem>
                <asp:ListItem Value="AZ"></asp:ListItem>
            </asp:DropDownList>
```

![image](img/sq.jpg) **注意** `DropDownList` 控件的 `AutoPostBack` 属性设置为真。当您在下拉列表中选择一个选项时，将会刷新显示。

创建一个 `ControlParameter` 作为 `StoreDataSource` 控件的 `WhereParameters` 参数集合的一部分。数据源控件应该是这样的:

```cs
<asp:LinqDataSource ID="StoreDataSource" runat="server" ContextTypeName=" DataSourceControls.StoreDataContext"
                TableName="Contacts" Where='State = @State' Select="new (Name, Email, State, ID)">
                <WhereParameters>
                    <asp:ControlParameter Name="State" DefaultValue="CA" ControlID="StateDropDown"
                        Type="String" />
                </WhereParameters>
            </asp:LinqDataSource>
```

当您运行应用时，将显示带有 `State` CA 的记录。如果您从下拉列表中选择 AZ，数据将在网格中刷新，您将看到与 `State` AZ 相关联的记录。

# 使用EntityDataSource控件

## LinqDataSource的高级功能
除了`Where`和`Select`子句外，`LinqDataSource`控件还支持`OrderBy`、`GroupBy`和`Insert`子句和参数。潜在地，您可以使用`GroupBy`子句和`Select`一起显示复杂的聚合结果。在`Select`子句中同样支持聚合函数。

虽然声明式格式非常简单易读，但是您可能会发现自己处于需要执行涉及`LinqDataSource`控件的复杂操作的情况，并且在声明式模式下可能不容易完成。有几个事件与`LinqDataSource`控件相关联。您可以用代码编写一个事件处理程序，在事件被触发时执行复杂的操作。例如，前面的`Where`子句可以成为控件的`Selecting`事件的事件处理程序的一部分。

```cs
protected void StoreDataSource_Selecting(object sender, LinqDataSourceSelectEventArgs e)
{
    var result = from contact in context.Contacts
                 where contact.State == "CA"
                 select contact;
    e.Result = result;
}
```

这将显示与上一个示例相同的行为，并将显示`State`为CA的记录。处理程序必须在`StoreDataSource`控件的`onselecting`事件中指定:

```cs
<asp:LinqDataSource ID="StoreDataSource" runat="server" ContextTypeName="DataSourceControls.StoreDataContext"
    TableName="Contacts"
    Select="new (Name, Email, State, ID)" onselecting="StoreDataSource_Selecting">
</asp:LinqDataSource>
```

![image](img/sq.jpg)
**注意**在这里展示的例子中，无论你喜欢声明式还是编程式控件，结果都是一样的。然而，程序控制在执行数据访问和操作时提供了更大的灵活性。

接下来，您将了解另一个名为`EntityDataSource`的数据源控件。它在许多方面与`LinqDataSource`非常相似，但是它与实体框架数据上下文类一起工作，而不是 LINQ 到 SQL。如果您想知道为什么之前没有讨论数据操作，这正是您将学习使用`EntityDataSource`控件做的事情。

# EntityDataSource

`EntityDataSource`控件允许您使用EDM作为像`GridView`和`DetailsView`这样的显示控件的数据源。类似于`LinqDataSource`控件，您可以指定一个数据上下文类，从中获取实体细节。让我们探索配置一个`EntityDataSource`控件所需的步骤。

**尝试一下**: 创建一个ENTITYDATASOURCE控件，并将其配置为在商店数据库上执行CRUD操作

您可以使用Visual Studio 2010或Visual Studio 2012同样很好地运行这个练习。除此之外，没有任何先决条件。因此，下面是要遵循的步骤:

1.  从您的Visual Studio实例中创建一个新的`Visual C# ASP.NET Web Forms Application`项目，并将其命名为`DataSourceControls`，如[图10-1](#Fig1)所示。

    ![9781430243809_Fig10-01.jpg](img/9781430243809_Fig10-01.jpg)

    [图 10-1。](#_Fig1)创建新的ASP.NET WebForm应用

2.  使用SQL Server实例中的`Store`数据库创建一个名为`StoreEntities`的EDM。在生成EDM时，确保根据提示将命名的实体连接字符串（`Store`数据库默认为`StoreEntities`）保存在`Web.config`文件中。

3.  向项目中添加一个新的`Web Form`，并将其命名为`Orders.aspx`。在`Orders.aspx`页面中，从工具箱中拖放一个`GridView`控件。它位于“Data”选项卡下，如[图10-2](#Fig2)所示。

    ![9781430243809_Fig10-02.jpg](img/9781430243809_Fig10-02.jpg)

    [图 10-2。](#_Fig2)向Orders.aspx页面添加GridView控件

4.  一旦您将控件放在`form`元素内，单击控件声明正下方突出显示的`GridView`任务图标。`GridView`上最常执行的任务将显示为一个菜单，如[图10-3](#Fig3)所示。如您所见，`Choose Data Source`列为一个选项。

    ![9781430243809_Fig10-03.jpg](img/9781430243809_Fig10-03.jpg)

    [图 10-3。](#_Fig3)从GridView智能任务窗格中选择数据源

    ![image](img/sq.jpg)
    **注意**如果你正在使用Visual Studio 2012，你会注意到在“源”视图中也可以启动最常执行的任务菜单。这就是所谓的“智能任务”。以前，这只能在“设计”视图中实现。

5.  在`GridView`任务菜单的`Choose Data Source`选项下，选择`<New data source>`。将显示“Choose a Data Source Type”对话框。从可用类型的列表中选择`Entity`选项，输入名称为`StoreDataSource`，然后单击`OK`。这在[图10-4](#Fig4)中进行了说明。

    ![9781430243809_Fig10-04.jpg](img/9781430243809_Fig10-04.jpg)

    [图 10-4。](#Fig4)选择实体作为数据源类型

6.  在“Configure ObjectContext”对话框中，选择`Named Connection`下的`StoreEntities`连接字符串，并将`DefaultContainerName`设置为`StoreEntities`，如[图10-5](#Fig5)所示。单击`Next`。

    ![9781430243809_Fig10-05.jpg](img/9781430243809_Fig10-05.jpg)

    [图 10-5。](#Fig5)将StoreEntities配置为数据上下文

7.  接下来，在“Configure Data Selection”步骤中，将`EntitySetName`选择为`Orders`，并保持“Select All”复选框选中以显示查询结果中的所有属性。选中`Enable automatic inserts`、`updates`和`deletes`复选框，以确保允许数据操作，如[图10-6](#Fig6)所示。单击`Finish`。

## 8. 配置数据选择

![9781430243809_Fig10-06.jpg](img/9781430243809_Fig10-06.jpg)

[图 10-6。](#_Fig6)配置数据选择

您将返回到`GridView`任务菜单。选择`Enable Editing`、`Deleting`和`Selection`选项，如[图 10-7](#Fig7)所示。

![9781430243809_Fig10-07.jpg](img/9781430243809_Fig10-07.jpg)

[图 10-7。](#_Fig7)配置选项以编辑、删除和选择`GridView`中的数据

## 9. 编译并运行项目

编译并运行项目。浏览`Orders.aspx`页面。您将看到如[图 10-8](#Fig8)所示的输出，并获得了编辑和删除的附加能力。

![9781430243809_Fig10-08.jpg](img/9781430243809_Fig10-08.jpg)

[图 10-8。](#_Fig8)`GridView`中显示的结果

## 它是如何工作的

如果您仔细检查源代码，您会发现它类似于您在前面的`LinqDataSource`示例中编写的代码，只是增加了一些属性来支持数据操作。然而，这一次，所有的代码都是在向导和对话框的帮助下自动生成的。下面的代码说明了生成的源代码：

```
<div>
    <asp:GridView
        ID="GridView1"
        runat="server"
        AutoGenerateColumns="False"
        DataKeyNames="ID"
        DataSourceID="StoreDataSource">
        <Columns>
            <asp:CommandField ShowEditButton="True" ShowDeleteButton="True" ShowSelectButton="True"></asp:CommandField>
            <asp:BoundField DataField="ID" HeaderText="ID" ReadOnly="True" SortExpression="ID"></asp:BoundField>
            <asp:BoundField DataField="ContactID" HeaderText="ContactID" SortExpression="ContactID"></asp:BoundField>
            <asp:BoundField DataField="Quantity" HeaderText="Quantity" SortExpression="Quantity"></asp:BoundField>
            <asp:BoundField DataField="Rate" HeaderText="Rate" SortExpression="Rate"></asp:BoundField>
        </Columns>
    </asp:GridView>
    <asp:EntityDataSource
        runat="server"
        ID="StoreDataSource"
        DefaultContainerName="StoreEntities"
        ConnectionString="name=StoreEntities"
        EnableFlattening="False"
        EnableDelete="True"
        EnableInsert="True"
        EnableUpdate="True"
        EntitySetName="Orders">
    </asp:EntityDataSource>
</div>
```

如果您想知道 Insert 发生了什么，那么请知道`GridView`本身并不支持 Insert。现在您将了解到可以用于插入的`DetailsView`控件。接下来是更多的表示控件。

## 数据绑定控件

现在您已经看到了数据源控件的运行，让我们来研究一些数据显示控件。在上一节中，您已经通过`GridView`控件学习了其中的一些。

### 数据表

像任何其他表示控件一样，`DataList`控件能够与像`EntityDataSource`这样的数据源相关联。`DataList`控件需要指定一个`ItemTemplate`元素来确定显示格式。元素为数据源控件中的数据字段提供了外观。它提供了很大的灵活性，您可以定制单个数据元素的外观。此外，控件还提供了一些默认模板。为了快速生成一个`ItemTemplate`，一旦您将`DataList`控件与`EntityDataSource`相关联，您可以从智能任务窗格中单击`刷新模式`。此外，在智能任务窗格中有一个可用的`属性生成器`选项，可用于定制显示模板。这在[图 10-9](#Fig9) 中进行了说明。

![9781430243809_Fig10-09.jpg](img/9781430243809_Fig10-09.jpg)

[图 10-9。](#_Fig9)`DataList ItemTemplate`的属性生成器

以下代码说明了为`StoreDataSource`自动生成的`DataList ItemTemplate`：

```cs
<asp:DataList ID="DataList1" runat="server" DataSourceID="StoreDataSource" BackColor="#DEBA84" BorderColor="#DEBA84" BorderStyle="None" BorderWidth="1px" CellPadding="3" GridLines="Both" CellSpacing="2" DataKeyField="ID" RepeatLayout="Flow">

                <FooterStyle BackColor="#F7DFB5" ForeColor="#8C4510"></FooterStyle>

                <HeaderStyle BackColor="#A55129" Font-Bold="True" ForeColor="White"></HeaderStyle>

                <ItemStyle BackColor="#FFF7E7" ForeColor="#8C4510"></ItemStyle>

                <ItemTemplate>
                    ID:
                    <asp:Label ID="IDLabel" runat="server" Text='<%# Eval("ID") %>' />
                    <br />
                    ContactID:
                    <asp:Label ID="ContactIDLabel" runat="server" Text='<%# Eval("ContactID") %>' />
                    <br />
                    Quantity:
                    <asp:Label ID="QuantityLabel" runat="server" Text='<%# Eval("Quantity") %>' />
                    <br />
                    Rate:
                    <asp:Label ID="RateLabel" runat="server" Text='<%# Eval("Rate") %>' />
                    <br />
                    Contact:
                    <asp:Label ID="ContactLabel" runat="server" Text='<%# Eval("Contact") %>' />
                    <br />
                    <br />
                </ItemTemplate>

                <SelectedItemStyle BackColor="#738A9C" Font-Bold="True" ForeColor="White"></SelectedItemStyle>
            </asp:DataList>
```

### 详细视图

# DetailsView 和 GridView 的结合使用

`DetailsView` 是一个有趣的附加功能，它可以与 `GridView` 结合使用，为新记录的显示、编辑和创建创建一个主细节格式。替换先前的 `EntityDataSource` 控制场景中的示例，现在使用 `DetailsView` 而不是 `GridView`，将生成以下代码：

```cs
<asp:DetailsView
                ID="DetailsView1"
                runat="server"
                Height="50px"
                Width="125px"
                AutoGenerateRows="False"
                DataKeyNames="ID"
                DataSourceID="StoreDataSource"
                AllowPaging="True">
                <Fields>
                    <asp:BoundField DataField="ID" HeaderText="ID" ReadOnly="True" SortExpression="ID"></asp:BoundField>
                    <asp:BoundField DataField="ContactID" HeaderText="ContactID" SortExpression="ContactID"></asp:BoundField>
                    <asp:BoundField DataField="Quantity" HeaderText="Quantity" SortExpression="Quantity"></asp:BoundField>
                    <asp:BoundField DataField="Rate" HeaderText="Rate" SortExpression="Rate"></asp:BoundField>
                    <asp:CommandField ShowInsertButton="True" ShowEditButton="True" ShowDeleteButton="True"></asp:CommandField>
                </Fields>
            </asp:DetailsView>
            <asp:EntityDataSource
                runat="server"
                ID="StoreDataSource"
                DefaultContainerName="StoreEntities"
                ConnectionString="name=StoreEntities"
                EnableFlattening="False"
                EnableDelete="True"
                EnableInsert="True"
                EnableUpdate="True"
                EntitySetName="Orders">
            </asp:EntityDataSource>
```

在 `DetailsView` 智能任务中，启用以下选项，如图 [图 10-10](#Fig10) 所示。

![9781430243809_Fig10-10.jpg](img/9781430243809_Fig10-10.jpg)

[图 10-10。](#_Fig10) DetailsView 智能任务选项

当您运行该应用时，您将看到一个分页的记录列表，您可以编辑、更新和删除这些记录。此外，您可以单击“新建”链接来创建新记录。

## QueryExtender 控件

虽然数据源控件中的筛选选项非常强大，但筛选可能是非常复杂的条件组合，可能不容易构建。`QueryExtender` 控件扩展了数据源控件，以支持对数据的复杂过滤。您可以在 `QueryExtender` 中指定不同的表达式来支持搜索，以便缩小数据源返回的结果范围。下面的代码演示了如何使用带有 `RangeExpression` 的 `QueryExtender` 在 `Orders` 实体集内搜索一系列数量：

```cs
<asp:QueryExtender
                    ID="QueryExtender1"
                    runat="server"
                    TargetControlID="StoreDataSource">
                    <asp:RangeExpression
                        DataField="Quantity"
                        MinType="Inclusive"
                        MaxType="Inclusive">
                        <asp:ControlParameter ControlID="From" />
                        <asp:ControlParameter ControlID="To" />
                    </asp:RangeExpression>
                </asp:QueryExtender>
```

现在，您需要做的就是放置两个 `TextBox` 控件，分别命名为“从”和“到”，以及一个 `Button` 控件，它允许页面提交输入的过滤条件。

像 `RangeExpression` 一样，还有默认提供的附加表达式元素。如果现有的对您没有帮助，并且您更喜欢用代码编写表达式，那么您也可以在 `QueryExtender` 控件中使用一个 `CustomExpression` 元素来提供您自己的表达式逻辑。`CustomExpression` 允许您使用 LINQ 表达式来过滤数据。

还有其他常用的表示控件，比如 `Chart` 控件，用于显示有用的数据可视化。虽然每个表示控件都为您提供了连接到数据源并以不同方式显示数据的机会，但是您必须根据您要在应用中实现的解决方案来评估这些能力。

在接下来的章节中，您将了解 ASP.NET 4.5 为 WebForm 提供的一些有趣的新增内容。

## 强类型数据控件

如果您是一名前端开发人员，并且已经花了很多时间在数据表示控件上，那么您会真正体会到这个特性。通常，在连接数据绑定字段时，您会因为缺少任何智能感知和编译时检查而感到沮丧。您必须使用 `Eval` 和 `Bind` 函数以及数据绑定表达式，它们都不太友好。这个新功能不再是这种情况。让我们探索强类型数据控件的增强。

### ItemType 属性

ASP.NET 4.5 引入了强类型数据控件的概念，其中数据表示控件提供了对使用 `ItemType` 属性声明相关实体类型的支持。设置完成后，您将看到 IntelliSense 中可用的类型属性，同时将它们绑定到各个字段。[图 10-11](#Fig11) 展示了一个展示智能感知的 `Repeater` 控件，同时为 `Order` 实体创建了一个 `ItemTemplate`。

![9781430243809_Fig10-11.jpg](img/9781430243809_Fig10-11.jpg)

[图 10-11。](#_Fig11) 强类型数据表示控件的 `ItemType` 属性

### HTML 编码的表达式

对数据绑定表达式进行 HTML 编码以防止使用不安全的字符是很重要的。以前，您必须以编程方式对绑定表达式进行编码。在 ASP.NET 4.5 中，您可以简单地在表达式前使用冒号(:)来声明它是 HTML 编码的。注意图 10-11 中这一新功能的使用。

## 模型绑定

模型绑定是 ASP.NET MVC 中引入的一个特性，由于它的流行，扩展到了 ASP.NET WebForm。在模型绑定中，模型充当中介，允许数据通过服务器从客户机发送到数据存储库。这允许在检索或保存数据之前对数据进行验证和处理。这是 ASP.NET MVC 应用进行数据绑定的自然方式。这种类型的数据绑定现在可以在 ASP.NET WebForm 中使用。结合强类型控件，该功能为 ASP.NET 4.5 WebForm 带来了易于实现的数据绑定功能。

在前面的部分中，您了解了强类型数据控件是如何工作的。但是，如果您执行示例中的代码，您将看不到任何输出。这是什么原因呢？没有关联的数据源。这就是模型绑定发挥作用并完成实现的地方。

![image](img/sq.jpg) 数据呈现控件和数据源控件是自 ASP.NET 2.0 出现以来最广泛使用的数据绑定机制。强类型控件和模型绑定功能是 ASP.NET 4.5 的新增功能，提供了一种替代方案，为您构建数据驱动的网站提供了一种实现选择。强类型控件更容易实现，只要有机会，就应该使用这些新功能。

扩展前面的示例，如果您向`Repeater`控件添加一个`SelectMethod`属性，实现应该如下所示：

```cs
<div>
            <asp:Repeater
                ID="StoreDataSourceRepeater"
                SelectMethod="StoreDataSourceRepeater_GetData"
                runat="server"
                ItemType="DataSourceControls.Order">
                <ItemTemplate>
                    <div>
                        Quantity: <%#: Item.Quantity %>
                    </div>
                </ItemTemplate>
            </asp:Repeater>
        </div>
```

添加`SelectMethod`属性后键入等于（`=`）符号时，会提示生成方法。如果您打开文件后面的代码，您会注意到已经创建了一个名为`StoreDataSourceRepeater_GetData`的方法，其返回类型被指定为`Order`类型的可枚举集合。更新方法，从`StoreEntities`数据上下文中返回所有的`Orders`。

```cs
public IEnumerable<DataSourceControls.Order> StoreDataSourceRepeater_GetData()
        {
            return context.Orders.AsEnumerable();
        }
```

现在，如果您编译并运行该项目，您将看到一个显示的`Order Quantity`属性列表，而无需进行任何显式的数据绑定。您所做的就是使用强类型数据控件并指定`SelectMethod`属性。

### 价值提供者

之前的`SelectMethod`很简单，没有过滤条件。您可以使用值提供者来过滤您的查询或者为插入和更新提供数据。值提供者充当模型绑定的数据源。例如，您可以用下面的代码修改前面的`SelectMethod`：

```cs
public IEnumerable<DataSourceControls.Order> StoreDataSourceRepeater_GetData([QueryString("qty")] int? quantity)
        {
            if(quantity.HasValue)
                return context.Orders.Where(order => order.Quantity > quantity).AsEnumerable();
            return context.Orders.AsEnumerable();
        }
```

有了这个附加条件，如果 URL 中有一个`QueryString`参数“qty”，它将用于进一步过滤结果。`QueryStringAttribute`是一个价值提供者的例子。其他供应商可以是`FormAttribute`、`ControlAttribute`、`CookieAttribute`、`SessionAttribute`、`RouteDataAttribute`和`ProfileAttribute`。当您运行应用时，如果您将 `qty` 查询字符串参数（例如，`http://.../Orders.aspx?qty=10`）附加到您的 URL，那么将显示数量大于参数中指定值的所有记录。很酷，不是吗？ASP.NET 4.5 还有许多有趣的新增功能，但它们超出了本书的范围。然而，你可以在 Matthew MacDonald 的《从 C# 中的 ASP.NET 4.5 开始》一书中了解更多。

这就是在 ASP.NET 4.5 中开始构建数据驱动网站所需要知道的全部内容。接下来，您将探索 ASP.NET MVC 4 中的一些数据绑定概念。

## ASP.NET MVC 4 中的数据绑定

在本书的几个章节中，你已经看到了 ASP.NET MVC 4 的运行。你知道控制器如何工作，以及 ASP.NET MVC 4 如何与实体框架一起帮助你构建现代数据驱动的 Web 应用。尽管如此，你总能从 ASP.NET MVC 主页上了解到更多信息。

在本节中，您将使用 Razor 视图引擎探索一些数据绑定概念。尽管它独立于 ASP.NET MVC，但它是与 MVC 同时引入的，并且当在框架中构建数据驱动的用户界面时，它逐渐成为首选。

### Razor 视图引擎

Razor 是一个紧凑的视图引擎，语法简单易学。您可以使用来自`Model`类的数据元素快速构建 UI。它可以独立构建，这使它适合于单元测试。这些独特的特性使它成为在 ASP.NET MVC 中使用的一个非常好的工具。它最初是在 ASP.NET MVC 3 中引入的，现在继续在开发人员中流行。如果你还记得你在第七章中创建的`DataDrivenWebSite`项目，你就会知道 ASP.NET MVC 4 能够基于`Model`自动生成`View`。您基于`Store`数据库中的`Orders`表创建了`Order`模型，相关视图在`Views`下的`Order`文件夹中生成，如图[图 10-12](#Fig12) 所示。

![9781430243809_Fig10-12.jpg](img/9781430243809_Fig10-12.jpg)

[图 10-12。](#_Fig12)使用 ASP.NET MVC 4 中的控制器构建器特性自动生成的订单视图

Razor 视图创建为。一个 Visual C # ASP.NET MVC 4 项目的文件。如果你打开`Order`文件夹下的`Index.cshtml`文件，你会注意到下面的代码结构：

```cs
@model IEnumerable<DataDrivenWebSite.Order>
```

1.  首先，在页面顶部声明相关的模型。

2.  在 Razor 中，代码块以一个`@`字符开始。Razor 知道 C#/VB 的语义，所以代码块不需要显式关闭。

3.  接下来是`Create`操作链接，它会将您重定向到创建视图。

    ```cs
    <p>
        @Html.ActionLink("Create New", "Create")
    </p>
    ```

4.  action 链接后面是一个表，显示商店中所有的订单记录。

5.  `ActionLink`方法将在页面上呈现一个超链接，允许用户被重定向到创建新订单的页面。

6.  这里有几个值得注意的方法:`DisplayNameFor`和`DisplayFor`。`DisplayNameFor`显示列标题，`DisplayFor`在循环中显示每个单元格中的数据。

7.  从`Controller Index`动作返回的数据：

    ```cs
    public ActionResult Index()
            {
                var orders = db.Orders.Include(o => o.Contact);
                return View(orders.ToList());
            }
    ```

当您运行项目并浏览订单路线（`http://..<server>/Order`）时，将显示详细信息，如图[图 10-13](#Fig13) 所示。

![9781430243809_Fig10-13.jpg](img/9781430243809_Fig10-13.jpg)

[图 10-13。](#_Fig13)使用 ASP.NET MVC 4 应用显示订单数据

## 不引人注目的 JavaScript

在一个典型的 Web 应用中，如果您打算使用客户端验证，您将最终生成一个看起来笨拙的页面，并呈现大量 JavaScript 来支持它。ASP.NET MVC 4 中有一个不显眼的特性，它允许 JavaScript 代码保持干净和独立，而不会弄乱引用它的实际页面。对于验证，它支持外部验证器插件，如 Jquery ，在 HTML 5 脚本中具有众所周知的属性。

![image](img/sq.jpg) **注意** 如果您有兴趣了解更多关于不引人注目的 JavaScript 的知识，那么我们推荐您阅读 Stuart Langridge 在`www.kryogenix.org/code/browser/aqlists/`发表的关于这个主题的原始文章。

## 启用不引人注目的 JavaScript

要启用不引人注目的 JavaScript，首先需要在名为`UnobtrusiveJavaScriptEnabled`的`Web.config`文件中设置一个`AppSettings`键。

```cs
<appSettings>
    <add key="webpages:Version" value="2.0.0.0" />
    <add key="webpages:Enabled" value="false" />
    <add key="PreserveLoginUrl" value="true" />
    <add key="ClientValidationEnabled" value="true" />
    <add key="UnobtrusiveJavaScriptEnabled" value="true" />
</appSettings>
```

现在，如果您浏览`Views`中`Order`文件夹下的`Create.cshtml`页面，您将看到验证输入控件的方法。

## 使用 ValidationMessageFor 方法进行验证

使用 MVC HTML Helper 类的`ValidationMessageFor`方法来验证输入控件:

```cs
<div class="editor-label">
    @Html.LabelFor(model => model.Quantity)
</div>
<div class="editor-field">
    @Html.EditorFor(model => model.Quantity)
    @Html.ValidationMessageFor(model => model.Quantity)
</div>
```

`ValidationMessageFor`方法将使用 JQuery 验证来推断数量属性的有效性并显示消息，如图[图 10-14](#Fig14) 所示。

![9781430243809_Fig10-14.jpg](img/9781430243809_Fig10-14.jpg)

[图 10-14。](#_Fig14) 不引人注目的 JavaScript 验证

您会注意到捆绑的 JQuery 验证脚本被添加到页面底部的`Scripts`部分:

```cs
@section Scripts {
    @Scripts.Render("∼/bundles/jqueryval")
}
```

![image](img/sq.jpg) **注** *捆绑*和*缩小*是 ASP.NET 4.5 中加入的相对较新的概念。捆绑允许您将多个脚本文件捆绑成一个。缩小通过删除空白和不相关的字符来缩小脚本文件的大小。前面的脚本部分呈现了一个捆绑的脚本。

如果您在浏览器中查看呈现的`Create`视图的源代码，您将会看到页面上没有呈现任何杂乱的 JavaScript，它看起来干净整洁。

```cs
<div class="editor-label">
    <label for="Quantity">Quantity</label>
</div>
<div class="editor-field">
    <input class="text-box single-line" data-val="true" data-val-number="The field Quantity must be a number." data-val-required="The Quantity field is required." id="Quantity" name="Quantity" type="number" value="" />
    <span class="field-validation-valid" data-valmsg-for="Quantity" data-valmsg-replace="true"></span>
</div>

<div class="editor-label">
    <label for="Rate">Rate</label>
</div>
<div class="editor-field">
    <input class="text-box single-line" data-val="true" data-val-number="The field Rate must be a number." data-val-required="The Rate field is required." id="Rate" name="Rate" type="text" value="" />
    <span class="field-validation-valid" data-valmsg-for="Rate" data-valmsg-replace="true"></span>
</div>
```

Jquery 识别数据验证属性，并相应地验证输入。

## 使用 Ajax 的异步显示

有些情况下，您可能会处理大型数据集或复杂的处理操作，需要很长时间才能返回结果。在这种情况下，最好不要让用户在继续下一个操作之前等待数据被获取。这可以通过使用 Ajax 从 Web 服务或控制器异步获取数据来实现。下面的代码片段演示了如何使用 JQuery Ajax 从控制器动作中异步检索数据。

```cs
<script>
    $.ajax({
        type: 'GET',
        url: '/Order/Details/2',
        success: function (result) {
            //TODO: Process result
        },
        error: function (xhr, status, error) {
            alert('error', error);
        }
    });
</script>
```

成功处理后，`result`变量保存控制器动作返回的数据。在这个例子中，您将看到返回的`Order`模型属性，并且您可以将返回的值放在一个 HTML 控件中，如 literal 或 label。

前面的代码可能不是耗时操作的理想表现。然而，它说明了如何使用控制器操作来运行 GET 操作。在`Order`控制器中，您的方法将如下所示:

```cs
public ActionResult Details(int id = 0)
{
    Order order = db.Orders.Find(id);
    return Json(order, JsonRequestBehavior.AllowGet);
}
```

注意和`JsonRequestBehavior enum`的用法。它允许来自客户端的 GET 请求。控制器操作返回一个 JSON (JavaScript 对象表示法)结果，该结果由客户端异步解析，并在处理完成后显示在页面中。用户可以继续在页面的其他区域工作，他们不必等待返回结果。

## 摘要

本章完成了学习构建数据驱动网站的循环。虽然前面的章节关注的是从存储库中获取数据，但本章关注的是数据的表示。您了解了新的数据源控件，以及它们如何与数据显示控件配合使用，从而允许您以高度定制的方式显示数据，并执行数据操作。您还了解了 ASP.NET 4.5 中一些新的数据绑定特性，包括强类型控件和模型绑定。此外，您还探索了数据绑定在 ASP.NET MVC 4 中是如何执行的。

在下一章中，您将了解 ASP.NET 4.5 中动态数据的概念。